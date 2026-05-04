# 42. 函数对象

摘要

类在 C++ 程序中有许多许多用途。本探索介绍了一种用类替代函数的强大用法。这种编程风格对于标准算法尤其有用。

类在 C++ 程序中有许多许多用途。本探索介绍了一种用类替代函数的强大用法。这种编程风格对于标准算法尤其有用。



## 函数调用运算符

第一步是了解一个不寻常的“运算符”——函数调用运算符，它能让对象像函数一样运作。重载该运算符的方式与其他运算符相同。其名称为 `operator()`。它可以接受任意数量的参数，并拥有任何返回类型。清单 42-1 展示了 `generate_id` 类的另一个迭代版本（上次见于清单 41-5），这次用函数调用运算符替换了 `next()` 成员函数。在此例中，该函数没有参数，因此第一组空括号是运算符名称，第二组空括号是空的参数列表。

**清单 42-1. 将 `generate_id` 重写为使用函数调用运算符**

`#ifndef GENERATE_ID_HPP_`

`#define GENERATE_ID_HPP_`

`/// 用于生成唯一 ID 编号的类。`

`class generate_id`

`{`

`public:`

  `generate_id() : counter_{0} {}`

  `long operator()();`

`private:`

  `short counter_;`

  `static short prefix_;`

  `static short const max_counter_{32767};`

`};`

`#endif`

清单 42-2 展示了函数调用运算符（以及需要定义的 `prefix_`）的实现。

**清单 42-2. `generate_id` 函数调用运算符的实现**

`#include "generate_id.hpp"`

`short generate_id::prefix_{1};`

`long generate_id::operator()()`

`{`

  `if (counter_ == max_counter_)`

    `counter_ = 0;`

  `else`

    `++counter_;`

  `return static_cast<long>(prefix_) * (max_counter_ + 1) + counter_;`

`}`

要使用函数调用运算符，必须先声明一个该类类型的对象，然后将对象名当作函数名使用。向该对象传递参数的方式与普通函数相同。编译器会将对象名用作函数，并调用函数调用运算符。清单 42-3 展示了一个示例程序，它使用 `generate_id` 函数调用运算符为新的图书馆作品生成 ID 代码。（还记得探索 38 中的 `work` 类吗？将 `work` 及其派生类收集到一个文件中，添加必要的 `#include` 指令和包含守卫。将结果文件命名为 `library.hpp`。或者从本书网站下载完整的 `library.hpp`。）假设 `int_to_id` 将整数标识转换为 `work` 所需的字符串格式，而 `accession` 将 `work` 派生对象添加到图书馆的数据库中。

**清单 42-3. 使用 `generate_id` 对象的函数调用运算符**

`#include <iostream>`

`#include "generate_id.hpp"`

`#include "library.hpp"`

`bool get_movie(std::string& title, int& runtime)`

`{`

  `std::cout << "电影标题: ";`

  `if (not std::getline(std::cin, title))`

    `return false;`

  `std::cout << "时长（分钟）: ";`

  `if (not (std::cin >> runtime))`

    `return false;`

  `return true;`

`}`

`int main()`

`{`

  `generate_id gen{};           // 创建一个 ID 生成器`

  `std::string title{};`

  `int runtime{};`

  `while (get_movie(title, runtime))`

  `{`

    `movie m(int_to_id(gen()), title, runtime);`

    `accession(m);`

  `}`

`}`

## 函数对象

函数对象或仿函数是重载了函数调用运算符的类类型的对象。非正式地，程序员有时也将该类称为“函数对象”，但实际函数对象是用该类类型定义的变量。

C++ 03 程序经常使用仿函数，但 C++ 11 引入了 lambda 表达式，后者更易于读写。（还记得探索 23 中的 lambda 表达式吗？）那么，仿函数提供了哪些 lambda 表达式所缺乏的功能呢？为了回答这个问题，请考虑以下问题。

假设你需要一个包含递增整数的向量。例如，大小为 10 的向量应包含值 1, 2, 3, ..., 8, 9, 10。`std::generate` 算法接受一个迭代器范围，并为范围内的每个元素调用一个函数或仿函数，将仿函数的结果赋给连续的元素。编写一个 lambda 表达式，用作 `std::generate` 的最后一个参数。（通过将所需大小传递给构造函数来构造特定大小的向量。记得使用圆括号而不是花括号来调用正确的构造函数。）将你的解决方案与清单 42-4 中的方案进行比较。

**清单 42-4. 生成连续整数的主程序**

`#include <algorithm>`

`#include <vector>`

`int main()`

`{`

`std::vector<int> vec(10);`

`int state;`

`std::generate(vec.begin(), vec.end(), [&state]() { return ++state; });`

`}`

好吧，这很简单，但解决方案不够通用。lambda 表达式无法在其他地方重用。它需要 `state` 变量，并且每个状态变量只能有一个这样的 lambda 表达式。你能想到一种编写 lambda 表达式的方法，使得你可以拥有多个生成器，每个生成器都有自己的状态吗？用 lambda 表达式实现这一点要困难得多，但用仿函数却很容易。编写一个仿函数类来生成连续整数，以便该仿函数可以与 `generate` 算法一起使用。将类命名为 `sequence`。构造函数接受两个参数：第一个指定序列的初始值，第二个是增量。每次调用函数调用运算符时，它返回当前生成的值，然后递增该值，该值将是下次调用函数调用运算符时返回的值。清单 42-5 展示了主程序。将你的解决方案写在单独的文件 `sequence.hpp` 中，仅使用内联函数（这样你就不必编译单独的 `sequence.cpp` 源文件）。

**清单 42-5. 生成连续整数的主程序**

`#include <algorithm>`

`#include <iostream>`

`#include <iterator>`

`#include <vector>`

`#include "sequence.hpp"`

`int main()`

`{`

`int size{};`

`std::cout << "你想要多少个整数？ ";`

`std::cin >> size;`

`int first{};`

`std::cout << "第一个整数是什么？ ";`

`std::cin >> first;`

`int step{};`

`std::cout << "连续整数之间的间隔是多少？ ";`

`std::cin >> step;`

`std::vector<int> data(size);`

`// 生成整数以填充向量。`

`std::generate(data.begin(), data.end(), sequence(first, step));`

`// 打印生成的整数，每行一个。`

`std::copy(data.begin(), data.end(),`

`std::ostream_iterator<int>(std::cout, "\n"));`

`}`

将你的解决方案与清单 42-6 中我的方案进行比较。

**清单 42-6. `sequence.hpp` 文件**

`#ifndef SEQUENCE_HPP_`

`#define SEQUENCE_HPP_`

`/// 生成一个整数序列。`

`class sequence`

`{`

`public:`

`/// 构造仿函数。`

`/// @param start 生成器返回的第一个值`

`/// @param step 每次调用时递增的值`

`sequence(int start, int step ) : value_{start}, step_{step} {}`

`sequence(int start) : sequence{start, 1} {}`

`sequence() : sequence{0} {}`

`/// 返回序列中的当前值，并递增该值。`

`int operator()()`

`{`

`int result(value_);`

`value_ = value_ + step_;`

`return result;`

`}`

`private:`

`int value_;`

`int const step_;`

`};`

`#endif`

`generate` 算法有一个伙伴 `generate_n`，它通过一个指向范围起始的迭代器和一个表示范围大小的整数来指定输入范围。下一个探索将研究此算法以及其他几个有用的算法。



