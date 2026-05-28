# 13. 函数

简而言之，函数是命名的可重用代码片段。一个函数由与函数名关联的函数体组成。函数可以接受零个或多个参数，并可选地返回一个结果。

## 13.1 介绍

函数有一个类型、一个名称、一个可选的参数列表和一个函数体。函数的蓝图具有以下语法：

```c
some_type function_name(optional_parameters_declarations)
{
// 包含声明和语句的函数体
return some_value; // 可选的返回语句
}
```

到目前为止，我们只使用了 `main()` 函数，它是主程序入口点。现在让我们学习如何创建我们自己的*用户自定义函数*。以下程序定义了一个简单的用户自定义函数，该函数输出一条 `"来自函数的 Hello World。"` 消息，并从我们的主程序中调用（调用）此函数。例如：

```c
#include <stdio.h>
void printMessage(void)
{
    printf("来自函数的 Hello World。\n");
}
int main(void)
{
    printMessage();
}
```

*输出：*

```
来自函数的 Hello World。
```

这里，我们在 `main()` 函数之前定义了一个名为 `printMessage()` 的函数。`printMessage(void)` 函数向控制台窗口输出一条简单消息。该函数的类型是 `void`，后跟函数名 `printMessage`，再后跟括号内由 `(void)` 表示的空参数列表，最后是由大括号 `{}` 标记的函数体。在函数体内，我们执行语句。在我们的例子中，它是一个简单的 `printf` 语句，用于输出消息。

我们通过指定函数名后跟括号 `printMessage();` 从主程序中调用 `printmessage` 函数。我们也称之为*调用函数*。

现在让我们编写一个名为 `mySum()` 的函数，它计算两个整数的和并返回结果：

```c
#include <stdio.h>
int mySum(int x, int y)
{
    return x + y;
}
int main(void)
{
    int myresult = mySum(10, 20);
    printf("结果是：%d\n", myresult);
}
```

*输出：*

```
结果是：30
```

这个例子定义了一个名为 `mySum` 的函数。该函数的类型是 `int`，并接受两个我们命名为 `x` 和 `y` 的参数。两个参数的类型都是 `int`。我们通过指定它们的类型和名称来声明这两个参数。我们使用逗号分隔声明，如 `int x, int y` 函数参数签名所示。

`return` 语句终止函数，并将 `x + y` 表达式的结果返回给*函数调用表达式*，在我们的例子中是 `mySum(10, 20)` 表达式。我们有时会简化地说，`return` 语句将 `x + y` 表达式的值赋给我们的 `mySum` 函数。

然后，我们在主程序中通过编写函数名后跟括号内的实际*参数*（如 `mySum(10, 20);`）来调用/调用 `mySum` 函数。第一个参数 `x` 现在变为（接收值为）10，第二个参数 `y` 现在变为 20。函数执行计算，`return` 语句将 `x + y` 表达式的值赋给函数调用表达式 `mySum(10, 20)`，并将*控制权返回*给我们的调用者。*调用者*是调用/调用我们函数的另一个函数。在这种情况下，我们的 `main()` 函数是*调用者*，因为它*调用*了 `mySum()` 函数。主程序将 `mySum()` 函数的值赋给局部变量 `mySum`，并打印结果。

## 13.2 函数声明

我们可以将函数拆分为函数声明和函数定义。函数声明将函数类型、名称和参数声明列表*引入*当前作用域。函数声明没有函数体，并以分号结尾。函数声明的蓝图如下：

```c
some_type function_name(optional_parameters_declarations);
```

让我们编写一个示例，声明一个名为 `myFunction` 的简单函数，该函数不接受任何参数且不返回值：

```c
#include <stdio.h>
void myFunction(void);
int main(void)
{
    printf("函数已声明。");
}
```

*输出：*

```
函数已声明。
```

函数的返回类型 `void` 表示该函数不返回值。括号 `(void)` 中的 `void` 表示该函数不接受任何参数。

要声明一个接受两个整数参数并返回整数类型的函数，我们编写：

```c
#include <stdio.h>
int myFunction(int x, int y);
int main(void)
{
    printf("函数已声明。\n");
}
```

*输出：*

```
函数已声明。
```

在声明带有参数的函数时，我们可以省略参数的名称，仅提供参数类型：

```c
#include <stdio.h>
int myFunction(int, int);
int main(void)
{
    printf("函数已声明。\n");
}
```

*输出：*

```
函数已声明。
```

如果你在问自己“这些函数声明有什么用？”，那么你问了一个合理的问题。答案如下：

函数确实可以拆分为函数声明和函数定义。如果我们声明一个函数，我们假设它在其他地方被定义。通过声明一个函数，我们是在对编译器/链接器说：“有一个名为 `myFunction` 的函数，我确定它在其他地方（无论是在外部源文件还是库中）被完整定义了。所以这是函数声明，我希望能够从我的程序中调用这个函数。”然后编译器和链接器会按照一组预定义的规则来查找函数定义。我们将在本书后面更详细地讨论这些内容。

