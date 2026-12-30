---
title: "React 实战｜状态快照、Hook 与搜索竞态"
date: "2026-12-30"
updatedAt: "2026-12-30T04:38:58Z"
author: "Admin"
summary: "从 React 的渲染机制出发，用可筛选的任务列表掌握函数式更新、受控输入、Effect 和网络请求竞态。"
tags: "React,Hooks,TypeScript,前端实战"
---

# React 不是数据变了就改页面

Vue 会根据响应式访问跟踪依赖，React 函数组件则习惯将每次渲染看作一次计算。组件用当前 props 与 state 生成 JSX；调用 setter 请求新的渲染，当前事件处理函数中那份 state 快照并不会被修改。

![React 渲染流程](./flow.svg)

## 1. 一个最小的反直觉例子

```tsx
import { useState } from 'react'

export function Counter() {
  const [count, setCount] = useState(0)
  return (
    <button onClick={() => {
      setCount(count + 1)
      setCount(count + 1)
      setCount(count + 1)
    }}>{count}</button>
  )
}
```

初始为 0 时，点击后通常是 1，而不是 3。三个更新都根据本次渲染中的同一个 count 计算。若确实想连续在前一个结果上加一，应使用函数式更新：

```tsx
setCount(n => n + 1)
setCount(n => n + 1)
setCount(n => n + 1)
```

同理，更新数组不要直接修改现有状态对象再传回同一个引用。用 `map`、`filter` 或展开语法构造新值，使状态变化具备明确的引用语义。

## 2. 创建可搜索的任务列表

```bash
npm create vite@latest react-tasks -- --template react-ts
cd react-tasks
npm install
npm run dev
```

替换 `src/App.tsx`，实现一个完整可运行的本地版本。

```tsx
import { useState } from 'react'
import type { FormEvent } from 'react'

type Task = { id: string; title: string; done: boolean }

export default function App() {
  const [tasks, setTasks] = useState<Task[]>([
    { id: 'a', title: '学习 Hook', done: false },
    { id: 'b', title: '理解 JSX', done: true },
  ])
  const [title, setTitle] = useState('')
  const [keyword, setKeyword] = useState('')

  const visible = tasks.filter(
    t => t.title.toLowerCase().includes(keyword.trim().toLowerCase())
  )
  const remaining = tasks.filter(t => !t.done).length

  function add(e: FormEvent<HTMLFormElement>) {
    e.preventDefault()
    const value = title.trim()
    if (!value) return
    const task = { id: crypto.randomUUID(), title: value, done: false }
    setTasks(old => [...old, task])
    setTitle('')
  }

  function toggle(id: string) {
    setTasks(old => old.map(t =>
      t.id === id ? { ...t, done: !t.done } : t
    ))
  }

  return (
    <main>
      <h1>任务列表</h1>
      <form onSubmit={add}>
        <input value={title} onChange={e => setTitle(e.target.value)}
          placeholder="新任务" maxLength={100} />
        <button>新增</button>
      </form>
      <input value={keyword}
        onChange={e => setKeyword(e.target.value)} placeholder="搜索" />
      <p>未完成：{remaining} / {tasks.length}</p>
      {visible.length === 0 && <p>没有匹配任务</p>}
      <ul>{visible.map(t =>
        <li key={t.id}>
          <label>
            <input type="checkbox" checked={t.done}
              onChange={() => toggle(t.id)} />
            {t.title}
          </label>
          <button onClick={() =>
            setTasks(old => old.filter(x => x.id !== t.id))
          }>删除</button>
        </li>
      )}</ul>
    </main>
  )
}
```

本地开发的 localhost 属于可信上下文，可使用 `crypto.randomUUID`。生产环境应部署 HTTPS。实际服务器接口使用服务端生成的主键；本地版本只用于学习状态管理。

列表筛选和剩余数量都是由 tasks 与 keyword 算出来的，因此不需要 `useEffect` 和额外的 state。若计算量确实过大，应该先用性能分析确认瓶颈，再考虑 `useMemo` 或列表虚拟化。

