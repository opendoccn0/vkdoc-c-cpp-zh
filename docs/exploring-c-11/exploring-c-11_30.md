# 30. 重载运算符

摘要

本次探索继续研究如何编写自定义类型。使自定义类型与内置类型无缝衔接的一个重要方面，是确保自定义类型支持所有预期的运算符——算术类型必须支持算术运算符，可读可写类型必须支持 I/O 运算符，等等。幸运的是，C++ 允许你以与重载函数非常相似的方式重载运算符。

本次探索继续研究如何编写自定义类型。使自定义类型与内置类型无缝衔接的一个重要方面，是确保自定义类型支持所有预期的运算符——算术类型必须支持算术运算符，可读可写类型必须支持 I/O 运算符，等等。幸运的是，C++ 允许你以与重载函数非常相似的方式重载运算符。



## 比较有理数

在之前的探索中，你开始编写一个 `rational` 类型。对其进行修改后，重要的一步是测试修改后的类型，而内部测试的一个重要方面是相等（`==`）运算符。C++ 允许你为几乎所有运算符定义自定义实现，前提是至少有一个操作数具有自定义类型。换句话说，你不能重新定义整数除法以产生 `rational` 结果，但你可以定义整数除以 `rational` 数的除法，反之亦然。

要实现自定义运算符，请编写一个普通函数，但函数名要使用 `operator` 关键字，后跟运算符符号，如代码清单 30-1 所示。

**代码清单 30-1. 重载相等运算符**

`/// 表示一个有理数。`

`struct rational`

`{`

`/// 构造一个有理数对象，给定分子和分母。`

`/// 始终化简为最简形式。`

`/// @param num 分子`

`/// @param den 分母`

`/// @pre 分母 > 0`

`rational(int num, int den)`

`: numerator{num}, denominator{den}`

`{`

`reduce();`

`}`

`/// 赋值分子和分母，然后化简为最简形式。`

`/// @param num 分子`

`/// @param den 分母`

`/// @pre 分母 > 0`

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

`int numerator;     ///< 分子带有有理数的符号`

`int denominator;   ///< 分母始终为正`

`};`

`/// 比较两个有理数是否相等。`

`/// @pre @p a 和 @p b 已化简为最简形式`

`bool operator==(rational const` `&` `a, rational const` `&` `b)`

`{`

`return a.numerator == b.numerator and a.denominator == b.denominator;`

`}`

`/// 比较两个有理数是否不相等。`

`/// @pre @p a 和 @p b 已化简为最简形式`

`bool operator!=(rational const` `&` `a, rational const` `&` `b)`

`{`

`return not (a == b);`

`}`

将所有 `rational` 数化简的好处之一是它使比较更容易。无需检查 `3/3` 是否等同于 `6/6`，构造函数会将两个数都化简为 `1/1`，因此只需比较分子和分母即可。另一个技巧是根据 `==` 来定义 `!=`。没必要给自己增加额外的工作，因此将比较 `rational` 对象的实际逻辑限制在一个函数中，并从另一个函数调用它。如果你担心调用额外函数层的性能开销，可以使用 `inline` 关键字，如代码清单 30-2 所示。

**代码清单 30-2. 对简单函数使用 `inline`**

`/// 比较两个有理数是否相等。`

`/// @pre @p a 和 @p b 已化简为最简形式`

`bool operator==(rational const& a, rational const& b)`

`{`

`return a.numerator == b.numerator and a.denominator == b.denominator;`

`}`

`/// 比较两个有理数是否不相等。`

`/// @pre @p a 和 @p b 已化简为最简形式`

`inline bool operator!=(rational const` `&` `a, rational const` `&` `b)`

`{`

`return not (a == b);`

`}`

`inline` 关键字是给编译器的一个提示，表明你希望函数在调用点被展开。如果编译器决定采纳你的意愿，生成的可执行程序中就不会有任何名为 `operator!=` 的可识别函数。相反，在每个对 `rational` 对象使用 `!=` 运算符的地方，函数体都会在那里展开，从而产生对 `operator==` 的调用。

