# 40. 声明与定义

摘要

探索 20 介绍了声明与定义之间的区别。现在是时候提醒你注意它们的区别，并深入探讨类及其成员的声明与定义了。

探索 20 介绍了声明与定义之间的区别。现在是时候提醒你注意它们的区别，并深入探讨类及其成员的声明与定义了。

## 声明 vs. 定义

回顾一下，声明向编译器提供了所需的基本信息，以便你可以在程序中使用某个名称。具体来说，函数声明告诉编译器函数的名称、返回类型、参数类型以及修饰符（例如 `const` 和 `override`）。

定义是一种特殊的声明，它还提供了实体的完整实现细节。例如，函数定义包含函数声明的所有信息，外加函数体。然而，类增加了另一层复杂性，因为你可以独立于类定义本身来声明或定义类的成员。类定义必须声明其所有成员。有时，你也可以在类定义中定义成员函数（这是我迄今为止一直使用的风格），但大多数程序员更倾向于在类内部声明成员函数，并在类定义之外单独定义成员函数。

与任何函数声明一样，成员函数声明包括返回类型（可能带有 `virtual` 说明符）、函数名称、函数参数以及可选的 `const` 或 `override` 修饰符。如果该函数是纯虚函数，则必须在函数声明中包含 `= 0` 标记，并且不定义该函数。

函数定义与任何其他函数定义类似，但有一些例外。定义必须跟在声明之后——也就是说，成员函数的定义必须在声明该成员函数的类定义之后出现在源文件中。在定义中，省略 `virtual` 和 `override` 说明符。函数名称必须以类名开头，后跟作用域运算符（`::`）和函数名，以便编译器知道你正在定义哪个成员函数。编写函数体的方式与在类定义中提供函数定义时相同。清单 40-1 展示了一些示例。

清单 40-1. 成员函数的声明与定义

`class rational`

`{`

`public:`

  `rational();`

  `rational(int num);`

  `rational(int num, int den);`

  `void assign(int num, int den);`

  `int numerator() const;`

  `int denominator() const;`

  `rational& operator=(int num);`

`private:`

  `void reduce();`

  `int numerator_;`

  `int denominator_;`

`};`

`rational::rational()`

`: rational{0}`

`{}`

`rational::rational(int num)`

`: numerator_{num}, denominator_{1}`

`{}`

`rational::rational(int num, int den)`

`: numerator_{num}, denominator_{den}`

`{`

  `reduce();`

`}`

`void rational::assign(int num, int den)`

`{`

  `numerator_ = num;`

  `denominator_ = den;`

  `reduce();`

`}`

`void rational::reduce()`

`{`

  `assert(denominator_ != 0);`

  `if (denominator_ < 0)`

  `{`

    `denominator_ = -denominator_;`

    `numerator_ = -numerator_;`

  `}`

  `int div{gcd(numerator_, denominator_)};`

  `numerator_ = numerator_ / div;`

  `denominator_ = denominator_ / div;`

`}`

`int rational::numerator()`

`const`

`{`

  `return numerator_;`

`}`

`int rational::denominator()`

`const`

`{`

  `return denominator_;`

`}`

`rational& rational::operator=(int num)`

`{`

  `numerator_ = num;`

  `denominator_ = 1;`

  `return *this;`

`}`

由于每个函数名都以类名开头，因此完整的构造函数名是 `rational :: rational`，成员函数名的形式为 `rational :: numerator`、`rational :: operator=` 等。C++ 中完整名称的术语是**限定名称**。

程序员有很多理由在类外部定义成员函数。下一节将介绍函数因定义位置不同而有所区别的一种方式，下一轮探索将详细讨论这一主题。



## 内联函数

在探索 30 中，我介绍了 `inline` 关键字，它是对编译器的一个提示，建议其尝试在函数调用点进行展开，以优化速度而非代码体积。你也可以将 `inline` 用于成员函数。实际上，对于简单的函数，例如那些仅返回数据成员而不做其他操作的函数，将其设为 `inline` 可以提升速度和减小程序体积。

