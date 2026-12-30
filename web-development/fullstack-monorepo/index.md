---
title: "工程笔记｜Vue / React 与 NestJS 共享代码的 Monorepo"
date: "2026-12-30"
updatedAt: "2026-12-30T05:18:14Z"
author: "Admin"
summary: "用 pnpm workspace 搭建可共享类型与纯函数的全栈仓库，理解 ESM、CJS、包边界与部署路径。"
tags: "Monorepo,pnpm,TypeScript,ESM,CJS,全栈架构"
---

# 共享代码不等于复制后端代码到前端

一个全栈应用通常包含前端项目、Node.js API 项目，以及双方共用的类型和工具。如果维护多个 Git 仓库，经常会遇到接口类型不一致或公共包版本来不及更新。Monorepo 让相关项目在一个仓库中开发，但每个包仍有自己的依赖、构建产物与部署生命周期。

![Monorepo 依赖方向](./flow.svg)

## 1. 文件结构与边界

```text
task-platform/
  package.json
  pnpm-workspace.yaml
  pnpm-lock.yaml
  apps/
    web/           Vue 或 React + Vite
    api/           NestJS
  packages/
    contracts/     接口类型与可跨端纯函数
```

将 [Vue 任务管理](/blog/web-development/vue-task-board) 或 [React 搜索](/blog/web-development/react-task-search) 的 Vite 项目放到 apps/web，将 [NestJS API](/blog/web-development/nest-task-api) 放到 apps/api（不带 node_modules、dist 及子项目 .git）。移除复制进来的子项目 npm lockfile，统一根目录使用 pnpm-lock.yaml，不在同一项目混用包管理器。

根 `pnpm-workspace.yaml`：

```yaml
packages:
  - 'apps/*'
  - 'packages/*'
```

根 `package.json`：

```json
{
  "name": "task-platform",
  "private": true,
  "scripts": {
    "build": "pnpm -r run build"
  }
}
```

将 apps/web/package.json 的 name 改成 `@tasks/web`，apps/api/package.json 改成 `@tasks/api`，其他脚手架配置保留。正式项目应明确 Node.js 与 pnpm 版本，并提交锁文件。

## 2. 设计共享包

可共享：网络契约、纯数据结构、无环境依赖的工具函数。

不应跨端共享：数据库连接、服务器凭据、文件系统操作、后端授权逻辑（客户端可以共享提示规则，但后端必须独立验证）。

创建 `packages/contracts/src/index.ts`：

```ts
export interface Task {
  id: number
  title: string
  done: boolean
}

export interface CreateTask {
  title: string
}

export const TASK_TITLE_LIMIT = 100

export function normalizeTaskTitle(input: string): string {
  return input.trim()
}
```

接口 TypeScript 类型只做编译期约束；即使前后端共用 interface，后端仍需 ValidationPipe 等运行时校验。

## 3. ESM、CommonJS 到底怎么选

| 格式 | 使用语法 | 常见环境 |
| --- | --- | --- |
| ECMAScript Module | import/export | Vite、新版 Node.js 项目 |
| CommonJS | require/module.exports | 旧版 Node.js 与传统 NestJS 配置 |

如果整个工作区都明确采用 ESM，公共包仅构建 ESM 往往最简单。若现有 NestJS 项目仍使用 CommonJS，而前端 Vite 主要使用 ESM，可以用双入口明确兼容，而不是猜测不同运行时是否支持 require(ESM)。

新版 Node.js 在满足条件时可以同步加载不含顶层 await 的 ESM，但旧 Node.js、相关工具链及复杂模块图可能不同。若选择 ESM-only，先验证部署运行时、测试框架和所有消费者。

本例演示适用于简单、无状态、无外部依赖共享工具的双入口方案。固定 TypeScript 5.9.x，以免将教学配置与后续编译器的弃用变动混用。

在 `packages/contracts/package.json` 中定义：

