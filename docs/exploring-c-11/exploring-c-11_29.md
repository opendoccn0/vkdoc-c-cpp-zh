# 29. 自定义类型

摘要

C++ 的一个关键设计目标是让你能够定义全新的类型，这些类型在外观和行为上都类似于内置类型。需要三态逻辑？编写你自己的 `tribool` 类型。需要任意精度算术？编写你自己的 `bigint` 类型。本次探索将介绍一些语言特性，让你能够定义自定义类型。后续的探索将更深入地探讨这些主题。

C++ 的一个关键设计目标是让你能够定义全新的类型，这些类型在外观和行为上都类似于内置类型。需要三态逻辑？编写你自己的 `tribool` 类型。需要任意精度算术？编写你自己的 `bigint` 类型。本次探索将介绍一些语言特性，让你能够定义自定义类型。后续的探索将更深入地探讨这些主题。



## 定义新类型

假设你想定义一个名为 `rational` 的类型，用于表示有理数（分数）。有理数包含分子和分母，两者均为整数。理想情况下，你应该能够像使用内置数值类型一样，对有理数进行加、减、乘、除运算。同时，还应该能在同一表达式中混合使用有理数和其他数值类型。（我们定义的 `rational` 类型与 `std::ratio` 类型不同，后者表示编译期常量；而 `rational` 类型可以在运行时改变值。）

I/O 流应能以合理的方式读写有理数。输入运算符应接受输出运算符产生的任何有效输入。I/O 运算符应遵循流的标志和相关设置（如字段宽度和填充字符），这样你就能像在探索 8 中对整数所做的那样，格式化对齐有理数列。

你应该能够将任何数值赋值给 `rational` 变量，并将 `rational` 值转换为任何内置数值类型。当然，将有理数转换为整数变量会导致截断为整数。有人可能会认为这种转换应该是自动的，类似于浮点数到整数的转换。但反对意见认为，丢弃信息的自动转换是原始 C 语言设计中的一个错误，不应重蹈覆辙。相反，丢弃信息的转换应该显式且明确。我倾向于后一种方法。

一次性处理这么多内容有些困难，所以我们先从简单的开始。

第一步是决定如何存储有理数。你需要存储分子和分母，两者均为整数。负数如何处理？选择一个约定，例如分子携带整个值的符号，分母始终为正。清单 29-1 展示了一个基本的 `rational` 类型定义。

**清单 29-1. 定义自定义 `rational` 类型**

`/// 表示一个有理数。`

`struct rational`

`{`

`int numerator;     ///< 分子携带有理数值的符号`

`int denominator;   ///< 分母始终为正`

`};`

该定义以 `struct` 关键字开头。C 语言程序员会认出这是一个结构体定义——但别急，后面还有更多内容。

`rational` 类型的内容看起来像是名为 `numerator` 和 `denominator` 的变量定义，但它们的工作方式略有不同。请记住，清单 29-1 展示的是一个类型定义。换句话说，编译器会记住 `rational` 是一个类型名，但不会为对象、`numerator` 或 `denominator` 分配任何内存。用 C++ 术语来说，`numerator` 和 `denominator` 被称为数据成员；在其他一些语言中，它们被称为实例变量或字段。

注意右花括号后的分号。类型定义与复合语句不同。如果你忘记写分号，编译器会提醒你，有时会相当不客气地指向本应加分号的那行之后的几行。

当你定义一个类型为 `rational` 的对象时，该对象会存储 `numerator` 和 `denominator` 成员。使用点（`.`）运算符访问这些成员（你在本书中一直在这样做），如清单 29-2 所示。

**清单 29-2. 使用自定义类型及其成员**

`#include <iostream>`

`/// 表示一个有理数。`

`struct rational`

`{`

`int numerator;     ///< 分子携带有理数值的符号`

`int denominator;   ///< 分母始终为正`

`};`

`int main()`

`{`

`rational pi{};`

`pi.numerator = 355;`

`pi.denominator = 113;`

`std::cout << "pi 约等于 " << pi.numerator << "/" << pi.denominator << '\n';`

`}`

这并不令人兴奋，对吧？`rational` 类型只是呆板地存在。你知道标准库中的许多类型都有成员函数，例如 `std::ostream` 的 `width` 成员函数，它允许你编写 `std::cout.width(4)`。下一节将展示如何编写你自己的成员函数。



## 成员函数

现在，我们为 `rational` 添加一个成员函数，用于通过最大公约数约简分子和分母。清单 29-3 展示了示例程序，其中包含 `reduce()` 成员函数。

