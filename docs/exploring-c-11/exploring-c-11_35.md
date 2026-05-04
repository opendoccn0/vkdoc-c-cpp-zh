# 35. 访问级别

摘要

每个人都有秘密，有些人比其他人更多。类也有秘密。例如：在本书中，你一直在使用 `std::string` 类，却对类内部发生的事情一无所知。实现细节是秘密——不是严密保守的秘密，但仍然是秘密。你不能直接检查或修改 `string` 的任何数据成员。相反，它提供了相当多的成员函数，构成了其公共接口。你可以自由使用任何公开可用的成员函数，但仅限于公开可用的成员函数。本次探索将解释如何对你的类执行相同的操作。

每个人都有秘密，有些人比其他人更多。类也有秘密。例如：在本书中，你一直在使用 `std::string` 类，却对类内部发生的事情一无所知。实现细节是秘密——不是严密保守的秘密，但仍然是秘密。你不能直接检查或修改 `string` 的任何数据成员。相反，它提供了相当多的成员函数，构成了其公共接口。你可以自由使用任何公开可用的成员函数，但仅限于公开可用的成员函数。本次探索将解释如何对你的类执行相同的操作。



## 公有与私有

类的作者决定了哪些成员是秘密（仅供类自身的成员函数使用），哪些成员可以自由地被程序中任何其他代码使用。秘密成员称为私有成员，任何人都能使用的成员称为公有成员。这种隐私设置被称为访问级别。（当你阅读 C++ 代码时，可能会看到另一个访问级别 `protected`。我稍后会介绍它。从两个访问级别开始学习就足够了。）

要指定访问级别，请使用 `private` 关键字或 `public` 关键字，后跟一个冒号。类定义中所有后续成员都将具有该访问级别，直到你使用新的访问级别关键字更改它。清单 35-1 展示了带有访问级别说明符的 `point` 类。

**清单 35-1：带有访问级别说明符的 `point` 类**

`struct point`

`{`

`public:`

`point() : point{0.0, 0.0} {}`

`point(double x, double y) : x_{x}, y_{y} {}`

`point(point const&) = default;`

`double x() const { return x_; }`

`double y() const { return y_; }`

`double angle()    const { return std::atan2(y(), x()); }`

`double distance() const { return std::sqrt(x()*x() + y()*y()); }`

`void move_cartesian(double x, double y)`

`{`

`x_ = x;`

`y_ = y;`

`}`

`void move_polar(double r, double angle)`

`{`

`move_cartesian(r * std::cos(angle), r * std::sin(angle));`

`}`

`void scale_cartesian(double s)       { scale_cartesian(s, s); }`

`void scale_cartesian(double xs, double ys)`

`{`

`move_cartesian(x() * xs, y() * ys);`

`}`

`void scale_polar(double r)           { move_polar(distance() * r, angle()); }`

`void rotate(double a)                { move_polar(distance(), angle() + a); }`

`void offset(double o)                { offset(o, o); }`

`void offset(double xo, double yo)    { move_cartesian(x() + xo, y() + yo); }`

`private:`

`double x_;`

`double y_;`

`};`

数据成员是私有的，因此只有 `point` 自身的成员函数才能修改它们。公有成员函数通过公有的 `x()` 和 `y()` 成员函数提供对位置的访问。

**提示**

始终将数据成员设为私有，并仅通过成员函数提供访问。

要修改位置，请注意 `point` 不允许用户随意分配新的 x 或 y 值。相反，它提供了几个公有成员函数，用于将点移动到绝对位置或相对于当前位置的位置。

公有成员函数允许你使用笛卡尔坐标（即熟悉的 x 和 y 位置）或极坐标（将位置指定为相对于 x 轴的角度和距原点的距离）进行工作。点的两种表示法各有用途，并且都可以唯一地指定二维空间中的任何位置。一些用户更喜欢极坐标表示法，而另一些用户则更喜欢笛卡尔表示法。两种用户都不能直接访问数据成员，因此 `point` 类实际如何存储坐标并不重要。实际上，你可以通过仅更改少数几个成员函数，将 `point` 的实现更改为将距离和角度存储为数据成员。你需要更改哪些成员函数？

