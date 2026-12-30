---
title: "JDBC、JPA、Hibernate、MyBatis-Plus：到底是哪一层？"
date: "2026-12-30"
updatedAt: "2026-12-30T04:36:51Z"
author: "Admin"
summary: "用同一个订单查询比较 JDBC、Spring Data JPA 和 MyBatis-Plus，理清规范、实现与封装的关系。"
tags: "Java,JDBC,JPA,Hibernate,MyBatis-Plus,持久层"
---

# JDBC、JPA、Hibernate、MyBatis-Plus：到底是哪一层？

刚接触 Spring Boot 时，容易把这些名字误认为都是数据库框架，甚至觉得 MyBatis-Plus 是 JPA 的另一种实现。实际并不是。理解层次之后，选型就变得简单了。

## 1. 先把层次画出来

![Java 数据访问技术的两条分支](./layers.svg)

| 名称 | 它是什么 | 负责的事 |
| --- | --- | --- |
| JDBC | Java 标准数据库访问 API | 建立连接、执行 SQL、处理结果集 |
| Jakarta Persistence（JPA） | ORM 规范 | 定义实体、持久化上下文、查询和生命周期 |
| Hibernate ORM | JPA 的一种实现 | 把实体操作转换为数据库访问 |
| Spring Data JPA | 基于 JPA 的 Repository 抽象 | 简化 Repository、查询声明和分页 |
| MyBatis | SQL Mapper 框架 | 执行开发者定义的 SQL，把结果映射成对象 |
| MyBatis-Plus | MyBatis 增强工具 | 通用 CRUD、条件构造器等 |

两条分支通常都依赖 JDBC 驱动来访问关系数据库。在 Spring Boot 中，JPA 和 MyBatis 都能接入 Spring 的事务管理，但它们的实体状态管理模型并不相同。

## 2. 用相同的业务需求比较

假设有一张订单表，只需要查询某个用户的待支付订单。以下是 PostgreSQL 可执行的初始化 SQL：

```sql
create table purchase_order (
  id bigint primary key,
  user_id bigint not null,
  status varchar(20) not null
);
create index idx_order_user_status
  on purchase_order(user_id, status);
insert into purchase_order values
  (101, 7, 'PENDING'), (102, 7, 'PAID'), (103, 8, 'PENDING');
```

查询用户 7，期望仅得到 101。下面是三种替代实现，不需要在同一个项目里同时引入所有 starter。

### JDBC：自己负责 SQL 与资源

```java
record OrderRow(long id, long userId, String status) {}

List<OrderRow> findPending(DataSource ds, long userId)
        throws SQLException {
    String sql = """
        select id, user_id, status from purchase_order
        where user_id = ? and status = ?
        """;
    try (var connection = ds.getConnection();
         var statement = connection.prepareStatement(sql)) {
        statement.setLong(1, userId);
        statement.setString(2, "PENDING");
        try (var rs = statement.executeQuery()) {
            var rows = new ArrayList<OrderRow>();
            while (rs.next()) {
                rows.add(new OrderRow(rs.getLong("id"),
                    rs.getLong("user_id"), rs.getString("status")));
            }
            return rows;
        }
    }
}
```

这段方法需要 java.sql、java.util、javax.sql.DataSource（JDBC 的 DataSource 仍在 javax.sql）。它演示最底层的独立读取；在 Spring 事务中使用 JdbcTemplate 或 DataSourceUtils 获取受管理的连接，不要简单另开一个连接而期待自动加入当前事务。

### Spring Data JPA：用实体和 Repository 表达查询

先在使用 Spring Boot 3.x 的项目添加 spring-boot-starter-data-jpa、对应数据库驱动，将数据库连接配置到 spring.datasource。实体使用 jakarta.persistence。

```java
@Entity
@Table(name = "purchase_order")
public class PurchaseOrder {
    @Id
    private Long id;

    @Column(name = "user_id")
    private Long userId;

    private String status;

    protected PurchaseOrder() {}
    public Long getId() { return id; }
    public Long getUserId() { return userId; }
    public String getStatus() { return status; }
}
```

