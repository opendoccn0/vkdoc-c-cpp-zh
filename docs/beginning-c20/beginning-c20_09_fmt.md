# 10. 函数模板

你可能已经注意到，`Ex8_15` 中的某些重载函数由完全相同的代码组成。唯一的区别是参数列表中出现的类型。仅仅因为必须为不同类型工作，就不得不一遍又一遍地编写相同的代码，这似乎是一种不必要的开销。事实也确实如此。在这种情况下，你可以将代码只编写一次，作为*函数模板*。例如，标准库大量使用此功能，以确保其函数能够与任何类型（包括你自己的自定义类型）最佳地配合工作，而库当然无法预先知道这些类型。本章介绍定义你自己的、适用于任何所需类型的函数模板的基础知识。

在本章中，你将学习

*   如何定义参数化的函数模板，以生成一系列相关的函数
*   函数模板的参数大多数（但并非总是）是类型
*   模板参数通常由编译器推导，以及如何在必要时显式指定它们
*   如果模板提供的泛型函数定义不适用于某些类型，如何特化和重载函数模板
*   为什么返回类型推导与模板结合使用时非常强大
*   简写函数模板语法如何使快速编写基本函数模板变得更加容易

## 函数模板

*函数模板*本身并不是函数的定义；它是用于定义整个函数家族的蓝图或配方。函数模板是一个参数化的函数定义，其中特定的函数实例由一个或多个参数值创建。编译器在必要时使用函数模板生成函数定义。如果永远不需要，则不会从模板生成任何代码。从模板生成的函数定义是模板的一个*实例*或*实例化*。函数模板的参数通常是数据类型，例如，可以为 `int` 类型的参数值生成一个实例，为 `string` 类型的参数值生成另一个实例。但参数不一定是类型。它们也可以是其他东西，例如维度。让我们看一个具体的例子。

在第 8 章中，我们定义了 `larger()` 的各种重载，通常针对不同的参数类型。这使得它成为模板的一个很好的候选者。图 10-1 展示了这些函数的模板。

![../images/326945_6_En_10_Chapter/326945_6_En_10_Fig1_HTML.png](img/326945_6_En_10_Fig1_HTML.png)

图 10-1. 一个简单的函数模板

函数模板以 `template` 关键字开头，以标识其为模板。后面跟着一对尖括号，其中包含一个或多个*模板参数*的列表。在这种情况下，只有一个参数 `T`。`T` 通常用作参数的名称，因为大多数参数是类型，但你可以为参数使用任何你喜欢的名称；诸如 `type`、`MY_TYPE` 或 `Comparable` 之类的名称同样有效。特别是如果有多个参数，建议使用更具描述性的名称。

`typename` 关键字标识 `T` 是一个类型。因此 `T` 被称为*模板类型参数*。你也可以在此处使用关键字 `class`——在此上下文中，关键字 `class` 和 `typename` 是同义词——但我们更喜欢 `typename`，因为类型参数也可以是基本类型，而不仅仅是类类型。

定义的其余部分类似于普通函数，只是参数名称 `T` 散布在各处。编译器通过在定义中将 `T` 替换为特定类型来创建模板的实例。在实例化期间分配给类型参数 `T` 的类型称为*模板类型实参*。

你可以像普通函数定义一样将模板放置在源文件中；你也可以为函数模板指定原型。在这种情况下，原型如下：

```
template <typename T> T larger(T a, T b);  // 函数模板的原型
```

模板的原型或定义必须出现在源文件中任何导致模板实例化的语句之前。

## 创建函数模板的实例

编译器会从任何使用 `larger()` 函数的语句中创建模板的实例。示例如下：

```
std::cout << "Larger of 1.5 and 2.5 is " << larger(1.5, 2.5) << std::endl;
```

你只需像平常一样使用该函数即可。无需为模板参数 `T` 指定值。编译器会根据 `larger()` 函数调用中的实参推导出要替换 `T` 的类型。这种机制称为*模板实参推导*。`larger()` 的实参是 `double` 类型的字面量，因此该调用会促使编译器搜索已存在的、带有 `double` 类型参数的 `larger()` 函数定义。如果未找到，编译器会通过在模板定义中将 `double` 替换 `T`，从模板创建此版本的 `larger()`。

生成的函数定义接受 `double` 类型的实参并返回 `double` 类型的值。将 `double` 代入模板中的 `T` 位置后，模板实例实际上将如下所示：

```
double larger(double a, double b)
{
    return a > b ? a : b;
}
```

编译器确保每个模板实例只生成一次。如果后续的函数调用需要相同的实例，则会调用已存在的实例。你的程序始终只包含每个实例定义的单个副本，即使同一实例在不同的源文件中生成也是如此。现在你已经熟悉了这些概念，让我们来实际测试一个函数模板：

