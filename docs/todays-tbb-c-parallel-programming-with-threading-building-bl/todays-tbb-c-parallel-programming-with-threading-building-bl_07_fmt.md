# 7. 内存分配

本章讨论任何并行程序中的一个*关键*部分：可扩展内存分配，包括使用`new`以及显式调用`malloc`、`calloc`等。无论我们是否使用线程构建模块（TBB）的任何其他部分，都可以使用可扩展内存分配。除了直接使用的接口外，TBB 还提供“代理”库，用于自动替换用于动态内存分配的 C/C++ 函数，这是一种简单、有效且流行的方法，无需任何代码更改即可获得性能提升。这一点很重要，并且无论您使用 C++ 的熟练程度如何，无论您是使用现代且推荐的智能指针（`std::unique_ptr`、`std::shared_ptr`或`std::weak_ptr`）还是现在不推荐的原始指针，它都有效。使用可扩展内存分配器的性能优势非常显著，因为它们直接解决了否则会限制扩展并存在错误共享风险的问题。TBB 是最早广泛使用的可扩展内存分配器之一，这在很大程度上是因为它随 TBB 免费提供，以帮助强调在任何并行程序中考虑内存分配的重要性。它至今仍然非常流行，并且是可用的最佳可扩展内存分配器之一。

现代 C++ 编程（倾向于使用智能指针）结合并行思维，鼓励我们显式地使用`std::allocate_shared`或隐式地使用`std::make_shared`来使用 TBB 可扩展内存分配器。

## 现代 C++ 内存分配

虽然性能对于并行编程尤其重要，但*正确性*对于*所有*应用程序都是一个关键议题。内存分配/释放问题是应用程序中错误的重要来源，这导致了 C++ 标准中许多新增内容，也改变了人们对现代 C++ 编程的认知！

现代 C++ 编程*鼓励*使用托管内存分配，这得益于 C++11 中引入的智能指针（`make_shared`、`allocate_shared`等），并*不鼓励*大量使用`malloc`或`new`。从本书第一章开始，我们就在示例中使用了`std::make_shared`。C++17 中新增的`std::aligned_alloc`提供了缓存对齐以避免伪共享，但并未解决可扩展内存分配问题。许多额外功能正在为未来的 C++ 修订版开发中，但尚未明确支持可扩展性。

TBB 继续为并行程序员提供这一关键组件：*可扩展内存分配*。TBB 以一种与所有版本的 C++ 和 C 标准完美契合的方式实现这一点。TBB 中支持的核心与灵魂可以描述为*按线程进行内存池化*。这种池化避免了因数据在缓存间不必要迁移而导致的性能下降。TBB 还提供了结合缓存对齐的可扩展内存分配，这比单纯使用`std::aligned_alloc`所能预期的效果更具可扩展性。缓存对齐并非默认行为，因为不加区分地使用会大幅增加内存占用。

正如本章所讨论的，使用可扩展内存分配对性能至关重要。`std::make_shared`不允许指定分配器，但有一个对应的`std::allocate_shared`，它确实允许指定分配器。

本章重点介绍可扩展内存分配器，无论应用程序选择何种 C++ 内存分配方式，都应使用这些分配器。现代 C++ 编程，结合并行思维，会鼓励我们显式地将`std::allocate_shared`与 TBB 可扩展内存分配器一起使用，或者通过重写默认的`new`来隐式地将`std::make_shared`与 TBB 结合，使其使用 TBB 可扩展内存分配器。请注意，`std::make_shared`不受特定类的`new`运算符影响，因为它实际上分配了更大的内存块来同时管理类的内容及其记账所需的额外空间（具体来说，就是为使其成为智能指针而添加的原子变量）。这就是为什么重写默认的`new`（以使用 TBB 分配器）足以影响`std::make_shared`。

![img/466505_2_En_7_Fig1_HTML.png](img/466505_2_En_7_Fig1_HTML.png)

一个三列表格，标题分别为“使用方式”、“摘要”和“接口图示”。它描述了 C/C++ 中内存分配的不同使用方法：
1.  “C/C++ 代理”是最流行的方式，自动替换标准内存分配方法，无需修改代码。相关函数见图 7-4。
2.  “C 函数”使用标准函数如`malloc`，列表见图 7-10。
3.  “C++ 类”使用标准接口如`std::allocator`，列表见图 7-12。
4.  “性能优化调整”涉及提升性能的方法，包括使用大页面，详情见图 7-14。

图 7-1

使用 TBB 可扩展内存分配器的方式

## 可扩展内存分配：是什么

本章按图 7-1 所列的四个类别来组织讨论 TBB 的可扩展内存能力。所有四个类别的特性可以自由混合；我们将它们分成类别只是为了解释所有功能。C/C++ 代理库是目前最流行的使用可扩展内存分配器的方式。

可扩展内存分配器与 TBB 的其他部分清晰分离，因此我们为并发使用选择的内存分配器可以独立于并行算法和容器模板的选择。

## 可扩展内存分配：为什么

