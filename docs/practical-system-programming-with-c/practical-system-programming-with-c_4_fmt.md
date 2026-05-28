# 4. 文件和目录

你已经学习了 Linux 中的命令行主题。你还了解了多线程以及多线程在 C 语言中的实际实现。你看到了 C 语言中用于开发高效应用程序的 API 支持。本章讨论文件和目录。学完本章后，你应该对 Linux 文件、目录和存储机制的核心概念有深入的了解。本章的代码示例和讨论涵盖以下主题。

*   文件系统
*   索引节点和文件元数据
*   索引节点存储机制
*   文件的系统调用和 I/O 操作
*   文件权限的系统调用
*   文件权限检查
*   软链接
*   硬链接
*   目录的系统调用

## 文件系统

存储是操作系统最核心的组件之一。存储系统必须拥有结构清晰的体系，并且要便于访问其中的内容。在基于 Linux/Unix 的系统中，一切皆文件，这种一致性使得文件易于访问。Unix 文件系统根据用途和使用方式，将文件有条理地分组到文件夹中。对于大多数初学者来说，这看起来有些令人生畏。但一旦你理解了 Unix 文件系统中每个目录的用途，使用起来就会变得得心应手。

Unix 文件系统呈树状结构。它由多个目录组成，每个目录又包含若干特定文件和子目录。在 Unix 中，所有目录都位于根目录（`/`）之下。整个 Unix 文件系统结构如图 4-1 所示。

![../images/497677_1_En_4_Chapter/497677_1_En_4_Fig1_HTML.jpg](img/497677_1_En_4_Fig1_HTML.jpg)

图 4-1 Linux 文件结构

*   **`/`（根目录）**
    *   此目录被称为根目录。
    *   Linux 或 Unix 系统中的所有文件和目录都归集于此根目录下。
    *   在此目录中，只有 `root` 用户拥有写入权限。
*   **`/bin`（二进制文件）**
    *   此目录包含操作系统中所有必要的二进制文件。
    *   单用户模式下最常用的 Linux 命令都位于此目录中。
    *   可用的命令示例包括 `cd`、`mkdir`、`ls`、`mv` 和 `cp`。
    *   `bash`、`ksh`、`csh`、`zsh` 等 Shell 也仅位于此目录中（例如 `/bin/bash`、`/bin/sh` 等）。
*   **`/sbin`（系统二进制文件）**
    *   此目录与 `/bin` 目录类似，但包含系统管理二进制文件，由 `root` 用户执行。
    *   此目录中的命令和程序仅由超级用户执行。
    *   `/sbin` 中最常见的程序包括 `ifconfig`、`iptables` 和 `reboot`。
*   **`/boot`（启动文件）**
    *   此目录包含所有与引导加载程序相关的文件，这些文件对于操作系统的启动至关重要。
    *   此目录中的所有文件都是静态启动文件。该目录不包含任何启动配置文件。
    *   引导加载程序文件的一个示例是 `GRUB` 加载程序文件，当您打开笔记本电脑或台式机电源时，它会引导操作系统启动。
*   **`/opt`（可选软件包）**
    *   此目录包含所有不属于默认安装的文件。
    *   安装在系统上但并非 Unix/Linux 默认安装的第三方软件。专有软件的安装文件放置在此目录中。
    *   从第三方来源安装在 Unix/Linux 上的软件示例包括 `Apache` 服务器和 `Apache Tomcat` 服务器。
*   **`/dev`（设备文件）**
    *   此目录中的文件代表硬件设备文件。
    *   与 Linux 中的一切一样，设备由目录或文件表示；因此，系统所有支持的设备文件都放置在此处。
    *   此目录包含随操作系统安装而来的特殊设备文件。它们帮助操作系统支持在运行过程中检测到的所有类型的设备。
*   **`/home`（主目录）**
    *   这是主目录，包含每个用户的文件。
    *   此目录包含用户的个人数据和配置文件。此目录中的配置文件因用户而异。
    *   如果您的系统用户名为 `Alex`，那么您的主文件夹位于 `/home/Alex`。系统上的用户帐户数量等于此处存在的子目录数量。
*   **`/media`（可移动介质）**
    *   此目录包含所有可移动设备目录。
    *   当外部可移动设备挂载到 Linux 系统时，系统会自动在此目录下创建一个新目录。
    *   当 U 盘插入到运行基于 Linux/Unix 操作系统的笔记本电脑/个人电脑时，`/media` 目录会为该可移动 U 盘创建一个目录。此目录包含操作系统自动创建的所有可移动介质文件。
*   **`/mnt`（挂载目录）**
    *   此目录包含系统中所有已挂载的文件。
    *   假设您的电脑是双系统启动（双系统启动意味着您可以在同一台电脑上拥有两个操作系统）。数量不受限制。您可以拥有任意数量，但硬盘空间是有限的。在双系统启动的电脑中，所有其他操作系统的挂载文件都放置在此目录中。
    *   系统管理员使用此目录来卸载已挂载的文件系统。普通用户在没有 `root` 权限的情况下无法挂载文件系统。
