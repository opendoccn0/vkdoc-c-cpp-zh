# 22. 使用算法

摘要

到目前为止，你对标准算法的使用仅限于少数几次 `copy` 调用、偶尔使用 `sort` 等。主要的限制在于，许多更有趣的算法要求你提供一个函数才能完成有用的工作。本次探索将着眼于这些更高级的算法。此外，我们还会重新审视一些你已经熟悉的算法，向你展示它们如何以更高级的方式被使用。

到目前为止，你对标准算法的使用仅限于少数几次 `copy` 调用、偶尔使用 `sort` 等。主要的限制在于，许多更有趣的算法要求你提供一个函数才能完成有用的工作。本次探索将着眼于这些更高级的算法。此外，我们还会重新审视一些你已经熟悉的算法，向你展示它们如何以更高级的方式被使用。

## 数据转换

你阅读和编写的几个程序都有一个共同主题：复制一个数据序列（例如 `vector` 或 `string`），并对每个元素应用某种转换（转换为小写、将数组中的值加倍等）。标准算法 `transform` 非常适合对序列中的元素应用任意复杂的转换。

例如，回顾清单 10-5，它将数组中的所有值加倍。清单 22-1 展示了一种使用 `transform` 编写相同程序的新方法。

清单 22-1. 调用 `transform` 将函数应用于数组的每个元素

`#include <algorithm>`

`#include <iostream>`

`#include <iterator>`

`#include <vector>`

`int times_two(int i)`

`{`

`return i * 2;`

`}`

`int main()`

`{`

`std::vector<int> data{};`

`std::copy(std::istream_iterator<int>(std::cin)`,

`std::istream_iterator<int>()`,

`std::back_inserter(data));`

`std::transform(data.begin(), data.end(), data.begin(), times_two);`

`std::copy(data.begin(), data.end()`,

`std::ostream_iterator<int>(std::cout, "\n"));`

`}`

`transform` 函数接受四个参数：前两个指定输入范围（作为起始迭代器和末尾后一个迭代器），第三个参数是一个写入迭代器，最后一个参数是函数名。与其他算法一样，`transform` 在 `<algorithm>` 头文件中声明。

关于第三个参数，像往常一样，你有责任确保输出序列有足够的空间来容纳转换后的数据。在此例中，转换后的数据会覆盖原始数据，因此输出范围的起始点与输入范围的起始点相同。第四个参数只是函数名，你必须在源文件中提前声明或定义该函数。在此示例中，该函数接受一个 `int` 参数并返回一个 `int`。`transform` 函数的一般规则是：其参数类型必须与输入类型匹配，即读取迭代器所引用元素的类型；返回值必须与输出类型匹配，即结果迭代器所引用元素的类型。`transform` 算法会对输入范围内的每个元素调用一次该函数，并将函数返回的值复制到输出范围。

重写单词计数程序要稍微困难一些。回顾清单 20-3，`sanitize` 函数通过移除非字母字符并将所有大写字母转换为小写来转换字符串。C++ 标准库的目的并非提供无数个涵盖所有编程场景的函数，而是提供你构建自己函数所需的工具，从而解决你的问题。因此，你无法在标准库中找到一个能同时完成复制、转换和过滤的单一算法。相反，你可以组合两个标准函数：一个用于转换，一个用于过滤。

然而，另一个复杂之处在于，你知道过滤和转换函数将依赖于区域设置。现在，通过将你选择的区域设置设为全局区域设置来解决这个问题。方法是调用 `std::local::global`，并将一个区域设置对象作为唯一参数传递。使用默认构造函数创建的 `std::locale` 对象会使用全局区域设置，因此，在你的程序将所选区域设置设为全局区域设置后，你可以轻松地通过 `std::locale{}` 来浸入流或以其他方式访问所选区域设置。任何函数都可以使用全局区域设置，而无需传递 `locale` 对象。清单 22-2 演示了如何重写清单 20-3，将全局区域设置设为本地区域设置，然后在程序的其余部分使用全局区域设置。

清单 22-2. 设置全局区域设置的新 `main` 函数

`#include <iomanip>`

`#include <iostream>`

`#include <locale>`

`#include <map>`

`#include <string>`

`typedef std::map<std::string, int> count_map; ///< 将单词映射到计数`



`typedef count_map::value_type count_pair; ///< 单词与计数的键值对`

`typedef std::string::size_type str_size; ///< 字符串大小类型`

`/** 通过注入全局语言环境来初始化 I/O 流。`