虽然本书大部分内容展示了如何通过并行工作来提升应用程序性能，但未考虑线程感知的内存分配和释放可能会破坏我们的辛勤工作！在并行程序中，谨慎的内存分配至关重要，主要涉及两个问题：分配器的争用和缓存效应。

当使用普通的非线程分配器时，内存分配可能成为多线程程序中的严重瓶颈，因为每个线程在从单个全局堆中分配和释放内存时都会竞争一个全局锁。以这种方式运行的程序是不可扩展的。事实上，由于这种争用，大量使用内存分配的程序可能会随着处理器核心数量的增加而变慢！可扩展内存分配器通过使用更复杂的数据结构来很大程度上避免争用，从而解决了这个问题。

另一个问题，缓存效应，是因为内存使用背后存在数据缓存的硬件机制。因此，程序中的数据使用会影响数据需要缓存的位置。如果我们为线程 B 分配内存，而分配器给了我们线程 A 最近释放的内存，那么很可能我们无意中导致数据在缓存之间复制，这可能会不必要地降低应用程序的性能。此外，如果为不同线程分配的内存放置得过于接近，它们可能会共享一个缓存行。我们可以将共享描述为*真共享*（共享同一个对象）或*伪共享*（没有对象被共享，但对象恰好落在同一个缓存行中）。任何一种共享都可能对性能产生特别严重的负面影响，但*伪共享*尤其值得关注，因为它本意并非共享，因此是可以避免的。我们可以通过使用类`cache_aligned_allocator<T>`来避免伪共享，该类始终从缓存行边界开始分配，并维护每线程堆，必要时会不时重新平衡。这种组织方式也有助于解决之前的争用问题。

使用可扩展内存分配器的好处很容易带来 20-30% 的性能提升，我们甚至听说过在极端情况下，仅通过重新链接可扩展内存分配器，程序性能就能提升 4 倍。

### 通过填充避免伪共享

如果数据结构的内部结构因伪共享而引发问题，则需要使用填充。在第 8 章中，我们将使用一个直方图示例。直方图的桶和桶的锁都是可能的数据结构，它们在内存中紧密排列，以至于多个任务可能会更新单个缓存行中的数据。

在数据结构中，填充的思想是让元素之间保持足够的间距，从而避免多个任务更新相邻的元素。

关于伪共享，我们首先要采取的措施是，在声明共享直方图（见图 8-20）时，使用`tbb::cache_aligned_allocator`或`std::aligned_alloc`，而不是`std::allocator`或`malloc`，如图 7-2 所示。

![img/466505_2_En_7_Fig2_HTML.png](img/466505_2_En_7_Fig2_HTML.png)

代码片段展示了一个 C++ 向量声明，该向量使用缓存对齐分配器用于“atom_bin”，以及一个以“num_bins”为参数调用“hist_p”的函数。

图 7-2

简单的原子类型直方图向量。示例代码 `synchronization/histogram_07_3rd_safe_parallel_cache_aligned.cpp`

然而，这仅仅是对齐了直方图向量的起始位置，并确保`hist_p[0]`位于缓存行的开头。这意味着`hist_p[0], hist_p[1], ... , hist_p[15]`存储在同一个缓存行中，当一个线程递增`hist_p[0]`而另一个线程递增`hist_p[15]`时，就会导致伪共享。为了解决这个问题，我们需要确保直方图的每个位置（即每个桶）都占用一个完整的缓存行，这可以通过使用图 7-3 所示的填充策略来实现。

![img/466505_2_En_7_Fig3_HTML.png](img/466505_2_En_7_Fig3_HTML.png)

该图片展示了一个 C++ 代码片段，定义了一个结构体并使用了并行处理。`atom_bin`结构体包含一个对齐到 128 字节的原子整数`count`。使用`tbb::cache_aligned_allocator`为`atom_bin`元素创建了一个向量`hist_p`。一个`for_each`循环遍历图像，使用`uint8_t`索引递增直方图数组`hist`。关键词：C++ 代码，原子操作，并行处理，向量，直方图。

图 7-3

通过在原子类型直方图向量中使用填充来消除伪共享。示例代码 `synchronization/histogram_07_3rd_safe_parallel_cache_aligned.cpp`

如图 7-3 所示，桶数组 `hist_p` 现在是一个结构体向量，每个结构体包含一个原子变量，并具有 128 字节的对齐，以确保在 Intel 处理器（截至今日）上实现无伪共享的缓存行安全实现。

我们这种无伪共享的数据结构占用的空间是原始数据结构的 16 倍。这是计算机编程中经常出现的空间-时间权衡的又一个例子：现在我们占用了更多内存，但代码运行速度更快了。其他例子包括：更小的代码 vs. 循环展开、调用函数 vs. 函数内联、或者处理压缩数据 vs. 未压缩数据。

这保证了 `hist_p` 的每个桶都占用一个完整的缓存行，这要归功于 `alignas()` 方法。还有一点！我们喜欢编写可移植的代码，对吧？如果未来或不同架构的缓存行大小不同怎么办？没问题，C++17 标准提供了我们需要的解决方案：

![](img/466505_2_En_7_Figa_HTML.png)