*   **`/etc`（配置文件）**
    *   此目录包含 Linux 操作系统中所有程序使用的配置文件。
    *   系统级别的配置文件放置在此目录中。用户级别的配置文件放置在用户级别的主目录中。
    *   启动和关闭脚本位于此目录中。
    *   您可以使用编辑器根据自己的需求进行配置；例如，`LAMP` 服务器的配置。
*   **`/lib`（系统库）**
    *   此目录包含 `/bin` 和 `/sbin` 目录中的二进制文件所需的基本库。
*   **`/usr`（用户程序和数据）**
    *   此目录包含用户使用的所有二进制文件和应用程序。
    *   `/usr/lib` 包含 `/bin` 和 `/sbin` 的二进制文件。
    *   从源代码安装的应用程序放置在 `/usr/local` 目录中。
    *   `/usr/sbin` 包含系统管理员的二进制文件。如果您在此目录中找不到所需文件，请转到根级别的 `/sbin` 目录。
    *   此目录包含二级程序的源代码，这些程序并非来自默认安装。
    *   此文件夹中的所有文件都具有只读权限，因为它们是系统相关的二进制文件。
*   **`/root`（root 用户主目录）**
    *   这是 `root` 用户的主目录，不是系统根目录 `/`。
    *   许多人会混淆 `/` 和 `/root`。主要区别在于 `/` 是系统级别的根目录，而 `/root` 是用户级别的根目录。
*   **`/var`（可变数据文件）**
    *   此目录包含系统中所有用户数据文件。此数据指的是系统数据。
    *   此目录包含 `/var/log` 下的日志文件；`/var/lib` 下的软件包和数据库文件；以及 `/var/tmp` 下的临时文件。
*   **`/srv`（服务数据文件）**
    *   所有内部操作系统服务数据文件都位于此目录中；例如，与本地服务器相关的文件就位于此目录下。
*   **`/tmp`（临时文件）**
    *   系统或用户创建的所有临时文件都放置在此目录中。如果用户拥有 `root` 权限，则可以将临时文件放置在任何位置，但 `/tmp` 是系统推荐和指定的位置。
    *   所有系统级别的临时文件都存储在此目录中。
    *   此目录中的文件在系统重启时会被删除。然而，临时文件的删除取决于 Linux 发行版，因为某些 Linux 发行版不会在每次重启后删除系统中的临时文件。
    *   用户可以手动删除 `tmp` 目录中的文件。

记住所有内容似乎有点困难，但一旦你开始使用这些目录，就会变得容易起来。每个目录都存储着特定的程序和实用应用程序。与 Windows 不同，基于 Unix 的系统没有像 `C:` 盘和 `D:` 盘这样的驱动器盘符。你可以在 Linux 中创建分区，但所有分区的磁盘空间都被整合到一个以根（`/`）目录为起点的树状结构中。

### 文件元数据与索引节点

在 Linux 中，一切皆文件描述符。*文件描述符*是一个数字，用于唯一标识操作系统中打开的文件。文件描述符包含有关已打开文件的信息。每个文件都有某些关键属性来标识其特性。普通文件包括图像、音频、视频以及其他通常带有元数据的原始文件。所有文件属性都存储在索引节点中。

*索引节点*是一种数据结构，用于跟踪文件的所有信息。在基于 Unix 的操作系统中，索引节点起着至关重要的作用。当用户想要访问文件时，操作系统首先在关联的索引节点表中搜索索引节点号。图 4-3 解释了操作系统中索引节点号的存储以及如何使用路径查找特定文件。每个索引节点都有一个唯一的编号。索引节点号是与每个索引节点关联的索引编号。操作系统从索引节点表中搜索索引节点号。Unix 存储系统与 Windows 存储系统略有不同，但效率更高。索引节点的结构如图 4-2 所示。

![../images/497677_1_En_4_Chapter/497677_1_En_4_Fig2_HTML.jpg](img/497677_1_En_4_Fig2_HTML.jpg)

图 4-2 索引节点结构

*   **大小** 存储文件大小。
*   **模式** 存储文件权限和类型（即目录、文件、设备目录等）的信息。
*   **所有者信息** 指向创建文件的人。
*   **权限** 包含文件的所有权限级别（即用户、组、其他用户）。

# 索引节点结构

**位置** 描述文件在操作系统中的确切位置。

**UID** 是*用户 ID* 的缩写。它存储当前工作用户的用户 ID，并代表文件的所有者。

**GID** 代表*组 ID*。它存储文件所属的组 ID，并代表组所有者。

**时间戳** 存储索引节点的创建时间和文件修改时间。

**访问控制** 包含授予组和其他用户（外部真实用户）的特殊权限信息。

## 直接块

Linux 通常遵循 `ext2`、`ext3`、`ext4` 文件系统；但目前，我们讨论的是流行的 `ext2` 文件系统。在 `ext2` 文件系统中，一个索引节点由 12 个直接块指针组成。

前 12 个块指针是直接的。

直接块直接指向文件数据，如图 4-2 所示。

在直接块系统中，保留了 12 个块用于存储文件指针的地址，并直接指向数据/文件。

每个直接块指向一个 4 KB 的文件。总共，直接块可以存储 48 KB。

直接块存储非常有限（即 48 KB）。它无法指向大型数据文件或目录。间接块解决了这个问题。

## 间接块

它指向大于 4 KB 且小于或等于 4 MB 的文件或目录。

