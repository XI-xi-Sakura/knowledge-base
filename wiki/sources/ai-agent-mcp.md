# MCP 原始资料集

## 摘要

本来源页汇总 Model Context Protocol（MCP）的基础概念、协议分层、JSON-RPC 交互、Stdio/SSE/Streamable HTTP 传输、重连、HTTPS 与认证、工具过滤、调试及 Spring AI 集成资料。

## 关键要点

- MCP 以协议而非单一框架的形式，将工具和上下文能力从智能体应用中解耦出来，使客户端可以发现并调用外部 MCP Server。
- 交互通常经历初始化与能力协商、工具发现、工具调用和工具列表变更处理；JSON-RPC 用于定义消息格式和请求/响应关联。
- Stdio 适合本地进程集成，SSE 与 Streamable HTTP 适合远程服务；传输选择还会影响重连、部署、反向代理和可观测性。
- 远程 MCP Server 必须考虑 HTTPS、认证鉴权、工具暴露范围和调用审计；工具过滤是控制上下文成本与最小权限的重要手段。
- MCP 与 Function Calling 互补：前者标准化外部能力的发现与连接，后者描述模型在单次生成中选择和填充工具参数的方式。

## 关联页面

- [Model Context Protocol](../concepts/model-context-protocol.md)
- [Function Calling 与 Tool Calling](../concepts/function-calling.md)
- [Spring AI](../concepts/spring-ai.md)
- [AI 智能体](../concepts/ai-agents.md)

## 来源

- [什么是 MCP？](../../raw/sources/AI_AGENT/MCP/✅什么是MCP？.md)
- [深入理解 MCP 技术原理（上）](../../raw/sources/AI_AGENT/MCP/✅深入理解MCP技术原理（上）.md)
- [深入理解 MCP 技术原理（中）](../../raw/sources/AI_AGENT/MCP/✅深入理解MCP技术原理（中）.md)
- [深入理解 MCP 技术原理（下）](../../raw/sources/AI_AGENT/MCP/✅深入理解MCP技术原理（下）.md)
- [实战：使用 Spring AI 开发 MCP Server](../../raw/sources/AI_AGENT/MCP/✅实战：使用Spring%20AI开发MCP%20Server.md)
- [实战：使用 Spring AI 开发 MCP Client](../../raw/sources/AI_AGENT/MCP/✅实战：使用Spring%20AI开发MCP%20Client.md)
- [Spring AI MCP 调用实现原理](../../raw/sources/AI_AGENT/MCP/✅Spring%20AI%20MCP%20调用实现原理.md)
- [SSE MCP Server 如何实现重连？](../../raw/sources/AI_AGENT/MCP/✅SSE%20MCP%20Server如何实现重连？.md)
- [将 MCP 改造为 HTTPS](../../raw/sources/AI_AGENT/MCP/✅将%20MCP%20改造为%20HTTPS.md)
- [MCP 如何实现认证鉴权](../../raw/sources/AI_AGENT/MCP/✅MCP%20如何实现认证鉴权.md)
- [神奇的 context-path](../../raw/sources/AI_AGENT/MCP/✅神奇的%20context-path.md)
- [MCP 调试工具](../../raw/sources/AI_AGENT/MCP/✅MCP%20调试工具.md)
- [如何实现 MCP 工具过滤](../../raw/sources/AI_AGENT/MCP/✅如何实现%20MCP%20工具过滤.md)
- [MCP 与其他协议的区别](../../raw/sources/AI_AGENT/MCP/✅MCP与其他协议的区别.md)
- [如何跳过 MCP 的模型总结](../../raw/sources/AI_AGENT/MCP/✅如何跳过%20MCP%20的模型总结.md)

## 更新时间

- 2026-08-08
