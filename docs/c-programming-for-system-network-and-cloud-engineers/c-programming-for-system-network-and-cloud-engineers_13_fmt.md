# 10. 学习用于虚拟化的 C 编程技能

在第 5 章“C 语言内存管理编程”和第 6 章“C 程序员的进程与线程管理任务”中，我们学习了如何使用 C 语言编程概念以及多进程和进程间通信等 Linux 特性来处理大型和高性能应用程序。在本章中，你将理解命名空间和控制组（cgroups）等 Linux 特性在系统上实现轻量级虚拟化概念的重要性。命名空间和 cgroups 是实现当今广泛使用的容器化技术（如 Docker）的关键构建模块。此外，大多数流行的公有云平台（如 Google Cloud、AWS、Azure）也仅基于容器化技术构建。

有趣的是，Linux 提供了使用与命名空间和 cgroups 相关的重要系统调用来编程虚拟化概念的方法。在本章中，你将学习如何使用 C 语言编程以及命名空间和 cgroups 等 Linux 特性来实现进程、内存和网络虚拟化等虚拟化概念。作为实践的一部分，你将进行与设置命名空间（如用户、进程、内存、IPC 和网络）相关的动手操作，以便为进程实现合适的虚拟化环境。

具体来说，本章将涵盖以下主题：
1.  Linux 命名空间简介
2.  学习如何编程 Linux 命名空间
3.  实验进程和内存命名空间
4.  实验网络命名空间

## Linux 命名空间简介

虚拟化技术是当今流行公有云平台的关键构建模块。通常，系统管理员会在运行操作系统的物理服务器（计算服务器）上，使用合适的虚拟机来部署数据库、Web、代理和缓存服务器。虚拟机（VM）有助于将软件应用程序及其自身的操作系统和配置打包并部署，以隐藏底层物理服务器及其操作系统的复杂性，从而实现资源共享。实际上，虚拟机运行在虚拟机监控程序（VMware、VirtualBox）之上，而虚拟机监控程序（参见图 10-1）通过分区、共享和控制底层物理服务器资源（如 CPU、内存、存储和网络带宽）来处理复杂性。

![图示说明虚拟机（VM）架构。显示了三个虚拟机，分别标记为 VM1、VM2 和 VM3。每个虚拟机包含一个应用程序（分别标记为 App 1、App 2 和 App 3），以及二进制文件/库和一个客户操作系统。虚拟机下方是虚拟机监控程序层。底部图标代表计算、存储和网络资源。](img/652338_1_En_10_Fig1_HTML.jpg)
图 10-1 虚拟机部署

另一方面，在许多场景中，软件应用程序可以通过共享底层内核（而非专用操作系统）在隔离的执行环境中运行。这个概念被称为轻量级虚拟化。在轻量级虚拟化环境中，应用程序使用容器部署在底层物理服务器上（参见图 10-2）。

![图示说明容器化架构。显示了三个容器，分别标记为“Container1”、“Container2”和“Container3”，每个容器包含一个应用程序（“App 1”、“App 2”、“App 3”）和“Bins/Lib”。容器下方是一个标记为“操作系统”的块。底部图标代表“计算”、“存储”和“网络”，表示基础设施组件。](img/652338_1_En_10_Fig2_HTML.jpg)
图 10-2 容器部署

容器为物理服务器上的应用程序提供了一个打包的、隔离的执行环境。当容器运行时，内核虚拟化特性（如命名空间）以虚拟化进程、内存和网络栈的形式提供专用的计算、内存和网络资源。此外，容器可以配置必要的 CPU、内存、存储和网络带宽资源限制。然后，在容器运行时，底层内核特性 cgroups 会监控和控制容器资源。在本节中，我们将首先学习 Linux 命名空间和 cgroups 的详细信息。

### Linux 命名空间

Linux 命名空间本质上是对内核资源（如进程、虚拟内存和网络栈）进行分区。例如，Linux 内核提供了以下命名空间：进程层次结构命名空间、虚拟内存命名空间、用户组命名空间、网络命名空间等。这些 Linux 命名空间可以与一个进程打包在一起，并在运行 Linux 内核的物理服务器上为该进程提供其自身的虚拟化执行环境。作为动手实践的一部分，我们将学习如何将进程与以下重要的 Linux 内核命名空间关联起来：

*   `CLONE_NEWPID`：在 Linux 系统上，将进程与新的 PID 命名空间关联后，可以运行该进程，使其拥有自己的进程层次结构，其中包含唯一的父进程和子进程 ID，这些 ID 不会与物理服务器上运行的任何现有进程冲突。
    *   例如，在 Linux 操作系统上，进程层次结构树以 PID (1) 为根节点开始，其子进程树包含唯一的 PID。为了虚拟化 PID 命名空间，可以将一个新进程与 `NEWPID` 命名空间关联，然后新的进程树就可以拥有自己唯一的 PID，包括 PID 1 和其他 PID。新的进程 PID 树与 Linux 操作系统的主 PID 树完全隔离。
*   `CLONE_NEWUTS`：使用 `NEWUTS` 命名空间，可以为进程配置其唯一的主机名和域名，以避免与底层系统发生冲突。
    *   例如，在物理系统上使用 `NEWUTS` 命名空间运行的 Web 服务器，会隔离底层物理系统的主机名和域名，以避免冲突。
*   `CLONE_NEWUSER`：配置进程使用新的用户命名空间运行非常重要，这样可以脱离底层物理系统的 root 和用户权限，并隔离该进程。
    *   例如，在 root 用户登录状态下，如果我们使用 `NEWUSER` 运行一个进程，那么该新进程将无法访问 root 用户可访问的文件。
        *   这意味着，如果 root 不允许其他用户对其 `sample.txt` 文件进行读写操作，那么即使以 root 身份登录，使用 `NEWUSER` 命名空间运行的进程也无法访问 `sample.txt`。
*   `CLONE_VM`：通常，使用 `fork` 创建子进程时，父进程和子进程会使用各自的虚拟内存副本运行。因此，它们无法共享底层的虚拟内存。当进程与 `VM` 命名空间结合时，可以共享虚拟内存，因此该进程能够直接访问其父进程的虚拟内存。
    *   例如，将 `VM` 命名空间与进程一起使用，可以在无需任何 IPC 方式的情况下，直接共享父进程的虚拟内存。
*   `CLONE_NEWIPC`：使用 `NEWIPC` 命名空间运行新进程非常重要，可以禁用对父进程设置的 IPC 结构（如共享内存、FIFO 和消息队列）的访问。此外，新进程可以设置自己的 IPC 结构（如共享内存、FIFO 和消息队列），这些结构与父进程隔离。
    *   例如，可以为使用 `NEWIPC` 命名空间运行的进程组设置唯一的 IPC 结构。
*   `CLONE_NEWNET`：使用 `NEWNET` 命名空间运行进程有助于为该进程配置其自己的网络访问接口、网桥、子网、IP 地址、路由表和防火墙规则。
    *   例如，可以运行一组拥有自己虚拟网络的进程，这些网络与物理系统网络隔离。

在本节中，我们了解了为进程设置的各种命名空间的详细信息，以便进程在运行 Linux 内核的物理服务器上的虚拟化执行环境中运行。命名空间有助于设置虚拟化环境，而 cgroups 则有助于实现物理服务器资源限制的配置、监控和控制方法。接下来，我们将学习 Linux 支持的各种 cgroups。

### Linux cgroups

控制组（cgroups）是充分实现轻量级虚拟化概念的重要概念。命名空间确保进程在物理系统上各自隔离的环境中执行，而 cgroups 概念则有助于监控资源（CPU、内存、带宽）使用情况，并根据相应的 cgroups 规则控制或限制进程的资源使用。在 Linux 操作系统上，可以为 CPU、内存、IO 设备等创建控制组（cgroup）。一旦为某个资源（CPU、内存等）创建了带有特定规则的 cgroup，该 cgroup 就像一个控制器，用于监控并对分配给该 cgroup 的进程执行规则。例如，在 Linux 操作系统上，允许实现以下 cgroups：

*   **内存控制组**：在 Linux 上，可以通过配置主内存限制来设置各种内存控制组，进程可以加入这些内存控制组。
    *   创建内存 cgroup 后，应设置以下重要参数来限制进程对用户空间内存、内核内存和 TCP 缓冲区内存的使用：
        *   `memory.limit_in_bytes`
        *   `memory.kmem.limit_in_bytes`
        *   `memory.kmem.tcp.usage_in_bytes`
    *   在内存控制组下运行进程时，可以监控以下重要指标，例如总使用量、最大使用量和失败计数：
        *   `memory.stat`
        *   `memory.usage_in_bytes`
        *   `memory.max_usage_in_bytes`
        *   `memory.failcnt`
        *   `memory.kmem.failcnt`
        *   `memory.kmem.tcp.failcnt`
*   **CPU 控制组**：在 Linux 上，可以通过配置 CPU 资源限制来设置各种 CPU 控制组，进程可以加入这些 CPU 控制组。
    *   创建 CPU cgroup 后，可以设置以下重要参数来限制进程的 CPU 调度时间使用量：
        *   `cpu.rt_period_us, cpu.cfs_period_us:` 最大调度周期（微秒）
        *   `cpu.cfs_quota_us, cpu.rt_runtime_us:` 在最大调度周期内允许的 CPU 时间百分比
        *   `cpu.shares:` 可设置
    *   在 CPU 控制组下运行进程时，可以监控以下重要指标，例如 CPU 使用量：
        *   `cpuacct.usage:` 报告 cgroup 中所有任务消耗的总 CPU 时间（纳秒）。
        *   `cpuacct.usage_percpu:` 报告 cgroup 中所有任务在每个独立 CPU 核心上消耗的 CPU 时间（纳秒）。
*   **IO 控制组 (BLKIO)**：在 Linux 上，可以通过配置 blkio 资源来设置各种 IO 设备操作控制组，进程可以加入这些 blkio 控制组。
    *   创建 blkio cgroup 后，可以设置以下重要参数来限制进程对 IO 设备的读写操作使用量：
        *   `blkio.throttle.read_bps_device` 和 `blkio.throttle.write_bps_device`：基于每秒位数限制 IO 操作
        *   `blkio.throttle.read_iops_device` 和 `blkio.throttle.write_iops_device`：基于每秒 IO 操作数限制
    *   在 IO 控制组下运行进程时，可以监控以下重要指标，例如 IO 使用量：
        *   `blkio.io_serviced` 和 `blkio.io_service_bytes`
*   **网络控制组**：在 Linux 上，使用 cgroups 控制器 `net_cls` 和 `net_prio`，可以设置网络资源的限制。
    *   `net_cls`：使用此控制器，可以为网络进程分配一个网络类别 ID。然后，可以根据此类别 ID 对进程产生的流量进行分类，以控制流量网络资源，例如带宽利用率。
    *   `net_prio`：使用此控制器，可以为网络进程分配一个优先级。然后，IP 层可以根据优先级处理进程产生的流量，用于数据包的路由和调度。

接下来，我们将学习如何使用 Linux 系统调用在 C 应用程序中使用 Linux 命名空间和 cgroups。

## 学习如何编写 Linux 命名空间与 cgroups 程序

C 语言开发者可以利用 Linux 命名空间相关的系统调用（如 `unshare`、`setns` 和 `clone`）来实现虚拟化概念，例如设置一个具有自身特性的隔离进程执行环境，这些特性包括进程树层次结构、用户组、UNIX 分时系统（UTS）、虚拟内存和网络栈。此外，Linux 的 cgroups 功能将帮助开发者为进程组实施合适的资源控制器，以监控和控制 CPU、内存、IO 和网络等重要资源。在本节中，我们将学习以下概念：
*   从继承的命名空间中分离进程
*   将进程附加到现有的命名空间
*   使用合适的命名空间克隆新进程
*   学习设置和使用控制组

