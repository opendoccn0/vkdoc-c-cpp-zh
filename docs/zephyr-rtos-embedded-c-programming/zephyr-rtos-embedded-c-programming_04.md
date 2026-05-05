# 4. Zephyr RTOS 多线程

构建 Zephyr 应用程序需要对 Zephyr 构建系统有基本的了解。这包括能够理解示例项目中使用的 Kconfig 和设备树文件，然后以此作为自己项目的起点。通常，项目特定的文件相对简单，它们建立在 Zephyr 源代码树各个部分的 Kconfig 文件与设备树文件之上。使用 west 工具可以隐藏许多底层复杂性。

Zephyr 项目提供的不仅仅是一个操作系统内核。它还利用各种工具来开发、发布和维护固件应用程序。这些工具包括 CMake、包含编译器、闪存和调试工具的 toolchain，以及一个包含内核本身、协议栈、设备驱动程序、文件系统和其他组件源代码的 Zephyr 仓库。

West 是一个多用途工具。它能够管理多个仓库。Zephyr 应用程序开发会用到从不同仓库或项目克隆的文件夹中的库和功能，而正是 west 工具控制着从不同项目中使用哪些提交，这极大地简化了添加和删除模块的任务。使用 west 的基础概念是 west 工作区，它包含一个清单仓库和多个项目。清单仓库本身控制着应用程序所依赖的不同项目中使用哪些提交。重要的是，Zephyr 的 west 工具还可以从其他第三方项目拉取代码，例如加密库、硬件抽象层、协议栈和 MCUboot 引导加载程序。

west 使用 Python 3 实现，并具有插件功能，允许添加扩展命令及其相关功能，例如构建工具、代码闪存工具和调试工具。

一个 west 命令由顶层的 west 命令（可以接受一些通用选项）组成，后跟要运行的子命令，然后是子命令的选项和参数：

```
west [common-opts]  [opts] 
```

west 工作区是开发系统上的一个目录，包含一个 `.west` 子目录和一个 west 清单仓库。通过使用 `west init` 命令创建一个 west 工作区，可以将 Zephyr 源代码克隆到开发系统上。

west 清单是一个 YAML 文件，通常命名为 `west.yml`，它描述了构成 west 工作区的项目或 Git 仓库。在处理更高级的 Zephyr 应用程序并需要维护和跟踪多个版本时，掌握 Git 知识至关重要。Git、YAML 以及清单文件的结构将在更高级的后续课程中进行更深入的介绍。

## Kconfig

Zephyr 项目采用了 Linux 构建框架中使用的 Kconfig 方法，这主要是因为需要解决与 Linux 内核构建相同的问题，即必须处理包含许多组件的大型复杂代码库。

典型的 Zephyr 应用程序项目只会使用所有可用组件的一个子集，而仅使用应用程序所需的组件来构建内核将产生更小的可执行文件。Kconfig 用于在构建时配置 Zephyr 内核和子系统，以使生成的内核适应特定的应用程序和平台需求。

Zephyr 应用程序的构建过程是：将针对指定配置编译内核生成的内核目标代码，与编译构成应用程序的代码生成的目标代码进行链接（见图 4-1）。

![](img/600499_1_En_4_Fig1_HTML.jpg)

从应用程序代码、内核代码和配置细节生成可执行文件的流程。它包括生成头文件、编译和链接，以生成可以烧录到目标板上的可执行文件。

图 4-1

*生成* *可执行文件*

这与 Linux 不同，在 Linux 中，内核是与在 Linux 平台上运行的应用程序分开构建的。在 Linux 中，应用程序运行在与 Linux 内核内存空间不同的虚拟内存空间中。它们是动态加载的，并通过系统调用访问内核（操作系统）资源。

Kconfig 文件包含所需配置选项（通常称为符号）的详细信息。Kconfig 文件还指定了符号之间的依赖关系，这有助于确定哪些配置是有效的。符号可以分组到层次结构中，从而形成层次化的菜单和子菜单结构。这使得开发图形化配置工具成为可能，这些工具比基于编辑大型文本文件的方法更易于使用。当处理项目 Kconfig 文件时，会生成一个头文件 `autoconf.h`。该文件包含可以在构建时测试的宏，用于“编译掉”未使用功能的代码。这种策略可以大大减小最终可执行文件的大小。

应用程序的初始配置是通过合并来自三个来源的配置设置构建的，即存储在 `boards/<architecture>/<BOARD>/<BOARD>_defconfig` 中的特定于 BOARD 的配置文件、以 `CONFIG_` 为前缀的 CMake 缓存条目，以及默认情况下在项目配置文件 `prj.conf` 中提供的应用程序配置设置。典型项目的 `prj.conf` 文件体积相对较小，也相对容易理解。



## 设备树与设备树配置

设备树的核心动机在于尽量减少针对那些大体相似但细节各异的设备和电路板所创建的独立项目数量。在设备树框架诞生之前的 Linux 早期时代，存在许多对应于各种 ARM 处理器`–`架构电路板的独立项目，这导致了项目激增，每个项目都需要单独维护。Zephyr 所支持的处理器和电路板数量使得设备树方法成为“天然之选”。在使用设备树时，有两种类型的设备树输入文件：设备树源文件（包含设备树本身）和设备树绑定文件（描述特定应用“正确”设备树的内容，包括数据类型）。

构建系统使用设备树源文件和绑定文件来生成一个 C 头文件，其内容可通过 Zephyr 的 `devicetree.h` API 在实际应用中使用。设备树覆盖文件可用于通过覆盖较大文件中的特定设置来修改较大的设备树文件。在本课程后续部分，我们将介绍设备树语法，以及如何创建合适的覆盖文件，以便在应用项目中添加 I2C 或 SPI 传感器。

## Kconfig 与设备树使用启发式规则

项目特定的配置细节可能涉及同时提供 Kconfig 文件和设备树文件，这些文件可以与其他 Kconfig 和设备树文件合并。通过项目 Kconfig 文件提供的信息与项目设备树文件提供的信息之间，可能存在一定程度的重叠。

作为经验法则，设备树应用于描述硬件及其启动时配置，例如电路板上的外设、启动时时钟频率、中断线等；而 Kconfig 应用于配置要构建到最终镜像中的软件支持，例如是否添加网络支持、应用需要哪些驱动程序等。在本课程的示例中，将描述 Kconfig 和设备树文件的内容，而无需深入探讨 Kconfig 和设备树语法的全部细节。

## Zephyr 中的多线程

Zephyr 提供的一项关键服务是多线程。小型 32 位 SoC 设备，如 ARM Cortex M 处理器或 RISC-V32 设备，没有 MMU（内存管理单元），并且在使用此类设备构建的应用中不使用虚拟化。许多使用的处理器将包含 MPU（内存保护单元），可用于隔离线程，Zephyr 旨在适配具有 MPU 的设备。MPU 可用于防止线程访问可能包含特权数据和代码的某些内存区域。在出于安全原因需要将某些代码片段与其他代码隔离的情况下，这一点可能很重要。例如，ARM Cortex M33 处理器中的 MPU 使得可信执行环境成为可能。

在讨论操作系统时，关于任务和线程以及任务与线程之间的区别有很多讨论。在 Linux 中，正在运行的进程被称为任务，并且由 Linux 内核进行调度。Linux 任务在其自己的虚拟内存空间中运行。Linux 中的线程共享相同的虚拟内存空间，但从调度角度来看，它们作为任务被调度。

另一方面，在 Microsoft Windows 中，当创建一个任务时，也会创建一个线程（主线程），然后该线程可以生成其他线程。在这里，任务可以被视为资源的持有者，而线程是被调度的工作单元。在 FreeRTOS 中，“线程”和“任务”这两个术语可以互换使用。“每个任务在其自己的上下文中执行，与系统内或 RTOS 调度器本身的其他任务没有偶然的依赖关系。应用中在任何时间点只能有一个任务在执行，实时 RTOS 调度器负责决定应该是哪个任务。”

FreeRTOS 谈论任务的地方，Zephyr RTOS 谈论线程。Zephyr 线程是 Zephyr 中的调度单元。在 Zephyr 中，线程是用于应用处理的内核对象。应用可以定义任意数量的线程（前提是有足够的 RAM），每个线程在生成时都会被分配一个唯一的线程 ID，可用于引用该线程。从应用的角度来看，Zephyr 线程可以被视为应用中执行某些特定功能（履行某些特定职责）的“半独立”部分 [2]。

线程将具有许多属性，例如栈区域、线程控制块、入口点函数和线程调度优先级。栈区域是用于线程栈的内存区域。栈区域的大小可以根据线程的实际处理需求进行配置，Zephyr 提供了用于创建和使用栈内存区域的宏。线程控制块用于内核私有地记录线程的元数据，并作为 `k_thread` 类型的实例实现。入口点函数是线程启动时调用的函数，最多可以接受三个参数值传递给该函数。线程的调度优先级与线程调度以及 CPU 时间分配给该线程有关。

线程还将具有一组线程选项，这些选项在某些特定情况下会影响线程处理。这些选项包括指定线程启动前等待时间的启动延迟，以及执行模式。执行模式可以是监管者模式或用户模式。默认情况下，线程在监管者模式下运行，该模式允许访问特权 CPU 指令、整个内存地址空间和外设。

用户模式线程的权限集有所减少，具体取决于 `CONFIG_USERSPACE` 选项，并且必须进行适当的系统调用才能访问在更高监管者权限级别运行的服务。



Zephyr 用户模式的详细信息在 Zephyr 文档 [1] 中有一定篇幅的描述。在开发网络应用时，Zephyr 对用户模式的支持至关重要。这在物联网和工业物联网环境中尤其重要，因为安全是实施和设计过程中的重要组成部分。以下场景说明了让应用程序运行用户模式线程的推荐做法：

*   防止无意的编程错误，即具有系统级权限的线程可能破坏系统并导致其故障
*   对复杂的数据解析器（如解释器、网络协议和文件系统）进行沙箱隔离，以便内核或其他线程不会受到恶意代码或数据的危害
*   实现由多个逻辑“应用程序”组成的设计，每个应用程序都有自己的线程组和私有数据结构，并具有隔离性，以便在某个线程崩溃或以某种方式受损时，系统仍能继续运行

Zephyr 线程的各种线程状态，以及这些状态之间的转换，在下面的状态图中进行了概述（见图 4-2）。

![](img/600499_1_En_4_Fig2_HTML.jpg)

一个进程不同状态的流程图包括：新建、就绪、运行、等待、挂起和终止。它通过启动、挂起、恢复、中断、调度和中止操作来说明这些状态之间的转换。

图 4-2

*Zephyr RTOS* *线程状态*

Zephyr 框架中线程的上下文如图 4-3 所示。

![](img/600499_1_En_4_Fig3_HTML.jpg)

一个使用 Kconfig 和 CMake 文件构建的系统的分层架构。它包括带有显示和传感器的应用服务、带有系统日志、文件系统、驱动程序和网络的操作系统服务，以及带有线程、中断、调度和电源管理的内核。

图 4-3

*Zephyr 线程运行的上下文*

本质上，线程的生命周期涉及以下线程生命周期事件：线程创建、线程终止、线程中止和线程挂起。

线程必须先创建并初始化，然后才能使用。每个线程都有自己的栈缓冲区，在创建线程之前必须为其分配内存。分配的内存可能还有一部分保留给内存管理结构。例如，如果启用了基于防护的栈溢出检测，则会有一个小的写保护内存管理区域，紧邻栈缓冲区之前，其目的是捕获溢出。如果启用了用户空间，则必须保留一个单独的固定大小的权限提升栈，作为处理系统调用的私有内核栈。此外，如果启用了用户空间，线程的栈缓冲区必须适当调整大小并对齐，以便可以精确地编程内存保护区域。对齐约束可能取决于处理器架构。例如，某些 MPU 要求其区域的大小为 2 的幂，并与 MPU 大小对齐。其结果是，可移植代码不能简单地将任意字符缓冲区传递给线程创建函数 `k_thread_create()`。Zephyr 提供了用于实例化（定义）栈的宏：`K_KERNEL_STACK_DEFINE` 用于内核权限级栈，`K_THREAD_STACK_DEFINE` 用于用户空间线程栈。创建线程时，内核会初始化线程控制块和栈内存的一端。线程栈的其余部分通常保持未初始化状态。`K_THREAD_STACK_SIZEOF()` 返回使用 `K_THREAD_STACK` 定义的栈对象的大小，`K_KERNEL_STACK_SIZEOF()` 返回使用 `K_KERNEL_STACK` 定义的栈对象的大小。

可以指定启动时间延迟。如果线程要立即开始执行，则传递参数 `K_NO_WAIT`；如果线程启动时处于挂起状态并且必须显式启动，则传递 `K_FOREVER`。可以通过发出取消请求来在线程开始执行之前取消延迟启动；但是，成功取消延迟启动的线程必须显式地重新生成才能使用。

以下代码片段展示了如何在运行时创建线程。在此片段中，创建的线程立即启动：

```
#define MY_STACK_SIZE 500
#define MY_PRIORITY 5
extern void my_entry_point(void *, void *, void *);
K_THREAD_STACK_DEFINE(my_stack_area, MY_STACK_SIZE);
struct k_thread my_thread_data;
k_tid_t my_tid = k_thread_create(&my_thread_data, my_stack_area,
K_THREAD_STACK_SIZEOF(my_stack_area), my_entry_point,
NULL, NULL, NULL, MY_PRIORITY, 0, K_NO_WAIT);
```

可以通过调用 `K_THREAD_DEFINE` 宏在编译时声明线程。

此宏会自动定义栈区域、控制块和线程 ID 变量。

以下代码片段与之前显示的代码片段具有相同的效果：

```
#define MY_STACK_SIZE 500
#define MY_PRIORITY 5
extern void my_entry_point(void *, void *, void *);
K_THREAD_DEFINE(my_tid, MY_STACK_SIZE,
my_entry_point, NULL, NULL, NULL,
MY_PRIORITY, 0, 0);
```

如果未启用 `CONFIG_USERSPACE`，则 `K_THREAD_STACK` 宏和 `K_KERNEL_STACK` 宏将具有完全相同的效果，因为在这种情况下，线程之间在权限级别上没有区别。在未启用用户空间的上下文中，每个线程都可以访问所有资源。

## Zephyr 内核模式与用户模式线程

权限级别和处理器模式是一个复杂的话题，完全理解它需要深入探究特定处理器的指令集、寄存器集和架构。在实践中，应用程序开发人员可以在更高的抽象级别上工作，并考虑各种线程（包括内核系统线程和正在运行的应用程序的应用程序线程）的权限和许可，以及特权线程可以“自我降级”的各种 API 方法，以及权限较低的线程可以用来向权限较高的线程请求某种服务的 API 机制（见图 4-4）。

![](img/600499_1_En_4_Fig4_HTML.jpg)

一个系统中权限级别状态转换的流程图。它包括一个特权级别状态线程、一个非特权级别状态线程和一个异常处理程序特权级别状态。

图 4-4

*特权级与非特权级之间的转换* *以及异常处理*

在 Linux 中，内核空间和用户空间之间有明确的分离。在 Zephyr 中，这种区别并不那么明确。例如，可以让所有线程（包括内核线程和用户应用程序线程）在内核线程相同的权限级别上运行。另一方面，如果启用了 `CONFIG_USERSPACE`，则可以让线程在内核权限级别或用户空间权限级别上运行。用户空间线程在可以直接访问哪些资源方面受到限制。

## 关于 Zephyr 通用特性（涉及权限模式、栈保护与分离、用户模式线程和内存域）的概述



## 特权模式

默认情况下，Zephyr 运行在一种称为内核模式的单一特权模式下，该模式即操作系统内核本身的特权级别。对于未配置为支持非特权模式的硬件平台，应用程序线程将与内核运行在相同的特权级别。这里的风险在于，“恶意线程”可能会破坏其他应用程序线程，甚至破坏内核本身。

如果架构支持具有较低特权的其他模式，并且 Zephyr 已配置为能够在较低特权级别运行线程，那么线程可以与内核隔离，并与其他线程隔离。

Zephyr 可以在具有堆栈保护功能的系统上支持硬件堆栈保护。当启用堆栈保护时，系统在监管者模式下运行时会检测到堆栈缓冲区溢出，这将在内核堆栈缓冲区溢出时捕获问题。然而，单个堆栈帧的溢出不会被检测到。但是，Zephyr 可以支持编译器选项功能，为单个帧启用堆栈金丝雀。除了堆栈溢出保护之外，Zephyr 还可以配置为实现与内核堆栈分离的每线程堆栈。当这与具有内存保护单元（MPU）的系统中的内存保护相结合时，结果使得基于 MPU 的用户空间成为可能。在这种配置下，非特权用户线程只能访问其所需的内存区域，而不能访问其他区域。

接下来是对在 RTOS 中使用 MPU 的基本描述。它基于 Jean Labrosse 在嵌入式计算 [3] 中发表的关于该主题的叙述，以及一篇关于改造 Zephyr 内存保护的 LinuxCon 论文 [4]。

ARM Cortex M0+ 和 M4 处理器最多可以有一个 MPU。

如果实现了 TrustZone 安全扩展，Cortex-M23 和 Cortex-M33 最多可以有两个 MPU，一个用于安全软件，一个用于非安全软件。使用 TrustZone 是一个高级主题，本书将不涉及。

有效使用内存保护对于设计和实现具有高安全性要求的应用程序至关重要，一旦理解了基本概念，可以进一步研究细节，从 Zephyr RTOS 源代码树中提供的示例开始，然后研究源代码，再逐步学习 Zephyr 对使用 TrustZone 的支持。

## Zephyr RTOS 应用程序需要防范的安全模型和威胁

假设如下：

*   用户线程是不可信的，需要与内核以及彼此之间隔离。

*   内核线程和内核代码是可信的，并且可以访问所有资源。

*   有缺陷或恶意的用户线程不得：
    *   泄露或修改另一个线程的私有数据，除非被特别授予了这样做的权限。
    *   通过使用 Zephyr RTOS 提供的线程通信 API（管道、信号量等）干扰或控制另一个线程。

内核资源/内核对象属于以下数据类别之一：

*   核心内核对象，例如信号量、线程、管道等。
*   线程堆栈，它是一个 `z_thread_stack_elements` 数组，并使用 `K_THREAD_STACK_DEFINE()` 声明。
*   设备驱动实例（`const struct device`），它属于给定子系统集合中的一个。

从用户模式的角度来看，Zephyr 提供了机制来控制对内核对象和设备驱动的访问，既可以在每个对象的基础上，也可以在每线程的基础上，以及用于访问在特权级别运行的服务的系统调用。在进行系统调用时，首先会验证传递的参数。Zephyr 还具有用于在具有 MMU 的系统中管理用户模式对内存访问的 API，以便线程无法访问其他线程的私有数据，除非它们拥有必要的权限。

默认情况下，用户线程只有读/写自己堆栈内存和应用程序内存的权限，以及对程序文本和 ROM 的只读/执行访问权限。用户线程需要拥有相应的设备驱动。权限可以通过从父线程继承或由具有权限的线程授予来获得。

内核对象可以跟踪哪些用户线程可以访问它。

内核线程可以访问所有对象；但是，仍然需要跟踪权限，以处理诸如线程降级到用户模式或创建启用了对象权限继承的用户线程等情况。

为了访问内核对象，Zephyr 使用了一个内核对象的哈希表。这个哈希映射是通过处理最初构建的 `.elf` 文件来生成最终的 `.elf` 可执行文件而生成的。这是创建 Zephyr 应用程序涉及运行 Python 脚本生成文件的情况的一个例子。其他例子包括用于处理 Kconfig 文件和设备树文件的 Python 脚本。深入探究 Zephyr 的工作原理是一个复杂的主题，需要很好地理解这些各种 Python 脚本的作用。对于大多数实际应用程序开发而言，这种“深层知识”并非必需。

对于合适的架构，Zephyr 可以提供内存域 API，该 API 可用于授予用户线程访问额外内存块的权限。处理 MPU 分区的复杂性是一个高级主题，需要理解链接器脚本及其生成方式，本书将不涉及。然而，由于安全性是开发连接设备的一个重要方面，因此在设计、编码和测试中需要认真对待。

## ARM Cortex M 内存保护单元（MPU）：概述

内存保护单元提供了内存管理单元（MMU）所能提供的功能的一个子集。MMU 和 MPU 之间的区别在于，MMU 提供虚拟内存支持，而 MPU 仅提供物理内存保护。MMU 用于实现虚拟内存系统，其工作原理是将物理内存分割成小的（例如 4 KB）页面，然后将这些页面映射到运行在诸如 Linux 等操作系统上的任务的虚拟地址空间中。虚拟内存使操作系统能够制造一个进程拥有大量地址空间的假象，并且还能防止一个进程破坏另一个进程的“虚拟”内存。MPU 则更为有限，它仅提供一种方式来指定给定进程/线程可以访问哪些内存区域，并且可以定义的内存区域数量相对较少。MMU 的规模和复杂性使其不适合用于内存受限的相对较小的嵌入式系统。对于此类资源受限的系统，MPU 可以提供增强应用程序安全性的机制。

MPU 只能由在特权级别运行的代码进行配置。区域通过指定其起始地址和大小来定义。当尝试进行违反权限的内存访问时，会生成一个故障。关键设置（标志）如下：

*   AP（访问权限）`–` 指定访问是否需要特权级别。
*   XN（禁止执行）`–` 指定不能获取和执行指令。
*   TEX（类型扩展）`–` 指定内存类型。

当发生线程上下文切换时，操作系统（在特权级别运行）会根据需要重新编程 MPU。



## 用户系统调用

Zephyr 提供了一组系统调用 API，用户模式线程可使用这些 API 调用内核服务、在调用时传递参数，并从服务中获取返回值。这类似于在 Linux 用户应用程序中使用系统调用来访问文件系统、输入设备和网络设备等内核服务。不过，具体细节并非完全相同。后续章节将探讨一个使用此类系统调用的示例。虽然并非完全直接，但设计和实现新的自定义 Zephyr 系统调用是可行的。

## Zephyr RTOS 线程优先级

尽管线程优先级在抢占式多任务操作系统中概念相似，但 API 和实现细节确实有所不同。在开发 Zephyr 应用程序时，熟悉线程优先级的定义和处理方式非常重要。

线程优先级是一个整数值，可以为负数或非负数。数值上较低的优先级优先于数值较高的优先级；例如，调度器会将优先级为 4 的线程 A 视为优先级高于优先级为 7 的线程 B。类似地，优先级为 -2 的线程 C 的优先级将高于线程 A 和线程 B。

此外，Zephyr 调度器根据线程优先级区分两类线程。协作线程具有负优先级值，一旦成为当前线程，协作线程将保持为当前线程，直到它执行某些使其变为非就绪状态的操作。可抢占线程具有非负优先级值。

一旦成为当前线程，如果协作线程或具有更高或相等优先级的可抢占线程变为就绪状态，可抢占线程可能随时被取代。

线程的初始优先级值可以在线程启动后稍后向上或向下更改。这意味着，通过更改线程的优先级，可抢占线程可以变为协作线程，反之亦然。是否在应用程序中使用协作多线程是一个设计决策。

Zephyr 文档建议将协作线程用于设备驱动程序和其他性能关键型工作，并且还建议使用协作线程来实现互斥，而无需使用内核对象（例如互斥锁）。可抢占线程可用于使时间敏感处理优先于时间不敏感处理 [5]。

Zephyr 内核支持几乎无限数量的线程优先级级别。可以通过配置选项 `CONFIG_NUM_COOP_PRIORITIES` 和 `CONFIG_NUM_PREEMPT_PRIORITIES` 对优先级级别设置限制，这两个选项指定了每类线程的优先级级别数量。设置了这些限制后，可用的优先级范围将是：协作线程为 (-CONFIG_NUM_COOP_PRIORITIES) 到 -1，可抢占线程为 0 到 (CONFIG_NUM_PREEMPT_PRIORITIES - 1)，如图 4-5 所示。

![](img/600499_1_En_4_Fig5_HTML.jpg)

线程优先级的时间线，区分了协作线程和可抢占线程。它说明了在协作和可抢占上下文中空闲线程的优先级级别。

图 4-5

*Zephyr 协作线程和抢占式线程的优先级范围*

Zephyr 线程可能具有与之关联的各种选项，其中一些选项可能特定于处理器架构。线程选项本质上是与特殊线程处理要求相对应的位域，并在线程生成时指定。

不需要任何线程选项的线程的选项值为零，而一个线程可以通过按位或运算所需选项位来拥有多个选项。一个特别重要的选项是 `K_ESSENTIAL`，它将线程标记为关键线程。Zephyr 将把关键线程的终止或中止视为致命系统错误。

`K_FP_REGS` 选项用于指示线程使用 CPU 的浮点寄存器。如果设置了此选项，内核将在调度该线程时采取额外步骤来保存和恢复浮点寄存器的内容，这与默认行为相反，默认情况下内核在调度线程时不会尝试保存和恢复浮点寄存器的内容。当启用 `CONFIG_USERSPACE` 时使用的 `K_USER` 选项将导致创建一个权限降低的线程，即用户模式线程。此外，如果启用了 `CONFIG_USERSPACE`，`K_INHERIT_PERMS` 选项的效果是子线程将继承父线程拥有的所有内核对象权限，但父线程对象本身除外。

## 线程自定义数据

