# 1. C++ 回顾

如引言所述，本书的内容假定您对 C++ 语法和基本编程特性（包括类、继承、重载和模板）有一定了解。本章回顾了您必须理解的重要 C++ 编程概念，以便充分利用 STL 的功能。它还解释了 C++20/23 中的几个新特性。涵盖的主题包括：

*   模板

*   容器和迭代器

*   字符串

*   用户自定义类

*   用户自定义模板类

*   Lambda 表达式

*   三路比较运算符

*   异常

如果您对某个特定主题的理解足够充分，可以随意浏览或跳过该部分。但是，如果您对某个主题的理解有所欠缺，附录 B 包含一份 C++ 参考资料列表，您可以查阅以获取更多信息。

## 模板

C++ 模板是一种参数化数据类型。程序员使用模板以类型无关的方式定义函数、类和算法。例如，假设您想编写一个新的排序算法，并且希望该算法能用于多种数据类型，例如整数、浮点值、字符串和用户自定义数据类型。在许多其他编程语言中，您需要为每种所需类型编写一个“不同的”算法，即使每个实现执行相同的基本操作（例如，比较、赋值、交换等）。使用 C++ 模板有助于编写单个算法，只要所使用的数据类型支持所需的操作。

让我们看几个模板示例。清单 1-1-1 显示了源代码示例 `Ch01_01` 的头文件。本书中介绍的每个源代码示例都包含一个特定于示例的头文件。对于源代码示例 `Ch01_01`，头文件 `Ch01_01.h` 包含一个函数声明。

```
//-------------------------------------------------------------------------
// Ch01_01.h
//-------------------------------------------------------------------------
#ifndef CH01_01_H_
#define CH01_01_H_
#include "Common.h"
extern void Ch01_01_ex();
#endif
清单 1-1-1
示例 Ch01_01 – Ch01_01.h
```

清单 1-1-1 中另一个值得注意的项是语句 `#include "Common.h"`。该文件包含模板代码，有助于在支持 C++20 格式化函数（例如 `std::format()`、`std::vformat()` 等）的编译器上使用 C++23 函数 `std::print()` 和 `std::println()`。您可以在名为 `Common` 的子目录中找到 `Common.h` 以及其他共享文件。对于当前示例，无需理解 `Common.h` 中包含的模板代码。

清单 1-1-2 显示了文件 `Ch01_01.cpp` 的源代码。与前面描述的头文件类似，本书中介绍的每个源代码示例都包含一个类似的文件。文件 `Ch01_01.cpp` 的主要目的是提供一个顶层异常处理程序。

```
//-------------------------------------------------------------------------
// Ch01_01.cpp
//-------------------------------------------------------------------------
#include 
#include "Ch01_01.h"
int main(int, char** argv)
{
int rc {};
try
{
std::println("\n----- Results for example Ch01_01 -----");
Ch01_01_ex();
}
catch (const std::exception& ex)
{
rc = 1;
std::println("Exception occurred in program {:s}", argv[0]);
std::println("{:s}", ex.what());
}
return rc;
}
清单 1-1-2
示例 Ch01_01 - Ch01_01.cpp
```

示例 `Ch01_01` 的相关 STL 代码位于文件 `Ch01_01_ex.cpp` 中，如清单 1-1-3 所示。

```markdown
清单 1-1-3
示例 `Ch01_01` - `Ch01_01_ex.cpp`

```cpp
//-------------------------------------------------------------------------
// Ch01_01_ex.cpp
//-------------------------------------------------------------------------
#include <string>
#include "Ch01_01.h"
#include "Point2D.h"

// 函数模板 - 对值进行加法运算
template <typename T> T add_values(T a, T b, T c)
{
    return a + b + c;
}

void Ch01_01_ex1()
{
    // 统一初始化
    int a {10};
    int b {20};
    int c {30};

    //  int x = 2.1;        // 编译器警告（可能），x = 2
    //  int y {2.1};        // 编译器错误

    // 使用模板函数 add_values()
    int sum1 = add_values(a, b, c);
    std::println("a: {}  b: {}  c: {}  sum1: {}", a, b, c, sum1);

    // 使用模板函数 add_values()
    double d {100.0};
    double e {200.0};
    double f {300.0};
    double sum2 = add_values(d, e, f);
    std::println("d: {}  e: {}  f: {}  sum2: {}", d, e, f, sum2);

    // add_values() 适用于任何定义了 operator+ 的类
    std::string s1 {"one "};
    std::string s2 {"two "};
    std::string s3 {"three"};
    std::string s4 = add_values(s1, s2, s3);
    std::print("s1: \"{}\" s2: \"{}\" s3: \"{}\"", s1, s2, s3);
    std::println(" - s4: \"{}\"", s4);
}

// 简写函数模板 - 计算平均值
double calc_mean(auto a, auto b, auto c)
{
    return (a + b + c) / 3.0;
}

void Ch01_01_ex2()
{
    // 使用 calc_mean() - 相同数据类型
    int a {12};
    int b {28};
    int c {36};
    double mean1 = calc_mean(a, b, c);
    std::println("a: {}  b: {}  c: {}  mean1: {}", a, b, c, mean1);

    // 使用 calc_mean() - 不同数据类型
    float x {201.1f};
    long long y {108};
    unsigned short z {307};
    double mean2 = calc_mean(x, y, z);
    std::println("x: {}  y: {}  z: {}  mean3: {}", x, y, z, mean2);

    // calc_mean() - 必须为所有参数类型定义 operator+
    //  auto mean3 = calc_mean(a, b, "thirty");   // 编译器错误
}

void Ch01_01_ex3()
{
    // 使用模板函数 add_values() 处理 Point2D 类型
    Point2D p1 {10, 20};
    Point2D p2 {30, 40};
    Point2D p3 {50, 60};
    Point2D p4 = add_values(p1, p2, p3);
    std::println("p1: {}  p2: {}  p3: {}  p4: {}", p1, p2, p3, p4);

    // 使用 Point2D 的相等运算符
    std::println("p1 == p2: {}", p1 == p2);
    std::println("p1 != p2: {}", p1 != p2);

    // 使用 Point2D 的访问器和修改器
    int x = p1.X() * 10;
    int y = p1.Y() * 20;
    std::println("x: {}, y: {}", x, y);

    p1.X() -= 1;
    p1.Y() -= 2;
    std::println("p1: {}", p1);

    // 使用 Point2D::distance()
    std::println("p1.distance(p2): {}", p1.distance());

    // 使用模板函数 add_values() 处理 Point2D 类型
    Point2D p5 {100.0, 200.0};
    Point2D p6 {300.0, 400.0};
    Point2D p7 {500.0, 600.0};
    Point2D p8 = add_values(p5, p6, p7);
    std::println("p5: {}  p6: {}  p7: {}  p8: {}", p5, p6, p7, p8);
}

void Ch01_01_ex()
{
    std::println("\n---- Ch01_01_ex1() -----");
    Ch01_01_ex1();

    std::println("\n---- Ch01_01_ex2() -----");
    Ch01_01_ex2();

    std::println("\n---- Ch01_01_ex3() -----");
    Ch01_01_ex3();
}
```

文件 `Ch01_01_ex.cpp` 以几个 `#include` 语句开头。第一个语句 `#include <string>` 便于使用 `std::string` 类。回想一下，`std::string` 类是 STL 类 `std::basic_string<char>` 的别名。下一个语句 `#include "Ch01_01.h"` 包含了前面描述的示例特定头文件。最后一个头文件 `"Point2D.h"` 包含了一个名为 `Point2D` 的模板类的定义。稍后将详细介绍。

在 `#include` 语句之后，定义了一个名为 `add_values()` 的模板函数。该函数返回其三个参数值的和。语句 `template <typename T> T add_values(T a, T b, T c)`^(¹) 将 `add_values()` 定义为一个模板函数，`T` 是参数值 `a`、`b` 和 `c` 的数据类型。`add_values()` 的唯一语句 `return a + b + c` 将 `a`、`b` 和 `c` 的和返回给调用者。关于模板函数 `add_values()`，需要理解的最重要细节是，它可以与任何支持 `operator+` 的数据类型一起使用，您很快就会看到。

清单 1-1-3 中的下一个函数名为 `Ch01_01_ex1()`。该函数以定义三个名为 `a`、`b` 和 `c` 的整数变量开始。请注意，`Ch01_01_ex1()` 使用统一初始化器而不是赋值来初始化这些变量。回想一下，C++ 统一初始化器是类型安全的；编译器会将窄化转换标记为错误而不是警告。下一个可执行语句 `int sum1 = add_values(a, b, c)` 使用先前定义的模板函数计算 `a + b + c`。随后的语句 `std::println("a: {}, b: {}, c: {}, sum1: {}", a, b, c, sum1)` 打印结果。您将在第 2 章中学习如何使用 `std::println()`。对于本章中介绍的示例，最重要的一点是，提供的文本字符串中每次出现的 `{}` 都表示应使用该类型的默认格式显示相应的数据值。

函数 `Ch01_01_ex1()` 中的下一个代码块利用模板函数 `add_values()` 来计算三个双精度浮点数的和。如前所述，许多其他编程语言需要不同的函数来执行相同的求和操作：一个用于整数，一个用于浮点值。最后一个代码块使用 `add_values()` 来“求和”三个 `std::string` 类型的对象。这是可行的，因为 `std::string::operator+` 已定义，并且它执行字符串连接。

