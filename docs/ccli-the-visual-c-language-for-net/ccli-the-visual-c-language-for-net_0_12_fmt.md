# 第 12 章 互操作性

**互操作性**，或通常所说的 *interop*，指的是使用或调用来自其他编程环境或语言的程序代码，例如，在托管语言中调用 COM 或本机 C++ 代码。互操作是一个复杂但美妙且极其必要的事情。

许多人认为 .NET 平台的 C++/CLI 语言将主要用于扩展现有的用本机 C++ 编写的代码库。虽然你没有理由不能选择 C++/CLI 作为你的 .NET 语言，但 C++/CLI 在 .NET 平台上为本机代码互操作提供的支持确实令人印象深刻。在许多情况下，你只需打开 `/clr` 编译器选项并重新编译你的本机代码，即可生成托管代码（或者至少是混合代码，主要是 MSIL，但混合了一些本机 x86 或 x64 指令）。这个特性最初随 C++ 托管扩展一起发布时被称为 IJW 或“它就能工作”。在大多数情况下，这是真的。它现在被称为*混合模式*。为了实现这种类型的互操作，人们付出了巨大的努力。此外，即使你正在编写一个使用本机 API（如 Win32）的全新应用程序，C++ 中的互操作支持也使得在 C++ 中调用这些 API 比在 C# 中更容易、更快。

## 互操作的多种形式

有几种你应该了解的互操作类型。*跨语言互操作*是你首先会遇到的，它指的是 C++/CLI 与 C#、Visual Basic 以及其他针对 CLR 的语言紧密协作的能力。由于公共平台、公共 IL 以及程序集和元数据格式，你可以像使用另一个 C++/CLI 程序集一样使用 C# 或 Visual Basic 程序集。你可以使用 `#using` 引用它，可以创建在这些程序集中声明的类型的实例，调用方法等等。你还可以更进一步，创建跨越语言边界的继承层次结构，例如实现 C++/CLI 接口的 C# 类，或者继承自用 Visual Basic 编写的类的 C++/CLI 类。一旦这些类型被编译为 MSIL，就几乎看不出它们最初是用哪种语言编写的。

除了跨语言互操作，你可能还需要与本机 C++ 代码进行互操作。你选择的互操作方式取决于你是否拥有源代码或仅有二进制文件、本机 API 是作为函数还是类公开、API 是否通过 COM 公开，以及你是否可以重新编译代码。

让我们首先考虑你没有源代码访问权限的情况，你只有一个本机 DLL 中的库函数，并希望从托管环境中调用它。CLR 提供了一种实现此目的的机制；它通常被称为*平台调用*，或 *P/Invoke*，暗示你正在调用一个特定于平台的二进制文件。基本上，P/Invoke 允许你为你的本机函数创建一个托管入口点。如果你想要调用的本机代码不是作为本机导出函数公开的，则不能使用 P/Invoke。P/Invoke 非常适合调用 Win32 API，并且它被广泛用于 CLI 语言中。使用 P/Invoke 有一些复杂性，因为你必须为传递给函数的任何本机结构体声明托管模拟，这有时很棘手。此外，由于在托管代码和本机代码之间来回切换，会有相当大的开销，你将会看到这一点。

除了 P/Invoke，CLR 还提供了对 COM 互操作的支持。你可以在托管代码中创建指向 COM 对象的代理对象实例。通常，这将涉及创建一个包装程序集，其中包含向你的托管代码公开 COM 接口的托管类型。

Visual Studio 包含多个可简化此过程的工具，例如 `tlbimp.exe`，它能从通常随 COM 库一起提供的类型库（TLB 文件）创建包装程序集。你也可以反向操作，将托管对象公开给 COM。此过程涉及使用 COM 属性对类型进行标注（例如，指定类型的 GUID），并使用 `tlbexp.exe` 生成一个类型库，该库可用于从 COM 中将托管对象实例化为 COM 对象。

所有前述的互操作方法都适用于所有 CLR 语言，但在 C++/CLI 中，如果你拥有 C++ 源代码并可以使用 `/clr` 选项重新编译，则可以选择另一种互操作类型。大多数 C++ 代码在编译时使用 `/clr` 编译器选项只需进行极少的更改（如果有的话）。如果这样做，你可以将原生 DLL 重新创建为程序集。类型仍然是原生的，但指令被编译为 IL。这段代码可以从 C++/CLI 代码（至少在混合模式下）中使用，方式与你通常使用原生 C++ 代码相同：包含头文件并链接到 DLL 的导入库。在纯模式和安全模式下，你无法链接原生目标文件并保持生成的文件为纯模式或安全模式。

如果你可以链接不同模式的目标文件，则生成的程序集会“降级”到最低公分母；例如，如果你链接纯模式和混合模式的目标文件，结果将是一个混合模式程序集。

在纯模式和混合模式下，你可以将原生类和类型以及托管类和类型放在同一个程序集中。如果你想将原生类和类型公开给其他 .NET 语言（如 C# 或 Visual Basic），这会很有用。一个典型的场景可能是：你获取原生类库的源代码，使用 `/clr` 选项重新编译它，并在同一个程序集中添加托管类，这些托管类包装了你想要导出到其他托管语言的原生类。这些托管包装器将被标记为 `public`，并对其他语言可见。然而，DLL 中的原生类对于使用该程序集的客户端来说是不可访问的。

为了支持这一切，有各种语言特性和 CLR 特性。跨语言互操作、P/Invoke 和 COM 互操作是 CLR 特性。我将简要讨论跨语言互操作、P/Invoke 和 COM 互操作。在同一程序集中同时使用原生类型和托管类型（例如，为了为原生类库创建托管包装器）是本章的重点。你将学习如何在托管类型中引用原生类型，以及如何在原生类型中引用托管类型。你将看到有助于处理互操作场景的指针类型，例如内部指针和钉住指针。你还将研究如何在原生类型和托管类型之间进行转换。这种类型的转换通常被称为*封送处理*。

互操作是一个引人入胜且复杂的主题。在一本入门书籍中全面讨论互操作的所有细微之处是不可能的，因此本章将重点介绍一些基本场景，让你了解可能实现的功能。关于 C++ 互操作，你可以写一整本书。如需更多信息，你可能想参考 Marcus Heege 所著的 *Expert Visual C++/CLI*（Apress 出版社，即将出版）。

## 与其他 .NET 语言互操作

在 C++/CLI 中使用另一种 .NET 语言创建的类型是直接的。事实上，你一直在这样做，因为 .NET Framework 的大部分都是用 C# 编写的。当与 C#、VB 或任何其他非 Microsoft 语言进行互操作时，你需要了解 C++/CLI 的哪些特性在其他语言中可用，哪些不可用。例如，C# 不支持全局函数。如果你定义了一个全局函数并将其设为 `public`，则无法从 C# 调用它。

你可以通过某个公共类的公共静态方法来调用此类函数。如果你想要一种能让你无所不能的托管语言，IL 就是答案——详见 Serge Lidin 所著的 *Expert .NET 2.0 IL Assembler*（Apress, 2006）。可以公平地说，IL 是 CLR 上比 C++/CLI 更低层的语言，就像汇编器在许多平台上比 C++ 更低层一样。

使用纯模式或安全模式对于跨语言互操作很有意义，因为从 VB 或 C# 引用 MSIL 程序集很容易。如果以混合模式编译，则需要创建一个托管包装器，以确保其他语言可以访问该代码，如清单 12-1 和 12-2 所示。

### 清单 12-1. *包装全局函数*

```cpp
// global_function.cpp

// 使用 cl /clr:safe /LD global_function.cpp 编译。

using namespace System;

namespace G

{

void FGlobal()

{

Console::WriteLine("全局 C++/CLI 函数。");

}

public ref class R

{

public:

static void FMember()

{

Console::WriteLine("C++/CLI 静态成员函数。"); FGlobal();

}

};

};
```

### 清单 12-2. *在 C# 中使用包装后的全局函数*

```csharp
// consume_cpp.cs

// 使用 csc /r:global_function.dll consume_cpp.cs 编译。

using G;

class C

{

public static void Main()

{

// FGlobal(); // 错误：C# 中无法使用全局函数。

R.FMember(); // 正确

}

};
```

清单 12-2 的输出如下：

```
C++/CLI 静态成员函数。

全局 C++/CLI 函数。
```

清单 12-3 展示了一个 C++/CLI 接口，该接口随后在清单 12-4 中由 VB 类实现。

### 清单 12-3. *在 C++ 中创建接口*

```cpp
// interface_example.cpp

// 使用 cl /clr:pure /LD interface_example.cpp 编译。

public interface class ITest

{

void F();

void G();

};
```

### 清单 12-4. *在 Visual Basic 中使用接口*

```vb
' implement_example.vb

' 使用 vbc /r:interface_example.dll implement_example.vb 编译。

Public Class VBClass

Implements ITest

Public Sub F Implements ITest.F
```

Console.WriteLine("VB 中的 F")

End Sub

**321**

Public Sub G Implements ITest.G

Console.WriteLine("VB 中的 G")

End Sub

Public Shared Sub Main

Dim Test As ITest = New VBClass

With Test

.F()

.G()

End With

End Sub 'Main

End Class 'VBClass

以下是清单 12-4 的输出：

VB 中的 F

VB 中的 G

为了最大限度地减少跨语言互操作的问题，创建了公共语言规范 (CLS)，它规定了 .NET 语言中可在语言边界间使用的公共构造。如果你谨慎地在公共类型的公开可见部分仅使用符合 CLS 的功能，则可以确保你的代码可被 C#、VB 以及任何其他识别符合 CLS 类型的 CLR 语言访问。你可以在公共类型的方法内部或私有类型中安全地使用不符合规范的功能，但公共类型的公共签名必须符合 CLS，该类型才能被视为符合 CLS。

有许多 C++/CLI 功能不符合 CLS。表 12-1 列出了不符合 CLS 的 C++/CLI 功能，并建议了符合规范的替代方案。

**表 12-1.** *C++/CLI 中不符合 CLS 的主要功能及其一些可能的替代方案*

| 功能 | 可能的符合 CLS 的替代方案 |
|---|---|
| 装箱值类型 | 使用 `System::Object`、`System::ValueType` 或 `System::Enum`。 |
| 全局函数 | 改用静态方法。 |
| 本机代码 | 创建符合 CLS 的包装器。 |
| 模板 | 使用泛型或创建泛型接口。 |
| 指针类型 | 使用 `IntPtr`。 |
| 不从 `System::Exception` 继承的异常 | 仅使用从 `System::Exception` 继承的异常。 |
| 具有静态成员的接口 | 仅使用非静态方法、属性和事件。 |
| 具有不同修饰符的访问器的属性（例如，一个虚拟访问器和一个非虚拟访问器） | 仅使用其访问器具有一致修饰符的属性。 |

**322**

**表 12-1.** *C++/CLI 中不符合 CLS 的主要功能及其一些可能的替代方案（续）*

| 功能 | 符合 CLS 的替代方案 |
|---|---|
| 重写虚方法时更改可访问性 | 仅使用不会导致此问题的类型。 |
| 运算符重载 | 提供功能相似的方法，例如，用 `int Add(int a)` 替代 `int operator+(int)`。 |
| 传统的可变参数，例如 `printf("%d%s", ...)` | 使用新的参数数组语法：例如 `f(String^ s, ... array<R^>^ params)`。 |

**使用平台调用调用本机库**

请记住，我在第 3 章中提到过，C++/CLI 支持几种编译模式：混合模式（`/clr` 选项）、纯模式（`/clr:pure`）和安全模式（`/clr:safe`）。（还有 `/clr:oldSyntax`，它启用了 Visual Studio .NET 2002 和 2003 中使用的托管 C++ 扩展语法。）在前面的章节中，除了少数明确说明的情况外，大多数代码在混合、纯或安全模式下都能正常编译。在处理互操作时，编译模式的选择很重要，因为本机代码可能是不安全的。当需要在安全模式下调用本机 DLL 中的函数时，会使用 P/Invoke。尽管本机代码无法被验证为安全，但它是从托管代码调用本机代码最安全的方式。P/Invoke 在 C# 中被广泛使用，但在 C++/CLI 中还有其他替代方法，这些方法在纯模式和混合模式下也经常被使用。其他方法将在本章后面介绍。如果你使用的是安全模式，那么 P/Invoke 是调用本机函数的唯一选择。

P/Invoke 的基本思想是，你创建一个新的函数声明，并使用属性将其与现有的本机函数关联起来，同时指定导出该函数的 DLL 名称。这是比较直接的部分。复杂性在于将用作函数参数的类型。这些类型必须在 C++/CLI 代码中创建，并且必须与该函数期望的本机类型完全相同。

假设你想调用 `MessageBox` 函数。Windows SDK 文档告诉我们，`MessageBox` 位于 `user32.dll` 中，其头文件是 `WinUser.h`。查找其声明，我们会发现它如清单 12-5 所示。

**清单 12-5.** *MessageBox 声明*

```
int MessageBox(
    HWND hWnd,      // 所有者窗口的句柄
    LPCTSTR lpText, // 消息框中的文本
    LPCTSTR lpCaption, // 消息框标题
    UINT uType      // 消息框类型
);
```

可以使用 `DllImport` 属性将此函数调用公开，以便在托管代码中使用。清单 12-6 展示了如何在 C++/CLI 代码中声明和使用 Win32 `MessageBox` 函数。

**323**

**清单 12-6.** *在 C++/CLI 中调用 Win32 函数*

```
// pinvoke.cpp
using namespace System;
using namespace System::Runtime::InteropServices;

// 注意使用本机类型的托管等效项。
[DllImport("user32.dll", CharSet=CharSet::Auto)]
int MessageBox(IntPtr, String^ text, String^ caption,
                unsigned int type);

int main()
{
    MessageBox(IntPtr::Zero, "Hello, World!", "Win32 Message Box", 0);
}
```

你可以轻松验证此代码在混合模式（使用 `/clr` 选项）、纯模式（使用 `/clr:pure` 选项）和安全模式（使用 `/clr:safe` 选项）下都能正常工作。

`DllImport` 属性将 DLL 名称作为参数，同时还有一个参数指定如何处理字符串参数。如你所知，在本机代码中，字符串可以是 ANSI 或 MBCS（类型 `char`）或 Unicode（类型 `wchar_t`）。托管字符串类型始终是 Unicode，但许多 API 接受 ANSI 字符串。`CharSet` 参数允许你告诉系统将托管字符串转换为所需的本机字符串类型。此外，它实际上控制着调用 Win32 函数的 Unicode 版本还是 ANSI 版本。`CharSet` 参数有三个可能的值：`CharSet::Ansi`、`CharSet::Auto` 和 `CharSet::Unicode`。

`CharSet::Auto` 让系统自行选择正确的封送处理方式。你可能知道，实际上并没有名为 `MessageBox` 的函数。在 `WinUser.h` 中，你可以看到 `MessageBox` 是一个宏，它解析为其中一个实际函数名称：ANSI 版本的 `MessageBoxA` 和 Unicode 版本的 `MessageBoxW`。如果你指定 `CharSet::Unicode`，实际调用的函数将是 `MessageBoxW`。如果你指定 `CharSet::Ansi`，则将是 `MessageBoxA`。此机制与是否定义了 UNICODE 无关。这是 P/Invoke 为与 Win32 API 配合使用而进行微调的方式之一，尽管它也可以用于任何本机 DLL。如果你将 P/Invoke 用于自己的 DLL，并且希望禁用 CharSet 自动映射到函数名称的 ANSI 或 Unicode 版本，则可以将布尔属性 `ExactSpelling` 设置为 `true`，如下所示：

```
[DllImport ("mydll.dll", CharSet = CharSet::Ansi, ExactSpelling = true)]
```

关于清单 12-6，你可能还想知道另一件事：为 `HWND` 参数使用 `IntPtr`，以及使用 `IntPtr::Zero` 作为参数。`IntPtr` 在互操作编程中是一个有用的结构体，因为它可以用于本机代码中的指针类型，但在托管代码中它看起来不像指针。与本机指针不同，它符合 CLS，因此可以在其他语言中使用。`IntPtr` 的大小取决于平台的指针大小，因此它可以表示 32 位指针或 64 位指针。它可以轻松转换为 32 位或 64 位整数，或转换为无类型指针（`void *`）。`IntPtr` 类型可用于保存本机 OS 句柄（例如 HWND）的值以及从其他 P/Invoke 调用获得的指针。

如果你要导入的函数与你正在使用的函数存在名称冲突，则可以在 `DllImport` 上使用 `EntryPoint` 属性来指定所需的本机函数，然后将该函数命名为其他不会冲突的名称，如清单 12-7 所示。

**324**

**清单 12-7.** *使用 DllImport 的 EntryPoint 属性*

```
// pinvoke_rename_entry_point.cpp
#using "System.Windows.Forms.dll"
using namespace System;
using namespace System::Runtime::InteropServices;
using namespace System::Windows::Forms;

[DllImport("user32.dll", CharSet=CharSet::Auto, EntryPoint="MessageBox")]
```

```markdown
int `NativeMessageBox`(`IntPtr`, `String^` text, `String^` caption, `unsigned int` type);

int `main`

{

`NativeMessageBox`(`IntPtr::Zero`, "Hello, World!", "Win32 Message Box", 0); `MessageBox::Show`("Hello, Universe!", "Managed Message Box");

}

一般来说，使用 `P/Invoke` 时，你应该确保了解目标函数的调用约定。只要调用的是 `Win32` 函数，就无需担心所使用的调用约定，因为所有 `Win32` 函数都使用 `__stdcall` 调用约定（`Windows` 头文件中的 `WINAPI` 即为此值），这也是 `DllImport` 的默认值。但是，如果你使用的是使用 `Visual C++` 编译的自己的本机 `DLL`，其默认调用约定是 `__cdecl`，则可能需要设置 `DllImport` 属性的 `CallingConvention` 属性。例如，如果你通过 `P/Invoke` 调用任何 `CRT` 函数，则需要将 `CallingConvention` 设置为 `CallingConvention::Cdecl`。例如，.NET Framework API 中不提供贝塞尔函数，因此你可以通过以下声明从 `CRT` 中公开它们：

`[DllImport("msvcr80.dll", CallingConvention=CallingConvention.Cdecl)]`

`extern double _jn(int n, double x);` // 第一类贝塞尔函数 此代码仅在安全模式下有用，因为在纯模式下，你可以使用托管 `CRT` 直接调用 `CRT` 函数。

`CallingConvention` 属性可用于调用从 `DLL` 导出的类上的方法。让我们在清单 `12-8` 和 `12-9` 中探讨这种可能性。

**清单 12-8.** `将本机类编译为 DLL`

```
// nativeclasslib.cpp
// 使用 cl /LD nativeclasslib.cpp 编译。
#include <stdio.h>

