# 11. C++ 快速入门

如果你已经了解 C 编程语言并且对 C++ 略知一二，你可以通过阅读本章快速提升 C++ 生产力。这不是一本 C++ 教程，而是一份旨在消除使用标准模板库（STL）恐惧感的快速入门指南。那些对历史和理论缺乏耐心的人会喜欢这种直接上手开始的方法。当你看到 STL 在简单易懂的示例中被使用时，恐惧和厌恶感就会烟消云散。

## C++ 标准

在 1990 年代，我会避免用 C++ 开发开源项目，因为旧项目一年后就会编译失败，出现各种编译器之前没有产生的新警告和错误。然而，你可以依赖 C 语言编译器，因为它很稳定，规则也不会不断变化。C 语言是标准化的。

如今，随着 C++ 11 标准的出现以及 GNU 对其的支持，你处于一个绝佳的位置，可以从中受益于其固有的生产力。Raspbian Linux 在较新的 GCC-4.7 编译器中支持 C++ 11（但你可能需要安装它）。

要检查已安装编译器的版本，请使用以下命令：
```
$ g++ --version
g++ (Debian 4.6.3-14+rpi1) 4.6.3
Copyright (C) 2011 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

你至少需要 4.7 版本才能获得 C++ 11 支持（在此之前，只有有限的 `c++0x` 支持，但这还不够好）。如有必要，请使用以下命令安装 4.7 版本（或更新版本）：
```
# sudo apt-get install g++-4.7
```

本书提供的 `Makefile.incl` 文件中有以下两行（参见 `CXX` 和 `CXXSTD` 定义）：
```
$ head Makefile.incl
######################################################################
#  librpi2/Makefile.incl
######################################################################
TOPDIR := $(dir $(CURDIR)/$(word $(words $(MAKEFILE_LIST)),$(MAKEFILE_LIST)))
CXX         = $(shell ls /usr/bin/g++-*|tail -1)
CXXSTD  ?= c++11
PREFIX  ?= /usr/local
```

以 `CXX =` 开头的行通常会发现在你的 Raspbian Linux 系统上安装的最新版本的 `g++`。如果这失败了，请将该行替换为你想要使用的编译器的硬编码引用。例如，要强制使用 `g++-4.7`，你可以使用 `CXX = /usr/bin/g++-4.7`。

比 `g++-4.7` 更旧的编译器不支持 `-std=c++11` 选项，而本书需要这个选项。

## 从 C 到 C++

当你从 C 语言转向 C++ 时，有几件事会发生变化。其中一个微妙的变化是 C 语言的 `struct` 现在与所有其他类型位于同一个命名空间中。考虑以下 C 语言示例（一个名为 `t.c` 的程序）：
```c
#include <stdio.h>

