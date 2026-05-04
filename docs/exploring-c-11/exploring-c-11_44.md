# 44. 迭代器

摘要

迭代器提供对事物序列的逐个元素访问。这些事物可以是数字、字符或几乎任何类型的对象。标准容器（如 `vector`）提供对容器内容的迭代器访问，而其他标准迭代器则允许你访问输入流和输出流，例如。标准算法需要迭代器来操作事物序列。

迭代器提供对事物序列的逐个元素访问。这些事物可以是数字、字符或几乎任何类型的对象。标准容器（如 `vector`）提供对容器内容的迭代器访问，而其他标准迭代器则允许你访问输入流和输出流，例如。标准算法需要迭代器来操作事物序列。

到目前为止，你对迭代器的看法和使用都有些局限。当然，你用过它们，但你真的理解它们吗？这个探索将帮助你理解迭代器的真正工作原理。

## 迭代器的种类

到目前为止，你已经看到迭代器有多种变体，特别是读取和写入。例如，`copy` 函数接受两个读取迭代器来指定输入范围，以及一个写入迭代器来指定输出范围的起始位置。一如既往，将输入范围指定为一对读取迭代器：一个指向范围的第一个元素，另一个指向输入范围的末尾后一个元素。`copy` 函数返回一个写入迭代器：复制完成后结果迭代器的值。

`WriteIterator copy(ReadIterator start, ReadIterator end, WriteIterator result);`

然而，一直以来，我通过引用“读取”和“写入”迭代器过度简化了情况。实际上，C++ 有五种不同的迭代器类别：输入、输出、前向、双向和随机访问。输入和输出迭代器的功能最少，而随机访问的功能最多。你可以在任何需要功能较少的迭代器的地方，用功能更多的迭代器来替代。图 44-1 说明了迭代器的可替代性。但是，不要被该图误导。它并没有显示类的继承关系。一个对象成为迭代器的关键在于其行为。例如，如果它满足输入迭代器的所有要求，那么它就是一个输入迭代器，无论其类型如何。

![A978-1-4302-6194-0_44_Fig1_HTML.jpg](img/A978-1-4302-6194-0_44_Fig1_HTML.jpg)

图 44-1.

迭代器的替代树

所有迭代器都可以自由复制和赋值。复制或赋值的结果是一个新的迭代器，它指向与原始迭代器相同的元素。其他特性取决于迭代器类别，如下所述。

### 输入迭代器

顾名思义，输入迭代器仅支持输入。每次迭代只能从迭代器读取一次（使用一元 `*` 运算符）。你不能修改迭代器所指向的元素。`++` 运算符前进到下一个输入元素。你可以比较迭代器的相等性和不等性，但唯一有意义的比较是将迭代器与结束迭代器进行比较。通常，你不能比较两个输入迭代器来判断它们是否指向同一个元素。

仅此而已。输入迭代器非常有限，但它们也非常有用。几乎每个标准算法都使用两个输入迭代器来表示输入范围：输入范围的起始位置和输入范围的末尾后一个位置。

`istream_iterator` 类型是输入迭代器的一个例子。你也可以将任何容器的迭代器视为输入迭代器；例如，vector 的 `begin()` 成员函数返回的迭代器。

### 输出迭代器

输出迭代器仅支持输出。你可以赋值给迭代器元素（通过在赋值左侧对迭代器应用 `*` 运算符），但不能从迭代器读取。每次迭代只能修改一次迭代器的值。`++` 运算符前进到下一个输出元素。

你不能比较输出迭代器的相等性或不等性。

尽管输出迭代器有限制，但它们也被标准算法广泛使用。每个将数据复制到输出范围的算法都接受一个输出迭代器来指定范围的起始位置。

处理输出迭代器时需要注意的一点是，你必须确保迭代器实际写入的位置有足够的空间来存储整个输出。任何错误都会导致未定义行为。一些实现提供了调试迭代器，可以检查此类错误，当这些工具可用时，你当然应该充分利用它们。然而，不要仅仅依赖调试库。仔细的代码设计、仔细的代码实现和仔细的代码审查对于确保使用输出（及其他）迭代器时的安全性是绝对必要的。

`ostream_iterator` 类型是输出迭代器的一个例子。你也可以将许多容器的迭代器视为输出迭代器；例如，vector 的 `begin()` 成员函数返回的迭代器。



### 前向迭代器

