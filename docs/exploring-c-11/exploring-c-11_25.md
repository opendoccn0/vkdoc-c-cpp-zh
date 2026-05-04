# 25. 大数字与小数字

摘要

重载的另一个常见用途是编写能够同样良好地处理大整数、小整数以及普通整数的函数。C++ 有五种不同的整数类型，大小范围从 8 位到 64 位甚至更大，中间还有几种不同的大小选择。本次探索将详细探讨这些内容。

重载的另一个常见用途是编写能够同样良好地处理大整数、小整数以及普通整数的函数。C++ 有五种不同的整数类型，大小范围从 8 位到 64 位甚至更大，中间还有几种不同的大小选择。本次探索将详细探讨这些内容。

## 长与短

`int` 的大小是主机平台上整数的自然大小。对于你的台式计算机来说，这可能意味着 32 位或 64 位。不久之前，它还意味着 16 位或 32 位。我也用过具有 36 位和 60 位整数的计算机。在台式计算机和工作站领域，32 位和 64 位处理器主导着当今的计算格局，但不要忘记专用设备，例如数字信号处理器（DSP）和其他嵌入式芯片，在这些设备中，16 位架构仍然很常见。保持标准灵活性的目的是确保你的代码获得最佳性能。C++ 标准保证，一个 `int` 至少可以表示 –32,767 到 32,767（含）范围内的任何数字。

尽管你的台式计算机很可能使用二进制补码表示整数，但 C++ 并未强制要求这种格式，只要求表示形式是二进制的。换句话说，你应该将整数视为一个数字，而不是一个位模式。（如果你需要在位级别工作，请等待探索 64。）

要发现整数中的位数，请使用 `std::numeric_limits`，就像你在清单 2-3 中所做的那样。尝试运行相同的程序，但将 `bool` 替换为 `int`。你得到的输出是什么？________________

最有可能的是，你得到了 31，尽管有些人可能看到了 15 或 63。原因是 `digits` 不计算符号位。无论你的计算机使用何种整数表示形式，其中一位必须指示该数字是负数还是正数。因此，对于表示有符号量的类型（例如 `int`），你必须将 `digits` 加一；而对于没有符号位的类型（例如 `bool`），则直接使用 `digits` 而无需进一步修改。幸运的是，`std::numeric_limits` 提供了 `is_signed`，对于有符号类型它为 `true`，对于没有符号位的类型它为 `false`。重写清单 2-3，使用 `is_signed` 来确定是否将 `digits` 加一，并打印每个 `int` 和每个 `bool` 的位数。

检查你的答案。它们正确吗？________________ 将你的程序与清单 25-1 进行比较。

清单 25-1. 发现整数中的位数

`#include <iostream>`

`#include <limits>`

`int main()`

`{`

  `std::cout << "bits per int = ";`

  `if (std::numeric_limits<int>::is_signed)`

    `std::cout << std::numeric_limits<int>::digits + 1 << '\n';`

  `else`

    `std::cout << std::numeric_limits<int>::digits << '\n';`

  `std::cout << "bits per bool = ";`

  `if (std::numeric_limits<bool>::is_signed)`

    `std::cout << std::numeric_limits<bool>::digits + 1 << '\n';`

  `else`

    `std::cout << std::numeric_limits<bool>::digits << '\n';`

`}`



### 长整型

有时，你需要比 `int` 能处理的更多的位数。在这种情况下，在定义中添加 `long` 即可得到一个长整型。

`long int lots_o_bits{2147483647};`

你甚至可以省略 `int`，如下所示：

`long lots_o_bits{2147483647};`

标准保证 `long int` 能够处理 –2,147,483,647 到 2,147,483,647 范围内的数字，但具体实现可以选择更大的尺寸。C++ 并不保证 `long int` 一定比普通的 `int` 更长。在某些平台上，`int` 可能是 32 位，而 `long` 可能是 64 位。当我第一次在家使用 PC 时，`int` 是 16 位，`long` 是 32 位。有时，我使用的系统中 `int` 和 `long` 都是 32 位。我写这本书的机器上，`int` 是 32 位，`long` 是 64 位。

