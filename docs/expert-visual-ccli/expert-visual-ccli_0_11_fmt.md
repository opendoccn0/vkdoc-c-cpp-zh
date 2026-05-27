# 第 11 章 可靠的资源管理

大多数包装原生 API 的库也会包装原生资源。在 .NET 术语中，*原生资源*可以定义为从原生操作获得的原生指针或句柄，并且需要另一个原生操作来进行清理。如第 10 章所述，C++ 类的托管包装器需要一个指向包装对象的字段。在这种情况下，该字段是一种托管资源，因为对于资源清理，必须通过此字段删除原生对象。如果你包装像 Win32 API 这样的基于 C 的库，通常需要在托管包装类中定义句柄类型的字段（例如，命名管道或数据库连接的句柄）。由于分配的句柄也需要清理，因此它们也是原生资源。确保以可靠的方式清理原生资源是一项比乍看起来复杂得多的任务。

在本章中，我将实现一个托管库的多个版本，该库包装一个简单的原生 API。由于 Win32 和许多其他 API 仍然是基于 C 的库，这次我将包装一个简单的 C API，而不是基于 C++ 的类库。用于此目的的原生 API 如下所示。代码已添加注释，以便你可以轻松编译并跟随不同的步骤。

```cpp
// XYZLib.cpp

// 使用 "CL /LD /clr XYZLib.cpp" 构建

// + "MT /outputresource:XYZLib.dll;#2 /manifest: XYZLib.dll.manifest"

#include <windows.h>

#pragma comment(lib, "kernel32.lib")

#include <iostream>

using namespace std;

typedef void* HXYZ;

struct XYZConnectionState

{

/* 管理 XYZConnection 所需的数据 */

};

extern "C" __declspec(dllexport) HXYZ XYZConnect()

{

XYZConnectionState* pState = new XYZConnectionState(); **253**

[www.it-ebooks.info](http://www.it-ebooks.info/)

**254**

// 为连接初始化 pState

cout << "处理 XYZConnect" << endl; return (HXYZ)pState;

}

extern "C" __declspec(dllexport) double XYZGetData(HXYZ hxyz)

{

cout << "处理 XYZGetData" << endl; cout << " ...假装做一些工作..." << endl; Sleep(1000);

XYZConnectionState* pState = (XYZConnectionState*)hxyz; cout << "完成处理 XYZGetData" << endl; return 42.0;

}

extern "C" __declspec(dllexport) void XYZDisconnect(HXYZ hxyz)

{

cout << "处理 XYZDisconnect" << endl;

}
```

此 API 将允许你从虚构的 XYZ 服务器获取数据。要连接到服务器，用户可以调用 `XYZConnect`，该函数返回一个表示已建立连接的句柄。

要检索数据，你可以调用 `XYZGetData` 并传入连接句柄。要关闭连接，必须调用函数 `XYZDisconnect`。

该库遵循基于 C 的库中常用的模式。定义一个结构来维护实现的私有状态。当分配资源时，会在原生堆上创建该结构的一个实例；该实例标识一个连接。但是，`XYZConnectionState` 不是向客户端返回指向此连接状态的类型化指针，而是返回一个 `void *`。这允许库开发者将 `XYZConnectionState` 结构保持为私有。

客户端可以使用如下所示的头文件来调用这些函数：

```cpp
// XYZ.h

typedef void* HXYZ;

extern "C" __declspec(dllimport)

HXYZ XYZConnect();

extern "C" __declspec(dllimport)

double XYZGetData(HXYZ hxyz);

extern "C" __declspec(dllimport)

void XYZDisconnect(HXYZ hxyz);
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

如果暂时忽略一些可靠性问题，原生应用程序可以按以下方式使用这些函数：

```cpp
// NativeClient.cpp

// 使用 "CL /EHa NativeClient.cpp" 构建

#include <iostream>

using namespace std;

#include "XYZ.h"

#pragma comment (lib, "XYZLib.lib")

int main()

{

HXYZ hxyz = XYZConnect();

double data = ::XYZGetData(hxyz);

cout << "数据: " << data << endl; XYZDisconnect(hxyz);

}
```

### 包装原生资源

使用 `/clr` 编译同一个应用程序很容易，但为了支持在 C++/CLI 或任何其他 .NET 语言中，若要采用类似 .NET 的方式，必须将其包装在托管类库中。由于此 API 仅包含一个抽象，因此可以将其包装在单个托管类中。以下是此类托管包装器的初步实现：

```cpp
// ManagedWrapper1.cpp

// 使用 "CL /LD /clr ManagedWrapper1.cpp" 构建

#include "XYZ.h"

#pragma comment(lib, "XYZLib.lib")

public ref class XYZConnection

{

HXYZ hxyz;

public:

XYZConnection()

: hxyz(::XYZConnect())

{}

double GetData()

{

return ::XYZGetData(this->hxyz);

}

};
```

为了提供清理选项，还应实现析构函数：

```cpp
XYZConnection::~XYZConnection()

{

if (hxyz)

{

::XYZDisconnect(hxyz);

hxyz = 0;

}

}
```

如第 6 章所述，对单个对象多次调用 `Dispose` 是合法的。此处显示的析构函数能够处理多次 `Dispose` 调用；但是，此析构函数不支持不同线程同时调用 `Dispose`。如果两个线程同时调用 `Dispose`，则可能会对单个句柄调用两次 `XYZDisconnect`。如果您包装的本机库支持不同线程同时调用，那么也很容易在托管包装器类中支持多线程访问。为了允许不同线程同时调用包装器类的实例，您还必须准备好处理多个同时的 `Dispose` 调用。要处理同时的 `Dispose` 调用，可以按如下方式修改析构函数：

```cpp
XYZConnection::~XYZConnection()