通常，我们将函数声明放在头文件（.h 文件）中，而将函数定义放在源文件（.c 文件）中。这样，我们就将声明与实现（定义）分离开了。实际上，如果我们打开一个属于标准库的头文件，我们会看到其中有很多函数声明。在我们之前的示例中，为了说明问题，我们将函数声明放在了 .c 文件中。

例如，`printf` 函数是在 `<stdio.h>` 头文件中声明的。当我们想在主程序中使用 `printf` 函数时，我们必须包含这个头文件。

## 13.3 函数定义

函数定义是一个完整的函数，包含函数签名和函数体。要定义一个函数，我们使用以下蓝图：

```c
some_type function_name(optional_parameters_declarations)
{
    // 包含声明和语句的函数体
    return some_value; // 可选的返回语句
}
```

要定义一个输出简单消息且不接受任何参数的简单函数，我们编写：

```c
#include <stdio.h>
void myFunction(void)
{
    printf("函数已定义。\n");
}
int main(void)
{
    myFunction();
}
```

*输出：*

```
函数已定义。
```

要定义一个返回两个整数参数之和的 int 类型函数，我们编写：

```c
#include <stdio.h>
int myFunction(int x, int y)
{
    return x + y;
}
int main(void)
{
    int myresult = myFunction(10, 20);
    printf("结果是：%d\n", myresult);
}
```

*输出：*

```
结果是：30
```

虽然函数声明可以放在另一个函数体内，但函数定义必须放在任何其他函数体（包括 `main` 函数）之外。我们说我们将函数定义放在*文件作用域*中。

注意我们是如何将 `myFunction` 的定义放在 `main` 的定义之前的。如果我们将用户自定义函数的定义放在 `main` 的定义之后，将会出现编译器错误。编译器在 `main` 的函数体内遇到函数调用 `myFunction(10, 20);`，但不知道这是什么函数。为了解决这个问题，我们可以在 `main` 的函数体之前放置一个函数声明，并将函数定义放在 `main` 的函数体之后。现在程序可以成功编译：

```c
#include <stdio.h>
//函数声明
int myFunction(int x, int y);
int main(void)
{
    int myresult = myFunction(10, 20);
    printf("结果是：%d\n", myresult);
}
// 函数定义
int myFunction(int x, int y)
{
    return x + y;
}
```

*输出：*

```
结果是：30
```

## 13.4 参数和实参

参数是函数声明或函数定义中括号内的变量声明。一个函数可以有零个、一个或固定数量的参数。如果一个函数不接受任何参数，我们写成 `my_function_name(void)`。如果它有一个参数，我们使用以下蓝图：`my_function_name(some_type parameter_name)`。如果一个函数有固定数量的参数，我们使用逗号分隔的声明，例如 `my_function_name(some_type param_name1, some_type param_name2)`。

让我们编写一个示例来演示无参数函数的使用：

```c
#include 
void myFunction(void)
{
    printf("无参数函数。\n");
}
int main(void)
{
    myFunction();
}
```

*输出：*

```
无参数函数。
```

当我们定义一个不接受任何参数的函数时，我们使用 `(void)` 函数签名。调用函数时，我们只需使用函数调用运算符 `()`，如 `myFunction();`。

一个使用接受一个参数的函数的示例：

```c
#include 
int myFunction(int x)
{
    return x;
}
int main(void)
{
    int myresult;
    myresult = myFunction(5);
    printf("单参数函数结果：%d\n", myresult);
}
```

*输出：*

```
单参数函数结果：5
```

我们定义了一个接受一个参数的函数。函数定义中的 `x` 参数也称为*形式参数*。然后我们在主程序中调用该函数，并向其传递一个值 5。这个值被称为*实参*。因此，实参 5 替换了形式参数 `x`。无论函数中哪里出现了形式参数 `x`，我们现在都使用实际值 5 来进行所需的计算。

我们也可以使用局部变量作为实参。示例：

```c
#include 
int myFunction(int x)
{
    return x;
}
int main(void)
{
    int myint = 5;
    int myresult;
    myresult = myFunction(myint);
    printf("单参数函数结果：%d\n", myresult);
}
```

*输出：*

```
单参数函数结果：5
```

这里我们使用了局部变量 `myint` 作为函数实参。所以现在 `x` 获取了 `myint` 的值，即 5。更准确地说，它获取了 `myint` 值的一个副本，因为实参是*按值*传递的。函数会创建 `myint` 的一个副本，并对该副本进行操作。函数内部对参数所做的任何更改都不会影响原始的 `myint` 变量。

要使用具有多个参数的函数，我们可以编写：