```json
{
  "name": "@tasks/contracts",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "exports": {
    ".": {
      "import": {
        "types": "./dist/esm/index.d.ts",
        "default": "./dist/esm/index.js"
      },
      "require": {
        "types": "./dist/cjs/index.d.ts",
        "default": "./dist/cjs/index.js"
      }
    }
  },
  "main": "./dist/cjs/index.js",
  "types": "./dist/esm/index.d.ts",
  "files": ["dist"],
  "scripts": {
    "build": "tsc -p tsconfig.esm.json && tsc -p tsconfig.cjs.json && node scripts/cjs-package.cjs"
  },
  "devDependencies": {
    "typescript": "~5.9.0"
  }
}
```

`packages/contracts/tsconfig.esm.json`：

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ES2022",
    "moduleResolution": "Bundler",
    "rootDir": "src",
    "outDir": "dist/esm",
    "strict": true,
    "declaration": true,
    "types": []
  },
  "include": ["src"]
}
```

`packages/contracts/tsconfig.cjs.json`：

```json
{
  "extends": "./tsconfig.esm.json",
  "compilerOptions": {
    "module": "CommonJS",
    "moduleResolution": "Node",
    "outDir": "dist/cjs"
  }
}
```

`packages/contracts/scripts/cjs-package.cjs`：

```js
const fs = require('node:fs')
const path = require('node:path')
fs.writeFileSync(
  path.join(__dirname, '..', 'dist', 'cjs', 'package.json'),
  '{"type":"commonjs"}\n'
)
```

ESM 入口由根 type:module 识别；CJS 输出也使用 .js，因此必须在 dist/cjs 下明确声明 type:commonjs。exports 根据消费者的导入方式选择代码和类型声明。若公共包以后拆分多个源码文件，还需保证 ESM 相对导入路径符合 Node.js 扩展名约定，可迁移到适配双入口的构建工具。

双入口还有一个隐患：同一个 Node 进程如果同时加载两个入口，可能获得两份不同的模块实例。这个方案仅用于纯函数、接口或常量，不要用来共享需要全局单例语义的对象、连接池或可变状态。

## 4. 让两个应用使用公共包

在两个应用已有的 package.json dependencies 中加入：

```json
"@tasks/contracts": "workspace:*"
```

从根目录执行：

```bash
pnpm install
pnpm --filter @tasks/contracts build
pnpm -r run build
```

workspace:* 表示应当使用本地 workspace 包，不会错误地从 registry 安装另一个同名包。pnpm 的递归执行会根据依赖关系安排构建，确保 contracts 在依赖它的项目之前构建。

随后在应用代码内正常导入：

```ts
import { normalizeTaskTitle, TASK_TITLE_LIMIT } from '@tasks/contracts'
import type { Task, CreateTask } from '@tasks/contracts'

export function validDraft(task: CreateTask): boolean {
  const title = normalizeTaskTitle(task.title)
  return title.length > 0 && title.length <= TASK_TITLE_LIMIT
}

export function doneCount(tasks: Task[]): number {
  return tasks.filter(t => t.done).length
}
```

前端把接口类型导入本项目；后端可以复用常量，但 DTO 仍通过 class-validator 独立校验。

## 5. 验收打包产物

先确认 ESM 与 CJS 入口都能正常执行：

```bash
pnpm --filter @tasks/contracts exec node --input-type=module -e \
  "import {normalizeTaskTitle} from '@tasks/contracts'; console.log(normalizeTaskTitle(' x '))"
pnpm --filter @tasks/contracts exec node -e \
  "console.log(require('@tasks/contracts').normalizeTaskTitle(' x '))"
