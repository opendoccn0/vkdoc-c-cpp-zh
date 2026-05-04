# 68. 名称、命名空间与模板

摘要

命名空间和模板的基础用法直观且易于掌握。利用实参依赖查找（ADL）也很简单：将自由函数和运算符声明在与类相同的命名空间中即可。但有时情况并非如此简单。尤其是在使用模板时，你可能会陷入奇怪的困境，编译器会发出怪异而无用的消息，这时你才意识到自己本应花更多时间深入学习名称、命名空间和模板，而不仅仅是基础。

命名空间和模板的基础用法直观且易于掌握。利用实参依赖查找（ADL）也很简单：将自由函数和运算符声明在与类相同的命名空间中即可。但有时情况并非如此简单。尤其是在使用模板时，你可能会陷入奇怪的困境，编译器会发出怪异而无用的消息，这时你才意识到自己本应花更多时间深入学习名称、命名空间和模板，而不仅仅是基础。

详细的规则可能极其复杂，因为它们必须涵盖所有病态情况，例如，解释为什么以下代码是合法的（尽管会产生一些编译器警告）以及它的含义：

`enum X { X };`

`void XX(enum X X=::X) { if (enum X X=X) X; }`

以及为什么以下代码是非法的：

`enum X { X } X;`

`void XX(X X=X) { if (X X=X) X; }`

但理性的程序员不会以这种方式编写代码，一些常识性指导原则有助于简化这些复杂的规则。因此，本探索章节提供了比本书前面部分更详细的说明，但省略了许多仅在参加 C++代码混淆大赛时才有意义的琐碎细节。

## 通用规则

某些规则适用于所有类型的名称查找。（后续章节将考察特定上下文中的特殊规则）。基本规则是：当编译器在源代码中遇到一个名称时，必须知道该名称的含义。

大多数名称必须在文件中（或在包含的头文件中）比其使用位置更早地声明。唯一的例外是在成员函数的定义中：一个名称可以是同一类的另一个成员，即使该成员在类定义中的声明位置晚于该名称的使用位置。在同一个作用域内，名称必须唯一，但重载函数和运算符除外。如果你试图声明两个会冲突的名称，例如在同一作用域内声明两个同名的变量，或在单个类中声明同名的数据成员和成员函数，编译器会报错。

函数可以有多个同名声明，遵循重载规则，即参数数量或类型必须不同，或者成员函数的`const`限定必须不同。

访问规则（public、private 或 protected）对类成员（嵌套类型和 typedef、数据成员以及成员函数）的名称查找规则没有影响。通常的名称查找规则会先识别出正确的声明，然后编译器才会检查对该名称的访问是否被允许。

一个名称是否为虚函数对名称查找没有影响。名称会被正常查找，一旦找到该名称，编译器就会检查它是否为虚函数。如果是，并且对象是通过引用或指针访问的，编译器会生成必要的代码来执行对实际函数的运行时查找。

## 模板中的名称查找

模板使名称查找变得复杂。特别是，一个名称可能依赖于模板参数。这种依赖名称具有与非依赖名称不同的查找规则。依赖名称的含义可能会根据模板特化中使用的模板参数而改变。一个特化可能将一个名称声明为类型，而另一个特化可能将其声明为函数。（当然，这种编程风格极不推荐，但 C++的规则必须允许这种可能性存在。）

非依赖名称的查找遵循模板定义处的常规名称查找规则。依赖名称的查找，除了应用模板定义处的常规规则外，还可能包括在与模板实例化相关的命名空间中进行查找。后续章节将根据所执行的名称查找类型提供更多细节。

## 三种名称查找方式

C++ 定义了三种名称查找方式：成员访问运算符；以类、枚举或命名空间名称开头的名称；以及裸名称。

*   类成员访问运算符是 `.` 或 `->`。左侧是一个表达式，该表达式产生一个类类型的对象、对象的引用或对象的指针。点号（.）要求对象或引用，而 `->` 要求指针。右侧是一个成员名称（数据成员或成员函数）。例如，在表达式 `cout.width(3)` 中，`cout` 是对象，`width` 是成员名称。
*   类、枚举或命名空间名称后面可以跟作用域运算符（`::`）和一个名称，例如 `std::string`。该名称被称为由类、枚举或命名空间名称限定。作用域运算符左侧不能出现其他类型的名称。编译器会在该类、枚举或命名空间的作用域内查找该名称。该名称本身可以是另一个类、枚举或命名空间的名称，也可以是函数、变量或 typedef 名称。例如，在 `std::chrono::system_clock::duration` 中，`std` 和 `chrono` 是命名空间名称；`system_clock` 是类名称；而 `duration` 是一个成员 typedef。
*   一个普通的标识符或运算符被称为非限定名称。该名称可以是命名空间名称、类型名称、函数名称或对象名称，具体取决于上下文。不同的上下文有不同的查找规则。

