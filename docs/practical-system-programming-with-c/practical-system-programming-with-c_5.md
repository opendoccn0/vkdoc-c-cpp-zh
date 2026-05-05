# 5. 进程与信号

进程在操作系统中扮演着主要角色。当你在系统中执行一个计算机程序时，是通过进程来完成的。没有进程，你就无法在操作系统上进行任何活动。在本章中，你将了解进程以及如何执行各种任务。你还将看到程序执行过程中可能出现的各种类型的进程。

信号是中断或陷阱（trap 是一种故障），当异常发生时，它们会引发一个事件。能够检测由系统或程序引起的异常和中断非常有用。在处理核心系统级应用程序时，信号更有帮助。本章讨论以下主题。

*   进程环境简介
*   Linux 子系统
*   进程创建
*   僵尸进程
*   孤儿进程
*   用于进程管理的系统调用
*   信号及其类型
*   用于信号管理的系统调用

## 进程环境简介

一个正在执行的程序被视为一个进程。为了更深入地理解进程，你需要熟悉进程环境。让我们考虑一个普通的 C 程序提交给内核执行时的内部工作机制。你已经知道每个 C 程序的执行都是从 `main()` 函数开始的；但在幕后，内核在调用 `main()` 函数之前会调用一个特殊的启动例程。

当你编译 C 代码时，编译器会生成一个可执行文件。这个可执行程序包含了链接器在程序执行时设置的启动例程的起始地址。但是，当启用了 ASLR（地址空间布局随机化）时，启动例程的地址是不可预测的。ASLR 是一种内存保护机制，通过随机化位置来解决缓冲区溢出问题。这个启动例程通常接收一个内核。这种类型的参数被称为*命令行参数*。

让我们从一些基础知识开始，逐步深入理解。一个典型的 C 程序 main 函数如下所示。

```
int main(int argc, char *argv[]);
```

它包含两个接收命令行参数的参数。

*   `argc` 接收一个整数类型的参数，其中包含程序员传递的命令行参数的数量。传递给命令行的参数应以空格分隔。这意味着如果你传递 *hello world*，它被视为两个不同的参数，但 `hello_world` 是一个单独的参数。如果你想传递一个带空格的单个参数，建议将其放在双引号内（例如，“hello world”），这也会被视为一个单独的参数。
*   `argv` 接收一个字符数组类型的参数。它处理指向参数值的指针数组。

让我们看一个简单的 C 程序，它打印程序员显式传递的所有命令行值。

```
#include
int main(int argc, char * argv[]){
printf("Number of Arguments Passed: %d\n", argc);
// This loop prints the all the command line values
// that are passed through the program.
for(int i=0;i<argc;i++){
printf("%s\n", argv[i]);
}
return 0;
}
```

程序的输出如图 5-1 所示。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig1_HTML.jpg](img/497677_1_En_5_Fig1_HTML.jpg)

图 5-1

命令行参数的 C 程序输出

该程序名为“Command\ Line\ Arguments.c”。gcc 编译器编译了这个程序。编译完成后，程序员运行了该程序。这个程序使用了五种类型的命令行值运行。编写了一个循环来打印所有命令行值。该程序打印所有传递的参数和参数数量。你可以在输出中观察到一个奇怪的行为：传递了六个参数，因为它也将可执行文件的值计算在内。

### 环境列表

你的操作系统有一个环境列表，其中包含存储在字符指针数组中的项目。一个进程环境有一个环境列表。*environ* 是一个指向环境列表的字符指针变量。你可以使用 `extern` 关键字访问此变量数据。语法如下；另请参见图 5-2。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig2_HTML.jpg](img/497677_1_En_5_Fig2_HTML.jpg)

图 5-2

环境变量列表

```
extern char **environ;
```

*   Environ 是一个环境指针，指向由字符串数据组成的环境列表。
*   环境列表由预定义变量和自定义进程变量组成。所有预定义值都是大写格式。
*   环境列表的格式是 `name=value`。
*   正在执行的程序也存在于这个环境列表变量下。

这是一个例子。

```
#include
int main(){
extern char **environ;
char **environment_list = environ;
/* This code Helps us to prints the all the
Environments available in the operating system.
*/
while(*environment_list != NULL){
printf("%s\n", *environment_list);
environment_list++;
}
return 0;
}
```

该程序打印你操作系统中的所有环境变量以及你当前会话/程序中定义的变量。程序打印的值列表也包含你的程序执行文件。

该程序显示了环境列表中列出的预定义和工作进程项。最后，你可以看到程序执行路径，它被赋值给 `_` 变量。正在运行的程序的实例存在于正在运行的进程列表中。这证明了每个正在执行的程序都被视为一个进程。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig3_HTML.jpg](img/497677_1_En_5_Fig3_HTML.jpg)

图 5-3

使用 C 程序输出的环境变量列表

### C 程序的内存布局

C 程序的内存布局通常由各种块项目组成。每个块在运行的程序中都有特定的任务。为了清晰地了解 C 程序中的内存布局，让我们看一下图 5-4 中所示的内存布局示意图。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig4_HTML.jpg](img/497677_1_En_5_Fig4_HTML.jpg)

图 5-4

内存布局

整个内存布局被划分为几个块。每个块都有与之关联的独立功能。



### 命令行参数

命令行参数块接收程序员显式传递的所有值。此块还包含环境变量。

#### 栈

*栈*用于程序中的静态分配。它存储所有自动变量。函数调用的结果存储在栈区域中，但你无法准确估计或预测函数调用结果的存储位置。这取决于硬件架构。函数调用结果依赖于 ABI（应用程序二进制接口）。栈中存储的值直接存储在 RAM（随机存取存储器）中。栈空间内项目的访问速度非常快。

#### 堆

*堆*用于动态内存分配。内存分配在运行时完成，访问堆空间中的项目比访问栈空间慢。堆的大小受限于虚拟内存的大小。

#### 未初始化数据

内核在程序开始执行前，会将此分段块中的数据赋值为算术零或 NULL 指针。此块也称为*BSS 块*，即*由符号开始的块*。程序中未进行任何显式初始化的全局变量和静态变量存储在此数据块中。此块仅包含未初始化数据。

