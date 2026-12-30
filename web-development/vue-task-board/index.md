---
title: "Vue 3 实战｜从响应式原理到任务管理页面"
date: "2026-12-30"
updatedAt: "2026-12-30T04:38:58Z"
author: "Admin"
summary: "用任务清单理解 ref、computed、watch、组件通信和 Composition API，然后接入真实接口。"
tags: "Vue 3,TypeScript,Composition API,前端实战"
---

# 从一个任务清单开始

做一个简单的项目看板：新增任务、勾选完成、搜索、展示剩余数量。先不引入状态管理框架和路由。这个看似普通的页面，恰好可以讲清楚 Vue 3 最重要的概念：状态、依赖跟踪、模板更新，以及组件如何分工。

![Vue 响应式数据流](./flow.svg)

## 1. Vue 到底做了什么

如果使用原生 JavaScript，新增一条任务后可能要手动 `appendChild`、修改统计文字，还要判断当前搜索条件是否匹配。Vue 的工作方式则是维护一个状态模型，把 UI 声明成状态的函数。

`ref` 用于创建响应式值。JavaScript 中通过 `.value` 读取或写入，模板中顶层 ref 通常自动解包。对对象形式的状态，`reactive` 使用 Proxy 跟踪属性访问。组件执行渲染时读取某个响应式值，Vue 便可以记录它与渲染之间的依赖；写入之后，相关更新会被调度执行，并非每次赋值都立即重建整个 DOM。

| API | 主要用途 | 示例 |
| --- | --- | --- |
| ref | 单个状态或可整体替换的数据 | 搜索词、任务数组 |
| reactive | 统一管理对象的属性 | 表单对象 |
| computed | 依赖其他状态的派生值 | 剩余任务数 |
| watch | 状态变化产生外部副作用 | 请求、写入存储 |
| onMounted | 挂载后与外部系统交互 | 初始化观察器 |

`computed` 会根据依赖缓存结果，应保持 getter 无副作用；不要在 getter 中修改任务、请求后端或操作 DOM。一个常见错误是把剩余数量也放进 `ref` 手工维护，这样删除任务时很容易忘记同步。

## 2. 创建项目

准备支持 Vite 的 Node.js LTS，创建 Vue + TypeScript 项目：

```bash
npm create vite@latest task-board -- --template vue-ts
cd task-board
npm install
npm run dev
```

创建以下三个文件，默认的 `src/main.ts` 保留即可。

```text
src/
  types.ts
  components/TaskRow.vue
  App.vue
```

`src/types.ts`：

```ts
export interface Task {
  id: number
  title: string
  done: boolean
}
```

子组件 `src/components/TaskRow.vue` 只负责一行任务。父组件提供数据，子组件通过事件表达用户意图。

```vue
<script setup lang="ts">
import type { Task } from '../types'

defineProps<{ task: Task }>()
const emit = defineEmits<{
  toggle: [id: number]
  remove: [id: number]
}>()
</script>

<template>
  <li>
    <label>
      <input
        type="checkbox"
        :checked="task.done"
        @change="emit('toggle', task.id)"
      />
      <span :style="{ textDecoration: task.done ? 'line-through' : 'none' }">
        {{ task.title }}
      </span>
    </label>
    <button type="button" @click="emit('remove', task.id)">删除</button>
  </li>
</template>
```

## 3. 完成父组件

`src/App.vue`：

```vue
<script setup lang="ts">
import { computed, ref } from 'vue'
import TaskRow from './components/TaskRow.vue'
import type { Task } from './types'

const tasks = ref<Task[]>([
  { id: 1, title: '阅读 Vue 文档', done: false },
  { id: 2, title: '安装开发环境', done: true },
])
let nextId = 3
const title = ref('')
const keyword = ref('')

const visibleTasks = computed(() => {
  const q = keyword.value.trim().toLowerCase()
  return tasks.value.filter(t => t.title.toLowerCase().includes(q))
})
const remaining = computed(() => tasks.value.filter(t => !t.done).length)

function add() {
  const value = title.value.trim()
  if (!value) return
  tasks.value.push({ id: nextId++, title: value, done: false })
  title.value = ''
}
function toggle(id: number) {
  const task = tasks.value.find(t => t.id === id)
  if (task) task.done = !task.done
}
function remove(id: number) {
  tasks.value = tasks.value.filter(t => t.id !== id)
}
</script>

<template>
  <main>
    <h1>任务清单</h1>
    <form @submit.prevent="add">
      <input v-model="title" placeholder="输入任务" maxlength="100" />
      <button>新增</button>
    </form>
    <input v-model="keyword" placeholder="搜索" />
    <p>尚未完成：{{ remaining }} / {{ tasks.length }}</p>
    <ul>
      <TaskRow
        v-for="task in visibleTasks"
        :key="task.id"
        :task="task"
        @toggle="toggle"
        @remove="remove"
      />
    </ul>
    <p v-if="visibleTasks.length === 0">没有匹配的任务</p>
  </main>
</template>

<style scoped>
main { max-width: 38rem; margin: 3rem auto; padding: 1rem; }
input, button { padding: .5rem; margin: .25rem; }
li { display: flex; justify-content: space-between; align-items: center; }
</style>
```

