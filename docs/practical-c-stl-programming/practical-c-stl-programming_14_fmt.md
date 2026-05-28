# 14. 范围 – 第 1 部分

本章是讨论 C++20/23 范围高级编程特性和技术的两章中的第一章。这些特性和技术将范围的能力远远扩展到命名空间 `std::ranges` 中预定义的算法之外。本章探讨的主题包括：

*   范围视图

*   范围适配器

*   范围适配器管道

*   投影

本章的讨论假设你已经对本书迄今为止所解释的 STL 容器和算法有基本的了解。

## 范围视图与适配器入门

在前面的章节中，你学习了如何使用各种容器。简而言之，容器就是一个包含其他对象集合的对象。可以使用迭代器访问容器的元素。迭代器对通常用于定义一个元素范围。例如，范围 `[vec1.begin(), vec1.end())` 包含了 `std::vector<int> vec1` 的所有 `int` 元素。迭代器也用于标识容器内的元素子范围。子范围 `[vec1.begin(), vec1.begin() + 5)` 表示 `vec1` 的前五个元素。在继续之前，有必要指出，C++ 术语“容器”和“范围”有时可以互换使用。在本章的讨论中，容器拥有一个元素集合，而范围则包含容器或另一个范围的零个或多个连续成员。范围也用于访问视图的元素，这将在本章后面解释。

大多数 C++ 程序利用 STL 丰富的算法集合，使用容器或范围的元素执行操作。前面的章节涵盖了各种各样的算法，包括 C++11 中形式化的显式迭代器形式以及 C++20 中增强的范围替代形式。回想一下，命名空间 `std::ranges` 中的算法支持变量名参数，以便使用整个容器执行操作。然而，`std::ranges` 的编程能力远不止语法简化。这些较新能力中最重要的或许是范围视图（或视图）的概念。

视图是进入元素范围的一个算法“窗口”。与范围类似，可以使用迭代器访问视图的元素。视图的基本方面包括：

*   视图不拥有任何元素。^([³⁸) 它是元素的逻辑排列，这些元素通常（但不一定）保存在容器中。
*   视图的元素通常使用一个或多个过滤或转换操作来指定。
*   视图是惰性求值的。这意味着任何过滤或转换操作只有在访问元素时才会被应用。
*   视图是可组合的。多个视图可以以类似于终端窗口中命令管道的方式链接在一起。
*   视图与其他 STL 对象类似，可以被创建、销毁、赋值、移动等。视图在常数时间内创建。换句话说，创建视图的性能开销不依赖于视图中的元素数量。
*   视图可以直接使用命名空间 `std::ranges::views` 或 `std::views` 中的类来实例化。后者是前者的别名。然而，更常见且通常更高效的方式是使用范围适配器来创建视图。范围适配器是一种将范围转换为具有显式算法行为的视图的工具。

C++ 视图的一个显著优势是，它们可以为了满足未来的某些编程需求而预先创建。如果由于运行时逻辑决策而未使用已实例化的视图，则预先创建一个或多个视图的执行成本通常可以忽略不计。

图 14-1 将容器、范围、范围适配器和视图统一到一个图表中。如果你不完全理解此图中的某些实体，请不要担心。随着本章内容的深入，你将了解更多关于这些概念的知识。

![img/620057_1_En_14_Fig1_HTML.jpg](img/620057_1_En_14_Fig1_HTML.jpg)

图 14-1

容器、范围、范围适配器和视图的统一表示

## 范围视图与适配器

源代码示例 `Ch14_01` 阐释了基本视图。清单 14-1-1 展示了示例函数 `Ch14_01_ex1()` 的代码。该清单以 `get_test_vector()` 的定义开始。执行此函数会返回一个包含随机整数的 `std::vector<int>`。`Ch14_01_ex1()` 的初始代码块利用 `get_test_vector()` 来初始化 `vec1`。接下来是 lambda 表达式 `pred = [](int x) {return x > 0 && x % 10 == 0;}` 的定义。

```cpp
//-------------------------------------------------------------------------
// Ch14_01_ex.cpp
//-------------------------------------------------------------------------
#include <vector>
#include <print>
#include <ranges>
#include <vector>
#include "Ch14_01.h"
#include "MT.h"
#include "MTH.h"
#include "RN.h"

auto get_test_vector()
{
    // 返回随机整数测试向量
    return RN::get_vector(60, -500, 500, 13);
}

void Ch14_01_ex1()
{
    const char* fmt = "{:6d}";
    constexpr size_t epl_max {12};

    // 创建随机数测试向量
    std::vector<int> vec1 = get_test_vector();
    MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);

    auto pred = [](int x) { return x > 0 && x % 10 == 0; };

    // 使用 std::views::filter (也可以使用 std::ranges::views::filter)
    auto view1 = std::views::filter(vec1, pred);

    bool is_empty1 = view1.empty();
    std::println("\nview1 为空: {:s}", is_empty1);

    // 使用 view1 拷贝构造 view2
    auto view2 {view1};
    bool is_empty2 = view2.empty();
    std::println("\nview2 为空: {:s}", is_empty2);
}
```

清单 14-1-1

示例 `Ch14_01` – `Ch14_01_ex1()`

`Ch14_01_ex1()` 的第二个代码块演示了如何使用范围适配器 `std::views::filter()`。执行 `view1 = std::views::filter(vec1, pred)` 会创建一个视图，该视图包含 `vec1` 中所有使 `pred` 为 `true` 的元素（即大于零且能被十整除的元素）。理解这一点很重要：在实例化 `view1` 期间，不会访问 `vec1` 的任何元素，也不会调用 `pred`。如果你对此不确定，可以尝试使用你喜欢的 C++ 调试器执行 `Ch14_01_ex2()`，并在 `pred` 内部的 `return` 语句处设置断点。

创建 `view1` 之后，`Ch14_01_ex1()` 使用 `view1.empty()` 来检查 `view1` 定义的视图是否包含任何元素。为了执行此操作，`view1.empty()` 从 `vec1.begin()` 开始将 `pred` 应用于 `vec1` 的元素，并持续到 `pred` 返回 `true`（非空视图）或到达元素 `vec1.end()`（空视图）。`Ch14_01_ex1()` 中的最后一个代码块拷贝构造了 `view2`。请注意，像任何其他 C++ 对象一样，这里使用了初始化列表来初始化 `view2`。

示例函数 `Ch14_01_ex2()` 如清单 14-1-2 所示，它演示了如何枚举视图的元素。与之前的示例函数一样，`Ch14_01_ex2()` 的初始代码块初始化了 `std::vector<int> vec1` 和 `pred`。此函数还使用 `view1 = std::views::filter(vec1, pred)` 创建了相同的视图对象。

## 示例 Ch14_01 – Ch14_01_ex2()

### 清单 14-1-2
```
void Ch14_01_ex2()
{
const char* fmt = "{:6d}";
constexpr size_t epl_max {12};
// 创建随机数测试向量
std::vector vec1 = get_test_vector();
MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
auto pred = [](int x) { return x > 0 && x % 10 == 0; };
// 使用 std::views::filter
auto view1 = std::views::filter(vec1, pred);
// 空视图？
if (view1)
{
// 打印 view1 的元素
std::println("\n 使用迭代器打印 view1 的元素");
for (auto iter = view1.begin(); iter != view1.end(); ++iter)
std::print("{:d} ", *iter);
std::println("");
std::println("\n 使用范围 for 循环打印 view1 的元素");
for (auto val : view1)
std::print("{:d} ", val);
std::println("");
}
else
std::println("view1 为空");
}
```

实例化 `view1` 之后，`Ch14_01_ex2()` 使用 `operator bool()` 检查视图是否为空，该运算符返回 !`view1.empty()`。如果 `view1` 不为空，则 `if` 语句内的代码块会打印 `view1` 的元素。第一个 `if` 语句代码块使用普通的 `for` 循环来打印 `[view1.begin()`, `view1.end()`) 的元素。请注意，这个 `for` 循环与任何其他基于迭代器、访问范围元素的 `for` 循环没有区别。在幕后，每次执行 `++iter` 都会更新 `iter`，使其指向 `vec1` 中下一个使 `pred` 返回 `true` 的元素。`if` 表达式中的第二个代码块使用范围 `for` 循环来打印 `view1` 的元素。同样，此表达式与你学过的其他范围 `for` 循环完全相同。