`long long int` 类型可以更大，其范围至少为 –9,223,372,036,854,775,807 到 9,223,372,036,854,775,807。如果你愿意，可以省略 `int`，程序员们也经常这样做。

如果你想存储尽可能大的数字，并且愿意承受较小的性能损失（在某些系统上，或者在其他系统上承受较大的损失），请使用 `long long`。如果你必须确保可移植性，并且需要表示超出 ±32,767 范围（这是 C++ 对 `int` 类型的所有保证）的数字，请使用 `long`。

### 短整型

有时，你不需要 `int` 的全部范围，而减少内存消耗更为重要。在这种情况下，请使用 `short int`，或仅使用 `short`，其保证范围至少为 –32,767 到 32,767（含）。这与 `int` 的保证范围相同，但实现通常选择使 `int` 大于最小值，并将 `short` 保持在此 16 位范围内。但你不能假设 `int` 总是大于 `short`。两者的大小可能完全相同。

与 `long` 一样，你可以将类型定义为 `short int` 或 `short`。

`short int answer{42};`

`short zero{0};`

修改清单 25-1，使其也打印 `long` 和 `short` 的位数。在你的系统上，`long` 有多少位？______________ `short` 有多少位？________________ `long long` 呢？___________

当我运行清单 25-2 中的程序时，我得到 `short` 是 16 位，`int` 是 32 位，`long` 和 `long long` 是 64 位。在我网络中的另一台计算机上，我得到 `short` 是 16 位，`int` 和 `long` 是 32 位，`long long` 是 64 位。

清单 25-2. 揭示短整型和长整型的位数

`#include <iostream>`

`#include <limits>`

`int main()`

`{`

  `std::cout << "bits per int = ";`

  `if (std::numeric_limits<int>::is_signed)`

    `std::cout << std::numeric_limits<int>::digits + 1 << '\n';`

  `else`

    `std::cout << std::numeric_limits<int>::digits << '\n';`

  `std::cout << "bits per bool = ";`

  `if (std::numeric_limits<bool>::is_signed)`

    `std::cout << std::numeric_limits<bool>::digits + 1 << '\n';`

  `else`

    `std::cout << std::numeric_limits<bool>::digits << '\n';`

  `std::cout << "bits per short int = ";`

  `if (std::numeric_limits<short>::is_signed)`

    `std::cout << std::numeric_limits<short>::digits + 1 << '\n';`

  `else`

    `std::cout << std::numeric_limits<short>::digits << '\n';`

  `std::cout << "bits per long int = ";`

  `if (std::numeric_limits<long>::is_signed)`

    `std::cout << std::numeric_limits<long>::digits + 1 << '\n';`

  `else`

    `std::cout << std::numeric_limits<long>::digits << '\n';`

  `std::cout << "bits per long long int = ";`

  `if (std::numeric_limits<long long>::is_signed)`

    `std::cout << std::numeric_limits<long long>::digits + 1 << '\n';`

  `else`

    `std::cout << std::numeric_limits<long long>::digits << '\n';`

`}`

## 整数字面量

当你编写一个整数字面量（即整数常量）时，其类型取决于它的值。如果该值适合 `int`，则类型为 `int`；否则，类型为 `long` 或 `long long`。你可以通过在数字后添加 `l` 或 `L`（小写或大写的字母 L）来强制字面量具有 `long` 类型。（奇怪的是，C++ 没有提供输入 `short` 字面量的方法。）我总是使用大写 `L`，因为小写 `l` 看起来太像数字 `1`。编译器总能区分它们，但对我来说，每年区分 `1` 和 `l` 都变得更困难一些。对于 `long long`，请使用两个连续的 L。

