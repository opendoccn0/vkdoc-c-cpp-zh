# 56. 文本 I/O

摘要

输入和输出有两种基本形式：文本和二进制。二进制 I/O 引入了一些细微差别，超出了本书的范围，因此本书中所有关于 I/O 的讨论都面向文本。本探索介绍了与文本 I/O 相关的各种主题。你已经了解了输入和输出运算符如何与内置类型以及标准库类型配合使用（在合理的情况下）。你还了解了如何为自定义类型编写自己的 I/O 运算符。本探索提供了一些关于文件模式、读写字符串以及在字符串与值之间进行转换的额外细节。

输入和输出有两种基本形式：文本和二进制。二进制 I/O 引入了一些细微差别，超出了本书的范围，因此本书中所有关于 I/O 的讨论都面向文本。本探索介绍了与文本 I/O 相关的各种主题。你已经了解了输入和输出运算符如何与内置类型以及标准库类型配合使用（在合理的情况下）。你还了解了如何为自定义类型编写自己的 I/O 运算符。本探索提供了一些关于文件模式、读写字符串以及在字符串与值之间进行转换的额外细节。

## 文件模式

探索 14 简要介绍了文件流类 `ifstream` 和 `ofstream`。基本行为是获取一个文件名并打开它。通过传递第二个参数（即文件模式），你可以获得比这更多的控制权。`ifstream` 的默认模式是 `std::ios_base::in`，它以输入方式打开文件。`ofstream` 的默认模式是 `std::ios_base::out | std::ios_base::trunc`。（`|` 运算符组合某些值，例如模式。探索 64 将深入介绍这一点。）`out` 模式以输出方式打开文件。如果文件不存在，则会创建它。`trunc` 模式意味着截断文件，因此你总是从一个空文件开始。如果你显式指定模式并省略 `trunc`，则旧内容（如果有）将保留。因此，默认情况下，写入输出流会覆盖旧内容。如果你想将流定位到旧内容的末尾，请使用 `ate` 模式（at-end 的缩写），它会将流的初始位置设置为现有文件内容的末尾。默认情况下，流定位在文件开头。

另一个有用的输出模式是 `app`（append 的缩写），它会导致每次写入都追加到文件末尾。也就是说，`app` 影响每次写入，而 `ate` 仅影响起始位置。`app` 模式在写入日志文件时很有用。

编写一个 `debug()` 函数，该函数接受一个字符串作为参数，并将该字符串写入名为“debug.txt”的文件。清单 56-1 显示了声明该函数的头文件。

**清单 56-1. 声明一个简单调试函数的头文件**

`#ifndef DEBUG_HPP_`

`#define DEBUG_HPP_`

`#include <string>`

`/** @brief 将调试消息写入文件 @c "debug.txt"`

 `* @param msg 要写入的消息`

 `*/`

`void debug(std::string const& msg);`

`#endif`

将每条日志消息追加到文件末尾，并以换行符结束每条消息。为确保即使程序崩溃也能正确记录调试信息，每次调用 `debug()` 函数时都重新打开文件。清单 56-2 显示了我的解决方案。

**清单 56-2. 实现调试函数**

`#include <fstream>`

`#include <ostream>`

`#include <stdexcept>`

`#include <string>`

`#include "debug.hpp"`

`void debug(std::string const& str)`

`{`

   `std::ofstream stream{"debug.txt", std::ios_base::out | std::ios_base::app};`

   `if (not stream)`

      `throw std::runtime_error("无法打开 debug.txt");`

   `stream.exceptions(std::ios_base::failbit);`

   `stream << str << '\n';`

   `stream.close();`

`}`



## 字符串流

除了文件流，C++ 还提供了字符串流。`<sstream>` 头文件定义了 `istringstream` 和 `ostringstream`。字符串流从 `std::string` 对象中读取数据，并向其中写入数据。对于输入，将字符串作为参数提供给 `istringstream` 构造函数。对于输出，你可以提供一个字符串对象，但更常见的用法是让流为你创建并管理字符串。流会向字符串追加内容，允许字符串根据需要增长。完成向流写入后，调用 `str()` 成员函数来获取最终的字符串。