{

HXYZ hxyzOld;

{

pin_ptr<HXYZ> pHXYZ = &hxyz;

hxyzOld = InterlockedExchangePointer(pHXYZ, NULL);

}

if (hxyzOld)

::XYZDisconnect(hxyzOld);

}
```

在此析构函数中，使用 Win32 函数 `InterlockedExchangePointer` 来确保来自不同线程的同时 `Dispose` 调用不会导致双重清理。

`InterlockedExchangePointer` 期望第一个参数是原生 `void**`。要传递 `hxyz` 字段的地址，需要使用 `pin_ptr`。（除了使用 `InterlockedExchangePointer`，您还可以使用托管替代方案 `System::Threading::Interlocked::Exchange`。但是，在这种情况下，您必须将 `hxyz` 字段的类型从原生句柄类型 `HXYZ` 更改为托管类型 `System::IntPtr`。这意味着每当需要原生句柄时，都需要进行类型转换。）

由于大多数本机库不是线程安全的，本章中的其他析构函数示例也不会是线程安全的。

`XYZConnection` 的托管客户端可以按如下方式实现：

```cpp
// ManagedClient1.cpp

// 使用 "CL /clr ManagedClient1.cpp" 编译

#using "ManagedWrapper1.dll"
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

```cpp
int main()

{

XYZConnection cn;

System::Console::WriteLine(cn.GetData());

}
```

# IDisposable::Dispose 的局限性

尽管 `IDisposable` 在 .NET 世界中已被广泛接受，但仍有一些局限性需要提及。一个明显的局限性是您很容易忘记调用 `Dispose`。C++/CLI 和 Visual C++ 附带的托管库提供了多种用于释放对象的功能。

您可以通过 `delete` 手动释放对象，也可以使用隐式解引用语法的局部变量或字段，以便自动释放对象。您还可以使用 `auto_handle` 和 `auto_gcroot` 来自动释放对象。其他 .NET 语言没有具有同等强大功能的功能。例如，C# 仅支持局部变量的自动清理（通过 `using` 构造）——C# 不支持自动释放字段。以异常安全的方式手动实现销毁逻辑可能是一项容易出错的工作。

还有一些场景，程序员无法决定是否应该调用 `IDisposable`。假设您有一个 Windows 窗体控件，并且想要为控件的 `Font` 属性分配一个新的字体对象。您覆盖的 `Font` 对象应该被释放吗？很可能您根本无法判断——也许另一个控件仍然需要该字体，也许不需要。与其释放一个可能仍然需要的字体，不如让该字体不被释放，即使这会导致临时的资源泄漏。通常，由未释放的 .NET 对象引起的资源泄漏只是临时泄漏，因为 .NET 提供了一个额外的最后机会选项——这将在下一节中讨论。

## 垃圾回收与最后机会清理

为了处理泄漏的本机资源，GC 支持一个最后机会清理函数。在 GC 实际回收对象的内存之前，它可以调用对象上的一个特殊函数，通知其即将结束。此函数称为`终结器`。从技术上讲，终结器是对虚函数 `System::Object::Finalize` 的重写，但 C++/CLI 程序员使用特殊的语言构造来实现终结逻辑。除了析构函数 `~T` 之外，类型还可以有一个终结函数 `!T`。如下代码所示：

```cpp
public ref class SampleClass
{
    ... 其他成员 ...

    ~SampleClass()
    {
        ... 此析构函数通过 IDisposable::Dispose 调用，用于正常清理 ...
    }

    !SampleClass()
    {
        ... 此函数由 GC 调用，用于最后机会清理 ...
    }

    ...
};
```

终结器被集成到第 6 章描述的 `Dispose` 模式中。以下伪代码显示了编译器为包含析构函数 (`~T`) 和终结函数 (`!T`) 的类生成的内容：

```cpp
// 伪代码
public ref class SampleClass : IDisposable
{
public:
    virtual void Dispose() sealed // 实现 IDisposable::Dispose
    {
        Dispose(true);
        GC::SuppressFinalize(this);
    }

protected:
    virtual void Finalize() override // 实现终结器
    {
        Dispose(false);
    }

    virtual void Dispose(bool disposing)
    {
        if (disposing)
            ~SampleClass (); // 调用析构函数
        else
            !SampleClass(); // 调用终结函数
    }

private:
    ~SampleClass ()
    {
        /* 程序员提供的析构函数代码*/
    }

    !SampleClass ()
    {
        /* 程序员提供的终结函数*/
    }

    // 其他与此无关的成员
}
```

请注意，编译器生成了一个调用 `System::GC::SuppressFinalize` 的 `Dispose` 函数。此辅助函数由 FCL 提供，以确保不会为对象调用终结器。`Dispose` 实现将 `this` 句柄传递给 `SuppressFinalize`，以便刚刚释放的对象不会被终结。对同一个对象调用 `Dispose` 和终结器很可能会导致双重清理，并且还会对性能产生负面影响。

如前面的示例代码所示，编译器重写了 `System::Object::Finalize`。`Finalize` 的重写不是直接调用终结函数 (`SampleClass::!SampleClass`)，而是调用虚函数 `Dispose(bool)`。然而，与 `IDisposable::Dispose` 实现相反，终结器将 `false` 作为参数传递。`Dispose(bool)` 的实现方式是：如果传递 `true`，则调用析构函数 (`SampleClass::~SampleClass`)；如果参数为 `false`，则调用终结函数 (`SampleClass::!SampleClass`)。这种设计使派生类能够实现自定义的析构函数和终结函数，以扩展基类的清理逻辑。

## 终结器应该清理什么？

正常对象销毁与终结化期间执行的清理工作之间存在一个重要区别。当对象被终结时，它应*仅*清理本机资源。在终结期间，*不允许*调用另一个可终结的 .NET 对象，因为被调用的对象可能已被终结。终结调用的顺序是不确定的。（此规则有一个例外，我将在本章后面讨论。）以下代码中展示的包装类包含两个字段：一个本机句柄 (`hxyz`) 和一个指向可终结对象的跟踪引用 (`memberObj`)。请注意，析构函数会清理托管资源和本机资源（它删除 `memberObj` 并调用 `XYZDisconnect`）。与析构函数相反，终结函数仅清理本机资源。