线程自定义数据是一个 32 位的自定义数据区域，只能由线程本身访问，应用程序可以将其用于任何目的。线程的默认自定义数据值为零。默认情况下，线程自定义数据支持是禁用的。通过配置选项 `CONFIG_THREAD_CUSTOM_DATA` 启用它。Zephyr API 分别提供了 `k_thread_custom_data_set()` 和 `k_thread_custom_data_get()` 函数来写入和读取线程自定义数据。一个线程只能访问其自身的自定义数据。通常，线程自定义数据用于允许例程访问线程特定信息，方法是将自定义数据用作指向线程拥有的数据结构的指针。

需要注意的是，ISR 无法使用自定义数据支持，因为它们在单个共享的内核中断处理上下文中运行。

## 权限降级

如果启用了 `CONFIG_USERSPACE`，在超级用户模式下运行的线程可以使用 `k_thread_user_mode_enter()` API 函数执行单向转换到用户模式。此单向操作将重置并清零线程的栈内存，并将该线程标记为非关键线程。

## 线程终止

线程可以通过从其入口点函数返回来终止自身。如果启用了 `CONFIG_USERSPACE`，中止线程还将额外将该线程及其栈对象标记为未初始化，以便它们可以被重用。

以下代码片段模式说明了涉及线程终止的典型场景：

```
void my_entry_point(int unused1, int unused2, int unused3) {
while (true) {
...
if () {
return; /* 线程从入口点函数中间终止 */
}
...
}
/* 线程在入口点函数末尾终止 */
}
```



## 系统线程

Zephyr RTOS 的启动过程与 FreeRTOS 等 RTOS 的启动过程不同。

FreeRTOS 应用程序的启动方式与非 RTOS 裸机应用程序相同。在 FreeRTOS 中，通过调用函数 `vTaskStartScheduler()` 来启动多任务处理，该函数通常在 `main()` 中调用。

另一方面，Zephyr 在启动时会生成两个线程：一个主线程和一个空闲线程。主线程执行内核初始化，然后调用应用程序的 `main()` 函数（如果已定义）。默认情况下，主线程使用配置的最高可抢占线程优先级（即 0）。如果内核未配置为支持可抢占线程，则主线程使用配置的最低协作线程优先级（即 -1）。

在 Zephyr RTOS 中，主线程在执行内核初始化或应用程序的 `main()` 函数时是一个关键线程。如果主线程中止，将引发致命系统错误。如果未定义 `main()`，或者 `main()` 执行后正常返回，则主线程正常终止，不会引发错误。

当系统没有其他工作要做时，空闲线程会执行。如果可能，空闲线程应激活板级的电源管理支持以节省电量。否则，空闲线程仅执行一个“空转”循环。只要系统在运行，空闲线程就始终存在，并且永远不会终止。空闲线程始终使用配置的最低线程优先级。如果这使其成为协作线程，则空闲线程会反复让出 CPU，以允许其他应用程序线程在需要时运行。空闲线程也是一个关键线程，如果它中止，将引发致命系统错误。内核初始化完成后，应用程序提供的 `main()` 函数开始执行。内核不会向该函数传递任何参数。换句话说，它没有 `argc` 和 `argv` 参数。

以下代码片段说明了 `main()` 的一个相当典型的实现模式。

```
void main(void) {
/* 初始化一个信号量 */
...
/* 注册一个给出信号量的 ISR */
...
/* 永远监控信号量 */
while (1) {
/* 等待 ISR 给出信号量 */
...
/* 执行现在需要的任何处理 */
...
}
}
```

## 基本多线程场景

在更复杂的嵌入式系统应用程序的设计和分析中，一个重要的方面是弄清楚如何将待完成的工作“划分”到多个线程，如何同步和交错线程执行，以及如何在线程之间交换信息。一个相关的问题是如何作为应用程序调优和故障排除的一部分，跟踪和分析应用程序线程的执行。

图 4-6 展示了一个胰岛素输注泵应用程序的可能设计，这是一个更高级的物联网医疗应用程序的很好例子。

![](img/600499_1_En_4_Fig6_HTML.jpg)

两个流程图展示了药物输送设备和用户控制设备的组件。它们包括 NFC 前端、传感器、MCU、电池充电器以及用于电源管理和通信的各种接口。

图 4-6

一个适合多线程设计的示例应用程序

该应用程序由两个组件组成：一个用于胰岛素输送，另一个是用户控制设备。该软件“有很多事情要做”，设计过程的一部分将涉及设计一个合适的多线程、中断处理和同步方案。

下一节将介绍基本的多线程和同步。在后面的章节中，将探讨涉及消息队列、邮箱和工作队列的示例。届时，您应该能够很好地开始探索和思考更复杂的实际应用程序设计。

## 简单多线程示例

这里研究的示例是 `zephyr/samples/basic/threads` 示例。

此示例涉及三个线程：一个线程以相对较低的频率闪烁一个 LED，第二个线程以较高的频率闪烁另一个不同的 LED，第三个线程使用 `printk()` 将消息发送到控制台。更详细地说，当任何一个 LED 闪烁线程切换其 LED 时，它也会将信息写入一个 FIFO 队列。写入的数据包括一个线程/LED 标识符，后跟该 LED 被切换的次数。第三个线程提取写入 fifo 的数据并将其发送到设备控制台。

在查看代码之前，有必要检查一下 `CMakeLists.txt` 和 `prj.conf` 文件。`prj.conf` 文件的内容如下：

```
CONFIG_PRINTK=y
CONFIG_HEAP_MEM_POOL_SIZE=256
CONFIG_ASSERT=y
CONFIG_GPIO=y
```

该文件指定应用程序应包含用于使用 `printk()` 和处理 `gpio` 外设的库。堆内存池的大小指定为 256 字节，并且启用了内核代码中 `__ASSERT()` 宏的使用。

`CMakeLists.txt` 文件的内容如下：

```
# SPDX-License-Identifier: Apache-2.0
cmake_minimum_required(VERSION 3.13.1)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(threads)
target_sources(app PRIVATE src/main.c)
```

该项目中只有一个应用程序源文件，即 `main.c`。

`main.c` 以必需的 `#include` 开头，以及一些用于栈大小值、线程优先级值、LED 别名的 `#define`，以及一个定义要发送到所用 `fifo` 的数据项的数据结构定义。

```
#include 
#include 
#include 
#include 
#include 
#include 
/* 每个线程使用的栈区大小 */
#define STACKSIZE 1024
/* 每个线程使用的调度优先级 */
#define PRIORITY 7
#define LED0_NODE DT_ALIAS(led0)
#define LED1_NODE DT_ALIAS(led1)
struct printk_data_t {
void *fifo_reserved; /* 第一个字保留给 fifo 使用 */
uint32_t led;
uint32_t cnt;
};
```



## Zephyr 中的 FIFO

Zephyr FIFO 是一种内核对象，它实现了一个（FIFO）队列，线程和 ISR 可以使用该队列来添加和移除任意大小的数据项。FIFO 的主要（典型）用途是以“先进先出”的方式异步传输任意大小的数据项。FIFO 队列实现为一个链表，初始化时为空。由于数据项的第一个字是指向队列中下一个项的指针，因此 FIFO 数据项必须按字边界对齐。FIFO 读取操作 `k_fifo_get()` 是一个阻塞操作，其阻塞行为由传递给 `k_fifo_get()` 的第二个参数定义。可能的阻塞行为包括：立即返回、阻塞一段指定时间以及永久阻塞。Zephyr FIFO API 包含函数/宏 `K_FIFO_DEFINE`、`k_fifo_init()`、`k_fifo_alloc_put()`、`k_fifo_put()`、`k_fifo_put_list()`、`k_fifo_put_slist()` 和 `k_fifo_get()`，这些都在 Zephyr 文档中有描述。

Zephyr 线程示例（zephyr/samples/basic/threads/）通过在 `main.c` 中包含以下宏调用来在编译时定义应用程序线程：

```
K_THREAD_DEFINE(blink0_id, STACKSIZE, blink0, NULL, NULL, NULL, PRIORITY, 0, 0);
K_THREAD_DEFINE(blink1_id, STACKSIZE, blink1, NULL, NULL, NULL, PRIORITY, 0, 0);
K_THREAD_DEFINE(uart_out_id, STACKSIZE, uart_out, NULL, NULL, NULL, PRIORITY, 0, 0);
```

所有线程具有相同的优先级，并且 `main.c` 不包含 `main()` 函数。

LED 闪烁函数 `blink0` 和 `blink1` 使用了一个 LED 闪烁辅助函数 `blink()`，其定义如下：

```
void blink(const struct led *led, uint32_t sleep_ms, uint32_t id) {
const struct device *gpio_dev;
int cnt = 0;
int ret;
gpio_dev = device_get_binding(led->gpio_dev_name);
if (gpio_dev == NULL) {
printk("Error: didn't find %s device\n",
led->gpio_dev_name);
return;
}
ret = gpio_pin_configure(gpio_dev, led->gpio_pin, led->gpio_flags);
if (ret != 0) {
printk("Error %d: failed to configure pin %d '%s'\n",
ret, led->gpio_pin, led->gpio_pin_name);
return;
}
while (1) {
gpio_pin_set(gpio_dev, led->gpio_pin, cnt % 2);
struct printk_data_t tx_data = { .led = id, .cnt = cnt };
size_t size = sizeof(struct printk_data_t);
char *mem_ptr = k_malloc(size);
__ASSERT_NO_MSG(mem_ptr != 0);
memcpy(mem_ptr, &tx_data, size);
k_fifo_put(&printk_fifo, mem_ptr);
k_msleep(sleep_ms);
cnt++;
}
}
```

线程入口函数 `blink0` 和 `blink1` 初始化一个包含其将要闪烁的 LED 信息的局部变量，然后调用 `blink()` 辅助函数。每个线程将独立于另一个线程使用相同的辅助函数代码，因为每个线程都有自己的堆栈。

与 LED 关联的数据结构以及 `blink0` 的代码片段如下所示。`blink1` 与 `blink0` 非常相似。

```
struct led {
const char *gpio_dev_name;
const char *gpio_pin_name;
unsigned int gpio_pin;
unsigned int gpio_flags;
};
void blink0(void) {
const struct led led0 = { #if DT_NODE_HAS_STATUS(LED0_NODE, okay)
.gpio_dev_name = DT_GPIO_LABEL(LED0_NODE, gpios),
.gpio_pin_name = DT_LABEL(LED0_NODE),
.gpio_pin = DT_GPIO_PIN(LED0_NODE, gpios),
.gpio_flags = GPIO_OUTPUT | DT_GPIO_FLAGS(LED0_NODE, gpios),
};
blink(&led0, 100, 0);
}
```

该示例使用一个 fifo 将数据发送到 fifo 对象。`uart_out` 线程会阻塞，直到应用程序的全局 fifo 中有待发送的数据可用。FIFO 实例通过以下宏调用创建为全局变量：

```
K_FIFO_DEFINE(printk_fifo);
```

UART 线程入口函数的实现如下：

```
void uart_out(void) {
while (1) {
struct printk_data_t *rx_data =
k_fifo_get(&printk_fifo,  K_FOREVER);
printk("Toggled led%d; counter=%d\n",
rx_data->led, rx_data->cnt);
k_free(rx_data);
}
}
```

需要注意的重要事项是：无限循环中的调用 `k_fifo_get(&printk_fifo, K_FOREVER)` 是一个阻塞调用，并且每个闪烁线程在切换其 LED 之间，通过使用 `k_msleep(sleep_ms);` 将自身挂起所需的时间。

要发送的消息使用 `memcpy` 复制到动态分配的、大小正确的内存块中，并且指向该内存块的指针被放入 fifo 中，如相关代码片段所示。

```
char *mem_ptr = k_malloc(size);
__ASSERT_NO_MSG(mem_ptr != 0);
memcpy(mem_ptr, &tx_data, size);
k_fifo_put(&printk_fifo, mem_ptr);
```

消息发送后，通过调用 `k_free(rx_data)` 释放动态分配的内存块。

此示例可以在 Zephyr 支持的各种开发板上运行。对于只有一个 LED 的开发板，可能需要使用某种面包板“连接”第二个 LED。此示例也可以在 Renode 中运行，使用针对 Renode 支持的开发板的应用程序。

从本次代码走读中学到的一个重要经验是，实现多线程应用程序并研究此类应用程序的示例，需要仔细关注所使用的各种 API 及其有状态行为。代码中的注释和 Zephyr 文档中的描述都很简短，并未深入涵盖所有细节。要理解并从各种 Zephyr 示例中获得最大收益，需要以示例代码为起点，然后思考可能对其进行扩展和修改的各种方式。

与此示例相关的问题包括：如果线程和 UART 的优先级都不同会怎样？如果其中一个 LED 的闪烁频率非常快会怎样？通过更优雅地处理 `k_malloc()` 失败，能否使代码更健壮？



## 使用信号量和休眠同步线程

根据特定需求集交错执行应用程序线程的工作是一种常见需求。

对于相对简单的应用程序，通常无需太多努力就能找到一个或多个解决方案。

对于更复杂的系统，尤其是涉及分布式系统的应用程序，挑战要大得多。本节描述的模式/场景是几种潜在有用的“构建块”模式之一。

此场景演示了内核调度、通信和定时 API 的实际应用。

在此示例中，两个线程（A 和 B）轮流在控制台打印问候消息。线程交错展示了如何使用休眠请求和二进制信号量来控制消息生成的顺序和速率。

图 4-7 说明了所使用的策略，该策略涉及一个线程阻塞在信号量上，该信号量由另一个线程在其完成轮次后释放。

![](img/600499_1_En_4_Fig7_HTML.jpg)

线程间带有信号量操作的时序图。它说明了线程如何获取和释放信号量，以及诸如 sem-take、sem-give 和阻塞状态等操作。

图 4-7

*交错与同步线程*

尽管所描述的示例是针对在单核处理器上运行的应用程序，但它可以推广到在多核处理器上运行的应用程序。

实现的核心是一个 `helloLoop()` 函数，它接受三个参数，即要发送到控制台的字符串/消息、与当前线程关联的信号量以及与另一个线程关联的信号量。这两个线程各自运行所示的代码，将通过相互依赖地调用 `k_sem_take()` 和 `k_sem_give()` 来实现线程的“交错”。

```
#include 
#include /* 每个线程使用的栈区大小 */
#define STACKSIZE 1024
#define PRIORITY 7
#define SLEEPTIME 500
void helloLoop (const char *my_name, struct k_sem *my_sem,
struct k_sem *other_sem) {
const char *tname;
uint8_t cpu;
struct k_thread *current_thread;
while (true) {
k_sem_take(my_sem, K_FOREVER);
current_thread = k_current_get();
tname = k_thread_name_get(current_thread);
cpu = 0;
if (tname == NULL) {
printk("%s: Hello World from cpu %d on %s!\n",
my_name, cpu, CONFIG_BOARD);
} else {
printk("%s: Hello World from cpu %d on %s!\n",
tname, cpu, CONFIG_BOARD);
}
k_busy_wait(100000);
k_sem_give(other_sem);
k_msleep(SLEEPTIME);
}
}
```

线程 A 和线程 B 在函数 `main()` 中被实例化并启动，而线程入口点函数、信号量和线程栈则在 `main()` 定义之前定义。

如果代码要按预期运行，正确初始化每个信号量的初始状态至关重要。

```
K_SEM_DEFINE(threadA_sem, 1, 1);      /* 二进制信号量初始状态为“可用” */
K_SEM_DEFINE(threadB_sem, 0, 1);      /* 二进制信号量初始状态为“不可用” */
void threadB (void *dummy1, void *dummy2, void *dummy3) {
ARG_UNUSED(dummy1);
ARG_UNUSED(dummy2);
ARG_UNUSED(dummy3);
/* 调用例程与 threadA 交替发送 hello 消息 */
helloLoop(__func__, &threadB_sem, &threadA_sem);
}
K_THREAD_STACK_DEFINE(threadA_stack_area, STACKSIZE);
static struct k_thread threadA_data;
K_THREAD_STACK_DEFINE(threadB_stack_area, STACKSIZE);
static struct k_thread threadB_data;
void threadA(void *dummy1, void *dummy2, void *dummy3) {
ARG_UNUSED(dummy1);
ARG_UNUSED(dummy2);
ARG_UNUSED(dummy3);
/* 调用例程与 threadB 交替发送 hello 消息 */
helloLoop(__func__, &threadA_sem, &threadB_sem);
}
void main(void) {
k_thread_create(&threadA_data, threadA_stack_area,
K_THREAD_STACK_SIZEOF(threadA_stack_area),
threadA, NULL, NULL, NULL,
PRIORITY, 0, K_FOREVER);
k_thread_name_set(&threadA_data, "thread_a");
k_thread_create(&threadB_data, threadB_stack_area,
K_THREAD_STACK_SIZEOF(threadB_stack_area),
threadB, NULL, NULL, NULL,
PRIORITY, 0, K_FOREVER);
k_thread_name_set(&threadB_data, "thread_b");
k_thread_start(&threadA_data);
k_thread_start(&threadB_data);
}
```

注意

`ARG_UNUSED` 是一个宏，用于抑制编译器警告，定义如下：

```
#define ARG_UNUSED(x) (void)(x)
```

当应用程序在选定的目标板（本例中为 nRF52840 DK 板）上构建并运行时，发送到控制台的输出将类似于以下内容：

```
*** Booting Zephyr OS build v2.7.99-ncs1-1  ***
thread_a: Hello World from cpu 0 on nrf52840dk_nrf52840!
thread_b: Hello World from cpu 0 on nrf52840dk_nrf52840!
thread_a: Hello World from cpu 0 on nrf52840dk_nrf52840!
thread_b: Hello World from cpu 0 on nrf52840dk_nrf52840!
thread_a: Hello World from cpu 0 on nrf52840dk_nrf52840!
thread_b: Hello World from cpu 0 on nrf52840dk_nrf52840!
thread_a: Hello World from cpu 0 on nrf52840dk_nrf52840!
thread_b: Hello World from cpu 0 on nrf52840dk_nrf52840!
thread_a: Hello World from cpu 0 on nrf52840dk_nrf52840!
thread_b: Hello World from cpu 0 on nrf52840dk_nrf52840!
```

在其他一些目标上运行此示例，或作为 Renode 仿真，或作为 QEMU 模拟，应显示类似的行为。在不同目标上构建和运行应用程序是感受构建 Zephyr 应用程序“可移植性”方面的好方法。

将应用程序扩展到两个以上的线程可能会暴露出各种时序和性能问题。前面显示的示例可以推广，以说明使用两个以上线程和更复杂的协调模式。



## 使用条件变量进行信号通知

本场景中实现的模式/示例涉及两个线程轮流递增计数器，以及一个监视计数值的第三个线程。计数器递增代码被封装在基于互斥锁的临界区内，这样线程在计数器处理代码执行过程中不会被其他线程抢占。在计数器递增的临界区内，当计数器值达到预定义的 `COUNT_LIMIT` 时，会发出条件变量信号，而计数监视线程正在等待该信号。在该示例中，使用 `k_thread_join()` 通过线程连接操作来同步三个线程的终止。

计数器递增函数的实现如下所示：

```
void inc_count(void *p1, void *p2, void *p3) {
int i;
long my_id = (long) p1;
for (i = 0; i < TCOUNT; i++) {
k_mutex_lock(&count_mutex, K_FOREVER);
count++;
/* 检查 count 的值，并在达到条件时向等待线程发送信号。
* 注意，这是在互斥锁锁定状态下进行的。 */
if (count == COUNT_LIMIT) {
printk("%s: thread %ld, count = %d  Threshold reached.",
__func__, my_id, count);
k_condvar_signal(&count_threshold_cv);
printk("Just sent signal.\n");
}
printk("%s: thread %ld, count = %d, unlocking mutex\n",
__func__, my_id, count);
k_mutex_unlock(&count_mutex);
k_sleep(K_MSEC(500)); /* 休眠以便 */
/* 线程可以在互斥锁上交替执行 */
}
}
```

计数器监视函数的实现方式如下：

```
void watch_count(void *p1, void *p2, void *p3) {
long my_id = (long)p1;
printk("Starting %s: thread %ld\n", __func__, my_id);
k_mutex_lock(&count_mutex, K_FOREVER);
while (count < COUNT_LIMIT) {
printk("%s: thread %ld Count= %d. Going into wait...\n",
__func__, my_id, count);
k_condvar_wait(&count_threshold_cv, &count_mutex, K_FOREVER);
printk("%s: thread %ld Condition signal received. Count= %d\n",
__func__, my_id, count);
}
printk("%s: thread %ld Updating the value of count...\n",  __func__, my_id);
count += 125;
printk("%s: thread %ld count now = %d.\n", __func__, my_id, count);
printk("%s: thread %ld Unlocking mutex.\n", __func__, my_id);
k_mutex_unlock(&count_mutex);
}
```

阅读这段代码时需要注意的重要一点是，一个线程会阻塞，直到另一个线程发出它所等待的条件信号。然而，要理解这段代码，必须意识到一个事实：当线程被阻塞时，临界区的互斥锁会被释放，然后在线程被唤醒且函数调用返回之前重新获取。

有趣的是，该示例使用了一个（全局的）线程结构数组来管理一组线程。该数组在 `main.c` 的开头设置，同时通过宏调用来创建所需的互斥锁和条件变量，并处理栈内存的分配。

```
#include 
#include 
#include 
#define NUM_THREADS 3
#define TCOUNT 10
#define COUNT_LIMIT 12
static int count;
K_MUTEX_DEFINE(count_mutex);
K_CONDVAR_DEFINE(count_threshold_cv);
#define STACK_SIZE (1024)
K_THREAD_STACK_ARRAY_DEFINE(tstacks, NUM_THREADS, STACK_SIZE);
static struct k_thread t[NUM_THREADS];
```

线程在函数 `main()` 中创建并启动，其代码如下所示：

```
void main(void) {
long t1 = 1, t2 = 2, t3 = 3;
int i;
count = 0;
k_thread_create(&t[0], tstacks[0], STACK_SIZE, watch_count,
INT_TO_POINTER(t1), NULL, NULL, K_PRIO_PREEMPT(10),
0, K_NO_WAIT);
k_thread_create(&t[1], tstacks[1], STACK_SIZE, inc_count,
INT_TO_POINTER(t2), NULL, NULL, K_PRIO_PREEMPT(10),
0, K_NO_WAIT);
k_thread_create(&t[2], tstacks[2], STACK_SIZE, inc_count,
INT_TO_POINTER(t3), NULL, NULL, K_PRIO_PREEMPT(10),
0, K_NO_WAIT);
/* 等待所有线程完成 */
for (i = 0; i < NUM_THREADS; i++) {
k_thread_join(&t[i], K_FOREVER);
}
printk("Main(): Waited and joined with %d threads."
"Final value of count = %d. Done.\n", NUM_THREADS, count);
}
```

阅读上述代码片段时，请注意 `INT_TO_POINTER (x)` 宏的使用。它用于将 `x`（一个有符号整数）转换为 `void*` 指针。

构建并运行此应用程序时，将产生类似如下的输出：

```
*** Booting Zephyr OS build v2.7.0-rc2-7-g0d538447144c  ***
Starting watch_count: thread 1
watch_count: thread 1 Count= 0\. Going into wait...
inc_count: thread 2, count = 1, unlocking mutex
inc_count: thread 3, count = 2, unlocking mutex
inc_count: thread 2, count = 3, unlocking mutex
inc_count: thread 3, count = 4, unlocking mutex
inc_count: thread 2, count = 5, unlocking mutex
inc_count: thread 3, count = 6, unlocking mutex
inc_count: thread 2, count = 7, unlocking mutex
inc_count: thread 3, count = 8, unlocking mutex
inc_count: thread 2, count = 9, unlocking mutex
inc_count: thread 3, count = 10, unlocking mutex
inc_count: thread 2, count = 11, unlocking mutex
inc_count: thread 3, count = 12  Threshold reached.Just sent signal.
inc_count: thread 3, count = 12, unlocking mutex
watch_count: thread 1 Condition signal received. Count= 12
watch_count: thread 1 Updating the value of count...
watch_count: thread 1 count now = 137.
watch_count: thread 1 Unlocking mutex.
inc_count: thread 2, count = 138, unlocking mutex
inc_count: thread 3, count = 139, unlocking mutex
inc_count: thread 2, count = 140, unlocking mutex
inc_count: thread 3, count = 141, unlocking mutex
inc_count: thread 2, count = 142, unlocking mutex
inc_count: thread 3, count = 143, unlocking mutex
inc_count: thread 2, count = 144, unlocking mutex
inc_count: thread 3, count = 145, unlocking mutex
Main(): Waited and joined with 3 threads. Final value of count = 145\. Done.
```

该程序可以在一个或多个目标板上运行，也可以在使用了 `Renode` 的模拟板上运行，还可以作为 QEMU 仿真运行。



## 哲学家就餐问题

这是一个经典问题，因其在“计算机科学界”的盛名而被收录于此。它最初由艾兹格·迪杰斯特拉（Edsger Dijkstra）于 1965 年提出[7]，作为一道学生考试习题，以计算机竞争访问磁带驱动器外设的场景呈现。后来，托尼·霍尔（Tony Hoare）将其重新表述为现在这个形式。

问题描述如下（见图 4-8）：

![](img/600499_1_En_4_Fig8_HTML.jpg)

五位哲学家的示意图。他们围坐在一张放着意大利面的桌子旁，这代表了哲学家就餐问题。每位哲学家面前都有一把叉子和一盘意大利面。

图 4-8

哲学家就餐问题

五位沉默的哲学家围坐在一张圆桌旁，桌上放着几碗意大利面。

