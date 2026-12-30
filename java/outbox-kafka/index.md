---
title: "07｜订单跨服务一致性：Outbox、Kafka 与幂等消费者"
date: "2026-12-30"
updatedAt: "2026-12-30T05:15:00Z"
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
  status text NOT NULL CHECK (status IN ('PENDING','CONFIRMED','REJECTED')),
  created_at timestamptz NOT NULL DEFAULT now()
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

        db.update("INSERT INTO orders(id,sku,qty,status) VALUES (?, ?, ?, 'PENDING')",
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

给订单写入提供入口（与第01篇模拟 GET Controller 共存；仅在本地练习，不经前面只读安全网关开放写入）：

```java
package demo.order;

import org.springframework.web.bind.annotation.*;
import org.springframework.http.HttpStatus;
import java.util.UUID;

@RestController
class CreateOrderController {
    private final OrderWriter writer;
    CreateOrderController(OrderWriter writer) { this.writer = writer; }
    record CreateRequest(String sku, int qty) {}
    record Created(UUID orderId, String status) {}

    @PostMapping("/orders")
    @ResponseStatus(HttpStatus.ACCEPTED)
    Created create(@RequestBody CreateRequest req) throws Exception {
        if (req.sku() == null || req.sku().isBlank() || req.qty() <= 0) {
            throw new org.springframework.web.server.ResponseStatusException(
                HttpStatus.BAD_REQUEST, "invalid order");
        }
        return new Created(writer.create(req.sku(), req.qty()), "PENDING");
    }
}
```

HTTP 202 表示业务已受理，不等于库存确认。真实 GET 查询从订单库读取状态，不再使用第01篇的模拟固定 PENDING 返回值。

## 3. 发布器重复发送是可接受的

简化实现：单进程定时获取未发送记录，使用 KafkaTemplate 发送，等待 broker 确认后记录 sent_at；发送失败保留记录供下次尝试。生产多进程可使用租约领取、有限批量加重试退避或 Debezium CDC，而不是持有 DB 行锁等待网络。不要因为已确认就删除全部审计信息。

```java
package demo.order;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.scheduling.annotation.Scheduled;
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

    record Event(UUID id, UUID orderId, String type, String payload) {}

    // 每次结束后等待 1 秒；仅单实例运行，生产需领取机制。
    @Scheduled(fixedDelay = 1000)
    public void publishBatch() throws Exception {
        var rows = db.query("""
            SELECT id, aggregate_id, event_type, payload FROM outbox
            WHERE sent_at IS NULL
            ORDER BY created_at LIMIT 100
            """, (rs, i) -> new Event(rs.getObject("id", UUID.class),
                rs.getObject("aggregate_id", UUID.class), rs.getString("event_type"),
                rs.getString("payload")));

        for (Event e : rows) {
            String topic = switch (e.type()) {
                case "OrderCreated" -> "order-created";
                case "StockReserved", "StockRejected" -> "stock-result";
                default -> throw new IllegalStateException("unknown event type");
            };
            kafka.send(topic, e.orderId().toString(), e.payload())
                 .get(3, TimeUnit.SECONDS);
            db.update("UPDATE outbox SET sent_at=now() WHERE id=?", e.id());
        }
    }
}
```

两个应用入口加 `@EnableScheduling`，库存服务复制一份此 Publisher 至自己的包（只连自己的库存库），库存库创建同结构 outbox 表。本例不再通过额外 HTTP 路径直接扣减同一订单，以免形成两个独立预留流程。若发布某条未知或故障事件，简化批处理会反复在该位置失败；生产需记录失败次数、隔离无效事件并告警，不可直接清除事件。

可能在 broker 确认成功后、sent_at 更新前崩溃。恢复后会再次发送同一 eventId。这种至少一次处理要求消费者幂等。发送超时也可能只是 ACK 丢失，不能认定 broker 没有收到。

## 4. 消费方的事务与 offset

库存库保留第06篇的 `stock` 表，并创建自己的 `outbox` 以及库存决策表。决策表同时承担消费去重（等价于 inbox/processed_event）和预留结果记录的责任。订单 ID 与事件 ID 都唯一，避免相同订单误用新的事件 ID 重复扣减。

```sql
CREATE TABLE stock_decision (
  order_id uuid PRIMARY KEY,
  source_event_id uuid UNIQUE NOT NULL,
  sku text NOT NULL,
  qty int NOT NULL CHECK (qty > 0),
  status text NOT NULL CHECK (status IN ('PENDING','CONFIRMED','REJECTED'))
);
```

下面实现同一个事务内的决策、原子库存扣减、结果 Outbox，**库存不足是正常业务拒绝而非重试错误**。事务的条件更新与第06篇原理相同，这里用决策表作为该异步流程的预留事实，不再另外调用 ReservationService。订单事件字段与发送方 record 保持一致。

```java
package demo.inventory;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.UUID;

@Service
public class StockEventService {
    private final JdbcTemplate db;
    private final ObjectMapper json;
    StockEventService(JdbcTemplate db, ObjectMapper json) {
        this.db = db; this.json = json;
    }
    record Created(UUID eventId, UUID orderId, String sku, int qty) {}
    record Result(UUID eventId, UUID orderId, String sku, int qty, String status) {}

    @Transactional(rollbackFor = Exception.class)
    public void applyAndRecordResult(String payload) throws Exception {
        Created e = json.readValue(payload, Created.class);
        if (e.eventId() == null || e.orderId() == null || e.sku() == null
                || e.sku().isBlank() || e.qty() <= 0) {
            throw new IllegalArgumentException("invalid order event");
        }
        int inserted = db.update("""
            INSERT INTO stock_decision(order_id,source_event_id,sku,qty,status)
            VALUES (?,?,?,?,'PENDING') ON CONFLICT DO NOTHING
            """, e.orderId(), e.eventId(), e.sku(), e.qty());
        if (inserted == 0) {
            // 检查确为同一请求，而不是 ID 冲突；另一 eventId 也不得重复扣减。
            Long same = db.queryForObject("""
                SELECT count(*) FROM stock_decision
                WHERE order_id=? AND source_event_id=? AND sku=? AND qty=?
                """, Long.class, e.orderId(), e.eventId(), e.sku(), e.qty());
            if (same == null || same != 1) {
                throw new IllegalArgumentException("event/id conflict");
            }
            return;
        }
        int changed = db.update("""
            UPDATE stock SET available=available-?
            WHERE sku=? AND available>=?
            """, e.qty(), e.sku(), e.qty());
        String status = changed == 1 ? "CONFIRMED" : "REJECTED";
        db.update("UPDATE stock_decision SET status=? WHERE order_id=?",
                status, e.orderId());
        UUID resultId = UUID.randomUUID();
        String result = json.writeValueAsString(new Result(resultId,
                e.orderId(), e.sku(), e.qty(), status));
        db.update("""
            INSERT INTO outbox(id,aggregate_id,event_type,payload) VALUES (?,?,?,?)
            """, resultId, e.orderId(), changed == 1 ? "StockReserved" : "StockRejected", result);
    }
}
```

监听器必须调用独立 Bean 的事务方法。当数据库出错时，决策、扣减和结果事件一起回滚，下一次消费可以再次执行。

```java
package demo.inventory;

import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Component;

@Component
class OrderCreatedListener {
    private final StockEventService service;
    OrderCreatedListener(StockEventService service) { this.service = service; }

    @KafkaListener(topics = "order-created", groupId = "inventory")
    public void onCreated(String payload) throws Exception {
        service.applyAndRecordResult(payload);
        // 正常返回后容器提交 offset；抛出错误交由错误处理器。
    }
}
```

订单消费结果时同样使用事务。以下结果 Listener 由容器调用，通过 Spring 的 transaction advisor 执行一个 DB 事务；没有使用 Kafka 事务。如果订单状态已更新而 offset 还未提交，重复结果不会再次改变订单。

```java
package demo.order;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;
import java.util.UUID;

@Component
class StockResultListener {
    private final JdbcTemplate db;
    private final ObjectMapper json;
    StockResultListener(JdbcTemplate db,ObjectMapper json) {
        this.db=db; this.json=json;
    }
    record Result(UUID eventId,UUID orderId,String sku,int qty,String status) {}

    @KafkaListener(topics="stock-result", groupId="order")
    @Transactional(rollbackFor=Exception.class)
    public void onResult(String payload) throws Exception {
        Result e = json.readValue(payload,Result.class);
        if (!("CONFIRMED".equals(e.status()) || "REJECTED".equals(e.status()))) {
            throw new IllegalArgumentException("invalid result status");
        }
        int updated = db.update("""
            UPDATE orders SET status=? WHERE id=? AND sku=? AND qty=? AND status='PENDING'
            """, e.status(),e.orderId(),e.sku(),e.qty());
        if (updated==0) {
            Long same = db.queryForObject("""
                SELECT count(*) FROM orders WHERE id=? AND sku=? AND qty=? AND status=?
                """, Long.class,e.orderId(),e.sku(),e.qty(),e.status());
            if (same==null || same!=1) throw new IllegalStateException("order result conflict");
        }
    }
}
```

订单缺失、SKU/数量不符或终态矛盾时抛出异常，超出恢复重试后进入 DLT 并对账。若库存事务提交后进程退出、offset 尚未提交，下次处理同 eventId 时唯一约束阻止重复扣减。

```yaml
spring:
  kafka:
    bootstrap-servers: ${KAFKA_BOOTSTRAP_SERVERS:localhost:9092}
    producer:
      acks: all
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer
    consumer:
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      enable-auto-commit: false
      auto-offset-reset: earliest
    listener:
      ack-mode: record
```

这是单条 listener 模式，明确按字符串序列化/反序列化，事务监听和批量监听的 offset 策略不同。 `earliest` 只在消费组没有可用 offset 时生效。生产 `acks=all` 要配合副本数、最小 ISR、重试策略等设置。

### 分区、消费组与重试 / 死信

Topic 是消息分类，partition 是有序日志，offset 是消息在分区内的位置。同一 group 下每个分区同时由最多一个消费者负责，同一 topic 的其他 group 可以各自独立消费。发送时使用 `orderId` 为 key，使同一订单的事件通常落到同一分区（分区数量变化时要考虑重新映射）；Kafka 不提供不同分区间全局顺序，异步发布、跨 topic 或重试转发也可能打乱业务事件时序，需要状态机或版本号兜底。

使用下面的 Spring Kafka 3.3 非事务单条 listener 处理器（两个服务都可配置）。预先创建 `order-created`、`stock-result` 及对应 `.DLT`；按默认映射，DLT 分区数不得少于原 topic。

```java
import org.springframework.context.annotation.*;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.listener.*;
import org.springframework.util.backoff.FixedBackOff;

@Configuration
class KafkaFailurePolicy {
    @Bean
    CommonErrorHandler kafkaErrorHandler(KafkaTemplate<String, String> kafka) {
        var recoverer = new DeadLetterPublishingRecoverer(kafka);
        recoverer.setFailIfSendResultIsError(true);
        var handler = new DefaultErrorHandler(recoverer, new FixedBackOff(1000L, 2L));
        handler.addNotRetryableExceptions(IllegalArgumentException.class);
        return handler;
    }
}
```

瞬时故障最多重试 2 次（合计 3 次处理），仍失败才转死信；无效输入直接转。DLT 发布出错时继续抛异常，不应假设消息已安全恢复或提交 offset。消费 JSON 由业务代码 ObjectMapper 处理，JSON 格式错误应分类为不可重试（例如转换成 IllegalArgumentException）。阻塞式重试保留分区顺序但阻挡后续消息；非阻塞 retry-topic 允许后续消息先处理，不能保证原顺序。死信须监控、调查并按原 eventId 重放，DB 已提交的重复消息依旧幂等。

## 5. 与 Seata 有什么区别

| 方案 | 适用思想 |
|---|---|
| 本地事务 Outbox + 消息 | 跨服务最终一致，接受状态中间态 |
| Saga | 长事务分多步提交，失败执行补偿 |
| Seata AT/TCC | 在符合支持条件的场景协调分布式事务，需要理解全局锁、分支事务或预留/确认/取消 |
| Kafka 事务 | 在 Kafka 支持的 topic 消费-生产链路处理事务，不能自动保证任意外部数据库原子性 |

不主张所有跨服务操作都使用一个全局事务。根据业务是否能接受中间状态、失败能否补偿、延迟是否合理选方案。

## 6. 验收：主动复现故障

启动前按 Kafka 官方版本文档在本地部署 broker；两个数据库分别执行自身迁移；给服务配置相同 bootstrap 地址与不同数据源，创建上述 4 个 topic，先启动库存再启动订单。在没有鉴权的局部学习环境请求：

```bash
curl -X POST http://localhost:8081/orders \
  -H 'Content-Type: application/json' \
  -d '{"sku":"A100","qty":1}'
```

取得 orderId 后，用数据库分别查看 orders、outbox、stock、stock_decision 状态：

- 停 broker 后创建订单：预期订单保持 PENDING、Outbox 保留，恢复 broker 后再发送。
- 复制同一 eventId 的消息重投：库存只处理一次。
- 让消费事务提交前抛错：去重记录也回滚。
- 模拟结果事件乱序：订单更新加 `WHERE status='PENDING'`，过期事件不能覆盖终态；不一致时对账。

以上实现了关键事件发送、库存去重事务、结果消费与错误处理。独立数据源、Kafka 运行环境、迁移与正式鉴权仍须按项目配置；这不是经过完整端到端运行验证的生产项目。

[返回目录](/blog/java/microservice-guide) · [Java 本地事务](/blog/java/persistence-transactions)

- [Spring Kafka 3.3 错误处理](https://docs.spring.io/spring-kafka/reference/3.3/kafka/annotation-error-handling.html)
- [Spring Boot Kafka 配置](https://docs.spring.io/spring-boot/3.5/reference/messaging/kafka.html)
- [Spring Kafka Listener](https://docs.spring.io/spring-kafka/reference/kafka/receiving-messages/listener-annotation.html)
- [Apache Kafka 设计文档](https://kafka.apache.org/documentation/#design)
- [Spring Cloud Alibaba 分布式事务](https://sca.aliyun.com/docs/2025.x/user-guide/seata/overview/)
