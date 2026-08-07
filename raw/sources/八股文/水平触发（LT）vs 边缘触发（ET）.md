---
title: "水平触发（LT）vs 边缘触发（ET）"
source: "https://blog.csdn.net/jonas80029735/article/details/151975601?ops_request_misc=&request_id=&biz_id=102&utm_term=%E6%B0%B4%E5%B9%B3%E8%A7%A6%E5%8F%91%E5%92%8C%E8%BE%B9%E7%BC%98%E8%A7%A6%E5%8F%91&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduweb~default-1-151975601.142^v102^pc_search_result_base9&spm=1018.2226.3001.4187"
author:
  - "[[jonas80029735]]"
published: 2025-09-22
created: 2026-07-05
description: "文章浏览阅读1k次，点赞31次，收藏31次。触发模式的核心是“epoll 何时通知应用程序‘fd 就绪’”。我们用“快递代收”这个贴近生活的场景类比，快速建立直观认知：触发模式生活类比（快递代收）技术本质（epoll 事件通知）水平触发（LT）快递柜里有你的快递（fd 就绪），每次你路过快递柜，系统都会提醒你“有快递未取”，直到你取走为止。只要 fd 处于就绪状态（如读缓冲区有数据），每次调用，epoll 都会返回该 fd 的就绪事件，直到数据被处理完。边缘触发（ET）_水平触发和边缘触发"
tags:
  - "LT、ET"
---
在 Linux epoll 编程中，“水平触发（LT）”和“边缘触发（ET）”是两个容易混淆但至关重要的概念——它们决定了 epoll 如何通知“文件描述符（fd）就绪事件”，直接影响程序的性能和稳定性。

很多开发者知道“Nginx 用 ET 模式扛高并发”，却不清楚 LT 和 ET 的本质区别；也有人因误用 ET 模式导致“数据丢失”，或因滥用 LT 模式造成“CPU 飙升”。本文从“生活 类 比”到“代码实战”，再到“面试考点”，帮你彻底理清两者的差异，掌握正确的使用姿势。

### 一、先搞懂：什么是“触发模式”？用生活场景类比

触发模式的核心是“epoll 何时通知应用程序‘fd 就绪’”。我们用“快递代收”这个贴近生活的场景类比，快速建立直观认知：

| 触发模式 | 生活类比（快递代收） | 技术本质（epoll 事件通知） |
| --- | --- | --- |
| 水平触发（LT） | 快递柜里有你的快递（fd 就绪），每次你路过快递柜，系统都会提醒你“有快递未取”，直到你取走为止。 | 只要 fd 处于就绪状态（如读缓冲区有数据），每次调用 `epoll_wait()` ，epoll 都会返回该 fd 的就绪事件，直到数据被处理完。 |
| 边缘触发（ET） | 快递柜里刚放入你的快递（fd 从“未就绪”变为“就绪”）时，系统只提醒你一次“快递已到”；若你没取，后续不会再提醒，除非有新的快递放入（fd 状态再次变化）。 | 仅当 fd 状态从“未就绪”变为“就绪”时， `epoll_wait()` 才返回该 fd 的就绪事件；后续即使 fd 仍处于就绪状态（如还有数据未读），也不会再通知，除非有新数据到达（fd 状态再次变化）。 |

一句话总结： **LT 是“持续提醒”，ET 是“一次提醒”** ——这是两者最核心的区别，记住这个类比，后续原理就好理解了。

### 二、核心原理拆解：从“ 数据处理 流程”看差异

光有类比不够，我们结合“客户端发送数据→服务端处理”的实际流程，拆解 LT 和 ET 的底层逻辑差异（以最常用的“读事件（EPOLLIN）”为例）。

#### 1\. 水平触发（LT）：持续通知，直到数据处理完

LT 是 epoll 的默认触发模式，逻辑简单，容错性高，适合大多数入门场景。

##### （1）处理流程示例（客户端发送 2KB 数据）