要实现 `<` 运算符，你需要一个公分母。一旦实现了 `operator<`，你就可以根据 `<` 来实现所有其他关系运算符。你可以选择任何一个关系运算符（`<`、`>`、`<=`、`>=`）作为基础运算符，并根据它来实现其他运算符。惯例是从 `<` 开始。代码清单 30-3 演示了 `<` 和 `<=`。

**代码清单 30-3. 为 `rational` 实现 `<` 运算符**

`/// 比较两个有理数是否小于。`

`bool operator<(rational const& a, rational const& b)`

`{`

`return a.numerator * b.denominator < b.numerator * a.denominator;`

`}`

`/// 比较两个有理数是否小于或等于。`

`inline bool operator<=(rational const& a, rational const& b)`

`{`

`return not (b < a);`

`}`

根据 `<` 实现 `>` 和 `>=`。

将你的运算符与代码清单 30-4 进行比较。

**代码清单 30-4. 根据 `<` 实现 `>` 和 `>=` 运算符**

`/// 比较两个有理数是否大于。`

`inline bool operator>(rational const& a, rational const& b)`

`{`

`return b < a;`

`}`

`/// 比较两个有理数是否大于或等于。`

`inline bool operator>=(rational const& a, rational const& b)`

`{`

`return not (b > a);`

`}`

然后编写一个测试程序。为了帮助你编写测试，请下载 `test.hpp` 文件，并将 `#include "test.hpp"` 添加到你的程序中。根据需要多次调用 `TEST()` 函数，传递一个布尔表达式作为唯一参数。如果参数为真，则测试通过。如果参数为假，则测试失败，并且 `TEST` 函数会打印一条合适的消息。因此，你可以编写如下测试：`TEST(rational{2, 2} == rational{5, 5});` `TEST(rational{6,3} > rational{10, 6});`

全大写的名称 `TEST` 告诉你 `TEST` 与普通函数不同。特别是，如果测试失败，测试的文本会作为失败消息的一部分被打印出来。`TEST` 函数的工作原理超出了本书的范围，但它很有用；你将在未来的测试框架中使用它。将你的测试程序与代码清单 30-5 进行比较。

**代码清单 30-5. 测试 `rational` 比较运算符**

`#include <cassert>`

`#include <cstdlib>`

`#include <iostream>`

`#include "test.hpp"`

`… 为简洁起见，省略 struct rational …`

`int main()`

`{`

`rational a{60, 5};`

`rational b{12, 1};`

`rational c{-24, -2};`

`TEST(a == b);`

`TEST(a >= b);`

`TEST(a <= b);`

`TEST(b <= a);`

`TEST(b >= a);`

`TEST(b == c);`

`TEST(b >= c);`

`TEST(b <= c);`

`TEST(a == c);`

`TEST(a >= c);`

`TEST(a <= c);`

`rational d{109, 10};`

`TEST(d < a);`

`TEST(d <= a);`

`TEST(d != a);`

`TEST(a > d);`

`TEST(a >= d);`

`TEST(a != d);`

`rational e{241, 20}` `;`

`TEST(e > a);`

`TEST(e >= a);`

`TEST(e != a);`

`TEST(a < e);`

`TEST(a <= e);`

`TEST(a != e);`

`}`



## 算术运算符

比较运算符固然不错，但算术运算符要有趣得多。你可以重载任意或全部算术运算符。二元运算符接受两个参数，一元运算符接受一个参数。你可以选择任何有意义的返回类型。清单 30-6 展示了二元加法运算符和一元取反运算符。

清单 30-6. `rational` 类型的加法运算符

`rational operator+(rational const& lhs, rational const& rhs)`

`{`

`return rational{lhs.numerator * rhs.denominator + rhs.numerator * lhs.denominator,`

`lhs.denominator * rhs.denominator};`

`}`

`rational operator-(rational const& r)`

`{`

`return rational{-r.numerator, r.denominator};`

`}`

编写其他算术运算符：-、* 和 /。暂时忽略除零的问题。将你的函数与我的函数（见清单 30-7）进行比较。

清单 30-7. `rational` 类型的算术运算符

`rational operator-(rational const& lhs, rational const& rhs)`

`{`

`return rational{lhs.numerator * rhs.denominator - rhs.numerator * lhs.denominator,`

`lhs.denominator * rhs.denominator};`

`}`

