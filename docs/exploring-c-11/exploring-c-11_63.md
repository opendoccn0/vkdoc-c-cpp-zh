# 64. 位操作

摘要

本探索开启了一系列关于 C++ 类型系统中更高级主题的探索。该系列首先探讨如何操作单个位。本探索从位级别操作整数的运算符开始，然后介绍位域——一种完全不同的位操作方式。最后一个主题是 `bitset` 类模板，它允许你处理任意大小的位集。

本探索开启了一系列关于 C++ 类型系统中更高级主题的探索。该系列首先探讨如何操作单个位。本探索从位级别操作整数的运算符开始，然后介绍位域——一种完全不同的位操作方式。最后一个主题是 `bitset` 类模板，它允许你处理任意大小的位集。

## 整数作为位集

计算机编程中一种常见的习惯用法是将整数视为位掩码。这些位可以表示一组小整数，如果位置 n 的位为 1，则值 n 属于该集合；如果对应位为 0，则 n 不在集合中。空集的数值为零，因为所有位都是零。为了更好地理解其工作原理，请考虑 I/O 流格式化标志（在探索 39 中介绍）。

通常，你使用操纵器来设置和清除标志。例如，探索 17 介绍了 `skipws` 和 `noskipws` 操纵器。这些操纵器通过调用 `setf` 和 `unsetf` 成员函数来设置和清除 `std::ios_base::skipws` 标志。换句话说，以下语句：

`std::cin >> std::noskipws >> read >> std::skipws;`

完全等价于：

`std::cin.unsetf(std::ios_base::skipws);`

`std::cin >> read;`

`std::cin.setf(std::ios_base::skipws);`

其他格式化标志包括 `boolalpha`（在探索 12 中介绍）、`showbase`（探索 54）、`showpoint`（即使小数点本应被抑制也显示它）和 `showpos`（为正数显示加号）。请查阅 C++ 参考文档以了解其余格式化标志。

格式化标志的一种简单实现是将标志存储在一个 `int` 中，并为每个标志分配一个特定的位位置。以这种方式定义标志的一种常见方法是使用十六进制表示法，如清单 64-1 所示。用 `0x` 或 `0X` 编写十六进制整数字面量，后跟基数为 16 的值。字母 A 到 F（大写或小写）代表 10 到 15。（C++ 标准并未强制要求格式化标志的任何特定实现。你的库可能以不同的方式实现格式化标志。）

清单 64-1. 格式化标志的初始定义

`typedef int fmtflags;`

`fmtflags const showbase  = 0x01;`

`fmtflags const boolalpha = 0x02;`

`fmtflags const skipws    = 0x04;`

`fmtflags const showpoint = 0x08;`

`fmtflags const showpos   = 0x10;`

`// 其他标志以此类推……`

下一步是编写 `setf` 和 `unsetf` 函数。前者在 `flags_` 数据成员（属于 `std::ios_base` 类）中设置特定位，后者清除位。为了设置和清除位，C++ 提供了一些操作整数中单个位的运算符。它们统称为位运算符。

位运算符执行通常的算术提升和转换（探索 25）。然后，运算符对其参数中的连续位执行操作。`&` 运算符实现按位与；`|` 运算符实现按位或；`∼` 运算符是一元运算符，用于执行按位取反。图 64-1 说明了这些运算符的按位特性（以 `&` 为例）。

![A978-1-4302-6194-0_64_Fig1_HTML.jpg](img/A978-1-4302-6194-0_64_Fig1_HTML.jpg)

图 64-1.

`&`（按位与）运算符的工作原理 运算符滥用

你可能觉得奇怪（我确实觉得奇怪），C++ 使用相同的运算符来获取对象的地址和执行按位与运算。可用的字符数量有限。逻辑与运算符用于右值引用。星号则身兼两职，用于乘法和解引用指针或迭代器。区别在于运算符是一元（一个操作数）还是二元（两个操作数）。因此，这并不存在歧义，只是语法不常见。在本探索的后续部分，你将了解到 I/O 运算符是移位运算符的复用。但别担心，你最终会习惯的。

实现 `setf` 函数。该函数接受一个 `fmtflags` 参数，并在 `flags_` 数据成员中设置指定的标志。清单 64-2 展示了一个简单的解决方案。

清单 64-2. `setf` 成员函数的简单实现

`void setf(fmtflags f)`