#### 已初始化数据

由程序员在程序中用预定义值初始化的全局变量和静态变量存储在已初始化数据块中。

#### 文本

文本块包含 CPU 需要执行的机器代码/指令。

### 进程终止方法

进程根据程序流程或意外中断正常或异常终止。进程的终止通过以下方式实现。

*   当 main()函数返回值时，进程终止。

*   当你调用 stdlib.h 库中可用的 exit()函数来终止进程时。

*   当你分别调用 stdlib.h 和 unistd.h 中可用的 _Exit()或 _exit()函数来终止进程时。

*   当你调用 pthread_exit 来终止进程时。

*   当你调用 abort()函数来异常终止进程时。

*   当程序员引发信号时，如果自定义处理程序或内置信号处理程序不可用，进程将异常终止。但你可以使用自定义/内置信号处理程序来处理信号。

*   线程取消请求也负责进程终止。线程取消请求是在线程完成其在进程中的任务之前终止该线程。

*   任何 I/O 故障/中断都会导致进程终止。例如，如果进程正在等待来自扫描仪的输入，但扫描仪无法工作，这会导致进程终止。如果有任何自定义异常处理代码可用，则可以轻松处理这种情况，而无需终止进程。

*   在某些情况下，子进程因父进程请求而终止。

*   当进程尝试访问未分配或未授权的资源时，进程会终止。例如，当进程尝试执行一个没有执行权限的程序时，会导致进程终止。当程序尝试访问其不拥有的内存时，会导致进程终止。

进程环境由环境列表、内存布局和进程终止组成。内存布局涉及程序数据如何在系统内存中组织以便更好地访问。相比之下，环境列表涉及存储操作系统中运行的所有进程。最后，进程终止方法根据程序员的需求正常或异常地终止进程。当程序发生意外情况时，程序员会异常终止进程。

## 环境变量

每个进程都有一个包含环境变量的环境块。环境变量是一个动态变量，用于处理操作系统中的进程和程序。

每个操作系统都有一个环境列表和变量。这些变量存储系统进程数据/系统相关路径数据。对环境变量执行的操作包括创建、修改、删除和保存。环境变量有两种类型。

*   用户级环境变量

*   系统级环境变量

### 用户级环境变量

用户级环境变量属于操作系统中的特定用户。

### 系统级环境变量

系统中的每个用户都可以访问系统级环境中的变量。

### 环境变量示例

表 5-1 显示了每个基于 Linux/Unix 的操作系统中可用的一些预定义系统级变量。

表 5-1

环境变量列表

| 变量 | 描述 |
| --- | --- |
| PWD | 打印当前工作目录。 |
| HOME | 打印用户主目录的默认路径。 |
| SHELL | 打印用户使用的 Shell 的位置。 |
| UID | 打印用户的唯一 ID。 |
| HOSTNAME | 显示计算机的主机名。 |

### 访问环境变量

要读取一个值变量，你需要向终端传递如下命令。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig5_HTML.jpg](img/497677_1_En_5_Fig5_HTML.jpg)

图 5-5

使用 CLI（命令行界面）访问环境变量

**语法** ➜ `echo $VARIABLE_NAME`

**示例** ➜ `echo $HOME`

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig6_HTML.jpg](img/497677_1_En_5_Fig6_HTML.jpg)

图 5-6

使用 CLI 创建环境变量

注意

变量名区分大小写。从变量访问数据时需要非常小心。名称必须完全匹配才能从系统获取数据。

### 设置新的环境变量

你可以使用以下语法创建自己的环境变量。

**语法** ➜ `VAR_NAME=VALUE`

**示例** ➜ `MY_VARIABLE=/Users/Home`

注意

声明变量时要记住的关键点是变量名和值之间没有空格，如语法所示。如果名称和值之间有空格，则会抛出错误。

在 bash 中，有一个名为*export*的内置命令。如果你想永久设置环境变量，export 命令很有用。此方法仅为临时目的设置环境变量。一旦终端会话关闭，它就不再可用。export 命令将变量导出到永久系统环境变量列表，该变量在你显式删除之前不会被删除。

### 删除环境变量

使用 unset 命令删除环境变量。

语法 ➜ `unset VARIABLE_NAME`

示例 ➜ `unset MY_VARIABLE`

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig7_HTML.jpg](img/497677_1_En_5_Fig7_HTML.jpg)

图 5-7

使用 CLI 删除环境变量

注意

如果你尝试访问一个已被删除的环境变量，你将得到 NULL 作为结果。



### 在 C 语言中访问环境变量

C 语言提供了一个内置的 `getenv()` 函数，用于在 C 程序中检索系统变量信息。该函数的返回类型是一个指向环境变量值的指针。它接受字符值作为参数，如果环境列表中存在该变量，则返回结果；否则，返回 NULL 值。此函数位于 `stdlib.h` 库中。

```
char *getenv(const char *name);
```

以下是一个示例。

```
#include
#include
int main(){
char environment_name[50] ;
printf("Enter the Environment name: ");
scanf("%s", environment_name);
printf("Environment Value: %s\n", getenv(environment_name));
return 0;
}
```

图 5-8 展示了输出结果。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig8_HTML.jpg](img/497677_1_En_5_Fig8_HTML.jpg)

图 5-8

使用 C 语言打印环境变量

### 使用 C 语言设置新的环境变量

C 语言提供了一个名为 `setenv()` 的内置函数，用于创建新的环境变量。它位于 `stdlib.h` 库中。该函数的返回类型是整数。成功创建环境变量时返回 0；发生任何错误时返回 -1。

*   `envname` 接受你想要创建为环境变量的变量名称。

*   **envval** 接受你想要分配给所创建变量的环境变量值。

*   **overwrite** 接受整数值作为参数（即 0 或 1）。0 表示不覆盖现有变量值；1 表示覆盖该值。如果环境变量已存在，非零值将覆盖它。

```
int setenv(const char *envname,
const char *envval,
int overwrite);
```

以下是一个示例。

