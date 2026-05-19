# 第 3 章 编写简单的 .NET 应用程序

**本**章涵盖了理解后续章节解释所需的基础知识。我将向您介绍 FCL 中的几个基本类型，这些类型将在本书的不同上下文中使用。通过讨论作为 FCL 客户端的小型应用程序，本章还解释了如何将 C++/CLI 语言概念（如使用库、使用命名空间、异常处理和类型转换）用于托管世界中的常见任务，以及这些概念与其原生对应概念有何不同。

**引用程序集**

与本机库和 COM 服务器一样，程序集用于共享代码。允许您的 C++/CLI 代码使用另一个程序集需要执行某些步骤，这些步骤不同于将本机库和 COM 服务器提供给项目的方式。要理解这些差异及其背后的原因，有必要退一步，看看编译器是如何通过旧的代码共享方式来调用外部代码的。

使用本机库需要包含该库的头文件。头文件中的声明描述了库用户可用的类型和函数。对于 COM 服务器，一种类似的服务器描述通常驻留在类型库中。Visual C++ 为 C++ 语言提供了一个 Microsoft 特定的扩展，通常用于使这些信息对 C++ 编译器可用：

```cpp
#import "AComTypeLibrary.tlb"
```

头文件中的信息仅在编译时使用，而 COM 类型库中的信息也用于不同的运行时功能。基于类型库中的信息，COM 可以动态地为远程过程调用创建代理，并为脚本场景动态调用函数。由于需要运行时可用性，类型库通常嵌入在 COM 服务器中。`#import` 也可以从现有的 COM 服务器中提取类型库，如下所示：

```cpp
#import "AComServerWithAnEmbeddedTypeLibrary.dll"
```

对于 .NET 程序集，程序集本身及其内容的描述是程序集的强制性部分，而不是像 COM 中那样是可选的。在 .NET 中，这种描述被称为*元数据*。.NET 中的元数据是强制性的，因为垃圾回收等运行时服务需要它。大多数（但不是全部）元数据都绑定到由程序集定义的 .NET 类型。因此，术语*类型信息*通常用来代替元数据。在本书中，我将使用更全面的术语*元数据*，除非我确实是指仅描述**31** 类型的元数据。在这种情况下，我将使用更精确的术语*类型信息*。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**32**



类似于 `#import` 扩展，C++/CLI 提供了 `#using` 指令来引用 .NET 程序集。以下代码通过 `#using` 指令引用了程序集 `System.dll`：

```cpp
// referencingAssemblies1.cpp
// compile with "cl /clr:safe referencingAssemblies1.cpp"
#using <System.dll>
using namespace System;
int main()
{
    // System::Uri 定义在程序集 System.dll 中
    Uri^ uri = gcnew Uri("http://www.heege.net");
    Console::WriteLine(uri->Host); // 输出: "www.heege.net"
}
```

此示例使用了定义在程序集 `System.dll` 中的类型 `System::Uri`。如果没有 `#using` 指令，编译器会报错，提示使用了未定义的类型 `System::Uri`。要使用类型 `System::Console`，则不需要 `#using` 指令。`System::Console` 定义在一个名为 `mscorlib.dll` 的特殊程序集中。它定义了许多核心类型，如 `System::Object`，甚至包括托管基元类型。因此，C++/CLI 编译器会自动引用 `mscorlib`。

程序集名称与定义该程序集类型的命名空间名称之间没有强制关系。例如，`System.dll` 和 `mscorlib.dll` 都在命名空间 `System` 中定义类型。

如果您使用 make 文件或新的 MSBUILD 工具，或者从命令行构建简单的测试解决方案，您也可以通过 `/FU` 命令行开关来设置程序集引用，如下所示：

```cpp
// referencingAssemblies2.cpp
// compile with "cl /clr:safe **/FUSystem.dll** referencingAssemblies2.cpp"
// 无需 #using <System.dll>
using namespace System;
int main()
{
    Uri^ uri = gcnew System::Uri("http://www.heege.net");
    Console::WriteLine(uri->Host); // 输出: "www.heege.net"
}
```

**Visual Studio 中的程序集引用**

要在 Visual Studio 2005 项目中配置 `/FU` 编译器开关，您可以向项目添加程序集引用。这可以通过图 3-1 所示的对话框完成。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 4](img/index-47_1.jpg)

![Image 5](img/index-47_2.jpg)



**33**

