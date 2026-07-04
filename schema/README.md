# Schema Overview

`schema/` 目录保存本仓库的维护规范、页面模板和工作流说明。

## 文件

- `schema/wiki-page-template.md`：单页模板，适用于来源页、实体页、概念页与综合页。
- `schema/ingest-workflow.md`：导入新资料时的处理顺序。
- `schema/query-workflow.md`：回答问题时的检索与写回规则。
- `schema/maintenance-workflow.md`：定期维护时的检查清单。

## 通用约定

- 仓库内 Markdown 互链统一使用相对路径。
- 维护文件时统一按 UTF-8 编码读写。
- 来源页优先提供可点击的原始文件链接，实体页优先提供可点击的原始目录链接。
- 来源页若汇总的是一个目录下的多份原始 Markdown，优先在“来源”章节列出完整文件清单，不只写目录入口。
- 相对链接中如果包含空格，统一使用 `%20`，避免出现链接文本正常但无法跳转的问题。
