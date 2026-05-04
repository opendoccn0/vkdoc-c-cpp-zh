# 70. 元编程

摘要

元编程是指在普通程序编译期间运行的程序编写行为。大多数元程序使用模板对类型进行操作，但你也可以编写 `constexpr` 函数在编译时计算值。元编程需要与普通编程不同的风格，你会发现需要调用迄今为止学到的几乎所有编程技巧。

元编程是指在普通程序编译期间运行的程序编写行为。大多数元程序使用模板对类型进行操作，但你也可以编写 `constexpr` 函数在编译时计算值。元编程需要与普通编程不同的风格，你会发现需要调用迄今为止学到的几乎所有编程技巧。

## 使用 constexpr 处理编译期值

在 C++ 03 中，在编译时处理数值的唯一方法是使用模板和元编程。在 C++ 11 中，更好的方法是使用 `constexpr` 函数。要比较这两种编程风格，请参考清单 51-6，其中展示了 `power10` 函数，用于在编译时计算 10 的幂。等效函数也可以用模板实现，如清单 70-1 所示，这也是本书第一版在编译时计算 10 的幂的方式。

**清单 70-1. 使用模板在编译时计算 10 的幂**

`template<int N>`

`struct power10; // 前向声明`

`template<int N>`

`struct square`

`{`

`// 一个用于计算平方值的元编程函数。`

`enum t { value = N * N };`

`};`

`template<int N, bool Even>`

`struct power10_aux`

`{`

`// 主模板用于奇数 N（Even 为 false）`

`enum t { value = 10 * power10<N - 1>::value };`

`};`

`template<int N>`

`struct power10_aux<N, true>`

`{`

`// 当 N 为偶数时的特化：计算平方值`

`enum t { value = square<power10<N / 2>::value>::value };`

`};`

`template<int N>`

`struct power10`

`{`

`enum t { value = power10_aux<N, N % 2 == 0>::value };`

`};`

`template<>`

`struct power10<0>`

`{`

`enum t { value = 1 };`

`};`

这个元程序与几乎所有模板元程序一样，使用了模板特化和偏特化。该元程序只使用了你在本书中学到的技术，但读起来令人望而生畏且难以理解。计算值的元程序通常可以用 `constexpr` 函数更轻松地编写，正如你在清单 51-6 中看到的那样。

使用 `constexpr` 函数进行元编程比编写普通函数稍难，但比编写模板元程序容易得多。由于 `constexpr` 函数中唯一可执行语句是 `return` 语句，你必须学会以函数式编程的方式思考，使用辅助函数和递归。你只能使用内置类型和可以通过 `constexpr` 构造函数构造的自定义类型。但尽管有这些限制，你仍然可以实现很多功能，例如预计算常量，或通过用户自定义字面量扩展语言。

用户自定义字面量在探险 25 中介绍过。它们与 `constexpr` 结合，可以在编译时扩展语言。例如，如果你经常处理位模式，可能会用十六进制编写常量，并在心里将二进制与十六进制相互转换。如果可以直接用二进制编写字面量会更简单。例如，假设你想编写以下代码：

`enum { answer = 00101010_binary }; // answer == 0x2a == 42`

枚举字面量必须是编译时常量，因此 `_binary` 字面量运算符必须是 `constexpr` 函数。该函数将数字序列解释为二进制数，如清单 70-2 所示。

**清单 70-2. 实现 `_binary` 用户自定义字面量运算符**

`/// 计算二进制整数的一位。`

`/// 通过从 @p digits 中取最右边的十进制数字，如果该数字为 1，`

`/// 则将 1 左移 @p shift 位并与 @p result 按位或，来计算新结果。`

`/// 忽略 0 或 1 以外的数字。递归计算剩余结果。`

`/// @param digits 用户提供的十进制数字，应仅使用 0 和 1`

`/// @param result 到目前为止的数值结果`

`/// @param shift 将 @p digits 中最右边数字左移的位数`

`/// @return 如果 @p digits 为零，返回 @p result；否则返回将 @p digits 转换为二进制的结果`