int
main(int argc,char **argv) {
    struct my_struct {
        int id;
    };
    typedef struct my_struct my_struct;
    struct my_struct a;
    my_struct b;
    a.id = 0;
    b.id = 1;
    return 0;
}
```

这个 C 程序可以正常编译和执行。请注意，`struct my_struct` 与类型名称 `my_struct` 是不同的（尽管它们最终使用相同的定义）。

当我们进入 C++ 领域时，同样的代码无法编译。如果我将程序文件 `t.c` 重命名为 `t.cpp` 并对其进行 C++ 编译，我会得到以下错误：
```
t.cpp:9:12: error: using typedef-name 'my_struct' after 'struct'
t.cpp:8:30: error: 'my_struct' has a previous declaration here
```

这告诉我们，当编译器看到 `typedef` 行时，类型 `my_struct` 已经被定义了。这证实了结构体名称和 `typedef` 名称位于同一个命名空间中。

为什么这很重要？这意味着你不再需要在代码中声明 `struct my_struct` 来创建它的新实例（即，你可以省略关键字 `struct`）。你可以像使用任何其他类型一样直接使用结构体名称。一旦结构体被定义，你可以这样声明它的一个实例：
```
my_struct s;
```

按照惯例，我经常在结构体名称前加上 `s_` 前缀，以更清楚地表明我正在使用一个结构体名称。
```cpp
struct s_advertiser {
     int id;
     ...
};
```

这个约定在使结构体类型名称与其实例区分开来时也很有用。例如：
```
s_advertiser& advertiser = ...
```

这清楚地表明，名为 `advertiser`（实例）的 `struct s_advertiser`（类型）是对右侧某个东西的引用。我们稍后会讨论 C++ 引用。

## 类与结构体

许多 C++ 程序员发现的另一个微妙之处在于，除了成员可见性之外，结构体和类类型在功能上是完全相同的。因此，结构体也可以像 C++ 类一样拥有构造函数、析构函数和方法。它们之间唯一的区别是，除非使用关键字 `private` 或 `protected` 进行修饰，否则结构体的所有成员默认都是公有的。相比之下，除非另有指定，类定义中的所有成员默认都是私有的。

## 标准模板库

使用 STL 可以节省大量的编程工作量。同时，STL 利用了经过充分测试的代码，避免了代价高昂的调试：无需再手动构建查找表、调试内存泄漏等问题。

如果你尚未使用过它，请了解一下网站 `cplusplus.com`。扔掉你那本过时的 STL 书籍，在编码时用浏览器打开这个网站。图 11-1 展示了该网站的主页。

![A978-1-4842-1739-9_11_Fig1_HTML.jpg](img/A978-1-4842-1739-9_11_Fig1_HTML.jpg)

图 11-1. `cplusplus.com` 主页

那里最重要的资源是左上角显示的“参考”部分。点击“参考”链接可展开其选项。图 11-2 展示了“参考”部分展开后的样子。

![A978-1-4842-1739-9_11_Fig2_HTML.jpg](img/A978-1-4842-1739-9_11_Fig2_HTML.jpg)

图 11-2. C++ 参考部分

在“参考”标题下，你会找到其他标题。主要关注领域如下：

*   容器
*   输入/输出
*   多线程
*   其他

如果你展开“容器”区域，会看到列出的容器。最需要了解的几个重要容器如下：

*   `<deque>`
*   `<list>`
*   `<map>`
*   `<queue>`
*   `<set>`
*   `<stack>`
*   `<unordered_map>`
*   `<unordered_set>`
*   `<vector>`

这些容器可以在日常应用中使用，而不会造成严重的思维负担。

## 容器 `std::vector`

`vector` 是最容易上手的容器。想想你平时使用普通数组时遇到的所有问题：

*   我应该把它设多大？
*   最大尺寸是多少？
*   我需要调整它的大小吗？
*   我该在哪里跟踪它的动态大小（如果可以调整大小的话）？
*   使用完后，我是否记得释放动态存储？

当你使用 `std::vector` 容器时，所有这些问题都迎刃而解。`std::vector` 是一个类，它封装了一个数组，并管理其内存空间和大小。

要使用 `vector` 来保存 `int` 类型的数组，只需包含头文件并声明它即可。成员的类型在 C++ 模板尖括号中指定。
```cpp
#include <vector>
...
std::vector<int> myvec;
```

首次构造时，`vector` `myvec` 是空的。

要向该 `vector` 添加一个 `int` 值，请使用 `push_back` 方法：
```cpp
myvec.push_back(99);
```

# STL 容器使用基础

这会在内部调整保存值的数组大小，使其足以容纳一个额外的值，并将该值添加到末尾。这个内部数组的实际大小最初可能是 8，但对象 `myvec` 知道其当前大小为 1。如果你继续添加值，当你添加第九个值时，该对象可能会在内部将其容量翻倍至 16，以便为未来的增长预留空间。这是一个你无需关心的细节。

要访问 `myvec` 的第一个值，你可以使用通常的下标语法：

```cpp
int first_value = myvec[0];
```

`std::vector` 的妙处在于，你无需担心分配内存或添加更多值时调整数组大小。当对象 `myvec` 超出作用域时，得益于内置的对象析构函数，与 `myvec` 关联的存储空间会被自动释放。不再有内存泄漏！

一旦你有了一个 vector，你通常需要遍历它；也就是说，像访问数组一样访问每个元素。对于 vector，实际上有两种方法可以做到这一点。第一种方法与 C 语言的方式几乎相同，即使用下标。主要思路是从 `myvec.size()` 获取 vector 的当前大小：

```cpp
for ( size_t x=0; x<myvec.size(); ++x ) {
    printf("myvec[%d] = %d\n",x,myvec[x]);
}
```

由此可以看出，`std::vector` 对象是多么自然地替代了数组。由于模板参数允许你指定其他数据类型，你可以声明其他类型的 vector，包括 `struct` 和 `class`。我们还没有介绍字符串，但用 C++ 创建字符串数组的方法是：

```cpp
std::vector<std::string> mystrvec;
```

我们稍后会介绍字符串，以便现在能专注于容器。

有时，你需要访问底层的数组，以便将其传递给 C 语言函数。这可以通过使用 `myvec.data()` 方法来实现。假设你的 C 语言函数使用以下函数原型：

```c
extern void my_c_func(int *int_array,unsigned count);
```

可以通过以下方式将 `myvec` 内部数组的内容传递给该函数：

```cpp
my_c_func(myvec.data(),myvec.size());
```

`data()` 方法确保 `std::vector` 内部的数组是连续的，并返回其起始地址。我们还向该函数提供了 `myvec.size()`，以便函数知道数组的实际长度。

然而，需要注意的是，如果你向 vector 中添加或删除成员，内部数组可能会被重新分配。因此，如果对 vector 对象进行了更改，你必须通过再次调用 `data()` 方法来重新获取实际的数组地址。

## STL 迭代器

遍历向量的第二种方法是使用迭代器。这有时会让人望而却步，但请耐心听我说。它们不仅易于理解，而且使用起来也很简单。我们还会看到，C++ 11 标准使它们比以往更容易使用。

如果你的容器是 `std::vector<int>`，那么迭代器类型就是 `std::vector<int>::iterator`。换句话说，它与容器声明相同，只是在末尾附加了 `::iterator`。到目前为止，这还不算太糟，但语法有些冗长。

从概念上讲，你可以将迭代器想象成某种复杂的指针。它们确实指向某个东西（或指向“末尾”）。它们在您的平台（您的情况是 Raspbian Linux）上实际是如何实现的，可以忽略不计。将它们当作概念上的指针来使用即可。

所有容器都有以下方法来提供迭代器值：

- `container.begin()`
- `container.end()`

`begin()` 方法返回一个指向容器中第一个条目（如果有的话）的迭代器。`end()` 方法返回一个标记容器末尾的迭代器表示。如果容器为空，则 `begin()` 返回与 `end()` 相同的值。

现在让我们看看 `myvec` 的冗长 C++ 迭代器循环：

```cpp
for ( std::vector<int>::iterator it = myvec.begin(); it != myvec.end(); ++it ) {
    printf("myvec[] = %d\n",*it);
}
```

迭代器 `it` 首先在 `for` 循环中用值 `myvec.begin()` 初始化。只要迭代器 `it` 不等于迭代器 `myvec.end()`，循环就会继续。在 for 循环的底部，迭代器 `it` 会递增（`++it`），使其指向容器中的下一个元素。

在 for 循环内部，通过在迭代器名称前加星号（`*it`）来访问向量条目，就像它是一个指针一样。迭代器的对象方法 `operator*()` 用于实现这一点，但我们不必纠结于它的机制。只需享受知道迭代器 `it` 可以像指针一样使用的乐趣即可。现在让我们看看编写相同循环的更简单方法。

随着 C++ 中 `auto` 关键字的重新利用，迭代器变得方便多了。现在你可以像这样编写向量迭代循环：

```cpp
for ( auto it = myvec.begin(); it != myvec.end(); ++it ) {
    printf("myvec[] = %d\n",*it);
}
```

哇！这样看起来是不是更舒服了？

`auto` 关键字使编译器能够根据右侧的值推断出它应该是什么类型。因为 `myvec.begin()` 将返回数据类型 `std::vector<int>::iterator`，所以变量 `it` 的类型将由编译器自动声明以匹配。`auto` 关键字现在确实名副其实地实现了自动化。

C++ 11 还支持一种用于容器的新的 `for` 语句语法，但这目前并不重要。

## Container::operator[ ]

尽管 `std::vector` 允许你使用下标符号直接访问成员，但在某些情况下，你必须小心地将下标保持在其当前范围内。`std::vector` 的有效下标范围是：

```cpp
0 <= x < std::vector<type>::size()
```

访问此范围之外的下标是未定义的行为，可能导致程序中止。

对于某些容器，如 `map` 和 `set`，你需要注意，如果你使用一个尚不存在的值进行下标操作，则会创建一个新条目。我们将在介绍它们时讨论这一点。

## Container::at( )

许多容器，如 `std::vector`，都有一个 `at()` 方法（请查阅 cplusplus.com）。对于像 `std::vector` 这样的容器，它会进行边界检查。对于 `map` 和 `set` 容器，它会检查以确保参数（键值）存在于容器中。如果键不存在（或超出范围），则会抛出异常。

异常可能代价高昂。为了避免它们，你可以使用 `find()` 方法来测试 `map` 的键是否存在。我们稍后也会讨论这一点。

## 有序映射与无序映射

映射可能是 STL 中最有用的容器，但首先我们必须回答这个问题：我该使用无序映射还是有序映射？

无序映射更新和搜索速度更快（因此 CPU 开销更少）。然而，缺点是当你遍历该映射的成员时，它们不会以任何你可依赖的顺序呈现。如果你需要成员具有顺序，则必须在映射之外应用排序（或使用有序映射）。

另一方面，有序映射在插入值时需要更多的 CPU 工作，搜索时间也更长，但它们可以按顺序遍历。

因此，可以使用以下两种通用的映射类型：

- `#include <unordered_map>` 使用 `std::unordered_map<key_type,data_type>` 声明
- `#include <map>` 使用 `std::map<key_type,data_type>` 声明