每对相邻的哲学家之间都放着一把叉子。

每位哲学家必须交替进行思考和就餐。

然而，哲学家只有在同时拥有左右两把叉子时才能吃意大利面。

每把叉子一次只能被一位哲学家持有，因此哲学家只能在使用未被其他哲学家占用的叉子。

当一位哲学家吃完后，需要放下两把叉子，以便其他哲学家可以使用。

哲学家只能在叉子可用时拿起右边或左边的叉子，并且在拿到两把叉子之前不能开始就餐。

就餐不受剩余意大利面量或胃容量的限制；假设供应无限且需求无限。

这个问题的设计旨在说明实现避免死锁（一种无法取得任何进展的系统状态）的代码所面临的挑战。

Zephyr 哲学家就餐示例中使用的解决方案基于使用多个不同优先级的可抢占线程和协作线程，以及互斥体和线程休眠。该解决方案依赖于按固定顺序获取资源，然后按固定顺序释放资源。在示例代码中，哲学家总是先尝试获取编号最小的叉子，然后在吃完后，按相反顺序归还叉子。拥有两把叉子的哲学家处于`EATING`状态。否则，哲学家处于`THINKING`状态。哲学家以随机方式在`EATING`和`THINKING`状态之间交替。

Zephyr 提供的哲学家就餐示例是一个通用解决方案，可以通过定义要使用的同步机制（例如信号量、互斥体、栈、先进先出队列或后进先出队列）来使用多种可能的同步策略之一构建。

示例中使用的主要抽象是`phil_obj_abstract.h`文件中`#define`的 FORK。例如，以下代码片段展示了使用互斥体作为底层同步机制：

```
#elif FORKS == MUTEXES
#define fork_t struct k_mutex *
#if STATIC_OBJS
K_MUTEX_DEFINE(fork0);
K_MUTEX_DEFINE(fork1);
K_MUTEX_DEFINE(fork2);
K_MUTEX_DEFINE(fork3);
K_MUTEX_DEFINE(fork4);
K_MUTEX_DEFINE(fork5);
#else
#define fork_obj_t struct k_mutex
#define fork_init(x) k_mutex_init(x)
#endif
#define take(x) k_mutex_lock(x, K_FOREVER)
#define drop(x) k_mutex_unlock(x)
#define fork_type_str "mutexes"
```

代码本身使用`#if 0 ... #endif`预处理器宏结构来（临时）移除代码段。

在某些情况下，这种方法比使用 C 语言的注释符号更有效。

例如，要使用互斥体构建示例，`main.c`可能以如下方式开头：

```
#include 
#if defined(CONFIG_STDOUT_CONSOLE)
#include 
#else
#include 
#endif
#include 
#define MUTEXES 2
/* 控制演示的行为 **/
#ifndef DEBUG_PRINTF
#define DEBUG_PRINTF 0
#endif
#ifndef NUM_PHIL
#define NUM_PHIL 6
#endif
#ifndef STATIC_OBJS
#define STATIC_OBJS 0
#endif
#ifndef FORKS
#define FORKS MUTEXES
#if 0
#define FORKS SEMAPHORES
#define FORKS STACKS
#define FORKS FIFOS
#define FORKS LIFOS
#endif
#endif
#ifndef SAME_PRIO
#define SAME_PRIO 0
#endif
```

哲学家的行为在`philosopher()`函数中实现，该函数是创建哲学家线程时的入口点函数。

```
void philosopher(void *id, void *unused1, void *unused2) {
ARG_UNUSED(unused1);
ARG_UNUSED(unused2);
fork_t fork1;
fork_t fork2;
int my_id = POINTER_TO_INT(id);
/* 迪杰斯特拉的解决方案：总是先拿起编号最小的叉子 */
if (is_last_philosopher(my_id)) {
fork1 = fork(0);
fork2 = fork(my_id);
} else {
fork1 = fork(my_id);
fork2 = fork(my_id + 1);
}
while (1) {
int32_t delay;
print_phil_state(my_id, " 饥饿中 ", 0);
take(fork1);
print_phil_state(my_id, "   拿着一把叉子   ", 0);
take(fork2);
delay = get_random_delay(my_id, 25);
print_phil_state(my_id, "  就餐中  [ %s%d ms ] ", delay);
k_msleep(delay);
drop(fork2);
print_phil_state(my_id, "   放下了一把叉子   ", 0);
drop(fork1);
delay = get_random_delay(my_id, 25);
print_phil_state(my_id, " 思考中 [ %s%d ms ] ", delay);
k_msleep(delay);
}
}
```

（全局的）叉子数组可以静态或动态创建。根据哲学家的 ID 为其分配两把叉子。叉子对象的创建方式如下：

```
static void init_objects(void) {
#if !STATIC_OBJS
for (int i = 0; i < NUM_PHIL; i++) {
fork_init(fork(i));
}
#endif
}
```

可以尝试各种线程优先级策略。例如，一个包含六位哲学家的配置，其中两个哲学家线程是协作线程（优先级 -2/-1），另外四个是可抢占线程（优先级 0-3），可以像以下代码片段那样设置：

```
static void start_threads(void) {
for (int i = 0; i < NUM_PHIL; i++) {
int prio = new_prio(i);
k_thread_create(&threads[i], &stacks[i][0], STACK_SIZE, philosopher,
INT_TO_POINTER(i), NULL, NULL, prio, K_USER, K_FOREVER);
#ifdef CONFIG_THREAD_NAME
char tname[CONFIG_THREAD_MAX_NAME_LEN];
snprintk(tname, CONFIG_THREAD_MAX_NAME_LEN,
"Philosopher %d", i);
k_thread_name_set(&threads[i], tname);
#endif /* CONFIG_THREAD_NAME */
k_object_access_grant(fork(i), &threads[i]);
k_object_access_grant(fork((i + 1) % NUM_PHIL), &threads[i]);
k_thread_start(&threads[i]);
}
}
```

前面的代码片段使用了`k_object_access_grant()`函数。这是必要的，因为用户线程不能直接操作内核对象（如`mutex`或`semaphore`）来通过系统调用操作内核对象。为了对内核对象执行系统调用，系统调用处理函数会检查内核对象地址是否有效，以及调用线程是否具有操作该对象所需的权限。有关系统调用和内核对象的更多信息，请参阅 Zephyr 文档[6]。

`main()`函数的代码非常简单：

```
void main(void) {
display_demo_description();
#if CONFIG_TIMESLICING
k_sched_time_slice_set(5000, 0);
#endif
init_objects();
start_threads();
#ifdef CONFIG_COVERAGE
/* 在 main() 退出前等待几秒钟，让示例有机会在覆盖率数据输出前转储一些输出 */
k_sleep(K_MSEC(5000));
#endif
}
```

构建并运行该应用程序后，控制台窗口应显示类似以下内容：