## 示例 Ch14_01 – Ch14_01_ex3()

### 清单 14-1-3
清单 14-1-3 展示了示例函数 `Ch14_01_ex3()` 的源代码。此函数演示了范围适配器 `std::views::filter()` 和 `std::views::transform()` 的使用。`Ch14_01_ex3()` 的开头代码块使用 `std::ranges::iota(vec1, 1)` 来初始化 `std::vector<int> vec1(50)` 的元素。下一条语句 `view1 = std::views::filter(vec1, MTH::is_prime<int>)` 实例化了一个包含 `vec1` 中所有质数的视图（关于 `MTH::is_prime()` 请参见清单 10-6-2-2）。

```
void Ch14_01_ex3()
{
const char* fmt = "{:7d}";
constexpr size_t epl_max {10};
// 初始化测试向量
std::vector vec1(50);
#ifdef __cpp_lib_ranges_iota        // C++23
std::ranges::iota(vec1, 1);
#else
std::iota(vec1.begin(), vec1.end(), 1);
#endif
MT::print_ctr("\nvec1 (初始值):\n", vec1, fmt, epl_max);
// 使用 std::views::filter
auto view1 = std::views::filter(vec1, MTH::is_prime);
// 使用 std::views::transform
auto view2 = std::views::transform(view1, [](int x) { return -x; });
// 打印 view1 和 view2 指定的元素
MT::print_ctr("\nview1 (std::views::filter):\n", view1, fmt, epl_max);
MT::print_ctr("\nview2 (std::views::transform):\n", view2, fmt, epl_max);
// 打印 vec1 的元素（与初始值相同）
MT::print_ctr("\nvec1 (未被 std::views::filter, transform 改变):\n",
vec1, fmt, epl_max);
// 使用 std::ranges::to (C++23)
#ifdef __cpp_lib_ranges_to_container
std::vector vec2 = view2 | std::ranges::to();
MT::print_ctr("\nvec2 (view2 | std::ranges::to 的结果):\n",
vec2, fmt, epl_max);
#else
std::println("std::ranges::to() 需要 C++23)");
#endif
}
```

创建 `view1` 之后是语句 `view2 = std::views::transform(view1, [](int x) { return -x; })`。执行此范围适配器会创建一个视图，该视图对 `view1` 中的所有元素取反。再次强调，需要牢记的是，在实例化 `view1` 和 `view2` 期间，不会访问 `vec1` 的任何元素，也不会调用任何一个一元谓词。实例化 `view1` 和 `view2` 的运行时开销是恒定的，因为它不依赖于 `vec1` 中的元素数量。

`Ch14_01_ex3()` 中接下来的代码块使用 `MT::print_ctr()` 来打印 `view1` 和 `view2` 的元素。尽管 `view1` 和 `view2` 都不是容器，但 `MT::print_ctr()` 成功地打印了这些视图的元素，因为它使用了范围 `for` 循环，就像你在示例函数 `Ch14_01_ex2()` 中看到的那样。`Ch14_01_ex3()` 中的下一条语句使用 `MT::print_ctr()` 来打印 `vec1` 的元素。请注意结果部分，在应用范围适配器 `std::views::filter()` 和 `std::ranges::transform()` 前后，`vec1` 中的元素是相同的。

在 `Ch14_01_ex3()` 的最后一个代码块中，执行语句 `std::vector<int> vec2 = view2 | std::ranges::to<std::vector>()`（C++23）会使用 `view2` 的元素构造 `vec2`。请注意此表达式中 `operator|` 的使用。这是一个链式操作的示例，其细节将在下一节讨论。有时，为了后续使用实际容器执行操作的算法，需要使用视图的元素构造容器对象。以下是示例 Ch14_01 的结果：

----- Results for example Ch14_01 -----
----- Ch14_01_ex1() -----
vec1:
278   107  -263   360   325   393   466  -321   473   259   -47   252
109   107   276   294   142  -112   222  -160  -465   162  -202   406
-442   220   357   -28  -127    -3   180   -54  -244    31  -153   494
-491   115  -142  -320   450   223  -282   440  -181    38   418   -30
-469   125  -435   190   130  -211   374  -448  -492   288   247    26
view1 is empty: false
view2 is empty: false
----- Ch14_01_ex2() -----
vec1:
278   107  -263   360   325   393   466  -321   473   259   -47   252
109   107   276   294   142  -112   222  -160  -465   162  -202   406
-442   220   357   -28  -127    -3   180   -54  -244    31  -153   494
-491   115  -142  -320   450   223  -282   440  -181    38   418   -30
-469   125  -435   190   130  -211   374  -448  -492   288   247    26
printing elements of view1 using iterators
360 220 180 450 440 190 130
printing elements of view1 using range for loop
360 220 180 450 440 190 130
----- Ch14_01_ex3() -----
vec1 (initial values):
1      2      3      4      5      6      7      8      9     10
11     12     13     14     15     16     17     18     19     20
21     22     23     24     25     26     27     28     29     30
31     32     33     34     35     36     37     38     39     40
41     42     43     44     45     46     47     48     49     50
view1 (`std::views::filter`):
2      3      5      7     11     13     17     19     23     29
31     37     41     43     47
view2 (`std::views::transform`):
-2     -3     -5     -7    -11    -13    -17    -19    -23    -29
-31    -37    -41    -43    -47
vec1 (unaltered by `std::views::filter`, `transform`):
1      2      3      4      5      6      7      8      9     10
11     12     13     14     15     16     17     18     19     20
21     22     23     24     25     26     27     28     29     30
31     32     33     34     35     36     37     38     39     40
41     42     43     44     45     46     47     48     49     50
vec2 (result of `view2 | std::ranges::to`):
-2     -3     -5     -7    -11    -13    -17    -19    -23    -29
-31    -37    -41    -43    -47

## 范围适配器与管道

