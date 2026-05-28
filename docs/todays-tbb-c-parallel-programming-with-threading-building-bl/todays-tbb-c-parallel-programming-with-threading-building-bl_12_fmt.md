# 12. 从 TBB 迁移到 oneTBB

如今的 TBB (oneTBB) 依赖于现代 C++，特别是 C++11 及更高版本，因此摒弃了在 C++11 之前时代所需的接口。此外，基于十多年的用户经验，调度器的接口也得到了清理，以提高可用性。

虽然 oneTBB 在源代码层面基本与 TBB 兼容，但一些接口已经消失。本章将讨论这些变化，以及在需要从旧版 TBB 迁移到新版 oneTBB 时应该怎么做。我们希望这既能提供一份代码迁移指南，也能向长期使用 TBB 的用户解释为何会发生这些变化。迁移很重要，因为错误和安全修复以及新功能和改进只会添加到 oneTBB 中。因此，为了继续获得最佳的 TBB 体验，我们需要迁移到 oneTBB。

## tbb:: 万岁——无需将代码迁移到 oneapi::

与我们“对我来说它仍然是 TBB”的主张一致，是否使用 `oneapi` 命名空间是可选的。我们建议不必费心对 TBB 代码进行任何修改来提及 `oneapi` 命名空间或头文件路径。只需使用 `tbb` 命名空间和头文件路径中的 `tbb` 即可，这一直有效，并且将继续有效。无需将 `tbb::` 重写为 `oneapi::tbb::`，或将 `<tbb/...>` 更改为 `<oneapi/tbb/...>`。

对于那些好奇这一切如何运作的人，`include/tbb` 中的文件包含了来自 `include/oneapi/tbb` 的对应头文件。例如，除了版权信息外，文件 `include/tbb/parallel_for.h` 只包含一行：

![](img/466505_2_En_12_Figa_HTML.png)

该图片显示了一行带有预处理器指令的 C++ 代码：`#include "../oneapi/tbb/parallel_for.h"`。文本以红色高亮显示，表示代码编辑器中可能存在错误或重要注释。

所有公共类和函数都在 `tbb` 命名空间中定义，但随后被*注入*到 `oneapi::tbb` 命名空间中。`include/oneapi/tbb` 中的每个头文件都包含如下代码：

![](img/466505_2_En_12_Figb_HTML.png)

代码片段显示了一个 C++ 命名空间声明。外部命名空间是 `oneapi`，在其内部，命名空间 `tbb` 被定义为 `::tbb` 的别名。文本带有语法高亮颜色编码。

完全理解这一切如何运作并不重要，但请放心，`tbb` 命名空间中的所有内容都在 `oneapi::tbb` 命名空间中（反之亦然），并且 `include/tbb` 中的所有头文件都重定向到 `include/oneapi/tbb` 目录中的头文件。

我们热爱 oneAPI 及其所做的一切——但我们不建议更改那些无需添加 `oneapi` 名称就能正常工作的代码。使用 `oneapi::tbb::` 只是一个便利特性，它简单地连接到 `tbb::`。同样，`<oneapi/tbb/...>` 等同于 `<tbb/...>`。

## 发生了什么变化

我们可以将从 TBB 到 oneTBB 的变更动机分为两类：(1) 与现代 C++ 对齐，以及 (2) 改进接口。在本章的最后，我们将讨论旧版 TBB 与新版 TBB (oneTBB) 在同时使用时的运行时兼容性（剧透警告：它们可以一起工作，但完全迁移到新库更有优势）。

### 变更：与现代 C++ 对齐

自 2011 年以来，C++ 标准委员会以三年为周期发布新标准。第一次更新 C++11 通常被认为是*现代 C++* 的开端。虽然预计 oneAPI 及其 C++ 库会随着时间的推移提高所需的 C++ 标准版本，但当前版本仅需要 C++11。C++11 引入了大量重要特性，例如 `rvalue` 引用、lambda 表达式、`auto`、`atomic` 变量类型、`unique_ptr`、`shared_ptr` 等等。

如果我们使用更新的 C++ 标准版本来编译应用程序，我们可能会解锁 oneTBB 中的额外功能，例如推导指引（在 C++17 中引入）。推导指引允许我们在某些情况下省略显式模板参数。如果我们使用 C++11 编译器（或标志）进行编译，则依赖于较新 C++ 标准特性的支持将不可用。

#### 移除 `tbb::atomic`

从 TBB 迁移到 oneTBB 的一个显著变化是，TBB 的原子接口已被弃用，转而采用现代 C++ 新增的更新标准原子接口。TBB 开发者确认，标准原子接口的性能与 TBB 原子接口相当，因此无需再维护这些手工实现的版本。同时，TBB 库的内部实现也已迁移至使用这些标准接口，这使得 TBB 库本身更具可移植性。

将 TBB 程序从 TBB 原子接口迁移到现代 C++ 原子接口，主要是一个机械性的替换工作。这包括将命名空间 `tbb` 改为 `std`，并使用 `<atomic>` 头文件。许多名称完全相同，但也有一些不同。例如，我们需要将对 `compare_and_swap` 的调用替换为 `compare_exchange_weak` 或 `compare_exchange_strong`。`tbb::atomic` 提供了一个拷贝构造函数（用于创建一个新的独立副本），而 `std::atomic` 则没有。

同步（包括原子操作）在本书中独占一章，因为它是并行编程中的一个关键主题。在第 8 章中，我们将一起讨论 TBB 和现代 C++ 的同步支持，以便充分探讨这个高级主题：确保我们的同步机制能够支持算法的高效扩展（即“不要让同步成为不必要的障碍”）。

对于第 8 章中使用的运行示例，我们看到了不同的并行实现，从一个错误的实现开始，然后迭代了不同的同步方案，包括粗粒度锁、细粒度锁、原子操作，以及一些完全不使用锁的替代实现。在此过程中，我们在一些值得注意的地方停留，介绍了能够表征互斥锁的特性、标准 C++ 库中可用的不同互斥锁类型以及 TBB 库中的扩展，以及依赖互斥锁实现算法时通常出现的常见问题。

图 12-1 展示了第 8 章中的示例，分别使用旧的 TBB 原子接口和标准原子接口的表达方式。如图所示，在这个特定案例中，变化非常微小。

![](img/466505_2_En_12_Fig1_HTML.png)

该图展示了两个 C++ 代码片段，演示了并行执行。第一个片段使用旧的 TBB 原子接口，包含 `#include <tbb/tbb.h>`，而第二个片段使用标准原子接口，包含 `#include <atomic>`。两个片段都在一个分块范围上执行并行 for 循环，根据图像数据递增直方图向量 `hist_p`。第一个片段标记为“(a) 使用旧的 TBB 原子接口”，第二个片段标记为“(b) 使用标准原子接口”。

图 12-1

