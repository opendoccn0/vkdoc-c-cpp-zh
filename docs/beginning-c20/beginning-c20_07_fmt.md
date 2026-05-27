# 8. 定义函数

将程序分割成可管理的代码块是每种编程语言的基础。函数是 C++ 程序中的基本构建块。到目前为止，每个示例都包含一个函数 `main()`，并且通常使用了标准库中的函数。本章将重点介绍如何定义你自己命名的函数。

在本章中，你将学习：
- 什么是函数，以及为什么应该将程序分割成多个函数
- 如何声明和定义函数
- 数据如何传递给函数，以及函数如何返回值
- “按值传递”和“按引用传递”之间的区别，以及如何在两种机制之间进行选择
- 向函数传递字符串的最佳方式是什么
- 如何为函数参数指定默认值
- 在现代 C++ 中，返回函数输出的首选方式是什么
- 使用 `const` 作为参数类型的限定符如何影响函数的操作
- 在函数内将变量定义为 `static` 的效果
- 如何创建多个名称相同但参数不同的函数——这种机制你将称之为函数重载
- 什么是递归，以及如何应用它来实现优雅的算法

## 分割程序

到目前为止，你编写的所有程序都只包含一个函数 `main()`。一个真实的 C++ 应用程序由许多函数组成，每个函数都提供一种独特且定义明确的能力。执行从 `main()` 开始，它必须在全局命名空间中定义。`main()` 调用其他函数，每个函数又可能调用其他函数，依此类推。除了 `main()` 之外的函数可以在你创建的命名空间中定义。

当一个函数调用另一个函数，而后者又调用另一个函数，如此循环时，就会出现多个函数同时处于活动状态的情况。每个调用了其他函数但尚未返回的函数，都会等待被调用的函数结束。显然，必须有某种机制来记录每个函数调用在内存中的位置，以及函数返回时应从何处继续执行。这些信息会在栈中自动记录和维护。我们在解释自由存储内存时介绍了栈，在此上下文中，栈通常被称为调用栈。调用栈记录所有未完成的函数调用以及传递给每个函数的数据的详细信息。大多数 C++ 开发系统附带的调试工具通常都提供在程序执行期间查看调用栈的方法。

### 类中的函数

类定义了一种新类型，每个类定义通常包含表示可对类类型对象执行操作的函数。你已经广泛使用了属于类的函数。在上一章中，你使用了属于 `string` 类的函数，例如返回 `string` 对象中字符数的 `length()` 函数，以及用于搜索字符串的 `find()` 函数。标准输入和输出流 `cin` 和 `cout` 是对象，使用流插入和提取运算符会调用这些对象的函数。属于类的函数是面向对象编程的基础，你将从第 12 章开始学习。

### 函数的特性

一个函数应执行单一、定义明确的操作，并且应相对简短。大多数函数不涉及很多行代码，当然不会达到数百行。这适用于所有函数，包括在类中定义的函数。你之前看到的几个工作示例可以轻松地分割成多个函数。例如，再看一下 `Ex7_06.cpp`，你会发现程序的功能自然分为三个不同的操作。首先从输入流中读取文本，然后从文本中提取单词，最后输出提取出的单词。因此，该程序可以定义为执行这些操作的三个函数，再加上调用它们的 `main()` 函数。

## 定义函数

函数是一个具有特定用途的自包含代码块。函数定义通常与 `main()` 具有相同的基本结构。一个函数定义由函数头后跟包含函数代码的代码块组成。函数头指定了三项内容：
- **返回类型**，即函数执行完毕时返回的值的类型（如果有的话）。函数可以返回任何类型的数据，包括基本类型、类类型、指针类型或引用类型。它也可以不返回任何值，在这种情况下，你需要将返回类型指定为 `void`。
- **函数名称**。函数的命名规则与变量相同。
- **调用函数时可以传递给它的数据项的数量和类型**。这被称为参数列表，它表现为函数名后括号内以逗号分隔的列表。

函数的一般表示形式如下：
```cpp
return_type function_name(parameter_list)
{
    // 函数的代码...
}
```

图 8-1 展示了一个函数定义的示例。它实现了众所周知的数学幂运算，对于任何整数 *n* > 0，其定义如下。
![图 8-1. 函数定义示例](img/326945_6_En_8_Fig1_HTML.png)
![图 8-1a. 函数定义示例](img/326945_6_En_8_Figa_HTML.png)

如果调用函数时不需要传递任何内容，那么括号内就什么都不写。如果参数列表中有多个项，则用逗号分隔。图 8-1 中的 `power()` 函数有两个参数，`x` 和 `n`。参数名称在函数体内部用于访问传递给函数的相应值。我们的幂函数可以在程序的其他地方这样调用：
```cpp
double number {3.0};
const double result { power(number, 2) };
```

当这个对 `power()` 的调用被执行时，函数体中的代码将被执行，此时参数 `x` 和 `n` 分别被初始化为 `3.0` 和 `2`，其中 `3.0` 是变量 `number` 的值。术语实参用于指代调用函数时传递给函数的值。因此，在我们的示例中，`number` 和 `2` 是实参，而 `x` 和 `n` 是对应的形参。函数调用中实参的顺序必须与函数定义中参数列表的顺序一致。更具体地说，它们的类型应该匹配。如果它们不完全匹配，编译器将在可能的情况下应用隐式转换。示例如下：
```cpp
float number {3.0f};
const double result { power(number, 2) };
```

即使这里传递的第一个实参的类型是 `float`，这段代码片段仍然可以编译；编译器会隐式地将实参转换为其对应形参的类型。如果无法进行隐式转换，编译当然会失败。

从 `float` 到 `double` 的转换是无损的，因为 `double` 通常拥有两倍的位数来表示数字——因此得名 `double`。所以，这种转换总是安全的。不过，编译器也会乐意为你执行相反的转换。也就是说，当 `double` 类型的实参被赋值给 `float` 类型的形参时，它会进行隐式转换。这是一种所谓的窄化转换；因为 `double` 可以比 `float` 更精确地表示数字，所以在此转换过程中可能会丢失信息。大多数编译器在执行此类窄化转换时会发出警告。

函数名和参数列表的组合被称为函数的签名。编译器使用签名来决定在特定实例中调用哪个函数。因此，具有相同名称的函数必须具有某种方式上不同的参数列表，以便能够区分它们。正如我们稍后将详细讨论的那样，这样的函数被称为重载函数。

> 提示
> 虽然这样编写代码很紧凑，可以很好地适应图 8-1，但从编码风格的角度来看，我们的 `power()` 定义中使用的参数名 `x` 和 `n` 在清晰度方面并不特别出色。也许有人会争辩说，在这种特定情况下，`x` 和 `n` 仍然可以接受，因为 `power()` 是一个众所周知的数学函数，并且 `x` 和 `n` 在数学公式中很常见。尽管如此，我们通常强烈建议你使用更具描述性的参数名称。例如，你可能应该分别使用 `base` 和 `exponent` 来代替 `x` 和 `n`。事实上，你应该始终为几乎所有事物选择描述性的名称：函数名、变量名、类名等等。始终如一地这样做将大大有助于保持代码易于阅读和理解。

我们的 `power()` 函数返回了一个 `double` 类型的值。然而，并非每个函数都必须返回一个值——它可能只是向文件或数据库写入一些内容，或者修改某些全局状态。`void` 关键字用于指定函数不返回值，如下所示：
```cpp
void printDouble(double value) { std::cout << value << std::endl; }
```

> 注意
> 返回类型指定为 `void` 的函数不返回值，因此它不能在大多数表达式中使用。尝试以这种方式使用此类函数将导致编译器错误消息。

### 函数体

调用函数时，会执行函数体中的语句，参数的值即为调用时传入的实参。回到图 8-1 中 `power()` 函数的定义，函数体的第一行定义了 `double` 类型的变量 `result`，并将其初始化为 `1.0`。`result` 是一个自动变量，因此只存在于函数体内部。这意味着函数执行完毕后，`result` 将不复存在。

计算过程在两个 `for` 循环之一中执行，具体取决于 `n` 的值。如果 `n` 大于或等于零，则执行第一个 `for` 循环。如果 `n` 为零，则循环体根本不会执行，因为循环条件立即为 `false`。在这种情况下，`result` 保持为 `1.0`。否则，循环变量 `i` 依次取 `1` 到 `n` 的值，每次迭代都将 `result` 乘以 `x`。如果 `n` 为负数，则执行第二个 `for` 循环，该循环在每次迭代中将 `result` 除以 `x`。

在函数体内定义的变量以及所有参数都是该函数局部的。你可以在其他函数中使用相同的名称，用于完全不同的目的。在函数内定义的每个变量的作用域，从定义点开始，到包含它的代码块结束为止。此规则的唯一例外是定义为 `static` 的变量，我们将在本章后面讨论。

让我们在一个完整的程序中试试 `power()` 函数。
```cpp
// Ex8_01.cpp
// 计算幂
import std;
import std.compat;
// 计算 x 的 n 次幂的函数
double power(double x, int n)
{
    double result {1.0};
    if (n >= 0)
    {
        for (int i {1}; i <= n; ++i)
            result *= x;
    }
    else // n < 0
    {
        for (int i {1}; i <= -n; ++i)
            result /= x;
    }
    return result;
}
int main()
{
    // 计算 8 的 -3 到 +3 次幂
    for (int i {-3}; i <= 3; ++i)
        std::cout << std::format("{:10g}", power(8.0, i));
    std::cout << std::endl;
}
```

该程序产生以下输出：
```
0.00195313   0.015625     0.125        1        8        64        512
```

所有操作都在 `main()` 函数的 `for` 循环中发生。`power()` 函数被调用了七次。每次调用的第一个参数都是 `8.0`，但第二个参数依次取 `i` 的值，从 –3 到 +3。因此，输出的七个值分别对应 8^(-3)、8^(-2)、8^(-1)、8⁰、8¹、8² 和 8³。

> 提示
> 虽然自己编写 `power()` 函数很有教育意义，但标准库当然已经提供了一个。`<cmath>` 模块提供了多种 `std::pow(base, exponent)` 函数，类似于我们的版本，不同之处在于它们被设计为与所有数值参数类型都能最佳地配合使用——也就是说，不仅适用于 `double` 和 `int`，还适用于例如 `float` 和 `long`、`long double` 和 `unsigned short`，甚至非整数指数。你应该始终选择 `<cmath>` 模块中预定义的数学函数；它们几乎肯定比你自行编写的任何函数都高效和精确得多。

### 返回值

返回类型不是 `void` 的函数必须返回函数头中指定类型的值。此规则的唯一例外是 `main()` 函数，如你所知，到达其结束花括号等同于返回 `0`。不过，通常情况下，返回值在函数体内计算，并通过 `return` 语句返回，该语句结束函数，执行从调用点继续。函数体内可以有多个 `return` 语句，每个都可能返回不同的值。函数只能返回单个值这一事实看似是一个限制，但事实并非如此。返回的单个值可以是任何你想要的：一个数组、一个诸如 `std::vector<>` 的容器，甚至是一个元素本身也是容器的容器。

#### return 语句的工作原理

前面程序中的 `return` 语句将 `result` 的值返回到函数被调用的位置。`result` 变量是函数局部的，在函数执行完毕后即不复存在，那么它是如何被返回的呢？答案是，被返回的 `double` 值会自动创建一个副本，并且这个副本可供调用函数使用。`return` 语句的一般形式如下：
```cpp
return 表达式;
```
`表达式` 的计算结果必须是一个与函数头中指定的 `return` 值类型相同的值，或者可以转换为该类型。只要表达式能产生适当类型的值，它可以是任何内容。它可以包含函数调用，甚至可以包含对其所在函数的调用，正如你将在本章后面看到的那样。

如果返回类型指定为 `void`，则 `return` 语句中不能出现表达式。它必须简单地写成如下形式：
```cpp
return;
```
如果函数体中的最后一条语句执行后到达了结束花括号，这相当于执行了一个不带表达式的 `return` 语句。对于返回类型不是 `void` 的函数，这是一个错误，该函数将无法编译——当然，`main()` 函数除外。

### 函数声明

`Ex8_01.cpp` 按原样编写运行良好，但让我们尝试重新排列代码，使得 `main()` 的定义位于源文件中 `power()` 函数的定义之前。程序文件中的代码将如下所示：
```cpp
// Ex8_02.cpp
// 计算幂 - 重新排列
import std;
import std.compat;
int main()
{
    // 计算 8 的 -3 到 +3 次幂
    for (int i {-3}; i <= 3; ++i)
        std::cout << std::format("{:10g}", power(8.0, i));
    std::cout << std::endl;
}
double power(double x, int n)
{
    double result {1.0};
    if (n >= 0)
    {
        for (int i {1}; i <= n; ++i)
            result *= x;
    }
    else // n < 0
    {
        for (int i {1}; i <= -n; ++i)
            result /= x;
    }
    return result;
}
```

