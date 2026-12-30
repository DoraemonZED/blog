---
title: "03｜OpenFeign：用 Java 接口调用库存服务，理解客户端负载均衡"
date: "2026-12-30"
updatedAt: "2026-12-30T05:15:00Z"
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

### HTTP 合同与序列化

Feign 的 `name` 是逻辑服务名，不是 Java Bean 名，更不是提供方 IP。`SpringMvcContract` 按注解解析方法、路径和参数；`SpringEncoder` 将请求体按消息转换器编码，`SpringDecoder` 负责将响应 JSON 解码成 DTO。参数名显式指定，避免编译参数和跨项目接口差异。

| 声明 | 实际 HTTP 请求 |
|---|---|
| `@GetMapping("/internal/inventory/{sku}")` + `@PathVariable("sku")` | GET `/internal/inventory/A100` |
| `@RequestParam("limit") int limit` | URL 查询参数 `?limit=10` |
| `@RequestHeader("Idempotency-Key") String key` | 发送指定 Header |
| `@RequestBody ReservationRequest body` + POST mapping | JSON 请求体（此处演示约定，服务端需实现） |

服务端字段名、类型、Content-Type 和状态码是合同的一部分。Java DTO 不要求和服务端类同名，但 JSON 结构应兼容；新增可选字段通常容易兼容，删除字段或改类型可能破坏旧调用方。请求头不要盲目转发所有浏览器 Cookie、Bearer Token，服务间认证要单独设计。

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

预期响应可用库存 25。再启动一个实例 8083，从两个服务的访问日志确认请求可以分摊（Spring MVC 默认不一定打印逐条访问日志，可给库存 Controller 临时加一条 `log.info("inventory lookup sku={}", sku)`，分别观察两个终端；重复 `curl` 至少数次）。默认通常是轮询策略，也可能受发现缓存、供应商配置或自定义负载均衡策略影响。不能单凭一两次请求就判断具体策略。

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

**合同失败与网络失败不同**：400/422 是参数或语义错误，通常不重试；404 可能代表资源不存在，也可能是服务端路由版本不一致；401/403 需处理认证授权；429 要遵从可用的退避提示；5xx 和连接异常才是可考虑有限重试的基础设施错误。这里的简化 Advice 把 FeignException 合并为 503 只用于库存读取教学，不适合作为正式系统的通用错误映射。生产可以通过 `ErrorDecoder` 为各状态分类，并把超时/连接中断、反序列化失败与业务拒绝分别观测。

负载均衡负责选实例，不保证本次调用成功；某实例连接失败也不会天然把所有写请求安全地重放到另一个实例。要验证这些区别，可分别停止两实例之一、请求一个不存在的 SKU（将提供方明确实现 404）、故意改变 DTO 字段类型，观察异常路径。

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
