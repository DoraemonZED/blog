---
title: "现代客户端与全栈开发｜专题路线图"
date: "2026-12-30"
updatedAt: "2026-12-30T04:38:58Z"
author: "Admin"
summary: "以任务管理和桌面笔记项目贯通 Vue、React、NestJS、Electron、Flutter、HTTP 联调与 Monorepo。"
tags: "学习路线,前端,全栈,桌面开发,移动开发"
---

# 不必一口气学完所有框架

这里不是必须按编号读完的课程，而是一组可以独立阅读、随时搭建小项目的技术专题。适合了解 Java 或 JavaScript 基础、想补全现代前端、跨端与 Node.js 工程体系的开发者。

![学习路线](./flow.svg)

## 技术栈一览

| 技术 | 在架构中的位置 | 最适合练习的内容 |
| --- | --- | --- |
| Vue | Web 界面层 | ref、computed、组件通信 |
| React | Web 界面层 | 状态快照、Hooks、数据流 |
| NestJS | Node.js 服务端 | 模块、依赖注入、REST API |
| Electron | 桌面应用 | 进程模型、IPC、原生能力 |
| Flutter | 跨端 UI 框架 | Dart、Widget、异步、平台差异 |
| Vite、pnpm | 工程工具 | 本地构建、共享依赖、部署 |

Vue / React 都解决 Web UI 的状态到界面的更新问题，不是必须同时使用的上下游技术；NestJS 则是后端，不属于界面框架。Electron 可以利用 Web 前端，Flutter 则主要使用 Dart 与 Widget 体系，不是用于嵌入 React 代码的容器。

## 路线一：Web 页面与 API

- [Vue 3 任务管理页面](/blog/web-development/vue-task-board)：学习响应式、派生数据、父子组件通信，做出可增删改查的本地清单。
- [React 状态快照与搜索列表](/blog/web-development/react-task-search)：对比相同需求，理解 state 和 Effect，以及远程搜索时的请求竞态。
- [NestJS REST API](/blog/web-development/nest-task-api)：从接口契约、DTO 到 Service，最后使用 curl 和前端代理验证。

把三篇结合起来，任选一种前端与 NestJS 联调。初期采用内存模拟数据理解前后端边界；后面再增加数据库、身份认证和分页。

## 路线二：桌面与移动端

- [Electron 本地 Markdown 笔记](/blog/web-development/electron-notepad)：在桌面上使用原生文件对话框，了解权限隔离与安全 IPC。
- [Flutter 网络任务列表](/blog/web-development/flutter-network-list)：加载任务、重试、空列表和模拟 HTTP 测试，掌握跨端应用的数据流。

两篇可以独立阅读。Electron 示例不需要先完成 Web 任务项目；Flutter 先用公共模拟接口，然后可接自己的 API。

## 路线三：工程实践

- [浏览器接口失败的诊断流程](/blog/web-development/browser-api-debugging)：区分 CORS、认证、反向代理、服务端失败和超时。
- [前后端共享代码的 Monorepo](/blog/web-development/fullstack-monorepo)：把前端、后端和无环境依赖的公共代码组织在同一个仓库，理解 ESM / CJS。

## 怎么学习效果最好

1. 读懂一张数据流图，先用一句话解释各层做什么。
2. 按文章建立项目，在自己的终端跑通最小示例。
3. 改一个参数，故意制造错误，观察工具的提示。
4. 增加一项真实功能，写一条验收测试。
5. 记录平台、依赖版本和验证结果。

文章示例以官方文档所描述的标准接口为基础，工具链会变化，建议保留锁文件并以本机实际运行结果为准。涉及服务端认证、外部部署、桌面权限的学习示例不应未经改造上线。