### 从继承的命名空间中分离进程

当使用 `fork` 创建进程时，父进程和子进程都会关联并共享以下命名空间：
*   PID 命名空间
*   IPC 命名空间
*   用户命名空间
*   UTS 命名空间
*   挂载命名空间
*   网络命名空间

这意味着子进程可以直接访问父进程的执行环境。因此，子进程可以直接更新父进程的执行环境。如果父进程希望其子进程在独立的隔离执行环境中执行，这种方法将无济于事。例如，子进程不应访问从父进程继承的私有文件、网络配置或 IPC 结构，那么仅通过 `fork` 从父进程创建一个新进程是没用的。

仔细观察，有必要在物理服务器上让父进程和子进程都在各自的隔离环境中执行。这意味着需要实现虚拟化概念，以使进程保持在自己的执行环境中，并控制它们各自的资源利用率。

在 Linux 上，使用 `unshare` 系统调用，可以将命名空间从进程中分离。让我们首先学习如何使用 `unshare` 系统调用。

#### Unshare 系统调用用法

开发者使用带有以下标志的 `unshare` 系统调用，将子进程与其父进程的命名空间解除关联，并将其关联到相应的新命名空间。
*   `CLONE_NEWPID`
*   `CLONE_NEWUSER`
*   `CLONE_NEWUTS`
*   `CLONE_NEWIPC`
*   `CLONE_NEWNET`

例如，在一个程序中，要分离其现有的网络命名空间并使用新的网络命名空间运行，则以下代码片段很有用：
```c
#define _GNU_SOURCE
#include <sched.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>
#include <sys/types.h>
int main() {
    system("ip a");
    if (unshare(CLONE_NEWUTS) == -1)
    {
        perror("unshare");
        exit(EXIT_FAILURE);
    }
    system("ip a");// 从此刻起，可以使用新的网络命名空间执行程序。
};
```

在上面的例子中，程序与父进程共享所有其他命名空间；只有网络命名空间会与父进程解除关联，并且程序执行将附加到新的网络命名空间。

也可以使用按位或运算符配合合适的命名空间标志来解除多个命名空间（例如，网络和 UTS）的关联，如下所示：
```c
if (unshare(CLONE_NEWUTS|CLONE_NEWNET) == -1)
{
    perror("unshare");
    exit(EXIT_FAILURE);
}
```

总之，`unshare` 有助于小心地解除与不必要的命名空间的关联，并为进程执行实现合适的隔离执行环境。这是在 Docker 技术中实现虚拟化概念的基本步骤之一。接下来，我们将学习使用 `unshare` 从特定命名空间分离的基本实现。

#### 使用 unshare 从 UTS 命名空间分离

在此示例中，我们将通过解除与从父进程继承的 UTS 命名空间的关联来运行一个进程。然后，该进程使用全新的 UTS 命名空间运行，并将其主机名更改为 newhost。在以下程序中，我们使用 `gethostname` 来显示进程的主机名，并使用 `system` 函数来更改主机名。
```c
#define _GNU_SOURCE
#include <sched.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>
#include <sys/types.h>
int main()
{
    char hostname[256];
    int result = gethostname(hostname, sizeof(hostname));
    printf("Before Unshare the current process%d hostname %s\n",getpid(), hostname);
    if (unshare(CLONE_NEWUTS) == -1)
    {
        perror("unshare");
        exit(EXIT_FAILURE);
    }
    system("hostname newname");
    result = gethostname(hostname, sizeof(hostname));
    printf("After Unshare the current process%d hostname %s\n",getpid(), hostname);
    return 0;
}
```

将上述代码保存到 `unshare1.c` 中，并使用以下命令执行：
```
#gcc unshare1.c
#sudo ./a.out
Before Unshare the current process46083 hostname iiitdmk-HP-ProDesk-600-G5-MT
After Unshare the current process46083 hostname newname
```

然后，为了确认原始主机名没有改变，我们可以使用以下命令检查：
```
#hostname
iiitdmk-HP-ProDesk-600-G5-MT
```

接下来，让我们看看如何将进程从父进程的用户命名空间中分离。

## 使用 `unshare` 从用户命名空间分离

在此示例中，我们将通过解除与其父用户命名空间的关联，并使用全新的用户命名空间来运行一个进程。

```c
int main()
{
printf("Before Unshare the current process%d uid %d\n",getpid(), getuid());
if (unshare(CLONE_NEWUSER) == -1)
{
perror("unshare");
exit(EXIT_FAILURE);
}
printf("After Unshare the current process%d uid %d\n",getpid(), getuid());
return 0;
}
```

将上述代码保存到 `unshare2.c` 中，并使用以下命令执行：

```bash
#gcc unshare2.c
#./a.out
Before Unshare the current process46398 uid 1000
After Unshare the current process46398 uid 65534
```

然后，为了确认原始父进程的用户 ID 没有改变，我们可以使用以下命令检查：

```bash
$ id
uid=1000(iiitdmk) gid=1000(iiitdmk) groups=1000(iiitdmk)
```

## 使用 `unshare` 从网络命名空间分离

在此示例中，我们将使用全新的网络命名空间运行一个进程，并测试进程在 `unshare` 前后的 IP 地址配置。

```c
int main()
{
printf("Before Unshare the current process%d \n",getpid());
system("ip a");
if (unshare(CLONE_NEWNET) == -1)
{
perror("unshare");
exit(EXIT_FAILURE);
}
printf("After Unshare the current process%d \n",getpid());
system("ip a");
return 0;
}
```

将上述代码保存到 `unshare3.c` 中，并使用以下命令执行：

```bash
#gcc unshare3.c
#./a.out
Before Unshare the current process46650
1: lo: <LOOPBACK> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
inet 127.0.0.1/8 scope host lo
valid_lft forever preferred_lft forever
inet6 ::1/128 scope host
valid_lft forever preferred_lft forever
2: eno1: <BROADCAST,MULTICAST> mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
link/ether 84:a9:3e:71:80:39 brd ff:ff:ff:ff:ff:ff
altname enp0s31f6
3: enx00e04d6df09d: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
link/ether 00:e0:4d:6d:f0:9d brd ff:ff:ff:ff:ff:ff
inet 172.16.80.34/23 brd 172.16.81.255 scope global dynamic noprefixroute enx00e04d6df09d
valid_lft 672216sec preferred_lft 672216sec
inet6 fe80::60b7:8bb4:d85:ee1f/64 scope link noprefixroute
valid_lft forever preferred_lft forever
After Unshare the current process46650
1: lo: <LOOPBACK> mtu 65536 qdisc noop state DOWN group default qlen 1000
link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
```

从上面的输出中观察到，在 `unshare` 之前，进程使用父进程的网络接口和配置；在 `unshare` 之后，该进程使用全新的网络接口和配置运行。因此，我们找不到子进程的许多接口。

接下来，让我们学习如何使用 `setns` 将进程加入现有的命名空间。

## 将进程附加到现有命名空间

通过使用 `unshare`，我们已经学习了如何与父命名空间分离并关联到相应的新命名空间。在本节中，我们将学习如何使用 `setns` 系统调用将进程附加到现有命名空间。例如，使用 `unshare` 可以设置以下新命名空间：

*   PID 命名空间
*   IPC 命名空间
*   User 命名空间
*   UTS 命名空间
*   Mount 命名空间
*   Network 命名空间

接下来，我们将学习如何使用 `unshare` 命令设置命名空间，以及如何使用 `setns` 让进程加入这些命名空间。

### 使用 `unshare` 设置新命名空间并通过 `setns` 附加

例如，要设置一个新的 UTS 命名空间并运行一个 shell，以下命令很有用：

```bash
sudo unshare --uts /bin/bash
```

然后，通过以下命令观察该 shell 是否在新 UTS 命名空间中运行，以确认它更改了主机名并进行验证：

```bash
#hostname newnshost
#hostname
newnshost
```

在另一个终端上，通过以下命令检查主机名并进行验证以确认：

```bash
#hostname
anil-XXX..
```

接下来，学习如何访问此命名空间以关联进程。首先，我们需要使用以下命令记下执行 `unshare` 的 bash/shell 命令的进程 ID：

```bash
..
#ps -ax
47201 pts/1   S      0:00 sudo unshare --uts /bin/bash
47204 pts/1   S+     0:00 /bin/bash
```

记下执行 bash/shell 命令的进程 ID，然后要让一个进程访问其 UTS 命名空间，该进程应在其程序中打开以下命名空间文件：

```
/proc/47204/ns/uts
int fd;
fd = open(exist_ns, O_RDONLY | O_CLOEXEC);
```

然后，要将进程附加到该命名空间，应使用 `setns` 系统调用，如下所示：

```c
if (setns(fd, CLONE_NEWUTS) == -1)
{
perror("setns");
close(fd);
exit(EXIT_FAILURE);
}
```

接下来，让我们学习如何使用 `unshare` 设置以下命名空间，并在进程中使用 `setns` 附加到它们：

*   UTS 命名空间
*   User 命名空间
*   Network 命名空间

### 使用 `setns` 附加到现有 UTS 命名空间

例如，要设置一个新的 UTS 命名空间并运行一个 shell，以下命令很有用：

```bash
sudo unshare --uts /bin/bash
```

接下来，使用以下命令记下执行 `unshare` 的 bash/shell 命令的进程 ID：

```bash
..
#ps -ax
47201 pts/1   S      0:00 sudo unshare --uts /bin/bash
47204 pts/1   S+     0:00 /bin/bash
```

接下来，在以下程序中，将打开现有的 UTS 命名空间：`/proc/47204/ns/uts`，以便为程序设置命名空间，如下所示：

```c
#define _GNU_SOURCE // 需要 setns()
#include 
#include 
#include 
#include 
#include 
#include 
#include 
int main(int argc, char *argv[])
{
const char *exist_ns = argv[1];
int fd;
printf("在取消共享之前，当前进程%d \n",getpid());
system("hostname");
fd = open(exist_ns, O_RDONLY | O_CLOEXEC);
if (fd == -1)
{
perror("open");
exit(EXIT_FAILURE);
}
if (setns(fd, CLONE_NEWUTS) == -1)
{
perror("setns");
close(fd);
exit(EXIT_FAILURE);
}
printf("成功将进程 %d 附加到现有命名空间: %s\n", getpid(), exist_ns);
system("hostname");
close(fd);
return 0;
}
```

将上述代码保存到 `setns1.c` 中，并使用以下命令执行：

```bash
#gcc setns1.c
#sudo ./a.out /proc/47204/ns/uts
在取消共享之前，当前进程 47563
iiitdmk-HP-ProDesk-600-G5-MT
成功将进程 47563 附加到现有命名空间: /proc/47204/ns/uts
newnshost
```

从上述输出中，我们可以观察到子进程在设置命名空间之前，运行在继承的 UTS 命名空间中；设置命名空间后，它成功加入了一个全新的现有 UTS 命名空间。

### 附加到现有的 User 和 Network 命名空间

例如，要设置一个新的网络命名空间（testns1），以下命令很有用：

```bash
ip netns add testns1
```

例如，要设置一个新的用户命名空间并运行一个 shell，以下命令很有用：

```bash
unshare -U
```

接下来，使用以下命令记下执行 `unshare` 的 bash/shell 命令的进程 ID：

```bash
..
#ps -ax
49355 pts/1   S+      0:00 -bash
```

接下来，在以下程序中，将打开现有的用户命名空间文件：`/proc/49355/ns/user`，并且要设置现有的网络命名空间（testns1），将打开以下网络命名空间文件：`/var/run/netns/testns1`

