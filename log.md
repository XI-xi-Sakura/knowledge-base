# Log

## [2026-08-08] maintenance | 审计原始资料与知识图谱连接

- 处理对象：`raw/sources/` 下 208 个 Markdown 文件、`wiki/` 页面、`index.md` 与 `log.md`。
- 结果：208 个原始 Markdown 均至少被一个维基来源页链接；未发现原始资料孤儿、维基孤儿页、断链或绝对路径链接。
- 结果：在 `schema/maintenance-workflow.md` 补充按文件统计的原始资料追溯检查规则，避免仅按目录判断覆盖。
- 备注：根目录存在一个未跟踪的空文件 `Ado Kukic.md`，不属于 `raw/` 且无可提炼内容，未纳入本次知识库维护。

## [2026-08-08] ingest | 导入 MCP 协议与 Spring AI 集成资料

- 处理对象：`raw/sources/AI_AGENT/MCP/` 下 15 个 Markdown 文件，以及更新的两篇 LangChain4J 原始资料。
- 结果：新增 MCP 来源页与概念页，沉淀协议分层、JSON-RPC、Stdio/SSE/Streamable HTTP、认证鉴权、重连、工具过滤与 Spring AI 集成要点。
- 结果：更新 Function Calling、Spring AI、AI 智能体、AI 工程资料集、总览和综合页，并更新 `index.md` 与 LangChain4J 来源页更新时间。
- 备注：原始资料未由本次维护修改；MCP 来源页完整列出 15 个原始 Markdown 文件。

## [2026-08-08] ingest | 导入 AI 应用开发、RabbitMQ 与 epoll 资料

- 处理对象：`raw/sources/AI_AGENT/` 下 Spring AI、Function Call、LangChain4J 三组共 25 个 Markdown 文件，以及 `raw/sources/八股文/` 下 RabbitMQ 和 LT/ET 两个 Markdown 文件。
- 结果：新增 5 个来源页和 6 个概念页，沉淀 Spring AI、LangChain4J、Function Calling、智能体记忆、RabbitMQ 与 epoll 触发模式。
- 结果：更新 AI 智能体工程实体、总览与综合页，补充操作系统、计算机网络、面试总览、`index.md` 导航。
- 备注：原始资料未修改；来源页完整列出本次纳入的原始 Markdown 文件，路径中的空格使用 `%20`。

## [2026-06-22] structure | 初始化 LLM Wiki 骨架
- 建立 `AGENTS.md` 作为中文维护规范。
- 建立 `index.md` 与 `log.md` 作为导航与日志入口。
- 预留 `raw/`、`wiki/`、`schema/` 三层目录结构。

## [2026-06-22] ingest | 导入八股文来源集合
- 处理对象：`raw/sources/八股文/XiaolinCoding/` 与 `raw/sources/八股文/Lansongxx/`
- 结果：创建 14 个来源页，补充 2 个来源实体页，建立 11 个概念页，新增 1 个总览页与 1 个综合页。
- 结果：更新 `index.md`，将本次导入内容纳入 `Entities`、`Concepts`、`Sources`、`Overviews` 与 `Synthesis` 导航。
- 备注：`MongoDB.md` 当前仅有标题，已保留占位来源页并标注“待确认”。

## [2026-06-22] ingest | 导入 LLM Wiki 方法来源
- 处理对象：`raw/sources/LLM Wiki.md`
- 结果：创建 1 个来源页、1 个概念页与 1 个总览页，用于沉淀知识库结构与维护方法。
- 结果：更新 `index.md`，将新页面纳入 `Concepts`、`Sources` 与 `Overviews` 导航。
- 备注：该来源属于方法说明文档，主要用于指导知识库维护，而非补充后端面试知识本身。

## [2026-06-22] maintenance | 清理 Personal_computer_learning 相关内容
- 处理对象：此前尝试导入的 `Personal_computer_learning` 相关页面、索引引用与日志记录。
- 结果：移除未完成同步来源对应的实体页、来源页、总览页、`Python` 概念页，以及对现有概念页的相关增补。
- 备注：由于原始资料未稳定同步到本地，已回退本次维护，避免知识库保留半完成状态。

## [2026-06-24] maintenance | 沉淀 MySQL 索引为何选择 B+ 树
- 处理对象：`wiki/comparisons/mysql-b-plus-tree-vs-b-tree.md`、`wiki/concepts/mysql.md`、`index.md`
- 结果：新增 MySQL 索引结构对比页，整理 `B+ 树` 相对 `B 树` 的磁盘 I/O、树高、范围查询与顺序扫描优势，并挂接到概念页与导航入口。
- 备注：本次为查询回写，未修改 `raw/` 原始资料。

