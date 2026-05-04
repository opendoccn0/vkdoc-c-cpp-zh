# 9. 使用 C 语言 Socket 进行高级网络编程的必要方法

在第 8 章“必要的网络 Socket 编程技能”中，我们学习了如何使用 C 语言中的 Linux Socket 编程来实现网络 TCP/UDP 应用。在本章中，你将学习用于处理 TCP/UDP 网络应用的高级 Socket 编程方法。首先，你将了解非阻塞 Socket 编程方法的重要性。非阻塞 Socket 编程有助于最大限度地减少网络应用的延迟，并提供更好的响应时间。我们主要讨论如何使用 `fcntl,select` 系统调用来在 TCP/UDP 网络应用中实现非阻塞方法。

然后，你将学习各种重要的 Socket 选项，以便以可靠的方式处理网络应用问题。具体来说，你将学习如何使用 Socket 选项来处理 TCP 服务器任务，例如可靠数据传输确认和处理服务器崩溃。在 UDP 的情况下，我们将学习与 UDP 服务器中的容错、负载均衡和广播消息实现任务相关的 Socket 选项。接着，你将练习实现 TCP/UDP 应用，以满足可靠性、可扩展性和性能要求。本章将帮助你掌握使用 Socket 编程开发网络应用的可靠技术。

本章主要涵盖以下主题：

1.  重要的 Socket 编程方法
2.  非阻塞编程方式
3.  处理 TCP 客户端-服务器的性能和可靠性问题
4.  处理 UDP 客户端-服务器的性能和可靠性问题

## 重要的 Socket 编程方法

在第 8 章“必要的网络 Socket 编程技能”中，我们学习了如何使用 TCP 和 UDP Socket 编程实现基本的网络应用。在本章中，我们将学习重要的 Socket 编程方法，以处理网络应用，满足以下要求：

*   **性能**：网络应用的性能主要通过吞吐量和延迟来衡量。通常，网络应用级别的吞吐量以每秒处理的请求数来衡量，延迟则衡量为请求到达与响应发送之间的持续时间。为了提高应用性能，必须提升应用级别的吞吐量并最小化延迟。在实现网络应用时，为了满足应用性能要求，以下方法也很有帮助：
    *   **多进程**：如第 6 章“C 程序员的进程与线程管理任务”所述，使用 `fork`，有必要设计网络应用以并行处理多个客户端和请求。因此，与使用并行处理的迭代方式相比，在给定的时间内可以处理更多的请求。它还可以通过与其他客户端交错处理来改善单个客户端的响应时间。例如，在第 8 章“必要的网络 Socket 编程技能”中，我们使用 `fork` 实现了多进程 TCP 服务器。

*   **多线程**：如第 6 章“C 程序员的进程与线程管理任务”所述，可以识别网络应用的并行任务，并使用多个线程来处理它们。因此，与多进程类似，可以最小化延迟并提高网络应用的吞吐量。

*   **非阻塞方法**：在第 8 章“必要的网络 Socket 编程技能”中，我们观察到默认情况下，Socket 的连接、读取和写入操作是以阻塞模式执行的。这意味着在操作完成之前，应用无法继续执行。这会导致网络应用出现巨大延迟。因此，有必要学习如何实现非阻塞方法来处理 Socket 连接的读取和写入操作。在本章中，我们将学习如何在 Socket 编程中实现非阻塞方法，以最大限度地减少网络应用的不必要等待时间。

*   **可靠性**：在实现网络应用时，另一个需要考虑的重要方面是处理网络应用任务（如连接处理、关闭、读取和写入操作）的可靠性。具体来说，在部署网络应用时，可能会观察到以下与可靠性相关的主要问题：
    *   **客户端或服务器崩溃**：网络应用因客户端或服务器端崩溃而失败是非常常见的。服务器端崩溃需要快速处理，以最大限度地减少网络应用的损失和性能下降。这需要快速重启服务器，并运行冗余服务器作为备份服务器，以无缝处理故障。另一方面，服务器需要快速识别客户端崩溃，以便发送适当的警告消息，并立即停止任何正在进行的交易。
        *   在本章中，我们将学习如何使用重要的 Socket 选项来处理 TCP 和 UDP 应用的可靠性任务。

*   Socket 上的读取或写入操作失败：必须使用适当的警告消息处理所有 Socket 操作失败，以确保应用的可靠性。

*   **可扩展性**：除了可靠性，这是设计和实现网络应用时必须考虑的另一个重要方面。为了扩展网络应用以处理来自大量客户端及其请求的不断增长的需求，有必要将网络应用实现为轻量级服务器，并运行多个服务器来处理负载分配活动。这可以通过在网络应用中融入以下重要特性来实现：
    *   对于网络应用的微任务，优先选择多线程而非多进程，并使用多进程仅运行较长时间的任务。

*   优先选择非阻塞方法来执行 Socket 的读取和写入操作，以最小化网络应用的延迟。

*   部署多个服务器，并均匀地或根据网络应用需求分配负载。
        *   在本章中，我们将讨论如何在 UDP 服务器的上下文中实现容错和负载分配活动。

总之，为了满足这些重要的网络应用需求，我们将在本章中通过合适的动手实践活动讨论以下 Socket 编程方法：

*   多进程与多线程
*   必须了解的 Socket 选项
*   非阻塞 Socket 编程



### 多进程与多线程

为了满足网络应用的性能和可扩展性需求，有必要采用多进程或多线程编程方法。例如，在第 8 章“网络套接字编程必备技能”中，我们讨论了如何通过使用`fork`系统调用的多进程 TCP 服务器来并行处理多个 TCP 客户端请求。多进程使网络应用能够进行并行处理，提高应用级吞吐量（例如单位时间内处理的请求数量），并最大限度地减少处理请求的响应时间。然而，开发人员在使用多进程时应注意以下重要问题：

*   处理进程创建错误及任何运行时错误
*   以合适的顺序等待子进程收集返回状态或结果
*   为进程分配合适的工作
*   决定父进程与子进程之间共享的内容
*   决定父进程与子进程之间需要复制的内容
*   实现父进程与子进程之间可靠的数据交换
*   优雅地处理子进程终止
*   处理多进程协调活动

同样，在使用多线程网络应用实现多任务处理时，作为轻量级解决方案的一部分，应处理以下相关问题：

*   处理线程创建错误及任何运行时错误
*   以合适的顺序等待线程收集返回状态或结果
*   仔细划分网络应用任务并将其分配给各个线程，以提高执行多个任务的并行性
*   实现线程与主进程之间可靠的数据交换
*   处理多线程协调活动

在第 8 章“网络套接字编程必备技能”中，我们已经讨论了如何实现多进程网络应用。在本节中，我们将快速讨论如何使用以下代码片段实现多线程服务器，例如，使用特定线程处理每个 TCP 客户端请求：

首先，实现一个示例 TCP 客户端任务处理函数，如下所示（仅为示例代码）：

```
void *handle_tcp_client(void *csock)
{
int socket = *(int *)csock;
char ibuffer[1024];
char obuffer[1024];
//从套接字读取数据到 ibuffer
recv(socket, ibuffer, 1024, 0);
//处理输入数据并将输出复制到 obuffer
//通过套接字发送结果
send(socket, obuffer, strlen(obuffer), 0);
//任务完成后关闭套接字
close(socket);
return NULL;
}
```

然后，在接受新的 TCP 客户端连接时，创建一个新线程，为其分配执行该函数的任务，并传递用于处理客户端的连接套接字描述符，如下所示：

```
while (1)
{
// 接受一个新连接
csocket = accept(tcpsock, (struct sockaddr *)&address, (socklen_t *)&addrlen);
if (csocket < 0)
{
//处理错误
}
// 创建一个新线程来处理新的 TCP 客户端
pthread_t tid;
//连接套接字参数，传递给线程
int *ptr = malloc(sizeof(int));
*ptr = csocket;
// 将任务分配给线程并传递连接套接字
if (pthread_create(&tid, NULL, handle_tcp_client, (void *)ptr) != 0)
{
//处理错误
}
else
{
pthread_detach(tid);
}
}
```

总之，开发人员有责任将复杂的网络应用划分为可独立运行的进程和任务。然后，将划分后的部分分配给合适的进程和线程，以提高并行性，实现更高的吞吐量，并最大限度地减少网络应用的延迟。

作为实践任务，我们建议读者通过修改第 8 章“网络套接字编程必备技能”中的`mtcps.c`文件，来实现一个多线程 TCP 服务器。接下来，我们将讨论用于处理网络应用性能、可靠性和可扩展性需求的重要套接字选项。

### 必须了解的套接字选项

了解如何使用各种套接字选项来解决网络应用的重要问题至关重要。套接字选项有助于通过与内核交互，并利用重要的网络相关特性（如地址绑定、地址和端口号重用、路由、启用广播和多播以及内核特性），为网络应用提供更强大的功能。除了使用重要的内核级网络特性外，还可以配置合适的套接字发送和接收缓冲区大小、轮询操作的定时器值以及数据发送或接收操作的超时值。配置这些选项可以调整网络应用的性能，并优化网络应用性能。默认情况下，一些重要的网络操作是禁用的，例如地址重用、路由、广播和多播操作。要使用这些套接字选项并配置套接字参数，在套接字编程中以下函数非常有用：`setsockopt`和`getsockopt`。

在此，我们讨论开发人员可以用来为网络应用启用特殊功能的一些重要套接字选项：

*   **路由及相关特性**：
    *   `SO_BROADCAST`：默认情况下，网络应用的广播消息功能是禁用的。具体来说，它仅允许用于 UDP 网络应用。

*   IP_MULTICAST_IF：默认情况下，网络应用的多播消息功能是禁用的。要实现多播应用，将使用此选项来设置网络接口。

*   IP_TTL：这是一个实现路由网络应用的有用特性。要启用对 IP 数据包生存时间（TTL）的设置，请使用此选项。

*   **套接字通用选项**：
    *   SO_SNDBUF：要更改默认的套接字发送缓冲区大小，请使用此选项。可以更改 TCP 和 UDP 应用的套接字发送缓冲区大小。

*   SO_RCVBUF：要更改默认的套接字接收缓冲区大小，请使用此选项。可以更改 TCP 和 UDP 应用的套接字接收缓冲区大小。

*   SO_SNDTIMEO：此选项对于 TCP 和 UDP 应用都很有用，用于设置阻塞套接字上套接字发送操作的最大超时时间。

*   SO_RCVTIMEO：此选项对于 TCP 和 UDP 应用都很有用，用于设置阻塞套接字上套接字接收操作的最大超时时间。

