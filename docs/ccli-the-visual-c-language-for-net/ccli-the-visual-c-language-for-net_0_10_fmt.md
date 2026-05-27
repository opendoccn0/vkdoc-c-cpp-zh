# 第10章 异常、属性和反射

在本章中，你将首先了解 C++/CLI 中标准 C++ 所不具备的异常处理方面。然后，你将学习属性，它为类型提供元数据，虽然它不是标准 C++ 的一部分，但如果你使用过以前版本的 Visual C++，可能会对它感到熟悉。

你将学习如何使用现有的 .NET Framework 属性，研究一些常见的属性，并了解如何定义和使用你自己的属性。最后，你将简要了解 .NET Framework 的反射功能，它提供了一种在运行时发现类型信息并使用该信息与类型动态交互的方法。

## 异常

标准 C++ 支持*异常*，但并未普遍使用。在 .NET Framework 编程中，异常无处不在，没有异常你几乎无法编写代码。本章假设你了解异常处理、抛出异常以及 `try/catch` 语句的基本概念。标准 C++ 的这些特性在 C++/CLI 代码中同样有效。

C++/CLI 与标准 C++ 中异常处理的一个关键区别在于，异常总是通过引用（通过句柄）抛出和捕获，而不是通过值。在标准 C++ 中，异常可以通过值抛出，这将导致调用异常对象的复制构造函数。在 C++/CLI 中，异常始终位于托管堆上，而不是堆栈上。

因此，在抛出 C++/CLI 异常时，必须使用句柄，如清单 10-1 所示。

**清单 10-1.** *抛出异常*

```cpp
try
{
    bool error;
    // 其他代码
    if (error)
    {
        throw gcnew Exception();
    }
}
catch( Exception^ exception)
{
    // 处理异常的代码
}
```

**异常层次结构**

所有 .NET 异常都继承自一个根类 `System::Exception`。表 10-1 显示了在 C++/CLI 代码中由运行时抛出的一些常见异常。

**表 10-1.** *一些常见的 .NET Framework 异常*

| 异常 | 条件 |
| :--- | :--- |
| `System::AccessViolationException` | 当尝试读取或写入受保护的内存时抛出。 |
| `System::ArgumentException` | 当方法的参数无效时抛出。 |
| `System::ArithmeticException` | 当算术表达式或数值转换操作中发生错误时抛出。这是 `DivideByZeroException`、`NotFiniteNumberException` 和 `OverflowException` 的基类。 |
| `System::DivideByZeroException` | 当发生除零操作时抛出。 |
| `System::IndexOutOfRangeException` | 当数组访问越界时抛出。 |
| `System::InvalidCastException` | 当强制转换失败时抛出。 |
| `System::NullReferenceException` | 当取消引用空句柄或使用空句柄访问不存在的对象时抛出。 |
| `System::OutOfMemoryException` | 当内存分配失败（`gcnew` 失败）时抛出。 |
| `System::TypeInitializationException` | 当静态构造函数中发生异常但未被捕获时抛出。 |

## 异常中包含什么？

.NET Framework 异常包含有助于了解触发异常的原因以及如何解决问题的有用信息。例如，异常源以字符串形式存储在 `Source` 属性中；调用堆栈的文本表示形式包含在 `StackTrace` 属性中；还有一个 `Message` 属性，其中包含适合向用户显示的消息。其用法如清单 10-2 所示。

**清单 10-2.** *使用异常类的属性*

```cpp
// exception_properties.cpp
using namespace System;

int main()
{
    try
    {
        bool error = true;
        // 其他代码
        if (error)
        {
            throw gcnew Exception("XYZ");
        }
    }
    catch( Exception^ exception)
    {
        Console::WriteLine("异常源属性 {0}", exception->Source);
        Console::WriteLine("异常堆栈跟踪属性 {0}", exception->StackTrace);
        Console::WriteLine("异常消息属性 {0}", exception->Message);
    }
}
```

清单 10-2 的输出如下：

```
异常源属性 exception_properties
异常堆栈跟踪属性 at main()
异常消息属性 XYZ
```

当控制台应用程序中发生未处理的异常时，`Message` 和 `StackTrace` 数据会打印到标准错误流，如下所示：

```
Unhandled Exception: System.Exception: XYZ
at main()
```

`Exception` 类还有一个名为 `InnerException` 的属性，它可能引用导致当前异常的异常。通过这种方式，一系列级联的异常可以相互嵌套。如果异常发生在底层代码深处，但在问题与知道如何处理此类情况的代码之间存在多个库层，这将非常有用。作为中间库之一的设计者，您可以选择将该底层异常包装为内部异常，并抛出一个对您的客户端更易于理解的更高级别异常。通过传递内部异常，错误处理代码可以利用内部异常信息，更恰当地响应错误的真正原因。

## 创建异常类

您通常希望创建特定于特定错误条件的自定义异常类；但是，应避免这样做，如果可能，请使用标准的 `Exception` 类之一。

编写自己的异常类可以让您针对该错误进行过滤并编写特定的异常处理程序。为此，您可以从 `System::Exception` 派生。通常，您会重写 `Exception` 基类中的 `Message` 属性，以提供更相关的错误消息（参见清单 10-3）。