接下来的三节将更详细地描述每种名称查找方式。



## 成员访问运算符

成员访问运算符的规则最为简单。成员访问运算符（`.` 或 `->`）的左侧决定了查找的上下文。该对象必须具有类类型（或指向类类型的指针或引用），右侧的名称必须是该类或其祖先类的数据成员或成员函数。查找从对象的声明类型开始，然后继续在其基类（或多个基类，按声明顺序从左到右搜索多个类）及其基类中查找，以此类推，在第一个找到匹配名称的类处停止。

如果该名称是一个函数，编译器会在同一个类中收集所有同名声明，并根据函数和运算符重载的规则选择一个函数。请注意，编译器不会考虑祖先类中的任何函数。一旦找到名称，名称查找就会停止。如果你希望基类的名称参与运算符重载，请在派生类中使用 `using` 声明，将基类名称引入派生类的上下文中。

在成员函数体内，左侧对象可以是 `this` 关键字，它是指向成员访问运算符左侧对象的指针。如果成员函数使用 `const` 限定符声明，则 `this` 是指向 `const` 的指针。如果基类是模板参数或依赖于模板参数，则在模板实例化之前，编译器不知道可以从基类继承哪些成员。你应该使用 `this->` 来访问继承的成员，以告知编译器该名称是一个成员名称，编译器将在实例化模板时查找该名称。

清单 68-1 演示了成员访问运算符的几种用法。

**清单 68-1. 成员访问运算符**

`#include <cmath>`

`#include <iostream>`

`template<class T>`

`class point2d {`

`public:`

`point2d(T x, T y) : x_(x), y_(y) {}`

`virtual ∼point2d() {}`

`T x() const { return x_; }`

`T y() const { return y_; }`

`T abs() const { return std::sqrt(x() * x() + y() * y()); }`

`virtual void print(std::ostream& stream) const {`

`stream << '(' << x() << ", " << y() << ')';`

`}`

`private:`

`T x_, y_;`

`};`

`template<class T>`

`class point3d : public point2d<T> {`

`public:`

`point3d(T x, T y, T z) : point2d<T>(x, y), z_(z) {}`

`T z() const { return z_; }`

`T abs() const {`

`return static_cast<T>(std::sqrt(` `this->x` `() *` `this->x` `() +`

`this->y` `() *` `this->y` `() +`

`this->z` `() *` `this->z` `()));`

`}`

`virtual void print(std::ostream& stream) const {`

`stream << '(' <<` `this->x` `() << ", " <<` `this->y` `() << ", " << z() << ')';`

`}`

`private:`

`T z_;`

`};`

`template<class T>`

`std::ostream& operator<<(std::ostream& stream, point2d<T> const& pt)`

`{`

`pt.print` `(stream);`

`return stream;`

`}`

`int main()`

`{`

`point3d<int> origin{0, 0, 0};`

`std::cout << "abs(origin) = " <<` `origin.abs` `() << '\n';`

`point3d<int> unit{1, 1, 1};`

`point2d<int>* ptr{ &unit };`

`std::cout << "abs(unit) = " <<` `ptr->abs` `() << '\n';`

`std::cout << "*ptr = " << *ptr << '\n';`

`}`

`main()` 函数以你习惯的方式使用了成员名称查找。这种用法易于理解，并且你在本书中一直在使用它。然而，在 `point3d::abs()` 中使用成员名称查找则更有趣。之所以必须使用 `this->`，是因为基类 `point2d<T>` 依赖于模板参数 `T`。

`operator<<` 函数接受一个指向 `point2d` 实例的引用，并调用其 `print` 函数。虚函数会被分派到实际的函数，在本例中即 `point3d::print`。你知道这是如何工作的，因此这里只是提醒你编译器如何在 `point2d` 类模板中查找名称 `print`，因为这是 `pt` 函数参数的类型。



## 限定名称查找

限定名称使用作用域（`::`）运算符。从第一个程序开始，你就在使用限定名称了。名称 `std::string` 就是限定的，这意味着名称 `string` 是在由 `std::` 限定符指定的上下文中进行查找的。在这个简单的类中，`std` 命名了一个命名空间，因此 `string` 在该命名空间中被查找。

