# 66. 多重继承

**摘要**

与其他一些面向对象语言不同，C++ 允许一个类拥有多个基类。此特性称为多重继承。其他几种语言只允许单个基类，并引入了多种伪继承机制，例如 Java 接口和 Ruby 的混入（mix-in）与模块。C++ 中的多重继承是所有这些其他行为的超集。

与其他一些面向对象语言不同，C++ 允许一个类拥有多个基类。此特性称为多重继承。其他几种语言只允许单个基类，并引入了多种伪继承机制，例如 Java 接口和 Ruby 的混入（mix-in）与模块。C++ 中的多重继承是所有这些其他行为的超集。

## 多个基类

通过在逗号分隔的列表中列出所有基类来声明多个基类。每个基类都有自己的访问说明符，如下所示：

`class derived : public base1, private base2, public base3 {`

`};`

与单继承一样，派生类可以访问其所有基类的所有非私有成员。派生类构造函数按声明顺序初始化所有基类。如果必须向任何基类构造函数传递参数，请在初始化器列表中执行此操作。与数据成员一样，初始化器的顺序无关紧要。只有声明的顺序才重要，如清单 66-1 所示。

**清单 66-1. 演示基类的初始化顺序**

`#include <iostream>`

`#include <ostream>`

`#include <string>`

`class visible {`

`public:`

    `visible(std::string&& msg) : msg_{std::move(msg)} { std::cout << msg_ << '\n'; }`

    `std::string const& msg() const { return msg_; }`

`private:`

    `std::string msg_;`

`};`

`class base1 : public visible {`

`public:`

   `base1(int x) : visible{"base1 constructed"}, value_{x} {}`

   `int value() const { return value_; }`

`private:`

   `int value_;`

`};`

`class base2 : public visible {`

`public:`

   `base2(std::string const& str) : visible{"base2{" + str + "} constructed"} {}`

`};`

`class base3 : public visible {`

`public:`

   `base3() : visible{"base3 constructed"} {}`

   `int value() const { return 42; }`

`};`

`class derived : public base1, public base2, public base3 {`

`public:`

   `derived(int i, std::string const& str) : base3{}, base2{str}, base1{i} {}`

   `int value() const { return base1::value() + base3::value(); }`

   `std::string msg() const`

  `{`

     `return base1::msg() + "\n" + base2::msg() + "\n" + base3::msg();`

  `}`

`};`

`int main()`

`{`

   `derived d{42, "example"};`

`}`

编译该程序时，你的编译器可能会发出警告，指出派生类初始化器列表中基类的顺序与调用初始化器的顺序不匹配。运行程序表明，基类的顺序控制着构造函数的顺序，如下输出所示：

`base1 constructed`

`base2{example} constructed`

`base3 constructed`

图 66-1 展示了清单 66-1 的类层次结构。请注意，`base1`、`base2` 和 `base3` 类各自拥有 `visible` 基类的一份独立副本。现在不必担心，但这一点稍后会出现，所以请注意。

![A978-1-4302-6194-0_66_Fig1_HTML.jpg](img/A978-1-4302-6194-0_66_Fig1_HTML.jpg)

**图 66-1.**

清单 66-1 中类的 UML 图

如果两个或多个基类具有同名的成员，则如果你想访问该特定成员，必须向编译器指明你指的是哪一个。通过在派生类中访问该成员时，用所需的基类名称限定成员名称来实现这一点。请参阅清单 66-1 中派生类的示例。将 `main()` 函数更改为以下内容：

`int main()`

`{`

   `derived d{42, "example"};`

   `std::cout << d.value() << '\n' << d.msg() << '\n';`

`}`

预测新程序的输出。

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

将你的结果与我得到的以下输出进行比较：

`base1 constructed`

`base2{example} constructed`

`base3 constructed`

`84`

`base1 constructed`

`base2{example} constructed`

`base3 constructed`



## 虚基类

