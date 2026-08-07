# RabbitMQ 面试资料

## 摘要

本来源页整理一组 RabbitMQ 面试问答，覆盖 AMQP 基础、交换机与路由、可靠投递、确认机制、顺序与重复消费、死信、延迟、优先级、集群和高并发。

## 关键要点

- RabbitMQ 通过生产者、交换机、绑定、队列和消费者实现消息路由与异步解耦。
- 可靠性需要分别处理生产端确认、Broker 持久化、消费端确认、失败重试和死信，不能用单一开关概括。
- “不重复消费”通常要靠业务幂等实现；消息系统更常见的工程目标是至少一次投递。
- 顺序、吞吐、延迟和高可用之间存在取舍，应按业务键、分区/队列模型和消费并发设计。

## 关联页面

- [RabbitMQ](../concepts/rabbitmq.md)
- [Kafka](../concepts/kafka.md)
- [微服务](../concepts/microservices.md)
- [后端面试核心主题综合](../synthesis/backend-interview-foundations.md)

## 来源

- [25 道 RabbitMQ 面试题含答案（很全）](../../raw/sources/%E5%85%AB%E8%82%A1%E6%96%87/25%E9%81%93RabbitMQ%E9%9D%A2%E8%AF%95%E9%A2%98%E5%90%AB%E7%AD%94%E6%A1%88%EF%BC%88%E5%BE%88%E5%85%A8%EF%BC%89.md)

## 更新时间

- 2026-08-07