*   `SO_RCVLOWAT`：此选项对于 TCP 和 UDP 应用在非阻塞套接字接收操作中很有用。通常，套接字轮询系统调用`select()/poll()`会在套接字上有任何可读数据时返回真。另一方面，可以指定接收缓冲区中必须存在的最小数据量，以便从阻塞的`recv()`中返回。

*   `SO_SNDLOWAT`：此选项对于 TCP 和 UDP 应用在非阻塞套接字发送操作中很有用。可以设置一个特定的阈值，例如套接字发送缓冲区中可用空间的最小量，以指示套接字可写。

*   SO_LINGER：通常在关闭套接字时，如果套接字缓冲区中还有数据，剩余数据将被发送，然后套接字关闭。要更改此行为，SO_LINGER 有助于根据超时值限制要发送的剩余数据量。此选项仅适用于 TCP。

*   **地址重用选项**：
    *   SO_REUSEADDR：此选项在将套接字绑定到已使用的地址时很有用。它有助于在崩溃时重启具有多个进程的服务器。

*   SO_REUSEPORT：此选项有助于运行多个服务器绑定到相同的 IP 和端口地址。它有助于为 UDP 服务器启用容错和负载分发特性。在 Linux（内核版本 3.9 及更高版本）中，内核会无缝处理服务器之间的请求包分发。



*   **TCP 相关选项**：
    *   SO_KEEPALIVE：此选项有助于 TCP 服务器识别空闲的 TCP 客户端并关闭其连接。可以使用相关的套接字选项设置合适的超时时间、要发送的保活消息数量以及连续保活消息之间的间隔。

*   TCP_NODELAY：应设置此选项以禁用 TCP Nagle 算法。它有助于在实现交互式应用程序时最小化网络延迟。

*   TCP_MAXSEG：应设置此选项以设置 TCP 的最大报文段大小。它在高带宽网络中很有用。

*   SO_OOBINLINE：应启用此选项以检查是否有任何带外（紧急）数据与常规数据一起内联接收。

接下来，我们将讨论如何设置和使用套接字选项：

设置套接字选项时，使用以下函数：

```
#include 
int setsockopt(int sockfd, int level, int optname, const void *optval, socklen_t optlen);
```

它接受以下参数：

*   sockfd：要设置给定套接字选项名称的套接字描述符

*   Level：可以在套接字级别或协议级别设置套接字选项；可以指定以下级别：
    *   SOL_SOCKET：套接字级别选项

*   IPPROTO_IP：仅 IP 协议级别选项

*   IPPROTO_TCP：仅 TCP 协议级别选项

*   IPPROTO_UDP：仅 UDP 协议级别选项

*   optname：套接字选项名称宏
    *   例如，SO_REUSEADDR

*   optval：它是一个通用指针变量。为了启用或禁用特定的套接字选项，需要传递一个特定的值。要为诸如超时、计数等选项名称传递特定的可配置值，则可以将保存该值的变量的地址传递给此指针。

*   optlen：以选项值大小表示的选项长度。

在设置套接字选项值之前，有必要检查默认选项值。为了检索套接字选项值，使用以下函数：

```
#include 
int getsockopt(int sockfd, int level, int optname, void *optval, socklen_t *optlen);
```

它接受以下参数：

*   sockfd：要查询其选项默认值的套接字描述符

*   Level：可以在以下级别查询套接字选项：
    *   SOL_SOCKET：套接字级别选项

*   IPPROTO_IP：IP 协议级别

*   IPPROTO_TCP：TCP 协议级别

*   IPPROTO_UDP：UDP 协议级别

*   optname：套接字选项名称宏
    *   例如，SO_REUSEADDR

*   optval：它是一个通用指针变量，用于收集并存储套接字选项值。我们必须将此指针转换为选项值的合适数据类型，以便从指针读取该值。

*   optlen：以选项值大小表示的选项长度。

*   成功时，getsockopt() 返回 0；发生任何错误时，返回 -1，并设置 errno 以指示错误。

接下来，我们将给出一个关于如何使用这些函数的示例代码片段：

例如，要了解 SO_REUSEADDR 选项值的默认值：

```
int sockfd;
int optval;
socklen_t optlen = sizeof(optval);
..
if (getsockopt(sockfd, SOL_SOCKET, SO_REUSEADDR, &optval, &optlen) == -1)
{
//处理错误
}
printf("默认 SO_REUSEADDR 值: %d\n", optval);
```

例如，要启用 SO_REUSEADDR 选项值，我们应将其设置为 1，如下所示：

```
optval = 1;
if (setsockopt(sockfd, SOL_SOCKET, SO_REUSEADDR, &optval, optlen) == -1)
{
//处理错误
}
```

接下来，我们将讨论非阻塞套接字编程的重要性：

### 非阻塞套接字编程

默认情况下，TCP/UDP 套接字仅在阻塞模式下工作。在阻塞模式下，网络应用程序在从套接字读取或写入数据时会阻塞，直到这些操作返回或完成。这意味着，在从阻塞套接字读取或写入数据时，网络应用程序在操作完成之前无法继续执行。例如，当 TCP/UDP 服务器正在等待从套接字接收数据时，它在操作完成之前无法处理新的客户端连接和任何其他客户端请求。阻塞套接字会导致网络应用程序性能显著延迟；因此，有必要学习如何使用非阻塞方法来使用 TCP/UDP 套接字执行套接字读取或写入操作。

例如，如果一个网络应用程序试图从两个独立的套接字接收数据，无论哪个套接字就绪，它都可以处理该数据并立即将其发送给另一个对等端。如果使用阻塞套接字实现如下：

```
recv(socket1, ibuffer1, 1024, 0);
recv(socket2, ibuffer2, 1024, 0);
//处理任一缓冲区并将结果发送到输出套接字
//通过套接字发送结果
send(socket, obuffer, strlen(obuffer), 0);
//任务完成后关闭套接字
```

这里，网络应用程序首先尝试从 socket1 读取数据，然后从 socket2 读取数据。即使 socket2 的数据已就绪，应用程序也无法立即处理它。有必要通过轮询两个套接字并检查哪个套接字已准备好进行处理，将它们作为非阻塞套接字处理。

不仅限于这种情况，有时对于独立的操作（如读取和写入操作），也可能在套接字上发生不必要的应用程序阻塞。在这种情况下，对于非阻塞套接字，可以通过轮询检查套接字是否已准备好进行读取或写入，并且可以立即执行相应的就绪操作。

为了处理这些情况，有必要对套接字进行轮询，并使用非阻塞套接字编程执行操作。在下一节关于如何使用轮询函数实现非阻塞套接字编程的内容中，我们将详细讨论合适的实践活动。

## 套接字编程的非阻塞方式

在本节中，我们主要侧重于实践套接字编程的非阻塞方式。我们将学习如何实现非阻塞的 TCP/UDP 服务器，这些服务器以交互方式处理多个客户端，同时在套接字上执行读取或写入操作时不会阻塞。作为非阻塞套接字编程的一部分，我们将学习如何使用 `fcntl` 将阻塞套接字转换为非阻塞套接字以执行读取或写入操作。然后，我们将学习如何使用 `select` 系统调用来轮询阻塞套接字，并执行连接处理以及套接字上的读取或写入操作。



### fcntl 与 select 的用法

默认情况下，所有套接字仅以阻塞模式工作，正如我们在第 8 章“基本网络套接字编程技能”中所讨论的那样。例如，`tcp_bsd` 是一个 TCP 套接字，接下来我们看看如何将其转换为非阻塞套接字。

首先，使用 fcntl 获取套接字描述符的标志，如下所示：

```
int flags = fcntl(tcp_bsd, F_GETFL, 0);
if (flags == -1)
{
perror("fcntl(F_GETFL)");
return -1;
}
```

然后，使用 fcntl 在套接字描述符上设置非阻塞标志，将其转换为非阻塞套接字，如下所示：

```
if (fcntl(tcp_bsd, F_SETFL, flags | O_NONBLOCK) == -1)
{
perror("fcntl(F_SETFL)");
return -1;
}
```

在此示例中，我们将一个 TCP 监听套接字转换为非阻塞套接字，以便以非阻塞模式接受 TCP 客户端的连接。类似地，如果我们想将一个已连接客户端的套接字转换为非阻塞模式，我们应该将其标志设置为非阻塞套接字。

接下来，我们将学习如何轮询套接字以执行连接处理或对套接字进行读写操作。例如，让我们看看如何使用 select 系统调用对非阻塞模式下的 TCP 监听套接字执行读取操作。Select 系统调用接受以下重要参数：

*   要轮询的最大描述符数量，以最大描述符编号表示。
    *   必须更新此值，以避免对已关闭的套接字描述符进行不必要的轮询。

*   读套接字描述符集：包含一组套接字描述符，用于轮询检查是否可以对套接字执行读取操作。必须使用 `FD_SET` 将待轮询读取操作的套接字描述符包含在此集合中。

*   写套接字描述符集：包含一组套接字描述符，用于轮询检查是否可以对套接字执行写入操作。必须使用 `FD_SET` 将待轮询写入操作的套接字描述符包含在此集合中。

*   异常套接字描述符集：包含一组套接字描述符，用于轮询检查套接字上的错误状态。必须使用 `FD_SET` 将待轮询读取错误消息的套接字描述符包含在此集合中。

*   从 select 操作返回前的等待时间。

例如，要轮询两个监听套接字，我们将执行以下任务：

声明读套接字集，如下所示：

```
fd_set rfds;
```

然后，用套接字描述符列表初始化读套接字描述符集：

```
FD_ZERO(&rfds);
FD_SET(tcp_ls[0], &rfds);
FD_SET(tcp_ls[1], &rfds);
```

然后，找出套接字描述符列表中的最大描述符，如下所示：

```
int maxfd = tcp_ls[0]>tcp_ls[1]?tcp_ls[0]:tcp_ls[1];
```

然后，配置轮询操作的最大等待时间，如下所示：

```
struct timeval waitime;
waitime.tv_sec = 1; // 1 秒
waitime.tv_usec = 0;
```

最后，使用带有所有必要参数的 select 进行轮询，如下所示；当任何套接字描述符准备好进行读取操作、超过最大等待时间或轮询操作期间发生任何错误时，它将返回。我们可以按如下方式处理这些情况：

```
int rval = select(maxfd + 1, &rfds, NULL, NULL, &waitime);
if (rval < 0 && errno != EINTR)
{
perror("select error"); exit(EXIT_FAILURE);
}
```

如果轮询成功并从套接字描述符列表中返回了一个就绪的套接字，那么我们可以按如下方式判断哪个套接字描述符已就绪：

