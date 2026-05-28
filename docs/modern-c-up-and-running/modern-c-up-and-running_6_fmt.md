# 6. 网络

## 6.1 概述

网络编程带来的挑战远不止另一个 API 的细节。网络可能很脆弱，因为连接可能因难以确定的原因而中断。由于网络负载，性能可能会有很大差异。程序必须足够健壮以处理此类问题，并预见该领域带来的许多其他问题。通常，调试网络应用程序比调试仅涉及单台机器的应用程序更困难。鉴于网络编程的挑战，其支持的库函数看起来微妙、复杂甚至令人不知所措也就不足为奇了。本章使用相对简短但实际的示例来说明这些挑战以及应对它们的合理方法。在介绍几个入门要点之后，讨论将转向一系列代码示例。

**表 6-1 基本协议栈**

| 缩写 | 含义 | 说明 |
| --- | --- | --- |
| HTTP | 超文本传输协议 | Web 服务器及其客户端 |
| TCP | 传输控制协议 | 面向连接，可靠 |
| UDP | 用户数据报协议 | 无连接，尽力而为 |
| IP | 网际协议 | 寻址：符号和数字 |

表 6-1 列出了后续示例中感兴趣的协议。表中所示的*协议栈*底层是 IP，顶层是 HTTP：IP 处理网络寻址，HTTP 管理 Web 服务器与其客户端之间的对话。HTTP 协议位于 TCP 之上，TCP 是*面向连接*的：该协议在传输任何数据之前会在端点之间建立连接。这种*面向连接*的特性与 UDP 的*尽力而为*特性形成对比。在 UDP 下，发送方向接收方发送*数据报*，但接收方不会自动确认已收到传输的数据包。此外，如果数据报丢失，也不会向发送方发送错误信息。TCP 在底层 UDP 层之上增加了错误报告、确认和其他服务。而 HTTP 则专门化了从 TCP 继承的特性。在基于 Web 的交互式应用程序中非常流行的*WebSocket* 协议也构建在 TCP 之上，并且其开销比 HTTP 更小。

套接字 API 具有反映表 6-1 中不同协议层的设置。每个协议都支持一定程度的配置，这是通过实用函数和标志的组合来完成的。简而言之，套接字 API 必然很复杂，因为底层的协议栈就是如此。

套接字 API 中暴露的库函数随着时间的推移已经被微调、重写，甚至废弃。同样，这也是意料之中的：协议本身已经发生了变化。例如，IP 协议有 IPv4 和 IPv6 等版本。从 IPv4 迁移到 IPv6 是一个重大变化，因为互联网地址从 32 位变为 128 位。代码示例将解决这个版本问题。

## 6.2 一个 Web 客户端

第一个代码示例是一个 Web 客户端，为方便起见，它被分为两个源文件。文件`web_client.c`包含高级应用逻辑：连接 Web 服务器、发送请求并打印响应。文件`get_connection.c`包含底层网络细节，例如确定与服务器的连接类型（UDP 或 TCP）、`read`操作在超时前应等待响应的时间等。（下一个边栏描述了用于将文件编译为可执行文件的`Makefile`。）

```c
#include   /* 底层 I/O */
#include 
#include 
#include   /* exit */
#include 
#define BuffSize   2048  /* 字节 */
extern int get_connection(const char*, const char*);                                           /* 声明 */
void main() {
const char* host = "www.google.com";    /* 符号 IP 地址 */
const char* port = "80";                /* HTTP 连接的标准端口 */
const char* request = "GET / HTTP/1.1\nHost: www.google.com\r\n\r\n";
ssize_t count;
char buffer[BuffSize];
/* 连接 */
int sock_fd = get_connection(host, port);
if (sock_fd < 0) {
fprintf(stderr, "无法连接\n");
exit(-1);
}
/* 发送请求 */
if (write(sock_fd, request, strlen(request)) < 0) {
fprintf(stderr, "无法写入请求\n");
exit(-1);
}
/* 获取并写入响应 */
unsigned read_count = 0, total_bytes = 0;
memset(buffer, 0, BuffSize); /* 清空读取缓冲区 */
while (1) {
count = read(sock_fd, buffer, sizeof(buffer));
if (EWOULDBLOCK == errno || 0 == count) break; /* 超时时的 EWOULDBLOCK */
if (-1 == count) continue;  /* 非致命错误时继续 */
write(1, buffer, count);
read_count++; total_bytes += count;
}
close(sock_fd);
fprintf(stderr, "\n\n 共读取%u 字节，分%u 次独立读取。\n", total_bytes, read_count);
}
```

**清单 6-1 一个基本的 Web 客户端**

文件`web_client.c`（见清单 6-1）是`webclient`程序的两个源文件之一，它使用熟悉的`read`和`write`函数与 Web 服务器（本例中为 Google HTTP 服务器）通信。套接字就像本地磁盘上的文件一样，使用文件描述符作为其标识符。除了`read`和`write`函数外，套接字 API 还提供`send`和`recv`函数，它们接受四个参数，而`read`和`write`只有三个参数。在这两个函数中，第四个参数允许通过多种标志进行配置。

`webclient`程序初始化了两个字符串`host`和`port`，分别指定 Google 服务器的符号 IP 地址和端口号：`www.google.com`和 80。端口号 80 是 HTTP 连接的默认端口，就像 443 是 HTTPS 连接的默认端口一样。除了符号 IP 地址，程序也可以使用 IPv4 的*点分十进制*地址`216.58.192.132`，其四个部分各占 8 位。IP 地址和端口号作为参数传递给`get_connection`函数，该函数返回套接字的文件描述符（成功）或-1（失败）。如果失败，`webclient`程序会在输出错误信息后退出。

**什么是 Makefile？**

`webclient`程序由两个源文件组成。将多个文件编译成可执行文件可能很繁琐。`make`实用程序（大多数类 Unix 系统以及通过 Cygwin 均可使用）可以自动化此过程。以下是一个极简的`Makefile`（文件名为`Makefile`），`make`实用程序默认会读取它：

```makefile
webclient: web_client.c get_connection.c
    gcc -o webclient web_client.c get_connection.c
```

第一行列出了目标（`webclient`）及其依赖项，以冒号作为分隔符。依赖项包括两个源文件，顺序不限。第二行以一个*单个*制表符*字符*开头，而不是空格。这一行是要执行的命令，本例中是一个常见的`gcc`命令。在命令行中调用`make`实用程序：

```bash
% make     ## 读取 Makefile，按照指令执行
```

网络上可以找到更复杂的 Makefile 示例。

`webclient`程序还有第三个字符串字面量，用于保存请求。以更易读的形式表示，该请求为：