```
演示描述



哲学家就餐问题（一个经典的多线程同步问题）的一种解决方案实现。  
该特定实现演示了如何使用多个不同优先级的可抢占线程与协作线程，以及动态互斥锁和线程休眠功能。  

哲学家 0 [优先级: 3]  饥饿中  
哲学家 1 [优先级: 2]  思考中 [  375 毫秒 ]  
哲学家 2 [优先级: 1]  拿着一把叉子  
*** 正在启动 Zephyr OS 构建版本 v2.7.0-rc2-7-g0d538447144c  ***  
哲学家 4 [协作:-1]  思考中 [  650 毫秒 ]  
哲学家 5 [协作:-2]  用餐中 [  775 毫秒 ]  
哲学家 0 [优先级: 3]  用餐中 [  750 毫秒 ]  

哲学家就餐问题的重要性在于，它展示了想象力和“思维场景”在探索多线程应用开发中的力量。  

作为练习，尝试改变哲学家们的“行为”，使得代码运行时有可能出现死锁。  

## 生产者与消费者及多线程  

生产者-消费者问题在多任务应用中频繁出现。对生产者-消费者问题系列的最早描述归功于艾兹格·迪杰斯特拉，他描述了这些问题的部分初始解决方案。我们在哲学家就餐问题中已经提到过艾兹格·迪杰斯特拉。虽然了解他的人不多，但他却被誉为“扛起计算机科学的人”[6]。  

在生产者-消费者场景中，生产者和消费者是两个独立的线程，它们共享一个公共缓冲区或队列。生产者生成某种数据并将其推入缓冲区，而消费者则从共享缓冲区中取出数据并进行处理（即消费数据）。生产者-消费者实现必须意识到并能够处理各种问题。生产者和消费者不能同时尝试更新共享队列，因为这可能导致数据丢失或数据处于不一致状态。当数据生产和消费的速率不匹配时，可能会出现以下情况：生产者需要担心有限大小（有界）队列溢出的可能性，或者消费者消费数据的速度快于生产速度，从而在队列为空时必须暂停。现实场景中，多个生产者和多个消费者使用同一个共享缓冲区的情况非常常见。  

## Zephyr RTOS 生产者-消费者示例  

本节将探讨基本的 Zephyr RTOS 消费者-生产者示例[8]。该示例是一个“多部分组成的示例”，涵盖了简单“生产者-消费者”示例中未涉及的许多方面。  

该示例的场景涉及一个“示例驱动程序”，它从某个源接收传入数据，并在每次接收到数据项时生成一个中断，该中断带有一个指向接收数据的指针。  

数据由应用程序代码处理，然后转换后的（处理过的）数据被发送回驱动程序。图 4-9 展示了数据从设备出发、经过转换、再将转换后的数据写回设备的移动和处理过程。  

![](img/600499_1_En_4_Fig9_HTML.jpg)  

一个流程图，展示了虚拟设备与驱动程序、共享队列和应用程序之间的数据流。它详细说明了如何使用共享队列和消息队列获取、处理数据负载并将其写回。  

图 4-9  
Zephyr 生产者-消费者示例消息处理流程  

示例代码中使用了 Zephyr 的许多特性。使用的特性包括：使用具有自身内存域的逻辑应用程序、创建并分配内核系统内存堆（`sys_heap`），其中堆被分配到其自己的内存分区，以及配置和使用线程资源池。在应用程序中，消息队列（`k_msgq`）用于驱动程序和生产者应用程序之间的数据传输，而内核队列（`k_queue`）用于应用程序线程之间的数据交换。  

prod_consumer 示例涉及两个应用程序：应用程序 A 和应用程序 B。  

应用程序 A 与驱动程序交互并缓冲传入数据，应用程序 B 处理数据。该场景假设所涉及的数据是不可信的，甚至可能是恶意的，因此应用程序 B 与其他所有部分隔离，并拥有两个用于发送/接收数据项的队列。  

以下是对应用程序代码的“伪代码式”描述，它描述了生产者-消费者示例的基本方面，以帮助更好地理解后续的各种代码片段。  

应用程序 A 的伪代码  

*   为应用程序 A 定义一个堆。  
*   为应用程序 A 定义一个内存分区。  
*   为驱动程序回调与应用程序监控线程之间的进程间通信定义一个消息队列。  
*   创建一个线程入口点函数，该函数将获取由应用程序 B 处理的数据，并将其写回虚拟设备驱动程序。  
*   定义一个中断服务例程级别的回调函数（注意，此函数在超级用户模式下运行），该函数将数据从设备移动到用户模式工作线程，由该线程进行数据处理。示例中使用消息队列是因为它在缓冲数据时会自动执行数据复制。  

应用程序 A 和应用程序 B 使用的共享内存通过以下方式设置：  

*   定义一个应用程序内存分区  
*   定义一个内存池并将其放入此共享内存中  
*   定义用于在应用程序 A 和应用程序 B 之间共享数据的队列  

应用程序 B 的伪代码  

*   为应用程序 B 定义一个堆。  
*   为应用程序 B 定义一个内存分区。  
*   定义一个处理器线程函数，该函数将从传入的共享队列中获取数据，对数据进行一些处理，然后将处理后的数据放入传出共享队列。  
*   定义应用程序 B 的入口点函数，该函数将重用主线程作为其处理器线程，并重用默认内存域作为其应用程序域，然后将应用程序 B 分区和共享内存分区添加到此内存域中。  
*   入口点函数最终将成为用户空间监控线程。入口点函数的代码：  
    *   分配一个堆资源池，用于内核端代表应用程序 A 执行的分配操作  
    *   如前所述，将必要的分区添加到默认内存域中  



*   授予对共享队列对象访问其线程（即其正在运行的代码的线程 ID）的权限
*   将线程权限降级为用户模式线程的权限，该线程运行处理器线程代码（在处理器线程函数中定义）

尽管本例中的数据交换和数据处理相对简单，但线程权限、分配使用内核对象的权限、实现驱动程序以及使用系统调用等其他细节才是此处特别值得关注的。这正是本例的趣味所在；它是一个“多部分组成的示例”，展示了在实现“功能完备”的实际应用程序时需要考虑的许多问题。所涵盖的各个部分将扩展您对功能丰富的 Zephyr RTOS API 中那些有趣特性的认识。

在探索本例的过程中，涵盖的主题将包括：使用 Zephyr RTOS 系统调用、为虚拟接口实现驱动程序（这将作为介绍为真实物理设备实现设备驱动程序所涉及技术的入门）、内存分区的使用、消息队列和队列的使用、堆的创建与内存管理，以及利用监督线程。

本节的另一个目标是深入了解开发更复杂、更安全的实际应用程序所涉及的工作。在初次阅读/研究代码时，不要试图完全理解所有细节，而应尝试感受所解决的问题，例如：限制用户线程对内核资源的访问、对不可信数据处理进行沙箱隔离，以及将线程从特权模式降级到用户模式。您应该尝试在各种开发板上，以及在 Renode 和 QEMU 中构建并运行此示例。

该示例还涉及处理器 MPU（内存保护单元）的使用。关于处理器 MPU 的使用，需要注意的是，在没有嵌入式操作系统的系统中，MPU 可以被编程为具有静态配置，这种配置可用于提供诸如将 RAM/SRAM 区域设置为只读以保护其中数据免遭意外损坏、使堆栈底部的部分 RAM/SRAM 空间不可访问以便检测堆栈溢出，以及将 RAM/SRAM 区域设置为 XN（禁止执行）以缓解代码注入攻击等功能。

在具有嵌入式操作系统的系统中，MPU 可以在每次上下文切换时进行编程，这使得应用程序任务可以拥有其特定于任务的 MPU 配置。使用这种方法，可以定义内存访问权限，使得一个线程中的应用程序堆栈操作在发生堆栈泄漏时无法访问另一个应用程序的堆栈，并且还可以将任务的内存访问限制为仅允许该任务访问的数据和外设。

生产者-消费者示例还包含一个相当简单的系统调用示例，其中涉及一个“魔法 cookie”，包含在该示例中，以演示创建和调用系统调用时应遵循的模板。

## 使用 Zephyr RTOS 系统调用：基本概念与概述

系统调用提供了一种机制，允许用户线程访问资源并执行其无法直接访问的操作。用户线程只能通过系统调用接口函数访问私有内核数据。

深入探究 Zephyr 框架的“内部机制”将会发现各种 Python 脚本的存在，这些脚本用于生成链接器文件和头文件等代码。还有一些 Python 脚本用于处理设备树文件和 Kconfig 文件，并据此生成代码。这也适用于实现系统调用。Zephyr 系统调用有一个 C 原型，其 API 以 `__syscall` 为前缀。该原型从不手动实现，而是由 `scripts/gen_syscalls.py` 脚本创建。

Zephyr 系统调用的实现中使用了内联函数。内联函数的代码实际上会在函数被调用的位置内联展开。与宏参数不进行类型检查的 C 宏展开不同，传递给内联函数的参数会进行类型检查。

由 `gen_syscalls.py` 脚本生成的内联函数，要么直接调用实现函数（如果从监督模式调用），要么在从用户模式调用时经历权限提升和验证步骤。实现系统调用的函数可以假定：如果该函数是从用户模式调用的，则所有传入的参数都已被验证。实现函数本身被一个验证函数包裹，该验证函数对所有传入的参数进行验证。系统调用代码生成过程还会生成一个解组函数，这是一个自动生成的处理程序，必须由用户源代码包含。

实现 Zephyr 系统调用的架构必须实现七个内联函数，`_arch_syscall_invoke0()` 到 `_arch_syscall_invoke6()`，这些函数将参数编组到指定的 CPU 寄存器中，并执行必要的权限提升，它们是系统调用实现代码的关键部分。API 内联函数的参数在作为参数传递给系统调用之前，会被转换为 `uintptr_t` 类型，该类型与寄存器的大小相匹配。但是，在 32 位系统上传递 64 位参数时，64 位参数会被拆分为低 32 位和高 32 位两部分，并作为两个连续的 32 位参数传递。

系统调用执行流程如图 4-10 中的示意图所示。

![](img/600499_1_En_4_Fig10_HTML.jpg)

生成的 API 内联调用函数的流程图。它描述了从 API 调用开始，确定用户模式，编组参数，触发软件 IRQ，验证调用 ID，以及在调度表中查找编组函数的过程。

图 4-10

*Zephyr RTOS 系统调用* *执行流程*

相应的示例代码位于 `app_syscall.h` 和 `app_syscall.c` 文件中。

`app_syscall.h` 的代码：

```
/* app_syscall.h */
#ifndef APP_SYSCALL_H
#define APP_SYSCALL_H
__syscall int magic_syscall (unsigned int *cookie);
#include 
#endif /* MAGIC_SYSCALL_H */
```

`app_syscall.c` 的代码：

```
#include 
#include 
LOG_MODULE_REGISTER(app_syscall);
/* magic_syscall() 是一个自定义系统调用，不属于内核代码
*  它演示了如何在应用程序代码中定义系统调用。 */
int z_impl_magic_syscall(unsigned int *cookie) {
LOG_DBG("magic syscall: got a cookie %u", *cookie);
if (*cookie > 42) {
LOG_ERR("bad cookie :(");
return -EINVAL;
}
*cookie = *cookie + 1;
return 0;
}
static int z_vrfy_magic_syscall (unsigned int *cookie) {
unsigned int cookie_copy;
int ret;
/* 确认此用户提供的指针是可访问的有效内存。
* 如果没问题，则复制到 cookie_copy 中。 */
if (z_user_from_copy(&cookie_copy, cookie, sizeof(*cookie)) != 0) {
return -EPERM;
}
/* 将 *副本* 传递给实现函数，以防止 TOCTOU
* （检查时间到使用时间）攻击 */
ret = z_impl_magic_syscall(&cookie_copy);
if (ret == 0 && z_user_to_copy(cookie, &cookie_copy, sizeof(*cookie)) != 0) {
return -EPERM;
}
return ret;
}
#include 
```



## 生产者-消费者示例：示例驱动程序部分

本示例中的驱动程序是一个虚拟设备驱动程序，旨在介绍在 Zephyr 中实现设备驱动程序的主题。

文件 `sample_driver.h` 定义了一系列函数指针类型、一个由函数指针类型组成的驱动程序 API 结构体、一个静态内联驱动程序 API 以及驱动程序 API 相关的函数。

`sample_driver.h` 文件：

```
#ifndef ZEPHYR_FAKE_DRIVER_H
#define ZEPHYR_FAKE_DRIVER_H
#include 
#define SAMPLE_DRIVER_NAME_0        "SAMPLE_DRIVER_0"
#define SAMPLE_DRIVER_MSG_SIZE      128
typedef void (*sample_driver_callback_t)(const struct device *dev,
void *context, void *data);
typedef int (*sample_driver_write_t)(const struct device *dev, void *buf);
typedef int (*sample_driver_set_callback_t)(const struct device *dev,
sample_driver_callback_t cb, void *context);
typedef int (*sample_driver_state_set_t)(const struct device *dev, bool active);
__subsystem struct sample_driver_api {
sample_driver_write_t write;
sample_driver_set_callback_t set_callback;
sample_driver_state_set_t state_set;
};
/* 将一些处理后的数据写入示例驱动程序
* 在处理完示例驱动程序回调中接收到的数据后，
* 将此处理后的数据写回驱动程序。
* dev - 示例驱动程序设备
* buf - 处理后的数据，大小为 SAMPLE_DRIVER_MSG_SIZE
* return 0 成功，非零表示发生错误
*/
__syscall int sample_driver_write(const struct device *dev, void *buf);
static inline int z_impl_sample_driver_write(const struct device *dev, void *buf) {
const struct sample_driver_api *api = dev->api;
return api->write(dev, buf);
}
__subsystem struct sample_driver_api {
sample_driver_write_t write;
sample_driver_set_callback_t set_callback;
sample_driver_state_set_t state_set;
};
/* 为示例驱动程序注册一个回调函数
* 此回调在中断上下文中运行。
* 提供的数据块大小将为 SAMPLE_DRIVER_MSG_SIZE。
* dev - 要安装回调的示例驱动程序设备
* cb - 回调函数指针
* context - 传递给回调函数的上下文，如果不需要则为 NULL
* return 0 成功，非零表示发生错误
*/
static inline int sample_driver_set_callback(const struct device *dev,
sample_driver_callback_t cb, void *context) {
const struct sample_driver_api *api = dev->api;
return api->set_callback(dev, cb, context);
}
#include 
#endif
```

“简单”设备类型的虚拟设备驱动程序代码位于文件 `simple_driver_foo.c` 中，如下所示：

```
#include "sample_driver.h"
#include 
#include 
#include 
LOG_MODULE_REGISTER(sample_driver);
/* 此虚拟驱动程序演示了应用程序如何通过系统调用与设备交互。
* 驱动程序设置了一个定时器，用于模拟中断。 */
#define DEV_DATA(dev)  ((struct sample_driver_foo_dev_data *const)(dev)->data)
struct sample_driver_foo_dev_data {
const struct device *dev;
sample_driver_callback_t cb;
void *cb_context;
struct k_timer timer; /* 用于模拟 '中断' */
uint32_t count;
};
static int sample_driver_foo_write(const struct device *dev, void *buf) {
LOG_DBG("%s(%p, %p)", __func__, dev, buf);
return 0;
}
static int sample_driver_foo_set_callback(const struct device *dev,
sample_driver_callback_t cb, void *context) {
struct sample_driver_foo_dev_data *data = DEV_DATA(dev);
int key = irq_lock();
data->cb_context = context;
data->cb = cb;
rq_unlock(key);
return 0;
}
static int sample_driver_foo_state_set(const struct device *dev, bool active) {
struct sample_driver_foo_dev_data *data = DEV_DATA(dev);
LOG_DBG("%s(%p, %d)", __func__, dev, active);
data->timer.user_data = data;
if (active) {
k_timer_start(&data->timer, K_MSEC(100), K_MSEC(100));
} else {
k_timer_stop(&data->timer);
}
return 0;
}
static struct sample_driver_api sample_driver_foo_api = {
.write = sample_driver_foo_write,
.set_callback = sample_driver_foo_set_callback,
.state_set = sample_driver_foo_state_set
};
static void sample_driver_foo_isr(void *param) {
struct sample_driver_foo_dev_data *data = param;
char data_payload[SAMPLE_DRIVER_MSG_SIZE];
LOG_INF("%s: param=%p count=%u", __func__, param, data->count);
/* 仅用于演示目的；数据负载包含任意数据 */
if (data->cb) {
data->cb(data->dev, data->cb_context, data_payload);
}
data->count++;
}
static void sample_driver_timer_cb (struct k_timer *timer) {
sample_driver_foo_isr (timer->user_data);
}
static int sample_driver_foo_init(const struct device *dev) {
struct sample_driver_foo_dev_data *data = DEV_DATA(dev);
k_timer_init(&data->timer, sample_driver_timer_cb, NULL);
LOG_DBG("initialized foo sample driver %p", dev);
data->dev = dev;
return 0;
}
static struct sample_driver_foo_dev_data sample_driver_foo_dev_data_0;
DEVICE_DEFINE( sample_driver_foo_0, SAMPLE_DRIVER_NAME_0,
&sample_driver_foo_init,
device_pm_control_nop,
&sample_driver_foo_dev_data_0, NULL,
POST_KERNEL, CONFIG_KERNEL_INIT_PRIORITY_DEVICE,
&sample_driver_foo_api );
```

文件 `sample_driver_handlers.c` 包含验证代码。

```
#include 
#include 
#include "sample_driver.h"
int z_vrfy_sample_driver_state_set(const struct device *dev, bool active)
{
if (Z_SYSCALL_DRIVER_SAMPLE(dev, state_set)) {
return -EINVAL;
}
return z_impl_sample_driver_state_set(dev, active);
}
#include 
int z_vrfy_sample_driver_write(const struct device *dev, void *buf) {
if (Z_SYSCALL_DRIVER_SAMPLE(dev, write)) {
return -EINVAL;
}
if (Z_SYSCALL_MEMORY_READ(buf, SAMPLE_DRIVER_MSG_SIZE)) {
return -EFAULT;
}
return z_impl_sample_driver_write(dev, buf);
}
#include 
```

驱动程序示例相对简单。为更复杂的设备及其相关协议编写自定义驱动程序是一项具有挑战性的任务。入门的最佳方法是研究 Zephyr 源代码树中的设备驱动程序代码。

## 共享内存分区、系统堆、内存池和内核队列部分

相关的示例文件是 `app_share.h` 和 `app_share.c`。

`app_share.h` 文件代码：

```
#ifndef PROD_CONSUMER_APP_A_H
#define PROD_CONSUMER_APP_A_H
#include 
#include 
void app_a_entry(void *p1, void *p2, void *p3);
extern struct k_mem_partition app_a_partition;
#define APP_A_DATA      K_APP_DMEM(app_a_partition)
#define APP_A_BSS      K_APP_BMEM(app_a_partition)
#endif /* PROD_CONSUMER_APP_A_H */
```

`app_share.c` 文件代码：

此文件依赖于 Zephyr 框架提供的各种宏来设置内存区域、系统堆和共享内存池。MPU（通常是设计 ARM Cortex M 处理器或 RISC-V 处理器时的可选组件）的细节各不相同，Zephyr 的目标之一是为底层功能提供合适的“抽象”。

```
#include "app_shared.h"
/* 定义共享分区，该分区将包含一个内存区域，
* 应用程序 A 和 B 都可以访问该区域。 */
K_APPMEM_PARTITION_DEFINE(shared_partition);
/* 定义一个放置在共享区域中的内存池。 */
K_APP_DMEM(shared_partition) struct sys_heap shared_pool;
K_APP_DMEM(shared_partition) uint8_t shared_pool_mem[HEAP_BYTES];
/* 用于在应用程序 A 和应用程序 B 之间交换数据的队列 */
K_QUEUE_DEFINE(shared_queue_incoming);
K_QUEUE_DEFINE(shared_queue_outgoing);
```

## 应用程序 A 部分

`app_a.h` 文件代码：

```
#ifndef PROD_CONSUMER_APP_A_H
#define PROD_CONSUMER_APP_A_H
#include 
#include 
void app_a_entry(void *p1, void *p2, void *p3);
extern struct k_mem_partition app_a_partition;
#define APP_A_DATA K_APP_DMEM(app_a_partition)
#define APP_A_BSS  K_APP_BMEM(app_a_partition)
#endif /* PROD_CONSUMER_APP_A_H */
```

`app_a.c` 文件代码：示例代码中的注释已被编辑，以简化和阐明代码的功能。通读带注释的代码应该能让您了解其工作原理。更深入的理解需要阅读文档，并通过“发明和调试新示例”来检验您的理解。



```
#include 
#include 
#include 
#include 
#include "sample_driver.h"
#include "app_shared.h"
#include "app_a.h"
#include "app_syscall.h"
LOG_MODULE_REGISTER(app_a);
#define MAX_MSGS      8
/* K_HEAP_DEFINE 宏定义了一个资源池，用于内核代表系统调用进行的内存分配。k_queue_alloc_append() 需要用到它。 */
K_HEAP_DEFINE(app_a_resource_pool, 256 * 5 + 128);
/* K_APPMEM_PARTITION_DEFINE 宏定义了 app_a_partition，该应用的全局变量将被路由至此分区。分区的起始地址和大小由构建系统和链接器魔法填充。 */
K_APPMEM_PARTITION_DEFINE(app_a_partition);
/* 应用程序 A 的内存域，在 app_a_entry() 中设置并安装 */
static struct k_mem_domain app_a_domain;
/* K_MSGQ_DEFINE 宏用于定义驱动回调函数与监控线程之间进行 IPC 的消息队列。此消息队列是静态初始化的，因此无需对其调用 k_msgq_init()。 */
K_MSGQ_DEFINE(mqueue, SAMPLE_DRIVER_MSG_SIZE, MAX_MSGS, 4);
/* 写回处理线程负责获取由应用程序 B 处理后的数据，并将其写入 sample_driver */
struct k_thread writeback_thread;
K_THREAD_STACK_DEFINE(writeback_stack, 2048);
/* 应用程序 A 使用的全局数据。通过标记 APP_A_BSS 或 APP_A_DATA，
这些数据被链接到由 app_a_partition 表示的连续区域中。 */
APP_A_BSS const struct device *sample_device;
APP_A_BSS unsigned int pending_count;
/* ISR 级别的回调函数在监管者模式下运行，并将数据获取到应用程序可访问的内存中。
随后，一个在用户模式下运行的工作线程可以对这些数据进行进一步处理。 */
void sample_callback(const struct device *dev, void *context, void *data) {
int ret;
ARG_UNUSED(context);
LOG_DBG("sample callback with %p", data);
/* 回调函数将数据负载放入消息队列。
这将唤醒监控线程进行进一步处理。
Zephyr 消息队列在缓冲数据时会执行数据拷贝。 */
ret = k_msgq_put(&mqueue, data, K_NO_WAIT);
if (ret) {
LOG_ERR("k_msgq_put failed with %d", ret);
}
}
static void monitor_entry(void *p1, void *p2, void *p3)
{
int ret;
void *payload;
unsigned int monitor_count = 0;
ARG_UNUSED(p1);
ARG_UNUSED(p2);
ARG_UNUSED(p3);
/* 监控线程在用户模式下运行，并从消息队列中取出数据以进行进一步的写回操作。*/
LOG_DBG("monitor thread entered");
ret = sample_driver_state_set (sample_device, true);
if (ret != 0) {
LOG_ERR("couldn't start driver interrupts");
k_oops();
}
while (monitor_count < NUM_LOOPS) {
payload = sys_heap_alloc(&shared_pool, SAMPLE_DRIVER_MSG_SIZE);
if (payload == NULL) {
LOG_ERR("couldn't alloc memory from shared pool");
k_oops();
continue;
}
LOG_DBG("monitor thread waiting for data...");
ret = k_msgq_get(&mqueue, payload, K_FOREVER);
if (ret != 0) {
LOG_ERR("k_msgq_get() failed with %d", ret);
k_oops();
}
LOG_INF("monitor thread got data payload #%u", monitor_count);
LOG_DBG("pending payloads: %u", pending_count);
/* 将负载放入队列，等待应用 B 处理。这里没有数据拷贝，因为 k_queue 是从用户模式使用的。
但是，这里使用了 k_queue_alloc_append() 变体，它需要从线程资源池中在内核侧分配一些内存。 */
pending_count++;
k_queue_alloc_append(&shared_queue_incoming, payload);
monitor_count++;
}
/* 退出 while 循环后关闭 */
ret = sample_driver_state_set(sample_device, false);
if (ret != 0) {
LOG_ERR("couldn't disable driver");
k_oops();
}
LOG_DBG("monitor thread exiting");
}
static void writeback_entry(void *p1, void *p2, void *p3)
{
void *data;
unsigned int writeback_count = 0;
int ret;
ARG_UNUSED(p1);
ARG_UNUSED(p2);
ARG_UNUSED(p3);
LOG_DBG("writeback thread entered");
while (writeback_count < NUM_LOOPS) {
/* 检索由应用程序 B 处理过的数据负载，将其发送给驱动，并释放缓冲区。 */
data = k_queue_get(&shared_queue_outgoing, K_FOREVER);
if (data == NULL) {
LOG_ERR("no data?");
k_oops();
}
OG_INF("writing processed data back to the sample device");
sample_driver_write(sample_device, data);
sys_heap_free(&shared_pool, data);
pending_count--;
writeback_count++;
}
/* 一个简单的示例，演示如何定义和使用应用程序定义的系统调用。 */
ret = magic_syscall(&writeback_count);
if (ret != 0) {
LOG_ERR("no more magic!");
k_oops();
}
LOG_DBG("writeback thread exiting");
LOG_INF("SUCCESS");
}
/* 应用程序 A 的监管者模式设置函数 */
void app_a_entry (void *p1, void *p2, void *p3) {
int ret;
struct k_mem_partition *parts[] = {
#if Z_LIBC_PARTITION_EXISTS
&z_libc_partition,
#endif
&app_a_partition, &shared_partition
};
sample_device = device_get_binding(SAMPLE_DRIVER_NAME_0);
if (sample_device == NULL) {
LOG_ERR("bad sample device");
k_oops();
}
/* 使用指定的分区初始化一个内存域，并将自身添加到此域中。 */
ret = k_mem_domain_init(&app_a_domain, ARRAY_SIZE(parts), parts);
__ASSERT(ret == 0, "k_mem_domain_init failed %d", ret);
ARG_UNUSED(ret);
k_mem_domain_add_thread(&app_a_domain, k_current_get());
/* 分配一个资源池，用于代表应用程序 A 进行内核侧的内存分配。k_queue_alloc_append() 需要此资源池。 */
k_thread_heap_assign(k_current_get(), &app_a_resource_pool);
/* 为示例驱动设置回调函数。这必须在监管者模式下完成，因为此代码将在 IRQ 上下文中以监管者模式运行。 */
sample_driver_set_callback(sample_device, sample_callback, NULL);
/* 设置写回线程，该线程从应用程序 B 获取处理后的数据并将其发送到示例设备。
此子线程会自动继承创建它的线程的内存域；它将成为 app_a_domain 的成员。
使用 K_FOREVER 超时初始化此线程，以便能够修改其权限，然后启动它。 */
k_thread_create(&writeback_thread, writeback_stack,
K_THREAD_STACK_SIZEOF(writeback_stack),
writeback_entry, NULL, NULL, NULL,
-1, K_USER, K_FOREVER);
k_thread_access_grant(&writeback_thread, &shared_queue_outgoing, sample_device);
k_thread_start(&writeback_thread);
/* 降级到用户模式并成为监控线程，已授予自身对监控线程所需内核对象的访问权限。
监控线程需要访问与 ISR 共享的消息队列，以及用于将数据发送到应用 B 中处理线程的队列。*/
k_thread_access_grant(k_current_get(), &mqueue, sample_device,
&shared_queue_incoming);
/* 单向转换到用户模式，最终进入 monitor_thread()。 */
k_thread_user_mode_enter(monitor_entry, NULL, NULL, NULL);
}
```


## APP B 部分

`app_b.h` 文件代码：

```
#ifndef PROD_CONSUMER_APP_B_H
#define PROD_CONSUMER_APP_B_H
#include 
#include 
void app_b_entry(void *p1, void *p2, void *p3);
extern struct k_mem_partition app_b_partition;
#define APP_B_DATA     K_APP_DMEM(app_b_partition)
#define APP_B_BSS      K_APP_BMEM(app_b_partition)
#endif /* PROD_CONSUMER_APP_B_H */
```

`app_b.c` 文件代码（注释已编辑）：

```
#include 
#include 
#include 
#include 
#include "app_shared.h"
#include "app_b.h"
LOG_MODULE_REGISTER(app_b);
/* K_HEAP_DEFINE 定义了内核代表系统调用进行内存分配时使用的资源池，
例如用于 k_queue_alloc_append() */
K_HEAP_DEFINE(app_b_resource_pool, 256 * 4 + 128);
/* K_APPMEM_PARTITION_DEFINE 定义了 app_b_partition，该应用的所有全局变量都将放置于此。
分区的起始地址和大小由构建系统和链接器填充 */
K_APPMEM_PARTITION_DEFINE(app_b_partition);
/* 使用 APP_B_BSS 或 APP_B_DATA 标记将确保所有数据被链接到 app_b_partition 所表示的连续区域中。
另一种方法是由 processor_thread 将数据放在其栈上。 */
APP_B_BSS unsigned int process_count;
static void processor_thread(void *p1, void *p2, void *p3) {
void *payload;
ARG_UNUSED(p1);
ARG_UNUSED(p2);
ARG_UNUSED(p3);
LOG_DBG("处理器线程已进入");
/* 此处使用睡眠调用来模拟 processor_thread 进行一些初始化时间。
在此期间，来自驱动程序的数据将被缓冲到传入队列中 */
k_sleep(K_MSEC(400));
/* 此 while 循环从 shared_queue_incoming 消费数据块，进行一些处理，
然后将处理后的数据放入 shared_queue_outgoing。 */
while (process_count < NUM_LOOPS) {
payload = k_queue_get(&shared_queue_incoming, K_FOREVER);
/* 以下代码模拟对不可信数据进行一些复杂/耗时的数据处理，
这些数据在沙箱化的 App B 中进行处理 */
LOG_DBG("正在处理数据块 #%d", process_count);
k_busy_wait(100000);
process_count++;
LOG_INF("数据块 #%d 处理完成", process_count);
/* 处理后的数据被放入传出队列，以供 App A 的回写线程处理。 */
k_queue_alloc_append(&shared_queue_outgoing, payload);
}
LOG_DBG("处理器线程正在退出");
}
void app_b_entry(void *p1, void *p2, void *p3) {
int ret;
/* 复用默认内存域作为应用程序 B 的域。 */
ret = k_mem_domain_add_partition(&k_mem_domain_default,
&app_b_partition);
if (ret != 0) {
LOG_ERR("无法将 app_b_partition 添加到内存域 (%d)", ret);
k_oops();
}
ret = k_mem_domain_add_partition(&k_mem_domain_default,
&shared_partition);
if (ret != 0) {
LOG_ERR("无法将 shared_partition 添加到内存域 (%d)",
ret);
k_oops();
}
/* 为应用程序 A 分配一个用于内核端分配的资源池。
k_queue_alloc_append() 需要此操作。 */
k_thread_heap_assign(k_current_get(), &app_b_resource_pool);
/* 切换到用户模式并成为监控线程，首先授予自身对监控线程所需内核对象的访问权限。
此处需要访问两个共享队列对象。不需要访问示例驱动程序，因为它由 App A 处理 */
k_thread_access_grant(k_current_get(), &shared_queue_incoming,
&shared_queue_outgoing);
k_thread_user_mode_enter(processor_thread, NULL, NULL, NULL);
}
```

`main.c` 文件代码：

```
#include 
#include 
#include 
#include 
#include 
#include 
#include "main.h"
#include "sample_driver.h"
#include "app_a.h"
#include "app_b.h"
#define APP_A_STACKSIZE      2048
LOG_MODULE_REGISTER(app_main);
/* 定义共享分区，用于应用程序 A 和 B 均可访问的内存区域。*/
K_APPMEM_PARTITION_DEFINE(shared_partition);
/* 在共享内存区域中定义一个内存池。 */
#define BLK_SIZE (SAMPLE_DRIVER_MSG_SIZE + sizeof(void *))
#define HEAP_BYTES (BLK_SIZE * 16)
K_APP_DMEM(shared_partition) struct sys_heap shared_pool;
K_APP_DMEM(shared_partition) uint8_t shared_pool_mem[HEAP_BYTES];
/* 定义用于在 App A 和 App B 之间交换数据的队列 */
K_QUEUE_DEFINE(shared_queue_incoming);
K_QUEUE_DEFINE(shared_queue_outgoing);
/* 为应用程序 A 的根线程定义一个线程。
应用程序 B 将复用主线程。 */
struct k_thread app_a_thread;
K_THREAD_STACK_DEFINE(app_a_stack, APP_A_STACKSIZE);
void main(void) {
LOG_INF("APP A 分区: %p %zu", (void *)app_a_partition.start,
(size_t)app_a_partition.size);
LOG_INF("共享分区: %p %zu", (void *)shared_partition.start,
(size_t)shared_partition.size);
#ifdef Z_LIBC_PARTITION_EXISTS
LOG_INF("libc 分区: %p %zu", (void *)z_libc_partition.start,
(size_t)z_libc_partition.size);
#endif
sys_heap_init(&shared_pool, shared_pool_mem, HEAP_BYTES);
/* 为应用程序 A 生成监控入口 */
k_thread_create(&app_a_thread, app_a_stack, APP_A_STACKSIZE,
app_a_entry, NULL, NULL, NULL,
-1, K_INHERIT_PERMS, K_NO_WAIT);
/* 复用主线程进行 app B 监控模式设置 */
app_b_entry(NULL, NULL, NULL);
}
```

## 共享内存、受保护内存分区和内存域

在 Linux 中，任务间共享内存涉及使用 Linux 内存映射 API，该 API 利用了 Linux 内核虚拟内存管理框架。Zephyr 设计用于在没有内存管理单元的系统上运行，但它也设计为在可用时利用内存保护单元。Zephyr 内存域框架提供了向用户线程提供对额外内存块访问权限的方法。本质上，内存域只是一组指定内存分区的集合。给定的 MPU 对其能支持的 MPU 区域数量有上限，这自然也对内存域可包含的分区数量施加了限制。在 Zephyr 中，内存域 API 只能在监控模式下使用。从用户模式的角度来看，线程的子线程会自动成为其父线程所在域的成员。

在 Zephyr 中，线程是某个内存域的成员。Zephyr 提供了一个默认域 `k_mem_domain_default`，该域将分配给那些未被分配到特定域或未从其父线程继承内存域成员身份的线程。主线程作为默认域的成员启动。



## 内存分区

内存分区的属性包括起始内存地址、大小和访问属性。内存分区的目的是控制对系统内存的访问。一个分区代表一个内存区域，该区域可由底层内存管理硬件进行编程，并符合底层处理器实现设计的硬件约束。在基于 MMU 的系统中，分区必须与页边界对齐，其大小是页面大小的整数倍。在给定的内存域中，不允许分区之间存在重叠。一个给定的分区可以在多个内存域中指定，例如，在多个域都授予访问权限的共享内存区域的情况下。出于安全和安防原因，不应允许用户模式访问包含私有内核数据的内存。

在 Zephyr 中，内存分区可以通过两种方式之一来定义：手动或自动。

手动定义内存分区通常涉及声明一个全局内存数组，声明一个具有适当读/写权限的内存分区，然后将声明的数组添加到指定的分区，例如：

```
uint8_t __aligned(32) buf[32];
K_MEM_PARTITION_DEFINE(my_partition, buf, sizeof(buf),
K_MEM_PARTITION_P_RW_U_RW);
```

手动定义内存分区的一个缺点是，这种方法在处理将分散在多个 C 文件中的多个对象分配到一个公共分区的情况时，扩展性不佳。在自动创建内存分区的情况下，要放入分区内的全局变量会用一个目标分区进行标记。Zephyr 构建系统会将它们合并到相应的单个连续内存块中，在启动时将任何 BSS 变量清零，并定义一个具有适当基地址和大小的内存分区，该分区将包含所有被标记的数据。

这是由 Zephyr 的 `gen_app_partitions.py` 脚本处理的，该脚本是 west 驱动的应用程序构建过程中使用的众多 Python 脚本之一（见图 4-11）。

![](img/600499_1_En_4_Fig11_HTML.jpg)

在内核构建中生成应用程序分区的流程图表。它包括分区定义、第三方库数据、用于生成分区的脚本以及链接器脚本片段。它突出显示了不同分区的原始大小和调整后的大小。

图 4-11

*gen_app_partitions.py 处理流程概述*

自动内存分区仅配置为读写区域，并使用宏 `K_APPMEM_PARTITION_DEFINE()` 定义。然后，通过使用宏 `K_APP_DMEM()`（用于已初始化数据）和 `K_APP_BMEM()`（用于 BSS）将全局变量路由到给定分区。要遵循的模式/模板如下面的代码片段所示：

```
#include 
/* 声明一个 k_mem_partition "my_partition"。
注意，这对用户模式将是可读写的，
并且该定义未指定基地址或大小。 */
K_APPMEM_PARTITION_DEFINE(my_partition);
/* 对于要放置在 my_partition 边界内
并在启动时初始化为 37 的全局变量 var1 */
K_APP_DMEM(my_partition) int var1 = 37;
/* 对于要放置在 my_partition 边界内
并在启动时清零的全局变量 var2，使用 K_APP_BMEM()，
它表示使用了一个 BSS 变量 */
K_APP_BMEM(my_partition) int var2;
```

构建系统确保 `my_partition` 的基地址将正确对齐，并且该区域的总大小将符合内存管理硬件的要求，包括在必要时添加填充。

为了创建多个分区，Zephyr 提供了一个可变参数预处理器宏，其定义可以在 `app_macro_support.h` 中找到。

```
FOR_EACH(K_APPMEM_PARTITION_DEFINE, part0, part1, part2);
```

Zephyr RTOS 会自动为静态库全局变量创建分区，并提供许多系统预定义的分区，例如 `z_malloc_partition`，它包含 `libc malloc()` 使用的系统范围内存池，以及用于 C 库和运行时所需的全局变量的 `z_libc_partition`。

内存域使用 `k_mem_domain` 类型的变量定义，并且必须通过调用 `k_mem_domain_init()` 进行初始化，例如：

以下代码片段展示了如何定义和初始化一个空的内存域：

```
struct k_mem_domain app0_domain;
k_mem_domain_init(&app0_domain, 0, NULL);
```

内存分区可以作为内存域创建过程的一部分添加到内存域中，也可以单独添加到已初始化的内存域中。

接下来的代码片段演示了在创建内存域时添加内存分区：

```
/* MPU 区域的起始地址需要与其大小对齐 */
uint8_t __aligned(32) app0_buf[32];
uint8_t __aligned(32) app1_buf[32];
K_MEM_PARTITION_DEFINE(app0_part0, app0_buf, sizeof(app0_buf),
K_MEM_PARTITION_P_RW_U_RW);
K_MEM_PARTITION_DEFINE(app0_part1, app1_buf, sizeof(app1_buf),
K_MEM_PARTITION_P_RW_U_RO);
struct k_mem_partition *app0_parts[] = {
app0_part0,
app0_part1
};
k_mem_domain_init(&app0_domain, ARRAY_SIZE(app0_parts), app0_parts);
```

另一方面，以下代码片段演示了如何将内存分区添加到已初始化的内存域：

```
/* MPU 区域的起始地址需要与其大小对齐 */
uint8_t __aligned(32) app0_buf[32];
uint8_t __aligned(32) app1_buf[32];
K_MEM_PARTITION_DEFINE(app0_part0, app0_buf, sizeof(app0_buf),
K_MEM_PARTITION_P_RW_U_RW);
K_MEM_PARTITION_DEFINE(app0_part1, app1_buf, sizeof(app1_buf),
K_MEM_PARTITION_P_RW_U_RO);
k_mem_domain_add_partition(&app0_domain, &app0_part0);
k_mem_domain_add_partition(&app0_domain, &app0_part1);
```

任何线程都可以加入一个内存域，并且一个内存域可以分配多个线程。线程通过以下 API 调用分配到内存域：

```
k_mem_domain_add_thread(&app0_domain, app_thread_id);
```

如果该线程已经是其他某个域（包括默认域）的成员，它将被从该域中移除，并加入新域。此外，如果一个线程是某个内存域的成员，并且它创建了一个子线程，那么该子线程也将属于该内存域。

要从内存域中移除一个内存分区，可以使用 `k_mem_domain_remove_partition(&app0_domain, &app0_part1);` API 函数。

对内存分区的访问控制依赖于处理器架构中的 MPU 或 MMU；因此，可用的分区属性将取决于架构，需要查阅相关的数据手册和 Zephyr 文档。分区属性的一些示例如下：

```
/* 表示分区为特权读/写，非特权读/写 */
K_MEM_PARTITION_P_RW_U_RW
/* 表示分区为特权读/写，非特权只读 */
K_MEM_PARTITION_P_RW_U_RO
```



## Zephyr 共享内存示例

在了解了共享内存和内存分区的基础知识后，Zephyr 共享内存示例是一个很好的起点，用于探索如何在 Zephyr 应用程序中使用共享内存。

该示例涉及运行多个线程，这些线程被分配到具有受保护分区的唯一内存域中。在示例中，线程执行模拟简单加密机的计算。该示例依赖于 `app_memory` 子系统，并且仅能在支持 `app_memory` 子系统的开发板上运行。当应用程序构建并运行时，它会在控制台中显示一些启动消息，随后显示与类恩尼格玛机输入和输出相对应的消息。第二条消息是处理第一条消息后的输出，而最终输出是去除了空格的第一条消息。在输出中，这两条消息分别标记为 1 和 1'。

构建并运行示例 `zephyr\samples\userspace\shared_mem\src`，应产生类似如下的输出：

```
*** Booting Zephyr OS build v2.7.0-rc2-7-g0d538447144c  ***
ENC Thread Created 0x20020398
Partitions added to enc_domain
enc_domain Created
PT Thread Created 0x20020450
pt_domain Created
CT Thread Created 0x200202e0
ct partitions installed
ENC thread started
PT thread started
PT Sending Message 1
ENC Thread Received Data
ENC PT MSG: PT: message to encrypt
CT Thread Received Message
CT MSG: ofttbhfspgmeqzos
PT Sending Message 1'
ENC Thread Received Data
ENC PT MSG: ofttbhfspgmeqzos
```

代码使用了三个线程：PT 线程、CT 线程和 ENC 线程。

PT 线程发送一条待编码的消息，随后再发送一条加密版本的消息用于解码。为了发送消息，PT 线程会检查一个标志位，如果该标志位为清除状态，则将消息写入与加密线程共享的缓冲区。写入缓冲区后，标志位被置位。当标志位被置位时，加密线程将内存从公共缓冲区复制到加密线程的私有内存中，然后清除标志位。一旦加密线程接收到文本字符串，它会运行恩尼格玛机的模拟程序来生成密文（CT）。该密文被复制到连接第三个线程的共享内存分区中。第三个线程将密文打印到控制台，并附带一个标识内容为“密文”的横幅。

使用恩尼格玛型引擎进行加密只是为了营造一个有趣的场景。在此示例中，需要关注的重点是如何设置和使用内存分区，以受控方式共享数据。

`main.c` 代码片段：


```c
#include <zephyr.h>
#include <sys/__assert.h> /* 用于 z_libc_partition */
#include "main.h"
#include "enc.h"
/* 以下定义名称前缀是为了避免冲突 */
#define SAMP_BLOCKSIZE 50
/* 准备内存分区结构 */
FOR_EACH(K_APPMEM_PARTITION_DEFINE, (;), user_part, \
red_part, enc_part, blk_part, ct_part);
/* 准备内存域结构 */
struct k_mem_domain pt_domain, enc_domain;
/* 以下每个变量都遵循以对应内存分区符号名开头的命名约定 - 这些名称在 main.h 中定义
#define _app_red_d K_APP_DMEM(red_part)
#define _app_red_b K_APP_BMEM(red_part)
#define _app_blk_d K_APP_DMEM(blk_part)
#define _app_blk_b K_APP_BMEM(blk_part)
#define _app_enc_d K_APP_DMEM(enc_part)
#define _app_enc_b K_APP_BMEM(enc_part)
*/
volatile _app_red_b BYTE fBUFIN;
volatile _app_red_b BYTE BUFIN[63];
volatile _app_blk_b BYTE fBUFOUT;
volatile _app_blk_b BYTE BUFOUT[63];
/* 设置线程及相关内存资源和异步信号量 */
K_SEM_DEFINE(allforone, 0, 3);
struct k_thread enc_thread;
K_THREAD_STACK_DEFINE(enc_stack, STACKSIZE);
struct k_thread pt_thread;
K_THREAD_STACK_DEFINE(pt_stack, STACKSIZE);
struct k_thread ct_thread;
K_THREAD_STACK_DEFINE(ct_stack, STACKSIZE);
_app_enc_d char encMSG[] = "ENC!\n";
volatile _app_enc_b char enc_pt[50];  /* 缓冲区 - 从共享 pt 复制 */
volatile _app_enc_b char enc_ct[50]; /* 缓冲区 - 复制到共享 ct */
_app_user_d char ptMSG[] = "PT: message to encrypt\n";
/* 当 W1 = START_WHEEL 时的加密消息 */
/* 若要使用，请添加定义 ALTMSG  */
#ifdef ALTMSG
_app_user_d char ptMSG2[] = "nfttbhfspfmdqzos\n";
#else
/* 当 W1 = START_WHEEL2 时的加密消息 */
_app_user_d char ptMSG2[] = "ofttbhfspgmeqzos\n";
#endif
_app_ct_d char ctMSG[] = "CT!\n";
void main(void) {
struct k_mem_partition *enc_parts[] = {
#if Z_LIBC_PARTITION_EXISTS
&z_libc_partition,
#endif
&enc_part, &red_part, &blk_part
};
struct k_mem_partition *pt_parts[] = {
#if Z_LIBC_PARTITION_EXISTS
&z_libc_partition,
#endif
&user_part, &red_part
};
k_tid_t tPT, tENC, tCT;
int ret;
fBUFIN = 0; /* 清除标志 */
fBUFOUT = 0;
/* 恩尼格玛设置 ... */
calc_rev_wheel((BYTE *) &W1, (BYTE *)&W1R);
calc_rev_wheel((BYTE *) &W2, (BYTE *)&W2R);
calc_rev_wheel((BYTE *) &W3, (BYTE *)&W3R);
IW1 = 0;
IW2 = 0;
IW3 = 0;
/* 恩尼格玛设置结束 ... */
k_thread_access_grant(k_current_get(), &allforone);
/* 创建 enc 线程，初始化内存域并添加分区，然后将线程添加到域中 */
tENC = k_thread_create(&enc_thread, enc_stack, STACKSIZE,
(k_thread_entry_t)enc, NULL, NULL, NULL, -1, K_USER,
K_FOREVER);
k_thread_access_grant(tENC, &allforone);
/* 使用 K_FOREVER 后跟 k_thread_start */
printk("ENC 线程已创建 %p\n", tENC);
ret = k_mem_domain_init(&enc_domain, ARRAY_SIZE(enc_parts), enc_parts);
__ASSERT(ret == 0, "enc_domain 上的 k_mem_domain_init() 失败 %d", ret);
ARG_UNUSED(ret);
printk("分区已添加到 enc_domain\n");
k_mem_domain_add_thread(&enc_domain, tENC);
printk("enc_domain 已创建\n");
tPT = k_thread_create(&pt_thread, pt_stack, STACKSIZE,
(k_thread_entry_t)pt, NULL, NULL, NULL, -1, K_USER,
K_FOREVER);
k_thread_access_grant(tPT, &allforone);
printk("PT 线程已创建 %p\n", tPT);
ret = k_mem_domain_init(&pt_domain, ARRAY_SIZE(pt_parts), pt_parts);
__ASSERT(ret == 0, "pt_domain 上的 k_mem_domain_init() 失败 %d", ret);
k_mem_domain_add_thread(&pt_domain, tPT);
printk("pt_domain 已创建\n");
tCT = k_thread_create(&ct_thread, ct_stack, STACKSIZE,
(k_thread_entry_t)ct, NULL, NULL, NULL, -1, K_USER,
K_FOREVER);
k_thread_access_grant(tCT, &allforone);
printk("CT 线程已创建 %p\n", tCT);
/* 为 CT 重用默认内存域 */
ret = k_mem_domain_add_partition(&k_mem_domain_default, &ct_part);
if (ret != 0) {
printk("无法将 ct_part 添加到内存域 (%d)\n", ret);
k_oops();
}
printk("ct 分区已安装\n");
ret = k_mem_domain_add_partition(&k_mem_domain_default, &blk_part);
if (ret != 0) {
printk("无法将 blk_part 添加到内存域 (%d)\n", ret);
k_oops();
}
printk("blk 分区已安装\n");
k_thread_start(&enc_thread);
/* 启动所有三个线程。enc 先执行初始化步骤 */
printk("ENC 线程已启动\n");
k_thread_start(&pt_thread);
printk("PT 线程已启动\n");
k_thread_start(&ct_thread);
k_sem_give(&allforone);
printk("CT 线程已启动\n");
}
/* enc 线程的工作是从 pt 线程复制内存并加密到本地缓冲区，然后复制到 ct 线程 */
void enc(void) {
int index, index_out;
while (1) {
k_sem_take(&allforone, K_FOREVER);
if (fBUFIN == 1) { /* 1 表示处理文本 */
printk("ENC 线程收到数据\n");
/* 从共享内存复制消息并清除标志 */
memcpy((void *)&enc_pt, (void *)BUFIN, SAMP_BLOCKSIZE);
printk("ENC PT 消息: %s\n", (char *)&enc_pt);
fBUFIN = 0;
/* 加密工作 ... */
/* 重置恩尼格玛引擎轮：最好作为标志选项 */
IW1 = 7;
IW2 = 2;
IW3 = 3;
/* 编码 */
memset((void *)&enc_ct, 0, SAMP_BLOCKSIZE);
for (index = 0, index_out = 0; index < SAMP_BLOCKSIZE; index++) {
if (enc_pt[index] >= 'a' && enc_pt[index] <= 'z') {
enc_ct[index_out] =
(BYTE) enig_enc((BYTE) enc_pt[index]);
index_out++;
}
}
/* 检查 CT 标志 */
while (fBUFOUT != 0) {
k_sleep(K_MSEC(1));
}
/* ct 线程已清除缓冲区 */
memcpy((void *)&BUFOUT, (void *)&enc_ct, SAMP_BLOCKSIZE);
fBUFOUT = 1;
}
k_sem_give(&allforone);
}
}
/* pt 函数将数据推送到 enc 线程 */
void pt(void) {
k_sleep(K_MSEC(20));
while (1) {
k_sem_take(&allforone, K_FOREVER);
if (fBUFIN == 0) { /* 发送消息进行编码 */
printk("\nPT 正在发送消息 1\n");
memset((void *)&BUFIN, 0, SAMP_BLOCKSIZE);
memcpy((void *)&BUFIN, (void *)&ptMSG, sizeof(ptMSG));
fBUFIN = 1;
}
k_sem_give(&allforone);
k_sem_take(&allforone, K_FOREVER);
if (fBUFIN == 0) { /* 发送消息进行解码 */
printk("\nPT 正在发送消息 1'\n");
memset((void *)&BUFIN, 0, SAMP_BLOCKSIZE);
memcpy((void *)&BUFIN, (void *)&ptMSG2, sizeof(ptMSG2));
fBUFIN = 1;
}
k_sem_give(&allforone);
k_sleep(K_MSEC(50));
}
}
/* ct 等待 fBUFOUT = 1，然后复制消息，清除标志并打印 */
void ct(void) {
char tbuf[60];
while (1) {
k_sem_take(&allforone, K_FOREVER);
if (fBUFOUT == 1) {
printk("CT 线程收到消息\n");
memset((void *)&tbuf, 0, sizeof(tbuf));
memcpy((void *)&tbuf, (void *)BUFOUT, SAMP_BLOCKSIZE);
fBUFOUT = 0;
printk("CT 消息: %s\n", (char *)&tbuf);
}
k_sem_give(&allforone);
}
}
```

你应该在多个开发板、QEMU 和 Renode 上尝试运行此代码。


# 5. 消息队列、管道、邮箱和工作队列

消息队列、邮箱和管道既提供了生产者与消费者（发送方与接收方）之间的同步机制，也提供了必要时的数据临时存储功能。工作队列则用于存储待处理的工作请求。

这些机制底层依赖于数据结构、算法和 API（应用程序编程接口）。

对于消息队列而言，当其实例被创建时，消息的最大尺寸以及与该消息队列关联的环形缓冲区所能存储的最大消息数量是固定的。而邮箱则允许线程发送和接收任意大小的消息，并使用消息描述符——一种包含指向相关消息指针的数据结构。

消息队列和邮箱处理的是完整的消息，而管道则用于流式数据传输。与 POSIX 管道不同，Zephyr 管道不与文件描述符关联。

图 5-1 展示了一个常见的嵌入式系统应用场景。

![](img/600499_1_En_5_Fig1_HTML.jpg)

流程图表示一个序列，依次经过传感器、传感器读数采样器、输入队列、数据分析器、事件队列、事件记录器和存储。

图 5-1

常见的嵌入式系统应用场景

在此场景中，存在三个线程：一个负责获取传感器数据并将其写入输入队列的线程，一个负责分析输入数据并据此识别应用事件的线程，以及最后一个负责从事件队列中检索事件信息并将事件详情写入日志文件的线程。

更复杂的场景可能涉及应用程序从多个传感器拉取数据、向执行器写入命令，以及通过 BLE 或以太网等通信链路接收指令和命令。

## Zephyr 消息队列

Zephyr 消息队列可以被视为一个能够容纳固定大小数据项集合的容器。数据项的大小及其包含的数据由所实现的应用程序决定。创建消息队列时，也会指定其能容纳的最大数据项数量。Zephyr 消息队列 API 及其实现提供了向队列添加和移除数据项的逻辑，并提供了阻塞语义：当线程试图从空消息队列中检索消息时，会表现出可配置的阻塞行为（立即返回（`K_NO_WAIT`）、无限期阻塞（`K_FOREVER`）、阻塞指定超时时间）。类似地，当消息队列为空时，尝试从中读取数据也会表现出阻塞语义。

在使用消息队列时，必须考虑可能的使用场景。这些场景包括：处理消息队列已满时消息发送者尝试向队列投递消息的情况，以及消息接收者尝试从空消息队列接收消息的情况。配置消息队列时，需要决定要使用的消息大小以及队列要容纳的最大消息数量。

## 消息队列 – 技术细节与消息队列 API

Zephyr 消息队列是一种内核对象，可供线程和 ISR（中断服务例程）用于异步发送和接收固定大小的数据项。

一个应用程序可以有多个消息队列，可定义的消息队列数量受可用 RAM 限制。消息队列的大小是固定的，无法由运行中的线程动态更改。从应用程序的角度来看，消息队列的主要特征是它拥有一个环形缓冲区，该缓冲区最多可容纳指定数量的数据项。这些数据项具有固定的字节大小，环形缓冲区能容纳的数据项数量以及数据项的大小在创建消息队列实例时定义。

Zephyr 要求消息队列的环形缓冲区按 N 字节边界对齐，其中 N 是 2 的幂（即 1、2、4、8 等），并且数据项大小也必须是 N 字节的倍数。创建后，必须初始化消息队列，使其环形缓冲区设置为空（数据项计数为 0）。

ISR 或线程可以向消息队列发送一个数据项。发送数据项时，如果有线程正在等待，则数据项会被发送给该等待线程；否则，数据项会被复制到消息队列的环形缓冲区中。消息被复制到的内存区域必须与为内存队列数据项定义的大小相同。

如果线程在环形缓冲区已满时尝试发送数据项，发送线程可以选择等待空间变得可用。多个发送线程可以等待一个已满的环形缓冲区，当空间变得可用时，被解除阻塞的将是优先级最高的线程，或者，在多个线程优先级相同的情况下，是等待时间最长的线程。

当从消息队列中获取（接收）数据时，数据会被复制到接收线程提供的指定区域，该区域的大小等于数据项的大小。

如果线程尝试从空缓冲区中获取数据项，可以为该尝试指定一个线程等待的超时时间。多个线程可以等待一个空的邮箱，并且，与发送数据时的情况类似，当数据变得可用时，被解除阻塞的将是优先级最高的线程，或者，在多个线程优先级相同的情况下，是等待时间最长的线程。

Zephyr 消息队列 API 还提供了一种方法，用于窥视队列头部的消息，而无需将其从队列中移除。

使用消息队列时需要注意的一个重要点是经由消息队列传输的数据量。通常，消息队列应用于传输相对少量的数据。这是因为在写入或读取数据时，数据中断会被锁定，因此涉及的数据量越大，延迟就越高。传输较大数据量时的常见做法是使用指向相关数据项的指针，而不是直接传输数据项本身。



## 消息队列 API 函数概述

该 API 包含用于创建和初始化消息队列的函数，以及用于向消息队列发送消息和从消息队列获取消息的函数。

其功能总结如下：

`void k_msgq_init(struct k_msgq *msgq, char *buffer, size_t msg_size, uint32_t max_msgs)` 用于在消息队列结构和消息队列缓冲区的内存已分配后，初始化一个消息队列。

`int k_msgq_alloc_init(struct k_msgq *msgq, size_t msg_size, uint32_t max_msgs)` 用于初始化一个消息队列，并从调用线程的内存资源池中分配所需的内存。

`int k_msgq_put(struct k_msgq *msgq, const void *data, k_timeout_t timeout)` 用于将消息放入（发送到）消息队列，或者放入一个正在等待空队列的线程（如果有线程在等待）。

`int k_msgq_get(struct k_msgq *msgq, void *data, k_timeout_t timeout)` 用于从消息队列中获取一条消息。

还有一些方法用于窥探队列头部的消息项，以及丢弃消息队列中所有未接收的消息。在窥探操作中，数据项会被复制到一个足够容纳该数据的指定区域。窥探的一个可能用途是检查数据的有效性和安全性，如果数据检查通过，则可以从消息队列中检索该数据以供应用程序处理，否则检索并丢弃。

`int k_msgq_peek(struct k_msgq *msgq, void *data)` 执行一次读取操作，但不会将该数据项从消息队列中移除。

`void k_msgq_purge(struct k_msgq *msgq)` 通过丢弃消息队列中所有未接收的消息来执行清理操作。同时，任何因等待向该消息队列发送消息而阻塞的线程都将被解除阻塞。与这些解除阻塞的线程相关联的 `put` 调用将返回一个 `ENOMSG` 错误码。

其他 API 方法包括：

`uint32_t k_msgq_num_free_get(struct k_msgq *msgq)` 用于查询消息队列中的可用空闲空间。

`void k_msgq_get_attrs(struct k_msgq *msgq, struct k_msgq_attrs *attrs)` 用于查询消息队列的属性。

`uint32_t k_msgq_num_used_get(struct k_msgq *msgq)` 用于查询消息队列中的消息数量，以及一个用于释放与消息队列环形缓冲区相关联的内存的方法。

`int k_msgq_cleanup(struct k_msgq *msgq)` 用于释放为队列分配的缓冲区以及为环形缓冲区分配的内存。

## 消息队列示例

此示例涉及一个场景：按下某个按钮会触发向消息队列写入一条消息，而按下另一个不同的按钮则会触发从该消息队列中检索一条消息。

这些消息包含供消息接收者使用的信息。

一条消息数据项包含两个字段：一个用于标识要闪烁的 LED，另一个用于指定该 LED 需要闪烁的次数。本例中的闪烁周期设置为一个常数值，此处为 200 毫秒。消息项是从启动期间生成的一组可能消息中随机选取的。检索消息项的线程不仅会按指定次数闪烁目标 LED，还会在执行闪烁序列期间设置一个忙碌标志。

当忙碌标志被设置时，按下触发接收消息的按钮将不会产生任何效果。

所演示的示例描述的是针对 nRF52840 DK 开发板的构建，但该示例也可以为其他开发板构建，并能在 Renode 和 QEMU 中运行。

这些按钮连接到配置为具有边沿触发中断的 GPIO 引脚。

按钮按下将由检测目标按钮上边沿触发中断的中断处理程序来处理。中断将通过使用二进制计数信号量来触发数据的发送或接收。

在这种情况下，中断处理程序将控制那些向消息队列写入消息和从消息队列读取消息的线程的行为。

此示例的目的是提供一些见解，说明 Zephyr 应用程序如何利用 Zephyr 中可用的一些同步和消息传递机制，一些使用 Zephyr GPIO 驱动程序框架的方法，此外，还说明了 Zephyr 如何支持伪随机数生成。



## 练习场景描述

本场景的要点如图 5-2 所示。

![](img/600499_1_En_5_Fig2_HTML.jpg)

该图展示了按钮 1 和按钮 2 被按下时的场景。当按钮 1 被按下时，ISR 释放写信号量。当按钮 2 被按下时，ISR 释放读信号量。

**图 5-2**

按钮控制消息队列的读写

在此场景中，按钮 1 按下中断处理程序对一个同步二进制信号量（即发送者信号量）执行 `give` 操作，而消息发送线程正阻塞在该信号量上。

消息发送线程本身在一个循环中运行。在循环开始时，该线程对同步二进制信号量执行 `take` 操作。这意味着，除非按钮 1 被按下并释放了同步发送者信号量，否则该线程将在下一次循环迭代时阻塞。一旦解除阻塞，该线程就会向消息队列发送一条消息。消息数据指定了要闪烁哪个 LED 以及闪烁次数。当消息队列已满时，控制台会输出一条“邮箱已满”的消息，并且按钮 1 的按下将不再产生其他效果。

按钮 2 按下中断处理程序对一个同步二进制信号量（即接收信号量）执行 `give` 操作，而接收线程正阻塞在该信号量上。同样，消息接收线程本身也在一个循环中运行。在循环开始时，该线程对同步二进制信号量执行 `take` 操作。这意味着，除非按钮 2 被按下并释放了同步发送者信号量，否则该线程将在下一次循环迭代时阻塞。一旦解除阻塞，该线程就会从消息队列中获取一条消息。接收线程会将接收到的消息的详细信息发送到控制台，并根据消息中的信息，使指定的 LED 闪烁指定的次数。在 LED 闪烁期间，会设置一个忙碌标志，如果在闪烁过程中按下了按钮 2，则控制台会输出一条“忙碌”消息，并且按钮 2 按下处理程序不会从邮箱队列中检索消息。如果消息队列为空，则控制台会输出一条“邮箱为空”的消息。

用于定义存储在消息队列中的消息类型以及为消息队列设置环形缓冲区内存的代码片段如下所示：

```
struct k_msgq shd_msgq;
struct data_item_type {
uint32_t num_flashes;
uint32_t which_led;
};
char __aligned(4) shd_msgq_buffer[10U * sizeof(struct data_item_type)];
void main(void) {
...
k_msgq_init(
&shd_msgq, shd_msgq_buffer, sizeof(struct data_item_type), 10U);
...
}
```

应用程序中使用的消息数组按如下方式设置和初始化：

```
struct data_item_type {
uint32_t num_flashes;
uint32_t which_led;
};
struct data_item_type test_patterns[10];
struct patternsCollection {
uint32_t size;
struct data_item_type * patterns;
} patternData;
void init_test_patterns(struct data_item_type* test_patterns_arry, uint32_t arr_size) {
int i;
for (i = 0; i < 10; i++) {
test_patterns_arry[i].num_flashes =
(sys_rand32_get() % 10U) + 1;
test_patterns_arry[i].which_led =
(sys_rand32_get() % 2U) + 1;
}
}
void main(void) {
...
init_test_patterns(test_patterns,
sizeof(test_patterns) / sizeof (struct data_item_type));
patternData.size =
sizeof(test_patterns) / sizeof (struct data_item_type);
patternData.patterns = test_patterns;
...
}
```

与两个按钮及其关联的回调结构相对应的全局变量按以下方式定义：

```
static const struct gpio_dt_spec button1 =
GPIO_DT_SPEC_GET_OR(SW0_NODE, gpios, {0});
static struct gpio_callback button1_cb_data;
static const struct gpio_dt_spec button2 =
GPIO_DT_SPEC_GET_OR(SW1_NODE, gpios,{0});
static struct gpio_callback button2_cb_data;
```

全局“工作”标志以及按钮按下中断回调函数的代码定义如下一个代码片段所示：

```
uint32_t working = 0;
void button1_pressed(const struct device *dev,
struct gpio_callback *cb, uint32_t pins)
{
printk("Button1 pressed at %" PRIu32 "\n", k_cycle_get_32());
/* triggers posting of data to message queue */
k_sem_give(&b1_sem);
printk("button1 press sem give \n");
}
void button2_pressed(const struct device *dev,
struct gpio_callback *cb,uint32_t pins){
printk("Button2 pressed at %" PRIu32 "\n", k_cycle_get_32());
if (!working){
/* Triggers retrieval of message from message queue */
k_sem_give(&b2_sem);}
else {
printk("Busy\n");
}
}
```

main 函数中用于设置按钮中断处理程序的代码如下所示：

```
void main(void) {
...
if (!device_is_ready(button1.port)) {
printk("Error: button1 device %s is not ready\n", button1.port->name);
return;
}
if (!device_is_ready(button2.port)) {
printk("Error: button2 device %s is not ready\n", button2.port->name);
return;
}
ret = gpio_pin_configure_dt(&button1, GPIO_INPUT);
if (ret != 0) {
printk("Error %d: failed to configure %s pin %d\n",
ret, button1.port->name, button1.pin);
return;
}
ret = gpio_pin_configure_dt(&button2, GPIO_INPUT);
if (ret != 0) {
printk("Error %d: failed to configure %s pin %d\n",
ret, button1.port->name, button1.pin);
return;
}
ret = gpio_pin_interrupt_configure_dt(&button1,
GPIO_INT_EDGE_TO_ACTIVE);
if (ret != 0) {
printk("Error %d: failed to configure interrupt on %s pin %d\n",
ret, button1.port->name, button1.pin);
return;
}
ret = gpio_pin_interrupt_configure_dt(&button2,
GPIO_INT_EDGE_TO_ACTIVE);
if (ret != 0) {
printk("Error %d: failed to configure interrupt on %s pin %d\n",
ret, button2.port->name, button2.pin);
return;
}
gpio_init_callback(&button1_cb_data, button1_pressed,
BIT(button1.pin));
gpio_add_callback(button1.port, &button1_cb_data);
printk("Set up button at %s pin %d\n", button1.port->name,
button1.pin);
gpio_init_callback(&button2_cb_data, button2_pressed,
BIT(button2.pin));
gpio_add_callback(button2.port, &button2_cb_data);
printk("Set up button at %s pin %d\n", button2.port->name,
button2.pin);
...
}
```

如说明代码工作原理的图表以及应用程序工作方式的描述所示，可以看出该应用程序相对简单。大部分细节工作在于理解 Zephyr 的 GPIO 框架以及它如何在特定的目标处理器和目标板上实现。

这涉及到理解如何使用 Zephyr 提供的各种便捷宏来将 GPIO 引脚配置为输入引脚或输出引脚。在此示例中，相关的输出引脚是驱动目标板上 LED 的那些引脚。在此示例中，仅使用了两个 LED，即 led1 和 led2。设置这些 LED 的代码片段如下所示：

可以使用 Zephyr 便捷宏，基于设备树配置文件中设置的别名来定义全局变量 `led1` 和 `led2`。

```
static struct gpio_dt_spec led1 =
GPIO_DT_SPEC_GET_OR(DT_ALIAS(led0), gpios, {0});
static struct gpio_dt_spec led2 =
GPIO_DT_SPEC_GET_OR(DT_ALIAS(led1), gpios, {0});
```

LED 的配置和设置如下代码所示：



```
void main (void) {
...
if (led1.port && !device_is_ready(led1.port)) {
printk("Error %d: LED device %s is not ready; ignoring it\n",
ret, led1.port->name);
led1.port = NULL;
}
if (led1.port) {
ret = gpio_pin_configure_dt(&led1, GPIO_OUTPUT);
if (ret != 0) {
printk("Error %d: failed to configure LED device %s pin %d\n",
ret, led1.port->name, led1.pin);
led1.port = NULL;
} else {
printk("Set up LED at %s pin %d\n",
led1.port->name, led1.pin);
}
}
if (led2.port && !device_is_ready(led2.port)) {
printk("Error %d: LED device %s is not ready; ignoring it\n",
ret, led2.port->name);
led2.port = NULL;
}
if (led2.port) {
ret = gpio_pin_configure_dt(&led2, GPIO_OUTPUT);
if (ret != 0) {
printk("Error %d: failed to configure LED device %s pin %d\n",
ret, led2.port->name, led2.pin);
led2.port = NULL;
} else {
printk("Set up LED at %s pin %d\n",
led2.port->name, led2.pin);
}
}
...
}
```

发送和接收线程的代码并不特别复杂。

以下是发送线程函数（入口点）的代码：

```
void senderTF(struct k_msgq * shd_mqueue, struct k_sem * postSem, struct
patternsCollection * patts ) {
uint32_t which_pattern;
uint32_t res;
while(1) {
k_sem_take(postSem, K_FOREVER);
which_pattern = (sys_rand32_get() % patts->size);
printk("Sending %d %d \n",
patts->patterns[which_pattern].which_led,
patts->patterns[which_pattern].num_flashes);
res = k_msgq_put(shd_mqueue,
&(patts->patterns[which_pattern]), K_NO_WAIT);
if (res != 0) {
printk("Mailbox full\n");
}
}
}
```

这是接收线程函数（入口点）的代码：

```
void receiverTF(struct k_msgq * shd_mqueue,
struct k_sem * recvSem, void * param) {
uint32_t ret;
struct data_item_type msg;
struct gpio_dt_spec * ledp = NULL;
uint32_t num_flashes;
uint32_t i;
while(1) {
k_sem_take(&b2_sem, K_FOREVER);
ret = k_msgq_get(shd_mqueue, &msg, K_NO_WAIT);
if(ret != 0) {
printk("Mailbox empty\n");
}
else {
switch (msg.which_led) {
case 1:
ledp = &led1;
break;
case 2:
ledp = &led2;
break;
default:
printk("Invalid LED\n");
}
num_flashes = msg.num_flashes;
working = 1;
printk("Led %d, number of flashes %d\n",
msg.which_led, msg.num_flashes);
for (i = 0; i < num_flashes; i++) {
ret = gpio_pin_toggle_dt(ledp);
if (ret < 0) {
return;
}
k_msleep(SLEEP_TIME_MS);
ret = gpio_pin_toggle_dt(ledp);
if (ret < 0) {
return;
}
k_msleep(SLEEP_TIME_MS);
}
working = 0;
}
}
}
```

接收器和发送器线程可以使用 Zephyr 便捷宏进行实例化。

```
K_THREAD_DEFINE(msgq_sender_id, STACKSIZE, senderTF, \
&shd_msgq, &b1_sem, &patternData, PRIORITY, 0, 0);
K_THREAD_DEFINE(msgq_receiver_id, STACKSIZE, receiverTF, &shd_msgq, \ &b2_sem, NULL, PRIORITY, 0, 0);
```

`prj.conf` 文件非常简单：

```
CONFIG_GPIO=y
CONFIG_ENTROPY_GENERATOR=y
CONFIG_TEST_RANDOM_GENERATOR=y
```

除了 GPIO 之外，该项目还使用了生成伪随机数所需的 Zephyr 模块。

为 nRF52840 目标板构建项目，并使用 PuTTY 提供终端控制台，会产生如下输出：

```
*** Booting Zephyr OS build v3.1.99-ncs1-1  ***
Set up button at gpio@50000000 pin 11
Set up button at gpio@50000000 pin 12
Set up LED at gpio@50000000 pin 13
Set up LED at gpio@50000000 pin 14
Button1 pressed at 332343
button1 press sem give
Sending 2 5
Button1 pressed at 460261
button1 press sem give
Sending 1 4
Button1 pressed at 658118
button1 press sem give
Sending 1 9
Button2 pressed at 770119
Led 2, number of flashes 5
Button2 pressed at 862307
Led 1, number of flashes 4
Button2 pressed at 899629
Busy
Button2 pressed at 971006
Led 1, number of flashes 9
Button2 pressed at 1061342
Busy
Button2 pressed at 1102722
Mailbox empty
```

## Zephyr 邮箱

邮箱是一种内核对象，它扩展了消息队列对象的功能。线程可以使用邮箱以同步或异步方式发送和接收任意大小的消息，可定义的邮箱数量仅受可用 RAM 限制。邮箱实例通过其内存地址引用，并拥有一个已发送但尚未接收的消息的发送队列，以及一个等待接收消息的线程的接收队列。在开始使用邮箱之前，必须对其进行初始化，将其两个队列都设置为空。由于邮箱是为线程间的消息交换而设计的，ISR（中断服务例程）不能使用邮箱交换消息，因为 ISR 不与任何线程关联。

邮箱的使用模式涉及发送线程发送消息和接收线程接收消息。一条消息只能被一个线程接收，因为 Zephyr 的实现不支持点对多点（多播）和广播消息。此外，使用邮箱交换的消息是以非匿名方式处理的。参与交换的线程知道另一个线程的身份。实际上，一个线程甚至可以指定它感兴趣的邮件消息的线程身份。例如，此功能可用于实现一个管理和监控线程，该线程根据从多个被管理线程接收到的信息来控制这些线程。当需要同步多个任务时，可以使用 Zephyr 事件。事件可用于指示已发生某些条件集，并可通知多个线程。当只涉及少量数据时，事件提供了一种将少量数据同时传递给多个线程的方法。

## 邮箱消息格式

邮箱消息与一个消息描述符（一种数据结构）相关联，该描述符指定消息数据的起始地址以及邮箱应如何处理该消息。邮箱消息发送线程和邮箱消息接收线程在访问邮箱时需要提供一个消息描述符。兼容的发送和接收线程之间进行消息交换需要消息描述符。在消息交换期间，邮箱会修改（更新）消息描述符字段，以便发送线程和接收线程可以跟踪消息交换。邮箱消息本身可以包含零个或多个字节的消息数据。应用程序定义了要交换的邮件消息的大小和格式，并且这些格式可能因消息而异。发送和接收线程必须提供用于保存消息的消息缓冲区内存。

没有关联缓冲区，因此没有数据字节的消息是空消息。在 Zephyr 邮箱术语中，有关联消息缓冲区但该消息缓冲区中没有数据的消息不是空消息。

## 邮箱消息生命周期

邮箱消息的生命周期相对简单。消息由发送线程创建并传递给邮箱。邮箱拥有该消息的所有权，直到该消息实际被交给接收线程。接收线程可以选择在从邮箱接收消息时检索消息数据，也可以在后续的邮箱操作中执行数据检索。一旦接收线程完成数据检索，邮箱就可以删除该邮箱消息。



## 邮箱发送与接收线程的兼容性

在 Zephyr 邮箱实现中，如前所述，发送线程可以指定消息要发送到的线程的地址（标识）。`K_ANY` 标识符表示“发送给任意接收线程”。同样，接收线程可以指定其希望从中接收消息的线程地址。`K_ANY` 可用于表示该线程愿意接收来自任何发送线程的消息。消息只能在兼容的线程之间交换。

例如，当线程 A 专门向线程 B 发送消息时，如果线程 B 表示愿意接收来自线程 A 的消息，或者愿意接收任何消息，那么线程 B 就可以接收该消息。如果线程 B 试图接收来自线程 C 的消息，则消息交换不会发生。线程 C 无法接收专门发送给线程 B 的消息，即使线程 C 愿意接收来自线程 A 的消息，或者愿意接收来自任何线程的消息。

## 邮箱消息发送——同步与异步

邮箱消息的发送方和接收方可以使用同步方式或异步方式。同步交换涉及阻塞发送线程，直到接收线程完全接收到消息。在异步交换中，发送线程不会阻塞，可以继续运行并执行后续工作。发送策略（同步或异步）由发送线程决定。

在同步交换中，流控制是隐式的，因为发送线程发送消息的速度不能快于它们被接收的速度。该技术提供了一种隐式的流控制形式，防止发送线程生成消息的速度快于接收线程消费它们的速度。在异步消息交换中，可以通过让发送线程在尝试发送另一条消息之前，先检查先前发送的消息是否仍在邮箱中来实现流控制。

## 邮箱 API——数据类型与函数

Zephyr 邮箱 API 看似简单。这里将描述和解释该 API。“真正的乐趣”始于实现有效利用此 API 的实际应用程序。与嵌入式系统一贯的情况一样，牢记“资源有限，必须节约且有效地使用”这一原则非常重要。另一个重要的观察点是，Zephyr RTOS API 可用于发送可变大小（包括大小为零）的消息，这在来自各种连接传感器（例如，不同的 I2C 和 SPI 传感器）的数据响应大小可能不同的应用中非常有用。

Zephyr 邮箱对象通过定义正确类型的变量然后初始化它来创建。邮箱变量的类型为 `k_mbox`，初始化方法是 `k_mbox_init()`，定义和初始化一个空邮箱的基本代码模式是：

```
struct k_mbox some_mailbox;
k_mbox_init(&some_mailbox);
```

Zephyr 提供了 `K_MBOX_DEFINE` 宏，用于在编译时定义和初始化邮箱，以下代码片段将产生与前一个片段中两行代码相同的效果：

```
K_MBOX_DEFINE(some_mailbox);
```

## 消息描述符

消息描述符是类型为 `k_mbox_msg` 的结构体实例。该结构体包含可在应用程序中使用的字段，以及其他仅供邮箱内部使用的字段。供应用程序使用的字段是 `info`、`size`、`tx_data`、`tx_target_thread` 和 `rx_source_thread`：

*   `info` 是一个应用程序定义的 32 位值，可以在发送方和接收方之间交换。这种交换可以双向进行。发送方可以在消息交换期间向接收方传递一个值。接收方可以在同步消息交换中向发送方传递一个值。回想一下，在同步交换中，发送线程会阻塞，直到消息被接收线程完全处理；而在异步交换中，发送线程不会等待消息被另一个线程接收才继续执行。

*   `size` 是消息数据的大小（以字节为单位），在发送空消息或发送不包含任何数据的缓冲区时可以设置为零。接收消息时，`size` 指定所需的最大数据量，如果不需要消息数据则设置为零。当消息被接收时，邮箱会将该字段更新为实际交换的数据字节数。

*   `tx_data` 是指向发送线程使用的消息缓冲区的指针。发送空消息时，它被设置为 NULL；接收消息时，此字段未初始化。

*   `tx_target_thread` 是消息目标线程的地址（ID）。如果意图允许任何线程接收消息，则将其设置为 `K_ANY`。接收消息时此值不会被初始化，因为邮箱会用实际接收消息的接收者的地址来更新此字段。

*   `rx_source_thread` 是期望从中接收消息的线程的地址。如果接受任何线程发送的消息，则将其设置为 `K_ANY`。发送消息时此字段不会被初始化，因为当消息放入邮箱时，邮箱会用实际发送者的地址来更新此字段。

## 发送和接收 Zephyr 邮箱消息

Zephyr 邮箱具有许多功能，要充分利用它，几乎肯定需要决定使用哪些功能以及如何使用它们。尝试构建一个涵盖所有这些功能的 UML 时序图将导致一个非常大、复杂且难以理解的图表，这违背了使用 UML 图表的初衷。更好的方法可能是设计各种场景，说明可能的使用模式和多个线程通过公共邮箱交换信息的情况，然后在检查示例时，考虑实践中遵循的各种模式。同样值得考虑的是，分析此类模式和场景对于应用程序代码的单元测试有很大帮助。

以下是几个示例场景：

**场景 1**

邮箱为空。

一个消费者线程正在等待消息，并且它是邮箱接收队列中唯一的线程。

发送线程发送一条不针对任何特定线程 ID 的消息。

消息直接发送给接收线程。

**场景 2**

邮箱不为空。

邮箱接收队列为空。

发送线程发送一条消息，该消息被放入邮箱发送队列，该队列按优先级和到达时间顺序对消息进行排序。

一个消费者线程请求一条消息。

这些场景存在变体，涉及针对特定线程的消息以及仅对某些消息感兴趣的线程。



## 发送消息

发送消息时所遵循的步骤顺序是完全合乎逻辑的。要发送消息，发送线程会先创建（获取）它想要发送的数据（如果有的话）。然后，它会创建一个描述待发送消息的消息描述符。

最后，发送线程调用邮箱发送 API 来启动消息交换。如果已经有一个等待中的兼容线程，消息会立即传递给该线程；否则，消息会被添加到邮箱的发送队列中。

邮箱的发送队列可以包含多条消息，这些消息会根据发送线程的优先级进行排序。相同优先级的消息则按照从最旧到最新的顺序排列，以便最旧的消息能够被优先接收。

在同步发送操作的情况下，正常完成意味着接收线程已经收到了消息，并且实际上已经取回了消息数据。如果在发送线程指定的超时时间之前消息未被接收，那么该消息会从邮箱的发送队列中移除，并且该发送操作被视为失败。

当发送操作成功完成时，发送线程可以通过读取消息描述符的 `rx_source_thread` 字段来找出是哪个线程实际接收了消息。类似地，通过读取相应的字段，它可以找出实际交换了多少数据，以及接收线程提供的应用程序定义的信息值。

在同步传输中，一旦消息被接收，接收线程取回消息数据并解除发送线程阻塞所需的时间没有限制。

因此，同步发送操作可能会无限期地阻塞发送线程，即使该线程指定了最大等待时间。这是因为超时时间只限制了邮箱在消息被其他线程接收之前等待的时间。在使用邮箱实现和测试应用程序时，需要考虑出现这种情况的可能性。

在异步发送操作的情况下，操作会立即完成，发送线程可以继续执行其他任务。发送线程可以选择指定一个信号量，当消息被邮箱删除时（例如，在消息被接收线程接收并且其数据被取回后立即发生），邮箱会给出该信号量。该信号量可用作流量控制机制的一部分，以确保邮箱在任何给定时间点，来自一个发送线程（或一组发送线程）的消息数量不超过应用程序指定的数量。

同样值得注意的是，当消息是异步发送时，发送线程无法确定哪个线程接收了消息、交换了多少数据，或者接收线程提供的应用程序定义的信息值。

以下代码片段展示了如何使用邮箱，以同步方式将 4 字节的随机值传递给任何需要随机值的消费线程。在这种情况下，由于消息的“info”字段包含了所有需要的数据，因此无需使用消息的数据部分。

```
void producer_thread(void) {
struct k_mbox_msg send_msg;
while (1) {
/* 生成要发送的随机值 */
uint32_t some_random_value = sys_rand32_get();
/* 设置要发送的空消息 */
send_msg.info = some_random_value;
send_msg.size = 0;
send_msg.tx_data = NULL;
send_msg.tx_block.data = NULL;
send_msg.tx_target_thread = K_ANY;
/* 以同步模式发送消息 */
k_mbox_put(&some_mailbox, &send_msg, K_FOREVER);
}
}
```

下一个代码片段展示了一种编码习惯，用于使用消息缓冲区将数据同步发送到邮箱，以便传递给任何希望接收该数据的消费线程。

这段代码使用邮箱，以同步方式将可变大小的请求从生产线程传递给任何想要接收它的消费线程。在这里，消息的“info”字段用于交换关于每个线程可以处理的最大消息缓冲区大小的信息。

```
void producer_thread(void){
char buffer[128];
int buffer_bytes_used;
struct k_mbox_msg send_msg;
while (1) {
/* 生成/获取要发送的数据 */
...
buffer_bytes_used = ... ;
memcpy(buffer, data_to_send, buffer_bytes_used);
/* 填充 k_mbox_msg 字段 */
send_msg.info = buffer_bytes_used;
send_msg.size = buffer_bytes_used;
send_msg.tx_data = buffer;
send_msg.tx_block.data = NULL;
send_msg.tx_target_thread = K_ANY;
/* 以同步模式发送消息 */
k_mbox_put(&some_mailbox, &send_msg, K_FOREVER);
/* 到达此处时，info、size 和 tx_target_thread
字段已被更新 */
/* 然后可以检查消息数据是否被
完全接收 */
if (send_msg.size < buffer_bytes_used) {
printf("可能丢失数据");
printf("接收者取回了 %d 字节", send_msg.info);
}
}
}
```



## 接收邮箱消息

线程为接收邮箱消息所需遵循的步骤顺序非常直接：

*   首先，线程为其希望接收的消息创建一个消息描述符。

*   然后，它使用邮箱接收 API 来检索消息。

*   邮箱会通过搜索其发送队列来尝试满足请求，如果邮箱中存在合适的消息，它将从找到的第一个兼容线程中取出该消息。

*   如果没有兼容的线程，接收线程可以选择阻塞等待，直到有消息到达，或等待 API 调用中指定的时间。如果在到期时间限制到达之前没有兼容的线程到达，则视为失败。

*   一旦接收操作完成，接收线程可以检查消息描述符中的消息详情。

多个线程可以同时在邮箱的接收队列上等待。

*   线程按优先级排序，在多个线程具有相同优先级的情况下，选择的是等待时间最长的线程（即最先到达邮箱的线程）。

消息接收的顺序将受到消息描述符中指定的线程兼容性约束的影响。这可能导致线程不一定按先进先出（FIFO）顺序接收消息，例如，在这样一种场景中：线程 A 正在等待仅从线程 X 接收消息，稍后线程 B 到达并等待从线程 Y 接收消息。在这种情况下，来自线程 Y 且指向任何线程的消息将被传递给线程 B，而线程 A 将继续等待。

接收线程可以控制它从传入消息中检索的数据量以及这些数据的存放位置。例如，线程可以选择获取全部消息数据、部分数据或完全不获取。

检索消息数据的可能选项要么是在接收时检索数据，要么是在稍后的时间点将数据检索到指定的消息缓冲区中。

以下示例将概述通过在接收消息时指定消息缓冲区的实际位置和大小，在接收时从邮箱检索数据的惯用方法。在这种情况下，邮箱会将消息数据复制到指定的接收缓冲区，作为接收操作的一部分。如果消息缓冲区的大小小于发送的数据量，则未复制的数据将丢失。如果数据量小于缓冲区大小，则缓冲区的未使用部分保持不变。邮箱将使用已复制的字节数（如果有）更新接收线程的消息描述符。即时数据检索技术非常适合处理小尺寸消息。

以下代码片段演示了一个场景，该场景涉及使用邮箱通过即时数据检索来处理来自任何生产线程的可变大小请求。消息“info”字段提供了关于每个线程可以处理的最大消息缓冲区大小的数据交换信息。

```
void consumer_thread(void) {
struct k_mbox_msg recv_msg;
char buffer[128];
int i;
int total;
while (1) {
/* 设置接收消息字段 */
recv_msg.info = 128;
recv_msg.size = 128;
recv_msg.rx_source_thread = K_ANY;
/* 同步检索到达的消息 */
k_mbox_get(&some_mailbox, &recv_msg, buffer, K_FOREVER);
/* 到达此代码段时，
info、size 和 rx_source_thread 字段
已被更新 */
/* 检查是否收到了所有消息数据 */
if (recv_msg.info != recv_msg.size) {
printf("部分数据丢失 ");
printf("发送者尝试发送 %d 字节", recv_msg.info);
}
/* 处理接收到的数据 */
...
}
}
```

下一个代码片段说明了在稍后的时间点检索消息数据的场景。

接收线程通过指定消息缓冲区位置为 NULL 以及一个表示其愿意稍后检索的最大数据量的 size 值，来表明其打算在稍后的时间点检索消息数据。

在这种情况下，邮箱不会复制作为接收操作一部分发送的任何消息数据，但会更新接收线程的消息描述符，以指示有多少数据字节可供检索。

涉及接收线程的响应场景可以是以下之一：

*   如果消息描述符的 size 为零，则要么发送者的消息不包含数据，要么接收线程不想接收任何数据。在这种情况下，接收线程无需采取任何进一步操作，因为邮箱已经完成了数据检索并删除了消息。

*   如果消息描述符的 size 非零且接收线程打算检索数据，它将调用 `k_mbox_data_get()` 并提供一个消息缓冲区来保存数据。然后，邮箱会将数据复制到消息缓冲区中，并从邮箱中删除该消息。如果消息描述符的 size 非零但接收线程不希望检索数据，则线程必须调用 `k_mbox_data_get()` 并指定一个 NULL 的消息缓冲区。在这种情况下，邮箱将删除消息而不复制数据。

接下来的代码片段展示了如何在消息满足特定条件时，使用延迟数据检索机制从生产线程获取消息数据。实际上，这种机制可以过滤掉不需要的消息。在此示例中，由发送者提供的消息“info”字段充当消息分类器。

```
void consumer_thread(void) {
struct k_mbox_msg recv_msg;
char buffer[10000];
while (1) {
/* 准备接收消息 */
recv_msg.size = 10000;
recv_msg.rx_source_thread = K_ANY;
/* 获取消息，但不检索其数据 */
k_mbox_get(&some_mailbox, &recv_msg, NULL, K_FOREVER);
/* 基于 info 字段应用消息过滤器 */
if (is_message_type_ok(recv_msg.info)) {
/* 检索消息数据并删除消息 */
k_mbox_data_get(&recv_msg, buffer);
/* 处理 "buffer" 中的数据 */
...
} else {
/* 忽略消息数据并删除消息 */
k_mbox_data_get(&recv_msg, NULL);
}
}
}
```



## Zephyr 邮箱入门示例

本示例的场景涉及两个线程：一个发送线程和一个接收线程。发送线程将文本文件中的文本块发布到共享邮箱，接收线程检索这些文本块，并使用 `printk()` 在控制台中显示它们。

在此示例中，使用了同步传输模式。数据一旦到达共享邮箱，接收线程就会立即获取。在此示例中，发送线程向特定的接收线程发送邮件消息，而接收线程则从特定的发送线程接收消息。以此示例为起点，可以探索更复杂的 Zephyr 邮箱场景，以及分配和管理缓冲区的不同方案。与消息队列示例一样，按钮按下操作用于驱动发送和接收过程。

在此示例中，发送的数据包括刘易斯·卡罗尔（Lewis Carroll）的荒诞诗《炸脖龙》（Jabberwocky）的标题、作者和诗句。

要发送的数据设置如下代码片段所示：

```
const char title[] = "Jabberwocky\nBy Lewis Carroll\n";
const char verse1[] = "\'Twas brillig, and the slithy toves\n\tDid gyre and gimble in the wabe:\nAll mimsy were the borogoves,\n\tAnd the mome raths outgrabe.\n";
const char verse2[] = "\"Beware the Jabberwock, my son!\n\tThe jaws that bite, the claws that catch!\nBeware the Jubjub bird, and shun\n\tThe frumious Bandersnatch!\"";
const char verse3[] = "He took his vorpal sword in hand;\n\tLong time the manxome foe he sought—\nSo rested he by the Tumtum tree\n\tAnd stood awhile in thought.\n";
const char verse4[] = "And, as in uffish thought he stood,\n\tThe Jabberwock, with eyes of flame,\nCame whiffling through the tulgey wood,\n\tAnd burbled as it came!\n";
const char verse5[] = "One, two! One, two! And through and through\n\tThe vorpal blade went snicker-snack!\nHe left it dead, and with its head\n\tHe went galumphing back.\n";
const char verse6[] = "\"And hast thou slain the Jabberwock?\n\tCome to my arms, my beamish boy!\nO frabjous day! Callooh! Callay!\"\n\tHe chortled in his joy.\n";
const char verse7[] = "\'Twas brillig, and the slithy toves\n\tDid gyre and gimble in the wabe:\nAll mimsy were the borogoves,\n\tAnd the mome raths outgrabe.";
const char* poem[] = {title, verse1, verse2, verse3, verse4, verse5, verse6, verse7};
```

发送和接收使用全局固定大小的缓冲区：

```
char mailbox_send_buffer[256];
char mailbox_receive_buffer[256];
```

在此示例中，每次只交换一个数据块。一个很好的后续练习是设计一个场景，涉及向邮箱发送多条消息，并拥有多个发送线程和多个接收线程。

可以使用便捷宏在编译时定义生产者和消费者线程。

```
K_THREAD_DEFINE(mbox_sender_tid, STACKSIZE, senderTF, &shd_mbox, &b1_sem, poem, PRIORITY, 0, 0);
K_THREAD_DEFINE(mbox_receiver_tid, STACKSIZE, receiverTF, &shd_mbox, &b2_sem, NULL, PRIORITY, 0, 0);
```

发送线程的代码将类似于以下内容：

```
void senderTF(struct k_mbox * shd_mbox_ptr, struct k_sem * postSem, char ** messages ){
uint32_t pos = 0;
uint32_t poem_part_data_len  = 0;
uint32_t num_parts = sizeof(poem)/sizeof(char*);
struct k_mbox_msg send_msg;
int buffer_bytes_used;
while(1) {
k_sem_take(postSem, K_FOREVER);
busy_sending = 1;
printk("poem part %d\n", pos);
printk("Sending %s \n", poem[pos]);
poem_part_data_len =  strlen(poem[pos]) + 1;
if(poem_part_data_len > 256) {
printk("Truncating message\n");
}
strncpy(mailbox_send_buffer, poem[pos], 255);
printk("poem part length %d\n", poem_part_data_len);
buffer_bytes_used = strlen(mailbox_send_buffer);
send_msg.info = pos;
send_msg.size = poem_part_data_len + 1;
send_msg.tx_data = mailbox_send_buffer;
send_msg.tx_block.data = NULL;
send_msg.tx_target_thread = mbox_receiver_tid;
k_mbox_put(shd_mbox_ptr, &send_msg, K_FOREVER);
if (send_msg.size < buffer_bytes_used) {
printk("possible loss of data");
printk("the receiver retrieved %d bytes",
send_msg.info);
}
pos = (pos + 1)%num_parts;
busy_sending = 0;
}
}
```

在这段代码中，消息的目标是一个特定的线程，即线程 ID 为 `mbox_receiver_tid` 的接收线程，并且要发送的数据被复制到一个指定的缓冲区 `mailbox_send_buffer` 中。由于超时时间为 `K_FOREVER`，因此发送是同步的。

接收线程的代码将类似于以下内容：

```
void receiverTF(struct k_mbox * shd_mbox_ptr,
struct k_sem * recvSem, void * param) {
struct k_mbox_msg recv_msg;
while (1) {
/* 设置接收消息字段 */
recv_msg.size = 256;
recv_msg.rx_source_thread = mbox_sender_tid;
/* 同步检索邮件消息 */
k_mbox_get(shd_mbox_ptr, &recv_msg,
mailbox_receive_buffer, K_FOREVER);
busy_reading = 1;
/* 此时，info、size 和 rx_source_thread
字段已被更新 */
printk("Received:\n%s", mailbox_receive_buffer);
busy_reading = 0;
}
}
```

构建并运行此程序将产生如下输出：

```
*** Booting Zephyr OS build v3.1.99-ncs1-1  ***
Set up button at gpio@50000000 pin 11
Set up button at gpio@50000000 pin 12
Button1 pressed at 278817
button1 press sem give
poem part 0
Sending Jabberwocky
By Lewis Carroll
poem part length 30
Received:
Jabberwocky
By Lewis Carroll
Button2 pressed at 456169
Button1 pressed at 554245
button1 press sem give
poem part 1
Sending 'Twas brillig, and the slithy toves
Did gyre and gimble in the wabe:
All mimsy were the borogoves,
And the mome raths outgrabe.
poem part length 131
Received:
'Twas brillig, and the slithy toves
Did gyre and gimble in the wabe:
All mimsy were the borogoves,
And the mome raths outgrabe.
Button1 pressed at 666316
button1 press sem give
poem part 2
Sending "Beware the Jabberwock, my son!
The jaws that bite, the claws that catch!
Beware the Jubjub bird, and shun
The frumious Bandersnatch!"
poem part length 137
Received:
"Beware the Jabberwock, my son!
The jaws that bite, the claws that catch!
Beware the Jubjub bird, and shun
The frumious Bandersnatch!"
```



## Zephyr RTOS 工作队列

工作队列本质上是一个线程和一组工作队列项的集合。它是一种内核对象，使用专用线程以先进先出的方式处理工作项。工作项包含一个函数指针，指向执行“工作项任务”的函数。

工作队列提供了一种机制，使 ISR 或高优先级线程能够将不太紧急的处理任务传递给较低优先级的线程。

一个项目可以拥有多个工作队列，每个工作队列通过其内存地址进行引用。工作队列线程的优先级是可配置的，这意味着可以根据项目需求创建协作式或抢占式的工作队列线程。无论工作队列线程具有何种优先级，它都会在提交的每个工作项之间主动让出 CPU。这可以防止协作式工作队列线程饿死其他线程。

工作队列在使用前必须先初始化。初始化会将队列设置为空，并生成该工作队列的线程。工作队列线程会永远运行，当队列中没有工作项时，它会进入休眠状态。

提交到工作队列的“工作”是一个“工作处理函数”。没有提供显式的机制来向工作处理函数传递数据。向工作处理函数传递数据的一种方法是将工作项放置在一个包含工作项所需数据的数据结构中。然后，可以使用 Zephyr 的 `CONTAINER_OF()` 宏来访问该结构体中的数据，该宏在 `include/zephyr/sys/util.h` 中定义如下：

```
#define CONTAINER_OF(ptr, type, field) \
((type *)(((char *)(ptr)) - offsetof(type, field)))
```

`offsetof()` 宏是 ANSI C 库的一部分，可以在 `stddef.h` 中找到。它用于获取结构体或联合体类型中某个给定成员的偏移量（以字节为单位）。它接受两个参数：第一个是结构体名称，第二个是该结构体内某个成员的名称。

Zephyr 应用程序已经拥有一个系统工作队列，无需创建特定于应用程序的工作队列即可使用。在应用程序中，可以通过将 `CONFIG_SYSTEM_WORKQUEUE_STACK_SIZE` 的值设置为适当的值来配置系统工作队列的栈大小。

以下代码片段演示了如何在响应按钮按下时，将一个工作项放入系统工作队列。

```
/* 定义一个按钮按下的工作处理函数 */
void button_press_work_handler (struct k_work *work) {
button_press_response();
}
/* 注册工作处理函数 */
K_WORK_DEFINE(button_press_work, button_press_work_handler);
/* 从按钮中断处理函数向系统工作队列添加一个工作项 */
void button_pressed(const struct device *dev,
struct gpio_callback *cb, uint32_t pins) {
k_work_submit(&button_press_work);
}
```

## 可延迟工作

Zephyr 提供了一种可延迟的工作项，可以将其添加到工作队列中。ISR 或线程可以使用此类项来安排在指定时间延迟后处理工作项。可延迟工作项包含一个标准工作项和一个指定何时何地提交该项的字段。使用可延迟工作的 API 函数和宏来初始化可延迟工作项并将其调度到工作队列。当可延迟工作项被提交到工作队列时，内核会启动一个超时机制，该机制在指定的时间延迟过后触发。当超时触发时，内核会将工作项提交到指定的工作队列。然后，它将作为一个常规（普通）工作项被处理。用于可延迟工作的工作处理函数接收一个指向底层不可延迟工作结构的指针，该结构无法从 `k_work_delayable` 公开访问。要访问包含可延迟工作对象的对象，可以使用如下代码片段所示的惯用方法：

```
static void work_handler(struct k_work *work)
{
struct k_work_delayable *dwork =
k_work_delayable_from_work(work);
struct work_context *ctx =
CONTAINER_OF(dwork, struct work_context,
timed_work);
...
}
```

## 简单工作队列示例 1

此示例使用了前面描述的按钮按下中断处理程序代码。仅涉及一个按钮。

当按钮被按下时，中断处理程序会向系统工作队列添加一个工作项，该工作项将使与该按钮关联的 LED（led1）闪烁五次。

```
#define SW0_NODE DT_ALIAS(sw0)
#if !DT_NODE_HAS_STATUS(SW0_NODE, okay)
#error "Unsupported board: sw0 devicetree alias is not defined"
#endif
#define SLEEP_TIME_MS 200
static const struct gpio_dt_spec button1 = GPIO_DT_SPEC_GET_OR(SW0_NODE,
gpios,{0});
static struct gpio_callback button1_cb_data;
extern void led_flash_work_handler(struct k_work *work);
K_WORK_DEFINE(button_press_work, led_flash_work_handler);
static struct gpio_dt_spec led1 = GPIO_DT_SPEC_GET_OR(DT_ALIAS(led0), gpios, {0});
```

前面的代码片段检查目标板是否支持按钮 1 (sw0)，并定义了按钮 1 变量和按钮 1 回调数据变量 `button1_cb_data`。

按钮 1 按下事件回调处理程序定义如下代码片段所示：

```
void button1_pressed(const struct device *dev,
struct gpio_callback *cb, uint32_t pins){
printk("Button1 pressed at %" PRIu32 "\n", k_cycle_get_32());
k_work_submit(&button_press_work);
printk("Work submitted\n");
}
```

发布到系统工作队列的 `k_work` 工作项中的按钮按下工作处理函数定义如下代码片段所示：

```
void led_flash_work_handler (struct k_work *work) {
uint32_t num_flashes = 5;
int ret;
int i;
for (i = 0; i < num_flashes; i++) {
ret = gpio_pin_toggle_dt(&led1);
if (ret < 0) {return;}
k_msleep(SLEEP_TIME_MS);
ret = gpio_pin_toggle_dt(&led1);
if (ret < 0) {return;}
k_msleep(SLEEP_TIME_MS);
}
}
```

`main()` 函数使用与前面示例相同的方法设置 led1、按钮 1 以及按钮按下中断回调函数。

构建并运行此代码将向控制台输出如下内容：

```
*** Booting Zephyr OS build v3.1.99-ncs1-1  ***
Set up button at gpio@50000000 pin 11
Set up LED at gpio@50000000 pin 13
Button1 pressed at 133805
Work submitted
Button1 pressed at 215116
Work submitted
Button1 pressed at 292387
Work submitted
```

并且当按钮 1 被按下时，led1 将闪烁五次。



## 简单工作队列示例 2

本示例与前一示例类似，区别在于此处向系统工作队列提交了一个延迟工作项。延迟时间设置为五秒。结果是，按下按钮 1 后，LED 闪烁序列会延迟五秒才开始显示。

此示例的代码与示例 1 非常相似，只是使用了延迟工作提交 API。

以下代码片段展示了设置按键中断处理程序以提交延迟工作队列工作项的详细信息：

```
#define SLEEP_TIME_MS 200
#define DELAY_TIME_MS 5000
static const struct gpio_dt_spec button1 = GPIO_DT_SPEC_GET_OR(SW0_NODE, gpios,{0});
static struct gpio_callback button1_cb_data;
extern void led_flash_work_handler(struct k_work *work);
K_WORK_DELAYABLE_DEFINE(delayed_button_press_work,
led_flash_work_handler);
static struct gpio_dt_spec led1 =
GPIO_DT_SPEC_GET_OR(DT_ALIAS(led0), gpios,{0});
void button1_pressed(const struct device *dev,
struct gpio_callback *cb, uint32_t pins){
printk("Button1 pressed at %" PRIu32 "\n", k_cycle_get_32());
k_work_schedule(&delayed_button_press_work,
K_MSEC(DELAY_TIME_MS));
printk("Work submitted\n");
}
```

`K_WORK_DELAYABLE_DEFINE` 宏用于创建一个可延迟的工作项，该工作项在被调用时将执行 `led_flash_work_handler`。

```
K_WORK_DELAYABLE_DEFINE(delayed_button_press_work,
led_flash_work_handler);
```

延迟工作通过 API 函数 `k_work_schedule` 提交，该函数接受指向工作项的指针和所需的时间延迟作为参数。

```
k_work_schedule(&delayed_button_press_work,
K_MSEC(DELAY_TIME_MS));
```

当应用程序构建并运行后，LED 闪烁序列将在按下按钮五秒后开始。发送到控制台的输出将类似于以下内容：

```
*** Booting Zephyr OS build v3.1.99-ncs1-1  ***
Set up button at gpio@50000000 pin 11
Set up LED at gpio@50000000 pin 13
Button1 pressed at 284551
Work submitted
Button1 pressed at 536600
Work submitted
```

## 简单工作队列示例 3

本示例涉及按钮 1 和按钮 2。当按下按钮 1 时，中断回调函数向工作队列提交一个工作项，并将要闪烁的 LED 和闪烁次数传递给工作项函数。它通过使用一个数据结构来实现这一点，该数据结构包含 LED 编号和闪烁次数信息以及一个 `k_work` 工作项，然后使用前面描述的 `CONTAINER_OF` 宏在工作项函数中访问这些信息。

按钮和 LED 的设置如前所示。工作项的定义如下一个代码片段所示：

```
extern void led_flash_work_handler(struct k_work *work);
typedef struct work_details {
uint32_t led_num;
uint32_t num_flashes;
} work_data;
typedef struct parameterised_work {
struct k_work work_to_do;
work_data work_info;
} parameterised_work_instance;
parameterised_work_instance parameterised_work_instance1;
parameterised_work_instance parameterised_work_instance2;
K_WORK_DEFINE(button_press_work1, led_flash_work_handler);
K_WORK_DEFINE(button_press_work2, led_flash_work_handler);
```

按钮 1 和按钮 2 的按键中断处理程序如下所示：

```
void button1_pressed(const struct device *dev,
struct gpio_callback *cb,uint32_t pins){
printk("Button1 pressed at %" PRIu32 "\n", k_cycle_get_32());
k_work_submit(&parameterised_work_instance1.work_to_do);
printk("Work submitted\n");
}
void button2_pressed(const struct device *dev,
struct gpio_callback *cb,uint32_t pins){
printk("Button2 pressed at %" PRIu32 "\n", k_cycle_get_32());
k_work_submit(&parameterised_work_instance2.work_to_do);
printk("Work submitted\n");
}
```

每个处理程序通过指向其嵌入的参数化工作实例结构的指针（即指向数据结构实例中某个字段的指针，例如按钮 1 的 `k_work_submit(&parameterised_work_instance1.work_to_do);`）来接收工作项。

在工作处理程序代码内部，使用 `CONTAINER_OF` 宏来获取工作处理函数要使用的参数。然后可以获取 LED 编号和闪烁次数。工作处理程序的代码如下：

```
void led_flash_work_handler(struct k_work *work_item) {
uint32_t num_flashes;
uint32_t led_num;
int ret;
int i;
parameterised_work_instance * pwi_p;
pwi_p = CONTAINER_OF(work_item, struct parameterised_work,\
work_to_do);
num_flashes = (pwi_p->work_info).num_flashes;
led_num = (pwi_p->work_info).led_num;
struct gpio_dt_spec * pled;
switch (led_num) {
case 1:
pled = &led1;
break;
case 2:
pled = &led2;
break;
default:
pled = NULL;
printk("Invalid led\n");
break;
}
if (pled != NULL) {
for (i = 0; i < num_flashes; i++) {
ret = gpio_pin_toggle_dt(pled);
if (ret < 0) {
return;
}
k_msleep(SLEEP_TIME_MS);
ret = gpio_pin_toggle_dt(pled);
if (ret < 0) {
return;
}
k_msleep(SLEEP_TIME_MS);
}
}
}
```

`parameterised_work_instance1` 和 `parameterised_work_instance2` 在 main 函数中初始化，如下所示：

```
parameterised_work_instance1.work_to_do = button_press_work1;
parameterised_work_instance1.work_info.led_num = 1;
parameterised_work_instance1.work_info.num_flashes = 4;
parameterised_work_instance2.work_to_do = button_press_work2;
parameterised_work_instance2.work_info.led_num = 2;
parameterised_work_instance2.work_info.num_flashes = 7;
```

当应用程序构建并运行后，按下按钮 1 将导致 LED1 闪烁四次，按下按钮 2 将导致 LED2 闪烁七次。

发送到控制台的输出应类似于以下内容：

```
*** Booting Zephyr OS build v3.1.99-ncs1-1  ***
Set up button at gpio@50000000 pin 11
Set up button at gpio@50000000 pin 12
Set up LED at gpio@50000000 pin 13
Set up LED at gpio@50000000 pin 14
Button1 pressed at 207499
Work submitted
Button2 pressed at 431291
Work submitted
```

## 总结

本章介绍了关键的 Zephyr RTOS 机制（消息队列、邮箱和管道），用于在多线程应用程序中移动数据，以及使用这些机制实现的同步和进程间通信。所探讨的各种示例展示了编码习惯和模式，这些模式可用于提供生产者和消费者（发送者和接收者）之间的同步，以及在必要时临时存储数据，还可用于将数据和信息从中断处理程序移动到消费这些数据的线程。这些编码习惯和模式可以整合到更复杂的实际应用程序中。

# 6. 在 Zephyr 应用程序中使用文件系统

许多 IoT 和 IIoT 系统及其上运行的应用程序属于“中间地带”，其中裸机多任务处理在“跨平台”可移植性和标准化 API（应用程序编程接口）的使用方面存在影响。使用此“中间地带”系统的应用程序有时需要使用某种文件系统以“结构化方式”存储持久性信息。

在此处考虑的系统类型中，SRAM 是一种有限的资源，因此，在 RAM 中实现小型文件系统可能不是最佳解决方案。

本节讨论的文件系统 FatFs 和 LittleFS 通常构建在 QSPI 闪存或基于 SD/MMC 卡的系统中。

本章将首先介绍 QSPI 闪存和 SD/MMC，以及它们在 Zephyr RTOS 中的支持方式。随后将介绍和概述 FatFs 和 LittleFS 文件系统，以及它们在 Zephyr RTOS 中的支持方式。

接着，将介绍和概述 Zephyr RTOS 对“通用类 POSIX”文件系统 API 的支持。



## 四线串行外设接口 (QSPI)

四线串行外设接口 [3, 6-9] 本质上是一种串行接口标准，它使用四条数据线来读取、写入和擦除闪存芯片。QSPI 设备（外设）可用于与支持 QSPI 的闪存进行交互。

图 6-1 所示的示意图来自 ARM mbed-os 文档 (4)，展示了一种典型配置。

![](img/600499_1_En_6_Fig1_HTML.jpg)

四线串行外设接口与闪存的连接配置图。两者均包含一个 C L K 信号和一个 n C S 信号，以及其他一些带有箭头指示数据流方向的输入输出端口。

图 6-1

典型的四线串行外设接口配置

SPI 作为四线串行外设接口，使用四条数据线（I0、I1、I2 和 I3），而传统 SPI 仅使用两条数据线（MOSI 和 MISO）。

SPI 的数据传输速率最高可达 16 Mbps，对于从传感器读取数据以及向执行器或输出设备发送数据等应用场景来说，这已经足够。

然而，传统 SPI 在用作与闪存之间传输数据的总线时存在局限性。尽管闪存价格低廉且耐用（在嵌入式系统应用中是一个有吸引力的选择），但其本质上是慢速的，并且闪存设备无法以 SPI 所能达到的最大数据速率发送数据。在 QSPI 开发之前，为了从闪存获得可接受的高数据传输速率，通常采用并行存储器方案，即使用 8、16 或 32 个引脚（取决于地址范围）将外部存储器设备与微控制器连接。这种方法的缺点是会导致 PCB 设计更复杂，并且需要专门为一颗特定芯片预留一组引脚以实现快速性能。但这种方法有两个主要缺点。

QSPI 方法是对 SPI 协议进行修改，增加两条额外的数据线，并使所有四条数据线均为双向。

常规的普通 SPI 使用独立的数据线进行输入和输出（MISO 和 MOSI），而四线串行外设接口则动态配置数据线，使其能够最佳地用作输出来向闪存发送数据，或用作输入来从闪存读取数据。从输入切换到输出需要两个时钟周期，如图 6-2 所示。

![](img/600499_1_En_6_Fig2_HTML.jpg)

四线串行外设接口的时序图。它包括信号 n C S、S C L K、输入输出端口 0、1、2 和 3。各个阶段包括指令、地址、a l t、空转周期和数据，输入和输出线在空转周期阶段之后从输出切换为输入。

图 6-2

四线串行外设接口时钟周期轨迹

每个时钟周期传输四位数据，位顺序为：在第一个时钟周期，IO0 发送位 0，IO1 发送位 1；在第二个时钟周期，发送位 4、5、6 和 7。实际上，一个字节仅需两个时钟周期即可传输完毕。

QSPI 还定义了一种双倍数据速率模式，在该模式下，数据线上的电压可以在上升沿和下降沿都发生变化，其效果是每个时钟周期发送 2 位数据，从而使有效传输速率翻倍。

这在图 6-3 的示意图中进行了展示。在此图中，顶部的线（迹线）是时钟周期。要使双倍模式工作，微控制器和闪存芯片都必须支持该模式。

![](img/600499_1_En_6_Fig3_HTML.jpg)

包含三个信号的时序图。顶部信号是一系列高低脉冲。第二个信号标记为模式，指示两个状态之间的转换。第三个信号具有值 M 7 和 M 6，转换由垂直虚线指示。

图 6-3

QSPI 双倍数据速率模式

现代闪存芯片通常与 SPI 和 QSPI 引脚兼容。

使用四线串行外设接口的优势在于，与使用并行存储器总线的解决方案相比，它涉及的引脚数量更少，并且可以将多个设备连接到单个 QSPI 接口，通过使用片选引脚来选择特定设备。

特定处理器上 QSPI 的细节因制造商而异，并且可能包括诸如 DMA（直接存储器访问）支持等功能。底层芯片特定的驱动程序代码可通过芯片供应商提供的相应 HAL（硬件抽象层）代码进行访问。

接下来的两节将概述 Nordic Semiconductor 和 STM32 设备中的 QSPI 支持示例。

Nordic nRF52840 处理器中的 QSPI 外设是一种多功能设备，支持单线/双线/四线 SPI 输入/输出，时钟频率可在 2–32 MHz 范围内配置，支持对外部闪存的单字读/写访问，并支持用于块读写传输的 DMA（使用 Nordic EasyDMA DMA 架构）。EasyDMA 可实现高达 16 MB/秒的读取速率。此外，Nordic nRF52840 QSPI 外设允许直接从外部闪存执行程序代码（即 XIP，就地执行）。XIP 的一个关键优势是，要执行的代码无需加载到 RAM 或处理器闪存代码存储器中。如图 6-4 所示。

![](img/600499_1_En_6_Fig4_HTML.jpg)

一个 Q S P I 系统，带有连接到 Q S P I 模块的各种操作信号：激活、读取开始、写入开始、擦除开始、停用和读取停止。在 Q S P I 模块内部，有两个标记为 easy D M A 和 X I P 的模块。

图 6-4

QSPI 与就地执行 (XIP)

为了使用 QSPI 外设进行就地执行 (XIP)，必须将 XIP 存储器区域的起始地址映射到外部闪存的 XIPOFFSET 地址处开始（见图 6-5）。

![](img/600499_1_En_6_Fig5_HTML.jpg)

一个包含不同存储器区域的系统地址映射图。系统地址映射包括 R A M、外设、S R A M、X I P 和代码区域，并带有地址。右侧是一个外部闪存，包含一个 X I P 区域和一个 X I P 偏移量。

图 6-5

显示 XIP 存储器映射的系统地址映射图

有关在 Nordic Semiconductor 设备上使用 QSPI 的更多信息，请参阅 Nordic Semiconductor 文档 [1, 2]。

QSPI 在其他处理器架构（例如 STM32 系列处理器）中的实现方式存在差异。STM32 处理器系列各成员中 QSPI 外设实现的详细信息，请参见 ST AN4760 应用笔记《STM32 微控制器和微处理器上的四线串行外设接口》[3]。

不同处理器系列成员之间的细节有所不同。例如，STM32F4 系统架构围绕一个 32 位多层 AHB 总线矩阵构建，该矩阵将多个主设备与多个从设备互连。Cortex-M4 处理器可以通过 S 总线访问外部四线串行外设接口存储器。AHB 总线矩阵上的所有主设备（如 DMA1、DMA2、USB OTG HS、MAC 以太网、LTDC 和 DMA2D）都可以访问四线串行外设接口外设。对四线串行外设接口的访问可以是基于寄存器的访问，也可以是内存映射区域访问，并且可以在必要时使用 DMA。

图 6-6 中的示意图说明了 QSPI 设备如何融入处理器架构。

![](img/600499_1_En_6_Fig6_HTML.jpg)

一个微控制器系统的框图，包含 Cortex M 4 内核、G P D M A、M A C、以太网、U S B H S、O T G H S 和 Chrom A R T。这些组件与存储器及其他外设总线元素之间的连接已突出显示。

图 6-6

STM32 处理器中的 QSPI



Nordic 设备中用于操作 QSPI 闪存的驱动程序代码位于源文件 `zephyr/drivers/flash/nrf_qspi_nor.c` 中，而 STM32 设备中用于操作 QSPI 闪存的驱动程序代码则位于源文件 `zephyr/drivers/flash/flash_stm32_qspi.c` 中。

## SDC 与 MMC 卡

SDC 和 MMC 卡本质上由闪存阵列与内置的板载（微）控制器组成。读取、写入、擦除、磨损均衡以及错误处理与报告等闪存操作均在存储卡内部完成。存储卡与主机控制器之间的数据传输以 512 字节的数据块形式进行。实际上，从上层软件的角度来看，可以将 SDC 或 MMC 卡视为一种通用硬盘。

图 6-7 中的框图示意性地展示了 SDC 和 MMC 卡的架构。

![](img/600499_1_En_6_Fig7_HTML.jpg)

一个存储卡接口系统的示意图，包含接口驱动程序、内部时钟和卡接口控制器。卡接口控制器连接至多个寄存器和 SCR。内存核心接口连接至内存核心。

图 6-7

SDC 和 MMC 卡的架构示意图

Zephyr RTOS 支持多种 SD 卡控制器，并提供了通过 SPI 连接 SD 卡的支持。这些驱动程序利用磁盘驱动接口，使得文件系统能够通过磁盘访问 API 访问 SD 卡。Zephyr 支持标准容量和高容量 SD 卡。

当前的 Zephyr 固件不支持在系统运行时插入或移除卡，这意味着所使用的卡必须在启动时存在，并且在系统运行期间不得移除。

Zephyr SD 存储卡（SDMMC）子系统由 Zephyr RTOS 磁盘驱动 API 透明地使用。它也可以用于直接在块级别访问存储卡中的数据。SDMMC 子系统使用 SD 主机控制器 API 与连接的 SD 卡进行通信。

## 通过 SPI 支持 SD 卡

要构建一个通过 SPI 访问 SD 卡的应用，需要在设备树中添加一个适当的片段，以便为给定的处理器 SPI 接口添加一个 SD 卡节点。后续章节将介绍设备树配置。所示的设备树片段展示了将引脚 PA27 设置为片选，并在 SD 卡初始化后以 24 MHz 运行 SPI 总线：

```
&spi1 {
status = "okay";
cs-gpios = ;
sdhc0: sdhc@0 {
compatible = "zephyr,sdhc-spi-slot";
reg = ;
status = "okay";
label = "SDHC_0";
mmc {
compatible = "zephyr,sdmmc-disk";
status = "okay";
label = "SDMMC_0";
};
spi-max-frequency = ;
};
};
```

在正确的设备树配置下，当应用构建完成且电路板启动时，文件系统驱动程序将自动检测并初始化 SD 卡。

## Zephyr RTOS 磁盘访问 API

配置选项为 `CONFIG_DISK_ACCESS``.`

该 API 有一个用于在执行任何 IO 调用前进行初始化的函数：`int disk_access_init(const char *pdrv)`，其中 `pdrv` 是磁盘名称。

还有一个用于获取磁盘状态的函数：`int disk_access_status(const char *pdrv)`。

将数据从磁盘读取到内存缓冲区的函数为：

```
int disk_access_read(const char *pdrv, uint8_t *data_buf,
uint32_t start_sector, uint32_t num_sector)
```

其中 `pdrv` 是磁盘名称，`data_buf` 是指向用于存放读取数据的内存缓冲区的指针，`start_sector` 是要读取的起始磁盘扇区，`num_sector` 是要读取的磁盘扇区数量。

对应的写入函数为：

```
int disk_access_write(const char *pdrv, const uint8_t *data_buf,
uint32_t start_sector, uint32_t num_sector)
```

还有一个 `ioctl` 函数 `int disk_access_ioctl(const char *pdrv, uint8_t cmd, void *buff)`，可用于获取磁盘参数和配置磁盘参数。



## Zephyr 文件系统 API

Zephyr RTOS 文件系统 API 基于虚拟文件系统交换层（VFS）的概念，应用程序通过它可以在不同的挂载点（例如 `/fatfs` 和 `/lfs`）挂载多个文件系统。

挂载点是一个数据结构，包含实例化、挂载和操作文件系统所需的信息。文件系统交换层将应用程序与直接访问特定文件系统 API 的需求解耦。在 Zephyr 中，文件系统的实现或库通过文件系统注册 API 进行插入或移除。一个文件系统实现拥有一个全局唯一的整数标识符。`FS_TYPE_EXTERNAL_BASE` 用于避免与树内标识符冲突。

```
int fs_register(int type, const struct fs_file_system_t *fs);
int fs_unregister(int type, const struct fs_file_system_t *fs);
```

挂载点用作磁盘卷名，文件系统库在格式化或挂载磁盘时使用此名称。

文件系统的声明如下代码片段所示：

```
static struct fs_mount_t mp = {
.type = FS_FATFS,
.mnt_point = FATFS_MNTP,
.fs_data = &fat_fs,
};
```

此处，`FS_FATFS` 是文件系统类型，例如 FatFs 或 LittleFS；例如，`FATFS_MNTP` 是文件系统将被挂载的挂载点，而 `fat_fs` 是 `fs_mount()` API 使用的文件系统数据。

Zephyr 文件系统 API 与标准 POSIX 文件系统 API 非常相似。访问给定文件系统的句柄是一个指向 `struct fs_file_t` 类型数据结构的指针，并且在首次使用前，需要通过 `fs_file_t_init()` 进行初始化。

```
static inline void fs_file_t_init(struct fs_file_t *zfp)
```

对于文件目录，在调用 `fs_opendir()` 之前，需要使用 `fs_dir_t_init()` 初始化一个 `struct fs_dir_t` 类型的变量。

```
static inline void fs_dir_t_init(struct fs_dir_t *zdp)
```

文件通过 `struct fs_file_t` 实例进行引用，并通过 `fs_open()` 打开/创建，并与数据流关联。

```
int fs_open(struct fs_file_t *zfp, const char *file_name, fs_mode_t flags)
```

标志位可以是 0，或者是以下一个或多个标志的二进制组合：`FS_O_READ`（以读方式打开）、`FS_O_WRITE`（以写方式打开）、`FS_O_RDWR`（以读写方式打开，即 `FS_O_READ | FS_O_WRITE`）、`FS_O_CREATE`（如果文件不存在则创建）、`FS_O_APPEND`（每次写入前将位置移动到文件末尾）。如果标志位设置为 0，该函数将尝试打开一个已存在的文件，但不具有读写权限；这可用于，例如，检查文件是否存在。

*   `fs_open()` 成功时返回 0，如果文件已在使用中则返回 `-EBUSY`，如果文件名无效则返回 `-EINVAL`，如果尝试以写方式打开只读文件，或尝试在已使用 `FS_MOUNT_FLAG_READ_ONLY` 标志挂载的系统上创建文件则返回 `-EROFS`，如果文件路径不可用（例如由于挂载点错误）则返回 `-ENOENT`，如果底层文件系统驱动程序未实现则返回 `-ENOTSUP`。负的 errno 码取决于所使用的文件系统后端。文件使用 `int fs_close(struct fs_file_t *zfp)` 关闭，并使用 `int fs_unlink(const char *path)` 取消链接/删除。

文件和目录可以使用 `int fs_rename(const char *from, const char *to)` 重命名。

源路径（`from`）可以指向文件或目录。目标路径中的所有中间目录必须已存在。如果源路径指向一个文件，则目标路径必须包含完整的文件名路径，而不仅仅是新的父目录。如果指定目标路径处已存在对象，则在重命名操作生效之前，该对象将被取消链接（即，目标位置已存在的文件将被删除）。在 Zephyr RTOS 中（目前），文件不能在不同的挂载点之间移动。

`fs_read()` 用于从文件中读取数据：

```
ssize_t fs_read(struct fs_file_t *zfp, void *ptr, size_t size)
```

`fs_read()` 从文件中读取最多 `size` 字节的数据到 `ptr` 指向的缓冲区，并返回实际读取的字节数。返回值（实际读取的字节数）可能小于请求的字节数，如果在读取请求时可用字节较少的话。

数据通过 `fs_write()` 写入文件：

```
ssize_t fs_write(struct fs_file_t *zfp, const void *ptr, size_t size)
```

返回值是实际写入的字节数。如果函数返回负值，则文件指针未前进；如果函数返回一个小于 `size`（要写入的字节数）的非负数，则应检查全局 `errno` 变量以获取错误码，因为设备可能没有足够的空闲空间来存储所有要写入的数据。

从概念上讲，文件可以被视为一个大的字节数组，遍历文件时，一个（概念上的）游标会跟踪文件中的当前位置。`fs_seek()` 函数用于将游标移动到新的文件位置。

```
int fs_seek(struct fs_file_t *zfp, off_t offset, int whence)
```

偏移量根据 `whence` 参数添加到文件位置，`whence` 可以是 `FS_SEEK_SET`（文件开头）、`FS_SEEK_CUR`（当前位置）或 `FS_SEEK_END`（文件末尾）。`fs_tell()` 可用于检索当前文件位置：`off_t fs_tell(struct fs_file_t *zfp)`。

还有一个 `fs_truncate()` 函数，可用于将打开的文件截断或扩展到指定大小。

```
int fs_truncate(struct fs_file_t *zfp, off_t length)
```

`fs_sync()` 函数可用于刷新打开文件的缓存写入数据缓冲区。

`int fs_sync(struct fs_file_t *zfp)`

一个典型的用例是确保数据立即写入存储介质，例如，避免意外断电导致数据丢失。

## 使用目录

可以使用 `fs_mkdir()` 创建新目录：

`int fs_mkdir(const char *path)`

其中 `path` 是要创建的目录的路径。`fs_readdir()` 可用于读取已打开目录的条目。

```
int fs_readdir(struct fs_dir_t *zdp, struct fs_dirent *entry)
```

可以使用 `fs_closedir()` 关闭目录：

```
int fs_closedir(struct fs_dir_t *zdp)
```

`fs_mount()` 命令 `int fs_mount(struct fs_mount_t *mp)` 用于挂载文件系统并将挂载点添加到系统的已挂载文件系统列表中。`fs_unmount()` 可用于卸载文件系统：

```
int fs_unmount(struct fs_mount_t *mp)
```

其余的文件系统 API 函数包括：`fs_readmount()`，它遍历挂载点列表并返回指定索引处挂载点的目录名称；`fs_stat()`，它检查由 `path` 参数指定的文件或目录的状态；以及 `fs_statvfs()`，可用于获取文件系统卷的总空间和可用空间。

文件系统需要向虚拟文件系统注册。这通过以下方式完成：

```
int fs_register(int type, const struct fs_file_system_t *fs)
```

允许注册的文件系统类型数量可以通过 `CONFIG_FILE_SYSTEM_MAX_TYPES` Kconfig 选项进行控制。



## 文件系统 – 高级概述

文件系统，本质上，是在磁盘驱动器上组织存储。从系统角度来看，典型的文件系统设计是分层设计。最底层由安装文件系统的物理设备提供。该层之上是 I/O 控制层及其相关的低级设备驱动程序。再上一层是基本文件系统层，负责检索和存储原始数据块。原始块或数据的读写无需知道每个块中具体包含什么内容。再往上一层与文件组织相关。文件组织模块了解文件、文件的逻辑块以及这些逻辑块如何映射到磁盘上的物理块。其职责包括逻辑块到物理块的转换、维护空闲块列表以及根据需要将空闲块分配给文件。逻辑文件系统层处理文件细节（文件元数据），这些细节与文件本身包含的数据是分开的。

文件系统实现采用分层方法的主要优点是，它使得同一代码能够用于各种不同的文件系统，并且仅针对某些特定于文件系统的层。参见图 6-8。

![](img/600499_1_En_6_Fig8_HTML.jpg)

文件系统中分层方法的流程图包括应用程序、逻辑文件系统、文件组织模块、基本文件系统、输入输出控制以及设备。

图 6-8

展示文件系统分层方法的概念图

## FAT 文件系统与 FatFs 概述

FAT 文件系统代表文件分配表（FAT）文件系统。其最初的设计和实现归功于比尔·盖茨和马克·麦克唐纳。FAT 规定了一种格式和程序，用于在某种存储设备（例如磁盘驱动器或某种基于内存的存储设备）上存储和组织文件。FAT 文件系统软件提供了用于访问文件和目录、为文件创建或修改时间添加时间戳、以及检索和存储文件属性（如文件大小和文件读/写属性）的 API，例如，文件可能是只读文件，或者在显示目录内容时文件是否应被隐藏。关于 FAT 起源和演变的相当详细的历史可以在维基百科上找到（[`https://en.wikipedia.org/wiki/File_Allocation_Table`](https://en.wikipedia.org/wiki/File_Allocation_Table)）。FAT 的技术细节及其设计如何演变在以下维基百科文章中描述：[`https://en.wikipedia.org/wiki/Design_of_the_FAT_file_system`](https://en.wikipedia.org/wiki/Design_of_the_FAT_file_system)。

