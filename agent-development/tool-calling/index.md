---
title: "不用框架，从零实现 Tool Calling 执行器"
date: "2026-12-30"
updatedAt: "2026-12-30T05:19:08Z"
author: "Admin"
summary: "通过可运行的模拟模型、白名单工具、调用 ID 与循环预算掌握工具调用协议。"
tags: "Agent,Tool Calling,Python,函数调用"
---

# Tool Calling 实际运行在哪？

先把模型接口想象成一位只会发出 JSON 请求的调度员。真正发 SQL、调用 HTTP、读取日志的都是业务程序。为了看清数据流，先用一个固定行为的模拟模型取代真实模型，完全离线完成练习。

![模型与工具的交互](./flow.svg)

## 1. 工具契约

假设模型能够看到函数名、描述、参数约束和返回用途。JSON Schema 的一个概念示意：

```json
{
  "name": "get_order",
  "description": "查询当前用户可见的订单及SKU",
  "parameters": {
    "type": "object",
    "properties": {"order_id": {"type": "string"}},
    "required": ["order_id"],
    "additionalProperties": false
  }
}
```

注意：这只是概念结构，各服务商真实 tool schema 外层字段会不同，不能直接当成任何接口请求体发送。

### 从概念 Schema 到真实模型 API

例如 OpenAI Responses API 把本地函数写成 `{"type":"function","name":...,"parameters":...,"strict":true}`；它通常返回 `type=function_call` 的输出项，里面的 arguments 是 JSON 编码的字符串。Chat Completions 接口则将函数描述放在 `function` 子对象里，用 `assistant.tool_calls` 与 `tool` 角色的消息关联结果。二者不能直接混用。

```json
{
  "type": "function_call",
  "call_id": "call_1",
  "name": "get_order",
  "arguments": "{\"order_id\":\"O100\"}"
}
```

业务服务解析 arguments、校验后执行。Responses API 下一轮输入回传：

```json
{
  "type": "function_call_output",
  "call_id": "call_1",
  "output": "{\"sku\":\"KB01\"}"
}
```

这是工具调用通信契约，而 [MCP](/blog/agent-development/mcp-server) 是 Host 如何发现、连接和实际调用外部工具的协议。两层可配合，也可以各自独立使用。JSON Schema 的 strict 约束不代表用户授权，业务仍需鉴权。

## 2. 编写可运行的模拟执行器

保存为 `demo.py`，用 Python 3.11+ 直接运行。这里用户身份固定为教学账户 C01；线上系统必须从服务端认证结果获得真实账户，不允许由模型填写任意用户 ID。

```python
import re

ORDERS = {"O100": {"owner": "C01", "sku": "KB01"},
          "O200": {"owner": "C02", "sku": "MS01"}}
STOCK = {"KB01": 8, "MS01": 0}

def get_order(order_id):
    order = ORDERS.get(order_id)
    if not order or order["owner"] != "C01":
        return {"error": "订单不可见"}
    return {"sku": order["sku"]}

def get_stock(sku):
    return {"available": STOCK.get(sku, 0)}

TOOLS = {
    "get_order": (get_order, "order_id", r"O\d{3}"),
    "get_stock": (get_stock, "sku", r"[A-Z]{2}\d{2}"),
}

def execute(call):
    # 调用 ID 必须存在，防止错误关联到其他请求
    if not isinstance(call, dict) or not isinstance(call.get("id"), str):
        raise ValueError("missing call id")
    if not call["id"]:
        raise ValueError("empty call id")
    name, args = call.get("name"), call.get("args")
    result = {"error": "工具或参数不合法"}
    if isinstance(name, str) and name in TOOLS and isinstance(args, dict):
        fn, key, pattern = TOOLS[name]
        if set(args) == {key} and isinstance(args[key], str):
            if re.fullmatch(pattern, args[key]):
                result = fn(**args)
    return {"role": "tool", "call_id": call["id"], "result": result}

def mock_model(history):
    # 固定逻辑仅为教学演示：真实模型不需要写这种规则
    results = [m["result"] for m in history if m["role"] == "tool"]
    if not results:
        order_id = re.search(r"O\d{3}", history[0]["content"])
        if not order_id:
            return {"role": "assistant", "content": "请提供订单号。"}
        return {"role": "assistant", "call": {
            "id": "call-1", "name": "get_order",
            "args": {"order_id": order_id.group()}}}
    if "error" in results[-1]:
        return {"role": "assistant", "content": results[-1]["error"]}
    if len(results) == 1:
        return {"role": "assistant", "call": {
            "id": "call-2", "name": "get_stock",
            "args": {"sku": results[0]["sku"]}}}
    return {"role": "assistant",
            "content": f"可用库存 {results[-1]['available']} 件"}

def run(question, trace=False):
    history = [{"role": "user", "content": question}]
    for _ in range(4):
        msg = mock_model(history)
        history.append(msg)
        if trace:
            print("MODEL", msg)
        if "call" not in msg:
            return msg["content"]
        receipt = execute(msg["call"])
        history.append(receipt)
        if trace:
            print("TOOL", receipt)
    return "达到调用预算"

if __name__ == "__main__":
    assert run("订单 O100 对应商品还有库存吗") == "可用库存 8 件"
    assert run("订单 O200 对应商品还有库存吗") == "订单不可见"
    assert run("还有库存吗") == "请提供订单号。"
    assert execute({"id": "t", "name": "delete_order", "args": {}})["result"]["error"]
    assert execute({"id": "t", "name": "get_order", "args": {"order_id": 1}})["result"]["error"]
    print(run("订单 O100 对应商品还有库存吗", trace=True))
```

