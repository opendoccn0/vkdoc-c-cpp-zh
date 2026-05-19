<!--

![](img/979-8-8688-0774-9_CoverFigure.jpg)

ISBN 979-8-8688-0773-2 电子书 ISBN 979-8-8688-0774-9 [`doi.org/10.1007/979-8-8688-0774-9`](https://doi.org/10.1007/979-8-8688-0774-9) © Daniel Kusswurm 2024 本作品受版权保护。所有权利均独家授权给出版商，无论涉及材料的全部或部分，具体包括翻译、重印、插图复用、朗诵、广播、微缩胶片复制或任何其他物理形式的复制，以及信息存储与检索的传输、电子改编、计算机软件，或现在已知或未来开发的类似或不同方法。本出版物中使用通用描述性名称、注册商标名称、商标、服务标志等，即使未作明确声明，也不意味着这些名称不受相关保护性法律和法规的约束，因此可自由通用。出版商、作者和编辑假定本书中的建议和信息在出版之日是真实准确的。出版商、作者或编辑均不对本书所含材料或可能存在的任何错误或遗漏提供明示或暗示的保证。出版商对已出版地图和机构归属中的管辖权主张保持中立。

本 Apress 印记由注册公司 APress Media, LLC（Springer Nature 的一部分）出版。

注册公司地址为：1 New York Plaza, New York, NY 10004, U.S.A.
-->

# 序言

## 实用的 C++ STL 定义

C++标准模板库（STL）是一个包含类、算法和实用函数的多功能集合，使软件开发人员能够创建高性能的优质代码，而无需重新发明轮子。软件开发人员几乎不可能在不显式或隐式使用 STL 资源的情况下编写任何有意义的 C++代码，因为它构成了现代 C++编程的基础。试想，即使是初学 C++的程序员，在编写第一个“hello, world”程序时，通常也会使用基本的 STL 特性（例如，`std::cout << "hello, world\n";` 或 `std::println("hello, world");`）。

有趣的是，尽管 STL 被广泛使用，但 ISO C++23 标准文档并未明确提及 STL 这个缩写词。它使用的是“C++标准库”这一短语。然而，互联网上对 STL 的搜索很常见，许多经验丰富的 C++程序员也通俗地使用 STL。本书也使用 STL 这个缩写词。

学习如何有效利用 STL 的功能，对于 C++新手和专家来说通常都是一项艰巨的任务。STL 本身是一个庞大的、主要由 C++模板代码组成的集合，缺乏精确的定义和起点。同样重要的是要记住，一本书完全解释每一个 STL 组件和使用方法是完全不可能的。本书强调实用的 C++ STL 编程。这意味着它教你如何使用其最重要的类、算法和实用函数。诚然，什么构成 STL 最重要的功能是相当主观的。然而，我选择的特定 STL 主题和源代码示例旨在加速对 STL 的整体理解，并激励进一步学习。

在接下来的章节中，我将 STL 的功能划分为以下一般类别：

*   容器、迭代器和算法

*   字符串和格式化 I/O

*   通用实用程序

*   数值编程

*   并发

我应该指出，这些类别有些随意，不一定与 ISO C++23 标准文档中发布的任何类别或分组相匹配。它们仅被用作介绍你将在本书中学到的一些 STL 主题的工具。

## 容器、迭代器和算法

STL 最重要的组成部分也许是其容器、迭代器和算法的集合。STL 容器是一种保存对象（或元素）的数据结构。STL 容器对象的示例包括以下内容：

*   序列容器

*   关联容器

*   无序关联容器

*   容器适配器

序列容器组包括数组（`std::array`）、向量（`std::vector`）、双端队列（`std::deque`）和列表（`std::list`、`std::forward_list`）。序列容器中元素的排序由程序员负责。

关联容器的示例包括集合（`std::set`、`std::multiset`）和映射（`std::map`、`std::multimap`）。关联容器与序列容器的不同之处在于，它们所保存的对象是使用键值和关系运算符来组织的。

无序关联容器类似于关联容器，但没有底层的排序方案。无序容器的示例包括无序集合（`std::unordered_set`、`std::unordered_multiset`）和无序映射（`std::unordered_map`、`std::unordered_multimap`）。

容器适配器类利用另一个 STL 类（通常是序列容器）的功能来实现通用的编程结构。容器适配器类包括栈（`std::stack`）和队列（`std::queue`、`std::priority_queue`）。

现代 C++程序广泛使用迭代器来访问或操作容器的元素。从概念上讲，迭代器是指针的泛化。迭代器和指针之间的主要区别在于，前者以一种独立于容器底层数据结构的统一方式促进元素访问。STL 定义了多种迭代器类型，其具体功能因容器而异。

STL 最大的组成部分无疑是其广泛的预定义算法集合。STL 算法的示例包括容器计数（`std::count()`、`std::count_if()`）、排序（`std::sort()`）、搜索（`std::binary_search()`、`std::contains()`、`std::find()`）、修改（`std::merge()`、`std::reverse()`、`std::replace()`）和变换（`std::for_each()`、`std::transform()`）。大多数 STL 算法的默认行为可以通过程序员定义的 lambda 表达式来覆盖。本书有相当一部分内容致力于解释 STL 算法，包括经过时间考验的 C++11/14/17 形式以及 C++20/23 中新的范围变体。




## 字符串与格式化输入/输出

与许多其他编程语言不同，文本字符串并非 C++ 的内置数据类型。相反，C++ 程序（隐式地）使用 STL 模板类 `std::basic_string` 来创建和操作字符串对象。模板 `std::basic_string` 的参数之一是字符类型。支持的字符类型包括 `char`、`wchar_t`、`char8_t`、`char16_t` 和 `char32_t`。`char` 和 `char8_t`（C++20）类型的主要区别在于，后者保证是无符号的，而 `char` 类型的符号由实现定义。为简化字符串声明，STL 为前述字符类型定义了几个别名，包括 `std::string`、`std::wstring`、`std::u8string`、`std::u16string` 和 `std::u32string`。

C++ 程序也可以使用模板类 `std::basic_string_view`，它引用一个连续的常量字符序列。模板类 `std::basic_string_view` 支持与模板类 `std::basic_string` 相同的字符类型。C++ 程序通常使用别名 `std::string_view`、`std::wstring_view`、`std::u8string_view`、`std::u16string_view` 和 `std::u32string_view` 来操作 `std::basic_string_view` 的实例。

C++ 定义了一个全面的模板类层次结构，用于执行格式化输入和输出。该类层次结构支持使用文件流或字符串流进行读写操作。用于格式化文件 I/O 的流类包括 `std::ifstream`、`std::ofstream` 和 `std::fstream`；对于字符串流，相应的类是 `std::istringstream`、`std::ostringstream` 和 `std::stringstream`。

在 C++20 之前，大多数程序使用 `operator<<` 和 `operator>>` 的重载，以及一组略显混乱的流状态标志和操纵器来执行格式化 I/O 操作。C++20 规范定义了一个新的格式化库。这个新库的函数（例如 `std::format()`、`std::format_to()`、`std::vformat()`、`std::vformat_to()` 等）使用了模仿 Python 的格式规范字符串。用户定义的类也可以为格式化输出创建自定义函数和说明符。C++23 增加了 `std::println()` 和其他函数，用于直接向 `std::cout` 或其他输出流对象进行格式化输出。

## 通用工具

C++ 规范定义了许多通用工具类和函数，其中许多被其他 STL 类使用。C++ 程序可以使用 `std::pair` 或 `std::tuple` 来分组一组异构元素。前者维护两个元素，而后者支持任意数量的元素。C++ 函数也可以使用 `std::pair` 和 `std::tuple` 向调用者返回多个值。

STL 类 `std::variant` 的实例持有多个不同类型的值，但一次只能持有一个。该类通常用作 C 风格联合体的类型安全替代品。类 `std::optional` 持有一个可选值，该值可能存在也可能不存在。例如，如果函数检测到错误条件，它可以返回一个“空”的 `std::optional` 值；如果成功，则返回另一个类型的实际值。类 `std::any` 是单个值的类型安全容器，而类 `std::expected` 将两个值——一个期望类型和一个错误类型——组合成一个实体。

现代 C++ 编程不鼓励在程序执行期间显式使用 `new` 和 `delete` 运算符来动态分配和释放内存。相反，强烈建议程序使用智能指针类，例如 `std::unique_ptr` 或 `std::shared_ptr`。类 `std::unique_ptr` 是一个对象，它通过指针管理另一个对象，并保持对该对象的唯一所有权。`std::shared_ptr` 的实例类似于 `std::unique_ptr`，但可以共享托管对象的所有权。智能指针执行自动对象删除，与手动使用 `new` 和 `delete` 相比，这显著降低了内存泄漏的风险。

STL 包含一个用于时间和日期操作的 chrono 库（命名空间 `std::chrono`）。该库中包含各种时钟对象——`std::chrono::system_clock`（挂钟时间）、`std::chrono::steady_clock`（流逝时间）、`std::chrono::high_resolution_clock`（高精度流逝时间）——它们以 `std::chrono::timepoint` 对象的形式提供时间值。从 C++20 开始，程序可以使用新的日历类来执行年月日计算和时区转换。

文件系统库（`std::filesystem`）定义了有用的模板，程序可以使用这些模板执行典型的文件系统操作，包括文件和目录的创建、复制、搜索、状态查询等。该库中包含的类包括 `std::filesystem::path`、`std::filesystem::directory_entry` 和 `std::filesystem::directory_iterator`。该库还包含便捷的辅助函数，有助于执行不太常见但仍然重要的文件系统操作，包括符号链接操作和文件系统查询。

## 数值编程

STL 包含各种简化数值编程的模板类。例如，程序不再需要定义诸如 π 和 *e* 之类的通用数学常量。它可以使用在命名空间 `std::numbers` 中定义的常量表达式模板（例如 `std::numbers::pi_v` 和 `std::numbers::e_v`）。STL 还包含了用于使用复数执行算术运算的类 `std::complex`。程序可以使用 `std::valarray` 创建数值数组。类 `std::valarray` 还提供了常见数学函数的重载（例如 `std::log()`、`std::sin()`、`std::sqrt()` 等）。类 `std::slice` 有助于使用类 `std::valarray` 执行矩阵运算。

另一个有用的 STL 数值编程能力是支持生成（伪）随机数的类。程序通常结合使用随机数引擎和随机数分布来生成随机数序列。随机数引擎的例子包括 `std::linear_congruential_engine` 和 `std::mersenne_twister_engine`。由于随机数生成的基础数学很复杂，STL 提供了几个预配置的随机数引擎，包括 `std::minstd_rand` 和 `std::mt19937`。随机数分布包括均匀分布（`std::uniform_int_distribution`、`std::uniform_real_distribution`）、泊松分布（`std::poisson_distribution`、`std::exponential_distribution`）和正态分布（`std::normal_distribution` 和 `std::lognormal_distribution`）。均匀分布常用于游戏应用中模拟掷骰子、发牌等。其他分布类型则便于创建合成数据集以测试数值算法。



## 并发

本节要介绍的最后一个 STL 分组是并发。你在后续章节中将要学习的许多 STL 容器算法都支持一个执行策略参数。该参数指定了算法允许使用的并行化方法。执行策略提供了一种直接的技术，只要遵守某些约束条件，就能让算法更好地利用现代处理器的并行处理能力。

程序可以使用线程支持类（`std::thread`、`std::this_thread`、`std::jthread`、`std::stop_token`、`std::stop_source`）来管理线程执行。对于资源同步，STL 包含了互斥量（`std::mutex`、`std::timed_mutex` 等）、互斥量管理（`std::lock_guard`、`std::unique_lock` 等）、信号量（`std::counting_semaphore`、`std::binary_semaphore`）以及条件变量（`std::condition_variable`、`std::condition_variable_any` 等）。

并行算法通常需要确保对关键变量的访问是原子性的（即，操作的执行方式使其不会被对同一变量的另一个原子操作中断）。STL 包含了众多原子模板类和函数（例如 `std::atomic`、`std::atomic_load`、`std::atomic_store` 等），它们简化了这类操作。

应用程序可以利用 STL 的 future 类（`std::promise`、`std::future`、`std::async` 等）来执行异步线程执行。该分组还包含几个辅助类（例如 `std::future_category`、`std::future_error` 和 `std::future_errc`），用于处理来自异步线程的返回值或异常。

## 总结

如前所述，STL 是现代 C++ 编程的基础。几乎不可能编写任何有意义的 C++ 程序而不使用其某些组件。在接下来的章节中，你将学习如何成功运用本绪论中介绍的 STL 类和算法。

引言

现代 C++ 编程最引人注目的方面或许并非语言本身富有表现力的语法和语义，而是标准模板库（STL）。STL 是一个庞大且通用的模板类和算法集合。如果使用得当，STL 能够促进并简化高质量性能软件的开发。然而，对于许多 C++ 程序员（无论是初学者还是资深人士）来说，学习如何有效利用 STL 的编程结构往往令人望而生畏。

*《实用 C++ STL 编程》* 是一本指导性教材，教你如何成功应用 STL 的类、算法和其他编程结构。它涵盖了广泛的 STL 主题，包括来自 C++20 和 C++23 标准的许多新元素。在继续之前，有必要指出，一本书要完全解释每一个 STL 组件是极不现实的。本书侧重于*实用*的 C++ STL 编程。这意味着它教你如何正确应用我认为是 STL 中最重要、最有价值的类和算法。本书涵盖的具体主题及其大量的源代码示例旨在加速对 STL 的整体理解，并激发进一步的学习。

*《实用 C++ STL 编程》* 的目标读者是专业的 C++ 程序员、学生或任何有兴趣进一步了解 STL 的人。为了从本书中获得最大收益，你应该对 C++11 或更高版本有基本的了解，包括命名空间、类（构造函数、析构函数、运算符、继承等）、函数重载、lambda 表达式、异常和模板。如果之前使用过“源代码”部分提到的至少一种 C++ 编译器，也会有所帮助。

## 内容概览

本书的主要目标是教你 C++ STL 编程以及如何最好地利用其组件。以下是你可以期待学习内容的简要概述。

**C++ 回顾** – 第 1 章回顾了基本的 C++ 编程主题，包括类、迭代器、字符串、模板和 lambda 表达式。它还解释了 C++20 新的三路比较运算符。

**格式化 I/O** – 第 2 章讨论了使用流进行格式化 I/O。它还详细说明了如何正确使用 C++20/23 的新字符串格式化功能，包括 `std::format()` 和 `std::println()`。

**序列容器** – 第 3 章考察了序列容器 `std::array` 和 `std::vector`。前者是 C 风格数组的现代替代品，而后者无疑是最重要的 STL 容器。第 4 章涵盖了其他序列容器，包括 `std::deque`、`std::list` 和 `std::forward_list`。本章还更详细地解释了迭代器以及 C++20 的新迭代器概念。

**通用工具库** – 第 5 章回顾了 STL 通用工具库中的主要类，包括 `std::pair` 和 `std::tuple`。它还解释了如何最好地使用其他工具类，包括 `std::variant`、`std::optional`、`std::any` 和 `std::expected`。

**智能指针** – 现代 C++ 不鼓励使用原始指针。相反，如第 6 章所述，鼓励程序员在程序中使用智能指针。

**关联容器** – 第 7 章探讨了关联容器，包括 `std::set`、`std::multiset`、`std::map` 和 `std::multimap`。

**无序关联容器** – 第 8 章解释了如何使用无序关联容器 `std::unordered_set`、`std::unordered_multiset`、`std::unordered_map` 和 `std::unordered_multimap`。本章还包括哈希函数及其与无序关联容器联系的入门介绍。

**容器适配器** – 许多程序需要简单的栈和队列来执行特定的处理。第 9 章概述了容器适配器类 `std::stack`、`std::queue` 和 `std::priority_queue`。

**算法** – 第 10 至 13 章阐述了众多 STL 算法的用法。这些章节中的讨论和源代码示例涵盖了 C++11 中早已确立的算法以及 C++20/23 中新的范围变体。

**范围** – 第 14 和 15 章详细解释了 C++20 的范围和视图，它们可用于简化执行流水线处理的算法编码。这些章节还解释了范围适配器、投影和范围工厂。

**时间库** – STL 的时间库包含简化日期/时间计算的类。第 16 章涵盖了该库中的主要类和算法，包括时钟类、时间点、时长以及日期/时间格式化。

**文件系统** – 第 17 章描述了重要的文件系统类，包括 `std::filesystem::path`、`std::filesystem::recursive_directory_iterator` 和 `std::filesystem::directory_entry`。它还解释了如何使用 STL 的目录和文件创建、复制和删除算法。



**数值处理** – 第 18 章和第 19 章重点介绍 STL 的数值处理功能，包括复数和随机数生成器/分布。这两章还解释了如何使用 `std::valarray` 和 `std::slice` 类，这些类可用于实现利用数值数组或矩阵执行计算的算法。

**并发** – 第 20 章和第 21 章探讨了 STL 并发支持库中的基本特性。这些章节描述了有助于开发多线程应用程序的类和算法。涵盖的主题包括 STL 算法执行策略、线程类、原子操作、互斥量和信号量、条件变量以及 promise/future 类。

## 源代码

本书中发布的源代码可在 GitHub 上的 [`https://github.com/Apress/Practical-CPP-STL-Programming`](https://github.com/Apress/Practical-CPP-STL-Programming) 获取。附录 A 包含有关源代码的更多信息，包括下载和设置说明。

注意

源代码的唯一目的是阐明与本书内容直接相关的编程主题。对于健壮的错误处理、安全风险、数值稳定性、舍入误差或病态函数等基本软件工程问题，本书仅给予最低限度的关注。如果您决定在自己的程序中使用任何源代码，您有责任处理这些问题。

*Practical C++ STL Programming* 的源代码是使用 Windows 11 和 Visual Studio 2022 开发的。源代码示例也在运行 Ubuntu（GCC 和 Clang）和 macOS（GCC）的计算机上进行了测试，如附录 A 所述。

## 其他资源

附录 B 列出了几个对新手和经验丰富的程序员都有用的 C++ 和 STL 资源。其中有两个资源值得特别提及。第一个是 ISO C++23 规范草案（或最终版）。该文档的主要受众是创建 C++ 编译器及配套开发工具的程序员。对于仅仅使用 C++ 的开发者来说，ISO C++23 规范文档可能是一份内容晦涩难懂的艰难读物。然而，对于那些渴望成为世界级 C++ 程序员的人来说，熟悉 ISO C++ 规范文档是一项值得的努力，因为它是规定 C++ 必需行为，以及（或许更重要的）未定义或未指定行为的最终仲裁者。

第二个值得注意的资源是网站 cppreference.com ([`https://en.cppreference.com/w/`](https://en.cppreference.com/w/))。该网站包含关于 STL 类和算法的不可或缺（且备受赞赏）的内容，包括全面的描述、模板参数、类数据成员以及成员/非成员函数。它还详细介绍了 ISO 标准 C++11 到 C++23 的特定语言和库特性。

致谢

没有专业幕后团队的奉献、专业知识和创造力，写书和出版是不可能的。本书也不例外。我要感谢 Apress 才华横溢的编辑团队，包括 Melissa Duffy、Sowmya Thodur、James Markham 和 Gryffin Winkler。我还要感谢 Apress 的全体制作人员的热情和辛勤工作。

衷心感谢 Sri Manikanta Palakollu 的技术审阅和建设性反馈。特别感谢 Ed Kusswurm 对每一章的系统性审查和明智的建议。对于书中任何遗留的不足之处，我承担全部责任。

感谢我的专业同事们的支持。最后，我要感谢我的父节点 Armin（安息）和 Mary，以及兄弟节点 Mary、Tom、Ed 和 John，感谢他们在本书写作期间给予的鼓励。

关于作者 关于技术审阅者

