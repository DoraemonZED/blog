---
title: "Electron 实战｜安全 IPC 与本地 Markdown 笔记"
date: "2026-12-30"
updatedAt: "2026-12-30T04:38:58Z"
author: "Admin"
summary: "从主进程、渲染进程与 Preload 的职责出发，构建带原生文件对话框的最小桌面编辑器。"
tags: "Electron,IPC,桌面开发,安全"
---

# 网页做桌面应用，为什么不能直接调用 fs？

Electron 把 Chromium、Node.js 与操作系统接口结合起来，让 HTML/CSS/JavaScript 开发者能够开发桌面软件。关键不在于浏览器外壳，而在于如何隔离不同权限。

![Electron 权限与 IPC](./flow.svg)

| 进程或上下文 | 职责 |
| --- | --- |
| Main | 窗口、菜单、原生文件对话框、受控文件操作 |
| Renderer | 用户界面、DOM、普通前端代码 |
| Preload | 在隔离上下文中定义小范围跨进程接口 |
| IPC | 进程间交换可序列化数据 |

如果让 Renderer 拥有 Node.js 全部能力，一段界面脚本中的安全漏洞就可能变成对电脑文件的访问。上下文隔离和沙箱是基础，但还需限制 IPC 的能力与来源。

下面做一个本地 Markdown 纯文本编辑器（不是实时 HTML 渲染器）。功能：用户选择文件打开，编辑，然后通过保存对话框另存。教程不需要加载远程网页。

## 1. 创建最小项目

```bash
mkdir electron-notepad
cd electron-notepad
npm init -y
npm install --save-dev electron
npm pkg set main=main.cjs 'scripts.start=electron .'
```

目录：

```text
main.cjs      主进程
preload.cjs   窄接口
index.html    页面
renderer.js   页面交互
style.css     页面样式
```

每个 Electron 主版本可能更新内置 Chromium 和 Node.js。引入依赖后应提交 lockfile；正式项目持续跟进 Electron 安全更新，不采用随机下载的旧版运行时。

## 2. 主进程提供明确的文件能力

`main.cjs`：

```js
const { app, BrowserWindow, dialog, ipcMain } = require('electron')
const path = require('node:path')
const { pathToFileURL } = require('node:url')
const fs = require('node:fs/promises')

const page = path.join(__dirname, 'index.html')
const trustedUrl = pathToFileURL(page).href
const MAX_BYTES = 1024 * 1024
let win

function assertSender(event) {
  if (!win || win.isDestroyed() || event.sender !== win.webContents ||
      event.senderFrame !== win.webContents.mainFrame ||
      event.senderFrame.url !== trustedUrl) {
    throw new Error('不受信任的 IPC 来源')
  }
}

const filters = [{ name: 'Markdown 或文本', extensions: ['md', 'txt'] }]

function validExtension(file) {
  return ['.md', '.txt'].includes(path.extname(file).toLowerCase())
}

ipcMain.handle('note:open', async event => {
  assertSender(event)
  const result = await dialog.showOpenDialog(win, {
    properties: ['openFile'],
    filters,
  })
  if (result.canceled) return null
  const file = result.filePaths[0]
  if (!validExtension(file)) throw new Error('不支持的文件格式')

  const handle = await fs.open(file, 'r')
  try {
    const stat = await handle.stat()
    if (!stat.isFile() || stat.size > MAX_BYTES) {
      throw new Error('只允许打开小于等于 1 MB 的普通文本文件')
    }
    const buffer = Buffer.alloc(MAX_BYTES + 1)
    let offset = 0
    while (offset < buffer.length) {
      const { bytesRead } = await handle.read(
        buffer, offset, buffer.length - offset, null
      )
      if (bytesRead === 0) break
      offset += bytesRead
    }
    if (offset > MAX_BYTES) throw new Error('文件过大')
    const text = new TextDecoder('utf-8', { fatal: true })
      .decode(buffer.subarray(0, offset))
    return { name: path.basename(file), text }
  } finally {
    await handle.close()
  }
})

ipcMain.handle('note:save', async (event, text) => {
  assertSender(event)
  if (typeof text !== 'string' || Buffer.byteLength(text, 'utf8') > MAX_BYTES) {
    throw new Error('只能保存小于等于 1 MB 的文本')
  }
  const result = await dialog.showSaveDialog(win, {
    defaultPath: 'note.md',
    filters,
  })
  if (result.canceled || !result.filePath) return null
  if (!validExtension(result.filePath)) throw new Error('不支持的文件格式')
  // 学习版直接写入用户选定路径，生产版本增加原子保存和恢复策略。
  await fs.writeFile(result.filePath, text, 'utf8')
  return { name: path.basename(result.filePath) }
})

function createWindow() {
  win = new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: {
      preload: path.join(__dirname, 'preload.cjs'),
      nodeIntegration: false,
      contextIsolation: true,
      sandbox: true,
    },
  })
  win.webContents.setWindowOpenHandler(() => ({ action: 'deny' }))
  win.webContents.on('will-navigate', (event, url) => {
    if (url !== trustedUrl) event.preventDefault()
  })
  win.loadFile(page)
  win.on('closed', () => { win = null })
}

app.whenReady().then(() => {
  createWindow()
  app.on('activate', () => {
    if (BrowserWindow.getAllWindows().length === 0) createWindow()
  })
})
app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit()
})
```