```c
int main(int argc, char *argv[])
{
const char *exist_ns1 = argv[1];
const char *exist_ns2 = argv[2];
int fd1,fd2;
printf("在取消共享之前，当前进程%d \n",getpid());
system("ip a");
system("id");
fd1 = open(exist_ns1, O_RDONLY | O_CLOEXEC);
if (fd1 == -1)
{
perror("open");
exit(EXIT_FAILURE);
}
if (setns(fd1, CLONE_NEWNET) == -1)
{
perror("setns");
close(fd1);
exit(EXIT_FAILURE);
}
fd2 = open(exist_ns2, O_RDONLY | O_CLOEXEC);
if (fd2 == -1)
{
perror("open");
exit(EXIT_FAILURE);
}
if (setns(fd2, CLONE_NEWUSER) == -1)
{
perror("setns");
close(fd2);
exit(EXIT_FAILURE);
}
printf("成功将进程 %d 附加到现有命名空间: %s %s\n", getpid(), exist_ns1, exist_ns2);
system("ip a");
system("id");
close(fd1);
close(fd2);
return 0;
}
```

将上述代码保存到 `setns2.c` 中，并使用以下命令执行：

```bash
#gcc setns2.c
#sudo ./a.out /var/run/netns/testns1 /proc/49355/ns/user
在取消共享之前，当前进程 49517
1: lo:  mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
inet 127.0.0.1/8 scope host lo
valid_lft forever preferred_lft forever
inet6 ::1/128 scope host
valid_lft forever preferred_lft forever
2: eno1:  mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
link/ether 84:a9:3e:71:80:39 brd ff:ff:ff:ff:ff:ff
altname enp0s31f6
3: enx00e04d6df09d:  mtu 1500 qdisc fq_codel state UP group default qlen 1000
link/ether 00:e0:4d:6d:f0:9d brd ff:ff:ff:ff:ff:ff
inet 172.16.80.34/23 brd 172.16.81.255 scope global dynamic noprefixroute enx00e04d6df09d
valid_lft 669925sec preferred_lft 669925sec
inet6 fe80::60b7:8bb4:d85:ee1f/64 scope link noprefixroute
valid_lft forever preferred_lft forever
uid=0(root) gid=0(root) groups=0(root)
成功将进程 49517 附加到现有命名空间: /var/run/netns/testns1 /proc/49355/ns/user
1: lo:  mtu 65536 qdisc noop state DOWN group default qlen 1000
link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
uid=65534(nobody) gid=65534(nogroup) groups=65534(nogroup)
```

从上述输出中，我们可以观察到子进程在设置命名空间之前，运行在继承的用户 ID 和网络栈中。设置命名空间后，它成功加入了现有的用户和网络命名空间（`testns1`）。

接下来，让我们学习如何使用特定的命名空间在新的虚拟化环境中启动一个进程。

## 使用合适的命名空间克隆新进程

通过 `unshare`，我们学习了如何将进程与父进程命名空间分离；通过 `setns` 系统调用，我们学习了如何将进程与现有命名空间关联。这两种方法在进程创建后精确处理虚拟化概念方面都非常有用。在本节中，我们将学习如何使用 `clone` 配合新的命名空间配置来启动进程，并在执行期间更改命名空间。与 `fork` 不同，`clone` 通过将特定任务附加到必要的命名空间，有助于将其作为虚拟化进程运行。在处理进程虚拟化任务方面，`clone` 是一个更灵活的系统调用。让我们通过以下代码片段学习如何使用 `clone`：

首先，定义一个示例进程（`process1`），使其在自身的虚拟化执行环境中并行运行：

```c
static int process1(void *arg)
{
printf("PID: %ld\n", (long)getpid());
system("ip a");
return 0;
}
```

然后，要为该进程（`process1`）设置虚拟化执行环境，需要在 `main` 函数中执行以下操作：

```c
clone(process1, tos1, CLONE_NEWPID | SIGCHLD, NULL);
```

最后，要为该进程（`process1`）设置虚拟化执行环境，需要在 `main` 函数中执行以下操作：

*   为进程执行分配必要的栈内存
*   设置合适的命名空间

```c
int main()
{
..
char *stm1;
char *tos1;
..
stm1 = malloc(1024 * 1024);
if (stm1 == NULL)
{
perror("malloc");
exit(1);
}
tos1 = stm1 + (1024 * 1024);
..
pid1 = clone(process1, tos1, CLONE_NEWPID | SIGCHLD, NULL);
}
```

在本节中，我们将学习使用 C 编程在虚拟化环境中设置新进程的以下方法：

*   使用必要的新命名空间启动多个进程
*   使用多个命名空间启动一个进程
*   使用有限的命名空间启动一个进程，之后再附加新的命名空间

## 使用必要的新命名空间启动多个进程

在此示例中，我们将使用 `clone` 系统调用运行两个进程。第一个进程使用其自身的新 PID 命名空间运行；而第二个进程使用其自身的新网络命名空间运行。两个进程都从调用进程继承其他命名空间。我们使用以下代码执行此操作：

```c
#define _GNU_SOURCE
#include 
#include 
#include 
#include 
#include 
static int process1(void *arg)
{
printf("PID: %ld\n", (long)getpid());
system("ip a");
return 0;
}
static int process2(void *arg)
{
printf("PID: %ld\n", (long)getpid());
system("ip a");
return 0;
}
int main()
{
char *stm1, *stm2;
char *tos1,*tos2;
pid_t pid1, pid2;
stm1 = malloc(1024 * 1024);
if (stm1 == NULL)
{
perror("malloc");
exit(1);
}
tos1 = stm1 + (1024 * 1024);
stm2 = malloc(1024 * 1024);
if (stm2 == NULL)
{
perror("malloc");
exit(1);
}
tos2 = stm2 + (1024 * 1024);
pid1 = clone(process1, tos1, CLONE_NEWPID | SIGCHLD, NULL);
if (pid1 == -1)
{
perror("clone");
exit(1);
}
printf("Parent PID: %ld\n", (long)getpid());
printf("Clone PID: %ld\n", (long)pid1);
waitpid(pid1, NULL, 0);
pid2 = clone(process2, tos2, CLONE_NEWNET | SIGCHLD, NULL);
if (pid2 == -1)
{
perror("clone");
exit(1);
}
printf("Parent PID: %ld\n", (long)getpid());
printf("Clone PID: %ld\n", (long)pid2);
waitpid(pid2, NULL, 0);
free(stm1);
free(stm2);
return 0;
}
```

将上述代码保存为 `clone1.c`，并使用以下命令执行：

```
#gcc clone1.c
#sudo ./a.out
Parent PID: 50346
Clone PID: 50347
Child PID: 1
1: lo:  mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
inet 127.0.0.1/8 scope host lo
valid_lft forever preferred_lft forever
inet6 ::1/128 scope host
valid_lft forever preferred_lft forever
2: eno1:  mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
link/ether 84:a9:3e:71:80:39 brd ff:ff:ff:ff:ff:ff
altname enp0s31f6
Parent PID: 50346
Clone PID: 50350
Child PID: 50350
1: lo:  mtu 65536 qdisc noop state DOWN group default qlen 1000
link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
```

从上述输出中，我们可以观察到以下细节：

*   进程-1 使用其自身的 PID 命名空间运行；我们观察到其克隆 PID 为 1，并且它与调用进程共享网络命名空间。因此，我们观察到它显示了调用进程主机网络配置的所有网络接口。
*   进程-2 使用其自身的网络接口和配置运行；我们只观察到一个接口的详细信息。此外，进程-2 与调用进程共享 PID 命名空间；因此，我们观察到克隆 PID 和子 PID 是相同的。

## 使用多个命名空间启动一个进程

在此示例中，我们将使用 `clone` 系统调用运行一个具有多个命名空间的进程。具体来说，在克隆进程时，我们附加了新的 PID 和网络命名空间。我们使用以下代码执行此操作：

```c
#define _GNU_SOURCE
#include 
#include 
#include 
#include 
#include 
static int process1(void *arg)
{
printf("Child PID: %ld\n", (long)getpid());
system("ip a");
return 0;
}
int main()
{
char *stm1;
char *tos1;
pid_t pid1, pid2;
stm1 = malloc(1024 * 1024);
if (stm1 == NULL)
{
perror("malloc");
exit(1);
}
tos1 = stm1 + (1024 * 1024);
pid1 = clone(process1, tos1, CLONE_NEWPID | CLONE_NEWNET|SIGCHLD, NULL);
if (pid1 == -1)
{
perror("clone");
exit(1);
}
printf("Parent PID: %ld\n", (long)getpid());
printf("Clone PID: %ld\n", (long)pid1);
waitpid(pid1, NULL, 0);
free(stm1);
return 0;
}
```

将上述代码保存为 `clone2.c`，并使用以下命令执行：

```
#gcc clone2.c
sudo ./a.out
Parent PID: 50548
Clone PID: 50549
Child PID: 1
1: lo:  mtu 65536 qdisc noop state DOWN group default qlen 1000
link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
```

从上述输出中，我们可以观察到以下细节：

*   进程-1 使用其自身的 PID 命名空间运行；我们观察到其克隆 PID 为 1，并且它不与调用进程共享网络命名空间。
*   进程-1 使用其自身的网络接口和配置运行；因此，我们只观察到一个接口的详细信息。

## 使用受限命名空间启动进程，并随后附加新命名空间

在本示例中，我们将使用 `clone` 系统调用，初始仅以新的 PID 命名空间运行一个进程。但在进程运行过程中，它将被附加到一个现有的网络命名空间（`testns1`）。

例如，要设置一个新的网络命名空间（`testns1`），可以使用以下命令：

```
#ip netns add testns1
```

然后，我们将使用 `setns` 将以下进程附加到命名空间文件：`/var/run/netns/testns1`

我们通过以下代码执行此操作：

```c
#include 
static int process1(void *arg)
{
printf("PID: %ld\n", (long)getpid());
int fd;
printf("Before Unshare the current process%d \n",getpid());
system("ip a");
fd = open("/var/run/netns/testns1", O_RDONLY | O_CLOEXEC);
if (fd == -1)
{
perror("open");
exit(EXIT_FAILURE);
}
if (setns(fd, CLONE_NEWNET) == -1)
{
perror("setns");
close(fd);
exit(EXIT_FAILURE);
}
printf("Successfully the process %d attached with the existing namespace\n", getpid());
system("ip a");
close(fd);
return 0;
}
int main()
{
char *stm1;
char *tos1;
pid_t pid1;
stm1 = malloc(1024 * 1024);
if (stm1 == NULL)
{
perror("malloc");
exit(1);
}
stm1 = tos1 + (1024 * 1024);
pid1 = clone(process1, tos1, CLONE_NEWPID | SIGCHLD, NULL);
if (pid1 == -1)
{
perror("clone");
exit(1);
}
printf("Parent PID: %ld\n", (long)getpid());
printf("Clone PID: %ld\n", (long)pid1);
waitpid(pid1, NULL, 0);
free(stm1);
return 0;
}
```

将上述代码保存为 `clone3.c`，并使用以下命令执行：

```
#gcc clone3.c
#sudo ./a.out
Parent PID: 51201
Clone PID: 51202
Child PID: 1
Before Unshare the current process1
1: lo:  mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
inet 127.0.0.1/8 scope host lo
valid_lft forever preferred_lft forever
inet6 ::1/128 scope host
valid_lft forever preferred_lft forever
2: eno1:  mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
link/ether 84:a9:3e:71:80:39 brd ff:ff:ff:ff:ff:ff
altname enp0s31f6
Successfully the process 1 attached with the existing namespace
1: lo:  mtu 65536 qdisc noop state DOWN group default qlen 1000
link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
```

从上述输出中，我们可以观察到以下细节：