与 `std::vector` 不同，映射有一对值：

- 一个 `key_type` 类型的键值
- 一个 `data_type` 类型的数据值

假设 STL 类型 `std::string` 保存一个字符串值，我们可以声明一个以 GPIO 编号（`int` 类型）为键，以描述作为其值（`std::string`）的映射：

```cpp
#include <unordered_map>
...
std::unordered_map<int,std::string> my_map;
```

与向量类似，我们可以使用下标来访问或查找映射中的条目：

```cpp
std::string desc = my_map[4]; // 返回 "GPCLK0"
```

通常，如果我们不想意外创建条目，必须小心。如果条目不存在，可以使用 `at()` 方法抛出异常：

```cpp
try {
    std::string desc = my_map.at(4);
} catch (const std::out_of_range& oor) {
    ...
}
```

尽管我们使用了 `int` 类型的 `key_type`，但也可以使用其他类型，如 `std::string`。

我们也可以使用迭代器进行查找。`find` 方法返回一个迭代器：

```cpp
auto it = my_map.find(4);
if ( it != my_map.end() ) {
    printf("gpio %d = '%s'\n",
        it->first, it->second);
}
```

# 容器深入：映射、集合与双端队列

## 迭代器与条目访问

当使用 `find()` 方法时，它返回一个指向映射中条目的迭代器（如果存在）。如果条目不存在，则返回一个与 `my_map.end()` 匹配的迭代器。

