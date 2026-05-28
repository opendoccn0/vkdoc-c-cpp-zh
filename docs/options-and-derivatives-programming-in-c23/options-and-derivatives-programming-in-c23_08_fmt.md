# 8. 函数式编程技术

函数式编程是一种实现策略，其重点在于将函数直接作为一等对象使用。这意味着在函数式程序中，你可以创建、存储和调用函数，并像使用系统中的其他变量一样使用它们。函数式代码还简化了编程决策，因为它避免了改变状态并减少了可变数据。这种函数式操作方式使程序能够更贴切地表达系统的预期行为，并且特别适用于某些应用领域。

函数式编程在数学软件的开发以及大型数据集的处理中尤其有用，例如在期权和衍生品的分析中。它也可以成功地用于多线程系统的开发，因为它有助于维护无锁代码。

虽然在 C++ 的早期版本中也可以进行函数式编程实践，但随着新语言标准（从 C++11 到 C++23）的采用，特别是 lambda 函数的引入，这些技术最近得到了极大的改进。借助 lambda 函数，程序员现在可以就地创建临时函数，并在调用其他函数时将其作为参数传递。这些特性使得将函数式编程技术应用于 C++ 应用程序变得更加容易。

在本章中，你将学习如何使用函数式编程策略来解决交易期权和衍生品算法中出现的典型问题。本章将探讨以下主题：

*   函数对象：函数对象允许通过使用函数调用运算符，以与函数相同的语法来调用类的实例。
*   函数模板：STL 通过使用函数模板来支持函数式编程。借助它们，程序员可以将函数作为参数传递，以及组合函数。
*   Lambda 函数：随着 C++11 的引入，创建了一种新的语法来表示未命名函数，也称为 lambda 函数。你将了解如何在 C++ 中使用 lambda，并学习它们如何简化函数式代码的创建和维护。
*   用于期权处理的函数式技术：在本章中，你将看到这些函数式编程技术如何被有效用于解决期权和衍生品分析中出现的一些问题的示例。

## 函数式编程概念

函数式编程源于对数学算法的分析，其中函数是主要的抽象。此类函数通常用于基于数字的数学属性计算结果。函数可用于表达数学算法，也可作为在其他领域创建复杂算法的有效抽象。

特别是，函数式编程使用函数作为构建块来创建计算问题的解决方案。使用这种编程技术，你可以调用函数，并对它们执行多种操作。你将在本章后面看到这些操作的示例。

以下是在 C++ 中使用函数式编程的一些优点：

*   可以从几个简单的基本函数开始，通过组合函数来实现复杂的行为。当函数被视为对象（而非语言的孤立元素）时，组合函数会更容易。
*   函数式编程试图避免共享状态（存储在成员变量中）的对象。函数通常易于推理，因为它们仅依赖于每次函数调用时传递的参数。相比之下，传统对象很复杂，并且存储了大量可能难以验证和理解的上下文。使用函数式编程技术有利于创建状态更少的更简单的代码，因为状态需要在每次函数调用时传递。
*   当函数是一等对象时，诸如记忆化之类的操作可以轻松执行。通过记忆化，可以缓存函数调用的值，以便下次可以立即返回结果。这之所以可行，是因为函数不存储任何可变状态，并且其结果仅取决于传递的参数。
*   不需要复杂的对象层次结构。与面向对象编程不同，函数式技术不基于层次结构，因此不需要了解类的内部关系。函数彼此独立，可以按任何顺序应用。

在接下来的几节中，你将看到这些函数式概念通过不同技术应用于 C++ 的示例。首先，你将了解如何为此目的使用函数对象。然后，你将了解如何使用外部库，例如 `boost::lambda`。最后，你将了解如何使用 C++ lambda 函数实现函数式编程技术。

## 函数对象

在 C++ 中使用函数式编程的第一步是为函数提供灵活的表示形式。实现这一目标最常用的技术之一是使用函数对象。函数对象（也称为仿函数）是一种 C++ 概念，允许程序员创建行为类似于函数的类实例。这一概念得以实现的关键在于重载函数调用运算符（在 C++ 中用一对匹配的圆括号表示）。

函数调用运算符可以在每个需要模拟函数调用的类中定义为成员函数。当使用函数调用语法时，编译器会自动调用该运算符。请参考以下示例了解其工作原理。`OptionComparison` 类定义了用于比较两个金融期权合约（此处使用 `SimpleOption` 类定义）的函数对象实例，具体定义如下：