```
#include
#include
int main(){
char variable_name[15];
char variable_value[255];
int overwrittenValue;
printf("Enter your Variable name:");
scanf("%s", variable_name);
printf("Enter the Variable Value: ");
scanf("%s", variable_value);
// 1 ---> 表示覆盖值。
// 0 ---> 不覆盖值
printf("Enter the Overridden Value: ");
scanf("%d", &overwrittenValue);
// 返回 0 --> 成功 || -1 失败
int status = setenv(variable_name, variable_value, overwrittenValue);
if(status == 0){
printf("Environment variable Created Successfully.!\n");
}else if(status == -1){
printf("Environment variable Created Successfully.!\n");
}
return 0;
}
```

图 5-9 展示了输出结果。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig9_HTML.jpg](img/497677_1_En_5_Fig9_HTML.jpg)

图 5-9

C 语言中环境变量创建的输出结果

成功创建变量会打印成功消息；否则，会打印错误消息。

### 删除环境变量

C 语言提供了一个名为 `unsetenv()` 的内置函数，用于清除环境变量。它位于 `stdlib.h` 库中。该函数的返回类型是整数。成功删除变量时返回 0；否则返回 -1。

```
int unsetenv(const char *name);
```

**name** 变量接受你想要删除的环境变量名称。

以下是一个示例。

```
#include
#include
int main(){
char variable_name[50];
printf("Enter the variable to Delete:");
scanf("%s",variable_name);
// 返回 0 --> 成功 || -1 失败
int status = unsetenv(variable_name);
if(status == 0){
printf("Environment Variable is Deleted Successfully.!\n");
}else{
printf("Unable to Delete the Environment variable.\n");
}
return 0;
}
```

图 5-10 展示了输出结果。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig10_HTML.jpg](img/497677_1_En_5_Fig10_HTML.jpg)

图 5-10

使用 C 语言删除环境变量的输出结果

## 内核的进程支持

内核是最重要的组件。它管理操作系统中的所有操作。内核也负责进程管理和文件管理。在现代计算机中，多个进程同时运行以执行用户任务和系统任务。这些进程需要多种资源，包括内存、处理器时间和硬件资源。通过内核完成的任务和活动如图 5-11 所示。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig11_HTML.jpg](img/497677_1_En_5_Fig11_HTML.jpg)

图 5-11

Linux 内核级子系统

### 进程调度器

进程调度器负责调度操作系统中持续运行的程序，并以最短的响应时间为所有程序提供资源。这是通过调度算法实现的。进程调度器使用两种类型的算法。

*   抢占式调度算法

*   非抢占式调度算法

#### 抢占式调度算法

*   在抢占式调度算法中，进程会在其任务完成之前被中断。

*   在队列中添加高优先级进程后会发生饥饿现象。

*   抢占式调度中 CPU 利用率高。在抢占式调度中，你可以通过多个进程使 CPU 尽可能保持忙碌。

*   资源分配时间有限。

#### 非抢占式调度算法

*   在非抢占式调度算法中，进程在其任务完成之前不会被中断。

*   CPU 利用率低。CPU 不允许其他进程使用资源。

*   进程在任务完成之前一直占用资源。

### 内存管理器

*内存管理器*负责管理操作系统中的内存。

*   它处理虚拟内存、请求分页以及内核级空间和用户级空间程序的内存分配的实现。

*   它映射运行进程所需的文件。

*   它有效管理进程间通信任务。

### 虚拟文件系统

*虚拟文件系统*是具体文件系统的抽象层。

*   它充当各种文件系统（如 Windows 和 macOS）之间的桥梁。该文件系统可以轻松与其他操作系统的文件系统通信。

*   它以统一的方式访问来自不同文件系统的不同类型的文件。

*   它透明地处理来自网络存储设备的数据。

#### 网络单元

*网络单元*处理系统中的所有网络活动。

*   它管理网络硬件用于在系统间传输数据的某些类型的协议。

*   它管理系统中的所有网络硬件驱动程序，以建立有效的通信。



## 进程创建

在程序中创建自己的进程是通过 `fork()` 系统调用完成的。新创建的进程称为子进程，而发起创建新进程的进程则被视为父进程。当 `fork()` 系统调用创建一个进程时，它会创建两个进程（即父进程和子进程）。图 5-12 所示的示意图表明，父进程/主进程调用 `fork()` 系统调用来创建一个进程。默认情况下，会创建两个子进程（即父进程和子进程）。一个进程可能会为特定工作创建另一个进程。创建进程的进程称为*父进程*，而被创建的进程称为*子进程*。一个父进程可以有多个子进程，但一个子进程只有一个父进程。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig12_HTML.jpg](img/497677_1_En_5_Fig12_HTML.jpg)

图 5-12

进程创建机制

为执行特定操作而创建的进程在其生命周期中完成特定的工作。在进程创建完成之前，它会经历四个步骤。

1.  程序员通过程序请求创建进程
2.  系统初始化
3.  批处理作业初始化
4.  运行中的进程执行 `fork()` 系统调用

内置的 `fork()` 系统调用会创建自身的进程。该系统调用的返回类型是整数。它返回三种类型的值。如果子进程创建成功，则返回 0。`fork()` 系统调用在内部会创建调用它的进程的一个副本。如果父进程创建成功，则返回一个正值。如果进程无法创建，则返回一个负值。`fork()` 系统调用的语法是

```
int fork(void)
```

`fork()` 系统调用的内部工作机制如图 5-13 所示。`fork()` 系统调用返回三个值之一：负值表示错误，零表示创建子进程，正值表示创建父进程。当进程 ID 为零时，子进程被执行，父进程处于等待状态。子进程执行完成后，父进程恢复执行。这并不意味着父进程总是等待子进程完成执行。你可以让父进程等待子进程执行。父进程在其分配的工作完成后终止。层次结构可能因程序而异。所有创建的进程共享分配给程序的同一内存，但拥有不同的地址空间。图 5-13 是使用 `fork()` 系统调用创建进程的一个简单示例。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig13_HTML.jpg](img/497677_1_En_5_Fig13_HTML.jpg)

图 5-13

`fork()` 系统调用的内部机制

当使用 `fork()` 系统调用创建一个进程时，会创建两个进程（即子进程和父进程的副本）。当主程序创建父进程和子进程时，它们会尝试同时执行。这实现了程序中的并发性。

示例如下。

