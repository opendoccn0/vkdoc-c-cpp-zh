# 10. 函数模板

你可能已经注意到，`Ex8_15` 中的某些重载函数由完全相同的代码组成。唯一的区别是参数列表中出现的类型。仅仅因为代码必须适用于不同的类型，就必须一遍又一遍地编写相同的代码，这似乎是一种不必要的开销。确实如此。在这种情况下，你可以将代码编写一次，作为*函数模板*。例如，标准库大量使用此特性，以确保其函数能够与任何类型（包括你自己的自定义类型）完美配合，而库显然无法预先知道这些类型。本章介绍如何定义你自己的、适用于你想要的任何类型的函数模板的基础知识。

在本章中，你将学习：

*   如何定义参数化函数模板，以生成一系列相关的函数
*   函数模板的参数大部分（但并非总是）是类型
*   模板参数通常由编译器推导，以及如何在必要时显式指定它们
*   如果模板提供的通用函数定义不适用于某些类型，如何特化和重载函数模板
*   为什么返回类型推导与模板结合使用时非常强大
*   简化的函数模板语法如何使快速编写基本函数模板变得更加容易

## 函数模板

*函数模板*本身并非函数的定义；它是用于定义整个函数家族的蓝图或配方。函数模板是一种参数化函数定义，通过一个或多个参数值创建特定的函数实例。编译器在必要时会使用函数模板生成函数定义。如果从未必要，则模板不会产生任何代码。由模板生成的函数定义是模板的一个*实例*或*具现化*。函数模板的参数通常是数据类型，例如，可以为 `int` 类型的参数值生成一个实例，也可以为 `string` 类型的参数值生成另一个实例。但参数不一定是类型，也可以是其他东西，例如维度。让我们来看一个具体的例子。

在第 8 章中，我们定义了 `larger()` 的各种重载，通常针对不同的参数类型。这使其成为模板的绝佳候选。图 10-1 展示了这些函数的模板。

![](img/326945_7_En_10_Fig1_HTML.png)
一个函数模板。它包含一个 `template` 关键字、一个将 `T` 标识为类型的 `typename` 关键字、一个模板参数以及实际类型。
图 10-1

一个简单的函数模板

函数模板以 `template` 关键字开头，以标识其身份。其后是一对尖括号，其中包含一个或多个*模板参数*的列表。在这个例子中，只有一个参数 `T`。`T` 通常用作参数名，因为大多数参数都是类型，但你可以为参数使用任何你喜欢的名称；像 `type`、`MY_TYPE` 或 `Comparable` 这样的名称同样有效。特别是当有多个参数时，建议使用更具描述性的名称。

`typename` 关键字标识 `T` 是一种类型。因此 `T` 被称为*模板类型参数*。你也可以在此处使用 `class` 关键字——在此上下文中，`class` 和 `typename` 是同义词——但我们更倾向于使用 `typename`，因为类型实参可以是基本类型，而不仅仅是类类型。

定义的其余部分与普通函数类似，只是参数名 `T` 散布其中。编译器通过将整个定义中的 `T` 替换为特定类型来创建模板的实例。在实例化期间分配给类型参数 `T` 的类型称为*模板类型实参*。

你可以像普通函数定义一样将模板放置在源文件中；你也可以为函数模板指定原型。在这种情况下，原型如下：

```cpp
template <typename T> T larger(T a, T b);  // 函数模板的原型
```

模板的原型或定义必须出现在任何会导致模板实例化的语句之前。

## 创建函数模板的实例

编译器从任何使用 `larger()` 函数的语句中创建模板的实例。示例如下：

```cpp
std::println("Larger of 1.5 and 2.5 is {}", larger(1.5, 2.5));
```

你只需以正常方式使用该函数。无需为模板参数 `T` 指定值。编译器会根据 `larger()` 函数调用中的实参推导出要替换 `T` 的类型。这种机制称为*模板实参推导*。`larger()` 的实参是 `double` 类型的字面量，因此此调用会使编译器搜索已存在的、具有 `double` 参数的 `larger()` 实例。如果未找到，编译器会通过将模板定义中的 `T` 替换为 `double`，从模板实例化一个新的函数定义。

生成的函数定义接受 `double` 类型的实参并返回一个 `double` 值。将 `double` 代入模板中的 `T` 后，模板实例实际上将如下所示：

```cpp
double larger(double a, double b)
{
    return a > b ? a : b;
}
```

编译器确保每个模板实例只生成一次。如果后续的函数调用需要相同的实例，则会调用已存在的实例。你的可执行文件始终只包含每个实例定义的单个副本，即使同一实例在不同的源文件中生成也是如此。现在你已经熟悉了这些概念，让我们来实际测试一个函数模板：