class __declspec(dllexport) NativeClass
{
private:
    int m_member;
public:
    NativeClass() : m_member(1) { }
    int F( int i )
    {
        // __FUNCSIG__ 是一个编译器定义的宏，其值为当前函数签名。
        printf("%s\n", __FUNCSIG__);
        return m_member + i;
    }
    static NativeClass* CreateObject()
    {
        printf("%s\n", __FUNCSIG__);
        return new NativeClass();
    }
    static void DeleteObject(NativeClass* p)
    {
        printf("%s\n", __FUNCSIG__);
        delete p;
    }
};
// 如果你不想使用混淆后的名称，可以使用以下导出：
extern "C" __declspec(dllexport) NativeClass* CreateObject()
{
    return NativeClass::CreateObject();
}
extern "C" __declspec(dllexport) void DeleteObject(NativeClass* p)
{
    NativeClass::DeleteObject(p);
}
/* 混淆后的名称是通过运行以下命令获得的：
   link /DUMP /EXPORTS nativeclasslib.dll
   该命令输出：
   ordinal hint RVA name
   1    0 00001000 ??0NativeClass@@QAE@XZ
   2    1 000010D0 ??4NativeClass@@QAEAAV0@ABV0@@Z
   3    2 00001050 ?CreateObject@NativeClass@@SAPAV1@XZ
   4    3 000010A0 ?DeleteObject@NativeClass@@SAXPAV1@@Z
   5    4 00001020 ?F@NativeClass@@QAEHH@Z
   6    5 000010F0 CreateObject
   7    6 00001100 DeleteObject
*/
```

**清单 12-9.** `使用 CallingConvention 属性`

```
// pinvoke_thiscall.cpp
// 使用 cl /clr:safe pinvoke_thiscall.cpp 编译。
using namespace System;
using namespace System::Text;
using namespace System::Runtime::InteropServices;
namespace NativeLib
{
    [ DllImport( "nativeclasslib.dll",
                 EntryPoint="?F@NativeClass@@QAEHH@Z",
                 CallingConvention=CallingConvention::ThisCall )]
    extern int F( IntPtr ths, int i );
    // static NativeClass* NativeClass::CreateObject();
    [ DllImport( "nativeclasslib.dll", EntryPoint=
                 "?CreateObject@NativeClass@@SAPAV1@XZ" )]
    extern IntPtr CreateObject();
    // static void NativeClass::DeleteClass( NativeClass* p )
    [ DllImport( "nativeclasslib.dll", EntryPoint=
                 "?DeleteObject@NativeClass@@SAXPAV1@@Z" )]
    extern void DeleteObject( IntPtr p );
}
int main()
{
    IntPtr ptr = NativeLib::CreateObject();
    int result = NativeLib::F( ptr, 50 );
    Console::WriteLine( "返回值: {0} ", result );
    NativeLib::DeleteObject( ptr );
}
```

清单 `12-9` 的输出如下所示：

```
class NativeClass *__cdecl NativeClass::CreateObject(void)
int __thiscall NativeClass::F(int)
返回值: 51
void __cdecl NativeClass::DeleteObject(class NativeClass *)
```

如你所见，为了在类函数（无论是静态还是非静态）上使用 `P/Invoke`，你需要使用混淆后的名称。正如代码注释中所解释的，我们可以通过运行 `dumpbin.exe` 或 `link.exe /DUMP /EXPORTS` 来获取这些名称。静态函数不需要特殊的调用约定，因为它们使用 `__cdecl` 调用约定。成员函数 `F` 需要 `__thiscall` 调用约定，因为任何成员函数的隐式参数都是指向该对象的指针。

`P/Invoke` 函数的声明为原生函数创建了一个托管名称，以及一小段用于调用原生函数的代码。这段代码被称为原生函数的 `托管入口点`，它涉及托管代码和原生代码之间的所谓 `上下文切换`。这也被称为 `托管到原生转换` 或反之亦然。上下文切换会给函数调用增加开销。在上下文切换期间，参数会在原生类型和托管类型之间进行封送处理。当上下文切换回托管代码时，同样会产生开销。可以说，在执行跨越托管代码和原生代码的边界时，执行过程会被滞留一段时间。

**数据封送处理**

在上下文切换期间，大部分工作是在原生类型和托管类型之间进行参数的封送处理。对于基本类型的封送处理是直接的，实际上在运行时不需要任何工作。字符、字符串和结构体类型的封送处理则不那么直接。表 `12-2` 显示了所使用的默认映射。因此，如果你调用的原生函数中使用的类型如表格前两列所示，那么 `P/Invoke` 签名中的类型应该是最后两列中的类型之一。

**表 12-2.** `在原生代码和托管代码之间封送类型时使用的默认映射`

| **Windows 类型** | **原生代码** | **C++/CLI** | **CLR** |
| :--- | :--- | :--- | :--- |
| `HANDLE`, `DWORD_PTR` | `void *` | `void *` | `IntPtr`, `UIntPtr` |
| `BYTE` | `unsigned char` | `unsigned char` | `Byte` |
| `SHORT` | `short` | `short` | `Int16` |
| `WORD` | `unsigned short` | `unsigned short` | `UInt16` |
| `INT` | `int` | `int` | `Int32` |
| `UINT` | `unsigned int` | `unsigned int` | `UInt32` |
| `LONG` | `long` | `long` | `Int32` |
| `BOOL` | `long` | `bool` | `Boolean` |
| `DWORD` | `unsigned long` | `unsigned long` | `UInt32` |
| `ULONG` | `unsigned long` | `unsigned long` | `UInt32` |
| `CHAR` | `char` | `char` | `Char` |
| `LPCSTR` | `char *` | `String ^ [in]`, `String ^ [in]`, `StringBuilder ^ [in, out]` | `StringBuilder ^ [in, out]` |
| `LPCSTR` | `const char *` | `String ^` | `String` |
| `LPWSTR` | `wchar_t *` | `String ^ [in]`, `String ^ [in]`, `StringBuilder ^ [in, out]` | `StringBuilder ^ [in, out]` |
| `LPCWSTR` | `const wchar_t *` | `String ^` | `String` |
| `FLOAT` | `float` | `float` | `Single` |
| `DOUBLE` | `double` | `double` | `Double` |

你可以通过使用 `MarshalAs` 属性来更改默认的封送处理。对于更复杂类型的封送处理则不那么简单。`System::Runtime::InteropServices` 命名空间中的 `Marshal` 类提供了许多有用的互操作方法。本书只会介绍其中最有用的几个。`Visual C++` 的未来版本可能会包含一个封送处理模板库，这将使封送处理变得更加方便。完整的讨论超出了本书的范围。

如果你改用后面描述的其他互操作方法，你可以包含定义了参数列表中所有类型的相关头文件，这不仅避免了在托管代码中重新创建它们的麻烦，而且在许多情况下还可以避免与原生代码之间的上下文切换。尽管如此，如果你确实需要使用 `P/Invoke`，你应该利用互联网上的 `P/Invoke` 编程资源，例如 `www.pinvoke.net`，该网站包含了许多 `Win32` 调用的现成代码。

**与 COM 的互操作**

`COM` 互操作可以通过两种方式实现（如果算上使用 `/clr` 选项重新编译 `COM` 对象，则是三种）。你可以从托管代码访问 `COM` 对象，或者将你的托管对象公开为 `COM` 对象。

从托管代码使用 `COM` 对象涉及创建一个包装程序集，该程序集通过一组托管的包装类和接口来公开 `COM` 对象。可以使用 `tlbimp.exe` 从类型库或 `COM DLL` 或可执行文件自动创建包装程序集。使用 `tlbimp.exe` 会创建一组具有默认托管和原生类型封送处理的包装类。如果你需要更自定义的封送处理，你也可以手动创建这些包装。

可以使用 `#using` 引用包装程序集，然后你就可以调用 `COM` 对象（假设它们已正确注册）。如果你在托管代码中使用 `#import`（从 `DLL` 或类型库导入 `COM` 类型的常用方法），这将导致生成的代码无法使用 `/clr:pure` 或 `/clr:safe` 编译。

`COM` 互操作是 `CLR` 的一个特性，并非 `C++/CLI` 语言特有的特性，因此这里不做深入介绍。市面上有一些关于 `COM` 互操作的优秀书籍，例如 `Andrew Troelsen` 所著的 `COM and .NET Interoperability`（`Apress`，2002 年）和 `Adam Nathan` 所著的 `.NET and COM: The Complete Interoperability Guide`（`Sams`，2002 年）。

**不使用 P/Invoke 的原生库**

在 `C++/CLI` 代码中，无需使用 `P/Invoke` 即可使用本机库。它们可以作为本机目标文件链接进来。如果有源代码，通常无需修改即可将其重新编译为托管代码。如果只有二进制文件和头文件，则可以包含头文件，并与本机目标文件、静态库或 `DLL` 的导入库进行链接。`Visual Studio 2005` 链接器还能将本机和托管文件链接到单个程序集中。

在安全模式下无法使用这些技术；在安全模式下，`P/Invoke` 是唯一途径。你可以在纯模式和混合模式下使用本机库。

`C` 运行时 (`CRT`) 库和标准 `C++` 库可作为纯 `MSIL` 使用。`DLL` 名称略有不同：`msvcm80.dll` 而非 `msvcr80.dll`。其中的 `m` 表示托管代码。如果你使用 `/clr` 或 `/clr:pure` 选项编译使用 `CRT` 的代码，将会链接相应的纯 `MSIL CRT`，而非本机 `CRT`。在进行互操作时，你应该了解并关注你是在调用本机函数，还是调用已重新编译为 `MSIL` 的本机代码（例如纯模式 `CRT` 中的函数），因为尽可能避免从托管代码 (`MSIL`) 到本机代码的上下文切换会快得多。通常，从托管代码调用其他托管代码更快，而从本机代码调用其他本机代码更快。我提到过上下文切换有多慢吗？由于上下文切换速度慢，如果你需要频繁从托管代码中使用本机代码，通常最好将其重新编译为托管代码，就像我们提供托管 `CRT` 那样。

考虑一些使用 `Win32 API` 的简单代码，如清单 `12-10` 所示。

**清单 12-10.** `使用 Win32 API`

```
// message_box.cpp
#include <windows.h>
int main()
{
    MessageBox( 0, "Hello, World!", "Win32 Message Box", 0);
}
```

`MessageBox` 函数代码位于 `user32.dll` 中，并且是该 `DLL` 的导出函数。要生成本机可执行文件，我们需要链接到导入库 `user32.lib`。

```
cl message_box.cpp user32.lib
```

然而，我们也可以这样做：

```
cl /clr message_box.cpp user32.lib
cl /clr:pure message_box.cpp user32.lib
```

唯一的变化是启用了 `/clr` 或 `/clr:pure` 选项进行编译。这是一个很大的区别，因为它意味着目标文件包含的是托管代码，而非本机代码。链接器能够毫无问题地将托管代码与本机导入库链接起来。这对你意味着，只需包含头文件并像往常一样调用函数，就可以从托管代码调用本机 `DLL` 中的函数。这在混合模式和纯模式下同样有效。在 `Visual Studio IDE` 中，你需要在项目属性中做一些更改，以便使用 `CLR` 选项重新编译使用 `Win32` 的代码。你已经知道（因为我们在第 3 章讨论过）公共语言运行时属性。

可能不明显的是，要引用像 `user32.lib` 这样的库，你可能需要更改链接器的“附加依赖项”属性。如果你创建了一个 `CLR` 项目，它会被设置为 `$(NOINHERIT)`。你需要删除该设置，以允许 `CLR` 项目与 `Win32 DLL` 链接。

这种方法的缺点是在本机代码和托管代码之间进行上下文切换。虽然从托管代码调用 `MessageBox` 方法可能很容易，但在每个转换点——即每次从托管代码调用本机函数时——都会发生上下文切换。只要你能接受这种性能损失，这种互操作方法就是有用的。当你无法访问本机函数的源代码时，这也是推荐的方法。如果你确实拥有本机 `DLL` 的源代码，将其重新编译为托管代码可能更好，并且有助于避免托管代码与本机代码之间昂贵的上下文切换。

顺便提一下，如果你尝试使用 `/clr:safe`，祝你好运，因为 `C++/CLI` 编译器在安全模式下尝试解释 `Windows` 头文件时，会产生数千行编译器错误。

以下是输出的一小段摘录：
```


```
C:\Program Files\Microsoft Visual Studio 8\VC\PlatformSDK\include\imm.h(151) : error C4959: cannot define unmanaged struct 'tagIMECHARPOSITION' in /clr:safe because accessing its members yields unverifiable code

C:\Program Files\Microsoft Visual Studio 8\VC\PlatformSDK\include\imm.h(157) : error C4956: 'tagIMECHARPOSITION *' : this type is not verifiable
C:\Program Files\Microsoft Visual Studio 8\VC\PlatformSDK\include\imm.h(157) : error C4956: 'tagIMECHARPOSITION *' : this type is not verifiable
C:\Program Files\Microsoft Visual Studio 8\VC\PlatformSDK\include\imm.h(157) : error C4956: 'tagIMECHARPOSITION *' : this type is not verifiable
C:\Program Files\Microsoft Visual Studio 8\VC\PlatformSDK\include\imm.h(159) : error C4956: 'BOOL (__stdcall *)(HIMC,LPARAM)' : this type is not verifiable
C:\Program Files\Microsoft Visual Studio 8\VC\PlatformSDK\include\imm.h(315) : error C4956: 'int (__stdcall *)(LPCSTR,DWORD,LPCSTR,LPVOID)' : this type is not verifiable

C:\Program Files\Microsoft Visual Studio 8\VC\PlatformSDK\include\imm.h(316) : error C4956: 'int (__stdcall *)(LPCWSTR,DWORD,LPCWSTR,LPVOID)' : this type is not verifiable
```

由于在安全模式下不允许使用指针和非托管结构体，因此无法使用 Windows 头文件。

但我们还没有进行任何真正的互操作，我们只是完成了第一步。在任何互操作场景中，都会涉及托管类型，所以让我们用一些托管代码来扩展对 `MessageBox` 的简单调用。清单 12-11 展示了一个编写托管类并在其实现中调用某些 Win32 函数的案例。

**331**

**清单 12-11.** *在托管类中使用 Win32 函数*

```cpp
// interop_messagebox.cpp

#include <windows.h>

#include <vcclr.h> // for PtrToStringChars

using namespace System;

public ref class MessageBoxClass

{

public:

property String^ Message;

property String^ Caption;

int DisplayBox()

{

// 使用钉住指针在数据被本机代码使用时将其锁定。

pin_ptr<const wchar_t> message = PtrToStringChars(Message);
pin_ptr<const wchar_t> caption = PtrToStringChars(Caption);
return MessageBoxW( 0, message, caption, MB_OK);

}

};

int main()

{

MessageBoxClass m;

m.Message = "Managed string used in native function";
m.Caption = "Managed Code using Win32 Message Box";
m.DisplayBox();

}
```

在清单 12-11 中，我们使用了 `MessageBox` 函数的 Unicode 形式 `MessageBoxW`，因为我们是从 Unicode 字符串开始的。当我们把托管 `String` 类型封送到本机 `LPCWSTR` 参数时，开始看到一些更复杂的操作。`LPCWSTR` 是 `const wchar_t*` 的 typedef。`PtrToStringChars` 函数是 `vcclr.h` 中提供的一个便利函数，它返回一个指向底层字符数组的指针。数据是 `Char` 类型，与 `wchar_t` 相同。

由于该数组位于托管堆上的一个对象中，你需要使用钉住指针 (`pin_ptr`) 来确保在这些操作期间数据不会被垃圾回收器移动。我们将在本章后面更详细地讨论钉住指针，但现在，只需说明钉住指针的工作方式是：只要钉住指针存在，它们所指向的任何内容都会被标记为在内存中固定。如果钉住指针指向一个对象的内部，则该包含对象会被钉住。一旦钉住指针超出作用域，该对象就可以再次移动。钉住指针定义了到其底层指针类型的转换，因此在传递给 `MessageBoxW` 时不需要强制转换。你必须小心地为传递给本机代码的任何指针使用钉住指针。当你需要对托管堆上的数据使用指针算术运算，正如你在第 5 章中看到的，当时我们研究了如何使用指针算术来遍历托管数组的元素。

对 `MessageBoxW` 的调用是向本机代码的转换，就像使用 P/Invoke 调用 `MessageBox` 的情况一样。只要本机函数调用不频繁，并且主要操作都在托管代码中，这种互操作形式就是合理的。如果你只有二进制文件，那么别无选择。在下一节中，你将看到，如果你能访问本机库的源代码并可以重新编译它，就可以避免本机代码与托管代码之间的上下文切换。

**将本机库重新编译为托管代码**

至此，你已经了解了如何从托管代码以两种方式调用本机函数——使用 P/Invoke，以及链接相应的二进制文件并包含相应的头文件。

你已经初步了解了所使用的转换以及调用本机代码时的一些注意事项，例如固定可移动数据。

现在，让我们看看另一种替代方案，即将本机代码重新编译为托管代码。如果你拥有本机库的源代码，并计划从托管代码中大量调用本机代码，这可能是一个有吸引力的选择。对于主要从托管代码（甚至可能从其他语言，如 C# 或 VB）使用的频繁调用的库来说，这是首选方案。这是一个有吸引力的选择，因为你可以避免托管代码与本机代码之间的上下文切换。将本机代码编译为托管代码并不意味着它会运行得更慢。请记住，所有托管代码在由 CLR 执行之前，都会在运行时按需编译为本机代码。这正是 JIT（即时）编译器所做的，也是托管代码与本机代码执行性能相当的原因之一。当然，始终存在 JIT 编译本身以及运行时服务（如垃圾回收）的开销。

考虑一个本机类库，如清单 12-12 所示。它使用了 Windows 头文件和 CRT。

**清单 12-12.** *创建一个本机消息框类*

```cpp
// native_message_box_class.h

#include <wchar.h>

#include <windows.h>

enum MessageBoxType

{

OK, OKCANCEL, ABORTRETRYIGNORE,

YESNOCANCEL, YESNO,

RETRYCANCEL, CANCELTRYCONTINUE,

ICONHAND = 0x10,

ICONQUESTION = 0x20,

ICONEXCLAMATION = 0x30,

ICONASTERISK = 0x40,

TYPEMASK = 0xF,

ICONMASK = 0xF0

};

class MessageBoxClass

{

wchar_t* m_message;

wchar_t* m_caption;

MessageBoxType m_type;

static const size_t sz = 1024;

public:

MessageBoxClass(const wchar_t* message, const wchar_t* caption, MessageBoxType type)

: m_type(type)

{

m_message = new wchar_t[sz];

m_caption = new wchar_t[sz];

wcscpy_s(m_message, sz, message); // 使用“安全”CRT

wcscpy_s(m_caption, sz, caption);

}

void SetMessage(const wchar_t* message)

{

if (message != NULL)

{

wcscpy_s(m_message, sz, message);

}

}

const wchar_t* GetMessage() const { return m_message; }
```



```cpp
void SetCaption(const wchar_t* caption)

{

    if (caption != NULL)

    {

        wcscpy_s(m_caption, sz, caption);

    }

}

const wchar_t* GetCaption() const { return m_caption; }

MessageBoxType GetType() const { return m_type; }

void SetType(MessageBoxType type){ m_type = type; }

int Display()

{

    return MessageBoxW(0, m_message, m_caption, m_type);

}

334

~MessageBoxClass()

{

    delete m_message;

    delete m_caption;

}

};
```

清单 12-13 显示了包含 `main` 方法的相应源文件。

**清单 12-13.** 使用你的消息框类

```cpp
// native_message_box.cpp

#include "native_message_box_class.h"

int main()

{

    MessageBoxClass* messageBox = new MessageBoxClass(

    L"Do you like this example?", L"Native message box", static_cast<MessageBoxType>(YESNOCANCEL | ICONASTERISK)); int result = messageBox->Display();

    wchar_t wstr[1024];

    swprintf_s( wstr, L"The dialog result was %d", result); messageBox->SetMessage(wstr);

    messageBox->SetType(OK);

    messageBox->Display();

}
```

尝试使用 `/clr` 选项重新编译清单 12-13 中的代码。编译会顺利通过。在这种情况下，你也可以使用 `/clr:pure` 选项。如你之前所见，Windows 头文件和 CRT 在纯模式下均受支持。无论你是否使用 `/clr` 进行编译，链接命令行都是相同的，生成的可执行文件看起来也很相似，但实际上它们截然不同。

重新编译后，如果你希望将原生库暴露给其他托管程序集，则需要编写一个包装层。该包装层将与重新编译的原生代码编译到同一个程序集中。清单 12-14 展示了消息框示例的包装层。在这里，我们使用了多种技术来优化性能。我们使用 `PtrToStringChars` 来获取指向 `String` 类中字符数据的直接指针。当然，这是一个钉住指针，因为它将被传递给原生代码。其他方法，例如使用 `ToCharArray` 然后处理数组以获得适合作为 `const wchar_t *` 传递的内容，会涉及字符串字符的复制。

335

**清单 12-14.** 包装你的消息框类

```cpp
// message_box_wrapper.cpp

#include "native_message_box_class.h"

#include <vcclr.h>

using namespace System;

enum class MessageBoxTypeEnum

{

    OK, OKCANCEL, ABORTRETRYIGNORE,

    YESNOCANCEL, YESNO,

    RETRYCANCEL, CANCELTRYCONTINUE,

    ICONHAND = 0x10,

    ICONQUESTION = 0x20,

    ICONEXCLAMATION = 0x30,

    ICONASTERISK = 0x40,

    TYPEMASK = 0xF,

    ICONMASK = 0xF0

};

wchar_t* MarshalString(String^ s, size_t sizeInCharacters)

{

    pin_ptr<const wchar_t> pinnedChars = PtrToStringChars(s); wchar_t* wcs = new wchar_t[sizeInCharacters];

    wcscpy_s(wcs, sizeInCharacters, pinnedChars);

    return wcs;

}

public ref class MessageBoxWrapper

{

    MessageBoxClass* nativeMessageBox;

    literal unsigned int maxSize = 1024;

public:

    MessageBoxWrapper(String^ message, String^ caption, MessageBoxTypeEnum type)

    {

        pin_ptr<const wchar_t> pinnedMessage = PtrToStringChars(message); pin_ptr<const wchar_t> pinnedCaption = PtrToStringChars(caption); nativeMessageBox = new MessageBoxClass(

        pinnedMessage, pinnedCaption,

        static_cast<MessageBoxType>(type));

    }

    336

    property String^ Caption

    {

        String^ get()

        {

            return gcnew String(nativeMessageBox->GetCaption());

        }

        void set(String^ s)

        {

            nativeMessageBox->SetCaption( MarshalString(s, maxSize) );

        }

    }

    property String^ Message

    {

        String^ get()

        {

            return gcnew String(nativeMessageBox->GetCaption());

        }

        void set(String^ s)

        {

            nativeMessageBox->SetMessage( MarshalString(s, maxSize) );

        }

    }

    property MessageBoxTypeEnum Type

    {

        MessageBoxTypeEnum get()

        {

            return static_cast<MessageBoxTypeEnum>(nativeMessageBox->GetType());

        }

        void set(MessageBoxTypeEnum t)

        {

            nativeMessageBox->SetType( static_cast<MessageBoxType>( t ));

        }

    }

    int Display()

    {

        if (nativeMessageBox != NULL)

            return nativeMessageBox->Display();

        else return -1;

    }

    ~MessageBoxWrapper()

    {

        this->!MessageBoxWrapper();

    }

    337

    !MessageBoxWrapper()

    {

        delete nativeMessageBox;

    }

};

int main()

{

    MessageBoxWrapper^ wrapper = gcnew MessageBoxWrapper(

    "Do you like this message box?",

    "Managed wrapper message box.",

    MessageBoxTypeEnum::YESNO);

    Console::WriteLine("Message is: {0}", wrapper->Message); int result = wrapper->Display();

    Console::WriteLine("Result was {0}", result);

}
```

下一步（参见清单 12-15）是从另一个程序集，甚至是从另一种 .NET 语言（如 C#）中使用该包装器，从而有效地将原生类库暴露给 C#。跨语言工作最好在 IDE 中进行，因为开发环境会为你处理许多复杂的事情，例如使用 `mt.exe` 将原生清单嵌入到你的 C++ 代码中，这是 Visual C++ 2005 中必需的步骤。（有关 Visual C++ 原生清单的信息，请参阅产品文档。）请务必将 C++/CLI 代码编译为 DLL 而不是可执行文件，然后从 C# 项目添加一个指向该 C++/CLI 代码的项目引用。

**清单 12-15.** 从 C# 程序集使用包装器

```csharp
// Program.cs

using System;

using System.Collections.Generic;

using System.Text;

class Program

{

    static void Main(string[] args)