你还应该注意到此示例中的其他内容。`printf()` 语句中使用的值是：

*   `it->first`，它引用键。
*   `it->second`，它引用值。与向量不同，映射是一个包含对的容器。然而，只有对中的第一个元素（键）是可搜索的。因为映射的迭代器返回一个对，我们必须选择该对的第一个或第二个元素。此映射中的值是 `std::string` 类型。因此，使用 `it->second.c_str()` 将 `std::string` 转换为 C 字符串以在 `printf` 中使用（稍后会详细介绍）。

## 初始化列表

映射通常用于查找表。C++ 11 标准提供了 `initializer_list` 支持，使得初始化这些表变得容易。以下是 `librpi2` 中 `gpio.cpp` 代码的摘录：

```cpp
std::unordered_map<int,std::string> gpio_alt0 = {
    { 0, "SDA0" }, { 1, "SCL0" }, { 2, "SDA1" }, { 3, "SCL1" },
    { 4, "GPCLK0" }, { 5, "GPCLK1" }, { 6, "GPCLK2" },
    { 7, "SPI0_CE1_N" }, { 8, "SPI0_CE0_N" }, { 9, "SPI0_MISO" },
    { 10, "SPI0_MOSI" }, { 11, "SPI0_SCLK" }, { 12, "PWM0" },
    { 13, "PWM1" }, { 14, "TXD0" }, { 15, "RXD0" },
    { 16, "(reserved)" }, { 17, "(reserved)" }, { 18, "PCM_CLK" },
    { 19, "PCM_FS" }, { 20, "PCM_DIN" }, { 21, "PCM_DOUT" },
    { 22, "(reserved)" }, { 23, "(reserved)" }, { 24, "(reserved)" },
    { 25, "(reserved)" }, { 26, "(reserved)" }, { 27, "(reserved)" },
    { 28, "SDA0" }, { 29, "SCL0" }, { 30, "(reserved)" },
    { 31, "(reserved)" }
};
```

