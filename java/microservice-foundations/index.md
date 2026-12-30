---
title: "01｜从单体到微服务：Maven 多模块、服务边界与最小 HTTP 系统"
date: "2026-12-30"
updatedAt: "2026-12-30T05:15:00Z"
author: "Admin"
summary: "区分 Maven 模块与可运行微服务，搭建订单和库存两个独立的 Spring Boot 应用。"
tags: "Java,Spring Boot,Maven,微服务"
---

# 先跑通两个服务，再考虑注册中心

一个 Maven 模块不等于一个微服务。假如 `common` 模块只提供工具类，它最终会被打进其他应用的依赖，不需要单独启动。微服务是独立进程，有自己的接口和部署生命周期。

![Maven 聚合与运行时通信](./flow.svg)

## 1. 什么时候值得拆分

订单、库存更新频率、团队、负载不同，可以分别发布。但如果单体只有一位开发者，拆分反而增加网络错误、数据一致性和监控工作。先在单体建立清晰模块边界，再拆真正需要独立变更的服务。

本例目录：

```text
shop/
  pom.xml                 # parent / aggregator
  order-service/
    pom.xml
    src/main/java/demo/order/
  inventory-service/
    pom.xml
    src/main/java/demo/inventory/
  gateway/                # 第04篇再实现
```

## 2. Maven 根 POM

下面的基准版本配套关系来自 Spring Cloud Alibaba 的官方兼容表；学习可复现，生产按兼容关系升级补丁。

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.0</version>
    <relativePath/>
  </parent>
  <groupId>demo</groupId>
  <artifactId>shop</artifactId>
  <version>1.0.0-SNAPSHOT</version>
  <packaging>pom</packaging>
  <properties>
    <java.version>21</java.version>
    <spring-cloud.version>2025.0.0</spring-cloud.version>
    <spring-cloud-alibaba.version>2025.0.0.0</spring-cloud-alibaba.version>
  </properties>
  <modules>
    <module>order-service</module>
    <module>inventory-service</module>
  </modules>
  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-dependencies</artifactId>
        <version>${spring-cloud.version}</version>
        <type>pom</type><scope>import</scope>
      </dependency>
      <dependency>
        <groupId>com.alibaba.cloud</groupId>
        <artifactId>spring-cloud-alibaba-dependencies</artifactId>
        <version>${spring-cloud-alibaba.version}</version>
        <type>pom</type><scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>
</project>
```

BOM 管理兼容版本，但不自动把依赖加到子模块。两个子模块各自创建 POM；订单服务只需把下面 artifactId 换成 `order-service`。网关后续应使用 WebFlux starter，而不是此处 MVC starter。

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <parent>
    <groupId>demo</groupId>
    <artifactId>shop</artifactId>
    <version>1.0.0-SNAPSHOT</version>
  </parent>
  <artifactId>inventory-service</artifactId>
  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
  </dependencies>
  <build>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
    </plugins>
  </build>
</project>
```

## 3. 两个应用的入口

库存服务先返回模拟的数据：

```java
package demo.inventory;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.*;

@SpringBootApplication
@RestController
public class InventoryApplication {
    public static void main(String[] args) {
        SpringApplication.run(InventoryApplication.class, args);
    }

    record Availability(String sku, int available) {}

    @GetMapping("/internal/inventory/{sku}")
    Availability available(@PathVariable String sku) {
        return new Availability(sku, "A100".equals(sku) ? 25 : 0);
    }
}
```

订单服务暂不扣库存，先检查接口可启动：

```java
package demo.order;

import java.util.Map;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.*;

@SpringBootApplication
@RestController
public class OrderApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }

    @GetMapping("/orders/{id}")
    Map<String, Object> getOrder(@PathVariable long id) {
        return Map.of("id", id, "status", "PENDING");
    }
}
```

分别写 `src/main/resources/application.yml`。库存服务配置如下；订单服务使用名称 `order-service` 和端口 8081。

```yaml
server:
  port: 8082
spring:
  application:
    name: inventory-service
```

## 4. 运行与验证

```bash
mvn clean package
java -jar inventory-service/target/inventory-service-1.0.0-SNAPSHOT.jar
# 另一个终端
java -jar order-service/target/order-service-1.0.0-SNAPSHOT.jar
# 第三个终端
curl http://localhost:8082/internal/inventory/A100
curl http://localhost:8081/orders/42
```

预期分别得到 `{"sku":"A100","available":25}` 与包含 `id=42,status=PENDING` 的 JSON。这里数据仅供教学，真实持久化之后才加入。

`compile` 只编译，`package` 生成 JAR，`install` 把制品安装到本机 Maven 仓库。父工程中 `mvn -pl order-service -am package` 会同时构建它需要的 Maven 模块，但不会启动库存服务。若两个服务通过 HTTP 而非 Maven 依赖连接，库存服务也不会被 `-am` 自动纳入。

## 5. 边界约束

订单服务只能调用库存服务接口，不能依赖库存实体和 Mapper 直接连库存业务库。公共包宜限制在稳定协议、错误格式、通用观察或安全基础设施。真实订单写入的一致性问题见 [Outbox 与 Kafka](/blog/java/outbox-kafka)。

**从单体迁移的检查点**：先拆清业务包与数据所有权，在原进程内用接口隔离，再按需要提取独立服务。原来的本地 Java 调用一旦改成 HTTP，就新增序列化、网络超时、版本兼容和失败处理问题；不要用跨服务共享实体、直接读写对方数据库的方式掩盖分布式边界。具体构建和依赖传播可参见 [Maven Reactor](/blog/java/maven-reactor)。

[返回学习路线](/blog/java/microservice-guide)

- [Spring Boot Maven Plugin 文档](https://docs.spring.io/spring-boot/maven-plugin/index.html)
- [Spring Cloud Alibaba 官方版本表](https://sca.aliyun.com/docs/2025.x/overview/version-explain/)
