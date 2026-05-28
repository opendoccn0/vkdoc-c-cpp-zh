# 6. 进程间通信

进程间通信（IPC）是一种在操作系统中广泛使用的机制，用于有效访问共享数据。这种机制对于微内核和纳内核的设计过程非常重要。IPC 机制通常出现在分布式计算环境中，但它在传统计算环境中也被广泛使用。IPC 机制有两种类型：同步和异步。在本章中，你将学习实现 IPC 的各种技术。涵盖以下主题。

*   IPC 简介
*   IPC 的优势
*   传输模式
*   IPC 的类型
*   匿名管道
*   匿名管道的 API
*   匿名管道的实现
*   命名管道（或 FIFO）
*   FIFO 的实现
*   消息队列简介
*   消息队列的 API
*   消息队列的实现
*   信号量简介
*   信号量的特性
*   信号量的优缺点
*   信号量的 API
*   竞态条件示例
*   使用信号量和互斥锁机制解决竞态条件

## IPC 简介

进程间通信是一种允许进程在操作系统中与其他进程通信的机制。进程可以在同一系统中，也可以在不同系统中。IPC 还涉及同步进程的操作和管理数据共享活动。操作系统中的进程分为两种类型：独立进程和协作进程。

### 独立进程

不与其他进程共享数据的进程是`独立进程`。它不影响其他进程，也不受其他进程影响。独立进程不参与任何进程间通信活动。

### 协作进程

与其他进程共享数据的进程被称为`协作进程`。这些进程在操作系统中实现进程间通信。协作进程帮助你在系统中实现 IPC。进程间的通信通过两种方式实现：共享内存和消息传递。

#### 共享内存

这种 IPC 方法同时为多个进程提供对公共内存的访问。它帮助多个进程相互通信。所有基于 POSIX 和 Windows 的操作系统都使用共享内存机制来执行 IPC。

#### 消息传递

消息传递是在操作系统中执行 IPC 的一种模型。它通过向使用 `msgget()` 系统调用创建的消息队列读写数据来实现，无需建立连接。消息存储在队列中，直到接收方将其取走。

消息传递帮助你实现不同的通信模式。

*   进程内不同线程之间的通信。
*   同一台主机上运行的不同进程之间的通信。
*   不同机器上运行的不同进程之间的通信。

在图 6-1 中，有五个进程。我们暂时假设所有进程都属于同一个操作系统，并且某些进程希望相互通信以共享数据并执行系统或用户活动。这时 IPC 就派上了用场。它实现了多个进程之间的通信。在这个操作系统示例中，进程 A 希望与进程 C 和进程 E 共享数据。这是通过 IPC 完成的。

![../images/497677_1_En_6_Chapter/497677_1_En_6_Fig1_HTML.jpg](img/497677_1_En_6_Fig1_HTML.jpg)

图 6-1 进程间的通信

### IPC 的优势

以下是 IPC 的一些优势。

*   **信息共享：** 在进程间共享公共信息很容易，并能提供更好的通信。
*   **模块化：** 模块化将大型代码分解为更小的块。这些模块化代码在系统上同时执行。模块化使开发变得容易。（但当多个进程相互通信时，调试会变得更困难。）
*   **速度：** 一个大型任务/活动被分解为更小的子任务。每个子任务被分配给操作系统中进程内的单独线程。进程使用 IPC 来共享数据，并通过同时执行多个任务来提高计算速度。

## 通信模式

当两方之间进行传输或通信时，需要一种介质和传输模式来进行通信。共有三种可用的通信模式。

*   单工
*   半双工
*   全双工

### 单工

在`单工模式`的数据传输中，数据以单向方式传输，这意味着只有一个进程、一个人或一个设备可以发送数据，而其他方接收。单工数据传输模式的现实例子是无线电和电视广播。本书的范围侧重于进程间的单向数据传输。

![../images/497677_1_En_6_Chapter/497677_1_En_6_Fig2_HTML.jpg](img/497677_1_En_6_Fig2_HTML.jpg)

图 6-2 单工数据传输模式

### 半双工

在`半双工模式`的数据传输中，数据可以双向传输，但不能同时进行。在这种机制中，一个进程、一个人或一个设备可以发送和接收数据，但不能同时进行。当一个进程正在发送时，其他进程必须监听或接收。半双工数据传输模式的最佳例子是对讲机。当不需要同时进行双向通信时，会使用这种通信机制。

![../images/497677_1_En_6_Chapter/497677_1_En_6_Fig3_HTML.jpg](img/497677_1_En_6_Fig3_HTML.jpg)

图 6-3 半双工数据传输模式

### 全双工

在`全双工模式`的数据传输中，数据在两个进程、两个人或两个设备之间以双向方式传输。当进程之间需要双向通信时，会使用这种传输模式。全双工数据传输模式的最佳例子是电话，两个人可以同时说话。

![../images/497677_1_En_6_Chapter/497677_1_En_6_Fig4_HTML.jpg](img/497677_1_En_6_Fig4_HTML.jpg)

图 6-4 全双工数据传输模式

## IPC 的类型

进程间通信建立了不同进程之间的通信。这种通信通过两种方式完成。

*   两个相关进程（即子进程和父进程）之间的通信。图 6-5 展示了使用单个内核在同一台机器上不同进程之间的 IPC。

    ![../images/497677_1_En_6_Chapter/497677_1_En_6_Fig5_HTML.jpg](img/497677_1_En_6_Fig5_HTML.jpg)

    图 6-5 相关进程之间的通信

![../images/497677_1_En_6_Chapter/497677_1_En_6_Fig6_HTML.jpg](img/497677_1_En_6_Fig6_HTML.jpg)

图 6-6 不相关进程之间的通信

*   不相关进程（即除父进程和子进程之外的两个或多个进程）之间的通信。图 6-6 展示了不同系统上不同进程之间的 IPC。

接下来讨论在操作系统中实现 IPC 的可用机制。

### 管道

管道在两个相关进程之间建立连接。

*   管道分为两种类型。
    *   命名/FIFO 管道
    *   未命名/匿名管道