**清单 10-3.** *创建自定义异常*

```cpp
// exceptions_custom.cpp
using namespace System;

ref class MyException : Exception
{
public:
    virtual property String^ Message
    {
        String^ get() override
        {
            return "您必须提供命令行参数。";
        }
    }
};

int main(array<String^>^ args)
{
    try
    {
        if (args->Length < 1)
        {
            throw gcnew MyException();
        }
        throw gcnew Exception();
    }
    // 第一个 catch 块是您要查找的特定异常。
    catch (MyException^ e)
    {
        Console::WriteLine("发生 MyException！" + e->Message);
    }
    // 您也可以使用多个 try 块捕获其他异常，尽管这样更好。
    catch (Exception^ exception)
    {
        Console::WriteLine("未知异常！");
    }
}
```

清单 10-3 的输出（无命令行参数）如下所示：

```
发生 MyException！您必须提供命令行参数。
```

## 使用 Finally 块

C++/CLI 识别 `finally` 上下文关键字，这是其他支持异常处理的语言（如 Java 和 C#）的一个特性。`finally` 关键字位于一个称为 *finally 块* 的代码块之前。Finally 块出现在 `catch` 块之后，并且无论是否捕获到异常都会执行。

使用 finally 块（参见清单 10-4）来放置那些你不想在 `try` 块和 `catch` 块中重复的任何清理代码。其语法与其他语言类似。

**清单 10-4.** *使用 Finally 块*

```cpp
try
{
    // ...
}
catch( Exception^ )
{
}
finally
{
    Console::WriteLine("finally 块！");
}
```

在存在多个 finally 块的情况下，它们会“由内向外”执行，如清单 10-5 所示。

**清单 10-5.** *使用多个 Finally 块*

```cpp
// multiple_finally_blocks.cpp
using namespace System;

int main()
{
    try
    {
        Console::WriteLine("外部 try");
        try
        {
            Console::WriteLine("内部 try");
            throw gcnew Exception("XYZ");
        }
        catch( Exception^ exception)
        {
            Console::WriteLine("内部 catch");
        }
        finally
        {
            Console::WriteLine("内部 finally");
        }
    }
    catch(Exception^ exception)
    {
        Console::WriteLine("外部 catch");
    }
    finally
    {
        Console::WriteLine("外部 finally");
    }
}
```

以下是清单 10-5 的输出：

```
外部 try
内部 try
内部 catch
内部 finally
外部 finally
```

第一个执行的 finally 块是与最后一个执行的 `try` 块配对的。finally 块与 `try` 块是独立的作用域，因此，例如，在 `try` 块中声明的任何变量在 finally 块中不可用。此外，如果你创建了任何栈对象，它们的析构函数将在 `try` 块结束时、finally 块执行之前被调用。

不要试图使用跳转语句（例如 `continue`、`break` 或 `goto`）进入或跳出 `finally` 块；这是不允许的。此外，你不能在 `finally` 块内部使用 `return` 语句。如果允许，这些结构会破坏栈和返回值语义。

## 处理构造函数中的异常

在任何语言中，一个棘手的问题是如何处理未能正确构造的对象。当构造函数中抛出异常时，结果是一个部分构造的对象。

这并非一个纯粹的理论问题；在构造函数中抛出异常几乎总是可能的。例如，在任何内存分配期间都可能抛出 `OutOfMemoryException`。终结器将在这些部分构造的对象上运行。在 C++ 中，析构函数不会在部分构造的对象上运行。终结器由运行时调用，以便在运行时回收内存之前进行清理。像往常一样，终结器的执行是非确定性的，因此它不一定会立即发生，但最终会发生。这是编写终结器时要小心谨慎的另一个原因，不要假设任何对象是有效的。在清单 10-6 中，在 A 的构造函数中构造 A 的成员时抛出了一个异常。终结器被调用来进行清理；析构函数不会被调用。

### 清单 10-6. 在构造函数中抛出异常

```cpp
// exceptions_ctor.cpp

using namespace System;

// 成员的类型
ref class Class1
{
public:
    Class1()
    {
        // 假设这里发生了一个致命问题。
        throw gcnew Exception();
    }
};

ref class A
{
    Class1^ c1;
    Class1^ c2;
public:
    A()
    {
        // c1 有问题；它抛出了一个异常。
        c1 = gcnew Class1();
        // c2 永远不会被创建。
        c2 = gcnew Class1();
    }

    void F() { Console::WriteLine("测试 F"); }

    ~A() // 永远不会被调用，即使 A 是使用栈语义创建的
    {
        Console::WriteLine("A::~A()");
    }

    !A() // 为部分构造的对象调用
    {
        Console::WriteLine("A::!A()");
        // 不要在此处尝试使用 C2 而不先检查它是否为空。
    }
};

int main()
{
    A a;
    a.F(); // 永远不会到达
}
```

这个例子展示了在没有除 Object 之外的基类的简单类情况下会发生什么。在某些基类已经初始化的情况下，任何基类的终结器也会执行。

