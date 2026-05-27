# 16. 运行时错误与异常

异常用于在程序中指示错误或意外情况。虽然存在其他错误处理机制，但异常通常能产生更简单、更清晰的代码，并且不太可能遗漏错误。特别是与`RAII 原则`（“资源获取即初始化”的缩写）结合使用时，我们将展示异常构成了现代 C++ 中一些最有效编程模式的基础。

在本章中，你将学习

*   什么是异常以及何时应使用异常

*   如何使用异常来指示错误情况

*   如何在代码中处理异常

*   如果忽略处理异常会发生什么

*   `RAII` 代表什么，以及该惯用法如何有助于编写异常安全的代码

*   何时使用 `noexcept` 说明符

*   为什么在析构函数中使用异常时要格外小心

*   标准库中定义了哪些类型的异常

## 处理错误

错误处理是成功编程的基本要素。你需要让程序具备应对潜在错误和异常事件的能力，而这通常比编写正常情况下的代码需要更多精力。每当程序访问文件、数据库、网络位置、打印机等资源时，都可能发生意外状况——USB 设备被拔出、网络连接中断、硬件错误发生等等。即使没有外部错误源，你的代码也难免存在缺陷，大多数非平凡的算法在面对模糊或意外输入时也时常会失败。错误处理代码的质量决定了程序的健壮性，并且通常是提升程序用户友好度的关键因素。它还会显著影响代码纠错或为应用添加功能的难易程度。

并非所有错误都同等重要，错误的性质决定了最佳处理方式。通常你不会对程序正常运行中发生的错误使用异常。在许多情况下，你会在错误发生处直接处理它们。例如，当用户输入数据时，错误可能导致无效输入，但这并非严重问题。检测这类错误通常相当容易，最合适的做法往往是直接丢弃输入并提示用户重新输入数据。此时，错误处理代码与处理整体输入流程的代码是整合在一起的。一般来说，只有当发现错误的函数无法从错误中恢复时，才应使用异常。使用异常来指示错误的一个主要优势在于，错误处理代码与导致错误的代码完全分离。

关键在于，`异常`（exception）这个名称恰如其分。异常应仅用于指示`异常`情况——那些在程序正常流程中不应发生、需要特别关注的事件。你绝对不应在程序正常执行过程中使用异常——例如，用异常从函数返回结果。在验证用户是否输入正确密码以解密文件的函数中，你不会用异常来指示密码错误，而是直接返回`false`。用户输错一两次密码是完全正常的（只有第三次你才会真正警惕，对吧，以免被锁定？）。然而，如果因磁盘读取失败导致文件读取错误，那么或许可以考虑抛出异常。

提示

异常绝非唯一的错误指示机制。如第 9 章所述，C++23 的`std::expected<>`有时也是一个值得考虑的替代方案。但归根结底，对于大多数应用而言，异常仍然是目前最具可扩展性、非侵入性且非重复性的机制。许多对异常的恐惧（请相信我们，这种恐惧相当普遍！）都是被误导的。当你仅在异常情况下使用异常时，异常对性能（时间和空间两方面）的影响几乎总是可以忽略不计。异常也不会比任何替代方案导致更多资源泄漏；无论是否使用异常，如果你不采用 `RAII` 技术（本章将解释），你*必定*会泄漏资源。即使是未捕获异常（见后文）会导致程序终止这一点，在大多数情况下也是好事（在意外失败后继续运行可能导致或加剧数据损坏、数据丢失、硬件故障等问题）。所以，不要急于抛弃异常作为你的主要错误处理机制！

## 理解异常

`异常`是一个临时对象，可以是任何类型，用于指示错误。理论上，异常可以是基本类型，如`int`或`const char*`，但通常更合适的是类类型的对象。异常对象的目的是将信息从错误发生点传递到处理错误的代码。在许多情况下，涉及的信息不止一条，因此使用类类型的对象是最佳方式。

当你在代码中识别出问题时，可以通过`抛出`（throwing）异常来指示错误。术语`抛出`形象地描述了这一过程：异常对象被抛向另一段`捕获`（catches）异常并处理它的代码。如果要捕获异常，可能抛出异常的代码必须位于一个称为`try`块的特殊块内。如果不在`try`块内的语句抛出了异常，或者`try`块内的语句抛出了未被捕获的异常，程序将终止。我们将在本章稍后进一步讨论这一点。

`try`块之后紧跟一个或多个`catch`块。每个`catch`块包含处理特定类型异常的代码；因此，`catch`块有时也被称为异常`处理器`。所有处理导致异常抛出的错误的代码都位于`catch`块中，这些块与一切正常时执行的代码完全分离。

图 16-1 展示了一个`try`块，它是一个由花括号括起来的普通块，前面带有`try`关键字。每次执行`try`块时，它可能抛出多种不同类型的异常。因此，一个`try`块后面可以跟多个`catch`块，每个块处理一种不同类型的异常。`catch`块是一个由花括号括起来的普通块，前面带有`catch`关键字。`catch`块处理的异常类型由`catch`关键字后括号内的单个参数标识。

![](img/326945_7_En_16_Fig1_HTML.png)

伪代码展示了 try 和 catch 块。可能抛出异常的代码位于 try 块内，而处理异常的代码位于 catch 块中，这些 catch 块按顺序检查，控制权会转移到第一个参数类型通过隐式转换匹配的 catch 块。

图 16-1

try 块及其 catch 块

`catch`块中的代码仅在抛出匹配类型的异常时执行。如果`try`块没有抛出异常，则`try`块后的所有`catch`块都不会执行。`try`块总是从左花括号后的第一条语句开始执行。

### 抛出异常

现在正是时候抛出一个异常，看看会发生什么。虽然你应该始终使用类对象作为异常（本章后面会这样做），但我们将从基本类型开始，因为这能让代码在解释原理时保持简单。你可以使用 *throw 表达式* 来抛出异常，该表达式通过 `throw` 关键字编写。示例如下：

```cpp
try
{
// 可能抛出异常的代码必须放在 try 块中...
if (test > 5)
throw "test is greater than 5";    // 抛出类型为 const char* 的异常
// 仅当异常未抛出时，才会执行此代码...
}
catch (const char* message)
{
// 处理异常的代码...
// ...当抛出类型为 'char*' 或 'const char*' 的异常时执行
std::println(R"(message caught - value is "{}")", message);
}
```

如果 `test` 的值大于 `5`，`throw` 语句就会抛出一个异常。在此例中，异常是字面量 `"test is greater than 5"`。控制权会立即从 `try` 块转移到第一个能处理所抛出异常类型（`const char*`）的处理程序。这里只有一个处理程序，它恰好能捕获类型为 `const char*` 的异常，因此 `catch` 块中的语句会执行，并显示捕获到的异常值。请注意，我们使用了原始字符串字面量（参见第 7 章）来避免在格式字符串中转义双引号字符 "。

让我们在一个实际示例中尝试异常，该示例将抛出类型为 `int` 和 `const char*` 的异常。输出语句有助于你理解控制流程：

```cpp
// Ex16_01.cpp – 抛出与捕获异常
import std;
int main()
{
for (int i {}; i < 5; ++i)
{
try
{
if (i < 2)
throw i;
if (i > 3)
throw "Here is another!";
std::println("End of the try block");
}
catch (int i)     // 捕获类型为 int 的异常
{
std::println("i caught - value is {}", i);
}
catch (const char* message)    // 捕获类型为 char* 的异常
{
std::println(R"(message caught - value is "{}")", message);
}
std::println("End of the for loop body (after the catch blocks) - i is {}", i);
}
}
```

该示例产生以下输出：

```
i caught - value is 0
End of the for loop body (after the catch blocks) - i is 0
i caught - value is 1
End of the for loop body (after the catch blocks) - i is 1
i not thrown - value is 2
End of the try block
End of the for loop body (after the catch blocks) - i is 2
i not thrown - value is 3
End of the try block
End of the for loop body (after the catch blocks) - i is 3
i not thrown - value is 4
message caught - value is "Here is another!"
End of the for loop body (after the catch blocks) - i is 4
```

`for` 循环内的 `try` 块包含的代码会在 `i`（循环计数器）小于 `2` 时抛出类型为 `int` 的异常，并在 `i` 大于 `3` 时抛出类型为 `const char*` 的异常。抛出异常会立即将控制权转移出 `try` 块，因此 `try` 块末尾的输出语句仅在未抛出异常时执行。输出结果也证实了这一点。只有当 `i` 的值为 `2` 或 `3` 时，你才会看到最后一条语句的输出。对于 `i` 的其他所有值，都会抛出异常，因此该输出语句不会执行。

第一个 `catch` 块紧跟在 `try` 块之后。一个 `try` 块的所有异常处理程序必须紧随 `try` 块之后。如果你在 `try` 块和第一个 `catch` 块之间，或是在连续的 `catch` 块之间放置任何代码，程序将无法编译。第一个 `catch` 块处理类型为 `int` 的异常，从输出中可以看出，当第一个 `throw` 语句执行时，它会被执行。你还可以看到，在这种情况下，下一个 `catch` 块并未执行。此处理程序执行完毕后，控制权会直接传递到循环末尾的最后一条语句。

第二个处理程序处理类型为 `char*` 的异常。当抛出异常 `"Here is another!"` 时，控制权会从 `throw` 语句直接传递到此处理程序，跳过前一个 `catch` 块。如果没有抛出异常，则两个 `catch` 块都不会执行。你可以将这个 `catch` 块放在前一个处理程序之前，程序同样能正常工作。在这种情况下，处理程序的顺序无关紧要，但并非总是如此。本章后面你会看到处理程序顺序很重要的例子。

无论处理程序是否执行，输出中标识循环迭代结束的语句都会执行。捕获到的异常不会终止程序——当然，除非你希望如此——在这种情况下，你可以在 `catch` 块中终止程序。如果导致异常的问题可以在处理程序内部解决，那么程序就可以继续运行。

### 异常处理过程

通过这个例子，你应该对抛出异常时的事件顺序有了相当清晰的认识。不过，后台还会发生其他一些事情；如果你思考一下控制权是如何从 `try` 块转移到 `catch` 块的，或许能猜到其中一些。`throw` / `catch` 的事件序列在图 16-2 中进行了概念性说明。

![](img/326945_7_En_16_Fig2_HTML.png)

一个伪代码展示了：throw 表达式用于初始化临时对象，所有自动对象的析构函数被调用，通过匹配异常类型来处理参数类型，使用异常的副本初始化参数，以及当处理程序结束时，代码必须结束，否则执行继续。

图 16-2

抛出与捕获异常背后的机制

当然，`try` 块是一个语句块，并且你知道语句块定义了一个作用域。抛出异常会立即离开 `try` 块，因此在抛出异常之前，`try` 块内定义的所有自动对象都会被销毁。当处理程序代码执行时，`try` 块中创建的所有自动对象都不复存在，这一点至关重要；这意味着你绝不能抛出一个指向 `try` 块内局部对象的指针作为异常对象。这也是为什么在抛出过程中异常对象会被复制的原因。

