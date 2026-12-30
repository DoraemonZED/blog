---
title: "NestJS 实战｜从 Controller 到可验证的 REST API"
date: "2026-12-30"
updatedAt: "2026-12-30T04:38:58Z"
author: "Admin"
summary: "构建带 DTO 验证、依赖注入、错误处理和明确 HTTP 语义的任务接口，连接 Vue 与 React。"
tags: "NestJS,TypeScript,REST API,依赖注入"
---

# 后端不是把几个函数暴露成 HTTP 就结束

NestJS 对 Java 开发者很好理解：它同样利用装饰器、模块和依赖注入组织代码。HTTP handler 类似 Spring MVC 的 Controller，Provider 类似 Spring Bean，但实际运行时是 Node.js，不共享 Java 的线程模型。

这篇实现任务清单 API，供 Vue、React 等客户端联调。先使用内存数据，重点掌握架构职责；它不是可以直接上线的多用户业务系统。

![请求处理流程](./flow.svg)

## 1. API 契约

先定接口，再写代码。响应保持统一的数据结构：

```json
{ "id": 1, "title": "阅读 Nest 文档", "done": false }
```

| HTTP | 路径 | 状态码 |
| --- | --- | --- |
| GET | /api/tasks?q=文档 | 200，数组 |
| POST | /api/tasks | 201，新对象 |
| PATCH | /api/tasks/:id | 200，更新对象 |
| DELETE | /api/tasks/:id | 204，无响应体 |
| 资源不存在 | 上述带 ID 路径 | 404 |
| 参数验证失败 | 请求体或参数 | 400 |

这里 PATCH 仅用于更新 done。实际需求可能另外允许修改标题。

## 2. 创建项目并开启校验

使用官方 CLI 创建项目。

```bash
npx @nestjs/cli new task-api --package-manager npm
cd task-api
npm install class-validator class-transformer
```

在 `src/main.ts` 中全局启用 ValidationPipe：

```ts
import { NestFactory } from '@nestjs/core'
import { ValidationPipe } from '@nestjs/common'
import { AppModule } from './app.module'

async function bootstrap() {
  const app = await NestFactory.create(AppModule)
  app.setGlobalPrefix('api')
  app.useGlobalPipes(new ValidationPipe({
    transform: true,
    whitelist: true,
    forbidNonWhitelisted: true,
  }))
  await app.listen(3000, '127.0.0.1')
}
bootstrap()
```

本例仅监听本机地址。DTO 用 class 而不是 interface：TypeScript interface 在编译后消失，运行时验证需要类型与装饰器元数据。transform 处理传入对象的转换，而不是凭空验证任意 TypeScript 类型。

## 3. DTO 与数据结构

新建 `src/tasks.dto.ts`：

```ts
import { Transform } from 'class-transformer'
import { IsBoolean, IsOptional, IsString, Length, MaxLength } from 'class-validator'

export class CreateTaskDto {
  @Transform(({ value }) =>
    typeof value === 'string' ? value.trim() : value)
  @IsString()
  @Length(1, 100)
  title!: string
}

export class UpdateTaskDto {
  @IsBoolean()
  done!: boolean
}

export class ListTasksDto {
  @IsOptional()
  @IsString()
  @MaxLength(100)
  q?: string
}
```

DTO 只描述接口允许的输入。再单独定义业务对象（此处和 DTO 差别不大，数据库版本会更明显）。

```ts
// src/tasks.service.ts
import { Injectable, NotFoundException } from '@nestjs/common'

export type Task = { id: number; title: string; done: boolean }

@Injectable()
export class TasksService {
  private nextId = 2
  private readonly tasks: Task[] = [
    { id: 1, title: '阅读 Nest 文档', done: false },
  ]

  list(keyword = ''): Task[] {
    const q = keyword.trim().toLowerCase()
    return this.tasks.filter(t => t.title.toLowerCase().includes(q))
      .map(t => ({ ...t }))
  }

  create(title: string): Task {
    const task: Task = { id: this.nextId++, title, done: false }
    this.tasks.push(task)
    return { ...task }
  }

  update(id: number, done: boolean): Task {
    const task = this.tasks.find(t => t.id === id)
    if (!task) throw new NotFoundException('任务不存在')
    task.done = done
    return { ...task }
  }

  remove(id: number): void {
    const index = this.tasks.findIndex(t => t.id === id)
    if (index < 0) throw new NotFoundException('任务不存在')
    this.tasks.splice(index, 1)
  }
}
```

为什么不把 tasks 数组直接写在 Controller 里面？同一份业务也可能由定时任务、消息消费者或其他 Service 调用。Service 提供能力，Controller 适配 HTTP。

## 4. Controller 与 Module