有时你并不希望公共基类存在多个副本，而是希望公共基类只有一个实例，并且所有类共享这一个公共实例。要实现基类共享，需要在声明基类时插入 `virtual` 关键字。`virtual` 关键字可以放在访问说明符之前或之后；惯例是将其放在最前面。

注意

C++ 会重载某些关键字，例如 `static`、`virtual` 和 `delete`。虚基类与虚函数没有任何关系，它们只是恰好使用了同一个关键字。

假设将 `visible` 基类改为虚基类，而 `base1`、`base2` 和 `base3` 都继承自它。你能想到可能会出现什么困难吗？

*   _____________________________________________________________

请注意，每个从 `visible` 继承的类都向 `visible` 的构造函数传递了不同的值。如果你想共享 `visible` 的单个实例，就必须选择一个值并坚持使用它。为了强制执行此规则，编译器会忽略虚基类的所有初始化器，除了在最派生类（本例中为 `derived`）中要求的那个。因此，要将 `visible` 改为虚基类，不仅需要修改 `base1`、`base2` 和 `base3` 的声明，还必须修改 `derived`。当 `derived` 初始化 `visible` 时，它初始化的是 `visible` 的唯一共享实例。请尝试一下。修改后的程序应类似于清单 66-2。

清单 66-2. 将 Visible 的继承改为虚继承

`#include <iostream>`

`#include <ostream>`

`#include <string>`

`class visible {`

`public:`

`visible(std::string&& msg) : msg_{std::move(msg)} { std::cout << msg_ << '\n'; }`

`std::string const& msg() const { return msg_; }`

`private:`

`std::string msg_;`

`};`

`class base1 : virtual public visible {`

`public:`

`base1(int x) : visible{"base1 constructed"}, value_{x} {}`

`int value() const { return value_; }`

`private:`

`int value_;`

`};`

`class base2 : virtual public visible {`

`public:`

`base2(std::string const& str) : visible{"base2{" + str + "} constructed"} {}`

`};`

`class base3 : virtual public visible {`

`public:`

`base3() : visible{"base3 constructed"} {}`

`int value() const { return 42; }`

`};`

`class derived : public base1, public base2, public base3 {`

`public:`

`derived(int i, std::string const` `&` `str)`

`: base3{}, base2{str}, base1{i}, visible{"derived"}`

`{}`

`int value() const { return base1::value() + base3::value(); }`

`std::string msg() const`

`{`

`return base1::msg() + "\n" + base2::msg() + "\n" + base3::msg();`

`}`

`};`

`int main()`

`{`

`derived d{42, "example"};`

`std::cout << d.value() << '\n' << d.msg() << '\n';`

`}`

预测清单 66-2 的输出。

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

请注意，`visible` 类现在只被初始化一次，并且是由 `derived` 类来初始化它。因此，每个类的消息都是“derived”。这个例子比较特殊，因为我想说明虚基类的工作原理。大多数虚基类只定义一个默认构造函数。这样，派生类的作者就无需操心向虚基类构造函数传递参数。相反，每个派生类都调用默认构造函数；至于哪个类是最派生类，则无关紧要。

图 66-2 展示了使用虚继承后的新类图。

![A978-1-4302-6194-0_66_Fig2_HTML.jpg](img/A978-1-4302-6194-0_66_Fig2_HTML.jpg)

图 66-2.

使用虚继承的类图



## 类 Java 接口

使用接口进行编程具有一些重要优势。能够将接口与实现分离，使得在不影响其他代码的情况下更改实现变得容易。如果你必须使用接口，在 C++ 中可以轻松做到这一点。

C++ 没有正式的接口概念，但它支持基于接口的编程。在 Java 及类似语言中，接口的本质在于它没有数据成员，且成员函数没有实现。回顾探索 38，这种函数被称为纯虚函数。因此，接口仅仅是一个普通类，其中你不定义任何数据成员，并将所有成员函数声明为纯虚函数。

