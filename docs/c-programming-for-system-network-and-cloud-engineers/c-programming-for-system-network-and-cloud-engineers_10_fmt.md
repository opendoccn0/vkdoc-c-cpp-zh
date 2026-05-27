# 7. 使用 C 编程处理进程间活动

在第 6 章“C 程序员的进程与线程管理任务”中，我们学习了如何使用 Linux 系统调用（如 `fork`、`wait` 和 `exec`）在 C 语言中实现多进程应用程序。在本章中，我们将学习如何使用 Linux 服务实现进程协调活动。具体来说，我们将学习各种 Linux 进程间通信（IPC）方法和服务，用于实现多进程协调活动。在本章中，首先，你将学习如何使用管道和命名管道（也称为 FIFO）等 IPC 方法实现同步多进程协调活动。接下来，你将学习如何使用消息队列和共享内存等 IPC 方法实现异步多进程协调活动。最后，你将学习如何使用一种称为信号量的 IPC 方法以可靠的方式处理进程间协调活动。

作为实践的一部分，你将用 C 语言进行相关的动手操作。例如，你将学习如何使用 FIFO 实现服务链应用程序，以及如何使用消息队列实现进程间数据交换的异步方式。然后，你将练习如何使用 IPC 信号量处理多个进程之间的可靠数据共享。本章主要涵盖以下主题：

1. 基本的 Linux 进程间通信（IPC）方法
2. 探索用于 IPC 管理的 C 编程和 Linux IPC 工具
3. 探索实现服务链和异步编程的方法
4. 基本的 IPC 同步处理工具

## 基本的 Linux 进程间通信（IPC）方法

我们知道，在计算机系统上，操作系统管理进程的创建、执行、协调、资源管理和访问控制活动。此外，操作系统还允许开发者使用合适的系统调用来处理这些活动。在第 6 章“C 程序员的进程与线程管理任务”中，我们学习了如何在 Linux 操作系统上使用 `fork` 创建合适数量的进程，并使用重要的系统调用（如 `wait`、`exec`、`exit` 和 `signal`）控制其执行。接下来，有必要学习与 Linux 相关的系统调用及其用法，以便充分利用处理进程间活动的能力。主要地，Linux 操作系统通过实现合适的数据结构、提供合适的访问方法、检查进程访问权限以及调度进程来处理同步问题，从而处理 IPC 活动。进程间协调活动很复杂，这些活动通过 Linux 内核来处理；此外，C 应用程序可以使用合适的系统调用来请求 Linux IPC 服务。在本节中，我们将学习以下 Linux IPC 方法：

*   用于文件处理的 Linux 基本服务
*   管道（PIPE）
*   命名管道（FIFO）
*   消息队列（Message Queues）
*   共享内存（Share Memory）
*   信号量（Semaphores）

### 文件处理的基本 Linux 服务

在深入探讨 Linux IPC 方法的细节之前，有必要了解在计算机系统上处理文件的 Linux 基本概念。Linux 的进程、资源和设备都是通过文件的形式实现的，而文件是提供进程间通信的主要手段。在 Linux 操作系统上，每个进程都被分配了一个文件表数据结构。默认情况下，操作系统会在其文件表中为每个进程分配以下三个文件描述符，以提供对标准输入设备、输出设备和错误处理的访问。

*   `STDIN`：在进程执行期间，允许该进程使用 `STDIN` 文件描述符访问键盘以接受输入。它是一个标准输入描述符，在文件表中的索引值为 0。
*   `STDOUT`：在进程执行期间，它允许该进程使用 `STDOUT` 文件描述符访问显示器等显示设备以显示结果。它是一个标准输出描述符，在文件表中的索引值为 1。
*   `STDERR`：在进程执行期间，进程的错误或警告消息会使用 `STDERR` 文件描述符重定向到显示器等显示设备。它是一个标准错误描述符，在文件表中的索引值为 2。

在文件表的索引 0、1 和 2 处填充了基本的三个文件描述符条目后，对于任何新文件，下一个可用的索引是 3。在进程执行期间，如果进程打开了任何新文件，则操作系统会在文件表的下一个空闲索引中填入一个新的文件指向描述符 (3)。然后，进程使用文件描述符 3 访问新文件以执行任何读取或写入操作。下一个可用的文件表索引条目是 4，并且每个文件表允许的最大条目数有限制。因此，开发人员在实现应用程序时应检查每个文件表允许的最大条目数，以避免出现问题。例如，在 Ubuntu Linux 系统上，每个进程的最大文件条目限制是 1024。

在进程执行期间，文件描述符对于跟踪其文件访问位置、权限和允许的操作非常有用。例如，当一个进程使用其描述符访问一个文件时，文件访问位置将在文件描述符指向的文件表条目中更新。此外，如果同一个文件在一个进程中被打开两次，那么该进程的文件表内将被分配两个文件描述符，它们都只指向文件的开头。例如，如果第一个描述符从文件开头写入 4 个字节，那么只有第一个描述符的文件访问位置会被更新。因此，第二个文件描述符仍然只指向文件的开头，如果它向文件写入任何内容，则开头的旧内容将被覆盖。这意味着第一个描述符和第二个描述符可以独立地用于访问该文件。

### `dup` 和 `dup2` 的重要性

在许多情况下，需要共享文件以执行进程间协调活动。例如，两个进程 `p1` 和 `p2` 可以打开一个示例文件；然后，如果 `p1` 向文件中写入了一些内容，那么 `p2` 应该能够从 `p1` 结束的位置开始向文件写入。这意味着两个文件描述符应该指向同一个文件表条目以访问文件指针位置。在 Linux 操作系统上，这些情况通过使用 `dup` 和 `dup2` 系统调用来处理。

*   `dup`：例如，一个文件描述符 `fd1` 指向一个文件（`sample.txt`），那么 `dup(fd1)` 会返回一个新的文件描述符（`fd2`）。这两个文件描述符指向同一个文件（`sample.txt`）。
    *   两个文件描述符共享相同的文件偏移量。
    *   关闭一个文件描述符不会关闭 `sample.txt`；只有当两个文件描述符都关闭时，该文件才会被关闭。
*   `dup2(int fd1, int fd2)`：例如，一个文件描述符 `fd1` 指向一个文件（`sample.txt`），然后 `dup2(0, fd1)` 会导致：
    *   `fd1` 首先被关闭。
    *   然后，标准输入描述符 (0) 被复制并分配给 `fd1`。
    *   现在，`标准输入描述符` 和 `fd1` 都指向 `sample.txt`；因此，如果我们使用 `read(0, buff, 4)`，它将从 `sample.txt` 文件中读取四个字符并将它们复制到 `buff` 中。

### 管道

在 Linux 操作系统上，管道是处理相关进程（父进程和子进程）协调活动的基本 IPC 方法。这意味着不相关的进程不能使用 Linux 管道 IPC 来交换数据。我们可以将管道视为两个相关进程（例如父进程和子进程）之间的一个通信通道（数据共享页面）。一旦创建了管道，它必须关联到父进程和子进程，并且一个进程应在管道上执行写入操作，另一个进程应在管道上执行读取操作。因此，管道通常用于相关进程之间的同步通信。例如，在 Linux 命令中，像 `ls | wc` 这样的管道操作就是通过 IPC 管道完成的。

基本上，在 Linux 操作系统上，管道数据结构是通过两个文件表实现的。一个文件表有一个用于在管道上执行读取操作的文件描述符，另一个文件表有一个用于在管道上执行写入操作的文件描述符。一旦在 Linux 操作系统上使用系统调用 `pipe` 创建了一个管道，它就会向程序返回这两个描述符。管道的第一个描述符 (0) 只允许在管道通信通道上执行读取操作，而第二个描述符 (1) 只允许在通信通道上执行写入操作。例如，父进程应使用第二个描述符 (1) 关联到管道以在通信通道上写入，然后子进程应使用第一个描述符 (0) 关联到管道以在通信通道上读取。

#### 操作系统在管道管理中的角色

当父进程和子进程访问管道以进行数据交换时，操作系统处理以下事项：

*   操作系统在调用 `pipe` 系统调用时设置一个管道通道，并提供 `read` 和 `write` 系统调用来访问它。
*   只允许相关进程使用管道。
*   当向管道写入时，如果没有关联的进程连接来读取它，则写入进程会被阻塞。
    *   当向管道写入时，如果没有可用空间，进程会被阻塞。
*   当从管道读取时，如果没有关联的进程连接来写入它，则读取进程会被阻塞。
    *   当从管道读取时，如果没有可用数据，进程会被阻塞。
*   处理父进程和子进程的通信同步问题。
*   在关闭管道的读取和写入描述符后，管道的数据结构和资源将被自动释放。

#### 管道的使用场景

Linux IPC 管道通常用于以下场景：

*   在父进程和子进程之间建立一个大小为 8K 的小型通信通道以交换数据。
*   实现相关进程链：
    *   **示例**：Unix 或 Linux Shell 使用管道来实现将一个命令的输出重定向到另一个命令（`ls | wc`）。
*   在相关进程（父进程和子进程）之间建立无竞争条件的通信通道，以访问共享数据。开发人员无需处理同步问题。
*   设置一个小型共享内存，用于父进程和子进程之间的同步访问，并由操作系统自动管理其内存分配和释放。

接下来，我们将讨论如何使用 Linux IPC FIFO 为任意两个进程建立用于协调活动的通信通道。

### FIFO

在 Linux 操作系统中，FIFO 本质上就是命名管道。因此，操作系统负责管理 FIFO，其管理方式与管道类似，同样使用文件表和文件描述符等数据结构。此外，管道的大部分访问规则也适用于 FIFO 文件。独特之处在于，FIFO 是处理不相关进程间协调活动的重要 IPC 方式。这意味着任意两个进程都可以连接到一个 FIFO 并访问它来实现协调活动。我们可以将 FIFO 视为一个用于任意两个进程间共享数据的命名文件。与管道类似，一旦一个进程以唯一名称创建了一个用于写操作的 FIFO，另一个进程就必须连接同一个 FIFO 名称来执行读操作。FIFO 在建立任意两个进程间的通信通道方面非常灵活。还可以通过 FIFO 名称和读写等访问权限来控制对 FIFO 文件的访问。

