# AI 智能体

## 摘要

本主题汇总“能够使用工具、自主检索上下文并持续推进任务”的 AI 智能体相关资料。当前知识库中的重点不是抽象定义，而是工程实践：如何让智能体在真实仓库、真实任务和长时间运行中保持有效。

## 关键要点

- 智能体不只是一次回答，而是“模型 + 工具 + 上下文管理 + 反馈回路”的组合系统。
- 长任务智能体需要初始化、增量推进、状态留存、压缩和恢复机制。
- 代理式编码的核心不是替人写几行代码，而是重构工程环境使其对智能体可读、可检索、可验证。
- 边界、命令、上下文结构与验证手段决定了智能体是否稳定可用。
- MCP 将工具与上下文能力以标准协议接入智能体；连接、认证、工具过滤和审计仍是智能体应用的运行时责任。

## 关联页面

- [AI 智能体工程资料集](../entities/ai-agent-engineering.md)
- [上下文工程](../concepts/context-engineering.md)
- [AI 编码助手](../concepts/ai-coding-assistants.md)
- [Function Calling 与 Tool Calling](function-calling.md)
- [Model Context Protocol](model-context-protocol.md)
- [MCP 原始资料集](../sources/ai-agent-mcp.md)
- [How to write a great agents.md](../sources/ai-how-to-write-a-great-agents-md.md)
- [Claude Code 最佳实践](../sources/ai-claude-code-best-practices.md)
- [Effective harnesses for long-running agents](../sources/ai-effective-harnesses-for-long-running-agents.md)
- [工程技术：在智能体优先的世界中利用 Codex](../sources/ai-codex-agent-first-engineering.md)
- [MCP 原始资料集](../sources/ai-agent-mcp.md)

## 来源

- [How to write a great agents.md](../sources/ai-how-to-write-a-great-agents-md.md)
- [Claude Code 最佳实践](../sources/ai-claude-code-best-practices.md)
- [Effective harnesses for long-running agents](../sources/ai-effective-harnesses-for-long-running-agents.md)
- [工程技术：在智能体优先的世界中利用 Codex](../sources/ai-codex-agent-first-engineering.md)

## 更新时间

- 2026-08-08

## 备注

- 该主题偏工程操作，不覆盖 AI 安全、对齐或通用 agent 理论全貌。