*   _____________________________________________________________
*   _____________________________________________________________

将数据成员从 `x_` 和 `y_` 更改为 `r_` 和 `angle_` 需要更改 `x`、`y`、`angle` 和 `distance` 成员函数，仅仅是为了访问数据成员。你还必须更改两个 `move` 函数：`move_polar` 和 `move_cartesian`。最后，你必须修改构造函数。不需要其他更改。因为 `scale` 和 `offset` 函数不直接访问数据成员，而是调用其他成员函数，所以它们与类实现的更改隔离开来。重写 point 类以在其数据成员中存储极坐标。将你的类与我的类进行比较，我的类如清单 35-2 所示。

**清单 35-2：更改为存储极坐标的 `point` 类**

`struct point`

`{`

`public:`

`point() : point{0.0, 0.0} {}`

`point(double x, double y) : r_{0.0}, angle_{0.0} { move_cartesian(x, y); }`

`point(point const` `&` `) = default;`

`double x() const { return distance() * std::cos(angle()); }`

`double y() const { return distance() * std::sin(angle()); }`

`double angle()    const { return angle_; }`

`double distance() const { return r_; }`

`void move_cartesian(double x, double y)`

`{`

`move_polar(std::sqrt(x*x + y*y), std::atan2(y, x));`

`}`

`void move_polar(double r, double angle)`

`{`

`r_ = r;`

`angle_ = angle;`

`}`

`void scale_cartesian(double s)       { scale_cartesian(s, s); }`

`void scale_cartesian(double xs, double ys)`

`{`

`move_cartesian(x() * xs, y() * ys);`

`}`

`void scale_polar(double r)           { move_polar(distance() * r, angle()); }`

`void rotate(double a)                { move_polar(distance(), angle() + a); }`

`void offset(double o)                { offset(o, o); }`

`void offset(double xo, double yo)    { move_cartesian(x() + xo, y() + yo); }`

`private:`

`double r_;`

`double angle_;`

`};`

一个小困难是构造函数。理想情况下，`point` 应该有两个构造函数，一个接受极坐标，另一个接受笛卡尔坐标。问题在于两组坐标都是数字对，重载无法区分这些参数。这意味着你不能对这些构造函数使用普通的函数重载。相反，你可以添加第三个参数：一个标志，指示是将前两个参数解释为极坐标还是笛卡尔坐标。

`polar(double a, double b, bool is_polar)`

`{`

`if (is_polar)`

`move_polar(a, b);`

`else`

`move_cartesian(a, b);`

`}`

这有点权宜之计，但目前只能这样。在本书的后面，你将学习更清晰的技术来完成此任务。

## class 与 struct

探索 34 暗示了 `class` 关键字以某种方式参与了类定义，尽管本书到目前为止的所有示例都使用 `struct` 关键字。现在是时候了解真相了。

真相非常简单。`struct` 和 `class` 关键字都用于开始类定义。唯一的区别是默认访问级别：`class` 默认为 `private`，`struct` 默认为 `public`。仅此而已。

按照惯例，程序员倾向于使用 `class` 进行类定义。一个常见（但并非普遍）的约定是从公有接口开始类定义，将私有成员隐藏在类定义的底部。清单 35-3 展示了 `point` 类的最新版本，这次使用 `class` 关键字定义。

**清单 35-3：使用 `class` 关键字定义的 `point` 类**

`class point`

`{`

`public:`

  `point() : r_{0.0}, angle_{0.0} {}`

  `double x() const { return distance() * std::cos(angle()); }`

  `double y() const { return distance() * std::sin(angle()); }`

  `double angle()    const { return angle_; }`

  `double distance() const { return r_; }`

  `… 为简洁起见，省略了其他成员函数 …`

