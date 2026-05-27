# 16. 运行时错误与异常

异常用于在程序中指示错误或意外情况。虽然存在其他错误处理机制，但异常通常能产生更简单、更清晰的代码，并且不太可能遗漏错误。特别是与`RAII 原则`（“资源获取即初始化”的缩写）结合使用时，我们将展示异常构成了现代 C++ 中一些最有效编程模式的基础。

在本章中，你将学习

*   什么是异常以及何时应使用异常
*   如何使用异常来指示错误情况
*   如何在代码中处理异常
*   如果忽略处理异常会发生什么
*   `RAII`代表什么，以及这个惯用法如何有助于编写异常安全的代码
*   何时使用 `noexcept` 说明符
*   为什么在析构函数内部使用异常时要格外小心
*   标准库中定义了哪些类型的异常

## 处理错误

错误处理是成功编程的基本要素。你需要让程序具备应对潜在错误和异常事件的能力，而这通常比编写正常运行的代码需要付出更多努力。每当程序访问文件、数据库、网络位置、打印机等资源时，都可能发生意外状况——USB 设备被拔出、网络连接中断、硬件错误发生等等。即使没有外部错误源，你的代码也难免存在缺陷，而且大多数非平凡的算法在面对模糊或意外的输入时，有时也会失败。错误处理代码的质量决定了程序的健壮性，并且通常是使程序用户友好的关键因素。它还对代码纠错或为应用程序添加功能的难易程度产生重大影响。

并非所有错误都同等重要，错误的性质决定了最佳的处理方式。通常，你不会对程序正常使用中发生的错误使用异常。在许多情况下，你会在错误发生的地方直接处理它们。例如，当用户输入数据时，错误可能导致输入有误，但这并非严重问题。检测此类错误通常相当容易，最合适的做法往往是直接丢弃输入并提示用户重新输入数据。在这种情况下，错误处理代码与处理整体输入过程的代码是集成在一起的。通常，如果发现错误的函数无法从中恢复，就应该使用异常。使用异常来指示错误的一个主要优点是，错误处理代码与导致错误的代码完全分离。

关键在于，`异常`（exception）这个名称是恰如其分的。异常应仅用于指示那些在正常事件流程中不应发生、且需要特别关注的异常情况。你绝对不应该在程序的正常执行过程中使用异常——例如，用异常从函数返回结果。此外，如果某个错误频繁发生且大多数情况下可以忽略，你可以考虑返回某种错误码而不是抛出异常，但只有在确实希望程序经常忽略某个错误条件时才这样做。如果错误需要程序进一步关注，或者错误发生后程序不应继续运行，那么异常仍然是推荐的错误处理机制。

## 理解异常

`异常`是一个临时对象，可以是任何类型，用于指示错误。理论上，异常可以是基本类型，如`int`或`const char*`，但通常更合适的是使用类类型的对象。异常对象的目的是将信息从错误发生点传递到处理错误的代码。在许多情况下，涉及的信息不止一条，因此最好使用类类型的对象来完成。

当你在代码中识别出问题时，可以通过`抛出`（throwing）异常来指示错误。术语`抛出`形象地说明了发生的情况。异常对象被抛向另一个`捕获`（catches）异常并处理它的代码块。如果要捕获异常，可能抛出异常的代码必须位于一个称为`try`块的特殊块内。如果不在`try`块内的语句抛出了异常，或者`try`块内的语句抛出了未被捕获的异常，程序将终止。我们将在本章稍后进一步讨论这一点。

一个`try`块后面紧跟着一个或多个`catch`块。每个`catch`块包含处理特定类型异常的代码；因此，`catch`块有时也被称为异常`处理器`。所有处理导致异常抛出的错误的代码都位于`catch`块中，这些块与一切正常运行时执行的代码完全分离。

图 16-1 展示了一个`try`块，它是一个由`try`关键字引导的普通花括号块。每次执行`try`块时，它可能抛出几种不同类型异常中的任何一种。因此，一个`try`块后面可以跟多个`catch`块，每个块处理一种不同类型的异常。`catch`块是一个由`catch`关键字引导的普通花括号块。`catch`块处理的异常类型由`catch`关键字后括号内的单个参数标识。

![../images/326945_6_En_16_Chapter/326945_6_En_16_Fig1_HTML.png](img/326945_6_En_16_Fig1_HTML.png)

图 16-1. 一个 try 块及其 catch 块

`catch`块中的代码仅在抛出匹配类型的异常时执行。如果`try`块没有抛出异常，那么`try`块后面的任何`catch`块都不会执行。`try`块总是从左花括号后的第一条语句开始执行。

### 抛出异常

现在正是时候让你抛出一个异常，看看会发生什么。虽然你应该始终使用类对象作为异常（本章后面会这样做），但我们将从基本类型开始，因为这能让代码在解释原理时保持简单。你可以使用 `throw 表达式` 来抛出异常，该表达式通过 `throw` 关键字编写。示例如下：

```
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
std::cout << message << std::endl;
}
```

如果 `test` 的值大于 `5`，`throw` 语句就会抛出一个异常。在此例中，异常是字面量 `"test is greater than 5"`。控制权会立即从 `try` 块转移到第一个与所抛出异常类型（`const char*`）匹配的处理程序。这里只有一个处理程序，恰好能捕获类型为 `const char*` 的异常，因此 `catch` 块中的语句会执行，并显示该异常。

让我们在一个可运行的示例中尝试异常，该示例将抛出类型为 `int` 和 `const char*` 的异常。输出语句有助于你理解控制流程：

```
// Ex16_01.cpp
// 抛出并捕获异常
import ;
int main()
{
for (size_t i {}; i  3)
throw "Here is another!";
std::cout << "End of the try block." << std::endl;
}
catch (size_t i)     // 捕获类型为 size_t 的异常
{
std::cout << "i caught - value is " << i << std::endl;
}
catch (const char* message)    // 捕获类型为 char* 的异常
{
std::cout << "message caught - value is \"" << message << '"' << std::endl;
}
std::cout << "End of the for loop body (after the catch blocks)"
<< " - i is " << i << std::endl;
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
End of the try block.
End of the for loop body (after the catch blocks) - i is 2
i not thrown - value is 3
End of the try block.
End of the for loop body (after the catch blocks) - i is 3
i not thrown - value is 4
message caught - value is "Here is another!"
End of the for loop body (after the catch blocks) - i is 4
```

`for` 循环内的 `try` 块包含的代码会在 `i`（循环计数器）小于 `2` 时抛出类型为 `size_t` 的异常，并在 `i` 大于 `3` 时抛出类型为 `const char*` 的异常。抛出异常会立即将控制权转移出 `try` 块，因此 `try` 块末尾的输出语句仅在未抛出异常时执行。输出结果也证实了这一点。只有当 `i` 的值为 `2` 或 `3` 时，你才能看到最后一条语句的输出。对于 `i` 的其他所有值，都会抛出异常，因此该输出语句不会执行。

第一个 `catch` 块紧跟在 `try` 块之后。一个 `try` 块的所有异常处理程序必须紧随 `try` 块之后。如果你在 `try` 块和第一个 `catch` 块之间，或是在连续的 `catch` 块之间放置任何代码，程序将无法编译。第一个 `catch` 块处理类型为 `size_t` 的异常，从输出中可以看到，当第一个 `throw` 语句执行时，它就会被执行。你还可以看到，在这种情况下，下一个 `catch` 块不会被执行。此处理程序执行完毕后，控制权会直接传递到循环末尾的最后一条语句。

第二个处理程序处理类型为 `char*` 的异常。当抛出异常 `"Here is another!"` 时，控制权会从 `throw` 语句直接转移到此处理程序，跳过前一个 `catch` 块。如果没有抛出异常，则两个 `catch` 块都不会执行。你也可以将这个 `catch` 块放在前一个处理程序之前，程序同样能正常运行。在这种情况下，处理程序的顺序无关紧要，但并非总是如此。本章后面你会看到处理程序顺序很重要的例子。

无论处理程序是否执行，输出中标识循环迭代结束的语句都会执行。抛出并被捕获的异常不会终止程序——当然，除非你希望如此——在这种情况下，你可以在 `catch` 块中终止程序。如果导致异常的问题可以在处理程序内部解决，那么程序可以继续运行。

### 异常处理过程

通过这个示例，你应该对抛出异常时的事件顺序有了相当清晰的认识。不过，后台还会发生一些其他事情；如果你思考控制权是如何从 `try` 块转移到 `catch` 块的，或许能猜到其中一些。`throw` / `catch` 的事件序列在图 16-2 中进行了概念性说明。

![../images/326945_6_En_16_Chapter/326945_6_En_16_Fig2_HTML.png](img/326945_6_En_16_Fig2_HTML.png)

图 16-2. 抛出和捕获异常的机制

当然，`try` 块是一个语句块，而你知道语句块定义了一个作用域。抛出异常会立即离开 `try` 块，因此在异常被抛出的那一刻，`try` 块内在此之前定义的所有自动对象都会被销毁。当处理程序代码执行时，`try` 块中创建的所有自动对象都不复存在，这一点至关重要；这意味着你绝不能抛出一个指向 `try` 块内局部对象的指针异常。这也是异常对象在抛出过程中会被复制的原因。

警告

