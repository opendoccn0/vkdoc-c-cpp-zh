# 5. 通用工具库

本章涵盖了通用工具库中的主要类，包括：

*   `std::pair`
*   `std::tuple`
*   `std::variant`
*   `std::optional`
*   `std::any`
*   `std::expected`

类 `std::pair` 和 `std::tuple` 是 STL 自身使用的异构模板容器。这些类在许多实际程序中也很有用。其他四个类封装了其他对象，有时用作简单结构的替代品。其中一些类还维护有关它们所持有的对象的状态信息。

## 异构容器

在许多程序中，通常需要将两个或多个异构对象捆绑为一个单元。例如，一个函数可能需要向其调用者返回多个值——可能是一个 `int` 和一个 `std::string`。另一个常见的例子是将一个键与一个或多个数据值捆绑在一起。这些场景的经典方法是声明一个小的类或结构，将捆绑的对象作为一个单元来维护。虽然这种方法适用于许多用例，但它不适用于对象类型或数量未知的上下文。

在第 7 章中，您将学习如何使用 STL 容器类 `std::map`。这个模板类使用键值对来组织数据。类 `std::map` 使用模板参数来指定键和值的对象类型。为了使像 `std::map` 这样的类有用，键和值必须支持任何对象类型，包括用户定义的类。为了处理这些类型的场景，STL 提供了两个名为 `std::pair` 和 `std::tuple` 的模板类。类 `std::pair` 将两个对象捆绑到一个单元中，而类 `std::tuple` 将任意数量的对象捆绑在一起。STL 本身也使用了这些类。例如，前面提到的 `std::map` 类使用了 `std::pair` 以及您将在本书后面学到的其他 STL 类。本节剩余部分将解释如何使用 `std::pair` 和 `std::tuple`。

### 使用 `std::pair`

`std::pair` 是一个模板类，它将两个异构对象捆绑成一个单元。`std::pair` 的元素可以通过类似结构体的命名成员或通过常量索引进行访问。`std::pair` 类定义了一组丰富的构造函数用于对象创建。非成员函数包括标准的关系运算符集和一个非构造函数的对象创建器。

清单 5-1-1 展示了函数 `Ch05_01_ex1()` 的源代码。该函数详细阐述了创建 `std::pair` 类型对象的几种方法。在 `Ch05_01_ex1()` 的初始代码块中，语句 `std::pair<int, double> pair1 {100, 200.0}` 构造了一个 `std::pair` 对象，它捆绑了 `int` 和 `double` 类型的值。随后的初始化列表为 `pair1` 提供了初始值。下一条语句利用 `std::println()` 打印 `pair1` 的数据值。请注意，此语句使用了 `pair1.first` 和 `pair1.second` 来访问 `pair1` 的第一个元素（`100`）和第二个元素（`200.0`）。如本例所示，任何 `std::pair` 的两个元素都可以使用名称 `first` 和 `second` 来引用。

```cpp
//-------------------------------------------------------------------------
// Ch05_01_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include "Ch05_01.h"
void Ch05_01_ex1()
{
using namespace std::string_literals;
// pair
std::pair pair1 {100, 200.0};
std::println("pair1.first: {:d}  pair1.second: {:.1f}",
pair1.first, pair1.second);
// pair
std::pair pair2 {"Hello, World!", 42LL};
std::println("pair2.first: {:s}  pair2.second: {:d}",
pair2.first, pair2.second);
// using std::make_pair()
auto pair3 = std::make_pair("cm / inch", 2.54f);
std::println("pair3.first: {:s}  pair3.second: {:.2f}",
pair3.first, pair3.second);
// pair - type deduction
std::pair pair4 {"L / U.S. gallon"s, 3.785411784};
std::println("pair4.first: {:s}  pair4.second: {:.9f}",
pair4.first, pair4.second);
}
```

清单 5-1-1
示例 `Ch05_01` – `Ch05_01_ex1()`

`Ch05_01_ex1()` 中的下一个代码块构造了 `pair2`，它捆绑了 `std::string` 和 `long long` 类型的值。在第三个代码块中，`Ch05_01_ex1()` 利用辅助函数 `std::make_pair()` 创建了 `pair3`，这是一个 `std::pair<const char*, float>` 类型的对象。`Ch05_01_ex1()` 中的最后一个代码块利用表达式 `std::pair pair4 {"L / U.S. gallon"s, 3.785411784}` 来构造 `pair4`。请注意，在此语句中，`std::pair` 的使用没有显式指定类型；编译器会推导 `pair4` 的类型。另外，请注意此语句中使用了字面量后缀 `s`；这个后缀强制将 `pair4` 推导为 `std::pair<std::string, double>` 类型。如果没有这个字符串字面量后缀，编译器会将 `pair4` 推导为 `std::pair<const char*, double>` 类型。

清单 5-1-2 展示了 `Ch05_01_ex2()` 的代码。该函数中的起始代码块包含了 `pair1` 到 `pair5` 的定义，它们都是 `std::pair<int, double>` 类型。请注意，`pair3` 是使用 `pair1` 通过拷贝构造的。对于 `pair4` 和 `pair5`，空的初始化列表会将元素 `first` 和 `second` 默认初始化为零。

# C++ `std::pair` 使用示例与详解

## 清单 5-1-2：`std::pair` 基本操作

```cpp
void Ch05_01_ex2()
{
// create std::pairs
std::pair pair1 {100, 200.0};
std::pair pair2 {300, 400.0};
std::pair pair3 {pair1};
std::pair pair4 {};
std::pair pair5 {};
// using first and second
pair4.first = pair1.first;
pair4.second = 350.0;
// using std::get
std::get(pair5) = pair1.first;   // pair5.first = pair1.first
std::get(pair5) = -150.0;        // pair5.second = -150.0
// display values
std::println("pair1.first: {:d}   pair1.second: {:.1f}",
pair1.first, pair1.second);
std::println("pair2.first: {:d}   pair2.second: {:.1f}",
pair2.first, pair2.second);
std::println("pair3.first: {:d}   pair3.second: {:.1f}",
pair3.first, pair3.second);
std::println("pair4.first: {:d}   pair4.second: {:.1f}",
pair4.first, pair4.second);
std::println("pair5.first: {:d}   pair5.second: {:.1f}",
pair5.first, pair5.second);
// relational operators
std::println("\npair1 == pair2: {:s}", pair1 == pair2);
std::println("pair1 == pair3: {:s}", pair1 == pair3);
std::println("pair1 >  pair4: {:s}", pair1 >  pair4);
std::println("pair1 <  pair4: {:s}", pair1 <  pair4);
}
```

在创建 `pair1` 到 `pair5` 之后的代码块演示了如何使用赋值语句来修改 `pair4` 的元素。请注意，这里使用的语法与引用结构体成员的语法相同。下一个代码块利用 `std::get<0>` 和 `std::get<1>` 来给 `pair5.first` 和 `pair5.second` 赋值。全局函数 `std::get<I>(std::pair)` 返回对 `std::pair` 第 `i` 个元素的引用。由于 `std::pair` 只包含两个元素，索引 `0` 和 `1` 分别对应 `std::pair` 的元素 `first` 和 `second`。在 `<>` 中指定的索引值 `I` 必须是一个等于 `0` 或 `1` 的编译时常量。

在一系列 `std::println()` 语句之后，`Ch05_01_ex2()` 中的最后一个代码块说明了两个 `std::pair` 之间关系运算符的用法。使用 `std::pair` 执行关系运算符时，会首先比较每个 `std::pair` 的两个 `first` 元素。如果两个 `first` 相等，则接着比较两个 `second` 以确定结果。在比较两个 `std::pair` 类型的对象时，`first` 和 `second` 的元素类型必须相同，或者必须存在合适的转换。例如，比较 `std::pair<int, float>` 和 `std::pair<int, double>` 类型的两个对象是可以接受的，因为存在适当的类型转换。但是，将 `std::pair<int, float>` 与 `std::pair<int, std::string>` 进行比较将导致编译失败。

## 清单 5-1-3：`std::pair` 与 `std::vector` 及排序

```cpp
void Ch05_01_ex3()
{
// 创建 pair_t 元素的向量
using pair_t = std::pair;
std::vector vec1 { {"Beryllium", 9.0122}, {"Helium", 4.0026},
{"Neon", 20.180}, {"Nitrogen", 14.007}, {"Oxygen", 15.999} };
// 使用 emplace_back 添加更多元素
vec1.emplace_back(std::make_pair("Lithium", 6.94));
vec1.emplace_back(std::make_pair("Fluorine", 18.998));
vec1.emplace_back(std::make_pair("Boron", 10.81));
vec1.emplace_back(std::make_pair("Hydrogen", 1.0080));
vec1.emplace_back(std::make_pair("Carbon", 12.011));
// 用于 std::vector 的打印 lambda
auto print_vec = [](const char* msg, const std::vector& vec)
{
std::print("{:s}", msg);
for (const auto& v : vec)
std::println("{:<12s} {:12.4f}", v.first, v.second);
};
print_vec("\nvec1 (初始值):\n", vec1);
// 使用 std::ranges::sort (operator<)
std::ranges::sort(vec1);
print_vec("\nvec1 (第一次排序后):\n", vec1);
// 使用 std::ranges::sort (自定义谓词)
auto cmp_op = [](const pair_t& pair1, const pair_t& pair2)
{ return pair1.second < pair2.second; };
std::ranges::sort(vec1, cmp_op);
print_vec("\nvec1 (第二次排序后):\n", vec1);
}
```

在第一次调用 `print_vec()` 之后，`Ch05_01_ex3()` 利用 `std::ranges::sort()` 对 `vec1` 的元素进行排序。回顾第 3 章的讨论，`std::ranges::sort()` 的默认关系运算符是 `operator<`。对于当前示例，这意味着使用 `operator<` 比较 `pair1.first`，并在必要时比较 `pair1.second`。随后的代码块 `Ch05_01_ex3()` 也使用了 `std::ranges::sort()`，但定义了一个自定义比较谓词，用于比较 `pair1.second` 和 `pair2.second`。这修改了排序算法，使其按原子质量而非元素名称对 `vec1` 进行升序排序。

## 示例结果

以下是示例 Ch05_01 的结果：

## 使用 std::tuple

`std::tuple` 是一个模板类，它将 *N* 个异构对象的集合打包成一个单一对象。`std::tuple` 类是你在上一节学到的 `std::pair` 类的泛化。与 `std::pair` 类类似，你可以使用 `std::get<I>(std::tuple)` 和编译时常量索引来引用 `std::tuple` 的元素。与 `std::pair` 类不同，`std::tuple` 没有定义命名成员（即 `first` 和 `second`）。