    {

        MessageBoxWrapper wrapper =

        new MessageBoxWrapper("我希望你喜欢这个消息框！",

        "C# 使用原生消息框", MessageBoxTypeEnum.OKCANCEL); wrapper.Display();

    }

}
```


一个成功的包装层很可能涉及大量原生类型与托管类型之间的转换。如何处理这些转换可能会产生数量惊人的代码，并对包装类系统的性能产生重大影响。在编写频繁在紧凑循环中调用原生代码的托管代码时，需要特别小心以最小化转换次数。请考虑清单 12-16 中的代码，该代码演示了原生到托管转换对性能的影响。它还演示了如何使用 `#pragma` 在同一文件中包含原生代码和托管代码。在这种情况下，`#pragma unmanaged` 之后和 `#pragma managed` 之前的所有内容都被解释为原生代码。此处不允许使用托管构造。通过在代码中移动这些 pragma，您可以观察到将代码的不同部分设为原生或托管所产生的效果。

### 清单 12-16. 使用 #pragma managed 和 #pragma unmanaged

```cpp
// context_switch.cpp

#include <stdio.h>
#include <time.h>
#include <stdlib.h>
#include <math.h>
#include <string.h>

#pragma unmanaged

int native_function(wchar_t* str1, wchar_t* str2 )
{
    int i = 0;
    while (*str1++ = *str2++) i++;
    return i;
}

#pragma managed

wchar_t* random_string(wchar_t* wcs, int n)
{
    for (int i = 0; i < n - 1; i++)
    {
        wcs[i] = (wchar_t) floor(((double) rand() / (double) RAND_MAX * 26)) + L'A';
    }
    return wcs;
}

// 尝试注释掉 random_string 上方的 pragma，并取消注释这一行：
// #pragma managed.

int main()
{
    wchar_t wcs1[100];
    wchar_t* wcs2 = new wchar_t[100];
    memset(wcs1, 0, 100 * sizeof(wchar_t));

    clock_t t = clock();
    const int num_iter = 100000;
    for (int i = 0; i < num_iter; i++)
    {
        random_string(wcs1, 100);
        native_function(wcs2, wcs1);
    }

    double time_elapsed = (clock()-t)/(double)CLOCKS_PER_SEC;
    printf("总耗时: %2.2f 秒\n", time_elapsed);
}
```

在我的系统上，当我执行清单 12-16 中的代码，其中 `native_function` 为原生代码，`random_string` 为托管代码时，执行时间为 1.3 秒。另一方面，如果按照建议移动注释，将 `native_function` 和 `random_string` 都设为原生代码，则可以避免每次循环的转换，执行时间降至 0.73 秒，这与使用 `/O2` 编译的完全原生代码（也是 0.73 秒）一样快（至少在小数点后两位）。

接下来，我们将讨论内部指针和钉住指针类型，我们在本文中多处使用了它们。这些构造在处理混合原生和托管类型时特别有用。

## 内部指针

有时，在性能关键的算法中，需要一个真正的指针对集合类型执行快速的指针算术运算。该指针必须指向托管堆上的托管类型。*内部指针*，`interior_ptr< *类型*>`，提供了此功能。它被称为内部指针，因为它指向托管对象*内部*的地址。内部指针像普通指针一样支持指针算术运算，但如果对象在内存中被移动，它会被垃圾回收器更新，就像句柄中的底层地址一样。内部指针不能用于指向不属于托管对象的任何内容。

要为内部指针赋值，请在托管对象上使用取地址运算符 (`&`)（参见清单 12-17）。

### 清单 12-17. 使用内部指针

```cpp
// interior_ptr.cpp

using namespace System;

ref struct S
{
    array<int>^ array1;
    S()
    {
        array1 = gcnew array<int>(10)
            { 0, 10, 20, 30, 40, 50, 60, 70, 80, 90 };
    }

    void f()
    {
        interior_ptr<int> p = &array1[0];
        for (int i = 0; i < 10; i++)
        {
            Console::WriteLine(*p++);
        }
    }
};
```

请注意，当你解引用一个内部指针时，你会得到该对象，就像普通指针一样。如果你获取内部指针的地址，你会得到一个本机指针，该指针指向内部指针所指定的地址。然而，这样做并非明智之举，因为本机指针不一定会继续指向该对象。一旦垃圾回收器在内存中移动该对象，对象的地址将不再与本机指针匹配。

## 钉住指针

正如你已经看到的，可以通过创建所谓的*钉住指针*并将其设置为指向对象的某个成员，来防止垃圾回收器在内存中移动对象。只要该钉住指针在作用域内并与对象绑定，任何其元素被钉住指针指向的对象都不会被垃圾回收器移动。该对象被称为*已钉住*。使用的语法是 `pin_ptr<*type*>`。

钉住指针不能用作返回值、参数或类型的成员。你也不能将其强制转换为钉住指针。它们只能用作栈上的自动变量。

这是因为钉住指针利用了一个运行时特性，该特性仅适用于基于栈的自动变量，这是由钉住机制的本质决定的。

当你需要使用一个以本机指针为参数的本机 API 调用时，钉住指针是必需的。你需要创建一个钉住指针，以在该本机函数调用期间将该对象标记为在内存中固定。你在本章其他地方已经看到过钉住指针的这种用法。内部指针不适用于此目的，因为它们（像句柄一样）在包含对象被移动时可能会被更新。

由于钉住指针在指向对象的某一部分时会钉住整个托管对象，你可以利用这一点来编写一些高效的算法。例如，你可以通过钉住托管数组的其中一个元素来钉住整个数组。然后，你可以使用本机指针处理该数组，而无需担心托管数组可能在内存中被移动。你不应过度使用钉住指针，因为在托管堆上钉住对象会降低垃圾回收器的效率。因此，要注意钉住指针的作用域。你要确保它在不再需要后尽快离开作用域，或者将其赋值为 `nullptr`，后者具有相同的效果。

在给钉住指针赋值时必须特别小心，以确保生成的指针不会在声明钉住指针的有限作用域之外持续存在。因此，不要将钉住指针作为返回值返回，也不要将已赋值给钉住指针的指针作为返回值返回。如果你这样做，你将得到一个指向托管堆中某处的指针，但该指针不一定指向任何对象（一旦垃圾回收器移动了原始钉住对象）。这种编程错误被称为*GC 漏洞*。清单 12-18 展示了一个 GC 漏洞的示例。

### 清单 12-18. 演示 GC 漏洞

```cpp
// gc_hole.cpp

using namespace System;

ref struct R
{
    array<int>^ a;
    R()
    {
        a = gcnew array<int> { 1, 2, 3, 4, 5 };
    }
};

void F(int* ptr)
{
    if (ptr)
        Console::WriteLine(*ptr); // 可能崩溃
}

int* GcHole(R^ r) // gc 漏洞
{
    pin_ptr<int> pinp = &r->a[0];
    int *ptr;
    ptr = pinp; // 指针被赋值给钉住指针
    // ...
    return ptr; // 返回指向 gc 堆的指针 (!)
}

int main() {
    R^ r = gcnew R;
    F(GcHole(r));
}
```

## 本机对象和托管对象

有时你可能需要混合使用托管类型和本机类型的对象。接下来你将学习，如果需要在本机类型中封装一个托管对象，以及如何在托管类型中包含本机对象时，需要做些什么。

首先，简单介绍一下背景。什么时候需要编写这样的代码？如果你正在使用托管类型扩展本机应用程序，可能需要在托管类型中使用本机类型。此外，如果本机类型需要引用托管类型，那么就需要使用 `gcroot` 模板来引用它们，下一节将对此进行说明。

### 在本机类中使用托管对象

在本机类中，不能简单地声明句柄。本机类型不知道句柄是什么，也不知道如何将其作为成员处理。清单 12-19 中的代码是非法的。

#### 清单 12-19. 误用句柄

```cpp
// native_in_managed_bad.cpp

using namespace System;

ref class R {};

class N
{
    R^ r; // 非法
public:
    N()
    {
        r = gcnew R();
    }
};
```

有一种方法可以在本机类型中正确包含句柄，那就是使用 `gcroot` 模板，并将引用类型的句柄作为参数传入。在第 6 章中，你已经看到了如何使用 `gcroot` 和 `auto_gcroot` 模板。清单 12-20 展示了 `gcroot` 模板与 `auto_gcroot` 模板之间的区别。

#### 清单 12-20. gcroot 与 auto_gcroot 对比

```cpp
// auto_gcroot.cpp

#include <msclr/gcroot.h>
#include <msclr/auto_gcroot.h>

using namespace System;
using namespace msclr;
```

```markdown
ref class R
{
    public:
        void f()
        {
            Console::WriteLine("托管成员函数");
        }
        `343`
        ~R()
        {
            Console::WriteLine("析构函数");
        }
};
```

```cpp
class N
{
    gcroot<R^> r_gcroot;
    auto_gcroot<R^> r_auto_gcroot;
    public:
        N()
        {
            r_gcroot = gcnew R();
            r_gcroot->f();
            r_auto_gcroot = gcnew R();
            r_auto_gcroot->f();
        }
};

int main()
{
    N n;
    // 当 n 被销毁时，auto_gcroot 对象的析构函数会被执行，
    // 但 gcroot 对象的析构函数不会执行。
}
```

清单 12-20 的输出如下：

```
托管成员函数
托管成员函数
析构函数
```

如你所见，析构函数只被调用了一次，针对的是 `auto_gcroot` 对象。现在，如果我们有一个接受托管对象句柄的函数，我们可以传入 `gcroot` 或 `auto_gcroot` 句柄来代替。`gcroot` 和 `auto_gcroot` 都支持隐式转换为底层句柄。它们也都能与装箱值类型一起使用。

## 在托管类型中使用本机对象

同样在第 6 章中，你看到了在托管类型中包含本机对象的一种方法。一种更简洁的方法是使用模板类，该类负责确保当封闭类退出时，本机类能够自动正确清理。清单 12-21 定义了一个模板引用类型 `native_root`，它封装了本机指针，并且可以像 `auto_gcroot` 一样使用。

`344`

我们使用本机类来打开一个文件，可以看到，当在封闭引用类型上调用 `delete` 或封闭对象超出作用域时，文件会被关闭。

### 清单 12-21. 封装本机指针

```cpp
// native_in_managed.cpp
#include <stdlib.h>
#include <stdio.h>
#include <time.h>
using namespace System;
using namespace System::Runtime::InteropServices;

// 用于在引用类型中嵌入本机类的模板
template<typename T>
ref class native_root
{
    T* t;
    !native_root()
    {
        if (t)
        {
            delete t;
            t = NULL;
        }
    }
    ~native_root()
    {
        this->!native_root();
    }
public:
    native_root() : t(new T) {}
    // 这些必须声明为静态，以防止在类内部使用
    // （例如，在 ~native_root 中使用 this-> 时）。
    `345`
    // 允许访问底层指针
    static T* operator&(native_root% n) { return n.t; }
    // 允许使用 -> 访问成员
    static T* operator->(native_root% n) { return n.t; }
};

class native_exception {};

// 典型的本机类
class NativeClass
{
    FILE* fp;
    static const int TIME_BUFFER_SIZE = 32;
public:
    NativeClass()
    {
        printf("正在打开文件。\n");
        // 以 Unicode 写入模式打开文件。
        int errcode = fopen_s(&fp, "myfile.txt", "a+, ccs=UNICODE");
        if (errcode != 0)
        {
            throw new native_exception;
        }
    }

    void OutputText(const wchar_t* text)
    {
        if (fp)
        {
            wprintf(text);
            fwprintf(fp, text);
        }
        else
        {
            throw new native_exception;
        }
    }

    void TimeStamp()
    {
        tm newtime;
        __time32_t time;
        wchar_t time_text[TIME_BUFFER_SIZE];
        _time32( &time );
        _localtime32_s( &newtime, &time );
        _wasctime_s(time_text, TIME_BUFFER_SIZE, &newtime);
        `346`
        if (fp)
        {
            wprintf(time_text);
            fwprintf(fp, time_text);
        }
        else
        {
            throw new native_exception;
        }
    }

    ~NativeClass()
    {
        printf("正在关闭文件。\n");
        if (fp)
        {
            fclose(fp);
        }
    }
};

// 一个包含 NativeClass 的引用类型
ref class R
{
    native_root<NativeClass> n;
public:
    R() { }
    // 将 String 封送为 Unicode 字符串
    // 并将指针传递给原生类方法
    void OutputToFile(String^ s)
    {
        IntPtr ptr = Marshal::StringToHGlobalUni(s);
        n->OutputText(static_cast<wchar_t*>( ptr.ToPointer())); n->TimeStamp();
        Marshal::FreeHGlobal(ptr);
    }
};

int main()
{
    R^ r1 = gcnew R();
    r1->OutputToFile("通过原生类输出！\n"); delete r1; // 文件已关闭
    `347`
    R r2;
    r2.OutputToFile("更多输出\n");
    // 当 r2 被清理时，文件再次关闭。
}
```

清单 12-21 的输出类似于以下内容：正在打开文件。

通过原生类输出！

Tue Sep 05 23:39:57 2006

正在关闭文件。

正在打开文件。

更多输出

Tue Sep 05 23:39:57 2006

正在关闭文件。

请注意，使用了 `Marshal` 类的静态成员 `StringToHGlobalUni` 将 `String` 转换为 `wchar_t*`。这会创建一个新的宽字符数组，并以 `IntPtr` 的形式返回一个指向该数组的指针，该指针必须被释放。我们可以使用 `Marshal::FreeHGlobal` 在托管代码中释放内存，而不是调用原生 API `GlobalFree` 来释放内存。`IntPtr` 具有 `ToPointer` 方法，该方法返回一个 `void` 指针，然后我们将其转换为托管函数调用所需的类型。

## 原生入口点和托管入口点

原生函数被认为具有*原生入口点*，即其地址。类似地，托管函数具有*托管入口点*。一个可以被原生代码和托管代码调用的函数有两个独立的入口点：一个是实际函数本身，另一个是由编译器生成的小型函数，称为*形实转换程序*，它处理原生代码和托管代码之间的上下文切换，然后调用真正的函数。

你知道 Visual C++ 中的函数具有调用约定，用于指定函数如何处理参数——你之前已经了解了一些。原生调用约定，如 `__cdecl`、`__stdcall` 和 `__thiscall`，指定了传递参数的特定方式。托管函数同样具有调用约定 `__clrcall`，它描述了托管函数被调用的具体细节。具有 `__clrcall` 调用约定的函数只有一个托管入口点，不会为其生成原生入口点。

托管函数的调用约定，以及因此为函数生成的入口点集合，取决于编译模式。在纯模式和安全模式下，`__clrcall` 是所有托管函数的默认约定。如果你在安全模式或纯模式下编译，托管函数将仅生成托管入口点，因为在这些模式下，没有需要原生入口点的原生代码。然而，当你在混合模式（`/clr`）下编译时（这在互操作场景中很常见），则会同时生成原生入口点和托管入口点。这是因为调用约定是原生调用约定（方法为 `__thiscall`，全局函数可能为 `__cdecl`，但这可能通过编译器选项更改）。

`348`

如果你在托管函数上使用 `__declspec(dllexport)`（这使其可供 DLL 外部的调用者使用），则会创建一个原生入口点，原生调用者可以使用 `__declspec(dllimport)` 来引用该函数。

## 如何避免双重形实转换

你应当意识到本机入口点与托管入口点之间存在的细微差别，因为如果不小心避免，可能会在托管代码与本机代码之间产生不必要的上下文切换。需要关注的情况是：从托管代码通过本机入口点调用托管函数，而不是直接调用托管入口点这一高效得多的方式。本机入口点的存在，使得你的托管代码有可能通过它来访问该函数。如果你以这种方式调用函数，就必须先切换到本机代码以访问本机入口点（这是一小段称为“形实转换”的代码），然后再切换到托管代码以调用托管函数（这又是一次形实转换）。所有这些不必要的上下文切换被称为*双重形实转换*，会严重拖慢应用程序的运行速度。

编译器会尝试获取正确的入口点；然而，有时它需要一些帮助。
```

使用 `__clrcall` 调用约定是避免该问题的一种方法。只要不需要从本机代码调用你的函数，你就可以在托管函数上使用 `__clrcall` 调用约定。如果没有本机入口点，那么它就不可能被不当使用。只有在混合模式（使用 `/clr`）编译时才需要 `__clrcall` 调用约定，因为在纯模式和安全模式下，默认约定就是 `__clrcall`，并且根本不会生成本机入口点。

在可能发生双重形实转换的另一种情况（从 DLL 导出托管函数）中，你应该避免使用 `__declspec(dllexport)` 和 `__declspec(dllimport)` 从托管代码调用托管函数。相反，你应该使用 `#using` 来引用托管程序集。

## 托管异常与本机异常

你可能想知道，如果托管代码调用本机代码，错误和异常是如何从本机代码传播到托管代码的？在本节中，你将对此进行探讨。

### 与结构化异常（`__try/__except`）的互操作

结构化异常处理（SEH）在 Windows 平台的 C 和 C++ 中用于处理许多硬件和软件错误情况。可能的错误代码列在 Windows 头文件中。

如果允许 SEH 异常传播到托管代码，它会被包装为某种类型的 .NET 异常。许多结构化异常会映射到特定的 .NET 异常类型。例如，`EXCEPTION_INT_DIVIDE_BY_ZERO` 映射到 `DivideByZeroException`。如果没有特定的映射，则会生成一个 `System::Runtime::InteropServices::SEHException`。

在清单 12-22 中，演示了处理结构化异常的两种方式。本机代码中的异常是整数除以零。在第一个分支中，允许异常传播到托管代码，并被捕获为 `SEHException`。在第二个分支中，它在 `__try/__catch` 语句中被捕获为本机 SEH 异常。

**清单 12-22.** *处理结构化异常*

```cpp
// try_except.cpp

#include <stdio.h>

#include <windows.h> // 用于 EXCEPTION_INT_DIVIDE_BY_ZERO

#include <excpt.h>

using namespace System;

using namespace System::Runtime::InteropServices;

#pragma unmanaged

void generate_SEH_exception()

{

    int i = 0;

    // 除以零会生成一个 SEH 异常。

    int x = 2 / i;

}

void generate_AV()

{

    int *pn = 0;

    int n = *pn; // 生成一个访问冲突

}

int filter_div0(unsigned int code, struct _EXCEPTION_POINTERS *ep)

{

    if (code == EXCEPTION_INT_DIVIDE_BY_ZERO)

    {

        return EXCEPTION_EXECUTE_HANDLER;

    }

    else

    {

        return EXCEPTION_CONTINUE_SEARCH;

    };

}

// 这必须是一个本机函数，因为 __try/__except 不允许
// 与使用 try/catch 的代码出现在同一个函数中。

void try_except(bool bThrowUnhandledAV)

{

    __try

    {

        if (bThrowUnhandledAV)

            generate_AV();

        else

            generate_SEH_exception();

    }

    __except( filter_div0(GetExceptionCode(), GetExceptionInformation()))

    {

        printf_s("通过 SEH __except 块捕获的除零异常。");

    }

}

#pragma managed

int main(array<String^>^ args)

{

    if (args->Length < 1)

    {

        Console::WriteLine("用法: try_except [NET|SEH|AV]"); return -1;

    }

    if (args[0] == "NET") // 演示将 SEH 作为 .NET 异常捕获

    {

        try

        {

            generate_SEH_exception();

        }

        catch(DivideByZeroException^ e)

        {

            Console::WriteLine(e->ToString());

        }

    }

    else if (args[0] == "SEH") // 演示原生处理 SEH 异常

    {

        // 调用带有 try/except 块的原生函数

        // 并过滤掉除零异常

        try_except(false);

    }

    else if (args[0] == "AV") // 演示过滤哪些异常由原生代码处理

    // 以及哪些异常允许通过

    {

        try

        {

            // 然而，AV 不会被过滤，允许其

            // 传播到托管代码

            try_except(true);

        }

        catch(AccessViolationException^ e)

        {

            Console::WriteLine(e->ToString());

        }

    }

}
```

使用命令行 `try_except NET` 运行清单 12-22 的输出为：
`System.DivideByZeroException: 试图除以零。`
   在 `generate_SEH_exception()`
   在 `main(String[] args`

使用命令行 `try_except SEH` 的输出为：
通过 SEH `__except` 块捕获的除零异常。

使用命令行 `try_except AV` 的输出为：
`System.AccessViolationException: 试图读取或写入受保护的内存。`
这通常表明其他内存已损坏。
   在 `try_except(Boolean )`
   在 `main(String[] args`

请注意，你不能在同一个函数中同时包含 CLR 异常处理和结构化异常处理，因为这两种机制不兼容，如果一起使用，会破坏堆栈。然而，正如访问冲突版本所演示的那样，你可以过滤哪些异常由 SEH 处理，哪些异常在托管代码中处理。

### 与 Win32 错误代码的互操作

你不能在 Windows API 调用后简单地通过 P/Invoke 调用 `GetLastError`，并期望获得与上一次 P/Invoke 调用所调用的 Win32 函数相对应的错误代码，因为无法保证在目标函数调用和 `GetLastError` 调用之间错误值保持不变。获取错误代码的正确方法是调用 `Marshal::GetLastWin32Error`，如清单 12-23 所示。

**清单 12-23.** *处理 Win32 错误代码*

```cpp
// getlasterror.cpp

#using "System.dll"

using namespace System;

using namespace System::ComponentModel; // 用于 Win32Exception

using namespace System::Runtime::InteropServices;

[DllImport("kernel32.dll", SetLastError=true)]

extern bool SetVolumeLabel(String^ lpRootPathName, String^ lpVolumeName);

bool TestGetLastWin32Error()

{

    if (SetVolumeLabel("BAD:\\", "VolumeName"))

    {

        System::Console::WriteLine("成功！");

        return true;

    }

    else

    {

        throw gcnew Win32Exception(Marshal::GetLastWin32Error());

    }

    return false;

}

int main()

{

    try

    {

        TestGetLastWin32Error();

    }

    catch(Win32Exception^ e)

    {

        Console::WriteLine(e->ToString());

    }

}
```

清单 12-23 的输出如下：

