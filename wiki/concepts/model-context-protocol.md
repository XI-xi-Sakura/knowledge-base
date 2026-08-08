# Model Context Protocol

## 摘要

Model Context Protocol（MCP）是让 AI 应用以统一协议连接外部工具、资源与提示能力的开放交互规范。它定义客户端与服务端如何协商能力、发现工具并调用工具，而不绑定某个模型或应用框架。

## 关键要点

- MCP Client 与 MCP Server 分离：服务端暴露能力，客户端负责连接、发现、调用和将结果纳入应用或模型工作流。
- 初始化阶段应完成协议版本与能力协商；调用前应先发现可用工具，并在工具列表变化时更新客户端视图。
- JSON-RPC 提供结构化请求、响应与通知的消息语义；具体内容和权限仍需由业务服务端定义和验证。
- Stdio、SSE、Streamable HTTP 分别适合本地进程、事件流和远程 HTTP 服务；应按部署形态、断线重连和网关支持选择。
- MCP Server 不应因为被模型调用而绕过安全边界，仍需认证、授权、输入校验、最小工具暴露和审计。
- MCP 与 Function Calling 的职责不同：MCP 解决能力接入与发现，Function Calling 解决模型发起结构化工具调用；两者可在同一应用中协作。

## 关联页面

- [Function Calling 与 Tool Calling](function-calling.md)
- [Spring AI](spring-ai.md)
- [AI 智能体](ai-agents.md)
- [AI 智能体工程总览](../overviews/ai-agent-engineering-map.md)
- [MCP 原始资料集](../sources/ai-agent-mcp.md)

## 来源

- [MCP 原始资料集](../sources/ai-agent-mcp.md)

## 更新时间

- 2026-08-08