它比直接块方法更先进。它在内部创建了 1024 个不同的块。每个块存储 4 KB 的数据，这非常小。数据指针指向这 1024 个块。由于每个块存储 4 KB 数据，因此总共产生 4 MB 的数据。这被称为*间接块机制*。

Unix/Linux 系统能够智能地检测和有效监控数据。如果文件/目录的大小超过 4 MB，它会自动切换到双间接块方法。

数据指针在内部指向存储文件数据的 1024 个块指针。

## 双间接块

它创建 1024 个不同的块来指向数据。每个块可以存储 4 MB 的数据。在内部，它指向间接块地址，该地址最多可以指向 4 MB。

它最多可以指向 4 GB 的数据。如果文件或目录大于 4 GB，它会自动将指针数据传输到三间接块。

它在内部指向 1024 个间接块指针。

## 三间接块

它创建 1024 个不同的块来指向数据。每个块可以存储 4 GB 的数据。在内部，它指向双间接块地址，该地址最多可以指向 4 GB。

它最多可以指向 4 TB 的数据。它在内部指向 1024 个双间接块指针。

图 4-3 展示了一个索引节点指向机制结构，该结构表示在操作系统中访问名为 `script.ts` 的文件。假设用户想要访问操作系统中位于 `/root/Desktop/WebDev/script.ts` 的文件。

![../images/497677_1_En_4_Chapter/497677_1_En_4_Fig3_HTML.jpg](img/497677_1_En_4_Fig3_HTML.jpg)

图 4-3 Linux 中文件存储机制的索引节点结构

最初，根目录有一个特定的索引节点号，指向根编号。它包含多个文件和文件夹。在我们的场景中，根目录包含 home、desktop、documents 和 downloads 目录。desktop 目录有一个索引节点号，该节点号包含多个文件和文件夹列表（即 Python、Web Dev、Courses 目录以及一个 `helloworld.c` 程序文件）。

每个目录和程序文件都有自己的索引节点号。当我导航到 Web Dev 目录时，它有一个单独的索引节点号，指向另一组文件和目录（包括 `index.html`、`style.css`、`script.js`、`script.ts`），这些文件和目录具有不同的索引节点号。被搜索的文件位于 Web Dev 目录中。如果给定的文件名在指定位置不可用，则会立即抛出错误。所有索引节点号在内部相互连接，以提供对文件和目录更好、更快的访问。

当你进入一个目录并在命令行中输入 `ls` 命令时，该目录中的所有文件和目录都会根据索引节点号显示出来。这是因为该目录中所有文件和目录的索引节点号都指向一个索引节点号数组，而该数组又指向父目录。如图 4-3 所示；例如，desktop 索引节点指向六个不同的索引节点号。这些就是 desktop 目录中的文件和目录。

# 文件的系统调用与 I/O 操作

对文件最常见的操作包括读取、写入、删除和修改内容。本节将讲解如何通过编程方式处理文件操作。我们的程序将使用核心系统调用来完成这些任务。如需获取某个系统调用的更多信息，可以使用 `man` 命令。例如，`man creat` 会提供 `creat` 系统调用的完整信息（参见图 4-4）。

![../images/497677_1_En_4_Chapter/497677_1_En_4_Fig4_HTML.jpg](img/497677_1_En_4_Fig4_HTML.jpg)

图 4-4 关于 creat 系统调用的 man 命令信息

这些系统调用在执行操作失败时会设置一个错误编号。通过分析这些错误编号，可以了解系统调用为何无法执行特定操作，从而快速调试应用程序。

要获取应用程序的错误代码，你需要显式地使用错误函数将信息打印到控制台。表 4-1 描述了一些最常用的错误代码。

表 4-1 常用错误代码

| 错误编号 | 错误代码 | 描述 |
| --- | --- | --- |
| 1 | `EPERM` | 操作不允许 |
| 2 | `ENOENT` | 没有该文件或目录 |
| 3 | `ESRCH` | 没有该进程 |
| 4 | `EINTR` | 系统调用被中断 |
| 5 | `EIO` | I/O 错误 |
| 6 | `ENXIO` | 没有该设备或地址 |
| 8 | `ENOEXEC` | 执行格式错误 |
| 9 | `EBADF` | 错误的文件编号 |
| 10 | `ECHILD` | 没有可用的子进程 |
| 11 | `EAGAIN` | 请重试 |
| 12 | `ENOMEM` | 内存不足 |
| 13 | `EACCES` | 权限被拒绝 |
| 14 | `EFAULT` | 错误的地址 |
| 16 | `EBUSY` | 设备或资源忙 |
| 17 | `EEXIST` | 文件已存在 |
| 20 | `ENOTDIR` | 不是目录 |
| 21 | `EISDIR` | 是目录 |
| 22 | `EINVAL` | 无效参数 |
| 23 | `ENFILE` | 文件表溢出 |
| 24 | `EMFILE` | 打开的文件过多 |
| 27 | `EFBIG` | 文件过大 |
| 28 | `ENOSPACE` | 设备上没有可用空间 |
| 29 | `ESPIPE` | 非法定位 |
| 30 | `EROFS` | 只读文件系统 |
| 32 | `EPIPE` | 管道破裂 |
| 33 | `EDOM` | 数学参数超出定义域 |
| 34 | `ERANGE` | 数学结果无法表示 |
| 39 | `ENOTEMPTY` | 目录非空 |
| 40 | `ELOOP` | 出现过多符号链接 |
| 62 | `ETIME` | 计时器已过期 |
| 64 | `ENONET` | 机器不在网络中 |
| 65 | `ENOPKG` | 包不可用 |
| 71 | `EPROTO` | 协议错误 |
| 86 | `ESTRPIPE` | 流管道错误 |
| 87 | `EUSERS` | 用户过多 |
| 91 | `EPROTOTYPE` | 套接字协议错误 |