```
GET / HTTP/1.1          ## 起始行：动词（GET），名词（URI /），HTTP 版本（1.1）
Host: www.google.com    ## HTTP 1.1 中必需的头部元素
```

第一行是 HTTP 的*起始行*，包含名为`GET`的 HTTP*方法*（*动词*）：GET 请求是一个*读取*请求，而 POST 请求是一个*创建*请求（例如，提交的订单表单是创建订单的请求）。起始行之后是任意数量的*头部元素*，简称*头部*。这些是键/值对，以冒号作为分隔符。在 HTTP 1.1 下，`host`头部是必需的，它指定了请求发送到的设备地址；但通常会有六七个左右的头部。头部部分以两个回车/换行组合结束。（两个换行符通常也能工作。）GET 请求没有 HTTP*正文*，因此如上所示即完整。在起始行中，URI（统一资源标识符）是单个斜杠，Web 服务器通常将其解释为*主页*的标识符。因此，实际上，起始行和`host`头部构成了对 Google 主页的*读取*请求。

`write`函数以套接字的描述符作为第一个参数，用于向服务器发送请求。与网络编程中的惯例一样，需要进行错误检查：`write`可能因多种原因失败；如果失败，则没有继续的必要。接下来是一个循环，用于读取服务器的响应。由于对客户端与 Web 服务器连接的更深入分析会揭示一些微妙的问题，因此需要考虑这些细节。

Web 服务器通常保持客户端连接`活跃`，以便重复的请求/响应对可以使用原始连接。其动机当然是效率。此外，Web 服务器可能会对其响应进行`分块`，即将请求的文档（本例中为 Google 的 HTML 主页）分成多个部分，并分别传输每个部分。`webclient`程序有一个约 2KB（`千字节`）的`读取`缓冲区。在一次示例运行中，程序输出了以下报告：

```
共读取 48431 字节，分 34 次独立读取。
```

Google 主页是一个相当大的 48K 字节，这些数据通过 34 次独立的`读取`操作获取。来自不同`读取`操作的数据块大小各不相同。

在服务器响应之间应允许多少时间？这是一个没有明确答案的问题。无论答案如何，套接字 API 都支持阻塞`读取`操作的`超时`，此处正是使用了这一功能。回顾一下，在读取 Google 响应的`while`循环中有三行关键代码：

```
count = read(sock_fd, buffer, sizeof(buffer));
if (EWOULDBLOCK == errno || 0 == count) break;   /* 无超时时的 EWOULDBLOCK */
if (-1 == count) continue;            /* 非致命错误时继续 */
```

如果阻塞的`读取`操作超时，会有一个错误代码为`EWOULDBLOCK`的信号，该代码表示如果没有中断信号，`读取`操作本会继续阻塞。如果阻塞超时，程序会假定不再有响应字节到来。

回想一下，`read`在字节流结束条件下返回 0。在这种情况下，也会跳出`while`循环。如果发生任何其他非致命错误（-1 测试），则`while`循环继续执行：`continue`语句将控制权直接转移到循环条件，此处会跳过向标准输出的`write`操作。

### 6.2.1 Web 客户端的实用函数

`webclient` 程序的实用函数被拆分到了单独的文件中。这些函数负责处理网络细节，例如要使用的协议、Web 服务器的地址信息，以及客户端等待服务器返回字节的时间。

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <errno.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>