异常对象必须是可复制的类型。尽管实际的复制操作通常会被优化掉（使用`复制省略`：另请参阅第 18 章），但具有私有、受保护或已删除复制构造函数的类类型对象通常不能用作异常（尽管某些编译器也允许仅移动的异常类型：有关移动语义的原理，请参阅第 18 章）。

因为 `throw` 表达式用于初始化一个临时对象，所以你可以抛出 `try` 块内的`对象`，但不能抛出指向局部对象的`指针`。该对象的副本用于初始化被选中处理异常的 `catch` 块的参数。

`catch` 块也是一个语句块，因此当 `catch` 块执行完毕时，其内部的所有自动对象（包括参数）都会被销毁。除非你使用例如 `return` 语句将控制权转移出 `catch` 块，否则执行将继续从该 `try` 块最后一个 `catch` 块之后的语句开始。一旦为某个异常选定了一个处理程序并将控制权传递给它，该异常就被视为已处理。即使 `catch` 块为空且不执行任何操作，也是如此。

### 导致抛出异常的代码

在本节讨论的开头，我们提到`try`块用于封装可能抛出异常的代码。然而，这并不意味着抛出异常的代码必须物理上位于`try`块的花括号之间。它只需要逻辑上位于`try`块内部即可。如果某个函数在`try`块内部被调用，那么该函数中抛出且未被捕获的任何异常，都可以被该`try`块的某个`catch`块捕获。图 16-3 展示了这一示例。`try`块内显示了两个函数调用：`fun1()` 和 `fun2()`。在这两个函数内部抛出的`ExceptionType`类型的异常，都可以被`try`块后面的`catch`块捕获。函数中抛出但未被捕获的异常，可能会被传递给上一级的调用函数。如果在那里仍未捕获，则可以继续向上传递；图 16-3 中，当`fun1()`调用`fun3()`时，`fun3()`抛出的异常就展示了这一过程。`fun1()`中没有`try`块，因此`fun3()`抛出的异常将被传递给调用`fun1()`的函数。如果异常到达某个层级，而该层级不存在任何进一步的`catch`处理器，且异常仍未捕获，那么程序通常会被终止（我们稍后将更详细地讨论未捕获异常后的处理情况）。

![../images/326945_6_En_16_Chapter/326945_6_En_16_Fig3_HTML.png](img/326945_6_En_16_Fig3_HTML.png)

图 16-3. 在 try 块内调用的函数抛出的异常

当然，如果同一个函数在程序的不同位置被调用，该函数体中的代码可能抛出的异常，会在不同时间由不同的`catch`块处理。你可以在图 16-4 中看到这种情况的示例。

![../images/326945_6_En_16_Chapter/326945_6_En_16_Fig4_HTML.png](img/326945_6_En_16_Fig4_HTML.png)

图 16-4. 在不同的 try 块内调用同一个函数

由于第一个`try`块中的调用，该`try`块的`catch`块会处理`fun1()`抛出的所有`ExceptionType`类型的异常。当`fun1()`在第二个`try`块中被调用时，该`try`块的`catch`处理器会处理抛出的任何`ExceptionType`类型的异常。由此你应该能够看出，你可以选择在最便于程序结构和操作的层级来处理异常。在极端情况下，你可以通过在`main()`函数中将所有代码封装在一个`try`块中，并附加一系列合适的`catch`块，来捕获程序中任何地方产生的所有异常。

### 嵌套的 try 块

你可以将一个`try`块嵌套在另一个`try`块内部。每个`try`块都有自己的一组`catch`块，用于处理可能在其内部抛出的异常，并且`try`块的`catch`块仅针对在该`try`块内部抛出的异常被调用。这一过程如图 16-5 所示。

![../images/326945_6_En_16_Chapter/326945_6_En_16_Fig5_HTML.png](img/326945_6_En_16_Fig5_HTML.png)

图 16-5. 嵌套的 try 块

图 16-5 为每个`try`块显示了一个处理器，但通常可能有多个。`catch`块捕获不同类型的异常，但它们也可以捕获相同类型的异常。当内部`try`块中的代码抛出异常时，其处理器拥有优先处理权。系统会逐一检查该`try`块的每个处理器，看是否有匹配的参数类型；如果没有匹配，则外部`try`块的处理器有机会捕获该异常。你可以根据需要，以这种方式将`try`块嵌套到适合应用程序的任何深度。

当外部`try`块中的代码抛出异常时，即使产生异常的语句位于内部`try`块之前，该外部块的`catch`处理器也会处理它。内部`try`块的`catch`处理器永远不会参与处理外部`try`块内代码抛出的异常。两个`try`块内的代码都可能调用函数，在这种情况下，函数体中的代码逻辑上位于调用它的`try`块内部。

## 类对象作为异常

你可以抛出任何类型的类对象作为异常。然而，异常对象的核心目的是向处理程序传达出错信息。因此，通常需要定义一个特定的异常类，专门用于表示某一类问题。这往往是应用程序相关的，但你的异常类对象几乎总是包含某种解释问题的消息，可能还会附带某种错误代码。你还可以安排异常对象以适当的形式提供关于错误来源的额外信息。

让我们定义一个简单的异常类。我们将在一个名称相当通用的模块 `troubles` 中完成此操作，因为稍后我们还会向该模块添加更多异常类型：

```
// troubles.cppm - 异常类
export module troubles;
import ;
import ;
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

`Trouble` 类的对象仅存储一条指示问题的消息，因此非常适合作为简单的异常对象。构造函数参数列表中定义了一条默认消息，因此你可以使用默认构造函数来获取包含默认消息的对象。当然，是否应该使用此类默认消息完全是另一回事。请记住，通常的做法是提供关于问题原因的信息，以帮助进行问题诊断。`what()` 成员函数返回当前消息。为了保持异常处理逻辑的可管理性，你的函数应确保异常类的成员函数不会抛出异常。在本章后面，你将看到如何显式声明一个成员函数永远不会抛出异常。

让我们通过抛出几个类对象来看看会发生什么。与之前的示例一样，我们不会费心去制造错误。我们只是抛出异常对象，以便你能观察它们在不同情况下的行为。我们将通过一个简单的示例来测试这个异常类，该示例在循环中抛出一些异常对象：

```
// Ex16_02.cpp
// 抛出一个异常对象
import ;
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
std::cout << "异常: " << t.what() << std::endl;
}
}
}
void trySomething(int i)
{
// “尝试做某事”时总是会有麻烦...
if (i == 0)
throw Trouble {};
else
throw Trouble {"Nobody knows the trouble I've seen..."};
}
```

这将产生以下输出：

```
异常: There's a problem
异常: Nobody knows the trouble I've seen...
```

在 `for` 循环期间，`trySomething()` 抛出了两个异常对象。第一个由 `Trouble` 类的默认构造函数创建，因此包含默认消息字符串。第二个异常对象在 `if` 语句的 `else` 子句中抛出，包含一条作为参数传递给构造函数的消息。`catch` 块捕获了这两个异常对象。

`catch` 块的参数是一个引用。如果你没有将 `catch` 块的参数指定为引用，那么它会在被捕获时被复制——这完全没有必要。抛出异常对象时的事件顺序是：首先，该对象用于初始化一个临时对象，然后原始对象被销毁，因为 `try` 块退出，该对象超出作用域。然后，这个临时对象被传递给 `catch` 处理程序——如果参数是引用，则通过引用传递。如果你想观察这些事件的发生，只需向 `Trouble` 类添加一个包含一些输出语句的复制构造函数和析构函数即可。

### 将 Catch 处理程序与异常匹配

我们之前说过，`try` 块后面的处理程序会按照它们在代码中出现的顺序进行检查，并且第一个参数类型与异常类型匹配的处理程序将被执行。对于基本类型（而非类类型）的异常，需要与 `catch` 块中的参数进行精确类型匹配。对于类对象的异常，可以应用隐式转换来将异常类型与处理程序的参数类型进行匹配。当参数类型与抛出的异常类型进行匹配时，以下情况被视为匹配：

*   参数类型与异常类型相同，忽略 `const`。

*   参数类型是异常类类型的直接或间接基类，或者是对异常类直接或间接基类的引用，忽略 `const`。

*   异常和参数都是指针，并且异常类型可以隐式转换为参数类型，忽略 `const`。

这里列出的可能类型转换会影响你如何排列 `try` 块的 `catch` 块顺序。如果你有多个处理同一类层次结构中异常类型的处理程序，那么最派生的类类型必须出现在最前面，而最基础的类类型出现在最后。如果基类型的处理程序出现在该基类派生类型的处理程序之前，那么基类型将始终被选中来处理派生类的异常。换句话说，派生类型的处理程序永远不会被执行。

让我们向包含 `Trouble` 类的模块中添加几个异常类，并将 `Trouble` 作为它们的基类。以下是添加了额外类定义后模块文件的内容：

```
// troubles.cppm - 异常类
export module troubles;
import ;
import ;
export class Trouble
{
public:
explicit Trouble(std::string_view message = "There's a problem")
: m_message {message}
{}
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

请注意，基类的 `what()` 成员和析构函数已被声明为 `virtual`。因此，`what()` 函数在从 `Trouble` 派生的类中也是虚函数。这里影响不大，但原则上它允许派生类重新定义 `what()`。不过，记住在基类中声明虚析构函数*是*很重要的。除了消息的默认字符串不同之外，派生类没有向基类添加任何内容。通常，仅仅拥有不同的类名就可以区分不同类型的问题。当某种问题出现时，你只需抛出特定类型的异常；类的内部结构不必不同。使用不同的 `catch` 块来捕获每个类类型，提供了区分不同问题的方法。以下是抛出 `Trouble`、`MoreTrouble` 和 `BigTrouble` 类型异常的代码，以及捕获它们的处理程序：

```
// Ex16_03.cpp
// 在继承层次结构中抛出和捕获对象
import ;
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
std::cout << "BigTrouble 对象已捕获: " << t.what() << std::endl;
}
catch (const MoreTrouble& t)
{
std::cout << "MoreTrouble 对象已捕获: " << t.what() << std::endl;
}
catch (const Trouble& t)
{
std::cout << "Trouble 对象已捕获: " << t.what() << std::endl;
}
std::cout << "for 循环结束（在 catch 块之后）- i 为 " << i << std::endl;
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

在 `for` 循环内部，`Trouble`、`MoreTrouble` 和 `BigTrouble` 类型的对象被作为异常抛出。这些对象在抛出时被构造，这与异常处理的常见情况一致。抛出的对象类型取决于循环变量 `i` 的值。每个 `catch` 块包含不同的消息，因此输出显示了当异常被抛出时选择了哪个 `catch` 处理程序。在两个派生类型的处理程序中，继承的 `what()` 函数仍然返回消息。请注意，与上一个示例一样，每个 `catch` 块的参数类型都是引用。使用引用的一个原因是避免对异常对象进行不必要的复制。在下一个示例中，你将看到另一个更关键的原因，说明为什么应始终在处理程序中使用引用参数。

每个处理程序都会显示抛出对象中包含的消息，从输出中可以看出，每个处理程序都被调用来对应所抛出异常的类型。处理程序的顺序很重要，因为异常与处理程序的匹配方式以及异常类类型之间的关联性。让我们更深入地探讨这一点。

### 使用基类处理程序捕获派生类异常

为了匹配 `catch` 块参数，派生类类型的异常会隐式转换为基类类型，因此你可以使用单个处理程序捕获上一个示例中抛出的所有异常。你可以修改上一个示例来观察这一点。只需删除或注释掉上一个示例 `main()` 中两个派生类的处理程序：

```
// Ex16_04.cpp
// 使用基类处理程序捕获异常
import ;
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
std::cout << "Trouble 对象已捕获: " << t.what() << std::endl;
}
std::cout << "for 循环结束（在 catch 块之后）- i 为 " << i << std::endl;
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