假设你必须从一个文件中读取成对的数字，这些数字代表汽车的里程表读数和加满油箱所需的油量。该程序计算每次加油和总体的每加仑英里数（或者，如果你愿意，也可以是每公里升数）。文件格式很简单：每行都有里程表读数，后跟油量，在同一行上，由空白字符分隔。

编写程序。清单 56-3 演示了每加仑英里数的计算方法。

**清单 56-3. 计算每加仑英里数**

`#include <iostream>`

`int main()`

`{`

`double total_fuel{0.0};`

`double total_distance{0.0};`

`double prev_odometer{0.0};`

`double fuel{}, odometer{};`

`while (std::cin >> odometer >> fuel)`

`{`

`if (fuel != 0)`

`{`

`double distance{odometer - prev_odometer};`

`std::cout << distance / fuel << '\n';`

`total_fuel += fuel;`

`total_distance += distance;`

`prev_odometer = odometer;`

`}`

`}`

`if (total_fuel != 0)`

`std::cout << "Net MPG=" << total_distance / total_fuel << '\n';`

`}`

清单 56-4 展示了等效的程序，但计算的是每公里升数。在本探索的剩余部分，我将使用每加仑英里数。不使用此方法的读者可以查阅本书附带的文件，了解每公里升数的计算。

**清单 56-4. 计算每公里升数**

`#include <iostream>`

`int main()`

`{`

`double total_fuel{0.0};`

`double total_distance{0.0};`

`double prev_odometer{0.0};`

`double fuel{}, odometer{};`

`while (std::cin >> odometer >> fuel)`

`{`

`double distance{odometer - prev_odometer};`

`if (distance != 0)`

`{`

`std::cout << fuel / distance << '\n';`

`total_fuel += fuel;`

`total_distance += distance;`

`prev_odometer = odometer;`

`}`

`}`

`if (total_distance != 0)`

`std::cout << "Net LPK=" << total_fuel / total_distance << '\n';`

`}`

如果用户不小心忘记在文件的某一行记录油量，会发生什么？

*   _____________________________________________________________

输入循环不知道也不关心行。它坚决地跳过空白字符，以完成每个输入请求。因此，它会将下一行的里程表读数读取为油量。自然，结果将是错误的。

一个更好的解决方案是将每一行作为一个字符串读取，然后从该字符串中提取两个数字。如果字符串格式不正确，则发出错误消息并忽略该行。通过调用 `std::getline` 函数（在 `<string>` 中声明），你可以将一行文本读入 `std::string`。此函数将输入流作为第一个参数，将 `string` 对象作为第二个参数。它返回该流，这意味着如果读取成功则返回真值，如果读取失败则返回假值，因此你可以将对 `getline` 的调用用作循环条件。

获得字符串后，打开一个 `istringstream` 以从该字符串读取。使用字符串流的方式与使用任何其他输入流相同。从字符串流中读取两个数字。如果字符串流不包含任何数字，则忽略该行。如果它只包含一个数字，则发出适当的错误消息。清单 56-5 展示了新程序。

**清单 56-5. 重写每加仑英里数程序以解析字符串流**

`#include <iostream>`

`#include <sstream>`

`#include <string>`

`int main()`

`{`

`double prev_odometer{0.0};`

`double total_fuel{0.0};`

`double total_distance{0.0};`

`std::string line{};`

`int linenum{0};`

`bool error{false};`

`while (std::getline(std::cin, line))`

`{`

`++linenum;`

`std::istringstream input{line};`

`double odometer{};`

`if (input >> odometer)`

`{`

`double fuel{};`

`if (not (input >> fuel))`

`{`

`std::cerr << "Missing fuel consumption on line " << linenum << '\n';`

`error = true;`

`}`

`else if (fuel != 0)`

`{`

`double distance{odometer - prev_odometer};`

`std::cout << distance / fuel << '\n';`

`total_fuel += fuel;`

`total_distance += distance;`

`prev_odometer = odometer;`

`}`

`}`

`}`

`if (total_fuel != 0)`

`{`

`std::cout << "Net MPG=" << total_distance / total_fuel;`

`if (error)`

`std::cout << " (estimated, due to input error)";`

`std::cout << '\n';`

`}`

`}`

