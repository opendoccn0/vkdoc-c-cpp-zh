# 67. 特征与策略

**摘要**

尽管你可能还在逐渐适应模板，但现在是时候探索两种常见且相关的使用模式了：特征与策略。使用特征和策略进行编程对你来说可能是一种新风格，但在 C++ 中很常见。正如你将在本次探索中发现的，这种技术极其灵活且强大。特征和策略是 C++ 标准库许多部分的基础。本次探索将研究标准库中的一些特征和策略，以便你学习如何利用它们。然后，它将帮助你迈出编写自己特征和策略的第一步。

尽管你可能还在逐渐适应模板，但现在是时候探索两种常见且相关的使用模式了：特征与策略。使用特征和策略进行编程对你来说可能是一种新风格，但在 C++ 中很常见。正如你将在本次探索中发现的，这种技术极其灵活且强大。特征和策略是 C++ 标准库许多部分的基础。本次探索将研究标准库中的一些特征和策略，以便你学习如何利用它们。然后，它将帮助你迈出编写自己特征和策略的第一步。



## 案例研究：迭代器

让我们来思考一下不起眼的迭代器。考虑 `std::advance` 函数（探索 44）。`advance` 函数用于改变迭代器所指向的位置。`advance` 函数对容器类型一无所知；它只知道迭代器。然而，不知何故，它知道如果你试图推进一个 `vector` 的迭代器，它只需向该迭代器加上一个整数即可。但如果你推进一个 `list` 的迭代器，`advance` 函数必须一次一步地移动迭代器，直到它到达目标位置。换句话说，`advance` 函数实现了改变迭代器位置的最优算法。`advance` 函数可用的唯一信息必须来自迭代器本身，而关键信息就是迭代器的种类。特别是，只有随机访问迭代器允许通过加法快速推进。所有其他迭代器都必须采用逐步推进的方式。那么，`advance` 是如何知道它拥有哪种迭代器的呢？

在大多数面向对象编程语言中，迭代器会派生自一个公共基类，该基类会实现一个虚函数 `advance`。`advance` 算法会调用该虚函数，并让常规的面向对象分派机制来处理细节。C++ 当然可以采用这种方法，但它没有。

相反，C++ 使用了一种不需要查找虚函数并进行额外函数调用的技术。更确切地说，C++ 使用了一种不会强制你从单个基类派生所有迭代器的技术。如果你实现了一个新的容器，你可以自由选择类层次结构。C++ 提供了 `std::iterator` 基类模板，你可以根据需要选择使用，但并非必须使用。相反，`advance` 算法（以及所有其他使用迭代器的代码）依赖于一个 traits 模板。

Traits 是类型的属性或特征。在这种情况下，迭代器的 traits 描述了迭代器的种类（随机访问、双向、前向、输入或输出）、迭代器指向的类型等等。迭代器类的作者会特化 `std::iterator_traits` 类模板，以定义新迭代器类的 traits。通过一个例子能更好地理解迭代器 traits，所以让我们看看清单 67-1，它展示了 `std::advance` 的一种可能实现。

**清单 67-1. `std::advance` 的一种可能实现**

`#include <iostream>`

`#include <iterator>`

`#include <ostream>`

`#include <string>`

`void trace(std::string const& msg)`

`{`

`std::cout << msg << '\n';`

`}`

`// 默认实现：慢速推进方式`

`template<class Kind>`

`class iterator_advancer`

`{`

`public:`

`template<class InIter, class Distance>`

`void operator()(InIter& iter, Distance distance)`

`{`

`trace("iterator_advancer<>");`

`for ( ; distance != 0; --distance)`

`++iter;`

`}`

`};`

`// 针对双向迭代器的偏特化`

`template<>`

`class iterator_advancer<std::bidirectional_iterator_tag>`

`{`

`public:`

`template<class BiDiIter, class Distance>`

`void operator()(BiDiIter& iter, Distance distance)`

`{`

`trace("iterator_advancer<bidirectional_iterator_tag>");`

`if (distance < 0)`

`for ( ; distance != 0; ++distance)`

`--iter;`

`else`

`for ( ; distance != 0; --distance)`

`++iter;`

`}`

`};`

`template<class InIter, class Distance>`

`void my_advance(InIter& iter, Distance distance)`

`{`

`iterator_advancer<typename std::iterator_traits<InIter>::iterator_category>{}`