核心不是文件读取函数，而是注意权限最小化：没有接收 Renderer 传来的任意文件路径，不执行命令，不提供通用 read/write API。主进程还检查顶层可信页面的身份，并限制文件内容大小与格式。文件对话框内的路径由用户实际选择。

## 3. Preload 与前端界面

`preload.cjs`：

```js
const { contextBridge, ipcRenderer } = require('electron')

contextBridge.exposeInMainWorld('notes', {
  open: () => ipcRenderer.invoke('note:open'),
  save: text => ipcRenderer.invoke('note:save', text),
})
```

不能把 ipcRenderer 整个挂到 window 上，否则任意脚本可以调用其他 IPC 通道。只暴露业务所需方法，同时在主进程中校验参数。

`index.html`：

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta http-equiv="Content-Security-Policy"
        content="default-src 'none'; script-src 'self'; style-src 'self'">
  <link rel="stylesheet" href="./style.css">
  <title>Markdown 笔记</title>
</head>
<body>
  <header>
    <button id="open">打开</button>
    <button id="save">另存为</button>
    <span id="status" role="status">新笔记</span>
  </header>
  <textarea id="editor" aria-label="笔记" placeholder="# 写下一条笔记"></textarea>
  <script src="./renderer.js"></script>
</body>
</html>
```

`style.css`：

```css
body { margin: 0; padding: 1rem; font-family: system-ui; }
header { display: flex; gap: .5rem; align-items: center; }
textarea { box-sizing: border-box; margin-top: 1rem; width: 100%;
  min-height: 75vh; font: 16px/1.6 monospace; resize: vertical; }
```

`renderer.js`：

```js
const editor = document.querySelector('#editor')
const status = document.querySelector('#status')
const openButton = document.querySelector('#open')
const saveButton = document.querySelector('#save')
let dirty = false

editor.addEventListener('input', () => { dirty = true })

async function run(action) {
  openButton.disabled = saveButton.disabled = true
  editor.disabled = true
  try { await action() }
  catch (error) { status.textContent = String(error.message || error) }
  finally {
    openButton.disabled = saveButton.disabled = false
    editor.disabled = false
  }
}
openButton.addEventListener('click', () => {
  if (dirty && !window.confirm('放弃未保存的编辑并打开其他文件？')) return
  run(async () => {
    const file = await window.notes.open()
    if (!file) return
    editor.value = file.text
    status.textContent = '已打开：' + file.name
    dirty = false
  })
})
saveButton.addEventListener('click', () => run(async () => {
  const file = await window.notes.save(editor.value)
  if (file) {
    status.textContent = '已保存：' + file.name
    dirty = false
  }
}))
```

使用 `textContent` 与 textarea.value，不把文件内容当成 HTML 执行。将来如果实现 Markdown 预览，必须禁止不可信脚本，并对 HTML 输出做安全清理。

启动：`npm start`。

## 4. 实际请求过程

点击「另存为」以后，Renderer 调用 Promise 方法，Preload 通过 invoke 发送消息，Main 验证发送者和内容并弹出系统对话框，用户选择路径后才执行写入，最后返回文件名。取消时返回 null，不把取消误报成失败。

## 5. 真正发布还需要什么

- 关窗未保存提醒：本例只保护切换文件，不保护直接关窗；正式版本在主进程维护或查询 dirty 状态，并处理关闭生命周期。
- 原子写入：先写临时文件，再安全替换，处理磁盘空间不足与平台差异。
- 包装、签名、公证、更新策略：先选 Electron Forge 或合适的构建工具，分别验证目标操作系统。
- IPC 权限测试：错误类型、超长文本、未知通道、非顶层来源均应拒绝。
- 保持 Chromium/Electron 补丁更新，不为了省事关闭 sandbox 和 contextIsolation。

## 6. 验收练习

打开普通文本、编辑并另存、取消保存、打开超过 1 MB 文件、打开非 UTF-8 文件、尝试不同后缀；应分别得到正确反馈。不要用重要文件测试覆盖，先在临时目录创建小样例。

参考：[Electron IPC](https://www.electronjs.org/docs/latest/tutorial/ipc)、[Context Isolation](https://www.electronjs.org/docs/latest/tutorial/context-isolation)、[Security](https://www.electronjs.org/docs/latest/tutorial/security)、[Electron Forge](https://www.electronforge.io/)。