```cpp
public ref class XYZConnection
{
    HXYZ hxyz;
    AFinalizableObject^ memberObj;
public:
    XYZConnection()
        : hxyz(::XYZConnect())
    { ... }

    ~XYZConnection()
    {
        try
        {
            // 清理托管资源：在此处释放成员变量
            delete memberObj;
            memberObj = nullptr;
        }
        finally
        {
            // 即使成员变量无法释放，也要清理本机资源
            if (hxyz)
            {
                ::XYZDisconnect(hxyz);
                hxyz = 0;
            }
        }
    }

    !XYZConnection()
    {
        // 不要在此处调用任何可终结对象，
        // 它们可能已被终结！
        if (hxyz)
            ::XYZDisconnect(hxyz);
    }

    ...
};
```

除了一些非常罕见的例外情况，您只应在包装本机资源的类中实现终结逻辑。实现终结逻辑的类也应始终实现一个用于正常清理的析构函数。通常，析构函数是通过简单地将调用转发给终结函数来实现的。

在实现终结逻辑时，不要对执行终结的线程做任何假设。当前的 CLR 实现使用一个专门用于调用终结器的特殊线程。然而，CLI 并未指定应如何在线程方面实现终结。在未来的版本中，可能会有多个终结器线程，以确保终结不会成为瓶颈。

### 终结问题 1：时机

尽管到目前为止建议的 `XYZConnection` 实现看起来很简单，但它包含一个严重错误：终结器线程与使用托管包装器的线程之间存在竞态条件。即使本机句柄仍在使用，也可能导致对终结器的调用。除非您了解如何避免此错误，否则甚至不要考虑实现终结器。

要理解终结时机问题，有必要对垃圾回收过程及其某些优化策略有一定的了解。理解垃圾回收的关键在于区分对象和引用变量。

在此上下文中，引用变量可以是跟踪句柄 (`T^`)、跟踪引用 (`T%`)、使用隐式解引用语法 (`T`) 的引用类型变量、内部指针和固定指针。为简化以下解释，我将所有这些类型的引用变量统称为*引用*。GC 知道所有引用以及托管堆上的所有对象。由于 `auto_handle` 变量、`gcroot` 变量和 `auto_gcroot` 变量在内部管理跟踪句柄，运行时也会间接知道它们。

为了确定不再使用的对象，GC 区分根引用和非根引用。*根引用*是托管代码可以直接使用的引用。

定义为非静态字段的引用只能通过该类型的实例访问。因此，它是一个非根引用。定义为托管类型静态字段的引用是根引用，因为托管代码可以直接访问它（通过静态类型的名称，而不是通过另一个对象）。除了静态和非静态字段，托管代码还允许您将引用放在堆栈上（例如，通过参数或局部变量）。为了基本理解 GC 过程，可以假设堆栈上的引用也是根引用。但是，我很快会完善这个说法。

既不能通过任何当前根引用直接也不能间接到达的对象，应用程序不再需要它们。如果根引用指向托管堆上的一个对象，则该对象对于应用程序代码仍然是可到达的。如果一个可到达的对象引用了其他对象，那么这些对象也是可到达的。确定可到达对象是一个递归过程，因为每个被检测为可到达的对象都可能导致其他对象也变得可到达。根引用是可到达对象树的根——因此得名*根*引用。这样的对象树通常被称为对象*图*。

#### 堆栈上的引用何时是根引用？

如前所述，假设堆栈上存储的引用始终是根引用是一种简化。堆栈上的引用是否被视为根引用取决于当前的执行点。

起初，听起来所有堆栈上的引用都是根引用是很直接的，因为每个函数都可以使用其堆栈帧中的引用。事实上，如果所有堆栈变量都被视为根引用直到方法返回，垃圾回收也能正常工作。

然而，垃圾回收器的优化程度更高。并非所有堆栈上的变量都会一直使用到函数返回。例如，以下代码展示了一个使用多个局部变量的函数。在注释中，您可以看到每个引用最后一次被使用的时间。

```cpp
using namespace System;

int main()
{
    Uri^ uri = gcnew Uri("http://www.heege.net/blog/default.aspx");
    String^ scheme = uri->Scheme;
    String^ host = uri->Host;
    String^ localpath = uri->LocalPath;
    // 变量 "localpath" 之后不再使用
    int port = uri->Port;
    // 变量 "uri" 之后不再使用
    Console::WriteLine("Scheme: {0}", scheme);
    // 变量 "scheme" 之后不再使用
    Console::WriteLine("Host: {0}", host);
    // 变量 "host" 之后不再使用
}
```

在 JIT 编译期间，编译器会自动生成数据，指定在 JIT 编译代码中局部变量最后一次被使用的本机指令位置。在垃圾回收期间，CLR 可以使用此数据来确定堆栈上的引用是否仍然是根引用。

这种对根引用的精确定义是 GC 的一项重要优化。单个根引用可能代价高昂，因为它可能是一个大型对象图的根。这种大型图的对象内存回收得越晚，就需要进行越多的垃圾回收。

另一方面，这种优化可能会产生必须在此讨论的副作用。其中一个问题与托管代码的调试有关；此优化引起的另一个问题是终结时机问题。由于与调试相关的问题更简单，并且有助于说明终结时机问题，我将首先讨论它。

在调试会话期间，程序员期望在调试窗口（如 Visual Studio 的“局部变量”窗口或“监视”窗口）中查看局部变量和参数的状态，以及局部变量和参数所引用对象的状态。GC 无法将这些调试窗口中使用的引用视为根引用。当栈上的引用在调试代码中不再使用时，被引用的对象可能会被垃圾回收。因此，它可能会销毁程序员希望在调试窗口中检查的对象。

这个问题可以通过`System::Diagnostics::Debuggable`属性来避免，该属性可以在程序集级别应用。此属性确保栈变量在函数返回之前都被视为根引用。默认情况下，此属性不会被使用，但如果你使用`/ASSEMBLYDEBUG`链接器选项链接代码，则会生成此属性。在 Visual Studio 解决方案中，此链接器标志会自动用于调试版本，但不会用于发布版本。

## 重现终结时机问题