`(iter, distance);`

`}`

这段代码并不像看起来那么难懂。`iterator_advancer` 类模板提供了一个函数，即函数调用运算符。该实现将输入迭代器推进 `distance` 次。此实现适用于任何类型的迭代器，且 `distance` 为非负值。

双向迭代器允许 `distance` 为负值。模板偏特化允许为双向迭代器单独实现一个 `iterator_advancer`。该特化版本会检查 `distance` 是否为负值；负值和非负值的处理方式不同。

注意

回顾探索 51，只有类才能使用偏特化。这就是为什么 `iterator_advancer` 是一个带有函数调用运算符的类模板，而不是一个函数模板。这种惯用法在 C++ 中很常见。另一种方法是使用函数重载，将迭代器种类作为额外参数传递。该值本身并不重要，所以只需传递一个默认构造的对象即可。高级重载将在探索 69 中介绍。

让我们把这些部分组合起来。`my_advance` 函数创建一个 `iterator_advancer` 实例，并调用其函数调用运算符，传递 `iter` 和 `distance` 参数。其中的魔法在于 `std::iterator_traits` 类模板。这个类模板有几个成员 typedef，包括 `iterator_category`。

所有双向迭代器都必须将成员 typedef `iterator_category` 定义为 `std::bidirectional_iterator_tag`。因此，当你的程序调用 `my_advance`，并将一个双向迭代器（例如 `std::list` 的迭代器）作为第一个参数传递时，`my_advance` 函数会查询 `iterator_traits` 以发现 `iterator_category`。编译器使用模板特化来决定选择 `iterator_advancer` 的哪个实现。然后编译器生成代码来调用正确的函数。编译器处理所有这些魔法——你的程序无需付出任何运行时开销。

现在尝试运行清单 67-2 中的程序，看看在每种情况下调用了哪个 `iterator_advancer` 特化版本。

**清单 67-2. 使用 `my_advance` 函数的示例程序**

`#include <fstream>`

`#include <iostream>`

`#include <istream>`

`#include <iterator>`

`#include <list>`

`#include <ostream>`

`#include <string>`

`#include <vector>`

`#include "advance.hpp" // 清单 67-1`

`int main()`

`{`

`std::vector<int> vector{ 10, 20, 30, 40 };`

`std::list<int> list(vector.begin(), vector.end());`

`std::vector<int>::iterator vector_iterator{vector.begin()};`

`std::list<int>::iterator list_iterator{list.begin()};`

`std::ifstream file{"advance.hpp"};`

`std::istream_iterator<std::string> input_iterator{file};`

`my_advance(input_iterator, 2);`

`my_advance(list_iterator, 2);`

`my_advance(vector_iterator, 2);`

`}`

注意到什么问题了吗？vector 使用哪种迭代器？________________ 编译器选择了哪个特化版本？________________ 编译器在选择模板特化时不会遵循类层次结构，因此 `random_access_iterator_tag` 派生自 `bidirectional_iterator_tag` 这一事实在这种情况下无关紧要。如果你想为随机访问迭代器特化 `iterator_advancer`，你必须提供另一个特化版本，这次是针对 `random_access_iterator_tag`。回顾探索 44，随机访问迭代器允许对迭代器进行算术运算。因此，你可以通过加上距离来快速推进迭代器。为随机访问迭代器实现一个 `iterator_advancer` 的偏特化版本。

将你的解决方案与清单 67-3 中的代码片段进行比较。

**清单 67-3. 为随机访问迭代器特化 `iterator_advancer`**

`// 针对随机访问迭代器的偏特化`

`template<>`

`class iterator_advancer<std::random_access_iterator_tag>`

`{`

`public:`

`template<class RandomIter, class Distance>`

`void operator()(RandomIter& iter, Distance distance)`

`{`

`trace("iterator_advancer<random_access_iterator_tag>");`

`iter += distance;`

`}`

`};`

现在重新运行示例程序，看看编译器是否选择了正确的特化版本。



一个优秀的优化编译器能够接收带有随机访问特化版本的 `iterator_advancer` 的 `my_advance` 函数，并轻松编译出最优代码，将对 `my_advance` 函数的调用转化为一次简单的加法操作，且没有任何函数调用开销。换句话说，由 traits 和策略引入的复杂性层级，并不必然等同于代码臃肿和运行时性能低下。这种复杂性是概念层面的，一旦你理解了 traits 的作用及其工作原理，就可以让它们为你抽象掉底层的复杂性。它们会让你的工作更轻松。

