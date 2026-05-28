# 4. 序列容器 – 第二部分

本章涵盖其他序列容器，包括：

*   如何使用 `std::deque`
*   如何使用 `std::list`
*   如何使用 `std::forward_list`
*   迭代器

本章的源代码示例和相关解释侧重于序列容器类 `std::deque`、`std::list` 和 `std::forward_list` 的典型用法。你还将了解更多关于迭代器及其各种类别的知识。

## 使用 std::deque

`std::deque`（双端队列）是一种类似向量的序列容器，针对两端插入和删除操作进行了优化。程序常使用 `std::deque` 来实现需要后进先出（LIFO）或先进先出（FIFO）处理的算法。图 4-1 展示了 `std::deque` 的逻辑结构。与 `std::vector` 不同，`std::deque` 的元素并非连续存储在单个内存块中，而是存储在多个内存块中，这有助于实现更快的双端插入和删除。这种方案的缺点是内存占用更高，并且与 `std::vector` 相比，通过索引引用（例如 `operator[]` 和 `at()`）访问元素的速度稍慢。

![](img/620057_1_En_4_Fig1_HTML.jpg)
图 4-1 `std::deque` 的逻辑结构

源代码示例 `Ch04_01` 演示了如何使用 `std::deque` 执行常规操作。清单 4-1-1 展示了 `Ch04_01_ex1()` 的代码。在该函数的开头代码块中，语句 `std::deque<int> deq1 {10, 20, 30, 40, 50}` 创建了一个 `std::deque`，它包含五个 `int` 类型的对象，其初始值在初始化列表中指定。下一条语句 `std::deque<int> deq2 (deq1.size())` 实例化了第二个包含五个 `int` 的 `std::deque`，每个元素都被初始化为零。

```cpp
//-------------------------------------------------------------------------
// Ch04_01_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include 
#include "Ch04_01.h"
#include "Line.h"
#include "MT.h"
void Ch04_01_ex1()
{
const char* fmt = "{:5d} ";
// 创建双端队列
std::deque deq1 {10, 20, 30, 40, 50};
std::deque deq2 (deq1.size());
// 使用 operator[] 和 .at() 访问双端队列元素
for (size_t i = 0; i  deq3 {100, 200, 300, 400, 500, 600};
std::deque deq4(deq3.size(), 1000);
// 使用迭代器
auto iter3 = deq3.begin();
auto iter4 = deq4.begin();
for (; iter3 != deq3.end(); ++iter3, ++iter4)
*iter4 += *iter3 / 2;
MT::print_ctr("\ndeq3: ", deq3, fmt);
MT::print_ctr("deq4: ", deq4, fmt);
}
```
清单 4-1-1 示例 Ch04_01 – Ch04_01_ex1()

随后的代码块重点介绍了 `std::deque` 成员函数 `operator[]` 和 `at()` 的使用。与 `std::vector` 一样，这两者的区别在于，如果提供的索引无效，后者会抛出异常。跳过几行，语句 `std::deque<long> deq4(deq3.size(), 1000)` 实例化了一个 `std::deque`，它包含 `deq3.size()` 个元素，并将每个元素初始化为 1000。`Ch04_01_ex1()` 中的最后一个代码块使用迭代器，利用 `deq3` 和 `deq4` 的元素执行简单的算术计算。

清单 4-1-2 展示了 `Ch04_01_ex2()` 的代码。此函数使用 `std::deque::push_back()` 和 `std::deque::push_front()` 将元素插入到 `deq1` 的尾端和前端。要从 `std::deque` 的尾端移除元素，`Ch04_01_ex2()` 使用了成员函数 `pop_back()`。相应的 `std::deque` 前端移除函数是 `pop_front()`。`Ch04_01_ex2()` 中的最后一个代码块利用 `deq1.insert(deq1.begin() + 2, arr1.begin(), arr1.end())` 将新元素插入到 `deq1` 中 `deq[2]` 之前的位置。这里需要注意的一点是，除了 `push_front()` 和 `pop_front()` 之外，到目前为止用于执行 `std::deque` 操作的成员函数和运算符与你在上一章中学习的 `std::vector` 的相同。

```cpp
void Ch04_01_ex2()
{
std::deque deq1 {};
const char* fmt {"{:7.1f} "};
// 使用 deque::push_back
deq1.push_back(50.0);
deq1.push_back(60.0);
deq1.push_back(70.0);
deq1.push_back(80.0);
MT::print_ctr("\ndeq1 (执行 push_back 操作后):\n", deq1, fmt);
// 使用 deque::push_front
deq1.push_front(40.0);
deq1.push_front(30.0);
deq1.push_front(20.0);
deq1.push_front(10.0);
MT::print_ctr("\ndeq1 (执行 push_front 操作后):\n", deq1, fmt);
// 使用 deque::pop_back
deq1.pop_back();
deq1.pop_back();
MT::print_ctr("\ndeq1 (执行 pop_back 操作后):\n", deq1, fmt);
// 使用 deque::pop_front
deq1.pop_front();
deq1.pop_front();
MT::print_ctr("\ndeq1 (执行 pop_front 操作后):\n", deq1, fmt);
// 使用 insert 向 deq1 的“中间”添加元素
std::array arr1 {1000.0, 2000.0, 3000.0, 4000.0, 5000.0};
deq1.insert(deq1.begin() + 2, arr1.begin(), arr1.end());
MT::print_ctr("\ndeq1 (执行 insert 后):\n", deq1, fmt);
}
```
清单 4-1-2 示例 Ch04_01 – Ch04_01_ex2()

下一个示例函数名为 `Ch04_01_ex3()`，演示了如何使用模板类 `Line` 的 `std::deque` 成员函数 `emplace_front()` 和 `emplace_back()`。清单 4-1-3 展示了 `Ch04_01_ex3()` 的源代码，而类 `Line` 的源代码先前在清单 1-7-2 中展示过。

# Ch04_01 示例

## 清单 4-1-3 示例 Ch04_01 – `Ch04_01_ex3()`

```cpp
void Ch04_01_ex3()
{
using line_t = Line;
const char* fmt = "{} ";
constexpr size_t epl_max {2};
// 使用 deque::emplace_front
std::deque deq1 {};
deq1.emplace_front(line_t {0.0, 0.0, 3.0, 4.0});
deq1.emplace_front(line_t {0.0, 1.0, 3.0, 4.0});
deq1.emplace_front(line_t {1.0, 0.0, 3.0, 4.0});
deq1.emplace_front(line_t {1.0, 1.0, 3.0, 4.0});
MT::print_ctr("\ndeq1 (初始值):\n", deq1, fmt, epl_max);
// 使用 deque::emplace_back
std::deque deq2 {};
deq2.emplace_back(line_t {10.0, 10.0, 30.0, 40.0});
deq2.emplace_back(line_t {10.0, 20.0, 30.0, 40.0});
deq2.emplace_back(line_t {20.0, 10.0, 30.0, 40.0});
deq2.emplace_back(line_t {20.0, 20.0, 30.0, 40.0});
MT::print_ctr("\ndeq2: (初始值):\n", deq2, fmt, epl_max);
// 使用 deque::insert_range (C++23)
auto iter_insert = deq1.begin() + deq1.size() / 2;
#ifdef __cpp_lib_containers_ranges
deq1.insert_range(iter_insert, deq2);
#else
deq1.insert(iter_insert, deq2.begin(), deq2.end());
#endif
MT::print_ctr("\ndeq1 (执行 insert_range 后):\n", deq1, fmt, epl_max);
}
```