```
if (FD_ISSET(tcp_ls[i], &rfds))
{
..执行连接处理任务..
}
if (FD_ISSET(tcp_ls[i], &rfds))
{
..执行连接处理任务..
}
```

接下来，我们将通过以下动手实践活动来练习非阻塞套接字编程。

### 动手实践活动-1

在此动手实践活动中，我们将实现一个非阻塞服务器，并执行以下任务：

*   实现两个以非阻塞模式运行的 TCP 服务器
    *   持续轮询两个 TCP 服务器；当收到任一 TCP 服务器的连接请求时，以非阻塞模式处理该请求。

*   TCP 服务器在收到来自 TCP 客户端的输入消息后，将消息回显给客户端。

*   TCP 服务器以非阻塞模式处理请求。

*   TCP 连接请求和 TCP 客户端的输入均以非阻塞模式处理。

*   我们将使用 netcat TCP 客户端测试 TCP 服务器
    *   使用多个 netcat TCP 客户端测试 TCP 服务器。

*   TCP 客户端应以交错方式生成消息。

注意

作为动手实践活动的一部分，我们使用 netcat 工具来运行 TCP 或 UDP 客户端应用程序。如果未安装，我们可以使用命令 apt-get install netcat 进行安装。

非阻塞 TCP 服务器

1.  我们在 nonbtcp`.c` 中实现此动手实践活动。

2.  首先，包含以下必要的头文件以进行此动手实践活动：

```
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    ```

3.  定义 TCP 服务器端口号和缓冲区大小：

```
    #define SRV_PORT 12345
    #define BUF_SIZE 1024
    ```

4.  定义以下函数，用于将阻塞 TCP 套接字转换为非阻塞 TCP 套接字：

```
    int block2nonblock(int tcp_bsd)
    {
    int flags = fcntl(tcp_bsd, F_GETFL, 0);
    if (flags == -1)
    {
    perror("fcntl(F_GETFL)");
    return -1;
    }
    if (fcntl(tcp_bsd, F_SETFL, flags | O_NONBLOCK) == -1)
    {
    perror("fcntl(F_SETFL)");
    return -1;
    }
    return 0;
    }
    ```

5.  在 main() 中，声明必要的变量以访问 TCP 监听套接字、已连接套接字以及服务器和客户端地址。
    1.  我们假设最多连接两个 TCP 服务器和十个 TCP 客户端（可以更改这些限制）。

2.  定义用于通过缓冲区处理消息、读套接字描述符集以及从轮询活动返回前的等待时间的变量：

```
        int main()
        {
        int tcp_ls[2], tcp_cs[10];
        struct sockaddr_in server[2], client[2];
        socklen_t client_len;
        char buf[1024];
        fd_set rfds;
        struct timeval waitime;
        ```

6.  通过执行以下操作设置两个非阻塞 TCP 服务器：
    1.  创建两个 TCP 套接字。

2.  将套接字配置为非阻塞监听套接字。

3.  为每个服务器配置唯一的服务器协议地址。

4.  将服务器协议地址分别绑定到两个套接字。

5.  在套接字上进行监听。

```
        for(int i=0;i<2;i++)
        {
        tcp_ls[i] = socket(AF_INET, SOCK_STREAM, 0);
        if (tcp_ls[i] < 0)
        {
        perror("socket"); exit(EXIT_FAILURE);
        }
        if (block2nonblock(tcp_ls[i]) < 0)
        {
        close(tcp_ls[i]); exit(EXIT_FAILURE);
        }
        memset(&server[i], 0, sizeof(server[i]));
        server[i].sin_family = AF_INET;
        server[i].sin_addr.s_addr = INADDR_ANY;
        server[i].sin_port = htons(SRV_PORT+i);
        if (bind(tcp_ls[i], (struct sockaddr *)&server[i], sizeof(server[i])) < 0)
        {
        perror("bind"); close(tcp_ls[i]); exit(EXIT_FAILURE);
        }
        if (listen(tcp_ls[i], 5) < 0)
        {
        perror("listen"); close(tcp_ls[i]); exit(EXIT_FAILURE);
        }
        }
        ```

7.  我们假设总共会有十个客户端连接到 TCP 服务器，并初始化这十个连接描述符：

```
    for (int i=0;i<10;i++)
    {
    tcp_cs[i] = -1;
    }
    ```

8.  执行以下任务以轮询两个 TCP 服务器来接受连接并收集已连接客户端的套接字：
    1.  用监听套接字描述符和连接套接字描述符初始化读套接字描述符集以进行轮询。



2.  从所有套接字描述符中找出最大的描述符值。这有助于轮询所有小于或等于该最大描述符的套接字描述符。

3.  将最大轮询等待时间配置为 1 秒，之后`select`将从套接字描述符的轮询中返回。

4.  调用`select`来轮询监听和已连接的套接字描述符。

```
        int c=0;
        while (1)
        {
        FD_ZERO(&rfds);
        int maxfd = tcp_ls[0]>tcp_ls[1]?tcp_ls[0]:tcp_ls[1];
        FD_SET(tcp_ls[0], &rfds);
        FD_SET(tcp_ls[1], &rfds);
        for (int i=0;i= maxfd) maxfd = tcp_cs[i];
        }
        printf("TCP Servers listening on ports 12345 and 12346 ...\n");
        waitime.tv_sec = 1; // 1 second
        waitime.tv_usec = 0;
        int rval = select(maxfd + 1, &rfds, NULL, NULL, &waitime);
        if (rval < 0 && errno != EINTR)
        {
        perror("select error"); exit(EXIT_FAILURE);
        }
        if (rval == 0)
        {
        continue;
        }
        ```

9.  执行以下任务，检查两个监听 TCP 套接字上是否有连接请求就绪：
    1.  通过接受连接，从两个 TCP 服务器收集已连接客户端的套接字描述符。

2.  将阻塞的已连接套接字描述符转换为非阻塞的已连接套接字描述符。

3.  处理接受连接过程中的错误。

```
        for (int i=0;i<2;i++)
        if (FD_ISSET(tcp_ls[i], &rfds))
        {
        client_len = sizeof(client);
        tcp_cs[c] = accept(tcp_ls[i], (struct sockaddr *)&client[i], &client_len);
        if (tcp_cs[c] < 0)
        {
        if (errno == EAGAIN || errno == EWOULDBLOCK)
        {
        ;
        }
        else
        {
        perror("accept");
        exit(EXIT_FAILURE);
        }
        }
        else
        {
        if (block2nonblock(tcp_cs[c]) < 0)
        {
        close(tcp_cs[c]); tcp_cs[c] = -1; continue;
        }
        printf("New connection accepted from %s:%d\n", inet_ntoa(client[i].sin_addr), ntohs(client[i].sin_port));
        c++;
        }
        }
        ```

10. 执行以下任务，检查是否有任何 TCP 客户端的已连接套接字准备好读取数据：
    1.  检查所有十个 TCP 客户端的已连接套接字描述符，看是否准备好读取数据。

2.  如果任何 TCP 客户端连接描述符已就绪，则从该已连接套接字读取数据，并通过将接收到的消息回显给客户端来发送回复。

3.  如果任何 TCP 客户端连接已关闭，则关闭相应的连接描述符，并将其初始化为-1，以避免检查其就绪状态。

4.  处理从 TCP 客户端读取数据时的任何读取错误。

```
        for (int i=0;i<10;i++)
        if (tcp_cs[i] != -1 && FD_ISSET(tcp_cs[i], &rfds))
        {
        ssize_t rcnt = read(tcp_cs[i], buf, sizeof(buf) - 1);
        if (rcnt < 0)
        {
        if (errno == EAGAIN || errno == EWOULDBLOCK)
        {
        // No data available to read yet
        }
        else
        {
        perror("read");
        close(tcp_cs[i]);
        tcp_cs[i] = -1;
        }
        }
        else if (rcnt == 0)
        {
        printf("Client disconnected.\n");
        close(tcp_cs[i]);
        tcp_cs[i] = -1;
        }
        else
        {
        buf[rcnt] = '\0';
        printf("Received from client: %s\n", buf);
        ssize_t wcnt = write(tcp_cs[i], buf, rcnt);
        }
        }
        ```

11. 如果 TCP 服务器退出，则通过关闭两个 TCP 服务器的套接字来结束程序。

```
    }
    close(tcp_ls[0]);
    close(tcp_ls[1]);
    return 0;
    }
    ```

12. 接下来，我们将测试这些非阻塞 TCP 服务器。

13. 使用以下命令启动 TCP 服务器：
    1.  在一个终端中，运行以下命令，并观察两个 TCP 服务器正在监听不同的端口。

2.  在 TCP 客户端连接到这些服务器后，将观察到以下 TCP 客户端消息：

```
        #gcc nonbtcp.c -o nonbtcps
        #./nonbtcps
        TCP Servers listening on ports 12345 and 12346 ...
        New connection accepted from 127.0.0.1:39470
        New connection accepted from 127.0.0.1:39608
        New connection accepted from 127.0.0.1:39472
        New connection accepted from 127.0.0.1:39610
        Received from client: hi
        Received from client: hi
        Received from client: hi
        Received from client: hi
        Received from client: hi
        Received from client: hi
        Received from client: hi
        Received from client: hi
        ```

14. 我们将使用四个 TCP 客户端来测试这两个 TCP 服务器。

15. 再打开四个终端，并启动四个 netcat TCP 客户端：
    1.  在终端一中，运行以下命令：
        1.  发送第一条消息 hi，并观察 TCP 客户端收到 hi

2.  然后，在从客户端发送第二条 hi 消息之前，检查服务器端的消息。

3.  在三个 TCP 客户端连接到服务器后，再从客户端发送第二条消息。

4.  此过程有助于你检查 TCP 客户端和服务器的交错处理是否能在阻塞模式下处理所有 TCP 客户端的消息。

```
            #nc 127.0.0.1 12345
            hi
            hi
            hi
            hi
            ```

2.  在终端二中，运行以下命令：
        1.  在第一个客户端之后，连接第二个 TCP 客户端并逐一发送其消息。

2.  观察客户端是否立即收到回复，无需任何等待。

```
            #nc 127.0.0.1 12346
            hi
            hi
            hi
            hi
            ```

3.  在终端三中，运行以下命令：
        1.  在第二个客户端之后，连接第三个 TCP 客户端并逐一发送其消息。

2.  观察客户端是否立即收到回复，无需任何等待。

```
            #nc 127.0.0.1 12345
            hi
            hi
            hi
            hi
            ```

4.  在终端四中，运行以下命令：
        1.  在第三个客户端之后，连接第三个 TCP 客户端并逐一发送其消息。

2.  观察客户端是否立即收到回复，无需任何等待。