## 迭代器 Traits

类模板 `iterator_traits`（定义在 `<iterator>` 中）是 traits 类型的一个例子。traits 类型提供另一个类型的特征或特性。在这种情况下，`iterator_traits` 通过 typedef 告知你关于迭代器的若干特征。

*   `difference_type`：一个有符号整数类型，表示两个迭代器之间的差值。如果你有两个指向同一容器的迭代器，`distance` 函数会返回它们之间的距离——即分隔这两个迭代器的位置数量。如果迭代器是双向或随机访问的，该距离可以为负。
*   `iterator_category`：迭代器的种类，必须是以下类型之一（也定义在 `<iterator>` 中）：
    *   `bidirectional_iterator_tag`
    *   `forward_iterator_tag`
    *   `input_iterator_tag`
    *   `output_iterator_tag`
    *   `random_access_iterator_tag`

一些标准算法会使用模板特化和 `iterator_category` 来为不同类型的迭代器提供最优实现。

*   `pointer`：一个表示指向值的指针的 typedef。
*   `reference`：一个表示指向值的引用的 typedef。
*   `value_type`：迭代器所指向的值的类型。

你能想到标准库中另一个 traits 类型的例子吗？________________ 我在探索 2 中介绍的第一个是 `std::numeric_limits`（探索 25）。另一个我提过但未解释的 traits 类是 `std::char_traits`（定义在 `<string>` 中）。但大多数有趣的 traits 是类型 traits。

## 类型 Traits

`<type_traits>` 头文件定义了一套描述类型特征的 traits 模板。它们从简单的查询（例如 `std::is_integral<>`，它告诉你一个类型是否是内置整型之一）到更复杂的查询（例如 `std::is_nothrow_move_constructible<>`，它告诉你一个类是否拥有 `noexcept` 移动构造函数）。一些 traits 会修改类型，例如 `std::remove_reference<>`，它将 `int&` 转换为 `int`。

`std::move()` 函数就使用了类型 traits，这只是类型 traits 在标准库中的一个应用示例。记住，它所做的只是将左值转换为右值。它使用 `remove_reference` 从其参数中剥离引用，然后添加 `&&` 将结果转换为右值引用，如下所示：

`template<class T>`

`typename std::remove_reference<T>::type&& move(T&& t) noexcept`

`{`

   `return static_cast<typename std::remove_reference<T>::type&&>(t);`

`}`

注意 `type` 成员 typedef 的使用。这就是类型 traits 暴露其转换结果的方式。查询型 traits 将 `type` 声明为 `std::true_type` 或 `std::false_type` 的 typedef；这些类在编译时将 `value` 成员声明为 `true` 或 `false`。虽然你可以创建 `true_type` 或 `false_type` 的实例并在运行时求值，但典型的用法是利用它们来特化一个模板。

`<type_traits>` 头文件还有更多内容，探索 70 将深入探讨其奥秘。现在，让我们先处理一个更常见的 traits 类：`std::char_traits`。

## 案例研究：char_traits

在 C++ 中处理字符的难点之一在于 `char` 类型可能是有符号或无符号的。`char` 相对于 `int` 的大小因编译器而异。有效字符值的范围也因实现而异，甚至在程序运行时也可能改变。一个历史悠久的惯例是使用 `int` 来存储可能是 `char` 或标记文件结束的特殊值，但标准中没有任何内容支持这一惯例。你可能需要使用 `unsigned int` 或 `long`。

为了编写可移植代码，你需要一个 traits 类来提供要使用的整数类型的 typedef、文件结束标记的值等等。这正是 `char_traits` 的用途。当你使用 `std::char_traits<char>::int_type` 时，你知道你可以安全地存储任何 `char` 值或文件结束标记（即 `std::char_traits<char>::eof()`）。

标准 `istream` 类有一个 `get()` 函数，它返回一个输入字符，或者在没有更多输入时返回特殊的文件结束标记。标准 `ostream` 类提供 `put(c)` 来写入一个字符。结合使用这些函数与 `char_traits` 来编写一个函数，该函数将其标准输入逐字符复制到其标准输出。调用 `eof()` 获取特殊的文件结束值，并使用 `eq_int_type(a,b)` 比较两个字符的整数表示是否相等。这两个函数都是 `char_traits` 模板的静态成员函数，你必须用所需的字符类型实例化该模板。调用 `to_char_type` 将整数表示转换回 `char`。将你的解决方案与清单 67-4 进行比较。

