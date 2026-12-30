---
title: "Agent 开发实战路线：从一次模型调用到可上线的客服智能体"
date: "2026-12-30"
updatedAt: "2026-12-30T05:19:08Z"
author: "Admin"
summary: "用同一个订单客服场景串起模型、工具、流程编排、知识检索、MCP 与生产评估。"
tags: "Agent,学习路线,大模型应用"
---

# 从一次模型调用到可上线的智能体

做业务开发时，真正的难点不是让大模型输出几句话，而是让程序可靠地判断什么时候调用 API、怎样获得可信结果、什么时候必须停止并等待用户。这套专题用一个虚构的电商客服系统贯穿始终，**所有订单信息均为教学数据**，不涉及真实账户和资金。

![客服 Agent 学习路线](./flow.svg)

## 1. 学习地图

| 顺序 | 文章 | 能完成的任务 |
| --- | --- | --- |
| 01 | [Agent、路由、多 Agent 到底有什么区别](/blog/agent-development/agent-loop) | 看懂模型与业务代码之间的数据流 |
| 02 | [徒手实现 Tool Calling 执行器](/blog/agent-development/tool-calling) | 不依赖模型框架就能测试工具循环 |
| 03 | [使用 LangChain 实现订单客服 Agent](/blog/agent-development/langchain-agent) | 连接真实模型，查询订单和库存 |
| 04 | [LangGraph 工作流与意图路由](/blog/agent-development/langgraph-workflow) | 用状态图实现客服和审核流程 |
| 05 | [RAG、上下文与长短期记忆](/blog/agent-development/rag-memory) | 根据政策文档提供有依据的答复 |
| 06 | [从零编写自己的 MCP 服务](/blog/agent-development/mcp-server) | 让不同客户端接入标准化业务能力 |
| 07 | [Agent 上线检查：权限、评估、重放与幂等](/blog/agent-development/production-agent) | 设计可控的业务执行边界 |

## 2. 一个完整问题，拆成哪些步骤？

客户问：订单 O100 的键盘没收到，如果补发有没有库存？客服系统至少需要处理三个事实：

- 订单是否属于该客户、是否发货；
- 对应 SKU 是什么；
- 该 SKU 当前掌握多少可用库存。

假设查询结果：O100 属于教学账户 C01、已发货、SKU=KB01；可用库存为 8。此时只能答复「库存 8 件，可以提交补发申请」，不能直接承诺已补发。实际提交涉及身份校验、业务条件、授权和服务端事务。

## 3. 开发环境与学习方式

建议创建一个独立 Python 3.11+ 虚拟环境。前两篇的离线基础练习仅需要 Python 标准库；原生模型接口及后续实战会注明依赖。真实模型调用示例使用环境变量配置有工具调用能力的模型及 API Key，模型 ID 应从自己有权限使用的服务商账户中确认，不写死在仓库。调用真实模型可能产生费用。

```bash
mkdir order-agent-demo
cd order-agent-demo
python -m venv .venv
source .venv/bin/activate
# Windows PowerShell:
# .\.venv\Scripts\Activate.ps1
```

## 4. 如何验证学习成果？

不要只凭回答“听起来正确”判断智能体能否上线。每完成一步，应该观察工具选择、输入参数、工具返回值和实际业务状态。至少测试已知订单、未知订单、缺少订单号、权限不足、工具超时、用户取消操作这几种情况。

## 5. 技术选择建议

首先编写可靠的业务函数，再接模型；其次用普通 Agent 验证需求，确定需要状态图才使用 LangGraph；最后再考虑多 Agent、持久化和观测平台。框架不是起点，业务边界才是。

> 本专题的框架示例按 2026-12-30 查阅的官方接口组织；已在隔离环境测试 LangChain 1.7.1、LangGraph 1.3.6、MCP 2.4.1 及 OpenAI SDK 3.76.1。无密钥的模拟测试不代表真实模型效果已经验证。旧版教程中的 API 与本文可能不同，项目应锁定实际测试通过的版本。

参考：[LangChain 官方 Agent 文档](https://docs.langchain.com/oss/python/langchain/agents)、[LangGraph 官方概览](https://docs.langchain.com/oss/python/langgraph/overview)、[MCP 官方文档](https://modelcontextprotocol.io/)。
