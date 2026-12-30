---
title: "NestJS 实战｜从 Controller 到可验证的 REST API"
date: "2026-12-30"
updatedAt: "2026-12-30T05:18:14Z"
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

将全局前缀和校验规则单独放到 `src/app-config.ts`，后续启动代码与端到端测试共同使用，避免测试环境漏掉真实配置：

```ts
import { type INestApplication, ValidationPipe } from '@nestjs/common'

export function configureApp(app: INestApplication): void {
  app.setGlobalPrefix('api')
  app.useGlobalPipes(new ValidationPipe({
    transform: true,
    whitelist: true,
    forbidNonWhitelisted: true,
  }))
}
```

`src/main.ts`：

```ts
import { NestFactory } from '@nestjs/core'
import { AppModule } from './app.module'
import { configureApp } from './app-config'

async function bootstrap() {
  const app = await NestFactory.create(AppModule)
  configureApp(app)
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
// src/tasks.module.ts
import { Module } from '@nestjs/common'
import { TasksController } from './tasks.controller'
import { TasksService } from './tasks.service'

@Module({
  controllers: [TasksController],
  providers: [TasksService],
})
export class TasksModule {}
```

```ts
// src/app.module.ts（替换脚手架生成的内容）
import { Module } from '@nestjs/common'
import { TasksModule } from './tasks.module'

@Module({ imports: [TasksModule] })
export class AppModule {}
```

Controller 的构造器参数让 Nest IoC 容器负责创建并注入 TasksService。模块声明了能力的边界：如果 UserModule 也要调用 TasksService，应由 TasksModule 的 exports 导出服务，再在 UserModule 的 imports 引入 TasksModule，而不是在两个模块里独立注册同一个 Service。

默认 singleton scope 下 Provider 由应用共享；request scope 随一次请求创建，可能使依赖它的组件也进入 request scope；transient scope 为消费者提供独立实例。任务清单选择默认单例，因为它负责共享内存数据，但不同应用进程间并不会共享状态。

### 请求到底依次经过什么？

![NestJS 请求与响应生命周期](./lifecycle.svg)

| 机制 | 典型用途 |
| --- | --- |
| Middleware | 原始 HTTP 处理、请求 ID |
| Guard | 根据上下文决定是否允许继续（认证、授权） |
| Interceptor | 执行前后的耗时观测、结果包装 |
| Pipe | 参数类型转换与 DTO 校验 |
| Controller / Service | HTTP 适配与业务规则 |
| Filter | 处理未捕获异常并生成错误响应 |

对一次失败的 POST 而言，DTO 校验位于 Guard 与 Interceptor 的进入阶段之后、Controller 执行之前。若 Pipe 拒绝非法标题，Service 不应收到调用。Interceptor 的正常结果返回按反向顺序经过相应的包装层，未捕获的异常进入适用的 Exception Filter；不是所有请求都会经历每一个步骤。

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

执行 `npm test -- --runInBand tasks.service.spec.ts`。Service 单元测试不能证明 Pipe 和 Controller 的真实挂载，下面再添加 HTTP 端到端测试。脚手架的 Jest 和 Supertest 依赖已存在时直接使用，否则补充相应测试依赖。

替换脚手架默认的 `test/app.e2e-spec.ts`：

```ts
import type { INestApplication } from '@nestjs/common'
import { Test } from '@nestjs/testing'
import request from 'supertest'
import { AppModule } from '../src/app.module'
import { configureApp } from '../src/app-config'

describe('Tasks API', () => {
  let app: INestApplication
  beforeEach(async () => {
    const mod = await Test.createTestingModule({ imports: [AppModule] }).compile()
    app = mod.createNestApplication()
    configureApp(app)
    await app.init()
  })
  afterEach(async () => { await app.close() })

  it('创建、搜索、完成、删除任务', async () => {
    const api = request(app.getHttpServer())
    const { body } = await api.post('/api/tasks')
      .send({ title: ' 测试接口 ' }).expect(201)
    expect(body.title).toBe('测试接口')
    await api.get('/api/tasks').query({ q: body.title })
      .expect(200).expect([{ id: body.id, title: body.title, done: false }])
    await api.patch('/api/tasks/' + body.id).send({ done: true })
      .expect(200).expect({ id: body.id, title: body.title, done: true })
    await api.delete('/api/tasks/' + body.id).expect(204)
    await api.delete('/api/tasks/' + body.id).expect(404)
  })

  it('错误的输入不能进入业务层', async () => {
    const api = request(app.getHttpServer())
    const { body: before } = await api.get('/api/tasks').expect(200)
    await api.post('/api/tasks').send({ title: ' ' }).expect(400)
    await api.post('/api/tasks').send({ title: '合法', admin: true }).expect(400)
    await api.patch('/api/tasks/1').send({ done: 'false' }).expect(400)
    await api.delete('/api/tasks/abc').expect(400)
    const { body: after } = await api.get('/api/tasks').expect(200)
    expect(after).toEqual(before)
  })
})
```

运行 `npm run test:e2e -- --runInBand`。第二条测试同时检查状态码和数据未被改动。日后增加真实身份认证时，再为未登录、无权访问其他用户任务分别补充 401、403 或业务约定的 404 测试。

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

不要因为 Nest 和 Spring Boot 长得像就直接套用所有概念。请求处理生命周期与 Spring MVC 的 Filter、拦截器、参数绑定并非简单的一一对应，实际行为以上面的 Nest 执行过程为准。

参考：[NestJS Controllers](https://docs.nestjs.com/controllers)、[Providers](https://docs.nestjs.com/providers)、[Validation](https://docs.nestjs.com/techniques/validation)、[Testing](https://docs.nestjs.com/fundamentals/testing)、[Request Lifecycle](https://docs.nestjs.com/faq/request-lifecycle)。

下一站：[浏览器接口故障定位](/blog/web-development/browser-api-debugging)。