```

都应该输出 x。然后分别启动两个开发服务：

```bash
pnpm --filter @tasks/api start:dev
# 另一个终端
pnpm --filter @tasks/web dev
```

初次及公共包修改后都需重新构建 contracts，因为入口指向 dist，而不是 TS 源文件。双入口方案还可以在完成首次 build 后，在两个额外终端分别启动增量监听：

```bash
# 终端 A
pnpm --filter @tasks/contracts exec tsc -p tsconfig.esm.json --watch
# 终端 B
pnpm --filter @tasks/contracts exec tsc -p tsconfig.cjs.json --watch
```

首次 build 写入的 dist/cjs/package.json 必须保留。若 dist 被删除、脚本改变或发生构建错误，先停止监听并重新完整构建。线上 CI 仍应执行干净的完整构建，而不是使用这两个常驻进程的产物。

### 导入失败时，逐层验证包解析

| 报错 | 优先确认 |
| --- | --- |
| Cannot find module '@tasks/contracts' | workspace 发现是否正常、消费者是否声明直接依赖 |
| Cannot find declaration file / TS2307 | exports.types 路径和 .d.ts 是否真的存在 |
| ERR_REQUIRE_ESM / require is not defined | CJS 消费者是否选中 require 入口，输出格式与 package.json type 是否一致 |
| 本地 dev 成功但线上找不到包 | 发布产物是否包含工作区运行时依赖，软链接目标是否和部署包一起存在 |
| 改源码页面没有变化 | contracts 的 dist 是否更新，前端是否仍使用旧预构建 |

在根目录执行：

```bash
pnpm --filter @tasks/web why @tasks/contracts
pnpm --filter @tasks/api exec node -p "require.resolve('@tasks/contracts')"
pnpm --filter @tasks/contracts build
pnpm --filter @tasks/web build
```

前两条分别检查前端依赖边及 CJS 实际解析路径。IDE 能找到 TS 源码不是运行成功的证明；`paths` 别名可能仅帮助 TypeScript 解析类型，不会自动让 Node.js 找到对应运行文件。共享工作区包的 exports 是运行时边界，不能用任意跨包相对路径绕过它。

Vite 开发时会区别处理链接的 workspace 依赖与普通 npm 包，默认将符合条件的链接 ESM 包当成源码分析。若确认生成文件已更新、重启仍出现缓存问题，可尝试 `pnpm --filter @tasks/web dev --force` 重新预构建依赖。不要把清缓存当作每次构建的固定步骤。

## 6. 环境变量和部署

Vite 中以 VITE_ 开头、暴露给客户端的环境变量可被写入打包文件，任何访问页面的人都能查看，绝不能保存数据库密码或服务端 token。前端使用相对路径 /api 即可；后端通过自己的运行时环境变量读取数据库连接配置。

构建与部署拆分：

- Web：构建生成静态 dist，交给 Nginx。
- API：构建 Nest 应用，打包运行时依赖及 contracts 产物，启动 Node 服务。不能只把 apps/api/dist 复制到另一台机器，因为运行时仍要解析 @tasks/contracts。可在目标系统按同一 lockfile 安装生产依赖、提前构建共享包，或构造包含完整运行时依赖的独立镜像，再从这个镜像直接启动验证。
- Contracts：仅作为依赖，不需要单独运行服务。
- SQLite/PostgreSQL 等数据：独立持久化与备份，不在部署时重置。

CI 可按变更范围构建受影响的依赖和消费者。初学阶段从完整递归构建与测试开始更可靠，仓库变大后再增加缓存和任务过滤。

最终验收：修改公共类型后，两端编译能及时发现不一致；检查前端构建中是否意外引用 Node 专属模块或敏感配置；用部署产物独立启动 API，避免只在 monorepo 源码环境里能运行。

参考：[pnpm Workspaces](https://pnpm.io/workspaces)、[pnpm Filtering](https://pnpm.io/filtering)、[Node.js Packages](https://nodejs.org/api/packages.html)、[Vite Env and Mode](https://vite.dev/guide/env-and-mode)、[Dependency Pre-Bundling](https://vite.dev/guide/dep-pre-bundling)。