因为 `throw` 表达式用于初始化一个临时对象，所以你可以抛出 `try` 块内的局部*对象*，但不能抛出指向局部对象的*指针*。该对象的副本用于初始化被选中处理异常的 `catch` 块的参数。

`catch` 块也是一个语句块，因此当 `catch` 块执行完毕时，其内部的所有自动对象（包括参数）都将被销毁。除非你使用例如 `return` 语句将控制权转移出 `catch` 块，否则执行将继续从该 `try` 块最后一个 `catch` 块之后的语句开始。一旦为某个异常选择了处理程序并将控制权传递给它，该异常就被视为已处理。即使 `catch` 块为空且不执行任何操作，也是如此。

### 导致抛出异常的代码

在本节讨论的开头，我们提到 `try` 块用于封装可能抛出异常的代码。然而，这并不意味着抛出异常的代码必须物理上位于 `try` 块的花括号之间。它只需要逻辑上位于 `try` 块内部即可。如果在 `try` 块内调用了一个函数，那么该函数中抛出且未被捕获的任何异常，都可以被该 `try` 块的某个 `catch` 块捕获。图 16-3 展示了这一示例。`try` 块内显示了两个函数调用：`fun1()` 和 `fun2()`。在这两个函数中抛出的 `ExceptionType` 类型的异常，都可以被 `try` 块后面的 `catch` 块捕获。函数中抛出但未被捕获的异常，可能会被传递给上一级的调用函数。如果在那里仍未捕获，则可以继续向上传递一级；图 16-3 中 `fun3()` 被 `fun1()` 调用时抛出的异常就说明了这一点。`fun1()` 中没有 `try` 块，因此 `fun3()` 抛出的异常将被传递给调用 `fun1()` 的函数。如果异常到达一个没有更多 `catch` 处理程序的层级，并且仍然未被捕获，那么程序通常会被终止（我们稍后将更详细地讨论未捕获异常后会发生什么）。

![](img/326945_7_En_16_Fig3_HTML.png)

一个伪代码，展示了在 try 块内抛出异常。fun1 调用 fun3，在 fun3 中抛出了异常，因此该异常被传递给 fun1 并正常返回，因为 fun1 中没有 try 块。

图 16-3
由 try 块内调用的函数抛出的异常

当然，如果同一个函数在程序的不同位置被调用，该函数体中的代码可能抛出的异常，可以在不同时间由不同的 `catch` 块处理。你可以在图 16-4 中看到这种情况的一个示例。

![](img/326945_7_En_16_Fig4_HTML.png)

一个伪代码，展示了同一个函数名出现在不同的 try 块中。在执行代码时调用了 fun1。它位于顶部的 try 块内，而当同一个函数 fun1 从另一个 try 块调用时，它则在底部的 try 块内执行。

图 16-4
从不同的 try 块内调用同一个函数

由于第一个 `try` 块中的调用，该 `try` 块的 `catch` 块会处理 `fun1()` 抛出的所有 `ExceptionType` 类型的异常。当 `fun1()` 在第二个 `try` 块中被调用时，该 `try` 块的 `catch` 处理程序会处理抛出的任何 `ExceptionType` 类型的异常。由此你应该能够看出，你可以选择在最有利于程序结构和操作的层级处理异常。在极端情况下，你可以通过在 `main()` 函数中将代码封装在一个 `try` 块中，并附加一系列合适的 `catch` 块，来捕获程序中任何地方产生的所有异常。

### 嵌套的 try 块

你可以将一个 `try` 块嵌套在另一个 `try` 块内部。每个 `try` 块都有自己的一组 `catch` 块，用于处理可能在其内部抛出的异常，并且 `try` 块的 `catch` 块仅针对在该 `try` 块内部抛出的异常被调用。此过程如图 16-5 所示。

![](img/326945_7_En_16_Fig5_HTML.png)

一个伪代码，展示了嵌套的 try 块。它包括内部 try 块和外部 try 块，内部 try 块中抛出的异常由 catch 异常类型 1 处理，外部 try 块中抛出的异常由 catch 异常类型 2 处理。

图 16-5
嵌套的 try 块

图 16-5 为每个 `try` 块显示了一个处理程序，但通常可能有多个。`catch` 块捕获不同类型的异常，但它们也可以捕获相同类型的异常。当内部 `try` 块中的代码抛出异常时，其处理程序优先处理该异常。系统会检查该 `try` 块的每个处理程序是否有匹配的参数类型，如果没有匹配的，则外部 `try` 块的处理程序才有机会捕获该异常。你可以根据需要，以这种方式将 `try` 块嵌套到适合应用程序的任何深度。

当外部 `try` 块中的代码抛出异常时，即使产生异常的语句位于内部 `try` 块之前，该块的 `catch` 处理程序也会处理它。内部 `try` 块的 `catch` 处理程序永远不会参与处理外部 `try` 块内代码抛出的异常。两个 `try` 块内的代码都可能调用函数，在这种情况下，函数体中的代码逻辑上位于调用它的 `try` 块内。

## 将类对象用作异常

你可以将任何类型的类对象作为异常抛出。然而，异常对象的目的是向处理程序传达出错信息。因此，通常需要定义一个特定的异常类，专门用于表示某一类问题。这可能是特定于应用程序的，但你的异常类对象几乎总是包含某种解释问题的消息，可能还包含某种错误代码。你还可以安排异常对象以任何适当的形式提供关于错误来源的额外信息。

让我们定义一个简单的异常类。我们将在模块中完成此操作，模块名取一个相当通用的名称 `troubles`，因为稍后我们还会向该模块添加更多异常类型：

```
// Troubles.cppm – 异常类
export module troubles;
import std;
export class Trouble
{
public:
    explicit Trouble(std::string_view message = "There's a problem")
        : m_message {message}
    {}
    std::string_view what() const { return m_message; }
private:
    std::string m_message;
};
```

`Trouble` 类的对象仅存储一条指示问题的消息，因此非常适合作为简单的异常对象。构造函数参数列表中定义了一条默认消息，因此你可以使用默认构造函数来获取包含默认消息的对象。当然，是否应该使用此类默认消息完全是另一回事。请记住，通常的想法是提供有关问题原因的信息，以帮助进行问题诊断。`what()` 成员函数返回当前消息。为了保持异常处理逻辑的可管理性，你的函数应确保异常类的成员函数不会抛出异常。在本章后面，你将看到如何显式地表明某个成员函数永远不会抛出异常。

让我们通过抛出几个类对象来看看会发生什么。与之前的示例一样，我们不会费心去制造错误。我们只是抛出异常对象，以便你可以观察它们在不同情况下的行为。我们将通过一个简单的示例来练习这个异常类，该示例在循环中抛出一些异常对象：

```
// Ex16_02.cpp – 抛出一个异常对象
import std;
import troubles;
void trySomething(int i);

int main()
{
    for (int i {}; i < 2; ++i)
    {
        try
        {
            trySomething(i);
        }
        catch (const Trouble& t)
        {
            // 似乎出了什么问题？
            std::println("Exception: {}", t.what());
        }
    }
}

void trySomething(int i)
{
    // 尝试做某事时总会遇到麻烦...
    if (i == 0)
        throw Trouble {};
    else
        throw Trouble {"Nobody knows the trouble I've seen..."};
}
```

这将产生以下输出：

```
Exception: There's a problem
Exception: Nobody knows the trouble I've seen...
```

在 `for` 循环期间，`trySomething()` 抛出了两个异常对象。第一个由 `Trouble` 类的默认构造函数创建，因此包含默认消息字符串。第二个异常对象在 `if` 语句的 `else` 子句中抛出，包含一条作为参数传递给构造函数的消息。`catch` 块捕获了这两个异常对象。

`catch` 块的参数是一个引用。如果你没有将 `catch` 块的参数指定为引用，那么它将在被捕获时被复制——这完全没有必要。当异常对象被抛出时，事件的顺序是：首先使用该对象初始化一个临时对象，然后原始对象被销毁，因为 `try` 块退出，该对象超出作用域。然后，这个临时对象被传递给 catch 处理程序——如果参数是引用，则通过引用传递。如果你想观察这些事件的发生，只需向 `Trouble` 类添加一个包含一些输出语句的复制构造函数和析构函数即可。

### 将 Catch 处理程序与异常匹配

我们之前说过，`try` 块后面的处理程序会按照它们在代码中出现的顺序进行检查，并且第一个参数类型与异常类型匹配的处理程序将被执行。对于基本类型（而非类类型）的异常，需要与 `catch` 块中的参数进行精确类型匹配。对于类对象的异常，可以应用隐式转换来将异常类型与处理程序的参数类型进行匹配。当参数类型与抛出的异常类型进行匹配时，以下情况被视为匹配：

*   参数类型与异常类型相同，忽略 `const`。
*   参数类型是异常类类型的直接或间接基类，或者是对异常类直接或间接基类的引用，忽略 `const`。
*   异常和参数都是指针，并且异常类型可以隐式转换为参数类型，忽略 `const`。

这里列出的可能类型转换对如何排列 `try` 块的 `catch` 块顺序有影响。如果你有多个处理同一类层次结构中异常类型的处理程序，那么最派生的类类型必须出现在最前面，而最基础的类类型必须出现在最后。如果基类型的处理程序出现在该基类派生类型的处理程序之前，那么基类型将始终被选中来处理派生类的异常。换句话说，派生类型的处理程序永远不会被执行。

让我们向包含 `Trouble` 类的模块中再添加几个异常类，并将 `Trouble` 作为它们的基类。以下是添加了额外类定义后模块文件的内容：

```
// troubles.cppm – 异常类
export module troubles;
import std;
export class Trouble
{
public:
    explicit Trouble(std::string_view message = "There's a problem") : m_message {message} {}
    virtual ~Trouble() = default;   // 基类必须有一个虚析构函数！
    virtual std::string_view what() const { return m_message; }
private:
    std::string m_message;
};

// 派生异常类
export class MoreTrouble : public Trouble
{
public:
    explicit MoreTrouble(std::string_view str = "There's more trouble...")
        : Trouble {str}
    {}
};

// 派生异常类
export class BigTrouble : public MoreTrouble
{
public:
    explicit BigTrouble(std::string_view str = "Really big trouble...")
        : MoreTrouble {str}
    {}
};
```

