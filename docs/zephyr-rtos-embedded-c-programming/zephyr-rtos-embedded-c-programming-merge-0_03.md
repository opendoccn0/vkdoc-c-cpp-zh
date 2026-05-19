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