*   管道遵循单向（半双工）机制来建立进程间的通信。
*   管道有两个文件描述符：一个用于读取，另一个用于写入。

    ![../images/497677_1_En_6_Chapter/497677_1_En_6_Fig7_HTML.jpg](img/497677_1_En_6_Fig7_HTML.jpg)

    图 6-7 匿名管道的架构

*   图 6-7 显示管道可以从一侧写入/发送数据，另一侧可以读取/接收数据。
*   要在管道中实现全双工机制，你需要使用两个管道：一个管道从管道读取数据，另一个管道向管道写入数据。
*   使用管道的操作是写操作和读操作。
*   管道通过 `pipe()` 系统调用创建。

### FIFO（命名管道）

FIFO（`先进先出`）在两个不相关进程之间建立连接。

*   FIFO 也被称为`命名管道`。
*   FIFO 是 Unix 系统中传统管道的扩展。
*   FIFO 使用单向（半双工）机制来建立进程间的通信。
*   命名管道通过 `mkfifo()` 系统调用创建。

### 消息队列

消息队列使用全双工机制在多个进程之间建立通信。

*   它使用异步机制来服务进程。
*   操作系统的内核管理消息队列。
*   这是在进程间传输数据的一种简单方法。
*   消息队列通过 `msgget()` 系统调用创建，该系统调用返回队列标识符。

### 信号量

信号量提供数据同步，以避免竞态条件。

*   当两个或多个进程访问程序中的同一代码/数据块时，该块被称为`临界区`。
*   `竞态条件`是指当两个或多个线程同时尝试访问和修改同一数据时，在临界区内发生的情况。这会导致错误的结果。需要同步来避免这种情况，这通过信号量和其他锁定机制来实现。
*   信号量维护数据的一致性和安全性。数据一致性是指即使多个线程和进程同时使用数据，也能保证数据不丢失。

### 共享内存

共享内存通过公共的共享内存在多个进程之间进行通信。

共享内存需要防止竞态条件。这通过使用信号量技术来实现。竞态条件也可以通过适当的线程同步技术和锁定机制来避免。

### 套接字

套接字通过网络建立通信。

*   不同计算机之间的进程间通信（IPC）通过套接字机制实现。
*   它使你能够通过网络进行基于通道的通信。
*   数据根据协议标准进行传输。
*   在 TCP 协议标准中，数据按顺序传输。
*   UDP 协议中没有数据传输的标准。

## 匿名管道

匿名管道在相互关联的进程之间创建通信媒介。匿名管道也称为`未命名管道`。匿名管道在父进程和子进程，或父进程和孙进程之间建立通信。管道的工作机制如图 6-8 所示。

# 匿名管道

![../images/497677_1_En_6_Chapter/497677_1_En_6_Fig8_HTML.jpg](img/497677_1_En_6_Fig8_HTML.jpg)
**图 6-8**

匿名管道工作机制

当进程 1 将数据写入管道时，另一个进程使用文件描述符读取该数据。当数据写入主内存时，管道将该数据视为虚拟文件。通过文件描述符访问该数据。文件中的写入和读取操作通过两个标准的文件描述符完成。管道最常见的例子是使用管道符号的 shell 命令。

## 匿名管道的 API

匿名管道借助 `<unistd.h>` 库中可用的 `pipe()` 系统调用来创建，因为它们是传统 Unix 系统的一部分。使用传统 Unix 管道执行 IPC 的系统调用有 `pipe()`、`write()`、`read()` 和 `close()`。接下来讨论这些系统调用的语法和工作原理。

### pipe()

`pipe()` 系统调用打开与不同 Linux 进程通信的文件描述符。此系统调用创建一个管道，以单向方式传输数据，从而在相关进程之间建立 IPC。它创建两个文件描述符：一个用于读取，一个用于写入。此系统调用的返回类型是整数。如果成功，返回 0；如果失败，返回 –1 并附带相应的错误代码。错误代码通过 `perror()` 系统调用获取。

语法如下所示。

```c
int pipe(int pipefd[2])
```

`pipefd` 接受一个大小为 2 的整数描述符数组，用于执行读取和写入操作。`pipefd[1]` 将内容写入管道，`pipefd[0]` 从管道读取内容。由于管道遵循单向数据传输流，读取操作需要在写入操作执行之后进行。

### close()

`close()` 系统调用关闭已打开的描述符。此系统调用的返回类型是整数。如果成功，返回 0；如果发生任何失败，返回 –1。当你想获取错误代码时，需要使用 `perror()` 系统调用。

语法如下所示。

```c
int close(int fd)
```

`fd` 接受文件描述符参数，并关闭给定的文件描述符。一旦文件描述符被关闭，就不能再使用。

### write()

`write()` 系统调用将内容写入特定文件，并带有该文件描述符的某些参数。此系统调用使用缓冲区将内容写入文件描述符。此系统调用的返回类型是 `ssize_t`。如果成功，返回写入文件的字节数；否则，返回 –1。

语法如下所示。

```c
ssize_t write(int fd, const void *buf, size_t count)
```

*   `fd` 接受使用 `pipe()` 系统调用创建的文件描述符，以唯一标识该文件描述符。

*   `buf` 接受写入管道或文件描述符的消息。

*   `count` 接受正在写入管道/文件描述符的缓冲区大小。

### read()

`read()` 系统调用从文件描述符或管道读取内容。此系统调用的返回类型是 `ssize_t`。它返回从文件描述符读取的字节数，如果发生任何失败，则返回 –1。

语法如下所示。

```c
ssize_t read(int fd, void *buf, size_t count)
```

*   `fd` 接受使用 `pipe()` 系统调用创建的文件描述符，以唯一标识该描述符。

*   `buf` 是从文件描述符或管道读取消息的缓冲区值。

*   `count` 接受从描述符/管道读取的缓冲区大小。

## 创建匿名管道

本节讨论创建传统 Unix 管道，以使用文件描述符执行进程间通信。管道的构建流程使用如图 6-9 所示的流程图表示。以下步骤使用管道实现 IPC。

1. 使用 `pipe()` 系统调用创建一个管道。

2. 如果用户退出，程序终止；否则，转到步骤 3。

