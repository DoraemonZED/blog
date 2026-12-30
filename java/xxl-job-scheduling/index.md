---
title: "09｜XXL-JOB：把定时任务变成可管理的分布式作业"
date: "2026-12-30"
updatedAt: "2026-12-30T04:35:00Z"
author: "Admin"
summary: "从 @Scheduled 的多实例问题出发，接入 XXL-JOB 调度中心与执行器，完成可重跑的订单统计任务。"
tags: "XXL-JOB,定时任务,Spring Boot,分布式"
---

# 为什么有了 @Scheduled 还需要 XXL-JOB？

一个单体每天凌晨统计订单数，Spring 的 `@Scheduled` 就足够。服务部署成 3 个实例时，每个 JVM 都会触发定时方法；如果任务是发优惠券，可能重复发送。还会遇到补跑、执行日志、动态修改时间等需求。

XXL-JOB 将配置何时触发任务的调度中心（Admin）与实现任务的业务执行器（Executor）分开。它能选择路由、查看执行记录、触发重试，但不保证数据库业务恰好执行一次。

![调度中心与执行器的关系](./flow.svg)

## 1. 组件选型

| 方式 | 适合场景 |
|---|---|
| @Scheduled | 单实例、简单周期任务 |
| Quartz | 需要持久化触发器、灵活调度、可配置集群 |
| XXL-JOB | 多服务集中管理任务、触发历史、人工补跑 |
| Kubernetes CronJob | 容器化批作业、按计划启动独立 Job |

示例使用 XXL-JOB 3.3.1 公开标签演示配置 API（此标签的 Admin 使用 Boot 4；Admin 是独立服务，不等同于业务服务运行时必须相同）。按官方 release 选择当前已修复安全问题的版本，Admin 和 core 使用匹配版本，并验证与实际 Boot 依赖树的兼容性。

## 2. 启动调度中心

在官方 [XXL-JOB Releases](https://github.com/xuxueli/xxl-job/releases) 选择版本，按相同标签的文档初始化 MySQL 调度库（官方脚本 `doc/db/tables_xxl_job.sql`），配置数据库连接和高强度 access token，启动 xxl-job-admin。Admin 可在本地使用独立端口 8088，避免与网关冲突。

登录控制台后修改初始化密码、限制管理页面和执行器通信端口只在必要的私网范围内访问。生产应安全管理数据库凭据及 token，实施日志权限、告警与备份。

## 3. 业务服务中运行 Executor

如在订单服务接入（这里用 3.3.1 的公开配置 API；如 Boot 3.5 依赖有冲突，建议将 executor 做成独立应用，参考同版本 sample 项目）：

```xml
<dependency>
  <groupId>com.xuxueli</groupId>
  <artifactId>xxl-job-core</artifactId>
  <version>3.3.1</version>
</dependency>
```

```yaml
shop:
  xxl:
    admin: ${XXL_ADMIN_URL}
    token: ${XXL_ACCESS_TOKEN}
    executor-port: 9999
    log-path: ${XXL_LOG_PATH:./job-logs}
```

以下使用自定义的配置属性，显式创建 Executor Bean，避免误以为添加 xxl-job-core 就会自动读取全部 yml。

```java
package demo.order;

import com.xxl.job.core.executor.impl.XxlJobSpringExecutor;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.*;

@Configuration
class JobConfiguration {
    @Bean
    XxlJobSpringExecutor executor(
            @Value("${shop.xxl.admin}") String admin,
            @Value("${shop.xxl.token}") String token,
            @Value("${shop.xxl.executor-port}") int port,
            @Value("${shop.xxl.log-path}") String path) {
        var executor = new XxlJobSpringExecutor();
        executor.setAdminAddresses(admin);
        executor.setAccessToken(token);
        executor.setAppname("order-executor");
        executor.setPort(port);
        executor.setTimeout(3);
        executor.setEnabled(true);
        executor.setLogPath(path);
        executor.setLogRetentionDays(14);
        return executor;
    }
}
```

如果容器自动选择的注册 IP 无法从 Admin 访问，需要设置 `setAddress` 或 `setIp` 为正确的可达地址；端口 9999 是执行器调度通信端口，不是订单 HTTP 端口 8081。执行器注册与回调需访问 Admin，Admin 也必须能主动访问执行器。

## 4. 一个可以安全补跑的任务

为订单库新增不可变的 `created_at timestamptz NOT NULL DEFAULT now()` 字段（已有订单应通过正式迁移回填真实时间，不能在历史数据上直接伪造创建时间），再创建日统计表：

```sql
CREATE TABLE daily_order_count (
  day date PRIMARY KEY,
  total bigint NOT NULL
);
```

统计 UTC 自然日，任务参数允许指定某天进行补跑。使用 UPSERT 覆盖重算，不使用 `total=total+新计数`。业务在一个 SQL 中完成，重复执行同一天不会重复累加。

```java
package demo.order;

import com.xxl.job.core.handler.annotation.XxlJob;
import com.xxl.job.core.context.XxlJobHelper;
import java.time.*;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Component;

@Component
class OrderCountJob {
    private final JdbcTemplate db;
    OrderCountJob(JdbcTemplate db) { this.db = db; }

    @XxlJob("dailyOrderCount")
    public void count() {
        String param = XxlJobHelper.getJobParam();
        LocalDate target = param == null || param.isBlank()
                ? LocalDate.now(ZoneOffset.UTC).minusDays(1)
                : LocalDate.parse(param);  // yyyy-MM-dd

        var from = target.atStartOfDay().atOffset(ZoneOffset.UTC);
        var to = from.plusDays(1);
        db.update("""
            INSERT INTO daily_order_count(day, total)
            SELECT ?, count(*) FROM orders
            WHERE created_at>=? AND created_at<?
            ON CONFLICT(day) DO UPDATE SET total=excluded.total
            """, target, from, to);
        XxlJobHelper.log("统计成功，日期=" + target);
    }
}
```

异常无需 catch 后装作成功，由框架记录失败。正式项目要有连接超时、查询超时、索引和数据迟到后的重跑规则。如果目标日期由调度时间决定，重试跨日时不能重新使用当前日期，应通过确定的任务参数或经过验证的调度上下文取得原计划日期。

## 5. 控制台配置和验证

1. 新建执行器，AppName 填 order-executor，使用自动注册。
2. 新建 BEAN 模式任务，JobHandler 填 dailyOrderCount。
3. 设置 Cron、路由（例如单实例执行）、阻塞策略和超时。Cron 时间以调度中心时区和表达式语义为准。
4. 手动运行时参数指定测试日期；日志显示成功后查询 daily_order_count。
5. 同一天再跑一次，确保总数没有不断增加；停掉 Executor 后触发任务，检查失败日志和告警。

分片广播适合能按分片独立处理的任务，不适合直接重复生成同一份全量统计。调度器检测到执行失败后可能重试，但第一次可能已提交业务结果；任务操作必须可安全重复。并发执行同一日统计时若数据在变化，生产还需任务租约、并发控制或规定重算时点，防止旧快照覆盖更新结果。

[返回目录](/blog/java/microservice-guide)

- [XXL-JOB 3.3.1 发布记录](https://github.com/xuxueli/xxl-job/releases/tag/3.3.1)
- [同版本 Executor 配置示例](https://raw.githubusercontent.com/xuxueli/xxl-job/3.3.1/xxl-job-executor-samples/xxl-job-executor-sample-springboot/src/main/java/com/xxl/job/executor/config/XxlJobConfig.java)
- [XXL-JOB 官方仓库](https://github.com/xuxueli/xxl-job)
