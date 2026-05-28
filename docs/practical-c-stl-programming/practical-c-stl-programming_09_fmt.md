# 9. 容器适配器

本章讨论 STL 容器适配器，包括：

*   容器适配器入门

*   如何使用 `std::stack`

*   如何使用 `std::queue`

*   如何使用 `std::priority_queue`

*   扁平容器适配器

## 容器适配器入门

容器适配器是一种模板类，它重新利用 STL 序列容器类来提供特定功能。STL 包含两种容器适配器。第一种包括 `std::stack`、`std::queue` 和 `std::priority_queue` 类。这些久经考验的容器适配器定义了刻意简单直观的公共接口。第二种容器适配器包括 `std::flat_set`、`std::flat_multiset`、`std::flat_map` 和 `set::flat_multimap`。这些 C++23 类利用 STL 序列容器来提供与相应关联容器类（参见第 7 章）功能相似的行为，但在某些用例下性能更优。表 9-1 总结了这些容器适配器的几个显著区别。

表 9-1

STL 容器适配器

| 容器适配器 | 默认容器 | 可选容器 | 元素访问、插入和移除 |
| --- | --- | --- | --- |
| `std::stack<T>` | `std::deque<T>` | `std::vector<T>``std::list<T>` | `top(), push(), pop()` |
| `std::queue<T>` | `std::deque<T>` | `std::list<T>` | `front(), back(), push(), pop()` |
| `std::priority_queue<T>` | `std::vector<T>` | `std::deque<T>` | `top(), push(), pop()` |
| `std::flat_set<Key>` | `std::vector<Key>` | `std::deque<Key>` | 与 `std::set<Key>` 相同 |
| `std::flat_multiset<Key>` | `std::vector<Key>` | `std::deque<Key>` | 与 `std::multiset<Key>` 相同 |
| `std::flat_map<Key,T>` | `std::vector<Key>``std::vector<T>` | `std::deque<Key>``std::deque<T>` | 与 `std::map<Key,T>` 相同 |
| `std::flat_multimap<Key,T>` | `std::vector<Key>``std::vector<T>` | `std::deque<Key>``std::deque<T>` | 与 `std::multimap<Key,T>` 相同 |

在阅读本章其余部分时，请牢记以下几点：

*   如前所述，所有容器适配器都在内部操作序列容器；但是，它们*不是*序列容器。可以将它们视为底层序列容器的包装类，提供特定但有限的功能。

*   在表 9-1 中，标记为“默认容器”的列指定了适配器的默认底层序列容器，而“可选容器”列则显示了支持的替代方案。

*   对于大多数用例，默认序列容器提供了最佳性能。通常仅在特定数据类型能获得更好的元素插入或移除性能时，才指定可选容器。

*   函数无法访问适配器的底层序列容器。它必须使用公共接口函数。

*   迭代器不能用于访问 `std::stack`、`std::queue` 或 `std::priority_queue` 的元素。这意味着大多数 STL 算法无法与这些类一起使用。

## 使用 `std::stack`

`std::stack` 是一种容器适配器，通过 `push()` 和 `pop()` 操作提供后进先出（LIFO）功能。软件栈的一个常见视觉隐喻是一叠盘子。新盘子只能插入（压入）到这叠盘子的顶部，并且只有最顶部的盘子可以被移除（弹出）。这叠盘子内部的盘子是不可访问的。图 9-1 展示了一个使用 `std::deque` 作为其底层序列容器的 `std::stack` 的逻辑结构。该图还说明了 `push()` 和 `pop()` 操作的执行过程。

![](img/620057_1_En_9_Fig1_HTML.jpg)

**图 9-1** 容器适配器 `std::stack`

回顾表 9-1，`std::stack` 也可以使用 `std::vector` 或 `std::list` 作为其底层序列容器。这些容器以及 `std::deque` 定义了成员函数 `push_back()`、`pop_back()` 和 `back()`。容器适配器 `std::stack` 分别利用这些函数来实现其 `push()`、`pop()` 和 `top()` 操作。

清单 9-1-1 展示了示例 `Ch09_01_ex1()` 的源代码。此函数演示了如何使用 `std::stack` 执行基本操作。`Ch09_01_ex1()` 的开头代码块定义了一个名为 `print_words()` 的 lambda 表达式，它打印 `std::stack<std::string>` 的元素。在此函数中，表达式 `auto stk {words}` 通过拷贝构造了参数 `words` 的一个新实例。创建参数 `words` 副本的原因是适配器 `std::stack` 不支持迭代器，也没有定义任何允许直接访问其元素的公有成员函数。目前，打印 `std::stack` 元素的唯一直接方法是使用 `top()` 和 `pop()` 的序列。

```
//-------------------------------------------------------------------------
// Ch09_01_ex.cpp
//-------------------------------------------------------------------------
#include <iostream>
#include <deque>
#include <list>
#include <vector>
#include "Ch09_01.h"
#include "TowerOfHanoi.h"

void Ch09_01_ex1()
{
    // 打印单词的 lambda 表达式
    auto print_words = [](const char* msg, const std::stack<std::string>& words)
    {
        auto stk {words};
        std::println("{:s} (size = {:d})", msg, stk.size());
        while (!stk.empty())
        {
            // 使用 top() 和 pop()
            std::print("| {:s} ", stk.top());
            stk.pop();
        }
        std::println("|");
    };

    // 创建栈（std::stack 不支持初始化列表）
    const auto il1 = {"brought ...", "fathers", "our", "ago", "years", "and"};
    std::stack<std::string> words1(il1.begin(), il1.end());
    print_words("\nwords1 (初始值)", words1);

    // 使用 push 和 emplace
    words1.push("score");
    words1.emplace("four");
    print_words("\nwords1 (push 和 emplace 之后)", words1);

    // 创建栈（使用 std::deque 初始化的构造函数）
    const std::deque<std::string> deq2
    {"apple", "banana cream", "blueberry"};
    std::stack<std::string> words2(deq2);
    print_words("\nwords2 (初始值)", words2);

    // 使用 push_range
    std::stack<std::string> words3 {words2};
    print_words("\nwords3 (初始值)", words3);

    const auto il3 = {"cherry", "key lime", "peach", "pecan", "turtle"};
#ifdef __cpp_lib_containers_ranges
    words3.push_range(il3);
    print_words("\nwords3 (push_range 之后)", words3);
#else
    for (const auto& s : il3)
        words3.push(s);
    print_words("\nwords3 (push 操作之后)", words3);
#endif
}

清单 9-1-1
示例 Ch09_01 – Ch09_01_ex1()
```

