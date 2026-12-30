---
title: "为什么 @Transactional 有时会失效？从代理、回滚到传播行为"
date: "2026-12-30"
updatedAt: "2026-12-30T05:17:40Z"
author: "Admin"
summary: "用订单和库存的本地事务案例理解 Spring AOP 自调用、异常回滚、事务传播及测试。"
tags: "Java,Spring Boot,事务,AOP,数据库"
---

# 为什么 @Transactional 有时会失效？从代理、回滚到传播行为

给方法加上 @Transactional 就一定有事务吗？同类调用、捕获异常、异步执行，都可能打破我们对事务的直觉。

本文只讨论 Spring 默认代理模式、同一个关系数据库、同步 JDBC 事务。跨微服务事务是另一类问题。

## 1. 事务不是注解本身执行的

Spring 容器识别带事务注解的 Bean，并通过代理拦截匹配的方法调用。在典型的同步 JDBC 场景中，事务管理器把数据库连接等资源绑定到当前线程，业务代码通过支持 Spring 事务的 JDBC 工具使用该连接。

![事务代理执行顺序](./layers.svg)

成功返回时尝试提交；抛出符合回滚规则的异常时回滚。默认一般对 RuntimeException 和 Error 回滚，而不对普通 checked exception 回滚（项目可能自定义规则）。如果业务需要所有 Exception 回滚，显式声明 rollbackFor。

在同一数据源下，可以将默认拦截流程理解为如下简化伪代码（不是 Spring 源码）：

```text
getTransaction(传播、隔离、超时、只读等属性)
try:
  调用真实业务方法
catch error:
  按异常规则决定回滚，或尝试提交
  将异常继续抛给调用者
正常返回后:
  尝试提交事务（若已 rollback-only，则按规则回滚）
```

事务管理器负责决定是开启新的数据库事务、加入已有事务还是暂停当前事务，并在结束时恢复线程资源。对于本地 JDBC，在拥有新事务的范围结束时才真正 commit/rollback；加入已有事务的内部业务方法正常返回，并不代表数据库已经提交。

隔离级别（例如 READ_COMMITTED）控制并发事务能看见哪些数据；传播行为决定内外层使用同一个事务还是另一个事务。readOnly 通常是资源/驱动或 ORM 的优化提示，不等于绝对禁止写入；timeout 也不是必定能停止所有 Java 代码的定时器。

## 2. 最小案例：下单和减库存

数据库初始化（学习用 H2 或 PostgreSQL 都可运行）：

```sql
create table stock (
  product_id bigint primary key,
  quantity int not null
);
create table purchase_order (
  id bigint primary key,
  product_id bigint not null
);
insert into stock values (10, 1);
```

Spring Boot 3.x 项目添加 spring-boot-starter-jdbc、一个数据库驱动和测试 starter。配置 datasource 后，把下面类放进组件扫描范围。假定数据库已初始化。

```java
@Service
public class OrderService {
    private final JdbcTemplate jdbc;

    public OrderService(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    @Transactional(rollbackFor = Exception.class)
    public void place(long orderId, long productId) {
        jdbc.update("insert into purchase_order(id, product_id) values (?, ?)",
                orderId, productId);
        int updated = jdbc.update("""
            update stock set quantity = quantity - 1
            where product_id = ? and quantity > 0
            """, productId);
        if (updated != 1) {
            throw new IllegalStateException("库存不足");
        }
    }
}
```

JdbcTemplate、Service、Transactional 和其他类型需从对应 Spring 包导入。原子条件更新由数据库保证，不用先读取库存再盲目减一。

预期结果：

| 操作 | 订单数 | 库存 |
| --- | --- | --- |
| 初始 | 0 | 1 |
| place(101, 10) | 1 | 0 |
| place(102, 10)，抛异常 | 1 | 0 |

第二次先插入订单又发现库存不足。如果事务正确生效，订单 102 的插入会被回滚。

## 3. 典型失效：同一个类里的 self-invocation

```java
@Service
public class OrderService {
    public void checkout() {
        this.createOrder(); // 调用目标对象自身，不经过事务代理
    }

    @Transactional
    public void createOrder() {
        // 两条数据库写操作，第二条抛出异常
    }
}
```

若 checkout 本身没有事务且外部调用 checkout，内部 this.createOrder() 不会由于这个注解新开启事务。这不是注解被 JVM 忽略，而是调用路径没有经过 Spring 事务拦截器。

优先修复方式之一：把真正的事务边界放到 checkout 公共方法上，并由外部 Bean 注入调用。如果 checkout 的编排与事务写入有清晰的不同职责，则可以拆成两个 Bean：