请注意，基类的 `what()` 成员和析构函数已被声明为 `virtual`。因此，`what()` 函数在从 `Trouble` 派生的类中也是虚函数。这里差别不大，但原则上它允许派生类重新定义 `what()`。不过，记住在基类中声明虚析构函数是重要的。除了消息的默认字符串不同之外，派生类没有向基类添加任何内容。通常，仅仅拥有不同的类名就可以区分不同类型的问题。当某种问题出现时，你只需抛出特定类型的异常；类的内部结构不必不同。使用不同的 `catch` 块来捕获每个类类型，提供了区分不同问题的方法。以下是抛出 `Trouble`、`MoreTrouble` 和 `BigTrouble` 类型异常以及捕获它们的处理程序的代码：

```
// Ex16_03.cpp – 在层次结构中抛出和捕获对象
import std;
import troubles;

int main()
{
    for (int i {}; i < 7; ++i)
    {
        try
        {
            if (i == 3)
                throw Trouble{};
            else if (i == 5)
                throw MoreTrouble{};
            else if (i == 6)
                throw BigTrouble{};
        }
        catch (const BigTrouble& t)
        {
            std::println("BigTrouble object caught: {}", t.what());
        }
        catch (const MoreTrouble& t)
        {
            std::println("MoreTrouble object caught: {}", t.what());
        }
        catch (const Trouble& t)
        {
            std::println("Trouble object caught: {}", t.what());
        }
        std::println("End of the for loop (after the catch blocks) - i is {}", i);
    }
}
```

以下是输出结果：

```
End of the for loop (after the catch blocks) - i is 0
End of the for loop (after the catch blocks) - i is 1
End of the for loop (after the catch blocks) - i is 2
Trouble object caught: There's a problem
End of the for loop (after the catch blocks) - i is 3
End of the for loop (after the catch blocks) - i is 4
MoreTrouble object caught: There's more trouble...
End of the for loop (after the catch blocks) - i is 5
BigTrouble object caught: Really big trouble...
End of the for loop (after the catch blocks) - i is 6
```

在 `for` 循环内部，`Trouble`、`MoreTrouble` 和 `BigTrouble` 类型的对象被作为异常抛出。这些对象在抛出时被构造，这与异常处理的常见情况一致。抛出的对象类型取决于循环变量 `i` 的值。每个 `catch` 块都包含不同的消息，因此输出显示了抛出异常时选择了哪个 `catch` 处理程序。在两个派生类型的处理程序中，继承的 `what()` 函数仍然返回消息。请注意，与上一个示例一样，每个 `catch` 块的参数类型都是引用。使用引用的一个原因是避免对异常对象进行不必要的复制。在下一个示例中，你将看到另一个更关键的原因，说明为什么应该始终在处理程序中使用引用参数。

每个处理程序都会显示抛出对象中包含的消息，从输出中可以看出，每个处理程序都被调用来对应所抛出异常的类型。处理程序的顺序很重要，因为异常与处理程序的匹配方式以及异常类类型之间的关联性。让我们更深入地探讨这一点。

### 使用基类处理程序捕获派生类异常

为了匹配`catch`块参数，派生类类型的异常会被隐式转换为基类类型，因此你可以使用单个处理程序捕获上一个示例中抛出的所有异常。你可以修改上一个示例来观察这一情况。只需从上一个示例的`main()`中删除或注释掉两个派生类的处理程序：

```
// Ex16_04.cpp – 使用基类处理程序捕获异常
import std;
import troubles;
int main()
{
for (int i {}; i < 7; ++i)
{
try
{
if (i == 3)
throw Trouble{};
else if (i == 5)
throw MoreTrouble{};
else if (i == 6)
throw BigTrouble{};
}
catch (const Trouble& t)
{
std::println("Trouble object caught: {}", t.what());
}
std::println("End of the for loop (after the catch blocks) - i is {}", i);
}
}
```

程序现在产生以下输出：

```
End of the for loop (after the catch blocks) - i is 0
End of the for loop (after the catch blocks) - i is 1
End of the for loop (after the catch blocks) - i is 2
Trouble object caught: There's a problem
End of the for loop (after the catch blocks) - i is 3
End of the for loop (after the catch blocks) - i is 4
Trouble object caught: There's more trouble...
End of the for loop (after the catch blocks) - i is 5
Trouble object caught: Really big trouble...
End of the for loop (after the catch blocks) - i is 6
```

参数类型为`const Trouble&`的`catch`块现在捕获了`try`块中抛出的所有异常。如果`catch`块中的参数是基类的引用，那么它将匹配任何派生类异常。因此，尽管输出对每个异常都声称“捕获到`Trouble`对象”，但输出实际上对应于从`Trouble`派生的其他类的对象。

当异常通过引用传递时，动态类型得以保留。为了验证这一点，你可以使用`typeid()`运算符获取动态类型并显示它。只需将处理程序的代码修改为以下内容：

```
catch (const Trouble& t)
{
std::println("{} object caught: {}", typeid(t).name(), t.what());
}
```

请记住，`typeid()`运算符返回一个`type_info`类的对象，调用其`name()`成员会返回类名。通过此代码修改，输出显示派生类异常仍然保留其动态类型，即使异常处理程序中的引用指向基类。作为记录，此版本程序的输出如下所示：

```
End of the for loop (after the catch blocks) - i is 0
End of the for loop (after the catch blocks) - i is 1
End of the for loop (after the catch blocks) - i is 2
class Trouble object caught: There's a problem
End of the for loop (after the catch blocks) - i is 3
End of the for loop (after the catch blocks) - i is 4
class MoreTrouble object caught: There's more trouble...
End of the for loop (after the catch blocks) - i is 5
class BigTrouble object caught: Really big trouble...
End of the for loop (after the catch blocks) - i is 6
```

注意

如果你的编译器的`typeid()`运算符版本导致名称被修饰，那么程序输出中异常类的名称可能看起来不太美观。这在第15章中已经讨论过。为了说明方便，我们将始终以未修饰、人类可读的格式显示结果。

尝试将处理程序的参数类型改为`Trouble`，以便通过值而不是引用捕获异常：

```
catch (Trouble t)
{
std::println("{} object caught: {}", typeid(t).name(), t.what());
}
```

此版本的程序产生以下输出：

```
End of the for loop (after the catch blocks) - i is 0
End of the for loop (after the catch blocks) - i is 1
End of the for loop (after the catch blocks) - i is 2
class Trouble object caught: There's a problem
End of the for loop (after the catch blocks) - i is 3
End of the for loop (after the catch blocks) - i is 4
class Trouble object caught: There's more trouble...
End of the for loop (after the catch blocks) - i is 5
class Trouble object caught: Really big trouble...
End of the for loop (after the catch blocks) - i is 6
```

在这里，派生类对象仍然选择了`Trouble`处理程序，但动态类型没有被保留。这是因为参数是使用基类拷贝构造函数初始化的，因此与派生类相关的任何属性都会丢失。原始派生类对象中只有基类子对象被保留。这是*对象切片*的一个例子，之所以发生这种情况，是因为基类拷贝构造函数对派生对象一无所知。如第14章所述，对象切片是由按值传递对象引起的常见错误来源。这让我们得出一个不可避免的结论：你应该*始终*在`catch`块中使用引用参数：

提示

异常处理的金科玉律是始终*按值抛出，按引用捕获*（通常是`const`引用）。换句话说，你不应该抛出`new`出来的异常（绝对不要指向局部对象的指针），也不应该按值捕获异常对象。显然，按值捕获会导致冗余的复制，但这还不是最糟糕的。按值捕获可能会切掉异常对象的部分内容。这一点如此重要的原因是，它可能恰好切掉你诊断错误发生原因和过程所需的那部分宝贵信息！

## 重新抛出异常

当处理程序捕获到异常时，可以*重新抛出*该异常，以便外层`try`块的处理程序能够捕获它。你可以使用仅包含`throw`关键字的语句重新抛出当前异常：

```
throw;    // 重新抛出异常
```

这种方式会重新抛出已有的异常对象，而不会复制它。当某个处理程序捕获了多个派生类类型的异常，并发现异常类型需要被传递到另一层级的`try`块时，你可能会选择重新抛出异常。在重新抛出异常之前，你可能希望记录或日志记录程序中抛出异常的位置。或者，在将异常重新抛出给调用函数处理之前，你可能需要清理某些资源——释放内存、关闭数据库连接等。

请注意，从内部`try`块重新抛出异常并不会使该异常可供内部`try`块的其他处理程序使用。当处理程序正在执行时，任何抛出的异常（包括当前异常）都需要由*包围*当前处理程序的`try`块的处理程序捕获，如图16-6所示。重新抛出的异常不会被复制，这一点非常重要，尤其是当异常是初始化基类引用参数的派生类对象时。我们将通过一个示例来演示这一点。

![](img/326945_7_En_16_Fig6_HTML.png)

伪代码展示了重新抛出异常的过程。它包含外层和内层 try 块。处理程序捕获内层 try 块中抛出的异常，throw 块在不复制的情况下重新抛出异常，以便其能被捕获，而处理程序则捕获内层 try 块中重新抛出的异常。

图 16-6 重新抛出异常

本示例抛出`Trouble`、`MoreTrouble`和`BigTrouble`异常对象，然后重新抛出其中一些，以展示该机制的工作原理：

```
// Ex16_05.cpp – 重新抛出异常
import std;
import troubles;
int main()
{
for (int i {}; i < 7; ++i)
{
try
{
try
{
if (i == 3)
throw Trouble{};
else if (i == 5)
throw MoreTrouble{};
else if (i == 6)
throw BigTrouble{};
}
catch (const Trouble& t)
{
if (typeid(t) == typeid(Trouble))
std::println("Trouble object caught in inner block: {}", t.what());
else
throw;     // 重新抛出当前异常
}
}
catch (const Trouble& t)
{
std::println("{} object caught in outer block: {}", typeid(t).name(), t.what());
}
std::println("End of the for loop (after the catch blocks) - i is {}", i);
}
}
```

本示例显示以下输出：

```
End of the for loop (after the catch blocks) - i is 0
End of the for loop (after the catch blocks) - i is 1
End of the for loop (after the catch blocks) - i is 2
Trouble object caught in inner block: There's a problem
End of the for loop (after the catch blocks) - i is 3
End of the for loop (after the catch blocks) - i is 4
class MoreTrouble object caught in outer block: There's more trouble...
End of the for loop (after the catch blocks) - i is 5
class BigTrouble object caught in outer block: Really big trouble...
End of the for loop (after the catch blocks) - i is 6
```

`for`循环的工作方式与上一个示例相同，但这次有一个`try`块嵌套在另一个`try`块内部。与上一个示例相同的异常对象序列在内层`try`块中抛出，所有异常对象都被匹配的`catch`块捕获，因为参数是对基类`Trouble`的引用。`catch`块中的`if`语句测试传入对象的类类型，如果类型为`Trouble`，则执行输出语句。对于任何其他类型的异常，异常会被重新抛出，因此可供外层`try`块的`catch`块捕获。该参数也是对`Trouble`的引用，因此它能捕获所有派生类对象。输出显示它捕获了重新抛出的对象，并且这些对象仍保持原始状态。

