# 7. 并发与并行

## 7.1 概述

*并发程序*同时处理多个任务。一个常见的例子是同时处理多个客户端请求的 Web 服务器。尽管并发程序即使在过去的单处理器机器上也能运行，但在多处理器机器上运行时，这些程序应该会显示出显著的性能提升：不同的任务可以委派给不同的处理器。从这个意义上说，*并行程序*是一种并发程序，其任务可以真正同时处理，因为有多个处理器可用。

两种传统且仍然相关的并发方法是*多进程*和*多线程*。诸如 Web 服务器和数据库系统之类的应用程序可能会混合使用这些方法，并加入诸如非阻塞 I/O 之类的加速技术。多进程的历史相对较长，并且仍然广泛使用。例如，早期的 Web 服务器通过多进程支持并发；但即使是像 `Nginx` 这样最先进的 Web 服务器也是多进程系统。

回想一下，*进程*是一个正在执行的程序，每个进程都有自己的地址空间。两个进程可以共享一个内存位置，但这需要设置：共享内存*不是*默认情况。独立的地址空间对程序员很有吸引力，他们在编写多进程程序时无需担心基于内存的竞态条件。当两个或多个操作（其中至少一个是*写*操作）可能同时访问同一内存位置时，就会产生典型的*竞态条件*。现在值得注意的是，默认情况下，独立的进程不共享对内存位置的访问，而这是产生此类竞态条件的必要条件。

多进程的缺点是什么？当操作系统抢占一个尚未完成的进程时，会发生进程级*上下文切换*：操作系统将处理器交给另一个进程执行。被抢占的进程必须再次被调度才能完成执行。进程级上下文切换代价高昂，因为操作系统可能不得不在内存和磁盘之间交换诸如页表（虚拟地址到物理地址的转换器）之类的数据结构；无论如何，跟踪被抢占进程和新执行进程的状态都需要大量的簿记工作。很难给出一个精确的数字，但一次进程级上下文切换大约需要 5ms 到 15ms（毫秒），这段时间无法用于其他任务。

同样回想一下，*线程*（*执行线程*的简称）是一系列可执行指令。每个进程至少有一个线程；只有一个线程的进程是*单线程*的，而拥有多个线程的进程是*多线程*的。操作系统将*线程*调度到处理器上；调度一个进程实际上就是调度它的一个线程。在多处理器机器上，来自同一进程的多个线程可以同时执行。线程级上下文切换——在一个进程中抢占一个线程以运行*同一*进程中的另一个线程——并非没有代价，但成本非常低：纳秒级而非毫秒级。多线程是高效的。

为了简化操作，`Linux` 系统将进程调度转变为线程调度，即使对于多线程进程也将其视为单线程进程。一个具有 N 个线程的多线程进程需要 N 次调度操作来覆盖所有线程。多线程进程中的线程仍然是相关的，因为它们共享诸如内存地址空间之类的资源。因此，`Linux` 线程有时被描述为轻量级进程，其中的*轻量级*强调了进程内线程之间资源的共享。

多线程的缺点是什么？进程内的线程具有*相同*的地址空间；因此，多线程程序容易受到基于内存的竞态条件的影响。例如，在多处理器机器上，一个线程可能试图*读取*内存位置 N，而恰好另一个线程正在试图*写入* N。结果是不可确定的。防止竞态条件的责任落在程序员身上，而不是操作系统身上。多线程程序，尤其是那些在线程间共享变量的程序，即使对有经验的程序员来说也是一个挑战。

## 7.2 通过进程分叉实现多进程处理

标准库函数提供了多进程处理的选项，但 `fork` 函数是最明确的方式。第一个代码示例涵盖了使用*匿名*管道进行 `fork` 调用的基础知识；之前的示例（回顾清单 5-8 和 5-9）涵盖了命名管道。从命令行了解匿名管道可作为准备工作。

在命令行中，竖线 `|` 代表匿名管道：左侧是*管道写入端*，右侧是*管道读取端*。每一端都是一个进程。以下是一个使用 `Unix` 类系统和 `Cygwin` 中可用的 `sleep` 和 `echo` 工具设计的示例：

```
% sleep 5 | echo "Hello, world!"
```

问候语 *Hello, world!* 会显示在屏幕上；然后，大约五秒后，命令行提示符返回，表示 `sleep` 和 `echo` 进程都已退出。当*读取端*和*写入端*终止时，管道会自动关闭。这里涉及多进程处理，但并未执行有用的工作；相反，该示例展示了匿名管道的工作原理。

在正常使用中，左侧的*写入端*进程将字节写入管道，右侧的*读取端*进程会*阻塞*，直到有字节可读。*写入端*进程在退出前关闭管道的*写入*端，从而产生流结束条件。*读取端*进程在退出前也会关闭*读取*端。一旦读取端和写入端进程退出，管道就会关闭。

前面的示例是人为设计的，因为 `sleep` 进程没有向管道写入任何字节，而 `echo` 进程也没有从管道读取任何字节。尽管如此，这仍然是多进程处理。左侧的 `sleep` 进程只执行休眠操作，持续五秒。与此同时，`echo` 进程立即将问候语写入屏幕，因为该进程无需等待管道中的字节。`echo` 进程在打印消息后退出。然后 `sleep` 进程退出，管道消失，命令行提示符重新出现。

第一个代码示例重点介绍 `fork` 的基础知识。第二个示例随后在带有匿名管道的多进程处理示例中使用了 `pipe` 库函数。

```c
#include  /* 以防万一... */
#include 
#include 
#include 
#include 
void main() {
signal(SIGCHLD, SIG_IGN);    /* 防止僵尸进程 */
int n = 777;                 /* 父进程和子进程各有一份副本 */
pid_t pid = fork();
if (-1 == pid) {             /* -1 表示错误 */
perror(NULL);
exit(-1);
}
if (0 == pid) {           /** 子进程 **/
n = n + 10;
printf("%i\n", n);      /** 787 ***/
}
else {                    /** 父进程 **/
n = n * 10;
printf("%i\n", n);      /** 7770 */
}
}
```

清单 7-1
介绍 `fork` 函数

`basicFork` 程序（见清单 7-1）以调用 `signal` 函数开始。这是一种预防措施，用于防止*僵尸*进程，后续章节将对此进行说明。`int` 变量 `n` 被声明并初始化为 777。如果随后对库函数 `fork` 的调用成功，子进程和父进程都会获得变量 `n` 的独立副本；因此，每个进程管理的是同名但*不同*的变量。

库函数 `fork` 尝试创建一个新进程。如果尝试成功，新创建的进程将成为原始进程的*子进程*，而原始进程则成为*父进程*。`fork` 函数返回一个整数值；为了可移植性，推荐的类型是 `pid_t`，其中 `pid` 代表*进程标识符*。`fork` 调用的棘手之处在于，如果成功，它会向父进程返回一个值——但向子进程返回一个*不同*的值。稍作延伸，解释一下*进程 ID*。

每个进程都有一个非负整数值作为其标识符（*pid*）。有一个库函数 `getpid` 用于获取 *pid*，还有一个相关函数 `getppid` 用于获取*父进程标识符*（*ppid*）。除第一个进程外，每个进程都有一个 *ppid*，该值保证与父进程的 *pid* 相同。

如果 `fork` 调用未能生成子进程，它会返回 -1 以指示错误。如果 `fork` 成功，它会返回：

*   向子进程返回 0

*   向父进程返回子进程的 *pid*

分叉后，子进程执行与父进程完全相同的代码——即 `fork` 调用*之后*的代码。因此，通常使用一个测试（在本例中是 `if` 测试）来区分子进程和父进程要执行的代码。在此示例中，子进程执行 `if` 块，打印 787；父进程执行 `else` 块，打印 7770。打印的顺序是不确定的。如果程序在多处理器机器上运行，这个*并发*程序可以真正以*并行*方式执行。

第二个代码示例使用*匿名*管道进行进程间通信。父进程再次调用 `fork` 生成一个子进程，然后两个进程通过管道进行通信：父进程作为*写入端*进程，子进程作为*读取端*进程。讨论还解释了*僵尸*进程以及如何*回收*它们。

```
#include  /* wait */
#include 
#include    /* exit 函数 */
#include    /* read, write, pipe */
#include 
#define ReadEnd  0
#define WriteEnd 1
void report_and_die() {
perror(NULL);
exit(-1);    /** 失败 **/
}
void main() {
int pipeFDs[2]; /* 两个文件描述符 */
char buf;       /* 1 字节缓冲区 */
const char* msg = "This is the winter of our discontent\n"; /* 要写入的字节 */
if (pipe(pipeFDs)  0)   /* 读取直到字节流结束 */
write(STDOUT_FILENO, &buf, sizeof(buf));    /* 回显到标准输出 */
close(pipeFDs[ReadEnd]);   /* 关闭 ReadEnd：全部完成 */
_exit(0);                  /* 快速退出 */
}
else {              /*** 父进程 ***/
close(pipeFDs[ReadEnd]);  /* 父进程写入，不读取 */
write(pipeFDs[WriteEnd], msg, strlen(msg));   /* 将字节写入管道 */
close(pipeFDs[WriteEnd]);     /* 写入完成：生成 eof */
wait(NULL);                   /* 等待子进程退出 */
exit(0);                      /* 正常退出 */
}
}
清单 7-2
fork 函数的基础知识
```

## 7.2 `pipe` 函数

