# 知识库结构总览

## 摘要

本页用于说明当前知识库的基本组织方式：原始资料存放在 `raw/`，维基页面维护在 `wiki/`，维护规则与流程定义在 `schema/` 和 `AGENTS.md` 中。

## 关键要点

- `raw/` 是只读来源层，负责保存外部文章、笔记、截图和导出内容。
- `wiki/` 是可持续维护的知识层，适合沉淀来源摘要、概念页、总览页和综合判断。
- `schema/` 与 `AGENTS.md` 共同定义导入、查询、维护和命名规则。
- `index.md` 是内容入口，按页面类别组织导航；`log.md` 是追加式时间线记录。
- 当前仓库已经把“导入新资料后同步更新来源页、索引、日志”的流程制度化。

## 关联页面

- [LLM Wiki 方法](../concepts/llm-wiki.md)
- [LLM Wiki](../sources/llm-wiki.md)
- [面试知识总览](interview-knowledge-map.md)

## 来源

- [LLM Wiki](../sources/llm-wiki.md)
- [AGENTS.md](../../AGENTS.md)
- [Ingest Workflow](../../schema/ingest-workflow.md)

## 更新时间

- 2026-06-22

## 备注

- 后续如果知识库主题继续扩展，适合在本页补充“页面类型之间如何分工”的导航说明。