*   进程-1 使用自己的 PID 命名空间运行；我们观察到它的克隆 PID 是 1，并且它最初与调用进程共享一个网络命名空间。因此，我们观察到它显示了调用进程主机网络配置的所有网络接口。
*   进程-1 随后成功加入了现有的网络命名空间（`testns1`）。因此，它使用自己的网络接口和配置运行；我们只观察到一个接口的详细信息。

在本节中，我们将学习使用 C 编程在虚拟化环境中设置新进程的以下方法：

### 学习设置和使用控制组

在本节中，我们将学习如何使用 Linux 控制组（cgroups）来控制和监控进程资源，例如 CPU、内存、IO 设备等。为了使用 Linux cgroups，开发人员应遵循以下步骤：

*   设置合适的资源 cgroup
*   配置 cgroup 的资源限制
*   将进程分配给 cgroup
*   监控属于该 cgroup 的进程的资源利用率

#### 设置合适的资源控制组

在 Linux 上，要为特定资源设置控制组，首先应在以下 Linux cgroups 目录下创建一个唯一的目录：

```
/sys/fs/cgroup/
```

例如，要设置一个内存资源控制组，我们应在 `/sys/fs/cgroup/` 下创建一个唯一的内存 cgroup（例如，`mymgrp`）。

要设置一个示例内存资源控制组，我们可以使用以下代码片段：

```c
#define MEM_CGROUP_DIR "/sys/fs/cgroup/memory/mymgrp"
..
if (mkdir(MEM_CGROUP_DIR, 0755) == -1)
{
perror("Error creating cgroup directory (may already exist)");
}
```

#### 配置资源控制组限制

设置好资源控制组后，正如我们在 Linux cgroups 部分所讨论的，检查并确定为该 cgroup 配置的必要参数。

例如，要为每个进程组设置内存利用率的最大限制，我们应在 `/sys/fs/cgroup/mymgrp` 路径下的内存 cgroup 下创建相应的参数文件。

要将内存控制组的内存利用率最大限制设置为 1 Mb，我们可以使用以下代码片段：

```c
#define MEM_LIMIT "/sys/fs/cgroup/memory/mymgrp/memory.limit_in_bytes"
fd = open(MEM_LIMIT, O_WRONLY);
if (fd == -1)
{
perror("Error opening memory limit file");
return EXIT_FAILURE;
}
unsigned int cl = 1; //Memory limit 1Mb
dprintf(fd, "%dM\n", cl);
close(fd);
```

#### 将进程分配给 cgroup

设置并配置好内存资源控制组限制后，我们应在 `/sys/fs/cgroup/mymgrp` 路径下的内存 cgroup 下创建一个进程分配文件。

例如，要将进程（追加 `pid`）分配到内存 cgroup（`/sys/fs/cgroup/mymgrp`）下，应创建以下文件：`cgroup.procs`。我们可以使用以下代码片段来实现：

```c
#define MEM_CGROUP_PS "/sys/fs/cgroup/memory/mymgrp/cgroup.procs"
..
fd = open(MEM_CGROUP_PS, O_WRONLY | O_APPEND);
if (fd == -1)
{
perror("Error opening cgroup.procs");
return EXIT_FAILURE;
}
dprintf(fd, "%d\n", pid);
close(fd);
```

最后，对于进程执行期间的内存利用率，我们可以识别相应 cgroup 支持的合适参数并使用它。例如，要显示内存 cgroup 的最大内存利用率，我们可以使用以下代码：

```c
system("cat /sys/fs/cgroup/memory/mymgrp/memory.max_usage_in_bytes");
```

在下一节中，我们将练习设置各种进程和内存命名空间，以进行实验并学习 Linux 命名空间和 cgroups 的用法。

## 实验：进程与内存命名空间

在本节中，我们将练习与进程和内存相关的重要 Linux 命名空间。首先，我们将学习如何使用 Linux 命名空间来克隆具有自己虚拟内存或共享虚拟内存的进程。这有助于您通过直接共享虚拟内存来实现进程协调活动。接下来，我们将学习如何设置隔离的 IPC 结构，以确保进程协调活动的虚拟化执行环境。

默认情况下，由 `fork` 或 `clone` 创建的子进程共享父进程的命名空间；因此，有必要检查并保护哪些命名空间可以共享。例如，如果子进程共享了父进程的用户组权限，那么子进程就可以访问父进程的所有私有文件。在这里，您将学习通过隔离父进程和子进程的用户组，新的用户命名空间对于保护父进程私有文件的重要性。

最后，您将练习如何使用 Linux cgroups 控制和监控进程组的 CPU 和内存资源。具体来说，这些动手实践活动将帮助您学习如何设置 cgroups、配置 cgroups、将进程分配给 cgroups 以及监控进程的资源利用率。

在本节中，我们将具体进行以下动手实践活动：

*   共享或隔离进程的虚拟内存
*   为进程协调活动设置隔离的 IPC 结构
*   设置隔离的用户命名空间以保护父进程的继承文件
*   设置内存控制组以限制进程的内存消耗
*   设置 CPU 控制组以限制进程的 CPU 资源

# 动手实践-1

在本动手实践中，我们将学习进程克隆在虚拟内存访问方面的默认行为，并设置进程间的共享虚拟内存访问。主要将进行以下活动：

*   使用`clone`设置两个进程，并按顺序执行（p1->p2）
*   测试进程间对数据段和堆段的访问
*   首先，在不使用任何克隆标志的情况下执行两个进程，观察其在虚拟内存访问方面的行为
*   接着，使用`CLONE_VM`标志执行两个进程，观察其在虚拟内存访问方面的行为
*   最后，理解`CLONE_VM`对于在进程间共享虚拟内存的重要性

## 在进程间共享虚拟内存

1.  在`clonevm.c`中实现这些动手实践任务，具体如下：

2.  首先，包含以下必要的头文件以完成此动手实践：

    ```c
    #define _GNU_SOURCE
    #include <stdio.h>
    #include <stdlib.h>
    #include <unistd.h>
    #include <sys/wait.h>
    #include <sched.h>
    ```

3.  通过声明一个全局变量，在数据段中设置示例数据：

    ```c
    int g=100;
    ```

4.  在堆段中设置示例数据，并为了在进程间提供对堆段的访问，声明一个全局指针变量（`p`）：

    ```c
    int *p;
    ```

5.  定义进程-1 的示例活动，即访问数据段和堆段数据，如下所示：

    ```c
    static int process1(void *arg)
    {
        printf("P1 PID: %ld\n", (long)getpid());
        g=g+100;
        printf("P1 accessing Parent's Data Segment:%d\n", g);
        *p=*p+1;
        printf("P1 accessing Parent's Heap Segment:%d\n", *p);
        return 0;
    }
    ```

6.  定义进程-2 的示例活动，即访问数据段和堆段数据，如下所示：

    ```c
    static int process2(void *arg)
    {
        printf("P2 PID: %ld\n", (long)getpid());
        g=g+100;
        printf("P2 accessing Parent's Data Segment:%d\n", g);
        *p=*p+1;
        printf("P2 accessing Parent's Heap Segment:%d\n", *p);
        return 0;
    }
    ```

7.  在主进程中，为两个进程分配合适的栈大小，如下所示：

    ```c
    int main()
    {
        char *stm1, *stm2;
        char *tos1,*tos2;
        pid_t pid1, pid2;
        stm1 = malloc(1024 * 1024);
        if (stm1 == NULL)
        {
            perror("malloc");
            exit(1);
        }
        tos1 = stm1 + (1024 * 1024);
        stm2 = malloc(1024 * 1024);
        if (stm2 == NULL)
        {
            perror("malloc");
            exit(1);
        }
        tos2 = stm2 + (1024 * 1024);
    ```

8.  在主进程中，使用指针`p`设置堆段数据，并在指针`p`内部分配示例数据：

    ```c
        p = (int*)malloc(sizeof(int));
        if (p == NULL)
        {
            perror("malloc");
            exit(1);
        }
        *p=12345;
        printf("Heap Memory: %d",*p);
    ```

9.  使用`CLONE_VM`标志克隆进程-1 和进程-2，以与主进程及其他进程共享虚拟内存：

    ```c
        pid1 = clone(process1, tos1, CLONE_NEWPID|CLONE_VM| SIGCHLD, NULL);
        if (pid1 == -1)
        {
            perror("clone");
            exit(1);
        }
        printf("Parent PID: %ld\n", (long)getpid());
        printf("Clone P1 PID: %ld\n", (long)pid1);
        waitpid(pid1, NULL, 0);
        pid2 = clone(process2, tos2, CLONE_NEWPID | SIGCHLD, NULL);
        if (pid2 == -1)
        {
            perror("clone");
            exit(1);
        }
        printf("Parent PID: %ld\n", (long)getpid());
        printf("Clone P2 PID: %ld\n", (long)pid2);
        waitpid(pid2, NULL, 0);
    ```

10. 进程-1 和进程-2 执行完成后，在主进程中检查数据段和堆段的内容：

    ```c
        printf("Parent Data Segment %d\n",g);
        printf("Parent Heap Memory Segment: %d\n",*p);
        free(stm1);
        free(stm2);
        return 0;
    }
    ```

11. 将代码保存到`clonevm.c`中，并使用以下命令执行：

    ```bash
    #gcc clonevm.c
    #sudo ./a.out
    ```
    输出示例：
    ```
    Heap Memory: 12345Parent PID: 246021
    Clone P1 PID: 246022
    P1 PID: 1
    P1 accessing Parent's Data Segment:200
    P1 accessing Parent's Heap Segment:12346
    Parent PID: 246021
    Clone P2 PID: 246023
    P2 PID: 1
    P2 accessing Parent's Data Segment:300
    P2 accessing Parent's Heap Segment:12347
    Parent Data Segment 300
    Parent Heap Memory Segment: 12347
    ```

12. 从以上结果可以观察到，`p1`和`p2`正在共享主进程的数据和段。
    1.  由于我们设置了两个进程（p1->p2）按顺序执行。当`p1`更新了数据段变量`g`（从 100 到 200），并使用指针变量更新了堆段内容（从 12345 到 12346）时，这些更改在`p2`访问数据（`g`: 200）和堆段（123456）时得到了体现。
    2.  最后，在`p2`更新了这些段的内容后，主进程访问到了`g`的更新值 300 和`*p`的值 12347。

13. 将代码保存到`clonevm.c`中（不带`CLONE_VM`标志），并使用以下命令执行：

    ```bash
    #gcc clonevm.c
    #sudo ./a.out
    ```
    输出示例：
    ```
    Heap Memory: 12345Parent PID: 246045
    Clone P1 PID: 246046
    Heap Memory: 12345P1 PID: 1
    P1 accessing Parent's Data Segment:200
    P1 accessing Parent's Heap Segment:12346
    Parent PID: 246045
    Clone P2 PID: 246047
    P2 PID: 1
    P2 accessing Parent's Data Segment:200
    P2 accessing Parent's Heap Segment:12346
    Parent Data Segment 100
    Parent Heap Memory Segment: 12345
    ```

14. 从以上结果可以观察到，`p1`和`p2`并未共享主进程的数据和段。
    1.  尽管两个进程（p1->p2）按顺序执行，但当`p1`更新了数据段变量`g`（从 100 到 200），并使用指针变量更新了堆段内容（从 12345 到 12346）时，这些更改并未在`p2`中体现。
    2.  同样，在`p2`更新了这些段的内容后，主进程访问到的`g`值仍为 100，`*p`值仍为 12345。

通过这些实验，我们可以理解，要启用它们之间的虚拟内存共享，必须使用`CLONE_VM`来设置进程。否则，我们不应启用`CLONE_VM`，以避免进程间不必要的数据共享。

接下来，我们将学习如何设置隔离的 IPC 结构，以实现进程间协调活动的虚拟化。

# 动手实践活动-2