```cpp
// 一个简单的期权表示
class SimpleOption {
public:
// 其他定义在此处
int daysToExpiration() const { return m_daysToExpiration; }
private:
int m_daysToExpiration;
};
```

代码的第一部分声明了一个包含期权合约数据的类。在此示例中，`SimpleOption` 仅包含到期天数。在实际应用中，该类将包含期权属性的完整表示。

```cpp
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

`OptionComparison` 类是此示例的核心，因为它声明了一个可用作比较函数的数据类型。

就本文而言，`OptionComparison` 最重要的部分是通过 `operator()` 声明了一个用于处理函数调用语法的成员函数。在此示例中，传递给函数调用运算符的参数是两个需要比较的 `SimpleOption` 类型对象。以下代码展示了 `OptionComparison` 类的实现细节：

```cpp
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

实现的第一部分包含 C++ 所需的几个标准成员函数。实现的下一部分包含 `operator()`，展示了此类如何处理比较功能。在这个简单案例中，该类通过 `m_directionLess` 标志来决定是否应使用*小于*测试。否则，函数将使用*大于*测试并返回结果。

以下函数展示了如何使用 `OptionComparison`：

```cpp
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

`test_compare` 的第一行创建了一个比较器对象的新实例。然后，代码创建了两个 `SimpleOption` 对象并根据需要对其进行初始化。接着，通过 `operator()` 将 `comparison` 对象当作函数来调用。

此处展示的策略可用于通过创建适当版本的 `operator()` 来模拟具有不同签名的函数。此外，单个类可以根据其预期被调用的方式，决定实现多个版本的 `operator()`。

## STL 中的函数谓词

正如你在上一节所学到的，通过定义（或重载）函数调用运算符，对象可以在 C++ 中用于模拟函数。这种灵活的机制可以用来创建行为类似函数但封装了复杂属性的代码，这是任何对象都能做到的。

基于函数对象的使用，你可以构建一种不同风格的编程。为了便于创建这种风格的函数式代码，STL 的作者提供了一组基本的函数模板和类，它们能自动化许多常见任务。其中一些模板函数列在表 8-1 中。

表 8-1 STL 提供的函数模板列表

| 函数模板 | 描述 |
| --- | --- |
| `equal_to` | 比较两个参数并判断它们是否相等。 |
| `greater` | 比较给定的两个参数，如果第一个参数大于第二个，则返回 true。 |
| `greater_equal` | 比较给定的两个参数，如果第一个参数大于或等于第二个，则返回 true。 |
| `less` | 比较给定的两个参数，如果第一个参数小于第二个，则返回 true。 |
| `less_equal` | 比较给定的两个参数，如果第一个参数小于或等于第二个，则返回 true。 |
| `logical_and` | 接收两个布尔参数，如果两个参数都求值为 true，则返回 true。 |
| `logical_or` | 接收两个布尔参数，如果至少有一个参数求值为 true，则返回 true。 |
| `logical_not` | 接收一个布尔参数，如果该参数求值为 false，则返回 true。 |
| `plus` | 一个函数模板，接收两个数值参数并返回它们的和。 |
| `minus` | 一个函数模板，接收两个数值参数并返回第一个减去第二个的结果。 |
| `negate` | 一个函数模板，接收单个数值参数并返回该值的相反数。 |
| `divides` | 一个函数模板，接收两个数值参数并返回第一个参数除以第二个参数的结果。 |
| `bind` | 接收一个函数或函数对象作为参数，并将该函数的参数绑定到常量值或变量占位符上。 |

STL 中包含的函数对象的目标是提供一组基本操作，用于创建新的函数对象。请注意，通过组合给定的对象，可以创建复杂的函数来编码特定于应用程序的逻辑。你可以自由组合这些函数模板，以表示所需功能的方式定义更大的表达式。

**注意**：请注意使用函数对象与普通 C++ 操作之间的区别。使用诸如 `*` 和 `+` 等运算符指定的 C++ 计算不能作为参数传递给其他函数，因为它们会立即就地执行。另一方面，函数对象形成的表达式可以传递给其他函数。此外，将这些函数对象组合在一起的过程是由编译器执行的。这种创建复杂表达式并将其传递给其他函数对象和模板的能力，使得这些 STL 模板对于函数式编程的目的非常有用。

考虑以下在 C++ 中使用这些函数模板的示例。第一个示例展示了如何使用这些函数模板来创建一个排序谓词。

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <functional>

void test_operator()
{
    using namespace std;
    vector<int> numbers = { 3, 4, 2, 1, 6 };
    sort(numbers.begin(), numbers.end(), greater<int>() );
}
```