设计一种方法，让程序为 `int` 字面量打印 `int=`，后跟该值；为 `long` 字面量打印 `long=`，后跟该值；为 `long long` 字面量打印 `long long=`，后跟该值。（提示：上一个探索的主题是什么？）编写一个程序来演示你的想法，并用一些字面量进行测试。如果可能，在 `int` 和 `long` 使用不同大小的平台上运行该程序。将你的程序与清单 25-3 中的程序进行比较。

清单 25-3. 使用重载来区分整数字面量的类型

`#include <iostream>`

`#include <locale>`

`void print(int value)`

`{`

  `std::cout << "int=" << value << '\n';`

`}`

`void print(long value)`

`{`

  `std::cout << "long=" << value << '\n';`

`}`

`void print(long long value)`

`{`

  `std::cout << "long long=" << value << '\n';`

`}`

`int main()`

`{`

  `std::cout.imbue(std::locale{""});`

  `print(0);`

  `print(0L);`

  `print(32768);`

  `print(-32768);`

  `print(2147483647);`

  `print(-2147483647);`

  `print(2147483648);`

  `print(9223372036854775807);`

  `print(-9223372036854775807);`

`}`

你的编译器实际选择的类型会有所不同。你的编译器甚至可能处理更大的整数字面量。C++ 标准为每种整数类型设定了一些保证范围，因此清单 25-3 中的所有值都可以在符合 C++ 11 标准的编译器上工作。如果你坚持使用保证范围，你的程序将可以在任何地方编译和运行；超出范围，你就要承担风险。库编写者必须特别小心。你永远不知道什么时候某个在小型嵌入式处理器上工作的人可能会喜欢你的代码并想使用它。

## 字节大小的整数

C++ 提供的最小整数类型是 `signed char`。这个类型名称看起来类似于字符类型 `char`，但该类型的行为不同。它通常表现得像一个整数。根据定义，`signed char` 的大小是 1 字节，这是你的 C++ 编译器支持的任何类型的最小尺寸。`signed char` 的保证范围是 –127 到 127。

尽管名称如此，但你应该尽量不要将 `signed char` 视为一种变异的字符类型；相反，应将其视为拼写错误的整数类型。许多程序都有类似于以下的 `typedef`

`typedef signed char byte;`

以便让你更容易地将此类型视为字节大小的整数类型。

没有简单的方法来编写 `signed char` 字面量，就像没有简单的方法来编写 `short` 字面量一样。字符字面量的类型是 `char`，而不是 `signed char`。此外，某些字符可能超出 `signed char` 的范围。

尽管编译器尽力帮助你记住 `signed char` 不是 `char`，但标准库在这方面帮助不大。I/O 流类型将 `signed char` 值视为字符。不知何故，你必须通知流你想要打印一个整数，而不是一个字符。你还需要一个解决方案来创建 `signed char`（和 `short`）字面量。幸运的是，同一个解决方案可以让你使用 `signed char` 常量并打印 `signed char` 数字：类型转换。



## 类型转换

虽然你不能直接编写 `short` 或任意 `signed char` 的字面量，但你可以编写一个类型为 `short` 或 `signed char` 且取任意合适值的常量表达式。技巧是使用一个普通的 `int`，并告诉编译器你确切需要的类型。

`static_cast<signed char>(-1)`

`static_cast<short int>(42)`

该表达式不必是字面量，如下所示：

`int x{42};`

`static_cast<short>(x);`

`static_cast` 表达式被称为类型转换。运算符 `static_cast` 是一个保留关键字。它将表达式从一种类型转换为另一种类型。其名称中的“static”意味着该类型在编译时是静态的，即固定的。

你可以将任何整数类型转换为任何其他整数类型。如果该值超出目标类型的范围，结果将是垃圾值。例如，高位可能会被丢弃。因此，在使用 `static_cast` 时务必小心。一定要确保你没有丢弃重要信息。