当你在类定义内部定义函数时，编译器会自动添加 `inline` 关键字。如果你将定义与声明分开，仍然可以通过在函数声明或定义中添加 `inline` 关键字来使其成为内联函数。常见的做法是仅在定义处放置 `inline` 关键字，但我建议在两个位置都加上该关键字，以方便人类阅读。

请记住，`inline` 只是一个提示。编译器不必遵循该提示。现代编译器在自行做出这些决策方面正变得越来越出色。

我个人的准则是：在类定义中定义单行函数。较长的函数或阅读起来复杂的函数应放在类定义之外。有些函数太长，不适合放在类定义中，但又足够简短和简单，应该被设为 `inline`。组织性的编码风格通常包含针对 `inline` 函数的指南。例如，大型项目的指令可能会避免使用 `inline` 函数，因为它们会增加软件组件之间的耦合。因此，只有当性能测量表明需要时，才允许在逐个函数的基础上使用 `inline`。

请重写清单 40-1 中的 `rational` 类，明智地使用内联函数。将你的解决方案与我的解决方案（如清单 40-2 所示）进行比较。

**清单 40-2. 带有 `inline` 成员函数的 `rational` 类**

`class rational`

`{`

`public:`

  `rational(int num) : numerator_{num}, denominator_{1} {}`

  `rational(rational const&) = default;`

  `inline rational(int num, int den);`

  `void assign(int num, int den);`

  `int numerator() const                   { return numerator_; }`

  `int denominator() const                 { return denominator_; }`

  `rational& operator=(int num);`

`private:`

  `void reduce();`

  `int numerator_;`

  `int denominator_;`

`};`

`inline rational::rational(int num, int den)`

`: numerator_{num}, denominator_{den}`

`{`

  `reduce();`

`}`

`void rational::assign(int num, int den)`

`{`

  `numerator_ = num;`

  `denominator_ = den;`

  `reduce();`

`}`

`void rational::reduce()`

`{`

  `assert(denominator_ != 0);`

  `if (denominator_ < 0)`

  `{`

    `denominator_ = -denominator_;`

    `numerator_ = -numerator_;`

  `}`

  `int div{gcd(numerator_, denominator_)};`

  `numerator_ = numerator_ / div;`

  `denominator_ = denominator_ / div;`

`}`

`rational& rational::operator=(int num)`

`{`

  `numerator_ = num;`

  `denominator_ = 1;`

  `return *this;`

`}`

不要为决定哪些函数应该设为 `inline` 而苦恼。当有疑问时，不必费心。只有当性能测量显示该函数被频繁调用，且函数调用开销显著时，才将其设为 `inline`。在所有其他方面，我认为这是一个关于美学和清晰度的问题：我发现单行函数放在类定义内部时更容易阅读。

## 变量声明与定义

普通数据成员拥有声明，而非定义。函数和块中的局部变量拥有定义，但没有单独的声明。这可能有点令人困惑，但不必担心，我会将其理清并解释清楚。

一个具名对象的定义会指示编译器预留内存以存储该对象的值，并生成必要的代码来初始化该对象。有些对象实际上是子对象——它们本身并非完整的对象（在 C++ 术语中，完整的对象被称为完整对象）。子对象没有自己的定义；相反，其内存和生命周期由包含它的完整对象决定。这就是为什么数据成员或基类没有自己的定义。相反，具有类类型的对象的定义会为对象的所有数据成员预留内存。因此，类定义包含数据成员的声明，但不包含定义。

你可以定义一个局部于某个块的变量。该定义指定了对象的类型、名称、是否为 `const` 以及初始值（如果有的话）。你不能声明一个局部变量而不定义它，但还有其他类型的声明。

你可以将局部引用声明为局部变量的别名。以与引用参数相同的方式将新名称声明为引用，但使用一个已存在的对象来初始化它。如果该引用是 `const`，你可以使用任何（合适类型的）表达式作为初始化器。对于非 `const` 引用，你必须使用左值（还记得探索 21 中的内容吗？），例如另一个变量。清单 40-3 说明了这些原则。

**清单 40-3. 声明和使用引用**

`#include <iostream>`

`int main()`