紧跟在清单 1-1-3 中函数 `Ch01_01_ex1()` 之后的是另一个名为 `calc_mean()` 的模板函数定义。请注意，此函数的定义与 `calc_sum()` 不同，因为它采用了使用关键字 `auto` 的替代语法。这种风格称为简写函数模板。在编译期间，C++ 编译器将自动推导参数值 `a`、`b` 和 `c` 的数据类型。
```

函数 `Ch01_01_ex2()` 演示了 `calc_mean()` 的使用。第一个代码块使用三个 `int` 类型的值来练习 `calc_mean()`。`Ch01_01_ex2()` 中的第二个代码块使用三种不同的类型来使用 `calc_mean()`。这种使用形式是可接受的，因为为每种类型都定义了 `operator+`，并且存在适当的转换。`calc_mean()` 的最后一个使用示例是无效的，并且已被注释掉，因为没有为数值类型和 `std::string` 类型定义 `operator+`。

清单 1-1-4 显示了一个名为 `Point2D` 的模板类的代码。在此清单的顶部附近，定义了一个名为 `PointCoord2D` 的模板约束。此约束将 `PointCoord2D` 的 `T` 参数限制为整数和浮点类型。`PointCoord2D` 使用预定义的概念 `std::integral` 和 `std::floating_point`，这些概念在 `<concepts>` 中定义。您还可以创建自己的自定义概念，以限制可与用户定义的模板类一起使用的类型。使用约束使编译器能够更早地标记无效的模板参数；它还有助于生成更有意义的错误消息。模板概念和约束从 C++20 开始可用。

```
//-------------------------------------------------------------------------
// Point2D.h
//-------------------------------------------------------------------------
#ifndef POINT2D_H_
#define POINT2D_H_
#include 
#include 
#include 
#include 
#include 
// Point2D 坐标约束
template  concept
PointCoord2D = std::integral || std::floating_point;
template  class Point2D
{
friend struct std::formatter>;
public:
Point2D() = default;
Point2D(T x, T y) : m_X {x}, m_Y {y} {};
// 访问器
T X() const { return m_X; }
T Y() const { return m_Y; }
T& X() { return m_X; }
T& Y() { return m_Y; }
// 运算符
friend bool operator==(const Point2D& p1, const Point2D& p2)
{ return p1.m_X == p2.m_X && p1.m_Y == p2.m_Y; }
friend bool operator!=(const Point2D& p1, const Point2D& p2)
{ return !(p1 == p2); }
friend Point2D operator+(const Point2D& p1, const Point2D& p2)
{ return Point2D(p1.m_X + p2.m_X, p1.m_Y + p2.m_Y); }
friend std::ostream& operator struct std::formatter> :
std::formatter
{
constexpr auto parse(std::format_parse_context& fpc)
{ return fpc.begin(); }
auto format(const Point2D& point, std::format_context& fc) const
{ return std::format_to(fc.out(), "{}", point.to_str()); }
};
#endif
清单 1-1-4
示例 Ch01_01 - Point2D.h
```

类 `Point2D` 使用 `PointCoord2D` 作为模板参数 `T` 的约束。有了这个约束，任何违反约束的 `Point2D` 对象声明（例如 `Point2D<std::string>`）都会立即被编译器标记为错误。类 `Point2D` 定义的第一条语句 `friend struct std::formatter<Point2D<T>>` 是为文件 `Point2D.h` 末尾附近的 `Point2D` 格式化函数提供的。当使用 `std::format()` 或 `std::println()` 格式化 `Point2D` 对象时，这些函数处理所需的操作。你将在第 2 章中了解更多相关信息。`Point2D` 中的其余代码定义了必要的构造函数、属性 `m_X` 和 `m_Y` 的访问器、一些运算符，以及一个名为 `distance()` 的成员函数，该函数用于计算点 (0, 0) 与点 (`m_X`, `m_Y`) 之间的欧几里得距离。

如清单 1-1-3 所示的函数 `Ch01_01_ex3()` 演示了类 `Point2D` 的使用。在第一个代码块中，请注意 `add_values()` 用于对点 `p1`、`p2` 和 `p3` 求和。此处使用 `add_values()` 是有效的，因为类 `Point2D` 定义了 `operator+`。函数 `Ch01_01_ex3()` 中的其余代码块演示了 `Point2D` 的运算符、访问器、修改器和距离函数的使用。它还展示了一个使用 `double` 类型的 `Point2D` 示例。以下是源代码示例 Ch01_01 的结果：

```
----- 示例 Ch01_01 的结果 -----
---- Ch01_01_ex1() -----
a: 10  b: 20  c: 30  sum1: 60
d: 100  e: 200  f: 300  sum2: 600
s1: "one " s2: "two " s3: "three" - s4: "one two three"
---- Ch01_01_ex2() -----
a: 12  b: 28  c: 36  mean1: 25.333333333333332
x: 201.1  y: 108  z: 307  mean3: 205.36665852864584
---- Ch01_01_ex3() -----
p1: (10, 20)  p2: (30, 40)  p3: (50, 60)  p4: (90, 120)
p1 == p2: false
p1 != p2: true
x: 100, y: 400
p1: (9, 18)
p1.distance(p2): 20.12461179749811
p5: (100, 200)  p6: (300, 400)  p7: (500, 600)  p8: (900, 1200)
```

### 段落概述

在继续下一个示例之前，有必要对源代码说几句。本书发布的大多数源代码示例都遵循与示例 Ch01_01 相同的设计模式。每个源代码示例都使用一个特定于示例的头文件 `ChXX_YY.h`、一个包含 `main()` 和默认异常处理程序的顶层文件 `ChXX_YY.cpp`，以及一个名为 `ChXX_YY_ex.cpp` 的文件。最后一个文件最为重要，因为它包含了演示 STL 使用和编程技术的代码。今后，除非文件 `ChXX_YY.h` 和 `ChXX_YY.cpp` 包含理解示例所必需的代码，否则我不会展示它们的清单。如果你还没有下载源代码，现在可能是个好时机。附录 A 包含了下载说明以及重要的 C++ 编译器详细信息。

如果你一直在关注 C++ 的演进，你可能会疑惑为什么我在源代码示例 Ch01_01 中使用头文件而不是 C++ 模块（例如 `import std;`）。这有几个原因。首先，我开始编写源代码时使用的编译器并未完全支持模块。我编写本书的目标之一是开发能够使用多个主流 C++ 编译器（包括 `Visual Studio (MSVC)`、`GCC` 和 `Clang`）成功编译的代码。做到这一点通常比人们预期的更具挑战性。在我撰写本文时，这些编译器对 ISO C++23 标准所规定模块的支持程度各不相同。

另一个原因是许多配套的 C++ 开发工具也未能完全支持模块。模块是 C++ 中一个受欢迎且重要的补充，但即使不使用模块，人们仍然可以成功学习并有效利用 C++ STL。正如许多其他人所指出的那样，从头文件到模块的过渡将是循序渐进且有条不紊的。

## 容器与迭代器

程序员若不了解容器和迭代器，就不可能有效利用 STL 的资源。下一个源代码示例名为 Ch01_02，将介绍这些主题。清单 1-2 展示了示例 Ch01_02 的主要源代码。

# 清单 1-2
示例 `Ch01_02` - `Ch01_02_ex.cpp`

```cpp
//-------------------------------------------------------------------------
// Ch01_02_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include "Ch01_02.h"
void Ch01_02_ex1()
{
std::vector x_vals {10, 20, 30, 40, 50, 60, 70, 80, 90, 100};
// 使用 operator[] 访问元素
for (std::size_t i = 0; i  y_vals {10, 20, 30, 40, 50,
60, 70, 80, 90, 100};
// 使用迭代器打印 y_vals 的元素
for (auto iter = y_vals.begin(); iter != y_vals.end(); ++iter)
std::print("{} ", *iter);
std::println("");
// 打印迭代器类型
std::println("\nvector iterator type:\n{}\n",
typeid(y_vals.begin()).name());
// 逆序打印 y_vals 的元素
for (auto iter = y_vals.rbegin(); iter != y_vals.rend(); ++iter)
std::print("{} ", *iter);
std::println("\n");
// 使用 std::begin() 和 std::end()
for (auto iter = std::begin(y_vals); iter != std::end(y_vals); ++iter)
{
*iter *= 5;
std::print("{} ", *iter);
}
std::println("");
}
void Ch01_02_ex3()
{
std::vector s_vals
{"adenine", "cytosine", "guanine", "thymine", "uracil"};
// 显示 s_vals - 顺序，常量迭代器
for (auto iter = s_vals.cbegin(); iter != s_vals.cend(); ++iter)
std::print("{} ", *iter);
std::println("");
// 显示 s_vals，逆序，常量迭代器
for (auto iter = s_vals.crbegin(); iter != s_vals.crend(); ++iter)
std::print("{} ", *iter);
std::println("");
}
void Ch01_02_ex()
{
std::println("\n---- Ch01_02_ex1() -----");
Ch01_02_ex1();
std::println("\n---- Ch01_02_ex2() -----");
Ch01_02_ex2();
std::println("\n---- Ch01_02_ex3() -----");
Ch01_02_ex3();
}
```

清单 1-2 的第一个函数 `Ch01_02_ex1()` 从定义名为 `x_vals` 的 `std::vector<int>` 开始。`std::vector` 类是一个序列容器对象，支持使用迭代器或索引对其元素进行随机访问。在实现需要类似数组功能但其大小（或元素数量）在运行时才能确定的算法时，经常使用它。在当前函数中，`x_vals` 的声明包含一个初始化列表。在程序执行期间，此初始化列表被传递给 `x_vals` 的构造函数，构造函数使用它来初始化一个包含十个元素的向量。

`Ch01_02_ex1()` 中的下一个代码块使用传统的 `for` 循环和 `std::vector::operator[]` 打印 `x_vals` 的元素。请注意，此处使用的语法与访问 C 风格数组元素的语法相同。在这个 `for` 循环中，`std::vector::size()` 返回当前存储在 `x_vals` 中的元素数量。随后的代码块使用 `std::vector::at()` 函数访问 `x_vals` 的元素。`operator[]` 和 `at()` 之间的区别在于，如果提供的索引无效，后者会抛出异常。

函数 `Ch01_02_ex2()` 演示了如何使用迭代器访问 `std::vector<long long> y_vals` 的元素。第一个 `for` 循环使用 `std::vector::begin()` 和 `std::vector::end()` 获取 `y_vals` 的起始迭代器和结束迭代器。### 图 1-1
`std::vector` 类的正向和反向迭代器

更详细地说明了这些迭代器的含义。请注意，在此图中，`end()` 返回的值实际上指向 `y_vals` 最后一个元素之后的“元素”。同样重要的是要注意，`auto` 被用作迭代器 `iter` 的类型。这指示编译器自动推导 `iter` 的正确类型。稍后将详细介绍这一点。`for` 循环体内的 `std::print()` 语句使用与本机指针相同的语法来解引用 `iter`。

![](img/620057_1_En_1_Fig1_HTML.jpg)

您可能已经注意到，`Ch01_02_ex2()` 中的 `for` 循环使用了前缀 `operator++` 而不是后缀。原因是对于迭代器递增，前缀形式通常更快。

下一个代码块使用 `typeid(y_vals.begin()).name())` 来显示 `y_vals` 迭代器的数据类型。如果您提前查看此示例的结果部分，您会立即理解为什么在 `for` 循环中使用关键字 `auto` 来声明 `iter`。值得在此提及的是，从 C++20 开始，如果程序使用 `typeid` 运算符而未包含 `<typeinfo>`，则该程序是格式错误的^(²)。

`Ch01_02_ex2()` 中的第二个 `for` 循环也使用迭代器来引用 `y_vals` 的元素，但该 `for` 循环使用 `rbegin()` 和 `rend()` 以逆序引用 `y_vals` 的元素，如图 1-1 所示。在第三个 `for` 循环中，`Ch01_02_ex2()` 使用全局迭代器函数 `std::begin()` 和 `std::end()` 进行迭代器初始化和循环终止测试。全局迭代器函数通常用于泛型编程中，当特定容器类型未知时。它们也便于将迭代器与 C 风格数组一起使用。在第三个 `for` 循环中，请注意将 `y_vals` 的每个元素乘以五的语法与本机指针使用的语法相同。

函数 `Ch01_02_ex3()` 演示了将迭代器与 `std::vector<std::string>` 的实例一起使用。请注意，在此示例中使用了函数 `cbegin()`、`cend()`、`crbegin()` 和 `crend()`，它们返回 `const` 迭代器。就像 `const` 指针一样，编译器会标记任何使用 `const` 迭代器修改容器元素的尝试。

以下是示例 `Ch01_02` 的结果：

```
----- Results for example Ch01_02 -----
---- Ch01_02_ex1() -----
10 20 30 40 50 60 70 80 90 100
10 20 30 40 50 60 70 80 90 100
---- Ch01_02_ex2() -----
10 20 30 40 50 60 70 80 90 100
vector iterator type:
class std::_Vector_iterator>>
100 90 80 70 60 50 40 30 20 10
50 100 150 200 250 300 350 400 450 500
---- Ch01_02_ex3() -----
adenine cytosine guanine thymine uracil
uracil thymine guanine cytosine adenine
```

`typeid(y_vals.begin()).name())` 返回的字符串因 C++ 编译器而异。示例 `Ch01_02` 的结果部分显示了使用 MSVC 编译的 64 位可执行文件的输出。

## 字符串

C++ 定义了可以像使用内置数据类型一样使用的字符串，尽管它们是通过模板实现的。如前所述，C++ 字符串的基模板类是`std::basic_string`。然而，大多数程序不直接使用这个类；它们使用以下别名类之一：`std::string`、`std::wstring`、`std::u8string`、`std::u16string`或`std::u32string`。这些类分别使用`char`、`wchar_t`、`char8_t`、`char16_t`和`char32_t`作为字符串的字符类型。在本书中，源代码示例主要使用`std::string`。除非另有说明，否则您读到的关于`std::string`的任何评论或解释也适用于其他字符串类型。

### 清单 1-3 示例 Ch01_03 – Ch01_03_ex.cpp

清单 1-3 显示了示例 Ch01_03 的源代码。此清单中的第一个函数`Ch01_03_ex1()`演示了使用`std::string::operator+`进行字符串连接。您也可以使用`std::string::operator+=`将一个字符串追加到另一个字符串。`std::string`类包含许多重载，便于使用单个字符或 C 风格字符串进行操作。这有助于编写包含混合对象类型（如`std::string`、`char`和`const char*`）的连接表达式。函数`Ch01_03_ex1()`还说明了`std::string`的关系运算符的使用。

```
//-------------------------------------------------------------------------
// Ch01_03_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include "Ch01_03.h"
void Ch01_03_ex1(const std::string& s1, const std::string& s2,
char c, const char* s)
{
    std::println("s1: '{}'", s1);
    std::println("s2: '{}'", s2);
    std::println("c:  '{}'", c);
    std::println("s:  '{}'", s);
    // 字符串拼接
    std::string s3 = s1 + ' ' + s2;
    std::string s4 = s3 + c + s;
    std::println("\ns3: '{}'", s3);
    std::println("s4: '{}'", s4);
    // 使用 std::string 关系运算符
    std::println("\ns1   s2: {}", s1 > s2);
    std::println("s1 >= s2: {}", s1 >= s2);
}
void Ch01_03_ex2(const std::string& s1, const std::string s_find)
{
    std::println("s1: '{}", s1);
    std::println("子字符串: {}", s_find);
    // 查找子字符串
    std::size_t pos = s1.find(s_find);
    if (pos == std::string::npos)
        std::println("未找到");
    else
        std::println("在位置 {} 找到", pos);
}
void Ch01_03_ex3(const std::string& s1, const std::string& s_old,
                  const std::string& s_new)
{
    std::println("\ns1: '{}'", s1);
    std::string s2 {s1};
    // 使用 find 和 replace
    auto n_find = s2.find(s_old);
    if (n_find != std::string::npos)
    {
        std::string s3 {s2};
        s3.replace(n_find, s_old.size(), s_new);
        std::println("s3: '{}", s3);
    }
    else
        std::println("未找到子字符串 '{}'", s_old);
}
void Ch01_03_ex4(const std::string& s1, const std::string& s_find,
                  const std::string& s_insert)
{
    std::println("\ns1: '{}'", s1);
    std::string s2 {s1};
    // 使用 find, insert
    auto n_find = s2.find(s_find);
    if (n_find != std::string::npos)
    {
        s2.insert(n_find + s_find.size(), s_insert);
        std::println("s2: '{}", s2);
    }
    else
        std::println("未找到子字符串 '{}'", s_find);
}
void Ch01_03_ex5(const std::string& s1, const std::string_view& s_test)
{
    // 使用 starts_with, ends_with
    bool b_sw = s1.starts_with(s_test);
    bool b_ew = s1.ends_with(s_test);
    std::println("\n'{}' 以字符串 '{}' 开头 - {}", s1, s_test, b_sw);
    std::println("'{}' 以字符串 '{}' 结尾 - {}", s1, s_test, b_ew);
    // 使用 contains
    #ifdef __cpp_lib_string_contains
    bool b_c = s1.contains(s_test);
    std::println("'{}' 包含字符串 '{}' - {}", s1, s_test, b_c);
    #else
    std::println("Ch01_03_ex5() 使用了 string::contains() - 需要 C++23");
    #endif
}
void Ch01_03_ex()
{
    std::println("\n----- Ch01_03_ex1() -----");
    const std::string s1 {"Hello"};
    const std::string s2 {"World"};
    const char c {'='};
    const char* s = "Hallo Welt";
    Ch01_03_ex1(s1, s2, c, s);
    std::println("\n----- Ch01_03_ex2() -----");
    const std::string s3 {"one two three four five "
                          "six seven eight nine ten"};
    Ch01_03_ex2(s3, "eight");
    Ch01_03_ex2(s3, "eleven");
    std::println("\n---- Ch01_03_ex3() -----");
    const std::string s4 {"red green blue cyan magenta "
                          "yellow orange brown purple gray"};
    Ch01_03_ex3(s4, "blue", "BLUE");
    Ch01_03_ex3(s4, "cyan", "TAN");
    Ch01_03_ex3(s4, "magenta", "**MAGENTA**");
    Ch01_03_ex3(s4, "indigo", "INDIGO");
    std::println("\n---- Ch01_03_ex4() -----");
    Ch01_03_ex4(s3, "four", " (4)");
    Ch01_03_ex4(s3, "ten", " (10)");
    Ch01_03_ex4(s3, "eleven", " (11)");
    std::println("\n---- Ch01_03_ex5() -----");
    const std::string s5 {"apple banana orange raspberry pear"};
    const std::string_view sv1 {"apple"};
    const std::string_view sv2 {"pear"};
    const std::string_view sv3 {"raspberry"};
    Ch01_03_ex5(s5, sv1);
    Ch01_03_ex5(s5, sv2);
    Ch01_03_ex5(s5, sv3);
}
```

函数 `Ch01_03_ex2()` 使用 `std::string::find()` 来搜索一个子字符串在另一个字符串中首次出现的位置。如果找到指定的子字符串，`find()` 会返回该子字符串第一个字符的索引（位置）；否则，返回 `std::string::npos`。函数 `Ch01_03_ex3()` 同样使用了 `find()` 来定位子字符串。如果找到匹配的子字符串，它会使用 `std::string::replace()` 将找到的子字符串替换为一个新的字符串。修改成员函数 `std::string::insert()` 用于在另一个字符串中插入一个新字符串，如 `Ch01_03_ex4()` 所示。

清单 1-3 中的最后一个展示函数 `Ch01_03_ex5()` 演示了如何使用几个 C++20/23 中新增的 `std::string` 成员函数。在检查这些函数之前，请注意函数 `Ch01_03_ex5()` 包含一个类型为 `std::string_view` 的参数。一个 `std::string_view` 对象拥有一个常量指针和一个长度，如图 1-2 所示。在处理常量字符串时，它常被用来替代 `std::string`，因为它避免了 `std::string` 较高的构造开销。使用 `std::string_view` 的缺点是它支持的操作集比 `std::string` 少。

![图 1-2](img/620057_1_En_1_Fig2_HTML.jpg)

`Ch01_03_ex5()` 中的第一个代码块使用了 `std::string::starts_with()` 和 `std::string::ends_with()` 来判断字符串 `s1` 是否以匹配 `s_test` 的子字符串开头或结尾。请注意，这些 C++20 成员函数返回一个 `bool` 类型的值。下一个代码块使用了 `std::string::contains()`（C++23），其 `bool` 返回值表示子字符串 `s_test` 是否存在于字符串 `s1` 中的任何位置。这个代码块还演示了一种可用于判断 C++ 实现是否支持特定功能的技术。在当前示例中，如果 C++ 实现支持 `std::string::contains()`，则会定义预处理器符号 `__cpp_lib_string_contains`。C++20 头文件 `<version>` 定义了超过 200 个特性检测宏，你可以使用它们在编译时检测特定特性。以下是示例 Ch01_03 的结果：

```
----- 示例 Ch01_03 的结果 -----
----- Ch01_03_ex1() -----
s1: 'Hello'
s2: 'World'
c:  '='
s:  'Hallo Welt'
s3: 'Hello World'
s4: 'Hello World=Hallo Welt'
s1   s2: false
s1 >= s2: false
----- Ch01_03_ex2() -----
s1: 'one two three four five six seven eight nine ten
子字符串: eight
在位置 34 找到
s1: 'one two three four five six seven eight nine ten
子字符串: eleven
未找到
---- Ch01_03_ex3() -----
s1: 'red green blue cyan magenta yellow orange brown purple gray'
s3: 'red green BLUE cyan magenta yellow orange brown purple gray
s1: 'red green blue cyan magenta yellow orange brown purple gray'
s3: 'red green blue TAN magenta yellow orange brown purple gray
s1: 'red green blue cyan magenta yellow orange brown purple gray'
s3: 'red green blue cyan **MAGENTA** yellow orange brown purple gray
s1: 'red green blue cyan magenta yellow orange brown purple gray'
未找到子字符串 'indigo'
---- Ch01_03_ex4() -----
s1: 'one two three four five six seven eight nine ten'
s2: 'one two three four (4) five six seven eight nine ten
s1: 'one two three four five six seven eight nine ten'
s2: 'one two three four five six seven eight nine ten (10)
s1: 'one two three four five six seven eight nine ten'
未找到子字符串 'eleven'
---- Ch01_03_ex5() -----
'apple banana orange raspberry pear' 以字符串 'apple' 开头 - true
'apple banana orange raspberry pear' 以字符串 'apple' 结尾 - false
'apple banana orange raspberry pear' 包含字符串 'apple' - true
'apple banana orange raspberry pear' 以字符串 'pear' 开头 - false
'apple banana orange raspberry pear' 以字符串 'pear' 结尾 - true
'apple banana orange raspberry pear' 包含字符串 'pear' - true
'apple banana orange raspberry pear' 以字符串 'raspberry' 开头 - false
'apple banana orange raspberry pear' 以字符串 'raspberry' 结尾 - false
'apple banana orange raspberry pear' 包含字符串 'raspberry' - true
```

类 `std::string` 除了本示例中演示的操作之外，还支持许多其他操作。附录 B 包含一个参考资料列表，你可以查阅以获取关于 `std::string` 和 `std::string_view` 的更多信息。

## 用户自定义类

拥有定义自定义数据类型的能力是大多数编程语言的基本特性。在 C++ 中，这通常通过 `class` 结构来实现。清单 1-4-1 展示了一个名为 `Image` 的类的定义，它体现了用户自定义类的典型设计模式。本节中的源代码示例 Ch01_04 使用了 `Image` 类来强调在创建用户自定义类时需要注意的重要问题。在继续之前，需要指出的是，`Image` 类并不完整，但足以满足本节的教学目的。

## 图像类 `Image` 的声明与定义

### 头文件 Image.h

```
//-------------------------------------------------------------------------
// Image.h
//-------------------------------------------------------------------------
#ifndef IMAGE_H_
#define IMAGE_H_
#include 
#include 
#include 
#include 
#include 
#include "Common.h"
class Image
{
using pixel_t = uint8_t;                        // 图像像素类型的别名
friend struct std::formatter;
public:
Image() = default;                              // 默认构造函数
Image(std::size_t height, std::size_t width);   // 参数化构造函数
Image(const Image& im);                         // 拷贝构造函数
Image(Image&& im) noexcept;                     // 移动构造函数
virtual ~Image();                               // 析构函数
Image& operator=(const Image& im);              // 拷贝赋值运算符
Image& operator=(Image&& im) noexcept;          // 移动赋值运算符
// 访问器
std::size_t height() const {return m_Height;}
std::size_t width() const {return m_Width;}
std::size_t num_pixels() const {return m_Height * m_Width;}
// 关系运算符
friend bool operator==(const Image& im1, const Image& im2);
friend bool operator!=(const Image& im1, const Image& im2);
// 其他运算符
friend std::ostream& operator m_PixelBuff {};
};
// 类 Image 的格式化器
template  struct std::formatter : std::formatter
{
constexpr auto parse(std::format_parse_context& fpc)
{ return fpc.begin(); }
auto format(const Image& im, std::format_context& fc) const
{ return std::format_to(fc.out(), "{:s}", im.to_str()); }
};
#endif
清单 1-4-1
示例 Ch01_04 - Image.h
```

非模板类 `Image` 的声明以定义名为 `pixel_t` 的别名开始，该别名定义了整数类型。此处使用别名是为了简化使用不同数值类型的实验——只需将 `uint8_t` 改为另一种数值类型并重新编译即可。`Image` 的 `public` 部分以语句 `Image() = default` 开头，该语句指示编译器生成一个默认构造函数。编译器生成的默认构造函数将初始化所有包含类内成员初始化器的类属性。`Image` 的私有属性（位于清单 1-4-1 底部附近）是 `m_Height`、`m_Width` 和 `m_PixelBuff`。请注意，所有三个属性都使用初始化器 `{}` 声明。这意味着编译器为 `Image` 生成的默认构造函数会将 `m_Height` 和 `m_Width` 都设置为零，并且 `std::vector<pixel_t> m_PixelBuff` 将被初始化为包含零个元素。

接下来的一组语句声明了标准构造函数集，包括参数化构造函数、拷贝构造函数和移动构造函数。类 `Image` 将其析构函数定义为 `virtual`，以便于将其用作基类。接下来声明了拷贝和移动赋值运算符。

类 `Image` 剩余的公有声明是简单的访问器、关系运算符以及 `operator<<` 的重载。类 `Image` 的私有部分以几个成员函数的声明开始。随后是一个包含前述属性的部分。

清单 1-4-2 展示了类 `Image` 的函数定义。在该清单的顶部附近是参数化构造函数，它期望两个类型为 `std::size_t` 的参数值：`height` 和 `width`。在初始化 `m_Height` 和 `m_Width` 之后，构造函数执行 `m_PixelBuff.resize(m_Height * m_Width)` 来正确调整像素缓冲区的大小。函数 `std::vector::resize()` 还会将 `m_PixelBuff` 中的每个像素元素初始化为零。当 `std::vector` 的大小增加时，`resize()` 会将默认构造的元素追加到向量的末尾。对于 `m_PixelBuff`，默认构造的元素是 `pixel_t {}` 或零。

### 源文件 Image.cpp

```
//-------------------------------------------------------------------------
// Image.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include "Image.h"
#define IMAGE_DTOR_PRINTLN       // 注释掉以禁用析构函数中的 std::println
// 参数化构造函数
Image::Image(std::size_t height, std::size_t width) : m_Height {height},
m_Width {width}
{
m_PixelBuff.resize(m_Height * m_Width);
}
// 拷贝构造函数
Image::Image(const Image& im) : m_Height {im.m_Height}, m_Width {im.m_Width},
m_PixelBuff {im.m_PixelBuff}
{
}
// 移动构造函数
Image::Image(Image&& im) noexcept : m_Height {im.m_Height}, m_Width {im.m_Width},
m_PixelBuff {std::move(im.m_PixelBuff)}
{
im.reset();
}
Image::~Image()
{
#ifdef IMAGE_DTOR_PRINTLN
// 使用 std::println 用于演示目的
std::println("Image::~Image() {}", *this);
#endif
}
// 拷贝赋值运算符
Image& Image::operator=(const Image& im)
{
m_Height = im.m_Height;
m_Width = im.m_Width;
m_PixelBuff = im.m_PixelBuff;
return *this;
}
// 移动赋值运算符
Image& Image::operator=(Image&& im) noexcept
{
m_Height = im.m_Height;
m_Width = im.m_Width;
m_PixelBuff = std::move(im.m_PixelBuff);
im.reset();
return *this;
}
// 关系运算符
bool operator==(const Image& im1, const Image& im2)
{
if (im1.m_Height != im2.m_Height || im1.m_Width != im2.m_Width)
return false;
return im1.m_PixelBuff == im2.m_PixelBuff;
}
bool operator!=(const Image& im1, const Image& im2)
{
return !operator==(im1, im2);
}
// 其他运算符
std::ostream& operator(m_PixelBuff.data());
std::format_to(std::back_inserter(s), "0x{:0>{}X}]", pb, pb_w);
return s;
}
清单 1-4-2
示例 Ch01_04 - Image.cpp
```

简单插叙一下。您可能想知道为什么类 `Image` 使用 `std::vector` 作为其像素缓冲区，而不是使用 `new` 运算符来分配缓冲区（例如，`m_PixelBuffer = new pixel_t[m_Height * m_Width]`）。使用前者简化了 `Image` 的拷贝和移动构造函数以及相应赋值运算符的编码。这些函数可以利用 `std::vector` 提供的函数来执行像素缓冲区的拷贝和必要时的尺寸调整。更重要的是，使用 `std::vector` 确保了当调用 `~Image()` 时，分配的像素缓冲区会被自动删除。这大大降低了内存泄漏的风险。现代 C++ 不鼓励直接使用 `new` 和 `delete` 运算符进行动态内存分配，因为这种使用容易出错。使用 STL 容器对象通常是更好的选择。对于必须显式使用 `new` 和 `delete` 的设计场景，可以使用智能指针，例如 `std::unique_ptr<>`。在类 `Image` 中使用 `std::unique_ptr<pixel_t>` 作为像素缓冲区将消除前面描述的元素的自动归零，这会对性能产生不利影响。其缺点是代码会稍微复杂一些。您将在第 6 章中了解更多关于智能指针的内容。

清单 1-4-2 中的下一项是`Image`的拷贝构造函数，它使用源图像`im`的属性和数据来构造一个新图像。请注意，初始化器`m_PixelBuff {im.m_PixelBuff}`利用了`std::vector`的拷贝构造函数来拷贝初始化`m_PixelBuff`。

类`Image`的移动构造函数处理所有权从一个`Image`对象到另一个对象的转移。构造函数的`Image&& im`参数引用了一个临时（右值）对象，该对象是移动操作的源。请注意`m_PixelBuff {std::move(im.m_PixelBuffer)}`的使用，它移动了`im`的像素缓冲区。移动构造函数还调用`reset()`将源图像重置为其默认状态。执行`Image`的移动构造函数后，当调用其析构函数时，对象`im`可以被安全地销毁（移动构造函数应始终将源对象置于适合析构函数使用的状态）。

赋值操作由`Image`的拷贝赋值运算符（`Image& Image::operator=(const Image& im)`）和移动赋值运算符（`Image& Image::operator=(Image&& im)`）处理。这两个赋值运算符执行的操作模仿了相应的构造函数。类`Image`还定义了关系运算符`operator==`和`operator!=`。语句`im1.m_PixelBuff == im2.m_PixelBuff`使用`std::vector::operator==`对两个向量中的像素值进行逐元素比较。

类`Image`中最后值得注意的一项是私有成员函数`to_str()`。调用此函数是为了格式化用于显示的字符串（例如，当使用`std::cout << im`或`std::println("im: {}", im)`时）。

清单 1-4-3 展示了文件`Ch01_04_ex.cpp`的源代码，其中包含两个使用类`Image`的函数。第一个函数`Ch01_04_ex1()`以声明图像`im0`、`im1`和`im2`开始。随后的`std::println()`语句在`std::cout`上显示每个图像的属性。如果你提前查看结果部分，请注意格式化输出还包括像素缓冲区的地址。

```
//-------------------------------------------------------------------------
// Ch01_04_ex.cpp
//-------------------------------------------------------------------------
#include 
#include "Ch01_04.h"
#include "Image.h"
void Ch01_04_ex1()
{
// 创建图像对象
Image im0 {};
std::println("im0: {} - 构造后", im0);
Image im1 {100, 200};
std::println("im1: {} - 构造后", im1);
Image im2 {300, 400};
std::println("im2: {} - 构造后", im2);
// 使用 std::move
Image im3 = std::move(im1);
std::println("im3: {} - 移动构造后", im3);
#pragma warning(disable:26800)  // 禁用 MSVC 警告（使用已移动的对象）
std::println("im1: {} - 移动后（危险！）", im1);
#pragma warning(default:26800)
}
void Ch01_04_ex2()
{
// 创建图像对象
Image im0 {1000, 2000};
std::println("im0: {} - 构造后", im0);
Image im1 {im0};
std::println("im1: {} - 构造后", im1);
Image im2 {3000, 4000};
std::println("im2: {} - 构造后", im2);
// 使用关系运算符
std::println("im1 == im2 (预期 false): {}", im1 == im2);
std::println("im1 != im2 (预期 true):  {}", im1 != im2);
// 使用 operator=
Image im3 {5000, 6000};
std::println("im3: {} - 构造后", im3);
im1 = im3;
std::println("im1: {} - 赋值后", im1);
std::println("im1 == im3 (预期 true):  {}", im1 == im3);
std::println("im1 != im3 (预期 false): {}", im1 != im3);
}
void Ch01_04_ex()
{
std::println("\n---- Ch01_04_ex1() -----");
Ch01_04_ex1();
std::println("\n---- Ch01_04_ex2() -----");
Ch01_04_ex2();
}
清单 1-4-3
示例 Ch01_04 - Ch01_04_ex.cpp
```

`Ch01_04_ex1()`中的下一个代码块演示了使用`std::move()`进行的显式`Image`移动操作。请注意在结果部分，移动后`im1`的属性全部设置为零，包括`m_PixelBuffer`的数据指针。这里有必要提一下，在对象被移动后使用它是一个潜在的危险操作，因为被移动的对象通常处于未知状态（对于类`Image`，被移动的`Image`的状态与默认初始化的`Image`相同）。这就是包围最后一次`std::println()`调用的`#pragma`语句的原因——如果使用了已移动的对象，Visual C++编译器（MSVC）会显示一条警告消息。清单 1-4-3 中的第二个函数`Ch01_04_ex2()`使用了类`Image`的更多运算符。