`constexpr unsigned long long binary_helper(unsigned long long digits,`

`unsigned long long result, int shift)`

`{`

`return digits == 0 ?`

`result :`

`binary_helper(digits / 10,`

`result | ((digits % 10 == 1) << shift),`

`digits % 10 < 2 ? shift + 1 : shift);`

`}`

`constexpr unsigned long long operator"" _binary(unsigned long long digits)`

`{`

`return binary_helper(digits, 0ULL, 0);`

`}`

由于 `constexpr` 函数体只能包含一个 `return` 语句，条件判断需要使用条件运算符，这比 `if` 语句更难读，但也不算太难。`digits` 字符串被视为基数为 2 的数字，忽略除 1 或 0 之外的任何数字。（错误处理是 `constexpr` 函数的一个难点。对于像 `_binary` 运算符这样的 `constexpr` 函数，没有标准方法向用户报告编译时错误。稍后你将学习另一种编写此运算符的方法，该方法允许进行一些错误检查。）这种 `_binary` 字面量的特定实现仅限于看起来像 `unsigned long long` 十进制值的二进制数，因此你无法表达 `unsigned long long` 基数为 2 的全部取值范围。下一节将介绍一种可以消除此限制的技术。



## 可变长度模板参数列表

你可以定义一个接受任意数量模板参数的模板（称为可变参数模板）。这一能力催生了许多编程技巧。虽然大多数技巧由库作者使用，但这并不意味着其他人不能参与其中。要声明一个能接受任意数量参数的模板参数，请在类型模板参数的 `class` 或 `typename` 关键字后，或在值模板参数的类型后使用省略号。这样的参数称为参数包。以下是一些简单示例：

`template<class… Ts> struct List {};`

`template<int… Ns> struct Numbers {};`

使用任意数量的模板参数实例化模板：

`typedef List<int> Int_type;`

`typedef List<char, unsigned char, signed char> Char_types;`

`typedef Numbers<1, 2, 3> One_two_three;`

你也可以声明一个函数参数包，使函数能接受任意数量、任意类型的参数，例如：

`template<class… Types>`

`void list(Types… args);`

当你调用该函数时，参数包包含每个函数参数的类型。在以下示例中，编译器隐式确定 `Types` 模板参数为 `<int, char, std::string>`。

`list(1, 'x', std::string("yz"));`

`sizeof…` 运算符返回参数包中元素的数量。例如，你可以定义一个 `Size` 模板来计算参数包中的参数数量，如下所示：

`template<class… Ts>`

`struct Size { constexpr static std::size_t value = sizeof…(Ts); };`

`static_assert(Size<int, char, long>::value == 3, "oops");`

`static_assert` 声明检查一个编译期布尔表达式，如果条件为假则导致编译器错误。字符串字面量参数是消息文本，你通常希望使用比“oops”更具信息性的内容。使用 `static_assert` 是验证元程序是否按预期工作的好方法。它在普通程序中也很有用。你在编译时能检测到的问题越多越好。

要使用参数包，通常需要用一个模式后跟省略号来展开它。模式可以是参数名、使用该参数的类型、使用函数参数包的表达式等。

清单 70-3 展示了一个 `print()` 函数，它接受一个流，后跟任意数量、任意类型的参数。它通过展开参数包来打印每个值。`std::forward()` 函数将一个值转发给另一个函数，而不改变或复制它（称为“完美转发”）。编译器将包表达式 `std::forward<Types>(rest)…` 展开为针对 `rest` 中每个参数 `r` 的 `std::forward(r)`。通过处处传递右值引用并使用 `std::forward()`，`print()` 函数能以最小开销传递对其参数的引用。注意，没有任何地方对参数包的大小进行测试。该包在编译时展开，当包为空时，一个重载函数会终止展开。

**清单 70-3. 使用函数参数包打印任意值**

`#include <iostream>`

`#include <utility>`

`// 前向声明。`

`template<class… Types>`

`void print(std::ostream& stream, Types&&…);`

