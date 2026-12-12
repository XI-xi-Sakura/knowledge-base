# Index

## Entities

- [AI 智能体工程资料集](wiki/entities/ai-agent-engineering.md) - 聚合智能体、上下文工程、提示缓存与编码助手相关资料的来源入口。
- [XiaolinCoding](wiki/entities/xiaolincoding.md) - 已导入的 `XiaolinCoding` 技术面试资料来源集合。
- [Lansongxx](wiki/entities/lansongxx.md) - 已导入的 `Lansongxx` 技术面试资料来源集合。
- [Personal Computer Learning](wiki/entities/personal-computer-learning.md) - 按专题目录组织的系统化编程学习资料集合。
- [DDD](wiki/entities/ddd.md) - 领域驱动设计与微服务拆分相关资料集合。

## Concepts

- [检索增强生成](wiki/concepts/retrieval-augmented-generation.md) - 整理离线索引、在线检索生成与 RAG 范式边界。
- [RAG 文档预处理](wiki/concepts/rag-document-preprocessing.md) - 统一文档读取、结构保留、清洗与元数据追溯。

- [Model Context Protocol](wiki/concepts/model-context-protocol.md) - 将外部工具与上下文能力以标准协议接入 AI 应用的主题页。

- [Spring AI](wiki/concepts/spring-ai.md) - Spring 生态中的模型调用、提示词、记忆、流式输出与工具调用框架。
- [Function Calling 与 Tool Calling](wiki/concepts/function-calling.md) - 模型选择工具、应用执行工具以及安全和幂等边界的主题页。
- [LangChain4J](wiki/concepts/langchain4j.md) - Java 生态中的大模型低层/高层 API、服务代理与记忆能力。
- [智能体记忆](wiki/concepts/agent-memory.md) - 短期上下文、长期事实和任务状态的建模与持久化原则。
- [RabbitMQ](wiki/concepts/rabbitmq.md) - 消息路由、可靠投递、消费幂等、顺序和死信机制主题页。
- [epoll 触发模式](wiki/concepts/epoll-triggering.md) - 水平触发、边缘触发与非阻塞事件循环的主题页。

- [AI 智能体](wiki/concepts/ai-agents.md) - 聚焦工具使用、边界设定、长任务推进与代理式编码工作流的主题页。
- [上下文工程](wiki/concepts/context-engineering.md) - 围绕上下文组织、检索、压缩与记忆机制的主题页。
- [提示缓存](wiki/concepts/prompt-caching.md) - 总结长提示前缀复用、命中条件与成本优化策略的主题页。
- [AI 编码助手](wiki/concepts/ai-coding-assistants.md) - 聚焦编码助手中的检索、排序、长上下文与 agentic chat 的主题页。
- [LLM Wiki 方法](wiki/concepts/llm-wiki.md) - 说明如何让 LLM 持续维护原始资料之上的增量式维基。
- [MySQL](wiki/concepts/mysql.md) - 数据库索引、事务、锁、日志与主从架构的核心主题页。
- [Redis](wiki/concepts/redis.md) - 缓存、数据结构、持久化、集群与高并发场景的核心主题页。
- [Python](wiki/concepts/python.md) - Python 基础语法、常见容器、文件、类与继承的起始主题页。
- [领域驱动设计](wiki/concepts/domain-driven-design.md) - 领域边界、限界上下文、实体、值对象与聚合的主题页。
- [计算机网络](wiki/concepts/computer-network.md) - TCP、HTTP、TLS、QUIC 与网络排障主题页。
- [操作系统](wiki/concepts/operating-system.md) - 内存、进程线程、I/O 模型与系统调用主题页。
- [C++](wiki/concepts/cpp.md) - C++ 语言基础、面向对象、模板与现代特性的主题页。
- [Golang](wiki/concepts/golang.md) - Go 并发模型、运行时、容器与同步原语主题页。
- [Kafka](wiki/concepts/kafka.md) - 消息队列架构、可靠性与高吞吐设计主题页。
- [微服务](wiki/concepts/microservices.md) - 服务治理、限流、熔断与稳定性设计主题页。
- [设计模式](wiki/concepts/design-patterns.md) - 创建型与结构型模式的起始主题页。
- [算法与数据结构](wiki/concepts/algorithms-and-data-structures.md) - 覆盖线性结构、树、图、跳表与缓存结构的基础主题页。
- [系统设计场景题](wiki/concepts/system-design-scenarios.md) - 将算法、缓存、消息队列与架构知识组合使用的场景题主题页。

## Sources