如果你尝试编译此代码，将不会成功。编译器遇到了问题，因为在处理 `main()` 时，`main()` 中调用的 `power()` 函数尚未定义。原因是编译器从上到下处理源文件。当然，你可以恢复为原始版本，但在某些情况下这并不能解决问题。有两个重要问题需要考虑：
- 正如你稍后将看到的，一个程序可以由多个源文件组成。在一个源文件中调用的函数的定义可能包含在另一个单独的源文件中。
- 假设你有一个函数 `A()` 调用了函数 `B()`，而 `B()` 又调用了 `A()`。如果你先放置 `A()` 的定义，它将无法编译，因为它调用了 `B()`；如果你先定义 `B()`，也会出现同样的问题，因为它调用了 `A()`。

当然，这些困难是有解决方案的。你可以通过函数原型在使用或定义函数之前声明它。

> 注意
> 相互定义的函数，比如我们刚才描述的 `A()` 和 `B()` 函数，被称为相互递归函数。我们将在本章末尾附近更详细地讨论递归。

#### 函数原型

函数原型是一条语句，它充分描述了函数，使编译器能够编译对该函数的调用。它定义了函数名、返回类型和参数列表。函数原型有时也被称为函数声明。只有当源文件中函数调用之前存在函数声明时，该函数才能被编译。函数的定义本身也充当声明，这就是为什么在 `Ex8_01.cpp` 中你不需要为 `power()` 提供函数原型的原因。

你可以为 `power()` 函数编写如下函数原型：
```cpp
double power(double x, int n);
```
如果你将函数原型放在源文件的开头，那么无论函数定义在何处，编译器都能编译代码。如果在 `main()` 的定义之前插入 `power()` 函数的原型，`Ex8_02.cpp` 就能成功编译。

前面展示的函数原型与函数头完全相同，只是末尾附加了一个分号。函数原型总是以分号结尾，但通常它不必与函数头完全一致。你可以为参数使用与函数定义中不同的名称（当然，类型不能不同）。示例如下：
```cpp
double power(double value, int exponent);
```
这样写同样有效。编译器只需要知道每个参数的类型，因此你可以省略原型中的参数名称，像这样：
```cpp
double power(double, int);
```
这样编写函数原型并没有什么特别的优点。它比带有参数名称的版本信息量少得多。如果两个函数参数类型相同，那么这样的原型就无法提供任何线索来区分哪个参数是哪个。我们建议你始终在函数原型中包含描述性的参数名称。

为源文件中定义的每个函数编写原型可能是个好主意——当然，`main()` 除外，它永远不需要原型。在文件开头附近指定原型，可以消除因函数排序不当而导致的编译器错误。同时，它也能让其他程序员对你的代码功能有一个概览。

## 向函数传递参数

准确理解参数是如何传递给函数的非常重要。这会影响你编写函数的方式，并最终影响函数的运行方式。此外，还需要避免一些陷阱。通常，函数参数在类型和顺序上应与函数定义中的参数列表相对应。在顺序方面你没有自由度，但在参数类型方面你有一些灵活性。如果你指定的函数参数类型与参数类型不匹配，那么编译器会在可能的情况下将参数隐式转换为参数类型。这种自动转换的规则与赋值语句中的自动转换规则相同。如果无法进行自动转换，编译器会报错。如果这种隐式转换可能导致精度损失，编译器通常会发出警告。此类窄化转换的例子包括从 `long` 转换为 `int`、`double` 转换为 `float`，或 `int` 转换为 `float`（另请参见第 2 章）。

参数传递给函数有两种机制：按值传递和按引用传递。我们首先解释按值传递机制。

## 按值传递

在按值传递机制中，你指定为参数的变量或常量的值实际上并不会传递给函数。相反，会创建参数的副本，并将这些副本传递给函数。图 8-2 使用 `power()` 函数对此进行了说明。

![../images/326945_6_En_8_Chapter/326945_6_En_8_Fig2_HTML.png](img/326945_6_En_8_Fig2_HTML.png)

图 8-2. 函数参数的按值传递机制

每次调用 `power()` 函数时，编译器都会安排将参数的副本存储在调用栈中的临时位置。在执行过程中，代码中对函数参数的所有引用都会映射到这些参数的临时副本。当函数执行结束时，参数的副本会被丢弃。

我们可以通过一个简单的例子来演示其效果。下面的代码调用了一个试图修改其参数的函数，当然，它失败了：

```cpp
// Ex8_03.cpp
// 未能修改函数参数的原始值
import ;
double changeIt(double value_to_be_changed);    // 函数原型
int main()
{
double it {5.0};
double result {changeIt(it)};
std::cout << "函数执行后，it = " << it
<< "\n 返回的结果是 " << result << std::endl;
}
// 尝试修改参数并返回它的函数
double changeIt(double it)
{
it += 10.0;                       // 这会修改副本
std::cout << "函数内部，it = " << it << std::endl;
return it;
}
```

该示例产生以下输出：

```
函数内部，it = 15
函数执行后，it = 5
返回的结果是 15
```

输出显示，在 `changeIt()` 函数中将 `it` 加上 `10` 对 `main()` 中的变量 `it` 没有影响。`changeIt()` 中的 `it` 变量是函数局部变量，它引用的是函数调用时传入的任何参数值的副本。当然，当 `changeIt()` 的局部变量 `it` 的值被返回时，会创建其当前值的副本，并且正是这个副本被返回给调用程序。

按值传递是参数传递给函数的默认机制。它通过防止函数修改调用函数所拥有的变量，为调用函数提供了很大的安全性。然而，有时你确实想要修改调用函数中的值。当需要时，有办法做到吗？当然有；一种方法是使用指针。

### 向函数传递指针

当函数参数为指针类型时，值传递机制仍与之前相同。然而，指针包含另一个变量的地址；指针的副本包含相同的地址，因此指向同一个变量。

如果你修改第一个 `changeIt()` 函数的定义，使其接受一个 `double*` 类型的参数，就可以将 `it` 的地址作为参数传递。当然，你还必须修改 `changeIt()` 函数体内的代码，以解引用指针参数。现在的代码如下所示：

```cpp
// Ex8_04.cpp
// 修改调用者变量的值
import ;
double changeIt(double* pointer_to_it);    // 函数原型
int main()
{
double it {5.0};
double result {changeIt(&it)};      // 现在我们传递地址
std::cout << "函数执行后，it = " << it
<< "\n 返回的结果是 " << result << std::endl;
}
// 用于修改参数并返回其值的函数
double changeIt(double* pit)
{
*pit += 10.0;             // 这会修改原始的 double 变量
std::cout << "函数内部，*pit = " << *pit << std::endl;
return *pit;
}
```

该版本的程序产生以下输出：

```
函数内部，*pit = 15
函数执行后，it = 15
返回的结果是 15
```

图 8-3 说明了其工作原理。

![../images/326945_6_En_8_Chapter/326945_6_En_8_Fig3_HTML.png](img/326945_6_En_8_Fig3_HTML.png)

图 8-3. 向函数传递指针

这个版本的 `changeIt()` 仅用于说明指针参数如何允许修改调用函数中的变量——它并非函数编写方式的典范。因为你直接修改了 `it` 的值，返回其值显得有些多余。

### 向函数传递数组

数组名本质上是一个地址，因此你可以直接使用数组名将数组的地址传递给函数。数组的地址被复制并传递给函数。这提供了几个优点：

*   首先，传递数组的地址是将数组传递给函数的一种高效方式。按值传递所有数组元素会很耗时，因为每个元素都会被复制。实际上，你无法将数组中的所有元素作为单个参数按值传递，因为每个参数代表一个单独的数据项。

*   其次，更重要的是，由于函数处理的是原始数组变量的副本而非原始变量本身，函数体内的代码可以完全将代表数组的参数视为指针来处理，包括修改其包含的地址。这意味着你可以在函数体内为数组参数充分利用指针表示法的强大功能。在我们深入探讨之前，先尝试最直接的情况——使用数组表示法处理数组参数。

以下示例包含一个计算数组元素平均值的函数：

```cpp
// Ex8_05.cpp
// 向函数传递数组
import ;
import ;          // 用于 std::size()
double average(double array[], size_t count);   // 函数原型
int main()
{
double values[] {1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0};
std::cout << "平均值 = " << average(values, std::size(values)) << std::endl;
}
// 计算平均值的函数
double average(double array[], size_t count)
{
double sum {};                       // 在此累加总和
for (size_t i {}; i < count; ++i)
sum += array[i];                   // 对数组元素求和
return sum / count;                  // 返回平均值
}
```

这会产生以下简短输出：

```
平均值 = 5.5
```

`average()` 函数可以处理包含任意数量 `double` 元素的数组。从原型可以看出，它接受两个参数：`array` 地址和元素数量的 `count`。第一个参数的类型被指定为任意数量的 `double` 类型值的数组。你可以将任何一维 `double` 类型元素数组作为参数传递给此函数，因此指定元素数量的第二个参数至关重要。该函数将依赖调用者提供正确的 `count` 参数值。无法验证其正确性，因此如果 `count` 的值大于数组长度，函数将愉快地访问数组之外的内存位置。根据此定义，由调用者负责确保这种情况不会发生。

如果你想知道，是的，你无法通过在 `average()` 函数内部使用 `sizeof` 运算符或 `std::size()` 来规避对 `count` 参数的需求。请记住，像 `array` 这样的数组参数仅存储数组的地址，而不是数组本身。因此，表达式 `sizeof(array)` 将返回包含数组*地址*的内存位置的大小，而不是整个数组的大小。使用数组参数名称调用 `std::size()` 根本无法编译，因为 `std::size()` 也无法确定数组的大小。没有数组的定义，编译器无法确定其大小。它无法仅从数组的地址做到这一点。

在 `average()` 的函数体内，计算以你期望的方式表达。这与直接在 `main()` 中编写相同计算的方式没有区别。`average()` 函数在 `main()` 的输出语句中被调用。第一个参数是数组名 `values`，第二个参数是一个求值为数组元素数量的表达式。

传递给 `average()` 的数组元素通过常规数组表示法进行访问。我们之前提到过，你也可以将传递给函数的数组视为指针，并使用指针表示法来访问元素。以下是 `average()` 在该情况下的实现方式：

```cpp
double average(double* array, size_t count)
{
double sum {};                       // 在此处累加总和
for (size_t i {}; i < count; ++i)
sum += *array++;                   // 对数组元素求和
return sum / count;                  // 返回平均值
}
```

无论从哪个角度看，这两种表示法都是完全等价的。事实上，正如你在第 5 章所见，你可以自由混合使用这两种表示法。例如，你可以对指针参数使用数组表示法：

```cpp
double average(double* array, size_t count)
{
double sum {};                       // 在此处累加总和
for (size_t i {}; i < count; ++i)
sum += array[i];                   // 对数组元素求和
return sum / count;                  // 返回平均值
}
```

这些函数定义在求值方式上实际上没有任何区别。事实上，编译器会将以下两个函数原型视为完全相同：

```cpp
double average(double array[], size_t count);
double average(double* array, size_t count);
```

我们将在后面关于函数重载的章节中再次讨论这一点。

**警告**

关于将固定大小的数组传递给函数，存在一种常见且具有潜在危险性的误解。请考虑 `average()` 函数的以下变体：

```cpp
double average10(double array[10]) /* [10] 的含义并非你所想的那样！ */
{
double sum {};                   // 在此处累加总和
for (size_t i {}; i < 10; ++i)
sum += array[i];               // 对数组元素求和
return sum / 10;                 // 返回平均值
}
```

显然，该函数的作者编写它是为了精确计算十个值的平均值；不多不少。我们建议你将 `Ex8_05.cpp` 中的 `average()` 替换为上述 `average10()` 函数，并相应更新 `main()` 中的函数调用。生成的程序应该能够正常编译和运行。那么问题出在哪里呢？问题在于该函数的签名——不幸的是，这是完全合法的 C++ 语法——会造成一种错误的预期，即编译器会强制要求只有大小恰好为十的数组才能作为参数传递给该函数。为了验证这一点，让我们看看如果将示例程序 `main()` 函数的主体改为只传递三个值会发生什么（你可以在 `Ex8_05A.cpp` 中找到生成的程序）：

```cpp
double values[] { 1.0, 2.0, 3.0 };     // 只有三个值！！！
std::cout << "Average = " << average10(values) << std::endl;
```

尽管我们现在用一个比所需十个值短得多的数组调用了 `average10()`，生成的程序仍然应该能够编译。如果你运行它，`average10()` 函数将盲目地读取超出 `values` 数组边界的内存。显然，这不会带来任何好处。程序要么崩溃，要么产生垃圾输出。

问题的根源在于，不幸的是，C++ 语言规定编译器应将以下形式的函数签名

```cpp
double average10(double array[10])
```

视为与以下两者同义：

```cpp
double average10(double array[])
double average10(double* array)
```

因此，在按值传递数组时，你绝不应使用维度说明；它只会造成错误的预期。按值传递的数组*始终*作为指针传递，并且编译器不会检查其维度。我们稍后会看到，你可以安全地将给定大小的数组通过引用传递（而非按值传递）给函数。

#### `const` 指针参数