**图 3-1.** *在 Visual Studio 项目中添加程序集引用*
您可以选择多种选项来定义程序集引用。**.NET** 选项卡显示了一个经常被引用的程序集列表。您可以通过注册表项 `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\.NETFramework\v2.0.50727\AssemblyFoldersEx` 的子项来配置此列表。**COM** 选项卡用于 COM 互操作性。通过**浏览**选项卡，您可以选择文件系统中的任何程序集。

**项目**选项卡使用非常频繁。从解决方案的项目列表中选择一个项目比浏览到程序集输出更方便，但这也有一些重要的副作用。项目引用会自动隐含项目依赖关系。引用项目隐式依赖于被引用的项目。因此，被引用的项目会在引用项目之前生成。

Visual Studio 中的程序集引用也可以具有影响生成后步骤的属性。图 3-2 显示了项目引用的默认属性。



**图 3-2.** *Visual Studio 中程序集引用的属性* 最重要的属性是“复制本地”。当此属性设置为 True 时，被引用的程序集将被复制到引用项目的输出目录中。此输出目录取决于当前为解决方案选择的配置。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**34**



当“复制本地”属性设置为 True 时，还会检查“复制本地依赖项”和“复制本地附属程序集”属性。“复制本地依赖项”属性可用于确保，连同被引用的程序集一起，引用程序集所依赖的所有非系统程序集也被复制到输出目录中。对于附属程序集（即包含特定语言资源的程序集），也可以指定相同的操作。

“在生成中使用”选项通常设置为 True。这意味着将使用命令行选项 `/FU`，以便可以在项目的源代码中使用程序集中定义的公共类型。如果此选项设置为 False，则在生成时将不会引用该程序集。仅当您将“复制本地”设置为 True 并打算动态加载程序集时，此设置才有意义。

**程序集与类型标识**

理解在其他项目中包含托管类型声明的头文件，并不能替代使用 `#using` 构造或 `/FU` 编译器开关来引用项目，这一点很重要。

在 C++ 中，类型通过其（命名空间限定的）类型名称来标识。托管类型则以一种更明确的方式标识。每个托管类型都通过其类型名称*以及*定义它的程序集来标识。由于 `System::Uri` 是在 `System.dll` 中定义的，其完整类型名称如下：

System.Uri, System, Version=2.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089

此类型名称称为程序集限定类型名称。它包含命名空间限定的类型名称 `System.Uri`（使用点号 [.] 作为命名空间分隔符），以及定义它的程序集的完整名称。如您所见，完整的程序集名称包含多个部分。这些将在第 4 章中讨论。到目前为止，认识到完整的 CTS 类型名称包含程序集名称就足够了。

托管类型的类型标识比本机类型的类型标识要强得多。即使不同程序集中的两个类型具有相同的命名空间限定名称，运行时也会将它们视为两个不同的类型。

这种精确的类型标识概念对于确保 .NET 的安全特性是必需的，但它也可能引起麻烦。作为 C++/CLI 程序员，您必须意识到托管类型的不同标识概念。如果您在项目中包含带有托管类型声明的头文件，编译器会期望这些类型在您的项目中定义，而不是在您想要引用的库中。仅当托管类型由实现该托管类型的同一项目中的源文件使用时，包含带有托管类型声明的头文件才有意义。告诉编译器有关其他库中托管类型的唯一方法是设置程序集引用，如前所述。

CTS 和 C++ 类型系统的不同类型标识概念对于本书后面的讨论也很重要，因此请记住这些信息——CTS 类型通过类型名称和程序集名称来标识，而 C++ 类型仅通过其类型名称来标识。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**35**

**避免命名冲突**

第 1 章总结了从 C 到 C++/CLI 的演变过程。在这个演变的所有不同阶段，都为类型、函数、模板、变量等引入了新名称。C++ 引入了命名空间的概念来避免命名冲突。CTS 出于同样的原因支持命名空间。C++/CLI 允许您使用您已经从 C++ 中熟悉的语言语法来管理 CTS 命名空间。

作为 C++/CLI 程序员，您很可能需要解决这些不同阶段名称之间的命名冲突。许多为 Windows 平台编写的 C++ 程序使用各种库，包括 C 运行时、STL、Win32 API、ATL 和 MFC。所有这些库都包含新名称。由于 FCL 也引入了大量新名称，命名冲突很容易发生。以下代码显示了一个简单的示例：

// namingTrouble.cpp

// 使用 "cl /c /clr namingTrouble.cpp" 编译

using namespace System;

#include <windows.h>