```
// Ex10_01.cpp
// 使用函数模板
import std;
import std.core;
import std.io;
template <typename T> T larger(T a, T b);    // 函数模板原型
int main()
{
    std::cout << "Larger of 1.5 and 2.5 is " << larger(1.5, 2.5) << std::endl;
    std::cout << "Larger of 3.5 and 4.5 is " << larger(3.5, 4.5) << std::endl;
    std::cout << "Larger of 17011983 and 10 is " << larger(17011983, 10) << std::endl;
    std::cout << R"(Larger of "A" and "Z" is ")" << larger<std::string>("A", "Z") << '"' << std::endl;
}

template <typename T>
T larger(T a, T b)
{
    return a > b ? a : b;
}
```

这将产生以下输出：

```
Larger of 1.5 and 2.5 is 2.5
Larger of 3.5 and 4.5 is 4.5
Larger of 17011983 and 10 is 17011983
Larger of "A" and "Z" is "Z"
```

编译器因 `main()` 中的第一条语句而创建了一个接受 `double` 类型实参的 `larger()` 定义。下一条语句将调用同一个实例。第三条语句需要一个接受 `int` 类型实参的 `larger()` 版本，因此会创建一个新的模板实例。最后一条语句导致创建了另一个模板实例，其参数类型为 `std::string`，并返回 `std::string` 类型的值。

## 模板类型参数

模板类型参数的名称可以在模板的函数签名、返回类型和函数体中的任何位置使用。它是类型的占位符，因此可以放在通常放置具体类型的任何上下文中。也就是说，假设 `T` 是一个模板参数名称；那么你可以使用 `T` 来构造派生类型，例如 `T&`、`const T&`、`T*` 和 `T[][3]`。或者，你可以将 `T` 用作类模板的实参，例如在 `std::vector<T>` 中。

作为示例，我们可以重新审视 `Ex10_01` 中的 `larger()` 函数模板。它当前实例化的函数通过值接受其参数。然而，正如 `Ex10_01` 所示，此模板也可以使用类类型（例如 `std::string`）进行实例化。在第 8 章中，你了解到按值传递对象会导致不必要的对象副本，如果可能，应避免这种情况。当然，标准机制是改为通过引用传递参数。因此，我们最好将模板重新定义如下：

```
template <typename T>
const T& larger(const T& a, const T& b)
{
    return a > b ? a : b;
}
```

> **注意**
> 标准库的 `<algorithm>` 模块定义了一个 `std::max()` 函数模板，它与我们最新定义的 `larger()` 完全类似。它接受两个 `const` 引用参数，并返回一个指向两个函数参数中较大者的 `const` 引用。同一模块还定义了 `std::min()` 模板，它当然会实例化用于确定两个值中最小者的函数。

## 显式模板实参

如果你将以下语句添加到 `Ex10_01.cpp` 的 `main()` 中，它将无法编译：

```
std::cout << std::format("Larger of {} and 19.6 is {}\n", small_int,
                          larger(small_int, 19.6));
```

`larger()` 的实参类型不同，而模板中 `larger()` 的参数类型相同。编译器无法创建具有不同参数类型的模板实例。显然，一个实参可以转换为另一个实参的类型，但你必须显式编码；编译器不会自动执行此操作。你可以定义模板以允许 `larger()` 的参数为不同类型，但这会增加复杂性，我们将在本章后面讨论：使用两者中的哪一个作为返回类型？现在，让我们重点关注如何在调用函数时显式指定模板参数的实参。这允许你控制使用哪个版本的函数。编译器不再推导要替换 `T` 的类型；它接受你指定的类型。

你可以通过*显式实例化*模板来解决使用 `larger()` 时不同实参类型的问题：

```
std::cout << std::format("Larger of {} and 19.6 is {}\n", small_int,
                          larger<double>(small_int, 19.6));  // 输出 19.6
```

你将函数模板的显式类型实参放在函数名后的尖括号中。这会生成一个 `T` 为 `double` 类型的实例。使用显式模板实参时，编译器完全相信你知道自己在做什么。它会为第一个实参插入到 `double` 类型的隐式类型转换。即使这可能不是你想要的，它也会提供隐式转换。示例如下：

```
std::cout << std::format("Larger of {} and 19.6 is {}\n", small_int,
                          larger<int>(small_int, 19.6));   // 输出 19
```

你告诉编译器使用 `T` 为 `int` 类型的模板实例。这需要将第二个实参隐式转换为 `int`。此转换的结果是值 `19`，在这种情况下可能不是你真正想要的。大多数编译器会警告此类危险的转换，尽管并非所有编译器都会这样做。

## 函数模板特化

假设你扩展了 `Ex10_01.cpp`，用指针作为参数调用 `larger()`：

```
std::cout << std::format("Larger of {} and {} is {}\n", big_int, small_int,
                          *larger(&big_int, &small_int));  // 输出可能是 10！
```

编译器会以 `int*` 类型作为参数实例化该模板。该实例的原型如下：

```
int* larger(int*, int*);
```