源代码示例 `Ch14_02` 涵盖了更多的范围适配器，包括 `std::views::drop()` 和 `std::views::reverse()`。它还解释了如何定义和使用范围适配器管道（即多个范围适配器的链式组合）。

列表 14-2-1 展示了示例函数 `Ch14_02_ex1()` 的源代码。在该列表的顶部附近，定义了一个名为 `Args` 的结构体，其中包含 `Ch14_02` 中所有示例函数使用的公共值。`Ch14_02_ex1()` 的开头代码块利用 `RN::get_vector<>()` 来初始化 `vec1`。在随后的代码块中，执行 `view2 = std::views::filter(vec1, args.IsEven)` 实例化了 `view2`。请注意，`std::views::filter()` 的一元谓词是从传递给 `Ch14_02_ex1()` 的 `const Args& args` 中获取的。

# Ch14_02 示例：范围适配器与视图

## 示例1：`Ch14_02_ex1()` - 基本视图操作

```cpp
//-------------------------------------------------------------------------
// Ch14_02_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include "MT.h"
#include "RN.h"
// Common arguments structure
struct Args
{
size_t NumElem {48};            // size of data vector
unsigned int RngSeed {1003};    // random number generator seed val
int RngMin {1};                 // random number generator min val
int RngMax {2000};              // random number generator max val
size_t NumDrop {5};             // number of dropped elements
std::string Fmt {"{:6d}"};      // print format specifier
size_t EplMax {12};             // max elements per line
static inline auto IsEven = [](int x) { return (x % 2) == 0; };
};
void Ch14_02_ex1(const Args& args)
{
// create vector of random values
std::vector vec1 = RN::get_vector(args.NumElem, args.RngMin,
args.RngMax, args.RngSeed);
MT::print_ctr("\nvec1 (initial values):\n", vec1, args.Fmt, args.EplMax);
// using std::views_filter (filters odd values)
auto view2 = std::views::filter(vec1, args.IsEven);
MT::print_ctr("\nview2:\n", view2, args.Fmt, args.EplMax);
// using std::views_drop (deletes first NumDrop elements)
auto view3 = std::views::drop(view2, args.NumDrop);
MT::print_ctr("\nvec3:\n", view3, args.Fmt, args.EplMax);
// using std::views::reverse (reverses order of elements)
auto view4 = std::views::reverse(view3);
MT::print_ctr("\nview4 (final result):\n", view4, args.Fmt, args.EplMax);
MT::print_ctr("\nvec1 (after views::reverse):\n", vec1, args.Fmt, args.EplMax);
}
```

列表 14-2-1 示例 `Ch14_02` – `Ch14_02_ex1()`

下一个代码块利用 `view3 = std::views::drop(view2, args.NumDrop)` 创建了 `view3`，它包含 `view2` 中除前 `args.NumDrop` 个元素之外的所有元素。`Ch14_02_ex1()` 的最后一个代码块使用 `view4 = std::views::reverse(view3)` 来反转 `view3` 的元素。再次注意，在结果部分中，`vec1` 的元素在执行这些范围适配器期间未被修改。同时，请留意结果部分中每个视图的元素。

## 示例2：`Ch14_02_ex2()` - 嵌套调用风格

源代码示例 `Ch14_02_ex2()`，如列表 14-2-2 所示，计算了与 `Ch14_02_ex1()` 相同的 `vec1` 结果视图，但使用了一系列嵌套的范围适配器调用。

```cpp
void Ch14_02_ex2(const Args& args)
{
std::vector vec1 = RN::get_vector(args.NumElem, args.RngMin,
args.RngMax, args.RngSeed);
MT::print_ctr("\nvec1 (initial values):\n", vec1, args.Fmt, args.EplMax);
// Using std::views::reverse, drop, and filter (call style)
auto view2 = std::views::reverse(std::views::drop(std::views::filter(vec1,
args.IsEven), args.NumDrop));
MT::print_ctr("\nview2 (final result):\n", view2, args.Fmt, args.EplMax);
}
```

列表 14-2-2 示例 `Ch14_02` – `Ch14_02_ex2()`

从功能角度来看，表达式 `view2 = std::views::reverse(std::views::drop(std::views::filter(vec1, args.IsEven), args.NumDrop))` 并无错误。然而，由于最内层的 `std::views::filter()` 调用最先执行，接着是 `std::views::drop()`，最后是 `std::views::reverse()`，因此实际执行的计算可能并非一目了然。

## 示例3：`Ch14_02_ex3()` - 管道操作符链式调用

在代码清单 14-2-3 中，示例函数 `Ch14_02_ex3()` 通过链式调用一系列范围适配器来创建 `view2`。这里使用的语法类似于在终端窗口中使用管道命令。`operator|` 链式语法最大的优势或许在于，每个范围适配器会按照其在代码中出现的顺序依次被调用。这样就能立即清楚地理解正在计算的内容。

```cpp
void Ch14_02_ex3(const Args& args)
{
std::vector vec1 = RN::get_vector(args.NumElem, args.RngMin,
args.RngMax, args.RngSeed);
MT::print_ctr("\nvec1 (初始值):\n", vec1, args.Fmt, args.EplMax);
// 使用 std::views::reverse、drop、filter 的组合
auto view2 = vec1
| std::views::filter(args.IsEven)
| std::views::drop(args.NumDrop)
| std::views::reverse;
MT::print_ctr("\nview2 (最终结果):\n", view2, args.Fmt, args.EplMax);
}
```

代码清单 14-2-3 示例 `Ch14_02` – `Ch14_02_ex3()`

## 示例4：`Ch14_02_ex4()` - 使用 STL 算法

本节最后一个示例函数 `Ch14_02_ex4()` 执行与前三个函数相同的计算，但使用的是 STL 算法，而非范围适配器和视图。

```cpp
void Ch14_02_ex4(const Args& args)
{
std::vector vec1 = RN::get_vector(args.NumElem, args.RngMin,
args.RngMax, args.RngSeed);
MT::print_ctr("\nvec1 (初始值):\n", vec1, args.Fmt, args.EplMax);
// 复制偶数
std::vector temp1 {};
std::ranges::copy_if(vec1, std::back_inserter(temp1), args.IsEven);
// 丢弃值
std::vector temp2(temp1.size() - args.NumDrop);
std::ranges::copy(temp1.begin() + args.NumDrop, temp1.end(), temp2.begin());
// 反转剩余值的顺序
std::ranges::reverse(temp2);
MT::print_ctr("\ntemp2: (最终结果)\n", temp2, args.Fmt, args.EplMax);
}
```

代码清单 14-2-4 示例 `Ch14_02` – `Ch14_02_ex4()`

在代码清单 `14-2-4` 中，需要识别的最重要的结构是创建了两个用于保存中间结果的临时 `std::vector<int>` 容器。之前使用范围适配器的示例无需这些容器就能执行相同的计算。在许多用例中，范围适配器方法在时空性能开销上优于算法方法，尤其是在原始源向量包含大量元素的情况下。以下是示例 `Ch14_02` 的结果：

