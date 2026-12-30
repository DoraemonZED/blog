---
title: "07｜订单跨服务一致性：Outbox、Kafka 与幂等消费者"
date: "2026-12-30"
updatedAt: "2026-12-30T04:35:00Z"
author: "Admin"
summary: "解决数据库提交成功但消息发送失败的问题，以事务 Outbox 和 Kafka at-least-once 消费建立订单与库存最终一致性。"
tags: "Kafka,Outbox,分布式事务,Seata,幂等"
---

# 为什么 @Transactional 无法跨过 HTTP 和 Kafka？

订单入库成功后，程序准备向 Kafka 发送订单事件，恰好此时进程退出。订单已经存在，库存却不知道。反过来先发消息再写库也不安全：消息被消费后，订单事务可能回滚。

![Outbox 将事实与待发送事件落在同一个事务](./flow.svg)

## 1. 状态机先于技术组件

定义简化流程：

- 订单服务创建 `PENDING` 订单，同时写入 OrderCreated 事件。
- 库存服务读取事件，事务内预留商品并记录 StockReserved 或 StockRejected 结果事件。
- 订单服务消费结果，只能从 PENDING 转为 CONFIRMED 或 REJECTED。
- 长期 PENDING 进入对账。取消订单要独立设计释放库存与迟到消息处理，不能把这里的简单状态机直接当完整商城实现。

每个服务有自己的数据库，服务之间不共享本地事务。

## 2. 订单本地事务

```sql
CREATE TABLE orders (
  id uuid PRIMARY KEY,
  sku text NOT NULL,
  qty int NOT NULL CHECK (qty > 0),
  status text NOT NULL CHECK (status IN ('PENDING','CONFIRMED','REJECTED'))
);

CREATE TABLE outbox (
  id uuid PRIMARY KEY,
  aggregate_id uuid NOT NULL,
  event_type text NOT NULL,
  payload text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  sent_at timestamptz
);
CREATE INDEX outbox_pending_idx ON outbox(created_at) WHERE sent_at IS NULL;
```

示例依赖 Spring JDBC、PostgreSQL 驱动、Spring for Apache Kafka（`org.springframework.kafka:spring-kafka`）。核心服务如下：

```java
package demo.order;

import java.util.UUID;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.core.JsonProcessingException;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
class OrderWriter {
    private final JdbcTemplate db;
    private final ObjectMapper json;
    OrderWriter(JdbcTemplate db, ObjectMapper json) {
        this.db = db; this.json = json;
    }

    record OrderCreated(UUID eventId, UUID orderId, String sku, int qty) {}

    @Transactional(rollbackFor = Exception.class)
    public UUID create(String sku, int qty) throws JsonProcessingException {
        UUID orderId = UUID.randomUUID();
        UUID eventId = UUID.randomUUID();

        db.update("INSERT INTO orders VALUES (?, ?, ?, 'PENDING')",
                orderId, sku, qty);
        String payload = json.writeValueAsString(
                new OrderCreated(eventId, orderId, sku, qty));
        db.update("""
            INSERT INTO outbox(id, aggregate_id, event_type, payload)
            VALUES (?, ?, 'OrderCreated', ?)
            """, eventId, orderId, payload);

        return orderId;
    }
}
```

生产创建订单接口还需接收客户端幂等请求 ID 并约束唯一性，防止重复 POST 创建两份订单。教学片段只展示同一事务插入两张表。

## 3. 发布器重复发送是可接受的

简化实现：单进程定时获取未发送记录，使用 KafkaTemplate 发送，等待 broker 确认后记录 sent_at；发送失败保留记录供下次尝试。生产多进程可使用租约领取、有限批量加重试退避或 Debezium CDC，而不是持有 DB 行锁等待网络。不要因为已确认就删除全部审计信息。