```java
public interface OrderRepository
        extends JpaRepository<PurchaseOrder, Long> {
    List<PurchaseOrder> findByUserIdAndStatus(Long userId, String status);
}
```

Service 里注入 OrderRepository 后调用 findByUserIdAndStatus(7L, "PENDING") 即可。Spring Data 解析方法名，JPA provider 执行查询；不要把方法名生成的查询和数据库真实执行计划混为一谈，可以在开发环境打开 SQL 日志并运行 EXPLAIN。

JPA 一个关键能力是持久化上下文：在事务中读取受管理的实体，修改它的普通属性时，provider 可以将变更同步到数据库。这和每次都明确执行 update SQL 的方式不一样。只读取普通列表时，两者看起来差别不大；复杂对象更新和加载关联时差异就很明显。

### MyBatis-Plus：用 Mapper 和条件构造器表达查询

选择与 Spring Boot 主版本匹配的 MyBatis-Plus starter。在此替代方案中，实体不用 JPA 注解，改用 MyBatis-Plus 的表名映射；常见的 Java Bean getter/setter 省略。

```java
@TableName("purchase_order")
public class PurchaseOrder {
    @TableId
    private Long id;
    @TableField("user_id")
    private Long userId;
    private String status;
    // 标准 getter/setter
}
```

```java
@Mapper
public interface OrderMapper extends BaseMapper<PurchaseOrder> {}
```

```java
List<PurchaseOrder> orders = mapper.selectList(
    Wrappers.<PurchaseOrder>lambdaQuery()
        .eq(PurchaseOrder::getUserId, 7L)
        .eq(PurchaseOrder::getStatus, "PENDING")
);
```

简单单表查询不必写大量 XML；复杂查询仍可定义 Mapper 方法和 XML，精确控制 JOIN 和聚合。用 MyBatis 原生参数占位符时，把值放进 #{...} 而不是把用户输入拼进 SQL 字符串。

## 3. 实际项目怎么选

| 需求 | 倾向 | 判断理由 |
| --- | --- | --- |
| 快速做常规业务 CRUD | JPA 或 MyBatis-Plus | 两者都能减少模板代码 |
| 复杂报表、多表 JOIN、SQL 优化 | MyBatis / MyBatis-Plus | 更直接地控制 SQL |
| 以对象生命周期、聚合根为中心的业务 | JPA | 持久化上下文和 ORM 特性 |
| 小型独立程序、极少 SQL | JDBC / JdbcTemplate | 依赖少，行为直接 |

没有哪一家一定性能更好。一次 SQL 查询返回 1000 个订单后，逐条再查询关联数据，可能造成 N+1；这个问题在 ORM 的延迟加载和手写循环查询中都可能出现。先看实际 SQL 次数、索引使用、返回行数，再决定优化手段。

## 4. 验证建议

以相同测试数据分别实现三种方式，断言查询用户 7 得到且仅得到订单 101，查询用户 999 得到空列表。再让多条订单共享一个用户，观察额外查询次数。本文 JDBC 示例已经在 JDK 21 与 H2 2.3.232 的内存数据库中通过了查询用户 7 与空结果的验证。JPA 和 MyBatis-Plus 部分为分层说明与局部示例，不声称所有框架依赖已一键组装运行。

**记住一句话：** JPA 规定怎么做 ORM，Hibernate 负责实现，Spring Data JPA 简化使用；MyBatis-Plus 则站在 MyBatis 那条线路上。

## 官方参考

- [Spring Data JPA 查询方法](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
- [Spring Data JPA 事务](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html)
- [MyBatis SQL 映射](https://mybatis.org/mybatis-3/sqlmap-xml.html)
- [MyBatis-Plus 简介](https://baomidou.com/introduce/)
- [MyBatis-Plus 持久层接口](https://baomidou.com/en/guides/data-interface/)
