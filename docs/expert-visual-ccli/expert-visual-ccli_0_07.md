# 第 7 章 使用 C++/CLI 通过托管代码扩展 Visual C++ 项目

**C**++/CLI 最重要的用例之一，就是使用托管功能扩展现有项目。即使你不打算将整个项目完全重写为纯托管代码，你的应用程序也很有可能需要调用托管库，例如 .NET Framework 3.0 API——Windows Presentation Foundation (WPF)、Windows Communication Foundation (WCF)、Windows Workflow Foundation (WF) 和 Windows CardSpace (WCS)。C++/CLI 的互操作特性为此需求提供了完美的解决方案，因为你可以在单个程序集中混合托管代码和本机代码，并且可以精确定义何时从托管代码过渡到非托管代码，反之亦然。

本章首先讨论在开始使用 C++/CLI 将现有项目迁移到 .NET 之前必须考虑的重要方面。之后，提供一套逐步说明，指导你如何重新配置 Visual C++ 2005 项目，以便使用托管代码进行扩展。最后，给出编写应编译为托管代码的源代码的建议。

**前期考虑**

在开始修改项目设置和添加代码之前，有必要考虑 C++/CLI 互操作性对你的项目意味着什么，特别是对程序集的执行和部署而言。我在这里提到的问题，对于你的具体项目来说很可能是可以解决的。然而，为了避免出现意外问题，在开始迁移项目之前，你应该了解潜在的问题。

在第 1 章中，我提到 Visual C++ 为 C++/CLI 提供了三种编译模型，可以通过编译器开关 `/clr`、`/clr:pure` 和 `/clr:safe` 来选择。一旦你使用这些命令行选项中的任何一个（或其等效的 Visual Studio 项目设置），你的代码就要求在目标机器上安装 .NET 运行时。准确地说，这样的 .NET 运行时是 CLI 的一种实现。如第 1 章所述，最重要的 CLI 实现是 CLR。

**143**

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 13](img/index-158_1.jpg)

![Image 14](img/index-158_2.jpg)

**144**



C++/CLI 的互操作特性在很大程度上将你绑定到 CLR。没有其他 CLI 实现支持执行混合代码程序集所需的特性。由于大多数 Visual C++ 开发人员为 Windows 桌面和服务器操作系统构建代码，因此对 CLR 的依赖通常不是问题。但是，如果你想迁移使用 eMbedded Visual C++ 创建的项目，则不能使用 C++/CLI。存在此限制是因为 Compact Framework（用于基于 Windows CE 平台的 CLI 实现）无法执行由 `/clr` 和 `/clr:pure` 生成的托管代码。在撰写本文时，尚不清楚未来版本的 Compact Framework 是否会支持 C++/CLI 互操作性所需的所有特性。

如果客户端机器上没有安装 CLR，你的应用程序将启动失败，并会看到如图 7-1 所示的消息。

**图 7-1.** *在没有安装 CLR 的情况下执行 C++/CLI 应用程序的启动失败*
你还必须注意，使用 C++/CLI 构建的程序集需要 CLR 2.0 版本。

图 7-2 显示了如果目标机器上只安装了较旧版本的 CLR 时出现的失败对话框。

**图 7-2.** *仅安装 .NET 1.1 版本时执行 C++/CLI 应用程序的启动失败*
用于安装程序和其他常见安装产品的 Visual Studio 项目向导会自动创建一个安装包，该包会按需安装 .NET 2.0 可再发行组件，这样你就不必面对刚才显示的两个对话框。

尽管如此，考虑 CLR 版本问题仍然是必须的。即使你可以在单台机器上并行安装不同版本的 CLR，每个进程也只能启动一个版本的 CLR。例如，在一个进程启动了 CLR 1.1 版本后，它就无法再启动 2.0 版本或任何其他版本。即使进程中当前运行的 CLR 版本被停止，也无法再启动另一个版本的 CLR。（甚至无法重新启动同一个版本。）

当你构建混合代码 DLL 时，了解 CLR 版本问题尤其重要。如果你想加载一个用 C++/CLI 实现的混合代码 DLL，必须确保

