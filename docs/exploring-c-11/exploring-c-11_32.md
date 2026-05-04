# 32. 赋值与初始化

摘要

完成 `rational` 类型这一阶段的最后一步是编写赋值运算符并改进构造函数。事实证明，C++ 会为你完成一些工作，但你通常希望对这些工作进行微调。让我们来了解如何做到这一点。

完成 `rational` 类型这一阶段的最后一步是编写赋值运算符并改进构造函数。事实证明，C++ 会为你完成一些工作，但你通常希望对这些工作进行微调。让我们来了解如何做到这一点。



## 赋值运算符

到目前为止，所有`rational`运算符都是自由函数。赋值运算符则不同。C++ 标准要求它必须是一个成员函数。编写此函数的一种方法如清单 32-1 所示。

**清单 32-1. 赋值运算符的第一个版本**

`struct rational`

`{`

  `rational(int num, int den)`

  `: numerator{num}, denominator{den}`

  `{`

    `reduce();`

  `}`

  `rational` `&` `operator=(rational const` `&` `rhs)`

  `{`

    `numerator = rhs.numerator;`

    `denominator = rhs.denominator;`

    `reduce();`

    `return *this;`

  `}`

  `int numerator;`

  `int denominator;`

`};`

有几点需要进一步说明。当你将运算符实现为自由函数时，每个操作数需要一个参数。因此，二元运算符需要一个双参数函数，而一元运算符需要一个单参数函数。成员函数则不同，因为对象本身就是一个操作数（始终是左操作数），并且该对象对所有成员函数都是隐式可用的；因此，你需要少一个参数。二元运算符需要一个参数（如清单 32-1 所示），而一元运算符不需要参数（后续会有示例）。

赋值运算符的惯例是返回一个对外层类型的引用。要返回的值是对象本身。你可以通过表达式 `*this` 获取该对象（`this` 是一个保留关键字）。

因为 `*this` 就是对象本身，另一种引用成员的方法是使用点运算符（例如，`(*this).numerator`）而不是直接使用 `numerator`。`(*this).numerator` 的另一种写法是 `this->numerator`。含义相同；这种替代语法主要是为了方便。对于这些简单的函数，编写 `this->` 并非必要，但这通常是个好主意。当你阅读一个成员函数，并且难以区分成员和非成员时，这便是一个信号，表明你需要通过在成员名称前使用 `this->` 来帮助读者。清单 32-2 展示了显式使用 `this->` 的赋值运算符。

**清单 32-2. 显式使用 `this->` 的赋值运算符**

`rational& operator=(rational const& that)`

`{`

  `this->numerator = that.numerator;`

  `this->denominator = that.denominator;`

  `reduce();`

  `return *this;`

`}`

右操作数可以是任何你想要的类型。例如，你可能希望优化将整数赋值给 `rational` 对象的操作。根据编译器自动转换的规则，赋值运算符的工作方式使得编译器将此类赋值（例如，`r = 3`）视为先隐式构造一个临时的 `rational` 对象，然后将一个 `rational` 对象赋值给另一个。

编写一个接受 int 参数的赋值运算符。将你的解决方案与我的进行比较，我的方案如清单 32-3 所示。

**清单 32-3. 将整数赋值给 `rational`**

`rational& operator=(int num)`

`{`

  `this->numerator = num;`

  `this->denominator = 1; // 无需调用 reduce()`

  `return *this;`

`}`

如果你不编写赋值运算符，编译器会为你生成一个。对于简单的 `rational` 类型，编译器生成的赋值运算符恰好与清单 32-2 中的工作方式完全相同，因此实际上无需自己编写（教学目的除外）。当编译器为你编写代码时，人类读者很难知道哪些函数是实际定义的。此外，记录这些隐式函数也更加困难。因此，C++ 11 允许你通过在声明（而非定义）后使用 `=default` 而不是函数体，来明确声明你希望编译器为你提供某个特殊函数。

`rational& operator=(rational const&) = default;`

## 构造函数