## 抛出非异常类型

C++/CLI 允许你抛出不在异常类层次结构中的对象。如果你在 C# 或 Visual Basic .NET 中做过大量编程，这可能会让你有些惊讶，因为在那些语言中，你只能抛出直接或间接派生自 `System::Exception` 的异常对象。在 C++/CLI 中，你没有这种限制。但是，如果你从 C# 或 VB .NET 代码调用 C++/CLI 代码，并且抛出了一个不常见类型的异常对象，那么从 C# 或 VB .NET 代码的角度来看，它将被包装在一个异常中。

基本思想很简单，如清单 10-7 所示。

### 清单 10-7. 抛出一个非异常对象

```cpp
// throw_string.cpp

using namespace System;

public ref class R
{
public:
    static void TrySomething()
    {
        throw gcnew String("抛出字符串的错误！");
    }
};

int main()
{
    try
    {
        R::TrySomething();
    }
    catch(String^ s)
    {
        Console::WriteLine(s);
    }
}
```

当你从另一种语言运行此 C++/CLI 代码时，微妙之处就出现了。如果清单 10-7 中的代码被编译成 DLL 程序集并在 C# 中引用，并且你调用了 `R::TrySomething` 方法，则会创建一个 `RuntimeWrappedException` 对象。

请注意，跨语言工作最好在 Visual Studio IDE 中完成，这样你可以确保所有正确的引用、程序集签名和清单都正确完成。在同一解决方案中创建两个项目（参见清单 10-8）。将 C# 项目设置为启动项目，并将 C++/CLI 项目配置为 DLL。从 C# 项目引用 C++/CLI 项目，然后生成。

### 清单 10-8. 包装一个非异常对象

```csharp
// runtimewrappedexception.cs

using System;
using System.Collections.Generic;
using System.Text;
using System.Runtime.CompilerServices;

class Program
{
    static void Main(string[] args)
    {
        try
        {
            R.TrySomething();
        }
        catch (RuntimeWrappedException e)
        {
            String s = (String)e.WrappedException;
            Console.WriteLine(e.Message);
            Console.WriteLine(s);
        }
    }
}
```

清单 10-8 的输出如下：
```
一个不从 System.Exception 派生的对象已被包装在 RuntimeWrappedException 中。
抛出字符串的错误！
```

我不建议抛出非异常对象。抛出所有派生自同一异常层次结构根的异常对象有一个优点，即采用 `Exception` 类的 catch 过滤器将捕获所有异常。如果你抛出的对象不符合此方案，它们将穿过这些过滤器。有时可能需要这种行为，但大多数情况下，你是在引入你的非标准异常被错误地遗漏的可能性，这会产生不良后果。（矛盾之处在于，非 Exception 异常是对所有异常都派生自 Exception 这一规则的例外。

你可以看到这可能会造成多大的混乱。）

## 不支持的功能

异常规范是 C++ 的一项功能，允许程序员声明特定函数可能抛出的异常。其目的是提醒函数的使用者，他们应准备好处理这些异常。Visual C++ 中不支持异常规范，即使在原生代码中也是如此，并且 C++/CLI 也不支持此功能。总的来说，此功能不切实际，因为通常无法列出给定代码块可能生成的完整异常集，尤其是从任何没有异常规范的被调用函数传播而来的异常。此外，一些常见异常，例如 `OutOfMemoryException`，几乎可以在任何地方生成。这些异常是否应包含在所有异常规范中？另一个问题是性能，因为此功能增加了本已繁重的异常处理运行时开销。基于所有这些原因，CLI 的设计者选择不实现此功能。

## 异常处理最佳实践

异常处理存在争议。似乎异常处理的各个方面都值得商榷。无论你的立场如何，有一件事是确定的：如果你的框架使用异常，那么你也必须使用异常。对于 CLI 类型，没有*不*使用异常处理的选项。但是，你必须明智且有节制地使用它。异常不应在正常流程控制中使用，因为抛出和捕获异常时会产生显著的性能损失。异常应仅用于真正的异常情况，即正常、正确的程序运行中不应出现的错误。

以下是处理异常的一些最佳实践：

**避免异常类型的不必要扩散。** 如果存在合适的 .NET Framework 标准异常，则应使用它。例如，如果你要报告传递给函数的参数无效，则应抛出 `ArgumentException`，而不是你自己创建的异常。当需要针对该异常进行筛选并做出唯一响应时，定义自己的异常是合适的。

**抛出和捕获特定的异常，而不是层次结构根部的 `System::Exception` 类。** 此外，`catch` 块应排序，以便你先捕获最具体的异常，然后是更一般的异常。如果你同时做到这两点，就可以编写知道如何处理特定异常的代码，并确保在发生这些特定错误时调用它。

**只捕获那些你能合理处理的异常。** 任何你的代码在应用程序的特定层级不知道如何处理的异常，都应允许其向上传播，而不是从异常中“恢复”并尝试在无法完全恢复时继续执行。这种不良做法被称为*吞没错误*。通常，让应用程序因未处理的异常而崩溃，比在未知状态下继续运行要好。