大多数文本文件格式允许某种形式的注释或说明。作为程序实现的副作用，该文件格式已经允许一种注释形式。如何向输入文件添加注释？

*   _____________________________________________________________

程序从一行中读取油量后，会忽略该字符串的其余部分。你可以向任何包含正确里程表和油量数据的行添加注释。但这是一个草率的副作用。更好的设计是要求用户插入一个显式的注释标记。否则，程序可能会将错误的输入误解为有效输入，后跟注释，例如意外插入一个额外的空格，如下所示：

`123 21 10.23`

让我们修改文件格式。任何以井号（`#`）开头的行都是注释。读取到注释字符后，程序跳过整行。将此功能添加到程序中。一个有用的函数是输入流的 `unget()` 函数。从流中读取一个字符后，`unget()` 将该字符返回到流中，导致后续的读取操作再次读取该字符。换句话说，读取一行后，从该行读取一个字符，如果它是 `'#'`，则跳过该行。否则，调用 `unget()` 并像以前一样继续。将你的结果与我的结果进行比较，如清单 56-6 所示。

**清单 56-6. 解析每加仑英里数数据文件中的注释**

`#include <iostream>`

`#include <sstream>`

`#include <string>`

`int main()`

`{`

`double total_fuel{0.0};`

`double total_distance{0.0};`

`double prev_odometer{0.0};`

`std::string line{};`

`int linenum{0};`

`bool error{false};`

`while (std::getline(std::cin, line))`

`{`

`++linenum;`

`std::istringstream input{line};`

`char comment{};`

`if (input >> comment and comment != '#')`

`{`

`input.unget();`

`double odometer{};`

`if (input >> odometer)`

`{`

`double fuel{};`

`if (not (input >> fuel))`

`{`

`std::cerr << "Missing fuel consumption on line " << linenum << '\n';`

`error = true;`

`}`

`else if (fuel != 0)`

`{`

`double distance{odometer - prev_odometer};`

`std::cout << distance / fuel << '\n';`

`total_fuel += fuel;`

`total_distance += distance;`

`prev_odometer = odometer;`

`}`

`}`

`}`

`}`

`if (total_fuel != 0)`

`{`

`std::cout << "Net MPG=" << total_distance / total_fuel;`

`if (error)`

`std::cout << " (estimated, due to input error)";`

`std::cout << '\n';`

`}`

`}`

更复杂的是允许注释标记出现在一行的任何位置。注释从 `#` 字符延伸到行尾。注释标记可以出现在一行的任何位置，但如果该行包含任何数据，则必须在注释标记之前包含两个有效的数字。增强程序以允许注释标记出现在任何位置。考虑使用 `std::string` 的 `find()` 成员函数。它有许多形式，其中一种形式接受一个字符作为参数，并返回该字符在字符串中首次出现的从零开始的索引。返回类型是 `std::string::size_type`。如果该字符不在字符串中，`find()` 将返回魔术常量 `std::string::npos`。



一旦找到注释标记，你可以通过调用 `erase()` 删除注释，或者通过调用 `substr()` 复制字符串中非注释的部分。字符串成员函数使用从零开始的索引。子串通过起始位置和受影响的字符数量来表示。通常，可以省略数量参数，表示取字符串的剩余部分。请将你的解决方案与我的进行对比，我的方案如清单 56-7 所示。

清单 56-7. 允许在每加仑英里数数据文件的任意位置添加注释

`#include <iostream>`

`#include <sstream>`

`#include <string>`

`int main()`

`{`

`double total_fuel{0.0};`

`double total_distance{0.0};`

`double prev_odometer{0.0};`

`std::string line{};`

`int linenum{0};`

`bool error{false};`

`while (std::getline(std::cin, line))`

`{`

`++linenum;`

`std::string::size_type comment{line.find('#')};`

`if (comment != std::string::npos)`

`line.erase(comment);`

`std::istringstream input{line};`

`double odometer{};`

`if (input >> odometer)`

`{`

`double fuel{};`

`if (not (input >> fuel))`

`{`

`std::cerr << "Missing fuel consumption on line " << linenum << '\n';`

`error = true;`

`}`

`else if (fuel != 0)`

`{`

`double distance{odometer - prev_odometer};`