`pipeUN` 程序（见清单 7-2）使用 `fork` 函数进行多进程处理，并使用 `pipe` 函数创建匿名管道，以便进程之间进行通信。首先，概述一下库函数 `pipe`：

*   `pipe` 函数接受一个包含两个元素的 `int` 数组作为其唯一参数：第一个元素（索引 0）是用于 `读取` 操作的文件描述符，第二个元素（索引 1）是用于 `写入` 操作的文件描述符。
*   该函数返回 -1 表示失败，返回 0 表示成功。
*   请注意，`pipe` 函数创建的是 `匿名` 管道，而 `mkfifo` 函数创建的是 `命名` 管道。

## 7.2 `fork` 函数

`fork` 函数用于创建 `读取端` 进程，尽管这个生成的进程也可以是 `写入端`。执行分叉的进程是 `父进程`，被分叉的进程是 `子进程`。子进程几乎是父进程的精确副本，被称为从父进程 `继承`。例如，分叉的子进程会从父进程继承打开的文件描述符。回想一下，一旦分叉，子进程会执行与父进程完全相同的代码，除非使用 `if` 测试或等效方法划分每个进程执行的代码。仔细查看示例可以澄清这一点。

以下是对 `fork` 函数可能返回值的快速回顾，并补充了细节：

*   返回值为 -1 表示出错：`fork` 未能创建子进程。这可能由多种原因导致，包括进程表已满。`进程表` 是操作系统用于跟踪进程的一种数据结构。
*   如果 `fork` 调用成功，它会向子进程和父进程返回 `不同` 的值：
    *   向 `子进程` 返回 0。
    *   子进程的进程标识符（`pid`）会返回给父进程。

`pipeUN` 程序使用 `if else` 结构来区分父进程和子进程。请记住，`两个` 进程都会执行这个测试：

```c
if (0 == cpid) {    /*** child ***/
```

因此，`else` 子句由父进程执行。由于子进程是 `读取者`，它会立即关闭管道的 `WriteEnd`；类似地，父进程作为 `写入者`，会立即关闭管道的 `ReadEnd`。这两个文件描述符因调用 `pipe` 而处于 `打开` 状态。通过关闭管道的一端，每个进程都体现了 `关注点分离` 模式。

然后，`写入者` 进程向管道写入字节，`读取者` 进程则逐个读取这些字节。当 `写入者` 进程关闭管道的 `写入` 端时，会向 `读取者` 发送一个流结束标记，`读取者` 收到后关闭管道的 `读取` 端。此时，管道关闭。

### 7.2.1 防范僵尸进程

在 `pipeUN` 程序中，父进程向管道写入一个完整的字符串，然后通过调用库函数 `wait` 等待子进程终止；子进程则逐字节读取该字符串。`wait` 调用是为了防止产生永久僵尸进程：`僵尸进程` 是指已终止但仍在进程表中留有表项的进程。如果僵尸进程未从进程表中 `回收`，该表可能会被填满，从而阻止任何其他进程的创建。尽管 `fork` 出的子进程在很大程度上独立于其父进程，但操作系统在子进程终止时确实会通知父进程。如果子进程在其父进程 `之后` 终止，并且没有防范僵尸进程的措施，那么该子进程可能会一直保持僵尸状态。

在 `pipeUN` 示例中，无法预测父进程和子进程哪个会先终止，因此父进程（即被通知的进程）会预先调用 `wait`：如果子进程已经退出，则该调用无效；否则，父进程的执行会被挂起，直到子进程终止。`wait` 函数需要一个参数，即一个 `int` 变量的地址，该变量用于存储被等待进程的退出码。在此示例中，为了简单起见，使用了参数 `NULL`，但通常父进程可能会根据已终止子进程的状态码实现不同的逻辑。还有一个带三个参数的 `waitpid` 函数，它允许更精细的控制。`waitpid` 函数将在后续示例中使用。

`pipeUN` 程序采用了另一种防范措施。子进程调用库函数 `_exit` 而不是 `exit`：前者能快速通知父进程，从而加速回收僵尸表项。相比之下，父进程则调用常规的 `exit` 函数。

防范僵尸进程有多种不同的方法。`pipeUN` 程序使用 `wait` 方法来演示独立执行的进程仍然可以协调。`basicFork` 程序中使用了一种更简单的方法，即在程序开始时调用 `signal`：

```c
signal(SIGCHLD, SIG_IGN); /* 忽略关于子进程终止的信号 */
```

此调用的作用是自动回收僵尸进程。如果在当前示例中采用这种方法，则无需父进程调用 `wait` 来防范僵尸进程。

## 7.3 `exec` 函数族

在创建子进程时，多进程处理是显而易见的，因为调用 `fork` 的父进程也会继续执行；实际上，除非程序逻辑明确控制哪个进程执行哪段代码，否则父进程和子进程执行的是 `相同` 的代码。到目前为止的代码示例中展示的典型方法是使用 `if` 测试来分离为父进程设计的代码和为子进程设计的代码。

`exec` 族中的函数（之前已多次提及但尚未分析）的工作方式不同。该族中的所有函数本质上执行相同的操作，但它们的参数格式不同。例如，`execv` 函数有一个参数向量，实现为一个以 `NULL` 结尾的字符串数组。该族的其他成员，如 `execle`，使用 `环境变量` 将信息传递给正在执行的程序。下一个代码示例将详细介绍。

### 7.3.1 什么是进程映像？

回想一下，进程是一个正在执行的程序，是动态的。可执行程序存储在某个地方，通常是本地磁盘上的一个文件。要执行该程序，操作系统必须首先将文件加载到内存中。这种进程在内存中的表示形式（在进程执行期间是只读的）就是进程映像。

```c
#include   /* 为了安全起见：可能没有 unistd.h */
#include 
#include 
#include 
int main() {
pid_t pid = fork();      /* 尝试创建一个子进程 */
if (-1 == pid) {         /* fork() 是否成功？ */
perror("fork()");      /* 如果不成功，输出错误信息并退出 */
exit(-1);
}
if (!pid) {              /* fork() 向子进程返回 0 */
char* const args[ ] =
{"./cline", "foo", "bar", "123", NULL}; /* 一些命令行参数：以 NULL 结尾 */
int ret = execv("./cline", args);   /* "v" 代表 "vector"（向量） */
if (-1 == ret) {                    /* 检查是否失败 */
perror("execv(...)");
exit(-1);
}
else
printf("这行不应该打印！\n");     /* 永远不会执行 */
}
return 0;
}
清单 7-3
exec 函数族
```

`execing` 程序（参见清单 7-3）fork 出一个子进程，然后该子进程调用 `execv` 来执行 `cline` 程序（回顾清单 1-7）。`exec` 族中的每个函数都执行以下操作：

*   用一个新的进程映像替换调用 `exec` 函数的进程的映像。这被描述为用一个进程映像 `覆盖` 另一个进程映像。
*   新进程（在本例中是 `cline`）以与原始进程（在本例中是 `execing`）相同的 `pid` 运行。

# 进程创建与管理

cline 程序期望接收命令行参数，这些参数通过一个以 `NULL` 结尾的字符串数组提供；cline 程序只是将这些参数打印到标准输出，然后退出。

在 execing 程序中，对 `fork` 的调用遵循通常的模式，只是如果 `fork` 成功，父进程就没有其他事情可做了；父进程通过从 `main` 返回来终止。相比之下，子进程使用两个参数调用 `execv`：

*   第一个参数是可执行文件的路径（字符串形式），在本例中是 `./cline`。

*   第二个参数是一个字符串数组，按照惯例，该数组的第一个元素是可执行文件的名称。一个 `NULL` 标记着字符串数组的结束。

`execv` 函数返回 -1 表示出错——否则就*不*返回。相反，被覆盖的进程映像用于执行覆盖程序，在本例中是 cline。因此，execing 程序中的最后一个 `printf` 语句

```
printf("这行不应该打印！\n");
```

*不会*执行。只有新执行的 cline 程序会运行至完成：fork 出的子进程的进程映像确实已被覆盖。

有一个简单的实验可以确认 execing 程序中的覆盖操作：

*   在成功创建子进程后，立即打印子进程的 pid 值，该值可通过在 `if` 代码块内调用 `getpid` 函数获得。

*   修改 cline 程序，使其再次使用库函数 `getpid` 打印自身的 pid。

这两个打印出的 pid 值应该相同，从而确认被 exec 执行的程序 cline 正在派生子进程的 pid 下运行。GitHub 上提供的代码包含了这个实验。

### 7.3.1 进程 ID 与退出状态

下一个程序回顾了 fork API，特别是子进程的 pid 和 ppid 值，同时也关注了关于子进程如何终止的可用信息。派生进程的*退出状态*是可获取的，并提供了便捷的宏来提取此状态信息。这些宏属于 C 语言的*等待* API，其主要函数是 `wait`（一个参数，便于使用）和 `waitpid`（三或四个参数，用于精细控制）。该示例介绍了 `waitpid` 函数。

在生产级的多进程程序中，逻辑很可能依赖于组成进程的状态，包括关于给定进程如何终止的信息。例如，像 Nginx 这样的多进程 Web 服务器需要跟踪*主进程*和*工作进程*（请求处理程序）是否仍然存活，如果已终止，则需要知道终止进程的退出状态。到目前为止的多进程示例都忽略了子进程的退出状态。接下来的 exiting 示例将重点关注子进程的退出状态以及父进程如何获取该状态。