1. 客户端发送 2KB 数据到服务端，服务端读缓冲区有数据，fd 从“未就绪”变为“就绪”；
2. 服务端调用 `epoll_wait()` ，epoll 检测到 fd 就绪，返回该 fd 的读事件；
3. 服务端读取 1KB 数据（未读完，缓冲区还剩 1KB），处理这部分数据；
4. 服务端再次调用 `epoll_wait()` ，epoll 发现 fd 仍处于就绪状态（缓冲区有剩余数据），再次返回该 fd 的读事件；
5. 服务端读取剩余 1KB 数据，缓冲区为空，fd 变为“未就绪”；
6. 后续调用 `epoll_wait()` ，epoll 不再返回该 fd 的读事件，直到客户端发送新数据。

##### （2）核心特点

- **容错性高** ：即使一次没处理完数据，epoll 会持续通知，不会丢失数据（比如服务端处理逻辑偶尔卡顿，后续仍能收到提醒）；
- **编程简单** ：无需循环读取数据，读多少处理多少，下次还能收到通知；
- **性能隐患** ：若数据长期未处理（如服务端逻辑阻塞），epoll 会频繁返回就绪事件，占用 CPU 资源（比如一个 fd 有 100KB 数据，每次读 1KB，会通知 100 次）。

#### 2\. 边缘触发（ET）：一次通知，必须一次处理完

ET 是 epoll 的高性能模式，仅在 fd 状态变化时通知一次，适合高并发、 低延迟 场景，但编程复杂度更高。

##### （1）处理流程示例（客户端发送 2KB 数据）

1. 客户端发送 2KB 数据到服务端，fd 从“未就绪”变为“就绪”；
2. 服务端调用 `epoll_wait()` ，epoll 返回该 fd 的读事件（仅这一次通知）；
3. 若服务端只读取 1KB 数据（缓冲区剩 1KB），且未继续读取；
4. 服务端再次调用 `epoll_wait()` ，epoll 不会再返回该 fd 的读事件（fd 状态未再次变化）；
5. 剩余 1KB 数据会一直留在缓冲区，直到客户端发送新数据（fd 状态再次变化），epoll 才会再次通知；
6. 若客户端不再发送新数据，剩余 1KB 数据会永久丢失（这是 ET 模式最容易踩的坑）。

##### （2）核心特点

- **性能高** ：仅通知一次，减少无效的事件触发（比如 100KB 数据仅通知 1 次，而非 100 次），CPU 利用率低；
- **编程复杂** ：必须满足两个条件——① fd 设为非阻塞；② 循环读取数据，直到 `read()` 返回 -1 且 `errno == EAGAIN` （表示缓冲区已空）；
- **数据丢失风险** ：若未一次读完数据，且无新数据到达，剩余数据会丢失（比如忘记循环读，或 fd 是阻塞的）。

### 三、代码实战：LT 与 ET 模式的实现差异

理论不如代码直观，我们用 epoll 分别实现 LT 和 ET 模式的服务端，对比关键差异（重点看“数据读取逻辑”和“fd 状态设置”）。

#### 1\. 水平触发（LT）模式代码（默认，无需额外配置）

LT 模式下，fd 可阻塞可非阻塞（推荐非阻塞，避免单个 fd 阻塞影响其他连接），无需循环读取：