参数类型为 `const Trouble&` 的 `catch` 块现在捕获了 `try` 块中抛出的所有异常。如果 `catch` 块中的参数是基类的引用，那么它将匹配任何派生类异常。因此，尽管输出对每个异常都宣称“`Trouble` 对象已捕获”，但输出实际上对应于从 `Trouble` 派生的其他类的对象。

当异常通过引用传递时，动态类型得以保留。为了验证这一点，你可以获取动态类型并使用 `typeid()` 运算符显示它。只需将处理程序的代码修改为以下内容：

```
catch (const Trouble& t)
{
std::cout << typeid(t).name() << " 对象已捕获: " << t.what() << std::endl;
}
```

请记住，`typeid()` 运算符返回一个 `type_info` 类的对象，调用其 `name()` 成员会返回类名。通过此代码修改，输出显示派生类异常仍然保留其动态类型，即使异常处理程序中的引用指向基类。需要说明的是，此版本程序的输出如下所示：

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

如果你的编译器的 `typeid()` 运算符版本导致名称被修饰（mangled），那么程序输出中异常类的名称可能看起来不太美观。这在第 15 章中已讨论过。为了说明方便，我们将始终以未修饰、人类可读的格式显示结果。

尝试将处理程序的参数类型更改为 `Trouble`，以便通过值而不是引用捕获异常：

```
catch (Trouble t)
{
std::cout << typeid(t).name() << " 对象已捕获: " << t.what() << std::endl;
}
```

此版本的程序产生以下输出：

```
for 循环结束（在 catch 块之后）- i 为 0
for 循环结束（在 catch 块之后）- i 为 1
for 循环结束（在 catch 块之后）- i 为 2
捕获到 Trouble 类对象：出现了一个问题
for 循环结束（在 catch 块之后）- i 为 3
for 循环结束（在 catch 块之后）- i 为 4
捕获到 MoreTrouble 类对象：还有更多麻烦...
for 循环结束（在 catch 块之后）- i 为 5
捕获到 BigTrouble 类对象：真的有大麻烦...
for 循环结束（在 catch 块之后）- i 为 6
```

在这里，派生类对象的 `Trouble` 处理程序仍然被选中，但动态类型并未保留。这是因为参数是使用基类拷贝构造函数初始化的，因此与派生类相关的任何属性都会丢失。原始派生类对象中仅保留了基类子对象。这是*对象切片*的一个例子，之所以发生这种情况，是因为基类拷贝构造函数对派生类对象一无所知。正如第 14 章所解释的，对象切片是由于按值传递对象而导致的常见错误来源。这引出了一个不可避免的结论：在 `catch` 块中，你*始终*应该使用引用参数：

提示

异常处理的金科玉律是始终*按值抛出，按引用捕获*（通常是 `const` 引用）。换句话说，你不应该抛出一个用 `new` 创建的异常（也绝对不能抛出指向局部对象的指针），也不应该按值捕获异常对象。显然，按值捕获会导致多余的拷贝，但这还不是最糟糕的。按值捕获可能会切掉异常对象的部分内容。这一点之所以如此重要，是因为它可能恰好切掉了你诊断错误发生原因和具体错误所需的那部分宝贵信息！

## 重新抛出异常

当处理程序捕获到一个异常时，它可以*重新抛出*该异常，以便外层 `try` 块的处理程序能够捕获它。你可以使用仅包含 `throw` 关键字的语句来重新抛出当前异常：

```
throw;    // 重新抛出异常
```

这会在不复制异常对象的情况下重新抛出它。如果某个处理程序捕获了多个派生类类型的异常，并发现异常类型需要将其传递给另一层 `try` 块，那么你可以重新抛出该异常。你可能希望在重新抛出异常之前，在程序中抛出异常的位置进行注册或记录。或者，你可能需要在将异常重新抛出给调用函数处理之前，清理一些资源——释放内存、关闭数据库连接等。

请注意，从内部 `try` 块重新抛出异常并不会使该异常对内部 `try` 块的其他处理程序可用。当处理程序正在执行时，任何抛出的异常（包括当前异常）都需要由*包围*当前处理程序的 `try` 块的处理程序捕获，如图 16-6 所示。重新抛出的异常不会被复制，这一点非常重要，尤其是当异常是一个派生类对象，并且它初始化了一个基类引用参数时。我们将通过一个示例来演示这一点。

![../images/326945_6_En_16_Chapter/326945_6_En_16_Fig6_HTML.png](img/326945_6_En_16_Fig6_HTML.png)

图 16-6.
重新抛出异常

这个示例抛出了 `Trouble`、`MoreTrouble` 和 `BigTrouble` 异常对象，然后重新抛出了其中一些，以展示该机制的工作原理：

```cpp
// Ex16_05.cpp
// 重新抛出异常
import ;
import ;   // 用于 typeid() 返回的 std::type_info 类型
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
std::cout << "在内部块中捕获到 Trouble 对象：" << t.what() << std::endl;
else
throw;     // 重新抛出当前异常
}
}
catch (const Trouble& t)
{
std::cout << typeid(t).name() << " 对象在外部块中被捕获："
<< t.what() << std::endl;
}
std::cout << "for 循环结束（在 catch 块之后）- i 为 " << i << std::endl;
}
}
```

此示例显示以下输出：

```
for 循环结束（在 catch 块之后）- i 为 0
for 循环结束（在 catch 块之后）- i 为 1
for 循环结束（在 catch 块之后）- i 为 2
在内部块中捕获到 Trouble 对象：出现了一个问题
for 循环结束（在 catch 块之后）- i 为 3
for 循环结束（在 catch 块之后）- i 为 4
class MoreTrouble 对象在外部块中被捕获：还有更多麻烦...
for 循环结束（在 catch 块之后）- i 为 5
class BigTrouble 对象在外部块中被捕获：真的有大麻烦...
for 循环结束（在 catch 块之后）- i 为 6
```

`for` 循环的工作方式与上一个示例相同，但这次有一个 `try` 块嵌套在另一个 `try` 块内部。与上一个示例相同的异常对象序列在内部 `try` 块中被抛出，并且所有异常对象都被匹配的 `catch` 块捕获，因为参数是对基类 `Trouble` 的引用。`catch` 块中的 `if` 语句测试传入对象的类类型，如果它是 `Trouble` 类型，则执行输出语句。对于任何其他类型的异常，该异常会被重新抛出，因此可供外部 `try` 块的 `catch` 块捕获。该参数也是对 `Trouble` 的引用，因此它能捕获所有派生类对象。输出显示它捕获了重新抛出的对象，并且它们仍然保持原始状态。

你可能会认为内部 `try` 块处理程序中的 `throw` 语句等同于以下语句：