```cpp
// Ex10_01.cpp - 使用函数模板
import std;

template <typename T> T larger(T a, T b);    // 函数模板原型

int main()
{
    std::println("Larger of 1.5 and 2.5 is {}", larger(1.5, 2.5));
    std::println("Larger of 3.5 and 4.5 is {}", larger(3.5, 4.5));
    const int big_int {17011983}, small_int {10};
    std::println("Larger of {} and {} is {}",
                 big_int, small_int, larger(big_int, small_int));
    const std::string a_string {"A"}, z_string {"Z"};
    std::println(R"(Larger of "{}" and "{}" is "{}")",
                 a_string, z_string, larger(a_string, z_string));
}

// 用于返回两个值中较大者的函数模板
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

编译器因 `main()` 中的第一条语句创建了一个接受 `double` 类型实参的 `larger()` 定义。下一条语句将调用同一个实例。第三条语句需要一个接受 `int` 类型实参的 `larger()` 版本，因此创建了一个新的模板实例。最后一条语句导致创建了另一个模板实例，该实例具有 `std::string` 类型的参数并返回 `std::string` 类型的值。

## 模板类型参数

模板类型参数的名称可以在模板的函数签名、返回类型和函数体中的任何位置使用。它是类型的占位符，因此可以放在通常放置具体类型的任何上下文中。也就是说，假设 `T` 是一个模板参数名；那么你可以使用 `T` 来构造派生类型，例如 `T&`、`const T&`、`T*` 和 `T[][3]`。或者你可以将 `T` 用作类模板的实参，例如在 `std::vector<T>` 中。

举个例子，我们可以重新审视 `Ex10_01` 中的 `larger()` 函数模板。它当前实例化的函数通过值接受其参数。然而，正如 `Ex10_01` 所示，此模板也可以使用类类型（例如 `std::string`）进行实例化。在第 8 章中，你了解到按值传递对象会导致不必要的对象副本，如果可能，应避免这种情况。当然，标准机制是改为通过引用传递参数。因此，我们最好将模板重新定义如下：

```cpp
template <typename T>
const T& larger(const T& a, const T& b)
{
    return a > b ? a : b;
}
```

**注意**

标准库的 `<algorithm>` 模块定义了一个 `std::max()` 函数模板，它与我们最新定义的 `larger()` 完全类似。它接受两个 `const` 引用参数，并返回一个指向两个函数参数中较大者的 `const` 引用。同一模块还定义了 `std::min()` 模板，它当然会实例化用于确定两个值中较小者的函数。

## 显式模板实参

如果在 `Ex10_01.cpp` 的 `main()` 函数中添加以下语句，它将无法编译：

```cpp
std::println("Larger of {} and 19.6 is {}", small_int, larger(small_int, 19.6));
```

`larger()` 的参数类型不同，而模板中 `larger()` 的参数类型相同。编译器无法创建具有不同参数类型的模板实例。显然，一个参数可以转换为另一个参数的类型，但你必须显式地编写代码；编译器不会自动执行。你可以定义模板以允许 `larger()` 的参数为不同类型，但这会增加复杂性，我们将在本章后面讨论：两个参数中哪一个用于返回类型？现在，让我们专注于如何在调用函数时显式指定模板参数的实参。这允许你控制使用哪个版本的函数。编译器不再推导替换 `T` 的类型；它接受你指定的类型。

你可以通过*显式实例化*模板来解决使用 `larger()` 时参数类型不同的问题：

```cpp
std::println("Larger of {} and 19.6 is {}",
    small_int, larger<double>(small_int, 19.6));        // 输出 19.6
```

你将函数模板的显式类型实参放在函数名后的尖括号中。这会生成一个 `T` 为 `double` 类型的实例。使用显式模板实参时，编译器完全相信你知道自己在做什么。它会为第一个实参插入一个到 `double` 类型的隐式类型转换。即使这可能不是你想要的，它也会提供隐式转换。示例如下：

```cpp
std::println("Larger of {} and 19.6 is {}",
    small_int, larger<int>(small_int, 19.6));           // 输出 19
```

你告诉编译器使用一个 `T` 为 `int` 类型的模板实例。这需要将第二个实参隐式转换为 `int`。此转换的结果是值 `19`，在这种情况下可能不是你真正想要的。大多数编译器会对此类危险转换发出警告，但并非所有编译器都会。

## 函数模板特化

假设你扩展 `Ex10_01.cpp`，使用指针作为参数调用 `larger()`：

```cpp
std::println("Larger of {} and {} is {}",
    big_int, small_int, *larger(&big_int, &small_int)); // 可能输出 10！