```cobol
#include <sys/epoll.h>

#include <sys/socket.h>

#include <fcntl.h>

#include <stdio.h>

#include <stdlib.h>

#include <string.h>

#include <errno.h>

 

#define MAX_EVENTS 1024  // 最大就绪事件数

#define PORT 8080        // 监听端口

 

// 设置 fd 为非阻塞

void set_nonblocking(int fd) {

    int flags = fcntl(fd, F_GETFL, 0);

    fcntl(fd, F_SETFL, flags | O_NONBLOCK);

}

 

int main() {

    // 1. 创建 epoll 实例

    int epfd = epoll_create(1);  // 参数已忽略，传任意正数即可

    if (epfd == -1) {

        perror("epoll_create error");

        exit(1);

    }

 

    // 2. 创建监听 socket 并绑定端口

    int listen_fd = socket(AF_INET, SOCK_STREAM, 0);

    set_nonblocking(listen_fd);  // 设为非阻塞

    struct sockaddr_in addr;

    addr.sin_family = AF_INET;

    addr.sin_port = htons(PORT);

    addr.sin_addr.s_addr = INADDR_ANY;

    if (bind(listen_fd, (struct sockaddr*)&addr, sizeof(addr)) == -1) {

        perror("bind error");

        exit(1);

    }

    listen(listen_fd, 1024);  // 开始监听，等待队列最大 1024

 

    // 3. 注册 listen_fd 到 epoll，LT 模式（默认，无需加 EPOLLET）

    struct epoll_event ev;

    ev.events = EPOLLIN;        // 监听读事件

    ev.data.fd = listen_fd;     // 绑定 fd 到事件结构体

    if (epoll_ctl(epfd, EPOLL_CTL_ADD, listen_fd, &ev) == -1) {

        perror("epoll_ctl add listen_fd error");

        exit(1);

    }

 

    printf("LT 模式服务端启动，监听端口 %d...\n", PORT);

    struct epoll_event events[MAX_EVENTS];  // 存储就绪事件

    while (1) {

        // 4. 等待就绪事件（阻塞，直到有事件或出错）

        int ready_count = epoll_wait(epfd, events, MAX_EVENTS, -1);

        if (ready_count == -1) {

            perror("epoll_wait error");

            break;

        }

 

        // 5. 遍历处理就绪事件

        for (int i = 0; i < ready_count; i++) {

            int fd = events[i].data.fd;

            // 处理新连接

            if (fd == listen_fd) {

                int client_fd = accept(listen_fd, NULL, NULL);

                if (client_fd == -1) {

                    perror("accept error");

                    continue;

                }

                set_nonblocking(client_fd);  // 客户端 fd 也设为非阻塞

                // 注册客户端 fd 到 epoll，LT 模式

                struct epoll_event client_ev;

                client_ev.events = EPOLLIN;

                client_ev.data.fd = client_fd;

                epoll_ctl(epfd, EPOLL_CTL_ADD, client_fd, &client_ev);

                printf("LT 模式：新客户端连接，fd=%d\n", client_fd);

            }

            // 处理读事件

            else if (events[i].events & EPOLLIN) {

                char buf[1024] = {0};

                // LT 模式：无需循环读，读多少处理多少

                ssize_t len = read(fd, buf, sizeof(buf)-1);

                if (len > 0) {

                    buf[len] = '\0';

                    printf("LT 模式：fd=%d 读取到 %ld 字节：%s\n", fd, len, buf);

                    // 简单回复客户端

                    const char* reply = "LT 模式：已收到你的消息\n";

                    write(fd, reply, strlen(reply));

                }

                // 客户端断开或读错误

                else if (len == 0 || (len == -1 && errno != EAGAIN)) {

                    epoll_ctl(epfd, EPOLL_CTL_DEL, fd, NULL);  // 从 epoll 移除

                    close(fd);

                    printf("LT 模式：客户端 fd=%d 断开连接\n", fd);

                }

            }

        }

    }

 

    // 关闭资源

    close(listen_fd);

    close(epfd);

    return 0;

}
```

#### 2\. 边缘触发（ET）模式代码（需加 EPOLLET 标志）

ET 模式必须满足两个条件： **fd 非阻塞 + 循环读取直到 EAGAIN** ，否则会丢失数据或阻塞线程：