`{`

`flags_ = flags_ | f;`

`}`



`unsetf` 函数稍微复杂一些。它必须清除标志位，这意味着将相应的位设置为零。换句话说，参数指定了一个位掩码，其中每个为 1 的位表示要清除（设置为 0）`flags_` 中的对应位。请编写 `unsetf` 函数。然后将你的解决方案与清单 64-3 进行比较。

**清单 64-3. `unsetf` 成员函数的一个简单实现**

`void unsetf(fmtflags f)`

`{`

`flags_ = flags_ & ∼f;`

`}`

回顾探索 46，各种赋值运算符将算术运算符与赋值结合在一起。位运算函数也存在赋值运算符，因此你可以更简洁地编写这些函数，如清单 64-4 所示。

**清单 64-4. 在标志函数中使用赋值运算符**

`void setf(fmtflags f)`

`{`

`flags_ |= f;`

`}`

`void unsetf(fmtflags f)`

`{`

`flags_ &= ∼f;`

`}`

回顾探索 56，`|` 运算符用于组合 I/O 模式标志。现在你知道这些标志是位，而 I/O 模式是一个位掩码。如果需要，你可以对 I/O 模式使用任何位运算符。

## 位掩码

并非所有标志都是单个位。例如，对齐标志可以是左对齐、右对齐或内部对齐。浮点样式可以是定点、科学计数法、十六进制浮点或通用格式。要表示三个或四个值，你需要两个位。对于这些情况，C++ 提供了 `setf` 函数的双参数形式。第一个参数指定要在字段内设置的位掩码，第二个参数指定要影响的位的掩码。

使用相同的位运算符，你可以将 `adjustfield` 定义为一个两位宽的位掩码，例如 `0x300`。如果两个位都清零，这可能意味着左对齐；设置一个位表示右对齐；另一个位可能表示“内部”对齐（在符号或十六进制值中的 `0x` 之后对齐）。这样还剩下一个可能的值（两个位都设置），但标准库只定义了三种不同的对齐值。

清单 64-5 展示了 `adjustfield` 和 `floatfield` 掩码及其相关值的一种可能实现。

**清单 64-5. 格式化字段的声明**

`fmtflags static constexpr adjustfield = 0x300;`

`fmtflags static constexpr left        = 0x000;`

`fmtflags static constexpr right       = 0x100;`

`fmtflags static constexpr internal    = 0x200;`

`fmtflags static constexpr floatfield  = 0xC00;`

`fmtflags static constexpr scientific  = 0x400;`

`fmtflags static constexpr fixed       = 0x800;`

`fmtflags static constexpr hexfloat    = 0xC00;`

`// general 没有名称；其值为零`

因此，要将对齐设置为右对齐，可以调用 `setf(right, adjustfield)`。请编写 `setf` 函数的双参数形式。然后将你的解决方案与清单 64-6 进行比较。

**清单 64-6. `setf` 函数的双参数形式**

`void setf(fmtflags flags_to_set, fmtflags field)`

`{`

   `flags_ &= ∼field;`

   `flags_ |= flags_to_set;`

`}`

以这种方式定义位域的一个困难在于，除非你花了很多时间处理十六进制值，否则数值可能难以阅读。另一种解决方案是对所有标志和字段使用更熟悉的整数，并通过将这些值移位到正确的位置，让计算机来完成繁重的工作。

## 移位位

清单 64-7 展示了定义格式化字段的另一种方法。它们表示与清单 64-1 中完全相同的值，但更容易校对。

**清单 64-7. 使用移位运算符定义格式化字段**

`int static constexpr boolalpha_pos = 0;`

`int static constexpr showbase_pos  = 1;`

`int static constexpr showpoint_pos = 2;`

`int static constexpr showpos_pos   = 3;`

`int static constexpr skipws_pos    = 4;`

`int static constexpr adjust_pos    = 5;`

`int static constexpr adjust_size   = 2;`

`int static constexpr float_pos     = 7;`

`int static constexpr float_size    = 2;`

`fmtflags static constexpr boolalpha   = 1 << boolalpha_pos;`

`fmtflags static constexpr showbase    = 1 << showbase_pos;`

`fmtflags static constexpr showpos     = 1 << showpos_pos;`

`fmtflags static constexpr showpoint   = 1 << showpoint_pos;`