函数 `Ch04_01_ex3()` 以 `using line_t = Line<double>` 语句开头，该语句为本示例定义了一个别名行类型，以提高可读性。在声明 `deq1` 之后，`Ch04_01_ex3()` 使用了四次 `emplace_front()` 调用，将四个 `line_t` 对象插入到 `deq1` 中。成员函数 `emplace_front()` 与 `push_front()` 的不同之处在于，前者在容器内的适当位置构造对象。Emplace 成员函数通常比声明一个对象然后执行单独的 push 操作更快，因为后者需要同时执行构造函数和复制操作。接下来的代码块演示了 `emplace_back()` 的使用，它在 `deq1` 的后端执行原位构造。在 emplaced 操作之后，`Ch04_01_ex3()` 使用 `std::deque::insert_range()` (C++23) 将额外的 `line_t` 对象插入到 `deq1` 中。注意使用了预处理器语句 `#ifdef __cpp_lib_containers_ranges` 来验证编译器对 `insert_range()` 的支持。如果当前的 C++ 实现不支持 `insert_range()`，`Ch04_01_ex3()` 会使用 `std::deque::insert()` 来执行相同的操作。

## 清单 4-1-4 示例 Ch04_01 – `Ch04_01_ex4()`

在清单 4-1-4 中，函数 `Ch04_01_ex4()` 使用函数 `std::deque::append_range()` (C++23) 将数组 `arr1` 中的元素追加到 `deq1` 的末尾。请注意，此代码块也使用了宏 `__cpp_lib_containers_ranges` 来确认编译器对 `append_range()` 的支持。

```cpp
void Ch04_01_ex4()
{
const char* fmt {"{:5s}"};
// 初始化字符串双端队列
std::deque deq1 {"Jan", "Feb", "Mar", "Apr", "May", "Jun"};
MT::print_ctr("\ndeq1 (初始值):\n", deq1, fmt);
// 使用 append_range (C++23)
std::array arr1 {"Jul", "Aug", "Sep", "Oct", "Nov", "Dec"};
#ifdef __cpp_lib_containers_ranges
deq1.append_range(arr1);
#else
deq1.insert(deq1.end(), arr1.begin(), arr1.end());
#endif
MT::print_ctr("\ndeq1 (append_range 之后):\n", deq1, fmt);
// 使用 std::sort
std::sort(deq1.begin(), deq1.end());
MT::print_ctr("\ndeq1 (使用 operator< 排序后):\n", deq1, fmt);
std::sort(deq1.begin(), deq1.end(), std::greater<>());
MT::print_ctr("deq1 (使用 operator> 排序后):\n", deq1, fmt);
// 使用 std::ranges::sort
std::deque deq2 {deq1};
std::ranges::sort(deq2);
MT::print_ctr("\ndeq2 (使用 ranges::sort 及 operator< 排序后):\n", deq2, fmt);
std::ranges::sort(deq2, std::greater<>());
MT::print_ctr("deq2 (使用 ranges::sort 及 operator> 排序后):\n", deq2, fmt);
// 使用关系运算符
std::println("\ndeq1 == deq2: {:s}", deq1 == deq2);
std::swap(deq1[5], deq1[7]);
std::println("deq1 = deq2: {:s}", deq1 >= deq2);
}
```

在插入操作之后，`Ch04_01_ex4()` 使用 `std::sort()` 对 `deq1` 的元素进行升序排序。回顾一下，`std::sort()` 默认使用的关系运算符是 `operator<`。接下来对 `std::sort()` 的调用则使用函数对象 `std::greater<>()` 作为参数，对 `deq1` 的元素进行降序排序。函数对象 `std::greater<>()` 是类 `operator>` 的包装器，常用于覆盖 `std::sort()` 及其他算法函数的默认行为。下一个代码块使用算法 `std::ranges::sort()` (C++20) 对 `deq2` 执行相同的排序操作。这里需要认识到，除了容器类型不同之外，`Ch04_01_ex4()` 对 `std::sort()` 和 `std::ranges::sort()` 的使用方式与你在示例 Ch03_01 中针对 `std::vector` 看到的使用方式完全相同。

`Ch04_01_ex4()` 的最后一个代码块演示了如何对 `deques` 使用关系运算符。这些表达式使用 `deq1` 和 `deq2` 中对应的元素位置进行字典序比较。

## 清单 4-1-5 示例 Ch04_01 – `Ch04_01_ex5()`

清单 4-1-5 展示了示例 Ch04_01 中最后一个函数的代码。在创建了 `std::deque` 类型的 `deq1` 和 `deq2` 之后，`Ch04_01_ex5()` 使用 `std::remove()` 和 `std::deque::erase()` 从 `deq1` 中移除所有等于 `rem_value` 的元素。这段代码是 `std::deque` 版本的“erase-remove 惯用法”，对应于你在第 3 章中学到的 `std::vector` 版本（参见示例 Ch03_03 和图 3-5）。接下来的代码块使用函数 `std::erase()` (C++23) 对 `deq2` 执行相同的擦除操作。

## 示例 Ch04_01_ex5 代码与结果

以下代码展示了如何使用 `std::remove` 和 `std::erase` 从 `std::deque` 中移除元素。

```cpp
void Ch04_01_ex5()
{
const char* fmt = "{:6.1f}";
constexpr size_t epl_max {10};
constexpr double rem_val {-1.0};
std::println("\nrem_val: {:.1f}", rem_val);
// 创建测试用的双端队列
std::deque deq1 {10.0, 20.0, rem_val, 30.0, 40.0,
rem_val, 50.0, rem_val, 60.0, 70.0};
std::deque deq2 {deq1};
MT::print_ctr("\ndeq1 (初始值):\n", deq1, fmt, 10);
std::println("deq1.size(): {:d}", deq1.size());
// 使用 std::remove 和 std::deque::erase (erase-remove 惯用法)
auto iter_rem = std::remove(deq1.begin(), deq1.end(), rem_val);
MT::print_ctr("\ndeq1 (std::remove 之后):\n", deq1, fmt, epl_max);
std::println("deq1.size(): {:d}", deq1.size());
auto num_erased1 = deq1.end() - iter_rem;
deq1.erase(iter_rem, deq1.end());
MT::print_ctr("\ndeq1 (erase 之后):\n", deq1, fmt, epl_max);
std::println("num_erased1: {:d}", num_erased1);
std::println("deq1.size(): {:d}", deq1.size());
// 使用 std::erase (C++20)
MT::print_ctr("\ndeq2 (初始值):\n", deq2, fmt, 10);
std::println("deq2.size(): {:d}", deq2.size());
auto num_erased2 = std::erase(deq2, rem_val);
MT::print_ctr("\ndeq2 (std::erase 之后):\n", deq2, fmt, epl_max);
std::println("num_erased2: {:d}", num_erased2);
std::println("deq2.size(): {:d}", deq2.size());
}
```