以下是可用于文件操作的系统调用。

*   `creat`
*   `open`
*   `close`
*   `read`
*   `write`

## creat

该系统调用通过系统调用创建一个新的空文件。它位于 `fcntl.h` 库中，该库是 Unix 和 Linux 的文件处理库。此函数的返回类型是整数。如果文件创建成功，则返回一个非负整数；如果文件创建失败，则返回 –1。

语法如下所示。

```
int creat(char *filename, mode_t mode);
```

*   `creat` 函数的第一个参数是文件名。
*   第二个参数 `mode` 用于处理文件的权限。这些权限模式与普通的 Linux 文件系统权限不同。该标志有多种可用模式，但以下是最常用的模式。
    *   `O_RDONLY`：如果将 `creat` 函数的标志模式设置为此值，则文件具有只读权限。
    *   `O_WRONLY`：此模式赋予写入权限。
    *   `O_RDWR`：此模式同时赋予读取和写入权限。
    *   `O_EXCL`：此标志模式可防止在文件已存在时创建文件。
    *   `O_APPEND`：此模式将内容追加到现有文件数据之后，而不会覆盖它。
    *   `O_CREAT`：此标志模式在文件不存在时创建文件。

如果你想同时使用多种模式，可以使用按位或运算符。

示例如下。

```
#include
#include
int main(){
int file_descriptor;
char filename[255];
printf("请输入文件名: ");
scanf("%s", filename);
// 为文件设置读写权限。
file_descriptor = creat(filename, O_RDWR | O_CREAT);
if(file_descriptor != -1){
printf("文件创建成功！");
}else{
printf("无法创建文件。");
}
return 0;
}
```

文件描述符是一个整数值，用于标识进程中打开的文件。此程序使用给定的权限集创建一个新文件。

## open

`open` 系统调用函数用于打开一个文件，并可根据设置给函数的模式执行读取和写入操作。`open` 系统调用也可以创建文件。如果指定的文件名不存在，它会自动创建一个具有该名称的新文件。此函数的返回类型是整数。如果文件打开成功，则返回一个正整数值；否则返回 –1。

语法如下所示。

*   第一个参数用于处理你想要打开的文件的绝对路径。

*   作为第二个参数传递的标志包括 `O_RDONLY`、`O_WRONLY`、`O_RDWR` 等。

```
int open(const char *filepath, int flags, ...);
```

示例如下。

```
#include
#include
int main(){
int file_descriptor;
char filename[255];
printf("请输入文件名: ");
scanf("%s", filename);
// 为文件设置只读权限。
file_descriptor = open(filename, O_RDONLY);
/*
成功时：返回除 -1 之外的任何值。
*/
if(file_descriptor != -1){
printf("%s 打开成功！",filename);
}else{
printf("无法打开 %s",filename);
}
return 0;
}
```

此程序会打印一条语句，说明给定文件是否已打开。

## close

该系统调用用于关闭为打开、创建或读取文件内容而创建的文件描述符。此函数的返回类型是整数。如果文件描述符成功关闭，则返回 0；否则返回 –1。

语法如下所示。

```
int close(int file_descriptor);
```

`file_descriptor` 是一个整数值，用于标识进程中打开的文件。

示例如下。

```
#include
#include
int close(int file_descriptor);
int main(){
int file_descriptor;
char filename[255];
printf("请输入文件名: ");
scanf("%s", filename);
// 为文件设置读写权限。
file_descriptor = open(filename, O_RDWR, 0);
if(file_descriptor != -1){
printf("文件打开成功！\n");
}else{
printf("无法打开文件。\n");
}
int close_status = close(file_descriptor);
// 检查条件并打印相应的语句。
/*
成功: 0
错误: -1
*/
if(close_status == 0){
printf("文件描述符已成功关闭\n");
}else{
printf("文件描述符未关闭\n");
}
return 0;
}
```

此程序打开一个文件，并在任务完成后关闭文件描述符。在文件描述符被打开并完成工作后，关闭描述符是一种良好的编程实践。

## read

该系统调用函数用于读取由文件描述符所指示的文件内容。该函数的返回类型是整数。如果在读取操作期间发生错误或任何信号中断，它将返回 –1。成功读取文件后，将返回操作期间读取的字节数。

其语法如下所示。

*   `file_descriptor` 是一个唯一的整数值，用于标识进程中已打开的文件。

*   `buffer` 参数用于读取文件数据。

*   `size` 是第三个参数，表示你想要从文件中读取的缓冲区大小。

```
size_t read (int file_descriptor,
void* buffer,
size_t size);
```

以下是一个示例。

