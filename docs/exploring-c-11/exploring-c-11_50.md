# 50. 模板特化

**摘要**

编写一个模板，然后多次使用该模板，每次使用不同的模板参数，这是 C++ 的一大特色。更棒的是能够对规则做出例外处理。也就是说，你可以告诉编译器，对于大多数模板参数使用一个模板，但对于某些特定的参数类型，它应该使用不同的模板定义。本次探索将介绍这一特性。

编写一个模板，然后多次使用该模板，每次使用不同的模板参数，这是 C++ 的一大特色。更棒的是能够对规则做出例外处理。也就是说，你可以告诉编译器，对于大多数模板参数使用一个模板，但对于某些特定的参数类型，它应该使用不同的模板定义。本次探索将介绍这一特性。



## 实例化与特化

模板术语有些棘手。当你使用模板时，这被称为实例化模板。模板实例是编译器通过将模板实参应用于模板定义而创建的具体函数或类。模板实例的另一个名称是特化。因此，`rational<int>` 是模板 `rational<>` 的一个特化。

因此，特化是针对一组特定模板实参的模板实现。C++ 允许你为一组特定的模板实参定义自定义特化；也就是说，你可以为模板设定的规则创建一个例外。当你自行定义特化，而不是让编译器为你实例化模板时，这被称为显式特化。相应地，由编译器自动创建的特化则是隐式特化。（显式特化也称为全特化，原因将在下一次探索中阐明。）例如，假设你定义了一个简单的类模板 `point` 来表示 (x, y) 坐标，并将其做成一个模板，以接受任何数值类型作为 x 和 y 的类型。由于某些类型很大，你决定尽可能通过 const 引用传递值，如清单 50-1 所示。

**清单 50-1. `point` 类模板**

`template<class T>`

`class point`

`{`

`public:`

`typedef T value_type;`

`point(T const& x, T const& y) : x_{x}, y_{y} {}`

`point() : point{T{}, T{}} {}`

`T const& x() const { return x_; }`

`T const& y() const { return y_; }`

`void move_absolute(T const& x, T const& y) {`

`x_ = x;`

`y_ = y;`

`}`

`void move_relative(T const& dx, T const& dy) {`

`x_ += dx;`

`y_ += dy;`

`}`

`private:`

`T x_;`

`T y_;`

`};`

`point` 模板适用于 `int`、`double`、`rational` 以及任何行为与内置数值类型相同的类型。如果你有，比如说，一个任意精度的数值类型，你也可以使用它，并且由于此类对象可能非常大，按引用传递是默认行为的一个好选择。

另一方面，`point<int>` 是一种相当常见的用法，尤其是在图形用户界面中。在数学上下文中，`point<double>` 可能更常见。无论哪种情况，你可能会认为按引用传递值实际上是浪费的。你可以为 `point<int>` 定义一个显式特化，以按值传递参数，如清单 50-2 所示。

**清单 50-2. `point<int>` 特化**

`template<>`

`class point<int>`

`{`

`public:`

`typedef int value_type;`

`point(int x, int y) : x_{x}, y_{y} {}`

`point() : point{0, 0} {}`

`int x() const { return x_; }`

`int y() const { return y_; }`

`void move_absolute(int x, int y) {`

`x_ = x;`

`y_ = y;`

`}`

`void move_relative(int dx, int dy) {`

`x_ += dx;`

`y_ += dy;`

`}`

`private:`

`int x_;`

`int y_;`

`};`

以 `template<>`（注意空尖括号）开始一个显式特化，这告诉编译器你正在编写一个显式特化。接下来是定义。注意类名是如何成为特化的模板名称的：`point<int>`。编译器就是这样知道你在特化什么。在你可以特化一个模板之前，你必须通过类模板名称的声明或类模板的完整定义，将类模板（称为主模板）告知编译器。通常，你会将类模板声明及其特化按正确顺序放在同一个头文件中。

你的显式特化完全取代了该模板实参（或多个实参；如果模板接受多个实参，你必须为每个实参提供一个特定值）的模板声明。尽管惯例要求 `point<int>` 应定义与主模板 `point<>` 相同的所有成员，但编译器并不施加此类限制。