`fmtflags static constexpr skipws      = 1 << showpoint_pos;`

`fmtflags static constexpr adjustfield = 3 << adjust_pos;`

`fmtflags static constexpr floatfield  = 3 << float_pos;`

`fmtflags static constexpr left     = 0 << adjust_pos;`

`fmtflags static constexpr right    = 1 << adjust_pos;`

`fmtflags static constexpr internal = 2 << adjust_pos;`

`fmtflags static constexpr fixed      = 1 << float_pos;`

`fmtflags static constexpr scientific = 2 << float_pos;`

`fmtflags static constexpr hexfloat   = 3 << float_pos;`

`<<` 运算符（看起来就像输出运算符）是左移运算符。它将左操作数（必须是整数）按右操作数（也是整数）指定的位数进行左移。空出的位用零填充。

`1 << 2  == 4`

`10 << 3 == 80`

虽然这种风格更冗长，但你可以清楚地看到这些位是用相邻的值定义的。你还可以轻松地看到多位掩码的大小。如果你需要添加一个新标志，可以在无需重新计算任何其他字段或标志的情况下完成。

C++ 的右移运算符是什么？________________。没错：`>>`，它也是输入运算符。

如果右操作数为负数，则会反转移位方向。也就是说，左移一个负数相当于右移一个正数，反之亦然。你可以对整数使用移位运算符，但不能对浮点数使用。右操作数不能大于左操作数的位数。（使用探索 25 中介绍的 `numeric_limits` 类模板来确定某个类型（如 `int`）的位数。）

C++ 标准库为 I/O 流类重载了移位运算符，以实现 I/O 运算符。因此，`>>` 和 `<<` 运算符最初是为整数移位而设计的，后来被用于 I/O。结果，运算符优先级对于 I/O 来说并不完全合适。特别是，移位运算符的优先级高于位运算符，因为这对于位操作来说最有意义。因此，例如，如果你想打印位运算的结果，必须将表达式括在括号中。

`std::cout << "5 & 3 = " << (5 & 3) << '\n';`

使用右移运算符时需要注意一点：填充的位的值是实现定义的。这在处理负数时尤其成问题。值 `-1 >> 1` 在某些实现上可能是正数，而在其他实现上可能是负数。幸运的是，C++ 有一种方法可以避免这种不确定性，下一节将对此进行解释。



## 使用无符号类型进行安全移位

每个基本整数类型都有一个对应的类型，你可以使用 `unsigned` 关键字来声明。这些类型被称为无符号类型，这并不令人意外。普通（或有符号）整数类型与其无符号版本之间的一个关键区别在于，无符号类型在右移时总是移入零。因此，在实现位掩码时，无符号类型比有符号类型更可取。

`typedef unsigned int fmtflags;`

编写一个程序，确定你的 C++ 环境如何对负值进行右移。并将其与无符号值的移位进行比较。你的程序看起来肯定与我的不同，我的程序如清单 64-8 所示，但你应该能够识别出关键的相似之处。

**清单 64-8：探索负数和无符号值的移位方式**

`#include <iostream>`

`#include <string>`

`template<class T>`

`void print(std::string const& label, T value)`

`{`

   `std::cout << label << " = ";`

   `std::cout << std::dec << value << " = ";`

   `std::cout.width(8);`

   `std::cout.fill('0');`

   `std::cout << std::hex << std::internal << std::showbase << value << '\n';`

`}`

`int main()`

`{`

   `int i{∼0}; // 所有位都设为 1；在大多数系统上，∼0 == -1`

   `unsigned int u{∼0u}; // 所有位都设为 1`

   `print("int >> 15", i >> 15);`

   `print("unsigned >> 15", u >> 15);`

`}`

在我的 Linux x86 系统上，我看到以下输出：

`int >> 15 = -1 = 0xffffffff`

`unsigned >> 15 = 131071 = 0x01ffff`

这意味着右移有符号值会用符号位的副本填充空出的位（这个过程称为符号扩展），而右移无符号值则通过移入零位来正确工作。

### 有符号类型与无符号类型

普通的 `int` 类型是 `signed int` 的简写。也就是说，`int` 类型有两种符号形式：`signed int` 和 `unsigned int`，默认是 `signed int`。类似地，`short int` 等同于 `signed short int`，`long int` 等同于 `signed long int`。因此，你没有任何理由在整数类型中使用 `signed` 关键字。