前向迭代器具备输入迭代器和输出迭代器的全部功能，并且还多出一些特性。你可以自由地读取和写入迭代器指向的元素（仍然使用一元`*`运算符），并且可以按需重复操作。`++`运算符用于前进到下一个元素，而`==`和`!=`运算符可以比较迭代器，判断它们是否指向同一个元素或是否到达末尾位置。

某些算法要求使用前向迭代器而非输入迭代器。在之前的探索中，我略过了这个细节，因为它很少对你产生影响。例如，二分查找算法要求使用前向迭代器来指定输入范围，因为它们可能需要多次引用某个特定元素。这意味着你不能直接将`istream_iterator`作为参数传递给`lower_bound`这样的函数，不过在实际程序中你也不太可能尝试这样做。所有容器的迭代器都满足前向迭代器的要求，因此在实际应用中，这一限制影响甚微。

### 双向迭代器

双向迭代器具备前向迭代器的全部功能，但它还支持`--`运算符，该运算符可将迭代器向后移动一个位置，指向前一个元素。与任何迭代器一样，你需要负责确保迭代器不会前进到范围末尾之后或起始位置之前。

`reverse`和`reverse_copy`算法（以及其他一些算法）要求使用双向迭代器。大多数容器的迭代器至少满足双向迭代器的要求，因此你很少需要担心这一限制。

### 随机访问迭代器

随机访问迭代器是功能最强大的迭代器。它具备所有其他迭代器的全部功能，此外，你还可以通过加减一个整数来将迭代器移动任意距离。

你可以对两个迭代器进行相减操作（前提是它们指向同一对象序列），从而得到它们之间的距离。回顾探索 43，`distance`函数返回两个迭代器之间的距离。如果你将前向迭代器或双向迭代器传递给该函数，它会将起始迭代器逐步向前移动，直到到达末尾迭代器。只有到那时它才能知道距离。如果你传递的是随机访问迭代器，它只需将两个迭代器相减，就能立即返回它们之间的距离。

你可以比较随机访问迭代器的相等或不相等。如果两个迭代器指向同一对象序列，你还可以使用任何关系运算符。对于随机访问迭代器，`a < b` 表示 `a` 指向序列中比 `b` 更靠前的元素。

诸如 `sort` 之类的算法要求使用随机访问迭代器。`vector` 类型提供了随机访问迭代器，但并非所有容器都提供。例如，`list` 容器实现了一个双向链表。它只有双向迭代器。由于你不能使用 `sort` 算法，`list` 容器拥有自己的 `sort` 成员函数。在探索 53 中了解更多关于 `list` 的内容。

既然你知道向量提供了随机访问迭代器，并且可以使用关系运算符比较随机访问迭代器，那么请重新审视清单 10-4。你能想到一种更简单的方法来编写该程序吗？（提示：考虑使用 `start < end` 作为循环条件。）请参见我在清单 44-1 中的重写版本。

清单 44-1. 使用 `<` 运算符比较迭代器

`#include <algorithm>`

`#include <iostream>`

`#include <iterator>`

`#include <vector>`

`int main()`

`{`

  `std::vector<int> data{};`

  `int x{};`

  `while (std::cin >> x)`

    `data.push_back(x);`

  `for (auto start(data.begin()), end(data.end()); start < end; ++start)`

  `{`

    `--end; // 现在 end 指向一个实际位置，可能等于 start`

    `std::iter_swap(start, end); // 交换两个迭代器指向的内容`

  `}`

  `std::copy(data.begin(), data.end(), std::ostream_iterator<int>(std::cout, "\n"));`

`}`

因此，输入迭代器、前向迭代器、双向迭代器和随机访问迭代器都属于“读取”迭代器，而输出迭代器、前向迭代器、双向迭代器和随机访问迭代器都属于“写入”迭代器。像 `copy` 这样的算法可能只需要输入迭代器和输出迭代器。也就是说，输入范围需要两个输入迭代器。你可以使用任何满足输入迭代器要求的迭代器：输入迭代器、前向迭代器、双向迭代器或随机访问迭代器。对于输出范围的起始位置，可以使用任何满足输出迭代器要求的迭代器：输出迭代器、前向迭代器、双向迭代器或随机访问迭代器。



## 使用迭代器

迭代器最常见的来源是所有容器（如 `map` 和 `vector`）提供的 `begin()` 和 `end()` 成员函数。`begin()` 成员函数返回一个指向容器第一个元素的迭代器，而 `end()` 返回一个指向容器末尾之后位置的迭代器。