第 8 章中的示例，展示了从 `tbb::atomic` 迁移到 `std::atomic` 的“之前”和“之后”。示例代码 `migration/migrate_atomics`

#### `tbb::tbb_exception`、`tbb::captured_exception`、`tbb::movable_exception`

如前所述，oneTBB 需要 C++11 支持，包括使用 `std::exception_ptr` 捕获异常的能力。在可以依赖 C++11 之前，TBB 提供了捕获、汇总和重新抛出异常的机制。异常在第 9 章中有更详细的描述。

#### 其他变更

其他与 C++ 标准进步相关的变更，只是让 TBB 更易于使用，例如支持 lambda 表达式作为为算法提供函数体的另一种方式，或者让 TBB 代码更高效，例如在适当的地方使用 `rvalue` 引用和 `std::move`。但这些其他变更只影响新编写的代码，不需要修改现有代码。

### 变更：移除冗余或有问题的接口

基于 TBB 十年的使用经验，强烈表明某些接口要么完全没有必要，要么容易出错。

#### 通过 `task_scheduler_init` 访问的控制

当 TBB 首次发布时，还不支持显式任务竞技场（显式竞技场在第 11 章中描述）。最初，只有一个在所有线程间共享的单一竞技场。在此期间，没有必要将控制分离为全局控制和影响特定竞技场的控制。`task_scheduler_init` 类是用于设置线程池中最大线程数、单一竞技场中的槽位数以及线程栈大小的单一接口。它的生命周期也控制着整个 TBB 调度器的初始化和终止。

但是，随着库的演进以及对多个隐式（然后是显式）任务竞技场的支持被引入，将控制分离为影响整体库属性的控制和影响特定竞技场的控制变得很有用。`task_scheduler_init` 类被排除在现代版本的库之外，因为它简单地将太多不同的关注点混为一谈，而这些关注点现在已由更清晰、分离的控制机制来处理。

## API变更与迁移

`task_scheduler_init`类在oneTBB首次发布之前就已弃用，并且完全未包含在现代化的库中。`tbb::info::default_concurrency()`函数已取代`tbb::task_scheduler_init::default_num_threads()`，成为查询默认线程数的方式。`tbb::global_control`类（在第11章中描述）是oneTBB用于设置全局参数（如最大并发度、线程栈大小和错误处理方法）的方法。而`task_arena`类（也在第11章中描述）是控制线程可用于参与工作的槽位数的新方式。

`task_arena`类持续演进，其功能远超`task_scheduler_init`所支持的，现在支持优先级级别和硬件感知约束，如第11章所述。图12-2展示了一个用这些新接口替换`task_scheduler_init`的简单示例。

![](img/466505_2_En_12_Fig2_HTML.png)

使用Intel线程构建块（TBB）的C++代码中旧接口与新接口的对比。顶部部分显示了使用`task_scheduler_init`和`parallel_for`循环的旧接口。底部部分显示了使用`global_control`、`task_arena`和`parallel_for`循环的新接口。两个部分都包含一个函数`setThreadsAndSlots`和一个执行`doWork(0.01)`的循环。

图12-2

从旧的`tbb::task_scheduler_init`接口迁移到新的`tbb::info`、`tbb::global_control`和`tbb::task_arena`接口。示例代码`migration/migrate_task_scheduler_init.cpp`

虽然图12-2可能更冗长，但几乎不会混淆全局线程池中可用线程数的设置与竞技场中可用槽位数的设置。我们也确切知道正在使用哪个竞技场，这在约束竞技场时非常重要。在第11章中，我们展示了如何结合使用`tbb::global_control`和`tbb::task_arena`来精确控制允许的最大并发度。

最后，TBB调度器的生命周期现在由`task_scheduler_handle`类和自由函数`void finalize(task_scheduler_handle &handle)`控制。

图12-3中的表格总结了这些混杂的关注点现在如何在oneTBB中被更清晰地分离。

![](img/466505_2_En_12_Fig3_HTML.png)

下表对比了由`task_scheduler_init`控制的功能及其在TBB中的替代方案。第一行涉及查询默认线程数，由`int tbb::info::default_concurrency()`替代。第二行涵盖全局参数，如`max_concurrency`和线程栈大小，由`tbb::global_control`替代。第三行讨论工作线程和主线程的槽位数，由`tbb::task_arena`替代。最后一行涉及TBB调度器及相关结构的生命周期，由`tbb::task_scheduler_handle`和`void tbb::finalize(task_scheduler_handle &handle)`替代。

图12-3

`task_scheduler_init`所处理的功能在oneTBB中如何被更清晰地分离的总结

### 移除 `parallel_do`

另一个从库中移除的接口是`parallel_do`。这样做并非因为它令人困惑，而是因为它冗余。在TBB的演进过程中，库中曾包含两个非常相似的算法：`parallel_do`和`parallel_for_each`。两者都通过遍历从`begin`到`end`的迭代器或遍历容器中的元素来创建任务。这两个接口的区别在于，`parallel_do`包含一个可选的`feeder`参数，供函数体用于添加更多需要并行处理的项目。随着TBB的现代化，这两个算法被融合为一个，即修订后的`parallel_for_each`。该算法的更新版本（在第2章中描述）支持向函数体提供可选的feeder参数。一旦完成这一添加，就没有理由再维护两个非常相似的算法了。

从`parallel_do`迁移到`parallel_for_each`的路径很简单，只需替换即可，如图12-4所示。

![](img/466505_2_En_12_Fig4_HTML.png)

TBB代码片段中新旧接口的对比。上方片段展示了使用`parallel_do`和`parallel_do_feeder<BlockIndex>`的旧接口。下方片段展示了使用`parallel_for_each`和`feeder<BlockIndex>`的新接口。两个片段都包含在满足条件时向右和向下添加后继节点的逻辑，并使用`ref_count`检查就绪状态。新接口使用了更新的函数名和结构，以实现更好的并行处理。

图12-4

从旧的`tbb::parallel_do`接口迁移到新的`tbb::parallel_for_each`接口。示例代码`migration/migrate_parallel_do.cpp`

### 移除类 `pipeline`

库的另一个清理工作是移除了类`tbb::pipeline`。TBB开发者认识到，类型安全的`tbb::parallel_pipeline`函数（在第2章中详细描述）对用户友好得多，并且足以满足TBB用户的关键用例。虽然是一个很好的替代品，但类`tbb::pipeline`确实涵盖了一个`tbb::parallel_pipeline`函数未覆盖的额外用例：*线程绑定过滤器*。

线程绑定过滤器完全不由TBB工作线程处理。相反，这些过滤器通过从非TBB控制的线程调用过滤器上的`process_item`或`try_process_item`函数来显式处理。在旧版TBB中引入时，此功能旨在用于实现通信或卸载库，这些库需要从特定线程调用函数——这些线程是唯一允许访问特定资源的线程。随着时间的推移，这些限制变得越来越少见。现在，这个功能已经变得完全没有必要了。