这个简单的源文件没有实现任何函数。它能编译通过吗？

嗯，如果答案如您所料，我还会问您这个问题吗？尝试使用注释中提到的命令行编译此文件，您会得到一些奇怪的错误，告诉您关于一个 `IServiceProvider` 类型的信息，而您从未在您的几行代码中编写过它。

由于您使用 `/clr` 编译，程序集 `mscorlib` 会被自动引用。`mscorlib` 程序集在 `System` 命名空间中定义了许多类型。`using` 声明允许您使用所有这些类型而无需命名空间限定符。接口 `System::IServiceProvider` 就是这些类型之一。如果您包含 `windows.h`（Win32 API 的标准头文件），则会声明许多新类型和函数。其中一种类型是 COM 接口 `IServiceProvider`。由于此类型未在 `System` 命名空间中声明，因此此类型声明本身不会导致命名冲突。但是，在此 COM 接口声明之后，其他几个声明依赖于类型名称 `IServiceProvider`。例如，有些方法在其签名中使用了 `IServiceProvider` 类型。由于在这种情况下类型名称 `IServiceProvider` 是不明确的，编译器会报错。

尽管这些编译器错误看起来非常令人困惑，但解决问题很容易。只需在包含 `windows.h` 之后编写 `using` 声明，如下所示：

// noNamingTrouble.cpp

// 使用 "cl /c /clr noNamingTrouble.cpp" 编译

#include <windows.h>

using namespace System;

由于在此示例中命名空间是在后面打开的，因此 `windows.h` 中的任何声明都不会导致命名冲突。为了最大限度地减少命名冲突的可能性，减少无需命名空间限定符即可看到的名称数量可能很有用。这可以通过两种方式实现。首先，您可以使用 `using` 声明而不是 `using` 指令。`using` 指令会引入一个命名空间的所有名称，而 `using` 声明仅引入一个特定的名称。其次，您只能在特定的作用域内引入新名称。以下代码通过结合这两种建议来防御性地引入新名称：

