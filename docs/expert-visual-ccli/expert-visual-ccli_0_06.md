# 第 6 章 特殊成员函数与

资源管理

**本**章讨论了如何实现不同类型的托管类型以及类型之间的关系。在本章中，我将重点介绍为自定义托管类型实现特殊成员函数。与 C++ 类型系统类似，这些特殊成员函数用于将类型的行为集成到语言和运行时结构中。例如，构造函数和析构函数允许你将类型集成到对象创建和销毁的基础设施中。

C++/CLI 允许你使用与原生类定义非常相似的语法来实现托管类型的构造函数和析构函数。

然而，在本章中，你还会了解到托管类型与原生类型在构造函数和析构函数上的重要区别。了解这些区别对于正确实现托管类型的特殊成员函数是必要的。

有一些典型的 C++ 特性基于特殊成员函数，例如复制构造函数和赋值运算符。C++/CLI 也将其中的大部分特性应用于托管类型。然而，这些特殊成员函数并不具备语言互操作性。因此，你不应在公共类型中定义它们。尽管如此，其中许多特性可以作为强大的实现辅助工具。

**对象构造**

与 C++ 类的构造函数类似，托管类型的构造函数可以包含成员初始化列表和一个函数体。以下代码展示了这两种选项：

ref class FileDumper

