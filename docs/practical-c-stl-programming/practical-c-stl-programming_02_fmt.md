# 2. 格式化 I/O

本章解释如何使用多种技术执行格式化 I/O 操作，包括：

*   使用 `std::printf()` 进行格式化输出
*   使用流进行格式化输出
*   使用 `std::format()` 进行格式化输出
*   使用 `std::print()` 进行格式化输出
*   使用流进行格式化文件 I/O

建议您仔细阅读解释如何使用 `std::format()` 和 `std::print()` 的章节，因为它们涵盖了有关这些 C++20/23 函数的重要细节。对于所有其他主题，您可以略读或跳过您已经理解的部分。

## 使用 `std::printf()` 进行格式化输出

C++ 提供了多种函数、类和运算符用于格式化 I/O。清单 2-1 展示了示例 `Ch02_01` 的源代码，该示例演示了函数 `std::printf()` 的使用。尽管它源自 C 语言，但许多 C++ 程序仍然使用 `std::printf()`（或其同类函数）来生成简单的格式化输出。在维护遗留代码库时，基本了解 `std::printf()` 的工作原理通常是必不可少的。

```
//-------------------------------------------------------------------------
// Ch02_01_ex.cpp
//-------------------------------------------------------------------------
#include <cstdio>
#include <cmath>
#include <numbers>
#include <string>
#include <format>
#include <print>
#include "Ch02_01.h"

void Ch02_01_ex1(int a, unsigned long long b, double c, const std::string& d)
{
    std::printf("Values using printf()\n");
    std::printf("a: %d\n", a);
    std::printf("b: 0x%016llX\n", b);
    std::printf("c: %-10.8lf\n", c);
    std::printf("d: %40s\n", d.c_str());
}

void Ch02_01_ex2(int a, unsigned long long b, double c, const std::string& d)
{
    std::cout << std::format("Values using std::format()\n");
    std::cout << std::format("a: {}\n", a);
    std::cout << std::format("b: 0x{:016X}\n", b);
    std::cout << std::format("c: {:<10.8f}\n", c);
    std::cout << std::format("d: {:>40s}\n", d);
}

void Ch02_01_ex3(int a, unsigned long long b, double c, const std::string& d)
{
    std::print("Values using std::print()");
    std::print("\na: {}", a);
    std::print("\nb: 0x{:016X}", b);
    std::print("\nc: {:<10.8f}", c);
    std::print("\nd: {:>40s}\n", d);
}

void Ch02_01_ex4(int a, unsigned long long b, double c, const std::string& d)
{
    std::println("Values using std::println()");
    std::println("a: {}", a);
    std::println("b: 0x{:016X}", b);
    std::println("c: {:<10.8f}", c);
    std::println("d: {:>40s}", d);
}

void Ch02_01_ex()
{
    constexpr int a {100};
    constexpr unsigned long long b {0x4444'3333'2222'1111};
    constexpr double c {std::numbers::pi};
    std::string d {"Four score and seven years ago, ..."};

    std::println("\n----- Ch02_01_ex1() -----");
    Ch02_01_ex1(a, b, c, d);
    std::println("\n----- Ch02_01_ex2() -----");
    Ch02_01_ex2(a, b, c, d);
    std::println("\n----- Ch02_01_ex3() -----");
    Ch02_01_ex3(a, b, c, d);
    std::println("\n----- Ch02_01_ex4() -----");
    Ch02_01_ex4(a, b, c, d);
}
```

清单 2-1

示例 `Ch02_01` – `Ch02_01_ex.cpp`

清单 2-1 以一个名为 `Ch02_01_ex1()` 的函数开头，该函数演示了 `std::printf()` 的使用。这个可变参数函数将文本写入预定义的输出流 `stdout`。`std::printf()` 的第一个参数是一个 C 风格的空终止格式字符串，其中可以包含可选的转换说明符。这些说明符指导着格式字符串后面参数值的格式化。

在格式字符串中，`%` 符号表示转换说明符的开始。例如，`Ch02_01_ex1()` 中对 `std::printf()` 的第一次调用使用转换说明符 `%d` 将参数值 `int a` 格式化为有符号十进制整数。下一个 `std::printf()` 调用使用转换说明符 `%016llX` 将 `unsigned long long b` 格式化为十六进制整数，使用最小字段宽度为 16 个字符，并用前导零填充。典型的格式说明符采用以下模式：

```
%[修饰符][宽度][.精度][长度]说明字符
```

修饰符字段的有效符号包括 `-`（左对齐）、`+`（始终打印符号）、`#`（使用替代形式）或 `0`（使用零而不是空格进行左填充）。宽度字段指定字段的最小字符数。精度字段表示小数点后要打印的位数（浮点值）、要打印的最小位数（整数）或使用 `%s` 时要打印的最大字符数。长度字段是说明字符的修饰符。常见的长度修饰符包括 `h`（`short int`）、`l`（`long int`）和 `ll`（`long long int`）。表 2-1 显示了说明字符 `spec-char` 支持的值。

表 2-1

*`std::printf()`* 的说明字符

| 字符 | 输出类型 |
| --- | --- |
| `d`, `i` | 有符号十进制整数 |
| `u` | 无符号十进制整数 |
| `o` | 无符号八进制整数 |
| `x`, `X` | 无符号十六进制整数，小写（`%x`），大写（`%X`） |
| `f`, `F` | 浮点数，十进制，小写（`%f`），大写（`%F`） |
| `e`, `E` | 浮点数，科学计数法，小写（`%e`），大写（`%E`） |
| `g`, `G` | 浮点数，取 `%f`（`%F`）或 `%e`（`%E`）中较短者 |
| `a`, `A` | 浮点数十六进制表示法，小写（`%a`），大写（`%A`） |
| `c` | 字符 |
| `s` | C 风格的空终止字符串 |
| `%` | 百分号 |

在继续之前，我应该指出，`std::printf()` 除了本节讨论的形式之外，还支持其他形式。你可能会在遗留代码中遇到 `std::printf()` 或其同类函数（`std::fprintf()`、`std::sprintf()` 等）的使用。然而，现代 C++ 出于几个原因不鼓励使用这些函数。首先，它们仅适用于格式化基本类型，例如 `char`、`int`、`float` 等。其次，`std::printf()` 不支持重载或任何其他用于格式化用户定义类的机制。第三，也许是最重要的一点，它们不是类型安全的。在内存受限的系统（例如 Raspberry Pi Pico）上使用 `std::printf()` 可能是合理的。对于几乎所有其他用例，最好使用不同的方法进行格式化输出。

清单 2-1 中的其余函数是现代的替代方案，它们生成与 `Ch02_01_ex1()` 相同的格式化输出。此处列出它们是为了进行比较。现代替代方案包括使用输出流和 `operator<<` 的重载、`std::format()`（C++20）以及 `std::println()`（C++23）进行格式化输出。你将在本章后面了解更多关于这些内容的信息。以下是示例 `Ch02_01` 的结果：

