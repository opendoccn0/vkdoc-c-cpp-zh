# 第 12 章 程序集启动与运行时

初始化

**本**书讨论的大多数 C++/CLI 用例都基于混合代码程序集。本章将让你深入了解混合代码程序集启动时幕后发生的事情。你从本章获得的知识不仅有助于理解 C++/CLI 的工作原理，而且对于排查与 C++/CLI 相关的问题也可能很重要。

对于混合代码程序集，启动和关闭过程会发生变化，因为必须考虑两个运行时：CLR 和 CRT。由于混合代码应用程序和 DLL 的启动方式存在根本差异，因此将分别讨论每种情况。

**应用程序启动**

要理解 C++ 应用程序是如何启动和执行的，有必要检查不同类型的入口点。第一个执行的入口点是 PE 入口点。该入口点由操作系统加载程序为 DLL 和 EXE 文件调用。操作系统加载程序在 EXE 文件的 PE 头中找到此入口点的地址。PE 入口点是一个具有以下签名的函数：

int __stdcall PEEntryPoint();

根据应用程序的类型，会使用不同的函数。对于托管 EXE 文件，链接器使用 CLR 提供的入口点。当链接器生成本机应用程序时，此入口点由 CRT 提供。表 12-1 显示了在不同场景下选择的 PE 入口点。

**279**