## `std::stack` 容器适配器与汉诺塔算法

`print_words()` 中的下一个代码块使用 `while` 循环来打印 `stk` 的元素。如果 `stk` 包含零个元素，成员函数 `stk.empty()` 返回 `true`。随后的 `std::println()` 语句利用 `stk.top()` 来访问并打印 `stk` 的最顶层元素。接着是 `stk.pop()`，它从 `stk` 中移除最顶层的 `std::string`。你可能想知道为什么 `top()` 和 `pop()` 被定义为不同的函数，而不是一个结合了这两种操作的单一成员函数。定义一个 `top_and_pop()` 成员函数将需要执行元素拷贝操作，即使在只需要 `pop()` 的情况下也是如此。你总是可以定义一个自定义的 `top_and_pop()` 函数，稍后你将看到一个这样的例子。

在继续之前，有必要提一下，对空的 `std::stack` 使用 `top()` 或 `pop()` 会导致未定义行为。使用 `std::stack` 适配器的函数应始终使用 `empty()` 或 `size()` 进行适当的检查。如果检测到空栈是错误的，抛出一个异常也不是一个坏主意。

回到 `Ch09_01_ex1()` 的代码，`print_words()` 定义之后的第一个代码块实例化了一个名为 `words1` 的 `std::stack<std::string>` 适配器。请注意，此代码块定义了一个显式的文本字符串初始化列表；迭代器 `il1.begin()` 和 `il1.end()` 被传递给 `words1` 的构造函数。这样做的原因是适配器类 `std::stack` 不支持使用初始化列表进行对象构造（例如，`std::stack<std::string> stk {"one", "two"}` 是无效的）。在 `words1` 实例化之后，`Ch09_01_ex1()` 使用 `print_words()` 来打印其元素。

在下一个代码块中，语句 `words1.push("score")` 和 `words1.emplace("four")` 将另外两个元素压入 `words1`。接下来的代码块实例化了另一个名为 `words2` 的 `std::stack<std::string>` 适配器。请注意，这里将一个 `std::deque<std::string>` 类型的对象传递给了 `words2` 的构造函数。这是可能的，因为适配器 `words2` 的底层容器是一个 `std::deque<std::string>`。

`Ch09_01_ex1()` 的最后一个代码块演示了 `words2.push_range()`（C++ 23）的使用，它将 `il3` 的元素压入栈 `words3`。`il3` 的元素按照它们在初始化列表中出现的相同顺序被压入（即，先压入 `"cherry"`，然后是 `"key lime"`，等等）。当然，实际压入 `words3` 的元素是使用 `il3` 的 `const char*` 成员构造的 `std::string` 对象。

## 汉诺塔算法

栈使用的典型例子是著名的汉诺塔（TOH）算法。在此算法中，编号的圆盘必须使用一个中间柱子从源柱子移动到目标柱子。只有当圆盘的值小于目标柱子上最顶层圆盘的值时，才能将其移动到另一个柱子。圆盘也可以移动到一个空柱子上。图 9-2 更详细地说明了汉诺塔的柱子和圆盘排列。

![图 9-2：汉诺塔算法的柱子和圆盘排列](img/620057_1_En_9_Fig2_HTML.jpg)

汉诺塔算法通常从所有圆盘都在 `PegA` 上开始，如图 9-2 所示。如果圆盘数量是偶数，则 `PegC` 是最终目标；否则，是 `PegB`。将 *N* 个圆盘从 `PegA` 转移到目标柱子所需的移动次数是 2^(*N*) − 1。

## `TowerOfHanoi` 类

清单 9-1-2-1 展示了 `TowerOfHanoi` 类的源代码。在类声明的顶部附近，定义了一个名为 `uint_t` 的别名。这定义了圆盘的整数类型。函数 `TowerOfHanoi::run()` 是唯一的公有成员函数。此函数需要两个参数：圆盘数量和一个详细标志，该标志在执行期间启用栈转储和其他状态消息。别名 `peg_t` 是一个汉诺塔算法柱子，它对应于类型为 `std::stack<uint, std::vector<uint_t>>` 的容器适配器。适配器 `peg_t` 使用 `std::vector<uint_t>` 作为其底层容器，因为与 `std::deque<uint_t>` 相比，此序列容器在与 `uint_t` 这样的基本类型一起使用时通常更快。^((29)) 接下来声明了 `TowerOfHanoi` 类的私有成员函数。`TowerOfHanoi` 类的属性包括 `peg_t` 对象 `m_PegA`、`m_PegB` 和 `m_PegC`，以及一个名为 `m_Verbose` 的 `bool` 变量。

# 汉诺塔算法实现

## 代码实现