然而，和许多规则一样，这条规则也有一个例外：`signed char`。`char` 类型有三种形式，而不是两种：`char`、`signed char` 和 `unsigned char`。这三种类型占用相同的空间（一个字节）。普通的 `char` 类型与 `signed char` 或 `unsigned char` 具有相同的表示形式，但它仍然是一个独立的类型。具体选择由编译器决定；请查阅你的编译器文档，了解在你的实现中 `char` 的等效类型。因此，`signed` 关键字对于 `signed char` 类型是有用的；`signed char` 最常见的用途是在需要节省内存时表示一个微小的有符号整数。使用普通的 `char` 处理文本，使用 `signed char` 处理微小的有符号整数，使用 `unsigned char` 处理微小的位掩码。

不幸的是，I/O 流类将 `signed char` 和 `unsigned char` 视为文本，而不是微小的整数或位掩码。因此，读写微小的整数比应有的方式更困难，如下所示：

`signed char real_value{-42};`

`std::cout << static_cast<int>(real_value) << '\n';`

`int tmp{};`

`std::cin >> tmp;`

`if (tmp >= std::numeric_limits<signed char>::min() and`

    `tmp <= std::numeric_limits<signed char>::max())`

`{`

  `real_value = static_cast<signed char>(tmp);`

  `// 对 real_value 进行一些操作`

`}`

`else // 处理错误`

### 无符号字面量

如果一个整数字面量无法放入 `signed int`，编译器会尝试将其放入 `unsigned int`。如果成功，该字面量的类型就是 `unsigned int`。如果该值对于 `unsigned int` 来说太大，编译器会依次尝试 `long`、`unsigned long`、`long long`，最后是 `unsigned long long`，如果都不行，则放弃并发出错误消息。

你可以使用 `u` 或 `U` 后缀强制一个整数为无符号类型。对于 `unsigned long` 字面量，`U` 和 `L` 后缀可以以任意顺序出现。对于 `unsigned long long`，使用 `ULL`。（请记住，C++ 允许小写的 `l`，但我建议使用大写的 `L`，以避免与数字 1 混淆。）

`1234u`

`4321UL`

`0xFFFFLu`

这种灵活性带来的一个后果是，你无法总是知道一个整数字面量的类型。例如，在 64 位系统上，`0xFFFFFFFF` 的类型可能是 `int`。在某些 32 位系统上，类型可能是 `unsigned int`，而在其他系统上，则可能是 `unsigned long`。关键在于，要确保你编写的代码能够正确工作，无论整数字面量的具体类型是什么，这并不难。例如，本书中的所有程序和代码片段都能在任何 C++ 编译器上工作，无论 `int` 的大小如何。



### 类型转换

有符号类型与其对应的无符号类型总是占用相同大小的空间。你可以使用 `static_cast`（探索 25）进行相互转换，也可以让编译器隐式执行转换，但如果不小心，这可能会带来意外结果。请考虑清单 64-9 中的示例。

**清单 64-9. 混合有符号与无符号整数**

`void show(unsigned u)`

`{`

`std::cout << u << '\n';`

`}`

`int main()`

`{`

`int i{-1};`

`std::cout << i << '\n';`

`show(i);`

`}`

在我的系统上，这会产生以下输出：

`-1`

`4294967295`

如果在表达式中混合使用有符号和无符号值（通常是个坏主意），编译器会将有符号值转换为无符号值，这往往会导致更多意外。这种意外经常出现在比较操作中。大多数编译器至少会就此问题发出警告。

**清单 64-10. 神秘程序**

`#include <algorithm>`

`#include <iostream>`

`#include <iterator>`

`#include <vector>`

`template<class T>`

`void append(std::vector<T>& data, const T& value, int max_size)`

`{`

`if (data.size() < max_size - 1)`

`data.push_back(value);`

`}`

`int main()`

`{`

`std::vector<int> data{};`

`append(data, 10, 3);`

`append(data, 20, 2);`

`append(data, 30, 1);`

`append(data, 40, 0);`

`append(data, 50, 0);`

`std::copy(data.begin(), data.end(),`

`std::ostream_iterator<int>(std::cout, " "));`

`std::cout << '\n';`

`}`

在运行程序之前，请预测清单 64-10 会打印什么。

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

尝试运行它。你的预测正确吗？________________ 解释程序的功能。

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