归根结底，刚才描述的与调试相关的问题既不关键也不难解决。然而，终结时机问题则更为严重。为了以可重现的方式演示此问题，假设有如下的包装类：

```cpp
// ManagedWrapper2.cpp
// 使用 "CL /LD /clr ManagedWrapper2.cpp" 构建
#include "XYZ.h"
#pragma comment(lib, "XYZLib.lib")
#include <windows.h>

public ref class XYZConnection
{
    HXYZ hxyz;

public:
    XYZConnection()
        : hxyz(::XYZConnect())
    {}

    double GetData()
    {
        return ::XYZGetData(this->hxyz); // XYZGetData 需要 1 秒执行
    }

    ~XYZConnection()
    {
        if (hxyz)
        {
            ::XYZDisconnect(hxyz);
            hxyz = 0;
        }
    }

    !XYZConnection()
    {
        System::Console::WriteLine("现在进入终结器！");
        if (hxyz)
            ::XYZDisconnect(hxyz);
    }
};
```

下面是一个会导致终结时机问题的客户端应用程序。该程序创建一个线程，该线程休眠 1/2 秒，然后触发一次垃圾回收。

在线程休眠期间，创建了一个`XYZConnection`包装类的实例，并调用了`GetData`。

```cpp
// ManagedClient2.cpp
// 使用 "CL /clr ManagedClient2.cpp" 编译
#using "ManagedWrapper2.dll"
using namespace System;
using namespace System::Threading;

void ThreadMain()
{
    // 假装做一些工作
    Thread::Sleep(500);
    // 假设下一个操作意外触发了垃圾回收
    GC::Collect();
}

int main()
{
    // 为了演示时机问题，启动另一个线程，该线程在半秒后触发 GC
    Thread t(gcnew ThreadStart(&ThreadMain));
    t.Start();

    XYZConnection^ cn = gcnew XYZConnection();
    // 在一秒结束前调用 cn->GetData()
    // （记住 XYZGetData 运行大约需要 1 秒）
    double data = cn->GetData();
    System::Console::WriteLine("返回的数据: {0}", data);

    // 确保线程在释放对象前已完成
    t.Join();
}
```

请注意，在此应用程序中，程序员没有释放`XYZConnection`对象。

这意味着终结器负责清理本机资源。此应用程序的问题在于终结器被过早调用。程序的输出如下所示：

```
processing XYZConnect
processing XYZGetData
...假装做一些工作...
现在进入终结器！
processing XYZDisconnect
finished processing XYZGetData
返回的数据: 42
```

如输出所示，终结器在本机工作函数`XYZGetData`正在使用句柄时调用了本机清理函数`XYZDisconnect`。在这种情况下，终结器被过早调用了。

这种时机问题的发生是因为 JIT 编译器对栈上的根引用进行了优化。在`main`中，调用了包装类的`GetData`方法：`double data = cn->GetData();`

为了调用此函数，`cn`变量作为函数调用的`this`跟踪句柄参数被传递。参数传递后，`cn`变量不再被使用。因此，`cn`不再是根引用。现在，对`XYZConnection`对象的唯一根引用是`GetData`函数的`this`参数：

```cpp
double GetData()
{
    return ::XYZGetData(this->hxyz);
}
```

在`GetData`中，最后一个根引用被用来获取本机句柄。之后，它就不再被使用了。因此，当调用`XYZGetData`时，`this`参数不再是根引用。当`XYZGetData`执行期间发生垃圾回收时，该对象将被过早终结。示例程序通过在`XYZGetData`返回之前从第二个线程触发垃圾回收来强制出现此问题场景。为了实现这一点，`XYZGetData`在返回前休眠 1 秒，而第二个线程在调用`GC::Collect`之前只等待了 1/2 秒。

## 防止对象在 P/Invoke 调用期间被终结

如果你使用链接器标志`/ASSEMBLYDEBUG`构建类库，则可以确保函数栈帧的所有引用变量在函数返回之前都被视为根引用。虽然这可以解决问题，但它也会关闭这个强大的优化。

作为一种更细粒度的替代方案，你可以确保`this`指针在本机函数调用返回之前保持为根引用。为此，该函数可以实现如下：

```cpp
double GetData()
{
    double retVal = ::XYZGetData((HXYZ)this->hxyz);
    DoNothing(this);
    return retVal;
}
```

由于 `DoNothing` 是在 P/Invoke 函数之后以 `this` 跟踪句柄作为参数调用的，因此 `GetData` 的 `this` 参数将在 P/Invoke 函数返回之前保持为根引用。辅助函数 `DoNothing` 可以实现如下：

```cpp
[System::Runtime::CompilerServices::MethodImpl(
System::Runtime::CompilerServices::MethodImplOptions::NoInlining)]
void DoNothing(System::Object^ obj)
{
}
```

这里使用的 `MethodImplAttribute` 确保 JIT 编译器不会内联这个空函数——否则生成的 IL 代码将与之前相同，并且函数调用将没有效果。

幸运的是，没有必要手动实现该函数，因为它已经存在了。它叫做 `GC::KeepAlive`。下面的 `GetData` 实现展示了如何使用此函数：