以下是示例 `Ch04_01` 的运行结果：

```
----- 示例 Ch04_01 的结果 -----
----- Ch04_01_ex1() -----
deq1:    10    20    30    40    50
deq2:    50   100   150   200   250
deq3:   100   200   300   400   500   600
deq4:  1050  1100  1150  1200  1250  1300
----- Ch04_01_ex2() -----
deq1 (push_back 操作之后):
50.0    60.0    70.0    80.0
deq1 (push_front 操作之后):
10.0    20.0    30.0    40.0    50.0    60.0    70.0    80.0
deq1 (pop_back 操作之后):
10.0    20.0    30.0    40.0    50.0    60.0
deq1 (pop_front 操作之后):
30.0    40.0    50.0    60.0
deq1 (insert 之后):
30.0    40.0  1000.0  2000.0  3000.0  4000.0  5000.0    50.0    60.0
----- Ch04_01_ex3() -----
deq1 (初始值):
[(1, 1, 3, 4) | (3.6056, 1.5000)] [(1, 0, 3, 4) | (4.4721, 2.0000)]
[(0, 1, 3, 4) | (4.2426, 1.0000)] [(0, 0, 3, 4) | (5.0000, 1.3333)]
deq2: (初始值):
[(10, 10, 30, 40) | (36.0555, 1.5000)] [(10, 20, 30, 40) | (28.2843, 1.0000)]
[(20, 10, 30, 40) | (31.6228, 3.0000)] [(20, 20, 30, 40) | (22.3607, 2.0000)]
deq1 (insert_range 之后):
[(1, 1, 3, 4) | (3.6056, 1.5000)] [(1, 0, 3, 4) | (4.4721, 2.0000)]
[(10, 10, 30, 40) | (36.0555, 1.5000)] [(10, 20, 30, 40) | (28.2843, 1.0000)]
[(20, 10, 30, 40) | (31.6228, 3.0000)] [(20, 20, 30, 40) | (22.3607, 2.0000)]
[(0, 1, 3, 4) | (4.2426, 1.0000)] [(0, 0, 3, 4) | (5.0000, 1.3333)]
----- Ch04_01_ex4() -----
deq1 (初始值):
Jan  Feb  Mar  Apr  May  Jun
deq1 (append_range 之后):
Jan  Feb  Mar  Apr  May  Jun  Jul  Aug  Sep  Oct  Nov  Dec
deq1 (使用 operator< 排序后):
Apr  Aug  Dec  Feb  Jan  Jul  Jun  Mar  May  Nov  Oct  Sep
deq1 (使用 operator> 排序后):
Sep  Oct  Nov  May  Mar  Jun  Jul  Jan  Feb  Dec  Aug  Apr
deq2 (使用 ranges::sort 及 operator< 排序后):
Apr  Aug  Dec  Feb  Jan  Jul  Jun  Mar  May  Nov  Oct  Sep
deq2 (使用 ranges::sort 及 operator> 排序后):
Sep  Oct  Nov  May  Mar  Jun  Jul  Jan  Feb  Dec  Aug  Apr
deq1 == deq2: true
deq1 = deq2: false
----- Ch04_01_ex5() -----
rem_val: -1.0
deq1 (初始值):
10.0  20.0  -1.0  30.0  40.0  -1.0  50.0  -1.0  60.0  70.0
deq1.size(): 10
deq1 (std::remove 之后):
10.0  20.0  30.0  40.0  50.0  60.0  70.0  -1.0  60.0  70.0
deq1.size(): 10
deq1 (erase 之后):
10.0  20.0  30.0  40.0  50.0  60.0  70.0
num_erased1: 3
deq1.size(): 7
deq2 (初始值):
10.0  20.0  -1.0  30.0  40.0  -1.0  50.0  -1.0  60.0  70.0
deq2.size(): 10
deq2 (std::erase 之后):
10.0  20.0  30.0  40.0  50.0  60.0  70.0
num_erased2: 3
deq2.size(): 7
```

与容器类 `std::vector` 相比，`std::deque` 提供了许多应用中更具优势的额外功能。如前所述，`std::deque` 常用于实现需要 `LIFO` 或 `FIFO` 处理的算法。你可能已经知道，栈和队列分别是 `LIFO` 和 `FIFO` 容器的典型代表。在将 `std::deque` 用作栈或队列之前，你应该考虑使用容器适配器类，例如 `std::stack` 和 `std::queue`。你将在第 9 章学习容器适配器类。

## 使用 `std::list`

`std::list` 是一种顺序容器，是双向链表的抽象。图 4-2 展示了 `std::list` 的逻辑结构。与 `std::deque` 类似，`std::list` 支持在容器两端进行快速的常数时间插入和删除操作。在容器中间进行插入和删除同样可以在常数时间内完成，因为这些操作可以通过指针操作来实现，而无需进行对象拷贝或移动。与你目前学过的其他顺序容器不同，从 `std::list` 中插入或删除元素不会使任何迭代器失效，但引用已删除元素的迭代器除外。

![](img/620057_1_En_4_Fig2_HTML.jpg)

图 4-2
`std::list` 的逻辑结构

`std::list` 容器不支持随机访问操作，这意味着程序无法使用 `operator[]` 或 `at()` 来访问其元素。程序必须利用迭代器来遍历 `std::list` 容器，但这种移动可以双向进行。缺乏随机访问操作也意味着某些 STL 算法不能与 `std::list` 一起使用；不过，`std::list` 类为其中一些算法定义了合适的替代方法。

源代码示例 `Ch04_02` 演示了如何使用 `std::list` 执行常见操作。代码清单 4-2-1 展示了函数 `Ch04_02_ex1()` 的源代码。在开头的代码块中，请注意 `list1` 的声明包含一个初始化列表，用于指定初始元素。下一个代码块使用 `push_front()` 和 `push_back()` 分别向 `list1` 的前端和后端添加一个元素。程序也可以使用 `pop_front()` 和 `pop_back()` 从 `std::list` 中移除元素。