从旧的类`tbb::pipeline`迁移到新的类型安全函数`tbb::parallel_pipeline`的路径并非简单的查找替换，但即便如此，大多数用例的概念映射都很直接。仍然有过滤器（可以是`parallel`、`serial_out_of_order`和`serial_in_order`）。仍然有一个`max_number_of_live_tokens`参数，用于限制可以同时处理的项目总数。并且仍然有接口用于表达在项目流经管道时应用过滤器的线性顺序。但接口的语法已经改变。第2章和第11章提供了有关在当今TBB中使用这些接口的更多详细信息。

### 移除面向任务的优先级，改用任务域优先级

第11章描述了创建支持优先级的`task_arena`的接口。在oneTBB之前，TBB提供了两种设置优先级的接口：一种是针对入队任务逐个设置，另一种是通过`task_group_context`为任务组设置。随着TBB的发展，显式的`task_arena`对象成为隔离需要以不同方式约束的工作的抽象。在第11章中，我们描述了如何向`task_arena`添加硬件感知约束，以及如何在`task_arena`级别设置优先级。`task_arena`同时拥有`execute`和`enqueue`方法，是组织相关任务的自然场所。

无论旧代码使用的是入队任务还是`task_group_context`，优先级的迁移路径都是相同的。在这两种情况下，都可以创建一个具有所需优先级的显式`task_arena`，并在该特定域中执行工作。`task_arena`提供了一个`enqueue`函数来替代单个任务入队的场景。同时，可以将算法嵌套在`task_arena::execute`调用内部，以迁移那些曾使用`task_group_context`的场景。

让我们首先来看所谓的“即发即弃”任务。在旧版TBB中，这些任务是使用最低级任务接口入队的。在图12-5(a)中，定义了一个继承自`tbb::task`并重写虚函数`execute`的新类。然后在主循环中，使用最低级任务API将这些类型的任务入队。该函数的最后一个参数是优先级，例如`tbb::priority_low`、`tbb::priority_normal`或`tbb::priority_high`。

![](img/466505_2_En_12_Fig5_HTML.png)

该图片展示了两个代码片段，比较了使用英特尔线程构建模块（`TBB`）进行任务调度的旧接口和新接口。第一个片段标记为“旧接口”，使用 `tbb::task_scheduler_init` 和 `tbb::task::enqueue` 以低、正常、高优先级调度任务。第二个片段标记为“新接口”，使用 `tbb::info::default_concurrency` 和 `tbb::task_arena` 为低、正常、高优先级任务创建独立的域，然后使用这些域来入队任务。两个片段都定义了一个函数 `enqueueSeveralTasks` 来迭代创建和执行任务。

图 12-5

从旧的 `enqueue` 接口迁移到新的 `tbb::task_arena` 接口以入队单个任务。示例代码 `migration/migrate_priorities.cpp`

图 12-5(b) 展示了如何通过使用设置了优先级的 `task_arena` 对象将此模式迁移到 oneTBB。现在每个任务都被入队到不同的任务域中。

旧版本的 `TBB` 也支持将优先级作为 `task_group_context` 的一部分。可以为 `task_group_context` 对象设置优先级，然后该对象可以为与该算法相关的所有工作设置优先级。

一致地，当需要设置诸如优先级之类的约束时，oneTBB 改用 `task_arena` 对象。图 12-7 展示了如何使用 oneTBB 来表达图 12-6 中的示例。

![](img/466505_2_En_12_Fig7_HTML.png)

该图片展示了一个 `C++` 代码片段，演示了如何使用英特尔线程构建模块（`TBB`）以不同优先级进行并行执行。函数 `runParallelForWithHighPriority` 创建了两个线程 `t0` 和 `t1`。第一个线程使用具有正常优先级的 `normal_arena` 执行一个并行循环，打印“`N`”并休眠 10 毫秒。第二个线程使用具有高优先级的 `high_arena` 执行一个类似的循环，打印“`H`”。两个线程在执行前都等待 2 秒，最后汇合。

图 12-7

使用 oneTBB 通过 `task_arena` 设置优先级。示例代码 `migration/migrate_priorities.cpp`

![](img/466505_2_En_12_Fig6_HTML.png)

该图片展示了一个 `C++` 代码片段，演示了使用英特尔线程构建模块（`TBB`）以不同线程优先级进行并行执行。函数 `runParallelForWithHighPriority` 创建了两个线程 `t0` 和 `t1`。线程 `t0` 设置正常优先级，并在一个循环中打印“`N`”，循环间隔为 10 毫秒休眠。线程 `t1` 设置高优先级，并以相同的延迟打印“`H`”。两个线程在最后汇合，并打印一个换行符。该代码说明了在并发编程中管理任务优先级的方法。

图 12-6

一个使用 `task_group_context` 设置优先级的旧接口示例。示例代码 `migration/migrate_priorities.cpp`

### 移除最低级任务/调度器 API

oneTBB 中最大的变化之一可能是移除了作为公共接口的最低级任务 API。

重要的是要记住，TBB 旨在帮助我们最大化应用程序中的*线程可组合性*和可扩展性。我们希望应用程序能够正确且高效地运行，即使它是从多个代码片段组合而成，其中一些是我们自己编写的，另一些则不是。原始的接口暴露了低级的控制旋钮，这些旋钮后来被证明是不必要的、令人困惑且过度约束的。这种组合导致了非最优的代码，进而降低了扩展性，除非它们被修正。

TBB 中的新特性，如流图、`task_group` 和任务域，已经发展成能为应用程序提供合适的接口。将应用程序迁移到这些接口并淘汰原始接口已被证明是有益的。本章有助于我们在迁移代码时理解其中的细微之处。

如果你好奇的话，现在有一些新的低级调度器接口，它们纯粹是内部使用的，用于算法的内部实现。这些接口并不试图同时服务于 TBB 实现者和应用程序编写者。因此，它们甚至更不适合非专家使用，但它们为 TBB 专家实现者提供了更多的控制和灵活性。这些接口只寻求解决一个问题：TBB 本身的内部实现。事实证明，保持这种状态非常重要。同样，应用程序级接口现在可以专注于更好地服务于其目的。

虽然今天的 TBB 确实有助于我们最大限度地成功编写可扩展和可组合的代码，但未来将继续进行改进和补充。此外，如第 6 章所述，TBB 开发者继续完善 `task_group`，以简化更多用例的表达，并持续提升旧的低级任务接口的抽象层次。

### 从低级任务 API 迁移

线程构建模块（`TBB`）的低级任务 API 被认为复杂且容易出错，这是它从 `oneAPI` 线程构建模块（`oneTBB`）中被移除的主要原因。本指南有助于将使用低级任务 API 的场景从 `TBB` 迁移到 `oneTBB`（即现在的 `TBB`）。

