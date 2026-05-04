# 20. 编写函数

摘要

终于，是时候踏上编写自己函数的旅程了。在本探索中，你将首先改进过去五个探索中一直在打磨的单词计数程序，通过编写函数来实现程序功能的各个独立方面。

终于，是时候踏上编写自己函数的旅程了。在本探索中，你将首先改进过去五个探索中一直在打磨的单词计数程序，通过编写函数来实现程序功能的各个独立方面。

## 函数

从你编写的第一个程序开始，你就在使用函数。事实上，你也在编写函数。你看，`main()` 就是一个函数，你应该像看待其他任何函数一样看待它（嗯，某种程度上，`main()` 实际上与普通函数有一些关键区别，但你暂时还无需关心这些）。

一个函数拥有返回类型、名称以及括号内的参数。其后是一个复合语句，即函数体。如果函数没有参数，括号则为空。每个参数都类似于变量声明：类型和名称。参数之间用逗号分隔，因此你不能在单个类型名后声明两个参数。相反，你必须为每个参数显式指定类型。

一个函数通常至少有一个 `return` 语句，该语句会导致函数停止执行并将控制权返回给其调用者。`return` 语句的结构以 `return` 关键字开头，后跟一个表达式，并以分号结束，如下例所示：

`return 42;`

你可以在任何需要语句的地方使用 `return` 语句，并且可以根据需要或意愿使用任意多个 `return` 语句。唯一的要求是，通过函数的每条执行路径都必须有一个 `return` 语句。如果你忘记，许多编译器会发出警告。

有些语言区分返回值的函数和不返回值的**过程**或**子程序**。C++ 将它们统称为函数。如果函数没有返回值，则将返回类型声明为 `void`。在 `void` 函数的 `return` 语句中省略值：

`return;`

如果函数返回 `void`，你也可以完全省略 `return` 语句。在这种情况下，当执行到达函数体末尾时，控制权将返回给调用者。清单 20-1 展示了一些函数示例。

**清单 20-1. 函数示例**

`#include <iostream>`

`#include <string>`

`/** 忽略输入行的其余部分。 */`

`void ignore_line()`

`{`

`char c{};`

`while (std::cin.get(c) and c != '\n')`

`/*空语句*/;`

`}`

`/** 提示用户，然后读取一个数字，并忽略该行的其余部分。`

`* @param prompt 提示字符串`

`* @return 输入的数字，若为文件末尾则返回 0`

`*/`

`int prompted_read(std::string prompt)`

`{`

`std::cout << prompt;`

`int x{0};`

`std::cin >> x;`

`ignore_line();`

`return x;`

`}`

`/** 打印统计信息。`

`* @param count 数值的个数`

`* @param sum 数值的总和`

`*/`

`void print_result(int count, int sum)`

`{`

`if (count == 0)`

`{`

`std::cout << "无数据\n";`

`return;`

`}`

`std::cout << "\n 个数 = " << count;`

`std::cout << "\n 总和 = " << sum;`

`std::cout << "\n 均值 = " << sum/count << '\n';`

`}`

`/** 主程序。`

`* 从标准输入读取整数并打印其统计信息。`

`*/`

`int main()`

`{`

`int sum{0};`

`int count{0};`

`while (std::cin)`

`{`

`int x{ prompted_read("数值: ") };`

`if (std::cin)`

`{`

`sum = sum + x;`

`++count;`

`}`

`}`

`print_result(count, sum);`

`}`

清单 20-1 做了什么？

*   _____________________________________________________________
*   _____________________________________________________________

`ignore_line` 函数从 `std::cin` 读取并丢弃字符，直到遇到行尾或文件末尾。它不接受任何参数，也不向调用者返回任何值。

`prompted_read` 函数向 `std::cout` 打印一个提示，然后从 `std::cin` 读取一个数字。接着它丢弃输入行的其余部分。由于 `x` 被初始化为 `0`，如果读取失败，该函数返回 `0`。调用者无法区分输入流中的失败和真正的 `0`，因此 `main()` 函数会测试 `std::cin` 以知道何时终止循环。（值 `0` 并不重要；你可以随意将 `x` 初始化为任何值。）该函数的唯一参数是提示字符串。返回类型是 `int`，返回值是从 `std::cin` 读取的数字。

`print_result` 函数接受两个参数，均为 `int` 类型。它不返回任何值；它只是打印结果。注意，如果输入不包含任何数据，它会提前返回。

最后，`main()` 函数将所有部分整合在一起，重复调用 `prompted_read` 并累加数据。一旦输入结束，`main()` 打印结果，在本例中，结果是从标准输入读取的整数的总和、个数和平均值。

