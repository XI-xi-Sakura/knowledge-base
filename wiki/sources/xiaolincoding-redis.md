# XiaolinCoding Redis 面试题

## 摘要

该来源聚焦 Redis 的底层数据结构、线程模型、持久化、淘汰机制、集群复制与高并发场景，适合作为缓存与内存数据库主题的系统复习材料。

## 关键要点

- 数据结构部分重点包括 String、Hash、List、Set、ZSet、跳表、压缩结构与哈希表扩容。
- 线程模型部分强调 Redis 的单线程命令执行与 I/O 多线程演进。
- 持久化部分覆盖 AOF、RDB 及其优缺点。
- 集群部分涵盖主从复制、哨兵、Cluster 分片。
- 场景部分覆盖分布式锁、大 Key、热 Key、缓存一致性、雪崩/击穿/穿透与秒杀。

## 关联页面

- [XiaolinCoding](../entities/xiaolincoding.md)
- [Redis](../concepts/redis.md)
- [缓存与分布式协调](../synthesis/backend-interview-foundations.md)
- [面试知识总览](../overviews/interview-knowledge-map.md)

## 来源

- 原始文件：[Redis面试题.md](../../raw/sources/八股文/XiaolinCoding/Redis面试题.md)

## 更新时间

- 2026-06-22

## 备注

- 该来源对工程场景覆盖较强，适合后续拆出缓存专题页。

