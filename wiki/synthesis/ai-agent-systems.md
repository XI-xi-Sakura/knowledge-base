# AI 智能体系统综合

## 摘要

从本次导入的 AI 资料来看，现代智能体系统的工程重心已经从“写一个好提示”转向“设计一个可持续运行的系统”。这个系统需要上下文工程、工具设计、缓存与检索、验证回路、记忆机制以及可恢复的执行环境共同配合。Spring AI 与 LangChain4J 资料进一步说明，框架只是组织这些能力的载体，关键仍是边界和运行时契约。

## 关键要点

- 本轮 RAG 资料补充了外部证据链路：索引保留来源、检索筛选片段、生成核对引用；读取和清洗丢失结构或元数据，会削弱后续追溯能力。

- `上下文工程` 是主线：智能体是否稳定，很大程度取决于它看到什么、何时看到、看到多少。
- `提示缓存` 解决的是性能与成本问题，不直接解决知识选择问题。
- `编码助手` 的价值依赖代码库级上下文，因此检索与排序是关键能力，不是附属功能。
- `长任务智能体` 需要显式状态留存机制，例如进度文件、特性列表、提交记录与压缩策略。
- `代理式编码` 的演进方向是让工程环境本身对智能体可读、可验证、可导航。
- 多家来源在不同角度上达成了类似结论：边界清晰、反馈闭环、上下文紧凑，比单纯扩展模型上下文窗口更重要。
- Function Calling 将模型决策与真实副作用分开，应用必须承担工具权限、参数校验、幂等和审计责任。
- 记忆应拆分为短期上下文、长期事实和任务状态，并分别处理窗口、持久化、检索与恢复。
- Spring AI 与 LangChain4J 的高低层 API 都体现了同一取舍：高层抽象提升交付速度，低层抽象保留控制能力。
- MCP 将跨服务工具接入规范化，但也将传输可靠性、服务端认证、工具最小暴露和结果审计提升为系统设计问题。

## 关联页面

- [检索增强生成](../concepts/retrieval-augmented-generation.md)
- [RAG 文档预处理](../concepts/rag-document-preprocessing.md)

- [AI 智能体工程总览](../overviews/ai-agent-engineering-map.md)
- [AI 智能体](../concepts/ai-agents.md)
- [上下文工程](../concepts/context-engineering.md)
- [提示缓存](../concepts/prompt-caching.md)
- [AI 编码助手](../concepts/ai-coding-assistants.md)
- [LLM Wiki 方法](../concepts/llm-wiki.md)
- [Spring AI](../concepts/spring-ai.md)
- [Function Calling 与 Tool Calling](../concepts/function-calling.md)
- [LangChain4J](../concepts/langchain4j.md)
- [智能体记忆](../concepts/agent-memory.md)
- [Model Context Protocol](../concepts/model-context-protocol.md)

## 来源

- [RAG 原始资料集](../sources/ai-agent-rag.md)

- [Effective context engineering for AI agents](../sources/ai-effective-context-engineering.md)
- [Effective harnesses for long-running agents](../sources/ai-effective-harnesses-for-long-running-agents.md)
- [工程技术：在智能体优先的世界中利用 Codex](../sources/ai-codex-agent-first-engineering.md)
- [Lessons from building AI coding assistants](../sources/ai-context-retrieval-and-evaluation.md)
- [Toward infinite context for code](../sources/ai-toward-infinite-context-for-code.md)
- [Prompt caching | OpenAI API](../sources/ai-openai-prompt-caching.md)
- [Spring AI 原始资料集](../sources/ai-agent-spring-ai.md)
- [Function Calling 原始资料集](../sources/ai-agent-function-calling.md)
- [LangChain4J 原始资料集](../sources/ai-agent-langchain4j.md)
- [MCP 原始资料集](../sources/ai-agent-mcp.md)

## 更新时间

- 2026-07-04
- 2026-12-12：综合 RAG 证据链路与预处理约束。

## 备注

- 该综合页偏工程判断与结构梳理，不替代具体机制页。