每对值初始化每个映射条目的键和值。这难道不方便吗？

## 遍历映射

遍历映射与遍历向量一样简单。使用之前的 `gpio_alt0` 映射，我们可以这样遍历：

```cpp
for ( auto it = gpio_alt0.begin(); it != gpio_alt0.end(); ++it )
    printf("gpio %d = ’%s’\n",it->first,it->second.c_str());
```

这里唯一的新内容是，你必须使用 `it->first` 或 `it->second` 来访问相关键值对中的键或值。

## 映射 vs. 集合

集合与映射类似，区别在于集合仅由键值组成。假设你有一个 Web 服务器，想要屏蔽某些列入黑名单的 IP 地址的服务。在这种情况下，你不需要将数据值与 IP 地址关联，只关心该条目是否在列表中。为此，我们可以定义一个集合：

```cpp
std::unordered_set<uint32_t> blacklisted_ipv4;
```

这里我们没有选择有序集合 `std::set<uint32_t>`，因为我们从不关心按顺序遍历映射。与 `std::unordered_map` 一样，`std::unordered_set` 效率更高。

要向黑名单集合中添加一个新地址，只需使用 `insert()` 方法：

```cpp
blacklisted_ipv4.insert(bad_ip);
```

如果该条目已存在于集合中，则不会造成任何影响。如果不存在，则会创建并注册该条目。

要测试一个地址是否已被列入黑名单，我们使用迭代器查找：

```cpp
auto it = blacklisted_ipv4.find(incoming_ipv4);
if ( it != blacklisted_ipv4.end() ) {
    // 此 IP 已被列入黑名单..
}
```

## 容器 std::deque

`std::deque`（发音为“deck”）是一个双端队列。你可以在前端或后端压入元素，也可以从前端或后端弹出元素。这是一个动态大小的容器，会根据需要在两端扩展或收缩。其功能在某些方面与 `std::vector` 类似，但显然随着元素的增长和收缩，其内部实现会变得有些复杂。

可以使用 `push_back()` 将新元素添加到后端（类似于 `std::vector`）。要将元素添加到前端，则使用 `push_front()`。

关于此容器（以及 `std::stack`）的一个可能让你感到反直觉的地方是，在使用 `pop_front()` 或 `pop_back()` 弹出值之前，需要先使用 `front()` 或 `back()` 方法复制该值。以下代码说明了这种情况：

```cpp
std::deque<int> queue;
queue.push_back(98);
// ...
int back_val = queue.back(); // 获取 98
queue.pop_back(); // 从后端弹出 98
```

`back_val` 的值通过使用 `back()` 方法被赋值为 98。下一行使用 `pop_back()` 将该值从队列中移除。这可能需要一点时间来适应。

`std::stack<type>` 的工作方式类似，区别在于你需要使用 `top()` 方法来访问栈顶的值，然后再使用 `pop()` 将其弹出。

## 安全迭代器

在构建大型应用程序时，安全是第一要务。Bug 耗费时间，而时间就是金钱。为了提升安全性，STL 还提供了常量迭代器。

当你计划遍历容器但不修改它时，请使用常量迭代器。也许你只想对映射中的某些内容求和：

```cpp
std::unordered_map<int,s_client> clients_map;
double total_outstanding = 0.00;
for ( auto it = clients_map.begin(); it != clients_map.end(); ++it ) {
    s_client& client = it->second;
    total += client.owing;
}
```

此示例循环中的代码很简单，但在实际的生产代码中，循环的顶部和底部之间可能包含几个大段代码。为了确保映射成员不被修改，请改用常量迭代器：