```cpp
double GetData()
{
    double retVal = ::XYZGetData((HXYZ)this->hxyz);
    GC::KeepAlive(this);
    return retVal;
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**266**

当析构函数调用 `XYZDisconnect` 时，也可能发生终结时机问题。因此，析构函数也应该被修改。

```cpp
~XYZConnection()
{
    if (hxyz)
    {
        ::XYZDisconnect(hxyz);
        hxyz = 0;
    }
    GC::KeepAlive(this);
}
```

## 终结问题 2：图提升

另一个与终结相关的问题被称为*图提升问题*。要理解这个问题，你需要细化对垃圾回收过程的理解。如前所述，GC 必须遍历所有根引用以确定可删除的对象。应用程序不再需要那些无法通过根引用访问的对象。

然而，这些对象可能需要被终结。所有实现了终结器且未抑制终结的对象最终都会进入一个特殊的队列——称为可到达终结队列。终结线程负责为此队列中的所有条目调用终结器。

每个需要终结处理的对象，在其终结器被调用之前，其内存不得被回收。此外，需要被终结的对象可能持有对其他对象的引用。终结器也可能使用这些引用。这意味着终结可达队列中的引用必须像根引用一样被对待。整个以可终结对象为根的对象图在终结器完成之前都是可达的。即使终结器没有调用这些对象，它们的内存也无法被回收，直到终结器完成，并且后续的垃圾回收检测到这些对象不再可达。

这一事实被称为**图提升问题**。

为了避免可终结对象中的图提升问题，建议将终结逻辑隔离到一个单独的类中。此类唯一的字段应是指向原生资源的引用。在此处的示例中，这个字段就是 `HXYZ` 句柄。以下代码展示了这样一个句柄包装类：

```cpp
// ManagedWrapper3.cpp
// 使用 "CL /LD /clr ManagedWrapper3.cpp" 编译
// + "MT /outputresource:ManagedWrapper3.dll;#2 " （接下一行）
// "/manifest: ManagedWrapper3.dll.manifest"
#include "XYZ.h"
#pragma comment(lib, "XYZLib.lib")
#include <windows.h>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**267**

```cpp
using namespace System;

ref class XYZHandle
{
    HXYZ hxyz;
public:
    property HXYZ Handle
    {
        HXYZ get()
        {
            return this->hxyz;
        }
        void set (HXYZ handle)
        {
            if (this->hxyz)
                throw gcnew System::InvalidOperationException();
            this->hxyz = handle;
        }
    }

    ~XYZHandle()
    {
        if (hxyz)
        {
            ::XYZDisconnect(hxyz);
            hxyz = 0;
        }
        GC::KeepAlive(this);
    }

    !XYZHandle()
    {
        if (this->hxyz)
            ::XYZDisconnect(this->hxyz);
        this->hxyz = 0;
    }
};

// ... 稍后提供 XYZConnection 的定义 ...
```

句柄包装类提供了一个 `Handle` 属性来分配和检索包装的句柄，一个用于常规清理的析构函数，以及一个用于最后机会清理的终结器。由于句柄包装器的终结器确保了句柄的最后机会清理，`XYZConnection` 类不再需要终结器。以下代码展示了如何使用 `XYZHandle` 类实现 `XYZConnection`：

```cpp
// managedWrapper3.cpp
// ... 前面展示的 XYZHandle 定义 ...

public ref class XYZConnection
{
    [www.it-ebooks.info](http://www.it-ebooks.info/)
```

**268**

```cpp
    XYZHandle xyzHandle;
    // 隐式解引用变量 => 生成析构代码
    // ... 此处引用的其他对象不受图提升问题影响 ...

public:
    XYZConnection()
    {
        xyzHandle.Handle = ::XYZConnect();
    }

    double GetData()
    {
        HXYZ h = this->xyzHandle.Handle;
        if (h == 0)
            throw gcnew ObjectDisposedException("XYZConnection");
        double retVal = ::XYZGetData(h);
        GC::KeepAlive(this);
        return retVal;
    }
};
```

## 终结优先级

如前所述，在终结器中调用一个可终结对象是非法的，因为该可终结对象可能已经被终结。你不能对对象被终结的顺序做出假设——但有一个例外。

在命名空间 `System::Runtime::ConstrainedExecution` 中，有一个特殊的基类叫做 `CriticalFinalizerObject`。从 `CriticalFinalizerObject` 派生的类的终结器保证在*所有*非派生自该基类的类的终结器*之后*被调用。这为终结限制留出了一点改进空间。在非关键终结器中，调用其他具有非关键终结器的对象仍然是非法的，但调用派生自 `CriticalFinalizerObject` 的类型的实例是*合法*的。

`System::IO::FileStream` 类使用了这一改进。为了包装原生文件句柄，`FileStream` 使用了一个派生自 `CriticalFinalizerObject` 的句柄包装类。在这个句柄包装类的关键终结器中，文件句柄被关闭。在 `FileStream` 的非关键终结器中，缓存的数据被刷新到包装的文件中。为了刷新缓存数据，需要文件句柄。为了传递文件句柄，`FileStream` 的终结器使用了句柄包装类。由于句柄包装类具有关键终结器，`FileStream` 的终结器被允许使用句柄包装类，并且文件句柄将在 `FileStream` 的非关键终结器刷新缓存数据*之后*被关闭。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**269**

## 终结问题 3：异步异常

对于许多用例来说，到目前为止讨论的清理逻辑已经足够。正如我将在下一节中解释的那样，仍然存在资源泄漏的小可能性，但除非你的应用程序具有非常高的可靠性和可用性要求，否则这些情况可以忽略。特别是，如果你能够承受在资源泄漏时关闭并重启应用程序，并且你包装的资源在进程关闭时自动清理，那么你可以忽略以下讨论。然而，如果你实现的包装库用于具有高可用性和可靠性要求的服务器应用程序，那么关闭进程并重启应用程序是不可行的。

在某些场景下，到目前为止实现的包装类和句柄类无法对原生资源执行最后机会清理。这些清理问题是由异步异常引起的。程序员在 .NET 开发中遇到的大多数异常都是同步异常。同步异常由线程执行的操作以及线程中调用的方法引起。例如，为 `safe_cast` 操作发出的 IL 指令 `castclass` 可能会抛出 `System::InvalidCastException`，而对 `System::Console::WriteLine` 的调用可能会抛出 `System::FormatException`。同步异常通常会在函数的文档中提到。与此相反，异步异常可以在任何指令处抛出。可以异步抛出的异常包括：

• `System::StackOverflowException`

• `System::OutOfMemoryException`

• `System::ExecutionEngineException`

对于许多应用程序来说，对这些异常的最佳反应是关闭进程并重启应用程序。进程关闭通常会清理原生资源，因此通常不需要特殊处理这些异常。事实上，CLR 的默认行为是在此类异常后关闭进程。

# 异步异常与资源管理