**将清理代码放在 `finally` 块中，而不是 `catch` 块中。** `catch` 块用于处理错误并从错误中恢复，而不是用于清理。

**在 `catch` 块中重新抛出异常时，使用不带异常对象的 `throw` 语句。** 运行时将其正确解释为继续传播同一个异常，而不是启动一个新异常。这样，完整的调用堆栈就会保留在异常的 `StackTrace` 属性中。

关于异常处理的最佳实践还有很多可以讨论，并且由于异常处理是许多语言的共同特性，一种语言的指导原则通常适用于所有语言。我在这里只是浅尝辄止。有许多资源可以帮助你正确使用异常。例如，请参阅 Krzysztof Cwalina 和 Brad Abrams 所著的 *Framework Design Guidelines: Conventions, Idioms, and Patterns for Reusable .NET Libraries*（Addison-Wesley，2005 年）。

## 来自原生代码的异常和错误

# 处理原生代码与托管代码中的错误和异常

在处理包含原生代码和托管代码的应用程序时，你将处理许多不同类型的错误代码和异常。除了 C++/CLI 异常之外，你还会遇到 C++ 异常、COM 和 Win32 错误代码，以及可能的结构化异常（这是 Microsoft 对 C 语言的特定扩展）。你还必须处理你正在使用的库中的所有错误代码和异常。来自原生代码的异常被包装在托管异常中。此外，来自 COM 的错误代码（`HRESULT`）在传播到托管代码时也会被包装在异常中。虽然我无法在本入门文本中深入探讨处理这些不同情况的所有细节，但你将在第 12 章中学习一些基础知识。

## 属性

从字面上看，元数据意为“关于数据的数据”。属性表示其所应用的程序元素的元数据。属性可以应用于许多程序元素，包括程序集、类、构造函数、委托、枚举类型、事件、字段、接口、方法、可移植可执行文件模块、参数、属性、返回值、结构，甚至其他属性。

在此讨论的上下文中，元数据意味着并非直接属于其所应用对象的数据。从这个意义上说，属性允许将信息与程序实体关联起来，而不会影响实体的内部结构。例如，命名类型作者的属性实际上并不是类型内部结构的一部分。程序元素的属性可以在运行时查询，因此程序可以利用元数据来操作对象。

应用了属性的程序元素被称为*属性目标*。

### 属性如何工作

属性是在 .NET Framework BCL 或其他库中定义的类。你也可以通过创建派生自另一个属性的类来定义自己的属性。属性类包含要与程序元素关联的数据。然后，使用涉及方括号的语法（称为*属性规范*）将属性应用于程序元素，如下所示：

```
[ SomeAttribute( 参数 ) ]
```

如果属性不带任何参数，则可以完全省略括号。

属性在代码中的放置位置通常决定了属性所应用的目标。当应用于带有修饰符的实体时，它位于所有修饰符之前。

```
[ MethodAttribute( 参数 ) ]

public static int SomeMethod([ParameterAttribute] param1);
```

多个属性可以在单对方括号中指定，也可以出现在连续的方括号中。

```
[ FirstAttribute( 参数 ), SecondAttribute( 参数 ) ]
```

或

```
[ FirstAttribute( 参数 ) ] [ SecondAttribute( 参数 ) ]
```

属性语法还支持明确声明属性旨在应用于哪种类型的程序元素；这在目标可能不明确的情况下很有用，例如，当应用于返回值时。

```
[ returnvalue: ReturnValueAttribute( 参数 ) ]

ReturnType^ GetValue();
```

如果未指定，前面的属性将应用于方法，而不是返回值。

### `Attribute` 类

所有属性都直接或间接继承自 `System::Attribute` 类。按照惯例，属性类以 `Attribute` 作为后缀。在属性规范中引用属性名称时，可以省略 `Attribute` 后缀。

### 特性参数

特性构造函数可以接受参数。当特性应用于程序元素时，这些参数会被传递给特性的类构造函数。传递构造函数参数有两种方式：一种是常规的按参数顺序传递，另一种是指定参数名称并使用赋值运算符来设置值。这两种方法如下所示：

```
[ SomeAttribute( "AttributeValue1", 200) ] // 位置参数

[ SomeAttribute( Value = "AttributeValue1", IntegralValue = 200) ] // 命名参数
```

由于特性参数的计算发生在启动期间，此时 CLI 编程环境尚未完全初始化，因此语言设计对可用作特性参数类型的类型施加了限制。特性参数类型仅限于原始类型、字符串句柄、对象句柄、`Type` 类的句柄、可公开访问的枚举类（如果嵌套，则嵌套在可公开访问的类型中），以及这些类型的一维托管数组。设置这些限制是为了确保运行时在需要时能够访问这些类型，并且不依赖于其他外部程序集。

### 一些有用的特性

.NET 框架包含许多特性。让我们来看其中的几个。

#### `Obsolete` 特性

`Obsolete` 特性是最简单的特性之一。尝试编译清单 10-9 中的代码。

**清单 10-9.** *使用 `Obsolete` 特性*

