---
title: "工程笔记｜前端接口失败，先查 CORS 还是 Nginx？"
date: "2026-12-30"
updatedAt: "2026-12-30T05:18:14Z"
author: "Admin"
summary: "从浏览器到反向代理、后端、数据库逐层分析请求，区分跨域、401、403、404、502 和超时。"
tags: "HTTP,CORS,Nginx,前端联调,排障"
---

# 为什么 curl 成功，浏览器却报错？

API 联调经常遇到这种情况：NestJS 的 curl 可以正常返回，页面却提示 "Failed to fetch"。浏览器发出请求和允许 JavaScript 读取响应是两件不同的事。

![逐层排障](./flow.svg)

## 1. 理解 Origin 与 CORS

浏览器 Origin 由协议、主机和端口构成。

| 页面地址 | 请求地址 | 是否同源 |
| --- | --- | --- |
| http://localhost:5173 | http://localhost:5173/api/tasks | 是 |
| http://localhost:5173 | http://localhost:3000/api/tasks | 否 |
| http://localhost:5173 | http://127.0.0.1:5173/api/tasks | 否 |
| https://example.com | https://example.com/api/tasks | 是 |

对跨源请求，浏览器按 Fetch 和 CORS 规则处理。某些请求会触发预检 OPTIONS，服务端声明允许的来源、方法和头部，浏览器才继续实际请求。其他符合简单请求条件的请求可能直接送到服务器，而其响应仍可能不允许脚本读取。POST JSON（Content-Type: application/json）通常触发预检。

所以 CORS 不是后端认证机制，也不能阻止其他服务器或 curl 请求。真正的访问控制一定由业务后端执行。

## 2. 第一步：打开开发者工具 Network

查看失败请求：

- 实际 Request URL、方法和请求头正确吗？
- 是 OPTIONS 失败，还是实际业务请求失败？
- Status 是网络阻断、4xx、5xx，还是返回了意外的 200 HTML？
- Response Headers 是否有 Access-Control-Allow-Origin？
- Timing 卡在连接、等待首字节还是下载？
- 请求 ID 能否与服务端日志对应？

然后独立请求同一个接口，区分浏览器限制与后端故障。以下命令针对 [NestJS 任务 API](/blog/web-development/nest-task-api) 本地示例。

```bash
curl -i http://127.0.0.1:3000/api/tasks

# 模拟跨域预检
curl -i -X OPTIONS http://127.0.0.1:3000/api/tasks \
  -H 'Origin: http://localhost:5173' \
  -H 'Access-Control-Request-Method: POST' \
  -H 'Access-Control-Request-Headers: content-type'
```

第二条不是在 curl 中执行 CORS 检查，而是手动发送预检格式的请求，查看服务端 CORS 响应。

## 3. 解决方案一：开发代理 + 生产同源

推荐管理后台前端使用固定的相对路径：

```ts
const response = await fetch('/api/tasks')
if (!response.ok) throw new Error('HTTP ' + response.status)
const tasks = await response.json()
```

在 Vite 开发服务器添加代理，常见配置已见 [NestJS 实战](/blog/web-development/nest-task-api)。Vite proxy 只适用于开发服务。打包后的静态文件在 Nginx 上不再运行 Vite，生产环境必须由反向代理接管：

```nginx
server {
    listen 80;
    server_name example.test;
    root /srv/task-app/dist;
    index index.html;

    location /api/ {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 5s;
        proxy_read_timeout 30s;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

这是本地学习配置，部署公开站点需由实际域名和 TLS 配置替换示例，不应在没有认证的情况下直接开放前文内存任务服务。假设 Nest 进程和 Nginx 都运行在宿主机。若使用 Docker，容器内 localhost 指向该容器自己，应改用同一网络下的服务名与容器端口，并让后端监听适当地址。

注意 `proxy_pass` 末尾没有斜杠，因此例中会保留 `/api/tasks` 路径。若改为包含 URI 的 `proxy_pass http://127.0.0.1:3000/`，location 匹配前缀的替换语义就不同，可能导致后端失去 /api 前缀。修改前先执行 `nginx -t`，验证通过后再由有权限的运维人员重载。

## 4. 独立域名确实需要跨域时

比如前端在 app.example.com，API 在 api.example.com。服务器应只允许明确来源。

NestJS 中可在 bootstrap 里配置（替代前面的代理场景）：

```ts
app.enableCors({
  origin: ['https://app.example.com', 'http://localhost:5173'],
  methods: ['GET', 'POST', 'PATCH', 'DELETE', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization', 'X-CSRF-Token'],
  credentials: true,
})
```

浏览器如果需要携带跨源 Cookie：

```ts
await fetch('https://api.example.com/api/tasks', {
  credentials: 'include',
})
```

