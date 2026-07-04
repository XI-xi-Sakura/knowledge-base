# MySQL

## 摘要

MySQL 是当前知识库中覆盖最完整的数据库主题之一，核心关注点包括 SQL 基础、InnoDB 存储结构、索引、事务隔离、锁机制、日志系统、性能调优以及主从与分库分表架构。

## 关键要点

- 索引是资料中的重点主题，尤其是 B+ 树、联合索引、覆盖索引、回表和索引失效。
- `B+ 树` 相比 `B 树` 更适合 MySQL/InnoDB 的原因，主要集中在更低树高、更少磁盘 I/O，以及对范围查询和顺序扫描更友好。
- 事务主题围绕 ACID、隔离级别、MVCC、快照读/当前读和幻读展开。
- 日志系统重点是 undo log、redo log、binlog 以及两阶段提交的一致性设计。
- 工程实践主题包括 Explain、慢 SQL 排查、主从复制、主从延迟和分库分表。
- 新增学习资料补充了库表操作、数据类型、约束、连接查询、视图、用户管理和客户端连接等基础层内容。
- 多个来源内容高度重叠，可用于交叉校验与补充表述。

## 关联页面

- [XiaolinCoding MySQL 面试题](../sources/xiaolincoding-mysql.md)
- [Lansongxx MySQL 问答](../sources/lansongxx-mysql.md)
- [Personal Computer Learning MySQL 学习资料](../sources/personal-learning-mysql.md)
- [MySQL 为什么使用 B+ 树而不是 B 树](../comparisons/mysql-b-plus-tree-vs-b-tree.md)
- [Redis](redis.md)
- [后端面试核心主题综合](../synthesis/backend-interview-foundations.md)

## 来源

- [XiaolinCoding MySQL 面试题](../sources/xiaolincoding-mysql.md)
- [Lansongxx MySQL 问答](../sources/lansongxx-mysql.md)
- [Personal Computer Learning MySQL 学习资料](../sources/personal-learning-mysql.md)

## 更新时间

- 2026-06-24

## 备注

- 待确认：部分来源对于主从一致性和锁细节的表述需在后续专题化时做精确校对。