```
throw t;      // 重新抛出当前异常
```

毕竟，你只是在重新抛出异常，不是吗？答案是否定的；这里有一个关键区别。如果你对程序代码进行此修改并再次运行，你将得到以下输出：

```
for 循环结束（在 catch 块之后）- i 为 0
for 循环结束（在 catch 块之后）- i 为 1
for 循环结束（在 catch 块之后）- i 为 2
在内部块中捕获到 Trouble 对象：出现了一个问题
for 循环结束（在 catch 块之后）- i 为 3
for 循环结束（在 catch 块之后）- i 为 4
class Trouble 对象在外部块中被捕获：还有更多麻烦...
for 循环结束（在 catch 块之后）- i 为 5
class Trouble 对象在外部块中被捕获：真的有大麻烦...
for 循环结束（在 catch 块之后）- i 为 6
```

指定了显式异常对象的语句是在抛出一个新的异常，而不是重新抛出原始异常。这会导致原始异常对象被复制，使用的是 `Trouble` 类的拷贝构造函数。又是那个令人头疼的对象切片问题！每个对象的派生部分都被切掉了，因此在每种情况下，你只剩下基类子对象。从输出中你可以看到，`typeid()` 运算符将所有异常都识别为 `Trouble` 类型。因此：

**提示**

始终按值抛出，按 `const` 引用捕获，并使用 `throw;` 语句重新抛出。

## 未处理的异常

如果抛出的异常未被直接或间接捕获（即不必像我们之前讨论的那样必须在同一函数内捕获），程序会立即终止。实际上，这种终止会非常突然。例如，静态对象的析构函数将不再被调用；也无法保证调用栈上仍分配的任何对象的析构函数会被执行。换句话说，程序会瞬间*崩溃*。

**注意**

实际上，如果异常未被捕获，标准库函数 `std::terminate()` 会被调用（声明在 `<exception>` 模块中），该函数默认会调用 `std::abort()`（声明在 `<cstdlib>` 中），从而终止程序。未捕获异常的此事件序列如图 16-7 所示。

![../images/326945_6_En_16_Chapter/326945_6_En_16_Fig7_HTML.png](img/326945_6_En_16_Fig7_HTML.png)

图 16-7.
未捕获的异常

从技术上讲，可以通过向 `std::set_terminate()` 传递函数指针来覆盖 `std::terminate()` 的行为。然而，这很少被推荐，应仅保留用于（双关语……）特殊情况。此外，在终止处理程序中允许执行的操作也有限。可接受的用途包括确保某些关键资源被正确清理，或编写所谓的*崩溃转储*，以便客户将其发送给您进行进一步诊断。这些主题对于本书来说过于深入，不值得进一步讨论。但有一件事你绝不能做：在调用 `std::terminate()` 后试图让程序继续运行！根据定义，`std::terminate()` 是在发生*不可恢复错误*后调用的；任何恢复尝试都会导致未定义行为。你的终止处理程序必须以两个函数调用之一结束：`std::abort()` 或 `std::_Exit()`。^(⁴³) 这两个函数都会结束程序而不执行任何进一步清理（两者的区别在于，使用后者时你可以决定进程向环境返回哪个错误代码）。

在未捕获异常后终止程序听起来可能很严厉，但还有什么其他选择呢？请记住，通常只有在发生需要进一步关注的意外且不可恢复的情况时，你才会抛出异常。如果结果发现没有适当的代码来处理这个错误，还能有什么其他行动方案？程序本质上处于某种意外的错误状态，因此若无其事地继续运行通常只会导致更多、甚至可能更严重的错误。这些次要错误可能更难诊断。因此，唯一合理的做法就是停止执行。

## 捕获所有异常

你可以使用省略号 `(...)` 作为 `catch` 块的参数规范，以指示该块应处理任何异常：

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

这个 `catch` 块处理任何类型的异常，因此这样的处理程序必须始终是 `try` 块处理程序序列中的最后一个。当然，你无法知道异常是什么，正如我们稍后将解释的，这通常会使你无法正确处理错误。请注意，即使你对异常一无所知，仍然可以像上一个示例那样重新抛出异常。

你可以修改之前的示例，通过使用省略号代替参数来捕获内部 `try` 块的所有异常：

```cpp
// Ex16_06.cpp
// 捕获任何异常
import ;
import ;  // 用于使用 typeid()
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
std::cout << "哦天哪，大麻烦。让我们现在就处理它。" << std::endl;
// 不重新抛出...
}
catch (...)   // 捕获任何其他异常
{
std::cout << "我们捕获了其他东西！让我们重新抛出它。" << std::endl;
throw;      // 重新抛出当前异常
}
}
catch (const Trouble& t)
{
std::cout << typeid(t).name() << " 对象在外部块中被捕获: "
<< t.what() << std::endl;
}
std::cout << "for 循环结束（在 catch 块之后）- i 是 " << i << std::endl;
}
}
```

这将产生以下输出：

```
for 循环结束（在 catch 块之后）- i 是 0
for 循环结束（在 catch 块之后）- i 是 1
for 循环结束（在 catch 块之后）- i 是 2
我们捕获了其他东西！让我们重新抛出它。
class Trouble 对象在外部块中被捕获: 有一个问题
for 循环结束（在 catch 块之后）- i 是 3
for 循环结束（在 catch 块之后）- i 是 4
我们捕获了其他东西！让我们重新抛出它。
class MoreTrouble 对象在外部块中被捕获: 还有更多麻烦...
for 循环结束（在 catch 块之后）- i 是 5
哦天哪，大麻烦。让我们现在就处理它。
for 循环结束（在 catch 块之后）- i 是 6
```

内部 `try` 块的最后一个 `catch` 块使用省略号作为参数规范，因此任何被抛出但未被同一 `try` 块的其他 `catch` 块捕获的异常都将被此 `catch` 块捕获。每次捕获到异常时，都会显示一条消息，并且异常被重新抛出，以便由外部 `try` 块的 `catch` 块捕获。在那里，其类型被正确识别，并显示其 `what()` 成员返回的字符串。`BigTrouble` 类的异常将由相应的内部 `catch` 块处理；由于它们在那里没有被重新抛出，因此不会到达外部 `catch` 块。

**警告**

如果你的代码会抛出不同类型的异常，可能会倾向于使用一个捕获所有异常的块来一次性捕获它们。毕竟，这比为每种可能的异常类型枚举 `catch` 块的工作量要少。类似地，如果你调用不太熟悉的函数，快速添加一个捕获所有异常的块比研究这些函数可能抛出哪些异常类型要容易得多。然而，这很少是最佳方法。捕获所有异常的块有风险：它可能会捕获需要更具体处理的异常，或者掩盖意外的、危险的错误。它们也不允许进行大量的错误记录或诊断。我们经常在代码中遇到这样的模式：

```cpp
try
{
doSomething();
}
catch (...)
{
// 哎呀。出了点问题... 让我们忽略发生了什么并祈祷好运...
}
```

注释通常不会真的包含“忽略错误并祈祷好运”这部分内容，但它们实际上就是这个意思。这种模式背后的动机通常是“总比未捕获的异常要好”。而事实是，这多半只是程序员懒惰的表现。在交付稳定、容错的程序时，没有任何东西能替代经过深思熟虑的、正确的错误处理代码。正如我们在本章引言中所说，编写错误处理和恢复代码需要时间。因此，虽然全能捕获块可能是一种诱人的捷径，但通常更可取的做法是显式检查你调用的函数可能抛出哪些异常类型，并针对每种类型考虑是否应该添加一个 `catch` 块，和/或将其留给调用函数来处理异常。一旦你知道了异常类型，通常可以从对象中提取出更有用的信息（比如使用我们 `Trouble` 类的 `what()` 函数），并将其用于正确的错误处理和日志记录。还要注意，尤其是在开发过程中，程序崩溃实际上比全能捕获更好。这样你至少能了解到潜在的错误，而不是盲目地忽略它们，并可以调整代码来正确地预防或从这些错误中恢复。

不要误会，我们并不是说永远不应该使用全能捕获块——它们确实有其用途。例如，在记录日志或清理后重新抛出的全能捕获块就特别有用。我们只是想提醒你，不要将它们用作更精准错误处理的简单、低劣的替代品。

## 不抛出异常的函数

原则上，任何函数都可能抛出异常，包括普通函数、成员函数、虚函数、重载运算符，甚至构造函数和析构函数。因此，每次你在某处调用某个函数时，都应该学会思考可能出现的潜在异常，以及是否应该用 `try` 块来处理它们。当然，这并不意味着每个函数调用都需要被 `try` 块包围。只要你不是在 `main()` 中工作，通常完全可以接受将捕获异常的责任委托给函数的调用者。

不过，有时你非常清楚自己正在编写的函数永远不会抛出异常。有些类型的函数甚至根本不应该抛出异常。本节简要讨论这些情况以及 C++ 为此提供的语言特性。

### noexcept 说明符

通过在函数头后附加 `noexcept` 关键字，你可以指定该函数永远不会抛出异常。例如，以下代码指定了 `doThat()` 函数永远不会抛出异常：

```cpp
void doThat(int argument) noexcept;
```