{

FileStream^ fs;

StreamReader^ sr;

public:

FileDumper(String^ filename)

: fs(gcnew FileStream(filename, FileMode::Open)) // 成员初始化列表

{

**117**

[www.it-ebooks.info](http://www.it-ebooks.info/)

**118**



// 其余初始化在构造函数体内完成

sr = gcnew StreamReader(fs);

}

/* 为清晰起见，省略其余函数 */

};

还可以使用以下类似 C++ 的函数 try 块语法来捕获成员初始化或构造函数体内抛出的异常：

FileDumper::FileDumper(String^ filename)

**try**

: fs(gcnew FileStream(filename, FileMode::Open))

{

sr = gcnew StreamReader(fs);

}

**catch (FileNotFoundException^ ex)**

**{**

**/* ... 在此处清理中间资源并处理异常 ... */**

**}**

与 C++ 类似，如果函数 try 块的 catch 块没有抛出其他异常，则在该 catch 块中处理的异常会自动重新抛出。你应该使用函数 try 块将捕获的异常转换为你的构造函数应该抛出的异常。

在为自定义托管类型定义自己的构造函数时，必须注意以下两个重要区别：

*   在对象构造期间调用的虚函数的分发方式不同。
*   依赖构造函数的调用顺序不同。

**构造期间在对象上调用的虚函数**

要理解在对象构造期间虚函数分发方式的差异，有必要了解 C++ 类和托管类中虚函数调用的细节。由于 CTS 不支持多重继承，我将在此处讨论原生虚函数时忽略复杂的多重继承场景。

原生类的虚函数通过著名的 vtable（虚函数表）进行分发。*vtable* 是一个指向类引入、继承或覆盖的虚函数的指针数组。在以下代码中，类 Derived 继承了两个虚函数（f1 和 f2）；其中一个被覆盖（f2）。此外，它还引入了虚函数 f3：

class Base // Base 不继承虚函数

{

public:

[www.it-ebooks.info](http://www.it-ebooks.info/)



**119**

virtual void f1(); // Base 引入虚函数 f1 ...

virtual void f2(); // ... 和 f2

};

class Derived

: public Base // Derived 从 Base 继承 f1 和 f2

{

public:

virtual void f2(); // Derived 覆盖 f2

virtual void f3(); // Derived 引入 f3

};

对于每个引入或覆盖至少一个虚函数的类型，编译器都会生成一个 vtable。对于每个被继承或引入的虚函数，vtable 中都有一个指针。在前面的代码中，Base 没有继承虚函数，但它引入了 f1 和 f2。因此，它的 vtable 有两个指针。由于 Derived 继承了两个虚函数（f1 和 f2）并引入了一个新的虚函数（f3），Derived 类的 vtable 有三个指针。

vtable 中的指针按照声明的顺序出现，从原始基类开始，经过所有其他基类，最后到类本身。这确保了派生类的 vtable 以与其基类 vtable 相同的虚函数指针开始。这些函数指针要么是指向继承的虚函数的指针，要么是指向覆盖版本的指针。

由于派生类的 vtable 与其基类的 vtable 兼容，派生类的 vtable 可以被视为其基类 vtable 的特化。图 6-1 显示了两个类及其 vtable。

**图 6-1.** *类和 vtable*

每个至少有一个虚函数的类的实例都包含一个指向 vtable 的指针（vptr）。当通过指针或引用调用虚函数时，此 vtable 指针用于在运行时确定最终派生函数的地址。这种实现确保了派生类提供的覆盖版本会被调用。

然而，在部分构造的对象上调用的虚函数并不总是解析为最终派生类的覆盖版本。要理解这一点，有必要讨论原生类的构造顺序。

每个构造函数首先调用其基类构造函数，直到达到对象层次结构的根。vtable 指针并非一次性初始化为指向最终派生类的 vtable，而是对象层次结构中的每个基类构造函数都将 vtable 指针初始化为指向其自身类的 vtable。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**120**



对于类 Base 和 Derived，编译器会自动生成默认构造函数。由于 Base 是继承层次结构的根，因此没有更多的基类构造函数需要调用。因此，Base 的构造函数只会初始化 vtable 指针，使其指向 Base 的 vtable。Derived 的构造函数会首先调用 Base 的构造函数，然后将 vtable 指针初始化为指向 Derived 的 vtable。



原生类的虚函数表仅知道在类自身或其基类中定义的函数。从构造函数或从构造函数直接或间接调用的函数中调用的虚函数，会被分派到构造函数所属类已知的虚函数，即使实际实例化的类提供了重写也是如此。例如，假设 `Base` 具有以下构造函数：

Base::Base()

{

f2(); // 虚函数调用

}

即使在构造 `Derived` 实例期间创建了 `Base` 构造函数，调用的也是 `Base::f2` 函数，而不是更派生类的 `Derived::f2` 函数。

乍一看，这似乎有些奇怪，因为虚函数的本意是在派生类提供专门实现时调用这些实现。然而，如果在构造期间调用了最派生类的虚函数（例如 `Derived::f2`），那么即使提供重写的派生类的构造函数尚未执行，重写方法也可能被调用。这很容易导致访问派生类的未初始化状态。

CTS 采用了一种不同的方法来实例化托管类。在调用构造函数之前，对象的内存会在 GC 堆上分配，并且对象头会被初始化。如第 2 章所述以及图 6-2 所示，对象头包含类型标识符。

**图 6-2.** *指向托管对象的跟踪句柄* 在任何构造函数被调用之前，类型标识符会被初始化为新实例的具体类型。这意味着即使在构造期间，最派生类的虚函数也会被调用。因此，重写函数可能访问未初始化的字段，因为重写类的构造函数尚未完成。以下代码展示了在部分构造的托管类型上调用虚函数可能引发的问题：

// ctorVirtCall.cpp

// cl /clr:safe ctorVirtCall.cpp

[www.it-ebooks.info](http://www.it-ebooks.info/)



**121**

using namespace System;

public ref class Base abstract

{

public:

Base()

{

Dump();

}

virtual void Dump()

{

// 创建 Derived 实例时不会调用此函数

}

};

public ref class Derived : Base

{

int x;

public:

Derived()

{

x = 42;

}

virtual void Dump() override

{

Console::WriteLine("x = {0}", x);

}

};

int main()

{

gcnew Derived(); // 输出：x = 0

}

尽管 `x` 在 `Derived` 构造函数中被初始化为 42，但 `Derived::Dump` 向控制台输出了文本 `x = 0`。当创建新的 `Derived` 对象时，`Base` 构造函数的函数体会在 `Derived` 构造函数之前执行。当在 `Base` 构造函数中调用 `Derived::Dump` 时，`x` 尚未被初始化为 42，其默认初始化值为 0。

**依赖构造函数的调用顺序**

为了降低访问未初始化状态的风险，托管类型的构造顺序已发生改变。对于原生类，首先调用基类构造函数，然后按照字段声明的顺序调用字段构造函数。基类初始化和字段初始化可以通过成员初始化列表来影响。托管类的字段也按声明顺序初始化，但与原生类的初始化不同，字段初始化是在*调用基类构造函数之前*完成的。以下代码展示了引用类类型的初始化顺序：

[www.it-ebooks.info](http://www.it-ebooks.info/)

**122**



// InitOrder.cpp

// CL /clr:safe InitOrder.cpp

using namespace System;

int f(String^ str, int i)

{

Console::WriteLine(str);

return i;

}

ref class Base

{

private protected:

Base()

{

Console::WriteLine("executing Base::Base");

}

};

ref class Derived : Base

{

int i;

int j;

public:

Derived()

: Base(),

j(f("initializing Derived::j", 42)),

i(f("initializing Derived::i", 42))

{



Console::WriteLine("executing Derived::Derived");

}

};

int main()

{

gcnew Derived();

}

执行此代码时，将显示以下输出：initializing Derived::i

initializing Derived::j

executing Base::Base

executing Derived::Derived

[www.it-ebooks.info](http://www.it-ebooks.info/)



**123**

如输出所示，字段首先被初始化。如果 Base 和 Derived 是原生类，那么 Base::Base 会在字段初始化之前执行。与 C++ 类型系统一样，成员变量按声明顺序初始化。由于字段 i 在 j 之前声明，因此它首先被初始化，即使 j 在成员初始化列表中出现在前面。

为了避免此处讨论的问题，应考虑以下两条规则：

•   尽量确保不要在部分构造的对象上调用虚函数。在部分构造的对象上调用虚函数是此处讨论的所有问题的根源。有时，虚函数会被间接调用，这使得检测此类调用变得困难。例如，如果你的构造函数调用 `Console::WriteLine` 并将 `this` 作为参数传递，那么虚函数 `ToString` 会在内部被调用。如果构造函数使用 `this` 作为键向哈希表中添加条目，那么 `GetHashCode` 和 `Equals` 会在内部被调用。

•   优先使用成员初始化列表，而不是在构造函数体内进行初始化。

这可以降低访问未初始化状态的风险。要解决前面示例代码中的问题，你可以简单地将 Derived 构造函数的代码从以下变体：

Derived()

{

x = 42;

}

修改为：

Derived()

: x (42)

{}

**对象销毁**

对象销毁的方式也存在显著差异。在 C++ 中，对象销毁和内存回收是耦合的。对于原生指针 p，C++ 编译器将语句

delete p;

翻译成原生代码，该代码检查 p 是否不是空指针，然后调用析构函数，接着调用 delete 运算符。然后，delete 运算符可以将对象的内存归还给堆，以便该内存可用于后续的内存分配。

由于托管对象总是在垃圾回收堆上分配，因此 GC 负责内存清理。此内存清理的时间点由 GC 决定。这通常被称为非确定性清理，因为程序员不应假设对象被垃圾回收的时间点。

除了托管内存之外，GC 堆上的对象通常还包含其他资源。

例如，`FileStream` 在内部包装了一个原生文件句柄。对于 GC 堆上内存以外的资源，通常需要确保确定性清理。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**124**



在原生类中，析构函数在确保确定性清理方面扮演着重要角色。C# 和 C++ 托管扩展支持托管类型的类似析构函数的语法；然而，在这两种语言中，这些特殊函数并*不*支持确定性清理。相反，它们可以通过实现所谓的终结器来提供非确定性清理。由于其非确定性特征，这个终结器概念与原生类型中的析构函数概念有着根本的不同。由于终结器只应在特殊情况下实现，我将把该讨论推迟到第 11 章。

CTS 没有析构函数的概念，但你可以实现一个特殊的 .NET 接口来支持类似析构函数的确定性资源清理。这个接口叫做 `System::IDisposable`。以下代码展示了它的定义方式：
namespace System
{

    public interface class IDisposable
    {
        void Dispose();
    };

}

`IDisposable` 由包含非内存资源的类实现。FCL 中的许多类型都实现了这个接口。`System::IO::FileStream`（.NET 对 Win32 文件 API 的封装）就是一个例子。

对于类库的用户来说，`IDisposable` 的实现提供了以下两条信息：

•   它作为一个指示器，表明实例应该被妥善清理。
•   它提供了一种实际执行清理的方法——调用 `IDisposable::Dispose`。

作为 C++/CLI 开发者，你很少直接使用 `IDisposable` 接口，因为这个接口隐藏在语言构造之后。`IDisposable` 既不像普通接口那样被实现，它的 `Dispose` 方法也不像普通接口方法那样被调用。

C++ 类型系统中的析构函数和托管类中 `IDisposable::Dispose` 的实现是如此相似，以至于 C++/CLI 语言实际上将析构函数语法映射到了 `IDisposable::Dispose` 的实现上。如果一个 ref 类使用析构函数语法实现了一个函数，C++/CLI 会生成一个实现了 `IDisposable` 的托管类，这样当调用 `IDisposable::Dispose` 时，程序员的析构函数逻辑就会被执行。

以下代码展示了一个带有析构函数的简单 ref 类：
public ref class AManagedClassWithDestructor
{

    ~AManagedClassWithDestructor()
    { /* ... */ }

};

以下伪代码展示了这个 ref 类被编译成一个实现了 `IDisposable` 的托管类：
ref class ManagedClassWithDestructor : IDisposable
{

public:

[www.it-ebooks.info](http://www.it-ebooks.info/)



**125**

    virtual void Dispose() sealed
    {
        Dispose(true);
        // Dispose 实现的其余部分将在第 11 章讨论
    }

protected:

    virtual void Dispose(bool disposing)
    {
        if (disposing)
            ~ManagedClassWithDestructor (); // 调用析构函数
        else
            // 非 disposing 情况将在第 11 章讨论
    }

private:

    ~ManagedClassWithDestructor ()
    {
        /* 程序员提供的析构函数代码*/
    }

    // 此处不相关的其他成员
}

编译器生成的 `IDisposable` 实现遵循一个用于确定性清理的通用模式。此模式用于实现终结器以及 `IDisposable` 接口。该模式的某些方面与终结化相关，将在第 11 章讨论。

在本章中，我将介绍此模式如何支持隐式虚析构。

即使托管类的析构函数没有标记为 virtual，它也具有与原生类虚析构函数相同的行为——即使对象通过基类类型的跟踪句柄被删除，也能自动确保调用最派生类的析构函数。

托管类虚析构的关键是接受一个布尔参数的 `Dispose` 函数。请注意，这个函数是一个*虚*函数。如果你从 `ManagedClassWithDestructor` 派生一个类，并在派生类中也实现一个析构函数，编译器将生成一个托管类，该类从 `ManagedClassWithDestructor` 继承 `IDisposable` 的实现，而不是再次实现 `IDisposable`。为了覆盖析构逻辑，编译器会覆盖虚函数 `void Dispose(bool)`，如下面的伪代码所示：

// 伪代码
ref class DerivedFromManagedClassWithDestructor : ManagedClassWithDestructor
{

protected:

    virtual void Dispose(bool disposing) override
    {

[www.it-ebooks.info](http://www.it-ebooks.info/)

**126**



        if (disposing)
        {
            try
            {
                ~DerivedFromManagedClassWithDestructor(); // 调用析构函数
            }
            finally
            {
                // 即使在派生类的析构函数中抛出异常，也要调用基类构造函数
                ManagedClassWithDestructor::Dispose(true);
            }
        }
        else
            // 非 disposing 情况将在第 11 章讨论
    }

private:

    ~DerivedFromManagedClassWithDestructor()
    {
        /* 程序员提供的析构函数代码*/
    }

    // 此处不相关的其他成员
}

**释放对象**



从客户端角度来看，`IDisposable` 同样隐藏在语言构造之后。有多种选项可以调用 `IDisposable::Dispose`。如果你有一个跟踪句柄，可以直接使用 `delete` 运算符。这不会释放 GC 堆上对象的内存，但会调用该对象上的 `IDisposable::Dispose`。下面的代码块展示了如何使用 `delete` 运算符：

// deletingObjects.cpp

// 使用 "CL /clr:safe deletingObjects.cpp" 编译

int main()

{

using System::Console;

using namespace System::IO;

FileStream^ fs = gcnew FileStream("sample.txt", FileMode::Open); StreamReader^ sr = gcnew StreamReader(fs);

Console::WriteLine(sr->ReadToEnd());

delete sr; // 调用 StreamReader 对象上的 Dispose delete fs; // 调用 FileStream 对象上的 Dispose

}

[www.it-ebooks.info](http://www.it-ebooks.info/)



**127**

与原生指针类似，你也可以对 `nullptr` 句柄使用 `delete` 运算符。C++/CLI 编译器会生成代码，在调用 `IDisposable::Dispose` 之前检查跟踪句柄是否为 `nullptr`。

请注意，你可以对任何跟踪句柄表达式使用 `delete` 运算符。并不要求该跟踪句柄的类型实际实现了 `IDisposable`。如果传入的跟踪句柄类型不支持 `IDisposable`，该句柄仍有可能引用一个实现了 `IDisposable` 的派生类型对象。为了处理这种情况，跟踪句柄的 `delete` 运算符可以在运行时检查所引用的实例是否可以被释放。图 6-3 展示了这一场景。

**图 6-3.** *删除不支持 IDisposable 的类型的句柄* 如果传递给 `delete` 运算符的表达式的类型实现了 `IDisposable`，那么编译器将生成代码，不执行开销较大的动态转换，而是执行静态转换，如图 6-4 所示。

**图 6-4.** *删除支持 IDisposable 的类型的句柄* 这里使用的 `static_cast` 运算符不执行运行时检查。相反，它假定所引用的对象支持目标类型（在本例中为 `IDisposable`）。如果这个

[www.it-ebooks.info](http://www.it-ebooks.info/)

**128**



假设不成立（例如，因为被删除的跟踪句柄的类型来自另一个程序集，而该程序集的新版本不再实现 `IDisposable`），那么当调用 `Dispose` 时，CLR 将抛出 `System::EntryPointNotFoundException`。

**自动变量的清理**

还有第二种调用 `IDisposable::Dispose` 的选项。这种替代方案源自 C++ 中变量的生命周期规则。C++ 变量的生命周期与其所在上下文相同。

对于局部变量，这个上下文就是局部作用域。以下代码使用了 MFC 中原生类 `CFile` 的局部变量：

{

CFile file("sample.txt", CFile::Open);

file.Read( ... );

}

`CFile` 类支持“资源获取即初始化”原则，正如 Bjarne Stroustrup 在其著作 *The C++ Programming Language* 中所描述的那样。`CFile` 有一个构造函数，通过内部调用 `CreateFile` API 来分配 Win32 文件资源，以及一个析构函数，通过调用 `CloseHandle` API 来释放资源。

当局部变量离开其作用域时（无论是由于正常执行还是由于异常），你可以确信确定性的清理已经发生，因为 `CFile` 的析构函数已被调用，从而通过 `CloseHandle` 关闭了文件。

C++/CLI 将这一理念迁移到托管类型和可释放模式上。以下代码展示了一个示例：

// automaticDispose.cpp

// 使用 "CL automaticDispose.cpp" 编译

using namespace System;

using namespace System::IO;

int main()

{

FileStream fs("sample.txt", FileMode::Open); StreamReader sr(%fs);

Console::WriteLine(sr.ReadToEnd());

}



在这段代码中，似乎 `FileStream` 对象和 `StreamReader` 对象是分配在托管栈上的，并且这些对象不是通过跟踪句柄访问的，而是直接访问。然而这两种假设都不成立。与所有托管对象一样，这些实例是分配在托管堆上的。为了访问这些对象，内部使用了跟踪句柄。

由于声明这类变量所使用的语法（变量的类型是引用类型，且不带 `^` 或 `%` 说明符），它们有时被称为*隐式解引用*变量。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**129**

对于隐式解引用变量，“资源获取即初始化”这一原则的应用方式与原生类型变量相同。这意味着在变量作用域结束时，会以异常安全的方式在 `FileStream` 对象和 `StreamReader` 对象上调用 `IDisposable::Dispose`。

要理解这种自动清理是如何实现的，了解编译器生成了什么会很有帮助。我不会展示生成的 IL 代码，而是用 C++/CLI 的伪代码来描述对象构造和析构过程中发生的事情。这段伪代码并不精确映射到生成的 IL 代码，但它更容易理解，因为生成的 IL 代码使用了不太常见的结构，并处理了此处不相关的情况。

```cpp
int main()
{
    FileStream^ fs = gcnew FileStream("sample.txt", FileMode::Open);
    // 启动一个 try 块以确保 FileStream 被确定性删除（在 finally 块中）
    try
    {
        StreamReader^ sr = gcnew StreamReader(fs);
        // 启动一个 try 块以确保 StreamReader 实例被确定性删除
        try
        {
            Console::WriteLine(sr->ReadToEnd());
        }
        finally
        {
            delete sr;
        }
    }
    finally
    {
        delete fs;
    }
}
```

与 `delete` 运算符类似，隐式解引用变量可用于不支持 `IDisposable` 的类型。当隐式解引用变量的类型不支持 `IDisposable` 时，作用域末尾不会生成清理代码。

**从隐式解引用变量获取跟踪句柄**

为了初始化类型为 `FileStream` 和 `StreamReader` 的局部变量，上述示例应用程序的入口点包含以下代码：
```cpp
FileStream fs("sample.txt", FileMode::Open);
StreamReader sr(%fs);
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**130**



请注意，传递给 `StreamReader` 构造函数的参数是表达式 `%fs`。在此表达式中，`%` 被用作前缀运算符。该运算符是在 C++/CLI 中引入的，用于获取由隐式解引用变量封装的跟踪句柄。此运算符类似于原生类型的 `&` 前缀运算符（取地址运算符）。

**字段的自动释放**

如果你使用隐式解引用成员变量定义托管类，自动释放的概念也同样适用。以下代码定义了一个托管类 `FileDumper`，它包含两个类型为 `FileStream` 和 `StreamReader` 的字段：

```cpp
public ref class FileDumper
{
    FileStream fs;
    StreamReader sr;

public:
    FileDumper(String^ name)
        : fs(name, FileMode::Open),
          sr(%fs)
    {}

    void Dump()
    {
        Console::WriteLine(sr.ReadToEnd());
    }
};
```

对于这些字段，编译器会生成一个构造函数来确保成员变量的构造，并生成一个 `IDisposable` 实现来调用成员变量的析构函数。子对象的构造和析构都是以异常安全的方式完成的。以下伪代码描述了编译器为 `FileDumper` 构造函数生成的内容：

```cpp
FileDumper::FileDumper(String^ name) // 伪代码
{
    // 实例化第一个子对象
    FileStream^ fs = gcnew FileStream(name, FileMode::Open);
    // 如果成功...
    try
    {
        // ...将新对象的跟踪句柄赋值给成员变量
        this->fs = fs;
```


// 初始化第二个子对象

StreamReader^ sr = gcnew StreamReader(fs);

[www.it-ebooks.info](http://www.it-ebooks.info/)



**131**

// 如果成功...

try

{

// ... 将新对象的跟踪句柄赋给成员变量 this->sr = sr;

// 调用基类构造函数

Object::Object();

// 此处编写构造函数体的代码

}

// 如果基类构造函数失败

catch (Object^ o)

{

// ... "撤销"第二个子对象的初始化 delete sr;

// ... 重新抛出异常以便进一步撤销

throw;

}

}

// 如果基类构造函数或第二个子对象的初始化失败...

catch (Object^ o)

{

// ... "撤销"第一个子对象的初始化 delete fs;

// 将异常重新抛出给尝试实例化 FileDumper 的代码 throw;

}

}

此处展示的代码确保在对象构造过程中抛出异常时，所有已创建的子对象都将被删除。此行为类似于 C++

的构造模型。

以下伪代码展示了析构逻辑的实现： public ref class FileDumper : IDisposable // 伪代码

{

public:

virtual void Dispose()

{

Dispose(true);

// Dispose 实现的其余部分将在第 11 章讨论

}

[www.it-ebooks.info](http://www.it-ebooks.info/)

**132**



protected:

virtual void Dispose(bool disposing)

{

if (disposing)

{

try

{

// 首先释放第二个子对象

sr->Dispose();

}

finally

{

// 即使第二个对象的析构函数抛出异常，也要释放第一个子对象

fs->Dispose();

}

}

else

// 非释放情况将在第 11 章讨论

}

// 此处省略其他不相关的成员

};

与为基类和本机类的成员生成的析构代码类似，托管类型的析构代码完全按照其构造代码的相反顺序执行。

**访问已释放的对象**

与本机地址运算符 (&) 类似，前缀运算符 % 也可能被误用。以下代码展示了一个明显的例子：

FileStream^ GetFile()

{

FileStream fs("sample.txt", FileMode::Open); return %fs;

}

此函数定义了一个局部 FileStream 变量，并返回该变量包装的跟踪句柄。当该函数返回时，局部变量离开其作用域，FileStream 的 Dispose 方法被调用。返回给调用者的跟踪句柄指向一个刚刚被释放的对象。

访问其析构函数刚被调用的对象显然不是一个好主意。这对于本机对象和托管对象都是如此。然而，访问已销毁的本机对象通常比访问已销毁的托管对象会产生更多不良后果。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**133**

对于本机对象，析构和内存释放是严格耦合的。例如，当删除本机堆上的一个实例时，其析构函数被调用，并且堆可以将该对象的空间用于其他后续分配。因此，从已释放的对象中读取字段很可能会读取到随机数据。修改已释放对象的字段可能更糟，因为它可能会随机更改其他对象。这通常会导致未定义的行为，并且往往在数百万条处理器指令之后才被检测到。这些场景通常难以调试，因为问题的根源（非法指针）和症状（因状态不一致导致的未定义行为）往往看起来毫无关联。

访问已释放的托管对象不会导致访问已释放的内存。GC 知道跟踪句柄指向的是已释放的对象。因此，只要存在可用于访问该对象的跟踪句柄，GC 就不会回收其内存。



然而，即使有了这一额外的保护级别，访问已释放的对象仍属意外情况。调用方期望所调用的对象处于活动状态。为了确保能够检测到对已释放对象的访问，`System::IO::FileStream` 类型（以及许多其他可释放的引用类型）会在已释放对象上调用方法时抛出 `ObjectDisposedException`。当访问已释放对象时抛出定义明确的异常，可以防止出现未定义行为。

对于你自己的类，也应考虑支持此模式。以下代码展示了如何使用一个简单的辅助类来保护 `FileDumper` 类的实例，防止其在释放后被调用：

```cpp
ref class DisposedFlag
{
    bool isDisposed;
    String^ objectName;
public:
    DisposedFlag(String^ objectName)
        : isDisposed(false),
          objectName(objectName)
    {}
    ~DisposedFlag()
    {
        isDisposed = true;
    }
    // 支持转换为 bool
    operator bool()
    {
        return isDisposed;
    }
    void EnsureObjectIsNotDisposed()
    {
        if (isDisposed)
            throw gcnew ObjectDisposedException(objectName);
    }
};
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**134**



```cpp
public ref class FileDumper
{
    FileStream fs;
    StreamReader sr;
    DisposedFlag disposedFlag;
public:
    FileDumper(String^ name)
        : fs(name, FileMode::Open),
          sr(%fs),
          disposedFlag("FileDumper")
    {}
    void Dump()
    {
        disposedFlag.EnsureObjectIsNotDisposed();
        Console::WriteLine(sr.ReadToEnd());
    }
    void CheckDisposed()
    {
        if (disposedFlag)
            Console::WriteLine("FileDumper is disposed");
        else
            Console::WriteLine("FileDumper is not disposed");
    }
};
```

在这段代码中，托管类 `DisposedFlag` 封装了一个简单的布尔变量。在其构造函数中，该变量被设置为 `false`，而 `DisposedFlag` 的析构函数则将其设置为 `true`。

由于 `DisposedFlag` 用于在 `FileDumper` 中定义一个隐式解引用的变量，因此 `DisposedFlag` 的构造函数会被 `FileDumper` 的构造函数隐式调用，而 `DisposedFlag` 的析构函数则会被 `FileDumper` 的析构函数隐式调用。

为了在 `FileDumper` 被释放后仍被调用时抛出 `ObjectDisposedException`，`Dump` 方法只需在隐式解引用的 `DisposedFlag` 字段上调用 `EnsureObjectIsNotDisposed`。如果封装的布尔变量在 `DisposedFlag` 析构函数中被设置为 `true`，`EnsureObjectIsNotDisposed` 就会直接抛出异常。

**托管类型析构函数的要求**

在 MSDN 关于 `IDisposable` 的文档中，你可以读到以下内容：“如果某个对象的 `Dispose` 方法被多次调用，则该对象必须忽略第一次之后的所有调用。该对象不得在其 `Dispose` 方法被多次调用时抛出异常。当资源已被释放时，除 `Dispose` 之外的实例方法可以抛出 `ObjectDisposedException`。”

[www.it-ebooks.info](http://www.it-ebooks.info/)



**135**

由于对单个对象多次调用 `Dispose` 是合法的，因此你必须实现托管类以支持对单个对象进行多次析构函数调用。对于本机类的析构函数，不存在此要求。

在前面展示的 `FileDumper` 示例中，并未对此情况进行特殊处理。当第二次调用 `Dispose` 时，它会再次对其子对象调用 `Dispose`，并依赖这些子对象忽略这第二次 `Dispose` 调用。如果你的析构函数包含清理代码，则必须显式确保清理操作不会执行两次。辅助类型 `DisposedFlag` 对此问题也很有用。接下来的代码块展示了如何实现 `FileDumper` 的析构函数：

```cpp
FileDumper::~FileDumper()
{
    if (disposedFlag) // 是否已释放？
        return; // 忽略此次调用
    /* 在此处执行清理操作 */
}
```

到目前为止讨论的实现并非线程安全。如果你的类提供了线程安全性，则还必须处理两个线程同时调用 `Dispose` 的情况。我将在第 11 章关于可靠资源清理的上下文中讨论此问题。



尽管文档并未明确禁止在 `IDisposable::Dispose` 中抛出除 `System::ObjectDisposedException` 以外的异常，但你也不应在析构函数中抛出异常。要理解这一限制，请考虑以下代码：

void f()

{

FileDumper fd("sample.txt");

DoSomething();

}

当 `DoSomething` 中抛出异常时，`FileDumper` 对象将在异常被处理前离开作用域，因此会被释放。如果 `FileDumper` 的析构函数也抛出异常，`f` 的调用者将看到最后抛出的异常，而非 `DoSomething` 中抛出的异常——而后者才是真正导致问题的根源。

**auto_handle**

当使用隐式解引用语法时，编译器会自动生成创建和释放实例的代码。这种变量声明与对象创建的严格耦合并非总是我们所期望的。如果你希望为某个并非由你实例化、而是由外部代码作为函数返回值或其他方式传递给你的对象提供确定性释放，则无法使用隐式解引用语法。以下表达式无法编译：

FileStream fs = *GetFile();

[www.it-ebooks.info](http://www.it-ebooks.info/)

**136**



尝试编译此代码会失败，因为 `FileStream` 类（与所有其他公共 FCL 类一样）没有拷贝构造函数。即使存在拷贝构造函数，该表达式也会导致两个 `FileStream` 对象，生命周期规则将变得更加复杂。

Visual C++ 提供了一个特殊的辅助模板 `msclr::auto_handle`，可以解决此问题。该模板定义在头文件 `msclr/auto_handle.h` 中。

`auto_handle` 模板为跟踪句柄提供的服务与 STL 的 `auto_ptr` 为本机指针提供的服务完全相同。两者都提供了基于作用域的对象删除功能。STL 的 `auto_ptr` 可以自动删除本机堆上的对象，而 `auto_handle` 则用于托管堆上的对象。与 `auto_ptr` 类似，`auto_handle` 模板仅在特定用例中才有用。要正确使用 `auto_handle`，有必要了解这些用例并理解此辅助模板的设计理念。

以下代码展示了 `auto_handle` 最明显的用例：

{ // 此处开始一个新作用域

// auto_handle 变量包装了跟踪 FileStream 引用 auto_handle<FileStream> fs = GetFile();

// ...在此处使用 auto_handle

} // 当 auto_handle 离开作用域时，FileStream 对象将被释放

`msclr::auto_handle<T>` 是一个 ref 类模板，它包装了一个类型为 `T^` 的跟踪句柄。在其析构函数中，它会删除包装的跟踪句柄所引用的托管对象。

以下是该模板的摘录，展示了自动销毁的实现方式：

namespace msclr

{

template<typename T>

ref class auto_handle

{

// 被包装的对象

T^ m_handle;

bool valid()

{

// 检查托管资源是否处于无效状态。

return m_handle != nullptr;

}

public:

... 其他成员 ...

~auto_handle()

{

if( valid() )

{

delete m_handle;

[www.it-ebooks.info](http://www.it-ebooks.info/)



**137**

}

}

};

} // namespace msclr

`auto_handle` 模板实现了一个特殊的构造函数，该函数期望一个 `T^` 参数。

auto_handle( T^ _handle )

: m_handle( _handle )

{

}

在刚刚展示的示例代码中，此构造函数用于从函数 `GetFile` 返回的 `FileStream^` 跟踪句柄初始化一个新的 `auto_handle`。

msclr::auto_handle<FileStream> fs = GetFile();

一旦创建了 `auto_handle`，你很可能希望操作被包装的跟踪句柄。要从 `auto_handle` 获取被包装的跟踪句柄，可以调用 `get` 函数：

{

msclr::auto_handle<FileStream> ah = GetFile();

FileStream^ fs = ah.get();

long long fileLength = fs->Length;

}



使用 `get` 返回的句柄可能很危险。当你在通过 `get` 返回的句柄访问包装对象之前，`auto_handle` 的析构函数已经执行时，你很可能会访问到一个已被释放的对象。

`auto_handle` 模板重载了成员选择运算符（`operator ->`），这允许你访问包装对象的成员。与前述代码中调用 `get` 来获取包装的跟踪句柄不同，你也可以编写如下更简洁的代码：

{
    msclr::auto_handle<FileStream> fs = GetFile();
    long long fileLength = fs->Length;
}

这段代码不仅更优雅，而且使用成员选择运算符还能降低访问已释放对象的风险。如果你调用 `get` 将包装的跟踪句柄存储在一个作用域与 `auto_handle` 变量不同的变量中，那么该跟踪句柄有可能在 `auto_handle` 被销毁后仍被使用。相比之下，成员选择运算符只能在 `auto_handle` 变量处于作用域内时使用。

**auto_handle 与资源清理**

`auto_handle` 重载了赋值运算符，这允许你更改包装的句柄。当包装的句柄不是 `nullptr`，并且要分配另一个不同的句柄时，赋值运算符会首先删除旧的跟踪句柄。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**138**



为了避免包装的句柄被析构函数或赋值运算符删除，你可以在 `auto_handle` 上调用 `release`。它会将包装的句柄设置为 `nullptr` 并返回旧句柄。调用者负责清理返回的句柄。

如果你想判断一个 `auto_handle` 是否引用某个对象，可以使用逻辑非运算符（`operator !`）。该运算符被重载，如果包装的跟踪句柄是 `nullptr`，则返回 `false`；否则返回 `true`。

为了避免重复清理，`auto_handle` 的实现试图确保最多只有一个 `auto_handle` 实例引用单个对象。当一个 `auto_handle` 被赋值给另一个 `auto_handle` 时，包装的跟踪句柄会从赋值操作的右侧移动到左侧。假设有以下代码：

{
    auto_handle<FileStream> fs1 = GetFile();
    {
        auto_handle<FileStream> fs2;
        fs2 = fs1;
        // fs2 现在引用 FileStream 实例，fs1 包装了一个 nullptr 句柄
        // ... 在此处使用 fs2 ...
        // ... 不要在此处使用 fs1，其包装的跟踪句柄是 nullptr ...
    } // FileStream 在此处被释放
    // ... 不要在此处使用 fs1 ...
} // FileStream 不会在此处被第二次释放

当 `fs1` 被赋值给 `fs2` 时，`fs1` 的包装句柄被设置为 `nullptr`。作为赋值目标的 `auto_handle` 变量 `fs2` 现在持有该包装句柄。

`auto_handle` 模板有一个拷贝构造函数，其实现用于支持前述的单一有效 `auto_handle` 概念。通过拷贝构造函数创建新对象后，源 `auto_handle`（传递给拷贝构造函数的那个）不再引用任何对象。

为了避免意外使用包装了 `nullptr` 句柄的 `auto_handle`，有必要了解编译器隐式调用拷贝构造函数的典型场景。尽管托管类型和原生类型的规则非常相似，但讨论它们仍然很有帮助。

在以下代码中，创建了三个托管类型 `T` 的实例，一个通过默认构造函数创建，两个通过拷贝构造函数创建：
T t;   // 通过默认构造函数创建的实例
T t1(t); // 通过拷贝构造函数创建的实例
T t2 = t; // 通过拷贝构造函数创建的实例

这段代码暗示 `T` 存在默认构造函数和拷贝构造函数。如果没有这些构造函数，将会发生编译器错误。最后一行是隐式调用拷贝构造函数的一个示例，尽管其语法看起来像赋值。

[www.it-ebooks.info](http://www.it-ebooks.info/)





**139**

复制构造函数通常被隐式调用以传递方法参数。例如，假设有以下方法：

void f(auto_handle<T> t);

以下代码可用于调用 f：

auto_handle<T> t = gcnew T();

f(t);

在调用 f 之前，参数 t 通过复制构造函数被复制到栈上。由于 auto_handle 的复制构造函数实现为仅允许一个 auto_handle 引用某个对象，因此 auto_handle 变量在传入函数调用 f 后，将包装一个 nullptr 句柄。*仅当*你打算将清理包装对象的责任从调用方法转移给被调用方法时，才应定义带有 auto_handle 参数的函数。

也可以定义返回 auto_handle 类型的方法。为了理解 auto_handle 返回类型的使用场景，回顾前面示例代码中的 GetFile 函数是合理的。

FileStream^ GetFile()

{

return gcnew FileStream("sample.txt", FileMode::Open);

}

GetFile 期望调用者释放返回的 FileStream 对象。然而，该函数的签名中没有任何内容能暗示这一事实。要发现这一点，你必须查阅文档，或者在最坏的情况下，使用 ILDASM 或其他工具对 GetFile 函数进行逆向工程。如果你不能确保了解所调用函数的语义，你很可能会重复释放昂贵的对象两次，或者根本不释放。这两种情况都不是我们想要的。以下代码展示了如何修改 GetFile 方法，使其签名明确表明调用者应负责清理工作：

auto_handle<FileStream> GetFile()

{

FileStream^ fs = gcnew FileStream("sample.txt", FileMode::Open); return auto_handle<FileStream>(fs);

}

在这个版本的 GetFile 中，返回类型是 auto_handle。如果你看到这样的函数，那么毫无疑问，GetFile 的调用者负责释放包装的对象。调用 auto_handle 的构造函数来构建返回的 auto_handle 对象。

对于仅在程序集内部使用的方法（私有类的方法，或具有 private、internal 或 private protected 可见性的公共类的方法），如果调用者应负责释放返回的对象，建议使用 auto_handle 作为返回类型。

然而，也必须指出，你不能跨程序集边界使用此模式。仅当调用函数和被调用函数位于同一程序集中时，你才能在方法签名中使用 auto_handle。对于可以在程序集外部调用的方法，你必须使用跟踪句柄类型而不是 auto_handle，尽管这样表达性较弱。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**140**



**复制构造函数与赋值运算符**

CLR 为托管值隐式提供了按位初始化和赋值行为。当一个跟踪句柄从另一个跟踪句柄初始化时，源句柄的二进制数据（指向对象头部的指针）只是被复制到目标。如下代码所示：

FileStream^ fs = GetFile();

// 未调用复制构造函数 - 句柄本身只是被复制 FileStream^ fs2 = fs;

FileStream^ fs3;

// 未调用赋值运算符 – 句柄本身只是被复制 fs3 = fs2;

如果你只使用跟踪句柄和值类型实例的托管值，你将永远不需要使用复制构造函数或赋值运算符。托管类型的复制构造函数和赋值运算符仅在隐式解引用语法的上下文中使用。

仅当类型为 R 或 R% 的表达式用于初始化类型为 R 的隐式解引用变量时，才会调用 ref 类 R 的复制构造函数。以下代码展示了第一种情况：

// 从跟踪句柄构造一个新的 auto_handle auto_handle<FileStream> fs = GetFile();

// 调用复制构造函数

auto_handle<FileStream> fs2 = fs;

此示例使用隐式解引用语法来定义 ref 类 auto_handle<FileStream> 的两个变量 fs 和 fs2。要用隐式解引用变量 fs 初始化 fs2，会调用 auto_handle<FileStream> 的复制构造函数。由于隐式解引用语法是 C++/CLI 的一个特殊功能，复制构造函数和赋值运算符在语言上不可互操作。然而，它们对于实现像 auto_handle 这样的辅助类是必要的。为了在具体上下文中解释这些特殊成员函数，我将讨论它们是如何在 auto_handle 模板中实现的。

原生类型 N 的复制构造函数必须恰好有一个类型为 N& 或 const N& 的参数。同样，ref 类 R 的复制构造函数必须有一个类型为 R% 或 const R% 的参数。auto_ptr 的复制构造函数实现如下：

auto_handle(auto_handle<_element_type> % _right )

: m_handle( _right.release() )

{

}

_element_type ^ release()

{

_element_type ^_tmp_ptr = m_handle;

m_handle = nullptr;

return _tmp_ptr;

}

[www.it-ebooks.info](http://www.it-ebooks.info/)



**141**

当复制构造函数执行时，它会在作为构造函数参数传递的 auto_handle 上调用 release 函数。如前所述，release 用于通过将包装的句柄设置为 nullptr 并返回旧的包装句柄，来从 auto_handle 中移除包装的句柄。然后，release 返回的句柄用于初始化新实例的句柄。

要定义赋值运算符，你也必须在方法声明中使用跟踪引用。以下代码展示了 auto_handle 的赋值运算符是如何定义的：

auto_handle<_element_type> % operator=(

auto_handle<_element_type> % _right )

{

reset( _right.release() );

return *this;

}

void reset( _element_type ^ _new_ptr )

{

if( m_handle != _new_ptr )

{

if( valid() )

{

delete m_handle;

}

m_handle = _new_ptr;

}

}

与复制构造函数类似，赋值运算符在其获取的参数上调用 release。这确保了在赋值之后，右侧包装的是一个 nullptr 句柄。释放的句柄作为参数传递给 reset 函数，该函数在分配新句柄之前删除当前的跟踪句柄。

**总结**

本章讨论了如何为托管类型实现特殊成员函数。尽管托管类型的许多特殊成员函数在原生世界中都有对应的类似函数，但存在微妙但重要的差异。在构造时，托管对象的虚方法会被分派到重写的实现，即使这可能导致访问对象中尚未初始化的部分。为了减少这种危险，在调用基类构造函数之前，会先调用托管类型字段的构造函数。

在对象销毁方面也存在差异。GC 负责回收内存。由于其时机是不确定的，因此对象所持有资源的清理与内存清理是解耦的。为了实现以确定性方式清理对象资源的代码，C++/CLI 允许你实现析构函数。该析构函数

[www.it-ebooks.info](http://www.it-ebooks.info/)

**142**



被映射到 IDisposable 接口的实现。C++/CLI 提供了不同的替代方案来确保调用 IDisposable::Dispose。可以使用 delete 运算符来显式确保调用 Dispose。隐式解引用语法提供了一种清理选项，该选项源自 C++ 原则“资源获取即初始化”。



本章将完成对 C++/CLI 引入的语言特性的讨论。下一章将解释在利用这些语言特性通过托管代码扩展 C++ 项目之前，你需要考虑哪些问题。

[www.it-ebooks.info](http://www.it-ebooks.info/)