`rational operator*(rational const& lhs, rational const& rhs)`

`{`

`return rational{lhs.numerator * rhs.numerator, lhs.denominator * rhs.denominator};`

`}`

`rational operator/(rational const& lhs, rational const& rhs)`

`{`

`return rational{lhs.numerator * rhs.denominator, lhs.denominator * rhs.numerator};`

`}`

用 `rational` 数进行加、减等运算固然不错，但更有趣的是混合类型的问题。例如，`3 * rational(1, 3)` 的值是多少？试试看。收集包含所有运算符的 `rational` 类型定义，并编写一个 `main()` 函数来计算该表达式并将其存储在某处。为结果变量选择一个你认为有意义的类型，然后确定如何最好地将该值打印到 `std::cout`。

你期望该表达式能无错误地编译吗？________________

该表达式的结果类型是什么？________________

你期望的结果值是多少？________________

解释你的观察结果。

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

事实证明，`rational` 的单参数构造函数告诉编译器，它可以在需要时随时从 `int` 构造一个 `rational` 对象。编译器会自动执行此操作，因此编译器看到整数 `3` 以及一个 `int` 和一个 `rational` 对象的乘法。它知道两个 `rational` 之间的 `operator*`，并且知道它不能将内置的 `*` 运算符用于 `rational` 操作数。因此，编译器决定其最佳响应是将 `int` 转换为 `rational`（通过调用 `rational{3}`），然后它可以应用自定义的 `operator*` 来相乘两个 `rational` 对象，产生一个 `rational` 结果，即 `rational{1, 1}`。它会自动为你完成所有这些工作。清单 30-8 展示了一种编写测试程序的方法。

清单 30-8. 整数与有理数相乘的测试程序

`#include <cassert>`

`#include <cstdlib>`

`#include <iostream>`

`… 为简洁起见，省略了 rational 结构体 …`

`int main()`

`{`

`rational result{3 * rational{1, 3}};`

`std::cout << result.numerator << '/' << result.denominator << '\n';`

`}`

能够从 `int` 自动构造 `rational` 对象是一个很大的便利。你可以轻松编写对整数和有理数执行运算的代码，而无需时刻关注类型转换。在混合使用整数和浮点数时，你也会发现同样的便利。例如，你可以编写 `1+2.0`，而无需执行类型转换：`static_cast<double>(1)+2.0`。

另一方面，所有这些便利可能过于方便了。尝试编译以下代码示例，看看你的编译器会报告什么。

`int a(3.14); // 哪个是允许的，`

`int b{3.14}; // 哪个是错误的？`

你已经看到，在初始化 `auto` 声明时需要括号，而在其他所有地方我们都使用花括号。事实上，对于许多此类初始化，你可以使用括号，但会在安全性方面付出代价。当你使用括号进行初始化时，编译器允许进行丢失信息的转换，例如浮点数到整数，但当你使用花括号时，它会报告错误。

这种差异对于 `rational` 类型至关重要。使用括号内的浮点数初始化有理数会将该数截断为整数，并使用单参数形式的构造函数。这根本不是你想要的结果。相反，初始化 `rational{3.14}` 应该产生与 `rational{314, 100}` 相同的结果。

编写一个从浮点数到分数的高质量转换超出了本书的范围。相反，让我们只选择一个合理的 10 的幂次作为分母。假设我们选择 100000，那么 `rational{3.14159}` 将被视为 `rational{static_cast<int>(3.14159 * 10000), 10000}`。为浮点数编写构造函数。我建议使用委托构造函数；也就是说，编写浮点数构造函数，使其调用另一个构造函数。

将你的结果与清单 30-9 中的我的结果进行比较。一个更好的解决方案使用 `numeric_limits` 来确定 `double` 可以支持的十进制精度位数，并尝试尽可能多地保留精度。一个更好的解决方案使用浮点实现的基数，而不是以 10 为基数工作。

清单 30-9. 从浮点参数构造有理数

`struct rational`

`{`

`rational(int num, int den)`

`: numerator{num}, denominator{den}`

`{`

`reduce();`

`}`

`rational(double r)`

`: rational{static_cast<int>(r * 10000), 10000}`

`{}`

`… 为简洁起见，省略了其他内容 …`