## 函数调用

在函数调用中，所有参数都在函数被调用之前求值。每个参数都被复制到函数中对应的参数中，然后函数体开始运行。当函数执行 `return` 语句时，该语句中的值被复制回调用者，调用者随后可以在表达式中使用该值，将其赋值给变量，等等。

在本书中，我尽量注意术语的准确性：**参数**（arguments）是函数调用中的表达式，而**形参**（parameters）是函数头中的变量。我也见过用**实际参数**（actual argument）指代参数，用**形式参数**（formal argument）指代形参。我觉得这些术语容易混淆，因此我建议你坚持使用**参数**（arguments）和**形参**（parameters）这两个术语。



## 声明与定义

我采用自底向上的方式编写函数，因为 C++ 在编译任何函数调用之前，必须先了解该函数的信息。在简单程序中实现这一点的最简便方法，是在调用函数之前就编写好它——也就是说，在源文件中，将函数的定义放在调用点之前。

如果你愿意，也可以采用自顶向下的方式编码，先编写 `main()` 函数，再编写它所调用的函数。编译器仍然需要在调用函数之前了解它们的信息，但你无需提供完整的函数定义。你只需提供编译器所需的信息：返回类型、函数名，以及括号内用逗号分隔的参数列表。清单 20-2 展示了这种新的源代码组织方式。

**清单 20-2. 将函数声明与定义分离**

`#include <iostream>`

`#include <string>`

`void ignore_line();`

`int prompted_read(std::string prompt);`

`void print_result(int count, int sum);`

`/** 主程序。`

 `* 从标准输入读取整数，并打印其统计信息。`

 `*/`

`int main()`

`{`

  `int sum{0};`

  `int count{0};`

  `while (std::cin)`

  `{`

    `int x{ prompted_read("Value: ") };`

    `if (std::cin)`

    `{`

      `sum = sum + x;`

      `++count;`

    `}`

  `}`

  `print_result(count, sum);`

`}`

`/** 提示用户，然后读取一个数字，并忽略该行剩余内容。`

 `* @param prompt 提示字符串`

 `* @return 输入的数字，若遇到文件末尾则返回 -1`

 `*/`

`int prompted_read(std::string prompt)`

`{`

  `std::cout << prompt;`

  `int x{-1};`

  `std::cin >> x;`

  `ignore_line();`

  `return x;`

`}`

`/** 忽略输入行的剩余内容。 */`

`void ignore_line()`

`{`

  `char c{};`

  `while (std::cin.get(c) and c != '\n')`

    `/*空循环*/;`

`}`

`/** 打印统计信息。`

 `* @param count 数值的个数`

 `* @param sum 数值的总和`

 `*/`

`void print_result(int count, int sum)`

`{`

  `if (count == 0)`

  `{`

    `std::cout << "no data\n";`

    `return;`

  `}`

  `std::cout << "\ncount = " << count;`

  `std::cout << "\nsum   = " << sum;`

  `std::cout << "\nmean  = " << sum/count << '\n';`

`}`

完整地编写函数被称为提供**定义**。仅编写函数头（即返回类型、函数名和参数，后跟分号）则被称为**声明**。通常，声明告诉编译器如何使用一个名称：该名称在程序中的角色（typedef、变量、函数等）、名称的类型，以及编译器为确保程序正确使用该名称所需的任何其他信息（例如函数参数）。定义则为名称提供函数体或实现。函数的声明必须与其定义匹配：返回类型、函数名以及参数的类型必须相同。不过，参数名可以不同。

定义也是一种声明，因为对一个实体的完整定义也告诉了 C++ 如何使用该实体。

声明与定义之间的区别在 C++ 中至关重要。到目前为止，我们编写的简单程序还无需面对这种差异，但这种情况很快就会改变。请记住：声明向编译器描述一个名称，而定义则提供编译器为所定义实体所需的全部细节。

为了使用一个变量（例如函数参数），编译器只需要其名称和类型的声明。然而，对于局部变量，编译器需要其定义，以便知道要预留内存来存储该变量。定义还可以提供变量的初始值。即使没有显式的初始值，编译器也可能生成代码来初始化变量，例如确保 `string` 或 `vector` 被正确初始化为空。


## 再次统计单词数

轮到你了。重写单词计数程序（上次出现在探索 19），这次要使用函数。例如，你可以将美化打印功能封装到单个函数中。提示：你可能需要在多个函数中使用`typedef`名称。如果是这样，请在第一个函数之前、`#include`指令之后声明它们。

测试程序以确保你的修改没有改变其行为。