```cpp
std::unordered_map<int,s_client> clients_map;
double total_outstanding = 0.00;
for ( auto it = clients_map.cbegin(); it != clients_map.cend(); ++it ) {
    const s_client& client = it->second;
    total += client.owing;
}
```

要获取 `const` 迭代器，请使用 `cbegin()` 和 `cend()` 方法。为避免编译错误，请确保在引用声明中也应用了 `const`（例如这里的 `client`）。这里使用 `auto` 隐藏了实际发生的情况，但 `cbegin()` 方法返回的是：

```cpp
std::unordered_map<int,s_client>::const_iterator
```

如果对 `client` 的引用没有使用 `const` 关键字声明，编译器会将那条语句标记为错误（否则它暗示你可以修改它所引用的映射条目）。如果循环的任何部分试图通过引用 `client` 或通过 `iterator->second` 引用来修改映射条目，那么现在也会被编译器标记出来。通过这种方式，你可以安全地防止映射发生意外修改。

## 容器嵌套容器

尽管简单的映射表已经很好用，但有时你需要更复杂的映射。例如，假设你有一个数字集成电路的内存数据库。对于 CD 系列，你可能有一个数据集合，其值如表 11-1 所示。

**表 11-1. 数据集合中的值**

| 部件编号 | 描述 |
| --- | --- |
| 4000 | 双 3 输入或非门 + 1 非门 |
| 4001 | 四 2 输入或非门 |
| 4002 | 双 4 输入或非门 |
| 4006 | 18 级移位寄存器 |
| 4007 | 双互补对 + 1 非门 |
| 4008 | 4 位二进制全加器 |

# 数字集成电路映射

| 部件编号 | 描述 |
| :--- | :--- |
| 4009 | 六反相缓冲器（已由 4049 替代） |
| 4010 | 六同相缓冲器（已由 4050 替代） |

一个简单的（有序）映射可以使用以下声明：

`std::map<std::string,std::string> ic_map;`

但现在你想添加 7400 系列的部件，其形式如表 11-2 所示。

**表 11-2：待添加的额外值**

| 部件编号 | 描述 | 数据手册 |
| :--- | :--- | :--- |
| 7400 | 四 2 输入与非门 | HC/HCT |
| 7401 | 四 2 输入集电极开路输出与非门 |  |
| 7402 | 四 2 输入或非门 | HC/HCT |
| 7403 | 四 2 输入集电极开路输出与非门 |  |

这些部件既有原始系列（74XX），也有“HC”和“HCT”系列（本例中）。如果 CMOS 系列可以归入“CD”类别，我们该如何组织映射以按系列区分这些部件呢？我们可以使用 `std::map` 作为值类型：

`std::map< std::string, std::map<std::string,std::string> > ic_map;`

**警告**

这里有一个细微的问题需要注意。在此声明中，空白字符可能很重要，以避免混淆编译器。考虑一下没有额外空白字符的相同声明：

`std::map<std::string,std::map<std::string,std::string>> ic_map;`

这个声明中除了 `ic_map` 标记前的 `>>` 运算符外，一切正常。有些编译器会因此出错，而另一些则能正确处理。最好通过使用空格来避免这个问题。

第一个模板参数将用于访问器件系列。用于系列的键如下：

*   “CD” 用于 4000 系列
*   “74XX” 用于原始 7400 系列
*   “HC” 用于 74HCXX 系列
*   “HCT” 用于 74HCTXX 系列

第二个模板参数将是值的类型，在本例中是另一个映射。这个内部映射将按器件类型及其描述作为值来组织。让我们看一个使用示例（目前，请接受这样一个事实：在许多期望 `std::string` 的地方，可以使用 C 字符串常量）。

要将一个值插入到这个多层映射中，最简单的方法是执行以下操作：

`ic_map["CD"]["4010"] = "六同相缓冲器（已由 4050 替代）";`

第一个下标操作会自动创建内部映射（如果键值 `"CD"` 对应的映射不存在）。如果映射已存在，则返回其引用，并可以再次进行下标操作（允许我们向现有映射添加内容）。此操作可以分解为两个步骤：

`std::map<std::string,std::string>& inner_map = ic_map["CD"];`

然后，这个 `inner_map` 引用可以访问部件的条目：