预期轨迹中 MODEL/TOOL 交替出现五次，最后是文本输出：

```text
MODEL … get_order(order_id="O100") …
TOOL … call-1 … {"sku": "KB01"}
MODEL … get_stock(sku="KB01") …
TOOL … call-2 … {"available": 8}
MODEL … "可用库存 8 件"
可用库存 8 件
```

生产日志不要直接打印全部参数和完整回执，这里只使用虚构数据。

## 3. 为什么要保留 call_id？

真实模型可能在一次响应中提出多个调用。若查询了两个订单，返回两个结果时就不能只用函数名标识，因为两个函数名可能一样。调用 ID 用来将每个回执绑定到具体请求。

## 4. 未知工具、非法参数与失败结果怎么处理？

| 失败 | 处理方式 |
| --- | --- |
| 模型编造了工具名 | 白名单拒绝执行 |
| 参数不是规定类型 | 参数校验失败，返回结构化错误 |
| 缺少订单号 | 询问用户，不猜测 |
| 超时 | 查询工具允许有限重试；副作用工具不能盲目重试 |
| 工具超过预算 | 停止，报告实际完成程度 |

实际服务可将工具返回统一为 `{ok,data,error_code,retryable}` 等结构，避免把大段异常栈、数据库字段或内部凭据交给模型。生产代码应验证整个调用对象（包括 ID）、重复请求、身份权限与速率，不仅仅是示例中的参数。

## 5. 接到真实 Responses API

下面保留 `demo.py` 的业务执行器，只替换模型适配层。保存为 `native.py`；先安装 `python -m pip install openai`，确认自己有支持函数调用的模型 ID，安全设置 `OPENAI_API_KEY`，再设置 `NATIVE_MODEL`（原始模型 ID，不加 `openai:` 前缀）。该示例用响应 ID 续接上下文，在服务商保存响应的模式下实现调用关联，不混入真实敏感业务数据。

```python
import json
import os
from openai import OpenAI
from demo import TOOLS, execute

def definitions():
    desc = {"get_order": "读取当前用户订单和SKU",
            "get_stock": "按SKU读取实时库存"}
    return [
        {"type": "function", "name": name, "description": desc[name],
         "parameters": {"type": "object",
                        "properties": {key: {"type": "string"}},
                        "required": [key], "additionalProperties": False},
         "strict": True}
        for name, (_, key, _) in TOOLS.items()
    ]

def native_run(client, model, question):
    request_input = [{"role": "user", "content": question}]
    previous_id = None
    used_ids = set()
    for _ in range(5):
        request = {"model": model, "tools": definitions(),
                   "input": request_input, "store": True,
                   "instructions": "只依据工具事实回答；未知则说明原因。"}
        if previous_id:
            request["previous_response_id"] = previous_id
        response = client.responses.create(**request)
        if response.status != "completed":
            return "模型未完整处理请求"
        calls = [x for x in response.output if x.type == "function_call"]
        if not calls:
            return response.output_text or "没有可用回答"
        ids = [c.call_id for c in calls]
        if (len(ids) != len(set(ids)) or used_ids.intersection(ids)
                or len(used_ids) + len(ids) > 8):
            return "调用重复或超过预算"
        used_ids.update(ids)
        receipts = []
        for call in calls:
            try:
                args = json.loads(call.arguments)
                result = execute({"id": call.call_id, "name": call.name,
                                  "args": args})["result"]
            except (ValueError, TypeError):
                result = {"error": "invalid_arguments"}
            receipts.append({"type": "function_call_output",
                             "call_id": call.call_id,
                             "output": json.dumps(result, ensure_ascii=False)})
        request_input, previous_id = receipts, response.id
    return "达到模型调用预算"

if __name__ == "__main__":
    print(native_run(OpenAI(timeout=15, max_retries=1),
                     os.environ["NATIVE_MODEL"], "订单 O100 的商品有库存吗"))
```

同一次响应可能出现零个、一个或多个函数调用，因此要遍历所有 output 项并为每个调用返回独立回执。这里选择 `previous_response_id` 方式；若按单位政策不能保留服务商响应，应使用符合自身保留政策的无状态模式，按服务商接口规则保存并续接完整必要输出。生产还需按请求控制累计时延、模型费用和取消行为。

## 6. 下一步实验

把 `get_order` 的数据改为不存在的 SKU，再观察库存 0 的结果；将模拟模型指定的工具名改为不存在的函数，观察白名单拒绝。然后用真实 SDK 替换 `mock_model`，仍然保留执行边界和单元测试。

验证：无网络的模拟循环已实际运行，真实 SDK 适配层使用 OpenAI SDK 3.76.1 导入，并用模拟 Responses 对象验证了三个模型响应的 ID、回执和最终答案。未请求真实模型，也不代表真实模型一定按预期计划。

参考：[OpenAI Function Calling](https://developers.openai.com/api/docs/guides/function-calling)、[Conversation State](https://developers.openai.com/api/docs/guides/conversation-state)、[LangChain Tools](https://docs.langchain.com/oss/python/langchain/tools)、[LangChain Messages](https://docs.langchain.com/oss/python/langchain/messages)。