```
----- Ch02_01_ex1() -----
Values using printf()
a: 100
b: 0x4444333322221111
c: 3.14159265
d:       Four score and seven years ago, ...

----- Ch02_01_ex2() -----
Values using std::format()
a: 100
b: 0x4444333322221111
c: 3.14159265
d:       Four score and seven years ago, ...

----- Ch02_01_ex3() -----
Values using std::print()
a: 100
b: 0x4444333322221111
c: 3.14159265
d:       Four score and seven years ago, ...

----- Ch02_01_ex4() -----
Values using std::println()
a: 100
b: 0x4444333322221111
c: 3.14159265
d:       Four score and seven years ago, ...
```

# 使用流进行格式化输出

## 运行结果

```
----- Results for example Ch02_01 -----
----- Ch02_01_ex1() -----
Values using std::printf()
a: 100
b: 0x4444333322221111
c: 3.14159265
d:      Four score and seven years ago, ...
----- Ch02_01_ex2() -----
Values using ostream operator<<
a: 100
b: 0x4444333322221111
c: 3.14159265
d:      Four score and seven years ago, ...
----- Ch02_01_ex3() -----
Values using std::format()
a: 100
b: 0x4444333322221111
c: 3.14159265
d:      Four score and seven years ago, ...
----- Ch02_01_ex4() -----
Values using std::println()
a: 100
b: 0x4444333322221111
c: 3.14159265
d:      Four score and seven years ago, ...
```

## 流的基本概念

在 C++ 中，流是一种执行数据读取（输入流）或数据写入（输出流）的对象。输入和输出流通常与底层文件或字符串相关联。就像你在第 1 章学到的模板类 `std::basic_string<>` 一样，流模板类也使用字符类型（如 `char` 或 `wchar_t`）进行参数化。

图 2-1 展示了 I/O 流的模板类层次结构。从编程角度来看，最重要的类是图中靠下方的那些。浅色矩形表示文件流对象，而深色矩形表示字符串流。对于每个叶子类，STL 都使用 `char` 和 `wchar_t` 类型定义了别名。例如，`std::ifstream` 和 `std::wifstream` 分别是 `std::basic_ifstream<char>` 和 `std::basic_ifstream<wchar_t>` 的别名。这些是文件输入流。类似地，输出流 `std::ostringstream` 和 `std::wostringstream` 分别是 `std::basic_ostringstream<char>` 和 `std::basic_ostringstream<wchar_t>` 的别名。

![图 2-1：输入和输出流的类层次结构](img/620057_1_En_2_Fig1_HTML.jpg)

表 2-2 展示了用于标准 I/O 操作的全局流对象。标准 I/O 通常使用终端或模拟终端的 GUI 应用程序执行。这意味着，除非重定向生效，否则程序可以通过读取 `std::cin` 获取键盘输入，并将文本写入 `std::cout`、`std::cerr` 或 `std::clog`。也可以使用相应的宽字符版本。表 2-2 中显示的 I/O 流通常用于命令行程序，在 GUI 应用程序中可能不可用。GUI 应用程序通常使用平台特定的 API 进行键盘输入和显示输出。

**表 2-2：全局 I/O 流**

| I/O 流 | 类 | C 流 | 描述 |
| --- | --- | --- | --- |
| `std::cerr` `std::wcerr` | `std::ostream` `std::wostream` | `stderr` | 标准错误流 |
| `std::cin` `std::wcin` | `std::istream` `std::wistream` | `stdin` | 标准输入流 |
| `std::clog` `std::wlog` | `std::ostream` `std::wostream` | `stderr` | 标准日志流 |
| `std::cout` `std::wcout` | `std::ostream` `std::wostream` | `stdout` | 标准输出流 |

`std::cerr` 和 `std::clog`（以及相应的宽字符流对象）之间的主要区别在于，前者的输出是未缓冲的（默认操作），而后者的输出是缓冲的。C++ 程序可以使用 `operator>>` 的重载或 `std::istream` 提供的成员函数之一，从输入流 `std::ifstream` 或 `std::istringstream` 读取数据。类似地，程序可以使用 `operator<<` 的重载或 `std::ostream` 提供的成员函数之一，将数据写入输出流 `std::ofstream` 或 `std::ostringstream`。相同的运算符和继承关系也适用于相应的 `wchar_t` 重载。

基础 I/O 流类 `std::ios_base` 维护了一系列格式和状态标志，程序可以使用这些标志来指定格式化选项或检测错误条件。程序可以使用操纵器或成员函数来修改由 `std::ios_base` 维护的格式化标志。

乍一看，C++ I/O 流库可能有点令人困惑。学习 C++ I/O 流的最佳方法是通过示例，你将在本章及后续章节中研究几个示例。这些示例演示了你需要理解的基本 I/O 流操作，以便有效利用 STL 类和算法。需要注意的是，这些示例及相关讨论并未详尽阐述整个 C++ I/O 流库。附录 B 包含一份参考资料列表，你可以查阅以获取有关高级 I/O 流使用的更多信息。

## 示例：输出流格式化

源代码示例 `Ch02_02` 演示了使用输出流进行格式化写入。清单 2-2-1 展示了此示例的第一个函数。

```cpp
//-------------------------------------------------------------------------
// Ch02_02_ex.cpp
//-------------------------------------------------------------------------
#include <iostream>
#include <iomanip>
#include <format>
#include <sstream>
#include <fstream>
#include <memory>
#include <string>
#include <vector>
#include "Ch02_02.h"
#include "Line.h"
#include "MF.h"

void Ch02_02_ex1()
{
    constexpr int a {100};
    constexpr long long b {-300};
    // bool output
    std::cout << std::boolalpha;
    std::cout << "a == 100: " << (a == 100) << '\n';

    // hexadecimal output
    std::cout << std::hex;
    std::cout << "a: 0x" << a << '\n';

    // pointer output
    auto a_addr = &a;
    auto a_addr_bin = MF::addr_to_bin(a_addr);
    std::cout << "a_addr: 0b" << a_addr_bin << '\n';

    // reset std::cout to decimal
    std::cout << std::dec;
}
```

*清单 2-2-1：示例 Ch02_02 – `Ch02_02_ex1()`*

## 代码解析

`Ch02_02_ex1()` 的第一个可执行语句 `std::cout << "a == 100: "` 使用 `operator<<` 将 C 风格文本字符串写入 `std::cout`。更具体地说，此表达式调用 `std::ostream& operator<<(std::ostream&, const char*)` 将一个以空字符结尾的字符串写入全局 `std::ostream` 对象 `std::cout`。头文件 `<ostream>` 为所有基本的 C++ 类型（例如 `char`、`int`、`long`、`float` 等）定义了 `operator<<` 的重载。用户定义的类也可以定义自己的 `operator<<` 重载，你很快就会看到。下一条语句 `std::cout << (a == 100)` 将布尔表达式的结果写入 `std::cout`。接着是 `std::cout << '\n';`，它将一个换行符写入 `std::cout`。

随后的表达式将 `operator<<` 的多次使用链接在一起。这是可能的，因为每次使用 `std::cout << value` 都会返回对 `std::cout` 的引用。所有 `std::ostream` 对象都支持这种链接能力，而不仅仅是 `std::cout`。另外，请注意链中使用了操纵器 `std::boolalpha`。

