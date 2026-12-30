---
title: "09｜XXL-JOB：把定时任务变成可管理的分布式作业"
date: "2026-12-30"
updatedAt: "2026-12-30T05:15:00Z"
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

以 3.3.1 标签到本机独立练习项目（需 JDK 17+，本系列用 21、Maven、已启动的私有 MySQL，不使用订单的 PostgreSQL 库）：

```bash
git clone --branch 3.3.1 --depth 1 https://github.com/xuxueli/xxl-job.git
cd xxl-job
# 在新的空白教学 MySQL 中初始化调度表（交互输入 DBA 密码）
mysql -h 127.0.0.1 -u root -p < doc/db/tables_xxl_job.sql
```

建立仅能访问 xxl_job 调度库的账户。编辑本地 `xxl-job-admin/src/main/resources/application.properties` 中对应属性（不是把下面各行重复追加；实际值通过环境变量输入）：

```properties
server.port=8088
server.address=127.0.0.1
spring.datasource.url=jdbc:mysql://127.0.0.1:3306/xxl_job?serverTimezone=UTC
spring.datasource.username=${XXL_DB_USER}
spring.datasource.password=${XXL_DB_PASSWORD}
xxl.job.accessToken=${XXL_ACCESS_TOKEN}
```

占位符引用实际环境变量。在当前终端设置数据库账号与密码环境变量、生成强随机 `XXL_ACCESS_TOKEN` 并保存至安全的本地配置，以便执行器使用同一个值。构建并启动：

```bash
mvn -pl xxl-job-admin -am clean package -DskipTests
java -jar xxl-job-admin/target/xxl-job-admin-3.3.1.jar
```

打开 `http://127.0.0.1:8088/xxl-job-admin`；若制品名不同，用 target 中的实际可执行 JAR。按 [3.3.1 官方发布资料](https://github.com/xuxueli/xxl-job/releases/tag/3.3.1) 初始化管理员口令并立即修改默认密码。生产限制管理及执行器通信端口只在必要私网范围内开放，配置日志权限、告警与备份。8088 避免与网关冲突。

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

本地同机练习设置 `XXL_ADMIN_URL=http://127.0.0.1:8088/xxl-job-admin`，确保与 Admin 共用相同 `XXL_ACCESS_TOKEN`，配置数据库变量后重新构建并启动订单服务。执行器 Bean 初始化时注册 Handler，并启动独立 RPC 通信端口；Admin 持续获得执行器注册信息，触发任务时按已选路由找实例，执行完成后 Executor 回调状态与日志。Admin 的调度成功不代表业务执行成功，要分别查看触发状态和执行状态。

如果容器自动选择的注册 IP 无法从 Admin 访问，需要设置 `setAddress` 或 `setIp` 为正确的可达地址；端口 9999 是执行器调度通信端口，不是订单 HTTP 端口 8081。执行器注册与回调需访问 Admin，Admin 也必须能主动访问执行器。

## 4. 一个可以安全补跑的任务

第07篇的 orders 表已经定义 `created_at`；若从之前旧版 schema 迁移，须先回填真实创建时间再设非空，不能在历史数据上直接伪造创建时间。创建日统计表：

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
3. 设置 Cron 类型（例如 `0 5 0 * * ?` 表示按调度中心时区每日 00:05），路由 FIRST 或 ROUND、阻塞 SERIAL_EXECUTION、超时 60 秒、失败重试按幂等能力设置（实验 0 次，重跑用明确日期参数）。本示例按 UTC 统计，Admin 的运行时区应设置 UTC（例如启动 `java` 时添加 `-Duser.timezone=UTC` 到 `-jar` 前），避免调度日期与统计日期不一致。
4. 手动运行时参数指定测试日期；日志显示成功后查询 daily_order_count。
5. 同一天再跑一次，确保总数没有不断增加；停掉 Executor 后触发任务，检查失败日志和告警。

| 策略 | 含义与使用边界 |
|---|---|
| FIRST / ROUND | 选一个执行器；轮询可分散任务，但非全局锁 |
| FAILOVER | 选择健康可达实例；不能判定先前业务是否已提交 |
| SHARDING_BROADCAST | 广播到执行器，使用分片 index/total 切分工作；扩缩容要考虑分片变化 |
| DO_NOTHING（过期策略） | 错过调度时跳过，适合可不补跑的周期任务 |
| FIRE_ONCE_NOW | 恢复后立即补一次，不代表把遗漏的每个自然日都自动重算 |
| SERIAL_EXECUTION（阻塞） | 同一执行器相同任务串行处理 |
| DISCARD_LATER / COVER_EARLY | 丢弃后续触发或尝试覆盖早期任务；中断不保证已经提交的业务回滚 |

分片广播适合能按分片独立处理的任务，不适合直接重复生成同一份全量统计。调度器检测到执行失败后可能重试，但第一次可能已提交业务结果；任务操作必须可安全重复。并发执行同一日统计时若数据在变化，生产还需任务租约、并发控制或规定重算时点，防止旧快照覆盖更新结果。

[返回目录](/blog/java/microservice-guide)

- [XXL-JOB 3.3.1 发布记录](https://github.com/xuxueli/xxl-job/releases/tag/3.3.1)
- [3.3.1 调度数据库初始化](https://raw.githubusercontent.com/xuxueli/xxl-job/3.3.1/doc/db/tables_xxl_job.sql)
- [3.3.1 Admin 属性文件](https://raw.githubusercontent.com/xuxueli/xxl-job/3.3.1/xxl-job-admin/src/main/resources/application.properties)
- [同版本 Executor 配置示例](https://raw.githubusercontent.com/xuxueli/xxl-job/3.3.1/xxl-job-executor-samples/xxl-job-executor-sample-springboot/src/main/java/com/xxl/job/executor/config/XxlJobConfig.java)
- [XXL-JOB 官方仓库](https://github.com/xuxueli/xxl-job)