对于空容器，`begin()` 返回什么？

_____________________________________________________________

如果容器为空，`begin()` 返回的值与 `end()` 相同，即一个表示“末尾之后”的特殊值，且无法解引用。测试容器是否为空的一种方法是检查 `begin() == end()`。（更好的方法是调用 `empty()` 成员函数，每个容器都提供此函数，尤其是在编写实际程序而非试图说明迭代器本质时。）

容器迭代器的类型始终命名为 `iterator`。该名称是一个嵌套成员，因此你需要通过前缀容器类型来引用迭代器名称。

`std::map<std::string, int>::iterator map_iter;`

`std::vector<int>::iterator vector_iter;`

每个容器以不同方式实现其迭代器。对你而言，重要的是迭代器满足某个标准类别的需求。

迭代器的具体类别取决于容器。`vector` 返回随机访问迭代器。`map` 返回双向迭代器。任何库参考文档都会明确告诉你每个容器支持哪种迭代器类别。

许多算法和容器成员函数也会返回迭代器。例如，几乎所有执行搜索的函数都会返回一个指向所需元素的迭代器。如果函数找不到该元素，则返回末尾迭代器。返回值的类型通常与输入范围内迭代器的类型相同。将元素复制到输出范围的算法会返回结果迭代器。

一旦你有了迭代器，就可以用 `*` 解引用它，以获取其指向的值（输出迭代器除外，你只能通过解引用为其赋值；末尾迭代器也除外，你永远不能解引用它）。如果迭代器指向一个对象，并且你想访问该对象的成员，可以使用简写 `->` 符号。

`std::vector<std::string> lines(2, "hello");`

`std::string first{*lines.begin()};           // 解引用第一个元素`

`std::size_t size{lines.begin()->size()};     // 解引用并调用成员函数`

你可以通过调用 `next` 或 `advance` 函数（在 `<iterator>` 中声明）将迭代器推进到新位置。`advance` 函数会修改你作为第一个参数传入的迭代器。`next` 函数按值接收迭代器并返回一个新的迭代器值。第二个参数是推进迭代器的整数距离。对于 `next`，第二个参数是可选的；默认值为 1。如果迭代器是随机访问的，该函数会将距离加到迭代器上。任何其他类型的迭代器必须多次应用其递增（`++`）运算符才能推进所需距离。例如：

`std::vector<int> data{ 1, 2, 3, 4, 5 };`

`std::vector<int>::iterator iter{ data.begin() };`

`assert(4 == *std::next(iter, 3));`

对于 `vector`，`std::next()` 就像加法一样，但对于其他容器（如 `std::map`），它会多次应用递增运算符以到达目标位置。如果你有反向迭代器，可以传递负距离或调用 `std::prev()`。如果迭代器是双向的，第二个参数可以为负以实现向后移动。你可以推进输入迭代器，但不能推进输出迭代器。复用探索 42 中的 `sequence` 函数对象，阅读程序清单 44-2。

程序清单 44-2. 推进迭代器

`#include <algorithm>`

`#include <iostream>`

`#include <iterator>`

`#include <vector>`

`#include "data.hpp"       // 见程序清单 43-2`

`#include "sequence.hpp"   // 见程序清单 42-6`

`int main()`

`{`

`intvector data(10);`

`std::generate(data.begin(), data.end(), sequence{0, 2}); // 用偶数填充`

`intvec_iterator iter{data.begin()};`

`std::advance(iter, 4);`

`std::cout << *iter << ", ";`

`iter = std::prev(iter, 2);`

`std::cout << *iter << '\n';`

`}`

程序输出什么？_____________________________________________

`data` 向量用偶数填充，从 0 开始。迭代器 `iter` 最初指向向量的第一个元素，即 0。迭代器向前推进四个位置，到达值 8，然后向后移动两个位置，到达 4。因此输出为：

`8, 4`

声明变量来存储迭代器很笨拙。类型名称又长又繁琐。因此，我经常使用 `auto` 来定义变量。如果我真的需要命名一个类型（例如，因为必须编写一个接受迭代器参数的函数），我会使用 `typedef` 声明为这些冗长笨拙的类型名称创建更短的别名，如下所示：

`typedef std::vector<std::string>::iterator strvec_iterator;`

`std::vector<std::string> lines(2, "hello");`

`strvec_iterator iter{lines.begin()};`

`std::string first{*iter};           // 解引用第一个元素`

