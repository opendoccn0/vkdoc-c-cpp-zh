# 39. 类与类型

摘要

C++ 的主要设计目标之一是让程序员能够定义外观和行为与内置类型几乎完全相同的自定义类型。类与重载运算符的结合赋予了你这种能力。本次探索将更深入地研究类型系统，以及你的类如何最好地融入 C++ 世界。

C++ 的主要设计目标之一是让程序员能够定义外观和行为与内置类型几乎完全相同的自定义类型。类与重载运算符的结合赋予了你这种能力。本次探索将更深入地研究类型系统，以及你的类如何最好地融入 C++ 世界。



## 类与 typedef 的对比

假设你正在编写一个函数，用于根据以厘米为单位的整数身高和以千克为单位的整数体重来计算身体质量指数（BMI）。编写这样一个函数对你来说毫无困难（你可以从探索 28 和 34 的工作中复制过来）。为了更清晰，你决定为 `height` 和 `weight` 添加 `typedef`，这允许程序员定义变量来存储和操作这些值，从而让人类读者更容易理解。清单 39-1 展示了 `compute_bmi()` 函数及相关 `typedef` 的简单用法。

**清单 39-1. 计算 BMI**

`#include <iostream>`

`typedef int height;`

`typedef int weight;`

`typedef int bmi;`

`bmi compute_bmi(height h, weight w)`

`{`

`return w * 10000 / (h * h);`

`}`

`int main()`

`{`

`std::cout << "Height in centimeters: ";`

`height h{};`

`std::cin >> h;`

`std::cout << "Weight in kilograms: ";`

`weight w{};`

`std::cin >> w;`

`std::cout << "Body-mass index = " << compute_bmi(w, h) << '\n';`

`}`

测试该程序。哪里出了问题？

*   _____________________________________________________________
*   _____________________________________________________________

如果你还没发现，请仔细看一下 `main()` 函数最后一行代码中对 `compute_bmi` 的调用。将参数与函数定义中的形参进行比较。现在你发现问题了吗？

尽管 `height` 和 `weight` 的 `typedef` 提供了额外的清晰度，但我仍然犯了一个基本错误，颠倒了参数的顺序。在这个例子中，错误很容易发现，因为程序很小。而且，程序的输出明显错误，测试很快就暴露了问题。不过，不要过于放松；并非所有错误都如此明显。

这里的问题在于，`typedef` 并没有定义一个新类型，而是为现有类型创建了一个别名。原始类型及其 `typedef` 别名是完全可互换的。因此，`height` 与 `int` 相同，也与 `weight` 相同。由于程序员可能会混淆 `height` 和 `weight`，这些 `typedef` 实际上并没有多大帮助。

更有用的是创建名为 `height` 和 `weight` 的不同类型。作为不同的类型，你将无法混淆它们，并且可以完全控制允许的操作。例如，两个 `weight` 相除应该得到一个普通的、无单位的 `int`。将一个 `height` 与一个 `weight` 相加应该导致编译器报错。清单 39-2 展示了施加这些限制的简单 `height` 和 `weight` 类。

**清单 39-2 为 `height` 和 `weight` 定义类**

`#include <iostream>`

`/// 以厘米为单位的身高`

`class height`

`{`

`public:`

`height(int h) : value_{h} {}`

`int value() const { return value_; }`

`private:`

`int value_;`

`};`

`/// 以千克为单位的体重`

`class weight`

`{`

`public:`

`weight(int w) : value_{w} {}`

`int value() const { return value_; }`

`private:`

`int value_;`

`};`

`/// 身体质量指数`

`class bmi`

`{`

`public:`

`bmi() : value_{0} {}`

`bmi(height h, weight w) : value_{w.value() * 10000 / (h.value()*h.value())} {}`

`int value() const { return value_; }`

`private:`

`int value_;`

`};`

`height operator+(height a, height b)`

`{`

`return height{a.value() + b.value()};`

`}`

`int operator/(height a, height b)`

`{`

`return a.value() / b.value();`

`}`

`std::istream& operator>>(std::istream& in, height& h)`

`{`

`int tmp{};`

`if (in >> tmp)`

`h = tmp;`

`return in;`