## 3. Hook 怎么选

| Hook | 应用场景 | 不宜用来做什么 |
| --- | --- | --- |
| useState | 影响 JSX 的局部状态 | 存放任意临时变量 |
| useRef | DOM 引用、不会触发渲染的信息 | 希望改变后自动更新标题 |
| useEffect | 与网络、订阅等外部系统同步 | 计算过滤后的数组 |
| useMemo | 缓存代价较高的纯计算 | 保证业务正确性的唯一手段 |
| useReducer | 多事件驱动复杂状态 | 无必要的简单开关 |

Hook 必须在组件或自定义 Hook 的顶层按固定顺序调用；不要放进 if、for 或事件回调。

## 4. 远程搜索：为什么会出现旧数据覆盖

假设用户依次输入 A、AB，两次请求并发发送。AB 先返回，A 后返回。如果每次完成都直接 setTasks，最终就会显示 A 的结果。

把网络逻辑提取到 `src/useTaskSearch.ts`。后端使用 [NestJS 任务 API](/blog/web-development/nest-task-api)，本地 Vite 代理配置也在该篇。

```ts
import { useEffect, useState } from 'react'

type Task = { id: number; title: string; done: boolean }
type SearchState =
  | { status: 'loading' }
  | { status: 'success'; tasks: Task[] }
  | { status: 'error'; message: string }

export function useTaskSearch(keyword: string): SearchState {
  const [result, setResult] = useState<SearchState>({ status: 'loading' })

  useEffect(() => {
    const controller = new AbortController()
    let active = true
    const timer = setTimeout(async () => {
      if (active) setResult({ status: 'loading' })
      try {
        const params = new URLSearchParams({ q: keyword })
        const res = await fetch('/api/tasks?' + params, {
          signal: controller.signal,
        })
        if (!res.ok) throw new Error('HTTP ' + res.status)
        const tasks: Task[] = await res.json()
        if (active) setResult({ status: 'success', tasks })
      } catch (e) {
        if (active) {
          setResult({
            status: 'error',
            message: e instanceof Error ? e.message : '请求失败',
          })
        }
      }
    }, 250)
    return () => {
      active = false
      clearTimeout(timer)
      controller.abort()
    }
  }, [keyword])

  return result
}
```

在 App 中可读取 `const result = useTaskSearch(keyword)`，根据 status 分支渲染加载中、任务数组或错误。这个 Hook 是网络搜索的独立改造示例，不要把此前本地任务数组直接覆写成服务器返回值而忘了同步增删改。注意防抖期间保留上次结果是当前实现的有意行为，如果产品需要立即清除旧结果，可根据请求关键词记录身份并切换加载态。

开发环境的 Strict Mode 可能主动多执行一次 Effect 的建立与清理，用于发现生命周期问题。正确方法不是用 ref 阻止重复执行，而是确保清理能取消定时器、订阅以及无效请求。

## 5. 状态归属比框架技巧更重要

- 表单内容：页面局部状态。
- 搜索条件：如果需要分享链接，可放 URL query。
- 跨页面客户端偏好：考虑 Context 或状态管理库。
- 接口返回的列表：带有服务端版本、加载状态和失效规则，实际项目可使用 TanStack Query 等请求缓存库，而不必为每个页面复制手写 Effect。

浏览 [Vue 任务管理](/blog/web-development/vue-task-board)，会发现它们都遵循相同的业务设计：单一数据源、派生状态、按职责拆分组件。但更新机制不同，不能把 Vue 的对象原地变更习惯照搬到 React state。

## 6. 实验

1. 把三次 setCount 改成函数式更新，观察结果。
2. 把 tasks 改成原地 `push` 后传入同一引用，观察错误行为，再恢复不可变更新。
3. 接入后端后在 Network 中选择慢速网络，连续输入多个关键词，检查过期请求。
4. 在列表中间删除一项，验证 key 稳定。
5. 执行 `npm run build`。

参考：[State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)、[Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)、[You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)。