```cobol
#include <sys/epoll.h>

#include <sys/socket.h>

#include <fcntl.h>

#include <stdio.h>

#include <stdlib.h>

#include <string.h>

#include <errno.h>

 

#define MAX_EVENTS 1024

#define PORT 8081  // 与 LT 模式端口错开，避免冲突

 

void set_nonblocking(int fd) {

    int flags = fcntl(fd, F_GETFL, 0);

    fcntl(fd, F_SETFL, flags | O_NONBLOCK);

}

 

int main() {

    int epfd = epoll_create(1);

    if (epfd == -1) {

        perror("epoll_create error");

        exit(1);

    }

 

    int listen_fd = socket(AF_INET, SOCK_STREAM, 0);

    set_nonblocking(listen_fd);  // ET 模式必须非阻塞

    struct sockaddr_in addr;

    addr.sin_family = AF_INET;

    addr.sin_port = htons(PORT);

    addr.sin_addr.s_addr = INADDR_ANY;

    if (bind(listen_fd, (struct sockaddr*)&addr, sizeof(addr)) == -1) {

        perror("bind error");

        exit(1);

    }

    listen(listen_fd, 1024);

 

    // 注册 listen_fd 到 epoll，ET 模式（加 EPOLLET 标志）

    struct epoll_event ev;

    ev.events = EPOLLIN | EPOLLET;  // 读事件 + ET 模式

    ev.data.fd = listen_fd;

    if (epoll_ctl(epfd, EPOLL_CTL_ADD, listen_fd, &ev) == -1) {

        perror("epoll_ctl add listen_fd error");

        exit(1);

    }

 

    printf("ET 模式服务端启动，监听端口 %d...\n", PORT);

    struct epoll_event events[MAX_EVENTS];

    while (1) {

        int ready_count = epoll_wait(epfd, events, MAX_EVENTS, -1);

        if (ready_count == -1) {

            perror("epoll_wait error");

            break;

        }

 

        for (int i = 0; i < ready_count; i++) {

            int fd = events[i].data.fd;

            // 处理新连接：ET 模式需循环 accept，避免漏接

            if (fd == listen_fd) {

                while (1) {

                    int client_fd = accept(listen_fd, NULL, NULL);

                    if (client_fd == -1) {

                        // EAGAIN 表示没有更多连接，退出循环

                        if (errno == EAGAIN || errno == EWOULDBLOCK) {

                            break;

                        }

                        perror("accept error");

                        break;

                    }

                    set_nonblocking(client_fd);  // 必须非阻塞

                    // 注册客户端 fd 到 epoll，ET 模式

                    struct epoll_event client_ev;

                    client_ev.events = EPOLLIN | EPOLLET;

                    client_ev.data.fd = client_fd;

                    epoll_ctl(epfd, EPOLL_CTL_ADD, client_fd, &client_ev);

                    printf("ET 模式：新客户端连接，fd=%d\n", client_fd);

                }

            }

            // 处理读事件：ET 模式必须循环读

            else if (events[i].events & EPOLLIN) {

                char buf[1024] = {0};

                ssize_t len;

                // 循环读取，直到缓冲区为空（read 返回 -1 且 errno=EAGAIN）

                while ((len = read(fd, buf, sizeof(buf)-1)) > 0) {

                    buf[len] = '\0';

                    printf("ET 模式：fd=%d 读取到 %ld 字节：%s\n", fd, len, buf);

                    // 简单回复

                    const char* reply = "ET 模式：已收到你的消息\n";

                    write(fd, reply, strlen(reply));

                    memset(buf, 0, sizeof(buf));  // 清空缓冲区

                }

                // 检查退出循环的原因

                if (len == -1) {

                    // 只有 EAGAIN 是正常的（缓冲区空），其他是错误

                    if (errno != EAGAIN && errno != EWOULDBLOCK) {

                        epoll_ctl(epfd, EPOLL_CTL_DEL, fd, NULL);

                        close(fd);

                        printf("ET 模式：客户端 fd=%d 错误断开\n", fd);

                    }

                }

                // 客户端主动断开（read 返回 0）

                else if (len == 0) {

                    epoll_ctl(epfd, EPOLL_CTL_DEL, fd, NULL);

                    close(fd);

                    printf("ET 模式：客户端 fd=%d 主动断开\n", fd);

                }

            }

        }

    }

 

    close(listen_fd);

    close(epfd);

    return 0;

}
```

#### 代码层面关键差异总结

| 对比点 | 水平触发（LT） | 边缘触发（ET） |
| --- | --- | --- |
| 注册标志 | 无需加 `EPOLLET` （默认） | 必须加 `EPOLLET` 标志 |
| fd 状态 | 可阻塞可非阻塞（推荐非阻塞） | **必须非阻塞** （否则会阻塞在 `read()` ） |
| 数据读取逻辑 | 无需循环，读多少处理多少 | **必须循环读** ，直到 `read()` 返回 -1 且 `errno=EAGAIN` |
| 新连接处理（accept） | 无需循环，一次 `accept()` 即可 | 需循环 `accept()` ，避免漏接连接 |
| 写事件处理（EPOLLOUT） | 注册后持续触发（需手动取消） | 仅状态变化时触发（如缓冲区从满→空） |

#### 补充：写事件（EPOLLOUT）处理差异

很多开发者只关注读事件，却忽略写事件的触发逻辑差异，这也是实战中常见的坑：

##### （1）LT 模式写事件

