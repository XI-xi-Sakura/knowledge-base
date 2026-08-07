# epoll 水平触发与边缘触发资料

## 摘要

本来源页整理 epoll 的水平触发（LT）与边缘触发（ET）工作方式、非阻塞文件描述符、循环读写、`accept`、`EPOLLOUT` 和常见实现陷阱。

## 关键要点

- LT 在条件持续满足时重复通知，编程更直观；ET 只在状态变化时通知，要求应用一次处理到 `EAGAIN`。
- ET 模式通常必须配合非阻塞 fd，否则一次系统调用阻塞会拖住事件循环。
- 读事件应循环读取，写事件则只在确实存在待发送数据且 socket 可写时关注，避免忙轮询。
- `accept`、半连接/新连接处理、错误事件和连接关闭都需要纳入事件循环的完整状态机。

## 关联页面

- [epoll 触发模式](../concepts/epoll-triggering.md)
- [操作系统](../concepts/operating-system.md)
- [计算机网络](../concepts/computer-network.md)

## 来源

- [水平触发（LT）vs 边缘触发（ET）](../../raw/sources/%E5%85%AB%E8%82%A1%E6%96%87/%E6%B0%B4%E5%B9%B3%E8%A7%A6%E5%8F%91%EF%BC%88LT%EF%BC%89vs%20%E8%BE%B9%E7%BC%98%E8%A7%A6%E5%8F%91%EF%BC%88ET%EF%BC%89.md)

## 更新时间

- 2026-08-07
