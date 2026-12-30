---
title: "Maven 多模块开发：compile、package、install 和本地调试"
date: "2026-12-30"
updatedAt: "2026-12-30T04:36:51Z"
author: "Admin"
summary: "从 API 公共模块与订单服务的依赖关系入手，理解 Maven Reactor、局部构建和 Spring Boot JAR。"
tags: "Java,Maven,Spring Boot,多模块,构建"
---

# Maven 多模块开发：compile、package、install 和本地调试

如果一个项目有几十个 Maven 模块，却只有几个真正能启动的 Spring Boot 服务，应该怎样构建？公共模块改了一行代码，是否每次都要 install？

## 1. 模块不是微服务

假设项目中有如下结构：

```text
demo/
├── pom.xml
├── order-api/
│   ├── pom.xml
│   └── src/main/java/...
└── order-server/
    ├── pom.xml
    └── src/main/java/.../OrderApplication.java
```

order-api 定义 DTO 或接口，不启动；order-server 有 Spring Boot 启动类，它才是进程。依赖 JAR 只是把 Java 类加载进当前 JVM，不能与其他服务独立部署、伸缩，也不会自动发 HTTP 请求。

![多模块构建顺序](./layers.svg)

根 POM 既可以作聚合项目（modules），也可以作父 POM（parent）。二者不是一回事：聚合决定参与构建哪些模块，继承决定子模块继承哪些配置。同一个 POM 可以承担两种角色。

## 2. Maven 生命周期到底执行了什么

| 命令 | 主要输出与作用 |
| --- | --- |
| mvn compile | target/classes 中编译好的主代码 |
| mvn test | 运行单元测试（通常由 Surefire 负责） |
| mvn package | 执行前置阶段并打包，例如 target/*.jar |
| mvn verify | 打包并执行绑定在后续阶段的验证任务 |
| mvn install | 将构建产物和 POM 安装到本机 Maven 仓库 |
| mvn deploy | 发布制品到配置好的远程 Maven 制品仓库 |

install 不是安装操作系统应用，也不是上线服务。deploy 不是部署 Kubernetes 或更新生产服务器。两者都是制品管理阶段。clean 属于另一条生命周期，它通常删除 target。

## 3. 搭一个最小项目（Maven 3）

这里使用 JDK 21，并从 Spring Initializr 创建一个与 JDK 21 兼容的 Spring Boot 项目。下列 POM 是把该项目改造成多模块时的关键片段，保留 Initializr 生成的父版本、依赖管理及 XML 声明。

根 pom.xml 增加：

```xml
<groupId>com.example</groupId>
<artifactId>demo</artifactId>
<version>1.0.0-SNAPSHOT</version>
<packaging>pom</packaging>
<modules>
  <module>order-api</module>
  <module>order-server</module>
</modules>
<properties>
  <java.version>21</java.version>
</properties>
```

order-api/pom.xml 与 order-server/pom.xml 都声明相同的 parent（默认相对路径 ../pom.xml）：

```xml
<parent>
  <groupId>com.example</groupId>
  <artifactId>demo</artifactId>
  <version>1.0.0-SNAPSHOT</version>
  <relativePath>../pom.xml</relativePath>
</parent>
<artifactId>order-api</artifactId>
```

order-api 保持默认 jar 打包，无 Spring Boot 打包插件，定义一个已有包名的公开 Java record：

```java
package com.example.order.api;
public record OrderView(long id, String status) {}
```

order-server 的 artifactId 改为 order-server，增加依赖：

```xml
<dependencies>
  <dependency>
    <groupId>com.example</groupId>
    <artifactId>order-api</artifactId>
    <version>${project.version}</version>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
  </dependency>
</dependencies>
<build>
  <plugins>
    <plugin>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-maven-plugin</artifactId>
    </plugin>
  </plugins>
</build>
```

启动类放在 order-server 中：

```java
package com.example.order.server;

import com.example.order.api.OrderView;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.*;

@SpringBootApplication
@RestController
public class OrderApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }

    @GetMapping("/orders/{id}")
    OrderView order(@PathVariable long id) {
        return new OrderView(id, "PENDING");
    }
}
```

## 4. 依赖模块改了，怎么快速跑起来

方案 A：从根目录用 Reactor 一次构建目标服务与它的依赖模块。

```bash
mvn -pl order-server -am clean package
java -jar order-server/target/order-server-1.0.0-SNAPSHOT.jar
```

-pl 指定项目，-am 同时构建被选中项目依赖的上游模块。在同一次 Maven 3 Reactor package 中，可以用本次生成的 order-api 产物，不必先 install。普通 module JAR 应保留正常结构，只有启动服务做 Spring Boot repackage。

另开终端：

```bash
curl http://localhost:8080/orders/101
# 预期 {"id":101,"status":"PENDING"}
```

方案 B：如果必须切到子模块单独运行 Maven 3，先在根目录：

```bash
mvn -pl order-api -am install
mvn -f order-server/pom.xml spring-boot:run
```

这样独立启动时，本地仓库已有最新 API 和父 POM。注意 IDE 的工作区模块依赖可能直接引用编译输出，行为与独立 Maven 命令不完全一致。Maven 4 的 Reactor 本地仓库机制也有差异，阅读相应版本文档。

## 5. 遇到依赖版本不对怎么办

1. 确认当前运行服务进程是否已重启，普通 JVM 不会自动读取重新打包的 JAR。
2. 使用 mvn -pl order-server dependency:tree 查看依赖版本；如果独立解析失败，先按方案 B 安装上游。
3. 检查 API 是否错误地被 Spring Boot 插件变成只能按可执行布局使用的 JAR。公共模块通常不做 repackage。
4. 如果有多份同名 SNAPSHOT，从根目录统一构建一次；不要第一反应删除整个 ~/.m2。
5. 修改普通代码通常不需要重新下载依赖，pom.xml 改动才可能引入新的依赖解析。

**工程经验：** 日常迭代优先通过根目录的 -pl/-am 构建目标和依赖，独立仓库之间共享 API 制品时才依赖 install 或 deploy。不要把源码模块边界等同于运行时服务边界。

## 官方参考

- [Maven 3 多模块指南](https://maven.apache.org/guides/mini/guide-multiple-modules.html)
- [Maven 4 多项目构建](https://maven.apache.org/guides/mini/guide-multiple-subprojects-4.html)
- [Maven 生命周期](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)