3. 使用 `write()` 系统调用将数据写入管道。

4. 写入操作完成后，`read()` 系统调用从管道读取数据。

5. 重复步骤 3 和 4，直到用户退出程序。

![../images/497677_1_En_6_Chapter/497677_1_En_6_Fig9_HTML.jpg](img/497677_1_En_6_Fig9_HTML.jpg)
**图 6-9**

匿名管道流程图

以下是一个示例。

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#define BUFFER_SIZE 1024
// 全局变量
int pipefds[2];
int status;
char writemessage[BUFFER_SIZE];
char readmessage[BUFFER_SIZE];
// pipeOperation() 用于执行读取和写入操作。
void pipeOperation(){
    printf("写入管道 - 消息是 %s", writemessage);
    write(pipefds[1], writemessage, sizeof(writemessage));
    read(pipefds[0], readmessage, sizeof(readmessage));
    printf("从管道读取 - 消息是 %s", readmessage);
}
int main() {
    status = pipe(pipefds);
    if (status == -1) {
        printf("无法创建管道\n");
        return 1;
    }
    printf("输入要写入管道的消息\n");
    printf("输入 \"quit\" 退出\n");
    fgets(writemessage, BUFSIZ, stdin);
    // 此循环用于获取连续的标准输入。
    while (strcmp(writemessage, "quit\n") != 0) {
        pipeOperation();
        fgets(writemessage, BUFSIZ, stdin);
    }
    close(pipefds[0]);
    close(pipefds[1]);
    return 0;
}
```

图 6-10 显示了输出结果。

![../images/497677_1_En_6_Chapter/497677_1_En_6_Fig10_HTML.jpg](img/497677_1_En_6_Fig10_HTML.jpg)
**图 6-10**

匿名管道程序的输出

## 使用子进程和父进程实现管道

本节将创建管道，并使用子进程和父进程执行读写操作。管道的构建流程及其操作如图 6-11 的流程图所示。以下步骤处理管道的操作。

![../images/497677_1_En_6_Chapter/497677_1_En_6_Fig11_HTML.jpg](img/497677_1_En_6_Fig11_HTML.jpg)
**图 6-11**

通过子进程和父进程处理匿名管道的流程图

1. 使用 `pipe()` 系统调用创建一个管道。

2. 如果用户退出，程序终止；否则，创建一个子进程。

3. 使用父进程将数据写入管道。

4. 使用子进程从管道读取数据。

5. 重复步骤 3 和 4，直到用户退出。

以下是一个示例。

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <signal.h>
#define BUFFER_SIZE 1024
// 全局变量
int pipefds[2];
int status, pid;
char writemessage[BUFFER_SIZE];
char readmessage[BUFFER_SIZE];
void pipeOperation(){
    pid = fork();
    // 子进程读取数据
    if(pid == 0){
        read(pipefds[0], readmessage, sizeof(readmessage));
        printf("子进程：从管道读取 – 消息为 %s", readmessage);
    }else{  // 父进程写入数据
        printf("父进程：写入管道 - 消息为 %s", writemessage);
        write(pipefds[1], writemessage, sizeof(writemessage));
    }
}
int main() {
    status = pipe(pipefds);
    if (status == -1) {
        printf("无法创建管道\n");
        return 1;
    }
    printf("输入要写入管道的消息\n");
    printf("输入 \"quit\" 退出\n");
    fgets(writemessage, BUFSIZ, stdin);
    while (strcmp(writemessage, "quit\n") != 0) {
        pipeOperation();
        fgets(writemessage, BUFSIZ, stdin);
        kill(pid, SIGKILL); // 终止进程
    }
    return 0;
}
```

图 6-12 显示了输出结果。

![../images/497677_1_En_6_Chapter/497677_1_En_6_Fig12_HTML.jpg](img/497677_1_En_6_Fig12_HTML.jpg)

图6-12

由子进程和父进程处理的匿名管道的输出

## 使用命名管道

命名管道（也称为 FIFO）用于两个不相关进程之间的通信。传统的 Unix 管道实现的是相关进程间的 IPC。当您想要与一个不相关/不同的进程通信时，FIFO 可以实现这一点。命名管道用于双向通信。在传统的 Unix 管道中，双向通信需要使用两个不同的管道：一个用于写入数据，另一个用于读取数据。命名管道可以通过两个不同的系统调用来创建：`mknod()` 或 `mkfifo()`。

### `mknod()` 系统调用

`mknod` 系统调用用于创建特殊文件、设备文件或 FIFO 文件。该系统调用位于 `sys/stat.h` 头文件中。该系统调用的返回类型是整数。系统调用成功执行时返回 0；如果发生任何错误，则返回 –1。

以下是其语法。

```
int mknod(const char *pathname, mode_t mode, dev_t dev)
```

表6-1

可用的文件类型

| 文件类型 | 描述 |
| --- | --- |
| `S_IFIFO` | FIFO 特殊文件 |
| `S_IFCHR` | 字符特殊文件 |
| `S_IFREG` | 普通文件 |
| `S_IFDIR` | 目录 |
| `S_IFLNK` | 符号链接 |
| `S_IFBLK` | 块特殊文件 |

-   `pathname` 接受要创建的 FIFO、设备文件或普通文件的完整路径，该路径指向您希望将其放置在系统内存中的位置。路径名是相对的；如果您未指定路径，则会在程序执行的当前目录中创建该文件。

-   `mode` 表示文件类型。可用的文件类型如表6-1所示。

除 `S_IFIFO` 外，其他文件类型均不可移植。

#### `Dev`

`Dev` 表示您可以分配给新创建文件的权限。可用的文件权限如表6-2所述。

表6-2

可用的文件权限

| 文件模式 | 描述 |
| --- | --- |
| `S_IRWXU` | 所有者拥有读、写和执行权限 |
| `S_IRUSR` | 所有者拥有读权限 |
| `S_IWUSR` | 所有者拥有写权限 |
| `S_IXUSR` | 所有者拥有执行权限 |
| `S_IRWXG` | 组拥有读、写、执行权限 |
| `S_IRGRP` | 组拥有读权限 |
| `S_IWGRP` | 组拥有写权限 |
| `S_IXGRP` | 组拥有执行权限 |
| `S_IRWXO` | 其他人拥有读、写、执行权限 |
| `S_IROTH` | 其他人拥有读权限 |
| `S_IWOTH` | 其他人拥有写权限 |
| `S_IXOTH` | 其他人拥有执行权限 |