`{`

`int answer{42};    // 具名对象的定义，也是一个左值`

`int& ref{answer};  // 名为 ref 的引用的声明`

`ref = 10;          // 改变 answer 的值`

`std::cout << answer << '\n';`

`int const& cent{ref * 10}; // 声明；必须为 const 才能用表达式初始化`

`std::cout << cent << '\n';`

`}`

局部引用不是定义，因为没有分配内存，也没有运行初始化器。相反，引用声明为旧对象创建了一个新名称。局部引用的一个常见用途是为从较长表达式中获取的对象创建一个短名称，另一个用途是保存对表达式的 `const` 引用，以便可以多次使用该结果。清单 40-4 展示了一个简单的程序，它将一系列整数读入一个向量，对数据进行排序，并查找所有等于某个魔法值的元素。它通过调用 `equal_range` 算法来实现这一点，该算法返回一个 `pair`（首次在探索 15 中描述），其中包含界定相等值范围的迭代器。

**清单 40-4. 在数据集中查找 42**

`#include <algorithm>`

`#include <iostream>`

`#include <iterator>`

`#include <utility>`

`#include <vector>`

`int main()`

`{`

`std::vector<int> data{std::istream_iterator<int>(std::cin), std::istream_iterator<int>()};`

`std::sort(data.begin(), data.end());`

`// 查找所有等于 42 的值`

`auto const` `&` `range( std::equal_range(data.begin(), data.end(), 42) );`

`if (range.first != range.second)`

`{`

`// 仅当至少找到一个值时，才打印范围索引。`

`std::cout << "范围起始索引: " << range.first  - data.begin() << '\n';`

`std::cout << "范围结束索引:   " << range.second - data.begin() << '\n';`

`}`

`std::cout << "范围大小:           " << range.second - range.first << '\n';`

`}`

如果你将 `range` 定义为一个局部变量，而不是将其声明为引用，程序也能正常工作，但它会不必要地复制 `equal_range` 返回的结果。在这个程序中，额外的复制无关紧要且难以察觉，但在其他程序中，节省的成本可能会累积起来。

如果从 `range` 的声明中删除 `const` 会发生什么？

*   _____________________________________________________________
*   _____________________________________________________________

`equal_range` 返回的结果是一个右值，而不是左值，因此在初始化对该结果的引用时必须使用 `const`。因为你可以通过非 `const` 引用自由地修改对象，所以只允许左值对象。通常，函数返回的值是右值，而不是左值，因此引用必须是 `const`。



## 静态变量

局部变量是自动变量。这意味着当函数开始执行或进入局部块（复合语句）时，会分配内存并构造对象。当函数返回或控制权退出该块时，对象被销毁，内存被回收。所有自动变量都分配在程序栈上，因此内存分配和释放非常简单，通常由宿主平台的标准函数调用指令处理。

请记住，`main()` 就像一个函数，并遵循许多与其他函数相同的规则。因此，你在 `main()` 中定义的变量看似会持续整个程序的生命周期，但它们实际上是自动变量，分配在栈上，编译器对它们的处理方式与任何其他自动变量相同。

自动变量的行为支持了诸如 RAII（参见探索 39）之类的惯用法，并极大地简化了典型的编程任务。然而，它并不适用于所有编程任务。有时你需要一个变量的生命周期跨越多次函数调用。例如，假设你需要一个函数来为各种对象生成唯一标识号。它从 1 开始一个序列计数器，并在每次发出 ID 时递增计数器。不知何故，该函数必须跟踪计数器的值，即使在它返回之后也是如此。清单 40-5 演示了一种实现方法。

**清单 40-5. 生成唯一标识号**

`int generate_id()`

`{`

`static int counter{0};`

`++counter;`

`return counter;`

`}`

`static` 关键字通知编译器该变量不是自动变量，而是静态变量。程序第一次调用 `generate_id()` 时，变量 `counter` 被初始化。该内存不是自动的，也不分配在程序栈上。相反，所有静态变量都保存在某个独立区域，因此它们直到程序关闭才会消失。当 `generate_id()` 返回时，`counter` 不会被销毁，因此会保留其值。