为了在两个进程间访问 FIFO 文件，与管道类似，开发者可以使用 `read` 和 `write` 系统调用。默认情况下，设置好 FIFO 文件后，一个进程可以以阻塞模式使用读或写操作访问该 FIFO 文件，以实现同步通信。然而，开发者可以将读写操作的模式更改为非阻塞模式，以便在应用程序中实现轮询方法。

#### 操作系统在 FIFO 管理中的角色

当两个进程访问 FIFO 文件进行数据交换时，操作系统负责处理以下事项：

*   操作系统在调用 `mkfifo` 系统调用时设置一个 FIFO 文件，并提供 `read` 和 `write` 系统调用来访问它。
*   只有当两个进程都打开同一个命名的 FIFO 文件时，它们才能通过该 FIFO 进行通信。
*   当向命名 FIFO 文件写入时，如果没有进程连接来读取它，则写入进程会被阻塞。
    *   当向 FIFO 文件写入时，如果没有可用空间，进程会被阻塞。
*   当从 FIFO 文件读取时，如果没有进程连接来写入它，则读取进程会被阻塞。
    *   当从 FIFO 文件读取时，如果没有可用数据，进程会被阻塞。
*   处理与 FIFO 文件相连的任意两个进程间的同步问题。
*   在关闭 FIFO 文件的读和写描述符后，FIFO 文件仍然存在。删除未使用的 FIFO 文件是开发者的责任。

#### FIFO 的使用场景

Linux IPC FIFO 通常用于以下场景：

*   在任意两个进程之间建立一个大小为 8K 的小型文件类型通信通道以交换数据。
*   实现相关的服务或进程链。
    *   **示例**：任意两个进程可以使用 FIFO 进行协调。
*   在任意两个进程之间建立无竞态条件的通信通道以访问共享数据。开发者无需处理同步问题。

接下来，我们将讨论如何使用 Linux IPC 消息队列为任意两个进程建立异步通信通道以进行协调活动。

### 消息队列

在 Linux 操作系统中，消息队列被实现为一种内核内存数据结构，用于组织消息列表。通常，Linux 操作系统管理着多个由用户或进程创建的消息队列。消息队列有助于实现任意两个进程间的异步通信。消息队列在实现事件驱动编程中扮演着重要角色。例如，在事件驱动编程中，有生产者和消费者。通常，生产者生成各种消息或事件。为了管理这些消息或事件，消息队列是广泛使用的数据结构。一旦设置了消息队列，生产者就可以生成事件，这些事件将存储在消息队列中；然后，消费者访问这些事件并做出响应。

基本上，消息队列在解耦生产者和消费者方面扮演着重要角色，并允许它们通过消息队列相互协调。此外，消息队列还支持异步的消息交换方式，并提供按优先级访问消息的方式。

在 Linux 中，一旦在内核中创建了一个消息队列，就会为其分配一个唯一的队列标识符（ID）。如果一个进程想要访问一个消息队列，它必须拥有访问权限并知道访问该消息队列的键。拥有消息队列 ID 后，进程可以访问它，以异步方式向其他进程发送或检索消息。这意味着源进程无需等待目标进程连接到消息队列来读取或写入消息。此外，Linux 消息队列使用一种描述消息类型和实际消息的特定结构来存储消息。因此，它使得进程能够按优先级使用消息类型从消息队列中读取消息。

#### 操作系统在消息队列管理中的角色

当两个进程访问消息队列进行数据交换时，操作系统负责处理以下事项：

*   操作系统在调用 `mstctl` 系统调用时设置一个内核内存数据结构来实现消息队列，并提供 `msgsnd` 和 `msgrcv` 系统调用来访问它。
*   多个进程只有在拥有消息队列的访问权限时才能通过该消息队列进行通信。
*   多个进程只有在使用相同的消息队列 ID 发送或接收消息时，才能通过该消息队列进行通信。
*   向消息队列发送消息时，接收方不必连接到该消息队列。
*   同样，从消息队列接收消息时，发送方不必关联到该消息队列。
*   向消息队列发送消息时，如果没有可用空间，默认情况下进程会被阻塞。然而，开发者可以将其设置为非阻塞模式。
*   从消息队列读取消息时，如果没有可读的消息，则读取进程会被阻塞。然而，开发者可以将其设置为非阻塞模式。
*   消息队列使用完毕后，删除它们是开发者的责任；否则，它们会占用内核内存空间，并导致性能问题。

#### 消息队列的使用场景

Linux IPC 消息队列通常用于以下场景：

*   在多个进程之间建立一个小型的异步通信通道。
*   实现事件驱动编程。
    *   **示例**：物联网应用、智能应用。
*   实现与生产者和消费者相关的应用。
*   实现与发布者和订阅者相关的应用。
*   实现各种协议。
    *   操作系统协议。
    *   网络协议。

接下来，我们将讨论如何使用 Linux IPC 共享内存段为多个进程的协调活动建立一个大型的异步通信通道或缓冲区。

### 共享内存

在 Linux 操作系统上，共享内存 IPC 有助于建立大型（例如，以 GB 计）共享缓冲区，用于实现多进程协调活动。共享内存在 Linux 操作系统中通过设置并在多个进程的虚拟地址空间之间共享内存页来实现。在共享内存 IPC 方法中，一旦设置了共享内存，操作系统会检查进程的访问权限和密钥，以允许任何内存读写操作。共享内存的优点之一是应用程序可以通过在进程空间中附加指针来访问共享内存。此外，共享内存的大小可以很大，并且程序可以像访问任何数组一样访问它们。因此，操作系统不提供任何特定的系统调用来读写共享内存。

操作系统将共享内存实现为共享内存段的数组。最重要的是，进程必须以可靠的方式访问共享内存；操作系统在多个进程之间共享共享内存时不处理任何同步问题。因此，开发人员应在应用程序中实现进程同步过程，以确保多个进程之间可靠的数据交换。

#### 操作系统在共享内存管理中的角色

当两个进程访问共享内存进行数据交换时，操作系统处理以下事项：

*   操作系统在调用 `shmctl` 系统调用时设置一个共享内存页。
*   操作系统不提供任何特定的系统调用来读写共享内存。应用程序可以通过将指针附加到共享内存并访问它来访问共享内存。
*   只有当两个进程都附加到同一个共享内存键时，多个进程才能通过共享内存进行通信。
*   只要进程拥有访问权限，多个进程就可以通过共享内存进行通信。
*   从共享内存读取数据时，写入者不必连接到该共享内存。
*   同样，向共享内存写入数据时，读取者不必连接到该共享内存。
*   操作系统允许动态扩展共享内存大小。
*   一旦共享内存使用完毕，开发人员有责任将其应用程序从共享内存中分离；然后，操作系统可以释放未使用的共享内存。

#### 共享内存的使用场景

Linux IPC 消息队列通常用于以下场景：

*   在多个进程之间建立大型共享缓冲区。
*   非常适合多个进程仅用于读取操作而共享共享内存的情况。
*   实现数据库应用程序。
*   实现网络协议和应用程序。
*   实现各种协议。
    *   操作系统协议。
    *   网络协议。

接下来，我们将讨论在使用信号量访问共享数据时如何处理同步问题。

### 信号量

在本节中，我们将快速介绍信号量的重要性。在 IPC 同步处理工具部分，我们将详细讨论信号量。信号量主要由开发人员用于处理多个进程共享全局数据时的同步问题。这意味着在共享变量上使用信号量来同步对其的访问，即使有 N 个进程同时访问该共享变量。也就是说，在 N 个进程并行执行共享变量的结果最终将等于 N 个进程串行执行的结果。因此，信号量确保了多进程协调活动期间结果的一致性和正确性。在 Linux 操作系统上，信号量被实现为存储在内存中的共享锁变量，并且为了让进程访问该锁变量，操作系统提供了测试（或等待）和设置（或发布）操作。主要地，等待和发布操作是原子操作。这意味着在执行这些操作时，进程不会被中断。

#### 操作系统在信号量管理中的角色

当两个进程访问消息队列进行数据交换时，操作系统处理以下事项：

* 操作系统在调用 `semactl` 系统调用时设置一个信号量变量，并提供 `semapost` 和 `semawait` 系统调用来访问它。
* 通常，信号量变量用一个计数变量（最大计数）初始化。该计数表示可以同时访问该信号量的进程数量。
* 如果信号量变量为正，则进程才能对该信号量变量执行信号量等待操作。
    * 如果信号量变量值为 0，则操作系统会阻塞该进程，直到信号量变量值大于 0。
    * `semawait` 操作会递减信号量变量。
* 如果信号量变量小于最大计数，则进程才能对该信号量变量执行信号量发布操作。
    * 如果信号量变量值达到最大值 0，则操作系统会阻塞该进程，直到信号量变量值小于最大计数。
    * `semapost` 操作会递增信号量变量。
* 开发人员在使用后必须释放信号量变量。

#### 信号量的使用场景

Linux IPC 信号量通常用于以下场景：

* 确保多个进程对全局数据或资源的同步访问
* 处理访问共享内存或缓冲区时的同步问题
* 实现与生产者和消费者相关的缓冲区共享应用程序
* 实现任何多进程同步协调活动
* 为同步问题实现各种协议
    * 操作系统协议
    * 网络协议

接下来，我们将学习如何在 C 应用程序中使用 Linux 系统调用来运用这些 Linux IPC 方法。

## 探索用于 IPC 管理的 C 编程与 Linux IPC 工具

