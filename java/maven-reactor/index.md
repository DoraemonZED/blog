---
title: "Maven 多模块开发：compile、package、install 和本地调试"
date: "2026-12-30"
updatedAt: "2026-12-30T05:17:40Z"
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

再区分三个常见术语：

- **编译**：Java 源码经 javac 编译成 class；资源文件也由 Maven 相应阶段复制到 target/classes。
- **构建**：完整的过程，可能包含编译、测试、打包、检查等多个阶段。package 不必每次 clean，clean 是主动去掉上次构建输出。
- **运行**：启动一个 JVM 加载 class/JAR；不会因为源码文件保存了就自动执行新的字节码。IDE 或 DevTools 可以帮助重编译和重启应用，但不是 Maven 生命周期本身。

Maven 仓库中每个制品通过 Maven 坐标（groupId、artifactId、version，以及 type/classifier 等）定位，例如本例的 `com.example:order-api:1.0.0-SNAPSHOT`。根 Reactor 是一次构建里的模块集合；本地仓库默认 `~/.m2/repository` 用于不同构建共享依赖；远程仓库则提供第三方库或团队发布的制品。SNAPSHOT 是开发中的可变版本，不应该把不同内容以同一正式发布版本覆盖。

### 依赖版本统一，不代表已引入依赖

`dependencies` 中的项目会成为实际依赖，`dependencyManagement` 只是提供版本、范围等管理信息，子模块还需声明 dependency。导入 BOM 是一种统一版本的方式；使用 Spring Boot parent 则还能继承编译和插件配置。类似地，`pluginManagement` 提供插件配置，并不等于每个子模块都执行这个插件目标。

例如，父 POM 管理 Jackson 的版本，order-api 不引用 Jackson 就不必引入它。把所有依赖声明到父 POM 的 dependencies 可能导致每个子模块都继承一堆用不到的依赖。常见 scope 有 compile（默认）、runtime、test、provided，后两者不能简单认为会被打进生产运行时 classpath。

## 3. 搭一个最小项目（Maven 3）

这里使用 JDK 21、Maven 3.x。先运行 `java -version` 和 `mvn -v`，确认 Maven 实际使用的 JDK 也是 21。以 Boot 3.5.0 作为可复现教学版本（正式项目选当前兼容的安全补丁版本）。以下完整 POM 可以直接放到相应目录。

根 `demo/pom.xml`：

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.0</version>
    <relativePath/>
  </parent>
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
</project>
```

子模块 `demo/order-api/pom.xml`：

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <parent>
    <groupId>com.example</groupId>
    <artifactId>demo</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <relativePath>../pom.xml</relativePath>
  </parent>
  <artifactId>order-api</artifactId>
</project>
```

order-api 保持默认 jar 打包，无 Spring Boot 打包插件。在 `order-api/src/main/java/com/example/order/api/OrderView.java` 定义公开 Java record：

```java
package com.example.order.api;
public record OrderView(long id, String status) {}
```

子模块 `demo/order-server/pom.xml`：

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <parent>
    <groupId>com.example</groupId>
    <artifactId>demo</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <relativePath>../pom.xml</relativePath>
  </parent>
  <artifactId>order-server</artifactId>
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
</project>
```

启动类保存为 `order-server/src/main/java/com/example/order/server/OrderApplication.java`：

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

实测：上述完整 POM 和两份 Java 文件在 JDK 21、Maven 3.9.16、Spring Boot 3.5.0 下成功完成 Reactor package；核对普通 API JAR 与可执行 JAR 布局，并在回环地址启动服务，GET /orders/101 返回预期 JSON。

方案 B：如果必须切到子模块单独运行 Maven 3，先在根目录：

```bash
mvn -pl order-api -am install
mvn -f order-server/pom.xml spring-boot:run
```

这样独立启动时，本地仓库已有最新 API 和父 POM。注意 IDE 的工作区模块依赖可能直接引用编译输出，行为与独立 Maven 命令不完全一致。Maven 4 的 Reactor 本地仓库机制也有差异，阅读相应版本文档。

### 为什么只有 server 可以 java -jar？

Boot Maven 插件的 repackage 将启动类与依赖装入特定的可执行 JAR 布局。对比两个 JAR：

```bash
jar tf order-api/target/order-api-1.0.0-SNAPSHOT.jar | grep OrderView
jar tf order-server/target/order-server-1.0.0-SNAPSHOT.jar | grep BOOT-INF/lib/order-api
```

普通 order-api JAR 中 class 在常规包名路径下，server 的 Boot JAR 则将它作为依赖放在 BOOT-INF/lib 中。普通库不需要 main 方法，不能用 java -jar 单独启动。这也说明为什么 server 已运行时，另一个模块重新 package 不会修改 JVM 已加载的类或旧 Boot JAR 内嵌的依赖。

常见选择器：

| 命令 | 用途 |
|---|---|
| `mvn -pl :order-server -am package` | 按 artifactId 选服务，并构建依赖的上游模块 |
| `mvn -pl order-api -amd test` | 同时测试 Reactor 中依赖该 API 的下游模块 |
| `mvn -f order-server/pom.xml spring-boot:run` | 单独启动该模块，先确保独立解析所需依赖已安装 |
| `mvn help:effective-pom -pl :order-server` | 查看实际生效的父配置、版本和插件 |

`-amd` 不自动保证所有被选项目的全部上游模块都已构建，若还有其他未安装的依赖，应组合适当 Maven 选项或统一从根目录构建。不要直接对整棵 Reactor 执行 spring-boot:run：普通库没有启动类。

## 5. 不靠 IDE 的本地断点调试

调试的是 JVM 进程，不是 Maven 项目文件。先构建 server JAR，再开一个仅本机可访问的调试端口（JDWP），应用会等待调试器接入：

```bash
java -agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=127.0.0.1:5005 \
  -jar order-server/target/order-server-1.0.0-SNAPSHOT.jar
```

在 VS Code 安装 Java 调试扩展后，可以在工作区的 .vscode/launch.json 添加：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "java",
      "name": "Attach Order Server",
      "request": "attach",
      "hostName": "127.0.0.1",
      "port": 5005,
      "projectName": "order-server"
    }
  ]
}
```

projectName 使用编辑器实际识别的 Java 项目名，只有一个匹配项目时可以省略。设置 Controller 内断点、启动 Attach 后，再调用 curl，便可以观察 id 参数和返回对象。调试结束后在启动 JVM 的终端 Ctrl+C。JDWP 允许调试器控制 Java 进程，不能暴露到公网，不能当成普通业务端口。

只修改实现时，通常是重编译相关模块，然后重启这个 server。若公共模块的 ABI（方法签名、字段类型等）改变，还要重编译依赖它的模块。跨进程 Feign 服务如果接口契约改变，另一端也需要兼容更新；不是因为两边都依赖同一个 DTO 就能自动同步二进制版本。

## 6. 遇到依赖版本不对怎么办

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
- [Maven POM Reference](https://maven.apache.org/pom.html)
- [Maven 依赖机制](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html)
- [Spring Boot 3.5 Maven 插件运行与调试](https://docs.spring.io/spring-boot/3.5/maven-plugin/run.html)