如果你在函数头中看到 `noexcept`，就可以确信这个函数永远不会抛出异常。编译器会确保，如果一个 `noexcept` 函数*确实*无意中抛出了函数内部未捕获的异常，该异常不会在运行时传播到调用函数。相反，C++ 程序会将其视为不可恢复的错误，并调用 `std::terminate()`。正如本章前面所讨论的，`std::terminate()` 总是导致进程的突然终止。

请注意，这并不意味着不允许在函数内部抛出异常；它只意味着不会有异常逃逸出该函数。也就是说，如果在执行 `noexcept` 函数期间抛出了异常，该异常必须在该函数内部的某处被捕获，并且不再重新抛出。例如，以下形式的 `doThat()` 实现是完全合法的：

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

`noexcept` 说明符可用于所有函数，包括成员函数、构造函数和析构函数。你将在本章后面看到具体的例子。

在后面的章节中，你甚至会遇到几种应始终声明为 `noexcept` 的函数类型。这包括 `swap()` 函数（在第 17 章中讨论）和移动成员（在第 18 章中讨论）。

**注意**

与 Java 等语言不同，在 C++ 中你不能指定非 `noexcept` 函数可能抛出哪些类型的异常。过去可以通过在函数头后附加 `throw(exception_type1, ..., exception_typeN)` 来实现，但该特性已从语言中移除。

### 异常与析构函数

从 C++11 开始，析构函数通常隐式地是 `noexcept` 的。即使你在定义析构函数时没有指定 `noexcept`，编译器通常也会隐式地添加一个。这意味着，如果执行以下类的析构函数，异常将永远不会离开该析构函数。相反，`std::terminate()` 总是会被调用（根据编译器添加的隐式 `noexcept` 说明符）：

```cpp
class MyClass
{
public:
~MyClass() { throw BigTrouble{}; }
};
```

原则上，可以定义一个允许抛出异常的析构函数。你可以通过添加显式的 `noexcept(false)` 说明符来实现。但由于通常绝不应该这样做，^(⁴⁴) 我们不再进一步讨论或考虑这种可能性。

**提示**

绝不允许异常离开析构函数。所有析构函数通常^(⁴⁵) 都是 `noexcept` 的，即使没有显式指定，因此它们抛出的任何异常都会触发对 `std::terminate()` 的调用。

# 异常与资源泄漏

确保所有异常都被捕获可以防止程序发生灾难性故障。而通过位置恰当且粒度足够细的 `catch` 块来捕获异常，则能让你妥善处理所有错误。这样，程序在任何时候要么呈现期望的结果，要么能精确告知用户哪里出了问题。但这还不是故事的终点！一个从外部看似稳健运行的程序，内部可能仍隐藏着缺陷。例如，考虑下面这个示例程序（它使用了与 `Ex16_06` 相同的 `troubles` 模块）：

```cpp
// Ex16_07.cpp
// 异常可能导致资源泄漏！
import ;
import troubles;
#include    // 用于 std::sqrt()
double computeValue(size_t x);         // 计算单个值的函数
double* computeValues(size_t howMany); // 计算值数组的函数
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
std::cout << "别担心：我已经捕获它了！" << std::endl;
}
}
double* computeValues(size_t howMany)
{
double* values{ new double[howMany]; }
for (size_t i {}; i < howMany; ++i)
values[i] = computeValue(i);
return values;
}
double computeValue(size_t x)
{
if (x < 100)
return std::sqrt(x);   // 返回输入参数的平方根
else
throw Trouble{"麻烦的问题在于，它一开始总是很有趣！"};
}
```

运行此程序时，一旦 `computeValues()` 中的循环计数器达到 `100`，就会抛出 `Trouble` 异常。由于异常在 `main()` 中被捕获，程序不会崩溃。它甚至向用户保证一切正常。如果这是一个真实的程序，你甚至可以告知用户此操作具体出了什么问题，并允许用户继续操作。但这并不意味着你已经高枕无忧了！你能发现这个程序还出了什么问题吗？

`computeValues()` 函数在自由存储区中分配了一个 `double` 数组，尝试填充它，然后将数组返回给调用者。释放这块内存是调用者（本例中为 `main()`）的责任。然而，由于异常在 `computeValues()` 执行中途被抛出，其 `values` 数组实际上从未返回给 `main()`。因此，该数组也从未被释放。换句话说，我们刚刚泄漏了一个包含 10,000 个 `double` 的数组！

假设 `computeValue()` 本质上偶尔会引发 `Trouble` 异常，那么修复此泄漏的唯一地方就在 `computeValues()` 函数中。毕竟，`main()` 从未收到指向泄漏内存的指针，因此在那里对此无能为力。按照本章迄今为止的精神，第一个显而易见的解决方案是在 `computeValues()` 中添加一个 `try` 块，如下所示（你可以在 `Ex16_07A` 中找到此解决方案）：

```cpp
double* computeValues(size_t howMany)
{
double* values{ new double[howMany] };
try
{
for (size_t i {}; i < howMany; ++i)
values[i] = computeValue(i);
return values;
}
catch (const Trouble&)
{
std::cout << "我察觉到麻烦了... 正在释放内存..." << std::endl;
delete[] values;
throw;
}
}
```

请注意，`values` 必须在 `try` 块外部定义。否则，该变量将是 `try` 块的局部变量，我们就无法在 `catch` 块中再引用它。如果你像这样重新定义 `computeValues()`，则程序的其余部分无需进一步修改。它仍然会产生类似的结果，只不过这次 `values` 数组不会被泄漏：

```
我察觉到麻烦了... 正在释放内存...
别担心：我已经捕获它了！
```

虽然这个带有 `try` 块的 `computeValues()` 函数构成了一个完全正确的程序，但它并非最推荐的方法。该函数的代码长度增加了一倍，复杂度也增加了一倍。下一节将介绍更好的解决方案，这些方案没有这些缺点。

## 资源获取即初始化

现代 C++ 的标志之一就是所谓的 RAII 惯用法，它是“资源获取即初始化”的缩写。其前提是，每次获取资源时，都应通过初始化一个对象来完成。自由存储区中的内存是一种资源，但其他例子还包括文件句柄（持有句柄时，其他进程通常无法访问该文件）、互斥锁（用于并发编程中的同步）、网络连接等等。根据 RAII 原则，*每一个*这样的资源都应该由一个对象来管理，该对象要么分配在栈上，要么作为成员变量。避免资源泄漏的技巧在于，默认情况下，该对象的析构函数会确保资源始终被释放。

让我们创建一个简单的 RAII 类来演示此惯用法的工作原理：

