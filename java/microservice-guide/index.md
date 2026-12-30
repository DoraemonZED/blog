---
title: "Java 微服务实战地图｜Spring Boot、Spring Cloud 与中间件选型"
date: "2026-12-30"
updatedAt: "2026-12-30T05:15:00Z"
author: "Admin"
summary: "以一个简化订单系统串起常用组件：从独立服务到注册发现、网关、Feign、消息、任务调度和生产运维。"
tags: "Java,Spring Boot,Spring Cloud,微服务,学习路线"
---

# Java 微服务：从业务需求出发选组件

学习微服务最容易走偏的是把 Nacos、Kafka、Redis 当成必须集齐的技术清单。一个订单系统从单体发展到两个独立部署的服务时，哪些问题才真正需要这些组件？

![同步请求、异步事件与各自的数据边界](./flow.svg)

## 1. 一条业务链路

假设用户购买一件商品。前端向网关发送请求，网关路由到订单服务。订单服务可以通过 Feign 查询库存服务的可用库存，但查询结果不是扣减保证。真正的库存预留由库存服务在自己的数据库事务中执行。订单服务保存订单并发布事件，库存处理完成后再推动订单状态。

这套练习约定三个模块：`gateway`（8080）、`order-service`（8081）、`inventory-service`（8082）；Nacos 作为注册与配置服务。PostgreSQL 用独立数据库或 schema 账户隔离；Kafka、Redis、XXL-JOB 按需加入，不必第一天全装好。

| 问题 | 常见组件 | 实际用途 |
|---|---|---|
| HTTP 接口 | Spring Boot MVC | 参数校验、业务接口 |
| 找到另一个服务 | Nacos / LoadBalancer | 实例发现与客户端选址 |
| 外部统一入口 | Spring Cloud Gateway | 路由、鉴权 |
| 身份与权限 | Spring Security / OIDC | 校验令牌并限制具体用户操作 |
| 跨服务一致性 | Outbox / Saga / Seata | 设计中间态、幂等和补偿，不自动把多个数据库变成一个事务 |
| 调用其他服务 | OpenFeign | 以 Java 接口描述 HTTP 调用 |
| 上游变慢 / 流量突增 | Sentinel / Resilience4j | 限流、熔断、降级 |
| 持久化 | JDBC/MyBatis/JPA | 管理本地数据库事务 |
| 异步协作 | Kafka/RocketMQ/RabbitMQ | 跨服务事件、削峰 |
| 热点读 | Redis | 缓存、计数；非订单事实来源 |
| 定时执行 | @Scheduled / XXL-JOB | 周期任务、调度与日志 |
| 看见故障 | Actuator/Micrometer/OpenTelemetry | 健康、指标、链路跟踪 |
| 部署 | Docker Compose / Kubernetes | 进程、网络、配置与滚动更新 |

**启动顺序**：Nacos 和数据库先启动，再启动库存、订单与网关；Kafka、Redis、调度中心等只在进入对应练习后启动。组件故障不应假成功，例如库存查询失败和库存为零必须区分。

## 2. 学习顺序

**先建立最小闭环**

- [01｜单体拆分、Maven 模块与两个 HTTP 服务](/blog/java/microservice-foundations)
- [02｜Nacos 注册发现与配置中心](/blog/java/nacos-discovery-config)
- [03｜OpenFeign 与客户端负载均衡](/blog/java/feign-loadbalancer)
- [04｜Gateway 入口、路由与认证边界](/blog/java/gateway-security)

**再解决真实业务的可靠性**

- [05｜Sentinel 限流、熔断与超时](/blog/java/sentinel-resilience)
- [06｜库存扣减的并发事务：原子更新和幂等预留](/blog/java/persistence-transactions)
- [07｜订单跨库事务、Outbox 与 Kafka 幂等消费](/blog/java/outbox-kafka)
- [08｜Redis 缓存一致性与并发控制](/blog/java/redis-cache)
- [09｜XXL-JOB 分布式任务调度实战](/blog/java/xxl-job-scheduling)

**最后补齐工程能力**

- [10｜健康检查、指标、日志与链路追踪](/blog/java/microservice-observability)
- [11｜Docker Compose 部署、集成测试和故障排查](/blog/java/microservice-deployment)

另可先阅读已有的[渐进式落地指南](/blog/java/spring-boot-mircoservice)，再回到本目录做具体实验。

## 补充知识点：Java 工程基础

- [JDBC、MyBatis 与 JPA 的选型](/blog/java/data-access-choices)
- [Maven Reactor 与多模块构建](/blog/java/maven-reactor)
- [Spring 事务代理及常见失效场景](/blog/java/transaction-proxy)

## 3. 版本先于代码

为避免新旧教程的 starter 名称、配置前缀混用，这组文章使用 Java 21 与 Spring Boot 3.5 / Cloud 2025.0 / Cloud Alibaba 2025.0 版本线。官方兼容表的基准组合为 Boot 3.5.0、Cloud 2025.0.0、Alibaba 2025.0.0.0；这是可定位源码的教学起点，不代表推荐部署过时补丁。实际项目应依据官方兼容表更新整组补丁并测试。

如果选择 Boot 4.0，则从 Cloud 2025.1 / Alibaba 2025.1 兼容线开始。不能看到某个组件新版本便单独替换所有版本。示例中会标注只展示核心业务片段而非完整生产仓库的部分。

## 4. 验收清单

- 网关能正常路由且内部接口不直接向互联网开放。
- 库存服务启动两个实例后订单服务仍然使用服务名调用。
- 库存服务宕机，订单查询返回明确失败或未知，不谎报库存。
- 重复消费同一个事件不会重复扣减。
- 订单统计任务重复执行同一天时不重复累加，失败可补跑。
- 服务日志中能通过同一个 trace ID 关联一条请求。

组件越多，运行和治理成本越高。做完最小闭环，再按遇到的问题增加服务能力。

## 官方资料

- [Spring Boot 3.5 参考文档](https://docs.spring.io/spring-boot/3.5/index.html)
- [Spring Cloud Alibaba 官方版本关系](https://sca.aliyun.com/docs/2025.x/overview/version-explain/)
- [Spring Cloud 2025.0 发布列车](https://docs.spring.io/spring-cloud-release/reference/2025.0/index.html)