`// 打印列表中的第一个值，然后递归`

`// 调用 print() 打印列表的其余部分。`

`template<class T, class… Types>`

`void print_split(std::ostream& stream, T&& head, Types&& … rest)`

`{`

`stream << head << ' ';`

`print(stream, std::forward<Types>(rest)…);`

`}`

`// 当没有更多值可打印时结束递归。`

`void print_split(std::ostream&)`

`{}`

`// 将任意值列表打印到流中。`

`template<class… Types>`

`void print(std::ostream& stream, Types&&… args)`

`{`

`print_split(stream, std::forward<Types>(args)…);`

`}`

`int main()`

`{`

`print(std::cout, 42, 'x', "hello", 3.14159, 0, '\n');`

`}`

你也可以将函数参数包与用户自定义字面量一起使用。你可以将运算符实现为模板函数，而不是接受一个 `unsigned long long` 参数。模板参数是构成字面量的字符。因此，如果源代码包含 `00101010_binary`，则模板参数为 `<'0', '0', '1', '0', '1', '0', '1', '0'>`。因为你事先不知道会有多少个模板参数，所以必须使用参数包，如清单 70-4 所示。

**清单 70-4. 使用函数参数包实现 `_binary` 运算符**

`/// 从位串中提取一位，然后递归。`

`template<char Head, char… Rest>`

`struct binary_helper`

`{`

`constexpr unsigned long long operator()(unsigned long long result) const;`

`};`

`/// 解释位串时终止递归。`

`template<char Head>`

`struct binary_helper<Head>`

`{`

`constexpr unsigned long long operator()(unsigned long long result) const;`

`};`

`template<char Head, char… Rest>`

`constexpr unsigned long long`

`binary_helper<Head, Rest…>::operator()(unsigned long long result)`

`const`

`{`

`static_assert(Head == '0' or Head == '1', "_binary 仅包含 0 或 1");`

`return binary_helper<Rest…>{}(result << 1 | (Head - '0'));`

`}`

`template<char Head>`

`constexpr unsigned long long`

`binary_helper<Head>::operator()(unsigned long long result)`

`const`

`{`

`static_assert(Head == '0' or Head == '1', "_binary 仅包含 0 或 1");`

`return result << 1 | (Head - '0');`

`}`

`template<char… Digits>`

`constexpr unsigned long long operator"" _binary()`

`{`

`return binary_helper<Digits…>{}(0ULL);`

`}`

到现在，你应该已经熟悉这个常见模式了。一个辅助函数剥离第一个模板参数，并用剩余的参数包递归调用自身。偏特化终止递归。函数不能被偏特化，因此清单 70-3 对 `binary_helper` 仿函数进行了偏特化。

作为附带好处，使用模板让你有机会通过 `static_assert` 进行额外的错误检查。因为 `static_assert` 不产生任何可执行代码，你可以在 `constexpr` 函数中使用 `static_assert`。

在定义 `_binary` 后，当你尝试以下声明时，你的编译器会做什么？

`constexpr int two = 2_binary;`

你应该会收到一条关于 `static_assert` 失败的消息。



## 类型即值

使用 `constexpr` 函数可以更轻松地实现基于值的元编程，但许多元编程涉及类型，这需要完全不同的视角。当使用类型进行元编程时，类型扮演了值的角色。由于无法定义变量，只能使用模板参数，因此你需要设计模板来声明存储类型信息所需的模板参数。元程序中的“函数”（有时称为元函数）只是另一个模板，因此其参数就是模板参数。

例如，标准库中包含元函数 `is_same`（定义在 `<type_traits>` 中）。该模板接受两个模板参数，并返回一个类型作为结果。标准库中的元函数会返回一个包含类成员的结果。如果结果是类型，则成员类型定义被称为 `type`。对于像 `is_same` 这样的谓词，其 `type` 成员是一个元编程布尔值。如果两个参数类型相同，则结果为 `std::true_type`（也定义在 `<type_traits>` 中）。如果参数类型不同，则结果为 `std::false_type`。