`System.ComponentModel.Win32Exception: 文件名、目录名或卷标语法不正确`
   在 `TestGetLastWin32Error()`
   在 `main()`

### 与 C++ 异常的互操作

# C++/CLI 与 .NET 互操作性

## 异常处理的共存

C++ 异常处理可以与 CLR 异常处理共存。你可以使用后续的 `catch` 块，在某些 `catch` 过滤器中处理 C++ 异常，在其他 `catch` 过滤器中处理 CLR 异常。请记住，在第 10 章中，你看到了当向另一种 .NET 语言的代码抛出一个不从 `System::Exception` 派生的类型时会发生什么。在这种情况下，非异常类型会被包装为 `RuntimeWrappedException`。当原生类型从原生代码中抛出时，也会发生包装——在 C++/CLI 托管代码中，它会被包装为 `SEHException`，如果没有被匹配的 `catch` 块捕获，则会被匹配 `SEHException`、`ExternalException`（`SEHException` 的基类）或 `Exception` 的 `catch` 过滤器捕获。

**353**

### 清单 12-24. 共存的 C++ 和 CLR 异常处理

```cpp
// native_exception.cpp

#include <wchar.h>

using namespace System;

using namespace System::Runtime::InteropServices;

#pragma unmanaged

class NativeException
{
    wchar_t m_str[1024];

public:
    NativeException(wchar_t* s)
    {
        wcscpy_s(m_str, s);
    }

    const wchar_t* GetMessage() { return m_str; }
};

void throw_native_exception(bool byval)
{
    if (byval)
        throw NativeException(L"Native Exception By Value");
    else
        throw new NativeException(L"Native Exception on Native Heap");
}

#pragma managed

int main()
{
    bool byval = true;

    try
    {
        throw_native_exception(byval);
    }
    catch(NativeException& native_exception)
    {
        wprintf(L"Caught NativeException: %s\n", native_exception.GetMessage());
    }

    catch(SEHException^ e)
    {
        Console::WriteLine("{0}\nErrorCode: 0x{1:x}",
                           e->ToString(), e->ErrorCode);
    }

    byval = false;

    try
    {
        throw_native_exception(byval);
    }
    catch(NativeException* native_exception)
    {
        wprintf(L"Caught NativeException: %s\n", native_exception->GetMessage());
    }
    catch(SEHException^ e)
    {
        Console::WriteLine("{0}\nErrorCode: 0x{1:x}",
                           e->ToString(), e->ErrorCode);
    }
}
```

**354**

清单 12-24 的输出如下所示：

```text
Caught NativeException: Native Exception By Value
Caught NativeException: Native Exception on Native Heap
```

## 与 COM HRESULT 的互操作

COM HRESULT 被封装为异常。它可能表现为特定的异常类型，例如针对 HRESULT `E_OUTOFMEMORY` 的 `OutOfMemoryException`，或者，如果没有提供特定的映射，则表现为 `COMException`，其 `ErrorCode` 属性包含原始的 HRESULT 值。

## 总结

本章涵盖了互操作性的各个方面——与其他 .NET 语言的互操作、与本机代码的互操作（包括 P/Invoke）、可用的各种编译模式，以及如何将本机代码暴露给其他 .NET 语言。文本还简要涉及了 COM 互操作。

你还看到了在互操作中有用的指针类型，例如 `interior_ptr` 和 `pin_ptr`、本机和托管入口点、`__clrcall` 调用约定、双重 thunking 及其避免方法、如何在本机类中包含托管类、如何使用 `gcroot` 和 `auto_gcroot` 在托管类中包含本机类，以及最后，本机代码中的异常和错误如何在托管代码中呈现。

# 附录 快速参考

## 关键字和上下文关键字

C++/CLI 绑定中引入了一些新关键字。C++/CLI 中引入的许多新关键字对它们使用的上下文敏感，以避免创建新的保留字，从而不干扰现有的标识符。当在正确的语法位置使用时，上下文关键字会按其关键字含义进行解释。当在任何其他位置使用时，它们可以用作标识符。这使你的代码能够继续使用恰好与 C++/CLI 上下文关键字冲突的变量，而无需任何特殊标记或修改。这也使 C++/CLI 能够使用那些否则会成为常见变量名的关键字。有几个新关键字不是上下文相关的，如表 A-1 所述：`gcnew`、`generic` 和 `nullptr`。

### 表 A-1. C++/CLI 关键字

| 关键字       | 描述                                       | 用法                                |
| :----------- | :----------------------------------------- | :---------------------------------- |
| `gcnew`      | 在垃圾回收（托管）堆上分配引用类型的实例 | `R^ r = gcnew R();`                 |
| `generic`    | 声明一个运行时识别的参数化类型（泛型）     | `generic <typename T> ref class G { /* ... */ };` |
| `nullptr`    | 计算为指针的空值，表示未赋值的指针         | `R^ r = nullptr;`                   |

**355**

表 A-2 显示了新的上下文关键字。

### 表 A-2. C++/CLI 上下文关键字

| 上下文关键字 | 描述                                                         | 用法示例                                                   |
| :----------- | :----------------------------------------------------------- | :--------------------------------------------------------- |
| `abstract`   | 声明一个包含未实现方法的类，用作基类。无法从此类实例化对象。当用于方法时，声明该方法将不会被实现。 | `ref class Base abstract { /* ... */ };`                   |
| `delegate`   | 声明一个表示类型安全函数指针的对象。                         | `delegate void MyDelegate(int);`                          |
| `event`      | 声明一个事件，即触发方法调用的发生。                         | `event EventHandler ClickEvent;`                          |
| `finally`    | 在 `try`/`catch` 块之后捕获程序流。                          | `finally { /* ... */ }`                                    |
| `in`         | 用于 `for each` 语句中。                                     | `for each (R^ r in collection) { /* ... */ }`             |
| `initonly`   | 指定一个只能在构造函数中修改的字段。                         | `initonly int i;`                                          |
| `internal`   | 指定对成员的访问仅限于程序集内部。                           | `public ref class R { internal: void f(); }`               |
| `literal`    | 指定一个作为字面常量的值。                                   | `literal int SIZE = 150;`                                  |
| `override`   | 指示某个函数旨在覆盖基类中同名函数的虚函数。                 | `virtual int f(int a, int b) override;`                    |
| `property`   | 在类型上声明一个类似字段的成员。                             | `property int P;`                                          |
| `sealed`     | 指示某个类型不能用作基类，或者某个方法不能被覆盖。           | `virtual int f(int a, int b) sealed;`                      |
| `where`      | 用于泛型声明中，指定可作为泛型类型或函数的类型参数使用的类型约束。 | `generic <typename T> where T : R ref class G { /* ... */};` |

**356**

## 带空格的关键字

C++/CLI 中的某些关键字是由两个包含空格的单词组成的，这些被称为带空格的关键字。例如，`ref class` 就是一个带空格的关键字。两个单词之间可以使用空格和制表符，但不能使用注释（尽管从技术上讲，注释在预处理后属于空白字符）。表 A-3 列出了 C++/CLI 的带空格关键字。

**357**

### 表 A-3. 带空格的关键字

| 带空格的关键字 | 描述                     | 用法示例                                         |
| :------------- | :----------------------- | :----------------------------------------------- |
| `enum class`   | 声明一个所有成员均为公有的枚举 | `enum class Color { Red, Green, Blue};`          |
| `enum struct`  | 声明一个所有成员均为公有的枚举 | `enum struct Color { Red, Green, Blue };`        |
| `for each`     | 用于遍历集合类           | `for each (R^ r in collection) { /* ... */ }`   |
| `interface class` | 声明一个所有成员均为公有的接口 | (未提供用法示例)                                 |

## 附录 快速参考

### `interface class` 与 `interface struct`

**`interface class`**  
声明一个所有成员均为公有的接口。

```cpp
interface class I { /* ... */ };
```

**`interface struct`**  
声明一个所有成员均为公有的接口。

```cpp
interface struct I { /* ... */ };
```

### `ref class` 与 `ref struct`

**`ref class`**  
声明一个默认访问权限为私有的托管类型。

```cpp
ref class R { /* ... */ };
```

**`ref struct`**  
声明一个默认访问权限为公有的托管结构。

```cpp
ref struct S { /* ... */ };
```

### `value class` 与 `value struct`

**`value class`**  
声明一个默认访问权限为私有的值类型。

```cpp
value class V { /* ... */ };
```

**`value struct`**  
声明一个默认访问权限为公有的值结构。

```cpp
value struct S { /* ... */ };
```

### 将关键字用作标识符

你可以使用 `__identifier` 将关键字用作标识符。当你将使用 `gcnew`、`generic` 或 `nullptr` 这些新关键字的现有代码迁移到 C++/CLI 时，或者当你处理来自另一种语言且其标识符与 C++/CLI 关键字匹配的代码时，可以使用它，如清单 A-1 所示。

**清单 A-1.** *使用 `__identifier`*

```cpp
// identifier.cpp
using namespace System;
int main()
{
    int __identifier(switch) = 10;
    __identifier(switch)++;

    switch( __identifier(switch) )
    {
        case 10:
            break;
        case 11:
            Console::WriteLine("Switch is {0}", __identifier(switch)); break;
        default:
            break;
    }
}
```

清单 A-1 的输出如下：

```
Switch is 11
```

以下部分描述了本书未涉及的其他功能：如何检测 CLR 编译以及 XML 文档注释。

### 检测 CLR 编译

清单 A-2 演示了如何检测 CLR 编译。

**清单 A-2.** *检测 CLR 编译*

```cpp
// detecting_clr.cpp
#include <stdio.h>
int main()
{
    #ifdef _MANAGED
        System::Console::WriteLine("Must be compiling with /clr...");
    #else
        printf("Not compiling with /clr.");
    #endif
}
```

无论是否使用 `/clr` 选项，清单 A-2 的输出都符合预期：

使用 `/clr` 编译并运行：
```
C:\code\appendix>cl /clr detecting_clr.cpp
Microsoft (R) C/C++ 优化编译器 版本 14.00.50727.42
适用于 Microsoft (R) .NET Framework 版本 2.00.50727.42
版权所有 (C) Microsoft Corporation。保留所有权利。
detecting_clr.cpp
Microsoft (R) 增量链接器 版本 8.00.50727.42
版权所有 (C) Microsoft Corporation。保留所有权利。
/out:detecting_clr.exe
detecting_clr.obj

C:\code\appendix>detecting_clr
必须使用 /clr 编译...
```

不使用 `/clr` 编译并运行：
```
C:\ code\appendix>cl detecting_clr.cpp
Microsoft (R) 32 位 C/C++ 优化编译器 版本 14.00.50727.42，适用于 80x86
版权所有 (C) Microsoft Corporation。保留所有权利。
detecting_clr.cpp
Microsoft (R) 增量链接器 版本 8.00.50727.42
版权所有 (C) Microsoft Corporation。保留所有权利。
/out:detecting_clr.exe
detecting_clr.obj

C:\ code\appendix>detecting_clr
未使用 /clr 编译。
```

### XML 文档

可以通过在代码中以 CLR XML 文档格式编写注释，并使用 `/doc` 编译器选项进行编译，从而从代码注释生成 XML 文件。你可以使用这些 XML 文件来生成格式化的文档。工具 `xdcmake.exe` 用于从文档注释生成 XML 文件。表 A-4 列出了可用的 XML 标签。

**表 A-4.** *XML 文档注释参考*

| XML 标签 | 描述 |
| :--- | :--- |
| `<c>inline code</c>` | 内联代码 |
| `<code>code block</c>` | 代码行 |
| `<example>example section</example>` | 定义一个包含文本描述和可选代码示例的部分 |
| `<exception cref="member">description</exception>` | 指定可能生成的异常 |
| `<include file="filename" path="tagpath">` | 包含来自文件的 XML 注释 |
| `<list>` | 定义项目符号列表、编号列表或表格 |
| `<para>text</para>` | 定义一个段落 |
| `<param>description</param>` | 描述一个函数参数 |
| `<paramref name="name">` | 指定指向该参数的超链接 |
| `<permission cref="member">` | 指定访问权限（例如，public） |
| `<remarks>description</remarks>` | 指定详细描述 |
| `<returns>description</returns>` | 指定返回值信息 |
| `<see cref="member">` | 指定一个交叉引用 |
| `<seealso cref="member">` | 列出其他参考信息 |
| `<summary>text</summary>` | 指定提供简要摘要的文本 |
| `<value>description</value>` | 指定属性描述 |

清单 A-3 演示了 XML 注释格式的使用以及如何从注释生成 XML 文档。

**清单 A-3.** *使用 XML 文档*

```cpp
// xml_comments.cpp
// 编译方式：/LD /clr /doc
// 然后运行：xdcmake xml_comments.xdc

using namespace System;

/// 引用类 R 演示了 XML 文档注释。
/// <summary> 一个演示文档注释的类 </summary>
/// <remarks> 关于 R 的详细描述放在 remarks 块中
/// </remarks>
public ref class R
{
public:
    /// <summary>F 是 R 类中的一个方法。
    /// <para>你可以将注释分成多个段落。
    /// <see cref="R::G"/> 可获取相关信息。</para>
    /// <seealso cref="R::G"/>
    /// </summary>
    void F(int i) {}

    /// 方法 G 是 R 类中的一个方法。
    /// <summary>计算两个字符串中的字符数。</summary>
    /// <param name="s1"> s1 的描述</param>
    /// <param name="s2"> s2 的描述</param>
    /// <returns>两个字符串长度之和。</returns> int G(String^ s1, String^ s2){ return s1->Length + s2->Length; }
};
```

清单 A-3 使用以下命令编译：
```
cl /clr /doc /LD xml_comments.cpp
```

文档注释通过以下命令生成：
```
xdcmake xml_comments.xdc
```

生成的 `xml_comments.xml` 文件（经过少量空白字符调整）如下所示：
```xml
<?xml version="1.0"?>
<doc>
<assembly>
xml_comments
</assembly>
<members>
<member name="M:R.G(System.String,System.String)"> 方法 G 是 R 类中的一个方法。
<summary>计算两个字符串中的字符数。

</summary>

<param name="s1"> s1 的描述</param>

<param name="s2"> s2 的描述</param>

<returns>两个字符串长度的总和。</returns>

</member>
</members>
</doc>
```

# 附录 快速参考

## 编译模式摘要

本书涵盖了各种模式的许多方面，但并非全部。表 A-5 总结了每种编译模式下可用的功能。

### 表 A-5. 各种编译模式下可用的功能

| 功能 | 本机 | 混合 | 纯 | 安全 |
| :--- | :---: | :---: | :---: | :---: |
| 定义和使用本机类型 | 是 | 是 | 是 | 否 |
| 定义和使用托管类型 | 否 | 是 | 是 | 是 |
| 定义本机函数 | 是 | 是 | 否 | 否 |
| 定义托管函数 | 否 | 是 | 是 | 是 |
| 本机指令* | 是 | 是 | 否 | 否 |
| 托管指令 (`IL`) | 否 | 是 | 是 | 是 |
| 生成 32/64 位 | 否 | 否 | 否 | 是 |
| 无关程序集 |  |  |  |  |
| 使用 `.NET Framework` | 否 | 是 | 是 | 是 |
| 使用 `CRT` | 是 | 是 |  |  |
| `MSIL CRT` |  |  |  | 否 |
| 使用标准 C++ 库 | 是 | 是 |  |  |
| `MSIL` 版本 |  |  |  | 否 |
| 使用 `ATL` | 是 | 是 | 否 | 否 |
| 使用 `MFC` | 是 | 是 | 否 | 否 |
| 应用程序域感知 | 否 | 否 | 是 | 是 |
| 对已生成程序集进行反射 | 否 | 仅 DLL | 是 | 是 |
| 通过 `P/Invoke` 调用函数 | 不适用 | 是 | 是 | 是 |
| 使用不安全转换** | 是 | 是 | 是 | 否 |
| 包含本机头文件 | 是 | 是 | 取决于 | 否 |
| 头文件包含托管头文件 | 否 | 是 | 是 | 是 |
| `#using` 托管程序集 | 否 | 是 | 是 | 是 |
| `#import` COM 类型库/DLL | 是 | 是 | 否 | 否 |
| 编译 `C` 代码 | 是 | 否 | 否 | 否 |
| 浮点控制 | 是 | 否 | 否 | 否 |
| (`__controlfp` 等) |  |  |  |  |
| `std::set_terminate` 和 `SIGTERM` | 是 | 否 | 否 | 否 |
| 对虚函数的非虚调用 | 是 | 是 | 是 | 否† |
| `main` 中的命令行参数 | 是 | 是 | 是 | 否 |
| 按值抛出异常 | 是 | 是 | 是 | 否 |
| 对内部指针进行指针算术运算 | 否 | 是 | 是 | 否 |
| `explicit` 关键字 | 用于构造函数 | 用于转换 | 用于转换 | 否 |
| 导出本机函数 | 是 | 是 | 否 | 否 |
| (`__declspec(dllexport)`) |  |  |  |  |
| 导入本机函数 | 是 | 是 | 是 | 否 |
| (`__declspec(dllimport)`) |  |  |  |  |
| 自定义对齐 | 是 | 否 | 否 | 否 |
| (`__declspec(align)`) |  |  |  |  |
| `__declspec(naked)` | 是 | 是 | 是 | 否 |
| `#pragma unmanaged` | 否 | 是 | 否 | 否 |
| `#pragma pack` | 是 | 是 | 是 | 否 |
| `__based` | 是 | 是 | 是 | 否 |
| 结构化异常处理 | 是†† | 是†† | 是†† | 否 |

\* *内联汇编，大多数编译器内建函数*
\** *包括使用 `static_cast` 进行向下转换以及 `reinterpret_cast` 的所有用法*
† *`Visual C++ 2005` 编译器未检测到*
†† *不在与托管或 `C++` 异常处理相同的函数中*

## 语法摘要

在这些示例中，假设 `R` 是引用类型（`ref class`），`V` 是值类型（`value class`），`I` 是接口（`interface class`），`P` 是属性（`property int P`）。同时假设 `r` 是 `R` 的句柄，`v` 是 `V` 的实例。假设 `i`、`j` 和 `k` 是整数字段或局部变量，`s` 是 `String` 的句柄，`ai` 是一维托管整数数组。假设 `Base` 和 `Derived` 是继承关系中的引用类。假设 `d` 的类型是 `Derived` 的句柄，`b` 的类型是 `Base` 的句柄，但 `b` 可以是 `Base` 或 `Derived` 对象的实际实例，也可以是 `nullptr`。

示例的顺序与它们在正文中出现的顺序一致。

### 句柄
```cpp
R^ r; // 声明一个句柄。
R r1 = *r; // 解引用一个句柄。
i = r1->P; // 使用 -> 运算符访问成员。
```

### 跟踪引用
```cpp
// 声明一个跟踪引用并初始化为解引用后的句柄。
R% rref = *r;
i = rref.P; // 使用 . 运算符访问成员。
```

### `gcnew` 关键字
```cpp
R^ r = gcnew R; // 使用默认构造函数
gcnew r = gcnew R(); // 使用默认构造函数
gcnew r = gcnew R(100, "xyz"); // 带参数的 gcnew
```

### `nullptr` 关键字
```cpp
r = nullptr; // 将句柄设置为空。
```

### `main` 方法
```cpp
int main(array<String^>^ args)
{
    /* main 方法的主体 */
    return i; // 可选的 return 语句
}
```

### 托管数组
```cpp
// 声明引用类型的数组，但不创建它。
array<R^>^ refArray;
// 声明值类型的数组，但不创建它。
array<V>^ valueArray;
// 声明并创建一维整数数组，其大小由给定的初始值决定。
array<int>^ ai = gcnew array<int> { 0, 1, 2, 3 };
// 声明并创建给定大小的一维整数数组。
array<int>^ ai = gcnew array<int>(4);
// 二维数组，四行两列
array<int, 2>^ ai2d = gcnew array<int, 2>(4, 2)
{ { 0, 1 }, { 2, 3 }, { 4, 5 }, { 6, 7} };
```

### `for each` 语句
```cpp
// 用于整数数组的 for each 语句
for each (int i in ai) { /* 主体 */ }
// 用于引用对象集合的 for each 语句
for each (R^ r in rCollection) { /* 主体 */ }
```

### 引用类
```cpp
ref class R { /* 主体 */ };
// 继承自 Base 的公共抽象 ref 类
[ SomeAttribute ]
public ref class R abstract : Base { /* 类主体 */ };
```

### 值类
```cpp
value class V { /* 主体 */ };
// 继承自接口 I 的值类
[ SomeAttribute ]
public value class V : I { /* 类主体 */ };
```

### 枚举类
```cpp
// 带有一些值的枚举
enum class MyEnum { Zero, One, Two, Three = 3, Ten = 10 };
// 以 char 为底层类型的枚举
enum class MyEnum : char { Zero, One, Two };
```

### 接口类
```cpp
interface class I { /* 主体 */ };
public interface class I : IBase { /* 主体 */ };
```

### 安全转换
```cpp
try
{
    d = safe_cast<Derived^>(b);
}
catch(InvalidCastException^ e)
{
    // 处理异常。
}
```

### 动态转换
```cpp
d = dynamic_cast<Derived^>(b);
if (d == nullptr) { /* 转换失败*/ }
```

### 静态转换
```cpp
unsigned int u;
i = static_cast<int>(u); // 无溢出检查
int* pi;
void* pv;
pi = static_cast<int*>(pv);
```

### 常量转换
```cpp
const wchar_t* cwcs = L"xyz";
wchar_t* wcs = const_cast<wchar_t*>(cwcs);
```

### `C` 风格转换
```cpp
Base^ b = gcnew Derived();
try
{
    d = (Derived^) b; // 等价于 safe_cast<Derived^>( b );
}
catch(InvalidCastException^ e)
{
    // 处理异常。
}
```

### 访问修饰符
```cpp
public ref class R { };
private ref class R { };
ref class R
{
public:
    void F() {}
private:
    void G() {}
protected:
    void H() {}
internal:
    void I() {}
protected private:
    void K() {}
protected public:
    void L() {}
};
```

