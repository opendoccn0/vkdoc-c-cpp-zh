# 24. 重载函数名

**摘要**

在 C++ 中，多个函数可以具有相同的名称，前提是这些函数的参数数量不同或参数类型不同。对多个函数使用相同的名称称为重载，这在 C++ 中很常见。

在 C++ 中，多个函数可以具有相同的名称，前提是这些函数的参数数量不同或参数类型不同。对多个函数使用相同的名称称为重载，这在 C++ 中很常见。



## 重载

所有编程语言都在不同层面上使用了重载。例如，大多数语言使用 `+` 进行整数加法和浮点数加法。有些语言，如 Pascal，对整数除法（`div`）和浮点数除法（`/`）使用不同的运算符，但其他语言，如 C 和 Java，则使用相同的运算符（`/`）。

C++ 将重载更进一步，允许你重载自己的函数名。明智地使用重载可以大大降低程序的复杂性，并使程序更易于阅读和理解。

例如，C++ 从标准 C 库中继承了几个计算绝对值的函数：`abs` 接受一个 `int` 参数；`fabs` 接受一个浮点参数；`labs` 接受一个长整型参数。

注意

不必担心我尚未涵盖这些其他类型。就本次讨论而言，重要的是它们与 `int` 不同。下一次探索将开始更详细地研究它们，所以请耐心等待。

C++ 也有自己的复数类型 `complex`，它有自己的绝对值函数。然而，在 C++ 中，它们都有相同的名称 `std::abs`。为不同类型使用不同的名称只会扰乱思维空间，对代码的清晰度毫无贡献。

仅举一例，`sort` 函数有两种重载形式：

`std::sort(start, end);`

`std::sort(start, end, compare);`

第一种形式按升序排序，使用 `<` 运算符比较元素；第二种形式通过调用 `compare` 来比较元素。重载出现在标准库的许多其他地方。例如，当你创建一个 `locale` 对象时，你可以通过不传递参数来复制全局 locale：

`std::isalpha('X', std::locale{});`

或者通过传递一个空字符串参数来创建一个本地 locale 对象：

`std::isalpha('X', std::locale{""});`

重载函数很容易，那么为什么不直接开始呢？编写一组函数，全部命名为 `print`。它们都具有 `void` 返回类型，并接受各种参数。

*   一个接受 `int` 作为参数。它将参数打印到标准输出。
*   另一个接受两个 `int` 参数。它将第一个参数打印到标准输出，并使用第二个参数作为字段宽度。
*   另一个接受一个 `vector<int>` 作为第一个参数，后跟三个 `string` 参数。打印第一个 `string` 参数，然后打印 `vector` 的每个元素（通过调用 `print`），元素之间打印第二个 `string` 参数，`vector` 之后打印第三个 `string` 参数。如果 `vector` 为空，则仅打印第一个和第三个 `string` 参数。
*   另一个具有与 `vector` 形式相同的参数，但还接受一个 `int` 作为每个 `vector` 元素的字段宽度。

编写一个程序，使用这些 `print` 函数打印向量。将你的函数和程序与清单 24-1 中的进行比较。

**清单 24-1. 使用重载函数打印向量**

`#include <algorithm>`

`#include <iostream>`

`#include <iterator>`

`#include <string>`

`#include <vector>`

`void print(int i)`

`{`

  `std::cout << i;`

`}`

`void print(int i, int width)`

`{`

  `std::cout.width(width);`

  `std::cout << i;`

`}`

`void print(std::vector<int> const& vec,`

    `int width`

    `std::string const& prefix,`

    `std::string const& separator,`

    `std::string const& postfix)`

`{`

  `std::cout << prefix;`

  `bool print_separator{false};`

  `for (auto x : vec)`

  `{`

    `if (print_separator)`

      `std::cout << separator;`

    `else`

      `print_separator = true;`

    `print(x, width);`

  `}`

  `std::cout << postfix;`

`}`

`void print(std::vector<int> const& vec,`

    `std::string const& prefix,`

    `std::string const& separator,`

    `std::string const& postfix)`

`{`

  `print(vec, 0, prefix, separator, postfix);`

`}`

`int main()`

`{`

  `std::vector<int> data{ 10, 20, 30, 40, 100, 1000, };`

  `std::cout << "columnar data:\n";`

  `print(data, 10, "", "\n", "\n");`

  `std::cout << "row data:\n";`

  `print(data, "{", ", ", "}\n");`

`}`

C++ 库经常使用重载。例如，你可以通过调用 `vector` 的 `resize` 成员函数来更改其大小。你可以传递一个或两个参数：第一个参数是 `vector` 的新大小。如果你传递第二个参数，它是在新大小大于旧大小时用于新元素的值。

`data.resize(10);    // 如果旧大小 < 10，新元素使用默认值 0`

