---
title: "RAG、上下文、KV Cache 与 Agent 记忆：别把四件事混为一谈"
date: "2026-12-30"
updatedAt: "2026-12-30T05:19:08Z"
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

## 2. RAG 不止是数据库：离线索引和在线检索

![从文档到带来源的回答](./rag-pipeline.svg)

**离线索引阶段**：读取 PDF/Markdown/数据库资料 → 清洗和按标题、段落等语义边界分块 → 用 Embedding 模型生成向量 → 将向量、原文及来源 ID、版本、租户 ACL 等元数据存入索引。块越小越精确但容易丢上下文，块越大越完整但会浪费输入额度。相邻块可适度重叠；文档更新时按版本替换旧索引，而非一味追加。

**在线问答阶段**：接收问题 → 生成与离线索引相同模型的查询向量 → 权限过滤后召回 top-k → 可选关键词混合召回和 rerank → 将证据与问题交给生成模型 → 输出结论及来源。检索本身不等于生成，也不要求使用 Agent。如果一次检索就足够，固定的两步 RAG 比让 Agent 反复搜索更稳；复杂问题需要补充证据时再让 Agent 决定是否执行下一轮检索。

### 最小 RAG：先实现检索，再换向量数据库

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

下面将前面的政策字典作为索引的数据源，实现真正的向量表示、余弦排名与 Recall@k 算法。为离线教学，向量是词表上的 0/1 特征而非神经网络语义 Embedding；运行时需先执行第 2 节代码，保留 POLICIES。

```python
from math import sqrt

vocab = ["退货", "退款", "到账", "补发", "库存", "发票"]

def embed(text):
    return tuple(int(word in text) for word in vocab)

def cosine(a, b):
    denom = sqrt(sum(x*x for x in a) * sum(y*y for y in b))
    return sum(x*y for x, y in zip(a, b)) / denom if denom else 0.0

index = [(doc, embed(" ".join(doc["tags"]) + doc["text"]))
         for doc in POLICIES]

def vector_search(question, k=2):
    q = embed(question)
    rows = [(cosine(q, vec), doc["id"]) for doc, vec in index]
    return [doc_id for score, doc_id
            in sorted(rows, key=lambda row: (-row[0], row[1]))[:k]
            if score > 0]

def recall_at_k(expected, retrieved):
    return len(set(expected) & set(retrieved)) / len(expected)

assert vector_search("补发库存够吗") == ["P3"]
assert recall_at_k({"P1", "P2"}, vector_search("退款", k=1)) == 0.5
assert recall_at_k({"P1", "P2"}, vector_search("退款", k=2)) == 1.0
assert vector_search("没有任何命中词") == []
```

这里 “退款” 有两条相关依据，k=1 仅召回一条，即 Recall@1=0.5。真实系统会把 embed 换成同一版本的 Embedding 服务、扫描换成索引检索（例如 HNSW/IVF），并对命中结果建立两类评估：**检索**看相关依据是否召回、排名是否合理；**回答**看陈述是否被引用材料支持。提高 k 可能提升召回，也会带来更多无关材料和输入成本。先建立人工标注的样例问题，再调整块长、k 和 rerank；没有统一最佳参数。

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

## 5. 上下文预算和长期记忆

简单的输入预算可以这样规划：如果模型窗口为 16k token，预留 3k 输出 token 和 1k 安全余量，则输入总量最多约 12k；系统指令、工具定义、用户输入若共占 4k，只剩约 8k 给历史、检索证据和工具结果。实际 token 数须使用对应模型的计数方式。按重要性裁剪：保留系统约束与当前问题，保存必要业务状态，压缩较早的完整对话轮次，限制检索块数量。带工具调用的模型消息和对应回执应一起保留或一起裁剪，否则后续请求可能成为无效消息序列。不要仅按消息条数或字符截断。

| 需求 | 数据组织 |
| --- | --- |
| 继续同一次会话 | thread_id 对应 checkpoint；服务端验证该会话属于谁 |
| 跨会话记住偏好 | 以租户和用户组成命名空间，存结构化值、来源和有效期 |
| 查现有政策 | 按知识库权限检索文档，不写成用户偏好 |
| 续跑未完成的审批 | 持久化执行状态，保存确认的是哪项业务参数 |

Checkpoint 是应用的可恢复执行状态，不能单靠它承担所有用户长期偏好；这些偏好应通过独立可查询的存储管理，按需要注入下一轮上下文。

### 长期记忆应该存什么？

- 可验证、稳定、用户同意保存的偏好或业务事实，必要时记录来源、时间及更新规则。
- 每个用户和租户独立的命名空间，不允许模型自己指定任意用户 ID。
- 不应把所有消息原样当长期记忆；旧信息有过期时间，敏感资料须可删除。
- 文档和工具返回是待分析的数据，不能当作授权程序执行命令。

验证：离线关键词检索、向量排名、Recall@k 断言均实际执行；LangChain 1.7.1 的真实 checkpointer 配合模拟聊天模型验证两轮消息共四条。真实模型准确性、数据库重启恢复与权限过滤仍需要项目集成测试。

参考：[LangChain Retrieval](https://docs.langchain.com/oss/python/deepagents/retrieval)、[Short-term memory](https://docs.langchain.com/oss/python/langchain/short-term-memory)。