### 栈语义声明
```cpp
void f()
{
    R r;
    r.P = 100; // 使用 . 运算符访问成员。
}
```

### `initonly` 字段
```cpp
ref class R
{
    initonly int i;
public:
    R() i(5) { }
};
```

### 字面量字段
```cpp
ref class R
{
    literal int SIZE = 100;
    literal String^ NAME = "Test";
};
```

### 静态构造函数
```cpp
ref struct R
{
private:
    static R() { /* 主体 */ }
};
```

### 终结器
```cpp
ref struct R
{
    ~R() { this->!R(); } // 实现 IDispose::Dispose
```

# 附录：快速参考

## 属性

```cpp
ref struct R
{
    property int P1; // 简单属性

    // 带有 int 后备存储的非简单属性
    int value;
    property int P2
    {
        int get() { return value; }
        void set(int i) { value = i; }
    }

    // 索引属性
    array<String^>^ names; // 后备存储
    property String^ P[ int ]
    {
        String^ get(int index) { return names[index]; }
        void set(int index, String^ s) { names[index] = s; }
    }

    // 默认索引属性
    property String^ default[ int ]
    {
        String^ get(int index) { return names[index]; }
        void set(int index, String^ s) { names[index] = s; }
    }
};
```

## 委托

```cpp
// 声明委托类型。
delegate void MyDelegate(int, String^);

void f()
{
    // 创建指向对象 r 上方法 F 的委托。
    MyDelegate^ del = gcnew MyDelegate( r, &R::F);

    del += gcnew MyDelegate(r, &R::G); // 添加目标函数。
    del -= gcnew MyDelegate(r, &R::G); // 移除目标函数。
    del += gcnew MyDelegate(&R::StaticMethod); // 添加静态方法。

    del(100, "xyz"); // 调用委托。
    del->Invoke(200, "abc"); // 调用委托。
}
```

## 事件

```cpp
ref class R
{
public:
    event EventHandler^ E1; // 平凡事件
    EventHandler^ evt;

    event EventHandler^ E2
    {
        void add(EventHandler^ e)
        {
            evt += e;
        }
        void remove(EventHandler^ e)
        {
            evt -= e;
        }
        void raise(Object^ o, EventArgs^ args)
        {
            evt(o, args);
        }
    }

    void F(Object^ o, EventArgs^ args) { /* 事件处理程序主体 */ }

    void f()
    {
        E1 += gcnew EventHandler(r, &R::F);
    }
};
```

## 静态运算符

```cpp
ref class R
{
    // 成员运算符：
    R^ operator+(int i) { /* 主体 */ }

    // 静态运算符：
    static R^ operator+(int i, R^ r)
    {
        return r + i; // 调用成员运算符 +（如上）。
    }
};
```

## 虚函数

```cpp
ref struct Base
{
    virtual int f(int i) { /* ... */ }
    virtual void g(String^ s) { /* ... */ }
};

ref struct Derived : Base
{
    virtual int f(int i) override { /* 主体 */ } // 重写 Base::f。
    virtual void g(String^ s) new { /* 主体 */ } // 不重写
};
```

## 抽象类

```cpp
ref struct R abstract
{
    virtual void F(int, String^) abstract;
};
```

## 抽象方法

```cpp
ref struct R
{
    virtual void F(int, String^) abstract;
};
```

## 密封类

```cpp
ref struct Base
{ virtual void F(int i) { /* 方法主体 */} };

ref class Derived sealed : Base
{
public:
    virtual void F(int i) override { /* 方法主体 */ }
};
```

## 密封方法

```cpp
ref struct Base { virtual void F(int i) { /* 主体 */ } };
ref struct Derived : Base { virtual void F() sealed { /* 主体 */ } };
```

## 接口实现

```cpp
interface class I
{
    int F(int i, String^ s);
    void g();
};

ref class R : I
{
public:
    virtual int F(int i, String^ s) { /* 实现 I::F */ }
    virtual void g() { /* 实现 I::g */ }
};
```

## 显式接口实现

```cpp
interface class I
{
    int F(int i, String^ s);
    void g();
};

ref class R : I
{
public:
    virtual int F(int i, String^ s) = I::F
    { /* 实现 I::F */ }

    virtual void x() = I::g { /* 实现 I::g */ } // 可能使用不同的名称
};
```

## 异常

```cpp
R^ r = gcnew R();

try
{
    if ( /* ... */ )
        throw gcnew SomeException();
}
catch(SomeException^ e)
{
    // 处理 SomeException。
}
catch(SomeOtherException^ e)
{
    // 处理 SomeOtherException。
}
finally
{
    // 清理代码。
    if (r != nullptr)
        delete r;
}
```

## 特性

```cpp
// 通过构造函数初始化特性，应用于方法 f
[ SomeAttribute("Arg1", "Arg2") ] void f();

// 通过公共属性 P 和 Q 初始化特性
[ SomeAttribute( P = "Arg1", Q = "Arg2") ] void f();

// 特性应用于返回值（目标语法）
[ returnvalue : SomeAttribute() ] R^ f(int i);
```

## 类型识别

```cpp
Type^ type = R::typeid; // 从类获取静态类型。
Type^ type = r->GetType(); // 从对象获取动态类型。
```

## 托管模板类

```cpp
template <typename T> // 或 template < class T>
public ref class R
{
    T t; // 类型参数作为成员
public:
    // 在参数列表中使用类型参数的方法
    void f(T t, array<T>^ a)
    { /* 方法主体 */ }

    /* 类主体 */
};
```

## 托管模板函数

```cpp
template < typename T >
int TemplateFunction(T t) { /* 主体 */ };
```

## 泛型类

```cpp
generic <typename T> // 或 generic < class T>
where T : I
ref class G
{
    /* 泛型类的主体 */
};

generic < typename T, typename U >
where T : R, gcnew() // 对一个类型参数的多个约束
where U : value class // 对多个类型参数的约束
public ref class G abstract
{
    /* 泛型抽象类的主体 */

    T t; // 引用类型句柄
    U u; // 值类型对象

public:
    G() { t = gcnew T(); }
};
```

## 泛型函数

```cpp
generic <typename T>
[ SomeAttribute ] // 特性放在泛型前导之后。
T f(array<T>^ at)
{ /* 方法主体 */ }

int g()
{
    array<int>^ a;
    // 调用泛型函数
    return f<int>(a);
}
```

## 内部指针和钉住指针

```cpp
ref struct R
{
    array<int>^ a;

public:
    int f()
    {
        int sum = 0;
        // 内部指针
        interior_ptr<int> pi = &a[0];

        for (int i = 0; i < a->Length; i++)
        {
            // 使用指针算术
            sum += *pi++;
        }

        return sum;
    }

    int g()
    {
        // 钉住指针
        pin_ptr<int> pinp = &a[0];
        return native_function(pinp);
    }
};
```

## `auto_handle` 模板

```cpp
#include <msclr\auto_handle.h>
using namespace msclr;

auto_handle<R> auto_r = R::ReturnHandleToNewR();
```

## `lock` 类

```cpp
#include <msclr\lock.h>
using namespace msclr;

void f(R^ r)
{
    lock lockr(r);
    /* 敏感代码使用 r */
} // 栈语义，锁已释放
```

## `gcroot` 模板

```cpp
#include <msclr\gcroot.h>
```

# 使用 `auto_gcroot` 和相关模板

使用命名空间 `msclr`:

```cpp
class N
{
    gcroot<R^> r;
    void f()
    {
        r = gcnew R();
        r->F(); // 调用 r 上的方法 F。
    }
};
```

## 附录 ■ 快速参考

### **375** `auto_gcroot` 模板

```cpp
#include <msclr\auto_gcroot.h>

using namespace msclr;

class N
{
    auto_gcroot<R^> r;
    void f()
    {
        r = gcnew R();
        r->F(); // 调用 r 上的方法 F。
    }
}; // 当包含对象被删除时，调用 r 的析构函数。
```

# 索引

## ■**符号和数字**

- **访问控制**
    - `!` 字符，终结器，161
    - 类的访问级别，156–157
    - `%` 运算符/符号，52–53
    - 接口，236
    - C++/CLI 栈语义，68
    - 接口和访问控制，244
    - 使用 `%` 创建对象的句柄，66
    - 受保护访问控制说明符，183
    - 将值类型作为句柄传递，68
    - 可访问性修饰符，37, 156, 157
    - 按引用传递值类型，65
    - 访问修饰符语法，366
    - 跟踪引用，55
    - 事件访问器（`add` 和 `remove` 方法），191, 193
    - `&`（取地址）运算符，52
    - 保留名称（`add_E`, `remove_E`），203
    - 在 C++ 中按引用传递，60
    - 属性访问器（`get` 和 `set` 方法），173–177
    - `*` 运算符，54
    - 应用 `virtual` 关键字，222, 223
    - `+` 运算符，79, 80, 205
    - 定义属性的不同方式，22
    - `+=` 运算符，22, 184, 194
    - 具有属性和事件的接口，240
    - `-=` 运算符，22, 184, 185
    - 保留名称（`get_P`, `set_P`）用于属性，203
    - .NET 开发者平台 (NDP)，29–41
    - 设置但不获取属性，183
    - `^` 字符 *参见* 脱字符 (`^`) 字符
    - 使用虚拟访问器，223
    - `^%` 间接引用
        - 64 位编程
        - 使用 `^%` 按引用传递句柄，54
        - 处理器架构依赖性，32
- `AccessViolationException`，260
- **Activator** 类
    - `CreateInstance` 方法，280

## ■**A**

- **抽象基类**
    - 与接口类比较，19
    - 自定义，191, 193, 194
    - 抽象类，219–220
    - 声明事件和事件处理程序，193
    - 声明抽象类，219, 220
    - 保留名称（`add_E`）用于事件，203
    - 声明任何函数为抽象，219
    - 使用与 `EventHandler` 无关的委托，197
    - 与接口比较，220, 235–236
    - 加法运算符，79, 80
    - 语法，370
    - 可寻址实体，56
    - 使用 `abstract` 和 `sealed` 关键字，221
    - 地址，数组，93
- `abstract` 关键字，219, 220, 356
    - 抽象方法，370
    - 内部指针，339
- **377**
- **378**
- ■索 引
- `AdjustPointTotals` 方法，Scrabble 游戏，137
- 关联数组，308
- 将字符串转换为字符数组，78
- 聚合类型，12–14
    - 复制，102–103
- `al.exe` *参见* 程序集链接器
- 创建一维数组，96
- 对齐说明符，82
- 元素的删除和插入，108
- `AllowMultiple` 属性，279
- 相等性，106–107
- `AppDomain` 类，284
- `for each` 遍历数组，98
- 应用程序域，283–284
    - 泛型数组作为参数，287
    - 可用的编译模式，362
    - 超出数组末尾，100
    - 多个应用程序域，283
    - 索引属性，177
    - 架构
    - 处理器架构依赖性，32
    - `argc` 参数，`main` 方法，9
    - 初始化部分数组，96
- `ArgumentException`，260
    - 遍历字典集合，309
    - 内部指针遍历数组，99
    - 异常类型激增，269
    - 参数
    - 可变长度参数列表，107
    - `Length` 属性，95
    - `varargs` 的 CLS 兼容替代方案，322
    - 托管数组类成员，103–106
    - 命令行参数，9
- `ArithmeticException`，260
    - 托管数组，9, 92–110
    - 访问元素，93
- **Array** 类
    - `Copy` 方法，102
    - `IList` 接口，103
    - 本机数组与托管数组比较，100–101
    - 托管数组类成员，103–106
    - 导航，97–100
    - 方法，104
    - 参数数组，107–108
    - 属性，103
    - 传递大小不一致的数组，101
- **ArrayList** 类，108–110, 305–308
    - 按引用传递，102
    - 使用 `for each` 和索引进行迭代，307
    - 将堆上对象视为栈上对象的陷阱，51
    - 捕获无效强制转换异常，306
    - 秩，93
    - 使用泛型列表，110
    - 自我认知，95
    - 使用弱类型/非泛型 `ArrayList`，305
    - 排序和搜索，105
- 数组，92–110
    - 数组地址，93
    - 从零开始的索引，93
    - 拼字游戏中的句柄数组，127
    - “是一个”关系
    - `ArrayList` 类，108–110
    - 抽象类与接口比较，235
    - 数组作为参数，101–102
    - `as_friend` 修饰符，39
    - 类中的数组，108
- **Array** 类的 `AsReadOnly` 方法，104

## ■索 引

**379**

- **程序集**
    - 程序集清单，33–37
    - 程序集链接器，33
    - 使用 `ILDasm.exe` 查看元数据，34–37
    - 在公共接口中使用模板类型的程序集接口，311
    - 可用的编译模式，362
    - 赋值行为
    - 控制访问，39
    - 引用类型与值类型比较，118
    - 友元程序集，39
    - 赋值运算符 (`=`)
    - 程序集内部代码，312
    - 引用类型的对象语义，43
    - 介绍，33
    - 赋值语句，56
    - 链接不同模式的对象文件，318
    - 关联数组，308
    - 加载程序集并反射
    - 类型，280
    - 异步委托，188–190
    - 检查函数完成情况，189
    - 混合托管/本机类/类型，318
    - `AsyncResult` 类，189
    - 模块，33
- **ATL**（活动模板库）
    - 多文件程序集，41
    - `clr:pure` 模式，31
    - 跨程序集边界传递模板类类型引用，37, 39
    - 编译模式，362
    - 原子序数，12
    - 提供信息的反射编写工具，282
    - **Attribute** 类，271
    - 索引
    - 资源和，41
    - 特性属性，279
    - 使用来自另一个程序集的模板程序集，314
    - 在另一个程序集中使用模板，312
    - 使用来自 C# 程序集的包装器，337
    - 程序集特性，40, 276–277
    - 特性，270–279
    - 特性目标，270
    - 友元程序集，39
    - `AttributeUsageAttribute`，279
    - 创建自定义特性，277–279
    - DllImport 特性，322
    - 托管模板与泛型比较，316
    - 特性如何工作，270
- **Assembly** 类
    - `GetTypes` 方法，279
    - 使用属性初始化特性，278
    - 接口和动态加载的类型，255, 257
    - `LoadFrom` 方法，279
    - 反射调用方法，284
    - 程序集链接器，40, 41
    - 元数据，270
    - 模块特性，276–277
    - `NonSerialized` 特性，273
    - `Obsolete` 特性，271–272
    - `Out` 特性，272–273
- **380**
- ■索 引
    - 运行时查询对象特性，279

## ■**C**

- **C 代码**
    - 可用的编译模式，362
    - `c` 标签，XML 文档，359
- **C#**
    - 在 C# 中使用包装的全局函数，320
- **C++**
    - 聚合类型，12
    - 在 C++ 中创建接口，320
    - “Hello World”程序，5
    - 使用 C++ 源代码进行互操作，318
    - 与 C++ 异常的互操作，352–354
    - 本书中“经典 C++”的使用，2
    - 无需 P/Invoke 使用本机库，329
- **C++/CLI**
    - 类与结构比较，9
    - 启用标准扩展，3
    - “Hello World”程序，6
    - 互操作性，317
    - 标准 C++ 功能，1
    - `CalculateScore` 方法，拼字游戏，148
- **调用约定**
    - `cdecl`，327
    - `clrcall`，347
    - `stdcall`，324
    - `thiscall`，327
    - `CallingConvention` 属性，DllImport 特性，326
    - P/Invoke 知道调用约定，324
- 碳定年法，12
- `CardEnumerator` 类
    - `Current` 属性，249
- 纸牌
    - 枚举扑克牌，249
- 脱字符 (`^`)
    - 句柄，7
    - 使用两个句柄符号，10
    - 使用托管数组类型，15
- `Byte` 类型，11

## ■索引

**381**

- 强制转换
    - 类的访问级别，156–157

`const_cast`，209

`ArrayList` 类，305–308

C 风格强制转换，208，209

类中的数组，108

`dynamic_cast`，208，209

`AsyncCallback` 类，189

`Enum` 类对象转换，112

`AsyncResult` 类，189

显式强制转换，206

`Attribute` 类，271

隐式装箱和拆箱，45

调用基类构造函数，226

继承层次结构，233–234

类约束，297–298

`InvalidCastException`，210，260

类销毁与清理，160–161

`reinterpret_cast`，209，210

`Complex` 类，203

`safe_cast`，209，210，112

`Dictionary` 类，308

`static_cast`，208，209

`Enum` 类，111

捕获无效强制转换异常，306

枚举类，17–18

结束

捕获异常，269

`EventArgs` 类，201

`EventHandler` 类，199

`cdecl` 调用约定，327，347

`EventReceiver` 类，200

P/Invoke 了解调用约定，324

`EventSender` 类，200

涉及属性的链式表达式，174

`Exception` 类，260

`Char` 类型，11

异常类，262–263

字符

索引属性，177–184

将字符串转换为字符数组，78

接口类，19–20

`Characters` 类，Scrabble 游戏，128

接口名称冲突，241

`CharSet` 参数，`DllImport` 特性

`KeyValuePair` 类，309

在 C++/CLI 中调用 Win32 函数，323

`Marshal` 类，328

CIL（公共中间语言）*参见* IL

类类型的多重继承，211

类构造函数 *参见* 静态构造函数

初始化顺序，227

`class` 关键字

属性，173–177

类型参数，泛型，285

索引属性，177–184

空白分隔关键字，357

引用类，14–15

类

密封类语法，221

.NET 类特性，173–210

密封类，220–222

委托，184–190

序列化与反序列化，275

事件，191–203

`StringBuilder` 类，84–85

索引属性，177–184

与结构体比较，9，117

运算符重载，203–210

`Type` 类，279

属性，173–177

在构造函数中使用虚函数，229

抽象类，219–220

值类，15–17

抽象密封类，221

经典 C++

接口比较，235

本书中术语的使用，2

**382**

■索引

清理

集合

类销毁与清理，160–161

使用集合支持属性，180

处理托管和非托管资源，167

集合拥有并删除对象，302

`Collections` 命名空间，304

清理代码

`Collections::Generic` 命名空间，304

`finally` 块，263，269

COM 互操作，318，328–329

`Clear` 方法，`Array` 类，104

与 COM HRESULT 的互操作，354

CLI 编程，5

COM 库

抽象类与接口比较，235

`import` 指令，37

接口继承模型，241

`Combine` 方法，`Delegate` 类，186

命令行参数

托管模板与泛型比较，316

可用的编译模式，363

使用，9

基元类型，11–12

注释，XML 文档，359

`Clone` 方法，`Array` 类，104

公共中间语言 (CIL)，3

CLR（公共语言运行时）

公共类型系统 *参见* CTS

CLR XML 文档格式，359

`Compare` 方法，`String` 类，80，81

检测 CLR 编译，358

`CompareOrdinal` 方法，`String` 类，81

垃圾回收，1

`CompareTo` 方法

`link.exe`，CLR 编程，40

`IComparable` 接口，246

设置编译模式，30

`String` 类，80，81

虚拟机，3

比较字符串，76，80–81

`clr` 编译器选项 *参见* 混合模式

编译模式，3

`clr:oldSyntax` 编译器选项 *参见* 托管扩展语法

检测 CLR 编译，358

`clr:pure` 编译器选项 *参见* 纯模式

所有模式可用的特性，362

`clr:safe` 编译器选项 *参见* 安全模式

Visual C++ 2005，30–32

`clrcall` 调用约定，347，348

编译器选项

CLS（公共语言规范），321

`clr`（混合模式），31

代码替换，索引，81

`clr:oldSyntax`，32

`code` 标签，XML 文档，359

`clr:pure`（纯模式），30

`Collect` 方法，`GC` 类

`clr:safe`（安全模式），30

终结器的陷阱，170

`doc`，359

使用析构函数和终结器，163

`FU`（强制使用），38

集合类

`LD`，39

.NET Framework 容器类型，304

`LN`，33

`ArrayList` 类，305–308

编译器

`Dictionary` 类，308

编译器对泛型类型的限制，289

泛型集合类，290–295

编译器如何理解表达式，56

泛型/非泛型容器类，304

托管模板与泛型比较，315

使用集合类接口，305

■索引

**383**

编译时常量

构造函数

`const` 正确性，126

特性构造函数，271

字面量字段，123，124

调用基类构造函数，226

静态常量，124

复制构造函数，55，121

`Complex` 类

默认构造函数，118

定义静态运算符，205

构造函数中的异常，265–266

表示复数，203

继承，226–228

复合赋值运算符（`+=`, `-=`，

使用构造函数初始化数组元素，95

等），22

`initonly` 字段，124

`Concat` 方法，`String` 类，76

托管类型，118

字符串连接，76，79

初始化顺序，227

`ConfirmPlay` 方法，Scrabble 游戏，144

引用类型与值类型比较，118

连接

静态构造函数，119–120

终结器的陷阱，170

`String` 类，76

虚函数中的，228–230

`Console` 类，86–87

基本 I/O 函数，86

容器类 *参见* 集合类

为 `stdin`/`stdout`/`stderr` 公开的属性，87

容器类型，.NET Framework，304

上下文切换，327

`ReadLine` 方法，87

`thunk`，347

Scrabble 游戏，128

不必要的上下文切换，348

`Write` 方法，86

不使用 P/Invoke 使用原生库，330

索引

`WriteLine` 方法，81

上下文关键字 *参见* 关键字

`const` 正确性，126

转换运算符，206–210

`const` 字段，托管类，121

与 `explicit` 关键字一起使用，206–208

`const` 引用，55

转换

`const_cast`，209，366

枚举类型，112

常量，118，123

显式转换，206

`initonly` 字段，124–125

处理托管和非托管资源，167

`ConstrainedCopy` 方法，`Array` 类，104

封送处理与，159

约束

在托管类型中使用原生对象，158

添加到 `MyList` 和 `ListNode`，303

`ConvertAll` 方法，`Array` 类，104