在本实践活动中，我们将学习如何隔离主进程的 IPC 结构，使其不被`fork`创建的子进程访问。默认情况下，子进程可以直接访问其主进程的 IPC 结构，导致敏感数据的不必要共享；这种行为可能导致主进程与其子进程之间的安全漏洞。在本实践活动中，我们将学习如何设置主进程与其子进程之间的隔离 IPC 结构。我们将进行以下活动：

*   使用`fork`创建两个进程并按顺序执行（p1->p2）
*   在主进程中使用共享内存 ID 设置一个共享内存
*   测试子进程是否可以访问父进程的共享内存

## 为克隆进程设置隔离的共享内存

1.  在`isolateshm.c`中实现这些动手实践任务，具体如下：

2.  首先，包含以下必要的头文件以完成此动手实践活动：

    ```c
    #define _GNU_SOURCE
    #include <stdio.h>
    #include <stdlib.h>
    #include <unistd.h>
    #include <sys/wait.h>
    #include <sys/ipc.h>
    #include <sys/shm.h>
    #include <sys/un.h>
    #include <sched.h>
    #define KEY 7860
    ```

3.  在主进程中使用`KEY`设置一个共享内存：

    ```c
    int main()
    {
        int shmid;
        int *shrdres;
        int size = sizeof(int);
        pid_t pid;
        shmid = shmget(KEY,size, 0666 | IPC_CREAT);
        if (shmid == -1)
        {
            perror("shmget failed");
            return 1;
        }
    ```

4.  将主进程附加到共享内存并设置示例内容：

    ```c
        shrdres = (int *)shmat(shmid, NULL, 0);
        if (shrdres == (int *)-1)
        {
            perror("shmat failed");
            return 1;
        }
        *shrdres=100;
        printf("Main Process ID:%d\n",getpid());
        printf("Main Process Successfully written sample contents into shared memory: %d \n",*shrdres);
    ```

5.  然后，在创建子进程之前，使用`unshare`系统调用设置一个隔离的 IPC 命名空间。
    1.  这将导致`fork`创建的子进程和父进程在主进程的隔离 IPC 命名空间中执行：

        ```c
            if (unshare(CLONE_NEWIPC) == -1)
            {
                perror("unshare");
                exit(EXIT_FAILURE);
            }
        ```

6.  使用`fork`创建两个进程，如下所示：

    ```c
        pid = fork();
        if (pid == -1)
        {
            perror("fork failed");
            exit(EXIT_FAILURE);
        }
    ```

7.  在子进程中，设置一个用于与其他进程进行进程间通信的共享内存：

    ```c
        else if (pid == 0)
        {
            shmid = shmget(KEY,size, 0666 | IPC_CREAT);
            if (shmid == -1)
            {
                perror("shmget failed");
                return 1;
            }
            shrdres = (int *)shmat(shmid, NULL, 0);
            if (shrdres == (int *)-1)
            {
                perror("shmat failed");
                return 1;
            }
            printf("%d Shared memory %d\n",getpid(),*shrdres);
    ```

8.  在子进程中，附加到共享内存，并且不设置任何值，直接更新其中的内容：

    ```c
            *shrdres = *shrdres+300;
            printf("%d Shared memory %d\n",getpid(),*shrdres);
            if (shmdt(shrdres) == -1)
            {
                perror("shmdt");
                exit(EXIT_FAILURE);
            }
            exit(EXIT_SUCCESS);
        }
    ```

9.  在父进程中，附加到共享内存并访问其内容，如下所示：

    ```c
        else if (pid>0)
        {
            wait(NULL);
            shmid = shmget(KEY,size, 0666 | IPC_CREAT);
            if (shmid == -1)
            {
                perror("shmget failed");
                return 1;
            }
            shrdres = (int *)shmat(shmid, NULL, 0);
            if (shrdres == (int *)-1)
            {
                perror("shmat failed");
                return 1;
            }
            printf("%d Shared memory %d\n",getpid(),*shrdres);
            *shrdres = *shrdres+100;
            printf("%d Shared memory %d\n",getpid(),*shrdres);
            if (shmdt(shrdres) == -1)
            {
                perror("shmdt");
                exit(EXIT_FAILURE);
            }
            shmctl(shmid, IPC_RMID, NULL);
            exit(EXIT_SUCCESS);
        }
        return 0;
    }
    ```

10. 将代码保存到`isolateshm.c`中，并使用以下命令执行：

    ```bash
    #gcc isolateshm.c
    #sudo ./a.out
    ```
    输出示例：
    ```
    Main Process ID:23781
    Main Process Successfully written sample contents into shared memory: 100
    23782 Shared memory 0
    23782 Shared memory 300
    23781 Shared memory 300
    23781 Shared memory 400
    ```

    从结果中，观察以下细节：
    1.  主进程将共享内存的值设置为 100。

    2.  由于子进程在其自己的隔离共享内存中运行，共享内存内容被初始化为 0，然后更新为 300。

    3.  然后，当父进程访问共享内存时，它得到 300。这意味着父进程正在访问由子进程设置的共享内存。因此，更新后，共享内存值变为 400。

11. 将代码保存到`isolateshm.c`中，注释掉`unshare(CLONE_NEWIPC)`代码，并使用以下命令执行：

    ```bash
    #gcc isolateshm.c
    #sudo ./a.out
    ```
    输出示例：
    ```
    Main Process ID:23926
    Main Process Successfully written sample contents into shared memory: 100
    23927 Shared memory 100
    23927 Shared memory 400
    23926 Shared memory 400
    23926 Shared memory 500
    ```

    从结果中，观察以下细节：
    1.  主进程将共享内存的值设置为 100。

    2.  由于子进程共享主内存的共享内存，共享内存内容被更新为 400。

    3.  类似地，当父进程或主进程访问共享内存时，它得到 400。因此，更新后，共享内存值变为 500。

通过这些实验，我们可以理解，为了隔离主进程的 IPC 结构使其不被子进程访问，有必要在新的 IPC 命名空间中运行子进程。否则，子进程可以访问主进程的 IPC 结构，导致敏感数据和资源的共享。

接下来，我们将学习如何设置一个隔离的用户命名空间，并测试访问父进程受保护的文件。

## 动手实践活动-3

在本实践活动中，我们将学习如何将主进程的用户组权限与通过 `fork` 创建的子进程隔离开来。默认情况下，子进程会继承父进程的用户权限，导致敏感文件被不必要地共享；这种行为可能导致主进程及其子进程之间出现安全漏洞。在本实践活动中，我们将学习如何为主进程及其子进程设置独立的用户命名空间。我们将进行以下活动：

*   使用 `fork` 创建两个进程，并按顺序执行它们（`p1->p2`）
*   在主机系统上创建一个权限为 600 的敏感文件（`test.txt`）。这意味着只有文件所有者可以读写 `test.txt`；其他用户无权访问 `test.txt`。注意：在 `test.txt` 中保存一条问候消息。
*   在主机系统上创建一个权限为 666 的非敏感文件（`test2.txt`）。这意味着所有用户都可以访问 `test2.txt`。注意：在 `test2.txt` 中保存一条问候消息。
*   首先，通过隔离用户命名空间来测试这两个进程，并观察到一个进程无法访问 `test.txt`。但是，该进程可以访问 `test2.txt`。
*   接下来，在不隔离用户命名空间的情况下测试这两个进程，并观察到两个进程都能访问 `test.txt` 和 `test2.txt`。

设置隔离的用户命名空间

1.  按如下方式在 `isolateuser.c` 中实现这些动手实践任务：

2.  首先包含执行此动手活动所需的以下头文件：

    ```c
    #define _GNU_SOURCE
    #include <stdio.h>
    #include <stdlib.h>
    #include <unistd.h>
    #include <sys/types.h>
    #include <sys/wait.h>
    #include <sys/stat.h>
    #include <fcntl.h>
    ```

3.  为程序中将要创建的进程设置一个隔离的用户命名空间：

    ```c
    int main()
    {
    if (unshare(CLONE_NEWUSER) == -1)
    {
    perror("unshare");
    exit(EXIT_FAILURE);
    }
    ```

4.  使用 `fork` 创建两个进程：

    ```c
    pid_t ret=fork();
    if (ret==-1)
    {
    perror("fork");
    return 1;
    }
    ```

5.  在以下进程中，尝试访问 `test.txt`（敏感文件），并观察到由于用户命名空间的隔离，执行期间它没有权限访问该文件：

    ```c
    if (ret==0)
    {
    printf("进程 1 尝试读取权限为 600 的测试文件（其他用户不允许访问）\n");
    const char *filename = "test.txt";
    int fd;
    ssize_t bytes_read;
    char buffer[1024];
    fd = open(filename, O_RDONLY);
    if (fd == -1)
    {
    perror("打开文件时出错");
    return 1;
    }
    bytes_read = read(fd, buffer, 4);
    if (bytes_read == -1)
    {
    perror("读取文件时出错");
    close(fd);
    return 1;
    }
    write(1, buffer, bytes_read);
    close(fd);
    exit(0);
    }
    ```

6.  在以下进程中，尝试访问 `test2.txt`（非敏感文件），并观察到执行期间它可以访问该文件：

    ```c
    if (ret>0)
    {
    waitpid(ret,NULL,0);
    printf("进程 2 尝试读取权限为 666 的测试文件（其他用户允许访问）\n");
    const char *filename = "test2.txt";
    int fd;
    ssize_t bytes_read;
    char buffer[1024];
    fd = open(filename, O_RDONLY);
    if (fd == -1)
    {
    perror("打开文件时出错");
    return 1;
    }
    bytes_read = read(fd, buffer, 4);
    if (bytes_read == -1)
    {
    perror("读取文件时出错");
    close(fd);
    return 1;
    }
    write(1, buffer, bytes_read);
    if (close(fd) == -1)
    {
    perror("关闭文件时出错");
    return 1;
    }
    }
    return 0;
    }
    ```

7.  将代码保存到 `isolateuser.c` 中，并使用以下命令执行它：

    ```
    gcc isolateuser.c
    ./a.out
    进程 1 尝试读取权限为 600 的测试文件（其他用户不允许访问）
    hell 进程 2 尝试读取权限为 666 的测试文件（其他用户允许访问）
    hell
    ```

从结果中可以观察到，通过在进程之间隔离用户命名空间，可以限制对敏感文件或资源的访问权限。否则，用户权限可能会被子进程继承，子进程就可以访问主进程的敏感文件或资源。

到目前为止，我们已经练习了如何使用与进程和内存相关的 Linux 命名空间来共享虚拟内存、保护 IPC 结构以及设置用户权限，从而为进程建立虚拟化执行环境。接下来，我们将学习如何设置 Linux 控制组，以控制和监控进程的 CPU 和内存资源。

## 动手实践-4

在本动手实践中，我们将学习如何设置一个内存控制组，并通过配置限制来约束进程的内存使用。我们将执行以下操作：

*   使用 `fork` 创建两个进程
*   设置一个内存控制组
*   使用以下参数配置内存控制组的限制：`/sys/fs/cgroup/memory/mymgrp/memory.limit_in_bytes`
*   将两个进程添加到内存控制组的进程列表中
*   在进程执行期间，使用以下内存 cgroup 参数监控内存使用情况：`sys/fs/cgroup/memory/mymgrp/memory.max_usage_in_bytes`

设置内存控制组

1.  在 `memcgroup.c` 中实现这些动手实践任务，具体如下：

2.  首先，包含执行此动手实践所需的以下头文件：

    ```c
    #include <stdio.h>
    #include <stdlib.h>
    #include <unistd.h>
    #include <sys/types.h>
    #include <sys/stat.h>
    #include <sys/wait.h>
    #include <fcntl.h>
    ```