```java
@Service
class CheckoutService {
    private final OrderWriter writer;
    CheckoutService(OrderWriter writer) {
        this.writer = writer;
    }
    public void checkout() {
        writer.createOrder();
    }
}

@Service
class OrderWriter {
    @Transactional
    public void createOrder() {
        // 数据库操作
    }
}
```

不要用 new OrderWriter() 绕开 Spring 管理。默认代理可以是 JDK 接口代理，也可以是类代理，具体由配置和 Bean 类型决定。JDK 接口代理依靠接口调用；类代理通过生成子类拦截方法，private、final 或无法覆盖的方法不能像普通可覆盖方法那样拦截。因此跨代理调用、非 final 的 public 业务方法通常是可靠且易理解的做法。

异常也要从事务边界看，而不是从日志看：

| 事务方法实际发生的事 | 默认结果（普通 JDBC 情况） |
|---|---|
| 写入后抛出 RuntimeException 到代理 | 回滚 |
| 写入后抛出 IOException 等 checked exception 到代理 | 默认尝试提交，除非配置 rollbackFor |
| 在同一个事务方法内捕获异常并正常返回 | 通常尝试提交，但若资源或事务已标记 rollback-only 仍会回滚 |
| 返回 error 对象或 false | 不是异常，默认仍尝试提交 |
| 外部代码捕获已经越过代理的异常 | 该方法的事务处理已由代理决定 |

如果业务明确认为当前事务失败，就抛出符合回滚规则的异常；确需正常返回而回滚时，可以用编程式事务或显式设置 rollback-only，而不是指望 Spring 理解返回值的业务含义。

## 4. 传播行为是什么意思

传播行为不是数据库隔离级别，主要定义当调用方法时已有事务，该方法如何参与或另建事务。

| 传播行为 | 当前有事务 | 当前无事务 |
| --- | --- | --- |
| REQUIRED（默认） | 加入现有事务 | 新建事务 |
| REQUIRES_NEW | 暂停外层，开启独立事务 | 新建事务 |
| NESTED | 支持时使用保存点 | 类似 REQUIRED |
| SUPPORTS | 沿用 | 非事务方式执行 |
| MANDATORY | 加入 | 抛异常 |
| NOT_SUPPORTED | 暂停 | 非事务方式执行 |
| NEVER | 抛异常 | 非事务方式执行 |

NESTED 需要事务管理器和底层资源支持保存点，不应假定所有 ORM、数据库和分布式事务方案都支持。REQUIRES_NEW 通常需要额外数据库连接，连接池不足时会形成等待；不要为了“保险”到处添加。

若内层 REQUIRED 代理调用失败并设置 rollback-only，即使外层捕获异常、正常返回，最终事务仍可能出现 UnexpectedRollbackException。捕获异常不能自动清除已经标记的回滚状态。

### 用可观察的三行记录理解三个常用传播行为

假设一次订单操作包括「外层开始 → 内层写操作 → 外层结束」，为了看清物理事务边界，使用独立的教学表，不涉及真实审计记录。

```sql
create table tx_demo (
  label varchar(30) primary key
);
```

先定义被外层 Bean 注入的 InnerWork。三个 public 方法通过独立代理调用，调用同一个内部写操作；`fail` 控制是否抛出异常：

```java
@Service
public class InnerWork {
    private final JdbcTemplate jdbc;
    public InnerWork(JdbcTemplate jdbc) { this.jdbc = jdbc; }

    @Transactional(propagation = Propagation.REQUIRED)
    public void required(boolean fail) { write(fail); }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void independent(boolean fail) { write(fail); }

    @Transactional(propagation = Propagation.NESTED)
    public void nested(boolean fail) { write(fail); }

    private void write(boolean fail) {
        jdbc.update("insert into tx_demo(label) values (?)", "inner");
        if (fail) throw new IllegalStateException("inner failed");
    }
}
```

定义外层 Bean（使用 Spring 的 `org.springframework.transaction.annotation.Propagation` 和 `Transactional`）：