```
#include
#include
#include
#include 
int main() {
int file_descriptor, size;
char filename[255];
char *content = (char *) calloc(100, sizeof(char));
printf("Enter the filename to read:");
scanf("%[^\n]%*c",filename);
file_descriptor = open(filename, O_RDONLY);
// Program exit if the given file is not found.
if (file_descriptor == -1) {
perror("File Not found.");
exit(1);
}
// read the Content from a given file descriptor.
size = read(file_descriptor, content, 100);
printf("Number of bytes returned are: %d\n", size);
content[99] = '\0';
printf("File Content: %s\n", content);
// Closes the file descriptor.
close(file_descriptor);
return 0;
}
```

该程序会打印读取到的字节数，然后打印文件内容。

## write

该函数用于向给定的文件描述符写入内容。该函数的返回类型是整数。如果发生错误或引发任何信号中断，它将返回 –1；否则，返回写入文件的字节数。

其语法如下所示。

```
size_t write (int file_descriptor,
void* buffer,
size_t size);
```

该函数的语法与 `read` 函数相同。但关键区别在于，它使用缓冲区将内容写入文件。而 `read` 函数则使用缓冲区从文件中读取内容。

以下是一个示例。

```
#include
#include
#include
#include
#include 
int main() {
char filename[255];
// Asking the Input from a User.
printf("Enter the filename to open:\n");
scanf("%[^\n]%*c", filename);
int file_descriptor = open(filename, O_WRONLY | O_CREAT, 0777);
if (file_descriptor == -1) {
perror("File not Found.!");
exit(1);
}
char content[1024];
printf("Enter the content to write on a given file: ");
// User Input to write into a File.
scanf("%[^\n]%*c", content);
int size = write(file_descriptor, content, strlen(content));
printf("%d", size);
close(file_descriptor);
return 0;
}
```

这段代码会打开一个指定的文件，并提示用户输入想要写入的内容。`write` 函数会写入内容，并打印写入文件的字节数。

## 使用系统调用进行文件追加操作

`write` 系统调用会将内容写入给定的文件描述符。但是，`O_RDWR` 标志模式会覆盖现有文件中的内容。如果你想在不覆盖现有内容的情况下向文件添加更多内容，`O_APPEND` 标志会将新内容添加到文件末尾，而不会覆盖任何现有内容。

以下是一个示例。

```
#include
#include
#include
#include
#include 
int main() {
    char filename[255];
    printf("Enter the filename to open:");
    scanf("%[^\n]%*c", filename);
    int file_descriptor = open(filename, O_WRONLY | O_CREAT | O_APPEND, 0777);
    if (file_descriptor == -1) {
        perror("File not Found.!");
        exit(1);
    }
    char content[1024];
    printf("Enter the content to write on a given file: ");
    scanf("%[^\n]%*c", content);
    int size = write(file_descriptor, content, strlen(content));
    printf("%d %lu %d\n", file_descriptor, strlen(content), size);
    close(file_descriptor);
    return 0;
}
```

该程序会将内容追加到现有文件中，而不会覆盖它。

## 文件权限

在第 1 章中，你了解了如何使用 `Linux` 命令更改文件的权限。本节将介绍如何通过编程方式更改文件权限，以及如何使用内置属性识别赋予特定文件的所有权限。这些属性是使用 `R_OK`、`W_OK`、`F_OK` 和 `X_OK` 来检查权限的。

### 用于更改权限的 `chmod` 函数

`chmod` 系统调用位于 `fcntl.h` 库中。它使用 C 程序更改文件权限。该函数的返回类型是整数。如果成功则返回 0，如果失败则返回 –1。

其语法如下所示。

*   `filepath` 是第一个参数，通常将完整的文件路径及相应的文件名作为参数。

*   `mode` 将新的权限值作为参数。传递的值会更改文件的权限。

```
int chmod(char *filepath, int mode);
```

以下是一个示例。

```
#include
#include
#include
int chmod(char *path, mode_t mode);
int main(){
    int permission_status;
    mode_ t new_permission_value;
    char filepath[100];
    // Taking the Input from the user
    printf("Enter the filename with path: ");
    scanf("%[^\n]%*c", filepath);
    printf("Enter the new permission set: ");
    // Permission Set value starts with 0.
    // Eg: if i want to set 444 to a particular file then i need to give like 0444.
    scanf("%d", &new_permission_value);
    // Setting the Permissions
    permission_status = chmod(filepath, new_permission_value);
    // 0 ---> On Success || -1 ---> On Failure.
    if (permission_status == 0){
        printf("New permissions are Setted Successfully.!");
    }else{
        printf("Permissions Changed Successfully");
    }
    return 0;
}
```

该程序会更改文件的权限。如果成功，则返回成功语句；如果无法更改权限，则返回失败消息。

### 文件权限检查

你可以使用 C 语言中的 `access` 函数检查文件的权限，该函数位于 `unistd.h` 库中。该函数的返回类型是整数。如果成功则返回 0，如果失败则返回 –1。

其语法如下所示。

*   `filepath` 是第一个参数，它接受完整的文件路径（即绝对路径）。

*   `amode` 标志用于检查给定文件的权限。传递给第二个参数的标志可以是以下任意一种。

    *   `R_OK`：此标志测试文件的读取权限。

    *   `W_OK`：此标志测试文件的写入权限。

    *   `F_OK`：此标志测试文件是否存在。

    *   `X_OK`：此标志测试文件的执行权限。