然而，有些服务器产品不允许关闭进程。对于 SQL Server 2005 尤其如此，因为重启数据库服务器是一项极其昂贵的操作。SQL Server 2005 允许用托管代码实现存储过程。SQL Server 进程不会因为异步异常而关闭，而是能够处理像堆栈溢出这样的危急情况，从而使进程能够存活；只有堆栈溢出的线程以及为同一数据库执行代码的其他线程需要被终止。未来，很可能会有更多具有类似行为的服务器产品。

对于能够从堆栈溢出等危急情况中存活的服务器产品，资源处理必须更加小心，因为异步异常可能导致资源泄漏。包装类 `XYZConnection` 的构造函数可能因异步异常导致资源泄漏：

```cpp
XYZConnection()
{
    xyzHandle.Handle = ::XYZConnect();
}
```

当调用原生 `XYZConnect` 函数之后、返回的句柄被赋值给 `Handle` 属性之前，如果抛出了异步异常，资源会被正确分配，但句柄并未存储在包装器对象中。因此，包装器类的终结器无法使用此句柄进行清理。

析构函数中也可能出现类似问题：

```cpp
~XYZHandle()
{
    if (hxyz)
    {
        ::XYZDisconnect(hxyz);
        hxyz = 0;
    }
    GC::KeepAlive(this);
}
```

当调用 `XYZDisconnect` 之后、将 0 赋值给 `hxyz` 之前抛出了异步异常，后续的 `Dispose` 调用可能导致双重清理。如果使用基于 `InterlockedExchangePointer` 的线程安全变体，则很可能最终导致资源泄漏而非双重清理。

为避免这些关键阶段出现异步异常，CLR 2.0 版本提供了一组非常特殊的特性。每个特性针对不同类型的异步异常，后续章节将逐一讨论。

## ThreadAbortException

一种典型的异步异常是 `System::Threading::ThreadAbortException`，它被抛出以中止线程。线程被中止最明显的方式是调用 `Thread.Abort` API。

CLR 2.0 版本保证 `ThreadAbortException` *不会*在 `catch` 或 `finally` 块内抛出。此特性可防止错误处理和清理代码被粗暴中断。若要确保在分配原生资源的原生调用与将原生句柄存储到包装器类之间不会抛出 `ThreadAbortException`，可以修改代码，使这两个操作都在 `finally` 块内执行。以下代码解决了该问题：

```cpp
XYZConnection()
{
    try {}
    finally
    {
        xyzHandle.Handle = ::XYZConnect();
    }
}
```

以非常类似的方式，可以实现关闭逻辑：

```cpp
~XYZHandle()
{
    try {}
    finally
    {
        if (hxyz)
        {
            ::XYZDisconnect(hxyz);
            hxyz = 0;
        }
    }
    GC::KeepAlive(this);
}
```

有人可能会批评这段代码滥用了众所周知的语言构造，但在这种场景下使用 `try...finally` 是官方推荐的可靠资源清理模式的一部分。以下解释通过讨论前面提到的其他异步异常，完善了对该模式的讨论。

## StackOverflowException

对可靠资源管理而言，第二种重要的异步异常是 `System::StackOverflowException`。CLR 中的托管栈严重依赖于原生栈。推入托管栈的元素要么存在于原生栈上，要么存在于处理器寄存器中。`System::StackOverflowException` 由原生栈溢出异常引发，这是一种 Win32 SEH 异常，异常代码为 `EXCEPTION_STACK_OVERFLOW`（=0xC00000FD）。

栈溢出异常可能极难妥善处理，因为栈空间不足导致几乎没有应对选项。调用函数意味着将所有参数和返回地址推入刚刚耗尽空间的栈上。栈溢出后，此类操作很可能会失败。

在以下资源分配代码中，栈溢出实际上可能发生在原生函数被调用之后、但句柄属性的属性设置器完成其工作之前：

```cpp
XYZConnection()
{
    try {}
    finally
    {
        xyzHandle.Handle = ::XYZConnect();
    }
}
```

CLR 2.0 版本并未提供处理 `StackOverflowException` 的智能特性，而是提供了一种尝试预测栈空间不足的功能，以便在*实际开始执行关键代码之前*抛出 `StackOverflowException`。为此，代码可以修改如下：

```cpp
XYZConnection()
{
    using System::Runtime::CompilerServices::RuntimeHelpers;
    RuntimeHelpers::PrepareConstrainedRegions();
    try {}
    finally
    {
        xyzHandle.Handle = ::XYZConnect();
    }
}
```

同样的方法也可用于 `XYZHandle` 类中的清理代码：

```cpp
~XYZHandle()
{
    using System::Runtime::CompilerServices::RuntimeHelpers;
    RuntimeHelpers::PrepareConstrainedRegions();
    try {}
    finally
    {
        if (hxyz)
        {
            ::XYZDisconnect(hxyz);
            hxyz = 0;
        }
    }
    GC::KeepAlive(this);
}
```

这里使用的模式称为*约束执行区域*（CER）。CER 是在 `finally` 块中实现的一段代码，该 `finally` 块跟随一个以调用 `RuntimeHelpers::PrepareConstrainedRegions` 为前缀的 `try` 块。

从命名空间名称 `System::Runtime::CompilerServices` 可以推断，CLR 开发者的意图是 .NET 语言应将此构造隐藏在更友好的语言特性之后。未来版本的 C++/CLI 编译器有望允许编写以下代码：

```cpp
// Visual C++ 2005 不支持，但希望在后续版本中支持 __declspec(constrained)
XYZConnection()
{
    xyzHandle.Handle = ::XYZConnect();
}
```

在当前版本的 C++/CLI 以及 C# 中，显式调用 `RuntimeHelpers::PrepareConstrainedRegions` 和 `try...finally` 块对于降低关键阶段发生栈溢出的可能性是必要的。然而，`RuntimeHelpers::PrepareConstrainedRegions` 确实有其局限性。由于托管栈是基于原生栈实现的，在执行原生函数 `XYZConnect` 期间发生的栈溢出最终会表现为托管 `StackOverflowException`。`RuntimeHelpers::PrepareConstrainedRegions` 无法确定调用原生 `XYZConnect` 函数所需的栈空间。为了将原生函数纳入考量，`RuntimeHelpers::PrepareConstrainedRegions` 只能猜测一个值。