将你的程序与清单 20-3 进行比较。

**清单 20-3. 使用函数来清晰化单词计数程序**

`#include <iomanip>`

`#include <iostream>`

`#include <locale>`

`#include <map>`

`#include <string>`

`typedef std::map<std::string, int> count_map;  ///< 将单词映射到计数`

`typedef count_map::value_type      count_pair; ///< 单词和计数的键值对`

`typedef std::string::size_type     str_size;   ///< 字符串大小类型`

`/** 通过注入给定语言环境来初始化 I/O 流。`

`* 使用此函数为流注入本地语言环境。C++ 初始时注入的是经典语言环境。`

`* @param locale 本地语言环境`

`*/`

`void initialize_streams(std::locale locale)`

`{`

`std::cin.imbue(locale);`

`std::cout.imbue(locale);`

`}`

`/** 查找映射中最长的键。`

`* @param map 要搜索的映射`

`* @returns @p map 中最长键的大小`

`*/`

`str_size get_longest_key(count_map map)`

`{`

`str_size result{0};`

`for (auto pair : map)`

`if (pair.first.size() > result)`

`result = pair.first.size();`

`return result;`

`}`

`/** 打印单词、计数和换行。保持列整齐对齐。`

`* 与其繁琐地测量所有计数的数量级再确定所需列数，`

`* 不如直接为计数列使用一个足够大的值。`

`* @param iter 指向单词/计数对的迭代器`

`* @param longest 最长键的大小；将所有键填充至此大小`

`*/`

`void print_pair(count_pair pair, str_size longest)`

`{`

`const int count_size{10}; // 用于打印计数的位数`

`std::cout << std::setw(longest)    << std::left  << pair.first <<`

`std::setw(count_size) << std::right << pair.second << '\n';`

`}`

`/** 以整齐的列打印结果。`

`* @param counts 所有计数的映射`

`*/`

`void print_counts(count_map counts)`

`{`

`str_size longest(get_longest_key(counts));`

`// 对于每个单词/计数对...`

`for (count_pair pair : counts)`

`print_pair(pair, longest);`

`}`

`/** 通过仅保留字母字符来净化字符串。`

`* @param str 原始字符串`

`* @param loc 用于测试字符的语言环境`

`* @return 字符串的净化副本`

`*/`

`std::string sanitize(std::string str, std::locale loc)`

`{`

`std::string result{};`

`for (char ch : str)`

`if (std::isalnum(ch, loc))`

`result.push_back(std::tolower(ch, loc));`

`return result;`

`}`

`/** 主程序，用于统计标准输入中的唯一单词。 */`

`int main()`

`{`

`std::locale native{""};             // 获取本地语言环境`

`initialize_streams(native);`

`count_map counts{};`

`// 从标准输入读取单词，并统计每个单词出现的次数。`

`std::string word{};`

`while (std::cin >> word)`

`{`

`std::string copy{ sanitize(word, native) };`

`// 该"单词"可能全是标点符号，因此副本可能为空。`

`// 不要统计空字符串。`

`if (not copy.empty())`

`++counts[copy];`

`}`

`print_counts(counts);`

`}`

通过使用函数，你可以将程序分解成更小的部分来阅读、编写和维护，将每个部分视为独立的实体。你不再会被一个冗长的`main()`函数压垮，而是可以一次阅读、理解并内化一个函数，然后再继续下一个函数。编译器通过确保函数调用与函数声明匹配、函数定义与声明一致、没有拼错名称以及函数返回类型与调用函数的上下文匹配，来让你保持严谨。

## main() 函数

既然你对函数有了更多了解，就可以回答你可能已经问过自己的问题了：`main()`函数有什么特殊之处？

*   _____________________________________________________________
*   _____________________________________________________________

`main()`与普通函数的一个区别是显而易见的。本书中所有`main()`函数都缺少`return`语句。一个返回`int`的普通函数必须至少有一个`return`语句，但`main()`是特殊的。如果你没有提供自己的`return`语句，编译器会在`main()`的末尾插入一条`return 0;`语句。如果控制流到达函数体的末尾，其效果等同于`return 0;`，即向操作系统返回成功状态。如果你想向操作系统发出错误信号，可以从`main()`返回一个非零值。操作系统如何解释该值取决于具体实现。唯一可移植的返回值是`0`、`EXIT_SUCCESS`和`EXIT_FAILURE`。`EXIT_SUCCESS`与`0`含义相同——即成功，但其实际值可能不同于`0`。这些名称在`<cstdlib>`中声明。

下一个探索将继续研究函数，更仔细地审视函数调用中的参数。