3.  定义以下示例内存控制组名称，用于设置内存 cgroup：

    ```c
    #define MEM_CGROUP_DIR "/sys/fs/cgroup/memory/mymgrp"
    ```

4.  定义以下进程组列表文件，用于分配到内存 cgroup 下：

    ```c
    #define MEM_CGROUP_PS "/sys/fs/cgroup/memory/mymgrp/cgroup.procs"
    ```

5.  定义以下内存配置文件，用于限制内存 cgroup 下进程的内存：

    ```c
    #define MEM_LIMIT "/sys/fs/cgroup/memory/mymgrp/memory.limit_in_bytes"
    ```

6.  定义以下内存使用监控文件，用于观察内存 cgroup 下进程的内存使用情况：

    ```c
    #define MEM_USAGE "/sys/fs/cgroup/memory/mymgrp/memory.max_usage_in_bytes"
    ```

7.  通过移除可能已存在的内存控制组目录来启动主程序：

    ```c
    int main()
    {
    rmdir(MEM_CGROUP_DIR);
    ```

8.  使用 `fork` 创建两个进程：

    ```c
    for (int i=0;i<2;i++)
    {
    pid_t pid1 = fork();
    ```

9.  在每个进程中，首先设置内存控制组目录：

    ```c
    if (pid1==0)
    {
    pid_t pid = getpid();
    int fd;
    if (mkdir(MEM_CGROUP_DIR, 0755) == -1)
    {
    perror("创建 cgroup 目录时出错（可能已存在）");
    }
    ```

10. 在内存控制组目录下，设置一个用于保存进程列表的文件：

    ```c
    fd = open(MEM_CGROUP_PS, O_WRONLY | O_APPEND);
    if (fd == -1)
    {
    perror("打开 cgroup.procs 时出错");
    return EXIT_FAILURE;
    }
    dprintf(fd, "%d\n", pid);
    close(fd);
    ```

11. 在内存控制组目录下，配置内存限制文件并设置合适的内存限制：
    1.  在此示例中，我们为每个进程设置 1 Mb 的限制

    ```c
    fd = open(MEM_LIMIT, O_WRONLY);
    if (fd == -1)
    {
    perror("打开内存限制文件时出错");
    return EXIT_FAILURE;
    }
    unsigned int cl = 1;
    dprintf(fd, "%dM\n", cl); //
    close(fd);
    ```

12. 为了测试内存控制组的工作情况，持续分配内存，并在执行期间观察最大内存分配是否在配置的内存控制限制之下：

    ```c
    printf("运行无限循环以消耗 CPU...\n");
    while (1)
    {
    int *p=malloc(sizeof(int)*250);
    system("cat /sys/fs/cgroup/memory/mymgrp/memory.max_usage_in_bytes");
    }
    }
    }
    return EXIT_SUCCESS;
    }
    ```

13. 将代码保存到 `memcgroup.c` 中，并使用以下命令进行测试：

    ```
    gcc memcgroup.c
    ./a.out
    ..
    ```

从结果中观察，对于两个进程，一旦它们达到最大 1 Mb 的内存分配，就不会再分配更多内存。因此，使用 Linux cgroups 可以灵活地限制进程级别的内存使用。这有助于开发人员在进程级别实现有趣的虚拟化概念来限制内存资源。

接下来，我们将学习如何设置内存控制组并使用它。

## 动手实践-5

在本动手实践中，我们将学习如何设置一个内存控制组，并通过配置限制来约束属于该内存控制组的进程的内存使用。我们将执行以下操作：
*   使用 `fork` 创建两个进程
*   设置一个内存控制组
*   使用以下参数配置内存控制组的限制：`/sys/fs/cgroup/memory/mymgrp/memory.limit_in_bytes`
*   将两个进程添加到内存控制组的进程列表中
*   在进程执行期间，使用以下内存 cgroup 参数监控内存使用情况：`sys/fs/cgroup/memory/mymgrp/memory.max_usage_in_bytes`

使用 FIFO 进行服务链式调用

1.  在 `cpucgroup.c` 中实现这些动手实践任务，具体如下：

2.  首先，包含执行此动手实践所需的以下头文件：

```
#include 
#include 
#include 
#include 
#include 
#include 
#include 
```

3.  定义以下示例 CPU 控制组名称，用于设置 CPU cgroup：

```
#define CPU_CGROUP_DIR "/sys/fs/cgroup/cpu/mycgrp"
```

4.  定义以下进程组列表文件，用于分配到 CPU cgroup 下：

```
#define CPU_CGROUP_PS "/sys/fs/cgroup/cpu/mycgrp/cgroup.procs"
```

5.  定义以下 CPU 调度周期配置文件，用于限制 CPU cgroup 下进程的 CPU 使用率：

```
#define CPU_PERIOD "/sys/fs/cgroup/cpu/mycgrp/cpu.cfs_period_us"
```

6.  定义以下 CPU 调度配额限制（在 CPU 周期内），用于限制 CPU cgroup 下进程的 CPU 使用率：

```
#define CPU_QUOTA "/sys/fs/cgroup/cpu/mycgrp/cpu.cfs_quota_us"
```

7.  通过移除可能已存在的 CPU 控制组目录来启动主程序：

```
int main()
{
rmdir(CPU_CGROUP_DIR);
```

8.  使用 `fork` 创建两个进程：

```
for (int i=0;i<5;i++)
{
pid_t pid1 = fork();
```

9.  在每个进程中，首先设置 CPU 控制组目录：

```
if (pid1==0)
{
pid_t pid = getpid();
int fd;
if (mkdir(CPU_CGROUP_DIR, 0755) == -1)
perror("创建 cgroup 目录时出错（可能已存在）");
}
```

10. 在 CPU 控制组目录下，设置一个用于保存进程列表的文件：

```
fd = open(CPU_CGROUP_PS, O_WRONLY | O_APPEND);
if (fd == -1)
{
perror("打开 cgroup.procs 时出错");
return EXIT_FAILURE;
}
dprintf(fd, "%d\n", pid);
close(fd);
```

11. 在 CPU 控制组目录下，为了配置 CPU 调度周期，设置 CPU 调度周期文件并将最大周期配置为 10 毫秒：

```
fd = open(CPU_PERIOD, O_WRONLY);
if (fd == -1)
{
perror("打开 cpu.cfs_period_us 时出错");
return EXIT_FAILURE;
}
dprintf(fd, "%d\n", 10000); // 10ms 周期
close(fd);
```

12. 在 CPU 控制组目录下，为了配置 CPU 配额，设置 CPU 配额文件并将 10 毫秒内的最大 CPU 配额配置为 1 毫秒：

```
fd = open(CPU_QUOTA, O_WRONLY);
if (fd == -1)
{
perror("打开 cpu.cfs_quota_us 时出错");
return EXIT_FAILURE;
}
unsigned int cl = 1000;
dprintf(fd, "%d\n", cl); // 1ms 配额
close(fd);
```

13. 为了测试 CPU 控制组的工作情况，运行一个无限循环，并在执行期间观察 CPU 使用率是否按照 CPU 配额受到限制：

```
printf("运行无限循环以消耗 CPU...\n");
while (1)
{
}
}
}
return EXIT_SUCCESS;
}
```

14. 将上述代码保存到 `cpucgoup.c` 中，并使用以下命令进行测试：

```
#gcc cpucgroup.c
#./a.out
```

15. 打开另一个终端，使用 `top` 命令观察两个进程的 CPU 使用率：

```
32511 root   20   0   2496   72   0 R   5.3   0.0   0:01.68 a.out
32510 root   20   0   2496   72   0 R   5.0   0.0   0:01.69 a.out
```

16. 更新上述代码，在 `cpucgoup.c` 中创建五个进程，并使用以下命令进行测试：

```
#gcc cpucgroup.c
#./a.out
```

17. 打开另一个终端，使用 `top` 命令观察五个进程的 CPU 利用率：

```
32641 root   20   0   2496   72   0 R   2.3   0.0   0:00.21 a.out
32642 root   20   0   2496   72   0 R   2.3   0.0   0:00.20 a.out
32639 root   20   0   2496   72   0 R   2.0   0.0   0:00.18 a.out
32640 root   20   0   2496   72   0 R   2.0   0.0   0:00.18 a.out
32643 root   20   0   2496   72   0 R   2.0   0.0   0:00.19 a.out
```

从上述结果可以观察到，CPU 组下的所有进程正在平均共享 10 毫秒的 CPU 时间。此外，每个进程组的最大 CPU 利用率被限制在 10 毫秒。

从结果中可以看出，对于所有进程而言，一旦它们总共消耗了最多 10 毫秒，就不会再分配任何 CPU 调度周期。因此，使用 Linux cgroups 可以灵活地限制进程级别的 CPU 利用率。这有助于开发人员在进程级别实现有趣的虚拟化概念，以限制 CPU 资源。

接下来，我们将学习如何试验网络命名空间。

## 试验网络命名空间

在本节中，我们将讨论如何使用 Linux 网络命名空间和工具（`iproute2`）来设置虚拟网络。具体来说，我们将详细讨论以下概念：
*   如何设置网络命名空间
*   如何使用 `iproute` 命令来设置网络命名空间、虚拟网络以及配置虚拟网络
*   设置各种虚拟网络
*   与使用虚拟网络运行网络应用相关的动手实践活动

### 学习设置网络命名空间

Linux 操作系统提供了以灵活方式设置虚拟网络的重要特性。Linux 网络命名空间是一个基本特性，有助于设置专用的网络接口和网络协议栈，而不会与底层物理服务器的网络接口和网络协议栈发生冲突。除了 Linux 网络命名空间特性外，以下工具对于在物理服务器上设置虚拟网络也很重要。

*   `iproute2`：它提供了一系列命令，用于设置网络接口、配置网络接口以及分配地址、路由和流量控制。在本书中，我们使用此工具来设置和管理网络命名空间。
*   如果您的系统上未安装此工具，可以使用以下命令进行安装：
    *   `sudo apt install iproute2`
*   `iproute2` 是一个用于所有虚拟网络设置命令的工具。使用 `iproute2`，可以完成以下重要的虚拟网络设置任务：
    *   设置网络命名空间
    *   使用网络命名空间设置网络接口（虚拟以太网 (veth) 设备），连接网络命名空间的 veth 设备
    *   设置虚拟隧道、网桥和路由器
    *   分配 IP 地址、配置路由以及设置流量控制规则

让我们快速练习如何使用 `iproute2` 工具进行虚拟网络的设置和测试。

#### 练习使用 `iproute2`

例如，要使用网络命名空间设置一个虚拟网络，将涉及以下任务：
*   设置网络命名空间
*   使用虚拟以太网设备配置网络命名空间
*   为网络命名空间的虚拟以太网设备配置 IP 地址
*   配置网络命名空间的路由表
*   设置用于连接网络命名空间的虚拟 eth 对
*   设置用于互连网络命名空间的虚拟网桥

例如，要创建一个新的网络命名空间（`c1ns`），使用以下命令：

```
sudo ip netns add c1ns
```

要删除一个新的网络命名空间（`c1ns`），使用以下命令：

```
sudo ip netns del c1ns
```

要设置一对虚拟以太网设备（`c1eth0` 和 `c2eth0`），使用以下命令：

```
sudo ip link add c1eth0 type veth peer name c2eth0
```

要使用网络命名空间（`c1ns`）配置一个虚拟以太网设备（`c1eth0`）并将其启用，使用以下命令：

```
sudo ip link set c1eth0 netns c1ns
sudo ip netns exec c1ns ip link set c1eth0 up
```

要配置一个环回设备（`lo`）并使用网络命名空间（`c1ns`）将其启用，使用以下命令：

```
sudo ip netns exec c1ns ip link set lo up
```

要为网络命名空间（`c1ns`）的虚拟以太网设备（`c1eth0`）配置 IP 地址，使用以下命令：