本示例的目的是回顾用户自定义类以及一般类的基础知识。在创建用户自定义类时，你需要决定编译器提供的默认构造函数和赋值运算符是否可以接受，还是需要编写自定义版本。对于类`Image`，本可以使用默认版本，但为了演示目的，编写了显式版本。以下是示例 Ch01_04 的结果：

## 用户自定义模板类

用户自定义类也可以使用 C++ 模板来实现。回顾之前的讨论，模板是一种参数化数据类型。在模板实例化过程中，编译器会替换指定的模板参数，以生成特定于参数的代码。例如，当使用 `std::basic_string<class CharT>`^(³)（即 `std::string`）时，编译器会将类型 `char` 替换为模板参数 `CharT`，并生成基于 `char` 类型的字符串代码（构造函数、操作、成员函数等）。如果同一个程序使用 `std::basic_string<class CharT>` 并传入 `wchar_t`（即 `std::wstring`），编译器会生成第二组构造函数、运算符等。换句话说，每次不同的模板实例化都会产生一组不同的代码。

清单 1-5-1 展示了另一个使用模板实现的 `Image` 类。

```
---- Ch01_04_ex1() -----
im0: [    0     0        0 0x0000000000000000] - 构造后
im1: [  100   200    20000 0x000001FC05559FE0] - 构造后
im2: [  300   400   120000 0x000001FC0555EE40] - 构造后
im3: [  100   200    20000 0x000001FC05559FE0] - 移动构造后
im1: [    0     0        0 0x0000000000000000] - 移动后（危险！）
Image::~Image() [  100   200    20000 0x000001FC05559FE0]
Image::~Image() [  300   400   120000 0x000001FC0555EE40]
Image::~Image() [    0     0        0 0x0000000000000000]
Image::~Image() [    0     0        0 0x0000000000000000]
---- Ch01_04_ex2() -----
im0: [ 1000  2000  2000000 0x000001FC057C1060] - 构造后
im1: [ 1000  2000  2000000 0x000001FC059BE060] - 构造后
im2: [ 3000  4000 12000000 0x000001FC05BB6060] - 构造后
im1 == im2 (预期 false): false
im1 != im2 (预期 true):  true
im3: [ 5000  6000 30000000 0x000001FC06737060] - 构造后
im1: [ 5000  6000 30000000 0x000001FC083E4060] - 赋值后
im1 == im3 (预期 true):  true
im1 != im3 (预期 false): false
Image::~Image() [ 5000  6000 30000000 0x000001FC06737060]
Image::~Image() [ 3000  4000 12000000 0x000001FC05BB6060]
Image::~Image() [ 5000  6000 30000000 0x000001FC083E4060]
Image::~Image() [ 1000  2000  2000000 0x000001FC057C1060]
```