`std::size_t size{iter->size()};     // 解引用并调用成员函数`



## `const_iterator` 与 `const iterator` 的区别

一个容易混淆的小问题是 `const_iterator` 和 `const iterator` 之间的区别。输出迭代器（以及任何也满足输出迭代器要求的迭代器，即前向、双向和随机访问迭代器）允许你修改它所引用的元素。对于某些前向迭代器（以及双向和随机访问迭代器），你可能希望将范围内的数据视为只读。即使迭代器本身满足前向迭代器的要求，你当前的需求可能仅仅是一个输入迭代器。

你可能会认为将迭代器声明为 `const` 会有所帮助。毕竟，这就是你请求编译器帮助你防止意外修改变量的方式：使用 `const` 说明符声明变量。你觉得呢？这能行吗？________________

如果你不确定，可以尝试测试一下。阅读清单 44-3 并预测其输出。

**清单 44-3. 打印整数序列的中间项**

`#include <iostream>`

`#include "data.hpp"`

`int main()`

`{`

`intvector data{};`

`read_data(data);`

`const intvec_iterator iter{data.begin()};`

`std::advance(iter, data.size() / 2); // 移动到向量的中间位置`

`if (not data.empty())`

`std::cout << "middle item = " << *iter << '\n';`

`}`

你能看出为什么编译器拒绝编译这个程序吗？也许你无法从编译器输出的错误信息中看出确切原因。（下一节将更详细地讨论这个问题。）错误在于变量 `iter` 是 `const` 的。你不能修改这个迭代器，因此无法将其移动到向量的中间位置。

与其将迭代器本身声明为 `const`，不如告诉编译器你希望迭代器引用 `const` 数据。如果向量本身是 `const` 的，那么 `begin()` 函数将返回一个这样的迭代器。你可以自由修改迭代器的位置，但不能修改迭代器所引用的值。这个函数返回的迭代器名称是 `const_iterator`（带下划线）。

换句话说，每个容器实际上都有两个不同的 `begin()` 函数。一个是 `const` 成员函数，返回 `const_iterator`。另一个不是 `const` 成员函数，它返回普通的 `iterator`。与任何 `const` 或非 `const` 成员函数一样，编译器会根据容器本身是否为 `const` 来选择其中一个。如果容器不是 `const` 的，你会得到 `begin()` 的非 `const` 版本，它返回普通的 `iterator`，并且你可以通过该迭代器修改容器内容。如果容器是 `const` 的，你会得到 `begin()` 的 `const` 版本，它返回 `const_iterator`，从而阻止你修改容器的内容。你也可以通过调用 `cbegin()` 来强制指定，它总是返回 `const_iterator`，即使对于非 `const` 对象也是如此。

重写清单 44-3 以使用 `const_iterator`。你的程序应该类似于清单 44-4。

**清单 44-4. 真正打印整数序列的中间项**

`#include <iostream>`

`#include "data.hpp"`

`int main()`

`{`

`intvector data{};`

`read_data(data);`

`intvector::const_iterator iter{data.begin()};`

`std::advance(iter, data.size() / 2); // 移动到向量的中间位置`

`if (not data.empty())`

`std::cout << "middle item = " << *iter << '\n';`

`}`

向自己证明，当你拥有 `const_iterator` 时，你不能修改数据。进一步修改你的程序，对中间值取反。现在你的程序应该看起来像清单 44-5。

**清单 44-5. 对整数序列中的中间值取反**

`#include <iostream>`

`#include "data.hpp"`

`int main()`

`{`

`intvector data{};`

`read_data(data);`

`intvector::const_iterator iter{data.begin()};`

`std::advance(iter, data.size() / 2); // 移动到向量的中间位置`

`if (not data.empty())`

`*iter = -*iter;`

`write_data(data);`

`}`

如果你将 `const_iterator` 改为 `iterator`，程序就能运行。试试看。

## 错误信息

当你编译清单 44-3 时，编译器会发出一个错误信息，或者像 C++ 标准编写者所说的“诊断信息”。例如，我每天使用的编译器 g++ 会打印以下内容：

`In file included from /usr/include/c++/4.8/bits/stl_algobase.h:66:0,`

`from /usr/include/c++/4.8/bits/char_traits.h:39,`

`from /usr/include/c++/4.8/ios:40,`

`from /usr/include/c++/4.8/ostream:38,`

`from /usr/include/c++/4.8/iostream:39,`