由于 `true_type` 和 `false_type` 本身也是元编程类型，它们也拥有 `type` 成员类型定义。`true_type::type` 的值是 `true_type`；`false_type` 同理。有时，元程序必须将元编程值视为实际值。因此，表示值的元编程类型拥有一个名为 `value` 的静态数据成员。正如你所料，`true_type::value` 是 `true`，而 `false_type::value` 是 `false`。

你会如何编写 `is_same`？你需要根据模板参数，将成员类型定义 `type` 声明为 `std::true_type` 或 `std::false_type`。一种简单的方法，同时也能方便地获得 `value` 静态数据成员，是根据模板参数从 `true_type` 或 `false_type` 派生 `is_same`。这是偏特化的直接实现，如清单 70-5 所示。

**清单 70-5. 实现 `is_same` 元函数**

`template<class T, class U>`

`struct is_same : std::false_type {};`

`template<class T>`

`struct is_same<T, T> : std::true_type {};`

让我们再编写一个标准库中没有的元函数。这个函数叫做 `promote`。它接受一个模板参数，如果该参数是 `bool`、`short`、`char` 或其变体，则返回 `int`；否则返回参数本身。换句话说，它实现了 C++ 整数提升规则的一个简化子集。你会如何编写 `promote`？这次的结果是纯类型，因此没有 `value` 成员。最简单的方法也是最直接的方法。清单 70-6 展示了一种可能性。

**清单 70-6. `promote` 元函数的一种实现**

`template<class T> struct promote          { typedef T type; };`

`template<> struct promote<bool>           { typedef int type; };`

`template<> struct promote<char>           { typedef int type; };`

`template<> struct promote<signed char>    { typedef int type; };`

`template<> struct promote<unsigned char>  { typedef int type; };`

`template<> struct promote<short>          { typedef int type; };`

`template<> struct promote<unsigned short> { typedef int type; };`

另一种实现 `promote` 的方法是使用模板参数包。假设你有一个元函数 `is_member`，它测试第一个参数是否出现在由其余参数构成的参数包中。也就是说，`is_member<int, char>` 是 `false_type`，而 `is_member<int, short, int, long>` 产生 `true_type`。有了 `is_member`，你将如何实现 `promote`？清单 70-7 展示了一种方法，即对 `is_member` 的结果进行偏特化。

**清单 70-7. `promote` 元函数的另一种实现**

`// 当 IsMember=std::true_type 时的主模板。`

`template<class IsMember, class T>`

`struct get_member {`

`typedef T type;`

`};`

`template<class T>`

`struct get_member<std::false_type, T>`

`{`

`typedef int type;`

`};`

`template<class T>`

`struct promote {`

`typedef typename get_member<typename is_member<T,`

`bool, unsigned char, signed char, char, unsigned short, short>::type, T>::type type;`

`};`

请记住，当命名依赖于模板参数的类型时，需要使用 `typename`。元函数的 `type` 成员无疑属于依赖类型名。此实现使用偏特化根据 `is_member` 的结果来确定类型。使用 `is_member` 来实现 `promote` 可能看起来更复杂，但如果类型列表很长，或者随着应用程序的发展而可能增长，那么 `is_member` 方法似乎更具吸引力。虽然使用 `is_member` 很容易，但编写它却并不简单。还记得清单 70-4 是如何拆分函数包的头部的吗？使用相同的技术来拆分参数包，即编写一个辅助类，该类具有一个 `Head` 模板参数和一个 `Rest` 模板参数包。清单 70-8 展示了一种实现 `is_member` 的方法。

**清单 70-8. 实现 `is_member` 元函数**

`template<class Check, class… Args> struct is_member;`

`// 辅助元函数，用于将 Args 拆分为 Head, Rest`

`template<class Check, class Head, class… Rest>`

`struct is_member_helper :`

`std::conditional<std::is_same<Check, Head>::value,`

`std::true_type,`

`is_member<Check, Rest…>>::type`

`{};`

`/// 测试 Check 是否与 Args 中的某个类型相同。`

`template<class Check, class… Args>`