**清单 29-3. 添加 `reduce` 成员函数**

`#include <cassert>`

`#include <cstdlib>`

`#include <iostream>`

`/// 使用欧几里得算法计算两个整数的最大公约数。`

`int gcd(int n, int m)`

`{`

`n = std::abs(n);`

`while (m != 0) {`

`int tmp{n % m};`

`n = m;`

`m = tmp;`

`}`

`return n;`

`}`

`/// 表示一个有理数。`

`struct rational`

`{`

`/// 通过最大公约数约简分子和分母。`

`void reduce()`

`{`

`assert(denominator != 0);`

`int div{gcd(numerator, denominator)};`

`numerator = numerator / div;`

`denominator = denominator / div;`

`}`

`int numerator;     ///< 分子决定有理数的符号`

`int denominator;   ///< 分母始终为正`

`};`

`int main()`

`{`

`rational pi{};`

`pi.numerator = 1420;`

`pi.denominator = 452;`

`pi.reduce();`

`std::cout << "pi is approximately " << pi.numerator << "/" << pi.denominator << '\n';`

`}`

请注意，`reduce()` 成员函数看起来就像一个普通函数，只不过它的定义出现在 `rational` 类型定义内部。同时注意 `reduce()` 如何能够引用 `rational` 的数据成员。当你调用 `reduce()` 成员函数时，必须提供一个对象作为点运算符（`.`）的左操作数（例如清单 29-3 中的 `pi`）。当 `reduce()` 函数引用某个数据成员时，该数据成员取自那个左操作数。因此，`numerator = numerator / div` 的效果等同于 `pi.numerator = pi.numerator / div`。

`gcd` 函数是一个自由函数。你可以用任意两个整数调用它，与 `rational` 数无关。我本可以将 `gcd` 定义为成员函数，但该函数与有理数并无任何关联。它不访问 `rational` 的任何成员。通过将其设为自由函数，你可以在整个程序中任何需要计算两个整数最大公约数的地方复用它。如果你不确定一个函数应该是自由函数还是成员函数，宁可将其设为自由函数。

成员函数也可以调用同一类型中定义的其他成员函数。请自行尝试：添加 `assign()` 成员函数，该函数接受 `numerator` 和 `denominator` 两个参数，将它们赋值给各自的数据成员，并调用 `reduce()`。这样可以为 `rational` 的使用者省去额外的步骤（以及可能忘记调用 `reduce()` 的错误）。让返回类型为 `void`。在下方编写你的成员函数：

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

清单 29-4 展示了完整的程序，其中我添加的 `assign` 成员函数以粗体显示。

**清单 29-4. 添加 `assign` 成员函数**

`#include <cassert>`

`#include <cstdlib>`

`#include <iostream>`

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

`/// 表示一个有理数。`

`struct rational`

`{`

`/// 赋值分子和分母，然后约简为标准形式。`

`/// @param num 分子`

`/// @param den 分母`

`/// @pre denominator > 0`

`void assign(int num, int den)`

`{`

`numerator = num;`

`denominator = den;`

`reduce();`

`}`

`/// 通过最大公约数约简分子和分母。`

`void reduce()`

`{`

`assert(denominator != 0);`

`int div{gcd(numerator, denominator)};`

`numerator = numerator / div;`

`denominator = denominator / div;`

`}`

`int numerator;     ///< 分子决定有理数的符号`

`int denominator;   ///< 分母始终为正`

`};`

`int main()`

`{`

`rational pi{};`

`pi.assign(1420, 452);`

`std::cout << "pi is approximately " << pi.numerator << "/" << pi.denominator << '\n';`

`}`

请注意，现在 `main` 程序变得多么简洁。隐藏诸如 `reduce()` 之类的细节有助于保持代码的整洁、可读和可维护性。

还要注意另一个微妙的细节：`assign()` 的定义出现在 `reduce()` 之前，尽管它调用了 `reduce()`。我们需要对“编译器在使用某个名称之前必须至少看到其声明”这一规则做一个小调整。新类型的成员可以引用其他成员，无论这些成员在类型内部的声明顺序如何。在所有其他情况下，你必须在使用之前提供声明。

能够一步完成分子和分母的赋值是对 `rational` 类型的一个很好的补充，但更重要的是能够初始化一个 `rational` 对象。回想一下探索 5 中我关于确保所有对象都被正确初始化的告诫。下一节将演示如何为 `rational` 添加对初始化器的支持。



## 构造函数