```cpp
//-------------------------------------------------------------------------
// TowerOfHanoi.h
//-------------------------------------------------------------------------
#ifndef TOWER_OF_HANOI_H_
#define TOWER_OF_HANOI_H_
#include <cstdint>
#include <stack>
#include <string>
class TowerOfHanoi
{
public:
    using uint_t = uint64_t;
    constexpr static uint_t s_NumDiscsMax {63};
    void run(uint_t num_discs, bool verbose);
private:
    using peg_t = std::stack<uint_t>;
    uint_t top_and_pop(peg_t& peg);
    void move_disc(peg_t& peg_from, peg_t& peg_to, const char* msg);
    void print_pegs();
    void print_peg(const char* msg, const peg_t& peg);

    peg_t m_PegA {};            // 源柱
    peg_t m_PegB {};            // 目标柱（圆盘数为奇数时）
    peg_t m_PegC {};            // 目标柱（圆盘数为偶数时）
    bool m_Verbose {};          // 若为 true，则打印状态信息
};
#endif
//-------------------------------------------------------------------------
// TowerOfHanoi.cpp
//-------------------------------------------------------------------------
#include <iostream>
#include "Common.h"
#include "TowerOfHanoi.h"

TowerOfHanoi::uint_t TowerOfHanoi::top_and_pop(peg_t& peg)
{
#ifdef _DEBUG
    if (peg.empty())
        throw std::runtime_error("peg stack is empty()");
#endif
    // 从柱子上弹出圆盘，并将值返回给调用者
    uint_t disc = peg.top();
    peg.pop();
    return disc;
}

void TowerOfHanoi::move_disc(peg_t& peg_from, peg_t& peg_to, const char* msg)
{
    // 移动圆盘
    uint_t disc = top_and_pop(peg_from);
    peg_to.push(disc);
    if (m_Verbose)
        std::println("{:s}", msg);
}

void TowerOfHanoi::print_pegs()
{
    print_peg("PegA", m_PegA);
    print_peg("PegB", m_PegB);
    print_peg("PegC", m_PegC);
}

void TowerOfHanoi::print_peg(const char* msg, const peg_t& peg)
{
    peg_t peg_temp {peg};
    std::print("{:s}:", msg);
    while (!peg_temp.empty())
        std::print("{:2d} ", top_and_pop(peg_temp));
    std::println("");
}

void TowerOfHanoi::run(uint_t num_discs, bool verbose)
{
    if (num_discs == 0 || num_discs > s_NumDiscsMax)
        throw std::runtime_error("invalid value - 'num_discs'");

    // num_moves = pow(2, num_discs) - 1
    // target_peg = 当 num_discs 为奇数/偶数时，分别为 PegB/PegC
    m_Verbose = verbose;
    uint_t num_moves = (uint_t(1) << num_discs) - 1;
    const char* target_peg = (num_discs % 2 == 1) ? "PegB" : "PegC";

    // 初始化：将所有圆盘放到源柱 m_PegA 上（从大到小）
    for (uint_t i {num_discs}; i >= 1; --i)
        m_PegA.push(i);

    std::println(
        "Start (num_discs: {:d}, num_moves: {:d}, target_peg: {:s})",
        num_discs, num_moves, target_peg);
    print_pegs();

    for (uint_t i {0}; i < num_moves; ++i)
    {
        if (m_Verbose)
            std::print("\nMove {:d} - ", i);

        if (i % 3 == 0)
        {
            if (!m_PegA.empty() && (m_PegB.empty() || m_PegA.top() < m_PegB.top()))
                move_disc(m_PegA, m_PegB, "PegA to PegB");
            else
                move_disc(m_PegB, m_PegA, "PegB to PegA");
        }
        else if (i % 3 == 1)
        {
            if (!m_PegA.empty() && (m_PegC.empty() || m_PegA.top() < m_PegC.top()))
                move_disc(m_PegA, m_PegC, "PegA to PegC");
            else
                move_disc(m_PegC, m_PegA, "PegC to PegA");
        }
        else
        {
            if (!m_PegB.empty() && (m_PegC.empty() || m_PegB.top() < m_PegC.top()))
                move_disc(m_PegB, m_PegC, "PegB to PegC");
            else
                move_disc(m_PegC, m_PegB, "PegC to PegB");
        }

        if (m_Verbose)
            print_pegs();
    }

    std::println(
        "\nStop (num_discs: {:d}, num_moves: {:d}, target_peg: {:s})",
        num_discs, num_moves, target_peg);
    print_pegs();
}
```
清单 9-1-2-1
示例 Ch09_02 – `TowerOfHanoi` 类

## 算法解释

清单 9-1-2-1 中还展示了类 `TowerOfHanoi` 的成员函数，其中第一个名为 `top_and_pop()`。顾名思义，该成员函数从 `peg_t` `peg` 中读取最顶部的圆盘，然后从 `peg` 中弹出该圆盘，并将其值返回给调用者。`TowerOfHanoi` 算法会执行多次取顶并弹出操作，因此定义一个将两个栈操作合并的单一函数是合理的。

下一个成员函数 `move_disc()` 将圆盘从 `peg_from` 转移到 `peg_to`。请注意，该成员函数利用了 `top_and_pop()`。适配器成员函数 `push()` 用于将取出的圆盘放置到 `peg_to` 上。

`TowerOfHanoi.cpp` 中的接下来两个函数 `print_pegs()` 和 `print_peg()` 执行打印操作。请注意，`print_peg()` 会实例化参数 `peg` 的一个本地副本，并且该对象利用 `top_and_pop()` 来打印 `peg` 上的圆盘。

TOH 圆盘移动算法的代码位于成员函数 `run()` 中。该函数的开头代码块执行必要的初始化。`run()` 中的第一个 `for` 循环将初始的一组圆盘放置在 `m_PegA` 上。第二个 `for` 循环执行圆盘移动。

从柱 X 到柱 Y 的合法移动需要满足以下条件：
- 柱 X 不能为空，并且
- 柱 Y 必须为空，或者柱 X 的最顶部圆盘必须小于柱 Y 的最顶部圆盘。

由于有三根柱子，因此只有三种不同的移动操作，如表 9-2 所述。