- **触发逻辑** ：只要 fd 可写（发送缓冲区未满），注册 EPOLLOUT 后会持续触发；
- **问题** ：若不及时取消注册，会导致 `epoll_wait()` 频繁返回写事件，CPU 飙升；
- **正确做法** ：仅在需要发送数据时注册 EPOLLOUT，发送完成后立即通过 `epoll_ctl(MOD)` 取消写事件监听：
```cobol
// LT 模式写事件处理示例

void handle_write_lt(int epfd, int fd, const char* data) {

    // 1. 注册写事件

    struct epoll_event ev;

    ev.events = EPOLLIN | EPOLLOUT; // 保留读事件，增加写事件

    ev.data.fd = fd;

    epoll_ctl(epfd, EPOLL_CTL_MOD, fd, &ev);

 

    // 2. 发送数据

    ssize_t len = write(fd, data, strlen(data));

    if (len > 0) {

        printf("LT 模式：发送 %ld 字节数据\n", len);

        // 3. 发送完成，取消写事件监听

        ev.events = EPOLLIN; // 仅保留读事件

        epoll_ctl(epfd, EPOLL_CTL_MOD, fd, &ev);

    }

}
```

##### （2）ET 模式写事件

- **触发逻辑** ：仅当 fd 从“不可写”变为“可写”时触发一次（如发送缓冲区从满→空）；
- **适用场景** ：大文件传输（需持续监测缓冲区状态）；
- **注意** ：若发送数据量超过缓冲区大小，需在写事件触发时继续发送，直到数据发完：
```cobol
// ET 模式写事件处理示例（需结合非阻塞 fd）

void handle_write_et(int epfd, int fd, char* data, int data_len) {

    // 1. 注册写事件

    struct epoll_event ev;

    ev.events = EPOLLIN | EPOLLOUT | EPOLLET;

    ev.data.fd = fd;

    epoll_ctl(epfd, EPOLL_CTL_MOD, fd, &ev);

 

    // 2. 循环发送数据（非阻塞）

    int sent = 0;

    while (sent < data_len) {

        ssize_t len = write(fd, data + sent, data_len - sent);

        if (len > 0) {

            sent += len;

            printf("ET 模式：已发送 %d 字节，剩余 %d 字节\n", sent, data_len - sent);

        } else if (len == -1) {

            if (errno == EAGAIN || errno == EWOULDBLOCK) {

                // 缓冲区满，等待下次写事件触发

                printf("ET 模式：缓冲区满，等待下次触发\n");

                break;

            }

            perror("write error");

            break;

        }

    }

 

    // 3. 数据发完，取消写事件

    if (sent == data_len) {

        ev.events = EPOLLIN | EPOLLET; // 仅保留读事件

        epoll_ctl(epfd, EPOLL_CTL_MOD, fd, &ev);

    }

}
```

### 四、实战避坑指南：这些错误90%的人都会犯

#### 1\. 坑1：ET 模式用阻塞 fd，导致线程永久阻塞

**现象** ：ET 模式下， `read()` 读取部分数据后，因无新数据到达， `read()` 阻塞在 fd 上，线程无法处理其他连接；  
**原因** ：ET 模式仅通知一次，阻塞 fd 会导致 `read()` / `write()` 在无数据时卡住；  
**解决方案** ：所有注册到 ET 模式的 fd 必须设为非阻塞（通过 `fcntl` 设置 `O_NONBLOCK` ）。

#### 2\. 坑2：ET 模式未循环读，导致数据丢失

**现象** ：客户端发送 2KB 数据，服务端仅读 1KB 后退出，剩余 1KB 数据永久丢失；  
**原因** ：ET 模式仅通知一次，未循环读会导致缓冲区剩余数据无法被处理；  
**解决方案** ：读数据时必须循环调用 `read()` ，直到返回 -1 且 `errno == EAGAIN` （表示缓冲区已空）。

#### 3\. 坑3：LT 模式写事件未取消，导致 CPU 飙升

**现象** ：注册 EPOLLOUT 后， `epoll_wait()` 每秒返回 thousands 次写事件，CPU 利用率达 100%；  
**原因** ：LT 模式下，只要 fd 可写就会持续触发写事件；  
**解决方案** ：仅在需要发送数据时注册 EPOLLOUT，发送完成后立即通过 `epoll_ctl(MOD)` 取消写事件监听。