操纵器是独特的对象，可用于在从输入流读取或向输出流写入时指定格式化选项。例如，操纵器 `std::boolalpha` 指示输出流将 `bool` 值格式化为字符串（“false”或“true”），而不是数字（0 或 1）。操纵器也用于执行控制操作，例如刷新输出流的缓冲区。表 2-3 列出了一些常用的操纵器；这些定义在头文件 `<iomanip>` 中。

函数 `Ch02_02_ex1()` 中的下一个代码块将值 `a` 和 `b` 写入 `std::cout`。随后是一个代码块，它也将值 `a` 和 `b` 写入 `std::cout`，但使用操纵器来格式化输出。操纵器 `std::hex` 指示 `std::cout` 将整数格式化为十六进制值，操纵器 `std::showbase` 启用在格式化十六进制值时插入前缀“0x”或“0X”（当使用 `std::oct` 时，它也会插入“0”前缀）。表 2-3 列出了常见的 I/O 流操纵器。

**表 2-3 常见的 I/O 流操纵器**

| 操纵器 | 描述 |
| --- | --- |
| `boolalpha`, `noboolalpha` | 为 `bool` 值选择文本或数字表示 |
| `dec`, `hex`, `oct` | 选择整数输入和输出的数字进制 |
| `endl` | 写入换行符，刷新输出流缓冲区 |
| `ends` | 写入空字符，不刷新流 |
| `fixed`, `scientific`, `hexfloat`, `defaultfloat` | 选择浮点数表示法 |
| `flush` | 刷新输出流缓冲区 |
| `left`, `right` | 使用当前填充字符选择左/右对齐 |
| `showbase`, `noshowbase` | 启用/禁用数值的进制前缀（例如 0x） |
| `showpos`, `noshowpos` | 启用/禁用正数值的加号 |
| `showpoint`, `noshowpoint` | 启用/禁用浮点数的显式小数点 |
| `skipws`, `noskipws` | 启用/禁用在输入时跳过前导空白字符 |
| `uppercase`, `nouppercase` | 启用/禁用数值的大写字母 |
| `unitbuf`, `nounitbuf` | 启用/禁用每次写入后刷新输出缓冲区 |
| `ws` | 忽略输入流中的前导空白字符 |
| `resetiosflags()` | 清除指定的 I/O 格式标志 |
| `setbase()` | 设置整数输入或输出的数字进制（8、10 或 16） |
| `setfill()` | 设置填充字符（默认填充字符为空格） |
| `setiosflags()` | 设置指定的 I/O 格式标志 |
| `setprecision()` | 设置浮点数的精度 |
| `setw()` | 设置下一个输入或输出操作的字段宽度 |

向前扫描几行，可以看到其他操纵器的使用，包括 `std::noshowbase`、`std::uppercase` 和 `std::setfill('0')`。操纵器 `std::setw(w)` 设置输出流的字段宽度。字段宽度值 `w` 仅影响写入输出流的下一个数据值。这意味着必须为每个需要显式字段宽度的数据值使用操纵器 `std::setw()`。

I/O 流库不包含用于二进制输出的操纵器。但是，你可以利用类 `std::bitset<>` 来生成二进制输出，如 `Ch02_02_ex1()` 所示。类 `std::bitset<>` 是一个模板类，表示一个固定大小的位序列。表达式 `std::bitset<sizeof(uintptr_t) * 8> a_addr_bin(a_addr)` 使用 `uintptr_t a_addr` 的位创建了一个长度为 `sizeof(uintptr_t) * 8` 的位集。下一条语句将存储在 `a_addr_bin` 中的位值写入 `std::cout`。

`Ch02_02_ex1()` 的最后一条语句 `std::cout << std::dec` 将全局流 `std::cout` 的整数格式重置为十进制。使用 I/O 流时，务必记住，流会记住使用操纵器后其格式属性的任何更改。对于当前示例，在退出 `Ch02_02_ex1()` 之前未能使用操纵器 `std::dec`，意味着后续向 `std::cout` 写入整数值将继续使用十六进制格式。使用操纵器与流（尤其是全局流对象）配合的程序，通常需要定义规则，以便在函数边界之间修改或保留流的格式属性。

清单 2-2-2 展示了 `Ch02_02_ex2()` 的代码。此函数重点介绍了浮点数的几种格式选项。请注意，此函数需要一个类型为 `std::ostream&` 的参数值。在当前示例中，`Ch02_02_ex2()` 使用 `std::cout` 作为参数调用，但也可以使用文件输出流参数调用，你很快就会看到。

```cpp
void Ch02_02_ex2(std::ostream& os)
{
    using namespace std::numbers;

    // 保存当前标志和精度
    auto old_flags = os.flags();
    auto old_precision = os.precision(4);
    os << "old_precision: " << old_precision << '\n';

    // 使用 fixed 进行浮点数输出
    os << std::fixed;
    os << "\ne:  " << e << '\n';
    os << "pi: " << pi << '\n';

    // 使用 setprecision() 进行浮点数输出
    os << std::setprecision(10);
    os << "e:  " << e << '\n';
    os << "pi: " << pi << '\n';

    // 使用科学计数法进行浮点数输出
    double a = e / 10000.0;
    double b = pi * 10000.0;
    os << std::scientific << std::setprecision(6);
    os << "\na: " << a << '\n';
    os << "b: " << b << '\n';

    // 使用 showpos 进行浮点数输出
    a = -a;
    os << std::fixed << std::showpos;
    os << "\na: " << a << '\n';
    os << "b: " << b << '\n';

    // 恢复原始标志和精度
    os.flags(old_flags);
    os.precision(old_precision);
}
// 清单 2-2-2 示例 Ch02_02 – Ch02_02_ex2()
```

函数 `Ch02_02_ex2()` 以 `using namespace std::numbers`（C++20）语句开头，该语句便于直接使用定义在 `<numbers>` 中的数值常量 `pi` 和 `e`。`Ch02_02_ex2()` 中的第一个代码块使用 `os.flags()` 和 `os.precision(4)` 来保存流 `os` 的当前格式标志和精度设置。后一个调用还将新的精度值设置为四。使用成员函数（继承自 `std::ios_base`）修改精度（或表 2-3 中显示的任何其他值）的一个优点是，该函数会返回旧的设置。如有必要，可以使用此值来恢复调用者的设置。

`Ch02_02_ex2()` 中的下一个代码块利用操纵器 `std::fixed` 为浮点数指定十进制表示法（默认表示法根据适配情况使用十进制或科学计数法）。然后，它使用四位精度将 `pi` 和 `e` 写入 `os`。随后的代码块执行相同的操作，但在写入之前使用操纵器 `std::setprecision(10)` 更改流的精度设置。

`Ch02_02_ex2()` 的最后几个代码块重点介绍了操纵器 `std::scientific`（使用科学计数法格式化浮点值）和 `std::showpos`（为正数插入前导 `+` 字符）的使用。`Ch02_02_ex2()` 的最后两条语句恢复了流 `os` 的调用者原始标志和精度设置。