```
// obsolete.cpp

using namespace System;

ref class C
{
public:
    void Method2() {}

    [Obsolete("此方法已过时；请改用 Method2。")]
    void Method1() {}
};

int main()
{
    C^ c = gcnew C();
    c->Method1();
    c->Method2();
}
```

如果编译此代码，您应该会得到类似于以下的输出：`obsolete.cpp(16) : warning C4947: 'C::Method1' : 标记为已过时 消息: '此方法已过时；请改用 Method2。'`

如您所见，特性可用于向使用某个类或方法的任何人发送消息。

#### `Out` 特性

`Out` 特性在与其它 .NET 语言（尤其是 C#）进行互操作时非常有用。它允许您指定一个参数仅为输出参数，对 C# 用户而言，这意味着其输入值不会被使用（因此可以未初始化）。使用 `OutAttribute` 时，必须将跟踪引用作为参数（参见清单 10-10）。使用 `/clr:pure` 或 `/clr:safe` 进行编译可以更轻松地与其他 .NET 语言进行互操作，您将在第 12 章中看到这一点。

**清单 10-10.** *使用 `Out` 特性*

```
// outattribute.cpp
// 编译方式：/clr:safe 或 /clr:pure
using namespace System;
using namespace System::Runtime::InteropServices;

namespace OutAttrClass
{
    public ref class C1
    {
    public:
        void Func([Out] String^% text)
        {
            text = "testing";
        }
    };
}
```

```
// consume_outattr.cs
// 编译方式：csc /r:outattribute.dll consume_outattr.cs
using System;
using OutAttrClass;

public class C
{
    public static void Main()
    {
        C1 c1 = new C1();
        String str = "old value";
        c1.Func(out str);
        Console.WriteLine(str);
    }
};
```

清单 10-10 的输出如下：

```
testing
```

#### 序列化特性

某些 .NET 框架功能严重依赖特性。例如，将类型序列化为 XML 主要通过将特定特性应用于类和字段来支持。应用于某个类型的 `Serializable` 特性，使该类型能够被序列化为 XML 流。

然后，它可以通过读取 XML 流并重构类来存储和稍后重新创建。`NonSerialized` 特性在可序列化类内部使用，用于标识不参与序列化的字段。这两个特性都在清单 10-11 中使用。

**清单 10-11.** *使用序列化特性*

```
// serialization.cpp
#using "System.Xml.dll"

using namespace System;
using namespace System::IO;
using namespace System::Xml::Serialization;

// 要参与序列化，类型必须是公共的。
[Serializable]
public enum class SunEnum { FullSun, PartShade, Shade };

[Serializable]
public enum class WaterEnum { Moist, Medium, Dry };

[Serializable]
public ref class Plant
{
    // 用于确定实例 ID 的内部计数器
    static int counter;

    // 实例 ID 用于跟踪植物对象。当对象被反序列化时，ID 会不同，因此无需序列化。
    // 我们使用 NonSerialized 特性来指示这一点。
    [NonSerialized]
    int InstanceID;

public:
    property String^ Genus;
    property String^ Species;
    property String^ Cultivar;
    property String^ CommonName;
    property SunEnum Sun;
    property WaterEnum Water;
    property int Zone;

    Plant() {}

    Plant(String^ genus, String^ species, String^ commonName, String^ cultivar, SunEnum sun, WaterEnum water, int zone)
    {
        Genus = genus; Species = species; Cultivar = cultivar;
        Sun = sun; Water = water; Zone = zone;
        InstanceID = counter++;
    }

    static Plant() { counter = 0; }
};
```

void CreateAndSerialize(String^ genus, String^ species, String^ commonName, String^ cultivar, SunEnum sun, WaterEnum water, int zone)

{

Plant^ p = gcnew Plant(genus, species, commonName, cultivar, sun, water, zone);

**275**

// XmlSerializer 将 Type 对象作为参数。

XmlSerializer^ serializer = gcnew XmlSerializer(Plant::typeid);

// 创建一个 StreamWriter 对象以写入文件。

StreamWriter^ sw = gcnew StreamWriter("plants.xml");

// Serialize 方法会生成 XML。

serializer->Serialize(sw, p);

sw->Close();

}

Plant^ Deserialize()

{

Plant^ p;

XmlSerializer^ serializer = gcnew XmlSerializer(Plant::typeid);

// 要读取文件，请使用 FileStream 对象。

FileStream^ fs = gcnew FileStream("plants.xml", FileMode::Open);

// 反序列化并转换为对象类型。

p = safe_cast<Plant^>( serializer->Deserialize(fs) ); return p;

}

int main()

{

CreateAndSerialize("Ampelopsis", "brevipedunculata",

"Porcelain Berry", nullptr, SunEnum::PartShade, WaterEnum::Medium, 4);

Deserialize();

}

以下是清单 10-11 生成的 plants.xml 文件：

<?xml version="1.0" encoding="utf-8"?>

<Plant >

<Zone>4</Zone>

<Water>Medium</Water>

<Sun>PartShade</Sun>

<Species>brevipedunculata</Species>

<Genus>Ampelopsis</Genus>

</Plant>

此示例演示了一个简单类的序列化和反序列化。这些特性非常简单，由于它们不带参数，括号可以省略。只有特性的存在与否才起作用；这些最简单的特性没有“内部结构”。

