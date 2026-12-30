---
title: "不用框架，从零实现 Tool Calling 执行器"
date: "2026-12-30"
updatedAt: "2026-12-30T04:32:52Z"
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
    name, args = call["name"], call["args"]
    result = {"error": "工具或参数不合法"}
    if name in TOOLS and isinstance(args, dict):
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

def run(question):
    history = [{"role": "user", "content": question}]
    for _ in range(4):
        msg = mock_model(history)
        history.append(msg)
        if "call" not in msg:
            return msg["content"]
        history.append(execute(msg["call"]))
    return "达到调用预算"

assert run("订单 O100 对应商品还有库存吗") == "可用库存 8 件"
assert run("订单 O200 对应商品还有库存吗") == "订单不可见"
assert run("还有库存吗") == "请提供订单号。"
print(run("订单 O100 对应商品还有库存吗"))
```

预期输出：

```text
可用库存 8 件
```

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

## 5. 下一步实验

把 `get_order` 的数据改为不存在的 SKU，再观察库存 0 的结果；将模拟模型指定的工具名改为不存在的函数，观察白名单拒绝。然后用真实 SDK 替换 `mock_model`，仍然保留执行边界和单元测试。

参考：[LangChain Tools](https://docs.langchain.com/oss/python/langchain/tools)、[LangChain Messages](https://docs.langchain.com/oss/python/langchain/messages)。