```
----- 示例 Ch14_02 的结果 -----
----- Ch14_02_ex1() -----
vec1 (初始值):
1196    10   872  1399    34   504  1194  1983  1790   667  1070    57
12   685  1805  1347  1510  1684   345  1001  1461  1106   747  1814
365  1902   891   221   574  1091   822   685   887   955   355   900
520    91   460   722   809   423  1020  1821   829  1234   597   859
view2:
1196    10   872    34   504  1194  1790  1070    12  1510  1684  1106
1814  1902   574   822   900   520   460   722  1020  1234
vec3:
1194  1790  1070    12  1510  1684  1106  1814  1902   574   822   900
520   460   722  1020  1234
view4 (最终结果):
1234  1020   722   460   520   900   822   574  1902  1814  1106  1684
1510    12  1070  1790  1194
vec1 (应用 views::reverse 后):
1196    10   872  1399    34   504  1194  1983  1790   667  1070    57
12   685  1805  1347  1510  1684   345  1001  1461  1106   747  1814
365  1902   891   221   574  1091   822   685   887   955   355   900
520    91   460   722   809   423  1020  1821   829  1234   597   859
----- Ch14_02_ex2() -----
vec1 (初始值):
1196    10   872  1399    34   504  1194  1983  1790   667  1070    57
12   685  1805  1347  1510  1684   345  1001  1461  1106   747  1814
365  1902   891   221   574  1091   822   685   887   955   355   900
520    91   460   722   809   423  1020  1821   829  1234   597   859
view2 (最终结果):
1234  1020   722   460   520   900   822   574  1902  1814  1106  1684
1510    12  1070  1790  1194
----- Ch14_02_ex3() -----
vec1 (初始值):
1196    10   872  1399    34   504  1194  1983  1790   667  1070    57
12   685  1805  1347  1510  1684   345  1001  1461  1106   747  1814
365  1902   891   221   574  1091   822   685   887   955   355   900
520    91   460   722   809   423  1020  1821   829  1234   597   859
view2 (最终结果):
1234  1020   722   460   520   900   822   574  1902  1814  1106  1684
1510    12  1070  1790  1194
----- Ch14_02_ex4() -----
vec1 (初始值):
1196    10   872  1399    34   504  1194  1983  1790   667  1070    57
12   685  1805  1347  1510  1684   345  1001  1461  1106   747  1814
365  1902   891   221   574  1091   822   685   887   955   355   900
520    91   460   722   809   423  1020  1821   829  1234   597   859
temp2: (最终结果)
1234  1020   722   460   520   900   822   574  1902  1814  1106  1684
1510    12  1070  1790  1194
```

## 范围投影

投影是一种转换函数，算法在消费元素的值之前会应用它。`std::ranges` 命名空间中的大多数算法都支持投影，因为它们提供了极大的算法灵活性。清单 `14-3-1` 展示了示例 `Ch14_03_ex1()` 的源代码。此示例演示了如何利用基本的投影。

```
//-------------------------------------------------------------------------
// Ch14_03_ex.cpp
//-------------------------------------------------------------------------
#include <algorithm>
#include <print>
#include <string>
#include <vector>
#include "Ch14_03.h"
#include "Mineral.h"
#include "MT.h"

struct Fruit
{
    std::string Name {};        // 水果名称
    unsigned int Energy {};     // 每 100 克所含千焦耳
};

void Ch14_03_ex1()
{
    // 测试数据
    std::vector<Fruit> fruits
    {
        {"Banana", 371},          {"Orange", 197},
        {"Apple", 281},           {"Kiwi (green)", 255},
        {"Tangerine", 223},       {"Blueberry", 240},
        {"Strawberry", 136},      {"Tomato (red)", 74},
        {"Cherry (sweet)", 263},  {"Cherry (sour)", 209},
    };

    // 打印 lambda
    auto print_fruits = [&fruits](const char* msg)
    {
        std::println("{:s}", msg);
        for (const Fruit& f : fruits)
            std::println("{:20s}  kJ: {:3d}  kcal: {:3d}", f.Name,
                         f.Energy, static_cast<int>(f.Energy * 0.239f + 0.5f));
    };

    // 使用 std::ranges::sort，按 Name 排序
    std::ranges::sort(fruits, std::ranges::greater(), &Fruit::Name);
    print_fruits("\nvector fruits (按 Name 降序排列)");

    // 使用 std::ranges::sort，按 Energy 排序
    std::ranges::sort(fruits, std::ranges::less(), &Fruit::Energy);
    print_fruits("\nvector fruits (按 Energy 升序排列)");
}
```

清单 `14-3-1`
示例 `Ch14_03` – `Ch14_03_ex1()`

清单 14-3-1 中的代码以声明一个名为 `Fruit` 的简单结构体开始。请注意，此结构体包含两个成员：`std::string Name` 和 `unsigned int Energy`。`Ch14_03_ex1()` 中的开头代码块实例化了 `std::vector<Fruit> fruits`。接下来是 lambda 表达式 `print_fruits()` 的定义，它用于打印向量 `fruits` 的元素。

随后的代码块利用 `std::ranges::sort(fruits, std::ranges::greater(), &Fruit::Name)` 对 `fruits` 的元素进行排序。这里有几个重要的细节需要认识。首先，使用函数对象 `std::ranges::greater()` 意味着 `std::ranges::sort()` 将按降序对向量 `fruits` 进行排序。其次，算法 `std::ranges::sort()` 在排序 `fruits` 时将利用属性 `Fruit::Name`。`std::ranges::sort()` 的这第三个参数就是一个投影。对于当前示例，`std::ranges::sort()` 应用了一个名为 `std::identity()` 的默认投影函数对象，它原样返回参数 `Fruit::Name`。

`Ch14_03_ex1()` 中的下一个代码块使用 `std::ranges::sort(fruits, std::ranges::less(), &Fruit::Energy)`，利用 `Fruit::Energy` 对 `fruits` 的元素进行升序排序。请注意，`Ch14_03_ex1()` 中两次使用 `std::ranges::sort()` 都执行了实用的排序，而无需定义显式的比较函数。

清单 14-3-2 展示了下一个示例函数，名为 `Ch14_03_ex2()`。此函数重点展示了使用 `std::ranges::sort()` 和用户自定义类 `Mineral`（类 `Mineral` 见清单 11-5-1-1）的投影的更多用途。在创建 `std::vector<Mineral> minerals` 之后的代码块中，`Ch14_03_ex2()` 利用 `std::ranges::sort(minerals)` 对 `minerals` 的元素进行排序。在这种用法中，`std::ranges::sort()` 的默认比较函数对象是 `std::ranges::less()`，而函数对象 `std::identity()` 是默认投影。类 `Mineral` 的关系运算符首先比较属性 `Mineral::Hardness`，然后比较 `Mineral::Name`。这意味着对于当前示例，`std::ranges::sort()` 的默认比较函数是 `Mineral::operator<`。^(³⁹)

