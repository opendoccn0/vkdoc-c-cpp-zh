# 3. 序列容器 – 第 1 部分

本章介绍序列容器，包括：

*   序列容器概述
*   如何使用 `std::array`
*   如何使用 `std::vector`
*   使用 `std::array` 和 `std::vector` 的其他算法

本章的讨论和源代码示例阐述了类 `std::array` 和 `std::vector` 的典型用法。你将在后续章节中学习这些类的更多示例。

## 序列容器概述

序列容器用于组织有限个对象（或元素）的集合，其中所有对象必须属于同一类型。序列容器内对象的排列顺序是线性的，并由程序逻辑决定。表 3-1 总结了 STL 的五种序列容器类。

表 3-1：STL 序列容器类

| 序列容器 | 描述 | 关键特性 |
| :--- | :--- | :--- |
| `std::array` | 固定大小的对象集合 | 不支持插入或删除操作 |
| `std::vector` | 大小可调整的对象集合 | 最常用的容器；最适合在容器末尾进行插入和删除操作 |
| `std::deque` | 双端队列 | 类似于 `std::vector`，但针对容器开头和末尾的快速插入与删除进行了优化 |
| `std::list` | 双向链表的抽象 | 针对容器内任意位置的常数时间插入与删除进行了优化 |
| `std::forward_list` | 单向链表的抽象 | 类似于 `std::list`，但仅支持前向遍历 |

在本章中，你将学习如何使用 `std::array` 和 `std::vector`。第 4 章将介绍表 3-1 中提到的其他序列容器类。

## 使用 std::array

STL 类 `std::array` 是一个实现了固定大小数组的序列容器。它通常被用作 C 风格数组的更安全替代品。`std::array` 的实例封装了一块连续的内存区域和一个大小属性，如图 3-1 所示。与 C 风格数组相比，`std::array` 提供了几个值得注意的优势。首先，元素数量被整合到了对象内部。其次，`std::array` 的公共接口便于使用许多 STL 算法。`std::array` 的实例也可以像 C 风格数组那样使用。例如，可以使用 `operator[]` 访问 `std::array` 中的元素。

![](img/620057_1_En_3_Fig1_HTML.jpg)

图 3-1：序列容器 `std::array`

清单 3-1-1 中的源代码演示了类 `std::array` 的基本用法。函数 `Ch03_01_ex1()` 的第一条语句 `std::array<int, 9> x_vals {100, 200, 300, 400, 500, 600, 700, 800, 900}` 定义了一个包含九个 `int` 类型元素的 `std::array`，其初始值与初始化列表中的值相对应。请注意，`std::array` 的模板参数列表需要两个项：对象类型和数组元素数量。元素数量必须是编译时常量。

```cpp
//-----------------------------------------------------------------------
// Ch03_01_ex.cpp
//-------------------------------------------------------------------------
#include <array>
#include <print>
#include <cstddef>
#include <iterator>
#include <algorithm>
#include <iostream>
#include <string>
#include "Ch03_01.h"
#include "MT.h"
#include "RN.h"
void Ch03_01_ex1()
{
std::array x_vals {100, 200, 300, 400, 500, 600, 700, 800, 900};
// 使用 operator[] 打印 x_vals 的元素
std::println("\narray x_vals: ");
for (size_t i = 0; i < x_vals.size(); ++i)
std::print("{:6d} ", x_vals[i]);
std::println("");
std::println("x_vals.size(): {:d}", x_vals.size());
// 使用 at()
//  x_vals.at(42) *= 10;      // 无效索引，会抛出异常
// 使用前向迭代器打印 x_vals 的元素
std::println("\narray x_vals: ");
for (auto iter = x_vals.begin(); iter != x_vals.end(); ++iter)
std::print("{:6d} ", *iter);
std::println("");
// 使用反向迭代器打印 x_vals 的元素
std::println("\nx_vals (reversed): ");
for (auto iter = x_vals.rbegin(); iter != x_vals.rend(); ++iter)
std::print("{:6d} ", *iter);
std::println("");
}
```

清单 3-1-1：示例 Ch03_01 – `Ch03_01_ex1()`

下一个代码块使用 `for` 循环打印 `x_vals` 的元素。注意，`x_vals.size()` 用于获取 `x_vals` 中的元素数量。同时，请注意，`x_vals` 的元素是使用 `std::array::operator[]` 引用的，就像 C 风格数组一样。你也可以使用 `std::array::at()` 来引用元素。`operator[]` 和 `at()` 之间的区别在于，如果提供的索引无效（即 `index >= size()`），后者会抛出异常。你可以通过移除语句 `x_vals.at(42) *= 10` 前面的注释并执行代码来观察这一点。

`Ch03_01_ex1()` 中的下一个代码块使用前向迭代器来打印 `x_vals` 的元素。回顾第 1 章的讨论，迭代器是指针的泛化。迭代器常用于访问容器中的元素。`for` 循环的初始化语句使用 `x_vals.begin()` 来获取指向 `x_vals` 第一个元素的迭代器。`for` 循环的条件部分将 `iter` 与 `x_vals.end()` 进行比较。如果 `iter` 等于 `x_vals.end()`，则 `for` 循环终止。成员函数 `end()` 返回一个指向数组最后一个元素之后“元素”的值，如图 3-2 所示。`end()` 返回的迭代器值应仅用于执行循环终止测试；绝不应对其进行解引用。表达式 `++iter` 更新 `iter`，使其指向 `x_vals` 中的下一个元素。更新迭代器时通常使用前缀 `operator++`，因为它通常比后缀版本更快。

![](img/620057_1_En_3_Fig2_HTML.jpg)

图 3-2：使用 `std::array` 前向迭代器

在迭代器 `for` 循环中，请注意 `std::print()` 使用表达式 `*iter` 来解引用（访问）`x_vals` 的当前元素。务必牢记，虽然迭代器的使用方式常常模仿原生指针，但它们并非指针。迭代器是支持类似指针操作（如 `*`、`++`、`--` 等）的类型，以便以统一的方式访问各种容器类型。C++ 定义了多种具有不同操作能力的迭代器类别。你将在第 4 章中了解更多关于迭代器和迭代器类别的知识。

`Ch03_01_ex1()` 中的最后一个代码块使用反向迭代器以相反的顺序打印 `x_vals` 的元素。成员函数 `rbegin()` 和 `rend()` 是 `begin()` 和 `end()` 的反向迭代器对应物，如图 3-3 所示。

![](img/620057_1_En_3_Fig3_HTML.jpg)