```c
#include      /* 符号常量 */
#include       /* printf 等 */
#include    /* 等待进程终止 */
#include      /* 工具函数 */
void main() {
int status;         /* 父进程在此捕获子进程的状态 */
int cret = 0xaa11bb22;  /* 子进程返回此值 */
pid_t cpid = fork();    /* 创建子进程 */
if (0 == cpid) {        /* fork() 向子进程返回 0 */
printf("子进程的 pid 和 ppid: %i  %i\n", getpid(), getppid()); /* 2614 2613 */
printf("子进程显式返回 %x。\n", cret);
_exit(cret);               /* 返回一个任意值 */
}
else { /* fork() 向父进程返回新的 pid */
printf("父进程的 pid: %i\n", getpid());   /* 2613 */
printf("等待子进程退出\n");
if (-1 != waitpid(cpid, &status, 0)) { /* 等待子进程退出，存储其状态 */
if (WIFEXITED(status))
printf("正常退出，值为 %x\n", WEXITSTATUS(status)); /** 22 **/
else if (WIFSIGNALED(status))
printf("收到信号退出，信号值为 %x\n", WTERMSIG(status));
else if (WIFSTOPPED(status))
printf("被停止，停止信号值为 %x\n", WSTOPSIG(status)); /* stop 暂停进程 */
else
puts("异常情况...");
}
exit(0); /* 父进程正常终止退出 */
}
}
```
清单 7-4 退出状态

在 exiting 程序（见清单 7-4）中，一个进程以目前熟悉的方式派生出另一个进程。父进程通过调用 `waitpid` 来等待子进程，该函数需要三个参数：

*   第一个参数是要等待的进程的 pid，在此例中为子进程。

*   第二个参数指向一个 `int` 变量，用于存储子进程的退出状态或类似状态。

*   最后一个参数包含附加选项，例如，`WNOHANG` 表示*如果没有子进程退出则立即返回*。

之前使用的 `wait(NULL)` 调用是以下形式的简写：

```
waitpid(-1, NULL, NULL);
```

`waitpid` 的第一个参数 (-1) 实际上意味着*我的任何子进程*；第二个参数是 `NULL`，而不是指向存储子进程退出状态的 `int` 变量的指针；第三个参数是 `NULL`，表示*无标志*。

对于子进程，像父进程这样的*等待者*需要考虑多种可能性。exiting 程序考虑了其中三种可能性：

*   子进程正常退出，返回一个非负值。

*   子进程收到一个信号，例如 `SIGKILL`（立即终止，不可忽略）或 `SIGTERM`（请立即终止，*可以*忽略）。

*   子进程收到一个 `SIGSTOP`（停止执行：暂停）信号，该信号不可忽略。

在此示例中，子进程通过调用 `_exit` 正常退出。`WEXITSTATUS` 宏返回子进程 32 位显式返回值 `0xaa11bb22`（十六进制）的低 8 位。因此，该宏提取出 `22`。

exiting 程序还确认了子进程的 ppid 与其父进程的 pid 相同。在一次示例运行中，该值为 2613，子进程的 pid 为 2614。这些值不保证是连续的，但这是一个常见模式：子进程的 pid 比父进程的大一。

### 7.4 通过共享内存进行进程间通信

尽管每个进程都有自己的地址空间，这确保了进程默认不共享内存位置，但进程可以共享内存。标准库提供了相应的函数。共享内存与管道一样，是一种进程间通信机制。一个包含两个进程的代码示例将探讨其细节。

共享内存有两个独立的库和 API：传统的 System V 库和 API，以及较新的 POSIX 库和 API。但是，切勿在单个应用程序中混合使用这些 API。POSIX 库仍在开发中，并且依赖于操作系统内核的版本，这会影响代码的可移植性。默认情况下，POSIX API 将共享内存实现为内存映射文件：对于共享内存段，系统会维护一个具有相应内容的备份文件。POSIX 下的共享内存可以配置为不使用备份文件，但这可能会影响可移植性。我的示例使用了带备份文件的 POSIX API，它结合了内存访问（速度）和文件存储（持久性）的优点。

共享内存示例包含两个程序，分别名为 memwriter 和 memreader，并使用一个信号量来协调它们对共享内存的访问。每当共享内存与写入者一起出现时，就存在基于内存的竞态条件风险，可能导致不确定的结果；因此，使用信号量来协调（同步）对共享内存的访问，以确保写入者和读取者操作不会重叠。

memwriter 程序负责创建共享内存段，应首先在其自己的终端中启动。然后，memreader 程序可以在其自己的终端中启动（在十几秒内）。memreader 的输出是：

```
This is the way the world ends...
```

以下是信号量如何作为同步机制工作的回顾。通用信号量也称为计数信号量，因为它有一个可以递增的值（通常初始化为零）。考虑一家出租自行车的商店，库存有一百辆自行车，店员使用一个程序进行租赁。每次租出一辆自行车，信号量就增加一；当一辆自行车被归还时，信号量就减少一。租赁可以持续进行，直到值达到 100，但随后必须停止，直到至少有一辆自行车被归还，从而将信号量递减到 99。

二进制信号量是一种特殊情况，只需要两个值，传统上为 0 和 1。在这种情况下，信号量充当互斥锁：一种互斥构造。共享内存示例将信号量用作互斥锁。当信号量的值为 0 时，只有 memwriter 可以访问共享内存。写入后，该进程递增信号量的值，从而允许 memreader 读取共享内存。

清单 7-5 `memwriter` 程序

```c
/** 编译：gcc -o memwriter memwriter.c -lrt -lpthread **/
#include <sys/mman.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <unistd.h>
#include <semaphore.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "shmem.h"

void report_and_exit(const char* msg) {
    perror(msg);
    exit(-1);
}

int main() {
    int fd = shm_open(BackingFile,      /* 名称来自 smem.h */
                      O_RDWR | O_CREAT, /* 读写，若不存在则创建 */
                      AccessPerms);     /* 访问权限 (0644) */
    if (fd < 0) report_and_exit("无法打开共享内存段...");

    ftruncate(fd, ByteSize); /* 获取字节数 */

    caddr_t memptr = mmap(NULL,       /* 让系统选择段放置位置 */
                          ByteSize,   /* 字节数 */
                          PROT_READ | PROT_WRITE, /* 访问保护 */
                          MAP_SHARED, /* 映射对其他进程可见 */
                          fd,         /* 文件描述符 */
                          0);         /* 偏移量：从第 1 个字节开始 */
    if ((caddr_t) -1  == memptr) report_and_exit("无法获取段...");

    fprintf(stderr, "共享内存地址: %p [0..%d]\n", memptr, ByteSize - 1);
    fprintf(stderr, "后备文件:       /dev/shm%s\n", BackingFile );

    /* 用于锁定共享内存的信号量代码 */
    sem_t* semptr = sem_open(SemaphoreName, /* 名称 */
                             O_CREAT,       /* 创建信号量 */
                             AccessPerms,   /* 保护权限 */
                             0);            /* 初始值 */
    if (semptr == (void*) -1) report_and_exit("sem_open");

    strcpy(memptr, MemContents); /* 将一些 ASCII 字节复制到段中 */

    /* 增加信号量，以便 memreader 可以读取 */
    if (sem_post(semptr) < 0) report_and_exit("sem_post");

    sleep(12); /* 给读取者一个机会 */

    /* 清理 */
    munmap(memptr, ByteSize); /* 取消映射存储 */
    close(fd);
    sem_close(semptr);
    shm_unlink(BackingFile); /* 从后备文件中取消链接 */
    return 0;
}
```

`memwriter` 和 `memreader` 程序通过共享内存进行通信，具体方式如下。`memwriter` 程序（见清单 7-5）调用 `shm_open` 库函数，获取与共享内存协调的系统后备文件的文件描述符。此时，尚未分配任何内存。随后调用名称具有误导性的函数 `ftruncate`
```c
ftruncate(fd, ByteSize); /* 获取字节数 */
```
分配了 `ByteSize` 个字节，在本例中为适中的 512 字节。`memwriter` 和 `memreader` 程序仅访问共享内存，而不访问后备文件。系统负责同步共享内存和后备文件。

然后，`memwriter` 调用 `mmap` 库函数
```c
caddr_t memptr = mmap(NULL,       /* 让系统选择段放置位置 */
                      ByteSize,   /* 字节数 */
                      PROT_READ | PROT_WRITE, /* 访问保护 */
                      MAP_SHARED, /* 映射对其他进程可见 */
                      fd,         /* 文件描述符 */
                      0);         /* 偏移量：从第 1 个字节开始 */
```
以获取指向共享内存的指针。（`memreader` 也进行类似的调用。）指针类型 `caddr_t` 以 `c` 开头，代表 `calloc`，该函数会将动态分配的存储空间初始化为零。`memwriter` 在后续的写操作中使用 `memptr`，该操作使用了库函数 `strcpy`。此时，`memwriter` 已准备好写入，但它首先创建一个信号量，以确保对共享内存的独占访问。

如果用于创建信号量的 `sem_open` 调用成功
```c
sem_t* semptr = sem_open(SemaphoreName, /* 名称 */
                         O_CREAT,       /* 创建信号量 */
                         AccessPerms,   /* 保护权限 */
                         0);            /* 初始值 */
```
那么写入就可以继续进行。`SemaphoreName`（任何唯一的非空名称均可）在 `memwriter` 和 `memreader` 中标识该信号量。初始值为零，赋予信号量的创建者（本例中为 `memwriter`）继续执行的权利（本例中为执行写操作）。