返回值是一个地址，你必须解引用它才能输出值。然而，结果很可能就是 `10`，这很可能并非预期结果。原因在于比较的是作为参数传入的地址，而非这些地址上的值。由于编译器可以自由重新排列局部变量的内存位置，实际结果可能因编译器而异。但鉴于 `small_int` 变量是第二个声明的，其地址更大也并非完全不可想象。

> **注意**
> 如果你的编译器对上述代码片段的输出不是 `10`，可以尝试调换 `big_int` 和 `small_int` 的声明顺序。两个整数值的比较难道不应该与它们的声明顺序无关吗？

原则上，你可以定义一个模板的*特化*来适配指针类型的模板参数（尽管稍后我们会告诉你，这通常不是一个好主意）。对于特定参数值或一组参数值（在模板有多个参数的情况下），模板特化定义了与标准模板不同的行为。模板特化的定义必须位于原始模板的声明或定义之后。如果你先放置特化，程序将无法编译。特化还必须在其首次使用之前出现。

特化的定义以 `template` 关键字开头，但参数被省略，因此关键字后的尖括号为空。`larger()` 针对 `int*` 类型的特化定义如下：

```
template <>
int* larger(int* a, int* b)
{
    return *a > *b ? a : b;
}
```

函数体唯一的改动是解引用参数 `a` 和 `b`，以便比较值而非地址。要在 `Ex10_01.cpp` 中使用此特化，需要将其放置在模板原型之后、`main()` 之前。

不幸的是，函数模板特化有一些微妙的缺点。因此，我们认为它们与 `typedef`、`new`/`new[]` 和 `delete`/`delete[]` 一样，应被列入不推荐使用的语言特性列表：

> **提示**
> 我们建议你*永远不要*使用函数模板特化。要为特定类型定制函数模板，你应该重载该函数模板，可以使用普通函数或另一个函数模板。我们将在下一节讨论这些选项。总的来说，函数重载的行为比函数模板特化更直观。

## 函数模板与重载

你可以通过定义其他同名函数来重载函数模板。这允许你为特定情况定义“覆盖”，而无需诉诸模板特化。编译器总是优先使用更具体的重载，而不是更通用模板的实例。与往常一样，每个重载函数必须具有唯一的签名。

让我们重新审视之前需要重载 `larger()` 函数以接受指针参数的情况。你不应该使用 `larger()` 的模板特化，而应该简单地定义一个重载函数。以下重载函数原型即可实现：

```
int* larger(int* a, int* b); // 重载 larger 模板的函数
```

然后，你应该使用这个函数定义来代替特化定义：

```
int* larger(int* a, int* b)
{
    return *a > *b ? a : b;
}
```

你甚至可以用另一个专门针对指针类型的模板来重载原始模板：

```
template <typename T>
T* larger(T* a, T* b)
{
    return *a > *b ? a : b;
}
```

请注意，这*不是*原始模板的特化，而是第二个独立的模板，它只会在指针类型时被实例化。如果编译器遇到调用 `larger(x,y)`，其中 `x` 和 `y` 是指向相同类型值的指针，它将实例化这第二个函数模板；否则，它仍将实例化我们之前的模板。

当然，也可以用另一个生成完全不同签名函数的模板来重载现有模板。例如，你可以定义一个模板来重载 `Ex10_01.cpp` 中的 `larger()` 模板，以查找 vector 中包含的最大值：

```
template <typename T>
const T* larger(const std::vector<T>& data)
{
    const T* result {};       // 空 vector 的最大值为 nullptr
    for (auto& value : data)
        if (!result || value > *result) result = &value;
    return result;
}
```

参数列表区分了由此模板生成的函数与原始模板的实例。

你可以扩展 `Ex10_01.cpp` 来演示这一点。将前面的模板添加到源文件末尾，并将这些原型添加到开头：

```
template <typename T> T* larger(T*, T*);
template <typename T> const T* larger(const std::vector<T>& data);
```

然后，`main()` 中的代码可以修改如下：

```
int big_int {17011983}, small_int {10};
std::cout << std::format("Larger of {} and {} is {}\n", big_int, small_int,
                          *larger(&big_int, &small_int)) << std::endl;
std::cout << std::format("Larger of {} and {} is {}\n", big_int, small_int,
                          larger<int>(&big_int, &small_int)) << std::endl;
std::vector<double> data {-1.4, 7.3, -100.0, 54.1, 16.3};
std::cout << "The largest value in data is " << *larger(data) << std::endl;
std::vector<std::string> words {"The", "higher", "the", "fewer"};
std::cout << std::format(R"(The largest word in words is "{}")", *larger(words))
          << std::endl;
```

自然，你还需要为 `<vector>` 模块添加 `import` 声明。我们将完整代码放在 `Ex10_02.cpp` 中。该程序会生成两个重载模板的实例。如果你编译并执行它，输出将如下所示：

