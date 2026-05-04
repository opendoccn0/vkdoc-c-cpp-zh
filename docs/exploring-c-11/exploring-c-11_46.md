# 46. 更多运算符

**摘要**

C++ 有很多运算符。非常多。到目前为止，我已经介绍了大多数程序所需的基本运算符：算术、比较、赋值、下标和函数调用。现在是时候介绍更多运算符了：额外的赋值运算符、条件运算符（就像在表达式中间有一个 `if` 语句）以及逗号运算符（最常用于 `for` 循环中）。

C++ 有很多运算符。非常多。到目前为止，我已经介绍了大多数程序所需的基本运算符：算术、比较、赋值、下标和函数调用。现在是时候介绍更多运算符了：额外的赋值运算符、条件运算符（就像在表达式中间有一个 `if` 语句）以及逗号运算符（最常用于 `for` 循环中）。



## 条件运算符

条件运算符是 C++ 运算符家族中一个独特的成员，它是一个三元运算符，即接受三个操作数的运算符。

`condition ? true-part : false-part`

条件是一个布尔表达式。如果条件求值为 true，整个表达式的结果就是 true-part；如果条件为 false，结果就是 false-part。与 `if` 语句类似，只会对其中一个部分进行求值，未选择的分支会被跳过。例如，以下语句是完全安全的：

`std::cout << (x == 0 ? 0 : y / x);`

如果 `x` 为零，则 `y / x` 表达式不会被求值，因此永远不会发生除零错误。条件运算符的优先级非常低，所以你经常会看到它被写在括号内。条件表达式可以作为赋值表达式的右值。因此，以下表达式根据 `test` 的真假，将 42 或 24 赋值给 `x`。

`x = test ? 42 : 24;`

同样，赋值表达式也可以作为条件表达式的 true-part 或 false-part。也就是说，以下表达式：

`x ? y = 1 : y = 2;`

会被解析为：

`x ? (y = 1) : (y = 2);`

true-part 和 false-part 必须是类型相同或兼容的表达式，即编译器能够自动将一种类型转换为另一种类型，从而确保整个条件表达式具有明确的类型。例如，你可以混合使用整数和浮点数；表达式的结果将是浮点数。如果 `x` 为正数，以下语句将打印 `10.000000`：

`std::cout << std::fixed << (x > 0 ? 10 : 42.24) << '\n';`

不要将条件运算符用作 `if` 语句的替代品。如果可以选择，请使用 `if` 语句，因为语句几乎总是比条件表达式更容易阅读和理解。在 `if` 语句不可行的情况下，再使用条件表达式。例如，在构造函数中初始化数据成员时，不允许使用 `if` 语句。虽然你可以为复杂条件编写一个成员函数，但对于简单条件，也可以使用条件表达式。

例如，`rational` 类（上次出现在探索 45 中）将分子和分母作为构造函数参数。该类确保其分母始终为正数。如果分母为负数，它会将分子和分母同时取反。在之前的探索中，我让 `reduce()` 成员函数承担了额外职责，例如检查分母是否为零以及分母是否为负数，以便反转分子和分母的符号。这种设计的优点是将有理数转换为规范形式所需的所有代码集中在一起。另一种设计是分离职责，让构造函数在调用 `reduce()` 之前检查分母。如果分母为零，构造函数抛出异常；如果分母为负数，构造函数将分子和分母取反。这种替代设计使 `reduce()` 更简单，而简单的函数比复杂的函数更不容易出错。清单 46-1 展示了如何使用条件运算符实现这一点。

**清单 46-1. 在构造函数的初始化器中使用条件表达式**

`/// 从分子和分母构造一个有理数对象。`
`/// 如果分母为零，抛出 zero_denominator 异常。如果分母`
`/// 为负数，通过将分子和分母取反来规范化该值。`
`/// @post denominator_ > 0`
`/// @throws zero_denominator`
`rational::rational(int num, int den)`
`: numerator_{den < 0 ? -num : num},`
`denominator_{den == 0 ? throw zero_denominator("0 denominator") :`
`(den < 0 ? -den : den)}`
`{`
`reduce();`
`}`