```
void Ch14_03_ex2()
{
    const char* fmt = "{} ";
    constexpr size_t epl_max {3};
    // 创建矿物测试向量
    std::vector minerals = Mineral::get_vector_all_shuffle(100);
    // 使用 Mineral::operator< (Hardness 和 Name) 排序
    std::ranges::sort(minerals);
    MT::print_ctr("\nminerals (使用 Mineral::operator< 排序):\n",
                  minerals, fmt, epl_max);
    // 使用 std::ranges::greater 和 Hardness 排序
    std::ranges::sort(minerals, std::ranges::greater(), &Mineral::Hardness);
    MT::print_ctr("\nminerals (使用 std::ranges::greater 和 Hardness 排序):\n",
                  minerals, fmt, epl_max);
    // 使用 std::ranges::less 和 Name 排序
    std::ranges::sort(minerals, std::ranges::less(), &Mineral::Name);
    MT::print_ctr("\nminerals (使用 std::ranges::less 和 Name 排序):\n",
                  minerals, fmt, epl_max);
}
清单 14-3-2
示例 Ch14_03 – Ch14_03_ex2()
```

`Ch14_03_ex2()` 中的接下来两个代码块突出了 `std::ranges::sort()` 的更多应用。第一次使用利用 `std::ranges::greater()` 和 `Mineral::Hardness` 对向量 `minerals` 进行排序；第二次使用则利用了 `std::ranges::less()` 和 `Mineral::Name`。

你可能从之前的示例（例如 `Ch04_01`）中回忆起函数对象 `std::greater()` 的用法。此函数对象与 `std::ranges::greater()` 的主要区别在于，使用后者要求该类型的所有六个关系运算都有有效定义，而前者则不需要。通过定义 `operator<=>` 和 `operator==` 可以轻松完成所有六个关系运算符的定义（参见类 `Mineral` 的示例）。使用预定义比较函数对象的一般规则是：为命名空间 `std` 的算法选择 `std::less()`、`std::greater()` 等，为命名空间 `std::ranges` 的算法选择 `std::ranges::less()`、`std::ranges::greater()` 等。

`Ch14_03` 的最后一个示例函数，如清单 14-3-3 所示，说明了如何定义和应用自定义投影函数。在 `Ch14_03_ex3()` 的顶部附近是 `std::vector<Value> values` 的定义。请注意，结构体 `Value` 包含两个成员：`X` 和 `Y`。接下来是两个名为 `pf1` 和 `pf2` 的 lambda 表达式的定义，它们稍后将用作投影函数。这些函数使用成员 `Value::X` 和 `Value::Y` 执行任意计算。下一个代码块定义了 `print_values()`。执行此 lambda 会打印 `values` 的元素。请注意，`print_values()` 捕获了其整个封闭作用域，因为 lambda 表达式无法在不捕获先前定义的表达式的情况下使用它。

## 示例代码与分析

```cpp
struct Value
{
double X {};
double Y {};
};
void Ch14_03_ex3()
{
// test vector
std::vector values
{
{3.0, 4.0},  {6.0, 3.0},  {12.0, 5.0},  {11.0, 10.0},
{7.0, 8.0},  {2.0, 9.0},  {4.0, 14.0},  {6.0, 13.0}
};
// projection lambdas (arbitrary calculations)
auto pf1 = [](const Value& v) { return v.X + std::log(std::fabs(v.Y)) ; };
auto pf2 = [](const Value& v) { return v.Y + std::log10(std::fabs(v.X)); };
// print lambda
auto print_values = [&] (const char* msg)
{
std::println("{:s}", msg);
std::print("         X          Y");
std::print(" |       pf1        pf2");
std::println("\n{:s}", std::string(48, '='));
for (const Value& v : values)
{
auto t1 = pf1(v);
auto t2 = pf2(v);
std::println("[{:9.4f}, {:9.4f} | {:9.4f}, {:9.4f}]", v.X, v.Y, t1, t2);
}
};
// sort using std::ranges::greater() and pf1
std::ranges::sort(values, std::ranges::greater(), pf1);
print_values("\nvalues (sorted using std::ranges::greater and pf1):");
// sort using std::ranges::less() and pf2
std::ranges::sort(values, std::ranges::less(), pf2);
print_values("\nvalues (sorted using std::ranges::less and pf2):");
}
```
Listing 14-3-3: `Example Ch14_03 – Ch14_03_ex3()`

在`print_values()`定义之后的代码块中，`Ch14_03_ex3()`演示了`std::ranges::sort(values, std::ranges::greater(), pf1)`。在此算法执行期间，`std::ranges::sort()`会在调用比较函数`std::ranges::greater()`之前，将`pf1`应用于向量`values`的每个元素。因此，执行`std::ranges::sort(values, std::ranges::greater(), pf1)`会根据`pf1`为`values`中每个`Value`元素计算的结果，按降序对`values`的元素进行排序。

`Ch14_03_ex3()`的最后一个代码块利用`std::ranges::sort(values, std::ranges::less(), pf2)`，使用投影函数`pf2`对`values`的元素进行升序排序。以下是示例Ch14_03的结果：

# Results for example Ch14_03

## Ch14_03_ex1()

```
vector fruits (descending order by Name)
Tomato (red)          kJ:  74  kcal:  18
Tangerine             kJ: 223  kcal:  53
Strawberry            kJ: 136  kcal:  33
Orange                kJ: 197  kcal:  47
Kiwi (green)          kJ: 255  kcal:  61
Cherry (sweet)        kJ: 263  kcal:  63
Cherry (sour)         kJ: 209  kcal:  50
Blueberry             kJ: 240  kcal:  57
Banana                kJ: 371  kcal:  89
Apple                 kJ: 281  kcal:  67
vector fruits (ascending order by Energy)
Tomato (red)          kJ:  74  kcal:  18
Strawberry            kJ: 136  kcal:  33
Orange                kJ: 197  kcal:  47
Cherry (sour)         kJ: 209  kcal:  50
Tangerine             kJ: 223  kcal:  53
Blueberry             kJ: 240  kcal:  57
Kiwi (green)          kJ: 255  kcal:  61
Cherry (sweet)        kJ: 263  kcal:  63
Apple                 kJ: 281  kcal:  67
Banana                kJ: 371  kcal:  89
```

## Ch14_03_ex2()

