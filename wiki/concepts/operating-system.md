# 操作系统

## 摘要

操作系统主题在当前知识库中承担“底层支撑”角色，连接内存管理、进程线程、I/O 模型、系统调用、文件系统与网络编程模型等核心知识；新增 Linux 学习资料后，这一主题的连续性明显增强。

## 关键要点

- 内存管理包括分页、分段、虚拟内存、页表与回收机制。
- 并发执行部分覆盖进程、线程、协程、上下文切换与调度。
- I/O 模型部分涉及阻塞/非阻塞、I/O 多路复用、信号驱动与异步 I/O。
- 新增资料具体补充了 epoll 的水平触发（LT）与边缘触发（ET），以及非阻塞 fd、循环读写和 `EPOLLOUT` 的事件循环约束。
- 新来源补充了 Linux 指令、开发工具、System V IPC、线程同步、线程池与守护进程等教学型内容。
- `XiaolinCoding` 新来源进一步补充了用户态与内核态、中断、缺页中断、死锁和高性能服务器 I/O 模型等高频面试追问。
- 资料中有较多“操作系统如何实现”的视角，适合与 C++、Go、网络一同阅读。

## 关联页面

- [Lansongxx 操作系统问答](../sources/lansongxx-operating-system.md)
- [XiaolinCoding 操作系统面试题](../sources/xiaolincoding-operating-system.md)
- [Personal Computer Learning Linux 操作系统学习资料](../sources/personal-learning-linux-operating-system.md)
- [C++](cpp.md)
- [Golang](golang.md)
- [计算机网络](computer-network.md)
- [epoll 触发模式](epoll-triggering.md)

## 来源

- [Lansongxx 操作系统问答](../sources/lansongxx-operating-system.md)
- [XiaolinCoding 操作系统面试题](../sources/xiaolincoding-operating-system.md)
- [Personal Computer Learning Linux 操作系统学习资料](../sources/personal-learning-linux-operating-system.md)
- [epoll 水平触发与边缘触发资料](../sources/epoll-lt-et.md)

## 更新时间

- 2026-08-08

## 备注

- 待确认：部分底层机制表述可能混合不同平台语境，后续可按 Linux 专题精修。