在这里，你首先创建一个整数值序列并将其存储在变量 `numbers` 中。在这种情况下，代码利用了 C++11 的初始化语法，该语法允许不指定序列类型，而结果则存储在 `std::vector` 中。

下一步是在数字序列上调用 `std::sort`。正如你之前所见，`std::sort` 的最后一个参数是一个比较函数。在这里，你可以传递一个在 `<functional>` 中声明的函数对象，从而无需定义单独的函数。

另一个简单的应用是将两个序列转换为第三个序列。例如，可以使用 `plus` 函数来添加两个列表中的元素：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <functional>
#include <iterator>

void test_transform()
{
    using namespace std;
    auto list1 = { 3, 4, 2, 1, 6 };
    auto list2 = { 4, 1, 5, 3, 2 };
    vector<int> result(list1.size());
    transform(list1.begin(), list1.end(),
              list2.begin(), result.begin(), plus<int>() );
    // 在此处使用转换后的列表...
    copy(result.begin(), result.end(),
         ostream_iterator<int>(cout, ", "));
    // 输出 7, 5, 7, 4, 8,
}
```

这个示例向你展示了如何获取两个列表并对其各自的元素执行算术运算。此处的运算是 `plus` 函数模板，它将两个值相加并返回和。第一步是创建两个序列。你可以使用 `auto` 关键字来简化这些序列的声明；它们将被表示为整数向量。如代码的下一行所声明，还需要一个 `result` 向量。

下一步是使用 `std::transform` 函数执行从两个源序列到目标序列的转换。转换的每一步都使用 `std::plus` 函数。然后，此过程的结果使用 `std::copy` 模板函数发送到标准输出。

你可以修改此示例，以执行 `<functional>` 头文件中可用的任何算术或逻辑运算，包括加、减、乘、除。通过组合这些函数，可以执行更复杂的操作。

**注意**：通常，当你希望对元素列表执行一个通用操作时，`transform` 函数模板非常有用。通过使用 `transform`，你可以减少代码中显式 `for` 循环的数量，从而使最终的程序更易于理解。

## 绑定函数

在上一节中，你了解到标准库通过函数式编程机制提供了几种常见操作。借助这些模板，你可以编写对数据列表的转换，而无需编写显式循环或使用其他命令式编程技术。

然而，仅使用诸如 `subtract` 和 `divide` 这样的基本操作并不足以创建复杂的应用逻辑。利用函数式编程技术，你还可以为给定函数绑定参数值，从而获得一个经过修改的新函数。

例如，考虑 `<functional>` 头文件中提供的 `std::plus<T>` 函数。它可用于将两个数相加，并可通过 `transform` 函数模板应用于不同容器的元素。对该函数的一个简单修改是，将第一个参数固定为一个常量，这样生成的函数实际上每次应用时都会加上一个常量值。函数式编程允许在函数应用于所需数据之前，以这种方式对其进行修改。

STL 中的解决方案是通过 `std::bind` 函数提供的。使用 `std::bind`，你可以将特定值绑定到给定模板函数的某个参数上。通过这种方式，你可以根据参数的新组合创建出任意多个不同的函数。

要使用 `std::bind`，你需要确定要修改的函数，并指定一个或多个将绑定到函数参数的值。在这些绑定的参数中，你还可以引用函数调用时由用户提供的参数。这些参数被称为`占位符参数`，并命名为特殊变量 `_1`、`_2`、`_3` 等。

请考虑以下 `std::bind` 函数的示例：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <functional>
#include <iterator>

void use_bind()
{
    using namespace std;
    using namespace std::placeholders;
    auto list1 = { 3, 4, 2, 1, 6 };
    vector<int> result(list1.size());
    //  将列表中的每个元素加 3
    transform(list1.begin(), list1.end(),
              result.begin(), bind(plus<int>(), _1, 3));
    copy(result.begin(), result.end(),
         ostream_iterator<int>(cout, ", "));
    // 输出 6, 7, 5, 4, 9,
}
```

在此示例中，目标是使用修改后的 `std::plus` 函数，将列表中的每个元素与值 `3` 相加，从而生成一个包含结果的新向量。该示例与你之前看到的代码片段类似，但这里的 `bind` 模板修改了 `plus` 函数。

