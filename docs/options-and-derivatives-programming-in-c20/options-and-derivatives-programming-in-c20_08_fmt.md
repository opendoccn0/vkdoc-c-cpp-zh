# 8. 函数式编程技术

函数式编程是一种实现策略，它侧重于将函数直接用作一等对象。这意味着在函数式程序中，你可以创建、存储和调用函数，并像使用系统中的另一个变量一样使用它们。函数式代码还简化了编程决策，因为它避免了改变状态和可变数据。这种函数式操作方式允许程序更紧密地表达系统的期望行为，并且特别适用于某些应用领域。

函数式编程在数学软件的开发和大数据集的处理中尤其有用，例如在期权和衍生品的分析中就是如此。它也可以成功地用于多线程系统的开发，因为它有助于维护无锁代码。

虽然在之前的 C++ 版本中也可以进行函数式编程实践，但随着新语言标准（从 C++11 到 C++20）的采用，特别是 `lambda` 函数的引入，这些技术最近得到了极大的改进。借助 `lambda` 函数，程序员现在可以就地创建临时函数，并在调用其他函数时将它们作为参数传递。这些特性使得将函数式编程技术应用于 C++ 应用程序变得更加容易。

在本章中，你将学习如何使用函数式编程策略来解决交易期权和衍生品算法中出现的典型问题。本章将探讨以下主题：
*   `函数对象`：函数对象允许通过使用函数调用运算符，以与函数相同的语法来调用类的实例。
*   `函数模板`：STL 通过使用函数模板来支持函数式编程。借助它们，程序员可以将函数作为参数传递，以及组合函数。
*   `Lambda 函数`：随着 C++11 的引入，创建了一种新的语法来表示未命名函数，也称为 `lambda 函数`。你将看到如何在 C++ 中使用 `lambda`，并了解它们如何简化函数式代码的创建和维护。
*   `用于期权处理的函数式技术`：在本章中，你将看到如何有效使用这些函数式编程技术来解决期权和衍生品分析中出现的一些问题的示例。

## 函数式编程概念

函数式编程源于数学算法的分析，其中函数是主要的抽象。此类函数通常用于基于数字的数学属性计算结果。函数可用于表达数学算法，也可用作在多个领域创建复杂算法的有效抽象。

特别是，函数式编程使用函数作为构建块来创建计算问题的解决方案。使用这种编程技术，你可以调用函数，并对它们执行操作，包括组合、部分应用、柯里化和过滤等。你将在本章后面看到这些操作的示例。

以下是在 C++ 中使用函数式编程的一些优点：
*   可以从几个简单的基函数组合函数以实现复杂行为。当函数被视为一等对象，而不是语言的孤立元素时，函数组合可以更容易地完成。
*   函数式编程不依赖于存储在对象内部的复杂状态。函数通常是透明的，它们依赖于每次函数调用时传递的参数。相比之下，对象是复杂的，并且存储了许多可能难以验证和理解的上下文。使用函数式编程技术有利于创建状态更少的更简单的代码，因为状态需要在每次函数调用时传递。
*   当函数是一等对象时，可以轻松执行诸如`记忆化`之类的操作。通过`记忆化`，可以缓存函数调用的值，以便下次可以立即返回结果。这是可行的，因为函数不存储任何可变状态。
*   不需要复杂的对象层次结构。与面向对象编程不同，函数式技术不基于层次结构，因此不需要了解类的内部关系。函数彼此独立，可以按任何顺序应用。

在接下来的几节中，你将看到这些函数式概念通过不同技术应用于 C++ 的示例。首先，你将看到如何为此目的使用函数对象。然后，你将看到如何使用外部库，例如 `boost::lambda`。最后，你将看到如何使用 C++ `lambda` 函数实现函数式编程技术。

## 函数对象

在 C++ 中使用函数式编程的第一步是采用灵活的函数表示方式。实现这一目标最常用的技术之一就是使用函数对象。函数对象（也称为`仿函数`）是一种 C++ 概念，它允许程序员创建行为类似于函数的类实例。这一概念得以实现的关键在于重载函数调用运算符（在 C++ 中用一对匹配的圆括号表示）。