```

编译器实例化模板，参数类型为 `const int*`。此实例的原型如下：

```cpp
const int* larger(const int*, const int*);
```

返回值是一个地址，你必须解引用它才能输出值。然而，结果很可能是 `10`，这可能并非预期。原因在于比较的是作为参数传递的地址，而不是这些地址上的值。由于编译器可以自由地重新排列局部变量的内存位置，实际结果可能因编译器而异。但鉴于 `small_int` 变量排在第二位，其地址更大并非不可想象。

**注意**

如果前一个代码片段在你的编译器上输出不是 `10`，你可以尝试重新排列 `big_int` 和 `small_int` 的声明顺序。两个整数值的比较当然不应该依赖于它们的声明顺序，对吧？

原则上，你可以定义一个模板的*特化*来适应指针类型的模板参数（尽管稍后我们会告诉你，这通常不是一个好主意）。对于特定的参数值或一组参数值（在具有多个参数的模板的情况下），模板特化定义了与标准模板不同的行为。模板特化的定义必须位于原始模板的声明或定义之后。如果先放置特化，则程序将无法编译。特化也必须在其首次使用之前出现。

所谓的*显式模板特化*或*完全模板特化*（函数模板允许的唯一特化类型；另请参见第 17 章）的定义以 `template` 关键字开头，但省略了参数，因此关键字后的尖括号为空。`larger()` 针对类型 `const int*` 的显式特化定义如下：

```cpp
template <>
const int* larger(const int* a, const int* b)
{
    return *a > *b ? a : b;
}
```

函数体的唯一变化是解引用参数 `a` 和 `b`，以便比较值而不是地址。要在 `Ex10_01.cpp` 中使用此特化，需要将其放在模板原型之后、`main()` 之前。

不幸的是，函数模板特化有一些微妙的缺点。就我们而言，它们与 `typedef`、`new`/`new []` 和 `delete`/`delete []` 一起被列入不推荐的语言特性列表：

**提示**

不要使用函数模板特化。要为特定类型自定义函数模板，你应该重载函数模板，可以使用常规函数或不同的函数模板。我们将在下一节介绍这两种选项，并进一步参考第 21 章，了解更强大的受约束函数模板重载。与函数模板特化不同，重载的函数和函数模板始终表现直观。

## 函数模板与重载

你可以通过定义同名函数来重载函数模板。这允许你为特定情况定义“重写”，而无需诉诸模板特化。编译器会优先使用更具体的重载，而非更通用模板的实例。与往常一样，每个重载函数必须具有唯一的签名。

让我们重新审视之前需要重载 `larger()` 函数以接受指针参数的情况。与其为 `larger()` 使用模板特化，不如直接定义一个重载函数。以下重载函数原型即可实现：

```cpp
const int* larger(const int* a, const int* b); // 重载 larger 模板的函数
```

然后，你应该使用这个函数定义，而不是特化定义：

```cpp
const int* larger(const int* a, const int* b)
{
    return *a > *b ? a : b;
}
```

你甚至可以用另一个专门针对指针类型的模板来重载原始模板：

```cpp
template <typename T>
T* larger(T* a, T* b)
{
    return *a > *b ? a : b;
}
```

请注意，这*不是*原始模板的特化，而是第二个独立的模板，它只会为指针类型实例化。如果编译器遇到调用 `larger(x,y)`，其中 `x` 和 `y` 是指向相同类型值的指针，它将实例化这第二个函数模板；否则，它仍会实例化我们之前的模板。

当然，也可以用另一个生成完全不同签名函数的模板来重载现有模板。例如，你可以定义一个模板来重载 `Ex10_01.cpp` 中的 `larger()` 模板，以查找 vector 中包含的最大值：

```cpp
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

```cpp
template <typename T> T* larger(T*, T*);
template <typename T> const T* larger(const std::vector<T>& data);
```

然后，`main()` 中的代码可以更改为以下内容：

```cpp
const int big_int {17011983}, small_int {10};
std::println("Larger of {} and {} is {}",
    big_int, small_int, larger(big_int, small_int));
std::println("Larger of {} and {} is {}",
    big_int, small_int, *larger(&big_int, &small_int));
const std::vector<double> data {-1.4, 7.3, -100.0, 54.1, 16.3};
std::println("The largest value in data is {}", *larger(data));
const std::vector<std::string> words {"The", "higher", "the", "fewer"};
std::println(R"(The largest word in words is "{}")", *larger(words));
```

我们将完整代码放在 `Ex10_02.cpp` 中。该程序会生成重载模板的实例。如果你编译并执行它，输出将如下所示：

```
Larger of 17011983 and 10 is 17011983
Larger of 17011983 and 10 is 17011983
The largest value in data is 54.1
The largest word in words is "the"
```

## 多参数函数模板

到目前为止，你一直在使用具有单个模板参数的函数模板，但模板可以有多个参数。回想一下，在表达式 `larger(small_int, 9.6)` 中，编译器无法推导出模板类型实参，因为两个函数实参的类型不同——分别是 `int` 和 `double`。我们之前通过显式指定类型解决了这个问题。但也许你想知道，为什么我们不能简单地创建一个允许函数实参类型不同的 `larger()` 模板呢？它可能看起来像这样：

```cpp
template <typename T1, typename T2>
??? larger(const T1& a, const T2& b)
{
    return a > b ? a : b;
}
```

允许每个函数实参使用不同类型是很容易的，并且尽可能保持模板的通用性通常是个好主意。然而，在这种情况下，你在指定返回类型时会遇到麻烦。也就是说，在前面的伪代码中，我们应该用什么东西来代替三个问号？`T1`？`T2`？一般来说，两者都不正确，因为两者都可能导致不期望的转换。

第一个可能的解决方案是添加一个额外的模板类型实参，以提供控制返回类型的方法。下面是一个例子：

```cpp
template <typename T1, typename T2, typename ReturnType>
ReturnType larger(const T1& a, const T2& b)
{
    return static_cast<ReturnType>(a > b ? a : b);
}
```

我们添加了一个显式转换为 `ReturnType` 的操作，以消除关于隐式转换的任何警告。

模板实参推导仅基于函数实参列表中传入的实参进行。根据这些实参，编译器可以轻松推导出 `T1` 和 `T2`，但无法推导出 `ReturnType`。你必须始终自己指定 `ReturnType` 模板实参。不过，你仍然可以让编译器推导 `T1` 和 `T2`。通常，如果你指定的模板实参少于模板参数的数量，编译器会推导出其余的参数。因此，以下三行是等效的：

```cpp
std::println("Larger of 1.5 and 2 is {}", larger<double, int, double>(1.5, 2));
std::println("Larger of 1.5 and 2 is {}", larger<double, int>(1.5, 2));
std::println("Larger of 1.5 and 2 is {}", larger<,,double>(1.5, 2));
```