代码片段展示了一个名为 `atom_bin` 的 C++ 结构体，其对齐属性设置为 `hardware_destructive_interference_size`。它包含一个原子整数 `count`。使用 `tbb::cache_aligned_allocator` 声明了一个名为 `hist_p` 的 `atom_bin` 对象向量，其大小为 `num_bins`。

很好，假设我们已经解决了 `伪共享` 问题，那么真共享问题呢？

两个不同的线程最终可能会递增同一个桶，这会导致该桶在缓存之间来回“乒乓”。我们需要一个更好的主意来解决这个问题！我们将在第 8 章讨论 `私有化和归约` 时展示如何处理这个问题。

## 可扩展内存分配替代方案

如今，TBB 并不是可扩展内存分配的唯一选择。虽然我们非常喜欢它，但我们将在本节介绍最流行的选项。在使用 TBB 进行并行编程时，使用可扩展内存分配器至关重要，无论是 TBB 自带的还是其他的。使用 TBB 编写的程序可以利用任何内存分配器解决方案。

TBB 是第一个推广可扩展内存分配以及其他并行编程技术的流行并行编程方法，因为 TBB 的创建者理解在任何并行程序中考虑内存分配的重要性。TBB 内存分配器至今仍然非常流行，并且绝对仍然是可用的最佳可扩展内存分配器之一。

无论我们是否使用 Threading Building Blocks (TBB) 的其他部分，都可以使用 TBB 可扩展内存分配器。同样，TBB 也可以与任何可扩展内存分配器一起运行。

TBB 可扩展内存分配器最流行的替代方案是 `jemalloc`、`tcmalloc` 和 `llalloc`。与 TBB 中的可扩展内存分配器一样，这些是 `malloc` 的替代方案，它们强调避免碎片化，同时提供可扩展的并发支持。（内存分配中的碎片化是指内存的低效使用，当空闲内存变成一组小的、不连续的块时就会发生，导致难以满足分配请求。）这三个都是开源且许可宽松（BSD 或 Apache）的。

有些人会告诉你，他们已经将 `tbbmalloc` 与其他分配器在他们的应用程序中进行了比较，并发现 `tbbmalloc` 对他们的应用程序更优越。这很常见。然而，即使在其他地方大量使用 TBB，也有人选择 `jemalloc`、`tcmalloc` 或 `llalloc`。这同样可行。选择权在你手中。

`jemalloc` 是 FreeBSD 的 `libc` 分配器。最近，还添加了额外的开发者支持功能，如堆分析和广泛的监控/调优钩子。`jemalloc` 被 Facebook 使用。

`tcmalloc` 是 Google 的 `gperftools` 的一部分，其中包括 `tcmalloc` 和一些性能分析工具。`tcmalloc` 被 Google 使用。

来自 Lockless Inc. 的 `llalloc` 作为开源无锁内存分配器免费提供，或者可以购买用于闭源软件。

各个应用程序的行为，特别是内存分配和释放的模式，使得无法从这些选项中选出一个适合所有情况的赢家。我们相信，如果默认的 `malloc` 函数或 `new` 运算符属于不可扩展的类型（随着时间的推移，这已经越来越不成问题——许多 malloc 现在已针对多线程代码进行了优化，而在 TBB 首次出现时，没有一个是这样），那么选择 `TBBmalloc`、`jemalloc`、`tcmalloc` 和 `llalloc` 中的任何一个都将远优于它们。

## 编译注意事项

在使用 Intel 编译器或 `gcc` 编译程序时，最好传入以下标志：

*   `-fno-builtin-malloc`（在 Windows 上：`/Qfno-builtin-malloc`）
*   `-fno-builtin-calloc`（在 Windows 上：`/Qfno-builtin-calloc`）
*   `-fno-builtin-realloc`（在 Windows 上：`/Qfno-builtin-realloc`）
*   `-fno-builtin-free`（在 Windows 上：`/Qfno-builtin-free`）

这是因为编译器可能会假设使用其自己的内置函数来进行某些优化。当使用其他内存分配器时，这些假设可能不成立。不使用这些标志可能不会导致问题，但为了安全起见，这样做总归没错。查阅您最喜爱的编译器的文档可能是明智之举。

## 最常用方式（C/C++ 代理库）：操作方法

使用代理库，我们可以通过动态内存接口替换技术，全局替换 `new`/`delete` 以及 `malloc`、`calloc`、`realloc`、`free` 等例程。这种自动替换 `malloc` 及其他 C/C++ 动态内存分配函数的方式，是目前使用 TBB 可扩展内存分配器功能最流行的方法，并且非常有效。

我们可以通过使用 `tbbmalloc_proxy` 库来替换 `malloc`、`calloc`、`realloc`、`free` 等函数（完整列表见图 7-4）以及 `new`/`delete`。这种方法使用简单，对大多数程序来说已经足够。各操作系统上使用的具体机制略有不同，但最终效果在所有平台上都是一致的。库的名称如图 7-5 所示。

![](img/466505_2_En_7_Fig5_HTML.jpg)