函数调用运算符可以在每个需要模拟函数调用的类中定义为成员函数。当使用函数调用语法时，编译器会自动调用该运算符。请参考以下示例了解其工作原理。`OptionComparison` 类定义了用于比较两个金融期权合约（此处使用 `SimpleOption` 类定义）的函数对象实例，具体定义如下：

```
// 一个简单的期权表示
class SimpleOption {
public:
// 其他定义在此处
int daysToExpiration() const { return m_daysToExpiration; }
private:
int m_daysToExpiration;
};
```

代码的第一部分声明了一个包含期权合约数据的类。在此示例中，`SimpleOption` 仅包含到期天数。在实际应用中，该类会包含期权属性的完整表示。

```
class OptionComparison {
public:
OptionComparison(bool directionLess);
OptionComparison(const OptionComparison &p);
~OptionComparison();
OptionComparison &operator=(const OptionComparison &p);
bool operator()(const SimpleOption &o1, const SimpleOption &o2);
private:
bool m_directionLess;
};
```

`OptionComparison` 类是此示例的核心，因为它声明了一种可用作比较函数的数据类型。

就本文而言，`OptionComparison` 最重要的部分是通过 `operator()` 声明了一个用于处理函数调用语法的成员函数。在此示例中，传递给函数调用运算符的参数是两个需要比较的 `SimpleOption` 类型对象。以下代码展示了 `OptionComparison` 类的实现细节：

```
OptionComparison::OptionComparison(bool directionLess)
: m_directionLess(directionLess)
{
}
OptionComparison::OptionComparison(const OptionComparison &p)
: m_directionLess(p.m_directionLess)
{
}
OptionComparison::~OptionComparison()
{
}
OptionComparison &OptionComparison::operator=(
const OptionComparison &p)
{
if (this != &p)
{
m_directionLess = p.m_directionLess;
}
return *this;
}
bool OptionComparison::operator()(const SimpleOption &o1,
const SimpleOption &o2)
{
bool result = false;
// 检查 opt1 和 opt2 的组件。
// 实际应用中可能更复杂。
if (m_directionLess)
{
result = o1.daysToExpiration() < o2.daysToExpiration();
}
else
{
result = o1.daysToExpiration() > o2.daysToExpiration();
}
return result;
}
```

实现的第一部分包含 C++ 所需的几个标准成员函数。接下来的实现部分包含 `operator()`，展示了此类如何处理比较功能。在这个简单案例中，该类通过检查 `m_directionLess` 标志来决定是否使用*小于*测试。否则，函数将使用*大于*测试并返回结果。

以下函数展示了如何使用 `OptionComparison`：

```
void test_compare()
{
OptionComparison comparison(true);
SimpleOption a, b;
// ...
// 在此处初始化期权 a 和 b...
if (comparison(a, b))
{
std::cout << " a 小于 b " << std::endl;
}
else
{
std::cout << " b 小于 a " << std::endl;
}
}
```

`test_compare()` 的第一行创建了一个新的比较器对象实例。然后，代码创建了两个 `SimpleOption` 对象并根据需要对其进行初始化。接着，通过 `operator()` 将 `comparison` 对象当作函数来调用。

此处展示的策略可以通过创建适当版本的 `operator()` 来模拟具有不同签名的函数。此外，单个类可以根据其预期被调用的方式，决定实现多个版本的 `operator()`。

## STL 中的函数谓词

正如你在上一节所学到的，通过定义（或重载）函数调用运算符，对象可以在 C++ 中用于模拟函数。这种灵活的机制可以用来创建行为类似函数但封装了复杂属性的代码，这是任何对象都能做到的。

基于函数对象的使用，你可以构建一种不同风格的编程。为了便于创建这种风格的函数式代码，STL 的作者提供了一组基本的函数模板和类，它们能自动化许多常见任务。其中一些模板函数列于表 8-1 中。