显然，模板定义中参数的顺序在这里很重要。如果你将返回类型作为第二个参数，那么在调用时你总是必须指定两个参数。如果你只指定一个参数，它将被解释为实参类型，从而使返回类型未定义。因为我们将返回类型指定为 `int`，所以在所有三种情况下，这些函数调用的结果都将是 `2`。编译器会创建一个接受 `double` 和 `int` 类型实参的函数，然后将其结果转换为 `int` 类型的值。

虽然我们确实说明了如何定义多个参数以及这对模板实参推导意味着什么，但你可能已经注意到，我们仍然没有找到一个令人满意的解决方案，使我们能够编写以下代码：

```cpp
std::println("Larger of {} and 9.6 is {}", small_int, larger(small_int, 9.6));
```

我们将在下一节中一劳永逸地解决这个问题。

## 模板中的返回类型推导

在第 8 章中，你了解了常规函数的 `auto` 返回类型推导。在函数模板的上下文中，返回类型推导可能非常有用。具有一个或多个类型参数的模板函数的返回类型可能取决于用于实例化模板的类型。我们在上一节中已经看到了这一点，例如：

```cpp
template <typename T1, typename T2>
??? larger(const T1& a, const T2& b)
{
    return a > b ? a : b;
}
```

这里没有简单的方法可以指定应该返回哪种类型。但是有一种简单的方法可以让编译器在实例化模板后为你推导它：

```cpp
template <typename T1, typename T2>
auto larger(const T1& a, const T2& b)
{
    return a > b ? a : b;
}
```

使用这个定义，以下语句将可以顺利编译，而无需显式指定任何类型实参：

```cpp
const int small_int {10};
std::println("Larger of {} and 9.6 is {}",
             small_int, larger(small_int, 9.6));  // 推导的返回类型：double
std::string a_string {"A"};
std::println(R"(Larger of "{}" and "Z" is "{}")",
             a_string , larger(a_string, "Z"));   // 推导的返回类型：std::string
```

使用我们在 `Ex10_01` 中只有单个类型参数的原始 `larger()` 定义，这两个实例化都会产生歧义，从而无法编译。一个使用双参数版本的可运行程序可以在 `Ex10_03.cpp` 中找到。

### `decltype(auto)`

使用 `auto` 作为函数返回类型意味着该返回类型始终会推导为值类型。当用作*模板*函数的返回类型时，`auto` 有时会无意中引入复制操作。

为了说明这个问题，我们重新审视 `Ex10_03` 中的 `larger<>()` 模板。现在假设 `T1` 和 `T2` 都实例化为 `std::vector<int>`。那么编译器会有效地生成以下实例：

```cpp
auto larger(const std::vector<int>& a, const std::vector<int>& b)
{
    return a > b ? a : b;
}
```

下一步，编译器会推导其返回类型：

```cpp
std::vector<int> larger(const std::vector<int>& a, const std::vector<int>& b)
{
    return a > b ? a : b;
}
```

由于此模板实例的返回类型是 `auto`，编译器推导出的是*值*类型 `std::vector<int>`，而不是更理想的*引用*类型 `const std::vector<int>&`。不幸的是，这意味着这个实例化的函数总是会复制其输入之一，而输入可能是任意大的向量。因此，在非泛型方式编写此函数时，你通常会这样写：

```cpp
const auto& larger(const std::vector<int>& a, const std::vector<int>& b)
{
    return a > b ? a : b;
}
```

问题在于，我们也不能在 `larger<>()` 模板中使用 `const auto&` 作为返回类型，因为当 `T1` 和 `T2` 不同（且没有继承关系；参见第 14 章）时，我们会返回临时值的地址。也就是说，在 `larger<>()` 中使用 `const auto&` 代替 `auto` 会导致如下实例：

```cpp
const auto& larger(const double& a, const int& b)
{
    return a > b ? a : b;   // 警告：返回对临时 double 的引用！！！
}
```

这里 `a > b ? a : b` 创建了一个新的 `double` 类型临时值（`int` 和 `double` 的*公共类型*）。当然，我们之前教过你，不要像这样返回对局部或临时变量的引用或指针（参见第 8 章）！

解决这种 `auto` 和 `const auto&` 都不适用的困境的方法是更高级的 `decltype(auto)` 占位符类型。当用作函数返回类型时，此占位符会求值为 `return` 语句中表达式的确切类型。因此，你可以创建 `larger<>()` 模板的改进版本，如下所示（另请参见 `Ex10_03A`）：

```cpp
template <typename T1, typename T2>
decltype(auto) larger(const T1& a, const T2& b)
{
    return a > b ? a : b;
}
```

对于 `larger<double, int>()`，推导出的返回类型仍然是 `double`，但对于 `larger<std::vector<int>, std::vector<int>>()`，推导出的返回类型将是 `const std::vector<int>&`——正如所愿！

请注意，你应该只在模板中使用 `decltype(auto)`。在非泛型代码中，你应该始终明确选择更具体的 `auto` 或 (`const`) `auto&`。

## `constexpr if`

既然我们已经开始涉足更高级的语言特性（`decltype(auto)`），我们不妨也让你尝尝另一个特性：`constexpr if` 语句。毕竟，根据我们的经验，你使用 `constexpr if` 语句的频率会远高于 `decltype(auto)`（当然，尽管仍然只是偶尔使用）。

`constexpr if` 语句本质上是一个仅在编译时求值的 `if` 语句。虽然原则上你也可以在普通函数中使用 `constexpr if` 语句，但你主要会在模板代码中使用它们。为了展示其工作原理，`Ex10_04` 将 `Ex10_02` 中的两个 `larger()` 模板——主模板和用于比较指针的模板——合并为一个，使用了基本的 `constexpr if` 语句。生成的模板如下所示：

