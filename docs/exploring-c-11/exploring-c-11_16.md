# 16. 类型同义词

摘要

使用像 `std::vector<std::string>::size_type` 或 `std::map<std::string, int>::iterator` 这样的类型可能很笨拙，容易出错，并且输入和阅读起来都很烦人。幸运的是，C++ 允许你为笨拙的类型定义简短的同义词。你还可以使用类型同义词为泛型类型提供有意义的名称。（标准库中有不少后一种类型的同义词。）这些同义词通常被称为 typedef，因为你用来声明它们的关键字是 `typedef`。

使用像 `std::vector<std::string>::size_type` 或 `std::map<std::string, int>::iterator` 这样的类型可能很笨拙，容易出错，并且输入和阅读起来都很烦人。幸运的是，C++ 允许你为笨拙的类型定义简短的同义词。你还可以使用类型同义词为泛型类型提供有意义的名称。（标准库中有不少后一种类型的同义词。）这些同义词通常被称为 typedef，因为你用来声明它们的关键字是 `typedef`。

## typedef 声明

C++ 从 C 继承了 `typedef` 的基本语法和语义，所以你可能已经熟悉这个关键字。如果是这样，请耐心等待我让其他读者跟上进度。

`typedef` 的思想是为另一种类型创建一个同义词或别名。创建类型同义词有两个令人信服的理由。

*   它们为长类型名创建简短的同义词。例如，你可能想使用 `count_iter` 作为 `std::map<std::string,int>::iterator` 的类型同义词。
*   它们创建助记同义词。例如，一个程序可能声明 `height` 作为 `int` 的同义词，以强调 `height` 类型的变量存储高度值。这些信息有助于人类读者理解程序。

`typedef` 声明的基本语法类似于定义变量，只是你以 `typedef` 关键字开头，并且类型同义词的名称取代了变量名的位置。

`typedef std::map<std::string,int>::iterator count_iter;`

`typedef int height;`

重新审视清单 15-4，并通过使用 `typedef` 声明来简化程序。将你的结果与清单 16-1 进行比较。

**清单 16-1. 单词计数，一个使用 `typedef` 的简洁程序**

`#include <iomanip>`

`#include <iostream>`

`#include <map>`

`#include <string>`

`int main()`

`{`

  `std::map<std::string, int> counts{};`

  `typedef std::map<std::string,int> count_map;`

  `typedef count_map::iterator count_iterator;`

  `// 从标准输入读取单词，并统计每个单词出现的次数。`

  `std::string word{};`

  `while (std::cin >> word)`

    `++counts[word];`

  `count_iterator the{counts.find("the")};`

  `if (the == counts.end())`

    `std::cout << "\"the\": not found\n";`

  `else if (the->second == 1)`

    `std::cout << "\"the\": occurs " << the->second << " time\n";`

  `else`

    `std::cout << "\"the\": occurs " << the->second << " times\n";`

`}`

我喜欢这个程序的新版本。在这个小程序中，这是一个微小的差异，但它让我们能够继续使用通用初始化，同时保持清晰和可读性。

## 常见的 typedef

正如你已经看到的，标准库大量使用了 typedef。例如，`std::vector<int>::size_type` 是一个整数类型的 typedef。你不知道是哪个整数类型（C++ 有好几种，你将在探索 25 中了解），这也没关系。你只需要知道，如果你想在变量中存储大小或索引，`size_type` 就是要使用的类型。

很可能，`size_type` 是 `std::size_t` 的 typedef，而 `std::size_t` 本身也是一个 typedef。`std::size_t` 这个 typedef 是适合表示大小的整数类型的同义词。特别是，C++ 有一个运算符 `sizeof`，它返回类型或对象的大小（以字节为单位）。`sizeof` 的结果是 `std::size_t` 类型的整数，但编译器编写者可以选择如何实现 `sizeof` 和 `std::size_t`。

注意

“字节”被定义为 `char` 类型的大小。因此，根据定义，`sizeof(char)` == 1。其他类型的大小取决于实现。在大多数流行的桌面工作站上，`sizeof(int)` == 4，但 2 和 8 也是可能的候选值。



## 类型别名

另一种声明 `typedef` 的方式是使用 `using` 关键字。这种类型声明风格被称为类型别名。例如：

`using height = int;`

`using count_map = std::map<std::string, int>;`

类型别名的含义与 `typedef` 完全相同。它们只是同一概念的两种不同语法。有些人认为类型别名更易读，因为你要声明的名称位于前面，而不是隐藏在 `typedef` 声明中。

这简短而精炼，不是吗？现在你可以回到统计单词的问题上。这个程序存在一些可用性缺陷。

你能想到哪些改进单词统计程序的方法？

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

我首先想到的是以下两点：

*   忽略标点符号。
*   忽略大小写差异。

为了实现这些额外功能，你需要学习更多 C++ 知识。例如，C++ 标准库提供了函数来测试字符是否为标点、数字、大写字母、小写字母等。下一节探索将从更深入地研究字符开始。