# STL 提供的函数模板列表

## 表 8-1

| 函数模板 | 描述 |
| --- | --- |
| `equal_to` | 比较两个参数并判断它们是否相等。 |
| `Greater` | 比较给定的两个参数，如果第一个参数大于第二个，则返回 `true`。 |
| `greater_equal` | 比较给定的两个参数，如果第一个参数大于或等于第二个，则返回 `true`。 |
| `Less` | 比较给定的两个参数，如果第一个参数小于第二个，则返回 `true`。 |
| `less_equal` | 比较给定的两个参数，如果第一个参数小于或等于第二个，则返回 `true`。 |
| `logical_and` | 接收两个布尔参数，如果两个参数都求值为 `true`，则返回 `true`。 |
| `logical_or` | 接收两个布尔参数，如果至少有一个参数求值为 `true`，则返回 `true`。 |
| `logical_not` | 接收一个布尔参数，如果该参数求值为 `false`，则返回 `true`。 |
| `Plus` | 一个函数模板，接收两个数值参数并返回它们的和。 |
| `Minus` | 一个函数模板，接收两个数值参数并返回第一个减去第二个的结果。 |
| `Negate` | 一个函数模板，接收单个数值参数并返回该值的相反数。 |
| `Divides` | 一个函数模板，接收两个数值参数并返回第一个参数除以第二个参数的结果。 |
| `Bind` | 接收一个函数或函数对象作为参数，并将该函数的参数绑定到常量值或变量占位符上。 |

STL 中包含的函数对象的目标是提供一组基本操作，用于创建新的函数对象。请注意，通过组合给定的对象，可以创建复杂的函数来编码依赖于应用程序的逻辑。你可以自由组合这些函数模板，以表示所需功能的方式定义更大的表达式。

**注意**

请注意使用函数对象与普通 C++ 操作之间的区别。使用诸如 `*` 和 `+` 等运算符指定的 C++ 计算不能作为参数传递给其他函数，因为它们会立即就地执行。而函数对象则形成可以传递给其他函数的表达式。此外，将这些函数对象组合在一起的过程是由编译器执行的。这种创建复杂表达式并将其传递给其他函数对象和模板的能力，使得这些 STL 模板对于函数式编程的目的非常有用。

考虑以下在 C++ 中使用这些函数模板的示例。第一个示例展示了如何使用这些函数模板来创建一个排序谓词。

```cpp
#include
void test_operator()
{
    using namespace std;
    vector numbers = { 3, 4, 2, 1, 6 };
    sort(numbers.begin(), numbers.end(), greater() );
}
```

在这里，你首先创建一个整数值序列并将其存储在变量 `numbers` 中。在这种情况下，代码利用了 C++11 的初始化语法，该语法允许不指定序列类型，而结果则存储在 `std::vector` 中。

下一步是在数字序列上调用 `std::sort`。正如你之前所见，`std::sort` 的最后一个参数是一个比较函数。在这里，你可以传递一个在 `functional.h` 中声明的函数对象，从而无需定义单独的函数。

另一个简单的应用是将两个序列转换为第三个序列。例如，可以使用 `plus` 函数来添加两个列表中的元素：

```cpp
void test_transform()
{
    using namespace std;
    auto list1 = { 3, 4, 2, 1, 6 };
    auto list2 = { 4, 1, 5, 3, 2 };
    vector result(list1.size());
    transform(list1.begin(), list1.end(),
    list2.begin(), result.begin(), plus() );
    // 在此处使用转换后的列表...
    copy(result.begin(), result.end(),
    ostream_iterator(cout, ", "));
    // 输出 7, 5, 7, 4, 8,
}
```

这个示例向你展示了如何获取两个列表并对其各自的元素执行算术运算。此处的运算是 `plus` 函数模板，它将两个值相加并返回和。第一步是创建两个序列。你可以使用 `auto` 关键字来简化这些序列的声明；它们将被表示为整数向量。如代码的下一行所示，还需要一个 `result` 向量。