表 9-2 汉诺塔圆盘移动

| 迭代次数 | 可能的移动 |
| --- | --- |
| `i % 3 == 0` | 如果合法，将圆盘从 `m_PegA` 移动到 `m_PegB`；否则，将圆盘从 `m_PegB` 移动到 `m_PegA` |
| `i % 3 == 1` | 如果合法，将圆盘从 `m_PegA` 移动到 `m_PegC`；否则，将圆盘从 `m_PegC` 移动到 `m_PegA` |
| `i % 3 == 2` | 如果合法，将圆盘从 `m_PegB` 移动到 `m_PegC`；否则，将圆盘从 `m_PegC` 移动到 `m_PegB` |

清单 9-1-2-2 展示了示例函数 `Ch09_01_ex2()` 的源代码。该函数使用偶数和奇数圆盘数量来执行 `TowerOfHanoi::run()`。要观察实际的圆盘移动，请启用预处理器符号 `TOH_VERBOSE_TEST`，重新编译并执行。

```
//#define TOH_VERBOSE_TEST
void Ch09_01_ex2()
{
// 详细模式测试
#ifdef TOH_VERBOSE_TEST
TowerOfHanoi tow0 {};
TowerOfHanoi::uint_t num_discs0 {7};
std::println("\nbegin run0");
tow0.run(num_discs0, true);
#endif
// 使用偶数个圆盘
TowerOfHanoi tow1 {};
TowerOfHanoi::uint_t num_discs1 {20};
std::println("\nbegin run1");
tow1.run(num_discs1, false);
// 使用奇数个圆盘
TowerOfHanoi tow2 {};
TowerOfHanoi::uint_t num_discs2 {21};
std::println("\n\nbegin run2");
tow2.run(num_discs2, false);
}
清单 9-1-2-2
示例 Ch09_01 – Ch09_01_ex2()
```

以下是示例 Ch09_01 的结果：

```
----- Results for example Ch09_01 -----
----- Ch09_01_ex1() -----
words1 (initial values) (size = 6)
| and | years | ago | our | fathers | brought ... |
words1 (after push and emplace) (size = 8)
| four | score | and | years | ago | our | fathers | brought ... |
words2 (initial values) (size = 3)
| blueberry | banana cream | apple |
words3 (initial values) (size = 3)
| blueberry | banana cream | apple |
words3 (after push_range) (size = 8)
| turtle | pecan | peach | key lime | cherry | blueberry | banana cream | apple |
----- Ch09_01_ex2() -----
begin run1
Start (num_discs: 20, num_moves: 1048575, target_peg: PegC)
PegA: 1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20
PegB:
PegC:
Stop (num_discs: 20, num_moves: 1048575, target_peg: PegC)
PegA:
PegB:
PegC: 1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20
begin run2
Start (num_discs: 21, num_moves: 2097151, target_peg: PegB)
PegA: 1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21
PegB:
PegC:
Stop (num_discs: 21, num_moves: 2097151, target_peg: PegB)
PegA:
PegB: 1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21
PegC:
```

## 使用 std::queue

`std::queue` 是一种容器适配器，通过 `push()` 和 `pop()` 操作提供先进先出（FIFO）功能。与 `std::stack` 类似，`std::queue` 的公共接口非常简洁。图 9-3 展示了使用 `std::deque` 作为底层序列容器的 `std::queue` 的逻辑结构。该图还说明了 `std::queue::push()` 和 `std::queue::pop()` 的执行过程。

![](img/620057_1_En_9_Fig3_HTML.jpg)

### 图 9-3 容器适配器 `std::queue`

容器适配器函数 `std::queue::push()` 向队列末尾添加一个新元素，而 `std::queue::pop()` 则移除队列最前端的元素。函数还可以分别使用成员函数 `back()` 和 `front()` 读取 `std::queue` 的末尾或最前端元素。

使用 `std::queue` 与使用 `std::stack` 并没有太大区别。清单 9-2-1 展示了示例 `Ch09_02_ex1()` 的源代码。该函数中的第一个代码块利用 `std::deque<int>` 来初始化 `std::queue<int> queue1`。与 `std::stack` 类似，适配器 `std::queue` 不支持使用初始化列表进行构造函数初始化。接下来的代码块演示了如何使用 `push()` 和 `emplace()` 向 `queue1` 的末尾添加新元素。随后是一系列 `std::println()` 语句，展示了成员函数 `front()`、`back()`、`size()` 和 `empty()` 的用法。

```
//-------------------------------------------------------------------------
// Ch09_02_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include "Ch09_02.h"
#include "MT.h"
void Ch09_02_ex1()
{
const char* fmt = "{:4d}";
constexpr size_t epl_max {15};
// 创建队列（std::queue 不支持初始化列表）
std::deque x {10, 20, 30, 40};
std::queue queue1(x);
MT::print_queue("\nqueue1 (初始值):\n", queue1, fmt, epl_max);
// 使用 push() 和 emplace()
queue1.push(50);
queue1.emplace(60);
MT::print_queue("\nqueue1 (插入后):\n", queue1, fmt, epl_max);
// 使用 front()、back()、size() 和 empty()
std::println("\nqueue1.front(): {:d}", queue1.front());
std::println("queue1.back():  {:d}", queue1.back());
std::println("queue1.size():  {:d}", queue1.size());
std::println("queue1.empty(): {:s}", queue1.empty());
// 使用 pop()
queue1.pop();
queue1.pop();
MT::print_queue("\nqueue1 (pop 操作后):\n", queue1, fmt, epl_max);
// 使用关系运算符
std::queue queue2 {queue1};
MT::print_queue("\nqueue2 (初始值):\n", queue2, fmt, epl_max);
std::println("\nqueue1 == queue2: {:s}", queue1 == queue2);
std::println("queue1 != queue2: {:s}", queue1 != queue2);
std::println("queue1   queue2: {:s}", queue1 >  queue2);
std::println("queue1 >= queue2: {:s}", queue1 >= queue2);
}
清单 9-2-1
示例 Ch09_02 – Ch09_02_ex1()
```