```cpp
class DoubleArrayRAII final
{
public:
DoubleArrayRAII(size_t size) : m_resource{ new double[size] } {}
~DoubleArrayRAII()
{
std::cout << "正在释放内存..." << std::endl;
delete[] m_resource;
}
// 删除拷贝构造函数和拷贝赋值运算符
DoubleArrayRAII(const DoubleArrayRAII&) = delete;
DoubleArrayRAII& operator=(const DoubleArrayRAII&) = delete;
// 数组下标运算符
double& operator[](size_t index) noexcept { return m_resource[index]; }
const double& operator[](size_t index) const noexcept { return m_resource[index]; }
// 访问封装资源的函数
double* get() const noexcept { return m_resource; }
// 指示 RAII 对象移交资源的函数。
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

资源——本例中为容纳 `double` 数组的内存——由 RAII 对象的构造函数获取，并由其析构函数释放。对于这个 RAII 类，关键在于资源（为其数组分配的内存）只被释放一次。如果不添加自定义的拷贝成员，我们就绝不能允许复制现有的 `DoubleArrayRAII` 对象；否则，最终会有两个 `DoubleArrayRAII` 对象指向同一资源。你可以通过删除*两个*拷贝成员来实现这一点（如第 12 章和第 13 章所示）。

RAII 对象通常通过添加适当的成员函数和运算符来模拟其管理的资源。在我们的例子中，资源是一个数组，因此我们定义了熟悉的数组下标运算符。除此之外，通常还存在用于访问资源本身的函数（我们的 `get()` 函数），以及用于解除 RAII 对象释放资源责任的函数（`release()` 函数）。

借助这个 RAII 类，你可以安全地重写 `computeValues()` 函数，如下所示：

```cpp
double* computeValues(size_t howMany)
{
DoubleArrayRAII values{howMany};
for (size_t i {}; i < howMany; ++i)
values[i] = computeValue(i);
return values.release();
}
```

现在，如果在计算值的过程中出现任何问题（即，如果 `computeValue(i)` 抛出异常），编译器保证会调用 RAII 对象的析构函数，这反过来又保证了 `double` 数组的内存被正确释放。一旦所有值都计算完毕，我们再次将 `double` 数组连同删除它的责任一起移交给调用者。请注意，如果在返回之前没有调用 `release()`，那么 `DoubleArrayRAII` 对象的析构函数仍然会删除该数组。

**警告**
无论是否发生异常，`DoubleArrayRAII` 对象的析构函数都会被调用。因此，如果在 `computeValues()` 函数的最后一行调用的是 `get()` 而不是 `release()`，我们仍然会删除正在从函数返回的数组。在 RAII 惯用法的其他应用中，其核心理念是始终释放已获取的资源，即使操作成功也不例外。例如，在执行文件输入/输出（I/O）时，无论 I/O 操作成功还是失败，通常都需要在最后释放文件句柄。

最终的程序名为 `Ex16_07B`。其运行结果表明，即使我们没有在 `computeValues()` 中添加任何复杂的异常处理代码，内存仍然被正确释放：

```
Freeing memory...
No worries: I've caught it!
```

**提示**
即使你的程序不使用异常，仍然建议始终采用 RAII 惯用法来安全地管理资源。诚然，由异常导致的内存泄漏可能更难发现，但资源泄漏同样容易出现在包含多个 `return` 语句的函数中。如果没有 RAII，很容易忘记在每个 `return` 语句之前释放所有资源，尤其是当后来有人（并非最初编写该函数的人）返回代码并添加额外的 `return` 语句时。

## 用于动态内存的标准 RAII 类

在上一节中，我们创建了 `DoubleArrayRAII` 类来帮助说明 RAII 惯用法的工作原理。同时，了解如何自己实现一个 RAII 类也很重要。在你的职业生涯中，几乎肯定会在某个时候创建一个或两个 RAII 类来管理特定于应用程序的资源。

不过，标准库中当然也存在执行与 `DoubleArrayRAII` 相同任务的类型。因此，在实践中，你永远不需要编写 RAII 类来管理数组。

第一个这样的类型是 `std::unique_ptr<T[]>`。如果你包含了 `<memory>` 模块，可以按如下方式编写 `computeValues()`：

```cpp
double* computeValues(size_t howMany)
{
auto values{ std::make_unique(howMany) };  // 类型为 unique_ptr
for (size_t i {}; i < howMany; ++i)
values[i] = computeValue(i);
return values.release();
}
```

实际上，使用 `std::unique_ptr<>` 时，更好的写法如下：

```cpp
std::unique_ptr computeValues(size_t howMany)
{
auto values { std::make_unique(howMany); }
for (size_t i {}; i < howMany; ++i)
values[i] = computeValue(i);
return values;
}
```

如果你从 `computeValues()` 返回 `unique_ptr<>` 本身，当然需要相应地调整 `main()` 函数。如果这样做，你会注意到不再需要其中的 `delete[]` 语句。这又消除了一处潜在的内存泄漏源！除非你需要将资源传递给某个遗留函数，否则几乎不需要从 RAII 对象中释放资源。只需直接传递 RAII 对象本身即可！

**注意**
如果你尝试像这样从 `computeValues()` 返回一个 `DoubleArrayRAII` 对象，将会遇到一个编译器错误，提示其拷贝构造函数已被删除。要从函数返回 `DoubleArrayRAII`，首先需要为该类启用*移动语义*（正如 `std::unique_ptr<>` 所做的那样）。我们将在第 18 章进一步解释这一点。

由于我们处理的资源是动态数组，你当然知道也可以直接使用 `std::vector<>`：

```cpp
std::vector computeValues(size_t howMany)
{
std::vector values;
for (size_t i {}; i < howMany; ++i)
values.push_back( computeValue(i) );
return values;
}
```

在这种情况下，`vector<>` 可能是最合适的选择。毕竟，`vector<>` 是专门为管理和操作动态数组而设计的。无论你偏好哪种方式，本节的核心信息仍然如下：

**提示**
所有动态内存都应由 RAII 对象管理。标准库为此提供了智能指针（如 `std::unique_ptr<>` 和 `shared_ptr<>`）以及动态容器（如 `std::vector<>`）。在使用智能指针时，应始终使用 `make_unique()` 和 `make_shared()` 而不是 `new` / `new[]`。这些指导原则的一个重要结果是，在现代 C++ 程序中，`new`、`new[]`、`delete` 和 `delete[]` 运算符通常没有用武之地。为了安全起见：始终、始终使用 RAII 对象！

## 标准库异常

标准库中定义了不少异常类型。它们都派生自定义在`<exception>`模块中的`std::exception`类，并且都位于`std`命名空间中。作为参考，标准异常类的层次结构如图 16-8 所示。

![../images/326945_6_En_16_Chapter/326945_6_En_16_Fig8_HTML.png](img/326945_6_En_16_Fig8_HTML.png)

图 16-8. 标准异常类类型及其定义所在的模块

许多标准异常类型可分为两组，每组由一个派生自`exception`的基类标识。这两个基类`logic_error`和`runtime_error`都定义在`<stdexcept>`模块中。大多数情况下，标准库函数不会直接抛出`logic_error`或`runtime_exception`对象，只会抛出派生自这些类型的对象。派生自它们的异常列在图 16-8 的前两列中。将类型归入异常层次结构中任一分支的规则如下：

*   以`logic_error`为基类的类型，是针对那些（至少原则上）可以在程序执行前就被检测到的错误而抛出的异常，因为它们是由程序逻辑缺陷引起的。抛出`logic_error`的典型情况包括：使用一个或多个无效参数调用函数，或者在对象状态不满足特定函数的要求（或*前置条件*）时调用其成员函数。通过在函数调用前显式检查参数或对象状态的有效性，你可以在程序中避免这些类型的错误。

*   另一组派生自`runtime_error`的异常，用于通常依赖于数据且只能在运行时检测到的错误。例如，派生自`system_error`的异常通常封装了源自底层操作系统调用（如文件输入/输出失败）的错误。文件访问，如同与任何硬件的交互一样，总是可能以无法事先预测的方式失败（想想磁盘故障、电缆拔出、网络故障等等）。

图 16-8 中有很多异常类型；我们不会逐一深究它们都源自何处。你的库文档会指明函数何时抛出异常。这里我们只提及一些由你已经熟悉的操作抛出的异常类型：

*   `std::out_of_range`异常类型用于当使用无效索引访问类似数组的数据结构时（通常定义为超出有效范围`[0, size-1]`）。`std::string`的多个成员函数会抛出此异常，`std::vector<>`和`std::array<>`的`at()`访问器函数也是如此。对于后者，相应的重载运算符——数组访问`operator[]()`——不会对索引进行边界检查。向这些运算符传递无效索引会导致未定义行为。

*   当传入无效的格式字符串时，`std::format()`会抛出`std::format_error`。因此，为了调试新格式字符串失败的原因，临时用`try`-`catch`块包围相应的`std::format()`表达式，并打印出对捕获的异常调用`what()`的结果（另请参见第 2 章）可能会很有用。不过，一旦格式字符串正常工作，`std::format()`通常不会再抛出异常，你应该再次移除这段调试代码。否则它只会使你的代码变得杂乱。

*   如果对多态类型的空指针进行解引用，`typeid()`运算符会抛出`std::bad_typeid`异常。

*   如果`expr`无法转换为`T&`，`dynamic_cast<T&>(expr)`操作会抛出`std::bad_cast`异常。只有在转换为引用类型`T&`时才会发生异常。当转换为指针类型`T*`失败时，`dynamic_cast<T*>(expr)`只会求值为`nullptr`。

*   调用不包含值的`std::optional<>`对象的`value()`成员会抛出`bad_optional_access`异常。不过，`optional<>`的`*`和`->`运算符从不抛出异常。在没有值的`optional<>`上使用这些运算符会导致未定义行为。在实践中，这意味着你会读到垃圾数据。

*   `new`和`new[]`运算符可能会抛出`std::bad_alloc`异常（或派生自`bad_alloc`的其他异常）。例如，如果传入负数或过大的数组大小，`new[]`运算符会抛出`std::bad_array_new_length`异常。但即使输入有效，如果内存分配失败，这两个运算符也可能抛出`bad_alloc`异常。可能的原因包括自由存储区损坏或可用内存不足。因此，任何需要动态内存分配的操作也可能抛出`bad_alloc`异常。此类操作的显著例子包括，例如，向`std::vector<>`或`std::string`对象复制或添加元素。

### 异常类定义

你可以使用标准异常类作为自定义异常类的基类。由于所有标准异常类都以`std::exception`为基类，了解该类包含哪些成员是个好主意，因为这些成员会被所有其他异常类继承。`exception`类在`<exception>`模块中定义如下：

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

这是`public`类接口规范。特定实现可能包含额外的非`public`成员。其他标准异常类也是如此。成员函数声明中的`noexcept`指定它们不会抛出异常，正如我们之前讨论过的。析构函数默认是`noexcept`。请注意，这里没有成员变量。`what()`返回的以空字符结尾的字符串是在函数定义体内定义的，并且依赖于具体实现。此函数声明为`virtual`，因此它在任何从`exception`派生的类中都将为`virtual`。如果你有一个虚函数能够传递与每种异常类型相对应的消息，你可以用它来提供一种基本且经济的方式来记录任何抛出的异常。

带有基类参数的`catch`块可以匹配任何派生类异常类型，因此你可以使用`exception&`类型的参数来捕获任何标准异常。当然，你也可以使用`logic_error&`或`runtime_error&`类型的参数来捕获从这些类派生的任何异常类型。你可以为`main()`函数提供一个`try`块，外加一个用于捕获`exception`类型异常的`catch`块：

```cpp
int main()
{
try
{
// main 的代码...
}
catch (const std::exception& ex)
{
std::cerr << typeid(ex).name() << " caught in main: " << ex.what() << std::endl;
return 1;  // 返回非零值表示失败
}
}
```

`catch`块捕获所有以`exception`为基类的异常，并输出异常类型和`what()`函数返回的消息。因此，这个简单的机制能让你了解程序中任何抛出且未被捕获的异常信息。如果你的程序使用了并非派生自`exception`的异常类，那么一个使用省略号代替参数类型的额外`catch`块可以捕获所有其他异常，但在此情况下你将无法访问异常对象，也无法获得关于它的任何信息。

像这样将`main()`的主体设为`try`块，只应被视为最后手段的回退机制。更推荐使用局部`try`块，因为它们提供了一种直接的方式来定位抛出异常时的源代码位置。此外，在意外失败后让程序崩溃并不一定是坏事。例如，如果你将程序配置为在未捕获异常时写入崩溃转储（也称为*核心转储*），或者操作系统本身就支持此功能，那么你从崩溃转储中获得的错误来源信息通常比从捕获的异常对象中提取的更多。当然，在记录你能从`main()`中未处理的异常中获取的信息后，再重新抛出它们也是一个选项。

`logic_error`和`runtime_error`类各自仅在其从`exception`继承的成员基础上增加了两个构造函数。示例如下：

```cpp
namespace std
{
class logic_error : public exception
{
public:
explicit logic_error(const string& what_arg);
explicit logic_error(const char* what_arg);
private:
// ... (实现细节，无疑包含一个 std::string 成员变量)
};
}
```

`runtime_error`的定义类似，并且除了`system_error`之外的所有子类也都具有接受`string`或`const char*`参数的构造函数。`system_error`类增加了一个类型为`std::error_code`的成员变量，用于记录错误码，并且其构造函数提供了指定错误码的方式。你可以查阅你的库文档以获取更多详细信息。

### 使用标准异常

没有理由不在你的代码中使用标准库中定义的异常类，而且有充分的理由你应该这样做。你可以通过两种方式使用标准异常类型：要么在你的代码中直接抛出标准类型的异常，要么使用标准异常类作为自定义异常类型的基类。

#### 直接抛出标准异常

显然，如果你要抛出标准异常，只应在与其用途一致的情况下抛出。这意味着，例如，你不应该抛出`bad_cast`异常，因为它们已经有特定的角色。抛出`std::exception`类型的对象也不太有意义，因为它过于通用；它不提供可以传递描述性字符串的构造函数。最有趣的标准异常类是在`<stdexcept>`模块中定义的，它们派生自`logic_error`或`runtime_error`。用一个熟悉的例子来说，当向`Box`类构造函数提供无效尺寸作为参数时，你可以抛出一个标准的`out_of_range`异常：

```cpp
Box::Box(double length, double width, double height)
: m_length {length}, m_width {width}, m_height {height}
{
if (length <= 0.0 || width <= 0.0 || height <= 0.0)
throw std::out_of_range{"零或负的 Box 尺寸。"};
}
```

如果任何参数为零或负数，构造函数的主体将抛出一个`out_of_range`异常。当然，源文件需要包含定义`out_of_range`类的`<stdexcept>`模块。`out_of_range`类型是一种`logic_error`，因此非常适合这种特定用途。这里的另一个候选是更通用的`std::invalid_argument`异常类。不过，如果没有预定义的异常类能满足你的需求，你可以自己派生一个异常类。

# 派生自定义异常类

从标准异常类之一派生自定义类的一个主要优点是，你的类将成为同一家族的一部分。这使得你可以在同一个 `catch` 块中同时捕获标准异常和自定义异常。例如，如果你的异常类派生自 `logic_error`，那么参数类型为 `logic_error&` 的 `catch` 块将同时捕获你的异常和具有该基类的标准异常。参数类型为 `exception&` 的 `catch` 块始终会捕获标准异常——只要你的类以 `exception` 为基类，也会捕获你的异常。

你可以通过从 `exception` 类派生，将 `Trouble` 异常类及其派生类简单地纳入标准异常家族。只需按如下方式修改类定义：

```cpp
class Trouble : public std::exception
{
public:
    explicit Trouble(std::string_view message = "There's a problem");
    const char* what() const noexcept override;
private:
    std::string m_message;
};
```

这提供了基类中定义的虚成员函数 `what()` 的自定义实现。由于这是对基类成员的重定义，我们在 `what()` 的声明中添加了 `override`。按照惯例，我们还移除了 `virtual` 说明符。但更有趣的是，我们添加了 `noexcept` 说明符，以表明 `what()` 不会抛出任何异常。事实上，我们必须这样做。任何对 `noexcept` 函数的重写也必须是 `noexcept` 的。同样值得一提的是，`noexcept` 必须始终在 `const` 之后、`override` 之前指定。

成员函数的定义必须包含与类定义中函数相同的异常说明符。因此，`what()` 函数变为如下形式（`virtual` 或 `override` 不得重复，但 `noexcept` 需要重复）：

```cpp
const char* Trouble::what() const noexcept { return m_message.c_str(); }
```

> **注意**
>
> 我们故意没有为 `Trouble` 的构造函数添加 `noexcept` 说明符。这个构造函数不可避免地需要将给定的错误消息复制到对应的 `std::string` 成员变量中。而这又不可避免地涉及字符数组的分配。内存分配至少原则上总是可能出错，并抛出 `std::bad_alloc` 异常。

为了更具体的示例，让我们再次回到 `Box` 类定义。对于上一节定义的构造函数，从 `std::out_of_range` 派生一个异常类可能会很有用，以便提供更具体的字符串供 `what()` 返回，从而标识导致异常抛出的问题。你可以这样做：

```cpp
export module dimension_error;
import <stdexcept>;   // 用于派生异常类，如 std::out_of_range
import <string>;      // 用于 std::to_string()