一张表格，比较了不同操作系统的发布版和调试版库。对于 Linux，发布版库为 "libtbbmalloc_proxy.so.2"，调试版库为 "libtbbmalloc_proxy_debug.so.2"。对于 macOS，发布版库为 "libtbbmalloc_proxy.dylib"，调试版库为 "libtbbmalloc_proxy_debug.dylib"。对于 Windows，发布版库为 "tbbmalloc_proxy.dll"，调试版库为 "tbbmalloc_proxy_debug.dll"。

图 7-5

代理库的名称

![](img/466505_2_En_7_Fig4_HTML.png)

一张表格，比较了 Linux、macOS 和 Windows 平台上内存管理函数的替换情况。这些函数包括全局 C++ 运算符、标准 C 库函数以及平台特定函数。所有平台都替换全局 C++ 运算符和标准 C 库函数。Linux 额外支持 GNU C 库函数，而 Windows 支持 Microsoft C 运行时库函数。macOS 和 Linux 支持 `valloc` 函数，macOS 支持 `malloc_size`。注释指出，平台特定的替换可能有所不同，详见 TBB 开发者指南。

图 7-4

代理替换的例程列表

### Linux：malloc/new 代理库使用方法

在 Linux 上，我们可以通过在程序加载时使用 `LD_PRELOAD` 环境变量加载代理库，或者将主可执行文件与代理库链接（`-ltbbmalloc_proxy`）来进行替换。Linux 程序加载器必须在程序加载时能够找到代理库和可扩展内存分配器库。为此，我们可以将包含这些库的目录添加到 `LD_LIBRARY_PATH` 环境变量中，或者将其添加到 `/etc/ld.so.conf` 中。动态内存替换存在两个限制：(1) 不支持 `glibc` 内存分配钩子，例如 `__malloc_hook`；(2) 不支持 `Mono`（微软 `.NET` 框架的一个开源实现）。

### Windows：malloc/new 代理库使用方法

在 Windows 上，我们必须修改可执行文件。我们可以通过在源代码中添加 `#include` 来强制加载代理库，或者使用如图 7-6 所示的特定链接器选项。Windows 程序加载器必须在程序加载时能够找到代理库和可扩展内存分配器库。为此，我们可以将包含这些库的目录添加到 `PATH` 环境变量中。

包含 `tbbmalloc_proxy.h`（这将导致它在应用程序启动时加载）：

```cpp
#include <tbb/tbbmalloc_proxy.h>
```

或者将以下参数添加到二进制文件的链接器选项中（该文件在应用程序启动时加载）。这些参数可以为 EXE 文件或在应用程序启动时加载的 DLL 指定：

![](img/466505_2_En_7_Fig6_HTML.png)


在不同 Windows 架构下使用 `tbbmalloc_proxy.lib` 的说明。对于 win32，使用三个下划线：`tbbmalloc_proxy.lib /INCLUDE:"___TBB_malloc_proxy"`。对于 win64，使用两个下划线：`tbbmalloc_proxy.lib /INCLUDE:"__TBB_malloc_proxy"`。

图 7-6 在 Windows 上使用代理库的方法（注意：与 win64 相比，win32 多一个下划线）

Windows 开发者还有两个额外的功能来辅助调试：

![图 7-7](img/466505_2_En_7_Fig7_HTML.png)

展示了一个 C++ 代码片段，包含一个 `main` 函数，该函数检查是否可以使用 `tbbmalloc_proxy` 替换内存分配例程。如果替换失败，它会打印一条错误消息并记录详细信息。代码包含了头文件 `tbb/tbbmalloc_proxy.h` 和 `stdio.h`。示例输出显示了一条失败消息：`"tbbmalloc_proxy cannot replace memory allocation routines"`，并提供了成功和失败的内存操作详情及字节模式。

图 7-7 Windows 替换日志实用函数 `TBB_malloc_replacement_log`。示例代码 `memalloc/windows_proxy.cpp`

1. 将 `TBB_MALLOC_DISABLE_REPLACEMENT` 环境变量设置为 `1`，将在设置该变量期间禁用程序调用的替换。在这种情况下，程序将使用标准的动态内存分配函数。请注意，即使禁用了 oneTBB 内存分配库的使用，程序启动时仍然需要这些库。

2. `TBB_malloc_replacement_log` 函数会创建一个日志，指示动态内存替换是否发生。这是 Windows 特有的功能，因为 Windows 上的替换机制（与其他操作系统有很大不同）具有其特殊性。图 7-7 显示了一个示例。

### 测试代理库的使用

作为一项简单的复核，以确认我们的程序正在利用更快的分配方式，我们可以在多核机器上使用图 7-8 中的测试程序。在图 7-9 中，我们展示了如何运行这个小测试，以及在一台运行 Ubuntu Linux 的四核虚拟机上观察到的计时差异。在 Windows 上直接使用 Visual Studio 的“性能探查器”，我们测得未使用可扩展内存分配器时耗时为 94 毫秒，使用后（在 `tbb_mem.cpp` 中添加 `#include <tbb/tbbmalloc_proxy.h>`）耗时为 50 毫秒。此类计时的唯一目的是验证我们的配置是否正确。所有这些运行结果都表明，这个小测试可以验证可扩展内存分配器的注入（针对 `new`/`delete`）是否生效，并且能带来显著的性能提升！改用 `malloc()` 和 `free()` 也能得到类似的结果。我们将此代码作为 `tbb_malloc.cpp` 包含在与本书相关的示例程序下载中。