`* 使用此函数可将流注入本地语言环境。C++ 初始时会将流注入经典语言环境。`

`*/`

`void initialize_streams()`

`{`

`std::cin.imbue(std::locale{});`

`std::cout.imbue(std::locale{});`

`}`

`/** 查找映射中最长的键。`

`* @param map 待搜索的映射`

`* @returns @p map 中最长键的大小`

`*/`

`str_size get_longest_key(count_map const& map)`

`{`

`str_size result{0};`

`for (auto pair : map)`

`if (pair.first.size() > result)`

`result = pair.first.size();`

`return result;`

`}`

`/** 打印单词、计数和换行符。保持列对齐。`

`* 与其繁琐地测量所有计数的量级再确定所需列数，`

`* 不如直接为计数列使用一个足够大的值。`

`* @param pair 单词/计数键值对`

`* @param longest 最长键的大小；将所有键填充至此大小`

`*/`

`void print_pair(count_pair const& pair, str_size longest)`

`{`

`int const count_size{10}; // 打印计数的位数`

`std::cout << std::setw(longest) << std::left << pair.first <<`

`std::setw(count_size) << std::right << pair.second << '\n';`

`}`

`/** 以整齐的列打印结果。`

`* @param counts 所有计数的映射`

`*/`

`void print_counts(count_map counts)`

`{`

`str_size longest{get_longest_key(counts)};`

`// 遍历每个单词/计数键值对...`

`for (count_pair pair: counts)`

`print_pair(pair, longest);`

`}`

`/** 通过仅保留字母字符来净化字符串。`

`* @param str 原始字符串`

`* @return 净化后的字符串副本`

`*/`

`std::string sanitize(std::string const` `&` `str)`

`{`

`std::string result{};`

`for (char c : str)`

`if (std::isalnum(c, std::locale{}))`

`result.push_back(std::tolower(c, std::locale{}));`

`return result;`

`}`

`/** 统计标准输入中唯一单词的主程序。 */`

`int main()`

`{`

`// 将全局语言环境设置为本地语言环境。`

`std::locale::global(std::locale{""});`

`initialize_streams();`

`count_map counts{};`

`// 从标准输入读取单词，并统计每个单词出现的次数。`

`std::string word{};`

`while (std::cin >> word)`

`{`

`std::string copy{sanitize(word)};`

`// 该"单词"可能全是标点符号，因此副本可能为空。`

`// 不要统计空字符串。`

`if (not copy.empty())`

`++counts[copy];`

`}`

`print_counts(counts);`

`}`

现在是时候重写 `sanitize` 函数以利用算法了。使用 `transform` 将字符转换为小写。使用 `remove_if` 从字符串中剔除非字母字符。`remove_if` 算法会为序列中的每个元素调用一个函数。如果该函数返回 true，`remove_if` 就会从序列中移除该元素——嗯，大致如此。

C++ 中迭代器工作方式的一个奇特副作用是，`remove_if` 函数实际上并不会从序列中擦除任何元素。相反，它会重新排列元素，并返回一个指向保留元素末尾下一个位置的迭代器。然后你可以调用 `erase` 成员函数来删除被移除的元素，或者确保你的函数能跟踪序列新的逻辑末尾。

图 22-1 通过字符串的"之前"和"之后"视图，展示了 `remove_if` 的工作原理。请注意，`remove_if` 函数不会改变字符串的大小，但新末尾之后的字符是无意义的，它们是垃圾数据。

![A978-1-4302-6194-0_22_Fig1_HTML.jpg](img/A978-1-4302-6194-0_22_Fig1_HTML.jpg)

图 22-1.

从序列中移除元素

查看清单 22-3，了解 `remove_if` 在代码中如何工作。

清单 22-3. 通过转换来净化字符串

`/** 测试是否为非字母字符。`

`* @param ch 待测试的字符`

`* @return 如果 @p ch 不是构成单词的字符，则返回 true`

`*/`

`bool non_letter(char ch)`

`{`

`return not std::isalnum(ch, std::locale());`

`}`

`/** 转换为小写。`

`* 通过先转换为大写再转换为小写，使用规范形式。`

`* @param ch 待测试的字符`

`* @return 转换为小写后的字符`

`*/`

`char lowercase(char ch)`

`{`

`return std::tolower(ch, std::locale());`

`}`

`/** 通过仅保留字母字符来净化字符串。`

`* @param str 原始字符串`

`* @return 净化后的字符串副本`

`*/`

`std::string sanitize(std::string str)`

`{`