## OutOfMemoryException

另一种需要关注的异步异常是 `System::OutOfMemoryException`。乍一看，`OutOfMemoryException` 似乎根本不是异步异常，因为根据官方 MSDN 文档，`OutOfMemoryException` 可以由 IL 指令 `newobj`、`newarr` 和 `box` 抛出。

显然，`gcnew` 操作（会转换为 IL 指令 `newobj` 或 `newarr`）可能导致 `OutOfMemoryException`。装箱也可能导致 `OutOfMemoryException`，因为每次对值进行装箱时，都会在 GC 堆上实例化一个新对象。在所有这些情况下，`OutOfMemoryException` 并非异步抛出，而是作为正常执行流程的结果抛出。

然而，根据 Stephen Toub 在 MSDN 文章“Keep Your Code Running with the Reliability Features of the .NET Framework”（http://msdn.microsoft.com/msdnmag/issues/05/10/Reliability）中的说法，`OutOfMemoryException` 也可能在异步场景中抛出。Toub 写道：“当尝试为进程获取更多内存，但没有足够的连续内存满足需求时，会抛出 `OutOfMemoryException`……首次调用引用某个类型的方法会导致相关程序集被延迟加载到内存中，从而需要分配内存。执行之前未执行过的方法需要对该方法进行实时（JIT）编译，这需要分配内存来存储生成的代码和相关的运行时数据结构。”

根据 BCL 团队博客（http://blogs.msdn.com/bclteam/archive/2005/06/14/429181.aspx）上 Brian Grunkemeyer 的说法，“CER 会被预先准备，这意味着当我们看到一个 CER 时，我们会急切地对其静态可发现的调用图中的任何代码进行 JIT 编译。”这意味着由 JIT 编译引起的 `OutOfMemoryException` 可能在 CER *之前*被抛出。

我在此处使用“可能被抛出”这一谨慎措辞的原因是，当准备 CER 时，只有静态可发现的调用图才能被 JIT 编译。在 CER 内调用的虚方法不属于静态可发现的调用图。当托管函数调用一个会回调到托管代码的本机函数时，该托管回调函数也不属于静态可发现的调用图。

如果你意识到存在来自本机代码的此类回调，可以使用辅助函数 `RuntimeHelpers::PrepareMethod`。如果你想准备一个在 CER 期间调用的虚函数，以便在 CER 开始前 JIT 编译其最派生重写，也可以使用 `PrepareMethod`。与 `PrepareMethod` 类似，还有一个 `PrepareDelegate` 函数，你必须使用它来确保委托的目标在 CER 开始前已被 JIT 编译。

即使你使用了 `PrepareMethod`、`PrepareDelegate` 和 `PrepareConstrainedRegions`，在托管堆上分配内存仍可能导致 `OutOfMemoryException`。运行时在阻止抛出 `OutOfMemoryException` 方面能做的事情并不多。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**274**

程序员有责任防止在 CER 中进行内存分配。在 CER 中明确禁止若干操作。这些操作包括：

• 使用 `gcnew`，因为它会产生 `newobj` 和 `newarr` IL 指令。

• 装箱。

• 通过 `Monitor.Enter` 或 `msclr::lock` 获取 CLR 特定的基于对象的线程锁。进入此类锁可能会导致分配新的锁结构。

• CAS 检查。

• 通过称为透明代理的特殊代理对象调用 .NET 对象。

在 CLR 和 C++/CLI 语言的当前版本中，这些约束仅仅是指导原则。运行时和编译器都不会检查某个方法是否确实按照 CER 的限制来实现。

### ExecutionEngineException

最后，`System::ExecutionEngineException` 类型的异常可以被异步抛出。MSDN 对此异常的描述如下：“执行引擎错误是绝不应发生的致命错误。此类错误主要在执行引擎已损坏或数据丢失时发生。系统可以在任何时候抛出此异常”（参见 http://msdn.microsoft.com/library/default.asp?url=/library/en-us/cpref/html/frlrfsystemexecutionengineexceptionclasstopic.asp）。

提及此异常也很有必要，因为它展示了 .NET 可靠性功能的自然极限。像 SQL Server 2005 这样复杂的服务器产品可以提供一定程度的自我修复能力。例如，当托管存储过程的执行导致堆栈溢出时，服务器进程本身以及来自其他数据库的所有托管存储过程仍保持完好。只有导致问题的应用程序部分需要被关闭。

这些自我修复能力基于 CLR。当 CLR 本身处于不良状态时，你无疑已经达到了所有这些能力的极限。因此，你只能接受 `ExecutionEngineException` 可能被抛出这一事实。没有合理的方法来处理它。然而，却有合理的方法来避免它。大多数 `ExecutionEngineException` 的情况并非由 CLR 本身引起，而是由本机代码非法修改运行时的内部状态或托管堆上的内存所致。为了避免这些非法操作，请仅在真正需要时，才在像 SQL Server 2005 这样的服务器产品中执行不安全代码。

### SafeHandle

有一个名为 `SafeHandle` 的辅助类，它允许你利用到目前为止讨论的所有可靠性特性。`SafeHandle` 是一个抽象类，可用于编写包装类。以下代码展示了如何修改前面示例中的 `XYZHandle` 类：

```cpp
// ManagedWrapper4.cpp

// 使用 "CL /LD /clr ManagedWrapper4.cpp" 构建
// + "MT /outputresource:ManagedWrapper4.dll;#2 " （续下一行）
// "/manifest: ManagedWrapper4.dll.manifest"
#include "XYZ.h"
#pragma comment(lib, "XYZLib.lib")

using namespace System;
using namespace System::Runtime::InteropServices;
using namespace System::Runtime::CompilerServices;
using namespace System::Runtime::ConstrainedExecution;

private ref class XYZHandle : SafeHandle
{
public:
    XYZHandle() : SafeHandle(IntPtr::Zero, true)
    {}

    property virtual bool IsInvalid
    {
        bool get() override
        {
            return SafeHandle::handle == IntPtr::Zero;
        }
    }

    // 此函数是在 CER 内调用的重写
    [ReliabilityContract(Consistency::WillNotCorruptState, Cer::Success)]
    virtual bool ReleaseHandle() override
    {
        ::XYZDisconnect(SafeHandle::handle.ToPointer());
        return true;
    }
};
```

