# 43. 实用算法

摘要

标准库包含一系列函数（库中称之为算法），用于简化许多涉及对数据范围重复应用操作的编程任务。数据可以是对象的容器、容器的一部分、从输入流读取的值，或任何其他可以用迭代器表示的对象序列。我在适当的地方介绍过一些算法。本次探索将深入探讨一些最实用的算法。

标准库包含一系列函数（库中称之为算法），用于简化许多涉及对数据范围重复应用操作的编程任务。数据可以是对象的容器、容器的一部分、从输入流读取的值，或任何其他可以用迭代器表示的对象序列。我在适当的地方介绍过一些算法。本次探索将深入探讨一些最实用的算法。

## 搜索

标准算法包含多种搜索方式，分为两大类：线性搜索和二分搜索。线性搜索会检查范围内的每个元素，从第一个开始，依次检查后续元素，直到到达末尾（或搜索因成功而结束）。二分搜索要求元素按升序排序，使用 `<` 运算符，或根据自定义谓词（即返回布尔结果的函数、函数对象或 lambda 表达式）进行排序。

### 线性搜索算法

最基本的线性搜索是 `find` 函数。它在只读迭代器范围内搜索某个值。它返回一个迭代器，指向范围内第一个匹配的元素。如果 `find` 找不到匹配项，则返回结束迭代器的副本。清单 43-1 展示了其使用示例。该程序将整数读入向量，搜索值 42，如果找到，则将该元素改为 0。

**清单 43-1. 搜索整数**

`#include <algorithm>`

`#include <iostream>`

`#include "data.hpp"`

`int main()`

`{`

`intvector data{};`

`read_data(data);`

`write_data(data);`

`auto iter(std::find(data.begin(), data.end(), 42));`

`if (iter == data.end())`

`std::cout << "Value 42 not found\n";`

`else`

`{`

`*iter = 0;`

`std::cout << "Value 42 changed to 0:\n";`

`write_data(data);`

`}`

`}`

清单 43-2 展示了 `data.hpp` 文件，它提供了一些用于处理整数向量的实用工具。本次探索中的大多数示例都会 `#include` 这个文件。

**清单 43-2. 支持整数数据的 `data.hpp` 文件**

`#ifndef DATA_HPP_`

`#define DATA_HPP_`

`#include <algorithm>`

`#include <iostream>`

`#include <iterator>`

`#include <vector>`

`/// 整数向量的便捷简写。`

`typedef std::vector<int> intvector;`

`/// intvector 迭代器的便捷简写。`

`typedef intvector::iterator intvec_iterator;`

`/// 从标准输入读取一系列整数到 @p data 中，`

`/// 过程中会覆盖 @p data 原有的内容。`

`/// @param[in,out] data 一个整数向量`

`inline void read_data(intvector& data)`

`{`

`data.clear();`

`data.insert(data.begin(), std::istream_iterator<int>(std::cin),`

`std::istream_iterator<int>());`

`}`

`/// 将一个整数向量写入标准输出。将所有值写在一行上，`

`/// 用单个空格分隔，并用花括号括起来，`

`/// 例如：{ 1 2 3 }。`

`/// @param data 一个整数向量`

`inline void write_data(intvector const& data)`

`{`

`std::cout << "{ ";`

`std::copy(data.begin(), data.end(),`

`std::ostream_iterator<int>(std::cout, " "));`

`std::cout << "}\n";`

`}`

`#endif`

与 `find` 算法配套的是 `find_if`。`find_if` 不是搜索匹配的值，而是接受一个谓词函数或函数对象（从现在开始，我将用“函数对象”来指代自由函数、函数对象或 lambda 表达式）。它对范围内的每个元素调用该函数对象，直到函数对象返回 `true`（或任何可以自动转换为 `true` 的值，例如非零数值）。如果函数对象从未返回 true，则 `find_if` 返回结束迭代器。