#### 任务阻塞

在大多数使用场景中，生成少量独立的单个任务，可以用 `tbb::task_group` 或 `tbb::parallel_invoke` 来替代。

例如，在图 12-8(a) 中，使用了旧的 `TBB` 接口来创建和调度任务。`RootTask`、`ChildTask1` 和 `ChildTask2` 是用户提供的函数对象，它们继承自 `tbb::task` 并实现了其接口。生成 `ChildTask1` 和 `ChildTask2` 任务使它们（可能）彼此并行执行。然后，在这两个任务都完成后，执行 `RootTask`。

![](img/466505_2_En_12_Fig8_HTML.png)

该图片展示了两个代码片段，比较了 `C++` 中用于任务管理的旧接口和新接口。第一个片段标记为“旧接口”，定义了一个继承自 `tbb::task` 的类 `MyTask`，其中包含用于任务执行和阻塞的方法。它使用 `tbb::task::allocate_root` 和 `tbb::task::spawn` 进行任务分配和生成。第二个片段标记为“新接口”，使用 `tbb::task_group` 通过 lambda 函数运行任务，展示了一种更简洁的方法。两个片段演示了处理并行任务的不同方法。

图 12-8

从旧的 `task` 接口迁移到新的 `tbb::task_group` 接口以处理简单的阻塞任务。示例代码 `migration/migrate_task_blocking.cpp`

即使在这个最简单的例子中，我们也能看出旧的 task API 的底层程度。继承自 `tbb::task` 的类，如 `RootTask`、`ChildTask1` 和 `ChildTask2`，重写了虚函数 `execute`。然后用户需要使用 placement new，从诸如 `tbb::task::allocate_root()` 和 `root.allocate_child()` 这样的特殊函数获取空间来分配对象。使用 `allocate_child()` 等函数会以特殊方式初始化内存，以创建父子关系。即便如此，引用计数也需要显式地进行，如调用 `root.set_ref_count(3)` 所示。你可能会问：“为什么是 3？”因为开发者必须添加一个额外的引用计数，以确保根任务在调用 `wait_for_all`（它会隐式地递减引用计数）之前不会提前结束。这看起来一点也不容易出错，对吧？

相比之下，在图 12-8(b) 中，代码被重写为使用 `tbb::task_group`。代码更加简洁。它还支持 lambda 函数，并且不需要我们实现覆盖 `tbb::task* tbb::task::execute()` 虚方法的 `tbb::task` 接口。通过这种新方法，我们以 `C++` 标准的方式使用函数对象。

由于这个例子非常简单，还有一个更简单的解决方案，旧版 `TBB` 和较新的 `oneTBB` 都支持，那就是 `parallel_invoke`，如图 12-9 所示。

![](img/466505_2_En_12_Fig9_HTML.png)

代码片段演示了一个名为 `parallelInvoke` 的函数，它使用了英特尔线程构建模块（`TBB`）库。它利用 `tbb::parallel_invoke` 并发执行两个任务，每个任务都调用带有参数 `0.1` 和 `0.2` 的 `doWork` 函数。

图 12-9

使用 `parallel_invoke` 启动两个任务并等待。示例代码 `migration/migrate_task_blocking.cpp`

#### 从任务中添加更多工作

在旧版 `TBB` 中，`tbb::parallel_do` 算法通常用于工作总量未知且需要在并行算法执行期间动态添加工作的情况。在本章前面，我们描述了如何将 `tbb::parallel_do` 算法的使用迁移到 `tbb::parallel_for_each` 算法。然而，一些较旧的应用程序可能直接使用了最低级别的任务 API 来动态添加工作，如图 12-10、12-11 和 12-12 所示。

![](img/466505_2_En_12_Fig10_HTML.png)

## 基于旧 `task` 接口的前向替换示例

该图片展示了一个使用英特尔线程构建模块（TBB）进行并行前向替换的 C++ 代码片段。它定义了一个 512 的块大小，并使用 `BlockIndex` 类型。`parallelFwdSub` 函数接收向量 `x`、`a` 和 `b`，计算块的数量，并初始化一个引用计数向量。一个嵌套循环为块依赖关系设置引用计数。初始化了一个名为 `top_left` 的 `BlockIndex`。然后代码创建了一个 `RootTask` 和一个 `FwdSubTask`，设置引用计数，并使用 `tbb::task::spawn` 生成任务。根任务等待所有任务完成。

图 12-10

使用旧的 `task` 接口表达前向替换示例。示例代码 `migration/migrate_tasks_adding_work.cpp`

图 12-10 展示了创建一个根任务及其单个子任务的过程。我们将跳过底层任务 API 的细节，因为我们正在迁移离开它，但从高层次来看，根任务被用作一个顶层句柄，用于等待在图 12-11 中递归生成的任务。

图 12-11 展示了继承自 `tbb::task` 的类 `FwdSubTask`。这个类拥有私有成员变量，这些变量在图 12-12 中详细展示的 `execute` 函数中使用。旧的任务 API 要求开发者实现继承自 `tbb::task` 并重写 `execute` 方法的类。

在图 12-12 中 `execute` 函数的定义里，可能会添加一个左子任务和/或右子任务，并以根任务作为其父任务。使用 placement `new` 配合 `allocate_additional_child_of(root)` 来处理必要的引用计数，以确保根任务不会提前退出。新创建的子任务又可能向根任务添加更多的子任务。最终，叶子节点对 `FwdSubTask::execute` 的调用返回，而不再添加任何新的子任务。

![](img/466505_2_En_12_Fig11_HTML.png)

代码片段展示了一个 C++ 类定义 `FwdSubTask`，它继承自 `tbb::task`。构造函数初始化了几个参数，包括 `root`、`N`、`num_blocks` 以及向量 `x`、`a`、`b` 和 `ref_count`。`execute` 函数被重写，并附有一条引用图 12-12 的注释。私有成员包括 `my_root`、`my_index`、`my_N`、`my_num_blocks` 以及向量 `my_x`、`my_a`、`my_b` 和 `my_ref_count`。

图 12-11

实现旧 `task` 接口以表达前向替换示例的类。示例代码 `migration/migrate_tasks_adding_work.cpp`

在

![](img/466505_2_En_12_Fig12_HTML.png)

该图片展示了一个使用英特尔线程构建模块（TBB）库的 C++ 代码片段。代码定义了一个重写的 `execute` 函数。它包含在满足条件时向右和向下添加后继任务的逻辑，使用 `my_ref_count` 和 `my_num_blocks` 进行检查。`FwdSubTask` 被分配并生成为一个子任务。该函数返回 `nullptr`。代码中的注释指示了添加后继任务的位置。

图 12-12

实现`execute`函数，使旧的`task`接口能够表达前向替换示例。示例代码 `migration/migrate_tasks_adding_work.cpp`