- [RAG 原始资料集](wiki/sources/ai-agent-rag.md) - 完整汇总 5 篇 RAG 与文档预处理教程，并标注原文问题。
- [AI 演示文稿工作流资料](wiki/sources/ai-presentation-workflows.md) - 保存 10 个工具的未核验资料快照与适用边界。

- [MCP 原始资料集](wiki/sources/ai-agent-mcp.md) - 汇总 MCP 协议、传输、重连、认证、工具过滤和 Spring AI 集成资料。

- [Spring AI 原始资料集](wiki/sources/ai-agent-spring-ai.md) - 汇总 Spring AI 核心抽象、流式输出、结构化输出、记忆与版本演进资料。
- [Function Calling 原始资料集](wiki/sources/ai-agent-function-calling.md) - 汇总 Function/Tool Calling 流程、工具设计与 Spring AI 实战资料。
- [LangChain4J 原始资料集](wiki/sources/ai-agent-langchain4j.md) - 汇总 LangChain4J 高低层 API、持久化记忆和 `@AIService` 原理资料。
- [RabbitMQ 面试资料](wiki/sources/rabbitmq-interview-questions.md) - 覆盖 RabbitMQ 基础、可靠性、顺序、死信、延迟和集群的面试资料。
- [epoll 水平触发与边缘触发资料](wiki/sources/epoll-lt-et.md) - 说明 LT/ET、非阻塞 fd 和事件循环实现要点。