```cpp
template<typename T>
decltype(auto) larger(const T& a, const T& b)
{
    if constexpr (std::is_pointer_v<T>)  // 仅在编译时求值
        return *a > *b ? a : b;            // 仅当 T 是指针类型时编译
    else
        return a > b ? a : b;              // 仅当 T 不是指针类型时编译
}
```

你编写 `constexpr if` 语句的语法是 `if constexpr (...)`。（准确地说，顺序是反的！那么为什么如果语法是 `if constexpr`，我们却称之为 `constexpr if` 语句呢？不太确定，但这是官方术语，所以别怪我们……）与 `if` 语句一样，`else` 分支是可选的，并且你可以为包含多条语句的分支添加花括号。

> **注意**
> 与 `consteval if` 语句（在第 8 章中介绍）不同，语法 `if !constexpr` 是无效的（大概是因为 `consteval if` 语句比 `consteval if` 语句更可能没有 `else` 分支）。

我们的 `constexpr if` 语句中的表达式 `std::is_pointer_v<T>` 是一个*类型特征*——具体来说，是由 `<type_traits>` 标准库模块提供的一个特征。完全解释类型特征及其工作原理会超出我们的范围。（首先，你需要了解类模板，我们将在第 17 章中介绍。）幸运的是，你大多不需要知道其魔法是如何运作的。你可以简单地将类型特征视为对类型（而非值）进行操作的函数，并使用尖括号 `<>`（而非圆括号 `()`）来“调用”它们。名称以 `_v` 结尾的标准类型特征构造将一个或多个类型映射到编译时常量（对于 `std::is_pointer_v<T>` 来说是布尔值）；以 `_t` 结尾的则将一种或多种类型映射到另一种类型（你将在第 21 章中遇到此类特征的一个示例）。具体来说，`std::is_pointer_v<T>` 表达式是一个常量表达式，如果 `T` 是指针类型，则求值为 `true`，否则为 `false`。

`constexpr if` 语句的测试表达式本身不会产生运行时代码。它仅在编译时求值。`constexpr if` 语句只是告诉编译器要编译哪些语句：`if` 分支中的语句，或者可选的 `else` 分支中的语句。对于未被选中的分支（如果有），也不会生成任何代码。这一点很重要，因为通常情况下，被丢弃的分支包含对于该特定模板实例化无法编译的语句。我们的例子也是如此。例如，假设你将 `constexpr if` 语句替换为普通的 `if` 语句，如下所示：

```cpp
template<typename T>
decltype(auto) larger(const T& a, const T& b) /* 此版本无法工作！ */
{
    if (std::is_pointer_v<T>)   // 原则上在运行时求值
        return *a > *b ? a : b;   // 如果 *a 和 *b 无效（例如，如果 T 是 int），则编译器报错
    else
        return a > b ? a : b;
}
```

现在想象一下，你将此模板实例化为 `T` 等于 `int`。那么编译器会有效地生成一个如下所示的函数：

```cpp
int larger(const int& a, const int& b)
{
    if (std::is_pointer_v<int>) // 始终为 false。编译器知道这一点...
        return *a > *b ? a : b;   // ...但这一行仍然会导致编译错误！
    else
        return a > b ? a : b;
}
```

在普通的 `if`-`else` 语句中，`if` 和 `else` 分支中的代码都必须有效，即使编译器知道其中一个分支永远不会被执行（就像这里的情况）。而且，如果 `a` 和 `b` 是 `int` 类型，`*a` 和 `*b` 是无效的（这些表达式实际上仅在 `T` 是指针类型时才有效），编译器别无选择，只能报错。

另一方面，如果你用 `T` 等于 `int` 来实例化 `constexpr if` 版本的模板，`if` 分支中的代码会被直接丢弃，只保留 `else` 分支中的代码。

```cpp
int larger(const int& a, const int& b)
{
    //if constexpr (std::is_pointer_v<int>)  // 编译时求值为 false...
    //  return *a > *b ? a : b;              // ...因此这里不会生成代码！
    //else
    return a > b ? a : b;    // 此模板实例化仅编译此语句
}
```

由于所有 `constexpr if` 语句都需要在编译时求值，不言而喻，只有常量表达式（字面量、常量、类型特征表达式、`constexpr` / `consteval` 函数等；另请参见第 8 章）才能出现在它们的条件中。

## 模板参数的默认值

你可以为函数模板参数指定默认值。例如，你可以为前面介绍的模板的原型中指定 `double` 作为默认返回类型，如下所示：

```cpp
// 为第一个参数指定默认值的模板
template <typename T1, typename T2, typename ReturnType = double>
ReturnType larger(const T1&, const T2&);
```

如果你不指定任何模板参数值，返回类型将是 `double`。请注意，我们仅使用此示例来介绍模板参数的默认值，并非因为这样定义 `larger()` 一定是个好主意。这并非一个好主意的原因是，这个默认值 `double` 并不总是你想要的。例如，下面语句产生的 `larger()` 函数接受 `int` 类型的参数，并以 `double` 类型返回结果：

```cpp
std::println("{}", larger(123, 543));
```