限定符也可以是类名或作用域枚举的名称。类名可以嵌套，因此作用域运算符的左侧和右侧都可以是类名。如果左侧的名称是枚举类型的名称，那么右侧的名称必须是该类型中的一个枚举项。

编译器从最左侧的名称开始搜索。如果最左侧的名称以作用域运算符开头（例如 `::std::string`），编译器会在全局作用域中查找该名称。否则，它会使用非限定名称的常规查找规则（如下一节所述）来确定作用域，该作用域将用于作用域运算符的右侧。如果右侧名称后面跟着另一个作用域运算符，那么已识别的名称必须是命名空间、类或作用域枚举的名称，并且编译器会在该作用域中查找右侧名称。此过程重复进行，直到编译器查找到最右侧的名称。

在命名空间内，using 指令告诉编译器也要在目标命名空间以及包含该 using 指令的命名空间中进行搜索。在以下示例中，限定名称 `ns2::Integer` 告诉编译器在命名空间 `ns2` 中查找名称 `Integer`。因为 `ns2` 包含一个 using 指令，编译器也会在命名空间 `ns1` 中搜索，从而找到 `Integer` 类型别名。

`namespace ns1 { typedef int Integer; }`

`namespace ns2 { using namespace ns1; }`

`namespace ns3 { ns2::Integer x; }`

using 声明略有不同。using 指令会影响编译器搜索名称时要查找的命名空间。using 声明不会改变要搜索的命名空间集合，而只是将一个名称添加到包含它的命名空间中。在以下示例中，using 声明将名称 `Integer` 引入命名空间 `ns2`，就好像类型别名是写在 `ns2` 中一样。

`namespace ns1 { typedef int Integer; }`

`namespace ns2 { using ns1::Integer; }`

`namespace ns3 { ns2::Integer x; }`

当一个名称依赖于模板参数时，编译器必须知道该名称是类型的名称还是其他东西（函数或对象）的名称，因为这会影响编译器解析模板体的方式。由于该名称是依赖的，它在一个特化中可能是类型，而在另一个特化中可能是函数。因此，你必须告诉编译器期望什么。如果该名称应该是类型，请在限定名称前加上关键字 `typename`。如果没有 `typename` 关键字，编译器会假定该名称是函数或对象的名称。对于依赖类型，你需要 `typename` 关键字，但如果在非依赖类型之前提供它，也不会造成问题。

清单 68-2 展示了几个限定名称的示例。

清单 68-2. 限定名称查找

`#include <chrono>`

`#include <iostream>`

`namespace outer {`

`namespace inner {`

`class base {`

`public:`

`int value() const { return 1; }`

`static int value(long x) { return static_cast<int>(x); }`

`};`

`}`

`template<class T>`

`class derived : public inner::base {`

`public:`

`typedef T value_type;`

`using` `inner::base::value` `;`

`static value_type example;`

`value_type value(value_type i) const { return i * example; }`

`};`

`template<class T>`

`typename` `derived<T>::value_type derived<T>::example` `= 2;`

`}`

`template<class T>`

`class more_derived : public` `outer::derived` `<T>{`

`public:`

`typedef` `outer::derived` `<T> base_type;`

`typedef typename` `base_type::value_type` `value_type;`

`more_derived(value_type v) : value_{this->value(v)} {}`

`value_type get_value() const { return value_; }`

`private:`

`value_type value_;`

`};`

`int main()`

`{`

`std::chrono::system_clock::time_point` `now{` `std::chrono::system_clock::now` `()};`

`std::cout` `<< now.time_since_epoch().count() << '\n';`

`outer::derived` `<int> d;`

`std::cout` `<< d.value() << '\n';`

`std::cout` `<< d.value(42L) << '\n';`

`std::cout` `<<` `outer::inner::base::value` `(2) << '\n';`

`more_derived<int> md(2);`

`std::cout` `<< md.get_value() << '\n';`

`}`

标准的 `chrono` 库与标准库的其他大部分部分不同，它使用了一个嵌套的命名空间 `std::chrono`。在该命名空间内，`system_clock` 类有一个成员类型别名 `time_point` 和一个函数 `now()`。