**276**

## 程序集和模块特性

特性可以应用于程序集或模块级别。在 Visual C++ 开发环境的默认 CLR 项目中，你会看到这种用法。请查看 Visual Studio 生成的默认文件 `AssemblyInfo.cpp`，如清单 10-12 所示。`AssemblyInfo.cpp` 的主要目的是包含程序集级别的特性。

清单 10-12. `AssemblyInfo.cpp`

```cpp
#include "stdafx.h"

using namespace System;

using namespace System::Reflection;

using namespace System::Runtime::CompilerServices;

using namespace System::Runtime::InteropServices;

using namespace System::Security::Permissions;

//

// 有关程序集的常规信息通过以下一组特性进行控制。
// 更改这些特性值可修改与程序集关联的信息。
//

[assembly:AssemblyTitleAttribute("green_dragon")];

[assembly:AssemblyDescriptionAttribute("Green Dragon")];

[assembly:AssemblyConfigurationAttribute("")];

[assembly:AssemblyCompanyAttribute("Creative Anarchy, Ltd.")];

[assembly:AssemblyProductAttribute("Wizard's Quest")];

[assembly:AssemblyCopyrightAttribute("Copyright (c) 2006")];

[assembly:AssemblyTrademarkAttribute(
"Green Dragon 是 Creative Anarchy, Ltd. 的商标。")];

[assembly:AssemblyCultureAttribute("")];

//
// 程序集的版本信息由以下四个值组成：
//
// 主版本号
// 次版本号
// 内部版本号
// 修订号
//
// 您可以指定所有值，也可以使用 '*' 来默认修订号和内部版本号，
// 如下所示：
[assembly:AssemblyVersionAttribute("1.0.*")];

// 此程序集是否向 COM 公开？
[assembly:ComVisible(false)];

**277**

// 指示程序元素是否符合公共语言规范 (CLS)。
[assembly:CLSCompliantAttribute(true)];

// 控制安全设置。
[assembly:SecurityPermission(SecurityAction::RequestMinimum, UnmanagedCode = true)];
```

此文件中的特性以 `assembly:` 标记，这意味着特性目标是程序集。如您所见，您可以指定各种程序集元数据，例如其版本、关联产品、拥有程序集的公司等。要将特性应用于 .NET 模块，请使用 `module:` 语法，如下所示：

```cpp
[module:ComVisible(false)];
```

## 创建您自己的特性

要创建自定义特性，您需要创建一个派生自 `System::Attribute` 的类。请考虑清单 10-13 中的示例。

清单 10-13. 创建自定义特性

```cpp
// custom_attribute.cpp

using namespace System;

// 此特性应用于自定义特性，并指示该特性的目标等。在此例中，我们接受默认值。

[AttributeUsageAttribute(AttributeTargets::All)]

public ref class OwnerAttribute : Attribute

{

public:

property String^ DevOwner;

property String^ TestOwner;

property String^ PMOwner;

property String^ DocOwner;

property DateTime^ CreationDate;

OwnerAttribute()

{ }

OwnerAttribute(String^ _DevOwner, String^ _TestOwner,

String^ _PMOwner, String^ _DocOwner)

{

DevOwner = _DevOwner;

TestOwner = _TestOwner;

PMOwner = _PMOwner;

DocOwner = _DocOwner;

}

};

**278**

// 参数顺序

[ Owner("John Smith", "Jane Doe", "Hubert Eliason", "Edgar Odell")]

ref class C1

{

// 等等。

};

// 使用命名参数

[ Owner(DevOwner="John Smith") ]

ref class C2

{

// 等等。

};
```

现在考虑清单 10-14 中的代码，我们将字段设为公共属性，并消除了带参数的构造函数。由于构造函数现已不存在，我们必须使用命名参数方法来设置一个或多个值。

清单 10-14. 使用属性初始化特性

```cpp
// custom_attribute2.cpp

using namespace System;

// 使用 AttributeUsageAttribute 指定此特性可以应用于哪些目标。

[AttributeUsageAttribute(AttributeTargets::Assembly | AttributeTargets::Class)]

public ref class OwnerAttribute : Attribute

{

public:

// 公共属性可用作命名参数。

property String^ DevOwner;

property String^ TestOwner;

OwnerAttribute() { }

};

// 使用命名参数

[ Owner(DevOwner="John Smith") ]

ref class C2

{

// 等等。

};
```

**279**

或者，您可以同时拥有构造函数和公共属性，从而允许两种方法。

命名参数不必是属性；公共字段同样适用。`AttributeUsageAttribute` 是您在创建自己的特性类型时使用的特性。

# 反射与应用程序域

此特性用于指定您的特性可以应用于哪些目标（`AttributeTargets` 属性）、是否可以将特性的多个副本应用于单个目标（布尔型 `AllowMultiple` 属性），以及该特性是否由应用了该特性的类的派生类继承（布尔型 `Inherited` 属性）。