编译器也会自动编写一个构造函数，具体来说，就是通过从另一个 `rational` 对象复制所有数据成员来构造一个 `rational` 对象。这被称为复制构造函数。任何时候你将 `rational` 参数按值传递给函数，编译器都会使用复制构造函数将参数值复制到形参。任何时候你定义一个 `rational` 变量并用另一个 `rational` 值初始化它，编译器都会通过调用复制构造函数来构造该变量。

与赋值运算符一样，编译器的默认实现正是我们自己会编写的内容，因此无需编写复制构造函数。与赋值运算符一样，你可以明确声明你希望编译器提供其默认的复制构造函数。

`rational(rational const&) = default;`

如果你没有为某个类型编写任何构造函数，编译器还会创建一个不带参数的构造函数，称为默认构造函数。当你定义一个自定义类型的变量且未为其提供初始化器时，编译器会使用默认构造函数。编译器对默认构造函数的实现仅仅是为每个数据成员调用其默认构造函数。如果某个数据成员是内置类型，则该成员保持未初始化状态。换句话说，如果我们没有为 `rational` 编写任何构造函数，任何 `rational` 变量都将未初始化，因此其 numerator 和 denominator 将包含垃圾值。这很糟糕——非常糟糕。所有运算符都假定 `rational` 对象已被化简为标准形式。如果你将一个未初始化的 `rational` 对象传递给它们，它们将会失败。解决方案很简单：不要让编译器编写其默认构造函数。相反，你自己编写一个。

你所要做的就是编写任意一个构造函数。这将阻止编译器编写其自己的默认构造函数。（它仍然会编写其自己的复制构造函数。）

早些时候，我们为 `rational` 类型编写了一个构造函数，但它不是默认构造函数。因此，你不能定义一个 `rational` 变量并让它保持未初始化状态，或者用空花括号初始化它。（你在编写自己的测试程序时可能遇到过这个问题。）未初始化的数据是个坏主意，而拥有默认构造函数是个好主意。因此，编写一个默认构造函数，以确保没有初始化器的 `rational` 变量仍然具有一个明确定义的值。你应该使用什么值？我推荐零，这符合诸如 `string` 和 `vector` 等类型默认构造函数的精神。为 `rational` 编写一个默认构造函数，将值初始化为零。

将你的解决方案与我的进行比较，我的方案如清单 32-4 所示。

**清单 32-4. `rational` 的重载构造函数**

`rational()`

`: numerator{0}, denominator{1}`

`{}`



## 整合所有内容

在暂时告别 `rational` 类型之前（只是暂时，我们还会回来），让我们把所有部分整合起来，这样你就能看到在过去四次探索中取得的成果。清单 32-5 展示了 `rational` 及其相关运算符的完整定义。

**清单 32-5. `rational` 及其运算符的完整定义**

`#include <cassert>`

`#include <cstdlib>`

`#include <istream>`

`#include <ostream>`

`#include <sstream>`

`/// 使用欧几里得算法计算两个整数的最大公约数。`

`int gcd(int n, int m)`

`{`

`n = std::abs(n);`

`while (m != 0) {`

`int tmp(n % m);`

`n = m;`

`m = tmp;`

`}`

`return n;`

`}`

`/// 表示一个有理数（分数），包含分子和分母。`

`struct rational`

`{`

`rational()`

`: numerator{0}, denominator{1}`

`{/*空*/}`

`rational(int num)`

`: numerator{num}, denominator{1}`

`{/*空*/}`

`rational(int num, int den)`

`: numerator{num}, denominator{den}`

`{`

`reduce();`

`}`

`rational(double r)`

`: rational{static_cast<int>(r * 10000), 10000}`

`{/*空*/}`

`rational& operator=(rational const& that)`

`{`

`this->numerator = that.numerator;`

`this->denominator = that.denominator;`

`reduce();`

`return *this;`

`}`

`float as_float()`

`{`

`return static_cast<float>(numerator) / denominator;`

`}`

`double as_double()`

`{`

`return static_cast<double>(numerator) / denominator;`

`}`

`long double as_long_double()`

`{`

`return static_cast<long double>(numerator) /`

`denominator;`

`}`

`/// 赋值分子和分母，然后化简为标准形式。`

`void assign(int num, int den)`