示例程序确实会占用大量栈空间，因此“`ulimit –s unlimited`”（Linux/macOS）或“`/STACK:10000000`”（Visual Studio：属性 ➤ 配置属性 ➤ 链接器 ➤ 系统 ➤ 堆栈保留大小）对于避免程序立即崩溃至关重要。

![图 7-10](img/466505_2_En_7_Fig10_HTML.jpg)

该图片是一个表格，列出了可扩展内存分配函数，这些函数分为两个系列以及适用于所有系列的附加函数。系列 1 包括 `scalable_malloc`、`scalable_free`、`scalable_realloc`、`scalable_calloc` 和 `scalable_posix_memalign` 等函数，每个函数都有对应的类似函数，如 `malloc`、`free`、`realloc`、`calloc` 和 `posix_memalign`。系列 2 包括 `scalable_aligned_malloc`、`scalable_aligned_realloc` 和 `scalable_aligned_free`，其类似函数对应 `posix_memalign`、`realloc` 和 `free`。适用于所有系列的函数包括 `scalable_msize`、`scalable_allocation_mode` 和 `scalable_allocation_command`，并附有关于其用途的描述以及性能调优章节的参考信息。

图 7-10 TBB 可扩展内存分配器提供的函数

![图 7-9](img/466505_2_En_7_Fig9_HTML.png)

该图片展示了名为 `tbb_mem` 的程序在不同条件下的执行时间对比。最初，程序使用命令 `g++ -o tbb_mem tbb_mem.cpp -ltbb` 编译并执行，显示实际时间为 0.090 秒，用户时间为 0.301 秒，系统时间为 0.099 秒。当环境变量 `LD_PRELOAD` 设置为使用 `libtbbmalloc_proxy.so` 时，执行时间改善为实际时间 0.020 秒，用户时间 0.188 秒，系统时间 0.039 秒。取消设置 `LD_PRELOAD` 后，时间恢复为实际 0.091 秒，用户 0.272 秒，系统 0.102 秒。另一种编译方式 `g++ -o tbb_mem tbb_mem.cpp -ltbb -ltbbmalloc_proxy` 显示实际时间 0.025 秒，用户时间 0.190 秒，系统时间 0.029 秒，表明使用代理时性能表现一致。

图 7-9 运行并计时图 7-8 中的代码 – 示例输出

![图 7-8](img/466505_2_En_7_Fig8_HTML.png)

C++ 代码片段，演示了使用英特尔线程构建模块（TBB）库进行并行处理。该代码初始化了一个类型为 `double`、大小为 `N` 的指针数组 `a`。它使用 `tbb::parallel_for` 为数组中的每个元素分配内存，然后释放内存。程序返回 `0`，表示执行成功。

图 7-8 用于测试 `new`/`delete` 速度的小型测试程序。示例代码 `memalloc/tbb_mem.cpp`

## C 函数：用于 C 语言的可扩展内存分配器

图 7-10 中列出了一组函数，它们提供了可扩展内存分配器的 C 语言级别接口。由于 TBB 编程使用 C++，这些接口并非为 TBB 用户提供，而是供 C 代码使用。

每个分配例程 `scalable_x` 的行为类似于库函数 `x`。这些例程形成了图 7-11 中所示的两个系列。由一个系列中的 `scalable_x` 函数分配的存储空间，必须由同一系列中的 `scalable_x` 函数释放或调整大小，而不能由 C 标准库函数执行。同样，由 C 标准库函数或 C++ `new` 分配的任何存储空间，也不应由 `scalable_x` 函数释放或调整大小。

这些函数由特定的 `#include <tbb/scalable_allocator.h>` 定义。

![图 7-12](img/466505_2_En_7_Fig12_HTML.png)

一个比较 C++ 中三种内存分配器的表格：`tbb::cache_aligned_allocator<T>` 提供与缓存行对齐的可扩展内存分配，可减少伪共享，但会增加内存消耗。`tbb::scalable_allocator<T>` 提供可扩展内存分配，但需要 TBBmalloc 库。`tbb::tbb_allocator<T>` 会自动选择可扩展分配器（如果可用），否则默认使用标准 `malloc`，无需 TBBmalloc 库即可运行。

图 7-12 TBB 可扩展内存分配器提供的类

![图 7-11](img/466505_2_En_7_Fig11_HTML.jpg)

一个比较两个系列内存管理例程的表格。系列 1 包括分配例程：`scalable_malloc`、`scalable_calloc`、`scalable_realloc` 和 `scalable_posix_memalign`，以及释放例程 `scalable_free`，类似于 C 标准库和 POSIX。系列 2 包括 `scalable_aligned_malloc` 和 `scalable_aligned_realloc`，以及释放例程 `scalable_aligned_free`，类似于 Microsoft C 运行时。