最初，FAT 是为用于软盘而开发的，后来扩展到处理更大的硬盘驱动器。因此，存在面向不同大小文件系统的各种 FAT 版本，包括 FAT12（12 位版本 – 于 1980 年推出）、FAT16（16 位版本 – 于 1984 年随基于 DOS 3.0 的 PC 推出）和 FAT32（使用 28 位的 32 位版本 – 于 1996 年在 Windows 95 OSR2 中推出）。

文件系统的描述包括扇区和簇等术语。扇区是磁盘驱动器的存储单元。它取决于驱动器，对于 RAM 磁盘通常为 256 字节，对于硬盘通常为 512 字节。簇是文件系统的存储单元，通常是扇区大小的整数倍。

文件系统中的块可以使用连续分配策略（文件的所有块都是连续的）或链接分配策略（文件数据块作为链表存储）进行分配。FAT 使用链表方法，如图 6-9 中的示意图所示。

![](img/600499_1_En_6_Fig9_HTML.jpg)

文件分配表结构包括一个名为 test 的文件的目录项，其起始块为 217。磁盘块的映射从块 217 开始，指向块 618，然后指向块 339，最后在文件末尾以负 1 结束。

图 6-9

FatFs 中的块分配

许多嵌入式系统应用中使用的 FAT 实现是由 ChaN 实现的，这也是 Zephyr RTOS 中使用的 FAT 实现。