[www.it-ebooks.info](http://www.it-ebooks.info/)



**145**

加载该 DLL 的进程要么已经启动了 CLR 2.0（或更高版本），要么到目前为止该进程中尚未启动任何 CLR 版本。在这种情况下，CLR 2.0 将被延迟加载，并在执行第一个托管代码之前自动启动。

如果客户端进程中已经加载了较早版本的 CLR，那么尝试加载使用 C++/CLI 构建的程序集将导致 `System::BadImageFormatException`。为了确保应用程序不会加载除 CLR 2.0 之外的任何其他版本，即使 EXE 文件不依赖于任何 CLR 版本，或者 EXE 是针对较早版本的 CLR 构建的，你可以使用以下应用程序配置文件：

<!-- yourapp.exe.config -->

<configuration>

<startup>

<requiredRuntime version="v2.0.50727"/>

<!-- 如果你的应用程序适用于更高版本的 CLR，请在此处添加一个条目 -->

</startup>

<configuration>

对于构建 EXE 文件而非 DLL 的 C++/CLI 项目，情况不那么复杂。

使用 Visual C++ 2005 和 C++/CLI 构建的 EXE 项目会在应用程序启动期间自动加载并启动 CLR 2.0 版本。但是，你仍然必须确保你使用的所有程序集都能在 .NET 2.0 下运行。如果你为较早版本的 CLR 实现了一个依赖程序集，并希望确保它能在 .NET 2.0 环境中执行，请查看 .NET 2.0 中的重大更改列表，该列表是 MSDN 文档的一部分。

**你应该选择哪种编译模型？**

每当你使用 C++/CLI 时，无论是为了迁移项目、包装本机库还是其他原因，编译模型的选择可能是最重要的选择。你应该详细了解每种编译模型及其优势、限制和用例。

乍一看，`/clr` 和 `/clr:pure` 编译模型似乎相似。两者都为你提供了与 C++ 的向后兼容性。使用这两种编译模型，你都可以将现有代码编译为托管代码。此外，两种编译模型都支持完整的本机类型系统。

然而，存在重要的差异，使得每种编译模型成为针对不同用例的首选工具。表 7-1 显示了如何在链接时混合使用编译模型。请注意，`/clr:pure` 编译模型不能与 `/clr` 编译模型或本机编译模型结合使用。这使得 `/clr:pure` 编译模型能够确保程序集仅包含托管代码。还要注意表 7-1 中，`/clr` 编译模型与本机编译模型是链接兼容的。

**表 7-1.** *混合编译模型*

**/clr**

**/clr:pure**

**/clr:safe**

**无 /clr[:*]**

**/clr**

是

否

是

是

**/clr:pure**

否

是

是

否

**/clr:safe**

是

是

是

是

**无 /clr[:*]**

是

否

是

是

[www.it-ebooks.info](http://www.it-ebooks.info/)

**146**





当你使用托管代码扩展现有项目时，我建议尽量减少对现有代码的修改。对象文件兼容性允许你为所有无法从托管编译模型中获益的源文件保留本机编译模型。由于 `/clr:pure` 不支持对象文件兼容性，因此 `/clr` 是使用托管代码扩展项目时首选的编译模型。

仅将那些能从托管执行中获益的文件编译为托管代码，可以非常有效地降低托管执行的开销。这种开销有多种形式，包括：为每个从托管代码调用的本机函数、每个从本机代码调用的托管函数（第 9 章将详细介绍跨托管-非托管边界函数调用的元数据细节），以及每个在托管代码中使用的类型（第 8 章将讨论本机类型的元数据）所增加的额外元数据。所有这些额外的元数据都会增加生成程序集的大小、加载程序集所需的内存量以及程序集的加载时间。

此外，托管代码不如 IA32 汇编代码紧凑——尤其是在本机代码中使用托管类型时。这同样会增加程序集的大小和加载时间。托管代码在执行前需要经过 JIT 编译。

为文件选择错误的编译模型会给你的解决方案增加大量隐藏的开销。然而，仅将那些使用托管类型的文件编译为托管代码，可以成为一个强大的优化选项。

**对其他 DLL 的加载时依赖**

由于使用 `/clr:pure` 构建的程序集不包含本机代码，因此依赖的 DLL 加载方式有所不同。这种差异是选择编译模型时必须考虑的另一个方面。为了更深入地了解这一差异，请考虑以下简单的应用程序：

```cpp
// DependentDLLs.cpp
// 使用 "CL /clr DependentDLLs.cpp" 编译
// 或使用 "CL /clr:pure DependentDLLs.cpp" 编译
// 通过包含 windows.h，声明了 Beep 函数
#include <windows.h>
// 这行代码将 kernel32.lib（kernel32.dll 的导入库）添加到链接器输入列表中
#pragma comment(lib, "kernel32.lib")

int main()
{
    Beep(440, 100);
}
```

如果你将此文件编译为本机代码或选择 `/clr` 编译模型，那么像 `kernel32.dll` 这样的 DLL 将成为应用程序的加载时依赖项。你可以使用工具 `dumpbin.exe` 的命令行选项 `/imports` 轻松检查这一点。对于使用 `/clr` 编译的应用程序，dumpbin 的输出如下：

[www.it-ebooks.info](http://www.it-ebooks.info/)



**147**

Microsoft (R) COFF/PE Dumper Version 8.00.50727.42
Copyright (C) Microsoft Corporation. All rights reserved.

Dump of file DependentDLLs.exe

File Type: EXECUTABLE IMAGE

Section contains the following imports:

    MSVCR80.dll
        ... 此处为清晰起见，省略了关于 MSVCR80.dll 的更多信息 ...

    KERNEL32.dll
        403000 Import Address Table
        4066F8 Import Name Table
        0 time date stamp
        0 Index of first forwarder reference

        Import functions table for KERNEL32.dll:

            1F Beep
        ... 此处为清晰起见，省略了 kernel32.dll 的其余导入函数列表 ...

    msvcm80.dll
        ... 此处为清晰起见，省略了关于 msvcm80.dll 的更多信息 ...

    mscoree.dll
        4030A8 Import Address Table
        4067A0 Import Name Table
        0 time date stamp
        0 Index of first forwarder reference

        Import functions table for mscoree.dll:

            5A _CorExeMain

对于使用 `/clr:pure` 编译的应用程序，dumpbin 的输出仅显示一个依赖项：

Microsoft (R) COFF/PE Dumper Version 8.00.50727.42
Copyright (C) Microsoft Corporation. All rights reserved.

Dump of file DependentDLLs.exe

[www.it-ebooks.info](http://www.it-ebooks.info/)

**148**



File Type: EXECUTABLE IMAGE

Section contains the following imports:

    MSCOREE.DLL



402000 导入地址表

406270 导入名称表

0 时间日期戳

0 第一个转发器引用的索引

KERNEL32.dll 的导入函数表：

0 _CorExeMain

通常，使用 `/clr:pure` 生成的程序集只有一个加载时依赖项，即 `mscoree.dll`。目前，只需知道 `mscoree.dll` 实现了 CLR 的启动逻辑即可。（CLR 启动的细节将在第 12 章讨论。）尽管只有 `mscoree.dll` 被列为加载时依赖项，但运行应用程序仍然需要其他 DLL。不过，它们会在运行时按需加载。第 9 章将讨论这是如何实现的。按需加载依赖的 DLL 会导致 DLL 加载和初始化的顺序发生变化，这很容易产生意外的副作用。同样，这也是选择 `/clr` 而非 `/clr:pure` 的一个充分理由。

对于扩展 DLL 项目，你**必须**使用 `/clr` 进行编译，因为 `/clr:pure` 不支持导出函数。考虑以下源代码：`__declspec(dllexport) void f() { /* ... */ }`

当你尝试使用 `/clr:pure` 编译此源代码时，会收到一个编译器错误，指出 `__declspec(dllexport)` 不能与 `/clr:safe` 或 `/clr:pure` 一起使用。通常，使用 `/clr:pure` 或 `/clr:safe` 编译的函数不能被本机调用者调用。此限制的细节将在第 9 章讨论。

**为什么还要使用 /clr:pure？**

在列举了这些反对 `/clr:pure` 的理由之后，你可能会问：“那为什么还要使用 `/clr:pure` 呢？” 嗯，混合代码程序集有两个特殊限制，可以通过 `/clr:pure` 来规避。这些限制如下：

• 混合代码程序集必须存储在文件中。
• 混合代码 EXE 文件不能动态加载到进程中。

乍一看，这两个限制听起来都很奇怪。似乎所有程序集都存储在文件中是显而易见的。然而，实际上可以使用存储在不同位置的程序集。例如，可以从包含程序集数据的字节数组中加载程序集。为此，`Assembly::Load` 有一个重载，其参数类型为 `array<System::Byte>^`。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**149**

此外，进程可以自定义 CLR，以便可以从自定义位置查找和加载程序集。例如，SQL Server 2005 自定义了程序集加载。为 SQL Server 实现托管存储过程的程序集存储在数据库中，而不是文件中。因此，你不能使用混合代码程序集来实现 SQL Server 存储过程——只有使用 `/clr:pure` 或 `/clr:safe` 编译的程序集才能用于此目的。

要将 .NET 程序集存储在 SQL Server 数据库中，你必须使用 SQL DDL 命令 `CREATE ASSEMBLY`。一旦程序集安装在数据库中，托管类的静态函数就可以通过 `CREATE PROCEDURE` 命令作为存储过程公开。

但是，对于使用 `/clr:pure` 创建的程序集，还需要一些额外的步骤。请阅读随附的侧边栏以了解必要的说明。

混合代码程序集不能从非文件位置加载，因为它们必须由操作系统的 DLL 和 EXE 加载器加载。这是混合代码程序集的要求，因为操作系统加载器必须准备混合代码程序集中的本机代码以供执行。这种准备意味着加载导入的 DLL 并从依赖的 DLL 中解析导入的函数。没有这些步骤，混合代码 DLL 的本机代码部分将无法调用另一个 DLL。

**在 SQL Server 2005 中安装 /CLR:PURE 程序集**

可以使用名为 `CREATE ASSEMBLY` 的新命令在 SQL Server 2005 数据库中安装可验证的程序集。安装使用 `/clr:pure` 编译的程序集更为复杂，因为 `/clr:pure` 程序集是不可验证的。此侧边栏描述了所有必要的步骤。

要在 SQL Server 2005 数据库中安装不可验证的程序集，首先需要创建一个描述程序集公钥的异步密钥：
```
USE master
GO

IF EXISTS (SELECT * FROM sys.asymmetric_keys
    WHERE name=N'MyAssemblyStrongName')
DROP ASYMMETRIC KEY [MyAssemblyStrongName]
GO

CREATE ASYMMETRIC KEY [MyAssemblyStrongName]
FROM EXECUTABLE FILE='c:\ MyUnverifiableAssembly.dll'
GO
```
完成后，你可以从新的异步密钥创建一个新的登录名：
```
IF EXISTS (SELECT * FROM sys.server_principals
    WHERE name = N'MyStrongNamedAssemblies')
DROP LOGIN [MyStrongNamedAssemblies]
GO

CREATE LOGIN [MyStrongNamedAssemblies]
FROM ASYMMETRIC KEY [MyAssemblyStrongName]
```
[www.it-ebooks.info](http://www.it-ebooks.info/)

**150**



```
GO
```
确保你刚刚创建的登录名具有 `UNSAFE ASSEMBLY` 权限：
```
GRANT UNSAFE ASSEMBLY TO [MyStrongNamedAssemblies]
GO
```
创建登录名后，你就可以在数据库中创建一个新的不可验证程序集：
```
USE pubs
GO

IF EXISTS (SELECT * FROM sys.assemblies WHERE name=N'MyUnverifiableAssembly')
DROP ASSEMBLY MyUnverifiableAssembly
GO

CREATE ASSEMBLY [MyUnverifiableAssembly]
FROM 'c:\ MyUnverifiableAssembly.dll'
WITH PERMISSION_SET=UNSAFE
GO
```
请记住，你只能添加使用 `/clr:pure` 创建的程序集。如果你尝试安装使用 `/clr` 编译的程序集，将出现以下错误消息：

"CREATE ASSEMBLY for assembly 'MyUnverifiableAssembly' failed because assembly 'MyUnverifiableAssembly' failed verification. Check if the referenced assemblies are up-to-date and trusted (for external_access or unsafe) to execute in the database. CLR Verifier error messages if any will follow this message."

第二个限制听起来至少和第一个一样奇怪：无法将混合代码 EXE 程序集动态加载到进程中。通常，EXE 文件在进程启动时自动加载。在这种情况下，无需动态加载 EXE 文件。

然而，`Assembly::Load` 和 `Assembly::LoadFrom` API（在第 4 章讨论）不仅支持加载 DLL 程序集，也支持加载 EXE 程序集。动态加载程序集允许你反射程序集中定义的托管类型。尝试通过程序集加载 API 加载混合代码 EXE 文件会导致 `FileLoadException`，并显示以下消息：

Error: Attempt to load an unverifiable executable with fixups (IAT with more than 2 sections or a TLS section.) (Exception from HRESULT: 0x80131019)

在本章后面介绍项目重新配置的分步方法时，你将在具体上下文中遇到此类异常。

.NET Framework SDK 附带的几个工具会动态加载程序集。例如，一个名为 `XSD.EXE` 的工具会动态加载程序集，以生成包含程序集中定义的托管类型的 XML 类型的 XML 模式。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**151**

此工具以及所有其他动态加载程序集的工具都不能用于混合代码 EXE 文件。（请注意，此限制仅适用于混合代码 EXE 文件。它不适用于混合代码 DLL，也不适用于使用 `/clr:pure` 或 `/clr:safe` 构建的 EXE 文件。）Visual Studio 中的组件设计器也会尝试动态加载项目输出。

由于混合代码 EXE 文件不支持此操作，因此如果你尝试编辑混合代码 EXE 项目中的组件，组件设计器的功能将受到限制。但是，与其使用 `/clr:pure` 编译现有项目，不如考虑将需要组件设计器的代码重构到一个单独的 DLL 中。

**编译模型与 .NET 安全性**



.NET 引入了一种名为代码访问安全性（CAS）的新安全模型。与垃圾回收和 JIT 编译一样，CAS 是 .NET 的一项无法关闭的功能（本章稍后将解释的一个调试选项除外）。因此，你必须考虑 CAS 如何影响代码的执行。如果未能提前考虑 CAS 的影响，很可能会给你的项目带来不愉快的意外。例如，如果你用托管功能扩展应用程序，除非更改客户端计算机上的默认 CAS 配置，否则你将无法再从网络共享运行它！

要理解 CAS 如何影响使用 `/clr` 或 `/clr:pure` 创建的程序的加载和执行，你必须审视一个迄今为止一直被忽略的编译模型：`/clr:safe`。

此编译模型与 `/clr` 和 `/clr:pure` 有根本区别，因为它既不支持 C++ 类型系统，也不支持源代码兼容性。如果你尝试使用 `/clr:safe` 编译我之前用来描述 `/clr` 和 `/clr:pure` 区别的 DependentDLLs 示例应用程序，你将收获数千个编译器错误——针对头文件 `windows.h` 及其间接包含的所有头文件中使用的每个指针类型、每个 C++ 类、结构体、枚举和联合体都会报错。要编译此应用程序，你只能使用托管类型。请注意，以下代码使用了 FCL 中的托管包装器 `Console::Beep`，而不是 `kernel32.dll` 中的本机函数 `Beep`：

```cpp
// SafeCode.cpp
// build with "CL /clr:safe SafeCode.cpp"
using namespace System;
int main()
{
    Console::Beep(440, 100);
}
```

放弃本机类型系统会给你带来一个好处：你可以在受限的 CAS 权限下执行代码。托管库可以定义 CAS 权限类。权限类的实例可以描述使用托管库可以执行的安全相关操作。例如，访问文件系统是一项安全相关操作。对于 FCL 类 `FileStream`，也存在一个 `FileIOPermission` 类。CAS 权限可以非常具体。例如，`FileIOPermission` 的一个实例可以描述对应用程序基目录中名为 `info` 的子目录的读取访问权限。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**152**



一组权限可用于为程序集定义受限环境。这种受限环境指定了该特定程序集如何使用托管库中的类型来访问安全相关资源。对程序集有效的受限环境有时被称为程序集执行的*沙箱*。如果一个仅拥有读取 `info` 目录的 `FileIOPermission` 的程序集尝试读取根目录，`FileStream` 类将抛出 `System::Security::SecurityException`。应用程序加载的每个程序集都可以在其自己的 CAS 权限沙箱中执行。

由于权限是授予类型的，因此类型安全是 CAS 的先决条件。例如，如果你能够执行非法的类型转换，就很容易绕过安全系统。为了避免以这种方式绕过 CAS，可以对 IL 代码进行类型安全验证。代码验证可以识别违反类型系统规则的 IL 代码。例如，如果你将一个 `int` 压入堆栈，然后调用一个期望 `System::String^` 参数的函数，代码验证器将会报错。

基于指针的虚拟内存访问也可能被用来绕过安全系统。例如，像 `stind.i4` 这样的指令（可用于通过指针修改虚拟内存）可能被滥用来更改私有变量的状态，甚至覆盖返回地址或代码。因此，如果 IL 代码验证器发现像 `stind.i4` 这样的指令，它将会报错。

使用名为 `PEVerify.exe` 的命令行工具，你可以手动验证程序集。（*PE* 代表可移植可执行文件，这是 DLL 和 EXE 文件的二进制文件格式。）如果你尝试验证使用 `/clr:pure` 构建的应用程序，你将收获大量验证错误。对于使用 `/clr` 构建的应用程序和 DLL，`PEVerify` 工具会给出更严格的回复：

```
C:>PEVerify MixedCodeApp.exe
Microsoft (R) .NET Framework PE Verifier. Version 2.0.50727.42
Copyright (c) Microsoft Corporation. All rights reserved.
[MD]: Unverifiable PE Header/native stub.
1 Error Verifying autoPInvoke.exe
```

只有使用 `/clr:safe` 构建的程序集才能通过 `PEVerify` 成功验证。使用 `/clr` 或 `/clr:pure` 构建的程序集隐式地需要不可验证的特性。例如，为了使用本机类型，C++/CLI 编译器会发出使用指针进行虚拟内存读写访问的 IL 指令。

除了使用 `PEVerify` 验证代码外，代码还可以在 JIT 编译期间动态验证。但是，此功能仅在沙箱中执行时才开启。如果程序集无法验证，这并不意味着该程序集会做坏事，只是意味着代码验证器无法*保证*它*不会做坏事*。一方面，代码验证是沙箱执行的要求；另一方面，使用 `/clr` 和 `/clr:pure` 构建的程序集无法通过代码验证。即使你在源代码中没有使用不可验证的特性，使用 `/clr` 或 `/clr:pure` 构建的程序集也是不可验证的，因为在程序集启动期间使用了不可验证的特性。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**153**

为了尽早发现 `/clr` 和 `/clr:pure` 程序集的 CAS 问题，如果这些程序集最终进入一个在 JIT 编译期间开启了代码验证的沙箱，它们将拒绝加载。你可以通过检查程序集的清单来验证这一点。如果你发现如下元数据（以粗体显示），你很可能正在查看一个使用 `/clr` 或 `/clr:pure` 构建的程序集：

```
.assembly MixedCodeAssembly
{
    .permissionset reqmin
    = {[mscorlib]System.Security.Permissions.SecurityPermissionAttribute =
    {property bool 'SkipVerification' = bool(true)}}
    // ... 为清晰起见，省略了其他与程序集相关的元数据 ...
}
```

CAS 是在 .NET 中引入的，以便来自部分受信任位置（如网络共享和 Web）的程序集自动在受限环境中执行。CAS 根据程序集的来源授予其权限。授予权限的规则可以通过所谓的*安全策略*进行配置。当使用 .NET 2.0 的默认安全策略时，权限的授予基于计算机的 Internet 选项中指定的区域（从控制面板中选择 Internet 选项，然后选择安全选项卡来配置这些区域）。

*   从本地 Intranet 区域加载的程序集以受限权限执行。例如，没有权限使用 FCL 中的文件 IO API（`FileStream`、`File`、`Path` 等）。也没有权限调用本机代码（本机代码可能被用来绕过文件 IO API）。
*   来自 Internet 区域或受信任区域的程序集以更受限的权限执行。例如，它们不能使用 Windows Forms API 的某些部分。
*   来自受限区域的程序集不被授予任何权限（甚至没有执行代码的权限）。
*   直接从本地驱动器加载的程序集在没有 CAS 限制的情况下执行。在 CAS 术语中，这被称为以完全信任权限执行。



当默认的 .NET 安全策略生效时，所有混合代码或使用 `/clr:pure` 编译的程序集，如果来自本地驱动器以外的位置，都将被加载到权限受限的沙箱中。所有这些沙箱都涉及代码验证。由于使用 `/clr` 或 `/clr:pure` 编译的程序集在启用了代码验证的沙箱中执行时会拒绝加载，因此除非修改默认安全策略，否则只能从本地驱动器加载它们！

要检查问题是否与 CAS 相关，可以使用以下命令行临时关闭 CAS：

CasPol.exe –s off

[www.it-ebooks.info](http://www.it-ebooks.info/)

**154**



因此，您将看到以下输出：

Microsoft (R) .NET Framework CasPol 2.0.50727.42

Copyright (c) Microsoft Corporation. All rights reserved.

CAS 强制执行已临时关闭。当您想要恢复此设置时，请按 <enter> 键。

请注意，一旦您按下 Enter 键，CAS 将重新开启。以任何其他方式终止应用程序也会自动重新开启 CAS。您还应该注意，关闭 CAS 需要管理员权限。

**为使用 C++/CLI 互操作性的程序集调整安全策略**

如果您希望允许使用 `/clr` 或 `/clr:pure` 编译的程序集从网络共享或其他部分受信任的源加载并执行，则必须授予这些程序集完全信任权限，而与其位置无关。但是，您只应向已签名的程序集授予完全信任权限。如第 4 章所述，签名可以确保检测到程序集签名后所做的修改。如果黑客篡改程序集以注入恶意代码，则在程序集于完全信任环境中执行之前，就会检测到该修改。

有多种选项可以重新配置 CLR，以便使用特定公钥/私钥对签名的所有程序集都能以完全信任权限执行，即使它们是从本地硬盘以外的源（例如网络共享）加载的。例如，您可以使用名为 `CASPOL.EXE` 的命令行工具。以下命令行展示了如何修改默认的 .NET 安全策略，使得程序集 `MyAssembly.dll` 以及所有使用相同公钥和私钥签名的程序集，无论从何处加载，始终以完全信任权限执行。

CASPOL.EXE -machine -addgroup 1\. -strong -file MyAssembly.dll -noname -noversion FullTrust -name MyCodeGroupName

`CASPOL.EXE` 工具是一个 .NET 应用程序，它使用反射来加载程序集，以便提取公钥。但是，如果您传递的程序集是使用 `/clr` 创建的 EXE 文件，则加载该程序集将会失败，因为如前所述，使用 `/clr` 构建的 EXE 文件无法动态加载。

您也可以实现自己的代码来更新 .NET 安全策略。附录 A 包含一个示例应用程序，展示了如何实现这一点。

**与其他编译器开关的兼容性**

一些编译器开关与托管编译模型不兼容。使用 `/clr[:*]` 时，必须设置其他编译器开关。这些不兼容性也可能影响您迁移项目的方式。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**155**

**托管编译与 C/C++ 运行时库**

由于编译器开关 `/clr:safe` 不支持本机类型，因此安全程序集完全不依赖于 C/C++ 运行时库 (CRT)。对于 `/clr` 和 `/clr:pure` 编译模型，仅支持 CRT 的 DLL 变体。表 7-2 显示了用于选择 CRT 变体的编译器开关。

**表 7-2.** *C/C++ 运行时变体*

**编译器**

**DLL 或**

**与**

**开关**

**静态库**

**调试**

**/clr 或 /clr:pure 兼容？**

**备注**

/MT

静态库

否

否

未使用 `/clr:*` 选项时的默认设置

/MTd

静态库

是

否

/MD

DLL

否

是

使用 `/clr` 或 `/clr:pure` 时的默认设置

/MDd

DLL

是

是

理解 C/C++ 运行时与托管编译选项之间的依赖关系非常重要，因为所有链接器输入要么必须以一致的方式使用 CRT，要么必须独立于 CRT。您不能组合使用不同 CRT 编译器开关编译的链接器输入。如果您要迁移的项目已经使用了 CRT 的 DLL 变体，则无需重新配置项目的该部分。如果不是这种情况，则必须修改所有依赖于 CRT 的链接器输入。这些链接器输入可以是目标文件或静态库。为确保您的目标文件不会引起问题，请使用 `/MD[d]` 编译所有目标文件。为确保使用正确的静态库变体，您必须修改链接器设置。通常，除 DLL 的导入库外，所有链接器输入都依赖于 CRT。因此，切换 CRT 依赖关系可能需要一定的工作量。如果您项目所依赖的静态库不存在依赖于 CRT DLL 变体的变体，则应将项目保留为本机项目，并通过从本机项目调用的混合代码 DLL 提供托管代码扩展。

**托管编译与异常处理 (/EHa)**

当使用编译器开关 `/clr` 或 `/clr:pure` 时，必须考虑三种异常模型。显然，执行托管代码时可能会引发托管异常。从托管代码调用的本机函数可能会引发 C++ 异常或 Win32 结构化异常处理 (SEH) 异常。C++/CLI 支持在托管代码中处理所有这些异常。这将在本章后面讨论。编译器开关 `/EHs` 和 `/EHa` 可用于开启异常处理功能。`/EHs` 开关仅开启 C++ 异常处理。使用 `/EHa` 时，支持 C++ 异常和 Win32 SEH 异常。使用 `/clr` 和 `/clr:pure` 进行托管编译时需要 `/EHa` 开关。使用 `/EHs` 会导致编译器错误。

**与 C++/CLI 不兼容的功能**

“编辑并继续”是 Visual C++ 和其他一些语言中一个有争议的功能。它允许您在调试会话期间应用源代码修改。在调试器将控制权交还给被调试的应用程序之前，它会检查源文件是否已被修改。如果是这种情况，编译器和链接器会尝试确保根据源文件的修改来调整被调试的应用程序。许多开发人员质疑此功能，因为它支持“先编码，后思考”的方法，并且常常导致不完整且不可重复的测试。

如果您的项目中至少有一个文件是使用 `/clr` 或其任何变体编译的，则您将无法再使用“编辑并继续”功能。在本机项目中，“编辑并继续”需要特殊的调试信息，这些信息可以通过 `/ZI` 命令行选项生成。此开关与托管编译不兼容。您应该使用 `/Zi` 开关代替 `/ZI` 开关。此开关创建的调试信息不支持“编辑并继续”。

托管编译模型不支持的另一个功能是代码运行时检查，该功能可能会发出额外的代码，以避免本机代码中典型的某些陷阱。运行时检查可以通过命令行选项 `/RTCu`、`/RCTc` 和 `/RTCcsu` 在不同级别开启。所有这些标志都与托管编译不兼容。



编译器选项 `/Gm` 也与托管编译不兼容。该开关通过避免重新编译未受包含头文件修改影响的源文件，可以减少重建时间。托管编译缺少此开关可能会降低编译速度；然而，如果仅在必要时使用托管编译模型，这种开销在许多项目中可以忽略不计。

**回顾编译模型**

在继续讨论逐步迁移之前，请先查看表 7-3，该表总结了我在此讨论的托管编译模型之间的所有差异。

**表 7-3.** *编译模型对比*

| **/clr** | **/clr:pure** | **/clr:safe** |
| :--- | :--- | :--- |
| C++ 源代码能否编译为托管代码？ | 是 | 是 | 否 |
| 源代码能否使用本机类型？ | 是 | 是 | 否 |
| 生成的目标文件能否与本机目标文件链接以生成混合代码程序集？ | 是 | 否 | 可以，但会牺牲 `/clr:safe` 的优势 |
| 生成程序集中的托管代码能否验证为类型安全？（如果程序集需要在受限的 .NET 权限下执行，则此为必需项） | 否 | 否 | 仅当所有链接器输入均使用 `/clr:safe` 编译时 |
| 生成程序集能否从网络共享加载？ | 仅当调整默认安全设置时 | 仅当调整默认安全设置时 | 仅当所有链接器输入均使用 `/clr:safe` 编译时 |
| [www.it-ebooks.info](http://www.it-ebooks.info/) | | | |
| **第 7 章 ■ 使用 C++/CLI 通过托管代码扩展 Visual C++ 项目** | | | |
| **157** | | | |
| **/clr** | **/clr:pure** | **/clr:safe** |
| 是否必须由 OS 加载器加载程序集，所有依赖的 DLL 才能正确加载？ | 是 | 否 | 否，除非你生成的是混合代码程序集（因为其他使用 `/clr` 或本机代码编译的链接器输入） |
| 程序集能否通过 `System::Reflection::Assembly::Load[From]` 加载？ | DLL：是；EXE：否 | 是 | 可以，除非你生成的是混合代码 EXE |
| 生成程序集是否依赖于 C/C++ 运行时 DLL？ | 是 | 是 | 否，除非你生成的是混合代码程序集 |
| 该编译模型能否用于使用 .NET 功能扩展现有项目？ | 是 | 否 | 否 |
| 程序集能否向本机客户端导出函数？ | 是 | 否 | 否 |
| 该编译模型能否用于包装本机库？ | 可以，除非你想在自定义 CLR 环境（如 SQL Server 2005）中托管，或者必须在受限的 CAS 环境中执行 | 可以，但仅在极少数情况下有意义 | 可以，但工作量可能很大，并且仅当程序集在受限的 CAS 环境中执行时才有意义 |

**逐步操作**

接下来的章节将介绍我推荐的用于为 C++/CLI 重新配置项目的逐步方法。此方法具有以下几个目标：

*   **部分迁移与短迭代**——在此上下文中，迭代是指项目从一个可构建和可测试状态到下一个状态的时间范围。较短的迭代为你提供了更多测试项目输出的选项。如果测试失败，很可能是自上次迭代以来所做的更改导致的。这可以显著简化错误跟踪。
*   **最小化对现有代码的影响**。
*   **最小化托管执行的开销**。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图片 15](img/index-172_1.jpg)

**158**

**第 7 章 ■ 使用 C++/CLI 通过托管代码扩展 Visual C++ 项目**

**第 1 步：在项目级别修改设置**

要迁移到托管编译，你应该从修改项目级别的属性开始。项目级别的属性会被所有项目项（源文件）继承；但是，对于某个项目项，你可以显式覆盖继承的设置。你应该查看的第一个设置是 CRT 变体的选择。图 7-3 展示了如何查找和修改此设置。

**图 7-3.** *项目属性*

如前所述，确保使用 CRT 的 DLL 变体是一个必要条件。因此，修改此设置可能还需要修改链接器设置。



通常，您为调试配置选择 **/MDd**，为发布配置选择 **/MD**。与 CRT 的选择不同，此处提到的项目和项目项的所有其他设置，应为生成配置和发布配置（以及您在解决方案中可能定义的所有其他配置）进行相同指定。

我个人也倾向于在项目级别关闭生成用于“编辑并继续”的调试符号。为任何源文件生成带有“编辑并继续”信息的调试符号是没有意义的——无论这些文件是编译为本机代码还是托管代码。这些额外信息只会带来开销而无益处，因为“编辑并继续”功能不支持托管和混合代码程序集——

[www.it-ebooks.info](http://www.it-ebooks.info/)



**159**

无论是在托管调试会话还是本机调试会话中都不支持。要启用 **/Zi** 开关，请打开项目属性对话框，选择属性“配置属性” ➤ “C/C++” ➤ “常规” ➤ “调试信息格式”，并将其设置为“程序数据库 (/Zi)”。

我不建议在项目级别设置 **/clr** 或 **/clr:pure**。为避免不必要的开销，您应为所有现有源文件保留本机编译模型，并添加编译为托管代码的新文件。这可以最大限度地减少对现有代码的影响，并显著降低托管代码带来的开销，尤其是元数据和 JIT 编译的开销。

**第 2 步：创建第二个预编译头**

在开始编写使用托管类型和构造的代码之前，我建议进行进一步的准备工作。如果您的项目有一个预编译头（通常称为 `stdafx.pch`），您将无法将其用于编译为托管代码的文件。一个源文件只能使用以相同编译模型创建的预编译头。由于 `stdafx.pch` 是在未使用任何 `/clr` 开关的情况下创建的，因此它只能由编译为本机代码的文件使用。

要创建第二个预编译头，请向您的项目添加一个新的源文件。将其命名为 `stdafx_clr.cpp`。仅向该文件添加一行代码：

```cpp
#include "stdafx.h"
```

为 `stdafx_clr.cpp` 设置以下属性：

*   *C/C++* ➤ *预编译头* ➤ *创建/使用预编译头*：将此属性设置为 *创建预编译头 /Yc*。
*   *C/C++* ➤ *预编译头* ➤ *预编译头文件*：将此属性设置为 *$(IntDir)\$(TargetName)_clr.pch*。
*   *C/C++* ➤ *预编译头* ➤ *创建/使用 PCH 时使用文件*：将此属性设置为 *stdafx.h*。
*   *C/C++* ➤ *常规* ➤ *使用 CLR 支持编译*：将此属性设置为 *公共语言运行时支持 /clr*。
*   *C/C++* ➤ *代码生成* ➤ *基本运行时检查*：将此属性设置为 *默认值*。
*   *C/C++* ➤ *代码生成* ➤ *启用最小重新生成*：将此属性设置为 *否*。
*   *C/C++* ➤ *代码生成* ➤ *启用 C++ 异常*：将此属性设置为 *是，使用 SEH 异常 /EHa*。

同样，请确保为调试、发布以及您可能定义的任何其他配置指定这些设置。

当您预期要编写的托管代码需要与本机代码不同的类型时，您可以考虑创建一个 `stdafx_clr.h` 文件来构建预编译头。在这种情况下，您必须将 *C/C++* ➤ *预编译头* ➤ *创建/使用 PCH 时使用文件* 属性修改为 *stdafx_clr.h*。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**160**



**第 3 步：构建和测试**

您的项目现在已配置为生成混合代码程序集。如果您构建一个混合代码的 EXE 文件，并且链接器属性 *配置属性* ➤ *链接器* ➤ *常规* ➤ *注册输出* 设置为 *true*，您的项目将失败并显示以下错误消息：正在注册输出...

```
RegAsm : error RA0000 : Attempt to load an unverifiable executable with fixups (IAT with more than 2 sections or a TLS section.) (Exception from HRESULT: 0x80131019)
Project : error PRJ0050: Failed to register output. Please ensure you have the appropriate permissions to modify the registry.
```

正如错误消息所述，此错误发生在注册 EXE 文件时。在本机项目中，“注册输出”链接器属性用于通过 COM 注册工具 `RegSvr32.exe` 注册 COM 服务器。但是，由于 EXE 文件是一个 .NET 程序集，此链接器属性会导致启动一个名为 `RegAsm.exe` 的托管工具。`RegAsm.exe` 是一个旨在将托管类型注册为 COM 类型，以便本机客户端可以使用这些类型的工具。

为了执行 COM 注册，`RegAsm.exe` 使用 .NET 反射 API。当它尝试通过 `Assembly::LoadFrom` 加载混合代码的 EXE 程序集时，会失败，因为混合代码的 EXE 文件无法动态加载，正如本章前面所讨论的。只需将“注册输出”链接器属性设置为 *false* 即可解决此问题。

当您成功重新构建项目后，生成的 DLL 或 EXE 文件就是一个混合代码程序集。这会显著改变启动和关闭过程。因此，您应该对混合代码程序集进行一些测试。这些测试应在开发人员机器以及典型的客户端机器上运行。这些测试还应包括执行一些本机代码和托管代码部分。如果您的应用程序使用 COM，您应特别单步执行通过 `CoInitialize`、`CoInitializeEx` 或 `OleInitialize` 执行 COM 初始化的代码，因为 COM 有可能在 CLR 初始化期间已被初始化。如果由于 CLR 初始化了错误的 COM 单元类型而导致应用程序代码中的 COM 初始化失败，您应修改链接器属性 *配置属性* ➤ *链接器* ➤ *高级* ➤ *CLR 线程属性*。

如果您担心现有代码可能与 CLR 的某些服务冲突，则应进行一些额外的测试。例如，许多 C++ 开发人员担心 GC 可能对应用程序的响应性产生负面影响。要体验垃圾回收对代码的影响，您可以编写几行测试代码，启动一个线程来定期创建新的托管对象。如果此线程在应用程序启动时启动，则在执行本机代码时会定期进行垃圾回收。观察或测量应用程序的响应性可以为您提供有用的信息。要获取有关正在运行的应用程序的统计信息，可以使用 Windows 操作系统附带的性能监视器 (`PerfMon.exe`)。一个名为 *.NET CLR 内存* 的性能对象提供了各种对此情况有用的性能计数器。图 7-4 显示了如何在 `PerfMon.exe` 中检查有关 .NET 垃圾回收的统计信息。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 16](img/index-175_1.jpg)



**161**

**图 7-4.** *从 .NET CLR 内存性能对象中选择性能计数器* 如果您遇到程序集启动的其他问题，您可能会在第 12 章中找到有用的信息。

**第 4 步：添加使用 /clr 编译的额外源文件**

要实际实现使用托管构造的代码，您应添加另一个源文件并设置以下编译器开关：

*   *C/C++* ➤ *预编译头* ➤ *创建/使用预编译头*：将此属性设置为 *使用预编译头 /Yu*。
*   *C/C++* ➤ *预编译头* ➤ *预编译头文件*：将此属性设置为 *$(IntDir)\$(TargetName)_clr.pch*。
*   *C/C++* ➤ *常规* ➤ *使用 CLR 支持编译*：将此属性设置为 *公共语言运行时支持 /clr*。
*   *C/C++* ➤ *代码生成* ➤ *基本运行时检查*：将此属性设置为 *默认值*。



• *C/C++* ➤ *代码生成* ➤ *启用最小重新生成*：将此属性设置为*否*。

• *C/C++* ➤ *代码生成* ➤ *启用 C++ 异常*：将此属性设置为*是，使用 SEH 异常 /EHa*。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**162**



一旦你拥有了一个包含编译为托管代码的文件以及编译为本机代码的文件的项目，你就需要从编译为本机代码的函数中调用编译为托管代码的函数，反之亦然。如第 1 章所述，函数声明和类型声明足以实现从本机代码到托管代码以及反向的调用。第 9 章将详细讨论涉及托管/非托管转换的函数调用的所有内部机制。

**第 5 步：仅在必要时使用 /clr 编译现有文件** 尽管可以将现有源文件的编译模型从本机编译切换到 /clr，但应尽量避免这样做。然而，在某些情况下，你不得不采用这种方式。例如，如果你想通过 MFC 对 Windows Forms 的支持，在 MFC 项目中集成使用 .NET 的 Windows Forms API 构建的控件，则必须将承载 Windows Forms 控件的类编译为托管代码。

你应该意识到，更改现有文件的编译模型可能会改变全局变量和静态变量的初始化顺序。在编译为本机代码的源文件中定义的全局变量和静态变量，总是在编译为托管代码的源文件中定义的全局变量和静态变量之前被调用。在切换编译模型之前，你应该检查是否定义了全局变量或静态变量，以及它们是否依赖于其他初始化。在 ATL 项目中，你尤其需要将全局的 `_Module` 或 `_AtlModule` 变量保留在编译为本机代码的源文件中，以避免初始化问题。

通常，你不应该切换实现 `DllMain` 的文件的编译模型。

有关 `DllMain` 限制的更多信息，请阅读第 12 章。

在修改此编译器开关之后，但在添加新代码之前，你应该至少运行一次代码，以检查在应用程序启动或关闭期间是否抛出异常。

**处理跨托管-非托管边界的异常**

当你混合使用本机代码和托管代码时，经常会遇到这样的情况：在本机代码中抛出的异常必须在托管代码中处理，反之亦然。在本机代码中，有两种异常模型：C++ 异常处理和 Win32 SEH。在混合代码中，你还需要关注托管异常。.NET 中的异常处理架构与 Win32 SEH 模型有着显著的相似之处。这使得托管代码能够捕获本机 C++ 异常以及 SEH 异常。除了这些功能之外，如果需要，本机异常也可以映射到托管异常。

让我们从 Win32 SEH 异常开始。尽管以下代码使用了 SEH 异常，但它可以使用 `/clr` 进行编译：

```cpp
// ExceptionHandling1.cpp
// compile with "cl /clr ExceptionHandling1.cpp"
#include <excpt.h>
#include <windows.h>
// 正如我稍后将讨论的，不推荐使用 #pargma managed；它仅用于演示
// 跨托管/非托管边界抛出的异常，而无需使用两个源文件
```

[www.it-ebooks.info](http://www.it-ebooks.info/)



**163**

```cpp
#pragma managed (push, off)
int f()
{
    int i = 1;
    return 1 / --i;
}
#pragma managed (pop)

int main()
{
    __try
    {
        f();
    }
    __except(GetExceptionCode() == EXCEPTION_INT_DIVIDE_BY_ZERO ?
             EXCEPTION_EXECUTE_HANDLER :
             EXCEPTION_CONTINUE_SEARCH)
    {
        System::Console::WriteLine("Divide by zero exception");
    }
    return 0;
}
```

这段代码展示了 Win32 SEH 的三个部分：一个 try 块、一个异常过滤器和一个异常处理程序。当在 try 块中抛出异常时，会对异常过滤器进行评估。这个异常过滤器是一个表达式，用于确定异常处理的后续流程。如果它返回 `EXCEPTION_EXECUTE_HANDLER`，则执行处理程序。`EXCEPTION_CONTINUE_SEARCH` 表示该异常未被处理，并且会检查调用栈上的其他过滤器。从前面的 C++/CLI 代码生成的 IL 代码展示了 `main` 如何被分割为 try 块、异常过滤器和异常处理程序。

```cil
.method assembly static int32
        modopt([mscorlib]System.Runtime.CompilerServices.CallConvCdecl) main() cil managed
{
  .maxstack 2
  .locals (int32 filterResult)
  begin_:
    call       int32 modopt([mscorlib]System.Runtime.CompilerServices.CallConvCdecl) f()
    pop
    leave      return_

  theFilter_:
    pop
    // GetExceptionCode() == EXCEPTION_INT_DIVIDE_BY_ZERO ?
    //   EXCEPTION_EXECUTE_HANDLER :
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**164**



```cil
    //   EXCEPTION_CONTINUE_SEARCH
    call       int32 [mscorlib]System.Runtime.InteropServices.Marshal::GetExceptionCode()
    ldc.i4     0xc0000094 // EXCEPTION_INT_DIVIDE_BY_ZERO
    bne.un     notIntDivByZeroException_
    ldc.i4     1 // EXCEPTION_EXECUTE_HANDLER
    stloc      filterResult
    br         filterReturn_

  notIntDivByZeroException_:
    ldc.i4     0 // EXCEPTOIN_CONTINUE_SEARCH
    stloc      filterResult

  filterReturn_:
    ldloc      filterResult
    endfilter

  theHandler_:
    pop
    // Console::WriteLine("Divide by zero exception");
    ldstr      "Divide by zero exception"
    call       void [mscorlib]System.Console::WriteLine(string)
    leave      return_

  return_:
    // return 0;
    ldc.i4.0
    ret

  .try begin_ to theFilter_ filter theFilter_ handler theHandler_ to return_
} // end of method 'Global Functions'::main
```

尽管存在诸多相似之处，但托管代码和本机代码中的 SEH 仍有差异。例如，如果在异常过滤器内部抛出异常，其行为会有所不同。如果你通过 `_set_se_translator` 注册一个转换函数来自动将 Win32 SEH 异常转换为 C++ 异常，你应该意识到这只会影响非托管代码中的 catch 块。要查找有关异常处理差异的更多信息，请在 MSDN 文档中搜索文章“Differences in Exception Handling Behavior Under /CLR”。

**将 SEH 异常映射到 .NET 异常**

Win32 SEH 异常也可以作为 .NET 异常被捕获。在以下代码中，一个托管函数 (`main`) 调用了一个本机函数 (`f`)，该函数抛出了 SEH 异常 `EXCEPTION_INT_DIVIDE_BY_ZERO`。在 `main` 中，这个异常在一个处理 `System::Exception^` 类型异常的 catch 块中被捕获。

```cpp
// ExceptionHandling2.cpp
// compile with "cl /clr ExceptionHandling2.cpp"
```

[www.it-ebooks.info](http://www.it-ebooks.info/)



**165**

```cpp
// 正如我稍后将讨论的，不推荐使用 #pargma managed；它仅用于演示
// 跨托管/非托管边界抛出的异常，而无需使用两个源文件
#pragma unmanaged
int f()
{
    int i = 1;
    return (1 / --i);
}
#pragma managed

int main()
{
    try
    {
        f();
    }
    catch (System::Exception^ ex)
    {
        System::Console::WriteLine(ex->GetType()->FullName);
    }
}
```

如果你编译并执行此应用程序，catch 块中将输出类型名称 `System.DivideByZeroException`。大多数 SEH 异常代码将被映射到 `System::Runtime::InteropServices::SEHException` 类型。映射到 `System.DivideByZeroException` 是少数特殊情况之一。表 7-4 显示了存在特殊映射的 SEH 异常。

**表 7-4.** *将 SEH 异常映射到托管异常*

| **Win32 异常代码** | **十六进制值** | **托管异常** |
| :--- | :--- | :--- |
| EXCEPTION_ACCESS_VIOLATION | C0000005 | System::AccessViolationException |
| EXCEPTION_NO_MEMORY | C0000017 | System::OutOfMemoryException |
| EXCEPTION_ARRAY_BOUNDS_EXCEEDED | C000008C | System::IndexOutOfRangeException |
| EXCEPTION_FLT_DENORMAL_OPERAND | C000008D | |



System::FormatException

EXCEPTION_FLT_DIVIDE_BY_ZERO

C000008E

System::DivideByZeroException

EXCEPTION_FLT_INEXACT_RESULT

C000008F

System::ArithmeticException

EXCEPTION_FLT_INVALID_OPERATION

C0000090

System::ArithmeticException

EXCEPTION_FLT_OVERFLOW

C0000091

System::OverflowException

EXCEPTION_FLT_STACK_CHECK

C0000092

System::ArithmeticException

EXCEPTION_FLT_UNDERFLOW

C0000093

System::ArithmeticException

EXCEPTION_INT_DIVIDE_BY_ZERO

C0000094

System::DivideByZeroException

EXCEPTION_INT_OVERFLOW

C0000095

System::OverflowException

EXCEPTION_STACK_OVERFLOW

C00000FD

System::StackOverflowException

所有其他 SEH 异常

System::Runtime::

InteropServices::SEHException

[www.it-ebooks.info](http://www.it-ebooks.info/)

**166**



如表 7-4 所示，访问冲突（0xC0000005）会自动映射到 System::AccessViolationException。此异常类型是在 .NET 2.0 中引入的。在早期版本的 .NET 中，会改为抛出 System::NullReferenceException。由于这是一个重大变更，你可以使用如下所示的配置文件切换回旧行为：

<configuration>

<runtime>

<legacyNullReferenceExceptionPolicy enabled="1"/>

</runtime>

</configuration>

**捕获 C++ 异常**

通常，原生 C++ 异常处理的使用频率远高于 Win32 SEH。C++/CLI 不仅允许你在托管代码中捕获 C++ 异常，还允许你将 C++ 异常处理与托管异常处理混合使用。单个 try 块可以同时包含用于 C++ 异常和托管异常的 catch 块，如下代码所示：

// CPlusPlusExceptions.cpp

// 使用 "cl /clr CPlusPlusExceptions.cpp" 编译

using namespace System;

// 稍后我会讨论，#pragma managed 不推荐使用；它仅用于演示

// 跨托管/非托管边界抛出的异常，而无需使用两个源文件

#pragma managed(push, off)

void f()

{

throw 4;

}

#pragma managed(pop)

int main()

{

try

{

f();

}

catch (int i)

{

Console::WriteLine("int 异常，值={0}", i);

}

catch (Exception^ ex)

{

Console::WriteLine(ex->GetType()->FullName);

}

}

[www.it-ebooks.info](http://www.it-ebooks.info/)



**167**

此代码中的第一个 catch 块捕获类型为 int 的 C++ 异常，第二个 catch 块捕获任何符合 CTS 的托管异常。当抛出类型不是 int 的 C++ 异常时，CLR 的异常映射机制会检测到该异常并将其映射为托管异常。由于 C++ 异常的 SEH 异常代码（0xE06d7363）没有特殊处理，运行时将其映射为 SEHException。

你应该始终在捕获类型为 System::Object^、System::Exception^、System::SystemException^、System::Runtime::InteropServices::ExternalException^ 和 System::Runtime::InteropServices::SEHException^ 的托管异常之前捕获 C++ 异常。前四种提到的类型是 SEHException 的基类。如果抛出了 C++ 异常，并且找到了针对此处提到的某个异常的 catch 块，运行时会将异常映射为 SEHException。在以下代码中，针对 int 的异常处理程序将永远不会被执行：int main()

{

try

{

f();

}

catch (Exception^ ex)

{

Console::WriteLine(ex->GetType()->FullName);

}

catch (int i)

{

Console::WriteLine("int 异常，值={0}", i);

}

}

**在原生代码中捕获托管异常**

尽管可以在原生代码中捕获托管异常，但这很少有用。由于原生代码无法使用任何托管类型，你的异常处理程序无法获取有关其捕获的托管异常的信息。托管异常作为异常代码为 0xE0434F4D 的 Win32 SEH 异常被捕获。以下代码在原生代码中捕获 System::Exception：

// ExceptionHandling3.cpp

// 使用 "cl /clr ExceptionHandling3.cpp" 编译

#include <excpt.h>

#include <windows.h>

#include <iostream>

using namespace std;

void f()

{



throw gcnew System::Exception("向本机代码抛出的托管异常");

}

[www.it-ebooks.info](http://www.it-ebooks.info/)

**168**



// 正如我稍后将讨论的，不推荐使用 #pragma managed；此处仅用于演示

// 跨越托管/非托管边界抛出异常，而无需使用两个源文件

#pragma managed (push, off)

int main()

{

__try

{

f();

}

// ('àCOM') 计算结果为 0xE0434F4D

__except(GetExceptionCode() == ('àCOM') ?

EXCEPTION_EXECUTE_HANDLER :

EXCEPTION_CONTINUE_SEARCH

)

{

cout << "在本机代码中捕获到托管异常" << endl;

}

return 0;

}

#pragma managed (pop)

**混合编译的一般提示**

本章其余部分将介绍与混合代码开发相关的某些功能的潜力、限制及风险。

**避免使用 #pragma (un)managed**

Visual C++ 允许你在单个文件内更改编译模型。如果使用 /clr 编译，你可以使用 `#pragma unmanaged` 指定该指令之后的方法应编译为本机代码。相应地，`#pragma managed` 标记了编译为托管代码的函数段的开始。

void fManaged() // 如果使用 /clr，默认采用托管编译
{ /* ... */ }

#pragma unmanaged // 仅当使用 /clr 编译时才能使用
void fUnmanaged()
{ /* ... */ }

#pragma managed

[www.it-ebooks.info](http://www.it-ebooks.info/)



**169**

void fManaged()
{ /* ... */ }

在其他一些代码示例中，你可能还会看到以下略有不同的方法：
void fManaged() // 如果使用 /clr，默认采用托管编译
{ /* ... */ }

#pragma managed(push, off) // 也可用于本机编译
void fUnmanaged()
{ /* ... */ }

#pragma managed(pop)

void fManaged2()
{ /* ... */ }

在源文件中混合编译模型的选项用于实现 CRT 的某些托管部分。对于其他场景，我不推荐使用此功能，因为它可能导致访问未初始化的全局或静态变量。如果你实现 DLL，应特别避免此方法。第 12 章将提供有关此主题的更多信息。

**自动选择编译模型：避免警告 4793！**

还有一种在单个源文件中混合编译模型的选项，同样不推荐——使用无法映射到 IL 代码的 Visual C++ 语言特性的函数会自动编译为本机代码。使用内联汇编的代码（如下所示）是无法映射的明显示例：
__asm mov eax, 0;

由于 IL 指令集不识别 eax 寄存器，编译器无法将这些指令映射为 IL 指令。Visual C++ 的其他一些语言特性也无法映射到 IL，包括 setjmp、longjmp 以及处理器内部函数（如 `_ReturnAddress` 和 `_AddressOfReturnAddress`）。当编译器自动切换到本机编译模型时，会报告警告 4793。你应该通过将该函数移动到编译为本机代码的源文件来处理此警告。

**编译模型的预定义宏**

Visual C++ 有一些预定义宏，允许你检查编译模型。使用这些宏，可以在头文件被包含在编译为本机代码的源文件中时引发编译器错误，如下代码所示：

#ifndef _MANAGED
#error 头文件 xyz.h 需要托管编译。
#endif

[www.it-ebooks.info](http://www.it-ebooks.info/)

**170**



表 7-5 显示了不同宏及其根据编译模型的值：

**表 7-5.** *托管代码的预定义宏* **编译 __cplusplus_cli**

**_M_CEE**

**_M_CEE_PURE**

**_M_CEE_SAFE**

**_MANAGED**

**模型**

本机

未定义

未定义

未定义

未定义

未定义

/clr

未定义

未定义

/clr:pure

未定义

/clr:safe



/clr:oldsyntax 未定义

未定义

未定义

如下例所示，可以使用这些宏来检查不同的编译模型——不过，这种方式并不优雅：

#ifndef _MANAGED

#pragma message("选择了本机编译模型")

#endif

#if (defined(_M_CEE) && !defined(_M_CEE_PURE) && !defined(_M_CEE_SAFE))

#pragma message("正在使用 /clr 编译")

#endif

#if (defined(_M_CEE) && defined(_M_CEE_PURE) && !defined(_M_CEE_SAFE))

#pragma message("正在使用 /clr:pure 编译")

#endif

#ifdef _M_CEE_SAFE

#pragma message("正在使用 /clr:safe 编译")

#endif

**编译模型与模板**

在混合代码项目中，C++ 模板需要特别关注。模板通常定义在头文件中。在使用模板类型之前，必须包含定义该模板类型及其成员的头文件。当模板在编译为本机代码的文件中使用时，该模板类型的成员函数也会被编译为本机代码。

当使用模板的源文件被编译为托管代码时，模板的成员会被编译为托管代码。

当项目中的两个源文件使用相同的模板，并且两者采用不同的编译模型进行编译时，链接器将获得该模板函数的两个变体：一个编译为托管代码，另一个编译为本机代码。在这种情况下，由链接器决定选择哪个版本。为了避免跨托管-非托管边界的不必要方法调用，如果调用方是本机函数，链接器会选择函数的本机变体；如果调用方是托管函数，则选择托管变体。这意味着你的 DLL 或 EXE 文件中很可能同时存在函数的两个变体。

有时有人主张使用 `#pragma unmanaged` 来确保模板即使从托管代码调用也能编译为本机代码。如前所述，

[www.it-ebooks.info](http://www.it-ebooks.info/)



**171**

不推荐使用 `#pragma unmanaged`。在模板的上下文中，它们甚至更容易产生误导。以下代码展示了一种典型的尝试，即让模板即使被托管代码使用也编译为本机代码：

// templatesAndPragmaUnmanaged.cpp

// 构建命令：cl /clr templatesAndPragmaUnmanaged.cpp

#pragma managed (push, off)

#include <vector>

#pragma managed (pop)

using namespace std;

int main()

{

vector<int> vi;

vi.push_back(5);

}

如果你构建此应用程序，模板 `std::vector` 的成员（例如 `push_back` 函数）将被编译为本机代码。但是，如果项目中存在另一个源文件将 `vector<int>::push_back` 编译为托管代码，那么链接器在为 `main` 生成代码时，会选择托管变体而非本机变体。即使你已将 `vector` 包含在源文件的本机代码段中，托管变体仍会被选中。如果你希望确保模板被编译为本机代码，请确保从编译为本机代码的源文件中调用它。

**总结**

在开始迁移本机项目以便用托管类型进行扩展之前，你应该考虑这会带来哪些影响。在项目中使用托管构造意味着你的代码在运行时依赖于 CLR 2.0，并且托管代码部分在 CLR 的控制下执行。如果你知道如何使用 CLR 的所有服务，它们会很有帮助；但如果你不了解这些服务，它们也可能带来陷阱。例如，CAS 可能会阻止你通过网络共享运行代码。在大多数情况下，这些陷阱是可以避免的（例如，通过修改 .NET 安全配置）。

完成这些前期考虑后，你应该按照本章所述的分步说明来迁移项目。测试是此迁移过程的重要组成部分，因为它能让你发现之前未曾考虑到的场景。



项目迁移完成后，C++/CLI 的互操作功能允许你从本机函数调用托管函数，反之亦然。到目前为止使用的函数返回类型均为 void，且不带参数。下一章将介绍如何在迁移边界使用复杂本机类型，以及这样做的原因。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**此页故意留白**

[www.it-ebooks.info](http://www.it-ebooks.info/)