C 语言开发者可以利用系统调用享受 Linux IPC 方法的强大功能，用于实现涉及多进程协调活动的大型软件应用程序。在本节中，我们将学习如何在 C 编程中使用以下 Linux IPC 方法。

* 在 C 中使用管道
* 在 C 中使用 FIFO
* 在 C 中使用消息队列
* 在 C 中使用共享内存

### C 语言中 PIPE 的用法

正如我们在 Linux 中所了解的，所有 IPC 方法基本上都是通过带有访问函数的合适数据结构来实现的。在本节中，我们将通过以下方式学习如何在 C 应用程序中使用 PIPE。

* 创建 PIPE
* 访问 PIPE
* 开发者在访问 PIPE 时的职责

首先，我们将学习如何从 C 应用程序创建管道，以在相关进程（如父进程和子进程）之间建立通信通道。在 C 应用程序中，使用 `pipe` 系统调用将创建一个管道通信通道，并返回读和写的文件描述符。在 C 编程中，可以轻松地使用一个大小为 2 的数组来访问这些文件描述符，如下所示：

```
int pipefd[2]; //索引-0 用于读，索引-1 用于写
if (pipe(pipefd) == -1)
{
perror("Pipe failed");
return 1;
}
```

接下来，我们将学习如何在父进程和子进程之间访问管道。如果两个进程按如下方式创建：`pid = fork();`

假设子进程想要从管道读取数据；那么，它必须首先关闭管道的写描述符（`pipefd[1]`），然后它可以使用 `read` 系统调用通过读描述符将数据字节读入一个字符数组，如下所示：

```
..
if (pid == 0)
{
char buf[100];
close(pipefd[1]);
read(pipefd[0], buf, sizeof(buf));
close(pipefd[0]);
}
```

最后，在完成读取操作后，应关闭管道的读描述符。

类似地，假设父进程想要向管道写入数据字节；那么，它必须首先关闭管道的读描述符（`pipefd[0]`），然后它可以使用 `write` 系统调用通过写描述符，使用一个字符数组写入数据字节，如下所示：

```
if (pid>0)
{
char msg[10];
close(pipefd[0]);
write(pipefd[1], msg, strlen(msg) + 1);
close(pipefd[1]);
}
```

接下来，让我们使用管道实现一个示例 C 程序。

#### 使用管道的示例 C 程序

我们将实现一个示例 C 程序，使用管道在父进程和子进程之间通信，以完成以下任务。

* 使用 `fork` 创建一个父进程和一个子进程
* 设置一个管道
* 父进程应使用管道向子进程发送一条消息（示例）
* 子进程应从管道接收消息并打印它

```
#include 
#include 
#include 
int main()
{
int pipefd[2];
pid_t pid;
if (pipe(pipefd) == -1)
{
perror("Pipe failed");
return 1;
}
pid = fork();
if (pid == 0)
{
printf("Child is waiting for parent to receive data");
char buf[10];
close(pipefd[1]);
read(pipefd[0], buf, sizeof(buf));
printf("Child: Data received over pipe is: %s\n", buf);
close(pipefd[0]);
}
else
{
close(pipefd[0]);
char *buf = "sample";
write(pipefd[1], buf, strlen(buf) + 1);
close(pipefd[1]);
}
return 0;
}
#gcc pipe1.c
#./a.out
Parent sent data
Child is waiting for parent to receive data
Child: Data received over pipe is: sample
```

执行上述代码后，开发者应观察到以下情况：

* 由于父进程正在向管道写入数据，它在父进程执行开始时关闭了管道的读描述符。
    * 写入操作结束后，父进程也关闭了写描述符。
* 由于子进程正在从管道读取数据，它在子进程执行开始时关闭了管道的写描述符。
    * 读取操作结束后，子进程也关闭了读描述符。
* 子进程和父进程并行运行。
* 没有使用等待系统调用，但子进程仍然在等待父进程发送数据。
    * 这是由于 `read` 系统调用从文件读取数据时的阻塞特性。

#### 使用管道时开发者的角色

当父进程和子进程访问管道进行数据交换时，开发者必须理解以下几点：

* 父进程和子进程共享管道通信通道以及管道的读和写文件描述符。
* 开发者应决定哪个进程从管道读取数据，哪个进程向管道写入数据。然后，在各自的进程中，必须关闭未使用的文件描述符以避免错误。
* 管道上的读和写操作都是阻塞操作；因此，在数据准备好之前，读取进程的执行会阻塞，同样，在管道写入进程的执行阻塞之前，需要内存空间可用。操作系统会自动处理进程在访问管道时的阻塞和同步活动；开发者无需实现任何代码。
* 完成管道使用后，相应进程必须关闭管道的相应文件描述符。否则，除非所有访问管道的进程都终止，否则操作系统不会释放管道资源。
* 由于可能发生管道访问相关的中断，开发者应处理 `SIGPIE` 信号。

接下来，让我们学习如何使用命名管道实现任意两个进程的协调活动。

### C 语言中 FIFO 的用法

在本节中，我们将通过以下方式学习如何在 C 应用程序中使用 FIFO。

* 创建命名管道（FIFO）
* 访问 FIFO
* 开发者在访问 FIFO 时的职责

首先，我们将学习创建命名管道（FIFO）。在 C 应用程序（`fifocreate.c`）中，使用 `mkfifo` 系统调用创建一个命名管道，如下所示：

```
#define OUTQ "sample.txt"
if (mkfifo(OUTQ, 0666) == -1)
{
perror("mkfifo");
exit(EXIT_FAILURE);
}
```

接下来，我们将学习如何在两个进程之间访问 FIFO 文件，如下所示。

假设进程-1（`process1.c`）想要向一个示例 `OUTQ` FIFO 文件写入数据，那么它必须以只写模式打开 FIFO 文件，如下所示，使用 `write` 系统调用将字符数组的数据字节写入 FIFO 文件：

```
#define OUTQ "sample.txt"
..
int num, fd;
fd = open(OUTQ, O_WRONLY);
char buf[100]
if ((num = write(fd, buf, strlen(buf))) == -1)
{
perror("write");
}
close(fd);
```

在 `OUTQ` FIFO 文件上的写入操作完成后，必须关闭它。类似地，假设进程-2（`process2.c`）想要从 `OUTQ` FIFO 文件读取数据；首先，它必须以只读模式打开 FIFO 文件，以便将数据读入一个字符数组，如下所示：

```
#define OUTQ "sample.txt"
..
int num, fd;
fd = open(OUTQ, O_RDONLY);
char buf[100]
if ((num = read(fd, buf, strlen(buf))) == -1)
{
perror("read");
}
close(fd);
```

在 `OUTQ` FIFO 文件上的读取操作完成后，必须关闭它。接下来，让我们使用 FIFO 文件实现一个示例 C 程序。

#### 使用 FIFO 的示例 C 程序

我们将实现以下示例 C 程序，通过 FIFO 在两个进程之间进行通信。

* 创建一个 `process1.c` 并执行以下操作：
    * 设置一个名为 `sample.txt` 的示例 FIFO 文件
    * 以只写模式打开 FIFO 文件
    * 将示例数据写入 FIFO 文件
    * 关闭 FIFO 文件

* 创建一个 `process2.c` 并执行以下操作：
    * 以只读模式打开 `sample.txt` FIFO 文件
    * 从 FIFO 文件读取数据并打印
    * 关闭 FIFO 文件

```
process1.c
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#define OUTQ "sample.txt"
int main(void)
{
char *s="sample";
int num, fd;
mkfifo(OUTQ, 0644);
printf("P1 waiting for P2\n");
fd = open(OUTQ, O_WRONLY);
if ((num = write(fd, s, 7) == -1))
{
perror("write");
}
else
{
printf("P1 sent data %s\n",s);
}
close(fd);
return 0;
}
gcc process1.c -o p1
./p1
P1 waiting for P2
P1 sent data sample
```

执行 `process1.c` 时，开发者应观察到以下情况：

* 由于 FIFO 也用于同步通信，在 `p2` 连接到 `OUTQ` FIFO 文件之前，`p1` 的执行会阻塞
* 一旦 P2 启动，
    * P1 的执行解除阻塞并发送其数据

```
process2.c
#include 
#include 
#include 
#include 
#include 
#define OUTQ "sample.txt"
int main(void)
{
char s[10];
int num, fd;
printf("P2 waiting for P1\n");
fd = open(OUTQ, O_RDONLY);
if ((num = read(fd, s, 7) == -1))
{
perror("write");
}
else
{
printf("P2 received data %s\n",s);
}
close(fd);
return 0;
}
gcc process2.c -o p2
./p2
P2 waiting for P1
P2 received data sample
```

执行 `process2.c` 时，开发者应观察到以下情况：

* 由于 FIFO 也用于同步通信，在 `p1` 连接到 `OUTQ` FIFO 文件之前，`p2` 的执行会阻塞。
* 一旦 P1 发送数据
    * P2 的执行解除阻塞并从 FIFO 文件接收数据。

#### 使用 FIFO 时开发者的职责

当两个进程访问 FIFO 文件进行数据交换时，开发者必须理解以下几点：

* 首先，需要使用 `mkfifo` 系统调用创建一个命名 FIFO 作为文件，并带有以下重要参数：
    * 唯一的 FIFO 文件名
    * 合适的权限，例如读、写和执行 (666)
    * 处理 FIFO 设置期间的错误
* 两个进程使用 FIFO 进行数据交换；两者应共享同一个 FIFO 文件
* 开发者应决定哪个进程从 FIFO 读取数据，哪个进程向 FIFO 写入数据。然后，在各自的进程中，FIFO 应以相应的模式打开，例如 `RDONLY` 或 `WRONLY`。
* 读取和写入操作都是阻塞操作；因此，在数据准备好之前，读取进程会阻塞；同样，在 FIFO 上有可用内存空间之前，写入进程会阻塞。操作系统在访问 FIFO 时会自动处理阻塞和同步活动；开发者无需实现任何代码。
* 完成 FIFO 的使用后，相应进程必须关闭 FIFO 文件的相应文件描述符。使用后，开发者应决定何时删除 FIFO 文件。