`private:`

  `double r_;`

  `double angle_;`

`};`



## 普通旧数据（Plain Old Data）

那么 `struct` 关键字到底有什么用呢？入门书籍的作者喜欢它，因为我们可以逐步引入类等概念，而不会让读者一下子陷入太多细节，比如访问级别。但在实际程序中呢？

`struct` 关键字在 C 语言兼容性方面扮演着关键角色。C++ 是一种与 C 截然不同的语言，但许多程序必须与 C 世界交互。C++ 有几个关键特性用于与 C 交互，其中之一就是 POD。没错，POD 是 Plain Old Data（普通旧数据）的缩写。

内置类型都是 POD。一个类如果只有公有的 POD 类型作为数据成员，并且没有构造函数和重载的赋值运算符，那么它就是一个 POD 类型。而包含私有成员、引用类型成员或其他非 POD 类型成员、构造函数或赋值运算符的类，则不是 POD。

POD 类型的重要性在于，C++ 库、第三方库或操作系统接口中的传统 C 函数需要 POD 类型。本书不会深入介绍这些函数的细节，但如果你发现自己需要调用 `memcpy`、`fwrite`、`ReadFileEx` 或任何相关的众多函数，你就必须确保使用的是 POD 类。

POD 类通常用 `struct` 声明，并且同一个头文件可以同时用于 C 和 C++ 程序。即使你不打算与 C 程序共享该头文件，以这种方式使用 `struct` 也能向读者强调该类是 POD。并非所有人都用 `struct` 来表示 POD，但这是我个人代码中遵循的惯例。在所有其他情况下，我使用 `class`，以提醒读者该类可以利用 C++ 的特性，并且不需要保持与 C 的兼容性。

## 公有还是私有？

通常，你可以轻松判断哪些成员应该是公有的，哪些应该是私有的。然而，有时你不得不停下来思考。以 `rational` 类为例（上次出现在探索 33 中）。重写 `rational` 类以利用访问级别。

你决定将 `reduce()` 设为公有还是私有？我选择了私有，因为没有任何外部调用者需要调用 `reduce()`。相反，唯一会调用 `reduce()` 的成员函数是那些自身会修改数据成员的函数。因此，`reduce()` 对外部隐藏，作为一个实现细节。你隐藏的细节越多越好，因为这会使你的类更易于使用。

当你添加访问函数时，你是只允许调用者修改分子吗？你编写了只修改分母的函数吗？还是你要求用户同时赋值两者？`rational` 对象的用户应将其视为一个单一的实体，一个数字。你不能只给浮点数赋一个新的指数，同样，你也不应该只给有理数赋一个新的分子。另一方面，我认为没有理由不让调用者只查看分子或只查看分母。例如，你可能想编写自己的输出格式化函数，这需要分别知道分子和分母。

一个表明你做出了正确选择的好迹象是，你可以轻松地重写所有运算符函数。这些函数不应访问 `rational` 的数据成员，而只应使用公有函数。如果你试图访问任何私有成员，你会很快发现编译器不允许你这样做。这就是私有性的意义所在。

将你的解决方案与我的解决方案进行比较，如清单 35-4 所示。

清单 35-4. `rational` 类的最新重写

`#include <cassert>`

`#include <cstdlib>`

`#include <iostream>`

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

`/// 将有理数（分数）表示为分子和分母。`

`class rational`

`{`

`public:`

`rational(): rational{0}  {}`

`rational(int num): numerator_{num}, denominator_{1} {} // 无需约分`

`rational(rational const&) = default;`

`rational(int num, int den)`

`: numerator_{num}, denominator_{den}`

`{`

`reduce();`

`}`

`rational(double r)`

`: rational{static_cast<int>(r * 10000), 10000}`

`{`

`reduce();`

`}`

`int numerator()   const { return numerator_; }`

`int denominator() const { return denominator_; }`

`float to_float()`

`const`

`{`