```cpp
//-------------------------------------------------------------------------
// ImageT.h
//-------------------------------------------------------------------------
#ifndef IMAGE_T_H_
#define IMAGE_T_H_
#include 
#include 
#include 
#include 
#include 
#include 
#include "Common.h"
#define IMAGE_T_DTOR_PRINTLN     // 注释掉以禁用析构函数中的 std::println
template  requires std::unsigned_integral
class Image
{
friend struct std::formatter>;
public:
    // 默认构造函数
    Image() = default;
    // 参数化构造函数
    Image(std::size_t height, std::size_t width) : m_Height {height},
                                                   m_Width {width}
    {
        m_PixelBuff.resize(m_Height * m_Width);
    }
    // 拷贝构造函数
    Image(const Image& im) : m_Height {im.m_Height}, m_Width {im.m_Width},
                             m_PixelBuff {im.m_PixelBuff}
    {
    }
    // 移动构造函数
    Image(Image&& im) noexcept : m_Height {im.m_Height}, m_Width {im.m_Width},
                                 m_PixelBuff {std::move(im.m_PixelBuff)}
    {
        im.reset();
    }
    // 析构函数
    virtual ~Image()
    {
#ifdef IMAGE_T_DTOR_PRINTLN
        // 使用 std::println 用于演示目的
        std::println("Image::~Image() {}", *this);
#endif
    }
    // 拷贝赋值运算符
    Image& operator=(const Image& im)
    {
        m_Height = im.m_Height;
        m_Width = im.m_Width;
        m_PixelBuff = im.m_PixelBuff;
        return *this;
    }
    // 移动赋值运算符
    Image& operator=(Image&& im) noexcept
    {
        m_Height = im.m_Height;
        m_Width = im.m_Width;
        m_PixelBuff = std::move(im.m_PixelBuff);
        im.reset();
        return *this;
    }
    // 访问器
    std::size_t height() const {return m_Height;}
    std::size_t width() const {return m_Width;}
    std::size_t num_pixels() const {return m_Height * m_Width;}
    // 关系运算符
    friend bool operator==(const Image& im1, const Image& im2)
    {
        if (im1.m_Height != im2.m_Height || im1.m_Width != im2.m_Width)
            return false;
        return im1.m_PixelBuff == im2.m_PixelBuff;
    }
    friend bool operator!=(const Image& im1, const Image& im2)
    {
        return !operator==(im1, im2);
    }
    // 其他运算符
    friend std::ostream& operator<<(std::ostream& os, const Image& im)
    {
        os << im.to_str();
        return os;
    }
    // 重置函数
    void reset()
    {
        m_Height = 0;
        m_Width = 0;
        m_PixelBuff.clear();
    }
    // to_str 函数
    std::string to_str() const
    {
        constexpr std::size_t nchars = 2;
        std::string s;
        std::format_to(std::back_inserter(s), "Image ({} x {}) - pixel buffer: [", m_Height, m_Width);
        std::size_t pb_w = nchars * sizeof(T);
        T* pb = const_cast<T*>(m_PixelBuff.data());
        std::format_to(std::back_inserter(s), "0x{:0>{}X}]", pb, pb_w);
        return s;
    }
    // 属性
    std::size_t m_Height {};
    std::size_t m_Width {};
    std::vector m_PixelBuff {};
};
// 类 Image 的格式化器
template  struct std::formatter> : std::formatter
{
    constexpr auto parse(std::format_parse_context& fpc)
    { return fpc.begin(); }
    auto format(const Image& im, std::format_context& fc) const
    {  return std::format_to(fc.out(), "{}", im.to_str()); }
};
#endif
```

