# 智能体记忆

## 摘要

智能体记忆是把一次性模型上下文扩展为可跨轮次、跨会话或跨任务恢复的状态管理能力。它既包括短期消息历史，也包括持久化事实、偏好、任务进度和检索索引。

## 关键要点

- 短期记忆服务当前对话，应设置消息窗口、摘要或裁剪策略，避免上下文无限增长。
- 长期记忆需要定义写入门槛、检索条件、更新/失效策略和会话隔离，不能把所有对话原文永久保存。
- 持久化介质只解决“存得住”，还需解决一致性、权限、隐私、删除和恢复后的可解释性。
- 记忆内容应与工具执行记录、任务状态分开建模；前者是知识，后者是可审计的过程状态。
- 记忆并不能保证事实正确，重要结论仍应回链来源并在使用前验证。

## 关联页面

- [AI 智能体](ai-agents.md)
- [上下文工程](context-engineering.md)
- [Spring AI](spring-ai.md)
- [LangChain4J](langchain4j.md)

## 来源

- [Spring AI 原始资料集](../sources/ai-agent-spring-ai.md)
- [LangChain4J 原始资料集](../sources/ai-agent-langchain4j.md)
- [Function Calling 原始资料集](../sources/ai-agent-function-calling.md)

## 更新时间

- 2026-08-08