```
#include 
#include 
int main() {
int pid = fork();
if(pid > 0){
printf("父进程已创建\n");
}else if(pid == 0){
printf("子进程已创建\n");
}
return 0;
}
```

图 5-14 显示了输出结果。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig14_HTML.jpg](img/497677_1_En_5_Fig14_HTML.jpg)

图 5-14

使用 C 语言创建进程的程序输出

## 僵尸进程

*僵尸进程*是指已经执行完毕，但其进程条目仍保留在进程表中，以便向父进程报告的任何进程。*进程表*是一种数据结构，用于存储操作系统中所有与进程相关的信息。未从进程表中移除的进程被视为僵尸进程。父进程会连同子进程的退出状态一起移除该进程条目。

示例如下。

```
#include
#include 
#include 
#include 
int main() {
pid_t child_pid = fork();
// 父进程
if (child_pid > 0){
printf("在父进程中！\n");
// 让父进程休眠一段时间。
sleep(10);
}else{
printf("在子进程中！\n");
exit(0);
}
return 0;
}
```

在这个程序中，`fork()` 函数创建了一个新的子进程。如果 `child_pid` 的值大于零，则为父进程。如果子进程 ID 等于零，则为子进程。如果是子进程，程序终止；否则，父进程处于休眠状态执行。与此同时，子进程终止，但其进程 ID 仍在进程表中，这使得该子进程成为一个僵尸进程。

## 孤儿进程

没有父进程的进程是*孤儿进程*。当发生以下任一情况时，子进程会成为孤儿进程。

*   父进程的任务完成并在未终止子进程的情况下终止。
*   父进程发生异常终止。

示例如下。

```
#include
#include 
#include 
#include 
int main() {
pid_t child_pid = fork();
// 父进程
if (child_pid > 0){
printf("在父进程中！\n");
}else{
printf("在子进程中！\n");
// 让子进程休眠一段时间。
sleep(10);
printf("休眠时间后");
}
return 0;
}
```

在这个程序中，父进程完成执行并退出，而子进程仍在执行中，因此它被视为孤儿进程。如果一个进程没有父进程，那么它会被 `init` 进程收养。

### 进程管理系统调用

当你为某个任务使用进程时，了解如何有效管理进程是很有益的。到目前为止，你已经了解了 `fork()` 系统调用用于创建进程。本节将介绍有效管理进程活动的各种类型的系统调用。以下系统调用用于管理进程。

*   `vfork`
*   `exec`
*   `wait`
*   `waitpid`
*   `kill`
*   `exit`
*   `_Exit`

#### vfork 系统调用

`vfork` 系统调用创建一个新进程，但在某些情况下其行为是未定义的。如果使用 `vfork` 系统调用创建进程，父进程会被阻塞，直到子进程执行完毕。在 `vfork` 系统调用中，子进程与当前调用进程共享一个公共地址空间。由于它们共享公共地址空间，代码中的更改对其他进程是可见的。该系统调用的返回类型是整数。当子进程成功创建时，它返回 0，并将子进程 ID 返回给父进程。如果发生任何错误，则返回 –1。

语法如下所示。

```
pid_t vfork(void)
```

它不接受任何参数，但会创建子进程并阻塞父进程。

示例如下。

```
#include
#include
#include
int main(){
pid_t status;
status = vfork();
printf("进程正在执行: %d\n", getpid());
if(status == 0){
printf("进程正在执行: %d\n", getpid());
exit(0);
}
return 0;
}
```

这段代码解释了 `vfork` 系统调用的工作机制。最初，子进程被创建并执行其任务，之后父进程才执行。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig15_HTML.jpg](img/497677_1_En_5_Fig15_HTML.jpg)

图 5-15

使用 `vfork()` 系统调用创建进程的输出

注意

由于 `vfork()` 系统调用在某些情况下存在未定义行为，它已从 POSIX 标准中移除。



#### exec 系统调用族

exec 系统调用族会用一个新的进程替换当前正在运行的进程。但原始进程标识符保持不变，所有内部细节（如堆栈、数据和指令）也保持不变。新进程会替换可执行文件。这个函数调用族可以运行二进制可执行文件和 shell 脚本。图 5-16 展示了 exec 系统调用的工作原理。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig16_HTML.jpg](img/497677_1_En_5_Fig16_HTML.jpg)

图 5-16

exec 系统调用的工作机制

在 `unistd.h` 库中有多个同族的系统调用可用。它们可以创建一个新进程或执行另一个二进制可执行文件。exec 系统调用函数族包括以下内容。

*   `execl`

*   `execlp`

*   `execle`

*   `execv`

*   `execvp`

*   `execve`

##### execl( )

该系统调用的第一个和第二个参数是二进制可执行文件的路径。其余参数则是您根据需要传递的参数；也就是说，是可执行程序所需的可选参数或标志，以及目的，最后跟一个 `NULL` 值。该系统调用在 `unistd.h` 库中可用。该函数的返回类型是整数。如果执行不成功，则返回 –1；否则，不返回任何内容。

语法如下所示。

```
int execl(const char *path, const char *arg, ..., NULL)
```

*   `path` 接收带有完整路径的二进制可执行文件。

*   `arg` 也接收二进制可执行文件的路径作为参数。

*   `[...]` 表示可变数量的参数，这意味着您可以传递任意数量的参数。

*   `NULL` 是默认参数，应该是 `execl` 函数的最后一个参数。

示例如下。

```
#include 
int main() {
char *binary_path = "/bin/ls";
char *arg1 = "-l";
char *arg2 = "-a";
char *arg3 = ".";
// 系统调用，用于在 CWD（当前工作目录）中执行 ls -la 操作
execl(binary_path, binaryPath, arg1, arg2, arg3, NULL);
return 0;
}
```

该程序会列出所有文件和目录的详细信息，包括隐藏文件，并演示了 `execl` 系统调用（见图 5-17）。该程序的优点在于，使用一个进程标识符，就可以同时执行另一个进程。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig17_HTML.jpg](img/497677_1_En_5_Fig17_HTML.jpg)

图 5-17

`execl` 系统调用的输出

##### execlp( )

