# LangChain4J

## 摘要

LangChain4J 是 Java 生态中的大模型应用开发框架，提供从底层消息与模型调用到高层 `@AIService` 接口代理、工具调用和记忆管理的多层抽象。

## 关键要点

- 低层 API 适合精确控制 `ChatModel`、消息、请求参数和流式回调；高层 API 适合快速交付面向业务的 AI 服务。
- `@AIService` 用动态代理把接口调用转化为模型调用，能减少样板代码，但接口语义、提示词与异常处理仍需显式设计。
- 记忆能力应以会话标识隔离，并限制保留窗口；持久化前须评估隐私、成本和数据生命周期。
- 与 Spring AI 的选择不是功能清单对比，而是 Spring 集成程度、定制粒度、团队熟悉度和版本成熟度的综合权衡。

## 关联页面

- [Spring AI](spring-ai.md)
- [Function Calling 与 Tool Calling](function-calling.md)
- [智能体记忆](agent-memory.md)
- [LangChain4J 原始资料集](../sources/ai-agent-langchain4j.md)

## 来源

- [LangChain4J 原始资料集](../sources/ai-agent-langchain4j.md)

## 更新时间

- 2026-08-08
