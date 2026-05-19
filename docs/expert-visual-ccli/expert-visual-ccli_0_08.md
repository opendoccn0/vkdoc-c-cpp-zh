# 第 8 章 混合托管与

本机类型系统

**通**过第 7 章介绍的分步方法，你可以将托管代码片段注入 C++ 项目。由于源代码兼容性，只需声明要调用的函数，即可轻松从本机代码调用托管代码。然而，在目前讨论的示例中，从本机代码调用的托管函数以及从托管代码调用的本机函数，其返回类型均为 void，且不带参数。对于非平凡场景，显然需要签名不那么简单的函数。

你首先需要理解的一个重要点是：如果编译为本机代码，你的源代码*完全不能*使用托管类型。就像 C 语言对 C++ 类一无所知一样，C++ 对托管类型也一无所知。反过来看，情况则好得多。编译为托管代码的源代码可以同时使用所有本机类型和所有托管类型，就像 C++ 代码可以使用 C 结构体、枚举、联合体以及 C++ 类一样。换句话说，C++ 类型系统是编译为本机代码的源代码与编译为托管代码的源代码之间的最小公分母。

这意味着，如果你定义作为迁移边界的方法，则必须将自己限制在 C++ 类型系统内——所有可从本机代码调用的托管函数，以及所有可从托管代码调用的本机函数，都只能使用本机类型。但是，方法签名中*任何*类型的本机类型都可以使用。你可以使用本机类、结构体、联合体、枚举、任意间接级别的指针、引用以及所有本机类型的 const 变体。

要调用本机函数或使用本机类，只需包含声明该函数或类的本机头文件即可。要定义本机代码可调用的托管函数，只需确保只使用 C++ 能理解的类型。

本章首先介绍 C++/CLI 如何将本机 C++ 类型映射到托管类型，这将解释为何这种类型兼容性成为可能，以及底层发生了什么。之后，讨论托管类型与本机类型之间的转换。尽管双方都能使用 C++ 类型系统，但你经常需要将本机类型转换为托管类型，反之亦然。例如，如果你的函数有一个本机字符串参数以便本机客户端调用，你通常需要将该参数转换为托管字符串，以便将其传递给托管 API。最后，本章讨论托管类如何使用本机类型的字段，以及本机类型如何拥有引用托管对象的数据成员。

**173**