#### 4\. 坑4：ET 模式漏处理新连接（未循环 accept）

**现象** ：高并发场景下，部分客户端连接失败，服务端未打印新连接日志；  
**原因** ：ET 模式下， `listen_fd` 触发一次 EPOLLIN 可能对应多个新连接，仅调用一次 `accept()` 会漏接；  
**解决方案** ：处理新连接时循环调用 `accept()` ，直到返回 -1 且 `errno == EAGAIN` 。

### 五、框架应用案例：主流框架如何选择 LT/ET？

#### 1\. Nginx：默认 ET 模式，极致性能

- **选择原因** ：Nginx 作为反向代理，需支撑百万级并发连接，ET 模式减少事件触发次数，降低 CPU 开销；
- **优化细节** ：
- - 所有 fd 设为非阻塞；
		- 读/写事件均用循环处理，避免数据丢失；
		- 通过“事件池”复用 `epoll_event` 结构体，减少内存分配。

#### 2\. Redis ：LT 模式为主，平衡性能与复杂度

- **选择原因** ：Redis 单线程处理命令，LT 模式编程简单，可减少“数据丢失”风险；
- **特殊场景** ：Redis 6.0+ 引入的 IO 线程（多线程处理网络 IO），在高并发场景下会切换为 ET 模式，提升吞吐量。

#### 3\. Netty：可配置 LT/ET，默认 LT 模式

- **选择原因** ：Netty 面向通用场景，LT 模式降低开发门槛，避免新手因 ET 模式踩坑；
- **ET 模式支持** ：通过 `EpollChannelOption.EPOLL_MODE` 可配置为 ET 模式，适合高并发场景（如直播弹幕）。

### 六、面试真题解析：高频问题与参考答案

#### 1\. 真题1：为什么 Nginx 选择 ET 模式，而 Redis 选择 LT 模式？

**参考答案** ：

- Nginx 选 ET 模式：Nginx 作为反向代理，核心需求是“支撑百万级并发”，ET 模式减少事件触发次数，降低 CPU 开销，且 Nginx 底层代码成熟，能规避 ET 模式的复杂度；
- Redis 选 LT 模式：Redis 核心是“单线程处理命令”，LT 模式编程简单，可减少“数据丢失”风险，且 Redis 瓶颈多在“命令执行”（如复杂计算），而非网络 IO，LT 模式的性能损耗可接受。

#### 2\. 真题2：ET 模式下，read() 返回 0 表示什么？该如何处理？

**参考答案** ：

- `read()` 返回 0 表示客户端主动关闭连接（发送 FIN 报文）；
- 处理步骤：
1. 1. 通过 `epoll_ctl(DEL)` 从 epoll 实例中移除该 fd；
		2. 调用 `close()` 关闭 fd，释放文件描述符资源；
		3. 清理该连接相关的业务数据（如用户会话）。

#### 3\. 真题3：LT 和 ET 模式能否同时使用？

**参考答案** ：

- 可以。同一 epoll 实例中，不同 fd 可分别配置 LT/ET 模式（通过 `epoll_ctl` 注册时是否加 `EPOLLET` 标志）；
- 适用场景：例如服务端对“普通客户端”用 LT 模式（降低复杂度），对“高并发客户端”（如其他服务）用 ET 模式（提升性能）。

### 七、总结：如何选择 LT/ET 模式？

选择的核心是“业务需求”与“开发成本”的平衡：

| 场景类型            | 推荐模式  | 选择理由                          |
| --------------- | ----- | ----------------------------- |
| 高并发、低延迟（如网关、直播） | ET 模式 | 减少事件触发次数，降低 CPU 开销，支撑海量连接     |
|                 | LT 模式 | 编程简单，容错性高，减少数据丢失风险，开发成本低      |
| 新手开发、快速迭代       | LT 模式 | 降低学习成本，避免因 ET 模式的复杂度导致线上 bug  |
| 大文件传输、写密集场景     | ET 模式 | 仅在缓冲区状态变化时触发写事件，减少无效通知，提升传输效率 |

最后记住：没有“绝对更好”的模式，只有“更适合”的场景。理解两种模式的本质差异，结合业务需求选择，才能写出高性能、高稳定的 epoll 程序。