迁移此示例的一种可能方法是使用`tbb::parallel_for_each`，正如从`tbb::parallel_do`迁移时在图 12-4 中所示的那样。但如果我们想采用更面向任务的方法，可以使用`task_group`，如图 12-13 和图 12-14 所示。

![](img/466505_2_En_12_Fig13_HTML.png)

该图片展示了一个名为`parallelFwdSubTaskGroup`的 C++函数代码片段。它初始化了一个大小为 512 的块大小，并使用定义为`size_t`对的`BlockIndex`类型。该函数将向量`x`、`a`和`b`作为参数。它根据`x`的大小和块大小计算块的数量。代码使用原子字符向量创建引用计数，在嵌套循环内初始化和更新值。定义了一个`task_group`，并使用一个调用`fwdSubTGBody`的 lambda 函数执行，传递了包括`tg`、`N`、`num_blocks`、`top_left`、`x`、`a`、`b`和`ref_count`在内的多个参数。任务组等待完成。

图 12-13

图 12-10 中的`parallelFwdSub`函数被重写，使用`task_group`代替`tbb::task`。`fwdSubTGBody`函数的实现如图 12-14 所示。示例代码 `migration/migrate_tasks_adding_work.cpp`。

在图 12-14 中，`task_group`对象`tg`的作用类似于图 12-10 中的`root`任务。所有递归添加的子任务都在同一个`task_group tg`中运行，就像所有子任务都作为额外的子任务添加到图 12-10 中的`root`任务一样。

![](img/466505_2_En_12_Fig14_HTML.png)

该图片展示了一个实现名为`fwdSubTGBody`函数的 C++代码片段。它使用线程构建块（TBB）库进行并行计算。该函数接受包括任务组、块数和向量在内的参数。它计算一个块，并在条件满足时，使用`tg.run()`执行任务，将后继任务添加到右侧或下方。代码中包含注释以提高清晰度，例如“// add successor to right if ready”和“// add successor below if ready”。

图 12-14

`fwdSubTGBody`函数实现了类似于图 12-12 中`execute`函数的逻辑。示例代码 `migration/migrate_tasks_adding_work.cpp`

### 任务回收

在旧版本的 TBB 中，你可以`回收`一个任务对象，以便它可以再次执行。这减少了任务分配的开销。不是分配一个新任务，而是更新当前任务对象的成员变量，然后像调度新任务一样调度该任务。在旧的 API 中有几种回收变体，这或许再次突显了旧 API 的低级和易出错特性。这些函数包括：`recycle_as_continuation`、`recycle_as_safe_continuation`、`recycle_as_child_of`和`recycle_to_reexecute`。它们的区别在于哪个任务将成为该任务的父任务，并且在`recycle_as_continuation`和`recycle_as_safe_continuation`的情况下，如何执行引用计数以防止过早执行。同样，我们不会在此详细讲解已移除 API 的细节。

图 12-15 展示了使用回收时，采用`tbb::task`的前向替换示例。如果右侧的后继任务（在`c+1`处）已就绪，则`recycle_as_c1`被设置为`true`。如果两个后继任务都已就绪，则下方的后继任务（在`r+1`处）被派生为一个新任务，当前任务被更新为右侧后继任务，即`my_index = {r+1, c}`。如果只有一个后继任务就绪，则不派生新任务，当前任务被回收为就绪的那个任务，即`my_index = {r+1, c}`或`my_index = {r, c+1}`。如果当前任务被更新，则调用`recycle_to_reexecute()`来告诉 TBB 调度器在任务返回后再次重新调度此任务。

![](img/466505_2_En_12_Fig15_HTML.png)

该图片展示了一个使用英特尔线程构建块（TBB）实现基于任务的并行执行的 C++代码片段。`execute`函数重写了一个任务，从`my_index`中定义变量`r`和`c`。它使用参数`my_N`、`r`、`c`、`my_x`、`my_a`、`my_b`调用`computeBlock`。代码检查条件以回收任务并在就绪时添加后继任务。它使用`recycle_as_c1`来确定任务回收。如果条件满足，则分配并派生一个新的`FwdSubTask`。代码以`return nullptr`结束。

图 12-15

一个修改后的`execute`函数，为前向替换示例回收任务。示例代码 `migration/migrate_recycling.cpp`

在当前版本的 oneTBB 中，我们可以在执行函数对象的`operator()`函数时修改其成员，然后将`*this`传递给`tbb::task_group::run()`以达到类似的效果。图 12-16 展示了图 12-13 中所示函数的一个略微修改的版本。在这个修改版本中，一个函数对象被传递给`task_group::run`，而不是一个 lambda 表达式。

![](img/466505_2_En_12_Fig16_HTML.png)

该图片展示了一个实现并行前向替换函数的 C++ 代码片段。它包括使用标准向量和原子操作来管理引用计数。代码定义了用于大小和块计算的变量，并使用嵌套循环来更新引用计数。创建了一个任务组来运行带有指定参数的前向替换函数。该代码利用线程构建块（TBB）库进行并行执行。

图 12-16

一个基于`task_group`的前向替换版本，它使用函数对象代替图 12-13 中使用的 lambda 表达式。示例代码 `migration/migrate_recycling.cpp`

图 12-17 和图 12-18 给出了 `FwdSubFunctor` 类的定义。与图 12-15 中调用 `recycle_to_reexecute` 不同，这里我们看到的是对 `tg.run(*this)` 的调用。在测试系统上运行时，无论使用旧版 API 还是当前 API，通过回收机制进行前向替换，我们都观察到执行时间大约减少了 2%。因此，在创建许多小任务时，回收函数对象可能会带来小幅性能提升，这与旧版 TBB 中回收任务带来的提升方式相同。

![](img/466505_2_En_12_Fig18_HTML.png)

该图片展示了一个 C++ 代码片段，定义了一个类中的函数 `operator()`。该函数使用了 `computeBlock`、`my_ref_count` 和 `my_tg.run` 等变量和函数。它包含条件语句，用于在满足特定条件时，通过布尔逻辑和引用计数将后继任务添加到右侧和下方。代码结构清晰，使用了嵌套的 if-else 语句和注释。

图 12-18

基于 `task_group` 的前向替换版本中的函数对象定义。示例代码 `migration/migrate_recycling.cpp`

![](img/466505_2_En_12_Fig17_HTML.png)

定义了一个名为 `FwdSubFunctor` 的 C++ 类的代码片段。该类包含公有和私有部分。公有部分包括一个构造函数，其参数包括 `task_group`、`int N`、`int num_blocks` 以及多个 `std::vector` 类型。它初始化了 `my_tg`、`my_index` 和 `my_ref_count` 等成员变量。该类还定义了一个 `void operator()` 函数，并附有一条引用“图 12-18”的注释。私有部分声明了 `my_tg`、`my_index`、`my_N` 和 `my_ref_count` 等成员变量。