要对属性进行更复杂的编程，你需要在运行时访问它们。为此，你将使用 `Attribute` 类的静态 `GetCustomAttribute` 方法，如清单 10-15 所示。`GetCustomAttribute` 有许多重载，用于获取各种目标类型上的属性。清单 10-15 中的特定重载接受两个 `Type` 对象作为参数：目标类的类型和你想要的属性类型。

清单 10-15. `GetCustomAttribute` 的一个重载

```cpp
int main()
{
    Attribute^ attribute = Attribute::GetCustomAttribute(C1::typeid, OwnerAttribute::typeid);
    if (attribute != nullptr)
    {
        Console::WriteLine("{0}", attribute);
    }
}
```

`Type` 类表示一个 CLI 类型，可用于获取关于该类型的各种信息。你将在下一节中了解更多相关内容。

## 反射

既然你已经为类型定义了所有这些元数据，你将希望以编程方式访问它。

获取对象上的属性是使用*反射*的一个例子，反射是 .NET Framework 的一个特性，它让人联想到经典 C++ 中的运行时类型信息 (RTTI) 特性。反射使你能够在运行时查询对象的属性，以及与类型关联的其他元数据，例如类型名称、继承关系、属性、方法和事件。

你不仅可以查询信息，还可以创建新类型、实例化对象，并在动态加载的程序集上调用这些对象的方法，即使类型或方法名称仅通过反射得知。反射不适用于混合模式（使用 `/clr` 编译）的可执行文件；你必须使用 `/clr:pure` 或 `/clr:safe` 编译，才能在程序集上使用反射。这是因为反射只知道如何加载 MSIL；它无法识别混合模式下存在的非 MSIL 代码。

我们在第 9 章中使用的 `Assembly::LoadFrom` 方法是开始使用反射的好方法。一旦加载了程序集，我们可以使用程序集类上的 `GetTypes` 方法将程序集中的类型作为 `Type` 对象的集合获取，如清单 10-16 所示。

清单 10-16. 加载程序集并反射类型

```cpp
Assembly^ assembly = Assembly::LoadFrom("myassembly.dll");
array<Type^>^ types = assembly->GetTypes();
for each (Type^ t in types)
{
    Console::WriteLine(t->ToString());
}
```

`Type` 对象是获取关于类型的所有信息的入口，包括方法、方法参数、属性、构造函数等等。在本书中，你已经看到了多种获取 `Type` 对象的方法。如果类型在编译时可访问，你可以通过在托管类型上指定 `::typeid` 来获取类型对象。`::typeid` 是编译器定义的获取 `Type` 对象的方式。

```cpp
Type^ t = String::typeid; // 获取静态类型。
```

对于仅从对象已知的类型，你可以使用从 `Object` 继承的 `GetType` 方法，因此它可用于所有托管类型。`GetType` 和 `typeid` 之间的区别在于，`GetType` 返回动态类型，而 `typeid` 计算为静态类型。当派生类对象由基类指针表示时，动态类型可能与静态类型不同。在这种情况下，动态类型是对象的真实类型（例如，`Derived`），但静态类型是 `Base`。

```cpp
Type^ t = obj->GetType(); // 获取动态类型。
```

你还可以使用 `Type` 类的静态方法，通过类名的文本来创建 `Type` 对象。

```cpp
Type^ t = Type::GetType("System::DateTime");
```

`Type` 类具有诸如 `GetAttributes`、`GetMembers` 和 `GetMethods` 之类的方法来了解类型，并且一旦知道了成员名称和参数信息，你就可以使用 `InvokeMember` 方法调用方法（参见清单 10-17）。如果你需要一个实例，则使用 `Activator::CreateInstance` 方法（参见清单 10-18）。

清单 10-17. 使用 `Type` 方法进行反射

```cpp
// reflection_general.cpp
using namespace System;
using namespace System::Reflection;

// 要反射的类
ref class Reflector
{
public:
    // 加载程序集，并打印出程序集中类型的方法，
    // 在指定类型上调用指定方法。
    void LoadAndReflect(String^ assemblyFileName)
    {
        Assembly^ assembly = Assembly::LoadFrom(assemblyFileName);
        array<Type^>^ types = assembly->GetTypes();
        for each (Type^ t in types)
        {
            Console::WriteLine(t->ToString());
            // 获取方法并遍历它们。
            array<MethodInfo^>^ methods = t->GetMethods();
            for each (MethodInfo^ method in methods)
            {
                Console::Write(" {0} {1}(", method->ReturnType->ToString(), method->Name);
                // 获取参数并遍历它们。
                array<ParameterInfo^>^ params = method->GetParameters();
                // 我们在这里不使用 for each，因为我们需要使用索引
                // 来确定是否需要逗号。
                for (int i = 0; i < params->Length; i++)
                {
                    ParameterInfo^ param = params[i];
                    Console::Write("{0} {1}", param->ParameterType->ToString(), param->Name);
                    if (i < params->Length - 1)
                        Console::Write(", ");
                }
                Console::WriteLine(")");
            }
        }
    }
};

int main(array<String^>^ args)
{
    Reflector^ r = gcnew Reflector();
    // 传递程序集文件名并对其进行反射。
    for each (String^ s in args)
    {
        Console::WriteLine("Reflection on {0}", s);
        r->LoadAndReflect(s);
    }
}
```