写入后，`memwriter` 将信号量值增加到 1：
```c
if (sem_post(semptr) < 0)
```
通过调用 `sem_post` 库函数。增加信号量会释放互斥锁，并使 `memreader` 能够执行其读操作。此外，`memwriter` 还将共享内存从其地址空间中取消映射：
```c
munmap(memptr, ByteSize); /* 取消映射存储 */
```
这阻止了 `memwriter` 进一步访问共享内存。

清单 7-6 `memreader` 程序

```c
/** 编译：gcc -o memreader memreader.c -lrt -lpthread **/
#include <sys/mman.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <unistd.h>
#include <semaphore.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "shmem.h"

void report_and_exit(const char* msg) {
    perror(msg);
    exit(-1);
}

int main() {
    int fd = shm_open(BackingFile, O_RDWR, AccessPerms);  /* 初始为空 */
    if (fd < 0) report_and_exit("无法获取文件描述符...");

    /* 获取指向内存的指针 */
    caddr_t memptr = mmap(NULL,       /* 让系统选择段放置位置 */
                          ByteSize,   /* 字节数 */
                          PROT_READ | PROT_WRITE, /* 访问保护 */
                          MAP_SHARED, /* 映射对其他进程可见 */
                          fd,         /* 文件描述符 */
                          0);         /* 偏移量：从第 1 个字节开始 */
    if ((caddr_t) -1 == memptr) report_and_exit("无法访问段...");

    /* 创建用于互斥的信号量 */
    sem_t* semptr = sem_open(SemaphoreName, /* 名称 */
                             O_CREAT,       /* 创建信号量 */
                             AccessPerms,   /* 保护权限 */
                             0);            /* 初始值 */
    if (semptr == (void*) -1) report_and_exit("sem_open");

    /* 将信号量用作互斥锁（锁），等待写入者增加它 */
    if (!sem_wait(semptr)) { /* 等待直到信号量 != 0 */
        int i;
        for (i = 0; i < strlen(MemContents); i++)
            write(STDOUT_FILENO, memptr + i, 1); /* 一次一个字节 */
        sem_post(semptr);
    }

    /* 清理 */
    munmap(memptr, ByteSize);
    close(fd);
    sem_close(semptr);
    unlink(BackingFile);
    return 0;
}
```

在 `memwriter` 和 `memreader`（见清单 7-6）程序中，主要关注的共享内存函数是 `shm_open` 和 `mmap`：成功时，第一个调用返回后备文件的文件描述符，第二个调用随后使用该描述符获取指向共享内存段的指针。两个程序中对 `shm_open` 的调用类似，不同之处在于 `memwriter` 程序创建共享内存，而 `memreader` 仅访问这个已分配的内存：

# 共享内存 API

有了文件描述符后，对 `mmap` 的调用是相同的：

```
caddr_t memptr = mmap(NULL, size, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
```

`mmap` 的第一个参数是 `NULL`，这意味着系统决定在虚拟地址空间中的何处分配内存。也可以（但比较棘手）指定一个地址。`MAP_SHARED` 标志表示分配的内存可在进程间共享，最后一个参数（本例中为零）表示共享内存的偏移量应从第一个字节开始。`size` 参数指定要分配的字节数（本例中为 512），保护参数表示共享内存可写可读。

当 `memwriter` 程序成功执行时，系统会创建并维护后备文件；在我的系统上，该文件是 `/dev/shm/shMemEx`，其中 `shMemEx` 是我为共享存储指定的名称（在头文件 `shmem.h` 中给出）。在当前版本的 `memwriter` 和 `memreader` 程序中，语句

```
shm_unlink(BackingFile); /* 移除后备文件 */
```

会移除后备文件。如果省略了取消链接语句，那么程序终止后后备文件会持续存在。

与 `memwriter` 类似，`memreader` 通过调用 `sem_open` 并传入其名称来访问信号量。但 `memreader` 随后进入等待状态，直到 `memwriter` 增加信号量（其初始值为 0）：

```
if (!sem_wait(semptr)) { /* 等待直到信号量不为 0 */
```

等待结束后，`memreader` 从共享内存中读取 ASCII 字节，进行清理，然后终止。

共享内存 API 包含专门用于同步共享内存段与后备文件的操作。为减少代码冗余并聚焦于内存共享和信号量代码，这些操作已在示例中省略。

即使移除信号量代码，`memwriter` 和 `memreader` 程序也很可能不会引发竞态条件：`memwriter` 创建共享内存段并立即写入数据；`memreader` 只有在共享内存创建后才能访问它。然而，最佳实践要求：只要涉及写操作，就必须同步共享内存访问。信号量 API 的重要性足以在代码示例中突出展示。

# 7.5 通过文件锁实现进程间通信

程序员对文件访问再熟悉不过了，包括困扰程序文件使用的诸多陷阱（文件不存在、文件权限错误等）。尽管如此，共享文件可能是进程间通信最基本的方式。考虑一个相对简单的场景：一个进程（`生产者`）创建并写入文件，另一个进程（`消费者`）从同一文件读取：

```
写入  +-----------+  读取
生产者-------->| 磁盘文件 |<-------消费者
+-----------+
```

使用共享文件时显而易见的挑战是可能产生竞态条件：`生产者`和`消费者`可能同时访问文件，导致结果不确定。为避免竞态条件，必须对文件加锁，以防止写操作与任何其他操作（无论是读还是写）发生冲突。标准系统库中的加锁 API 可总结如下：

- 生产者在写入文件前应获取文件的排他锁。排他锁最多只能由一个进程持有，这排除了竞态条件，因为锁释放前其他进程无法访问该文件。（也可以只锁定文件的一部分。）
- 消费者在读取文件前应至少获取文件的共享锁。多个读取者可以同时持有共享锁，但只要有一个读取者持有共享锁，写入者就无法访问文件。共享锁可提升效率。如果某个进程只是读取文件而不修改其内容，就没有理由阻止其他进程也这样做。然而，写入操作显然需要对整个文件或部分文件拥有排他访问权限。

标准 I/O 库包含一个名为 `fcntl` 的实用函数，可用于检查和操作文件的排他锁和共享锁。该函数通过我们熟悉的文件描述符（进程中用于标识文件的非负整数值）工作。（注意：不同进程中的不同文件描述符可能指向同一物理文件。）对于文件加锁，Linux 提供了库函数 `flock`，它是 `fcntl` 的轻量封装。代码示例使用 `fcntl` 函数来展示 API 细节。

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <fcntl.h>
#define FileName "data.dat"
#define DataString "Now is the winter of our discontent\nMade glorious summer by this sun of York\n"
void report_and_exit(const char* msg) {
    perror(msg);
    exit(-1); /* EXIT_FAILURE */
}
int main() {
    struct flock lock;
    lock.l_type = F_WRLCK;    /* 读/写（排他锁与共享锁） */
    lock.l_whence = SEEK_SET; /* 偏移基准 */
    lock.l_start = 0;         /* 文件第一个字节 */
    lock.l_len = 0;           /* 此处 0 表示'直到文件末尾' */
    lock.l_pid = getpid();    /* 进程 ID */
    int fd; /* 文件描述符，用于在进程内标识文件 */
    if ((fd = open(FileName, O_RDWR | O_CREAT, 0666)) < 0)  /* -1 表示错误 */
        report_and_exit("打开失败...");
    if (fcntl(fd, F_SETLK, &lock) < 0) /** F_SETLK 不阻塞，F_SETLKW 会阻塞 **/
        report_and_exit("fcntl 获取锁失败...");
    else {
        write(fd, DataString, strlen(DataString)); /* 填充数据文件 */
        fprintf(stderr, "进程 %d 已写入数据文件...\n", lock.l_pid);
    }
    /* 现在显式释放锁。 */
    lock.l_type = F_UNLCK;
    if (fcntl(fd, F_SETLK, &lock) < 0)
        report_and_exit("显式解锁失败...");
    close(fd); /* 关闭文件：必要时会解锁 */
    return 0;  /* 终止进程也会解锁 */
}
```

*生产者*程序（见清单 7-7）的主要步骤可总结如下。程序声明了一个 `struct flock` 类型的变量（表示锁），并初始化该结构体的五个字段。第一个初始化

```c
lock.l_type = F_WRLCK; /* 排他锁 */
```

该设置将锁设为排他（读写）锁，而非共享（只读）锁。若`生产者`获得该锁，则其他进程将无法写入或读取该文件，直到`生产者`通过显式调用 `fcntl` 释放锁，或通过关闭文件隐式释放锁。（进程终止时，所有已打开的文件将自动关闭，从而释放锁。）随后程序初始化其余字段。主要效果是锁定整个文件。然而，锁定 API 仅允许锁定指定字节。例如，若文件包含多个文本记录，则可仅锁定单个记录（甚至记录的一部分），而其余部分保持未锁定状态。

首次调用 `fcntl`

```c
if (fcntl(fd, F_SETLK, &lock) < 0)
```

尝试以排他方式锁定文件，并检查调用是否成功。通常，`fcntl` 函数返回 -1（即小于零）表示失败。第二个参数 `F_SETLK` 表示对 `fcntl` 的调用不会阻塞：函数立即返回，要么授予锁，要么指示失败。若改用标志 `F_SETLKW`（末尾的 `W` 代表 *wait*），则对 `fcntl` 的调用将阻塞，直到能够获得锁为止。在 `fcntl` 调用中，第一个参数 `fd` 是文件描述符，第二个参数指定要执行的操作（此处为 `F_SETLK`，用于设置锁），第三个参数是锁结构的地址（此处为 `&lock`）。

若`生产者`获得锁，程序将向文件写入两条文本记录。写入文件后，`生产者`将锁结构的 `l_type` 字段更改为解锁值：

```c
lock.l_type = F_UNLCK;
```

并调用 `fcntl` 执行解锁操作。程序最后关闭文件并退出。

## 7.6 通过消息队列进行进程间通信

前面的代码示例重点介绍了管道，包括命名管道和未命名管道。两种类型的管道都具有严格的 FIFO 行为：先写入的字节先被读取，后写入的字节后被读取，以此类推。消息队列可以以相同的方式运行，但足够灵活，可以按非 FIFO 顺序检索字节块。

顾名思义，消息队列是一系列消息的序列，每个消息包含两个部分：

*   **有效载荷**，是一个字节数组（`char`）。
*   **类型**，以正整数形式给出；类型用于对消息进行分类，以实现灵活的检索。

考虑以下消息队列的示意图，其中每条消息都标有一个整数类型：
```
+-+    +-+    +-+    +-+
发送者--->|3|--->|2|--->|2|--->|1|--->接收者
+-+    +-+    +-+    +-+
```
在显示的四个消息中，标有 1 的消息位于最前面，即最靠近接收者。接下来是两个标有 2 的消息，最后，在末尾是一个标有 3 的消息。如果采用严格的 FIFO 行为，那么消息将按 1-2-2-3 的顺序被接收。然而，消息队列允许其他检索顺序。例如，接收者可以按 3-2-1-2 的顺序检索消息。

### 清单 7-9 头文件 queue.h

`mqueue` 示例由两个程序组成：向消息队列写入的*发送者*和从该队列读取的*接收者*。两个程序都包含清单 7-9 中所示的头文件 `queue.h`。
```c
#define ProjectId 123
#define PathName  "queue.h" /* 任何存在的、可访问的文件都可以 */
#define MsgLen    4
#define MsgCount  6
typedef struct {
    long type;                 /* 必须为 long 类型 */
    char payload[MsgLen + 1];  /* 消息中的字节 */
} queuedMessage;
```
头文件定义了一个名为 `queuedMessage` 的结构体类型，包含有效载荷（字节数组）和类型（整数）字段。该文件还定义了符号常量（`#define` 指令），前两个用于生成一个键，该键进而用于获取消息队列 ID。`ProjectId` 可以是任何正整数，`PathName` 必须是一个存在的、可访问的文件——在本例中，即文件 `queue.h`。*发送者*和*接收者*程序中的设置语句如下：
```c
key_t key = ftok(PathName, ProjectId);   /* 生成键 */
int qid = msgget(key, 0666 | IPC_CREAT); /* 使用键获取队列 ID */
```
实际上，ID `qid` 相当于消息队列的文件描述符。