```
Larger of 17011983 and 10 is 17011983
Larger of 17011983 and 10 is 17011983
The largest value in data is 54.1
The largest word in words is "the"
```

## 带多个参数的函数模板

到目前为止，你使用的函数模板都只有一个模板参数，但模板也可以有多个参数。回顾之前的内容，在表达式 `larger(small_int, 9.6)` 中，编译器无法推导出模板类型实参，因为两个函数实参的类型不同——分别是 `int` 和 `double`。之前我们通过显式指定类型解决了这个问题。但你可能在想，为什么不能简单地创建一个允许函数实参类型不同的 `larger()` 模板呢？那么它可能看起来像这样：

```cpp
template <typename T1, typename T2>
??? larger(const T1& a, const T2& b)
{
    return a > b ? a : b;
}
```

允许每个函数实参使用不同类型是很容易的，而且通常是一个好主意，能让你的模板尽可能通用。然而，在这种情况下，指定返回类型时会遇到麻烦。也就是说，在上面的伪代码中，三个问号处应该放什么？`T1`？`T2`？一般来说两者都不正确，因为两者都可能导致不期望的类型转换。

第一个可行的解决方案是添加一个额外的模板类型实参，以便提供一种控制返回类型的方法。示例如下：

```cpp
template <typename ReturnType, typename T1, typename T2>
ReturnType larger(const T1& a, const T2& b)
{
    return static_cast<ReturnType>(a > b ? a : b);
}
```

我们添加了一个显式转换为 `ReturnType` 的强制转换，以消除关于隐式转换的任何警告。

模板实参推导仅基于函数实参列表中传入的实参进行。根据这些实参，编译器可以轻松推导出 `T1` 和 `T2`，但无法推导出 `ReturnType`。因此，你必须始终自己指定 `ReturnType` 模板实参。不过，你仍然可以让编译器来推导 `T1` 和 `T2`。一般来说，如果你指定的模板实参数量少于模板参数的数量，编译器会推导出其余的参数。因此，以下三行是等价的：

```cpp
std::cout << larger<int>(1.5, 2) << std::endl;
std::cout << larger<int, double, int>(1.5, 2) << std::endl;
std::cout << larger<double, double, int>(1.5, 2) << std::endl;
```

显然，模板定义中参数的顺序在这里很重要。如果你将返回类型作为第二个参数，那么在调用时就必须始终指定两个参数。如果你只指定一个参数，它会被解释为实参类型，而返回类型则未定义。因为我们指定了返回类型为 `int`，所以在所有三种情况下，这些函数调用的结果都是 `2`。编译器会创建一个接受 `double` 和 `int` 类型实参的函数，然后将其结果转换为 `int` 类型的值。

虽然我们确实说明了如何定义多个参数以及这对模板实参推导意味着什么，但你可能已经注意到，我们仍然没有找到一个令人满意的解决方案，能够让我们编写如下代码：

```cpp
std::cout << "Larger of " << small_int << " and 9.6 is "
          << larger(small_int, 9.6) << std::endl;
```

我们将在下一节中一劳永逸地解决这个问题。

## 模板中的返回类型推导

在第 8 章中，你学习了普通函数的 `auto` 返回类型推导。在函数模板的上下文中，返回类型推导可能非常有用。具有一个或多个类型参数的模板函数的返回类型可能取决于用于实例化模板的类型。我们在上一节中已经通过以下示例看到了这一点：

```cpp
template <typename T1, typename T2>
??? larger(const T1& a, const T2& b)
{
    return a > b ? a : b;
}
```

这里没有简单的方法来指定应该返回哪种类型。但有一种简单的方法可以让编译器在实例化模板后为你推导它：

```cpp
template <typename T1, typename T2>
auto larger(const T1& a, const T2& b)
{
    return a > b ? a : b;
}
```

使用这个定义，以下语句将顺利编译，无需显式指定任何类型实参：

```cpp
int small_int {10};
std::cout << "Larger of " << small_int << " and 9.6 is "
          << larger(small_int, 9.6) << std::endl;       // 推导的返回类型: double
std::string a_string {"A"};
std::cout << "Larger of \"" << a_string << "\" and \"Z\" is \""
          << larger(a_string, "Z") << '"' << std::endl; // 推导的返回类型: std::string
```

使用我们在 `Ex10_01` 中最初定义的只有一个类型参数的 `larger()`，这两个实例化都会产生歧义，从而无法编译。一个使用双参数版本的可运行程序可以在 `Ex10_03.cpp` 中找到。

### decltype(auto)

使用 `auto` 作为函数的返回类型意味着这个返回类型总是会推导为一个值类型。因此，当用作函数*模板*的返回类型时，`auto` 有时会无意中引入拷贝。

为了说明这个问题，重新审视 `Ex10_01` 中的 `larger<>()` 模板。现在假设它被实例化为 `T1` 和 `T2` 都等于 `std::vector<int>`。那么编译器会有效地生成以下实例：

