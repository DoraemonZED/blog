---
title: "Agent 到底是什么？一次推理、意图路由与多智能体的区别"
date: "2026-12-30"
updatedAt: "2026-12-30T04:32:52Z"
author: "Admin"
summary: "用订单查询和库存依赖场景解释 Agent 的循环、停止条件、路由和多 Agent 协作。"
tags: "Agent,多智能体,架构,工作流"
---

# Agent 不是一个神奇的新模型

大模型本身接收上下文并生成内容。具备工具调用接口的模型也可输出结构化的调用请求，例如查询订单的工具名、订单号和调用 ID。它不会因此自动连上你的 MySQL；真正连接数据库的是你写的工具代码。

![普通路由和 Agent 的关键区别](./flow.svg)

## 1. 意图路由：先做一次分类

假定客服有订单和售后两个模块。最普通的实现就是识别意图，在两个模块间选一条路径。这一步可由规则、机器学习模型或 LLM 完成。

```python
def route(text):
    if "退货" in text or "退款" in text:
        return "after_sales"
    if "订单" in text:
        return "order"
    return "fallback"

assert route("我想退款") == "after_sales"
```

路由只决定下一步。后面的处理可以是普通函数、固定工作流，也可以是一个 Agent。即使用模型做分类，分类本身也不要求 Agent 循环。

## 2. 单 Agent 循环：根据新事实决定下一步

收到问题「订单 O100 对应的商品还有库存吗？」时，程序不能凭空猜出商品编码：

| 步骤 | 参与者 | 数据 |
| --- | --- | --- |
| 1 | 模型 | 请求 `get_order(order_id="O100")` |
| 2 | 运行时 | 执行工具，返回 `sku=KB01, status=shipped` |
| 3 | 模型 | 读取前一步工具结果，再请求 `get_stock(sku="KB01")` |
| 4 | 运行时 | 执行工具，返回 `available=8` |
| 5 | 模型 | 根据结果回答；没有新调用请求时结束 |

这不是 5 次模型调用，而是 3 次模型调用加 2 次工具执行。第 3 步必须等待第 2 步，这两个工具不能简单并行。工具调用请求只是数据，业务函数必须经过程序验证后才执行。

## 3. 最小循环是什么结构？

```python
def run_agent(model, tools, messages, max_rounds=6):
    for _ in range(max_rounds):
        result = model(messages, tools)  # 约定返回 content / calls
        messages.append(result)
        calls = result.get("calls", [])
        if not calls:
            return result["content"]
        for call in calls:
            # dispatch 必须负责鉴权、参数校验和超时
            messages.append(dispatch(call, tools))
    return "任务未能在预算内完成，转人工核查。"
```

以上是与某个特定 SDK 无关的伪实现，不是直接运行脚本。下一篇会实现可运行且不需要 API Key 的模拟执行器。生产中还要限制工具次数、执行时长和可用 token，并将模型输出与工具回执一一对应。

## 4. 多 Agent 是什么？

当某项任务需要多个相对独立的工作角色时，可把它们设计成多个 Agent。例：主客服将订单问题交给订单 Agent，将政策解释交给政策 Agent，二者只访问自己的工具和数据；由主客服综合结果。这些角色可以使用同一个底层模型，不需要训练三个模型。

| 模式 | 适用情况 | 成本与风险 |
| --- | --- | --- |
| 规则/意图路由 | 问题只需选定模块 | 调用少、行为容易预测 |
| 固定流程 | 步骤和分支由业务规则确定 | 可测试，灵活性较低 |
| 单 Agent | 需要根据工具返回继续探索 | 循环可能失控，需要预算 |
| 多 Agent | 独立任务可并行，权限或专业上下文隔离 | 通信、反馈和结果整合更复杂 |

并行多 Agent 的例子：同时调查订单物流与政策文档，两者输入均已知；串行多 Agent 的例子：先由数据 Agent 生成订单摘要，再由政策 Agent 使用明确的摘要评估是否符合规则。多个 agent 是否存在不是判断是否发生路由的依据。

## 5. Harness、框架和模型怎么分层？

模型是生成引擎；Agent Harness 是围绕模型构建的工具注册、消息组织、循环、状态恢复、权限、上下文管理等机制；LangChain 提供构建 Agent 的高阶接口，LangGraph 面向有状态的流程控制。实际产品可能把多种方式混在一起，不应笼统断言所有高级推理模型内部都采用同一种 Agent 架构。

## 6. 自测

尝试画出「查询订单 → 查对应 SKU 库存 → 回答」的数据流，标出哪些是模型生成的数据，哪些是程序从数据库得到的事实。如果订单不存在，第二个工具不应被执行。

参考：[LangChain Agent](https://docs.langchain.com/oss/python/langchain/agents)、[LangGraph 概览](https://docs.langchain.com/oss/python/langgraph/overview)。