通过使用管道和 FIFO，我们学习了如何在进程之间建立同步通信。接下来，让我们学习如何使用消息队列以异步方式实现任意两个进程的协调活动。

# C 语言中消息队列的使用

在本节中，我们将学习如何通过以下方式在 C 应用程序中使用消息队列：

*   创建消息队列
*   访问消息队列
*   开发者在访问消息队列时的职责

首先，我们将学习使用 `ftok` 和 `msgget` 系统调用通过唯一键创建消息队列，如下所示：

```
key_t key;
if ((key = ftok("msgsndr.c", 'B')) == -1)
{
    perror("ftok");
    exit(1);
}
if ((msqid = msgget(key, 0644 | IPC_CREAT)) == -1)
{
    perror("msgget");
    exit(1);
}
```

在上面的代码片段中，我们首先应该观察到，在创建消息队列之前，应使用 `ftok` 生成一个唯一键。然后，使用 `msgget` 系统调用以读写权限创建消息队列。

接下来，我们将学习如何使用前一个代码片段中生成的唯一键在任何进程之间访问消息队列。首先，我们应该使用 C 结构体定义一个描述消息类型和实际消息的消息结构，如下所示：

```
struct Message
{
    long mtype;
    char mtext[200];
};
```

使用 `struct Message` 创建两个示例消息，如下所示：

```
struct Message msg[2] = {{1,"Sample A"}, {2,"Sample B"}};
```

接下来，假设一个消息发送者进程 (`msgsndr.c`) 想要使用 `msgsnd` 系统调用向消息队列发送消息，如下所示：

```
if (msgsnd(msqid, &msg[o], 9, 0) == -1)
{
    perror("msgsnd");
}
```

接下来，假设一个消息接收者进程 (`msgrcvr.c`) 想要使用 `msgrcv` 系统调用从消息队列读取消息，如下所示：

```
struct Message msg;
int msqid;
key_t key;
if ((key = ftok("msgsndr.c", 'B')) == -1)
{
    perror("ftok");
    exit(1);
}
if ((msqid = msgget(key, 0644)) == -1)
{
    perror("msgget");
    exit(1);
}
if (msgrcv(msqid, &msg, 9, i, 0) != -1)
{
    printf("Msg Type: %d %s \n",msg.mtype, msg.mtext);
}
```

接下来，让我们使用消息队列实现一个示例 C 程序。

## 使用消息队列的 C 语言示例程序

我们将实现以下示例 C 程序，通过消息队列在两个进程之间进行通信。

*   创建 `msgsndr.c` 文件，并执行以下操作：
    *   使用 `msgsndr.c` 和 `'B'` 作为键值来设置一个示例消息队列。
    *   向消息队列发送两种类型（类型 1 和类型 2）的示例消息。

*   创建 `msgrcvr.c` 文件，并执行以下操作：
    *   使用 `msgsndr.c` 和 `'B'` 作为键值来打开示例消息队列。
    *   尝试从消息队列接收两种类型的消息。
    *   最后，移除消息队列（如果你希望多次测试，请不要在代码中移除消息队列）。

```
// msgsndr.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/types.h>
#include <sys/ipc.h>
#include <sys/msg.h>

struct Message
{
    long mtype;
    char mtext[200];
};

int main(void)
{
    struct Message msg[2] = {{1,"Sample A"}, {2,"Sample B"}};
    int msqid;
    key_t key;
    if ((key = ftok("msgsndr.c", 'B')) == -1)
    {
        perror("ftok");
        exit(1);
    }
    if ((msqid = msgget(key, 0644 | IPC_CREAT)) == -1)
    {
        perror("msgget");
        exit(1);
    }
    for (int i=0;i<2;i++)
    {
        int len = strlen(msg[i].mtext);
        if (msgsnd(msqid, &msg[i], len+1, 0) == -1)
        {
            perror("msgsnd");
        }
        else
        {
            printf("%s sent\n",msg[i].mtext);
        }
    }
    return 0;
}
// gcc msgsndr.c
// ./a.out
// Sample A sent
// Sample B sent
```

执行 `msgsndr.c` 后，开发者应观察到以下现象：

*   消息发送方成功创建了一个消息队列。
*   然后，消息发送方简单地将两条消息插入消息队列后退出。无需消息接收进程处于活动状态。
    *   你可以通过发送大小超过 8K 字节的超大消息来重复测试该程序，并观察会发生什么。
    *   将 `msgsnd` 的最后一个参数从 `0` 改为 `IPCNOWAIT`，然后通过发送大小超过 8K 字节的大消息进行测试。

```
// msgrcvr.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/types.h>
#include <sys/ipc.h>
#include <sys/msg.h>

struct Message
{
    long mtype;
    char mtext[9];
};

int main(void)
{
    struct Message msg;
    int msqid;
    key_t key;
    if ((key = ftok("msgsndr.c", 'B')) == -1)
    {
        perror("ftok");
        exit(1);
    }
    if ((msqid = msgget(key, 0644)) == -1)
    {
        perror("msgget");
        exit(1);
    }
    printf("Receiver Waiting for Messages\n");
    for(int i=1;i<3;i++)
    {
        if (msgrcv(msqid, &msg, 9, i, 0) != -1)
        {
            printf("Msg Type: %d %s \n",msg.mtype, msg.mtext);
        }
    }
    msgctl(msqid, IPC_RMID, NULL);
    return 0;
}
// gcc msgsndr.c
// ./a.out
// Receiver Waiting for Messages
// Msg Type 1: Sample A
// Msg Type 2: Sample B
// gcc msgrcvr.c
// ./a.out
// Receiver Waiting for Messages
// ..
```

执行 `msgrcvr.c` 后，开发者应观察到以下现象：

*   消息接收方成功访问了现有的消息队列。
*   然后，消息接收方简单地从消息队列中提取两种类型的消息后退出。注意，当消息接收方从消息队列接收消息时，消息发送进程无需处于运行状态。
    *   重新执行该程序时，观察进程是否阻塞。为什么？因为消息一旦从队列中被读取，就会从消息队列中删除。
*   你可以尝试访问类型 1 和 2 之外的其他消息类型来测试该程序。
    *   观察当消息队列中没有匹配类型的消息时，`msgrcv` 会阻塞。
    *   将 `msgrcv` 的最后一个参数改为 `IPCNOWAIT` 并进行测试。观察 `msgrcv` 是否在没有等待消息的情况下直接退出。

## 使用消息队列时开发者的职责

当两个进程通过消息队列进行数据交换时，开发者必须理解以下几点：

*   首先，需要使用唯一的键值通过以下系统调用来创建消息队列：
    *   `ftok`
    *   `msgget`
*   任意两个进程都可以通过消息队列交换消息。此外，进程可以通过消息队列以异步方式交换消息。
*   默认情况下，`msgsnd` 系统调用以阻塞模式工作。因此，当一个进程试图从消息队列读取消息时，如果特定消息不存在，则进程执行会阻塞。
*   默认情况下，`msgrcv` 系统调用以阻塞模式工作。因此，当一个进程试图向消息队列写入消息时，如果特定大小的消息无法插入消息队列，则进程执行会阻塞。
*   开发者创建的消息队列在不再需要时应予以删除。

管道、FIFO 和消息队列的主要限制在于进程间交换数据的大小。接下来，让我们学习如何使用共享内存 IPC 来实现大型缓冲区，以便在任意两个进程的协调活动中交换和共享大数据。

# C 语言中共享内存的使用

在本节中，我们将学习如何在 C 应用程序中通过以下方式使用共享内存。

*   创建共享内存
*   访问共享内存
*   开发者的职责

首先，我们将学习使用 `shmget` 系统调用来创建共享内存。

```
int shmid;
int *share;
shmid = shmget(KEY, size, 0666 | IPC_CREAT);
if (shmid == -1)
{
    perror("shmget failed");
    return 1;
}
```

从上述代码片段中，我们应该理解，共享内存段应使用唯一的键值创建，然后它可以用于在多个进程之间共享该共享内存段。接下来，让我们学习一个进程如何访问前面代码中设置的共享内存，如下所示：

```
share = (int *)shmat(shmid, NULL, 0);
if (share == (int *)-1)
{
    perror("shmat failed");
    return 1;
}
```

从上述代码可以看出，在进程使用共享内存之前，我们应该观察到该进程应使用唯一的共享内存 ID 附加到共享内存，并获取合适的指针。例如，在上述共享内存段是为整型数据元素设置的；因此，它通过整型指针进行访问。然后可以按如下方式访问共享内存：

```
*share=100; 或 printf("%d",*share);
```

在共享内存使用完毕且不再需要后，进程可以按如下方式与共享内存分离：

```
if(shmdt(shm_ptr) == -1)
{
    perror("shmdt");
    exit(1);
}
```

最后，在共享内存使用完毕且不再需要后，创建它的进程也可以按如下方式删除共享内存：

```
if (shmctl(shmid, IPC_RMID, NULL) == -1)
{
    perror("shmctl");
    exit(1);
}
```

接下来，让我们实现一个使用共享内存在进程间进行共享的 C 语言示例程序。

## 使用共享内存的 C 语言示例程序

我们将实现以下示例 C 程序，通过共享内存在两个进程之间进行通信。

*   创建 `sharedmem1.c` 并执行以下操作：
    *   使用唯一键为整数缓冲区设置一块共享内存
    *   使用整数指针将其进程附加到共享内存
    *   使用附加的指针在共享内存中设置一个值
    *   从共享内存分离

*   创建 `sharedmem2.c` 并执行以下操作：
    *   使用其唯一键获取用于访问整数缓冲区的共享内存。
    *   使用整数指针将其进程附加到共享内存。
    *   使用附加的指针从共享内存读取一个值。
    *   从共享内存分离。
    *   使用后移除共享内存。（如果你想多次测试，不要在代码中移除共享内存。）