下一步是使用 `std::transform` 函数执行从两个源序列到目标序列的转换。转换的每一步都使用 `std::plus` 函数。然后，使用 `std::copy` 模板函数将此过程的结果发送到标准输出。

你可以修改此示例，以执行 `functional` 头文件中可用的任何算术或逻辑运算，包括加法、减法、乘法和除法。通过组合这些函数，可以执行更复杂的操作。

**注意**

通常，当你希望对元素列表执行常见操作时，`transform` 函数模板非常有用。通过使用 `transform`，你可以减少代码中显式 `for` 循环的数量，从而使生成的程序更易于理解。

## 绑定函数

在上一节中，你了解到标准库通过函数式编程机制提供了几种常见操作。借助这些模板，你可以编写对数据列表进行转换的代码，而无需编写显式循环或使用其他命令式编程技术。

然而，仅使用像 `subtract` 和 `divide` 这样的基本操作并不足以创建复杂的应用逻辑。利用函数式编程技术，你还可以做另一件事：为给定函数绑定参数值，从而得到一个经过修改的新函数。

例如，考虑 `functional` 头文件中提供的 `std::plus<T>` 函数。它可用于将两个数相加，并可通过 `transform` 函数模板应用于不同容器的成员。对该函数的一个简单修改是，将一个常数作为第一个参数，这样得到的函数实际上每次被应用时都会加上一个常数值。函数式编程允许在函数应用于所需数据之前，以这种方式对其进行修改。

STL 中的解决方案是通过 `std::bind` 函数提供的。使用 `std::bind`，你可以将一个特定值绑定到给定模板函数的某个参数上。通过这种方式，你可以创建出与参数新组合数量一样多的不同函数。

要使用 `std::bind`，你需要确定要修改的函数，并指定一个或多个将绑定到函数参数的值。在这些绑定的参数中，你还可以引用函数调用时由函数使用者提供的参数。这些参数被称为 *占位符参数*，并命名为特殊变量 `_1`、`_2`、`_3`，以此类推。

考虑以下 `std::bind` 函数的示例：

```cpp
void use_bind()
{
    using namespace std;
    using namespace std::placeholders;
    auto list1 = { 3, 4, 2, 1, 6 };
    vector result(list1.size());
    //  将列表中的每个元素加 3
    transform(list1.begin(), list1.end(),
    result.begin(), bind(plus(), _1, 3));
    copy(result.begin(), result.end(),
    ostream_iterator(cout, ", "));
    // 输出 6, 7, 5, 4, 9,
}
```

在这个示例中，目标是使用 `std::plus` 函数的一个修改版本，使得列表中的每个元素都加上值 `3`，从而生成一个包含结果的新向量。该示例与你之前看到的代码片段类似，但这里的 `bind` 模板修改了 `plus` 函数。

示例的前两行导入了 `std` 和 `std::placeholders` 命名空间。`std::placeholders` 命名空间允许你编写占位符变量 `_1` 或 `_2` 的名称。然后，创建了原始列表并分配了一个结果向量。

`transform` 函数执行所需的更改，而 `bind` 用于创建应用于 `list1` 向量每个元素的操作。如前一示例所示，`std::plus` 有两个参数。这些参数需要按顺序指定。这由 `std::bind` 的第二和第三个参数指示。第一个参数应该是第一个参数的占位符 `_1`。第二个参数绑定到一个常数。

`std::bind` 模板可用于更复杂的情况。例如，它可用于查找现有类的成员函数。以下示例展示了如何使用 `bind` 为 `SimpleOption` 类创建一个成员函数的变体：

# C++20 中的 Lambda 函数

## SimpleOption 示例

```cpp
class SimpleOption {
public:
// 其他定义在此处
double getInTheMoneyProbability(int numDays, double currentUnderlyingPrice) const;
};
auto computeInTheMoneyProblExample(
const std::vector &options) -> std::vector
{
using namespace std;
using namespace std::placeholders;
double currentPrice = 100.0;
vector probabilities(options.size());
auto inTheMoneyCalc = bind(
&SimpleOption::getInTheMoneyProbability, _1, 2, currentPrice);
transform(options.begin(), options.end(),
probabilities.begin(), inTheMoneyCalc);
return probabilities;
}
```

