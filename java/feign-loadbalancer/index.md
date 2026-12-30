---
title: "03｜OpenFeign：用 Java 接口调用库存服务，理解客户端负载均衡"
date: "2026-12-30"
updatedAt: "2026-12-30T04:35:00Z"
author: "Admin"
summary: "通过 @FeignClient 完成订单服务调用库存服务，说明动态代理、实例选择、超时和 HTTP 远程失败语义。"
tags: "OpenFeign,Spring Cloud,LoadBalancer,HTTP"
---

# Feign 为什么只需要写接口？

Java 接口没有实现方法，Spring 却能注入一个对象。原因是 OpenFeign 为接口创建代理，解析方法的 HTTP 声明，再交给 HTTP 客户端实际发送请求。

![Feign 代理编解码过程](./flow.svg)

## 1. 依赖与声明

完成 [Nacos 注册发现](/blog/java/nacos-discovery-config) 后，在订单服务中追加：

```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-loadbalancer</artifactId>
</dependency>
```

在 `OrderApplication` 加 `@EnableFeignClients`（来自 `org.springframework.cloud.openfeign`）。将接口放在应用扫描包下，例如 `demo.order`：

```java
package demo.order;

import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;

@FeignClient(name = "inventory-service")
public interface InventoryClient {
    record Availability(String sku, int available) {}

    @GetMapping("/internal/inventory/{sku}")
    Availability getAvailable(@PathVariable("sku") String sku);
}
```

提供方是普通的 Spring MVC 接口（[第01篇](/blog/java/microservice-foundations) 已实现），不需要再添加一个 Feign 实现类。服务名匹配 Nacos 中的 `spring.application.name`；如果写 `url = "http://localhost:8082"`，则直接访问固定目标而不走服务名负载均衡。

## 2. 注入客户端

```java
package demo.order;

import org.springframework.web.bind.annotation.*;

@RestController
public class OrderPreviewController {
    private final InventoryClient inventory;

    OrderPreviewController(InventoryClient inventory) {
        this.inventory = inventory;
    }

    @GetMapping("/orders/preview/{sku}")
    public InventoryClient.Availability preview(@PathVariable String sku) {
        return inventory.getAvailable(sku);
    }
}
```

启动 Nacos、库存服务和订单服务：

```bash
curl http://localhost:8081/orders/preview/A100
```

预期响应可用库存 25。再启动一个实例 8083，从两个服务的访问日志确认请求可以分摊。默认通常是轮询策略，也可能受发现缓存、供应商配置或自定义负载均衡策略影响。不能单凭一两次请求就判断具体策略。

## 3. 超时必须显式设计

```yaml
spring:
  cloud:
    openfeign:
      client:
        config:
          inventory-service:
            connectTimeout: 500
            readTimeout: 1200
            loggerLevel: basic
```

连接超时和读取超时不是同一件事。前者限制建立连接的等待时间；后者限制响应读取中的等待。DNS、连接池排队、重试和请求处理也会占用耗时，因此两个参数之和不一定等于整个请求的绝对截止时间。

若订单 API 预算 2 秒，串行调用两个各可能等待 1.2 秒的服务就可能超时。先明确总预算，合理分配本地与远程各阶段。Spring Cloud OpenFeign 默认提供不重试的 Retryer；更改重试策略时需要显式评估幂等性、次数和退避。

## 4. 把远程异常当作系统设计的一部分

库存查询失败，与库存数量为零是不同状态。示例可以通过 ControllerAdvice 明确映射依赖不可用（正式业务还需分别处理 404、429、超时等）。

```java
package demo.order;

import feign.FeignException;
import org.springframework.http.*;
import org.springframework.web.bind.annotation.*;

@RestControllerAdvice
public class UpstreamExceptionHandler {
    @ExceptionHandler(FeignException.class)
    ResponseEntity<ProblemDetail> unavailable(FeignException e) {
        var problem = ProblemDetail.forStatus(HttpStatus.SERVICE_UNAVAILABLE);
        problem.setTitle("库存信息暂时不可用");
        return ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE)
                .body(problem);
    }
}
```

切勿将所有异常吞掉并返回默认库存 999。即使重试，写操作也可能已经成功；客户端应传业务幂等键或直接查询状态，不能假设超时就是对端未执行。

## 5. 何时选择什么客户端

| 选择 | 场景 |
|---|---|
| OpenFeign | Spring Cloud 项目中已有成熟声明式客户端模式 |
| RestClient | 阻塞同步 HTTP，想直接控制请求 |
| WebClient | 非阻塞、异步或流式请求 |
| HTTP Service Clients | 基于 Spring HTTP 接口声明的方案 |

OpenFeign 处在 feature-complete 阶段。已有项目不必因此立即迁移；新项目可对照 Spring 的 HTTP Service Clients 的版本能力与负载均衡支持再选型。

[下一篇：Gateway](/blog/java/gateway-security) · [返回目录](/blog/java/microservice-guide)

- [Spring Cloud OpenFeign 4.3 文档](https://docs.spring.io/spring-cloud-openfeign/reference/4.3/spring-cloud-openfeign.html)