清单 5-2-1 展示了函数 `Ch05_02_01()` 的源代码，该函数演示了各种 `std::tuple` 实例化技术。`Ch05_02_ex1()` 中的第一个代码块定义了一个名为 `tup1` 的四元素元组，其类型为 `std::tuple<int, double, std::string_view, char>`。连接的初始化列表为 `tup1` 的每个元素提供了初始值。随后的一系列 `std::println()` 语句使用 `std::get<I>()` 获取对 `tup1` 元素的引用。

```
//-------------------------------------------------------------------------
// Ch05_02_ex.cpp
//-------------------------------------------------------------------------
#include <tuple>
#include <string_view>
#include <println>
#include <typeinfo>
#include <cassert>
#include "Ch05_02.h"
#include "Point2D.h"

void Ch05_02_ex1()
{
    using namespace std::string_view_literals;

    // 四元素元组 - 显式类型
    std::tuple<int, double, std::string_view, char> tup1
    {10, 20.123456, "Hello, World!", '#'};
    std::println("\nstd::get<0>(tup1): {:d}", std::get<0>(tup1));
    std::println("std::get<1>(tup1): {:f}", std::get<1>(tup1));
    std::println("std::get<2>(tup1): {:s}", std::get<2>(tup1));
    std::println("std::get<3>(tup1): {:c}", std::get<3>(tup1));

    // 四元素元组 - std::make_tuple
    auto tup2 {std::make_tuple(100, 200.123456, "Bonjour le Monde!"sv, '&')};
    static_assert(typeid(tup1) == typeid(tup2));

    std::println("\nstd::get<0>(tup2): {:d}", std::get<0>(tup2));
    std::println("std::get<1>(tup2): {:f}", std::get<1>(tup2));
    std::println("std::get<2>(tup2): {:s}", std::get<2>(tup2));
    std::println("std::get<3>(tup2): {:c}", std::get<3>(tup2));

    // 四元素元组 - 类型推导
    std::tuple tup3 {1000, 2000.123456, "Hallo Welt!"sv, '*'};
    static_assert(typeid(tup1) == typeid(tup3));

    std::println("\nstd::get<0>(tup3): {:d}", std::get<0>(tup3));
    std::println("std::get<1>(tup3): {:f}", std::get<1>(tup3));
    std::println("std::get<2>(tup3): {:s}", std::get<2>(tup3));
    std::println("std::get<3>(tup3): {:c}", std::get<3>(tup3));

    // 使用 std::tuple_size
    std::println("\ntup3_size {:d}", std::tuple_size<decltype(tup3)>::value);

    // 使用 std::tuple_element
    std::println("\ntup3 类型:");
    std::println("{:s}", typeid(std::tuple_element<0, decltype(tup3)>::type).name());
    std::println("{:s}", typeid(std::tuple_element<1, decltype(tup3)>::type).name());
    std::println("{:s}", typeid(std::tuple_element<2, decltype(tup3)>::type).name());
    std::println("{:s}", typeid(std::tuple_element<3, decltype(tup3)>::type).name());
}
```

清单 5-2-1 示例 Ch05_02 – `Ch05_02_ex1()`

`Ch05_02_ex2()` 中的下一个代码块使用 `std::make_tuple()` 实例化 `tup2`。请注意，`std::make_tuple()` 的第三个参数 `"Bonjour le Monde!"sv` 包含了 `std::string_view` 字面量后缀 `sv`。这确保了 `tup1` 和 `tup2` 的类型相同，随后的 `static_assert(typeid(tup1) == typeid(tup2))` 语句也确认了这一点。接下来的代码块利用类型推导来实例化 `tup3`。与 `tup2` 一样，`tup3` 的类型与 `tup1` 匹配。

`Ch05_02_ex1()` 中的最后两个代码块演示了 `std::tuple_size<>` 和 `std::tuple_element<>` 的使用。这两个都是 `std::tuple` 的辅助类。前者获取指定元组中的元素数量。表达式 `std::tuple_size<decltype(tup3)>` 是一个类，而 `::value` 是该类的一个常量成员，表示元组元素的数量。C++ 关键字 `decltype` 用于获取 `tup3` 的类型。类似地，`std::tuple_element<0, decltype(tup3)>` 是一个类，其常量成员 `::type` 提供了 `tup3` 中元素 `0` 的类型。

演示函数 `Ch05_02_ex2()`（如代码清单 5-2-2 所示）展示了使用 `std::tuples` 和 `std::tuple` 元素进行的一些常见操作。该函数首先将 `tup_t` 定义为 `std::tuple<std::string, int, double>` 的别名。在声明元组 `tup0` 到 `tup3` 之后，定义了 lambda 表达式 `print_tup()`，用于打印 `tup_t` 的元素。

```
void Ch05_02_ex2()
{
using tup_t = std::tuple;
// 创建测试元组
tup_t tup0 {"aaaa", 1, 100.0};
tup_t tup1 {"bbbb", 2, 200.0};
tup_t tup2 {"cccc", 3, 300.0};
tup_t tup3 {"dddd", 4, 400.0};
// 打印测试元组
auto print_tup = [](const char* msg, const tup_t& tup)
{
std::println("{:s}: [{:s} | {:d} | {:.2f}]", msg,
std::get(tup), std::get(tup), std::get(tup));
};
print_tup("\ntup0 (初始值)", tup0);
print_tup("tup1 (初始值)", tup1);
print_tup("tup2 (初始值)", tup2);
print_tup("tup3 (初始值)", tup3);
// 修改元素
tup_t tup4 {tup0};
print_tup("\ntup4 (初始值)", tup4);
std::get(tup4) = "AAAA";
std::get(tup4) *= -1;
std::get(tup4) /= std::get(tup3);
print_tup("tup4 (修改后)", tup4);
// 关系运算符
auto tup5 {tup0};
print_tup("\ntup5 (初始值)", tup5);
std::println("tup0 == tup5: {:s}", tup0 == tup5);
std::get(tup5) *= 1.5;
print_tup("\ntup5 (修改后)", tup5);
std::println("tup0 (tup5) -= 7;
print_tup("\ntup5 (修改后)", tup5);
std::println("tup0 <  tup5: {:s}", tup0 <  tup5);
}
代码清单 5-2-2
示例 Ch05_02 – Ch05_02_ex2()
```

在打印元组之后，`Ch05_02_ex2()` 利用 `std::get<I>()` 使用 `tup4` 的元素执行简单计算。`Ch05_02_ex2()` 中的最后一个代码块演示了 `std::tuple` 关系运算符的使用。这些运算符对两个 `std::tuple` 中的对应元素进行字典序比较。比较操作在确定明确结果后终止。这意味着对于第一个 `tup0 < tup5` 操作，会检查所有三个元组元素；对于第二个 `tup0 < tup5` 操作，无需比较两个 `double` 即可获得明确结果。

代码清单 5-2-3 展示了模板函数 `print_tuple()` 和示例函数 `Ch05_02_ex3()` 的源代码。`Ch05_02_ex3()` 的目的是解释 `print_tuple()` 的工作原理，该函数用于打印 `std::tuple` 的元素。

```
template 
constexpr void print_tuple(const char* msg, const std::tuple& tup)
{
if constexpr(I == 0)
std::print("{:s}", msg);
if constexpr(I (tup));
print_tuple(msg, tup);
}
else
std::println(" |");
}
void Ch05_02_ex3()
{
using namespace std::numbers;
using namespace std::string_literals;
using namespace std::string_view_literals;
using point2d_t = Point2D;
// 使用 print_tuple
auto tup1 = std::make_tuple("Black"s, 1, pi);
print_tuple("tup1:", tup1);
auto tup2 = std::make_tuple(pi * 2, "Blue"s, -1, "NFC North"sv);
print_tuple("tup2:", tup2);
auto tup3 = std::make_tuple("Chicago Bears"sv, "Detroit Lions"sv,
"Green Bay Packers"sv, "Minnesota Vikings"sv);
print_tuple("tup3:", tup3);
auto tup4 = std::make_tuple(point2d_t {10, 20}, "upper left"s,
point2d_t {100, 125}, "lower right"s, ln2_v);
print_tuple("tup4:", tup4);
}
代码清单 5-2-3
示例 Ch05_02 – Ch05_02_ex3()
```

在代码清单 5-2-3 中，请注意模板函数 `print_tuple()` 指定了两个参数。参数 `size_t I` 对应于 `std::get<I>()` 所需的元素索引。注意 `I` 的默认值为零。另一个模板参数 `typename... TUP_Ts` 是一个模板参数包。^(¹²) 模板参数包是一种接受零个或多个模板参数的模板参数。对于模板函数 `print_tuple()`，`TUP_Ts` 体现了参数 `const std::tuple<TUP_Ts...>& tup` 的元素类型。这里使用的语法便于使用 `print_tuple()` 打印任何有效 `std::tuple` 的元素。

理解 `print_tuple()` 工作原理的最佳方式是深入一个示例。在其 `using` 语句之后，函数 `Ch05_02_ex3()` 利用 `std::make_tuple("Black"s, 1, pi)` 构造 `tup1`，其类型对应于 `std::tuple<std::string, int, double>`。然后函数 `Ch05_02_ex3()` 使用 `print_tuple("tup1:", tup1)` 打印 `tup1` 的元素。请注意，这里没有指定模板参数 `I`，这意味着它默认为零。另外，请注意 `tup1` 的参数包 `TUP_Ts` 对应于 `std::string`、`int` 和 `double`。