程序成功将 10 追加到 `data` 中，因为向量大小为零，小于 2。然而，对 `append` 的下一次调用没有执行任何操作，因为向量大小为 1，而 `max_size - 1` 也是 1。下一次调用因类似原因失败。那么，为什么再下一次调用成功将 40 追加到 `data` 中呢？因为 `max_size` 为 0，你可能认为比较会针对 -1 进行，但 -1 是有符号数，而 `data.size()` 是无符号数。因此，编译器将 -1 转换为无符号数，这是一种由实现定义的转换。在典型的工作站上，-1 会被转换为最大的无符号整数，因此测试条件成立。

这个故事的首要教训是避免在表达式中混合使用有符号和无符号值。当你混合使用有符号和无符号值时，编译器可能会通过发出警告来帮助你。无符号值的一个常见来源是标准库中的 `size()` 成员函数，它们都返回无符号结果。你可以通过使用标准的大小类型别名（如 `std::size_t`，定义在 `<cstdlib>` 和 `<cstddef>` 中，是一种由实现定义的无符号整数类型）来减少意外发生的可能性。标准容器都定义了一个成员类型 `size_type`，用于表示该容器的大小及类似值。当你确定需要存储大小、索引或计数时，请为变量使用这些类型别名。

“这很简单！”你可能会说。“只需将 `max_size` 的声明改为 `std::vector<T>::size_type`，问题就解决了！”也许你可以通过坚持使用标准成员类型别名（如 `size_type` 和 `difference_type`，探索 43）来避免这类问题。请看一下清单 64-11，看看你的想法。

**清单 64-11. 另一个神秘程序**

`#include <algorithm>`

`#include <iostream>`

`#include <iterator>`

`#include <vector>`

`/** 返回范围内某个值的索引。`

`* 在范围 [<tt>first</tt>, <tt>last</tt>) 中查找 @p value 的第一次出现，`

`* 并返回从零开始的索引，如果未找到 @p value 则返回 -1。`

`* @param first 要搜索范围的起始位置`

`* @param last 要搜索范围的结束位置（不包含）`



`* @param value 要搜索的值`

`* @return [0, size)，其中 size == last-first，否则返回 -1`

`*/`

`template<class InputIter>`

`typename std::iterator_traits<InputIter>::difference_type`

`index_of(InputIter first, InputIter last,`

`typename std::iterator_traits<InputIter>::value_type const& value)`

`{`

`InputIter iter{std::find(first, last, value)};`

`if (iter == last)`

`return -1;`

`else`

`return std::distance(first, iter);`

`}`

`/** 判断容器中某个值首次出现的位置是否在容器的最后一个位置。`

`* @param container 任意标准容器`

`* @param value 要搜索的值。`

`* @return 如果 @p value 位于最后一个位置，则返回 true，`

`*         如果未找到 @p value 或位于其他任何位置，则返回 false。`

`*/`

`template<class T>`

`bool is_last(T const& container, typename T::value_type const& value)`

`{`

`return index_of(container.begin(), container.end(), value) ==`

`container.size() - 1;`

`}`

`int main()`

`{`

`std::vector<int> data{};`

`if (is_last(data, 10))`

`std::cout << "10 是 data 中的最后一个元素\n";`

`}`

在运行清单 64-11 中的程序之前，预测输出结果。

*   _____________________________________________________________

尝试运行。实际得到的结果是什么？

*   _____________________________________________________________

我得到了“10 是 data 中的最后一个元素”，尽管 data 显然是空的。你能发现我犯的概念性错误吗？在标准容器中，`difference_type` 类型定义始终是有符号整数类型。因此，`index_of()` 始终返回有符号值。我错误地认为有符号值 -1 总是小于任何无符号值，因为无符号值始终为 0 或更大。因此，`is_last()` 不必将空容器作为特殊情况来检查。

我没有考虑到的是，当 C++ 表达式混合了有符号和无符号值时，编译器会将有符号值转换为无符号值。因此，`index_of` 返回的有符号结果会变成无符号值，而 -1 会变成最大的可能无符号值（在典型的二进制补码系统上，例如大多数台式计算机）。如果容器为空，`size()` 为零，而 `size() - 1`（编译器将其解释为 `size() - 1u`）也是最大的可能无符号整数。