接下来，我们将学习如何访问两个进程之间的 FIFO 文件，这两个进程创建如下：

```
// sharedmem1.c
#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <unistd.h>

#define KEY 7860

int main()
{
    int shmid;
    int *share;
    int size = sizeof(int);
    shmid = shmget(KEY, size, 0666 | IPC_CREAT);
    if (shmid == -1)
    {
        perror("shmget failed");
        return 1;
    }
    share = (int *)shmat(shmid, NULL, 0);
    if (share == (int *)-1)
    {
        perror("shmat failed");
        return 1;
    }
    *share=100;
    printf("P1 Successfully written sample contents into shared memory: %d \n",*share);
    if (shmdt(share) == -1)
    {
        perror("shmdt");
        exit(EXIT_FAILURE);
    }
    return 0;
}
// gcc sharedmem1.c -o p1
// ./p1
// P1 Successfully written sample contents into shared memory: 100
```

执行 `sharedmem1.c` 后，开发者应观察到以下内容：

*   进程 `p1` 使用唯一的共享键成功设置了共享内存。
*   然后，进程 `p1` 使用共享键附加到共享内存，并获取整数类型指针来访问它。
*   然后，进程 `p1` 通过使用整数指针在共享内存中设置值来访问共享内存。
    *   但是，这并不能保证安全访问。
*   我们建议将上述程序中的共享内存类型更改为字符串类型，并使用字符指针进行访问。

```
// sharedmem2.c
#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <unistd.h>

#define KEY 7860

int main()
{
    int shmid;
    int *share;
    int size = sizeof(int);
    shmid = shmget(KEY, size, 0666 | IPC_CREAT);
    if (shmid == -1)
    {
        perror("shmget failed");
        return 1;
    }
    share = (int *)shmat(shmid, NULL, 0);
    if (share == (int *)-1)
    {
        perror("shmat failed");
        return 1;
    }
    printf("P2 read shared memory contents %d",*share);
    if (shmdt(share) == -1)
    {
        perror("shmdt");
        exit(EXIT_FAILURE);
    }
    shmctl(shmid, IPC_RMID, NULL);
    return 0;
}
// gcc sharedmem2.c -o p2
// ./p2
// P2 read shared memory contents 10
```

执行 `sharedmem2.c` 后，开发者应观察到以下内容：

*   进程 `p2` 使用唯一的共享键获取共享内存。
*   然后，进程 `p2` 使用共享键附加到共享内存，并获取整数类型指针来访问它。
*   然后，进程 `p2` 通过使用整数指针读取共享内存中的值来访问共享内存。
    *   但是，这并不能保证安全访问。
*   我们建议将上述程序中的共享内存类型更改为字符串类型，并使用字符指针进行访问。

## 使用共享内存时开发者的职责

当两个进程访问共享内存进行数据交换时，开发者必须理解以下几点：

*   首先，需要使用以下参数创建一个唯一的共享内存访问 ID：
    *   唯一键。
    *   共享内存的大小。
    *   适当的权限，如读、写和执行（`666`）。
*   任何要访问共享内存的进程都必须附加到共享内存，并使用合适的类型指针来访问它。
    *   例如，如果我们设置一个大小为 `1024` 的字符缓冲区，那么就必须使用字符指针附加到共享内存。
*   就使用共享指针而言，访问共享内存很简单。
*   多个进程同时访问共享内存可能导致数据竞争条件；因此，有必要使用同步工具（如信号量）实现同步方式来访问共享内存。
*   进程在使用完共享内存后必须与其分离。
*   共享内存使用结束后（在所有进程分离后），开发者应移除该共享内存。

# 探索实现服务链和异步编程的 C 语言方法

系统开发者必须学习同步编程和异步编程方法来处理复杂的软件。同步编程就是处理发送方和接收方进程在活动模式下交换数据时所涉及的问题。这意味着发送方和接收方进程在整个数据交换期间都需要连接到通信通道。例如，如果发送方想要向接收方发送数据，那么接收方必须主动等待接收数据。通常，同步的消息交换方式涉及等待另一个进程就绪。在编程中，这通过在交换数据时阻塞发送和接收进程来处理。作为开发者，我们必须使用正确的通信通道和访问方法，以可靠的方式实现同步编程活动。在 C 语言编程中，使用 Linux IPC 方法（如管道和 FIFO）有助于实现同步编程任务。同步编程有助于在活动进程之间可靠地交换连续数据。

另一方面，异步编程在提供离线进程之间的可靠数据交换方面发挥着重要作用。此外，异步编程是实现当前流行的软件开发方法（如微服务和函数即服务）的关键。在这些最新的软件开发方法中，处理常见问题（如生产者-消费者和发布者-订阅者）需要事件驱动编程。这意味着一个进程（生产者或发布者）可以在任何时间生成与应用相关的消息或事件。然后，消费者或订阅者进程必须稍后以可靠的方式处理或处理这些消息（或事件）。在编程中，这些用例通常通过异步编程方法来处理。在 Linux 中，使用 IPC 方法（如消息队列和共享内存），可以实现异步方法来处理进程间的数据交换。

在本节中，我们将具体通过以下动手实践活动，使用 IPC 方法练习同步和异步编程。

*   使用管道实现服务链
*   使用 FIFO 实现服务链
*   使用消息队列实现异步编程

## 动手实践活动-1

在本动手实践活动中，我们将用 C 语言通过管道实现 Linux 命令链；具体来说，我们将完成以下任务：

*   定义一个包含有效命令及其选项的列表，这些命令可以链接在一起（例如：`ls | wc -l`）
*   使用 `fork` 系统调用设置所需进程的数量
*   使用 `execvp` 系统调用执行命令列表
*   处理与 `pipes`、`fork` 和 `execvp` 系统调用相关的错误

**命令链列表**

1.  我们在 `ncmdschain.c` 文件中实现此动手实践活动。
2.  首先，包含以下必要的头文件以进行此动手实践活动：

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>
```

3.  我们为以下内容进行定义：
    1.  创建一个包含选项的有效命令列表（`cat`、`grep` 和 `wc`）。例如，我们按如下方式链接这些命令：`cat ncmdshain.c |grep ‘fork’|wc -l`。
    2.  你可以将这些命令替换为其他有效命令，并进行动手实践活动。
    3.  设置合适数量的管道。例如，要链接 N 个命令，需要 N-1 个管道。
    4.  定义一个包含 N 个元素的数组来收集进程 ID。

```c
#define MAX_COMMANDS 10
int main()
{
    char *cmds[MAX_COMMANDS][100] = {{"cat", "ncmdschain.c", "ncmdschain.c",NULL}, {"grep", "fork", NULL}, {"wc", "-l", NULL}, {NULL}};
    int noc = 3;
    int pipes[noc-1][2];
    pid_t cpids[noc];
```

4.  使用 `pipe` 系统调用设置 n-1 个管道以链接 n 个命令：

```c
    for (int i=0; i<noc-1; i++)
    {
        if (pipe(pipes[i]) == -1)
        {
            perror("pipe");
            exit(EXIT_FAILURE);
        }
    }
```

5.  使用子进程创建 N 个进程来执行 N 个命令，如下所示：

```c
    for (int i=0; i<noc; i++)
    {
        cpids[i] = fork();
        if (cpids[i] == -1)
        {
            perror("fork");
            exit(EXIT_FAILURE);
        }
```

6.  然后，对于第一个进程，使用 `dup2` 系统调用将其标准输出重定向到连接下一个进程的管道，如下所示：

```c
        if (cpids[i] == 0)
        {
            if (i == 0)
            {
                dup2(pipes[i][1], STDOUT_FILENO);
            }
```

7.  然后，对于下一个进程（或中间进程），使用 `dup2` 通过前一个进程的管道连接其标准输入描述符，并使用 `dup2` 将其标准输出描述符重定向到连接下一个进程的管道，如下所示：

```c
            else if (i>0 && i<noc-1)
            {
                dup2(pipes[i-1][0], STDIN_FILENO);
                dup2(pipes[i][1], STDOUT_FILENO);
            }
```

8.  然后，对于最后一个进程，使用 `dup2` 通过前一个进程的管道连接其标准输入描述符，如下所示：

```c
            else if (i == noc-1)
            {
                dup2(pipes[i-1][0], STDIN_FILENO);
            }
```

9.  使用 `dup` 系统调用重定向管道后，关闭所有 n-1 个管道的读写描述符，以避免重定向错误：

```c
            for (int j=0; j<noc-1; j++)
            {
                close(pipes[j][0]);
                close(pipes[j][1]);
            }
```

10. 最后，使用 `execvp` 以可靠的方式通过子进程执行命令，如下所示：

```c
            execvp(cmds[i][0], cmds[i]);
            perror("execvp");
            exit(EXIT_FAILURE);
        }
    }
```

11. 由于父进程和子进程共享管道，在子进程被分配命令并通过管道链接其执行后，还需要在父进程中关闭所有 n-1 个管道的读写描述符，以避免重定向错误。

```c
    for (int i=0; i<noc-1; i++)
    {
        close(pipes[i][0]);
        close(pipes[i][1]);
    }
```

12. 最后，父进程应等待所有子进程完成执行，如下所示：

```c
    for (int i=0; i<noc; i++)
    {
        wait(NULL);
    }
    return 0;
}
```

13. 使用以下命令编译并测试 `ncmdschain.c`：

```bash
#gcc ncmdschain.c
#./a.out
```

从结果中，我们可以观察到所有三个命令（`cat`、`grep`、`wc`）的链接已正确完成，并观察到了正确的结果。你可以通过链接不同的命令并观察结果来重复测试用例。

接下来，让我们练习如何使用 FIFO 链接不相关的进程。

## 动手实践-2

在本动手实践中，我们将使用 FIFO 实现任意进程服务的链式调用；具体来说，我们将执行以下操作：

*   设置三个示例进程（`p1`、`p2` 和 `p3`）
*   **第一个进程 (`p1`)**：向 `p2` 发送三条示例消息
*   **第二个进程 (`p2`)**：处理完三条消息后，将结果发送给进程 (`p3`)
*   **第三个进程**：处理完 `p2` 的结果后，打印进程-3 的结果。
*   设置适当数量的 FIFO 文件

**使用 FIFO 进行服务链式调用**

1.  在 `fifo1.c` 中实现进程-1，具体如下：
2.  首先包含以下必要的头文件以完成此动手实践：

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <unistd.h>
#include <errno.h>
#define OUTQ "P1P2"
```