```
//-------------------------------------------------------------------------
// Ch04_02_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include "Ch04_02.h"
#include "MT.h"
#include "Point2D.h"
void Ch04_02_ex1()
{
const char* fmt = "{: list1 {20, 30, 40, 40, 50, 60, 70, 70, 70, 80};
MT::print_ctr("list1 (初始值):\n", list1, fmt);
// 使用 list::push_front 和 list::push_back
list1.push_front(10);
list1.push_back(90);
MT::print_ctr("\nlist1 (push_front, push_back 之后):\n", list1, fmt);
std::print("list1.size():  {:d}\n", list1.size());
std::print("list1.front(): {:d}\n", list1.front());
std::print("list1.back():  {:d}\n", list1.back());
// 使用 std::advance
auto iter_mid = list1.begin();
std::advance(iter_mid, list1.size() / 2);
// 使用 list::insert
std::array more_vals {-40, -50, -60};
list1.insert(iter_mid, more_vals.begin(), more_vals.end());
MT::print_ctr("\nlist1 (insert 之后):\n", list1, fmt);
std::print("list1.size():  {:d}\n", list1.size());
std::print("list1.front(): {:d}\n", list1.front());
std::print("list1.back():  {:d}\n", list1.back());
// 使用 remove
list1.remove(40);
list1.remove(70);
MT::print_ctr("\nlist1 (remove 之后):\n", list1, fmt);
std::print("list1.size():  {:d}\n", list1.size());
std::print("list1.front(): {:d}\n", list1.front());
std::print("list1.back():  {:d}\n", list1.back());
// 使用 remove_if
auto rem_op = [] (int x) { return x % 60 == 0; };
list1.remove_if(rem_op);
MT::print_ctr("\nlist1 (remove_if 之后):\n", list1, fmt);
std::print("list1.size():  {:d}\n", list1.size());
std::print("list1.front(): {:d}\n", list1.front());
std::print("list1.back():  {:d}\n", list1.back());
}
代码清单 4-2-1
示例 Ch04_02 – Ch04_02_ex1()
```

语句 `auto iter_mid = list1.begin()` 将一个迭代器初始化为指向 `list1` 的第一个元素。下一个表达式 `std::advance(iter_mid, list1.size() / 2)` 调整 `iter_mid`，使其指向 `list1` 的中间元素。函数 `std::advance()` 是一个迭代器辅助函数，它将 `iter_mid` 递增 `list1.size() / 2` 次。这里使用 `std::advance()` 而不是直接计算 `iter_mid + list1.size() / 2` 的原因是，`std::list` 类的迭代器只支持 `operator++` 和 `operator--`（包括前缀和后缀形式）。你将在本章后面了解更多关于不同迭代器类型及其支持的操作。对于当前示例，使用 `std::advance()` 比编写一个执行 `++iter_mid` 共 `list1.size() / 2` 次的 `for` 循环更方便。^(⁹)

下一个代码块使用 `std::list::insert()` 将 `std::array more_vals` 中的元素插入到 `list1` 中。这些元素被插入到 `list1` 中 `iter_mid` 指向的位置之前。如果你提前查看示例 `Ch04_02` 的结果部分，你会注意到 `more_vals` 中的元素被插入到了值 50 之前。

示例 `Ch03_03` 和 `Ch04_01` 使用了全局算法 `std::remove()` 来从 `std::vector` 和 `std::deque` 中移除某个值的所有出现。同样的函数也可以用于对 `std::list` 执行移除操作。然而，下一个代码块应用了 `std::list::remove()` 来从 `list1` 中移除所有值为 40 和 70 的元素。某些 STL 容器类定义了执行与全局算法相同操作的成员函数。每当出现这种情况时，你应该优先使用成员函数而不是全局算法，因为前者很可能针对容器的内部数据结构进行了优化。在这里使用 `std::list::remove()` 的另一个优点是，该函数还会从列表中擦除元素，这意味着后续无需再调用 `std::list::erase()`。

`Ch04_02_ex1()` 的最后一个代码块使用了 `std::list::remove_if()` 而不是 `std::remove_if()`，来移除 `list1` 中所有使谓词 `rem_pred` 返回 `true` 的元素。

代码清单 4-2-2 展示了 `Ch04_02_ex2()` 的源代码，该函数演示了 `std::list::splice()` 的使用。

```
void Ch04_02_ex2()
{
const char* fmt = "{:s} ";
// 创建列表
std::list list1 {"Jan", "Feb", "Mar", "Apr",
"Sep", "Oct", "Nov", "Dec"};
std::list list2 {"May", "Jun", "Jul", "Aug"};
MT::print_ctr("\nlist1 (初始值): ", list1, fmt);
MT::print_ctr("list2 (初始值): ", list2, fmt);
// 使用 list::splice
auto iter_splice = list1.begin();
std::advance(iter_splice, 4);
list1.splice(iter_splice, list2);
MT::print_ctr("\nlist1 (splice 之后): ", list1, fmt);
MT::print_ctr("list2 (splice 之后): ", list2, fmt);
}
代码清单 4-2-2
示例 Ch04_02 – Ch04_02_ex2()
```

在初始化 `list1` 和 `list2` 之后，`Ch04_02_ex2()` 使用 `std::advance()` 来计算 `list1` 中用于拼接的任意点。下一条语句 `list1.splice(iter_splice, list2)` 将 `list2` 插入到 `list1` 中 `iter_splice` 指向的位置之前，如图 4-3 所示。请注意，在此图中，拼接操作之后，`list2` 变为空。两个 `std::list` 的拼接是一个快速操作，因为它不需要任何元素拷贝或移动操作；它仅仅更新两个 `std::list` 的内部节点指针。

![img/620057_1_En_4_Fig3_HTML.jpg](img/620057_1_En_4_Fig3_HTML.jpg)

图 4-3

使用 `std::list` 进行列表拼接

在代码清单 4-2-3 中，函数 `Ch04_02_ex3()` 使用 `line_t` 类型（即 `List<Point2D<double>>` 的别名）的容器和迭代器执行了一个简单计算（关于 `Point2D` 类，请参见代码清单 1-1-4）。代码清单 4-2-3 的开头部分声明了三个名为 `list1`、`list2` 和 `list3` 的 `std::list`。请注意，`list3` 包含 `list1.size()` 个元素，这些元素使用 `Point2D` 的默认构造函数进行初始化。

```
void Ch04_02_ex3()
{
const char* fmt = "{} ";
constexpr size_t epl_max {4};
// 创建列表
using list_t = std::list>;
list_t list1 { {10.0, 10.0}, {20.0, 20.0}, {30.0, 30.0}, {40.0, 40.0} };
list_t list2 { {-1.0, -2.0}, {-3.0, -4.0}, {-5.0, -6.0}, {-7.0, -8.0} };
list_t list3 (list1.size());
if (list1.size() != list2.size())
throw std::runtime_error("Ch04_02_ex3() - list size error");
MT::print_ctr("\nlist1 (initial values): ", list1, fmt, epl_max);
MT::print_ctr("list2 (initial values): ", list2, fmt, epl_max);
MT::print_ctr("list3 (initial values): ", list3, fmt, epl_max);
// 使用迭代器
auto iter1 = list1.cbegin();
auto iter2 = list2.cbegin();
auto iter3 = list3.begin();
for (; iter1 != list1.cend(); ++iter1, ++iter2)
*iter3++ = *iter1 + *iter2;
MT::print_ctr("\nlist3 (after for loop): ", list3, fmt, epl_max);
}
代码清单 4-2-3
示例 Ch04_02 – Ch04_02_ex3()
```