这假设 `SimpleOption` 包含一个成员函数，该函数根据到期前的天数和当前标的资产价格，计算特定期权处于价内状态的概率。此外，目标是创建一个函数，该函数接收一个期权向量，并针对到期前两天这一特定情况返回相关的概率。在前面的代码片段中，该函数被命名为 `getInTheMoneyProblExample`。

要使用 STL 函数式算法实现这一点，你需要找到一种方法将所需条件表达为函数对象，并将结果对象传递给 `std::transform`。这可以借助 `std::bind` 来完成。其思路是使用 `std::bind` 来绑定第一个参数的值，在本例中即数字 `2`。然后，占位符 `_1` 表示传递给结果函数的参数将用作 `getInTheMoneyProbability` 的第二个参数。绑定后的函数随后被保存到一个名为 `inTheMoneyCalc` 的变量中，并作为参数传递给应用于 `options` 向量的 `transform` 函数。

## Lambda 函数

正如你在前几节中所见，类、模板和对象可用于表示函数及其他函数对象。不幸的是，使用类进行函数式编程需要你在当前使用位置之外单独定义一个函数，这使得过程比实际需要的更复杂。诸如 `std::plus` 和 `std::multiplies` 之类的函数模板有助于简化这一过程，但仍不如编写普通 C++ 代码那样简单。

其他语言，如 Lisp 和 Python，通过引入无名函数（也称为 *lambda*）的概念简化了这项任务。这些无名函数可以作为参数传递给其他函数和对象，并且可以自由组合成更复杂的函数。这样一来，与那些只能将函数创建为静态实体的语言相比，函数式编程技术变得更容易实现和测试。

自 C++11 以来（并在 C++20 中得到改进）的重大变化之一，就是将 lambda 函数作为语法元素引入。随着 lambda 函数的加入，现在可以创建无名函数，这些函数可以保存为变量或作为参数传递给其他函数。正如你将在接下来的几个示例中看到的，这大大简化了在 C++ 程序中应用函数式技术的任务。

C++ lambda 是一段可以保存和/或作为参数传递给其他函数的 C++ 代码。借助 lambda，编译器拥有足够的信息来理解该函数将在稍后执行，可能是在一个依赖于当前函数的环境中。

lambda 函数的语法以一对中括号开头，后跟参数和一个代码块。示例如下：

```cpp
void use_lambda()
{
auto fun = [](double x, double y) { return x + y; };
double res = fun(4, 5);
std::cout << " result is "  << res << std::endl;
}
```

这里，lambda 函数由 `[]` 引入，后跟 `double` 类型的参数。该函数简单地将两个给定参数相加。编译器可以推断出这个 lambda 函数的返回类型。然而，你也可以使用 `->` 语法将返回类型声明为代码的一部分：

```cpp
auto fun = [](double x, double y) -> double { return x + y; };
```

Lambda 函数还可以引用在 lambda 函数代码块之外声明的变量。这使得它们比标准函数方便得多，因为标准函数独立于周围的变量。这个过程被称为 *lambda 捕获*，它允许 lambda 函数即使在当前函数返回后，也能访问存储在局部变量中的数据。

有两种类型的 lambda 捕获：

*   **按值捕获 Lambda:** 允许 lambda 函数使用在 lambda 声明时可访问的变量中存储的值。即使原始变量不再存在，该值也可以被使用。这通过在引入 lambda 函数的中括号内添加变量名来表示。

*   **按引用捕获 Lambda:** 这允许 lambda 函数修改变量本身，而不仅仅是使用其值。这种捕获类型通过在所需变量名前加上 `&` 运算符来表示。

以下是两种 lambda 捕获情况的示例：

