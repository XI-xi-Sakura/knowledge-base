# Lessons from building AI coding assistants

## 摘要

该来源聚焦 AI 编码助手中的“上下文引擎”，讨论如何通过检索与排序为模型提供高相关性代码上下文，并进一步分析这类系统的评估难题。

## 关键要点

- 将上下文引擎拆为 retrieval 与 ranking 两阶段。
- 强调代码搜索、嵌入检索、图检索、本地上下文等多源互补。
- 排序目标不是传统搜索排序，而是在 token 预算内挑选最有价值的上下文集合。
- 评估难点在于用户更能感知最终回答，而非中间上下文质量。

## 关联页面

- [AI 智能体工程资料集](../entities/ai-agent-engineering.md)
- [AI 编码助手](../concepts/ai-coding-assistants.md)
- [上下文工程](../concepts/context-engineering.md)
- [AI 智能体系统综合](../synthesis/ai-agent-systems.md)

## 来源

- 原始文件：[Lessons from building AI coding assistants Context retrieval and evaluation.md](../../raw/sources/AI/Lessons%20from%20building%20AI%20coding%20assistants%20Context%20retrieval%20and%20evaluation.md)

## 更新时间

- 2026-07-04

## 备注

- 偏系统实现与评估视角，适合和长上下文、Agentic chat 一起看。
