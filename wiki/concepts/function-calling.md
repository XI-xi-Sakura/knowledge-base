# Function Calling 与 Tool Calling

## 摘要

Function Calling（也常称 Tool Calling）让模型以结构化方式选择外部能力并提交参数，由应用执行真实操作、返回结果，再让模型继续完成任务。

## 关键要点

- 标准流程是：向模型声明工具 schema，模型请求调用，应用校验并执行，结果作为工具消息回传，模型生成下一步或最终答案。
- 模型不能直接取得生产系统权限；鉴权、参数验证、超时、重试、审计与副作用控制属于应用责任。
- 工具接口应单一、可解释、参数扁平且少；返回值要包含模型继续决策所需的状态与错误原因。
- 对退款、支付、删除等高风险工具，应设计人工确认、幂等键和可追踪的执行记录。
- Tool Calling 解决“调用什么”，Agent 还需要任务循环、状态管理、记忆和结果验证。
- MCP 可为 Tool Calling 提供标准化的外部工具发现与连接层，但不会替代应用层的权限和副作用控制。

## 关联页面

- [Spring AI](spring-ai.md)
- [LangChain4J](langchain4j.md)
- [AI 智能体](ai-agents.md)
- [智能体记忆](agent-memory.md)
- [Model Context Protocol](model-context-protocol.md)
- [MCP 原始资料集](../sources/ai-agent-mcp.md)
- [Function Calling 原始资料集](../sources/ai-agent-function-calling.md)

## 来源

- [Function Calling 原始资料集](../sources/ai-agent-function-calling.md)
- [Spring AI 原始资料集](../sources/ai-agent-spring-ai.md)

## 更新时间

- 2026-08-08