### 清单 7-10 消息发送者程序
```c
#include <stdio.h>
#include <sys/ipc.h>
#include <sys/msg.h>
#include <string.h>
#include <stdlib.h>
#include "queue.h"

void report_and_exit(const char* msg) {
    perror(msg);
    exit(-1); /* EXIT_FAILURE */
}

int main() {
    key_t key = ftok(PathName, ProjectId);
    if (key < 0) report_and_exit("key not gotten...");

    int qid = msgget(key, 0666 | IPC_CREAT);
    if (qid < 0) report_and_exit("no access to queue...");

    /* 要发送的消息 */
    int types[] = {1, 1, 2, 2, 3, 3}; /* 每个消息的类型 */
    char* payloads[] = {"msg1", "msg2", "msg3", "msg4", "msg5", "msg6"};
    int types_num = sizeof(types)/sizeof(int); /* 消息数量 */

    int i;
    for (i = 0; i < MsgCount; i++) {
        /* 构建消息 */
        queuedMessage msg;
        msg.type = types[i];
        strcpy(msg.payload, payloads[i]);

        /* 发送消息 */
        msgsnd(qid, &msg, MsgLen + 1, IPC_NOWAIT); /* 不阻塞 */
        printf("%s sent as type %i\n", msg.payload, (int) msg.type);
    }
    return 0;
}
```
上面的*发送者*程序发送了六条消息，每种指定类型各两条：前两条消息类型为 1，接下来两条类型为 2，最后两条类型为 3。发送语句
```c
msgsnd(qid, &msg, MsgLen + 1, IPC_NOWAIT);
```
被配置为非阻塞（标志 `IPC_NOWAIT`），因为这些消息非常小。唯一的风险是队列已满（在本例中不太可能）会导致发送失败。下面的*接收者*程序也使用 `IPC_NOWAIT` 标志接收消息。

---
*消费者*程序（见清单 7-8）比实际需要更复杂，旨在突出锁定 API 的特性。具体而言，*消费者*程序首先检查文件是否被排他锁定，然后才尝试获取共享锁。相关代码如下：
```c
lock.l_type = F_WRLCK;
...
fcntl(fd, F_GETLK, &lock); /* 若无写入锁，则将 lock.l_type 设为 F_UNLCK */
if (lock.l_type != F_UNLCK)
    report_and_exit("文件仍处于写入锁定状态...");
```
`fcntl` 调用中指定的 `F_GETLK` 操作用于检查锁，此处检查的是前一条语句中设为 `F_WRLCK` 的排他锁。若指定的锁不存在，则 `fcntl` 调用会自动将锁类型字段改为 `F_UNLCK` 以指示此情况。若文件已被排他锁定，*消费者*将终止。（程序的更健壮版本可能让*消费者*稍作休眠并重试数次。）
若文件当前未被锁定，则*消费者*尝试获取共享（只读）锁（`F_RDLCK`）。为缩短程序，可省略对 `fcntl` 的 `F_GETLK` 调用，因为若其他进程已持有读写锁，`F_RDLCK` 调用将会失败。回顾一下，只读锁确实能阻止其他进程写入文件，但允许其他进程读取文件。简而言之，共享锁可由多个进程持有。获得共享锁后，*消费者*程序从文件中逐个字节读取，将字节打印到标准输出，释放锁，关闭文件，然后终止。
以下是从同一终端启动两个程序的输出：
```
% ./producer
进程 29255 已向数据文件写入...
% ./consumer
Now is the winter of our discontent
Made glorious summer by this sun of York
```
通过这种进程间通信共享的数据是文本：莎士比亚戏剧《理查三世》中的两行诗句。然而，共享文件的内容可以是任意字节（例如数字化电影），这使得文件共享成为一种极其灵活的机制。其缺点在于，无论涉及读取还是写入，文件访问速度相对较慢。编程总是伴随着权衡取舍。

### 清单 7-8 消费者程序
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <fcntl.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <errno.h>

#define FileName "data.dat"

void report_and_exit(const char* msg) {
    perror(msg);
    exit(-1); /* EXIT_FAILURE */
}

