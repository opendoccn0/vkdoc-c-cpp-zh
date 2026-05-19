# 第 5 章 定义托管类型

**每**个.NET 编程语言的首要任务之一，就是将源文件映射到包含自定义托管类型定义的程序集。本章讨论用于定义自定义托管类型的 C++/CLI 语言特性。

如果将.NET 的 CTS 与 C++类型系统进行比较，你会发现许多相似之处，但也存在不少差异。CTS 不支持 C++类型系统的某些特性。这些特性包括多重继承、保护继承和私有继承、const 成员函数、友元以及联合体。归根结底，你是否怀念这些特性并不重要；作为程序员，你必须利用可用的特性来完成任务。

另一方面，C++类型系统也不支持 CTS 的某些特性。

这些特性包括新型类型、新型类型成员以及对现有构造的改进。

图 5-1 展示了托管类型定义的架构。关键字 class 和 struct 已通过前缀进行了扩展，该前缀描述了要定义的托管类型的种类。ref class 用于定义自定义托管引用类型。托管接口使用关键字 interface class 定义。前缀 value 用于定义自定义值类型，而 enum class 则用于定义托管枚举类型。



**图 5-1.** *托管类型定义*

**73**

[www.it-ebooks.info](http://www.it-ebooks.info/)

**74**



**类型可见性**

如图 5-1 所示，托管类型定义可以包含可见性修饰符。在原生 C++ 中，库开发者通常将类型定义分为两种头文件：一种是与库一起部署的，另一种是仅用于构建库的。由于程序集中的元数据包含了构建时所需的所有信息，因此无需包含头文件，但必须通过 `#using` 指令或 `/FU` 编译器开关来引用该程序集，如第 3 章所述。

程序集包含描述所有类型的元数据；因此，有必要区分只能在程序集内部使用的类型和也能被其他程序集使用的类型。这是通过可见性修饰符实现的。CTS 支持公有和私有类型可见性。如果未使用可见性修饰符，则默认使用限制更严格的修饰符（私有）。

以下代码展示了两个简单的引用类型定义：一个包含实现细节（Pi 值）的私有类型，以及一个代表库功能的公有类型：

```cpp
// SomeReferenceTypes.cpp
// 使用 "CL /clr:safe /LD SomeReferenceTypes.cpp" 构建

private ref class MathConstants
{
public:
    static const double Pi = 3.141592658;
    // 你不应在代码中定义静态常量值
    // 此处仅因尚未介绍更好的解决方案而使用
};

public ref class Circle
{
    double radius;
public:
    Circle(double radius)
        : radius(radius)
    {}

    double CalculateArea()
    {
        return radius * radius * MathConstants::Pi;
    }
};
```

**友元程序集**

也可以显式地授予其他程序集访问所有私有类型的权限。这通常在单元测试场景中完成。可以使用命名空间 `System::Runtime::CompilerServices` 中的 `InternalsVisibleToAttribute` 来指定友元程序集，如下所示：

[www.it-ebooks.info](http://www.it-ebooks.info/)



**75**

```cpp
// SomeReferenceTypes2.cpp
// 使用 "CL /LD /clr:safe SomeReferenceTypes2.cpp" 构建

using System::Runtime::CompilerServices::InternalsVisibleToAttribute;
[assembly: InternalsVisibleTo("SomeReferenceTypes2UnitTests")];

private ref class MathConstants
{
public:
    static double Pi = 3.141592658;
};

public ref class Circle
{
    double radius;
public:
    Circle(double radius)
        : radius(radius)
    {}

    double CalculateArea()
    {
        return radius * radius * MathConstants::Pi;
    }
};
```

要访问私有成员，必须在 `#using` 声明中应用 `as_friend` 修饰符。

```cpp
// someReferenceTypes2UnitTests.cpp
// 使用 "CL /clr:safe someReferenceTypes2UnitTests.cpp" 构建

#using "SomeReferenceTypes2.dll" **as_friend**
using namespace System;

int main()
{
    // 访问私有类型
    Console::WriteLine("PI = {0}", MathConstants::Pi);
    Circle^ c = gcnew Circle(10);
    Console::WriteLine(c->CalculateArea());
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**76**



**值类型定义**

CTS 允许你定义自定义值类型。以下代码展示了一个示例：

```cpp
public value class Point
{
    int x;
    int y;
public:
    Point(int x, int y);
    void Move(int x, int y);
};
```

在大多数情况下，定义引用类型比定义值类型更可取。如第 2 章所述，你的客户端在使用你的值类型时必须考虑各种装箱陷阱。此外，值类型定义还有若干限制。值类型不支持继承。你既不能从另一个类型派生值类型，也不能将值类型用作基类。值类型的特殊成员函数（例如默认构造函数、复制构造函数、复制赋值的运算符以及析构函数）也不受支持。

复制构造函数、复制赋值运算符和析构函数不受支持，因为存在编译器无法保证这些函数被调用的场景。例如，当一个值被装箱时，既不会调用复制构造函数来创建装箱后的值，也无法保证析构函数会被调用。

当在相同时间段内需要大量实例时，定义托管值类型可能很有用。对于值类型，可以通过创建托管数组来一次性创建多个实例。当 V 是值类型时，表达式 `gcnew array<V>(100)` 会一次性为 V 的 100 个实例分配内存。然而，对于引用类型 R，表达式 `gcnew array<R^>(100)` 只会为 100 个跟踪句柄分配内存。所有实例都必须手动创建。

在这种情况下使用值类型还可以提高 GC 性能。对于值类型数组，只需要回收一个托管对象；而如果你创建一个包含 *n* 个元素的引用类型数组，并对其进行初始化，使得每个元素都指向引用类型的一个新实例，那么 GC 将不得不分别回收该数组以及每个实例。

由于值类型缺少默认构造函数，初始化值类型数组是一个快速操作，因为只需将整个内存设置为 0 值即可。如果元素类型有默认构造函数，则必须为数组的每个元素调用此构造函数。

C++ 托管扩展（Visual C++ 2002 和 2003 的 .NET 扩展）支持为值类型定义自定义默认构造函数。如果你使用 Visual C++ 2005 的编译器开关 `/clr:oldSyntax` 编译基于 C++ 托管扩展的代码，你

[www.it-ebooks.info](http://www.it-ebooks.info/)



**77**

仍然可以定义带有自定义默认构造函数的值类型。然而，这可能很危险，因为此类值类型的数组不会被 C# 编译器正确初始化。

C# 只是将值类型数组的每个元素保留为零初始化，即使元素类型支持默认构造函数也是如此。为了正确执行初始化，基类 `System::Array` 提供了 `Initialize` 方法，C# 程序员必须显式调用该方法。与 C# 不同，如果元素类型有默认构造函数，C++/CLI 会在数组初始化过程中自动调用此方法。

**托管枚举**

与 C++ 类型系统类似，CTS 支持将枚举作为一种独特的类型。要定义托管枚举，使用关键字 `enum class`。

```cpp
enum class Color
{
    Red = 1,
    Blue = 2,
    Yellow = 4
};
```

托管枚举与原生枚举之间存在一些你应该了解的差异。首先，托管枚举的值必须以类型限定的方式书写，如下行所示：

```cpp
Color c = Color::Red;
```

要为原生枚举实现类似的作用域限定行为，可以将它们定义为嵌套类型。在这种情况下，嵌套类型就是枚举字面量的命名范围。

托管枚举值的宽度默认为 `int` 的宽度，但可以通过类似继承的语法进行自定义。以下代码定义了一个 8 位宽的托管枚举：

```cpp
enum class Color : unsigned char
{ /*...*/ };
```

要定义枚举的宽度，可以使用 `bool` 类型，以及原始的有符号和无符号整数类型。

与原生枚举不同，托管枚举没有与 `int` 之间的标准转换。对于指定枚举类型宽度的原始类型，也不存在此类转换。必须使用强制转换，而不是标准转换。



当 C++/CLI 编译器生成托管枚举类型时，它会从 `System::Enum` 扩展一个类，而 `System::Enum` 本身派生自 `System::ValueType`。由于托管枚举类型隐式是一种值类型，它可以在栈上作为值进行实例化。这意味着当枚举值被强制转换或转换为跟踪句柄类型时，会发生装箱。例如，当枚举值传递给 `Console::WriteLine` 时，会调用重载方法 `WriteLine(Object^)`。为了将枚举值作为参数传递，会应用标准转换为 `Object^`，这也就意味着装箱。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**78**



为了执行控制台输出，`Console::WriteLine(Object^)` 会调用传入对象的 `ToString` 方法。`System::Enum` 为 `ToString` 实现了一个特殊的重载。你可以使用以下应用程序来探索 `Enum::ToString` 的行为：

```cpp
// managedEnum1.cpp
// 使用 "cl /clr:safe managedEnum1.cpp" 构建

enum class Color : unsigned char
{
    Red = 1,
    Blue = 2,
    Yellow = 4
};

using namespace System;

int main()
{
    Color c = Color::Red;
    Console::WriteLine(c);

    c = Color::Red | Color::Blue;
    Console::WriteLine(c);
}
```

执行此应用程序会产生一个可能令人惊讶的输出：Red

当值 `Color::Red` 传递给 `Console::WriteLine` 时，字面名称 Red 被写入控制台。`Enum::ToString` 能够从枚举类型的元数据中读取字面名称。当传递值 `Color::Red | Color::Blue` 时，则显示数值 3。

除了枚举字面量之外，`ToString` 重载还知道 `System::FlagsAttribute`。此属性可以应用于托管枚举，以表示按位或组合是有效值。当该属性应用于 `Color` 类型时，表达式 `(Color::Red | Color::Blue).ToString()` 会计算为 `Red, Blue`。以下是一段使用带有 `FlagsAttribute` 的枚举的代码：

```cpp
// managedEnum2.cpp
// 使用 "cl /clr:safe managedEnum2.cpp" 构建

using namespace System;

[Flags]
enum class Color
{
    Red = 1,
    [www.it-ebooks.info](http://www.it-ebooks.info/)
    C H A P T E R 5 ■ DEFINING MANAGED TYPES
    **79**
    Blue = 2,
    Yellow = 4,
    Orange = Red | Yellow,
    Green = Blue | Yellow,
    White = Red | Blue | Yellow
};

int main()
{
    Console::WriteLine(Color::Red | Color::Blue); // "Red, Blue"
    Console::WriteLine(Color::Red | Color::Yellow); // "Orange"

    String^ colorText = "\tBlue,\nYellow";
    Color c = (Color)Enum::Parse(Color::typeid, colorText);
    Console::WriteLine(c); // "Green"
}
```

`Enum::ToString` 在可能的情况下会使用组合值的字面量。在此示例中，`(Color::Red | Color::Yellow).ToString()` 计算为 `"Orange"`。`Enum::Parse` 可用于从字符串中解析出枚举值。如前面的示例代码所示，甚至包含空格的输入字符串也能被接受。

`Enum::Parse` 返回一个 `Object^`。由于托管枚举是值类型，解析出的枚举值会被装箱，并且 `Enum::Parse` 会返回一个指向装箱值的跟踪句柄。当调用者将装箱对象强制转换回托管枚举类型时，会发生拆箱。如第 2 章所述，装箱对象必须拆箱为正确的类型。即使托管枚举可以显式强制转换为 `int`，将装箱的枚举对象强制转换为 `int` 会在运行时导致 `System::InvalidCastException`。

**类型成员可见性**

在托管类型定义中，`class` 和 `struct` 会影响类型成员的默认可见性。

与原生 C++ 一样，`struct` 类型的默认可见性是 public，而 `class` 的默认可见性是 private。要定义具有其他可见性的成员，可以像往常一样使用关键字 `public`、`protected` 和 `private`。

在原生类型定义中，可以使用友元可见性的概念来定义对常规可见性规则的例外情况；友元声明明确允许同一项目中的一组类型或函数访问原本不可见的成员。CTS 没有友元构造，但有其他可见性替代方案。在 C++/CLI 中，可以使用可见性修饰符 `internal`、`public protected` 和 `protected private`。



具有内部可见性的类型成员可以被同一程序集中的所有代码访问。

与仅选择某些特殊类型和函数获得对私有成员的扩展访问权限（如 C++ 中的友元构造）不同，同一程序集中的所有类型都被允许访问内部成员。

变体 `public protected` 是 `protected` 和 `internal` 可见性的并集。这种 `public` 和 `protected` 关键字的组合包含一个限制较少的部分（`public`）和一个限制较多的部分（`protected`）。限制较少的部分描述了程序集内部的可见性。限制较多的部分描述了程序集外部的可见性。在程序集内部，所有类型都可以访问 `public protected` 成员；在程序集外部，只有派生类型可以访问 `public protected` 成员。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**80**



同样的思路催生了可见性修饰符 `protected private`。限制较少的部分（`protected`）意味着同一程序集中的派生类可以访问 `protected private` 成员。限制较多的关键字（`private`）则禁止从程序集外部进行访问。因此，`protected private` 是内部访问和受保护访问的交集。

嵌套类可以访问其包含类的所有成员。以下代码展示了程序集内部的成员访问选项：

```cpp
// TestVisibility.cpp

// compile with "CL /LD /clr:safe TestVisibility.cpp"

using namespace System;

public ref class Base

{

private: int iPrivate;

internal: int iInternal;

protected private: int iProtectedPrivate;

protected: int iProtected;

public protected: int iPublicProtected;

public: int iPublic;

ref class Inner

{

public:

void TestVisibility(Base^ base)

{

Console::WriteLine("{0}, {1}, {2}, {3}, {4}, {5}", base->iPrivate, base->iInternal, base->iProtectedPrivate, base->iProtected, base->iPublicProtected, base->iPublic);

}

};

void TestVisibility(Base^ base)

{

// 此处可以访问 Base 的所有成员

Console::WriteLine("{0}, {1}, {2}, {3}, {4}, {5}", base->iPrivate, base->iInternal, base->iProtectedPrivate, base->iProtected, base->iPublicProtected, base->iPublic);

}

};

public ref class Derived : Base

{

public:

void TestVisibility(Base^ base)

{

// 通过 Base^ 只能访问 internal、public protected 和 public 成员

[www.it-ebooks.info](http://www.it-ebooks.info/)



**81**

Console::WriteLine("{0}, {1}, {2}",

base->iInternal, base->iPublicProtected, base->iPublic);

}

void TestVisibility(Derived^ derived)

{

// 通过 Derived1^ 可以访问除 private 之外的所有成员

Console::WriteLine("{0}, {1}, {2}, {3}, {4}", derived->iInternal, derived->iProtectedPrivate, derived->iProtected, derived->iPublicProtected, derived->iPublic);

}

};

public ref class Unrelated

{

void TestVisibility(Base^ base)

{

// 通过 Base^ 只能访问 internal、public protected 和 public 成员

Console::WriteLine("{0}, {1}, {2}",

base->iInternal, base->iPublicProtected, base->iPublic);

}

};
```

程序集外部的成员可见性如下面的示例代码块所示，该代码依赖于前面的代码：

```cpp
// TestExternalVisibility.cpp

// CL /LD /clr:safe TextExternalVisibility.cpp

#using "TestVisibility.dll"

using namespace System;

public ref class ExternalDerived : Base

{

public:

void TestVisibility(Base^ base)

{

// 通过 Base^ 只能访问 public 成员

Console::WriteLine("{0}", base->iPublic);

}

void TestVisibility(ExternalDerived^ derived)

{

// 通过 ExternalDerived^ 可以访问除 private、protected private 和 internal 之外的所有成员

Console::WriteLine("{0}, {1}, {2}",

derived->iProtected, derived->iPublicProtected, derived->iPublic);

}

[www.it-ebooks.info](http://www.it-ebooks.info/)

**82**



};

public ref class ExternalUnrelated

{

void TestVisibility(Base^ base)

{

// 通过 Base^ 只能访问 public 成员

Console::WriteLine("{0}", base->iPublic);

}

};
```

**可见性与命名约定**



前面示例中的代码遵循了一些用于定义托管类型的常见命名约定。这些命名约定取决于类型的可见性。公有类型和私有类型的类型名称都使用 PascalCase 命名约定：名称的首字母以及名称中每个单词的首字母大写，其余字母小写。对于托管类，不应像基于 MFC 和 ATL 的代码中通常所做的那样，使用前缀 C。

数据成员的名称不使用特定于类型的前缀（匈牙利命名法）。你还应避免为数据成员使用前缀 `m_`。一些程序员使用下划线（`_`）前缀来表示私有成员，但这并非普遍做法。公有成员始终使用 PascalCase，而私有成员通常使用基于 camelCase 的名称。在 camelCase 名称中，首字母小写，名称中每个单词的首字母大写，其余字母小写。局部变量和参数名称也使用 camelCase。

此外，还有一些用于特殊情况的特殊前缀和后缀。例如，接口的名称以大写字母 I 开头，紧接着是一个 PascalCase 名称；异常类带有后缀 `Exception`；自定义属性类带有后缀 `Attribute`。

**方法**

在 .NET 领域中，托管类的成员函数通常被称为方法。为了简化方法的使用，C++/CLI 提供了一种用于方法声明和定义的语法，该语法与 C++ 中成员函数的语法非常相似。例如，在这两种环境中，都存在静态成员函数。然而，C++ 类型系统中的方法与 CTS 中的方法之间也存在一些根本性的差异。

为了通过引用传递托管类型，存在一种新的引用类型，称为*跟踪引用*。就像本机引用使用 & 符号定义一样，跟踪引用使用百分号（%）定义。以下代码展示了参数的按引用传递和按值传递：

```cpp
#include <iostream>

using namespace std;

using namespace System;

[www.it-ebooks.info](http://www.it-ebooks.info/)

C H A P T E R 5 ■ DEFINING MANAGED TYPES

**83**

public ref class MethodSamples

{

public:

void NativeByValArgs(int i, string str, string* pstr)

{

// 调用者将看不到所有这些更改

i = 10;

str = "123";

pstr = new string("123"); // 泄漏字符串对象！

}

void NativeByRefArgs(int& i, string& str, string*& pstr)

{

// 调用者将看到所有这些更改

i = 10;

str = "123";

pstr = new string("123"); // 调用者负责删除 pstr

}

void ManagedByValArgs(int i, String^ str)

{

// 调用者将看不到这些更改

i = 10;

str = gcnew String('a', 5); // GC 可以立即回收 String 的内存

}

void ManagedByRefArgs(int% i, String^% str)

{

// 调用者将看到这些更改

i = 10;

// 字符串的生命周期取决于此函数外部对 str 的使用

str = gcnew String('a', 5);

}

};
```

为了将现有的 C++ 代码编译为托管代码，对具有可变数量参数的函数的 C 风格支持仍然存在；但是，如果你定义一个新的托管函数，应考虑使用 C++/CLI 支持的替代概念。这种替代方案的语法也基于省略号（...），但除了省略号之外，还使用托管数组类型来定义参数。以下代码展示了如何使用这种新语法：

```cpp
Object^ CallAnyFunction( Object^ obj, String^ function, ... array<Object^>^ args )

{

if (!obj)

[www.it-ebooks.info](http://www.it-ebooks.info/)

**84**

C H A P T E R 5 ■ DEFINING MANAGED TYPES

throw gcnew ArgumentNullException("obj");

// 确定对象的类型

Type^ t = obj->GetType();

// 确定目标方法的 MethodInfo 对象

MethodInfo^ mi = t->GetMethod(function);

if (!mi)

throw gcnew ArgumentException("Function does not exist"); return mi->Invoke(obj, args);

}
```

对于参数 `args`，可以传递零个或多个任意跟踪句柄类型和任意托管值类型的参数。传递的托管值将被装箱，并且 `args` 数组中的 `Object^` 元素将引用装箱后的值。

如果函数被编译为本机代码，或者你希望允许本机调用者调用你的函数，则必须使用旧的 C 风格替代方案来处理可变参数函数。对于仅由托管客户端调用的托管函数，托管替代方案相比 C 风格的可变参数函数具有多个优势。它通常比使用 `va_start`、`va_arg` 和 `va_end` 等宏更容易使用。除此之外，这种替代方案是语言互操作的；其他 .NET 语言可以无缝地调用像 `CallAnyFunction` 这样的函数。

最后，这种方法是类型化的。除了 `array<Object^>^`，任何一维托管数组类型都可以使用。以下代码定义了一个可以接受任意数量 `int` 参数的函数：

```cpp
int Sum(... array<int>^ args)

{

int result = 0;

for each (int i in args)

result += i;

return result;

}
```

要调用这样的函数，只能传递 `int` 值或具有到 `int` 的标准转换的值。

**不支持默认参数**

C++ 类成员函数支持的一些特性在 CTS 的方法中不受支持。例如，你不能定义带有默认参数的方法。以下代码是非法的：

```cpp
ref class R

{

void f(int i = 10, int j = 20)

{ /* ... */ };

};
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

C H A P T E R 5 ■ DEFINING MANAGED TYPES

**85**

要模拟默认参数的行为，你必须实现单独的函数，这些函数将调用转发给真正的实现：

```cpp
ref class R

{

void f(int i, int j)

{ /* ... */ }

void f(int i)

{ f(i, 20); }

void f()

{ f(10, 20); }

};
```

**不支持 const 方法**

你应该注意的另一个限制是缺少 const 方法。牢记这个限制很重要，因为它会影响关键字 `const` 的其他传统用法。尽管可以定义类型为 `const T^` 的变量或参数，但这很少有用。

由于缺少 const 方法，你将无法在此类变量上调用*任何*方法。如果不强制转换掉 `const` 修饰符，你只能为变量分配新的引用，或者读取 const 成员变量。但是，在托管类型中，你不应定义 const 数据成员，下一节将对此进行解释。

**字段**

正如托管类型的成员函数通常被称为方法一样，托管类型的数据成员通常被称为*字段*。对于大多数字段，你可能会使用与本机 C++ 类中数据成员完全相同的语法。但是，还有一些额外的选项用于定义具有只读语义的字段。在 C++/CLI 中，你可以将非静态字段声明为 `initonly`。这允许你在构造函数的成员初始化列表或构造函数体内初始化该字段，但不能在外部初始化。

`initonly` 字段是语言互操作的。其他语言也支持这种构造。例如，等效的 C# 关键字是 `readonly`。此外，`initonly` 字段的只读特性不仅可以由编译器保证，还可以由 JIT 编译器保证。如果你试图在构造函数代码之外修改 `initonly` 字段，C++/CLI 和大多数其他 .NET 语言会返回编译器错误。但是，使用像 IL 汇编器（ILASM.EXE）或 `System::Reflection::Emit` API 这样的工具，你可以轻松绕过这种编译器级别的安全性，并生成试图修改 `initonly` 字段的代码。即使你这样做了，JIT 编译器也能检测到这种非法尝试，并抛出 `System::Security::VerificationException`，而不是盲目地执行这个非法操作。在沙盒执行的上下文中，这一点可能很重要。



对于静态字段，存在两种只读概念：文本字段（literal fields）和静态只读初始化字段（static initonly fields）。这些托管概念的典型用法是前面展示的 MathConstants 类中的 PI 值。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**86**



ref class MathConstants

{

public:

literal double Pi = 3.141592658;

static initonly double Pi2 = 3.14159268;

// 两种托管替代方案，何时应选择哪一种？

};

区分文本字段和静态只读初始化字段在程序集版本控制中至关重要。文本字段只能是编译时已知的固定值。当编译器在构建客户端程序集时使用文本字段，编译器会将字段的值直接嵌入到托管代码中。这意味着，若要使用修改后的文本值，客户端代码必须重新编译。

标记为 `static initonly` 的字段则不同。它们不会将字段值嵌入托管代码，而是发出通过字段名称访问该字段的 IL 指令。这使得 JIT 编译器能够确定静态只读初始化字段的值。当定义该字段的程序集更新，使静态只读初始化字段具有新值时，客户端将在新版本部署后自动看到新值，无需重新编译客户端。

请注意，尽管具有版本控制优势，静态只读初始化字段对 JIT 编译性能的影响很小；JIT 编译后的本机代码与使用文本字段时相同。因此，静态只读初始化字段通常是更受青睐的替代方案。然而，对于像 PI 和 E 这样的自然常数，其数值预计不会改变。因此，FCL 将它们定义为 `System::Math` 类中的文本字段。

**告别 const**

尽管 C++/CLI 允许定义静态和非静态的 const 字段，但我建议使用 initonly 字段代替 const 字段，并使用静态 initonly 字段或文本字段代替静态 const 字段。由于 CTS 本身不支持 const 字段，如果你定义 const 字段，C++/CLI 会使用 CTS 的特殊可扩展性特性（即所谓的可选签名修饰符）。这些签名修饰符会被其他 .NET 语言忽略。

此外，在 JIT 编译期间，它们不会被用于优化生成的代码或验证 IL 代码的类型安全性。

在实现托管类型时，const 仍然有意义的唯一场景是定义基本类型的 const 局部变量。以下代码展示了一个示例：
void R::f()
{
    const double PISquare = Math::PI * Math::PI;
    // ... 在此处对 PISquare 进行某些操作
}

**类型初始化**

由于静态只读初始化字段的值是在使用该字段的代码被 JIT 编译时解析的，因此无需在构建时指定静态只读初始化字段的值。然而，

[www.it-ebooks.info](http://www.it-ebooks.info/)



**87**

静态只读初始化字段的值必须在 JIT 编译器解析该字段之前确定。

为了实现这一点，.NET 引入了一种称为*类型初始化器*的新构造。根据 CLI 规范，类型初始化器由运行时“在该类型的任何静态字段首次访问时或之前”调用。（关于类型初始化时机的保证细节，请参考 CLI 规范中关于 `beforefieldinit` 修饰符的文档。）类型初始化器有时被称为*静态构造函数*，因为许多 .NET 语言（包括 C++/CLI 和 C#）允许使用类似构造函数的语法来定义类型初始化器。

以下代码展示了一个从配置文件中读取值的静态构造函数：
ref class TaxRates
{
public:
    static initonly float GermanVAT;
    static initonly float UKVAT;
    static TaxRates()
    {
        GermanVAT = float::Parse(ConfigurationManager::AppSettings["GermanVAT"]);
        UKVAT = float::Parse(ConfigurationManager::AppSettings["UKVAT"]);
    }
};

实现静态构造函数时，也必须考虑异常。为了讨论类型初始化期间发生的异常，我将回顾之前实现的静态构造函数。当找不到类似下面的配置文件时，表达式 `ConfigurationManager::AppSettings["GermanVAT"]` 的计算结果为 `nullptr`：

<configuration>
    <appSettings>
        <add key="GermanVAT" value="0.16"/>
        <add key="UKVAT" value="0.175"/>
    </appSettings>
</configuration>

当使用 `nullptr` 作为参数调用 `float::Parse` 时，它会抛出 `System::ArgumentNullException`。由于该异常未在构造函数内捕获，它将被调用者（运行时）处理。在这种情况下，该类型会被标记为不可用。导致 JIT 编译的代码将面临 `System::TypeInitializationException`。此后所有尝试以任何方式使用该类型的操作也会抛出 `TypeInitializationException`。由于开发者在实例化类型或使用其静态成员时很少预料到此类异常，因此不应允许从类型初始化器中抛出异常。

以下代码展示了如何在 TaxRates 类型初始化器中避免异常：
static TaxRates()
{
    if (!float::TryParse(ConfigurationManager::AppSettings["GermanVAT"], GermanVAT))
        GermanVAT = 0.16;
    if (!float::TryParse(ConfigurationManager::AppSettings["UKVAT"], UKVAT))
        UKVAT = 0.175;
}

[www.it-ebooks.info](http://www.it-ebooks.info/)

**88**



如果在字段声明中初始化了静态字段或静态只读初始化字段，C++/CLI 编译器会自动生成一个初始化该字段的静态构造函数。以下类演示了这一点：

ref class TaxRates
{
    static float GetConfigValue(String^ key, float defaultValue)
    {
        float value = 0.0f;
        if (!float::TryParse(ConfigurationManager::AppSettings[key], value))
            value = defaultValue;
        return value;
    }
public:
    static initonly float GermanVAT = GetConfigValue("GermanVAT", 0.16);
    static initonly float UKVAT = GetConfigValue("UKVAT", 0.175);
};

CLR 的实现确保了静态构造函数以线程安全的方式被调用。例如，如果一个线程试图访问托管类型的静态字段，而另一个线程正在执行该托管类型的初始化器，则第一个线程必须等待。

在极少数情况下，你可能希望确保即使不直接使用某个类型，其类型初始化器也能被调用。你可以通过调用 `System::Runtime::CompilerServices::RuntimeHelpers::RunClassConstructor` 并传入要预初始化的类型的类型信息对象来实现这一点。

**继承**

CTS 仅支持引用类型和接口的自定义继承。如图 5-2 所示，自定义值类型和托管枚举类型具有隐式基类；自定义值类型派生自 `System::ValueType`，托管枚举类型继承自 `System::Enum`。然而，这两种类型都不支持进一步继承——自定义值类型和托管枚举类型都不能用作基类。

**图 5-2.** *托管类型与继承*

[www.it-ebooks.info](http://www.it-ebooks.info/)



**89**

对于自定义引用类型，继承是强制性的。如果类定义不包含基类规范，则该类型隐式扩展 `System::Object`。接口没有隐式基类型。接口类型的跟踪句柄要么是 `nullptr`，要么指向一个对象，这意味着可以调用 `System::Object` 的方法。



一个 ref 类可以继承一个基类和任意数量的托管接口。基类用于反映 *is-a*（是一种）关系，而基接口则代表 *behaves-as*（行为像）关系。与 COM 接口类似，托管接口是一种指定一组操作的抽象类型。所有接口成员都隐式地是 public 和 abstract。一个托管接口可以有任意数量的基接口。接口支持按契约设计的方法。

实现某个接口的托管类必须为该接口的所有成员提供实现，包括所有基接口的成员；该类的使用者可以调用所有这些成员。

以下代码展示了一些接口和类的定义：
```cpp
public interface class I2DObject
{
    double CalculateArea();
};

public interface class IVisibleObject
{
    void Draw();
};

public ref class Shape
    : public IVisibleObject // 仅支持公有继承，关键字 public 可选
{
    /* ... */
};

public ref class Circle
    : Shape, I2DObject // 继承隐式为公有
{
    /* ... */
};
```

CTS 不支持私有或受保护继承。由于公有继承是托管类型的唯一选项，因此继承列表中的关键字 `public` 是可选的。

可以使用继承修饰符来指定类的继承选项。即使一个托管类没有纯虚函数，也可以将其定义为抽象类。这可以通过继承修饰符 `abstract` 来实现。

```cpp
public ref class Shape **abstract**
    : public IVisibleObject
{ /* ... */ };
```

如果类包含纯虚函数，则关键字 `abstract` 是强制性的。一个类也可以被标记为 `sealed`。在这种情况下，它不能用作基类，这意味着禁止进一步继承。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**90**



```cpp
public ref class Circle **sealed**
    : public Shape, public I2DObject
{ /* ... */ };
```

如果未使用任何继承修饰符，则该类可以被实例化和继承。

可以同时使用两种继承修饰符来定义一个仅包含静态成员的类。因此，这样的类通常被称为静态类。在 FCL 中，包含 PI、E 以及 sin、cos 等函数定义的 `System::Math` 类就被定义为一个静态类。

**继承与版本控制**

公有继承意味着基类开发者可以影响派生类的公有接口。派生类的开发者隐式地允许基类开发者向客户端可调用的操作集合中添加函数。这一点在跨组件场景中尤其需要考虑，因为在这种场景下，基类和派生类由不同的开发者控制和进行版本管理。.NET 能够通过简单地应用版本重定向（而非重新编译现有代码）来使用组件的更高版本，这可能会增加公有继承和版本控制方面出现问题的可能性。

为了理解可能发生的问题，考虑一个提供以下基类的类库：

```cpp
public ref class Base
{
public:
    void f();
};
```

该类库的使用者可以按如下方式继承一个类 `Derived`：
```cpp
ref class Derived : public Base
{
public:
    void g();
};

int main()
{
    Derived^ d = gcnew Derived();
    d->f();
    d->g();
};
```

如果基类库的下一个版本在基类中引入了一个函数 `void g()`，编译器仍然能够解析函数调用——但对于使用 `Derived` 对象的人来说，这种情况可能会导致误解。

```cpp
Derived^ d = gcnew Derived();
d->g(); // 调用 Derived::g
Base^ b = d;
b->g(); // 调用 Base::g，尽管调用是在同一个对象上进行的
```

[www.it-ebooks.info](http://www.it-ebooks.info/)



**91**

为了确保在构建派生类的下一个版本时至少能检测到这种歧义，编译器会发出一个 4 级警告。你可以使用关键字 `new` 来表示你意识到自己定义了一个与基类中同名的无关函数。这可以避免歧义警告。

```cpp
ref class Derived : public Base
{
public:
    void g() **new**;
};
```

**虚函数**

用虚函数扩展基类可能会导致更多问题。其中一些问题源于公有继承的本质；另一些问题则是因为 C++ 中虚函数的语法存在歧义空间。以下代码展示了 C++ 代码中存在的一种歧义：

```cpp
class Derived : public Base
{
public:
    void f();
};
```

如果只看到这个类声明，你无法判断函数 `f` 是否是虚函数。如果 `Base` 定义或继承了一个与 `Derived::f` 具有相同签名的虚函数 `f`，那么 `Derived::f` 会覆盖这个虚函数，因此 `Derived::f` 也是一个虚函数。这有时被称为隐式覆盖。在 C++ 中覆盖虚函数时，关键字 `virtual` 是可选的；`Derived::f` 覆盖了 `Base::f`，但并未明确声明这一点。

为了明确 `Derived::f` 是一个虚函数，你可以使用关键字 `virtual` 来定义该函数。然而，在这种情况下，仍然不清楚 `Derived` 是覆盖了 `Base::f` 还是引入了一个新的虚函数 `f`。

C++/CLI 为虚函数的声明引入了一种新语法。这种语法对于托管类型的虚函数是强制性的。如果你使用 `/clr` 或 `/clr:pure` 编译，也可以将此语法用于本机类。这种新语法被称为显式覆盖。这意味着关键字 `virtual` 不再是可选的；每当你声明一个虚函数时，都必须使用关键字 `virtual`。（这也意味着缺少此关键字是函数非虚的明确指示。）除了关键字 `virtual` 之外，声明还可以包含一个覆盖修饰符。图 5-3 展示了显式覆盖虚函数的语法。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**92**



**图 5-3.** *覆盖修饰符*

声明一个不带覆盖修饰符的虚函数意味着引入了一个新的虚函数，并且假定与基类中的虚函数没有冲突。如果基类有一个冲突的虚函数（例如，因为它是由基类库的更高版本引入的），你将收到一个编译器错误。以下代码给出了一个示例：
```cpp
ref class Base
{
public:
    virtual void f();
};

ref class Derived : public Base
{
public:
    virtual void f();
    // 错误 C4485: 'Derived::f' : 匹配基类 ref 类方法 'Base::f'，
    // 但未标记为 'new' 或 'override'
};
```

正如错误消息所提示的，有两种方法可以处理这个问题。其一，你可以决定基类库中的虚函数与此虚函数无关。在这种情况下，你必须使用覆盖修饰符 `new`。其二，你也可以决定你的 `Derived::f` 实现应该覆盖 `Base::f`。在这种情况下，关键字 `override` 是必需的。

当你声明你的虚函数与继承的同名虚函数无关时，你可能仍然希望覆盖基类中的虚函数。这可以通过命名覆盖来实现：

```cpp
ref class Base
{
public:
    virtual void f();
};
```

[www.it-ebooks.info](http://www.it-ebooks.info/)



**93**

```cpp
ref class Derived : public Base
{
public:
    virtual void f() new;
    // Derived::AnyOtherName 覆盖 Base::f
    virtual void AnyOtherName() **= Base::f**;
};
```

如下代码所示，继承自 `Derived` 类的程序员甚至可以提供对 `Base::f` 的进一步覆盖：

```cpp
ref class MoreDerived : Derived
{
public:
    virtual void AnyOtherName() override
    { /* ... */ }
};

int main()
{
    Base^ b = gcnew MoreDerived();
```



b->f(); // 调用 MoreDerived::AnyOtherName

}

如果不需要进一步重写，可以使用关键字 sealed 结合显式重写（sealed override）或命名重写（sealed = Base::f）。

由于自定义值类型不能用作基类，因此在值类型中定义新的虚函数没有意义。不过，重写从 System::Object 继承的虚函数是有意义的。以下代码定义了一个重写 Object::ToString 的值类型：

public value class Point

{

int x;

int y;

public:

Point(int x, int y);

virtual String^ ToString() override

{

return String::Format("({0} : {1})", x, y);

}

};

要定义纯虚函数，可以使用关键字 abstract、类似 C++ 的修饰符 = 0，或两者结合使用。重写修饰符 new abstract 定义了一个

[www.it-ebooks.info](http://www.it-ebooks.info/)

**94**



与继承的同名虚函数无关的抽象函数。本机类的纯虚函数与托管类的抽象函数之间存在细微差别。本机类的纯虚函数可以有实现；而托管类的抽象函数不能有实现。

**重写接口成员**

接口构成了实现者与客户端之间的契约。该契约包括接口及其成员的正式定义和语义描述。例如，考虑 FCL 中的 System::IComparable 接口。以下代码展示了 C++/CLI 语法中的正式定义：

public interface class IComparable

{

int CompareTo(Object^ o);

}

IComparable 的语义描述可以在 MSDN 文档中找到。它指定该接口用于确定类型实例的排序，并且必须实现 CompareTo，以满足以下要求：

• 如果参数 o 引用的对象与调用 CompareTo 的对象类型不同，则会抛出 System::ArgumentException。

• 如果调用 CompareTo 的对象小于作为参数传入的对象，则返回负值。

• 如果两个对象相等，或者对象与自身比较，则返回零。

• 如果调用 CompareTo 的对象大于作为参数传入的对象，或者传入的参数为空引用（nullptr），则返回正值。

要实现接口，必须将其所有成员实现为虚函数。

不允许使用重写修饰符 override（除非单个函数同时作为基类中虚函数的重写和接口实现）。以下类实现了 IComparable：

public ref class Person

: public IComparable

{

String^ name;

int age;

public:

Person(String^ name, int age)

: name(name), age(age)

{}

[www.it-ebooks.info](http://www.it-ebooks.info/)



**95**

virtual int CompareTo(Object^ obj)

{

if (!obj)

return 1; // 根据定义，任何对象与 nullptr 比较都更大 Person^ person = dynamic_cast<Person^>(obj);

if (!person) // 期望是 Person 对象

throw gcnew ArgumentException("obj");

int res = name->CompareTo(person->name);

if (res != 0)

return res;

return age.CompareTo(person->age);

}

};

如果希望防止不太重要的功能污染类的公共接口，可以将其实现为受保护或私有函数。这意味着客户端只能通过接口引用调用接口成员，而不能通过具体对象类型的引用调用。

要使用受保护函数实现接口成员，必须使用命名重写语法。

public ref class Person

: public IComparable

{

... 与之前相同 ...

**protected:**

virtual int CompareTo(Object^ obj) **= IComparable::CompareTo**

{

... 与之前相同 ...

}

};



受保护的实现允许派生类重写接口成员的实现。而私有实现则连这种权限都不提供。若要仅使用私有成员实现接口，必须像之前的示例那样使用命名重写。若要表明该函数不能在派生类中被重写，还必须在重写说明符中使用关键字 `sealed`。以下代码展示了一个示例：

```cpp
public ref class Person
: public IComparable
{
    // ... 与之前相同 ...
private:
    virtual int CompareTo(Object^ obj) sealed = IComparable::CompareTo
    {
        // ... 与之前相同 ...
    }
};
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**96**



然而，你应该考虑到，接口成员的私有实现并不能保证派生类不会提供该接口成员的自定义实现。通过再次继承该接口，派生类可以重新实现所有接口成员。

**接口是不可变的**

如果你是 COM 程序员，你一定知道这条黄金法则：COM 接口是不可变的。一个 COM 接口一旦部署，就不能更改。成员不能被移除或修改，因为接口的客户端可能依赖于这些成员。成员也不能被添加，因为根据客户端机器上安装的组件版本，调用新成员的客户端可能会调用一个只提供旧成员的组件。在所有此类情况下，行为都是未定义的。

在 .NET 中，接口的不可变规则并不那么广为人知，这很遗憾，因为它同样适用于 .NET 接口：*.NET 接口是不可变的*。不要移除、更改或向已部署的托管接口添加成员。

对于 .NET 接口，CLR 能够抛出一个定义明确的异常，而不是盲目地陷入未定义行为。虽然一个能精确描述问题的托管异常比随机地址的访问冲突要好，但这仍然是不期望发生的。

为了理解为什么 .NET 接口也是不可变的，重现一个异常场景会有所帮助。考虑以下简单的接口：

```cpp
// InterfaceLib.cpp
// 使用 "CL /LD /clr:safe InterfaceLib.cpp" 构建
public interface class ICar
{
    void Drive();
};
```

这个库的一个客户端可以这样实现：

```cpp
// UsingInterfaceLib.cpp
// 使用 "CL /clr:safe UsingInterfaceLib.cpp" 构建
#using "InterfaceLib.dll"
ref class Car : public ICar
{
public:
    virtual void Drive() {}
};
int main()
{
    Car car;
}
```

如果你构建了该库及其客户端，应该能够执行应用程序而不会抛出异常。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**97**

对于 InterfaceLib.dll 的下一个版本，假设向接口添加了一个新函数。

```cpp
// interfaceLib.cpp
// 使用 "CL /LD /clr:safe interfaceLib.cpp" 构建
public interface class ICar
{
    void Drive();
    void Refuel();
};
```

移除 `Drive` 方法或修改其签名显然会是一个重大变更。添加新方法也是一个重大变更。当针对旧版 DLL 构建的应用程序加载了新版本的 InterfaceLib.dll 时，将会抛出如下所示的 `TypeLoadException`：

```
未处理的异常：System.TypeLoadException: 程序集 'UsingInterfaceLib, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null' 中的类型 'Car' 的方法 'Refuel' 没有实现。
   在 main()
```

当 `main` 被 JIT 编译时，类型 `Car` 首次被使用。因此，必须准备好类型 `Car` 以便在托管代码中使用。此准备工作的部分内容是构建方法调度表，当通过接口调用方法时会用到该表。在此准备过程中，运行时检测到该类并未支持接口的所有方法。

因此，会抛出 `TypeLoadException`。

为了在基于接口的设计中解决这个问题，需要定义一个新的接口。这通常会导致接口名称带有数字后缀，例如 `ICar2`。

使用抽象基类，可以避免此处提到的版本控制问题影响类型命名。与接口的第一个版本等效，可以像这样定义一个抽象基类：

```cpp
public ref class ICar abstract
{
public:
    virtual void Drive() abstract;
};
```

当定义第二个版本时，它可以为所有新成员提供默认实现。

```cpp
public ref class ICar abstract
{
public:
    virtual void Drive() abstract;
    virtual void Refuel()
    { /* ... 默认实现放在这里 ... */ }
};
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**98**



由于新成员现在有了实现，类型可以在不抛出 `TypeLoadException` 的情况下被准备好。使用新版本库的旧客户端将自动使用默认实现。

一方面，抽象基类允许你在后续版本中扩展现有类型。另一方面，单一基类限制迫使开发者从抽象基类派生新类，而不是在现有类中实现接口。

在 FCL 的 2.0 版本中，微软通常更倾向于使用抽象基类而非接口。

例如，ADO.NET 1.0 和 1.1 的托管提供程序定义了一组接口，如 `IDbConnection` 和 `IDbCommand`，ADO.NET 数据提供程序必须实现这些接口；而在 2.0 版本中，你必须扩展诸如 `DbConnection` 和 `DbCommand` 之类的基类来实现 ADO.NET 提供程序。

**Has-A 关系**

除了 is-a 关系（通过基类实现）和 behaves-as 关系（通过基接口实现）之外，你还可以在托管类型之间定义 has-a 关系。只需向托管类添加一个字段即可建立 has-a 关系。

出于封装原因，不建议定义公共字段。然而，有时需要向客户端公开 has-a 关系。为了在不使用公共字段的情况下实现这一点，你可以定义属性。属性由元数据以及一个或两个访问器方法组成。对于属性的读取访问，会调用 *get 访问器* 方法。写入访问则被转换为对 *set 访问器* 方法的调用。一个属性可以同时拥有两个访问器方法，也可以只拥有其中一个。这意味着你可以定义只读属性、只写属性，以及既可读又可修改的属性。

在大多数 .NET 语言（包括 C++/CLI）中，属性可以使用类似字段的语法进行访问。在以下代码中，使用了托管数组的只读属性 `Length`：

```cpp
void DumpArray(array<Object^>^ arr)
{
    for (int i = 0; i < arr->Length; ++i)
        Console::WriteLine(arr[i]);
}
```

下一段代码展示了一个托管类 `Person`，它有两个属性：`Name` 和 `Age`。对于 `Name` 属性，访问器在类声明中实现。`Age` 的访问器仅在类中声明，并在类外实现。`Age` 属性的 setter 执行一致性检查；如果赋值的值小于 0 或大于 150，则会抛出 `System::ArgumentException`。

```cpp
public ref class Person
{
    // 属性的后备存储
    String^ name;
    int age;
public:
    property String^ Name
    {
        [www.it-ebooks.info](http://www.it-ebooks.info/)
        第 5 章 ■ 定义托管类型
        **99**
        String^ get()
        {
            return name;
        }
        void set(String^ newValue)
        {
            name = newValue;
        }
    }
    property int Age
    {
        // 这里，访问器方法仅声明，未实现
        int get();
        void set(int);
    }
};
// Age 访问器方法的实现
int Person::Age::get()
{
    return age;
}
void Person::Age::set(int newValue)
{
    if (newValue < 0 || newValue > 150)
        throw gcnew ArgumentException("newValue must be > 0 and < 150.");
    age = newValue;
}
```



对于许多属性实现而言，只需定义一个简单的后备存储字段、一个返回该字段的 get 访问器以及一个更新该字段的 set 访问器就足够了。C++/CLI 通过以下简单的属性语法简化了此类属性的定义：

public ref class Person

{

public:

property String^ Name;

... Age 属性的定义并非如此简单 ...

};

属性也可以声明为 virtual。这意味着属性的访问器函数是虚函数。与字段不同，属性可以是接口的成员。

为了处理一对 *n* 关系，通常会使用容器类型的属性。在最简单的情况下，这种容器类型是托管数组，但 FCL 也提供了许多其他容器类型。在命名空间 System::Collections 中，有几种容器

[www.it-ebooks.info](http://www.it-ebooks.info/)

**100**



类型。这些类型包括 ArrayList、Queue、Stack、SortedList 和 HashTable。所有这些集合都可以用于管理类型为 System::Object^ 的元素。当将这些集合与具体类型一起使用时，需要进行向下转换。这些转换要么是危险的（static_cast），要么是昂贵的（safe_cast）。当这些集合的元素类型是值类型时，使用这些集合还意味着大量的装箱和拆箱操作。

FCL 2.0 版本还包含了带有类型化集合类的命名空间 System::Collections::Generic。这些类基于*泛型*，这是一种类似模板的 .NET 特性，允许你定义和使用参数化类型。例如，有一种类型 List 表示动态大小的类型化列表。以下代码使用只读的 List<Person^> 属性来建立一对 *n* 关系：

using namespace System;

using namespace System::Collections::Generic;

public ref class Person

{

**List<Person^>^ friends;**

public:

Person()

: friends(**gcnew List<Person^>()**)

{}

property String^ Name;

property int Age;

**property List<Person^>^ Friends**

{ // 由于 Friends 是只读属性，因此不能是简单属性 List<Person^>^ get()

{

return friends;

}

}

};

int main()

{

Person^ george = gcnew Person();

george->Name = "George ";

george->Age = 26;

Person^ johnny = gcnew Person();

johnny->Name = "Johnny ";

johnny->Age = 33;

george->Friends->Add(johnny);

Console::WriteLine(george->Friends->Count);

}

[www.it-ebooks.info](http://www.it-ebooks.info/)



**101**

要从集合中检索元素，你可以使用 for each 构造，如下所示：

List<Person^>^ friends = george->Friends;

for each (Person^ p in friends)

DoSomethingWithPerson(p)

或者使用类似数组的语法，如下所示：

List<Person^>^ friends = george->Friends;

for (int i = 0; i < friends->Count; ++i)

DoSomethingWithPerson(friends[i]);

for each 迭代之所以可行，是因为 List 类型实现了 IEnumerable 接口。你可以在网上找到该接口及相关接口的各种实现，因此我在此不再赘述。for each 构造的一个重要限制是元素是不可变的，因此你无法修改它们。例如，以下代码可以编译，但不会修改列表的内容：

List<Person^>^ friends = george->Friends;

for each (Person^ p in friends)

p = gcnew Person();

在 List<Person^>^ 上使用类似数组的语法是可行的，因为 List 类型实现了所谓的默认索引属性。默认索引属性是下标运算符（operator []）的托管等效项。它是一个名为 default 的属性，并带有在方括号中提供的附加参数。如果你想实现自己的集合类，也应该考虑支持此功能。以下代码展示了一个简单的类，它实现了默认索引属性的两个重载：

ref class PersonCollection

{

// 内部数据存储与此无关

public:

**property Person^ default[int]**

{



Person^ get(int i)

{

// getter 的实现取决于内部存储

}

void set(int i, Person^ newValue)

{

// setter 的实现取决于内部存储

}

}

// 第二个重载是一个只读属性

**property Person^ default[String^]**

{

Person^ get(String^ name)

{

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 7](img/index-116_1.jpg)

**102**



// getter 的实现取决于内部存储

}

}

};

请注意，访问器方法具有额外的参数，这些参数与属性声明方括号内指定的参数类型相对应。

**组件**

Visual C++ 以及集成到 Visual Studio .NET IDE 中的其他 .NET 语言，对基于“has-a”关系的软件开发提供了复杂支持。使用设计器，你可以通过将项目从工具箱窗口（其中包含可用组件的面板）拖放到设计器上，轻松地向类中添加新字段。

在此上下文中，Visual Studio 和 FCL 使用了容易引起误解的术语 *组件*。对于大多数开发者来说，组件是一个可部署的可执行代码单元，例如 .NET 程序集、COM 服务器或 Win32 DLL。而在 Visual Studio 的上下文中，组件是一个可以通过设计器创建或由设计器使用的类。Visual C++ 对通用组件以及 Windows Forms UI 都提供了设计器支持。要向项目中添加新组件，请从“项目”菜单中选择“添加新项”，然后从“代码”类别中选择“组件类”，如图 5-4 所示。

**图 5-4.** *添加新组件*

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 8](img/index-117_1.jpg)



**103**

创建新组件时，会将两个文件添加到项目中。对于 SampleComponent，这些文件是 SampleComponent.h 和 SampleComponent.cpp。后者仅包含预编译头文件和 SampleComponent.h。这确保了组件类被编译。SampleComponent.h 在项目的默认命名空间中声明了 SampleComponent 类。向导生成的所有方法都在类声明内实现，因此 SampleComponent.cpp 通常保持不变。

你可以使用组件设计器或普通文本编辑器打开 SampleComponent.h。如果在文本编辑器中浏览 SampleComponent.h，你会看到 SampleComponent 类有一个名为 System::ComponentModel::Component 的特殊基类。Visual Studio 设计器支持需要此基类。SampleComponent 类有一个默认构造函数，这也是所有 Visual Studio 组件的要求。默认构造函数调用一个特殊方法 InitializeComponent。此方法负责初始化组件及其包含的项目。对于新创建的组件，InitializeComponent 几乎是空的——但是，如果你使用设计器修改组件，此方法将自动填充初始化代码。

组件头文件的默认编辑器是组件设计器。图 5-5 显示了新创建的 SampleComponent 的组件设计器。

**图 5-5.** *Visual C++ 组件设计器*

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 9](img/index-118_1.jpg)

**104**



工具箱窗口（位于组件设计器右侧）包含来自不同类别的一系列组件。“组件”类别包括各种有用的类型：BackgroundWorker 组件用于简化基于 Windows 的 UI 中异步操作的执行。使用 EventLog 组件，你可以将条目写入系统事件日志。ServiceController 组件可用于启动和停止操作系统服务进程。对于非服务进程，必须改用 Process 组件。

要将工具箱窗口中某个组件类的成员变量添加到你的新组件类中，只需将该组件从工具箱窗口拖放到设计器的 UI 上即可。一旦完成此操作，该组件的成员变量会自动添加到你的组件类中，并且在 InitializeComponent 中，会添加一行代码来实例化该组件并将引用分配给该成员变量。

组件实例的成员变量在组件设计器上表示为一个图标。图 5-6 显示了将 Process 组件拖放到设计器上后的 SampleComponent 设计器。请注意，SampleComponent 设计器显示了一个用于字段 process1 的图标。在 Visual Studio 窗口的右侧是“属性”窗口。无需编写代码来初始化 Process 组件的实例，你可以直接选择 process1 图标并在“属性”窗口中修改属性。所有在“属性”窗口中修改的属性最终都会在 InitializeComponent 方法中生成额外的源代码。为避免与组件设计器冲突，你不应手动修改 InitializeComponent。

**图 5-6.** *子组件和属性*

[www.it-ebooks.info](http://www.it-ebooks.info/)



**105**

属性被分组到类别中。对于 process1 字段，可用的类别有“设计”和“杂项”。*设计* 是一个通用类别，适用于添加到组件的所有字段。在此类别中，你可以更改字段的名称和可见性修饰符。更改字段的名称不会自动修改引用该字段的代码。因此，建议在将组件拖放到设计器上后立即更改此设置。

除了“设计”类别之外，所有类别都包含由组件类定义的属性。在图 5-6 中，属性 StartInfo 的类型是 ProcessStartupInfo^。由于 ProcessStartupInfo 本身是一个具有属性的托管类，你可以展开 StartInfo 属性来修改子属性。另请注意，所选属性的描述会显示在“属性”窗口的底部。对于图 5-6 中选中的属性 StartInfo，描述部分显示为 **StartInfo**

指定用于启动类的信息

要启动一个进程，你必须设置 FileName 属性并在 Process 实例上调用 Start。在设计器中可以将 FileName 属性设置为 EXE 文件的路径。要调用 Start 方法，你需要自己编写一些代码。在最简单的情况下，这是在构造函数中完成的。

**处理组件的事件**

组件的公共方法和属性允许从客户端到对象的调用。相反方向的通信也常常是必要的。例如，在启动进程的上下文中，获取有关已启动进程终止的信息也可能很有用。一种直接的方法是启动一个单独的线程，该线程等待进程终止，并在进程退出时从进程组件向其客户端执行回调。进程组件实际上支持此功能。此功能默认未启用，但你可以通过将 EnableRaisingEvents 属性设置为 true 来启用它。

为了在进程退出时执行回调，Process 组件公开了一个名为 Exited 的 *事件*。对于组件公开的事件，“属性”窗口支持第二种视图。图 5-7 显示了进程组件的“属性”窗口的事件视图。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 10](img/index-120_1.jpg)

**106**





**图 5-7.** *属性窗口的事件视图* 要处理事件，你可以在事件的文本框中写入事件处理函数的名称，然后按 Enter 键。另一种方法是，只需双击事件的文本框。在这种情况下，事件处理函数的名称将是组件变量的名称，后跟下划线 (_)，再后跟事件的名称。对于图 5-7 中显示的事件，这将是 `process1_Exited`。

当你使用属性窗口处理 `Exited` 事件时，设计器会自动向你的组件类添加一个空的事件处理函数。这样的事件处理函数如下所示：

```cpp
private: void process1_Exited(Object^ sender, EventArgs^ e)

{

}
```

事件处理函数的签名由事件指定。对于不同的事件，可能有不同的签名。然而，FCL 中所有事件处理函数的签名都遵循一个通用模式。事件处理函数的签名以 `void` 作为返回类型，并包含两个参数。第一个参数始终是 `Object^` 类型。它标识了触发该事件的实例。如果你使用同一个事件处理函数处理多个子组件的事件，这个参数会很有帮助。第二个参数包含事件特定的数据。对于不需要事件特定数据的事件（例如这里讨论的 `Exited` 事件），第二个参数使用 `EventArgs^` 类型。

**定义自定义组件类**

通过定义你自己的组件类，你可以让程序员在 Visual Studio 设计器中使用你的类。你可以将你的组件类集成到 Visual Studio .NET 中，这样你的类库的用户就能受益于前面提到的所有特性。

为了实现设计器支持，Visual Studio .NET 在内部使用了反射 API。例如，Visual Studio 会检索组件类属性的元数据，以动态地向属性窗口添加项目。为了允许将类集成到 Visual Studio .NET 设计器中，通常只需让你的类派生自 `System::ComponentModel::Component`，并通过 `System::ComponentModel` 命名空间中的自定义属性提供额外的元数据即可。下面的类展示了一个示例：

```cpp
public ref class FileDumper

: public Component

{

    int pagesDumped;

    void DumpPage(StreamReader^ sr, String^% line)

    {

        const int linesPerPage = Console::WindowHeight -1;

        const int charsPerLine = Console::BufferWidth -1;

        for (int i = 0; i < linesPerPage; ++i)

        {

            if (!line)

            {

                line = sr->ReadLine();

                if (!line)

                    break; // 流结束

            }

            if (line->Length <= charsPerLine)

            {

                Console::WriteLine(line);

                line = nullptr;

            }

            else

            {

                Console::WriteLine(line->Substring(0, charsPerLine));

                line = line->Substring(charsPerLine);

            }

        }

    }

public:

    [Category("Input")]

    [Description("要转储的文件名")]

    [DefaultValue("")]

    property String^ FileName;

    [Browsable(false)]

    property int PagesDumped

    {

        int get() { return pagesDumped; }

    }

    void Dump()

    {

        pagesDumped = 0;

        StreamReader^ sr = gcnew StreamReader(FileName);

        String^ line = nullptr;

        while (!sr->EndOfStream)

        {

            DumpPage(sr, line);

            ++pagesDumped;

            if (!sr->EndOfStream)

                Console::ReadKey();

        }

        sr->Close();

    }

};
```

这里实现的组件可用于将文件逐页转储到控制台。每写入一页后，都会从控制台读取一个按键，以确保用户可以读取文件的每个部分。

属性 `FileName` 有两个属性。当选中属性 `FileName` 时，在属性 `Description` 中传递的文本会显示在 Visual Studio 的属性窗口中。属性 `Category` 定义了该属性出现在属性窗口的哪个类别中。

属性 `Browsable` 用于定义属性 `PagesDumped` 不显示在属性窗口中。



要在组件设计器中使用 FileDumper，可以从工具箱窗口的上下文菜单中选择“选择项”，然后浏览到定义 FileDumper 组件类的程序集。完成此操作后，可以从工具箱窗口中选择 FileDumper 并将其拖放到另一个组件上，然后设置 FileName 属性。要转储文件，您需要编写一些代码来调用 FileDumper 对象上的 Dump 方法。使用所包含组件的代码通常编写在包含类的方法中。

**定义自定义事件**

FileDumper 可以不等待控制台按键，而是进行回调，将当完整页面被转储到控制台时应该发生什么交由客户端决定。为此，FileDumper 组件类可以提供一个 PageDumped 事件。客户端可以实现事件处理程序来像以前一样等待按键，但也可以选择显示一个消息框。甚至可以不处理该事件。在这种情况下，页面会一个接一个地写入控制台，而不会中断。

此处描述的回调是事件的典型使用场景。事件是一种特殊的类型成员，基于委托。委托是 CTS 中一种特殊的类型，与 C++ 中的函数指针有很多相似之处；它们可以存储用于调用函数的信息。然而，委托支持原生函数指针所不具备的各种其他功能。这些功能包括异步方法调用、动态方法调用和多播。异步方法调用和动态委托调用很少与事件实现结合使用。因此，此处不介绍这些功能。有关这些主题的更多信息，请查阅 MSDN 文档中关于“异步委托”和“Delegate.DynamicInvoke”的内容。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 11](img/index-123_1.jpg)



**109**

要理解委托，首先关注其与 C++ 函数指针的相似性会很有帮助。在 C++ 中，有两种函数指针概念。C++ 从其 C 语言根源继承了普通函数指针。这种函数指针的 typedef 通常如下所示：

// PFN 是一个指向带 int 参数并返回 bool 的函数的指针 typedef bool (*PFN)(int);

这样的函数指针可以指向全局函数和原生 C++ 类的静态函数。要指向原生 C++ 类的非静态函数，需要第二种指针概念，因为非静态函数有一个隐藏的 this 指针参数。这种函数指针称为指向成员函数的指针。以下代码展示了两个这样的指针，一个用于原生类型 T1 的成员函数，一个用于类型 T2：

// PT1FN 是一个指向 T1 的带 int 参数并返回 bool 的成员函数的指针 typedef bool (T1::*PT1FN)(int);

// PT2FN 是一个指向 T2 的带 int 参数并返回 bool 的成员函数的指针 typedef bool (T2::*PT2FN)(int);

委托统一了 C 函数指针和 C++ 指向成员函数的指针的概念。定义委托的语法与原生函数指针语法非常相似。

public delegate void SampleDelegate(int);

对于这一行代码，C++/CLI 编译器会生成一个类型，如图 5-8 所示。

**图 5-8.** *底层委托类型* 如图所示，生成的 SampleDelegate 有一个构造函数（名为 .ctor），该构造函数期望一个指向任何对象的跟踪句柄，以及一个原生 int（原生指针大小的类型）。如果目标函数是全局函数或静态函数，则期望传入 nullptr。对于非静态函数，则期望传入指向目标对象的跟踪句柄。第二个参数用于传递指向目标函数的指针。

以下代码实现了一个全局目标函数和一个非静态目标函数，并为这两个目标实例化了一个委托：

// delegates.cpp

// 使用 "cl /clr:safe delegates.cpp" 编译

public delegate bool SampleDelegate(int);

bool GlobalTargetFunction(int i)

{

[www.it-ebooks.info](http://www.it-ebooks.info/)

**110**



System::Console::WriteLine("全局目标"); return true;

}

ref class SampleTargetType

{

internal:

bool TargetMethod(int i)

{

System::Console::WriteLine("非静态目标？"); return false;

}

};

int main()

{

SampleDelegate^ d1 = gcnew SampleDelegate(&GlobalTargetFunction); SampleTargetType^ targetObj = gcnew SampleTargetType(); SampleDelegate^ d2 = gcnew SampleDelegate(targetObj,

&SampleTargetType::TargetMethod);

// ... 委托调用将在后面讨论 ...

}

根据目标函数的不同，委托创建的语法也不同。对于全局函数，没有要调用的对象。因此，只将函数指针作为构造函数参数传递。对于非静态方法，必须传递指向目标对象的句柄以及指向目标函数的指针。

对于委托的调用，也使用特殊的语法。如图 5-8 所示，委托类型 SampleDelegate 有一个名为 Invoke 的方法，其签名与委托本身相同。此方法实际调用委托目标。除了直接在委托上调用 Invoke 之外，更倾向于使用一种改编自函数指针调用语法的替代语言语法：

bool res = d1(10);

bool res2 = d2->Invoke(10); // 在 VC2005 中可行，但不推荐 如前所述，委托支持多播。对于委托定义，C++/CLI 定义了派生自 System::MulticastDelegate 的类，而 System::MulticastDelegate 本身又扩展了 System::Delegate。System::MulticastDelegate 充当委托的链表。System::Delegate 提供了可用于创建和控制多播委托的方法。例如，您可以将两个委托组合成一个多播委托：

SampleDelegate^ dCombined;

dCombined = safe_cast<SampleDelegate^>(Delegate::Combine(d1, d2)); 组合委托的另一种方法是使用 += 运算符：

SampleDelegate^ dCombined2 = nullptr;

dCombined2 += d1;

dCombined2 += d2;

[www.it-ebooks.info](http://www.it-ebooks.info/)



**111**

当使用 += 运算符时，C++/CLI 编译器会生成 IL 代码，该代码调用 Delegate::Combine 来组合两个委托，并将结果赋给操作的左侧。类似地，-= 运算符调用 Delegate::Remove 从多播委托的调用列表中移除一个委托。

当调用像 dCombined 这样的多播委托时，两个目标会按顺序被调用。多播调用的返回值和输出参数由最后一次调用决定；但是，您不应假设调用顺序。

如果您对每次单独调用的结果感兴趣，请调用辅助函数 GetInvocationList，该函数由委托类型从其基类 System::Delegate 继承而来。GetInvocationList 返回一个单播委托数组——每个数组元素对应多播委托的一个目标。

**事件处理程序委托**

在定义事件之前，您必须选择一个现有的事件处理程序委托，或者定义一个新的委托。事件处理程序委托的选择取决于应随回调传递的信息。如果没有传递特殊信息，可以使用 System::EventHandler 委托：

public delegate void EventHandler(Object^ sender, EventArgs^ ea); EventArgs 类型没有特定于实例的属性或字段。因此，不会通过 EventArgs 对象传递任何信息。它的唯一目的是确保 EventHandler 委托遵循事件处理程序委托的通用模式。

如果您想支持取消选项，可以使用 System::ComponentModel::CancelEventHandler：



`public delegate void CancelEventHandler(Object^ sender, CancelEventArgs^ ea);` 一种常见的模式是，为名为 `XXXEventHandler` 的委托定义一种派生自 `System::EventArgs` 的新类型 `XXXEventArgs`。`CancelEventArgs` 类型遵循此模式，因为它用于 `CancelEventHandler` 委托的签名中。`CancelEventArgs` 类具有布尔属性 `Cancel`，在事件处理程序实现中可将其设置为 `true`，以指示应取消某个操作。

对于 `PageDumped` 事件，应提供取消选项，并且应传递当前页码。因此，可以按如下方式定义自定义事件处理程序委托：

```cpp
public ref class PageDumpedEventArgs
    : public CancelEventArgs // 继承属性 Cancel
{
    int pagesDumped;
internal:
    PageDumpedEventArgs(int _pagesDumped)
        : pagesDumped(_pagesDumped)
    {}
public:
    property int PagesDumped
    {
        int get() { return pagesDumped; }
    }
};
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**112**



```cpp
public delegate void PageDumpedEventHandler(Object^ sender, PageDumpedEventArgs^ ea);
```

委托 `PageDumpedEventHandler` 有两个特征参数：一个用于发送者的 `Object^`，以及一个类型为 `PageDumpedEventArgs^` 的事件特定参数。`PageDumpedEventArgs` 类型包含在触发事件的代码与处理事件的代码之间传递的所有信息。

`PageDumpedEventArgs` 类从其基类 `CancelEventArgs` 继承读写属性 `Cancel`。`PageDumpedEventArgs` 自身定义了只读属性 `PagesDumped`。事件的目标函数可以使用 `PageDumpedEventArgs` 参数来读取 `PagesDumped` 属性并修改 `Cancel` 属性。触发事件的代码可以看到此修改。通常，按值传递给事件处理程序的信息应最终成为只读属性，而按引用传递的信息则应为派生自 `EventArgs` 的类型的读写属性。

当委托用于事件处理时，实例化委托并将其传递给组件是客户端的职责。组件可以将委托对象的句柄存储在成员变量中，并在需要触发事件时将其用于回调。

到目前为止，我们尚未讨论客户端如何传递委托。CTS 引入了一种新型类型成员，专门用于传递事件处理程序委托。这种类型成员称为 *event*。以下代码在 `FileDumper` 组件中定义了一个 `PageDumped` 事件：

```cpp
public ref class FileDumper
    : public Component
{
    int pagesDumped;
    void DumpPage(StreamReader^ sr, String^% line)
    { /* ... 与之前相同 ... */ }
public:
    [Category("Input")]
    [Description("要转储的文件名")]
    [DefaultValue("")]
    property String^ FileName;

    [BrowsableAttribute(false)]
    property int PagesDumped
    {
        int get() { return pagesDumped; }
    }

    [Category("Output")]
    [Description("当完整页面被转储时触发的事件")]
    event PageDumpedEventHandler^ PageDumped;

    void Dump()
    { /* ... 稍后讨论 ... */ }
};
```

[www.it-ebooks.info](http://www.it-ebooks.info/)



**113**

对于源代码中的这个新成员，C++/CLI 编译器会在托管的 `FileDumper` 类中生成五个新成员。首先，定义一个私有的后备存储字段。该字段是事件处理程序委托的跟踪句柄。由于该事件被定义为公共事件，因此定义了两个公共访问器方法。它们分别称为 `add_PageDumped` 和 `remove_PageDumped`。第一个函数通过将事件处理程序委托添加到调用列表来注册它；后一个函数则从调用列表中移除事件处理程序委托以取消注册。为了触发事件，第三个访问器方法 `raise_PageDumped` 被添加到 `FileDumper` 类中。此方法受保护，因为只应在 `FileDumper` 类或其派生类的实现中触发该事件。



最后，事件元数据将所有访问器方法绑定在一起：

.event specialname SampleLib.PageDumpedEventHandler PageDumped

{

.addon instance void SampleLib.FileDumper::add_PageDumped(

class SampleLib.PageDumpedEventHandler)

.removeon instance void SampleLib.FileDumper::remove_PageDumped(

class SampleLib.PageDumpedEventHandler)

.fire instance void SampleLib.FileDumper::raise_PageDumped(

object, class SampleLib.PageDumpedEventArgs)

}

要调用 raise_PageDumped 方法，你可以直接使用委托调用语法：void Dump()

{

pagesDumped = 0;

StreamReader^ sr = gcnew StreamReader(FileName);

String^ line = nullptr;

while (!sr->EndOfStream)

{

DumpPage(sr, line);

++pagesDumped;

if (!sr->EndOfStream)

{

**PageDumpedEventArgs^ ea = gcnew PageDumpedEventArgs(pagesDumped);** **PageDumped(this, ea); // 调用 raise_PageDumped(this, ea)** **if (ea->Cancel)**

**break;**

}

}

sr->Close();

}

事件的元数据（包括 Category 和 Description 属性）由 Visual Studio 读取，用于在属性窗口的事件视图中显示该事件，如图 5-9 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 12](img/index-128_1.jpg)

**114**



**图 5-9.** *属性窗口中的 PageDumped 事件* 双击 PageDumped 事件会向宿主组件添加一个新的事件处理函数。该事件处理函数具有由事件处理委托类型指定的签名。

private:

void fileDumper1_PageDumped( System::Object^ sender,

SampleLib::PageDumpedEventArgs^ ea)

{

}

除此之外，向导还会向 InitializeComponent 添加代码，以便将事件处理函数注册到事件中：

void InitializeComponent(void)

{

this->fileDumper1 = (gcnew SampleLib::FileDumper());

//

// fileDumper1

//

this->fileDumper1->FileName = "C:\\data\test.txt"; this->fileDumper1->PageDumped +=

**gcnew SampleLib::PageDumpedEventHandler(this,**

**&SampleComponent::fileDumper1_PageDumped);**

}

如果在不使用组件设计器的情况下使用 FileDumper 类，则必须手动编写事件处理函数以及注册代码。

**非平凡事件**

到目前为止讨论的事件语法被称为*平凡事件*。与平凡属性语法类似，编译器会自动提供后备存储字段和访问器方法。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**115**

还有一种非平凡事件语法，允许手动定义访问器方法。add 和 remove 访问器是必需的，但 raise 访问器是可选的。

非平凡事件通常用于 Windows 窗体控件。即使像 System::Windows::Forms::Button 这样简单的控件也有 69 个不同的事件。大多数客户端只对其中一个事件感兴趣——Click 事件。如果所有这些事件都实现为平凡事件，那么类中就会有 69 个用于不同事件后备存储的跟踪句柄字段。为了避免这种开销，可以使用自定义的后备存储。与 FileDumper 一样，Button 类（间接）派生自 System::ComponentModel::Component。除了前面讨论的设计器功能外，该基类还提供了这种自定义的事件后备存储。使用这种后备存储，事件可以按如下方式实现：public ref class FileDumper : public **Component**

{

**// 这是一个标识事件成员的虚拟对象** **static initonly Object^ eventPageDumped = gcnew Object();** int pagesDumped;

void DumpPage(StreamReader^ sr, String^% line)

{ /* ... 与之前相同 ... */ }

public:

event PageDumpedEventHandler^ PageDumped

{

void **add**(PageDumpedEventHandler^ handler)

{

Component::Events-> **AddHandler(eventPageDumped, handler)**;

}

void **remove**(PageDumpedEventHandler^ handler)

{

Component::Events-> **RemoveHandler(eventPageDumped, handler)**;

}

void **raise**(Object^ sender, PageDumpedEventArgs^ ea)

{

PageDumpedEventHandler^ handler =



(PageDumpedEventHandler^)**Component::Events[eventPageDumped]**; if (handler != nullptr)

handler(sender, ea);

}

}

void Dump()

{ /* ... 与之前相同 ... */ }

};

[www.it-ebooks.info](http://www.it-ebooks.info/)

**116**



**总结**

如果你使用 .NET 来定义一个映射问题域的类型系统，就必须了解 .NET 的 CTS 所提供的功能。CTS 的许多功能允许你定义所定义类型之间的关系。通过继承，你可以定义“是一个”关系。接口允许不同的类型支持相同的操作（“行为如同”关系）。字段可以建立“有一个”关系。在下一章中，你将学习如何实现特殊的成员函数，如构造函数和析构函数。

[www.it-ebooks.info](http://www.it-ebooks.info/)