[www.it-ebooks.info](http://www.it-ebooks.info/)

**174**



**在托管代码中使用本机类型**

尽管 C++/CLI 编译器会静默地将源代码中所有本机类型的使用映射为可运行的 IL 代码，但深入了解其内部机制仍然很有意义。让我们从一个简单的函数开始：

int f(double d);

由于所有数值基元（如 int 和 double）在托管类型系统中都有二进制布局相同的对应类型，因此 C++/CLI 编译器会将等效的托管基元和本机基元视为同一类型。对于 C++/CLI 编译器而言，以下声明与上述声明等效：

System::Int32 f(System::Double d);

然而，Visual C++ 编译器支持两种 32 位有符号整数类型：int 和 long。



作为 C++ 程序员，你可以编写以下两个函数 f 的重载：  
void f(int i)  
{ /* ... */ }  

void f(long l)  
{ /* ... */ }  

`int` 和 `long` 都应映射到 `System::Int32`。然而，必须有一种方式来区分这两个函数。为此，编译器使用了*签名修饰符*。

带有 `int` 参数的函数签名仅使用 `System::Int32` 的 IL 关键字，即 `int32`：  

.method assembly static void f(int32 i) cil managed  

带有 `long` 参数的方法则使用带有签名修饰符的 `int32` 参数，以表示该参数类型应映射到原生类型 `long` 而非 `int`：  

.method assembly static void f(  
int32 modopt([mscorlib]System.Runtime.CompilerServices.IsLong) l  
) cil managed  

乍一看，签名修饰符与应用于参数的 .NET 特性有很多相似之处。两者都表示提供函数参数额外信息的元数据。然而，与特性不同，签名修饰符是方法签名的一部分，因此也是方法标识的一部分。即使函数的其余部分相同，运行时也能通过不同的签名修饰符区分这两个重载。

托管代码也可以使用以原生指针类型为参数的函数，如下所示：  

void f(int* pi);  

C++/CLI 编译器将此函数转换为以下 IL 方法：  

.method assembly static void f(int32* pi) cil managed  

[www.it-ebooks.info](http://www.it-ebooks.info/)  



**175**  

大多数 .NET 语言不使用此功能，但对于 C++/CLI 互操作性而言，此功能至关重要。IL 支持任意类型和任意级别的指针。例如，C++ 类型 `double***` 将映射到 IL 类型 `float64***`。要通过指针执行读写操作，IL 指令集提供了特殊指令。为了理解这些指令，假设 `f` 的实现如下：  

void f(int* pi)  
{  
    *pi = 42;  
}  

为了将此 C++ 源代码映射到 IL，C++/CLI 编译器生成以下代码：  

// *pi = 42;  
ldarg.0 // 将第一个参数 (int* pi) 压入堆栈  
ldc.i4 42 // 将 42 作为 4 字节整数值压入堆栈  
stind.i4 // 弹出堆栈顶部的两个元素，  
         // 将顶部元素中的值存储到由堆栈顶部第二个元素指定的地址中  

指令 `stind.i4`（间接存储 4 字节整数）允许托管代码对运行进程的虚拟内存进行操作。每当需要在虚拟内存的任意地址存储一个 4 字节整数值时，就会使用此 IL 指令。下一个代码示例结合了读取和写入操作：  

void f(int* pi)  
{  
    *pi += 42;  
}  

为了将此 C++ 源代码映射到 IL，C++/CLI 编译器生成以下代码：  

// *pi += 42;  
ldarg.0 // 将第一个参数 (pi) 压入堆栈（此值将在本代码示例末尾的  
        // stind.i4 指令中使用）  
dup     // 再次压入该值  
        // （此值也将在下一条指令中使用）  
ldind.i4 // 将堆栈顶部视为一个 4 字节整数的虚拟地址。  
         // 用该地址所引用的值替换堆栈顶部  
ldc.i4 42 // 将 4 字节整数值 42 压入堆栈  
add      // 将堆栈顶部的两个元素视为两个 4 字节整数值。  
         // 用这两个元素的和替换它们  
stind.i4 // 将堆栈顶部的值存储到由堆栈顶部第二个元素指定的地址中  
         // （该元素是本代码示例第一条指令中压入的元素）  

[www.it-ebooks.info](http://www.it-ebooks.info/)  

**176**  



除了 `stind.i4` 指令外，此代码还包含 `ldind.i4` 指令（间接加载 4 字节整数）。该指令可用于读取给定虚拟内存地址处的 4 字节整数值。  



为了完全支持 C++ 类型系统，C++/CLI 还必须能够将 C++ 引用参数和带有 const 修饰符的参数映射到 IL 代码。以下函数展示了一个带有引用参数的函数示例：

void f(int& i)

{

i = 42;

}

由于 C++ 引用与本机指针具有相同的二进制布局（两者都只是存储地址），因此 C++/CLI 编译器将 `int&` 映射到 IL 类型 `int32*`。为了区分 C++ 类型 `int&` 和 `int*`，再次使用了签名修饰符：

.method assembly static void

f(int32*

modopt([mscorlib]System.Runtime.CompilerServices.IsImplicitlyDereferenced) i) cil managed

签名修饰符也用于区分函数 `void f(int&)` 和 `void f(const int&)`：

.method assembly static void

f(int32 modopt([mscorlib]System.Runtime.CompilerServices.IsConst)*

modopt([mscorlib]System.Runtime.CompilerServices.IsImplicitlyDereferenced) i) cil managed

请注意，指针虽然受 IL 支持，但并非一等托管类型，因为它们不符合以 `System::Object` 为最终根的单一根类型系统的体系。例如，以下代码无法编译：

using namespace System;

int main()

{

int i = 42;

int *pi = &i;

Console::WriteLine("pi = {0}", pi); // 此行将导致编译器错误

}

C++/CLI 编译器将拒绝编译此代码，因为找不到 `Console::WriteLine` 的匹配重载。人们可能期望重载 `Console::WriteLine( String^ formatString, Object^ arg )` 能够匹配，因为传递的第一个参数匹配 `String^`，而第二个参数的类型是 `Object^`（即最终根）。然而，不存在从 `int*` 到 `Object^` 的标准转换。尝试使用强制转换到 `Object^` 也会失败：

Console::WriteLine("pi = {0}", (Object^)pi);

// 错误：无法从 int* 转换为 Object^

[www.it-ebooks.info](http://www.it-ebooks.info/)



**177**

如第 2 章所述，`Object^` 类型的变量是对 GC 堆上托管对象的引用。除少数罕见情况外，本机指针指向本机内存，而非托管堆。因此，无法进行转换是合理的。如果本机指针是值类型，它会被装箱，以便 `Object^` 可以引用包含该本机指针值的新托管对象。本机指针不被视为值类型，但有一种特殊的托管值类型封装了本机指针：`System::IntPtr`。

要将指针传递给 `WriteLine`，可以将其包装在 `System::IntPtr` 中，如下代码所示：

Console::WriteLine("pi = {0}", IntPtr(pi)); // 此代码有效

由于 `System::IntPtr` 是托管值类型，它可以被装箱以作为 `Object^` 传递。

正如 IL 使用关键字 `int32` 表示 `System::Int32`，关键字 `native int` 用于表示类型 `System::IntPtr`。

**在托管代码中使用 C 结构体**

为了在托管代码中正确使用本机结构和类，C++/CLI 编译器会生成托管代理类型。例如，考虑 Win32 API 中的以下函数：

HWND GetDesktopWindow(VOID);

返回类型 `HWND` 由 Win32 API 定义为指向名为 `HWND__` 的结构体的指针：

typedef struct HWND__ *HWND

结构体 `HWND__` 定义如下：

struct HWND__

{

int unused;

};

为了在托管代码中使用函数 `GetDesktopWindow` 的返回类型 `HWND`，C++/CLI 编译器会生成一个托管代理类型：

.class private sequential ansi sealed beforefieldinit HWND__

extends [mscorlib]System.ValueType

{

.size 4

// [NativeCppClassAttribute]

.custom instance void

[mscorlib] System.Runtime.CompilerServices.NativeCppClassAttribute::.ctor() =

( 01 00 00 00 )

// 为清晰起见，省略了其他属性

}

[www.it-ebooks.info](http://www.it-ebooks.info/)

**178**





C++/CLI 编译器为本机结构体 HWND__ 生成的代理类型具有 NativeCppClassAttribute 特性，C++/CLI 编译器需要借助该特性来区分这些代理类型与其他托管类型。

请注意，托管代理类型不包含本机类型字段成员的信息。要了解如何在托管代码中访问本机类的字段，请考虑 Win32 API 中的函数 GetWindowRect：`bool GetWindowRect(HWND hwnd, PRECT pRect);`

参数类型 PRECT 的定义如下：

```c
typedef struct tagRECT
{
    LONG left;
    LONG top;
    LONG right;
    LONG bottom;
} RECT, *PRECT;
```

tagRECT 的托管代理类型与 HWND__ 的代理类型非常相似：

```il
.class private sequential ansi sealed beforefieldinit tagRECT
       extends [mscorlib]System.ValueType
{
  .size 16
  // 此处省略了特性以保持清晰
}
```

请注意，HWND__ 和 tagRECT 的代理类型都被定义为值类型（它们扩展了 System::ValueType）。然而，唯一指定该类型二进制布局的信息是大小。对于 HWND__ 类型，使用了元数据 `.size 4`，因为该类型包含一个名为 unused 的 4 字节数据成员。由于 tagRECT 有四个长度为 4 字节的数据成员，你可以看到元数据是 `.size 16`。利用此元数据，JIT 编译器知道要为每个局部变量和每个参数在栈上分配多少内存。

栈上的值类型实例没有对象头或任何其他运行时预定义数据。栈上值的所有字节都可以通过 IL 指令进行获取和设置。

这使得 C++/CLI 编译器能够确保此代理类型的局部变量和参数与等效本机类型的局部变量具有相同的二进制布局。由于托管局部变量和参数不会在栈上重新定位（与 GC 堆上的实例不同），因此可以将此托管代理类型的局部变量或参数的地址视为指向等效本机类型的指针。

以下程序将 RECT 结构用作局部变量，并将该变量的地址传递给 GetWindowRect：

```cpp
// GetDesktopResolution.cpp
// 使用 "cl /clr GetDesktopResolution.cpp" 编译
#include <windows.h>

[www.it-ebooks.info](http://www.it-ebooks.info/)



**179**

using namespace System;
#pragma comment (lib, "user32.lib")

int main()
{
    RECT rect;
    GetWindowRect(GetDesktopWindow(), &rect);
    int pixelsX = rect.right;
    int pixelsY = rect.bottom;
    Console::WriteLine("Resolution of desktop: {0} x {1}", pixelsX , pixelsY);
    return 0;
}
```

以下清单显示了从上述源代码生成的 IL 代码（为增强可读性做了一些修改）：

```il
.method assembly static int32
        modopt([mscorlib]System.Runtime.CompilerServices.CallConvCdecl) main() cil managed
{
  .vtentry 1 : 1
  .maxstack 3
  .locals ( int32 pixelsY,
            int32 pixelsX,
            valuetype tagRECT rect)

  // GetWindowRect(GetDesktopWindow(), &rect);
  call         valuetype HWND__* GetDesktopWindow()
  ldloca       rect
  call         int32 GetWindowRect(valuetype HWND__*, valuetype tagRECT*)
  pop

  // pixelsX = rect.right;
  ldloca       rect
  ldc.i4       8
  add
  ldind.i4
  stloc        pixelsX

  // pixelsY = rect.bottom;
  ldloca       rect
  ldc.i4       12
  add
  ldind.i4
  stloc        pixelsY

  [www.it-ebooks.info](http://www.it-ebooks.info/)

  **180**

  第 8 章 ■ 混合托管类型系统与本机类型系统

  // Console::WriteLine("Resolution of desktop: {0} x {1}", pixelsX , pixelsY);
  ldstr        "Resolution of desktop: {0} x {1}"
  ldloc.1
  box          [mscorlib]System.Int32
  ldloc.0
  box          [mscorlib]System.Int32
  call         void [mscorlib]System.Console::WriteLine(string, object, object)

  // return 0;
  ldc.i4.0
  ret
}
```

由于 main 函数开头的 `.locals` 部分，运行时将为这三个变量在栈上分配 24 个字节：两个整数 pixelsX 和 pixelsY 各占 4 个字节，变量 rect 占 16 个字节。

为了传递 rect 变量的地址，使用了 `ldloca` 指令（加载局部变量的地址）：

```il
call         valuetype HWND__* GetDesktopWindow()
**ldloca       rect**
call         int32 GetWindowRect(valuetype HWND__*, valuetype tagRECT*)
```

rect.right 的值是间接获取的。首先，通过将 RECT 结构中 right 的偏移量加到 rect 变量的地址上，计算出 rect.right 的地址。

在这种情况下，RECT 结构中 right 的偏移量为 8，因为 right 是四个 LONG 变量中的第三个，这意味着 right 之前有两个 4 字节的变量。确定地址后，`ldind.i4` 指令使用此地址加载 rect.right 的值：

```il
ldloca       rect
ldc.i4       8
add
ldind.i4
```

对于 rect.bottom 变量，使用了相同的方法。这里，偏移量为 12，因为 bottom 是 RECT 结构中四个 LONG 变量的最后一个：

```il
ldloca       rect
ldc.i4       12
add
ldind.i4
```

**在托管代码中使用 C++ 类**

到目前为止讨论的 RECT 结构来自基于 C 的 Win32 API。如果你使用基于 C++ 的 API，结构和类显然可能更复杂。尽管如此，我之前讨论的关于 C 结构的所有内容同样适用于 C++ 类。与 C 结构一样，C++ 类定义了实例的二进制布局。对于 C++ 类数据成员的访问，`ldind` 和 `stind` 指令的使用方式与它们在 C 结构中的使用方式相同。

然而，C++ 为程序员提供了更多定义类型的特性；C++ 类还可以拥有函数，包括特殊成员函数和虚函数。跨互操作边界调用成员函数的细节将在第 9 章讨论。在本章中，我将讨论如何使用托管代码在运行时确定虚函数调用的目标（最派生虚函数的地址）。

当一个本机类包含或继承虚函数时，其实例数据中将有一个或多个 vtable 指针。（vtable 指针的数量取决于基类。）由于（本机）C++ 编译器知道这些 vtable 指针和 vtable 的布局，它可以生成本机代码，使用 vtable 指针从 vtable 中选取正确的元素。使用 `ldind` 指令，C++/CLI 编译器可以生成实现相同功能的托管代码。为了理解这是如何实现的，假设有一个本机类 Base，它定义了两个虚函数 f1 和 f2：

```cpp
class Base
{
public:
    virtual void f1();
    virtual void f2();
};
```

给定一个返回 `Base*` 的函数 GetObject，可以使用以下代码调用虚函数 f2：

```cpp
Base* pBase = GetObject();
pBase->f2();
```

为了确定（可能被重写的）虚函数 f2 的地址，C++/CLI 编译器生成 IL 代码，首先将 pBase 指针压入栈：

```il
ldloc pBase
```

由于 vtable 指针是类 Base 的第一个元素，可以使用 `ldind.i4` 指令将其加载到栈上（假设代码针对 32 位处理器）：

```il
ldind.i4
```

由于 f2 是 Base 的第二个虚函数，因此需要 vtable 中的第二个元素。为了确定这第二个元素的地址，将偏移量 4 加到栈上的 vtable 指针上：

```il
ldc.i4.4
add
```

由于 vtable 中正确函数指针的地址现在已在栈上，可以使用 `ldind.i4` 指令确定 f2 的最派生实现的指针：

```il
ldind.i4
```

对于实际的虚函数调用，会使用一条特殊的 IL 指令（这将在第 9 章讨论）。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**182**



**字符串字面量**



如果编译为托管代码，像 `"abc"` 和 `L"abc"` 这样的字符串字面量既可以是本机字符串字面量，也可以是托管字符串字面量。编译器会根据上下文来决定。在大多数情况下，上下文是明确的。例如，如果将字符串字面量传递给 `printf`，那么它显然应该是本机字符串字面量；而如果调用 `Console::WriteLine` 并传递字符串字面量，那么它显然应该是托管字符串字面量。如果上下文不明确，编译器会选择托管字符串字面量。

当在本机代码中使用本机字符串字面量时，编译器会生成一个托管包装类型，该类型类似于为本机类和结构定义的包装类型。在下面显示的代码中，使用了 ANSI 代码字符串字面量和 Unicode 字符串字面量：

```cpp
// UsingNativeStringLiterals.cpp

// cl /clr usingNativeStringLiterals.cpp

#include <stdio.h>

int main()

{

printf("This is an ANSI code string literal. After the colon follows a "

"Unicode string literal: %S\n",

L"I am made of wchar_t characters");

}
```

在本机代码中，这两个字符串字面量的类型分别是 `char const [41]` 和 `wchar_t const [22]`。为了在托管代码中使用这些类型，编译器必须生成类似于为结构定义的包装类型的包装类型。就像为本机类和结构自动生成的包装类型一样，这些包装类型是值类型，包含指定实例字节长度的元数据。它们定义在一个特殊的命名空间——`<CppImplementationDetails>`——中，并具有修饰后的名称 `$ArrayType$$$BY0CJ@$$CBD` 和 `$ArrayType$$$BY0BG@$$CB_W`。

```cpp
.class private sequential ansi sealed beforefieldinit

'<CppImplementationDetails>'.$ArrayType$$$BY0BG@$$CB_W

extends [mscorlib]System.ValueType

{

**.size 44**

... custom attributes elided for clarity here ...

} // end of class '<CppImplementationDetails>'.$ArrayType$$$BY0BG@$$CB_W

.class private sequential ansi sealed beforefieldinit

'<CppImplementationDetails>'.$ArrayType$$$BY0CJ@$$CBD

extends [mscorlib]System.ValueType

{

**.size 41**

... custom attributes elided for clarity here ...

} // end of class '<CppImplementationDetails>'.$ArrayType$$$BY0CJ@$$CBD
```

[www.it-ebooks.info](http://www.it-ebooks.info/)



**183**

在本机 C++ 中，这些字符串字面量在内部被放置到一个数据段中。为了通过值类型访问这些数据，C++/CLI 编译器会为映射到本机字符串字面量数据的全局变量生成元数据。这在以下 ILDASM 摘录中有所展示：

```cpp
.field static assembly

valuetype '<CppImplementationDetails>'.$ArrayType$$$BY0BG@$$CB_W

modopt([mscorlib]System.Runtime.CompilerServices.IsConst)

'?A0x567a3bdb.unnamed-global-0' at D_00003120

.field static assembly

valuetype '<CppImplementationDetails>'.$ArrayType$$$BY0CJ@$$CBD

modopt([mscorlib]System.Runtime.CompilerServices.IsConst)

'?A0x567a3bdb.unnamed-global-1' at D_0000314C
```

**将托管内存传递给本机函数**

本机指针不应指向托管堆，因为本机指针所引用的托管对象可能会被重新定位。到目前为止，我已经讨论了两种指向托管堆的概念。这些是引用托管对象头部的跟踪句柄（以及跟踪引用），以及引用托管对象状态一部分的内部指针。运行时能够自动更新所有跟踪句柄和内部指针。然而，运行时并不知道指向托管堆的本机指针。因此，它无法更新本机指针。

尽管如此，在某些场景下，可能希望直接从本机代码读取或更新托管对象的状态。例如，与其将托管字节数组复制到本机内存块中以便本机代码访问复制的状态，不如让本机代码直接读取托管数组的状态，这样效率更高。对于写操作，情况类似：与其修改本机内存块并逐字节复制到托管数组中，不如直接从本机代码更新托管数组，这样可能更快。读取或修改复制的状态时，还需要特别注意来自其他线程的并发更新。

.NET 有一个概念，允许本机指针临时引用托管对象。要理解这个概念，退一步回顾一下内部指针会很有帮助。内部指针允许托管代码通过指针算术遍历托管数组，如第 2 章中的这个示例所示：

```cpp
void WeakEncrypt(array<unsigned char>^ bytes, unsigned char key)

{

cli::interior_ptr<unsigned char> pb = &(bytes[0]); interior_ptr<unsigned char> pbEnd = pb + bytes->Length; while (pb < pbEnd)

{

*pb ^= key;

pb++;

}

}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**184**



如果你有一个本机函数，它期望一个指向本机数组的指针作为参数，那么内部指针是不够的。以下原型展示了一个本机加密函数：`void NativeWeakEncrypt(unsigned char* rgb, int cb, unsigned char key);` 尽管内部指针支持指针算术，但它不能转换或强制转换为本机指针。尝试通过传递内部指针来调用 `NativeWeakEncrypt` 会导致编译器错误：

```cpp
cli::interior_ptr<Byte> pb = &(bytes[0]);

NativeWeakEncrypt(pb, bytes->Length, key);

// error: cannot convert from interior_ptr<unsigned char> to unsigned char*
```

`NativeWeakEncrypt` 使用它接收的参数来访问内存。如果内部指针可以作为本机指针传递，并且数组在垃圾回收期间被重新定位，那么 `NativeWeakEncrypt` 将在重新定位后访问错误的内存。为了避免这种困境，GC 堆上的对象可以被临时固定。当对象被固定时，它在垃圾回收阶段不能被重新定位。以下代码展示了如何固定一个对象：

```cpp
void CallNativeWeakEncrypt(array<unsigned char>^ bytes, unsigned char key)

{

**cli::pin_ptr<unsigned char> pb = &(bytes[0]);** NativeWeakEncrypt(static_cast<unsigned char*>(pb), bytes->Length, key);

}
```

这里使用的是**固定指针**，而不是内部指针。与内部指针一样，固定指针使用类似模板的语法声明。事实上，固定指针是一种特殊的内部指针。它与普通内部指针的不同之处在于，它阻止所引用的对象在垃圾回收期间被重新定位。为了减少固定的开销，CLI 规定固定指针只能定义为局部变量。由于局部变量具有作用域，这意味着固定指针不能跨越函数调用。在任何其他上下文中（例如，定义参数或数据成员）使用 `pin_ptr` 都是非法的。

固定指针会影响它所指向的整个对象。如果固定指针引用了托管数组的任何元素，那么整个数组将无法被重新定位。如果指针算术被误用——例如，将指针迭代到下一个对象的内存中——那么该对象将被固定。要停止固定时间，你可以将固定指针设置为 `nullptr`，或者将固定指针定义在固定阶段应结束的作用域中。



即使固定一个对象以将其传递给本机函数，也存在一定风险。如果本机函数存储了该指针并在返回调用方后使用它，那么当本机指针尝试访问该对象时，该对象将不再被固定。因此，在此期间它可能被重新定位。甚至有可能该对象的内存已被回收。以下代码展示了固定指针的另一种明显误用：

```cpp
unsigned char* BadGetNativePointer(array<unsigned char>^ bytes)
{
    pin_ptr<unsigned char> pinptrBytes = &(bytes[0]); 
    return pinptrBytes;
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)



**185**

当 `BadGetNativePointer` 返回时，字节数组将不再被固定。然而，会返回一个指向该字节数组的本机指针。如果使用此本机指针访问字节数组，则可能会访问到不同的对象。

固定对象可以是一种非常有效的优化选项，但如果使用不当，也会对垃圾回收器的性能和内存可用性产生不良影响。当在对象被固定时进行垃圾回收，垃圾回收堆的某些部分可能无法压缩。由于这些问题，强烈建议尽可能避免固定对象。

如果必须固定，则应在尽可能短的时间内固定。

尤其应避免在固定对象时调用阻塞函数。在早期版本的 FCL 中，`System.Net.Socket.BeginReceive` 就存在此类问题。与其在调用阻塞 API 时固定对象，不如考虑对复制的本机状态进行操作。在最坏的情况下，这可能意味着两次复制操作：一次是在将本机指针传递给本机函数之前，另一次是在本机函数返回后将修改后的状态复制回来。这也可能意味着额外的同步开销，以防止另一个线程在修改后的状态被复制回来之前读取托管数组中的中间状态。

有多种方法可以将数据从托管内存复制到非托管内存，反之亦然。通过 `memcpy` 复制也需要一个临时的 `pin_ptr`——但这是一个生命周期很短的指针：

```cpp
extern "C" __declspec(dllimport)
void NativeWeakEncrypt(unsigned char* rgb, int cb, unsigned char key);

void CallNativeWeakEncrypt(array<unsigned char>^ bytes, unsigned char key)
{
    if (!bytes)
        throw gcnew ArgumentNullException("bytes");
    int cb = bytes->Length;
    unsigned char* nativeBytes = new unsigned char [cb];
    {
        pin_ptr<unsigned char> pinptrBytes = &(bytes[0]);
        memcpy(nativeBytes, pinptrBytes, cb);
    }
    NativeWeakEncrypt(nativeBytes, cb, key);
    {
        pin_ptr<unsigned char> pinptrBytes = &(bytes[0]);
        memcpy(pinptrBytes, nativeBytes, cb);
    }
    delete[] nativeBytes;
}
```

来自辅助类 `System::Runtime::InteropServices::Marshal` 的静态函数 `Copy` 可以成为在托管数组和本机数组之间进行复制的便捷助手。以下代码展示了如何使用它：

```cpp
extern "C" __declspec(dllimport)
void NativeWeakEncrypt(unsigned char* rgb, int cb, unsigned char key);

void CallNativeWeakEncrypt(array<unsigned char>^ bytes, unsigned char key)
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**186**



```cpp
{
    if (!bytes)
        throw gcnew ArgumentNullException("bytes");
    int cb = bytes->Length;
    unsigned char* nativeBytes = new unsigned char[cb];
    using System::Runtime::InteropServices::Marshal;
    Marshal::Copy( bytes, 0, // 源
                   IntPtr(nativeBytes), cb); // 目标
    NativeWeakEncrypt(nativeBytes, cb, key);
    Marshal::Copy( IntPtr(nativeBytes), // 源
                   bytes, 0, cb); // 目标
    delete[] nativeBytes;
}
```

**在托管字符串与本机字符串之间转换**

C++ 程序员经常需要处理多种字符串类型。从其 C 语言根源来看，`char` 和 `wchar_t` 数组通常被视为以 null 结尾的字符串。C++ 标准库提供了 `std::string` 类型以方便字符串处理。许多其他库也有自己的字符串实现。例如，MFC 和 ATL 使用 `CString` 类型。最后但同样重要的是，COM 有其自己的字符串定义 `BSTR`。当编写互操作代码时，经常需要在本机字符串和托管字符串之间进行转换。例如，本机客户端可以调用以下托管函数：

```cpp
void fManaged(const char* sz);
```

如果你想通过 `Console::WriteLine` 转储作为参数传入的以 null 结尾的字符串，首先必须将其转换为 `System::String`。为此，可以使用接受 `const char*` 参数的 `System::String` 构造函数：

```cpp
void fManaged(const char* sz)
{
    Console::WriteLine(gcnew String(sz));
}
```

对于指向以 null 结尾的宽字符字符串（`wchar_t*`）的指针，`System::String` 提供了一个等效的构造函数。对于所有其他本机字符串类型，你必须先转换为 `char*` 或 `wchar_t*`，以便使用上述的 `String` 构造函数之一。确保你选择的转换构造函数与字符串的内部表示相匹配。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**187**

如果你有一个不是以 null 结尾的字符串，则应使用另外两个 `String` 构造函数：

```cpp
String(char* value, int start, int cChars);
String(wchar_t* value, int start, int cChars);
```

在所有这些情况下，当应用程序不再需要某个字符串时，由垃圾回收器负责资源清理。

如果进行反向转换，通常由程序员负责清理临时字符串对象。辅助类 `System::Runtime::InteropServices::Marshal` 有几个静态函数可以执行必要的转换。这些函数如下：

- `Marshal::StringToBSTR`
- `Marshal::StringToCoTaskMemAnsi`
- `Marshal::StringToHGlobalAnsi`
- `Marshal::StringToCoTaskMemUni`
- `Marshal::StringToHGlobalUni`

所有这些函数都会创建具有托管字符串值的本机字符串对象。这些方法都相当不言自明——`StringToBSTR` 创建一个新的 COM BSTR 实例。`StringToCoTaskMemAnsi` 和 `StringToHGlobalAnsi` 在 COM 堆或 Win32 全局堆上为字符串分配内存，并用托管字符串值的 ANSI 代码表示初始化此内存。`StringToCoTaskMemUni` 和 `StringToHGlobalUni` 转换为本机 Unicode 字符串，该字符串分配在 COM 堆或 Win32 全局堆上。

在所有这些情况下，都需要显式清理本机字符串。辅助类 `Marshal` 提供了以下用于清理的函数：

- `Marshal::FreeBSTR`
- `Marshal::FreeCoTaskMem`
- `Marshal::FreeHGlobal`

如果你只想转换为仅需短时间使用的 `const wchar_t*`，可以选择一种更方便、更快速的方法：头文件 `vcclr.h` 声明了一个名为 `PtrToStringChars` 的函数：

```cpp
interior_ptr<const wchar_t> PtrToStringChars(const String^ source);
```

使用此函数，你可以获取指向托管字符串 Unicode 字符的 `interior_ptr<const wchar_t>`。请注意，`PtrToStringChars` 的返回类型是 `interior_ptr<**const** wchar_t>`。内部指针指向的状态不得更改，因为托管字符串是不可变的（如第 2 章所述）。

如前所述，内部指针不能转换为本机指针；但是，存在从 `interior_ptr<const wchar_t>` 到 `pin_ptr<const wchar_t>` 的标准转换，以及从 `pin_ptr<const wchar_t>` 到 `const wchar_t*` 的标准转换。以下代码展示了如何使用 `PtrToStringChars`：

```cpp
#include <vcclr.h>

void NonBlockingNativeFunction(const wchar_t* wsz);
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**188**





```cpp
void ManagedFunction(String^ str)
{
    pin_ptr<const wchar_t> pinptrStr = PtrToStringChars(str);
    NonBlockingNativeFunction(pinptrStr);
}
```

如果你能确保托管字符串不会被长时间固定（尤其不要在阻塞函数调用期间固定），并且托管字符串的状态不会被修改，那么你应该选择这种方法，而不是调用前面提到的任何 `Marshal` 函数。这种方法可以节省为原生字符串数据分配内存、复制托管字符串状态以及释放临时字符串内存的开销。

下一版本的 Visual Studio（Orcas）将附带一些辅助模板，用于处理临时创建字符串的转换和清理工作。以下代码让你对这些辅助模板有个初步印象（请注意，在 Orcas 发布之前，细节可能会有所变化）：

```cpp
void MarshalingInOrcas()
{
    msclr::interop::marshal_context ctx;
    const char* sz = ctx.marshal_as<const char*, String^>(str);
    // ... 在 ctx 作用域内使用 sz ...
    // 在作用域结束时，marshal_context 的析构函数
    // 会释放用于封送处理的内存
}
```

**在定义数据成员时混合类型系统**

本章的剩余部分将介绍类型定义上下文中的类型系统互操作性。

当你定义原生类型或托管类型时，不能像在托管函数中定义参数或局部变量那样轻松地混合类型系统。例如，托管类型不能包含原生对象。以下代码无法编译：

```cpp
#include <string>

ref class ManagedClass
{
    std::string nativeString; // 编译器错误 C4368："不支持混合类型"
    // ...
};
```

在我介绍绕过此限制的方法之前，你应该先理解为什么存在此限制。如果原生类的实例可以作为托管类的子对象，那么该原生实例会随着包含它的托管对象一起被重定位。GC（垃圾回收器）并不知道指向该子对象的原生指针。因此，在托管对象及其原生子对象被重定位后，指向该子对象的原生指针都不会被更新。

例如，假设在原生子对象上调用了一个非静态函数。为了调用此函数，子对象的 `this` 指针必须被压入栈中。当该对象随其包含的托管对象一起被重定位时，`this` 指针不会被更新，因为运行时不知道任何原生指针。

要绕过此限制，你可以改为在托管类型中添加一个原生指针作为字段。这意味着你必须在构造函数和析构函数代码中显式地创建和删除原生对象，但这允许你混合类型系统：

```cpp
ref class ManagedClass
{
    std::string* pNativeString;
public:
    ManagedClass(std::string nativeString)
        : pNativeString(new std::string(nativeString))
    {}

    ~ManagedClass()
    {
        delete pNativeString;
    }

    // 对于包装原生对象的类，你还应该实现一个终结器。
    // 这将在第 11 章中介绍。
    // ... 此处省略其他不相关的成员 ...
};
```

现在，原生字符串的内存是在原生堆上分配的。因此，当 GC 压缩托管堆时，该字符串不会被重定位。

乍一看，似乎还有另一个问题。因为 `pNativeString` 是原生类型，程序员也可能尝试获取 `pNativeString` 的地址：

```cpp
ManagedClass^ mc = gcnew ManagedClass("1234");
std::string** ppNativeString = &mc->pNativeString;
```

当 `ManagedClass` 实例（包括 `pNativeString` 字段）被 GC 重定位时，`ppNativeString` 将不再指向 `pNativeString`，而是指向随机的其他内存。不过，这个问题实际上并不存在，因为前面代码示例中使用的表达式 `&mc->pNativeString` 返回的是一个 `interior_ptr`。如前所述，不存在从 `interior_ptr` 到原生指针的转换。因此，像前面代码示例那样将 `&mc->pNativeString` 赋值给 `ppNativeString` 是非法的，并且会导致编译器错误。

**在 C++ 类中引用托管对象**

当你定义原生类时，也会面临类似的限制。为了讨论这个限制以及如何克服它，我将实现一个原生类，它可以自动将已更改文件的内容写入控制台。来自 FCL 程序集 `System.dll` 的类型 `System::IO::FileSystemWatcher` 是完成此任务的有用工具。作为用于文件系统事件的 Win32 API 的包装器，它可以自动检测文件系统中的更改。然而，定义一个类型为 `FileSystemWatcher^` 的数据成员会导致编译器错误：

```cpp
// ChangedFileDumper.cpp
// 使用 "CL /c /clr ChangedFileDumper.cpp" 编译
#using <System.dll>
using System::IO::FileSystemWatcher;

class ChangedFileDumper
{
    FileSystemWatcher^ fsw; // 错误 C3265：不能在非托管 'ChangedFileDumper' 中声明托管 'fsw'
    // ...
};
```

由于 `ChangedFileDumper` 是一个原生类，它可以在任何类型的非托管内存中实例化。这包括 C++ 堆、COM 堆和栈。在所有这些情况下，GC 都不知道 `FileSystemWatcher^` 数据成员。因此，当 GC 确定未引用的对象时，既不会考虑这个跟踪句柄，也不会在垃圾回收期间实例被重定位时更新这个跟踪句柄数据成员。

一方面，原生类不能拥有类型为 `FileSystemWatcher^` 的字段是合理的；另一方面，`ChangedFileDumper` 类需要引用一个 `FileSystemWatcher` 实例，以便 `ChangedFileDumper` 的不同方法可以访问同一个 `FileSystemWatcher` 实例。Visual C++ 附带了一个名为 `msclr::gcroot` 的辅助模板，该模板在头文件 `msclr/gcroot.h` 中定义。这个辅助模板允许你解决这个问题：

```cpp
// ChangedFileDumper.cpp
// 使用 "CL /c /clr ChangedFileDumper.cpp" 编译
#include <msclr/gcroot.h> // 需要 msclr/gcroot.h
using msclr::gcroot;
#using <System.dll>
using System::IO::FileSystemWatcher;

class ChangedFileDumper
{
    gcroot<FileSystemWatcher^> fsw;
    // ...
};
```

模板 `gcroot` 有多个成员，允许你以方便的方式访问该对象。通常，可以将类型为 `gcroot<FileSystemWatcher^>` 的变量视为类型为 `FileSystemWatcher^` 的变量。例如，`gcroot<FileSystemWatcher^>` 有一个构造函数，它期望一个类型为 `FileSystemWatcher^` 的参数。这允许你用 `FileSystemWatcher^` 句柄初始化一个 `gcroot<FileSystemWatcher^>` 变量。以下代码使用此构造函数来实现 `ChangedFileDumper` 类的构造函数：

```cpp
ChangedFileDumper::ChangedFileDumper(std::string path)
    : fsw(gcnew FileSystemWatcher)
{
    fsw->Path = gcnew String(path.c_str());
}
```



在 `ChangedFileDumper` 类的主体中，`gcroot<FileSystemWatcher^>` 数据成员的使用方式就如同它是 `FileSystemWatcher^` 类型一样。请注意，`Path` 属性是 `FileSystemWatcher` 的一个属性，而不是 `gcroot` 的属性。之所以能这样使用，是因为 `gcroot` 模板重载了成员访问运算符（`operator->`），使其能够返回被包装的对象。

`gcroot` 模板还实现了一个转换运算符，可用于获取被包装的跟踪句柄。该运算符可用于在 `ChangedFileDumper` 的析构函数中释放 `FileSystemWatcher`：

~ChangedFileDumper()

{

delete (FileSystemWatcher^)fsw;

}

作为替代方案，你也可以使用名为 `msclr::auto_gcroot` 的模板。正如其名，该模板结合了 `gcroot` 和 `auto_handle`。一方面，它允许原生类型的数据成员引用托管对象。另一方面，它的析构函数确保被包装的托管对象被释放。要使用 `msclr::auto_gcroot`，你必须包含头文件 `msclr/auto_gcroot.h`。

由于 `FileSystemWatcher` 实现了 `IDisposable`，因此对于 `ChangedFileDumper` 类，使用 `auto_gcroot` 而非 `gcroot` 是合理的。以下代码展示了完整的应用程序：

// DumpChangedFile.cpp

// 使用 "cl /clr DumpChangedFile.cpp" 编译

#include <string>

#include <vcclr.h>

#include <msclr/auto_gcroot.h>

using msclr::auto_gcroot;

#using <System.dll>

using namespace System;

using namespace System::IO;

class ChangedFileDumper

{

[www.it-ebooks.info](http://www.it-ebooks.info/)

**192**



auto_gcroot<FileSystemWatcher^> fsw;

public:

ChangedFileDumper(std::string path)

: fsw(gcnew FileSystemWatcher)

{

fsw->Path = gcnew String(path.c_str());

}

void WaitForChangedFile(int timeout)

{

WaitForChangedResult^ res =

fsw->WaitForChanged(WatcherChangeTypes::Changed, timeout); if (!res->TimedOut)

DumpFile(res->Name);

}

void DumpFile(String^ name)

{

StreamReader sr(name);

Console::WriteLine(sr.ReadToEnd());

}

};

int main()

{

ChangedFileDumper cfd("c:\\tests");

cfd.WaitForChangedFile(60000); // 等待 1 分钟

};

**gcroot 和 auto_gcroot 的其他用途**

`gcroot` 和 `auto_gcroot` 模板还可以用于另外两种场景。正如在原生类的数据成员中使用跟踪句柄是非法的，定义跟踪句柄类型的全局变量也是被禁止的。同样的限制也适用于托管函数的静态变量。以下代码展示了这些限制：FileSystemWatcher^ fsw; // 错误："全局变量不能具有托管类型"

void f()

{

static FileSystemWatcher^ fsw = gcnew FileSystemWatcher();

// 错误："静态变量不能具有托管类型"

// ...

}

在这两种情况下，都可以使用 `gcroot` 来避免这些编译器错误。然而，正如我稍后将解释的，在这些情况下并不总是推荐使用 `gcroot`。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**193**

**关于 gcroot 和 auto_gcroot 的一般提示**

在使用 `gcroot` 和 `auto_gcroot` 模板时，有几个你应该了解的微妙陷阱。如前所述，在许多情况下，你可以像使用被包装的跟踪句柄类型一样使用 `gcroot` 或 `auto_gcroot` 变量。然而，在少数情况下，这是不可能的。例如，你不能通过 `gcroot` 或 `auto_gcroot` 变量调用默认索引属性。以下代码展示了一个示例：List<int>^ ints = GetIntListFromSomeWhere();

Console::WriteLine(ints[0]); // 合法

gcroot<List<int>^> ints2 = GetIntListFromSomewhere(); Console::WriteLine(ints2[0]);

// 编译器错误：gcroot 不支持 [] 操作 要解决此问题，你可以将 `gcroot` 变量转换为被包装的跟踪句柄类型，如下代码所示：

gcroot<List<int>^> ints2 = GetIntListFromSomewhere(); **List<int>^ ints3 = ints2;**

Console::WriteLine(ints3[0]); // 此选项合法 这种转换之所以可能，是因为 `gcroot` 实现了一个适当的转换运算符。`gcroot` 和 `auto_gcroot` 之间存在不一致性，即 `auto_gcroot` 不支持转换为被包装的跟踪句柄类型。要从 `auto_gcroot` 变量获取被包装的跟踪句柄，你必须调用成员函数 `get`：auto_gcroot<List<int>^> ints2 = GetIntListFromSomewhere(); List<int>^ ints3 = ints2.get();

Console::WriteLine(ints3[0]);

要判断 `gcroot` 或 `auto_gcroot` 变量是否实际引用了一个托管对象，或者仅仅包含一个 `nullptr` 引用，你可以使用以下表达式：if (!ints2)

...

或其肯定形式：

if (ints2)

...

然而，通过编写以下代码无法达到相同效果：if (ints2 == nullptr)

...

不幸的是，如果你使用 `auto_gcroot`，可能会遇到另一个陷阱。目前，`auto_gcroot` 有一个意外的到 `String^` 的转换。这可能导致以下非预期的行为：

void f1(String^ str) { }

[www.it-ebooks.info](http://www.it-ebooks.info/)

**194**



void f2()

{

auto_gcroot<FileSystemWatcher^> fsw = gcnew FileSystemWatcher(); f1(fsw);

// 这行代码本不应编译，因为 auto_gcroot 和 FileSystemWatcher 都不应能转换为 String^，但它确实编译通过了

}

**减少 gcroot 和 auto_gcroot 的开销**

基于 `gcroot` 或 `auto_gcroot` 变量的操作比基于跟踪句柄的操作要慢。关于每个 `gcroot` 或 `auto_gcroot` 实例以及每次使用 `operator->` 所导致的开销的详细描述，请阅读下面的边栏，标题为“gcroot 是如何实现的？”

为了最小化 `gcroot` 和 `auto_gcroot` 引起的开销，有以下两种优化策略：

• 尽可能避免定义 `gcroot` 变量。在许多情况下，实际上可以避免使用 `gcroot` 或 `auto_gcroot` 变量。例如，通常不需要定义全局 `gcroot` 变量，因为你可以改为定义一个托管类型的静态变量。另一种选择可能是通过将多个跟踪句柄组合到一个托管集合或自定义托管类型中，来减少 `gcroot` 和 `auto_gcroot` 变量的数量。拥有一个引用该托管集合或包含这些跟踪句柄的自定义托管类型实例的 `gcroot` 或 `auto_gcroot` 变量，比拥有许多 `gcroot` 或 `auto_gcroot` 变量更节省资源。

• 如果可能，避免通过 `operator->` 进行访问。`operator->` 很方便，但未必高效。与其多次通过 `operator->` 访问托管对象，不如使用 `gcroot` 的转换运算符或 `auto_gcroot` 的 `get` 函数一次获取被包装的句柄，然后使用这个被包装的句柄来访问托管对象。

**GCROOT 是如何实现的？**

`gcroot` 模板是一个辅助工具，广泛应用于使用 .NET 功能扩展经典 C++ 代码的项目，以及托管包装库的项目中。因此，有必要看看它的实现及其开销。

由于 `gcroot` 的目的是允许原生类的字段引用托管对象，因此它是一个原生类型的模板——而不是托管类型的。以下代码展示了 `msclr/gcroot.h` 中该模板的定义：

template <class T> struct gcroot

{

typedef System::Runtime::InteropServices::GCHandle GCHandle;

... 为清晰起见，此处省略其余成员 ...

};

[www.it-ebooks.info](http://www.it-ebooks.info/)



**195**



从模板定义中的 `typedef` 可以看出，内部使用了一个名为 `GCHandle` 的托管类型。`gcroot` 的构造函数通过调用静态函数 `GCHandle::Alloc` 来创建一个新的 `GCHandle`。由于 `GCHandle` 是托管类型，它不能作为原生结构体 `gcroot` 的数据成员。如果我现在不是在实现 `gcroot`，我就可以直接使用 `gcroot` 数据成员了。

为了在原生内存中引用 `GCHandle`，可以获取一个原生句柄。这个原生句柄的类型是 `System::IntPtr`，它与 `void*` 是二进制兼容的。与跟踪句柄或 `GCHandle` 不同，这种原生的 `void*` 可以用作 `gcroot`（一种原生类型）的数据成员。以下代码展示了 `gcroot` 的构造函数如何获取对象的原生句柄（这并非 `msclr/gcroot.h` 中的精确代码，但功能相同且更易于理解）：

```cpp
template <class T> struct gcroot
{
private:
    void* _handle;
public:
    gcroot(T t) {
        GCHandle gc_handle = GCHandle::Alloc(t);
        System::IntPtr native_handle = GCHandle::ToIntPtr(gc_handle);
        this->_handle = native_handle.ToPointer();
    }
    // 为清晰起见，此处省略其余成员...
};
```

创建 `GCHandle` 会在一个内部数据结构中分配内存，我稍后会讨论这一点。为了释放这块内存，析构函数会获取 `GCHandle` 对象并调用 `Free`：

```cpp
~gcroot() {
    GCHandle gch = GCHandle::FromIntPtr(IntPtr(this->_handle));
    gch.Free();
    this->_handle = 0;
}
```

为了访问原生句柄所引用的托管对象，你可以像使用跟踪句柄一样直接使用 `gcroot` 变量。为此，`gcroot` 提供了赋值运算符、`operator->` 的实现以及到跟踪句柄的转换运算符：

```cpp
template <class T> struct gcroot
{
    // 为清晰起见，此处省略其余成员...
    gcroot& operator=(T t) {
        GCHandle gch = GCHandle::FromIntPtr(IntPtr(this->_handle));
        gch.Target = t;
        return *this;
    }
    operator T () const {
        GCHandle gch = GCHandle::FromIntPtr(IntPtr(this->_handle));
        return static_cast<T>(gch.Target);
    }
    T operator->() const {
        GCHandle gch = GCHandle::FromIntPtr(IntPtr(this->_handle));
        return static_cast<T>(gch.Target);
    }
private:
    void* _handle;
};
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**196**



为了估算 `gcroot` 实例以及通过 `gcroot` 实例进行访问的开销，对 `GCHandle` 的内部实现有一定了解会很有帮助。正如 `gcroot` 代码所示，`GCHandle` 值只是临时创建的，要么是为了从跟踪句柄获取原生句柄，要么是为了从原生句柄获取跟踪句柄。一旦你获得了所需的句柄，`GCHandle` 值就不再需要了。将原生句柄映射到跟踪句柄的实际数据存储在一个专用的数据结构中。

这个数据结构是 `GCHandleCookieTable`，它在内部基于一个具有自描述名称 `System::Collections::Hashtable` 的类型。下图展示了 `gcroot` 实例、原生句柄、跟踪句柄、托管对象以及 `GCHandleCookieTable` 之间的关系。

当创建一个新的 `gcroot` 实例时，`GCHandle::Alloc` 会向 `GCHandleCookieTable` 添加一个新条目。`GCHandle::Free` 会移除该条目。每次使用 `operator->` 和转换运算符时，都必须从原生句柄创建一个 `GCHandle` 值。为此，工具必须查询 `GCHandleCookieTable`。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**197**

**在原生类中处理事件**

在当前版本的文件转储器应用程序中，主线程会一直等待，直到文件发生更改或达到 60 秒的超时时间。与其阻塞主线程，不如利用它让用户决定何时停止等待，同时让另一个线程处理文件修改。`FileSystemWatcher` 的 `EnableRaisingEvents` 属性提供了一种简单的方法来实现这一点。当 `EnableRaisingEvents` 属性设置为 `true` 时，`FileSystemWatcher` 会提供五个可以触发的事件。对于 `ChangedFileDumper` 类来说，感兴趣的事件是 `Changed` 事件。

如前所述，`gcroot` 和 `auto_gcroot` 模板重载了成员访问运算符（`operator->`），以便你可以轻松访问被包装的跟踪句柄的成员。这使你能够轻松调用被包装对象上的成员函数，或将 `EnableRaisingEvents` 属性设置为 `true`。然而，一旦你想通过 `auto_gcroot` 变量 `fsw` 注册一个事件，就会遇到另一个问题。以下代码将无法编译：

```cpp
class ChangedFileDumper
{
    auto_gcroot<FileSystemWatcher^> fsw;
public:
    ChangedFileDumper(std::string path)
        : fsw(gcnew FileSystemWatcher)
    {
        fsw->Path = gcnew String(path.c_str());
        fsw->EnableRaisingEvents = true;
        fsw->Changed +=
            gcnew FileSystemEventHandler(this, &ChangedFileDumper::OnChanged);
        // 错误 C3364: "委托构造函数的参数无效"
    }
private:
    void OnChanged(Object^ sender, FileSystemEventArgs^ e)
    {
        DumpFile(e->FullPath);
    }
    void DumpFile(String^ name)
    {
        StreamReader sr(name);
        Console::WriteLine(sr.ReadToEnd());
    }
};
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**198**



事件处理程序必须符合委托目标函数的要求。不幸的是，`ChangedFileDumper::OnChanged`（以及原生类的所有成员函数）不能用作委托目标。只有全局函数以及托管类型的静态和非静态方法才能充当委托目标。

为了解决这个问题，你可以创建一个提供目标函数的托管代理类。这样的代理类可以在 `ChangedFileDumper` 内部定义，因为原生类可以包含嵌套的托管类。为了避免在代理类中实现任何应用程序逻辑，它应该简单地将事件转发给原生类中的实际事件处理程序。

没有必要手动编写这样一个代理类的所有代码，因为 Visual C++ 在头文件 `msclr/event.h` 中提供了辅助宏。在你的类的公共区域内，你可以定义一个委托映射。宏 `BEGIN_DELEGATE_MAP` 和 `END_DELEGATE_MAP` 创建了委托映射的框架。对于应该在原生类中处理的每个事件，都应该在委托映射中出现一个条目。宏 `EVENT_DELEGATE_ENTRY` 生成这些条目。为了实例化用于注册或注销事件的委托，可以使用 `MAKE_DELEGATE` 宏。

这里展示的代码实现了与之前相同的应用程序，但现在使用了原生类和 `msclr/event.h` 中的宏：

```cpp
// DumpChangedFiles2.cpp
// cl /clr DumpChangedFiles2.cpp

#include <string>
#include <vcclr.h>
#include <msclr/auto_gcroot.h>
using msclr::auto_gcroot;
#include <msclr/event.h>
#using <System.dll>
using namespace System;
using namespace System::IO;

class ChangedFileDumper
{
    auto_gcroot<FileSystemWatcher^> fsw;
public:
    ChangedFileDumper(std::string path)
        : fsw(gcnew FileSystemWatcher)
    {
        fsw->Path = gcnew String(path.c_str());
        fsw->EnableRaisingEvents = true;
        fsw->Changed += MAKE_DELEGATE(FileSystemEventHandler, OnChanged);
    }

    BEGIN_DELEGATE_MAP(ChangedFileDumper)
        EVENT_DELEGATE_ENTRY(OnChanged, Object^, FileSystemEventArgs^)
    END_DELEGATE_MAP()

private:
    void OnChanged(Object^ sender, FileSystemEventArgs^ e)
    {
        DumpFile(e->FullPath);
    }
    void DumpFile(String^ name)
    {
        StreamReader sr(name);
        Console::WriteLine(sr.ReadToEnd());
    }
};

int main()
{
}
```


ChangedFileDumper cfd("c:\\tests");

Console::WriteLine("按回车键停止应用程序"); Console::ReadLine();

}

**委托映射的内部机制**

上述代码展示了在本机类型中处理事件所需的简单步骤。如果你使用 .NET 功能扩展现有代码，很可能会频繁使用委托映射。要理解委托映射是如何实现的，有必要了解这些宏展开后的内容。如下代码所示：

////////////////////////////////////////

// 由 "BEGIN_DELEGATE_MAP(ChangedFileDumper)" 创建

ref class delegate_proxy_type;

delegate_proxy_factory< ChangedFileDumper > m_delegate_map_proxy; ref class delegate_proxy_type

{

ChangedFileDumper * m_p_native_target;

public:

delegate_proxy_type(ChangedFileDumper* pNativeTarget) : m_p_native_target(pNativeTarget) {}

void detach() { m_p_native_target = 0; }

////////////////////////////////////////

// 由 "EVENT_DELEGATE_ENTRY(OnCreated, Object^, FileSystemEventArgs^)" 创建

[www.it-ebooks.info](http://www.it-ebooks.info/)

**200**



void OnCreated(Object^ arg0,FileSystemEventArgs^ arg1)

{

if(m_p_native_target == 0)

throw gcnew System::ArgumentNullException(

"委托调用失败：本机接收器未附加或"

"已从托管代理分离"

"(m_p_native_target == NULL)。提示：请检查本机接收器"

"是否被销毁或未正确构造"); m_p_native_target->OnCreated(arg0,arg1);

}

////////////////////////////////////////

// 由 "END_DELEGATE_MAP" 创建

};

如你所见，委托映射的宏定义了一个完整的嵌套 ref 类，名为 delegate_proxy_type，其中包含方法实现。为了将方法调用转发给本机类中的事件处理程序，delegate_proxy_type 需要一个指向本机目标对象的指针。因此，这个嵌套代理类有一个数据成员来存储这样的指针，以及一个用于适当初始化的构造函数。以下代码展示了代理类中管理指向本机目标对象指针的部分： ref class delegate_proxy_type

{

ChangedFileDumper * m_p_native_target;

public:

delegate_proxy_type(ChangedFileDumper * pNativeTarget)

: m_p_native_target(pNativeTarget)

{}

void detach() { m_p_native_target = 0; }

...

}

delegate_proxy_type 还有一个 detach 函数，用于重置指向本机目标的指针。这个函数对于后续的解释很重要。

函数 delegate_proxy_type::OnChanged 被用作委托目标函数。这个函数通过 EVENT_DELEGATE_ENTRY 宏添加到代理类中。对于委托映射中的每个 EVENT_DELEGATE_ENTRY，都存在这样一个目标方法： void OnChanged(Object^ arg0,FileSystemEventArgs^ arg1)

{

if(m_p_native_target == 0)

throw gcnew System::ArgumentNullException(

"委托调用失败：本机接收器未附加或"

"已从托管代理分离"

"(m_p_native_target == NULL)。提示：请检查本机接收器"

[www.it-ebooks.info](http://www.it-ebooks.info/)



**201**

"是否被销毁或未正确构造"); m_p_native_target->OnChanged(arg0,arg1);

}

在其实现中，OnChanged 会检查本机目标指针是否已被重置，如果是，则抛出 ArgumentNullException。在正常执行情况下，本机目标指针存在，调用可以转发给 m_p_native_target->OnChanged。

为了注册事件处理程序，必须创建嵌套 ref 类 delegate_proxy_type 的一个实例。这是通过 MAKE_DELEGATE 宏完成的。在前面的代码中，这个宏展开为以下内容：

gcnew FileSystemEventHandler(

m_delegate_map_proxy.get_proxy(this),

&delegate_proxy_type::OnChanged);

如你所见，传递的目标函数实际上是嵌套代理类的 OnChanged 方法。由于这是一个非静态方法，委托构造函数的第一个参数是应在其上调用 OnChanged 的对象。为了传递这个参数，使用了表达式 m_delegate_map_proxy.get_proxy(this)。m_delegate_map_proxy 是 ChangedFileDumper 的一个数据成员。它通过宏 BEGIN_DELEGATE_MAP 引入到本机类中：

delegate_proxy_factory< ChangedFileDumper > m_delegate_map_proxy; m_delegate_map_proxy 的类型是 delegate_proxy_factory < ChangedFileDumper >。

delegate_proxy_factory 是一个本机类的模板。由于它被用作 ChangedFileDumper 的数据成员，其析构函数将从 ChangedFileDumper 的析构函数中调用。delegate_proxy_factory 析构函数会调用代理类上的 detach。这样做是为了确保在本机类被销毁后，事件不会被转发。

**总结**

本机代码只能使用本机类型。托管代码既可以使用托管类型，也可以使用本机类型。因此，只有本机类型可用于定义充当本机代码和托管代码之间互操作性网关的函数。为了使本机类型可用于托管代码，C++/CLI 编译器会自动为本机类、结构体、联合体和枚举生成托管包装类型。托管类型不能在本机代码中使用，因为本机代码无法处理可能被重定位的实例。但是，为了临时允许本机代码访问托管堆上的内存，可以使用固定指针。在定义新类型时，你也必须注意限制。托管类的字段只能是指向本机类的指针。如果你希望本机类型的数据成员引用一个托管对象，则必须使用 gcroot 或 auto_gcroot 辅助模板。

虽然本章讨论了如何混合托管类型和本机类型，但下一章将重点讨论混合托管函数和本机函数，以及跨越托管-非托管边界的方法调用。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**此页有意留白**

[www.it-ebooks.info](http://www.it-ebooks.info/)

