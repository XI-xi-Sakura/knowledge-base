# Redis

## 摘要

Redis 是当前知识库中另一个高密度主题，既包括底层数据结构与线程模型，也覆盖缓存架构、持久化、集群复制、分布式锁和高并发场景问题。

## 关键要点

- 底层结构重点包括 SDS、哈希表、跳表、压缩结构、HyperLogLog 与 GEO。
- 线程模型强调命令执行单线程与 I/O 多线程的分工。
- 持久化包括 AOF、RDB 与混合持久化。
- 工程场景重点包括缓存雪崩、击穿、穿透、热 Key、大 Key 和缓存一致性。
- 分布式协作主题包括分布式锁、主从复制、哨兵和 Cluster。
- 新增学习资料补充了基本命令、五种核心数据类型、部署形态与缓存/分布式锁应用的教学顺序。

## 关联页面

- [XiaolinCoding Redis 面试题](../sources/xiaolincoding-redis.md)
- [Lansongxx Redis 问答](../sources/lansongxx-redis.md)
- [Personal Computer Learning Redis 学习资料](../sources/personal-learning-redis.md)
- [MySQL](mysql.md)
- [Kafka](kafka.md)
- [后端面试核心主题综合](../synthesis/backend-interview-foundations.md)

## 来源

- [XiaolinCoding Redis 面试题](../sources/xiaolincoding-redis.md)
- [Lansongxx Redis 问答](../sources/lansongxx-redis.md)
- [Personal Computer Learning Redis 学习资料](../sources/personal-learning-redis.md)

## 更新时间

- 2026-06-24

## 备注

- 待确认：关于分布式锁可靠性的部分，后续可补充更多工程争议与替代方案。