如果你幸运的话，你的编译器会发出关于比较有符号和无符号值的警告。这提示你出了问题。修复该程序。将你的解决方案与清单 64-12 进行比较。

清单 64-12. 修复第二个神秘程序

`#include <algorithm>`

`#include <iostream>`

`#include <iterator>`

`#include <vector>`

`/** 返回范围内某个值的索引。`

`* 在范围 [<tt>first</tt>, <tt>last</tt>) 中查找 @p value 的首次出现位置，`

`* 并返回从零开始的索引，如果未找到 @p value 则返回 -1。`

`* @param first 要搜索范围的起始位置`

`* @param last 要搜索范围的结束位置（不包含）`

`* @param value 要搜索的值`

`* @return [0, size)，其中 size == last-first，否则返回 -1`

`*/`

`template<class InputIter>`

`typename std::iterator_traits<InputIter>::difference_type`

`index_of(InputIter first, InputIter last,`

`typename std::iterator_traits<InputIter>::value_type const& value)`

`{`

`InputIter iter{std::find(first, last, value)};`

`if (iter == last)`

`return -1;`

`else`

`return std::distance(first, iter);`

`}`

`/** 判断容器中某个值首次出现的位置是否在容器的最后一个位置。`

`* @param container 任意标准容器`

`* @param value 要搜索的值。`

`* @return 如果 @p value 位于最后一个位置，则返回 true，`

`*    如果未找到 @p value 或位于其他任何位置，则返回 false。`

`*/`

`template<class T>`

`bool is_last(T const& container, typename T::value_type const& value)`

`{`

`typename T::difference_type`

`pos(index_of(container.begin(), container.end(), value));`

`auto last_index(static_cast<typename T::difference_type>(container.size() - 1));`

`return pos != -1 and pos == last_index;`

`}`

`int main()`

`{`

`std::vector<int> data{};`

`if (is_last(data, 10))`

`std::cout << "10 是 data 中的最后一个元素\n";`

`}`

这个故事的第二个教训是，如果非必要，不要使用无符号类型。大多数情况下，有符号类型同样适用。仅仅因为某个类型的合法值范围恰好是非负的，并不是使用无符号类型的理由。这样做只会使任何必须与无符号类型协作的代码变得复杂。

提示

使用标准库时，请利用它提供的类型定义和成员类型定义。当你能够控制类型时，对所有数值类型（包括大小）使用有符号类型，并将无符号类型保留给位掩码使用。并且，每次编写将无符号类型与其他整数一起使用的表达式时，都要非常非常小心。

## 溢出

到目前为止，我一直让你忽略算术溢出。这是因为这是一个棘手的话题。严格来说，如果涉及有符号整数或浮点数的表达式发生溢出，结果是未定义的。实际上，典型的桌面系统会进行整数溢出回绕（因此两个正数相加可能产生负数结果）。浮点数溢出可能产生无穷大，或者程序可能终止。

如果必须防止溢出，你应该在计算表达式之前检查值，以确保表达式不会溢出。使用 `std::numeric_limits<>` 检查该类型的 `min()` 和 `max()` 值。

如果你显式地将一个有符号值转换为某个类型，导致该值溢出目标类型，结果不会那么严重。与未定义行为不同，结果由实现定义。大多数实现只是丢弃多余的位。因此，为了最大程度的安全性和可移植性，你应该检查溢出。使用 `numeric_limits`（探索 25）来了解某个类型的最大值或最小值。

无符号整数则不同。标准明确允许无符号算术溢出。结果是丢弃任何额外的高位。从数学上讲，这意味着无符号算术是模 2^n 的，其中 n 是无符号类型的位数。如果你必须执行已知可能溢出的算术，并且希望值回绕而不报告错误，请使用 `static_cast` 转换为相应的无符号类型，执行算术运算，然后再用 `static_cast` 转换回原始类型。`static_cast` 对性能没有影响，但它们清楚地告诉编译器和人类正在发生什么。



## 位域简介

位域是一种在类中将整数划分为单个位或相邻位掩码的方法。使用无符号整数类型或 `bool` 声明位域，后跟字段名、冒号和字段的位数。清单 64-13 展示了如何使用位域存储 I/O 格式化标志。

清单 64-13. 使用位域声明格式化标志

`struct fmtflags`