您也可以使用八进制表示法为文件赋予权限，如第 1 章所述。

### `mkfifo()` 系统调用

`mkfifo` 系统调用用于创建 FIFO 特殊文件。该系统调用位于 `sys/stat.h` 库中。该系统调用的返回类型是整数。成功创建 FIFO 特殊文件时返回 0。如果发生任何错误，则返回 –1，并且不会创建 FIFO。

以下是其语法。

```
int mkfifo(const char *pathname, mode_t mode)
```

-   `pathname` 接受特殊 FIFO 文件的路径。路径可以是相对路径或绝对路径。如果未指定路径，则会在当前程序的执行目录中创建。

-   `mode` 表示您希望为新创建的 FIFO 文件设置的权限。所有文件模式权限与 `mknod` 系统调用相同。

### `mknod` 与 `mkfifo` 对比

两个系统调用都能创建 FIFO 特殊文件。`mkfifo` 系统调用可以创建标准且可移植的 FIFO，而 `mknod` 则不能。`mknod` 系统调用不仅能创建 FIFO，还能创建不同类型的文件。强烈建议您使用 `mkfifo` 来创建用于 IPC 的 FIFO，因为它能使通信比 `mknod` 更可靠。

### 创建 FIFO

本节将创建一个简单的通信应用程序，该程序使用命名管道将数据从客户端发送到服务器。服务器读取客户端发送的内容。客户端向服务器发送数据。服务器拥有读权限，而客户端拥有写权限。

让我们来看看服务器和客户端的工作机制。

#### FIFO 服务器

FIFO 服务器使用命名管道读取客户端发送的数据，该管道在进程之间建立了 IPC。FIFO 服务器的工作流程如图6-13的流程图所示。以下是 FIFO 服务器涉及的步骤。

1.  使用 `mkfifo()` 创建一个命名管道。

2.  以只读权限打开命名管道。

3.  接受来自 FIFO 客户端的消息/数据。

4.  如果客户端发送退出消息，则在标准控制台上打印该消息并终止服务器程序。

5.  如果客户端发送普通消息，则在标准控制台上打印该消息并等待接收来自客户端的消息。

6.  重复步骤 5，直到客户端退出服务器程序。

![图6-13 FIFO 服务器工作机制架构](img/497677_1_En_6_Fig13_HTML.jpg)

图6-13

FIFO 服务器工作机制架构

```
#include 
#include 
#include 
#include 
#include 
#include 
#define FIFO_FILE "FIFO"
int file_descriptor;
char message_buffer[1024];
int read_buffer_bytes;
void receiveData(){
while(1) {
file_descriptor = open(FIFO_FILE, O_RDONLY);
read_buffer_bytes = read(file_descriptor, message_buffer, sizeof(message_buffer));
message_buffer[read_buffer_bytes] = '\0';
if((int)strlen(message_buffer) == 0){
close(file_descriptor);
break;
}
printf("接收到的消息: %s\n", message_buffer);
}
}
int main() {
// 如果 FIFO 不存在则创建
mknod(FIFO_FILE, S_IFIFO|0640, 0);
// 从管道接收数据的函数
receiveData();
return 0;
}
```

#### FIFO 客户端

FIFO 客户端通过命名管道向服务器发送数据。FIFO 客户端的整体工作流程如图6-14中的流程图所示。FIFO 客户端遵循以下步骤：

1.  使用 `mkfifo()` 创建一个命名管道。

2.  以只写权限打开该命名管道。

3.  等待来自客户端的消息。

4.  如果消息是退出指令，则客户端和服务器立即退出并打印退出消息。

5.  如果客户端输入任何其他消息，则将其发送到服务器。服务器接收消息并将其打印到屏幕上。在此过程中，进程间通信（IPC）在进程之间发生。

6.  重复步骤 5，直到客户端退出程序。

![图6-14 FIFO 客户端工作机制架构](img/497677_1_En_6_Fig14_HTML.jpg)

图6-14

FIFO 客户端工作机制架构