`}`

`std::istream& operator>>(std::istream& in, weight& w)`

`{`

`int tmp{};`

`if (in >> tmp)`

`w = tmp;`

`return in;`

`}`

`std::ostream& operator<<(std::ostream& out, bmi i)`

`{`

`out << i.value();`

`return out;`

`}`

`// 类似地实现其他运算符，但只实现那些有意义的。`

`weight operator-(weight a, weight b)`

`{`

`return weight{a.value() - b.value()};`

`}`

`... 加上你想要实现的其他运算符 ...`

`int main()`

`{`

`std::cout << "Height in centimeters: ";`

`height h{0};`

`std::cin >> h;`

`std::cout << "Weight in kilograms: ";`

`weight w{0};`

`std::cin >> w;`

`std::cout << "Body-mass index = " << bmi(h, w) << '\n';`

`}`

新的类可以防止像清单 39-1 中那样的错误，但代价是更多的代码。例如，你必须编写合适的 I/O 运算符。你还必须决定实现哪些算术运算符。并且不要忘记比较运算符。这些函数中的大多数编写起来都很简单，但你不能忽略它们。然而，在许多应用中，通过消除潜在的错误来源，这项工作将带来数倍回报。

我并不是建议你抛弃普通的整数和其他内置类型，并用笨重的包装类来替换它们。事实上，我同意你的看法（别问我是怎么知道你在想什么的），BMI 的例子相当刻意。如果我要编写一个真正用于计算和管理 BMI 的程序，我会使用普通的 `int` 变量，并依靠仔细的编码和校对来预防和检测错误。当包装类（如 `height` 和 `weight`）能增加一些主要价值时，我才会使用它们。在一个身高和体重占据重要地位的大型程序中，会有很多出错的机会。在这种情况下，我会想使用包装类。我还可以向这些类添加一些错误检查，对它们可以表示的值的范围施加约束，或者以其他方式帮助自己完成程序员的工作。尽管如此，最好从简单开始，缓慢而谨慎地增加复杂性。下一节将更详细地解释你必须实现哪些行为，才能创建一个有用且有意义的自定义类。

## 值类型

`height` 和 `weight` 类型是值类型的例子——也就是说，它们的行为类似于普通的值。将它们与 I/O 流类型进行对比，后者的行为非常不同。例如，你不能复制或赋值流；你必须通过引用将它们传递给函数。你也不能比较流或对它们执行算术运算。值类型，按设计，其行为类似于内置类型，如 `int` 和 `float`。值类型的一个重要特性是你可以将它们存储在容器中，例如 `vector` 和 `map`。本节解释了值类型的一般要求。

基本指导原则是确保你的类型行为“像 `int` 一样”。在复制、比较和执行算术运算方面，通过让你的自定义类型尽可能像内置类型那样外观、行为和运作，来避免意外。



### 复制

复制一个 `int` 会生成一个与原始值无法区分的新 `int`。你的自定义类型也应遵循相同的行为。

以 `string` 为例。`string` 有多种可能的实现方式。其中一些使用写时复制来优化频繁的复制和赋值操作。在写时复制实现中，实际的字符串内容与 `string` 对象分开存储。复制 `string` 对象时，并不会复制其内容，直到且除非需要复制时才会进行，这通常发生在字符串内容必须被修改的情况下。字符串的许多使用场景都是只读的，因此写时复制避免了不必要的内容复制，即使 `string` 对象本身被频繁复制。

其他实现则针对小字符串进行优化：使用 `string` 对象本身存储内容，但将大字符串分开存储。复制小字符串很快，但复制大字符串则较慢。大多数程序只使用小字符串。尽管实现方式存在这些差异，当你复制一个 `string`（例如，将 `string` 按值传递给函数）时，副本和原始值是无法区分的，就像 `int` 一样。

通常，自动生成的复制构造函数就能满足你的需求，你无需编写任何代码。尽管如此，你仍需考虑复制行为，并确保编译器自动（也称为隐式）生成的复制构造函数完全符合你的预期。

### 赋值

