---
title: "LangChain 实战：从两个 Python 函数构建订单客服 Agent"
date: "2026-12-30"
updatedAt: "2026-12-30T05:19:08Z"
author: "Admin"
summary: "使用 create_agent 连接支持工具调用的模型，查看消息轨迹与真实工具回执。"
tags: "LangChain,Python,Agent,工具调用"
---

# LangChain 怎样把工具和模型串起来

前文的手写执行器已将「模型请求 → 工具执行 → 结果回传」拆开。LangChain 的高阶 Agent 接口把这个循环和消息格式封装起来，让我们把注意力放回业务逻辑。

![LangChain 的调用结构](./flow.svg)

## 1. 安装依赖

本示例面向 LangChain 1.x 风格的 `create_agent` 接口，使用 OpenAI 接入作为例子。需要有 API 使用权限、可调用工具的模型和有效 API Key。若使用另一家服务商，安装其 LangChain provider 包并更换模型标识。

```bash
python -m pip install "langchain>=1,<2" langchain-openai
# macOS / Linux 在终端设置自己账户可用的模型 ID
export AGENT_MODEL='openai:替换为实际支持工具调用的模型ID'
# 在本地安全设置 OPENAI_API_KEY；不要把密钥写进代码或提交 Git
```

Python 读环境变量；Windows PowerShell 可使用 `$env:AGENT_MODEL = 'openai:实际模型ID'`。不同服务商的模型 ID、工具支持、权限和费用应以账户实际情况为准。

## 2. 完整程序

保存为 `agent.py`。两个工具均只访问示例数据，不连接真实订单系统。

```python
import os
import re
from langchain.agents import create_agent
from dataclasses import dataclass
from langchain.tools import tool, ToolRuntime

ORDERS = {"O100": {"owner": "C01", "sku": "KB01",
                  "status": "shipped"}}
STOCK = {"KB01": 8}
# 身份从运行时注入，不接受模型生成的 user_id
@dataclass(frozen=True)
class Context:
    user_id: str

def lookup_authorized_order(user_id, order_id):
    if not re.fullmatch(r"O\d{3}", order_id):
        return {"error": "订单号格式不正确"}
    order = ORDERS.get(order_id)
    if not order or order["owner"] != user_id:
        return {"error": "订单不可见"}
    return {"sku": order["sku"], "status": order["status"]}

@tool
def get_order(order_id: str, runtime: ToolRuntime[Context]) -> dict:
    """查询当前登录用户的订单，返回 SKU 和发货状态。"""
    return lookup_authorized_order(runtime.context.user_id, order_id)

@tool
def get_stock(sku: str) -> dict:
    """根据商品 SKU 查询当前可用库存数量。"""
    if sku not in STOCK:
        return {"error": "未知商品"}
    return {"available": STOCK[sku]}

agent = create_agent(
    model=os.environ["AGENT_MODEL"],
    tools=[get_order, get_stock],
    context_schema=Context,
    system_prompt=(
        "你是订单客服。订单及实时库存只能依据工具结果。"
        "查询不到就说明原因；不能执行退款或补发。"
    ),
)

result = agent.invoke({
    "messages": [{
        "role": "user",
        "content": "订单 O100 的商品还有库存吗？"
    }]
}, config={"recursion_limit": 12}, context=Context(user_id="C01"))

for message in result["messages"]:
    print(message.type, message.content)
    if getattr(message, "tool_calls", None):
        print("tool_calls:", message.tool_calls)
    if getattr(message, "tool_call_id", None):
        print("matched_call_id:", message.tool_call_id)
    if getattr(message, "usage_metadata", None):
        print("usage:", message.usage_metadata)
```

运行 `python agent.py`。理想的轨迹是 human → ai 带工具请求 → tool → ai 带另一工具请求 → tool → ai 最终答复。模型生成的具体自然语言、调用组合与顺序并不保证完全一致；但依赖 SKU 的调用必须基于可靠数据。期望答案依据工具中的 `available=8`，而不是编造补发结果。

## 3. 先不调用模型，测试工具

LangChain 装饰器将函数包装为工具对象，生成模型可读的 Schema。建议将鉴权、数据库查询、业务规则拆成独立领域函数，再由工具适配器调用。类比 Spring Boot：Controller 不是鉴权的唯一边界，Service 本身也要校验数据访问权限。这里的 `ToolRuntime` 像框架注入的可信请求上下文，而不是模型输入 DTO。

```python
# 在 agent.py 中构造 agent 之前临时执行；
# 不需要模型或密钥就能运行这四条断言
assert lookup_authorized_order("C01", "O100")["sku"] == "KB01"
assert lookup_authorized_order("C02", "O100") == {"error": "订单不可见"}
assert get_stock.invoke({"sku": "UNKNOWN"}) == {"error": "未知商品"}
assert "runtime" not in get_order.tool_call_schema.model_json_schema()["properties"]
```

## 4. 观察状态和真正的工具调用

此处的 `messages` 是整个运行的图状态，不只是用户和助手的聊天文本。通过 tool_calls 中的 ID 和 ToolMessage 的 tool_call_id 对应每次函数请求及结果。若要在页面中显示「查询订单中」等进度，可将原来的 invoke 替换成流式更新（注意不要同时保留两次调用而重复查询）：

```python
for update in agent.stream(
    {"messages": [{"role": "user", "content": "订单O100有库存吗"}]},
    stream_mode="updates",
    config={"recursion_limit": 12},
    context=Context(user_id="C01"),
):
    print(update)  # 教学数据；实际服务不要直接输出完整状态
```

`updates` 用于观察图节点更新，`messages` 模式用于模型 token 流。不能把正在生成的工具参数片段当作完整 JSON 直接执行。托管框架并未免除开发者的验证、超时和权限责任；需限制实际调用次数及费用。关于跨轮次状态与裁剪方法，参见 [RAG 与记忆](/blog/agent-development/rag-memory)。

若一个新 HTTP 请求没有 checkpointer，也没有显式携带历史，它不会自动看到之前的消息。

## 5. 常见疑问

- 为什么装饰器需要类型和说明？模型要知道参数格式以及何时调用，不良说明容易导致错误选择。
- `invoke` 返回什么？通常是 Agent 完成后整个状态，其中 `messages` 包括人类消息、模型消息、工具消息。
- `recursion_limit` 是否等于最大模型请求次数？不是，它限制图执行步数。线上还须单独限制模型请求与业务工具执行次数。

离线验证使用 LangChain 1.7.1、LangGraph 1.3.6 和确定性的模拟聊天模型，实测两次真实框架工具执行、Runtime Context 黄金路径及越权拒绝、Schema 隔离和流式节点更新。真实模型输出仍需用读者自己的账户验证，不把模拟输出当成真实模型效果。

参考：[Runtime](https://docs.langchain.com/oss/python/langchain/runtime)、[Agents](https://docs.langchain.com/oss/python/langchain/agents)、[Tools](https://docs.langchain.com/oss/python/langchain/tools)、[Messages](https://docs.langchain.com/oss/python/langchain/messages)。