int get_connection(const char* host, const char* port) {
    struct addrinfo hints, *result, *next;
    int sock_fd, flag;
    memset(&hints, 0, sizeof(struct addrinfo)); /* 将结构体清零 */
    hints.ai_family = AF_UNSPEC;       /* IPv4 或 IPv6 */
    hints.ai_socktype = SOCK_STREAM;   /* 基于连接的 TCP */
    hints.ai_flags = 0;         /* 此处有多种可能性 */
    hints.ai_protocol = 0;      /* 任意协议 */
    if ((flag = getaddrinfo(host, port, &hints, &result)) != 0) {
        fprintf(stderr, "getaddrinfo 错误: %s\n", gai_strerror(flag));
        exit(-1);
    }
    for (next = result; next != NULL; next = next->ai_next) {
        sock_fd = socket(next->ai_family, next->ai_socktype, next->ai_protocol);
        if (-1 == sock_fd) continue;                  /* 失败 */
        if (connect(sock_fd, next->ai_addr, next->ai_addrlen) != -1) break; /* 成功 */
        close(sock_fd);                   /* 关闭并重试 */
    }
    if (!next) {
        fprintf(stderr, "找不到地址\n");
        exit(-1);
    }
    freeaddrinfo(result); /* 清理不再需要的存储空间 */
    /* 设置读取操作的超时时间。 */
    struct timeval timeout;
    timeout.tv_sec = 2;  /* 秒 */
    timeout.tv_usec = 0;
    if (setsockopt(sock_fd, SOL_SOCKET, SO_RCVTIMEO,
        (char*) &timeout, sizeof(timeout)) < 0) {
        fprintf(stderr, "setsockopt 失败\n");
        exit(-1);
    }
    return sock_fd;
}
```
**代码清单 6-2 Web 客户端的实用代码**

文件 `get_connection.c` 中的代码（见代码清单 6-2）处理了网络细节。这段代码也展示了前几章中提到的各种要点。核心是数据类型 `struct addrinfo`，它封装了关于 IP 地址的信息。程序声明了一个该类型的变量 `hints`，然后用信息初始化结构体的字段，为库函数 `getaddrinfo` 提供提示。一个提示是程序可以处理 IPv4 或 IPv6 地址（`AF_UNSPEC` 表示`未指定的地址族`），第二个提示是程序需要一个`可靠的`连接（`SOCK_STREAM` 与 `SOCK_DGRAM` 相对），这通常是基于 TCP 的。另外两个字段被初始化为零，表示 `webclient` 程序将默认选择权交给库函数。

指向 `hints` 结构体的指针是库函数 `getaddrinfo` 的参数之一。以下是传递给该函数的四个参数的总结：

*   `host` 参数是 [*www.google.com*](https://www.google.com) ，即符号化的 IP 地址。
*   `port` 参数是字符串形式的 80，这是接受 HTTP 连接的标准服务器端端口号。
*   第三个参数是 `&hints`：指向 `hints` 结构体的指针，而不是它的副本。
*   最后一个参数是指针 `results`，类型为 `struct addrinfo*`：库函数将此指针设置为一个结构体的地址，该结构体包含关于 Google 服务器可用地址的信息。

对 `getaddrinfo` 的成功调用可能包含 Google 服务器的多个地址；因此，使用一个 `for` 循环来遍历这些选项，选择第一个支持连接的地址。循环中涉及两个关键的库函数：

*   `socket` 函数在成功时返回一个文件描述符。
*   `connect` 函数使用文件描述符和地址信息尝试连接到主机。

`socket` 和 `connect` 函数在失败时都返回 -1。一旦程序确认获得了可用的网络地址，就会释放 `result` 所指向的动态分配存储空间。库函数 `freeaddrinfo` 会执行所有必要的`嵌套`释放操作，因此应使用此函数而非常规的 `free` 函数。

这段实用代码中的最后一项配置是在套接字上设置一个定时器。相关的类型是 `struct timeval`，库函数是 `setsockopt`。在此示例中，由于使用了 `SO_RCVTIMEO`（`接收超时`）标志，定时器仅适用于`读取`操作。超时时间可以设置为秒和微秒的组合；在此示例中，套接字被配置为在等待两秒后超时。

从 [*www.google.com*](http://www.google.com/) 获取 Google 主页后，`webclient` 程序将 HTML 文档打印到标准输出。如果运行该程序，在打印之后、程序退出之前，可能会有大约两秒的停顿。当然，*两秒*超时并没有什么神奇之处；这个示例旨在鼓励读者进行实验。

## 6.3 事件驱动的 Web 服务器

在之前的示例中，`fifoReader`（回顾清单 5-9）对命名管道执行了非阻塞`读取`操作。`fifoWriter` 不定期地向该管道填充 16 字节的数据块，每个数据块由四个 4 字节的`int`值组成。而 `fifoReader` 则尝试每次读取 4 字节（即一个`int`值）。尽管所有`int`值最终都被读取，但 `fifoReader` 的大多数`读取`操作都未能成功获取整数值。实际上，只有大约 2%的`读取`操作成功获取了预期的`int`值——失败率高达 98%！代码示例中采用的方法粗糙且低效，仅用于介绍非阻塞 API。`fifoReader` 在每次循环迭代中都尝试读取命名管道中当前可用的任何数据。但 `fifoWriter` 在每次`写入`操作之间会随机暂停一段时间，导致从`写入者`到`读取者`的字节流不连续。`fifoReader` 成功执行非阻塞`读取`操作的概率极低。

另一种方法可以提高`读取`操作的效率，并使应用程序逻辑更易于理解。该方法涉及分工：

*   一个库函数监视通道，以检测是否有字节可读。

**清单 6-3 介绍 `select` 函数**

应用程序可以在尝试*读取*操作之前查询监视函数：如果监视函数检测到没有数据可读，应用程序就不必费心尝试*读取*操作。

采用这种方法，*读取*操作的成功率将显著提高。此外，无需使用非阻塞*读取*，因为监视函数本身会阻塞，直到检测到有字节可读。

随着时间的推移，出现了各种用于执行*监视*任务的 C 语言库，最近的例子包括 `epoll` 和 `kqueue`。一个很好的概述和分析资料是 C10K 项目，网址为 [`www.kegel.com/c10k.html`](http://www.kegel.com/c10k.html)。即将介绍的 `webserver` 程序代码将引入 `select` 库函数，该函数在 C 语言中有着悠久的历史。

然而，在继续介绍 Web 服务器程序之前，先看一个更简单的 `select` 工作原理示例可能会有所帮助。下一个代码示例使用 `select` 函数检查标准输入是否有字节可读。如果有，则读取一个字节并将其写入标准输出；如果没有，则打印一条相应的消息。

```c
#include 
#include 
#include 
#include 
void main() {
fd_set fds;         /* 文件描述符集合 */
struct timeval tv;
int flag;
char byte;
FD_ZERO(&fds);      /* 清空文件描述符集合 */
FD_SET(0, &fds);    /* 0 代表标准输入 */
tv.tv_sec = 5;
tv.tv_usec = 0;
flag = select(FD_SETSIZE,  /* 文件描述符数量 */
&fds,        /* 用于读取的文件描述符 */
NULL,        /* 无写入者 */
NULL,        /* 无异常 */
&tv);        /* 超时信息 */
if (-1 == flag)
perror("select error");
else if (flag) {          /* flag == 1 为真 */
read(0, &byte, 1);      /* 读取该字节 */
puts("data read");
}
if (flag)
printf("The byte value is: %c\n", byte);
}
```

`selectStdin` 程序（见清单 6-3）声明了一个 `fd_set` 类型的变量，该变量表示一组文件描述符。宏 `FD_ZERO` 通过将变量清零来清空集合，宏 `FD_SET` 则向集合中添加一个文件描述符——本例中添加的是标准输入的文件描述符 0。然后，使用 `struct timeval` 类型的变量 `tv` 配置了一个 5 秒的超时时间。

库函数 `select` 是该示例的核心。该函数会阻塞，直到指定的超时发生，它被调用时带有五个参数：

*   第一个参数 `FD_SETSIZE` 是集合中文件描述符的*数量*，本例中为 1。通常情况下，集合中会有多个文件描述符。

*   第二个参数 `&fds` 是*读取者*集合的地址。

*   第三和第四个参数均为 `NULL`，分别是*写入者*集合和*异常*集合的地址。在此示例中，只有*读取者*集合有一个成员，且仅有一个。

*   第五个也是最后一个参数是超时配置，是一个指向 `struct timeval` 结构体的指针。如果超时参数为 `NULL`，则 `select` 函数将无限期等待（阻塞）。

`select` 函数在出错时返回 -1。如果在 5 秒超时期限内有字节可读，`select` 返回 *true* 以确认这一事实，然后程序尝试读取该字节。如果首先发生超时，则不会尝试读取，因为这将浪费精力。

## 6.3.1 `webserver` 程序

即将介绍的 `webserver` 示例将 `select` 函数投入实际使用。该程序包含三个源文件和一个方便使用的 Makefile。其中两个源文件包含实用函数，而第三个文件中的代码实现了应用程序逻辑。此逻辑现在可以总结，并在代码展示后进行详细分析。总结中忽略了后面会讨论的技术细节。

*   为方便起见，服务器在端口 3000 上等待连接，而不是默认的 80 端口。大于 1023 的端口号不需要特殊的管理员权限。*积压*（backlog）设置为 100，这意味着最多可以有 100 个客户端同时连接。服务器可以通过命令行以常规方式构建和启动：

```
% make
% ./web_server    ## 在 Windows 上：% web_server
```

服务器会无限期运行，因此应使用 Control-C 或等效方式关闭程序。

*   服务器使用一组文件描述符（`fd_set`）。开始时，集合中唯一的文件描述符标识原始套接字，即一个等待客户端连接的*接受*套接字。该套接字的文件描述符自始至终都保留在 `fd_set` 中，但其他文件描述符——代表与客户端之间*读/写*通道的文件描述符——会被添加到此文件描述符集合中，也会从中移除。

*   客户端尝试连接到 Web 服务器，然后发送请求。从 Web 服务器的角度来看，客户端处于以下两种状态之一：

    *   *正在连接*的客户端正在尝试连接，尚未发送供服务器读取的请求。

    *   *已请求*的客户端已连接，因此能够发送请求。

*   如果*正在连接*的客户端成功连接，则该套接字的文件描述符会被放入 `select` 函数监视的 `fd_set` 中。这样，当客户端的请求到达时，就可以被读取。

*   如果选中了一个*已请求*的客户端，则读取其请求，并写入一个响应：该响应将请求回显回去。在响应客户端后，服务器将该客户端从 `fd_set` 中移除。

## 6.3.2 Web 服务器的工具函数

`webserver` 程序将工具函数拆分到两个独立的文件中。这些函数处理了许多底层细节，从获取套接字的原始文件描述符，到记录连接客户端的信息，再到向客户端发送响应。

```c
#include 
#include 
#include 
#include 
#define BuffSize 256
void log_client(struct in_addr* addr) {
char buffer[BuffSize + 1];
if (inet_ntop(AF_INET, addr, buffer, sizeof(buffer))) /* NULL? */
fprintf(stderr, "Client connected from %s...\n", buffer);
}
void get_response(char request[ ], char response[ ]) {
strcpy(response, "HTTP/1.1 200 OK\n");                 /* 起始行 */
strcat(response, "Content-Type: text/*\n");            /* 头部... */
strcat(response, "Accept-Ranges: bytes\n");
strcat(response, "Connection: close\n\n");
strcat(response, "Echoing request:\n");                /* 响应体 */
strcat(response, request);
}
```

`servutils2.c` 文件（见清单 6-4）包含两个工具函数。`log_client` 函数有一个参数，即指向 `struct in_addr`（*互联网地址*）的指针。该结构体包含客户端的信息，包括客户端的 IP 地址。`log_client` 函数以该结构体指针为参数调用库函数 `inet_ntop`（*互联网名称转协议*）；该库函数会生成一个人类可读的字符串，并将其放入调用者提供的缓冲区中。如果 Web 服务器运行在 *localhost*（127.0.0.1）上，并且请求来自同一台机器，那么消息将是：

```
Client connected from 127.0.0.1...
```

`get_response` 函数创建一个符合 HTTP 规范的响应，该响应由 HTTP *起始行*、四个 HTTP *头部*以及请求附带的 HTTP 主体（如果有的话）组成。（回想一下，POST 请求有主体，而 GET 请求没有。）这个响应足以用于开发和初步测试。

```
清单 6-5
Web 服务器的核心工具函数

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#define Backlog  100
void report_and_exit(const char* msg) {
    fprintf(stderr, "%s\n", msg);
    exit(-1); /* EXIT_FAILURE */
}
int get_servsocket(int port) {
    struct sockaddr_in server_addr;
    /** 创建、绑定、监听 **/
    /* 创建套接字，使其非阻塞 */
    int sock_fd = socket(PF_INET, SOCK_STREAM, 0); /* 互联网协议族，面向连接 */
    if (sock_fd < 0)
        report_and_exit("socket(...)");
    /* 绑定到本地地址：实现细节 */
    memset(&server_addr, 0, sizeof(server_addr));
    server_addr.sin_family = AF_INET;
    server_addr.sin_addr.s_addr = INADDR_ANY;
    server_addr.sin_port = htons(port); /* 主机字节序转网络字节序 */
    if (bind(sock_fd, (struct sockaddr*) &server_addr, sizeof(server_addr)) < 0)
        report_and_exit("bind(...)");
    /* 监听连接 */
    if (listen(sock_fd, Backlog) < 0) report_and_exit("listen(...)");
    return sock_fd;
}
```

`servrutils.c` 文件（见清单 6-5）中的主要函数是 `get_servsocket`，它只接受一个端口号作为参数。该函数执行设置 Web 服务器的经典三步：*创建*、*绑定*和*监听*。以下是详细说明：

1.  *创建*：使用库函数 `socket` 创建一个套接字。在此示例中，套接字属于 IP 协议族（`PF_INET`），并且是基于连接的（`SOCK_STREAM`）。

2.  *绑定*：将套接字绑定到本地端口号，本例中为端口 3000。使用 `server_addr` 结构体来存储所需信息。端口号作为参数传递给库函数 `htons`，该函数将本地*字节序*转换为网络*字节序*。回想一下，Intel 机器是*小端序*，而网络协议是*大端序*。这里涉及的库函数是 `bind`。

3.  *监听*：同时监听最多 `Backlog` 个客户端，其中 `Backlog` 为 100。如果已有 100 个客户端连接到服务器，那么任何潜在的客户端都会收到一条*连接被拒绝*的消息。使用的库函数是 `listen`。

如果这三个步骤没有错误，`get_servsocket` 函数将返回标识文件描述符。否则，Web 服务器将退出。

什么是 Curl？

`curl` 命令行工具（[`https://curl.haxx.se`](https://curl.haxx.se)）可以通过 URL 获取数据。该工具是跨平台的，并且支持数量惊人的协议。稍后将使用 `curl` 工具来测试 Web 服务器。

