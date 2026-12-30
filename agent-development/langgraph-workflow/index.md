---
title: "LangGraph：用状态图实现意图路由、订单查询和审核流程"
date: "2026-12-30"
updatedAt: "2026-12-30T05:19:08Z"
author: "Admin"
summary: "从无模型调用的可测试工作流理解 State、Node、Edge、条件边与持久化审核。"
tags: "LangGraph,工作流,状态机,人工审核"
---

# 业务流程为什么要有状态图？

普通 Agent 让模型决定下一步；但是用户是否允许确认退款、订单能否退款等关键规则应由确定性代码决定。LangGraph 可以将固定规则和模型节点组织在同一张有状态的图中。

![受控客服工作流](./flow.svg)

## 1. State、Node 和 Edge

- State：每个节点读取和更新的共享业务状态，例如问题、订单号、意图、查询结果。
- Node：处理一步工作的 Python 函数，也可以是封装好的 Agent。
- Edge：决定节点执行顺序，条件边依据当前状态决定分支。

如果多个节点并行写同一字段，需要定义 reducer 合并策略，否则状态会冲突。本文的节点顺序执行，因此不需要 reducer。

## 2. 完整代码：先用规则路由，不消耗模型额度

```bash
python -m pip install langgraph
```

将下面代码保存为 `workflow.py`。

```python
from typing import Literal, TypedDict
from langgraph.graph import StateGraph, START, END

class State(TypedDict, total=False):
    question: str
    order_id: str
    intent: Literal["query", "refund", "other"]
    order_status: str
    answer: str

def classify(state: State):
    q = state["question"]
    if "退款" in q:
        return {"intent": "refund"}
    if "订单" in q:
        return {"intent": "query"}
    return {"intent": "other"}

def lookup(state: State):
    # 固定教学数据；生产需校验认证用户对应的订单权限
    status = "shipped" if state.get("order_id") == "O100" else "unknown"
    return {"order_status": status}

def query(state: State):
    status = state["order_status"]
    return {"answer": "已发货" if status == "shipped" else "订单不可见"}

def refund_review(state: State):
    return {"answer": "退款需核查，未执行退款"}

def other(state: State):
    return {"answer": "请描述订单或退款问题"}

builder = StateGraph(State)
for name, fn in [("classify", classify), ("lookup", lookup),
                 ("query", query), ("refund_review", refund_review),
                 ("other", other)]:
    builder.add_node(name, fn)
builder.add_edge(START, "classify")
builder.add_conditional_edges(
    "classify", lambda s: s["intent"],
    {"query": "lookup", "refund": "refund_review", "other": "other"}
)
builder.add_edge("lookup", "query")
for name in ("query", "refund_review", "other"):
    builder.add_edge(name, END)
graph = builder.compile()

assert graph.invoke({"question": "订单状态", "order_id": "O100"})["answer"] == "已发货"
assert graph.invoke({"question": "我要退款"})["answer"] == "退款需核查，未执行退款"
print(graph.get_graph().draw_mermaid())
```

本程序只有普通 Python 节点，没有调用 LLM，却已经实现一个有状态的、可以按意图分支的工作流。后续可将 `classify` 替换成经过结构化输出约束的模型分类器，并保留未知意图处理。

## 3. 加入可恢复的人工作业

一个退款审核需要等待人类，而不是在 HTTP 请求中阻塞几小时。下面是单独的演示文件 `approval.py`，它只记录审批决定，不会转账或退款。

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import interrupt, Command

class Review(TypedDict, total=False):
    order_id: str
    decision: str

def approve(state: Review):
    decision = interrupt({
        "order_id": state["order_id"],
        "question": "是否批准创建退款申请？"
    })
    # interrupt 的恢复值仍是外部输入，必须重新校验
    if not isinstance(decision, dict) or type(decision.get("approved")) is not bool:
        return {"decision": "invalid"}
    return {"decision": "approved" if decision["approved"] else "rejected"}

builder = StateGraph(Review)
builder.add_node("approval", approve)
builder.add_edge(START, "approval")
builder.add_edge("approval", END)
app = builder.compile(checkpointer=InMemorySaver())
config = {"configurable": {"thread_id": "review-demo-001"}}
first = app.invoke({"order_id": "O100"}, config)
assert "__interrupt__" in first
result = app.invoke(Command(resume={"approved": True}), config)
assert result["decision"] == "approved"
print(result)
```

`InMemorySaver` 仅用于同进程演示，进程关闭状态即丢失。生产环境使用适合部署的持久化 checkpointer，客户端恢复流程时必须先认证并校验审批者权限。恢复可能从节点的起点重跑，因此不能把非幂等副作用随意放在 interrupt 之前。

## 4. 并行分支与状态合并

前面的 `classify` 只选中一个分支，因此无需并行。若需要对已经授权的同一订单并行读取物流和售后规则，再汇总，两者的输入必须独立。新建 `parallel.py`：

```python
import operator
from typing import Annotated, TypedDict
from langgraph.graph import StateGraph, START, END

class ParallelState(TypedDict, total=False):
    order_id: str
    evidence: Annotated[list[str], operator.add]
    answer: str

def logistics(s: ParallelState):
    return {"evidence": ["物流：延迟"]}  # 教学工具

def policy(s: ParallelState):
    return {"evidence": ["P3：延迟需人工核查"]}

def combine(s: ParallelState):
    return {"answer": "；".join(sorted(s["evidence"]))}

g = StateGraph(ParallelState)
g.add_node("logistics", logistics)
g.add_node("policy", policy)
g.add_node("combine", combine)
g.add_edge(START, "logistics")
g.add_edge(START, "policy")
g.add_edge(["logistics", "policy"], "combine")
g.add_edge("combine", END)
parallel = g.compile()
out = parallel.invoke({"order_id": "O100", "evidence": []})
assert set(out["evidence"]) == {"物流：延迟", "P3：延迟需人工核查"}
print(out["answer"])
```

这里 `evidence` 的 reducer 将并行节点返回的列表合并；若没有合并策略，两个分支同时写同一个普通字段会产生冲突。不要把返还结果的自然执行次序当成业务顺序。如果政策查询必须使用物流结果，就应使用 `logistics → policy` 串行边。动态子任务数量可采用 Send；若节点同时更新状态并决定下个节点，可用 Command。普通固定边与条件边已足以覆盖许多需求。

## 5. 与多 Agent 的关系

可以将订单 Agent 和政策 Agent 分别作为图节点，但节点不一定是 Agent，图也不一定需要模型。需要并行时，先确保输入独立、输出可合并，再做 fan-out/fan-in；有依赖的节点必须顺序执行。详细的角色隔离和 supervisor-worker 例子见 [Agent 架构](/blog/agent-development/agent-loop)。

验证：LangGraph 1.3.6 下三个文件均实际运行，通过意图分支、人工恢复和并行合并断言。这里没有真实订单或退款系统；生产持久化、权限必须另外验证。

参考：[Graph API 构建检查清单](https://docs.langchain.com/oss/python/langgraph/use-graph-api)、[Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)、[Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)。