`// 从字符串中移除所有非字母字符，然后擦除它们。`

`str.erase(std::remove_if(str.begin(), str.end(), non_letter)`,

`str.end());`

`// 将字符串的剩余部分转换为小写。`

`std::transform(str.begin(), str.end(), str.begin(), lowercase);`

`return str;`

`}`

`erase` 成员函数接受两个迭代器作为参数，并擦除该范围内的所有元素。`remove_if` 函数返回一个指向新 `string` 末尾下一个位置的迭代器，这也意味着它指向了待擦除元素的第一个位置。将 `str.end()` 作为范围终点传递给 `erase`，即可指示它删除所有被移除的元素。

移除/擦除惯用法在 C++ 中很常见，因此你应该习惯看到它。标准库中有几个类似移除的函数，它们的工作方式都相同。需要一点时间来适应这种方法，但一旦你习惯了，就会发现它非常易用。



## 谓词

`non_letter` 函数就是一个谓词的例子。谓词是返回 `bool` 类型结果的函数。这类函数在标准库中有许多用途。

例如，`sort` 函数按升序对值进行排序。如果你想按降序排序数据呢？`sort` 函数允许你提供一个谓词来比较元素。这个排序谓词（称之为 `pred`）必须满足以下条件：

*   `pred(a, a)` 必须为 `false`（一个常见错误是实现 `<=` 而不是 `<`，这违反了此要求）。
*   如果 `pred(a, b)` 为 `true`，且 `pred(b, c)` 为 `true`，那么 `pred(a, c)` 也必须为 `true`。
*   参数类型必须与待排序的元素类型匹配。
*   返回类型必须是 `bool` 或 C++ 能自动转换为 `bool` 的类型。

如果你不提供谓词，`sort` 会默认使用 `<` 运算符。

编写一个谓词，用于比较两个整数以实现降序排序。

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

编写一个程序来测试你的函数。它工作正常吗？________________

将你的解决方案与清单 22-4 进行比较。

清单 22-4. 降序排序

`#include <algorithm>`

`#include <iostream>`

`#include <iterator>`

`#include <vector>`

`/** 用于降序排序的谓词。 */`

`int descending(int a, int b)`

`{`

  `return a > b;`

`}`

`int main()`

`{`

  `std::vector<int> data{};`

  `data.insert(data.begin(), std::istream_iterator<int>(std::cin)`,

                            `std::istream_iterator<int>());`

  `std::sort(data.begin(), data.end(), descending);`

  `std::copy(data.begin(), data.end(), std::ostream_iterator<int>(std::cout, "\n"));`

`}`

`sort` 使用的默认比较方式（`<` 运算符）是整个标准库中比较的标准。标准库对所有可排序的内容都使用 `<` 作为排序函数。例如，`map` 使用 `<` 来比较键。`lower_bound` 函数（你在探索 13 中使用过）使用 `<` 运算符执行二分查找。

在处理有序值（例如 map 或二分查找）时，标准库甚至使用 `<` 来比较对象是否相等。（非固有排序的算法和容器则使用 `==` 来判断两个对象是否相等。）为了测试两个元素 `a` 和 `b` 是否相同，这些库函数会使用 `a < b` 和 `b < a`。如果两个比较结果都是 `false`，那么 `a` 和 `b` 必定相同，用 C++ 术语来说，就是等价。如果你提供了一个比较谓词（`pred`），那么当 `pred(a, b)` 为 `false` 且 `pred(b, a)` 为 `false` 时，库会认为 `a` 和 `b` 是等价的。

修改你的降序排序程序（或清单 22-4），使用 `==` 作为比较运算符。你预期会发生什么？

*   _____________________________________________________________
*   _____________________________________________________________

用各种输入运行这个新程序。实际发生了什么？

*   _____________________________________________________________
*   _____________________________________________________________

你的预期正确吗？________________

等价性测试被破坏了，因为 `descending(a,a)` 的结果是 `true`，而不是 `false`。由于谓词不能正常工作，`sort` 无法保证正常工作，甚至根本无法工作。结果是未定义的。每当你编写谓词时，请确保比较是严格的（即，你可以编写一个有效的等价性测试），并且传递性成立（如果 `a < b` 且 `b < c`，那么 `a < c` 也应为 `true`）。



## 其他算法

标准库中包含的实用算法数量之多，本书无法一一涵盖，但本节我将花些时间，至少向您介绍其中一部分。请参考全面的语言参考文档，以了解其他算法。

让我们通过寻找回文来探索算法。回文是指正读反读都一样的单词或短语，忽略标点符号，例如：