清单 2-2-3 中所示的函数 `Ch02_02_ex3()` 利用操纵器 `std::setfill('_')` 更改填充字符（`std::ostream` 对象的默认填充字符是空格）。它还利用操纵器 `std::left` 和 `std::right` 对文本字符串执行左对齐和右对齐。`Ch02_02_ex3()` 的最后两条语句应用了操纵器 `std::quoted()`。此操纵器在指定字符串周围插入引号。默认引号字符是 `"`，但可以像演示的那样更改为其他字符。

## 本节中的示例使用了以类型 `char` 参数化的流对象（例如 `std::cout`、`std::ofstream` 等），但你也可以使用对应的 `wchar_t` 版本 `std::wcout` 和 `std::wofstream` 来执行格式化流输出。

### 清单 2-2-3
示例 `Ch02_02` – `Ch02_02_ex3()`

```cpp
void Ch02_02_ex3(std::ostream& os)
{
constexpr int w {40};
std::string s1 {"0123456789"};
std::string s2 {"abcdefghijklmnopqrstuvwxyz"};
// 使用 left、right 和 setw 进行字符串输出
os << std::setfill('_');
os << "s1: " << std::left << std::setw(w) << s1 << '\n';
os << "s2: " << std::left << std::setw(w) << s2 << '\n';
os << "s1: " << std::right << std::setw(w) << s1 << '\n';
os << "s2: " << std::right << std::setw(w) << s2 << '\n';
// 使用 quoted 进行字符串输出
os << std::setfill(' ');
os << "\ns1 quoted: " << std::quoted(s1) << '\n';
os << "s2 quoted: " << std::quoted(s2, '|') << '\n';
}
```

清单 2-2-4 展示了 `Ch02_02_ex4()` 函数的代码。该函数重点演示了输出文件类 `std::ofstream` 的基本用法。该函数的开头语句使用 `MF::mk_test_filename()` 来构造一个文件名字符串。此函数会在指定的基本名称前添加目录名和文件名前缀字符串。目录名和文件名前缀字符串定义在 `Common/MF.h` 中；你可以根据需求自行修改。命名空间 `MF`^(⁶) 还包含其他一些在多个源代码示例中使用的杂项函数。文件名字符串 `fn` 用于初始化并打开 `std::ofstream ofs`。

### 清单 2-2-4
示例 `Ch02_02` – `Ch02_02_ex4()`

```cpp
void Ch02_02_ex4()
{
// 打开测试文件
std::string fn = MF::mk_test_filename("ch02_02_ex4.txt");
std::ofstream ofs {fn};
// 打开成功？
if (!ofs.good())
{
std::println("使用文件 {} 打开失败", fn);
return;
}
// 写入 std::ofstream
Ch02_02_ex2(ofs);
ofs.close();
std::println("结果已保存至文件 {}", fn);
}
void Ch02_02_ex()
{
std::println("\n----- Ch02_02_ex1() -----");
Ch02_02_ex1();
std::println("\n----- Ch02_02_ex2() -----");
Ch02_02_ex2(std::cout);
std::println("\n----- Ch02_02_ex3() -----");
Ch02_02_ex3(std::cout);
std::println("\n----- Ch02_02_ex4() -----");
Ch02_02_ex4();
}
```

下一个代码块使用 `ofs.good()` 来判断文件 `fn` 是否被构造函数成功打开。如果为真，函数 `Ch02_02_ex4()` 会以 `ofs` 作为参数调用 `Ch02_02_ex2()`，这意味着 `Ch02_02_ex2()` 会将其结果写入文件 `fn` 而非 `std::cout`。随后的 `ofs.close()` 在技术上并非必需，因为 `ofs` 的析构函数会自动关闭已打开的文件流。然而，在完成所有 I/O 操作后显式关闭文件被视为良好的编程实践，以避免不必要的系统资源消耗。

表 2-4 列出了程序可用于判断文件流在其构造函数或任何 I/O 操作之后状态的其它 `std::basic_ios<>` 函数。类 `std::basic_ios<>` 是文件流类的基类，如图 2-1 所示。

表 2-4

`std::basic_ios<>` 和 `std::ios_base` 的状态函数与状态位

| 状态函数 `std::basic_ios<>` | 状态位 `std::ios_base` | 描述 |
| :--- | :--- | :--- |
| `good()` |   | 如果 `eofbit`、`failbit` 和 `badbit` 均为 false，则为 true |
| `eof()` | `eofbit` | 如果检测到文件结尾，则为 true，否则为 false |
| `fail()` | `failbit` | 如果发生流错误，则为 true，否则为 false |
| `bad()` | `badbit` | 如果发生不可恢复的错误，则为 true，否则为 false |
| `rdstate()` |   | 返回所有状态位的 `std::ios_base::iostate<>` 掩码 |
| `setstate()` |   | 使用 `std::ios_base::iostate<>` 掩码设置状态位 |
| `clear()` |   | 清除所有状态位；将状态位设置为新值 |
| `operator!()` |   | 如果 `badbit` 或 `failbit` 为 true，则返回 true |

你将在本章及后续章节中看到更多 I/O 流的示例。以下是源代码示例 `Ch02_02` 的结果：

```
----- 示例 Ch02_02 的结果 -----
----- Ch02_02_ex1() -----
a == 100: 1
a == 100: true
a: 100
b: -300
a: 0x64
b: 0xfffffffffffffed4
a_addr: 0X000000DB15EFFB10
a_addr: 0x000000db15effb10
a_addr: 0b0000000000000000000000001101101100010101111011111111101100010000
----- Ch02_02_ex2() -----
old_precision: 6
e:  2.7183
pi: 3.1416
e:  2.7182818285
pi: 3.1415926536
a: 2.718282e-04
b: 3.141593e+04
a: -0.000272
b: +31415.926536
----- Ch02_02_ex3() -----
s1: 0123456789______________________________
s2: abcdefghijklmnopqrstuvwxyz______________
s1: ______________________________0123456789
s2: ______________abcdefghijklmnopqrstuvwxyz
s1 quoted: "0123456789"
s2 quoted: |abcdefghijklmnopqrstuvwxyz|
----- Ch02_02_ex4() -----
results saved to file ./~~ch02_02_ex4.txt
```

## 使用 `std::format()` 进行格式化输出

与用于格式化 I/O 的传统 C 函数相比，上一节讨论的 C++ I/O 流函数是一次有价值的升级。然而，当需要使用多个操纵器来执行本应简单的格式化操作时，这些函数明显缺乏简洁性。此外，跨函数边界跟踪流状态变化也颇具挑战性。C++20 的格式化库通过采用模仿 Python 中使用的格式说明符来弥补这一不足。

C++20 格式化库 `<format>` 包含许多用于生成格式化输出的实用函数。该库的典型成员是 `std::format()`，它是一个可变参数模板函数，根据第一个参数（格式字符串）来格式化一组参数值。例如，考虑以下代码：