FatFs 使用 ANSI C 实现，以便于移植到各种处理器架构。FatFs 代码也被设计为线程安全的，以使其适用于基于嵌入式操作系统的应用程序。FatFs 不依赖于任何特定的操作系统平台或存储介质，并定义了用于与存储设备控制模块通信的媒体接口。

给定设备控制模块的接口实现是依赖于实现的。这种将用户应用程序抽象与平台代码分离，并且低级磁盘 I/O 层（驱动程序）必须单独实现的方法，意味着一个应用系统可以有多个存储设备，每个设备都有自己的特定驱动程序。应用程序需要确保在构建时安装了正确的库和驱动程序，但从应用程序开发人员的角度来看，使用的是标准 API，底层物理介质的细节是隐藏的。

最低限度的驱动程序层实现必须提供对 `disk_status`、`disk_initialize` 和 `disk_read` 接口的支持。

`disk_status` 返回块设备状态信息，`disk_initialize` 初始化物理设备，`disk_read` 从物理设备读取数据块。

更完整的驱动程序层实现还将提供对 `disk_write()`（将扇区写入磁盘）、`disk_ioctl()`（控制设备特定功能）和 `get_fattime()`（返回当前时间）的支持。

## LittleFS 文件系统概述

LittleFS 是一个适用于微控制器的小型故障安全文件系统。最初的实现是为了实验性地获取关于如何实现一个能够抵抗断电、实现闪存磨损均衡，并且其实现使用有限内存的文件系统的知识。LittleFS 针对的典型系统是大约具有 32 KiB RAM 和 512 KiB ROM 的 32 位微控制器，此外，这些微控制器可能还配有针对大约 4 MiB 闪存存储的 SPI NOR 闪存芯片。

