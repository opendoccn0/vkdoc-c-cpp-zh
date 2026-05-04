# 49. 类模板

**摘要**

类可以是模板，这使其所有成员都成为模板。本书中的每个程序都使用了类模板，因为标准库的很大一部分依赖于模板：标准 I/O 流、字符串、向量和映射都是类模板。本次探索将介绍简单的类模板。

类可以是模板，这使其所有成员都成为模板。本书中的每个程序都使用了类模板，因为标准库的很大一部分依赖于模板：标准 I/O 流、字符串、向量和映射都是类模板。本次探索将介绍简单的类模板。



## 参数化类型

考虑一个简单的点类，它存储 x 和 y 坐标。图形设备驱动程序可能会使用 `int` 作为成员类型。

`class point {`

`public:`

   `point(int x, int y) : x_{x}, y_{y} {}`

   `int x() const { return x_; }`

   `int y() const { return y_; }`

`private:`

   `int x_, y_;`

`};`

另一方面，一个微积分工具可能更倾向于使用 `double`。

`class point {`

`public:`

   `point(double x, double y) : x_{x}, y_{y} {}`

   `double x() const { return x_; }`

   `double y() const { return y_; }`

`private:`

   `double x_, y_;`

`};`

想象一下为点类添加更多功能：计算两个点对象之间的距离，将一个点绕另一个点旋转一定角度，等等。你构思的功能越多，就越需要在两个类中重复实现。

如果你能只编写一次点类，并将这个单一的定义用于上述两种情况以及其他尚未构思的情况，你的工作是不是会变得更简单？模板来拯救你了。清单 49-1 展示了点类模板。

清单 49-1. `point` 类模板

`template<class T>`

`class point {`

`public:`

   `point(T x, T y) : x_{x}, y_{y} {}`

   `T x() const { return x_; }`

   `T y() const { return y_; }`

   `void move_to(T x, T y);           ///< 移动到绝对坐标 (x, y)`

   `void move_by(T x, T y);           ///< 将 (x, y) 加到当前位置`

`private:`

   `T x_, y_;`

`};`

`template<class T>`

`void point<T>::move_to(T x, T y)`

`{`

  `x_ = x;`

  `y_ = y;`

`}`

与函数模板一样，`template` 关键字引入了一个类模板。类模板是用于生成类的模式，通过提供模板实参来实现；例如，`point<int>`。

类模板的成员函数本身就是函数模板，使用相同的模板参数，区别在于你将模板实参提供给类，而不是函数，正如你在 `point<T>::move_to` 函数中看到的那样。编写 `move_by` 成员函数。将你的解决方案与清单 49-2 进行比较。

清单 49-2. `move_by` 成员函数

`template<class T>`

`void point<T>::move_by(T x, T y)`

`{`

  `x_ += x;`

  `y_ += y;`

`}`

每次你使用不同的模板实参时，编译器都会生成一个新的类实例，并带有新的成员函数。也就是说，`point<int>::move_by` 是一个函数，而 `point<double>::move_by` 是另一个函数，这与你手动编写这些函数时的情况完全相同。如果两个不同的源文件都使用了 `point<int>`，编译器和链接器会确保它们共享同一个模板实例。

## 参数化 rational 类

一个简单的点类很容易处理。那么更复杂的东西呢，比如 `rational` 类？假设有人喜欢你的 `rational` 类，但希望有更高的精度。你决定将分子和分母的类型从 `int` 改为 `long`。接着另一个人抱怨 `rational` 占用太多内存，并要求提供一个使用 `short` 作为基础类型的版本。你可以制作三份源代码副本，分别对应 `short`、`int` 和 `long` 类型。或者，你可以定义一个类模板，如清单 49-3 中简化的 `rational` 类模板所示。

清单 49-3. `rational` 类模板

 `1 #ifndef RATIONAL_HPP_`

 `2 #define RATIONAL_HPP_`

 `3 template<class T>`

 `4 class rational`

 `5 {`

 `6 public:`

 `7   typedef T value_type;`

 `8   rational() : rational{0} {}`

 `9   rational(T num) : numerator_{num}, denominator_{1} {}`