在 `for` 循环之前，`Ch04_02_ex3()` 初始化了迭代器 `iter1`、`iter2` 和 `iter3`，它们都指向各自列表的第一个元素。迭代器 `iter1` 和 `iter2` 使用 `cbegin()` 初始化，这意味着它们是 `const` 迭代器，只能用于从 `list1` 和 `list2` 读取元素。除了 `cbegin()`，大多数容器类还定义了 `const` 迭代器函数 `cend()`、`crbegin()` 和 `crend()`。与 `const` 指针类似，使用 `const` 迭代器可以防止意外修改值，并可能使编译器生成更高效的代码。`for` 循环中的任意计算将 `list1` 和 `list2` 中对应的 `Point2D` 元素相加，并将结果保存到 `list3` 中。

最后一个 `std::list` 示例，如代码清单 4-2-4 所示，使用 `emplace_back()` 和 `emplace_front()` 初始化了两个类型为 `std::list<std::string>>` 的列表。初始化这些列表后，`Ch04_02_ex4()` 使用 `std::list::sort()` 对 `list1` 和 `list2` 的元素进行排序。此处不能使用全局函数 `std::sort()`，因为它需要随机访问迭代器（即定义了 `operator[]` 的迭代器），而 `std::list` 类不支持该迭代器。函数 `std::list::sort()` 使用 `operator<` 执行稳定排序^(¹⁰)。此外，还提供了一个接受二元比较谓词的 `std::list::sort()` 重载版本。你将在第 12 章中了解更多关于排序算法的内容。

### 代码清单 4-2-4
示例 Ch04_02 – `Ch04_02_ex4()`

```cpp
void Ch04_02_ex4()
{
const char* fmt = "{:14s} ";
constexpr size_t epl_max {5};
// 使用 list::emplace_back 和 list::emplace_front
std::list list1 {};
std::list list2 {};
list1.emplace_back("Alanine");
list2.emplace_back("Arginine");
list1.emplace_front("Asparagine");
list2.emplace_front("Aspartate");
list1.emplace_back("Cysteine");
list2.emplace_back("Glutamine");
list1.emplace_front("Glutamate");
list2.emplace_front("Glycine");
list1.emplace_back("Histidine");
list2.emplace_back("Isoleucine");
list1.emplace_front("Leucine");
list2.emplace_front("Lysine");
list1.emplace_back("Methionine");
list2.emplace_back("Phenylalanine");
list1.emplace_front("Proline");
list2.emplace_front("Serine");
list1.emplace_back("Threonine");
list2.emplace_back("Tryptophan");
list1.emplace_front("Tyrosine");
list2.emplace_front("Valine");
MT::print_ctr("\nlist1 (initial values):\n", list1, fmt, epl_max);
MT::print_ctr("\nlist2 (initial values):\n", list2, fmt, epl_max);
// 使用 list::sort
list1.sort();
list2.sort();
MT::print_ctr("\nlist1 (after sort):\n", list1, fmt, epl_max);
MT::print_ctr("\nlist2 (after sort):\n", list2, fmt, epl_max);
// 使用 list::merge
list1.merge(list2);
MT::print_ctr("\nlist1 (after merge):\n", list1, fmt, epl_max);
MT::print_ctr("\nlist2 (after merge):\n", list2, fmt, epl_max);
// 使用 list::reverse
list1.reverse();
MT::print_ctr("\nlist1 (after reverse):\n", list1, fmt, epl_max);
}
```

在对 `list1` 和 `list2` 进行排序之后，`Ch04_02_ex4()` 使用 `list1.merge(list2)` 将 `list2` 合并到 `list1` 中。成员函数 `std::list::merge()` 仅适用于已排序的列表。与你之前看到的拼接操作类似，`std::list::merge()` 会更新两个 `std::list` 的内部指针；它不会执行任何对象拷贝或移动操作。执行 `list1.merge(list2)` 后，`list1` 包含合并前两个列表的所有元素，而 `list2` 变为空。请注意结果部分中 `list1` 的元素已排序。`Ch04_02_ex2()` 的最后一个代码块演示了如何使用 `list1.reverse()`，该函数会反转 `list1` 中元素的顺序。以下是示例 Ch04_02 的结果：

```
----- 示例 Ch04_02 的结果 -----
----- Ch04_02_ex1() -----
list1（初始值）：
20   30   40   40   50   60   70   70   70   80
list1（执行 push_front、push_back 后）：
10   20   30   40   40   50   60   70   70   70   80   90
list1.size()：  12
list1.front()： 10
list1.back()：  90
list1（执行 insert 后）：
10   20   30   40   40   50   -40  -50  -60  60   70   70   70   80   90
list1.size()：  15
list1.front()： 10
list1.back()：  90
list1（执行 remove 后）：
10   20   30   50   -40  -50  -60  60   80   90
list1.size()：  10
list1.front()： 10
list1.back()：  90
list1（执行 remove_if 后）：
10   20   30   50   -40  -50  80   90
list1.size()：  8
list1.front()： 10
list1.back()：  90
----- Ch04_02_ex2() -----
list1（初始值）：Jan Feb Mar Apr Sep Oct Nov Dec
list2（初始值）：May Jun Jul Aug
list1（执行 splice 后）：Jan Feb Mar Apr May Jun Jul Aug Sep Oct Nov Dec
list2（执行 splice 后）：
----- Ch04_02_ex3() -----
list1（初始值）：(10, 10) (20, 20) (30, 30) (40, 40)
list2（初始值）：(-1, -2) (-3, -4) (-5, -6) (-7, -8)
list3（初始值）：(0, 0) (0, 0) (0, 0) (0, 0)
list3（执行 for 循环后）：(9, 8) (17, 16) (25, 24) (33, 32)
----- Ch04_02_ex4() -----
list1（初始值）：
Tyrosine       Proline        Leucine        Glutamate      Asparagine
Alanine        Cysteine       Histidine      Methionine     Threonine
list2（初始值）：
Valine         Serine         Lysine         Glycine        Aspartate
Arginine       Glutamine      Isoleucine     Phenylalanine  Tryptophan
list1（执行 sort 后）：
Alanine        Asparagine     Cysteine       Glutamate      Histidine
Leucine        Methionine     Proline        Threonine      Tyrosine
list2（执行 sort 后）：
Arginine       Aspartate      Glutamine      Glycine        Isoleucine
Lysine         Phenylalanine  Serine         Tryptophan     Valine
list1（执行 merge 后）：
Alanine        Arginine       Asparagine     Aspartate      Cysteine
Glutamate      Glutamine      Glycine        Histidine      Isoleucine
Leucine        Lysine         Methionine     Phenylalanine  Proline
Serine         Threonine      Tryptophan     Tyrosine       Valine
list2（执行 merge 后）：

list1（执行 reverse 后）：
Valine         Tyrosine       Tryptophan     Threonine      Serine
Proline        Phenylalanine  Methionine     Lysine         Leucine
Isoleucine     Histidine      Glycine        Glutamine      Glutamate
Cysteine       Aspartate      Asparagine     Arginine       Alanine
```