清单 6-6
使用 select 的 Web 服务器

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <sys/select.h>
#include "servutils.h" /* 函数声明 */
#define BuffSize 250
int main() {
    const int port = 3000;
    char request[BuffSize + 1];
    memset(request, 0, sizeof(request));
    struct sockaddr_in client_addr;
    socklen_t len = sizeof(struct sockaddr_in);
    fd_set active_set, temp_set;          /* temp_set 成为 active_set 的副本 */
    FD_ZERO(&active_set);                 /* 清空 active_set */
    int sock_fd = get_servsocket(port);   /* 获取原始套接字文件描述符 */
    FD_SET(sock_fd, &active_set);         /* 将其添加到集合中 */
    fprintf(stderr, "Server awaiting connections on port %i.\n", port);
    while (1) {
        temp_set = active_set; /* 制作一个工作副本，因为 active_set 会变化 */
        if (select(FD_SETSIZE, &temp_set, NULL, NULL, NULL) < 0)  /* 有活动？ */
            report_and_exit("select(...)");
        int i;
        for (i = 0; i < FD_SETSIZE; i++) {       /* 处理当前的文件描述符 */
            if (!FD_ISSET(i, &temp_set)) continue; /* 是集合的成员吗？ */
            if (i == sock_fd) { /** 原始接受套接字 **/
                int client_fd = accept(sock_fd,
                    (struct sockaddr*) &client_addr,
                    &len);
                if (-1 == client_fd) continue; /* 重试 */
                log_client(&client_addr.sin_addr);
                FD_SET(client_fd, &active_set); /* 将此文件描述符添加到 select 列表 */
            }
            else {              /** 读/写套接字 **/
                int bytes_read = read(i, request, BuffSize);
                if (bytes_read < 0) continue;
                /* 发送响应。 */
                char response[BuffSize * 2]; /* 两倍大小以确保安全 */
                memset(response, 0, sizeof(response));
                get_response(request, response);
                int bytes_written = write(i, response, strlen(response));
                if (bytes_written < 0) report_and_exit("write(...)");
                close(i);
                FD_CLR(i, &active_set); /* 从活动集合中移除 */
            }
        }
    }
    return 0;
}
```

`webserver` 程序（见清单 6-6）使用 `select` 函数及其辅助宏（如 `FD_SET` 和 `FD_CLR`）来读取客户端请求并写回响应。要点可总结如下：

*   主要设置是调用工具函数 `get_servsocket`，如果成功，该函数返回套接字的文件描述符；否则，`webserver` 退出，因为没有必要继续运行。作为参考，第一个套接字是*接受*套接字，因为它的工作是接受客户端连接。*接受*套接字不用作读取请求和写入响应的通道。在应用程序使用的套接字中，存在明确的职责分离：一个套接字接受客户端连接，而所有其他套接字充当 Web 服务器与其客户端之间的读/写通道。

*   使用 `FD_SET` 宏将*接受*套接字的文件描述符添加到名为 `active_set` 的 `fd_set` 变量中。此文件描述符是 `active_set` 中一个永久成员。

*   客户端连接后，该套接字的文件描述符被添加到 `active_set` 中；客户端收到其响应后，同一文件描述符将从 `active_set` 中移除。

*   该程序包含两个循环：一个无限迭代的外部 `while` 循环，以及一个内部 `for` 循环，该循环遍历 `active_set` 的一个*副本*，该副本名为 `temp_set`。这个副本之所以重要，是因为循环迭代过程中会发生一些操作。在一次 `for` 循环迭代期间，文件描述符可能会被添加到 `active_set` 中，也可能从中移除：如果有新客户端连接，则添加；如果客户端收到响应，则移除。在外部 `while` 循环的顶部，`active_set` 被复制到 `temp_set` 中，迭代过程针对这个临时副本进行，该副本在 `for` 循环执行期间不会改变。

*   `while` 循环中的第二条语句是对 `select` 的*阻塞*调用，该调用仅监视名为 `temp_set` 的*读*集合。这里不监视*写者*和*异常*（第三和第四个参数），并且 `select` 没有设置超时：除非有某种客户端活动——连接或请求——否则 `select` *不应*返回。
```

