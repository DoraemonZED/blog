---
title: "08｜Redis 在微服务中的用法：缓存、过期、击穿与一致性"
date: "2026-12-30"
updatedAt: "2026-12-30T04:35:00Z"
author: "Admin"
summary: "为库存展示添加短 TTL 缓存，分析穿透、击穿、雪崩、写后删除的竞争窗口和分布式锁的边界。"
tags: "Redis,Spring Data Redis,缓存,并发"
---

# Redis 缓存不等于库存数据库

库存服务经常被商品详情页读取，查询远多于扣减。如果展示库存允许短时间陈旧，就可以让 Redis 缓存这一类读请求。最终下单是否成功仍以数据库的条件更新判定，不能依据缓存余量直接确认订单。

![读时缓存与写后失效](./flow.svg)

## 1. 添加 Spring Data Redis

在库存服务加入依赖：

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

启动本机隔离 Redis（练习可使用官方镜像，生产配置 ACL、持久化或高可用，以及合理的 maxmemory/eviction 策略）。不要把 6379 端口裸露到公网。

```yaml
spring:
  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:6379}
      timeout: 500ms
      connect-timeout: 500ms
```

有认证时通过环境变量 `SPRING_DATA_REDIS_PASSWORD` 和必要的用户名、TLS 连接配置注入；不要提交到 Git。Spring Boot 默认可自动配置 Lettuce 和 StringRedisTemplate。

## 2. Cache Aside 经典示例

沿用 [库存事务篇](/blog/java/persistence-transactions) 的 stock 表。这里把整数库存存成普通字符串，负一表示未找到 SKU，避免真实 0 库存和未找到混用。短 TTL 控制陈旧窗口，随机抖动降低大量键同一时刻失效风险。

```java
package demo.inventory;

import java.time.Duration;
import java.util.OptionalInt;
import java.util.concurrent.ThreadLocalRandom;
import org.springframework.dao.DataAccessException;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;

@Service
public class StockQueryCache {
    private final StringRedisTemplate redis;
    private final JdbcTemplate db;
    StockQueryCache(StringRedisTemplate redis, JdbcTemplate db) {
        this.redis = redis; this.db = db;
    }

    public OptionalInt get(String sku) {
        String key = "shop:stock:display:v1:" + sku;
        try {
            String cached = redis.opsForValue().get(key);
            if (cached != null) {
                int n = Integer.parseInt(cached);
                return n == -1 ? OptionalInt.empty() : OptionalInt.of(n);
            }
        } catch (DataAccessException | NumberFormatException cacheError) {
            // 可选缓存故障，允许回源；生产应统计、限流与告警。
        }

        var counts = db.query("SELECT available FROM stock WHERE sku=?",
                (rs, i) -> rs.getInt(1), sku);
        int available = counts.isEmpty() ? -1 : counts.getFirst();

        int ttl = available < 0 ? 5 :
                ThreadLocalRandom.current().nextInt(20, 31);
        try {
            redis.opsForValue().set(key, Integer.toString(available),
                    Duration.ofSeconds(ttl));
        } catch (DataAccessException cacheError) {
            // 缓存写入失败不改变数据库事实。
        }
        return available < 0 ? OptionalInt.empty() : OptionalInt.of(available);
    }

    public void evict(String sku) {
        redis.delete("shop:stock:display:v1:" + sku);
    }
}
```

注意输入 SKU 要经过格式/长度验证，避免非法请求创建无限多键。不可用缓存时的大量回源必须限流，不能依赖 catch 就认为系统一定健康。

## 3. 更新数据库时怎样失效缓存

常见步骤：提交数据库事务，再删除旧缓存。如果在事务提交前删缓存，读者可能回源读到旧数据库值并再次写入缓存。

在库存预留成功后发布 StockChanged 事件，并在提交成功阶段处理。例如用 `@TransactionalEventListener(phase = AFTER_COMMIT)` 触发本地失效（进程崩溃或 Redis 不可用时可能丢失失效动作），要求更高时使用 [Outbox](/blog/java/outbox-kafka) 可靠事件，订阅者按 SKU 删除缓存并可重试。

即便写后删除，也有并发读先查旧值、晚一拍 SET 缓存的竞争。短 TTL 可限制影响时间但不是强一致性；对更严格读场景可使用版本戳、可靠变更通知或直接查询数据库。

## 4. 三类常见问题

| 问题 | 典型原因 | 应对 |
|---|---|---|
| 穿透 | 查询大量不存在的 SKU | 输入校验、短负缓存、受控布隆过滤器 |
| 击穿 | 热点键过期，大量请求同时回源 | single-flight、后台刷新、读限额 |
| 雪崩 | 大批缓存同时过期 / Redis 不可用 | TTL 抖动、资源限额、高可用 |

布隆过滤器存在误判，不可用来直接证明某 SKU 必定存在；更新过滤器的时机也要设计。

## 5. 分布式锁和业务数据库

Redis `SET key token NX PX...` 可以构建租约式互斥；释放时必须原子校验 token（防止 A 锁过期后误删 B 的锁）。但是 GC 停顿、网络分区、锁过期都可能导致两个客户端认为自己可以继续工作。需要严格写入顺序时使用数据库条件更新、唯一键、fencing token 或更合适的协调服务，不因为 Redis 单次命令原子就把整个跨系统业务当成原子。

## 6. 实验

连续读取 A100，记录数据库实际查询次数，验证缓存命中；改变库存值后触发失效并再次读取。停止本地 Redis，验证业务读取可受控回源且不会错误扣减；再次启动 Redis，确认恢复。用 `TTL key` 查看过期时间，而不是生产环境执行阻塞式 `KEYS *`。

[返回目录](/blog/java/microservice-guide)

- [Spring Boot Redis 自动配置](https://docs.spring.io/spring-boot/3.5/reference/data/nosql.html)
- [Redis SET 命令](https://redis.io/docs/latest/commands/set/)
- [Redis 分布式锁文档](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/)