类约束，297–298

转换字符串

`gcnew` 约束，300–301

与其他数据类型，85–86

使用约束的泛型类型，296–304

复制构造函数

保证运算符的存在，316

参数，55

接口约束，296–297

引用类型，63，121

多重约束，303–304

将跟踪引用与，55

引用类型约束，303

值类型，121

值类型约束，301–303

构造类型，289

**384**

■索引

`Copy` 方法，`Array` 类，102，104

调试

复制数组，104

将 `Object` 显示为字符串，45

复制字符串，76

调用约定的声明说明符，348

`CopyTo` 方法，`Array` 类，104

`clr:pure` 模式，31

`cout`，与 `String` 类一起使用，91

可用的编译模式，363

`CreateDomain` 方法，`AppDomain`

将原生类编译为 DLL，325

类，284

双重 thunk，348

深拷贝，字符串，76

`CreateInstance` 方法

Scrabble 游戏，127

`Activator` 类，280

默认索引属性

`AppDomain` 类，284

类中的数组，108

`Array` 类，104

跨语言互操作性，319–322

使用集合作为后备属性的，180

符合 CLS 的语言特性，321

定义/使用，178

在 C# 中使用包装的全局函数，320

`delegate` 关键字，356

在 C++ 中创建接口，320

委托，23–26，184–190

描述，317

分配给静态方法，25

纯模式和安全模式，319

异步委托，188–190

在 Visual Basic 中使用接口，320

创建委托类型，23

包装全局函数，319

自定义 `add`/`remove`/`raise` 事件

CRT（C 运行时）库

方法，194

编译时使用，90

声明，25

可用的编译模式，362

声明事件和事件处理程序，191

安全变体，91

事件与，23，26

不使用 P/Invoke 使用原生库，329

挂钩和触发事件，26

CRT 文件指针，165

函数调用列表，184

C 风格强制转换，208，209，366

`MulticastDelegate` 类，184

CTS（通用类型系统），3–5

重载函数，184

聚合类型，12–14

引用非静态成员函数，25

基元类型，4，11–12

# 返回值

返回值`185`

`Current`属性，`CardEnumerator`类，`249`

语法，`368`

`Current`属性，`IEnumerator`，`79`

与`System::EventHandler`无关，`196`

■

将委托与属性访问器一起使用，`176`

# D

遍历调用列表，`186`，`187`

数据封送 *参见* 封送

`delete`命令

## 数据存储

类的析构与清理，`161`

引用类型与值类型比较，`118`

控制对象何时离开作用域

数据类型 *参见* 类型

作用域，`49`

不对托管对象调用`delete`，`52`

■索引

**385**

解引用句柄，`54`，`56`

`DllImport`特性

派生类

在C++/CLI中调用Win32函数，`322`

终结器，`232`

`CallingConvention`属性，`324`，`326`

初始化顺序，`227`，`228`

`CharSet`参数，`323`

在构造函数中使用虚函数，`229`，`230`

`EntryPoint`属性，`323`，`324`

`doc`编译器选项，`359`

派生函数，`228`

文档，XML，`359–362`

## 设计模式

域，应用程序，`283–284`

异步委托，`188`

双重`thunk`，`348`

使用析构函数和终结器的模式，`163`

`Double`类型，`11`

`DrawTile`方法，Scrabble游戏，`134`

## 析构函数

动态类型，`280`

`auto_gcroot`模板，`160`

`dynamic_cast`，`208`，`209`

# F

调用，`231`

C++/CLI中C++的替代方案，`18`

析构函数与终结器之间的调用，`168`

继承层次结构中的强制转换，`233`

类的析构与清理，`160–161`

语法，`365`

处理托管和非托管资源，`167`

动态加载的类型

继承，`231`

接口与，`255–257`

引用类型与值类型比较，`118`

# E

静态析构函数，`120`

## 元素

使用析构函数和终结器，`162`，`163`

`ConvertAll`方法，`Array`类，`104`

在托管类型中使用本机对象，`159`

数组中的删除和插入，`108`

使用`this`指针，`153`

`FindLast`方法，`Array`类，`104`

虚析构函数，`231`

`GetValue`方法，`Array`类，`105`

## 开发者平台

.NET开发者平台，`29–41`

字典，`308–309`

为输出文件指定编码，`87`

`Dictionary`类，`308`

`EndInvoke`方法，`Delegate`类，`188`

多重约束，`304`

## 入口点

指令，`using`，`37–38`

`main`方法，`8`，`9`，`364`

`Dispose`方法

托管入口点，`347–348`

类的析构与清理，`161`

本机入口点，`347–348`

控制对象何时离开作用域，`50`

不必要的上下文切换，`348`

使用`for each`遍历链表，`295`

`EntryPoint`属性，`DllImport`特性，`323`，`324`

`DivideByZeroException`，`260`

`enum class`，`17–18`，`111`

`DLL`，`6`

`Flags`特性，`113–114`

将本机类编译到其中，`324`

使用其进行格式化，`115`

生成，`39`

`Format`方法，`115`

在安全模式下调用本机函数，`322`

`safe_cast`，`18`

**386**

■索引

## Scrabble游戏

Scrabble游戏，`128`

描述，`127`

基础类型，`112`

事件接收器和发送器，`199–201`

`enum class`关键字，`357`，`365`

挂钩和触发，`26`

`enum struct`关键字，`357`

具有属性和事件的接口，`240`

## 枚举类型

介绍，`26`

转换，`112`

锁定`add`和`remove`访问器，`193`

枚举值，`114–116`

锁定`raise`方法，`193`

## 枚举器

提供自定义事件数据，`201`

更改集合，`249`

保留名称，`203`

`GetEnumerator`方法，`104`

语法，`369`

`IEnumerable`接口，`248–255`

类型，`26`

`IEnumerator`接口，`248–255`

使用`EventArgs`类，`201`

## 相等性

数组，`106–107`

`Events`类，`191`

`Equals`方法，`Array`类，`104`，`106`

`EventSender`类，`200`

`Equals`方法，`String`类，`76`

`example`标签，XML文档，`359`

错误处理，文件，`88`

`except`结构化异常，`348–351`

`Error`属性，`Console`类，`87`

## Exception类

创建自定义异常，`262–263`

来自本机代码的异常和错误，`InnerException`属性，`261`

`Message`属性，`260`

GC漏洞，`340`

`Source`属性，`260`

与Win32错误代码的互操作，`351–352`

`StackTrace`属性，`260`

吞没，`269`

异常表，`260`

## 事件处理程序

使用其属性，`261`

*另请参阅* 事件

## 异常处理

访问器方法，`191`，`193`

C++/CLI与经典C++的比较，`259`

为异常处理自定义方法，`191`

共存的C++和CLR异常

`event`关键字，`191`，`356`

处理，`353`

`EventArgs`类，`201`

指南，`268`

`EventHandler`类，`199`

处理哪些异常，`269`

`EventHandler`类型，`191`，`192`，`196`

`exception`标签，XML文档，`359`

`EventProcessor`类型，`196`

异常，`259–269`

`EventReceiver`类，`200`

`ArgumentException`，`309`

## 事件

级联，`261`

*另请参阅* 事件处理程序

符合CLS的替代方案，`321`

C++/CLI事件介绍，`191`

可用的编译模式，`363`

声明事件，`26`

创建自定义异常，`262–263`

声明事件和事件处理程序，`192`

异常规范特性，`268`

委托与事件，`23`，`26`

来自本机代码的异常和错误，`269`

■索引

**387**

构造函数中的异常，`265–266`

## File类

打开`StreamWriter`，`87`

与C++异常的互操作，`352–354`

## 终结器

调用，`232`

与COM `HRESULT`的互操作，`354`

析构函数与终结器之间的调用，`168`

与结构化异常的互操作，`348–351`

在终结器中关闭流，`168`

`InvalidCastException`，`210`

处理托管和非托管资源，`167`

`KeyNotFoundException`，`309`

终结器的陷阱，`170`

继承，`232–233`

属性，`260–262`

使用析构函数和终结器的模式，`163`

在`catch`块中重新抛出，`269`

终结器的陷阱，`168–170`

语法，`371`

语法，`367`

异常表，`260`

使用析构函数和终结器，`162`，`163`

抛出异常，`259`

在托管类型中使用本机对象，`159`

`Find`方法，`Array`类，`104`

在构造函数中抛出异常，`265`

使用`this`指针，`153`

抛出对象，而非异常，`266–269`

`finally`块，`263–264`

警告，`268`

清理代码，`269`

未处理的异常，`261`

`finally`关键字，`263`，`356`

包装非异常对象，`267`

`FindAll`方法，`Array`类，`104`

`ExecuteAssembly`方法，`AppDomain`类，`284`

`FindIndex`方法，`Array`类，`104`

索引

`Exists`方法，`Array`类，`104`

`FindLast`方法，`Array`类，`104`

`FindLastIndex`方法，`Array`类，`104`

显式删除，`49`

`FindWinner`方法，拼字游戏，`137`

显式接口实现，`371`

`Flags`属性，`Enum`类，`113–114`

`explicit`关键字，`206–208`

使用`Flags`属性进行枚举格式化，`115`

可用的编译模式，`363`

浮点控制，`362`

求幂运算符，`203`

`for each`关键字，`357`

表达式，编译器如何理解，`56`

`for each`语句，`10`，`364`

## 扩展

为C++/CLI启用标准扩展，`3`

泛型集合类，`290`

■F

`IEnumerable`接口，`248`，`249`

## f()函数签名

`70`

迭代字典集合，`309`

## 字段

使用`for each`进行迭代，`307`

`const`字段，`121`

使用`for each`遍历链表，`291`

`initonly`字段，`124–125`

使用`for each`遍历数组，`98`

文本字段，`121–124`

`ForEach`方法，`Array`类，`104`

属性与字段，`173`

格式字符，`114`，`115`

**388**

■索引

## Format方法

参数化函数，`285`

`Enum`类，`115`

向函数传递值/引用类型，`62`

`String`类，`81`，`82`

多态函数，`235`

拼字游戏，`129`

`sealed`修饰符，`221`

格式化字符串，`81–82`

特殊成员函数与继承，`225–233`

数字字符串格式化，`82–84`

`thunk`，`347`

`FreeHGlobal`方法，`Marshal`类，`347`

友元程序集，`39`

## 函数列表

*另请参阅* 方法列表

全局友元函数，`205`

`MessageBox`，`322`，`323`，`329`，`330`，`331`

友元函数和友元类，`203`

`pow`，`203`

FU（强制使用）编译器选项，`38`

`printf`，`90`，`91`

完全限定名称，`6`

`printf_s`，`91`

`FUNCSIG`宏，`325`

# 索引

## G
*另请参阅* `方法`

`gameBoard`数组，拼字游戏，131
向调用列表添加/移除函数，184
垃圾回收，1–2
异步委托，188
`auto_gcroot`模板，159
使用跟踪引用调用函数，54
类销毁与清理，161
在函数中更改值类型，65
使用`gcnew`创建托管对象，2
检查函数完成情况，189
终结器，161–170
将任何函数声明为抽象函数，219
GC漏洞错误，340
声明泛型函数，286
`gcroot`模板，159
委托，184
托管堆，2
派生函数，228
终结器的陷阱，168
显式指定要重写的函数，159
根，159
`GC`类
友元函数，203, 205
`Collect`方法，163
函数签名，70
GC空洞错误，340
接受句柄类型的函数，52
gc-左值，56–58
泛型函数，286–288
`gcnew`约束，300–301
全局函数，319
`gcnew`关键字，355
分别实现继承的函数，243
使用`gcnew`创建托管对象，2
实例函数，220
使用`gcnew`初始化数组，93
托管函数，362
不使用`gcnew`初始化数组，94
本机函数，327, 362
`gcnew`语法，364
重载函数，184
在泛型类型中使用`gcnew`，300
使用托管数组类型，15

`gcroot`模板
泛型，285–308
与`auto_gcroot`比较，342
*另请参阅* 泛型类型
在本机类型中包含句柄，342
声明泛型函数，286
`gcroot`语法，374
声明多个泛型参数，286
在本机类中使用托管类型，159
gc-右值，56–58
托管模板比较，309, 314

泛型类
C++/CLI中使用泛型的原因，285
`ArrayList`类，305–308
与模板比较，285
假设存在运算符，315
`Dictionary`类，308
使用泛型列表，110
泛型/非泛型容器类，304
使用集合类接口，305
使用泛型列表处理字符串，298
`KeyValuePair`类，309
`get`方法，*另请参阅* 属性访问器（`get`和`set`）
`gcnew`语法，372

## F
`GetAttributes`方法，`Type`类，280
使用引用类型或值类型，70
`GetCustomAttribute`方法，`Attribute`类，279
泛型集合类，290–295
`GetEnumerator`方法
泛型函数，286–288, 373
`Array`类，104
泛型接口，313, 314
`IEnumerable`接口，248
`generic`关键字，285, 355
使用`for each`遍历链表，295
泛型类型，27–28, 288–290
`GetHashCode`方法，`Array`类，104
*另请参阅* 泛型
`GetInvocationList`方法，`Delegate`类，187
类约束，297–298
`GetLastError`方法，`Marshal`类，351
编译器对泛型类型的限制，289
`GetLastWin32Error`方法，`Marshal`类，351
构造类型，289
`GetLength`方法，`Array`类，104
定义泛型`List`类，27
`GetLongLength`方法，`Array`类，104
`gcnew`约束，300–301
`GetLowerBound`方法，`Array`类，105
接口约束，296–297
`GetMembers`方法，`Type`类，280
遍历泛型集合，28
`GetMethods`方法，`Type`类，280
多个约束，303–304
`GetPlayStartPosition`方法，`Scrabble`游戏，141
参数，285–286
`GetPlayType`方法，`Scrabble`游戏，140
使用泛型`List`作为属性的引用类，27
`GetTilesForPlay`方法，`Scrabble`游戏，141
引用类型约束，303
`GetType`方法，`Array`类，105
引用/值类型作为类型参数，298–300
`GetType`方法，`Type`类，280
将未知类型视为句柄，299
`GetTypes`方法，`Assembly`类，279
类型安全，289
`GetUpperBound`方法，`Array`类，105
使用约束，296–304
`GetValue`方法，`Array`类，105
`gcnew`语法，363
`GetWorkingTiles`方法，`Scrabble`游戏，145

`GlobalFree`方法，347

## H
句柄
抽象类，220
数组地址，93
在本机类型中包含句柄，342
`auto_handle`模板，58–60
使用两个句柄符号，10
访问引用类型，4
Scrabble游戏中句柄数组，127
`auto_gcroot`模板，58–60
C++/CLI异常，259
C++/CLI栈语义，68
`const_cast`，209
脱字符 (`^`) 字符，7
解引用句柄，54
接受句柄类型的函数，52
gc左值和gc右值，56
泛型类型，27
来自本机代码的异常和错误，269
持有本机操作系统句柄的值，323
引用类型的对象语义，43
使用`^%`通过间接方式传递句柄，54
在C++/CLI中通过引用传递对象，62
将值类型作为句柄传递，68–70
将堆上的对象视为栈上对象的陷阱，52
返回值，73
在本机类中使用托管对象，342
`get`方法
使用`new`或`malloc`创建本机对象，2
在栈或堆上声明变量，47–52
堆压缩，2
堆对象生命周期，48
托管堆，2
本机堆，2
使用`%`创建指向对象的句柄，66
将堆上的对象视为栈上对象，50
辅助类，Scrabble游戏，127
HRESULT错误码
与COM `HRESULT`的互操作，354
`HWnd`类
非托管资源的包装类
需要句柄的方法，52
资源，163
使用索引，22，177–184
使用集合作为后备存储的属性，180
`Chars`索引属性，76
默认索引属性，108，178
使用多个索引，182

## I
`IAddition`接口，316
`IAsyncResult`接口，189
`IComparable`接口，246–248
`CompareTo`方法，246
比较字符串，80，81
指针比较，2
对数组排序，105

`IConvertible`接口，85
`in`关键字，356
标识符，作为关键字，357
`In`属性，`Console`类，87

`IDisposable`接口
类的析构与清理，161
`Dispose`方法，295

`IEnumerable`接口，248–255
更改集合，249
枚举扑克牌，249
`for each`语句，248，249
泛型集合类，290

`IEnumerator`接口，248–255
`Current`属性，79
枚举扑克牌，249
泛型集合类，290
使用索引迭代，307
`for each`语句，248，249

`IndexOutOfRangeException`，260
超出数组末尾，99

间接方式
使用`^%`通过间接方式传递句柄，54
间接运算符，108

继承，211–234
抽象类，219–220
接口比较，220
特性，271
C++/CLI与经典C++，211，212
构造函数，226–228
初始化顺序，227
虚函数，228–230
析构函数，231
终结器，232–233
`implements`关键字，235
分别实现继承的函数
接口类，19
COM库，37
接口继承，238
多重继承，211
私有继承和保护继承，212
引用类型，4
密封类，220–222
`Include`指令，6
`include`标签，XML文档，359
`Index`属性，108，178
`Index`方法，`Array`类，105
`IndexOf`方法，`Array`类，105
`IJW`（它就能工作），317
`IL`（中间语言）
CIL，3
架构依赖性与64位编程，32
引言，319
`ILDasm`（中间语言反汇编器），34–37
`IList`泛型包装类
`AsReadOnly`方法，`Array`类，104
`IList`接口
`Array`类，103
使用`for each`和索引迭代，308
捕获无效的强制转换异常，307

`Import`指令
COM互操作，328
可用的编译模式，362
纯模式，31

`in`关键字，356
`Index`属性，108，178
索引属性，22，177–184
使用集合作为后备存储的属性，180
`Chars`索引属性，76
默认索引属性，108，178
使用多个索引，182
索引
代码替换，81
`FindIndex`方法，104
String类实现，79
`FindLastIndex`方法，104
使用`for each`遍历链表，295
`GetLowerBound`方法，105
`GetUpperBound`方法，105
`IEnumerator`接口，248–255
`Current`属性，79
使用索引迭代，307
`LastIndexOf`方法，105
`IndexOf`方法，`Array`类，105

`IndexOutOfRangeException`，260
超出数组末尾，99

间接方式
使用`^%`通过间接方式传递句柄，54
间接运算符，108

继承，211–234
抽象类，219–220
接口比较，220
特性，271
C++/CLI与经典C++，211，212
构造函数，226–228
初始化顺序，227
虚函数，228–230
析构函数，231
终结器，232–233
`implements`关键字，235
分别实现继承的函数
接口类，19
COM库，37
接口继承，238
多重继承，211
私有继承和保护继承，212
引用类型，4
密封类，220–222

基元类型，45
私有继承和保护继承，212
引用类型与值类型比较，118
引用类型，4
密封类，220–222
`Console`类，86–87
读写文件，87–89
读写字符串，89–90
`StreamReader`类，87–89
`StreamWriter`类，87–89

# 特殊成员函数与字符串类型

## 值类型与字符串类
特殊成员函数与，225–233

`String`类，90–92

值类，117

`StringReader`类，89–90

值类型，4，212

`StringWriter`类，89–90

## 虚属性与实例函数
虚属性，222–225

实例函数，220

## 继承层次结构与类型转换
继承层次结构

`Int16`/`Int32`/`Int64`类型，11

类型转换，233–234

## 整数与装箱
整数

跨语言互操作，317

装箱整数类型，45

## 名称冲突与关键字
名称冲突，212–219

将`Object`拆箱为整数，46

`new`关键字，214–215

`interface class`关键字，357，365

`override`关键字，215–219

## 接口类类型与接口
接口类类型，12

`Inherited`属性，279

接口类，19–20

## 初始化
初始化

构造函数初始化顺序，227

动态加载的类型，255

使用属性初始化特性，278

接口名称冲突，242

初始化静态`initonly`字段，125

接口实现，371

托管类型，118

接口继承模型，241

静态构造函数，119

`interface`关键字，236

静态初始化，119

`interface struct`关键字，357

`TypeInitializationException`，260

## 接口
接口，235–257

`Initialize`方法，`Array`类，105

与抽象类的比较，220, 235–236

初始化数组，93–95

访问控制，236

初始化数组的一部分，96

在公共接口中使用模板类型的程序集，311

`initonly`字段，124–125

初始化静态`initonly`字段，125

符合`CLS`的替代方案，321

常量值的新类型，118

在`C++`中创建接口，320

拼字游戏，131

声明，236–237

语法，367

声明与实现，236

`initonly`关键字，356

声明泛型接口，313

内联程序集，纯模式，31

为模板声明泛型接口，313

`InnerException`属性，`Exception`类，261

定义与实现，19

`InnerObject`属性，309

动态加载的类型与，255–257

## 输入/输出
输入/输出，86–92

基本`I/O`函数，86

## 索引与实现
■索引

`393`

分别实现继承的函数，243

`internal`关键字，356

实现多个接口，236

`internal`修饰符，156, 157

## 互操作性
互操作性（`interop`），317–354

`implements`关键字，235

接口约束，296–297

编译模式的选择，322

接口继承，238

`COM`互操作，318, 328–329

接口与访问控制，244

跨语言互操作，317, 319–322

实现其他接口的接口，237–239

内部指针，339–340

具有属性和事件的接口，240

与`C++`异常的互操作，352–354

具有静态字段和方法的接口，245

与`COM HRESULT`的互操作，354

接口中的字面量，246

与其他`.NET`语言的互操作，319–322

成员，236

与结构化异常的互操作，348–351

实现接口方法的方法，236

与`Win32`错误代码的互操作，351–352

多重继承，235

`IntPtr`结构体，323

接口的，211

在安全模式下调用本机函数，322

名称冲突，240–243

托管入口点，347–348

消除歧义，241, 242

托管模板与泛型的比较，316

分别实现继承的函数，243

`Marshal`类，328

对象类型，235

本机`C++`代码，317

引用类型与值类型的比较，118

本机入口点，347–348

使用集合类接口，305

`Out`属性，272