int main() {
    struct flock lock;
    lock.l_type = F_WRLCK;    /* 读写（排他）锁 */
    lock.l_whence = SEEK_SET; /* 偏移基准 */
    lock.l_start = 0;         /* 文件第一个字节 */
    lock.l_len = 0;           /* 此处 0 表示“直到文件末尾” */
    lock.l_pid = getpid();    /* 进程 ID */

    int fd; /* 文件描述符，用于在进程内标识文件 */
    if ((fd = open(FileName, O_RDONLY)) < 0)
        report_and_exit("open failed...");

    /* 尝试获取共享锁 */
    lock.l_type = F_RDLCK;
    if (fcntl(fd, F_SETLK, &lock) < 0)
        report_and_exit("获取共享锁失败...");

    /* 从文件中读取，直到文件结束 */
    char c;
    while (read(fd, &c, 1) > 0) /* 0 表示文件结束 */
        write(STDOUT_FILENO, &c, 1); /* 向标准输出写入一个字节 */

    /* 显式释放锁。 */
    lock.l_type = F_UNLCK;
    if (fcntl(fd, F_SETLK, &lock) < 0)
        report_and_exit("显式解锁失败...");

    close(fd);
    return 0;
}
```

### 7.7 多线程

```c
#include <stdio.h>
#include <sys/ipc.h>
#include <sys/msg.h>
#include <string.h>
#include <stdlib.h>
#include "queue.h"
void report_and_exit(const char* msg) {
    perror(msg);
    exit(-1); /* EXIT_FAILURE */
}
int main() {
    key_t key= ftok(PathName, ProjectId); /* 用于标识队列的键 */
    if (key < 0) report_and_exit("key not gotten...");
    int qid = msgget(key, 0666 | IPC_CREAT); /* 如果已创建则访问 */
    if (qid < 0) report_and_exit("no access to queue...");
    int types[] = {3, 1, 2, 1, 3, 2}; /* 与发送者中的顺序不同 */
    int i;
    for (i = 0; i < MsgCount; i++) {
        queuedMessage msg; /* 在 queue.h 中定义 */
        if (msgrcv(qid, &msg, MsgLen + 1, types[i], MSG_NOERROR | IPC_NOWAIT) < 0)
            puts("msgrcv trouble...");
        printf("%s received as type %i\n", msg.payload, (int) msg.type);
    }
    /** 移除队列 **/
    if (msgctl(qid, IPC_RMID, NULL) < 0)  /* NULL = '无标志' */
        report_and_exit("trouble removing queue...");
    return 0;
}
```
清单 7-11 消息接收者程序

接收者程序并不创建消息队列，尽管 API 暗示如此。在接收者中，调用

```c
int qid = msgget(key, 0666 | IPC_CREAT);
```

由于 `IPC_CREAT` 标志而具有误导性，但这个标志实际上意味着“如果需要则创建，否则访问”。发送者程序调用 `msgsnd` 发送消息，而接收者调用 `msgrcv` 检索消息。在本例中，发送者按 1-1-2-2-3-3 的顺序发送消息，但接收者随后按 3-1-2-1-3-2 的顺序检索它们，这表明消息队列不受严格的 FIFO 行为约束：

```
% ./sender
msg1 sent as type 1
msg2 sent as type 1
msg3 sent as type 2
msg4 sent as type 2
msg5 sent as type 3
msg6 sent as type 3
% ./receiver
msg5 received as type 3
msg1 received as type 1
msg3 received as type 2
msg2 received as type 1
msg6 received as type 3
msg4 received as type 2
```

上面的输出显示，发送者和接收者可以从同一个终端启动。输出还显示，即使在发送者进程创建队列、写入并退出之后，消息队列仍然存在。只有在接收者进程通过调用 `msgctl` 显式移除队列后，队列才会消失：

```c
if (msgctl(qid, IPC_RMID, NULL) < 0) /* 移除队列 */
```

### 7.7 多线程

回顾一下，多线程进程拥有多个可执行指令的线程（序列），这些线程可以并发执行，在多处理器机器上甚至可以并行执行。多线程与多处理一样，都是实现多任务的一种方式。多线程的优势在于效率高，因为线程级的上下文切换非常快；但缺点在于给程序员带来了竞态条件和死锁这两大挑战。代码示例将对此进行详细说明。首先，一个关于 *pthread*（标准线程库）基础知识的示例应该会有所帮助。

```c
/* 编译：gcc -o greet greet.c -lpthread */
#include 
#include 
#include 
#include 
#define ThreadCount 4
void* greet(void* my_id) { /* 在 64 位机器上，void* 占 8 字节 */
    unsigned i, n = ThreadCount;
    for (i = 0; i < n; i++) {
        printf("来自线程 %ld...\n", (unsigned long) my_id);
        sleep(rand() % 3);
    }
    return 0;
} /* 隐式调用 pthread_exit(NULL) */
void main() {
    pthread_t threads[ThreadCount];
    unsigned long i;
    for (i = 0; i < ThreadCount; i++) {
        /* 四个参数：指向 pthread_t 实例的指针、属性、启动函数、
           以及传递给启动函数的参数 */
        int flag = pthread_create(threads + i,  /* 成功时返回 0 */
                                 NULL,
                                 greet,
                                 (void*) i + 1);
        if (flag < 0) {
            perror(NULL);
            exit(-1);
        }
    }
    puts("主线程退出...");
    pthread_exit(NULL); /* 允许其他线程继续执行 */
}
```
清单 7-12 第一个多线程示例

multiT 程序（参见清单 7-12）总共有五个线程：主线程，它执行 `main` 函数体；以及 `main` 通过调用库函数 `pthread_create` 创建的四个额外线程。`pthread_create` 函数接受四个参数：

*   第一个参数是指向 `pthread_t` 实例的指针，在本例中是指向 `threads` 数组中的一个元素。

*   第二个参数指定线程属性。值为 `NULL` 表示应使用默认属性。

*   第三个参数是指向线程启动函数的指针，一旦操作系统启动该线程，线程就会执行这个函数。创建的线程在其启动函数返回时自动终止。启动函数可以调用其他函数，并执行函数通常能做的任何其他操作。

*   第四个也是最后一个参数指定了应作为参数传递给启动函数的内容。在本例中，传递给 `greet` 启动函数的参数将是 1、2、3、4 中的一个值，这些值用于标识每个创建的线程。传递给启动函数的参数始终是通用类型 `void*`，并且可以使用 `NULL` 表示无参数。

所有四个创建的线程都执行相同的代码，即 `greet` 函数体，但不会出现竞态条件。传递给函数的参数以及函数内部的局部（`auto` 或 `register`）变量因此是线程安全的，因为每个线程都有自己的副本。如果一个变量既不是 `extern` 也不是 `static`，那么它代表一个线程安全的内存位置。

`pthread_create` 函数返回 -1 表示错误，返回 0 表示成功。成功创建的线程已准备好被调度到处理器上执行。

在 `main` 函数的末尾，multiT 程序以 `NULL` 为参数调用了库函数 `pthread_exit`。也可以使用一个 `int` 类型退出状态变量的地址作为参数。这个来自 `main` 的调用允许其他线程继续执行。例如，在一次示例运行中，输出开始于：

```
来自线程 2...
来自线程 4...
主线程退出...
来自线程 3...
...
```

线程执行的顺序是不确定的。一旦线程被创建，操作系统就会接管调度，使用宿主机系统采用的任何算法。一个 `pthread` 实例是一个受操作系统控制的原生线程。相比之下，绿色线程则受虚拟机控制。例如，早期的 Java 实现（JDK 1.4 之前）只要求支持绿色线程。如果多次运行 multiT 程序，每次的输出很可能都不同。

什么是 POSIX？

可移植操作系统接口（Portable Operating System Interface）是来自 IEEE 计算机学会的一系列标准，旨在促进操作系统之间的兼容性。多线程示例使用了 pthreads，其中的 p 代表 POSIX。

### 7.7.1 基于线程的竞态条件

下一个代码示例说明了多线程程序中的竞态条件。该程序随后引入了一种协调线程执行的机制，从而防止了这种竞态条件。下面是对竞态条件的简要描述。

假设有一个名为 `n` 的 `static` 变量，它被初始化为 1，并按如下方式更新：

```c
n += rand();  /* 将一个伪随机值加到 n 上 */
```

赋值运算符 `+=` 清楚地表明涉及了*两个*操作：一个加法，接着一个赋值。假设同一个语句属于两个独立的执行线程 `T1` 和 `T2`，每个线程都访问同一个变量 `n`。为了强调，假设每个线程实际上是在多处理器机器上同时执行的。以下是一种可能的情景，其中每个编号项代表系统时钟的一个滴答：

1.  线程 `T1` 从其调用的 `rand()` 中获取 123，并执行加法。假设两个数 123 + 1 = 124 的和存储在栈上。将此存储位置称为 `temp1`，它现在保存着 124。

2.  线程 `T2` 从其调用的 `rand()` 中获取 987，并执行加法。和 988 存储在 `temp2` 中，同样在栈上。

3.  线程 `T2` 使用 `temp2` 中的值执行赋值：`n` 的值更新为 988。

4.  线程 `T1` 使用 `temp1` 中的值执行赋值：`n` 的值变为 124。

很明显，发生了不正确的机器级指令交错。线程 `T2` *不间断地*完成了它的加法和赋值，这是执行这两个操作的正确方式。相比之下，线程 `T1` 完成了它的加法，然后被延迟了两个时钟滴答，最后才完成赋值。由于最后完成，线程 `T1` 赢得了这场竞赛：变量 `n` 的最终值 124 只反映了线程 `T1` 所做的操作，而线程 `T2` 所做的操作实际上丢失了。

这两个操作，即加法和随后的赋值，构成了一个*临界区*，这是一系列必须以单线程、不间断方式执行的操作：如果一个线程开始执行它的加法，那么在该第一个线程通过赋值完成其工作之前，其他任何线程都不应访问变量 `n`。当前的代码段并未强制执行对以下临界区的单线程或*线程安全*执行：

```
n += rand(); /* 加法然后赋值 */
```

因此，结果是确定且不可预测的。

### 7.7.2 吝啬鬼/败家子竞态条件

即将介绍的 `miserSpend` 程序通过让两个线程同时更新一个共享内存位置来诱发竞态条件，本例中该位置是名为 `account` 的单个 `static` 变量，它代表一个共享银行账户：两个线程访问同一个账户。基于内存的竞态条件需要对*共享*内存位置进行争用。当然，`account` 变量可以是 `extern` 而非 `static`，这不会改变程序的行为。

吝啬鬼（储蓄者）和败家子（挥霍者）被实现为两个独立的线程，每个线程都无协调地访问 `account`。为了突出竞态条件，吝啬鬼和败家子更新余额的*相同*次数由命令行参数指定。以下是 `miserSpend` 程序中发生情况的描述：

```
增加  +---------+  减少
吝啬鬼------->| 账户 |<-------败家子  ## 更新执行多次
+---------+
```

在多处理器机器上，吝啬鬼和败家子可以真正并行执行。由于对 `account` 的访问是无协调的，因此会产生竞态条件，并且 `account` 的最终值是不确定的。实际上，如果两个线程分别执行足够多次（例如，各一千万次）增加和减少操作，那么 `account` 最终值恰好为零，或者多次运行中 `account` 值重复的可能性就变得极低。

与之前的多线程示例一样，*主线程*启动其他线程，但现在*主线程*必须等待吝啬鬼和败家子线程终止。为了让程序说明竞态条件，*主线程*必须是最后一个存活的线程。原因是*主线程*会打印 `account` 的最终值，并且不能过早打印，即必须在所有更新完成之后。否则，*主线程*可能会在 `account` 值恰好为零时打印它。`pthread` 库有一个函数可以实现所需的等待。

```
void report_and_die(const char* msg) {
fprintf(stderr, "%s\n", msg);
exit(-1);
}
void main(int argc, char* argv[]) {
if (argc \n");
int n = atoi(argv[1]); /** 命令行参数转换为整数 **/
pthread_t miser, spendt;
if (pthread_create(&miser, NULL, deposit, &n) < 0)
report_and_die("pthread_create: miser");
if (pthread_create(&spendt, NULL, withdraw, &n) < 0)
report_and_die("pthread_create: spendt");
pthread_join(miser,  NULL);  /* 主线程等待吝啬鬼线程：NULL 表示忽略退出状态 */
pthread_join(spendt, NULL);  /* 主线程等待败家子线程：NULL 表示忽略退出状态 */
printf("最终账户余额为：%10i\n", account);
}
清单 7-13
创建、启动并等待吝啬鬼和败家子线程
```

为了可读性，`saveSpend` 程序的代码分为两部分。第一部分（见清单 7-13）中*主线程*创建并启动另外两个线程：吝啬鬼线程和败家子线程。每个创建的线程类型为 `pthread_t`，`pthread_create` 函数可以回顾如下：

*   第一个参数是 `pthread_t` 实例的地址，本例中为 `miser` 或 `spendt` 变量的地址。

*   第二个参数 `NULL` 表示使用默认线程属性。

*   第三个参数是*启动函数*的地址，即 `deposit`（吝啬鬼）或 `withdraw`（败家子）。回想一下，每个创建的线程在退出其启动函数时会自动终止。

*   第四个参数是传递给启动函数的参数的地址，本例中为整数变量 `n` 的地址，该变量表示每个启动的线程应更新 `account` 的次数。

`saveSpend` 程序只引入了一个来自 `pthread` API 的新函数 `pthread_join`。该函数的调用者（本例中为 `main`）因此进入等待状态，直到第一个参数标识的线程退出。回顾一下，`main` 函数调用了两次 `pthread_join` 函数：

```
pthread_join(miser,  NULL);  /* 主线程等待吝啬鬼线程 */
pthread_join(spendt, NULL);  /* 主线程等待败家子线程 */
```

如果吝啬鬼线程已经退出，第一次调用 `pthread_join` 会立即返回；否则，调用会在吝啬鬼线程退出时返回。`pthread_join` 的第二个参数可用于获取作为第二个参数给出的线程的退出状态；本例中，通过将第二个参数设为 `NULL` 来忽略该状态。两次调用 `pthread_join` 确保*主线程*打印最终余额——即另外两个线程*终止后*的余额。

```
/** 编译：gcc -o saveSpend saveSpend.c -lpthread **/
#include
#include
#include
static int account = 0;  /** 线程间的共享存储 **/
void update(int n) {
account += n; /** 临界区 **/
}
void* deposit(void* n) {  /** 吝啬鬼代码 **/
int limit = *(int*) n, i;
for (i = 0; i < limit; i++) update(+1); /* 账户加 1 */
return NULL;
} /** 线程退出 deposit 时终止 **/
void* withdraw(void* n) { /** 败家子代码 **/
int limit = *(int*) n, i;
for (i = 0; i < limit; i++) update(-1); /* 账户减 1 */
return NULL;
} /** 线程退出 withdraw 时终止 **/
清单 7-14
吝啬鬼/败家子启动函数
```

`saveSpend` 程序的第二部分（见清单 7-14）包含所创建线程的两个启动函数：`deposit`（吝啬鬼）和 `withdraw`（败家子）。每个函数都接受一个参数，即执行账户更新的次数，该更新由 `update` 函数实现：`deposit` 函数以 1 为参数调用 `update`，而 `withdraw` 函数以 -1 为参数调用 `update`。

命令行参数决定了存款和取款的次数，并且这个次数对于吝啬鬼和败家子是*相同*的。命令行参数应该足够大才有意义，即能够确认竞态条件。如果数字太小（例如 100），那么吝啬鬼可能在败家子进行任何取款之前就完成了 100 次存款。目标是让每个线程运行足够长的时间，以便在临界区（`update` 函数体）中算术和赋值操作出现不正确的交错。使用 10M（一千万）作为命令行参数时，两次连续运行的输出为：

```
最终账户余额为：   203692
最终账户余额为： -1800416
```

使用 10M 作为命令行参数时，结果为零的可能性极低。

在 `saveSpend` 程序中，`account` 只在一个地方被修改：函数 `update`，它接受一个 `int` 参数并按此数量更新 `account`。为了使 `saveSpend` 程序正确运行，`update` 函数体必须以单线程方式执行。有多种方法可以强制执行此策略，使用互斥锁来锁定对 `account` 的访问是其中一种方法。（回想一下之前的 `memwriter/memreader` 示例，其中信号量被用作互斥锁。）在当前示例中，来自 `pthread` 库的互斥锁确保了临界区（`update` 函数体，其中 `account` 被增加或减少）的单线程执行。

清单 7-15 修复 `saveSpend` 程序

```
static int account = 0;  /** 线程间的共享存储 **/
static pthread_mutex_t lock; /* 为清晰起见命名为 lock */
void update(int n) {
if (0 == pthread_mutex_lock(&lock)) {
account += n;                    /** 临界区 **/
pthread_mutex_unlock(&lock);
}
}
```

修复 `saveSpend` 程序只需进行少量修改（参见清单 7-15）：

*   新增一个名为 `lock` 的 `pthread_mutex_lock` 变量。应使用 *单一* 锁，以确保吝啬鬼和挥霍者线程竞争的是 *同一把* 锁。该锁被声明为 `static`，但也可以声明为 `extern`。

*   该锁在 `update` 函数中使用。要更新 `account`，线程必须首先获取锁，此处以 `if` 子句的条件形式表示。`pthread_mutex_lock` 函数返回 0 表示锁已被成功获取。

*   一旦线程完成更新，它就会释放锁，以便其他线程可以尝试获取它。

完成这些修改后，当吝啬鬼和挥霍者线程终止时，`saveSpend` 程序始终将 `account` 的值打印为 0。

在修复 `saveSpend` 程序时，还建议进行一项额外修改。在吝啬鬼和挥霍者线程终止后，不再需要该锁；因此，应将其销毁。`main` 函数可修改如下：

```
...
pthread_join(spendt, NULL);
pthread_mutex_destroy(&lock); /** 新增 **/
```

对 `pthread_mutex` 的高级总结似乎很有必要：

*   要执行加锁的临界区，线程必须首先获取锁。完成临界区执行后，线程应释放锁，以使其他线程能够获取该锁，从而防止死锁。

*   如果多个线程竞争同一把锁，实现机制会确保恰好只有一个线程能获取它。

*   通常，像 `pthread_mutex` 这样的互斥锁并不保证公平性。例如，如果两个线程竞争同一把锁，互斥锁的实现并 *不* 保证每个线程有一半的成功机会。然而，`saveSpend` 程序通过其他逻辑确保了 *吝啬鬼* 和 *挥霍者* 线程的执行次数相同。

如果使用足够大的循环次数（例如 10,000,000）作为命令行参数来运行修复后的 `saveSpend` 程序，与原始版本相比，会明显感觉到速度变慢。互斥是有性能代价的，它强制临界区以单线程方式执行；在此代码示例中，这一代价确保了 `saveSpend` 程序能正确运行。

## 7.8 多线程中的死锁

死锁可能发生在多进程或多线程环境中。在多线程环境下，仅需两个线程（`T1` 和 `T2`）就可能发生死锁。要访问共享资源 `R`，`T1` 或 `T2` 必须同时持有两把锁（`L1` 和 `L2`）。假设两个线程都试图访问 `R`，其中 `T1` 成功获取了锁 `L1`，而 `T2` 成功获取了锁 `L2`。此时，每个线程都无限期地等待对方释放其持有的锁——从而导致死锁。当然，死锁通常是无意中发生的，但接下来的代码示例试图人为制造死锁。

清单 7-16 线程死锁示例

```
/** 编译命令：gcc -o deadlock deadlock.c -lpthread **/
#include 
#include 
#include 
#include 
#include 
static pthread_mutex_t lock1, lock2; /** 两把锁保护资源 **/
static int resource = 0;             /** 资源 **/
void grab_locks(const char* tname,
const char* lock_name,
const char* other_lock_name,
pthread_mutex_t* lock,
pthread_mutex_t* other_lock) {
printf("%s 正在尝试获取 %s...\n", tname, lock_name);
pthread_mutex_lock(lock);
printf("%s 已获取 %s\n", tname, lock_name);
if (0 == strcmp(tname, "thread1")) usleep(100); /** 修复已应用！ **/
printf("%s 正在尝试获取 %s...\n", tname, other_lock_name);
pthread_mutex_lock(other_lock);
printf("%s 已获取 %s\n", tname, other_lock_name);
resource = (0 == strcmp(tname, "thread1")) ? -9999 : 1111;
pthread_mutex_unlock(other_lock);
pthread_mutex_unlock(lock);
}
void* thread1() {
grab_locks("thread1", "lock1", "lock2", &lock1, &lock2); /* lock1...lock2 */
return NULL;
}
void* thread2() {
grab_locks("thread2", "lock2", "lock1", &lock2, &lock1); /* lock2...lock1 */
return NULL;
}
void main(){
pthread_t t1, t2;
pthread_create(&t1, NULL, thread1, NULL);     /* 启动线程 1 */
pthread_create(&t2, NULL, thread2, NULL);     /* 启动线程 2 */
pthread_join(t1, NULL);           /* 等待线程 1 */
pthread_join(t2, NULL);           /* 等待线程 2 */
printf("数值: %i (不太可能打印出来...)\n", resource);
}
```

`deadlock` 程序（参见清单 7-16）很可能但并非必然会发生死锁。尽管程序意图制造死锁，但代码仍可能以不发生死锁的方式执行。然而，在一次示例运行中，`deadlock` 程序产生了如下输出：

```
thread1 正在尝试获取 lock1...
thread1 已获取 lock1
thread2 正在尝试获取 lock2...
thread2 已获取 lock2
thread2 正在尝试获取 lock1...
thread1 正在尝试获取 lock2...
```

代码分析揭示了所发生的情况。

*主线程* 创建了两个线程：`t1` 和 `t2`。线程 `t1` 首先被创建，输出也证实了 `t1` 首先开始执行——尽管执行顺序是不确定的。有两把锁，`lock1` 和 `lock2`，它们保护着 `resource` 这个 `int` 变量：线程 `t1` 试图将该变量设置为 -9999，而线程 `t2` 则试图将其设置为 1111。要设置该变量，线程必须获取 *两把* 锁。

线程 `t1` 的启动函数是 `thread1`，`t2` 的启动函数是 `thread2`。这些函数随后立即调用 `grab_locks` 函数，但传入的参数顺序不同。回想一下，在多线程中，每个线程都有自己的参数和局部变量副本。

根据前面显示的输出，`grab_locks` 的并发执行可以总结如下：

1. 线程 `t1` 成功获取了 `lock1`，但尝试获取 `lock2` 失败。在获取 `lock1` 后，线程 `t1` 休眠了 100 微秒——事实证明，这段时间足以让线程 `t2` 获取 `lock2`。

2. 在获取 `lock2` 后，线程 `t2` 尝试获取 `lock1`，而 `lock1` 已被线程 `t1` 持有。此时，`t1` 持有 `lock1`，`t2` 持有 `lock2`。

3. `grab_locks` 函数中的最后两条语句用于释放锁。然而，两个线程都无法执行到释放代码，因为每个线程都需要先获取对方已经持有的锁——死锁发生。

# 为什么 deadlock 程序不一定会发生死锁？

在我的台式机上，如果从`grab_locks`函数中移除`usleep`调用，就不会发生死锁。如果传递给`usleep`的参数足够小，也不会发生死锁。即使使用当前的`usleep`值 100，线程`t1`仍有可能在线程`t2`开始执行之前就获取了两把锁。在多处理器机器上，也有可能线程`t2`被调度到比`t1`更快的处理器上；结果，`t2`在线程`t1`开始执行之前就获取了两把锁。持有两把锁的线程可以继续执行到释放代码：此时不会发生死锁。`deadlock`程序试图制造死锁，但即便如此，也需要通过设置线程`t1`在获取第一把锁后的休眠时间来进行一些实验。

`deadlock`程序试图制造死锁，但现实世界中的挑战是，一个并发程序虽然设计上旨在避免死锁，却仍然发生了死锁。现代数据库系统通常至少包含一个死锁检测模块。然而，一般来说，软件系统既不会检测、预防死锁，也不会从死锁中恢复。因此，避免死锁的重担就落在了程序员身上，他们需要编写能够避免死锁的代码。

## 7.9 SIMD 并行

SIMD 这个缩写词于 20 世纪 60 年代中期提出，是 Flynn 并行计算分类法的一部分。SIMD 代表*单指令流、多数据流*。Flynn 的分类法还引入了其他缩写词（例如，MIMD 代表*多指令流、多数据流*）来描述并行计算的其他方法。本节重点介绍 SIMD 并行。

想象一下，整数值被收集在数组中，并且有一段代码将每个元素的值加倍。传统的方法是遍历数组，一次处理一个元素，将每个值加倍。在 SIMD 架构中，一条指令将并行地对每个元素执行。串行或迭代计算让位于一步到位的并行计算，其性能提升既直观又引人注目。

到目前为止所研究的并发程序无需任何程序员干预即可成为真正的并行程序。如果多处理或多线程程序碰巧在多处理器机器（现在是常态）上执行，那么操作系统会通过将进程/线程调度到不同的处理器上，将并发程序转换为并行程序。SIMD 并行的不同之处在于*并行指令*发挥作用。因此，SIMD 是一种*指令级并行*，它需要底层架构支持。

SIMD 并行的吸引力显而易见。即使是日常应用程序也经常遍历数组，对每个元素执行相同的操作。对于大小为 *N* 的数组，这种迭代方法需要顺序执行 *N* 条指令。为简单起见，假设每条指令需要一个系统时钟周期。在这种情况下，将数组元素加倍需要 *N* 个时钟周期。如果加倍操作可以在一条 SIMD 指令中完成，所需时间将从 *N* 个时钟周期减少到大约一个时钟周期，尽管设置并行加法会有不小的开销。

一段时间以来，计算机已经配备了专为 SIMD 设计的设备。图形处理单元（GPU）就是一个例子；实际上，缩写词`GP_GPU`描述了为*通用*而非仅图形专用处理而设计的 GPU。有各种 C 语言库和整个框架致力于将这些设备用于 SIMD 处理。本节则另辟蹊径，重点介绍标准 C 编译器现在如何能够使用原生 SIMD 指令，特别是在现代 Intel 和 AMD 机器上。（ARM Neon 机器同样支持 SIMD。）

在 20 世纪 90 年代末，Intel 发布了支持 MMX 指令集的 P5（*P* 代表 *Pentium*）系列微处理器，这是迈向 SIMD 并行的第一步。与该指令集相关的 MM 寄存器以及指令集本身，很快就被不同版本的 SSE（流式 SIMD 扩展）所取代（例如，SSE2 和 SSE4）。SSE 的 XMM 寄存器大小为 128 位，数量很少——最初只有八个，但后来增加到十六个。SIMD 架构和指令集一直在不断发展。例如，XMM 寄存器（128 位）现在有了兄弟寄存器：YMM 寄存器（256 位）和 ZMM 寄存器（512 位）。

```c
#include 
#define Length 8
typedef double doubleV8 __attribute__ ((vector_size (Length * sizeof(double)))); /** 关键 **/
void main() {
doubleV8 dataV1 = {1.1, 2.2, 3.3, 4.4, 5.5, 6.6, 7.7, 8.8};  /* dataV1 上没有方括号 */
doubleV8 dataV2 = {4.4, 6.6, 1.1, 3.3, 5.5, 2.2, 3.3, 5.5};  /* dataV2 上没有方括号 */
doubleV8 add = dataV1 + dataV2;
doubleV8 mul = dataV1 * dataV2;
doubleV8 div = dataV1 / dataV2;
int i;
for (i = 0; i < Length; i++)
printf("%f ", add[i]); /* 5.500000 8.800000 4.400000 7.700000 11.000000 8.800000 11.000000 14.300000 */
putchar('\n');
for (i = 0; i < Length; i++)
printf("%f ", mul[i]); /* 4.840000 14.520000 3.630000 14.520000 30.250000 14.520000 25.410000 48.400000 */
putchar('\n');
for (i = 0; i < Length; i++)
printf("%f ", div[i]); /* 0.250000 0.333333 3.000000 1.333333 1.000000 3.000000 2.333333 1.600000 */
putchar('\n');
}
```

清单 7-17：一个用 C 语言编写的 SIMD 程序

`simd`程序（见清单 7-17）包含一个`typedef`，它触发 C 编译器使用原生 SIMD 指令和支持性的架构组件，特别是 SIMD 寄存器。`typedef`通过使用一个特殊属性，使`doubleV8`成为`double`向量的别名：

```c
__attribute__ ((vector_size (Length * sizeof(double)))
```

`__attribute__`说明符前后各有两个下划线。指定的属性是`vector_size`，其值为`Length`（定义为 8）乘以`sizeof(double)`（通常为 8 字节）。因此，`doubleV8`实例被定义为一个包含八个 8 字节浮点值的向量，总共需要 512 位。

有了这个`typedef`，剩余代码中的算术运算就很容易阅读——并且效率极高。首先，两个`doubleV8`变量`dataV1`和`dataV2`都被初始化。注意，通常与数组关联的方括号不见了。这里，为了回顾，是向量`dataV1`的初始化：

```c
doubleV8 dataV1 = {1.1, 2.2, 3.3, 4.4, 5.5, 6.6, 7.7, 8.8};
```

向量`dataV1`和`dataV2`可以与索引一起使用，正如代码末尾的三个循环所示：

```c
printf("%f ", div[i]); /* 打印第 i 个值 */
```

然而，对向量进行加、乘、除的算术运算在源代码中各是一条语句。这里，为了回顾，是两个向量的乘法：

```c
doubleV8 mul = dataV1 * dataV2; /* 没有循环！ */
```

现在，标准编译器使得在 C 语言本身中进行 SIMD 编程变得简单直接，无需任何额外的库或工具。当然，底层架构必须支持机器级的 SIMD 指令。可以合理地预期，SIMD 架构将继续改进，并且 C 编译器将继续生成利用不断发展的 SIMD 指令集和架构的代码。

## 7.10 接下来是什么？

下一章涵盖各种主题，以便更好地了解 C 语言中可用的库，包括标准库和第三方库。还有一节是关于从头开始构建软件库。像往常一样，代码示例突出了 C 语言的能力和灵活性。

即将出现的代码示例涵盖了用于模式匹配和数据验证的正则表达式；用于在代码模块中强制执行条件的断言；用于国际化的区域设置管理；将 C 代码编译为 WebAssembly 以用于高性能 Web 模块；用于进程间通信的信号；以及软件库的构建、部署和使用（由 C 和 Python 客户端使用）。