每个搜索算法都有两种形式。第一种使用运算符比较项目（线性搜索用 `==`，二分搜索用 `<`）。第二种形式使用调用者提供的函数对象来代替运算符。对于大多数算法，函数对象是算法的额外参数，因此编译器可以区分这两种形式。在少数情况下，两种形式接受相同数量的参数，库会使用不同的名称，因为编译器无法以其他方式区分它们。在这些情况下，函数对象形式会在名称后添加 `_if`，例如 `find` 和 `find_if`。

假设你想搜索一个整数向量，不是搜索单个值，而是搜索落在某个范围内的任何值。你可以编写一个自定义谓词来测试硬编码的范围，但更实用的解决方案是编写一个通用的函数对象，将整数与任何范围进行比较。通过将范围限制作为参数传递给构造函数来使用此函数对象。这最好实现为自由函数、函数对象还是 lambda 表达式？________________________ 因为它必须存储状态，我建议编写一个函数对象。



当你需要搜索特定值时，lambda 表达式很合适，但如果你想编写一个能存储界限的通用比较器，仿函数会更简单。请编写 `intrange` 仿函数。其构造函数接受两个 `int` 参数。函数调用运算符接受一个 `int` 参数。如果该参数落在构造函数指定的闭区间内，则返回 true，否则返回 false。

清单 43-3 展示了我对 `intrange` 的实现。作为额外功能，我决定允许调用者以任意顺序指定区间边界。这样，如果调用者试图使用无意义的区间（例如 [10, 0]），我就能巧妙地避免错误检查和错误处理的问题。

**清单 43-3. 用于生成特定范围内整数的仿函数 `intrange`**

`#ifndef INTRANGE_HPP_`

`#define INTRANGE_HPP_`

`#include <algorithm>`

`/// 检查一个整数是否位于闭区间内。`

`class intrange`

`{`

`public:`

`inline intrange(int low, int high);`

`inline bool operator()(int test) const;`

`private:`

`int const low_;`

`int const high_;`

`};`

`/// 构造一个整数区间。`

`/// 如果参数顺序错误，`

`/// 则交换它们以得到正确顺序。`

`/// @param low 闭区间的下界`

`/// @param high 闭区间的上界`

`inline intrange::intrange(int low, int high)`

`: low_{std::min(low, high)}, high_{std::max(low, high)}`

`{}`

`/// 检查一个值是否位于闭区间内。`

`/// @param test 要测试的值`

`inline bool intrange::operator()(int test)`

`const`

`{`

`return test >= low_ and test <= high_;`

`}`

`#endif`

`std::min` 函数的 `<` 运算符形式接受两个参数并返回较小的那个。`std::max` 函数也接受两个参数并返回较大的那个。这两个函数都使用 `<` 运算符来比较它们的参数。与其他算法一样，你可以调用这两个函数的仿函数形式，并传入一个比较仿函数来替代 `<` 运算符。前两个参数的类型必须相同，返回类型与参数类型匹配。`mixmax` 函数返回一个 `std::pair`（在探险 15 中介绍），包含最小值和最大值。

编写一个测试程序，从标准输入读取整数，然后使用 `find_if` 和 `intrange` 来查找第一个位于区间 [10, 20] 内的值。将你的解决方案与清单 43-4 中的我的方案进行比较。

**清单 43-4. 使用 `find_if` 和 `intrange` 查找位于区间内的整数**

`#include <algorithm>`

`#include <iostream>`

`#include "data.hpp"`

`#include "intrange.hpp"`

`int main()`

`{`

`intvector data{};`

`read_data(data);`

`write_data(data);`

`auto iter(std::find_if(data.begin(), data.end(), intrange{10, 20}));`

`if (iter == data.end())`

`std::cout << "未找到 [10,20] 区间内的值\n";`

`else`

`std::cout << "值 " << *iter << " 在区间 [10,20] 内。\n";`

`}`