例如，Java 有 `Hashable` 接口，它定义了 `hash` 和 `equalTo` 函数。清单 66-3 展示了等价的 C++ 类。

**清单 66-3. C++ 中的 `Hashable` 接口**

`class Hashable`

`{`

`public:`

`virtual ∼Hashable();`

`virtual unsigned long hash() const = 0;`

`virtual bool equalTo(Hashable const&) const = 0;`

`};`

任何实现 `Hashable` 接口的类都必须覆盖所有成员函数。例如，`HashableString` 为字符串实现了 `Hashable`，如清单 66-4 所示。

**清单 66-4. `HashableString` 类**

`class HashableString : public Hashable`

`{`

`public:`

`HashableString() : string_{} {}`

`∼HashableString() override;`

`unsigned long hash() const override;`

`bool equalTo(Hashable const&) const override;`

`// 实现 std::string 的完整接口 …`

`private:`

`std::string string_;`

`};`

注意，`HashableString` 并非派生自 `std::string`。相反，它封装了一个字符串，并将所有字符串函数委托给其持有的 `string_` 对象。

你不能从 `std::string` 派生的原因与 `Hashable` 包含虚析构函数的原因相同。回顾探索 38，任何至少有一个虚函数的类都应将其析构函数设为虚函数。让我解释一下原因。

要理解这个问题，请思考如果 `HashableString` 从 `std::string` 派生会发生什么。假设程序的其他地方有一些释放字符串的代码（可能是一个公共字符串池）。这段代码将字符串存储为 `std::string` 指针。如果 `HashableString` 从 `std::string` 派生，这是可以的。但当池对象释放一个字符串时，它会调用 `std::string` 的析构函数。由于此析构函数不是虚函数，`HashableString` 的析构函数永远不会运行，从而导致未定义行为。清单 66-5 说明了这个问题。

**清单 66-5. 从 `std::string` 派生的 `HashableString` 引发的未定义行为**

`#include <iostream>`

`#include <istream>`

`#include <string>`

`#include <unordered_set>`

`#include <utility>`

`class Hashable`

`{`

`public:`

`virtual ∼Hashable() {}`

`virtual unsigned long hash() const = 0;`

`virtual bool equalTo(Hashable const&) const = 0;`

`};`

`class HashableString : public std::string, public Hashable`

`{`

`public:`

`HashableString() : std::string{} {}`

`HashableString(std::string&& str) : std::string{std::move(str)} {}`

`∼HashableString() override {}`

`unsigned long hash() const override {`

`return std::hash<std::string>()(*this);`

`}`

`bool equalTo(Hashable const& s) const override {`

`return dynamic_cast<HashableString const&>(s) == *this;`

`}`

`};`

`class string_pool`

`{`

`public:`

`string_pool() : pool_{} {}`

`∼string_pool() {`

`while (not pool_.empty()) {`

`std::string* ptr{ *pool_.begin() };`

`pool_.erase(pool_.begin());`

`delete ptr;`

`}`

`}`

`std::string* add(std::string&& str) {`

`std::string* ptr = new std::string{std::move(str)};`

`pool_.insert(ptr);`

`return ptr;`

`}`

`private:`

`std::unordered_set<std::string*> pool_;`

`};`

`int main()`

`{`

`string_pool pool{};`

`HashableString str{};`

`while (std::cin >> str)`

`{`

`std::cout << "hash of \"" << str << "\" = " << str.hash() << '\n';`

`pool.add(std::move(str));`

`}`

`}`

类似地，如果一个 `Hashable` 指针池要删除其内容，`std::string` 的析构函数也不会运行。这同样是未定义行为。你至少可以预期会发生内存泄漏，因为为字符串内容分配的内存永远不会被释放。

另一方面，如果 `HashableString` 不从 `std::string` 派生，字符串池如何管理这些可哈希的字符串？简短的回答是：它不能。详细的回答是：用 Java 的思维方式在 C++ 中效果不佳，因为 C++ 为此类问题提供了更好的解决方案：模板。