`{`

`numerator = num;`

`denominator = den;`

`reduce();`

`}`

`/// 通过最大公约数化简分子和分母。`

`void reduce()`

`{`

`assert(denominator != 0);`

`if (denominator < 0)`

`{`

`denominator = -denominator;`

`numerator = -numerator;`

`}`

`int div{gcd(numerator, denominator)};`

`numerator = numerator / div;`

`denominator = denominator / div;`

`}`

`int numerator;`

`int denominator;`

`};`

`/// 有理数的绝对值。`

`rational abs(rational const& r)`

`{`

`return rational{std::abs(r.numerator), r.denominator};`

`}`

`/// 有理数的一元取反。`

`rational operator-(rational const& r)`

`{`

`return rational{-r.numerator, r.denominator};`

`}`

`/// 有理数加法。`

`rational operator+(rational const& lhs, rational const& rhs)`

`{`

`return rational{lhs.numerator * rhs.denominator + rhs.numerator * lhs.denominator,`

`lhs.denominator * rhs.denominator};`

`}`

`/// 有理数减法。`

`rational operator-(rational const& lhs, rational const& rhs)`

`{`

`return rational{lhs.numerator * rhs.denominator - rhs.numerator * lhs.denominator,`

`lhs.denominator * rhs.denominator};`

`}`

`/// 有理数乘法。`

`rational operator*(rational const& lhs, rational const& rhs)`

`{`

`return rational{lhs.numerator * rhs.numerator, lhs.denominator * rhs.denominator};`

`}`

`/// 有理数除法。`

`/// TODO: 检查除零错误`

`rational operator/(rational const& lhs, rational const& rhs)`

`{`

`return rational{lhs.numerator * rhs.denominator, lhs.denominator * rhs.numerator};`

`}`

`/// 比较两个有理数是否相等。`

`bool operator==(rational const& a, rational const& b)`

`{`

`return a.numerator == b.numerator and a.denominator == b.denominator;`

`}`

`/// 比较两个有理数是否不等。`

`inline bool operator!=(rational const& a, rational const& b)`

`{`

`return not (a == b);`

`}`

`/// 比较两个有理数的小于关系。`

`bool operator<(rational const& a, rational const& b)`

`{`

`return a.numerator * b.denominator < b.numerator * a.denominator;`

`}`

`/// 比较两个有理数的小于等于关系。`

`inline bool operator<=(rational const& a, rational const& b)`

`{`

`return not (b < a);`

`}`

`/// 比较两个有理数的大于关系。`

`inline bool operator>(rational const& a, rational const& b)`

`{`

`return b < a;`

`}`

`/// 比较两个有理数的大于等于关系。`

`inline bool operator>=(rational const& a, rational const& b)`

`{`

`return not (b > a);`

`}`

`/// 读取一个有理数。`

`/// 格式为 @em 整数 @c / @em 整数。`

`std::istream& operator>>(std::istream& in, rational& rat)`

`{`

`int n{0}, d{0};`

`char sep{'\0'};`

`if (not (in >> n >> sep))`

`// 读取分子或分隔符时出错。`

`in.setstate(in.failbit);`

`else if (sep != '/')`

`{`

`// 将 sep 推回输入流，以便下一次输入操作读取它。`

`in.unget();`

`rat.assign(n, 1);`

`}`

`else if (in >> d)`

`// 成功读取分子、分隔符和分母。`

`rat.assign(n, d);`

`else`

`// 读取分母时出错。`

`in.setstate(in.failbit);`

`return in;`

`}`

`/// 写入一个有理数。`

`/// 格式为 @em 分子 @c / @em 分母。`

`std::ostream& operator<<(std::ostream& out, rational const& rat)`

`{`

`std::ostringstream tmp{};`

`tmp << rat.numerator << '/' << rat.denominator;`

`out << tmp.str();`

`return out;`

`}`

我鼓励你为清单 30-5 中的程序添加测试，以检验 `rational` 类的所有最新特性。确保一切按你预期的方式工作。然后，将 `rational` 放在一边，进入下一次探索，我们将更深入地研究编写自定义类型的基础知识。