能够用一个分子和一个分母来初始化一个 `rational` 对象，并让它们自动完成约分，这难道不是很棒吗？你可以通过编写一个特殊的成员函数来实现这一点，它的外观和行为有点像 `assign`，只不过函数名与类型名（`rational`）相同，并且该函数没有返回类型或返回值。清单 29-5 展示了如何编写这个特殊的成员函数。

清单 29-5. 添加初始化 `rational` 对象的能力

`#include <cassert>`

`#include <cstdlib>`

`#include <iostream>`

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

`/// 表示一个有理数。`

`struct rational`

`{`

  `/// 构造一个 rational 对象，给定分子和分母。`

  `/// 始终约分为最简形式。`

  `/// @param num 分子`

  `/// @param den 分母`

  `/// @pre 分母 > 0`

  `rational(int num, int den)`

  `: numerator{num}, denominator{den}`

  `{`

    `reduce();`

  `}`

  `/// 赋值分子和分母，然后约分为最简形式。`

  `/// @param num 分子`

  `/// @param den 分母`

  `/// @pre 分母 > 0`

  `void assign(int num, int den)`

  `{`

    `numerator = num;`

    `denominator = den;`

    `reduce();`

  `}`

  `/// 通过分子和分母的最大公约数进行约分。`

  `void reduce()`

  `{`

    `assert(denominator != 0);`

    `int div{gcd(numerator, denominator)};`

    `numerator = numerator / div;`

    `denominator = denominator / div;`

  `}`

  `int numerator;     ///< 分子决定有理数的符号`

  `int denominator;   ///< 分母始终为正`

`};`

`int main()`

`{`

  `rational pi{1420, 452};`

  `std::cout << "pi 约等于 " << pi.numerator << "/" << pi.denominator << '\n';`

`}`

注意 `pi` 对象的定义。该变量在其初始化器中接受参数，这两个参数会像函数参数一样传递给特殊的初始化函数。这个特殊的成员函数被称为构造函数。

构造函数看起来很像普通函数，只是它没有返回类型。此外，你不能选择函数名，而必须使用类型名。另外还有一行以冒号开头的额外代码。这段额外的代码以初始化变量的方式初始化数据成员。在所有数据成员初始化完成后，构造函数的主体部分会像任何成员函数主体一样执行。

初始化列表是可选的。如果没有它，数据成员将保持未初始化状态——这是不好的做法，所以不要这样做。

修改 `rational` 类型，使其能接受负分母。如果分母为负，则将其改为正，并同时改变分子的符号。因此，`rational{-710, -227}` 的值应与 `rational{710, 227}` 相同。

你可以选择在多个位置中的任意一处进行修改。良好的软件设计实践要求修改应只在一个地方进行，所有其他函数都应调用该处。因此，我建议修改 `reduce()`，如清单 29-6 所示。

清单 29-6. 修改 `reduce` 成员函数以接受负分母

  `/// 通过分子和分母的最大公约数进行约分。`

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

## 重载构造函数

你可以像重载普通函数一样重载构造函数。所有重载的构造函数都具有相同的名称（即类型名），并且它们必须在参数的数量或类型上有所不同。例如，你可以添加一个接受单个整数参数的构造函数，隐式地将分母设为 1。

编写重载构造函数有两种方式。你可以让一个构造函数调用另一个构造函数，也可以让构造函数像你编写的第一个构造函数那样初始化所有成员。要调用另一个构造函数，请在初始化列表中使用类型名。

`rational(int num) : rational{num, 1} {}`

或者直接初始化每个成员。

`rational(int num)`

`: numerator{num}, denominator{1}`

`{}`

当你希望多个构造函数共享相同的行为时，将工作委托给一个公共构造函数是很有意义的。例如，你可以让一个构造函数调用 `reduce()`，而其他每个构造函数都可以调用那个构造函数，从而确保无论你如何构造 `rational` 对象，它都已经被约分。

另一方面，当分母为 1 时，无需调用 `reduce()`，因此你可能更倾向于第二种形式，即直接初始化数据成员。选择权在你手中。

调用另一个构造函数的构造函数被称为委托构造函数，因为它将其工作委托给另一个构造函数。

我相信你能看出当前 `rational` 类型的许多不足之处。它还有一些你可能也忽略了的缺陷。别急；下一次探索将开始改进这个类型。例如，你可能希望通过比较两个 `rational` 对象来测试你的修改，看看它们是否相等。然而，要做到这一点，你必须编写一个自定义的 `==` 运算符，这正是下一次探索的主题。