```
minerals (sorted using Mineral::operator<):
[Talc            1.000] [Dimorphite      1.500] [Todorokite      1.500]
[Gypsum          2.000] [Kinoite         2.500] [Galena          2.625]
[Chalcocite      2.750] [Calcite         3.000] [Hanksite        3.250]
[Roselite        3.500] [Aragonite       3.750] [Fluorite        4.000]
[Zincite         4.250] [Conichalcite    4.500] [Lindgrenite     4.500]
[Apatite         5.000] [Perovskite      5.250] [Agrellite       5.500]
[Anatase         5.750] [Orthoclase      6.000] [Chloritoid      6.500]
[Bowieite        7.000] [Quartz          7.000] [Zircon          7.500]
[Topaz           8.000] [Chrysoberyl     8.500] [Tongbaite       8.500]
[Corundum        9.000] [Moissanite      9.250] [Diamond        10.000]
minerals (sorted using std::ranges::greater and Hardness):
[Diamond        10.000] [Moissanite      9.250] [Corundum        9.000]
[Chrysoberyl     8.500] [Tongbaite       8.500] [Topaz           8.000]
[Zircon          7.500] [Bowieite        7.000] [Quartz          7.000]
[Chloritoid      6.500] [Orthoclase      6.000] [Anatase         5.750]
[Agrellite       5.500] [Perovskite      5.250] [Apatite         5.000]
[Conichalcite    4.500] [Lindgrenite     4.500] [Zincite         4.250]
[Fluorite        4.000] [Aragonite       3.750] [Roselite        3.500]
[Hanksite        3.250] [Calcite         3.000] [Chalcocite      2.750]
[Galena          2.625] [Kinoite         2.500] [Gypsum          2.000]
[Dimorphite      1.500] [Todorokite      1.500] [Talc            1.000]
minerals (sorted using std::ranges::less and Name):
[Agrellite       5.500] [Anatase         5.750] [Apatite         5.000]
[Aragonite       3.750] [Bowieite        7.000] [Calcite         3.000]
[Chalcocite      2.750] [Chloritoid      6.500] [Chrysoberyl     8.500]
[Conichalcite    4.500] [Corundum        9.000] [Diamond        10.000]
[Dimorphite      1.500] [Fluorite        4.000] [Galena          2.625]
[Gypsum          2.000] [Hanksite        3.250] [Kinoite         2.500]
[Lindgrenite     4.500] [Moissanite      9.250] [Orthoclase      6.000]
[Perovskite      5.250] [Quartz          7.000] [Roselite        3.500]
[Talc            1.000] [Todorokite      1.500] [Tongbaite       8.500]
[Topaz           8.000] [Zincite         4.250] [Zircon          7.500]
```

## Ch14_03_ex3()

```
values (sorted using std::ranges::greater and pf1):
X          Y |       pf1        pf2
================================================
[  12.0000,    5.0000 |   13.6094,    6.0792]
[  11.0000,   10.0000 |   13.3026,   11.0414]
[   7.0000,    8.0000 |    9.0794,    8.8451]
[   6.0000,   13.0000 |    8.5649,   13.7782]
[   6.0000,    3.0000 |    7.0986,    3.7782]
[   4.0000,   14.0000 |    6.6391,   14.6021]
[   3.0000,    4.0000 |    4.3863,    4.4771]
[   2.0000,    9.0000 |    4.1972,    9.3010]
values (sorted using std::ranges::less and pf2):
X          Y |       pf1        pf2
================================================
[   6.0000,    3.0000 |    7.0986,    3.7782]
[   3.0000,    4.0000 |    4.3863,    4.4771]
[  12.0000,    5.0000 |   13.6094,    6.0792]
[   7.0000,    8.0000 |    9.0794,    8.8451]
[   2.0000,    9.0000 |    4.1972,    9.3010]
[  11.0000,   10.0000 |   13.3026,   11.0414]
[   6.0000,   13.0000 |    8.5649,   13.7782]
[   4.0000,   14.0000 |    6.6391,   14.6021]
```

## 更多范围适配器

本章的下一个示例将重点介绍更多范围适配器的用法。

### 清单 14-4-1
示例 `Ch14_04_ex1()`

```
//-------------------------------------------------------------------------
// Ch14_04_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include 
#include "Ch14_04.h"
#include "HtmlColor.h"
#include "MT.h"
#include "MTH.h"
void Ch14_04_ex1()
{
    const char* fmt = "{:7d}";
    constexpr size_t epl_max {10};
    // 创建测试向量
    std::vector<int> vec1(50);
    #ifdef __cpp_lib_ranges_iota        // C++23
    std::ranges::iota(vec1, 1);
    #else
    std::iota(vec1.begin(), vec1.end(), 1);
    #endif
    MT::print_ctr("\nvec1 (初始值):\n", vec1, fmt, epl_max);
    // drop_while 谓词
    auto dw_pred = [](int x) { return x <= 25; };
    auto view1 = vec1
                | std::views::filter(MTH::is_prime<int>)
                | std::views::drop_while(dw_pred);
    MT::print_ctr("\nview1 (经过 filter 和 drop_while 后):\n", view1, fmt, epl_max);
}
```

示例 `Ch14_04_ex1()` 中的开头代码块使用 `std::ranges::iota(vec1, 1)` 来初始化 `std::vector<int> vec1(50)`。接下来是谓词 `dw_pred = [](int x) { return x <= 25; }` 的定义。在随后的代码块中，`Ch14_04_ex1()` 实例化了 `view1 = vec1 | std::views::filter(MTH::is_prime<int>) | std::views::drop_while(dw_pred)`。这将创建一个包含所有小于等于 25 的质数的视图。

示例函数 `Ch14_04_ex2()` 如清单 14-4-2 所示，也生成了一个类似的质数视图，但使用了范围工厂 `std::views::iota()` 来生成初始值。

### 清单 14-4-2
示例 `Ch14_04_ex2()`

```
void Ch14_04_ex2()
{
    const char* fmt = "{:7d}";
    constexpr size_t epl_max {10};
    // 创建整数 [1, 51) 的视图（范围工厂）
    auto view0 = std::views::iota(1, 51);
    MT::print_ctr("\nview0 (std::views::iota 的结果):\n", view0, fmt, epl_max);
    // drop_while 谓词
    auto dw_pred = [](int x) { return x <= 25; };
    auto view1 = view0
                | std::views::filter(MTH::is_prime<int>)
                | std::views::drop_while(dw_pred);
    MT::print_ctr("\nview1 (经过 filter 和 drop_while 后):\n", view1, fmt, epl_max);
}
```

在清单 14-4-2 中，执行 `auto view0 = std::views::iota(1, 51)` 会生成一个包含值 `[1, 51)` 的视图。需要认识到，由范围工厂 `std::views::iota()` 生成的视图*不*需要底层容器。第 16 章将更详细地讨论范围工厂。与前面的示例类似，`Ch14_04_ex2()` 使用 `std::views::filter(MTH::is_prime<int>)` 和 `std::views::drop_while(dw_pred)` 来生成一个包含所有小于等于 25 的质数的视图。

### 清单 14-4-3
示例 `Ch14_04_ex3()`