export class DimensionError : public std::out_of_range
{
public:
    explicit DimensionError(double value)
        : std::out_of_range{"Zero or negative dimension: " + std::to_string(value)}
        , m_value{value} {}

    // 获取无效维度值的函数
    double getValue() const noexcept { return m_value; }

private:
    double m_value;
};
```

构造函数提供了一个参数，用于指定导致异常抛出的维度值。它通过连接一条消息和 `value` 形成一个新的 `string` 对象，来调用基类构造函数。`to_string()` 函数是一个定义在 `<string>` 模块中的模板函数；它返回其参数的 `string` 表示形式，参数可以是任何数值类型的值。继承而来的 `what()` 函数将返回创建 `DimensionError` 对象时传递给构造函数的任何字符串。这个特定的异常类还添加了一个成员变量来存储无效值，以及一个公共函数来获取它，例如在 `catch` 块中使用。

以下展示了如何在 `Box` 类定义中使用这个异常类：

```cpp
// Box.cppm
export module box;
import <algorithm>;       // 用于 std::min() 函数模板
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

如果任何参数为零或负数，`Box` 构造函数会抛出一个 `DimensionError` 异常。构造函数使用 `<algorithm>` 模块中的 `min()` 模板函数来确定指定的维度参数中的最小值——这将是最严重的违规者。注意使用了所谓的初始化列表来查找三个元素中的最小值。结果表达式 `std::min({l, w, h})` 肯定比 `std::min(l, std::min(w, h))` 更优雅，你同意吗？

以下示例演示了 `DimensionError` 类的实际应用：

```cpp
// Ex16_09.cpp
// 使用异常类
import <iostream>;
import <exception>;
import box;

int main()
{
    try
    {
        Box box1 {1.0, 2.0, 3.0};
        std::cout << "box1 volume is " << box1.volume() << std::endl;

        Box box2 {1.0, -2.0, 3.0};
        std::cout << "box2 volume is " << box2.volume() << std::endl;
    }
    catch (const std::exception& ex)
    {
        std::cout << "Exception caught in main(): " << ex.what() << std::endl;
    }
}
```

该示例的输出如下：

```
box1 volume is 6
Exception caught in main(): Zero or negative dimension: -2.000000
```

`main()` 的函数体是一个 `try` 块，其 `catch` 块捕获任何以 `std::exception` 为基类的异常类型。输出显示，当维度为负数时，`Box` 类构造函数抛出了一个 `DimensionError` 异常对象。输出还显示，`DimensionError` 从 `out_of_range` 继承的 `what()` 函数输出了在 `DimensionError` 构造函数调用中形成的字符串。

你是否注意到 `Ex16_09.cpp` 并没有导入 `dimension_error` 模块，尽管它捕获并处理了 `DimensionError` 异常？它不必这样做，因为我们是通过对 `const std::exception` 的引用来捕获异常，而不是通过对 `const DimensionError` 的引用。并且为了使 `std::exception` 的虚函数 `what()` 正常工作，编译器只需要知道 `<exception>` 模块中 `std::exception` 类的定义。这完全合理：多态性意味着不必知道对象的实际动态类型。因此，你当然也不必导入具体异常类型所属的模块。否则就违背了多态性的目的。所以，只要 `Box` 抛出的异常对象类型派生自 `std::exception`，`main()` 程序就不需要知道该派生类型是什么。

> **提示**
>
> 抛出异常时，始终抛出对象，切勿抛出基本类型。并且这些对象的类应始终直接或间接派生自 `std::exception`。即使你声明了自己的应用程序特定异常层次结构（这通常是个好主意），也应使用 `std::exception` 或其派生类之一作为基类。许多流行的 C++ 库已经遵循了这一准则。仅使用单一、标准化的异常家族，可以更容易地捕获和处理这些异常。