该系统调用比 `execl()` 系统调用稍微高级一些。对于内置的二进制可执行文件，它不需要路径；但对于自定义的可执行文件，它确实需要路径才能执行。该系统调用的返回类型是整数。如果发生任何错误，则返回 –1；执行成功则返回任何值。

语法如下所示。

```
int execlp(const char *path, const char *arg, ..., NULL)
```

*   **path** 接收带有完整路径的二进制可执行文件。

*   `arg` 也接收二进制可执行文件的路径作为参数。

*   [`...`] 表示可变数量的参数，这意味着您可以传递任意数量的参数。

*   `NULL` 是默认参数，应该是 `execl` 函数的最后一个参数。

示例如下。

```
#include 
int main() {
char *binary_executable = "ls";
char *arg1 = "-la";
char *arg2 = ".";
// 系统调用，用于在 CWD（当前工作目录）中执行 ls -la 操作
execlp(binary_executable, binary_executable, arg1, arg2, NULL);
return 0;
}
```

该程序的输出与 `execl()` 系统调用程序相同，都会打印当前工作目录的详细列表（见图 5-18）。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig18_HTML.jpg](img/497677_1_En_5_Fig18_HTML.jpg)

图 5-18

`execlp()` 系统调用的输出

##### execle( )

该系统调用的工作方式与 `execl()` 系统调用类似。主要区别在于，您可以将自己的环境变量作为数组传递。您可以通过 `envp` 常量数组指针访问环境变量。该系统调用的返回类型是整数。如果出错则返回 –1，如果可执行文件成功执行则返回任何值。

语法如下所示。

```
int execle(const char *path,
const char *arg,
..., NULL,
char * const envp[])
```

*   **path** 接收带有完整路径的二进制可执行文件。

*   **arg** 也接收二进制可执行文件的路径作为参数。

*   [**...**] 表示可变数量的参数，这意味着您可以传递任意数量的参数。

*   **NULL** 是默认参数，应该是 `execl` 函数的最后一个参数。

*   **envp** 是一个环境指针变量，允许您从数组中访问环境变量。数组的最后一个元素是 `NULL` 值。

示例如下。

```
#include 
int main() {
char *binary_path = "/bin/zsh";
char *arg1 = "-c";
char *arg2 = "echo \"Visit $HOSTNAME:$PORT from your browser.\"";
char *const envp[] = {"HOSTNAME=www.netflix.com", "PORT=80", NULL};
// execle() 系统调用能够访问 envp 环境变量。
execle(binary_path, binary_path, arg1, arg2, NULL, envp);
return 0;
}
```

这段代码的输出是一条在浏览器中访问 URL 的语句。这是通过在 C 程序中使用 `echo` 语句访问环境变量来实现的。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig19_HTML.jpg](img/497677_1_En_5_Fig19_HTML.jpg)

图 5-19

`execle()` 系统调用的输出

##### execv( )

这个 `execv()` 系统调用与前三个系统调用略有不同。在此系统调用中，您可以将要执行的参数作为 `argv` 数组传递。该数组的最后一个元素是 `NULL` 值。该系统调用的返回类型是整数值。如果出错则返回 –1，成功则不返回任何内容。

语法如下所示。

```
int execv(const char *path, char *const argv[])
```

*   `path` 参数指向正在执行的可执行文件的路径。

*   `argv` 是第二个参数。它是一个以 `NULL` 结尾的字符指针数组。

示例如下。

```
#include
#include
int main() {
//一个以 NULL 结尾的字符指针数组
char *args[]={"./hello",NULL};
execv(args[0],args);
return 0;
}
```

在这段代码中，当 `execv()` 系统调用被执行时，它会调用 `./hello` 二进制可执行文件，该文件包含一个简单的 hello world 程序，并被执行。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig20_HTML.jpg](img/497677_1_En_5_Fig20_HTML.jpg)

图 5-20

`execv()` 系统调用的输出



##### execvp( )

该系统调用与 execv() 系统调用的工作方式相同。主要区别在于，你无需像 execlp() 系统调用那样为系统可执行文件传递路径。execvp() 系统调用会尝试在操作系统中查找文件的路径。

在以下示例中，`ls` 命令是一个程序名。execvp() 系统调用会自动在系统中找到其路径并执行操作。

以下是其语法。

```
int execvp (const char *file, char *const argv[])
```

*   `file` 指向与正在执行的文件相关联的可执行文件名。

*   `argv` 是一个以 NULL 结尾的字符指针数组，包含可执行文件的信息。

示例如下。

```
#include
#include
int main() {
char *program_name = "ls";
//一个以 NULL 结尾的字符指针数组
char *args[]={program_name,"-la", ".", NULL};
execvp(program_name,args);
return 0;
}
```

在这段代码中，execvp() 系统调用调用了内置的 `ls` 命令，显示目录中的所有内容。像 `-la` 和 `.` 这样的外部参数意味着它通过显示当前目录的隐藏详细信息来执行长列表操作。此操作简称为 `ls -la`，其中 `.` 是一个外部参数，表示程序当前的工作目录。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig21_HTML.jpg](img/497677_1_En_5_Fig21_HTML.jpg)

图 5-21

execvp() 系统调用的输出

##### execve( )

该系统调用与 execle() 系统调用的工作方式相同。你可以传递环境变量，并且这些变量可以从你的程序中访问。

```
int execve(
const char *file,
char *const argv[],
char *const envp[]
)
```

示例如下。

```
#include 
int main() {
char *binary_path = "/bin/bash";
// 参数数组
char *const args[] = {binary_path, "-c", "echo \"Visit $HOSTNAME:$PORT from your browser.\"", NULL};
// 环境变量数组
char *const env[] = {"HOSTNAME=www.netflix.com", "PORT=80", NULL};
execve(binary_path, args, env);
return 0;
}
```

这段代码与 execle() 系统调用的输出相同，如图 5-22 所示。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig22_HTML.jpg](img/497677_1_En_5_Fig22_HTML.jpg)

图 5-22

execve() 系统调用的输出

#### wait 系统调用

