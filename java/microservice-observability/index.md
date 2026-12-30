---
title: "10｜微服务观测：Actuator、Prometheus 指标与分布式 Trace"
date: "2026-12-30"
updatedAt: "2026-12-30T05:15:00Z"
author: "Admin"
summary: "掌握健康检查、指标、日志和链路追踪的分工，使用 Micrometer 为订单调用增加可观察性。"
tags: "Actuator,Micrometer,Prometheus,OpenTelemetry,可观测性"
---

# 服务出故障时，你真正需要知道什么？

当用户说下单接口卡住，首先要知道是所有用户都慢，还是某个特定请求慢，再确定问题在 Gateway、订单逻辑、数据库还是库存 Feign。三个观察角度各有分工。

![同一个请求的指标、日志和链路](./flow.svg)

## 1. Actuator 与指标

依赖：

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

在订单和库存服务中追加配置：

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,prometheus
  endpoint:
    health:
      probes:
        enabled: true
      show-details: never
  metrics:
    distribution:
      percentiles-histogram:
        "http.server.requests": true
```

只在监控网络暴露管理端点，并配置适当认证与网络访问策略，不能把 heapdump、env、shutdown 等任意开放公网。

```bash
curl http://localhost:8081/actuator/health
curl http://localhost:8081/actuator/health/liveness
curl http://localhost:8081/actuator/prometheus
```

liveness 表示进程是否需要重启，readiness 表示是否可以接收流量。对数据库断开等外部依赖不能一概放进 liveness，否则大量实例可能同时重启。是否将某依赖纳入 readiness 亦需结合服务降级设计。

## 2. Prometheus 怎么采集

Prometheus 定期拉取每个服务的 metrics endpoint。以下仅为宿主机上运行 Prometheus 的本地练习配置；容器中不能直接把宿主服务地址写成 localhost。

```yaml
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: shops
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["localhost:8081", "localhost:8082"]
```

先请求几次业务 API，让指标生成，再在 Prometheus/Grafana 上查看每秒请求数和 5xx 错误率：

```promql
sum(rate(http_server_requests_seconds_count[5m])) by (instance)
```

```promql
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) by (instance)
/
sum(rate(http_server_requests_seconds_count[5m])) by (instance)
```

没有样本时分母为空或为零，仪表盘应将其标识为无数据，不能默认 0%。P95 是 95% 请求耗时不超过的近似分位值，可使用直方图计算：

```promql
histogram_quantile(0.95,
  sum(rate(http_server_requests_seconds_bucket[5m])) by (le, instance))
```

注意指标名称取决于 registry 版本和配置，用实际输出确认。避免用用户 ID、订单 ID、随机 trace ID 作为指标标签，否则标签数量会膨胀，增加开销。

### 业务指标别只依赖 HTTP 状态

在订单写入事务已经提交并返回之后，可用 `MeterRegistry.counter("shop.order.accepted").increment()`，在库存查询异常分类处记录 `shop.inventory.unavailable`，用低基数标签（如结果类型）。也可用 `Timer` 记录发布器批处理耗时。计数只用来观测趋势，不应被当作财务或库存事实；按业务状态核对数据库。重要指标还包括未发布 Outbox 最老记录年龄、待确认 PENDING 数、Kafka consumer lag 和任务执行失败数。

## 3. 分布式 Trace

单条请求转发时，网关生成或受控接收 trace context，通过 HTTP header（如 W3C Trace Context 的 `traceparent`）传播给 order-service、inventory-service。每个服务形成 span 记录自身耗时。Trace ID 相同表示相关操作在同一追踪链上，并不代表跨服务共用 Java 线程。

Spring Boot 3.5 的 Micrometer Tracing + OpenTelemetry 示例：

```xml
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
  <groupId>io.opentelemetry</groupId>
  <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
<dependency>
  <groupId>io.github.openfeign</groupId>
  <artifactId>feign-micrometer</artifactId>
</dependency>
```

```yaml
management:
  tracing:
    sampling:
      probability: 1.0  # 仅本地实验用；生产考虑容量与隐私
  otlp:
    tracing:
      endpoint: ${OTLP_TRACE_ENDPOINT:http://localhost:4318/v1/traces}
```

需预先部署支持 OTLP HTTP 的 Collector 或后端（如 Jaeger 等适配后端）并配置合法的导出地址。运行时查看 Feign 是否使用 Observation 能力、对应版本是否开启特定 instrument。对 Kafka 异步链路，消息头的传播和消费端观察需分别启用并验证；业务 eventId/orderId 用于跨重试关联，不能假设异步任务继承原 Java ThreadLocal。自己手工 new HTTP 客户端可能丢失传播，优先使用框架自动配置构建器。

## 4. 业务日志怎么写

```java
private static final org.slf4j.Logger log =
        org.slf4j.LoggerFactory.getLogger(OrderService.class);

// 示例：在 OrderService 的业务方法中
log.info("order status changed: orderId={}, status={}", orderId, status);
```

Micrometer Tracing 可在日志中增加 trace/span correlation ID。订单 ID 用于业务关联，Trace ID 用于技术链路，两者解决不同问题。记录错误时保留必要上下文与异常堆栈，但别输出完整 Authorization、密码、地址等敏感值。

**实操验收**：重启三服务，向网关发一次库存查询（若启用了 JWT，带有效 read token）。在日志找到 trace ID，去 Trace 后端查同 ID 的 Gateway→Order→Inventory span；若缺失某段，验证 Feign Observation 和 traceparent 传播，不要手工拼接 trace ID 代替框架。随后停止库存服务重复请求，比较 503 比例与 span 错误标记。采样率调低后，并非每个请求都有可搜索的完整 Trace，因此排障仍依赖指标与结构化日志。

## 5. 一个故障排查流程

| 观察现象 | 下一步 |
|---|---|
| 所有实例错误率突然升高 | 看网关/上游部署与配置变更 |
| 一台订单实例 P95 很高 | 查 JVM GC、CPU、线程、连接池 |
| Trace 中库存 span 耗时长 | 检查库存服务与数据库 |
| Kafka lag 上升 | 检查消费者处理时间、错误重试、分区与消费者分配 |
| Outbox 未发送数量增长 | 检查发布器、broker 连通与最老事件年龄 |

告警同时关注请求量（Traffic）、错误率（Errors）、时延（Latency）与资源饱和（Saturation），并设置“持续超过阈值一定时间”的条件，配合流量和基线，避免短暂抖动造成告警风暴。当监控不足，不要凭一条日志就断定根因。

[返回目录](/blog/java/microservice-guide)

- [Spring Boot 3.5 Actuator Metrics](https://docs.spring.io/spring-boot/3.5/reference/actuator/metrics.html)
- [Spring Boot 3.5 Tracing](https://docs.spring.io/spring-boot/3.5/reference/actuator/tracing.html)
- [Spring Boot 3.5 Observability](https://docs.spring.io/spring-boot/3.5/reference/actuator/observability.html)