使用泛型接口代替模板，314

固定指针（`pin_ptr`），340–341

在`Visual Basic`中使用，320

`P/Invoke`，317

使用`new`实现接口方法，238

纯/安全模式，272

将本机库重新编译为托管代码，332–339

使用私有方法实现，244

互操作的类型，317–319

内部指针，155, 339–340, 373

使用`C++`源代码，318

赋值给，339

在本机类中使用托管对象，342–343

可用的编译模式，363

使用`P/Invoke`调用本机库，322–328

转换为固定指针，156

使用内部指针遍历数组，99

不使用`P/Invoke`调用本机库，329–332

在托管类型中使用本机对象，343–347

## 索引（续）
**394**

■索引

`IntPtr`结构体

`for each`，357

在`C++/CLI`中调用`Win32`函数，323

`gcnew`，355

`ToPointer`方法，347

`generic`，285, 355

内建函数，纯模式，31

`implements`，235

`InvalidCastException`，208, 210, 260

`in`，356

继承层次结构中的类型转换，233

`initonly`，356

泛型/非泛型容器类，304

`interface`，236

捕获无效的类型转换异常，306

`interface class`，357

`InvalidOperationException`，249

`interface struct`，357

不变性，7

`internal`，356

调用列表，184, 186

`literal`，356

`Invoke`方法，委托，184

`new`，214–215

`InvokeMember`方法，`Type`类，280

`nullptr`，355

`IOException`类型，88

`override`，215–219, 356

`iostreams`库，211

`private`，156

“`is-a`”关系，235

`property`，356

同位素数量，12

`public`，156

同位素，181

`ref`，7

迭代器，遍历数组，97

`ref class`，309, 357

■

`ref struct`，357

**J**

`sealed`，356

`Java`

`static`，122

接口继承模型，241

`struct`，357

`JIT`（即时）编译器，3

模板，309

■**K**

`typename`，285

`KeyNotFoundException`，309

`value class`，357

`KeyValuePair`类，309

`value struct`，357

关键字，355, 356, 357

`virtual`，222

空白分隔关键字，7, 357

`where`，356

关键字列表

■

`abstract`，219, 356

**L**

`LastIndexOf`方法，`Array`类，105

基于，363

后期绑定

类，285

通过反射处理未识别的

委托，356

类型，282

`enum class`，357

`LD`编译器选项

`enum struct`，357

生成`DLL`，39

`event`，356

引用类，14

`explicit`，206

`finally`，263, 356

## 索引（续）
■索引

**395**

## 长度与常量
长度，数组

定义静态常量和，123

`GetLength`方法，104

初始化字面量，121

`GetLongLength`方法，104

新型常量值，118

`LongLength`属性，103

拼字游戏，130, 132

`Length`属性，`Array`类，95, 103

`static`关键字，122

## 库
库

语法，367

抽象类与接口的比较，

`literal`关键字，356

220, 236

字面值

`clr:pure`模式，31

接口中的字面量，246

混合本机库和托管库，92

字符串字面量，76

将本机库重新编译为托管

视为对象处理，46

代码，332–339

`LN`编译器选项，33

通过`P/Invoke`使用本机库，

`Load`方法，`AppDomain`类，284

322–328

`LoadFrom`方法，`Assembly`类，279

不使用`P/Invoke`使用本机库，

329–332

`lock`类，374

`link.exe` *参见* 链接器

## 链表
链表

使用`for each`遍历，291

自定义事件方法，194

`linker`

描述，196

使用与`EventHandler`无关的

`p`

程序集链接器，40

委托，197

`er`

`lock`模板，`msclr\lock.h`，193

索引

`CLR`编程，40

`LongLength`属性，`Array`类，103

`.apre`

命令行选项，40

遍历字符串，78

`ss.co`

`link.exe`，40

`LPCWSTR`参数，331

传统链接器，40

左值

不使用`P/Invoke`使用本机库，330

`m`

涉及属性的链式表达式，174

`List`类

`gc`-左值和，56

定义泛型`List`类，27

编译器如何理解表达式，56

使用`for each`和索引迭代，307

`list`标签，`XML`文档，359

■**M**

`ListEnumerator`类

`main`方法，8, 9, 364

使用`for each`遍历链表，295

`malloc`语句，2

列表

托管

拼字游戏，127

本书中术语的使用，2

对字符串使用泛型列表，298

## 托管数组类型
托管数组类型，92–110

字面量字段，121–124

访问元素，93

访问，122

数组相等性，106–107

编译时常量，123

`ArrayList`类，108–110

编译静态常量和，123

声明，121

## 索引（续）
**396**

■索引

## 托管数组
数组作为参数，101–102

## 托管函数/头文件
托管函数/头文件

类中的数组，108

可用的编译模式，362

复制数组，102–103

## 托管堆
托管堆，2

声明，92

`gc`-左值和`gc`-右值，56

初始化，93–95

本机数组与托管数组的比较，

介绍，9

100, 101

托管数组类成员，103–106

## 托管对象
托管对象

本机数组比较，100–101

遍历数组，97–100

不要对其调用`delete`，52

终结器的陷阱，168, 170

参数数组，107–108

在本机类中使用，342–343

语法，364

## 托管资源
托管资源，处理，164

使用，14

## 托管字符串类型
托管字符串类型

作为函数参数使用，102

在`C++/CLI`中调用`Win32`函数，323

## 托管基类
托管基类，228, 229

## 托管模板
托管模板，309–316

# 托管 C++

* 在公共接口中使用程序集，311
* 本书中术语的使用，2
* 假设存在运算符，315

## 托管类

* 保证存在运算符的约束，316
* `const` 字段，121
* 为声明泛型接口，313
* 复制构造函数，55
* 泛型比较，309, 314
* 字面量字段，121–124
* 跨程序集边界传递类类型，311
* 多重继承，211
* 使用原因，314
* 初始化顺序，227
* `ref class` 模板，310
* 在托管类中使用 Win32 函数，331
    * 语法，372

## 托管代码

* 使用泛型接口替代，314
* 托管函数的调用约定，347
* 从另一个程序集使用模板，314
* 上下文切换，327
* 在另一个程序集中使用模板，312
* 在本机代码和托管代码之间封送类型，327
* 对不同类型使用模板，310
* 将本机库重新编译为，332–339
    * 使用 `#pragma managed/unmanaged`，338

## 托管类型

* 对使用栈引用类型，52
* 可用的编译模式，第 362 页
* 语义，第 47–48 页
* 构造函数，第 118 页
* 托管派生类，第 228、230 页
* 转换运算符，第 206–210 页
* 托管入口点，第 347–348 页
* 统一类型系统的影响，第 44–45 页
* 本机函数，第 327 页
* 初始化，第 118 页

## 托管扩展语法

* Visual 引言，第 1 页
* C++ 2005，第 32 页
* 托管模板，第 311 页

## # 索引

**397**

* 引用类型，第 4 页
* `MessageBox` 函数，第 322、323、329、330、331 页
* 引用类型或值类型，第 4 页
* `MessageBoxClass`
    * 本书中术语的使用，第 4 页
    * 创建本机 `MessageBoxClass`，第 332 页
    * 使用托管数组类型，第 15 页
    * 使用来自 C# 程序集的包装器，第 337 页
    * 在本机类中使用，第 159–160 页
    * 包装，第 334、335 页
    * 在其中使用本机对象，第 157–159、343–347 页
* 消息
* 值类型，第 4 页
* `Obsolete` 特性，第 272 页
* 清单，程序集，第 33–37 页
* 元数据
    * `Marshal` 类，第 328 页
    * 以编程方式访问，第 279 页
    * `FreeHGlobal` 方法，第 347 页
    * 程序集，第 33 页
    * `GetLastError` 方法，第 351 页
    * 描述，第 270 页
    * `GetLastWin32Error` 方法，第 351 页
    * 使用 `ILDasm.exe` 查看，第 34–37 页
    * `StringToHGlobalUni` 方法，第 347 页
* 方法
    * 在托管类型中使用本机对象，第 158 页
    * 另请参阅 `函数`
* `MarshalAs` 特性，第 328 页
* 抽象类与接口的比较，220、236
* 抽象方法，第 370 页
* 字符、字符串和结构类型，第 327 页
* `accessor (get/set)` 事件方法，第 191、193、203 页
* 数据封送处理，第 327–328 页
* `accessor (add/remove)` 属性方法，第 173–177 页
* 描述，第 159、318 页
* 在本机代码和托管代码之间封送类型，第 327 页
* 原始类型，第 327 页
* 常量正确性，第 126 页
* 将 `cout` 与 `String` 类一起使用，第 91 页
* 接口继承，第 238 页
* 具有静态字段的接口，第 245 页
* 接口名称冲突，第 240 页
* 成员
    * 实现接口方法的方法，第 236 页
    * 需要句柄的方法，第 52 页
    * 私有方法，第 244 页
    * 密封方法，第 370 页
    * 静态方法，第 245、280 页
    * 使用 `new` 实现接口方法，第 238 页
    * 虚方法，第 215–219、236、322 页
* 内存
    * 使用 `new` 或 `malloc` 创建本机对象，第 2 页
    * 具有成员的值类型，第 8 页
    * 定义特殊成员函数的值类型，第 15 页
    * 密封修饰符，第 220 页
    * 托管/本机堆，第 2 页
    * `Scrabble` 游戏功能的内存布局，第 128 页
    * 特殊成员函数和继承，第 225–233 页
* 方法列表
    * 另请参阅 `函数列表`
* `OutOfMemoryException`，第 260 页
* `add`，事件处理程序，第 191、193 页
* `Message` 属性，`Exception` 类，第 260 页
* `AsReadOnly`，`Array` 类，第 104 页
* `BeginInvoke`，`Delegate` 类，第 188、189 页
* `BinarySearch`，`Array` 类，第 104、105 页

**398**

## # 索引

* `Clear`，`Array` 类，第 104 页
* `GetLastError`，`Marshal` 类，第 351 页
* `Clone`，`Array` 类，第 104 页
* `GetLastWin32Error`，`Marshal` 类，第 351 页
* `Collect`，`GC` 类，第 163、170 页
* `GetLength`，`Array` 类，第 104 页
* `Combine`，`Delegate` 类，第 186 页
* `GetLongLength`，`Array` 类，第 104 页
* `Compare`，`String` 类，第 80、81 页
* `GetLowerBound`，`Array` 类，第 105 页
* `CompareOrdinal`，`String` 类，第 81 页
* `GetMembers`，`Type` 类，第 280 页
* `CompareTo`，`String` 类，第 80、81 页
* `Gets`，`Type` 类，第 280 页
* `CompareTo`，`IComparable` 接口，第 246 页
* `GetType`，`Array` 类，第 105 页
* `Concat`，`String` 类，第 76 页
* `GetType`，`Type` 类，第 280 页
* `ConstrainedCopy`，`Array` 类，第 104 页
* `GetTypes`，`Assembly` 类，第 279 页
* `ConvertAll`，`Array` 类，第 104 页
* `GetUpperBound`，`Array` 类，第 105 页
* `Copy`，`Array` 类，第 102、104 页
* `GetValue`，`Array` 类，第 105 页
* `CopyTo`，`Array` 类，第 104 页
* `GlobalFree`，第 347 页
* `CreateDomain`，`AppDomain` 类，第 284 页
* `IndexOf`，`Array` 类，第 105 页
* `CreateInstance`，`Activator` 类，第 280 页
* `Initialize`，`Array` 类，第 105 页
* `CreateInstance`，`AppDomain` 类，第 284 页
* `Invoke`，第 184 页
* `CreateInstance`，`Array` 类，第 104 页
* `InvokeMember`，`Type` 类，第 280 页
* `Dispose`，第 50 页
* `LastIndexOf`，`Array` 类，第 105 页
* `EndInvoke`，`Delegate` 类，第 188 页
* `Load`，`AppDomain` 类，第 284 页
* `Equals`，`Array` 类，第 104、106 页
* `LoadFrom`，`Assembly` 类，第 279 页
* `Equals`，`String` 类，第 76 页
* `main`，第 8、9、364 页
* `ExecuteAssembly`，`AppDomain` 类，第 284 页
* `raise`，事件，第 191 页
* `Exists`，`Array` 类，第 104 页
* `RaiseExitEvent`/`RaiseStartEvent`，第 191、195、198 页
* `Find`，`Array` 类，第 104 页
* `Read`，`StreamReader` 类，第 87 页
* `FindAll`，`Array` 类，第 104 页
* `ReadLine`，`StreamReader` 类，第 87 页
* `FindIndex`，`Array` 类，第 104 页
* `ReadLine`，`Console` 类，第 87 页
* `FindLast`，`Array` 类，第 104 页
* `Remove`，第 186 页
* `FindLastIndex`，`Array` 类，第 104 页
* `remove`，事件处理程序，第 191、193 页
* `ForEach`，`Array` 类，第 104 页
* `Format`，`Enum` 类，第 115 页
* `Resize`，`Array` 类，第 105 页
* `Format`，`String` 类，第 81、82 页
* `Reverse`，`Array` 类，第 105 页
* `FreeHGlobal`，`Marshal` 类，第 347 页
* `set`，属性，第 22、173–177、203 页
* `get`，属性，第 22、173–177、203 页
* `SetValue`，`Array` 类，第 105 页
* `GetAttributes`，`Type` 类，第 280 页
* `Sort`，`Array` 类，第 105 页
* `GetCustomAttribute`，`Attribute` 类，第 279 页
* `StringToHGlobalUni`，`Marshal` 类，第 347 页
* `GetEnumerator`，`Array` 类，第 104 页
* `ToCharArray`，`String` 类，第 77、78 页
* `GetEnumerator`，`IEnumerable` 接口，第 248 页
* `ToPointer`，`IntPtr` 结构，第 347 页
* `GetHashCode`，`Array` 类，第 104 页
* `ToString`，`Array` 类，第 105 页
* `GetInvocationList`，`Delegate` 类，第 187 页
* `ToString`，`String` 类，第 80 页

## # 索引

**399**

* `ToXyz` 方法，第 85 页
* MSIL *参见* IL
* `TrueForAll`，`Array` 类，第 105 页
* 多播委托，第 184 页
* `UseData`，第 170 页
* 自定义 `add`/`remove`/`raise` 事件方法，第 194 页
* `Write`，`Console` 类，第 86 页

Write、`StreamWriter`类，87

`MulticastDelegate`类，184

`WriteLine`，`Console`类，81，86

多文件程序集，41

`WriteLine`，`StreamWriter`类，87

多重继承，211

MFC（Microsoft基础类库）

接口，235

clr:pure模式，31

N

可用的编译模式，362

名称冲突

内存映射，191

继承层次结构，212–219

混合模式，31

接口，240–243

*参见* `pure`模式；`safe`模式

本机

体系结构依赖性与64位

本书中术语的使用，2

编程，32

本机数组，100–101

检测CLR编译，358

本机基类，227，229

可用的特性，362

本机类

`IJW`（It Just Works），317

编译为DLL，324

互操作性，317

析构函数与继承，231

使用C++源代码，318

初始化顺序，227

引用类，14

索引

在本机类型中使用托管对象，342–343

使用本机库而不使用P/Invoke，

在托管类型中使用，159–160

329，330

本机代码

Visual C++ 2005，3，31

符合CLS的替代方案，321

不支持混合类型，14

来自本机代码的异常和错误，269

修饰符

互操作性，317

`abstract`修饰符，220

在`safe`模式下调用，322

可访问性修饰符，37，156，157

`as_friend`修饰符，39

在托管代码与本机代码之间封送类型

`internal`修饰符，156，157

和，327

`override`修饰符，222

`P/Invoke`了解目标函数的调用约定，324

纯模式，31

`private`修饰符，157

使用`#pragma managed/unmanaged`，338

`protected`修饰符，157

包装从本机代码抛出的本机类型，352

`public`修饰符，157

本机派生类，227，229

`sealed`修饰符，220

本机入口点，347–348

模块属性，276–277

本机导出，纯模式，31

模块，33

本机函数，327，362

`msclr`命名空间，159

本机头文件，362

`lock`模板，193

本机堆

`mscorlib.dll`，37，38

使用`new`创建本机对象，2

400

索引

本机库

`nullptr`关键字，355，364

创建本机`MessageBoxClass`，332

`nullptr`值

重新编译为托管代码，332–339

继承层次结构中的强制转换，233

不使用P/Invoke使用，329–332

`dynamic_cast`，209

引用类型的对象语义，43

本机模式，32，322

`NullReferenceException`，260

引用类型的对象语义，43

可用的特性，362

数字字符串格式化，82–84

本机对象/类型，1

O

可用的编译模式，362

混淆名称，325，327

在本机类型中包含句柄，342

`Object`类型

使用`new`或`malloc`创建，2

调试工具，45

不支持混合类型，14

将`Object`显示为字符串，45

在托管类型中使用，157–159，343–347

统一类型系统的影响，44

本机指针，封装，344

公共方法，44

本机资源 *参见* 非托管资源

将`Object`拆箱为整数，46

导航数组，97–100

统一类型系统，3

内部指针，99

值类型转换为`Object`，46

使用`for each`遍历数组，98

对象类型

使用内部指针遍历

接口，235

数组，99

返回值，70

使用迭代器遍历数组，97

对象

`NDP`（.NET开发人员平台），29–41

抽象类与接口

使用Visual C++ 2005定位，29

比较，235

`.NET Framework`，5

集合拥有和删除，302

可用的编译模式，362

本机数组与托管数组比较，101

容器类型，304

孤立对象，43

`.NET`语言

运行时查询对象属性，279

与其他互操作，319–322

抛出对象，而非异常，266–269

`.NET`模块，33

警告，268

`new`关键字，214–215

将堆上的对象视为栈上的对象处理，50

密封类，221

包装非异常对象，267

在虚函数上使用，214–215

`Obsolete`特性，271–272

用于实现接口方法，238

`oldSyntax`选项 *参见* `managed`

扩展语法

`new`语句，2

`OnExit`事件处理程序，195，198

`NOASSEMBLY`链接器选项，33

`OnStart`事件处理程序，195，198

运算符重载，203–210

`NonSerialized`特性，273

符合CLS的替代方案，322

索引

401

运算符

重写

`%`运算符，52–53

重写基本属性，222

`&`（取地址）运算符，52，60

使用`new`关键字重写

`*`运算符，54

重写，214

`+`运算符，79，80，205

P

`+=`运算符，22，184，194

`para`标签，XML文档，360

`-=`运算符，22，184，185

`param`标签，XML文档，360

加法运算符，79，80

参数数组，107–108

取地址运算符（`&`），52

参数化，309

赋值运算符（`=`），43

参数化函数，285

转换运算符，206–210

参数化类型，12，27

描述，127

模板与泛型比较，285

幂运算符，203

在程序集公共类和

友元运算符，205

方法中使用，312

间接寻址运算符，108

参数

优先级和求值，203

数组作为参数，101–102

作用域运算符（`::`），38

特性参数，271

静态运算符，203–206

在C++中按引用传递，62

字符串运算符，79–80

跟踪引用运算符（`%`），66

序数

在C++中按引用传递对象，62

索引

`CompareOrdinal`方法，81

传递，60–70

孤立对象，43

函数签名表，70

`Out`特性，272–273

`Out`属性，`Console`类，87

在C++中按引用传递指针，62

`OutOfMemoryException`，260，265，268

按值传递引用类型，63–64

输出文件，指定编码，87

将值类型作为句柄传递，68–70

`OverflowException`，260

按引用传递值类型，65–66

重载函数，184

指定仅输出参数，272

重载，运算符，203–210

使用泛型数组作为，287

`override`关键字，215–219

`paramref`标签，XML文档，360

描述，356

`Pass`方法，Scrabble游戏，138

显式指定要重写的函数，217

传递参数，60–70

密封类，221

在C++中按引用传递，62

在虚方法上使用，215–219

在C++中按值和按引用传递，60

用于实现虚函数，216

使用`^%`间接寻址按引用传递句柄，54

`override`修饰符，222

在C++/CLI中按引用传递对象，62

402

索引

在C++中按引用传递指针，62

平台

按值传递引用类型，63–64

.NET开发者平台，29–41

`Play`方法，Scrabble游戏，136

将值类型作为句柄传递，68–70

`Player`结构体，Scrabble游戏，130

按引用传递值类型，65–66

`PlayerMove`方法，Scrabble游戏，146

函数签名表，70

`players`数组，Scrabble游戏，131

临时句柄，66–68

模式 *参见* 设计模式

扑克牌，枚举，249

性能

`PlayType`类，Scrabble游戏，129

异常规范特性，268

`point_values`数组，Scrabble游戏，129

泛型集合类，290

指针

隐式装箱和拆箱，46

符合CLS的替代方案，321

`permission`标签，XML文档，360

`const_cast`，209

钉住指针（`pin_ptr`），155，340–341

危险的C函数，61

将内部指针转换为，156

解引用，54

语法，373

`dynamic_cast`，208

将`cout`与`String`类一起使用，91

封装本机指针，344

在托管类中使用Win32函数，

句柄比较，2

保存本机OS指针的值，323

`P/Invoke`，317

内部指针，339–340

在C++/CLI中调用Win32函数，323

`CallingConvention`属性，`DllImport`

`IntPtr`结构体，323

特性，326

本机数组与托管数组比较，101

`CharSet`参数，323

导航数组，97

可用的编译模式，362

将本机类编译为DLL，324

使用内部指针导航数组

数据封送，327–328

指针，99

C++中的按引用传递，62

保存本机操作系统值的

固定指针（`pin_ptr`），91，340–341

句柄/指针，323

`PtrToStringChars`，91

在安全模式下调用本机函数

安全模式，330

模式，322

`static_cast`，208

了解目标函数的调用约定

函数，324

`this`指针，153–156

# 使用 DllImport 特性的 EntryPoint

在 C 语言中使用双重指针，62

属性，324

在托管类型中使用本机对象，159

使用本机库，322–328

多态函数，235

不使用本机库，329–332