## [2026-06-24] maintenance | 清理 personal_learning 导入文件
- 处理对象：`raw/sources/personal_learning/`
- 结果：删除此前拉取到本地的 `Personal_computer_learning` 项目 Markdown 文件与附带目录，仅保留空目录作为后续导入占位。
- 备注：当前未发现 `index.md`、`wiki/` 页面或其他结构化内容存在对应新增引用，因此无需额外回退知识库页面。

## [2026-06-24] maintenance | 清理本轮 personal_learning 导入结果
- 处理对象：`raw/sources/personal_learning/` 与本轮新增日志记录
- 结果：删除本轮按筛选规则导入的 `Personal_computer_learning` Markdown 文件，恢复 `personal_learning` 为空目录状态。
- 备注：本轮未新增 `wiki/` 页面、`index.md` 导航或其他结构化内容，因此无需回退知识库页面，仅修正日志以保持记录与当前状态一致。

## [2026-06-24] ingest | 导入 Personal Computer Learning 学习资料
- 处理对象：`raw/sources/personal_learning/`
- 结果：新增 `Personal Computer Learning` 实体页、7 个来源页与 1 个 `Python` 概念页，并补充更新 `C++`、`算法与数据结构`、`计算机网络`、`操作系统`、`MySQL`、`Redis`、`面试知识总览` 与综合主题页。
- 结果：同步更新 `index.md`，将本次新增来源与 `Python` 主题纳入 `Entities`、`Concepts` 与 `Sources` 导航。
- 备注：本次导入以“系统学习型资料”定位补足现有偏面试问答的来源结构，暂未继续拆分为更细粒度专题页。

## [2026-06-24] ingest | 导入 XiaolinCoding 计算机网络面试题
- 处理对象：`raw/sources/八股文/XiaolinCoding/计算机网络面试题.md`
- 结果：新增 1 个来源页，并更新 `XiaolinCoding` 实体页、`计算机网络` 概念页、`面试知识总览`、综合主题页与 `index.md` 导航。
- 备注：该来源补齐了 `XiaolinCoding` 在网络主题上的覆盖，使 `计算机网络` 主题同时具备多份问答型与系统学习型资料。

## [2026-06-25] ingest | 导入 DDD 来源集合
- 处理对象：`raw/sources/DDD/`
- 结果：新增 `DDD` 实体页、2 个来源页与 1 个 `领域驱动设计` 概念页，并补充更新 `微服务`、`面试知识总览`、综合主题页与 `index.md` 导航。
- 备注：两篇来源分别偏战略战术总览与微服务拆分实战，适合互补阅读。

## [2026-06-28] ingest | 导入 XiaolinCoding 操作系统面试题
- 处理对象：`raw/sources/八股文/XiaolinCoding/操作系统面试题.md`
- 结果：新增 1 个来源页，并更新 `XiaolinCoding` 实体页、`操作系统` 概念页、`面试知识总览`、综合主题页与 `index.md` 导航。
- 备注：该来源补齐了 `XiaolinCoding` 在操作系统主题上的覆盖，使 `操作系统` 主题同时具备多份问答型与系统学习型资料。

## [2026-07-04] ingest | 导入 AI 智能体工程来源集合
- 处理对象：`raw/sources/AI/`
- 结果：新增 1 个实体页、10 个来源页、4 个概念页、1 个总览页与 1 个综合页。
- 结果：更新 `index.md`，将本次新增内容纳入 `Entities`、`Concepts`、`Sources`、`Overviews` 与 `Synthesis` 导航。
- 备注：本次导入聚焦智能体、上下文工程、提示缓存与编码助手实践，偏工程方法而非通用 AI 入门。

## [2026-12-12] ingest | 导入 RAG 与 AI 演示文稿工作流资料

- 处理对象：`raw/sources/AI_AGENT/` 下 5 篇 RAG 教程，以及 `raw/sources/PPT AI 工作流.md`。
- 结果：新增 2 个来源页、2 个概念页与 1 个比较页，更新上下文工程、Spring AI、AI 工程资料集、总览、综合页和根索引。
- 备注：原始文件保持只读；标记向量语义类比、预处理代码丢失元数据等边界。演示文稿工具能力、星标和许可仅作为未注明统计日期的原资料快照。
- 检查：214 篇原始 Markdown 全部被维基或索引直接链接；维基孤儿页、断链、绝对路径、未编码空格和 UTF-8 异常均为 0。
- 同步：按仓库约定提交并推送本轮来源及维基变更；根目录既有空文件不纳入本次维护。