你可能会认为内层`try`块处理程序中的`throw`语句等同于以下语句：

```
throw t;      // 重新抛出当前异常
```

毕竟，你只是在重新抛出异常，不是吗？答案是否定的；这里有一个关键区别。如果你对程序代码进行此修改并再次运行，你将得到以下输出：

```
End of the for loop (after the catch blocks) - i is 0
End of the for loop (after the catch blocks) - i is 1
End of the for loop (after the catch blocks) - i is 2
Trouble object caught in inner block: There's a problem
End of the for loop (after the catch blocks) - i is 3
End of the for loop (after the catch blocks) - i is 4
class Trouble object caught in outer block: There's more trouble...
End of the for loop (after the catch blocks) - i is 5
class Trouble object caught in outer block: Really big trouble...
End of the for loop (after the catch blocks) - i is 6
```

指定了显式异常对象的语句是在抛出一个新异常，而不是重新抛出原始异常。这会导致原始异常对象被复制，使用`Trouble`类的复制构造函数。这又是那个令人头疼的对象切片问题！每个对象的派生部分被切掉，因此每种情况下只剩下基类子对象。从输出中可以看到，`typeid()`运算符将所有异常标识为`Trouble`类型。

提示

始终按值抛出，按`const`引用捕获，并使用`throw;`语句重新抛出。

## 未处理的异常

如果抛出的异常未被直接或间接捕获（即，如前所述，不必在同一函数内捕获），程序会立即终止。而且你应该预料到这种终止会相当突然。首先，静态对象的析构函数将不再被调用；也无法保证调用栈上仍分配的任何对象的析构函数会被执行。换句话说，程序基本上会立即*崩溃*。

注意

实际上，如果异常未被捕获，会调用`std::terminate()`，默认情况下它会调用`std::abort()`，而`abort()`默认会触发程序的突然终止。未捕获异常的此事件序列如图16-7所示。

你可以通过向`std::set_terminate()`传递函数指针来覆盖`std::terminate()`的行为。然而，很少推荐这样做，应仅保留用于（双关语……）特殊情况。此外，在终止处理程序中允许执行的操作也有限。可接受的用途包括确保某些关键资源被正确清理，或编写所谓的*崩溃转储*文件，以便客户发送给你进行进一步诊断。这些主题对于本书来说过于深入，无需进一步讨论。但无论你做什么，一旦`std::terminate()`被触发，绝不能试图让程序继续运行。`std::terminate()`的定义表明它是在发生*不可恢复的错误*后调用的；任何恢复尝试都会导致未定义行为。你的终止处理程序必须以两个函数调用之一结束：`std::abort()`或`std::_Exit()`。这两个函数都会结束程序而不执行任何进一步清理（两者的区别在于`std::_Exit()`允许你决定终止进程向环境返回哪个错误码）。

![](img/326945_7_En_16_Fig7_HTML.png)

伪代码。程序中未捕获的异常会导致调用 terminate 函数，该函数会调用默认的 terminate 处理函数，进而调用 abort 函数。

图 16-7 未捕获的异常

在未捕获异常后终止程序听起来可能很严厉，但还有什么其他选择呢？请记住，通常只有在发生意外且不可恢复、需要进一步关注的事情时才会抛出异常。如果结果发现没有适当的代码来处理这个错误，还能有什么其他行动方案？程序本质上处于某种意外、错误的状态，因此若无其事地继续运行通常只会导致更多、甚至可能更严重的错误。这些次要错误可能更难诊断。唯一明智的做法是停止执行。

## 捕获所有异常

你可以使用省略号`(...)`作为`catch`块的参数规范，以指示该块应处理任何异常：

```cpp
try
{
    // 可能抛出异常的代码...
}
catch (...)
{
    // 处理任何异常的代码...
}
```

这个`catch`块处理任何类型的异常，因此这样的处理程序必须始终是`try`块处理程序序列中的最后一个。当然，你无法知道异常是什么，正如我们稍后将解释的，这通常会使你无法正确处理错误。请注意，即使你对异常一无所知，仍然可以像上一个示例那样重新抛出异常。

你可以修改上一个示例，通过使用省略号代替参数来捕获内部`try`块的所有异常：

```cpp
// Ex16_06.cpp – 捕获任何异常
import std;
import troubles;
int main()
{
    for (int i {}; i < 7; ++i)
    {
        try
        {
            try
            {
                if (i == 3)
                    throw Trouble{};
                else if (i == 5)
                    throw MoreTrouble{};
                else if (i == 6)
                    throw BigTrouble{};
            }
            catch (const BigTrouble& bt)
            {
                std::println("哦天哪，大麻烦。我们就在这里处理它。");
                // 不重新抛出...
            }
            catch (...)   // 捕获任何其他异常
            {
                std::println("我们捕获了其他东西！让我们重新抛出它。");
                throw;      // 重新抛出当前异常
            }
        }
        catch (const Trouble& t)
        {
            std::println("在外部块中捕获了 {} 对象: {}", typeid(t).name(), t.what());
        }
        std::println("for 循环结束（在 catch 块之后）- i 为 {}", i);
    }
}
```

这将产生以下输出：

```
for 循环结束（在 catch 块之后）- i 为 0
for 循环结束（在 catch 块之后）- i 为 1
for 循环结束（在 catch 块之后）- i 为 2
我们捕获了其他东西！让我们重新抛出它。
class Trouble 对象在外部块中捕获: There's a problem
for 循环结束（在 catch 块之后）- i 为 3
for 循环结束（在 catch 块之后）- i 为 4
我们捕获了其他东西！让我们重新抛出它。
class MoreTrouble 对象在外部块中捕获: There's more trouble...
for 循环结束（在 catch 块之后）- i 为 5
哦天哪，大麻烦。我们就在这里处理它。
for 循环结束（在 catch 块之后）- i 为 6
```

内部`try`块的最后一个`catch`块使用省略号作为参数规范，因此任何抛出但未被同一`try`块的其他`catch`块捕获的异常都将被此`catch`块捕获。每次捕获到异常时，都会显示一条消息，并将异常重新抛出，由外部`try`块的`catch`块捕获。在那里，其类型被正确识别，并显示其`what()`成员返回的字符串。`BigTrouble`类的异常将由相应的内部`catch`块处理；由于它们在那里没有被重新抛出，因此不会到达外部`catch`块。

警告

如果你的代码会抛出不同类型的异常，可能会倾向于使用捕获所有异常的块来一次性捕获它们。毕竟，这比为每种可能的异常类型枚举`catch`块的工作量要少。类似地，如果你调用的函数不太熟悉，快速添加一个捕获所有异常的块比研究这些函数可能抛出哪些异常类型要容易得多。然而，这很少是最佳方法。捕获所有异常的块有风险：它可能会捕获需要更具体处理的异常，或者掩盖意外的、危险的错误。它们也不允许进行太多的错误记录或诊断。我们经常在代码中遇到这样的模式：

```cpp
try
{
    doSomething();
}
catch (...)
{
    // 哎呀。出了点问题……让我们忽略发生了什么，然后祈祷吧……
}
```

注释通常不会真的包含“忽略错误并祈祷好运”这部分内容，但实际效果也差不多。这种模式背后的动机通常是“总比未捕获的异常要好”。但事实上，这多半只是程序员懒惰的表现。在交付稳定、容错的程序时，没有任何东西能替代经过深思熟虑的、正确的错误处理代码。正如我们在本章引言中所说，编写错误处理和恢复代码需要时间。因此，虽然全捕获块可能是诱人的捷径，但通常更推荐的做法是：明确检查你调用的函数可能抛出哪些异常类型，并针对每种类型，考虑是应该添加一个`catch`块，还是将其留给调用函数来处理。一旦你知道了异常类型，通常可以从对象中提取出更多有用的信息（比如我们`Trouble`类的`what()`函数），并用于正确的错误处理和日志记录。还要注意，尤其是在开发阶段，程序崩溃实际上比全捕获更好。这样你至少能了解到潜在的错误，而不是盲目地忽略它们，并可以调整代码来正确地预防或从这些错误中恢复。

不要误会，我们并不是说全捕获块永远不该使用——它们当然有其用途。例如，在记录日志或清理后重新抛出的全捕获块就特别有用。我们只是想提醒你，不要将其用作更精准错误处理的简单、低劣的替代品。

## 不抛出异常的函数

原则上，任何函数都可能抛出异常，包括普通函数、成员函数、虚函数、重载运算符，甚至构造函数和析构函数。因此，每次你在某处调用某个函数时，都应该学会思考可能出现的潜在异常，以及是否应该用`try`块来处理它们。当然，这并不意味着每个函数调用都需要被`try`块包围。只要你不是在`main()`中工作，将捕获异常的责任委托给函数的调用者通常是完全可以接受的。

不过，有时你非常清楚你正在编写的函数永远不会抛出异常。有些类型的函数甚至根本不应该抛出异常。本节简要讨论这些情况以及 C++ 为此提供的语言特性。

### `noexcept` 说明符

通过在函数头后附加`noexcept`关键字，你可以指定该函数永远不会抛出异常。例如，以下代码指定了`doThat()`函数永远不会抛出异常：

```cpp
void doThat(int argument) noexcept;
```

如果你在函数头中看到`noexcept`，就可以确信这个函数永远不会抛出异常。编译器会确保，如果一个`noexcept`函数*确实*无意中抛出了函数内部未捕获的异常，该异常不会在运行时传播到调用函数。相反，C++ 程序会将其视为不可恢复的错误，并调用`std::terminate()`。正如本章前面所讨论的，`std::terminate()`总是导致进程的突然终止。

请注意，这并不意味着不允许在函数内部抛出异常；它只意味着不会有异常逃逸出该函数。也就是说，如果在执行`noexcept`函数期间抛出了异常，它必须在该函数内部的某处被捕获，并且不再重新抛出。例如，以下形式的`doThat()`实现是完全合法的：

```cpp
void doThat(int argument) noexcept
{
    try
    {
        // 函数的代码...
    }
    catch (...)
    {
        // 处理所有异常且不重新抛出...
    }
}
```

`noexcept`说明符可用于所有函数，包括成员函数、构造函数和析构函数。你将在本章后面遇到具体的例子。

在后面的章节中，你甚至会遇到几种应始终声明为`noexcept`的函数类型。这包括`swap()`函数（在第 17 章讨论）和移动成员（在第 18 章讨论）。

注意

与 Java 等语言不同，在 C++ 中你不能指定一个非`noexcept`函数可能抛出哪些类型的异常。过去可以通过在函数头后附加`throw(exception_type1, ..., exception_typeN)`来实现，但该语法已从语言中移除。

### 异常与析构函数

