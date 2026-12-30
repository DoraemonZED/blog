---
title: "00｜MiniMind 大模型训练课程总览"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "完整的63课学习路线，包含7个阶段、公式推导、代码实践与源码解读。"
tags: "MiniMind,大模型训练,课程目录,Transformer"
---

# MiniMind 大模型训练完整课程

从神经网络基础到 Transformer、MiniMind 源码、预训练、SFT、进阶训练技术和推理部署。课程共63课，配合公式推导、原创示意图、代码练习及知识检查。建议按编号顺序阅读；源码版本以对应课文参考提交为准，示例不代表实际完成大规模训练。

## 第 1 阶段：神经网络基础

- [第 01 课：神经元、权重与偏置](/blog/minimind/lesson-one)
- [第 02 课：激活函数](/blog/minimind/lesson-two)
- [第 03 课：损失函数：MSE 与交叉熵](/blog/minimind/lesson-three)
- [第 04 课：导数、偏导数与梯度](/blog/minimind/lesson-four)
- [第 05 课：反向传播（Backpropagation）](/blog/minimind/lesson-five)
- [第 06 课：梯度下降与优化器（Gradient Descent & Optimizers）](/blog/minimind/lesson-six)
- [第 07 课：多层神经网络（MLP）](/blog/minimind/lesson-seven)
- [第 08 课：MNIST 手写数字识别实战](/blog/minimind/lesson-eight)

## 第 2 阶段：Transformer 原理

- [第 09 课：Tokenizer：文字如何转换成 Token](/blog/minimind/lesson-nine)
- [第 10 课：Embedding：Token ID 如何变成向量](/blog/minimind/lesson-ten)
- [第 11 课：位置编码与 RoPE](/blog/minimind/lesson-eleven)
- [第 12 课：Self-Attention：注意力机制](/blog/minimind/lesson-twelve)
- [第 13 课：Q、K、V 的由来和计算](/blog/minimind/lesson-thirteen)
- [第 14 课：Multi-Head Attention 多头注意力](/blog/minimind/lesson-fourteen)
- [第 15 课：FFN——前馈网络、升维与降维、SwiGLU](/blog/minimind/lesson-fifteen)
- [第 16 课：残差连接与 LayerNorm _ RMSNorm](/blog/minimind/lesson-sixteen)
- [第 17 课：Transformer Block 完整结构](/blog/minimind/lesson-seventeen)
- [第 18 课：GPT 类 Decoder-only Transformer 完整架构](/blog/minimind/lesson-eighteen)

## 第 3 阶段：MiniMind 源码阅读

- [第 19 课：MiniMind 项目结构与配置参数](/blog/minimind/lesson-nineteen)
- [第 20 课：MiniMind Tokenizer 与数据编码源码](/blog/minimind/lesson-twenty)
- [第 21 课：Embedding 与 LM Head 权重共享](/blog/minimind/lesson-twenty-one)
- [第 22 课：RMSNorm 源码与 Pre-Norm 数据流](/blog/minimind/lesson-twenty-two)
- [第 23 课：RoPE 源码：频率、旋转与相对位置](/blog/minimind/lesson-twenty-three)
- [第 24 课：Attention 源码：GQA、Mask 与注意力计算](/blog/minimind/lesson-twenty-four)
- [第 25 课：KV Cache 源码：从 Prefill 到 Decode](/blog/minimind/lesson-twenty-five)
- [第 26 课：FFN 源码：SwiGLU 与门控升降维](/blog/minimind/lesson-twenty-six)
- [第 27 课：Transformer Block 源码分析](/blog/minimind/lesson-twenty-seven)
- [第 28 课：模型完整前向传播：Forward](/blog/minimind/lesson-twenty-eight)
- [第 29 课：Logits 与下一个 Token 预测](/blog/minimind/lesson-twenty-nine)

## 第 4 阶段：从零预训练