`throw` 表达式的类型是 `void`，但编译器知道它不会返回，因此你可以将其用作条件表达式的一个（或两个）部分。整个表达式的类型是非抛出部分的类型（如果两部分都抛出异常，则为 `void`）。

换句话说，如果 `den` 为零，表达式的 true-part 会抛出异常。如果条件为 false，则执行 false-part，而 false-part 本身又是一个条件表达式，用于计算 `den` 的绝对值。分子的初始化器也检查了 `den`，如果为负数，它也会将分子取反。

你可能和我一样，觉得使用条件表达式会使代码更难阅读。条件运算符在 C++ 程序中广泛使用，因此你必须习惯阅读它。如果你觉得条件表达式过于复杂，可以编写一个单独的私有成员函数来完成这项工作，并通过调用该函数来初始化成员，如清单 46-2 所示。

**清单 46-2. 使用函数和条件语句代替条件表达式**

`/// 从分子和分母构造一个有理数对象。`
`/// 如果分母为零，抛出 zero_denominator 异常。如果分母`
`/// 为负数，通过将分子和分母取反来规范化该值。`
`/// @post denominator_ > 0`
`/// @throws zero_denominator`
`rational::rational(int num, int den)`
`: numerator_{den < 0 ? -num : num}, denominator_{init_denominator(den)}`
`{`
`reduce();`
`}`

`/// 返回 denominator_ 成员的初始值。此函数仅用于`
`/// 构造函数的初始化列表。`
`int rational::init_denominator(int den)`
`{`
`if (den == 0)`
`throw zero_denominator("0 denominator");`
`else if (den < 0)`
`return -den;`
`else`
`return den;`
`}`

在编写新代码时，使用你最喜欢的技术，但请习惯阅读这两种编程风格。

## 短路运算符

C++ 允许你重载 `and` 和 `or` 运算符，但你必须抵制这种诱惑。重载这些运算符会破坏它们的一个关键优势：短路求值。

回顾探索 12，`and` 和 `or` 运算符在不需要时不会对它们的右操作数进行求值。这对于内置运算符来说是成立的，但如果你重载它们，情况就不同了。当你重载布尔运算符时，它们会变成普通函数，而 C++ 总是在调用函数之前对函数参数进行求值。因此，重载后的 `and` 和 `or` 运算符的行为与内置运算符不同，这种差异使得它们的实用性大大降低。

提示

不要重载 `and` 和 `or` 运算符。



## 逗号运算符

逗号（`,`）扮演着多种角色：它在函数调用中分隔实参，在函数声明中分隔形参，在声明中分隔声明符，并在构造函数的初始化列表中分隔初始化项。在所有这些情况下，逗号都是一个标点符号，即语法的一部分，其作用仅在于标示一个事物（实参、声明符等）的结束和另一个事物的开始。它本身也是一个运算符，这是同一符号的完全不同的用途。作为运算符的逗号分隔两个表达式；它先计算左侧操作数，然后计算右侧操作数，右侧操作数的结果将成为整个表达式的结果。左侧操作数的值被忽略。

起初，这个运算符似乎有点多余。毕竟，写下面这样的代码有什么意义呢：

`x = 1 + 2, y = x + 3, z = y + 4`

而不是：

`x = 1 + 2;`

`y = x + 3;`

`z = y + 4;`

逗号运算符并非旨在替代编写独立的语句。然而，有一种情况是，无法使用多条语句，但必须计算多个表达式。我说的正是 `for` 循环。

假设你想实现 `search` 算法。实现一个完全通用的算法需要你尚未学到的技术，但你可以编写一个能用于 `vector<int>` 迭代器的函数。基本思路很简单：`search` 遍历一个搜索范围，试图找到与匹配范围中元素相等的元素序列。它每次在搜索范围中前进一个元素，测试是否从该元素开始匹配。如果是，则返回一个指向匹配起始位置的迭代器。如果未找到匹配，`search` 返回结束迭代器。为了检查匹配，使用一个嵌套循环来比较两个范围中的连续元素。清单 46-3 展示了实现此函数的一种方式。

**清单 46-3. 在整数向量中搜索匹配子范围**