`average()` 函数只需要访问数组元素的值；它不需要修改它们。确保函数中的代码不会无意中修改数组元素将是一个好主意。将参数类型指定为 `const` 可以实现这一点：

```cpp
double average(const double* array, size_t count)
{
double sum {};                         // 在此处累加总和
for (size_t i {}; i < count; ++i)
sum += *array++;                     // 对数组元素求和
return sum / count;                    // 返回平均值
}
```

通过添加这个 `const` 限定符，你告诉编译器验证数组元素在函数体内是否未被修改。也就是说，例如，如果你现在不小心输入了 `(*array)++` 而不是 `*array++`，编译将会失败。当然，你必须修改函数原型以反映第一个参数的新类型；请记住，指向 `const` 类型的指针与指向非 `const` 类型的指针截然不同。

将指针参数指定为 `const` 有两个后果：编译器会检查函数体内的代码，以确保你不会尝试更改所指向的值；并且它允许使用指向常量的参数来调用该函数。

**注意**

在我们最新的 `average()` 定义中，我们并没有也将函数的 `count` 参数声明为 `const`。如果像 `int` 或 `size_t` 这样的基本类型参数是按值传递的，则不需要将其声明为 `const`，至少出于同样的原因不需要。按值传递机制在调用函数时会创建参数的*副本*，因此你已经受到保护，不会在函数内部修改原始值。

尽管如此，如果变量在函数执行期间不会或不应改变，将其标记为 `const` 仍然是一个好习惯。这一通用准则适用于*任何*变量——包括在参数列表中声明的变量。出于这个原因，并且仅出于这个原因，你仍然可以考虑将 `count` 声明为 `const`。例如，这将防止你在函数体内的某处意外地编写 `++count`，而这确实可能导致灾难性的后果。但要知道，你这样做是将*一个局部副本*标记为常量，并且绝对不需要添加 `const` 来防止对原始值的更改。

#### 将多维数组传递给函数

将多维数组传递给函数相当直接。假设你定义了一个如下所示的二维数组：

```cpp
double beans[3][4] {};
```

一个假设的 `yield()` 函数的原型如下所示：

```cpp
double yield(double beans[][4], size_t count);
```

理论上，你也可以在第一个参数的类型说明中指定第一个数组维度，但最好不要这样做。编译器同样会简单地忽略它，类似于我们之前讨论的 `average10()` 函数的情况。不过，第二个数组维度的大小确实会产生预期的效果——C++ 在这方面就是这么反复无常。任何第二维度为 `4` 的二维数组都可以传递给这个函数，但第二维度为 `3` 或 `5` 的数组则不行。

让我们通过一个具体示例来尝试将二维数组传递给函数：

```cpp
// Ex8_06.cpp
// 将二维数组传递给函数
import ;
import ;          // 用于 std::size()
double yield(const double values[][4], size_t n);
int main()
{
double beans[3][4] {  { 1.0,   2.0,   3.0,   4.0},
                     { 5.0,   6.0,   7.0,   8.0},
                     { 9.0,  10.0,  11.0,  12.0}  };
std::cout << "Yield = " << yield(beans, std::size(beans))
          << std::endl;
}
// 计算总产量的函数
double yield(const double array[][4], size_t size)
{
double sum  {};
for (size_t i {}; i < size; ++i)   // 遍历行
{
  for (size_t j {}; j < std::size(array[i]); ++j) // 遍历一行中的元素
  {
    sum += array[i][j];
  }
}
return sum;
}
```

这将产生以下输出：

```
Yield = 78
```

`yield()` 函数的第一个参数被定义为一个 `const` 数组，该数组包含任意数量的行，每行有四个 `double` 类型的元素。当你调用该函数时，第一个参数是 `beans` 数组，第二个参数是数组的长度。这个长度计算的是数组中的行数。

指针表示法并不特别适用于多维数组。在指针表示法中，嵌套 `for` 循环中的语句如下所示：

```cpp
sum += *(*(array+i)+j);
```

当然，你会同意使用数组表示法计算更清晰！

**注意**

因为编译器知道 `array[i]` 的大小，你可以将 `Ex8_06` 中 `yield()` 函数的内部循环替换为基于范围的 `for` 循环，如下所示：

```cpp
for (double val : array[i])     // 遍历一行中的元素
{
  sum += val;
}
```

但是，你不能同样地将外部循环也替换为基于范围的循环，也不能在那里使用 `std::size()`。请记住，编译器无法知道 `double[][4]` 数组的第一个维度；当按值传递数组时，只有数组的第二个或更高维度可以是固定的。

# 按引用传递

你可能还记得，`引用`是另一个变量的别名。你也可以将函数参数指定为引用，在这种情况下，函数使用`按引用传递`机制来处理参数。当函数被调用时，对应于引用参数的参数不会被复制。相反，引用参数会用该参数进行初始化。因此，它成为调用函数中该参数的别名。在函数体中使用参数名的地方，都相当于直接访问调用函数中的参数值。

你可以通过在类型名后添加`&`来指定引用类型。例如，要将参数类型指定为“对`string`的引用”，你可以将类型写为`string&`。调用具有引用参数的函数与调用按值传递参数的函数并无区别。然而，使用引用可以提高处理诸如`string`类型等对象时的性能。按值传递机制会复制对象，对于长字符串来说，这既耗时又耗内存。而使用引用参数，则无需复制。

## 输入参数与输出参数

在上一节中，你了解到引用参数使函数能够修改调用函数中的参数。然而，从语法上讲，调用具有引用参数的函数与调用按值传递参数的函数是无法区分的。这使得在不会修改参数的函数中使用对`const`的引用参数尤为重要。因为函数不会更改对`const`的引用参数，所以编译器将允许传入`const`和非`const`参数。但对于非`const`的引用参数，只能提供非`const`参数。

让我们在一个从文本中提取单词的新版本`Ex7_06.cpp`中研究使用引用参数的效果：

```cpp
// Ex8_08.cpp
// 使用引用参数
import ;
import ;
import ;
import ;
using std::string;
using std::vector;
void find_words(vector& words, const string& str, const string& separators);
void list_words(const vector& words);
int main()
{
std::string text;         // 要搜索的字符串
std::cout  words;                 // 找到的单词
find_words(words, text, separators);
list_words(words);
}
void find_words(vector& words, const string& text, const string& separators)
{
size_t start {text.find_first_not_of(separators)};    // 第一个单词的起始索引
while (start != string::npos)                         // 查找单词
{
size_t end = text.find_first_of(separators, start + 1);  // 查找单词结尾
if (end == string::npos)                            // 找到了分隔符？
end = text.length();                              // 没有，则设置为文本末尾
words.push_back(text.substr(start, end - start));    // 存储单词
start = text.find_first_not_of(separators, end + 1); // 查找下一个单词的第一个字符
}
}
void list_words(const vector& words)
{
std::cout 15}", word);
if (!(++count % 5))
std::cout << std::endl;
}
std::cout << std::endl;
}
```

输出与`Ex7_06.cpp`相同。示例如下：

```
Enter some text terminated by *:
Never judge a man until you have walked a mile in his shoes.
Then, who cares? He is a mile away and you have his shoes!*
Your string contains the following 26 words:
Never          judge              a            man          until
you           have         walked              a           mile
in            his          shoes           Then            who
cares             He             is              a           mile
away            and            you           have            his
shoes
```

现在除了`main()`之外还有两个函数：`find_words()`和`list_words()`。请注意，这两个函数中的代码与`Ex7_06.cpp`中`main()`的代码相同。将程序划分为三个函数使其更易于理解，并且不会显著增加代码行数。

`find_words()`函数查找由第二个参数标识的字符串中的所有单词，并将它们存储在由第一个参数指定的`vector`中。第三个参数是一个包含单词分隔符字符的`string`对象。

`find_words()`的第一个参数是一个引用，这避免了复制`vector<string>`对象。但更重要的是，它是一个对`非` `const vector<>`的引用，这允许我们从函数内部向`vector`添加值。因此，这样的参数有时被称为`输出参数`，因为它用于收集函数的输出。其值纯粹用作输入的参数则被称为`输入参数`。

> 提示
> 
> 原则上，参数既可以作为输入参数，也可以作为输出参数。这种参数被称为`输入-输出参数`。拥有此类参数的函数会以某种方式先读取该参数，利用这个输入产生一些输出，然后将结果存回同一个参数。不过，通常最好避免使用输入-输出参数，即使这意味着需要为函数增加一个额外参数。如果每个参数只服务于单一目的——参数要么是输入，要么是输出，而非两者兼具——代码往往会更容易理解。

`find_words()`函数不会修改传递给第二个和第三个参数的值。换句话说，这两个都是输入参数，因此绝不应通过指向非常量的引用来传递。指向非常量的引用参数应保留给需要修改原始值的情况——即用于输出参数。对于输入参数，主要只剩下两个候选方式：通过指向常量的引用传递，或通过值传递。由于`string`对象否则会被复制，唯一合乎逻辑的结论是将两个输入参数都声明为`const string&`。

事实上，如果你将`find_words()`的第三个参数声明为指向非常量`string`的引用，代码甚至无法编译。不妨亲自尝试一下。原因在于`main()`函数调用中的第三个参数`separators`是一个`const string`对象。你不能将`const`对象作为参数传递给指向非常量的引用参数。也就是说，你可以将非常量参数传递给指向常量的引用参数，但绝不能反过来。简而言之，`T`类型的值可以传递给`T&`和`const T&`引用，而`const T`类型的值只能传递给`const T&`引用。这完全合乎逻辑。如果你有一个允许修改的值，将其传递给一个不会修改它的函数并无害处——不修改允许修改的东西是可以的。反之则不成立：如果你有一个`const`值，最好不要允许将其传递给可能修改它的函数！

最后，`list_words()`的参数是指向常量的引用，因为它也是一个输入参数。该函数仅访问参数，不会改变它。

> 提示
> 
> 输入参数通常应为指向常量的引用。只有较小的值，尤其是基本类型的值，才应通过值传递。仅对输出参数使用指向非常量的引用，即便如此，也应经常考虑返回一个值。我们很快将学习如何从函数返回值。

## 通过引用传递数组

乍一看，对于数组而言，通过引用传递似乎没什么好处。毕竟，如果你按值传递数组，数组元素本身并不会被复制。相反，复制的是指向数组第一个元素的指针。传递数组也允许你修改原始数组的值——当然，除非你添加了`const`。那么，这肯定已经涵盖了通常归因于按引用传递的两个优点：不复制以及可能修改原始值？

虽然这确实没错，但你之前已经发现了按值传递数组的主要限制，即无法在函数签名中指定数组的第一维，至少无法让编译器强制只将恰好该大小的数组传递给函数。不过，一个鲜为人知的事实是，你可以通过按引用传递数组来实现这一点。

为了说明，我们邀请你再次将`Ex8_05.cpp`中的`average()`函数替换为`average10()`函数，但这次使用以下变体：

```cpp
double average10(const double (&array)[10])  /* 只能传递长度为 10 的数组！ */
{
double sum {};                    // 在此处累加总和
for (size_t i {}; i < 10; ++i)
sum += array[i];                // 对数组元素求和
return sum / 10;                  // 返回平均值
}
```

如你所见，通过引用传递数组的语法稍微复杂一些。原则上可以从参数类型中省略`const`，但这里更倾向于保留，因为你不会在函数体内修改数组的值。不过，`&array`周围的额外括号是必需的。没有它们，编译器将不再将参数类型解释为指向`double`数组的引用，而是解释为指向`double`的引用数组。由于C++不允许引用数组，这会导致编译错误：

```cpp
double average10(const double& array[10])  // 错误：不允许使用 double& 数组
```

有了我们改进后的`average10()`版本，编译器确实符合预期。尝试传递任何不同长度的数组现在应该会如预期那样导致编译错误：

```cpp
double values[] { 1.0, 2.0, 3.0 };      // 只有三个值！！！
std::cout << "Average = " << average10(values) << std::endl;    // 错误...
```

此外，请注意，如果你通过引用传递固定大小的数组，它`可以`用作`sizeof()`、`std::size()`和基于范围的`for`循环等操作的输入。这对于按值传递的数组是不可能的。你可以利用这一点来消除`average10()`函数体中出现的两处`10`：

```cpp
double average10(const double (&array)[10])
{
double sum {};                    // 在此处累加总和
for (double val : array)
sum += val;                     // 对数组元素求和
return sum / std::size(array);    // 返回平均值
}
```

> 提示
> 
> 你已经在第5章中看到了处理固定长度数组的更现代替代方案：`std::array<>`。使用此类型的值，你可以同样安全地通过引用传递固定大小的数组，而无需记住传递普通固定大小数组的棘手语法：
> 
> ```cpp
> double average10(const std::array& values)
> ```
> 
> 在第9章中，我们将解释一个可能更好的替代方案，即`std::span<double, 10>`。

我们为你提供了该程序的三个变体：`Ex8_09A`（使用按引用传递）、`Ex8_09B`（消除了魔法数字）和`Ex8_09C`（展示`std::array<>`的用法）。

# 默认参数值