在 `std::println()` 调用之后是 `queue2` 的定义。请注意，这个 `std::queue<int>` 对象是使用 `queue1` 的元素通过拷贝构造创建的。接下来是一系列六个 `std::println()` 调用，重点展示了 `std::queue` 关系运算符的使用。与其他容器关系运算符一样，这些运算符对 `queue1` 和 `queue2` 中对应的元素进行字典序比较。

下一个示例，如清单 9-2-2 所示，重点介绍了使用容器适配器 `std::queue` 的更多操作。在 `Ch09_02_ex2()` 的开头附近定义了别名 `queue_t`，它对应于类型为 `std::queue<std::string>` 的容器适配器。在接下来的代码块中，`queue_t queue1` 使用迭代器进行初始化。接受迭代器参数的 `std::queue` 构造函数重载是 C++23 的新特性。随后的代码块利用 `push_range()`（C++23）向 `queue2` 添加更多元素。在当前示例中，`push_range()` 使用 `il2` 的字符串高效地执行了多次 push 操作。`Ch09_02_ex2()` 的最后一个代码块利用 `swap()` 交换了 `queue1` 和 `queue2` 的元素。

```cpp
void Ch09_02_ex2()
{
const char* fmt = "{:20s}";
constexpr size_t epl_max {4};
using queue_t = std::queue;
const auto il1 = {"apple", "banana cream",
"blueberry", "cherry", "key lime", "peach", "pecan", "turtle"};
// 初始化 queue1（构造函数是 C++23）
#ifdef __cpp_lib_adaptor_iterator_pair_constructor
queue_t queue1(il1.begin(), il1.end());
#else
queue_t queue1 {};
for (auto s : il1)
queue1.push(s);
#endif
MT::print_queue("\nqueue1 (初始值):\n", queue1, fmt, epl_max);
// 初始化 queue2（push_range 是 C++23）
const auto il2 = {"pumpkin", "raspberry", "custard", "coconut cream",
"lemon meringue", "strawberry"};
queue_t queue2 {};
#ifdef __cpp_lib_containers_ranges
queue2.push_range(il2);
MT::print_queue("\nqueue2 (使用 push_range):\n", queue2, fmt, epl_max);
#else
for (const auto& s : il2)
queue2.push(s);
MT::print_queue("\nqueue2 (使用 push 操作):\n", queue2, fmt, epl_max);
#endif
// 交换 queue1 和 queue2
queue1.swap(queue2);
MT::print_queue("\nqueue1 (交换后):\n", queue1, fmt, epl_max);
MT::print_queue("\nqueue2 (交换后):\n", queue2, fmt, epl_max);
}
清单 9-2-2
示例 Ch09_02 – Ch09_02_ex2()
```

以下是示例 Ch09_02 的结果：

```
----- 示例 Ch09_02 的结果 -----
----- Ch09_02_ex1() -----
queue1 (初始值):
10  20  30  40
queue1 (插入后):
10  20  30  40  50  60
queue1.front(): 10
queue1.back():  60
queue1.size():  6
queue1.empty(): false
queue1 (pop 操作后):
30  40  50  60
queue2 (初始值):
30  40  50  60
queue1 == queue2: true
queue1 != queue2: false
queue1   queue2: false
queue1 >= queue2: true
----- Ch09_02_ex2() -----
queue1 (初始值):
apple               banana cream        blueberry           cherry
key lime            peach               pecan               turtle
queue2 (使用 push_range):
pumpkin             raspberry           custard             coconut cream
lemon meringue      strawberry
queue1 (交换后):
pumpkin             raspberry           custard             coconut cream
lemon meringue      strawberry
queue2 (交换后):
apple               banana cream        blueberry           cherry
key lime            peach               pecan               turtle
```

## 使用 `std::priority_queue`

`std::priority_queue` 是另一种类似队列的容器适配器。`std::queue` 与 `std::priority_queue` 的主要区别在于，后者使用比较函数对其元素进行排序。`std::priority_queue` 的默认比较函数对象是 `std::less<>`。请注意，适配器 `std::priority_queue` 应用此函数对象以*降序*排列其元素。换句话说，最前面的元素是最大的。^(³⁰) 若要以*升序*排列优先队列的元素（即最小的元素在最前面），可以像你即将看到的那样，使用函数对象 `std::greater<>` 来声明 `std::priority_queue`。图 9-4 描绘了 `std::priority_queue` 的逻辑结构。该图还说明了成员函数 `push()` 和 `pop()` 的执行过程。

![图 9-4 容器适配器 `std::priority_queue`](img/620057_1_En_9_Fig4_HTML.jpg)

`std::priority_queue` 的默认底层序列容器是 `std::vector`。你可以将其更改为 `std::deque`。`std::priority_queue` 的元素以堆的形式排列。堆是一种树状数据结构，能够最优地排列一组元素。堆通常被用来实现高效的排序算法和优先队列。对于当前示例，无需理解堆的算法机制。你将在第 12 章中了解更多关于这种数据结构的内容。

清单 9-3-1-1 展示了 `RegPolygon` 类的源代码。你将在本节中学习的 `std::priority_queue` 示例将使用此类。`RegPolygon` 类也会在后续章节中使用。