图 3-3：使用 `std::array` 反向迭代器

清单 3-1-2 展示了函数 `Ch03_01_ex2()` 的源代码，该函数利用前向迭代器修改 `std::array` 的元素。`Ch03_01_ex2()` 的初始代码块使用函数 `begin()` 和 `end()` 初始化并打印 `std::array<long, 10> x_vals` 的值，这与函数 `Ch03_01_ex1()` 类似。接下来的 `for` 循环使用前向迭代器对 `x_vals` 中的每个元素执行算术运算。注意表达式 `*iter += 5` 的使用，它将 `iter` “指向”的 `x_vals` 元素加五。

# 示例 Ch03_01

## 代码清单 3-1-2：函数 `Ch03_01_ex2()`

```cpp
void Ch03_01_ex2()
{
// 创建数组 x_vals 并打印元素
std::array x_vals {10, 20, 30, 40, 50, 60, 70, 80, 90, 100};
std::println("\nx_vals (original values): ");
for (auto iter = x_vals.begin(); iter != x_vals.end(); ++iter)
std::print("{:6d} ", *iter);
std::println("");
// 使用前向迭代器为 x_vals[i] 的每个元素加 5
for (auto iter = x_vals.begin(); iter != x_vals.end(); ++iter)
*iter += 5;
// 打印修改后的元素
std::println("\nx_vals (after adds): ");
for (auto iter = x_vals.begin(); iter != x_vals.end(); ++iter)
std::print("{:6d} ", *iter);
std::println("");
}
```

## 函数 `Ch03_01_ex3()`

函数 `Ch03_01_ex3()`（如代码清单 3-1-3 所示）使用前向迭代器，对两个类型为 `std::array<double, 8>` 的容器执行算术运算。该函数首先定义了容器 `std::array<double, 8> radii`。接下来的语句 `std::array<double, radii.size()> areas {}` 定义了另一个 `double` 类型的数组，其大小与 `radii` 相同。此处允许将 `radii.size()` 用作 `areas` 的大小参数，因为它是一个可在编译时求值的 `constexpr` 函数。`areas` 声明中包含的空初始化列表 `{}` 确保了数组的每个元素都被初始化为零。

```cpp
void Ch03_01_ex3()
{
using namespace std::numbers;
std::array radii {1.0, 1.4, 2.0, 2.8, 4.0, 5.6, 8.0, 11.0};
std::array areas {};
// 使用迭代器执行算术运算
auto iter_a = areas.begin();
for (auto iter_r = radii.begin(); iter_r != radii.end(); ++iter_r, ++iter_a)
*iter_a = pi * *iter_r * *iter_r;
// 打印结果
std::println("radius            area\n{:s}", std::string(25, '='));
iter_a = areas.begin();
for (auto iter_r = radii.begin(); iter_r != radii.end(); ++iter_r, ++iter_a)
std::println("{:6.1f} {:15.6f}", *iter_r, *iter_a);
}
```

下一个代码块以表达式 `auto iter_a = areas.begin()` 开头，该表达式将迭代器 `iter_a` 初始化为 `areas` 的起始位置。随后的 `for` 循环利用前向迭代器，使用 `radii` 中的值计算圆的 `areas`。请注意，`for` 循环的迭代表达式同时更新了 `iter_r` 和 `iter_a`。`Ch03_01_ex3()` 的最后一个代码块打印了数组 `radii` 和 `areas` 的值。

## 函数 `Ch03_01_ex4()`

代码清单 3-1-4 展示了函数 `Ch03_01_ex4()` 的代码，该函数利用预定义的 STL 算法对 `std::array` 的元素进行求和。`Ch03_01_ex4()` 的第一个代码块利用模板函数 `RN::fill_ctr()`（位于 `Common/RN.h` 中）用随机数填充容器 `arr1`。你将在第 18 章中了解 STL 的随机数类和函数。对于当前示例，只需理解 `RN::fill_ctr()` 使用一种分布模型来填充 `arr1`，该模型从区间 `[rng_min, rng_max]` 中均匀地选择随机数。值 `rng_seed` 用于为底层的随机数引擎提供种子。

```cpp
void Ch03_01_ex4()
{
constexpr size_t n {20};
constexpr int rng_min {1};
constexpr int rng_max {1000};
constexpr unsigned int rng_seed {3};
// 用随机值填充 arr1
std::array arr1;
RN::fill_ctr(arr1, rng_min, rng_max, rng_seed);
// 打印 arr1 的元素
const char* fmt = "{:7d}";
constexpr size_t epl_max {10};
MT::print_ctr("\nelements of arr1:\n", arr1, fmt, epl_max);
// 使用迭代器对 arr1 的元素求和
int sum1 {};
for (auto iter = arr1.begin(); iter != arr1.end(); ++iter)
sum1 += *iter;
std::println("sum1: {:d}", sum1);
// 使用 std::accumulate() 对 arr1 的元素求和
int sum2 = std::accumulate(arr1.begin(), arr1.end(), 0);
std::println("sum2: {:d}", sum2);
}
```

`Ch03_01_ex4()` 中的下一个代码块使用 `MT::print_ctr()`（位于 `Common/MT.h` 中）打印容器 `arr1` 的元素。此函数所需的参数包括一条消息文本字符串、容器、格式说明符（`fmt`）以及每行最大元素数（`epl_max`）。在后续内容中，大多数源代码示例将使用 `MT::print_ctr()` 或命名空间 `MT` 中定义的其他打印函数来显示容器的元素，而不是使用显式的 `for` 循环或类似编程结构。这将使你能够专注于每个示例的主要 STL 代码，而不会被重复的样板代码分散注意力。