示例的前两行导入了 `std` 和 `std::placeholders` 命名空间。`std::placeholders` 命名空间允许你编写占位符变量 `_1` 或 `_2` 的名称。然后，创建原始列表，并分配一个结果向量。

`transform` 函数执行所需的更改，而 `bind` 用于创建应用于 `list1` 向量中每个元素的操作。如前一示例所示，`std::plus` 有两个参数。这些参数需要按顺序指定。这通过 `std::bind` 的第二和第三个参数来指示。第一个参数应是第一个参数的占位符。第二个参数则绑定到一个常量数字。

`std::bind` 模板可用于更复杂的情况。例如，它可用于查找现有类的成员函数。以下示例展示了如何使用 `bind` 为 `SimpleOption` 类创建一个成员函数的变体：

# C++ 函数式编程：Lambda 表达式与示例

```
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

这假设 `SimpleOption` 类包含一个成员函数，该函数根据到期前的天数和当前标的资产价格，计算特定期权处于价内状态的概率。此外，目标是创建一个函数，该函数接收一个期权向量，并针对到期前两天这一特定情况返回相关的概率。在前面的代码片段中，该函数被命名为 `getInTheMoneyProblExample`。

为了使用 STL 函数式算法实现这一点，你需要找到一种方法将所需条件表达为函数对象，并将生成的对象传递给 `std::transform`。这可以借助 `std::bind` 来完成。其思路是使用 `std::bind` 来绑定第一个参数的值，在本例中即数字 `2`。然后，占位符 `_1` 表示传递给结果函数的参数将用作 `getInTheMoneyProbability` 的第二个参数。绑定后的函数随后保存到名为 `inTheMoneyCalc` 的变量中，并作为参数传递给应用于 `options` 向量的 `transform` 函数。

## C++23 中的 Lambda 函数

正如你在前几节中所见，类、模板和对象可用于表示函数及其他函数对象。不幸的是，使用类进行函数式编程需要你在当前使用位置之外单独定义一个函数，这使得过程比实际需要的更复杂。对于每一个函数参数，你可能都需要定义一个单独的类来实现所需的接口，从而使代码更难阅读。诸如 `std::plus` 和 `std::multiplies` 之类的函数模板有助于简化这一过程，但仍不如编写普通 C++ 代码那样简单。

其他语言，如 Lisp 和 Python，通过引入无名函数（也称为 *lambda*）的概念简化了这项任务。这些无名函数可以作为参数传递给其他函数和对象，并且可以自由组合成更复杂的函数。这样一来，与那些只能将函数创建为静态实体的语言相比，函数式编程技术的实现和测试就变得容易得多。

自 C++11 以来（并在 C++23 中得到改进）的重大变化之一，就是引入了 lambda 函数作为语法元素。随着 lambda 函数的加入，现在可以创建无名函数，这些函数可以保存为变量或作为参数传递给其他函数。这大大简化了在 C++ 程序中应用函数式技术的任务，你将在接下来的几个示例中看到这一点。

### Lambda 函数的基本概念

C++ lambda 是一段 C++ 代码，它可以赋值给一个变量，或作为参数传递给其他函数。使用 lambda，编译器拥有足够的信息来理解给定的 C++ 代码将在稍后运行，但运行环境包含当前函数传递和创建的变量。

lambda 函数的语法以一对中括号开始，后跟参数和一个代码块。示例如下：

```
void use_lambda()
{
auto fun = [](double x, double y) { return x + y; };
double res = fun(4, 5);
std::cout << " result is "  << res << std::endl;
}
```

这里，lambda 函数由 `[]` 引入，后跟 `double` 类型的参数。该函数简单地相加两个给定的参数。编译器可以推断出这个 lambda 函数的返回类型。然而，你也可以使用 `->` 语法将返回类型声明为代码的一部分：

```
auto fun = [](double x, double y) -> double { return x + y; };
```

### Lambda 捕获

Lambda 函数还可以引用在 lambda 函数代码块之外声明的变量。这使得它们比独立于周围变量的标准函数方便得多。lambda 函数使用的这个过程称为 *lambda 捕获*，它允许 lambda 函数访问封闭函数局部变量中存储的数据，即使当前函数已经返回。

有两种类型的 lambda 捕获：

*   **按值捕获：** 允许 lambda 函数使用在 lambda 声明时刻可访问的变量中存储的值。即使原始变量不再存在，该值也可以被使用。这通过在引入 lambda 函数的中括号内添加变量名来表示。
*   **按引用捕获：** 允许 lambda 函数修改变量本身，而不仅仅是使用其值。这种捕获类型通过在所需变量名前加上 `&` 运算符来表示。

以下是两种 lambda 捕获情况的示例：

```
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