```
int access(const char *filepath, int amode);
```

现在让我们看一个简单的示例程序，它用于确定文件的读取和写入访问权限。

```
#include
#include
int main(){
    char filepath[100];
    // Taking the Input from the user
    printf("Enter the filename with path: ");
    scanf("%[^\n]%*c", filepath);
    int read_status, file_status, write_status;
    file_status = access(filepath, F_OK);
    /*
    Returns
    -1 ----> If File Doesn't Exist
    0 ----> If File Exists
    */
    if(file_status == -1){
        printf("%s File does not exist in Location.\n", filepath);
        _exit(0);
    }
    read_status = access(filepath, R_OK) ;
    write_status = access(filepath, W_OK);
    // Checks for the both Read and Write Access
    if(read_status == 0 && write_status == 0){
        printf("%s File has both read and write permissions\n", filepath);
    }else if(read_status == 0 && write_status == -1){
        // If file has only read access then
        printf("%s File has only read permissions\n", filepath);
    }else if(read_status == -1 && write_status == 0){
        // If file has only write access then
        printf("%s File has only write permissions\n", filepath);
    }else{
        // If file does not have both read and write access then
        printf("%s File has no read and write permissions", filepath);
    }
    return 0;
}
```

该程序测试文件的读取和写入访问权限，并打印输出（即读取或写入）。你也可以修改代码来测试执行权限。

## 软链接与硬链接

链接是 Unix 系统中指向文件的一种指针。在 `Linux` 中，一切皆文件，每个文件都有一个 `inode` 编号。链接充当了快速访问文件的快捷方式。这是因为链接要么指向原始文件，要么指向其 `inode` 编号。这有助于链接提供对内容的更快访问。`Linux` 中有两种类型的链接：软链接和硬链接。

### 软链接

*软链接*链接到一个包含数据的文件。一个文件可以有多个软链接。

*   它也被称为*符号链接*。

*   链接会设置不同的 `inode` 编号和权限。软链接提供了对原始文件的便捷访问，因为它直接指向原始文件。

*   可以为系统中的文件和目录创建软链接。

*   软链接中的权限不会更新。权限在主文件中更新，但软链接的权限不会更新。这是软链接的奇怪行为之一。

*   对原始文件所做的更改会更新。对软链接文件所做的所有更改都会更新到主文件。

符号链接的示意图如图 4-5 所示。

![../images/497677_1_En_4_Chapter/497677_1_En_4_Fig5_HTML.jpg](img/497677_1_En_4_Fig5_HTML.jpg)

图 4-5 软链接内部连接

#### 使用命令行创建软链接

使用 `ln` 命令和一些额外标志来创建软链接。让我们看看如何创建软链接。

```
ln -s <target_file> <link_name>
```

**注意**：软链接名称由你决定；对用户名称没有限制。

图 4-6 展示了一个示例。

![../images/497677_1_En_4_Chapter/497677_1_En_4_Fig6_HTML.jpg](img/497677_1_En_4_Fig6_HTML.jpg)

图 4-6：使用命令行创建软链接

### 取消链接软链接

创建软链接时，也会创建一个链接文件。有两种方法可以从文件中移除这些链接。
*   删除链接文件
*   取消链接文件

```
rm 
```

```
unlink 
```

取消链接操作完成后，软链接在系统中将不再可用。让我们仔细看看图 4-7 中所示的示例。

![../images/497677_1_En_4_Chapter/497677_1_En_4_Fig7_HTML.jpg](img/497677_1_En_4_Fig7_HTML.jpg)

图 4-7：使用命令行取消链接软链接

### 使用系统调用创建软链接

你可以通过编程方式创建符号链接或软链接。在 `unistd.h` 库中，有一个名为 `symlink` 的系统调用，可以有效地创建符号链接。`symlink` 函数返回一个整数值。成功创建符号链接时返回 0；如果发生任何失败则返回 –1。

以下是其语法。

*   `filepath` 将文件名作为参数，该文件位于系统中的位置。
*   `linkname` 将链接名称作为参数。你也可以使用要存储链接的路径。

```
int symlink(const char *filepath,
const char *linkname);
```

现在，让我们以简单的方式通过编程创建一个符号链接。

```
#include
#include
int main(){
int link_status;
char filepath[50], linkname[50];
// 获取用户输入的文件路径
printf("Enter the filepath: ");
scanf("%[^\n]%*c", filepath);
printf("Enter the linkname: ");
scanf("%[^\n]%*c", linkname);
link_status = symlink(filepath,linkname);
// 0 ---> 成功 || -1 ---> 如果发生任何错误
if(link_status == 0){
printf("Soft link is Created Successfully.!");
}else{
printf("Unable to Create the Link.");
}
return 0;
}
```

此程序创建一个软链接，如果成功则返回成功语句，如果发生任何错误则返回失败消息。

### 使用系统调用取消链接

`unlink` 函数用于取消链接。它位于 `unistd.h` 库中。它返回一个整数值：成功返回 0，失败返回 –1。

以下是其语法。

*   `pathname` 将链接路径作为参数，并从原始文件中取消链接指针。

```
int unlink(const char *pathname);
```