[www.it-ebooks.info](http://www.it-ebooks.info/)

**280**



**表 12-1.** *PE 入口点*

**条件**

**入口点**

**包含入口点的库**

仅本机输入，定义了 main

_mainCRTStartup

msvcrt[d].lib

仅本机输入，定义了 wmain

_wmainCRTStartup

msvcrt[d].lib

仅本机输入，定义了 WinMain(,,,)

_WinMainCRTStartup

msvcrt[d].lib

仅本机输入，定义了 wWinMain(,,,)

_wWinMainCRTStartup

msvcrt[d].lib

仅本机输入，使用了链接器开关 /ENTRY

通过 /ENTRY 指定的本机函数

至少一个输入使用 /clr[:*] 编译

_CorExeMain

mscoree.lib (mscoree.dll)

如表 12-1 所示，当链接器至少有一个托管输入时，始终会使用名为 `_CorExeMain` 的函数。如第 1 章所述，在这种情况下会创建一个 .NET 程序集。`_CorExeMain` 在 `mscoree.dll` 中实现，该 DLL 充当 CLR 的起点。其他几种 .NET 语言，包括 C# 和 VB .NET，也使用 `_CorExeMain` 作为托管应用程序的入口点。`_CorExeMain` 执行以下几个步骤：

*   它加载并启动 CLR。
*   它准备 EXE 程序集以执行托管代码。对于 `/clr` 或 `/clr:pure` 程序集，这意味着初始化 CRT。
*   它执行程序集的入口点。
*   它关闭 CRT 和 CLR。

**CLR 启动**

在 `_CorExeMain` 启动运行时之前，它会搜索应用程序配置文件。此文件中的某些设置可以影响使用哪个版本的 CLR 以及如何初始化 CLR。在下面显示的配置文件中，你可以看到不同的配置选项：

<!-- yourapp.exe.config -->

<configuration>

<startup>

<supportedRuntime version="v2.0.50727"/>

<!-- 如果你的应用程序适用于更高版本的 CLR，请在此处添加条目 -->

</startup>

<runtime>

<gcServer enabled="false"/>

<!-- 将此设置为 true 以优化 GC 的吞吐量而非响应能力 -->

[www.it-ebooks.info](http://www.it-ebooks.info/)



**281**

<legacyNullReferenceExceptionPolicy enabled="false"/>

<!-- 如果希望将 Win32 异常 0xC0000005 映射到 System::NullReferenceException（如 1.1 版），请设置为 "true"。-->

<!-- 如果希望将 0xC0000005 映射到 System::AccessViolationException（2.0 版默认值），请设置为 "false" -->

<legacyImpersonationPolicy enabled="false"/>

<!-- 如果希望 WindowsIdentity 不跨越异步点流动，请将此设置为 true -->

<legacyV1CASPolicy enabled="false"/>

<!-- 设置为 true 以避免支持不受限制的标识权限 -->

</runtime>

</configuration>

C++/CLI 应用程序只能使用 CLR 2.0 或更高版本执行。因此，当发布下一版本的 CLR 时，配置支持的或必需的运行时版本将变得有意义。其他配置可以影响 GC 的工作方式以及 CLR 是否提供与旧版 CLR 的向后兼容性。.NET Framework SDK 文档包含配置文件模式的参考，包括此示例配置文件中使用的元素的描述。目前，只需知道应用程序配置文件可以配置所选的运行时版本和 CLR 行为的某些方面就足够了。

**加载应用程序程序集**



在 Windows 进程加载器能够调用入口点 _CorExeMain 之前，它会先执行本机进程启动。这包括创建进程及其虚拟内存、将 EXE 文件映射到该虚拟内存中，以及加载依赖的 DLL。本机进程启动足以调用 EXE 文件中的本机代码，但不足以执行托管代码。为了使用 EXE 文件的托管代码，必须初始化 CLR，并且必须将 EXE 文件作为程序集加载。这并不意味着 EXE 文件被两次映射到虚拟内存中，而是意味着 CLR 能够识别 EXE 文件的元数据及其托管代码。加载程序集意味着另一个步骤，这对 C++/CLI 开发人员来说很有意义。当 EXE 程序集被加载时，会调用一个名为*模块构造函数*的特殊函数。程序集可以实现这样的模块构造函数，以提供自定义的加载时初始化。使用 /clr 或 /clr:pure 创建的托管应用程序会使用此模块构造函数来初始化 CRT

并执行托管代码的初始化。

**/clr[:pure] 程序集中的 CRT 初始化**

CRT 已经过扩展，以便也可以从托管代码中使用。这对于使用托管代码扩展现有应用程序至关重要。对于混合代码以及本机

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 17](img/index-296_1.jpg)

**282**



应用程序而言，CRT 提供的特性和服务比许多程序员想象的要多得多。以下是一些示例：

• CRT 实现了堆（malloc/free）。
• CRT 实现了 C++ 自由存储区（new/delete）。这通常是在堆的基础上实现的。
• CRT 支持抛出和捕获 C++ 异常。
• CRT 通过在加载代码时调用适当的构造函数来确保全局变量的初始化。
• CRT 通过在卸载代码时调用适当的析构函数来确保全局变量的反初始化。
• CRT 实现了实际的本机入口点。
• 对于 EXE 文件，入口点会解析命令行并调用 main，同时传递命令行参数。

CRT 已经过扩展，以支持在托管和非托管代码执行场景中的所有这些特性。在 /clr[:pure] 程序集中，CRT 的初始化方式与本机应用程序和 DLL 不同。如果你使用 ILDASM 检查一个使用 /clr 编译的典型 Hello World 应用程序，你会看到该程序集包含许多并非来自源文件的变量、类型和函数。图 12-1 显示了一个混合代码程序集的 ILDASM

窗口。所有这些额外内容仅用于初始化和反初始化 CRT，以及执行托管启动。

**图 12-1.** *托管启动逻辑*

[www.it-ebooks.info](http://www.it-ebooks.info/)



**283**

**在混合代码程序集中链接 CRT**

如第 7 章所述，只有 CRT 的 DLL 变体可用于生成混合代码程序集。在接下来的章节中，我将解释编译器和链接器如何协同工作，将 CRT 集成到程序集中。

根据编译模型和 CRT 变体（多线程 DLL /MD 或多线程调试 DLL /MDd），编译器会自动确保某些链接器选项生效。为了实现这一点，编译器使用*链接器指令*。链接器指令可用于将链接器开关存储在目标文件或静态库中。除了通过命令行传递的链接器开关外，链接器输入中包含的链接器指令也会自动使用。表 12-2 显示了针对不同编译器设置和编译模型添加的链接器指令，以及对 CRT DLL 的最终加载时依赖关系。

**表 12-2.** *隐式链接器指令*

**编译器选项**

**生成的链接器标志**

**对 CRT DLL 的加载时依赖关系**

/MD（不带 /clr[:*]）



/DEFAULTLIB:"MSVCRT"

msvcr80.dll

/DEFAULTLIB:"OLDNAMES"

/MDd (不带 /clr[:*])

/DEFAULTLIB:"MSVCRTD"

msvcr80d.dll

/DEFAULTLIB:"OLDNAMES"

/clr:safe

无链接器指令

不依赖 CRT DLL

/clr /MD

/DEFAULTLIB:"MSCOREE"

msvcr80.dll

/DEFAULTLIB:"MSVCRT"

msvcm80.dll

/DEFAULTLIB:"OLDNAMES"

/DEFAULTLIB:"MSVCMRT"

/INCLUDE:?.cctor@@$$FYMXXZ

/clr /MDd

/DEFAULTLIB:"MSCOREE"

msvcr80d.dll

/DEFAULTLIB:"MSVCRTD"

msvcm80.dll

/DEFAULTLIB:"OLDNAMES"

/DEFAULTLIB:"MSVCMRTD"

/INCLUDE:?.cctor@@$$FYMXXZ

/clr:pure /MD

/DEFAULTLIB:"MSCOREE"

无加载时依赖

/DEFAULTLIB:"OLDNAMES"

msvcr80.dll 或 msvcm80.dll，

/DEFAULTLIB:"MSVCURT"

但这两个 DLL 会在运行时

/INCLUDE:?.cctor@@$$FYMXXZ

被动态加载

/clr:pure /MDd

/DEFAULTLIB:"MSCOREE"

无加载时依赖

/DEFAULTLIB:"OLDNAMES"

msvcr80.dll 或 msvcm80.dll，

/DEFAULTLIB:"MSVCURTD"

但这两个 DLL 会在运行时

/INCLUDE:?.cctor@@$$FYMXXZ

被动态加载

/clr[:pure] 和 /Zl

/INCLUDE:?.cctor@@$$FYMXXZ

不依赖 CRT DLL

/Zl (不带 /clr[:*])

无链接器指令

不依赖 CRT DLL

在表 12-2 中，你可以看到链接器标志 `/DEFAULTLIB` 和 `/INCLUDE` 被用于将 CRT 集成到链接器的输出中。链接器标志 `/DEFAULTLIB` 可用于定义默认输入库。当链接器解析对函数和变量的引用时，它首先在其链接器输入（通过命令行指定的目标文件和静态库）中搜索。当引用无法解析时，链接器会在默认库中搜索该引用。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**284**



（通过 `/DEFAULTLIB` 指定）。这意味着你可以通过在自己的代码中提供相同的函数来覆盖默认库中的函数。

链接器选项 `/INCLUDE` 可用于确保某个函数被链接到输出文件中，即使它没有被其他函数显式调用。

在表 12-2 的前两行中，你可以看到，如果你编译为原生代码，静态库 `msvcrt[d].lib` 会被用作默认输入库。这个静态库包含了表 12-1 中所示的 PE 入口点，并且它也充当 CRT DLL 的导入库。

（`msvcr80[d].dll`）。这解释了为什么 `msvcr80[d].dll` 是生成的 DLL 或 EXE 文件的依赖项。

表 12-2 的第三行显示，如果你使用 `/clr:safe` 编译，则不会使用隐式默认库。因此，也不存在对 CRT DLL 的依赖。由于 CRT 包含原生代码，而根据定义，原生代码是不可验证的，因此使用 `/clr:safe` 构建的程序集不依赖于 CRT。

表 12-2 还显示，如果你使用 `/clr` 编译，则会使用多个默认库。

由于使用 `/clr` 编译时可以使用 CRT，因此 `msvcrt[d].lib` 是这些依赖项之一。与原生编译模型一样，这确保了 `msvcr80[d].dll` 在应用程序启动时作为依赖 DLL 被加载。但是，如果链接器生成的是托管 EXE 文件，则不会使用 `msvcr80[d].dll` 来提供 PE 入口点。如表 12-1 所示，托管 EXE 文件的 PE 入口点是来自 `mscoree.dll` 的 `_CorExeMain`。为了解析 `_CorExeMain`，`mscoree.lib`（`mscoree.dll` 的导入库）被用作另一个默认库。还要注意，一个具有修饰名称 `?.cctor@@$$FYMXXZ` 的函数被链接到了程序集中。这个函数就是我之前提到的模块构造函数。它在混合代码程序集的初始化中扮演着重要角色，将在下一节中讨论。为了解析模块构造函数，一个名为 `msvcmrt[d].lib` 的静态库被用作另一个默认库。正如 `msvcrt[d].lib` 是 `msvcr80[d].dll` 的导入库一样，`msvcmrt[d].lib` 是 `msvcm80[d].lib` 的导入库，后者实现了混合代码程序集所使用的部分 CRT。因此，使用 `/clr` 构建的程序集也依赖于 `msvcm8[d].dll`。

由于使用 `/clr:pure` 构建的程序集只有一个加载时依赖项（`mscoree.dll`），因此有一个特殊的默认库来集成 CRT。表 12-2 显示这个库是 `msvcurt[d].lib`。

最后，有一个选项可以自定义 CRT 集成，或者构建完全不依赖 CRT 的 `/clr` 或 `/clr:pure` 程序集。这可以通过编译器选项 `/Zl`（大写 *Z* 后跟小写 *L*）来实现。这将在本章后面的“构建不依赖 CRT 的 EXE 程序集”侧边栏中讨论。

**模块构造函数**

模块构造函数的未修饰函数签名如下：`void __clrcall .cctor();`

名称 `.cctor` 是一个特殊名称，也用于类型初始化器（托管类型的静态构造函数）。正如类型初始化器由 CLR 自动调用来初始化类型一样，模块构造函数被自动调用来初始化模块。模块构造函数是模块中被调用的第一个托管函数。由于大多数程序集只有一个模块，因此模块构造函数可以被视为程序集初始化器。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**285**

如前所述，当托管 EXE 文件启动时，PE 入口点（`mscoree!_CorExeMain`）首先加载并启动 CLR。之后，它准备加载的 EXE 文件以进行托管执行。一旦完成，就会调用 EXE 的模块构造函数。

在模块构造函数中，CRT 被初始化。此初始化按以下顺序进行：

• Vtable 被初始化。
• 命令行被解析。
• 全局数据（全局变量和原生类型的静态变量）被初始化。
• 首先调用在编译为原生代码的源文件中定义的全局数据的构造函数。
• 其次初始化在编译为托管代码的源文件中定义的全局数据的构造函数。

重要的是要意识到，在原生目标文件中定义的全局数据*先于*在托管目标文件中定义的全局数据被初始化。更改文件的编译模型可能会改变全局变量的构造顺序。

**托管入口点**

除了始终为 `mscoree!_CorExeMain` 的 PE 入口点之外，EXE 程序集还有一个托管入口点。与 PE 入口点相反，托管入口点是一个托管函数。在模块构造函数初始化程序集之后，托管入口点被执行。从技术上讲，托管入口点是一个具有 IL 元数据 `.entrypoint` 的托管函数，如下例所示：

```il
// HelloWorld.il
// compileWith "ILASM HelloWorld.il"
.assembly HelloWorld {}
.assembly extern mscorlib {}
.method static void AppEntryPoint() cil managed
{
  .entrypoint
  .maxstack 1
  ldstr "Hello World"
  call void [mscorlib]System.Console::WriteLine(string)
  ret
}
```

与原生 EXE 文件的 PE 入口点一样，托管 EXE 文件的托管入口点由链接器根据程序员提供的逻辑入口点函数的存在自动选择。表 12-3 显示了托管入口点。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**286**



**表 12-3.** *托管入口点*

| **条件** | **托管入口点** |
| :--- | :--- |
| 定义了 `main(array<String^>^)` | `int __clrcall _mainCRTStartupStrArray()` |
| 使用其他签名定义了 `main()` | `int __clrcall _mainCRTStartup()` |
| 定义了 `wmain` | `int __clrcall _wmainCRTStartup()` |
| 定义了 `WinMain(,,,)` | `int __clrcall _WinMainCRTStartup()` |
| 定义了 `wWinMain(,,,)` | `int __clrcall _wWinMainCRTStartup()` |
| 使用了链接器开关 `/ENTRY` | 通过 `/ENTRY` 指定的托管函数 |




此处列出的几个函数与表 12-1 中列出的 PE 入口点同名；但与 PE 入口点不同，此处提到的函数是采用 __clrcall 调用约定的托管函数。与本机文件的 PE 入口点类似，这些托管入口点会调用逻辑入口点 [w]main 或 [w]WinMain——即 C++程序员通常视为应用程序入口点的函数。

表 12-3 还显示，可以使用链接器指令 /ENTRY 来选择不同的托管入口点。如果你想创建一个不依赖 CRT 的、使用 /clr 或 /clr:pure 编译的程序集，这会很有帮助。请阅读旁边的侧边栏以获取关于该主题的更多信息。

**构建不依赖 CRT 的 EXE 程序集**

表 12-2 显示，编译器通过指示链接器包含模块构造函数并指定默认库来确保 CRT 初始化。如果你不想链接 CRT，则应使用 /Zl（大写 Z 后跟小写 l）进行编译。在 Visual Studio 项目中，你可以通过项目属性设置此选项。只需将“配置属性 ➤ C/C++ ➤ 高级 ➤ 忽略默认库名称”属性设置为 True 即可。如表 12-2 所示，在这种情况下，编译器仍然会包含一个模块构造函数。由于没有默认库提供模块构造函数的实现，因此你必须手动实现它。以下代码展示了如何实现：

// ModuleCtor.cpp

// 使用 "cl /c /clr ModuleCtor.cpp" 编译

#pragma warning(disable:4483)

void __clrcall __identifier(".cctor")()

{

}

为了实现模块构造函数，示例代码使用了 __identifier 构造。C++/CLI 标准支持使用 __identifier 构造来创建特殊标识符。使用它，你可以定义通常与关键字名称冲突的标识符。此处显示的代码定义了一个名为 union 的类型的变量 u：

__identifier(union) u;

[www.it-ebooks.info](http://www.it-ebooks.info/)



**287**

此功能旨在支持语言互操作性。其他.NET 程序员可能会定义一个名为 union 的类型，因为这不会与他们选择的.NET 语言的关键字冲突。使用 __identifier，C++/CLI 程序员仍然可以使用此类类型。

为了定义一个名为 .cctor 的函数，使用了 C++/CLI __identifier 构造的一个特殊变体。在此变体中，标识符以字符串字面量的形式提供：__identifier(".cctor")。默认情况下，不允许使用此 __identifier 变体，并会导致编译器错误 C4483：“语法错误：应为 C++ 关键字。”根据 C++/CLI 标准，“字符串字面量形式保留供 C++/CLI 实现使用。”集成 CRT 是 C++/CLI 实现的一部分。要启用字符串字面量形式，可以使用 #pragma warning 指令。这有点奇怪，因为在这种情况下，#pragma warning 关闭的不是编译器警告，而是编译器错误。

未使用 CRT 编译的 EXE 文件还需要定义一个自定义的托管入口点。这可以通过链接器选项 /ENTRY 来完成。以下代码展示了一个不依赖 CRT 的托管 EXE：

// NoCRT.cpp

// 使用 "cl /clr /Zl NoCRT.cpp" 编译

// 需要调用 GetStdHandle 和 WriteConsoleW

// 以通过本机 API 向控制台写入内容

#include <windows.h>

#pragma comment(lib, "kernel32.lib")

// 模块构造函数

#pragma warning(disable: 4483)

void __clrcall __identifier(".cctor")()

{

}

// 入口点

#pragma comment(lib, "mscoree.lib")

// 此 pragma 确保可以链接 PE 入口点 _CorExeMain

#pragma comment(linker, "/ENTRY:main")

// 此 pragma 将托管入口点设置为函数 main int __clrcall main()

{

// 我们不能在此处使用 printf 或 std::cout，

// 因此我们使用 Win32 替代方案

wchar_t text[] = L"Hello ";

HANDLE hConOut = ::GetStdHandle(STD_OUTPUT_HANDLE);

DWORD cchWritten = 0;

::WriteConsoleW(hConOut,

text,

sizeof(text)/sizeof(*text)-1,

&cchWritten,

NULL);



System::Console::WriteLine(" world");

}

请注意，在此示例中，我使用了 Win32 API 函数，而非 CRT 中的 `printf` 或 `cout`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**288**



**DLL 启动**

通常，执行的大部分代码并非编写在应用程序本身，而是编写在应用程序加载的各种 DLL 中。应用程序启动与 DLL 启动之间存在显著差异。当加载混合代码的 EXE 文件以启动应用程序时，CLR 会自动初始化。而在混合代码的 DLL 中，情况可能有所不同。混合代码的 DLL 可用于延迟加载 CLR。这意味着 CLR 仅在执行托管代码时才会被初始化。

除此之外，DLL 启动代码是在特殊限制下执行的，在编写混合代码 DLL 时必须考虑这些限制。为了理解这种延迟加载功能的工作原理，并避免一些关键的初始化陷阱，也有必要讨论 DLL 的启动过程。

DLL 也可以有一个 PE 入口点。DLL 入口点的签名稍微复杂一些：

BOOL __stdcall PEEntryPoint_DLL(

HINSTANCE hinstDLL,

DWORD fdwReason,

LPVOID lpvReserved

);

与应用程序的入口点不同，DLL 入口点会被多次调用。当 DLL 加载到进程中时调用一次，卸载时调用一次。此外，对于在 DLL 加载后创建的每个线程，它可能被调用两次：一次在线程启动时，一次在线程关闭时。

许多开发者从名为 `DllMain` 的函数中认识这个签名，但准确地说，`DllMain` 通常不是 DLL 的 PE 入口点。对于原生 DLL，入口点通常是一个名为 `_DllMainCRTStartup` 的函数。该函数的任务是在启动时初始化 CRT，并在 DLL 卸载时执行 CRT 的反初始化。程序员可以实现一个名为 `DllMain` 的函数来执行自定义的初始化和反初始化。当 `_DllMainCRTStartup` 完成 CRT 初始化后，它会将调用转发给 `DllMain`。当 `_DllMainCRTStartup` 因 DLL 卸载而被调用时，它会先调用 `DllMain`，然后执行 CRT 的反初始化。

对于混合代码的 DLL，还有一个额外的层次。当链接器生成一个 DLL 程序集时，会使用一个名为 `_CorDllMain` 的函数作为 PE 入口点。该函数实现了 CLR 的延迟加载。它不直接初始化 CLR，而是修补所有可以分发给原生世界的托管函数的转换代码（thunks）。在第 9 章中，我解释了编译器和链接器会为每个可以从原生代码调用的托管函数生成 `.vtfixup` 元数据和一个互操作 vtable。每个互操作 vtable 都会在混合代码 DLL 启动期间被修补。这个修补过程会引入一些代码，这些代码会在 CLR 尚未加载时加载它，并在程序集的托管部分尚未初始化时执行其初始化。

以下示例代码展示了一个可以延迟加载 CLR 的 DLL：

// Lib1.cpp

// 使用 "CL /clr /LD Lib1.cpp" 编译

extern "C" __declspec(dllexport)

void __stdcall fManaged()

{

System::Console::WriteLine("fManaged called");

}

[www.it-ebooks.info](http://www.it-ebooks.info/)



**289**

在这段代码中，一个托管函数由 DLL 导出。由于该托管函数具有原生调用约定，客户端可以是一个原生应用程序。当加载 Lib1.dll 时，`_CorDllMain` 会修补 DLL 中 `fManaged` 的入口点。

在下一个示例中，由于 DLL 代码内部调用了托管方法，可能会发生 CLR 的延迟加载。假设你有一个 DLL，其中包含一个原生导出函数。

// Lib2NativeParts.cpp

// 使用 "cl /c /MD Lib2NativeParts.cpp" 编译

#include <stdio.h>

void __stdcall fManaged(); // 在 lib2ManagedParts.cpp 中实现

void __stdcall fNative(); // 在此文件中实现 extern "C" __declspec(dllexport)

void __stdcall f(bool b)

{

if (b)



fManaged();

else

fNative();

}

void __stdcall fNative()

{

printf("fNative called\n");

}

这段代码导出了一个原生函数 void __stdcall f(bool b)。由于此处未使用编译器标志

/clr，Lib2NativeParts.cpp 中的所有代码都被编译为原生代码。根据传入的参数，f 在内部调用 fManaged 或 fNative。这两个函数都可以被调用，因为它们都采用原生调用约定 __stdcall。在此示例中，fManaged 定义在单独的文件 Lib2ManagedParts.cpp 中：

// Lib2ManagedParts.cpp

// 编译命令："cl /clr /LD lib2ManagedParts.cpp "（接下一行）

// "/link /out:Lib2.dll lib2NativeParts.obj"

void __stdcall fManaged()

{

System::Console::WriteLine("fManaged called\n");

}

从文件开头的注释可以看出，Lib2NativeParts.obj 和 Lib2ManagedParts.obj 被链接成一个名为 Lib2.dll 的 DLL。当原生客户端调用导出的函数 f 时，无需启动 CLR，因为 f 是一个原生函数。当

[www.it-ebooks.info](http://www.it-ebooks.info/)

**290**



传入参数 true 时，f 在内部调用 fManaged。要执行此方法调用，需要进行非托管到托管的转换。如第 9 章所述，此转换通过互操作 vtable 完成。由于 _CorDllMain 中应用的修补，CLR 可以在此转换发生之前延迟加载。

延迟加载 CLR 还有另一个重要场景。该场景基于虚函数。假设你有一个原生抽象基类，它充当 DLL 与其客户端之间的接口。

// Interface.h

// 此文件包含在客户端和服务器中 struct Interface

{

virtual void f() = 0;

};

以下代码声明了一个实现此接口的类：

// InterfaceImpl.h

#include "Interface.h"

class InterfaceImpl : public Interface

{

public:

virtual void f(); // 重写 Interface::f

};

下一个文件将方法 f 实现为托管函数：

// InterfaceImpl.cpp

// 编译命令："CL /c /clr InterfaceImpl.cpp"

#include "InterfaceImpl.h"

void InterfaceImpl::f()

{

System::Console::WriteLine("InterfaceImpl::f called");

}

为了向客户端导出此类实现，DLL 可以导出一个返回接口指针的原生函数：

// Lib3.cpp

// 编译命令："CL /LD /MD Lib3.cpp /link InterfaceImpl.obj"

#include "InterfaceImpl.h"

// 接口实现作为全局变量

InterfaceImpl impl;

[www.it-ebooks.info](http://www.it-ebooks.info/)



**291**

// 导出的方法返回全局变量的地址 extern "C" __declspec(dllexport)

Interface* GetInterface()

{

return &impl;

}

最后但同样重要的是，让我们看看此库的原生客户端：

// Lib3Client.cpp

// 编译命令："CL /MD Lib3Client.cpp"

#include "Interface.h"

#pragma comment (lib, "Lib3.lib")

extern "C" __declspec(dllimport)

Interface* GetInterface();

int main()

{

Interface* pItf = GetInterface();

pItf->f();

}

在此示例中，当 main 调用 GetInterface 时，CLR 尚未初始化。返回接口指针也不需要初始化运行时。只有在首次调用接口方法时，CLR 才会被初始化。这个场景很重要，因为跨 DLL 边界调用虚方法是 COM 接口的基本方法调用机制。这意味着即使你实现 COM 对象，也可以延迟加载 CLR。

**/clr DLL 中的 CRT 初始化**

到目前为止，我只讨论了 CLR 的初始化。当使用 DLL 时，CRT 至少同样重要。与 CLR 不同，CRT 不能延迟加载，因为原生代码可能依赖于它。例如，在前面的代码中，Lib3.cpp 中使用了一个全局变量来保存接口实现：

// 接口实现作为全局变量

InterfaceImpl impl;



导出函数 `GetInterface` 返回该变量的地址，该函数是一个本机函数。如果没有 CRT 初始化，该变量将处于未初始化状态。

在本机 DLL 中，CRT 初始化由 DLL 的入口点执行。混合代码 DLL 必须使用 `_CorDllMain` 作为其 PE 入口点，以启用 CRT 的延迟加载。为了初始化 CRT，存在一个额外的入口点。该入口点是一个本机函数，由 `_CorDllMain` 调用。在后续解释中，我将把这个入口点称为混合代码 DLL 的本机入口点。

混合代码 DLL 的本机入口点在程序集的 CLR 头中进行管理。

以下命令行可用于显示混合代码 Lib3.dll 的 CLR 头：`dumpbin /clrheader Lib3.dll`

如果执行此命令，您将看到以下输出：
Microsoft (R) COFF/PE Dumper Version 8.00.50727.762
Copyright (C) Microsoft Corporation. All rights reserved.

Dump of file Lib3.dll

File Type: DLL

clr Header:

48 cb
2.05 runtime version
31D0 [ 3480] RVA [size] of MetaData Directory
10 flags
**13EC entry point (100013EC)**
0 [ 0] RVA [size] of Resources Directory
0 [ 0] RVA [size] of StrongNameSignature Directory
0 [ 0] RVA [size] of CodeManagerTable Directory
6650 [ 18] RVA [size] of VTableFixups Directory
0 [ 0] RVA [size] of ExportAddressTableJumps Directory
0 [ 0] RVA [size] of ManagedNativeHeader Directory

链接器为 Lib3.dll 选择的混合代码 DLL 本机入口点是 `__DllMainCRTStartup`。正如在本机 DLL 的上下文中讨论的那样，该函数负责初始化和反初始化 CRT。由于此函数调用，Lib3.cpp 中的全局变量得以初始化。此外，`__DllMainCRTStartup` 会将调用转发给 `DllMain`，程序员可以使用 `DllMain` 来扩展本机初始化和反初始化。

下一节将讨论混合代码程序集中 `DllMain` 的限制。

**自定义启动逻辑与加载时死锁**

无论是本机 DLL 还是混合代码 DLL，都必须特别小心地实现 `DllMain`。如果不遵循某些规则，在加载 DLL 时可能会发生死锁。`DllMain` 通过 DLL 的 PE 入口点直接或间接被调用。在调用 DLL 的 PE 入口点之前，操作系统的映像加载器会获取一个名为 *加载器锁* 的特殊临界区。此加载器锁会影响 PE 入口点本身，以及所有由 PE 入口点直接或间接调用的函数。在本机 DLL 场景中，这些函数通常是 `__DllMainCRTStartup`、`DllMain` 以及所有由 `DllMain` 调用的函数。对于混合代码 DLL，还包括 `_CorDllMain`。函数 `_CorDllMain` 和 `_DllMainCRTStartup` 在实现时已考虑了加载器锁。对于 `DllMain`，避免死锁是您的责任。Win32 API 文档并未精确定义哪些操作是允许的，哪些是不允许的。

以下是官方文档中描述的两个限制：

• “由于 DLL 通知是序列化的，入口点函数不应尝试与其他线程或进程通信。否则可能导致死锁。”
• “入口点函数应仅执行简单的初始化或终止任务。它不得调用 `LoadLibrary` 或 `LoadLibraryEx` 函数（或调用这些函数的函数），因为这可能会在 DLL 加载顺序中创建依赖循环。”

文档仅明确提到了少数可以在代码中安全调用的操作，如下所示：

• “入口点函数可以调用 Kernel32.dll 中不加载其他 DLL 的函数。例如，`DllMain` 可以创建同步对象（如临界区和互斥体）并使用 TLS。”



如果你实现了一个混合代码 DLL，前面引用的两条限制意味着另一个非常重要的限制：在 DllMain 或由 DllMain 直接或间接调用的函数中执行托管代码是非法的。执行托管代码很容易加载其他程序集，这会导致调用 `LoadLibraryEx`。此外，托管执行可能会静默地创建对其他线程的依赖关系，尤其是在垃圾回收期间。这些依赖关系可能导致死锁。在 Visual Studio .NET 2002 和 2003 的 C++ 托管扩展语言中，这种潜在的死锁被称为

“混合 DLL 加载问题”。Visual Studio 2005 和 .NET 2.0 提供了更多帮助来检测、预防和解决此问题。

要理解这种额外支持的工作原理，让我们看一些代码，这些代码演示了*不*应该如何实现 DllMain：

```cpp
// Lib4.cpp

// compile with "cl /clr /LD lib4.cpp"

#include <windows.h>

BOOL APIENTRY DllMain(HINSTANCE, DWORD, LPVOID)

{

System::Console::WriteLine("DllMain called");

}

extern "C" __declspec(dllexport) void f()

{

System::Console::WriteLine("f called");

}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 18](img/index-308_1.jpg)

**294**



由于 Lib4.cpp 是用 `/clr` 编译的，DllMain 会被编译为托管代码。编译器足够智能，会在此处给出警告：

```
warning C4747: Calling managed '_DllMain@12': Managed code may not be run under loader lock, including the DLL entrypoint and calls reached from the DLL entrypoint
```

现在，让我们暂时忽略这个警告，为此应用程序创建一个客户端：

```cpp
// Lib4Client.cpp

// compile with "CL /MD Lib4Client.cpp"

#pragma comment (lib, "Lib4.lib")

extern "C" __declspec(dllimport) void f();

int main()

{

f();

}
```

当从命令行启动 Lib4Client.exe 时，Lib4.dll 被加载并初始化。在此初始化过程中，`_CorDllMain` 调用 `__DllMainCRTStartup`。当 `__DllMainCRTStartup` 尝试调用 DllMain 时，CRT 实现检测到接下来将执行托管代码。为了防止执行托管代码，会弹出如图 12-2 所示的对话框，并且应用程序被终止。

**图 12-2.** *不要在 DllMain 中调用托管代码。*

与死锁不同，此错误消息的显示是可重现的。一旦托管代码即将在 DllMain 中直接或间接执行，就会出现这样的对话框，并且应用程序以错误级别 255 终止。如果你在 DLL 初始化或反初始化代码中执行了托管代码，你很可能会在开发阶段早期由于此对话框而发现它。因此，这个对话框可以被视为避免混合 DLL 加载问题的有用工具。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 19](img/index-309_1.jpg)



**295**

如果你在 WinDBG 或 Visual Studio .NET 调试器等调试器中运行 Lib4Client.exe，你可能会看到不同的行为。除非你更改了默认配置，否则调试器的执行会像遇到断点一样停止，并且输出窗口会显示以下文本：

```
<mda:msg >
<!--
DLL 'C:\Data\Books\AppliedCPPCLI\sources\chapter9\lib5.dll' is attempting managed execution inside OS Loader lock. Do not attempt to run managed code inside a DllMain or image initialization function since doing so can cause the application to hang.
-->
<mda:loaderLockMsg break="true"/>
</mda:msg>
```

断点和输出是由一个*托管调试助手 (MDA)* 引起的。

MDA 是 CLR 和基类库中类似于断言的构造。有多种方法可以打开或关闭 MDA。图 12-3 展示了如何通过菜单项“调试”➤“异常”在 Visual Studio 2005 中配置 MDA。

**图 12-3.** *在 Visual Studio .NET 中配置加载器锁 MDA*

[www.it-ebooks.info](http://www.it-ebooks.info/)

**296**



为了提供进一步的保护，Visual C++ DLL 项目向导会生成以下代码：

```cpp
#ifdef _MANAGED
#pragma managed(push, off)
#endif

BOOL APIENTRY DllMain( HMODULE hModule,
                       DWORD ul_reason_for_call,
                       LPVOID lpReserved
                     )
{
    ...
}

#ifdef _MANAGED
#pragma managed(pop)
#endif
```

当包含此代码的文件使用 `/clr` 编译时，编译模型会临时切换到本机编译来编译 DllMain。之后，当前的编译模型会被恢复。通过 `#pragma [un]managed` 在文件内部切换编译模型是某些严重陷阱的根源（稍后将讨论）。为了减少问题，我更喜欢以下替代方案：

```cpp
#if __cplusplus_cli
#error DllMain must be compiled to native code
#endif

BOOL APIENTRY DllMain( HMODULE hModule,
                       DWORD ul_reason_for_call,
                       LPVOID lpReserved
                     )
{
    ...
}
```

你在这里看到的代码是朝着正确方向迈出的一步，但它并不能解决所有加载器锁问题。你仍然可以从 DllMain 调用托管函数。除此之外，还存在另一种执行托管代码的可能性，这将在下一节中讨论。

**全局和静态变量的初始化**

Win32 SDK 关于 DllMain 的文档包含了另一个重要声明：“如果你的 DLL 与 C 运行时库 (CRT) 链接，CRT 提供的入口点会调用全局和静态 C++ 对象的构造函数和析构函数。因此，这些对 DllMain 的限制同样适用于构造函数和析构函数以及从它们调用的任何代码。”

[www.it-ebooks.info](http://www.it-ebooks.info/)



**297**

如果你实现混合代码 DLL，这个声明尤其重要。`__DllMainCRTStartup` 可以执行本机类型的构造函数来初始化全局变量。这些构造函数可以是托管函数，也可以调用托管函数。在这两种情况下，托管代码都会在加载器锁下执行。

例如，考虑以下简单的类：

```cpp
// Lib5HelperClass.h

class HelperClass
{
public:
    HelperClass();
    // other members not relevant here
};
```

尽管这是一个本机类，但其构造函数可以在托管代码中实现：

```cpp
// Lib5HelperClass.cpp

// compile with "cl /c /clr Lib5HelperClass.cpp"

#include "Lib5HelperClass.h"

HelperClass::HelperClass()
{
    System::Console::WriteLine("HelperClass::HelperClass");
}

// other member implementations not relevant here
```

让我们进一步假设这个类用于在编译为本机代码的源文件中定义一个局部变量：

```cpp
// Lib5NativeParts.cpp

// compile with "CL /MD /LD /EHs Lib5NativeParts.cpp " (continued on next line)
// "/link Lib5HelperClass.obj /out:Lib5.dll /implib:Lib5.lib"

#include <iostream>
using namespace std;

#include "Lib5HelperClass.h"

HelperClass g_helper;

extern "C" __declspec(dllexport) void f()
{
    cout << "f called" << endl;
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**298**



使用此代码的客户端与上一个示例的客户端非常相似：

```cpp
// Lib5Client.cpp

// compile with "CL /MD Lib5Client.cpp"

#pragma comment (lib, "Lib5.lib")

extern "C" __declspec(dllimport) void f();

int main()
{
    f();
}
```

此应用程序也无法执行，因为在混合代码 DLL 的本机初始化期间调用了 HelperClass 构造函数中的托管代码。

**DLL 和模块构造函数**



为了允许定义全局变量，即使其构造函数执行托管代码，混合代码程序集也提供了模块构造函数。在应用程序初始化的上下文中，我已经讨论过，模块构造函数是程序集中第一个执行的托管方法。对于 DLL，CRT 提供了一个模块构造函数，可以初始化全局变量和静态变量。这意味着有两种初始化全局变量的方式：通过 `__DllMainCRTStartup`（本机初始化）和通过模块构造函数（托管初始化）。

Visual C++ 允许程序员决定全局变量是在 DLL 启动期间初始化，还是在模块初始化期间初始化。在未使用 `/clr` 编译的 CPP 文件中定义的全局变量和静态变量，会在 DLL 的本机初始化阶段（通过 `__DllMainCRTStartup`）构造。如果使用 `/clr` 编译 CPP 文件，则该文件中定义的所有全局变量和静态变量都会在托管初始化阶段（通过模块构造函数）构造。

在前面的示例代码中，有一个文件 `Lib5HelperClass.cpp` 是使用 `/clr` 编译的，而另一个文件 `Lib5NativeParts.cpp` 则未使用 `/clr` 编译。由于全局变量 `g_helper` 定义在 `Lib5NativeParts.cpp` 中，它会在 DLL 启动时初始化，从而导致了问题。如果 `g_helper` 定义在 `Lib5HelperClass.cpp`（该文件使用 `/clr` 开关编译）中，那么 `Lib5.dll` 就能成功初始化。

**初始化时序问题**

为了避免在 DLL 启动期间执行托管代码，如果所有全局变量都在模块构造函数中初始化会很有帮助，但这可能导致本机代码访问未初始化的全局变量或静态变量。主要有两种场景可能发生这种情况。

为了解释第一种场景，我将演示如何修复我在 Lib5 中遇到的问题。在此场景中，`HelperClass` 的定义包含一个额外的方法 `DoSomething`。

```cpp
// Lib6HelperClass.h

class HelperClass
{
public:
    HelperClass();
    void DoSomething();
};
```

与 Lib5 不同，`g_helper` 现在定义在 `Lib6HelperClass.cpp` 中，该文件使用 `/clr` 编译。这确保了该变量将在模块构造期间初始化，此时允许执行托管代码。

```cpp
// Lib6HelperClass.cpp
// 使用 "cl /c /clr Lib6HelperClass.cpp" 编译

#include "Lib6HelperClass.h"

HelperClass g_helper;

HelperClass::HelperClass()
{
    System::Console::WriteLine("HelperClass::HelperClass");
}
```

现在，本机导出函数 `f` 调用了 `g_helper.DoSomething`。为了在 `Lib6NativeParts.cpp` 中使用 `g_helper`，必须通过 `extern` 声明来声明它：

```cpp
// Lib6NativeParts.cpp
// 使用 "CL /EHs /MD /LD /Zi Lib6NativeParts.cpp " 编译（续下一行）
// "/link Lib6HelperClass.obj /out:Lib6.dll /implib:Lib6.lib"

#include <iostream>
using namespace std;

#include "lib6HelperClass.h"

extern HelperClass g_helper;

extern "C" __declspec(dllexport) void f()
{
    cout << "f called" << endl;
    g_helper.DoSomething();
}

// HelperClass::DoSomething 在此处编译为本机代码
void HelperClass::DoSomething()
{
    printf("HelperClass::DoSomething\n");
}
```

另请注意，函数 `HelperClass::DoSomething` 在此处被编译为本机代码。

当本机客户端调用 `f`，而 `f` 又调用 `g_helper.DoSomething` 时，不会执行任何托管代码。因此，模块构造函数不会被调用。结果，`HelperClass` 构造函数永远不会被调用来初始化 `g_helper`，而 `f` 将使用一个未初始化的 `g_helper`。因此，仅调用 `f` 的本机客户端的输出如下：

```
f called
HelperClass::DoSomething
```

请注意，没有来自 `HelperClass` 构造函数的输出，因为它从未被调用。



如果 `HelperClass::DoSomething` 是在托管对象文件中实现的，那么模块构造函数会在调用 `DoSomething` 之前初始化 `g_helper`。在这种情况下，输出将如你所预期：

f called

HelperClass::HelperClass

HelperClass::DoSomething

第二个可能导致访问未初始化状态的陷阱也与编译模型的不精确分离有关。该问题在以下源文件中展示：

// Lib7.cpp

// 使用 "cl /LD /clr Lib7.cpp" 编译

#include <stdio.h>

class HelperClass

{

public:

HelperClass();

void DoSomething();

};

HelperClass::HelperClass()

{

System::Console::WriteLine("HelperClass::HelperClass");

}

#pragma managed (push, off)

static HelperClass g_helper;

void HelperClass::DoSomething()

{

printf("HelperClass::DoSomething\n");

}

[www.it-ebooks.info](http://www.it-ebooks.info/)



**301**

extern "C" __declspec(dllexport) void f()

{

printf("f called\n");

g_helper.DoSomething();

}

#pragma managed (pop)

与之前的源文件相比，这个文件看起来相当方便。这里只需要一个文件，而不是两个 CPP 文件和一个头文件。与之前的示例一样，`HelperClass` 构造函数被编译为托管代码，而 `HelperClass::DoSomething` 方法和导出的函数 `f` 被编译为本机代码。这是通过 `#pragma managed` 构造实现的。由于 `Lib7.cpp` 是使用 `/clr` 开关编译的，因此 `g_helper` 在模块构造函数中初始化，而不是在 DLL 启动时初始化。`g_helper` 定义在编译为本机代码的代码段内这一事实，并不会改变其初始化方式。当本机客户端调用 `f` 时，会调用本机方法 `printf` 和 `HelperClass::DoSomething`。

由于无需执行托管代码，模块构造函数不会被调用，因此与之前一样，`HelperClass::DoSomething` 将在未初始化的对象 `g_helper` 上被调用。

为避免访问未初始化的数据，请遵循以下规则：

• 如果在使用 `/clr` 编译的 CPP 文件中定义了全局变量，请将其定义为静态全局变量，以便它只能在其创建的文件中使用。

static HelperClass g_helper;

• 如果其他文件也需要该变量，请通过 getter 函数使其可用。

HelperClass& GetHelper()

{

return g_helper;

}

由于 `GetHelper` 是一个托管方法，模块构造函数会在调用 `GetHelper` 之前初始化 `g_helper`。因此，可以返回一个指向已初始化 `g_helper` 的有效引用。

对于本机类的静态成员变量，也存在类似的规则，如下所示：

• 如果在使用 `/clr` 编译的 CPP 文件中定义了本机类的静态成员变量，请确保该变量是私有的。

• 如果其他文件也需要该变量，请通过公共静态 getter 函数使其可用。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**302**



为了减少访问未初始化数据的机会，你还应遵循另一条提示：

• 将类的所有方法编译为托管代码或本机代码。不要在类中混合编译模型。如果 `HelperClass` 的所有方法都编译为托管代码，则初始化问题就不会存在。在托管代码与本机代码之间提供清晰的分离，是你应遵循的一条重要通用规则。

**/clr:pure DLL 中的 CRT 初始化**

到目前为止，我讨论的大部分信息仅适用于混合代码 DLL。对于使用 `/clr:pure` 编译的 DLL，情况有所不同，因为存在以下两个重要限制：

• 使用 `/clr:pure` 构建的 DLL 只能包含托管代码。

• 使用 `/clr:pure` 构建的 DLL 不能具有本机调用约定的函数。

第一个限制消除了一个重大陷阱。由于没有可执行的本机代码，因此不存在初始化时序问题。所有 CRT 初始化都在模块构造函数中完成。



由于第二个限制，一个强大的选项缺失了。由于无法定义具有原生调用约定的函数，因此无法从纯 IL DLL 中导出函数。对于客户端而言，纯 IL DLL 只能通过托管 API 进行访问。因此，纯 IL DLL 只能从托管客户端调用。因此，纯 IL DLL 无法延迟加载 CLR。

**总结**

在本章中，我讨论了关于在不同程序集类型中初始化 CLR 和 CRT 的几个实现细节。如你所见，了解这些知识对于防止一系列特殊问题是必要的，其中大多数问题与全局变量的初始化有关。

[www.it-ebooks.info](http://www.it-ebooks.info/)

附 录 A

以编程方式更新

.NET 安全策略

**下**面的示例应用程序期望将签名程序集的路径作为命令行参数。它会修改 .NET 安全策略，以便传入的程序集以及所有使用相同强名称签名的其他程序集将以完全信任权限执行。

由于此应用程序不使用 FCL 中的反射 API，因此即使是混合代码的 EXE 文件也可以作为命令行参数传递。此外，它隐式地避免了由其他 CAS 配置引起的名称冲突。你可以从 Apress 网站（www.apress.com/）的源代码/下载部分下载此示例。

// TrustStrongNameFromAssembly.cpp

// 使用 "cl /clr TrustStrongNameFromAssembly.cpp" 构建

#include <vcclr.h>

#include <strongname.h>

#using <System.dll>

using namespace System;

using namespace System::Collections;

using namespace System::Text;

using namespace System::Runtime::InteropServices;

using namespace System::Security;

using namespace System::Security::Policy;

using namespace System::Security::Permissions;

void DumpHelp()

{

Console::WriteLine(

"用法: TrustStrongName <使用要信任的公钥签名的程序集>");

}

PolicyLevel^ FindPolicyLevel(String^ name)

{

IEnumerator^ levels = SecurityManager::PolicyHierarchy(); **303**

[www.it-ebooks.info](http://www.it-ebooks.info/)

**304**

附 录 A ■ 以编程方式更新 .NET 安全策略

while (levels->MoveNext())

{

PolicyLevel^ level = safe_cast<PolicyLevel^>(levels->Current); if (level->Label == name)

return level;

}

return nullptr;

}

NamedPermissionSet^ FindNamedPermissionSet(PolicyLevel^ policyLevel, String^ name)

{

if (!policyLevel)

throw gcnew ArgumentNullException("policyLevel"); if (!name)

throw gcnew ArgumentNullException("name");

for each(NamedPermissionSet^ nps in policyLevel->NamedPermissionSets) if (nps->Name == name)

return nps;

return nullptr;

}

CodeGroup^ FindCodeGroup(CodeGroup^ parent, String^ name)

{

if (!parent)

throw gcnew ArgumentNullException("parent"); if (!name)

throw gcnew ArgumentNullException("name");

for each (CodeGroup^ cg in parent->Children)

if (cg->Name == name)

return cg;

return nullptr;

}

void GetPublicKeyAndPublicKeyToken(

String^ assemblyFilename,

[Out] array<Byte>^% publicKey,

[Out] array<Byte>^% publicKeyToken)

{

pin_ptr<wchar_t const> wszAssemblyFileName = ::PtrToStringChars(assemblyFilename); BYTE *pbStrongNameToken = 0;

ULONG cbStrongNameToken = 0;

BYTE *pbPublicKeyBlob = 0;

ULONG cbPublicKeyBlob = 0;

[www.it-ebooks.info](http://www.it-ebooks.info/)

附 录 A ■ 以编程方式更新 .NET 安全策略

**305**

if (!StrongNameTokenFromAssemblyEx(wszAssemblyFileName,

&pbStrongNameToken,

&cbStrongNameToken,

&pbPublicKeyBlob,

&cbPublicKeyBlob))

{

DWORD err = StrongNameErrorInfo();

throw gcnew Exception(

String::Format("StrongNameTokenFromAssemblyEx 导致错误 {0}", err));

}

// 此代码复制

publicKeyToken = gcnew array<Byte>(cbStrongNameToken); Marshal::Copy(IntPtr(pbStrongNameToken), publicKeyToken, 0, cbStrongNameToken); StrongNameFreeBuffer(pbStrongNameToken);

publicKey = gcnew array<Byte>(cbPublicKeyBlob); Marshal::Copy(IntPtr(pbPublicKeyBlob), publicKey, 0, cbPublicKeyBlob); StrongNameFreeBuffer(pbPublicKeyBlob);

}

int main(array<System::String ^> ^args)

{

array<Char>^ hexDigits =



{ '0', '1', '2', '3', '4', '5', '6', '7', '8',

'9', 'A', 'B', 'C', 'D', 'E', 'F' };

Console::WriteLine("TrustStrongName");

Console::WriteLine("作者：Marcus Heege - 不提供任何担保"); Console::WriteLine();

if (args->Length != 1)

{

DumpHelp();

return 1;

}

if (args[0] == "/?" || args[0] == "-?")

{

DumpHelp();

return 0;

}

try

{

array<Byte>^ publicKey = nullptr;

array<Byte>^ publicKeyToken = nullptr;

GetPublicKeyAndPublicKeyToken(args[0], publicKey, publicKeyToken); Console::WriteLine("公钥：");

[www.it-ebooks.info](http://www.it-ebooks.info/)

**306**

附录 A ■ 以编程方式更新 .NET 安全策略

for each(Byte b in publicKey)

Console::Write("{0}{1}", hexDigits[b >> 4], hexDigits[b & 0xF]); Console::WriteLine();

StringBuilder sb(publicKeyToken->Length * 2);

for each(Byte b in publicKeyToken)

sb.AppendFormat("{0}{1}", hexDigits[b >> 4], hexDigits[b & 0xF]); String^ strPublicKeyToken = sb.ToString();

Console::WriteLine("公钥令牌：{0}", strPublicKeyToken); PolicyLevel^ machineLevel = FindPolicyLevel("machine"); if (!machineLevel)

throw gcnew Exception("未找到计算机级别。"); NamedPermissionSet^ npsFullTrust =

FindNamedPermissionSet(machineLevel, "FullTrust"); if (!npsFullTrust)

throw gcnew Exception("未找到 FullTrust 权限集"); PolicyStatement^ polStmtFullTrust = gcnew PolicyStatement(npsFullTrust); String^ codeGroupName = String::Format("PKT{0}FullTrust", strPublicKeyToken); CodeGroup^ cgPKTFullTrust = FindCodeGroup(machineLevel->RootCodeGroup, codeGroupName);

if (cgPKTFullTrust)

{

Console::WriteLine("正在删除现有代码组 " + codeGroupName); machineLevel->RootCodeGroup->RemoveChild(cgPKTFullTrust);

}

Console::WriteLine("正在添加新代码组 " + codeGroupName); StrongNamePublicKeyBlob^ snpkb = gcnew StrongNamePublicKeyBlob(publicKey); StrongNameMembershipCondition^ snmc =

gcnew StrongNameMembershipCondition(snpkb, nullptr, nullptr); cgPKTFullTrust = gcnew UnionCodeGroup(snmc, polStmtFullTrust); cgPKTFullTrust->Name = codeGroupName;

machineLevel->RootCodeGroup->AddChild(cgPKTFullTrust); Console::WriteLine("正在保存计算机策略级别"); SecurityManager::SavePolicyLevel(machineLevel);

}

catch (Exception^ ex)

{

Console::WriteLine("发生错误：" + ex->Message); return 1;

}

Console::WriteLine("成功");

return 0;

}

[www.it-ebooks.info](http://www.it-ebooks.info/)

附录 B

测量 Thunk 的性能

**本**附录包含用于测量第 9 章中 thunk 性能的应用程序。你可以从 Apress 网站 (http://www.apress.com) 的源代码/下载部分下载此示例。

//////////////////////////////////////

// TestLibManagedParts.cpp

// 使用 "CL /c /clr TestLibPart2.cpp" 编译

static long g_l = 0;

extern "C" __declspec(dllexport)

void __stdcall fManagedFromDLL()

{

++g_l;

}

class __declspec(dllexport) NativeClassFromDLLWithManagedCode

{

public:

void f()

{

++g_l;

};

virtual void vf()

{

++g_l;

}

};

//////////////////////////////////////

// TestLib.cpp

// 使用 "CL /MD /LD TestLib.cpp /link TestLibManagedParts.obj" 构建

**307**

[www.it-ebooks.info](http://www.it-ebooks.info/)

**308**

附录 B ■ 测量 Thunk 的性能

static long g_l = 0;

extern "C" __declspec(dllexport)

void __stdcall fNativeFromDLL()

{

++g_l;

}

class __declspec(dllexport) NativeClassFromDLLWithNativeCode

{

public:

void f()

{

++g_l;

};

virtual void vf()

{

++g_l;

}

};

//////////////////////////////////////

// ThunkPerformanceManagedParts.cpp

// 使用 "CL /c /clr ThunkPerformanceManagedParts.cpp" 构建

#define _WIN32_WINNT 0x400

#include <windows.h>

#include <iostream>

using namespace std;

static long g_l = 0;

using namespace System::Runtime::CompilerServices;

//////////////////////

// 在不同测量中调用的目标函数

[MethodImpl(MethodImplOptions::NoInlining)]

__declspec(noinline)

void __stdcall fManagedLocal()

{

++g_l;

}

extern void __stdcall fNativeLocal();

[www.it-ebooks.info](http://www.it-ebooks.info/)

附录 B ■ 测量 Thunk 的性能

**309**

class NativeClassWithNativeCode

{

public:



void __thiscall f();

virtual void __thiscall vf();

};

class NativeClassWithManagedCode

{

public:

void f()

{

++g_l;

}

virtual void vf()

{

++g_l;

}

};

class NativeClassWithVirtualClrCallFunction

{

public:

virtual void __clrcall vf()

{

++g_l;

}

};

#pragma comment(lib, "TestLib.lib")

extern "C" __declspec(dllimport) void __stdcall fNativeFromDLL(); extern "C" __declspec(dllimport) void __stdcall fManagedFromDLL(); class __declspec(dllimport) NativeClassFromDLLWithNativeCode

{

public:

void f();

virtual void vf();

};

class __declspec(dllimport) NativeClassFromDLLWithManagedCode

{

public:

void f();

virtual void vf();

};

///////////////////////

// 用于性能测量的辅助类

[www.it-ebooks.info](http://www.it-ebooks.info/)

**310**

附录 B ■ 测量 Thunk 的性能

class MeasureHelper

{

static long long perfFreq;

int threadPriority;

long long startCounter, finishCounter;

public:

void StartMeasuring();

void StopMeasuring();

double GetMeasuredTime();

};

///////////////////////

// 执行实际测量的函数

extern int numberOfCalls;

typedef void (__stdcall* PFN)();

void __stdcall MeasureCallsFromManagedCaller

(PFN pfn, const char* szFunctionName, bool bIndirect)

{

MeasureHelper mh;

mh.StartMeasuring();

pfn();

mh.StopMeasuring();

cout << mh.GetMeasuredTime()

<< "s\tfor 10e8 " << (bIndirect ? "indirect " : "") << "calls to "

<< szFunctionName << " from managed code" << endl;

}

#define IMPLEMENT_MANAGED_MEASURE_FUNCTION(targetfn) \ void __stdcall Call_from_managed_code_##targetfn() \

{ \

for (int i = 0; i < numberOfCalls; ++i) \

targetfn(); \

}

#define IMPLEMENT_MANAGED_MEASURE_FUNCTION_INDIRECT_CALL(targetfn) \ void __stdcall Call_indirectly_from_managed_code_##targetfn() \

{ \

PFN pfn = &targetfn; \

for (int i = 0; i < numberOfCalls; ++i) \

pfn(); \

}

IMPLEMENT_MANAGED_MEASURE_FUNCTION(fManagedLocal)

IMPLEMENT_MANAGED_MEASURE_FUNCTION(fNativeLocal)

[www.it-ebooks.info](http://www.it-ebooks.info/)

附录 B ■ 测量 Thunk 的性能

**311**

IMPLEMENT_MANAGED_MEASURE_FUNCTION_INDIRECT_CALL(fManagedLocal) IMPLEMENT_MANAGED_MEASURE_FUNCTION_INDIRECT_CALL(fNativeLocal) IMPLEMENT_MANAGED_MEASURE_FUNCTION(fManagedFromDLL)

IMPLEMENT_MANAGED_MEASURE_FUNCTION(fNativeFromDLL)

IMPLEMENT_MANAGED_MEASURE_FUNCTION_INDIRECT_CALL(fManagedFromDLL) IMPLEMENT_MANAGED_MEASURE_FUNCTION_INDIRECT_CALL(fNativeFromDLL) void __stdcall Call_via_clrcall_pointer_from_managed_code_fManagedLocal()

{

void (__clrcall* pfn)() = &fManagedLocal;

for (int i = 0; i < numberOfCalls; ++i)

pfn();

}

#define IMPLEMENT_MANAGED_MEASURE_MEMBERFUNCTION(classname, targetfn) \ void __stdcall Call_member_from_managed_code_##classname##targetfn() \

{ \

classname* p = new classname(); \

for (int i = 0; i < numberOfCalls; ++i) \

p->targetfn(); \

delete p; \

}

IMPLEMENT_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassWithManagedCode, f); IMPLEMENT_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassWithNativeCode, f); IMPLEMENT_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassWithManagedCode, vf); IMPLEMENT_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassWithVirtualClrCallFunction,vf); IMPLEMENT_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassWithNativeCode, vf); IMPLEMENT_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassFromDLLWithManagedCode, f); IMPLEMENT_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassFromDLLWithNativeCode, f); IMPLEMENT_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassFromDLLWithManagedCode, vf); IMPLEMENT_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassFromDLLWithNativeCode, vf);

};

//////////////////////////////////////

// ThunkPerformance.cpp

// 使用 "CL /clr ThunkPerformance.cpp /link ThunkPerformanceManagedParts.obj" 构建

#define _WIN32_WINNT 0x400

#include <windows.h>

#include <iostream>

using namespace std;

//////////////////////

// 在不同测量中调用的目标函数

static long g_l = 0;

[www.it-ebooks.info](http://www.it-ebooks.info/)

**312**

附录 B ■ 测量 Thunk 的性能

void __stdcall fManagedLocal();

__declspec(noinline)

void __stdcall fNativeLocal()

{

++g_l;

}

class NativeClassWithManagedCode

{

public:

void f() ;

virtual void vf();

};

class NativeClassWithNativeCode

{

public:

void f()

{

++g_l;

};

virtual void vf()

{

++g_l;

}

};

#pragma comment(lib, "TestLib.lib")

extern "C" __declspec(dllimport) void __stdcall fNativeFromDLL(); extern "C" __declspec(dllimport) void __stdcall fManagedFromDLL(); class __declspec(dllimport) NativeClassFromDLLWithNativeCode

{

public:

void f();

virtual void vf();

};

class __declspec(dllimport) NativeClassFromDLLWithManagedCode

{

public:

void f();

virtual void vf();

};

[www.it-ebooks.info](http://www.it-ebooks.info/)

附录 B ■ 测量 Thunk 的性能

**313**

////////////////////

// 执行实际测量的函数的声明

int numberOfCalls = 100000000;

typedef void (__stdcall* PFN)();

void __stdcall MeasureCallsFromNativeCaller

(PFN pfn, const char* szFunctionName, bool bCallOnce); void __stdcall MeasureCallsFromManagedCaller

(PFN pfn, const char* szFunctionName, bool bCallOnce);

#define IMPLEMENT_NATIVE_MEASURE_FUNCTION(targetfn) \ void __stdcall Call_from_native_code_##targetfn() \

{ \

for (int i = 0; i < numberOfCalls; ++i) \

targetfn(); \

}

#define IMPLEMENT_NATIVE_MEASURE_FUNCTION_INDIRECT_CALL(targetfn) \ void __stdcall Call_indirectly_from_native_code_##targetfn() \

{ \

PFN pfn = &targetfn; \

for (int i = 0; i < numberOfCalls; ++i) \

pfn(); \

}

IMPLEMENT_NATIVE_MEASURE_FUNCTION(fManagedLocal)

IMPLEMENT_NATIVE_MEASURE_FUNCTION(fNativeLocal)

IMPLEMENT_NATIVE_MEASURE_FUNCTION_INDIRECT_CALL(fManagedLocal) IMPLEMENT_NATIVE_MEASURE_FUNCTION_INDIRECT_CALL(fNativeLocal) IMPLEMENT_NATIVE_MEASURE_FUNCTION(fManagedFromDLL)

IMPLEMENT_NATIVE_MEASURE_FUNCTION(fNativeFromDLL)

IMPLEMENT_NATIVE_MEASURE_FUNCTION_INDIRECT_CALL(fManagedFromDLL) IMPLEMENT_NATIVE_MEASURE_FUNCTION_INDIRECT_CALL(fNativeFromDLL)

#define DECLARE_MANAGED_MEASURE_FUNCTION(targetfn) \

void __stdcall Call_from_managed_code_##targetfn();

#define DECLARE_MANAGED_MEASURE_FUNCTION_INDIRECT_CALL(targetfn) \ void __stdcall Call_indirectly_from_managed_code_##targetfn(); DECLARE_MANAGED_MEASURE_FUNCTION(fManagedLocal)

DECLARE_MANAGED_MEASURE_FUNCTION(fNativeLocal)

DECLARE_MANAGED_MEASURE_FUNCTION_INDIRECT_CALL(fManagedLocal) void __stdcall Call_via_clrcall_pointer_from_managed_code_fManagedLocal(); DECLARE_MANAGED_MEASURE_FUNCTION_INDIRECT_CALL(fNativeLocal) DECLARE_MANAGED_MEASURE_FUNCTION(fManagedFromDLL)

[www.it-ebooks.info](http://www.it-ebooks.info/)

**314**

附录 B ■ 测量 Thunk 的性能

DECLARE_MANAGED_MEASURE_FUNCTION(fNativeFromDLL)

DECLARE_MANAGED_MEASURE_FUNCTION_INDIRECT_CALL(fManagedFromDLL) DECLARE_MANAGED_MEASURE_FUNCTION_INDIRECT_CALL(fNativeFromDLL)

#define IMPLEMENT_NATIVE_MEASURE_MEMBERFUNCTION(classname, memberfn) \ void __stdcall Call_member_from_native_code_##classname##memberfn() \

{ \

classname* p = new classname(); \

for (int i = 0; i < numberOfCalls; ++i) \

p->memberfn(); \

delete p; \

}

IMPLEMENT_NATIVE_MEASURE_MEMBERFUNCTION(NativeClassWithManagedCode, f); IMPLEMENT_NATIVE_MEASURE_MEMBERFUNCTION(NativeClassWithNativeCode, f); IMPLEMENT_NATIVE_MEASURE_MEMBERFUNCTION(NativeClassWithManagedCode, vf); IMPLEMENT_NATIVE_MEASURE_MEMBERFUNCTION(NativeClassWithNativeCode, vf); IMPLEMENT_NATIVE_MEASURE_MEMBERFUNCTION(NativeClassFromDLLWithManagedCode, f); IMPLEMENT_NATIVE_MEASURE_MEMBERFUNCTION(NativeClassFromDLLWithNativeCode, f); IMPLEMENT_NATIVE_MEASURE_MEMBERFUNCTION(NativeClassFromDLLWithManagedCode, vf); IMPLEMENT_NATIVE_MEASURE_MEMBERFUNCTION(NativeClassFromDLLWithNativeCode, vf);



#define DECLARE_MANAGED_MEASURE_MEMBERFUNCTION(classname, memberfn) \ void __stdcall Call_member_from_managed_code_##classname##memberfn(); DECLARE_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassWithManagedCode, f); DECLARE_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassWithNativeCode, f); DECLARE_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassWithManagedCode, vf); DECLARE_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassWithVirtualClrCallFunction, vf); DECLARE_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassWithNativeCode, vf); DECLARE_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassFromDLLWithManagedCode, f); DECLARE_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassFromDLLWithNativeCode, f); DECLARE_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassFromDLLWithManagedCode, vf); DECLARE_MANAGED_MEASURE_MEMBERFUNCTION(NativeClassFromDLLWithNativeCode, vf); struct MeasureData

{

const char* funcName;

PFN testFunc;

bool managedCaller;

bool indirectCall;

};

#define MANAGEDCALLER = 1

#define NATIVECALLER = 2

#define DIRECTCALL = 1

#define INDIRECTCALL = 2

[www.it-ebooks.info](http://www.it-ebooks.info/)

附录 B ■ 测量 THUNK 的性能

**315**

#define MEASURE_ENTRY_MANAGEDCALLER_DIRECTCALL(targetfn) \

{ #targetfn, Call_from_managed_code_##targetfn, true, false }

#define MEASURE_ENTRY_MANAGEDCALLER_INDIRECTCALL(targetfn) \

{ #targetfn, Call_indirectly_from_managed_code_##targetfn, true, true }

#define MEASURE_ENTRY_NATIVECALLER_DIRECTCALL(targetfn) \

{ #targetfn, Call_from_native_code_##targetfn, false, false }

#define MEASURE_ENTRY_NATIVECALLER_INDIRECTCALL(targetfn) \

{ #targetfn, Call_indirectly_from_native_code_##targetfn, false, true }

#define MEASURE_ENTRY_MANAGEDCALLER_MEMBER(classname, memberfn) \

{ #classname "::" #memberfn, \

Call_member_from_managed_code_##classname##memberfn, true, false }

#define MEASURE_ENTRY_NATIVECALLER_MEMBER(classname, memberfn) \

{ #classname "::" #memberfn, \

Call_member_from_native_code_##classname##memberfn, false, false }

void Measure(MeasureData* pMeasureData, int cMeasureData)

{

for (int iEntry = 0; iEntry < cMeasureData; ++iEntry)

{

MeasureData& md = pMeasureData[iEntry];

if (md.managedCaller)

MeasureCallsFromManagedCaller(md.testFunc, md.funcName, md.indirectCall); else

MeasureCallsFromNativeCaller(md.testFunc, md.funcName, md.indirectCall);

}

}

///////////////////////

// 入口点

int main()

{

// 执行一次以确保 JIT 编译已完成 fManagedLocal(); fManagedFromDLL();

NativeClassWithManagedCode n1; n1.f(); n1.vf();

NativeClassFromDLLWithManagedCode n2; n2.f(); n2.vf(); MeasureData md1[] =

{

MEASURE_ENTRY_MANAGEDCALLER_DIRECTCALL (fManagedLocal ), MEASURE_ENTRY_NATIVECALLER_DIRECTCALL (fManagedLocal ), MEASURE_ENTRY_MANAGEDCALLER_INDIRECTCALL(fManagedLocal ),

{"fManagedLocal (via __clrcall pointer)",

Call_via_clrcall_pointer_from_managed_code_fManagedLocal, true, false}, MEASURE_ENTRY_NATIVECALLER_INDIRECTCALL (fManagedLocal ), MEASURE_ENTRY_MANAGEDCALLER_DIRECTCALL (fManagedFromDLL), MEASURE_ENTRY_NATIVECALLER_DIRECTCALL (fManagedFromDLL), MEASURE_ENTRY_MANAGEDCALLER_INDIRECTCALL(fManagedFromDLL), MEASURE_ENTRY_NATIVECALLER_INDIRECTCALL (fManagedFromDLL),

[www.it-ebooks.info](http://www.it-ebooks.info/)

**316**

附录 B ■ 测量 THUNK 的性能

MEASURE_ENTRY_MANAGEDCALLER_DIRECTCALL (fNativeLocal ), MEASURE_ENTRY_NATIVECALLER_DIRECTCALL (fNativeLocal ), MEASURE_ENTRY_MANAGEDCALLER_INDIRECTCALL(fNativeLocal ), MEASURE_ENTRY_NATIVECALLER_INDIRECTCALL (fNativeLocal ), MEASURE_ENTRY_MANAGEDCALLER_DIRECTCALL (fNativeFromDLL ), MEASURE_ENTRY_NATIVECALLER_DIRECTCALL (fNativeFromDLL ), MEASURE_ENTRY_MANAGEDCALLER_INDIRECTCALL(fNativeFromDLL ), MEASURE_ENTRY_NATIVECALLER_INDIRECTCALL (fNativeFromDLL )

};

Measure(md1, sizeof(md1)/sizeof(*md1));

MeasureData md2[] =

{



MEASURE_ENTRY_MANAGEDCALLER_MEMBER(NativeClassWithManagedCode , f ), MEASURE_ENTRY_NATIVECALLER_MEMBER (NativeClassWithManagedCode , f ), MEASURE_ENTRY_MANAGEDCALLER_MEMBER(NativeClassWithManagedCode , vf), MEASURE_ENTRY_MANAGEDCALLER_MEMBER(NativeClassWithVirtualClrCallFunction, vf), MEASURE_ENTRY_NATIVECALLER_MEMBER (NativeClassWithManagedCode , vf), MEASURE_ENTRY_MANAGEDCALLER_MEMBER(NativeClassFromDLLWithManagedCode, f ), MEASURE_ENTRY_NATIVECALLER_MEMBER (NativeClassFromDLLWithManagedCode, f ), MEASURE_ENTRY_MANAGEDCALLER_MEMBER(NativeClassFromDLLWithManagedCode, vf), MEASURE_ENTRY_NATIVECALLER_MEMBER (NativeClassFromDLLWithManagedCode, vf), MEASURE_ENTRY_MANAGEDCALLER_MEMBER(NativeClassWithNativeCode , f ), MEASURE_ENTRY_NATIVECALLER_MEMBER (NativeClassWithNativeCode , f ), MEASURE_ENTRY_MANAGEDCALLER_MEMBER(NativeClassWithNativeCode , vf), MEASURE_ENTRY_NATIVECALLER_MEMBER (NativeClassWithNativeCode , vf), MEASURE_ENTRY_MANAGEDCALLER_MEMBER(NativeClassFromDLLWithNativeCode , f ), MEASURE_ENTRY_NATIVECALLER_MEMBER (NativeClassFromDLLWithNativeCode , f ), MEASURE_ENTRY_MANAGEDCALLER_MEMBER(NativeClassFromDLLWithNativeCode , vf), MEASURE_ENTRY_NATIVECALLER_MEMBER (NativeClassFromDLLWithNativeCode , vf)

};

Measure(md2, sizeof(md2)/sizeof(*md2));

}

///////////////////////

// 用于性能测量的辅助类

class MeasureHelper

{

static long long perfFreq;

int threadPriority;

long long startCounter, finishCounter;

public:

void StartMeasuring()

{

if (perfFreq == 0)

[www.it-ebooks.info](http://www.it-ebooks.info/)

附 录 B ■ 测量 Thunk 的性能

**317**

::QueryPerformanceFrequency((LARGE_INTEGER*)&perfFreq);

// 提升优先级以避免线程调度副作用 threadPriority = ::GetThreadPriority(::GetCurrentThread());

::SetThreadPriority(::GetCurrentThread(), THREAD_PRIORITY_TIME_CRITICAL);

::QueryPerformanceCounter((LARGE_INTEGER*)&startCounter);

}

void StopMeasuring()

{

::QueryPerformanceCounter((LARGE_INTEGER*)&finishCounter);

::SetThreadPriority(::GetCurrentThread(), threadPriority);

}

double GetMeasuredTime()

{

return (finishCounter - startCounter) / (double)perfFreq;

}

};

long long MeasureHelper::perfFreq = 0;

void __stdcall MeasureCallsFromNativeCaller

(PFN pfn, const char* szFunctionName, bool bIndirect)

{

MeasureHelper mh;

mh.StartMeasuring();

pfn();

mh.StopMeasuring();

cout << mh.GetMeasuredTime()

<< "s\tfor 10e8 " << (bIndirect ? "indirect " : "") << "calls to "

<< szFunctionName << " from native code" << endl;

}

[www.it-ebooks.info](http://www.it-ebooks.info/)

索引

**数字**

程序集, 49–59

4793 警告, 169

调用本机函数和, 211

依赖的, 146

部署, 55–59

**符号**

标识, 53

_ 下划线, 82, 106

安装到 GAC, 57

% 前缀运算符, 82, 130, 132

加载, 55–59, 281

& 取地址运算符, 82, 130, 132

元数据和, 49

[ ] 方括号, 67

混合代码, 7, 144, 148, 160

^ 脱字符, 跟踪句柄和, 16

非 CRT 依赖的, 286

+= 运算符, 111

输出文本文件, 50

. 命名空间分隔符, 60

签名, 54

... 省略号, 83

启动, 279–302

类型名称和, 34

**A**

卸载, 57

抽象基类, 通过 PEVerify.exe 验证, 152

避免版本问题, 97

查看内容, 50

抽象函数, 94

Assembly 类, 52, 59, 68

abstract 关键字, 89, 93

程序集链接器 (AL.EXE) 工具, 58

访问已释放的对象, 132

程序集清单, 51

访问器方法, 98

程序集限定的类型名称, 34, 61

AccessViolationException, 166

程序集引用, 31

add 访问器, 115

程序集解析, 55, 59

add_PageDumped 方法, 113

程序集解析器, 55

取地址运算符 (&), 本机引用和, 82, 130, 132

程序集版本控制, 字段和, 86

/ASSEMBLYDEBUG 链接器选项, 262, 265

ADO.NET, 251

AssemblyInfo.cpp, 53

AL.EXE (程序集链接器) 工具, 58

AssemblyQualifiedName 属性, 61

歧义警告, 91

_ASSERT 宏, 45

应用程序基目录, 55

Assert 静态辅助函数, 45

应用程序配置文件, 46, 55, 57, 145

赋值运算符, 140

应用程序, 启动/执行, 279



异步异常、终结处理与，

AppSettings 属性，第 87 页

第 269–274 页

参数类型，映射，第 243 页

as_friend 修饰符，第 75 页

ArgumentException，第 94、98 页

Attribute 类，第 67 页

ArgumentNullException 类，第 87 页

Attribute 后缀，第 67 页

参数，第 83 页

特性，第 67 页

Array 类，第 77 页

AttributeTargets 枚举，第 68 页

ArrayList 类，第 100 页

AttributeUsageAttribute 类，第 68 页

数组，第 24 页

自动释放，第 128–132 页

**第 319 页**

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 320 页**

■索引

auto_gcroot 模板，第 191–196、257 页

CancelEventArgs 类，第 111、112 页

auto_handle 模板，第 135–139、257 页

CancelEventHandler 委托，第 111 页

auto_ptr 模板，第 136 页

脱字符 (^)，跟踪句柄与，第 16 页

CAS（代码访问安全），第 151–154 页

**B**

CASPOL.EXE 工具，第 154 页

强制转换托管类型，第 43 页

BackgroundWorker 组件，第 104 页

类别，属性分组为，第 105 页

后备存储，第 99、115 页

Category 特性，第 108、113 页

BadImageFormatException，第 145 页

__cdecl 调用约定，第 207 页

基类，第 120、123 页

CER（约束执行区域），第 272 页

beforefieldinit 修饰符，第 87 页

CFile 类，第 128 页

行为类似关系，第 89 页

Changed 事件，第 197 页

BinaryFormatter，第 70 页

class 关键字，第 73 页

BinaryReader 类，第 39、66 页

清理，第 128–130 页

BinaryWriter 类，第 39、66 页

auto_handle 模板与，第 137 页

BindingFlags 枚举器，第 67 页

析构函数与，第 124 页

主体，构造函数，第 117、121、123 页

最后机会，第 257 页

装箱，第 20、77 页

CLI（公共语言基础结构），第 2 页

Browsable 特性，第 108 页

Click 事件，第 115 页

生成工具，形实转换程序与，第 204 页

CloseHandle 函数，第 128 页

Button 类，第 115 页

CLR（公共语言运行时），第 2、143 页

按引用参数，第 239 页

应用程序启动与，第 280 页

字节流，第 49 页

延迟加载与，第 288–291 页

形实转换程序与，第 204 页

**C**

/clr 编译器开关，第 3、13–16、145–154、159、

C 结构，托管代码与，第 177–180 页

161 页

C++ 类

跨托管-非托管边界调用，第 214 页

C/C++ 运行时库与，第 155 页

在托管代码中使用，第 180 页

调用约定与，第 207 页

引用托管对象，第 190–196 页

/Zl 编译器开关与，第 284 页

包装，第 237–250 页

/clr:pure 编译器开关，第 145–154、159、302 页

C/C++ 运行时库与，第 155 页

C++ 异常，第 162、166、242 页

/Zl 编译器开关与，第 284 页

C++ 托管扩展，第 76 页

/clr[:pure] 编译器开关，第 281 页

C++ 模板，编译模型与，第 170 页

/clr:safe 编译器开关，第 145–154 页

C++ 类型名称，第 34 页

C/C++ 运行时库与，第 155 页

CRT 与，第 284 页

C++/CLI，第 1–10、143–171 页

__clrcall 调用约定，第 207、209、223 页

编译模型，选择哪个，第 8 页

/CLRUNMANAGEDCODECHECK 链接器标志，

145–154 页

为项目重新配置，第 157–162 页

CLS（公共语言规范），第 235 页

C/C++ 运行时库。*参见* CRT

符合 CLS 的类型，第 235、238–242 页

CALL 指令，第 210 页

CLS 规则，第 237、250 页

调用约定，第 207 页

CLSCompliantAttribute，第 235 页

驼峰式大小写名称，第 82 页

代码访问安全 (CAS)，第 151–154 页

Cancel 属性，第 112 页

CodeBase 属性，第 52 页

[www.it-ebooks.info](http://www.it-ebooks.info/)

■索引

**321**

CoInitialize，第 160 页

Copy 静态函数，第 185 页

CoInitializeEx，第 160 页

_CorDllMain 函数，第 288、291 页

Collections 命名空间，第 99 页

_CorExeMain 入口点，第 280、285 页

COM 接口，不可变性，第 96 页

协变，第 29 页

COM 互操作性，第 33 页

.cpp 文件扩展名，第 3 页

COM 服务器，注册，第 160 页

CREATE ASSEMBLY 命令，第 149 页

Combine 方法，第 111 页

CREATE PROCEDURE 命令，第 149 页

命令行参数，第 36 页

CreateFile 函数，第 128 页

公共语言基础结构 (CLI)，第 2 页

CreateInstance 方法，第 62、66 页

公共语言运行时。*参见* CLR

创建

公共语言规范 (CLS)，第 235 页

应用程序配置文件，第 55 页

公共类型系统。*参见* CTS

枚举，第 77 页

Compact Framework，第 144 页

密钥对，第 54 页

CompareTo 方法，第 94 页

发布者策略程序集，第 58 页

兼容性，第 4 页

CriticalFinalizerObject 类，第 268 页

编译模型

CRT（C/C++ 运行时库），第 155 页

更快地找到它

比较（表格），第 156 页

初始化与，第 281–302 页

建议，第 169 页

将混合代码程序集链接到，第 283 页

选择哪个，第 145–154 页

Cryptography 命名空间，第 250 页

编译器开关，第 143、145–162 页

CTS（公共类型系统），第 11、14 页

调用约定与，第 207 页

语言互操作性与，第 235 页

http://superinde

兼容性与，第 154 页

命名空间与，第 35 页

编译器警告 4793，第 169 页

CTS 类型名称，第 34 页



CompilerServices 命名空间，74，272

区域性，程序集与，53，56

Component 类，103，106，115

自定义特性类，命名

组件类，定义你自己的，106

约定与，82

x.apr

ComponentModel 命名空间，107

自定义事件，定义，108–115

组件，102，105

ess.com/

复合格式化，37

**D**

配置文件，46，55，58，145

数据成员，命名约定与，82

Console 类，32

数据库表，59

const 字段，86

DataContractSerializer，71

const 方法，85

DataSet 类，251

const 修饰符，176，239

DataTable 类，251

约束执行区域 (CER)，272

dCombined 多播委托，111

ConstructorInfo 类，63

死锁，292

构造函数，76，77，117–123

Debug 类，45

拷贝赋值运算符，值类型与，

Debuggable 特性，262

调试

拷贝构造函数，76，138，140

辅助函数用于，45

复制本地依赖项属性，

托管代码，262

程序集引用与，34

托管调试助手与，295

复制本地属性，程序集引用

Decrypt 函数，235，243

与，33

解密，235，243–250

复制本地附属程序集属性，

默认参数，84

程序集引用与，34

[www.it-ebooks.info](http://www.it-ebooks.info/)

**322**

■索引

默认调用约定，207

省略号 (...)，83

默认属性，101

Emit 命名空间，85

定义托管类型，73–116

EnableRaisingEvents 属性，105，197

Delegate 类，110

Encrypt 函数，235，243

委托映射，199

加密，235，243–250

委托，108–114

EntryPointNotFoundException，128

delegate_proxy_type 类，200

枚举类，73，77

delete 运算符，123，126，257

Enum 结构，77，88

部署程序集，55–59

枚举，77

Derived 类，90，93，118，123

Environment 类，231

Description 特性，108，113

Equals 方法，12

反序列化，64–69

错误报告，40

Deserialize 方法，66

事件处理程序委托，111–114

Design 类别，105

事件处理程序签名，106

析构函数，123–128

事件处理程序，197

托管类型与，134

EventArgs 类，111

值类型与，76

EventArgs 类型，111

确定性清理，124

EventArgs^ 类型，106

开发者，thunk 与，204

EventHandler 委托，111

Dispose 方法，124–129

EventInfo 类，63

局限性，257

EventLog 组件，104

多次调用与，256，134

事件，105–115

已释放对象，访问，132

定义自定义，108–115

DisposedFlag 类，134

处理组件，105

DivideByZeroException，165

Exception 类，40，167

DLL 入口点，288

异常类，命名约定

DllImportAttribute，227，275

与，82

DllMain 函数，288，292–296

异常处理，40

跨托管-非托管边界，

_DllMainCRTStartup 函数，288，292，297

162–168

DLL。*参见* 程序集

异步异常与，269–274

DoNotSerializeThisField 特性，67

EXCEPTION_CONTINUE_SEARCH，163

双重 thunk，219，222

EXCEPTION_EXECUTE_HANDLER，163

示例应用程序下载，307

EXCEPTION_INT_DIVIDE_BY_ZERO，164

Drive 方法，97

Exchange 方法，256

Dump 方法，108

EXE 文件，混合代码与，148，160

dumpbin.exe 工具，146

EXE 项目，CLR 与，145

动态类型实例化，61

ExecutionEngineException，274

dynamic_cast 运算符，43，44

Exited 事件，105

显式重写，91

**E**

ECMA-372 标准，3

**F**

编辑并继续功能，155

f1 虚函数，118

/EHa 编译器开关，155

f2 虚函数，118

/EHs 编译器开关，155

f3 虚函数，118

[www.it-ebooks.info](http://www.it-ebooks.info/)

■索引

**323**

Fail 静态辅助函数，45

gcnew 运算符，15

__fastcall 调用约定，207

gcroot 模板，190–196

FCL（框架类库），11，251

泛型代码，动态类型实例化

Field 特性（AttributeTargets

与，61

枚举），68

Generic 命名空间，100

FieldInfo 类，63，66，68

泛型 thunk，226

字段，85，130

泛型，100

FileDumper 类，113–115，135

get 访问器方法，98

字段的自动释放与，130

Get 前缀，60，63，67

定义自定义组件类，108

GetCustomAttributes 方法，69

已释放对象与，133

GetExecutingAssembly 方法，52

FileLoadException，150

GetField 方法，63

FileName 属性，105，108



GetFields 方法, 63, 66

FileStream 类, 133, 268

GetFile 函数, 137, 139

FileStream 字段, 130

GetHashCode 方法, 12

FileSystemWatcher 类, 190, 197

GetInterface 函数, 291

更快地查找 a

终止化, 124, 257–274

GetLastError API, 40

异步异常与, 269–274

GetLastError 缓存, 226–231

图形提升问题与, 266

GetResponse 方法, 43

优先级排序, 268

GetType 方法, 12, 60

t

时序问题与, 260–266

GetTypes 方法, 60

http://superinde

何时实现, 259

GetValue 方法, 64

Finalize 方法, 257

GetWrappedObject 方法, 247

终结器, 124, 257

全局程序集缓存 (GAC), 56

FlagsAttribute 类, 78

全局函数, 109

for each 构造, 101

全局变量, 初始化, 296

x.apr

外键, 59

/Gm 编译器开关, 156

格式化器实现, 70

图形提升问题, 终止化与,

ess.com/

框架类库 (FCL), 11, 251

友元程序集, 74

对象图, 261

FullName 属性, 52

Grunkemeyer, Brian, 273

/FU 编译器开关, 32, 74

函数指针, 108, 217

**H**

函数 try 块, 118, 242

Handle 属性, 267, 270

**G**

has-a 关系, 98–102

GAC (全局程序集缓存), 56

HashTable 类, 100, 196

GACUtil.exe 工具, 57

头文件, 31, 34, 74

垃圾回收, 15

Hello, world 程序, 1

终止化时序问题与, 260

辅助函数, 用于调试, 45

最后机会清理与, 257

HRESULT 值, 40

元数据与, 31

HttpWebRequest, 44

对象与, 123

根引用与, 262

值类型数组与, 76

垃圾回收堆, 15

[www.it-ebooks.info](http://www.it-ebooks.info/)

**324**

■索引

**I**

互操作性元数据, 205

IComparable 接口, 94

互操作性 vtable, 206

ICryptoTransform 接口, 251

InteropServices 命名空间, 239, 275

ICustomAttributeProvider 接口, 68

IntPtr 结构, 238, 247

IDbCommand 接口, 98

IntPtr 值类型, 177

IDbConnection 接口, 98

InvalidCastException 类, 23, 79

标识概念, 34

Invoke 方法, 110

IDisposable 接口, 124–128, 134, 257

is 运算符 (C#), 44

IEnumerable 接口, 101

is-a 关系, 89

IL 汇编器 (ILASM.EXE), initonly 字段

IsDefined 方法, 68

与, 85

ISerializable 接口, 69

ILDASM, 50

IServiceProvider 接口, 35

接口的不变性, 96

隐式优化, 从本机到托管

**J**

的转换与, 208

JIT 编译, 静态 initonly 字段与, 86

隐式重写, 91

KeepAlive 方法, 265

隐式解引用变量, 128

#import 扩展, 31

继承, 88–94

**K**

本机类型与, 248

密钥文件, 54

私有/受保护, 89

密钥对, 创建, 54

公有, 90

关键字, 14

值类型与, 76

初始化时序问题, 298–302

**l**

Initialize 方法, 77

语言互操作性, 11, 235

InitializeComponent 方法, 103, 114

语言中立的类型名称, 60

initonly 字段, 85, 86

Length 属性, 98

内联 thunk, 225

行链接, 53

将程序集安装到 GAC, 57

链接器指令, 283

int 整数类型, 174

List 类型, 100

Int32 值类型, 174

List<Person^> 属性, 100

IntelliSense, 元数据与, 52

文本字段, 85

接口类, 73

Load 方法, 59, 150

接口

加载时死锁, 292

不变性, 96

加载时依赖项, 146

继承与, 88

加载器锁, 292

命名约定与, 82

LoadFrom 方法, 59, 150

数字后缀与, 97

加载程序集, 55–59, 281

重写, 94

Location 属性, 52

内部指针, 27, 183, 187

长整数类型, 174

InterlockedExchangePointer, 256

内部可见性修饰符, 79

互操作性, 6–9, 143, 203, 235

**M**

CTS 与, 11, 14

计算机配置文件, 46

语言, 11, 235

宏, 用于检查编译模型,

[www.it-ebooks.info](http://www.it-ebooks.info/)

■索引

**325**

_mainCRTStartup 入口点, 280

Marshal 类, 185, 231

托管数组, 24–28, 243

Math 类, 86, 90

初始化, 25

/MD 编译器开关, 155, 158

值类型定义与, 76

MDA (托管调试助手), 295

托管调用方, 208

/MDd 编译器开关, 155, 158

托管类, 命名约定与,

成员初始化列表, 117, 121, 123

内存, OutOfMemoryException 与, 273

托管代码, 2



元数据，31，49

C 结构与，177–180

运行时消费，59–69

C++ 类与，180

托管与非托管转换与，204

从托管代码调用本机函数，210–214

元数据表，59

调试，262

元数据令牌，59

转换为非托管代码，6，143

元数据非托管 API，52

托管调试助手 (MDA)，295

MethodBase 类，63

托管入口点，285

MethodInfo 类，63，68

托管枚举，77

方法，82–85

更快地查找

托管异常，40，155

迁移项目，157–162

跨越托管与非托管边界，

迁移策略，3

162–168

MissingMethodException 类，62

将 C++ 异常映射到，242

混合代码程序集，3，7，144，148，160

t

托管函数，从非托管代码调用

将 CRT 链接到，283

http://superinde

代码，205

启动，288–302

托管堆，2，15

混合代码开发，建议

托管接口，89

用于，168–171

托管内存，15，183–18，186

混合代码 EXE 文件，148，160

托管对象，190–196

模块构造函数，281，284，298

x.apr

托管代理类型，177–180

MSBUILD 工具，32

托管反射 API，52，59，63，67

mscoree.dll，280，284

ess.com/

托管堆栈，15

mscorlib.dll，32，236

托管字符串，转换为本机字符串，186

/MT 编译器开关，155

托管类型，11–15

/MTd 编译器开关，155

强制转换，43

多播委托，110

构造顺序，121

MulticastDelegate 类，110

构造函数与，117–123

定义，73–116

**N**

析构函数与，123–128，134

命名覆盖，92

具有关系与，98–102

命名空间限定的类型名称，34，60

本机类型与，173–201

命名空间分隔符 (.)，60

特殊成员函数，117–142

命名空间，32，35

类型名称与，34

命名冲突，避免，35

可见性与，74

命名约定

托管到非托管 thunk，276

用于特性类，67

托管与非托管转换，203–232

用于托管类型定义，82

重整目录名称，56

数值后缀与，97

清单，51

[www.it-ebooks.info](http://www.it-ebooks.info/)

**326**

■索引

本机调用方，208

OleInitialize，160

本机枚举，77

operator [ ]，101

本机函数，从托管代码调用，

优化，本机到托管

210–214

转换与，208

本机库，9，233–251

仅输出参数，239

本机指针，16，174，183–189

/out:<outfile> 参数，50

本机进程启动，281

OutAttribute，239

本机引用，82

OutOfMemoryException，273

本机资源，包装，255

override 关键字，92，94

本机堆栈，15

覆盖接口，94

本机字符串，转换为托管字符串，186

本机到托管转换，

**P**

优化与，208

p 指针，123

NativeCppClassAttribute，178

P/Invoke 函数，211，225，275

本机类型，托管类型与，173–201

P/Invoke 元数据，210，211–216

.NET，2

P/Invoke 类型封送，231

CTS 互操作性与，11

PageDumped 事件，108，111，114

元数据与，31

PageDumpedEventArgs 类，112

.NET CLR 内存，160

PageDumpedEventHandler 委托，112

.NET 异常，164

PagesDumped 属性，108，112

.NET 接口，不可变性，96

参数化类型，100

.NET 安全性，类型名称与，34

Parse 方法，79

.NET 安全策略，以编程方式更新

PascalCase 命名约定，82

，303–306

Path 属性，191

new abstract 关键字，93

PE 入口点，279，285

new 关键字，91，92

PE 文件格式，49

非 CLS 兼容类型，236

PerfMon.exe 工具，160

非确定性清理，123

性能监视器，160

非内联 thunk，226

PEVerify.exe 工具，152

非根引用，260

固定指针，184

非静态函数，109

固定对象，184

NonSerializableAttribute，69

pinvokeimpl 说明符，226

非平凡事件，114

插件，动态类型实例化与，61

nullptr，44，87，89，127

指针算术，183

NullReferenceException，44，166

指向成员的指针函数，109

数值后缀，97

指针，27

#pragma (un)managed，避免，168，170

**O**

预编译头，159

Object 类，12，32，100

前缀运算符 (%)，跟踪引用与，

接口与，89

82，130，132

虚函数覆盖与，93

PrepareConstrainedRegions，272

对象文件兼容性，4，8

PrepareDelegate 函数，273



对象头，18

PrepareMethod 函数，273

ObjectDisposedException，133，134

主键，59

对象，12，18

基元类型，13，236

[www.it-ebooks.info](http://www.it-ebooks.info/)

■索引

**327**

私有函数，接口成员与，95

ref class，73，89

私有继承，89

引用类型，20–23

私钥，54

定义 vs. 值类型，76

private 关键字，79

继承与，88

私有成员

引用（引用变量），260

访问，66

引用程序集，31

命名约定与，82

反射 API，49，52

私有类型可见性，74

Reflection 命名空间，52，63，68

Process 组件，104

Reflector，50

进程，104，105

ProcessStartupInfo 类，105

RegAsm.exe 工具，160

注册表子项，程序集引用与，33

项目引用，33

RegSvr32.exe 注册工具，160

项目级属性，修改，158

release 函数，138，141

属性

remove 访问器，115

按类别分组，105

Remove 方法，111

has-a 关系与，98

remove_PageDumped 方法，113

更快地查找

在项目级修改，158

资源获取，128

PropertyInfo 类，63

资源泄漏，257，269

受保护函数，接口成员与，

资源管理，117–142，253–278

构造函数与，117–123

t

受保护继承，89

析构函数与，123–128

http://superinde

protected 关键字，79

终结与，257–274

私有受保护可见性修饰符，80

延伸阅读资源

公有继承，90

异步委托，108

公钥加密，54

复合格式，37

public 关键字，79

Roeder, Lutz，50

x.apr

公有受保护可见性修饰符，79

根引用，260

公有类型可见性，74

/RTCcsu 编译器开关，156

ess.com/

PublicKeyToken，54，56

/RTCu 编译器开关，156

发布者策略程序集，58

RunClassConstructor 方法，88

运行时，使用元数据与，59–69

**Q**

代码运行时检查功能，156

Runtime 命名空间，69，74

Queue 类，100

**S**

**R**

SafeHandle 类，274

raise 访问器，115

safe_cast 运算符，44

raise_PageDumped 方法，113

示例应用程序，下载，307

秩，24

SampleComponent 类，103

/RCTc 编译器开关，156

SampleComponent.cpp 文件，103

ReadLine 方法，38

SampleComponent.h 文件，103

readonly 关键字 (C#)，85

沙盒执行，9，152

ReadToEnd 方法，38

附属程序集，53

为 C++/CLI 重新配置项目，157–162

sealed 关键字，89，93，95

RECT 结构，178

[www.it-ebooks.info](http://www.it-ebooks.info/)

**328**

■索引

安全性，编译模型与，151–154

StreamWriter 类，38，66

SecurityException，152

String 类，23，186

SEHException 类，167，242

字符串字面量，182

自修复能力，274

字符串池，24

SerializableAttribute，69

StringBuilder，24

序列化，64–69，71

字符串，在托管与原生之间转换

Serialize 方法，66

StringReader 实现，38

ServiceController 组件，104

StringToCoTaskMemAnsi 方法，231

set 访问器方法，98

强名称，54，56，303

_set_se_translator，164

SetValue 方法，64，66

Stroustrup, Bjarne，128

签名修饰符，174，176，239

struct 关键字，73

签名，事件处理程序与，106

后缀，数值，97

对程序集签名，54

SuppressFinalize 方法，259

程序集的简单名称，53，56

SuppressUnmanagedCodeSecurityAttribute，

SN.EXE 工具，54

SortedList 类，100

SymmetricAlgorithm 类，251

源代码兼容性，4

同步异常，269

特殊成员，117–142

SystemException 类，41

构造函数与，117–123

析构函数与，123–128

**T**

SQL DDL 命令，149

T 析构函数，257

SQL Server 2005

!T 终结函数，257

异步异常与，269

防篡改检测，公钥与，54

自修复能力与，274

模板，编译模型与，170

方括号（[ ]），特性与，67

文本文件，程序集与，50

Stack 类，100

TextReader 类，38

堆栈帧，15

TextWriter 类，38

StackOverflowException，271

this 指针，109，265

StartInfo 属性，105

ThreadAbortException，270

静态常量字段，86

throw exc，42

静态构造函数，87

throw 语句，41

静态字段，类型初始化器与，87



thunks，204

静态函数，109

双重 thunking，219，222

静态 initonly 字段，85

泛型，231

静态变量，初始化，296

托管到非托管，276

static_cast 运算符，127

优化与，225

stdafx.pch，159

性能与，223，307–317

__stdcall 调用约定，207

计时问题，终结与，260–266

Stream 类，37

.tlb 文件，31

基于流的 IO，37

工具

Stream 派生类，37

AL.EXE，58

StreamReader 类，38

CASPOL.EXE，154

StreamReader 字段，130

dumpbin.exe，146

StreamReader 实现，38

GACUtil.exe，57

[www.it-ebooks.info](http://www.it-ebooks.info/)

■索引

**329**

ILDASM，50

**U**

MSBUILD，32

取消装箱，22

性能监视器，160

下划线(_)

PEVerify.exe，152

事件处理程序与，106

反射器，50

私有成员命名约定与，

RegAsm.exe，160

RegSvr32.exe，160

UnhandledException 类，40

SN.EXE，54

卸载程序集，57

XSD.EXE，150

非托管代码

ToString 方法，12

调用托管函数与，205

Enum 结构，78

过渡到托管，6，143

Object 类，93

Uri 类，32

Type 类，60

using 声明，避免命名冲突

Toub, Stephen，273

与，35

跟踪句柄，16

#using 指令，32，74

auto_handle 辅助模板与，136

using 指令，命名冲突与，35

更快查找

delete 运算符与，126

隐式解引用变量与，129

**V**

托管数组，28

跟踪引用，82

value 前缀，73

t

转换

值类型，20–23，76

http://superinde

托管-非托管，203–232

开销，223

值，18

ValueType 类，77，88，178

普通事件，105–114

VerificationException，85

try...catch 构造，40

程序集版本号，53，54，56

try...finally 构造，42，271，273

版本重定向，57

x.apr

Type 类，60，63，68

版本控制

类型标识符，17，120

CLR 与，144

ess.com/

类型信息，31。*另请参阅*元数据

字段与，86

类型初始化，86

类型命名与，97

类型实例化，61

虚函数表（vtables），118

类型成员

虚函数，91，99，248

动态访问，64–66

延迟加载 CLR 与，290

消费元数据，59–69

双重 thunking 与，222

建议，250

本机-托管边界与，220

运行时信息，63

对象构造与，118–123

virtual 关键字，91

类型系统互操作性，173–201

可见性

C 结构与，177–180

命名约定与，82

类型定义与，188

类型，74

类型化集合类，100

类型成员，79–82

typeid 关键字，60

可见性修饰符，74

TypeInitializationException 类，87

Visual Studio

TypeLoadException，97

应用程序配置文件与，47

类型，消费元数据，59–69

程序集引用与，32

类型名称，34

集成到中的组件类，106

组件与，102

[www.it-ebooks.info](http://www.it-ebooks.info/)

**330**

■索引

void g()函数，90

包装

void __stdcall 函数，289

C++类，237–251

vtables（虚函数表），118

本机库，9

vtentry，206

本机资源，255

建议，250

**W**

Write 方法，BinaryWriter 类与，66

WriteLine 方法，36，77

警告 4793，169

WriteLine 静态辅助函数，45

弱名称，54，56

WriteLineIf 静态辅助函数，45

Web 请求，42

WebRequest 类，43

WebRequest 派生类，44

**X**

关键字中的空白，14

XmlSerializer，71

Win32 SEH 异常处理，162

XSD.EXE 工具，150

_WinMainCRTStartup 入口点，280

_wmainCRTStartup 入口点，280

**Z**

_wWinMainCRTStartup 入口点，280

/Zi 编译器开关，156，159

Windows Forms，115，251

/ZI 编译器开关，156

WPF（Windows Presentation Foundation），

/Zl 编译器开关，284，286

包装器类型，集成到包装器

库中，233

[www.it-ebooks.info](http://www.it-ebooks.info/)