清单 1-5-1
示例 Ch01_05 - `ImageT.cpp`

## `Image<>` 模板类的设计与约束

类`Image<>`的设计模式与其前一个示例中的非模板版本相同。该类的定义以语句`template <typename T> requires std::unsigned_integral<T> class Image`开始。关键字`template`表示模板定义的开始。关键字`typename`表示一个模板参数。在此示例中，`Image<>`需要一个名为`T`的单一参数，该参数表示像素数据类型。紧随其后的`requires`子句将参数`T`约束为无符号整数类型。

### 支持的像素类型

如果希望`Image<>`也支持浮点值作为像素类型参数`T`，则可以使用`requires`子句`std::unsigned integral<T> || std::floating_point<T>`。

### 与非模板版本的对比

类`Image<>`和`Image`之间最明显的区别在于，前者要求其构造函数、运算符等必须在类内部定义。每个构造函数和运算符的实际代码基本相同；大小属性也相同。请注意，`Image<>`使用类型`std::vector<T>`作为`m_PixelBuffer`，而不是`std::vector<pixel_t>`。


清单 1-5-2 展示了示例 `Ch01_05` 的源代码。该示例包含几个演示类 `Image<>` 使用的函数。前两个示例函数 `Ch01_05_ex1()` 和 `Ch01_05_ex2()` 演示了 `Image<uint8_t>` 的使用（`uint8_t` 是在 `<cstdint>` 中定义的无符号 8 位整数）。第三个演示函数 `Ch01_05_ex3()` 重点展示了 `Image<uint16_t>` 和 `Image<uint32_t>` 的使用。`Ch01_05_ex3()` 末尾附近被注释掉的行演示了由于 `Image<>` 的类型约束而由编译器标记的错误。示例 `Ch01_05` 的结果未显示，因为它们与示例 `Ch01_04` 的结果基本相同。