```
            #nc 127.0.0.1 12346
            hi
            hi
            hi
            hi
            ```

从结果中，我们可以观察到两个 TCP 服务器都在无阻塞地处理其 TCP 客户端连接。此外，所有四个 TCP 客户端都能以交错方式与其 TCP 服务器交换消息，且没有任何阻塞。

接下来，让我们进行另一个动手实践活动，内容涉及实现非阻塞 UDP 服务器。



### 动手实践-2

在本动手实践中，我们将实现一个非阻塞服务器，并完成以下任务：

*   实现两个以非阻塞模式运行的 UDP 服务器。
    *   持续轮询这两个 UDP 服务器；当收到任一 UDP 服务器的请求时，以非阻塞模式处理该请求。

*   UDP 服务器在收到来自 UDP 客户端的输入消息后，将该消息回显给客户端。

*   UDP 服务器以非阻塞模式处理请求。

*   我们将使用 netcat UDP 客户端来测试 UDP 服务器。
    *   使用多个 netcat UDP 客户端测试 UDP 服务器。

*   UDP 客户端应以交错方式生成消息。

非阻塞 UDP 服务器

1.  我们在 `nonbudp.c` 文件中实现此动手实践。

2.  首先，包含以下必要的头文件以完成此动手实践：

```
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    ```

3.  定义 TCP 服务器端口号和缓冲区大小：

```
    #define UDP_PORT 12345
    #define BUF_SIZE 1024
    ```

4.  定义以下函数，将阻塞式 TCP 套接字转换为非阻塞式 TCP 套接字：

```
    int block2nonblock(int udp_bsd)
    {
    int flags = fcntl(udp_bsd, F_GETFL, 0);
    if (flags == -1)
    {
    perror("fcntl(F_GETFL)");
    return -1;
    }
    if (fcntl(udp_bsd, F_SETFL, flags | O_NONBLOCK) == -1)
    {
    perror("fcntl(F_SETFL)");
    return -1;
    }
    return 0;
    }
    ```

5.  在 `main()` 函数中，声明必要的变量以访问 UDP 套接字、服务器和客户端地址、缓冲区、读套接字描述符集以及等待时间：

```
    int main()
    {
    int uds[2];
    struct sockaddr_in server[2], client[2];
    socklen_t client_len = sizeof(client[0]);
    char buf1[BUF_SIZE];
    char buf2[BUF_SIZE];
    int maxsd, rval;
    fd_set rfds;
    ```

6.  通过执行以下步骤设置两个 UDP 服务器：
    1.  创建两个 UDP 套接字。

2.  将它们配置为非阻塞监听套接字。

3.  配置服务器协议地址。

4.  将服务器协议地址与套接字绑定。

```
        for (int i=0;i<2;i++)
        {
        uds[i] = socket(AF_INET, SOCK_DGRAM, 0);
        if (uds[i] < 0)
        {
        perror("UDP socket creation failed");
        exit(EXIT_FAILURE);
        }
        if (block2nonblock(uds[i]) < 0)
        {
        close(uds[i]); exit(EXIT_FAILURE);
        }
        memset(&server[i], 0, sizeof(server[i]));
        server[i].sin_family = AF_INET;
        server[i].sin_addr.s_addr = INADDR_ANY;
        server[i].sin_port = htons(UDP_PORT+i);
        if (bind(uds[i], (struct sockaddr *)&server[i], sizeof(server[i])) < 0)
        {
        perror("UDP socket bind failed");
        exit(EXIT_FAILURE);
        }
        }
        ```

7.  执行以下任务，轮询两个 UDP 服务器以接受连接并从已连接客户端的套接字读取数据：
    1.  初始化读套接字描述符。

2.  找出所有套接字描述符中的最大描述符值。这有助于轮询所有小于或等于该最大描述符的套接字描述符。

3.  在 `select` 从套接字描述符轮询返回之前，将最大等待时间配置为 1 秒。

4.  调用 `select` 来轮询 UDP 套接字描述符。

```
        printf("UDP servers are waiting on port numbers 12345 and 12346\n");
        while (1)
        {
        FD_ZERO(&rfds); // 清空套接字集
        FD_SET(uds[0], &rfds); // 添加 UDP 套接字
        FD_SET(uds[1], &rfds); // 添加 UDP 套接字
        maxsd = (uds[0] > uds[1]) ? uds[0] : uds[1];
        rval = select(maxsd + 1, &rfds, NULL, NULL, NULL);
        if ((rval < 0) && (errno != EINTR))
        {
        perror("select error");
        }
        ```

8.  执行以下任务，检查是否有任何 UDP 服务器套接字准备好读取数据：
    1.  检查两个 UDP 服务器套接字描述符是否准备好读取数据。

2.  如果任何描述符已就绪，则从相应的套接字读取数据，并通过回显接收到的消息来发送回复。

3.  处理任何读取错误。

```
        if (FD_ISSET(uds[0], &rfds))
        {
        int n = recvfrom(uds[0], buf1, BUF_SIZE, 0, (struct sockaddr *)&client[0], &client_len);
        if (n < 0)
        {
        perror("UDP recvfrom failed");
        exit(EXIT_FAILURE);
        }
        buf1[n] = '\0';
        printf("Received UDP message from %s:%d: %s\n", inet_ntoa(client[0].sin_addr), ntohs(client[0].sin_port), buf1);
        sendto(uds[0], buf1, strlen(buf1), 0, (const struct sockaddr *)&client[0], client_len);
        }
        if (FD_ISSET(uds[1], &rfds))
        {
        int n = recvfrom(uds[1], buf2, BUF_SIZE, 0, (struct sockaddr *)&client[1], &client_len);
        if (n < 0)
        {
        perror("UDP recvfrom failed");
        exit(EXIT_FAILURE);
        }
        buf2[n] = '\0';
        printf("Received UDP message from %s:%d: %s\n", inet_ntoa(client[1].sin_addr), ntohs(client[1].sin_port), buf2);
        sendto(uds[1], buf2, strlen(buf2), 0, (const struct sockaddr *)&client[1], client_len);
        }
        }
        ```

9.  通过关闭两个 UDP 服务器的套接字来结束程序。

```
    close(uds[0]);
    close(uds[1]);
    return 0;
    }
    ```

10.  接下来，我们将测试这些非阻塞 UDP 服务器。

11.  使用以下命令启动 UDP 服务器：
    1.  在一个终端中，运行以下命令并观察两个 UDP 服务器正在监听不同的端口。

2.  在 UDP 客户端连接到这些服务器后，将观察到以下 TCP 客户端消息：

```
        #gcc nonbudp.c -o nonbudps
        #./nonbudps
        UDP servers are waiting on port numbers 12345 and 12346
        Received UDP message from 127.0.0.1:49240: hi
        Received UDP message from 127.0.0.1:38464: hi
        Received UDP message from 127.0.0.1:38464: hi
        Received UDP message from 127.0.0.1:49240: hi
        ```

12.  再打开两个终端，启动两个 netcat UDP 客户端：
    1.  在终端一中，运行以下命令：
        1.  发送第一条消息 hi，并观察 UDP 客户端收到 hi。

2.  然后，在发送第二条 hi 消息之前，检查服务器端的消息。

3.  在第二个 UDP 客户端交换其第一条消息后，从该客户端发送第二条消息。

4.  此过程有助于您检查 UDP 客户端和服务器的交错处理能力，即服务器能够以阻塞模式处理所有 UDP 客户端的消息。

13.  再打开两个终端，启动两个 UDP 客户端：
    1.  在终端一中，运行以下命令：

2.  观察客户端立即收到回复，无需任何等待。

```
        #nc -u 127.0.0.1 12345
        hi
        hi
        hi
        hi
        ```

3.  接下来，在终端二中，运行以下命令以启动另一个 UDP 客户端：

4.  观察客户端立即收到回复，无需任何等待。

```
        #nc -u 127.0.0.1 12346
        hi
        hi
        hi
        hi
        ```

从结果中，我们可以观察到两个 UDP 服务器都在无阻塞地处理它们的连接。此外，两个 UDP 客户端能够以交错方式与它们的 UDP 服务器交换消息，而没有任何阻塞。

接下来，我们将学习如何处理 TCP 服务器的可靠性问题。



## 处理 TCP 客户端-服务器性能与可靠性问题

在本节中，我们将学习如何在套接字编程中处理影响 TCP 客户端-服务器交换的可靠性和性能问题。主要将处理以下影响数据交换性能及可靠性的重要问题：

*   **TCP 服务器崩溃**：在运行 TCP 客户端-服务器应用程序时，服务器崩溃事件很常见。处理服务器崩溃最常用的解决方案是快速重启服务器。对于 TCP 服务器而言，通常它们会使用唯一的协议地址（IP+端口）运行。此外，为了并行处理多个 TCP 客户端，有必要使用多进程或多线程来生成多个 TCP 服务器。
    *   在这种情况下，当子进程处理各自的 TCP 客户端时，如果某个子进程崩溃，父进程可以通过等待子进程的终止状态来处理这些问题。而且，子进程崩溃不会影响整个服务器的处理任务。但如果父进程崩溃，则可能导致整个服务器宕机，无法再处理任何客户端；这会导致 TCP 服务器性能低下。如果父进程终止，则必须快速重启 TCP 服务器。然而，在服务器重启期间，会存在协议地址重用问题，即无法将新 TCP 套接字绑定到原有地址。这是因为该协议地址正被子进程使用。为了在套接字编程中处理这个特定问题，我们应该使用 `SO_REUSEADDR` 选项设置 TCP 服务器套接字。这样，即使该地址正被其他进程使用，也可以使用现有协议地址通过新套接字重启 TCP 服务器。
        *   在本节中，我们将进行一项相关的动手实践活动，展示如何在服务器崩溃时重启，而不会出现任何协议地址重用问题。

*   **TCP 客户端崩溃**：在运行 TCP 客户端-服务器时，另一个常见问题是 TCP 客户端崩溃。当 TCP 客户端退出或崩溃时，TCP 服务器有必要识别这一情况。因为 TCP 服务器会为处理每个 TCP 客户端预留套接字资源，以提供可靠的数据传输。如果 TCP 服务器忽略客户端崩溃，可能会导致严重的性能问题，例如因缺乏套接字资源而无法处理更多 TCP 客户端。因此，TCP 服务器有必要识别客户端崩溃。此外，TCP 服务器还有必要识别空闲的 TCP 客户端，通过关闭空闲客户端连接来优化管理服务器资源。
    *   在套接字编程中，TCP 服务器可以通过检查发送和接收操作中的错误来处理客户端崩溃问题。
        *   在本节中，我们将进行一项相关的动手实践活动，以识别空闲的 TCP 客户端。