**清单 67-4. 在将输入复制到输出时使用字符特征**

`#include <iostream>`

`#include <istream>`

`#include <ostream>`

`#include <string>        // for char_traits`

`int main()`

`{`

`typedef std::char_traits<char> char_traits; // 为简洁和清晰起见`

`char_traits::int_type c{};`

`while (c = std::cin.get(), not char_traits::eq_int_type(c, char_traits::eof()))`

`std::cout.put(char_traits::to_char_type(c));`

`}`

首先，注意循环条件。回顾探索 46，逗号可以分隔两个表达式；先计算第一个子表达式，然后计算第二个。整个表达式的结果是第二个子表达式的结果。在这种情况下，第一个子表达式将 `get()` 的结果赋给 `c`，第二个子表达式调用 `eq_int_type`，因此循环条件的结果是 `eq_int_type` 的返回值，测试存储在 `c` 中的 `get` 结果是否等于文件结束标记。另一种编写循环条件的方式如下：

`not char_traits::eq_int_type(c = std::cin.get(), char_traits::eof())`

我不喜欢将赋值语句嵌入表达式中间，因此在这种情况下我更喜欢使用逗号运算符。其他开发者对逗号运算符有强烈的反感。他们更喜欢内嵌赋值风格。另一种解决方案是使用 `for` 循环而不是 `while` 循环，如下所示：

`for (char_traits::int_type c = std::cin.get();`

`not char_traits::eq_int_type(c, char_traits::eof());`

`c = std::cin.get())`

`for` 循环解决方案具有限制变量 `c` 作用域的优点。但它有重复调用 `std::cin.get()` 的缺点。这些解决方案中的任何一个都是可接受的；选择一种风格并坚持使用它。

在这个例子中，`char_traits` 似乎让一切变得更复杂了。毕竟，使用 `==` 运算符比较两个整数是否相等更简单、更清晰。另一方面，使用成员函数为库编写者提供了添加额外逻辑的机会，例如检查无效字符值。



理论上，你可以编写一个 `char_traits` 特化版本，例如实现不区分大小写的比较。在这种情况下，`eq()`（用于比较两个字符是否相等）和 `eq_int_type()` 函数肯定需要额外的逻辑。另一方面，你在探索 19 中了解到，对于许多国际字符集来说，这样的 traits 类是无法编写的，至少在不了解区域设置的情况下是不可能的。

在现实世界中，`char_traits` 的特化版本非常罕见。

尽管如此，`char_traits` 类模板仍然很有趣。一个纯粹的 traits 类模板只会实现 typedef 成员、静态数据成员，有时还会实现一个返回常量的成员函数，例如 `char_traits::eof()`。像 `eq_int_type()` 这样的函数并不是 traits（它描述的是类型）。相反，它们是策略函数。一个策略类模板包含指定行为或策略的成员函数。下一节将讨论策略。

## 基于策略的编程

策略是一个类或类模板，另一个类模板可以使用它来自定义其行为。traits 和策略之间的界限是模糊的，但在我看来，traits 是静态特征，而策略是动态行为。在标准库中，string 和 stream 类使用 `char_traits` 策略类模板来获取比较字符、复制字符数组等类型特定的行为。标准库为 `char` 和 `wchar_t` 类型提供了策略实现。

假设你正在尝试编写一个高性能服务器。经过仔细的设计、实现和测试后，你发现 `std::string` 的性能带来了显著的开销。在你的特定应用中，内存充足，但处理器时间非常宝贵。如果能够拨动一个开关，将你的 `std::string` 实现从针对空间优化的版本切换到针对速度优化的版本，那该多好啊？相反，你必须编写自己的字符串替代品来满足你的需求。在编写自己的类时，你最终会重写许多成员函数，例如 `find_first_of`，这些函数与你的特定实现无关，但对于大多数字符串实现来说本质上是相同的。这真是浪费时间。

想象一下，如果你有一个字符串类模板，它接受一个额外的模板参数，你可以用这个参数来选择字符串的存储机制，根据需要替换为内存优化或处理器优化的实现，你的工作会变得多么简单。简而言之，这就是基于策略的编程的全部内容。