3.  使用 `mkfifo` 创建一个名为 `P1P2` 的 FIFO 文件，并以只写模式打开它：

```c
int main(void)
{
    char s[300];
    int num, fd;
    mkfifo(OUTQ, 0644);
    printf("P1 正在等待 P2\n");
    fd = open(OUTQ, O_WRONLY);
```

4.  使用字符串数组定义要从 `p1` 发送到 `p2` 的三条示例消息：

```c
    printf("P2 已就绪，正在发送命令\n");
    char *str[3] = {"READ", "COMPRESS", "SEND"};
```

5.  将三条示例消息写入 FIFO 文件，如下所示：

```c
    for (int i=0;i<3;i++)
    {
        if ((num = write(fd, str[i], strlen(str[i]))) == -1)
        {
            perror("write");
        }
        else
        {
            printf("P1: 命令 %d 字节大小\n", num);
        }
    }
```

6.  最后，关闭 FIFO 文件：

```c
    close(fd);
    return 0;
}
```

7.  编译代码并使用以下命令进行测试：

```bash
#gcc fifo1.c -o p1
#./p1
P1 正在等待 P2
```

从结果中，观察到 `p1` 正在等待进程 `p2` 连接到 FIFO 文件以读取消息。

8.  接下来，在 `fifo2.c` 中实现进程-2，具体如下：
9.  以只读模式打开 FIFO 文件 (`P1P2`)，并创建一个新的 FIFO 文件 (`P2P3`) 并以只写模式打开它：

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <unistd.h>
#include <errno.h>
#define INPQ "P1P2"
#define OUTQ "P2P3"
int main(void)
{
    char s[300];
    int num, fd1, fd2;
    mkfifo(OUTQ, 0644);
    printf("P2 开始处理 P1 的命令，但正在等待 P3 就绪...\n");
    fd1 = open(INPQ, O_RDONLY);
    fd2 = open(OUTQ, O_WRONLY);
```

10. 使用循环，在示例处理后从 FIFO 文件 `P1P2` 读取消息，并将其发送到 FIFO 文件 `P2P3`：

```c
    printf("P3 已就绪，可以接收...\n");
    do
    {
        if ((num = read(fd1, s, 300)) == -1)
        {
            perror("read");
        }
        else if (num>0)
        {
            s[num] = '\0';
            printf("P2: 处理了 %d 条命令: %s\n", num, s);
            int num1;
            if ((num1 = write(fd2, s, strlen(s))) == -1)
            {
                perror("write");
            }
            else
            {
                printf("P2: 向 P3 发送了 %d 条命令\n", num);
            }
        }
    }while (num > 0);
```

11. 最后，关闭两个 FIFO 文件：

```c
    close(fd1);
    close(fd2);
    return 0;
}
```

12. 在 `p1` 运行时，编译代码 (`fifo2.c`) 并使用以下命令进行测试：

```bash
#gcc fifo2.c -o p2
#./p2
P2 开始处理 P1 的命令，但正在等待 P3 就绪...
```

观察 `p1` 的结果窗口：

```
P1 正在等待 P2
P2 已就绪，正在发送命令
P1: 命令 4 字节大小
P1: 命令 8 字节大小
P1: 命令 4 字节大小
```

从结果中，观察到一旦 `p2` 连接到 `p1`，`p1` 就成功发送了所有消息。然而，`p2` 正在等待进程-3 启动以发送其消息。

13. 接下来，在 `fifo3.c` 中实现进程-3，具体如下：
14. 以只读模式打开 FIFO 文件 (`P2P3`)：

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <unistd.h>
#include <errno.h>
#define INPQ "P2P3"
int main(void)
{
    char s[300];
    int num, fd1;
    printf("P3 正在等待 P2 的命令...\n");
    fd1 = open(INPQ, O_RDONLY);
    printf("P3 可以接收 P2 的命令...\n");
```

15. 在一个循环中，从 `P2P3` FIFO 文件读取数据并打印：

```c
    do
    {
        if ((num = read(fd1, s, 300)) == -1)
        {
            perror("read");
        }
        else if (num>0)
        {
            s[num] = '\0';
            printf("P3: 执行了 P2 的 %d 条命令 : \"%s\"\n", num, s);
        }
    }while (num > 0);
```

16. 写入完成后，关闭 FIFO 文件：

```c
    close(fd1);
    return 0;
}
```

17. 在 `p2` 运行时，编译代码 (`fifo3.c`) 并使用以下命令进行测试：

```bash
#gcc fifo3.c -o p3
#./p3
P3 正在等待 P2 的命令...
P3 可以接收 P2 的命令...
P3: 执行了 P2 的 16 条命令 : "READCOMPRESSSEND"
```

观察 `p2` 的结果窗口：

```
P2 开始处理 P1 的命令，但正在等待 P3 就绪...
P3 已就绪，可以接收...
P2: 处理了 16 条命令: "READCOMPRESSSEND"
P2: 向 P3 发送了 16 条命令
```

从结果中，观察到一旦 `p3` 连接到 FIFO 文件，`p2` 就成功发送了所有消息。然后，进程-3 成功读取了所有消息并退出。

从 `p1`、`p2` 和 `p3` 的结果中，我们可以观察到这些进程正在以同步方式交换数据。此外，FIFO 有助于轻松地在进程之间建立服务链式调用。

接下来，我们将学习如何设置消息队列并实现异步编程任务。

### 动手实践-3

在本动手实践中，我们将使用消息队列实现异步编程，具体将完成以下活动：

*   我们设置一个消息队列，以异步方式按优先级顺序处理消息。这意味着发送者无需等待接收者即可发送消息。此外，消息接收者可以在任何时间点启动，并按优先级顺序从消息队列中读取消息。
*   消息发送者发送三种类型的消息，并假设按以下优先级顺序处理这些消息。
    *   类型-3 最高优先级，类型-2 中等优先级，类型-1 低优先级
*   消息接收者在一个无限循环中等待。
    *   它按优先级顺序处理来自消息队列的消息。
*   退出接收者时，使用信号以可靠的方式移除消息队列。（如果你想多次测试，不要在代码中移除消息队列。）

使用 FIFO 的服务链

1.  按如下方式实现消息发送者进程（在 `sendr.c` 中）：

2.  首先，包含以下必要的头文件来完成此动手实践：

```
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    struct Message
    {
    long type;
    char messg[200];
    };
    ```

3.  按如下方式定义五个具有不同优先级的示例消息：

```
    int main(void)
    {
    struct Message msg[5] = {{1,"A"}, {3,"B"},{3,"C"},{1,"D"},{2,"C"}};
    ```

4.  使用 `ftok` 和 `msgctl` 系统调用，以可靠的方式设置一个具有唯一键的消息队列：

```
    int msqid;
    key_t key;
    if ((key = ftok("sendr.c", 'B')) == -1)
    {
    perror("ftok");
    exit(1);
    }
    if ((msqid = msgget(key, 0644 | IPC_CREAT)) == -1)
    {
    perror("msgget");
    exit(1);
    }
    ```

5.  设置好消息队列后，使用 `msgsnd` 发送所有五个示例消息：

```
    for (int i=0;i<5;i++)
    {
    int len = strlen(msg[i].messg);
    if (msgsnd(msqid, &msg[i], len, 0) == -1)
    {
    perror("msgsnd");
    }
    else
    {
    printf("%s sent\n",msg[i].messg);
    }
    }
    return 0;
    }
    ```

6.  编译代码并按如下方式测试：

```
    #gcc sendr.c
    #./a.out
    A sent
    B sent
    C sent
    D sent
    C sent
    ```

从以上结果可以观察到，消息发送者进程没有等待任何接收者，它只是发送了所有消息然后退出。接下来，让我们按如下方式实现消息接收者进程：

7.  在 `rcvr.c` 中包含以下必要的头文件来完成此动手实践：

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

8.  设置一个信号处理程序，以可靠的方式处理消息接收者的退出。消息接收者仅在移除消息队列后退出。

```
    int gmqid;
    void signal_handler(int signum)
    {
    printf("Signal %d received \n", signum);
    if (signum == SIGINT)
    {
    printf("Process interrupted\n");
    msgctl(gmqid, IPC_RMID, NULL);
    exit(0);
    }
    }
    ```

9.  像消息发送者一样定义一个消息结构，以便正确接收消息：

```
    struct Message
    {
    long type;
    char messg[200];
    };
    ```

10. 使用唯一键（`sendr.c`）访问已设置的消息队列：

```
    int main(void)
    {
    struct Message msg;
    int msqid;
    key_t key;
    if ((key = ftok("sendr.c", 'B')) == -1)
    {
    perror("ftok");
    exit(1);
    }
    if ((msqid = msgget(key, 0644)) == -1)
    {
    perror("msgget");
    exit(1);
    }
    gmqid=msqid;
    ```

11. 注册一个信号处理程序来处理 Ctrl+C 命令。具体来说，在退出之前，它会移除消息队列。如果你想在不移除消息队列的情况下重复测试，请不要注册信号处理程序：

```
    struct sigaction sa;
    sa.sa_handler = signal_handler;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = 0;
    if (sigaction(SIGINT, &sa, NULL) == -1)
    {
    perror("sigaction");
    exit(1);
    }
    printf("Receiver Processing Messages in Priority.\n");
    ```