*   此外，为了根据 TCP 客户端-服务器需求识别空闲客户端，可以借助保活探测消息来轮询空闲客户端。要在套接字编程中使用此功能，我们应该使用 `SO_KEEPALIVE` 选项设置 TCP 套接字，并配置必要的参数。
        *   在本节中，我们将进行一项相关的动手实践活动，以识别空闲的 TCP 客户端。

*   **TCP 连接、发送和接收错误**：当 TCP 客户端-服务器应用程序交换数据时，还有必要识别各种可能的错误并以可靠的方式处理它们。例如，在数据交换过程中，某个 TCP 对等端可能退出或崩溃，从而导致连接重置或连接关闭错误。有必要识别这些错误并优雅地处理它们；否则，可能导致另一个对等端崩溃或不必要的数据传输。
    *   在本节中，我们将进行一项相关的动手实践活动，以识别可能的错误以及如何在套接字编程中优雅地处理它们。

*   **应用层可靠交付确认**：这是 TCP 客户端-服务器应用程序数据交换过程中的另一个重要问题。尽管 TCP 协议承诺可靠的数据交换，但这仅限于协议层面。当一个 TCP 对等端以可靠方式向另一个对等端发送数据时，这意味着数据仅被传递到了对端 TCP 套接字缓冲区。但运行在对端 TCP 套接字之上的 TCP 应用程序尚未读取这些数据。这意味着要确认 TCP 应用程序已完全从套接字缓冲区读取数据，TCP 服务器应用程序应显式检查。否则，可能会导致在 TCP 应用层确认可靠交付方面的可靠性问题。在套接字编程中，可以通过发送应用层 ACK 来解决此问题，另一方可以等待接收这些应用层 ACK。
    *   在本节中，我们将进行一项相关的动手实践活动，以在套接字编程中优雅地识别应用层的可靠交付。



### 可靠的 TCP 服务器与客户端

为了处理 TCP 服务器的以下可靠性问题，我们首先通过启用重要的套接字选项并处理与连接管理和数据交换相关的错误来实现 TCP 服务器：

*   **在崩溃时无缝重启 TCP 服务器**
    *   配置 `SO_REUSEADDR` 选项，通过重用 TCP 服务器协议地址来实现 TCP 服务器的无缝重启。

*   **检查空闲 TCP 客户端的状态**
    *   配置 `SO_KEEPALIVE` 选项以轮询空闲的 TCP 客户端，并了解 TCP 客户端的存活状态。

*   **确认 TCP 客户端应用程序读取了完整数据**
    *   关闭写操作并检查 TCP 客户端是否读取了完整数据。

*   **处理 TCP 客户端的连接中途终止错误**
    *   处理 TCP 客户端的正常连接关闭流程。

*   **处理因崩溃导致的 TCP 客户端终止。**

可靠的 TCP 服务器

1.  我们在 `rtcps.c` 中实现此动手练习。

2.  首先包含以下必要的头文件以进行此动手练习：

```
    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <sys/types.h>
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <netinet/tcp.h>
    #include <arpa/inet.h>
    #include <errno.h>
    #include <sys/wait.h>
    ```

3.  在 `main` 函数中，我们执行以下操作：
    1.  分配特定的服务器端口

2.  为消息处理定义特定的缓冲区大小

3.  创建一个 TCP 套接字并将其绑定到一个唯一的服务器协议地址（IP+端口）

```
        #define BUF_SIZE 1024
        #define PORT 12345
        int main()
        {
        int tcp_ls, tcpc_cs;
        struct sockaddr_in server, client;
        socklen_t slen;
        FILE *fptr;
        char buf[BUF_SIZE];
        tcp_ls = socket(AF_INET, SOCK_STREAM, 0);
        if (tcp_ls < 0)
        {
        perror("Socket creation failed");
        exit(EXIT_FAILURE);
        }
        ```

4.  设置 `SO_REUSEADDR` 选项，以便在服务器因崩溃重启时，能够将协议地址重新绑定到服务器套接字：

```
    int sopt = 1;
    socklen_t soplen = sizeof(sopt);
    if (setsockopt(tcp_ls, SOL_SOCKET, SO_REUSEADDR, &sopt, soplen) < 0)
    {
    perror("setsockopt(SO_REUSEADDR) failed");
    exit(EXIT_FAILURE);
    }
    ```

5.  设置 `SO_KEEPALIVE` 选项，通过配置以下参数来探测空闲客户端以检查其存活状态：
    1.  `TCP_KEEPIDLE`：发送第一个保活探测前的等待时间。

2.  `TCP_KEEPCNT`：在声明客户端死亡前需要发送的保活探测次数。这意味着如果 TCP 客户端对这些探测中的任何一个没有响应，TCP 服务器就会确认客户端已死亡并关闭客户端连接。

3.  `TCP_KEEPINTVL`：连续发送保活探测消息之间的时间间隔。

```
        if (setsockopt(tcp_ls, SOL_SOCKET, SO_KEEPALIVE, &sopt, soplen) < 0)
        {
        perror("Error setting SO_KEEPALIVE");
        close(tcp_ls);
        exit(EXIT_FAILURE);
        }
        printf("SO_KEEPALIVE enabled.\n");
        sopt = 10;
        if (setsockopt(tcp_ls, IPPROTO_TCP, TCP_KEEPIDLE, &sopt, soplen) < 0)
        {
        perror("Error setting TCP_KEEPIDLE");
        close(tcp_ls);
        exit(EXIT_FAILURE);
        }
        printf("TCP_KEEPIDLE set to %d seconds.\n", sopt);
        sopt = 1;
        if (setsockopt(tcp_ls, IPPROTO_TCP, TCP_KEEPCNT, &sopt, soplen) < 0)
        {
        perror("Error setting TCP_KEEPCNT");
        close(tcp_ls);
        exit(EXIT_FAILURE);
        }
        printf("TCP_KEEPCNT set to %d probes.\n", sopt);
        sopt = 1;
        if (setsockopt(tcp_ls, IPPROTO_TCP, TCP_KEEPINTVL, &sopt, soplen) < 0)
        {
        perror("Error setting TCP_KEEPINTVL");
        close(tcp_ls);
        exit(EXIT_FAILURE);
        }
        printf("TCP_KEEPINTVL set to %d seconds.\n", sopt);
        bzero(&server, sizeof(server));
        ```

6.  配置 TCP 服务器协议地址并将其绑定到 TCP 套接字：

```
    server.sin_family = AF_INET;
    server.sin_addr.s_addr = INADDR_ANY; // 监听所有可用接口
    server.sin_port = htons(PORT);     // 将端口转换为网络字节序
    if (bind(tcp_ls, (const struct sockaddr *)&server, sizeof(server)) < 0)
    {
    perror("Socket binding failed");
    close(tcp_ls);
    exit(EXIT_FAILURE);
    }
    ```

7.  在 TCP 套接字上监听：

```
    if (listen(tcp_ls, 10) < 0)
    {
    perror("Listen failed");
    close(tcp_ls);
    exit(EXIT_FAILURE);
    }
    printf("Server listening on port %d...\n", PORT);
    slen = sizeof(client);
    printf("Parent PS server PID:%d\n",getpid());
    ```

8.  TCP 服务器在一个无限循环中等待接受来自 TCP 客户端的连接请求：

```
    while (1)
    {
    tcpc_cs = accept(tcp_ls, (struct sockaddr *)&client, &slen);
    if (tcpc_cs < 0)
    {
    perror("Accept failed");
    close(tcp_ls);
    exit(EXIT_FAILURE);
    }
    printf("Connection accepted from %s:%d\n", inet_ntoa(client.sin_addr), ntohs(client.sin_port));
    ```

9.  使用一个新的子进程处理每个 TCP 客户端请求，以发送 `sample.txt` 文件的全部内容（在其中包含任意示例文本）：
    1.  处理连接错误。

2.  以可靠的方式处理连接关闭。

3.  处理连接重置错误。

```
        if (fork()==0)
        {
        close(tcp_ls);
        fptr = fopen("sample.txt", "r");
        if (fptr == NULL)
        {
        printf("Error: Could not open file.\n");
        return 1;
        }
        bzero(buf, BUF_SIZE);
        ssize_t rcnt = recv(tcpc_cs, buf, sizeof(buf) - 1,0);
        if (rcnt < 0)
        {
        perror("Receive failed");
        exit(1);
        }
        while (fgets(buf, BUF_SIZE, fptr) != NULL)
        {
        int sc;
        sc=send(tcpc_cs, buf, strlen(buf),0);
        if (errno==ECONNRESET)
        {
        perror("Peer closed the connection");
        exit(1);
        }
        printf("Sent: %s %d\n", buf, sc);
        }
        ```

4.  发送完整个文件内容后，在关闭客户端套接字之前，确认 TCP 客户端应用程序是否收到了全部内容并显示确认消息：

```
        printf("File closed\n");
        shutdown(tcpc_cs,SHUT_WR);
        bzero(buf, BUF_SIZE);
        ssize_t bytes_received = recv(tcpc_cs, buf, sizeof(buf), 0);
        if (bytes_received == 0)
        {
        printf("Client successfully closed.\n");
        }
        fclose(fptr);
        }
        ```

5.  等待子进程退出并在父进程中收集返回状态：

```
        else
        {
        close(tcpc_cs);
        int stat;
        waitpid(-1,&stat,WNOHANG);
        }
        }
        ```

10. 服务器退出时，关闭 TCP 套接字以释放套接字资源：

```
    close(tcp_ls);
    return 0;
    }
    ```

我们将在后续的动手练习中测试此 TCP 服务器，以处理服务器重启、空闲客户端、客户端连接错误，并确认 TCP 客户端应用程序读取了完整数据。

接下来，我们将实现以下 TCP 客户端应用程序来测试上述可靠的 TCP 服务器。我们在 TCP 客户端中执行以下任务：

*   TCP 客户端连接到 TCP 服务器
    *   发送一条示例消息。

*   等待并从服务器接收 `sample.txt` 的内容。

*   在从服务器接收完完整内容后退出。

可靠的 TCP 客户端

1.  我们在 `rtcpc.c` 中实现此动手练习。

2.  首先包含以下必要的头文件以进行此动手练习：

```
    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <sys/types.h>
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    ```

3.  在 `main` 函数中，我们执行以下操作：
    1.  定义服务器 IP 和端口

2.  为消息处理定义特定的缓冲区大小

3.  创建一个 TCP 套接字

4.  定义一个 TCP 服务器地址结构并分配服务器 IP 和端口