图 7-11 按系列划分的分配-释放函数配对

## C++ 类：用于 C++ 的可扩展内存分配器

虽然代理库提供了采用可扩展内存分配的一揽子解决方案，但它完全基于我们可能选择直接使用的特定功能。TBB 通过三种方式提供用于分配的 C++ 类：(1) 具有 C++ STL `std::allocator<T>` 所需签名的分配器，(2) 支持 STL 容器的内存池，以及 (3) 用于对齐数组的特定分配器。

### 具有 `std::allocator<T>` 签名的分配器


图 7-12 中列出的一组类提供了可扩展内存分配器的 C++ 级别接口。TBB 有三个模板类（`tbb_allocator`、`cache_aligned_allocator` 和 `scalable_allocator`），它们支持与 C++ 标准中 `std::allocator<T>` 相同的签名。这包括根据 C++11 及之前的标准支持 `<void>` 和 `<T>`，该特性在 C++17 中已被弃用。这意味着它们可以作为分配例程传递给 STL 类模板（如 `vector`）使用。这四个类都模拟了一个分配器概念，满足 C++ 的所有“分配器要求”，并且具有标准要求的、用于 ISO C++ 容器的额外保证。

## `scalable_allocator`

`scalable_allocator` 类模板以一种随处理器数量扩展的方式分配和释放内存。使用 `scalable_allocator` 代替 `std::allocator` 可能会提高程序性能。由 `scalable_allocator` 分配的内存应由 `scalable_allocator` 释放，而不是由 `std::allocator` 释放。

`scalable_allocator` 分配器类模板要求 `TBBmalloc` 库可用。如果缺少该库，对 `scalable_allocator` 的调用将失败。相比之下，如果内存分配器库不可用，其他分配器（`tbb_allocator` 或 `cache_aligned_allocator`）会回退到使用 `malloc` 和 `free`。

此类通过 `#include <tbb/scalable_allocator.h>` 定义，并且值得注意的是，它并未被通常包含所有内容的 `tbb/tbb.h` 所包含。

## `tbb_allocator`

`tbb_allocator` 类模板在 `TBBmalloc` 库可用时，通过该库分配和释放内存；否则，它将回退使用 `malloc` 和 `free`。`cache_aligned_allocator` 和 `zero_allocator` 使用了 `tbb_allocator`；因此，它们在 `malloc` 上提供相同的回退机制，但 `scalable_allocator` 不提供，因此如果 `TBBmalloc` 库不可用，它将失败。此类通过 `#include <tbb/tbb_allocator.h>` 定义。

## `cache_aligned_allocator`

`cache_aligned_allocator` 类模板既提供了可扩展性，也提供了对伪共享的防护。它通过确保每次分配都在单独的高速缓存行上进行，来解决伪共享问题。

仅在伪共享很可能成为实际问题时，才使用 `cache_aligned_allocator`（参见图 7-2）。`cache_aligned_allocator` 的功能会带来一定的空间开销，因为它以高速缓存行大小的内存块为倍数进行分配，即使对于小对象也是如此。填充通常为 128 字节。因此，使用 `cache_aligned_allocator` 分配许多小对象可能会增加内存使用量。

同时尝试 `tbb_allocator` 和 `cache_aligned_allocator`，并针对特定应用程序测量其性能，是一个好主意。

请注意，只有当两个对象都使用 `cache_aligned_allocator` 分配时，才能保证它们之间免受伪共享的影响。例如，如果一个对象由 `cache_aligned_allocator<T>` 分配，而另一个对象以其他方式分配，则无法保证免受伪共享的影响，因为 `cache_aligned_allocator<T>` 从高速缓存行的边界开始分配，但不一定分配到高速缓存行的末尾。如果正在分配一个数组或结构体，由于只有分配的起始位置是对齐的，因此各个数组或结构体元素可能会与其他元素一起位于同一高速缓存行上。图 7-3 展示了这种情况的一个示例，以及通过填充将元素强制放置到单独高速缓存行的方法。

此类通过 `#include <tbb/cache_aligned_allocator.h>` 定义。

## 选择性替换 `new` 和 `delete`

开发自定义的 `new`/`delete` 运算符可能有多种原因，包括错误检查、调试、优化以及使用统计信息收集。

我们可以将 `new`/`delete` 视为针对单个对象和对象数组的不同变体。此外，C++11 定义了每种变体的抛出、不抛出和放置版本：要么是全局集合（`::operator new`、`::operator new[]`、`::operator delete` 和 `::operator delete[]`），要么是类特定的集合（对于类 `X`，我们有 `X::operator new`、`X::operator new[]`、`X::operator delete` 和 `X::operator delete[]`）。最后，C++17 为所有版本的 `new` 添加了一个可选的 alignment 参数。

如果我们想全局替换所有 `new`/`delete` 运算符，并且没有任何自定义需求，我们将使用代理库。这样做还有一个好处，即可以替换 `malloc`/`free` 以及相关的 C 函数。