图 12-17

类 `FwdSubFunctor`。`operator()()` 的定义见图 12-18。示例代码 `migration/migrate_recycling.cpp`。

## 调度器旁路

旧版 TBB 任务 API 使用的另一种技术是*调度器旁路*。`task::execute()` 方法返回一个指针。在本章前面展示的示例中，我们总是返回 `nullptr`，就像我们在图 12-11 中所做的那样。返回 `nullptr` 没有效果。但如果指针不为空，则调度器会将返回的任务作为当前线程要执行的下一个任务。与任务回收一样，这种技术有可能减少开销。任务回收减少了分配开销，而调度器旁路则可能通过短路 TBB 调度器中查找下一个任务的逻辑来减少调度开销。图 12-19 展示了一个使用调度器旁路来减少前向替换调度开销的示例。

![](img/466505_2_En_12_Fig19_HTML.png)

一段使用英特尔线程构建模块（TBB）实现任务执行函数的 C++ 代码片段。该函数 `execute` 重写了基类方法，并包含计算块和管理任务依赖关系的逻辑。它检查条件，如果就绪，则使用 `allocate_additional_child_of` 和 `FwdSubTask` 将后继任务添加到右侧或下方。代码处理了任务生成并返回一个 `bypass_task`。关键变量包括 `my_index`、`my_N`、`my_num_blocks`、`my_ref_count` 和 `bypass_task`。

图 12-19

一个修改后的 `execute` 函数，它使用旧的低级任务 API 为前向替换示例绕过任务。示例代码 `migration/migrate_bypass_tasks.cpp`

这种技术有一个对应的新方法，目前是 TBB 中的一项预览功能。预览功能尚未产品化，因此此功能可能会更改或完全删除。新方法依赖于延迟任务，这在第 6 章中有详细描述。我们不调用 `task_group::run`，而是调用 `task_group::defer` 来创建一个 `tbb::task_handle`。当由 `task_group::run` 调用启动的任务内部运行的函数对象返回一个 `tbb::task_handle` 时，返回的 `task_handle` 会立即由执行该函数对象的线程执行。`defer` 和 `run` 必须在同一个 `task_group` 对象上调用。

要启用此预览功能，我们必须在包含 TBB 头文件之前定义一个特定于该功能的宏，如图 12-20 的前两行所示。

![](img/466505_2_En_12_Figc_HTML.png)

该图片显示了一个包含预处理指令和包含语句的代码片段。指令是 `#define TBB_PREVIEW_TASK_GROUP_EXTENSIONS 1`，包含语句是 `#include <tbb/tbb.h>`。文本以等宽字体显示，这是编程代码的典型格式。

图 12-20 展示了使用调度器旁路和 `task_group` 的更新版 `task_group` 代码。

![](img/466505_2_En_12_Fig20_HTML.png)

一段使用英特尔线程构建模块（TBB）实现任务组扩展的 C++ 代码截图。该代码定义了一个函数 `fwdSubTGBody`，用于管理任务依赖关系和执行顺序。它包含条件语句，用于在任务就绪时使用 `tg.defer` 和 `tg.run` 方法添加后继任务。代码处理了矩阵状结构中的任务，检查向右侧和下方添加后继任务的条件。该函数返回一个 `deferred_task`。绿色注释解释了添加后继任务的逻辑。

图 12-20

一个修改后的 `execute` 函数，它使用延迟任务为前向替换示例绕过任务。示例代码 `migration/migrate_bypass_tasks.cpp`

与任务回收一样，无论使用哪种 API，使用旁路技术都能带来小幅性能提升。同样，在我们的测试系统上，性能提升约为 2%。

## 任务延续

旧版最低级 TBB 任务 API 中可用的另一个特性是延续。延续是指仅在另一个或多个任务完成后才被调度执行的任务。在 oneTBB 中，表达此类依赖关系的主要方式是通过流图 API 或手动进行引用计数，正如我们在本章的前向替换示例中一直所做的那样。

管理任务依赖关系

TBB 社区中的一些人表示有兴趣拥有一个 API，该 API 能重新引入一种更直接的方法来创建和管理任务依赖关系，并且相关工作正在进行中——请关注 oneTBB 社区的讨论，以了解此方面的更多进展。

## 同时使用 oneTBB 和 TBB

迁移到 oneTBB 可确保您获得最新功能和错误修复。因此，强烈建议进行迁移。不过，在同一个应用程序中，不同组件也可以同时使用 oneTBB 和 TBB 运行时库。

解释为何能在同一应用程序中同时使用这两个库，需要深入探讨实现细节，我们在此不做深入展开。但从更高层面来看，oneTBB 和 TBB 的开源实现都谨慎地使用了命名空间，以确保从共享库导出的符号具有唯一名称。当同时链接这两个库时，这些符号不会发生冲突。我们应用程序中针对 TBB 头文件编译的组件将使用 TBB 共享库导出的符号，而针对 oneTBB 头文件编译的组件则将使用 oneTBB 共享库导出的符号。

然而，正如第 10 章详细描述的那样，使用 TBB 的主要优势之一是其可组合性。当我们混合使用 TBB 和 oneTBB 时，结果会产生两个不同的全局线程池。这些池及其关联的任务竞技场将彼此不知晓，因此同时使用 TBB 和 oneTBB 可能导致过度订阅。即便如此，TBB 在设计上与其他运行时混合使用时仍能保持良好协作，因此过度订阅是有限的。默认情况下，每个库会创建 P-1 个工作线程，其中 P 是硬件线程数。因此，在具有 P 个核心的系统上，两个库组合将创建 `2*(P-1)` 个工作线程。

## 总结

在本章中，我们探讨了从原始 TBB 迁移到当今 TBB（oneTBB）的基本考虑因素和步骤。我们强调了与当代 C++ 标准（特别是 C++11 及更高版本）保持一致的重要性，并重点介绍了关键变化，包括采用标准原子接口以及移除诸如 `task_scheduler_init` 等过时的类。这些更新不仅增强了可用性，还确保开发者能够利用当今 TBB 和现代 C++ 提供的最新功能和安全改进。

我们共同随着现代 C++ 的发展而演进，并专注于充分利用并行计算。