```cpp
auto larger(const std::vector<int>& a, const std::vector<int>& b)
{
    return a > b ? a : b;
}
```

在下一步中，编译器推导其返回类型：

```cpp
std::vector<int> larger(const std::vector<int>& a, const std::vector<int>& b)
{
    return a > b ? a : b;
}
```

因为这个模板实例的返回类型是 `auto`，编译器推导出了*值*类型 `std::vector<int>`，而不是更理想的*引用*类型 `const std::vector<int>&`。不幸的是，这意味着 `larger<std::vector<int>>()` 总是会拷贝其输入之一，而输入可能是任意大的向量。因此，当以非泛型方式编写这个函数时，你通常会这样写：

```cpp
const std::vector<int>& larger(const std::vector<int>& a, const std::vector<int>& b)
{
    return a > b ? a : b;
}
```

问题在于，我们也不能在 `larger<>()` 模板中使用 `const auto&` 作为返回类型，因为在 `T1` 和 `T2` 不同（且没有继承关系，参见第 14 章）的情况下，我们会返回一个临时值的地址。也就是说，在 `larger<>()` 中使用 `const auto&` 代替 `auto` 会导致如下实例：

```cpp
const auto& larger(const double& a, const int& b)
{
    return a > b ? a : b;   // 警告: 返回对临时 double 的引用!!!
}
```

这里 `a > b ? a : b` 创建了一个新的 `double` 类型的临时值（即所谓的 `int` 和 `double` 的*公共类型*）。当然，我们之前教过你，不要像这样返回对局部变量或临时变量的引用或指针（参见第 8 章）！

对于这种 `auto` 和 `const auto&` 都不适用的困境，解决方案是更高级的 `decltype(auto)` 占位符类型。当用作函数的返回类型时，这个占位符会求值为 `return` 语句中表达式的确切类型。因此，你可以创建 `larger<>()` 模板的改进版本，如下所示（另请参见 `Ex10_03A`）：

```cpp
template <typename T1, typename T2>
decltype(auto) larger(const T1& a, const T2& b)
{
    return a > b ? a : b;
}
```

对于 `larger<double, int>()`，推导出的返回类型仍然是 `double`，但对于 `larger<std::vector<int>, std::vector<int>>`，推导出的返回类型将是 `const std::vector<int>&`——正如所愿！

请注意，你应该只在模板中使用 `decltype(auto)`。在非泛型代码中，你应该始终显式选择更具体的 `auto` 或 (`const`) `auto&`。

## 模板参数的默认值

你可以为函数模板参数指定默认值。例如，可以在之前介绍的模板原型中指定 `double` 作为默认返回类型，如下所示：

```cpp
// 第一个参数带有默认值的模板
template <typename ReturnType = double, typename T1, typename T2>
ReturnType larger(const T1&, const T2&);
```

如果你不指定任何模板参数值，返回类型将是 `double`。请注意，我们仅以此示例来介绍模板参数的默认值，并非因为这样定义 `larger()` 一定是个好主意。之所以说这不是一个好主意，是因为这个默认值 `double` 并不总是你想要的。例如，下面语句生成的 `larger()` 函数接受 `int` 类型的参数，但返回 `double` 类型的结果：

```cpp
std::cout << larger(123, 543) << std::endl;
```

我们想通过这个示例传达的主要观点是，你可以在模板参数列表的开头为模板参数指定默认值。你会记得，对于函数参数，只能在列表末尾定义默认值。而在为模板参数指定默认值时，你拥有更大的灵活性。在我们的第一个示例中，`ReturnType` 是列表中的第一个参数。但你也可以为列表中间或末尾的参数指定默认值。下面是另一个 `larger()` 模板，用于说明后一种情况：

```cpp
// 默认值引用前面参数的模板
template <typename T, typename ReturnType = T>
ReturnType larger(const T&, const T&);
```

在这个示例中，我们使用 `T` 作为 `ReturnType` 模板参数的默认值。只有在其他参数的默认值中使用的模板参数名称（本例中的 `T`）出现在参数列表更靠前的位置时，才能这样使用。这个示例同样主要是为了说明可能性，而非一定是个好主意。如果 `ReturnType` 的默认值不适合你，并且你必须显式指定另一个类型，那么你也必须指定所有其他参数。尽管如此，通常的做法是在列表末尾为模板参数指定默认值。C++ 标准库广泛使用了这种做法，通常也用于非类型模板参数。接下来将讨论非类型模板参数。

## 非类型模板参数

到目前为止，你看到的所有模板参数都是类型。函数模板也可以有需要非类型实参的*非类型*参数。

你将非类型模板参数与任何类型参数一起包含在参数列表中。假设你需要一个函数对某个值进行范围检查，且范围的界限是预先固定的。那么你可以定义一个模板来处理多种类型：