`{`

   `bool skipws_f :         1;`

   `bool boolalpha_f:       1;`

   `bool showpoint_f:       1;`

   `bool showbase_f:        1;`

   `bool showpos_f:         1;`

   `unsigned adjustfield_f: 2;`

   `unsigned floatfield_f:  2;`

   `static unsigned constexpr left     = 0;`

   `static unsigned constexpr right    = 1;`

   `static unsigned constexpr internal = 2;`

   `static unsigned constexpr fixed      = 1;`

   `static unsigned constexpr scientific = 2;`

   `static unsigned constexpr hexfloat   = 3;`

`};`

使用位域成员的方式与使用任何其他数据成员相同。例如，要设置 `skipws` 标志，请使用

`flags.skipws_f = true;`

要清除该标志，请使用以下代码：

`flags.skipws_f = false;`

要选择科学计数法，请尝试以下代码行：

`flags.floatfield_f = fmtflags::scientific;`

如您所见，使用位域的代码比使用移位和按位运算符的等效代码更易于读写。这就是位域受欢迎的原因。另一方面，编写诸如 `setf` 和 `unsetf` 之类的函数则比较困难。一次获取或设置多个不相邻的位也很困难。这就是您的库可能不使用位域来实现 I/O 格式化标志的原因。

另一个限制是您不能获取位域的地址（使用 `&` 运算符），因为在 C++ 内存模型中，单个位不能直接寻址。

尽管如此，位域提供的清晰性使其在选择实现方案时位居榜首。有时，其他因素会将其排除在外，但您应始终优先考虑位域。使用位域，您无需担心按位运算符、移位运算符、混淆的运算符优先级等问题。

## 可移植性

C++ 标准将几个细节留给每个实现自行决定。特别是，字段中位的顺序由实现决定。位域不能跨越字边界，而字的定义也由实现决定。流行的台式机和工作站计算机通常使用 32 位或 64 位，但不能保证字与 `int` 的大小相同。大小为零的未命名位域告诉编译器插入填充位，以便后续声明在字边界上对齐。

`class demo {`

  `unsigned bit0 : 1;`

  `unsigned bit1 : 1;`

  `unsigned bit2 : 3;`

  `unsigned      : 0;`

  `unsigned word1: 2;`

`};`

`demo` 对象的大小取决于实现。`bit0` 是 `demo` 实际实现中的最低有效位还是最高有效位，也因系统而异。`bit2` 和 `word1` 之间的填充位数也取决于实现。

大多数代码不需要知道内存中位的布局。另一方面，如果您正在编写解释硬件控制寄存器中位的代码，则必须知道位的顺序、填充位的确切性质等。但您可能并不期望编写高度可移植的代码。在最常见的情况下，当您试图表示一组紧凑的单个集合成员或小的位掩码时，位域非常出色。它们易于编写和阅读。然而，它们仅限于单个字，通常是 32 位。对于更大的位域，您必须使用一个类，例如 `std::bitset`。

## bitset 类模板

有时您需要存储比整数能容纳的更多的位。在这种情况下，您可以使用 `std::bitset` 类模板，它实现了任意大小的固定大小位串。

`std::bitset` 类模板接受一个模板参数：集合中的位数。像使用任何其他值一样使用 `bitset` 对象。它支持所有按位和移位运算符，外加一些成员函数以提供更多便利。`bitset` 可以执行的另一个巧妙技巧是下标运算符，它允许您将集合中的各个位作为离散对象访问。最右边（最低有效）位的索引为零。从 `unsigned long`（用于设置 bitset 的最低有效位，将剩余位初始化为零）或由 `'0'` 和 `'1'` 字符组成的字符串构造一个 `bitset`，如清单 64-14 所示。

清单 64-14. 使用 `std::bitset` 的示例

`#include <bitset>`

`#include <cstdlib>`

`#include <iostream>`

`#include <string>`

`/** 在 bitset 中查找第一个为 1 的位，从最高有效位开始。`

`* @param bitset 要检查的 bitset`

`* @return 范围 [0, bitset.size()-1) 内的值，如果 bitset.none() 为 true，则返回`

`*    size_t(-1)。`

`*/`

`template<std::size_t N>`

`std::size_t first(std::bitset<N> const& bitset)`

`{`

`for (std::size_t i{bitset.size()}; i-- != 0;)`

`if (bitset.test(i))`

`return i;`

`return std::size_t(-1);`

`}`

`int main()`

