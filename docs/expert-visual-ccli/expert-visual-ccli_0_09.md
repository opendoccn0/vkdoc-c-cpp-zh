# 第 9 章 托管-非托管

转换

**在**第 1 章中，我解释了跨互操作性边界调用函数可以像从本机代码调用本机函数一样简单。对于两个方向的互操作性，普通的方法声明就足够了。你可以简单地依赖 C++/CLI 编译器以正确的方式处理所有带有任何类型本机参数的方法调用。这些方法调用包括以下场景：

• 托管代码调用编译为本机代码的全局或静态函数

• 本机代码调用编译为托管代码的全局或静态函数

• 托管代码调用编译为本机代码的 C++ 类的成员函数

• 本机代码调用编译为托管代码的 C++ 类的成员函数

• 托管代码通过函数指针调用本机函数

• 本机代码通过函数指针调用托管函数

• 托管代码调用本机虚函数

• 本机代码调用托管虚函数



跨互操作边界自动支持所有这些类型的方法调用具有诸多优势。如果你是 C++/CLI 新手，此功能非常适合快速入门。即使你是一位经验丰富的 C++/CLI 开发者，与其他 .NET 语言相比，它也能为你节省大量时间。若要让代码在不借助 C++/CLI 互操作的情况下跨越托管-非托管互操作边界，通常需要手动编写大量代码，这是一项容易出错的任务。由于其他语言无法读取 C/C++ 头文件，因此必须手动定义与参数类型具有相同二进制布局的包装函数和包装类型。要访问原生类型的成员变量，你必须在托管包装类型中定义等效的字段。这同样是一项容易出错的任务。更糟糕的是，它可能会降低跨托管-非托管边界的方法调用性能。

**203**