一旦 `select` 函数返回，内部的 `for` 循环就会遍历 `temp_set` 中的文件描述符。对于该集合中的每个成员，有两种可能性：
-   该文件描述符是单个接受套接字的；因此，有一个客户端连接正在等待处理。程序使用库函数 `accept` 来完成连接并获取连接套接字的描述符。此文件描述符被添加到 `active_set` 中，以便后续进行读/写操作。作为参考，此套接字是客户端套接字。
-   该文件描述符是用于读/写操作的客户端套接字。在这种情况下，客户端的请求被读取，然后作为响应原样返回。稍后会给出示例。一旦响应被发送，该套接字的描述符就会作为参数传递给 `close`，这实际上会断开连接。此描述符也会从 `active_set` 中移除。与客户端的对话简短而高效：客户端发送一个请求，并收到一个响应。

### 6.3.3 使用`curl`测试 Web 服务器

有多种方法可以测试`webserver`程序。例如，可以使用之前的`webclient`程序，但该程序不够灵活，无法进行超出初步测试范围的测试。相比之下，`curl`实用程序非常适合这项任务。例如，`curl`命令

```
% curl localhost:3000?msg=Hello,world!
```

生成以下响应，其中 `##` 后为注释：

```
Echoing request:
GET /?msg=Hello,world! HTTP/1.1   ## 带有查询字符串的 GET 请求
User-Agent: curl/7.35.0           ## 用户程序是 curl
Host: localhost:3000              ## 本地主机，端口 3000
Accept: */*                       ## 接受任何 MIME 类型/子类型组合
```

相比之下，`curl`命令

```
curl --data "name=Fred Flintstone&occupation=handyman" localhost:3000
```

生成以下响应：

```
Echoing request:
POST / HTTP/1.1                             ## POST，而非 GET
User-Agent: curl/7.35.0
Host: localhost:3000
Accept: */*
Content-Length: 40                          ## HTTP 正文的字节数
Content-Type: application/x-www-form-urlencoded    ## POST 表单
## 两个换行符结束头部
name=Fred Flintstone&occupation=handyman     ## POST 请求的正文
```

`webserver`是一个迭代式服务器，而非并发服务器：该服务器一次处理一个请求，完成对给定请求的响应后，再处理下一个请求。用更专业的术语来说，`webserver`程序作为一个单执行线程的单进程运行，因此既不使用多进程也不使用多线程这两种标准并发机制。对于开发和测试而言，迭代式服务器是可以接受的，甚至更可取，因为它相对容易调试连接/请求/响应这三元组。现代语言通常都有用于开发 Web 服务器的库（例如，Ruby 的 WEBrick 库），这些 Web 服务器通常是迭代式的。然而，任何生产级别的 Web 服务器都将是并发的。下一章将重点介绍并发性。本章的下一节将从 HTTP 转向 HTTPS，以分析 Web 连接中的线路级安全性。

## 6.4 使用 OpenSSL 的安全套接字

HTTPS 中的 *S* 代表 *安全*。有多种安全层适合置于 HTTP 之上，包括 SSL（安全套接字层，来自 Netscape）和 TLS（传输层安全协议，源自 SSL）。SSL 和 TLS 是不同的，但有时被统称为 SSL/TLS。

在生产级且最流行的 SSL 和 TLS 实现中，OpenSSL（`www.openssl.org/`）是其中之一。OpenSSL 还包含一个完整的密码学库：用于消息摘要、数字签名、数字证书、加密/解密等的函数。OpenSSL 可以作为开发环境安装——包括头文件和实现库。安装 OpenSSL 后，头文件和库通常分别位于`openssl`子目录中，例如`/usr/include/openssl`和`/usr/lib/openssl`。

HTTPS 提供线路级或传输级安全性，这与用户/角色安全性不同，后者要求用户提供身份（例如，登录名）和凭证（例如，密码）来确认身份。线路级安全性包括三项主要服务：对等认证（相互质询）、机密性（数据加密/解密）和可靠性（发送的消息等于接收的消息）。下面将按顺序阐明这些服务。

考虑一个场景，Alice 和 Bob 通过一个通道交换消息：

```
messages
AliceBob
```