`std::cout << distance / fuel << '\n';`

`total_fuel += fuel;`

`total_distance += distance;`

`prev_odometer = odometer;`

`}`

`}`

`}`

`if (total_fuel != 0)`

`{`

`std::cout << "Net MPG=" << total_distance / total_fuel;`

`if (error)`

`std::cout << " (estimated, due to input error)";`

`std::cout << '\n';`

`}`

`}`

既然文件格式允许在每一行显式添加注释，你应该增加一些额外的错误检查，以确保每行只包含两个数字，并且（在移除注释后）没有其他内容。一种检查方法是，在读取两个数字后，再读取一个字符。如果读取成功，则说明该行包含错误文本。请增加错误检查以检测包含额外文本的行。将你的解决方案与我的进行对比，我的方案如清单 56-8 所示。

清单 56-8. 为每一行输入增加错误检查

`#include <iostream>`

`#include <sstream>`

`#include <string>`

`int main()`

`{`

`double total_fuel{0.0};`

`double total_distance{0.0};`

`double prev_odometer{0.0};`

`std::string line{};`

`int linenum{0};`

`bool error{false};`

`while (std::getline(std::cin, line))`

`{`

`++linenum;`

`std::string::size_type comment{line.find('#')};`

`if (comment != std::string::npos)`

`line.erase(comment);`

`std::istringstream input{line};`

`double odometer{};`

`if (input >> odometer)`

`{`

`double fuel{};`

`char check{};`

`if (not (input >> fuel))`

`{`

`std::cerr << "Missing fuel consumption on line " << linenum << '\n';`

`error = true;`

`}`

`else if (input >> check)`

`{`

`std::cerr << "Extra text on line " << linenum << '\n';`

`error = true;`

`}`

`else if (fuel != 0)`

`{`

`double distance{odometer - prev_odometer};`

`std::cout << distance / fuel << '\n';`

`total_fuel += fuel;`

`total_distance += distance;`

`prev_odometer = odometer;`

`}`

`}`

`}`

`if (total_fuel != 0)`

`{`

`std::cout << "Net MPG=" << total_distance / total_fuel;`

`if (error)`

`std::cout << " (estimated, due to input error)";`

`std::cout << '\n';`

`}`

`}`

## 文本转换

让我暂时戴上我的“千里眼”帽子……我能看到你对于 C++ 还有许多未解之谜；其中一个问题是：“我怎样才能轻松地将数字转换为字符串，反之亦然？”

标准库提供了一些简单的函数：`std::to_string()` 接受一个整数并返回其字符串表示形式。要将字符串转换为整数，可以根据所需的返回类型从几个函数中选择：`std::stoi()` 返回 `int`，而 `std::stod()` 返回 `double`。

但这些函数灵活性有限。你知道 I/O 流在格式化方面提供了极大的灵活性和控制力。你肯定会说，你可以创建一些函数，它们既易于使用（带有合适的默认值），又在格式化方面提供一定的灵活性（例如浮点数精度、填充字符等）。

既然你已经知道如何使用字符串流，那么前进的道路就很清晰了：使用 `istringstream` 从字符串中读取数字，或者使用 `ostringstream` 将数字写入字符串。唯一的任务是将这些功能封装到合适的函数中。更好的方法是使用模板。毕竟，读取或写入 `int` 与读取或写入 `long` 等在本质上是相同的。

清单 56-9 展示了 `from_string` 函数模板，它有一个模板参数 `T`——即要转换的对象类型。该函数返回类型 `T`，并接受一个函数参数：要转换的字符串。

清单 56-9. `from_string` 函数从字符串中提取一个值

`#include <istream> // for the >> operator`

`#include <sstream> // for istringstream`

`#include <string> // for string`

`#include "conversion_error.hpp"`

`template<class T>`

`T from_string(std::string const& str)`

`{`

`std::istringstream in{str};`

`T result{};`

`if (in >> result)`

`return result;`

`else`

`throw conversion_error{str};`

`}`

`conversion_error` 类是一个自定义异常类。其细节与本讨论无关，但好奇的读者可以通过本书附带的文件来满足好奇心。`T` 可以是任何允许使用 `>>` 运算符从输入流中读取的类型，包括你编写的任何自定义运算符和类型。