`inner_map["4010"] = "六同相缓冲器（已由 4050 替代）";`

有时在你的代码中，最好像上面那样拆分这些操作。使用中间引用可以避免对类别进行不必要的重复查找。让我们修改示例数据库，使值变为一个结构体：

```cpp
struct s_part_info {
    std::string desc;
    bool        obsolete;
};

std::map<std::string, std::map<std::string,s_part_info> > ic_map;

std::map<std::string,s_part_info>& series_ref = ic_map["CD"];
s_part_info& part = series_ref["4010"]; // 访问部件条目
part.desc = "六同相缓冲器（已由 4050 替代）";
part.obsolete = true;
```

访问部件条目（`part`）后，无需进一步的映射查找即可更新数据结构。另一方面，以下是一个反面示例：

```cpp
ic_map["CD"]["4010"].desc = "六同相缓冲器（已由 4050 替代）";
ic_map["CD"]["4010"].obsolete = true;
```

这段代码易于阅读且确实能工作，但如果编译器未能优化此代码，你将进行四次映射查找。这比实际需要的多了一倍。

本节演示了 `std::map` 容器如何容纳其他 `std::map` 容器。你可以使用相同的原理在容器内混合搭配其他容器类型。例如，你可以在 `std::map` 内部声明一个 `std::unordered_set`。

这并不是组织容器的唯一方法。如果你需要使用一个结构体作为键值，你可以为许多容器声明一个 `key_compare`“谓词”。这是一种高级技术，留给感兴趣的读者作为练习。

## C++ 字符串

在 `cplusplus.com` 网站上，你可以在 `<string>` 下的“其他”类别中找到关于 STL 字符串的参考资料。刚开始使用 `std::string` 时，请将这份资料放在手边。最终，你只会在有特殊需求时才会去查阅它。

起初，你可能会有一些先入为主的观念，例如：

*   每当需要 `std::string` 时，我都必须提供一个 `std::string` 对象。
*   当我需要访问一个兼容 C 的字符串时，我必须将 `std::string` 对象的值转换为 C 字符串值。

这两点基本上是正确的，但 C++ STL 会为你执行一些自动转换。例如，为什么下面的代码是有效的？

`std::string my_str = "Hello World";`

这是因为 `std::string` 有一个专门的构造函数，可以将你的 C 字符串常量作为输入。在字符串对象 `my_str` 构造完成后，`my_str` 将持有那个“Hello World”常量的 `std::string` 版本。这非常方便。它甚至对函数参数也有效：

```cpp
void myfunc(std::string arg_one);
...
myfunc("This works!");
```

这段代码可以正常编译和执行，因为 C 字符串被输入到 `arg_one` 的构造函数中，并自动转换为 `std::string`。

那么，如何从 `std::string` 对象中获取 C 字符串值呢？考虑这个 `printf` 示例：

```cpp
void myfunc(std::string arg_one) {
    printf("arg_one=’%s’\n",arg_one.c_str());
}
```

通过使用 `std::string` 的方法 `c_str()`，我们能够从 `std::string` 对象中获取一个有效的 C 字符串指针。

这在 CPU 和内存方面开销大吗？不大，因为 `std::string` 对象的内部组织方式使其字符串副本能够以普通 C 字符串可接受的形式保存。当调用 `arg_one.c_str()` 时，它只需要返回一个指向 C 字符串缓冲区的内部指针。

如果你需要进一步证明这一点，可以尝试这个实验（我将我的文件命名为 `t.cpp`）：

```cpp
#include <stdio.h>
#include <string>
int main(int argc,char **argv) {
    const std::string hello = "Hello World";
    printf("hello=’%s’\n",hello.c_str());
    return 0;
}
```

创建源文件 `t.cpp` 后，编译并运行它：

```
$ g++ -Wall t.cpp
$ ./a.out
hello=’Hello World’
$
```

这证明了什么？

`std::string hello` 被声明为 `const`，这意味着在它构造完成后，绝不能以任何方式修改它。当调用 `hello.c_str()` 时，不会产生编译器错误（方法 `c_str()` 被声明为不修改对象数据（`const`））。程序执行表明这是可行的。