为 `point<double>` 编写一个显式特化。在主模板和特化中添加一条调试语句，以便你可以向自己证明编译器确实选择了特化。编写一个主程序来使用 `point<double>` 和 `point<short>`，并检查正确的调试语句是否执行。清单 50-3 展示了我编写该程序时的样子。

**清单 50-3. 特化 `point<double>` 并测试代码**

`#include <iostream>`

`template<class T>`

`class point`

`{`

`public:`

`typedef T value_type;`

`point(T const& x, T const& y) : x_{x}, y_{y} {}`

`point() : point{T{}, T{}} { std::cout << "point<>()\n"; }`

`T const& x() const { return x_; }`

`T const& y() const { return y_; }`

`void move_absolute(T const& x, T const& y) {`

`x_ = x;`

`y_ = y;`

`}`

`void move_relative(T const& dx, T const& dy) {`

`x_ += dx;`

`y_ += dy;`

`}`

`private:`

`T x_;`

`T y_;`

`};`

`template<>`

`class point<double>`

`{`

`public:`

`typedef double value_type;`

`point(double  x, double y) : x_(x), y_(y) {}`

`point() : point{0.0, 0.0} { std::cout << "point<double> specialization\n"; }`

`double x() const { return x_; }`

`double y() const { return y_; }`

`void move_absolute(double x, double y) {`

`x_ = x;`

`y_ = y;`

`}`

`void move_relative(double dx, double dy) {`

`x_ += dx;`

`y_ += dy;`

`}`

`private:`

`double x_;`

`double y_;`

`};`

`int main()`

`{`

`point<short> s;`

`point<double> d;`

`s.move_absolute(10, 20);`

`d.move_absolute(1.23, 4.56);`

`}`

如果你真的想玩点花样，可以包含 `<typeinfo>` 头文件，并在主模板中调用 `typeid(T).name()` 来获取描述类型 T 的字符串。该字符串的确切内容取决于实现。`typeid` 关键字返回一个描述类型的 `typeinfo` 对象（定义在 `<typeinfo>` 中），或者你可以将该关键字应用于表达式以获取表达式类型的信息。你不能对 `typeinfo` 对象做太多操作。它不是一个反射机制，但你可以调用 `name()` 成员函数来获取一个由实现定义的名称。当你在复杂的模板场景中，不太确定编译器认为模板实参是什么时，这是一种方便的调试技术。因此，将构造函数编写如下：

`point() : x_(), y_() { std::cout << "point<" << typeid(T).name() << ">()\n"; }`

我手头的一个编译器输出：

`point<short>()`

`point<double> specialization`

另一个编译器输出：

`point<s>()`

`point<double> specialization`



## 自定义比较器

`map` 容器允许你提供自定义比较器。默认行为是 `map` 使用模板类 `std::less<>`，这是一个使用 `<` 运算符比较键的函数对象。如果你想存储一个无法用 `<` 比较的类型，你可以为你的类型特化 `std::less`。例如，假设你有一个 `person` 类，它存储了人的姓名、地址和电话号码。你想将 `person` 对象存储在 `map` 中，并按姓名排序。你只需要编写一个模板特化 `std::less<person>`，如清单 50-4 所示。

**清单 50-4. 特化 `std::less` 以按姓名比较 `person` 对象**

`#include <functional>`

`#include <iostream>`

`#include <map>`

`#include <string>`

`class person {`

`public:`

   `person() : name_{}, address_{}, phone_{} {}`

   `person(std::string const& name,`

          `std::string const& address,`

          `std::string const& phone)`

   `: name_{name}, address_{address}, phone_{phone}`

   `{}`

   `std::string const& name()    const { return name_; }`

   `std::string const& address() const { return address_; }`

   `std::string const& phone()   const { return phone_; }`

`private:`

   `std::string name_, address_, phone_;`

`};`

`namespace std {`

   `template<>`

   `struct less<person> {`

      `bool operator()(person const& a, person const& b) const {`

         `return a.name() < b.name();`

      `}`

   `};`

`}`

`int main()`

`{`

   `std::map<person, int> people;`

   `people[person{"Ray", "123 Erewhon", "555-5555"}] = 42;`

   `people[person{"Arthur", "456 Utopia", "123-4567"}]= 10;`

   `std::cout << people.begin()->first.name() << '\n';`

`}`