`now()` 函数是静态的，因此它作为限定名称被调用，而不是通过使用成员访问运算符来调用。尽管它作用于一个对象，但其行为类似于一个自由函数。`now()` 与完全自由函数之间的唯一区别在于，它的名称由类名限定，而不是由命名空间名限定。探索 50 简要地提到了静态函数。它们并不常用，但这是此类函数有用的实例之一。`now()` 函数使用 `static` 限定符声明，这意味着该函数不需要对象，函数体没有 `this` 指针，并且调用该函数的通常方式是使用限定名称。

数据成员也可以是 `static` 的。（请回顾探索 40 以复习。）成员函数（普通函数或静态函数）可以正常地引用静态数据成员，或者你可以使用限定名称从类外部访问该成员。静态成员函数与自由函数之间的另一个区别是，静态成员函数可以访问类的私有静态成员。如果你声明了一个静态数据成员，你还必须为该成员提供一个定义，通常是在定义成员函数的同一个源文件中。回想一下，非静态数据成员没有定义，因为数据成员的实例是在创建包含它的对象时创建的。静态数据成员独立于任何对象，因此它们也必须独立地定义。

在清单 68-2 中，对 `d.value()` 的第一次调用调用了 `base::value()`。如果没有 `derived` 中的 using 声明，`value()` 的唯一签名是 `value(value_type i)`，这与 `value()` 不匹配，因此会导致编译错误。但是 using `inner::base::value` 声明将 `value` 名称从 `inner::base` 注入进来，将函数 `value()` 和 `value(long)` 添加为重载名称 `value` 的额外函数。因此，当编译器查找 `d.value()` 时，它会搜索所有三个签名，以找到 using 声明注入到 `derived` 中的 `value()`。第二次调用 `d.value(42L)` 调用了 `value(long)`。即使该函数是静态的，也可以使用成员访问运算符来调用它。编译器会忽略该对象，但使用对象的类型作为查找名称的上下文。对 `value(2)` 的最后一次调用由类名限定，因此它只搜索类 `base` 中的 `value` 函数，找到 `value(long)`，并将 `int 2` 转换为 `long`。

在 `more_derived` 类模板中，基类依赖于模板参数 `T`。因此，`base_type` 类型别名是依赖的。编译器需要知道 `base_type::value_type` 是什么，所以 `typename` 关键字告知编译器 `value_type` 是一个类型。



## 非限定名称查找

没有成员访问运算符或限定符的名称即为非限定名称。查找非限定名称的具体规则取决于上下文。例如，在成员函数内部，编译器会先搜索类的其他成员，然后搜索继承的成员，之后再搜索类的命名空间以及外层命名空间。

这些规则符合常识，其细节主要与必须确保所有细节正确的编译器编写者相关。对于大多数程序员来说，凭借常识和几条指导原则即可应对。

*   名称首先在局部作用域中查找，然后在外层作用域中查找。
*   在类中，名称先在类成员中查找，然后在祖先类中查找。
*   在模板中，编译器必须在定义模板时解析所有非限定对象和类型名称，而无需考虑实例化上下文。因此，如果基类依赖于模板参数，编译器不会在基类中搜索名称。
*   如果在类或祖先类中找不到某个名称，或者该名称在任何类上下文之外被调用，编译器会先在直接命名空间中查找，然后在外层命名空间中查找。
*   如果名称是函数或运算符，编译器还会根据参数依赖查找（ADL）规则，在函数参数的命名空间及其外层命名空间中搜索。在模板中，会搜索模板声明和实例化所在的命名空间。

清单 68-3 包含了几个非限定名称查找的示例。

**清单 68-3. 非限定名称查找**

`#include <iostream>`

`namespace outer {`

   `namespace inner {`

      `struct point { int x, y; };`

      `inline` `std` `::ostream& operator<<(` `std` `::ostream& stream,` `point` `const& p)`

      `{`

         `stream` `<< '(' <<` `p` `.x << ", " <<` `p` `.y << ')';`

         `return` `stream` `;`

      `}`

   `}`

`}`

`typedef int Integer;`

`int` `main` `()`

`{`

   `const int multiplier{2};`

   `for (Integer i : { 1, 2, 3}) {`

      `outer` `::inner::point p{` `i` `,` `i` `*` `multiplier` `};`

      `std` `::cout <<` `p` `<< '\n';`

   `}`

`}`

## 参数依赖查找

非限定名称查找中最有趣的形式是参数依赖查找。顾名思义，编译器会在由函数参数确定的命名空间中查找函数名称。作为指导原则，编译器会尽可能广泛地、包容地收集类和命名空间集合，以最大化名称的搜索空间。

