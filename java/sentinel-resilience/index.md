---
title: "05｜Sentinel 限流、熔断、降级：为什么超时还不够"
date: "2026-12-30"
updatedAt: "2026-12-30T04:35:00Z"
author: "Admin"
summary: "用订单库存查询案例理解过载传播并编程配置本地限流规则，区分错误信息、降级策略与生产动态治理。"
tags: "Sentinel,Spring Cloud Alibaba,熔断,限流"
---

# 服务雪崩不是“机器突然坏了”

订单请求中的库存查询变慢，订单服务的线程长期等待。随后调用订单服务的上游也开始排队，最后原本健康的服务被一起拖慢。这就是故障沿调用链传播。

![限流与熔断解决不同问题](./flow.svg)

## 1. 区分五个概念

| 手段 | 解决的问题 | 例子 |
|---|---|---|
| 超时 | 单次调用最多等多久 | Feign readTimeout |
| 限流 | 接受多少请求 | 每秒拒绝超出 10 个查询 |
| 熔断 | 依赖持续失败时停止尝试 | 一段时间直接返回不可用 |
| 降级 | 失败时保留可接受的功能 | 不展示实时库存 |
| 隔离 | 某依赖的资源耗尽不拖累其他业务 | 独立线程池 / 并发限制 |

如果服务每个请求平均占用一个线程 0.5 秒，吞吐量约为 100 rps，稳态在途请求约 $100\times0.5=50$。当依赖变慢到 3 秒，在相同流量下可能增长到 300 个在途请求，达到线程或连接池上限。

## 2. 使用 Sentinel

在订单服务添加：

```xml
<dependency>
  <groupId>com.alibaba.cloud</groupId>
  <artifactId>spring-cloud-starter-alibaba-sentinel</artifactId>
</dependency>
```

通过注解给一个独立的 Spring Bean 方法命名资源（调用时通过 Spring 代理，避免类内自调用）。将 [第03篇](/blog/java/feign-loadbalancer) 的 Controller 业务改由如下服务代理处理：

```java
package demo.order;

import com.alibaba.csp.sentinel.annotation.SentinelResource;
import com.alibaba.csp.sentinel.slots.block.BlockException;
import org.springframework.http.*;
import org.springframework.stereotype.Service;
import org.springframework.web.server.ResponseStatusException;

@Service
public class PreviewService {
    private final InventoryClient inventory;

    PreviewService(InventoryClient inventory) {
        this.inventory = inventory;
    }

    @SentinelResource(value = "inventory-preview", blockHandler = "blocked")
    public InventoryClient.Availability preview(String sku) {
        return inventory.getAvailable(sku);
    }

    public InventoryClient.Availability blocked(String sku, BlockException e) {
        throw new ResponseStatusException(HttpStatus.SERVICE_UNAVAILABLE,
                "库存查询繁忙，请稍后重试");
    }
}
```

限流与熔断均可能抛出 BlockException，此示例统一返回 503；正式系统可针对流量限制返回 429 并提供合适的退避提示。依赖原始异常仍按 Feign 的异常处理逻辑传播。

对应的单独 Controller 接收请求：

```java
package demo.order;

import org.springframework.web.bind.annotation.*;

@RestController
class SafePreviewController {
    private final PreviewService service;
    SafePreviewController(PreviewService service) {
        this.service = service;
    }
    @GetMapping("/orders/safe-preview/{sku}")
    InventoryClient.Availability preview(@PathVariable String sku) {
        return service.preview(sku);
    }
}
```

## 3. 配置本地教学规则

为了不依赖控制台，先使用内存规则。启动时设置资源 QPS 阈值为 5。

```java
package demo.order;

import com.alibaba.csp.sentinel.slots.block.RuleConstant;
import com.alibaba.csp.sentinel.slots.block.flow.*;
import org.springframework.boot.ApplicationRunner;
import org.springframework.context.annotation.*;
import java.util.List;

@Configuration
class LocalSentinelRules {
    @Bean
    ApplicationRunner localRules() {
        return args -> {
            FlowRule rule = new FlowRule("inventory-preview");
            rule.setGrade(RuleConstant.FLOW_GRADE_QPS);
            rule.setCount(5);
            FlowRuleManager.loadRules(List.of(rule));
        };
    }
}
```

此配置仅供本地教学，`loadRules` 会替换同类规则集合。不要与生产动态数据源无意混用。

```bash
seq 1 20 | xargs -P 20 -I '{}' \
  curl -s -o /dev/null -w '%{http_code}\n' \
  http://localhost:8081/orders/safe-preview/A100
```

当这些请求落入同一个统计窗口，应看到部分 200 和部分 503。由于窗口边界与请求耗时，不能要求准确地每批恰好 5 个 200。单实例规则也不是整个集群全局限额。

## 4. 熔断状态与规则选择

Sentinel 支持慢调用比例、异常比例、异常数等熔断策略。假设窗口内至少 10 个请求，异常比例超过 50%，短暂开启熔断并直接拒绝，再进入探测状态。如果探测失败，重新开启；成功才恢复正常。实际阈值要据请求量、依赖 SLA 及历史延迟分布设置。

部署 Sentinel Dashboard 时配置客户端 transport dashboard 地址、网络可达的客户端端口，并限制控制台的网络和权限。控制台内直接修改的规则不一定持久；生产将规则持久化到如 Nacos 的动态数据源，验证重启、更新与回滚。

## 5. 降级的底线

库存查询可以降级成“暂不可知”，但购买、退款、余额扣减不能返回假成功。同步远程写操作超时后可能已经生效，需使用幂等键与状态查询恢复。

Sentinel 和 Resilience4j 都能解决部分重叠问题，优先选与项目生态配套的一种，避免嵌套过多重试和熔断，使故障与监控变难理解。

[返回目录](/blog/java/microservice-guide)

- [Spring Cloud Alibaba Sentinel 快速开始](https://sca.aliyun.com/docs/2025.x/user-guide/sentinel/quick-start/)
- [Sentinel 官方仓库](https://github.com/alibaba/Sentinel)