在某些情况下，一个进程需要等待资源或等待其他进程完成执行。在创建子进程过程中常见的一种情况是，父进程需要等待或挂起，直到子进程执行完毕。子进程执行完成后，父进程恢复执行。wait 系统调用的作用是挂起父系统调用，直到其子进程终止。此 wait 系统调用位于 `sys/wait.h` 头文件中。进程 ID 是 wait 系统调用的返回类型。子进程成功终止后，它会将子进程 ID 返回给父进程。如果进程没有任何子进程，则发起的 wait 调用不会影响父进程的活动。如果没有子进程，则返回 –1。如果父进程有多个子进程，当子进程终止时，wait() 调用会向父进程返回相应的结果。

以下是其语法。

```
pid_t wait(int *status)
```

该系统调用将子进程状态作为参数，并返回已终止的子进程 ID。如果你不想提供子进程状态，可以使用 NULL 值。wait 函数的工作机制如图 5-23 所示。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig23_HTML.jpg](img/497677_1_En_5_Fig23_HTML.jpg)

图 5-23

wait() 系统调用的工作机制

示例如下。

```
#include
#include
#include
int main() {
int status = fork();
if (status == 0) {
printf("Hello from child\n");
printf("Child work is Completed and terminating.!\n");
}else if(status > 0){
printf("Hello from parent\n");
wait(NULL);
printf("Parent has terminated\n");
}
return 0;
}
```

在这个程序中，父进程首先执行，然后进入等待状态。当父进程进入等待状态时，子进程开始执行其分配的任务。一旦子任务完成并终止，父进程便完成分配给它的剩余任务。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig24_HTML.jpg](img/497677_1_En_5_Fig24_HTML.jpg)

图 5-24

wait() 系统调用的 C 程序输出

#### waitpid 系统调用

waitpid() 系统调用是 wait() 系统调用的高级版本。它接受三个参数作为参数。第一个参数接受子进程标识符。第二个参数处理子进程的状态，并存储子进程的状态码。第三个参数是一个选项参数，它接受多个选项以获取子进程相关信息。传递给此参数的值是内置宏。waitpid 系统调用的返回类型是进程 ID。如果发生错误，则返回 –1。

以下是其语法。

```
pid_t waitpid(pid_t pid, int *status, int options)
```

以下是选项参数。

*   WIFEXITED(status)：检查子进程是否正常退出。
*   WEXITSTATUS(status)：当子进程退出时返回状态码。
*   WIFSIGNALED(status)：如果子进程因未捕获到信号而退出，则通知子进程退出状态。
*   WTERMSIG(status)：给出终止信号的数量。
*   WIFSTOPPED(status)：当子进程停止执行时返回状态信息。
*   WSTOPSIG(status)：返回程序中停止信号的数量。
*   WUNTRACED：返回已停止的子进程状态，但不跟踪该子进程。
*   WNOHANG：如果子进程退出，则立即返回状态。
*   WCONTINUED：如果信号恢复了已停止的子进程，则返回状态码。

示例如下。

```
#include 
#include 
#include 
int main(){
int pid;
int status;
pid = fork();
// 终止子进程。
if(!pid){
printf("My PID: %d\n",getpid());
_exit(0);
}
waitpid(pid,&status,WUNTRACED);
if(WIFEXITED(status)) {
printf("Exit Normally\n");
printf("Exit status: %d\n",WEXITSTATUS(status));
_exit(0);
}else {
printf("Exit NOT Normal\n");
_exit(1);
}
return 0;
}
```

在这段代码中，你获取了被显式终止的子进程的状态。WEXITSTATUS 返回已退出子进程的状态。WUNTRACED 不跟踪已退出的子进程。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig25_HTML.jpg](img/497677_1_En_5_Fig25_HTML.jpg)

图 5-25

使用 waitpid() 系统调用的 C 程序输出



#### kill 系统调用

kill 系统调用用于终止进程和信号。终止信号或进程即结束一个程序/进程/信号。该 kill 系统调用的返回类型为整型值。系统调用成功执行时返回 0；否则返回 –1 表示错误。

语法如下所示。

```
int kill(pid_t pid, int sig);
```

*   `pid` 接收进程的进程标识符。

*   `sig` 接收需要发送给进程的内置信号参数。

示例如下。

```
#include
#include
#include
int main(){
int pid = fork();
if(pid == 0){
printf("子进程 PID: %d\n",getpid());
}else{
printf("父进程 PID: %d\n", getppid());
}
sleep(2);
kill(getpid(), SIGQUIT);
return 0;
}
```

这段代码会打印子进程和父进程的进程 ID。当前进程 ID 被传递给 kill 系统调用，该系统调用会在休眠两秒后终止当前正在运行的程序。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig26_HTML.jpg](img/497677_1_En_5_Fig26_HTML.jpg)

图 5-26

kill() 系统调用的 C 程序输出

#### exit 系统调用

exit 系统调用会退出调用进程，而不执行程序中剩余的代码。它位于 stdlib.h 库中。该系统调用的返回类型为 void。执行时不返回任何值。

语法如下所示。

```
void exit(int status)
```

`status` 接收返回给父进程的值。

示例如下。

```
#include
#include
#include
int main(){
int pid = fork();
if(pid == 0){
// 打印子进程 ID。
printf("子进程 ID: %d\n", getpid());
exit(0);
}else{
// 打印父进程 ID。
printf("父进程 ID: %d\n", getppid());
exit(0);
}
printf("进程已退出，此行不会打印\n");
return 0;
}
```

这段代码会打印父进程和子进程的 ID，并在不执行最后一条 printf 语句的情况下退出程序。这是因为 exit() 系统调用已经退出了父进程和子进程，没有剩余的进程来执行最后一条 printf 语句，因此它不会在控制台屏幕上打印。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig27_HTML.jpg](img/497677_1_En_5_Fig27_HTML.jpg)

图 5-27

exit() 系统调用的 C 程序输出

#### _Exit 系统调用

_Exit 会正常终止进程，但不会执行任何清理活动。该系统调用位于 unistd.h 库中。该系统调用的返回类型为 void。不返回任何值。进程终止后，控制权会在此系统调用中交给宿主环境（当前正在运行的环境）。

语法如下所示。

```
void _Exit(int status)
```

`status` 接收返回给父进程的值。

示例如下。

