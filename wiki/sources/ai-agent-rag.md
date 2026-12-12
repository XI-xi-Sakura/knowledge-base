# RAG 原始资料集

## 摘要

本组 5 篇教程介绍检索增强生成的用途、离线索引构建、在线检索生成、Spring AI 文档预处理，以及 Naive、Advanced、Modular RAG 的组织方式。

## 关键要点

- 离线链路：读取与清洗文档、分片、Embedding、存储文本和元数据、构建索引。
- 在线链路：处理问题、召回候选片段、可选重排序、构建上下文、生成带来源的回答。
- 混合检索结合关键词与向量召回；重排序进一步筛选候选内容；查询改写和压缩应根据问题类型选择。
- 预处理教程明确以 Spring AI 1.1.0 为示例版本，具体依赖与 API 不作为当前版本保证。

## 适用边界与原文问题

- 原文将向量维度类比为可解释的独立语义标签，仅适合帮助理解；不能据此解释实际 Embedding 的每一个维度。
- “维度越高越好”“不相关必然接近余弦 -1”和“各向量库默认使用余弦”均不作为本库通用结论，具体表现待按模型与索引配置验证。
- 预处理示例先压缩所有空白、再按换行去重，可能失去段落边界；返回新 Document 时未显式保留元数据，不能直接用于要求来源追踪的管线。
- RAG 可提供证据，但召回错误、资料过时或生成失真仍可能导致错误；原文对范式普及度和未来方向的描述属于作者判断，未作独立验证。

## 关联页面

- [检索增强生成](../concepts/retrieval-augmented-generation.md)
- [RAG 文档预处理](../concepts/rag-document-preprocessing.md)
- [上下文工程](../concepts/context-engineering.md)
- [Spring AI](../concepts/spring-ai.md)

## 来源

- [什么是 RAG？](../../raw/sources/AI_AGENT/✅什么是RAG？.md)
- [深入理解 RAG 技术原理：索引构建](../../raw/sources/AI_AGENT/✅深入理解RAG技术原理——索引构建.md)
- [深入理解 RAG 技术原理：检索生成](../../raw/sources/AI_AGENT/✅深入理解RAG技术原理——检索生成.md)
- [文档预处理](../../raw/sources/AI_AGENT/✅文档预处理.md)
- [RAG 的范式演进](../../raw/sources/AI_AGENT/✅RAG的范式演进.md)

## 更新时间

- 2026-12-12
