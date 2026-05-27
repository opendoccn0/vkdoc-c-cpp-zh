# 1. 磨砺你的工具

摘要

在开始探索 C++ 领域之前，你需要准备一些基本工具：文本编辑器、C++ 编译器、链接器和调试器。你可以单独获取这些工具，也可以使用捆绑包，通常它们会与集成开发环境（IDE）打包在一起。无论你使用何种平台、操作系统以及预算如何，都有丰富的选择。

在开始探索 C++ 领域之前，你需要准备一些基本工具：文本编辑器、C++ 编译器、链接器和调试器。你可以单独获取这些工具，也可以使用捆绑包，通常它们会与集成开发环境（IDE）打包在一起。无论你使用何种平台、操作系统以及预算如何，都有丰富的选择。

如果你正在上课，老师会提供工具或指定要使用的工具。如果你在一个已经使用 C++ 的组织工作，你可能希望使用其现有的工具，以便熟悉它们并掌握其正确用法。如果你需要自行获取工具，请查看本书的网站 [`http://cpphelp.com/exploring/`](http://cpphelp.com/exploring/)。工具的版本和质量变化太快，无法以印刷形式提供详细信息，因此你可以在网站上找到最新的建议。以下部分提供了一些通用建议。

## 雷的建议

C++ 是世界上使用最广泛的编程语言之一，仅次于 C（取决于你如何衡量“广泛使用”）。因此，针对多种硬件和软件环境，以及各种价位，都有丰富的 C++ 工具可供选择。

你可以选择命令行工具（在 UNIX 和类 UNIX 环境中尤其流行），也可以选择 IDE（它将所有工具整合到一个图形用户界面（GUI）中）。选择你觉得最舒适的风格即可。你的程序不会关心你用什么工具来编辑、编译和链接它们。

### 微软 Windows

如果你使用微软 Windows，我推荐微软的 Visual Studio（请确保你使用的是最新版本）。在我撰写本文时，最新版本是 Visual Studio 2012。如果你想要免费选项，可以从微软网站下载 Visual Studio Express（在 [`http://cpphelp.com`](http://cpphelp.com) 查找当前链接），或者选择开源解决方案，下载 MinGW，它是流行的 GNU 编译器在 Windows 上的移植版本。

请注意，C++/CLI 与 C++ 不同。它是微软为帮助将 C++ 集成到 .NET 环境而发明的一种语言。这就是为什么他们选择了一个包含 C++ 的名称，就像 C++ 的名称源自 C 一样。正如 C++ 是与 C 不同的语言一样，C++/CLI 也是与 C++ 不同的语言。本书涵盖标准 C++，不涉及其他内容。如果你决定使用 Visual Studio，请注意使用 C++，而不是 C++/CLI 或托管 C++（C++/CLI 的前身）。

Visual Studio 包含许多对于你学习 C++ 的核心任务来说并不重要的小玩意、装饰品和零碎物件。也许你在工作中需要使用 ATL、MFC 或 .NET，但就目前而言，你可以忽略所有这些。你只需要 C++ 编译器和标准库。

如果你更喜欢自由（言论自由）的解决方案，GNU 编译器套件在 Windows 上也可用。选择 Cygwin 发行版（它包含一个近乎完整的类 UNIX 环境），或者选择 MinGW（它体积小得多，可能更容易管理）。在这两种情况下，你都能获得一个优秀的 C++ 编译器和库。本书的网站（ [`www.apress.com/9781430261933`](http://www.apress.com/9781590597491) ）提供了安装和使用这些工具的有用提示链接。

### Macintosh OS X

Apple 提供了一个免费的 IDE，名为 Xcode（请参阅 [`http://cphelp.com`](http://cphelp.com) 上的链接），它包含了来自 LLVM 编译器基础设施项目的 clang C++ 编译器。这是一个优秀的 C++ 编译器，Apple 还为其捆绑了一个优秀的 C++ 标准库。

### 其他用户

我推荐 GNU 编译器套件（GCC）。其 C++ 编译器称为 g++。Linux 和 BSD 发行版通常附带整个 GCC 套件，包括 g++，但你可能需要安装必要的开发包。请确保你使用的是最新版本。

一些硬件供应商（Oracle、HP 等）提供专门针对其硬件的商业编译器。这些编译器可能提供比 GCC 更好的优化，但可能不如 GCC 那样符合 C++ 标准。至少在完成本书练习的过程中，我推荐使用 GCC。如果你已经安装了供应商的编译器，并且不想再费心安装另一个编译器，那么请继续使用供应商的编译器。但是，如果它无法处理本书中的某个示例，请准备好安装 GCC。

如果你使用的是 Intel 硬件平台，Intel 的编译器非常出色，并且对非商业用途免费。请访问本书网站获取当前链接。

如果你想使用 IDE，可以从 Eclipse、NetBeans、KDevelop、Anjuta 等中选择（请访问 [`http://cpphelp.com`](http://cpphelp.com) 获取最新列表）。

## 阅读文档

既然你已经有了工具，请花些时间阅读产品文档——尤其是“入门”部分。真的，我是认真的。寻找教程和其他快速介绍，它们将帮助你快速上手你的工具。如果你使用的是 IDE，你尤其需要知道如何创建简单的命令行项目。

IDE 通常要求你在实际编写 C++ 程序之前创建一个项目、工作区或其他某种框架或包装器。你必须知道如何操作，而我无法帮助你，因为每个 IDE 都不同。如果你可以选择项目模板，请选择“控制台”、“命令行”、“终端”、“C++ 工具”或类似名称的项目。

你花了多少时间阅读编译器和其它工具的文档？________________

这个时间是太多、太少，还是刚刚好？________________

C++ 语言遵循国际标准。每个编译器（或多或少）都遵循该标准，但也会加入一些非标准的扩展。这些扩展对于某些项目可能很有用，甚至是必需的，但对于本书，你必须确保只使用标准 C++。大多数编译器可以关闭其扩展。即使你之前没有阅读过文档，现在也请阅读，以找出需要启用哪些选项才能编译标准 C++，并且只编译标准 C++。

记下这些选项，以备将来参考。

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

你可能遗漏了一些选项；它们可能比较晦涩。为了帮助你，表 1-1 列出了 Microsoft Visual C++、g++ 和 clang 所需的命令行编译器选项。本书网站为其他一些流行的编译器提供了建议。如果你使用的是 IDE，请查看项目选项或属性以找到等效设置。

表 1-1. 标准 C++ 的编译器选项

| 编译器 | 选项 |
| --- | --- |
| Visual C++ 命令行 | `/EHsc /Za` |
| Visual C++ IDE | 启用 C++ 异常，禁用语言扩展 |
| g++ | `-pedantic -std=c++11` |
| clang/llvm | `-pedantic -std=c++11` |

## 你的第一个程序

现在你已经准备好了工具，是时候开始了。启动你最喜欢的文本编辑器或 C++ IDE，创建你的第一个项目或新建一个文件。将这个文件命名为 `list0101.cpp`，这是“清单 1-1”的缩写。C++ 程序有几种流行的文件扩展名。我喜欢使用 `.cpp`，其中的 p 代表“plus”。其他常见的扩展名还有 `.cxx` 和 `.cc`。有些编译器将 `.C`（大写 C）识别为 C++ 文件扩展名，但我不建议使用它，因为它很容易与 C 程序的默认扩展名 `.c`（小写 c）混淆。许多桌面环境不区分文件名的大小写，这进一步加剧了问题。选择你喜欢的扩展名并坚持使用。输入清单 1-1 中的代码。（有一个例外：你可以从本书网站下载所有代码清单。清单 1-1 就是这个例外。我希望你习惯在文本编辑器中输入 C++ 代码。）

清单 1-1. 你的第一个 C++ 程序

```
/// 按字母顺序对标准输入进行排序。
/// 读取文本行，排序，并将结果打印到标准输出。
/// 如果命令行指定了文件名，则从该文件读取。否则，从标准输入读取。
/// 整个输入存储在内存中，因此不要对超出可用 RAM 的输入文件尝试此操作。
#include <algorithm>
#include <fstream>
#include <iostream>
#include <iterator>
#include <string>
#include <vector>

void read(std::istream& in, std::vector<std::string>& text)
{
    std::string line;
    while (std::getline(in, line))
        text.push_back(line);
}
```

```markdown
`int main(int argc, char* argv[])`

`{`

`// 第 1 部分：将整个输入读入 text。如果命令行指定了文件名，则读取该文件。`

`// 否则，读取标准输入。`

`std::vector<std::string> text; ///< 在此存储文本行`

`if (argc < 2)`

`read(std::cin, text);`

`else`

`{`

`std::ifstream in(argv[1]);`

`if (not in)`

`{`

`std::perror(argv[1]);`

`return EXIT_FAILURE;`

`}`

`read(in, text);`

`}`

`// 第 2 部分：对文本进行排序。`

`std::sort(text.begin(), text.end());`

`// 第 3 部分：打印排序后的文本。`

`std::copy(text.begin(), text.end(),`

`std::ostream_iterator<std::string>(std::cout, "\n"));`

`}`

毫无疑问，这段代码对你来说有些晦涩难懂。这没关系。这个练习的目的不是理解 C++，而是确保你能正确使用你的工具。注释描述了程序的功能，这是一个简单的排序工具。我本可以从一个简单的“Hello, world”类型程序开始，但那只会触及语言和库的一小部分。这个程序稍微复杂一些，能更好地揭示工具可能存在的安装或其他问题。

现在回去仔细检查你的源代码。确保你输入的所有内容都正确无误。

你真的仔细检查过程序了吗？________________

你发现需要纠正的拼写错误了吗？________________

人非圣贤，孰能无过，拼写错误并不可耻。我们都会犯这种错误。回去重新检查你的程序。

现在编译你的程序。如果你使用的是 IDE，请找到“编译”或“生成”按钮或菜单项。如果你使用的是命令行工具，请确保也链接了程序。出于历史（或滑稽）原因，像 `g++` 这样的 UNIX 工具通常生成一个名为 `a.out` 的可执行程序。你应该将其重命名为更有用的名称，或者使用 `-o` 选项来指定输出文件名。表 1-2 展示了 Visual C++、`g++` 和 `clang` 的示例命令行。

**表 1-2. 编译 `list0101.cpp` 的示例命令行**

| 编译器     | 命令行                                                                                             |
| :--------- | :------------------------------------------------------------------------------------------------- |
| Visual C++ | `cl /EHsc /Za list0101.cpp`                                                                        |
| g++        | `g++ -o list0101 -pedantic -std=c++11 list0101.cpp`                                                |
| Clang      | `clang++ -o list0101 -pedantic -std=c++11 list0101.cpp`                                            |

如果你从编译器收到任何错误，这意味着你在输入源代码时犯了错误；编译器、链接器或 C++ 库未正确安装；或者编译器、链接器或库不符合 C++ 标准，因此不适合与本书一起使用。请再三检查你是否正确输入了文本。如果你确信错误在于工具而非你本人，请检查出版日期。如果工具早于 2011 年，请立即丢弃它们。它们早于标准，因此，根据定义，它们不可能符合标准。编译器供应商一直在努力确保他们的工具符合最新标准，但这需要时间。直到 2013 年，我们才看到真正实现了足够多的 C++ 11 标准以使其可用的编译器。

如果所有方法都失败了，请尝试一套不同的工具。下载 GCC 或 Visual Studio Express 的当前版本。你可能需要为本书使用这些工具，即使你在工作中必须使用一些陈旧、生锈的老工具。

成功编译是一回事，成功执行又是另一回事。如何调用程序取决于操作系统。在 GUI 环境中，你需要一个控制台或终端窗口，以便在其中输入命令行。你可能需要输入可执行文件的完整路径，或者仅输入程序名称——同样，这取决于你的操作系统。当你运行程序时，它会从标准输入流读取文本，这意味着无论你输入什么，程序都会读取。然后，你需要通过按下表示文件结束的神奇按键来通知程序输入完毕。在大多数类 UNIX 操作系统上，按 `Control+D`。在 Windows 上，按 `Control+Z`。

从 IDE 运行控制台应用程序有时会很棘手。如果你不小心，IDE 可能会在你看到任何输出之前关闭程序窗口。你必须确保窗口保持可见。有些 IDE（例如 Visual Studio 和 KDevelop）会自动为你执行此操作，在关闭窗口前要求你按最后的 `Enter` 键。

如果 IDE 没有自动保持窗口打开，并且你找不到任何保持窗口打开的选项或设置，你可以通过在程序的右花括号或调试器允许设置断点的最近语句上设置断点来强制解决这个问题。

知道如何运行程序是一回事；知道输入什么数字以便有效测试程序是另一回事。你将如何测试 `list0101` 以确保其正确运行？

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

好了，开始测试吧。程序运行正确吗？________________

看，这很容易，不是吗？你应该尝试几种不同的输入序列。完全不输入任何内容运行程序。尝试输入一行文本。尝试输入两行已经按顺序排列的文本，以及两行逆序排列的文本。尝试输入大量按顺序排列的文本。尝试输入大量随机顺序的文本。尝试输入逆序排列的文本。

在结束本次探索之前，我还有一项练习。这次，源文件更复杂。它是由一位专业特技程序员编写的。即使有成年人监督，也不要尝试阅读此程序。不要试图理解这个程序。最重要的是，不要模仿此程序中使用的编程风格。这个练习不是为你准备的，而是为你的工具准备的。其目的是看看你的编译器能否正确编译此程序，以及你的库实现是否包含标准库的必要部分。这对编译器来说并不是一次严酷的折磨测试，但它确实涉及了一些高级 C++ 特性。

所以，根本不用费心去读那段代码。只需从本书网站下载文件 `list0102.cpp`，然后尝试用你的工具编译并链接它。（我在这里列出完整的程序代码，只是为了方便那些上网不便的读者。）如果你的编译器无法正确编译并运行清单 1-2，那么你必须更换它（指的是你的编译器，而不是这个程序）。在初期的课程中，你或许还能勉强应付，但到了本书末尾，你将编写一些相当复杂的程序，届时你需要一个能够胜任此任务的编译器。（顺便说一句，清单 1-2 的功能与清单 1-1 几乎完全相同。）

**清单 1-2. 测试你的编译器**

```cpp
/// Sort the standard input alphabetically.
/// Read lines of text, sort them, and print the results to the standard output.
/// If the command line names a file, read from that file. Otherwise, read from
/// the standard input. The entire input is stored in memory, so don’t try
/// this with input files that exceed available RAM.
///
/// Comparison uses a locale named on the command line, or the default, unnamed
/// locale if no locale is named on the command line.
#include <algorithm>
#include <cstdlib>
#include <fstream>
#include <initializer_list>
#include <iostream>
#include <locale>
#include <string>
#include <vector>

template<class C>
struct text : std::basic_string<C>
{
    text() : text{""} {}
    text(char const* s) : std::basic_string<C>(s) {}
    text(text&&) = default; text(text const&) = default;
    text& operator=(text const&) = default;
```
```

```
text& operator=(text&&) = default;
};

/// Read lines of text from @p in to @p iter. Lines are appended to @p iter.
/// @param in the input stream
/// @param iter an output iterator
template<class Ch>
auto read(std::basic_istream<Ch>& in) -> std::vector<text<Ch>>
{
    std::vector<text<Ch>> result;
    text<Ch> line;
    while (std::getline(in, line))
        result.push_back(line);
    return result;
}

/// Main program.
int main(int argc, char* argv[])
try
{
    // Throw an exception if an unrecoverable input error occurs, e.g.,
    // disk failure.
    std::cin.exceptions(std::ios_base::badbit);
    // Part 1\. Read the entire input into text. If the command line names a file,
    // read that file. Otherwise, read the standard input.
    std::vector<text<char>> text; ///< Store the lines of text here
    if (argc < 2)
        text = read(std::cin);
    else
    {
        std::ifstream in(argv[1]);
        if (not in)
        {
            std::perror(argv[1]);
            return EXIT_FAILURE;
        }
        text = read(in);
    }
    // Part 2\. Sort the text. The second command line argument, if present,
    // names a locale, to control the sort order. Without a command line
    // argument, use the default locale (which is obtained from the OS).
    std::locale const& loc{ std::locale(argc >= 3 ? argv[2] : "") };
    std::collate<char> const& collate( std::use_facet<std::collate<char>>(loc) );
    std::sort(text.begin(), text.end(),
        &collate
        {
            return collate.compare(a.data(), a.data()+a.size(),
                b.data(), b.data()+b.size()) < 0;
        }
    );
    // Part 3\. Print the sorted text.
    for (auto const& line : text)
        std::cout << line << '\n';
}
catch (std::exception& ex)
{
    std::cerr << "Caught exception: " << ex.what() << '\n';
    std::cerr << "Terminating program.\n";
    std::exit(EXIT_FAILURE);
}
catch (...)
{
    std::cerr << "Caught unknown exception type.\nTerminating program.\n";
    std::exit(EXIT_FAILURE);
}
```

我逮到你偷看了。尽管我警告过你，你还是试图阅读源代码，对吧？请记住，我故意用复杂的方式编写这个程序，就是为了测试你的工具。当你读完这本书时，你将能够阅读并理解这个程序。更重要的是，你将能够更简单、更清晰地编写它。然而，在学会跑之前，你必须先学会走。一旦你熟练掌握了你的工具，就可以开始学习 C++ 了。下一个探索将以一堂阅读课开始你的旅程。