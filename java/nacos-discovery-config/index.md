---
title: "02｜Nacos 注册中心与配置中心：服务如何找到对方"
date: "2026-12-30"
updatedAt: "2026-12-30T05:15:00Z"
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

本地使用 Docker（Bash/zsh，固定兼容标签；生成的随机密钥仅供本次容器使用）：

```bash
docker run -d --name shop-nacos \
  -e MODE=standalone -e NACOS_AUTH_ENABLE=true \
  -e NACOS_AUTH_TOKEN="$(openssl rand -base64 48)" \
  -e NACOS_AUTH_IDENTITY_KEY="$(openssl rand -hex 16)" \
  -e NACOS_AUTH_IDENTITY_VALUE="$(openssl rand -hex 16)" \
  -p 127.0.0.1:18080:8080 -p 127.0.0.1:8848:8848 \
  -p 127.0.0.1:9848:9848 \
  -v shop-nacos-data:/home/nacos/data \
  nacos/nacos-server:v3.0.3
docker logs --tail 100 shop-nacos
```

在浏览器打开 `http://localhost:18080/index.html`，初始化管理员口令、创建命名空间和应用账户。已有容器直接 `docker start shop-nacos`，不要用新 token 重建已有数据的服务。

| 端口 | 作用 |
|---|---|
| 8080 | Nacos 3.x 管理控制台（可能与本例网关冲突，可映射宿主机 18080） |
| 8848 | HTTP API 端口 |
| 9848 | Java SDK 客户端 gRPC 连接 |
| 9849、7848 | 集群节点通信（不向普通客户端开放） |

为业务应用建立最低权限账户。本地容器与宿主机端口映射要同时考虑 8848 和 9848；如果修改主端口，客户端 gRPC 按主端口 +1000 计算。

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

**库存服务配置**：仅保留 discovery starter；复制上方 `spring.cloud.nacos.discovery`，应用名换成 `inventory-service`、端口改 8082，删除 `nacos.config` 与 `spring.config.import` 两部分。给配置读写和注册发现分别授予相应资源权限，不给应用管理员账户。

```bash
export NACOS_ADDR=127.0.0.1:8848
export NACOS_NAMESPACE='控制台创建的真实命名空间 ID'
export NACOS_USER='应用账号'
# 输入密码时不写进 shell 历史（Bash）
read -rs -p 'Nacos password: ' NACOS_PASSWORD; echo
export NACOS_PASSWORD
mvn -pl order-service,inventory-service -am clean package
```

在同样配置好环境变量的终端启动两服务。以上 Bash `read` 参数若用 zsh，可改为 `read -s 'NACOS_PASSWORD?Nacos password: '`。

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

### 服务实例的健康、临时与持久

- **临时实例（ephemeral）**：常用于 Spring Cloud 应用，Nacos 2.x 后 SDK 主要建立 gRPC 长连接，服务端依据连接生命周期管理运行时状态。进程崩溃后实例通常不是瞬间消失，可能在连接清理或局部同步窗口短暂残留；优雅关闭会主动注销。
- **持久实例**：由管理流程明确注册、跨服务端重启保留。其健康状态可由服务端主动探测维护；不是“永远健康的临时实例”。服务的临时/持久类型应保持一致。
- `healthy` 表示健康检查是否通过；`enabled` 表示是否允许接流量；`weight` 是选择实例时可使用的权重信息，具体负载均衡策略是否使用它取决于客户端。查到全量实例不等于实际发现视图。
- Nacos 自身健康与业务实例 readiness 是两回事：可达注册中心不表示库存数据库正常。Alibaba 2025.0 默认禁用 Nacos HealthIndicator；按需求打开 `spring.cloud.nacos.discovery.health-indicator.enabled` / `spring.cloud.nacos.config.health-indicator.enabled`（不代替业务健康检查）。

### CAP 讲的是出现网络分区时如何取舍

在存在分区（P）的前提下，一致性（C）要求读写满足预期一致语义，可用性（A）要求非故障节点继续响应。Nacos 临时发现状态走 Distro 的最终一致路径，更倾向可用性；持久实例元数据走强一致路径，依赖 Raft 多数派。配置中心有自己的持久化、通知和客户端快照机制，不能简单说所有配置读取都线性一致。SDK 可能靠已有实例列表/配置快照短暂运行，但无法保证缓存仍然正确；注册中心故障期间仍应遵守调用超时和熔断。不要把“AP/CP”理解成一键切换整个 Nacos 的所有能力。

验证：停止 8083 库存进程，在控制台观察实例状态、等待客户端列表刷新；8082 仍可正常调用。再关闭 Nacos，记录已启动调用方的行为和新启动应用的失败情况。不要把某次缓存可用当成永久保障。


## 5. 排查清单

1. 服务未出现：启动日志、SDK 连接、认证、group 和 namespace ID。
2. 注册成功却调用失败：注册的 IP 是否是调用方可达地址？特别注意宿主机与容器网络。
3. 配置不更新：Data ID 是否一致，refreshEnabled 是否开启，Bean 是否正确刷新。
4. 生产部署：开启认证、内网隔离、多节点集群与持久存储，避免把控制台和节点端口暴露公网。

[下一篇：Feign](/blog/java/feign-loadbalancer) · [返回目录](/blog/java/microservice-guide)

- [Spring Cloud Alibaba Nacos 2025.x 快速开始](https://sca.aliyun.com/docs/2025.x/user-guide/nacos/quick-start/)
- [Nacos 实例生命周期](https://www.nacos.io/en/docs/v3.2/manual/user/naming/instance-lifecycle/)
- [Nacos 健康、权重和元数据](https://www.nacos.io/en/docs/v3.2/manual/user/naming/health-and-metadata/)
- [Nacos 部署及端口](https://nacos.io/en/docs/latest/manual/admin/deployment/deployment-overview/)