```cpp
template <typename T, int lower, int upper>
bool is_in_range(const T& value)
{
    return (value >= lower) && (value <= upper);
}
```

这个模板有一个类型参数 `T` 和两个非类型参数 `lower` 和 `upper`，两者都是 `int` 类型。从 C++20 开始，模板参数可以是任何基本类型（`bool`、`float`、`int` 等）、枚举类型、指针类型或引用类型。理论上，类类型也可以用作模板参数的类型，但其限制非常严格。严格到足以让你忽略这种可能性。这里我们只考虑一些带有整数类型参数的基本示例，仅用于展示其工作原理。

显然，编译器无法从 `is_in_range()` 函数模板的使用中推导出所有 `lower` 和 `upper` 模板参数。因此，以下调用将无法编译：

```cpp
double value {100.0};
std::cout << is_in_range(value);       // 无法编译 – 用法错误
```

编译失败是因为 `upper` 和 `lower` 未指定。要使用此模板，你必须显式指定模板参数值。正确的用法如下：

```cpp
std::cout << is_in_range<int, 0, 500>(value);  // 正确 – 检查 0 到 500
```

编译器需要在编译时能够计算所有非类型参数对应的实参。这主要意味着这些模板实参将由字面量或编译时常量组成^(²¹)。在以下示例中，`i` 是一个编译时整数常量，因此 `i` 和 `i * 100` 都可以用作非类型模板实参：

```cpp
const int i = 5;                                      // 正确 - 编译时常量
std::cout << is_in_range<int, i, i * 100>(value);     // 正确 – 检查 5 到 500
```

然而，一旦你省略了 `const`，`i` 就不再是常量，代码将无法编译。所有模板参数，无论是类型还是非类型，都需要在*编译时*求值，即在从模板生成具体函数实例化时。

我们最初的 `is_in_range()` 模板的一个明显缺点是它将 `lower` 和 `upper` 的类型固定为 `int`。如果你想检查非整数边界，这就不太理想了。一种解决方案是改用 `auto` 作为这些非类型模板参数的类型，让编译器在实例化时推导它们的类型。

```cpp
template <typename T, auto lower, auto upper>
bool is_in_range(const T& value)
{
    return (value >= lower) && (value <= upper);
}
```

现在你也可以使用非整数边界了：

```cpp
const double i = 0.5;                                    // 正确 - 编译时常量
std::cout << is_in_range<double, i, i * 10>(value);     // 正确 – 检查 0.5 到 5.0
```

对于这个特定的实例化，`lower` 和 `upper` 都变成了 `double` 类型的常量值。

你也可以使用模板类型参数 `T` 的名称作为（或用于）其他非类型模板参数的类型。以下示例将阐明这一点：

```cpp
template <typename T, T lower, T upper>
bool is_in_range(const T& value)
{
    return (value >= lower) && (value <= upper);
}
```

现在 `lower` 和 `upper` 的类型是 `T` 而不是 `int`，这也为我们的模板提供了一个可能有趣的变体。

在另一个变体中，我们可以将两个非类型模板参数放在模板类型参数的左侧，如下所示：

```cpp
template <auto lower, auto upper, typename T>
bool is_in_range(const T& value)
{
    return (value >= lower) && (value <= upper);
}
```

这样，编译器就能够推导出类型实参：

```cpp
std::cout << is_in_range<0, 500>(value);  // 正确 – 检查 0 到 500
```

不过，现在的一个缺点是，你不能再在 `lower` 和 `upper` 的类型中引用 `T`：你只能引用在非类型参数*左侧*声明的类型参数的名称。

```cpp
template <typename T, T lower, T upper>    // 错误 – T 尚未声明
bool is_in_range(const T& value);
...
```

总而言之，最好的变体似乎是：将类型参数 `T` 放在最后（以便可以推导出该类型），并对 `lower` 和 `upper` 使用 `auto`（以避免硬编码它们的类型）：

```cpp
template <auto lower, auto upper, typename T>
bool is_in_range(const T& value)
{
    return (value >= lower) && (value <= upper);
}
```

话虽如此，对于 `is_in_range()` 的界限，你可能应该使用常规函数参数而不是模板参数。函数参数让你能够灵活地传递在运行时计算的值，而使用模板参数则必须在编译时提供界限。我们使用 `is_in_range()` 模板仅仅是为了探索可能性，并非因为其中任何一个是非类型模板参数的正确使用示例。

不过，请不要误解：虽然相对少见，但非类型模板参数确实有其用途。我们将在下一小节讨论一个具体的用例。

### 固定大小数组参数的函数模板

在第 8 章关于按引用传递数组的章节中，我们定义了以下函数：

```
double average10(const double (&array)[10])  // 只能传递长度为 10 的数组！
{
    double sum {};                             // 在此处累加总和
    for (size_t i {}; i < 10; ++i)
        sum += array[i];                       // 对数组元素求和
    return sum / 10;                           // 返回平均值
}
```

