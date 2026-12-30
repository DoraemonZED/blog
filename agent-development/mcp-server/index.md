---
title: "MCP 实战：写一个可被不同客户端调用的订单工具服务"
date: "2026-12-30"
updatedAt: "2026-12-30T05:19:08Z"
author: "Admin"
summary: "讲清 Host、Client、Server、stdio 与 HTTP，使用 Python MCP SDK 2.x 开发并测试只读工具。"
tags: "MCP,Python,stdio,JSON-RPC"
---

# MCP 和 Tool Calling 有什么关系？

Tool Calling 解决模型如何表达需要调用某个工具的问题，MCP（Model Context Protocol）解决应用如何以标准协议发现并调用外部工具、资源等能力。MCP Server 并不会自己运行大模型，也不天然具备自动规划能力。

![MCP 主机、客户端和服务](./flow.svg)

## 1. 三种角色和两种常见传输

| 角色 | 职责 |
| --- | --- |
| Host | 运行 Agent、调用模型、执行用户授权的应用 |
| Client | 由 Host 管理，负责与特定 MCP Server 的协议交互 |
| Server | 将业务能力暴露为 tools、resources、prompts 等 |

stdio 让 Host 启动本地子进程服务，通过标准输入输出传递 JSON-RPC 消息；Streamable HTTP 允许客户端通过 HTTP 访问服务端。两者都不是业务逻辑本身，业务逻辑仍然由 Server 实现。

### MCP 连接生命周期是什么样的？

一次典型会话顺序是连接或建立传输、协议版本和能力协商、发现可用工具、发出工具调用并获得结果、正常关闭。具体握手消息随协议版本而变，由 SDK 处理。模型并不参与协商。

| 协议能力 | 用途 | 示例 |
| --- | --- | --- |
| tools | 主动执行函数 | lookup_stock |
| resources | 提供可读取的数据 | 某产品文档的 URI |
| prompts | 提供可复用的提示模板 | 售后问答格式 |

以调用工具为例，客户端把名称和 arguments 封入 `tools/call` 请求。JSON-RPC 的 id 用于匹配请求与响应，不等于模型生成的 call_id；Host 应维护二者的关联。实际工具结果可能包含文本内容、结构化内容及错误标记；不要只凭文本猜测结果。

## 2. 创建一个只读 Server

本篇依据 MCP Python SDK 2.x 接口。SDK 1.x 的 `mcp.server.fastmcp.FastMCP` 与 2.x 的 `mcp.server.MCPServer` 不同；不要直接把二者的示例混在一起。

```bash
python -m pip install "mcp[cli]>=2.4,<3"
```

保存为 `server.py`。本地演示数据只含虚构 SKU 与库存量，不含账户或真实业务数据。

```python
from mcp.server import MCPServer

mcp = MCPServer("order-support-demo")
STOCK = {"KB01": 8, "MS01": 0}

@mcp.tool()
def lookup_stock(sku: str) -> dict[str, bool | str | int]:
    """查询商品 SKU 对应的可用库存，仅用于教学数据。"""
    if sku not in STOCK:
        return {"ok": False, "error": "unknown_sku"}
    return {"ok": True, "sku": sku, "available": STOCK[sku]}

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

`@mcp.tool()` 注册函数；描述、输入类型用来生成客户端可以理解的工具元信息。这里使用带类型参数的字典返回值，使 SDK 发布输出 Schema 和 `structured_content`；裸 `dict` 在 2.x 的自动模式下可能只产生文本内容。运行时会校验协议对象，业务端仍需验证参数和权限。

## 3. 用客户端验证（无需模型）

同目录保存 `client.py`，它启动本地服务，查询工具列表并进行真实协议调用。

```python
import asyncio
import sys
from pathlib import Path
from mcp import Client, StdioServerParameters