`std::string` 的一种可能实现是：对于短字符串，在字符串对象中保留一个小型字符数组；对于较长的字符串，则使用动态内存分配。为了符合 C++ 标准，这些实现不能提供一系列策略模板参数，让你可以选择字符数组的大小。因此，让我们摆脱这个限制，编写一个类，它实现 `std::string` 类的所有成员，但通过添加一个策略模板参数来打破标准接口。为简单起见，本书只实现少数几个函数。完成 `std::string` 的接口作为练习留给读者。清单 67-5 展示了新的字符串类模板及其几个成员函数。看一下，你就会发现它如何利用 `Storage` 策略。

**清单 67-5. `newstring` 类模板**

`#include <algorithm>`

`#include <cstddef>`

`template<class Char, class Storage, class Traits = std::char_traits<Char>>`

`class newstring {`

`public:`

`typedef Char value_type;`

`typedef std::size_t size_type;`

`typedef typename Storage::iterator iterator;`

`typedef typename Storage::const_iterator const_iterator;`

`newstring() : storage_() {}`

`newstring(newstring&&) = default;`

`newstring(newstring const&) = default;`

`newstring(Storage const& storage) : storage_(storage) {}`

`newstring(Char const* ptr, size_type size) : storage_() {`

`resize(size);`

`std::copy(ptr, ptr + size, begin());`

`}`

`static const size_type npos = static_cast<size_type>(-1);`

`newstring& operator=(newstring const&) = default;`

`newstring& operator=(newstring&&) = default;`

`void swap(newstring& str) { storage_.swap(str.storage_); }`

`Char operator[](size_type i) const { return *(storage_.begin() + i); }`

`Char& operator[](size_type i)      { return *(storage_.begin() + i); }`

`void resize(size_type size, Char value = Char()) {`

`storage_.resize(size, value);`

`}`

`void reserve(size_type size)    { storage_.reserve(size); }`

`size_type size() const noexcept { return storage_.end() - storage_.begin(); }`

`size_type max_size() const noexcept { return storage_.max_size(); }`

`bool empty() const noexcept     { return size() == 0; }`

`void clear()                    { resize(0); }`

`void push_back(Char c)          { resize(size() + 1, c); }`

`Char const* c_str() const { return storage_.c_str(); }`



`Char const* data() const  { return storage_.c_str(); }`

`iterator begin()              { return storage_.begin(); }`

`const_iterator begin() const  { return storage_.begin(); }`

`const_iterator cbegin() const { return storage_.begin(); }`

`iterator end()                { return storage_.end(); }`

`const_iterator end() const    { return storage_.end(); }`

`const_iterator cend() const   { return storage_.end(); }`

`size_type find(newstring const& s, size_type pos = 0) const {`

`pos = std::min(pos, size());`

`const_iterator result( std::search(begin() + pos, end(),`

`s.begin(), s.end(), Traits::eq) );`

`if (result == end())`

`return npos;`

`else`

`return result - begin();`

`}`

`private:`

`Storage storage_;`

`};`

`template<class Traits>`

`class newstringcmp`

`{`

`public:`

`bool operator()(typename Traits::value_type a, typename Traits::value_type b)`

`const`

`{`

`return Traits::cmp(a, b) < 0;`

`}`

`};`

`template<class Char, class Storage1, class Storage2, class Traits>`

`bool operator <(newstring<Char, Storage1, Traits> const& a,`

`newstring<Char, Storage2, Traits> const& b)`

`{`

`return std::lexicographical_compare(a.begin(), a.end(), b.begin(), b.end(),`

`newstringcmp<Traits>());`

`}`

`template<class Char, class Storage1, class Storage2, class Traits>`

`bool operator ==(newstring<Char, Storage1, Traits> const& a,`

`newstring<Char, Storage2, Traits> const& b)`

`{`

`return std::equal(a.begin(), a.end(), b.begin(), b.end(), Traits::eq);`

`}`

`newstring`类依赖`Traits`来比较字符，并依赖`Storage`来存储字符。`Storage`策略必须提供用于访问字符本身的迭代器以及一些基本的成员函数（`data`、`max_size`、`reserve`、`resize`、`swap`），而`newstring`类则提供公共接口，例如赋值运算符和查找成员函数。