`#include <vector>`

`typedef std::vector<int>::iterator viterator;`

`typedef std::vector<int>::difference_type vdifference;`

`viterator search(viterator first1,viterator last1,viterator first2,viterator last2)`

`{`

`// s1 是第一个范围中未测试部分的大小`

`// s2 是第二个范围的大小`

`// 当 s2 > s1 时结束搜索，因为如果搜索范围的剩余部分小于测试范围，则不可能匹配。`

`// 外层循环的每次迭代将搜索范围缩小一个元素，并推进 first1 迭代器。`

`// 内层循环从 first1 开始搜索匹配。`

`for (vdifference s1(last1-first1), s2(last2-first2); s2 <= s1;` `--s1, ++first1` `)`

`{`

`// 从 first1 开始是否有匹配？`

`viterator f2(first2);`

`for (viterator f1(first1);`

`f1 != last1 and f2 != last2 and *f1 == *f2;`

`++f1, ++f2)`

`{`

`// 子序列到目前为止匹配，因此继续检查。`

`// 所有工作都在循环头中完成，因此循环体为空。`

`}`

`if (f2 == last2)`

`return first1;     // 匹配从 first1 开始`

`}`

`// 无匹配`

`return last1;`

`}`

加粗的行展示了逗号运算符。第一个 `for` 循环的初始化部分并未调用逗号运算符。声明中的逗号只是声明符之间的分隔符。逗号运算符出现在循环的后迭代部分。由于 `for` 循环的后迭代部分是一个表达式，你不能使用多条语句来递增多个对象。相反，你必须在单个表达式中完成。因此，需要逗号运算符。

另一方面，一些程序员倾向于避免使用逗号运算符，因为生成的代码可能难以阅读。重写清单 46-3，使其不使用逗号运算符。你更喜欢哪个版本的函数？________________ 清单 46-4 展示了我编写的、不使用逗号运算符的 `search` 版本。

**清单 46-4. 不使用逗号运算符的 `search` 函数**

`#include <vector>`

`typedef std::vector<int>::iterator viterator;`

`typedef std::vector<int>::difference_type vdifference;`

`viterator search(viterator first1,viterator last1,viterator first2,viterator last2)`

`{`

`// s1 是第一个范围中未测试部分的大小`

`// s2 是第二个范围的大小`

`// 当 s2 > s1 时结束搜索，因为如果搜索范围的剩余部分小于测试范围，则不可能匹配。`

`// 外层循环的每次迭代将搜索范围缩小一个元素，并推进 first1 迭代器。`

`// 内层循环从 first1 开始搜索匹配。`

`for (vdifference s1(last1-first1), s2(last2-first2); s2 <= s1; --s1)`

`{`

`// 从 first1 开始是否有匹配？`

`viterator f2(first2);`

`for (viterator f1(first1); f1 != last1 and f2 != last2 and *f1 == *f2; )`

`{`

`++f1;`

`++f2;`

`}`

`if (f2 == last2)`

`return first1;     // 匹配从 first1 开始`

`++first1;`

`}`

`// 无匹配`

`return last1;`

`}`

逗号运算符的优先级非常低，甚至低于赋值运算符和条件运算符。例如，如果循环需要以步长 2 推进对象，你可以将赋值表达式与逗号运算符结合使用。

`for (int i{0}, j{size-1}; i < j; i += 2, j -= 2) do_something(i, j);`

顺便提一下，C++ 允许你重载逗号运算符，但你不应利用此特性。逗号是如此基础，C++ 程序员能迅速理解其标准用法。如果逗号不具有其通常含义，阅读你代码的人会感到困惑、迷茫，并在试图理解它时受阻。



## 算术赋值运算符

除了常规的算术运算符外，C++ 还提供了将算术运算与赋值相结合的赋值运算符：`+=`、`-=`、`*=`、`/=` 和 `%=`。赋值运算符 `x += y` 是 `x = x + y` 的简写形式，其他特殊赋值运算符也遵循同样的规则。因此，如果 `x` 是数值类型，以下三个表达式是等价的：

`x = x + 1;`

`x += 1;`

`++x;`