让我们看看如何以简单的方式从文件中取消链接指针。

```
#include
#include
int main(){
int unlink_status;
char linkname[100];
// 获取用户输入的链接名称以取消链接
printf("Enter the link name to unlink:");
scanf("%[^\n]%*c", linkname);
unlink_status = unlink(linkname);
// 0 ---> 成功 || -1 ---> 失败。
if(unlink_status == 0){
printf("File is unlinked Successfully.!");
}else{
printf("Unable to unlink the file.");
}
return 0;
}
```

此程序从指针中取消链接文件。它的功能与命令 `rm` 和 `unlink` 相同。成功取消链接指针后，它会返回成功消息。取消链接失败时，它会返回失败消息。

### 硬链接

*硬链接* 是原始文件的镜像副本。如果你意外删除了原始文件，数据仍会保留在硬链接文件中，因为它是原始文件的镜像副本。以下是一些含义。
*   对原始文件更新的数据会反映在硬链接上。
*   它仅适用于单个文件系统，这意味着它无法为其他操作系统的文件系统创建硬链接。
*   它不能链接到目录。
*   它具有与原始文件相同的 inode 编号和权限。

图 4-8 是硬链接的示意图。

![../images/497677_1_En_4_Chapter/497677_1_En_4_Fig8_HTML.jpg](img/497677_1_En_4_Fig8_HTML.jpg)

图 4-8：硬链接内部连接

#### 使用命令行创建硬链接

使用 `ln` 命令创建硬链接。链接和原始文件具有相同的数据、权限和 inode 编号。

```
ln  
```

这是一个示例。

#### 使用系统调用创建硬链接

使用 `link` 系统调用来创建硬链接。该系统调用函数位于 `unistd.h` 库中。它返回一个整数值：成功返回 0，失败返回 –1。

![../images/497677_1_En_4_Chapter/497677_1_En_4_Fig9_HTML.jpg](img/497677_1_En_4_Fig9_HTML.jpg)

图 4-9：使用命令行创建硬链接

以下是其语法。

*   `filepath` 将文件名作为参数，该文件位于系统中的位置。
*   `linkname` 将链接名称作为参数。你也可以提供要存储链接的路径。

```
int link(const char *filepath,
const char *linkname);
```

这是一个示例。

```
#include
#include
int main(){
int link_status;
char filepath[50], linkname[50];
printf("Enter the filename: ");
scanf("%[^\n]%*c", filepath);
printf("Enter the linkname: ");
scanf("%[^\n]%*c", linkname);
link_status = link(filepath, linkname);
// 硬链接将被创建。
// 0 ---> 成功 || -1 ---> 失败。
if(link_status == 0){
printf("HardLink is Created Successfully.!");
}else{
printf("Unable to Create the Hard Link.");
}
return 0;
}
```

此程序创建一个硬链接，并在适当时打印成功消息。如果发生任何错误，它会打印失败消息。

> **注意**  
> 硬链接和软链接的取消链接都可以使用相同的命令完成（即使用 `rm` 命令或 `unlink` 命令）。在编程上，可以使用位于 `unistd.h` 中的同一个 `unlink` 系统调用来取消已创建的链接。一旦链接被取消链接，它就会从系统中删除。

### 目录的系统调用

到目前为止，我们已经介绍了各种文件概念及其对应的系统调用，并通过编程方式执行了若干操作。现在，是时候深入探讨目录及其相关的各种系统函数了。在日常使用中，目录常被用来以结构化的方式组织文件。本节将讨论 C 语言编程中可用的各种系统调用。以下是目录中最常见的操作。
*   创建目录
*   删除目录
*   获取当前工作目录
*   更改目录
*   读取目录
*   关闭目录

#### 创建目录

创建目录通过 `mkdir` 函数完成，该函数位于 `sys/stat.h` 库中。此函数的返回类型是整数。成功创建目录时返回 0；失败时返回 -1。

其语法如下所示。

*   `path` 是第一个参数，它描述了要在系统中创建的路径和新目录名称。
*   `mode` 表示要赋予新目录的权限。

```
int mkdir(const char *path, mode_t mode);
```

让我们看一个通过编程方式创建目录的简单示例。以下代码在程序当前所在位置创建一个新目录。

```
#include
#include
#include
int main(){
int isCreated;
char *DIR_NAME;
printf("请输入您要创建的目录名称：");
scanf("%[^\n]%*c", DIR_NAME);
// 您可以根据需要设置自己的权限。
isCreated = mkdir(DIR_NAME, 0777);
if(isCreated == 0){ // 值为 0 表示成功
printf("目录创建成功\n");
}else{  // 值为-1 表示失败
printf("无法创建目录\n");
}
return 0;
}
```

这段代码会创建一个新目录，如果创建操作成功，则打印成功消息；否则，打印错误消息。

#### 删除目录

# 删除目录

删除目录通过`rmdir`函数完成，该函数位于`sys/stat.h`库中。此函数的返回类型是整数。成功删除目录时返回0；失败时返回-1。

其语法如下所示。

- `pathname` 指定了要从系统中移除的目录名称及其绝对路径。

```
int rmdir(const char *pathname);
```

让我们看一个如何从系统中删除目录的示例。