[www.it-ebooks.info](http://www.it-ebooks.info/)

**204**



尽管 C++/CLI 互操作有诸多好处，但你仍需了解其在底层为你做了什么。这能让你避免一些陷阱，理解跨托管-非托管边界的方法调用的开销，并在必要时对这些方法调用进行微调。

**互操作、元数据和 Thunk**

每当函数跨托管-非托管边界被调用时，一个所谓的 *thunk* 会自动执行托管-非托管转换。要理解托管-非托管转换的两个方向，重要的是要认识到软件开发人员、构建工具（编译器和链接器）以及 CLR 在创建 thunk 时所扮演的角色，具体如下：

*   **开发人员的角色**：由于 C++/CLI 互操作的能力，开发人员的任务通常是最简单的：确保目标函数已被声明。这通常通过包含带有函数声明的头文件来完成。为了进行微调，也可以编写一些额外的代码专门用于控制托管-非托管转换。

*   **构建工具的角色**：在构建时，编译器和链接器将包含互操作信息的元数据嵌入到生成的程序集中。为此，它们会结合来自开发人员提供的代码、开发人员包含的头文件以及目标库的不同信息片段。

*   **CLR 的角色**：CLR 从程序集中读取互操作元数据，并在需要时使用它来生成 thunk。

为从原生代码到托管代码的调用生成的元数据，与为从托管代码到原生代码的调用生成的元数据有根本不同。两种互操作方向的 thunk 创建方式也存在差异。允许原生调用者调用托管函数的 thunk 在程序集加载时创建，而允许从托管代码调用原生代码的 thunk 则由 JIT 编译器按需动态创建。因此，我将分别讨论两个方向的互操作。

了解这些托管-非托管转换非常重要，因为调用没有此类转换的函数速度更快。避免不必要的托管-非托管转换是一项重要的性能优化策略。C++/CLI 互操作为你提供了比其他语言更多的选项来最小化转换。例如，你有多种选项来重构代码，以有效减少跨互操作边界的调用次数。有时，只需将函数实现从编译为原生代码的文件移动到使用 `/clr` 编译的文件中，就可以用一次转换替代多次转换。

然而，还有其他优化选项。要使用这些优化选项，有必要了解编译器和运行时在不同跨互操作边界调用场景下的行为。

为了避免分散的辅助信息，并只专注于生成的元数据等重要方面，我将从简单的 C 函数开始，而不是 C++ 类。

理解 C 函数如何跨互操作边界调用，有助于理解 C++ 类的成员函数如何被调用。出于同样的原因，在讨论跨互操作边界的虚函数调用之前，我将先讨论通过函数指针进行的互操作。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**205**

**从非托管代码调用托管函数**

图 9-1 显示了一个由两个源文件构建的简单应用程序：一个编译为原生代码，另一个编译为托管代码。在此应用程序中，编译为原生代码的 `main` 函数调用了托管函数 `fManaged` 和 `fManaged2`。

SampleApp.exe

// 编译时不使用 /clr

// 编译时使用 /clr

void __cdecl fManaged();

using namespace System;

void __stdcall fManaged2();

void __cdecl fManaged()

int main()

{

{

Console::WriteLine("fManaged called");

fManaged();

}

fManaged2();

}

void __stdcall fManaged2()

{

Console::WriteLine("fManaged2 called");

非托管 ➪ 托管

}

转换

**图 9-1.** *非托管代码调用托管代码* 可以在 `main` 中调用 `fManaged` 和 `fManaged2`，因为这两个函数都具有原生调用约定。为了执行从原生代码到托管代码的切换，`fManaged` 和 `fManaged2` 通过一个 thunk 被调用。

**非托管到托管转换的互操作元数据**

当托管函数具有原生调用约定时，编译器可以发出特殊的互操作元数据。以下列表显示了 `fManaged` 和 `fManaged2` 的 ILDASM 输出。在此代码中，你可以看到一个引用此互操作元数据的 IL 指令：

.method assembly static void

modopt(System.Runtime.CompilerServices.CallConvCdecl) fManaged() cil managed

{

**.vtentry 1 : 1**

.maxstack 1

ldstr "fManaged called"

call void [mscorlib]System.Console::WriteLine(string)

[www.it-ebooks.info](http://www.it-ebooks.info/)

**206**



ret

}

.method assembly static void

modopt(System.Runtime.CompilerServices.CallConvStdcall) fManaged2() cil managed

{

**.vtentry 2 : 1**

.maxstack 1

ldstr "fManaged2 called"

call void [mscorlib]System.Console::WriteLine(string) ret

}

此 ILDASM 输出中的两个函数都有一行以 `.vtentry` 开头。此 `.vtentry` 指令用于定义从原生代码调用托管函数所需的数据结构。术语 *vtentry* 代表“vtable 条目”，因为这些数据结构（如 C++ 类的 vtable）是函数指针数组。在进一步的解释中，我将把这些数据结构称为*互操作 vtable*。

对于全局函数 `fManaged` 和 `fManaged2`，分别创建了一个仅包含一个元素的独立互操作 vtable。`fManaged` 中的指令 `.vtentry 1 : 1` 指定原生客户端可以通过调用第一个互操作 vtable 的第一个槽位中的地址来调用 `fManaged`。对于 `fManaged2`，`.vtentry` 指令指定应调用第二个 vtable 的第一个槽位。

互操作 vtable 在程序集中有固定位置，并在程序集（在此例中为示例应用程序）加载时进行初始化。初始化互操作 vtable 所需的所有信息都可以在程序集清单中找到。

以下是示例应用程序程序集清单中有趣的部分：

// 映像基址：0x00400000

...

.vtfixup [1] int32 retainappdomain at D_00007000 // 06000001

.vtfixup [1] int32 retainappdomain at D_00007004 // 06000002

.vtfixup [1] int32 retainappdomain at D_00007028 // 06000004

.vtfixup [1] int32 retainappdomain at D_0000702C // 06000018



从第一行的注释可以推断，EXE 文件加载在地址 0x00400000 处。对于第一个虚函数表，元数据提供了从相对虚拟地址 (RVA) 0x7000 到元数据标记 06000001 的映射。运行时可以利用此信息为 fManaged 生成一个非托管到托管的转换代码。

RVA 是相对于映像基址 0x00400000 的。因此，目标函数 fManaged 的转换代码的函数指针可以在虚拟地址 0x00407000 处找到。要找到 fManaged2 的转换代码，你需要查看虚拟地址 0x00407004。

元数据标记标识了托管目标函数。如第 4 章所述，程序集将元数据存储在各种元数据表中。对于函数，有一个特殊的元数据表。在所有元数据表中，行由一个称为*元数据标记*的 32 位值标识。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**207**

函数和方法元数据表中条目的元数据标记具有模式 0x06??????。

当加载程序集时，CLR 会遍历该程序集的所有 .vtfixup 条目。对于每个 .vtfixup 条目，它会动态创建一个指向目标函数的转换代码，并将指向该转换代码的指针存储在由 .vtfixup 条目的 RVA 指定的互操作性虚函数表中。

**默认调用约定**

在前面的示例应用程序中，本机客户端可以调用 fManaged 和 fManaged2，因为这两个函数都具有本机调用约定：fManaged 是一个 __cdecl 函数，而 fManaged2 具有 __stdcall 调用约定。也可以使用称为 __clrcall 的托管调用约定来定义托管函数。

具有 __clrcall 调用约定的函数不能被本机客户端调用。

因此，编译器和链接器不会为 __clrcall 函数生成互操作性虚函数表。在 __clrcall 函数的 ILDASM 输出中，你不会找到 .vtentry 指令，并且清单中也不会包含该函数的 .vtfixup 元数据行。

如果你在声明或定义函数时没有显式指定调用约定，编译器将选择一个默认调用约定。此默认调用约定取决于编译模型和其他编译标志。

如果你编译为本机代码（不使用任何 /clr 编译器开关），则像 fManaged 这样的全局函数和本机类的静态成员函数的默认调用约定是 __cdecl。编译器开关 /Gd、/Gr 和 /Gz 可以更改默认调用约定。

表 9-1 显示了在使用 /clr 编译时托管函数调用约定的不同选项。

**表 9-1.** *托管函数的调用约定* **__cdecl**

**__stdcall**

**__thiscall**

**__clrcall**

**托管类型的所有成员函数**

不允许

不允许

允许

强制

**非静态托管成员函数**

允许

允许

如果函数没有托管类型参数则为默认值

如果函数有托管类型参数则为默认值

**非托管类型的静态托管成员函数**

如果函数没有托管类型参数则为默认值

允许

不允许

如果函数有托管类型参数则为强制

**全局函数**

如果函数没有托管类型参数则为默认值

允许

不允许

如果函数有托管类型参数则为强制

表 9-1 没有提及 __fastcall 调用约定，因为当前版本的 CLR 不支持从托管代码调用 __fastcall 函数。如果你使用 /clr 或其任何变体进行编译，则不能声明或使用 __fastcall 函数。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**208**



要从托管代码调用 __fastcall 函数，你必须创建一个具有其他调用约定的本机包装函数。幸运的是，Win32 API 和许多其他基于 C 的库不使用此调用约定。对于 C++ 类，这不是问题，因为 __fastcall 不是成员函数的有效调用约定。

对于编译模型 /clr:pure 和 /clr:safe，关于本机调用约定有进一步的限制。如果你使用 /clr:pure 编译，则不能实现具有本机调用约定的托管函数——只能实现 __clrcall 函数。但是，当你使用 /clr:pure 编译时，仍然可以声明具有 __cdecl、__stdcall 和 __thiscall 调用约定的函数。（这为互操作性的另一个方向打开了大门：从托管代码调用本机函数，这将在本章后面讨论。）

如果你使用 /clr:safe 编译，则只能定义和调用 __clrcall 函数。

调用具有本机调用约定的函数意味着编译器会生成不可验证的 IL 代码。（对于 /clr:safe 的这个限制有一个例外，但它仅具有理论价值，因此在此不讨论。）

**本机到托管转换的隐式优化**

当直接进行托管函数调用时，编译器和链接器能够自动执行优化。根据托管函数的使用情况，编译器可以优化掉通过转换代码进行的调用，或者优化掉生成这些转换代码的 .vtfixup 元数据。在以下各节中，我将讨论一些有助于你理解这些优化的场景。

**本机和托管调用方**

具有本机调用约定的托管函数可以通过两种不同的方式调用。尽管函数 fManaged 和 fManaged2 具有本机调用约定，但它们可以直接从托管客户端调用。如图 9-2 所示，仅当本机调用方调用托管函数时才使用转换代码。

**图 9-2.** *fManaged 可以有本机和托管调用方*

[www.it-ebooks.info](http://www.it-ebooks.info/)



**209**

**仅托管调用方**

以下代码显示了另一种特殊情况。尽管函数 fManaged 具有本机调用约定，但它不会被本机函数调用：

// OnlyManagedCallers.cpp

// 使用 "cl /clr OnlyManagedCallers.cpp" 构建

using namespace System;

void __stdcall fManaged()

{

Console::WriteLine("fManaged called");

}

int main()

{

fManaged();

}

当编译器可以确定具有本机调用约定的托管函数仅从托管代码调用时，则不需要互操作性元数据。因此，在前面的代码中，尽管使用了本机调用约定，编译器和链接器不会为 fManaged 发出 vtfixup 元数据。这减少了程序集加载时间，因为在加载程序集时需要创建的从非托管到托管的转换代码更少，并且需要初始化的互操作性虚函数表也更少。

如前所述，也可以显式告诉编译器不应生成 vtentry 和 vtfixup。这可以通过使用名为 __clrcall 的新调用约定来完成：

void __clrcall fManaged()

{

// ...

}

任何从本机代码调用具有 __clrcall 调用约定的托管函数的尝试都将失败。由于关键字 __clrcall 仅在使用 /clr[:*] 编译时有效，你甚至不能在编译为本机代码的文件中声明 __clrcall 函数。在 #pragma unmanaged 部分中尝试调用 __clrcall 函数将导致编译器错误 C3642，该错误不言自明：“无法从本机代码调用具有 __clrcall 调用约定的函数。”



乍一看，`__clrcall` 调用约定似乎并非必要，因为只有当托管函数采用本机调用约定并被本机代码调用时，编译器才会生成 `vtfixup` 元数据。然而，如果你在 C++ 中使用虚函数的本机函数指针，使用此调用约定可以带来重要的性能提升。这将在后面的“使用函数指针传递托管-本机边界”和“使用虚函数调用传递托管-本机边界”章节中讨论。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**210**



**从托管代码调用本机函数**

正如本机代码调用托管代码一样，当托管函数调用本机代码时，也会创建互操作性元数据。这种互操作性元数据称为 P/Invoke 元数据。*P/Invoke* 代表“平台调用”。如果你曾实现过从其他 .NET 语言调用本机函数的代码，你可能熟悉这个术语，因为在其他语言中，你必须手动编写生成 P/Invoke 元数据的代码。

除非你需要处理少数特殊情况，否则 C++/CLI 会根据 C/C++ 函数声明自动生成 P/Invoke 元数据。其他 .NET 语言不能直接使用 C++ 类型；因此，它们通常必须使用 P/Invoke 层内置的类型封送处理功能。使用 P/Invoke 层提供的类型封送处理是一项开销很大的操作。由于 C++/CLI 可以直接使用 C++ 类型（如第 8 章所述），C++/CLI 编译器生成的 P/Invoke 元数据通常会产生比手动为其他语言编写的 P/Invoke 元数据快得多的转换代码（thunks）。

根据编译模型和目标函数的位置，生成的 P/Invoke 元数据的内容可能会有所不同。为了深入理解 P/Invoke 层、其开销及其优化选项，有必要逐一审视每种场景。

**从托管代码调用本地本机函数**

我将讨论的第一个场景是，同一程序集中的托管函数调用本机函数。图 9-3 展示了此场景。

**图 9-3.** *托管代码调用本地本机代码* 为了在 main 中调用 fNative，编译器会发出一个 CALL 指令，就像调用托管函数一样：

.method assembly static int32 main() cil managed

{

.maxstack 1

// fNative();

call fNative()

[www.it-ebooks.info](http://www.it-ebooks.info/)



**211**

// return 0;

ldc.i4.0

ret

}

程序集的元数据中有一个托管函数，以允许这样的 CALL 指令。这个托管函数被称为 P/Invoke 函数。尽管此元数据看起来像一个函数，但它不包含 IL 代码；它只包含构建托管到非托管转换代码（thunk）所需的信息。以下代码展示了 fNative 的 P/Invoke 函数：

.method public static pinvokeimpl(stdcall) fNative () native unmanaged preservesig

{

.custom instance void

[mscorlib]System.Security.SuppressUnmanagedCodeSecurityAttribute::.ctor()

= ( 01 00 00 00 )

// Managed TargetRVA = 0x00001000

}

在这段代码的第一行，你可以看到该函数是一个 P/Invoke 函数，因为它使用了 IL 关键字 `pinvokeimpl`。与编译为 IL 代码的函数相比，P/Invoke 函数还具有 `native` 和 `unmanaged` 标志，因为目标函数 fNative 包含的不是由运行时生成的，而是由 C++ 编译器生成的本机代码。

由于托管调用者和本机目标函数被链接到同一个程序集中，目标函数的 RVA 存储在 P/Invoke 元数据中，如函数体中的注释所示。当第一次调用 fNative 时，其 P/Invoke 元数据会被 JIT 编译。此 JIT 编译的结果是一个托管到本机的转换代码（thunk）。

请注意，P/Invoke 函数还包含一个特殊属性：`System::Security::SuppressUnmanagedCodeSecurityAttribute`。这个属性是一个强大的优化手段。没有它，JIT 编译器将生成一个在调用 fNative 之前执行安全检查的转换代码（thunk）。这些安全检查仅在你的代码被沙盒程序集调用时才相关。在没有这些安全检查的情况下生成的转换代码（thunk），其执行速度至少比带有这些检查的转换代码（thunk）快十倍。

你可以使用链接器标志 `/CLRUNMANAGEDCODECHECK` 为代码中所有自动生成的 P/Invoke 方法关闭此属性的生成。然而，考虑到性能损失，我建议仅在特殊的沙盒场景（此处不涉及）中使用此选项。

**调用从 DLL 导入的本机函数**

如果你调用从 DLL 导入的本机函数，也会生成 P/Invoke 元数据。以下代码展示了此场景的一个示例：

// AutoPInvoke.cpp

// 使用 "CL /clr AutoPInvoke.cpp" 编译

// 或使用 "CL /clr:pure AutoPInvoke.cpp" 编译

// 通过包含 windows.h，声明了 Beep 函数

#include <windows.h>

[www.it-ebooks.info](http://www.it-ebooks.info/)

**212**



// 此行将 kernel32.dll 的导入库添加到链接输入列表中

#pragma comment(lib, "kernel32.lib")

int main()

{

Beep(440, 100);

}

当你使用 /clr 编译前面显示的 AutoPInvoke 示例时，生成的 P/Invoke 元数据类似于同一程序集中本机函数的 P/Invoke 函数：

.method public static pinvokeimpl(lasterr stdcall)

int32 Beep(

uint32 modopt([mscorlib]System.Runtime.CompilerServices.IsLong) A_0, uint32 modopt([mscorlib]System.Runtime.CompilerServices.IsLong) A_1

) native unmanaged preservesig

{

.custom instance void

[mscorlib]System.Security.SuppressUnmanagedCodeSecurityAttribute::.ctor()

= ( 01 00 00 00 )

// Managed TargetRVA = 0x0000243A

}

除了方法签名不同之外，Beep 的 P/Invoke 函数与前面示例中 fNative 的 P/Invoke 函数只有一个区别。在 Beep 的元数据中，你可以看到 `pinvokeimpl(lasterr stdcall)` 而不是 `pinvokeimpl(stdcall)`。我将在本章后面的“优化转换代码（Thunks）”部分讨论这个 `lasterr` 标志。

尽管有相似之处，但还有另一个方面需要解释。本机函数 Beep 并不位于应用程序中，而是位于一个依赖的 DLL（kernel32.dll）中。然而，P/Invoke 元数据引用的是一个相对于已加载应用程序的 RVA——而不是相对于依赖的 DLL。

如第 7 章所述，使用 /clr 编译的程序集以及编译为本机代码的程序集，对于所有导入的 DLL 都具有加载时依赖关系（与使用 /clr:pure 或 /clr:safe 编译的程序集相反）。对于使用 /clr 创建的 AutoPInvoke.exe，dumpbin 工具显示以下导入信息：

Microsoft (R) COFF/PE Dumper Version 8.00.50727.42

Copyright (C) Microsoft Corporation. All rights reserved.

Dump of file AutoPInvoke.exe

File Type: EXECUTABLE IMAGE

Section contains the following imports:

[www.it-ebooks.info](http://www.it-ebooks.info/)



**213**

MSVCR80.dll

... 此处为清晰起见，省略了关于 MSVCR80.dll 的更多信息 ...

**KERNEL32.dll**

**403000 Import Address Table**

4066F8 Import Name Table

0 time date stamp

0 Index of first forwarder reference

Import functions table for KERNEL32.dll:

**1F Beep**

34A SetUnhandledExceptionFilter

... 此处为清晰起见，省略了 kernel32.dll 导入函数列表的其余部分 ...

此处为清晰起见，省略了其他导入的 DLL ...



当应用程序启动时，会创建一个新进程。用于进程和 DLL 的操作系统加载器会将 EXE 文件和导入的 DLL 加载到虚拟内存中。对于每个加载的 DLL，操作系统加载器会遍历导入函数列表，确定每个导入函数的虚拟地址，并将其写入所谓的*导入地址表*。从 AutoPInvoke.exe 的 dumpbin 输出可以推断，kernel32.dll 的导入地址表起始地址为 0x403000。在 kernel32.dll 加载完成后，导入地址表包含了所有导入函数的地址。由于 Beep 是导入函数列表中的第一个函数，因此 Beep 的地址位于虚拟内存中的 0x403000 处。SetUnhandledExceptionFilter（第二个函数）的地址可以在 0x403004 处找到，以此类推。

为了使转换代码能够调用 Beep 函数，C++/CLI 编译器会自动生成一条指令的存根函数，该函数仅跳转到导入地址表第一个条目所指向的函数：

地址 代码

0040243A jmp dword ptr [__imp__Beep@8 (403000h)]

请注意，在此处使用的 AutoPInvoke 示例中，Beep 的 P/Invoke 元数据的 TargetRVA 为 0000243A。如果将应用程序的基地址 0x400000 加上此 TargetRVA，可以明显看出转换代码指向了这个简单的存根函数。

如果使用 `/clr:pure` 编译此文件，元数据将不再包含 TargetRVA 信息。如下面的 ILASM 输出所示，`pinvokeimpl` 说明符不再包含本地地址，而是包含了另一条信息。

.method public static pinvokeimpl("KERNEL32.dll" lasterr stdcall) int32 Beep(

uint32 modopt([mscorlib]System.Runtime.CompilerServices.IsLong) A_0, uint32 modopt([mscorlib]System.Runtime.CompilerServices.IsLong) A_1

) cil managed preservesig

{

[www.it-ebooks.info](http://www.it-ebooks.info/)

**214**



.custom instance void

[mscorlib]System.Security.SuppressUnmanagedCodeSecurityAttribute::.ctor()

= ( 01 00 00 00 )

}

由于现在使用的 P/Invoke 元数据中没有提供 RVA，JIT 编译器在生成转换代码时必须寻找其他方式来确定 Beep 的地址。为了生成转换代码，JIT 编译器必须加载目标 DLL（除非之前已加载过）。要找到目标函数的虚拟地址，必须调用 `GetProcAddress`。一旦获得此信息，就可以创建转换代码。这种方法意味着依赖的 DLL 现在是在需要时按需加载，而不是在启动时自动加载。

由于使用 `/clr:safe` 编译的代码不能使用指针、原生类、结构体、枚举或联合体，因此如果要编译为可验证的 IL 代码，就不能包含 `windows.h`。但是，你可以手动实现一个 P/Invoke 函数。以下代码生成的 P/Invoke 元数据与使用 `/clr:pure` 编译的示例完全相同：

// ManualPInvoke.cpp

// 编译命令："CL /clr:safe ManualPInvoke.cpp"

using namespace System::Security;

using namespace System::Runtime::InteropServices;

[SuppressUnmanagedCodeSecurity]

[DllImport("KERNEL32.dll",

SetLastError=true,

CallingConvention=CallingConvention::StdCall)]

int Beep(unsigned long, unsigned long);

int main()

{

Beep(440, 100);

}

如果使用 `/clr` 或 `/clr:pure` 编译，通常会更倾向于使用自动生成的 P/Invoke 函数。然而，在讨论微调托管与非托管转换以及自定义 P/Invoke 封送处理时，我会提到一些可能需要考虑定义手动 P/Invoke 函数的情况。

**跨托管与非托管边界调用 C++ 类**

刚接触 C++/CLI 的开发人员有时会混淆托管类以及其成员函数被编译为托管代码的原生类。即使 C++ 类的所有成员函数都被编译为托管代码，生成的类仍然是 C++ 类型，而不是托管类型。



然而，如果原生代码调用原生类的成员函数，将原生类的所有成员函数编译为托管代码可能会引发原生-托管转换。图 9-4 所示的应用程序给出了一个示例：

[www.it-ebooks.info](http://www.it-ebooks.info/)



**215**

**图 9-4.** *编译为托管代码的原生类可被原生客户端使用。*

IL 元数据无法识别 C++类。因此，C++/CLI 编译器为 SampleClass 的两个成员函数生成了两个具有修饰名称 SampleClass.F1 和 SampleClass.F2 的全局函数。由于 F1 和 F2 是 SampleClass 的非静态成员函数，它们具有一个隐藏的 this 指针参数，类型为 SampleClass * const。为了定义这两个方法的参数，C++/CLI 编译器生成了一个托管代理类型，如第 8 章所述：

.class private sequential ansi sealed beforefieldinit SampleClass extends [mscorlib]System.ValueType

{

.pack 0

.size 1

// [NativeCppClassAttribute]

.custom instance void

[mscorlib]System.Runtime.CompilerServices.NativeCppClassAttribute::.ctor()

= ( 01 00 00 00 )

// 此处省略其他属性以保持清晰

}

在示例应用程序中，两个成员函数均从原生代码调用。因此，编译器为 SampleClass.F1 和 SampleClass.F2 生成了.vtentry 和.vtfixup 元数据：

.method assembly static void

modopt(System.Runtime.CompilerServices.CallConvThiscall) SampleClass.F1(valuetype SampleClass*

[www.it-ebooks.info](http://www.it-ebooks.info/)

**216**



modopt([mscorlib]System.Runtime.CompilerServices.IsConst) modopt([mscorlib]System.Runtime.CompilerServices.IsConst) A_0) cil managed

{

.vtentry 1 : 1

// ... 此处省略 SampleClass::F1 的托管代码以保持清晰

}

.method assembly static

void modopt(System.Runtime.CompilerServices.CallConvStdcall) SampleClass.F2(valuetype SampleClass*

modopt([mscorlib]System.Runtime.CompilerServices.IsConst) modopt([mscorlib]System.Runtime.CompilerServices.IsConst) A_0) cil managed

{

.vtentry 2 : 1

// ... 此处省略 SampleClass::F2 的托管代码以保持清晰

}

与全局函数类似，编译器生成一个互操作 vtable，其中包含指向非托管到托管 thunk 的地址。当程序集加载时，CLR 生成 thunk 并将其地址存储在互操作 vtable 中。然后，原生调用者可以使用互操作 vtable 来调用调用成员函数的 thunk。

如果切换上述示例中源文件的编译模型，原生成员函数将由托管客户端调用。因此，在这种情况下将生成以下 P/Invoke 元数据：

.method public static pinvokeimpl()

void modopt([mscorlib]System.Runtime.CompilerServices.CallConvThiscall) SampleClass.F1(valuetype SampleClass*

modopt([mscorlib]System.Runtime.CompilerServices.IsConst) modopt([mscorlib]System.Runtime.CompilerServices.IsConst) A_0) native unmanaged preservesig

{

.custom instance void

System.Security.SuppressUnmanagedCodeSecurityAttribute::.ctor()

= ( 01 00 00 00 )

// 托管 TargetRVA = 0x00001000

}

[www.it-ebooks.info](http://www.it-ebooks.info/)



**217**

**使用函数指针跨越原生-托管边界**

函数指针也可用于双向跨越互操作边界。图 9-5 展示了一个简单的应用程序，其中托管入口点 main 通过函数指针调用原生函数 fTarget。

**图 9-5.** *托管代码通过函数指针调用原生代码* 对于函数 main，C++/CLI 编译器生成以下 IL 代码：

.method assembly static int32

modopt([mscorlib]System.Runtime.CompilerServices.CallConvCdecl) main() cil managed

{

.maxstack 1

.locals (method unmanaged stdcall void

modopt(System.Runtime.CompilerServices.CallConvStdcall) *() pfn)

// PFN pfn = &fManaged;

ldsfld int32** __unep@?fTarget@@$$FYGXXZ$PST04000001

stloc pfn

// pfn();

ldloc pfn



**calli unmanaged stdcall void**

**modopt(System.Runtime.CompilerServices.CallConvStdcall)()**

// return 0;

ldc.i4.0

ret

}

[www.it-ebooks.info](http://www.it-ebooks.info/)

**218**



请注意，编译器生成了一个带有修饰名称 `__unep@?fTarget@@$$FYGXXZ$PST04000001` 的全局变量。该变量存储了指向原生函数 `fTarget` 的指针。使用 `CALLI` 指令通过函数指针执行对 `fTarget` 的调用。（`CALLI` 是“间接调用”的缩写。）即使此处是从托管代码调用原生函数，也不会生成 P/Invoke 元数据。构建转换代码所需的所有元数据都包含在 `CALLI` 指令的操作数中。这包括调用约定和函数参数。

如果切换两个源文件的编译模型，使 `main` 编译为原生代码，`fTarget` 编译为托管代码，编译器会为 `fTarget` 生成 `.vtentry` 和 `.vtfixup` 元数据，以及一个互操作 vtable。原生调用方可以通过互操作 vtable 调用 `fTarget`。

下一个简单程序展示了函数指针的一个有趣方面：

// PtrToManagedFunc.cpp

// 使用 "cl /clr PtrToManagedFunc.cpp" 编译

void __cdecl fManaged() {}

void __cdecl fManaged2() {}

typedef void (__cdecl* PFN)();

int main()

{

PFN pfn = &fManaged;

}

在这段代码中，`fManaged` 和 `fManaged2` 都没有被调用。然而，`main` 中的代码将 `fManaged` 的地址存储在一个本地 `__cdecl` 函数指针变量中。这个变量可以传递给一个原生函数。为了让接收此指针的原生函数能够调用 `fManaged`，该函数指针并不指向 `fManaged`，而是指向 `fManaged` 的原生到托管转换代码。如前所述，创建此转换代码需要 `.vtentry` 和 `.vtfixup` 元数据以及一个互操作 vtable。对于 `fManaged2`，不会创建互操作元数据，因为其地址未在程序中使用。

如果托管函数的指针确实被传递给了原生代码，则生成的互操作元数据对于创建所需的转换代码是必要的。但是，如果你仅在托管代码中使用函数指针，那么互操作元数据和转换代码就成了开销。

避免这种开销非常简单。请记住，托管函数可以被原生代码通过转换代码调用，也可以被托管代码直接调用（无需转换代码）。由于托管代码可以在不使用转换代码的情况下调用 `fManaged`，因此也可以定义一个指向 `fManaged2` 的 `__clrcall` 函数指针。这个简单的修改避免了为 `fManaged` 生成互操作元数据：

// ManagedPtrToManagedFunc.cpp

// 使用 "cl /clr ManagedPtrToManagedFunc.cpp" 编译

void __cdecl fManaged() {}

void __cdecl fManaged2() {}

[www.it-ebooks.info](http://www.it-ebooks.info/)



**219**

typedef void (__clrcall* PFN)();

int main()

{

PFN pfn = &fManaged;

}

由于变量 `pfn` 现在只能被托管代码使用，因此不需要互操作元数据或互操作 vtable。

使用 `__clrcall` 代替原生调用约定可以是一项重要的性能优化，因为它可以避免所谓的双重转换问题，图 9-6 中的示例程序演示了这一点。

**图 9-6.** *通过函数指针调用具有原生调用约定的函数* 在这段代码中，托管函数 `main` 通过函数指针调用了一个原生函数 (`fNative`) 以及一个托管函数 (`fManaged`)。该函数指针被定义为 `__cdecl` 函数指针。

在 `main` 中，定义了一个类型为 `PFN` 的局部变量 `pfn`。首先，`pfn` 被初始化为表达式 `&fNative`。由于 `main` 编译为托管代码，而目标函数是原生代码，该表达式将自动返回一个指向托管到原生转换代码的指针，该转换代码

[www.it-ebooks.info](http://www.it-ebooks.info/)

**220**



调用 `fNative`。当通过 `pfn` 调用该函数时，此转换代码执行必要的托管到原生转换。

由于表达式 `&fManaged` 返回的函数指针是一个具有原生调用约定的函数指针，它可以被传递给原生代码。因此，表达式 `&fManaged` 返回一个指向原生到托管转换代码的指针。由于原生到托管转换代码可以被原生代码直接调用，因此它是一个非托管函数。

当托管代码想要通过函数指针调用原生到托管转换代码时，它必须使用一个托管到原生转换代码。这导致不是从托管代码直接调用 `fManaged`（无需转换），而是通过两次转换来调用 `fManaged`。这个问题被称为*双重转换*。

为了避免双重转换问题，只要可能，就应该使用基于 `__clrcall` 的函数指针，而不是具有原生调用约定的函数指针。

**通过虚函数调用跨越托管-原生边界**

C++ 程序员通常更喜欢调用虚函数，而不是使用原生函数指针。虚函数可以编译为原生代码或托管代码。虚函数的调用方可以是原生调用方或托管调用方。这为更多的互操作场景留下了空间：原生调用方可以调用托管虚函数，托管调用方也可以调用原生虚函数。图 9-7 展示了一个原生调用方调用托管虚函数的例子。

**图 9-7.** *从原生代码调用托管虚函数*

[www.it-ebooks.info](http://www.it-ebooks.info/)



**221**

由于虚函数的调用方是原生调用方，它只需从 vtable 中选取一个函数指针来调用虚函数。当一个虚函数被编译为托管代码时，指向转换代码的指针必须出现在 vtable 中。为了创建此转换代码，编译器为 `SampleClass` 的方法 `F1` 和 `F2` 生成 `.vtentry` 和 `.vtfixup` 元数据：

.method assembly static void

modopt([mscorlib]System.Runtime.CompilerServices.CallConvThiscall) SampleClass.F1(

valuetype SampleClass*

modopt([mscorlib]System.Runtime.CompilerServices.IsConst) modopt([mscorlib]System.Runtime.CompilerServices.IsConst) this

) cil managed

{

**.vtentry 1 : 1**

// 为清晰起见，此处省略了 IL 代码

}

图 9-8 展示了托管-非托管转换和虚函数调用的相反方向。这里，一个托管调用方 (`main`) 调用了一个原生虚函数 (`F2`)。

**图 9-8.** *从原生代码调用托管虚函数* 为了调用原生虚函数 `F2`，托管调用方使用第 8 章讨论的用于虚拟内存访问的 IL 指令，从 vtable 中确定虚函数指针的地址。一旦获得虚函数指针，就可以通过 `CALLI` 指令调用该函数。对于调用 `p->F2()`，编译器发出以下 IL 代码：

ldloc p // 将 SampleClass 指针压入栈（稍后用作调用的 this 参数）

[www.it-ebooks.info](http://www.it-ebooks.info/)

**222**



ldloc p // 将 SampleClass 指针压入栈以获取 vtable 指针 ldind.i4 // 检索 vtable 指针

ldc.i4 4 // F2 是第二个虚函数 => vtable 中的偏移量为 4

add // 将此偏移量加到 vtable 指针上，以确定

// 可以找到虚函数指针的地址 ldind.i4 // 从地址加载虚函数指针

// 通过其指针调用虚函数

calli unmanaged stdcall void

modopt(System.Runtime.CompilerServices.CallConvStdcall)(native int) **虚函数与双重转换**

在原生函数指针上下文中描述的双重转换问题，当从托管代码调用托管虚函数时也可能发生。图 9-9 展示了一个例子。



**图 9-9.** *从本机代码调用托管虚函数* 在此示例中，`main` 函数和 `SampleClass` 的虚函数均被编译为托管代码。由于本机调用方也可能调用这些虚函数，因此 `SampleClass` 虚表中的条目是指向“非托管到托管”转换函数的函数指针。当托管代码调用此类虚函数时，它首先从虚表中选取对应的虚函数指针。要通过该函数指针调用虚函数，则需要一个“托管到非托管”转换函数，因为虚表条目指向的是“非托管到托管”转换函数，而后者本身是一个非托管函数。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**223**

在此场景中，托管代码通过两次转换来调用托管函数 `SampleClass::F2`，而非直接调用。这是双重转换问题的另一种变体。由于在 C++ 代码中，虚函数的使用频率高于函数指针，因此双重转换在此上下文中更为常见。

为了解决此问题，可以使用托管调用约定 `__clrcall` 来定义本机类的虚函数。通过使用此调用约定，您将为本机调用方关闭大门——而托管调用方则不会面临双重转换问题。

然而，您应该注意，只有在引入虚函数时使用 `__clrcall`，才能避免双重转换。无法使用 `__clrcall` 函数覆盖具有本机调用约定的虚函数。例如，如果某个本机类库定义了虚函数 `void __thiscall f()`，则您无法提供覆盖版本 `void __clrcall f()`。

**转换函数的性能**

到目前为止，我只提到通过转换函数进行的调用比不跨越托管-非托管边界的方法调用要慢。为了判断转换的开销是否可以接受，您可能需要更精确的信息。接下来的部分将解释不同转换的开销。我将特别研究基于互操作虚表、P/Invoke 元数据和 `CALLI` 指令的转换。此外，我将讨论如何使用针对 P/Invoke 元数据的特殊优化选项，以及可能影响您编写代码方式的托管-非托管转换函数的某些内部特性。

为了讨论转换的开销，我编写了一个应用程序来测量不同的互操作场景。该应用程序的代码见附录 B。您也可以从 Apress 网站（www.apress.com/）的“源代码/下载”部分下载它，以便在您自己的机器上重现性能测试，或将其调整为您自己的特殊场景。

为了确定 C 函数转换函数的性能，该应用程序使用了应用程序自身定义的一个本机全局函数和一个托管全局函数（`fManagedLocal` 和 `fNativeLocal`），以及从外部 DLL 导入的一个本机函数和一个托管函数（`fManagedFromDLL` 和 `fNativeFromDLL`）。该应用程序测量了直接调用这些方法所需的时间，以及通过本机代码和托管代码中的函数指针调用它们所需的时间。每次测量都执行 1 亿次调用。表 9-2 显示了我机器上的测量结果（Pentium M 780，2.26 GHz）。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**224**



**表 9-2.** *全局函数转换函数的性能* **直接方法调用**

**间接调用**

**（非函数指针）**

**（通过函数指针）**

**调用方**

**托管代码**

**本机代码**

**托管代码**

**本机代码**

**被调用方**

**托管函数**

通过 __stdcall*：

**来自同一程序集**

2.30 秒

**（**fManagedLocal**）**

0.32 秒

2.12 秒

2.07 秒

M ➤ U ➤ M

M ➤ M

U ➤ M

通过 __clrcall*：

U ➤ M

0.30 秒

M ➤ M

**本机函数**

**来自同一程序集**

0.63 秒

0.41 秒

0.63 秒

0.41 秒

（fNativeLocal**）

M ➤ U

U ➤ U

M ➤ U

U ➤ U

**托管函数**

**来自导入的 DLL**

3.54 秒

2.12 秒

2.39 秒

2.07 秒

M ➤ U ➤ M

U ➤ M

M ➤ U ➤ M

U ➤ M



**(**fManagedFromDLL**)**

**本机函数**

1.97 秒

0.41 秒

0.63 秒

0.41 秒

**来自导入的 DLL**

M ➤ U

U ➤ U

M ➤ U

U ➤ U

**(**fNativeFromDLL**)**

除了 C 函数之外，应用程序还测量了对应用程序自身以及外部 DLL 中定义的 C++ 类的虚函数和非虚函数的调用。结果如表 9-3 所示。同样，所有函数均从托管代码和本机代码调用。

**表 9-3.** *本机类成员函数的形实转换程序性能* **非虚函数调用**

**虚函数调用**

**调用方**

**托管代码**

**本机代码**

**托管代码**

**本机代码**

**被调用方**

__thiscall

虚函数：

**来自同一程序集的**

2.39 秒

**本机类**

0.27 秒

2.25 秒

M ➤ U ➤ M

2.25 秒

**包含托管成员函数**

M ➤ M

U ➤ M

__clrcall 虚函数：

0.40 秒

M ➤ M

**来自同一程序集的**

0.74 秒

0.48 秒

0.72 秒

0.54 秒

**本机类**

M ➤ U

U ➤ U

M ➤ U

U ➤ U

**包含本机成员函数**

**来自导入 DLL 的**

3.80 秒

2.30 秒

2.39 秒

2.25 秒

**本机类**

M ➤ U ➤ M

U ➤ M

M ➤ U ➤ M

U ➤ M

**包含托管成员函数**

**来自导入 DLL 的**

0.55 秒

**本机类**

2.12 秒

0.49 秒

0.72 秒

U ➤ U

**包含本机成员函数**

M ➤ U

U ➤ U

M ➤ U

[www.it-ebooks.info](http://www.it-ebooks.info/)



**225**

如两个表所示，由 C++/CLI 产生的跨越托管与非托管边界的调用，其速度可能比无转换的调用慢 500% 以上。但是，除非转换次数非常多，否则这种开销通常可以忽略不计。从本机调用方对 fManagedLocal 进行 1000 万次调用（约 2.12 秒）与从托管调用方进行 1000 万次调用（约 0.32 秒）之间的开销差异约为 1.8 秒。

除了测量到的时间之外，两个表还显示了不同场景下发生的转换。例如，对于从托管代码直接调用 fManagedLocal，文本“M ➤ M”表示发生了从托管代码到托管代码的调用。包含文本“U ➤ M”的单元格表示非托管到托管的转换。同样，“M ➤ U”表示托管到非托管的转换。

对于从托管代码间接调用 fManagedLocal，文本 M ➤ U ➤ M 表示从托管代码到非托管代码再回到托管代码的转换。这就是前面讨论的双重形实转换场景。除了双重形实转换的情况外，表 9-2 还显示了使用 __clrcall 函数指针进行间接方法调用的成本，如前所述，这可以防止双重形实转换。如您所见，双重形实转换很容易使方法调用的成本增加 600% 以上。表 9-3 显示了与虚函数调用相关的双重形实转换问题的类似结果。

**优化形实转换程序**

对于非托管到托管的转换，没有潜力可以改善所生成形实转换程序的性能。没有隐藏的关键字或属性可用于优化此方向的转换。非托管到托管的形实转换程序必须执行某些开销较大的操作。例如，托管函数可能由尚未执行过托管代码的线程调用。非托管到托管的形实转换程序必须为此情况做好准备，以便在调用托管函数之前，本机线程会自动提升为托管线程。对于混合代码 DLL，程序集的托管部分也可能尚未初始化。在这种情况下，形实转换程序必须确保托管初始化。

您无法优化非托管到托管形实转换程序的性能。您唯一的优化选项是减少非托管到托管转换的次数。如前所述，这可以通过重构代码以将多次转换替换为一次转换，或者使用 __clrcall 调用约定来防止双重形实转换来实现。

与非托管到托管的形实转换程序相比，托管到非托管形实转换程序的性能可以得到显著优化。如测试应用程序的输出所示，对导入函数 fNativeFromDLL 进行 1000 万次调用大约需要 1.97 秒，而对与调用方位于同一程序集中的函数 fNativeLocal 进行相同次数的调用，执行时间约为 0.63 秒。

可以优化 fNativeFromDLL 的形实转换程序，使其执行速度同样快。为了让您深入理解形实转换程序的优化，我将解释形实转换程序是如何被调用以及如何工作的。为 P/Invoke 函数生成的形实转换程序可以分为以下三个性能类别：

• *内联形实转换程序*：顾名思义，内联形实转换程序的本机代码被内联到调用方的代码中。这节省了显式调用形实转换函数的成本，并允许 JIT 编译器和处理器进一步优化代码执行。因此，内联形实转换程序是最快的。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**226**



• *非内联形实转换程序*：CLR 也可以将形实转换程序生成为一个独立的函数，需要通过显式函数调用（通常是本机 CALL 指令）来调用。通过非内联形实转换程序调用函数通常比通过内联形实转换程序调用同一函数慢 100% 到 300%。

• *通用形实转换程序*：P/Invoke 层提供了一些特殊的类型封送处理功能，这些功能在调用目标方法之前将参数从托管类型系统映射到本机类型系统，并在调用返回时进行反向映射。C++/CLI 自动生成的 P/Invoke 函数从不使用这些功能；但是，您可以实现自定义的 P/Invoke 元数据来生成通用形实转换程序。与非内联形实转换程序一样，调用通用形实转换程序需要显式函数调用。为了执行参数封送处理，通用形实转换程序会调用一个通用辅助函数，该函数会使用 P/Invoke 函数中的更多元数据，这显然比在调用目标函数时保持堆栈不变要慢。通用形实转换程序是目前最慢的形实转换程序。

**GetLastError 缓存**

由于这些形实转换程序是由互操作性元数据创建的，因此比较编译器为 fNativeFromDLL 和 fNativeLocal 生成的 P/Invoke 函数是有意义的：

.method public static pinvokeimpl(lasterr stdcall)

void modopt([mscorlib]System.Runtime.CompilerServices.CallConvStdcall) fNativeFromDLL() native unmanaged preservesig

{ /* 为清晰起见，省略了更多元数据 */}

.method public static pinvokeimpl(stdcall)

void modopt([mscorlib]System.Runtime.CompilerServices.CallConvStdcall) fNativeLocal() native unmanaged preservesig

{ /* 为清晰起见，省略了更多元数据 */}

fNativeFromDLL 的元数据包含 pinvokeimpl 说明符 pinvokeimpl (lasterr stdcall)，而 fNative 的 pinvokeimpl 说明符仅包含关键字 stdcall。关键字 lasterr 指示 JIT 编译器生成一个托管到非托管的形实转换程序，该程序执行所谓的 GetLastError 缓存。

要理解 GetLastError 缓存的动机，有必要了解一下大多数 Win32 API 函数的错误处理策略。除非函数返回 HRESULT 值，否则 Win32 API 中的函数通过返回 BOOL 值 FALSE 或非法值的 HANDLE（通常为 NULL 或宏 INVALID_HANDLE_VALUE，其值为 -1）来表示执行未成功。


要获取关于错误的更多信息，可以通过调用 `GetLastError` 来检索错误代码。如果此函数是通过普通的托管到非托管转换（thunk）调用的，你很容易得到一个并非由你期望的函数设置，而是由完全不同的函数设置的错误值。执行托管代码通常会在内部导致对 Win32 API 函数的进一步调用。例如，假设执行 IL 指令 `call` 来调用一个方法。这很容易导致对 `LoadLibraryEx` 的进一步调用，因为要调用的方法必须首先经过 JIT 编译，而 JIT 编译器通常需要加载额外的程序集。此外，像 `newobj`、`newarr` 和 `box` 这样的 IL 指令显然会导致托管堆通过调用 `VirtualAlloc` 及相关 API 来分配更多内存。这些

[www.it-ebooks.info](http://www.it-ebooks.info/)



**227**

内部方法调用显然会覆盖 `GetLastError` 的值。为了应对这个问题，CLR 允许托管到非托管转换（thunk）执行 `GetLastError` 缓存。

执行 `GetLastError` 缓存的转换（thunk）在调用目标函数后读取 `GetLastError` 的值，并将其存储在 CLR 特定的线程本地存储（TLS）中。当托管代码调用 `GetLastError` 来检索错误代码时，将使用缓存的错误代码，而不是 `GetLastError` 返回的真实错误代码！

为了实现这一点，JIT 编译器会特殊处理 `kernel32.dll` 中 `GetLastError` 函数的 P/Invoke 元数据。为 `GetLastError` 的 P/Invoke 元数据生成的转换（thunk）会调用 `mscowks.dll` 中的 `FalseGetLastError`，而不是 `kernel32.dll` 的 `GetLastError` 函数。

此函数从 CLR 特定的 TLS 中返回缓存的错误值。

更新缓存 `GetLastError` 值的转换（thunk）比没有 `GetLastError` 缓存的转换（thunk）开销更大，原因有两个。显然，确定最后的错误值并将其存储在 TLS 中需要时间。此外，带有 `GetLastError` 缓存的转换（thunk）永远不会被内联，而不执行 `GetLastError` 缓存的转换（thunk）通常会被内联。

（CLR 2.0 不会内联返回 `float` 或 `double` 类型的函数的 P/Invoke 转换（thunk），即使它们不支持 `GetLastError` 缓存。不过，此处忽略这种特殊情况。）

默认情况下，为从 DLL 导入的函数自动创建的 P/Invoke 元数据带有 `lasterror` 标志，以确保 `GetLastError` 对所有 Win32 API 调用都有效。对于本机局部函数，C++/CLI 互操作会自动生成不带 `lasterror` 标志的 P/Invoke 元数据，因为对于非 Win32 API，`SetLastError` 和 `GetLastError` 通常不是首选的错误报告机制。

由于 `fNativeFromDLL` 的转换（thunk）执行 `GetLastError` 缓存，因此它不会被内联，这与 `fNativeLocal` 的转换（thunk）形成对比。这解释了两个转换（thunk）在执行性能上的差异。但是，你可以使用链接器命令行选项

`/CLRSUPPORTLASTERROR:NO` 来指示链接器生成不带 `lasterror` 标志的 P/Invoke 元数据。我强烈建议不要使用此选项，因为大量 Win32

函数都通过 `GetLastError` 值报告错误代码。

如果一个从不触及 `GetLastError` 值的本机函数被托管代码频繁调用，并且你想优化其转换（thunk）的性能，你可以改为定义自定义的 P/Invoke 元数据。以下代码展示了一个示例：

[System::Security::SuppressUnmanagedCodeSecurity]

[System::Runtime::InteropServices::DllImport(

"TestLib.dll",

**EntryPoint="fNativeFromDLL",**

**ExactSpelling="true",**

SetLastError=false)]

void fNativeFromDLL_NoGLE();

虽然你需要编写一些额外的代码，但这种方法将帮助你避免为所有其他导入函数获取错误的 Win32 错误值的麻烦，同时仍然受益于快速内联的转换（thunk），而无需 `GetLastError` 缓存的开销。请注意，自定义的 P/Invoke 函数被命名为 `fNativeFromDLL_NoGLE`，而不仅仅是 `fNativeFromDLL`。

这可以防止与本机函数发生命名冲突。关于入口点名称的信息通过 `DllImportAttribute` 的 `EntryPoint` 和 `ExactSpelling` 属性提供。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**228**



为了避免这些命名冲突，我建议在命名空间或托管类中定义 P/Invoke 函数，如下所示：

namespace NativeFuncs

{

[System::Security::SuppressUnmanagedCodeSecurity]

[System::Runtime::InteropServices::DllImport(

"kernel32.dll",

**SetLastError=false)]**

void fNativeFromDll(DWORD frequency, DWORD duration);

};

在 C++/CLI 中编写自定义的 P/Invoke 函数通常比在其他语言中编写等效函数要容易得多。由于本机类型可以在 C++/CLI 中无缝使用，你可以简单地复制本机函数声明，并用等效的托管声明替换一些本机声明方面。例如，看一下 `winbase.h` 中 `Beep` 的声明：

WINBASEAPI

BOOL

WINAPI

Beep(

__in DWORD dwFreq,

__in DWORD dwDuration

);

在这段代码中，宏 `WINBASEAPI` 求值为 `__declspec(dllimport)`。`__declspec(dllimport)` 的托管等效项是 `DllImportAttribute`。因此，你必须移除 `WINBASEAPI` 宏，并改用 `DllImportAttribute`。宏 `WINAPI` 求值为 `__stdcall`。它用于指定 `Beep` 的调用约定。你的 P/Invoke 函数必须使用 `DllImportAttribute` 来代替使用此本机调用约定，如下所示：

namespace Win32Native

{

using namespace System::Runtime::InteropServices;

[System::Security::SuppressUnmanagedCodeSecurity]

[DllImport("kernel32.dll",

SetLastError=false,

CallingConvention = CallingConvention::StdCall)]

void Beep(DWORD frequency, DWORD duration);

};

`DllImportAttribute` 的 `CallingConvention` 属性的默认设置是 `CallingConvention::WinApi`。此设置用于指定应选择平台系统 API 的默认调用约定。对于 Win32 API，这是 `__stdcall`。由于 `Beep` 是系统 API 的一个函数，因此也可以保留此默认设置，而不是指定 `CallingConvention = CallingConvention::StdCall`。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**229**

**注意隐式 GetLastError 缓存优化** 有两种场景可能由于 C++/CLI 和 CLR 执行的 `GetLastError` 缓存优化而导致错误的 `GetLastError` 值。这两种场景都不太可能发生，但根据墨菲定律，“不太可能”意味着它们迟早会发生。因此，你应该意识到它们的存在。

第一种场景与针对不从 DLL 导入但位于同一项目中的本机函数所做的优化有关。如前所述，对于这些本机局部函数，C++/CLI 会自动生成不带 `lasterror` 标志的 P/Invoke 元数据，因为在项目内部使用 `GetLastError` 值来传递错误代码非常罕见。然而，关于 `GetLastError` 的 MSDN 文档允许你为自己的函数使用 `SetLastError` 和 `GetLastError`。因此，这种优化理论上可能导致错误的 `GetLastError` 值。例如，以下应用程序的输出取决于编译模型：

// GLECachingTrouble1.cpp

// 使用 "CL /clr GLECachingTrouble1.cpp" 构建

// 或使用 "CL GLECachingTrouble1.cpp" 构建

#include <windows.h>

#include <stdio.h>

void managedFunc()

{

SetLastError(0x42);

}

// 请记住，你通常不应使用 #pragma [un]managed。



// 此处仅用于避免讨论两个不同的源文件。

#pragma managed(push, off)

void nativeFunc()

{

SetLastError(0x12345678);

}

#pragma managed(pop)

int main()

{

managedFunc();

nativeFunc();

// 如果应用程序使用 /clr 编译，下一行将输出 "0x42" 而不是 "0x12345678"！

printf("0x%X", GetLastError());

}

[www.it-ebooks.info](http://www.it-ebooks.info/)

**230**



这个简单的程序首先调用托管函数 managedFunc，该函数内部调用了 SetLastError。由于 SetLastError 是一个导入函数，它通过一个支持 GetLastError 缓存的 thunk 来调用。这意味着在调用 SetLastError 之后，当前的错误值 (0x42) 会被 thunk 缓存。

之后，managedFunc 返回到 main，main 调用 nativeFunc。请注意，nativeFunc 是一个与 main 位于同一程序集中的本机函数。如果将应用程序编译为本机代码，nativeFunc 会将 GetLastError 代码设置为 0x12345678。如果使用 /clr 编译，nativeFunc 将通过一个 thunk 调用。由于 nativeFunc 是来自同一项目的函数，为其生成的 P/Invoke 元数据没有 `lasterr` 修饰符，因此其 thunk 不支持 GetLastError 缓存。正因如此，当 nativeFunc 返回时，缓存的错误值不会被修改。printf 方法内部的 GetLastError 调用被重定向到 `mscorwks!FalseGetLastError`，该函数返回缓存的错误值。结果，即使 nativeFunc 已经调用了 SetLastError 将此值修改为 0x12345678，main 中的 GetLastError 调用返回的仍然是 managedFunc 中设置的错误值 0x42。

如果编译此应用程序时不使用 /clr，控制台将输出值 0x12345678，而不是 0x42。

第二个可能导致 GetLastError 值错误的潜在问题与间接函数调用有关。如前所述，当使用函数指针从托管代码调用本机函数时，编译器会发出 IL 指令 CALLI，JIT 编译器会生成 thunk。与本机局部函数的 thunk 一样，从 CALLI 指令生成的 thunk 是内联的，并且不执行 GetLastError 缓存。一方面，这产生了快速的 thunk。另一方面，这也可能导致 GetLastError 值丢失。

与前面展示的应用程序类似，以下应用程序根据使用的编译模型产生不同的输出：

// GLECachingTrouble2.cpp
// 使用 "CL /clr GLECachingTrouble2.cpp" 构建
// 或使用 "CL GLECachingTrouble2.cpp" 构建

#include <windows.h>
#include <stdio.h>

int main()
{
    // 由于此处使用非法频率调用 Beep，它将失败
    if (!Beep(12345678, 100))
    // GetLastError 代码为 0x57: ERROR_INVALID_PARAMETER
    printf("直接调用导致错误代码 0x%X\n", GetLastError());

    // 将 lasterror 值设置为与之前不同的值
    SetLastError(0);
    // 现在通过函数指针调用 Beep
    typedef BOOL (WINAPI* PFNBEEP)(DWORD, DWORD);
    PFNBEEP pfn = &Beep;
    if (!pfn(12345678, 100))

[www.it-ebooks.info](http://www.it-ebooks.info/)



**231**

    // 当此应用程序使用 /clr 构建时，GetLastError 将为 0，
    // 否则将为 0x57！
    printf("间接调用导致错误代码 0x%X\n", GetLastError());
}

当此应用程序使用 /clr 构建时，输出将如下所示：
直接调用导致错误代码 0x57
间接调用导致错误代码 0x0

如果在代码中遇到此问题，必须将间接函数调用和对 GetLastError 的调用移至本机代码。这将确保本机函数和 GetLastError 函数都不会通过 thunk 调用，并且将返回正确的 GetLastError 值。

**通用 Thunk 和 P/Invoke 类型封送**

到目前为止，我只从性能角度讨论了 P/Invoke 元数据和 thunk。

如果在非性能关键的环境中调用托管函数，您可能更倾向于便利性而非性能。C++/CLI 互操作性已经提供了很多便利——您只需要普通的函数声明即可从本机代码调用托管函数。但是，根据目标方法的参数类型，您仍然可能需要自己编写一些代码来手动将托管类型封送到本机参数类型。

在以下代码示例中，托管类 `System:Environment` 用于获取执行当前线程的用户名。要将 `Environment::UserName` 返回的托管字符串的内容传递给像 `MessageBoxA` 这样期望本机以 null 结尾的 ANSI 代码字符串的函数，必须首先封送该托管字符串。因此，调用了 `Marshal::StringToCoTaskMemAnsi`。为了清理 `Marshal::StringToCoTaskMemAnsi` 返回的本机字符串，使用了辅助函数 `Marshal::FreeCoTaskMem`：

// ManualMarshaling.cpp
// 使用 "CL /clr ManualMarshaling.cpp" 构建

#include <windows.h>
#pragma comment(lib, "user32.lib")

using namespace System;
using namespace System::Runtime::InteropServices;

int main()
{
    String^ strUserName = Environment::UserName;
    IntPtr iptrUserName = Marshal::StringToCoTaskMemAnsi(strUserName);
    const char* szUserName = static_cast<const char*>(iptrUserName.ToPointer());
    MessageBoxA(NULL, szUserName, "Current User", 0);
    Marshal::FreeCoTaskMem(iptrUserName);
}

[www.it-ebooks.info](http://www.it-ebooks.info/)

**232**



您可以编写一个自定义的 P/Invoke 函数，利用 P/Invoke 类型封送，而不是编写显式代码来将托管字符串参数封送到传递给目标函数的本机字符串：

// PInvokeMarshaling.cpp"
// 使用 "CL /clr PInvokeMarshaling.cpp" 构建

#include <windows.h>

using namespace System;
using namespace System::Runtime::InteropServices;

namespace PInvoke
{
    [DllImport("user32.dll",
        CharSet=CharSet::Ansi, // 将 String^ 封送到 LPCSTR
        EntryPoint = "MessageBoxA",
        ExactSpelling = true)]
    UINT MessageBoxA(HWND, String^, String^, UINT);
}

int main()
{
    String^ strUserName = Environment::UserName;
    PInvoke::MessageBoxA(NULL, strUserName, "Current User", 0);
}

**总结**

托管-非托管转换基于元数据和 thunk。编译器生成必要的元数据，CLR 生成 thunk。对于从托管代码调用的每个本机函数，会自动生成 P/Invoke 元数据。每当从本机代码调用托管函数时，编译器会生成一个互操作性 vtable。如果托管函数的地址以本机调用约定存储在函数指针中，本机代码可以使用此函数指针来调用托管函数。因此，也会为此类托管函数生成互操作性 vtable。由于虚函数内部是通过函数指针调用的，因此也会为虚函数生成互操作性 vtable。

优化托管-非托管转换有两种主要策略。您可以减少转换次数，也可以优化生成的 thunk 的性能。为了减少转换次数以及生成的互操作元数据量，可以使用 `__clrcall` 调用约定。通过定义自定义 P/Invoke 函数或使用一些链接器开关，可以优化生成的 thunk 的性能。

托管-非托管转换通常需要深入理解 CLR 提供的互操作性功能，以及允许您使用这些功能的 C++/CLI 语言特性。许多开发人员喜欢将托管-非托管转换隐藏在更简单的门面之后。下一章将描述如何将托管-非托管转换隐藏在封装了本机 API 的托管库中。

[www.it-ebooks.info](http://www.it-ebooks.info/)