## 总结

异常是 C++ 编程中不可或缺的一部分。多个运算符会抛出异常，而且你已经看到它们在标准库中被广泛用于指示错误。因此，即使你不打算定义自己的异常类，透彻理解异常的工作原理也非常重要。本章涵盖的要点如下：

*   异常是用于在程序中指示错误的对象。
*   可能抛出异常的代码通常包含在 `try` 块中，这使得程序能够检测并处理异常。
*   用于处理 `try` 块中可能抛出的异常的代码，被放置在一个或多个 `catch` 块中，这些 `catch` 块必须紧跟在 `try` 块之后。
*   一个 `try` 块及其 `catch` 块可以嵌套在另一个 `try` 块内部。
*   参数为基类类型的 `catch` 块可以捕获派生类类型的异常。
*   参数指定为省略号（`...`）的 `catch` 块将捕获任何类型的异常。
*   如果异常未被任何 `catch` 块捕获，则会调用 `std::terminate()` 函数，该函数会立即中止程序执行。
*   包括动态分配的内存在内的所有资源，都应始终通过 RAII 对象来获取和释放。这意味着，作为一条规则，在现代 C++ 代码中通常不应再使用关键字 `new` 和 `delete`。
*   标准库提供了各种你应该一致使用的 RAII 类型；你已经知道的包括 `std::unique_ptr<>`、`shared_ptr<>` 和 `vector<>`。
*   函数的 `noexcept` 说明符表明该函数不会抛出异常。如果一个 `noexcept` 函数抛出了它未捕获的异常，则会调用 `std::terminate()`。
*   即使析构函数没有显式的 `noexcept` 说明符，编译器也几乎总会为你生成一个。这意味着你绝不允许异常从析构函数中逃逸；否则，将触发 `std::terminate()`。
*   标准库在 `<stdexcept>` 模块中定义了一系列标准异常类型，这些类型派生自在 `<exception>` 模块中定义的 `std::exception` 类。

## 练习

以下练习让你能够尝试应用本章所学的内容。如果遇到困难，请回顾本章内容寻求帮助。如果之后仍然无法解决，你可以从 Apress 网站（[`www.apress.com/source-code/`](http://www.apress.com/source-code/)）下载解决方案，但这应该是最后的手段。

*   **练习 16-1**。从`std::exception`类派生你自己的异常类`CurveBall`，用于表示任意错误，并编写一个函数，该函数大约有 25% 的概率抛出此异常。实现方法之一是生成一个介于 0（包含）和 100（不包含）之间的随机整数，如果该数字小于 25，则抛出异常。定义一个`main()`函数，调用此函数 1000 次，同时记录异常被抛出的次数。最后，打印出最终计数。当然，如果一切顺利，这个数字应该在 250 左右波动。

*   **练习 16-2**。定义另一个异常类`TooManyExceptions`。然后，在前一个练习中，当捕获到的`CurveBall`异常数量超过十个时，从`CurveBall`异常的`catch`块中抛出此类型的异常。观察如果你忘记捕获该异常会发生什么。

*   **练习 16-3**。还记得我们在第 12 章中遇到的`Ex12_11`难题吗？在那个示例的`Truckload`类中，我们面临一个挑战：定义一个返回`Box&`引用的数组下标运算符（`operator[]`）。问题在于，即使提供给函数的索引越界，我们也必须返回一个`Box&`引用。我们当时的临时解决方案是“发明”一个特殊的空对象，但我们已经指出这个解决方案存在严重缺陷。既然你已经了解了异常，你应该能够最终彻底修复这个函数。选择一个合适的标准库异常类型，并用它来从`Ex12_11`中正确地重新实现`Truckload::operator[]()`。编写一个小程序来测试该运算符的新行为。

*   **练习 16-4**。从图 16-8 中挑选任意数量的标准库异常类型，并编写一个程序，依次触发这些异常（当然，不要自己实际抛出它们）。你应该捕获每个异常，并输出它们包含的`what()`消息，然后再继续触发下一个异常。

*   **练习 16-5**。创建一个名为`readEvenNumber()`的函数，旨在从`std::cin`输入流中读取一个偶数。大约有 25% 的时间，`readEvenNumber()`内部会发生一些非常奇怪的事情，导致抛出`CurveBall`异常。为此，你可以直接复用练习 16-1 中的代码。然而，通常情况下，该函数会验证用户输入，如果用户正确输入了偶数，则返回该偶数。但如果输入无效，该函数会抛出以下异常之一：
    *   如果输入的任何值不是数字，则抛出`NotANumber`异常。
    *   如果用户输入负数，则抛出`NegativeNumber`异常。
    *   如果用户输入奇数，则抛出`OddNumber`异常。
    *   你应该从`std::domain_error`（`<stdexcept>`模块中定义的标准异常类型之一）派生这些新的异常类型。它们的构造函数应构造一个至少包含错误输入值的字符串，然后将该字符串转发给`std::domain_error`的构造函数。
    *   提示：在尝试从`std::cin`读取整数后，你可以使用`std::cin.fail()`来检查整数解析是否成功。如果该成员函数返回`true`，则表明用户输入了一个非数字的字符串。请注意，一旦流处于这种失败状态，在调用`std::cin.clear()`之前，你将无法再使用该流。此外，用户输入的非数值仍会保留在流中——在提取整数失败时它不会被移除。例如，你可以使用`<string>`中定义的`std::getline()`函数来提取它。综合起来，你的代码可能包含如下内容：
```
if (std::cin.fail())
{
    std::cin.clear();  // 重置失败状态
    std::string line;  // 读取错误输入并丢弃它
    std::getline(std::cin, line);
    ...
}
```

*   一旦`readEvenNumber()`辅助函数准备就绪，就使用它来实现`askEvenNumber()`。此函数向`std::cout`打印用户指令，然后调用`readEvenNumber()`来处理实际的输入和输入验证。一旦正确读取到一个数字，`askEvenNumber()`会礼貌地感谢用户输入该数字（消息中应包含该数字本身）。对于`readEvenNumber()`抛出的任何`std::exception`，`askEvenNumber()`至少应将`e.what()`输出到`std::cerr`。任何不是`domain_error`的`exception`都应被重新抛出，因为`askEvenNumber()`不知道如何处理它们。然而，如果异常是`domain_error`，则应重试请求输入偶数，除非该异常是`NotANumber`。如果发生`NotANumber`，`askEvenNumber()`将停止请求输入数字并直接返回。

*   最后，编写一个`main()`函数，该函数执行`askEvenNumber()`并捕获可能抛出的任何`CurveBall`。如果捕获到一个，它应输出“…hit it out of the park!”，因为当生活向你抛出难题时，这就是你应该做的！

*   **练习 16-6**。`Exer16_06`目录包含一个小程序，它调用一个虚构数据库系统的 C 接口（该接口实际上是 MySQL 的 C 接口的简化版本）。与常见的 C 接口一样，我们的数据库接口会返回所谓的各种资源的句柄——这些资源在使用完毕后，需要通过调用另一个接口函数来显式释放。在本例中，有两种这样的资源：数据库连接和用于存储 SQL 查询结果的内存。请仔细阅读`DB.h`中的接口规范，了解应如何使用该接口。由于这是一个练习，在`Exer16_06`的程序中，这些资源在某些条件下可能会泄漏。你能找出资源泄漏的条件吗？由于这是关于异常章节的练习，这些条件当然主要涉及异常。

*   提示：为了理解错误处理可能有多么微妙，你有没有想过当`std::stoi()`接收到一个不包含数字的字符串时会发生什么？查阅标准库参考文档——或者编写一个小测试程序——来找出答案。假设你的客户住在 10B 号或 105/5 号。在我们的程序中会发生什么？如果一位俄罗斯客户住在 к2，即其官方地址的街道“号码”以字母开头，又会怎样？同样，如果某些客户的房屋号码没有填写呢？也就是说，如果数据库中存储的房屋号码是一个空字符串呢？

*   要修复我们程序中的资源泄漏，你可以添加显式的资源清理语句，添加更多的`try`-`catch`块，等等。然而，对于这个练习，我们希望您创建并使用两个小的 RAII 类：一个确保活动的数据库连接始终被断开，另一个释放为给定查询结果分配的内存。请注意，如果你向 RAII 类添加转换运算符，以隐式转换为其封装的句柄类型（和/或转换为布尔值），那么你可能甚至不需要对代码的其余部分做太多修改！

*   注意：使用我们为这个练习建议的方法，主程序仍然使用 C 接口，只是现在它会立即将所有资源句柄存储在 RAII 对象中。这当然是一个可行的选择，我们在实际应用中也使用过。然而，另一种方法是使用所谓的*装饰器*或*包装器*设计模式。然后，你开发一组 C++ 类，封装整个数据库及其查询功能。只有这些装饰器类才应直接调用 C 接口；程序的其余部分只需使用 C++ 装饰器类的成员。这些装饰器类的接口被设计成不可能发生内存泄漏；程序可以访问的所有资源都应始终由 RAII 对象管理。C 资源句柄本身通常对程序的其余部分不可访问。详细阐述这种替代方法会偏离本章（异常）的主题太远，但如果你需要将 C 接口集成到更大的 C++ 程序中，这是一个值得记住的方法。

脚注 1   2   3