从 C++11 开始，析构函数通常隐式地是`noexcept`的。即使你定义了一个没有`noexcept`说明的析构函数，编译器通常也会隐式地添加一个。这意味着，如果执行以下类的析构函数，异常将永远不会离开该析构函数。相反，`std::terminate()`总是会被调用（根据编译器添加的隐式`noexcept`说明符）：

```cpp
class MyClass
{
public:
    ~MyClass() { throw BigTrouble{}; }
};
```

原则上，可以定义一个允许抛出异常的析构函数。你可以通过添加显式的`noexcept(false)`说明来实现。但由于通常绝不应该这样做^(⁶²)，我们不再进一步讨论或考虑这种可能性。

提示

绝不允许异常离开析构函数。所有析构函数通常^(⁶³)都是`noexcept`的，即使没有显式指定也是如此，因此它们抛出的任何异常都会触发对`std::terminate()`的调用。

## 异常与资源泄漏

确保所有异常都被捕获可以防止程序发生灾难性故障。而通过位置恰当且粒度足够细的`catch`块来捕获异常，则能让你妥善处理所有错误。这样，程序要么始终呈现期望的结果，要么能精确告知用户哪里出了问题。但这还不是故事的终点！一个从外部看似运行稳健的程序，内部仍可能隐藏着缺陷。例如，考虑下面这个示例程序（它使用了与`Ex16_06`相同的`troubles`模块）：

```cpp
// Ex16_07.cpp – 异常可能导致资源泄漏！
import std;
import troubles;
double computeValue(std::size_t x);         // 计算单个值的函数
double* computeValues(std::size_t howMany); // 计算值数组的函数
int main()
{
    try
    {
        double* values{ computeValues(10'000) };
        // 可惜我们走不到这一步了...
        delete[] values;
    }
    catch (const Trouble&)
    {
        std::println("别担心：我已经捕获它了！");
    }
}

double* computeValues(std::size_t howMany)
{
    double* values{ new double[howMany] };
    for (std::size_t i {}; i < howMany; ++i)
        values[i] = computeValue(i);
    return values;
}

double computeValue(std::size_t x)
{
    if (x < 100)
        return std::sqrt(x);   // 返回输入参数的平方根
    else
        throw Trouble{"麻烦的根源在于，它一开始总是很有趣！"};
}
```

如果你运行这个程序，当`computeValues()`中的循环计数器达到`100`时，会抛出一个`Trouble`异常。由于该异常在`main()`中被捕获，程序不会崩溃。它甚至向用户保证一切正常。如果这是一个真实的程序，你甚至可以告知用户此操作具体出了什么问题，并允许用户继续操作。但这并不意味着你已经高枕无忧了！你能发现这个程序还出了什么问题吗？

`computeValues()`函数在自由存储区中分配了一个`double`数组，尝试填充它，然后将数组返回给调用者。释放这块内存是调用者（本例中为`main()`）的责任。然而，由于异常在`computeValues()`执行中途被抛出，其`values`数组实际上从未返回给`main()`。因此，该数组也从未被释放。换句话说，我们刚刚泄漏了一个包含 10,000 个`double`的数组！

假设`computeValue()`本质上偶尔会抛出`Trouble`异常，那么修复此泄漏的唯一地方就在`computeValues()`函数内部。毕竟，`main()`从未收到指向泄漏内存的指针，因此在那里对此无能为力。按照本章迄今为止的思路，第一个显而易见的解决方案是在`computeValues()`中添加一个`try`块，如下所示（你可以在`Ex16_07A`中找到此解决方案）：

```cpp
double* computeValues(std::size_t howMany)
{
    double* values{ new double[howMany] };
    try
    {
        for (std::size_t i {}; i < howMany; ++i)
            values[i] = computeValue(i);
        return values;
    }
    catch (const Trouble&)
    {
        std::println("我察觉到麻烦了... 正在释放内存...");
        delete[] values;
        throw;
    }
}
```

请注意，`values`是在`try`块外部定义的。否则，该变量将是`try`块的局部变量，我们就无法在`catch`块中再引用它了。如果你像这样重新定义`computeValues()`，程序的其他部分无需进一步修改。它仍然会产生类似的结果，只不过这次`values`数组不会被泄漏：

```
我察觉到麻烦了... 正在释放内存...
别担心：我已经捕获它了！
```

虽然这个带有`try`块的`computeValues()`函数构成了一个完全正确的程序，但它并非最推荐的方法。该函数的代码长度增加了一倍，复杂度也增加了一倍。下一节将介绍更好的解决方案，这些方案没有这些缺点。

# 资源获取即初始化

现代 C++ 的标志之一就是 RAII 惯用法，它是“资源获取即初始化”的缩写。其前提是，每次获取资源时，都应通过初始化一个对象来完成。自由存储区中的内存是一种资源，但其他例子还包括文件句柄（持有句柄时，其他进程通常无法访问该文件）、互斥锁（用于并发编程中的同步）、网络连接等。根据 RAII 原则，每一种此类资源都应由一个对象管理，该对象要么分配在栈上，要么作为成员变量。避免资源泄漏的技巧在于，默认情况下，该对象的析构函数会确保资源始终被释放。

让我们创建一个简单的 RAII 类来演示这种惯用法的工作原理：

```
class DoubleArrayRAII final
{
public:
explicit DoubleArrayRAII(std::size_t size) : m_resource{ new double[size] } {}
~DoubleArrayRAII()
{
std::println("正在释放内存...");
delete[] m_resource;
}
// 删除拷贝构造函数和拷贝赋值运算符
DoubleArrayRAII(const DoubleArrayRAII&) = delete;
DoubleArrayRAII& operator=(const DoubleArrayRAII&) = delete;
// 数组下标运算符
double& operator[](std::size_t index) noexcept { return m_resource[index]; }
const double& operator[](std::size_t i) const noexcept { return m_resource[i]; }
// 访问封装资源的函数
double* get() const noexcept { return m_resource; }
// 指示 RAII 对象交出资源的函数。
// 一旦调用，RAII 对象在销毁时不再释放该资源。
// 同时返回该资源。
double* release() noexcept
{
double* result = m_resource;
m_resource = nullptr;
return result;
}
private:
double* m_resource;
};
```

资源——本例中为容纳 `double` 数组的内存——由 `DoubleArrayRAII` 对象的构造函数获取，并由其析构函数释放。对于这个 RAII 类，关键在于资源（即为其数组分配的内存）只能被释放一次。如果不添加自定义的拷贝成员，我们就绝不能允许复制现有的 `DoubleArrayRAII` 对象；否则，最终会有两个 `DoubleArrayRAII` 对象指向同一个资源。你可以通过删除*两个*拷贝成员来实现这一点（如第 12 章和第 13 章所示）。

RAII 对象通常通过添加适当的成员函数和运算符来模拟其管理的资源。在我们的例子中，资源是一个数组，因此我们定义了熟悉的数组下标运算符。除此之外，通常还存在用于访问资源本身的函数（我们的 `get()` 函数），以及用于解除 RAII 对象释放资源责任的函数（`release()` 函数）。

借助这个 RAII 类，你可以安全地重写 `computeValues()` 函数，如下所示：

```
double* computeValues(std::size_t howMany)
{
DoubleArrayRAII values{howMany};
for (std::size_t i {}; i < howMany; ++i)
values[i] = computeValue(i);
return values.release();
}
```

现在，如果在计算值的过程中出现任何问题（即，如果 `computeValue(i)` 抛出了异常），编译器保证会调用 RAII 对象的析构函数，这反过来又保证了 `double` 数组的内存被正确释放。一旦所有值都计算完毕，我们再次像之前一样将 `double` 数组交给调用者，同时移交删除它的责任。请注意，如果我们在返回之前没有调用 `release()`，那么 `DoubleArrayRAII` 对象的析构函数仍然会删除该数组。

**警告**

无论是否发生异常，`DoubleArrayRAII` 对象的析构函数都会被调用。因此，如果在 `computeValues()` 函数的最后一行调用的是 `get()` 而不是 `release()`，我们仍然会删除该函数返回的数组。在 RAII 惯用法的其他应用中，其核心理念是始终释放已获取的资源，即使在成功的情况下也是如此。例如，在执行文件输入/输出（I/O）时，无论 I/O 操作成功还是失败，通常都希望在最后释放文件句柄。

最终的程序以 `Ex16_07B` 的形式提供。其运行结果证明，即使我们没有在 `computeValues()` 中添加任何复杂的异常处理代码，内存仍然被正确释放：

```
Freeing memory...
No worries: I've caught it!
```

**提示**

即使你的程序不使用异常，仍然建议始终使用 RAII 惯用法来安全管理资源。诚然，由异常导致的内存泄漏可能更难发现，但资源泄漏同样容易出现在包含多个 `return` 语句的函数中。如果没有 RAII，很容易忘记在每个 `return` 语句之前释放所有资源，尤其是当最初未编写该函数的人后来返回代码添加额外的 `return` 语句时。

## 用于动态内存的标准 RAII 类

在上一节中，我们创建了 `DoubleArrayRAII` 类来帮助说明该惯用法的工作原理。同时，了解如何自己实现一个 RAII 类也很重要。在你的职业生涯中，几乎肯定会在某个时候创建一个或两个 RAII 类来管理特定于应用程序的资源。

尽管如此，标准库中也有执行与 `DoubleArrayRAII` 相同任务的类型。因此，在实践中，你永远不需要编写 RAII 类来管理数组。

第一个这样的类型是 `std::unique_ptr<T[]>`。使用这个熟悉的智能指针模板（首次在第 4 章中介绍），你可以像下面这样编写 `computeValues()`：

```
double* computeValues(std::size_t howMany)
{
auto values{ std::make_unique(howMany) };  // 类型为 unique_ptr
for (std::size_t i {}; i < howMany; ++i)
values[i] = computeValue(i);
return values.release();
}
```

实际上，使用 `std::unique_ptr<>`，更好的写法是这样的：

```
std::unique_ptr computeValues(std::size_t howMany)
{
auto values { std::make_unique_for_overwrite(howMany); }
for (std::size_t i {}; i < howMany; ++i)
values[i] = computeValue(i);
return values;
}
```

如果你从 `computeValues()` 返回 `unique_ptr<>` 本身，则需要相应地稍微调整 `main()` 函数。如果这样做，你会注意到那里不再需要 `delete[]` 语句。这又消除了一个潜在的内存泄漏源！除非你要将资源传递给某个遗留函数，否则很少需要从 RAII 对象中释放资源。只需传递 RAII 对象本身即可！

**注意**

如果你尝试像这样从 `computeValues()` 返回一个 `DoubleArrayRAII` 对象，将会遇到一个编译器错误，提示其拷贝构造函数已被删除。要从函数返回 `DoubleArrayRAII`，首先需要为此类启用*移动语义*（就像为 `std::unique_ptr<>` 所做的那样）。我们将在第 18 章中进一步解释这一点。

因为我们处理的资源是动态数组，所以你也可以直接使用 `std::vector<>`：