> Madam, I’m Adam.

程序通过调用 `getline` 函数一次读取一行文本。该函数从输入流中读取数据到字符串，遇到分隔符时停止。默认分隔符是 `'\n'`，因此它读取一行文本。它不会跳过开头或结尾的空白字符。

第一步是移除非字母字符，但您已经知道如何操作。

下一步是测试结果字符串是否为回文。`reverse` 函数会反转一个范围（例如字符串中的字符）内元素的顺序。

`equal` 函数比较两个序列，判断它们是否相同。它接受第一个范围的两个迭代器，以及第二个范围的起始迭代器。它假设两个范围大小相同，并逐个元素进行比较，适用于任何类型的序列。在本例中，比较必须不区分大小写，因此需要提供一个谓词，将所有文本转换为规范形式后再进行比较。

开始编写程序吧。简单的网络搜索就能找到一些有趣的回文来测试您的程序。如果无法访问网络，请尝试以下示例：

*   Eve
*   Deed
*   Hannah
*   Leon saw I was Noel

如果您需要一些提示，以下是我的建议：

*   编写一个名为 `is_palindrome` 的函数，该函数接受一个字符串作为参数，并返回一个 `bool` 值。
*   该函数使用 `remove_if` 函数来清理字符串。
*   不过，无需删除被移除的元素。相反，保存 `remove_if` 返回的结束迭代器，并用它代替 `str.end()`。
*   定义一个名为 `rev` 的新字符串，它是清理后字符串的副本。仅通过取到 `remove_if` 返回的迭代器为止的部分，来复制测试字符串中所需的部分。
*   接下来，调用 `reverse`。
*   编写一个谓词 `is_same_char`，用于在将两个字符都转换为大写再转换为小写后进行比较。
*   调用 `equal` 函数，以 `same_char` 作为其谓词，将原始字符串与反转后的副本进行比较。
*   `main` 程序将全局区域设置为本地区域设置，并将输入和输出流与新的全局区域设置关联。
*   `main` 程序调用 `getline(std::cin, line)`，直到该函数返回 `false`（表示错误或文件结束），然后对每一行调用 `is_palindrome`。

清单 22-5 展示了我完成的程序版本。

**清单 22-5. 测试回文**

`#include <algorithm>`

`#include <iostream>`

`#include <iterator>`

`#include <locale>`

`#include <string>`

`/** 测试是否为非字母字符。`

`* @param ch 要测试的字符`

`* @return 如果 @p ch 不是字母，则返回 true`

`*/`

`bool non_letter(char ch)`

`{`

`return not std::isalpha(ch, std::locale());`

`}`

`/** 转换为小写。`

`* 通过先转换为大写，再转换为小写，使用规范形式。`

`* @param ch 要测试的字符`

`* @return 转换为小写后的字符`

`*/`

`char lowercase(char ch)`

`{`

`return std::tolower(ch, std::locale());`

`}`

`/** 不区分大小写地比较两个字符。 */`

`bool is_same_char(char a, char b)`

`{`

`return lowercase(a) == lowercase(b);`

`}`

`/** 判断 @p str 是否为回文。`

`* 仅测试字母字符。空格和标点符号不计入。`

`* 空字符串不是回文，因为那太简单了。`

`* @param str 要测试的字符串`

`* @return 如果 @p str 正读反读相同，则返回 true`

`*/`

`bool is_palindrome(std::string str)`

`{`

`std::string::iterator end{std::remove_if(str.begin(), str.end(), non_letter)};`

`std::string rev{str.begin(), end};`

`std::reverse(rev.begin(), rev.end());`

`return not rev.empty() and std::equal(str.begin(), end, rev.begin(), is_same_char);`

`}`

`int main()`

`{`

`std::locale::global(std::locale{""});`

`std::cin.imbue(std::locale{});`

`std::cout.imbue(std::locale{});`

`std::string line{};`

`while (std::getline(std::cin, line))`

`if (is_palindrome(line))`

`std::cout << line << '\n';`

`}`

在大型程序中，谓词或转换函数可能声明在远离其使用位置的地方。通常，一个谓词只使用一次。为此谓词单独定义一个函数，会使程序更难理解。阅读代码的人必须通读所有代码，以确保该谓词确实只在一个地方被调用。如果 C++ 能提供一种方法，让我们在使用谓词的地方直接编写它，从而避免这些问题，那就太好了。请阅读下一节探索，了解如何在 C++ 11 中实现这一点。