[![知识共享许可协议](https://creativecommons.org/licenses/by-nc-nd/4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0)

**开放获取** 本章根据知识共享署名-非商业性使用-禁止演绎 4.0 国际许可协议（`creativecommons.org/licenses/by-nc-nd/4.0/`）进行许可，该协议允许在任何媒介或格式中进行任何非商业性使用、共享、分发和复制，前提是您给予原始作者和来源适当的署名，提供指向知识共享许可协议的链接，并指明您是否修改了许可材料。根据本许可协议，您无权分享基于本章或其部分内容改编的材料。

除非在材料的署名行中另有说明，否则本章中的图片或其他第三方材料均包含在本章的知识共享许可协议中。如果材料未包含在本章的知识共享许可协议中，并且您的预期使用未得到法定法规的许可或超出了许可范围，您将需要直接获得版权所有者的许可。


## A

索引 A 算法设计模式 斐波那契数列 泛型算法 并行算法模式 参见 模式 排序 阿姆达尔定律 关联容器 原子操作 比较并交换操作 竞争 构造 声明 伪共享 `fetch_and_triple` 基本操作 直方图计算 `memory_order_seq_cst` 迁移 互斥锁 管理/存储 互斥 读-修改-写 (`RMW`) 宽松 顺序语义模型 目光锐利的线程 线程执行 原子变量，并发级别

## B

基本线性代数子程序 (`BLAS`) `BLAS` 参见 基本线性代数子程序 (`BLAS`) 内置锁 `对比` 无可见锁

## C

`C++` 编程 分配器 `C++11` 标准 `C++17` 标准 `C++20` 和 `C++23` 标准 `C++26` 标准 `cache_aligned_allocator` 模板 演示 异常处理 执行策略 内存分配/释放 迁移 对齐 异常 表达式 迁移 `_atomics` 现代化 `new/delete` 操作符 并行性/并发性 提议的特性 代理库 `scalable_allocator` 模板 任务/高级算法 `tbb_allocator` 模板 抛出/不抛出版本 缓存无关算法 `affinity_partitioner` 对象 `blocked_range2d` 实现 缓存行 定义 高性能计算 (`HPC`) 矩阵转置 并行实现 随机工作窃取 串行实现 `static_partitioner` 遍历模式 `C` 函数 粗粒度锁 竞争 临界区 数据结构 试衣间 图像直方图计算 互斥锁 互斥 `my_mutex` 并行编程新手 `release()` 成员函数 重用选项 `tbb.h` 文件 整个直方图向量 可组合性 并发组合 全局线程池/竞技场 竞技场 默认 进程 关键特性 比例仲裁器 场景 工作线程 理想与非理想转换 互操作性 加速器卸载 `C++` 特性 `CPU` 线程模型 基于进程的并行性 串行执行 总结 线程层 向量化 嵌套组合 串行组合 简单/复杂应用 软件构造 `SYCL` 标准 第三方库 工作窃取模型 压缩数据 `对比` 未压缩数据 并发组合 并发容器 分配器参数 内置锁 `对比` 无可见锁 冲突 比较 `concurrent_hash_map` `concurrent_vector` 元素 增长过程 `parallel_for` 共享向量 `std::vector` 销毁性能 哈希函数 哈希映射 内部结构 迭代器 映射和集合 动机 队列 `A-B-A` 问题 边界/优先级 边界大小 调试代码 先进先出队列 基本方法 迭代器 优先级队列 推送操作 常规/有界/优先级 大小 空方法 思考算法 `try_push` 方法 `STL` 容器 `STL` 接口 桶方法 擦除方法 并行缩放 不安全方法 无序关联 并发容器 数据结构 参见 数据结构 偶尔修改 并行数据访问

## D

数据流图 异步 `composite_node` 依赖图 封装 建立顺序 表达应用 `MergeNode` 类 消息传递 多功能节点 `offload_node` 流水线阶段 `reserve_wait()` 串行序列 `SYCL` 队列 `3D` 立体图像 令牌传递方案 `while` 循环 数据并行性 数据结构 关联容器 哈希函数 映射 `对比` 集合 多重映射/多重集合版本 有序 `对比` 无序 向量 依赖图 `addEdges` 函数 `continue_node` 对象 前向替换 实现

## E

`enumerable_thread_specific` (`ETS`) `combinable<T>` 对象 `combine_each()` 函数 直方图计算 `parallel_for` 并行直方图计算 归约 `ETS` 参见 `enumerable_thread_specific` (`ETS`) 异常处理 `C++` 基础 `catch()` 函数 错误码方法 实现 缺乏 性能调优 源代码 `TGC` 执行

## F

伪共享 `alignas()` 方法 原子操作 编译 细粒度锁 直方图向量 `jemalloc` 和 `tcmalloc` 填充 并行编程方法 归约技术 可扩展内存 斐波那契算法 基本情况 `parallel_invoke` 任务 递归实现 序列 `task_group` 参见 `task_group` 类 先进先出 参见 先进先出 (`FIFO`) 细粒度锁 列队/死锁 竞争 死锁 可锁定对象 过度订阅 就绪状态队列 伪共享 直方图向量 图像直方图计算 互斥锁 真共享 先进先出 (`FIFO`) 流图接口 类/函数 `const` 引用 急切执行模型 边 `flow_graph.h` 图执行 图对象 关键成员函数 消息类型 嵌套并行性 节点 缓冲节点 控制流节点 流图 四节点图 功能节点 输入端口/输出端口 连接节点 节点级优先级 优先级 签名 类型 输出执行 重叠 图构造 `sequencer_node` 流式传输 流式消息 任务调度 耗时 另请参见 数据流图 功能并行性 前向替换 并行实现 串行实现 `serialQuicksort` 强扩展 任务并行性 弱扩展

## G

泛型算法 泛型并行算法

## H

处理异常 参见 异常处理 硬件事务内存 (`HTM`) 高性能计算 (`HPC`) `HPC` 参见 高性能计算 (`HPC`) `HTM` 参见 硬件事务内存 (`HTM`) 超线程 (`HT`)

## I

独立任务模式 二叉树 阻塞版本 依赖关系 设计模式 浮点运算 前向替换 迭代 矩阵 `parallel_for` 算法 `parallel_for_each` 函数 `parallel_invoke` `primes.cpp` 串行实现 树元素 用户提供的函数 工作堆

## J, K

`Java` 编程

## L

笔记本电脑系统 `Linux` `Linux` 服务器系统 `llalloc`

## M

数学内核库 (`MKL`) 内存分配 规模 参见 可扩展内存分配 消息传递接口 (`MPI`) 迁移 竞技场 执行约束 入队接口 即发即弃任务 `oneTBB` 代码 优先级 `task_group_context` 对象 `C++` 标准委员会 类别 延续 依赖关系 接口 最低级任务 API 低级任务 阻塞任务 `execute` 方法 `fwdSubTGBody` 函数 `parallel_do` 算法 `parallel_for_each` `parallelFwdSub` 函数 `oneapi` 命名空间 `parallel_do` 流水线 回收 任务 前向替换 函数 函数对象定义 `FwdSubFunctor` 类 `operator()` 函数 `task_group` 版本 调度器 绕过 任务导向优先级 `task_scheduler_init` 类 `tbb` 命名空间 线程绑定过滤器 `MKL` 参见 数学内核库 (`MKL`) `MPI` 参见 消息传递接口 (`MPI`) 多分辨率

## N

嵌套组合 不可组合模型

## O

面向对象编程 (`OOP`) `oneAPI` 线程构建模块 (`oneTBB`) `56` 核超线程处理器 `Hello`, 源代码 可移植并行性 `oneTBB` 参见 `oneAPI` 线程构建模块 (`oneTBB`) `OOP` 参见 面向对象编程 (`OOP`)

## P, Q

并行延续机 (`PCM`) 并行循环/流水线 并行编程设计模式 独立任务 模型 模式 线程管理/同步 并行标准模板库 (`PSTL`) 并行 `对比` 并发执行 模式 算法 结构 并发性 设计模式 分治算法 基于事件的协调 处理 嵌套并行性 独立任务 参见 独立任务模式 并行编程 进程 流水线 递归算法 归约/映射归约 强扩展/弱扩展 线程管理/同步 `PCM` 参见 并行延续机 (`PCM`) 性能调优 `affinity_partitioner` 竞技场 构造函数 `execute` 和 `enqueue` `printArrival` 函数 优先级参数 `task_arena` 类 `waitUntil` 函数 `auto_partitioner` 广泛类别 缓存无关 参见 缓存无关算法 计算资源 应用级属性 竞技场 假设 异常处理 特性 `global_control` 对象 `max_allowed_parallelism` 线程池 `thread_stack_size` 约束 核心类型 硬件感知任务 信息 命名空间/task_arean `NUMA` 系统 每核线程 数据缓存 性能 确定性 粒度/局部性 控制资源分配 数据局部性 特性 经验法则 `simple_partitioner` 并行性 分区器类型 流水线过滤器 平衡流水线 执行模式 不平衡流水线 微基准 模式/令牌 线程亲和性 比例分割构造函数 范围/分区器 `simple_partitioner` 分割构造函数 `static_partitioner` `task_scheduler_observer` 测试机器 流水线并行性 流水线模式 代码 算法 数据处理 `filter_mode` 参数 `getCaseString()` `make_filter` 函数 输出文件 `parallel_pipeline` 算法 `serial_in_order` 模式 串行/并行过滤器 排序 `3D` 立体图像 类型/函数 指针 私有化 代理方法 动态内存 函数 `Linux` 例程 运行和计时代码 测试程序 `Windows` `PSTL` 参见 并行标准模板库 (`PSTL`)

## R

`RAII` 参见 资源获取即初始化 (`RAII`) 归约/扫描模式 结合操作 结合性/交换性 `blocked_range` 最终扫描模式 浮点类型 视线问题 `parallel_deterministic_reduce` 函数 `parallel_reduce` `parallel_scan` 算法 矩形积分法 `func/reduction` 函数 归约技术 `combinable<T>` 对象 `combine_each()` `enumerable_thread_specific` 高级算法 直方图计算 并行编程 真/伪共享 宽松顺序语义 资源获取即初始化 (`RAII`)

## S

安全并行实现 原子变量 基本操作 互斥操作 宽松顺序语义 目光锐利的线程 线程执行 粗粒度锁 细粒度锁 可扩展内存分配 `C++` 参见 `C++` 编程 缓存数据 能力 `C` 函数 编译 伪共享 大页面 定义 页面 `scalable_allocation_command` 函数 `scalable_allocation_mode` 函数 系统/内核 `TBBMALLOC_CLEAN_ALL_BUFFERS` `TBBMALLOC_CLEAN_THREAD_BUFFERS` `TBBMALLOC_SET_SOFT_HEAP_LIMIT` `TBBMALLOC_USE_HUGE_PAGES` 非线程分配器 填充 并行编程 池化 进程 代理库 真共享 可扩展内存分配，智能指针 串行组合 同步多线程 (`SMT`) `SMT` 参见 同步多线程 (`SMT`) 软件流水线 标准模板自适应并行库 (`STAPL`) 标准模板库 (`STL`) 不安全方法 `STAPL` 参见 标准模板自适应并行库 (`STAPL`) 流式消息 方法 控制任务/内存增长 `function_node` `input_node` `limiter_node` 令牌传递方案 `STL` 参见 标准模板库 (`STL`) 同步 原子操作 概念 `enumerable_thread_specific` 类 直方图计算 灰度图像 互斥 顺序代码 顺序实现 传统方法 互斥属性 `queueing_mutex` 递归 可扩展/公平互斥锁 `speculative_spin_mutex` `tbb::spin_mutex` `upgrade_to_writer()` 成员函数 互斥 非功能指标 回顾 选项 归约 归约技术 安全并行 参见 安全并行实现 可扩展线程本地存储 不安全并行实现 图像直方图计算 增量 并行实现 顺序实现 共享直方图向量 共享变量/可变状态 `tbb::parallel_for`

## T

任务取消 默认实现 外部/内部因素 手动实现 并行算法 `TGC` 参见 任务组上下文 (`TGC`) `task_group` 类 延迟任务 依赖关系 前向替换 低级方法 并行斐波那契代码 递归算法 恢复任务 `run()` 和 `wait()` 类 生成任务 挂起函数 任务图控制 线程安全 用户提供的函数 任务组上下文 (`TGC`) 替代实现 默认分配 流图 假设代码 手动实现 嵌套算法 并行算法 `ParallelSearch()` 函数 表示 `task_group` 类 树 `TBB` 参见 线程构建模块 (`TBB`) `TCM` 参见 线程可组合性管理器 (`TCM`) `TGC` 参见 任务组上下文 (`TGC`) 线程可组合性管理器 (`TCM`) 线程构建模块 (`TBB`) 算法 参见 算法 阿姆达尔定律 `bird C++` 参见 `C++` 编程 `Chare` 内核 可组合性 参见 可组合性 并发 参见 并发容器 数据流图 `ECMA` 规范 特性 流图 参见 流图接口 `fork-join` 层 `gamma` 输出 `Hello` 高级执行接口 历史 有影响力的库 灵感 接口 `Java` 库 关键特性 语言库 消息驱动并行性 `oneAPI` 参见 `oneAPI` 线程构建模块 (`oneTBB`) 开源项目 外层 `for` 循环 并行执行 `parallel_for` `pi` (十六进制) 指针 `pragma` 项目 编程革命 可组合性 在 `Intel` 内部 同步 可扩展内存分配器 串行实现 `SIMD` 并行性 `STL` 概念 `STL` 函数 任务级编程 线程池 `transform` 算法 转换后的项目 线程层 线程本地存储 (`TLS`) `TLS` 参见 线程本地存储 (`TLS`) 树状分解

## U

无序关联容器，擦除方法

## V

向量化

## W, X, Y, Z

弱扩展 `Windows` 工作窃取模型 实际实现 算法实现 缓存无关算法 内/外循环 本地双端队列 循环模式 主线程加入 每线程数据结构 伪代码 调度器 绕过策略