```
std::vector computeValues(std::size_t howMany)
{
std::vector values;
for (std::size_t i {}; i < howMany; ++i)
values.push_back( computeValue(i) );
return values;
}
```

在这种情况下，`vector<>` 可能是最合适的选择。毕竟，`vector<>` 是专门为管理和操作动态数组而设计的。无论你更喜欢哪种方式，本节的主要信息仍然如下：

**提示**

所有动态内存都应该由 RAII 对象管理。标准库为此提供了智能指针（如 `std::unique_ptr<>` 和 `shared_ptr<>`）和动态容器（如 `std::vector<>`）。对于智能指针，应始终使用 `make_unique()` 和 `make_shared()` 而不是 `new` / `new[]`。这些指导原则的一个重要结果是，`new`、`new[]`、`delete` 和 `delete[]` 运算符在现代 C++ 程序中通常没有用武之地。为了安全：始终、始终使用 RAII 对象！

# 标准库异常

标准库中定义了不少异常类型。它们都派生自定义在 `<exception>` 模块中的 `std::exception` 类，并且都位于 `std` 命名空间中。作为参考，标准异常类的层次结构如图 16-8 所示。

![img](img/326945_7_En_16_Fig8_HTML.png)

标准库异常的树形图。异常包括逻辑错误、运行时错误、域错误、长度错误、范围错误、下溢错误、格式错误、未来错误、超出范围、系统错误、数组 new 长度错误、函数调用错误和变体访问错误。

图 16-8

标准异常类类型及其定义的模块

许多标准异常类型分为两组，每组由一个派生自 `exception` 的基类标识。这两个基类 `logic_error` 和 `runtime_error` 都定义在 `<stdexcept>` 模块中。大多数情况下，标准库函数不会直接抛出 `logic_error` 或 `runtime_error` 对象，只会抛出从它们派生的类型的对象。从它们派生的异常列在图 16-8 的前两列中。将类型归类到异常层次结构的任一分支的规则如下：

*   以 `logic_error` 为基类的类型是那些因程序逻辑缺陷而抛出的异常，这些错误（至少在原则上）本可以在程序执行之前被检测到。抛出 `logic_error` 的典型情况包括：使用一个或多个无效参数调用函数，或者在对象状态不满足特定函数的要求（或*前置条件*）时调用其成员函数。你可以通过在函数调用之前显式检查参数或对象状态的有效性来避免程序中出现这些类型的错误。

*   另一组派生自 `runtime_error` 的异常，用于通常依赖于数据且只能在运行时检测到的错误。例如，派生自 `system_error` 的异常通常封装了源自底层操作系统调用的错误，例如文件输入或输出失败。与任何硬件交互一样，文件访问总是可能以无法预先预测的方式失败（想想磁盘故障、电缆拔出、网络故障等）。

图 16-8 中有很多异常类型；我们不会逐一深究它们的来源。你的库文档会标明函数何时抛出异常。我们这里只提及一些你已经熟悉操作所抛出的异常类型：

*   `std::out_of_range` 异常类型在使用无效索引访问类似数组的数据结构时抛出（通常定义为超出有效范围 `[0, size-1]`）。`std::string` 的各种成员函数会抛出此异常，例如 `std::vector<>` 和 `std::array<>` 的 `at()` 访问器也会抛出。数组访问运算符（`operator[]()`）的相应重载不会对索引执行边界检查。因此，向这些运算符传递无效索引会导致未定义行为。

*   `std::format()` 和 `std::print()` 等函数背后的代码使用 `std::format_error` 来指示替换字段中的语法错误。不过，您可以放心，这些函数中的大多数在运行时永远不会抛出 `std::format_error`。原因是 `std::format()`、`print()` 和 `println()` 的格式字符串验证完全在编译时进行。然而，也有一些字符串格式化函数不会在编译时验证其格式字符串（因此其格式字符串不必是 `constexpr`）。例如 `std::vformat()` 和 `std::vprint_unicode()`（它们的名称中都包含字母 `v`）。当传入无效的格式字符串时，这些函数会在运行时抛出 `std::format_error`。

*   如果对多态类型的空指针解引用后应用 `typeid()` 运算符，则会抛出 `std::bad_typeid` 异常。

*   如果 `expr` 无法转换为 `T&`，则 `dynamic_cast<T&>(expr)` 操作会抛出 `std::bad_cast` 异常。只有在转换为引用类型 `T&` 时才会发生异常。当转换为指针类型 `T*` 失败时，`dynamic_cast<T*>(expr)` 只会求值为 `nullptr`。

*   当对不持有值的对象调用 `std::optional<>` 和 `std::expected<>` 词汇类型的 `value()` 成员时，它们会分别抛出 `std::bad_optional_access` 和 `std::bad_expected_access`。相关的 `*` 和 `->` 运算符从不抛出异常，`error()` 也是如此。对没有值或错误的对象使用这些运算符会导致未定义行为（在实践中，这意味着您将读取到垃圾数据）。

*   运算符 `new` 和 `new[]` 可能会抛出 `std::bad_alloc` 异常（或派生自 `bad_alloc` 的类型）。例如，如果向运算符 `new[]` 传递了负数或过大的数组大小，它会抛出 `std::bad_array_new_length` 异常。但即使输入有效，如果内存分配失败，这两个运算符也可能抛出 `bad_alloc` 异常。可能的原因包括空闲存储区损坏或可用内存不足。推而广之，任何需要动态内存分配的操作也可能抛出 `bad_alloc` 异常。此类操作的显著示例包括复制或向 `std::vector<>` 或 `std::string` 对象添加元素。

# 异常类定义

您可以将标准异常类用作自定义异常类的基类。由于所有标准异常类都以 `std::exception` 为基类，因此了解该类具有哪些成员是个好主意，因为它们会被所有其他异常类继承。`exception` 类在 `<exception>` 模块中定义如下：

```cpp
namespace std
{
class exception
{
public:
    exception() noexcept;                            // 默认构造函数
    exception(const exception&) noexcept;            // 拷贝构造函数
    exception& operator=(const exception&) noexcept; // 赋值运算符
    virtual ~exception();                            // 析构函数
    virtual const char* what() const noexcept;       // 返回消息字符串
};
}
```

这是 `public` 类接口规范。特定的实现可能具有额外的非 `public` 成员。其他标准异常类也是如此。成员函数声明中出现的 `noexcept` 指定它们不抛出异常，正如我们之前讨论的那样。析构函数默认是 `noexcept` 的。请注意，没有成员变量。`what()` 返回的以空字符结尾的字符串是在函数定义体内定义的，并且依赖于实现。此函数被声明为 `virtual`，因此它在任何从 `exception` 派生的类中都是 `virtual` 的。如果您有一个虚函数可以传递与每个异常类型相对应的消息，则可以使用它来提供一种基本且经济的方式来记录抛出的任何异常。

带有基类参数的 `catch` 块匹配任何派生类异常类型，因此您可以使用 `exception&` 类型的参数捕获任何标准异常。当然，您也可以使用 `logic_error&` 或 `runtime_error&` 类型的参数来捕获从这些类型派生的任何异常。您可以为 `main()` 函数提供一个 `try` 块，以及一个用于捕获 `exception` 类型异常的 `catch` 块：

```cpp
int main()
{
    try
    {
        // main 的代码...
    }
    catch (const std::exception& ex)
    {
        std::println("{} caught in main: {}", typeid(ex).name(), ex.what());
        return 1;  // 返回非零值以指示失败
    }
}
```

`catch` 块捕获所有以 `exception` 为基类的异常，并输出异常类型和 `what()` 函数返回的消息。因此，这种简单的机制为您提供了有关程序中任何地方抛出且未被捕获的任何异常的信息。如果您的程序使用了并非派生自 `exception` 的异常类，则另一个带有省略号代替参数类型的 `catch` 块会捕获所有其他异常，但在这种情况下，您将无法访问异常对象，也无法获得关于它是什么的任何信息。

像这样将 `main()` 的主体设为 `try` 块应该只是最后的手段。更推荐使用局部 `try` 块，因为它们提供了一种直接的方式来定位抛出异常时作为异常来源的源代码。此外，在意外失败后让程序崩溃不一定是坏事。例如，如果您将程序配置为在未捕获异常时写入崩溃转储（也称为*核心转储*）——或者如果操作系统原生支持此功能——您通常可以从崩溃转储中获得比从捕获的异常对象中提取的更多关于错误来源的信息。当然，在记录完所能记录的信息后，从 `main()` 重新抛出未处理的异常也是一个选项。

`logic_error` 和 `runtime_error` 类各自仅向从 `exception` 继承的成员添加了两个构造函数。示例如下：

```cpp
namespace std
{
class logic_error : public exception
{
public:
    explicit logic_error(const string& what_arg);
    explicit logic_error(const char* what_arg);
private:
    // ... (实现细节，无疑包括一个 std::string 成员变量)
};
}
```

`runtime_error` 的定义类似，除 `system_error` 之外的所有子类也具有接受 `string` 或 `const char*` 参数的构造函数。`system_error` 类添加了一个 `std::error_code` 类型的成员变量来记录错误代码，并且构造函数提供了指定错误代码的方式。更多详细信息，请查阅您的库文档。

## 使用标准异常

没有理由不在您的代码中使用标准库中定义的异常类，而且有几个很好的理由说明您应该这样做。您可以通过两种方式使用标准异常类型：您可以在代码中抛出标准类型的异常，或者将标准异常类用作您自己异常类型的基类。

### 直接抛出标准异常

显然，如果要抛出标准异常，只应在符合其用途的情况下抛出。例如，不应抛出 `bad_cast` 异常，因为它已有特定用途。抛出 `std::exception` 类型的对象也意义不大，因为它过于通用，且未提供可传入描述性字符串的构造函数。最有用的标准异常类是在 `<stdexcept>` 模块中定义的，它们派生自 `logic_error` 或 `runtime_error`。用一个熟悉的例子来说，当在 `Box` 类构造函数中传入无效尺寸参数时，可以抛出标准 `out_of_range` 异常：

```cpp
Box::Box(double length, double width, double height)
: m_length {length}, m_width {width}, m_height {height}
{
    if (length <= 0.0 || width <= 0.0 || height <= 0.0)
        throw std::out_of_range{"零或负的 Box 尺寸。"};
}
```

如果任一参数为零或负数，构造函数体将抛出 `out_of_range` 异常。`out_of_range` 类型属于 `logic_error`，因此非常适合这种特定用途。另一个可选方案是更通用的 `std::invalid_argument` 异常类。不过，如果没有预定义的异常类符合需求，你也可以自行派生异常类。

### 派生自定义异常类