我们想通过这个例子传达的主要观点是，你可以在模板参数列表的开头为模板参数指定默认值。你会记得，对于函数参数，只能在列表的末尾定义默认值。在为模板参数指定默认值时，你有更大的灵活性。在我们的第一个例子中，`ReturnType` 是列表中的第一个参数。但你也可以为列表中间或末尾的参数指定默认值。这是另一个 `larger()` 模板，用于说明后一种情况：

```cpp
// 默认值引用前面参数的模板
template <typename ReturnType, typename T = ReturnType>
ReturnType larger(const T&, const T&);
```

在这个例子中，我们使用 `T` 作为 `ReturnType` 模板参数的默认值。只有在参数列表中该名称（本例中的 `T`）出现在更早的位置时，才能在其它参数的默认值中使用模板参数名称。这个例子再次主要用于说明什么是可能的，而不一定是好主意。如果 `ReturnType` 的默认值不适合你，并且你必须显式指定另一个类型，那么你也必须指定所有其他参数。尽管如此，在列表末尾为模板参数指定默认值是一种常见做法。标准库广泛使用了这一点，通常也用于非类型模板参数。接下来讨论非类型模板参数。

## 非类型模板参数

到目前为止，你看到的所有模板参数都是类型。函数模板也可以有需要非类型实参的*非类型*参数。

你将非类型模板参数与任何类型参数一起包含在参数列表中。假设你需要一个函数来对值进行范围检查，其中范围的界限是预先固定的。那么你可以定义一个模板来处理各种类型：

```cpp
template <typename T, int lower, int upper>
bool is_in_range(const T& value)
{
    return (value >= lower) && (value <= upper);
}
```

这个模板有一个类型参数 `T`，以及两个非类型参数 `lower` 和 `upper`，它们都是 `int` 类型。从 C++20 开始，模板参数可以是任何基本类型（`bool`、`float`、`int` 等）、枚举类型、指针类型或引用类型。理论上，类类型也可以用作模板参数的类型，但其限制非常严格。严格到足以让你忽略这种可能性。我们这里只考虑一些带有整数类型参数的基本示例，只是为了展示它是如何工作的。

显然，编译器无法从 `is_in_range()` 函数模板的使用中推导出所有 `lower` 和 `upper` 模板参数。因此，以下调用将无法编译：

```cpp
double value {100.0};
std::println("{}", is_in_range(value));                   // 无法编译 – 用法错误
```

编译失败是因为 `upper` 和 `lower` 未指定。要使用此模板，你必须显式指定模板参数值。正确的使用方法如下：

```cpp
std::println("{}", is_in_range<0, 500>(value));   // 正确 – 检查 0 到 500
```

编译器需要能够在编译时求值对应于所有非类型参数的实际参数。这意味着大多数非类型模板实参将由字面量或编译时常量组成，尽管任何常量表达式都是允许的（有关 `constexpr` / `consteval` 函数的介绍，请参见第 8 章）。在下面的例子中，`i` 是一个编译时整数常量，因此 `i` 和 `i * 100` 都可以用作非类型模板实参：

```cpp
const int i{ -5 };                                        // 正确 - 编译时常量
std::println("{}", is_in_range<i, i * 100>(value)); // 检查 -5 到 50
```

然而，一旦你省略了 `const`，`i` 就不再是常量，代码将无法编译。所有模板参数——无论是类型还是非类型——在从模板生成具体函数实例化时，都需要*在编译时*求值。

> **注意**
>
> `std::abs()` 从 C++23 开始才被要求成为 `constexpr` 函数（与 `<cmath>` 和 `<cstdlib>` 中的其他一些数学函数一起）。因此，如果你的标准库实现尚未符合此要求，你可能需要省略 `std::abs()` 以使前面的示例能够编译。也许你可以编写自己的 `constexpr` 函数来计算绝对值？

我们最初的 `is_in_range()` 模板的一个明显缺点是它将 `lower` 和 `upper` 的类型固定为 `int`。如果你想检查非整数边界，这很不方便。一种解决方案是改用 `auto` 作为这些非类型模板参数的类型，并让编译器在实例化时推导它们的类型。

```cpp
template <typename T, auto lower, auto upper>
bool is_in_range(const T& value)
{
    return (value >= lower) && (value <= upper);
}
```

现在你也可以使用非整数边界了：

```cpp
const double i{ 0.5 };                                         // 正确 - 编译时常量
std::println("{}", is_in_range<double, 0.25, 5.0>(value)); // 正确 – 检查 0.25 到 5.0
```

对于这个特定的实例化，`lower` 和 `upper` 都变成了 `double` 类型的常量值。

你也可以使用模板类型参数 `T` 的名称作为（或用于）其他非类型模板参数的类型。下面的例子将阐明这一点：

```cpp
template <typename T, T lower, T upper>
bool is_in_range(const T& value)
{
    return (value >= lower) && (value <= upper);
}
```

`lower` 和 `upper` 现在的类型是 `T` 而非 `int`，这为我们的模板带来了一个潜在的有趣变体。

在另一种变体中，我们可以将两个非类型模板参数放在模板类型参数的左侧，如下所示：

```cpp
template <auto lower, auto upper, typename T>
bool is_in_range(const T& value)
{
    return (value >= lower) && (value <= upper);
}
```

这样一来，编译器就能够推导出类型实参：

```cpp
std::println("{}", is_in_range<0, 500>(value));  // 正确 – 检查 0 到 500
```

不过，现在的一个缺点是，你无法再在 `lower` 和 `upper` 的类型中引用 `T`；你只能引用声明在非类型参数*左侧*的类型参数名称。