公共比较函数使用标准算法和`Traits`进行比较。请注意，比较函数要求其两个操作数具有相同的`Traits`（否则，如何以有意义的方式比较字符串？），但允许不同的`Storage`。如果你只想知道两个字符串是否包含相同的字符，那么字符串如何存储其内容并不重要。

下一步是编写一些存储策略模板。存储策略以字符类型为参数。最简单的`Storage`是`vector_storage`，它将字符串内容存储在`vector`中。回顾探索 62，C 字符串以空字符结尾。`c_str()`成员函数返回一个指向 C 风格字符数组的指针。为了简化`c_str`的实现，vector 在字符串内容之后存储一个尾随的空字符。清单 67-6 展示了`vector_storage`的部分实现。你可以自行完成其余实现。

清单 67-6. `vector_storage`类模板

`#include <vector>`

`template<class Char>`

`class vector_storage {`

`public:`

`typedef std::size_t size_type;`

`typedef Char value_type;`

`typedef typename std::vector<Char>::iterator iterator;`

`typedef typename std::vector<Char>::const_iterator const_iterator;`

`vector_storage() : string_(1, Char()) {}`

`void swap(vector_storage& storage) { string_.swap(storage.string_); }`

`size_type max_size() const { return string_.max_size() - 1; }`

`void reserve(size_type size) { string_.reserve(size + 1); }`

`void resize(size_type newsize, value_type value) {`

`// 如果字符串增长，覆盖空字符，然后调整大小`

`if (newsize >= string_.size()) {`

`string_[string_.size() - 1] = value;`

`string_.resize(newsize + 1, value);`

`}`

`else`

`string_.resize(newsize + 1);`

`string_[string_.size() - 1] = Char();`

`}`

`Char const* c_str() const { return &string_[0]; }`

`iterator begin()             { return string_.begin(); }`

`const_iterator begin() const { return string_.begin(); }`

`// 跳过 vector 末尾的尾随空字符`

`iterator end()               { return string_.end() - 1; }`



`const_iterator end() const   { return string_.end() - 1; }`

`private:`

`std::vector<Char> string_;`

`};`

编写 `vector_storage` 的唯一难点在于，该向量存储了一个尾随的空字符，以便 `c_str` 函数能够返回一个有效的 C 风格字符数组。因此，`end` 函数必须调整其返回的迭代器。

另一种存储策略是 `array_storage`，它与 `vector_storage` 类似，区别在于它使用了一个 `array`。通过使用数组，所有存储都是局部的。数组大小是字符串的最大容量，但字符串的大小可以在该最大值范围内变化。请编写 `array_storage`。将你的结果与清单 67-7 中的我的结果进行比较。

清单 67-7. `array_storage` 类模板

`#include <algorithm>`

`#include <cstdlib>`

`#include <stdexcept>`

`#include <array>`

`template<class Char, std::size_t MaxSize>`

`class array_storage {`

`public:`

`typedef std::array<Char, MaxSize> array_type;`

`typedef std::size_t size_type;`

`typedef Char value_type;`

`typedef typename array_type::iterator iterator;`

`typedef typename array_type::const_iterator const_iterator;`

`array_storage() : size_(0), string_() { string_[0] = Char(); }`

`void swap(array_storage& storage) {`

`string_.swap(storage.string_);`

`std::swap(size_, storage.size_);`

`}`

`size_type max_size() const { return string_.max_size() - 1; }`

`void reserve(size_type size) {`

`if (size > max_size()) throw std::length_error("reserve");`

`}`

`void resize(size_type newsize, value_type value) {`

`if (newsize > max_size())`

`throw std::length_error("resize");`

`if (newsize > size_)`

`std::fill(begin() + size_, begin() + newsize, value);`

`size_ = newsize;`

`string_[size_] = Char();`

`}`

`Char const* c_str() const { return &string_[0]; }`

`iterator begin()             { return string_.begin(); }`

`const_iterator begin() const { return string_.begin(); }`

`iterator end()               { return begin() + size_; }`

`const_iterator end() const   { return begin() + size_; }`

`private:`

`size_type size_;`

`array_type string_;`

`};`