仅凭这两个概念，你就可以在程序中使用 `std::string` 做很多事情。然而，`std::string` 的功能远不止于此。例如，你可以方便地追加字符串：

```cpp
std::string hello = "Hello";
hello += " World!";
```

`cplusplus.com` 网站还为你描述了许多其他可用的特性。尽管 `std::string` 没有列在网站的容器类别中，但它确实像容器一样可以被迭代（可以将其视为字符的容器）。这意味着其他方法如 `size()` 也是可用的，就像容器一样。

使用 `std::string` 的一大优势是你永远不必担心字符串的最大长度（不像字符数组那样必须预先指定大小）。其缺点在于它涉及动态内存分配，会导致调用 `malloc(3)`。在应用程序的性能关键部分，你可能希望避免使用它。

## 字符串流

# std::stringstream 与预定义编译器宏

我一直避免讨论 C++ 的 I/O，因为这本身就需要单独一章来讲解。对于许多程序来说，从生产力的角度来看，较旧的 C 语言工具效果最好。`printf()` 的格式字符串 `"%7.3f"` 用于打印一个保留三位小数、填充到 7 列宽的浮点数值，其编码（和阅读）的便利性远超完成相同任务所需的多个 C++ 方法调用。尽管有这种偏见，但有一个 C++ 对象你应该熟悉：`std::stringstream`。

## 使用 std::stringstream

`std::stringstream` 对象提供了一种格式化便利，可以增强甚至替换代码中的 `snprintf()` 调用。它的一大优势是你永远不必受限于预定的缓冲区大小（就像使用 `snprintf()` 那样）。

考虑一个代码片段，其中包含：
*   一个目录变量（类型为 `char[] array` 或 `std::string`），名为 `dir_name`。
*   一个子目录名称（类型为 `char[] array` 或 `std::string`），名为 `subdir`。
*   年、月、日，类型为 `int`，分别命名为 `year`、`month` 和 `day`。

当前的任务是为日志文件构建一个路径名。使用 `std::stringstream`，这很容易实现：

```cpp
std::string log_pathname;
{
    std::stringstream ss;
    ss << dir_name << '/' << subdir << '/'
       << year << '-' << month << '-' << day << ".log";
    log_pathname = ss.str();
}
```

在这个代码片段中，我们在一个代码块内执行路径名构建。一旦 `log_pathname` 在该块的最后一行被保存，这个代码块将丢弃对象 `ss`。这段代码的美妙之处在于你无需预先分配任何最大尺寸的缓冲区。

请注意，方法 `str()` 将字符串流转换为一个可被赋值的 `std::string`。也可以将 `std::stringstream` 转换为 C 字符串，以便在 `printf` 中使用：

```cpp
printf("The log_pathname='%s'\n", ss.str().c_str());
```

这个示例将对象 `ss` 转换为一个 `std::string`，然后可以调用其方法 `c_str()` 来返回一个 C 字符串，供 `printf()` 调用使用。链式调用方法有时可以提供一些强大的捷径。

## 预定义编译器宏

宏对于需要可移植的代码非常有用。但是如何知道有哪些宏名称可用呢？使用一些编译器选项，你可以让它们为你列出。下面的示例列出了与关键字“ARM”相关的宏。[1] 使用 `grep -i` 允许我们在忽略大小写的情况下进行过滤。

```bash
$ /usr/bin/g++-4.7 -dM -E -x c++ /dev/null | grep -i ARM
#define __ARMEL__ 1
#define __ARM_FEATURE_UNALIGNED 1
#define __ARM_PCS_VFP 1
#define __ARM_ARCH_6__ 1
#define __arm__ 1
#define __ARM_EABI__ 1
#define __ARM_FEATURE_DSP 1
```

去掉命令中的 `grep` 部分即可获得完整的宏列表。例如，知道存在宏 `__arm__`，你就可以使用如下预处理语句，有条件地编译特定于 ARM 架构的代码：

```cpp
#ifdef __arm__
   // 执行一些 ARM 特定的操作
#endif
```

## 总结

至此，你应该对如何应用 STL 容器有了大致的了解。我们已经涵盖了入门所需的主要基础知识。其余细节可以在 cplusplus.com 网站上阅读。在那里你可以发现其他方法，比如 `clear()`，它可以清空容器中的所有值。