从标准异常类之一派生自定义类的一个主要优点是，你的类会成为同一家族的一部分。这使得你可以在同一个 `catch` 块中同时捕获标准异常和自定义异常。例如，如果你的异常类派生自 `logic_error`，那么参数类型为 `logic_error&` 的 `catch` 块既能捕获你的异常，也能捕获以该类为基类的标准异常。参数类型为 `exception&` 的 `catch` 块始终能捕获标准异常——只要你的类以 `exception` 为基类，也能捕获你的异常。

你可以通过从 `exception` 类派生，将 `Trouble` 异常类及其派生类轻松纳入标准异常家族。只需按如下方式修改类定义：

```cpp
class Trouble : public std::exception
{
public:
    explicit Trouble(std::string_view message = "出现了一个问题");
    const char* what() const noexcept override;
private:
    std::string m_message;
};
```

这提供了基类中定义的虚函数 `what()` 的自定义实现。由于这是对基类成员的重定义，我们在 `what()` 的声明中添加了 `override`。按照惯例，我们也移除了 `virtual` 说明符。但更有趣的是，我们添加了 `noexcept` 说明符，以表明 `what()` 不会抛出异常。事实上，这是必须的。任何对 `noexcept` 函数的重写也必须为 `noexcept`。另外值得一提的是，`noexcept` 必须始终在 `const` 之后、`override` 之前指定。

成员函数的定义必须包含与类定义中该函数相同的异常说明。因此 `what()` 函数变为如下形式（`virtual` 或 `override` 不得重复，但 `noexcept` 需要保留）：

```cpp
const char* Trouble::what() const noexcept { return m_message.c_str(); }
```

> **注意**
>
> 我们特意没有为 `Trouble` 的构造函数添加 `noexcept` 说明符。这个构造函数不可避免地需要将给定的错误信息复制到对应的 `std::string` 成员变量中。这又不可避免地涉及字符数组的内存分配。而内存分配至少原则上总是可能出错并抛出 `std::bad_alloc` 异常。

举一个更具体的例子，让我们再次回到 `Box` 类定义。对于上一节定义的构造函数，从 `std::out_of_range` 派生一个异常类可能会很有用，这样 `what()` 可以返回一个更具体的字符串，用于标识导致异常抛出的问题。具体实现如下：

```cpp
export module dimension_error;
import std;
export class DimensionError : public std::out_of_range
{
public:
    explicit DimensionError(double value)
        : std::out_of_range{"零或负的尺寸: " + std::to_string(value)}
        , m_value{value} {}
    // 获取无效尺寸值的函数
    double getValue() const noexcept { return m_value; }
private:
    double m_value;
};
```

构造函数提供了一个参数，用于指定导致异常抛出的尺寸值。它通过拼接一条消息和 `value` 来构造一个新的 `string` 对象，并以此调用基类构造函数。`to_string()` 函数是在 `<string>` 模块中定义的模板函数；它返回其参数的 `string` 表示形式，参数可以是任何
，
的


，



...


，



...
，，，
，
{{```

有- （`

 {
{{，
]  
 。].]][]，
]]] something  
::: the]]]] HH:

]:] HH] <]::SSZ]Z**:-].Z+MMZ ZZ。U类的定义中使用这个异常类：

```cpp
// Box.cppm
export module box;
import std;
import dimension_error;
export class Box
{
public:
    Box(double l, double w, double h) : m_length {l}, m_width {w}, m_height {h}
    {
        if (l <= 0.0 || w <= 0.0 || h <= 0.0)
            throw DimensionError{ std::min({l, w, h}) };
    }
    double volume() const { return m_length * m_width * m_height; }
private:
    double m_length {1.0};
    double m_width {1.0};
    double m_height {1.0};
};
```

如果任何参数为零或负数，`Box` 构造函数会抛出一个 `DimensionError` 异常。构造函数使用 `std::min()` 来确定指定的维度参数中的最小值——这将是问题最严重的那个。注意这里使用了所谓的初始化列表来查找三个元素中的最小值。由此产生的表达式 `std::min({l, w, h})` 无疑比 `std::min(l, std::min(w, h))` 更优雅，你同意吗？

下面的示例演示了 `DimensionError` 类的实际应用：

```cpp
// Ex16_08.cpp – 使用异常类
import std;
import box;
int main()
{
    try
    {
        Box box1 {1.0, 2.0, 3.0};
        std::println("box1 的体积是 {}", box1.volume());
        Box box2 {1.0, -2.0, 3.0};
        std::println("box2 的体积是 {}", box2.volume());
    }
    catch (const std::exception& ex)
    {
        std::println("在 main() 中捕获到异常: {}", ex.what());
    }
}
```

该示例的输出如下：

```
box1 的体积是 6
在 main() 中捕获到异常: 零或负数维度: -2.000000
```

`main()` 的函数体是一个 `try` 块，其 `catch` 块捕获任何以 `std::exception` 为基类的异常类型。输出显示，当维度为负数时，`Box` 类构造函数会抛出一个 `DimensionError` 异常对象。输出还显示，`DimensionError` 从 `out_of_range` 继承的 `what()` 函数输出了在 `DimensionError` 构造函数调用中形成的字符串。

顺便提一下，你是否注意到 `Ex16_08.cpp` 并没有导入 `dimension_error` 模块，尽管它捕获并处理了 `DimensionError` 异常？它不必这样做，因为我们是通过对 `const std::exception` 的引用来捕获异常，而不是通过对 `const DimensionError` 的引用。并且为了使 `std::exception` 的虚函数 `what()` 正常工作，编译器只需要知道标准库 `<exception>` 模块中 `std::exception` 类的定义，而该模块是通过 `std` 间接导入的。这很合理；多态性意味着不必知道对象的实际动态类型。因此，你也不必导入具体异常类型所属的模块。否则就违背了多态性的目的。所以，只要 `Box` 抛出的异常对象类型派生自 `std::exception`，`main()` 程序就不需要知道该派生类型是什么。

> **提示**
>
> 抛出异常时，始终抛出对象，永远不要抛出基本类型。并且这些对象的类应始终直接或间接派生自 `std::exception`。即使你声明自己的应用程序特定的异常层次结构——这通常是个好主意——你也应该使用 `std::exception` 或其派生类之一作为基类。许多流行的 C++ 库已经遵循了这一准则。仅使用单一、标准化的异常家族，可以更容易地捕获和处理这些异常。

## 堆栈回溯

`std::exception` 可以告诉你出了什么问题（通过其恰如其名的 `what()` 函数）。然而，`std::exception` 无法告诉你的是问题出在*哪里*。也就是说，没有（标准的）方法让你找出异常是在代码的*哪里*抛出的。这自然会使诊断复杂化，特别是当同一个异常可能源自多个位置时。

如果你习惯了 Java 或 C#，这个限制可能会让你感到惊讶。在这些语言以及许多其他语言中，异常天生就带有*堆栈回溯*——如果你让异常未被捕获，它们的运行时环境会非常乐意将其抛到你面前。异常的堆栈回溯是异常抛出时刻函数调用栈的快照。它通常不仅包含异常在代码中抛出的确切位置——在哪个源文件、哪个函数、哪一行——还包含当时正在执行的其他函数及其位置。拥有这些信息（例如，在你的程序日志文件中）显然对诊断意外错误有很大帮助。

从 C++23 开始，你可以通过在异常对象中嵌入一个 `std::stacktrace` 对象来在标准 C++ 中模拟同样的功能。下面定义了这样一个异常类：^(⁶⁴)

```cpp
// Tracing.cppm – 一个携带堆栈回溯的自定义异常类
export module tracing;
import std;
export class TracingException : public std::exception
{
public:
    TracingException(std::string_view message,
                     std::stacktrace trace = std::stacktrace::current()) //<-- 魔法在此发生！
        : m_message{ message }
        , m_trace{ trace }
    {}
    const char* what() const noexcept override { return m_message.c_str(); }
    const auto& where() const noexcept { return m_trace; }
private:
    std::string m_message;
    std::stacktrace m_trace;
};
```

`TracingException` 的构造函数使用了一个巧妙的技巧，该技巧依赖于一个 `std::stacktrace` 参数，并以 `std::stacktrace::current()` 作为默认参数值。虽然原则上你可以创建或获取自己的 `std::stacktrace` 对象，然后将其传递给 `TracingException` 构造函数，但在典型使用中你不应该这样做。其意图是让编译器通过 `std::stacktrace::current()` 生成一个默认参数值。在我们揭示这个技巧为何如此巧妙之前，先展示它的实际应用会更有启发性。

```cpp
// Ex16_09.cpp – 在异常中嵌入堆栈回溯
import std;
import tracing;
int f3() { throw TracingException{ "出问题了！" }; } // 获取堆栈回溯！
int f2() { return f3(); }
int f1() { return f2(); }
int main()
{
    try
    {
        f1();
    }
    catch (const TracingException& ex)
    {
        std::println("捕获到类型为 {} 的异常: {}; 回溯:\n{}",
                     typeid(ex).name(), ex.what(), ex.where());
    }
}
```

`Ex16_09` 简单地调用 `f1()`，捕获任何抛出的 `TracingException`，如果捕获到，则打印出哪里出了问题以及问题所在。请注意，你应该能够直接通过 `std::println()` 打印 `std::stacktrace` 对象（如果你的库尚不支持此功能——这是 C++23 的后期添加——你可以先使用 `std::to_string()` 非成员函数将 `stacktrace` 转换为字符串，类似于本书前面为我们的 `Box` 类定义的那个）。

打印出的堆栈回溯将以相反的顺序显示问题发生时哪些函数处于活动状态。在我们的测试系统上，输出如下所示：

```
捕获到类型为 class TracingException 的异常: 出问题了！; 回溯:
0> D:\Beginning C++23\Examples\Chapter 16\Ex16_09\Ex16_09.cpp(5): Ex16_09!f3+0x32
1> D:\Beginning C++23\Examples\Chapter 16\Ex16_09\Ex16_09.cpp(6): Ex16_09!f2+0x9
2> D:\Beginning C++23\Examples\Chapter 16\Ex16_09\Ex16_09.cpp(7): Ex16_09!f1+0x9
3> D:\Beginning C++23\Examples\Chapter 16\Ex16_09\Ex16_09.cpp(13): Ex16_09!main+0x18
[...]
```

输出的前几行会告诉你，在 `Ex16_09.cpp` 的第 `5` 行的 `f3()` 函数中出现了问题。此外，从底部向上阅读跟踪信息的其余部分，你还会发现，当时 `main()` 函数正在 `Ex16_09.cpp` 的第 `13` 行调用 `f1()`，`f1()` 在第 `7` 行调用 `f2()`，而 `f2()` 在第 `6` 行调用了 `f3()`。

提示

在所有异常中嵌入堆栈跟踪信息。显然，这样做会增加抛出异常的开销，但由于异常只应在异常情况下发生，因此这不应成为担忧的理由。

提示