# C++ `std::format` 详解与示例

## 格式化函数 `format_ex1()`

执行函数 `format_ex1()` 会得到以下结果：

```
a=100, b=   200, c=0X00123456789ABC
f=-2.9957, e=5.99146455  , d=17.32
abcdefghij~~~~~~~~~~, #####abcdefghij#####, ==========abcdefghij
```

目前，不必担心格式说明符字符串的内容，只需注意 `std::format()` 返回一个 `std::string` 类型的值。此外，还有一个返回 `std::wstring` 类型值的重载版本。同时，请注意 `{}` 的使用，它表示一个格式说明符。格式说明符的语法如下：

```
{arg-id:fill-and-align sign # 0 width precision L type}
```

表 2-5 描述了每个格式说明符字段的含义。花括号内的所有字段都是可选的。使用 `{}` 格式说明符会指示 `std::format()` 使用一个根据类型而变化的默认说明符来格式化值。

## 格式说明符字段 (表 2-5)

| 字段 | 描述 |
| --- | --- |
| `arg-id` | 参数的索引 |
| `fill-and-align` | 填充字符（除 `{` 或 `}` 之外的任何字符，后跟 `<`（左对齐）、`^`（居中对齐）或 `>`（右对齐）之一） |
| `sign` | 可以是 `+`（始终显示符号）、`-`（默认，仅对负值显示符号）、空格（为非负值添加前导空格，否则使用 `-`） |
| `#` | 整数 – 为二进制、八进制、十六进制值添加前导 `0b`、`0B`、`0`、`0x`、`0X`）。浮点数 – 始终显示浮点值的小数点 |
| `0` | 用前导零填充值（如果使用了对齐方式则忽略） |
| `width` | 指定最小字段宽度的整数值（默认为 0） |
| `.precision` | 浮点数 – 精度字符串 – 要包含在嵌套替换字段中的格式化参数的最长前缀 |
| `L` | 对算术类型执行区域设置转换（例如，数字分隔符） |
| `type` | `b` 或 `B` – 二进制，基数前缀为 `0b` 或 `0B`；`c` – 字符；`d` – 十进制；`o` – 八进制，非零值的基数前缀为 `0`；`x`、`X` – 十六进制，基数前缀为 `0x` 或 `0X`；`a`、`A` – 浮点十六进制；`e`、`E` – 浮点科学计数法（默认精度为 6）；`f`、`F` – 浮点定点表示法（默认精度为 6）；`g`、`G` – 浮点通用表示法（默认精度为 6）；无 – 使用类型的默认值；`p`、`P` – 指针类型 |

嵌套替换字段是包含在第一组 `{}` 内的第二组 `{}`。嵌套替换字段可用于指定宽度和精度的运行时值。

与大多数 C++ 编程特性一样，学习 `std::format()` 和格式说明符的最佳方法是研究一些示例。源代码示例 `Ch02_03` 演示了 `std::format()` 以及各种格式说明符的典型用法。清单 2-3-1 展示了函数 `Ch02_03_ex1()` 的代码。

## 示例 `Ch02_03_ex1()` (清单 2-3-1)

```cpp
//------------------------------------------------------------------------
// Ch02_03_ex.cpp
//------------------------------------------------------------------------
#include <iostream>
#include <string>
#include <format>
#include <cmath>
#include "Ch02_03.h"
#include "Line.h"
#include "MF.h"

void Ch02_03_ex1()
{
    constexpr int a {100};
    constexpr int b {-200};
    constexpr long long c {300};
    constexpr long long d {-400};

    // bool 格式
    std::cout << std::format("bool: {:d}\n", true);
    std::cout << std::format("bool: {}\n", false);
    std::cout << std::format("bool: {:s}\n", (bool)a);
    std::cout << std::format("bool: {:s}\n", (bool)b);
    std::cout << std::format("bool: {:s}\n", (bool)c);
    std::cout << std::format("bool: {:s}\n", (bool)d);

    // 二进制格式
    std::cout << std::format("binary: {:b}\n", a);
    std::cout << std::format("binary: {:B}\n", b);
    std::cout << std::format("binary: {:b}\n", c);
    std::cout << std::format("binary: {:B}\n", d);

    // 使用参数 ID 的十进制格式
    std::cout << std::format("a: {0} a: {0:d} a: {0:_<10d} a: {0:_¹⁰d}\n", a);
}
```

## `Ch02_03_ex1()` 代码解析

`Ch02_03_ex1()` 中的第一个代码块演示了 `bool` 格式化。对于 `bool` 类型，使用说明符 `{:d}` 会指示 `std::format()` 输出数值（`0` = false，`1` = true）。使用格式说明符 `{}` 或 `{:s}` 会输出文本形式（“false” 或 “true”）。请注意，`std::format()` 的输出通过 `operator<<` 定向到 `std::cout`。

`Ch02_03_ex1()` 中的下一个代码块重点展示了十进制整数的格式化。前两条语句使用格式说明符 `{}` 和 `{:d}` 来默认格式化一个十进制整数。接下来的代码块使用了填充字符、对齐字符以及宽度说明符 `10`。如果提前查看示例 `Ch02_03` 的结果部分，可以看到对齐字符如何影响输出。这里值得指出的是，`std::format()` 使用的格式说明符不需要像 `std::printf()` 那样使用任何大小修饰符。格式说明符 `{:d}` 可用于任何基本整数类型，无论是有符号还是无符号。

要使用十六进制表示法输出整数，函数可以使用说明符 `{:x}`，如下一个代码块所示。当对有符号整数类型使用 `{:x}` 时，如果值小于零，输出将包含一个前导负号。这就是接下来的四个 `std::format()` 实例应用 `static_cast<>` 转换的原因。请注意，格式说明符 `{:#010x}` 包含一个 `#` 符号，它指示 `std::format()` 输出前导文本 “0x”（对于类型 `X` 则为 “0X”）。随后的 `0` 是填充字符，`10` 指定了最小字段宽度。使用二进制数字输出整数值与十六进制基本相同，只是使用 `b`（或 `B`）代替 `x`（或 `X`），如示例所示。

`Ch02_03_ex1()` 的最后一个代码块演示了如何使用参数 ID 从参数包中选择特定值。参数 ID `0` 对应于格式字符串后的第一个参数，`1` 对应于第二个参数，依此类推。请注意，格式字符串中的参数 ID 不必连续指定，并且每个参数 ID 可以多次使用。当使用参数 ID 时，它们必须用于所有格式说明符，或者都不使用。

## 示例 `Ch02_03_ex2()` (清单 2-3-2)

清单 2-3-2 展示了函数 `Ch02_03_ex2()` 的源代码，该函数使用浮点说明符来练习 `std::format()`。请注意，此函数包含一个 `std::ostream&` 类型的参数用于输出。

# 示例 Ch02_03

本节将通过一系列示例展示 `std::format()` 的各种用法。

## 示例 Ch02_03_ex2

清单 2-3-2 展示了函数 `Ch02_03_ex2()` 的代码。