编写新的字符串类时的一个难点是，你还必须编写新的 I/O 函数。不幸的是，这需要相当多的工作，并且对流类模板和流缓冲区有扎实的理解。处理填充和字段对齐很容易，但 I/O 流中存在一些我尚未涉及的微妙之处，例如与 C 标准 I/O 的集成、将输入流和输出流绑定以便在用户被要求输入之前显示提示等。因此，只需将清单 67-8 中我的解决方案复制到 `newstring.hpp` 中即可。

清单 67-8. `newstring` 的输出函数

`template<class Char, class Storage, class Traits>`

`std::basic_ostream<Char, Traits>&`

`operator<<(std::basic_ostream<Char, Traits>& stream,`

`newstring<Char, Storage, Traits> const& string)`

`{`

`typename std::basic_ostream<Char, Traits>::sentry sentry{stream};`

`if (sentry)`

`{`

`bool needs_fill{stream.width() != 0 and string.size() > stream.width()};`

`bool is_left_adjust{`

`(stream.flags() & std::ios_base::adjustfield) == std::ios_base::left };`

`if (needs_fill and not is_left_adjust)`

`{`

`for (std::size_t i{stream.width() - string.size()}; i != 0; --i)`

`stream.rdbuf()->sputc(stream.fill());`

`}`

`stream.rdbuf()->sputn(string.data(), string.size());`

`if (needs_fill and is_left_adjust)`

`{`

`for (std::size_t i{stream.width() - string.size()}; i != 0; --i)`

`stream.rdbuf()->sputc(stream.fill());`

`}`

`}`

`stream.width(0);`

`return stream;`

`}`

`sentry` 类代表流管理一些簿记工作。输出函数处理填充和对齐。如果你对细节感到好奇，请查阅一本好的参考书。

输入函数也有一个 `sentry` 类，它会代表你跳过前导空白字符。输入函数必须读取字符，直到遇到另一个空白字符、字符串填满或达到宽度限制。我的版本见清单 67-9。

清单 67-9. `newstring` 的输入函数

`template<class Char, class Storage, class Traits>`

`std::basic_istream<Char, Traits>&`

`operator>>(std::basic_istream<Char, Traits>& stream,`

`newstring<Char, Storage, Traits>& string)`

`{`

`typename std::basic_istream<Char, Traits>::sentry sentry{stream};`

`if (sentry)`

`{`

`std::ctype<Char> const& ctype(`

`std::use_facet<std::ctype<Char>>(stream.getloc()) );`

`std::ios_base::iostate state{ std::ios_base::goodbit };`

`std::size_t max_chars{ string.max_size() };`

`if (stream.width() != 0 and stream.width() < max_chars)`

`max_chars = stream.width();`

`string.clear();`

`while (max_chars-- != 0) {`

`typename Traits::int_type c{ stream.rdbuf()->sgetc() };`

`if (Traits::eq_int_type(Traits::eof(), c)) {`

`state |= std::ios_base::eofbit;`

`break; // is_eof`

`}`

`else if (ctype.is(ctype.space, Traits::to_char_type(c)))`

`break;`

`else {`

`string.push_back(Traits::to_char_type(c));`

`stream.rdbuf()->sbumpc();`

`}`

`}`

`if (string.empty())`

`state |= std::ios_base::failbit;`

`stream.setstate(state);`

`stream.width(0);`

`}`

`return stream;`

`}`

`break` 语句会立即退出循环。你可能对这个语句或类似语句很熟悉。有经验的程序员可能会感到惊讶，直到现在才需要用到这个语句的示例。一个原因是我对错误处理一笔带过，而错误处理通常是跳出循环的常见原因。在这个例子中，当输入到达文件末尾或遇到空白字符时，就该退出循环了。与 `break` 对应的是 `continue`，它会立即重新开始循环。在 `for` 循环中，`continue` 会计算循环头的迭代部分，然后计算条件。我在实际编程中很少需要使用 `continue`，也想不出任何合理的例子来使用 `continue`，但为了完整性，我在此提及它。

如你所知，编译器通过将右操作数 `newstring` 的类型与函数参数的类型进行匹配，来找到你的 I/O 运算符。在这个简单的例子中，你可以很容易地看到编译器如何执行匹配并找到正确的函数。将一些命名空间加入其中，并添加一些类型转换，一切就会变得稍微复杂一些。下一节探索将更深入地探讨命名空间以及 C++ 编译器为了找到你的重载函数名（或者找不到它们，以及因此如何解决该问题）所应用的规则。