赋值对象与复制对象类似。赋值后，目标和源必须包含相同的值。赋值与复制的关键区别在于，复制是从一张白纸开始：一个新建的对象。而赋值则始于一个已存在的对象，你可能需要先清理旧值，然后才能赋予新值。像 `height` 这样的简单类型无需清理，但在本书后续内容中，你将学习如何实现更复杂的类型，例如 `string`，它们需要仔细的清理工作。

大多数简单类型使用编译器隐式生成的赋值运算符就能正常工作，你无需自己编写。尽管如此，你必须考虑这种可能性，并确保隐式赋值运算符完全符合你的预期。

### 移动

有时，你并不想进行精确复制。我知道我写过赋值应该进行精确复制，但你可以通过让赋值将值从源移动到目标来打破这条规则。这样做的结果是，源处于未知状态（通常为空），而目标获得源的原始值。

通过调用 `std::move`（声明在 `<utility>` 中）来强制进行移动赋值：

`std::string source{"string"}, target;`

`target = std::move(source);`

赋值之后，`source` 处于一个未知但有效的状态。通常它会是空的，但你编写的代码不能假定它为空。实际上，`source` 的字符串内容被移动到 `target` 中，而无需复制任何字符串内容。移动操作很快，且与容器中存储的数据量无关。

你也可以在初始化器中移动对象，如下所示：

`std::string source{"string"};`

`std::string target{std::move(source)};`

移动操作适用于字符串和大多数容器。请考虑程序清单 39-3 中的程序。

**程序清单 39-3. 复制 vs. 移动**

`#include <iostream>`

`#include <utility>`

`#include <vector>`

`void print(std::vector<int> const& vector)`

`{`

  `std::cout << "{ ";`

  `for (int i : vector)`

    `std::cout << i << ' ';`

  `std::cout << "}\n";`

`}`

`int main()`

`{`

  `std::vector<int> source{1, 2, 3 };`

  `print(source);`

  `std::vector<int> copy{source};`

  `print(copy);`

  `std::vector<int> move{std::move(source)};`

  `print(move);`

  `print(source);`

`}`

预测程序清单 39-3 中程序的输出。

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

当我运行该程序时，得到以下输出：

`{ 1 2 3 }`

`{ 1 2 3 }`

`{ 1 2 3 }`

`{ }`

前三行按预期打印了 `{ 1 2 3 }`。但最后一行很有趣，因为 `source` 被移动到了 `move` 中。当一个向量的内容被移动后，源向量变为空。编写移动构造函数属于高级内容，需要等到本书后续部分再介绍，但你可以通过调用 `std::move()` 来利用标准库中的移动构造函数和移动赋值运算符。



### 比较

我以一种需要有意义比较的方式来定义复制和赋值。如果你无法判断两个对象是否相等，就无法验证你是否正确地复制或赋值了它们。C++ 有几种方法可以检查两个对象是否相同。

*   用于检查等价性的容器和算法也接受一个可选的**自定义谓词**，而不是使用 `<` 运算符。该自定义谓词必须遵守与 `<` 运算符相同的传递性和严格性限制。

*   如果你的值类型可以排序，你应该重载 `<` 运算符。确保该运算符是传递的（如果 `a < b` 且 `b < c`，则 `a < c`）。此外，排序必须是严格的，即 `a < a` 始终为假。

*   第一种也是最明显的方法是使用 `==` 运算符比较对象。值类型应重载此运算符。确保该运算符是传递的——即，如果 `a == b` 且 `b == c`，则 `a == c`。确保该运算符是可交换的，即，如果 `a == b`，则 `b == a`。最后，该运算符应该是自反的：`a == a`。
*   诸如 `find` 之类的标准算法通过两种方法之一比较项目：使用 `operator==` 或使用调用者提供的谓词。有时，你可能希望使用自定义谓词比较对象，例如，一个 `person` 类可能有比较每个数据成员（姓名、地址等）的 `operator==`，但你希望通过仅检查姓氏来搜索 `person` 对象的容器，这可以通过编写自己的比较函数来实现。自定义谓词必须遵守与 `==` 运算符相同的传递性和自反性限制。如果你将谓词与特定算法一起使用，该算法会以特定方式调用谓词，因此你知道参数的顺序。你不必使谓词可交换，并且在某些情况下，你也不希望如此。
*   诸如 `map` 之类的容器会按排序顺序存储其元素。一些标准算法，例如 `binary_search`，要求其输入范围已排序。有序容器和算法使用相同的约定。默认情况下，它们使用 `<` 运算符，但你也可以提供自己的比较谓词。这些容器和算法从不使用 `==` 运算符来确定两个对象是否相同。相反，它们检查等价性——也就是说，如果 `a < b` 为假且 `b < a` 为假，则 `a` 等价于 `b`。