```
sudo ip netns exec c1ns ip addr add 192.168.26.10/24 dev c1eth0
```

要设置一个虚拟网桥设备（`cnbr0`），它可以帮助您互连多个网络，使用以下命令：

```
sudo ip link add cnbr0 type bridge
sudo ip link set cnbr0 up
```

要使用 `cnbr0` 互连两个虚拟以太网设备（`c1eth0`, `c2eth0`），使用以下命令：

```
sudo ip link set c1eth0 master cnbr0
sudo ip link set c2eth0 master cnbr0
```

要为 `cnbr0` 配置 IP 地址，使用以下命令：

```
sudo ip addr add 192.168.26.254/24 dev cnbr0
```

要为网络命名空间（`c1ns`）配置到某个网络（`192.168.27.0/24`）的路由，使用以下命令：

```
sudo ip netns exec c1ns ip route add 192.168.27.0/24 dev c4eth0
```

要检查网络命名空间（`c1ns`）的虚拟以太网设备（`c1eth0`）的配置，使用以下命令：

```
sudo ip netns exec c1ns ip address show
```

要使用网络命名空间（`c1ns`）执行 `ping` 命令，使用以下命令：

```
sudo ip netns exec c1ns ping -c3 192.168.27.10
```

接下来，我们将练习使用网络命名空间设置各种虚拟网络。

### 各种虚拟网络设置

在本节中，我们将学习使用网络命名空间进行以下重要的虚拟网络设置：
*   基本虚拟网络设置：它连接属于同一子网 ID 的两个网络命名空间。
    *   如果 `c1ns` IP 属于 (`192.168.24.0/24`)，那么 `c2ns` IP 也应来自该子网：(`192.168.24.0/24`)。
*   将网络命名空间与底层主机连接
*   互连两个网络命名空间：它连接属于不同子网 ID 的任意两个网络命名空间。
    *   如果 `c1ns` IP 属于 (`192.168.24.0/24`)，那么 `c2ns` IP 可以来自另一个子网：(`192.168.25.0/24`)。

#### 基本虚拟网络设置

在此基本虚拟网络设置任务中，我们将创建一个示例虚拟网络，其中包含两个网络命名空间，如图 10-3 所示，并使用 `iproute` 命令进行配置：

![图示展示了两个网络命名空间，分别标记为“NEWNET 命名空间 c1ns”和“NEWNET 命名空间 c2ns”。每个命名空间都有一个关联的 IP 地址：c1ns 为“192.168.24.10/24”，c2ns 为“192.168.24.20/24”。两个命名空间分别包含一个网络接口“c1eth0”和“c2eth0”，它们通过一对虚拟以太网 (VETH) 连接。](img/652338_1_En_10_Fig3_HTML.jpg)

图 10-3 在两个命名空间之间设置虚拟网络

首先，使用以下命令设置两个网络命名空间（`c1ns` 和 `c2ns`）：

```
ip netns del c1ns
ip netns del c2ns
ip netns add c1ns
ip netns add c2ns
```

然后，通过设置一对虚拟以太网（`c1eth0` 和 `c2eth0`）来连接两个网络命名空间（`c1ns` 和 `c2ns`），使用以下命令：

```
ip link add c1eth0 type veth peer name c2eth0
ip link set c1eth0 netns c1ns
ip link set c2eth0 netns c2ns
ip netns exec c1ns ip link set lo up
ip netns exec c2ns ip link set lo up
```

然后，使用以下命令配置两个网络命名空间（`c1ns` 和 `c2ns`）的虚拟以太网（`c1eth0` 和 `c2eth0`）IP 地址：

```
ip netns exec c1ns ip addr add 192.168.24.10/24 dev c1eth0
ip netns exec c2ns ip addr add 192.168.24.20/24 dev c2eth0
ip netns exec c1ns ip link set c1eth0 up
ip netns exec c2ns ip link set c2eth0 up
```

然后，使用以下命令检查虚拟网络设置的正确性：

```
ip netns exec c1ns ping -c3 192.168.24.20
ip netns exec c2ns ping -c3 192.168.24.10
```

从结果观察，ping 成功。这意味着我们成功设置了一个基本的虚拟网络。接下来，我们将学习如何将网络命名空间与主机连接。

### 互联网络命名空间与主机

在此虚拟网络设置任务中，我们将创建一个示例虚拟网络，其中包含一个自定义网络命名空间和主机网络命名空间，如图 10-4 所示，并使用 `iproute` 命令进行配置：

![图示展示了一个网络命名空间，标记为“NEWNET 命名空间”，标识符为“c3ns”，IP 地址为“192.168.25.20/24”。内部有一个蓝色方块，标记为“c3eth0”，IP 为“192.168.25.10/24”。一条线将其连接到一个较小的蓝色矩形“heth0”，表示 VETH 对连接。](img/652338_1_En_10_Fig4_HTML.jpg)

图 10-4：在自定义网络命名空间和主机网络命名空间之间设置虚拟网络

首先，使用以下命令设置一个网络命名空间（`c3ns`）：

```
ip netns add c3ns
```

然后，通过设置一对虚拟以太网（`c3eth0` 和 `heth0`）来连接网络命名空间（`c3ns`）和主机，使用以下命令：

```
ip link add heth0 type veth peer name c3eth0
ip link set c3eth0 netns c3ns
ip link set heth0 up
```

然后，使用以下命令配置两个网络命名空间（`c3ns` 和主机）的虚拟以太网（`c3eth0` 和 `heth0`）IP 地址：

```
ip addr add 192.168.25.10/24 dev heth0
ip netns exec c3ns ip link set lo up
ip netns exec c3ns ip link set c3eth0 up
ip netns exec c3ns ip addr add 192.168.25.20/24 dev c3eth0
```

然后，为了将 IP 数据包从 `c3ns` 路由到主机，使用以下命令配置路由：

```
ip netns exec c3ns ip route add 192.168.25.0/24 dev c3eth0
```

然后，使用以下命令检查虚拟网络设置的正确性：

```
ping -c3 192.168.25.20
ip netns exec c3ns ping -c3 192.168.25.10
```

从结果观察，ping 成功。这意味着我们成功地将一个网络命名空间与主机连接起来。接下来，我们将学习如何互联两个网络命名空间。

### 互联两个不同子网的网络命名空间

在此虚拟网络设置任务中，我们将创建一个示例虚拟网络，其中包含两个配置了网络命名空间的不同子网，如图 10-5 所示，并使用 `iproute` 命令进行配置：

![图示展示了一个网络设置，包含两个命名空间，分别标记为“NEWNET 命名空间 c4ns”和“NEWNET 命名空间 c5ns”。每个命名空间都有一个 IP 地址：c4ns 为 192.168.26.10/24，c5ns 为 192.168.27.10/24。两个命名空间都连接到一个标记为“cnbr0”的 Linux 网桥，其 IP 地址为 192.168.26.254/24。连接通过线条显示，将“c4eth0”和“c5eth0”连接到网桥。](img/652338_1_En_10_Fig5_HTML.jpg)

图 10-5：在两个配置了不同子网的命名空间之间设置虚拟网络

首先，使用以下命令设置两个不同子网的网络命名空间（`c4ns` 和 `c5ns`）：

```
sudo ip netns del c4ns
sudo ip netns del c5ns
sudo ip netns add c4ns
sudo ip netns add c5ns
```

然后，通过设置一对虚拟以太网（`c4eth0` 和 `c5eth0`）来连接两个网络命名空间（`c4ns` 和 `c5ns`），使用以下命令：

```
sudo ip link add c4eth0 type veth peer name c5eth0
sudo ip link set c4eth0 netns c4ns
sudo ip link set c5eth0 netns c5ns
sudo ip netns exec c4ns ip link set lo up
sudo ip netns exec c5ns ip link set lo up
```

然后，使用以下命令配置两个子网网络命名空间（`c4ns` 和 `c5ns`）的虚拟以太网（`c4eth0` 和 `c5eth0`）IP 地址：

```
sudo ip netns exec c4ns ip link set c4eth0 up
sudo ip netns exec c5ns ip link set c5eth0 up
sudo ip netns exec c4ns ip addr add 192.168.26.10/24 dev c4eth0
sudo ip netns exec c5ns ip addr add 192.168.27.10/24 dev c5eth0
```

然后，使用以下命令设置一个虚拟网桥来连接（`c4ns` 和 `c5ns`）：

```
sudo ip link add cnbr0 type bridge
sudo ip link set cnbr0 up
```

然后，使用以下命令将（`c4ns` 和 `c5ns`）的接口连接到网桥（`cnbr0`）：

```
sudo ip link set c4eth0 master cnbr0
sudo ip link set c5eth0 master cnbr0
```

然后，使用以下命令从其中一个网络命名空间子网（`192.168.26.0/24`）为网桥（`cnbr0`）分配一个唯一的 IP 地址：

```
sudo ip addr add 192.168.26.254/24 dev cnbr0
```

然后，使用以下命令在主机上配置路由以到达另一个网络命名空间子网（`192.168.27.0/24`）：

```
sudo ip route add 192.168.27.0/24 via 192.168.26.10 dev c4eth0
```

然后，使用以下命令在 `c4ns` 上配置路由以到达另一个网络命名空间（`c5ns`）的子网：

```
sudo ip netns exec c4ns ip route add 192.168.27.0/24 dev c4eth0
```

然后，使用以下命令在 `c5ns` 上配置路由以到达另一个网络命名空间（`c4ns`）的子网：

```
sudo ip netns exec c5ns ip route add 192.168.26.0/24 dev c5eth0
```

然后，使用以下命令检查虚拟网络设置的正确性：

```
sudo ip netns exec c4ns ping -c3 192.168.27.10
sudo ip netns exec c5ns ping -c3 192.168.26.10
```

从结果观察，ping 成功。这意味着我们成功设置了一个基本的虚拟网络。接下来，我们将学习如何将网络命名空间与主机连接。

#### 动手实践-1

在本动手实践中，我们将使用网络命名空间将进程与现有虚拟网络连接起来。具体来说，我们将完成以下任务：

*   使用 `fork` 创建两个进程，并使用 `setns` 将进程配置到现有的网络命名空间中。
*   将两个进程与图中给出的虚拟网络设置连接起来。
    *   将子进程连接到现有的网络命名空间 `cn4ns`。
    *   将父进程连接到现有的网络命名空间 `cn5ns`。
*   子进程 ping 父进程所连接网络的 IP 地址。
*   父进程 ping 子进程所连接网络的 IP 地址。
*   检查结果。

将进程与现有虚拟网络连接

1.  在 `nettest1.c` 中实现这些动手实践任务，具体如下。
2.  首先，包含执行此动手实践所需的以下头文件：

    ```c
    #define _GNU_SOURCE
    #include <sched.h>
    #include <stdio.h>
    #include <stdlib.h>
    <stdio.h>
    #include <fcntl.h>
    #include <sys/wait.h>
    #include <unistd.h>
    ```
3.  在 `main` 函数中，使用 `fork` 创建两个进程：

    ```c
    int main()
    {
    pid_t pid;
    pid = fork();
    if (pid == -1)
    {
    perror("fork failed");
    exit(EXIT_FAILURE);
    }
    ```
4.  将子进程连接到网络命名空间 `c4ns`，并 ping 网络命名空间 `c5ns` 的 IP 地址：

    ```c
    else if (pid == 0)
    {
    int fd;
    fd = open("/var/run/netns/c4ns", O_RDONLY | O_CLOEXEC);
    if (fd == -1)
    {
    perror("open");
    exit(EXIT_FAILURE);
    }
    if (setns(fd, CLONE_NEWNET) == -1)
    {
    perror("setns");
    close(fd);
    exit(EXIT_FAILURE);
    }
    system("ip a");
    system("ping -c3 192.168.27.10");
    exit(EXIT_SUCCESS);
    }
    ```