`from list4403.cpp:1:`

`/usr/include/c++/4.8/bits/stl_iterator_base_funcs.h: In instantiation of 'void↩︎`

`std::__advance(_RandomAccessIterator&, _Distance, std::random_access_iterator_tag) [with↩︎`

`_RandomAccessIterator = const __gnu_cxx::__normal_iterator<int*, std::vector<int> >; _Distance = long int]':`

`/usr/include/c++/4.8/bits/stl_iterator_base_funcs.h:177:61:   required from 'void↩︎`

`std::advance(_InputIterator&, _Distance) [with _InputIterator = const __gnu_cxx::__normal_iterator<int*,↩︎`

`std::vector<int> >; _Distance = long unsigned int]'`

`list4403.cpp:9:37:   required from here`

`/usr/include/c++/4.8/bits/stl_iterator_base_funcs.h:156:11: error: no match for 'operator+=' (operand↩︎`

`types are 'const __gnu_cxx::__normal_iterator<int*, std::vector<int> >' and 'long int')`

`__i += __n;`

`^`

`/usr/include/c++/4.8/bits/stl_iterator_base_funcs.h:156:11: note: candidate is:`

`In file included from /usr/include/c++/4.8/bits/stl_algobase.h:67:0,`

`from /usr/include/c++/4.8/bits/char_traits.h:39,`

`from /usr/include/c++/4.8/ios:40,`

`from /usr/include/c++/4.8/ostream:38,`

`from /usr/include/c++/4.8/iostream:39,`

`from list4403.cpp:2:`

`/usr/include/c++/4.8/bits/stl_iterator.h:774:7: note: __gnu_cxx::__normal_iterator<_Iterator, _Container>&↩︎`

`__gnu_cxx::__normal_iterator<_Iterator, _Container>::operator+=(const difference_type&) [with _Iterator↩︎`

`= int*; _Container = std::vector<int>; __gnu_cxx::__normal_iterator<_Iterator,↩︎`

`_Container>::difference_type = long int] <near match>`

`operator+=(const difference_type& __n)`

`^`

`/usr/include/c++/4.8/bits/stl_iterator.h:774:7: note:   no known conversion for implicit 'this' parameter from↩︎`

`'const __gnu_cxx::__normal_iterator<int*, std::vector<int> >*' to '__gnu_cxx::__normal_iterator<int*,↩︎`

`std::vector<int> >*'`

那么所有这些晦涩难懂的东西是什么意思呢？虽然 C++ 专家能弄明白，但对你可能帮助不大。在中间部分埋藏着标识错误来源的行号和源文件。这就是你必须开始查找的地方。编译器直到开始处理各种 `#include` 文件时才检测到错误。这些文件名取决于标准库的实现，因此你无法总是从这些文件名中判断出实际的错误是什么。

在这个例子中，错误源自 `std::advance` 函数内部。此时编译器检测到它有一个 `const` 迭代器，但没有任何函数可以处理 `const` 迭代器。然而，它并没有抱怨 `const` 属性，而是仅仅抱怨找不到它要寻找的函数的“匹配项”。这意味着它正在寻找与参数类型匹配的参数类型，以解析重载的运算符。因为 `const` 参数无法匹配非 `const` 参数，所以编译器未能找到与参数匹配的重载。

不要放弃理解 C++ 编译器错误信息的希望。到本书结束时，你将获得更多知识，这些知识将帮助你理解编译器和库的实际工作方式，而这种理解将帮助你理解这些错误信息。如果可以，请使用 clang++ 编译你的代码，它在发出有用的信息方面做得很好。即使你的生产代码必须用不同的编译器编译，你也可以使用 clang++ 来帮助诊断问题。



我处理海量令人困惑的错误信息的建议是：首先找到源文件中首次出现错误的位置。这应该能告诉你引发问题的行号。检查源文件，你可能会发现一个明显的错误。如果没有，再检查错误信息文本。忽略“在此处实例化”之类的信息。尝试找到真正的错误信息，它通常以 `error:` 开头，而不是 `warning:` 或 `note:`。

## 专用迭代器

`<iterator>` 头文件定义了许多有用的专用迭代器，例如你已多次见过的 `back_inserter`。严格来说，`back_inserter` 是一个返回迭代器的函数，但你很少需要知道确切的迭代器类型。

除了 `back_inserter`，你还可以使用 `front_inserter`，它也接受一个容器作为参数并返回一个输出迭代器。每次你向解引用的迭代器赋值时，它都会调用容器的 `push_front` 成员函数，将值插入到容器的开头。