`10   rational(T num, T den);`

`11`

`13   void assign(T num, T den);`

`13`

`14   template<class U>`

`15   U convert()`

`16   const`

`17   {`

`18     return static_cast<U>(numerator()) / static_cast<U>(denominator());`

`19   }`

`20`

`21   T numerator() const { return numerator_; }`

`22   T denominator() const { return denominator_; }`

`23 private:`

`24   void reduce();`

`25   T numerator_;`

`26   T denominator_;`

`27 };`

`28`

`29 template<class T>`

`30 rational<T>::rational(T num, T den)`

`31 : numerator_{num}, denominator_{den}`

`32 {`

`33   reduce();`

`34 }`

`35`

`36 template<class T>`

`37 void rational<T>::assign(T num, T den)`

`38 {`

`39   numerator_ = num;`

`40   denominator_ = den;`

`41   reduce();`

`42 }`

`43`

`44 template<class T>`

`45 bool operator==(rational<T> const& a, rational<T> const& b)`

`46 {`

`47   return a.numerator() == b.numerator() and`

`48          a.denominator() == b.denominator();`

`49 }`

`50`

`51 template<class T>`

`52 inline bool operator!=(rational<T> const& a, rational<T> const& b)`

`53 {`

`54   return not (a == b);`

`55 }`

`56`

`57 #endif`

`value_type` 的 `typedef`（第 7 行）是一个有用的惯例。许多使用模板参数作为某种从属类型的类模板，都会在一个定义良好的名称下暴露该参数。例如，`vector<char>::value_type` 是其模板参数（即 `char`）的一个 `typedef`。

看一下第 29 行构造函数的定义。当你在类模板外部定义成员时，必须重复模板头。类型的完整名称包含模板参数，在此例中是 `rational<T>`。在类作用域内部，只使用类名，不带模板参数。此外，一旦编译器看到了完全限定的类名，它就知道进入了类作用域，你也可以单独使用模板参数，这在参数声明中可以看到。

因为名称 `T` 已被使用，`convert` 成员函数（第 14 行）需要为其模板参数起一个新名称。`U` 是一个常见的惯例，前提是你不要过度使用。超过两三个单字母参数，你就需要开始使用更有意义的名称，仅仅是为了帮助理清哪个参数对应哪个模板。

除了类模板本身，你还必须将所有支持 `rational` 类型的自由函数转换为函数模板。清单 49-3 通过仅展示 `operator==` 和 `operator!=` 来保持简单。其他运算符的工作方式类似。



## 使用类模板

与函数模板不同，编译器无法推断类模板的模板参数。这意味着你必须在尖括号内显式提供参数。

`rational<short> zero{};`

`rational<int> pi1{355, 113};`

`rational<long> pi2{80143857L, 25510582L};`

注意到什么熟悉的地方了吗？`rational<int>` 看起来是不是很像 `vector<int>`？所有集合类型，例如 `vector` 和 `map`，都是类模板。标准库在整个实现中大量使用了模板，在适当的时候你还会发现其他模板。

如果类模板有多个参数，请用逗号分隔这些参数，例如 `map<long, int>`。模板参数甚至可以是另一个模板，例如：

`std::vector<std::vector<int>> matrix;`

从清单 49-3 中的 `rational.hpp` 开始，添加 I/O 运算符。（运算符的非模板版本请参见清单 35-4。）编写一个简单的测试程序，该程序读取 `rational` 对象并将这些值（每行一个）回显到标准输出。尝试将模板参数更改为不同的类型（`short`、`int`、`long`）。你的测试程序可能类似于清单 49-4。

**清单 49-4. `rational` 类模板的简单 I/O 测试**

`#include <iostream>`

`#include "rational.hpp"`

`int main()`

`{`

  `rational<int> r{};`

  `while (std::cin >> r)`

    `std::cout << r << '\n';`

`}`

现在修改测试程序，使其仅打印非零值。程序应类似于清单 49-5。