## 接口 vs. 模板

如你所见，C++ 支持 Java 风格的接口，但这种编程风格可能导致困难。有时，类 Java 接口是正确的 C++ 解决方案。然而，在其他情况下，C++ 提供了更优越的解决方案，例如模板。

与其编写一个 `HashableString` 类，不如编写一个 `hash<>` 类模板，并为任何需要存储在哈希表中的类型特化该模板。主模板提供默认行为；为 `std::string` 类型特化 `hash<>`。通过这种方式，字符串池可以轻松存储 `std::string` 指针并正确销毁字符串对象，而哈希表可以为字符串（以及你需要存储在哈希表中的任何其他内容）计算哈希值。清单 66-6 展示了编写 `hash<>` 类模板及其针对 `std::string` 的特化的一种方法。

**清单 66-6. `hash<>` 类模板**

`template<class T>`

`class hash`

`{`

`public:`

   `std::size_t operator()(T const& x) const`

   `{`

     `return reinterpret_cast<std::size_t>(&x);`

   `}`

`};`

`template<>`

`class hash<std::string>`

`{`

`public:`

   `std::size_t operator()(std::string const& str) const`

   `{`

      `std::size_t h(0);`

      `for (auto c : str)`

         `h = h << 1 | c;`

      `return h;`

   `}`

`};`

现在尝试使用 `hash<>` 类模板重写 `string_pool` 类。将你的解决方案与清单 66-7 进行比较。

**清单 66-7. 使用 `hash<>` 重写 `string_pool`**

`#include <iostream>`

`#include <istream>`

`#include <utility>`

`#include "hash.hpp"        // 清单 66-6`

`#include "string_pool.hpp" // 从清单 66-5 复制`

`int main()`

`{`

   `string_pool pool{};`

   `std::string str{};`

   `hash<std::string> hasher{};`

   `while (std::cin >> str)`

   `{`

      `std::cout << "hash of \"" << str << "\" = " << hasher(str) << '\n';`

      `pool.add(std::move(str));`

   `}`

`}`

使用与清单 66-5 中完全相同的 `string_pool` 类。使用字符串池的程序简单明了，并且具有格式正确且正确的显著优势。（顺便说一句，标准库提供了 `std::hash`，并为其针对 `std::string` 进行了特化。请相信你的库的实现远优于本探索中的玩具实现。）

这种方法提供了 `Hashable` 接口的所有功能，但以一种允许任何类型可哈希且不放弃任何良好定义行为的方式实现。此外，`hash()` 函数不再是虚函数，甚至可以成为内联函数。如果哈希表在关键性能路径上被访问，速度提升可能相当可观。



## 混入（Mix-Ins）

在 Ruby 等语言中，另一种实现多重继承的方法是混入。混入是一种通常没有数据成员的类，尽管在 C++ 中这并非强制要求（某些语言则有此要求）。通常，C++ 混入是一个类模板，它定义了一些成员函数，这些函数会调用模板参数来为这些函数提供输入值。

例如，在探索 59 中，你看到了一种通过 `swap` 成员函数实现赋值的方法。这是一个有用的惯用法，那么为什么不把它封装到一个混入类中，以便轻松复用呢？这个混入类实际上是一个类模板，它接受一个模板参数：派生类。混入类使用模板参数提供的 `swap` 函数来定义赋值运算符。

是不是有点困惑？你不是一个人。这是 C++ 中常见的惯用法，但需要一些时间才能变得熟悉和自然。清单 66-8 有助于阐明这种混入的工作方式。

**清单 66-8. `assignment_mixin` 类模板**

`template<class T>`

`class assignment_mixin {`

`public:`

   `T& operator=(T rhs)`

   `{`

      `rhs.swap(static_cast<T&>(*this));`

      `return static_cast<T&>(*this);`

   `}`

`};`