```
## 使用消息队列

命名管道以面向字节的格式在两个进程之间发送数据，这意味着进程发送的所有数据都是逐字符读取的。这种机制也称为`面向字节的数据传输机制`，通过使用字节流协议实现。面向字节的机制是一个缓慢的过程，并且遵循同步数据传输机制来实现IPC。

命名管道的问题在于，一旦客户端执行读取操作，写入管道中的消息/数据就会被删除。因此，多个进程无法通过管道访问数据。引入消息队列就是为了避免这个问题。在消息队列中，数据存储在内核中，因此你可以根据需要访问和处理数据。数据可供任意数量的进程使用，直到被显式删除。

消息队列是一个链表，用于在内核中存储消息。消息通过消息队列标识符进行标识。它遵循双向数据传输机制，这是命名管道和未命名管道所不具备的。消息队列会一直保留在系统中，直到被显式删除。消息队列的通用工作流程如图 6-17 所示。

![消息队列的工作流程](img/497677_1_En_6_Fig17_HTML.jpg)

图 6-17 消息队列的工作流程

### 消息队列的 API

消息队列通过 `<sys/ipc.h>` 和 `<sys/msg.h>` 库实现。使用消息队列静默执行IPC的系统调用包括`msgget()`、`msgsnd()`、`msgrcv()`和`msgctl()`。在使用消息队列进行IPC的生命周期中，每个系统调用都有特定的用途。

#### ftok()

`ftok()`系统调用创建一个唯一键，该键被消息队列、信号量和共享内存使用。`ftok()`系统调用位于`<sys/ipc.h>`库中。该系统调用的返回类型是`key_t`类型，它返回一个正数值的键。成功创建此键将返回一个唯一的键值；否则，返回 –1 并附带错误代码消息。表 6-3 描述了一些最常见的错误代码。

表 6-3 常见错误代码

| 错误代码 | 描述 |
| --- | --- |
| EACCES | 权限被拒绝。 |
| ENOTDIR | 路径前缀的组件不是目录。 |
| ENAMETOOLONG | 参数的长度超出大小。 |

以下是其语法。

```c
key_t ftok(const char *path, int id)
```

*   `path` 将特殊文件的绝对路径作为参数，指向一个带有特殊键的点。

*   `id` 接受字符值，该值会自动类型转换为整数类型，并将键分配给给定的文件。

#### msgget()

`msgget()`系统调用创建一个新的消息队列标识符，或连接到现有的消息队列标识符。该系统调用的返回类型是整数。成功创建或连接消息队列标识符将返回消息队列标识符的值（一个正数值）；否则，返回 –1 并附带表 6-4 中的任一错误消息。

表 6-4 错误消息

| 错误代码 | 描述 |
| --- | --- |
| ENOMEM | 没有足够的内存用于创建消息队列 |
| EEXIST | 消息队列已存在 |
| ENOSPC | 创建消息队列超出系统限制 |
| EACCES | 键和消息队列标识符的权限问题 |

以下是其语法。

```c
int msgget(key_t key, int msgflg)
```

*   `key` 接受使用`ftok()`系统调用创建的唯一键。

*   `msgflag` 消息标志设置权限并创建IPC。如果消息队列已就绪，则会返回带有`EEXIST`代码的错误消息。

#### msgsnd()

`msgsnd()`系统调用通过消息缓冲区对象向消息队列发送数据，以实现进程间通信（IPC）。该调用具有向缓冲区写入数据的权限，调用它的进程也需要具备写入权限。此系统调用的返回类型为整数。若成功将数据写入缓冲区，则返回 0；否则返回 –1 并附带错误码（参见表 6-5）。

表 6-5 错误码

| 错误码 | 描述 |
| --- | --- |
| EACCES | 调用进程没有写入权限 |
| EIDRM | 消息队列在进程执行过程中被移除 |
| ENOMEM | 系统内存不足 |
| EINVAL | 无效的消息队列标识符 |

语法如下所示。

```c
int msgsnd(int msqid,
const void *msgp,
size_t msgsz,
int msgflg)
```

*   `msqid` 接收消息队列标识符，该标识符通过`msgget()`系统调用创建。

*   `msgp` 消息指针是缓冲区指针值，用于接收要写入消息队列的消息缓冲区/数据。

*   `msqsz` 接收要写入消息队列的消息大小。该大小通常以字节为单位表示。

*   `msgflag` 消息标志值通常设置为 0 或忽略；否则，可以使用`IPC_NOWAIT`。如果消息队列已满，消息缓冲区不会向消息队列写入任何数据，控制权返回给同一个调用进程；否则，调用进程会挂起或阻塞，直到消息缓冲区被写入消息队列。如果`IPC_NOWAIT`标志不为 0，则消息不会发送，调用进程立即返回。如果`IPC_NOWAIT`标志为 0，则调用进程会挂起，直到消息队列从系统中移除。对于标志值为 0 的情况，你可以设置自定义条件来使调用进程挂起。

以下是消息缓冲区结构。

```c
struct messageBuffer {
long messageType;
char messageText[1];  // 消息数据。
};
```

##### 消息类型

`messageType`是消息类型，用于从消息缓冲区发送数据。此消息类型与其他消息类型进行通信。

*   如果消息类型值为 0，则读取队列中的第一条消息。

*   如果消息类型值大于 0，则读取队列中类型为`msgtype`的第一条消息。例如，如果消息类型值为 7，则仅读取此值，即使消息队列中存在其他类型的消息。

## FIFO 客户端程序代码

以下是 FIFO 客户端程序的源代码：

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <errno.h>

#define FIFO_FILE "FIFO"

// 全局变量数据
int file_descriptor;
int end_process;
int stringlen;
char message_buffer[1024];
char end_message_buffer[5];

void sendMessage(){
    while (1) {
        fgets(message_buffer, sizeof(message_buffer), stdin);
        stringlen = strlen(message_buffer) ;
        message_buffer[stringlen - 1] = '\0';
        end_process = strcmp(message_buffer, end_message_buffer);

        // FIFO 客户端退出条件
        if(strcmp(message_buffer, "end") == 0){
            printf("FIFO PIPE is done with sending the data.\n");
            close(file_descriptor);
            exit(1);
        }

        // 将发送到服务器的数据打印到屏幕
        if (end_process != 0) {
            write(file_descriptor, message_buffer, strlen(message_buffer));
            printf("Sent Message: %s\n", message_buffer);
        } else {
            write(file_descriptor, message_buffer, strlen(message_buffer));
            printf("Sent Message: %s\n", message_buffer);
            close(file_descriptor);
            break;
        }
    }
}

int main() {
    printf("FIFO CLIENT is ready to send the messages to server.\n");
    printf("Enter lines of text, enter \'end\' to quit:\n");
    file_descriptor = open(FIFO_FILE, O_CREAT|O_WRONLY);

    // 调用函数将数据发送到 FIFO
    sendMessage();
    return 0;
}
```

图 6-15 和 6-16 显示了输出结果。

![FIFO 服务器程序输出](img/497677_1_En_6_Fig16_HTML.jpg)

图 6-16 FIFO 服务器程序输出

![FIFO 客户端程序输出](img/497677_1_En_6_Fig15_HTML.jpg)

