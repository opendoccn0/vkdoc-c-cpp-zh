# 第 4 章 程序集、元数据和

运行时服务

**程**序集是 .NET 基础设施的一个基本抽象。基于 .NET 开发软件总是意味着要处理程序集。要使用项目外部定义的托管类型，必须引用定义所需类型的程序集。生成过程的目标也是一个程序集。在本章中，你将学习如何唯一标识程序集，以及运行时如何搜索程序集。

程序集是元数据的容器。一旦加载了程序集，运行时就可以使用这些元数据来提供运行时服务，例如垃圾回收和 JIT 编译。通过本章讨论的一个简单 API，你也可以使用程序集的元数据。访问元数据的 API 通常被称为*反射* API。通过反射 API 进行运行时元数据访问是托管代码可以为你提供的核心优势之一，因为它允许你实现自己的运行时服务。作为示例，本章讨论了一个用于对象序列化和反序列化的简单算法。

**程序集和元数据**

.NET 程序集可以定义为包含元数据、托管代码和托管资源的字节流¹。该字节流的格式是 PE 文件格式（Windows NT 及更高版本 Windows 操作系统上 DLL 和 EXE 文件的文件格式）的扩展。实际上，大多数程序集都存储为文件；然而，也可以将程序集存储在其他位置。例如，实现存储过程的程序集可以存储在 SQL Server 2005 数据库中。

前面提到的所有托管服务在运行时都需要元数据。因此，元数据是 .NET 程序集的一个基本且必需的组成部分。元数据会自动为程序集本身、所有托管函数、所有托管类型以及所有托管类型的成员生成。



1. 理论上，程序集可以由多个这样的字节流组成。在这种情况下，每个字节流被称为一个模块，而该程序集则被称为多模块程序集。然而，此功能极少使用；因此，本书中我只介绍单模块程序集。

**49**