在许多情况下，为一个或多个函数参数提供默认参数值会非常有用。这允许你仅在需要与默认值不同的参数值时，才指定一个参数值。一个简单的例子是输出标准错误消息的函数。大多数情况下，默认消息就足够了，但偶尔也需要替代消息。你可以通过在函数原型中指定默认参数值来实现这一点。你可以像这样定义一个输出消息的函数：

```cpp
void show_error(std::string message)
{
std::cout << message << std::endl;
}
```

你可以像这样指定默认参数值：

```cpp
void show_error(std::string message = "Program Error");
```

如果两者是分开的，你需要在函数原型中指定默认值，而不是在函数定义中。原因在于，在解析函数调用时，编译器需要知道给定数量的参数是否可接受。

要输出默认消息，你可以在不提供相应参数的情况下调用此类函数：

```cpp
show_error();       // 输出 "Program Error"
```

要输出特定消息，你需要指定参数：

```cpp
show_error("Nothing works!");
```

在前面的例子中，参数是按值传递的。当然，你也可以以相同的方式为通过引用传递到`const`的参数指定默认值：

```cpp
void show_error(const std::string& message = "Program Error");  // 更好...
```

根据你在上一节中学到的知识，对于引用到非`const`的参数，如果隐式转换需要创建临时对象（就像我们的例子一样），那么为其指定默认值是非法的，这应该不足为奇。因此，以下代码不应编译通过：

```cpp
void show_error(std::string& message = "Program Error"); /* 无法编译 */
```

指定默认参数值可以使函数更易于使用。当然，你并不局限于只有一个带默认值的参数。

> 注意
> 
> 我们将在第9章中进一步讨论字符串字面量到临时`string`对象的隐式参数转换。剧透警告：引用到`const`的`string`参数的性能通常不是最优的，正是因为它们有时需要创建此类临时`string`对象。

### 多个默认参数值

所有具有默认值的函数参数必须一起放在参数列表的末尾。当在函数调用中省略一个参数时，列表中所有后续参数也必须被省略。因此，具有默认值的参数应该按照从最不可能被省略到最可能被省略的顺序排列在末尾。这些规则对于编译器能够处理函数调用是必要的。

让我们编造一个具有多个默认参数值的函数示例。假设你编写了一个函数来显示一个或多个数据值，每行显示若干个，如下所示：

```cpp
void show_data(const int data[], size_t count, const std::string& title,
size_t width, size_t perLine)
{
std::cout << title << std::endl;    // 显示标题
// 输出数据值
for (size_t i {}; i < count; ++i)
{
std::cout << std::format("{:{}}", data[i], width); // 显示一个数据项
if ((i+1) % perLine == 0)                          // 每 perLine 个值后换行
std::cout << '\n';
}
std::cout << std::endl;
}
```

`data` 参数是要显示的值的数组，`count` 表示有多少个值。第三个参数类型为 `const std::string&`，指定了要作为输出标题的字符串。第四个参数决定了每个项目的字段宽度，最后一个参数是每行的数据项数量。这个函数有很多参数。这显然是使用默认参数值的任务！下面是一个例子：

```cpp
// Ex8_11.cpp
// 使用多个默认参数值
import ;
import ;
import ;
// 函数原型，包含参数的默认值
void show_data(const int data[], size_t count = 1,
const std::string& title = "Data Values",
size_t width = 10, size_t perLine = 5);
int main()
{
int samples[] {1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12};
int dataItem {-99};
show_data(&dataItem);
dataItem = 13;
show_data(&dataItem, 1, "Unlucky for some!");
show_data(samples, std::size(samples));
show_data(samples, std::size(samples), "Samples");
show_data(samples, std::size(samples), "Samples", 6);
show_data(samples, std::size(samples), "Samples", 8, 4);
}
```

`Ex8_11.cpp` 中 `show_data()` 的定义可以取自本节前面的内容。以下是输出结果：

```
Data Values

Unlucky for some!

Data Values
1         2         3         4         5
6         7         8         9        10
11        12
Samples
1         2         3         4         5
6         7         8         9        10
11        12
Samples
1     2     3     4     5
6     7     8     9    10
11    12
Samples
1       2       3       4
5       6       7       8
9      10      11      12
```

`show_data()` 的原型为除第一个参数外的所有参数指定了默认值。你有五种方式调用此函数：你可以指定所有五个参数，或者可以省略最后一个、最后两个、最后三个或最后四个参数。只要你对其余参数的默认值满意，你可以只提供第一个参数来输出单个数据项。

请记住，你只能省略列表末尾的参数；不允许省略第二个和第五个参数。下面是一个错误示例：

```cpp
show_data(samples, , "Samples",  15);                // 错误！
```

## main() 的参数

你可以定义 `main()` 使其接受程序执行时在命令行上输入的参数。你可以为 `main()` 指定的参数是标准化的；你可以定义不带参数的 `main()`，也可以以下列形式定义 `main()`：

```cpp
int main(int argc, char* argv[])
{
// main() 的代码...
}
```

第一个参数 `argc` 是在命令行上找到的字符串参数的数量。由于历史原因，它的类型是 `int`，而不是你可能期望的不能为负数的参数类型 `size_t`。第二个参数 `argv` 是一个指向命令行参数的指针数组，包括程序名。数组类型意味着所有命令行参数都以 C 风格字符串的形式接收。用于调用程序的程序名通常记录在 `argv` 的第一个元素 `argv[0]` 中。^(¹⁹) `argv` 中的最后一个元素 (`argv[argc]`) 始终是 `nullptr`，因此 `argv` 中的元素数量将是 `argc + 1`。我们将给出几个例子来阐明这一点。假设要运行程序，你只在命令行上输入程序名：

```
Myprog
```

在这种情况下，`argc` 将为 `1`，并且 `argv[]` 包含两个元素。第一个是字符串 `"Myprog"` 的地址，第二个将是 `nullptr`。

假设你输入以下内容：

```
Myprog  2 3.5  "Rip Van Winkle"
```

现在 `argc` 将为 `4`，并且 `argv` 将有五个元素。前四个元素将是指向字符串 `"Myprog"`、`"2"`、`"3.5"` 和 `"Rip Van Winkle"` 的指针。第五个元素 `argv[4]` 将是 `nullptr`。

如何处理命令行参数完全取决于你。以下程序展示了如何访问命令行参数：

```cpp
// Ex8_12.cpp
// 列出其命令行参数的程序
import ;
int main(int argc, char* argv[])
{
for (int i {}; i < argc; ++i)
std::cout << argv[i] << std::endl;
}
```

这将列出命令行参数，包括程序名。命令行参数可以是任何内容——例如，文件复制程序的文件名，或在联系人文件中搜索的人员姓名。它们可以是程序启动时输入的任何有用信息。

## 从函数返回值

众所周知，你可以从函数返回任意类型的值。当返回基本类型的值时，这相当简单直接，但在返回指针或引用时，则存在一些陷阱。

### 返回指针

当从函数返回指针时，该指针必须包含 `nullptr` 或一个在调用函数中仍然有效的地址。换句话说，指针所指向的变量在返回调用函数后必须仍然在作用域内。这意味着以下绝对规则：

**注意**

*永远不要*从函数返回自动分配在栈上的局部变量的地址。

假设你定义了一个函数，该函数返回两个参数值中较大者的地址。这可以用于赋值语句的左侧，以便你可以修改包含较大值的变量，例如像这样的语句：

```cpp
*larger(value1, value2) = 100;   // 将较大的变量设置为 100
```

在实现这个功能时，你很容易误入歧途。下面是一个无法正常工作的实现：

```cpp
int* larger(int a, int b)
{
if (a > b)
return &a;      // 错误！
else
return &b;      // 错误！
}
```

很容易看出问题所在：`a` 和 `b` 是函数内部的局部变量。参数值被复制到局部变量 `a` 和 `b` 中。当你返回 `&a` 或 `&b` 时，这些地址上的变量在调用函数中已不再存在。编译这段代码时，编译器通常会给出警告。

你可以将参数指定为指针：

```cpp
int* larger(int* a, int* b)
{
if (*a > *b)
return a;   // 正确
else
return b;   // 正确
}
```

如果这样做，不要忘记解引用指针。之前的条件 `(a > b)` 仍然可以编译，但这样比较的就不是值本身了，而是比较存储这些值的内存位置的*地址*。你可以用以下语句调用该函数：

```cpp
*larger(&value1, &value2) = 100;  // 将较大的变量设置为 100
```

一个返回两个值中较大者地址的函数并不是特别有用，但让我们考虑一些更实际的情况。假设我们需要一个程序来归一化一组 `double` 类型的值，使它们都位于 `0.0` 到 `1.0`（包含边界）之间。为了归一化这些值，我们可以先从中减去最小值，使它们都变为非负数。两个函数将对此有所帮助，一个用于查找最小值，另一个用于按任意给定值调整数值。以下是第一个函数的定义：

```cpp
const double* smallest(const double data[], size_t count)
{
if (!count) return nullptr;     // 空数组中没有最小值
size_t index_min {};
for (size_t i {1}; i  data[i])
index_min = i;
return &data[index_min];
}
```

你应该不难理解这里发生了什么。最小值的索引存储在 `index_min` 中，它被任意初始化为指向第一个数组元素。循环将 `index_min` 处的元素值与每个其他元素进行比较，当某个元素更小时，其索引被记录在 `index_min` 中。该函数返回数组中最小值的地址。返回索引可能更合理，但我们是在演示指针返回值等内容。第一个参数是 `const`，因为该函数不会修改数组。使用这个 `const` 参数，你必须将返回类型指定为 `const`。编译器不允许你返回一个指向 `const` 数组元素的非 `const` 指针。

一个按给定量调整数组元素值的函数如下所示：

```cpp
double* shift_range(double data[], size_t count, double delta)
{
for (size_t i {}; i < count; ++i)
data[i] += delta;
return data;
}
```

该函数将第三个参数的值加到每个数组元素上。返回类型可以是 `void`，这样它就不返回任何内容，但返回 `data` 的地址允许该函数作为接受数组的另一个函数的参数使用。当然，该函数仍然可以在不存储或以其他方式使用返回值的情况下被调用。

你可以将这段代码与之前的函数结合使用，来调整数组 `samples` 中的值，使所有元素都变为非负数：

```cpp
const size_t count {std::size(samples)};  // 元素数量
shift_range(samples, count, -(*smallest(samples, count))); // 减去最小值
```

`shift_range()` 的第三个参数调用了 `smallest()`，该函数返回一个指向最小元素的指针。表达式对该值取负，因此 `shift_range()` 将从每个元素中减去最小值，从而实现我们的目标。现在 `samples` 中的元素范围是从零到某个正的上限。要将这些值映射到 `0` 到 `1` 的区间，我们需要将每个元素除以最大值。我们首先需要一个函数来查找最大值：

```cpp
const double* largest(const double data[], size_t count)
{
if (!count) return nullptr;    // 空数组中没有最大值
size_t index_max {};
for (size_t i {1}; i < count; ++i)
if (data[index_max] < data[i])
index_max = i;
return &data[index_max];
}
```

这个函数的工作原理与 `smallest()` 基本相同。我们可以使用一个函数，通过除以给定值来缩放数组元素：

```cpp
double* scale_range(double data[], size_t count, double divisor)
{
if (!divisor) return data;     // 除数为零时不做任何操作
for (size_t i {}; i < count; ++i)
data[i] /= divisor;
return data;
}
```

除以零将是一场灾难，因此当第三个参数为零时，该函数直接返回原始数组。我们可以将此函数与 `largest()` 结合使用，将当前范围从 `0` 到某个最大值的元素缩放到 `0` 到 `1` 的区间：

```cpp
scale_range(samples, count, *largest(samples, count));
```

当然，用户可能更希望有一个能直接归一化数组值的函数，从而避免陷入繁琐的细节：

```cpp
double* normalize_range(double data[], size_t count)
{
shift_range(data, count, -(*smallest(data, count)));
return scale_range(data, count, *largest(data, count));
}
```

让我们看看它在实践中是否有效：

```cpp
// Ex8_13.cpp
// 返回指针
import ;
import ;
import ;        // 用于 std::size()
import ;
void show_data(const double data[], size_t count = 1,
const std::string& title = "Data Values",
size_t width = 10, size_t perLine = 5);
const double* largest(const double data[], size_t count);
const double* smallest(const double data[], size_t count);
double* shift_range(double data[], size_t count, double delta);
double* scale_range(double data[], size_t count, double divisor);
double* normalize_range(double data[], size_t count);
int main()
{
double samples[] {
11.0,  23.0,  13.0,  4.0,
57.0,  36.0, 317.0, 88.0,
9.0, 100.0, 121.0, 12.0
};
const size_t count{std::size(samples)};              // 样本数量
show_data(samples, count, "Original Values");        // 输出原始值
normalize_range(samples, count);                     // 归一化值
show_data(samples, count, "Normalized Values", 12);  // 输出归一化后的值
}
// 输出 double 类型数组
void show_data(const double data[], size_t count,
const std::string& title, size_t width, size_t perLine)
{
std::cout << title << std::endl;  // 显示标题
// 输出数据值
for (size_t i {}; i < count; ++i)
{
// 显示一个数据项（使用动态字段宽度：参见第 7 章）
std::cout << std::format("{:{}.6g}", data[i], width);
if ((i + 1) % perLine == 0)     // 每显示 perLine 个值后换行
std::cout << '\n';
}
std::cout << std::endl;
}
```