对于自定义需求，最常见的是重载类特定的运算符，而不是全局运算符。本节以替换全局 `new`/`delete` 运算符为例进行说明，这些运算符可以根据特定需求进行定制。我们展示了抛出和不抛出版本，但没有覆盖放置版本，因为它们实际上并不分配内存。我们也没有实现带有对齐（C++17）参数的版本。也可以使用相同的概念为单个类替换 `new`/`delete` 运算符，在这种情况下，您可以选择实现放置版本和对齐功能。如果使用了代理库，所有这些都由 TBB 管理。

图 7-13 展示了一种替换 `new` 和 `delete` 的方法。所有版本的 `new` 和 `delete` 应一次性替换，这相当于四个版本的 `new` 和四个版本的 `delete`。当然，有必要与可扩展内存库进行链接。

我们的示例选择忽略任何 new 处理程序，因为存在线程安全问题。我们对基本签名的变体包含了额外的参数 `const std::nothrow_t&`，这意味着该运算符不会抛出异常，而是在分配失败时返回 `NULL`。这些不抛出异常运算符可用于 C 运行时库。

![](img/466505_2_En_7_Fig13_HTML.png)

```cpp
// C++ 代码片段，演示了使用来自 "tbb/scalable_allocator.h" 库的 scalable_malloc 和 scalable_free 进行自定义内存分配和释放。
// 代码包含了带有 nothrow 规范的 new、new[]、delete 和 delete[] 的重载运算符。
// 注释解释了由于 scalable_malloc 的高效性而省略了重试循环。
```

图 7-13 替换 `new` 和 `delete` 运算符的演示。示例代码 `memalloc/replace_new_n_delete.cpp`

## 性能调优：一些控制旋钮

TBB 提供了一些关于操作系统内存分配、大页面支持和内部缓冲区刷新的特殊控制。提供这些功能是为了微调性能。

`大页面`（Windows 上的`大页面`）用于提高使用大量内存的程序的性能。为了使用大页面，我们需要一个支持该功能的处理器和操作系统，然后我们需要做一些事情，以便我们的应用程序能够利用大页面。幸运的是，大多数系统都满足这些要求，并且 TBB 包含对大页面的内置支持。

### 什么是大页面？

在大多数情况下，处理器一次分配 4K 字节的内存，这些内存通常称为页面。虚拟内存系统使用页表将地址映射到实际的内存位置。无需深入探讨，只需说明一点：应用程序使用的内存页面越多，所需的页面描述符就越多，而大量页面描述符的频繁使用会因多种原因导致性能问题。为了解决这个问题，现代处理器支持比 4K 大得多的额外页面大小（例如，2MB）。对于一个使用 2GB 内存的程序，使用 4K 页面描述 2GB 内存需要 524,288 个页面描述符。使用 2MB 描述符只需要 1,024 个页面描述符，如果 1GB 描述符可用，则只需要两个。当然，没有什么是完美的，大页面在某些情况下可能会降低性能。在多插槽系统上，启用大页面可能会导致使用某些技术（例如，auto-NUMA、内存分层）时，插槽之间的内存迁移（NUMA 目标）变得更加昂贵，因为操作系统现在需要复制整个大页面（例如，2MB）。与往常一样，在调优时需要多加注意，以根据特定应用程序的行为验证实际结果。

### TBB 对大页的支持

要在 TBB 内存分配中使用大页，需要通过调用 `scalable_allocation_mode(TBBMALLOC_USE_HUGE_PAGES,1)` 或设置 `TBB_MALLOC_USE_HUGE_PAGES` 环境变量为 `1` 来显式启用。当使用 `tbbmalloc_proxy` 库替换标准 `malloc` 例程时，环境变量非常有用。

# TBB 可扩展内存分配器的优化方法

这些方法提供了调整 TBB 可扩展内存分配器所有使用场景（无论使用方式如何：代理库、C 函数或 C++ 类）所用算法的途径。函数优先级高于任何环境变量设置。这些功能绝非供随意使用；它们是为自称“控制狂”的用户准备的，并为针对特定需求优化性能提供了绝佳方法。我们建议在目标环境中使用这些功能时，仔细评估其对应用程序性能的影响。

当然，这两种方法都假设系统/内核已配置为可分配大页。TBB 内存分配器还支持预分配大页和透明大页，后者在条件合适时由 Linux 内核自动分配。大页并非万能药；如果使用不当，可能会对性能产生负面影响。

如图 7-14 所列，这些函数通过`#include <tbb/tbb_allocator.h>`定义。

![](img/466505_2_En_7_Fig14_HTML.jpg)

该图片显示了一个包含三个部分的表格，详细说明了 TBB 分配器特定的函数和模式。第一部分描述了函数`int scalable_allocation_mode`，其参数为`int mode`和`intptr_t value`，允许使用如`TBBMALLOC_USE_HUGE_PAGES`或`TBBMALLOC_SET_SOFT_HEAP_LIMIT`等模式。第二部分提到了环境变量`TBB_MALLOC_USE_HUGE_PAGES`，当其值为 `"1"` 时，若操作系统支持，则启用大页。第三部分描述了函数`int scalable_allocation_command`，其参数为`int cmd`和`void *reserved`，并指出 `reserved` 应为零，用于调用 TBB 分配器特定的命令。

