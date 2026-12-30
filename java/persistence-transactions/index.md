---
title: "06｜库存扣减的并发事务：为什么先查再更新会超卖"
date: "2026-12-30"
updatedAt: "2026-12-30T05:15:00Z"
author: "Admin"
summary: "使用 PostgreSQL 与 JdbcTemplate 演示带条件的原子扣减、订单预留幂等键、本地事务和并发测试。"
tags: "PostgreSQL,JDBC,事务,并发,库存"
---

# 把防超卖的条件写进 SQL

库存仅剩一件，两个请求同时查询都看到 1。若都在 Java 方法中判断「库存足够」，然后各自执行 `UPDATE stock SET available=available-1`，可能出现负数。

![数据库层的原子条件更新](./flow.svg)

## 1. 创建专属库存表

这里只演示库存服务自己的 PostgreSQL 数据库。订单服务不直接读写这张表。库存查询是提示，库存预留才是业务约束。

```sql
CREATE TABLE stock (
  sku         text PRIMARY KEY,
  available   integer NOT NULL CHECK (available >= 0)
);

CREATE TABLE reservation (
  order_id    uuid PRIMARY KEY,
  sku         text NOT NULL REFERENCES stock(sku),
  qty         integer NOT NULL CHECK (qty > 0),
  created_at  timestamptz NOT NULL DEFAULT now()
);

INSERT INTO stock(sku, available) VALUES ('A100', 25);
```

依赖：`org.springframework.boot:spring-boot-starter-jdbc`、`org.postgresql:postgresql`（runtime）。用 Flyway 迁移时添加 `org.flywaydb:flyway-core` 与 `org.flywaydb:flyway-database-postgresql`，将上面 SQL 保存为 `inventory-service/src/main/resources/db/migration/V1__inventory.sql`；启动应用时 Flyway 自动迁移空库。SQL 也可手动在一次性教学数据库执行（二选一，不混用）。数据源由环境变量提供 `SPRING_DATASOURCE_URL`、`SPRING_DATASOURCE_USERNAME`、`SPRING_DATASOURCE_PASSWORD`，不进入源码。

## 2. 使用带条件的原子 UPDATE

```sql
UPDATE stock
SET available = available - 2
WHERE sku = 'A100' AND available >= 2;
```

在 PostgreSQL 默认 Read Committed 隔离级别下，并发更新同一行会等待已有写事务并在必要时重新判断条件。只有受影响行数为 1 才表示扣减成功，0 表示 SKU 不存在或库存不足。约束仍作为最后一道安全防线。

不要试图用一个 Java synchronized 锁解决多个独立服务进程的并发。锁在单 JVM 中有效，数据库才是所有实例共同访问的事实来源。

## 3. 幂等预留与本地事务

真实请求还可能由于网络超时被重试。将 `order_id` 作为一次库存预留的业务幂等键，先尝试插入，再扣减；两者必须同事务。这里假设一个订单仅含一个 SKU，多明细需使用 order_id + item_id 等联合键。

```java
package demo.inventory;

import java.util.UUID;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class ReservationService {
    private final JdbcTemplate db;

    ReservationService(JdbcTemplate db) {
        this.db = db;
    }

    @Transactional
    public void reserve(UUID orderId, String sku, int qty) {
        if (qty <= 0) throw new IllegalArgumentException("qty must be positive");

        int inserted = db.update("""
            INSERT INTO reservation(order_id, sku, qty)
            VALUES (?, ?, ?)
            ON CONFLICT (order_id) DO NOTHING
            """, orderId, sku, qty);

        if (inserted == 0) {
            Integer count = db.queryForObject("""
                SELECT count(*) FROM reservation
                WHERE order_id=? AND sku=? AND qty=?
                """, Integer.class, orderId, sku, qty);
            if (count == null || count != 1) {
                throw new IllegalArgumentException("idempotency key conflict");
            }
            return; // 已成功预留，不再次扣减
        }

        int updated = db.update("""
            UPDATE stock SET available = available - ?
            WHERE sku = ? AND available >= ?
            """, qty, sku, qty);
        if (updated == 0) {
            throw new IllegalStateException("inventory not sufficient");
        }
    }
}
```

如果库存不足抛出运行时异常，整个事务回滚，刚插入的 reservation 也撤销。并发重复插入同一订单 ID 时，唯一约束会处理冲突（前提是使用 PostgreSQL 默认 Read Committed）；相同请求不会重复扣减，不同请求复用同一 ID 会明确报冲突。外键失败也须转换成可理解的业务错误。

`@Transactional` 通过 Spring Bean 代理触发。调用方应注入此 Bean 的 public 方法，而不是在同一个类内 new 对象或直接调用自身方法。这里没有跨服务事务。

对于需要读取多行后计算的规则，可比较两种不同方案：悲观锁 `SELECT ... FOR UPDATE` 先持有相关行锁，适合事务内短操作；乐观锁在 `UPDATE ... WHERE id=? AND version=?` 成功后更新 version，适合冲突较低的场景。简单单行库存扣减优先采用带条件的原子更新。锁住数据库行的事务内不要调用可能长时间等待的远程服务。事务传播、代理失效和只读属性另见 [Spring 事务代理](/blog/java/transaction-proxy)。

## 4. 练习并发测试

在测试数据库将 A100 库存设为 1。用两个不同 UUID 同时调用 reserve 各 1 件，预期一个成功，一个因不足失败，库存为 0，reservation 只新增一行。再用成功订单的同一个 UUID 和请求参数重试，预期不会再次扣减。

运行完成后查询：

```sql
SELECT sku, available FROM stock WHERE sku='A100';
SELECT order_id, sku, qty FROM reservation WHERE sku='A100';
```

可直接使用 [第11篇的真实 PostgreSQL 并发集成测试](/blog/java/microservice-deployment) 复现两个线程；检查第二次用同一 UUID 重放时库存仍为 0。若订单状态与库存预留跨服务，不能因为这里用 `@Transactional` 就认为远程订单也会回滚。它只约束当前数据库连接所在的本地事务。下一篇将把该事务与消息事件组合起来。

## 5. 扩展设计

库存释放必须以已预留且未释放为前提，原子地更新 reservation 状态并归还库存；不能因为回调重试就重复归还。对于多 SKU 更新，统一按 SKU 排序降低死锁概率，发生死锁时根据业务幂等键和事务重试策略处理。

[下一篇：Outbox 与 Kafka](/blog/java/outbox-kafka) · [返回目录](/blog/java/microservice-guide)

- [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [Spring 声明式事务](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative.html)