`return static_cast<float>(numerator()) / denominator();`

`}`

`double to_double()`

`const`

`{`

`return static_cast<double>(numerator()) / denominator();`

`}`

`long double to_long_double()`

`const`

`{`

`return static_cast<long double>(numerator()) /`

`denominator();`

`}`

`/// 赋值分子和分母，然后约分为最简形式。`

`void assign(int num, int den)`

`{`

`numerator_ = num;`

`denominator_ = den;`

`reduce();`

`}`

`private:`

`/// 通过最大公约数约分分子和分母。`

`void reduce()`

`{`

`assert(denominator() != 0);`

`if (denominator() < 0)`

`{`

`denominator_ = -denominator();`

`numerator_ = -numerator();`

`}`

`int div{gcd(numerator(), denominator())};`

`numerator_ = numerator() / div;`

`denominator_ = denominator() / div;`

`}`

`int numerator_;`

`int denominator_;`

`};`

`/// 有理数的绝对值。`

`rational abs(rational const& r)`

`{`

`return rational{std::abs(r.numerator()), r.denominator()};`

`}`

`/// 有理数的一元取反。`

`rational operator-(rational const& r)`

`{`

`return rational{-r.numerator(), r.denominator()};`

`}`

`/// 有理数加法。`

`rational operator+(rational const& lhs, rational const& rhs)`

`{`

`return rational{`

`lhs.numerator() * rhs.denominator() + rhs.numerator() * lhs.denominator(),`

`lhs.denominator() * rhs.denominator()};`

`}`

`/// 有理数减法。`



`rational operator-(rational const& lhs, rational const& rhs)`

`{`

`return rational{`

`lhs.numerator() * rhs.denominator() - rhs.numerator() * lhs.denominator(),`

`lhs.denominator() * rhs.denominator()};`

`}`

`/// 有理数的乘法。`

`rational operator*(rational const& lhs, rational const& rhs)`

`{`

`return rational{lhs.numerator() * rhs.numerator(),`

`lhs.denominator() * rhs.denominator()};`

`}`

`/// 有理数的除法。`

`/// TODO: 检查除零错误`

`rational operator/(rational const& lhs, rational const& rhs)`

`{`

`return rational{lhs.numerator() * rhs.denominator(),`

`lhs.denominator() * rhs.numerator()};`

`}`

`/// 比较两个有理数是否相等。`

`bool operator==(rational const& a, rational const& b)`

`{`

`return a.numerator() == b.numerator() and a.denominator() == b.denominator();`

`}`

`/// 比较两个有理数是否不相等。`

`inline bool operator!=(rational const& a, rational const& b)`

`{`

`return not (a == b);`

`}`

`/// 比较两个有理数是否小于。`

`bool operator<(rational const& a, rational const& b)`

`{`

`return a.numerator() * b.denominator() < b.numerator() * a.denominator();`

`}`

`/// 比较两个有理数是否小于或等于。`

`inline bool operator<=(rational const& a, rational const& b)`

`{`

`return not (b < a);`

`}`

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

`/// 读取一个有理数。`

`/// 格式为 @em 整数 @c / @em 整数。`

`std::istream& operator>>(std::istream& in, rational& rat)`

`{`

`int n{}, d{};`

`char sep{};`

`if (not (in >> n >> sep))`

`// 读取分子或分隔符时出错。`

`in.setstate(in.failbit);`

`else if (sep != '/')`

`{`

`// 将分隔符推回输入流，以便下一次输入操作`

`// 能够读取它。`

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

`tmp << rat.numerator() << '/' << rat.denominator();`

`out << tmp.str();`

`return out;`

`}`

你可以将清单 35-4 保存为 `rational.hpp`，以便在自己的程序中反复使用。随着你学习 C++ 更高级的特性，你将再次回顾这个类。

类是面向对象编程的基本构建块之一。既然你已经了解了类的工作原理，就可以看到它们如何应用于这种编程风格，而这正是下一个探索的主题。