```
void Ch02_03_ex2(std::ostream& os)
{
using namespace std::numbers;
// floating-point format
os 12.6f}, pi: {:_>12.6f}\n", e, pi);
os << std::format("e: {:_¹².6f}, pi: {:_¹².6f}\n", e, pi);
// floating-point format using nested replacement
os << std::format("\ne:  {:{}.{}f}\n", e, 6, 3);
os << std::format("pi: {:{}.{}f}\n", pi, 16, 8);
// floating-point format using scientific notation
double a = e * 10000.0;
double b = pi / 100000.0;
os << std::format("\na: {:8.4e}, b: {:8.4e}\n", a, b);
os << std::format("a: {:16.8e}, b: {:16.8e}\n", a, b);
}
```

`Ch02_03_ex2()` 中的第一个代码块使用了格式说明符 `{}` 和 `{:f}`。两者的区别在于，后者默认使用六位精度。接下来的代码块使用了包含显式宽度和精度值的格式说明符。请注意 `+` 号的使用，它指示 `std::format()` 为正值添加前导加号。下一组对 `std::format()` 的调用演示了填充字符和对齐方式。随后是一个使用嵌套替换说明符的代码块，这对于在运行时计算宽度和精度非常有用（当前示例仅使用整数字面量）。函数 `Ch02_03_ex2()` 中的最后一个代码块使用了科学计数法的格式说明符。

## 示例 Ch02_03_ex3

清单 2-3-3 展示了函数 `Ch02_03_ex3()` 的代码。该函数演示了如何对 `std::string` 类型的值使用格式说明符。

```
void Ch02_03_ex3(std::ostream& os)
{
std::string s1 {"0123456789"};
std::string s2 {"abcdefghijklmnopqrstuvwxyz"};
std::string sr {"red"};
std::string sg {"green"};
std::string sb {"blue"};
// string format (default)
os 40s}\n", s1);
os 10s} {0:_<10s} {0:_¹⁰s}\n", sg);
}
```

`std::format()` 一个极其重要的保护特性是它对格式说明字符串执行的编译时和运行时检查。例如，如果某个函数尝试使用诸如 `{:f}` 这样的浮点格式说明符来格式化一个整数值，C++ 编译器必须标记一个错误。清单 2-3-4 中展示的函数 `Ch02_03_ex4()` 的前两次 `std::format()` 调用就提供了一个示例。移除这两行中任意一行的注释，源代码将无法编译。

## 示例 Ch02_03_ex4

清单 2-3-4 展示了函数 `Ch02_03_ex4()` 的代码。

```
void Ch02_03_ex4(std::ostream& os)
{
int x {10};
float y{22.5f};
std::string fmt1 {"{:d}, {:f}"};
std::string fmt2 {"{:f}, {:d}"};
//    os << std::format("x: {:f}\n", x);            // 错误 - 编译器报错
//    os << std::format("y: {:d}\n", y);            // 错误 - 编译器报错
try
{
auto args {std::make_format_args(x, y)};
std::string s1 {std::vformat(fmt1, args)};  // 正确
os << s1 << '\n';
std::string s2 {std::vformat(fmt2, args)};  // 抛出 std::format_error 异常
os << s1 << '\n';
}
catch (const std::format_error& fe)
{
os << "\n 捕获到 std::format_error 异常" << '\n';
os << "fe.what() 文本: " << fe.what() << '\n';
}
}
```

关于 `std::format()` 的格式说明字符串，另一个重要事项是它必须是一个编译时常量，这意味着在需要运行时创建格式说明符的情况下，不能使用 `std::format()`。然而，格式化库包含一个名为 `std::vformat()` 的函数，它支持非常量的格式说明字符串。与其对应函数 `std::format()` 一样，`std::vformat()` 也会对提供的格式说明字符串执行运行时检查。

`Ch02_03_ex4()` 的 `try` 块演示了格式说明字符串的运行时错误检查。`try` 块内的第一条语句使用 `std::make_format_args(x, y)` 创建一个参数值对象，该对象可以传递给 `std::vformat()`。下一条语句使用 `std::vformat()` 并依据格式说明字符串 `fmt1` 来格式化 `args`（即 `x` 和 `y`）。然后将格式化后的字符串 `s1` 写入 `std::ostream os`。接下来的两条语句执行相同的操作。但是，请注意 `fmt2` 中的格式说明符是错误的；`{:f}` 被用于 `int x`，而 `{:d}` 被用于 `float y`。一旦检测到这个格式错误，`std::vformat()` 就会抛出一个 `std::format_error` 异常。

## 示例 Ch02_03_ex5

清单 2-3-5 展示了 `Ch02_03_ex5()` 的代码，该代码演示了如何将 `std::format()` 与模板类 `Line<>` 一起使用。

```
void Ch02_03_ex5(std::ostream& os)
{
Line line1 {0, 0, 3, 4};
Line line2 {1, 12, 12, -1};
Line line3 {10.0f, 15.0f, 10.0f, 22.0f};
Line line4 {-8.0, 8.0, 8.0, -8.0};
// Line format
os << std::format("line1: {}\n", line1);
os << std::format("line2: {}\n", line2);
os << std::format("line3: {}\n", line3);
os << std::format("line4: {}\n", line4);
}

void Ch02_03_ex()
{
std::println("\n----- format_ex1 -----");
format_ex1();
std::println("\n----- Ch02_03_ex1() -----");
Ch02_03_ex1();
std::println("\n----- Ch02_03_ex2() -----");
Ch02_03_ex2(std::cout);
std::println("\n----- Ch02_03_ex3() -----");
Ch02_03_ex3(std::cout);
std::println("\n----- Ch02_03_ex4() -----");
Ch02_03_ex4(std::cout);
std::println("\n----- Ch02_03_ex5() -----");
Ch02_03_ex5(std::cout);
}
```

将 `std::format()` 与用户自定义类一起使用，与将其用于基本类型并没有太大区别。但是，在实现这一点之前，用户自定义类必须定义一个结构体和几个成员函数来处理必要的格式化操作。清单 2-3-6 展示了类 `Line<>` 的部分代码（完整代码请参见清单 1-7-2）。

# C++ 格式化输出：从 `Line` 类到 `std::print`

## `Line` 类的代码与解释

```cpp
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
// attributes
T m_X0 {};
T m_Y0 {};
T m_X1 {};
T m_Y1 {};
};
// class Line formatter
template  struct std::formatter> : std::formatter
{
constexpr auto parse(std::format_parse_context& fpc)
{ return fpc.begin(); }
auto format(Line line, std::format_context& fc) const
{ return std::format_to(fc.out(), "{}", line.to_str()); }
};
```

类`Line<>`定义了一个名为`to_str()`的私有成员函数。该函数使用直线的属性构建一个文本字符串。`std::format()`在格式化`Line<>`时会调用`to_str()`函数。`operator<<(std::stream& const Line<T>& line)`也会调用它。在`to_str()`内部，请注意`std::format_to()`的使用。此函数的格式化方式与`std::format()`相同，但会将结果字符串写入由第一个参数指定的输出迭代器。函数`std::back_inserter()`是一个模板函数，它返回一个类型为`std::back_insert_iterator`的迭代器，而`std::format_to()`使用此迭代器将新字符串追加到目标字符串`s`的末尾。您将在第 3 章中了解更多关于`std::back_inserter()`的信息。对于当前示例，只需理解`std::back_inserter(s)`会将新字符串追加到字符串`s`的末尾即可。

