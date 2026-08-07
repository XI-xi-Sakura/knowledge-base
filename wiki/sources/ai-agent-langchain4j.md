# LangChain4J 原始资料集

## 摘要

本来源页汇总 LangChain4J 的接入、低层与高层 API、流式输出、持久化记忆、`@AIService` 代理机制，以及它与 Spring AI 生态的比较资料。

## 关键要点

- 低层 API 直接围绕 `ChatModel`、消息和请求构建，便于精细控制；高层 API 更适合快速组装对话、工具和服务。
- 持久化记忆需要把消息历史与业务会话标识关联，并控制历史长度、存储一致性和隐私边界。
- `@AIService` 通过代理把接口方法映射到模型调用，降低样板代码，但仍需明确提示词、工具和异常处理契约。
- 与 Spring AI、Spring AI Alibaba 的选型应结合 Java/Spring 集成、抽象层次、生态组件和版本稳定性判断。

## 关联页面

- [LangChain4J](../concepts/langchain4j.md)
- [Spring AI](../concepts/spring-ai.md)
- [智能体记忆](../concepts/agent-memory.md)
- [AI 智能体工程总览](../overviews/ai-agent-engineering-map.md)

## 来源

- [初识 LangChain4j 知识库](../../raw/sources/AI_AGENT/LangChain4J/%E2%9C%85%E5%88%9D%E8%AF%86LangChain4j%E8%AF%86%E5%BA%93.md)
- [Spring AI & Spring AI Alibaba & Langchain4j](../../raw/sources/AI_AGENT/LangChain4J/%E2%9C%85Spring%20AI%20%26%20Spring%20AI%20Alibaba%20%26%20Langchain4j.md)
- [LangChain4J 高层次 API 使用](../../raw/sources/AI_AGENT/LangChain4J/%E2%9C%85LangChain4J%E9%AB%98%E5%B1%82%E6%AC%A1API%E4%BD%BF%E7%94%A8.md)
- [LangChain4J 低层次 API 使用](../../raw/sources/AI_AGENT/LangChain4J/%E2%9C%85LangChain4J%E4%BD%8E%E5%B1%82%E6%AC%A1API%E4%BD%BF%E7%94%A8.md)
- [LangChain4J 中实现持久化记忆](../../raw/sources/AI_AGENT/LangChain4J/%E2%9C%85LangChain4J%E4%B8%AD%E5%AE%9E%E7%8E%B0%E6%8C%81%E4%B9%85%E5%8C%96%E8%AE%B0%E5%BF%86.md)
- [@AIService 实现原理](../../raw/sources/AI_AGENT/LangChain4J/%E2%9C%85%40AIService%E5%AE%9E%E7%8E%B0%E5%8E%9F%E7%90%86.md)

## 更新时间

- 2026-08-07