```
#include
#include
#include
int rmdir(char *dirname);
int main(){
int isRemoved;
char DIR_NAME[512];
printf("请输入您要删除的目录名称：");
scanf("%[^\n]%*c", DIR_NAME);
isRemoved = rmdir(DIR_NAME);
if(isRemoved == 0){ // 值为 0 表示成功
printf("目录删除成功\n");
}else{  // 值为-1 表示失败
printf("无法删除目录\n");
}
return 0;
}
```

该程序从系统中删除目录，操作成功则打印成功消息；否则返回失败消息。

### 获取当前工作目录

`getcwd`函数用于获取当前工作目录。它位于`unistd.h`库中。此函数的返回类型是字符数据类型。它返回程序的当前工作目录。

其语法如下所示。

- `buffer` 是第一个参数；它描述了存储缓冲区内容的`char`数组。
- `buffersize` 是第二个参数；它是缓冲区的长度。

```
char getcwd(char *buffer, size_t buffersize);
```

让我们看一个使用C程序打印当前工作目录的程序。

```
#include
#include
int main(){
char DIR[75];
printf("当前工作目录是：%s\n", getcwd(DIR, 75));
return 0;
}
```

该程序在成功时打印当前工作目录；否则打印NULL。

### 更改目录

有一个`chdir`系统调用可以更改操作系统中的目录。它位于`unistd.h`库中。此函数的返回类型是整数。成功更改目录时返回0；失败时返回-1。

其语法如下所示。

- `path` 描述了要更改到的路径。

```
int chdir(const char *path);
```

这是一个更改系统中目录的C程序。

```
#include
#include
int main(){
char DIR[75];
// 打印更改前的当前工作目录
printf("操作前的工作目录：%s\n",
getcwd(DIR, 75));
// 下面的 chdir("..") 更改到父目录。
int status = chdir("..");
//成功 ---> 0 & 失败 ---> -1
if(status == 0){
printf("目录更改成功！\n");
}else{
printf("无法更改目录。\n");
}
// 打印更改后的当前工作目录
printf("操作后的工作目录：%s\n",
getcwd(DIR, 75));
return 0;
}
```

该程序会更改调用进程的工作目录。

### 读取目录

有两种类型的函数用于读取目录中的内容：`opendir`和`readdir`。它们位于`dirent.h`库中。`opendir`函数的返回类型是目录流。

目录流是目录中所有目录项的有序序列。一个目录项代表一个文件。此目录流指向起始位置。

`readdir`的返回类型是`dirent`结构体，如果目录到达末尾，则返回NULL。`dirent`是一个内建结构体，在`dirent.h`库中实现。

其语法如下所示。

- `path` 参数指示了您想要打开的值。

```
DIR *opendir(const char *path);
```

- `directorypointer` 参数应包含目录流指针，它是`opendir`函数的返回值。

```
struct dirent *readdir(DIR *directorypointer);
```

`dirent`的内部结构如下。

```
struct dirent{
ino_t          d_ino;       // inode 编号
off_t          d_off;       // 到下一个 dirent 的偏移量
unsigned short d_reclen;    // 此记录的长度
unsigned char  d_type;      // 文件类型；
char           d_name[256]; // 文件名
};
```

让我们创建一个C程序，读取目录中的所有文件并将其打印到控制台。

```
#include 
#include
#include 
int main() {
// 目录项
struct dirent *DIR_ENTRY;
// opendir() 返回一个 DIR 类型的指针。
DIR *DIR_READER = opendir(".");
if (DIR_READER == NULL) {
printf("无法打开当前目录" );
exit(1);
}
while ((DIR_ENTRY = readdir(DIR_READER)) != NULL)
printf("%s\n", DIR_ENTRY->d_name);
closedir(DIR_READER);
return 0;
}
```

该程序返回给定位置中存在的所有文件和文件夹。

### 关闭目录

`closedir`函数用于关闭进程中正在运行的目录流。此函数的返回类型是整数。成功关闭目录时返回0；失败时返回-1。

其语法如下所示。

- `directorypointer` 是一个参数，包含目录流指针，它只是`opendir`函数的返回值。

```
int closedir(DIR *directorypointer);
```

示例如下。

```
#include 
#include
#include 
int main() {
// 目录项
struct dirent *DIR_ENTRY;
// opendir() 返回一个 DIR 类型的指针。
DIR *DIR_READER = opendir(".");
if (DIR_READER == NULL) {
printf("无法打开当前目录" );
exit(1);
}
int status = closedir(DIR_READER);
if(status == 0){
printf("目录关闭成功！");
}else{
printf("无法关闭目录。");
}
return 0;
}
```

如果目录成功关闭，该程序会打印成功语句；否则，打印失败消息。

## 总结

本章重点介绍了Unix文件结构，包括以下主题。

- 文件的元数据和inode结构，以及Unix系统如何在系统中标识文件。
- Unix系统中可用于文件操作的系统调用以及各种文件I/O操作。
- `chmod()`如何以编程方式更改文件权限。`access`函数使用`R_OK`、`W_OK`、`F_OK`和`X_OK`等属性检查文件权限。
- 用于创建软链接和硬链接的各种Linux命令，包括以编程方式创建它们的方法。这包括讨论如何通过命令行和编程方式取消链接。
- 用于操作目录操作的各种目录系统调用。