```cpp
void use_lambda2()
{
int offset = 5;
auto fun1 =  offset
{ return x + y + offset; };
auto fun2 = &offset
{ return x + y + offset; };
double res = fun1(4, 5);
std::cout << " result is "  << res << std::endl;
offset = 10;
std::cout << " result of fun1 is "  << fun1(4, 5) << std::endl;
std::cout << " result of fun2 is "  << fun2(4, 5) << std::endl;
}
```

名为 `fun1` 的函数是通过捕获 `offset` 变量创建的。这种捕获仅是按值捕获，因此它将始终反映该变量的原始值，在本例中为数字 5。第二个 lambda 函数 `fun2` 通过引用捕获变量 `offset`。这意味着每次调用 `fun2` 时，它都会使用对 `offset` 更新后值的引用。当变量 `offset` 从 5 变为 10 时，这将改变 `fun2` 产生的结果，但不会改变 `fun1` 应用的结果，如下面的输出所示：

```cpp
result is 14
result of fun1 is 14
result of fun2 is 19
```

Lambda 函数也可以作为参数传递给其他函数。当这种情况发生时，编译器会创建一个 `std::function<>` 类型的模板对象，该对象存储 lambda 函数使用的所有信息。你可以创建接收 lambda 的新函数，并在代码中自由使用它们。在函数调用期间，编译器会自动将 lambda 转换为一个对象。考虑以下示例：

```cpp
void use_function(std::function f)
{
auto res = f(2,3);
std::cout << " the function returns the value "
<< res << std::endl;
}
```

这个函数只是接收一个 `std::function` 对象，并在将其应用于值 2 和 3 时显示其结果。这段代码的重要部分是注意到 `std::function` 定义了给定函数的返回类型以及每个参数的类型。你可以通过以下两个示例 lambda 函数（它们被传递给 `use_function`）来了解编译器如何使用这些信息：

```cpp
void test_use_function()
{
auto f1 = [] (int a, int b) { return a + b; };
auto f2 = [] (int a, int b) { return a * b; };
use_function(f1);
use_function(f2);
}
```

当被调用时，`test_use_function` 将按预期产生以下结果：

```cpp
the function returns the value 5
the function returns the value 6
```

## 完整代码

本章的完整代码实现在 `Functional.hpp` 和 `Functional.cpp` 文件中。这里展示的函数式技术仅依赖于主要的 STL 头文件。

```
# Functional.hpp

```cpp
#ifndef Functional_hpp
#define Functional_hpp

class SimpleOption {
public:
    // 其他定义在此处
    int daysToExpiration() const { return m_daysToExpiration; }
    double getInTheMoneyProbability(int numDays, double currentUnderlyingPrice) const;

private:
    int m_daysToExpiration;
};

class OptionComparison {
public:
    OptionComparison(bool directionLess);
    OptionComparison(const OptionComparison &p);
    ~OptionComparison();
    OptionComparison &operator=(const OptionComparison &p);
    bool operator()(const SimpleOption &o1, const SimpleOption &o2);

private:
    bool m_directionLess;
};

#endif /* Functional_hpp */
```

# Functional.cpp

```cpp
#include "Functional.hpp"
#include <iostream>
#include <algorithm>
#include <functional>    // 用于函数式 STL 代码

// 类 SimpleOption

double SimpleOption::getInTheMoneyProbability(int numDays, double currentUnderlyingPrice) const
{
    return 0; // 此处为实现代码
}

//  类 OptionComparison

OptionComparison::OptionComparison(bool directionLess)
: m_directionLess(directionLess)
{
}

OptionComparison::OptionComparison(const OptionComparison &p)
: m_directionLess(p.m_directionLess)
{
}

OptionComparison::~OptionComparison()
{
}

OptionComparison &OptionComparison::operator=(const OptionComparison &p)
{
    if (this != &p)
    {
        m_directionLess = p.m_directionLess;
    }
    return *this;
}

bool OptionComparison::operator()(const SimpleOption &o1, const SimpleOption &o2)
{
    bool result = false;
    // 检查 opt1 和 opt2 的组件。在实际应用中，这可能更复杂。
    if (m_directionLess)
    {
        result = o1.daysToExpiration() < o2.daysToExpiration();
    }
    return result;
}