12. 在一个无限循环中等待从消息队列接收消息。在循环内部，为了按优先级顺序（类型-3、类型-2 和类型-1）处理消息，使用 `IPC_NOWAIT` 并按顺序使用循环通过 `msgrcv` 从消息队列读取消息：

```
    for(;;)
    {
    while (msgrcv(msqid, &msg, sizeof msg.messg, 3, IPC_NOWAIT) != -1)
    {
    printf("Type-3: \"%s\"\n", msg.messg);
    }
    while (msgrcv(msqid, &msg, sizeof msg.messg, 2, IPC_NOWAIT) != -1)
    {
    printf("Type-2: \"%s\"\n", msg.messg);
    }
    while (msgrcv(msqid, &msg, sizeof msg.messg, 1, IPC_NOWAIT) != -1)
    {
    printf("Type-1: \"%s\"\n", msg.messg);
    }
    }
    return 0;
    }
    ```

13. 运行消息发送者后，使用以下命令编译代码并测试：

```
    #gcc rcvr.c -o msgrcvr
    #./msgrcvr
    Receiver Processing Messages in Priority.
    Type-3: "B"
    Type-3: "C"
    Type-2: "C"
    Type-1: "A"
    Type-1: "D"
    ```

从结果中观察到，消息接收者按优先级顺序（3、2 和 1）处理消息。此外，它正在无限等待。
    1.  你可以通过运行消息接收者再次测试，并观察到由于所有消息已从消息队列处理完毕，因此没有可用消息。
    2.  在消息发送者再次发送示例消息后，你可以通过运行消息接收者再次测试，并观察到消息将按优先级顺序处理。

从结果中观察到，消息发送者和接收者进程正在以异步方式交换数据。此外，消息队列也有助于实现按优先级处理消息。我们建议扩展这些代码以包含更多优先级的消息，并更改要处理的消息顺序，以便更好地学习。

接下来，我们将学习如何设置消息队列并实现异步编程任务。

## 必备的 IPC 同步处理工具

在本节中，我们将讨论如何处理多进程间的同步问题。在实现多进程应用时，必须使用 IPC 方法在多个进程间共享数据和交换结果。例如，由于操作系统不处理进程同步问题，在使用共享内存 IPC 方法共享数据时，可能会发生以下冲突操作：

*   **读/写 或 写/读：** 当一个进程试图从共享内存读取数据，而另一个进程同时试图更新共享内存中的数据时
*   **写/写：** 两个进程同时向共享变量写入数据

开发者必须谨慎处理这些冲突操作，以确保多次执行进程时能获得可靠且一致的结果。例如，当两个进程更新共享代码片段中附加到共享内存的 `shrdres=0` 变量时，可能会导致错误结果：

```
for(int k=0;k<10000;k++)
*shrdres = *shrdres+1;
```

如果两个进程（p1 和 p2）同时执行这段代码，在执行结束时，`shrdres` 的结果值必须等于两个进程串行执行（p1 p2 或 p2 p1）的结果。由于每个进程更新 `shrdres` 1000 次，`shrdres` 的最终值应为 2000。但 `shrdres` 更新指令在汇编级代码中如下所示：

```
move reg, *shrdres;
Add reg, 1;
move *shrdres, reg;
```

在这种情况下，开发者必须理解，这两个进程会同时执行这三条汇编指令，由于这些指令可能交错执行，会导致不一致的结果。这被称为数据访问**竞态条件**。

*   例如，进程-1 使用 `move reg, *shrdres` 指令，将**计数器**值 0 复制到 `reg`，然后通过下一条指令 `Add` 将**寄存器**值增加到 1。
*   在进程-1 执行 `move counter, reg` 指令之前，如果进程-2 开始执行 `move reg, *shrdres`，那么它会将 `reg` 值设置为 0。
*   然后，如果进程-1 开始执行其下一条指令 `move counter, reg`，这将导致 `*shrdres` 值为 0。由于进程-1 执行了其全部代码，在进程-1 执行结束时，**计数器**值应为 1。但由于错误的交错执行，`*shrdres` 值为 0，这是不正确的。

上述示例代码在技术上被称为**临界区**代码。在访问临界区时，进程会遭遇竞态条件，开发者必须处理此问题，以保证 N 个进程的并行执行结果等于 N 个进程的某一次串行执行结果（p1, p2, ... pN）。为了解决临界区问题，Linux 支持一种称为信号量的 IPC 方法。我们将在下一节讨论它。

### 信号量

在 Linux 操作系统上，信号量本质上只是共享内存变量。然而，为了访问这些共享变量（信号量），Linux 操作系统提供了称为 wait (v) 和 post (p) 的原子操作。通常，信号量变量被视为访问临界区的关键变量，并且应使用一个计数器值进行初始化。

要进入临界区，进程必须对信号量变量执行 **wait** 操作。如果信号量变量 > 0，则 wait 操作会递减信号量变量，并允许进程进入临界区。如果信号量变量 < 0，则进程会被操作系统阻塞，直到信号量变量 > 0。

另一方面，在离开临界区之前，进程必须对信号量变量执行 **post** 操作。如果信号量变量小于初始化的计数值，则 post 操作会递增信号量变量，然后进程退出临界区。如果信号量变量等于初始化的计数值，则进程会被操作系统阻塞，直到信号量变量小于初始化的计数值。信号量同步方法具有以下优点：

*   **互斥：** 一次只允许一个进程访问临界区代码。
*   **前进：** 一旦某个进程离开临界区，则其中一个等待的进程可以进入临界区并访问代码。
*   **有限等待：** 没有进程会无限期地等待访问临界区。

接下来，我们将学习如何在 C 编程任务中设置和访问信号量变量。

### C 语言中信号量的使用

在使用 C 语言中的 FIFO 时，我们将学习以下内容：

*   创建信号量
*   访问信号量
*   开发者的职责

首先，我们将学习在 Linux 中创建信号量 IPC。在 C 应用程序中，使用 `sem_open` 系统调用，可以通过合适的标志创建新的信号量或获取现有的信号量。例如，如果我们想创建一个初始计数为 1 的新信号量，并且仅在给定信号量名称存在时才创建它，那么我们可以设置 `O_CREAT` 和 `O_EXCL` 标志：

```
sem_t *semkey = sem_open("/mysemlock", O_CREAT | O_EXCL, 0644, 1);
if (semkey == SEM_FAILED)
{
perror("sem_open failed");
exit(EXIT_FAILURE);
}
```

然后，为了访问信号量，使用以下两个重要操作。第一个操作是 `sem_wait`；如果信号量值 > 1，它会递减该值。否则，调用 `sem_wait` 的进程会阻塞，直到信号量值 > 0。通常，`sem_wait` 在访问临界区之前使用。

另一方面，在访问临界区之后，有必要通知操作系统允许其他等待进程调度进入临界区。这通过 `sem_post` 操作完成。如果信号量值小于其初始化值，`sem_post` 操作会递增该值。通常，`sem_post` 在退出临界区代码后使用。

例如，为了通过多个进程更新一个共享资源，以下代码片段描述了 `sem_wait` 和 `sem_post` 操作的用法：

```
sem_wait(semkey);
for(int k=0;k<10000;k++)
*shrdres = *shrdres+1;
sem_post(semkey);
```

最后，在信号量使用完毕后，有必要使用以下两个操作关闭并移除信号量。

```
sem_close(semkey);
sem_unlink("/mysemlock");
```

接下来，我们将学习开发者在信号量使用中的角色。

#### 开发者在使用共享内存时的角色

当两个进程以互斥方式访问信号量以进入临界区时，开发者必须理解以下几点：

*   首先，需要使用以下参数创建一个唯一的信号量对象：
    *   信号量名称
    *   合适的权限，例如读、写和执行（666）
    *   合适的标志
    *   初始值（计数）
*   多个进程同时访问共享内存可能导致数据竞争条件；因此，有必要使用信号量等同步工具，实现一种同步方式来访问共享内存。
*   在访问临界区之前，首先需要通过 `sem_wait` 递减信号量值来获取信号量键。
*   在访问临界区之后，任何进程都需要通过 `sem_post` 递增信号量值来释放信号量键。
*   错误使用 `sem_wait` 或 `sem_post` 可能导致错误结果；因此，不要改变信号量操作的含义。
*   必须遵循 `sem_wait` 和 `sem_post` 的正确顺序。
    *   改变等待和释放操作的顺序可能导致死锁情况
*   如果有固定数量的进程需要进入临界区，则应使用计数信号量。这意味着将信号量初始化为 >1。

接下来，我们将进行以下动手实践活动，以练习在处理数据竞争条件和控制同时进入临界区的进程数量时信号量的使用。

## 动手实践活动-1

在本动手实践活动中，我们将学习如何使用信号量以可靠的方式访问共享内存资源。具体来说，我们将执行以下操作：
*   以可靠的方式设置一个整数大小的共享内存。
*   使用`fork`系统调用以可靠的方式设置1个父进程和10个子进程。
*   所有10个子进程同时将共享内存内容更新10000次。
*   使用信号量以可靠的方式更新共享内存内容，以获得一致的结果。
*   以可靠的方式使用信号量。
*   在10个子进程执行完毕后，父进程应打印共享内存的更新值。
*   在程序结束时，移除信号量和共享内存。

### 使用信号量安全访问共享内存的方法

1. 我们在`safesharing.c`中实现此动手实践活动。
2. 首先包含以下必要的头文件以进行此动手实践活动：
```c
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #define KEY 7860
```
3. 首先使用`sem_open`以可靠的方式创建一个信号量，以安全地保护共享资源的访问。
    1. 为其指定一个唯一的信号量名称以创建它。
    2. 将其初始化为1，以确保一次只有一个进程可以进入临界区。