## `scalable_allocation_mode(int mode, intptr_t value)`

`scalable_allocation_mode` 函数可用于调整可扩展内存分配器的行为。其参数（如下两段所述）控制 TBB 分配器行为的各个方面。如果操作成功，函数返回 `TBBMALLOC_OK`；如果 `mode` 不是后续小节中描述的模式之一，或者 `value` 对于给定模式无效，则返回 `TBBMALLOC_INVALID_PARAM`。在适用条件下，可能返回 `TBBMALLOC_NO_EFFECT`（请参阅每个函数的说明）。

### `TBBMALLOC_USE_HUGE_PAGES`

```
scalable_allocation_mode(TBBMALLOC_USE_HUGE_PAGES, 1)
```

如果操作系统支持，此函数将启用分配器对大页的使用；第二个参数为零则禁用它。将 `TBB_MALLOC_USE_HUGE_PAGES` 环境变量设置为 `1` 与调用 `scalable_allocation_mode` 启用此模式效果相同。通过 `scalable_allocation_mode` 设置的模式优先于环境变量。如果平台不支持大页，该函数将返回 `TBBMALLOC_NO_EFFECT`。

### `TBBMALLOC_SET_SOFT_HEAP_LIMIT`

```
scalable_allocation_mode(TBBMALLOC_SET_SOFT_HEAP_LIMIT, size)
```

此函数为分配器从操作系统获取的内存量设置一个 `size` 字节的阈值。超过该阈值将促使分配器从其内部缓冲区释放内存；但是，这不会阻止 TBB 可扩展内存分配器在需要时请求更多内存。

## `int scalable_allocation_command(int cmd, void *reserved)`

`scalable_allocation_command` 函数可用于命令可扩展内存分配器执行由第一个参数指定的操作。第二个参数是保留参数，必须设置为零。如果操作成功，函数返回 `TBBMALLOC_OK`；如果 `reserved` 不等于零，或者 `cmd` 不是已定义的命令（`TBBMALLOC_CLEAN_ALL_BUFFERS` 或 `TBBMALLOC_CLEAN_THREAD_BUFFERS`），则返回 `TBBMALLOC_INVALID_PARAM`。可能返回 `TBBMALLOC_NO_EFFECT`，如下所述。

### `TBBMALLOC_CLEAN_ALL_BUFFERS`

```
scalable_allocation_command(TBBMALLOC_CLEAN_ALL_BUFFERS, 0)
```

此函数清理分配器的内部内存缓冲区，并可能减少内存占用。它可能导致后续内存分配请求的时间增加。该命令不适用于频繁使用，建议仔细评估性能影响。如果没有释放任何缓冲区，该函数将返回 `TBBMALLOC_NO_EFFECT`。

### `TBBMALLOC_CLEAN_THREAD_BUFFERS`

```
scalable_allocation_command(TBBMALLOC_CLEAN_THREAD_BUFFERS, 0)
```

此函数清理内部内存缓冲区，但仅针对调用线程。它可能导致后续内存分配请求的时间增加；建议仔细评估性能影响。如果没有释放任何缓冲区，该函数将返回 `TBBMALLOC_NO_EFFECT`。

## 总结

在任何并行程序中使用可扩展内存分配器都是一个基本要素。其性能提升可能非常显著。如果没有可扩展内存分配器，通常会因分配竞争、伪共享和其他无用的缓存到缓存传输而导致严重的性能问题。TBB 可扩展内存分配（`TBBmalloc`）功能包括使用 `new` 以及显式调用 `malloc` 等，所有这些都可以直接使用，也可以通过 TBB 的代理库功能自动替换。无论我们是否使用 TBB 的其他部分，都可以使用 TBB 中的可扩展内存分配；无论使用哪种内存分配器（`TBBmalloc`、`tcmalloc`、`jemalloc`、`llalloc`、`malloc` 等），都可以使用 TBB 的其他部分。

![知识共享许可协议](https://creativecommons.org/licenses/by-nc-nd/4.0)

**开放获取** 本章根据知识共享署名-非商业性使用-禁止演绎 4.0 国际许可协议 ([`creativecommons.org/licenses/by-nc-nd/4.0/`](http://creativecommons.org/licenses/by-nc-nd/4.0/)) 的条款进行许可，该协议允许任何非商业性使用、共享、分发和在任何媒介或格式中复制，前提是您给予原作者和来源适当的署名，提供指向知识共享许可协议的链接，并指明您是否修改了许可材料。根据本许可协议，您无权分享源自本章或其部分的改编材料。

除非在材料的署名行中另有说明，否则本章中的图片或其他第三方材料均包含在本章的知识共享许可协议中。如果材料未包含在本章的知识共享许可协议中，并且您的预期使用未得到法定法规的允许或超出了允许的使用范围，您将需要直接从版权所有者处获得许可。