如果你将一个数字转换为 `bool`，如果数字为零，结果为 `false`；如果数字不为零，结果为 `true`（就像将整数用作条件时发生的转换一样）。

重写清单 25-3，为 `short` 和 `signed char` 值也重载 `print` 函数。使用类型转换将各种值强制转换为不同类型，并确保结果符合你的预期。查看清单 25-4 以了解一种可能的解决方案。

清单 25-4. 使用类型转换

`#include <iostream>`

`#include <locale>`

`typedef signed char byte;`

`void print(byte value)`

`{`

  `// << 运算符将 signed char 视为一种变异的 char，并尝试`

  `// 打印一个字符。为了将值作为整数打印，你必须`

  `// 将其转换为整数类型。`

  `std::cout << "byte=" << static_cast<int>(value) << '\n';`

`}`

`void print(short value)`

`{`

  `std::cout << "short=" << value << '\n';`

`}`

`void print(int value)`

`{`

  `std::cout << "int=" << value << '\n';`

`}`

`void print(long value)`

`{`

  `std::cout << "long=" << value << '\n';`

`}`

`void print(long long value)`

`{`

  `std::cout << "long long=" << value << '\n';`

`}`

`int main()`

`{`

  `std::cout.imbue(std::locale{""});`

  `print(0);`

  `print(0L);`

  `print(static_cast<short>(0));`

  `print(static_cast<byte>(0));`

  `print(static_cast<byte>(255));`

  `print(static_cast<short>(65535));`

`print(32768);`

  `print(32768L);`

  `print(-32768);`

  `print(2147483647);`

  `print(-2147483647);`

  `print(2147483648);`

  `print(9223372036854775807);`

  `print(-9223372036854775807);`

`}`

当我运行清单 25-4 时，对于 `static_cast<short>(65535)` 和 `static_cast<byte>(255)`，我得到的结果是 `-1`。这是因为这些值超出了目标类型的范围。得到的结果纯属巧合。在这种情况下，它与我特定编译器和平台恰好使用的位模式有关。不同的环境会产生不同的值。

## 创建你自己的字面量

虽然 C++ 没有提供内置的方式来创建 `short` 字面量，但你可以定义自己的字面量后缀。就像 `42L` 具有类型 `long` 一样，你可以发明一个后缀，比如 `_S`，来表示 `short`，这样 `42_S` 就是一个类型为 `short` 的编译时常量。清单 25-5 展示了如何定义你自己的字面量后缀。

清单 25-5. 用户自定义字面量

`#include <iostream>`

`short operator "" _S(unsigned long long value)`

`{`

    `return static_cast<short>(value);`

`}`

`void print(short s)`

`{`

   `std::cout << "short=" << s << '\n';`

`}`

`void print(int i)`

`{`

   `std::cout << "int=" << i << '\n';`

`}`

`int main()`

`{`

   `print(42);`

   `print(42_S);`

`}`

当用户定义字面量时，它被称为用户自定义字面量，或 UDL。字面量的名称必须以**下划线**开头。这将使 C++ 标准能够定义其他不以**下划线**开头的字面量，而无需担心与你定义的字面量发生冲突。你可以为整数、浮点数和字符串类型定义 UDL。

## 整数算术

当你在表达式中使用 `signed char` 和 `short` 值或对象时，编译器总是将它们转换为 `int` 类型。然后它执行算术运算或你想要的任何操作。这被称为类型提升。编译器将 `short` 提升为 `int`。算术运算的结果也是 `int` 类型。

你可以在同一个表达式中混合使用 `int` 和 `long`。C++ 会将较小的类型转换为匹配较大的类型，而较大的类型就是结果的类型。这被称为类型转换，它与类型提升不同。（这种区别可能看起来随意或微不足道，但它很重要。下一节将解释其中一个原因。）记住：将 `signed char` 和 `short` 提升为 `int`；将 `int` 转换为 `long`。

