---
title: "Agent 到底是什么？一次推理、意图路由与多智能体的区别"
date: "2026-12-30"
updatedAt: "2026-12-30T05:19:08Z"
author: "Admin"
summary: "用订单查询和库存依赖场景解释 Agent 的循环、停止条件、路由和多 Agent 协作。"
tags: "Agent,多智能体,架构,工作流"
---

# Agent 不是一个神奇的新模型

大模型本身接收上下文并生成内容。具备工具调用接口的模型也可输出结构化的调用请求，例如查询订单的工具名、订单号和调用 ID。它不会因此自动连上你的 MySQL；真正连接数据库的是你写的工具代码。

![普通路由和 Agent 的关键区别](./flow-comparison.svg)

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

开发者能观察到的是每次模型请求、结构化工具调用、外部工具回执和最终回答，不需要窥探模型的内部推理过程。整个应用的循环可以用这个判断来概括：

- 没有工具调用且收到完整回答：返回给用户。
- 有工具调用：先校验权限和参数，再执行；每个调用都必须有匹配的回执。
- 调用超时或预算不足：停止或进入业务定义的降级路径。

如果两个工具都只依赖初始输入，可以并行；如果后者参数来自前者，就必须等待。下一篇 [Tool Calling 执行器](/blog/agent-development/tool-calling) 会记录并验证这条循环的完整轨迹。

### 为什么说模型的一次调用不等于 Agent 的一次任务？

假设三次推理分别用时 1.1、0.8、0.6 秒，两个查询分别用时 0.2、0.1 秒，则串行总耗时约 2.8 秒（不计网络和编排开销）。工具调用的输入与输出也会进入后续模型上下文。应用的模型请求次数、token 成本和延迟都与单次推理不同，不能把每次 Agent 请求按一次 LLM 请求估算。模型生成一个答案时本身还会逐 token 预测，这个生成过程也不同于 Agent 应用层的循环。

## 4. 多 Agent 是什么？

当某项任务需要多个相对独立的工作角色时，可把它们设计成多个 Agent。例：主客服将订单问题交给订单 Agent，将政策解释交给政策 Agent，二者只访问自己的工具和数据；由主客服综合结果。这些角色可以使用同一个底层模型，不需要训练三个模型。

| 模式 | 适用情况 | 成本与风险 |
| --- | --- | --- |
| 规则/意图路由 | 问题只需选定模块 | 调用少、行为容易预测 |
| 固定流程 | 步骤和分支由业务规则确定 | 可测试，灵活性较低 |
| 单 Agent | 需要根据工具返回继续探索 | 循环可能失控，需要预算 |
| 多 Agent | 独立任务可并行，权限或专业上下文隔离 | 通信、反馈和结果整合更复杂 |

并行多 Agent 的例子：同时调查订单物流与政策文档，两者输入均已知；串行多 Agent 的例子：先由数据 Agent 生成订单摘要，再由政策 Agent 使用明确的摘要评估是否符合规则。多个 agent 是否存在不是判断是否发生路由的依据。

### 多 Agent 的最小协作代码

下面模拟两个各自拥有「计划器、工具白名单、独立观察记录」的 Agent。计划器替代真正的 LLM，便于重复测试。订单 Agent 必须先查订单，才知道要查哪个配送单；政策 Agent 只接收已脱敏状态，不访问订单库。主控汇总两个结果，只生成申请建议。

```python
def run_worker(plan, tools, task):
    observations = []
    for _ in range(4):
        step = plan(task, observations)
        if "answer" in step:
            return step["answer"]
        name, arg = step["tool"], step["arg"]
        if name not in tools:
            raise PermissionError(name)
        observations.append(tools[name](arg))
    raise TimeoutError("worker budget exhausted")

def logistics_plan(order_id, observations):
    if not observations:
        return {"tool": "order", "arg": order_id}
    if observations[-1] is None:
        return {"answer": {"status": "unknown"}}
    if len(observations) == 1:
        return {"tool": "shipment", "arg": observations[0]["tracking"]}
    return {"answer": observations[-1]}

def policy_plan(status, observations):
    if not observations:
        return {"tool": "policy", "arg": status}
    return {"answer": observations[-1]}

orders = {"O100": {"tracking": "S1"}}  # 已按教学身份过滤
shipments = {"S1": {"status": "delayed"}}
policies = {"delayed": {"rule": "P3", "action": "提交人工核查"}}

def supervise(order_id):
    order = run_worker(logistics_plan,
        {"order": orders.get, "shipment": shipments.get}, order_id)
    if order["status"] == "unknown":
        return {"action": "补充有效订单信息"}
    policy = run_worker(policy_plan,
        {"policy": lambda status: policies.get(status, {"action": "人工核查"})},
        order["status"])
    return {"status": order["status"], **policy, "executed": False}

assert supervise("O100") == {
    "status": "delayed", "rule": "P3",
    "action": "提交人工核查", "executed": False
}
assert supervise("O404")["action"] == "补充有效订单信息"
print(supervise("O100"))
```

这个例子模拟的是主控调用子 Agent（supervisor-worker）；替换两个 plan 为能调用工具的模型即可看到真实的 Agent 循环，但不是简单把普通函数取名为 Agent。另一种选择是交接（handoff）：订单 Agent 将当前会话的处理责任交给售后 Agent。后者应明确接收哪些状态及权限，不能自动继承所有工具。无论哪种架构，都要限制委派深度、各 worker 的预算，约定证据来源与失败结果；独立工作才适合并行，汇总前必须验证结果是否齐全。

## 5. Harness、框架和模型怎么分层？

模型是生成引擎；Agent Harness 是围绕模型构建的工具注册、消息组织、循环、状态恢复、权限、上下文管理等机制；LangChain 提供构建 Agent 的高阶接口，LangGraph 面向有状态的流程控制。实际产品可能把多种方式混在一起，不应笼统断言所有高级推理模型内部都采用同一种 Agent 架构。

## 6. 自测

尝试画出「查询订单 → 查对应 SKU 库存 → 回答」的数据流，标出哪些是模型生成的数据，哪些是程序从数据库得到的事实。如果订单不存在，第二个工具不应被执行。

验证：标准库路由与双 Worker 示例均实际运行，包含正常订单和未知订单分支；计划器为模拟模型。

参考：[LangChain Agent](https://docs.langchain.com/oss/python/langchain/agents)、[LangGraph 概览](https://docs.langchain.com/oss/python/langgraph/overview)。