```c
    int main()
    {
    pid_t pid;
    int shmid;
    int *shrdres;
    int size = sizeof(int);
    sem_t *semkey = sem_open("/mysemlock", O_CREAT | O_EXCL, 0644, 1);
    if (semkey == SEM_FAILED)
    {
    perror("sem_open failed");
    exit(EXIT_FAILURE);
    }
```
4. 使用唯一的键以可靠的方式设置共享内存：
```c
    shmid = shmget(KEY, size, 0666 | IPC_CREAT);
    if (shmid == -1)
    {
    perror("shmget failed");
    return 1;
    }
```
5. 使用其ID以可靠的方式附加到共享内存：
```c
    shrdres = (int *)shmat(shmid, NULL, 0);
    if (shrdres == (int *)-1)
    {
    perror("shmat failed");
    return 1;
    }
```
6. 让我们使用`fork`创建10个子进程，如下所示：
    1. 首先使用`fork`以可靠的方式创建10个子进程。
    2. 注意，共享内存和信号量在所有子进程和父进程之间都是共享的。
    3. 因此，在子进程内部可以访问共享内存和信号量。
    4. 具体来说，注意在访问共享内存时，首先使用`sem_wait`获取信号量键。如果任何进程已经获取了信号量键，则当前进程会被阻塞。
    5. 访问共享内存后，进程应使用`sem_post`释放信号量键。
```c
    for (int i = 0; i < 10; i++)
    {
    pid = fork();
    if (pid == -1)
    {
    perror("fork failed");
    exit(EXIT_FAILURE);
    }
```
```c
    else if (pid == 0)
    {
    sem_wait(semkey);
    for(int k=0;k<10000;k++)
    *shrdres = *shrdres+1;
    sem_post(semkey);
    if (shmdt(shrdres) == -1)
    {
    perror("shmdt");
    exit(EXIT_FAILURE);
    }
    exit(EXIT_SUCCESS);
    }
    }
```
7. 父进程以可靠的方式等待所有子进程完成执行并退出：
```c
    for (int i = 0; i < 10; i++)
    {
    wait(NULL);
    }
```
8. 父进程打印共享资源的最终值：
```c
    printf("Final shared variable value: %d\n", *shrdres);
```
9. 最后，父进程关闭信号量键并移除信号量对象：
```c
    sem_close(semkey);
    sem_unlink("/mysemlock");
```
10. 将父进程从共享内存分离并移除共享内存：
```c
    if (shmdt(shrdres) == -1)
    {
    perror("shmdt");
    exit(EXIT_FAILURE);
    }
    shmctl(shmid, IPC_RMID, NULL);
    return 0;
    }
```
11. 使用以下命令编译并测试`safesharing.c`：
```
    #gcc safesharing.c -lpthread
    #./a.out
    Final shared variable value: 100000
    #./a.out
    Final shared variable value: 200000
```

从结果中，我们可以观察到所有10个进程都在以可靠的方式访问共享内存。因此，所有进程的更新都正确地反映在结果中。我们建议您移除`sem_wait`和`sem_post`并测试代码。然后，我们将观察到由于竞争条件导致的不可预测的结果。

接下来，让我们学习如何使用计数信号量控制进入临界区的进程数量。

## 动手实践-2

在本动手实践中，我们将学习如何使用信号量以可靠的方式控制访问共享内存资源进行读取操作的进程数量。具体来说，我们将执行以下操作：
*   以可靠的方式设置一个整型大小的共享内存。
*   使用`fork`系统调用以可靠的方式设置1个父进程和10个子进程。
*   设置一个信号量变量，并用合适的计数初始化它，以控制同时进入临界区的进程数量。
*   所有10个子进程尝试同时读取共享内存内容；然而，父进程应控制同时进入临界区的进程数量。
*   以可靠的方式使用信号量来控制对共享内存的访问。
*   在程序结束时，移除信号量和共享内存。

### 使用信号量控制访问共享内存的进程数量

1. 我们在`ctrlacces.c`中实现此动手实践。
2. 首先，包含以下必要的头文件来执行此动手实践：
```c
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #define KEY 7860
```
3. 首先，使用`sem_open`以可靠的方式创建一个信号量，以安全地保护共享资源的访问。
    1. 为其指定一个唯一的信号量名称来创建它。
    2. 将其初始化为1，以确保一次只有一个进程可以进入临界区。
```c
        int main()
        {
        pid_t pid;
        int shmid;
        int *shrdres;
        int size = sizeof(int);
        sem_t *semkey = sem_open("/mysemlock", O_CREAT | O_EXCL, 0644, 2);
        if (semkey == SEM_FAILED)
        {
        perror("sem_open failed");
        exit(EXIT_FAILURE);
        }
```
4. 使用唯一的键以可靠的方式设置共享内存：
```c
    shmid = shmget(KEY, size, 0666 | IPC_CREAT);
    if (shmid == -1)
    {
    perror("shmget failed");
    return 1;
    }
```
5. 使用其ID以可靠的方式附加到共享内存：
```c
    shrdres = (int *)shmat(shmid, NULL, 0);
    if (shrdres == (int *)-1)
    {
    perror("shmat failed");
    return 1;
    }
```
6. 让我们使用`fork`创建10个子进程，如下所示：
    1. 首先，使用`fork`以可靠的方式创建10个子进程。
    2. 注意，共享内存和信号量在所有子进程和父进程之间都是共享的。
    3. 因此，在子进程内部，可以访问共享内存和信号量。
    4. 具体来说，注意在访问共享内存时，首先使用`sem_wait`获取信号量键。如果任何进程已经获取了信号量键，则当前进程会被阻塞。
    5. 访问共享内存后，进程不会释放信号量键，因为在这里父进程控制着进入临界区的进程数量。
```c
        for (int i = 0; i < 10; i++)
        {
        pid = fork();
        if (pid == -1)
        {
        perror("fork failed");
        exit(EXIT_FAILURE);
        }
```
```c
        else if (pid == 0)
        {
        printf("%d process trying to enter\n ",i);
        sem_wait(semkey); // 获取信号量
        printf("%d process entered and read shared memory %d \n",i,*shrdres);
        sleep(2);
        printf("%d process exited\n ",i);
        if (shmdt(shrdres) == -1)
        {
        perror("shmdt");
        exit(EXIT_FAILURE);
        }
        exit(EXIT_SUCCESS);
        }
        }
```
7. 父进程首先释放信号量，并允许等待的进程进入临界区。然后，它等待所有子进程完成执行并退出：
```c
    for (int i = 0; i < 10; i++)
    {
    sem_post(semkey);
    wait(NULL);
    }
```
8. 父进程打印共享资源的最终值：
```c
    printf("Final shared variable value: %d\n", *shrdres);
```
9. 最后，父进程关闭信号量键并移除信号量对象：
```c
    sem_close(semkey); // 关闭信号量
    sem_unlink("/mysemlock"); // 移除信号量
```
10. 将父进程从共享内存分离并移除共享内存：
```c
    if (shmdt(shrdres) == -1)
    {
    perror("shmdt");
    exit(EXIT_FAILURE);
    }
    shmctl(shmid, IPC_RMID, NULL);
    return 0;
    }
```
11. 使用以下命令编译并测试`ctrlacces.c`：
```
    #gcc ctrlacces.c -lpthread
    #./a.out
    0 process trying to enter
    0 process entered and read shared memory 0
    1 process trying to enter
    2 process trying to enter
    1 process entered and read shared memory 0
    3 process trying to enter
    4 process trying to enter
    5 process trying to enter
    6 process trying to enter
    7 process trying to enter
    8 process trying to enter
    2 process entered and read shared memory 0
    9 process trying to enter
    0 process exited
    1 process exited
    2 process exited
    4 process entered and read shared memory 0
    3 process entered and read shared memory 0
    5 process entered and read shared memory 0
    4 process exited
    3 process exited
    5 process exited
    6 process entered and read shared memory 0
    7 process entered and read shared memory 0
    8 process entered and read shared memory 0
    6 process exited
    7 process exited
    8 process exited
    9 process entered and read shared memory 0
    9 process exited
    Final shared variable value: 0
```

从结果中，我们可以观察到，在任何时刻，最多只有两个进程在访问共享资源，其余进程正在等待轮到它们。一旦父进程释放信号量键，等待的进程就会进入临界区。

在本节中，我们练习了如何使用Linux IPC同步工具来处理诸如多进程之间的数据竞争条件等问题。这有助于开发人员实现可靠的应用程序，以便在多个进程访问共享资源时产生一致的结果。

## 总结

在本章中，我们学习了重要的Linux IPC构造和同步问题处理工具。具体来说，我们了解了在哪些上下文中应该使用哪些IPC构造。本章讨论的动手实践有助于开发人员以可靠且高效的方式使用管道、FIFO、消息队列和共享内存。此外，开发人员可以使用Linux IPC构造和同步工具，以灵活的方式轻松处理大型应用程序和多进程任务间的全局资源共享。

在下一章中，我们将学习Linux套接字编程，以实现基于TCP和UDP的网络应用程序。

## 实践任务

1. 实现一个简单的自定义shell，用于处理以下内容：
    *   以可靠的方式执行多个命令。
    *   命令排序。
    *   将命令输出重定向到文件。
    *   从文件重定向命令的输入。
2. 使用消息队列以可靠的方式模拟以下应用程序。
    *   实现发布者和订阅者进程。
    *   发布者发布示例事件，例如用于执行以下操作的输入数据：处理、排序和计数任务。
    *   订阅者应按特定的优先级顺序处理输入数据的处理、排序和计数任务。
3. 使用共享内存和其他必要的IPC构造以可靠的方式模拟以下应用程序。
    *   实现发布者和订阅者进程。
    *   发布者发布示例事件，例如用于执行以下操作的输入数据：处理、排序和计数任务。
    *   订阅者应按特定的优先级顺序处理文件数据的处理、排序和搜索任务。