`struct is_member : is_member_helper<Check, Args…> {};`

`// 针对空 Args 的偏特化`

`template<class Check>`

`struct is_member<Check> : std::false_type {};`

清单 70-8 没有编写针对 `std::false_type` 特化的自定义元函数，而是使用了标准元函数 `std::conditional`。通常，尽可能使用标准库是更好的做法，并且你可以重写清单 70-7 以使用 `std::conditional`。为了帮助你理解这个重要的元函数，下一节将深入讨论 `std::conditional`。



## 条件类型

元编程的一个关键方面是在编译时做出决策。为此，你需要一个条件运算符。标准库在 `<type_traits>` 头文件中提供了两种风格的条件判断。

要测试一个条件，请使用 `std::conditional<Condition, IfTrue, IfFalse>::type`。其中 `Condition` 是一个 `bool` 值，`IfType` 和 `IfFalse` 是类型。如果 `Condition` 为真，`type` 成员是 `IfTrue` 的别名；如果 `Condition` 为假，`type` 成员是 `IfFalse` 的别名。

尝试编写你自己的 `std::conditional` 实现。你的标准库可能有所不同，但不会与清单 70-9 中的解决方案相差太远。

**清单 70-9. 实现 `std::conditional` 的一种方式**

`template<bool Condition, class IfTrue, class IfFalse>`

`struct conditional`

`{`

    `typedef IfFalse type;`

`};`

`template<class IfTrue, class IfFalse>`

`struct conditional<true, IfTrue, IfFalse>`

`{`

   `typedef IfTrue type;`

`};`

另一种看待 `std::conditional` 的方式是将其视为一个由两个类型组成的数组，通过一个 `bool` 值进行索引。那么，由整数索引的类型数组呢？标准库中没有这样的模板，但你可以自己编写一个。使用模板参数包和一个整数选择器。如果选择器无效，则不要定义 `type` 成员别名。例如，`choice<2, int, long, char, float, double>::type` 应该是 `char`，而 `choice<2, int, long>` 则不应声明 `type` 成员。尝试编写 `choice`。同样，你可能需要两个相互递归的类。一个类从参数包中剥离第一个模板参数并递减索引。模板特化终止递归。将你的解决方案与清单 70-10 中的方案进行比较。

**清单 70-10. 实现整数键控类型选择**

`#include <cstddef>`

`#include <type_traits>`

`// 前向声明`

`template<std::size_t, class…>`

`struct choice;`

`// 默认情况：索引减一，丢弃列表头部，并递归。`

`template<std::size_t N, class T, class… Types>`

`struct choice_split {`

    `typedef typename choice<N-1, Types…>::type type;`

`};`

`// 索引为 0：选择列表中的第一个类型。`

`template<class T, class… Ts>`

`struct choice_split<0, T, Ts…> {`

    `typedef T type;`

`};`

`// 将 type 成员定义为 Types 中的第 N 个类型。`

`template<std::size_t N, class… Types>`

`struct choice {`

    `typedef typename choice_split<N, Types…>::type type;`

`};`

`// N 超出范围`

`template<std::size_t N>`

`struct choice<N> {};`

`// 测试`

`static_assert(std::is_same<int,`

  `typename choice<0, int, long, char>::type>::value, "choice<0> 错误");`

`static_assert(std::is_same<long,`

  `typename choice<1, int, long, char>::type>::value, "choice<1> 错误");`

`static_assert(std::is_same<char,`

  `typename choice<2, int, long, char>::type>::value, "choice<2> 错误");`

使用新的 `choice` 模板从多个选项中选取一个。在一个项目中，我为安全性和性能的不同权衡定义了三种迭代器风格。快速迭代器尽可能快地工作，没有安全检查。安全迭代器会进行足够的检查以避免未定义行为。严谨迭代器用于调试，会检查所有可能的情况，而不考虑速度。我可以通过将 `ITERATOR_TYPE` 定义为 0、1 或 2 来选择所需的迭代器风格，例如：