操作：新增任务，勾选任务，输入不存在的搜索词，再清空搜索词。剩余数量应该始终准确，页面不应显示被删除的任务。

### 为什么需要 key？

Vue 需要根据 key 识别列表中的组件身份。删除中间的一项时，如果使用数组索引作为 key，后续行可能复用原来属于其他任务的组件实例，导致输入框焦点、局部状态错位。业务主键是更好的选择。

## 4. 接口搜索：watch 的正确场景

本地搜索无需 watch。若数据很多，要由后端负责检索，此时可把下面的代码作为改造方案，替换本地筛选逻辑。先完成 [NestJS 任务 API](/blog/web-development/nest-task-api) 并按照后文 Vite 代理配置启动后端。

```ts
import { ref, watch } from 'vue'
import type { Task } from './types'

const keyword = ref('')
const tasks = ref<Task[]>([])
const loading = ref(false)
const error = ref('')

watch(keyword, async (q, _, onCleanup) => {
  const controller = new AbortController()
  let active = true
  onCleanup(() => {
    active = false
    controller.abort()
  })
  loading.value = true
  error.value = ''
  try {
    const params = new URLSearchParams({ q })
    const response = await fetch('/api/tasks?' + params, {
      signal: controller.signal,
    })
    if (!response.ok) throw new Error('接口请求失败')
    const data: Task[] = await response.json()
    if (active) tasks.value = data
  } catch (e) {
    if (active) error.value = e instanceof Error ? e.message : '未知错误'
  } finally {
    if (active) loading.value = false
  }
}, { immediate: true })
```

这里有两个细节：

- `onCleanup` 在下一次请求前或 watcher 被停止时使本次请求失效。
- 仅停止网络还不够稳妥，因为响应可能已经到达并进入异步处理；`active` 保护后续状态写入。

接入后端后，新增、修改和删除也应调用对应接口并刷新列表。本例统计数量将只覆盖当前返回列表，若需要全局统计，增加独立的统计接口。大型项目还应增加防抖、服务端分页以及请求缓存。

## 5. 工程中如何拆分

先把列表、表单、工具栏组件化；当两个页面都需要相同的服务端数据逻辑时，再提取 `useTasks` 组合式函数；需要跨页面共享真正的客户端状态（例如主题或用户选择）时才考虑 Pinia。不要默认把所有接口响应都放进全局 store。

常见问题：

- 模板不更新：是否把 reactive 对象的普通属性直接解构成了非响应式变量？
- 计算属性不更新：是否依赖普通变量而非响应式数据？
- 修改 props：子组件应发出事件，交由所有者更新数据。
- 刷新数据消失：本示例没有持久化，属于预期现象。

## 6. 练习与验收

1. 增加「未完成 / 已完成 / 全部」筛选，使用 computed。
2. 将输入表单提取成独立组件，只在提交时 emit 标题。
3. 用开发者工具的慢速网络模拟快速切换搜索词，确认不会出现旧结果覆盖新结果。
4. 执行 `npm run build` 检查生产构建。

参考：[Vue 响应式基础](https://vuejs.org/guide/essentials/reactivity-fundamentals.html)、[深入响应式系统](https://vuejs.org/guide/extras/reactivity-in-depth.html)、[侦听器](https://vuejs.org/guide/essentials/watchers.html)。

上一站：[现代客户端开发学习地图](/blog/web-development/guide)；对照学习：[React 状态与搜索列表](/blog/web-development/react-task-search)。