```c
#include 
int myFunction(int x, int y)
{
    return x + y;
}
int main(void)
{
    int myresult;
    myresult = myFunction(10, 20);
    printf("双参数函数结果：%d\n", myresult);
}
```

*输出：*

```
双参数函数结果：30
```

在这个示例中，我们定义了一个接受两个参数的函数。我们使用逗号分隔参数声明，如 `(int x, int y)`。然后我们调用一个函数并提供两个逗号分隔的实参 10 和 20，如 `myFunction(10, 20)`。参数 `x` 现在取值为 10，参数 `y` 接收值为 20。

和之前一样，我们可以使用局部变量作为实参：

```c
#include 
int myFunction(int x, int y)
{
    return x + y;
}
int main(void)
{
    int a = 10;
    int b = 20;
    int myresult;
    myresult = myFunction(a, b);
    printf("双参数函数结果：%d\n", myresult);
}
```

*输出：*

```
双参数函数结果：30
```

## 13.4.1 传递参数

通常，参数可以通过*值*或*引用/指针/地址*传递。在 C 语言中，默认情况下所有参数都是通过*值*传递的。这里我们讨论这两种情况。

### 13.4.1.1 按值传递

当我们向函数传递参数时，函数会创建该参数值的内部副本，并操作该副本。原始参数值不受影响。例如，我们有一个函数，它有一个参数，并在函数体内为该参数赋予一个新值：

```c
#include 
void myFunction(int x)
{
    x = 456;
}
int main(void)
{
    int a = 123;
    printf("函数调用前的值: %d\n", a);
    myFunction(a);
    printf("函数调用后的值: %d\n", a);
}
```

*输出：*

```
函数调用前的值: 123
函数调用后的值: 123
```

该函数有一个参数 `x`，它接收参数 `a` 的值。函数创建了 `a` 的一个副本，并不影响原始的 `a` 变量。`a` 的值在函数调用前后保持不变。函数创建了 `a` 的临时副本并操作这些副本，而不是参数 `a` 本身。

### 13.4.1.2 按指针/地址传递

为了使用函数改变参数 `a` 的实际值，我们在函数签名中使用指针类型参数。当我们调用函数时，我们使用*取地址运算符* `&` 提供参数的地址。让我们重写前面的例子，使函数改变参数 `a` 的值：

```c
#include 
void myFunction(int *x)
{
    *x = 456;
}
int main(void)
{
    int a = 123;
    printf("函数调用前的值: %d\n", a);
    myFunction(&a);
    printf("函数调用后的值: %d\n", a);
}
```

*输出：*

```
函数调用前的值: 123
函数调用后的值: 456
```

该函数接受一个指向 `int` 的指针。然后它解引用该指针，并为指向的对象赋予一个新值。接着我们调用函数，不直接提供 `a` 作为参数名，而是使用 `&a` 提供 `a` 的地址。现在函数能够修改参数本身。这个技巧让我们能够模拟其他语言中存在的*按引用传递*的行为。

> **注意**
>
> 默认情况下，所有参数都是通过副本/值传递的，函数无法修改参数的值。使用指针参数和参数的地址，我们可以通过地址/引用传递参数，并改变参数的值。

## 13.5 返回语句

函数体内的 `return` 语句语法如下：

```c
return;
return some_expression_or_value;
```

`return` 语句将（程序流程的）控制权和一个值*返回*给调用者/调用函数。但在日常用语中，我们简单地说它*向我们的函数返回一个值*。然而，正确的说法是它*向我们的函数调用返回一个值*，即我们使用 `myFunction();` 语句调用函数的地方。一个返回硬编码整数值 10 的简单函数示例：

```c
#include 
int myFunction()
{
    return 10;
}
int main(void)
{
    int x;
    x = myFunction();
    printf("函数返回的值为: %d\n", x);
}
```

*输出：*

```
函数返回的值为: 10
```

`return` 语句会导致我们的函数退出。`return` 语句之后的语句将不会被执行。示例：

```c
#include 
int myFunction()
{
    return 10;
    printf("这条语句不会被执行。\n");
}
int main(void)
{
    int x;
    x = myFunction();
    printf("函数返回的值为: %d\n", x);
}
```

*输出：*

```
函数返回的值为: 10
```

一个函数可以有多个 `return` 语句。示例：

```c
#include 
int myFunction(int a)
{
    if (a > 0)
    {
        return 1;
    }
    if (a < 0)
    {
        return -1;
    }
    return 0;
}
int main(void)
{
    int x;
    x = myFunction(10);
    printf("函数返回的值为: %d\n", x);
}
```

*输出：*

```
函数返回的值为: 1
```

这个函数有三个 `return` 语句，但只有一个会被执行。当遇到其中任何一个时，函数会将值和控制权返回给调用者。函数体中剩余的语句将不会被执行。此处使用返回值 1、0 和 -1 仅用于说明目的。