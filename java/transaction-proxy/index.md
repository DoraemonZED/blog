---
title: "为什么 @Transactional 有时会失效？从代理、回滚到传播行为"
date: "2026-12-30"
updatedAt: "2026-12-30T04:36:51Z"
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

不要用 new OrderWriter() 绕开 Spring 管理。为了避开代理类型和可见性的细节，通常选非 final 的 public 业务方法，并通过注入的 Bean 调用。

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

实际项目中用独立测试数据库或容器初始化数据，不依赖其他测试执行顺序。本文下单方法已经在 JDK 21、Spring Framework 6.2.6 与 H2 2.3.232 上通过代理调用的提交与回滚断言。

## 6. 排查清单

- 调用对象是否由 Spring 容器管理，调用是否穿过代理？
- 异常有没有被提前吞掉？回滚规则是否匹配实际异常？
- JDBC 或 ORM 使用的是不是当前事务管理器所管理的数据源？
- 是否在另一个线程、@Async 方法或远程 Feign 调用中执行？默认线程绑定事务不会自动跨这些边界。
- 是否把网络请求放在事务里造成长时间持锁？尽量缩短本地事务；跨服务一致性通过业务协议、可靠消息等方案处理。

## 官方参考

- [Spring Framework：@Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)
- [Spring Framework：事务传播](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)