```
        #define PORT_NUMBER 12345
        #define SERVER_IP_ADDRESS "127.0.0.1"
        #define BUF_SIZE 1024
        int main()
        {
        int tcp_cs;
        struct sockaddr_in server_address;
        char buf[BUF_SIZE];
        tcp_cs = socket(AF_INET, SOCK_STREAM, 0);
        if (tcp_cs == -1)
        {
        perror("Error creating socket");
        exit(EXIT_FAILURE);
        }
        server_address.sin_family = AF_INET;
        server_address.sin_port = htons(PORT_NUMBER);
        server_address.sin_addr.s_addr = inet_addr(SERVER_IP_ADDRESS);
        ```

4.  连接到 TCP 服务器：

```
    if (connect(tcp_cs, (struct sockaddr *)&server_address, sizeof(server_address)) == -1)
    {
    perror("Error connecting to server");
    exit(EXIT_FAILURE);
    }
    printf("Connected to server %s:%d\n", SERVER_IP_ADDRESS, PORT_NUMBER);
    ```

5.  发送一条示例消息，以从 TCP 服务器接收 sample.txt 的内容：

```
    printf("Enter sample text\n");
    scanf("%s",buf);
    if (send(tcp_cs, buf, strlen(buf), 0) == -1)
    {
    perror("Error sending data");
    exit(EXIT_FAILURE);
    }
    printf("Sent: %s\n", buf);
    ```

6.  循环等待，从 TCP 服务器接收内容：

```
    while(1)
    {
    ssize_t rcnt = recv(tcp_cs, buf, sizeof(buf) - 1, 0);
    if (rcnt == -1)
    {
    perror("Error receiving data");
    exit(EXIT_FAILURE);
    }
    if (rcnt == 0)
    {
    perror("closing connection");
    break;
    }
    buf[rcnt] = '\0';
    printf("Received: %s %d\n", buf,rcnt);
    }
    ```

7.  从服务器接收内容后，关闭套接字以释放资源：

```
    close(tcp_cs);
    return 0;
    }
    ```

将此 TCP 客户端应用程序保存为 `rtcp.c`，以便与可靠的 TCP 服务器（`rtcps.c`）进行测试。

我们将把这个 TCP 客户端应用程序与可靠的 TCP 服务器一起使用，来进行以下动手实践活动。

### 动手实践活动-1

在此动手实践活动中，我们将使用 `rtcps.c` 和 `rtcpc.c` 来执行以下任务：

*   启动一个可靠的 TCP 服务器。

*   启动一个 TCP 客户端并连接到服务器，开始接收 `sample.txt` 的内容。

*   在从 TCP 服务器子进程接收数据时：
    *   使主 TCP 服务器父进程崩溃。
        *   杀死父进程以模拟服务器崩溃。

    *   杀死进程后，重新启动 TCP 服务器，并观察 TCP 服务器能否成功重启并处理新的 TCP 客户端连接。

以可靠的方式重启 TCP 服务器

1.  首先，修改 `rtcpc.c` 中的以下几行代码：
    1.  在从 TCP 服务器接收数据时加入 `sleep(1)`，以便留出更多时间接收数据。你也可以设置更大的 sleep 值用于测试。

    2.  在接收数据期间，可以杀死 TCP 服务器父进程。

2.  注释掉 `rtcps.c` 中与 `SO_KEEPALIVE` 相关的代码。

3.  使用以下命令编译并创建可靠 TCP 服务器（`rctps.c`）的可执行文件：

    ```
    #gcc rtcps.c -o rs
    ```

4.  然后，使用以下命令启动 TCP 服务器：
    1.  记下父进程 ID（以粗体标记），以便后续杀死它。

        ```
        # ./rs
        SO_REUSEADDR enabled.
        Server listening on port 12346...
        Parent PS server:13167
        ```

5.  接下来，在一个新终端中使用以下命令，通过 TCP 客户端（`rtcpc.c`）可执行文件测试 TCP 服务器：

    ```
    #gcc rtcpc.c -o rc
    #./rc
    Connected to server 127.0.0.1:12346
    Enter sample text
    Get
    ```

6.  一旦你输入示例文本，TCP 客户端就会开始从 TCP 服务器接收数据。

7.  在从 TCP 服务器接收数据时，执行以下操作：
    1.  打开一个新终端并杀死父进程。

    2.  观察 TCP 客户端是否能够从子进程接收 `sample.txt`。

        ```
        #sudo kill -9 13167
        ```

    3.  然后，使用以下命令从其可执行文件重新启动 TCP 服务器：
        *   观察 TCP 服务器是否成功重启。

            ```
            # ./rs
            SO_REUSEADDR enabled.
            Server listening on port 12346...
            Parent PS server:14040
            ```

8.  打开一个新终端，并通过连接一个新的 TCP 客户端进行测试，如下所示：

    ```
    #./rc
    Connected to server 127.0.0.1:12346
    Enter sample text
    Get
    ```

从这些结果中，我们可以观察到，使用套接字地址重用选项，即使其地址已被子进程使用，也可以使用相同的协议地址重启 TCP 服务器。在不使用 `SO_REUSEADDR` 选项的情况下进行此动手实践活动，并观察服务器崩溃后重启 TCP 服务器是否会失败。

接下来，我们将使用 `rtcps.c` 和 `rtcpc.c` 进行另一项动手实践活动，以检查空闲 TCP 客户端的状态。



### 动手实践-2

在本动手实践中，我们将通过执行以下任务，在检查空闲 TCP 客户端状态的场景下测试可靠的 TCP 服务器：

*   使用 SO_KEEPALIVE 选项启动可靠的 TCP 服务器

*   将一个 TCP 客户端连接到可靠的 TCP 服务器
    *   在等待从 TCP 客户端输入示例文本时
        *   不要输入任何文本

        *   打开一个新终端并启动 Wireshark 工具，用于观察 TCP 保活探测报文和确认报文

注意

作为本动手实践的一部分，请检查 Wireshark 工具是否已安装。Wireshark 对于检查网络流量非常有用；在我们的动手实践中，我们将检查 TCP 客户端和服务器应用程序之间的 TCP 数据交换。如果未安装，可以使用以下命令进行安装：sudo apt-get install Wireshark。

检查空闲 TCP 客户端状态

1.  取消注释 rtcps.c 中与 SO_KEEPALIVE 相关的代码：

2.  使用以下命令编译并创建可靠 TCP 服务器（rctps.c）的可执行文件：

    ```
    #gcc rtcps.c -o rs
    ```

3.  然后，使用以下命令启动 TCP 服务器：

    ```
    # ./rs
    SO_REUSEADDR enabled.
    Server listening on port 12346...
    Parent PS server:13167
    ```

4.  接下来，在一个新终端中使用以下命令，通过 TCP 客户端（rtcpc.c）可执行文件测试 TCP 服务器：

    ```
    #gcc rtcpc.c -o rc
    #./rc
    Connected to server 127.0.0.1:12346
    Enter sample text
    ```

5.  不要输入任何消息，打开一个新终端并执行以下操作：
    1.  现在 TCP 客户端处于空闲状态；因此，我们的 TCP 服务器会使用 TCP 保活消息对其进行探测。

    2.  使用以下命令启动 Wireshark 工具，并选择环回接口来捕获流量，以便检查 TCP 客户端和服务器的数据交换：

        `#sudo wireshark`

        ![Wireshark 应用程序界面的截图。顶部区域显示一条欢迎消息。下方有一个“捕获”部分，包含一个用于选择捕获过滤器的下拉菜单和另一个用于显示所有接口的下拉菜单。接口列表包括“eno1”（带有网络活动图形表示）、“环回：lo”和“any”。](img/652338_1_En_9_Figa_HTML.jpg)

    3.  然后，在过滤器选项卡中输入 tcp.analysis.keep_alive，以监控空闲 TCP 客户端和可靠 TCP 服务器之间的探测报文交换（如下方截图所示）。

        `#sudo wireshark`

        ![网络分析工具界面的截图，显示过滤器为“tcp.analysis.keep_alive”。下方的表格显示了网络数据包详情，列包括序号、时间、源地址、目的地址、协议、长度和信息。条目列出了 TCP 数据包，源和目的 IP 地址为 127.0.0.1，协议为 TCP，信息指示为“TCP Keep-Alive”。上方的工具栏包含用于文件操作和分析工具的各种图标。](img/652338_1_En_9_Figb_HTML.jpg)

从 Wireshark 的结果中，我们可以观察到我们的可靠 TCP 服务器正在通过发送 KEEP ALIVE 消息来探测空闲的 TCP 客户端。

接下来，我们将使用 rtcps.c 和 rtcpc.c 进行另一个动手实践，以检查 TCP 客户端连接关闭错误，并确认 TCP 客户端应用程序已完全读取数据。

### 动手实践-3

在本动手实践中，我们将通过执行以下任务，在 TCP 客户端连接错误以及确认 TCP 客户端应用程序已接收数据的场景下测试可靠的 TCP 服务器：

*   TCP 客户端连接到可靠的 TCP 服务器。

*   在数据交换过程中，TCP 客户端在仅接收到部分数据后退出。
    *   然后，我们的可靠 TCP 服务器检测到这一情况并停止发送后续数据。

*   接下来，我们测试以下场景：
    *   TCP 客户端从可靠 TCP 服务器接收完整数据，然后休眠一秒钟后退出。

    *   我们的可靠 TCP 服务器在收到 TCP 客户端应用程序连接关闭确认后，仅确认 TCP 客户端应用程序已完全读取数据。

处理 TCP 客户端连接错误并确认客户端应用程序已读取数据

1.  首先，在 rtcpc`.c` 中包含以下代码行，以便在接收到部分数据后退出：`exit(1);`

2.  使用以下命令编译并创建可靠 TCP 服务器（rctps.c）的可执行文件：

    ```
    #gcc rtcps.c -o rs
    ```

3.  然后，使用以下命令启动 TCP 服务器：

    ```
    # ./rs
    SO_REUSEADDR enabled.
    Server listening on port 12346...
    Parent PS server:13167
    ..
    abcdefghijklmno 10000
    Peer closed the connection: Connection reset by peer
    ```

4.  接下来，在一个新终端中使用以下命令，通过 TCP 客户端（rtcpc.c）可执行文件测试 TCP 服务器：

    ```
    #gcc rtcpc.c -o rc
    #./rc
    Connected to server 127.0.0.1:12346
    Enter sample text
    Get
    ..
    ```

5.  在 TCP 客户端运行的终端中观察，它会在接收到部分数据后退出。

6.  从 TCP 服务器运行的终端中观察，它会通过显示连接重置消息（`Peer closed the connection: Connection reset by peer`）来确认中间连接终止。

