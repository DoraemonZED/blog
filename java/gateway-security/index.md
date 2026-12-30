---
title: "04｜Spring Cloud Gateway：统一路由、JWT 鉴权与内部接口保护"
date: "2026-12-30"
updatedAt: "2026-12-30T05:15:00Z"
author: "Admin"
summary: "搭建 WebFlux Gateway，通过服务发现路由订单接口，理解 Predicate 和 Filter，并划清认证授权边界。"
tags: "Spring Cloud Gateway,Spring Security,JWT,微服务"
---

# Gateway 是入口，不是业务的大总管

浏览器请求 `/api/orders/42`，不应知道后端实例具体地址。在网关处处理路由、跨域、统一认证、请求追踪，然后将业务决策留给订单服务。

![网关与内部服务的信任边界](./flow.svg)

## 1. 创建网关模块

在父工程的 modules 中新增 `gateway`。使用 [前面章节](/blog/java/microservice-foundations) 的父 POM 和打包插件，但依赖列表与 MVC 应用不同：

```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-gateway-server-webflux</artifactId>
</dependency>
<dependency>
  <groupId>com.alibaba.cloud</groupId>
  <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-loadbalancer</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

本例采用 Cloud Gateway 4.3 的 WebFlux 形态，别再额外加 servlet MVC starter。Gateway 还有 Server MVC 变体，应按实际 starter 选择，不把两套 Filter API 混用。

```yaml
server:
  port: 8080
spring:
  application:
    name: gateway
  cloud:
    nacos:
      discovery:
        server-addr: ${NACOS_ADDR:127.0.0.1:8848}
        namespace: ${NACOS_NAMESPACE}
        group: SHOP
        username: ${NACOS_USER}
        password: ${NACOS_PASSWORD}
```

创建主类：

```java
package demo.gateway;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.gateway.route.RouteLocator;
import org.springframework.cloud.gateway.route.builder.RouteLocatorBuilder;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class GatewayApplication {
    public static void main(String[] args) {
        SpringApplication.run(GatewayApplication.class, args);
    }

    @Bean
    RouteLocator routes(RouteLocatorBuilder builder) {
        return builder.routes()
                .route("orders", r -> r.path("/api/orders/**")
                        .filters(f -> f.stripPrefix(1))
                        .uri("lb://order-service"))
                .build();
    }
}
```

路由 ID 为 orders，Predicate 判断路径是否匹配；Filter 删除一个路径段 `api`。 `lb://` 表示使用服务名发现的实例来转发。

路由匹配和过滤器排序是两件事。若 `/api/orders/**` 与更具体的 `/api/orders/history/**` 同时可匹配，应显式设置 route order（数值小的优先），否则宽泛路由可能抢先匹配。匹配后的 GlobalFilter 与该路由 GatewayFilter 一起依 `Ordered` 排序：高优先级过滤器最先执行 pre、最后执行 post；例如先计时再代理，响应回来后计算延迟。JWT 鉴权是 Spring Security WebFilter 链，不是随便写个 GatewayFilter 就可替代。

```java
// DSL 中添加更具体的路由时示意，目标服务需真实存在：
.route("order-history", r -> r.order(-10)
        .path("/api/orders/history/**")
        .filters(f -> f.stripPrefix(1))
        .uri("lb://history-service"))
```

这里只展示重叠路由的声明方式，不加入本课两服务实验。其实际执行次序可通过受控的 Gateway Actuator 路由检查端点核对。

## 2. 本机验收转发

此步尚未添加认证，只允许在本地测试。启动 Nacos、库存、订单，先 `mvn -pl gateway -am package`，再用同一组 Nacos 环境变量启动 `java -jar gateway/target/gateway-1.0.0-SNAPSHOT.jar`：

```bash
curl http://localhost:8080/api/orders/42
curl http://localhost:8080/api/orders/preview/A100
curl -i http://localhost:8080/internal/inventory/A100
```

前两个请求分别返回订单模拟数据与库存查询结果，第三个应为 404（没有匹配路由）。不要自动对所有发现的服务建立公网路由，否则管理、诊断与内部扣减接口都可能意外暴露。

## 3. 给网关添加 JWT 验证

采用 OAuth 2.0/OIDC 授权服务器签发访问令牌（例如由 Keycloak 或已有统一认证服务签发），网关作为资源服务器验证签名与有效期，不能仅解码 Base64 就信任请求。

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

追加配置，issuer 和预期 audience 按已部署认证服务设置。身份服务器必须支持相应元数据或另行设置 JWK 地址。

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: ${JWT_ISSUER}
          audiences:
            - shop-api
```

下面是只接受 Bearer Token、没有浏览器 Cookie 会话的 API 网关配置：

```java
package demo.gateway;

import org.springframework.context.annotation.*;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.web.server.ServerHttpSecurity;
import org.springframework.security.web.server.SecurityWebFilterChain;

@Configuration
class SecurityConfig {
    @Bean
    SecurityWebFilterChain filterChain(ServerHttpSecurity http) {
        return http.csrf(ServerHttpSecurity.CsrfSpec::disable)
                .authorizeExchange(ex -> ex
                        .pathMatchers("/actuator/health").permitAll()
                        .pathMatchers(HttpMethod.GET, "/api/orders/**")
                            .hasAuthority("SCOPE_orders:read")
                        .anyExchange().denyAll())
                .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()))
                .build();
    }
}
```

本段只授权 GET 订单读取；POST、退款或管理员接口会被 `anyExchange().denyAll()` 拒绝。增加写接口时应给独立动作分配权限，并在下游再次进行对象级授权。Cookie 登录应用不能照搬禁用 CSRF。

使用真实授权服务器签发的测试令牌验证：

```bash
curl -i http://localhost:8080/api/orders/42  # 401
curl -i -H "Authorization: Bearer $ACCESS_TOKEN" \
  http://localhost:8080/api/orders/42
```

有效但无权限的令牌应得到 403；有效且有 read scope 才能 GET。也可用同一 read token 发 `POST /api/orders/42`，应得到 403，而不是进入业务服务。无效签名、过期、错误 issuer/audience 应被拒绝。

## 4. 不要把网关认证当成唯一防线

即使 JWT 有效，订单服务也要确保用户能读取这一笔订单（对象级授权）。生产内部服务同样需要验证身份与授权，根据网络策略和业务要求可采用服务间凭据、令牌 relay、mTLS 等；不要直接信任客户端自行设置的 X-User-ID。

对于 WebFlux，过滤器不要阻塞 Netty 事件循环；同步查数据库、远程鉴权等操作使用适配非阻塞客户端或移动到隔离线程池。CORS 只约束浏览器跨域，不能代替认证；日志不要输出 JWT 全文。

[下一篇：限流与熔断](/blog/java/sentinel-resilience) · [返回目录](/blog/java/microservice-guide)

- [Gateway 4.3 starter](https://docs.spring.io/spring-cloud-gateway/reference/4.3/spring-cloud-gateway-server-webflux/starter.html)
- [Gateway 4.3 请求处理流程](https://docs.spring.io/spring-cloud-gateway/reference/4.3/spring-cloud-gateway-server-webflux/how-it-works.html)
- [Gateway 4.3 全局过滤器](https://docs.spring.io/spring-cloud-gateway/reference/4.3/spring-cloud-gateway-server-webflux/global-filters.html)
- [Spring Security Reactive JWT](https://docs.spring.io/spring-security/reference/reactive/oauth2/resource-server/jwt.html)