与 `DllImportAttribute` 类似，`SafeHandle` 类定义在命名空间 `System::Runtime::InteropServices` 中。这两个类型都定义在此命名空间中并非偶然——`SafeHandle` 的功能是通过自定义 P/Invoke 封送处理实现的。这意味着你必须自己编写 P/Invoke 函数，而不是依赖 C++/CLI 编译器和链接器为你创建这些函数。这是一项额外的工作，但由于 C++/CLI 能够在托管代码中使用本机类型，因此在 C++/CLI 中比在其他 .NET 语言中工作量要少得多。你可以通过修改普通的 C 和 C++ 函数声明来编写此 P/Invoke 函数。编写 `XYZConnection` 类需要为 `XYZConnect` 和 `XYZGetData` 提供 P/Invoke 函数：

```cpp
extern "C" __declspec(dllimport)
HXYZ XYZConnect();

extern "C" __declspec(dllimport)
double XYZGetData(HXYZ hxyz);
```

在 P/Invoke 函数中，`extern "C"` 链接修饰符既不允许也不必要。在 C++ 中，它用于确保全局函数可以从 C 代码调用。当从 P/Invoke 函数生成托管到非托管转换时，JIT 编译器会自动在目标 DLL 中查找没有名称修饰的函数。

你可以通过将带有目标 DLL 名称的 `DllImportAttribute` 应用于 P/Invoke 函数来替换 `__declspec(dllimport)` 规范。

```cpp
[DllImport("XYZLib.dll")]
... 函数声明在此处 ...
```

启用 `SafeHandle` 功能的关键是将本机句柄类型替换为 `XYZHandle^`——一个指向 `SafeHandle` 派生句柄类的跟踪句柄。为了避免与本机 API 中的全局函数发生命名冲突，`P/Invoke` 函数被定义为本机类的私有静态成员函数：

```cpp
public ref class XYZConnection
{
    [DllImport("XYZLib.dll")]
    static XYZHandle^ XYZConnect();

    [DllImport("XYZLib.dll")]
    static double XYZGetData(XYZHandle^ xyzHandle);

    // ... 类的其余定义 ...
};
```

这里定义的两个 `P/Invoke` 函数提供了自定义封送处理。`XYZConnect` 返回一个 `XYZHandle^`。此函数的托管到非托管转换执行以下几个步骤：

1.  它创建一个新的 `XYZHandle` 实例。此实例稍后将作为返回值传递给托管调用方。
2.  它启动一个 `CER`。
3.  在此 `CER` 中，它调用本机函数。
4.  在此 `CER` 中，它将返回的句柄分配给步骤 1 中创建的 `XYZHandle` 对象。
5.  它完成 `CER`。

函数 `XYZGetData` 的托管到非托管转换不需要启动 `CER`，因为它不会将本机句柄分配给 `XYZHandle` 对象。相反，它只是将 `XYZHandle^` 参数封送为本机 `HXYZ` 类型。

以下代码显示了完整的类定义。请注意，构造函数通过调用 `P/Invoke` 函数 `XYZConnect` 来初始化 `xyzHandle` 字段。

```cpp
// ManagedWrapper4.cpp
// ... 前面显示的 XYZHandle 定义 ...
public ref class XYZConnection
{
    [DllImport("XYZLib.dll")]
    static XYZHandle^ XYZConnect();

    [DllImport("XYZLib.dll")]
    static double XYZGetData(XYZHandle^ xyzHandle);

    XYZHandle^ xyzHandle;

public:
    XYZConnection()
    {
        xyzHandle = XYZConnection::XYZConnect();
    }

    ~XYZConnection()
    {
        delete xyzHandle;
    }

    double GetData()
    {
        if (this->xyzHandle->IsInvalid)
            throw gcnew ObjectDisposedException("XYZConnection");
        return XYZConnection::XYZGetData(this->xyzHandle);
    }
};
```

有一个关于 `SafeHandle` 的重要限制你必须了解。`P/Invoke` 层会将 `SafeHandle` 派生类型封送为原生指针大小的原生句柄——在 32 位 `CLR` 上为 32 位，在 64 位 `CLR` 上为 64 位。如果被包装的原生 API 使用的句柄大小不同，则不得使用 `SafeHandle`。例如，Windows 事件跟踪 API 即使在 `Win32 API` 中也使用 64 位句柄。有关此 API 的更多信息，请查阅 `RegisterTraceGuids` 函数的文档。

如果你的包装库明确允许具有受限 `CAS` 权限的调用者（本书不涉及此内容），我强烈建议使用 `SafeHandle`，因为它可以避免一种特殊的攻击：句柄回收攻击。有关句柄回收攻击的更多信息，请参阅 `http://blogs.msdn.com/bclteam/archive/2006/06/23/644343.aspx` 和 `www.freepatentsonline.com/20060004805.html`。

## 总结

对于托管对象，对象销毁和内存回收是分离的。这从两个方面支持了可靠的代码。首先，访问已被销毁的托管对象不会破坏其他随机对象的状态；相反，它通常会引发一个定义明确的反应——`ObjectDisposedException`。第二个好处是，运行时可以在回收未销毁对象的内存之前调用终结器执行最后一次清理。这有助于确保非内存资源的可靠清理，但也可能成为陷阱的根源，例如终结时序竞态条件或图形提升问题。此外，对于像 `SQL Server 2005` 这样的长时间运行的服务器，普通的终结器通常不够可靠。为了进一步提高可靠性，`CLR 2.0` 版本引入了 `CER`（约束执行区域），确保约束代码区域不会被异步异常中断。避免这些陷阱并受益于 `CER` 的一种方法是使用 `SafeHandle` 基类。