`typedef typename choice<ITERATOR_TYPE,`

    `pedantic_iterator, safe_iterator, fast_iterator>::type iterator;`

## 检查特性

`std::conditional` 的一个变体是 `std::enable_if`。与 `conditional` 类似，`enable_if` 使用一个 `bool` 模板参数来选择用于声明其 `type` 成员别名的类型。不同之处在于，如果条件为假，`enable_if` 根本不会定义任何 `type` 成员（就像索引超出范围时的 `choice` 一样）。使用 `enable_if` 来启用或禁用函数签名或整个类。

一个简单但有点傻的例子是定义一个 `minus` 函数模板。它接受一个有符号数值参数并返回其算术相反数。但如果参数是无符号的呢？通过使用 `enable_if`，你可以确保该函数模板仅为有符号类型定义。使用 `std::numeric_limits`（如果需要回顾 `numeric_limits`，请参考探索 25）来确定一个类型是否有符号。使用 `enable_if` 仅在 `is_signed` 为真时启用该函数，如清单 70-11 所示。

**清单 70-11. 实现整数键控类型选择**

`#include <limits>`

`#include <type_traits>`

`template<class T>`

`typename std::enable_if<std::numeric_limits<T>::is_signed, T>::type`

`minus(T const& x)`

`{`

   `return -x;`

`}`

`enable_if` 的使用看起来有些吓人，所以我们一步一步来。`minus()` 函数模板可以接受任何参数类型 `T`。测试 `numeric_limits` 特性以确定 `T` 是否有符号。如果有符号，`enable_if` 的 `type` 成员将是 `T` 的别名，这正是我们想要的返回类型。但如果 `is_signed` 为假，`enable_if` 不会声明任何 `type` 成员，编译器将发出错误，从而防止用户错误地调用 `minus()`。

你也可以使用 `enable_if` 来启用或禁用整个类。例如，假设你想将 `rational` 的模板参数限制为整数类型。添加一个模板参数并提供一个默认参数，该参数使用 `enable_if` 来测试第一个模板参数是否为整数。如果 `enable_if` 失败，编译器将拒绝整个模板。清单 70-12 展示了使用 `enable_if` 的 `rational` 类骨架。

**清单 70-12. 使用 `enable_if` 特化 `rational` 类**

`#include <limits>`

`#include <type_traits>`

`template<class T, class Enable = typename std::enable_if<std::numeric_limits<T>::is_integer, T>::type>`

`class rational {`

`public:`

   `… 此处为正常的类定义 …`

`};`

`rational<long> okay{1, 2};`

`rational<float> problem{1, 2};`

对 `rational` 的另一个增强是将浮点转换函数限制为真正的浮点类型。像你在 `minus()` 中使用 `enable_if` 一样，编写 `convert` 函数（探索 48）或显式类型转换运算符（探索 68）作为 `rational` 的成员，如下所示：

`template<class T>`

`operator typename std::enable_if<std::is_floating_point<T>::value, T>::type()`

`{`

    `return static_cast<T>(numerator()) / static_cast<T>(denominator());`

`}`

这段代码难以阅读，因此创建一个中间类型会有所帮助。

`template<class T>`

`using EnableIfFloat =`

    `typename std::enable_if<std::is_floating_point<T>::value, T>::type;`

`template<class T>`

`operator typename EnableIfFloat<T>::type ()`

`{`

    `return static_cast<T>(numerator()) / static_cast<T>(denominator());`

`}`

`enable_if` 类模板是一个强大的工具，用于强制执行编译时规则。如果你不是用它来停止编译，而是让编译器继续工作，它会更加强大。下一节将讨论这种编程技术。



## 替换失败并非错误（SFINAE）

由 Daveed Vandevoorde 引入的一项编程技术有一个冗长的名称：SFINAE（发音为 ess-finn-ee），意为“替换失败并非错误”。简而言之，如果编译器尝试实例化一个无效的模板函数，编译器不会将其视为错误，而只是在解析重载时放弃对该实例化的考虑。这样一个简单的概念实际上非常有用。