## RegPolygon.h
```cpp
//-------------------------------------------------------------------------
// RegPolygon.h
//-------------------------------------------------------------------------
#ifndef REG_POLYGON_H_
#define REG_POLYGON_H_
#include <format>
#include <string>
#include <vector>

class RegPolygon
{
friend struct std::formatter;
static constexpr int NumSidesDef = 3;
static constexpr double Radius1Def = 1.0;

public:
RegPolygon() { calc_values(NumSidesDef, Radius1Def); }
RegPolygon(int num_sides, double radius1) { calc_values(num_sides, radius1); }

// 访问器
int NumSides() const { return m_NumSides; }
double Radius1() const { return m_Radius1; };
double SideLength() const { return m_SideLength; }
double Radius2() const { return m_Radius2; };
double Perimeter() const { return m_Perimeter; };
double VertexAngle() const { return m_VertexAngle; };
double Area() const { return m_Area; };

void set(int num_sides, double radius1) { calc_values(num_sides, radius1); }

// 关系运算符
friend auto operator<=>(const RegPolygon& rp1, const RegPolygon& rp2)
{ return rp1.m_Area <=> rp2.m_Area; }
friend bool operator==(const RegPolygon& rp1, const RegPolygon& rp2)
{ return rp1.m_Area == rp2.m_Area; }

// 公有成员函数
static std::vector<RegPolygon> get_random_polygons(size_t num_polygons,
unsigned int rng_seed1, unsigned int rng_seed2);
static std::string title_str();

private:
void calc_values(int num_sides, double radius1);
std::string to_str() const;

// RegPolygon 属性
int m_NumSides {};
double m_Radius1 {};        // 内切圆半径
double m_SideLength {};
double m_Radius2 {};        // 外接圆半径
double m_Perimeter {};
double m_VertexAngle {};    // 图中标记为 theta
double m_Area {};
};

// 类 RegPolygon 的格式化器
template <> struct std::formatter<RegPolygon> : std::formatter<std::string>
{
constexpr auto parse(std::format_parse_context& pc)
{ return pc.begin(); }

auto format(const RegPolygon& rp, std::format_context& fc) const
{ return std::format_to(fc.out(), "{}", rp.to_str()); }
};

#endif
```

## RegPolygon.cpp
```cpp
//-------------------------------------------------------------------------
// RegPolygon.cpp
//-------------------------------------------------------------------------
#include <cmath>
#include <format>
#include <iostream>
#include <random>
#include <string>
#include <vector>
#include "RegPolygon.h"
#include "MTH.h"

std::vector<RegPolygon> RegPolygon::get_random_polygons(size_t num_polygons,
unsigned int rng_seed1, unsigned int rng_seed2)
{
std::mt19937 rng_num_sides {rng_seed1};
std::uniform_int_distribution<int> dist_num_sides {3, 30};
std::mt19937 rng_radius {rng_seed2};
std::uniform_real_distribution<double> dist_radius {0.5, 25.0};

std::vector<RegPolygon> polygons {};
for (size_t i = 0; i < num_polygons; i++)
{
int num_sides = dist_num_sides(rng_num_sides);
double radius = dist_radius(rng_radius);
polygons.push_back(RegPolygon(num_sides, radius));
}
return polygons;
}

std::string RegPolygon::title_str()
{
return "    n,      r1,   side,   radius,   peri,    theta,     area";
}

void RegPolygon::calc_values(int num_sides, double radius1)
{
m_NumSides = num_sides;
m_Radius1 = radius1;
m_SideLength = 2.0 * radius1 * std::tan(MTH::deg_to_rad(180.0 / m_NumSides));
m_Perimeter = m_NumSides * m_SideLength;
m_VertexAngle = 360.0 / (m_NumSides) * 180.0;
m_Radius2 = 0.5 * m_SideLength
* MTH::csc(MTH::deg_to_rad(180.0 / m_NumSides));
m_Area = m_NumSides * m_Radius1 * m_Radius1
* std::tan(MTH::deg_to_rad(180.0 / m_NumSides));
}

std::string RegPolygon::to_str() const
{
std::string s {};
std::format_to(std::back_inserter(s), "[{:4d}, ", m_NumSides);
std::format_to(std::back_inserter(s), "{:9.3f} | ", m_Radius1);
std::format_to(std::back_inserter(s), "{:9.3f}, ", m_SideLength);
std::format_to(std::back_inserter(s), "{:9.3f}, ", m_Radius2);
std::format_to(std::back_inserter(s), "{:9.3f}, ", m_Perimeter);
std::format_to(std::back_inserter(s), "{:9.3f}, ", m_VertexAngle);
std::format_to(std::back_inserter(s), "{:9.3f}]", m_Area);
return s;
}
```

清单 9-3-1-1
示例 Ch09_03 – 类 `RegPolygon`

清单 9-3-1-1 的第一部分展示了类 `RegPolygon` 的声明。对于本节中的示例，这里需要注意两个细节。首先，`operator<=>` 和 `operator==` 使用属性 `m_Area` 进行比较。其次，`RegPolygon` 的参数化构造函数需要两个参数值：`num_sides` 和（内切圆半径）`radius1`。成员函数 `calc_values()` 利用这些值来计算正多边形的外接圆半径、边长、周长、顶角和面积。图 9-5 展示了一个六边形正多边形及其内切圆和外接圆。

![img/620057_1_En_9_Fig5_HTML.jpg](img/620057_1_En_9_Fig5_HTML.jpg)
图 9-5 六边形正多边形

同样在清单 9-3-1-1 中展示的文件 `RegPolygon.cpp`，包含了 `calc_values()` 的实际代码。该文件还包含了使用 `std::println()` 打印 `RegPolygon` 对象属性所需的必要代码。成员函数 `get_random_polygons()` 将在后续章节中使用，它通过为 `num_sides` 和 `radius1` 使用随机值来生成一个 `std::vector<RegPolygon>` 类型的正多边形向量。

