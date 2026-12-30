---
title: "JDBC、JPA、Hibernate、MyBatis-Plus：到底是哪一层？"
date: "2026-12-30"
updatedAt: "2026-12-30T05:17:40Z"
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

### 一次调用到底经过谁？

以 JPA 的 `repository.findById(101L)` 为例，Spring Data 在启动时创建 Repository 实现，内部调用 JPA 的 `EntityManager`。JPA 规定了这些接口和行为，Hibernate ORM 提供实现，把对象加载和查询转换为 SQL。最后是 JDBC 驱动与数据库通信。也可以直接注入 `EntityManager`，不使用 Spring Data JPA 的 Repository。

MyBatis 的 Mapper 接口同样可以由框架生成代理，但代理查找的是 SQL 映射语句，而不是 JPA 的实体生命周期操作。MyBatis-Plus 只是帮 MyBatis 注册更多通用映射。两者的接口看上去相似，内部的决策职责却不同。

连接池也不能与这些框架画等号：`DataSource` 是获取 Connection 的接口，HikariCP 等连接池的职责是复用物理连接。Connection 负责数据库会话与事务，Statement 负责一条 SQL。池化连接的 close 通常将连接归还给池子，而不是关闭 TCP 连接；依然必须关闭资源。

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

### 准备同一个最小环境

在 Spring Boot 3.x 的 Maven 项目中，用以下依赖坐标任选一条访问路径。三条路径共用 H2 测试库依赖 `com.h2database:h2`（runtime），版本由 Boot BOM 管理。若用 PostgreSQL，换成 `org.postgresql:postgresql` 及相应连接配置即可。

| 路径 | Maven starter（groupId:artifactId） |
|---|---|
| JDBC / JdbcTemplate | `org.springframework.boot:spring-boot-starter-jdbc` |
| JPA / Hibernate | `org.springframework.boot:spring-boot-starter-data-jpa` |
| MyBatis-Plus | `com.baomidou:mybatis-plus-spring-boot3-starter`（根据官方安装页选择与 Boot 3 兼容的版本） |

将上面的初始化 SQL 放到 `src/main/resources/schema.sql`（独立内存测试项目），设置数据源：

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:orders;DB_CLOSE_DELAY=-1
    username: sa
    password: ""
  sql:
    init:
      mode: always
  jpa: # 仅 JPA 方案需要
    hibernate:
      ddl-auto: validate
    open-in-view: false
```

生产项目通常由 Flyway 或 Liquibase 管理 schema 变更，而不是用应用启动时的建表脚本反复重建。实体、Mapper、Repository 放在启动类扫描范围内，普通 SQL 示例及 Java 片段分别用于各自方案。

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

### JdbcTemplate：JDBC 的常用 Spring 封装

与直接 JDBC 相比，JdbcTemplate 仍然由我们负责 SQL，但自动执行连接、Statement 和结果集的资源管理，且可参与 Spring 管理的事务。

```java
List<OrderRow> findPending(JdbcTemplate jdbc, long userId) {
    return jdbc.query("""
        select id, user_id, status from purchase_order
        where user_id = ? and status = ?
        """, (rs, rowNum) -> new OrderRow(
            rs.getLong("id"), rs.getLong("user_id"),
            rs.getString("status")), userId, "PENDING");
}
```

这里不是 ORM：没有受管理的对象，也没有自动脏检查。RowMapper 只是把每一行转成 record。稍后对 record 的复制不会自动触发任何数据库写操作。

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
    public void setStatus(String status) { this.status = status; }
}
```

```java
public interface OrderRepository
        extends JpaRepository<PurchaseOrder, Long> {
    List<PurchaseOrder> findByUserIdAndStatus(Long userId, String status);
}
```

Service 里注入 OrderRepository 后调用 findByUserIdAndStatus(7L, "PENDING") 即可。Spring Data 解析方法名，JPA provider 执行查询；不要把方法名生成的查询和数据库真实执行计划混为一谈，可以在开发环境打开 SQL 日志并运行 EXPLAIN。