你可以特化定义在 `std` 命名空间中的模板，但不能向 `std` 中添加新的声明。`std::less` 模板在 `<functional>` 头文件中声明。该头文件定义了所有关系运算符和相等运算符的比较器模板，以及其他一些模板。详情请查阅语言参考。目前重要的是 `std::less` 主模板的样子，即当 C++ 找不到显式特化（例如 `std::less<person>`）时使用的那个主模板。编写一个类模板 `less` 的定义，使其作为主模板，能够用 `<` 运算符比较任何可比较的对象。将你的解决方案与清单 50-5 进行对比。

**清单 50-5. 主 `std::less` 类模板**

`template<class T>`

`struct less`

`{`

   `bool operator()(T const& a, T const& b) const { return a < b; }`

`};`

查看一下你的标准库中的 `<functional>` 头文件。它可能位于 `<functional>` 包含的另一个文件中，并且可能比清单 50-5 更复杂，但你应该能够找到一些你能识别和理解的内容。（例如，C++ 标准还强制要求为参数和返回类型定义成员 typedef。）

## 特化函数模板

你可以特化一个函数模板，但你应该优先选择重载而非模板。例如，让我们继续使用 `absval` 的模板形式（探索 48）。假设你有一个任意精度整数类 `integer`，它有一个高效的绝对值函数（即，它只是清除符号位，因此无需将值与零比较）。你希望使用 `integer` 的绝对值的高效方法，而不是 `absval` 的模板形式。尽管 C++ 允许你特化 `absval<>` 函数模板，但更好的解决方案是重载 `absval` 函数（非模板）。

`integer absval(integer i)`

`{`

   `i.clear_sign_bit();`

   `return i;`

`}`

当编译器看到对 `absval` 的调用时，它会检查参数的类型。如果该类型与非模板函数中使用的参数类型匹配，编译器会安排调用该函数。如果它无法将参数类型与参数类型匹配，则会检查模板函数。具体的规则很复杂，我将在本书后面讨论。现在，只需记住编译器优先选择非模板函数而非模板函数，但如果它无法在非模板函数的参数类型和参数类型之间找到良好匹配，它将使用模板函数。

然而，有时即使你只是想重载 `absval` 函数，你也必须编写一个模板函数。例如，假设你想改进 `rational<T>` 类模板的绝对值函数。无需将整个值与零比较；只需比较分子，避免不必要的乘法运算。

`template<class T>`

`rational<T> absval(rational<T> const& r)`

`{`

  `if (r.numerator() < 0) // 避免在 operator< 中进行不必要的乘法`

    `return -r;`

  `else`

    `return r;`

`}`

当你调用 `absval` 时，以通常的方式传递一个参数。如果你传递一个 `int`、`double` 或其他内置数值类型，编译器会实例化原始函数模板。如果你传递一个 `integer` 对象，编译器会调用重载的非模板函数，如果你传递一个 `rational` 对象，编译器会实例化重载的函数模板。



## 特化

特化的另一个用途是定义一个模板，用于捕获某个类型的特征（traits）。你已经见过一个 traits 模板的例子：`std::numeric_limits`。`<limits>` 头文件定义了一个名为 `std::numeric_limits` 的类模板。主模板相当乏味，它指出该类型具有零位精度、基数为零等等。这个模板唯一有意义的方式就是对其进行特化。因此，`<limits>` 头文件也为所有内置类型定义了该模板的显式特化。这样，你就可以通过调用 `std::numeric_limits<int>::min()` 来发现最小的 `int`，或者通过 `std::numeric_limits<double>::radix` 来确定 `double` 的浮点基数，等等。每个特化都声明了相同的成员，但成员的值是特定于该特化的。（注意，编译器并不会强制要求每个特化都声明相同的成员。C++ 标准对 `numeric_limits` 提出了这一要求，并且由库作者来正确实现该标准，但编译器不会提供任何帮助。）

当你创建一种数值类型（例如 `rational`）时，你可以定义自己的特化。定义一个模板的模板会涉及一些困难，我将在下一章中介绍。因此，现在先回到清单 46-10 和那种老式的、非模板的 `rational` 类，它硬编码了 `int` 作为基础类型。清单 50-6 展示了如何为这个 `rational` 类特化 `numeric_limits`。

**清单 50-6. 为 `rational` 类特化 `numeric_limits`**