如果你编译并运行此示例，并包含前面展示的 `largest()`、`smallest()`、`shift_range()`、`scale_range()` 和 `normalize_range()` 的定义，你应该会得到以下输出：

```
Original Values
11        23        13         4        57
36       317        88         9       100
121        12
Normalized Values
0.0223642   0.0607029    0.028754           0    0.169329
0.102236           1    0.268371   0.0159744    0.306709
0.373802   0.0255591
```

输出表明结果符合要求。`main()` 中的最后两条语句可以合并为一条，方法是将 `normalize_range()` 返回的地址作为第一个参数传递给 `show_data()`：

```cpp
show_data(normalize_range(samples, count), count, "Normalized Values", 12);
```

这样更简洁，但显然并没有更清晰。

### 返回引用

从函数返回指针很有用，但也可能带来问题。指针可以为空，解引用 `nullptr` 通常会导致程序失败。解决方案，正如你从本节标题中肯定已经猜到的那样，是返回一个*引用*。引用是另一个变量的别名，因此我们可以为引用陈述以下黄金法则：

> **注意**
> *永远不要*返回函数中自动局部变量的引用。

通过返回引用，你可以将对该函数的调用放在赋值操作的左侧。事实上，从函数返回引用是使函数能够（无需解引用）用于赋值操作左侧的唯一方法。

假设你像这样编写一个 `larger()` 函数：

```
std::string& larger(std::string& s1, std::string& s2)
{
    return s1 > s2? s1 : s2;      // 返回较大字符串的引用
}
```

返回类型是“对 `string` 的引用”，参数是对非 `const` 值的引用。因为你想要返回一个指向其中一个参数的非 `const` 引用，所以不能将参数指定为 `const`。

你可以使用该函数来更改两个参数中较大的那个，如下所示：

```
std::string str1 {"abcx"};
std::string str2 {"adcf"};
larger(str1, str2) = "defg";
```

由于参数不是 `const`，你不能使用字符串字面量作为参数；编译器不允许这样做。对非 `const` 的引用参数允许修改值，而修改常量是编译器不会明知故犯的事情。如果你将参数设为 `const`，则不能使用非 `const` 引用作为返回类型。

我们现在不打算详细研究使用引用返回类型的扩展示例，但可以确定的是，你很快就会再次遇到它们。正如你将发现的，当你使用类创建自己的数据类型时，引用返回类型变得至关重要。

### 返回值与输出参数

现在你已经了解了函数将结果传回调用方的两种方式：返回一个值，或将值放入输出参数中。在 `Ex8_08` 中，你遇到了后者的一个示例：

```
void find_words(vector<string>& words, const string& str, const string& separators);
```

然而，声明此函数的另一种方式如下：

```
vector<string> find_words(const string& str, const string& separators);
```

当你的函数输出一个对象时，你当然不希望这个对象被复制，尤其是当复制该对象的代价很高时，例如一个字符串向量。在 C++11 之前，推荐的方法主要是使用输出参数。这是确保从函数返回 `vector<>` 时，`vector<>` 中的所有 `string` 都不会被复制的唯一方法。然而，这一建议在 C++11 中发生了巨大变化：

> **提示**
> 在现代 C++ 中，通常应优先选择返回值而非输出参数。这会使函数签名和调用更易于阅读。参数用于输入，所有输出都通过返回值传递。实现这一点的机制称为*移动语义*，将在第 18 章详细讨论。简而言之，移动语义确保返回管理动态分配内存的对象（如 `vector` 和 `string`）时，不再涉及复制该内存，因此代价非常低。值得注意的例外是数组或包含数组的对象，例如 `std::array<>`。对于这些情况，仍然最好使用输出参数。

### 返回类型推导

就像你可以让编译器从变量的初始化中推导其类型一样，你也可以让编译器从函数定义中推导其返回类型。例如，你可以编写以下代码：

```
auto getAnswer() { return 42; }
```

根据这个定义，编译器将推导出 `getAnswer()` 的返回类型是 `int`。当然，对于像 `int` 这样简短的类型名，使用 `auto` 意义不大。实际上，它甚至多了一个需要输入的字母。但稍后你会遇到更冗长的类型名（迭代器是一个经典例子）。对于这些类型，类型推导可以节省你的时间。或者，你可能希望函数返回与某个其他函数相同的类型，并且出于某种原因，你不想去查找该类型是什么或将其完整写出。通常，这里适用的考虑因素与使用 `auto` 声明变量时相同。如果从上下文中可以清楚知道类型是什么，或者确切的类型名对于代码的清晰度不那么重要，那么返回类型推导就很实用。

> **注意**
> 返回类型推导另一个实用的场景是指定函数模板的返回类型。你将在第 10 章中了解这一点。

编译器甚至可以推导出包含多个 `return` 语句的函数的返回类型，前提是这些语句的表达式求值结果类型完全相同。也就是说，不会执行隐式转换，因为编译器无法决定要推导出哪个不同的类型。例如，考虑以下函数，它以另一个字符串的形式获取字符串的第一个字母：

```
auto getFirstLetter(const std::string& text) // 函数用于获取第一个字母，
{                                            // 不是作为 char，而是作为另一个字符串
    if (text.empty())
        return " ";                  // 推导出的类型：const char*
    else
        return text.substr(0, 1);    // 推导出的类型：std::string
}
```

这将无法编译。编译器发现一个 `return` 语句返回了 `const char*` 类型的值，另一个返回了 `std::string` 类型的值。编译器无法决定为返回类型选择这两个类型中的哪一个。要使此定义能够编译，你的选择包括：

*   将函数中的 `auto` 替换为 `std::string`。这将允许编译器为你执行必要的类型转换。
*   将第一个 `return` 语句替换为 `return std::string{" "}`。然后编译器将推导出 `std::string` 作为返回类型。

> **警告**
> 不要将第二个 `return` 语句替换为 '`return text.substr(0,1).c_str()`'。诚然，这会使代码编译通过：因为 `c_str()` 返回一个 `const char*` 指针，编译器会愉快地为 `getFirstLetter()` 推导出 `const char*` 作为返回类型。但是，`c_str()` 返回的指针将指向一个临时对象的内容——这个临时对象在 `getFirstLetter()` 返回的那一刻就被销毁了。如果我们完整地写出这个有缺陷的 `return` 语句，问题会更加明显：

```
else {
    std::string substring = text.substr(0, 1);  // 临时（局部）变量
    return substring.c_str();    /* 永远不要返回指向局部变量的指针！ */
}
```

请注意，使用 `data()` 代替 `c_str()` 也会遇到同样的问题（这两个成员函数是等价的）。因此，我们可以将之前的建议概括如下：永远不要返回指向或引用自动局部变量或临时对象的指针或引用。

如果你希望返回类型是引用，则需要小心处理返回类型推导。假设你使用 `auto` 推导的返回类型来编写前面展示的 `larger()` 函数：

```
auto larger(std::string& s1, std::string& s2)
{
    return s1 > s2? s1 : s2;    // 返回对较大字符串的引用
}
```

在这种情况下，编译器将推导出 `std::string` 作为返回类型，而不是 `std::string&`。也就是说，返回的是一个副本，而不是引用。如果你希望为 `larger()` 返回一个引用，你的选择包括：

*   像之前一样显式指定 `std::string&` 返回类型。
*   使用 `auto&` 代替 `auto`。这样返回类型将始终是引用。

虽然讨论 C++ 类型推导的所有细节和复杂性超出了我们的范围，但好消息是，一条简单的规则涵盖了大多数情况：

> **警告**
> `auto` 永远不会推导出引用类型，总是推导出值类型。这意味着即使你将一个引用赋值给 `auto`，该值仍然会被复制。此外，这个副本不会是 `const` 的，除非你显式使用 `const auto`。要让编译器推导出引用类型，你可以使用 `auto&` 或 `const auto&`。

当然，这条规则并非特定于返回类型推导。如果你对局部变量使用 `auto`，同样适用：

```
std::string test = "Your powers of deduction never cease to amaze me";
const std::string& ref_to_test = test;
auto auto_test = ref_to_test;
```

在上面的代码片段中，`auto_test` 的类型是 `std::string`，因此包含 `test` 的一个副本。与 `ref_to_test` 不同，这个新副本也不再是 `const` 的。

### 静态变量

在迄今为止所见的函数中，函数体内部不会在两次执行之间保留任何信息。假设你想统计一个函数被调用了多少次，该如何实现？一种方法是在文件作用域定义一个变量，并在函数内部递增它。但这样做有一个潜在问题：文件中的*任何*函数都能修改该变量，因此你无法确保它只在应该被递增时才被递增。

更好的解决方案是在函数体内将变量定义为 `static`。在函数内部定义的 `static` 变量会在其定义首次执行时被创建，随后一直存在直到程序终止。这意味着你可以将值从一次函数调用传递到下一次。要将变量指定为静态变量，只需在定义中的类型名前加上 `static` 关键字。来看这个简单示例：

```
unsigned int nextInteger()
{
    static unsigned int count {0};
    return ++count;
}
```

当以 `static` 开头的语句首次执行时，`count` 被创建并初始化为 `0`。后续执行该语句不会产生任何额外效果。此函数随后递增静态变量 `count` 并返回递增后的值。因此，第一次调用该函数时返回 `1`，第二次返回 `2`。每次调用函数时，它都会返回一个比前一次大 1 的整数。`count` 仅在第一次调用函数时被创建并初始化一次，后续调用只是递增 `count` 并返回结果值。`count` 在程序执行期间一直存在。

你可以将任何类型的变量指定为 `static`，并且可以用静态变量来存储任何需要在函数调用间保留的信息。例如，你可能想记住上一次读取的文件记录编号，或者之前参数中的最大值。

如果你没有初始化静态变量，它会被默认零初始化。因此，在前面的示例中，你可以省略 `{0}` 初始化，结果仍然相同。但要注意，这种零初始化不会发生在常规局部变量上。如果你不初始化它们，它们将包含垃圾值。

### 函数重载

你经常会发现需要两个或更多功能基本相同、但参数类型不同的函数。`Ex8_13.cpp` 中的 `largest()` 和 `smallest()` 函数就是典型例子。你可能希望这些操作能处理不同类型的数组，如 `int[]`、`double[]`、`float[]`，甚至 `string[]`。理想情况下，所有这些函数都应具有相同的名称 `largest()` 或 `smallest()`。函数重载使这成为可能。

函数重载允许程序中的多个函数拥有相同名称，只要它们的参数列表互不相同即可。本章前面已经学过，编译器通过函数的*签名*（即函数名与参数列表的组合）来识别函数。重载函数具有相同的名称，因此每个重载函数的签名必须仅通过参数列表来区分。这使得编译器能够根据参数列表为每个函数调用选择正确的函数。如果满足以下至少一个条件，则两个同名函数是不同的：

*   函数具有不同数量的参数。
*   至少有一对对应参数的类型不同。

> **注意**
> 函数的返回类型不属于函数签名的一部分。为了决定使用哪个重载函数，编译器只查看函数参数的数量和类型。如果你声明了两个同名且参数列表相同但返回类型不同的函数，程序将无法编译。

以下是一个使用 `largest()` 函数重载版本的示例：

```
// Ex8_14.cpp
// 函数重载
import <iostream>;
import <vector>;
import <string>;
// 函数原型
double largest(const double data[], size_t count);
double largest(const std::vector<double>& data);
int largest(const std::vector<int>& data);
std::string largest(const std::vector<std::string>& words);
// int largest(const std::vector<std::string>& words);
/* 上述函数重载无法编译：重载函数
   必须在返回类型之外有更多差异！ */
int main()
{
    double array[] {1.5, 44.6, 13.7, 21.2, 6.7};
    std::vector<int> numbers {15, 44, 13, 21, 6, 8, 5, 2};
    std::vector<double> data{3.5, 5, 6, -1.2, 8.7, 6.4};
    std::vector<std::string> names {"Charles Dickens", "Emily Bronte",
        "Jane Austen", "Henry James", "Arthur Miller"};

    std::cout << "The largest of array is "
              << largest(array, std::size(array)) << std::endl;
    std::cout << "The largest of numbers is "
              << largest(numbers) << std::endl;
    std::cout << "The largest of data is "
              << largest(data) << std::endl;
    std::cout << "The largest of names is "
              << largest(names) << std::endl;
}

// 返回 double 数组中最大的元素
double largest(const double data[], size_t count)
{
    double max {data[0]};
    for (size_t i {1}; i < count; ++i)
        if (max < data[i]) max = data[i];
    return max;
}

// 返回 vector<double> 中最大的元素
double largest(const std::vector<double>& data)
{
    double max {data[0]};
    for (auto value : data)
        if (max < value) max = value;
    return max;
}

// 返回 vector<int> 中最大的元素
int largest(const std::vector<int>& data)
{
    int max {data[0]};
    for (auto value : data)
        if (max < value) max = value;
    return max;
}

// 返回 vector<string> 中最大的元素
std::string largest(const std::vector<std::string>& words)
{
    std::string max_word {words[0]};
    for (const auto& word : words)
        if (max_word < word) max_word = word;
    return max_word;
}
```