`print_tuple()` 的第一个表达式比较 `I == 0`。如果为 `true`，则随后的 `std::print("{:s}", msg)` 打印 `msg`，这发生在首次进入 `print_tuple()` 时。`print_tuple()` 中的下一个表达式 `if constexpr(I < sizeof...(TUP_Ts))`^(¹³) 将 `I` 与 `TUP_Ts` 中的模板参数数量进行比较。如果 `constexpr` (`I < sizeof... (TUP_Ts))` 为 `false`，则表示所有元组元素都已打印完毕，`print_tuple()` 调用 `std::println(" |")` 来结束 `std::tuple` 的打印操作。

### 模板函数 `print_tuple()` 的工作原理

如果 `constexpr (I < sizeof...(TUP_Ts))` 为 `true`，`print_tuple()` 会执行 `std::get<I>(tuple)` 来检索并打印 `tup` 的第 `i` 个元素。请注意，`std::println()` 使用了格式说明符 `{}`。回想一下，`{}` 是给定类型的默认格式说明符（假设已定义）。此处无法使用特定于类型的格式说明符（例如 `{:d}`、`{:s}` 等），因为 `print_tuple()` 需要能够处理任何 `std::tuple`。

在调用 `std::println()` 之后，`print_tuple()` 利用 `print_tuple<I + 1>(msg, tup)` 递归地打印 `tup` 的下一个元素。这里需要认识到，模板函数 `print_tuple()` 是*编译时*递归的。^(¹⁴) 在模板实例化期间，每次使用 `print_tuple<I+1>(msg, tup)` 都会迫使编译器为 `print_tuple()` 的另一个实例生成代码。^(¹⁵) `Ch05_02_ex3()` 中的其余代码演示了使用各种测试元组对 `print_tuple()` 的额外用法。

### 使用 `std::tie()` 和结构化绑定解包 `std::tuple`

代码清单 5-2-4 展示了 `Ch05_02_ex4()` 的源代码，该函数利用 `std::tie()` 解包 `std::tuple` 的元素。`std::tie()` 的第一次使用解包了 `tup1` 的所有元素，并将这些值赋给局部变量。更具体地说，`std::tie()` 返回一个包含指定变量引用的 `std::tuple`。执行赋值运算符 `std::tuple<Types...>operator=` 会将 `tup1` 的每个元素复制到其对应的 `std::tie()` 变量中。`std::tie()` 的第二次出现演示了 `std::ignore` 的使用，它代表一个未指定的类型，在解包 `tup1` 时基本上会跳过相应的元素。

```
void Ch05_02_ex4()
{
    using namespace std::string_literals;

    // 使用 std::tie 解包 tuple
    int x1 {};
    std::string s1 {}, s2 {}, s3 {};
    auto tup1 = std::make_tuple(1, "one"s, "eins"s, "uno"s);
    std::tie(x1, s1, s2, s3) = tup1;
    std::println("x1: {:d}  s1: {:s}  s2: {:s}  s3: {:s}", x1, s1, s2, s3);

    // 使用 std::tie 和 std::ignore 解包 tuple
    s2 = "****";
    std::tie(x1, s1, std::ignore, s3) = tup1;
    std::println("x1: {:d}  s1: {:s}  s2: {:s}  s3: {:s}", x1, s1, s2, s3);

    // 使用结构化绑定解包 tuple
    auto tup2 {std::make_tuple(2, "two"s, "zwei"s, "dos"s)};
    auto [x2, s4, s5, s6] = tup2;
    std::println("x2: {:d}  s4: {:s}  s5: {:s}  s6: {:s}", x2, s4, s5, s6);

    // 使用 std::tuple_cat (示例 1)
    auto tup3 {std::make_tuple(3, "three"s, "drei"s, "tres"s)};
    auto tup4 {std::make_tuple(4, "four"s, "veir"s, "cuatro"s)};
    auto tup5 = std::tuple_cat(tup3, tup4);
    print_tuple("\ntup5: ", tup5);
    std::println("tup5 size: {:d}", std::tuple_size::value);

    // 使用 std::tuple_cat (示例 2)
    auto tup6 = std::tuple_cat(tup3, std::make_tuple(10.5, 20.8), tup4);
    print_tuple("\ntup6: ", tup6);
    std::println("tup6 size: {:d}", std::tuple_size::value);
}

清单 5-2-4
示例 Ch05_02 – Ch05_02_ex4()
```

下一个代码块利用结构化绑定来解包 `tup2` 的元素。请注意，使用结构化绑定时，必须使用 `auto` 关键字，因为此构造利用了自动类型推导。除了 `std::tuple`，结构化绑定还可用于解包 `std::pair`、`struct`、`std::array` 或 C 风格数组的元素。它还可以用于从函数返回多个值。你将在第 7 章中看到更多结构化绑定的示例。

### 使用 `std::tuple_cat()` 拼接 `std::tuple`

`Ch05_02_ex4()` 的最后两个代码块使用了 `std::tuple_cat()` 来执行 `std::tuple` 的拼接。在第一个代码块中，表达式 `tup5 = std::tuple_cat(tup3, tup4)` 将 `tup3` 和 `tup4` 拼接成一个新构造的 `std::tuple`，命名为 `tup5`。拼接操作从左到右执行，使用源 `std::tuple` 的类型和值。函数也可以使用 `std::tuple_cat()` 来拼接两个以上的 `std::tuple`，如第二个 `std::tuple` 使用示例所示。

### 示例 Ch05_02 的结果

以下是示例 Ch05_02 的结果：

```
----- Results for example Ch05_02 -----
----- Ch05_02_ex1() -----
std::get(tup1): 10
std::get(tup1): 20.123456
std::get(tup1): Hello, World!
std::get(tup1): #
std::get(tup2): 100
std::get(tup2): 200.123456
std::get(tup2): Bonjour le Monde!
std::get(tup2): &
std::get(tup3): 1000
std::get(tup3): 2000.123456
std::get(tup3): Hallo Welt!
std::get(tup3): *
tup3_size 4
tup3 types:
int
double
class std::basic_string_view >
char
----- Ch05_02_ex2() -----
tup0 (initial value): [aaaa | 1 | 100.00]
tup1 (initial value): [bbbb | 2 | 200.00]
tup2 (initial value): [cccc | 3 | 300.00]
tup3 (initial value): [dddd | 4 | 400.00]
tup4 (initial value): [aaaa | 1 | 100.00]
tup4 (after modifications): [AAAA | -1 | 0.25]
tup5 (initial value): [aaaa | 1 | 100.00]
tup0 == tup5: true
tup5 (after modification): [aaaa | 1 | 150.00]
tup0 <  tup5: true
tup5 (after modification): [aaaa | -6 | 150.00]
tup0 <  tup5: false
----- Ch05_02_ex3() -----
tup1: | Black | 1 | 3.141592653589793 |
tup2: | 6.283185307179586 | Blue | -1 | NFC North |
tup3: | Chicago Bears | Detroit Lions | Green Bay Packers | Minnesota Vikings |
tup4: | (10, 20) | upper left | (100, 125) | lower right | 0.6931472 |
----- Ch05_02_ex4() -----
x1: 1  s1: one  s2: eins  s3: uno
x1: 1  s1: one  s2: ****  s3: uno
x2: 2  s4: two  s5: zwei  s6: dos
tup5:  | 3 | three | drei | tres | 4 | four | veir | cuatro |
tup5 size: 8
tup6:  | 3 | three | drei | tres | 10.5 | 20.8 | 4 | four | veir | cuatro |
tup6 size: 10
```

本节解释如何使用 STL 工具类 `std::variant`、`std::optional`、`std::any` 和 `std::expected`。这些类通常持有零个或多个对象以及状态信息。它们通常用于简化函数之间的数据交换。

### 使用 `std::variant`

`std::variant` 是一个 C++ 模板类，它持有一个来自指定备选类型集合的单一值。此模板类的目的是为 C 风格的 `union` 提供类型安全的替代品。在继续之前，有必要指出，尽管有其预期用途，`std::variant` 和 `union` 是不同的构造，前者并不能完全复制后者的能力。然而，在大多数使用场景中，`std::variant` 是比 `union` 更优的替代方案。在那些需要 `union` 独特能力的情况下，例如对基本类型进行底层字节操作，你仍然可以使用 `union`。

源代码示例 Ch05_03 重点介绍了使用 `std::variant` 的基本操作。清单 5-3-1 展示了 `Ch05_03_ex1()` 的源代码。

```
//-------------------------------------------------------------------------
// Ch05_03_ex.cpp
//-------------------------------------------------------------------------
#include <variant>
#include <numbers>
#include <print>
#include "Ch05_03.h"
#include "Rect.h"

void Ch05_03_ex1()
{
    std::variant<double, int> var1 {};

    // 使用 var1 存储 double
    var1 = std::numbers::pi;
    std::println("\nstd::get<0>(var1):      {}", std::get<0>(var1));
    std::println("std::get<double>(var1): {}", std::get<double>(var1));

    // 使用 var1 存储 int
    var1 = 100;
    std::println("\nstd::get<1>(var1):      {}", std::get<1>(var1));
    std::println("std::get<int>(var1):    {}", std::get<int>(var1));

    // 错误的 variant 访问会生成异常
    try
    {
        auto bad_access = std::get<double>(var1);
        std::println("\nbad_access: {}", bad_access);
    }
    catch (const std::bad_variant_access& ex)
    {
        std::println("\ncaught exception:       {}", ex.what());
    }

    // 使用 std::get_if (示例 1)
    std::print("\nstd::get_if<double>(&var1):   ");
    if (const double* p_double = std::get_if<double>(&var1))
        std::println("*p_double = {}", *p_double);
    else
        std::println("failed as expected\n");

    // 使用 std::get_if (示例 2)
    std::print("std::get_if<int>(&var1):      ");
    if (const int* p_int = std::get_if<int>(&var1))
        std::println("*p_int = {}", *p_int);
    else
        std::println("unexpected error");
}
```

清单 5-3-1 示例 Ch05_03 – `Ch05_03_ex1()`

函数 `Ch05_03_ex1()` 以语句 `std::variant<double, int> var1 {}` 开头。这定义了 `var1` 为一个 `std::variant`，能够持有两个备选值，要么是 `double`，要么是 `int`。后续代码块的第一个表达式使用 `var1 = std::numbers::pi` 将 `pi` 存储到 `var1` 中。接下来的两个 `std::println()` 语句演示了访问 `std::variant` 中当前值的两种不同方法。第一种方法使用 `std::get<0>(var1)`。当使用 `std::get<>()` 访问 `std::variant` 中的值时，索引 `0` 对应第一个备选类型，索引 `1` 对应第二个备选类型，依此类推。对于 `var1`，这意味着索引 `0` 和 `1` 分别用于访问 `double` 和 `int`。第二个 `std::println()` 语句使用 `std::get<double>(var1)` 来检索当前存储在 `var1` 中的 `double` 值。`Ch05_03_ex1()` 中的下一个代码块演示了使用 `var1` 存储 `int`。请注意，两个 `std::get<>` 语句分别使用了模板参数 `1` 和 `int`。

辅助函数 `std::get<>()` 如果用于访问不持有当前值的 `std::variant` 备选类型，则会抛出 `std::bad_variant_access` 异常。`Ch05_03_ex1()` 中的 `try`-`catch` 结构演示了这一点。`try` 块中的第一个语句 `std::get<double>(var1)` 是无效的，因为 `var1` 当前持有一个 `int`。执行此语句会生成一个异常，该异常在随后的 `catch` 块中被捕获。

`std::variant` 的值也可以使用 `std::get_if<>()` 进行访问。`std::get_if<>()` 的模板参数可以是常量索引或类型，与 `std::get<>()` 类似。这两个非成员函数的主要区别在于，`std::get_if<>()` 在访问无效时会返回 `nullptr`，而不是抛出异常。`Ch05_03_ex1()` 中的最后两个代码块演示了 `std::get_if<>()` 的正确用法。

清单 5-3-2-1 展示了 `Rect` 类的源代码，该类将在本示例及其他示例中后续使用。`Rect` 类维护矩形的属性。它还定义了相关的比较运算符和格式化函数。请注意，`operator<=>` 和 `operator==` 使用 `area()` 执行其操作。

```markdown
# Rect 类定义与实现

```cpp
//-------------------------------------------------------------------------
// Rect.h
//-------------------------------------------------------------------------
#ifndef RECT_H_
#define RECT_H_
#include <format>
#include <iostream>
#include <string>

class Rect
{
    friend struct std::formatter;

public:
    // 构造函数
    Rect() = default;
    Rect(unsigned int x, unsigned int y, unsigned int w, unsigned int h) :
        m_X(x), m_Y(y), m_W(w), m_H(h) {}
    ~Rect();

    // 访问器
    unsigned int X() const { return m_X; }
    unsigned int Y() const { return m_Y; }
    unsigned int W() const { return m_W; }
    unsigned int H() const { return m_H; }
    unsigned int& X() { return m_X; }
    unsigned int& Y() { return m_Y; }
    unsigned int& W() { return m_W; }
    unsigned int& H() { return m_H; }

    void set(unsigned int x, unsigned int y, unsigned int w, unsigned int h)
    { m_X = x; m_Y = y; m_W = w; m_H = h; }

    // 公有成员函数
    unsigned int area() const { return m_W * m_H; }

    // 运算符（参见 Rect.cpp）
    friend bool operator<(const Rect& rect1, const Rect& rect2)
    { return rect1.area() < rect2.area(); }

    inline bool operator==(const Rect& rect1, const Rect& rect2)
    { return rect1.area() == rect2.area(); }

    // 类 Rect 格式化器
    template<> struct std::formatter<Rect> : std::formatter<std::string>
    {
        constexpr auto parse(std::format_parse_context& fpc)
        { return fpc.begin(); }

        auto format(const Rect& rect, std::format_context& fc) const
        { return std::format_to(fc.out(), "{}", rect.to_str()); }
    };
};

#endif
```

```cpp
//-------------------------------------------------------------------------
// Rect.cpp
//-------------------------------------------------------------------------
#include <format>
#include <iostream>
#include <iterator>
#include <string>

#include "Rect.h"
#include "Common.h"

Rect::~Rect()
{
    //  std::println("Rect::~Rect()");    // 仅用于演示目的
}

std::ostream& operator<<(std::ostream& os, const Rect& rect)
{
    os << rect.to_str();
    return os;
}

std::string Rect::to_str() const
{
    std::string s{};
    std::format_to(std::back_inserter(s), "[({:d}, {:d}, {:d}, {:d}) ",
                   m_X, m_Y, m_W, m_H);
    std::format_to(std::back_inserter(s), "{:d}]", area());
    return s;
}
```

## 清单 5-3-2-1 示例 Ch05_03 – Rect 类

## 清单 5-3-2-2 展示了函数 `Ch05_03_ex2()` 的源代码。函数 `Ch05_03_ex2()` 演示了如何使用一个包含 `Rect` 或 `std::string` 类型对象的 `std::variant`。该函数中的第一个代码块使用 `var1.emplace<0>(Rect(10, 20, 30, 40))` 将一个 `Rect` 对象存储到 `var1` 中。`std::variant::emplace<>()` 函数执行就地对象构造，就像您已经见过的其他 `emplace()` 函数一样。随后对 `std::holds_alternative<Rect>(var1)` 的调用，如果 `var1` 当前持有 `Rect` 类型的值，则返回 `true`；否则返回 `false`。另外，请注意此代码块中使用了 `var1.index()`，它返回当前持有对象的索引。

```cpp
void Ch05_03_ex2()
{
    std::variant<Rect, std::string> var1 {};

    // 使用 emplace 和 holds_alternative（示例 1）
    var1.emplace<Rect>(Rect(10, 20, 30, 40));
    if (std::holds_alternative<Rect>(var1))
        std::println("\nvar1 (Rect):   {}", std::get<Rect>(var1));
    std::println("var1.index(): {:d}", var1.index());

    // 使用 emplace 和 holds_alternative（示例 2）
    var1.emplace<std::string>("one, two, three, four");
    if (std::holds_alternative<std::string>(var1))
        std::println("\nvar1 (std::string): {}", std::get<std::string>(var1));
    std::println("var1.index(): {:d}", var1.index());
}
```

## 清单 5-3-2-2 示例 Ch05_03 – Ch05_03_ex2()

`Ch05_03_ex2()` 中的第二个代码块使用 `var1.emplace<1>("one, two, three, four")` 将一个 `std::string` 存储到 `var1` 中。这里值得指出的是，与 `union` 不同，`std::variant` 类确保在存储新对象时执行任何适用的析构函数。要观察这一点，请移除 `Rect` 析构函数中 `std::println()` 语句的注释并运行代码。

清单 5-3-3 展示了 `Ch05_03_ex3()` 的源代码。此示例重点介绍了比较运算符和 `std::variant` 的使用。
```

### `void Ch05_03_ex3()`

```cpp
void Ch05_03_ex3()
{
    using namespace std::string_literals;
    using var_t = std::variant;
    var_t var1 {"red"s};
    var_t var2 {"red"s};
    var_t var3 {"green"s};
    var_t var4 {10};
    // 比较运算符（相同索引，相同值）
    std::println("\nvar1 == var2: {:s}", var1 == var2);
    std::println("var1 != var2: {:s}", var1 != var2);
    std::println("var1   var2: {:s}", var1 >  var2);
    std::println("var1 >= var2: {:s}", var1 >= var2);
    // 比较运算符（相同索引，不同值）
    std::println("\nvar1 == var3: {:s}", var1 == var3);
    std::println("var1 != var3: {:s}", var1 != var3);
    std::println("var1   var3: {:s}", var1 >  var3);
    std::println("var1 >= var3: {:s}", var1 >= var3);
    // 比较运算符（不同索引，不同值）
    std::println("\nvar1 == var4: {:s}", var1 == var4);
    std::println("var1 != var4: {:s}", var1 != var4);
    std::println("var1   var4: {:s}", var1 >  var4);
    std::println("var1 >= var4: {:s}", var1 >= var4);
}
```

清单 5-3-3

示例 Ch05_03 – `Ch05_03_ex3()`

表 5-1 总结了每个比较运算符的具体操作和结果。在此表中，`v` 和 `w` 是 `std::variant` 类型的对象，`i = v.index()`。当且仅当 `variant` 包含一个值时，函数 `std::variant::valueless_by_exception()` 返回 `false`。如果在值初始化或类型更改期间抛出异常，`variant` 可能会变为 `valueless_by_exception()`。从上到下阅读，表 5-1 的条件列显示了每个比较运算符的不同比较（按执行顺序）。此列有些复杂，因为比较运算符会考虑索引和 `valueless_by_exception()`。这里需要认识到的重要一点是，如果索引相同且 `std::variant` 不是 `valueless_by_exception()`，则比较运算符执行标准比较。

### 表 5-1 `std::variant` 的比较运算符

| 运算符 | 条件 | 返回值 |
| --- | --- | --- |
| `v == w` | `v.index() != w.index()`<br>`v.valueless_by_exception()`<br>否则 | `false`<br>`true`<br>`get<i>(v) == get<i>(w)` |
| `v != w` | `v.index() != w.index()`<br>`v.valueless_by_exception()`<br>否则 | `true`<br>`false`<br>`get<i>(v) != get<i>(w)` |
| `v < w` | `w.valueless_by_exception()`<br>`v.valueless_by_exception()`<br>`v.index() < w.index()`<br>`v.index() > w.index()`<br>否则 | `false`<br>`true`<br>`true`<br>`false`<br>`get<i>(v) < get<i>(w)` |
| `v > w` | `v.valueless_by_exception()`<br>`w.valueless_by_exception()`<br>`v.index() > w.index()`<br>`v.index() < w.index()`<br>否则 | `false`<br>`true`<br>`true`<br>`false`<br>`get<i>(v) > get<i>(w)` |
| `v <= w` | `v.valueless_by_exception()`<br>`w.valueless_by_exception()`<br>`v.index() < w.index()`<br>`v.index() > w.index()`<br>否则 | `true`<br>`false`<br>`true`<br>`false`<br>`get<i>(v) <= get<i>(w)` |
| `v >= w` | `w.valueless_by_exception()`<br>`v.valueless_by_exception()`<br>`v.index() > w.index()`<br>`v.index() < w.index()`<br>否则 | `true`<br>`false`<br>`true`<br>`false`<br>`get<i>(v) >= get<i>(w)` |
| `v <=> w` | `v.valueless_by_exception() && w.valueless_by_exception()`<br>`v.valueless_by_exception()`<br>`w.valueless_by_exception()`<br>`c = v.index() <=> w.index(); c != 0`<br>否则 | `strong_ordering::equal`<br>`strong_ordering::less`<br>`strong_ordering::greater`<br>`c`<br>`get<i>(v) <=> get<i>(w)` |

以下是示例 Ch05_03 的结果：

```
----- Results for example Ch05_03 -----
----- Ch05_03_ex1() -----
std::get(var1):      3.141592653589793
std::get(var1): 3.141592653589793
std::get(var1):      100
std::get(var1):    100
caught exception:       bad variant access
get_if(var1):   failed as expected
get_if(var1):      *p_int = 100
----- Ch05_03_ex2() -----
var1 (Rect):   [(10, 20, 30, 40) 1200]
var1.index(): 0
var1 (std::string): one, two, three, four
var1.index(): 1
----- Ch05_03_ex3() -----
var1 == var2: true
var1 != var2: false
var1   var2: false
var1 >= var2: true
var1 == var3: false
var1 != var3: true
var1   var3: true
var1 >= var3: true
var1 == var4: false
var1 != var4: true
var1   var4: false
var1 >= var4: false
```

### 使用 `std::optional`

`std::optional` 对象是一个模板类，它封装并管理另一个可能不存在或存在的对象。`std::optional` 对象有时被用来从可能失败的函数中返回值。`std::optional` 对象的状态是二元的；它要么包含一个对象，要么什么都不包含。如果一个 `std::optional` 对象包含另一个对象，那么该对象的析构函数会在持有它的 `std::optional` 的析构函数执行期间被执行。

源代码示例 Ch05_04 重点展示了 `std::optional` 对象的一些常规用法。清单 5-4-1-1 展示了类 `Nut` 的源代码。示例 Ch05_04 使用这个类来说明 `std::optional` 对象的用法。它也会在后续章节中被使用。

## Nut.h

```cpp
#ifndef NUT_H_
#define NUT_H_
#include 
#include 
#include 
#include 
class Nut
{
friend struct std::formatter;
public:
// 枚举 Type 中元素的顺序必须与 s_Nuts 中的元素匹配（参见 Nut.cpp）
enum class Type : unsigned int
{Almond, Cashew, Chestnut, Hazelnut, Pecan, Pistachio, Walnut};
// 构造函数
Nut() = default;
Nut(const std::string& name, unsigned int energy_kj, float carbohydrates,
float fat, float protein) : m_Name {name}, m_EnergyKj {energy_kj},
m_Carbohydrates {carbohydrates}, m_Fat {fat}, m_Protein {protein}
{
m_EnergyKcal = static_cast(m_EnergyKj * 0.239f + 0.5f);
}
// 访问器
std::string Name() const { return m_Name; }
unsigned int EnergyKj() const { return m_EnergyKj; }
unsigned int EnergyKcal() const { return m_EnergyKcal; }
float Carbohydrates() const { return m_Carbohydrates; }
float Fat() const { return m_Fat; }
float Protein() const { return m_Protein; }
// 运算符
friend auto operator(const Nut& nut1, const Nut& nut2)
{ return nut1.m_Name  nut2.m_Name; }
friend bool operator==(const Nut& nut1, const Nut& nut2)
{ return nut1.m_Name == nut2.m_Name; }
friend std::ostream& operator get_vector();
static std::string title_str();
private:
// 私有成员函数（参见 Nut.cpp）
std::string to_str() const;
// 私有属性
std::string m_Name {};              // 坚果名称
unsigned int m_EnergyKj {};         // 每 100 克能量（千焦）
unsigned int m_EnergyKcal {};       // 每 100 克能量（千卡）
float m_Carbohydrates {};           // 每 100 克碳水化合物（克）
float m_Fat {};                     // 每 100 克脂肪（克）
float m_Protein {};                 // 每 100 克蛋白质（克）
};
// 类 Nut 的格式化器
template  struct std::formatter : std::formatter
{
constexpr auto parse(std::format_parse_context& pc)
{ return pc.begin(); }
auto format(const Nut& nut, std::format_context& fc) const
{ return std::format_to(fc.out(), "{}", nut.to_str()); }
};
#endif
```

## Nut.cpp

```cpp
#include 
#include 
#include 
#include 
#include 
#include "Nut.h"
namespace
{
const std::array s_Nuts
{
// 下面对象的顺序必须与枚举 Nut::Type 匹配（参见 Nut.h）
Nut {"Almond", 2423, 21.6f, 49.9f, 21.2f},
Nut {"Cashew", 553, 30.19f, 43.85f, 18.22f},
Nut {"Chestnut", 820, 28.0f, 1.3f, 1.6f},
Nut {"Hazelnut", 2629, 16.7f, 60.75f, 15.95f},
Nut {"Pecan", 2889, 13.86f, 71.97f, 9.17f},
Nut {"Pistachio", 2351, 27.51f, 45.39f, 20.27f},
Nut {"Walnut", 2738, 13.71f, 65.21f, 15.23f},
};
}
Nut Nut::get_nut(Nut::Type type)
{
auto t = static_cast(type);
if (t >= s_Nuts.size())
throw std::runtime_error("Nut::get_nut() - 无效类型");
return s_Nuts[t];
}
std::string Nut::get_type_string(Nut::Type type)
{
auto t = static_cast(type);
if (t >= s_Nuts.size())
throw std::runtime_error("Nut::get_type_string() - 无效类型");
return s_Nuts[t].m_Name;
}
std::vector Nut::get_vector()
{
std::vector nuts(s_Nuts.begin(), s_Nuts.end());
return nuts;
}
std::string Nut::to_str() const
{
std::string s {};
std::format_to(std::back_inserter(s), "[{:11d}", m_EnergyKj);
std::format_to(std::back_inserter(s), "{:>11d}", m_EnergyKcal);
std::format_to(std::back_inserter(s), "{:>11.2f}", m_Carbohydrates);
std::format_to(std::back_inserter(s), "{:>11.2f}", m_Fat);
std::format_to(std::back_inserter(s), "{:>11.2f}]", m_Protein);
return s;
}
std::string Nut::title_str()
{
std::string s {};
std::format_to(std::back_inserter(s), "\n{:11s}", "EnKj");
std::format_to(std::back_inserter(s), "{:>12s}", "EnKcal");
std::format_to(std::back_inserter(s), "{:>11s}", "Carbs");
std::format_to(std::back_inserter(s), "{:>11s}", "Fat");
std::format_to(std::back_inserter(s), "{:>12s}\n", "Protein");
s += std::string(72, '=');
s += '\n';
return s;
}
```

清单 5-4-1-1 示例 `Ch05_04` – 类 `Nut`

## `Nut` 类与 `std::optional` 示例说明

清单 5-4-1-1 的第一部分展示了类 `Nut` 的头文件。在类定义的开头附近，有一个名为 `Type` 的 `enum`，它为 `Nut.cpp` 中预定义的 `Nut` 对象定义了符号名称。类 `Nut` 的参数化构造函数需要一个 `std::string` 类型的名称以及各种营养值。接下来是一系列访问器函数。随后是 `operator<=>` 和 `operator==` 的定义^(¹⁶)。请注意，这些运算符使用属性 `m_Name` 进行比较。杂项部分包含了示例程序用于获取 `Nut` 对象或其他相关数据的 `static` 函数的声明。文件 `Nut.cpp` 以一个匿名 `namespace` 开头，其中包含一个预定义 `Nut` 对象的 `std::array`。`Nut.cpp` 中的其余代码包括前面提到的 `static` 函数的定义以及一些格式化函数。

### `Ch05_04_ex1()` 函数

函数 `Ch05_04_ex1()` 演示了如何判断一个 `std::optional` 对象是否包含值。清单 5-4-1-2 展示了 `Ch05_04_ex1()` 的代码。

```
//-------------------------------------------------------------------------
// Ch05_04_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include "Ch05_04.h"
#include "Nut.h"
void Ch05_04_ex1()
{
// std::optional objects
std::optional nut1 {Nut::get_nut(Nut::Type::Almond)};
std::optional nut2 {Nut::get_nut(Nut::Type::Pecan)};
std::optional nut3 {};
std::print("{:s}", Nut::title_str());
// using has_value()
if (nut1.has_value())
std::println("{}", nut1.value());
else
std::println("no value");
// using operator bool()
if (nut2)
std::println("{}", *nut2);
else
std::println("no value");
if (nut3)
std::println("{}", *nut3);
else
std::println("no value");
}
Listing 5-4-1-2
Example Ch05_04 – Ch05_04_ex1()
```

在清单 5-4-1-2 中，函数 `Ch05_04_ex1()` 以定义几个 `std::optional<Nut>` 对象开始。前两个对象 `nut1` 和 `nut2` 包含的 `Nut` 对象涵盖了杏仁和山核桃的营养数据。对象 `nut3` 是一个不包含 `Nut` 对象的 `std::optional<Nut>` 对象。虽然本示例未使用，但函数可以执行 `std::optional::operator=` 来为 `nut3` 赋值。

`Ch05_04_ex1()` 中的第二个代码块使用 `nut1.has_value()` 来测试 `nut1` 是否包含值。成员函数 `has_value()` 返回一个 `bool` 值，表示包含值（`true`）或不包含值（`false`）。如果 `nut1` 包含值，随后的 `std::println()` 调用会执行 `nut1.value()` 以获取当前 `Nut` 值的引用用于打印。这里需要注意的一个重要事项是，如果 `std::optional::value()` 用于一个不包含值的对象，它会抛出 `std::bad_optional_access` 异常。

下一个代码块演示了检查 `std::optional` 对象是否包含值的另一种方法。语句 `if (nut2)` 利用了 `std::optional::bool()`，其执行的操作与 `has_value()` 相同。请注意在随后的 `std::println()` 语句中使用了（解引用）`operator*()` 来访问 `nut2` 中包含的值。最后一个代码块演示了使用一个不包含值的 `std::optional<Nut>` 对象。

### `Ch05_04_ex2()` 函数

清单 5-4-2 展示了函数 `Ch05_04_ex2()` 的代码，该函数说明了 `std::optional` 关系运算符的用法。在将 `nut1` 到 `nut5` 初始化之后，`Ch05_04_ex2()` 使用对象 `nut1` 到 `nut3` 进行比较，这些对象都包含值。对于这些比较，会使用类 `Nut` 定义的关系运算符。下一个代码块比较了 `nut1` 和 `nut4`。请注意，`nut4` 不包含值。

```
void Ch05_04_ex2()
{
// create std::optional test objects
std::optional nut1 {Nut::get_nut(Nut::Type::Pecan)};
std::optional nut2 {nut1};
std::optional nut3 {Nut::get_nut(Nut::Type::Walnut)};
std::optional nut4 {};
Nut nut5 {Nut::get_nut(Nut::Type::Almond)};     // value object
std::println("nut1 name: {}", nut1.has_value() ? nut1->Name() : "no value");
std::println("nut2 name: {}", nut2.has_value() ? nut2->Name() : "no value");
std::println("nut3 name: {}", nut3.has_value() ? nut3->Name() : "no value");
std::println("nut4 name: {}", nut4.has_value() ? nut4->Name() : "no value");
std::println("nut5 name: {}", nut5.Name());
// Relational operators - example 1
std::println("\ncomparisons using two std::optional");
std::println("nut1 == nut2: {:s}", nut1 == nut2);
std::println("nut1   nut2: {:s}", nut1 >  nut2);
std::println("\nnut1 == nut3: {:s}", nut1 == nut3);
std::println("nut1   nut3: {:s}", nut1 >  nut3);
// Relational operators - example 2
std::println("\ncomparisons using std::optional and no value");
std::println("nut1 == nut4: {:s}", nut1 == nut4);
std::println("nut1   nut4: {:s}", nut1 >  nut4);
// Relational operators - example 3
std::println("\ncomparisons using std::optional and std::nullopt");
std::println("nut1 == std::nullopt: {:s}", nut1 == std::nullopt);
std::println("nut1   std::nullopt: {:s}", nut1 >  std::nullopt);
std::println("\nnut4 == std::nullopt: {:s}", nut4 == std::nullopt);
std::println("nut4   std::nullopt);
std::println("nut4 >  std::nullopt: {:s}", nut4  and Nut");
std::println("nut1 == nut5: {:s}", nut1 == nut5);
std::println("nut1   nut5: {:s}", nut1 >  nut5);
}
Listing 5-4-2
Example Ch05_04 – Ch05_04_ex2()
```

# std::optional 的关系运算符

## 表 5-2

表 5-2 总结了`std::optional`关系运算符的用法。在此表中，符号`x`和`y`表示`std::optional<T>`类型的对象，`v`表示`T`类型的对象。表 5-2 包含三组关系运算符：`x op y`、`x op std::nullopt`和`x op v`（或`v op x`），其中`op`表示关系运算符。在表 5-2 中需要认识到的重要一点是，当比较两个`std::optional<T>`对象时，如果`x.has_value()`和`y.has_value()`都为`true`，则执行正常比较。当将`std::optional<T>`与`T`类型的对象进行比较时，如果`x.has_value()`为`true`，则执行正常比较。

| 运算符 | 条件 | 返回值 |
| --- | --- | --- |
| `x == y` | `x.has_value() != y.has_value()`<br>`x.has_value() == false`<br>其他情况 | `false`<br>`true`<br>`*x == *y` |
| `x != y` | `x.has_value() != y.has_value()`<br>`x.has_value() == false`<br>其他情况 | `true`<br>`false`<br>`*x != *y` |
| `x < y` | `!y`<br>`!x`<br>其他情况 | `false`<br>`true`<br>`*x < *y` |
| `x > y` | `!x`<br>`!y`<br>其他情况 | `false`<br>`true`<br>`*x > *y` |
| `x <= y` | `!x`<br>`!y`<br>其他情况 | `true`<br>`false`<br>`*x <= *y` |
| `x >= y` | `!y`<br>`!x`<br>其他情况 | `true`<br>`false`<br>`*x >= *y` |
| `x <=> y` | `x && y`<br>其他情况 | `*x <=> *y`<br>`x.has_value() <=> y.has_value()` |
| `x == std::nullopt` | | `!x` |
| `x <=> std::nullopt` | | `x.has_value() <=> false` |
| `x == v` | | `x.has_value() ? *x == v : false` |
| `v == x` | | `x.has_value() ? v == *x : false` |
| `x != v` | | `x.has_value() ? *x != v : true` |
| `v != x` | | `x.has_value() ? v != *x : true` |
| `x < v` | | `x.has_value() ? *x < v : true` |
| `v < x` | | `x.has_value() ? v < *x : false` |
| `x > v` | | `x.has_value() ? *x > v : false` |
| `v > x` | | `x.has_value() ? v > *x : true` |
| `x <= v` | | `x.has_value() ? *x <= v : true` |
| `v <= x` | | `x.has_value() ? v <= *x : false` |
| `x >= v` | | `x.has_value() ? *x >= v : false` |
| `v >= x` | | `x.has_value() ? v >= *x : true` |
| `x <=> v` | | `x.has_value() ? *x <=> v : strong_ordering::less` |

`std::optional`在实际使用中的一个缺点是，程序通常需要反复检查（使用`has_value()`或`operator bool()`）以确认`std::optional`对象是否包含值。为了缓解这个问题，C++23为`std::optional<>`类添加了几个单子操作。单子操作是一种成员函数，它根据`std::optional`对象的状态有条件地执行提供的函数。单子操作减少了使用`std::optional`对象执行一系列操作所需的`if-else`代码块数量。

清单 5-4-3 展示了示例函数`Ch05_04_ex3()`的源代码。该函数演示了`std::optional<>`单子操作`and_then()`、`transform()`和`or_else()`的基本用法。

```cpp
void Ch05_04_ex3()
{
#if __cpp_lib_optional >= 202110L
    std::array<std::optional<double>, 2> arr1
    { std::optional<double> {}, std::optional<double> {2.0} };
    for (const std::optional<double>& opt : arr1)
    {
        // 打印 opt.value()
        std::print("\nopt.value(): ");
        if (opt)
            std::println("{:f}", opt.value());
        else
            std::println("no value");

        // 使用 std::optional::and_then
        auto func_and_then = [](double x) -> std::optional<double>
            { return std::sqrt(x); };
        std::optional<double> result_and_then = opt.and_then(func_and_then);
        std::print("result_and_then.value(): ");
        if (result_and_then)
            std::println("{:f}", result_and_then.value());
        else
            std::println("no value");

        // 使用 std::optional::transform
        auto func_transform = [](double x) -> int
            { return static_cast<int>(x * x * x); };
        std::optional<int> result_transform = opt.transform(func_transform);
        std::print("result_transform.value(): ");
        if (result_transform)
            std::println("{:d}", result_transform.value());
        else
            std::println("no value");

        // 使用 std::optional::or_else
        auto func_or_else = []() -> std::optional<double>
            { return 20.0; };
        std::optional<double> result_or_else = opt.or_else(func_or_else);
        std::print("result_or_else.value(): ");
        if (result_or_else)
            std::println("{:f}", result_or_else.value());
        else
            std::println("no value");
    }
#else
    std::println("Example Ch05_04_ex3() "
        "requires std::optional monadic operations (C++23)");
#endif
}
```

清单 5-4-3 示例 Ch05_04 – `Ch05_04_ex3()`

# Ch05_04_ex3() 详解

在 `Ch05_04_ex3()` 的顶部附近，定义了 `std::array<std::optional<double>, 2> arr1`。注意，第一个 `std::optional<double>` 对象是空的，而第二个对象包含值 `2.0`。`for` 循环内的第一个代码块打印 `opt` 包含的值（如果存在）。接下来是 lambda 表达式 `func_and_then` 的定义。注意，此表达式需要一个 `double` 类型的参数。同时，注意 `func_and_then()` 计算 `x` 的平方根，并将此值以 `std::optional<double>` 类型的对象返回。下一条语句 `result_and_then = opt.and_then(func_and_then)` 调用了 `func_and_then()`。如果 `opt` 包含值（`opt1.has_value()` 为 `true`），则执行函数 `func_and_then()`，该函数计算 `opt.value()` 的平方根。此计算的结果以 `std::optional<double>` 类型的对象返回。如果 `opt1` 不包含值（即 `opt1.has_value()` 为 `false`），则 `and_then()` 返回一个 `std::optional<double>` 类型的空对象。

`Ch05_04_ex3()` 中 `for` 循环的下一个代码块演示了单子成员函数 `transform()` 的使用，该函数使用 `std::optional` 对象的值执行转换。Lambda 表达式 `func_transform()` 定义了要执行的转换。注意，此表达式需要一个 `double` 类型的参数（与 `std::optional` 对象类型相同），但返回一个 `int` 类型的值。与 `and_then()` 类似，`opt.transform(func_transform)` 在 `opt.has_value()` 为 `true` 时执行 `func_transform(opt.value())`。这里需要认识到的重要一点是，`opt.transform(func_transform)` 获取由 `func_transform()` 计算出的 `int` 值，并自动将此值转换为 `std::optional<int>` 类型的对象。注意，`result_transform` 被声明为 `std::optional<int>`。^(¹⁷)

`for` 循环的最后一个代码块重点介绍了单子成员函数 `or_else()` 的使用。如果 `opt.has_value()` 为 `false`，此函数会执行 lambda 表达式 `func_or_else()`；否则，它返回 `opt`。注意，`func_or_else()` 返回一个 `std::optional<double>` 类型的对象。单子成员函数 `or_else()` 通常用于为缺少值的 `std::optional<>` 对象提供默认值。在继续之前，您可能想快速查看此示例的结果部分，以确认您对 `Ch05_04_ex3()` 中代码的理解。

# Ch05_04_ex4() 示例

清单 5-4-4 展示了下一个 `std::optional` 示例的源代码。此清单以名为 `get_test_nut()` 的辅助函数的定义开始，该函数返回一个 `std::optional<Nut>`。注意，对于 `Nut::Type::Pecan` 和 `Nut::Type::Pistachio` 类型，返回 `std::nullopt` 以模拟错误情况。下一个辅助函数 `protein_per_gram()` 计算一克份量中的蛋白质含量（克）。注意，此函数的返回类型是 `std::optional<float>`。最后一个辅助函数 `protein_per_ounce()` 计算每盎司份量中的蛋白质克数。

```
// 辅助函数
std::optional get_test_nut(Nut::Type type)
{
// 返回 nullopt 以模拟错误
if (type == Nut::Type::Pecan || type == Nut::Type::Pistachio)
return std::nullopt;
// 返回有效的 Nut
return Nut::get_nut(type);
}
std::optional protein_per_gram(const Nut& nut)
{
// 计算 1 克份量中的蛋白质克数
return nut.Protein() / 100.0f;
}
float protein_per_ounce(float ppg)
{
// 计算 1 盎司份量中的蛋白质克数
return ppg * 28.3495f;
}
void Ch05_04_ex4()
{
#if __cpp_lib_optional >= 202110L
Nut::Type nut_types[] { Nut::Type::Almond, Nut::Type::Cashew,
Nut::Type::Pecan, Nut::Type::Walnut };
for (Nut::Type nut_type : nut_types)
{
std::print("nut type: {:10s}", Nut::get_type_string(nut_type));
// 用于 std::optional::or_else 的 lambda 表达式
auto func_or_else = [nut_type]()
{ return std::optional { Nut::get_nut(nut_type) }; };
std::optional nut1 = get_test_nut(nut_type);
std::optional nut2 = nut1.or_else(func_or_else);
if (nut2)
{
// 显示每盎司蛋白质 (ppo)
std::optional ppg = nut2.and_then(protein_per_gram);
std::optional ppo = ppg.transform(protein_per_ounce);
if (ppo)
std::println("protein: {:.4f} g per ounce", ppo.value());
else
std::println("ppo has no value");
}
else
std::println("nut2 has no value");
}
#else
std::println("Example Ch05_04_ex4() "
"requires std::optional monadic operations (C++23)";
#endif
}
清单 5-4-4
示例 Ch05_04 – Ch05_04_ex4()
```

函数 `Ch05_04_ex4()` 重点展示了一系列使用 `std::optional<Nut>` 实例的单子操作。在 `for` 循环中，`nut1` 通过辅助函数 `get_test_nut()` 进行初始化。回顾一下，`get_test_nut()` 可能返回 `std::nullopt` 来模拟错误情况。下一条语句 `nut2 = nut1.or_else(func_or_else)` 会在 `nut1.has_value()` 等于 `false` 时调用 `func_or_else()` 来初始化 `nut2`；否则，`or_else()` 会返回 `nut1`。在下一个代码块中，`Ch05_04_ex4()` 利用 `ppg = nut2.and_then(protein_per_gram)` 和 `ppo = ppg.transform(protein_per_ounce)` 来计算一盎司份量中的蛋白质含量。

# Ch05_04_ex5() 链式操作

代码清单 5-4-5 展示了 `Ch05_04_ex5()` 的代码，它演示了一系列链式单子操作。该函数执行的计算与 `Ch05_04_ex4()` 相同，但 `for` 循环中使用的代码更短，而且更重要的是，它更突出了计算的最终意图。

# Listing 5-4-5: Example Ch05_04 – Ch05_04_ex5()

```cpp
void Ch05_04_ex5()
{
#if __cpp_lib_optional >= 202110L
    Nut::Type nut_types[] { Nut::Type::Almond, Nut::Type::Cashew,
    Nut::Type::Pecan, Nut::Type::Walnut };
    for (Nut::Type nut_type : nut_types)
    {
        std::print("nut type: {:10s}", Nut::get_type_string(nut_type));
        // lambda expression for std::optional::or_else
        auto func_or_else = [nut_type]()
            { return std::optional { Nut::get_nut(nut_type) }; };
        // display protein per ounce (ppo)
        auto ppo = get_test_nut(nut_type)
            .or_else(func_or_else)
            .and_then(protein_per_gram)
            .transform(protein_per_ounce);
        if (ppo)
            std::println("protein: {:.4f} g per ounce", ppo.value());
        else
            std::println("ppo has no value");
    }
#else
    std::println("Example Ch05_04_ex5() "
                 "requires std::optional monadic operations (C++23)");
#endif
}
```

以下是示例 Ch05_04 的结果：

```
----- Results for example Ch05_04 -----
----- Ch05_04_ex1() -----
Name                EnKj      EnKcal      Carbs        Fat     Protein
========================================================================
[Almond              2423        579      21.60      49.90      21.20]
[Pecan               2889        690      13.86      71.97       9.17]
no value
----- Ch05_04_ex2() -----
nut1 name: Pecan
nut2 name: Pecan
nut3 name: Walnut
nut4 name: no value
nut5 name: Almond
comparisons using two std::optional
nut1 == nut2: true
nut1   nut2: false
nut1 == nut3: false
nut1   nut3: false
comparisons using std::optional and no value
nut1 == nut4: false
nut1   nut4: true
comparisons using std::optional and std::nullopt
nut1 == std::nullopt: false
nut1   std::nullopt: true
nut4 == std::nullopt: true
nut4   std::nullopt: false
comparisons using using std::optional and Nut
nut1 == nut5: false
nut1   nut5: true
----- Ch05_04_ex3() -----
opt.value(): no value
result_and_then.value(): no value
result_transform.value(): no value
result_or_else.value(): 20.000000
opt.value(): 2.000000
result_and_then.value(): 1.414214
result_transform.value(): 8
result_or_else.value(): 2.000000
----- Ch05_04_ex4() -----
nut type: Almond    protein: 6.0101 g per ounce
nut type: Cashew    protein: 5.1653 g per ounce
nut type: Pecan     protein: 2.5996 g per ounce
nut type: Walnut    protein: 4.3176 g per ounce
----- Ch05_04_ex4() -----
nut type: Almond    protein: 6.0101 g per ounce
nut type: Cashew    protein: 5.1653 g per ounce
nut type: Pecan     protein: 2.5996 g per ounce
nut type: Walnut    protein: 4.3176 g per ounce
```

## 使用 std::any

`std::any` 类是一个简单的非模板容器，可以保存任意类型的单个值，该类型必须是可复制构造的（即该类型定义了复制构造函数）。`std::any` 对象的状态对应于它是否包含一个值。没有值的 `std::any` 对象被视为空。`std::any` 类型的对象通常用于安全地传递一个类型可能变化的单个值。

源代码示例 Ch05_05 重点展示了 `std::any` 的使用。函数 `Ch05_05_ex1()` 如代码清单 5-5-1 所示，其执行从语句 `std::any val1 {100}` 开始。执行此语句后，`val1` 包含一个 `int`，其值为 `100`。在随后的 `std::println()` 语句中，表达式 `val1.type().name()` 返回一个字符串，表示 `val1` 中包含的值的类型。下一个 `std::println()` 语句利用 `std::any_cast<int>(val1)` 来获取存储在 `val1` 中的 `int` 值。

```cpp
//-------------------------------------------------------------------------
// Ch05_05_ex.cpp
//-------------------------------------------------------------------------
#include <any>
#include <numbers>
#include <print>
#include "Ch05_05.h"
#include "Rect.h"

void Ch05_05_ex1()
{
    using namespace std::string_literals;

    // using std::any - initial value is int
    std::any val1 {100};
    std::println("\nval1 type:  {:s}", val1.type().name());
    std::println("val1 value: {:d}", std::any_cast<int>(val1));

    // change val1 to std::string (literal suffix required)
    val1 = "one, two, three"s;
    std::println("\nval1 type:  {:s}", val1.type().name());
    std::println("val1 value: {:s}", std::any_cast<std::string>(val1));

    // using std::any - initial value is double
    std::any val2 {std::numbers::pi};
    std::println("\nval1 type:  {:s}", val2.type().name());
    std::println("val2 value: {:.4f}", std::any_cast<double>(val2));

    // throws std::bad_any_cast exception
    //  auto val3 = std::any_cast<int>(val2);
}
```
Listing 5-5-1
Example Ch05_05 – Ch05_05_ex1()

### 使用 std::expected

`std::expected<T, E>` (C++23) 对象是一个模板类，它*总是*包含一个类型为 `T` 或类型 `E` 的值，其中 `T` 是期望值的类型，`E` 是非期望值的类型。`std::expected` 类对象对于函数返回值非常方便，因为它们可以包含成功（期望）或错误（非期望）的结果。

清单 5-6-1 展示了示例 `Ch05_06_ex1()` 的源代码。此清单中首先要注意的是预处理语句 `#if __cpp_lib_expected >= 202211L`，它确认编译器对 `std::expected` 类的支持。接下来是 `enum class ErrorCode` 的定义。这个 `enum` 为示例 Ch05_06 生成的错误定义了一些符号名称。其后的函数 `std::string to_string(ErrorCode ec)` 返回 `ErrorCode` 的字符串表示形式，用于显示。

---

在下一个代码块中，表达式 `val1 = "one, two, three"s` 同时改变了 `val1` 中维护的对象的类型和值。请注意，此表达式使用了字面量后缀 `s`。这是为了确保 `val1` 包含一个 `std::string` 类型的对象。如果没有这个字面量后缀，`val1` 将持有一个 `const char*` 类型的对象。接下来的代码块创建了 `std::any` 对象 `val2`，它包含一个等于常数 π 的 `double`。`Ch05_05_ex1()` 的最后一条语句被注释掉了，因为它会生成一个异常。当使用 `std::any_cast<T>(const std::any& any_obj)` 时，`any_obj` 中包含的值必须是类型 `T`。如果不是，`std::any_cast` 会抛出一个 `std::bad_any_cast` 异常。

代码清单 5-5-2 展示了下一个 `std::any` 示例的源代码。函数 `Ch05_05_ex2()` 以定义一个名为 `val1` 的空 `std::any` 对象开始。紧随其后的 `val1.emplace<Rect>(0, 0, 3, 4)` 语句将一个 `Rect` 类型的对象（参见代码清单 5-3-2-1）放置到 `val1` 中。在随后的 `if` 语句中，如果 `val1` 包含一个值，`val1.has_value()` 返回 `true`；否则返回 `false`。下一个代码块利用 `val1.emplace<std::string>("eins zwei drei")` 将一个 `std::string` 类型的对象存储到 `val` 中。当更改 `std::any` 对象的值时，任何适用的析构函数都会自动执行。函数 `Ch05_05_ex2()` 的最后一个代码块利用 `val1.reset()`，它将 `val1` 重置为空状态。

```
void Ch05_05_ex2()
{
std::any val1 {};
// 使用 emplace - 更改为 Rect
val1.emplace(0, 0, 3, 4);
if (val1.has_value())
{
if (val1.type() == typeid(Rect))
std::println("val1: {}", any_cast(val1));
}
// 使用 emplace - 更改为 std::string
val1.emplace("eins zwei drei");
if (val1.has_value())
{
if (val1.type() == typeid(std::string))
std::println("val1: {}", any_cast(val1));
}
// 手动重置
val1.reset();
if (val1.has_value())
std::println("val1.reset() failed!");
else
std::println("val1.reset() successful");
}
清单 5-5-2
示例 Ch05_05 – Ch05_05_ex2()
```

`Ch05_05` 的最后一个 `std::any` 示例，如清单 5-5-3 所示，首先定义了一个名为 `process_message()` 的函数。请注意，此函数需要一个类型为 `const std::any&` 的参数。在 `process_message()` 内部，有一系列 `val.type()` 检查，用于测试 `val` 的具体类型。如果找到类型匹配，则后续的 `std::println()` 语句会打印包含的值。如果 `val` 为空，`val.type()` 会返回 `typeid(void)`。清单 5-5-3 中的下一个函数 `Ch05_05_ex3()`，使用各种 `std::any` 对象来演练 `process_message()`。请注意，最后一次对 `process_message()` 的调用使用了一个空的 `std::any` 对象。

```
void process_message(const std::any& val)
{
if (val.type() == typeid(int))
std::println("val: {:d}", any_cast(val));
if (val.type() == typeid(long))
std::println("val: {:d}", any_cast(val));
else if (val.type() == typeid(double))
std::println("val: {:f}", any_cast(val));
else if (val.type() == typeid(std::string))
std::println("val: {:s}", any_cast(val));
else if (val.type() == typeid(Rect))
std::println("val: {}", any_cast(val));
else
std::println("unexpected type: {:s}", val.type().name());
}
void Ch05_05_ex3()
{
process_message(std::make_any(100));
process_message(std::make_any(200L));
process_message(std::make_any(300LL));
process_message(std::make_any(std::numbers::pi));
process_message(std::make_any("lemon lime orange"));
process_message(std::make_any(Rect {0, 0, 30, 40}));
process_message(std::any {});
}
清单 5-5-3
示例 Ch05_05 – Ch05_05_ex3()
```

示例函数 `Ch05_05_ex3()` 和 `process_message()` 使用了包含简单类型的 `std::any` 对象，但很容易想象一个现实世界中的消息处理算法，它处理嵌入在 `std::any` 对象中的不同消息类型。`Ch05_05` 的结果如下所示。请注意，显示的“val1 type”文本输出取决于编译器。

```
----- Results for example Ch05_05 -----
----- Ch05_05_ex1() -----
val1 type:  int
val1 value: 100
val1 type:  class std::basic_string,class std::allocator >
val1 value: one, two, three
val1 type:  double
val2 value: 3.1416
----- Ch05_05_ex2() -----
val1: [(0, 0, 3, 4) 12]
val1: eins zwei drei
val1.reset() successful
----- Ch05_05_ex3() -----
val: 100
unexpected type: int
val: 200
unexpected type: __int64
val: 3.141593
val: lemon lime orange
val: [(0, 0, 30, 40) 1200]
unexpected type: void
```

```
清单 5-6-1

示例 Ch05_06 – Ch05_06_ex1()

```cpp
//-------------------------------------------------------------------------
// Ch05_06_ex.cpp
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
#include 
#include "Ch05_06.h"
#include "MF.h"
#if __cpp_lib_expected >= 202211L
#include 
enum class ErrorCode
{OpenError, WriteError, CloseError, DomainError, RangeError};
std::string to_string(ErrorCode ec)
{
static std::string ec_strings[]
{"OpenError", "WriteError", "CloseError", "DomainError", "RangeError"};
switch (ec)
{
case ErrorCode::OpenError:
case ErrorCode::WriteError:
case ErrorCode::CloseError:
case ErrorCode::DomainError:
case ErrorCode::RangeError:
return ec_strings[static_cast(ec)];
default:
return "unknown error code";
}
}
std::expected file_op(const std::string& base_fn)
{
// 将结果目录的名称添加到 base_fn
std::string fn = MF::mk_test_filename(base_fn);
// 创建测试文件（在无效的 base_fn 上失败）
std::ofstream ofs {fn, std::ios_base::out | std::ios_base::trunc};
if (!ofs.good())
return std::unexpected(ErrorCode::OpenError);
// 测试文件写入
for (char c {'A'}; c  result = file_op(bn2);
if (result.has_value())
{
// 文件操作成功，删除临时文件
std::println("file_op() successful");
std::println("removing test file {:s}", result.value());
std::filesystem::remove(result.value());
}
else
{
// 文件操作错误
ErrorCode error_code = result.error();
std::println("file_op() failed ({:s})", to_string(error_code));
}
}
```

清单 5-6-1 中的下一项是测试函数 `file_op()` 的定义，它将字符数据写入测试文件。请注意，`file_op()` 的返回值是 `std::expected<std::string, ErrorCode>`。`file_op()` 中的第一个代码块使用 `MF::mk_test_file()` 将目录名称和前缀添加到 `base_fn`。^(¹⁸) 随后的代码块打开文件 `fn` 进行输出。如果打开失败，`file_op()` 执行 `return std::unexpected(ErrorCode::OpenError)`。这会返回一个包含非期望值的 `std::expected<std::string, ErrorCode>` 对象。`file_op()` 中的下一个代码块将测试数据写入指定文件。随后显式调用 `close()`。请注意，如果这些操作中的任何一个失败，都会生成 `std::unexpected` 结果。最后的 `return fn` 语句将生成的文件名返回给调用者。请注意，`fn` 是 `std::string` 类型的对象，这与返回值 `std::expected<std::string, ErrorCode>` 的期望类型相匹配。

`Ch05_06_ex1()` 开头的代码块定义了一个 C 风格数组，其元素类型为 `std::string`，用于表示测试文件的基本名称。请注意，数组 `base_names[]` 同时包含了有效和无效的名称。在 `for` 循环中，调用了之前描述的 `file_op()` 函数，并将其返回值保存在 `result` 中。下一条语句 `result.has_value()` 用于测试 `result` 是否包含一个*期望的*值。如果为 `true`，则后续的 `std::println()` 语句会打印相应的状态信息。请注意，在第二个 `std::println()` 语句中使用了 `result.value()`；这会返回一个对 `result` 所包含的期望 `std::string` 值的引用。如果 `result.has_value()` 为 `false`，则表达式 `error_code = result.error()` 从 `result` 中获取非期望值。该值通过 `to_string()` 转换为 `std::string` 并打印。

清单 5-6-2

示例函数 Ch05_06_ex2()

清单 5-6-2 展示了示例函数 `Ch05_06_ex2()` 的源代码。此示例利用 `std::expected` 来报告数值计算的结果。清单 5-6-2 以模板函数 `calc_result()` 的定义开头。请注意，此函数需要一个类型为 `std::vector<T>` 的参数，并返回一个 `std::expected<std::vector<T>, ErrorCode>`。函数 `calc_result()` 计算 `result[i] = sqrt(log10(vec[i])`。这个计算是任意的且无关紧要。重要的是在 `for` 循环内执行的域错误和范围错误检查。如果检测到域错误或范围错误，`calc_result()` 分别返回 `std::unexpected(ErrorCode::DomainError)` 或 `std::unexpected(ErrorCode::RangeError)`；否则，返回 `std::vector<T> result`。

清单 5-6-2 中展示了调用 `calc_result()` 函数的 `Ch05_06_ex2()` 函数。在 `Ch05_06_ex2()` 的开头附近，有一系列测试向量，其中包含了特意设置的值，用于生成域错误和范围错误。`Ch05_06_ex2()` 中的 `for` 循环包含直截了当的代码。对于 `vecs` 中的每个测试 `std::vector<double> vec`，都会调用函数 `calc_result()`。使用 `std::expected::operator::bool()` 来测试此函数的返回码。如果为 `true`，则使用 `print_vec()` 打印计算结果；否则，利用 `result.error()` 获取非期望的错误码，然后将该值转换为 `std::string` 后再打印。

函数 `Ch05_06_ex2()` 的代码如下：

```cpp
template <typename T>
  requires std::floating_point<T>
std::expected<std::vector<T>, ErrorCode> calc_result(const std::vector<T>& vec)
{
  errno = 0;
  std::vector<T> result(vec.size());
  // 执行测试计算（标记域错误和范围错误）
  for (size_t i = 0; i < vec.size(); ++i)
  {
    result[i] = std::sqrt(std::log10(vec[i]));
  }
  if (errno == 0)
  {
    return result;
  }
  else if (errno == EDOM)
  {
    return ErrorCode::DomainError;
  }
  else if (errno == ERANGE)
  {
    return ErrorCode::RangeError;
  }
  return ErrorCode::UnknownError;
}

void Ch05_06_ex2()
{
  int test_id = 0;
  std::vector<std::vector<double>> vecs{
    {10.0, 20.0, 30.0, 40.0, 50.0},
    {10.0, 20.0, 0.0, 40.0, 50.0},              // RE - log10(0.0)
    {100.0, 200.0, 300.0, 400.0, 500.0},
    {100.0, 200.0, -300.0, 400.0, 500.0},       // DE - log10(-300.0)
    {1000.0, 2000.0, 3000.0, 4000.0, 5000.0},
    {10.0, 20.0, 0.5, 40.0, 50.0}               // DE - sqrt(log10(0.5))
  };
  auto print_vec = [](const std::vector<double>& vec)
  {
    for (double x : vec)
      std::print("{:9.4f} ", x);
    std::println("");
  };
  for (const std::vector<double>& vec : vecs)
  {
    std::print("\ntest #{:d} vec:    ", test_id);
    print_vec(vec);
    std::print("test #{:d} result: ", test_id++);
    std::expected<std::vector<double>, ErrorCode> result = calc_result(vec);
    if (result)
    {
      std::vector<double> result_vec = result.value();
      print_vec(result_vec);
    }
    else
    {
      ErrorCode ec = result.error();
      std::print("{:s}\n", to_string(ec));
    }
  }
}
#endif  // __cpp_lib_expected
```

以下是示例 Ch05_06 的结果：

```
----- Results for example Ch05_06 -----
----- Ch05_06_ex1() -----
base name: Ch05_06_ex1_test1.txt
file_op() successful
removing test file ./~~Ch05_06_ex1_test1.txt
base name: Ch05_06_ex1_test2\.txt
file_op() failed (OpenError)
base name: Ch05_06_ex1_test3.txt
file_op() successful
removing test file ./~~Ch05_06_ex1_test3.txt
base name: Ch05_06_ex1_test4/.txt
file_op() failed (OpenError)
----- Ch05_06_ex2() -----
test #0 vec:      10.0000   20.0000   30.0000   40.0000   50.0000
test #0 result:    1.0000    1.1406    1.2154    1.2657    1.3034
test #1 vec:      10.0000   20.0000    0.0000   40.0000   50.0000
test #1 result: RangeError
test #2 vec:     100.0000  200.0000  300.0000  400.0000  500.0000
test #2 result:    1.4142    1.5169    1.5739    1.6131    1.6429
test #3 vec:     100.0000  200.0000 -300.0000  400.0000  500.0000
test #3 result: DomainError
test #4 vec:    1000.0000 2000.0000 3000.0000 4000.0000 5000.0000
test #4 result:    1.7321    1.8169    1.8647    1.8979    1.9233
test #5 vec:      10.0000   20.0000    0.5000   40.0000   50.0000
test #5 result: DomainError
```

类 `std::expected<T, E>` 还支持多种单子操作，包括 `and_then()`、`transform()`、`or_else()` 和 `transform_error()`。前三个单子操作与你在本章前面学到的 `std::optional` 的对应操作类似。第四个操作 `transform_error()` 便于使用 `std::expected<E, T>::error()` 返回的值（而非 `std::expected<E, T>::value()`）执行转换操作。附录 B 包含一个资源列表，你可以查阅以获取有关这些操作的更多信息。

**本章小结**

以下是本章的关键学习要点：

*   `std::pair` 是一个模板类，它将两个异构对象捆绑到一个单元中。可以使用类似结构体的命名成员或通过编译时常量索引来引用 `std::pair` 的元素。

*   `std::tuple` 是一个模板类，它将 `N` 个异构对象捆绑到一个单元中。使用编译时常量索引来引用 `std::tuple` 的元素。

*   `std::variant` 是 `union` 的一种类型安全替代方案。`std::variant` 的实例可以持有多种备选类型中的一种，这些类型通过模板参数指定。

*   `std::optional` 是一个模板类，它持有一个单一类型的可选值。此类有时用于返回值，因为包含对象的存在与否可以表示成功或失败。类 `std::optional` 支持可以链式调用的单子操作（C++23），以最大限度地减少执行值检查的样板代码。

*   `std::any` 对象可以（可选地）持有任何可复制构造对象的单个值。

*   `std::expected`（C++23）对象始终持有一个期望的（正常）值或一个非期望的（错误）值。类 `std::expected` 也支持可以链式调用的单子操作，以最大限度地减少值检查的样板代码。

脚注 1   2   3   4   5   6   7