[www.it-ebooks.info](http://www.it-ebooks.info/)

**50**



可以使用不同的工具来检查 .NET 程序集及其内容。最常用的两种工具是 ILDASM 和 Reflector。ILDASM 随 .NET Framework SDK 一起部署。

Reflector 是由 Lutz Roeder² 编写的一款工具。这两种工具都提供了以树形结构显示程序集内容的用户界面。对于以下代码的 ILDASM 输出，请参见图 4-1。

// SampleLib.cpp

// 使用以下命令构建："CL /LD /clr:safe SampleLib.cpp"

namespace MyNamespace

{

public ref class SampleClass

{

bool SampleField1;

int SampleField2;

public:

SampleClass()

: SampleField1(true), SampleField2(1234)

{}

void SampleMethod() {}

void StaticSampleMethod() {}

};

} // MyNamespace

ILDASM 和 Reflector 都具有值得在此提及的出色功能。

使用 ILDASM 的命令行参数 `/out: <输出文件>`，可以生成一个描述程序集所有托管方面的文本文件。如果你的 .NET 程序集仅包含托管方面，你可以使用名为 ILASM 的工具再次从该源代码生成程序集。这种反汇编、修改和重新编译的方法有时用于对工具生成的程序集进行微小更改。

Reflector 能够将托管代码逆向工程为不同的 .NET 语言。Reflector 是一个可插拔的应用程序；你可以为其添加对其他语言和其他基于元数据的工具的支持。此外，它通常比 ILDASM 更方便使用。例如，当托管代码在 Reflector 中显示时，托管代码各个元素的含义可以在工具提示中显示。此外，你还可以使用托管代码中的超链接轻松切换到代码中使用的类型或函数。

2. 可以从 Lutz Roeder 的网站 [www.aisto.com/roeder](http://www.aisto.com/roeder) 下载。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 6](img/index-65_1.jpg)



**51**

**图 4-1.** *ILDASM 中的 SampleLib.dll*

**程序集清单**

除了 MyNamespace.SampleClass 类型定义之外，图 4-1 还显示了一个清单。程序集清单是程序集必不可少且强制要求的部分。它包含所有程序集特定的元数据。这些元数据包括有关程序集标识、对其他程序集和其他文件的依赖关系的信息。以下是 SampleLib 程序集清单的 ILDASM 输出：

// 元数据版本：v2.0.50727

.assembly extern mscorlib

{

.publickeytoken = (B7 7A 5C 56 19 34 E0 89 ) // .z\V.4..

.hash = (CB 46 AC 1D E2 80 6F A3 04 89 AB BC 78 7C 66 17 // .F....o.....x|f.

C1 03 B6 06 )

.ver 2:0:0:0

}

.assembly SampleLib

{

.hash algorithm 0x00008004

.ver 0:0:0:0

}

.module SampleLib.dll

// MVID: {8F665591-E900-48AF-9994-7C34E334FF5D}

.imagebase 0x10000000

.file alignment 0x00000200

.stackreserve 0x00100000

.subsystem 0x0002 // WINDOWS_GUI

.corflags 0x00000001 // ILONLY

// Image base: 0x033C0000

[www.it-ebooks.info](http://www.it-ebooks.info/)

**52**



在此清单中，语句 `.assembly extern mscorlib` 及其花括号中的内容指定了 SampleLib.dll 在运行时需要 mscorlib 的 2.0.0.0 版本。语句 `.assembly SampleLib` 及其内容定义了 SampleLib 程序集的标识。

在本章稍后关于属性的部分，你将看到如何定义程序集标识的不同部分，包括版本号。`.assembly SampleLib` 之后的所有其他语句定义了程序集的更多方面。例如，这一行

.corflags 0x00000001 // ILONLY

定义了该程序集仅包含与平台无关的托管代码。

**元数据 API**



元数据不仅由运行时和元数据可视化工具（如 ILDASM 和 Reflector）使用，许多其他工具也会使用元数据。例如，Visual Studio 的托管类型 IntelliSense 功能之所以能够实现，正是因为 Visual Studio 能够读取项目所引用程序集的元数据。编译器也需要读取被引用程序集的元数据，以确保源代码中使用的类型和类型成员确实存在。如果你想实现一个元数据驱动的工具，你也需要访问元数据。

要使用 .NET 元数据，主要有两个反射 API。一个是基于原生（COM）的 API，称为*元数据非托管 API*。第二个替代方案是*托管反射 API*，它是 FCL 的一部分。在接下来的章节中，我将只关注托管反射 API，因为它几乎与元数据非托管 API 一样强大，而且使用起来要简单得多。

该 API 的大多数类型都来自 `System::Reflection` 命名空间。托管反射 API 的一个基本类型是 `System::Reflection::Assembly` 类，它代表一个已加载的程序集。要获取当前正在执行的代码所属程序集的句柄，可以调用静态函数 `Assembly::GetExecutingAssembly`。表达式 `AppDomain::CurrentDomain->GetAssemblies()` 返回一个数组，其中每个已加载的程序集对应一个元素。

除了静态元数据，`System::Reflection::Assembly` 还可以提供有关已加载程序集来源的信息。例如，`Location` 属性会告诉你程序集在文件系统中的位置。`CodeBase` 属性则返回加载该程序集的 URL。

这可能与位置不同，因为从 Web（例如，通过基于 HTTP 的代码库）加载的程序集会缓存在本地硬盘上。

在这种情况下，代码库是 URL，而位置是缓存程序集的路径。

`FullName` 属性返回一个包含程序集标识的字符串。以下代码将每个已加载程序集的 `FullName`、`CodeBase` 和 `Location` 属性的值写入控制台：

```cpp
// DumpAssemblyInfo.cpp

// build with "cl /clr:safe DumpAssemblyInfo.cpp"

#using "SampleLib.dll"

using namespace System;

using namespace System::Reflection;

[www.it-ebooks.info](http://www.it-ebooks.info/)



**53**

int main()

{

    MyNamespace::SampleClass^ obj = gcnew MyNamespace::SampleClass(); 
    for each(Assembly^ a in AppDomain::CurrentDomain->GetAssemblies())
    {
        Console::WriteLine(a->FullName);
        Console::WriteLine("\t" + a->CodeBase);
        Console::WriteLine("\t" + a->Location);
    }
}
```

如果你执行这段代码，应该会看到类似如下的输出：

```
mscorlib, Version=2.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089
    file:///C:/WINDOWS/Microsoft.NET/Framework/v2.0.50727/mscorlib.dll
    C:\WINDOWS\Microsoft.NET\Framework\v2.0.50727\mscorlib.dll
DumpAssemblyInfo, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null
    file:///C:/tests/DumpAssemblyInfo.exe
    C:\tests\DumpAssemblyInfo.exe
SampleLib, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null
    file:///C:/tests/SampleLib.DLL
    C:\tests\SampleLib.dll
```

**程序集标识**

上面的输出显示已加载了三个程序集。所有程序集都有一个标识（`FullName`），它由以下四个部分组成：

*   **简单名称**：简单名称是不带文件扩展名的程序集名称。（理论上，程序集的名称可能与文件名不同，但这里忽略这一点。）
*   **版本**：.NET 程序集内置了对版本控制的支持。因此，程序集名称的第二部分是版本号。它由四个不同的 16 位部分组成，分别称为主版本号、次版本号、内部版本号和修订号。在许多情况下，程序集的版本号可能与程序集加载相关。要指定程序集的版本号，需要在代码中添加如下一行：
    `[assembly: AssemblyVersionAttribute("1.0.0.0")];`
    在 Visual Studio 项目中，你会在名为 `AssemblyInfo.cpp` 的文件中找到这样一行。语法的细节将在后面讨论属性的上下文中介绍。
*   **区域性**：第三部分是区域性。.NET 程序集内置了对本地化的支持。区域性不等于 `neutral` 的程序集不应包含任何代码，而只应包含本地化资源。包含本地化资源的程序集称为*附属程序集*。有关附属程序集的更多信息，请查阅 MSDN 文档。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**54**



*   **公钥令牌**：程序集名称的第四部分称为公钥令牌。它可以是 `null` 或一个 64 位的十六进制数。在前面的示例输出中，`mscorlib.dll` 的公钥令牌是 `b77a5c561934e089`，而 `DumpAssemblyInfo` 的公钥令牌是 `null`。公钥令牌不等于 `null` 的程序集名称称为强名称。

要获得强名称，需要使用公钥加密技术。每个想要创建具有强名称的程序集的开发人员都可以生成一对唯一的公钥和私钥。

公钥令牌是公钥的哈希码。它用于唯一标识开发人员。私钥用于对程序集进行签名。公钥被嵌入程序集的清单中，以便在加载程序集时可以验证签名。这提供了防篡改检测功能。当程序集在签名后被修改时，签名验证将会失败。

要创建新的密钥对，可以使用名为 `SN.EXE` 的 .NET 工具。该工具的 `/k` 命令行选项用于创建新的密钥文件，如下所示：

```
SN –k keyfile.snk
```

使用链接器选项 `/KEYFILE:<keyfile>`，可以为程序集赋予强名称。如果你想创建一个已签名的 `SampleLib.dll` 程序集，只需使用以下命令行重新生成它：

```
CL /c /clr:safe SampleLib.cpp
LINK /DLL /KEYFILE:keyfile.snk SampleLib.obj
```

在 Visual C++ 项目中，有一个特殊的项目属性用于指定密钥文件。你可以通过“项目属性” ➤ “配置属性” ➤ “链接器” ➤ “高级” ➤ “密钥文件”找到此设置。如果你的解决方案中有多个项目，你可能希望所有项目都使用相同的密钥文件。在这种情况下，你应该将密钥文件放在解决方案目录中，并将所有项目的“密钥文件”属性设置为 `$(SolutionDir)keyfile.snk`。

除了像目前展示的简单测试应用程序和库之外，你应该对你所有的程序集进行签名。对程序集进行签名可以带来以下好处：

*   当且仅当程序集具有唯一名称时，该程序集中定义的所有类型也具有唯一名称。
*   没有强名称的程序集不能被具有强名称的程序集引用。例如，如果你尝试使用命令行选项 `/KEYFILE` 链接 `DumpAssemblyInfo.exe`，而依赖的程序集 `SampleLib.dll` 未签名，你将收到一个链接器错误，提示“引用的程序集‘SampleLib’没有强名称。”
*   弱名称程序集只能安装在引用应用程序所在的目录或特殊的子目录中。对于强名称程序集，有更多的部署选项。这些将在下一节中讨论。
*   当运行时搜索程序集时，版本号仅对具有强名称的程序集相关。如果运行时搜索的是项目中引用的弱名称程序集，则会加载任何可用的版本，无论你的代码是针对哪个版本生成的。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**55**

**程序集加载与部署**



程序集通常在 JIT 编译期间自动加载，此时托管代码中首次使用了某个程序集中的类型。如果你保留 `#using "SampleLib.dll"` 指令不变，但删除声明变量 `obj` 和实例化 `SampleClass` 的代码行，那么代码中就不会使用 `SampleLib` 中的任何类型，`SampleLib` 程序集也不会被加载。在这种情况下，输出将仅包含两个程序集。

当 JIT 编译器决定加载引用的程序集时，它会查看引用程序集的清单。如果在 `DumpAssemblyInfo` 应用程序的源代码中使用了 `SampleLib` 程序集中的 `SampleClass` 类型，那么 `DumpAssemblyInfo.exe` 的清单将包含以下元数据：

.assembly extern SampleLib

{

.ver 0:0:0:0

}

此信息只是 `SampleLib` 程序集名称的另一种形式：`SampleLib, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null`。当引用具有强名称的程序集时，程序集外部元数据还包含 `PublicKeyToken`：

.assembly extern SampleLib

{

.publickeytoken = (65 D6 F5 D1 B5 D4 89 0E)

.ver 0:0:0:0

}

在这两种情况下，`SampleLib.dll` 的路径都不包含在 `DumpAssemblyInfo` 的元数据中。

为了确定路径，会使用一种称为*程序集解析*的特殊算法。

如果引用的程序集没有强名称，程序集解析器会使用简化的算法。此算法依赖于所谓的应用程序基目录。应用程序基目录是 EXE 文件所在的目录（除非你执行了特殊的自定义操作——这超出了本章的范围）。

程序集解析器查找无强名称程序集的第一个位置就是应用程序基目录本身。如果在那里找不到该程序集，它会在基目录中搜索一个以所请求程序集的简单名称命名的子目录。对于 `SampleLib` 程序集，程序集解析器会尝试在名为 `SampleLib` 的子目录中查找该程序集。

除非你提供额外的配置，否则程序集解析器不会检查应用程序基目录的其他子目录。如果需要配置程序集解析器以在应用程序基目录的更多子目录中搜索程序集，可以按如下方式创建应用程序配置文件：

<!-- MyApplication.exe.config -->

<?xml version="1.0"?>

<configuration>

<runtime>

[www.it-ebooks.info](http://www.it-ebooks.info/)

**56**



<assemblyBinding >

<probing privatePath="lib;bin" />

</assemblyBinding>

</runtime>

</configuration>

当找到弱命名程序集时，程序集加载器会检查找到的程序集的简单名称、区域性和 PublicKeyToken 是否与所请求程序集的名称匹配。如果匹配，则加载该程序集。如前所述，弱命名程序集的版本号与程序集加载无关。即使找到的 DLL 的版本号低于请求的版本号，该程序集也会被加载并使用。

对于具有强名称的程序集，版本号*不会*被静默忽略：你必须确保能够找到每个依赖的强命名程序集的正确版本。

然而，对于强命名程序集，还有更多的部署选项。

**全局程序集缓存 (GAC)**

具有强名称的程序集可以安装在计算机范围的程序集存储库中。

此存储库称为*全局程序集缓存* (GAC)。GAC 是许多不同应用程序使用的程序集的首选位置。例如，FCL 中的所有程序集都安装在 GAC 中。

GAC 的名称中包含术语*缓存*，因为从 GAC 加载程序集比从其他位置安装的强命名程序集更快。之所以可能，是因为当程序集放入 GAC 时，会验证 GAC 中程序集的签名。



由于只有管理员对全局程序集缓存（GAC）拥有写入权限，因此运行时认为这一项检查就足够了。当从 GAC 加载程序集时，不会重新验证签名。

由于程序集加载速度更快，程序集解析器会首先尝试在 GAC 中查找具有强名称的程序集。如果在 GAC 中未找到程序集，程序集解析器会尝试在应用程序基目录或一个以所请求程序集的简单名称命名的子目录中查找该程序集。

GAC 在文件系统中实现为一个特殊的目录结构。此目录结构支持程序集的并行安装。您无需用另一个版本覆盖程序集的一个版本，而是可以同时安装同一程序集的两个不同版本。为此，会使用经过处理的目录名称。如果您将 `SampleLib.dll` 安装到 GAC 中，它最终会出现在以下目录中：

`%systemroot%\assembly\GAC_MSIL\SampleLib\0.0.0.0__656F5D1B5D4890E`

在此目录规范中，`%systemroot%` 是系统目录的操作系统名称（通常是 `C:\WINDOWS`）。子目录 `GAC_MSIL` 用于平台中立的程序集。只能在 32 位 CLR 上执行的程序集最终会位于 `GAC_32` 子目录中。

`GAC_MSIL` 或 `GAC_32` 下的子目录以四部分程序集名称的第一部分（简单名称）命名。程序集名称的其余三部分被处理到最后一个子目录名称 `0.0.0.0__656F5D1B5D4890E` 中。第一个下划线 (`_`) 将版本号与区域设置规范分隔开。由于 `SampleLib` 程序集的区域设置为中性，因此处理后的目录名称中的区域设置规范为空。第二个下划线将区域设置规范与 `PublicKeyToken` 分隔开。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**57**

有多种选项可以将程序集安装到 GAC 中。在命令提示符下，您可以使用名为 `GACUtil.exe` 的工具。要安装程序集，可以使用命令行参数 `–i`，后跟程序集的路径。要卸载程序集，则使用命令行选项 `–u`。请注意，此命令行选项需要程序集的简单名称（不带文件扩展名）或四部分程序集名称。

`gacutil –i SampleLib.dll`

`gacutil –u SampleLib, Version=0.0.0.0, Culture=neutral, PublicKeyToken=656F5D1B5D4890E`

通常，您会希望将程序集安装到 GAC 中，作为应用程序安装过程的一部分。Visual Studio 支持所谓的安装项目来为您的程序集生成 MSI 文件。这些安装项目支持将 GAC 作为组件的安装目标。有关更多信息，请查阅 MSDN 文档。

**版本重定向**

.NET 应用程序通常依赖于大量其他程序集。因此，.NET 应用程序中的错误通常是由依赖组件中的错误引起的，而不是应用程序本身。当依赖组件的错误修复版本可用时，您无需重新编译和重新部署应用程序，只需重新部署错误修复的组件并提供配置，以便程序集解析器查找具有强名称的程序集的新版本。

导致加载不同版本的配置称为*版本重定向*。

版本重定向可以在以下三个不同级别定义：

• 应用程序级别
• 计算机级别
• 程序集级别（通过发布者策略程序集）
以下应用程序配置文件显示了应用程序级别的典型版本重定向：

```xml
<!-- MyApplication.exe.config -->
<configuration>
  <runtime>
    <!-- CLR specific settings go here -->
    <assemblyBinding >
      <dependentAssembly>
        <assemblyIdentity name="SampleLib" publicKeyToken="65d6f5d1b5d4890e" />
        <bindingRedirect oldVersion="0.0.0.0-1.0.0.0" newVersion="1.0.0.0" />
      </dependentAssembly>
    </assemblyBinding>
  </runtime>
</configuration>
```

此配置文件告诉程序集解析器，当请求版本介于 `0.0.0.0` 和 `1.0.0.0` 之间的任何版本时，加载程序集 `SampleLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=65d6f5d1b5d4890e`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**58**



对于计算机范围的重定向，您必须修改名为 `machine.config` 的文件，该文件位于目录 `%frameworkdir%\%frameworkversion%\config` 中，其中 `%frameworkdir%` 和 `%frameworkversion%` 应替换为环境变量 `frameworkdir` 和 `frameworkversion` 的内容。

如果您实现了一个被许多应用程序使用的 .NET 程序集，您可能更倾向于通过发布者策略程序集进行版本重定向，而不是使用应用程序配置文件和计算机范围的配置。应用程序和计算机配置都需要修改每台客户端计算机上的配置文件。

为了简化库的版本控制，库开发者可以部署两个程序集：库的新版本，以及一个明确声明新版本与一组旧版本库向后兼容的程序集。这样的程序集称为*发布者策略程序集*。

当发布者策略程序集安装到 GAC 中时，程序集解析器会在请求兼容的旧版本时加载程序集的新版本。

要创建发布者策略程序集，首先必须创建一个指定版本重定向的配置文件。此配置文件的格式与前面显示的应用程序配置文件相同。

使用此配置文件和用于签署库的密钥文件，一个名为*程序集链接器* (`AL.EXE`) 的工具可以生成发布者策略程序集。根据程序集的目标平台和您使用的编译模型，需要使用不同的命令行选项。以下示例假设程序集 `MyLibrary`（使用密钥文件 `keyfile.snk` 签署）应使用名为 `MyLibrary.dll.config` 的配置文件进行配置。

对于使用 `/clr:safe` 构建的程序集，应使用以下命令行：
`al /link:MyLibrary.dll.config /platform:anycpu /out:policy.0.0.myLibrary.dll /keyfile:keyfile.snk`

如果程序集是使用 `/clr` 或 `/clr:pure` 构建的，则命令行选项取决于目标平台。对于依赖于 32 位 CLR 的程序集，命令行如下：
`al /link:MyLibrary.dll.config /platform:x86 /out:policy.0.0.myLibrary.dll /keyfile:keyfile.snk`

对于依赖于 AMD64 CLR 的程序集，应改用以下命令行：
`al /link:MyLibrary.dll.config /platform:x64 /out:policy.0.0.myLibrary.dll /keyfile:keyfile.snk`

要应用发布者策略程序集，您只需创建一个部署包，其中同时安装库的新版本和发布者策略程序集。发布者策略程序集必须安装到 GAC 中，而新版本可以安装在任何允许应用程序找到并加载该程序集的位置。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**59**

**手动程序集加载**

也可以通过显式 API 加载程序集。这对于支持插件的应用程序尤其有用。`System::Reflection::Assembly` 中有多种静态函数可用于动态加载程序集。其中最重要的两个如下：

```cpp
Assembly^ Assembly::Load(String^ assemblyName);
Assembly^ Assembly::LoadFrom(String^ url);
```

`Assembly::Load` 需要一个包含四部分程序集名称的字符串作为参数。为了确定程序集的代码库，会使用与 JIT 编译期间加载程序集相同的程序集解析算法。



`Assembly::LoadFrom` 需要一个指定程序集文件名或路径的字符串。此 API 通常用于单元测试。`LoadFrom` 并非简单地从指定位置加载程序集。相反，它首先打开程序集文件以确定程序集的四部分程序集名称。然后，此程序集名称会被传递给程序集解析算法。如果通过程序集解析找到了程序集，则会从解析后的位置加载该程序集。否则，将从指定路径加载程序集。

尽管此行为听起来很奇怪，但它可以防止加载两个具有相同标识的程序集文件。这些问题存在于 CLR 的早期版本中，当时 `LoadFrom` 只是简单地从指定位置加载程序集。

**在运行时使用类型和类型成员的元数据**

PE 格式的 .NET 特定扩展与数据库有着惊人的相似之处。像普通数据库一样，程序集包含表。这些表被称为元数据表。元数据表存在于类型定义、方法定义以及许多其他抽象概念中。与数据库表类似，每个元数据表都有一个特定于该抽象概念的列结构。所有表的结构都以一个 32 位列开始，该列被称为*元数据令牌*。这样的元数据令牌可以比作数据库表中的主键。为了建立存储在元数据表中的不同抽象概念之间的关系，采用了类似于在数据库中使用外键的方法：各种元数据表的结构包含存储其他表元数据令牌的列。例如，由于类型定义和方法之间存在一对 *n* 的关系（一个类型可以有任意数量的方法），因此在方法的元数据表中有一个用于父类型的列。

托管反射 API 也包含了所有可以存储在程序集元数据中的抽象概念的类。这些抽象概念包括类型定义、方法（全局函数以及托管类型的成员函数）和字段（成员变量）。所有这些类型都通过“拥有”关系在语义上绑定在一起。一个程序集拥有类型定义，类型定义拥有字段和方法，方法拥有参数，等等。为了从一个类型导航到另一个类型，这些类型中的每一个都提供了以 `Get` 为前缀的函数。以下代码使用 `Assembly::GetTypes` 来遍历程序集的所有类型定义：

```cpp
// dumpAssemblyTypes.cpp
// 使用 "CL /clr:safe dumpAssemblyTypes.cpp" 构建

using namespace System;
using namespace System::Reflection;

int main( array<String^>^ args)
{
    for each (String^ url in args)
    {
        Assembly^ a = Assembly::LoadFrom(url);
        Console::WriteLine(a->Location);
        for each (Type^ t in a->GetTypes())
        {
            Console::WriteLine(t);
            Console::WriteLine("Base class: {0}", t->BaseType);
            if (t->IsValueType)
                Console::WriteLine("This is a value type");
        }
    }
}
```

`Assembly::GetTypes` 返回一个 `System::Type` 句柄数组。`System::Type` 的实例被称为类型对象。每个句柄引用一个描述程序集公共类型的类型对象。

`System::Type` 允许你了解关于一个类型的几乎所有信息，包括其名称、基类和所支持的接口。当将一个类型对象的句柄传递给 `Console::WriteLine` 时，会调用 `Type` 的 `ToString` 重载。`Type::ToString` 简单地返回命名空间限定的类型名称。然而，返回的字符串不是类似 C++ 的类型名称，而是一种语言中立的类型名称。由于大多数 .NET 语言使用点字符 (.) 作为命名空间分隔符，`Type::ToString` 也采用相同的方式。

有多种方法可以获取类型信息对象。如前所述，`System::Object` 有一个名为 `GetType()` 的函数。使用此方法，你可以轻松找出任何托管对象和任何托管值的类型。如果请求的类型在构建时已知，则可以使用关键字 `typeid`。以下代码检查传递的对象是否为 `String` 类型：

```cpp
bool IsString(Object^ o)
{
    return o != nullptr && o->GetType() == String::typeid;
}
```

如果你有一个以语言中立形式表示类型名称的字符串，则可以使用 `Type::GetType(String^)` 来检索类型信息对象。例如，以下表达式为真：

```cpp
Type::GetType("System.Int32") == int::typeid
```

然而，这个函数并不总是像看起来那么容易使用，如下面的代码所示：

```cpp
// GetTypePitfall.cpp
// 使用 "CL /clr:safe GetTypePitfall.cpp" 构建

using namespace System;
#using <System.dll>

int main()
{
    Console::WriteLine(Type::GetType("System.Int32") == int::typeid); // 输出 True
    Console::WriteLine(Type::GetType("System.Uri") == Uri::typeid); // 输出 False!
}
```

`Type::GetType` 允许你传递命名空间限定的类型名称，但仅当你想获取一个定义在调用 `Type::GetType` 的程序集中或请求的类型定义在 `mscorlib` 中的类型信息对象时。

对于其他程序集中的所有类型，必须将程序集限定名称传递给 `Type::GetType`。如前一章所述，程序集限定名称充当 .NET 类型的标识符。它包含命名空间限定的类型名称，后跟一个逗号和一个空格，再跟定义该类型的程序集的名称。

`Type::AssemblyQualifiedName` 可用于返回此标识符。表达式

```cpp
Uri::typeid->AssemblyQualifiedName
```

计算结果为

```
System.Uri, System, Version=2.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089
```

从这个类型名称，你可以推断出 `System::Uri` 定义在程序集 `System` 中（而不是 `mscorlib`）。即使程序集 `System` 尚未加载，如果你传递了 `System::Uri` 的程序集限定类型名称，`Type::GetType` 也会动态加载该程序集。

**动态类型实例化**

除了检索类型的静态信息之外，还可以动态实例化一个类型。此功能的一个典型用途是创建插件对象。由于可插拔应用程序允许用户配置新的插件，因此在编译时并不知道实现插件的类。因此，不能使用 `gcnew` 运算符来实例化该对象。

如果你想编写通用代码，动态实例化也很有帮助。例如，MFC 文档/视图模板用于动态创建文档类和文档的默认视图类的实例。为此，你必须使用一组宏（`DECLARE_DYNCREATE` 和 `IMPLEMENT_DYNCREATE`）。.NET 为任何类型都提供了这种能力，而无需编写任何额外的代码行。

静态方法 `Activator::CreateInstance(Type^)` 充当 `gcnew` 运算符的后期绑定替代方案。要根据其程序集限定类型名称实例化一个类型，可以使用以下辅助函数：

```cpp
Object^ CreateInstanceFromTypename(String^ type)
{
    if (!type)
        throw gcnew ArgumentNullException("type");
    Type^ t = Type::GetType(type);
    if (!t)
        throw gcnew ArgumentException("Invalid type name");
    Object^ obj = Activator::CreateInstance(t);
    return obj;
}
```



为简单起见，此函数期望传入的类型具有默认构造函数。许多类型（包括 `System::Uri`）没有默认构造函数。要通过带参数的构造函数实例化类型，存在一个 `Activator::CreateInstance` 的重载。此重载允许您将构造函数参数作为 `System::Object` 句柄数组传递。下一行代码展示了如何使用它：

```cpp
Object^ CreateInstanceFromTypename(String^ type**, ...array<Object^>^ args**)
{
    if (!type)
        throw gcnew ArgumentNullException("type");
    Type^ t = Type::GetType(type);
    if (!t)
        throw gcnew ArgumentException("Invalid type name");
    Object^ obj = Activator::CreateInstance(t**, args**);
    return obj;
}
```

要使用此辅助函数实例化 `System::Uri`，可以使用以下代码：

```cpp
Object^ o = CreateInstanceFromTypename(
    "System.Uri, System, Version=2.0.0.0, "
    "Culture=neutral, PublicKeyToken=b77a5c561934e089",
    "http://www.heege.net"
);
```

如果未传递正确的参数类型，`Activator::CreateInstance` 将抛出 `System::MissingMethodException`。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**63**

**关于类型成员的运行时信息**

托管反射 API 允许您访问更多元数据。如前所述，元数据中存储的抽象之间存在多种一对多关系。这些关系大多与类型定义绑定。一个类型定义可以拥有许多不同类型的成员。这些类型成员包括字段（成员变量）、方法（成员函数）、属性、事件和嵌套类型定义。

对于每种不同类型的成员，托管反射 API 都包含一个提供特定类型元数据的类。这些类包括命名空间 `System::Reflection` 中的 `FieldInfo`、`MethodInfo`、`ConstructorInfo`、`PropertyInfo` 和 `EventInfo`，以及 `System::Type` 类。

要获取这些类型的实例，`System::Type` 提供了以 `Get` 为前缀的函数。

例如，对于字段，这些函数是 `GetField` 和 `GetFields`。`GetField` 有一个 `String^` 参数，允许您传递所请求字段的名称。它返回一个指向描述该字段的 `FieldInfo` 对象的句柄，如果不存在具有该名称的公共字段，则返回 `nullptr`。`GetFields` 返回一个数组，每个公共字段对应一个元素。

`MethodInfo` 和 `ConstructorInfo` 有一个名为 `MethodBase` 的公共基类。此基类允许您确定方法的参数列表。以下代码遍历其类型对象作为参数传递给 `DumpMethods` 的某个类型的所有公共方法，并将方法的签名（包括返回类型和参数类型）写入控制台：

```cpp
// DumpMethods.cpp
// 使用 "CL /clr:safe DumpMethods.cpp" 构建
using namespace System;
using namespace System::Reflection;

void DumpMethods(Type^ t)
{
    Console::WriteLine("Public methods of type {0}:", t->FullName);
    for each (MethodInfo^ mi in t->GetMethods())
    {
        Console::Write("{0} {1}(", mi->ReturnType->FullName, mi->Name);
        bool isFirstParam = true;
        for each(ParameterInfo^ pi in mi->GetParameters())
        {
            if (isFirstParam)
                isFirstParam = false;
            else
                Console::Write(", ");
            Console::Write("{0}", pi->ParameterType);
        }
        Console::WriteLine(")");
    }
}

int main()
{
    DumpMethods(String::typeid);
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**64**



**动态成员访问**

使用反射 API，还可以动态访问类型的成员。如果您有一个指向 `MethodInfo` 对象的句柄，则可以通过 `MethodInfo::Invoke` 调用该方法。`FieldInfo` 对象可用于通过 `GetValue` 和 `SetValue` 读取或写入字段的值。对于属性和事件，也存在类似的成员。

这种对类型成员的运行时绑定动态访问显然比直接方法调用或直接字段访问慢得多。（对于无参数和无返回值的静态和非静态方法，调用大约慢 300 倍。根据签名不同，开销可能达到该倍数的数倍。）然而，动态访问有助于实现辅助算法，这些算法可以对对象进行操作，即使对象的类型在构建时未知。例如，数据绑定实现可以根据字段名称自动将对话框的控件字段绑定到数据对象的数据字段。

在显示对话框之前，可以调用数据绑定实现的辅助方法。此方法可以轻松获取数据源类和对话框类的所有字段的 `FieldInfo` 对象。来自数据源类的 `FieldInfo` 对象和来自对话框类的具有匹配字段名称的 `FieldInfo` 对象可用于自动读取数据源中字段的值，并使用这些字段设置对话框中控件的文本。当单击对话框的“确定”按钮时，可以调用一个辅助函数，该函数使用从控件字段动态读取的值来动态更新数据源中的字段。

以下代码使用托管反射 API 实现对象序列化到流以及从流反序列化对象：

```cpp
// customSerialzation.cpp
// CL /clr:safe customSerialization.cpp
using namespace System;
using namespace System::IO;
using namespace System::Reflection;

ref struct Person
{
    String^ Name;
    int Age;
};

void Serialize(Stream^ strm, Object^ o)
{
    if (!strm)
        throw gcnew ArgumentNullException("strm");
    if (!o)
        throw gcnew ArgumentNullException("o");
    BinaryWriter^ bw = gcnew BinaryWriter(strm);
    try
    {
        Type^ t = o->GetType();
```

[www.it-ebooks.info](http://www.it-ebooks.info/)



**65**

```cpp
        bw->Write(t->AssemblyQualifiedName);
        array<FieldInfo^>^ fields = t->GetFields();
        for each (FieldInfo^ fi in fields)
        {
            if (fi->FieldType == int::typeid)
                bw->Write((int)fi->GetValue(o));
            else if (fi->FieldType == String::typeid)
                bw->Write((String^)fi->GetValue(o));
            else
                // 为简单起见，此处不支持其他类型
                throw gcnew NotSupportedException();
        }
    }
    finally
    {
        bw->Close();
    }
}

Object^ Deserialize(Stream^ strm)
{
    if (!strm)
        throw gcnew ArgumentNullException("strm");
    Object^ o;
    BinaryReader^ br = gcnew BinaryReader(strm);
    try
    {
        String^ type = br->ReadString();
        Type^ t = Type::GetType(type);
        o = Activator::CreateInstance(t);
        array<FieldInfo^>^ fields = t->GetFields();
        for each (FieldInfo^ fi in fields)
        {
            if (fi->FieldType == int::typeid)
                fi->SetValue(o, br->ReadInt32());
            else if (fi->FieldType == String::typeid)
                fi->SetValue(o, br->ReadString());
            else
                // 为简单起见，此处不支持其他类型
                throw gcnew NotSupportedException();
        }
    }
    finally
    {
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**66**



```cpp
        br->Close();
    }
    return o;
}

int main()
{
    array<Byte>^ bytes = gcnew array<Byte>(1024);
    Person^ p = gcnew Person();
    p->Name = "Paul";
    p->Age = 35;
    Serialize(gcnew MemoryStream(bytes), p);
    Person^ p2 = (Person^)Deserialize(gcnew MemoryStream(bytes));
    Console::WriteLine(p2->Name);
    Console::WriteLine(p2->Age);
};
```



在这段代码中，对象的序列化和反序列化通过 `Serialize` 和 `Deserialize` 方法完成。`Serialize` 方法需要一个指向 `Stream` 实例的句柄（用于写入序列化后的对象），以及待序列化的对象本身。为了序列化基本类型的字段，它使用了辅助类 `System::IO::BinaryWriter`。与 `StreamWriter` 类似，该类提供了将数据序列化到流中的辅助方法。但与 `StreamWriter` 不同的是，它不会将数据以文本形式逐行写入流中。它没有 `WriteLine` 方法，而是提供了多种 `Write` 方法的重载，用于以二进制格式写入基本类型。本代码中使用的重载包括 `Write(String^)`（用于以长度前缀格式写入字符串）和 `Write(int)`。

首先，确定对象的类型，并将程序集限定类型名称写入流中。这使得反序列化函数能够动态实例化对象。

之后，确定公共字段的 `FieldInfo` 对象。然后，通过 `for each` 循环遍历所有字段。每次迭代都会获取当前字段的对象值。根据字段类型的不同，会使用 `BinaryWriter::Write` 的不同重载。为简化起见，只有 `int` 和 `String^` 类型的字段可以被序列化。

`Deserialize` 方法需要一个包含序列化数据的流，它会实例化一个对象，初始化其字段，并返回该对象的句柄。为此，`Deserialize` 创建了一个在该流上操作的 `BinaryReader`。通过这个读取器，可以按照与 `Serialize` 方法写入时相同的顺序读取数据。通过读取器读取的第一条信息是程序集限定类型名称。利用这个类型名称，可以请求序列化数据对应的类型对象的句柄。一旦类型对象可用，就通过 `Activator::CreateInstance` 创建一个新实例。为了初始化每个字段，会针对该类型提供的每个 `FieldInfo` 调用 `FieldInfo::SetValue`。

**访问私有成员**

到目前为止讨论的算法实用性不强。出于封装原因，大多数程序员将字段定义为类型的私有成员。在 `Serialize` 和 `Deserialize` 中调用的 `GetFields` 方法仅返回公共字段的 `FieldInfo^`。然而，序列化是一个明显的例子，说明了动态访问私有成员的价值。

托管反射 API 为 `GetFields` 和其他 `Get` 函数提供了重载。这些重载有一个额外的 `BindingFlags` 类型参数，这是一个枚举类型。你可以使用此参数来过滤掉不感兴趣的特定成员。默认情况下，非公共成员会被过滤掉，但你可以轻松更改这一点。以下代码展示了如何获取所有公共和非公共实例绑定（非静态）字段的 `array<FieldInfo^>`：

```cpp
array<FieldInfo^>^ publicAndPrivateFields =
    t->GetFields(BindingFlags::Public |
                 BindingFlags::NonPublic |
                 BindingFlags::Instance);
```

如果你像前面代码所示，在 `Serialize` 和 `Deserialize` 的 `GetFields` 调用中添加 `BindingFlags` 参数，那么私有字段也将被序列化。

**特性**

序列化方法的另一个有用扩展是排除某些字段；并非类型的所有字段都应被序列化。与大多数其他 .NET 语言一样，C++/CLI 没有用于表示字段不应被序列化的关键字。然而，.NET 允许你扩展语言，以便为类型、类型成员以及程序集的其他各种目标提供额外的元数据。这可以通过特性来实现。

.NET 语言中的特性语法与 COM 中特性的接口定义语言（IDL）语法非常相似。特性在方括号内指定，并且（通常）应用于紧随其后的项。例如，以下代码可用于将 `DoNotSerializeThisField` 特性应用于一个字段。

```cpp
ref struct Person
{
    String^ Name;
    // 并非所有人都希望自己的年龄被存储在某处
    [DoNotSerializeThisField]
    int Age;
};
```

支持这样的特性相当简单。只需要一个以特殊基类 `System::Attribute` 为基础的类。

```cpp
ref class DoNotSerializeThisFieldAttribute : public Attribute
{};
```

请注意，`DoNotSerializeThisFieldAttribute` 类遵循特性类的通用命名约定——它带有 `Attribute` 后缀。由于这个命名约定，在 C++/CLI 和大多数其他 .NET 语言中，只需编写 `[DoNotSerializeThisField]` 而不是 `[DoNotSerializeThisFieldAttribute]` 即可。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**68**



如下例所定义的特性，可以应用于许多目标。以下代码展示了一些典型示例：

```cpp
using namespace System;

ref class DoNotSerializeThisFieldAttribute : public Attribute
{};

[assembly: DoNotSerializeThisFieldAttribute];

[DoNotSerializeThisField]
ref class ATypeDefinition
{
    [DoNotSerializeThisField]
    int field1;

    [DoNotSerializeThisField] // 应用于以下方法
    [returnvalue: DoNotSerializeThisField] // 应用于方法的返回类型
    int func2() { return 0; }
};
```

显然，`DoNotSerializeThisField` 特性只能以有意义的方式应用于字段。其他应用（应用于程序集、类 `ATypeDefinition`、方法 `func2` 及其返回值）都没有意义。为了限制特性类的使用，使其只能应用于字段，可以如下定义：

```cpp
[AttributeUsage(AttributeTargets::Field, AllowMultiple=false)]
ref class DoNotSerializeThisFieldAttribute : public Attribute
{};
```

在这段代码中，`System::AttributeUsageAttribute` 被应用于特性类。请注意，此特性应用时在括号内提供了更多信息。在前面的示例代码中，`AttributeTargets::Field` 表示该特性只能应用于字段，而 `AllowMultiple = false` 表示该特性不能多次应用于同一个字段。

如果可能的目标包括类型定义或方法，那么在特性的括号内写入 `Inherit = true` 或 `Inherit = false` 也可能很有用。使用这些选项，可以指定该特性是否被派生类型或重载方法继承。

`AttributeTargets::Field` 像函数调用参数一样传递，而 `AllowMultiple=false` 则使用类似赋值的语法传递。特性可以这样应用，是因为它实现了一个构造函数，该构造函数接受一个 `AttributeTargets` 类型的参数和一个名为 `AllowMultiple` 的布尔属性。

为了确保带有此特性的字段不被序列化，必须在运行时发现该特性。这可以通过 `System::Reflection::ICustomAttributeProvider` 接口实现。托管反射 API 中为特性目标提供元数据的所有类都实现了此接口。这些类包括 `System::Type`，以及来自 `System::Reflection` 命名空间的 `Assembly`、`FieldInfo` 和 `MethodInfo`。`ICustomAttributeProvider` 有一个 `IsDefined` 方法，可用于检查特性是否已应用。如果请求的特性已应用于目标，则此方法返回 `true`。`IsDefined` 方法需要一个请求特性类的类型信息对象和一个布尔参数，该参数指定是否应考虑从基类继承或从重写的虚方法继承的特性。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**69**





对于 `FieldInfo` 对象而言，`IsDefined` 的第二个参数并不相关。

```cpp
array<FieldInfo^>^ fields = t->GetFields();

for each (FieldInfo^ fi in fields)
{
    if (**fi->IsDefined(DoNotSerializeThisFieldAttribute::typeid, false)**) continue;
    … 序列化与反序列化逻辑与之前相同 ...
}
```

`ICustomAttributeProvider` 也提供了两个重载版本的 `GetCustomAttributes` 方法。

如果你对属性的详细信息感兴趣，可以使用此方法。对于包含通过构造函数参数或属性赋值传递的附加信息（如 `AttributeUsage` 属性）的属性，通常使用 `GetCustomAttributes`。第一个重载返回一个数组，其中每个句柄指向一个已应用的属性；第二个重载需要一个指定请求属性类的类型对象，并且只返回指向请求类型属性的句柄。

**System::Runtime::Serialization**

除了手动实现序列化算法，你还可以使用 FCL 提供的序列化功能。这是一个位于 `System::Runtime::Serialization` 命名空间中的 API。它比之前描述的实现要复杂得多。例如，它支持比 `int` 和 `String^` 更多的字段类型，包括所有基本类型，以及指向可序列化对象的跟踪句柄。

使用此序列化实现，一次序列化操作可以将一个完整的可序列化对象图持久化到流中。`System::Runtime::Serialization` 还能识别序列化流中的对象标识。对象图中的每个对象在流中只会被序列化一次，即使该对象在图中被多次引用。

`System::Runtime::Serialization` 是基于属性的。要将某个类型标记为可序列化，必须将 `System::SerializableAttribute` 属性应用于该类。可以使用 `System::NonSerializableAttribute` 属性将某个字段排除在序列化之外。为了自定义序列化，可序列化对象还可以实现 `ISerializable` 接口。以下代码使用了较为简单的基于属性的方法：

```cpp
[Serializable]
ref struct Person
{
    String^ Name;
    [NonSerialized]
    int Age;
};
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**70**



序列化一个对象图涉及三个抽象概念：表示图根节点的对象、一个流和一个格式化器。该对象指定了*什么*应该被序列化。除非你应用了 `NonSerialized` 属性或实现了 `ISerializable`，否则可序列化类型的所有字段都将被序列化。流表示对象图应被序列化到的*介质*。

上一章提到的所有流实现都可以使用。格式化器定义了对象被序列化到流中的格式。

FCL 提供了以下两种格式化器实现：`System::Runtime::Serialization::Formatters::Binary::BinaryFormatter` 和 `System::Runtime::Serialization::Formatters::Soap::SoapFormatter`。对于实际应用，`BinaryFormatter` 是更优选择。它速度更快、更紧凑，并且可以序列化更多类型的类型。从 `SoapFormatter` 的名称来看，你可能会认为序列化后的文档可以跨平台互操作，因为 SOAP 是一种用于可互操作消息交换的协议。

然而，这个结论是错误的。你只应在需要人类可读的、基于文本的格式时使用 `SoapFormatter`，如下面的示例应用程序所示，它将一个 `Person` 对象序列化到控制台的输出流中。

```cpp
// FCLSerialization.cpp
// 使用 "cl /clr:safe FCLSerialization" 编译

using namespace System;
#using <System.Runtime.Serialization.Formatters.Soap.dll>
using namespace System::Runtime::Serialization::Formatters::Soap;

[Serializable]
ref struct Person
{
    String^ Name;
    [NonSerialized]
    int Age;
};

int main()
{
    Person^ p = gcnew Person();
    p->Name = "Bruce";
    p->Age = 57;

    SoapFormatter^ sf = gcnew SoapFormatter();
```


sf->Serialize(Console::OpenStandardOutput(), p);

}

如果执行此应用程序，屏幕上将显示以下输出：

<SOAP-ENV:Envelope

xmlns:SOAP-ENC="http://schemas.xmlsoap.org/soap/encoding/"

xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/"

[www.it-ebooks.info](http://www.it-ebooks.info/)



**71**

SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">

<SOAP-ENV:Body>

**<a1:Person id="ref-1" xmlns:a1="http://schemas.microsoft.com/clr/assem/ser%2C%20**

**Version%3D0.0.0.0%2C%20Culture%3Dneutral%2C%20PublicKeyToken%3Dnull">**

**<Name id="ref-3">Bruce</Name>**

**</a1:Person>**

</SOAP-ENV:Body>

</SOAP-ENV:Envelope>

由于该对象图仅包含一个对象，因此 SOAP 主体中也只有一个 XML 元素。请注意，该元素使用了命名空间前缀 a1，它映射到 XML 命名空间"http://schemas.microsoft.com/clr/assem/FCLSerialization%2C%20Version%3D0.0.0.0%2C%20Culture%3Dneutral%2C%20PublicKeyToken%3Dnull"。该 XML 命名空间包含了定义 Person 类型的程序集名称。程序集名称采用 URL 编码的文本格式——%2C 是 URL 编码的逗号（,），%20 是空格字符，以此类推。

利用这些信息，实现序列化对象的程序集可以在运行时动态加载。由于 Java 等其他平台无法加载.NET 程序集，因此这种格式不具备互操作性。如果需要以可互操作的格式序列化对象，请考虑使用 XmlSerializer 类型，或.NET 3.0 中引入的 DataContractSerializer 类型。

**总结**

本章解释了如何为程序集赋予唯一标识、如何加载程序集，以及如何使用程序集的元数据。元数据在构建时被嵌入程序集。在运行时，元数据被用于提供与类型无关的服务。CLR 利用元数据来实现垃圾回收、JIT 编译和对象图序列化等服务。通过使用托管反射 API，你可以实现自己的基于元数据的运行时服务。在实现自定义的基于元数据的运行时服务时，系统提供的元数据量往往不够。通过实现自定义特性，你可以定义自己的元数据。使用你服务的客户端可以通过在其代码的定义中应用你的特性来影响服务的行为。

大多数元数据都与类型定义绑定。下一章将讨论如何实现托管类型。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**此页有意留白*

[www.it-ebooks.info](http://www.it-ebooks.info/)