7.  停止 TCP 服务器并重新启动 TCP 服务器：

    ```
    # ./rs
    SO_REUSEADDR enabled.
    Server listening on port 12346...
    Parent PS server:14040
    ..
    abc 10000
    File closed
    Client successfully closed
    ```

8.  接下来，在一个新终端中使用以下命令，通过 TCP 客户端（rtcpc.c）可执行文件测试 TCP 服务器：

    ```
    #gcc rtcpc.c -o rc
    #./rc
    Connected to server 127.0.0.1:12346
    Enter sample text
    Hi
    ..
    abcdefghijklmnopqrstuvwxyz
    abc 159
    closing connection: Success
    ```

9.  从 TCP 客户端运行的终端中观察，TCP 客户端在从 TCP 服务器接收到完整数据后一秒钟退出，并显示：（**closing connection: Success**）

10.  从 TCP 服务器运行的终端中观察，TCP 服务器仅在 TCP 客户端连接成功后显示以下消息：（**Client successfully closed**`）`

从结果中可以观察到，当 TCP 客户端崩溃时，我们的可靠 TCP 服务器会停止发送数据。然后，只有当客户端在读取完所有数据后退出时，TCP 服务器才会确认 TCP 客户端已接收到完整数据。

接下来，让我们学习并实践如何使用套接字选项实现一个可靠的 UDP 服务器，以处理容错和负载均衡活动。



## 处理 UDP 客户端-服务器性能与可靠性问题

在本节中，我们将学习与 UDP 服务器相关的以下重要特性的实现。

*   **可靠性**：有必要设置多个 UDP 服务器来处理网络中 UDP 服务器的故障。在本节中，我们将学习如何使用内核支持的默认特性（例如将请求均匀分发给 UDP 服务器）来实现可靠的 UDP 服务器。具体来说，通过在 UDP 套接字上启用 `SO_REUSEPORT` 选项，内核允许多个 UDP 服务器使用相同的协议地址运行。因此，可以运行多个 UDP 服务器来实现可靠性特性。

*   **负载均衡**：使用 `SO_REUSEPORT` 并运行多个 UDP 服务器，除了可靠性特性之外，还可以借助内核将 UDP 客户端的消息分发到多个 UDP 服务器，从而实现 UDP 服务器之间的负载均衡。此外，内核以轮询方式在多个 UDP 服务器之间分发这些数据包。

*   **广播应用**：通常，无法通过套接字发送广播消息。然而，通过启用 `SO_BROADCAST` 选项，UDP 套接字可用于发送广播消息。在本节中，我们将学习如何实现处理广播消息的示例 UDP 服务器和发送广播消息的 UDP 客户端。

在本节中，我们将通过以下动手实践活动来学习这些特性。

### 动手实践活动-1

在此动手实践活动中，我们将通过执行以下任务，学习如何使用 `SO_REUSEPORT` 选项为 UDP 服务器启用容错和负载均衡特性：

*   实现一个带有 `SO_REUSEPORT` 选项的 UDP 服务器，它执行以下活动：
    *   接收来自 UDP 客户端的消息，并作为回复，将相同的消息回显回去。

*   我们使用 `netcat` UDP 客户端测试此 UDP 服务器。

*   我们分两个阶段进行此动手实践活动：在第一阶段，我们通过执行以下任务测试 UDP 服务器的可靠性：
    *   启动两个 UDP 服务器（server-1 和 server-2）。

*   启动两个 UDP 客户端（client-1 和 client-2）：client-1 与 server-1 交换消息，client-2 与 server-2 交换消息。

*   随后，停止其中一个 UDP 服务器（server-2），并观察 client-2 无缝地开始与 server-1 进行消息交换。

*   在第二阶段，我们通过执行以下任务测试 UDP 服务器的负载均衡：
    *   启动两个 UDP 服务器（server-1 和 server-2）。

*   启动四个 UDP 客户端（client-1 到 client-4）。

*   在 UDP 客户端和服务器之间交换消息时，我们可以观察到如下负载分布：
        *   观察到两个客户端自动与 server-1 交换消息，另外两个客户端自动与 server-2 交换消息。

可靠的 UDP 服务器（第一阶段）

1.  我们在 `rudps.c` 文件中实现此动手实践活动。

2.  首先，包含以下必要的头文件以进行此动手实践活动：

```
    include 
    #include 
    #include 
    #include 
    #include 
    #include 
    ```

3.  定义 UDP 服务器端口号和缓冲区大小：

```
    #define SRV_PORT 12345
    #define BUF_SIZE 1024
    ```

4.  在 `main()` 函数中，创建一个 UDP 套接字：

```
    int main()
    {
    int ufd;
    struct sockaddr_in server, client;
    char buf[BUF_SIZE];
    if ((ufd = socket(AF_INET, SOCK_DGRAM, 0)) < 0)
    {
    perror("Socket creation error");
    exit(EXIT_FAILURE);
    }
    ```

5.  设置套接字选项并在 UDP 套接字上重用端口；这有助于启动多个具有相同协议地址（IP+端口）的 UDP 服务器：

```
    int optval = 1;
    socklen_t optlen = sizeof(optval);
    if (setsockopt(ufd, SOL_SOCKET, SO_REUSEPORT, &optval, optlen) < 0)
    {
    perror("Set REUSE port option error");
    exit(EXIT_FAILURE);
    }
    ```

6.  然后，设置 UDP 服务器协议地址（IP+端口）并将协议地址与 UDP 套接字绑定：

```
    memset(&server, 0, sizeof(server));
    server.sin_family = AF_INET;
    server.sin_addr.s_addr = INADDR_ANY;
    server.sin_port = htons(SRV_PORT);
    if (bind(ufd, (const struct sockaddr *)&server, sizeof(server)) < 0)
    {
    perror("bind error");
    exit(EXIT_FAILURE);
    }
    ```

7.  执行以下任务以接收 UDP 客户端的消息并发送回复：
    1.  持续执行以下操作：
        1.  等待接收来自 UDP 客户端的消息。

2.  然后，向 UDP 客户端发送回复，回显相同的消息。

```
            socklen_t len;
            ssize_t mlen;
            printf("UDP Server listening on port %d...\n", SRV_PORT);
            while (1)
            {
            len = sizeof(client);
            mlen = recvfrom(ufd, (char *)buf, BUF_SIZE - 1, 0,
            (struct sockaddr *)&client, &len);
            if (mlen < 0)
            {
            perror("recvfrom error");
            exit(EXIT_FAILURE);
            }
            buf[mlen] = '\0';
            printf("Client message from %s:%d: %s\n",
            inet_ntoa(client.sin_addr), ntohs(client.sin_port), buf);
            char msg[BUF_SIZE];
            printf("Server Message:\n");
            scanf("%s",msg);
            strcat(msg,"\n");
            msg[strlen(msg)]='\0';
            sendto(ufd, (const char *)msg, strlen(msg), 0,
            (const struct sockaddr *)&client, len);
            }
            close(ufd);
            return 0;
            }
            ```



8.  使用以下命令编译并创建 `rudps.c` 的可执行文件：

```
    #gcc rudps.c -o rudps
    ```

9.  在两个独立的终端中启动两个 UDP 服务器：
    1.  在终端一中，运行以下命令：

```
        #./rudps
        UDP Server listening on port 12345...
        Client message from 127.0.0.1:40267: hi
        Server Message:
        hi
        Client message from 127.0.0.1:37989: hello
        Server Message:
        hello
        ```

2.  在终端二中，运行以下命令：

```
        #./rudps
        UDP Server listening on port 12345...
        Client message from 127.0.0.1:37989: hello
        Server Message:
        hello
        ```

10. 再打开两个终端并启动两个 UDP 客户端：
    1.  在终端一中，运行以下命令：

```
        #nc -u 127.0.0.1 12345
        hi
        hi
        ```

2.  在终端二中，运行以下命令：

```
        #nc -u 127.0.0.1 12345
        hello
        hello
        ```

11. 然后，终止其中一个 UDP 服务器；我们通过按下 Ctrl+C 命令来停止运行 UDP 服务器的终端二。

12. 从第二个 UDP 客户端：
    1.  `发送 hello 消息，并观察该消息是否自动发送到备份 UDP 服务器`

```
        #nc -u 127.0.0.1 12345
        hello
        hello
        hello
        hello
        ```

从结果中，我们可以观察到，尽管其中一个 UDP 服务器宕机，另一个 UDP 服务器仍在处理活跃的 UDP 客户端消息。由于我们在 UDP 套接字上设置了套接字重用端口选项，内核正在处理将 UDP 客户端消息重定向到活跃的 UDP 服务器。这个默认特性类似于实现 UDP 服务器的容错功能，以提高 UDP 服务器的可靠性。

接下来，让我们测试套接字重用端口选项如何有助于为 UDP 服务器实现负载均衡功能。

测试 UDP 服务器的负载均衡（第二阶段）

1.  我们使用相同的 `rudps.c` 代码，并执行以下操作：
    1.  我们在两个终端中运行两个 UDP 服务器。

2.  我们在四个终端中启动四个 UDP 客户端。

3.  我们观察套接字重用端口选项如何有助于从内核获得负载均衡的好处。

2.  使用以下命令编译并创建 `rudps.c` 的可执行文件：

```
    #gcc rudps.c -o rudps
    ```

1.  在两个独立的终端中启动两个 UDP 服务器：
    1.  在终端一中，运行以下命令：

`#./rudps`

2.  在终端二中，运行以下命令：

`#./rudps`

2.  再打开四个终端并启动四个 UDP 客户端：
    1.  在终端一中，运行以下命令：

```
        #nc -u 127.0.0.1 12345
        one
        one
        ```

2.  在终端二中，运行以下命令：

```
        #nc -u 127.0.0.1 12345
        two
        two
        ```

3.  在终端三中，运行以下命令：

```
        #nc -u 127.0.0.1 12345
        three
        three
        ```

4.  在终端四中，运行以下命令：

```
        #nc -u 127.0.0.1 12345
        four
        four
        ```

3.  观察两个 UDP 服务器几乎均等地接收请求：
    1.  在终端一中，观察到以下内容：

```
        #./rudps
        UDP Server listening on port 12345...
        Client message from 127.0.0.1:50964: two
        Server Message:
        two
        Client message from 127.0.0.1:50012: three
        Server Message:
        three
        ```

2.  在终端二中，观察到以下内容：

```
        #./rudps
        UDP Server listening on port 12345...
        Client message from 127.0.0.1:46510: one
        Server Message:
        one
        Client message from 127.0.0.1:43854: four
        Server Message:
        four
        ```