示例函数 `Ch09_03_ex1()` 如清单 9-3-1-2 所示，其执行始于创建一个名为 `polygons1` 的 `std::priority_queue<RegPolygon>`。请注意，与 `std::stack` 和 `std::queue` 类似，类 `std::priority_queue` 不支持构造函数初始化列表，这就是 `polygons1` 的构造函数使用迭代器参数的原因。创建 `polygons1` 之后，调用 `MT::print_priority_queue()`（参见 `Common/MT.h`）来打印其元素。如果你提前浏览结果部分，会注意到 `polygons1` 中的 `RegPolygon` 对象按面积从大到小排序。

```cpp
//-------------------------------------------------------------------------
// Ch09_03_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include "Ch09_03.h"
#include "MT.h"
#include "RegPolygon.h"
void Ch09_03_ex1()
{
const char* fmt = "{}";
constexpr size_t epl_max {1};
// 创建 RegPolygon 的优先队列
// RegPolygon::operator 使用面积进行比较
const auto il1 =
{RegPolygon {3, 1.0}, RegPolygon {4, 3.0}, RegPolygon {5, 2.0}};
std::priority_queue polygons1(il1.begin(), il1.end());
std::println("{:s}", RegPolygon::title_str());
MT::print_priority_queue("\npolygons1 (初始值):\n",
polygons1, fmt, epl_max);
// 添加更多多边形
polygons1.push(RegPolygon {6, 4.0});
polygons1.push(RegPolygon {4, 8.0});
polygons1.emplace(RegPolygon {8, 5.0});
polygons1.emplace(RegPolygon {10, 3.0});
MT::print_priority_queue("\npolygons1 (执行 push/emplace 操作后):\n",
polygons1, fmt, epl_max);
std::println("\npolygons1.size(): {}", polygons1.size());
std::println("\npolygons1.top():\n{}", polygons1.top());
// 移除元素
polygons1.pop();
polygons1.pop();
MT::print_priority_queue("\npolygons1 (执行 pop 操作后):\n",
polygons1, fmt, epl_max);
std::println("\npolygons1.size(): {}", polygons1.size());
std::println("\npolygons1.top():\n{}", polygons1.top());
}
```

清单 9-3-1-2 示例 `Ch09_03` – `Ch09_03_ex1()`

下一个代码块演示了如何使用成员函数 `push()` 和 `emplace()` 向 `polygons1` 添加更多多边形。在执行每次 `push()` 或 `emplace()` 调用期间，新的 `RegPolygon` 对象会被插入到 `polygons1` 中，并且内部堆会被调整以维持按面积从大到小的正确排序，如结果部分所示。随后的两次 `std::println()` 调用演示了 `size()` 和 `top()` 的用法。前者返回 `polygons1` 中的元素数量，而 `top()` 返回最前面的（最大的）元素。对空的 `std::priority_queue` 调用 `top()` 或 `pop()` 会导致未定义行为。`Ch09_03_ex1()` 的最后一个代码块重点展示了 `pop()` 的用法，它从 `polygons1` 中移除最前面的元素。

清单 9-3-2 展示了示例 `Ch09_03_ex2()` 的源代码。在此函数开始之前有几个别名定义。请注意，类型 `pq_t` 是一个 `std::priority_queue`，它持有 `RegPolygon` 对象。此外，函数对象 `std::greater<RegPolygon>` 被用于对 `pq_t` 的元素进行排序，这意味着最前面的元素将包含面积最小的 `RegPolygon` 对象。

```cpp
// 自定义优先队列的类型别名
using value_t = RegPolygon;
using container_t = std::deque;
using cmp_t = std::greater;
using pq_t = std::priority_queue;
void Ch09_03_ex2()
{
const char* fmt = "{}";
constexpr size_t epl_max {1};
// 创建 RegPolygon 的优先队列
// 使用 push_range 添加多边形
pq_t polygons1 {};
const auto il1 = {RegPolygon {3, 1.0}, RegPolygon {4, 3.0},
RegPolygon {5, 2.0}, RegPolygon {6, 4.0}};
#ifdef __cpp_lib_containers_ranges
polygons1.push_range(il1);
#else
for (const auto rp : il1)
polygons1.push(rp);
#endif
std::println("{:s}", RegPolygon::title_str());
MT::print_priority_queue("\npolygons1 (初始值):\n",
polygons1, fmt, epl_max);
// 添加更多多边形
polygons1.emplace(RegPolygon {3, 0.5});
polygons1.emplace(RegPolygon {10, 0.25});
polygons1.emplace(RegPolygon {12, 0.0125});
MT::print_priority_queue("\npolygons1 (执行 emplace 操作后):\n",
polygons1, fmt, epl_max);
// 移除元素
polygons1.pop();
polygons1.pop();
MT::print_priority_queue("\npolygons1 (执行 pop 操作后):\n",
polygons1, fmt, epl_max);
}
```

清单 9-3-2 示例 `Ch09_03` – `Ch09_03_ex2()`

`Ch09_03_ex2()` 的开头代码块使用了 `push_range()`（C++23）向 `polygons1` 添加元素。请注意在结果部分，`polygons1` 的元素按面积升序排列。随后的代码块使用 `emplace()` 向 `polygons1` 添加更多 `RegPolygon` 对象。`Ch09_03_ex2()` 的最后一个代码块执行了两次成员函数 `pop()`，以从 `polygons1` 中移除两个面积最小的 `RegPolygon` 对象。以下是示例 `Ch09_03` 的结果：

# 示例 `Ch09_03` 的结果

## `Ch09_03_ex1()`

