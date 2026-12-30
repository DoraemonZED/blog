---
title: "11｜Docker Compose、集成测试与微服务上线排查清单"
date: "2026-12-30"
updatedAt: "2026-12-30T05:15:00Z"
author: "Admin"
summary: "理解容器 DNS 和端口、构建两个独立 JAR，使用 Testcontainers 验证真实数据库事务，建立可回滚的上线流程。"
tags: "Docker,Compose,Testcontainers,Spring Boot,部署"
---

# 在 IDE 里能跑，不等于容器里能跑

微服务开发常见问题并不是业务代码错，而是 `localhost` 语义、容器地址、注册 IP、数据库初始化、消息 broker 的 advertised listener 配置不一致。上线需要可重复的构建、验证和恢复。

![部署与回滚的基本流程](./flow.svg)

## 1. 每个服务一个镜像

从 [第01篇](/blog/java/microservice-foundations) 的 Maven 项目执行：

```bash
mvn clean verify
```

各服务得到自己的可执行 JAR。以 inventory-service 子目录为构建上下文，新建 Dockerfile：

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY target/inventory-service-1.0.0-SNAPSHOT.jar app.jar
USER 10001:10001
EXPOSE 8082
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

构建前确保 jar 已存在且可读。生产固定基础镜像 digest 或维护经过扫描的明确版本，并确保镜像运行用户有必要的可写目录。订单服务和网关采用相同方式，替换对应 JAR 名与端口。

## 2. 最小 Compose 网络

完整 Nacos/Kafka/Redis/数据库部署要参考相应官方示例；下面先练习两个第01篇尚未引入 Nacos 的最小 HTTP 应用，或者对 Feign 使用固定内部 URL 的本地 profile。不要将这段直接用于已经强依赖 Nacos 与数据库的配置。

```yaml
services:
  order:
    build: ./order-service
    ports:
      - "127.0.0.1:8081:8081"
    environment:
      SERVER_PORT: 8081
  inventory:
    build: ./inventory-service
    environment:
      SERVER_PORT: 8082
```

```bash
docker compose up -d --build
docker compose ps
docker compose logs --tail 100 order inventory
curl http://localhost:8081/orders/42
```

在同一个 Compose 网络中，order 访问 `http://inventory:8082`，不是 localhost:8082。localhost 在容器中表示当前容器自身。ports 用于将容器端口映射给宿主机，容器间走服务 DNS 不必额外 publish。网关才是面向外部的入口。

如果在宿主机运行 Docker Compose 中间件、IDE 启动 Java 服务，那么必须使用宿主机映射地址；若 Java 服务也进容器则使用服务名。生产只发布需要的入口端口（外部→Gateway），中间件保留私网连通。服务启动顺序不等于服务就绪顺序，Compose `depends_on` 默认只负责创建顺序；可为依赖配置真实 healthcheck、使用 `condition: service_healthy`，同时给应用保留重连退避或启动失败退出机制。依赖不能恢复时按 readiness 决定能否接收新流量。

升级为前面的 Nacos 方案时，应把 Nacos 也接入共同私网或配置可达的远端 Nacos 地址。数据库、Redis、Kafka 的容器间连接同理；Kafka 还要区别 broker bind 地址与向客户端发布的 advertised.listeners，避免客户端从 bootstrap 获得无法访问的宿主或内部地址。配置中心中不要保留 IDE 的 127.0.0.1。

## 3. 使用真实数据库做集成测试

有些 SQL 依赖 PostgreSQL 特性（例如 ON CONFLICT）；内存模拟或 H2 不能完全证明并发行为。Boot 3.5 与 Testcontainers 的集成可在测试时启动真实 PostgreSQL 容器。

测试依赖：

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-test</artifactId>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-testcontainers</artifactId>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>org.testcontainers</groupId>
  <artifactId>junit-jupiter</artifactId>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>org.testcontainers</groupId>
  <artifactId>postgresql</artifactId>
  <scope>test</scope>
</dependency>
```

Boot 3.5 管理的 Testcontainers 版本线对应以上依赖和 import；最新 Testcontainers 主要版本可能变更 artifact 名称。测试仅加载库存领域 Bean，避免依赖整个注册中心；在 inventory-service 测试包下编写。课前确保第06篇的 Flyway 依赖及 migration 存在；使用支持本机 Docker 的 Testcontainers 版本（由 Boot BOM 管理）。执行 `mvn -pl inventory-service -am test -Dtest=ReservationConcurrencyTest -Dsurefire.failIfNoSpecifiedTests=false` 复现。

```java
package demo.inventory;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.jdbc.JdbcTest;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.springframework.context.annotation.Import;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.transaction.annotation.*;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.*;
import java.util.UUID;
import java.util.concurrent.*;
import static org.assertj.core.api.Assertions.assertThat;