接下来的几个示例会生成随机数据并对数据应用算法。标准库有一个功能丰富且复杂的库用于生成伪随机数。该库的细节超出了本书的范围。只有数学爱好者才应该深入研究 `<random>` 头文件的细节。为了方便起见，清单 43-5 展示了 `randomint.hpp` 头文件，它定义了 `randomint` 类，该类在调用者提供的区间内生成随机整数。

**清单 43-5. 生成随机整数**

`#ifndef RANDOMINT_HPP_`

`#define RANDOMINT_HPP_`

`#include <algorithm>`

`#include <random>`

`/// 在区间内生成均匀分布的随机整数。`

`class randomint`

`{`

`public:`

`typedef std::default_random_engine::result_type result_type;`

`/// 构造一个随机数生成器，用于生成区间 [<tt>low</tt>, <tt>high</tt>] 内的数字。`

`/// 如果 @p low > @p high，则交换这两个值。`

`randomint(result_type low, result_type high)`

`// std::random_device 使用系统相关的随机性生成方式`

`// 来为伪随机数生成器提供种子。`

`: prng_{std::random_device{}()},`

`distribution_{std::min(low, high), std::max(low, high)}`

`{}`

`/// 生成下一个随机数。`

`result_type operator()()`

`{`

`return distribution_(prng_);`

`}`

`private:`

`// 实现定义的伪随机数生成器`

`std::default_random_engine prng_;`

`// 将随机数映射到均匀分布。`

`std::uniform_int_distribution<result_type> distribution_;`

`};`

`#endif`

`search` 函数与 `find` 类似，不同之处在于它搜索匹配的子区间。也就是说，你提供一个要搜索的迭代器范围和一个要匹配的迭代器范围。`search` 算法查找第一个与整个匹配范围相等的元素序列。清单 43-6 展示了一个简单的程序，它生成一个包含 0 到 9 范围内随机整数的大向量，然后搜索与 π 的前四位数字匹配的子区间。

**清单 43-6. 查找与 π 的前四位数字匹配的子区间**

`#include <algorithm>`

`#include <cstdlib>`

`#include <iostream>`

`#include <iterator>`

`#include <vector>`

`#include "data.hpp"`

`#include "randomint.hpp"`

`int main()`

`{`

`intvector pi{ 3, 1, 4, 1 };`

`intvector data(10000);`

`// randomint 仿函数生成区间 [0, 9] 内的随机数。`

`std::generate(data.begin(), data.end(), randomint{0, 9});`

`auto iter(std::search(data.begin(), data.end(), pi.begin(), pi.end()));`

`if (iter == data.end())`

`std::cout << "整数范围内不包含圆周率的数字。\n";`

`else`

`{`

`std::cout << "和圆周率一样简单：";`

`std::copy(iter, iter+pi.size(), std::ostream_iterator<int>(std::cout, " "));`

`std::cout << '\n';`

`}`

`}`



### 二分查找算法

`map`容器按排序顺序存储其元素，因此你可以使用任意二分查找算法，但`map`也提供了成员函数，这些函数能够利用对`map`内部结构的访问权限，从而提供更优的性能。因此，二分查找算法通常用于顺序容器（如`vector`），前提是你知道其中包含已排序的数据。如果输入范围未正确排序，则结果未定义：你可能得到错误答案；程序可能崩溃；甚至可能发生更糟糕的情况。

`binary_search`函数仅测试已排序范围是否包含特定值。默认情况下，仅使用`<`运算符比较值。`binary_search`的另一种形式接受一个比较函数对象作为额外参数来执行比较。

**名称的含义是什么？**

`find`函数对单个元素执行线性搜索。`search`函数对匹配的连续元素序列执行线性搜索。那么为什么`binary_search`不叫`binary_find`呢？另一方面，`find_end`搜索值范围中最右侧的匹配项，那它为什么不叫`search_end`呢？`equal`函数与`equal_range`完全不同，尽管它们的名称相似。