```
边数     半径 1     边长      半径 2     周长     顶角       面积
==========================================================================
polygons1 (初始值):
[   4,     3.000 |     6.000,     4.243,    24.000,    90.000,    36.000]
[   5,     2.000 |     2.906,     2.472,    14.531,   108.000,    14.531]
[   3,     1.000 |     3.464,     2.000,    10.392,    60.000,     5.196]
polygons1 (执行 push/emplace 操作后):
[   4,     8.000 |    16.000,    11.314,    64.000,    90.000,   256.000]
[   8,     5.000 |     4.142,     5.412,    33.137,   135.000,    82.843]
[   6,     4.000 |     4.619,     4.619,    27.713,   120.000,    55.426]
[   4,     3.000 |     6.000,     4.243,    24.000,    90.000,    36.000]
[  10,     3.000 |     1.950,     3.154,    19.495,   144.000,    29.243]
[   5,     2.000 |     2.906,     2.472,    14.531,   108.000,    14.531]
[   3,     1.000 |     3.464,     2.000,    10.392,    60.000,     5.196]
polygons1.size(): 7
polygons1.top():
[   4,     8.000 |    16.000,    11.314,    64.000,    90.000,   256.000]
polygons1 (执行 pop 操作后):
[   6,     4.000 |     4.619,     4.619,    27.713,   120.000,    55.426]
[   4,     3.000 |     6.000,     4.243,    24.000,    90.000,    36.000]
[  10,     3.000 |     1.950,     3.154,    19.495,   144.000,    29.243]
[   5,     2.000 |     2.906,     2.472,    14.531,   108.000,    14.531]
[   3,     1.000 |     3.464,     2.000,    10.392,    60.000,     5.196]
polygons1.size(): 5
polygons1.top():
[   6,     4.000 |     4.619,     4.619,    27.713,   120.000,    55.426]
```

## `Ch09_03_ex2()`

```
边数     半径 1     边长      半径 2     周长     顶角       面积
==========================================================================
polygons1 (初始值):
[   3,     1.000 |     3.464,     2.000,    10.392,    60.000,     5.196]
[   5,     2.000 |     2.906,     2.472,    14.531,   108.000,    14.531]
[   4,     3.000 |     6.000,     4.243,    24.000,    90.000,    36.000]
[   6,     4.000 |     4.619,     4.619,    27.713,   120.000,    55.426]
polygons1 (执行 emplace 操作后):
[  12,     0.013 |     0.007,     0.013,     0.080,   150.000,     0.001]
[  10,     0.250 |     0.162,     0.263,     1.625,   144.000,     0.203]
[   3,     0.500 |     1.732,     1.000,     5.196,    60.000,     1.299]
[   3,     1.000 |     3.464,     2.000,    10.392,    60.000,     5.196]
[   5,     2.000 |     2.906,     2.472,    14.531,   108.000,    14.531]
[   4,     3.000 |     6.000,     4.243,    24.000,    90.000,    36.000]
[   6,     4.000 |     4.619,     4.619,    27.713,   120.000,    55.426]
polygons1 (执行 pop 操作后):
[   3,     0.500 |     1.732,     1.000,     5.196,    60.000,     1.299]
[   3,     1.000 |     3.464,     2.000,    10.392,    60.000,     5.196]
[   5,     2.000 |     2.906,     2.472,    14.531,   108.000,    14.531]
[   4,     3.000 |     6.000,     4.243,    24.000,    90.000,    36.000]
[   6,     4.000 |     4.619,     4.619,    27.713,   120.000,    55.426]
```

# 扁平容器适配器

ISO C++23 标准规定了四种新的扁平容器适配器：`std::flat_set`、`std::flat_multiset`、`std::flat_map` 和 `std::flat_multimap`。这些适配器类的公共接口与你在第 7 章中学习的相应关联容器大致相同。

## 扁平容器适配器与关联容器的主要区别

*   扁平容器适配器的元素通常存储在 `std::vector` 或 `std::deque` 中。关联容器的元素则使用红黑树来维护。

*   扁平容器适配器的元素插入和移除操作具有（最坏情况下的）线性复杂度；关联容器则具有对数复杂度。

*   扁平容器适配器的迭代器是随机访问迭代器；关联容器的迭代器是双向迭代器。

*   在扁平容器适配器中搜索一个元素，可能比使用关联容器搜索同一元素更快。

*   扁平容器适配器比其对应的关联容器消耗更少的内存。

## 适用场景与性能优势

扁平容器适配器最适合于频繁进行元素搜索而插入和/或移除操作较少的用例。其主要原因是，由于默认的底层序列容器是 `std::vector`（对于 `std::deque`，相邻元素的簇通常也存储在连续内存中），扁平容器适配器的元素存储在连续内存中。这提高了处理器缓存的利用率（减少了缓存未命中），直接影响搜索性能。

## 编译器支持情况

在我撰写本文时，主流 C++ 编译器均不支持扁平容器适配器。希望这种情况能尽快改变，以便能够使用多种真实世界的数据类型来证实扁平容器适配器假定的搜索优势。

# 本章小结

以下是本章的关键学习要点：

*   `std::stack` 容器适配器通过 `std::stack::push()` 和 `std::stack::pop()` 提供后进先出功能。可以使用 `std::stack::top()` 访问栈顶元素。

*   `std::queue` 容器适配器通过 `std::queue::push()` 和 `std::queue::pop()` 提供先进先出功能。你可以使用 `std::queue::front()` 或 `std::queue::back()` 访问 `std::queue` 的第一个或最后一个元素。

*   `std::priority_queue` 容器适配器是一种类似队列的实体，它使用比较函数对其元素进行排序。默认的比较函数是 `std::less<>`。`std::priority_queue` 使用此函数按降序排列其元素（即最前面的元素最大）。你可以使用 `std::greater<>` 按升序排列 `std::priority_queue` 的元素。
*   C++23 标准定义了一组新的扁平容器适配器：`std::flat_set`、`std::flat_multiset`、`std::flat_map` 和 `std::flat_multimap`。与其对应的关联容器不同，每个扁平容器适配器将其元素维护在一个序列容器中。扁平容器适配器最适合于相对于插入和/或移除操作而言，频繁执行元素搜索的用例。

脚注 1   2   3