并非所有类型都可以通过小于关系进行比较。如果你的类型无法排序，请不要实现 `<` 运算符，但你也必须明白，你将无法将该类型的对象存储在 `map` 中，也无法使用任何二分查找算法。有时，你可能希望施加一种人为的顺序，仅仅是为了允许这些用途。例如，一个 `color` 类型可能表示诸如 `red`、`green` 或 `yellow` 之类的颜色。尽管 `red` 或 `green` 本身并没有定义哪一个“小于”另一个，但你可能希望定义一个任意顺序，仅仅是为了可以将这些值用作 `map` 中的键。一个直接的建议是编写一个比较函数，该函数使用 `<` 运算符将颜色作为整数进行比较。

另一方面，如果你有一个应该进行比较的值（例如 `rational`），你应该实现 `operator==` 和 `operator<`。然后，你可以基于这两个运算符实现所有其他比较运算符。（有关 `rational` 类如何做到这一点的示例，请参见探索 32。）

（如果你必须将无序对象存储在 `map` 中，你可以使用 `std::unordered_map`，这是 C++ 11 中的一种新类型。它的工作方式与 `std::map` 几乎完全相同，但它将值存储在哈希表中，而不是二叉树中。确保自定义类型可以存储在 `std::unordered_map` 中更为高级，将在很久以后才会涉及。）

实现一个 `color` 类，该类将颜色描述为三个分量：红色、绿色和蓝色，它们是 0 到 255 范围内的整数。定义一个比较函数 `order_color`，以允许将颜色存储为 `map` 键。作为额外任务，设计一个合适的 I/O 格式并重载 I/O 运算符。暂时不要担心错误处理——例如，如果用户尝试将红色设置为 1000，蓝色设置为 2000，绿色设置为 3000 会怎样。你很快就会处理到这个问题。

将你的解决方案与我的解决方案进行比较，我的解决方案在清单 39-4 中给出。

**清单 39-4. `color` 类**

`#include <iomanip>`

`#include <iostream>`

`#include <sstream>`

`class color`

`{`

`public:`

`color() : color{0, 0, 0} {}`

`color(color const&) = default;`

`color(int r, int g, int b) : red_{r}, green_{g}, blue_{b} {}`

`int red() const { return red_; }`

`int green() const { return green_; }`

`int blue() const { return blue_; }`

`/// 因为 red()、green() 和 blue() 应该在 [0,255] 范围内，`

`/// 所以应该可以将它们加到一个长整数中。`

`/// TODO: 处理超出范围的情况`

`long int combined() const { return ((red() * 256L + green()) * 256) + blue(); }`

`private:`

`int red_, green_, blue_;`

`};`

`inline bool operator==(color const& a, color const& b)`

`{`

`return a.combined() == b.combined();`

`}`

`inline bool operator!=(color const& a, color const& b)`

`{`

`return not (a == b);`

`}`

`inline bool order_color(color const& a, color const& b)`

`{`

`return a.combined() < b.combined();`

`}`

`/// 以 HTML 格式写入颜色：#RRGGBB。`

`std::ostream& operator<<(std::ostream& out, color const& c)`

`{`

`std::ostringstream tmp{};`

`// hex 操纵器告诉流以十六进制（基数为 16）写入或读取。`

`tmp << '#' << std::hex << std::setw(6) << std::setfill('0') << c.combined();`

`out << tmp.str();`

`return out;`

`}`

`class ioflags`

`{`

`public:`

`/// 保存来自 @p stream 的格式化标志。`

`ioflags(std::basic_ios<char>& stream) : stream_{stream}, flags_{stream.flags()} {}`

`ioflags(ioflags const&) = delete;`

`/// 恢复格式化标志。`