void test_compare()
{
    OptionComparison comparison(true);
    SimpleOption a, b;
    // ...
    if (comparison(a, b))
    {
        std::cout << " a 的到期日比 b 早" << std::endl;
    }
}

// ... 其他代码 ...

void test_functional()
{
    using namespace std;
    vector<int> numbers = { 3, 4, 2, 1, 6 };
    sort(numbers.begin(), numbers.end(), greater<int>() );
}

void test_transform()
{
    using namespace std;
    auto list1 = { 3, 4, 2, 1, 6 };
    auto list2 = { 4, 1, 5, 3, 2 };
    vector<int> result(list1.size());
    transform(list1.begin(), list1.end(), list2.begin(), result.begin(), plus<int>() );
    // 在此处使用转换后的列表...
    copy(result.begin(), result.end(), std::ostream_iterator<int>(cout, ", "));
    // 输出 7, 5, 7, 4, 8,
}

void use_bind()
{
    using namespace std;
    using namespace std::placeholders;
    auto list1 = { 3, 4, 2, 1, 6 };
    vector<int> result(list1.size());
    //  为列表中的每个元素加 3
    transform(list1.begin(), list1.end(), result.begin(),  bind(plus<int>(), _1, 3));
    copy(result.begin(), result.end(), std::ostream_iterator<int>(cout, ", "));
    // 输出 6, 7, 5, 4, 9,
}

auto computeInTheMoneyProblExample(const std::vector<SimpleOption> &options) -> std::vector<double>
{
    using namespace std;
    using namespace std::placeholders;
    double currentPrice = 100.0;
    vector<double> probabilities(options.size());
    auto inTheMoneyCalc = bind(&SimpleOption::getInTheMoneyProbability, _1, 2, currentPrice);
    transform(options.begin(), options.end(), probabilities.begin(), inTheMoneyCalc);
    return probabilities;
}

void use_lambda()
{
    auto fun = [](double x, double y) -> double { return x + y; };
    double res = fun(4, 5);
    std::cout << " 该 lambda 函数返回值为 "  << res << std::endl;
}

// ... 其他代码 ...

void use_function(std::function<double(double, double)> f)
{
    auto res = f(2,3);
    std::cout << " 该函数返回值为 "  << res << std::endl;
}

void test_use_function()
{
    auto f1 = [] (int a, int b) { return a + b; };
    auto f2 = [] (int a, int b) { return a * b; };
    use_function(f1);
    use_function(f2);
}

// 测试应用的主入口点

int main()
{
    test_use_function();
    return 0;
}
```

你可以使用任何符合标准的编译器（例如 gcc，它适用于所有主流平台）来编译此代码。以下命令行可用于编译名为 `Functional` 的应用程序：

```
g++ -std=gnu++11 -o Functional Functional.cpp
```

## 结论

使用模板是将代码组织成适用于不同数据类型的通用函数的好方法。然而，只有当你开始组合这些函数时，你才能真正体会到函数式编程风格的好处。STL 和其他库中的函数式工具允许程序员将函数视为一等对象。

在本章中，你学习了一些可供想要探索 C++ 函数式编程的程序员使用的技术。其中一些技术包括使用函数对象，这些对象通过实现函数调用运算符来模拟原生函数。STL 提供了几个支持使用函数对象的模板函数。

你还了解了如何创建和使用 lambda 函数，这是 C++11 中引入的一种新的语法元素。借助 lambda 函数，程序员可以创建未命名函数，这些函数可以作为变量保存或作为参数传递给其他函数。更有趣的是，此类 lambda 函数可以引用其创建环境中存在的变量。通过这种方式，lambda 函数减少了仅为模拟函数调用而创建额外类的需求。

本章结束了本书对衍生品编程中使用的 C++ 编程技术的概述。在下一章中，你将开始学习可用于定价和分析期权及其他衍生品的数学工具。特别是，你将学习线性规划方法及其 C++ 实现。
```