```
template <typename T>
void print_colors(const char* msg, T& colors)
{
    std::print("{:s}", msg);
    for (const HtmlColor& color : colors)
    {
        std::print("[{:4d} {:4d} {:4d}] ", color.R(), color.G(), color.B());
        std::println("[{:9.4f} {:9.4f} {:9.4f}] {:s}", color.H(), color.S(),
            color.I(), color.Name());
    }
}
// #define PRINT_ALL
void Ch14_04_ex3()
{
    // 创建 HtmlColors 的测试向量
    std::vector<HtmlColor> colors = HtmlColor::get_vector();
    #ifdef PRINT_ALL
    print_colors("\ncolors (初始值):\n", colors);
    #endif
    // 按色调对颜色进行排序
    std::ranges::sort(colors, std::ranges::less(), &HtmlColor::H);
    #ifdef PRINT_ALL
    print_colors("\ncolors (按色调排序后):\n", colors);
    #endif
    // 使用 std::views::filter 选择绿色
    auto is_green = [](const HtmlColor& c)
    { return 110.0 <= c.H() && c.H() <= 160.0; };
    auto colors_g1 = colors | std::views::filter(is_green);
    print_colors("\ncolors_g1:\n", colors_g1);
    // 使用 std::views::reverse 和 std::views::take（最大的绿色色调）
    auto colors_g2 = colors_g1 | std::views::reverse | std::views::take(4);
    print_colors("\ncolors_g2 (最大的绿色色调):\n", colors_g2);
    // 使用 std::views::take_while
    constexpr float hue_thresh {140.0};
    auto tw_pred = [](const HtmlColor& c) { return c.H() <= hue_thresh; };
    auto colors_g3 = colors_g1 | std::views::take_while(tw_pred);
    std::string msg {};
    std::format_to(std::back_inserter(msg), "\ncolors_g3 (色调 < {:.2f}):\n",
        hue_thresh);
    print_colors(msg.c_str(), colors_g3);
}
```

清单 14-4-3 中的下一个示例以名为 `print_colors()` 的模板函数定义开头，该函数打印 `colors` 的元素。`Ch14_04_ex3()` 中第一个代码块的开头语句 `std::vector<HtmlColor> colors = HtmlColor::get_vector()` 创建了一个 `HtmlColor` 对象的测试向量（有关 `HtmlColor` 类，请参见清单 8-1-4-1）。在接下来的代码块中，执行 `std::ranges::sort(colors, std::ranges::less(), &HtmlColor::H)` 使用访问器函数 `HtmlColor::H()` 对 `colors` 的元素进行排序，该函数计算色调。如果您有兴趣了解更多关于 RGB 到 HSI 颜色空间转换算法的信息，附录 B 列出了可供参考的资料。

# 示例 Ch14_04 的结果

## 代码解释

在对向量 `colors` 进行排序之后，`Ch14_04_ex3()` 使用 `colors_g1 = colors | std::views::filter(is_green)` 创建一个“绿色”颜色的视图。在接下来的代码块中，执行 `colors_g2 = colors_g1 | std::views::reverse | std::views::take(4)` 会生成一个包含 `colors_g1` 中四个最大绿色色调的视图。范围适配器 `std::views::take()` 会生成一个包含底层范围前 *N* 个元素的视图。换句话说，它与 `std::views::drop()` 相反。

`Ch14_04_ex3()` 的最后一个代码块演示了 `std::views::take_while()` 的使用。执行 `colors_g3 = colors_g1 | std::views::take_while(tw_pred)` 会创建一个视图，其中包含 `colors_g1` 中前 *N* 个使 `tw_pred` 为 `true` 的元素。请注意，在执行 `std::views::take_while()` 之后，生成的视图可能为空；也可能包含底层范围的所有元素。范围适配器 `std::views::take_while()` 与 `std::views::drop_while()` 相反。

以下是示例 Ch14_04 的结果：

```
----- 示例 Ch14_04 的结果 -----
----- Ch14_04_ex1() -----
vec1（初始值）：
1      2      3      4      5      6      7      8      9     10
11     12     13     14     15     16     17     18     19     20
21     22     23     24     25     26     27     28     29     30
31     32     33     34     35     36     37     38     39     40
41     42     43     44     45     46     47     48     49     50
view1（经过 filter 和 drop_while 后）：
29     31     37     41     43     47
----- Ch14_04_ex2() -----
view0（std::views::iota 的结果）：
1      2      3      4      5      6      7      8      9     10
11     12     13     14     15     16     17     18     19     20
21     22     23     24     25     26     27     28     29     30
31     32     33     34     35     36     37     38     39     40
41     42     43     44     45     46     47     48     49     50
view1（经过 filter 和 drop_while 后）：
29     31     37     41     43     47
----- Ch14_04_ex3() -----
colors_g1：
[ 240  255  240] [ 119.9944    0.0204    0.9608] Honeydew
[ 143  188  143] [ 119.9981    0.0949    0.6196] DarkSeaGreen
[ 144  238  144] [ 119.9991    0.1787    0.6876] LightGreen
[ 152  251  152] [ 119.9991    0.1784    0.7255] PaleGreen
[   0  100    0] [ 119.9992    1.0000    0.1307] DarkGreen
[  34  139   34] [ 119.9992    0.5073    0.2706] ForestGreen
[   0  128    0] [ 119.9993    1.0000    0.1673] Green
[  50  205   50] [ 119.9995    0.5082    0.3987] LimeGreen
[   0  255    0] [ 119.9997    1.0000    0.3333] Lime
[  46  139   87] [ 146.0907    0.4927    0.3556] SeaGreen
[  60  179  113] [ 146.3889    0.4886    0.4601] MediumSeaGreen
[   0  255  127] [ 149.8691    1.0000    0.4993] SpringGreen
[ 245  255  250] [ 149.9708    0.0200    0.9804] MintCream
[   0  250  154] [ 157.6275    1.0000    0.5281] MediumSpringGreen
colors_g2（最大绿色色调）：
[   0  250  154] [ 157.6275    1.0000    0.5281] MediumSpringGreen
[ 245  255  250] [ 149.9708    0.0200    0.9804] MintCream
[   0  255  127] [ 149.8691    1.0000    0.4993] SpringGreen
[  60  179  113] [ 146.3889    0.4886    0.4601] MediumSeaGreen
colors_g3（色调 < 140.00）：
[ 240  255  240] [ 119.9944    0.0204    0.9608] Honeydew
[ 143  188  143] [ 119.9981    0.0949    0.6196] DarkSeaGreen
[ 144  238  144] [ 119.9991    0.1787    0.6876] LightGreen
[ 152  251  152] [ 119.9991    0.1784    0.7255] PaleGreen
[   0  100    0] [ 119.9992    1.0000    0.1307] DarkGreen
[  34  139   34] [ 119.9992    0.5073    0.2706] ForestGreen
[   0  128    0] [ 119.9993    1.0000    0.1673] Green
[  50  205   50] [ 119.9995    0.5082    0.3987] LimeGreen
[   0  255    0] [ 119.9997    1.0000    0.3333] Lime
```

## 范围视图与适配器细节

本章的最后一个源代码示例涵盖了在使用视图和范围适配器时需要注意的一些细节。清单 14-5-1 展示了示例 `Ch14_05_ex1()` 的源代码。该示例重点介绍了视图的几种语法替代方案。

## 示例 Ch14_05

### 示例 Ch14_05 – Ch14_05_ex1()