```
//-------------------------------------------------------------------------
// Ch01_05_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include "Ch01_05.h"
#include "ImageT.h"
void Ch01_05_ex1()
{
    // 创建图像对象
    Image im0 {};
    std::println("im0: {} - after ctor", im0);
    Image im1 {100, 200};
    std::println("im1: {} - after ctor", im1);
    Image im2 {300, 400};
    std::println("im2: {} - after ctor", im2);
    // 使用 std::move
    Image im3 = std::move(im1);
    std::println("im3: {} - after move ctor", im3);
#pragma warning(disable:26800)  // 禁用 MSVC 警告（使用已移动的对象）
    std::println("im1: {} - after move (bad!)", im1);
#pragma warning(default:26800)
}
void Ch01_05_ex2()
{
    // 创建图像对象
    Image im0 {1000, 2000};
    std::println("im0: {} - after ctor", im0);
    Image im1 {im0};
    std::println("im1: {} - after ctor", im1);
    Image im2 {3000, 4000};
    std::println("im2: {} - after ctor", im2);
    // 使用关系运算符
    std::println("im1 == im2 (expect false): {}", im1 == im2);
    std::println("im1 != im2 (expect true):  {}", im1 != im2);
    // 使用 operator=
    Image im3 {5000, 6000};
    std::println("im3: {} - after ctor", im3);
    im1 = im3;
    std::println("im1: {} - after assignment", im1);
    std::println("im1 == im3 (expect true):  {}", im1 == im3);
    std::println("im1 != im3 (expect false): {}", im1 != im3);
}
void Ch01_05_ex3()
{
    // 创建图像对象 (uint16_t)
    Image im0 {1000, 2000};
    std::println("im0: {} - after ctor", im0);
    Image im1 {3840, 2160};
    std::println("im1: {} - after ctor", im1);
    // 使用 operator=
    im0 = im1;
    std::println("im0: {} - after assignment", im0);
    std::println("im0 == im1 (expect true):  {}", im0 == im1);
    std::println("im0 != im1 (expect false): {}", im0 != im1);
    // 创建图像对象 (uint32_t)
    Image im2 {3840, 2160};
    std::println("im2: {} - after ctor", im2);
    Image im3 {1920, 1080};
    std::println("im3: {} - after ctor", im3);
    // 使用 operator=
    Image im4 {im3};
    std::println("im4: {} - after ctor", im4);
    std::println("im4 == im2 (expect false): {}", im4 == im2);
    std::println("im4 == im3 (expect true):  {}", im4 == im3);
    //  Image im5;       // 编译器错误 - 约束条件不满足
    //  Image im5;   // 编译器错误 - 约束条件不满足
}
void Ch01_05_ex()
{
    std::println("\n---- Ch01_05_ex1() -----");
    Ch01_05_ex1();
    std::println("\n---- Ch01_05_ex2() -----");
    Ch01_05_ex2();
    std::println("\n---- Ch01_05_ex3() -----");
    Ch01_05_ex3();
}
清单 1-5-2
示例 Ch01_05 - Ch01_05_ex.cpp
```

## Lambda 表达式

Lambda 表达式便于定义未命名（匿名）函数和具名函数对象，这些函数对象可以存储起来供后续使用，或作为数据传递给另一个函数。许多 C++ STL 算法会利用 lambda 表达式来修改或增强其行为。例如，`operator<` 是 `std::sort()` 的默认二元比较运算符。该 STL 算法按升序对容器中的元素进行排序。程序也可以向 `std::sort()` 传递一个 lambda 表达式，以改变其对 `operator<` 的默认使用（例如，使用 `operator>` 或自定义二元运算符）。

图 1-3 展示了 lambda 表达式的主要元素^(⁴)。lambda 表达式的捕获列表指定了表达式封闭作用域中的哪些变量可以在其主体内使用。参数列表像常规函数一样指定参数值的类型和名称。说明符部分接受影响 `const` 性或可变性的可选关键字。接着是可选的尾置返回类型；如果未显式指定，则默认为 `auto`。最后，主体部分包含实际代码。图 1-3 还展示了一个带有显式模板参数列表（C++20）的 lambda 表达式。这种类型的 lambda 表达式接受一个模板参数列表和一个可选的 `requires` 子句，就像常规模板一样。

![图 1-3](img/620057_1_En_1_Fig3_HTML.jpg)

图 1-3

Lambda 表达式的元素

清单 1-6 展示了示例 `Ch01_06` 的 C++ 代码。此示例说明了如何定义和使用典型的 lambda 表达式。

## 示例 Ch01_06 - Ch01_06_ex.cpp

清单 1-6 以一个匿名命名空间开头，该命名空间定义了两个供后续使用的`std::vector`。在此处使用匿名命名空间将封闭向量的作用域限制在当前文件内。函数`Ch01_06_ex1()`以声明`std::vector<int> vec1`开始。请注意，此声明使用`s_ValuesInt`来初始化`vec1`的元素。语句`auto is_even = [](int x) { return (x % 2) == 0; }`定义了一个名为`is_even`的lambda表达式。该表达式测试`x`，如果它是偶数则返回`true`；否则返回`false`。关键字`auto`通常用于lambda表达式的类型，因为实际的lambda类型名称很长。随后的范围`for`循环使用`is_even`作为测试谓词，对`vec1`中的偶数元素求和。

清单 1-6 中的下一项是一个名为`sum_if()`的函数的定义。该函数利用函数对象`predicate`来有选择地求和`vec`中的元素。请注意，函数对象`predicate`需要一个`int`类型的单一值（即它是一个一元谓词）并返回一个`bool`。函数`Ch01_06_ex2()`使用两个不同的lambda表达式`is_even`和`is_odd`来执行`sum_if()`，以计算`sum_even`和`sum_odd`。这里演示的设计模式代表了众多接受lambda表达式作为参数的STL算法。

函数`Ch01_06_ex3()`定义了一个使用捕获变量的lambda表达式。lambda表达式`calc1`使用变量`cap_val`来执行任意计算。在执行过程中，`cap_val`通过值传递给`calc1`，这意味着编译器需要创建`cap_val`的一个副本。由于`cap_val`是一个整数，复制开销几乎可以忽略不计。然而，对于复制成本较高的类型，lambda表达式通常最好通过引用来捕获变量。在函数`Ch01_06_ex4()`中，请注意`calc1`的定义在其捕获列表中包含了`&cap_val`，这表示通过引用捕获该变量。另外，请注意使用了显式的lambda表达式尾置返回类型。对于此示例，显式返回类型并非必需，但为了演示目的而包含在内。

`calc1`在`Ch01_06_ex4()`中通过引用捕获`cap_val`的原因是它想要修改该值。在计算`y = std::sqrt(x + cap_val)`之后，lambda表达式执行`cap_val *= 2.0`，这会修改`cap_val`（另一个任意计算）。如果你提前查看结果部分，你会注意到`cap_val`的值在`for`循环范围之前和之后是不同的。

清单 1-6 中的最后一个函数`Ch01_06_ex5()`演示了捕获lambda表达式局部变量的过程。在此示例中，`local_val`在捕获列表中被初始化为1，并且其作用域局限于该lambda表达式。当lambda表达式捕获局部变量时，它还必须使用`mutable`说明符。以下是示例`Ch01_06`的结果：