特殊赋值运算符的优势在于 `x` 只被求值一次，当 `x` 是一个复杂表达式时，这会带来很大便利。如果 `data` 的类型是 `std::vector<int>`，你认为以下两个等价表达式中，哪一个更易于阅读和理解？

`data.at(data.size() / 2) = data.at(data.size() / 2) + 10;`

`data.at(data.size() / 2) += 10;`

清单 46-5 展示了 `rational` 类中 `*=` 运算符的一个示例实现。

**清单 46-5. 实现乘法赋值运算符**

`rational& rational::operator*=(rational const& rhs)`

`{`

  `numerator_ *= rhs.numerator();`

  `denominator_ *= rhs.denominator();`

  `reduce();`

  `return *this;`

`}`

`operator*=` 的返回类型是引用 `rational&`。返回值是 `*this`。虽然编译器允许你使用任何返回类型和值，但惯例是赋值运算符应返回对象的引用，即一个左值。即使你的代码从不使用返回值，许多程序员也会使用赋值的结果，因此不要使用 `void` 作为返回类型。

`rational r;`

`while ((r += rational{1,10}) != 2) do_something(r);`

通常，实现一个算术运算符（例如 `+`）最简单的方法是先实现对应的赋值运算符。然后基于该赋值运算符来实现自由运算符，如清单 46-6 中 `rational` 类所示。

**清单 46-6. 基于赋值运算符重新实现乘法**

`rational operator*(rational const& lhs, rational const& rhs)`

`{`

  `rational result{lhs};`

  `result *= rhs;`

  `return result;`

`}`

为 `rational` 类实现 `/=`, `+=`, 和 `-=` 运算符。你可以用多种方式实现这些运算符。我建议将算术逻辑放在赋值运算符中，并像处理乘法运算符那样，重新实现 `/`、`+` 和 `-` 运算符来使用这些赋值运算符。我的解决方案见清单 46-7。

**清单 46-7. 其他算术赋值运算符**

`rational& rational::operator+=(rational const& rhs)`

`{`

  `numerator_ = numerator() * rhs.denominator() + rhs.numerator() * denominator();`

  `denominator_ *= rhs.denominator();`

  `reduce();`

  `return *this;`

`}`

`rational& rational::operator-=(rational const& rhs)`

`{`

  `numerator_ = numerator() * rhs.denominator() - rhs.numerator() * denominator();`

  `denominator_ *= rhs.denominator();`

  `reduce();`

  `return *this;`

`}`

`rational& rational::operator/=(rational const& rhs)`

`{`

  `if (rhs.numerator() == 0)`

    `throw zero_denominator{"divide by zero"};`

  `numerator_ *= rhs.denominator();`

  `denominator_ *= rhs.numerator();`

  `if (denominator_ < 0)`

  `{`

    `denominator_ = -denominator_;`

    `numerator_ = -numerator_;`

  `}`

  `reduce();`

  `return *this;`

`}`

因为 `reduce()` 不再检查分母是否为负数，任何可能将分母变为负数的函数都必须进行检查。由于分母始终为正，你知道 `operator+=` 和 `operator-=` 不会导致分母变为负数。只有 `operator/=` 引入了这种可能性，因此只有该函数需要检查。

## 自增与自减

让我们为 `rational` 类添加自增（`++`）和自减（`--`）运算符。因为这些运算符会修改对象，我建议将它们实现为成员函数，尽管 C++ 也允许你使用自由函数。为 `rational` 类实现前缀自增运算符。将你的函数与清单 46-8 中的实现进行比较。

**清单 46-8. `rational` 的前缀自增运算符**

`rational& rational::operator++()`

`{`

`numerator_ += denominator_;`

`return *this;`

`}`

我相信你无需额外帮助就能实现自减运算符。与算术赋值运算符类似，前缀 `operator++` 返回对象的引用。

接下来是后缀运算符。实现运算符的主体很容易，只需要额外一行代码。但是，你必须注意返回类型。后缀运算符不能简单地返回 `*this`，因为它们返回的是对象的原始值，而不是新值。因此，这些运算符不能返回引用。相反，它们必须返回一个普通的 `rational` 右值。