**清单 49-5. 测试 `rational` 的比较运算符**

`#include <iostream>`

`#include "rational.hpp"`

`int main()`

`{`

  `rational<int> r{};`

  `while (std::cin >> r)`

    `if (r != 0)`

      `std::cout << r << '\n';`

`}`

请记住，对于旧的 `rational` 类，编译器知道如何从整数构造 `rational` 对象。因此，它可以将 `0` 转换为 `rational(0)`，然后调用重载的 `==` 运算符来比较两个 `rational` 对象。所以一切正常，对吧？那为什么它不起作用呢？

## 重载运算符

请记住，在之前的探索中，编译器不会对函数模板执行自动类型转换。这意味着编译器不会将 `int` 转换为 `rational<int>`。要解决此问题，你必须添加一些额外的比较运算符，例如：

`template<class T> bool operator==(rational<T> const& lhs, T rhs);`

`template<class T> bool operator==(T lhs, rational<T> const& rhs);`

`template<class T> bool operator!=(rational<T> const& lhs, T rhs);`

`template<class T> bool operator!=(T lhs, rational<T> const& rhs);`

以此类推，涵盖所有比较和算术运算符。另一方面，你必须考虑这是否是你真正想要的。为了更好地理解这种方法的局限性，请继续尝试。你现在还不需要所有的比较运算符，只需要 `operator !=`，这样你就可以编译测试程序了。在添加了两个新的重载 `operator !=` 函数后，再次编译清单 49-5，以确保它能正常工作。接下来，使用 `long` 作为模板参数编译测试程序。会发生什么？

*   _____________________________________________________________
*   _____________________________________________________________

编译器再次抱怨找不到任何适用于 `!=` 运算符的函数。问题在于，虽然存在针对模板参数（即 `long` 类型）的重载 `!=` 运算符，但字面量 `0` 的类型是 `int`，而不是 `long`。你可以尝试通过为所有内置类型定义运算符来解决此问题，但这很快就会失控。因此，你的选择如下：

*   仅定义接受两个 `rational` 参数的运算符。强制调用者将参数转换为所需的 `rational` 类型。
*   以三元组形式定义运算符：一个接受两个 `rational` 参数，另外两个混合一个 `rational` 和一个基本类型 (`T`)。
*   定义运算符以覆盖所有基础类型——针对内置类型（`signed char`、`char`、`short`、`int`、`long`），以及一些我尚未介绍的类型。因此，每个运算符需要 11 个函数。

你可能想知道 C++ 标准库是如何解决这个问题的。标准库中的类型之一是类模板 `complex`，它表示复数。标准化委员会选择了第二种方案，即三个重载的函数模板。

`template<class T> bool operator==(complex<T> const& a, complex<T> const& b);`

`template<class T> bool operator==(complex<T> const& a, T const& b);`

`template<class T> bool operator==(T const& a, complex<T> const& b);`

这个解决方案效果很好，在本书的后面部分，你将学习一些技术来减少定义所有这些函数所需的工作量。

这个问题的另一个维度是字面量 `0`。当你确定 `rational` 的基础类型也是 `int` 时，使用 `int` 类型的字面量是可以的。如何在模板中表达一个通用的零值？在测试分母是否为零时也会出现同样的问题。当你知道分母的类型是 `int` 时，这很容易。但在使用模板时，你不知道类型。回想一下清单 45-6，除法赋值运算符检查了除数为零的情况，并在那种情况下抛出了异常。如果你不知道类型 `T`，你怎么知道如何表达零值？你可以尝试使用字面量 `0`，并希望 `T` 有一个合适的构造函数（接受一个 `int` 类型的参数）。更好的解决方案是调用类型 `T` 的默认构造函数，如清单 49-6 所示。

**清单 49-6. 调用模板参数的默认构造函数**

`template<class T>`

`rational<T>& rational<T>::operator/=(rational const& rhs)`

`{`

`if (rhs.numerator() == T{})`

`throw zero_denominator("divide by zero");`

`numerator_ *= rhs.denominator();`

