# Spring AI 原始资料集

## 摘要

本来源页汇总 Spring AI、Spring AI Alibaba 以及 Java 调用大模型的入门与实践资料，覆盖核心抽象、提示词、Advisor、记忆、流式输出、结构化输出、本地模型和版本演进。

## 关键要点

- Spring AI 以 `ChatModel`、`ChatClient`、Prompt、Options 和 Advisor 组织模型调用链。
- 流式输出通常以 `Flux` 或 SSE 向客户端逐步返回结果，结构化输出则通过转换器约束模型响应格式。
- 对话记忆与持久化记忆需要区分会话上下文、存储介质和恢复策略。
- Spring AI 2.0.0 对底层 SDK 和 Tool Calling 架构进行了调整，升级时应以目标版本 API 为准。

## 关联页面

- [Spring AI](../concepts/spring-ai.md)
- [Function Calling 与 Tool Calling](../concepts/function-calling.md)
- [智能体记忆](../concepts/agent-memory.md)
- [AI 智能体工程总览](../overviews/ai-agent-engineering-map.md)

## 来源

- [Java 中大模型调用的多种方式](../../raw/sources/AI_AGENT/Spring%20AI/%E2%9C%85Java%E4%B8%AD%E5%A4%A7%E6%A8%A1%E5%9E%8B%E8%B0%83%E7%94%A8%E7%9A%84%E5%A4%9A%E7%A7%8D%E6%96%B9%E5%BC%8F.md)
- [LLM 应用开发框架：LangChain](../../raw/sources/AI_AGENT/Spring%20AI/%E2%9C%85LLM%E5%BA%94%E7%94%A8%E5%BC%80%E5%8F%91%E6%A1%86%E6%9E%B6%EF%BC%9ALangChain.md)
- [Spring AI 2.0.0 更新了啥？](../../raw/sources/AI_AGENT/Spring%20AI/%E2%9C%85Spring%20AI%202.0.0%20%E6%9B%B4%E6%96%B0%E4%BA%86%E5%95%A5%EF%BC%9F.md)
- [Spring AI 核心特性：Advisor](../../raw/sources/AI_AGENT/Spring%20AI/%E2%9C%85Spring%20AI%20%E6%A0%B8%E5%BF%83%E7%89%B9%E6%80%A7%EF%BC%9AAdvisor.md)
- [Spring AI 核心特性：对话记忆](../../raw/sources/AI_AGENT/Spring%20AI/%E2%9C%85Spring%20AI%20%E6%A0%B8%E5%BF%83%E7%89%B9%E6%80%A7%EF%BC%9A%E5%AF%B9%E8%AF%9D%E8%AE%B0%E5%BF%86.md)
- [Spring AI 核心特性：提示词工程](../../raw/sources/AI_AGENT/Spring%20AI/%E2%9C%85Spring%20AI%20%E6%A0%B8%E5%BF%83%E7%89%B9%E6%80%A7%EF%BC%9A%E6%8F%90%E7%A4%BA%E8%AF%8D%E5%B7%A5%E7%A8%8B.md)
- [Spring AI 核心特性：提示词模板管理](../../raw/sources/AI_AGENT/Spring%20AI/%E2%9C%85Spring%20AI%20%E6%A0%B8%E5%BF%83%E7%89%B9%E6%80%A7%EF%BC%9A%E6%8F%90%E7%A4%BA%E8%AF%8D%E6%A8%A1%E6%9D%BF%E7%AE%A1%E7%90%86.md)
- [Spring AI 核心特性：流式输出](../../raw/sources/AI_AGENT/Spring%20AI/%E2%9C%85Spring%20AI%20%E6%A0%B8%E5%BF%83%E7%89%B9%E6%80%A7%EF%BC%9A%E6%B5%81%E5%BC%8F%E8%BE%93%E5%87%BA.md)
- [Spring AI 核心特性：结构化输出](../../raw/sources/AI_AGENT/Spring%20AI/%E2%9C%85Spring%20AI%20%E6%A0%B8%E5%BF%83%E7%89%B9%E6%80%A7%EF%BC%9A%E7%BB%93%E6%9E%84%E5%8C%96%E8%BE%93%E5%87%BA.md)
- [Spring AI 核心特性：调用本地模型](../../raw/sources/AI_AGENT/Spring%20AI/%E2%9C%85Spring%20AI%20%E6%A0%B8%E5%BF%83%E7%89%B9%E6%80%A7%EF%BC%9A%E8%B0%83%E7%94%A8%E6%9C%AC%E5%9C%B0%E6%A8%A1%E5%9E%8B.md)
- [Spring AI 记忆管理技术：持久化记忆](../../raw/sources/AI_AGENT/Spring%20AI/%E2%9C%85Spring%20AI%20%E8%AE%B0%E5%BF%86%E7%AE%A1%E7%90%86%E6%8A%80%E6%9C%AF%EF%BC%9A%E6%8C%81%E4%B9%85%E5%8C%96%E8%AE%B0%E5%BF%86.md)
- [基于 SSE 实现大模型流式输出](../../raw/sources/AI_AGENT/Spring%20AI/%E2%9C%85%E5%9F%BA%E4%BA%8ESSE%E5%AE%9E%E7%8E%B0%E5%A4%A7%E6%A8%A1%E5%9E%8B%E6%B5%81%E5%BC%8F%E8%BE%93%E5%87%BA.md)
- [开发必备的 Spring AI 核心概念](../../raw/sources/AI_AGENT/Spring%20AI/%E2%9C%85%E5%BC%80%E5%8F%91%E5%BF%85%E5%A4%87%E7%9A%84Spring%20AI%E6%A0%B8%E5%BF%83%E6%A6%82%E5%BF%B5.md)
- [接入 Spring AI 与 Spring AI Alibaba](../../raw/sources/AI_AGENT/Spring%20AI/%E2%9C%85%E6%8E%A5%E5%85%A5Spring%20AI%20%E4%B8%8ESpring%20AI%20Alibaba.md)

## 更新时间

- 2026-08-07