## std::list 的特点

与 `std::vector` 和 `std::deque` 相比，容器 `std::list` 的主要优势在于，`std::list` 类能够快速执行元素插入和删除操作，且不会使现有迭代器失效（被删除的元素除外）。合并、排序和拼接等操作也相对较快，因为这些操作无需进行任何元素复制或移动。`std::list` 的一个显著缺点是缺乏随机访问操作。

## 使用 std::forward_list

容器类 `std::forward_list` 是单向链表的抽象，如图 4-4 所示。在操作上，`std::forward_list` 与 `std::list` 类似，元素插入和删除相对较快，因为不执行复制或移动操作，仅操作内部指针。然而，`std::forward_list` 只能使用前向迭代器进行遍历。不支持像 `std::list` 那样的双向迭代器。缺乏双向迭代器支持也意味着 `std::forward_list` 不支持常见的容器成员函数，包括 `rbegin()` 和 `rend()`。同时也没有 `size()` 函数。更多细节将在后文介绍。从资源角度来看，`std::forward_list` 在内存空间和执行时间方面都略优于 `std::list`。

![](img/620057_1_En_4_Fig4_HTML.jpg)

图 4-4 `std::forward_list` 的逻辑结构

## 代码示例

代码示例 Ch04_03 的第一个函数的源代码如代码清单 4-3-1 所示。在该清单中，函数 `Ch04_03_ex1()` 首先创建了一个名为 `fw_list1` 的 `std::forward_list`。接着是一系列 `push_front()` 调用，向 `fw_list1` 的前端添加更多元素。你也可以使用 `pop_front()` 从 `std::forward_list` 的前端移除元素。这里需要指出的是，`std::forward_list` 不支持后端插入或删除，这意味着 `push_back()` 和 `pop_back()` 未定义。

```markdown
## 示例 Ch04_03 – Ch04_03_ex1()

```cpp
//-------------------------------------------------------------------------
// Ch04_03_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include "Ch04_03.h"
#include "MT.h"
void Ch04_03_ex1()
{
const char* fmt = "{:3d} ";
// 创建 forward_list
std::forward_list fw_list1 {10, 20, 30, 40, 50, 60, 70, 80};
MT::print_ctr("\nfw_list1（初始值）:\n", fw_list1, fmt);
// 使用 forward_list::push_front
fw_list1.push_front(15);
fw_list1.push_front(25);
fw_list1.push_front(35);
fw_list1.push_front(45);
fw_list1.push_front(55);
fw_list1.push_front(65);
fw_list1.push_front(75);
MT::print_ctr("\nfw_list1（执行 push_front 后）:\n", fw_list1, fmt);
// 计算元素数量
auto num_elements = std::distance(fw_list1.begin(), fw_list1.end());
std::println("num_elements: {:d}", num_elements);
// 使用 forward_list::sort
fw_list1.sort();
MT::print_ctr("\nlist1（执行 sort 后）:\n", fw_list1, fmt);
// 使用 forward_list::reverse
fw_list1.reverse();
MT::print_ctr("\nlist1（执行 reverse 后）:\n", fw_list1, fmt);
}
```

代码清单 4-3-1

如前所述，类 `std::forward_list` 没有定义 `size()` 函数。原因在于，维护元素计数会给所有 `std::forward_list` 实例带来额外的执行开销，包括那些不需要此功能的用例。^(¹¹) `Ch04_03_ex1()` 中的下一个代码块演示了如何使用辅助函数 `std::distance()` 来计算 `std::forward_list` 中的元素数量。在当前示例中，`std::distance()` 本质上统计了遍历 `fw_list1` 从 `begin()` 到 `end()` 所需的迭代器 `operator++` 执行次数。完成此操作所需的时间当然会因 `fw_list1` 中的元素数量而异。对于需要（在常数时间内）确定 `std::forward_list` 中元素数量的用例，应考虑使用 `std::list` 代替 `std::forward_list`。

`Ch04_03_ex1()` 中的下一个代码块演示了 `std::forward_list::sort()` 的用法。与 `std::list` 类类似，全局算法 `std::sort()` 不能用于 `std::forward_list` 的实例，因为该类不支持双向迭代器。`Ch04_03_ex1()` 的最后一个代码块利用 `std::forward_list::reverse()` 来反转 `fw_list1` 中的元素。

如代码清单 4-3-2 所示的函数 `Ch04_03_ex2()`，首先创建了两个类型为 `fw_list_t`（即 `std::forward_list<std::string>` 的别名）的列表。紧随 `fw_list1` 和 `fw_list2` 创建之后的代码块演示了 `std::forward_list::splice_after()` 的用法。在此示例中，执行 `splice_after(iter_splice, fw_list2)` 会将 `fw_list2` 插入到 `fw_list1` 中字符串元素 `"tangerine"` 之后的位置。请注意，这里使用了 `std::advance()` 来计算正确的拼接位置。在执行 `splice_after()` 操作之后，`fw_list1` 包含九个 `std::string` 元素，而 `fw_list2` 则为空。

```cpp
void Ch04_03_ex2()
{
const char* fmt = "{:s} ";
constexpr size_t epl {6};
using fw_list_t = std::forward_list;
// 初始化列表
fw_list_t fw_list1 {"lemon", "lime", "orange", "tangerine", "grapefruit"};
MT::print_ctr("\nfw_list1 (初始值):\n", fw_list1, fmt, epl);
fw_list_t fw_list2 {"raspberry", "strawberry", "blueberry", "blackberry"};
MT::print_ctr("\nfw_list2 (初始值):\n", fw_list2, fmt, epl);
// 使用 forward_list::splice
auto iter_splice = fw_list1.begin();
std::advance(iter_splice, 3);
fw_list1.splice_after(iter_splice, fw_list2);
MT::print_ctr("\nfw_list1 (拼接后):\n", fw_list1, fmt, epl);
MT::print_ctr("\nfw_list2 (拼接后):\n", fw_list2, fmt, epl);
// 使用 forward_list::remove_if
const std::string find_ss {"berry"};
auto rem_op = &find_ss
{return s.find(find_ss) != std::string::npos;};
fw_list1.remove_if(rem_op);
MT::print_ctr("\nfw_list1 (remove_if 后):\n", fw_list1, fmt, epl);
}
```

代码清单 4-3-2

在其最后一个代码块中，`Ch04_03_ex2()` 定义了一个名为 `rem_pred` 的一元 lambda 表达式，如果字符串参数 `s` 包含子字符串 `find_ss` (`"berry"`)，则返回 `true`。该 lambda 表达式被用作 `std::forward_list::remove_if()` 的参数，以从 `fw_list1` 中移除所有包含子字符串 `find_ss` 的字符串。

代码清单 4-3-3 展示了示例 Ch04_03 中最后一个函数的代码。函数 `std::forward_list::prepend_range()` (C++ 23) 是一个成员函数，用于将一个元素范围追加到 `std::forward_list` 的开头。与你之前看到的一些示例类似，`Ch04_03_ex3()` 利用预处理器宏 `__cpp_lib_containers_ranges` 来确认编译器对 `prepend_range()` 的支持。
```