显然，如果能创建一个适用于任意数组大小（而不仅仅是恰好包含十个值的数组）的函数，那将非常棒。带有非类型模板参数的模板可以实现这一点，如下所示。为了更完善，我们还将进一步泛化，使其也适用于任意数值类型的数组，而不仅仅是 `double` 类型的数组：

```
template <typename T, size_t N>
T average(const T (&array)[N])
{
    T sum {};                            // 在此处累加总和
    for (size_t i {}; i < N; ++i)
        sum += array[i];                   // 对数组元素求和
    return sum / N;                      // 返回平均值
}
```

模板参数推导甚至强大到足以从传递给此类模板的参数类型中推导出非类型模板参数 `N`。我们可以通过一个小测试程序来确认这一点：

```
// Ex10_04.cpp
// 为接受固定大小数组的函数定义模板
import <iostream>;
template <typename T, size_t N>
T average(const T (&array)[N]);
int main()
{
    double doubles[2] { 1.0, 2.0 };
    std::cout << average(doubles) << std::endl;

    double moreDoubles[] { 1.0, 2.0, 3.0, 4.0 };
    std::cout << average(moreDoubles) << std::endl;

    // double* pointer = doubles;
    // std::cout << average(pointer) << std::endl;      /* 无法编译 */

    std::cout << average( { 1.0, 2.0, 3.0, 4.0 } ) << std::endl;

    int ints[] = { 1, 2, 3, 4 };
    std::cout << average(ints) << std::endl;
}
```

此示例输出以下内容：

```
1.5
2.5
2.5
```

在 `main()` 内部有五次对 `average()` 的调用，其中一次被注释掉了。第一次是最基本的情况，证明了编译器可以正确推导出在模板实例中需要将 `T` 替换为 `double`，将 `N` 替换为 `2`。第二次调用表明，即使没有在类型中显式指定数组的维度，推导也能正常工作。编译器仍然知道 `moreDoubles` 的大小是 4。第三次调用被注释掉了，因为它无法编译。尽管数组和指针在很大程度上是等价的，但编译器无法从指针推导出数组大小。第四次调用表明，你甚至可以通过直接将花括号括起来的列表作为参数来调用 `average()`。对于第四次调用，编译器不必创建另一个模板实例。它将复用为第二次调用生成的实例。第五次也是最后一次调用说明，如果 `T` 被推导为 `int`，那么结果也将是 `int` 类型——因此结果是整数除法。

虽然，至少在理论上，如果与许多不同大小的数组一起使用，此类模板可能会导致相当多的代码膨胀，但基于此类模板定义函数的重载仍然相对常见。例如，标准库就经常使用这种技术。

### 提示