在 `TracingException` 的构造函数中使用默认参数表达式来获取当前堆栈跟踪的主要好处是，它可以防止异常构造函数始终出现在堆栈跟踪的顶部。默认参数表达式总是在调用点求值。例如，`Ex16_09` 中的 `f3()` 函数的行为就与你将其编写如下完全一致：

```cpp
int f3() { throw TracingException{ "...", std::stacktrace::current() }; }
```

如果你以任何更显而易见的方式——无论是在构造函数的成员初始化列表中、在构造函数体内，还是直接在 `m_trace` 的声明中——用 `std::stacktrace::current()` 初始化 `TracingException` 的 `m_trace`，那么 `std::stacktrace::current()` 反而总是在 `TracingException` 构造函数内部被求值，从而给堆栈跟踪增加了一个额外的条目。而在查看堆栈跟踪时，你肯定不希望第一行总是引用异常的构造函数——第一行应该告诉你异常是在哪里抛出的！（附带的好处是，拥有一个 `std::stacktrace` 参数，还为更高级的用法敞开了大门，你可以在其他地方获取堆栈跟踪，然后仅在稍后将 `std::stacktrace` 对象转发给异常。）

## 本章小结

错误处理是 C++ 编程中不可或缺的一部分。多个运算符会抛出异常，并且你已经看到它们在标准库中被广泛用于指示错误。因此，即使你不打算定义自己的异常类，很好地理解异常的工作原理也很重要。本章涵盖的要点如下：

*   异常是用于在程序中指示错误的对象。

*   可能抛出异常的代码通常包含在 `try` 块中，这使得异常能够在程序中被检测和处理。

*   用于处理 `try` 块中可能抛出的异常的代码放在一个或多个 `catch` 块中，这些 `catch` 块必须紧跟在 `try` 块之后。

*   一个 `try` 块及其 `catch` 块可以嵌套在另一个 `try` 块内部。

*   参数为基类类型的 `catch` 块可以捕获派生类类型的异常。

*   参数指定为省略号的 `catch` 块将捕获任何类型的异常。

*   如果异常没有被任何 `catch` 块捕获，则会调用 `std::terminate()` 函数，该函数会立即中止程序执行。

*   每个资源，包括动态分配的内存，都应始终由 RAII 对象获取和释放。这意味着，作为一条规则，在现代 C++ 代码中，你通常不应再使用关键字 `new` 和 `delete`。

*   标准库提供了各种你应该一致使用的 RAII 类型；你已经知道的包括 `std::unique_ptr<>`、`shared_ptr<>` 和 `vector<>`。

*   函数的 `noexcept` 说明符表明该函数不会抛出异常。如果一个 `noexcept` 函数抛出了它未捕获的异常，则会调用 `std::terminate()`。

*   即使析构函数没有显式的 `noexcept` 说明符，编译器也几乎总是会为你生成一个。这意味着你绝不能让异常离开析构函数；否则，将触发 `std::terminate()`。

*   标准库在 `<stdexcept>` 模块中定义了一系列派生自 `std::exception` 类的标准异常类型。

*   通过在异常对象中嵌入 `std::stacktrace`，你赋予了处理该异常的代码不仅能够报告和/或记录*出了什么*问题，还能报告*在哪里*以及在何种情况下出问题的能力。

### 练习

以下练习让你能够尝试应用本章所学的内容。如果遇到困难，请回顾本章寻求帮助。如果之后仍然卡住，你可以从 Apress 网站 ([`https://www.apress.com/gp/services/source-code`](https://www.apress.com/gp/services/source-code)) 下载解决方案，但这应该是最后的手段。

**练习 16-1**。从 `std::exception` 类派生你自己的异常类 `CurveBall`，用于表示任意错误，并编写一个函数，该函数大约有 25% 的概率抛出此异常。一种实现方法是生成一个介于 1 到 100（含）之间的随机整数，如果该数字小于或等于 25，则抛出异常。定义一个 `main()` 函数来调用此函数 1,000,000 次，同时记录异常被抛出的次数。最后，打印出最终计数。当然，如果一切顺利，这个数字应该在 250,000 左右波动。

提示：如果你更倾向于直接生成一个随机布尔值（而不是先生成一个随机整数），你应该在你最喜欢的标准库参考中查阅 `std::bernoulli_distribution`。（这种经典分布以 17 世纪瑞士概率论先驱雅各布·伯努利的名字命名。）

**练习 16-2**。定义另一个名为 `TooManyExceptions` 的异常类。然后，在上一练习中处理 `CurveBall` 异常的 `catch` 块内，当捕获的异常数量超过十个时，抛出此类型的异常。观察如果忘记捕获该异常会发生什么。

**练习 16-3**。还记得我们在第 13 章中关于 `Ex13_11` 的难题吗？在那个示例的 `Truckload` 类中，我们面临一个挑战：定义一个返回 `Box&` 引用的数组下标运算符（`operator[]`）。问题在于，即使提供给函数的索引越界，我们也必须返回一个 `Box&` 引用。我们当时的临时解决方案涉及“发明”一个特殊的空对象，但我们已指出该方案存在严重缺陷。既然你已经了解了异常，你应该能够最终彻底修复这个函数。从图 16-8 中选择一个合适的标准库异常类型，并用它来重新实现 `Ex13_11` 中的 `Truckload::operator[]()`。编写一个小程序来测试该运算符的新行为。

**练习 16-4**。从图 16-8 中挑选任意数量的标准库异常类型，并编写一个程序，依次触发每个异常（当然，不要自己实际抛出它们）。你应该捕获每个异常，输出它们包含的 `what()` 消息，然后再继续触发下一个异常。

**练习 16-5**。创建一个名为 `readEvenNumber()` 的函数，旨在从 `std::cin` 输入流中读取一个偶数。大约有 25% 的时间，`readEvenNumber()` 内部会发生一些非常奇怪的事情，导致抛出 `CurveBall` 异常。你可以直接复用练习 16-1 中的代码。然而，通常情况下，该函数会验证用户输入，如果用户正确输入，则返回一个偶数。但如果输入无效，该函数会抛出以下异常之一：

*   如果输入了任何非数字的值，则抛出 `NotANumber` 异常。
*   如果用户输入了负数，则抛出 `NegativeNumber` 异常。
*   如果用户输入了奇数，则抛出 `OddNumber` 异常。

你应该从 `std::domain_error`（`<stdexcept>` 模块中定义的标准异常类型之一）派生这些新的异常类型。它们的构造函数应构造一个至少包含错误输入值的字符串，然后将该字符串转发给 `std::domain_error` 的构造函数。

提示：在尝试从 `std::cin` 读取一个整数后，你可以使用 `std::cin.fail()` 来检查整数解析是否成功。如果该成员函数返回 `true`，则表示用户输入了一个非数字的字符串。请注意，一旦流处于这种失败状态，在调用 `std::cin.clear()` 之前，你将无法再使用该流。此外，用户输入的非数字值仍会保留在流中——在提取整数失败时它不会被移除。例如，你可以使用 `<string>` 中定义的 `std::getline()` 函数来提取它。综合起来，你的代码可能包含如下内容：

```cpp
if (std::cin.fail())
{
    std::cin.clear();  // 重置失败状态
    std::string line;  // 读取错误输入并丢弃它
    std::getline(std::cin, line);
    ...
}
```

一旦 `readEvenNumber()` 辅助函数准备就绪，就用它来实现 `askEvenNumber()`。该函数打印用户指令，然后调用 `readEvenNumber()` 来处理实际的输入和输入验证。一旦正确读取到一个数字，`askEvenNumber()` 会礼貌地感谢用户输入该数字（消息中应包含该数字本身）。对于 `readEvenNumber()` 抛出的任何 `std::exception`，`askEvenNumber()` 至少应输出 `e.what()`。任何不是 `domain_error` 的 `exception` 都应被重新抛出，因为 `askEvenNumber()` 不知道如何处理它们。然而，如果异常是 `domain_error`，则应重试请求输入一个偶数，除非该异常是 `NotANumber`。如果发生了 `NotANumber`，`askEvenNumber()` 将停止请求数字并直接返回。

最后，编写一个 `main()` 函数，执行 `askEvenNumber()` 并捕获可能出现的任何 `CurveBall`。如果捕获到一个，它应输出“…hit it out of the park!”，因为当生活向你投来曲线球时，这就是你应该做的！

**练习 16-6**。`Exer16_06` 目录包含一个小程序，它调用一个虚构数据库系统的 C 接口（该接口实际上是 MySQL 的 C 接口的简化版本）。与 C 接口的常见情况一样，我们的数据库接口返回所谓的各种资源的句柄——这些资源在使用完毕后需要通过调用另一个接口函数来显式释放。在本例中，有两种这样的资源：数据库连接和用于存储 SQL 查询结果的内存。请仔细阅读 `DB.h` 中的接口规范，了解应如何使用该接口。由于这是一个练习，在 `Exer16_06` 程序中，这些资源在某些条件下可能会泄漏。你能找出资源泄漏的任何条件吗？由于这是关于异常章节的练习，这些条件主要涉及异常。

提示：要体会错误处理可能有多么微妙，你是否曾好奇过当 `std::stoi()` 被传递一个不包含数字的字符串时会做什么？查阅标准库参考——或编写一个小测试程序——来找出答案。假设你的客户住在 10B 号或 105/5 号。在我们的程序中会发生什么？如果一位俄罗斯客户住在 к2，即一个官方地址的街道“号码”以字母开头的房子呢？类似地，如果某些客户的房子号码没有填写呢？也就是说，如果数据库中存储的房子号码是一个空字符串呢？

要修复我们程序中的资源泄漏，你可以添加显式的资源清理语句，添加更多的 `try`-`catch` 块，等等。然而，对于这个练习，我们希望您创建并使用两个小的 RAII 类：一个确保活动的数据库连接始终被断开，另一个释放为给定查询结果分配的内存。请注意，如果你向 RAII 类添加转换运算符，以隐式转换为它们封装的句柄类型（和/或转换为布尔值），那么你可能甚至不需要对代码的其余部分做太多更改！

注意：对于我们为这个练习建议的方法，主程序仍然使用 C 接口，只是现在它会立即将所有资源句柄存储在 RAII 对象中。这当然是一个可行的选择，我们在实际应用中也使用过。然而，另一种方法是使用*装饰器*或*包装器*设计模式。然后你开发一组 C++ 类，封装整个数据库及其查询功能。只有这些装饰器类才应直接调用 C 接口；程序的其余部分只需使用 C++ 装饰器类的成员。这些装饰器类的接口被设计成不可能发生内存泄漏；程序能够访问的所有资源都应始终由 RAII 对象管理。C 资源句柄本身通常对程序的其余部分不可访问。详细阐述这种替代方法会偏离本章（异常）的主题太远，但如果你需要将 C 接口集成到更大的 C++ 程序中，这是一个值得记住的方法。

脚注 1   2   3   4   5