`enable_if` 并非仅用于引发编译时错误。你也可以将 `enable_if` 与 SFINAE 结合使用，以影响重载解析。例如，假设你正在以某种数据编码格式（如 ASN.1 BER、XDR、JSON 等）写入数据。编码细节对于本练习并不重要。关键在于我们希望以相同方式处理所有整数类型，以相同方式处理所有浮点类型，但整数和浮点类型的处理方式不同。也就是说，我们希望使用模板来减少重复编码的工作量，但针对某些类型需要不同的实现。我们无法对函数进行偏特化，因此必须使用重载。

问题在于如何声明三个名为 `encode` 的模板函数，使得一个函数适用于任何整数类型，另一个适用于任何浮点类型，还有一个适用于字符串。

一种方法是为最大的整数类型和最大的浮点类型声明重载。编译器会将实际类型转换为这些较大的类型。这种方法实现简单，但会带来运行时开销，在某些环境中这种开销可能相当显著。我们需要一个更好的解决方案。

使用 `enable_if`，你可以声明重载的 `encode` 函数，但仅在 `is_integral` 为 true 时启用一个函数，在浮点类型时启用另一个函数，依此类推。目标不是禁用 `encode()` 函数，而是引导编译器的重载解析。

`<type_traits>` 头文件包含多个内省特性。每个类型都被归类为类、枚举、整数、浮点等。为了展示它们的工作原理，我将使用 `std::is_integral` 而非 `numeric_limits` 来测试整数类型。本书并非关于二进制数据编码，因此本例的核心内容将向流中写入文本，但这足以说明如何使用 `enable_if`。

正常的重载规则仍然适用。也就是说，不同的函数必须具有不同的参数。因此，将 `enable_if` 用于返回类型并无帮助。这次，`enable_if` 将作为 `encode` 的另一个参数使用，但带有一个默认值，从而对调用者隐藏该参数。（注意，将其用作函数的主要参数是行不通的，因为这会破坏编译器从函数参数类型推导模板类型的能力。）具体来说，`enable_if` 参数被设置为指针类型，并以 `nullptr` 作为默认值，以确保没有额外的代码来构造或传递这个额外的参数。通过内联，编译器甚至可以优化掉这个额外的参数，因此没有运行时开销。清单 70-13 展示了解决此问题的一种方法。

**清单 70-13. 使用 `enable_if` 引导重载解析**

`#include <iostream>`

`#include <type_traits>`

`template<class T>`

`void encode(std::ostream& stream, T const& int_value,`

`typename std::enable_if<std::is_integral<T>::value, T>::type* = nullptr)`

`{`

`// 所有整数类型最终都会到达这里。`

`stream << "int: " << int_value << '\n';`

`}`

`template<class T>`

`void encode(std::ostream& stream, T const& enum_value,`

`typename std::enable_if<std::is_enum<T>::value>::type* = nullptr)`

`{`

`// 所有枚举类型最终都会到达这里。`

`// 记录底层的整数值。`

`stream << "enum: " <<`

`static_cast<typename std::underlying_type<T>::type>(enum_value) << '\n';`

`}`

`template<class T>`

`void encode(std::ostream& stream, T const& float_value,`

`typename std::enable_if<std::is_floating_point<T>::value>::type* = nullptr)`

`{`

`// 所有浮点类型最终都会到达这里。`

`stream << "float: " << float_value << '\n';`

`}`

`// enable_if 形式与普通重载协同工作`

`void encode(std::ostream& stream, std::string const& string_value)`

`{`

`stream << "str: " << string_value << '\n';`

`}`

`int main()`

`{`

`encode(std::cout, 1);`

`enum class color { red, green, blue };`

`encode(std::cout, color::blue);`

`encode(std::cout, 3.0);`

`encode(std::cout, std::string("string"));`

`}`

至此，你对 C++ 11 的探索就结束了。下一个也是最后一个探索是一个总结项目，旨在整合你所学到的所有知识。我希望你享受这段旅程，并计划进行更多探索，以完善你对这门语言的理解和掌握。