当使用 `/clr:safe` 编译 `reflection_general.cpp` 时，清单 10-17 的输出如下：

```
C:\code\reflection>reflection_general reflection_general.exe
Reflection on reflection_general.exe
Reflector
System.Void LoadAndReflect(System.String assemblyFileName)
System.Type GetType()
System.String ToString()
System.Boolean Equals(System.Object obj)
System.Int32 GetHashCode()
```

反射对于编写能够提供程序集内信息的工具当然很有用。它对于后期绑定也很有用，用于处理在编译时一无所知的类型，这些类型可能是从网站下载或上传到网站的。清单 10-18 提供了一个示例。

清单 10-18. 反射后期绑定

```cpp
// reflection2.cpp
using namespace System;
using namespace System::Reflection;

// 要反射的类
ref class Reflector
{
public:
    void TestDynamicCall(String^ greeting)
    {
        Console::Beep();
        Console::WriteLine(greeting);
        Console::WriteLine("Dynamic Call succeeded!");
    }

    // 加载程序集并在指定类型上调用指定方法。
    void LoadAndReflect(String^ assemblyFileName, String^ typeName, String^ methodName, array<Object^>^ parameterList)
    {
        // 加载程序集。
        Assembly^ assembly = Assembly::LoadFrom(assemblyFileName);
        // 获取类型。
        Type^ t= assembly->GetType(typeName);
        // 获取感兴趣的方法。
        MethodInfo^ method = t->GetMethod(methodName);
        // 创建对象的实例。
        Object^ obj = Activator::CreateInstance(t);
        // 调用方法。
        method->Invoke(obj, parameterList);
    }
};

int main()
{
    Reflector r ;
    // 传递程序集文件名、类名和方法名，以及参数列表。
    array<Object^>^ params = gcnew array<Object^> { "Hello!" };
    r.LoadAndReflect("reflection2.exe", "Reflector", "TestDynamicCall", params);
}
```

清单 10-18 的输出如下所示：

```
Hello!
Dynamic Call succeeded!
```

## 应用程序域

在任何程序中，所有对象和其他变量在概念上都存在于单个应用程序中，但在经典 C++ 中，没有可供程序代码访问的命名实体来表示这一点。

应用程序域，也称为`应用域`，代表了这种抽象，并且是 CLI 代码中的命名实体。在托管世界中，一个应用程序中可以拥有多个应用程序域。这就像在同一个程序或进程中运行多个应用程序一样。所有托管应用程序都从执行单个默认应用程序域开始。你可以创建额外的应用程序域并在其中运行代码。这些代码将在同一进程中运行，但就像是一个完全独立的程序。如果你正在调用一些来源不明且担心会崩溃的代码，这会非常方便。除非是进程启动时的初始应用程序域，否则如果某些原因导致某个应用程序域崩溃，它只会使该应用程序域崩溃，而不会影响整个进程。因此，应用程序域提供了一定程度的隔离和容错能力。数据库和运行用户代码的 Web 服务器正是出于这个原因而使用此技术。

在前一节的示例中，你可以加载一个程序集，并让它在一个新的应用程序域中启动，而不是在默认的应用程序域中。你可以将许多程序集加载到这些应用程序域中。你可以“运行一个程序集”并执行其 `main` 方法。要完成所有这些操作，你需要使用 `AppDomain` 类。你可以通过调用静态的 `CreateDomain` 方法来创建一个 `AppDomain` 对象。

```cpp
AppDomain^ newAppDomain = AppDomain::CreateDomain("My New App Domain");
```

然后，你可以执行 `Load` 方法将一个程序集加载到该应用程序域中。

```cpp
Assembly^ assembly = newAppDomain->Load("myassembly.dll");
```

加载程序集并不会执行其中的任何内容，但你可以随后使用反射来获取程序集的信息，或者使用 `Assembly` 类的方法来创建对象，并使用反射来调用方法。`AppDomain` 对象本身有许多 `CreateInstance` 方法的重载，可用于创建对象。如果你只想在自己的程序中，于其自身的应用程序域内运行一个程序，可以调用 `ExecuteAssembly` 方法。

```cpp
appDomain->ExecuteAssembly("reflector2.exe");
```

应用程序域功能强大且开销较低，远低于创建新进程的替代方案。

## 总结

你首先了解了如何在 C++/CLI 中进行异常处理，以及 .NET Framework 的异常。然后你使用了 `finally` 块，创建了自己的异常类，并研究了在构造函数中抛出异常时会发生什么。你学习了如何使用不基于 `Exception` 类的异常，并回顾了异常处理的最佳实践。

接着，你了解了将特性应用于各种目标的语法，研究了 `Attribute` 类，并学习了一些有用的 CLI 特性，包括 `Out` 参数特性、`Obsolete` 特性、序列化特性等。你还看到了如何定义自己的特性。

最后，你研究了反射——这个 .NET Framework 特性允许你在运行时查询类型信息——并简要了解了应用程序域。

在下一章中，你将学习参数化函数和类型。