`{`

`std::bitset<50> lots_o_bits{std::string{"1011011101111011111011111101111111"}};`

`std::cout << "bitset: " << lots_o_bits << '\n';`

`std::cout << "first 1 bit: " << first(lots_o_bits) << '\n';`

`std::cout << "count of 1 bits: " << lots_o_bits.count() << '\n';`

`lots_o_bits[first(lots_o_bits)] = false;`

`std::cout << "new first 1 bit: " << first(lots_o_bits) << '\n';`

`lots_o_bits.flip();`

`std::cout << "bitset: " << lots_o_bits << '\n';`

`std::cout << "first 1 bit: " << first(lots_o_bits) << '\n';`

`}`

在探索 25 中，我介绍了 `static_cast<>` 作为将一种整数转换为另一种类型的方法。清单 64-14 演示了另一种转换整数类型的方法，即使用构造函数和初始化器语法：`std::size_t(-1)` 或 `std::size{-1}`。对于简单的类型转换，此语法通常比 `static_cast<>` 更易读。我建议仅在转换字面量时使用此语法；对于更复杂的表达式，请使用 `static_cast<>`。

与使用位域不同，`bitset` 的大部分行为是完全可移植的。因此，在运行清单 64-14 中的程序时，每个实现都会给出相同的结果。以下输出显示了这些结果：

`bitset: 00000000000000001011011101111011111011111101111111`

`first 1 bit: 33`

`count of 1 bits: 28`

`new first 1 bit: 31`

`bitset: 11111111111111111100100010000100000100000010000000`

`first 1 bit: 49`

编写一个函数模板 `find_pair`，它接受两个参数：要搜索的 `bitset` 和一个要比较的 `bool` 值。该函数搜索第一对与第二个参数相等的相邻位，并返回该对中最高有效位的索引。如果找不到匹配的位对，该函数应返回什么？同时编写一个简单的测试程序。

将您的解决方案与我的解决方案进行比较，我的解决方案在清单 64-15 中给出。

清单 64-15. `find_pair` 函数和测试程序

`#include <bitset>`

`#include <cassert>`

`#include <cstdlib>`

`#include <iostream>`

`template<std::size_t N>`

`std::size_t find_pair(std::bitset<N> const& bitset, bool value)`

`{`

`if (bitset.size() >= 2)`

`for (std::size_t i{bitset.size()}; i-- != 1; )`

`if (bitset[i] == value and bitset[i-1] == value)`

`return i;`

`return std::size_t(-1);`

`}`

`int main()`

`{`

`std::size_t const not_found{∼0u};`

`std::bitset<0> bs0{};`

`std::bitset<1> bs1{};`

`std::bitset<2> bs2{};`

`std::bitset<3> bs3{};`

`std::bitset<100> bs100{};`

`assert(find_pair(bs0, false) == not_found);`

`assert(find_pair(bs0, true) == not_found);`

`assert(find_pair(bs1, false) == not_found);`

`assert(find_pair(bs1, true) == not_found);`

`assert(find_pair(bs2, false) == 1);`



`assert(find_pair(bs2, true) == not_found);`

`bs2[0] = true;`

`assert(find_pair(bs2, false) == not_found);`

`assert(find_pair(bs2, true) == not_found);`

`bs2.flip();`

`assert(find_pair(bs2, false) == not_found);`

`assert(find_pair(bs2, true) == not_found);`

`bs2[0] = true;`

`assert(find_pair(bs2, false) == not_found);`

`assert(find_pair(bs2, true) == 1);`

`assert(find_pair(bs3, false) == 2);`

`assert(find_pair(bs3, true) == not_found);`

`bs3[2].flip();`

`assert(find_pair(bs3, false) == 1);`

`assert(find_pair(bs3, true) == not_found);`

`bs3[1].flip();`

`assert(find_pair(bs3, false) == not_found);`

`assert(find_pair(bs3, true) == 2);`

`assert(find_pair(bs100, false) == 99);`

`assert(find_pair(bs100, true) == not_found);`

`bs100[50] = true;`

`assert(find_pair(bs100, true) == not_found);`

`bs100[51] = true;`

`assert(find_pair(bs100, true) == 51);`

`}`

虽然 bitset 并不常用，但当你需要它时，它会非常有用。下一节探索将介绍一个比 bitset 更常用的语言特性：枚举。