LittleFS 的关键特性，即断电恢复能力、磨损均衡和代码体积小，源于以下原因：嵌入式系统运行时可能随时发生断电，写入闪存具有破坏性，并且嵌入式系统的内存（RAM 和 ROM）有限。因断电导致的任何持久性数据结构的损坏都可能导致设备无法恢复。重复写入同一闪存块（即未实现磨损均衡）将导致该块磨损。在存储频繁更新的元数据时未考虑闪存磨损可能导致设备过早失效。有限的设备内存意味着依赖存储相对大量临时文件系统元数据的技术是不可行的。

LittleFS 开发中使用的设计和实现方法在 LittleFS GitHub 站点 [4] 上有详细描述。



## LittleFS 示例程序详解

本节将探讨 Zephyr 源代码仓库中提供的 LittleFS 示例 [5]。该示例涉及在 nRF52840 DK 开发板上创建并挂载基于 QSPI 的文件系统，使用 SOC（片上系统）闪存。该文件系统示例包含两个文件：一个文件用于存储系统重启次数的计数值，另一个文件则保存一个字节值模式，该模式会在每次重启时被系统地修改。此演示旨在展示数据如何在重启之间持久化，同时也说明了如何使用 Zephyr RTOS 文件系统 API。通过适当修改项目配置文件，该应用程序也可以在具有基于 SD/MMC 卡的文件系统的开发板上运行。