`∼ioflags() { stream_.flags(flags_); }`

`private:`

`std::basic_ios<char>& stream_;`

`std::ios_base::fmtflags flags_;`

`};`

`std::istream& operator>>(std::istream& in, color& c)`

`{`

`ioflags flags{in};`

`char hash{};`

`if (not (in >> hash))`

`return in;`

`if (hash != '#')`

`{`

`// 格式错误的颜色：没有前导 # 字符`

`in.unget();                 // 将字符返回到输入流`

`in.setstate(in.failbit);    // 设置失败状态`

`return in;`

`}`

`// 读取颜色编号，它是十六进制：RRGGBB。`

`int combined{};`

`in >> std::hex >> std::noskipws;`

`if (not (in >> combined))`

`return in;`

`// 提取 R、G 和 B 字节。`

`int red, green, blue;`

`blue = combined % 256;`

`combined = combined / 256;`

`green = combined % 256;`

`combined = combined / 256;`

`red = combined % 256;`

`// 仅在成功读取所有颜色分量后，才赋值给 c。`

`c = color{red, green, blue};`

`return in;`

`}`

清单 39-3 引入了 `ioflags` 类的一个新技巧。下一节将对此进行解释。



## 资源获取即初始化

一种名为“资源获取即初始化”（RAII）的编程惯用法，充分利用了构造函数、析构函数以及函数返回时对象的自动销毁机制。简而言之，RAII 惯用法意味着构造函数获取资源：它打开文件、连接网络，甚至只是从 I/O 流中复制一些标志。资源获取是对象初始化的一部分。析构函数则释放资源：关闭文件、断开网络连接，或恢复 I/O 流中任何被修改的标志。

要使用 RAII 类，你只需定义该类型的一个对象。仅此而已。编译器会处理其余部分。RAII 类的构造函数会获取其所需的所有参数来获取资源。当外围函数返回时，RAII 对象会被自动销毁，从而释放资源。就是这么简单。

你甚至不必等到函数返回。在复合语句中定义一个 RAII 对象，当该语句执行完毕且控制权离开复合语句时，该对象就会被销毁。

*   清单 39-4 中的 `ioflags` 类就是使用 RAII 的一个例子。它向你展示了一些新内容；我们逐一来看。
*   `std::basic_ios<char>` 类是所有 I/O 流类的基类，例如 `istream` 和 `ostream`。因此，`ioflags` 对输入和输出流的作用相同。
*   `std::ios_base::fmtflags` 类型是所有格式化标志的类型。
*   无参数的 `flags()` 成员函数返回所有当前的格式化标志。
*   带一个参数的 `flags()` 成员函数将所有标志设置为其参数。

使用 `ioflags` 的方法很简单：只需在函数或复合语句中定义一个 `ioflags` 类型的变量，并将一个流对象作为唯一参数传递给构造函数。该函数可以更改流的任何标志。在此例中，输入运算符使用 `std::hex` 操纵符将输入进制（或基数）设置为十六进制。输入基数与格式化标志一起存储。该运算符还会关闭 `skipws` 标志。默认情况下，此标志是启用的，它指示标准输入运算符跳过开头的空白字符。通过关闭此标志，输入运算符不允许在井号（`#`）和颜色值之间存在任何空白字符。

当输入函数返回时，`ioflags` 对象被销毁，其析构函数会恢复原始的格式化标志。如果没有 RAII 的魔力，`operator>>` 函数就必须在所有四个返回点手动恢复标志，这既繁琐又容易出错。

复制一个 `ioflags` 对象是没有意义的。如果你复制它，哪个对象负责恢复标志呢？因此，该类删除了复制构造函数。如果你不小心编写了会复制 `ioflags` 对象的代码，编译器会报错。

RAII 是 C++ 中一种常见的编程惯用法。你对 C++ 了解得越多，就越会欣赏它的简洁与优雅。

如你所见，我们的示例变得越来越复杂，我越来越难将完整的示例塞进单个代码清单中。你的下一个任务是理解如何将代码分离到多个文件中，这会让我的工作以及你的工作都变得容易得多。完成这个新任务的第一步是更仔细地研究声明、定义以及它们之间的区别。