这将产生以下输出：

```
The largest of array is 44.6
The largest of numbers is 44
The largest of data is 8.7
The largest of names is Jane Austen
```

编译器根据参数列表选择在 `main()` 中调用的 `largest()` 版本。每个版本的函数都有唯一的签名，因为参数列表不同。需要注意的是，接受 `vector<T>` 参数的参数是引用类型。如果不指定为引用，vector 对象将按值传递，从而被复制。对于包含大量元素的 vector，这可能会很昂贵。数组类型的参数则不同，这种情况下只传递数组的地址，因此它们不需要是引用类型。

> **注意**
> 你是否对 `Ex8_14.cpp` 中多个 `largest()` 函数除了类型不同外实现完全相同感到困扰？如果是，那很好。优秀的程序员应该始终警惕重复编写相同代码——不仅仅是因为程序员都很懒。稍后我们将称之为*代码重复*，并解释除了需要大量输入之外，这样做还有其他缺点。要避免这种特定类型的重复（即多个函数执行相同任务但参数类型不同），你需要使用函数模板。你将在第 10 章学习函数模板。

#### 重载与指针参数

指向不同类型的指针是不同的，因此以下原型声明了不同的重载函数：

```
int largest(int* pValues, size_t count);    // 原型 1
int largest(float* pValues, size_t count);  // 原型 2
```

注意，`int*` 类型的参数与 `int[]` 类型的参数处理方式相同。因此，以下原型声明了与原型 1 相同的函数：

```
int largest(int values[], size_t count);    // 与原型 1 签名相同
```

无论使用哪种参数类型，参数都是一个地址，因此无法区分。事实上，你可能还记得之前的内容，即使是以下原型也声明了相同的函数：

```
int largest(int values[100], size_t count); // 与原型 1 签名相同
```

因为编译器会完全忽略这种数组维度说明，我们之前认为这种形式具有危险的误导性，并建议你永远不要使用它。如果你确实需要指定维度，推荐的做法是使用 `std::array<>` 或通过引用传递数组。

## 重载与引用参数

在重载带有引用参数的函数时需要格外小心。你不能用一个参数类型为 `data_type` 的函数来重载另一个参数类型为 `data_type&` 的函数。编译器无法根据实参确定你想要调用哪个函数。以下原型说明了这个问题：

```
void do_it(std::string number);   // 这两个函数无法区分...
void do_it(std::string& number);  // ...因为实参类型相同
```

假设你编写了以下语句：

```
std::string word {"egg"};
do_it(word);                      // 调用哪个？？？
```

第二条语句可以调用任意一个函数。编译器无法确定应该调用 `do_it()` 的哪个版本。因此，你不能基于一个版本的参数是给定类型而另一个版本是该类型的引用这一条件来区分重载函数。

当你重载了一个函数，其中一个版本的参数类型为 `type1`，另一个版本的参数是对 `type2` 的引用时，你也应该保持警惕——即使 `type1` 和 `type2` 是不同的类型。调用哪个函数取决于你使用的实参类型，但可能会得到一些令人惊讶的结果。让我们通过一个例子来探讨一下：

```
// Ex8_15.cpp
// 重载带有引用参数的函数
import ;
import ;
double larger(double a, double b); // 非引用参数
long& larger(long& a, long& b);    // 引用参数
int main()
{
double a_double {1.5}, b_double {2.5};
std::cout << "The larger of double values " << a_double << " and " << b_double << " is " << larger(a_double, b_double) << std::endl;
int a_int {15}, b_int {25};
std::cout << "The larger of int values " << a_int << " and " << b_int << " is " << larger(static_cast<long>(a_int), static_cast<long>(b_int)) << std::endl;
}
// 返回两个浮点值中较大的一个
double larger(double a, double b)
{
std::cout << "double larger() called." << std::endl;
return a > b ? a : b;
}
// 返回两个 long 引用中较大的一个
long& larger(long& a, long& b)
{
std::cout << "long& larger() called." << std::endl;
return a > b ? a : b;
}
```

这将产生以下输出：

```
double larger() called.
The larger of double values 1.5 and 2.5 is 2.5
double larger() called.
The larger of int values 15 and 25 is 25.0
```

输出的第三行可能不是你预期的结果。你可能期望 `main()` 中的第二条输出语句调用带有 `long&` 参数的 `larger()` 版本。但这条语句却调用了带有 `double` 参数的版本——这是为什么呢？毕竟，你确实将两个实参都强制转换成了 `long` 类型。

问题恰恰就在这里。实参并不是 `a_int` 和 `b_int`，而是包含转换后相同值的临时位置。正如我们之前解释的，编译器不会使用临时地址来初始化一个指向非 `const` 的引用。

那么，对此你能做些什么呢？你有几个选择。如果 `a_int` 和 `b_int` 是 `long` 类型，编译器就会调用参数类型为 `long&` 的 `larger()` 版本。如果变量不能是 `long` 类型，你可以将参数指定为指向 `const` 的引用，如下所示：

```
long larger(const long& a, const long& b);
```

显然，你也必须修改函数原型。该函数既可以处理 `const` 实参，也可以处理非 `const` 实参。编译器知道该函数不会修改实参，因此对于临时值的实参，它会调用这个版本，而不是带有 `double` 参数的版本。请注意，现在返回类型是 `long`。如果你坚持返回一个引用，那么返回类型必须是 `const`，因为编译器无法将指向 `const` 的引用转换为指向非 `const` 的引用。

## 重载与 const 参数

对于引用和指针，`const` 参数才能与非 `const` 参数区分开来。例如，对于像 `int` 这样的基本类型，`const int` 与 `int` 是相同的。因此，以下原型是无法区分的：

```
long larger(long a, long b);
long larger(const long a, const long b);
```

编译器会忽略第二个原型中参数的 `const` 属性。这是因为实参是按*值*传递的，这意味着每个实参的*副本*被传入函数，因此原始值受到保护，不会被函数修改。当实参按值传递时，在函数原型中将参数指定为 `const` 是没有意义的。

当然，虽然在函数*原型*中这样做毫无意义，但在函数*定义*中，将参数变量声明为 `const` 确实是有意义的。你可以这样做来防止函数内部的实参*副本*被修改，即使之前的某个函数原型没有包含 `const` 说明符，你仍然可以这样做。因此，以下代码是完全有效且相当合理的：

```
// 函数原型
long larger(long a, long b);   // 在此处添加 const 说明符毫无意义
/* ... */
// 与我们之前声明为原型的同一个函数的函数定义
long larger(const long a, const long b)  // 局部变量 a 和 b 是常量
{
return a > b ? a : b;
}
```

### 使用 const 指针参数进行重载

如果一个函数的参数类型是 `type*`，而另一个函数的参数类型是 `const type*`，那么这两个重载函数是不同的。这些参数是指向不同事物的指针——因此它们是不同的类型。例如，这些原型具有不同的函数签名：

```
// 原型 1：指向 long 的指针参数
long* larger(long* a, long* b);
// 原型 2：指向 const long 的指针参数
const long* larger(const long* a, const long* b);
```

对指针应用 `const` 修饰符可以防止修改地址处的值。如果没有 `const` 修饰符，则可以通过指针修改该值；按值传递机制不会以任何方式阻止这一点。在这个例子中，第一个函数是通过以下语句调用的：

```
long num1 {1L};
long num2 {2L};
long num3 {*larger(&num1, &num2)};    // 调用具有非 const 参数的 larger()
```

带有 `const` 参数的 `larger()` 的后者版本由以下代码调用：

```
const long num4 {1L};
const long num5 {2L};
const long num6 {*larger(&num4, &num5)};  // 调用具有 const 参数的 larger()
```

编译器不会将指向 `const` 值的指针传递给参数是指向非 `const` 的指针的函数。允许将指向 `const` 值的指针通过指向非 `const` 的指针传递会违反变量的 `const` 属性。因此，编译器会选择带有 `const` 指针参数的 `larger()` 版本来计算 `num6`。

然而，如果其中一个函数的参数类型是“指向 `type` 的指针”，而另一个函数的参数是“指向 `type` 的 `const` 指针”，那么这两个重载函数是*相同的*。示例如下：

```
// 分别与原型 1 和原型 2 相同：
long* larger(long* const a, long* const b);
const long* larger(const long* const a, const long* const b);
```

当你考虑到指针类型中星号 (`*`) 后面的 `const` 说明符使得指针变量本身成为常量时，原因就很清楚了。也就是说，它们不能被重新赋值为另一个值。由于函数原型没有定义任何可能进行此类重新赋值的代码，因此在原型中的星号后面添加这些 `const` 说明符同样毫无意义；这样做只应在函数定义中考虑。

### 重载与常量引用参数

当涉及 `const` 时，引用参数的处理更为直接。例如，不允许在取地址符（`&`）后添加 `const`。引用本质上已经是常量，因为它们始终指向同一个值。此外，类型 `T&` 和类型 `const T&` 总是被区分的，因此类型 `const int&` 始终不同于类型 `int&`。这意味着你可以按照以下原型所暗示的方式重载函数：

```
long& larger(long& a, long& b);
long larger(const long& a, const long& b);
```

每个函数都有相同的函数体，返回两个参数中较大的值，但函数的行为不同。第一个原型声明了一个不接受常量作为参数的函数，但你可以将该函数用于赋值语句的左侧，以修改其中一个引用参数。第二个原型声明了一个接受常量和非常量作为参数的函数，但返回类型不是引用，因此你不能将该函数用于赋值语句的左侧。

### 重载与默认参数值

你知道可以为函数指定默认参数值。然而，重载函数的默认参数值有时会影响编译器区分不同调用的能力。例如，假设你有两个版本的 `show_error()` 函数，用于输出错误消息。以下是一个带有 C 风格字符串参数的版本：

```
void show_error(const char* message)
{
std::cout << message << std::endl;
}
```

这个版本接受一个 `string` 参数：

```
void show_error(const std::string& message)
{
std::cout << message << std::endl;
}
```

你不应该为这两个函数都指定默认参数，因为这样会造成歧义。无论哪种情况，输出默认消息的语句如下：

```
show_error();
```

编译器无法知道需要调用哪个函数。当然，这是一个愚蠢的例子：你没有理由为两个函数都指定默认值。只为一个函数指定默认值就能满足所有需求。然而，在某些情况下，这种歧义并非如此明显，总体而言，你必须确保所有函数调用都能唯一标识应调用的函数。

## 递归

函数可以调用自身，包含对自身调用的函数称为*递归函数*。递归看似会导致无限循环，如果不小心，确实可能如此。避免无限循环的前提是函数必须包含某种停止该过程的方法。

递归函数调用可以是间接的。例如，函数 `fun1()` 调用另一个函数 `fun2()`，而 `fun2()` 又调用 `fun1()`。在这种情况下，`fun1()` 和 `fun2()` 也被称为相互递归函数。不过，我们不会看到任何相互递归函数的实际示例，而是将讨论限制在更简单且更常见的情况：单个函数 `fun()` 递归地调用自身。

递归可用于解决许多不同的问题。编译器有时会使用递归实现，因为语言语法通常以适合递归分析的方式定义。以树结构组织的数据是另一个例子。图 8-4 展示了一个树结构。这棵树包含可被视为子树的结构。描述机械装配（如汽车）的数据通常以树的形式组织。汽车由车身、发动机、变速箱和悬挂系统等子装配体组成。每个子装配体又包含进一步的子装配体和组件，直到最终到达树的叶子节点，这些叶子节点都是没有进一步内部结构的组件。

![../images/326945_6_En_8_Chapter/326945_6_En_8_Fig4_HTML.png](img/326945_6_En_8_Fig4_HTML.png)

图 8-4.

树结构示例

以树形式组织的数据可以使用递归高效地遍历。树的每个分支都可以被视为一个子树，因此，用于访问树中项目的函数在遇到分支节点时可以简单地调用自身。当遇到数据项时，函数对该项执行所需操作，然后返回调用点。因此，找到树的叶子节点（即数据项）提供了函数停止递归调用自身的方法。

### 递归的基本示例

在物理和数学中，有许多可以视为涉及递归的概念。一个简单的例子是正整数 `n` 的阶乘（写作 `n!`），它表示 `n` 个事物可以排列的不同方式的数量。对于给定的正整数 `n`，`n` 的阶乘是乘积 1 × 2 × 3 × . . . × `n`。以下递归函数计算阶乘：

```
long long factorial(int n)
{
if (n == 1) return 1LL;
return n * factorial(n - 1);
}
```