```
#include
#include
#include
int main(){
printf("当前运行进程 ID: %d\n", getpid());
_Exit(0);
printf("没有任何内容会执行\n");
return 0;
}
```

这段代码不会产生任何结果。它只是终止进程并将控制权返回给宿主环境。

## 信号简介

信号是一种软件中断或事件，由 Unix/Linux 系统针对某种条件或操作生成。Unix 系统中有多种信号可用。所有信号机制都在 signals.h 库中实现。本节将使用 signals.h 库创建自定义信号并处理系统生成的信号。当信号被触发时，内核会按照下文所述进行引导。

### 捕获信号

当内核触发信号时，你可以创建一个自定义例程来处理该信号。但要使用你的自定义处理例程，进程需要在被处理的信号传递到用户空间之前注册该自定义例程。

### 忽略信号

当程序触发信号，且该信号没有效果时，就属于忽略情况。这会忽略不影响程序的信号，但你需要在该信号传递之前显式声明。并非所有信号都能被忽略。那些触发时没有效果的信号可以被忽略。



### 默认动作

当程序引发一个信号，且该信号既未被捕获也未忽略时，将由系统定义的默认内置信号处理程序处理。这是一种用于处理信号的隐式系统行为。但进程可以显式请求在程序中使用内置信号处理程序。默认处理程序并不总是终止进程。

每个信号都有特定的属性。信号名称和编号可以非常容易地识别信号。每个信号都有与之关联的特定功能，这使得信号非常方便。系统支持的所有可用内置信号都可以通过 `kill` 命令打印出来。

```
kill -l
```

图 5-28 中的信号是 Linux 系统支持的信号。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig28_HTML.jpg](img/497677_1_En_5_Fig28_HTML.jpg)

图 5-28

所有内置信号列表

常用的信号及其功能在表 5-2 中描述。

表 5-2

信号及其功能

| 信号名称 | 信号编号 | 信号功能 |
| --- | --- | --- |
| SIGHUP | 1 | 挂起信号 |
| SIGINT | 2 | 中断 (Ctrl+C) |
| SIGQUIT | 3 | 退出 (Ctrl+D) |
| SIGABRT | 6 | 进程中止 |
| SIGKILL | 9 | 杀死进程，不进行清理操作 |
| SIGUSR1 | 10 | 用户自定义信号 1 |
| SIGSEGV | 11 | 无效内存段访问 |
| SIGUSR2 | 12 | 用户自定义信号 2 |
| SIGALRM | 14 | 闹钟信号 |
| SIGTERM | 15 | 程序/软件终止信号 |
| SIGCHLD | 17 | 子进程已停止或退出 |
| SIGCONT | 18 | 继续执行 |
| SIGSTOP | 19 | 停止执行 |
| SIGTSTP | 20 | 停止信号 |
| SIGTTIN | 21 | 后台进程尝试读取 |
| SIGTTOU | 22 | 后台进程尝试写入 |

实际的信号列表在 Solaris 和 Linux 之间可能有所不同。所有信号列表都可在 `signal.h` 库中找到。通过使用信号，你可以设置陷阱和中断。在 C 标准库中，有一个 `signal()` 系统调用来创建信号。`signal` 系统调用的返回类型是一个函数指针，该函数接受一个整数参数并返回空（即 `void`）。如果成功，此系统调用返回先前的动作。如果发生任何错误，它返回 `SIG_ERR` 以指示错误。此系统调用也有一个更易于阅读和理解的 `typedef` 版本。但在本章中，你将处理原始 `signal` 系统调用的语法。

以下展示了其语法。

```
void (*signal(int sig, void (*function)(int)))(int)
```

*   `sig` 接收信号编号。信号编号完全取决于你想要发送的信号的目的和类型。

*   `function` 是一个指针，指向程序员实现的函数或内置函数。以下是内置函数。
    *   `SIG_DFL` 默认处理信号。它被认为是信号的默认处理方式，这意味着它发送由程序引起的中断。

*   `SIG_IGN` 忽略由程序引起的信号。

以下是一个示例。

```
#include 
#include 
#include 
#include 
void CUSTOM_HANDLER(int);
int main () {
// SIGINT 用于在程序发生任何中断时通知程序。
signal(SIGINT, CUSTOM_HANDLER);
while(1) {
printf("Hello World...!\n") ;
sleep(1);
}
return 0;
}
// 当发生任何信号中断时，将调用此函数。
void CUSTOM_HANDLER(int signum) {
printf("捕获到信号 %d，即将退出程序\n", signum);
exit(1);
}
```

这段代码会无限次打印 "Hello World...!"。如果程序中发生中断，`SIGINT` 会立即捕获该信号并将其发送给 `CUSTOM_HANDLER` 函数进行处理。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig29_HTML.jpg](img/497677_1_En_5_Fig29_HTML.jpg)

图 5-29

信号生成输出

### 信号类型

在 Unix/Linux 中，信号根据功能分为两种类型：不可靠信号和可靠信号。

#### 不可靠信号

那些没有任何已安装的信号处理程序并丢失的信号，意味着进程永远不知道系统正在引发的信号。进程对不可靠信号的控制非常有限。进程可以捕获或忽略信号，但使用不可靠信号无法阻塞信号。*阻塞操作*意味着显式通知操作系统将信号保持一段时间，并在程序请求时释放它。

#### 可靠信号

系统中不会丢失的信号是可靠的。进程拥有完全的控制权，可以使用系统调用来捕获、忽略和阻塞信号。这些信号是基于 Unix 系统的增强版本。

### 信号系统调用

`signal.h` 库中有多种不同的系统调用可用于操作信号。信号操作可以通过以下系统调用完成。

*   `raise`

*   `kill`

*   `alarm`

*   `pause`

*   `abort`

*   `sleep`

#### raise 系统调用

`raise` 系统调用由进程自身引发一个信号。此系统调用的返回类型是整数。此系统调用成功时返回零，失败时返回非零值。

以下展示了其语法。

```
int raise(int sig)
```

`sig` 是需要发送的信号编号。此参数取决于你想要显式向进程自身引发的信号类型。信号编号来自内置信号列表。

以下是一个示例。