`inserter` 函数接受一个容器和一个迭代器作为参数。它返回一个输出迭代器，该迭代器会调用容器的 `insert` 函数。`insert` 成员函数需要一个 `iterator` 参数来指定插入值的位置。`inserter` 迭代器最初将其第二个参数作为插入位置传递。每次插入后，它会更新其内部迭代器，因此后续插入会进入后续位置。换句话说，`inserter` 只是做了正确的事情。

其他专用迭代器包括你同样见过的 `istream_iterator` 和 `ostream_iterator`。`istream_iterator` 是一个输入迭代器，当你解引用该迭代器时，它会从流中提取值。不带参数时，`istream_iterator` 构造函数会创建一个流结束迭代器。当输入操作失败时，迭代器等于流结束迭代器。

`ostream_iterator` 是一个输出迭代器。构造函数接受一个输出流和一个可选的字符串作为参数。向解引用的迭代器赋值会将值写入输出流，并可选择后跟（来自构造函数的）字符串。

另一个专用迭代器是 `reverse_iterator` 类。它适配一个现有的迭代器（称为基础迭代器），该迭代器必须是双向的（或随机访问的）。当反向迭代器向前移动（`++`）时，基础迭代器向后移动（`--`）。支持双向迭代器的容器具有 `rbegin()` 和 `rend()` 成员函数，它们返回反向迭代器。`rbegin()` 函数返回一个指向容器最后一个元素的反向迭代器，而 `rend()` 返回一个特殊的反向迭代器值，表示容器开头之前的一个位置。因此，你可以将范围 [`rbegin()`, `rend()`] 视为一个普通的迭代器范围，以逆序表达容器中的值。

C++ 不允许迭代器指向开头之前的一个位置，因此反向迭代器的实现有些古怪。通常，实现细节无关紧要，但 `reverse_iterator` 在其 `base()` 成员函数中暴露了这一特定细节，该函数返回基础迭代器。

我可以告诉你基础迭代器实际上是什么，但那会剥夺你的乐趣。编写一个程序来揭示 `reverse_iterator` 的基础迭代器的本质。（提示：用一个整数序列填充一个 vector。使用反向迭代器到达中间值。与迭代器的 `base()` 迭代器的值进行比较。）

如果一个 `reverse_iterator` 指向容器的位置 x，那么它的 `base()` 迭代器指向哪里？

_____________________________________________________________

如果你的答案不是 x + 1，请尝试运行清单 44-6 中的程序。

清单 44-6. 揭示 `reverse_iterator` 的实现

`#include <algorithm>`

`#include <cassert>`

`#include <iostream>`

`#include "data.hpp"`

`#include "sequence.hpp"`

`int main()`

`{`

`intvector data(10);`

`std::generate(data.begin(), data.end(), sequence(1));`

`write_data(data);                               // 打印 { 1 2 3 4 5 6 7 8 9 10 }`

`intvector::iterator iter{data.begin()};`

`iter = iter + 5;                                // iter 是随机访问迭代器`

`std::cout << *iter << '\n';                     // 打印 5`

`intvector::reverse_iterator rev{data.rbegin()};`

`std::cout << *rev << '\n';                      // 打印 10`

`rev = rev + 4;                                  // rev 也是随机访问迭代器`

`std::cout << *rev << '\n';                      // 打印 6`

`std::cout << *rev.base() << '\n';               // 打印 7`

`std::cout << *data.rend().base() << '\n';       // 打印 0`

`assert(data.rbegin().base() == data.end());`

`assert(data.rend().base()   == data.begin());`

`}`

现在你明白了吗？基础迭代器总是指向反向迭代器位置之后的一个位置。这就是允许 `rend()` 指向“开头之前”位置的技巧，尽管这通常是不允许的。在底层，`rend()` 迭代器实际上有一个指向容器中第一个元素的基础迭代器，而 `reverse_iterator` 对 `*` 运算符的实现执行了这样的魔法：获取基础迭代器，后退一个位置，然后解引用基础迭代器。

正如你所见，迭代器比它们最初看起来要复杂一些。然而，一旦你理解了它们的工作原理，你就会发现它们实际上非常简单、强大且易于使用。但首先，是时候学习一些更重要的 C++ 编程技巧了。下一节探索将介绍异常和异常处理，这是正确处理程序员和用户错误的必要主题。