如果使用参数值 `4` 调用此函数，则会执行 `return` 语句，该语句在表达式中以值 `3` 调用函数。这将执行返回，以参数 `2` 调用函数，进而以参数 `1` 调用 `factorial()`。在这种情况下，`if` 表达式将为 `true`，因此将返回 `1`，然后在上一级乘以 `2`，依此类推，直到第一次调用返回值 4 × 3 × 2 × 1。这通常是展示递归的示例，但这是一个低效的过程。使用循环肯定会快得多。

警告

请思考一下，如果我们的 `factorial()` 函数以零作为参数调用会发生什么。第一次递归调用将是 `factorial(-1)`，下一次是 `factorial(-2)`，依此类推。也就是说，`n` 只会变得越来越负。这将持续很长时间，很可能直到程序失败。这里的教训是，你必须始终确保递归最终达到停止条件，否则你可能会遇到所谓的无限递归，这通常会导致程序崩溃。例如，`factorial()` 的一个更好定义如下：

```
unsigned long long factorial(unsigned int n) // n < 0 不可能：无符号类型！
{
if (n <= 1) return 1;          // 0! 通常也定义为 1
return n * factorial(n - 1);
}
```

以下是另一个工作示例中的递归函数——它是本章开头遇到的 `power()` 函数的递归版本：

```
// Ex8_16.cpp
// 计算 x 的 n 次幂的递归函数版本，n 为正或负
import ;
import ;
double power(double x, int n);
int main()
{
for (int i {-3}; i <= 3; ++i)
std::cout << power(8.0, i) << "  ";
std::cout << std::endl;
}
double power(double x, int n)
{
if (n == 0)      return 1.0;
else if (n > 0)  return x * power(x, n - 1);
else /* n < 0 */ return 1.0 / power(x, -n);
}
```

输出如下：

```
0.00195313  0.015625     0.125         1         8        64       512
```

`power()` 中的第一行在 `n` 为 `0` 时返回 `1.0`。对于正 `n`，下一行返回表达式 `x * power(x, n - 1)` 的结果。这会导致以索引值减 `1` 的方式再次调用 `power()`。如果在此递归函数执行过程中，`n` 仍为正数，则会再次以 `n` 减 `1` 的方式调用 `power()`。每次递归调用都会连同参数和返回位置一起记录在调用栈中。这一过程重复进行，直到 `n` 最终为 `0`，此时返回 `1`，然后逐次展开未完成的调用，每次 `return` 后乘以 `x`。对于大于 `0` 的给定 `n` 值，该函数会调用自身 `n` 次。对于 `x` 的负次幂，使用相同的过程计算 `x^n` 的倒数。

以此例而言，与循环相比，递归调用的过程效率较低。每次函数调用都涉及大量开销。像本章前面那样使用循环实现 `power()` 函数，其执行速度会快得多。本质上，你需要确保解决问题所需的递归深度本身不会成为问题。例如，如果一个函数调用自身一百万次，就需要大量栈内存来存储每次调用的参数值副本和返回地址。即便在运行时栈内存耗尽之前，为调用栈分配的内存通常是固定且有限的；超出此限制通常会导致致命崩溃。因此，在这种情况下，通常最好使用其他方法，例如循环。然而，尽管存在开销，使用递归往往能显著简化编码。有时，这种简洁性的提升完全值得牺牲递归带来的效率损失。

### 递归算法

递归在排序和合并操作中经常受到青睐。对数据进行排序可以是一个递归过程，其中相同的算法被应用于原始数据越来越小的子集。我们可以开发一个示例，该示例使用一种名为快速排序的著名排序算法进行递归。该示例将对一系列单词进行排序。我们选择这个示例是因为它展示了许多不同的编码技巧，并且其复杂度足以让你比之前看到的示例多耗费一些脑细胞。该示例包含超过 100 行代码，因此我们将分别展示和讨论书中的每个函数，并留待你将它们组合成一个完整的可运行程序。完整程序可在代码下载中找到，文件名为 `Ex8_17.cpp`。

## 快速排序算法

将快速排序算法应用于一系列单词时，需要选择序列中的一个任意单词，并排列其他单词，使得所有“小于”所选单词的单词排在它前面，所有“大于”所选单词的单词排在它后面。当然，序列中位于所选单词两侧的单词本身不一定有序。图 8-5 说明了这一过程。

![快速排序过程](img/326945_6_En_8_Fig5_HTML.png)

**图 8-5.** 快速排序算法的工作原理

对越来越小的单词集重复相同的过程，直到每个单词都位于一个单独的集合中。当这种情况发生时，过程结束，单词按升序排列。当然，你将在代码中重新排列地址，而不是移动单词本身。每个单词的地址可以存储为指向 `string` 对象的智能指针，并且这些指针可以存储在 `vector` 容器中。

指向 `string` 对象的智能指针的 `vector` 类型看起来会有点混乱，因此不利于代码的可读性。以下类型别名将使代码更易于阅读：

```cpp
using Words = std::vector<std::shared_ptr<std::string>>;
```

### `main()` 函数

`main()` 的定义将很简单，因为所有工作都将由其他函数完成。在 `main()` 的定义之前，将有几个 `import` 指令以及应用程序中其他函数的原型：

```cpp
import <iostream>;
import <string>;
import <vector>;
import <memory>;
import <format>;
using Words = std::vector<std::shared_ptr<std::string>>;
void swap(Words& words, size_t first, size_t second);
void sort(Words& words);
void sort(Words& words, size_t start, size_t end);
void extract_words(Words& words, const std::string& text, const std::string& separators);
void show_words(const Words& words);
size_t max_word_length(const Words& words);
```

我们认为到现在为止，你已经知道为什么需要所有这些标准库模块了。`<memory>` 用于智能指针模板定义，`<vector>` 包含 `vector` 容器的模板。类型别名将使代码更简洁。

这里有六个函数原型：

*   `swap()` 是一个辅助函数，用于交换 `words` `vector` 中索引 `first` 和 `second` 处的元素。
*   带有三个函数参数的 `sort()` 重载将使用快速排序算法对 `words` 中从索引 `start` 到索引 `end`（含）的连续元素序列进行排序。需要指定范围的索引，因为正如你之前所见，快速排序算法涉及对序列的子集进行排序。
*   只有一个参数的 `sort()` 重载只是简单地调用带有三个参数的重载（见下文）；它只是为了方便你——允许你使用单个 `vector<>` 参数调用 `sort()`。
*   `extract_words()` 从 `text` 中提取单词，并将指向这些单词的智能指针存储到 `words` `vector` 中。
*   `show_words()` 输出 `words` 中的单词。
*   `max_word_length()` 确定 `words` 中最长单词的长度，仅用于使输出更美观。

最后两个函数对 `words` `vector` 使用了 `const` 引用参数，因为它们不需要修改它。其他函数使用常规引用参数，因为它们需要修改。以下是 `main()` 的代码：

```cpp
int main()
{
  Words words;
  std::string text;                    // 要排序的字符串
  const auto separators{" ,.!?\"\n"};  // 单词分隔符
  // 从键盘读取要处理的字符串
  std::cout << "请输入一个以 * 结尾的字符串：" << std::endl;
  getline(std::cin, text, '*');
  extract_words(words, text, separators);
  if (words.empty())
  {
    std::cout << "文本中没有单词。" << std::endl;
    return 0;
  }
  sort(words);         // 对单词进行排序
  show_words(words);   // 输出单词
}
```

智能指针的 `vector` 使用类型别名 `Words` 定义。该 `vector` 将通过引用传递给每个函数，以避免复制 `vector`，并允许在必要时更新它。在类型参数中忘记 `&` 可能导致令人困惑的错误。如果修改 `words` 的函数的参数不是引用，那么 `words` 将通过值传递，并且更改将应用于调用函数时创建的 `words` 副本。当函数返回时，该副本将被丢弃，原始 `vector` 将保持不变。

`main()` 中的过程很简单。将一些文本读入字符串对象 `text` 后，该文本被传递给 `extract_words()` 函数，该函数将指向单词的指针存储到 `words` 中。在检查确认 `words` 不为空后，调用 `sort()` 对 `words` 的内容进行排序，并调用 `show_words()` 输出单词。

### `extract_words()` 函数

你之前见过类似功能的函数。以下是其代码：

```cpp
void extract_words(Words& words, const std::string& text, const std::string& separators)
{
size_t start {text.find_first_not_of(separators)}; // 第一个单词的起始索引
while (start != std::string::npos)
{
size_t end = text.find_first_of(separators, start + 1); // 查找单词的结束位置
if (end == std::string::npos)                    // 是否找到了分隔符？
end = text.length();                           // 是，则将其设为文本末尾
words.push_back(std::make_shared(text.substr(start, end - start)));
start = text.find_first_not_of(separators, end + 1); // 查找下一个单词的起始位置
}
}
```

最后两个参数是 `const` 引用，因为函数不会修改它们对应的实参。`separators` 对象理论上可以在函数内部定义为 `static` 变量，但将其作为参数传递能使函数更灵活。其处理过程与你之前看到的本质相同。每个代表单词的子串都被传递给定义在 `<memory>` 模块中的 `make_shared()` 函数。`make_shared()` 使用该子串在自由存储区创建一个 `string` 对象，并附带一个指向它的智能指针。`make_shared()` 返回的智能指针被传递给 `words` 向量的 `push_back()` 函数，以将其作为新元素追加到序列中。

### `swap()` 函数

在多个地方需要交换向量中的地址对，因此定义一个辅助函数来完成此操作是个好主意：

```cpp
void swap(Words& words, size_t first, size_t second)
{
auto temp{words[first]};
words[first] = words[second];
words[second] = temp;
}
```

这仅仅交换了 `words` 中索引 `first` 和 `second` 处的地址。

### `sort()` 函数

你可以在快速排序方法的实现中使用 `swap()`，因为它涉及重新排列向量中的元素。排序算法的代码如下：

```cpp
void sort(Words& words, size_t start, size_t end)
{
// 对于两个或更多元素，起始索引必须小于结束索引
if (!(start < end)) return;                     // 一个元素或更少，无需排序
// 选择中间元素作为枢轴
// 将其与起始位置的元素交换，以避免后续处理中的干扰
swap(words, start, (start + end) / 2);          // 将枢轴移到起始位置
size_t current {start};                         // 小于枢轴的元素索引
for (size_t i {start + 1}; i <= end; i++)       // 遍历序列
if (*(words[i]) < *(words[start]))              // 当前单词是否小于枢轴单词？
swap(words, ++current, i);                    // 是，则将其交换到左侧
swap(words, start, current);                    // 将枢轴放到最终位置
if (current > start) sort(words, start, current - 1); // 如果存在，则对左侧子集排序
if (end > current + 1) sort(words, current + 1, end); // 如果存在，则对右侧子集排序
}
```

参数是地址向量以及待排序子集中第一个和最后一个地址的索引位置。首次调用该函数时，`start` 为 `0`，`end` 为最后一个元素的索引。在后续的递归调用中，需要对向量元素的一个子序列进行排序，因此在许多情况下，`start` 和/或 `end` 将是内部的索引位置。

`sort()` 函数代码中的步骤如下：

1.  检查 `start` 是否不小于 `end`，用于停止递归函数调用。如果集合中只有一个元素，函数返回。在每次执行 `sort()` 时，当前序列会在最后两条递归调用 `sort()` 的语句中被分割成两个更小的序列，因此最终必然会得到一个只有一个元素的序列。

2.  初始检查之后，序列中间的一个地址被任意选为排序的枢轴元素。它被与索引 `start` 处的地址交换，只是为了将其移开。你也可以将其放在序列的末尾。

3.  `for` 循环将选定的单词与 `start` 之后元素所指向的单词进行比较。如果一个单词*小于*选定的单词，其地址就会被交换到 `start` 之后的位置：第一个交换到 `start+1`，第二个交换到 `start+2`，以此类推。此过程的效果是将所有小于选定单词的单词排列在所有大于或等于它的单词之前。循环结束时，`current` 包含最后一个被找到的小于选定单词的单词地址的索引。`start` 处选定单词的地址与 `current` 处的地址交换，因此小于选定单词的单词地址现在位于 `current` 的左侧，而大于或等于的单词地址位于右侧。

4.  最后一步是通过为每个子集调用 `sort()` 来对 `current` 两侧的子集进行排序。小于选定单词的单词索引范围从 `start` 到 `current-1`，大于的单词索引范围从 `current+1` 到 `end`。

使用递归，排序的代码相对容易理解。这还不是全部；如果你尝试不使用递归来实现快速排序，即仅使用循环，你会发现这不仅困难得多，而且还需要自己维护一个排序栈。因此，对于快速排序，用循环实现比用递归实现更快是相当具有挑战性的。所以，递归不仅造就了非常自然、优雅的算法，而且其性能在许多用途上也足够接近最优。

这个递归 `sort()` 函数的一个小缺点是它需要三个参数；排序一个向量需要你弄清楚要传递什么作为第二和第三个参数，这有点不便。因此，我们提供了一个更方便的单参数 `sort()` 函数供你调用：

```cpp
// 按升序对字符串进行排序
void sort(Words& words)
{
if (!words.empty())
sort(words, 0, words.size() - 1);
}
```