```cpp
template <auto lower, auto upper, typename T>           // 错误 – T 尚未声明
bool is_in_range(const T& value);
...
```

总而言之，似乎最佳的变体是将类型参数 `T` 放在最后（以便该类型能被推导），并对 `lower` 和 `upper` 使用 `auto`（以避免硬编码它们的类型）：

```cpp
template <typename T, auto lower, auto upper>
bool is_in_range(const T& value)
{
    return (value >= lower) && (value <= upper);
}
```

话虽如此，对于 `is_in_range()` 的边界值，你可能应该使用常规函数参数而非模板参数。函数参数提供了传递运行时计算值的灵活性，而使用模板参数则必须在编译时提供边界值。我们使用 `is_in_range()` 模板仅仅是为了探索各种可能性，并非因为它们中的任何一个是非类型模板参数的恰当使用示例。

但请别误会——尽管相对少见，非类型模板参数确实有其用途。我们将在下一小节讨论一个具体的用例。

## 用于固定大小数组参数的函数模板

在第 8 章关于按引用传递数组的部分，我们定义了以下函数：

```cpp
double average10(const double (&array)[10])      // 只能传递长度为 10 的数组！
{
    double sum {};                                 // 在此处累加总和
    for (std::size_t i {}; i < 10; ++i)
        sum += array[i];                             // 对数组元素求和
    return sum / 10;                               // 返回平均值
}
```

显然，如果能创建一个适用于任意数组大小（而不仅仅是恰好包含十个值的数组）的函数，那就太好了。带有非类型模板参数的模板允许你做到这一点，如下所示。为了更完善，我们还将进一步泛化它，使其也适用于任何数值类型的数组，而不仅仅是 `double` 类型的数组：

```cpp
template <typename T, std::size_t N>
T average(const T (&array)[N])
{
    T sum {};                                      // 在此处累加总和
    for (std::size_t i {}; i < N; ++i)
        sum += array[i];                             // 对数组元素求和
    return sum / N;                                // 返回平均值
}
```

模板实参推导甚至足够强大，能够从传递给此类模板的实参类型中推导出非类型模板实参 `N`。我们可以通过一个小测试程序来确认这一点：

```cpp
// Ex10_05.cpp - 定义接受固定大小数组的函数的模板
import std;

template <typename T, std::size_t N>
T average(const T (&array)[N]);

int main()
{
    double doubles[2] { 1.0, 2.0 };
    std::println("{}", average(doubles));

    double moreDoubles[] { 1.0, 2.0, 3.0, 4.0 };
    std::println("{}", average(moreDoubles));

    // double* pointer{ doubles };
    // std::printlnl("{}", average(pointer));      /* 无法编译 */

    std::println("{}", average({ 1.0, 2.0, 3.0, 4.0 }));

    int ints[] { 1, 2, 3, 4 };
    std::println("{}", average(ints));
}
```

此示例输出以下内容：

```
1.5
2.5
2.5

```

`main()` 内部有五次对 `average()` 的调用，其中一次被注释掉了。第一次是最基本的情况，证明编译器能够正确推导出在模板实例中需要将 `T` 替换为 `double`，将 `N` 替换为 `2`。第二次调用表明，即使你没有在类型中显式指定数组的维度，这也能正常工作。编译器仍然知道 `moreDoubles` 的大小是 4。第三次调用被注释掉了，因为它无法编译。尽管数组和指针在很大程度上是等价的，但编译器无法从指针推导出数组大小。第四次调用表明，你甚至可以通过直接将花括号括起来的列表作为参数来调用 `average()`。对于第四次调用，编译器无需创建另一个模板实例。它将复用为第二次调用生成的实例。第五次也是最后一次调用说明，如果 `T` 被推导为 `int`，那么结果也将是 `int` 类型——因此结果是整数除法的结果。

虽然，至少在理论上，如果与许多不同大小的数组一起使用，此类模板可能会导致代码膨胀，但基于此类模板定义函数的重载仍然相对常见。例如，标准库就经常使用这种技术。

## 简写函数模板

引入模板的语法相当冗长。只需看看下面这个用于计算输入值平方的简单函数模板：

```cpp
template <typename T>     // <-- 我们真的需要这个吗？
auto sqr(T x) { return x * x; }
```

它需要两个八个字母的关键字 `template` 和 `typename` 来声明一个模板类型参数 `T`。C++20 允许我们更简洁地编写此类模板，如下所示：

```cpp
auto sqr(auto x) { return x * x; }
```

这种语法是你用于请求函数返回类型推导的语法的自然扩展。以前，你只能将 `auto` 关键字用作函数返回类型的占位符，但现在你也可以将其用作函数参数类型的占位符。当然，其他占位符类型，例如 `auto*`、`auto&` 和 `const auto&`，也是允许的；例如：

```cpp
auto cube(const auto& x) { return x * x * x; }
```

尽管 `sqr()` 和 `cube()` 的定义现在不再使用 `template` 关键字，但它们仍然是*函数模板*。事实上，从语义上讲，我们对 `sqr()` 的第二个定义在各个方面都与原始定义完全等价。唯一的区别在于新语法更短。因此得名：*简写函数模板*。例如，`sqr()` 是一个函数模板这一事实意味着，编译器始终需要在其被调用的每个编译单元中访问其定义（我们将在下一章进一步讨论这一点）。这也意味着，如果需要，你可以显式实例化它（`sqr<int>(...)`）、特化它（`template <> auto sqr(int x)`）等等。