函数`std::format_to()`使用的格式说明符与`std::format()`相同。由`to_str()`构建的字符串包含坐标属性`m_X0`、`m_Y0`、`m_X1`和`m_Y1`，以及直线的长度和斜率。

在清单 2-3-6 的底部，定义了一个名为`std::formatter<Line<>>`的模板结构体。请注意，该结构体包含两个成员函数。每当使用`std::format()`（或相关的格式化库函数）来格式化`Line<>`的实例时，`parse()`和`format()`都会被调用。`parse()`的目的是处理`Line<>`的自定义格式说明符。类`Line<>`没有定义自定义格式说明符，因此`parse()`返回`fpc.begin()`。函数`format()`负责实际的格式化工作。该函数将由`to_str()`构建的`std::string`写入到`fc.out()`返回的输出迭代器中。`std::formatter<Line<T>>`的组织结构对于与`std::format()`一起使用以执行简单格式化的用户自定义类来说是典型的。在本书的后续部分，你将学习如何为用户自定义类创建自定义格式说明符。你还将学习如何使用日期和时间的 chrono 格式说明符。以下是示例 Ch02_03 的结果：

```
----- Results for example Ch02_03 -----
----- Ch02_03_ex1() -----
a == 100: 1
b == 400: 0
a == 100: true
b == 400: false
a: 100
b: -200
a: _______100
a: 100_______
a: ___100____
a: 64
b: -c8
a: 0x00000064
b: 0xffffff38
c: 0X000000000000012C
d: 0XFFFFFFFFFFFFFE70
a: 0b00000000000000000000000001100100
b: 0b11111111111111111111111100111000
c: 0b0000000000000000000000000000000000000000000000000000000100101100
b: 0b1111111111111111111111111111111111111111111111111111111001110000
a: 100 c: 300 b: -200 c: 300 a: 100
a: _______100 a: 100_______ a: ___100____
----- Ch02_03_ex2() -----
e: 2.718281828459045, pi: 3.141592653589793
e: 2.718282, pi: 3.141593
e:   2.718282, pi:   3.141593
e:   2.7182818285, pi:   3.1415926536
e:  +2.718282, pi:  +3.141593
e: 2.718282____, pi: 3.141593____
e: ____2.718282, pi: ____3.141593
e: __2.718282__, pi: __3.141593__
e:   2.718
pi:       3.14159265
a: 2.7183e+04, b: 3.1416e-05
a:   2.71828183e+04, b:   3.14159265e-05
----- Ch02_03_ex3() -----
s1: 0123456789
s2: abcdefghijklmnopqrstuvwxyz
s1: 0123456789~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
s1: ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~0123456789
s1: ~~~~~~~~~~~~~~~0123456789~~~~~~~~~~~~~~~
red red green green blue blue
_____green green_____ __green___
----- Ch02_03_ex4() -----
10, 22.500000
caught std::format_error exception
fe.what() text: Invalid presentation type for integer
----- Ch02_03_ex5() -----
line1: [(0, 0, 3, 4) | (5.0000, 1.3333)]
line2: [(1, 12, 12, -1) | (17.0294, -1.1818)]
line3: [(10, 15, 10, 22) | (7.0000, nan)]
line4: [(-8, 8, 8, -8) | (22.6274, -1.0000)]
```

## 使用 `std::print()` 进行格式化输出

C++23 新增了用于格式化输出的打印函数，包括`std::print()`和`std::println()`。这两个函数的区别在于，后者会自动在输出末尾追加一个换行符。`std::print()`和`std::println()`函数都使用你在上一节学到的相同格式说明符。它们还将结果写入输出流`std::cout`。在 `<print>` 中定义了重载，以便使用任何`std::ostream`或`std::wostream`类型的对象来使用`std::print()`和`std::println()`。

清单 2-4 展示了示例 Ch02_04 的源代码，该示例演示了`std::println()`的使用。在此清单中，函数`Ch02_04_ex1()`使用`std::print()`在`std::cout`上打印格式化的整数。这里使用的格式说明符与`Ch02_03_ex1()`中使用的完全相同。`Ch02_04_ex2()`也是如此，它打印格式化的浮点值。请注意，`Ch02_04_ex2()`中的`std::println()`调用使用了`std::ostream&`类型的参数。

```
//-------------------------------------------------------------------------
// Ch02_04_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include "Ch02_04.h"
#include "Line.h"
#include "MF.h"
void Ch02_04_ex1()
{
constexpr int a {1000};
constexpr int b {-2000};
constexpr long long c {3000};
// bool 打印
std::println("b == 400: {:d}", b == 400);
std::println("b == 400: {:s}", b == 400);
// 十进制打印
std::println("a: {}", a);
std::println("b: {:d}", b);
// 使用填充字符、对齐方式和宽度说明符进行十进制打印
std::println("a: {:_>10d}", a);
std::println("a: {:_40s}", s1);
std::println(os, "s1: {:~⁴⁰s}", s1);
// 使用参数 ID 进行字符串打印
std::println(os, "{2:s} {1:s} {0:s} {0:s} {1:s} {2:s}", sr, sg, sb);
}
void Ch02_04_ex()
{
std::println("\n----- Ch02_04_ex1() -----");
Ch02_04_ex1();
std::println("\n----- Ch02_04_ex2() -----");
Ch02_04_ex2(std::cout);
std::println("\n----- Ch02_04_ex3() -----");
Ch02_04_ex3(std::cout);
}
清单 2-4 示例 `Ch02_04` – `Ch02_04_ex.cpp`
```

清单 2-4 中的其余函数强调了 `std::println()` 的其他用途。以下是示例 `Ch02_04` 的结果：

```
----- Results for example Ch02_04 -----
----- Ch02_04_ex1() -----
b == 400: 0
b == 400: false
a: 1000
b: -2000
a: ______1000
a: 1000______
a: ___1000___
a: 3e8
c: BB8
a: 0b00000000000000000000001111101000
c: 0b0000000000000000000000000000000000000000000000000000101110111000
a: 1000 c: 3000 b: -2000 c: 3000 a: 1000
----- Ch02_04_ex2() -----
e: 2.718282, pi: 3.141593
e:   2.718282, pi:   3.141593
e:   2.7182818285, pi:   3.1415926536
a: 2.7183e+04, b: 3.1416e-05
a:   2.71828183e+04, b:   3.14159265e-05
----- Ch02_04_ex3() -----
s1: 0123456789~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
s1: ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~0123456789
s1: ~~~~~~~~~~~~~~~0123456789~~~~~~~~~~~~~~~
blue green red red green blue
```

## 使用流进行格式化文件 I/O