那么，之前提到的灵活性呢？让我们来增加一些。按目前所写，`from_string` 函数不会检查值后面的文本。此外，它会跳过前导空白。修改该函数，使其接受一个 `bool` 参数：`skipws`。如果为 `true`，`from_string` 会跳过前导空白并允许尾部空白。如果为 `false`，它不会跳过前导空白，也不允许尾部空白。在这两种情况下，如果值后面有无效文本，它都会抛出 `conversion_error`。将你的解决方案与我的进行对比，我的方案如清单 56-10 所示。

清单 56-10. 增强 `from_string` 函数

`#include <ios> // for std::noskipws`

`#include <istream> // for the >> operator`

`#include <sstream> // for istringstream`

`#include <string> // for string`

`#include "conversion_error.hpp"`

`template<class T>`

`T from_string(std::string const& str, bool skipws = true)`

`{`

`std::istringstream in{str};`

`if (not skipws)`

`in >> std::noskipws;`

`T result{};`

`char extra;`

`if (not (in >> result))`

`throw conversion_error{str};`

`else if (in >> extra)`

`throw conversion_error{str};`

`else`

`return result;`

`}`

我引入了一个新的语言特性。函数参数 `skipws` 后面跟着 `= true`，这看起来像赋值或初始化。它允许你像以前一样只用一个参数调用 `from_string`，此时第二个参数默认为 `true`。如果你想知道的话，这就是文件流指定默认文件模式的方式。如果你决定声明默认参数值，则必须从参数列表中最右边的参数开始提供它们。我不经常使用默认参数，在探索 69 中，你将了解到一些与默认参数和重载相关的微妙之处。目前，在它们有帮助时使用，但要谨慎使用。



现在轮到你自己从头编写一个函数了。编写 `to_string` 函数模板，它接受一个模板参数，并声明 `to_string` 函数接受一个该类型的函数参数。该函数通过将参数写入字符串流来将其转换为字符串，并返回结果字符串。将你的解决方案与我的方案（见清单 56-11）进行比较。

清单 56-11. `to_string` 函数将值转换为字符串

`#include <ostream> // 用于 << 运算符`

`#include <sstream> // 用于 ostringstream`

`#include <string> // 用于 string`

`template<class T>`

`std::string to_string(T const& obj)`

`{`

`std::ostringstream out{};`

`out << obj;`

`return out.str();`

`}`

你能看出这些函数有什么特别的缺点吗？________________ 如果有，是什么？

*   _____________________________________________________________

毫无疑问，你能看到很多问题，但特别地，我想指出的一点是它们不适用于宽字符。浪费你在理解宽字符上付出的努力将是一种遗憾，所以让我们为字符类型再添加一个模板参数。请记住，`std::string` 类模板有三个模板参数：字符类型、字符特性以及一个分配器对象，用于管理字符串可能使用的任何堆内存。你不需要了解这三种类型的任何细节；你只需将它们传递给 `basic_string` 类模板即可。`basic_ostringstream` 类模板接受前两个模板参数。

你第一次尝试实现 `to_string` 时，可能看起来有点像清单 56-12。

清单 56-12. 将 `to_string` 重写为模板函数

`#include <ostream> // 用于 << 运算符`

`#include <sstream> // 用于 ostringstream`

`#include <string> // 用于 basic_string`

`template<class T, class Char, class Traits, class Allocator>`

`std::basic_string<Char, Traits, Allocator> to_string(T const& obj)`

`{`

`std::basic_ostringstream<Char, Traits> out{};`

`out << obj;`

`return out.str();`

`}`

这个实现是可行的。它是正确的，但很笨拙。试试看。尝试编写一个简单的测试程序，将一个整数转换为窄字符串，并将同一个整数转换为宽字符串。如果你不知道如何实现，不要气馁。这个练习旨在演示标准库中的模板如何在你不够小心时误导你。看看我在清单 56-13 中的解决方案。

清单 56-13. 演示 `to_string` 的使用

`#include <iostream>`

`#include "to_string.hpp"`

`#include "from_string.hpp"`

`int main()`

`{`

`std::string str{`

`to_string<int, char, std::char_traits<char>, std::allocator<char>>(42)`

`};`