更精确地说，如果搜索找到了一个成员函数，编译器就不会应用 ADL，搜索就此停止。否则，编译器会收集一组额外的类和命名空间进行搜索，并将其与常规查找所搜索的命名空间合并。编译器通过检查函数参数的类型来构建这组额外的集合。对于每个函数参数，其类型被声明的类或命名空间会被添加到该集合中。此外，如果参数类型是一个类，其祖先类及其命名空间也会被添加。如果参数是指针，则添加的是基类型的额外类和命名空间。如果你将函数作为参数传递，该函数的参数类型也会被添加到搜索空间中。当编译器搜索这些仅由 ADL 提供的额外命名空间时，它只搜索匹配的函数名称，而忽略类型和变量。

如果函数是模板，额外的类和命名空间包括模板定义所在的命名空间以及模板实例化所在的命名空间。

清单 68-4 展示了几个参数依赖查找的示例。该清单使用了探索 52 中 `numeric` 命名空间内的 `rational` 定义。

**清单 68-4. 参数依赖名称查找**

`#include <cmath>`

`#include <iostream>`

`#include "rational.hpp"`

`namespace data {`

`template<class T>`

`struct point {`

`T x, y;`

`};`

`template<class Ch, class Tr, class T>`

`std::basic_ostream<Ch, Tr>& operator<<(std::basic_ostream<Ch, Tr>& stream, point<T> const& pt)`

`{`

`stream << '(' << pt.x << ", " << pt.y << ')';`

`return stream;`

`}`

`template<class T>`

`T abs(point<T> const& pt) {`

`using namespace std;`

`return sqrt(pt.x * pt.x + pt.y * pt.y);`

`}`

`}`

`namespace numeric {`

`template<class T>`

`rational<T> sqrt(rational<T> r)`

`{`

`using std::sqrt;`

`return rational<T>{sqrt(static_cast<double>(r))};`

`}`

`}`

`int main()`

`{`

`using namespace std;`

`data::point<numeric::rational<int>> a{ numeric::rational<int>{1, 2}, numeric::rational<int>{2, 4} };`

`std::cout << "abs(" << a << ") = " << abs(a) << '\n';`

`}`

从 `main()` 开始，跟踪名称查找过程。

第一个名称是 `data`，它作为非限定名称被查找。编译器找到了在全局命名空间中声明的命名空间 `data`。然后编译器知道要在 `data` 命名空间中查找 `point`，并找到了类模板。类似地，编译器查找 `numeric`，然后查找 `rational`。

编译器构造了 `a` 并将该名称添加到局部作用域。

编译器查找 `std`，然后查找 `cout`，它找到了，因为 `cout` 是在 `<iostream>` 头文件中声明的。接下来，编译器查找非限定名称 `a`，它在局部作用域中找到了。但随后它必须查找 `abs`。

编译器首先在局部作用域中搜索，然后在全局作用域中搜索。using 指令告诉编译器也要搜索命名空间 `std`。这穷尽了常规查找的可能性，因此编译器必须转向参数依赖查找。

编译器收集其要搜索的作用域集合。它首先将 `data` 添加到要搜索的命名空间中。因为 `point` 是一个模板，编译器还会搜索模板实例化所在的命名空间，即全局命名空间。它已经在那里搜索过了，但这没关系。一旦集合构建完成，编译器就在 `data` 命名空间中搜索并找到了 `abs`。

为了用模板参数 `numeric::rational<int>` 实例化模板 `abs`，编译器必须查找 `operator*`。它在局部作用域、`data` 命名空间、`std` 命名空间或全局命名空间中找不到声明。通过参数依赖查找，它在声明了 `rational` 的 `numeric` 命名空间中找到了 `operator*`。它对 `operator+` 执行了相同的查找。

为了找到 `sqrt`，编译器再次使用参数依赖查找。上次我们讨论 `rational` 类时，它缺少 `sqrt` 函数，因此清单 68-4 提供了一个粗略的实现。它将 `rational` 转换为 `double`，调用 `sqrt`，然后再转换回 `rational`。编译器在命名空间 `std` 中找到了 `sqrt`。

最后，编译器必须再次对 `operator<<` 应用参数依赖查找。当编译器编译 `point` 中的 `operator<<` 时，它还不知道 `rational` 的 `operator<<`，但在模板实例化之前它不需要知道。正如你所见，如果你遵循简单的指导原则，编写利用参数依赖查找的代码是直截了当的。下一个探索将更深入地研究解析重载函数和运算符的规则。同样，你会发现一些复杂的规则，但通过遵循一些基本指导原则，这些规则可以变得简单。