`long big{2147483640};`

`short small{7};`

`std::cout << big + small; // 将 small 提升为 int 类型；然后将其转换为 long；`

                          `// 和的类型为 long`

当你比较两个整数时，会发生相同的提升和转换：较小的参数会被提升或转换为较大参数的大小。结果始终是 `bool` 类型。

编译器可以将任何数值转换为 `bool`；它认为这种转换与任何其他整数转换处于同一级别。



## 重载解析

两步类型转换过程可能会让你感到困惑。当你有一组重载函数，而编译器必须决定调用哪一个时，这个过程就至关重要了。编译器首先尝试寻找精确匹配。如果找不到，它会在类型提升后寻找匹配。只有当提升后也找不到匹配时，它才会搜索允许类型转换的匹配。因此，编译器认为仅基于类型提升的匹配优于类型转换。清单 25-6 展示了这一区别。

**清单 25-6. 重载优先选择类型提升而非类型转换**

`#include <iostream>`

`// print 针对 signed char、short、int 和 long 进行了重载`

`void print(signed char value)`

`{`

  `std::cout << "print(signed char = " << static_cast<int>(value) << ")\n";`

`}`

`void print(short value)`

`{`

  `std::cout << "print(short = " << value << ")\n";`

`}`

`void print(int value)`

`{`

  `std::cout << "print(int = " << value << ")\n";`

`}`

`void print(long value)`

`{`

  `std::cout << "print(long = " << value << ")\n";`

`}`

`// guess 针对 bool、int 和 long 进行了重载`

`void guess(bool value)`

`{`

  `std::cout << "guess(bool = " << value << ")\n";`

`}`

`void guess(int value)`

`{`

  `std::cout << "guess(int = " << value << ")\n";`

`}`

`void guess(long value)`

`{`

  `std::cout << "guess(long = " << value << ")\n";`

`}`

`// error 针对 bool 和 long 进行了重载`

`void error(bool value)`

`{`

  `std::cout << "error(bool = " << value << ")\n";`

`}`

`void error(long value)`

`{`

  `std::cout << "error(long = " << value << ")\n";`

`}`

`int main()`

`{`

  `signed char byte{10};`

  `short shrt{20};`

  `int i{30};`

  `long lng{40};`

  `print(byte);`

  `print(shrt);`

  `print(i);`

  `print(lng);`

  `guess(byte);`

  `guess(shrt);`

  `guess(i);`

  `guess(lng);`

  `error(byte); // 预期错误`

  `error(shrt); // 预期错误`

  `error(i);    // 预期错误`

  `error(lng);`

`}`

`main` 函数的前四行调用了 `print` 函数。编译器总能找到精确匹配，因此一切顺利。接下来的四行调用了 `guess`。当使用 `signed char` 和 `short` 参数调用时，编译器将这些参数提升为 `int`，并找到了与 `guess(int i)` 的精确匹配。

最后四行调用了这个恰如其名的函数 `error`。问题在于，编译器将 `signed char` 和 `short` 提升为 `int` 后，必须将 `int` 转换为 `long` 或 `bool`。它认为所有转换的优先级相同，因此无法决定调用哪个函数，从而报告错误。删除我标记为“预期错误”的那三行，程序就能正常运行；或者为 `error(int value)` 添加一个重载，一切也能正常工作。

对于 C++ 新手来说，模糊的重载解析问题是一个难以逾越的障碍。对于许多有经验的 C++ 程序员来说，这也是一个难题。C++ 解析重载名称的确切规则复杂而微妙，将在探索 69 中深入讨论。避免在重载函数上耍小聪明，保持简单。大多数重载情况都很直接，但如果你发现自己正在为 `long` 类型编写重载，请确保你同时也为 `int` 类型编写了重载。

了解大整数有助于某些程序，但其他程序可能需要表示更大的数字。下一个探索将考察 C++ 如何处理浮点数值。