关键在于，混入类不是交换 `*this`，而是将自身转换为对模板参数 `T` 的引用。通过这种方式，混入类完全不需要了解派生类的任何信息。唯一的要求是，类 `T` 必须是可拷贝的（以便能作为赋值函数的参数），并且拥有一个 `swap` 成员函数。

为了使用 `assignment_mixin` 类，你需要从 `assignment_mixin`（以及你想使用的任何其他混入）派生你的类，并将派生类名作为模板参数。清单 66-9 展示了一个类如何使用混入的示例。

**清单 66-9. 使用 `mix-in` 类模板**

`#include <string>`

`#include <utility>`

`#include "assignment_mixin.hpp" // 清单 66-8`

`class thing: public assignment_mixin<thing> {`

`public:`

   `thing() : value_{} {}`

   `thing(std::string&& s) : value_{std::move(s)} {}`

   `void swap(thing& other) { value_.swap(other.value_); }`

`private:`

   `std::string value_;`

`};`

`int main()`

`{`

   `thing one{};`

   `thing two{"two"};`

   `one = two;`

`}`

这个 C++ 惯用法一开始很难理解，所以让我们来分解一下。首先，考虑 `assignment_mixin` 类模板。像许多其他模板一样，它接受一个模板参数。它定义了一个成员函数，恰好是一个重载的赋值运算符。`assignment_mixin` 本身并没有什么特别之处。

但 `assignment_mixin` 有一个重要特性：即使模板参数是一个不完整类，编译器也能编译该模板。编译器不需要在赋值运算符被使用之前展开它，而在使用时，`T` 必须是完整的。但对于类本身，`T` 可以是不完整的。如果混入类声明了一个 `T` 类型的数据成员，那么当混入被实例化时，编译器会要求 `T` 是完整类型，因为它必须知道混入的大小。

换句话说，即使模板参数是一个不完整类，你也可以将 `assignment_mixin` 用作基类。

当编译器处理一个类定义时，一看到类名，它就会立即将该名称作为不完整类型记录在当前作用域中。因此，当 `assignment_mixin<thing>` 出现在基类列表中时，编译器能够使用不完整类型 `thing` 作为模板参数来实例化基类模板。

当编译器到达类定义的末尾时，`thing` 就变成了一个完整类型。之后，你就能使用赋值运算符了，因为当编译器实例化该模板时，它需要一个完整类型，而它现在有了。

### 受保护访问级别

除了私有和公有访问级别之外，C++ 还提供了受保护访问级别。受保护成员只能被类自身及其派生类访问。对于所有其他潜在用户，受保护成员是禁止访问的，就像私有成员一样。

大多数成员是私有的或公有的。仅当你正在设计一个类层次结构，并且有意让派生类调用某个特定成员函数，但又不希望其他任何人调用它时，才使用受保护成员。

混入类有时会有一个受保护的构造函数。这确保了没有人试图构造该类的独立实例。清单 66-10 展示了带有受保护构造函数的 `assignment_mixin`。

**清单 66-10. 为 `assignment_mixin` 类模板添加受保护构造函数**

`template<class T>`

`class assignment_mixin {`

`public:`

   `T& operator=(T rhs)`

   `{`

      `rhs.swap(static_cast<T&>(*this));`

      `return static_cast<T&>(*this);`

   `}`

`protected:`

  `assignment_mixin() {}`

`};`

多重继承也出现在 C++ 标准库中。你知道用于输入的 `istream` 和用于输出的 `ostream`。标准库还有 `iostream`，因此单个流可以同时执行输入和输出。正如你所料，`iostream` 派生自 `istream` 和 `ostream`。唯一的小问题与多重继承无关：`iostream` 定义在 `<istream>` 头文件中。`<iostream>` 头文件定义了名称 `std::cin`、`std::cout` 等。头文件的命名是历史遗留问题。

下一次探索将通过研究策略和特征，继续你对类型的深入学习。