从结果中，我们可以观察到，在两个 UDP 服务器中，每个 UDP 服务器处理两个 UDP 客户端。由于我们在 UDP 套接字上设置了套接字重用端口选项，内核正在将 UDP 客户端消息分发到所有活跃的 UDP 服务器，以提供负载分发功能。这个默认特性类似于实现 UDP 服务器的负载均衡功能。

接下来，让我们测试如何实现一个处理广播消息的 UDP 服务器并进行测试。



### 动手实践-2

在本动手实践中，我们将实现一个广播消息处理服务器和一个广播消息发送客户端。

*   广播消息处理服务器执行以下操作：
    *   它配置有一个广播 IP 地址和一个唯一的端口号。

*   在一个无限循环中，它执行以下操作：
        *   它等待接收广播消息（Hello）。

*   收到广播消息后，它会回复一条 Hi 消息。

广播 UDP 服务器

1.  我们在 `bcastserver.c` 文件中实现此动手实践。

2.  首先，包含以下必要的头文件以完成此动手实践：

```
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    ```

3.  定义广播 UDP 服务器的端口号和缓冲区大小：

```
    #define SRV_PORT 12345
    #define BUF_SIZE 1024
    ```

4.  在 main() 函数中，创建一个 UDP 套接字：

```
    int main()
    {
    int ufd;
    struct sockaddr_in server, client;
    char buffer[BUF_SIZE];
    if ((ufd = socket(AF_INET, SOCK_DGRAM, 0)) < 0)
    {
    perror("Socket creation error");
    exit(EXIT_FAILURE);
    }
    ```

5.  设置套接字选项并在 UDP 套接字上重用端口；这有助于启动多个具有相同协议地址（IP+端口）的 UDP 服务器：

```
    int optval = 1;
    socklen_t optlen = sizeof(optval);
    if (setsockopt(ufd, SOL_SOCKET, SO_REUSEPORT, &optval, optlen) < 0)
    {
    perror("Set REUSE port option error");
    exit(EXIT_FAILURE);
    }
    ```

6.  然后，设置 UDP 服务器协议地址（广播 IP 地址+端口）并将协议地址与 UDP 套接字绑定：

```
    memset(&server, 0, sizeof(server));
    server.sin_family = AF_INET;
    server.sin_addr.s_addr = INADDR_BROADCAST;
    server.sin_port = htons(SRV_PORT);
    if (bind(ufd, (const struct sockaddr *)&server, sizeof(server)) < 0)
    {
    perror("bind error");
    exit(EXIT_FAILURE);
    }
    ```

7.  执行以下任务以接收 UDP 客户端的消息并发送回复：
    1.  持续执行以下操作：
        1.  等待接收来自 UDP 客户端的消息。

2.  然后，向 UDP 客户端发送一条 HI 消息作为回复，以确认广播服务器的存在。

```
            socklen_t len;
            ssize_t mlen;
            printf("UDP broadcast Server listening on port %d...\n", SRV_PORT);
            while (1)
            {
            len = sizeof(client);
            mlen = recvfrom(ufd, (char *)buffer, BUF_SIZE - 1, 0,
            (struct sockaddr *)&client, &len);
            if (mlen < 0)
            {
            perror("recvfrom failed");
            exit(EXIT_FAILURE);
            }
            buffer[mlen] = '\0';
            printf("Client message from %s:%d: %s\n",
            inet_ntoa(client.sin_addr), ntohs(client.sin_port), buffer);
            char msg[BUF_SIZE];
            sendto(ufd, "HI\n", strlen("HI\n"), 0,
            (const struct sockaddr *)&client, len);
            }
            close(ufd);
            return 0;
            }
            ```

8.  使用以下命令编译并创建 `bcastserver.c` 的可执行文件：

```
    #gcc bcastserver.c -o bs
    ```

9.  启动一个广播 UDP 服务器：
    1.  在终端一中，运行以下命令：

```
        #./bs
        UDP broadcast Server listening on port 12345...
        Client message from 172.16.80.104:40876: Hello
        Client message from 172.16.80.104:40876: Hello
        ```

从结果中，我们可以观察到它持续接收广播消息。

接下来，让我们实现广播消息发送客户端应用程序。

*   广播消息发送客户端执行以下操作：
    *   其 UDP 套接字设置了广播选项，用于发送广播消息。

*   在一个循环中，它向广播服务器协议地址发送一条广播消息，并等待 1 秒以获取回复，如果没有收到回复：
        *   它会发送另一条广播消息（Hello）。



*   在收到回复之前，它会每秒向广播服务器重复发送广播消息。

*   收到回复（Hi）后，程序退出。

广播 UDP 客户端

1.  我们在 `bcastclient.c` 文件中实现这个动手练习。

2.  首先，包含以下必要的头文件来完成这个动手练习：

```
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    ```

3.  定义 UDP 服务器端口号和缓冲区大小：

```
    #define SRV_PORT 12345
    #define BUF_SIZE 1024
    ```

4.  在 main() 函数中，创建一个 UDP 套接字：

```
    int main()
    {
    int ufd,rcnt;
    struct sockaddr_in server, client;
    char buffer[BUF_SIZE];
    if ((ufd = socket(AF_INET, SOCK_DGRAM, 0)) < 0)
    {
    perror("Socket creation error");
    exit(EXIT_FAILURE);
    }
    ```

5.  将 UDP 阻塞套接字转换为非阻塞 UDP 套接字，以实现非阻塞的发送和接收操作：

```
    if (fcntl(ufd, F_SETFL, O_NONBLOCK) < 0)
    {
    perror("fcntl failed");
    close(ufd);
    exit(EXIT_FAILURE);
    }
    ```

6.  在 UDP 套接字上设置套接字选项广播选项；这有助于发送广播消息：

```
    int optval=1;
    if (setsockopt(ufd, SOL_SOCKET, SO_BROADCAST, &optval, sizeof(optval)) < 0)
    {
    perror("setsockopt (SO_BROADCAST) failed");
    close(ufd);
    exit(EXIT_FAILURE);
    }
    ```

7.  然后，设置 UDP 服务器协议地址（广播 IP + 端口）：

```
    memset(&server, 0, sizeof(server));
    server.sin_family = AF_INET;
    server.sin_addr.s_addr = INADDR_BROADCAST;
    server.sin_port = htons(SRV_PORT);
    socklen_t len;
    ssize_t mlen;
    ```

8.  执行以下任务以接收 UDP 客户端的消息并发送回复：
    1.  持续执行以下操作
        1.  发送一条广播消息 Hello。

2.  如果一秒钟内没有收到回复，则发送另一条广播消息。

3.  如果收到回复消息，则读取消息并退出。

```
            printf("UDP broadcast Server listening on port %d...\n", SRV_PORT);
            while (1)
            {
            if (sendto(ufd,"Hello\n", strlen("Hello\n"), 0,
            (struct sockaddr *)&server, sizeof(server)) < 0)
            {
            perror("sendto failed");
            close(ufd);
            exit(EXIT_FAILURE);
            }
            printf("Message sent\n");
            socklen_t server_len = sizeof(client);
            rcnt = recvfrom(ufd, buffer, BUF_SIZE, 0,
            (struct sockaddr *)&client, &server_len);
            printf("Rcvd from %s:%d\n", inet_ntoa(client.sin_addr), ntohs(client.sin_port));
            if (rcnt < 0)
            {
            if (errno == EAGAIN || errno == EWOULDBLOCK)
            {
            sleep(1);
            }
            else
            {
            perror("Error receiving response");
            close(ufd);
            exit(EXIT_FAILURE);
            }
            }
            else
            {
            buffer[rcnt] = '\0';
            printf("Response from server: \"%s\" (%zd bytes)\n", buffer, rcnt);
            break;
            }
            }
            close(ufd);
            return 0;
            }
            ```

9.  使用以下命令编译并创建 `bcastclient.c` 的可执行文件：

```
    #gcc bcastclient.c -o bc
    ```

10.  当广播服务器正在运行时，启动一个广播 UDP 客户端：
    1.  在终端一中，运行以下命令：

```
        #./bc
        Message sent
        Rcvd from 0.0.0.0:0
        Message sent
        Rcvd from 172.16.80.104:12345
        Response from server: "HI
        " (3 bytes)
        ```

11.  终止广播服务器，并从客户端观察以下现象：
    1.  每秒发送广播消息，直到收到来自广播服务器的回复消息。

```
        #./bc
        Message sent
        Rcvd from 0.0.0.0:0
        Message sent
        Rcvd from 0.0.0.0:0
        Message sent
        Rcvd from 0.0.0.0:0
        Message sent
        ```

12.  在一个终端中重启广播服务器，并从客户端观察以下现象：
    1.  在收到来自广播服务器的回复消息后，停止发送广播消息。

```
        #./bc
        Message sent
        Rcvd from 0.0.0.0:0
        Message sent
        ..
        Message sent
        Rcvd from 0.0.0.0:0
        Message sent
        ..
        Rcvd from 172.16.80.104:12345
        Response from server: "HI
        " (3 bytes)
        ```

从结果中，我们可以观察到它会持续发送广播消息，直到收到回复。此外，由于启用了套接字重用选项，即使处理广播消息的服务器宕机一段时间，一旦服务器重启，它也能收到对其广播消息的回复。

## 总结

在本章中，我们讨论了高级套接字编程技术，以实现可靠的网络应用并提高其性能。具体来说，我们实践了如何实现非阻塞套接字编程方法，用于轮询 TCP 或 UDP 服务器以同时处理多个客户端。接着，我们探索了如何使用套接字选项来处理 TCP 服务器问题，例如崩溃后重启、检查空闲 TCP 客户端状态以及确认 TCP 应用层消息传递。最后，我们实践了如何使用套接字选项处理 UDP 服务器问题，例如故障和启用负载均衡功能。我们还实现了一个简单的 UDP 广播消息应用程序。

在下一章中，我们将学习如何通过使用 C 语言编程实现 Linux 特性（如命名空间和控制组）来实现重要的虚拟化概念。

## 实践任务

1.  实现一个代理 TCP 服务器；它应该隐藏后台支持多进程的 TCP 服务器。每个后台 TCP 服务器应执行以下操作：
    *   收到一个数字后，应回复该数字是否为质数

    *   为 TCP 服务器集成可靠性和负载均衡功能

2.  实现一个多线程 UDP 服务器，用于处理以下任务：
    *   将给定的文本转换为大写文本并发送

    *   为 UDP 服务器集成可靠性和负载均衡功能

3.  实现一个多播 UDP 服务器，用于处理以下任务：
    *   它应生成一个包含 10 个随机数的文件，并将其发送给所有订阅了该服务器的 UDP 客户端