这实际上是一种相当常见的模式。为了启动递归，你提供了一个非递归的辅助函数。通常，递归函数甚至不会暴露给用户（你将在后面学习如何封装或局部定义函数）。

还要注意对空输入的检查。如果你省略了它，对于空输入会发生什么？没错。从一个等于零的无符号 `size_t` 值中减去 1 会导致一个巨大的数字（例如，参见第 5 章的完整解释），在这种情况下，递归的 `sort()` 函数会使用严重越界的索引访问 `vector<>`。而后者，反过来，几乎肯定会导致程序崩溃！

### `max_word_length()` 函数

这是一个被 `show_words()` 函数使用的辅助函数：

```cpp
size_t max_word_length(const Words& words)
{
size_t max {};
for (auto& pword : words)
if (max < pword->length()) max = pword->length();
return max;
}
```

它遍历向量元素所指向的单词，找到并返回最长单词的长度。你可以将此函数体中的代码直接放在 `show_words()` 函数中。然而，如果将代码分解成小而定义明确的块，代码会更容易理解。此函数执行的操作是自包含的，并且构成了一个适合作为独立函数的合理单元。

## show_words() 函数

该函数用于输出向量元素所指向的单词。函数代码较长，因为它会将所有以相同字母开头的单词列在同一行，每行最多显示八个单词。代码如下：

```
void show_words(const Words& words)
{
const size_t field_width {max_word_length(words) + 1};
const size_t words_per_line {8};
std::cout << std::format("{:{}}", *words[0], field_width); // 输出第一个单词
size_t words_in_line {};         // 当前行已输出的单词数
for (size_t i {1}; i < words.size(); ++i)
{ // 当首字母变化或每行输出 8 个单词时，换行
if ((*words[i])[0] != (*words[i - 1])[0] || ++words_in_line == words_per_line)
{
words_in_line = 0;
std::cout << std::endl;
}
std::cout << std::format("{:{}}", *words[i], field_width); // 输出一个单词
}
std::cout << std::endl;
}
```

`field_width`变量被初始化为最长单词字符数加一。该变量用于设定每个单词的字段宽度，从而使单词在列中对齐。此外还有`words_per_line`，表示每行最多显示的单词数。第一个单词在`for`循环之前输出。这是因为循环需要将当前单词的首字符与前一个单词的首字符进行比较，以决定是否换行。单独输出第一个单词可以确保循环开始时存在前一个单词。其余单词在`for`循环内输出。当一行已输出八个单词，或遇到首字母与前一个单词不同的单词时，循环会输出换行符。

如果将各个函数组合成一个完整的程序，你将得到一个将程序拆分为多个函数的大型示例。以下是输出示例：

```
Enter a string terminated by *:
It was the best of times, it was the worst of times, it was the age of wisdom, it was the age of foolishness, it was the epoch of belief, it was the epoch of incredulity, it was the season of Light, it was the season of Darkness, it was the spring of hope, it was the winter of despair, we had everything before us, we had nothing before us, we were all going direct to Heaven, we were all going direct the other way—in short, the period was so far like the present period, that some of its noisiest authorities insisted on its being received, for good or for evil, in the superlative degree of comparison only.*
Darkness
Heaven
It
Light
age         age         all         all         authorities
before      before      being       belief      best
comparison
degree      despair     direct      direct
epoch       epoch       everything  evil
far         foolishness for         for
going       going       good
had         had         hope
in          incredulity insisted    it          it          it          it          it
it          it          it          it          its         its
like
noisiest    nothing
of          of          of          of          of          of          of          of
of          of          of          of          on          only        or          other
period      period      present
received
season      season      short       so          some        spring      superlative
that        the         the         the         the         the         the         the
the         the         the         the         the         the         the         times
times       to
us          us
was         was         was         was         was         was         was         was
was         was         was         way-in      we          we          we          we
were        were        winter      wisdom      worst
```

当然，以大写字母开头的单词会排在所有以小写字母开头的单词之前。

## 本章小结

这一章内容详实，介绍了如何编写和使用函数。但这并非函数的全部内容。第10章将介绍函数模板，从第12章开始，你还将在用户定义类型的上下文中看到更多关于函数的内容。以下是本章中你应该掌握的重点：

*   函数是自包含、紧凑的代码单元，具有明确的目的。一个编写良好的程序由大量的小函数组成，而不是少量的大函数。

*   函数定义由函数头（指定函数名、参数和返回类型）和函数体（包含函数的可执行代码）组成。

*   函数原型使编译器能够处理对函数的调用，即使函数定义尚未被处理。

*   函数的参数按值传递机制会传递原始参数值的副本，因此函数内部无法访问原始参数值。

*   向函数传递指针允许函数修改指针所指向的值，即使指针本身是按值传递的。

*   将指针参数声明为`const`可以防止修改原始值。

*   可以将数组的地址作为指针传递给函数。如果这样做，通常还应同时传递数组的长度。

*   将函数参数指定为引用可以避免按值传递机制中隐含的复制操作。在函数内部不会被修改的引用参数应指定为`const`。

*   输入参数应为`const`引用，但基本类型等较小的值除外。通常优先使用返回值而非输出参数。

*   为函数参数指定默认值允许在调用时省略相应参数。

*   从函数返回引用允许该函数出现在赋值运算符的左侧。将返回类型指定为`const`引用可以防止这种情况。

*   函数的签名由函数名及其参数的数量和类型共同定义。

*   重载函数是指具有相同名称但签名不同（因此参数列表不同）的函数。重载函数不能仅通过返回类型来区分。

*   递归函数是调用自身的函数。递归实现算法可以产生优雅且简洁的代码。有时（但并非总是如此），与实现同一算法的其他方法相比，这会牺牲执行时间。

## 练习题

以下练习题让你有机会尝试本章所学的内容。如果遇到困难，请回顾本章内容寻求帮助。如果仍然无法解决，你可以从 Apress 网站（[`www.apress.com/source-code`](http://www.apress.com/source-code)）下载答案，但这应该是最后的手段。

*   练习 8-1。编写一个`validate_input()`函数，该函数接受两个整数参数，分别表示待输入整数的上限和下限。它还应接受第三个参数，该参数是一个描述输入内容的字符串，该字符串将用于提示用户输入。函数应提示用户输入一个介于前两个参数指定范围内的值，并包含标识待输入值类型的字符串。函数应检查输入，并持续提示用户输入，直到用户输入的值有效为止。在程序中，使用`validate_input()`函数获取用户的出生日期，并按以下示例格式输出：
    ```
    You were born on the 21st of November, 2012
    ```
    程序应实现为：由独立的函数`month()`、`year()`和`day()`来管理对应数值的输入。别忘了闰年——2017年2月29日是不允许的！

*   练习 8-2。编写一个函数，读取一个字符串或字符数组作为输入，并将其反转。请说明你选择参数类型的理由？提供一个`main()`函数来测试你的函数，该函数提示用户输入一个字符串，将其反转，并输出反转后的字符串。

*   练习 8-3。编写一个程序，接受两到四个命令行参数。如果调用时参数少于两个或多于四个，则输出一条消息告知用户应该怎么做，然后退出。如果参数数量正确，则输出它们，每个参数单独占一行。

*   练习 8-4。创建一个函数`plus()`，用于将两个值相加并返回它们的和。提供重载版本以处理`int`、`double`和字符串，并通过以下调用测试它们是否正常工作：
    ```
    const int n {plus(3, 4)};
    const double d {plus(3.2, 4.2)};
    const string s {plus("he", "llo")};
    const string s1 {"aaa"};
    const string s2 {"bbb"};
    const string s3 {plus(s1, s2)};
    ```
    ![../images/326945_6_En_8_Chapter/326945_6_En_8_Figb_HTML.png](img/326945_6_En_8_Figb_HTML.png)

*   你能解释为什么以下代码无法工作吗？
    ```
    const auto d {plus(3, 4.2)};
    ```

*   练习 8-5。定义一个函数，检查给定的数字是否为质数。你的质数检查不必高效；任何你能想到的算法都可以。如果你忘了，质数是严格大于1的自然数，并且除了1和它自身之外没有其他正因数。编写另一个函数，生成一个`vector<>`，其中包含所有小于等于第一个数且从另一个数开始的自然数。默认情况下，它应该从1开始。创建第三个函数，给定一个数字的`vector<>`，输出另一个`vector<>`，其中包含它在输入中找到的所有质数。使用这三个函数创建一个程序，打印出所有小于等于用户选择的数字的质数（例如，每行打印15个质数）。注意：原则上，你不需要任何`vector`来打印这些质数；显然，这些额外的函数是为了练习而添加的。

*   练习 8-6。实现一个程序，向用户查询多个成绩。成绩是介于0到100之间（包括0和100）的整数。用户可以随时输入负数来停止。收集完所有成绩后，你的程序应输出以下统计信息：五个最高分、五个最低分、平均分、中位数、以及成绩的标准差和方差。当然，你需要为每个统计信息编写一个独立的函数。此外，你必须编写代码，只打印一次五个极值。为了练习，请使用数组来存储任意五个极值，而不是使用`vector`。
    *   提示：作为预处理步骤，你应该首先对用户输入的成绩进行排序；你会发现这将使编写计算统计信息的函数变得容易得多。你可以调整`Ex8_17`中的快速排序算法来处理成绩数字。
    *   警告：如果用户输入的成绩少于五个甚至为零，请确保做一些合理的事情。只要程序不崩溃，任何处理方式都可以。
    *   注意：中位数是排序列表中间位置的值。如果成绩数量为偶数，显然没有单一的中间值——此时中位数定义为两个中间值的平均值。计算一系列 *n* 个成绩 *x*[i] 的均值 (*μ*) 和标准差 (*σ*) 的公式如下：
        ```
        mean = (Σx[i]) / n
        standard_deviation = sqrt(Σ(x[i] - mean)² / n)
        ```
        方差则定义为 *σ*²。标准库的`<cmath>`模块导出了`std::sqrt()`用于计算平方根。

*   练习 8-7。所谓的斐波那契函数在计算机科学和数学的讲师中非常流行，用于介绍递归。该函数需要计算著名的斐波那契数列中的第 `n` 个数，该数列以意大利数学家比萨的莱昂纳多（也被称为斐波那契）命名。这个正整数数列的特点是，前两个数之后的每个数都是前两个数之和。对于`n` ≥ 1，该数列定义如下：
    ```
    1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987, 1597, 2584, 4181…
    ```
    为了方便起见，计算机科学家通常将第零个斐波那契数定义为零。编写一个函数，递归地计算第 `n` 个斐波那契数。用一个简单的程序测试它，该程序提示用户要计算多少个数字，然后逐个打印出来，每个数字单独占一行。
    *   额外挑战：虽然斐波那契函数的朴素递归版本非常优雅——代码几乎与常见的数学定义逐字匹配——但它因速度极慢而臭名昭著。如果你让计算机计算，比如说，100个斐波那契数，你会注意到随着`n`变大，它变得越来越慢。你认为你能重写该函数，使用循环而不是递归吗？现在你能正确计算多少个数字？
    *   提示：在循环的每次迭代中，你自然想要计算下一个数字。为此，你只需要前两个数字。因此，没有必要在例如`vector<>`中跟踪整个序列。

*   练习 8-8。如果用更数学的符号表示，我们在 `Ex8_01` 和特别是 `Ex8_16` 中编写的`power()`函数，对于`n` > 0，本质上都计算了`power(x,n)`，如下所示：
    ```
    power(x,n) = x * power(x,n-1)
    = x * (x * power(x,n-2))
    = ...
    = x * (x * (x * ... (x * x)...)))
    ```
    显然，这种方法需要恰好`n-1`次乘法。可能会让你惊讶的是，还有另一种更有效的方法。假设`n`是偶数；那么你知道以下内容：
    ```
    power(x,n) = power(x,n/2) * power(x,n/2)
    ```
    由于这个乘法的两个操作数相同，你只需要计算这个值一次。也就是说，你刚刚将`power(x,n)`的计算简化为`power(x,n/2)`的计算，这显然最多只需要一半的乘法次数。此外，因为你现在可以递归地应用这个公式，你将需要比这少得多的乘法次数——准确地说，只需要 log2 量级的次数。给你一个概念，这意味着对于`n`在`1000`量级时，你只需要大约`10`次乘法！你能应用这个想法来创建一个更高效的递归版本的`power()`吗？你可以从`Ex8_16.cpp`中的程序开始。
    *   注意：这个原则你在递归算法中会经常看到。在每次递归调用中，你将一个问题简化为一个规模减半的问题。如果你回想一下，你会意识到我们在快速排序算法中也应用了相同的原则，例如。由于这种解决策略非常常见，它也有一个名字；它被称为*分治法*，源自尤利乌斯·凯撒的名言。

*   练习 8-9。修改练习 8-8 的解决方案，使其统计调用`power(1.5,1000)`执行乘法的次数。为此，将每次乘法替换为一个辅助函数`mult()`，该函数接受两个参数，打印一条消息说明到目前为止已经执行了多少次乘法，然后简单地返回两个参数的乘积。至少使用一个静态变量。

脚注 1