名为 `fun1` 的函数是通过捕获 `offset` 变量创建的。这种捕获仅是按值捕获，因此它将始终反映该变量的原始值，在本例中为数字 5。第二个 lambda 函数 `fun2` 通过引用捕获变量 `offset`。这意味着每次调用 `fun2` 时，它都会使用对 `offset` 更新后值的引用。当变量 `offset` 从 5 变为 10 时，这将改变 `fun2` 产生的结果，但不会改变 `fun1` 应用的结果，如下输出所示：

```
result is 14
result of fun1 is 14
result of fun2 is 19
```

### Lambda 函数作为参数

Lambda 函数也可以作为参数传递给其他函数。当这种情况发生时，编译器会创建一个 `std::function<>` 类型的模板对象，该对象存储 lambda 函数使用的所有信息。你可以创建接收 lambda 的新函数，并在代码中自由使用它们。编译器会在函数调用期间自动将 lambda 转换为对象。考虑以下示例：

```
void use_function(std::function f)
{
auto res = f(2,3);
std::cout << " the function returns the value "
<< res << std::endl;
}
```

这个函数只是接收一个 `std::function` 对象，并在将其应用于值 2 和 3 时显示其结果。这段代码的重要部分是注意到 `std::function` 定义了给定函数的返回类型以及每个参数的类型。你可以通过以下两个示例 lambda 函数看到编译器如何使用这些信息，它们被传递给 `use_function`，如下所示：

```
void test_use_function()
{
auto f1 = [] (int a, int b) { return a + b; };
auto f2 = [] (int a, int b) { return a * b; };
use_function(f1);
use_function(f2);
}
```

当被调用时，`test_use_function` 将按预期产生以下结果：

```
the function returns the value 5
the function returns the value 6
```

## 完整代码

本章的完整代码实现在 `Functional.hpp` 和 `Functional.cpp` 文件中。这里展示的函数式技术仅依赖于主要的 STL 头文件。

# Functional.hpp 与 Functional.cpp 示例

```
//
//  Functional.hpp
#ifndef Functional_hpp
#define Functional_hpp
class SimpleOption {
public:
// 其他定义在此处
int daysToExpiration() const { return m_daysToExpiration; }
double getInTheMoneyProbability(int numDays, double currentUnderlyingPrice) const ;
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
//
//  Functional.cpp
#include "Functional.hpp"
#include 
#include 
#include    // 用于函数式 STL 代码
//
// 类 SimpleOption
//
double SimpleOption::getInTheMoneyProbability(int numDays, double currentUnderlyingPrice) const
{
return 0; // 此处为具体实现
}
//
//  类 OptionComparison
//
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
// 检查 opt1 和 opt2 的组件。实际应用中可能更复杂。
if (m_directionLess)
{
result = o1.daysToExpiration()  o2.daysToExpiration();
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
std::cout  numbers = { 3, 4, 2, 1, 6 };
sort(numbers.begin(), numbers.end(), greater() );
}
void test_transform()
{
using namespace std;
auto list1 = { 3, 4, 2, 1, 6 };
auto list2 = { 4, 1, 5, 3, 2 };
vector result(list1.size());
transform(list1.begin(), list1.end(), list2.begin(), result.begin(), plus() );
// 在此处使用转换后的列表...
copy(result.begin(), result.end(), std::ostream_iterator(cout, ", "));
// 输出 7, 5, 7, 4, 8,
}
void use_bind()
{
using namespace std;
using namespace std::placeholders;
auto list1 = { 3, 4, 2, 1, 6 };
vector result(list1.size());
//  为列表中的每个元素加 3
transform(list1.begin(), list1.end(), result.begin(),  bind(plus(), _1, 3));
copy(result.begin(), result.end(), std::ostream_iterator(cout, ", "));
// 输出 6, 7, 5, 4, 9,
}
auto computeInTheMoneyProblExample(const std::vector &options) -> std::vector
{
using namespace std;
using namespace std::placeholders;
double currentPrice = 100.0;
vector probabilities(options.size());
auto inTheMoneyCalc = bind(&SimpleOption::getInTheMoneyProbability, _1, 2, currentPrice);
transform(options.begin(), options.end(), probabilities.begin(), inTheMoneyCalc);
return probabilities;
}
void use_lambda()
{
auto fun = [](double x, double y) -> double { return x + y; };
double res = fun(4, 5);
std::cout  double
{ return x + y + offset; };
auto fun2 = &offset -> double
{ return x + y + offset; };
double res = fun1(4, 5);
std::cout  f)
{
auto res = f(2,3);
std::cout << " 函数返回值为 "  << res << std::endl;
}
void test_use_function()
{
auto f1 = [] (int a, int b) { return a + b; };
auto f2 = [] (int a, int b) { return a * b; };
use_function(f1);
use_function(f2);
}
//
// 测试应用程序的主入口点
//
int main()
{
test_use_function();
return 0;
}
```

