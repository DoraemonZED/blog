---
title: "02｜Nacos 注册中心与配置中心：服务如何找到对方"
date: "2026-12-30"
updatedAt: "2026-12-30T04:35:00Z"
author: "Admin"
summary: "解释服务名、实例、命名空间和心跳，通过 Nacos 3.x 注册两个服务并实现配置动态刷新。"
tags: "Spring Cloud Alibaba,Nacos,注册中心,配置中心"
---

# Nacos：服务发现和配置管理并不相同

订单服务想请求库存接口，地址最初是 `localhost:8082`。然而上线后库存服务可能有两个实例。把地址写死会使每次扩容都依赖订单服务重启。

Nacos 有两类能力：注册发现解决“服务在哪里”；配置中心解决“配置值由谁维护、怎样变化”。

![查询注册目录与实际调用的区别](./flow.svg)

## 1. 启动本地 Nacos

沿用 [第01篇](/blog/java/microservice-foundations) 的版本线。根据官方兼容表，Alibaba 2025.0.0.0 对应 Nacos 3.0.3。下载同版本发行包或按 [Nacos Docker 指南](https://nacos.io/docs/v3.0/quickstart/quick-start-docker/) 配置单机练习环境。Nacos 3.x 的控制台默认端口与 API 端口不同；本机练习只绑定回环地址。

| 端口 | 作用 |
|---|---|
| 8080 | Nacos 3.x 管理控制台（可能与本例网关冲突，可映射宿主机 18080） |
| 8848 | HTTP API 端口 |
| 9848 | Java SDK 客户端 gRPC 连接 |
| 9849、7848 | 集群节点通信（不向普通客户端开放） |

按官方文档初始化管理员口令、鉴权 token 和服务端身份配置，不使用公开默认凭据。为业务应用建立最低权限账户。本地容器与宿主机端口映射要同时考虑 8848 和 9848；如果修改主端口，客户端 gRPC 按主端口 +1000 计算。

## 2. 服务注册

在 `order-service` 与 `inventory-service` 中添加两个 starter：

```xml
<dependency>
  <groupId>com.alibaba.cloud</groupId>
  <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
<dependency>
  <groupId>com.alibaba.cloud</groupId>
  <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
</dependency>
```

订单服务的 application.yml 如下，两个服务都使用 discovery。库存服务不读取订单配置，可去掉 config starter 或导入自己专属的配置。

```yaml
spring:
  application:
    name: order-service
  cloud:
    nacos:
      discovery:
        server-addr: ${NACOS_ADDR:127.0.0.1:8848}
        username: ${NACOS_USER}
        password: ${NACOS_PASSWORD}
        namespace: ${NACOS_NAMESPACE}
        group: SHOP
      config:
        server-addr: ${NACOS_ADDR:127.0.0.1:8848}
        username: ${NACOS_USER}
        password: ${NACOS_PASSWORD}
        namespace: ${NACOS_NAMESPACE}
  config:
    import:
      - "nacos:order-service.yaml?group=SHOP&refreshEnabled=true"
server:
  port: 8081
```

先在控制台创建命名空间并将真实 namespace ID 设为环境变量（不是显示名称），再创建 `SHOP` 分组的 `order-service.yaml`。配置中心和注册中心的 namespace、group 是各自的隔离维度，不会因为应用名相同就自动对应。

```yaml
shop:
  max-items: 10
```

现代 Spring Cloud Alibaba 推荐 `spring.config.import`。这里没有使用 `optional:nacos:`，表示启动时缺少重要配置应及时失败；只有真的允许默认值时才把导入设为 optional。新版勿照搬旧版 bootstrap.yml。

## 3. 动态配置读取

在订单服务中加入独立的诊断 Controller：

```java
package demo.order;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.cloud.context.config.annotation.RefreshScope;
import org.springframework.web.bind.annotation.*;

@RefreshScope
@RestController
public class LimitController {
    @Value("${shop.max-items}")
    private int maxItems;

    @GetMapping("/internal/limits")
    public int maxItems() {
        return maxItems;
    }
}
```

启动后执行 `curl http://localhost:8081/internal/limits`，预期 10。在 Nacos 控制台编辑配置值为 20，再次请求，预期更新为 20。对于复杂配置，优先绑定 `@ConfigurationProperties` 并进行范围校验；不能假设所有缓存对象或数据源连接均会立刻安全地重建。

## 4. 实例列表如何使用

启动库存服务两次：

```bash
java -jar inventory-service/target/inventory-service-1.0.0-SNAPSHOT.jar
java -jar inventory-service/target/inventory-service-1.0.0-SNAPSHOT.jar --server.port=8083
```

同一个服务名下可以看到两个实例。健康检测、连接状态及注册详情影响实例能否被发现。订单服务使用 discovery client 获取符合 namespace/group 的实例，由 LoadBalancer 选择一个。业务请求直接发送到实例，并不会每次穿过 Nacos。

配置数据与运行时临时实例一致性需求不同。不要笼统说整个 Nacos 等于 AP 或 CP：临时实例发现通常倾向可用性，持久实例与配置数据有另外的处理协议；具体语义按部署模式及版本文档理解。

## 5. 排查清单

1. 服务未出现：启动日志、SDK 连接、认证、group 和 namespace ID。
2. 注册成功却调用失败：注册的 IP 是否是调用方可达地址？特别注意宿主机与容器网络。
3. 配置不更新：Data ID 是否一致，refreshEnabled 是否开启，Bean 是否正确刷新。
4. 生产部署：开启认证、内网隔离、多节点集群与持久存储，避免把控制台和节点端口暴露公网。

[下一篇：Feign](/blog/java/feign-loadbalancer) · [返回目录](/blog/java/microservice-guide)

- [Spring Cloud Alibaba Nacos 2025.x 快速开始](https://sca.aliyun.com/docs/2025.x/user-guide/nacos/quick-start/)
- [Nacos 部署及端口](https://nacos.io/en/docs/latest/manual/admin/deployment/deployment-overview/)