编写一个程序多次调用 `generate_id()`，以验证它是否正常工作，并且每次调用时都会生成新值。将你的程序与我的程序进行比较，我的程序如清单 40-6 所示。

**清单 40-6. 调用 `generate_id` 演示静态变量**

`#include <iostream>`

`int generate_id()`

`{`

`static int counter{0};`

`++counter;`

`return counter;`

`}`

`int main()`

`{`

`for (int i{0}; i != 10; ++i)`

`std::cout << generate_id() << '\n';`

`}`

你也可以在任何函数外部声明变量。因为它位于所有函数之外，所以不在任何块内部，因此它不能是自动变量，其内存必须是静态的。对于此类变量，你不必使用 `static` 关键字。重写清单 40-6，将 `counter` 声明在 `generate_id` 函数外部。不要使用 `static` 关键字。确认程序仍然能正确运行。清单 40-7 显示了我的解决方案。

**清单 40-7. 在 `generate_id` 函数外部声明 `counter`**

`#include <iostream>`

`int counter;`

`int generate_id()`

`{`

`++counter;`

`return counter;`

`}`

`int main()`

`{`

`for (int i{0}; i != 10; ++i)`

`std::cout << generate_id() << '\n';`

`}`

与自动变量不同，所有没有初始化器的静态变量初始时都填充为零，即使该变量是内置类型也是如此。如果类有自定义构造函数，则会调用默认构造函数来初始化类类型的静态变量。因此，你不必为 `counter` 指定初始化器，但如果愿意，也可以指定。

在 C++ 中使用静态变量的一个难点在于，你几乎无法控制静态变量何时被初始化。该标准提供了两个基本保证：

*   静态对象按照它们在文件中出现的顺序进行初始化。
*   静态对象在 `main()` 或从 `main()` 调用的任何函数中首次使用之前被初始化。

然而，在 `main()` 开始之前，你无法保证静态对象会在你期望的时间被初始化。实际上，这意味着静态对象的构造函数不应引用其他静态对象，因为这些其他对象可能尚未初始化。C++ 中的所有名称都是词法作用域的；一个名称仅在其作用域内可见。在函数内声明的名称的作用域是包含该声明的块（包括 `for`、`if` 和 `while` 语句的语句头）。在任何函数外部声明的名称的作用域则稍微复杂一些。变量或函数的名称是全局的，并且在整个程序中只能用于该单个实体。另一方面，你只能在声明它的源文件中使用它，从声明点开始到文件结束。（下一个探索将更详细地介绍处理多个源文件的内容。）

你在所有函数外部声明的变量的通用术语是**全局变量**。这不是标准的 C++ 术语，但暂时可以这样理解。

如果你全局声明 `counter`，则可以在程序中的任何其他地方引用并修改它，这可能不是你想要的。始终最好尽可能窄地限制每个名称的作用域。通过在 `generate_id` 内部声明 `counter`，你可以确保程序的其他部分不会意外更改其值。换句话说，如果只有一个函数需要访问静态变量，请将变量的定义保留在函数内部。如果多个函数必须共享该变量，则全局定义该变量。



## 静态数据成员

`static` 关键字有多种用途。你可以在类的成员声明前使用它来声明一个静态数据成员。静态数据成员不属于类的任何对象，而是独立于所有对象存在。该类类型（及其派生类型）的所有对象共享该数据成员的唯一实例。静态数据成员的一个常见用途是定义有用的常量。例如：`std::string` 类有一个静态数据成员 `npos`，它大致表示“无位置”。当成员函数无法返回有意义的位置时（例如 `find` 函数找不到它要查找的字符串时），就会返回 `npos`。你也可以像使用全局静态变量那样，使用静态数据成员来存储共享数据。然而，通过将共享变量设为数据成员，你可以利用常规的类访问级别来限制对该数据成员的访问。