`denominator_ *= rhs.numerator();`

`if (denominator_ < T{})`

`{`

`denominator_ = -denominator_;`

`numerator_ = -numerator_;`

`}`

`reduce();`

`return *this;`

`}`

如果类型 `T` 是类类型，`T{}` 会生成一个使用 `T` 的默认构造函数初始化的对象。如果 `T` 是内置类型，则 `T{}` 的值为零（即 `0`、`0.0` 或 `false`）。在输入运算符中初始化局部变量会稍微复杂一些。



## 混合类型

如你所知，可以将 `int` 值赋给 `long` 对象，反之亦然。因此，将 `rational<int>` 值赋给 `rational<long>` 对象似乎是合理的。试试看。编写一个简单的程序来执行混合基础类型的赋值。你的程序可能看起来有点像清单 49-7，但其他许多程序也同样合理。

**清单 49-7. 尝试混合 `rational` 基础类型**

`#include "rational.hpp"`

`int main()`

`{`

`rational<int> little{};`

`rational<long> big{};`

`big = little;`

`}`

编译程序时会发生什么？

*   _____________________________________________________________
*   _____________________________________________________________

新的 `rational` 类模板唯一的赋值运算符是编译器隐式提供的运算符。其参数类型是 `rational<T> const`，因此源表达式的基础类型必须与赋值目标的基础类型相同。你可以通过一个成员函数模板轻松解决这个问题。将以下声明添加到类模板中：

`template<class U>`

`rational& operator=(rational<U> const& rhs);`

在 `rational` 类模板内部，不加修饰的名称 `rational` 与 `rational<T>` 含义相同。类的完整名称包含模板参数，因此构造函数的正确名称是 `rational<T>`。由于 `rational` 与 `rational<T>` 含义相同，我能够在整个类模板定义中缩短构造函数名称以及类型名称的其他许多用法。但赋值运算符的参数是 `rational<U>`。它使用了完全不同的模板参数。使用这个赋值运算符，你可以在赋值语句中自由混合不同的 `rational` 类型。

编写赋值运算符的定义。不必担心将大值赋给小值可能导致的溢出问题。这是一个难题，会分散你对当前主要任务的注意力，即练习编写类模板和函数模板。将你的解决方案与清单 49-8 进行比较。

**清单 49-8. 定义赋值运算符函数模板**

`template<class T>`

`template<class U>`

`rational<T>& rational<T>::operator=(rational<U> const& rhs)`

`{`

`assign(rhs.numerator(), rhs.denominator());`

`return *this;`

`}`

第一个模板头告诉编译器关于 `rational` 类模板的信息。下一个模板头告诉编译器关于赋值运算符函数模板的信息。请注意，编译器将能够从赋值源（`rhs`）的类型推导出 `U` 的模板参数。将此运算符添加到 `rational` 类模板后，你现在应该能够使测试程序正常工作。

添加一个与赋值运算符工作方式类似的成员模板构造函数。换句话说，向 `rational` 添加一个看起来像复制构造函数但实际上并非如此的构造函数。复制构造函数仅复制相同类型的对象，即 `rational<T>`。这个新构造函数复制具有不同基础类型 `rational<U>` 的 `rational` 对象。将你的解决方案与清单 49-9 进行比较。

**清单 49-9. 定义成员构造函数模板**

`template<class T>`

`template<class U>`

`rational<T>::rational(rational<U> const& copy)`

`: numerator_{copy.numerator()}, denominator_{copy.denominator()}`

`{}`

注意模板头是如何堆叠的。类模板头在前，构造函数模板头在后。通过完成所有运算符来完善 `rational.hpp` 头文件。新文件太大，无法在此包含，但一如既往，你可以从本书网站下载完整的文件。

使用模板和类型参数进行编程，开启了编程能力和灵活性的新世界。模板让你只需编写一次函数或类，然后让编译器为不同的模板参数生成实际的函数和类。然而，有时一种尺寸并不适合所有情况，你必须对规则做出例外处理。下一次探索将介绍如何通过编写模板特化来实现这一点。