图 6-15 FIFO 客户端程序输出
```

# 消息队列

## 消息类型

*   如果消息类型值小于 0，则读取队列中类型最低且小于或等于消息类型绝对值的第一条消息。例如，如果消息类型为 –7，则读取小于 7 的第一条消息类型（即消息类型从 1 到 7）。

## 消息文本

消息文本是一个字符数组，用于存储发送到消息队列的数据。

## msgrcv()

`msgrcv()` 系统调用接收写入消息队列的数据。`msgrcv()` 系统调用必须具有从消息队列读取数据的读取权限，并且调用进程需要具备读取权限。此系统调用的返回类型为 `ssize_t`。如果成功从消息队列读取数据，则返回从队列中读取的字节数；否则，通过返回 –1 抛出错误码。

语法如下所示。

```c
ssize_t msgrcv(int msqid,
void *msgp,
size_t msgsz,
long msgtyp,
int msgflg)
```

*   `msqid` 接收消息队列标识符，该标识符通过 `msgget()` 系统调用创建。
*   `msgp` 消息指针指向从消息队列读取的消息缓冲区。接收到的消息在字符串末尾有一个 `NULL` 值。
*   `msgsz` 是从消息队列接收的消息大小。
*   `msgtyp` 表示你想从队列中接收的消息类型。
*   `msgflag` 消息标志值通常设置为 0 或忽略，或者你可以使用 `IPC_NOWAIT`。如果在消息队列已满时指定了此标志，消息缓冲区不会向消息队列写入任何数据，控制权返回给同一个调用进程；否则，调用进程会挂起或阻塞，直到消息缓冲区被写入消息队列。你可以使用 `MSG_NOERROR` 标志，该标志会在消息大小超出时截断消息。

## msgctl()

`msgctl()` 系统调用对消息队列执行控制操作。通常，`msgctl()` 系统调用用于销毁队列。该系统调用的返回类型是整数。操作成功返回 0，如果发生任何错误/失败则返回 –1。你可以使用 `perror()` 获取相应的错误代码。

语法如下所示。

```c
int msgctl(int msqid, int cmd, struct msqid_ds *buf)
```

*   `msqid` 接收消息队列标识符，该标识符通过 `msgget()` 系统调用创建，用于标识消息队列。
*   `cmd` 标志使用命令或标志对消息队列执行特定操作。以下是此参数最常用的命令。
    *   `IPC_SET` 设置所有者的用户 ID 和组 ID，并设置权限。
    *   `IPC_INFO` 返回有关消息队列的信息。
    *   `IPC_RMID` 立即从内核中移除消息队列。
    *   `IPC_STAT` 提供关于 `msqid_ds` 缓冲区的信息，该缓冲区是同一系统调用的一部分。
    *   `MSG_INFO` 返回关于 `msginfo` 结构以及系统中消息队列所用资源的信息。消息信息的结构如下所示。
*   `buf` 参数是一个指针变量，指向名为 `struct msqid_ds` 的消息队列结构。此缓冲区根据用户指定的命令工作。`msqid_ds` 数据结构在 `<sys>` 中如下所示。

```c
struct msginfo {
int msgpool; /* 用于保存消息数据的缓冲池大小（以 KiB 为单位）；
在内核中未使用 */
int msgmap;  /* 消息映射中的最大条目数；
在内核中未使用 */
int msgmax;  /* 单条消息中可写入的最大字节数 */
int msgmnb;  /* 可写入队列的最大字节数；用于在队列创建时
初始化 msg_qbytes (msgget(2)) */
int msgmni;  /* 最大消息队列数 */
int msgssz;  /* 消息段大小；
在内核中未使用 */
int msgtql;  /* 系统中所有消息的最大消息数；
在内核中未使用 */
unsigned short int msgseg; /* 最大段数；
在内核中未使用 */
};
```

```c
struct msqid_ds {
struct ipc_perm msg_perm;   // 所有权和权限
time_t msg_stime;           // 上次 msgsnd() 的时间
time_t msg_rtime;           // 上次 msgrcv() 的时间
time_t msg_ctime;           /* 创建时间/上次通过 msgctl()
修改的时间 */
unsigned long __msg_cbytes; /* 队列中当前的字节数
（非标准） */
msgqnum_t msg_qnum;         /* 队列中当前的消息数 */
msglen_t msg_qbytes;        /* 队列中允许的最大字节数 */
pid_t msg_lspid;            // 上次 msgsnd() 的 PID
pid_t msg_lrpid;            // 上次 msgrcv() 的 PID
};
```

让我们看看 `msqid_ds` 中使用的术语。

*   `msg_perm` 是一个 `ipc_perm` 结构，描述了消息队列的权限。`ipc_perm` 的结构如下所示。
*   `msg_qnum` 描述了消息队列中当前可用的消息数量。在编写自定义程序时，此属性对于检查消息队列中的消息数量非常方便。
*   `msg_qbytes` 描述了单个消息在消息队列中允许的最大字节数。
*   `msg_lspid` 提供了调用 `msgsnd()` 系统调用的进程 ID。
*   `msg_lrpid` 提供了调用 `msgrcv()` 系统调用的进程 ID。
*   `msg_stime` 提供了 `msgsnd()` 系统调用执行操作所花费的时间。
*   `msg_rtime` 提供了 `msgrcv()` 系统调用执行操作所花费的时间。
*   `msg_ctime` 提供了消息队列的创建时间或 `msgctl()` 系统调用操作的执行时间。

```c
struct ipc_perm {
key_t  __key;         // 提供给 msgget() 的键
uid_t  uid;           // 所有者的有效 UID
gid_t  gid;           // 所有者的有效 GID
uid_t  cuid;          // 创建者的有效 UID
gid_t  cgid;          // 创建者的有效 GID
unsigned short mode;  // 权限
unsigned short __seq; // 序列号
};
```

# 消息队列实现

本节通过开发发送方和接收方应用程序来介绍如何使用消息队列实现 IPC。一旦理解了这些概念，这就很简单了。

以下是一个发送方程序。

```
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include 
// 消息队列的权限。
#define PERMISSIONS 0777
// 消息缓冲区的定义
struct messageBuffer {
long messageType;
char data[1024];
};
// 消息缓冲区对象的全局声明
struct messageBuffer object;
// 变量的全局数据
int msqid;
int len;
int string_status;
key_t key;
// 向消息队列发送数据的函数。
void sendMessage(){
while(fgets(object.data, sizeof object.data, stdin) != NULL) {
// 计算数据对象的长度。
len = strlen(object.data);
if (object.data[len-1] == '\n') object.data[len-1] = '\0';
// 如果消息队列无法发送消息，则
// 下面的条件会检查并抛出错误，然后退出消息队列。
if (msgsnd(msqid, &object, len+1, 0) == -1){
perror("msgsnd");
exit(1);
}
// 检查发送方退出状态。
string_status = strcmp(object.data, "end");
if(string_status == 0)
break;
}
if (msgctl(msqid, IPC_RMID, NULL) == -1) {
perror("msgctl");
exit(1);
}
printf("消息队列已完成发送消息。\n");
}
int main() {
system("touch messagequeue.txt") ;
if ((key = ftok("messagequeue.txt", 'B')) == -1) {
perror("ftok");
exit(1);
}
if ((msqid = msgget(key, PERMISSIONS | IPC_CREAT)) == -1) {
perror("msgget");
exit(1);
}
printf("消息队列已准备好发送消息。\n");
printf("输入文本行，输入 \'end\' 退出：\n");
object.messageType = 1; // 将消息类型值设置为 1。
// 调用函数向消息队列发送数据。
sendMessage();
// 删除创建的文件
system("rm messagequeue.txt");
return 0;
}
```

以下是一个接收方程序。

```
#include 
#include 
#include
#include 
#include 
#include 
#include 
#define PERMISSIONS 0777
// 消息缓冲区的定义
struct messageBuffer {
long mtype;
char data[1024];
};
// 消息缓冲区对象的全局声明
struct messageBuffer object;
// 变量的全局数据
int msqid;
int string_status;
key_t key;
// 从消息队列接收数据的函数。
void receiveMessages(){
while(1) {
// 尝试通过检查条件从消息队列检索数据。
// 如果在检索数据时出现任何错误，则
// 条件会抛出错误并退出函数。
if (msgrcv(msqid, &object, sizeof(object.data), 0, 0) == -1) {
perror("msgrcv");
exit(1);
}
printf("已接收：\"%s\"\n", object.data);
string_status = strcmp(object.data,"end");
if (string_status == 0)
break;
}
}
int main() {
// 为消息队列创建唯一标识符。
if ((key = ftok("messagequeue.txt", 'B')) == -1) {
perror("ftok");
exit(1);
}
// 连接消息队列。
if ((msqid = msgget(key, PERMISSIONS)) == -1) {
// 连接到队列
printf("无法创建消息队列。\n");
perror("msgget");
exit(1);
}
printf("消息队列已准备好接收消息。\n");
// 调用接收消息函数以从消息队列检索数据。
receiveMessages();
printf("消息队列已完成接收消息。\n");
return 0;
}
```

图 6-18 和 6-19 显示了输出结果。

![../images/497677_1_En_6_Chapter/497677_1_En_6_Fig19_HTML.jpg](img/497677_1_En_6_Fig19_HTML.jpg)

图 6-19

消息队列接收方输出

![../images/497677_1_En_6_Chapter/497677_1_En_6_Fig18_HTML.jpg](img/497677_1_En_6_Fig18_HTML.jpg)

图 6-18

消息队列发送方输出

## 信号量简介

`信号量`实现了进程同步。当两个或多个进程使用相同资源执行任务时，可能会导致输出结果不正确。为了避免这个问题，锁机制用于保护临界区。（`锁`使用同步机制来防止多个线程同时访问同一数据。`临界区`指多个进程共享的公共资源。）

迪杰斯特拉引入了信号量来解决临界区问题并实现进程同步。信号量是一个在线程和进程间共享的正整数变量。信号量根据条件允许或阻塞进程或线程对资源的访问。信号量分为两种类型：二进制信号量和计数信号量。

### 二进制信号量

二进制意味着两种状态（即 0 或 1）。`二进制信号量`有两个可能的值（即 0 或 1），用于解决多进程的临界区问题。在二进制信号量中，有两种可用的操作（即等待操作和信号操作）。如果信号量值为 1，则执行等待操作。如果信号量值为 0，则执行信号操作。在等待操作中，进程等待资源被使用。在信号操作中，进程正在使用可用资源。

### 计数信号量

`计数信号量`用于控制具有多个实例的资源。计数信号量的值在某个域范围内，它解决了临界区问题。如果计数器值为 0，则表示资源不可用。如果资源被具有多个实例的进程使用，则计数器值会根据实例数量递增。如果新实例无法获得资源，则该值被设置为 0。

### 信号量的特性

以下是信号量的特性。

*   它是一种用于进程的低级同步机制。

*   信号量具有非负整数值。

*   它可以同时与多个进程协同工作。

*   它同步多个进程/线程访问的全局内存。

*   每个临界区都有一个特定的信号量，但这并非强制要求。你也可以为多个临界区设置相同的信号量。

### 使用信号量的优点

以下是使用信号量的优点。

*   由于使用了互斥机制，它一次只允许一个线程/进程使用临界区。

*   它是一种与机器无关的机制。

*   它灵活地管理资源。

*   它减少了进程时间和资源消耗，因为处于等待状态的进程不会占用处理器时间来检查进入临界区的条件。信号量处理与临界区相关的所有事务。

### 使用信号量的缺点

以下是使用信号量的缺点。

*   操作系统需要跟踪由 `wait()` 和 `signal()` 调用完成的所有更改。

*   在某些情况下可能导致死锁。死锁是操作系统中常见的一种情况；即，当一个进程或线程因为系统中其他进程或线程正在使用的系统资源不可用而进入等待状态时，就会导致死锁情况。但你可以通过死锁检测和避免算法（通常称为`银行家算法`）来解决或克服死锁情况。（银行家算法的解释超出了本书的范围。）

*   信号量编程比较困难。

### 信号量与互斥锁

表 6-6 对信号量和互斥锁进行了比较。

表 6-6

信号量与互斥锁的比较

| 信号量 | 互斥锁 |

| --- | --- |

| 它是一种信号机制。 | 它是一种锁定机制。 |

| 它是整数类型。 | 它是对象类型。 |

| 信号量的修改通过等待和信号操作完成。 | 修改仅由进程完成。 |

| 资源管理通过等待和信号操作完成。 | 资源管理通过锁定机制完成。 |

| 信号量的值通过 `wait()` 和 `signal()` 调用更改。 | 互斥锁的值通过锁定和解锁机制更改。 |

| 信号量有两种类型：二进制和计数。 | 互斥锁没有子类型。 |

| 可以同时拥有多个程序线程。 | 可以拥有多个程序线程，但不能同时运行。 |

### 信号量的 API

信号量编程使用 `<sys/sem.h>` 库。广泛用于信号量编程的系统调用有 `semget()`、`semop()`、`semctl()`。本节将介绍这些系统调用。

#### semget()

# 信号量系统调用

`semget()` 系统调用用于创建一个新的信号量或获取一个已有的信号量。该系统调用的返回类型是整数。如果成功，则返回有效的信号量标识符；如果发生任何失败，则返回 -1。当你想获取相应的错误代码时，需要使用 `perror()` 系统调用。

语法如下所示。

```c
int semget(key_t key, int nsems, int semflg)
```

*   `key` 是第一个参数，它接受一个键值作为参数，用于标识消息队列标识符。该键可以手动设置，也可以通过 `ftok()` 系统调用创建。

*   `nsems` 接受信号量数量的参数。在二进制信号量中，1 表示需要一个信号量集。在基于计数的计数信号量中，会根据计数添加信号量的数量。

*   `semflg` 参数处理创建信号量所需的标志以及为新创建的信号量设置的权限。

## semop()

`semop()` 系统调用用于获取或释放信号量。该系统调用处理资源分配和资源释放。该系统调用的返回类型是整数。如果成功，则返回 0；如果发生任何失败，则返回 -1。

语法如下所示。

```c
int semop(int semid,
struct sembuf *semops,
size_t nsemops)
```

*   `semid` 接受使用 `semget()` 系统调用创建的信号量标识符。

*   `semops` 是一个指向操作数组的指针，这些操作必须在信号量上执行。结构体变量如下所示。

    ```c
    struct sembuf {
    unsigned short sem_num; // 信号量集编号
    short sem_op;           // 信号量操作
    short sem_flg;          // 操作标志，IPC_NOWAIT, SEM_UNDO
    };
    ```

    在此结构体中，`sem_op` 表示需要执行的信号量操作。

    *   如果 `sem_op` 值为负数，则信号量获取或分配资源给进程。

    *   如果 `sem_op` 值为正数，则信号量释放资源。

    *   如果 `sem_op` 值为 0，则调用进程等待，直到信号量值变为 0。

*   `nsemops` 表示对该数组执行的操作数量。

## semctl()

`semctl()` 系统调用对信号量执行各种操作。这些操作包括获取和设置信号量的信息。`semctl()` 也可以从操作系统中移除信号量。该系统调用的返回类型是整数。如果成功，则返回一个正整数；如果发生任何错误，则返回 -1。

语法如下所示。

```c
int semctl(int semid, int semnum, int cmd, ...)
```

*   `semid` 是使用 `semget()` 系统调用创建的信号量标识符值，它在操作系统中唯一标识该信号量。

*   `semnum` 处理计数的信号量数量；该值从 0 开始。

*   `cmd` 接受你想要在信号量上执行的命令。

## 无信号量访问全局数据

本节通过一个多线程访问全局数据但未使用信号量的简单示例，展示这种操作如何导致数据不一致。

```c
#include
#include
#include
#include
// 全局数据变量。
int a = 5, b = 7;
// 访问全局数据的函数。
void* add_two_numbers(void* arg){
a = a + 3;
b = b - 1;
printf("a 的值为：%d，", a);
printf("b 的值为：%d\n", b);
sleep(1);
exit(0);
}
int main(){
// 创建线程实例。
pthread_t t1, t2, t3;
pthread_create(&t1, NULL, add_two_numbers, NULL);
pthread_create(&t2, NULL, add_two_numbers, NULL);
pthread_create(&t3, NULL, add_two_numbers, NULL);
pthread_join(t1, NULL);
pthread_join(t2, NULL);
pthread_join(t3, NULL);
// 销毁线程。
pthread_exit(t1);
pthread_exit(t2);
pthread_exit(t3);
return 0;
}
```

在此代码示例中，`add_two_numbers` 函数充当了临界区。三个线程试图访问全局数据 `a` 和 `b`。由于没有适当的全局数据锁定机制，这导致了竞态条件和结果不一致。程序运行结果如图 6-20 所示。

![../images/497677_1_En_6_Chapter/497677_1_En_6_Fig20_HTML.jpg](img/497677_1_En_6_Fig20_HTML.jpg)

图 6-20 竞态条件程序输出

## 使用信号量和互斥锁实现数据一致性模型

本节通过实现信号量和互斥锁来实现进程与线程同步。

```c
#include
#include
#include
#include
#include
sem_t mutex;
int a = 5, b = 7;
// 访问全局数据的函数
void* add_two_numbers(void* arg){
sem_wait(&mutex);
a = a + 3;
b = b - 1;
printf("a 的值为：%d，", a);
printf("b 的值为：%d\n", b);
sleep(1);
sem_post(&mutex) ;
}
int main(){
sem_init(&mutex, 0, 1);
pthread_t t1, t2, t3;
pthread_create(&t1, NULL, add_two_numbers, NULL);
sleep(1);
pthread_create(&t2, NULL, add_two_numbers, NULL);
sleep(1);
pthread_create(&t3, NULL, add_two_numbers, NULL);
sleep(1);
pthread_join(t1, NULL);
pthread_join(t2, NULL);
pthread_join(t3, NULL);
sem_destroy(&mutex);
return 0;
}
```

在此示例中，你使用信号量来同步全局数据。之前因竞态条件产生的问题已通过信号量解决。由于使用了信号量，数据不会丢失，如图 6-21 所示。

![../images/497677_1_En_6_Chapter/497677_1_En_6_Fig21_HTML.jpg](img/497677_1_En_6_Fig21_HTML.jpg)

图 6-21 信号量和互斥锁程序输出

## 本章小结

本章讨论了各种 IPC 技术以及如何使用 C 语言实现它们。本章涵盖的代码示例和主题应有助于你更好地理解进程间通信。

*   匿名管道以单向方式共享数据。

*   命名管道构建基于客户端-服务器的应用程序。

*   消息队列在操作系统内部构建客户端-服务器架构。

*   信号量能更好地同步进程，尤其是在临界区中。

后续章节将讨论其他 IPC 技术，包括共享内存和套接字。