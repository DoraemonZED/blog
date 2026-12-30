---
title: "LangChain 实战：从两个 Python 函数构建订单客服 Agent"
date: "2026-12-30"
updatedAt: "2026-12-30T04:32:52Z"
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
from langchain.tools import tool

ORDERS = {"O100": {"owner": "C01", "sku": "KB01",
                  "status": "shipped"}}
STOCK = {"KB01": 8}
# 仅此离线教学场景固定身份，真实服务从认证上下文获得
AUTHENTICATED_USER = "C01"

@tool
def get_order(order_id: str) -> dict:
    """查询当前登录用户的订单，返回 SKU 和发货状态。"""
    if not re.fullmatch(r"O\d{3}", order_id):
        return {"error": "订单号格式不正确"}
    order = ORDERS.get(order_id)
    if not order or order["owner"] != AUTHENTICATED_USER:
        return {"error": "订单不可见"}
    return {"sku": order["sku"], "status": order["status"]}

@tool
def get_stock(sku: str) -> dict:
    """根据商品 SKU 查询当前可用库存数量。"""
    if sku not in STOCK:
        return {"error": "未知商品"}
    return {"available": STOCK[sku]}

agent = create_agent(
    model=os.environ["AGENT_MODEL"],
    tools=[get_order, get_stock],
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
}, config={"recursion_limit": 12})

for message in result["messages"]:
    print(message.type, message.content)
    if getattr(message, "tool_calls", None):
        print("tool_calls:", message.tool_calls)
```

运行 `python agent.py`。理想的轨迹是 human → ai 带工具请求 → tool → ai 带另一工具请求 → tool → ai 最终答复。模型生成的具体自然语言、调用组合与顺序并不保证完全一致；但依赖 SKU 的调用必须基于可靠数据。期望答案依据工具中的 `available=8`，而不是编造补发结果。

## 3. 先不调用模型，测试工具

LangChain 装饰器将 Python 函数包装为工具对象，可以单独测试其输入输出。不需要每次为一个函数单元测试而付模型推理费用。

```python
# 在 agent.py 中构造 agent 之前临时执行；
# 不需要模型就能运行这两条断言
assert get_order.invoke({"order_id": "O100"})["sku"] == "KB01"
assert get_stock.invoke({"sku": "UNKNOWN"}) == {"error": "未知商品"}
```

## 4. 为什么不把所有历史数据都给模型？

每次模型调用都需要上下文窗口，保留工具回执与关键状态有助于下一步决策，但无限追加消息会增加成本、延迟和干扰。保留业务所需字段，裁剪无关信息，并在后文引入短期 checkpoint 和长时存储。

## 5. 常见疑问

- 为什么装饰器需要类型和说明？模型要知道参数格式以及何时调用，不良说明容易导致错误选择。
- `invoke` 返回什么？通常是 Agent 完成后整个状态，其中 `messages` 包括人类消息、模型消息、工具消息。
- `recursion_limit` 是否等于最大模型请求次数？不是，它限制图执行步数。线上还须单独限制模型请求与业务工具执行次数。

该示例根据官方接口编写，外部模型必须由读者用自己的账户验证。真实项目要记录经集成测试通过的依赖版本并使用锁文件。

参考：[Agents](https://docs.langchain.com/oss/python/langchain/agents)、[Tools](https://docs.langchain.com/oss/python/langchain/tools)、[Messages](https://docs.langchain.com/oss/python/langchain/messages)。