## 代码清单 4-3-3：示例 Ch04_03 – Ch04_03_ex3()

```
void Ch04_03_ex3()
{
const char* fmt = "{:4d} ";
constexpr size_t epl_max {10};
// 创建 forward_list
std::forward_list fw_list1 {60, 70, 80, 90, 100};
MT::print_ctr("\nfw_list1 (初始值):\n", fw_list1, fmt, epl_max);
// 使用 forward_list::prepend_range
const std::array arr1 {10, 20, 30, 40, 50};
#ifdef __cpp_lib_containers_ranges
fw_list1.prepend_range(arr1);
#else
fw_list1.insert_after(fw_list1.before_begin(), arr1.cbegin(), arr1.cend());
#endif
MT::print_ctr("\nfw_list1 (prepend_range 后):\n", fw_list1, fmt, epl_max);
// 使用 forward_list::insert_range_after
auto iter = fw_list1.begin();
std::advance(iter, 3);
const std::array arr2 {41, 42, 43, 44, 45, 46, 47, 48, 49};
#ifdef __cpp_lib_containers_ranges
fw_list1.insert_range_after(iter, arr2);
#else
fw_list1.insert_after(iter, arr2.begin(), arr2.end());
#endif
MT::print_ctr("\nfw_list1 (insert_range_after 后):\n", fw_list1, fmt,
epl_max);
// 使用 std::erase_if
std::erase_if(fw_list1, [](int x) { return x % 3 == 0; });
MT::print_ctr("\nfw_list1 (erase_if 后):\n", fw_list1, fmt, epl_max);
}
```

代码清单 4-3-3 中的下一个代码块利用 `insert_range_after()` (C++23) 将 `arr2` 中的元素插入到 `fw_list1` 中元素值 40 之后的位置。同样，这里使用了 `std::advance()` 来计算 `fw_list1` 中的目标插入位置。`Ch04_03_ex3()` 中的最后一个代码块利用 `std::erase_if()` 从 `fw_list1` 中删除所有能被三整除的值。请注意，`erase_if()` 的谓词表达式并非定义为具名函数对象，而是作为调用的一部分内联定义，这对于短小的一次性函数对象来说是典型的做法。以下是示例 Ch04_03 的结果：

```
----- 示例 Ch04_03 的结果 -----
----- Ch04_03_ex1() -----
fw_list1 (初始值):
10  20  30  40  50  60  70  80
fw_list1 (push_front 后):
75  65  55  45  35  25  15  10  20  30  40  50  60  70  80
元素数量: 15
list1 (排序后):
10  15  20  25  30  35  40  45  50  55  60  65  70  75  80
list1 (反转后):
80  75  70  65  60  55  50  45  40  35  30  25  20  15  10
----- Ch04_03_ex2() -----
fw_list1 (初始值):
lemon lime orange tangerine grapefruit
fw_list2 (初始值):
raspberry strawberry blueberry blackberry
fw_list1 (拼接后):
lemon lime orange tangerine raspberry strawberry
blueberry blackberry grapefruit
fw_list2 (拼接后):

fw_list1 (remove_if 后):
lemon lime orange tangerine grapefruit
----- Ch04_03_ex3() -----
fw_list1 (初始值):
60   70   80   90  100
fw_list1 (prepend_range 后):
10   20   30   40   50   60   70   80   90  100
fw_list1 (insert_range_after 后):
10   20   30   40   41   42   43   44   45   46
47   48   49   50   60   70   80   90  100
fw_list1 (erase_if 后):
10   20   40   41   43   44   46   47   49   50
70   80  100
```

## 理解迭代器

本章（及前一章）讨论的每个源代码示例都使用了迭代器来引用容器的元素，或为 STL 算法指定范围。在某些示例中，迭代器只能执行特定操作。其原因在于，每个容器都设计为与特定的迭代器类型配合使用，而每种迭代器类型支持一组特定的操作。

回顾一下，迭代器是指针的一种抽象。迭代器提供了类似指针的操作，这些操作独立于容器的内部数据结构。例如，可以利用 `operator++` 将迭代器推进到容器的下一个元素。对于 `std::vector` 容器，迭代器的 `operator++` 执行简单的指针算术运算。然而，对于 `std::list` 迭代器，`operator++` 必须遍历到列表中的下一个节点。如果没有迭代器，C++ STL 算法库将会庞大得多且更加复杂，因为需要为每种容器类型提供大量的函数重载。

C++17 定义了六种迭代器类型或类别。每种迭代器类别支持一组不同的操作能力，如表 4-1 所示。

**表 4-1 C++17 迭代器类别**

| 迭代器类别 | 支持的能力 | 示例类 |
| --- | --- | --- |
| 输出 | `*iter = val, ++iter, iter++, *iter++ = val` | `std::basic_ostream` |
| 输入 | `*iter = val, iter1 == iter2, iter1 != iter2, iter->member, ++iter, iter++, *iter++` | `std::basic_istream` |
| 前向 | 输入迭代器的扩展，增加了：`val = *iter, iter1 = iter2` | `std::forward_list` |
| 双向 | 前向迭代器的扩展，增加了：`--iter, iter--, *iter--` | `std::list` |
| 随机访问 | 双向迭代器的扩展，增加了：`iter += n, iter -= n, iter + n, n + iter, iter - n, iter1 - iter2, iter[n], iter1 < iter2, iter1 <= iter2, iter1 > iter2, iter1 >= iter2` | `std::deque` |
| 连续 | 与随机访问迭代器相同；元素保证在内存中连续存储 | `std::basic_string`, `std::array`, `std::vector` |

在表 4-1 中，符号 `iter` 表示迭代器，`n` 表示整数值，`member` 是类属性，`val` 是数据值。从表 4-1 中需要理解的关键点是，从输入迭代器类别开始，每个后续类别都提供了额外的能力。输出迭代器类别本身是一个独立的类别。

C++20 使用概念分类法而非类别来定义迭代器。回顾一下，C++20 概念是一种具名约束，用于定义模板类或函数的有效参数类型。共有 13 个迭代器概念。这些概念列于表 4-2 中。

**表 4-2 C++20 迭代器概念**

| 迭代器概念（命名空间 `std::`） | 能力 |
| --- | --- |
| `indirectly_readable` | 可使用 `val = *iter` 读取用于指针、智能指针和迭代器 |
| `indirectly_writable` | 可使用 `*iter = val` 写入 |
| `weakly_incrementable` | 可使用 `++iter` 和 `iter++` 递增不保持相等性 |

## 迭代器概念总结