@JdbcTest(properties = {
    "spring.cloud.nacos.discovery.enabled=false",
    "spring.cloud.nacos.config.enabled=false",
    "spring.cloud.nacos.config.import-check.enabled=false"
})
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Import(ReservationService.class)
@Testcontainers
@Transactional(propagation = Propagation.NOT_SUPPORTED)
class ReservationConcurrencyTest {
    @Container @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16");

    @Autowired JdbcTemplate db;
    @Autowired ReservationService reservations;

    @Test
    void oneUnitCannotBeReservedTwice() throws Exception {
        // 假设第06篇 stock / reservation 迁移已由 Flyway 自动执行。
        db.update("INSERT INTO stock(sku,available) VALUES ('TEST',1)");
        CountDownLatch start = new CountDownLatch(1);
        try (ExecutorService pool = Executors.newFixedThreadPool(2)) {
            Callable<Boolean> attempt = () -> {
                start.await();
                try { reservations.reserve(UUID.randomUUID(), "TEST", 1); return true; }
                catch (IllegalStateException notEnough) { return false; }
            };
            Future<Boolean> a = pool.submit(attempt);
            Future<Boolean> b = pool.submit(attempt);
            start.countDown();
            assertThat(a.get(5, TimeUnit.SECONDS))
                    .isNotEqualTo(b.get(5, TimeUnit.SECONDS));
        }
        assertThat(db.queryForObject(
            "SELECT available FROM stock WHERE sku='TEST'", Integer.class)).isZero();
        assertThat(db.queryForObject(
            "SELECT count(*) FROM reservation WHERE sku='TEST'", Long.class))
            .isEqualTo(1L);
    }
}
```

若启用了集中配置，把该测试放在不导入 Nacos 的本地 test profile，使用独立迁移数据库并从测试配置移除非 optional 的外部配置导入。默认 @JdbcTest 会开启测试事务；这里关闭外层测试事务，让线程间提交与锁行为真实发生。重复测试时使用独立 SKU 或清理测试数据，不能清理生产库。此测试需 Docker 和前面章节的 Bean/Flyway 迁移文件；不是一个单文件即运行的项目。

## 4. CI/CD 最小流程

1. 编译、单元及真实数据库集成测试通过。
2. 为每个 JAR 构建不可变镜像，使用提交 SHA 标记。
3. 先应用兼容旧版本的迁移（expand），验证升级前后都能读写；避免直接删除旧字段。
4. 启动新实例，检查 readiness、业务 smoke test。
5. 切换流量，监测错误率与延迟。失败先恢复旧镜像；数据库有不可逆变化时不能假设代码回滚就能恢复数据，需要专门迁移和备份策略。

Compose 适合单机或本地实验；真正多机调度、滚动部署、弹性能力可根据业务规模考虑 Kubernetes。不断自动拉取 latest 镜像不是可控发布。

### 发布与故障的观察动作

```bash
docker compose ps
docker compose logs --since=10m --tail=150 order
docker compose exec order printenv SERVER_PORT
docker stats --no-stream
```

查看服务容器内 DNS 和端口是否可达；精简 JRE 镜像不一定安装 curl/nc/getent，可在同一项目网络内启动经过认可的临时诊断容器执行诊断，而不修改生产镜像。不要在公开日志/截图中输出全部环境变量，以免泄露令牌和口令。若出现 OOMKilled，检查容器内存限制与 JVM 最大堆之间的关系，同时预留 Metaspace、线程栈与直接内存空间，不能把 Xmx 直接设为容器全部内存。

## 5. 实际故障速查表

| 报错或现象 | 先检查什么 |
|---|---|
| UnknownHostException | 宿主机与容器 DNS 是否混用 |
| Connection refused | IP/端口、服务启动顺序 |
| Nacos 有实例但 Feign 连接失败 | 注册 IP、gRPC、实例可达性 |
| Kafka bootstrap 能连但后续超时 | advertised.listeners |
| 数据库迁移失败 | 迁移历史、账户权限、版本 |
| 容器重建后数据丢失 | 持久卷是否挂载到正确路径 |
| 单实例发布成功但请求幂等失败 | 重试、并发、事务和重复消息测试 |

学习微服务不是在部署文件中堆组件，而是让一次真实业务请求在成功、超时、重试、升级等不同情况下都有明确结果。

[返回目录](/blog/java/microservice-guide)

- [Spring Boot 3.5 Testcontainers](https://docs.spring.io/spring-boot/3.5/reference/testing/testcontainers.html)
- [Docker Compose networking](https://docs.docker.com/compose/how-tos/networking/)
- [Spring Boot 容器镜像部署](https://docs.spring.io/spring-boot/reference/packaging/container-images/index.html)
