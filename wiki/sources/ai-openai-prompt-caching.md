# Prompt caching | OpenAI API

## 摘要

该来源是 OpenAI API 的提示缓存说明文档，介绍缓存命中机制、适用条件、保留策略、`prompt_cache_key` 用法以及优化缓存命中率的实践建议。

## 关键要点

- 提示缓存对长前缀请求自动生效。
- 缓存命中依赖完全相同的前缀，静态内容应前置，动态内容应后置。
- 提供了 `in_memory` 与 `24h` 两类保留策略。
- 适合与示例型来源 [Prompt Caching 101](../sources/ai-prompt-caching-101.md) 结合阅读。

## 关联页面

- [AI 智能体工程资料集](../entities/ai-agent-engineering.md)
- [提示缓存](../concepts/prompt-caching.md)
- [Prompt Caching 101](../sources/ai-prompt-caching-101.md)

## 来源

- 原始文件：[Prompt caching  OpenAI API.md](../../raw/sources/AI/Prompt%20caching%20%20OpenAI%20API.md)

## 更新时间

- 2026-07-04

## 备注

- 该来源偏官方机制说明，适合作为规则基线。