定义静态数据成员的方式与定义任何其他全局变量类似，但需要用类名限定成员名称。`static` 关键字仅用于数据成员的声明中，而非其定义中。由于静态数据成员不属于对象，因此不要将它们列在构造函数的初始化列表中。相反，应像初始化普通全局变量那样初始化静态数据成员，但记得要用类名限定成员名称。使用静态数据成员时也需要限定其名称。清单 40-8 展示了一些静态数据成员的简单用法。

**清单 40-8. 声明和定义静态数据成员**

`#include <iostream>`

`class rational {`

`public:`

`rational();`

`rational(int num);`

`rational(int num, int den);`

`int numerator() const { return numerator_; }`

`int denominator() const { return denominator_; }`

`// 一些有用的常量`

`static const rational zero;`

`static const rational one;`

`static const rational pi;`

`private:`

`void reduce(); // 定义见清单 35-4`

`int numerator_;`

`int denominator_;`

`};`

`rational::rational() : rational{0, 1} {}`

`rational::rational(int num) : numerator_{num}, denominator_{1} {}`

`rational::rational(int num, int den)`

`: numerator_{num}, denominator_{den}`

`{`

`reduce();`

`}`

`std::ostream& operator<<(std::ostream& out, rational const& r);`

`const rational rational::zero{};`

`const rational rational::one{1};`

`const rational rational::pi{355, 113};`

`int main()`

`{`

`std::cout << "pi = " << rational::pi << '\n';`

`}`

然而，具有整型的 `static const` 数据成员有点特殊。只有这些数据成员可以在类定义内部（作为数据成员声明的一部分）拥有初始化器。该值并不会将声明变为定义，你仍然需要在类定义外部定义该数据成员。但是，通过在声明中提供一个值，你可以在程序的其他任何需要常量整数的地方，将 `static const` 数据成员用作常量值。

`class string {`

`…`

`static size_type const npos{-1};`

`…`

`};`

与其他集合类型一样，`string` 将 `size_type` 声明为适合表示大小和索引的整数类型。`string` 类的实现必须定义这个数据成员，但无需提供初始值。

`string::size_type const string::npos;`

清单 40-9 展示了一个更复杂的 ID 生成器中静态数据成员的一些示例。该生成器使用一个前缀作为其生成的 ID 的一部分，然后使用一个序列计数器作为每个 ID 的剩余部分。你可以将前缀初始化为一个随机数，以生成即使在同一个程序的多次运行中也能保持唯一的 ID。（此代码并非为了展示高质量的 ID 生成器，而仅用于展示静态数据成员。）为每次运行使用不同的前缀对于生产软件来说没问题，但会极大地复杂化测试。因此，该程序的这个版本使用了固定值 1。注释中显示了预期的代码。

**清单 40-9. 为 ID 生成器使用静态数据成员**

`#include <iostream>`

`class generate_id`

`{`

`public:`

`generate_id() : counter_{0} {}`

`long next();`

`private:`

`short counter_;`

`static short prefix_;`

`static short const max_counter_ = 32767;`

`};`

`// 对于生产代码，将初始前缀切换为随机数。`

`// short generate_id::prefix_(static_cast<short>(std::rand()));`

`short generate_id::prefix_{1};`

`short const generate_id::max_counter_;`

`long generate_id::next()`

`{`

`if (counter_ == max_counter_)`

`counter_ = 0;`

`else`

`++counter_;`

`return static_cast<long>(prefix_) * (max_counter_ + 1) + counter_;`

`}`

`int main()`

`{`

`generate_id gen; // 创建一个 ID 生成器`

`for (int i{0}; i != 10; ++i)`

`std::cout << gen.next() << '\n';`

`}`

## 声明符

正如你已经看到的，你可以在一个声明中定义多个变量，如下所示：

`int x{42}, y{}, z{x+y};`

整个声明包含三个声明符。每个声明符声明一个名称，无论该名称是用于变量、函数还是类型。大多数 C++ 程序员在日常交流中不使用这个术语，但 C++ 专家经常使用。你必须了解官方的 C++ 术语，这样当你需要向专家寻求帮助时，才能理解他们。

了解声明与定义分离的最重要原因是，你可以将一个定义放在一个源文件中，而将声明放在另一个源文件中。下一个探索将展示如何处理多个源文件。