同时还要满足 Cookie 的域、路径、Secure、SameSite 和浏览器第三方 Cookie 策略。跨源不等于跨站；两个同根域 HTTPS 子域通常同站，但仍不同源。带凭据的 CORS 不可使用 Allow-Origin: *。Cookie 会根据浏览器规则自动携带，涉及写请求时应增加 CSRF 防护。仅启用 CORS 不等于防 CSRF，且不能代替权限检查。

不要给生产代理添加任意来源的 CORS 响应头，也不要通过关闭浏览器安全机制解决联调问题。

## 5. 常见故障对照表

| 症状 | 常见原因 | 首选检查 |
| --- | --- | --- |
| ERR_CONNECTION_REFUSED | 地址错误，服务没有监听 | curl、服务启动日志 |
| OPTIONS 失败 | CORS 响应匹配错误或认证拦截预检 | Request/Response Headers |
| 401 | 登录凭据缺失、过期 | Cookie、Authorization、登录状态 |
| 403 | 当前身份没有该操作权限 | 后端授权日志、资源归属 |
| 404 | 前缀被转发规则误删或路由不存在 | 代理日志与后端实际路径 |
| 502 | 代理无法获得正常的上游响应 | 容器/进程健康、网络地址 |
| 504 | 网关等待上游超时 | 请求耗时、数据库或服务调用 |
| 200 但 JSON 解析失败 | SPA fallback 返回 index.html | Content-Type 与响应正文 |

前端看到的笼统错误与根因并不一一对应。不要只在 UI 层显示一个 toast 就结束：保留请求 ID、HTTP 状态，必要时关联服务端结构化日志。日志需屏蔽密码、令牌、完整 Cookie、敏感响应体。

## 6. 用两次请求定位问题，而不是连续改配置

### 场景 A：后端 200，浏览器报 CORS

假设直接访问 API 返回 200，但 Network 中 POST 前有一条 OPTIONS 401，请先原样复现预检：

```bash
curl -i -X OPTIONS http://127.0.0.1:3000/api/tasks \
  -H 'Origin: http://localhost:5173' \
  -H 'Access-Control-Request-Method: POST' \
  -H 'Access-Control-Request-Headers: content-type,authorization'
```

如果预检经过认证中间件被拒绝，实际 POST 尚未发送。应在正确的入口为允许的 Origin、方法和请求头处理预检，让实际请求继续进入正常身份校验。不要把「允许预检」误解为「允许匿名 POST」。再次检查 Network，预检通常应是 2xx，响应的 Allow-Origin、Allow-Methods、Allow-Headers 应匹配请求。在动态返回不同允许来源的场景还应正确设置 `Vary: Origin`，防止缓存混用不同来源响应。

反过来，如果 OPTIONS 已通过、POST 确实 401，就应排查实际凭据，而不是继续改 CORS。

### 场景 B：浏览器 502，直接 curl 后端 200

在练习机里依次比较同一个路径：

```bash
# 直达后端
curl -i http://127.0.0.1:3000/api/tasks
# 经过使用示例 server_name 的本地 Nginx
curl -i --resolve example.test:80:127.0.0.1 http://example.test/api/tasks
```

若直达后端成功但代理失败，再从 Nginx 运行所在的实际网络环境尝试访问上游。Docker 中需要检查服务名解析及容器端口，不能拿宿主机 curl 成功作为容器内网络畅通的证明。

为便于定位，可以在 Nginx 的 http 上下文定义自有日志格式，在对应 server 中启用：

```nginx
# http 上下文
log_format api_debug 'id=$request_id status=$status '
    'upstream=$upstream_addr upstream_status=$upstream_status '
    'rt=$request_time urt=$upstream_response_time';

# server 块中：按需调整实际日志路径
access_log /var/log/nginx/task-api-access.log api_debug;
# location /api/ 中
proxy_set_header X-Request-ID $request_id;
```

这里没有记录请求体、参数或 Cookie。请求 502 时，upstream_addr 可以帮助发现目标地址错误；出现 504 且 upstream_response_time 较长时，应继续查上游服务耗时、数据库或外部依赖。记录日志后再做一次对照请求，并在后端日志中添加同一 request ID 关联请求。

## 7. 实验：只修改一个变量

1. 启动后端，再直接请求验证 200。
2. 启动前端，从 /api/tasks 经 Vite proxy 请求。
3. 暂时把测试项目里的 proxy target 端口改错，观察 Network 中的代理错误，再还原。
4. 从页面直接请求不同源的后端，观察跨域表现，然后还原到相对路径。
5. 用网络限速复现等待状态；为请求增加合理超时与错误反馈。
6. 发布前在真实反向代理上测试 /api/tasks 与前端刷新路由，而不是只检查首页能否打开。

参考：[Fetch Standard](https://fetch.spec.whatwg.org/)、[MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)、[Vite server.proxy](https://vite.dev/config/server-options#server-proxy)、[Nginx proxy_pass](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass)。
