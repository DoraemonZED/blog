---
title: "RAG、上下文、KV Cache 与 Agent 记忆：别把四件事混为一谈"
date: "2026-12-30"
updatedAt: "2026-12-30T04:32:52Z"
author: "Admin"
summary: "理解会话上下文、持久化记忆、检索增强和推理缓存；搭建离线政策检索练习。"
tags: "RAG,Memory,Embedding,Agent"
---

# 为什么模型过了一天还能记得之前的事？

一般模型参数不会因为用户发出一条消息就更新。在应用层保存消息、摘要或业务偏好，下次重新检索并放入模型输入，才形成可持续的记忆。模型输入中的材料和模型权重是不同的东西。

![检索与会话状态的关系](./flow.svg)

## 1. 四个容易混淆的概念

| 概念 | 存储位置 | 作用 |
| --- | --- | --- |
| 上下文窗口 | 一次推理输入 | 让模型看到当前问题、历史和工具结果 |
| Checkpointer | 应用内存或数据库 | 保存某条会话的图执行状态 |
| RAG | 外部文档或知识库 | 搜索相关事实，再供模型回答 |
| KV Cache | 推理运行时内存 | 避免重复计算历史 Token 的 Key、Value |

KV Cache 属于模型推理优化，不是业务记忆数据库。前几个 token 对应的 KV 可以被复用，不能保证产品重启后还保留用户偏好。会话变长时即便有缓存，也有上下文长度限制与新增 token 成本；服务商计费取决于其缓存和计价策略。

## 2. 最小 RAG：先实现检索，再换向量数据库

本例用教学政策库模拟 RAG 的检索阶段。四份政策用标签匹配代替真实语义 Embedding，便于观察检索效果，不需要 API Key。

```python
POLICIES = [
    {"id": "P1", "tags": {"退货", "退款"},
     "text": "普通商品收货后七天内可提交退货申请。"},
    {"id": "P2", "tags": {"退款", "到账"},
     "text": "退款审核通过后按原支付渠道处理。"},
    {"id": "P3", "tags": {"补发", "库存"},
     "text": "补发前须核对订单及库存，并由客服确认。"},
    {"id": "P4", "tags": {"发票"},
     "text": "电子发票可在订单详情页申请。"},
]

def retrieve(question, top_k=2):
    ranked = []
    for doc in POLICIES:
        score = sum(tag in question for tag in doc["tags"])
        if score > 0:
            ranked.append((score, doc))
    ranked.sort(key=lambda row: (-row[0], row[1]["id"]))
    return [doc for _, doc in ranked[:top_k]]

def make_context(question):
    docs = retrieve(question)
    return "\n".join(f"[{d['id']}] {d['text']}" for d in docs)

assert [d["id"] for d in retrieve("补发库存够吗")] == ["P3"]
assert retrieve("天气怎么样") == []
print(make_context("补发库存够吗"))
```

预期输出：`[P3] 补发前须核对订单及库存，并由客服确认。`。这是检索结果，不是模型生成答案。把带有来源的上下文传递给模型，并要求仅基于这些依据回答；当无命中或文档冲突时，应明确告知无法确定。示例政策是虚构内容，不代表任何实际商户政策。

## 3. 使用向量检索时，余弦相似度如何工作？

将文档和查询映射到同一个 Embedding 空间，再按照相似度排序。余弦相似度为：

$$
\operatorname{sim}(a,b)=\frac{a\cdot b}{\|a\|\|b\|}
$$

假设查询向量是 `[1,0]`，候选 A 为 `[2,1]`，B 为 `[0,1]`。前者相似度约 0.894，后者为 0，因此 A 排名前面。真实 Embedding 维数远高于 2；排序靠前只是语义相关性信号，不等于事实准确。

生产 RAG 还需要文档分块、文档版本、来源、访问控制过滤、召回评估，必要时再混合关键词和向量检索并使用 reranker。

## 4. LangChain 中的短期记忆

先前设置模型环境变量并安装 LangChain 与对应 provider 后，可利用 checkpointer 续上同一个线程：

```python
import os
from langchain.agents import create_agent
from langgraph.checkpoint.memory import InMemorySaver

agent = create_agent(
    model=os.environ["AGENT_MODEL"], tools=[],
    checkpointer=InMemorySaver()
)
config = {"configurable": {"thread_id": "demo-thread-c01"}}
agent.invoke({"messages": [{"role": "user", "content": "我的教学订单号O100"}]}, config)
result = agent.invoke(
    {"messages": [{"role": "user", "content": "我的订单号是什么？"}]},
    config
)
print(result["messages"][-1].content)
```

期待模型根据前一轮回答 O100，但不保证每种模型都准确。此示例需要真实有权限的模型；内存 checkpointer 不会在重启后保留信息。

## 5. 长期记忆应该存什么？

- 可验证、稳定、用户同意保存的偏好或业务事实，必要时记录来源、时间及更新规则。
- 每个用户和租户独立的命名空间，不允许模型自己指定任意用户 ID。
- 不应把所有消息原样当长期记忆；旧信息有过期时间，敏感资料须可删除。
- 文档和工具返回是待分析的数据，不能当作授权程序执行命令。

验证方式：单独运行检索示例，再使用有权限的模型演练短期记忆；生产中额外验证权限过滤和重启恢复。

参考：[LangChain Retrieval](https://docs.langchain.com/oss/python/deepagents/retrieval)、[Short-term memory](https://docs.langchain.com/oss/python/langchain/short-term-memory)。