在打印操作之后，`Ch03_01_ex4()` 使用一个 `for` 循环对 `arr1` 的元素进行求和，该循环使用迭代器来引用容器中的每个元素。许多程序都会执行类似的求和操作，因此你可能想知道是否存在一个预定义的算法，可以用来对 `std::array` 或其他容器类型的元素进行求和。是的，确实有。最后一个代码块使用了 STL 算法 `std::accumulate()`（声明在 `<numeric>` 中）来对 `arr1` 的元素进行求和。该函数的前两个参数指定了 `std::accumulate` 将要操作的元素范围。对于当前示例，范围是 [`arr1.begin()`, `arr1.end()`），即 `arr1` 中的所有元素。`std::accumulate()` 的最后一个参数指定了 `sum` 的初始值。STL 函数 `std::accumulate` 本质上执行与前面的 `for` 循环相同的求和操作。该函数还接受第四个参数，允许程序提供一个不同的二元运算符来替换默认的 `operator+`。

## 函数 `Ch03_01_ex5()`

代码清单 3-1-5 展示了 `Ch03_01_ex5()` 的代码。此函数演示了 STL 算法 `std::sort()` 的使用，该算法声明在 `<algorithm>` 中。`Ch03_01_ex5()` 中使用的 `std::sort()` 版本使用 `operator<`（即元素按升序排序）对范围 [`colors.begin()`, `colors.end()`）中的元素进行排序。此外，还提供了接受二元比较谓词以覆盖算法默认使用 `operator<` 的重载版本的 `std::sort()`。

# STL算法介绍

```
void Ch03_01_ex5()
{
const char* fmt = "{:15s}";
constexpr size_t epl_max {5};
// 创建 std::string 的测试数组
std::array colors1 {"Red", "Green", "Blue", "Cyan", "Magenta", "Yellow", "Black", "White", "Gray", "Orange", "Brown",
"Pink", "Purple", "Amber", "Teal"};
auto colors2 {colors1};
// 使用 std::sort
std::sort(colors1.begin(), colors1.end());
MT::print_ctr("\ncolors1 - after std::sort():\n", colors1, fmt, epl_max);
// 使用 std::ranges::sort (C++20)
std::ranges::sort(colors2);
MT::print_ctr("\ncolors2 - after std::ranges::sort():\n",
colors2, fmt, epl_max);
// 使用 operator==
std::println("\ncolors1 == colors2: {:s}", colors1 == colors2);
}
```

代码清单 3-1-5
示例 `Ch03_01` – `Ch03_01_ex5()`

在 C++20 之前，大多数 STL 算法函数都要求调用者像 `std::sort()` 一样提供两个迭代器。当算法需要对容器元素的子范围执行计算时，这很有用。然而，在大多数用例中，你希望 STL 算法处理整个容器。重复输入 `begin()` 和 `end()` 很快就会变得单调乏味。

C++20 引入了一组新的范围算法。`Ch03_01_ex5()` 中的下一个代码块演示了 `std::ranges::sort()` 的使用。请注意，此函数需要一个单一的容器（即范围）参数，而不是两个迭代器。同时，请注意不同的命名空间，这将其与 C++20 之前的对应版本 `std::sort()` 区分开来。与 `std::sort()` 一样，`std::ranges::sort()` 定义了不同的重载，以修改其默认使用 `operator<` 的行为。

`Ch03_ex5()` 的最后一个代码块演示了使用 `operator==` 比较 `colors1` 和 `colors2`。这会对 `colors1` 和 `colors2` 中的元素进行字典序比较。稍后将详细介绍这一点。

示例 `Ch03_01` 通过使用 `std::accumulate()`、`std::sort()` 和 `std::ranges::sort()` 来逐步介绍 STL 算法。STL 算法有 100 多种，你将在本章及后续章节中学习如何使用其中的许多算法。以下是示例 `Ch03_01` 的结果：

```
----- 示例 Ch03_01 的结果 -----
----- Ch03_01_ex1() -----
数组 x_vals:
100    200    300    400    500    600    700    800    900
x_vals.size(): 9
数组 x_vals:
100    200    300    400    500    600    700    800    900
x_vals (反转后):
900    800    700    600    500    400    300    200    100
----- Ch03_01_ex2() -----
x_vals (原始值):
10     20     30     40     50     60     70     80     90    100
x_vals (加法后):
15     25     35     45     55     65     75     85     95    105
----- Ch03_01_ex3() -----
半径            面积
=========================
1.0        3.141593
1.4        6.157522
2.0       12.566371
2.8       24.630086
4.0       50.265482
5.6       98.520346
8.0      201.061930
11.0      380.132711
----- Ch03_01_ex4() -----
arr1 的元素:
551     71    709    840    291    122    511    570    893    438
897     19    126     41    208    248     52     94    441    695
sum1: 7817
sum2: 7817
----- Ch03_01_ex5() -----
colors1 - 使用 std::sort() 后:
Amber          Black          Blue           Brown          Cyan
Gray           Green          Magenta        Orange         Pink
Purple         Red            Teal           White          Yellow
colors2 - 使用 std::ranges::sort() 后:
Amber          Black          Blue           Brown          Cyan
Gray           Green          Magenta        Orange         Pink
Purple         Red            Teal           White          Yellow
colors1 == colors2: true
```

如前所述，`std::array` 的主要目的是提供一种比 C 风格数组更安全、更便捷的替代方案。需要牢记的是，`std::array` 维护的元素数量是固定的。与其他序列容器对象不同，你无法向 `std::array` 中插入或删除元素，只能替换现有元素。对于 `std::array` 的局部实例，其元素所占用的连续内存块通常位于栈上。对于某些 C++ 实现来说，这可能会阻止使用包含大量元素的 `std::array`。

函数可以使用 `operator=` 来创建 `std::array` 的副本。它也可以利用标准关系运算符之一来按字典序比较两个 `std::array` 容器。使用关系运算符时，`std::array` 容器必须使用相同的类型和大小进行参数化。原因在于，参数化的模板对象（例如 `std::array<int, 5>` 和 `std::array<int, 10>`）是*不同*的类型。有效和无效的 `std::array` 关系运算符使用示例如下：

```
std::array a {10, 20, 30, 40};
std::array b {-10, -20, -30, -40};
std::array c {100, 200, 300, 400};
std::array d {100, 200, 300, 400, 500};
bool b1 = a == b;       // 正确
bool b2 = a >= b;       // 正确
a = b;                  // 正确
//  bool b3 = a == c;       // 错误 - 类型不同
//  bool b4 = c == d;       // 错误 - 大小不同
//  a = c;                  // 错误 - 类型和大小均不同
```

## 使用 std::vector

类 `std::array` 是一个实用但功能有些受限的序列容器。`std::array` 最大的缺点是其编译时固定的大小。许多程序需要能够分配和使用大小在运行时才能确定的类数组数据结构。程序还需要能够插入和/或删除元素。STL 类 `std::vector` 是一个容器，它消除了 `std::array` 的限制，同时提供了相同的类数组使用能力。

图 3-4 展示了 `std::vector` 的内部组织。与 `std::array` 类似，`std::vector` 封装了一个 `size` 属性以及一块位于连续内存中的元素块。它还包含一个 `capacity` 属性，有助于在向 `std::vector` 末尾添加新元素时提高性能。你将在本节后面部分了解更多关于此属性的信息。

![](img/620057_1_En_3_Fig4_HTML.jpg)

图 3-4
序列容器 `std::vector`

清单 3-2-1

## 清单 3-2-1 展示了示例 Ch03_02 的第一个 `std::vector` 演示函数。

### `Ch03_02_ex1()` 函数说明

该函数顶部附近是 `std::vector<int> vec1` 的定义，其中包含一个初始化列表。这条语句初始化了一个包含五个元素的向量。与你之前看到的 `std::array` 定义不同，类 `std::vector` 不需要大小参数。下一条语句 `std::vector<int> vec2(vec1.size())` 利用 `std::vector::size()` 创建了一个包含五个元素的 `std::vector<int>`，每个元素都被初始化为零。在这条语句中，重要的是要识别出包围构造函数参数 `vec1.size()` 的圆括号。使用语句 `vec2{vec1.size()}` 将实例化一个单元素向量，其值等于 `vec1.size()`。随后对 `vec3` 的定义演示了使用显式填充值 7 创建向量的方法。

```cpp
//-------------------------------------------------------------------------
// Ch03_02_ex.cpp
//-------------------------------------------------------------------------
#include <iostream>
#include <vector>
#include <string>
#include <algorithm>
#include <functional>
#include <numeric>
#include <println>
#include "Ch03_02.h"
#include "MT.h"
#include "Point2D.h"

void Ch03_02_ex1()
{
    const char* fmt = "{:6d}";

    // 创建测试向量
    std::vector<int> vec1 {10, 20, 30, 40, 50}; // vec1 = {10, 20, 30, 40, 50}
    std::vector<int> vec2(vec1.size());         // vec2 = {0, 0, 0, 0, 0}
    std::vector<int> vec3(vec1.size(), 7);      // vec3 = {7, 7, 7, 7, 7}

    MT::print_ctr("\nvec1: ", vec1, fmt);
    MT::print_ctr("vec2: ", vec2, fmt);
    MT::print_ctr("vec3: ", vec3, fmt);

    // 使用 operator[] 和 .at()
    for (size_t i = 0; i < vec1.size(); ++i)
        vec2[i] = static_cast<int>(vec1.at(i) * 1.5);

    MT::print_ctr("\nvec2: ", vec2, fmt);

    // 创建更多向量
    std::vector<unsigned long long> vec4 {100, 200, 300, 400, 500, 600, 700, 800};
    std::vector<unsigned long long> vec5(vec4.size(), 100);
    std::vector<unsigned long long> vec6 {vec4.size()};        // vec6 = {8}
    std::vector<unsigned long long> vec7 {};                  // vec7 = {}

    MT::print_ctr("\nvec4:  ", vec4, fmt);
    MT::print_ctr("vec5:  ", vec5, fmt);
    MT::print_ctr("vec6: ", vec6, fmt);
    MT::print_ctr("vec7: ", vec7, fmt);

    // 使用迭代器
    auto iter4 = vec4.begin();
    auto iter5 = vec5.begin();
    for (; iter4 != vec4.end(); ++iter4, ++iter5)
        *iter5 += *iter4 / 2;

    MT::print_ctr("\nvec5:  ", vec5, fmt);

    // 使用 front() 和 back()
    std::println("\nvec4.front(): {:6d}", vec4.front());
    std::println("vec4.back():  {:6d}", vec4.back());

    // 使用 clear()
    vec5.clear();
    MT::print_ctr("\nvec5 (clear 后): ", vec5, fmt);
    std::println("vec5.size(): {:d}", vec5.size());
}
```

清单 3-2-1 示例 Ch03_02 – `Ch03_02_ex1()`

在打印向量 `vec1`、`vec2` 和 `vec3` 的内容之后，是一个演示如何使用 `std::vector::operator[]` 和 `std::vector` 成员函数 `std::vector::at()` 访问向量元素的代码块。下一个代码块声明了三个名为 `vec4`、`vec5` 和 `vec6` 的 `std::vector<unsigned long long>` 向量。请注意，`vec6` 是使用花括号包裹 `vec4.size()` 定义的，这表示一个初始化列表。该语句构造了一个单元素向量，该元素的值是 `vec4.size()`（即八）。接下来的定义语句 `std::vector<unsigned long long> vec7 {}` 构造了一个包含零个元素的 `unsigned long long` 类型向量。^(⁷) 随后的代码块利用迭代器计算 `vec5[i] += vec4[i] / 2`。

`Ch03_02_ex1()` 的最后两个代码块重点展示了 `std::vector` 的几个成员函数的用法。函数 `std::vector::front()` 和 `std::vector::back()` 打印 `vec4` 的第一个和最后一个元素。函数 `std::vector::clear()` 移除 `vec5` 中的所有元素。

清单 3-2-2 展示了函数 `Ch03_02_ex2()` 的代码。在该函数的顶部附近，定义了一个用于打印 `vec1` 大小属性的 lambda 表达式。稍后会详细介绍这一点。语句 `std::vector<double> vec1 {}` 创建了一个空的 `double` 类型向量。在下一个代码块中，`Ch03_02_ex2()` 利用 `for` 循环和 `std::vector::push_back()` 向 `vec1` 的末尾添加元素。每次调用 `push_back()` 都会在 `vec1` 的末尾添加一个新元素。

```
void Ch03_02_ex2()
{
const char* fmt = "{:9.4f}  ";
constexpr size_t epl_max {6};
constexpr size_t n {10};
std::vector vec1 {};        // 空向量
// 用于打印大小属性的 lambda 表达式
auto print_size_cap = [&vec1] ()
{
std::println("vec1.size(): {:d}  vec1.capacity(): {:d}",
vec1.size(), vec1.capacity());
};
// 使用 push_back() 向 vec1 添加元素
for (size_t i = 0; i (i + 1)));
MT::print_ctr("\nvec1 - 初始值:\n", vec1, fmt, epl_max);
print_size_cap();
// 使用 pop_back() 从 vec1 移除元素
while (vec1.size() >= n / 2)
vec1.pop_back();
MT::print_ctr("\nvec1 - pop_back 操作后:\n", vec1, fmt, epl_max);
print_size_cap();
// 使用 insert 向 vec1 中间添加元素
std::array arr1 {10.0, 20.0, 30.0, 40.0, 50.0, 60.0, 70.0, 80.0};
vec1.insert(vec1.begin() + 2, arr1.begin(), arr1.end());
MT::print_ctr("\nvec1 - 中间插入后:\n", vec1, fmt, epl_max);
print_size_cap();
// 使用 insert 向 vec1 末尾添加元素
std::array arr2 {-10.0, -20.0, -30.0, -40.0, -50.0, -60.0};
vec1.insert(vec1.end(), arr2.begin(), arr2.end());
MT::print_ctr("\nvec1 - 末尾插入后:\n", vec1, fmt, epl_max);
print_size_cap();
// 使用成员函数 erase 从 vec1 移除元素（移除 vec1[3] 和 vec1[4]）
vec1.erase(vec1.begin() + 3, vec1.begin() + 5);
MT::print_ctr("\nvec1 - erase 操作后:\n", vec1, fmt, epl_max);
print_size_cap();
}
清单 3-2-2
示例 Ch03_02 – Ch03_02_ex2()
```

一个`std::vector`类型的对象维护着两个不同的“大小”属性，如图 3-4 所示。名为`size`的属性表示当前存储在`std::vector`中的元素数量，而`capacity`属性则表示已分配空间所能容纳的最大元素数量。可以使用成员函数`std::vector::size()`和`std::vector::capacity()`来查询这些属性。

`std::vector`的容量通常大于其大小，以便于在容器末尾进行更快的插入操作。每当由于`std::vector::push_back()`或其他插入操作导致向量的容量变得过小时，`std::vector`类会分配一个新的内存块来容纳新元素。这种存储空间的重新分配可能是一个耗时的操作，因为它通常需要将元素从旧的内存缓冲区复制（或移动）到新的缓冲区。`std::vector`的存储空间重新分配还会使所有引用容器中元素的迭代器失效。如果你提前查看结果部分，你会注意到在`push_back()`插入操作之后，`vec1`的大小是 10，但其容量是 13。函数也可以使用`std::vector::reserve()`来显式地更改`std::vector`的容量。

下一个代码块包含一个`for`循环，该循环使用`std::vector::pop_back()`从`vec1`中移除元素。与其对应的`push_back()`类似，每次调用`pop_back()`都会从`vec1`中移除最后一个元素（即`vec1[vec1.size() – 1]`）。请注意，如果`std::vector`对象为空，则不应调用`pop_back()`。你可以使用`size()`或`std::vector::empty()`来测试容器是否为空。

`std::vector`类还定义了可用于向向量中插入多个元素的成员函数。语句`vec1.insert(vec1.begin() + 2, arr1.begin(), arr1.end())`将`arr1`中的所有元素插入到`vec1`中。这些元素从`arr1`复制，并插入到`vec1`中元素`vec1.begin() + 2`（或`vec1[2]`）之前。请注意，`arr1`是一个`std::array`类型的容器。许多其他 STL 算法函数也使用来自两个不同容器的迭代器来执行其操作。

下一个代码块也利用`insert()`将`arr2`中的元素插入到`vec1`的末尾。与之前的`insert()`类似，要插入的元素是从一个`std::array`类型的容器中复制过来的。`Ch03_02_ex2()`的最后一个代码块使用`vec1.erase(vec1.begin() + 3, vec1.begin() + 5)`从`vec1`中擦除元素[`vec1.begin() + 3, vec1.begin() + 5`)（即`vec[3]`和`vec[4]`）。从`std::vector`容器中擦除元素会使从插入点到容器末尾的所有迭代器失效。对`std::vector`执行擦除操作也可能触发容器执行元素复制或移动操作，这可能会很耗时，具体取决于向量的大小或元素类型。

清单 3-2-3 中所示的函数`Ch03_02_ex3()`演示了向`std::vector`中插入元素的其他方法。该函数利用`std::copy()`将`planets_cstr1`中的元素插入到`std::vector<std::string>> planets1`中。在当前示例中，`std::copy()`的前两个迭代器参数指定了要复制的源元素范围。第三个参数`std::back_inserter(planets1)`构造了一个`std::back_inserter_iterator`类型的迭代器，它使得`std::copy()`能够使用`std::vector::push_back()`来执行插入操作。

```
void Ch03_02_ex3()
{
const char* fmt = "{:s} ";
std::vector planets1;
const char* planets_cstr1[] {"Mercury", "Venus", "Earth", "Mars"};
const char* planets_cstr2[] {"Jupiter", "Saturn", "Uranus", "Neptune"};
// 使用 std::copy
std::copy(std::begin(planets_cstr1), std::end(planets_cstr1),
std::back_inserter(planets1));
MT::print_ctr("planets1: ", planets1, fmt);
// 使用赋值构造函数和 emplace_back
std::vector planets2 {planets1};
planets2.emplace_back(planets_cstr2[0]);
planets2.emplace_back(planets_cstr2[1]);
planets2.emplace_back(planets_cstr2[2]);
planets2.emplace_back(planets_cstr2[3]);
MT::print_ctr("planets2: ", planets2, fmt);
// 使用 std::find
auto iter_mars = std::find(planets2.begin(), planets2.end(), "Mars");
bool found_mars = iter_mars != planets2.end();
std::println("\nfound_mars:  {:s}", found_mars);
// 使用 std::ranges::find (C++20)
auto iter_pluto = std::ranges::find(planets2, "Pluto");
bool found_pluto = iter_pluto != planets2.end();
std::println("found_pluto: {:s}", found_pluto);
// 使用 std::sort
auto planets3 {planets2};
std::sort(planets2.begin(), planets2.end());
MT::print_ctr("\nplanets2 sorted: ", planets2, fmt);
// 使用 std::ranges::sort (C++20)
std::ranges::sort(planets3);
MT::print_ctr("planets3 sorted: ", planets3, fmt);
// 使用运算符
std::println("planets2 == planets3 (期望为 true): {:s}", planets2 == planets3);
std::swap(planets2[3], planets2[4]);
MT::print_ctr("\nplanets2 after swap: ", planets2, fmt);
MT::print_ctr("planets3 after swap: ", planets3, fmt);
std::println("planets2 >  planets3 (期望为 true):  {:s}", planets2 > planets3);
std::println("planets2 <  planets3 (期望为 false): {:s}", planets2 < planets3);
}
```

清单 3-2-3
示例 `Ch03_02` – `Ch03_02_ex3()`

`Ch03_02_ex3()` 中接下来的代码块以语句 `std::vector<std::string> planets2 {planets1}` 开头，该语句利用 `std::vector` 的拷贝构造函数来实例化容器 `planets2`。执行此语句后，`std::vector` 的 `planets1` 和 `planets2` 完全相同（即两个向量的对应元素位置包含相同的值）。下一条语句 `planets2.emplace_back(planets_cstr2[0])` 向 `planets2` 中插入一个新元素。成员函数 `std::vector::emplace_back()` 与 `push_back()` 的不同之处在于，前者在容器提供的内存位置上对其参数进行就地构造。对于非基本类型，使用 `emplace_back()` 通常比先定义对象再使用 `push_back()` 更快，因为后者需要同时执行构造函数和拷贝操作。

一个普遍存在的编程操作是在容器中搜索特定值是否存在。`Ch03_02_ex3()` 中的下一个代码块使用 STL 算法 `std::find()` (`<algorithm>`) 来搜索 `planets2`。`std::find()` 的前两个迭代器参数 `planets2.begin()` 和 `planets2.end()` 定义了一个范围，算法将在此范围内搜索第三个参数指定的值。函数 `std::find()` 返回一个指向目标容器中第一个与指定搜索值匹配的元素的迭代器；如果未找到匹配项，则返回 `end()`。

在随后的代码块中，`Ch03_02_ex3()` 执行了 `std::ranges::find(planets2, "Pluto")`，该操作在 `planets2` 中搜索 `std::string {"Pluto"}` 的出现。如前所述，许多 C++11 算法在命名空间 `std::ranges` 中都有对应的 C++20 版本可供使用。例如，接下来的两个代码块演示了 STL 算法 `std::sort()` 和 `std::ranges::sort()` 的使用。这两个变体执行相同的排序操作，但后者更易于阅读和输入。

`Ch03_02_ex3()` 中的最后一个代码块演示了如何使用 `std::vector` 对象执行关系比较。第一条语句利用 `operator==` 比较 `planets2` 和 `planets3` 是否相等。字典序比较使用两个向量中的对应元素进行。与模板类 `std::array<` 不同，函数可以比较两个类型相同但大小不同的 `std::vector`。请注意，在使用关系运算符 `operator>` 和 `operator<` 之前，先使用了 `std::swap(planets2[3], planets2[4])` 来交换指定元素的值。

示例 `Ch03_02` 的最后一个函数演示了如何从 `std::vector` 中移除特定值。在清单 3-2-4 中，函数 `Ch03_02_ex4()` 首先创建了一个名为 `points` 的 `std::vector<Point2D<int>>`。类 `Point2D` 是你在第 1 章中学习过的同一个模板类（参见清单 1-1-4）。随后定义了另一个名为 `points_to_erase` 的 `std::vector<Point2d<int>>` 向量。

```
void Ch03_02_ex4()
{
    const char* fmt {"{} "};
    constexpr size_t epl_max {6};
    // 创建点向量
    std::vector<std::pair<int,int>> points {{3, 4}, {7, 9}, {-2, -4}, {-5, 6}, {12,10}, {3, -4}, {10, 2}, {3, -4}, {12, 10}, {-9, -2}, {-6, 4}, {12, 10}};
    std::vector<std::pair<int,int>> points_to_erase
        {{3, -4}, {-7, 6}, {7, 9}, {12,10}};
    MT::print_ctr("\n 向量 points (初始值):\n", points, fmt, epl_max);
    std::println("points.size(): {:d}\n", points.size());
    // 执行擦除操作
    for (const auto& point : points_to_erase)
    {
        // 使用 std::erase (C++20) - 从 points 中擦除所有出现的 point
        auto num_erased = std::erase(points, point);
        // 打印结果
        std::print("当前点 {} - ", point);
        if (num_erased)
        {
            std::string s = (num_erased > 1) ? "个\n" : "\n";
            std::print("已擦除 {:d} 个点{:s}", num_erased, s);
        }
        else
            std::print("未找到\n");
    }
    MT::print_ctr("\n 向量 points (擦除后):\n", points, fmt, epl_max);
    std::println("points.size(): {:d}", points.size());
}
```

在清单 3-2-4 所示的基于范围的 `for` 循环中，`Ch03_02_ex4()` 使用 `std::erase(points, point)` (C++20) 从向量 `points` 中擦除（移除）所有出现的 `point`。STL 函数 `std::erase()` 返回其擦除的匹配元素数量，该值用于打印适当的状态消息。函数还可以利用 `std::erase_if()` 执行由谓词控制的擦除操作。你将在第 8 章中学习如何使用此函数。以下是示例 `Ch03_02` 的结果：

```
----- 示例 Ch03_02 的结果 -----
----- Ch03_02_ex1() -----
vec1:     10    20    30    40    50
vec2:      0     0     0     0     0
vec3:      7     7     7     7     7
vec2 (计算后):     70   140   210   280   350
vec4:     100   200   300   400   500   600   700   800
vec5:     100   100   100   100   100   100   100   100
vec6:      8
vec7: 
vec5:     150   200   250   300   350   400   450   500
vec4.front():    100
vec4.back():     800
vec5 (清除后): 
vec5.size(): 0
----- Ch03_02_ex2() -----
vec1 - 初始值:
1.0000     1.4142     1.7321     2.0000     2.2361     2.4495
2.6458     2.8284     3.0000     3.1623
vec1.size(): 10  vec1.capacity(): 13
vec1 - 执行 pop_back 操作后:
1.0000     1.4142     1.7321     2.0000
vec1.size(): 4  vec1.capacity(): 13
vec1 - 执行中间插入后:
1.0000     1.4142    10.0000    20.0000    30.0000    40.0000
50.0000    60.0000    70.0000    80.0000     1.7321     2.0000
vec1.size(): 12  vec1.capacity(): 13
vec1 - 执行末尾插入后:
1.0000     1.4142    10.0000    20.0000    30.0000    40.0000
50.0000    60.0000    70.0000    80.0000     1.7321     2.0000
-10.0000   -20.0000   -30.0000   -40.0000   -50.0000   -60.0000
vec1.size(): 18  vec1.capacity(): 19
vec1 - 执行擦除操作后:
1.0000     1.4142    10.0000    40.0000    50.0000    60.0000
70.0000    80.0000     1.7321     2.0000   -10.0000   -20.0000
-30.0000   -40.0000   -50.0000   -60.0000
vec1.size(): 16  vec1.capacity(): 19
----- Ch03_02_ex3() -----
planets1: Mercury Venus Earth Mars
planets2: Mercury Venus Earth Mars Jupiter Saturn Uranus Neptune
found_mars:  true
found_pluto: false
planets2 排序后: Earth Jupiter Mars Mercury Neptune Saturn Uranus Venus
planets3 排序后: Earth Jupiter Mars Mercury Neptune Saturn Uranus Venus
planets2 == planets3 (预期为 true): true
planets2 交换后: Earth Jupiter Mars Neptune Mercury Saturn Uranus Venus
planets3 交换后: Earth Jupiter Mars Mercury Neptune Saturn Uranus Venus
planets2 >  planets3 (预期为 true):  true
planets2 <  planets3 (预期为 false): false
----- Ch03_02_ex4() -----
vector points (初始值):
(3, 4) (7, 9) (-2, -4) (-5, 6) (12, 10) (3, -4)
(10, 2) (3, -4) (12, 10) (-9, -2) (-6, 4) (12, 10)
points.size(): 12
当前点 (3, -4) - 已擦除 2 个点
当前点 (-7, 6) - 未找到
当前点 (7, 9) - 已擦除 1 个点
当前点 (12, 10) - 已擦除 3 个点
vector points (擦除后):
(3, 4) (-2, -4) (-5, 6) (10, 2) (-9, -2) (-6, 4)
points.size(): 6
```

`std::vector` 类无疑是所有 STL 序列容器类中最有用的一个。在决定为特定算法使用哪种序列容器时，ISO C++23 规范文档指出：“选择容器时，请记住 vector 是最佳选择；如果你选择了其他容器，请留下注释说明原因！”无论你是否同意这一说法，大多数现代 C++ 程序都在多种使用场景中（无论是常规的还是富有想象力的）使用了 `std::vector`。这意味着，充分理解如何正确使用这个类对你来说非常重要。你将在本章及后续章节中学习更多关于 `std::vector` 用法的示例。

## 更多使用 `std::array` 和 `std::vector` 的算法

在 C++20 之前，程序必须使用不同的技术来从 `std::vector` 容器中移除某个元素值的所有出现。清单 3-3-1 展示了函数 `Ch03_03_ex1()` 的源代码，该函数演示了在 `std::vector` 中使用 erase-remove 惯用法的用法。理解这个软件惯用法很重要，因为你极有可能在 C++20 之前的代码中遇到它。

### 清单 3-3-1

```cpp
//-------------------------------------------------------------------------
// Ch03_03_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include "Ch03_03.h"
#include "MT.h"
void Ch03_03_ex1()
{
const char* fmt = "{:6.1f}";
constexpr size_t epl_max {10};
constexpr double rem_val {-1.0};
std::println("\nrem_val: {:.1f}", rem_val);
// 创建测试向量
std::vector vec1 {10.0, 20.0, rem_val, 30.0, 40.0,
rem_val, 50.0, rem_val, 60.0, 70.0};
std::vector vec2 {vec1};
// 使用 std::remove
MT::print_ctr("\nvec1 (初始值):\n", vec1, fmt, 10);
auto iter_rem = std::remove(vec1.begin(), vec1.end(), rem_val);
MT::print_ctr("\nvec1 (执行 remove 后):\n", vec1, fmt, epl_max);
std::println("vec1.size(): {:d}", vec1.size());
// 使用 std::vector::erase()
auto num_erased1 = vec1.end() - iter_rem;
vec1.erase(iter_rem, vec1.end());
MT::print_ctr("\nvec1 (执行 erase 后):\n", vec1, fmt, epl_max);
std::println("num_erased1: {:d}", num_erased1);
std::println("vec1.size(): {:d}", vec1.size());
// 使用 std::erase (C++20)
MT::print_ctr("\nvec2 (初始值):\n", vec2, fmt, 10);
auto num_erased2 = std::erase(vec2, rem_val);
MT::print_ctr("\nvec2 (执行 std::erase 后):\n", vec2, fmt, epl_max);
std::println("num_erased2: {:d}", num_erased2);
std::println("vec2.size(): {:d}", vec2.size());
}
```

#### 示例 `Ch03_03_ex1()`

函数 `Ch03_03_ex1()` 的执行始于创建两个类型为 `std::vector<double>` 的向量，分别命名为 `vec1` 和 `vec2`。请注意，`rem_val` 在每个向量中都出现了多次。后续代码块的第一条语句使用 `std::remove(vec1.begin(), vec1.end(), test_val)` 来“移除”`vec1` 中所有出现的 `rem_val`。图 3-5 更详细地说明了此函数的执行过程。请注意，`std::remove()` 实际上并未从 `vec1` 中移除任何元素；它只是通过将其他元素向容器前端移动来覆盖 `rem_val` 的所有出现。执行 `std::remove()` 后，`vec1` 仍然包含 `n` 个元素，但 `iter_rem` 和 `vec1.end()` 之间的所有元素位置都包含未指定的值。^(⁸) 随后的 `vec1.erase(iter_rem, vec1.end())` 语句会移除 `vec1` 中 `iter_rem`, `vec1.end()` 范围内的所有值。请注意，在执行 `vec1.erase()` 之前，`Ch03_03_ex1()` 使用了迭代器算术来计算 `num_erased1`。

![图 3-5 容器类 `std::vector` 的 erase-remove 惯用法示意图](图%203-5)

最后一个代码块使用了 `std::erase()` 来执行相同的操作，此处展示以供比较。函数 `std::erase()` 本质上将 erase-remove 惯用法实现为单个算法。

作为本章的最后一个示例，我们来看几个可用于替换 `std::array` 或 `std::vector` 中所有特定值的算法。清单 3-3-2 展示了函数 `Ch03_03_ex2()` 的代码。该函数顶部附近有一个代码块，用于初始化一个名为 `arr1` 的 `std::array<std::string>` 文本值数组。接下来是 `std::vector<std::string>> vec1` 的初始化。请注意，`vec1` 的构造函数使用了迭代器 `arr1.begin()` 和 `arr1.end()`。执行 `vec1` 的构造函数后，`arr1` 和 `vec1` 包含相同数量的元素，并且每个元素位置都包含相同的字符串值。

### 清单 3-3-2

```cpp
void Ch03_03_ex2()
{
const char* fmt = "{:15s}";
constexpr size_t epl_max {6};
// 初始化测试容器
std::array arr1
{
"Hydrogen", "Helium", "Lithium", "Beryllium", "Boron", "Carbon",
"Nitrogen", "Oxygen", "Fluorine", "Neon", "Sodium", "Magnesium",
};
MT::print_ctr("\narr1 (初始值):\n", arr1, fmt, epl_max);
std::vector vec1(arr1.begin(), arr1.end());
MT::print_ctr("\nvec1 (初始值):\n", vec1, fmt, epl_max);
// 使用 std::replace 和 std::ranges::replace (C++20) 操作 std::array
std::replace(arr1.begin(), arr1.end(), "Neon", "NEON");
std::ranges::replace(arr1, "Nitrogen", "NITROGEN");
MT::print_ctr("\narr1 (替换后):\n", arr1, fmt, epl_max);
// 使用 std::replace 和 std::ranges::replace (C++20) 操作 std::vector
std::replace(vec1.begin(), vec1.end(), "Neon", "NEON");
std::ranges::replace(vec1, "Nitrogen", "NITROGEN");
MT::print_ctr("\nvec1 (替换后):\n", vec1, fmt, epl_max);
// 定义一元谓词供后续使用
auto replace_if_pred = [](std::string& s) { return s[0] == 'N'; };
// 使用 std::ranges::replace_if 操作 std::array (C++20)
std::ranges::replace_if(arr1, replace_if_pred, "########");
MT::print_ctr("\narr1 (replace_if 后):\n", arr1, fmt, epl_max);
// 使用 std::ranges::replace_if 操作 std::vector (C++20)
std::ranges::replace_if(vec1, replace_if_pred, "########");
MT::print_ctr("\nvec1 (replace_if 后):\n", vec1, fmt, epl_max);
}
```

#### 示例 `Ch03_03_ex2()`

# 代码示例与解析

下一个代码块利用 STL 算法 `std::replace()` 和 `std::ranges::replace()` (C++20) 来修改 `arr1` 中的特定值。与你之前在本章看到的排序算法类似，`std::replace()` 是一个 C++11 函数，它使用迭代器参数来定义其操作的范围；当使用整个容器替换元素值时，C++20 变体 `std::ranges::replace()` 使用起来更方便。随后的代码块也使用 `std::replace()` 和 `std::ranges::replace()` 对 `vec1` 执行相同的操作。这里需要注意的一个重要细节是，除了实际容器不同，`std::replace()` 和 `std::ranges::replace()` 的两次使用完全相同。许多 STL 算法被设计为可与多种容器类型一起使用。

`Ch03_03_ex2()` 的执行继续定义了一个名为 `replace_if_pred` 的 lambda 表达式。该表达式需要一个 `std::string&` 类型的参数，如果字符串 `s` 的第一个字母等于 `'N'`，则返回 `true`；否则返回 `false`。接下来的代码块将 `replace_if_pred` 作为参数传递给 `std::ranges_replace_if()`。该算法将指定的谓词应用于 `arr1` 的每个元素。如果谓词返回 `true`，则使用 `"########"` 覆盖该元素。如果谓词返回 `false`，则保持元素不变。`Ch03_03_02()` 中的最后一个代码块也利用 `replace_if_pred` 和 `std::ranges::replace_if()` 对 `vec1` 执行相同的替换操作。以下是示例 Ch03_03 的结果：

```
----- 示例 Ch03_03 的结果 -----
----- Ch03_03_ex1() -----
rem_val: -1.0
vec1 (初始值):
10.0  20.0  -1.0  30.0  40.0  -1.0  50.0  -1.0  60.0  70.0
vec1 (移除后):
10.0  20.0  30.0  40.0  50.0  60.0  70.0  -1.0  60.0  70.0
vec1.size(): 10
vec1 (擦除后):
10.0  20.0  30.0  40.0  50.0  60.0  70.0
num_erased1: 3
vec1.size(): 7
vec2 (初始值):
10.0  20.0  -1.0  30.0  40.0  -1.0  50.0  -1.0  60.0  70.0
vec2 (std::erase 后):
10.0  20.0  30.0  40.0  50.0  60.0  70.0
num_erased2: 3
vec2.size(): 7
----- Ch03_03_ex2() -----
arr1 (初始值):
Hydrogen    Helium      Lithium     Beryllium   Boron       Carbon
Nitrogen    Oxygen      Fluorine    Neon        Sodium      Magnesium
vec1 (初始值):
Hydrogen    Helium      Lithium     Beryllium   Boron       Carbon
Nitrogen    Oxygen      Fluorine    Neon        Sodium      Magnesium
arr1 (替换后):
Hydrogen    Helium      Lithium     Beryllium   Boron       Carbon
NITROGEN    Oxygen      Fluorine    NEON        Sodium      Magnesium
vec1 (替换后):
Hydrogen    Helium      Lithium     Beryllium   Boron       Carbon
NITROGEN    Oxygen      Fluorine    NEON        Sodium      Magnesium
arr1 (replace_if 后):
Hydrogen    Helium      Lithium     Beryllium   Boron       Carbon
########    Oxygen      Fluorine    ########    Sodium      Magnesium
vec1 (replace_if 后):
Hydrogen    Helium      Lithium     Beryllium   Boron       Carbon
########    Oxygen      Fluorine    ########    Sodium      Magnesium
```

从 `Ch03_03_ex2()` 的代码中可以得出两个要点。首先，许多 STL 算法接受 lambda 表达式谓词，这些谓词可以修改算法的默认行为。一些 STL 算法（如 `std::ranges::replace_if()`）需要谓词。其次，大多数 STL 算法可以应用于多种容器类型。要使算法能够与特定容器类型一起使用，算法和容器都必须支持合适的迭代器类型。你将在第 4 章中了解更多关于迭代器类型的信息。

# 本章总结

以下是本章的关键学习要点：

*   序列容器保存一组对象。每个对象在容器中的位置由程序逻辑决定。
*   STL 提供了五种序列容器类：`std::array`、`std::vector`、`std::deque`、`std::list` 和 `std::forward_list`。
*   模板类 `std::array` 是一个序列容器，其大小必须是编译时常量。不能从 `std::array` 中插入或移除对象。
*   模板类 `std::vector` 是一个序列容器，其大小在运行时指定。可以在 `std::vector` 的任何位置插入或移除对象；但是，当这些操作在容器的后端执行时，`std::vector` 的效率最高。
*   `std::array` 和 `std::vector` 都支持使用 `operator[]` 或成员函数 `at()` 对其元素进行索引访问。如果使用无效索引，后者会抛出异常。
*   `std::array` 和 `std::vector` 都支持使用正向和反向迭代器进行遍历。
*   `std::array` 和 `std::vector` 都可以与多种 STL 算法一起使用。这包括 C++11 的经典算法和 `std::ranges` 命名空间下的 C++20 变体。

脚注 1   2