5.  等待子进程执行完毕，然后将父进程连接到网络命名空间 `c5ns`，并 ping 网络命名空间 `c4ns` 的 IP 地址：

    ```c
    else if (pid>0)
    {
    wait(NULL);
    int fd;
    fd = open("/var/run/netns/c5ns", O_RDONLY | O_CLOEXEC);
    if (fd == -1)
    {
    perror("open");
    exit(EXIT_FAILURE);
    }
    if (setns(fd, CLONE_NEWNET) == -1)
    {
    perror("setns");
    close(fd);
    exit(EXIT_FAILURE);
    }
    system("ip a");
    system("ping -c3 192.168.26.10");
    exit(EXIT_SUCCESS);
    }
    return 0;
    }
    ```
6.  使用以下命令将上述代码保存到 `nettest1.c` 中：

    ```
    #gcc nettest1.c
    #sudo ./a.out
    ..
    c5ns
    inet 192.168.26.10/24 scope global c4eth0
    ..
    PING 192.168.27.10 (192.168.27.10) 56(84) bytes of data.
    64 bytes from 192.168.27.10: icmp_seq=1 ttl=64 time=0.025 ms
    64 bytes from 192.168.27.10: icmp_seq=2 ttl=64 time=0.067 ms
    64 bytes from 192.168.27.10: icmp_seq=3 ttl=64 time=0.087 ms
    --- 192.168.27.10 ping statistics ---
    ..
    link/ether 86:4a:16:ca:de:50 brd ff:ff:ff:ff:ff:ff link-netns c4ns
    ..
    PING 192.168.26.10 (192.168.26.10) 56(84) bytes of data.
    64 bytes from 192.168.26.10: icmp_seq=1 ttl=64 time=0.053 ms
    64 bytes from 192.168.26.10: icmp_seq=2 ttl=64 time=0.066 ms
    64 bytes from 192.168.26.10: icmp_seq=3 ttl=64 time=0.073 ms
    --- 192.168.26.10 ping statistics ---
    3 packets transmitted, 3 received, 0% packet loss, time 2036ms
    rtt min/avg/max/mdev = 0.053/0.064/0.073/0.008 ms
    ```
从结果中，我们可以观察到两个进程都已成功连接到现有的命名空间，并且我们可以验证它们的 IP 地址。此外，两个进程的 ping 结果都是成功的。
接下来，让我们学习如何使用网络命名空间运行标准网络应用程序。

#### 动手实践-2

在本动手实践中，我们将把一个进程连接到现有的虚拟网络命名空间，以运行一个 `netcat` TCP 服务器，并从主机对其进行测试。这类似于将网络应用程序打包到特定的网络命名空间中，并将其部署到物理服务器上。具体来说，我们将完成以下任务：

*   如果未安装 `netcat` 工具，则首先使用 `apt-get install` 命令安装 `netcat` 包。
*   使用 `fork` 创建两个进程。
*   将子进程配置到现有的网络命名空间 `c3ns`。
*   子进程使用 `netcat` 工具在端口号 1234 上运行一个 TCP 服务器。
*   父进程等待子进程退出。
*   然后，从主机启动 `netcat` TCP 客户端，连接到使用 `c3ns` 网络命名空间运行的 TCP 服务器。

使用现有网络命名空间部署网络应用程序

1.  在 `nettest2.c` 中实现这些动手实践任务，具体如下。
2.  首先，包含执行此动手实践所需的以下头文件：

    ```c
    #define _GNU_SOURCE
    #include <sched.h>
    #include <stdio.h>
    #include <stdlib.h>
    #include <fcntl.h>
    #include <sys/wait.h>
    #include <unistd.h>
    ```
3.  在 `main` 函数中，使用 `fork` 创建两个进程：

    ```c
    int main()
    {
    pid_t pid;
    pid = fork();
    if (pid == -1)
    {
    perror("fork failed");
    exit(EXIT_FAILURE);
    }
    ```
4.  将子进程连接到网络命名空间 `c3ns`，并在端口号 1234 上运行 `netcat` TCP 服务器：

    ```c
    else if (pid == 0)
    {
    int fd;
    fd = open("/var/run/netns/c3ns", O_RDONLY | O_CLOEXEC);
    if (fd == -1)
    {
    perror("open");
    exit(EXIT_FAILURE);
    }
    if (setns(fd, CLONE_NEWNET) == -1)
    {
    perror("setns");
    close(fd);
    exit(EXIT_FAILURE);
    }
    system("ip a");
    system("nc -l 1234");
    }
    ```
5.  父进程等待子进程退出：

    ```c
    else if (pid>0)
    {
    wait(NULL);
    }
    return 0;
    }
    ```
6.  将上述代码保存到 `nettest2.c` 中，并使用以下命令进行测试：

    ```
    #gcc nettest2.c
    #sudo ./a.out
    ..
    91: c3eth0@if92:  mtu 1500 qdisc noqueue state UP group default qlen 1000
    ..
    inet 192.168.25.20/24 scope global c3eth0
    hi
    hello
    how
    ```
7.  打开主机的另一个终端，并执行以下命令以启动 `netcat` TCP 客户端：
    1.  运行以下命令，连接到在命名空间 `ns3` 上运行的 TCP 服务器。
    2.  观察连接是否成功。
    3.  交换示例消息。

        ```
        #nc -v 192.168.25.20 1234
        Connection to 192.168.25.20 1234 port [tcp/*] succeeded!
        hi
        hello
        how
        ```
从结果中，我们可以观察到您的主机已成功连接到运行 TCP 服务器的命名空间 `c3ns`，并且我们也可以验证它们的 IP 地址。然后，TCP 客户端和服务器进程成功交换了消息。
接下来，让我们学习如何使用网络命名空间运行和测试 Web 服务器。

### 动手实践活动-3

在本动手实践活动中，我们将把一个进程连接到现有的虚拟网络命名空间，并使用其自身的 UTS 命名空间运行它，以便通过一个唯一的主机名来部署一个 Web 服务器。然后，从宿主机使用该主机名连接该 Web 服务器。这类似于将一个 Web 服务器打包到特定的网络命名空间和 UTS 命名空间中，以便在物理服务器上部署它。具体来说，我们将执行以下任务：

*   如果未安装 `netcat` 工具，则首先使用 `apt-get install` 命令安装 `netcat` 包。
*   使用 `fork` 创建两个进程。
*   将子进程配置到现有的网络命名空间 `c3ns` 中。
*   子进程使用 `netcat` 工具在端口号 9090 上运行一个 Web 服务器。
*   父进程等待子进程退出。
*   然后，从宿主机启动 Web 浏览器，连接到使用 `c3ns` 网络命名空间运行的 Web 服务器。

#### 使用网络命名空间和 UTS 命名空间部署 Web 服务器

1.  在 `nettest3.c` 中实现这些动手实践任务，具体如下：

2.  首先，包含以下必要的头文件以完成此动手实践活动：
    ```c
    #define _GNU_SOURCE
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    ```

3.  在 `main` 函数中，首先取消共享现有的 UTS 命名空间：
    ```c
    int main()
    {
    char hostname[256];
    int result = gethostname(hostname, sizeof(hostname));
    printf("Before Unshare the current process%d hostname %s\n",getpid(), hostname);
    if (unshare(CLONE_NEWUTS) == -1)
    {
    perror("unshare");
    exit(EXIT_FAILURE);
    }
    ```

4.  使用 `fork` 创建两个进程：
    ```c
    pid_t pid;
    pid = fork();
    if (pid == -1)
    {
    perror("fork failed");
    exit(EXIT_FAILURE);
    }
    ```

5.  在子进程中，首先设置一个唯一的主机名：
    ```c
    else if (pid == 0)
    {
    system("hostname newname");
    result = gethostname(hostname, sizeof(hostname));
    printf("After Unshare the current process%d hostname %s\n",getpid(), hostname);
    ```

6.  然后，将进程连接到现有的网络命名空间 `c3ns`：
    ```c
    int fd;
    fd = open("/var/run/netns/c3ns", O_RDONLY | O_CLOEXEC);
    if (fd == -1)
    {
    perror("open");
    exit(EXIT_FAILURE);
    }
    if (setns(fd, CLONE_NEWNET) == -1)
    {
    perror("setns");
    close(fd);
    exit(EXIT_FAILURE);
    }
    ```

7.  然后，使用 `netcat` 工具部署一个简单的 Web 服务器：
    *   它简单地响应连接到它的 Web 客户端，返回 "hello world" 消息。
    ```c
        system("ip a");
        system("echo -e 'HTTP/1.1 200 OK\nContent-Type: text/plain\nContent-Length: 12\n\nHello world!' |nc -lp 9090");
        //    exit(EXIT_SUCCESS);
        }
        ```

8.  父进程等待子进程退出：
    ```c
    else if (pid>0)
    {
    wait(NULL);
    }
    return 0;
    }
    ```

9.  将代码保存到 `nettest3.c` 中，在执行之前，将其主机名和对应的 IP 地址保存到宿主机的 `/etc/hosts` 文件中：
    ```bash
    cat /etc/hosts
    192.168.25.20      newname
    ```

10. 使用以下命令编译并测试 `netest3.c`：
    *   观察 Web 服务器启动并等待 Web 客户端连接。
    *   从宿主机打开一个 Web 浏览器，访问以下 URL：`http://newname:9090`
    *   观察 Web 服务器从浏览器接收到 HTTP 请求消息，并发送 HTTP 响应消息（hello world）。
    ```bash
    #gcc nettest3.c
    #sudo ./a.out
    Before Unshare the current process25862 hostname iiitdmk-HP-ProDesk-600-G5-MT
    After Unshare the current process25863 hostname newname
    ..
    91: c3eth0@if92:  mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether e2:14:27:27:c6:95 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet 192.168.25.20/24 scope global c3eth0
    ..
    GET / HTTP/1.1
    Host: newname:9090
    User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:131.0) Gecko/20100101 Firefox/131.0
    Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/png,image/svg+xml,*/*;q=0.8
    Accept-Language: en-US,en;q=0.5
    Accept-Encoding: gzip, deflate
    Connection: keep-alive
    Upgrade-Insecure-Requests: 1
    Priority: u=0, i
    GET /favicon.ico HTTP/1.1
    Host: newname:9090
    User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:131.0) Gecko/20100101 Firefox/131.0
    Accept: image/avif,image/webp,image/png,image/svg+xml,image/*;q=0.8,*/*;q=0.5
    Accept-Language: en-US,en;q=0.5
    Accept-Encoding: gzip, deflate
    Connection: keep-alive
    Referer: http://newname:9090/
    Priority: u=6
    ```

从结果中，我们可以观察到，使用现有的网络命名空间（`c3ns`）成功部署了一个简单的 Web 服务器，并且可以从宿主机的 Web 浏览器访问它。

### 总结

在本章中，我们学习了使用 Linux 特性（如命名空间和控制组）进行虚拟化的基础知识。作为实验的一部分，我们学习了如何设置完全自定义的命名空间、如何从现有命名空间分离以及如何附加到现有命名空间。我们还学习了如何使用 Linux cgroups 限制虚拟化进程的资源。在动手实践活动中，我们探索了与虚拟化相关的重要系统调用，例如 `setns`、`unshare` 和 `clone`，以通过 C 编程设置虚拟化环境。具体来说，我们通过 C 编程动手实践活动学习了如何设置进程、内存和网络命名空间。总之，这些活动有助于您轻松掌握进程、内存和网络虚拟化的概念，并获得通过 C 编程设置虚拟化环境所需的技能。

感谢各位阅读本书，我相信本书能帮助您通过 C 编程实践，在短时间内掌握系统、网络和云领域的基本技能。