- [工程技术：在智能体优先的世界中利用 Codex](wiki/sources/ai-codex-agent-first-engineering.md) - 讨论在“人类掌舵、智能体执行”模式下如何重构工程环境的来源页。
- [Effective context engineering for AI agents](wiki/sources/ai-effective-context-engineering.md) - 系统说明上下文工程如何替代单纯提示工程成为智能体核心能力的来源页。
- [Effective harnesses for long-running agents](wiki/sources/ai-effective-harnesses-for-long-running-agents.md) - 讨论长任务智能体如何靠初始化、进度文件和增量推进跨上下文工作的来源页。
- [How to write a great agents.md](wiki/sources/ai-how-to-write-a-great-agents-md.md) - 总结高质量 `agents.md` 文件应包含角色、命令、边界与项目知识的来源页。
- [Prompt caching | OpenAI API](wiki/sources/ai-openai-prompt-caching.md) - OpenAI Prompt Caching 的机制说明来源页。
- [Prompt Caching 101](wiki/sources/ai-prompt-caching-101.md) - 用工具、多轮对话和图像示例解释 Prompt Caching 的实践来源页。
- [Lessons from building AI coding assistants](wiki/sources/ai-context-retrieval-and-evaluation.md) - 讨论编码助手中上下文检索、排序与评估的来源页。
- [Toward infinite context for code](wiki/sources/ai-toward-infinite-context-for-code.md) - 讨论长上下文模型在代码问答中的收益与边界的来源页。
- [Agentic chat - think twice, answer once](wiki/sources/ai-agentic-chat.md) - 展示聊天式编码助手如何在回答前主动收集与筛选上下文的来源页。
- [Claude Code 最佳实践](wiki/sources/ai-claude-code-best-practices.md) - 总结 Claude Code 代理式编码工作流的实践来源页。
- [LLM Wiki](wiki/sources/llm-wiki.md) - 一份说明如何由 LLM 持续维护个人知识库的方法来源页。
- [XiaolinCoding 计算机网络面试题](wiki/sources/xiaolincoding-computer-network.md) - 一份覆盖 HTTP、HTTPS、DNS、TCP 与网络排障的计算机网络面试资料。
- [XiaolinCoding 操作系统面试题](wiki/sources/xiaolincoding-operating-system.md) - 一份覆盖进程线程、内存管理、死锁、中断与 I/O 模型的操作系统面试资料。
- [XiaolinCoding MySQL 面试题](wiki/sources/xiaolincoding-mysql.md) - 一份覆盖 SQL、索引、事务、日志与架构的 MySQL 面试资料。
- [XiaolinCoding Redis 面试题](wiki/sources/xiaolincoding-redis.md) - 一份覆盖 Redis 底层结构、缓存场景与集群的面试资料。
- [XiaolinCoding C++ 面试题](wiki/sources/xiaolincoding-cpp.md) - 一份覆盖 C++ 基础、OO、STL 与内存管理的大型问答资料。
- [DDD 领域驱动设计详解：战略战术与实战应用](wiki/sources/ddd-strategy-tactics.md) - 一份从战略与战术两层讲解 DDD 的方法论来源页。
- [DDD 领域驱动设计（DDD）详解：微服务拆分神器](wiki/sources/ddd-microservices-splitting.md) - 一份偏微服务拆分实践的 DDD 来源页。
- [Lansongxx MySQL 问答](wiki/sources/lansongxx-mysql.md) - 对 MySQL 核心主题的简洁型补充来源。
- [Lansongxx Redis 问答](wiki/sources/lansongxx-redis.md) - 对 Redis 基础、持久化、集群与缓存场景的补充来源。
- [Lansongxx 计算机网络问答](wiki/sources/lansongxx-computer-network.md) - 覆盖 TCP、HTTP、TLS、QUIC 等网络主题的来源页。
- [Lansongxx 操作系统问答](wiki/sources/lansongxx-operating-system.md) - 覆盖内存、进程线程、I/O 与文件系统的来源页。
- [Lansongxx Golang 问答](wiki/sources/lansongxx-golang.md) - 覆盖 Go 并发、GC、map、channel 与运行时的来源页。
- [Lansongxx Kafka 问答](wiki/sources/lansongxx-kafka.md) - 覆盖 Kafka 架构、高可用与可靠性的来源页。
- [Lansongxx 微服务问答](wiki/sources/lansongxx-microservices.md) - 覆盖 RPC、限流、熔断与稳定性设计的来源页。
- [Lansongxx 设计模式问答](wiki/sources/lansongxx-design-patterns.md) - 当前以创建型模式为主的设计模式来源页。
- [Lansongxx 算法与数据结构问答](wiki/sources/lansongxx-algorithms-and-data-structures.md) - 当前以排序算法为主的简要来源页。
- [Lansongxx 场景题](wiki/sources/lansongxx-scenarios.md) - 覆盖系统设计与海量数据处理问题的来源页。
- [Lansongxx MongoDB 问答](wiki/sources/lansongxx-mongodb.md) - 当前仅有占位信息的 MongoDB 来源页。
- [Personal Computer Learning C++ 学习资料](wiki/sources/personal-learning-cpp.md) - 以类对象、模板、继承、多态与 C++11 特性为主的系统化学习资料。
- [Personal Computer Learning 算法与数据结构学习资料](wiki/sources/personal-learning-algorithms-and-data-structures.md) - 覆盖线性结构、树、图、跳表与 LRU 的完整基础资料。
- [Personal Computer Learning Linux 网络学习资料](wiki/sources/personal-learning-linux-network-system.md) - 覆盖 Socket、HTTP/HTTPS、TCP/UDP、NAT 与多路复用的 Linux 网络资料。
- [Personal Computer Learning Linux 操作系统学习资料](wiki/sources/personal-learning-linux-operating-system.md) - 覆盖进程、线程、IPC、锁与文件系统的 Linux 操作系统资料。
- [Personal Computer Learning MySQL 学习资料](wiki/sources/personal-learning-mysql.md) - 覆盖库表操作、SQL、索引、事务与用户管理的 MySQL 学习资料。
- [Personal Computer Learning Python 学习资料](wiki/sources/personal-learning-python.md) - 覆盖 Python 基础语法、容器、文件、库、类与继承的系统资料。
- [Personal Computer Learning Redis 学习资料](wiki/sources/personal-learning-redis.md) - 覆盖 Redis 数据类型、持久化、部署与应用场景的学习资料。

## Comparisons

- [AI 演示文稿工作流比较](wiki/comparisons/ai-presentation-workflows.md) - 按交付格式、可编辑性与运行方式比较工作流。

- [MySQL 为什么使用 B+ 树而不是 B 树](wiki/comparisons/mysql-b-plus-tree-vs-b-tree.md) - 从磁盘 I/O、树高和范围查询角度解释 InnoDB 选择 B+ 树的工程原因。

## Overviews

- [AI 智能体工程总览](wiki/overviews/ai-agent-engineering-map.md) - 从智能体、上下文工程、提示缓存和编码助手四条主线导航当前 AI 资料。
- [知识库结构总览](wiki/overviews/knowledge-base-architecture.md) - 从仓库三层结构与维护流程理解当前知识库的组织方式。
- [面试知识总览](wiki/overviews/interview-knowledge-map.md) - 从来源、主题与学习类型两个维度导航当前已导入内容。

## Synthesis

- [AI 智能体系统综合](wiki/synthesis/ai-agent-systems.md) - 提炼当前 AI 资料中的共同工程主线与系统设计判断。
- [后端面试核心主题综合](wiki/synthesis/backend-interview-foundations.md) - 提炼当前导入资料的主线结构、来源互补关系与知识演化方向。