Alice 如何知道另一端是 Bob 而不是冒名顶替者？Bob 也是如此。窃听者 Eve 可能处于中间位置（中间人攻击），假装既是 Alice 又是 Bob，从而拦截所有在任一方向上发送的消息。Alice 和 Bob 需要一个过程（对等认证），以便在他们之间发送任何重要消息之前，彼此都能验证对方的身份。

HTTPS 中使用的对等认证要求 Alice 和 Bob 各自拥有一对密钥：一个数字公钥（可分发给任何人）和一个数字私钥（对其所有者保密）。公钥是一种身份。例如，Amazon 的公钥标识 Amazon，Alice 的公钥标识她本人。公钥可以嵌入数字证书中，并由证书颁发机构 (CA) 通过其自身在相同证书上的数字签名来为该密钥提供担保。例如，像 VeriSign 或 RSA 这样的 CA 会用自己的数字签名来担保 Alice 数字证书上的公钥确实标识了 Alice。当然，这种担保可能需要付费。

以下是 Alice 和 Bob 之间进行对等认证的一个场景：

1.  Alice 向一个 CA（如 VeriSign 或 RSA）发送一个签名的证书请求，其中包含她的姓名、她的公钥以及一些附加信息。假设公钥是唯一的。

2.  CA 根据 Alice 的请求创建一条消息 *M*，并使用 CA 自己的私钥对消息 *M* 进行签名，从而创建一条独立的签名消息 *DSIG*。

3.  CA 将消息 *M* 及其签名 *DSIG* 返回给 Alice。*M* 和 *DSIG* 共同构成了 Alice 证书的核心。该证书包含一个起始日期和一个截止日期，以及一些其他信息。

4.  Alice 将她新生成的证书发送给 Bob，该证书包含 Alice 的公钥。

5.  Bob 使用 CA 的公钥验证签名 *DSIG*。如果签名验证通过，Bob 就接受证书中的公钥作为 Alice 的公钥，即作为她的身份。

6.  Bob 重复 Alice 的步骤。

当然，这其中也有美中不足之处。如果伊芙设法获得了爱丽丝的数字证书副本，并截获了鲍勃向爱丽丝发出的认证请求，那么伊芙就能伪装成爱丽丝。为防止这种情况，鲍勃可能会向爱丽丝索要多份数字证书，每份证书由不同的签名者签发，并具有不同的有效期。此外，还存在由多个证书颁发机构（CA）共同签名的证书。在点对点认证方面，我们采取的是预防措施，而非绝对保证。

什么是消息摘要？

消息摘要，也称为哈希，是对输入比特进行固定长度摘要的结果：

```
+----------------+
N 个输入比特--->| 消息摘要 |--->固定长度的摘要
+----------------+
```

例如，SHA-1（安全哈希算法 1）会为任意输入比特生成一个 160 位的摘要。不同输入产生相同摘要是可能的，但概率极低。摘要是单向安全的：计算摘要相对容易，但从摘要反推回原始输入比特在计算上是不可行的——即使已知摘要算法也是如此。

还有一点美中不足之处值得一提。如前所述，数字证书包含 CA 的数字签名，用以证明证书上的公钥。什么是数字签名，又如何验证呢？

数字签名是使用密钥对中的私钥加密的消息摘要（参见侧边栏）。要创建自己的数字签名，爱丽丝会生成关于自身信息（例如姓名、居住城市、雇主名称等）的消息摘要，然后用她的私钥加密该摘要。随后，可以使用同一密钥对中的公钥来验证此签名。如果鲍勃拥有爱丽丝的公钥，他就可以验证爱丽丝的数字签名：

```
+--------------+
爱丽丝的公钥---------->| 验证引擎 |--->是或否
爱丽丝的数字签名--->|           |
+--------------+
```

验证 CA 的数字签名需要 CA 的公钥：CA 的公钥可在 CA 自身的数字证书上获取，而该证书本身又带有数字签名作为凭证。由此便开始了验证的递归过程。当然，在某个节点上，递归会停止，因为某个数字签名被认定为有效。

# 证书：
数据：
签名算法：`md5WithRSAEncryption`
签发者：`C=ZA, ST=Western Cape, L=Cape Town, O=Thawte Consulting cc,`
...
`CN=Thawte Server CA/emailAddress=server-certs@thawte.com`
有效期
生效时间：`1996 年 8 月 1 日 00:00:00 GMT`
失效时间：`2028 年 12 月 31 日 23:59:59 GMT`
主体公钥信息：
公钥算法：`rsaEncryption`
RSA 公钥：`(1024 位)`
模数 `(1024 位)`：
`00:d3:a4:50:6e:c8:ff:56:6b:e6:cf:5d:b6:ea:0c:`
...
`3a:c2:b5:66:22:12:d6:87:0d`
指数：`65537 (0x10001)`
...
签名算法：`md5WithRSAEncryption`
`07:fa:4c:69:5c:fb:95:cc:46:ee:85:83:4d:21:30:8e:ca:d9:`
...
`b2:75:1b:f6:42:f2:ef:c7:f2:18:f9:89:bc:a3:ff:8a:23:2e:70:47`

清单 6-7
一个示例 X.509 数字证书

`dcert` 显示（参见清单 6-7）展示了一个示例数字证书的部分内容，其中 Thawte 作为 CA。公钥算法是行业标准的 RSA。该证书还提供了关于数字签名的详细信息。

对于网站（而非 Web 服务），点对点认证通常变为*单向*认证：浏览器作为客户端应用程序，通过一个或多个数字证书向 Web 服务器质询以验证其身份，但 Web 服务器通常不会向浏览器发起质询。相比之下，对于 Web 服务，质询可能是双向的。

第二个 HTTPS 服务是*机密性*，通过对发送消息进行加密并对接收消息进行相应解密来实现：

```
消息  +---------+ 加密消息  +---------+ 消息
爱丽丝----->| 加密引擎 |--------------->| 解密引擎 |----->鲍勃
+---------+                +---------+
```

以下是加密和解密工作原理的示意图：

```
+------------+ 加密比特  +------------+
明文比特------->| 加密引擎 |---------------->| 解密引擎 |--->明文比特
加密密钥------>|           |         +------>|           |
+------------+         |       +------------+
解密密钥--+
```

根据加密和解密是否使用相同的密钥，有两种通用的加密/解密方法：

*   在*对称*方法中，加密和解密使用*相同*的密钥。其优点是非常高效，速度大约是下文所述另一种方法的一千倍。缺点是*密钥分发问题*：如何将密钥分发给爱丽丝和鲍勃双方？
*   在*非对称*方法中，一个密钥用于加密，但使用一个*不同*的密钥进行解密。其优点是解决了密钥分发问题。例如，爱丽丝可以使用鲍勃的*公钥*加密消息，但只有鲍勃能解密此消息，因为他拥有其*私钥*的唯一副本。缺点是这种方法比*对称*方法慢大约一千倍。