你可以使用任何符合标准的编译器（例如`gcc`，它适用于所有主流平台）来编译此代码。以下命令行可用于编译名为`Functional`的应用程序：

```
g++ -std=gnu++11 -o Functional Functional.cpp
```

## C++23 中 Lambda 函数的变化

C++23 的变化之一是简化了`lambda`语法，减少了简单`lambda`函数声明中所需的括号数量。标准委员会进行此更改的目标是允许无参数的`lambda`函数使用可选的括号。

在 C++23 中，对于没有参数的`lambda`函数，使用空括号变为可选。以前，在某些情况下为了保持一致性需要空括号，例如使用`lambda`模板参数、`constexpr`、`consteval`、`mutable`、`noexcept`说明符、属性、尾置返回类型或`requires`子句时。但根据提议的更改，在这些情况下可以省略空括号。

以下是一个简单示例：

```cpp
// 之前的语法 (C++20)
auto empty_lambda = [](){};
// 新语法 (C++23)
auto empty_lambda = []{};
```

### Lambda 尾置返回类型作用域的变化

目前，在`lambda`函数中使用尾置返回类型时，类型推导会考虑外部作用域的变量，而不是`lambda`的捕获列表。在 C++23 中，提议的更改将修改尾置返回类型的名称查找规则，优先考虑捕获列表中的变量，然后再查找外部作用域。此更改旨在使行为与开发者的意图保持一致，并提供更直观的结果。

```
示例：
// C++20: 尾置返回类型是 my_var (double) 的类型。
double my_var = 50.0;
auto counter = [my_var =0]() mutable -> decltype(my_var) {
return my_var--;
};
```

在此示例中，尾置返回类型是变量`my_var`的类型。在`C++23`之前，`my_var`会在`lambda 函数`外部的作用域中查找，导致返回类型为`double`。

然而，在`C++23`中，规则已更改，将使用捕获列表中的变量`my_var`。在这种情况下，函数的返回类型将是`int`。这是一个更好的结果，因为`my_var`在`lambda 函数`中是用整数值初始化的。

## Lambda 上的属性

在`C++23`中，提议的更改允许将属性直接应用于`lambda 函数`调用运算符。目前，属性放置在`lambda`声明符中，位于参数声明子句之前或之后，影响函数调用运算符的类型。通过此更改，属性可以紧跟在`lambda`或模板参数列表之后声明，从而直接影响函数调用运算符本身。

以下是一个示例：

```
// C++23
auto int_func = [][[nodiscard]]()->int { return 3; };
auto res = int_func(); // 这可以编译，因为结果被使用了
int_func();  // 但这无法编译！
```

## 结论

使用模板是一种将代码组织为可跨不同数据类型工作的通用函数的好方法。然而，只有当你开始组合这些函数时，你才能真正体会到函数式编程风格的好处。`STL`和其他库中的函数式工具允许程序员将函数作为一等对象使用。

在本章中，你学习了一些可供希望在`C++`中探索函数式编程的程序员使用的技术。其中一些技术包括使用函数对象，这些对象通过实现函数调用运算符来模拟原生函数。`STL`提供了多个支持使用函数对象的模板函数。

你还了解了如何创建和使用`lambda 函数`，这是`C++11`中引入的一种新的语法元素。借助`lambda 函数`，程序员可以创建未命名函数，这些函数可以保存为变量或作为参数传递给其他函数。更有趣的是，此类`lambda 函数`可以引用其创建环境中的变量。通过这种方式，`lambda 函数`减少了仅为模拟函数调用而创建额外类的需求。

本章结束了本书关于衍生品编程中使用的`C++`编程技术的概述。在下一章中，你将开始学习可用于定价和分析期权及其他衍生品的数学工具。具体来说，你将学习线性规划方法及其`C++`实现。
```