```
//-------------------------------------------------------------------------
// Ch01_06_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include "Ch01_06.h"
namespace
{
std::vector s_ValuesInt
{
1,  4,  7,  9, 12, 13, 15, 22, 27, 33, 38, 44,
51, 58, 63, 68, 71, 77, 82, 87, 93, 95, 98, 99
};
std::vector s_ValuesDouble
{
10.0, 20.0, 30.0, 40.0, 50.0, 60.0, 70.0, 80.0
};
}
void Ch01_06_ex1()
{
std::vector vec1 {s_ValuesInt};
// lambda 表达式
auto is_even = [](int x) { return (x % 2) == 0; };
// 使用 is_even
int sum_even {};
for (int x : vec1)
{
if (is_even(x))
sum_even += x;
}
std::println("sum_even: {}", sum_even);
}
int sum_if(const std::vector& vec, const std::function& predicate)
{
int sum {};
for (int x : vec)
{
if (predicate(x))
sum += x;
}
return sum;
}
void Ch01_06_ex2()
{
std::vector vec1 {s_ValuesInt};
// 将 lambda 表达式传递给另一个函数
auto is_even = [](int x) { return (x % 2) == 0; };
int sum_even = sum_if(vec1, is_even);
auto is_odd = [](int x) { return (x % 2) != 0; };
int sum_odd = sum_if(vec1, is_odd);
std::println("sum_even: {}, sum_odd: {}", sum_even, sum_odd);
}
void Ch01_06_ex3()
{
double cap_val {2.0};
std::vector vec1 {s_ValuesDouble};
// 使用捕获的（按值）变量
auto calc1 = [cap_val] (double x) { return std::sqrt(x) + cap_val; };
for (double x : vec1)
{
double y = calc1(x);
std::println("x: {:.2f}, y: {:.4f}", x, y);
}
}
void Ch01_06_ex4()
{
double cap_val {1.0};
std::vector vec1 {s_ValuesDouble};
// 使用捕获的（按引用）变量
auto calc1 = [&cap_val] (double x) -> double
{ double y = std::sqrt(x + cap_val); cap_val *= 2.0; return y; };
std::println("cap_val (在范围 for 循环之前): {:.2f}", cap_val);
for (double x : vec1)
{
double y = calc1(x);
std::println("x: {:.2f}, y: {:.4f}", x, y);
}
std::println("cap_val (在范围 for 循环之后): {:.2f}", cap_val);
}
void Ch01_06_ex5()
{
std::vector vec1 {s_ValuesDouble};
// 使用局部捕获的变量（需要 mutable）
auto calc1 = [local_val = 1.0] (double x) mutable -> double
{ double y = std::sqrt(x + local_val); local_val *= 2.0; return y; };
for (double x : vec1)
{
double y = calc1(x);
std::println("x: {:.2f}, y: {:.4f}", x, y);
}
}
void Ch01_06_ex()
{
std::println("\n---- Ch01_06_ex1() -----");
Ch01_06_ex1();
std::println("\n---- Ch01_06_ex2() -----");
Ch01_06_ex2();
std::println("\n---- Ch01_06_ex3() -----");
Ch01_06_ex3();
std::println("\n---- Ch01_06_ex4() -----");
Ch01_06_ex4();
std::println("\n---- Ch01_06_ex5() -----");
Ch01_06_ex5();
}
```



```text
----- Results for example Ch01_06 -----
---- Ch01_06_ex1() -----
sum_even: 426
---- Ch01_06_ex2() -----
sum_even: 426, sum_odd: 741
---- Ch01_06_ex3() -----
x: 10.00, y: 5.1623
x: 20.00, y: 6.4721
x: 30.00, y: 7.4772
x: 40.00, y: 8.3246
x: 50.00, y: 9.0711
x: 60.00, y: 9.7460
x: 70.00, y: 10.3666
x: 80.00, y: 10.9443
---- Ch01_06_ex4() -----
cap_val (before range for loop): 1.00
x: 10.00, y: 3.3166
x: 20.00, y: 4.6904
x: 30.00, y: 5.8310
x: 40.00, y: 6.9282
x: 50.00, y: 8.1240
x: 60.00, y: 9.5917
x: 70.00, y: 11.5758
x: 80.00, y: 14.4222
cap_val (after range for loop): 256.00
---- Ch01_06_ex5() -----
x: 10.00, y: 3.3166
x: 20.00, y: 4.6904
x: 30.00, y: 5.8310
x: 40.00, y: 6.9282
x: 50.00, y: 8.1240
x: 60.00, y: 9.5917
x: 70.00, y: 11.5758
x: 80.00, y: 14.4222
```

Lambda 表达式允许使用`[=]`和`[&]`作为捕获列表。前者通过值捕获其使用的封闭作用域中的所有变量。请记住，通过值捕获变量涉及复制操作，这可能很耗时。使用捕获列表`[&]`会通过引用捕获封闭作用域中所有使用的变量。你也可以结合使用按值捕获和按引用捕获（例如，`[=, &x]`、`[&, x]`）。捕获列表的最佳设计模式是显式列出要捕获的变量，无论是按值还是按引用。这可以使意图清晰。你将在后续章节中看到更多 lambda 表达式的示例。

## 三路比较运算符

C++20 引入了一个新的三路比较运算符`<=>`，它通常被称为“飞船”运算符，因为它显然类似于昔日 ASCII 终端游戏中基于字符的飞船。该运算符返回一个类结果，该结果可以与零进行比较，以确定`a < b`、`a == b`或`a > b`是否为真。三路比较运算符减少了类实现六个标准关系运算符所需的编码量。

清单 1-7-1 显示了示例 `Ch01_07` 的源代码。该清单中的第一个函数`Ch01_07_ex1()`演示了如何显式使用运算符`<=>`来比较两个整数值。在清单 1-7-1 的顶部附近有一个`#include <compare>`语句。任何使用`operator<=>`的代码都应包含此文件。在`for`循环内部，表达式`a_vals[i] <=> b_vals[i]`返回一个排序类，其值只能与零进行比较。这与标准关系运算符不同，后者返回`bool`类型的值。请注意，`std::println()`语句不打印`cmp_ab`，而是打印`cmp_ab > 0`、`cmp_ab == 0`和`cmp_ab > 0`（均为`type bool`的值）。函数`Ch01_07_ex2()`重点展示了`operator<=>`与浮点值的使用。

```cpp
//-------------------------------------------------------------------------
// Ch01_07_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include "Ch01_07.h"
#include "Line.h"
void Ch01_07_ex1()
{
std::vector a_vals {5, -8,  37};
std::vector b_vals {7, -15, 37};
for (std::size_t i = 0; i  b_vals[i];
std::println("\ntest case #{:d}:  a = {:d}, b = {:d}",
i, a_vals[i], b_vals[i]);
std::println("cmp_ab    0 | {:s}", cmp_ab >  0);
}
}
void Ch01_07_ex2()
{
std::vector a_vals {5.0, -8.0,  37.0};
std::vector b_vals {7.0, -15.0, 37.0};
for (std::size_t i = 0; i  b_vals[i];
std::println("\ntest case #{:d}:  a = {:.1f}, b = {:.1f}",
i, a_vals[i], b_vals[i]);
std::println("cmp_ab    0 | {:s}", cmp_ab >  0);
}
}
void Ch01_07_ex3()
{
std::vector> lines1
{
Line {0, 0, 3, 4}, Line {90, 100, 125, 130},
Line {8, 41, 17, 44}
};
std::vector> lines2
{
Line {0, 0, 6, 8}, Line {100, 100, 110, 115},
Line {8, 41, 17, 44}
};
for (std::size_t i = 0; i   line2): {:s}", line1 >  line2);
std::println("line1 >= line2): {:s}", line1 >= line2);
}
}
void Ch01_07_ex()
{
std::println("\n---- Ch01_07_ex1() -----");
Ch01_07_ex1();
std::println("\n---- Ch01_07_ex2() -----");
Ch01_07_ex2();
std::println("\n---- Ch01_07_ex3() -----");
Ch01_07_ex3();
}
```

清单 1-7-1 示例 `Ch01_07` – `Ch01_07_ex.cpp`

由`operator<=>`返回的排序类根据被比较的类型而变化。表 1-1 列出了各种排序类。

### 表 1-1 三路比较运算符的排序类返回值

| 比较类 | 返回类型 | 条件 |
| --- | --- | --- |
| `strong_ordering` | `strong_ordering::equal` | `a == b`（等同于 equivalent） |
| | `strong_ordering::equivalent` | `a == b`（等同于 equal） |
| | `strong_ordering::less` | `a < b` |
| | `strong_ordering::greater` | `a > b` |
| `partial_ordering` | `partial_ordering::equivalent` | `a == b`（可能不相等） |
| | `partial_ordering::less` | `a < b` |
| | `partial_ordering::greater` | `a > b` |
| | `partial_ordering::unordered` | 不可比较 |
| `weak_ordering` | `weak_ordering::equivalent` | `a == b`（可能不相等） |
| | `weak_ordering::less` | `a < b` |
| | `weak_ordering::greater` | `a > b` |

当比较两个整数类型（`char`、`int`、`long`等）或指针时，`operator<=>`返回一个`std::strong_ordering`结果。这意味着表 1-1 中所示的条件恰好有一个为真。请注意，结果类型`std::strong_ordering::equal`和`strong_ordering::equivalent`是相同的。

对于浮点类型，`operator<=>` 返回 `std::partial_ordering` 结果之一。`std::partial_ordering` 与 `std::strong_ordering` 有两个不同之处。首先，值 `a` 和 `b` 可能等价但不相等。例如，–0.0 和 +0.0 是等价的，但并不相等。^(⁵) 另一个区别是“无序”结果。该结果表示 `a` 和 `b` 两者不可比较。浮点 NaN（非数字）就是不可比较值的一个例子。



# 标准库弱排序与用户自定义类

`std::weak_ordering` 是三种排序类型中约束最宽松的一种，专门用于用户自定义类；用户自定义类也可以返回 `std::strong_ordering` 或 `std::partial_ordering` 的结果。弱排序结果的典型示例是对两个文本字符串进行不区分大小写的比较。

## 清单 1-7-2：模板类 `Line`

清单 1-7-1 中的最后一个函数名为 `Ch01_07_ex3()`，其代码使用了模板类 `Line` 的六个标准关系运算符。清单 1-7-2 展示了 `Line` 的代码。该类通过定义 `operator<=>` 和 `operator==` 的二元版本，实现了六个标准二元关系运算符。