`pow` 函数，203

占位符

`#pragma managed`，338

代码替换，81

`#pragma pack`，363

类型参数标识符，286

`#pragma unmanaged`，338

平台调用 *参见* `P/Invoke`

可用的编译模式，363

■索引

**403**

优先级

描述，127

运算符重载，203

定义属性的不同方式，22

`PreGame` 方法，Scrabble 游戏，135

`Exception` 类，260–262

基本类型

索引属性，22, 177–184

隐式装箱和拆箱，45–47

使用特性初始化，278

继承，45

具有属性和事件的接口，240

介绍，11–12

介绍，21–22

封送，327

重写基本属性，222

同义词，4

只读属性，22, 176

`PrintBoard` 方法，Scrabble 游戏，133

将引用类用作泛型 `List`，27

`printf` 函数

保留名称，203

使用 CRT 或安全模式编译，90

标量属性，22

CRT 函数的安全变体，91

静态属性，177

Fin

`printf_s` 函数

语法，368

d it f

CRT 函数的安全变体，91

普通属性，22

ast

`PrintPlayerTiles` 方法，Scrabble 游戏，130

将委托与属性访问器一起使用，176

er at

`PrintScores` 方法，Scrabble 游戏，133

虚拟属性，222–225

http://su

私有继承，212

只写属性，183

`private` 关键字，156

属性列表

使用，37

`AllowMultiple`，279

per

私有方法

`AttributeTargets`，279

索引

使用实现接口，244

`CallingConvention`，324, 326

.apre

私有修饰符，157

`Current`，79, 249

ss.co

处理器架构依赖性，32

`EntryPoint`，323, 324

程序名称，10

`Error`，87

m

属性，173–177

`In`，87

访问器（`get` 和 `set`）方法，173

`Inherited`，279

特性属性，279

`InnerException`，261

链式表达式，174

`InnerObject`，309

符合 CLS 的替代方案，321

`Length`，95, 103

复合赋值运算符，22

`LongLength`，103

计算属性值，174

`Message`，260

声明，173

`Out`，87

默认索引属性

`Rank`，103

类中的数组，108

`Source`，260

使用集合支持属性，180

`StackTrace`，260

定义/使用，178

`SyncRoot`，103

在类外部定义属性访问器

`property` 关键字，356

类，176

受保护访问控制说明符，156, 183

**404**

■索引

受保护修饰符，157

`Read` 方法，`StreamReader` 类，87

公共类，39

`ReadLine` 方法，`StreamReader` 类，87

`public` 关键字

`ReadLine` 方法，`Console` 类，87

缺失，19

只读属性，22, 176

受保护的公共访问控制

接收器，`EventReceiver` 类，200

说明符，156

`RecordPlay` 方法，Scrabble 游戏，144

引用程序集，39

`ref` 类 *参见* 引用类

使用，37

`ref class` 关键字，309, 357

公共修饰符，157

`ref` 类模板，310

纯模式，30–31

`ref` 类类型，12

*另请参阅* 混合模式；安全模式

`ref` 关键字，7

架构依赖性和 64 位

`ref struct` 关键字，12, 357

编程，32

引用类

可用功能，362

构造函数继承，226

互操作性，272

介绍，7, 14–15

跨语言互操作性，319

托管引用类，1

在托管类型中使用本机对象，159

不支持混合类型，14

不使用 `P/Invoke` 使用本机库，

`ref` 类，1, 14

329, 330

引用类型约束，303

Visual C++ 2005，30–31

Scrabble 游戏，127

■**R**

语法，365

放射性衰变程序，13

将泛型 `List` 用作属性，27

RAII（资源获取即

使用托管数组类型，14

初始化），160

引用语义，4

`raise` 方法，事件

引用类型

自定义，191、193、194、195

访问，4

声明事件和事件处理程序，193

作为类型参数，298–300

锁定，193

`auto_handle` 模板，58

事件的保留名称 (`raise_E`)，203

C++/CLI 堆栈语义，66

使用与 `EventHandler` 无关的委托，

集合的拥有与删除

197、198

对象，302

`RaiseExitEvent`/`RaiseStartEvent` 方法

`const_cast`，209

自定义事件方法，195

复制构造函数，63、121

声明事件和事件处理程序，191

默认构造函数，118

使用与 `EventHandler` 无关的委托

解引用句柄，54

`EventHandler`，198

显式指定隐式基类

`Rank` 属性，`Array` 类，103

类，237

秩，数组，93

句柄，5

本机数组与托管数组的比较，

`Hello` 类，6、8

100、101

继承，4、211

■索 引

**405**

接口，211

保留名称，事件和属性，203

介绍，4

`Resize` 方法，`Array` 类，105

对象语义，43

资源，程序集和，41

作为引用传递，4

返回值

在 C++/CLI 中按引用传递对象，62

委托，185

按值传递引用类型，63–64

注意事项，70–73

传递给函数，62

`returns` 标签，XML 文档，360

按引用传递值类型，69

`Reverse` 方法，`Array` 类，105

终结器的陷阱，168

根，159

引用类型约束，303

运行时灵活性

返回值，70

托管模板与泛型比较，316

`RuntimeWrappedException` 对象

抛出对象，而非异常，267

使用带有堆栈语义的引用类型，47–52

右值

与值类型比较，117

涉及属性的链式表达式，174

引用程序集

gc-右值和，56

`using` 指令，37

编译器如何理解表达式，56

反射，279–283

可用于编译的模式，362

接口和动态加载的类型，255

■**S**

索引

加载程序集并反射类型，280

安全模式，30

.apre

*另请参阅* 混合模式；纯模式

反射后期绑定，282

架构依赖性与 64 位编程，32

ss.co

使用 `Type` 方法反射，280

可用于的功能，362

`reinterpret_cast`，209、210

互操作性，272

`remarks` 标签，XML 文档，360

跨语言互操作性，319

`Remove` 方法，186

调用本机函数，322

`remove` 方法，事件处理程序

指针，330

自定义，193

`printf` 函数，90

自定义方法，191、194

使用 `Type` 方法反射，282

声明事件和事件处理程序，193

`static_cast`，208

事件的保留名称 (`remove_E`)，203

结构体，330

使用与 `EventHandler` 无关的委托，

在托管类型中使用本机对象，159

使用本机库而无需 `P/Invoke`，

保留名称 (`remove_E`) 用于事件，203

329、330

使用与 `EventHandler` 无关的委托，

Visual C++ 2005，30

**406**

■索 引

`safe_cast`，18、209、210、365

`ReplacePlayedTiles` 方法，144

继承层次结构中的转换，233

`ScrabbleGame` 类，130

`Enum` 类对象转换，112

`SpaceType` 类，129

`SafeHandle` 类，163

`spaceTypeColors` 数组，131

`SByte` 类型，11

`Tile` 结构体，129

标量属性，22

`tilePopulation` 数组，131

作用域

`UpdateScore` 方法，145

`auto_handle` 模板，59

`ScrabbleGame` 类，Scrabble 游戏，130

控制对象何时离开作用域，49

密封类，220–222、370

堆对象，48

`sealed` 关键字，356

值类型，4

密封方法，370

作用域运算符 (`::`)，38

`sealed` 修饰符，220、221

Scrabble 游戏，127–153

搜索

`AdjustPointTotals` 方法，137

`BinarySearch` 方法，104

`bag` 列表，131

安全性

`CalculateScore` 方法，148

签名程序集，41

`Characters` 类，128

`see` 标签，XML 文档，360

`ConfirmPlay` 方法，144

`seealso` 标签，XML 文档，360

`DrawTile` 方法，134

SEH（结构化异常处理），348–351

`FindWinner` 方法，137

可用于的编译模式，363

`gameBoard` 数组，131

处理结构化异常，349

`GetPlayStartPosition` 方法，141

发送者

`GetPlayType` 方法，140

`EventSender` 类，200

`GetTilesForPlay` 方法，141

`Serializable` 属性，273

`GetWorkingTiles` 方法，145

序列化属性，273–275

`main` 方法，152

`set` 方法 *请参阅* 访问器（`get` 和 `set`）

内存布局特性，128

属性的方法

`Pass` 方法, 138

`set_terminate`, 362

`Play` 方法, 136

`SetValue` 方法, `Array` 类, 105

`Player` 结构体, 130

浅拷贝, 字符串, 76

# 索引

## A

* `PlayerMove` 方法, 146
* Scrabble 游戏, 127
* `players` 数组, 131

## B

* 签名, 函数, 70
* `PlayType` 类, 129
* 签名程序集, 41
* `point_values` 数组, 129
* `SIGTERM`, 362
* `PreGame` 方法, 135
* `Single` 类型, 11
* `PrintBoard` 方法, 133
* `Sort` 方法，`Array` 类, 105
* `PrintPlayerTiles` 方法, 130
* 源代码
* `PrintScores` 方法, 133
* 使用互操作性, 318
* `RecordPlay` 方法, 144
* `Source` 属性，`Exception` 类, 260

## S

* ■索 引 **407**
* `SpaceType` 类，Scrabble 游戏, 129
* 静态方法
* `spaceTypeColors` 数组，Scrabble 游戏, 131
* 带有接口的, 245
* 稀疏数组, 26
* `Type` 类, 280
* 栈
* 静态运算符, 203–206, 369
* C++/CLI 栈语义, 66
* 定义类来表示复数
* 在栈或堆上声明变量, 203
* 47–52
* 定义, 205
* 接受句柄类型的函数, 52
* 替换全局友元函数, 205
* 本机数组与托管数组的比较,
* 静态属性，定义, 177
* 100, 101
* 静态类型, 280
* 栈对象生命周期, 48
* `static_cast`, 208, 209, 365
* 将堆上的对象视为栈上的对象, 50
* C++/CLI 对 C++ 的替代, 18
* 使用栈语义的引用类型, 47–52
* `stdcall` 调用约定
* 栈语义声明, 367
* P/Invoke 了解目标函数的调用约定, 324
* `StackTrace` 属性，`Exception` 类, 260
* `stdin`/`stdout`/`stderr` 流
* 在 `catch` 块中重新抛出异常, 269
* `Console` 类为此公开的属性, 87
* 未处理异常, 261
* `StreamReader` 类, 87–89
* 标准 C++ 库
* `Read`/`ReadLine` 方法, 87
* 可用的编译模式, 362
* 流
* 在不使用 P/Invoke 的情况下使用本机库, 329
* 在终结器中关闭, 168
* 索引
* `Start` 事件
* `StreamWriter` 类, 87–89
* 自定义事件方法, 195
* `Write`/`WriteLine` 方法, 87
* 声明事件和事件处理程序, 191
* `String` 类, 90–92
* 使用与 `EventHandler` 无关的委托, 193
* 分配字符串字面量, 76
* 静态常量
* `Chars` 索引属性, 76
* 编译, 123
* `Compare` 方法, 80
* 定义, 123
* `CompareOrdinal` 方法, 81
* 接口中的字面量, 246
* `CompareTo` 方法, 80, 81
* 静态构造函数, 119–120, 367
* `Concat` 方法, 76
* `initonly` 字段, 124
* 构造函数, 76
* `this` 指针, 153
* 描述, 7, 75
* 静态析构函数, 120
* `Equals` 方法, 76
* 静态字段，带有接口的, 245
* `Format` 方法, 81, 82
* 静态初始化, 119
* `IConvertible` 接口, 85
* `initonly` 字段, 125
* `IEnumerable` 接口, 79
* CRT 函数的安全变体, 91
* 静态关键字, 122
* `ToCharArray` 方法, 77
* 静态成员
* `ToString` 函数, 80
* 符合 CLS 的替代方案, 321
* 与 `cout` 一起使用, 91

## T

* ■**408** ■索 引
* 字符串字面量, 7, 76
* 结构化异常
* `String` 类型, 75
* 处理, 349
* `string` 类型
* 与互操作, 348–351
* 将堆上的对象视为栈上的对象的陷阱, 51
* 结构体
* `StringBuilder` 类, 84–85
* 与类的比较, 9, 117
* 描述, 75
* `summary` 标签，XML 文档, 360
* `StringReader` 类, 89–90
* 吞没错误
* 字符串, 75–86
* 仅在有能力时处理异常, 269
* 比较, 76, 80–81
* `swap_value` 函数
* 连接, 76, 79
* 在函数中更改值类型, 65
* 与其他数据类型的转换, 85–86
* `SyncRoot` 属性，`Array` 类, 103
* 转换为字符数组, 78
* 同义词，基元类型, 4
* 转换为基元类型, 85
* 语法总结, 363–375
* `System` 命名空间
* `Array` 类, 103
* `Console` 类, 86–87
* 定义基元类型, 4
* `String` 类, 90–92
* 枚举值作为, 114–116
* 格式字符串, 81
* 格式化, 81–82
* 数字字符串格式化, 82–84
* 模板类, 343
* 遍历, 78
* `template` 关键字, 309
* 操作和编辑, 84
* 模板类型, 15
* 字符串运算符, 79–80
* 跨程序集边界传递, 311
* `String` 类型, 75
* 模板
* `StringBuilder` 类, 84–85
* 符合 CLS 的替代方案, 321
* `ToString` 方法，`Array` 类, 105
* 为其声明泛型接口, 313
* 描述, 27
* 使用泛型列表, 298
* 与泛型的比较, 285
* `StringToHGlobalUni` 方法，`Marshal` 类, 347
* 托管模板, 309–316
* `StringWriter` 类, 89–90
* `ref` 类模板, 310
* 强类型
* 使用泛型接口替代，314
* 泛型集合类，290
* 从其他程序集使用模板，314
* `struct` 关键字，357
* 对不同类型使用模板，310
* 结构体
* `this` 指针，153–156
* `IntPtr` 结构体，323
* 事件访问器（`add` 和 `remove`）
* 方法，193
* 安全模式，330
* 引用类型，153
* `sealed` 修饰符，220
* 静态构造函数，153
* 值结构体，9，357
* 值类型，155，156

## U

* ■索 引 **409**
* `thiscall` 调用约定，327，347
* 使用 `^%` 按引用传递句柄
* 线程同步
* 间接引用，54
* `SyncRoot` 属性，`Array` 类，103
* 线程
* 返回值，70，73
* 语法，364
* 异步委托，188
* 与复制构造函数一起使用，55
* 事件访问器（`add` 和 `remove`）
* 普通属性，22
* 方法，193
* `TrueForAll` 方法，`Array` 类，105
* 初始化中的静态计数器变量，119
* `try ... catch` 块
* 抛出异常，259
* 文件错误处理，88
* 优先处理特定异常，269
* 抛出对象，而非异常，268
* 在 `catch` 块中重新抛出，269
* 使用多个 `finally` 块，264
* 在构造函数中抛出异常，265
* 遍历调用列表，187
* 抛出对象，而非异常，266–269
* `try` 结构化异常
* 警告，268
* 与之互操作，348–351
* `thunk`，347
* `Type` 类，279
* 双重 thunk，348
* `GetAttributes` 方法，280
* `Tile` 构造函数，Scrabble 游戏，129
* `GetMembers` 方法，280
* `Tile` 结构体，Scrabble 游戏，129
* `GetMethods` 方法，280
* `tilePopulation` 数组，Scrabble 游戏，131
* `GetType` 方法，280
* `tlbimp.exe` 工具，318
* `InvokeMember` 方法，280
* COM 互操作，328
* 使用 `Type` 方法进行反射，280
* 索引
* `ToCharArray` 方法，`String` 类，77，78
* 使用静态方法，280
* `ToPointer` 方法，`IntPtr` 结构体，347
* 类型标识，372
* `ToString` 方法，`Array` 类，105
* `Type` 对象
* 枚举值作为字符串，114
* 获取类型信息，280
* 重写，215
* 类型参数
* Scrabble 游戏，129
* 类约束，297
* `ToString` 方法，`String` 类，80
* 声明多个泛型参数，286
* `ToXyz` 方法
* `gcnew` 约束，300
* 从字符串转换为原始类型，85
* 泛型，285–286
* 跟踪句柄 *参见* 句柄
* 标识符，286
* 跟踪引用运算符（`%`），66
* 跟踪引用，52–54
* 托管模板与泛型
* `%` 字符，55
* 比较，315
* 解引用的句柄，54
* 多重约束，303
* `gc`-左值和 `gc`-右值，56
* 引用类型约束，303
* 句柄与，53
* 作为类型参数的引用类型和值类型，
* 编译器如何理解表达式，56
* 298–300
* `Out` 属性，272

## V

* ■**410** ■索 引
* 类型安全
* ■**U**
* `clr:safe` 编译器选项，30
* `UInt16`/`UInt32`/`UInt64` 类型，12
* 泛型集合类，290
* 一元 `%` 运算符，52–53
* 泛型类型，289
* 取消装箱 *参见* 装箱
* `reinterpret_cast`，209
* 统一类型系统，3
* 类型系统
* 影响，44–45
* CTS（公共类型系统），3–5
* 非托管资源
* 统一类型系统的影响，44–45
* 示例，163
* `typeid`，获取类型对象，280
* 终结器，161，163
* `TypeInitializationException`，260
* 处理托管和非托管资源，164，165
* `typename` 关键字，285
* 包装类，163
* 类型
* 不安全转换，362
* .NET Framework 对象类型，75
* `UpdateScore` 方法，Scrabble 游戏，145
* 聚合类型，12–14
* `UseData` 函数
* 数组，92–110
* 终结器的陷阱，170
* `using` 指令，6，37–38
* 类型的编译时参数化，27
* `as_friend` 修饰符，39
* 转换运算符，206–210
* COM 互操作，328
* 字符串与其他类型之间的转换，85–86
* 可用的编译模式，362
* 动态类型，280
* 跨语言互操作，317
* 枚举类型，110–116
* 显式指定类型参数，288
* 作用域运算符（`::`），38
* 泛型类型，288–290
* `using` 语句，C#，50
* `GetType` 方法，`Array` 类，105
* 继承，45
* ■**V**
* 接口与动态加载的类型，255–257
* `value class` 关键字，357
* 托管数组类型，9，92–110
* 值类，12，15–17，365
* 在本机代码和托管代码之间封送，327
* 继承，117
* 不支持混合类型，14
* Scrabble 游戏，127
* 本机数组与托管数组比较，101
* `sealed` 修饰符，221
* 参数化函数，285
* 值语义，4
* 原始类型，11–12
* 值结构体，9，357
* 类型的运行时参数化，27
* 值结构体类型，12
* 静态类型，280
* 值标记，XML 文档，360
* `String` 类型，75
* 值类型
* 原始类型的同义词，4
* 抽象类，220
* 对不同类型使用模板，310
* 作为类型参数，298–300

## W

* ■索 引 **411**
* 装箱，44
* `VES`（虚拟执行系统），3
* 控制对象何时离开作用域，50
* 虚拟访问器，223
* 复制构造函数，121
* 符合 CLS 的替代方案，321
* 默认构造函数，118
* 虚拟析构函数，231
* 虚函数
* C++/CLI 与 C++ 比较，230
* `Hello` 类，8
* 可用的编译模式，363
* 隐式装箱和取消装箱，45–47
* 重写，215
* 继承，4，212
* 语法，370
* 对其使用 `new` 关键字，214–215
* 介绍，4
* 使用 `override` 关键字实现，216
* 对象语义，44
* 构造函数中的虚函数，228–230
* `virtual` 关键字
* `Find` it `fast`
* 属性的访问器（`get` 和 `set`）方法，
* 按值传递，4
* 222，223
* 按句柄传递，68–70
* 声明和实现接口，236
* 按引用传递，65–66，69
* 虚拟机，3
* 在 C++/CLI 中按值传递对象，62
* 虚方法
* 传递给函数，62
* 符合 CLS 的替代方案，322
* 引用类型比较，117
* 函数签名表，70
* 作用域，4
* 实现接口方法的方法，236
* `this` 指针，155
* 对其使用 `override` 关键字，215–219
* 使用句柄，68
* 虚拟属性，222–225
* 替代数组使用，16
* 可见性
* 在其中使用 `this`，156
* 类型可见性修饰符，156
* 值类型转换为对象，46
* 具有成员的值类型，8
* `varargs`，符合 CLS 的替代方案，322
* Visual Basic
* 变量
* 在其中使用接口，320
* 控制变量何时离开作用域，49
* Visual C++ 2005
* 在栈或堆上声明，47–52
* 将代码升级到时的注意事项，32
* 引用类型的对象语义，43
* 经典编译，32
* 值类型的对象语义，44
* 编译模式，30–32
* 跟踪引用，53
* 托管扩展语法，32
* 向量属性 *参见* 索引属性
* 混合模式，3，31
* 版本
* 纯模式，30–31
* 继承层次结构中的名称冲突，212，213
* 安全模式，30
* 定位 .NET 开发平台
* `Void` 类型，12

## X

* ■**412** ■索 引
* ■**W**
* `Write` 方法，`Console` 类，86
* `where` 关键字，356
* `Write` 方法，`StreamWriter` 类，87
* 空白关键字，7，357
* `WriteLine` 方法，`Console` 类，81，86
* 宽度字段
* `WriteLine` 方法，`StreamWriter` 类，87
* 使用其格式化字符串，82
* 只写属性，22，183
* Win32 API，使用，329
* ■**X**
* Win32 错误代码，与之互操作，351–352
* x64 架构，32
* Win32 函数
* `xdcmake.exe` 工具，359
* 在 C++/CLI 中调用，323
* XML 文档，359–362
* 在托管类中使用，331
* XML 流
* `Wp64` 选项
* `Serializable` 属性，273
* 架构依赖性与 64 位编程，33
* `XmlSerializer`
* 包装器
* 序列化属性，275
* COM 互操作，328
* 隐式装箱和取消装箱，45–47
* 混合托管/本机类/类型，318
* 从本机代码抛出的本机类型，352
* 从 C# 程序集使用包装器，337
* 非托管资源的包装类，163
* 包装全局函数，319
* 包装 `MessageBoxClass`，334，335
* 包装非异常对象，267