JPA 的核心不是 Repository 方法名，而是持久化上下文（Persistence Context）。同一个上下文中，对相同实体类型和主键进行查找，通常得到同一个受管理实例。它有自己的生命周期：

| 实体状态 | 含义 |
|---|---|
| new / transient | 刚创建的普通对象，尚未由持久化上下文管理 |
| managed | 已关联上下文，持久化字段的变更可被追踪 |
| detached | 已脱离上下文，修改对象不再自动同步 |
| removed | 已标记删除，删除操作待与数据库同步 |

例如 Service 中存在一个真正生效的事务（不是同类内部自调用）：

```java
// orderRepository 通过构造器注入
@Transactional
public void markPaid(long id) {
    PurchaseOrder order = orderRepository.findById(id)
        .orElseThrow();
    order.setStatus("PAID");
    // 无须再写 update SQL；受管理实体将在 flush 时同步
}
```

Hibernate 通常通过脏检查识别属性变化并在 flush 阶段生成 UPDATE。flush 是执行待处理 SQL，不等于 commit：提交之前数据库事务仍可能回滚。事务结束后的 detached 对象即使执行同样的 setter，也不会因此自动更新数据库。

这段代码用于理解实体生命周期，不是完整的支付状态机。生产上涉及并发修改时，应视业务使用 `@Version` 乐观锁（需要对应 version 列）或原子条件 UPDATE；两次查询后分别修改可能发生覆盖。JPA 的 JPQL 或 native SQL 批量更新绕过普通实体追踪，需要考虑上下文缓存失效。

JPQL 也是一项容易混淆的知识：`select o from PurchaseOrder o where o.userId = :id` 使用实体类名和 Java 属性名；原生 SQL 使用 `purchase_order` 和 `user_id`。Spring Data 支持两者，具体用哪一个仍然是开发者的设计决定。

### MyBatis-Plus：用 Mapper 和条件构造器表达查询

选择与 Spring Boot 主版本匹配的 MyBatis-Plus starter。在此替代方案中，实体不用 JPA 注解，改用 MyBatis-Plus 的表名映射与普通 Java Bean 属性。

```java
@TableName("purchase_order")
public class PurchaseOrder {
    @TableId
    private Long id;
    @TableField("user_id")
    private Long userId;
    private String status;
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public Long getUserId() { return userId; }
    public void setUserId(Long userId) { this.userId = userId; }
    public String getStatus() { return status; }
    public void setStatus(String status) { this.status = status; }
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

简单单表查询不必写大量 XML；复杂查询仍可定义 Mapper 方法和 XML，精确控制 JOIN 和聚合。原生 MyBatis Mapper 甚至可以完全不使用 MyBatis-Plus：

```java
@Mapper
public interface OrderSqlMapper {
    @Select("""
        select id, user_id as userId, status
        from purchase_order
        where user_id = #{userId} and status = 'PENDING'
        """)
    List<PurchaseOrder> selectPending(@Param("userId") long userId);
}
```

这里使用 MyBatis 的 `org.apache.ibatis.annotations.Select`、`Param` 和 `Mapper`；SQL 通过别名 userId 匹配 Bean 的 userId 属性，MyBatis 根据结果列填充对象；对于更复杂结构，可以使用 XML resultMap 或显式构造器映射。参数值使用 `#{...}` 绑定到 PreparedStatement，而不是拼接到 SQL 字符串。动态列名必须由程序从允许列表选择。

与 JPA 的 markPaid 不同，MyBatis-Plus 中改变查询回来的普通对象并不会自动更新 SQL。我们需要调用 Mapper：

```java
int changed = mapper.update(null,
    Wrappers.<PurchaseOrder>lambdaUpdate()
        .set(PurchaseOrder::getStatus, "PAID")
        .eq(PurchaseOrder::getId, 101L)
        .eq(PurchaseOrder::getStatus, "PENDING")
);
if (changed != 1) {
    throw new IllegalStateException("订单不存在或状态已变化");
}
```