但是如何声明这个函数呢？一个类不能有两个同名（`operator++`）且参数相同的独立函数。你需要一种方法来告诉编译器，一个 `operator++` 的实现是前缀，另一个是后缀。

解决方案是：当编译器调用自定义的后缀自增或自减运算符时，它会额外传递一个整数 `0` 作为参数。后缀运算符不需要这个额外参数的值；它只是一个用来区分前缀和后缀的占位符。

因此，当你声明一个带有额外 `int` 类型参数的 `operator++` 时，你就是在声明后缀运算符。声明运算符时，省略额外参数的名称。这告诉编译器该函数不使用这个参数，因此编译器不会发出关于未使用函数参数的警告。为 `rational` 实现后缀自增和自减运算符。清单 46-9 展示了我给出的解决方案。

**清单 46-9. 后缀自增和自减运算符**

`rational rational::operator++(int)`

`{`

`rational result{*this};`

`numerator_ += denominator_;`

`return result;`

`}`

`rational rational::operator--(int)`

`{`

`rational result{*this};`

`numerator_ -= denominator_;`

`return result;`

`}`

当我们的重构项目尘埃落定后，请看清单 46-10 中焕然一新的、改进后的 `rational` 类定义。

**清单 46-10. `rational` 类定义**

`#ifndef RATIONAL_HPP_`

`#define RATIONAL_HPP_`

`#include <iostream>`

`#include <stdexcept>`

`#include <string>`

`/// 用一个分子和一个分母表示一个有理数（分数）。`

`class rational`

`{`

`public:`

`class zero_denominator : public std::logic_error`

`{`

`public:`

`zero_denominator(std::string const& what) : logic_error{what} {}`

`};`

`rational(): rational{0} {}`

`rational(int num): numerator_{num}, denominator_{1} {}`

`rational(int num, int den);`

`rational(double r);`

`int numerator()              const { return numerator_; }`

`int denominator()            const { return denominator_; }`

`float as_float()             const;`

`double as_double()           const;`

`long double as_long_double() const;`

`rational& operator=(int); // 优化，避免不必要的 reduce() 调用`

`rational& operator+=(rational const& rhs);`

`rational& operator-=(rational const& rhs);`

`rational& operator*=(rational const& rhs);`

`rational& operator/=(rational const& rhs);`

`rational& operator++();`

`rational& operator--();`

`rational operator++(int);`

`rational operator--(int);`

`private:`

`/// 通过最大公约数约简分子和分母。`

`void reduce();`

`/// 约简分子和分母，并规范化两者的符号，`

`/// 即确保分母不为负。`

`void normalize();`

`/// 返回 denominator_ 的初始值。如果 @p den 为零，`

`/// 则抛出 zero_denominator 异常。始终返回正数。`

`int init_denominator(int den);`

`int numerator_;`

`int denominator_;`



`};`

`/// 使用欧几里得算法计算两个整数的最大公约数。`

`int gcd(int n, int m);`

`rational abs(rational const& r);`

`rational operator-(rational const& r);`

`rational operator+(rational const& lhs, rational const& rhs);`

`rational operator-(rational const& lhs, rational const& rhs);`

`rational operator*(rational const& lhs, rational const& rhs);`

`rational operator/(rational const& lhs, rational const& rhs);`

`bool operator==(rational const& a, rational const& b);`

`bool operator<(rational const& a, rational const& b);`

`inline bool operator!=(rational const& a, rational const& b)`

`{`

`return not (a == b);`

`}`

`inline bool operator<=(rational const& a, rational const& b)`

`{`

`return not (b < a);`

`}`

`inline bool operator>(rational const& a, rational const& b)`

`{`

`return b < a;`

`}`

`inline bool operator>=(rational const& a, rational const& b)`

`{`

`return not (b > a);`

`}`

`std::istream& operator>>(std::istream& in, rational& rat);`

`std::ostream& operator<<(std::ostream& out, rational const& rat);`

`#endif`

下一个探索是你的第二个项目。既然你已经了解了类、继承、运算符重载和异常，你已经准备好应对一些严肃的 C++ 编码了。

