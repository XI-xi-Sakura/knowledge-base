# Spring AI

## 摘要

Spring AI 是面向 Spring 生态的大模型应用开发框架，提供模型调用、提示词、流式响应、结构化输出、对话记忆、Advisor 和工具调用等统一抽象。

## 关键要点

- `ChatModel` 是底层模型调用抽象，`ChatClient` 面向应用代码提供更流畅的请求构建接口。
- Prompt、模型 Options 与消息角色共同定义一次调用；提示模板用于把稳定指令与变量输入分离。
- Advisor 可在调用前后插入横切逻辑，例如记忆、检索、审计或观测，但应避免隐藏关键业务决策。
- 流式输出、结构化输出、工具调用和记忆并非互斥能力，应通过明确的会话与错误处理边界组合。
- 版本演进会影响 SDK 和 Tool Calling API；升级时以目标版本的官方 API 与兼容说明为准。
- Spring AI 可作为 MCP Client 或 MCP Server 的集成层，但远程传输、认证与工具白名单仍需按部署边界配置。

## 关联页面

- [检索增强生成](retrieval-augmented-generation.md)
- [RAG 文档预处理](rag-document-preprocessing.md)

- [Function Calling 与 Tool Calling](function-calling.md)
- [智能体记忆](agent-memory.md)
- [LangChain4J](langchain4j.md)
- [AI 智能体](ai-agents.md)
- [Model Context Protocol](model-context-protocol.md)
- [Spring AI 原始资料集](../sources/ai-agent-spring-ai.md)
- [MCP 原始资料集](../sources/ai-agent-mcp.md)

## 来源

- [Spring AI 原始资料集](../sources/ai-agent-spring-ai.md)
- [Function Calling 原始资料集](../sources/ai-agent-function-calling.md)

## 更新时间

- 2026-08-08
- 2026-12-12：补充以 Spring AI 1.1.0 为示例的 RAG 资料导航。