这个例子在 SQL 条件中同时检查旧状态，包含一次明确的写操作。JDBC 同样可以直接执行带旧状态条件的 UPDATE，而 JPA 也能使用显式更新查询，并不是某一类框架独有的能力。

## 3. 实际项目怎么选

| 需求 | 倾向 | 判断理由 |
| --- | --- | --- |
| 快速做常规业务 CRUD | JPA 或 MyBatis-Plus | 两者都能减少模板代码 |
| 复杂报表、多表 JOIN、SQL 优化 | MyBatis / MyBatis-Plus | 更直接地控制 SQL |
| 以对象生命周期、聚合根为中心的业务 | JPA | 持久化上下文和 ORM 特性 |
| 小型独立程序、极少 SQL | JDBC / JdbcTemplate | 依赖少，行为直接 |

没有哪一家一定性能更好。假设列表中有 1000 个订单，先执行 1 次订单查询，然后每次循环再查一个用户，最坏可能出现 1001 次查询（N+1）；即便 MyBatis 没有 JPA 的实体关系概念，也可能写出这种循环 SQL。

首先查看 SQL 次数、索引和返回行数，再处理：

- JPA：使用 DTO 投影、针对查询需求的 fetch join / EntityGraph 或批量加载，避免在序列化阶段触发延迟加载。不要一律把所有关联改成 EAGER，集合 fetch join 和分页组合也需要谨慎检查实际结果及生成 SQL。
- MyBatis / JDBC：显式 JOIN，或者把用户 ID 去重后分批用 IN 查询并在内存关联。仅以批量读取必要数据为目标，避免每行单查。
- 三种方案：列表给出稳定排序且限制条数；分页 count 查询和实体查询都是独立代价。数据量大时按排序键进行游标分页。索引选择仍以数据库 EXPLAIN 和生产分布为依据。

同一个 SQL、同一个索引和同样的数据返回规模下，主要瓶颈可能根本不在 Java 框架。

业务项目中可以组合使用 JDBC 和某种 ORM，例如报表用 JdbcTemplate、实体修改用 JPA；前提是明确数据源、事务管理器和缓存同步边界。避免同一事务中不同访问方式无意识地修改同一实体。有关本地事务和并发写入，参见 [Spring 事务代理](/blog/java/transaction-proxy) 与 [库存条件更新](/blog/java/persistence-transactions)。

## 4. 验证建议

以相同测试数据分别实现三种方式，断言查询用户 7 得到且仅得到订单 101，查询用户 999 得到空列表。再让多条订单共享一个用户，观察额外查询次数。本文 JDBC 和 JdbcTemplate 示例已在 JDK 21、Spring Framework 6.2.6 与 H2 2.3.232 中验证查询结果一致；另在 Spring Boot 3.5.0 的两个独立 H2 练习项目中，实测 JPA 查询及受管理实体的脏检查更新、MyBatis-Plus 3.5.19 查询和条件更新以及原生 MyBatis Mapper，均得到预期结果。此验证使用内存数据库和教学数据，并不代替真实 PostgreSQL 的并发与性能测试。

**记住一句话：** JPA 规定怎么做 ORM，Hibernate 负责实现，Spring Data JPA 简化使用；MyBatis-Plus 则站在 MyBatis 那条线路上。

## 官方参考

- [Jakarta Persistence 3.0 规范](https://jakarta.ee/specifications/persistence/3.0/)
- [Hibernate ORM User Guide](https://docs.hibernate.org/stable/orm/userguide/html_single/)
- [Spring JDBC 核心类](https://docs.spring.io/spring-framework/reference/data-access/jdbc/core.html)
- [MyBatis-Plus 安装与版本选择](https://baomidou.com/en/getting-started/install/)
- [Spring Data JPA 查询方法](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
- [Spring Data JPA 事务](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html)
- [MyBatis SQL 映射](https://mybatis.org/mybatis-3/sqlmap-xml.html)
- [MyBatis-Plus 简介](https://baomidou.com/introduce/)
- [MyBatis-Plus 持久层接口](https://baomidou.com/en/guides/data-interface/)
