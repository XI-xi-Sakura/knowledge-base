# Effective harnesses for long-running agents

## 摘要

该来源围绕“长时间运行智能体”展开，关注跨多个上下文窗口持续推进复杂任务时，如何通过初始化器、进度文件、特性清单、提交记录和验证机制维持工作连续性。

## 关键要点

- 将长任务拆成 initializer agent 与 coding agent 两阶段。
- 强调增量推进、清洁收尾、留痕和可恢复性。
- 使用特性清单、进度文件、`init.sh`、git 提交来跨上下文传递状态。
- 重点解决“一次做太多”“中途半成品”“错误宣称完成”三类失败模式。

## 关联页面

- [AI 智能体工程资料集](../entities/ai-agent-engineering.md)
- [AI 智能体](../concepts/ai-agents.md)
- [上下文工程](../concepts/context-engineering.md)
- [AI 智能体系统综合](../synthesis/ai-agent-systems.md)

## 来源

- 原始文件：[Effective harnesses for long-running agents.md](../../raw/sources/AI/Effective%20harnesses%20for%20long-running%20agents.md)

## 更新时间

- 2026-07-04

## 备注

- 对“如何让智能体持续工作数小时以上”给出了较强的工程落地方法。