- [第 30 课：预训练数据集：来源、清洗与准备](/blog/minimind/lesson-thirty)
- [第 31 课：文本 Token 化与训练数据构造](/blog/minimind/lesson-thirty-one)
- [第 32 课：Dataset、DataLoader 与 Batch](/blog/minimind/lesson-thirty-two)
- [第 33 课：Epoch、Step、微批与训练循环](/blog/minimind/lesson-thirty-three)
- [第 34 课：Next Token Prediction 与 Cross Entropy](/blog/minimind/lesson-thirty-four)
- [第 35 课：反向传播与优化器实战](/blog/minimind/lesson-thirty-five)
- [第 36 课：学习率调度、Checkpoint 与断点续训](/blog/minimind/lesson-thirty-six)
- [第 37 课：混合精度、梯度累积与显存预算](/blog/minimind/lesson-thirty-seven)
- [第 38 课：验证集、Perplexity 与训练曲线](/blog/minimind/lesson-thirty-eight)
- [第 39 课：实战：从零训练 MiniMind 小模型](/blog/minimind/lesson-thirty-nine)
- [第 40 课：训练故障定位：Loss、NaN、OOM 与性能](/blog/minimind/lesson-forty)

## 第 5 阶段：SFT 监督微调

- [第 41 课：为什么预训练模型不一定会聊天](/blog/minimind/lesson-forty-one)
- [第 42 课：指令数据集：Instruction、Input、Output](/blog/minimind/lesson-forty-two)
- [第 43 课：Chat Template 与对话格式源码](/blog/minimind/lesson-forty-three)
- [第 44 课：Padding、Attention Mask 与 Loss Mask](/blog/minimind/lesson-forty-four)
- [第 45 课：SFT 监督微调原理与训练](/blog/minimind/lesson-forty-five)
- [第 46 课：实战：完成一个能对话的小模型](/blog/minimind/lesson-forty-six)
- [第 47 课：SFT 效果评估、灾难性遗忘与数据混合](/blog/minimind/lesson-forty-seven)

## 第 6 阶段：进阶训练技术

- [第 48 课：LoRA：低秩适配与少量参数训练](/blog/minimind/lesson-forty-eight)
- [第 49 课：QLoRA：量化与低成本微调](/blog/minimind/lesson-forty-nine)
- [第 50 课：LoRA 权重保存、合并和多适配器实验](/blog/minimind/lesson-fifty)
- [第 51 课：MoE：混合专家模型与 Router 源码](/blog/minimind/lesson-fifty-one)
- [第 52 课：DPO：直接偏好优化](/blog/minimind/lesson-fifty-two)
- [第 53 课：PPO：策略、价值网络与优势估计](/blog/minimind/lesson-fifty-three)
- [第 54 课：GRPO：组内奖励、策略更新与验证](/blog/minimind/lesson-fifty-four)
- [第 55 课：Knowledge Distillation：知识蒸馏](/blog/minimind/lesson-fifty-five)
- [第 56 课：分布式训练：DDP、ZeRO 与数据并行](/blog/minimind/lesson-fifty-six)

## 第 7 阶段：推理与部署

- [第 57 课：自回归生成：逐 Token 预测](/blog/minimind/lesson-fifty-seven)
- [第 58 课：KV Cache：缓存机制与推理加速](/blog/minimind/lesson-fifty-eight)
- [第 59 课：Temperature、Top-K、Top-P 与生成控制](/blog/minimind/lesson-fifty-nine)
- [第 60 课：推理量化：INT8、INT4 与 GGUF](/blog/minimind/lesson-sixty)
- [第 61 课：Ollama 与本地模型推理](/blog/minimind/lesson-sixty-one)
- [第 62 课：vLLM 与高性能推理](/blog/minimind/lesson-sixty-two)
- [第 63 课：综合实战：量化、API 服务部署与最终验收](/blog/minimind/lesson-sixty-three)