本章的最后一个示例名为 `Ch02_05`，演示了使用文件流 `std::ofstream` 和 `std::ifstream` 进行的其他操作。清单 2-5 展示了该示例的源代码。

```
//-------------------------------------------------------------------------
// Ch02_05_ex.cpp
//------------------------------------------------------------------------
#include <iostream>
#include <fstream>
#include <string>
#include "Ch02_05.h"
#include "MF.h"

namespace
{
const char* s_Strings[]
{
"zero", "one", "two", "three", "four", "five", "six", "seven", "eight",
"nine", "ten", "eleven", "twelve", "thirteen", "fourteen", "fifteen",
"sixteen", "seventeen", "eighteen", "nineteen"
};
}

void `Ch02_05_ex1`(const `std::string`& filename)
{
std::ofstream ofs {filename};
if (!ofs.good())
{
std::println("file open error: {:s}", filename);
return;
}

std::println("writing data to file: {:s}", filename);

// using iterators to access elements of C-style array
for (auto iter = std::begin(`s_Strings`); iter != std::end(`s_Strings`); ++iter)
{
std::println(ofs, "{:s}", *iter);
if (!ofs.good())
{
std::println("file write error: {:s}\n", filename);
return;
}
}

ofs.close();
}

void `Ch02_05_ex2`(const `std::string`& filename)
{
std::ifstream ifs {filename};
if (!ifs.good())
{
std::println("file open error: {:s}", filename);
return;
}

std::println("reading data from file: {:s}", filename);

size_t i {};
std::string str {};

while (1)
{
// get next string value from ifs
ifs >> str;
if (ifs.eof())
break;
if (ifs.fail())
{
std::println("file read error: {:s}", filename);
break;
}

// verify string value
std::print("test string: {:15s} | compare: ", str);
if (str == `s_Strings`[i++])
std::println("OK");
else
{
std::println("failed!");
break;
}
}

ifs.close();
}

void `Ch02_05_ex3`(const `std::string`& filename)
{
std::ifstream ifs {filename};
if (!ifs.good())
{
std::println("file open error: {:s}", filename);
return;
}

std::println("reading data from file: {:s}", filename);

size_t num_lines {};
std::string line {};

while (1)
{
// read next line from ifs
std::getline(ifs, line);
if (ifs.eof())
break;
if (ifs.fail())
{
std::println("file read error: {:s}", filename);
break;
}
std::println("line {:4d}: {:s}", ++num_lines, line);
}

std::println("\nnum_lines: {:d}\n", num_lines);
ifs.close();
}

void `Ch02_05_ex`()
{
std::string fn1 = `MF::mk_test_filename`("ch02_05.txt");
std::println("\n----- `Ch02_05_ex1()` -----");
`Ch02_05_ex1`(fn1);
std::println("\n----- `Ch02_05_ex2()` -----");
`Ch02_05_ex2`(fn1);
std::println("\n----- `Ch02_05_ex3()` -----");
`Ch02_05_ex3`(fn1);
}
```

在清单 2-5 中，函数 `Ch02_05_ex1()` 将文本字符串写入文件。此函数中有两个重要的编程技巧值得注意。首先，使用迭代器访问 C 风格数组 `s_Strings` 的元素。这是通过全局函数 `std::begin()` 和 `std::end()` 实现的。在此处使用迭代器访问 C 风格数组的元素是有利的，因为它避免了使用 `sizeof()` 运算符来确定 `s_Strings` 中文本字符串的数量。另一个要点是语句 `std::println(ofs, "{:s}", *iter)`，它将指定的字符串写入输出流 `ofs`。同样的操作也可以使用 `std::ofs << *iter << ‘\n’` 来完成。然而，从本章的示例中可以明显看出，使用带或不带显式输出流的 `std::println()` 能生成更易读的代码（与使用 `operator<<` 和操纵器相比），尤其是在写入多个值时。

函数 `Ch02_05_ex2()` 使用 `operator>>` 从输入文件流中读取数据。在 `while` 循环中，请注意语句 `ifs >> str` 的使用，它从输入文件流 `ifs` 中读取下一个字符串值。下一条语句 `ifs.eof()` 测试 `ifs` 的 `eofbit` 以判断是否到达文件末尾；如果为真，则终止 `while` 循环。随后是 `ifs.fail()`，它检查输入流 `ifs` 是否存在错误条件。

清单 2-5 中的最后一个函数 `Ch02_05_ex3()` 也从输入文件流中读取数据，但使用 `std::getline()` 从文件流 `ifs` 中读取一整行。在处理每行包含多个值的文本文件（例如，逗号分隔值文件）时，使用 `std::getline()` 通常比多次使用 `operator>>` 更方便。获取到的 `std::string` 可以作为参数传递给另一个函数进行进一步解析。以下是示例 Ch02_05 的结果：

```
----- Results for example Ch02_05 -----
----- `Ch02_05_ex1()` -----
writing data to file: `./~~ch02_05.txt`
----- `Ch02_05_ex2()` -----
reading data from file: `./~~ch02_05.txt`
test string: zero            | compare: OK
test string: one             | compare: OK
test string: two             | compare: OK
test string: three           | compare: OK
test string: four            | compare: OK
test string: five            | compare: OK
test string: six             | compare: OK
test string: seven           | compare: OK
test string: eight           | compare: OK
test string: nine            | compare: OK
test string: ten             | compare: OK
test string: eleven          | compare: OK
test string: twelve          | compare: OK
test string: thirteen        | compare: OK
test string: fourteen        | compare: OK
test string: fifteen         | compare: OK
test string: sixteen         | compare: OK
test string: seventeen       | compare: OK
test string: eighteen        | compare: OK
test string: nineteen        | compare: OK
----- `Ch02_05_ex3()` -----
reading data from file: `./~~ch02_05.txt`
line    1: zero
line    2: one
line    3: two
line    4: three
line    5: four
line    6: five
line    7: six
line    8: seven
line    9: eight
line   10: nine
line   11: ten
line   12: eleven
line   13: twelve
line   14: thirteen
line   15: fourteen
line   16: fifteen
line   17: sixteen
line   18: seventeen
line   19: eighteen
line   20: nineteen
num_lines: 20
```

## 总结

以下是本章的关键学习要点：

*   C++ 程序可以使用传统的 C 函数 `std::printf()` 或其同类函数之一来执行格式化输出。但是，在新代码中应使用类型安全的替代方案。

*   C++ 输入/输出库为格式化输入和输出定义了一个类层次结构（图 2-1）。该层次结构中的模板类使用字符类型进行参数化。

*   函数可以使用操纵器来指定流格式化选项或执行控制操作。

*   C++20 包含一个新的格式化库，该库使用类似 Python 的格式说明符。为基础类型和常见字符串类定义了格式说明符。用户定义的类也可以定义自定义格式说明符和格式化函数，以便与 `std::format()`、`std::format_to()` 等一起使用。

*   C++23 引入了新的打印函数，这些函数使用与 `std::format()` 相同的格式说明符。`std::print()` 和 `std::println()` 的默认输出流是 `std::cout`，但定义了重载以方便写入任何输出流。

脚注 1