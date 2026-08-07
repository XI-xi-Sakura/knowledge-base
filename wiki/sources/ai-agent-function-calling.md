# Function Calling 原始资料集

## 摘要

本来源页汇总 Function Call、Tool Calling 的协议流程、工具设计原则及 Spring AI 实战资料，并包含自动退款场景中的工具编排示例。

## 关键要点

- 模型负责选择工具并生成参数，应用负责校验参数、执行工具、回传结果并继续生成最终答复。
- 工具描述、参数 schema、错误信息和返回值都属于模型可见接口，设计质量直接影响调用成功率。
- 工具应保持职责单一、参数少而明确，副作用操作需要权限校验、幂等控制和人工确认边界。
- Function Calling 是模型与外部系统之间的协议能力，不等同于完整 Agent；循环编排、状态和验证仍由应用负责。

## 关联页面

- [Function Calling 与 Tool Calling](../concepts/function-calling.md)
- [Spring AI](../concepts/spring-ai.md)
- [AI 智能体](../concepts/ai-agents.md)
- [智能体记忆](../concepts/agent-memory.md)

## 来源

- [Spring AI 中的 Tool Calling 怎么实现的](../../raw/sources/AI_AGENT/Function%20Call/%E2%9C%85Spring%20AI%E4%B8%AD%E7%9A%84Tool%20Calling%E6%80%8E%E4%B9%88%E5%AE%9E%E7%8E%B0%E7%9A%84.md)
- [什么是 Function Call](../../raw/sources/AI_AGENT/Function%20Call/%E2%9C%85%E4%BB%80%E4%B9%88%E6%98%AFFunction%20Call.md)
- [使用 Spring AI 做 Function Call](../../raw/sources/AI_AGENT/Function%20Call/%E2%9C%85%E4%BD%BF%E7%94%A8Spring%20AI%E5%81%9AFunction%20Call.md)
- [如何定义一个好的 Function（Tool）？](../../raw/sources/AI_AGENT/Function%20Call/%E2%9C%85%E5%A6%82%E4%BD%95%E5%AE%9A%E4%B9%89%E4%B8%80%E4%B8%AA%E5%A5%BD%E7%9A%84Function%EF%BC%88Tool%EF%BC%89%EF%BC%9F.md)
- [实战：仿 PDD 自动帮买家申请退款](../../raw/sources/AI_AGENT/Function%20Call/%E2%9C%85%E5%AE%9E%E6%88%98%EF%BC%9A%E4%BB%BFPDD%E8%87%AA%E5%8A%A8%E5%B8%AE%E4%B9%B0%E5%AE%B6%E7%94%B3%E8%AF%B7%E9%80%80%E6%AC%BE.md)

## 更新时间

- 2026-08-07