[www.it-ebooks.info](http://www.it-ebooks.info/)

**36**



// introducingNamesCarefully.cpp

// 使用 "cl /clr:safe introducingNamesCarefully.cpp" 编译

#using <System.dll>

int main()

{

// 作用域内的 using 声明，仅引入 System::Uri

using System::Uri;

// 作用域内的 using 声明，仅引入 System::Console

using System::Console;

Uri^ uri = gcnew Uri("http://www.heege.net");

Console::WriteLine(uri->Host); // 输出 www.heege.net

}

**命令行参数**

下一个示例应用程序简单地转储传递的命令行参数：

// dumpArgs.cpp

// 使用 "CL /clr dumpArgs.cpp" 构建

using namespace System;

int main(array<String^>^ args)

{

for (int i = 0; i < args->Length; ++i)

{

Console::WriteLine("Argument {0}: {1}", i, args[i]);

}

}

由于源文件是使用 `/clr` 编译的，入口点 `main` 是一个托管函数。托管的 `main` 可以通过托管的字符串数组参数接收命令行参数。



此处展示的应用程序会遍历参数数组并将其内容输出到控制台。这里使用的 `Console::WriteLine` 重载需要一个格式字符串和可变数量的参数。格式字符串 `"Argument {0}: {1}"` 包含两个不同的占位符。每个占位符都指定了一个索引，用于标识写在一对花括号中的参数。索引 0 指向格式字符串后的第一个参数，索引 1

指向下一个参数，依此类推。格式化后的输出字符串将包含格式化后的参数，而非占位符。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**37**

格式化参数可以通过调用参数的 `ToString` 方法来完成。然而，占位符也可以包含进一步的格式化信息。例如，占位符

`{0:X}` 指定格式字符串后的第一个参数应格式化为十六进制数，并使用大写字母作为十六进制数字。（有关此主题的更多信息，请在 MSDN 文档中搜索“复合格式化”。）**基于流的 IO**

大多数应用程序和组件需要从数据源读取字节或向数据源写入字节。为了简化此任务，FCL 为基于流的 IO 提供了丰富的支持。FCL 的 IO 功能的核心类型是抽象类 `System::IO::Stream`。表示不同介质的各种类都派生自 `Stream`。图 3-3 展示了其中的一部分。

**图 3-3.** *FCL 中的流*

派生自 `Stream` 的类包括：用于文件 IO 操作的 `System::IO::FileStream`、用于对托管字节数组进行基于流访问的 `System::IO::MemoryStream`、用于通过托管 API 访问连续非托管内存范围的 `System::IO::UnmanagedMemoryStream`，以及用于基于网络的 IO 操作的 `System::Net::NetworkStream`。

其他流实现提供了额外的功能（例如，命名空间 `System::IO::Compression` 中的 `GZipStream` 可用于在任何底层流中对数据进行压缩存储）。

所有具体的流实现都提供了允许你指定底层介质的构造函数。例如，以下代码使用一个期望文本文件名的构造函数实例化了 `FileStream`：

`FileStream^ fs = gcnew FileStream("SampleFile.txt", FileMode::Open);` 这里传递的第二个构造函数参数指定了该名称的文件应该存在。如果不存在，则会抛出异常。`FileMode` 枚举提供了各种替代标志。例如，`FileMode::OpenOrCreate` 确保如果文件不存在，则创建新实例，而不是抛出异常。

要确定流中的字节数，可以使用成员 `Stream::Length`：

`int bytesInFile = fs->Length;`

根据具体的流类型，流的能力可能有所不同。

例如，`NetworkStream` 不支持检索流的长度或重新定位流的内部游标（`Seek`）。尝试使用这些成员将导致 `System::NotSupportedException`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**38**



流支持使用 `System::Byte`（或等效的原生类型名称 `unsigned char`）或 `System::Byte` 的托管数组进行 IO 操作。例如，`FileStream` 的全部内容可以写入一个字节数组：

`array<Byte>^ bytes = gcnew array<Byte>(bytesInFile);`

`// 将整个文件内容写入字节数组，从位置 0 开始`

`fs->Read(bytes, 0, bytesInFile);`

要从字节数组中获取字符串，需要知道文件的文本是如何编码为字节的。FCL 提供了不同的编码器实现。如果可以假设是简单的 ASCII 编码，以下代码提供了一种简单的解码方式：`String^ textInFile = Encoding::ASCII->GetString(bytes);` **文本 IO**

为了简化从不同源读取文本的操作，FCL 提供了抽象类 `System::IO::TextReader`。此类提供了不同的读取文本的方法。其中最重要的是用于读取单行的 `ReadLine` 和用于读取流中所有剩余内容的 `ReadToEnd`。有两个具体的 `TextReader` 实现：`System::IO::StringReader`，可用于逐行读取多行 .NET 字符串；以及 `System::IO::StreamReader`，它使用流作为其源。

如图 3-4 所示，还有抽象类 `TextWriter` 以及用于将文本写入流或 `StringBuilder` 对象的具体类型。

**图 3-4.** *FCL 中的 TextReader 和 TextWriter 类*

具体的类 `StreamReader` 和 `StreamWriter` 尤其有用。`StreamReader` 自动解码从流中读取的字节，而 `StreamWriter` 则隐式编码要写入流的文本。两者默认都使用 UTF-8 编码，但你可以改用任何可用的文本编码器。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**39**

以下应用程序将命令行参数视为文本文件的名称，并将文件内容转储到控制台。为此，它使用了 `TextReader` 和 `TextWriter`。

```cpp
// dumpFiles.cpp
// 使用 "CL /clr:safe dumpFiles.cpp" 构建

using namespace System;
using namespace System::IO;

void DumpTextReader(TextReader^ tr, TextWriter^ tw);

int main(array<String^>^ args)
{
    for each (String^ arg in args)
    {
        StreamReader^ sr = gcnew StreamReader(arg);
        TextWriter^ tw = Console::Out;
        tw->WriteLine("File {0}", arg);
        DumpTextReader (sr, tw);
        sr->Close();
    }
}

void DumpTextReader (TextReader^ tr, TextWriter^ tw)
{
    String^ line;
    int iLine = 0;
    while ((line = tr->ReadLine()) != nullptr)
        tw->WriteLine("Line {0}: {1}", iLine++, line);
}
```

**读写二进制数据**

如果流应该包含二进制数据而不是文本，则可以使用另外两个辅助类。

要将原始类型序列化到 `Stream` 实例，`System::IO::BinaryWriter` 提供了 `Write` 函数的多个类型化重载。以下代码展示了如何使用此类：

```cpp
void WriteData(Stream^ strm, int i, double d)
{
    BinaryWriter^ writer = gcnew BinaryWriter(strm);
    writer->Write(i);
    writer->Write(d);
    writer->Close();
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**40**



要从流中读取原始数据类型，可以使用类型 `System::IO::BinaryReader`，它带有多个特定类型的读取器函数：

```cpp
void DumpData(Stream^ strm)
{
    BinaryReader^ reader = gcnew BinaryReader(strm);
    Console::WriteLine(reader->ReadInt32());
    Console::WriteLine(reader->ReadDouble());
    reader->Close();
}
```

**托管异常处理**

由于历史原因，许多原生库混合使用了多种错误报告策略。Win32 API 通过函数返回的 `HRESULT` 值或 `GetLastError` API 返回的错误代码来报告错误。许多 C++ 类库则改用 C++ 异常处理。

.NET 也有一个被广泛接受的异常处理基础设施。CLR、FCL 和第三方库使用托管异常来报告各种错误。

C++/CLI 的 `try...catch` 构造可用于处理 C++ 异常以及托管异常。托管异常是跟踪句柄。任何引用对象的跟踪句柄都可以作为托管异常抛出。此处显示的 `catch` 块捕获任何托管异常：

```cpp
catch (Object^ o)
{ /* ... */ }
```

然而，为了支持语言互操作性，CLR、FCL 和大多数其他类库只抛出类型为 `System::Exception^` 的异常，或派生自 `System::Exception` 的类的跟踪句柄。像 C# 2.0 和 VB .NET 2.0 这样的语言对不派生自 `System::Exception` 的异常支持有限，而这些语言的早期版本则根本不支持其他异常类型。



之前展示的文本文件转储应用程序只有在所有命令行参数都是未被其他进程锁定且当前用户可访问的文件路径时，才能成功运行。理论上，该应用程序甚至有可能写入控制台。例如，假设你将控制台输出重定向到一个文件，而你的硬盘空间不足，或者你已达到了硬盘配额。

在这些错误情况下，应用程序所使用的 FCL 类型会引发托管异常。前面的代码目前并未处理托管异常。未处理异常的默认行为是：将描述该异常的错误消息写入控制台的错误流，并在操作系统的事件日志中创建一个条目。

（如果你有兴趣重写此行为，请查阅 `AppDomain::UnhandledException` 的文档。）

`StreamReader` 的构造函数可能会引发 `System::IO::FileNotFoundException^`、`System::IO::PathNotFoundException^` 和 `System::IOException^` 类型的异常。`IOException^` 也可能由流写入器 `Console::Out` 引发。图 3-5 展示了这些异常类的继承树。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**41**

**图 3-5.** *托管异常*

基类 `System::Exception` 可以为你提供有用的信息：除了描述异常的简单文本消息外，你还可以从抛出异常的方法到处理异常的方法获取内部异常和调用堆栈。以下代码展示了如何使用这些信息：

```cpp
void ReportException(Exception^ exc)
{
    for (Exception^ exc2 = exc;
         exc2 != nullptr;
         exc2 = exc2->InnerException)
        Console::WriteLine(exc2->Message);
    Console::WriteLine("Stacktrace: {0}", exc->StackTrace);
}
```

扩展了 `System::Exception` 的 `System::SystemException` 类并未提供额外的功能。它仅用于将基类库中定义的异常类与其他异常类区分开来。

与原生 C++ 类似，C++/CLI 允许你使用不带操作数的 `throw` 语句重新抛出异常：

```cpp
try
{
    /* 受保护的块 */
}
catch (Exception^ exc)
{
    ... 在此处部分处理异常 ...
    throw;
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**42**



请注意，通过 `throw exc;` 重新抛出异常会导致信息丢失，因为在这种情况下，`StackTrace` 将从重新抛出异常的点开始，而不是从最初抛出异常的点开始。

**try...finally**

类似于 Visual C++ 对 Win32 结构化异常处理的支持，C++/CLI 具有 `try...finally` 构造，可用于确保资源的异常安全清理。

以下代码展示了如何以异常安全的方式调用 `StreamReader::Close`：

```cpp
StreamReader^ sr = gcnew StreamReader(arg);
try
{
    TextWriter^ tw = Console::Out;
    tw->WriteLine("File {0}", arg);
    DumpTextReader(sr, tw);
}
finally
{
    sr->Close();
}
```

此代码遵循一种常见的资源管理模式。资源通常被封装在对象中。例如，示例代码中的 `StreamReader` 对象封装了一个 `FileStream` 对象，而该对象又封装了通过调用操作系统 API 接收到的文件句柄。`FileStream` 对象的分配在 `StreamReader` 构造函数中完成。如果此资源分配失败，构造函数会抛出前面提到的异常之一。

如果没有抛出异常，则资源已成功分配。在这种情况下，即使稍后抛出异常，也应确保资源的清理。为了实现异常安全的清理，资源在紧接资源分配之后的 `try` 块中使用，而资源清理则在 `finally` 块中实现。

除了这种 `try...finally` 模式之外，C++/CLI 还提供了一种替代方案，用于确保资源的清理，该方案源自常见的 C++ 资源管理模式。

这种替代方案将在第 6 章中讨论。在某些情况下，即使这里提到的 `try...finally` 模式也可能导致资源泄漏。第 11 章将解释为什么会出现这种情况。

**Web 请求**

FCL 的许多功能都构建在流 IO API 之上。这些功能包括用于基于多态 URL 访问资源的 Web 请求 API。默认情况下，此 API 支持 HTTP、HTTPS 和 FTP 协议。为了以多态方式访问文件系统上的资源，也可以请求基于 `file://` 的 URL。此外，还可以将其他协议的自定义实现插入到此架构中。以下示例代码展示了如何通过此 API 请求资源：

```cpp
// UrlDumper.cpp
// 使用 "cl /clr:safe UrlDumper.cpp" 构建

[www.it-ebooks.info](http://www.it-ebooks.info/)



**43**

#using "System.dll"
using namespace System;
using namespace System::IO;
using namespace System::Net;

void DumpTextReader(TextReader^ tr, TextWriter^ tw);

int main(array<String^>^ args)
{
    for each (String^ url in args)
    {
        WebRequest^ req = WebRequest::Create(url);
        WebResponse^ rsp = req->GetResponse();
        DumpTextReader(gcnew StreamReader(rsp->GetResponseStream()), Console::Out);
        rsp->Close();
    }
}

void DumpTextReader(TextReader^ tr, TextWriter^ tw)
{
    String^ line;
    int iLine = 0;
    while ((line = tr->ReadLine()) != nullptr)
        tw->WriteLine("Line {0}: {1}", iLine++, line);
}
```

此代码使用了抽象类 `System::Net::WebRequest`。根据传入的 URL，`WebRequest::Create` 会返回 `FileWebRequest`、`HttpWebRequest` 或 `FtpWebRequest` 的新实例。抽象类 `WebRequest` 具有虚方法 `GetResponse`，该方法返回一个 `WebResponse^`。使用返回的响应对象，你可以检索有关响应的信息，例如内容类型和内容长度，以及包含请求字节的流。

`WebResponse` 也是一个抽象类型。根据 `WebRequest` 的具体类型，`GetResponse` 返回的 `WebResponse^` 引用的是 `FileWebResponse`、`HttpWebResponse` 或 `FtpWebResponse` 的实例。为了接收包含所请求资源的流，需要在响应对象上调用 `GetResponseStream`。之后，实例化一个 `StreamReader` 来操作响应流。

**强制转换托管类型**

如果你想找出 `WebRequest^` 变量引用的具体请求类型，可以使用 `dynamic_cast` 运算符，如下所示：

```cpp
WebRequest^ req = GetWebRequestFromSomeWhere();
if (**dynamic_cast<FtpWebRequest^>(req) != nullptr**)
    Console::WriteLine("该请求是一个 FTP 请求");
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**44**



动态转换执行运行时检查，如果被转换对象的类型不支持目标类型，则返回 `nullptr`。因此，前面的代码检查转换结果是否不为 `nullptr`，以确定转换是否成功。在此处显示的示例代码中，只需要找出表达式是否可以转换，而不需要成功转换的结果。与其他语言相比，C++/CLI 不支持为此需求提供额外的构造。例如，C# 有 `is` 运算符来找出表达式是否可以转换为给定类型。

```csharp
// 这是 C# 代码：
if ( req is FtpWebrequest )
    ... 变量 req 可以转换为 FtpWebRequest ...
```

尽管这个 C# 表达式看起来比等效的 C++/CLI 表达式更昂贵，但两种情况下生成的 IL 指令是相同的。

具体的 `WebRequest` 派生类不支持可用于创建新实例的公共构造函数。实例化一个 URL 的 `HttpWebRequest` 的唯一方法是调用 `WebRequest::Create`，并传入基于 HTTP 或 HTTPS 的 URL。



除了 `WebRequest` 的成员之外，`HttpWebRequest` 还提供了许多特定于 HTTP 协议的成员（例如，用于指定应执行 GET 还是 POST 请求）。要访问这些成员，必须将 `WebRequest::Create` 返回的 `WebResponse` 句柄向下转换为 `HttpWebRequest` 句柄。有多种方法可以实现这种向下转换。

如之前的示例所示，可以使用 `dynamic_cast`。如果输入为 `nullptr` 或转换不成功，`dynamic_cast` 将返回 `nullptr`。由于从上下文可以清楚地知道，当传入基于 HTTP 的 URL 时，`WebRequest::Create` 会返回一个指向 `HttpRequest` 实例的句柄，因此可以默默地省略对 `nullptr` 的检查。如果由于假设不成立而导致转换意外返回 `nullptr`，那么首次尝试通过该 `nullptr` 访问对象将导致 `NullReferenceException`。在这种情况下，无法从异常中推断出 `dynamic_cast` 返回 `nullptr` 是因为其输入是意外的 `nullptr`，还是因为其输入是意外的类型。`safe_cast` 可以清晰地区分这两种情况。以下代码展示了如何使用 `safe_cast`：

```cpp
WebRequest^ req = WebRequest::Create("http://www.heege.net");
HttpWebRequest^ httpReq = **safe_cast<HttpWebRequest^>(req)**;

// 在此处使用 HttpRequest 特定的成员
httpReq->AllowAutoRedirect = true;
```

当被转换的变量引用了错误类型的对象时，会抛出 `System::InvalidCastException^`。当转换运算符的输入意外为 `nullptr` 时，转换的结果也是 `nullptr`，并且尝试使用转换后的值将导致 `System::NullReferenceException`。

即使是古老的 C 风格转换也可以用于向下转换。对于跟踪句柄类型的转换，C 风格转换要么映射到 `safe_cast`，要么映射到 `safe_cast` 和 `const_cast`。

`safe_cast` 和 `dynamic_cast` 的相似之处在于它们都对输入对象执行运行时检查。这种运行时检查有助于确保错误的假设有明确的结果，但它们也意味着性能开销。如果您绝对确定转换会成功，可以使用 `static_cast` 代替 `safe_cast`。`static_cast` 省略了运行时检查，因此速度更快。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**45**

```cpp
WebRequest^ req = WebRequest::Create("http://www.heege.net");
HttpWebRequest^ httpReq = **static_cast<HttpWebRequest^>(req)**;

// 在此处使用 HttpRequest 特定的成员
httpReq->AllowAutoRedirect = true;
```

但是，如果您对不支持目标类型的对象使用 `static_cast` 进行向下转换，则转换的结果是未定义的。非法的 `static_cast` 造成的损害很容易破坏运行时的稳定性，进而破坏承载运行时的整个进程。由于静态向下转换也可能被用来绕过 .NET 安全系统，因此如果您使用 `/clr:safe` 生成可验证的 IL 代码，则不能使用它。

**托管调试帮助程序**

由于 `static_cast` 的危险性，在调试会话期间断言被转换的表达式是预期的类型可能会很有帮助。这可以通过本机断言或托管断言来完成。以下代码行使用本机头文件 `crtdbg.h` 中的 CRT 断言宏 `_ASSERT` 来实现这一点：

```cpp
_ASSERT(dynamic_cast<HttpWebRequest>(req) != nullptr);
```

对于托管断言，可以使用程序集 `System.dll` 中的 `System::Diagnostics::Debug` 类。它提供了某些用于调试的辅助函数。这些函数包括静态函数 `Assert` 的某些重载，以及其他用于调试目的的静态辅助函数，例如 `Fail`、`WriteLine` 和 `WriteLineIf`。这些函数的行为取决于已注册的跟踪侦听器。如果使用 `false` 表达式调用 `Assert`，或者调用了 `Fail`，则默认的跟踪侦听器会显示一个典型的断言对话框，并将输出写入调试窗口（通过 Win32 API `OutputDebugString`）或可配置的日志文件。

如果您熟悉其他 .NET 语言中的这些 API，则应注意这些函数在 C++/CLI 中的行为方式存在一个重要差异。前面提到的所有 `Debug` 函数都包含一种特殊的元数据（`Conditional("Debug")` 属性）。C# 和 VB .NET 等语言使用此信息仅在调试版本中发出调用这些方法的代码。发布版本将简单地忽略对这些方法的所有调用。C++/CLI 编译器会忽略此元数据。因此，`Debug` 函数在调试*和*发布版本中都会被调用。以前在其他 .NET 语言中使用 `Debug` 函数的开发人员很容易编写出在发布版本中包含意外断言的代码。为了避免意外的断言，C++/CLI 程序员必须使用 C++ 的条件编译功能。

```cpp
#if DEBUG
Debug::Assert(dynamic_cast<HttpWebRequest>(req) != nullptr);
#endif
```

请注意，如果您使用 Visual Studio 项目向导生成项目，则 `DEBUG` 宏会在调试版本中自动设置。作为替代方案，您也可以选择 `_DEBUG` 宏，如果使用 CRT 的调试版本，Visual C++ 编译器会自动设置该宏。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**46**



对 `Debug` 函数的调用可以通过如下所示的宏来简化：

```cpp
#if DEBUG
#define DEBUG_ASSERT(x) Debug::Assert(x);
#else
#define DEBUG_ASSERT(x)
#endif
```

**配置文件**

基于 XML 的配置文件是另一个基本的 .NET 概念。后续章节将解释如何使用配置文件来控制 CLR 的各个方面。在本章中，我将向您概述配置文件，并讨论如何使用它们来维护特定于应用程序的配置。

配置文件可以是计算机范围的，也可以是特定于应用程序的。如果您的 Windows 安装的系统目录是 `C:\WINDOWS`，则可以在一个特殊目录中找到计算机范围的配置文件：`C:\WINDOWS\Microsoft.NET\Framework\v2.0.50727\config`。（与安装无关的安装位置变体是 `%FrameworkDir%\%FrameworkVersion%\config`，其中 `FrameworkDir` 和 `FrameworkVersion` 是命令行宏，如果您使用 Visual Studio 2005 命令提示符，则会自动设置这些宏。）

应用程序配置文件的名称与应用程序的 `.exe` 文件相同，并加上扩展名 `.config`。对于 `UrlDumper.exe` 应用程序，配置文件将是 `UrlDumper.exe.config`。以下代码显示了一个应用程序配置文件：

```xml
<configuration>
  <runtime>
    <!-- CLR 特定设置放在此处 -->
  </runtime>
  <system.data>
    <!-- ADO.NET 特定设置放在此处 -->
  </system.data>
  <appSettings>
    <add key="URL" value="http://www.heege.net"/>
  </appSettings>
</configuration>
```

每个配置文件都以名为 `configuration` 的根元素开头。对于 CLR 特定的设置（例如，关于垃圾回收或程序集加载），有一个子元素 `runtime`。对于 FCL 的各个领域，`configuration` 还有其他特殊的子元素（例如，用于 ASP.NET 的 `system.web` 和用于 ADO.NET 的 `system.data`）。由于 .NET 配置基础结构是可插拔的，您可以轻松地实现对您自己的 `configuration` 子元素的支持。



如果你只需要一组名称/值对，可以使用 `appSettings` 元素。要读取上述配置文件中 URL 键的值，只需几行代码：

#using "System.dll"

#using "System.Configuration.dll"

[www.it-ebooks.info](http://www.it-ebooks.info/)



**47**

String^ GetUrlFromConfigFile()

{

using namespace System::Configuration;

return ConfigurationManager::AppSettings["URL"];

}

如果你使用 Visual Studio，可以向项目添加应用程序配置文件。从项目的上下文菜单中，可以选择“添加新项” ➤ “实用工具” ➤ “配置文件 (app.config)”。由于 .NET 期望的文件名为 < *MyApplication*>.exe.config，因此需要自定义生成步骤，以便在成功生成后将配置文件复制到目标目录。遗憾的是，Visual C++ 不会自动为你创建这些设置，但你可以轻松手动完成。为此，请打开 app.config 文件的项目属性。确保修改所有配置的项目设置。

在“常规”类别中，请确保以下设置：

• “从生成中排除”设置为“否”。

• “工具”设置为“自定义生成工具”。

在“自定义生成步骤”类别中，执行以下操作：

• 将“命令行”设置为 `type app.config > "$(TargetPath).config"`。

• 将“说明”设置为“更新目标的配置文件”。

• 将“输出”设置为 `(TargetPath).config`。

**总结**

本章涵盖了使用 C++/CLI 进行托管开发的多个不同方面。

其中包括 C++/CLI 语言的特性（例如各种强制转换选项和托管异常处理）以及 FCL 的特性（例如基于流的 IO、Web IO 和对配置文件的支持）。下一章将介绍 CLR 为你提供的各种运行时服务。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**此页故意留空*

[www.it-ebooks.info](http://www.it-ebooks.info/)