HTTPS 巧妙地结合了这两种方法：

1.  在客户端和服务器就一套*密码套件*达成一致，并且客户端在认证阶段从服务器接收到至少一个可接受的数字证书后，客户端会生成一个*预主密钥*，这些比特将用于双方生成一个*会话密钥*。
2.  客户端使用服务器的*公钥*加密预主密钥，并将加密后的比特发送到网络上。
3.  服务器（并且假定只有服务器）可以使用其*私钥*解密这些加密比特。
4.  在客户端和服务器后续的通信中，*会话密钥*用于加密和解密比特；因此，现在使用*对称*方法以提高效率。

第三个主要的 HTTPS 服务是消息可靠性，它检查发送的消息是否与接收到的消息相同：

```
发送的消息      接收到的消息
爱丽丝-------------->...------------------>鲍勃   ## 发送的消息 = 接收到的消息？
```

回想一下，客户端和服务器已商定了一个密码套件，其中包含一个消息摘要（哈希）算法。发送方计算待发送消息的哈希值，并将该哈希值一并发送。接收方使用相同的算法在本地重新计算哈希值，然后检查接收到的哈希值是否与本地计算的一致。假设本地计算的哈希值是正确的。如果两个哈希值不匹配，则说明发送的消息（原始消息和/或发送方的哈希值）在传输过程中已被损坏；需要重新发送消息和哈希值。

`wcSSL` 程序是一个 HTTPS 客户端，展示了前面讨论的安全特性。OpenSSL 库很好地封装了通常的 HTTP 客户端功能——创建套接字、打开连接、进行通信、关闭连接——并将其置于支持安全功能的对应版本中。由此产生的控制流程易于理解。为便于阅读，`wcSSL` 程序的源代码被分为三个文件。其中包含一个 `Makefile`。

`wcSSL` 程序中的三个源文件如下：