`int numerator;`

`int denominator;`

`};`

如果你想针对特定的参数类型优化某个函数，你也可以利用普通的函数重载来实现。然而，你最好确保这种额外工作是值得的。请记住，`int` 操作数可以是右操作数或左操作数，因此你必须重载函数的两种形式，如清单 30-10 所示。

清单 30-10. 针对特定操作数类型优化运算符

`rational operator*(rational const& rat, int mult)`

`{`

`return rational{rat.numerator * mult, rat.denominator};`

`}`

`inline rational operator*(int mult, rational const& rat)`

`{`

`return rat * mult;`

`}`

在如此简单的情况下，为了避免一点额外的算术运算而增加麻烦是不值得的。然而，在更复杂的情况下，例如除法，你可能不得不编写这样的代码。



## 数学函数

C++ 标准库提供了许多数学函数，例如用于计算绝对值的 `std::abs`（正如你可能已经猜到的那样）。C++ 标准禁止你重载这些标准函数以操作自定义类型，但你仍然可以编写执行类似操作的函数。在探索 52 中，你将学习命名空间，这将使你能够使用真正的函数名。每当你编写自定义数值类型时，都应该考虑应该提供哪些数学函数。在这种情况下，绝对值函数非常合理。编写一个适用于有理数的绝对值函数。将其命名为 `absval`。

你的 `absval` 函数应按值接受一个 `rational` 参数，并返回一个 `rational` 结果。与我编写的算术运算符类似，你也可以选择对参数使用按引用调用。如果这样做，请确保将引用声明为 `const`。清单 30-11 展示了我对 `absval` 的实现。

**清单 30-11. 计算有理数的绝对值**

`rational absval(rational const& r)`

`{`

  `return rational{std::abs(r.numerator), r.denominator};`

`}`

这很简单。那么其他数学函数呢，比如用于计算平方根的 `sqrt`？大多数其他函数都是为浮点参数重载的。如果编译器知道如何自动将有理数转换为浮点数，你就可以简单地将一个 `rational` 参数传递给任何现有的浮点函数，而无需额外工作。那么，你应该使用哪种浮点类型呢？________________。

这个问题没有简单的答案。一个合理的首选可能是 `double`，它是“默认”的浮点类型（例如，浮点字面量的类型是 `double`）。另一方面，如果有人真的需要 `long double` 提供的额外精度呢？或者，如果那个人不需要太多精度，更倾向于使用 `float` 呢？

解决方案是放弃自动转换为浮点类型的可能性，而是提供三个显式计算有理数浮点值的函数。编写 `as_float`、`as_double` 和 `as_long_double`。这些成员函数中的每一个都计算并返回有理数的浮点近似值。函数名标识了返回类型。你需要使用 `static_cast` 将分子和分母转换为所需的浮点类型，正如你在探索 25 中学到的那样。清单 30-12 展示了我如何编写这些函数，并附带了一个演示其用法的示例程序。

**清单 30-12. 转换为浮点类型**

`struct rational`

`{`

  `float as_float()`

  `{`

    `return static_cast<float>(numerator) / denominator;`

  `}`

  `double as_double()`

  `{`

    `return numerator / static_cast<double>(denominator);`

  `}`

  `long double as_long_double()`

  `{`

    `return static_cast<long double>(numerator) /`

           `static_cast<long double>(denominator);`

  `}`

`… 为简洁起见省略 …`

`};`

`int main()`

`{`

  `rational pi{355, 113};`

  `rational bmi{90*100*100, 180*180}; // 身体质量指数，体重 90 公斤，身高 180 厘米`

  `double circumference{0}, radius{10};`

  `circumference = 2 * pi.as_double() * radius;`

  `std::cout << "半径为 " << radius << " 的圆的周长约为 "`

            `<< circumference << '\n';`

  `std::cout << "bmi = " << bmi.as_float() << '\n';`

`}`

如你所见，如果 `/`（或任何其他算术或比较运算符）的一个参数是浮点类型，则另一个操作数会被转换以匹配。你可以转换两个操作数，也可以只转换其中一个。选择最适合你的风格并坚持下去。

还有一项任务可以使编写测试程序更容易：重载 I/O 运算符。这是下一个探索的主题。