```ts
// src/tasks.controller.ts
import {
  Body, Controller, Delete, Get, HttpCode, Param, ParseIntPipe,
  Patch, Post, Query,
} from '@nestjs/common'
import { CreateTaskDto, ListTasksDto, UpdateTaskDto } from './tasks.dto'
import { TasksService } from './tasks.service'

@Controller('tasks')
export class TasksController {
  constructor(private readonly tasks: TasksService) {}

  @Get()
  list(@Query() query: ListTasksDto) {
    return this.tasks.list(query.q)
  }

  @Post()
  create(@Body() dto: CreateTaskDto) {
    return this.tasks.create(dto.title)
  }

  @Patch(':id')
  update(@Param('id', ParseIntPipe) id: number, @Body() dto: UpdateTaskDto) {
    return this.tasks.update(id, dto.done)
  }

  @Delete(':id')
  @HttpCode(204)
  remove(@Param('id', ParseIntPipe) id: number) {
    return this.tasks.remove(id)
  }
}
```

```ts
// src/app.module.ts（替换脚手架生成的内容）
import { Module } from '@nestjs/common'
import { TasksController } from './tasks.controller'
import { TasksService } from './tasks.service'

@Module({
  controllers: [TasksController],
  providers: [TasksService],
})
export class AppModule {}
```

Controller 的构造器参数让 Nest IoC 容器负责创建并注入 TasksService。默认 scope 下 Provider 在应用内共享实例，但跨进程不会自动共享实例或数据。

## 5. 验证流程

```bash
npm run start:dev

# 另开一个终端，查询并新增
curl -i http://127.0.0.1:3000/api/tasks
curl -i -X POST http://127.0.0.1:3000/api/tasks \
  -H 'Content-Type: application/json' \
  -d '{"title":" 完成联调 "}'
# 全新启动时，新任务 ID 为 2
curl -i -X PATCH http://127.0.0.1:3000/api/tasks/2 \
  -H 'Content-Type: application/json' -d '{"done":true}'
curl -i -X DELETE http://127.0.0.1:3000/api/tasks/2

# 400：空标题、多余字段
curl -i -X POST http://127.0.0.1:3000/api/tasks \
  -H 'Content-Type: application/json' -d '{"title":"  ","admin":true}'
# 404：不存在的任务
curl -i -X DELETE http://127.0.0.1:3000/api/tasks/999
```

脚手架中原来的测试可能引用已移除的 Controller，应替换为自己的测试。比如新建 `src/tasks.service.spec.ts`，使用 Jest：

```ts
import { TasksService } from './tasks.service'

describe('TasksService', () => {
  it('新增、完成、删除，并对未知 ID 报错', () => {
    const service = new TasksService()
    const task = service.create('测试任务')
    expect(service.list('测试')).toEqual([task])
    expect(service.update(task.id, true).done).toBe(true)
    service.remove(task.id)
    expect(service.list('测试')).toEqual([])
    expect(() => service.update(task.id, false)).toThrow('任务不存在')
  })
})
```

执行 `npm test -- --runInBand tasks.service.spec.ts`。再使用 Supertest 或 curl 检查 HTTP 层 DTO 验证。Service 单元测试不能证明 Guard、Pipe 已正确挂载。

## 6. Vite 前端联调

在 Vue 或 React 项目的现有 `vite.config.ts` 内添加 server 配置，保留原来的 Vue 或 React plugins：

```ts
server: {
  proxy: {
    '/api': {
      target: 'http://127.0.0.1:3000',
      changeOrigin: true,
    },
  },
},
```

前端只写 `fetch('/api/tasks')`。开发阶段由 Vite 转发，生产由 Nginx 等反向代理转发，避免在浏览器打包产物内固定 localhost。

## 7. 从学习版本走向生产

- 将内存数组换成 PostgreSQL 等持久化层，用迁移脚本维护 schema。
- 增加用户身份认证与任务所有权验证，禁止只凭 ID 访问其他用户数据。
- 多实例运行时使用同一持久化服务；保留并发冲突处理规则。
- 创建请求若需要重试，加入幂等标识与数据库唯一约束。
- 分页、日志与请求 ID、业务错误监控及速率限制要按场景加入。
- 为错误信息与响应结构建立公开 API 契约，测试非法参数和越权用例。

不要因为 Nest 和 Spring Boot 长得像就直接套用所有概念。比如 Guard 做上下文授权、Pipe 做验证与转换，Interceptor 适合前后置包装逻辑；这些机制有各自生命周期。

参考：[NestJS Controllers](https://docs.nestjs.com/controllers)、[Providers](https://docs.nestjs.com/providers)、[Validation](https://docs.nestjs.com/techniques/validation)、[Testing](https://docs.nestjs.com/fundamentals/testing)。

下一站：[浏览器接口故障定位](/blog/web-development/browser-api-debugging)。