```java
package demo.order;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Component;
import java.util.concurrent.TimeUnit;
import java.util.UUID;

@Component
class OutboxPublisher {
    private final JdbcTemplate db;
    private final KafkaTemplate<String, String> kafka;

    OutboxPublisher(JdbcTemplate db, KafkaTemplate<String, String> kafka) {
        this.db = db; this.kafka = kafka;
    }

    record Event(UUID id, UUID orderId, String payload) {}

    // 仅单实例周期调用，禁止重入；生产需领取机制。
    public void publishBatch() throws Exception {
        var rows = db.query("""
            SELECT id, aggregate_id, payload FROM outbox
            WHERE sent_at IS NULL AND event_type='OrderCreated'
            ORDER BY created_at LIMIT 100
            """, (rs, i) -> new Event(rs.getObject("id", UUID.class),
                rs.getObject("aggregate_id", UUID.class), rs.getString("payload")));

        for (Event e : rows) {
            kafka.send("order-created", e.orderId().toString(), e.payload())
                 .get(3, TimeUnit.SECONDS);
            db.update("UPDATE outbox SET sent_at=now() WHERE id=?", e.id());
        }
    }
}
```

可能在 broker 确认成功后、sent_at 更新前崩溃。恢复后会再次发送同一 eventId。这种至少一次处理要求消费者幂等。发送超时也可能只是 ACK 丢失，不能认定 broker 没有收到。

## 4. 消费方的事务与 offset

库存库中创建 `processed_event(event_id uuid PRIMARY KEY)`，消费事务内尝试插入去重记录。成功插入才改变库存、记录成功或业务拒绝结果，并在库存库中的 Outbox 再写对应结果事件。若数据库异常，则连同去重记录一起回滚，等待重投。

以下为核心模式（`StockEventService.applyAndRecordResult` 代表上述同事务业务方法，要从另一个 Bean 调用）：

```java
@Component
class OrderCreatedListener {
    private final StockEventService service;
    OrderCreatedListener(StockEventService service) { this.service = service; }

    @KafkaListener(topics = "order-created", groupId = "inventory")
    public void onCreated(String payload) {
        service.applyAndRecordResult(payload);
        // 正常返回后容器提交 offset；抛出错误交由错误处理器。
    }
}
```

注意库存不足属于确定的业务拒绝，不应永远抛错重投。该情况要正常形成 StockRejected 结果事件；数据库不可用等基础设施错误才重试，超出预算按策略进入 DLT，监控并修复后重放。若库存事务提交后进程退出、offset 尚未提交，下次处理同 eventId 时唯一约束阻止重复扣减。

```yaml
spring:
  kafka:
    bootstrap-servers: ${KAFKA_BOOTSTRAP_SERVERS:localhost:9092}
    producer:
      acks: all
    consumer:
      enable-auto-commit: false
      auto-offset-reset: earliest
    listener:
      ack-mode: record
```

这是单条 listener 模式的配置。消费端默认字符串反序列化与生产端字符串序列化可显式配置，事务监听和批量监听的 offset 策略不同。 `earliest` 只在消费组没有可用 offset 时生效。生产 `acks=all` 要配合副本数、最小 ISR、重试策略等设置。

## 5. 与 Seata 有什么区别

| 方案 | 适用思想 |
|---|---|
| 本地事务 Outbox + 消息 | 跨服务最终一致，接受状态中间态 |
| Saga | 长事务分多步提交，失败执行补偿 |
| Seata AT/TCC | 在符合支持条件的场景协调分布式事务，需要理解全局锁、分支事务或预留/确认/取消 |
| Kafka 事务 | 在 Kafka 支持的 topic 消费-生产链路处理事务，不能自动保证任意外部数据库原子性 |

不主张所有跨服务操作都使用一个全局事务。根据业务是否能接受中间状态、失败能否补偿、延迟是否合理选方案。

## 6. 验收：主动复现故障

- 停 broker 后创建订单：预期订单保持 PENDING、Outbox 保留，恢复 broker 后再发送。
- 复制同一 eventId 的消息重投：库存只处理一次。
- 让消费事务提交前抛错：去重记录也回滚。
- 模拟结果事件乱序：订单更新加 `WHERE status='PENDING'`，过期事件不能覆盖终态；不一致时对账。

以上为核心模式，不是已接入完整 Kafka 集群的可执行项目。部署与 DLT 策略要按业务补齐。

[返回目录](/blog/java/microservice-guide) · [Java 本地事务](/blog/java/persistence-transactions)

- [Spring Kafka Listener](https://docs.spring.io/spring-kafka/reference/kafka/receiving-messages/listener-annotation.html)
- [Apache Kafka 设计文档](https://kafka.apache.org/documentation/#design)
- [Spring Cloud Alibaba 分布式事务](https://sca.aliyun.com/docs/2025.x/user-guide/seata/overview/)