标记为“storage”的分区用于文件系统。如果该区域尚未包含兼容的 LittleFS 文件系统，则其内容将被替换为一个空文件系统。

构建并运行该应用程序，然后多次运行并重启，将产生类似如下的输出：



```
*** Booting Zephyr OS build v3.3.99-ncs1-1 ***
在 littlefs 上读写文件的示例程序
区域 3 位于 flash-controller@4001e000 的 0xf8000 处，大小为 32768 字节
I: LittleFS 版本 2.5，磁盘版本 2.0
I: flash-controller@4001e000:0xf8000 处的文件系统为 8 个 0x1000 字节的块，具有 512 个周期
I: 大小：rd 16 ; pr 16 ; ca 64 ; la 32
E: WEST_TOPDIR/modules/fs/littlefs/lfs.c:1234: 在 {0x0, 0x1} 处发现损坏的目录对
W: 无法挂载 (LFS -84)；正在格式化
I: /lfs 已挂载
/lfs 挂载：0
/lfs: bsize = 16 ; frsize = 4096 ; blocks = 8 ; bfree = 6
列出目录 /lfs ...
/lfs/boot_count 读取计数：0 (字节数：0)
/lfs/boot_count 写入新的启动计数 1：[wr:1]
I: 测试文件：/lfs/pattern.bin 未找到，正在创建一个！
------ 文件：/lfs/pattern.bin ------
01 55 55 55 55 55 55 55 02 55 55 55 55 55 55 55
03 55 55 55 55 55 55 55 04 55 55 55 55 55 55 55
05 55 55 55 55 55 55 55 06 55 55 55 55 55 55 55
07 55 55 55 55 55 55 55 08 55 55 55 55 55 55 55
09 55 55 55 55 55 55 55 0a 55 55 55 55 55 55 55
0b 55 55 55 55 55 55 55 0c 55 55 55 55 55 55 55
0d 55 55 55 55 55 55 55 0e 55 55 55 55 55 55 55
0f 55 55 55 55 55 55 55 10 55 55 55 55 55 55 55
11 55 55 55 55 55 55 55 12 55 55 55 55 55 55 55
13 55 55 55 55 55 55 55 14 55 55 55 55 55 55 55
.... 更多输出行
2f 55 55 55 55 55 55 55 30 55 55 55 55 55 55 55
31 55 55 55 55 55 55 55 32 55 55 55 55 55 55 55
33 55 55 55 55 55 55 55 34 55 55 55 55 55 55 55
35 55 55 55 55 55 55 55 36 55 55 55 55 55 55 55
37 55 55 55 55 55 55 55 38 55 55 55 55 55 55 55
39 55 55 55 55 55 55 55 3a 55 55 55 55 55 55 55
3b 55 55 55 55 55 55 55 3c 55 55 55 55 55 55 55
3d 55 55 55 55 55 55 55 3e 55 55 55 55 55 55 55
3f 55 55 55 55 55 55 55 40 55 55 55 55 55 55 55
41 55 55 55 55 55 55 55 42 55 55 55 55 55 55 55
43 55 55 55 55 55 55 55 44 55 55 55 55 55 55 55
45 55 aa
I: /lfs 已卸载
/lfs 卸载：0
*** Booting Zephyr OS build v3.3.99-ncs1-1 ***
在 littlefs 上读写文件的示例程序
区域 3 位于 flash-controller@4001e000 的 0xf8000 处，大小为 32768 字节
I: LittleFS 版本 2.5，磁盘版本 2.0
I: flash-controller@4001e000:0xf8000 处的文件系统为 8 个 0x1000 字节的块，具有 512 个周期
I: 大小：rd 16 ; pr 16 ; ca 64 ; la 32
/lfs 挂载：0
/lfs: bsize = 16 ; frsize = 4096 ; blocks = 8 ; bfree = 5
列出目录 /lfs ...
[文件] boot_count (大小 = 1)
[文件] pattern.bin (大小 = 547)
/lfs/boot_count 读取计数：1 (字节数：1)
/lfs/boot_count 写入新的启动计数 2：[wr:1]
------ 文件：/lfs/pattern.bin ------
02 55 55 55 55 55 55 55 03 55 55 55 55 55 55 55
04 55 55 55 55 55 55 55 05 55 55 55 55 55 55 55
06 55 55 55 55 55 55 55 07 55 55 55 55 55 55 55
08 55 55 55 55 55 55 55 09 55 55 55 55 55 55 55
0a 55 55 55 55 55 55 55 0b 55 55 55 55 55 55 55
0c 55 55 55 55 55 55 55 0d 55 55 55 55 55 55 55
0e 55 55 55 55 55 55 55 0f 55 55 55 55 55 55 55
10 55 55 55 55 55 55 55 11 55 55 55 55 55 55 55
12 55 55 55 55 55 55 55 13 55 55 55 55 55 55 55
14 55 55 55 55 55 55 55 15 55 55 55 55 55 55 55
... 更多输出行
2c 55 55 55 55 55 55 55 2d 55 55 55 55 55 55 55
2e 55 55 55 55 55 55 55 2f 55 55 55 55 55 55 55
30 55 55 55 55 55 55 55 31 55 55 55 55 55 55 55
32 55 55 55 55 55 55 55 33 55 55 55 55 55 55 55
34 55 55 55 55 55 55 55 35 55 55 55 55 55 55 55
36 55 55 55 55 55 55 55 37 55 55 55 55 55 55 55
38 55 55 55 55 55 55 55 39 55 55 55 55 55 55 55
3a 55 55 55 55 55 55 55 3b 55 55 55 55 55 55 55
3c 55 55 55 55 55 55 55 3d 55 55 55 55 55 55 55
3e 55 55 55 55 55 55 55 3f 55 55 55 55 55 55 55
40 55 55 55 55 55 55 55 41 55 55 55 55 55 55 55
42 55 55 55 55 55 55 55 43 55 55 55 55 55 55 55
44 55 55 55 55 55 55 55 45 55 55 55 55 55 55 55
46 55 ab
I: /lfs 已卸载
/lfs 卸载：0
*** Booting Zephyr OS build v3.3.99-ncs1-1 ***
在 littlefs 上读写文件的示例程序
区域 3 位于 flash-controller@4001e000 的 0xf8000 处，大小为 32768 字节
I: LittleFS 版本 2.5，磁盘版本 2.0
I: flash-controller@4001e000:0xf8000 处的文件系统为 8 个 0x1000 字节的块，具有 512 个周期
I: 大小：rd 16 ; pr 16 ; ca 64 ; la 32
/lfs 挂载：0
/lfs: bsize = 16 ; frsize = 4096 ; blocks = 8 ; bfree = 5
列出目录 /lfs ...
[文件] boot_count (大小 = 1)
[文件] pattern.bin (大小 = 547)
/lfs/boot_count 读取计数：2 (字节数：1)
/lfs/boot_count 写入新的启动计数 3：[wr:1]
------ 文件：/lfs/pattern.bin ------
03 aa aa aa aa aa aa aa 04 aa aa aa aa aa aa aa
05 aa aa aa aa aa aa aa 06 aa aa aa aa aa aa aa
07 aa aa aa aa aa aa aa 08 aa aa aa aa aa aa aa
09 aa aa aa aa aa aa aa 0a aa aa aa aa aa aa aa
0b aa aa aa aa aa aa aa 0c aa aa aa aa aa aa aa
0d aa aa aa aa aa aa aa 0e aa aa aa aa aa aa aa
0f aa aa aa aa aa aa aa 10 aa aa aa aa aa aa aa
11 aa aa aa aa aa aa aa 12 aa aa aa aa aa aa aa
13 aa aa aa aa aa aa aa 14 aa aa aa aa aa aa aa
15 aa aa aa aa aa aa aa 16 aa aa aa aa aa aa aa
... 更多输出行
33 aa aa aa aa aa aa aa 34 aa aa aa aa aa aa aa
35 aa aa aa aa aa aa aa 36 aa aa aa aa aa aa aa
37 aa aa aa aa aa aa aa 38 aa aa aa aa aa aa aa
39 aa aa aa aa aa aa aa 3a aa aa aa aa aa aa aa
3b aa aa aa aa aa aa aa 3c aa aa aa aa aa aa aa
3d aa aa aa aa aa aa aa 3e aa aa aa aa aa aa aa
3f aa aa aa aa aa aa aa 40 aa aa aa aa aa aa aa
41 aa aa aa aa aa aa aa 42 aa aa aa aa aa aa aa
43 aa aa aa aa aa aa aa 44 aa aa aa aa aa aa aa
45 aa aa aa aa aa aa aa 46 aa aa aa aa aa aa aa
47 aa ac
I: /lfs 已卸载
/lfs 卸载：0
*** Booting Zephyr OS build v3.3.99-ncs1-1 ***
在 littlefs 上读写文件的示例程序
区域 3 位于 flash-controller@4001e000 的 0xf8000 处，大小为 32768 字节
I: LittleFS 版本 2.5，磁盘版本 2.0
I: flash-controller@4001e000:0xf8000 处的文件系统为 8 个 0x1000 字节的块，具有 512 个周期
I: 大小：rd 16 ; pr 16 ; ca 64 ; la 32
/lfs 挂载：0
/lfs: bsize = 16 ; frsize = 4096 ; blocks = 8 ; bfree = 5
列出目录 /lfs ...
[文件] boot_count (大小 = 1)
[文件] pattern.bin (大小 = 547)
/lfs/boot_count 读取计数：3 (字节数：1)
/lfs/boot_count 写入新的启动计数 4：[wr:1]
------ 文件：/lfs/pattern.bin ------
04 55 55 55 55 55 55 55 05 55 55 55 55 55 55 55
06 55 55 55 55 55 55 55 07 55 55 55 55 55 55 55
08 55 55 55 55 55 55 55 09 55 55 55 55 55 55 55
0a 55 55 55 55 55 55 55 0b 55 55 55 55 55 55 55
0c 55 55 55 55 55 55 55 0d 55 55 55 55 55 55 55
0e 55 55 55 55 55 55 55 0f 55 55 55 55 55 55 55
10 55 55 55 55 55 55 55 11 55 55 55 55 55 55 55
12 55 55 55 55 55 55 55 13 55 55 55 55 55 55 55
14 55 55 55 55 55 55 55 15 55 55 55 55 55 55 55
... 更多输出行
2e 55 55 55 55 55 55 55 2f 55 55 55 55 55 55 55
30 55 55 55 55 55 55 55 31 55 55 55 55 55 55 55
32 55 55 55 55 55 55 55 33 55 55 55 55 55 55 55
34 55 55 55 55 55 55 55 35 55 55 55 55 55 55 55
36 55 55 55 55 55 55 55 37 55 55 55 55 55 55 55
38 55 55 55 55 55 55 55 39 55 55 55 55 55 55 55
3a 55 55 55 55 55 55 55 3b 55 55 55 55 55 55 55
3c 55 55 55 55 55 55 55 3d 55 55 55 55 55 55 55
3e 55 55 55 55 55 55 55 3f 55 55 55 55 55 55 55
40 55 55 55 55 55 55 55 41 55 55 55 55 55 55 55
42 55 55 55 55 55 55 55 43 55 55 55 55 55 55 55
44 55 55 55 55 55 55 55 45 55 55 55 55 55 55 55
46 55 55 55 55 55 55 55 47 55 55 55 55 55 55 55
48 55 ad
I: /lfs 已卸载
/lfs 卸载：0
```



`prj.conf` 文件内容相当直观：

```