从 C++20 开始，你可以改用固定大小的 `span` 作为 `Ex10_04` 中 `average()` 的输入（参见第 [9](https://wiki.example.org/326945_6_En_9_Chapter.xhtml) 章）。函数模板原型随后变为如下形式：

```
template <typename T> T average(std::span<T> span);
```

这样做的好处是这些函数也适用于 `std::array<>` 输入。事实上，除非 `N` 确实很重要，否则最好直接使用常规的 `span<>`：

```
template <typename T> T average(std::span<T> span);
```

这样，`average()` 模板就适用于所有顺序输入，无论是固定大小还是可变大小。

## 简写函数模板

引入模板的语法相当冗长。只需看看下面这个用于计算输入平方的简单函数模板：

```
template <typename T>     // <-- 我们真的需要这个吗？
auto sqr(T x) { return x * x; }
```

它需要两个八个字母的关键字 `template` 和 `typename` 来声明一个模板类型参数 `T`。C++20 允许我们更简洁地编写此类模板，如下所示：

```
auto sqr(auto x) { return x * x; }
```

这种语法是你用于请求函数返回类型推导的语法的自然扩展。以前，你只能将 `auto` 关键字用作函数返回类型的占位符，但现在你也可以将其用作函数参数类型的占位符。当然，其他占位符类型如 `auto*`、`auto&` 和 `const auto&` 也是允许的。例如：

```
auto cube(const auto& x) { return x * x * x; }
```

尽管 `sqr()` 和 `cube()` 的定义现在不再使用 `template` 关键字，但它们仍然是函数模板。事实上，在语义上，我们对 `sqr()` 的第二种定义在各个方面都与原始定义完全等价。唯一的区别是新语法更短。因此得名：*简写函数模板*。例如，`sqr()` 是一个函数模板这一事实意味着，在调用它的每个编译单元中，编译器始终需要访问其定义（我们将在下一章进一步讨论这一点）。这也意味着，如果需要，你可以显式实例化它（`sqr<int>(…)`）、特化它（`template <> auto sqr(int x)`）等等。

在简写函数模板的函数参数列表中，每次出现 `auto` 都会有效地引入一个隐式的、未命名的模板类型参数。因此，以下两个原型是完全等价的（注意函数返回类型中的 `auto` 不会产生额外的模板参数）：

```
const auto& larger(const auto& a, const auto& b);

template <typename T1, typename T2>
const auto& larger(const T1& a, const T2& b);
```

你甚至允许混合使用两种表示法，如下面这个人为示例所示：

```
// 一个具有两个模板类型参数的函数模板：一个显式，一个隐式
template <typename T>
const T& mixAndMatch(auto* mix, const T& match1, const T& match2);
```

### 简写函数模板的限制

如果你希望模板实例化出多个参数具有相同类型或相关类型的函数，你仍然必须使用旧语法。

```
template <typename T>
const T& larger(const T& a, const T& b);
```

类似地，如果你需要在其他地方（例如在函数体内）引用某个参数类型名称，通常坚持使用旧语法会更简单。

```
// 创建一个包含范围 [from, to) 内连续值的向量
template <typename T>
auto createConsecutiveVector(const T& from, const T& to)
{
    std::vector<T> result;
    for (T t = from; t < to; ++t)
        result.push_back(t);
    return result;
}
```

## 总结

在本章中，你学习了如何为函数定义自己的参数化模板，以及如何实例化它们来创建函数。这使你能够创建适用于任意数量相关类型且正确高效的函数。本章需要掌握的重点如下：

*   函数模板是一种参数化配方，编译器用它来生成重载函数。
*   函数模板中的参数可以是类型参数或非类型参数。对于每个函数调用，只要对应一组唯一的模板参数实参，编译器就会创建一个函数模板的实例。
*   函数模板可以与其他函数或函数模板进行重载。
*   占位符类型（如 `auto`、`const auto&` 和 `auto*`）不仅可用于实现函数的返回类型推导（这在函数模板中尤其有用，事实也确实如此），而且当它们用作函数参数的类型时，还会引入所谓的简写函数模板。

## 练习题

这些练习旨在让你尝试运用本章所学知识。如果遇到困难，请回顾本章内容寻求帮助。如果仍然无法解决，你可以从 Apress 网站（[`www.apress.com/source-code`](http://www.apress.com/source-code)）下载答案，但这应该是最后的手段。

*   练习 10-1。在 C++17 中，标准库 `<algorithm>` 模块新增了便捷的 `std::clamp()` 函数模板。表达式 `clamp(a,b,c)` 用于将值 `a` 限制在给定的闭区间 [`b`,`c`] 内。也就是说，如果 `a` 小于 `b`，表达式的结果为 `b`；如果 `a` 大于 `c`，结果为 `c`；否则 `a` 位于区间 [`b`,`c`] 内，`clamp()` 直接返回 `a`。编写你自己的 `my_clamp()` 函数模板，并用一个小测试程序进行测试。
*   练习 10-2。将 `Ex10_01` 的 `main()` 函数的最后几行修改如下：
```
const auto a_string = "A", z_string = "Z";
std::cout << "Larger of " << a_string << " and " << z_string
          << " is " << larger(a_string, z_string) << std::endl;
```
*   如果现在运行程序，你很可能会得到以下输出（如果没有，请尝试重新排列 `a_string` 和 `z_string` 的声明顺序）：
```
Larger of 1.5 and 2.5 is 2.5
Larger of 3.5 and 4.5 is 4.5
Larger of 17011983 and 10 is 17011983
Larger of A and Z is A
```
*   这是怎么回事？`"A"` 比 `"Z"` 大？你能解释哪里出错了吗？你能修复它吗？
*   提示：要比较两个字符数组，或许可以先将其转换为另一种字符串表示形式。
*   练习 10-3。编写一个名为 `plus()` 的函数模板，它接受两个可能不同类型的参数，并返回一个等于这两个参数之和的值。接下来，确保 `plus()` 也可以用于相加两个给定指针所指向的值。
*   附加题：你能让它也支持使用 `plus()` 拼接两个字符串字面量吗？警告：这可能没有你想象的那么简单！
*   练习 10-4。编写你自己的 `std::size()` 系列函数版本，命名为 `my_size()`，使其不仅适用于固定大小的数组，也适用于 `std::vector<>` 和 `std::array<>` 对象。不允许使用 `sizeof()` 运算符。
*   练习 10-5。你能想出一种方法来验证编译器对于任何给定的参数类型只生成一个函数模板实例吗？请对 `Ex10_01.cpp` 中的 `larger()` 函数进行验证。
*   练习 10-6。在第 8 章中，你学习了一种适用于指向 `string` 的指针的快速排序算法。将 `Ex8_18.cpp` 的实现泛化，使其适用于任何类型的 `vector`（即任何存在 `<` 运算符的类型）。编写一个 `main()` 函数，使用该算法对几个具有不同元素类型的 `vector` 进行排序，并输出未排序和已排序的元素列表。当然，你应该同时创建一个函数模板，用于将具有任意元素类型的 `vector` 输出到 `std::cout`。