在简写函数模板的函数参数列表中，每次出现 `auto` 都会有效地引入一个隐式的、未命名的模板类型参数。因此，以下两个原型是完全等价的（注意函数返回类型中的 `auto` 并*不会*产生额外的模板参数）：

```cpp
const auto& larger(const auto& a, const auto& b);

template <typename T1, typename T2>
const auto& larger(const T1& a, const T2& b);
```

你甚至允许混合使用两种表示法，如下面这个人为示例所示：

```cpp
// 一个具有两个模板类型参数的函数模板：一个显式，一个隐式
template <typename T>
const T& mixAndMatch(auto* mix, const T& match1, const T& match2);
```

## 简化函数模板的局限性

如果你希望模板实例化出的函数中多个参数具有相同类型或相关类型，则仍需使用旧语法。

```cpp
template <typename T>
const T& larger(const T& a, const T& b);
```

同样，如果你需要在其他地方（例如函数体内）引用某个参数类型名称，坚持使用旧语法仍然更为简便。

```cpp
// 创建一个包含 [from, to) 范围内连续值的向量
template <typename T>
auto createConsecutiveVector(const T& from, const T& to)
{
    std::vector<T> result;  // <-- 这里主要需要 T
    for (T t{ from }; t < to; ++t)
        result.push_back(t);
    return result;
}
```

## 本章小结

在本章中，你学习了如何为函数定义自己的参数化模板，以及如何实例化它们来创建函数。这使你能够创建适用于任意数量相关类型且正确高效运行的函数。本章需要掌握的重点内容如下：

*   函数模板是一种参数化的配方，编译器用它来生成重载函数。

*   函数模板中的参数可以是类型参数或非类型参数。对于每个对应一组唯一模板参数实参的函数调用，编译器都会创建一个函数模板的实例。

*   函数模板可以与其他函数或函数模板重载。

*   除了重载之外，你还可以在单个函数模板体内使用 `constexpr if` 语句（通常与类型特征或概念表达式结合使用；后者请参见第 21 章）为特定类型引入特化代码。

*   占位符类型（如 `auto`、`const auto&` 和 `auto*`）不仅可用于启用函数的返回类型推导（这在函数模板中尤其有用，事实也确实如此），而且当它们用作函数参数的类型时，还会引入所谓的简化函数模板。

## 练习

以下练习让你能够尝试运用本章所学的一些知识。如果遇到困难，可以回顾本章内容寻求帮助。如果仍然无法解决，你可以从 Apress 网站 ([`https://www.apress.com/gp/services/source-code`](https://www.apress.com/gp/services/source-code)) 下载解答，但这应该是最后的手段。

### 练习 10-1。
在 C++17 中，标准库 `<algorithm>` 模块新增了便捷的 `std::clamp()` 函数模板。表达式 `clamp(a,b,c)` 用于将值 `a` 限制在给定的闭区间 `[b,c]` 内。也就是说，如果 `a` 小于 `b`，则表达式结果为 `b`；如果 `a` 大于 `c`，则结果为 `c`；否则，`a` 位于区间 `[b,c]` 内，`clamp()` 直接返回 `a`。编写你自己的 `my_clamp()` 函数模板，并用一个小测试程序进行测试。

### 练习 10-2。
将 `Ex10_01` 的 `main()` 函数的最后几行修改如下：

```cpp
const auto a_string = "A", z_string = "Z";
std::println("Larger of {} and {} is {}",
             a_string, z_string, larger(a_string, z_string));
```

如果现在运行程序，你很可能会得到以下输出（如果没有，请尝试重新排列 `a_string` 和 `z_string` 的声明顺序）：

```
Larger of 1.5 and 2.5 is 2.5
Larger of 3.5 and 4.5 is 4.5
Larger of 17011983 and 10 is 17011983
Larger of A and Z is A
```

这是怎么回事？`"A"` 比 `"Z"` 大？你能解释哪里出错了吗？你能修复它吗？

> **提示**：要比较两个字符数组，或许可以先将其转换为另一种字符串表示形式。

### 练习 10-3。
编写一个或多个函数模板，使得你可以用两个可能不同类型的参数调用 `plus()` 函数，并获得等于两个参数之和的值。接下来，确保 `plus()` 也可以用于相加两个给定指针所指向的值。

> **额外挑战**：现在能否让 `plus()` 也能拼接两个字符串字面量？

### 练习 10-4。
编写你自己的 `std::size()` 系列函数版本，命名为 `my_size()`，使其不仅适用于固定大小的数组，也适用于 `std::vector<>` 和 `std::array<>` 对象。不允许使用 `sizeof()` 运算符或 `std::span<>`。

### 练习 10-5。
你能想到一种方法来验证编译器对于任何给定的参数类型只生成一个函数模板实例吗？请对 `Ex10_01.cpp` 中的 `larger()` 函数进行验证。

### 练习 10-6。
在第 8 章中，你学习了一种适用于指向 `string` 的指针的快速排序算法。将 `Ex8_18.cpp` 的实现泛化，使其适用于任何类型的 `vector`（即任何存在 `<` 运算符的类型）。编写一个 `main()` 函数，使用该算法对几个具有不同元素类型的 `vector` 进行排序。使用一个函数模板打印具有任意元素类型的 `vector`（指定字段宽度），分别打印未排序和排序后的元素列表。确保每行长度不超过 80 个字符。