```java
@Service
public class OuterWork {
    private final JdbcTemplate jdbc;
    private final InnerWork inner;

    public OuterWork(JdbcTemplate jdbc, InnerWork inner) {
        this.jdbc = jdbc;
        this.inner = inner;
    }

    @Transactional
    public void run(String mode, boolean innerFail, boolean outerFail) {
        jdbc.update("insert into tx_demo(label) values (?)", "outer-before");
        try {
            switch (mode) {
                case "required" -> inner.required(innerFail);
                case "independent" -> inner.independent(innerFail);
                case "nested" -> inner.nested(innerFail);
                default -> throw new IllegalArgumentException("bad mode");
            }
        } catch (IllegalStateException e) {
            // 仅为了观察传播行为，故意捕获内层异常
        }
        jdbc.update("insert into tx_demo(label) values (?)", "outer-after");
        if (outerFail) throw new IllegalStateException("outer failed");
    }
}
```

使用 DataSourceTransactionManager（支持 JDBC savepoint），确保每次实验前清空 tx_demo 表且调用者不带外层测试事务。每种模式执行两组对照：

![三种传播行为的事务边界](./propagation.svg)

| 模式 | 内层失败、外层尝试正常提交 | 内层成功、外层随后失败 |
|---|---|---|
| REQUIRED | 整体回滚，0 行；外层提交时抛 UnexpectedRollbackException | 整体回滚，0 行 |
| REQUIRES_NEW | 内层独立回滚，外层两行成功 | 内层已独立提交，保留 inner 一行 |
| NESTED | 内层回滚到保存点，外层两行成功 | 仍是同一个物理事务，整体回滚，0 行 |

这里 NESTED 和 REQUIRES_NEW 在第一种情况下结果相同，但在外层失败时完全不同。后者的内层已经提交，外层看见失败也不能回滚其独立事务。比如记录一次独立审计事件有时适合 REQUIRES_NEW；但库存扣减必须与订单保持业务一致时，绝不能误用它把同一原子操作拆成两个独立事务。

程序使用上述常见 JDBC 事务配置进行实验。数据库若主动终止整个事务，或者选择不同事务管理器，行为可能不同。先明确业务提交边界，再决定传播枚举。

### 不适合注解时：TransactionTemplate

某些循环或工作流希望每一批数据控制一个事务，不能靠同一个对象内部方法上的注解创建新的事务边界。可以将实际需要原子的代码放入编程式模板：

```java
// template 为注入的 TransactionTemplate，默认使用 REQUIRED
int updated = template.execute(status ->
    jdbc.update("update stock set quantity = quantity - 1 " +
        "where product_id = ? and quantity > 0", 10L)
);
```

如果需求是未更新就回滚多步写入，应在回调内部抛异常或调用 status.setRollbackOnly()。模板不是自动 REQUIRES_NEW，只有显式配置对应传播行为且事务管理器支持时才是独立事务。

## 5. 用测试验证，不要只看有没有报错

下面是针对第二节完整 OrderService 的核心断言。SpringBootTest 测试中注入 orderService 和 jdbc，执行测试前初始化上述表。这个测试方法本身不要标记 Transactional，否则测试事务可能遮住业务方法的真实提交效果。

```java
@Test
void orderRollsBackWhenStockIsEmpty() {
    orderService.place(101L, 10L);
    assertThrows(IllegalStateException.class,
        () -> orderService.place(102L, 10L));
    assertEquals(1, jdbc.queryForObject(
        "select count(*) from purchase_order", Integer.class));
    assertEquals(0, jdbc.queryForObject(
        "select quantity from stock where product_id=10", Integer.class));
}
```

实际项目中用独立测试数据库或容器初始化数据，不依赖其他测试执行顺序。本文下单方法已经在 JDK 21、Spring Framework 6.2.6 与 H2 2.3.232 上通过代理调用的提交与回滚断言。第四节也已经在相同环境通过三类传播、两种失败方向的六组实测，均与对照表一致。测试断言数据行与最终异常类型，而不仅仅是打印当前有没有事务。

## 6. 排查清单

- 调用对象是否由 Spring 容器管理，调用是否穿过代理？
- 异常有没有被提前吞掉？回滚规则是否匹配实际异常？
- JDBC 或 ORM 使用的是不是当前事务管理器所管理的数据源？
- 是否在另一个线程、@Async 方法或远程 Feign 调用中执行？默认线程绑定事务不会自动跨这些边界。异步 Bean 可开启自己的事务，但不能共享原调用方本地 JDBC 事务；跨服务参考 [Outbox 与 Kafka](/blog/java/outbox-kafka)。
- 是否把网络请求放在事务里造成长时间持锁？尽量缩短本地事务；跨服务一致性通过业务协议、可靠消息等方案处理。

## 官方参考

- [Spring Framework：@Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)
- [Spring Framework：事务传播](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)
- [Spring Framework：编程式事务](https://docs.spring.io/spring-framework/reference/data-access/transaction/programmatic.html)