`data.resize(20, -42); // 如果旧大小 < 20，新元素使用 -42`

库编写者经常使用重载，但应用程序程序员使用得较少。通过编写以下函数来练习编写库：

### bool is_alpha(char ch)

如果 `ch` 是全局 locale 中的字母字符，则返回 `true`；否则返回 `false`。

### bool is_alpha(std::string const& str)

如果 `str` 仅包含全局 locale 中的字母字符，则返回 `true`；如果任何字符不是字母，则返回 `false`。如果 `str` 为空，则返回 `true`。

### char to_lower(char ch)

在可能的情况下将 `ch` 转换为小写后返回；否则返回 `ch`。使用全局 locale。

### std::string to_lower(std::string str)

返回 `str` 的副本，该副本的内容已逐个字符转换为小写。逐字复制任何无法转换为小写的字符。

### char to_upper(char ch)

在可能的情况下将 `ch` 转换为大写后返回；否则返回 `ch`。使用全局 locale。



### std::string to_upper(std::string str)

返回 `str` 的一份副本，其中每个字符依次被转换为大写。任何无法转换为大写的字符都会被原样复制。

将你的解决方案与我的进行比较，我的方案如清单 24-2 所示。

清单 24-2 以库编写者的方式重载函数

`#include <algorithm>`

`#include <iostream>`

`#include <locale>`

`bool is_alpha(char ch)`

`{`

`return std::isalpha(ch, std::locale{});`

`}`

`bool is_alpha(std::string const& str)`

`{`

`for (char ch : str)`

`if (not is_alpha(ch))`

`return false;`

`return true;`

`}`

`char to_lower(char ch)`

`{`

`return std::tolower(ch, std::locale{});`

`}`

`std::string to_lower(std::string str)`

`{`

`for (char& ch : str)`

`ch = to_lower(ch);`

`return str;`

`}`

`char to_upper(char ch)`

`{`

`return std::toupper(ch, std::locale{});`

`}`

`std::string to_upper(std::string str)`

`{`

`for (char& ch : str)`

`ch = to_upper(ch);`

`return str;`

`}`

`int main()`

`{`

`std::string str{};`

`while (std::cin >> str)`

`{`

`if (is_alpha(str))`

`std::cout << "alpha\n";`

`else`

`std::cout << "not alpha\n";`

`std::cout << "lower: " << to_lower(str) << "\nupper: " << to_upper(str) << '\n';`

`}`

`}`

在热情洋溢地赞美了标准算法（如 `transform`）的实用性之后，我转身又写了自己的循环。如果你尝试使用标准算法，我赞赏你的努力，并为误导了你而道歉。

如果你想将一个重载函数传递给标准算法，编译器必须能够分辨出你实际指的是哪个重载函数。由于一些相当复杂的原因，编译器难以理解如下情况：

`std::string to_lower(std::string str)`

`{`

`std::transform(str.begin(), str.end(), str.begin(), to_lower);`

`return str;`

`}`

因为 `to_lower` 被重载了，编译器不知道你指的是哪个 `to_lower`。C++ 有办法帮助编译器理解你的意图，但这涉及一些看起来不太美观的代码，我宁愿你暂时先避开它。如果你真的坚持要折磨自己，可以看看能正常工作的代码，但不要试图绞尽脑汁去理解它。

`std::string to_lower(std::string str)`

`{`

`std::transform(str.begin(), str.end(), str.begin(),`

`static_cast<char (*)(char)>(to_lower));`

`return str;`

`}`

如果你仔细观察 `to_upper` 和 `to_lower`，会发现一些与其他类似函数不同的技巧。你能发现它们吗？如果能，它们是什么？

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

基于范围的 for 循环使用了引用！就像按引用传递的函数参数一样，声明

`char& ch`

是对范围内某个字符的引用。因此，对 `ch` 赋值会改变字符串中的字符。注意，`auto` 也可以声明引用。如果范围内的每个元素都很大，你应该使用引用来避免不必要的复制。如果你不需要修改元素，请使用 `const` 引用，如下所示：

`for (auto const& big_item : container_full_of_big_things)`

另一个异常之处在于，`to_lower` 和 `to_upper` 的字符串版本并未使用 `const` 引用，而是将普通的 `string` 作为参数。这意味着参数是按值传递的，这反过来又意味着编译器会在将参数传递给函数时安排复制该字符串。函数需要这个副本，因此这种技巧有助于编译器生成复制参数的最优代码，并且为你省去了编写函数时的一个步骤。这是一个小技巧，但很有用。这个技巧在本书后面会特别有用——所以不要忘记它。

`is_alpha` 字符串函数不会修改其参数，因此它可以接受一个 `const` 引用。

重载的一个常见用途是为不同类型重载函数，包括不同的整数类型，例如长整型。下一次探索将研究这些其他类型。