```
#include 
#include
#include 
void SIGNAL_HANDLER(int);
int main () {
signal(SIGINT, SIGNAL_HANDLER);
printf("正在引发一个新信号\n");
int status = raise(SIGINT);
if(status != 0){
printf("出现问题，无法引发新信号\n");
}
return 0;
}
void SIGNAL_HANDLER(int signal) {
printf("信号已被优雅地捕获并处理\n");
}
```

这段代码为正在运行的进程引发一个信号，该信号由 `SIGNAL_HANDLER` 处理。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig30_HTML.jpg](img/497677_1_En_5_Fig30_HTML.jpg)

图 5-30

`raise` 系统调用的输出

#### kill 系统调用

`kill` 系统调用可以向其他进程以及自身发送信号。`kill` 系统调用也可以杀死进程。杀死/终止信号类似于在操作系统中杀死/终止进程。

#### alarm 系统调用

在信号中，有一个闹钟功能，用于安排未来的信号陷阱。此系统调用由进程用来调度 `SIG_ALARM` 信号。`alarm` 系统调用的返回类型是无符号整数。它返回设定的将要传递的时间中剩余的秒数。如果没有设置闹钟，则返回 0。

以下展示了其语法。

```
unsigned int alarm(unsigned int seconds)
```

`seconds` 以秒为单位接收时间。秒的值必须为正数。

以下是一个示例。

```
#include
#include
#include
#include
void raisedAlarm(int sig);
int main(){
alarm(5);
signal(SIGALRM, raisedAlarm);
while(1){
printf("Hello World...!\n");
sleep(1);
}
return 0;
}
void raisedAlarm(int sig){
printf("闹钟已响起。\n");
exit(0);
}
```

这段代码在代码执行后的指定秒数后引发闹钟。对于时间相关的应用程序，设置信号陷阱非常方便。由于在 `raisedAlarm` 函数中使用了 `exit()` 函数，它会终止程序。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig31_HTML.jpg](img/497677_1_En_5_Fig31_HTML.jpg)

图 5-31

`alarm` 系统调用的输出



#### pause 系统调用

pause 系统调用会挂起程序的执行，直到发生某个信号。pause 系统调用的返回类型是整数。它接受 0 个参数。失败时返回 –1；否则，返回相应的信号捕获函数。

其语法如下所示。

```
int pause(void)
```

以下是一个示例。

```
#include 
#include 
#include 
#include 
void SIGNAL_HANDLER(int);
int main(void){
alarm(10);
signal(SIGALRM, SIGNAL_HANDLER);
if(alarm(7) > 0){
printf("An alarm has been set already.\n");
}
pause();
printf("You will not see this text.\n");
return 1;
}
void SIGNAL_HANDLER(int signo){
printf("Caught the signal with number: %d\n", signo);
exit(0);
}
```

这段代码捕获了闹钟信号中断。pause() 之后的剩余代码不会执行。这是因为 pause() 会挂起当前正在运行的程序，但 alarm 函数及其处理程序会并行工作。当 SIGALRM 被触发时，自定义的处理程序会处理它。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig32_HTML.jpg](img/497677_1_En_5_Fig32_HTML.jpg)

图 5-32

pause 系统调用的输出

#### abort 系统调用

abort 系统调用会异常终止程序或进程。该系统调用返回 void 类型。它接受零个参数。该系统调用会向进程发送 SIGABRT 信号以终止进程。该信号不能被其他信号覆盖。由于它会导致程序异常终止，因此该系统调用不会关闭进程打开的所有文件和指针。

其语法如下所示。

```
void abort(void)
```

以下是一个示例。

```
#include
#include
#include
#include
int main(){
int status = fork();
if(status == 0){
printf("Child Process ID: %d\n", getpid());
}else if(status > 0){
printf("Parent Process ID: %d\n", getpid());
}
abort();
printf("Due to abnormal termination this line will not execute.\n");
return 0;
}
```

该程序创建了一个子进程和一个父进程。创建进程后，abort() 之后的剩余代码行不会执行。这是因为 abort 会异常终止程序。但程序的输出可能有所不同。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig33_HTML.jpg](img/497677_1_En_5_Fig33_HTML.jpg)

图 5-33

abort 系统调用的输出

#### sleep 系统调用

sleep 系统调用会使线程休眠，直到指定的秒数过去或收到一个信号（该信号未被忽略）。该系统调用的返回类型是无符号整数。如果请求的时间已过，则返回 0；如果调用被信号处理程序中断，则返回剩余需要休眠的秒数。

其语法如下所示。

```
unsigned int sleep(unsigned int seconds)
```

`seconds` 参数接受进程或线程想要休眠的秒数。

以下是一个示例。

```
#include
#include
#include
int main(){
for(int i=0; i<5; i++){
printf("Hello World.\n");
sleep(1);
}
return 0;
}
```

这段代码会打印五次“Hello World”，每次循环迭代后休眠 1 秒。

![../images/497677_1_En_5_Chapter/497677_1_En_5_Fig34_HTML.jpg](img/497677_1_En_5_Fig34_HTML.jpg)

图 5-34

sleep 系统调用的输出

## 总结

在本章中，你了解了进程环境，包括如何创建和终止进程。

*   你了解了环境变量以及如何通过编程和使用命令来创建它。

*   你探索了 C 程序的内存布局以及事物在计算机内存中的存储方式。

*   内核为进程提供的支持让你了解了 Linux 子系统。在 Linux 子系统中，你了解了 Linux 内核内部执行的各种管理方案。

*   进程的创建实现了并发。你学到了很多关于如何使用 C 语言内置系统调用来创建进程的知识。

*   你了解到进程可能变成僵尸进程或孤儿进程。

*   你了解了可用于进程管理的各种系统调用。这些系统调用包括 vfork()、wait()、waitpid()、kill()、execv 系列系统调用，以及 exit() 和 _Exit() 系统调用。

*   你了解了在程序中设置信号和陷阱以创建自定义中断的方法。你学习了信号类型以及用于信号管理的系统调用，包括 abort()、sleep()、pause()、alarm()、raise() 和 kill()。

现在你已经掌握了操作系统中进程和信号的核心概念。你应该能够非常自如地使用自定义应用程序和脚本。