```
//-------------------------------------------------------------------------
// Ch14_05_ex.cpp
//-------------------------------------------------------------------------
#include <vector>
#include <print>
#include "Ch14_05.h"
#include "MT.h"
#include "RN.h"

auto get_test_vector(unsigned int seed)
{
    return RN::get_vector(30, -200, 200, seed);
}

void Ch14_05_ex1()
{
    const char* fmt = "{:8d}";
    constexpr size_t epl_max {10};

    // 创建对正数进行平方运算的视图
    auto view_ft = std::views::filter([](int x) { return x >= 0; })
        | std::views::transform([](int x) { return x * x; });

    // 创建随机数测试向量
    std::vector<int> vec1 = get_test_vector(71);
    MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);

    std::vector<int> vec2 = get_test_vector(73);
    MT::print_ctr("\nvec2:\n", vec2, fmt, epl_max);

    // 使用 view_ft - operator| 语法
    auto view1a = vec1 | view_ft;
    MT::print_ctr("\nview1a:\n", view1a, fmt, epl_max);

    // 使用 view_ft - 函数调用语法
    auto view2a = view_ft(vec2);
    MT::print_ctr("\nview2a:\n", view2a, fmt, epl_max);
}
```

清单 14-5-1 首先定义了函数 `get_test_vector()`，该函数返回一个包含随机 `int` 的 `std::vector<int>`。清单 14-5-1 中还展示了示例函数 `Ch14_05_ex1()`。该函数的起始代码块创建了一个名为 `view_ft` 的视图，它利用 `std::views::filter()` 和 `std::views::transform()` 来创建一个对正整数进行平方运算的视图。请注意，`view_ft` 的定义仅包含范围适配器。这便于将 `view_ft` 与多个底层范围一起使用。下一个代码块利用先前定义的 `get_test_vector()` 来初始化 `vec1` 和 `vec2`。

最后两个代码块演示了可用于应用 `view_ft` 的不同语法。第一个语法示例使用 `view1a = vec1 | view_ft` 来创建一个正整数平方的视图。第二个示例采用了传统的函数调用语法 `view2a = view_ft(vec2)`。两种形式都有效，但 `operator|` 形式通常更易于阅读，尤其是在应用多个视图时。

### 示例 Ch14_05 – Ch14_05_ex2()

在清单 14-5-2 中，示例函数 `Ch14_05_ex2()` 重点介绍了使用视图修改其底层容器元素的情况。在此清单中，请注意范围 `for` 循环使用引用来访问 `view1` 的每个元素。这些引用最终对应于 `vec1` 中被 `view1` 过滤出的元素。在结果部分中请注意，在执行范围 `for` 循环后，`vec1` 中的正整数元素已被平方。

```
void Ch14_05_ex2()
{
    const char* fmt = "{:8d}";
    constexpr size_t epl_max {10};

    // 创建随机数测试向量
    std::vector<int> vec1 = get_test_vector(71);
    MT::print_ctr("\nvec1（计算平方前）:\n", vec1, fmt, epl_max);

    // 创建正数视图
    auto view1 = vec1 | std::views::filter([](int x) { return x >= 0; });

    // 对正数进行平方运算
    for (auto& val : view1)
        val *= val;

    MT::print_ctr("\nvec1（计算平方后）:\n", vec1, fmt, epl_max);
}
```

### 示例 Ch14_05 – Ch14_05_ex3()

清单 14-5-3 所示的 Ch14_05 的最后一个示例，以函数 `get_test_view()` 的定义开始。请注意，此函数向调用者返回一个视图。在返回视图对象时，你需要确保任何底层容器不会被意外销毁。注意函数 `get_test_view()` 中预处理符号 `STATIC_VECTOR` 的使用。如果定义了此符号，`vec1` 被声明为 `static`；否则，它是一个局部变量。如果返回的视图对象被引用，返回一个底层容器为局部变量的视图将会导致问题。

```
#define STATIC_VECTOR

auto get_test_view(unsigned int seed, const char* fmt, size_t epl_max)
{
    // 创建测试向量
#ifdef STATIC_VECTOR
    static std::vector<int> vec1 {};        // 正确
#else
    std::vector<int> vec1 {};               // 问题
#endif

    // 创建正数的视图
    vec1 = RN::get_vector(30, -200, 200, seed);
    auto view1 = vec1 | std::views::filter([](int x) { return x >= 0; });
    MT::print_ctr("view1:\n", view1, fmt, epl_max);

    // 将视图返回给调用者（如果 vec1 不是 static 则会有问题）
    return view1;
}

void Ch14_05_ex3()
{
    const char* fmt = "{:8d}";
    constexpr size_t epl_max {10};

    auto test_view = get_test_view(77, fmt, epl_max);

    std::print("\ntest_view: ");
#ifdef STATIC_VECTOR
    MT::print_ctr("\n", test_view, fmt, epl_max);
#else
    std::println("invalid view - preprocessor symbol STATIC_VECTOR not defined");
#endif
}
```

`get_test_view()` 和 `Ch14_05_ex3()` 中示例代码的目的是确保你意识到在跨函数边界传递视图对象时可能出现的潜在复杂情况。始终验证视图对象是否引用了可能被过早或意外销毁的底层容器。

以下是示例 Ch14_05 的结果：

以下是本章的关键学习要点：

# 本章小结

*   视图是元素范围的一个窗口。视图的元素通常由底层容器拥有。可以使用迭代器访问视图的元素。
*   所有视图都是惰性求值的。它们也可以使用 `operator|` 进行组合。
*   范围适配器通常用于创建视图对象。视图对象的实例化在常数时间内完成，与底层范围的大小无关。
*   你可以使用范围适配器 `std::views::filter()` 或 `std::views::transform()` 来创建执行过滤或转换操作的视图。
*   范围适配器 `std::views::drop()` 和 `std::views::drop_while()` 从视图的前端开始丢弃元素。相反的范围适配器 `std::views::take()` 和 `std::views::take_while()` 则从前端开始保留元素。
*   范围工厂 `std::views::iota()` 通常用于创建一系列连续的值，而无需底层容器。
*   投影是一个转换函数，在消费元素的值之前应用。命名空间 `std::ranges` 中的大多数算法都支持投影。

脚注 1   2

```
----- Results for example Ch14_05 -----
----- Ch14_05_ex1() -----
vec1:
-126     104     -45    -160     133      85    -121    -133     167     106
116    -121      89     -83     199     -51     138     -83    -107     166
-71       6      87    -180    -159    -145      40     176    -146     116
vec2:
57     -78      15      43       5    -131      44       7      -3     -76
-115    -166    -103     147      29      -9     109     133     -76     183
-38      36      39      -3    -104     149     163     -71    -137     107
view1a:
10816   17689    7225   27889   11236   13456    7921   39601   19044   27556
36    7569    1600   30976   13456
view2a:
3249     225    1849      25    1936      49   21609     841   11881   17689
33489    1296    1521   22201   26569   11449
----- Ch14_05_ex2() -----
vec1 (before calculation of squares):
-126     104     -45    -160     133      85    -121    -133     167     106
116    -121      89     -83     199     -51     138     -83    -107     166
-71       6      87    -180    -159    -145      40     176    -146     116
vec1 (after calculation of squares):
-126   10816     -45    -160   17689    7225    -121    -133   27889   11236
13456    -121    7921     -83   39601     -51   19044     -83    -107   27556
-71      36    7569    -180    -159    -145    1600   30976    -146   13456
----- Ch14_05_ex3() -----
view1:
168      57     102     124     115     156     102      16      77      18
148      86     135     102      35     170      89
test_view:
168      57     102     124     115     156     102      16      77      18
148      86     135     102      35     170      89
```