*   头文件 `wcSSL.h` 包含了标准库和 OpenSSL 所需的 `include` 指令。该文件还声明了在文件 `wcSSLutils.c` 中定义的五个实用函数。
*   源文件 `wcSSLutils.c` 定义了五个实用函数，稍后将进行说明。
*   源文件 `wcSSL.c` 包含高级逻辑。代码尝试打开一个到 Google 的 HTTPS 连接；调用一个桩函数来验证 Google 证书；通过现已加密的通道发送请求；并打印响应，该响应同样是 Google 主页。

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <openssl/bio.h>
#include <openssl/ssl.h>
#include <openssl/err.h>
#include <openssl/x509v3.h>
extern void report_exit(const char* msg);
extern void load_SSL();
extern int verify_dc(int ver, X509_STORE_CTX* x509_ctx);
extern void view_cert(SSL* ssl, BIO* out);
extern void cleanup(BIO* out, BIO* web, SSL_CTX* ctx);
```

清单 6-8
头文件 `wcSSL.h`

头文件 `wcSSL.h`（见清单 6-8）中声明的五个函数可说明如下：

*   `report_exit` 函数在退出前打印一条错误消息。该错误（例如，无法打开套接字连接）导致程序无法继续执行。
*   `load_ssl` 函数调用各种 OpenSSL 函数，这些函数进而加载所需的 OpenSSL 模块。
*   在生产模式下，`verify_dc` 函数将检查 HTTPS 握手期间从 Google 发送的证书。验证的具体细节可能因系统存储受信任数字证书的方式而异。一种直接的方法是在客户端机器或本地网络上持有一个受信任证书的持久化*存储库*。例如，可能存在一个本地文件，其中包含受信任的 Google 证书副本，格式可以是文本格式（如 PEM（*隐私增强邮件*））或二进制格式（如 DER（*可辨别编码规则*））。OpenSSL 提供了用于在一种标准格式和另一种标准格式之间进行转换的实用程序。无论如何，在*对等认证*阶段下载的 Google 证书将与存储的副本进行比较，使用为此目的设计的 OpenSSL 函数。如果没有这样的本地副本，则可以改为验证来自 CA 的证书数字签名。当前示例通过让 `verify_dc` 函数简单地返回 *true* (1) 来省略这些细节。因此，`verify_dc` 函数是一个*桩函数*，需要为生产环境进行充实。

类 Unix 系统通常包含一个目录，例如 `/etc/ssl/certs`，其中包含可接受的数字证书。因此，该目录充当此类证书的本地信任存储库。

*   `view_cert` 函数从证书中打印主题行以确认其到达。
*   `cleanup` 函数调用 OpenSSL 实用程序函数以释放堆存储。

这五个函数在 `wcSSLutils.c` 中定义，并在主程序文件 `wcSSL.c` 中被调用。

# 清单 6-9：实用程序文件 wcSSLutils.c

```c
#include "wcSSL.h"
void report_exit(const char* msg) {
    puts(msg);
    exit(-1);
}
void load_SSL() {  /* 加载各种 OpenSSL 库 */
    OpenSSL_add_all_algorithms();
    ERR_load_BIO_strings();
    ERR_load_SSL_strings();
    SSL_load_error_strings();
    if (SSL_library_init() < 0) report_exit("SSL_library_init()");
}
int verify_dc(int ver, X509_STORE_CTX* x509_ctx) {  /* 桩函数 */
    /* 在生产环境中，需要进行完整验证。 */
    return 1;
}
/* 提取证书的主题行，然后释放存储。 */
void view_cert(SSL* ssl, BIO* out) {
    X509* cert = SSL_get_peer_certificate(ssl);
    if (NULL == cert) report_exit("SSL_get_peer_certificate(...)");
    X509_NAME* cert_name = X509_NAME_new();
    cert_name = X509_get_subject_name(cert);
    BIO_printf(out, "证书主题:\n");
    X509_NAME_print_ex(out, cert_name, 0, 0);
    BIO_printf(out, "\n");
    X509_free(cert);
}
void cleanup(BIO* out, BIO* web, SSL_CTX* ctx) {
    if (out) BIO_free(out);
    if (web) BIO_free_all(web); /* 处理嵌套释放 */
    if (ctx) SSL_CTX_free(ctx); /* 同上 */
}
```

`wcSSLutils.c` 文件（见清单 6-9）中的 `load_SSL` 函数调用了 OpenSSL API 中的四个函数，以加载各种 SSL 模块。然后，`load_SSL` 调用第五个 OpenSSL 函数 `SSL_library_init` 来执行所需的任何 SSL 初始化。初始化中的任何错误都会导致无法继续执行；因此，如果发生错误，`wcSSL` 客户端将退出。

`view_cert` 函数从 Google 获取 X509 格式的证书，提取一些信息，然后打印这些信息。X509 是版本化的，并且仍然是数字证书的主要格式；因此，OpenSSL 包含许多名称中带有 `X509` 的函数。一旦打印了证书信息（在本例中仅打印主题行），证书的堆存储就会被释放。`X509_free` 实用程序函数会执行所需的任何嵌套释放；因此，应调用此函数，而不是库函数 `free`。

在整个 `wcSSL` 程序中，会调用各种名称中带有 `BIO`（`基本输入/输出`）的 OpenSSL 函数。`BIO` 库大致是标准 `FILE` 类型的包装器，并且 `BIO` API 模仿了 `FILE` API。但是，`BIO` 函数可以访问至关重要的 SSL `上下文`，这一点稍后将讨论。

在使用 OpenSSL 库时，最佳实践是对涉及 Web 内容的任何输入/输出操作使用 `BIO` 函数。因此，`wcSSL` 程序在 `report_exit` 中使用标准的 `puts` 函数，但在其他方面坚持使用 `BIO` 输入/输出函数。例如，使用 `BIO_puts` 函数通过加密通道将请求发送到 Google Web 服务器。

# 清单 6-10：主源文件 wcSSL.c

```c
#include "wcSSL.h"
#define BuffSize 2048
int main() {
    const char* host_port = "www.google.com:443";
    const char* request = "GET / \r\nHost: www.google.com\r\nConnection: close\r\n\r\n";
    BIO* out = BIO_new_fp(stdout, BIO_NOCLOSE); /* 标准输出 */
    SSL* ssl = NULL;                            /* SSL 连接的主要数据结构 */
    load_SSL();
    const SSL_METHOD* method = SSLv23_method(); /* 协议版本 */
    if (NULL == method) report_exit("SSLv23_method()");
    SSL_CTX* ctx = SSL_CTX_new(method);         /* 客户端/服务器的全局上下文 */
    if (NULL == ctx) report_exit("SSL_CTX_new(...)");
    BIO* web = BIO_new_ssl_connect(ctx);  /* BIO 大致相当于 FILE，但内置了 SSL */
    if (NULL == web) report_exit("BIO_new_ssl_connect(...)");
    if (1 !=  BIO_set_conn_hostname(web, host_port)) report_exit("BIO_set_conn_host(...)");
    BIO_get_ssl(web, &ssl); /* HTTP 之上的安全层 */
    if (NULL == ssl) report_exit("BIO_get_ssl(...)");
    if (BIO_do_connect(web) <= 0) report_exit("BIO_do_connect(...)");
    verify_dc(0, NULL);  /* 桩函数调用 */
    view_cert(ssl, out); /* 打印证书主题 */
    BIO_puts(web, request); /* 通过安全通道发送请求 */
    int len = 0;
    char buff[BuffSize];
    memset(buff, 0, BuffSize);
    do {
        len = BIO_read(web, buff, BuffSize - 1);
        if (len > 0) BIO_write(out, buff, len);
    } while (len > 0 || BIO_should_retry(web));
    cleanup(out, web, ctx);  /* 释放堆存储 */
    return 0;
}
```

`wcSSL` 程序的主文件是 `wcSSL.c`（见清单 6-10）。与其单独分析每个 OpenSSL 函数调用，不如将这些调用分组，重点关注每个组旨在完成的任务，这样可能更有用。下面依次描述三个组：

*   `初始化`组指定要使用的 SSL 版本，在本例中通过 OpenSSL 调用 `SSLv23_method`。此函数构造一个 `SSL_CTX` 实例，该实例是所有剩余 OpenSSL 调用的全局上下文。`SSL_CTX` 跟踪 SSL 会话的状态，从设置到清理；此上下文是程序中最后释放的项目。

*   `套接字`组随后使用 `SSL_CTX` 实例（变量为 `ctx`）在 HTTP 之上创建一个 SSL 层。安全通道在此程序中命名为 `web`，是文件描述符的安全对应物。向 Google 写入请求和从 Google 读取响应都使用 `web` 变量。标准的 `socket` 调用现在在底层（OpenSSL 库中）发生。

*   `连接`组建立连接，执行包含身份验证的握手操作。在此例中，身份验证是`单向`而非`对等`的，因为谷歌服务器`没有`向`wcSSL`程序（客户端）索要证书；但对 OpenSSL `BIO_do_handshake` 函数的调用确实会向谷歌服务器发起质询。`SSL_CTX` 再次被使用，这次是用来声明一个`回调`函数（本例中为 `verify_dc`），用于验证谷歌证书。此处可以进行微调，这在生产环境中是合适的。在本例中，关注点在于验证证书是否已到达，而非其有效性。谷歌针对质询发送了三个证书。

*   `请求/响应`组使用 OpenSSL 函数 `BIO_puts` 向谷歌发送 GET 请求，并使用 `BIO_read` 函数读取响应。`BIO_write` 函数将响应写入标准输出。`BIO_read` 和 `BIO_write` 函数是标准 `read` 和 `write` 函数的对应版本，但 `BIO` 函数可以访问 `SSL_CTX`。

*   `清理`组使用 OpenSSL 函数释放在建立和使用 HTTPS 连接过程中分配的堆内存。

为了确认已从谷歌收到证书，`wcSSL` 程序会打印主题行：

```
Certificate subject:
C=US, ST=California, L=Mountain View, O=Google Inc, CN=www.google.com
```

如前所述，有一个`Makefile`用于构建`wcSSL`程序。该程序也可以使用以下命令构建，该命令是`Makefile`的一部分：

```
% gcc -o wcSSL wcSSL.c  wcSSLutils.c  -lssl -lcrypto -I.
```

这两个`链接`库（两个`-l`标志）分别对应 OpenSSL 库和标准加密库。在末尾的标志`-I.`中，`I`代表`包含`文件，而句点代表当前工作目录，这意味着只应在此目录中搜索任何`包含`文件。通常，可以为`包含`文件指定任何搜索路径。

## 6.5 下一步是什么？

并发和并行是不同但相关的概念。`并发`程序在`同一`时间跨度内处理多个任务。例如，一个并发 Web 服务器可能在一秒左右处理 20 个客户端请求。即使在老式的单 CPU 机器上，通过分时技术也可以实现并发：一个任务获得 CPU 一段时间，然后其处理被抢占，以便另一个任务可以运行，依此类推。如果任务被委派给不同的处理器，使得所有任务可以`真正`同时处理，那么`并发`程序就变成了真正的并行程序。现代机器上还存在`指令级并行性`；这种并行性涉及并行执行执行机器级操作的指令。下一章将通过代码示例详细阐述并发和并行的细节。