`namespace std {`

`template<>`

`class numeric_limits<rational>`

`{`

`public:`

`static constexpr bool is_specialized{true};`

`static constexpr rational min() noexcept { return rational(numeric_limits<int>::min()); }`

`static constexpr rational max() noexcept { return rational(numeric_limits<int>::max()); }`

`static rational lowest() noexcept { return -max(); }`

`static constexpr int digits{ 2 * numeric_limits<int>::digits };`

`static constexpr int digits10{ numeric_limits<int>::digits10 };`

`static constexpr int max_digits10{ numeric_limits<int>::max_digits10 };`

`static constexpr bool is_signed{ true };`

`static constexpr bool is_integer{ false };`

`static constexpr bool is_exact{ true };`

`static constexpr int radix{ 2 };`

`static constexpr bool is_bounded{ true };`

`static constexpr bool is_modulo{ false };`

`static constexpr bool traps{ std::numeric_limits<int>::traps };`

`static rational epsilon() noexcept`

`{ return rational(1, numeric_limits<int>::max()-1); }`

`static rational round_error() noexcept`

`{ return rational(1, numeric_limits<int>::max()); }`

`// 以下成员仅对浮点类型有意义。`

`static constexpr int min_exponent{ 0 };`

`static constexpr int min_exponent10{ 0 };`

`static constexpr int max_exponent{ 0 };`

`static constexpr int max_exponent10{ 0 };`

`static constexpr bool has_infinity{ false };`

`static constexpr bool has_quiet_NaN{ false };`

`static constexpr bool has_signaling_NaN{ false };`

`static constexpr float_denorm_style has_denorm {denorm_absent};`

`static constexpr bool has_denorm_loss {false};`

`// 以下成员仅针对浮点类型设计，但即使对于非浮点类型，你也必须定义它们。`

`// 它们返回的值不必有意义。`

`static constexpr rational infinity() noexcept { return max(); }`

`static constexpr rational quiet_NaN() noexcept { return rational(); }`

`static constexpr rational signaling_NaN() noexcept { return rational(); }`

`static constexpr rational denorm_min() noexcept { return rational(); }`

`static constexpr bool is_iec559{ false };`

`static constexpr bool tinyness_before{ false };`

`static constexpr float_round_style round_style{ round_toward_zero };`

`};`

`} // namespace std`

这个例子中有一些新东西。它们现在并不重要，但在 C++ 中，你必须把所有微小的细节都做对，否则编译器会严厉地表示反对。第一行以 `namespace std` 开头，这是将名称放入标准库的方式。你不允许向标准库中添加新名称（尽管标准并未要求编译器在你违反此规则时发出错误消息），但你可以特化标准库已经定义的模板。注意命名空间的左花括号，它在清单的最后一行有一个对应的右花括号。（这个主题将在第 52 章中更深入地讨论。）

所有成员函数都在其名称和函数体之间带有 `noexcept`。这告诉编译器该函数不会抛出任何异常（回顾第 45 章）。如果该函数在运行时确实抛出了异常，程序会不调用任何析构函数而直接终止。（这个主题将在第 60 章中更深入地讨论。）

`constexpr` 说明符与 `const` 类似，但它告诉编译器该值是一个编译时常量。为了使一个函数成为 `constexpr`，编译器施加了许多限制。特别是，函数体必须是一个单独的 `return` 语句，不能有其他语句。它调用的任何函数也必须是 `constexpr`。函数参数和返回类型必须是内置类型，或者可以使用 `constexpr` 构造函数构造的类型。一个 `constexpr` 函数不能调用非 `constexpr` 函数。如果违反了任何限制，该函数就不能被声明为 `constexpr`。因此，`gcd()` 函数不能是 `constexpr`，所以 `reduce()` 不能是 `constexpr`，因此双参数构造函数也不能是 `constexpr`。能够编写一个在编译时被调用的函数是非常有用的，我们将在未来再次讨论 `constexpr`。

提示

在首次编写模板时，先从非模板版本开始。调试非模板函数或类要容易得多。一旦非模板版本可以正常工作，再将其改为模板。

模板特化还有许多其他用途，但在我们深入探讨之前，下一章将介绍一种特殊的特化，即你的特化仍然需要模板参数，这被称为部分特化。