`int value{from_string<int>(str)};`

`}`

你明白我的意思了吗？你怎么知道要提供什么作为第三个和第四个模板参数？别担心，我们可以找到一个更好的解决方案。

另一种替代方法是不返回字符串，而是将其作为输出函数参数。这样编译器就可以使用参数类型推导，你就不必指定所有这些模板参数了。编写一个 `to_string` 版本，它接受相同的模板参数，但还接受两个函数参数：要转换的值和目标字符串。编写一个演示程序来展示这个函数使用起来有多简单。清单 56-14 显示了我的解决方案。

清单 56-14. 将目标字符串作为参数传递给 `to_string`

`#include <ostream> // 用于 << 运算符`

`#include <sstream> // 用于 ostringstream`

`#include <string> // 用于 string`

`#include "from_string.hpp"`

`template<class T, class Char, class Traits, class Allocator>`

`void to_string(T const& obj, std::basic_string<Char, Traits, Allocator>& result)`

`{`

`std::basic_ostringstream<Char, Traits> out{};`

`out << obj;`

`result = out.str();`

`}`

`int main()`

`{`

`std::string str{};`

`to_string(42, str);`

`int value(from_string<int>(str));`

`}`

另一方面，如果你想在表达式中使用字符串，你仍然需要声明一个临时变量来保存字符串。

解决这个问题的另一种方法是指定 `std::string` 或 `std::wstring` 作为唯一的模板参数。编译器可以推导出你想要转换的对象类型。`basic_string` 模板为其模板参数提供了成员类型定义，因此你可以使用这些来发现特性类型和分配器类型。`to_string` 函数返回字符串类型，并接受一个对象类型的参数。两种类型都必须是模板参数。哪个参数应该放在前面？清单 56-15 展示了 `to_string` 的最新版本，它现在接受两个模板参数：字符串类型和对象类型。

清单 56-15. 改进 `to_string` 的调用接口

`#include <ostream> // 用于 << 运算符`

`#include <sstream> // 用于 ostringstream`

`template<class String, class T>`

`String to_string(T const& obj)`

`{`

`std::basic_ostringstream<typename String::value_type`,

`typename String::traits_type> out{};`

`out << obj;`

`return out.str();`

`}`

还记得探索 53 中的 `typename` 吗？编译器不知道 `String::value_type` 命名的是一个类型。`basic_ostringstream` 的特化可以将其声明为任何东西。`typename` 关键字告诉编译器你知道这个名称代表一个类型。调用这种形式的 `to_string` 很简单。

`to_string<std::string>(42);`

这种形式似乎在灵活性和易用性之间取得了最佳平衡。但我们能否增加一些格式化灵活性？我们应该添加宽度和填充字符吗？字段对齐？十六进制或八进制？如果 `to_string` 接受 `std::ios_base::fmtflags` 作为参数，并且调用者可以指定任何格式化标志，那会怎样？默认值应该是什么？清单 56-16 展示了作者过度设计时会发生什么。

清单 56-16. 让 `to_string` 过于复杂

`#include <ios>`

`#include <ostream> // 用于 << 运算符`

`#include <sstream> // 用于 ostringstream`

`template<class String, class T>`

`String to_string(T const& obj`,

`std::ios_base::fmtflags flags = std::ios_base::fmtflags{}`,

`int width = 0`,

`char fill = ' ')`

`{`

`std::basic_ostringstream<typename String::value_type`,

`typename String::traits_type> out{};`

`out.flags(flags);`

`out.width(width);`

`out.fill(fill);`

`out << obj;`

`return out.str();`

`}`

清单 56-17 展示了一些调用这种形式 `to_string` 的示例。

清单 56-17. 调用 `to_string`

`#include <iostream>`

`#include "to_string.hpp"`

`int main()`

`{`

`std::cout << to_string<std::string>(42, std::ios_base::hex) << '\n';`

`std::cout << to_string<std::string>(42.0, std::ios_base::scientific, 10) << '\n';`

`std::cout << to_string<std::string>(true, std::ios_base::boolalpha) << '\n';`

`}`

你应该看到以下输出：

> `2a` `4.200000e+01` `true`

至此，第 3 部分结束。是时候做一个项目了。