C++标准委员会尽力为算法名称应用统一规则，例如，对接受函数对象参数但无法重载的函数附加`_if`后缀，但它在许多名称上遇到了一些历史遗留限制。这对你而言意味着必须随时备好参考资料。不要仅凭函数名来判断其功能，而应在决定使用哪个函数之前，阅读该函数的功能描述及其实现方式。

`lower_bound`函数与`binary_search`类似，区别在于它返回一个迭代器。该迭代器指向该值的首次出现位置，或者，如果你想将该值插入范围并保持排序顺序，则指向该值应属的位置。`upper_bound`函数与`lower_bound`类似，区别在于它返回一个迭代器，该迭代器指向你可以插入该值并保持排序顺序的最后一个位置。如果找到了该值，则意味着`upper_bound`指向该值在范围中最后一次出现位置的下一个位置。换句话说，范围`lower_bound`, `upper_bound`)是已排序范围中该值所有出现位置的子范围。与任何范围一样，如果`lower_bound == upper_bound`，则结果范围为空，这意味着该值不在搜索范围内。

清单 43-7 展示了清单 43-1 的一个变体，它对整数向量进行排序，并使用`lower_bound`执行二分查找来搜索一个值。

**清单 43-7. 使用二分查找搜索整数**

`#include <algorithm>`

`#include <iostream>`

`#include "data.hpp"`

`int main()`

`{`

`intvector data{};`

`read_data(data);`

`std::sort(data.begin(), data.end());`

`write_data(data);`

`intvec_iterator iter{std::lower_bound(data.begin(), data.end(), 42)};`

`if (iter == data.end())`

`std::cout << "未找到值 42\n";`

`else`

`{`

`*iter = 0;`

`std::cout << "值 42 已更改为 0:\n";`

`write_data(data);`

`}`

`}`

只更改了两行：添加了一行来对向量排序，并将`find`改为`lower_bound`。为了更好地理解`lower_bound`和`upper_bound`的实际工作原理，编写一个测试程序会很有帮助。该程序从用户处读取一些整数到向量中，对向量排序，并清除标准输入（`std::cin.clear()`）的 I/O 状态位，以便你可以输入一些测试值。然后程序反复向用户请求整数，并使用`lower_bound`和`upper_bound`搜索每个值。为了帮助你准确理解这些函数返回的内容，可以调用`distance`函数来确定迭代器在向量中的位置，如下所示：

`intvec_iterator iter{std::lower_bound(data.begin(), data.end(), 42)};`

`std::cout << "42 的索引是 " << std::distance(data.begin(), iter) << '\n';`

`distance`函数（在`<iterator>`中声明）接受一个迭代器范围，并返回该范围内的元素数量。返回类型是迭代器的`difference_type`，它只是一个整数类型，尽管具体类型（例如`int`或`long int`）取决于实现。

编写测试程序。然后使用以下示例输入运行程序：

`9 4 2 1 5 4 3 6 2 7 4`

程序应打印出排序后的向量是什么？

*   _____________________________________________________________