```
//-------------------------------------------------------------------------
// Line.h
//-------------------------------------------------------------------------
#ifndef LINE_H_
#define LINE_H_
#include 
#include 
#include 
#include 
#include 
#include 
#include 
// 线段坐标约束
template  concept
LineCoord = std::integral || std::floating_point;
// 简单线段类
template  class Line
{
friend struct std::formatter>;
public:
Line() = default;
Line(T x0, T y0, T x1, T y1) :
m_X0{x0}, m_Y0{y0}, m_X1{x1}, m_Y1{y1} {};
// 访问器
T X0() const { return m_X0; }
T Y0() const { return m_Y0; }
T X1() const { return m_X1; }
T Y1() const { return m_Y1; }
T& X0() { return m_X0; }
T& Y0() { return m_Y0; }
T& X1() { return m_X1; }
T& Y1() { return m_Y1; }
friend std::ostream& operator& line)
{
os (m_X1) - m_X0;
double dy = static_cast(m_Y1) - m_Y0;
return std::hypot(dx, dy);
}
double slope(double epsilon = 1.0e-15) const
{
double dx = static_cast(m_X1) - m_X0;
double dy = static_cast(m_Y1) - m_Y0;
return std::fabs(dx) > epsilon ?
dy / dx : std::numeric_limits::quiet_NaN();
}
private:
std::string to_str() const
{
std::string s{};
std::format_to(std::back_inserter(s), "[({}, {}, ", m_X0, m_Y0);
std::format_to(std::back_inserter(s), "{}, {}) | ", m_X1, m_Y1);
std::format_to(std::back_inserter(s), "({:.4f}, ", length());
std::format_to(std::back_inserter(s), "{:.4f})]", slope());
return s;
}
// 属性
T m_X0 {};
T m_Y0 {};
T m_X1 {};
T m_Y1 {};
};
// 非成员关系运算符
template 
auto operator(const Line& line1, const Line& line2)
{
return line1.length()  line2.length();
}
template 
bool operator==(const Line& line1, const Line& line2)
{
return line1.length() == line2.length();
}
// 类 Line 格式化器
template  struct std::formatter> : std::formatter
{
constexpr auto parse(std::format_parse_context& fpc)
{ return fpc.begin(); }
auto format(Line line, std::format_context& fc) const
{ return std::format_to(fc.out(), "{}", line.to_str()); }
};
#endif
清单 1-7-2
示例 Ch01_07 – Line.h
```

## `Line` 类的分析与运算符重载

在检查 `operator<=>` 和 `operator==` 的代码之前，需要对 `Line` 类做一些总体说明。在清单 1-7-2 中，请注意 `Line` 类包含属性 `m_X0`、`m_Y0`、`m_X1` 和 `m_Y1`。这些属性定义了二维平面上一条线段的起点 (`m_X0`, `m_Y0`) 和终点 (`m_X1`, `m_Y1`)。`Line` 类定义了一个名为 `length()` 的成员函数，该函数使用其坐标点计算线段的长度。此外还有一个名为 `slope()` 的成员函数。

在清单 1-7-2 的底部附近，是 `Line` 的 `operator<=>` 的定义。该函数使用三路比较运算符来比较 `line1` 和 `line2` 的长度。由于 `length()` 返回一个 `double` 类型，`operator<=>(const Line<T>& line1, const Line<T>& line2)` 的返回类型是表 1-1 中所示的 `std::partial_ordering` 值之一。函数 `operator==(const Line<T>& line1, const Line<T>& line2)` 比较 `line1` 和 `line2` 的长度是否等价，并返回一个 `bool` 值。请注意，如果用户自定义类定义了 `operator<=>`，则它也必须定义 `operator==`。显式定义 `operator==` 也为具有多个成员的类提供了优化机会，因为 `operator==` 通常比 `operator<=>` 更快地返回相等/等价的结果。通过提供 `operator<=>` 和 `operator==` 的定义，编译器可以生成实现类 `Line` 的六个标准二元关系运算符的代码。以下是示例 `Ch01_07` 的结果：

```
----- 示例 Ch01_07 的结果 -----
---- Ch01_07_ex1() -----
测试用例 #0:  a = 5, b = 7
cmp_ab    0 | false
测试用例 #1:  a = -8, b = -15
cmp_ab    0 | true
测试用例 #2:  a = 37, b = 37
cmp_ab    0 | false
---- Ch01_07_ex2() -----
测试用例 #0:  a = 5.0, b = 7.0
cmp_ab    0 | false
测试用例 #1:  a = -8.0, b = -15.0
cmp_ab    0 | true
测试用例 #2:  a = 37.0, b = 37.0
cmp_ab    0 | false
---- Ch01_07_ex3() -----
line1: [(0, 0, 3, 4) | (5.0000, 1.3333)]
line2: [(0, 0, 6, 8) | (10.0000, 1.3333)]
line1 == line2): false
line1 != line2): true
line1   line2): false
line1 >= line2): false
line1: [(90, 100, 125, 130) | (46.0977, 0.8571)]
line2: [(100, 100, 110, 115) | (18.0278, 1.5000)]
line1 == line2): false
line1 != line2): true
line1   line2): true
line1 >= line2): true
line1: [(8, 41, 17, 44) | (9.4868, 0.3333)]
line2: [(8, 41, 17, 44) | (9.4868, 0.3333)]
line1 == line2): true
line1 != line2): false
line1   line2): false
line1 >= line2): true
```

## 异常

在 C++ 中，异常提供了一种将程序控制权从线程中的一个执行点转移到先前传递的执行点的方法。异常和返回码通常用于报告错误情况并从错误情况中恢复。

清单 1-8 展示了一个简单程序的代码，该程序利用异常来处理无效的用户输入。在此清单中，请注意 `try` 和 `catch` 块。`try` 块包含了需要执行的正常代码。在当前示例中，`try` 块从键盘读取一个字符串，使用 `std::stod()` 将该字符串转换为浮点数，并计算平方根。在计算平方根之前，代码测试 `x < 0.0`；如果为真，则抛出类型为 `std::domain_error` 的异常。类 `std::domain_error` 是 STL 预定义的标准异常类之一。当抛出异常时，程序可以使用 STL 定义的异常类，或者从现有异常类派生出自定义异常类。

```cpp
//-------------------------------------------------------------------------
// Ch01_08_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include "Ch01_08.h"
void Ch01_08_ex1()
{
const char* de_text =
"std::sqrt() 域错误，请重试";
while (true)
{
std::print("\n 输入一个正数，按 ctrl-z 退出：");
try
{
std::string x_str {};
std::getline(std::cin, x_str);
if (!std::cin.good())
{
if (!std::cin.eof())
std::println("std::cin 错误");
return;
}
double x = std::stod(x_str);
if (x < 0.0)
throw std::domain_error(de_text);
double x_sqrt = std::sqrt(x);
std::println("x: {:f} x_sqrt: {:.4f}", x, x_sqrt);
}
// 捕获上述 std::domain_error
catch (const std::domain_error& ex)
{
std::println("{}", ex.what());
}
// 捕获 std::invalid_argument 或 std::out_of_range
// （由 std::stod() 抛出）
catch (const std::invalid_argument& ex)
{
std::println("{}", ex.what());
}
catch (const std::out_of_range& ex)
{
std::println("{}", ex.what());
}
// 捕获所有其他异常
catch (...)
{
std::println("发生未知异常");
}
}
}
void Ch01_08_ex()
{
std::println("\n----- Ch01_08_ex1() -----");
Ch01_08_ex1();
}
清单 1-8
示例 Ch01_08 - Ch01_08_ex.cpp
```

抛出异常 `std::domain_error` 后，程序控制权转移到 `catch (const std::domain_error& ex)` 块。函数 `ex.what()` 返回一个 C 风格指针，指向抛出异常时通过 `std::domain_error` 的构造函数传递的文本消息。`Ch01_08_ex1()` 中的接下来两个 `catch` 块处理由 `std::stod()` 抛出的异常。请注意，每个 `catch` 块都通过引用来捕获抛出的异常。最后的 `catch (...)` 块提供了一个默认处理程序，用于处理任何其他异常。

以下是示例 `Ch01_08` 的结果：

```
----- Ch01_08_ex1() -----
输入一个正数，按 ctrl-z 退出：100
x: 100.000000 x_sqrt: 10.0000
输入一个正数，按 ctrl-z 退出：200
x: 200.000000 x_sqrt: 14.1421
输入一个正数，按 ctrl-z 退出：-300
std::sqrt() 域错误，请重试
输入一个正数，按 ctrl-z 退出：hello
无效的 stod 参数
输入一个正数，按 ctrl-z 退出：400
x: 400.000000 x_sqrt: 20.0000
输入一个正数，按 ctrl-z 退出：
```

在创建用户自定义类时，有时不清楚应该使用返回码还是异常。一个常见的指导原则是：对于可能发生的错误，使用返回码来恢复；对于罕见或不可恢复的错误，使用异常。与返回码相比，使用异常的主要优势在于，当程序控制权转移到适当的 `catch` 块时，异常能保证任何适用的析构函数得到执行。而使用返回码时，程序通常需要添加额外的代码来确保适用的析构函数得以执行——这通常容易出错，并且会产生晦涩难懂的代码。需要注意的是，用户自定义类绝不应在析构函数中抛出异常。对于任何 C++ 程序来说，制定处理异常的策略也至关重要，因为许多标准库类和函数都使用了异常。附录 B 包含更多资源，您可以查阅以获取有关 C++ 异常细节的更多信息。

## 总结

以下是关键学习要点：

*   STL 是现代 C++ 编程的基础。如果不使用其某些组件，几乎不可能编写任何有意义的 C++ 程序。

*   模板是一种参数化数据类型，有助于开发泛型函数、算法和类。C++ 编译器会为每个不同的模板类型实例化代码。

*   在开发用户自定义类时，请确保定义了以下基本操作——无论是显式编码、使用编译器提供的默认隐式定义，还是将其删除：
    *   默认构造函数
    *   参数化构造函数
    *   拷贝构造函数和移动构造函数
    *   拷贝赋值运算符和移动赋值运算符
    *   析构函数

*   Lambda 表达式用于创建匿名函数。它们也可用于覆盖许多 STL 算法的默认行为。

*   一个类可以使用三路比较运算符来生成一整套关系运算符。

*   一个类可以使用异常来报告需要其用户进行特殊处理的错误或异常情况。异常相对于返回码的主要优势在于，它能确保任何适用的析构函数被自动调用。许多 STL 类和算法使用异常来报告错误。

脚注 1   2   3   4   5