| 概念 | 说明 |
| :--- | :--- |
| `incrementable` | 可使用 `++iter` 和 `iter++` 递增保持相等性 |
| `input_or_output_iterator` | `weakly_incrementable` 的扩展，增加了 `*iter`所有迭代器的通用概念 |
| `sentinel_for` | 用于定位哨兵（终止）值的迭代器 |
| `sized_sentinel_for` | 支持 `it – sent_for` 和 `sent_for - it`，以在常数时间内确定 `sentinel_for` 迭代器之间的距离 |
| `output_iterator` | `indirectly_writable` 的扩展，增加了 `*iter++ = val` |
| `input_iterator` | `indirectly_readable` 的扩展，增加了 `++iter` 和 `iter++` |
| `forward_iterator` | `input_iterator`、`incrementable` 和 `sentinel_for` 的扩展，增加了可复制性、相等性比较以及多遍保证 |
| `bidirectional_iterator` | `forward_iterator` 的扩展，增加了 `--iter` 和 `iter--` |
| `random_access_iterator` | `bidirectional_iterator` 的扩展，增加了 `iter += n`、`iter -= n`、`iter + n`、`n + iter`、`iter – n` 和 `iter[n]` |
| `contiguous_iterator` | `random_access_iterator` 的扩展，保证元素在内存中连续存储 |

哨兵值是一个特殊值，表示序列的结束，例如 C 风格字符串的终止空字符。多遍保证意味着 `iter1 == iter2` 蕴含 `++iter1 == ++iter2`。请注意，在表 4-2 中，底部六个概念与表 4-1 中呈现的类别一致。C++20 使用迭代器概念而非类别，有助于改进模板算法的编译器错误检查和特化。

您已经看到了几个迭代器使用的示例。源代码示例 `Ch04_04` 重点展示了各种容器的迭代器类别。清单 4-4 显示了此示例的 C++ 代码。

```
//-------------------------------------------------------------------------
// Ch04_04_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include "Ch04_04.h"
template 
void print_concepts(const char* msg, T& ctr)
{
// test for const iterator
std::string s{};
auto iter = ctr.begin();
auto citer = std::make_const_iterator(iter);
bool is_const_iter = typeid(iter) == typeid(citer);
// add surrounding {} or []
auto mk_str = is_const_iter
{
// {} used for const iterator, [] for non-const
std::string s2 {};
s2 += (is_const_iter) ? "{" : "[";
s2 += s1;
s2 += (is_const_iter) ? "} " : "] ";
return s2;
};
// construct string of iterator concepts for ctr
if (std::input_iterator)
s += mk_str("input");
if (std::forward_iterator)
s += mk_str("forward");
if (std::bidirectional_iterator)
s += mk_str("bidirectional");
if (std::random_access_iterator)
s += mk_str("random access");
if (std::contiguous_iterator)
s += mk_str("contiguous");
std::println("\niterator concepts for {:s}:\n{:s}", msg, s);
}
void Ch04_04_ex1()
{
// print iterator concepts for different container types
std::string str1 {};
print_concepts("str1", str1);
std::array arr1 {};
print_concepts("arr1", arr1);
std::vector vec1 {};
print_concepts("vec1", vec1);
std::deque deq1 {};
print_concepts("deq1", deq1);
std::list list1 {};
print_concepts("list1", list1);
std::forward_list fw_list1 {};
print_concepts("fw_list1", fw_list1);
std::set set1 {};
print_concepts("set1", set1);
std::unordered_set uno_set1 {};
print_concepts("uno_set1", uno_set1);
}
void Ch04_04_ex()
{
std::println("\n----- Ch04_04_ex1() -----");
Ch04_04_ex1();
}
Listing 4-4
示例 Ch04_04 – Ch04_04_ex1()
```

在清单 4-4 的顶部附近，模板函数 `print_concepts()` 包含用于打印容器参数 `ctr` 的迭代器概念的代码。该函数中的第一个代码块检查 `ctr` 的迭代器是否为 `const`。稍后将详细介绍这一点。接下来是一个名为 `mk_str()` 的 lambda 表达式，它为参数 `s1` 添加包围的 `{}`（`const` 迭代器）或 `[]`（非 `const` 迭代器）。`print_concepts()` 中的其余代码利用各种 C++20 迭代器概念来确定容器 `ctr` 的有效迭代器操作。

函数 `Ch04_04_ex1()` 使用不同类型的序列容器来应用 `print_concepts()`。它还使用容器 `std::set` 和 `std::unordered_set`（其迭代器是 `const`）来练习 `print_concepts()`。您将在第 7 章和第 8 章中了解更多关于这些容器类的信息。以下是示例 `Ch04_04` 的结果：

```
----- Results for example Ch04_04 -----
----- Ch04_04_ex1() -----
iterator concepts for str1:
[input] [forward] [bidirectional] [random access] [contiguous]
iterator concepts for arr1:
[input] [forward] [bidirectional] [random access] [contiguous]
iterator concepts for vec1:
[input] [forward] [bidirectional] [random access] [contiguous]
iterator concepts for deq1:
[input] [forward] [bidirectional] [random access]
iterator concepts for list1:
[input] [forward] [bidirectional]
iterator concepts for fw_list1:
[input] [forward]
iterator concepts for set1:
{input} {forward} {bidirectional}
iterator concepts for uno_set1:
{input} {forward} {bidirectional}
```

在本章前面，您看到了迭代器辅助函数`std::advance()`和`std::distance()`的典型用法。程序还可以使用`std::next()`和`std::prev()`将迭代器递增或递减`n`个计数（即，应用`n`次迭代器`operator++`或`operator--`）。与不返回任何内容的`std::advance()`不同，`std::next()`和`std::prev()`都返回一个更新后的迭代器。辅助函数`std::next()`可以与`std::input_iterator`迭代器参数一起使用，而`std::prev()`需要一个支持`std::iterator_bidirectional`的迭代器参数。

## 总结

以下是本章的关键学习要点：

*   模板类`std::deque`是一个模拟双端队列的序列容器。该类针对两端的元素插入和移除进行了优化，使其适用于需要 LIFO 或 FIFO 容器的用例。

*   模板类`std::list`是双向链表的抽象。该类支持在 front 端、中间和 back 端进行快速的常数时间插入和移除，无需复制或移动操作。`std::list`的实例不支持使用`operator[]`或`at()`进行随机访问。

*   模板类`std::forward_list`是单向链表的抽象，针对前端的常数时间插入和移除进行了优化。该类在时间和空间上都比`std::list`略高效，因为它仅支持使用前向迭代器进行遍历。类`std::forward_list`没有定义`size()`成员函数。

*   C++ 迭代器是指针的抽象。迭代器以独立于容器内部数据结构的方式，促进对容器执行类似指针的操作。

*   C++17 定义了六种支持不同操作能力的迭代器类别。C++20 定义了更全面的迭代器概念分类法，有助于改进编译器错误消息和模板特化。

```
脚注 1   2   3
```