在表[43-1 中填入每个值的预期下界和上界。然后运行程序检查你的答案。

**表 43-1. 二分查找函数测试结果**

| 值 | 预期下界 | 预期上界 | 实际下界 | 实际上界 |
| --- | --- | --- | --- | --- |
| `3` |   |   |   |   |
| `4` |   |   |   |   |
| `8` |   |   |   |   |
| `0` |   |   |   |   |
| `10` |   |   |   |   |

将你的测试程序与清单 43-8 中的我的程序进行比较。

**清单 43-8. 探索`lower_bound`和`upper_bound`函数**

`#include <algorithm>`

`#include <iostream>`

`#include <vector>`

`#include "data.hpp"`

`int main()`

`{`

`intvector data{};`

`read_data(data);`

`std::sort(data.begin(), data.end());`

`write_data(data);`

`std::cin.clear();`

`int test{};`

`while (std::cin >> test)`

`{`

`intvec_iterator lb{std::lower_bound(data.begin(), data.end(), test)};`

`intvec_iterator ub{std::upper_bound(data.begin(), data.end(), test)};`

`std::cout << "下界 = " << std::distance(data.begin(), lb) << '\n' <<`

`"上界 = " << std::distance(data.begin(), ub) << '\n';`

`}`

`}`

当你需要同一范围的下界和上界时，可以调用`equal_range`，它返回一个迭代器`pair`。`pair`的`first`成员是下界，`second`成员是上界。

其他有用的线性函数包括`count`，它接受一个迭代器范围和一个值，并返回该值在范围中出现的次数。其对应函数`count_if`接受一个谓词而不是一个值，并返回谓词返回 true 的次数。

还有三个算法具有共同模式。它们将一个谓词应用于范围内的每个元素，并返回一个`bool`。

*   `all_of(first, last, predicate)` 如果对于范围[`first`, `last`]中的每个元素，`predicate(element)`都返回 true，则返回 true。
*   `any_of(first, last, predicate)` 如果对于范围[`first`, `last`]中的至少一个元素，`predicate(element)`返回 true，则返回 true。
*   `none_of(first, last, predicate)` 如果对于范围[`first`, `last`]中的每个元素，`predicate(element)`都返回 false，则返回 true。

你已经看到`min`如何返回两个值中的最小值。它有一个伙伴`min_element`，它接受一个迭代器范围，并返回该范围内最小值的迭代器。`max_element`同理。你可以猜到`minmax_element`返回什么：一个包含范围内最小值和最大值迭代器的`pair`。这三个函数都有常见的重载形式：一种使用`<`运算符，另一种接受一个额外的比较谓词参数。

与所有其他算法不同，`min`、`max`和`minmax`还有一种形式，它接受一个用花括号括起来的值列表，并返回这些值的最小值、最大值或两者。这些是唯一接受单个花括号括起来的列表作为单个参数的算法。唯一的限制是所有值必须具有相同类型。例如，以下代码

`int a{1}, b{2}, c{3};`

`int smallest{ std::min({ a, b, c }) };`

等价于使用迭代器的传统风格

`int a{1}, b{2}, c{3};`

`std::vector<int> tmp{ a, b, c};`

`int smallest{ *std::min_element(tmp.begin(), tmp.end()) };`



## 比较

要检查两个范围是否相等，即它们包含相同的值，可以调用 `equal` 算法。该算法接受第一个范围的起始迭代器和末尾后迭代器，以及第二个范围的起始迭代器。你必须确保两个范围具有相同的大小。如果两个范围中的每个元素都相等，则返回 true。如果存在任何不匹配的元素，则返回 false。该函数有两种形式：仅向 `equal` 传递迭代器，它会使用 `==` 运算符比较元素；将比较仿函数作为最后一个参数传递，`equal` 会通过调用该仿函数来比较元素。仿函数的第一个参数来自第一个范围，第二个参数来自第二个范围。

`mismatch` 函数则相反。它比较两个范围，并返回一个指向第一个不匹配元素的迭代器 `std::pair`。`pair` 中的 `first` 成员是指向第一个范围中元素的迭代器，`second` 成员指向第二个范围。如果两个范围相等，则返回值是一个指向末尾迭代器的 `pair`。

`lexicographical_compare` 算法拥有最长的算法名称记录。它比较两个范围，并判断第一个范围是否“小于”第二个范围。它通过逐个元素比较范围来实现这一点。如果范围相等，函数返回 false。如果范围在一个范围的末尾之前都相等，而另一个范围更长，则较短的范围小于较长的范围。如果发现元素不匹配，则包含较小元素的范围就是较小的范围。所有元素都使用 `<` 运算符（或调用者提供的谓词）进行比较，并检查等价性，而非相等性。回想一下，如果以下条件成立，则元素 `a` 和 `b` 是等价的：

`not (a < b) and not (b < a)`

如果将 `lexicographical_compare` 应用于两个字符串，你会得到预期的小于关系，这也解释了其名称的由来。换句话说，如果你用字符串 `"hello"` 和 `"help"` 调用此算法，它会返回 true；如果用 `"help"` 和 `"hello"` 调用，则返回 false；如果用 `"hel"` 和 `"hello"` 调用，则返回 true。

编写一个测试程序，将两个整数序列读入独立的向量中。（记住在读取第一个 `vector` 的数据后清除状态。）然后对这两个范围测试 `equal`、`mismatch` 和 `lexicographical_compare` 函数。请记住，`equal` 和 `mismatch` 要求其输入范围具有相同的大小。你可以通过计算结束迭代器（而不是调用 `end()` 成员函数）来确保只比较较短向量中的元素数量。

`std::equal(data1.begin(),`

`data1.begin() + std::min(data1.size(), data2.size()),`

`data2.begin())`

并非所有迭代器都允许加法，但 `vector` 的迭代器允许。将整数 `n` 加到 `begin()` 上会偏移迭代器，就像你使用 `++` 运算符将其推进了 `n` 次一样。（在下一个探索中了解更多关于迭代器的信息。）

表 43-2 列出了一些建议的输入数据集。

表 43-2.

用于测试比较算法的建议数据集

| 数据集 1 | 数据集 2 |
| --- | --- |
| 1 2 3 4 5 | 1 2 3 |
| 1 2 3 | 1 2 3 4 5 |
| 1 2 3 4 5 | 1 2 4 5 |
| 1 2 3 | 1 2 3 |

将你的测试程序与清单 43-9 中的我的程序进行比较。

清单 43-9. 测试各种比较算法

`#include <algorithm>`

`#include <iostream>`

`#include <vector>`

`#include "data.hpp"`

`int main()`

`{`

`intvector data1{};`

`intvector data2{};`

`read_data(data1);`

`std::cin.clear();`

`read_data(data2);`

`std::cout << "data1: ";`

`write_data(data1);`

`std::cout << "data2: ";`

`write_data(data2);`

`auto data1_end(data1.begin() + std::min(data1.size(), data2.size()));`

`std::cout << std::boolalpha;`

`std::cout << "equal(data1, data2) = " <<`

`equal(data1.begin(), data1_end, data2.begin()) << '\n';`

`auto result(mismatch(data1.begin(), data1_end, data2.begin()));`

`std::cout << "mismatch(data1, data2) = index " <<`

`std::distance(data1.begin(), result.first) << '\n';`

`std::cout << "lex_comp(data1, data2) = " <<`

`std::lexicographical_compare(data1.begin(), data1.end(),`

`data2.begin(), data2.end()) << '\n';`

`}`



## 重排数据

你已经多次见过 `sort` 算法。其他算法同样擅长重排范围内的值。`merge` 算法将两个已排序的输入范围合并为一个输出范围。一如既往，你必须确保输出范围有足够的空间来容纳两个输入范围合并后的全部结果。两个输入范围的大小可以不同，因此 `merge` 接受五个或六个参数：两个用于第一个输入范围，两个用于第二个输入范围，一个用于输出范围的起始位置，以及一个可选参数，用于指定替代 `<` 运算符的函数对象。

`replace` 算法扫描一个输入范围，并将每个出现的旧值替换为新值。替换是就地进行的，因此你使用通常的迭代器对来指定范围，但不需要写入迭代器。`replace_if` 函数类似，但它接受一个谓词而不是旧值。编写一个程序，读取一个整数向量，并将范围 [10, 20] 内所有出现的值替换为 0。重用 `intrange` 函数对象类或编写一个 lambda 表达式。将你的程序与清单 43-10 中的程序进行比较。

**清单 43-10. 使用 `replace_if` 和 `intrange` 将 [10, 20] 内的所有整数替换为 0**

`#include <algorithm>`

`#include "data.hpp"`

`#include "intrange.hpp"`

`int main()`

`{`

`intvector data{};`

`read_data(data);`

`write_data(data);`

`std::replace_if(data.begin(), data.end(), intrange{10, 20}, 0);`

`write_data(data);`

`}`

清单 43-11 展示了使用 lambda 表达式的相同程序。

**清单 43-11. 使用 `replace_if` 和 lambda 表达式将 [10, 20] 内的所有整数替换为 0**

`#include <algorithm>`

`#include "data.hpp"`

`#include "intrange.hpp"`

`int main()`

`{`

`intvector data{};`

`read_data(data);`

`write_data(data);`

`std::replace_if(data.begin(), data.end(),`

`[](int x)`

`{`

`return x >= 10 and x <= 20;`

`},`

`0);`

`write_data(data);`

`}`

一个有趣的算法是 `random_shuffle`，它就地打乱元素，使其随机排序。此函数接受两个参数，指定要打乱的范围。该函数的另一种形式接受三个参数。最后一个参数是一个函数对象，它返回 [0, `n`] 范围内的一个随机数，其中 `n` 是输入范围的大小，或者它可以是标准库中的均匀随机数生成器（类似于清单 43-5 中 `randomint` 使用的生成器）。

使用 `sequence.hpp` 文件（来自清单 42-6）生成一个包含 100 个连续整数的向量。然后将其打乱成随机顺序并打印出来。将你的解决方案与清单 43-12 中的解决方案进行比较。

**清单 43-12. 将整数打乱成随机顺序**

`#include <algorithm>`

`#include "data.hpp"`

`#include "sequence.hpp"`

`int main()`

`{`

`intvector data(100);`

`std::generate(data.begin(), data.end(), sequence{1, 1});`

`write_data(data);`

`std::random_shuffle(data.begin(), data.end());`

`write_data(data);`

`}`

`generate` 算法重复调用一个无参数的函数对象，并将返回值复制到输出范围中。它对范围内的每个元素调用一次该函数对象，覆盖每个元素。`generate_n` 函数接受一个指向范围起始位置的迭代器和一个表示范围大小的整数。然后，它对范围内的每个元素调用一次函数对象（第三个参数），并将返回值复制到该范围中。你有责任确保该范围确实包含那么多元素。要在清单 43-10 中使用 `generate_n` 代替 `generate`，你可以这样写：

`std::generate_n(data.begin(), data.size(), sequence(1, 1));`

如果你不需要对范围内的每个元素都调用函数对象，而是想用同一个值的副本填充一个范围，可以调用 `fill`，传递一对指定范围的迭代器和一个值。该值会被复制到范围内的每个元素中。`fill_n` 函数接受一个起始迭代器和一个整数大小来指定目标范围。

`transform` 算法通过为输入范围内的每个元素调用一个函数对象来修改元素。它将转换后的结果写入一个输出范围，该输出范围可以与输入范围相同，从而实现就地修改。你已经见过这个算法的实际应用，所以我不会在你已知的基础上增加太多内容。该函数有两种形式：一元形式和二元形式。一元形式接受一个输入范围、一个输出范围的起始位置和一个函数对象。它为输入范围内的每个元素调用该函数对象，并将结果复制到输出范围。输出范围可以与输入范围相同，也可以是单独的范围。与所有算法一样，你必须确保输出范围足够大以存储结果。

`transform` 的二元形式接受一个输入范围、第二个输入范围的起始位置（假设其大小与第一个输入范围相同）、一个输出范围的起始位置和一个二元函数对象。该函数对象为输入范围内的每个元素调用；第一个参数来自第一个输入范围，第二个参数来自第二个输入范围。与一元形式一样，该函数将结果复制到输出范围，输出范围可以与任一输入范围相同。请注意，两个输入范围的类型不必相同。

## 复制数据

有些算法是就地操作的，而另一些则将结果复制到输出范围。例如，`reverse` 就地反转元素，而 `reverse_copy` 则保持输入范围不变，并将反转后的元素复制到输出范围。如果某个算法存在复制形式，其名称会附加 `_copy`。（除非它也是函数的谓词形式，在这种情况下，`_if` 会附加在 `_copy` 之后，例如 `replace_copy_if`。）

除了你已经见过多次的普通 `copy` 之外，标准库还提供了 `copy_backward`，它进行复制，但从末尾开始向开头操作，保持原始顺序；`copy_n`，它接受一个范围的起始位置、一个计数和一个写入迭代器；以及 `copy_if`，它类似于 `copy`，但接受一个谓词，并且仅当谓词返回 true 时才复制元素。区分 `copy_backward` 和 `reverse_copy`。后者从输入范围的起始位置开始向末尾操作，但以相反的顺序复制值。

如果你需要移动元素而不是复制它们，请调用 `std::move` 或 `std::move_backward`。这里的 `std::move` 与你在探索 39 中遇到的不同。这个是在 `<algorithm>` 中声明的。与 `copy` 类似，`move` 算法接受两个读取迭代器和一个写入迭代器。它为输入范围内的每个元素调用另一种形式的 `std::move`，将元素移动到输出范围中。

与所有写入输出的算法一样，你有责任确保输出范围足够大，能够处理你写入其中的所有内容。某些标准库的实现提供调试模式来帮助检测违反此规则的情况。如果你的库提供这样的功能，请务必充分利用它。



## 删除元素

最棘手的算法莫过于那些用于“移除”元素的算法。正如你在探索 22 中所学，像 `remove` 这样的算法实际上并不会删除任何东西。相反，它们会重新排列范围内的元素，使得所有待移除的元素都被集中到范围的末尾。然后，你可以决定是使用想要保留的元素子范围，还是通过调用 `erase` 成员函数来擦除这些“已移除”的元素。

`remove` 函数接受一个迭代器范围和一个值，它会移除所有等于该值的元素。你也可以使用带有谓词的 `remove_if` 来移除所有使谓词返回 true 的元素。这两个函数都有对应的复制版本，它们不会重新排列元素，而只是复制那些未被移除的元素：`remove_copy` 复制所有不等于某个特定值的元素，而 `remove_copy_if` 复制所有使谓词返回 false 的元素。

另一个用于移除元素的算法是 `unique`（以及 `unique_copy`）。它接受一个输入范围，并移除所有相邻的重复元素，从而确保范围内的每个元素都是唯一的。（如果范围已排序，那么所有重复元素都是相邻的。）这两个函数都可以接受一个比较函数对象，而不是使用默认的 `==` 运算符。

编写一个程序，将整数读入一个 vector，擦除所有等于零的元素，仅将位于范围 [24, 42] 内的元素复制到另一个 vector，对该 vector 进行排序，并移除重复元素。打印最终的 vector。我的解决方案在清单 43-13 中。

清单 43-13. 从 vector 中擦除元素

`#include <algorithm>`

`#include "data.hpp"`

`#include "intrange.hpp"`

`int main()`

`{`

  `intvector data{};`

  `read_data(data);`

  `data.erase(std::remove(data.begin(), data.end(), 0), data.end());`

  `intvector copy{};`

  `std::remove_copy_if(data.begin(), data.end(), std::back_inserter(copy),`

                      `[](int x) { return  x< 24 or x > 42; });`

  `std::sort(copy.begin(), copy.end());`

  `copy.erase(std::unique(copy.begin(), copy.end()), copy.end());`

  `write_data(copy);`

`}`

## 迭代器

算法和迭代器密切相关。所有算法（除了 `min`、`max` 和 `minmax`）都接受两个或更多迭代器作为参数。要有效使用算法，你必须理解迭代器。因此，下一个探索将帮助你掌握迭代器，全部五种类型。没错，迭代器有五种不同的变体。继续阅读以了解更多。

