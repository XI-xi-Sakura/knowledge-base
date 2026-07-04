# 提示缓存

## 摘要

提示缓存是一种通过复用长提示前缀来降低延迟和成本的机制。它特别适合带有稳定系统提示、工具列表、结构化输出和多轮上下文的智能体或编码助手场景。

## 关键要点

- 缓存命中依赖相同前缀，因此静态内容应该前置。
- 工具、图像和结构化输出也会影响缓存键与命中率。
- `prompt_cache_key` 可以帮助把相同类型请求稳定路由到更有利的缓存位置。
- 提示缓存不等于长期记忆，它是性能优化层，而不是知识管理层。

## 关联页面

- [上下文工程](../concepts/context-engineering.md)
- [AI 智能体](../concepts/ai-agents.md)
- [Prompt caching | OpenAI API](../sources/ai-openai-prompt-caching.md)
- [Prompt Caching 101](../sources/ai-prompt-caching-101.md)

## 来源

- [Prompt caching | OpenAI API](../sources/ai-openai-prompt-caching.md)
- [Prompt Caching 101](../sources/ai-prompt-caching-101.md)

## 更新时间

- 2026-07-04

## 备注

- 待确认：后续可补“缓存与上下文压缩/记忆机制的关系”专题页。