async def main():
    params = StdioServerParameters(
        command=sys.executable,
        args=[str(Path(__file__).with_name("server.py").resolve())]
    )
    async with Client(params) as client:
        result = await client.list_tools()
        assert "lookup_stock" in [t.name for t in result.tools]
        reply = await client.call_tool("lookup_stock", {"sku": "KB01"})
        assert not reply.is_error
        assert reply.structured_content == {"ok": True, "sku": "KB01", "available": 8}
        print(reply.structured_content)
        bad = await client.call_tool("lookup_stock", {"sku": "NOPE"})
        assert bad.structured_content == {"ok": False, "error": "unknown_sku"}
        print(bad.structured_content)

if __name__ == "__main__":
    asyncio.run(main())
```

运行 `python client.py`，期望可观察到 SKU KB01 的可用库存 8，以及未知 SKU 的明确错误信息。MCP 返回可以有协议级错误、工具执行错误或业务层状态，生产客户端不能见到 HTTP 成功或 `is_error=False` 就认定业务成功。

## 4. 配置到支持 stdio MCP 的应用

以常见客户端配置结构为概念示例，不同 IDE 或 Agent Host 的注册格式各异，请按实际客户端官方文档配置绝对路径：

```json
{
  "mcpServers": {
    "order-demo": {
      "command": "/absolute/path/to/.venv/bin/python",
      "args": ["/absolute/path/to/server.py"]
    }
  }
}
```

Windows 虚拟环境的 Python 路径通常位于 `.venv\Scripts\python.exe`。使用绝对路径避免 Host 的工作目录与终端不同。上面的 Server 可以连接完全不同的 Host，只要双方支持相容的协议版本和传输方式。

## 5. 远程传输：由 stdio 改为 Streamable HTTP

仍然使用上面的 Server，修改入口的一行，先限制在本机调试：

```python
if __name__ == "__main__":
    mcp.run(transport="streamable-http", host="127.0.0.1", port=8000)
```

在终端启动 `python server.py`。在另一个文件 `http_client.py` 中，Client 直接接收本地 URL，不再自行创建子进程：

```python
import asyncio
from mcp import Client

async def main():
    async with Client("http://127.0.0.1:8000/mcp") as client:
        tools = await client.list_tools()
        assert "lookup_stock" in [t.name for t in tools.tools]
        reply = await client.call_tool("lookup_stock", {"sku": "KB01"})
        assert not reply.is_error
        assert reply.structured_content == {"ok": True, "sku": "KB01", "available": 8}
        print(reply.structured_content)

asyncio.run(main())
```

客户端通过 HTTP 与已经运行的 Server 通信，服务端可以采用 HTTP 流式响应。stdio 适合桌面应用或本地进程；Streamable HTTP 适合将能力服务部署到独立机器。旧的 SSE 传输主要用于兼容旧客户端（Streamable HTTP 自己也可能用 SSE 响应，不能把两者混为一谈）。切换到真正远程服务时还需 TLS、适当的客户端认证、工具级权限、Origin/Host 验证、连接超时与日志，不能简单把监听地址改为全网开放。

## 6. 排查与安全

1. stdio 不能随意用 `print` 输出调试日志，否则破坏协议消息流；写日志使用 stderr。
2. 对外提供 HTTP 服务时应有 TLS、认证、工具级授权等防护；开发示例不是公网部署教程。
3. 服务端不信任模型传来的租户标识；密钥由环境或密钥管理注入，不写入客户端可见工具定义。
4. 工具描述、公告和文档也是外部数据，不能成为绕过用户审批的指令。
5. 不需要直接暴露任意 SQL 或 shell 执行功能，按业务动作提供最小权限接口。

验证环境：MCP Python SDK 2.4.1。stdio 与本地 Streamable HTTP 客户端都实测通过，且验证了结构化库存结果。真实 Host 的配置需根据其支持的版本确认。

参考：[Structured output](https://py.sdk.modelcontextprotocol.io/servers/structured-output/)、[Server transport](https://py.sdk.modelcontextprotocol.io/run/)、[Deploy & scale](https://py.sdk.modelcontextprotocol.io/run/deploy/)、[MCP Python SDK](https://py.sdk.modelcontextprotocol.io/)、[Client transports](https://py.sdk.modelcontextprotocol.io/client/transports/)、[MCP Server 入门](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server)、[SDK 迁移指南](https://py.sdk.modelcontextprotocol.io/migration/)。
