# 第 6 章 类和结构体

由于你已经了解了 C++ 中类（和结构体）的基本处理方式，本章将重点介绍本机类与托管类之间的区别。由于 C++ 类型系统在 C++/CLI 中与托管类型系统并存，因此你应该记住，C++ 的行为在 C++/CLI 本机类型中仍然有效且正确。

结构体与类相同，区别在于结构体的成员默认是公共的，而类的成员默认是私有的。此外，结构体的继承默认是公共的，而类的继承默认是私有的。为避免不必要的重复，我将仅使用术语*类*，并且应理解为同时指代两者。

总体来看，主要区别在于存在多个类别的类，并且这些类别的类在许多情况下行为不同。第 2 章已经讨论过这一特性。有引用类型和值类型。本机类型将构成第三种类别。

另一个关键区别是继承模型。C++ 支持的继承模型是多继承。在 C++/CLI 中，托管类型支持一种受限形式的多继承，涉及多个接口的实现，但不支持类的多继承。对于任何给定的类，只能指定一个类作为直接基类型，但（出于所有实际目的）可以实现无限数量的接口。第 9 章将更深入地解释这一差异背后的理念。

C++/CLI 类还受益于一些语言支持，用于属性和事件的常见设计模式。这些将在第 7 章中详细讨论。

由于垃圾回收器的性质，C++/CLI 中的对象清理有所不同。除了 C++ 析构函数之外，C++/CLI 类还可以拥有析构函数和/或终结器来处理清理工作。你将了解它们的行为方式、析构函数与 C++ 本机析构函数的不同之处，以及何时定义析构函数和终结器。

同样在本章中，你将了解托管类和本机类，以及如何在本机类中包含托管类，反之亦然。你还将探索一个 C++/CLI 类，它实现了一个类似 Scrabble 的游戏，以说明类以及第 5 章中讨论的基本类型。

本章中的许多信息同样适用于值类和引用类。

值类不参与继承，并且在复制（如第 2 章所述）和销毁时具有不同的语义，但在其他方面，它们的行为与引用类型类似。除非另有说明，否则除了本段和表 6-1 中提到的差异外，您应假定这些信息同样适用于值类型和引用类型。为便于参考，引用类型与值类型之间的差异如表 6-1 所示。

**表 6-1. 值类型与引用类型的差异**

| 特性 | 引用类型 | 值类型 |
| :--- | :--- | :--- |
| **存储位置** | 托管堆上。 | 栈上，或结构或类中的成员。 |
| **赋值行为** | 句柄赋值会创建指向同一对象的另一个引用；如果存在复制构造函数，则对象类型的赋值会复制整个对象。 | 复制对象数据，无需使用构造函数。 |
| **继承** | 隐式继承自 `System::Object` 或显式继承自恰好一个引用类型。 | 隐式继承自 `System::ValueType` 或 `System::Enum`。 |
| **接口** | 可实现任意多个接口。 | 可实现任意多个接口。 |
| **构造函数与析构函数** | 会生成默认构造函数和析构函数，但不会生成复制构造函数（不同于本机类型）。您可以定义默认构造函数或带参数的构造函数。您可以定义默认析构函数。 | 会生成默认构造函数和析构函数，但不会生成复制构造函数。您不能定义自己的默认构造函数或复制构造函数。您可以定义带参数的构造函数。您不能定义默认析构函数。 |

## 构造函数与初始化

托管类型中的构造函数的工作方式与本机类型的构造函数基本相同。但有一些值得提及的差异。在构造函数中，您通常会初始化类的成员。然而，经验告诉程序员，C++语言对构造和初始化的支持存在一些局限性。例如，许多初始化实际上是类级别的初始化，而非实例级别的初始化。C++/CLI 通过增加对静态构造函数的支持来解决这个问题，静态构造函数在类被使用之前运行一次。它们永远不会从代码中调用，而是在类首次使用之前的某个时刻由运行时调用。

您还将在本章中看到两种新类型的常量值。第一种是文本字段（literal field）。文本字段非常类似于类中的静态 const 值。在本章中，我将解释为什么在托管类型中文本字段优于静态 const 值。第二种常量是 initonly 字段。initonly 字段仅在构造函数执行完毕后被视为常量值。这允许您在构造函数中对其进行初始化，同时在其他代码中强制该变量的恒定性。

值类型的行为就像它们有一个默认构造函数一样，并且始终有一个默认值，该值是调用默认构造函数的结果。实际上，值类型的数据只是被清零。不会为值类型生成实际的构造函数函数体。默认构造函数是自动创建的，事实上，如果您尝试创建一个，编译器会报告错误。

引用类型不需要实现默认构造函数，尽管如果它们没有定义任何构造函数，则会隐式创建一个默认构造函数，就像经典 C++ 中一样。这个构造函数实际上并不执行任何实际工作；CLR 会在创建任何托管对象时自动将其清零，而无需实际调用构造函数。

## 静态构造函数

*静态构造函数*或*类构造函数*是类中的一个静态方法，在类首次被访问之前调用。静态构造函数处理任何类级别的初始化。

在经典 C++ 中，如果你希望代码在类首次加载时运行，例如在应用程序启动时，你通常会定义一个带有构造函数的类，并将该类设为另一个类的静态成员。外围类的静态初始化会调用该成员的构造函数，如清单 6-1 所示。

**清单 6-1. 使用静态初始化**

```cpp
// startup_code.cpp
#include <stdio.h>

class Startup
{
public:
    Startup()
    {
        // 初始化。
        printf("正在初始化模块。\n");
    }
};

class N
{
    static Startup startup;
    N()
    {
        // 利用预初始化状态。
    }
};
```

或者，你可以使用一个初始化为零的静态计数器变量，并在类构造函数中编写代码来检查该计数器，以判断该类是否曾被使用过。在此类函数中，你需要小心处理线程安全问题，确保计数器仅通过原子操作修改，或对整个函数加锁。然后，你可以选择仅在创建第一个实例时运行某些初始化代码。C++/CLI 以静态构造函数的形式为这种常见设计模式提供了语言支持，如清单 6-2 所示。

**清单 6-2. 使用静态构造函数**

```cpp
// static_constructor.cpp
using namespace System;

ref class C
{
private:
    static String^ data;
    static C()
    {
        Console::WriteLine("C 静态构造函数被调用。");
        data = "已初始化";
    }
public:
    C()
    {
        Console::WriteLine("C 构造函数被调用。");
        Console::WriteLine(data);
    }
};

int main()
{
    Console::WriteLine("main 方法");
    C c1;
    C^ c2 = gcnew C();
}
```

以下是清单 6-2 的输出：

```
C 静态构造函数被调用。
main 方法
C 构造函数被调用。
已初始化
C 构造函数被调用。
已初始化
```

静态构造函数应为私有，且不能接受任何参数，因为它由运行时调用，用户代码无法调用。

你不能定义静态析构函数；不存在这样的东西。这很合理，因为在程序中，没有一个时刻类型会变得不可用，以至于调用默认析构函数有意义。

## 引用类型和值类型的复制构造函数

与原生类型不同，引用类型不会自动获得复制构造函数和赋值运算符。如果需要，可以显式创建它们。这些函数对于引用类型来说并不总是有意义，因为引用类型通常不表示可被复制或赋值的值。

值类型可以自动复制和赋值。它们的行为就像拥有复制其值的复制构造函数和赋值运算符一样。

## 文本字段

在托管类中，当使用 `#using` 指令调用时，`const` 字段不被视为常量。

你可以通过使用 `literal` 修饰符声明常量值，使其即使在以这种方式调用时也被视为常量。这样创建的文本字段具有与静态字段相同的可见性规则，并且是一个编译时常量值，不可更改。其声明方式如清单 6-3 所示。

**清单 6-3. 声明文本**

```cpp
ref class Scrabble
{
    // 文本是在类体中可初始化的常量。
    literal int TILE_COUNT = 100; // 方块总数
    literal int TILES_IN_HAND = 7; // 每手方块数
    // ...
};
```

文本字段允许在类声明中直接包含初始化器。初始化的值必须在编译时可计算。`literal` 作为修饰符添加在与 `static` 相同的位置，即其他修饰符之后（见清单 6-4），但在变量名之前；`literal` 被视为存储类说明符。

**清单 6-4. 初始化文本**

```cpp
// literal.cpp
using namespace System;

ref class C
{
    literal String^ name = "Bob";
public:
    C()
    {
        Console::WriteLine(name);
    }
    void Print()
    {
        Console::WriteLine(name);
    }
};

int main()
{
    C^ c = gcnew C();
    c->Print();
}
```

在字面字段的初始化中，可以使用字面值（例如 100 或 'a'）、字符串字面量、编译时常量以及之前定义的字面字段。字面字段不是静态的；不要为其使用关键字 `static`。然而，由于它们不是实例数据，因此可以像静态字段一样通过类来访问，如清单 6-5 所示。

**清单 6-5. 访问字面量**

```cpp
// literal_public.cpp
using namespace System;

ref class C
{
public:
    literal String^ name = "Bob";
    C()
    {
        Console::WriteLine(name);
    }
    void Print()
    {
        Console::WriteLine(name);
    }
};

int main()
{
    C^ c = gcnew C();
    c->Print();
}
```

## CHAPTER 6: CLASSES AND STRUCTS

`Console::WriteLine(name);`

}

};

**123**

```cpp
int main()
{
    C^ c = gcnew C();
    c->Print();
    // 通过类访问：
    Console::WriteLine( C::name );
}
```

之所以需要字面字段，是因为编译器在解释通过 `#using` 语句从已编译程序集导入到应用程序中的静态常量字段时存在局限性。编译器无法将静态常量字段视为编译时常量。字面字段在程序集中以不同的方式标记，并且可以被识别为编译时常量，因此它们可以在任何需要编译时常量值的地方使用，例如非类型模板参数和本机数组大小中。清单 6-6 展示了一个简单的类，其中声明并初始化了一个静态常量和一个字面成员，清单 6-7 展示了它们在另一个程序集中使用时行为的差异。

### 清单 6-6. 定义静态常量和字面量

```cpp
// static_const_vs_literal.cpp

// 编译方式：cl /clr /LD static_const_vs_literal.cpp public ref class R
{
public:
    static const int i = 15;
    literal int j = 25;
};
```

### 清单 6-7. 编译静态常量和字面量

```cpp
// static_const_main.cpp

#using "static_const_vs_literal.dll"

template<int i>
void f()
{ }

int main()
{
    int a1[R::i]; // 错误：静态常量 R::i 不被视为常量。
    int a2[R::j]; // 正确
    f<R::i>(); // 错误
    f<R::j>(); // 正确
}
```

**124**

## CHAPTER 6: CLASSES AND STRUCTS

如你所见，当在另一个程序集中引用时，静态常量值不会被解释为编译时常量。

```
Microsoft (R) C/C++ Optimizing Compiler Version 14.00.50727.42
for Microsoft (R) .NET Framework version 2.00.50727.42
Copyright (C) Microsoft Corporation. All rights reserved.

static_const_main.cpp
static_const_main.cpp(13) : error C2057: expected constant expression
static_const_main.cpp(13) : error C2466: cannot allocate an array of constant si ze 0
static_const_main.cpp(13) : error C2133: 'a1' : unknown size
static_const_main.cpp(16) : error C2975: 'i' : invalid template argument for 'f'
, expected compile-time constant expression
static_const_main.cpp(5) : see declaration of 'i'
```

另一方面，如果你将相同的代码作为源代码包含进来，而不是引用已生成的程序集，那么 `static const` 将使用标准 C++ 规则进行解释。

### initonly 字段

现在假设我们有一个无法在编译时计算出的常量值。我们不用 `literal` 标记它，而是使用 `initonly`。声明为 `initonly` 的字段只能在构造函数（或静态构造函数）中修改。这使得它在使用 `const` 会导致初始化代码无法编译的情况下非常有用（参见清单 6-8）。

### 清单 6-8. 使用 initonly 字段

```cpp
// initonly.cpp

using namespace System;

ref class R
{
    initonly String^ name;
public:
    R(String^ first, String^ last)
    {
        name = first + last;
    }

## CHAPTER 6: CLASSES AND STRUCTS

**125**

    void Print()
    {
        name = "Bob Jones"; // 错误！
        Console::WriteLine(name); // 正确
    }
};

int main()
{
    R^ r = gcnew R("Mary", "Colburn");
    r->Print();
}
```

清单 6-8 的编译输出如下：
```
Microsoft (R) C/C++ Optimizing Compiler Version 14.00.50727.42
for Microsoft (R) .NET Framework version 2.00.50727.42
Copyright (C) Microsoft Corporation. All rights reserved.

initonly.cpp
initonly.cpp(17) : error C3893: 'R::name' : l-value use of initonly data member is only allowed in an instance constructor of class 'R'
```

如果 `initonly` 字段是静态的，则允许使用初始化器，如清单 6-9 所示。

### 清单 6-9. 初始化静态 initonly 字段

```cpp
// initonly_static_cpp

using namespace System;

ref class R
{
public:
    static initonly String^ name = "Ralph"; // 正确
    // initonly String^ name = "Bob"; // 错误！
    // 类的其余声明
};
```

`initonly` 修饰符可以出现在 `static` 修饰符之前或之后。

**126**

## CHAPTER 6: CLASSES AND STRUCTS

### 常量正确性

在经典 C++ 中，方法可以声明为 `const`，这强制该方法不会影响对象中任何数据的值，例如：

```cpp
class N
{
    void f() const { /* 不修改对象数据的代码 */}
};
```

这是*常量正确性*的一个重要元素，这是一种设计习惯用法，其中对常量对象进行操作的方法被一致地标记为 `const`，从而确保可以在编译时检测到尝试修改常量对象的编程错误。

常量正确性是开发健壮 C++ 代码的重要组成部分，它能在编译时而非运行时检测错误。即使没有经典 C++ 意义上的真正常量正确性，正确的常量参数类型和返回值也能在很大程度上防止常见的编程错误。即便如此，许多 C++ 程序员并不使用常量正确性，要么是因为他们正在处理的代码库从一开始就没有实现它，要么是因为在注重结果的企业界，正确设计它所花费的额外时间代价太高。从这个意义上说，完全的常量正确性就像用牙线清洁牙齿。对于那些这样做的人来说，不这样做是不可想象的。对于那些不这样做的人来说，即使他们内心深处知道应该这样做，也觉得太麻烦了。

一般来说，常量正确性只有在库的所有部分都一致地实现它时才能很好地工作。

任何曾经尝试过为现有库添加常量正确性支持的人都知道这一点，因为每当你在一个位置添加 `const` 时，通常需要在其他几个位置也添加 `const`。无论你喜欢与否，CLI 并非从一开始就设计为支持经典 C++ 意义上的完全常量正确性。其他 CLI 语言不支持完整的 C++ 风格的常量正确性。

由于 .NET Framework 并非以 C++ 常量正确性为理念实现的，因此在 C++/CLI 中尝试支持完整的 C++ 常量正确性将是徒劳的，并且会迫使程序员在使用 .NET Framework 功能时使用 `const_cast` 来去除常量性。

因此，C++/CLI 不支持托管类型上的 `const` 方法。在 C++/CLI 语言开发的早期阶段，曾包含过这种支持，但结果很糟糕且几乎无法使用，因此放弃了这项工作。虽然这推翻了常量正确性的支柱之一，但 C++/CLI 确实支持常量参数类型和返回值，尽管仅凭这些不足以强制执行常量正确性，但它们至少可以在编译时检测到许多常见的常量正确性错误。

## CHAPTER 6: CLASSES AND STRUCTS

**127**

### 属性、事件和运算符

属性表示类成员的“拥有”关系。它们的行为和使用方式类似于类的公共字段，不同之处在于它们具有与私有实现分离的公共接口，从而实现了数据封装。事件封装了类响应某些刺激或触发条件的行为；运算符是经典 C++ 的一个特性，在 C++/CLI 中得到了扩展。属性、事件和运算符将在下一章中介绍。

### 示例：一个拼字游戏

让我们来看一个综合了目前所详细讨论的所有语言特性的扩展示例：一个带有控制台输出的简单拼字游戏（见代码清单 6-10）。拼字游戏是我最喜欢的游戏之一。我小时候经常和家人一起玩（那时不知为何，我们觉得拼出“antitelephonebooth”这个词是个很酷的主意）。我玩得太多，以至于自认为是个拼字高手，直到我订阅了《拼字玩家通讯》，才发现自己绝对还停留在业余水平。我发现有些人能从头到尾背下《官方拼字玩家词典》，并且能拼出只有内行才知道是真实单词的晦涩字母组合。他们可能不知道这些词的意思，但肯定知道它们能得多少分。无论如何，这个游戏对我们来说很有趣，因为它涉及多个数组，并大量使用了字符串，因此，除了演示一个可运行的类之外，它还将复习最后几章的内容。我们将实现完整的游戏，但词典和电脑玩家 AI 的实现将留作练习，供您自行尝试。此外，我们将把它实现为一个基于控制台的游戏，玩家需要使用十六进制坐标输入他们落子的位置。是的，我知道这很极客。您也可以使用 Windows 窗体为此编写一个界面，这是另一个留作您随意尝试的练习。

关于实现，有几点需要注意。拼字游戏是一个类，我们定义了一些辅助类：`Player` 和 `Tile`。`Player` 和 `Tile` 也都是引用类。您可能会认为 `Tile` 可以是一个值类。实际上，它作为引用类更好，因为在已打出字母的二维数组中，未打出的字母将是空句柄。

如果我们创建一个值类型的二维数组，那么空位就没有自然的空值。

基本的内存方案如图 6-1 所示。我们同时使用了列表和数组。我们使用数组来表示游戏棋盘，因为它的大小从不改变。字母袋和玩家的字母架则实现为列表，因为它们的大小可能会变化。您会看到，我们将列表和数组复制到一个临时变量中，在制定落子方案时使用该变量。一旦落子方案确定，修改后的版本就会被复制回原始列表或数组。前者是深拷贝，因为我们创建了一个可以修改的版本。后者是浅拷贝。引用被更改为指向修改后的对象。检查这段代码很有用——看看 `PlayerMove` 函数中对 `workingTiles` 和 `workingBoard` 变量的处理。关于数组的另一个注意事项是，棋盘上的字母数组是一个句柄数组。您会看到它最初是一个空句柄数组，随着字母被打出，句柄被设置为实际对象。

## 图 6-1. 拼字游戏程序中某些功能的内存布局

```
玩家字母列表：              ScrabbleGame
C    B    X    L    E    E    N
I    I    J    M    A    T    N
W    Q    A    I    S    R    O
G    空格     bag     G
E    N    E    R    I    C
O    N    T    E    F O R
W    E    L    B    E    gameBoard
```

您还会注意到使用了 `Console` 类的一些额外功能：背景色和前景色。我们将克制自己，不使用 `Console::Beep` 方法。

## 代码清单 6-10. 拼字游戏程序

```cpp
// Scrabble.cpp

using namespace System;

using namespace System::Collections::Generic;

enum class Characters { NEWLINE = 13 };

// Letter 表示不同的字母牌和空白牌，用 _ 表示
enum class Letter { _ = 0, A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T, U, V, W, X, Y, Z };

// PlayType 表示落子方向：横向、纵向或过牌。
enum class PlayType { Across, Down, Pass };

// 棋盘上空格类型。
// DLS == 双字母得分
// DWS == 双词得分
// TLS == 三字母得分
// TWS == 三倍单词得分
enum class SpaceType { Normal = 0, DLS = 1, DWS = 2, TLS = 3, TWS = 4, Center = 5 };

// 一个拼字方块包含一个字母和一个固定的分值
// 该分值取决于字母。我们还包括一个属性，用于表示
// 空白方块在被打出后所代表的字母。
// 方块与棋盘格子不同：随着游戏的进行，方块会被放置到棋盘格子中。
ref struct Tile
{
    property Letter LetterValue;
    property int PointValue;
    property Char BlankValue;

    // 该数组按字母顺序（从空白方块开始）包含每个方块的静态分值。
    static array<int>^ point_values =
    {0, 1, 3, 3, 2, 1, 4, 2, 4, 1, 8, 5, 1, 2, 1, 1, 3, 10, 1, 1, 1, 1, 4, 3, 8, 4, 10};

    // Tile 构造函数根据字母及其分值初始化方块。
    Tile(Letter letter)
    {
        LetterValue = letter;
        PointValue = point_values[ safe_cast<int>( letter )];
    }

    // 用于在游戏棋盘上显示方块
    virtual String^ ToString() override
    {
        // 直接使用 Format(LetterValue) 不可行，因为当类型是枚举类时，
        // 编译器无法识别正确的重载。
        return String::Format("{0}", LetterValue);
    }
};

ref struct Player
{
    int number; // 标识该玩家的编号
    List<Tile^>^ tiles; // 玩家手中的方块架

    // 玩家手中的方块数量通常为 7，但在游戏结束时可能更少。
    property int TileCount
    {
        int get() { return tiles->Count; }
    }
    property String^ Name; // 玩家姓名
    property int Score; // 玩家的累计总分

    // 构造函数
    Player(String^ s, int n) : number(n)
    {
        Name = s;
        Score = 0;
        Console::WriteLine("玩家 {0} 是 {1}。", n, Name);
    }

    // 显示玩家手中的方块。
    void PrintPlayerTiles()
    {
        Console::WriteLine("手中的方块：");
        for (int j = 0; j < TileCount; j++)
        {
            Console::Write("{0} ", tiles[j]->ToString());
        }
        Console::WriteLine();
    }
};

// 该类是主类，包含拼字游戏的所有功能和数据。
ref class ScrabbleGame
{
    // 字面量是可以在类体中初始化的常量。
    literal int TILE_COUNT = 100; // 方块总数
    literal int MAX_TILES_IN_HAND = 7; // 每手方块的最大数量

    // 玩家数组
    array<Player^>^ players;

    // spaces 是棋盘格子的数组。
    static array<int, 2>^ spaces = gcnew array<int, 2>
    { { 4, 0, 0, 1, 0, 0, 0, 4, 0, 0, 0, 1, 0, 0, 4 },
      { 0, 2, 0, 0, 0, 3, 0, 0, 0, 3, 0, 0, 0, 2, 0 },
      { 0, 0, 2, 0, 0, 0, 1, 0, 1, 0, 0, 0, 2, 0, 0 },
      { 1, 0, 0, 2, 0, 0, 0, 1, 0, 0, 0, 2, 0, 0, 1 },
      { 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0 },
      { 0, 3, 0, 0, 0, 3, 0, 0, 0, 3, 0, 0, 0, 3, 0 },
      { 0, 0, 1, 0, 0, 0, 1, 0, 1, 0, 0, 0, 1, 0, 0 },
      { 4, 0, 0, 1, 0, 0, 0, 5, 0, 0, 0, 1, 0, 0, 4 },
      { 0, 0, 1, 0, 0, 0, 1, 0, 1, 0, 0, 0, 1, 0, 0 },
      { 0, 3, 0, 0, 0, 3, 0, 0, 0, 3, 0, 0, 0, 3, 0 },
      { 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0 },
      { 1, 0, 0, 2, 0, 0, 0, 1, 0, 0, 0, 2, 0, 0, 1 },
      { 0, 0, 2, 0, 0, 0, 1, 0, 1, 0, 0, 0, 2, 0, 0 },
      { 0, 2, 0, 0, 0, 3, 0, 0, 0, 3, 0, 0, 0, 2, 0 },
      { 4, 0, 0, 1, 0, 0, 0, 4, 0, 0, 0, 1, 0, 0, 4 }};

    // spaceTypeColors 用于在控制台显示棋盘时，指示如何绘制格子。
    static initonly array<ConsoleColor>^ spaceTypeColors = { ConsoleColor::Gray, ConsoleColor::Cyan, ConsoleColor::Red, ConsoleColor::Blue, ConsoleColor::DarkRed, ConsoleColor::Red };

    // 表示所有已打出方块的游戏棋盘
```

# 标题与变量声明

数组`gameBoard`，类型为`array<Tile^, 2>^`。

牌袋`bag`，类型为`List<Tile^>^`，包含尚未抽取的方块。

每种方块数量的数组`tilePopulation`，类型为`static initonly array<int>^`。
```cpp
tilePopulation = gcnew array<int>
{ 2, 9, 2, 2, 4, 12, 2, 3, 2, 9, 1, 1, 4, 2, 6, 8, 2, 1, 6, 4, 6, 4, 2, 2, 1, 2, 1 };
```

整型变量`nPlayer`，表示本局游戏的玩家数量。
整型变量`playerNum`，表示当前玩家。
整型变量`moveNum`，移动次数计数。
随机数生成器`random`，类型为`Random^`。
布尔变量`gameOver`，当某个条件导致游戏结束时设为`true`。
布尔变量`endBonus`，当玩家在游戏结束时用完所有字母牌，设为`true`。

**132**

变量`pass_count`统计连续放弃回合的次数（当玩家不进行任何操作时）。用于判断是否所有玩家依次放弃，若如此，则游戏结束。

棋盘上有15个空格。这些常量在静态构造函数中用于利用对称性创建棋盘。
```cpp
literal int BOARD_SIZE = 15;
literal int BOARD_SIZEM1 = BOARD_SIZE - 1;
literal int BOARD_MID = 7;
literal int TILE_TYPES = 27;
```

## 实例构造函数与方法

实例构造函数`ScrabbleGame`创建玩家数组和字母袋，这些需要在每局游戏中重新创建。
```cpp
ScrabbleGame(unsigned int numPlayers) : nPlayer(numPlayers)
{
    moveNum = 0;
    random = gcnew Random();

    // 创建玩家。
    players = gcnew array<Player^>(numPlayers);
    for (unsigned int i = 0; i < numPlayers; i++)
    {
        Console::Write("玩家 {0} 输入姓名：", i);
        String^ s = Console::ReadLine();
        players[i] = gcnew Player(s, i);
    }

    // 初始化字母袋中的字母牌。
    bag = gcnew List<Tile^>(TILE_COUNT);
    for (int i = 0; i < TILE_TYPES; i++)
    {
        for (int j = 0; j < tilePopulation[i]; j++)
        {
            Letter letter = safe_cast<Letter>(i);
            bag->Add(gcnew Tile(letter));
        }
    }

    // 游戏板初始化为空指针数组。
    gameBoard = gcnew array<Tile^, 2>(BOARD_SIZE, BOARD_SIZE);
}
```

**133**

方法`PrintScores`显示当前分数以及字母袋或每位玩家字母架中的字母牌。
```cpp
void PrintScores()
{
    Console::Write("当前统计：");
    if (bag->Count != 0)
    {
        Console::WriteLine("字母袋中剩余 {0} 个字母牌。", bag->Count);
    }
    else
    {
        Console::WriteLine("字母袋中没有剩余字母牌。");
    }
    for (int i = 0; i < nPlayer; i++)
    {
        Console::WriteLine("{0,-10} -- 分数：{1,3} 字母牌数量：{2} -- ", players[i]->Name, players[i]->Score, players[i]->TileCount);
    }
}
```

方法`PrintBoard`显示永久游戏板（重载）。
```cpp
void PrintBoard()
{
    PrintBoard(gameBoard);
}
```

方法`PrintBoard`的重载接受一个游戏板作为参数，因此可以在将提议的落子提交到永久游戏板之前显示它。
```cpp
void PrintBoard(array<Tile^, 2>^ board)
{
    Console::WriteLine();
    Console::Write("   ");
    for (int i = 0; i < BOARD_SIZE; i++)
        Console::Write(" {0:X1} ", i);
    Console::WriteLine();
    for (int i = 0; i < BOARD_SIZE; i++)
    {
        Console::Write(" {0:X1} ", i);
        for (int j = 0; j < BOARD_SIZE; j++)
        {
```

**134**

```cpp
            if (board[i, j] == nullptr)
            {
                Console::BackgroundColor = spaceTypeColors[spaces[i, j]];
                Console::Write("   ");
                // 前景色和背景色恢复为当前进程开始时的颜色。
                Console::ResetColor();
            }
            else
            {
                Console::BackgroundColor = ConsoleColor::Black;
                Console::ForegroundColor = ConsoleColor::White;
                Letter letter = board[i, j]->LetterValue;
                if (letter == Letter::_)
                {
                    Console::Write(" {0:1} ", board[i,j]->BlankValue);
                }
                else
                {
                    Console::Write(" {0:1} ", board[i, j]);
                }
                Console::ResetColor();
            }
        }
        Console::WriteLine();
    }
    Console::WriteLine();
}
```

方法`DrawTile`从字母袋中抽取一个字母牌并返回。如果字母袋为空，则返回`nullptr`。参数`keep`为`true`表示在游戏过程中抽取字母牌，`false`表示在游戏开始时抽取字母牌以决定谁先手。
```cpp
Tile^ DrawTile(bool keep)
{
    if (bag->Count == 0) // 如果没有剩余字母牌，返回`nullptr`。
    {
        return nullptr;
    }
    int random_index = safe_cast<int>((random->NextDouble() * bag->Count) );
    Tile^ tile = bag[random_index];
    if (keep)
        bag->RemoveAt(random_index);
    return tile;
}
```

**135**

方法`PreGame`决定谁先手并抽取字母牌。每位玩家抽取一个字母牌，字母顺序最靠前的玩家先手。返回先手玩家的编号。
```cpp
int PreGame()
{
    Console::WriteLine("每位玩家抽取一个字母牌来决定谁先手。\n"
                       “字母表顺序最靠前的玩家先走。”);

    // 每位玩家抽取一张牌来决定谁先走。如果两位玩家...
```

// 抽到相同的牌，则所有人重新抽取。

```cpp
array<Tile^>^ drawTiles = gcnew array<Tile^>(nPlayer);
bool firstPlayerFound = false;
int firstPlayerIndex = 0;

do
{
    for (int i = 0; i < nPlayer; i++)
    {
        drawTiles[i] = DrawTile(false);
        Console::WriteLine("{0} 抽到了 {1}。", players[i]->Name, drawTiles[i]->LetterValue);
        if (i > 0 && drawTiles[i]->LetterValue < drawTiles[firstPlayerIndex]->LetterValue)
        {
            firstPlayerIndex = i;
        }
    }
    firstPlayerFound = true;
    // 如果其他人有相同的牌，则扔回并重新抽取。
    for (int i = 0; i < nPlayer; i++)
    {
        if (i == firstPlayerIndex)
            continue;
        if (drawTiles[i]->LetterValue == drawTiles[firstPlayerIndex]->LetterValue)
        {
            Console::WriteLine("重复的牌 {0}。重新抽取。", drawTiles[i]->LetterValue);
            firstPlayerFound = false;
        }
    }
} while (! firstPlayerFound );

Console::WriteLine("{0} 先走。", players[firstPlayerIndex]->Name);
```

**136**

// 每位玩家抽取自己的牌。

```cpp
for (int i = 0; i < nPlayer; i++)
{
    players[i]->tiles = gcnew List<Tile^>(MAX_TILES_IN_HAND);
    for (int j = 0; j < MAX_TILES_IN_HAND; j++)
    {
        players[i]->tiles->Add( DrawTile(true));
    }
    Console::Write("{0} 抽取的牌为：", players[i]->Name, i);
    for (int j = 0; j < MAX_TILES_IN_HAND; j++)
    {
        Console::Write("{0} ", players[i]->tiles[j]->ToString());
    }
    Console::WriteLine();
}

return firstPlayerIndex;
}
```

// `Play` 方法从开始到结束运行游戏，返回获胜玩家。

```cpp
Player^ Play(int firstPlayer)
{
    playerNum = firstPlayer;
    gameOver = false;
    do
    {
        gameOver = PlayerMove();
        playerNum = ( playerNum + 1 ) % nPlayer;
        PrintScores();
        Console::WriteLine("按回车键继续...");
        Console::ReadLine();
        Console::Clear();
        moveNum++;
    } while (! gameOver);

    // 游戏结束。
    AdjustPointTotals();
    Console::WriteLine("最终得分：");
    PrintScores();
    int winningPlayer = FindWinner();
    if (winningPlayer != -1)
    {
        return players[winningPlayer];
    }
    else return nullptr;
}
```

**137**

// 游戏结束时，根据以下方案调整得分：所有玩家失去其未打出牌的总分值；如果某位玩家打出了所有牌，则她获得所有未打出牌的总分值。

```cpp
void AdjustPointTotals()
{
    int total_point_bonus = 0;
    for (int i=0; i < nPlayer; i++)
    {
        if (players[i]->TileCount > 0)
        {
            Console::WriteLine("{0} 的剩余牌及得分调整：", players[i]->Name);
            int point_deduction = 0;
            for each (Tile^ t in players[i]->tiles)
            {
                Console::Write(" {0} -{1} ", t->LetterValue, t->PointValue);
                point_deduction += t->PointValue;
            }
            Console::WriteLine();
            players[i]->Score -= point_deduction;
            total_point_bonus += point_deduction;
        }
    }
    if (endBonus)
    {
        Console::WriteLine("{0} 因使用最后一张牌获得的奖励为 {1}。", players[playerNum]->Name, total_point_bonus);
        players[playerNum]->Score += total_point_bonus;
    }
}
```

// 找出哪位玩家获胜。

```cpp
int FindWinner()
{
    if (! gameOver)
    {
        return -1;
    }
    int leadingPlayer = 0;
    for (int i = 1; i < nPlayer; i++)
    {
        if (players[i]->Score > players[leadingPlayer]->Score)
        {
            leadingPlayer = i;
        }
    }
```

**138**

```cpp
    for (int i = 0; i < nPlayer; i++)
    {
        // 检查是否平局。
        if (i != leadingPlayer && players[i]->Score == players[leadingPlayer]->Score)
        {
            return -1;
        }
    }
    return leadingPlayer;
}
```

// 实现一个过牌操作，玩家将一定数量的牌扔回并抽取新牌。如果成功则返回 `true`。

```cpp
bool Pass(List<Tile^>^ workingTiles)
{
    if (bag->Count != 0)
    {
        int code;
        // 从用户处获取要放回牌袋的牌。
        Console::WriteLine("输入要扔回的牌：");
        do
        {
            code = Console::Read();
            wchar_t character = safe_cast<wchar_t>(code);
            Letter letter = Letter::_;
            if (character == safe_cast<wchar_t>(Characters::NEWLINE))
            {
                Console::ReadLine();
                break;
            }
            if (character == '_')
            {
                letter = Letter::_;
            }
            else if (Char::IsLetter(character))
            {
                if (Char::IsUpper(character))
                {
                    letter = safe_cast<Letter>(character - 'A' + 1);
                }
            }
            else // 字符为小写字母
            {
                letter = safe_cast<Letter>(character - 'a' + 1);
            }
```

**139**

```cpp
            // 检查该字母是否在玩家手牌中。
            Tile^ tile = gcnew Tile(letter);
            Tile^ tileToRemove = nullptr;
            bool tileFound = false;
            for each (Tile^ t in workingTiles)
            {
                if (t->LetterValue == tile->LetterValue)
                {
                    tileToRemove = t;
                    tileFound = true;
                    break;
                }
            }
            if ( tileFound == true)
            {
                workingTiles->Remove( tileToRemove );
                bag->Add(tile);
            }
            else // 未找到该字母。
            {
                Console::WriteLine("你没有足够的 {0} 可以退回。", letter);
                Console::WriteLine("按任意键继续...");
                Console::ReadLine();
                return false;
            }
        } while (code != safe_cast<int>('\n'));
    } // if bag->Count == 0
```


```cpp
Console::Write("你确定要弃权吗 (Y/N)?");
String^ response = Console::ReadLine();
if (response->StartsWith("Y") || response->StartsWith("y"))
{
    if (bag->Count > 0)
    {
        Console::Write("{0} 抽取字母牌：", players[playerNum]->Name);
        // 将工作牌组复制到玩家牌组。
        players[playerNum]->tiles = workingTiles;
        while (players[playerNum]->tiles->Count < MAX_TILES_IN_HAND)
        {
            Tile^ tile = DrawTile(true);
            if (tile != nullptr)
            {
                players[playerNum]->tiles->Add(tile);
                Console::Write(" {0} ", tile->ToString());
            }
            else // 牌袋已空。
            {
                Console::WriteLine("\n 字母牌袋已空。");
                break;
            }
        }
        Console::WriteLine();
    }
}
else
{
    // 返回 false 表示用户改变了主意，可能不想弃权。
    return false;
}
return true;
}
```

```cpp
private:
PlayType GetPlayType()
{
    // 输入出牌方向。
    Console::WriteLine(
        "输入出牌方向 (A = 横向, D = 纵向) 或 P 弃权：");
    String^ playTypeString = Console::ReadLine();
    if (playTypeString == "P")
    {
        return PlayType::Pass;
    }
    if (playTypeString == "A")
    {
        return PlayType::Across;
    }
    else if (playTypeString == "D")
    {
        return PlayType::Down;
    }
    else
    {
        Console::WriteLine("抱歉，无法理解该输入。");
        throw gcnew Exception();
    }
}
```

```cpp
// 获取棋盘上出牌起始位置。
bool GetPlayStartPosition(int% row, int% col)
{
    // 输入第一个字母的行和列。
    Console::Write(
        "输入出牌位置为 [行][列]：00（左上角）到 EE（右下角）：");
    String^ locString = Console::ReadLine();
    // 解析为十六进制数字。
    int x = Int32::Parse(locString,
        System::Globalization::NumberStyles::HexNumber);
    row = x / 16;
    col = x % 16;
    if (row > 14 || col > 14 || row < 0 || col < 0)
    {
        Console::WriteLine("无法理解该输入。");
        Console::WriteLine("第一位数字是行 (0 到 E)；"
            "第二位数字是列 (0 到 E)。");
        throw gcnew Exception();
    }
    // 检查该位置是否为空。
    if (gameBoard[row, col] != nullptr)
    {
        Console::WriteLine("抱歉，该位置已被字母牌 {0} 占据", gameBoard[row, col]);
        return false;
    }
    return true;
}
```

```cpp
// 如果出牌成功则返回 true。
// 如果出牌无效需要重新开始则返回 false。
bool GetTilesForPlay(int row, int col, PlayType playType, List<Tile^>^ workingTiles, array<Tile^, 2>^ workingBoard )
{
    // 从用户处获取要出的字母牌。
    Console::WriteLine(
        "输入要出的字母 (_<字母> 表示将空白牌当作 <字母> 使用)：");
    int code;
    do
    {
        code = Console::Read();
        wchar_t character = safe_cast<wchar_t>(code);
        Letter letter = Letter::_;
        if (character == safe_cast<wchar_t>(Characters::NEWLINE))
        {
            Console::ReadLine();
            break;
        }
        if (character == '_')
        {
            letter = Letter::_;
            // 如果输入了空白牌，读取下一个字符。
            code = Console::Read();
            character = safe_cast<wchar_t>(code);
        }
        else if (Char::IsLetter(character))
        {
            if (Char::IsUpper(character))
            {
                letter = safe_cast<Letter>(character - 'A' + 1);
            }
            else // 字符为小写字母
            {
                letter = safe_cast<Letter>(character - 'a' + 1);
            }
        }
        // 检查该字母是否在玩家手牌中。
        Tile^ tile = gcnew Tile(letter);
        if (letter == Letter::_)
        {
            tile->BlankValue = character;
        }
        Tile^ tileToRemove = nullptr;
        bool tileFound = false;
        for each (Tile^ t in workingTiles)
        {
            if (t->LetterValue == tile->LetterValue)
            {
                tileToRemove = t;
                tileFound = true;
            }
        }
        if ( tileFound )
        {
            workingTiles->Remove( tileToRemove );
            workingBoard[row, col] = tile;
            if (playType == PlayType::Across)
            {
                while (col < BOARD_SIZE && workingBoard[row, col] != nullptr)
                {
                    col++;
                }
                // 已到达棋盘边缘，本轮操作完成。
                if (col == BOARD_SIZE)
                {
                    // 消耗任何额外的输入。
                    Console::ReadLine();
                    return true;
                }
            }
            else
            {
                while (row < BOARD_SIZE && workingBoard[row, col] != nullptr)
                {
                    row++;
                }
                if (row == BOARD_SIZE)
                {
                    // 消耗任何额外的输入。
                    Console::ReadLine();
                    return true;
                }
            }
        }
        else // 未找到该字母。
        {
```


### 144

```cpp
Console::WriteLine("你没有足够的 {0} 来出牌。", letter);
```

```cpp
// 消耗任何额外的字符输入。
Console::ReadLine();
return false;
}
} while (code != safe_cast<int>('\n'));
return true;
}
```

```cpp
// 如果玩家接受本次出牌，则返回 true。
bool ConfirmPlay(int score)
{
    Console::WriteLine("本次出牌得 {0} 分。", score);
    Console::Write("这是你的最终出牌吗 (Y/N)?");
    String^ response = Console::ReadLine();
    if (response->StartsWith("Y") || response->StartsWith("y"))
    {
        // 重置连续过牌次数。
        pass_count = 0;
        return true;
    }
    return false;
}
```

```cpp
// 返回摸取的字母牌数量。
int ReplacePlayedTiles()
{
    int count = 0;
    Console::Write("{0} 摸牌: ", players[playerNum]->Name);
    while (players[playerNum]->tiles->Count < MAX_TILES_IN_HAND)
    {
        Tile^ tile = DrawTile(true);
        if (tile != nullptr)
        {
            count++;
            players[playerNum]->tiles->Add(tile);
            Console::Write(" {0} ", tile->ToString());
        }
        else // 牌袋已空。
        {
            Console::WriteLine("\n 牌袋已空。");
            return count;
        }
    }
    Console::WriteLine();
    return count;
}
```

```cpp
// 将确认的出牌记录到永久游戏面板上。
void RecordPlay(List<Tile^>^ workingTiles, array<Tile^, 2>^ workingBoard)
{
    // 将工作手牌复制到玩家手牌。
    players[playerNum]->tiles = workingTiles;
```

### 145

```cpp
    // 将工作面板复制到游戏面板。
    for (int i = 0; i < BOARD_SIZE; i++)
    {
        for (int j = 0; j < BOARD_SIZE; j++)
        {
            gameBoard[i, j] = workingBoard[i, j];
        }
    }
}
```

```cpp
// 更新玩家分数。
// 返回新的总分。
int UpdateScore(int playerNum, int scoreForPlay)
{
    // 增加玩家分数。
    players[playerNum]->Score += scoreForPlay;
    return players[playerNum]->Score;
}
```

```cpp
array<Tile^, 2>^ GetWorkingBoard()
{
    array<Tile^, 2>^ workingBoard = gcnew array<Tile^, 2>(BOARD_SIZE, BOARD_SIZE);
    // 将游戏面板复制到工作面板。
    for (int i = 0; i < BOARD_SIZE; i++)
    {
        for (int j = 0; j < BOARD_SIZE; j++)
        {
            workingBoard[i, j] = gameBoard[i, j];
        }
    }
    return workingBoard;
}
```

```cpp
List<Tile^>^ GetWorkingTiles()
{
    List<Tile^>^ workingTiles = gcnew List<Tile^>(MAX_TILES_IN_HAND);
    // 将每张字母牌复制到工作手牌中。
    for each(Tile^ t in players[playerNum]->tiles)
    {
        workingTiles->Add(t);
    }
    return workingTiles;
}
```

### 146

```cpp
public:
// PlayerMove 实现玩家的一次出牌操作。
// 如果游戏结束则返回 true。
bool PlayerMove()
{
    bool gameOver = false;
    bool moveComplete = false;
    while (! moveComplete)
    {
        try
        {
            List<Tile^>^ workingTiles = GetWorkingTiles();
            array<Tile^, 2>^ workingBoard = GetWorkingBoard();
            PrintBoard();
            Console::WriteLine("轮到 {0}。", players[playerNum]->Name);
            players[playerNum]->PrintPlayerTiles();
            PlayType playType = GetPlayType();
            if ( playType == PlayType::Pass)
            {
                moveComplete = Pass(workingTiles);
                if (moveComplete)
                {
                    // 过牌操作完成。
                    pass_count++;
                    // 如果所有玩家都过牌且牌袋已空，则游戏结束。
                    if (pass_count == nPlayer && bag->Count == 0)
                    {
                        gameOver = true;
                    }
                    return gameOver;
                }
                else
                {
                    // 过牌被取消，重新开始本轮操作。
                    continue;
                }
            }
            int row, col;
            if (! GetPlayStartPosition(row, col))
                continue;
            if (! GetTilesForPlay(row, col, playType, workingTiles, workingBoard))
                continue;
```

### 147

```cpp
            // 计算得分。
            int scoreForPlay = CalculateScore(row, col, playType, workingBoard);
            PrintBoard(workingBoard);
            if (scoreForPlay == -1)
            {
                Console::WriteLine("该操作不是合法走法。");
                if (moveNum == 0)
                {
                    Console::WriteLine("第一步必须使用中心方格。");
                }
                else
                {
                    Console::WriteLine(
                        "你必须使用棋盘上至少一个已有的棋子。");
                }
                Console::WriteLine();
                continue;
            }
            if (!ConfirmPlay(scoreForPlay))
                continue;
            RecordPlay(workingTiles, workingBoard);
            // 如果袋中还有棋子，则抽取棋子替换已下的棋子。
            if (bag->Count > 0)
            {
                ReplacePlayedTiles();
            }
            // 当玩家“出完”时游戏结束——她用完手中所有棋子且袋中无棋。
            // 该玩家有资格获得终局奖励。
            if (bag->Count == 0 && players[playerNum]->tiles->Count == 0)
            {
                endBonus = true;
                gameOver = true;
            }
            UpdateScore(playerNum, scoreForPlay);
            moveComplete = true;
        }
        catch(Exception^)
        {
            moveComplete = false;
        }
    }
    return gameOver;
}
```

### 148

```cpp
// 此函数计算一次走法的得分，前提是该走法为合法走法。
// 如果走法不合法，则返回 -1。
int CalculateScore(int row, int col, PlayType direction, array<Tile^, 2>^ newBoard)
{
    int cumScore = 0;
    PlayType crossDirection;
    int wordScore = 0;
    bool letterBonus = false;
    bool wordBonus = false;
    int letterMultiplier = 1;
    int wordMultiplier = 1;
    bool isLegalMove = false;
    int tilesPlayed = 0;
    if (direction == PlayType::Down)
    {
        crossDirection = PlayType::Across;
        // 找到主方向所组成单词的起始位置。
        while (row >= 0 && newBoard[row, col] != nullptr)
        {
            row--;
        }
        // 我们多退了一步，现在回退一格。
        row++;
    }
```


else // `PlayType::Across`

{
    crossDirection = `PlayType::Down`;
    while (col >= 0 && newBoard[row, col] != nullptr)
    {
        col--;
    }
    // 我们多退了一步，现在回退一格。
    col++;
}

while ( row < `BOARD_SIZE` && col < `BOARD_SIZE` && newBoard[row, col] != nullptr)
{
    if (moveNum == 0 && row == 7 && col == 7)
    {
        isLegalMove = true;
    }
    letterMultiplier = 1;

    149

    // 如果旧棋盘上的这个位置是空的，
    // 则查看该棋子下方的格子。
    if (gameBoard[row, col] == nullptr)
    {
        tilesPlayed++;
        switch (spaces[row, col])
        {
            case `SpaceType::DLS`:
                letterBonus = true;
                letterMultiplier = 2;
                break;
            case `SpaceType::Center`:
            case `SpaceType::DWS`:
                wordBonus = true;
                wordMultiplier = 2;
                break;
            case `SpaceType::TLS`:
                letterBonus = true;
                letterMultiplier = 3;
                break;
            case `SpaceType::TWS`:
                wordBonus = true;
                wordMultiplier = 3;
                break;
            default:
                break;
        }
        // 通过向后移动到第一个非空位置来识别任何交叉单词。
        int rowCrossBegin = row;
        int colCrossBegin = col;
        int rowCross = row;
        int colCross = col;
        int crossScore = 0;
        if (crossDirection == `PlayType::Down`)
        {
            while ( rowCrossBegin >= 0 &&
                newBoard[rowCrossBegin, colCrossBegin] != nullptr)
            {
                rowCrossBegin--;
            }
            rowCrossBegin++; // 递增到单词起始位置。
        }

        150

        else // 交叉方向为横向。
        {
            while ( colCrossBegin >= 0 &&
                newBoard[rowCrossBegin, colCrossBegin] != nullptr)
            {
                colCrossBegin--;
            }
            colCrossBegin++; // 递增到单词起始位置。
        }
        // 现在向前扫描交叉单词。
        int rowCrossEnd = row;
        int colCrossEnd = col;
        if (crossDirection == `PlayType::Down`)
        {
            while ( rowCrossEnd < `BOARD_SIZE` &&
                newBoard[rowCrossEnd, colCrossEnd] != nullptr)
            {
                rowCrossEnd++;
            }
            rowCrossEnd--; // 递减到单词起始位置。
        }
        else // 交叉方向为横向。
        {
            while ( colCrossEnd < `BOARD_SIZE` &&
                newBoard[rowCrossEnd, colCrossEnd] != nullptr)
            {
                colCrossEnd++;
            }
            colCrossEnd--; // 递减到单词起始位置。
        }
        if (rowCrossBegin != rowCrossEnd ||
            colCrossBegin != colCrossEnd)
        {
            // 找到了一个交叉单词。
            // 这算作使用了已有棋子，
            // 因此这绝对是合法走法。
            isLegalMove = true;
            if (crossDirection == `PlayType::Down`)
            {
                for (rowCross = rowCrossBegin; rowCross <= rowCrossEnd; rowCross++)
                {
                    // 只有当奖励方格上的棋子是你下的棋子时，
                    // 才计算特殊奖励。

                    151

                    if (rowCross == row && colCross == col)
                    {
                        crossScore += newBoard[rowCross, colCross]->PointValue
                            * letterMultiplier;
                    }
                    else
                        crossScore += newBoard[rowCross, colCross]->PointValue;
                }
            }
            else
            {
                for (colCross = colCrossBegin; colCross <= colCrossEnd; colCross++)
                {
                    if (rowCross == row && colCross == col)
                    {
                        crossScore += newBoard[rowCross, colCross]->PointValue
                            * letterMultiplier;
                    }
                    else
                        crossScore += newBoard[rowCross, colCross]->PointValue;
                }
            }
            crossScore *= wordMultiplier;
            cumScore += crossScore;
        } // 交叉单词块结束
    } // 空格上有新字母块结束
    else
    {
        // 该位置已被原有字母占据。
        // 除第一步外，所有操作必须包含一个已存在的字母，
        // 因此如果出现这种情况，则该操作是合法操作。
        isLegalMove = true;
    }
    wordScore += letterMultiplier * newBoard[row, col]->PointValue;
    if (direction == `PlayType::Down`)
        row++;
    else
        col++;
}

152

wordScore *= wordMultiplier;
cumScore += wordScore;

// 使用所有字母的 50 分奖励
if (tilesPlayed == `MAX_TILES_IN_HAND`)
{
    cumScore += 50;
}
if (isLegalMove)
    return cumScore;
else
    return -1;
}

};

int main()
{
    int nPlayer;
    bool success = false;
    Console::WindowHeight = 50;
    do
    {
        Console::WriteLine(
            "欢迎来到拼字游戏。请输入玩家人数（2 到 4 人）。");
        String^ input = Console::ReadLine();
        try
        {
            nPlayer = `Int32::Parse`(input);
            if (nPlayer < 2 || nPlayer > 4)
                throw gcnew Exception();
            success = true;
        }
        catch(Exception^ )
        {
            success = false;
        }
    } while (! success);

    ScrabbleGame^ game = gcnew ScrabbleGame(nPlayer);
    int firstPlayer = game->PreGame();
    Player^ winner = game->Play(firstPlayer);
    if (winner != nullptr)
        Console::WriteLine("{0} 获胜！", winner->Name);
    Console::ReadLine();
    return 0;
}


![图片 3](img/index-178_1.png)

153

图 6-2 展示了拼字游戏运行的一个示例。它可能会让人想起前图形时代许多基于文本的经典电脑游戏。

图 6-2. 正在进行的拼字游戏，包含一些有用的两字母单词以及包含 Q 且不含元音的单词

不含元音的单词

作为练习，尝试通过将游戏状态写入文本文件并重新读取，实现保存和恢复进行中游戏的功能。

`this` 指针

正如你所注意到的，我们在前面的示例中使用了 `this` 指针。在引用类型中，`this` 指针是对象类型的句柄。以下是 `this` 指针的一种可能用法。清单 6-11 中的代码在静态数据结构中跟踪该类型创建的对象实例。注意使用静态构造函数来创建 `List` 对象。此示例使用了析构函数（~R）和终结器（!R），它们协同工作以协调对象的清理，本章后面将对此进行解释。

154

清单 6-11. 使用 `this` 指针

```
// instance_tracker.cpp

using namespace System;
using namespace System::Collections::Generic;

// 引用类型
ref class R
{
    static List<R^>^ instanceTrackingList;

    static R()
    {
        instanceTrackingList = gcnew List<R^>;
    }

public:
    R(String^ s)
    {
        Label = s;
        instanceTrackingList->Add( this );
    }

    property String^ Label;

    static int EnumerateInstances()
    {
        int i = 0;
        for each (R^ r in instanceTrackingList)
        {
            i++;
```


# 第六章：C++/CLI 中的类型与对象（续）

## 析构函数与终结器

Console::WriteLine( r->Label );

}

return i;

}

~R() // 析构函数

{

// 通过 this 指针调用函数时，使用间接运算符（`->`）。

this->!R();

}

**155**

!R() // 终结器

{

instanceTrackingList->Remove( this );

}

// 等等

};

int main()

{

R r1("ABC");

R^ r2 = gcnew R("XYZ");

int count = R::EnumerateInstances();

Console::WriteLine("对象计数: " + count);

delete r2;

count = R::EnumerateInstances();

Console::WriteLine("对象计数: " + count);

}

清单 6-11 的输出如下所示：

```
ABC
XYZ
对象计数: 2
ABC
对象计数: 1
```

值类型中的 `this` 指针不能是句柄，因为句柄指向托管堆，而值类型可能不在托管堆上。相反，它是一个内部指针。*内部指针*是指向托管对象中某个地址的指针。这可能是类型内的某个位置，或者对于值类型，是类型本身的起始位置。如果对象被移动，运行时会更新 `interior_ptr` 的值。内部指针的声明方式如下：

```cpp
interior_ptr<Type> ptr = < 指针表达式 >
```

其中 `指针表达式` 的计算结果是托管类型某个部分的地址。清单 6-12 演示了在值类型中使用 `this` 指针。除了 `interior_ptr`，此示例还使用了钉住指针（`pin_ptr`），它会导致可能移动的对象被固定在某个位置。钉住指针的声明方式如下：

```cpp
pin_ptr<Type> pin_ptr = < 指针表达式 >
```

钉住指针对于将内部指针转换为整数值以进行显示是必要的，因为编译器只允许先将指向托管类型（包括内部指针）的指针通过创建 `pin_ptr` 钉住，然后才能将其转换为整数。内部指针可以转换为相同类型的钉住指针。

**156**

### 清单 6-12. 在值类型中使用 this

```cpp
// valuetype_this.cpp

using namespace System;

value class V
{
    int i, j;

public:
    void PrintStartingAddress()
    {
        interior_ptr<V> ptr_to_this = this;
        pin_ptr<V> pinned_this = ptr_to_this;
        Console::WriteLine("对象的起始地址为 0x{0:x}", reinterpret_cast<int>(pinned_this));
    }
};

int main()
{
    V v;
    v.PrintStartingAddress();
}
```

## 类的访问级别

如第 3 章所述，在 C++/CLI 中，可以将类型可见性修饰符（如 `public` 或 `private`）应用于整个类，而不仅仅是类的成员。这会影响类型在其定义所在程序集外部的可见性。规则与第 5 章讨论的函数规则相同。例如，可以使用修饰符 `internal` 使类型在其自身程序集中可见，但在外部不可见。

除了通常的三个访问控制级别（`public`、`private` 和 `protected`）之外，还提供了额外的访问控制级别，允许为程序集外部和内部的客户端代码指定不同的访问级别。例如，新的访问控制说明符 `internal` 用于指示给定元素仅对同一程序集中的其他代码可用。换句话说，该代码在程序集外部是私有的，但在程序集内部是公共的。除了 `internal`，还可以使用 `protected public` 来指代在程序集内部是公共的、在外部是受保护的成员；以及 `private protected` 来指代在程序集内部是受保护的、在外部是私有的成员。可访问性修饰符的顺序无关紧要，因此 `protected public` 与 `public protected` 含义相同，`private protected` 与 `protected private` 含义相同。记住这些配对含义的关键是记住更严格的权限始终适用于程序集外部。表 6-2 总结了可访问性修饰符。

**157**

### 表 6-2. 可访问性修饰符及其对实体可见性的影响

| 使用的修饰符 | 同一程序集内 | 程序集外 |
| :--- | :--- | :--- |
| `public` | 是 | 是 |
| `private` | 否 | 否 |
| `protected` | 对派生类 | 对派生类 |
| `internal` | 是 | 否 |
| `protected public` | 是 | 对派生类 |
| `private protected` | 对派生类 | 否 |

## 原生类与托管类

在本章中，你已经了解了引用类和值类，这是托管类型的两个主要类别。如果你处理的是本机代码，可能会想知道本机类如何融入其中。本机类型和托管类型可以共存，甚至可以在同一个类中。托管类型中可以包含本机类型，反之亦然。具体细节通常有些繁琐，因此我将它们留到第 12 章再讨论，但先睹为快可以让你了解可能实现的功能，同时也有助于为本章后面关于终结器的部分内容提供背景。

但首先，需要一些背景和上下文。什么时候需要编写这样的代码？如果你正在使用托管类型扩展本机应用程序，可能需要在托管类型中使用本机类型。此外，如果本机类型需要引用托管类型，则需要使用 `gcroot` 模板来引用它们。

### 在托管类型中使用本机对象

在托管类型中包含本机类型时，必须通过指向本机堆上对象的指针来引用本机类型。你不能将本机类型实际作为类布局的一部分，因为类布局中的所有内容都必须是托管类型，因为整个对象将由公共语言运行时管理。因此，清单 6-13 中的代码是合法的。

**158**

#### 清单 6-13. 在托管类型中使用本机类型

```cpp
// Forestry.cpp
using namespace System;
using namespace System::Runtime::InteropServices;

// 一个本机类
class PlantData
{
private:
    wchar_t* family;
    wchar_t* genus;
    wchar_t* species;

public:
    PlantData(const wchar_t* botanical_name)
    {
        // 假设此方法
        // 从数据库
        // 填充其字段。
    }
};

// 以下托管类包含一个指向本机类的指针。
ref class TreeSpecies
{
    PlantData* treedata;

public:
    TreeSpecies(String^ genus, String^ species)
    {
        String^ botanical_name = gcnew String(genus + " " + species);
        // 使用 Marshal 类创建一个指针。
        // 与指针对应的托管类是 IntPtr。
        IntPtr ip = Marshal::StringToHGlobalAnsi(botanical_name);
        // 将其转换为适当的指针类型。
        const wchar_t* str = static_cast<const wchar_t*>(ip.ToPointer());
        treedata = new PlantData(str);
        Marshal::FreeHGlobal( ip );
    }

    ~TreeSpecies() { this->!TreeSpecies(); }
    !TreeSpecies() { if (treedata) delete treedata; }
};
```

不必过于担心从 `String` 到 `wchar_t*` 的转换细节——这是在混合托管代码和本机代码时需要进行的典型类型转换。我们只是使用 .NET Framework 中定义的 `Marshal` 类来最终创建一个指向字符数组的指针。术语 *marshal* 是 convert 的同义词，尽管它通常意味着在从托管代码到本机代码的函数调用上下文中，将参数从本机类型转换为托管类型，反之亦然。然而，它已经演变为在一般意义上表示本机对象和托管对象之间的转换。关于封送处理的更多信息将在第 12 章讨论。

我们将本机类型 `PlantData` 作为指针包含进来，但按值包含本机类型是不合法的。包含指向本机堆的指针会创建无法验证为安全的代码，因为运行时无法知道你是否正在访问有效的本机指针。因此，在使用 `/clr:safe` 编译时，不能在类中包含本机指针或本机类。但是，在使用 `/clr:pure` 编译时，你可以使用指针，因为指针本身不会导致生成本机代码。中间语言实际上能够表示指针，即使它们不可验证。这正是在 C# 中不安全块内发生的情况。

最后，我们在类型中包含了析构函数和终结器。`delete` 是从终结器调用的，而不是从析构函数调用的，并且我们从析构函数调用终结器。你将在本章后面看到更多相关内容，但在这种情况下，有必要确保即使析构函数从未被调用，本机指针也能被释放。一种更健壮的方法是编写一个模板类来封装本机指针，这将在第 12 章中讨论，届时会先介绍托管模板和其他一些背景知识。

是的，也可以在本机类中包含托管类型。为此，你可以在本机类型中使用 `gcroot` 模板，并将托管类型作为模板参数（参见清单 6-14）。*根* 是一个跟踪垃圾回收对象的句柄。当根存在时，该对象仍然存活。

# C++/CLI内存管理

`gcroot` 这个名称背后的理念是，该指针指向托管堆上垃圾回收对象的*根*。`gcroot` 模板在超出作用域时不会调用托管对象的析构函数，但有一个变体 `auto_gcroot` 会调用。这两个模板都在 `msclr` 命名空间中定义，并且需要包含相应的头文件。

清单 6-14 说明了基本语法。

## 清单 6-14. 在本机类型中使用托管类型

```cpp
// gcroot_and_auto_gcroot.cpp
#include <msclr/gcroot.h>
#include <msclr/auto_gcroot.h>
using namespace System;
using namespace msclr;

// 托管类 R
ref class R
{
public:
    void f()
    {
        Console::WriteLine("托管成员函数");
    }
    ~R()
    {
        Console::WriteLine("析构函数");
    }
};

// 本机类 N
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
    // 当 n 超出作用域时，auto_gcroot 对象的析构函数
    // 将被执行，但 gcroot 对象的析构函数不会执行。
}
```

清单 6-14 的输出如下：

```
托管成员函数
托管成员函数
析构函数
```

你只看到一次对析构函数的调用——即 `auto_gcroot` 对象的析构函数。第 12 章将提供更多关于托管类型和本机类型及函数之间互操作性的示例。

## 类的销毁与清理

通常，使用有限资源（如操作系统设备上下文、数据库连接、文件等）的 C++ 类，会采用一种称为 RAII（资源获取即初始化）的惯用法来实现。RAII 规定资源的获取应在构造函数中完成。采用这种模式后，类的设计必须妥善处理以及时且可预测的方式释放这些资源，以确保应用程序的最佳行为和性能。本机 C++ 程序使用析构函数来实现这一点，并且可以确信，每当一个块或栈帧完成时，在栈上创建的临时对象将被释放，其析构函数被调用，任何有限资源都将被释放。乍一看，在托管环境中，当对象直到垃圾回收器运行时才被真正清理时，这种及时释放资源的保证是无法实现的。

CLI 提供了 `Dispose` 方法（以及定义此方法的接口 `IDisposable`）来解决这个问题。在 C++/CLI 代码中，永远不会像在 C# 代码中那样直接调用 `Dispose` 方法。如果你是 C# 程序员，需要密切关注本节中的信息，因为它与 C# 的行为显著不同。在 C# 中，你可以直接调用 `Dispose`，或者使用 `using` 语句为对象创建一个作用域，并在该作用域结束时自动调用 `Dispose` 方法。

相反，C++/CLI 提供了一种对经典 C++ 程序员更为熟悉的方式来使用 RAII 模型。你可以像在经典 C++ 中一样实现析构函数。实现析构函数会使对象隐式实现 `IDisposable`。实际上，析构函数就成为了 `Dispose` 方法，从而实现了该接口。

在 C++/CLI 中，如果你像往常一样定义析构函数，那么可以确保当对象因栈超出作用域、封闭对象被销毁，或对对象的句柄显式调用 `delete` 而超出作用域时，对象的析构函数会被调用。`delete` 用于调用句柄对象的析构函数，因此如果你需要调用析构函数，但未使用栈语义，请使用 `delete`。（不存在所谓的 `gcdelete`；`delete` 运算符能够同时服务于本机指针和托管句柄，因为可以从被删除的实体确定适当的形式。）当垃圾回收器清理对象时，析构函数不会被调用，因此如果你没有为句柄调用 `delete`，析构函数将根本不会被调用。

## 终结器

C++/CLI 还允许你定义一个在垃圾回收器实际释放对象时调用的函数。这个特殊函数被称为*终结器*。如果你不处理非托管资源（例如，本机类、本机文件句柄、窗口句柄、设备上下文等），则不需要终结器，可以略过本节。只需使用析构函数进行常规的清理操作即可。如果你确实使用了这些资源，则需要仔细阅读并理解本节。

运行时可以在对象不再被使用后的任何时间调用终结器。对象的终结器被调用的顺序没有保证。这带来的实际结果是，对象的成员（如果它们也是托管对象）可能在你对象的终结器运行时已经被终结了。因此，你应该使用析构函数来显式清理托管对象，或者就让垃圾回收器来处理。

终结器通过在函数前加感叹号（`!`）来表示，如下例所示：

`!R() { Console::WriteLine("R finalizer"); }`

尝试用清单 6-15 中的代码做一个实验，看看析构函数和终结器何时被调用。

### 清单 6-15. 使用析构函数和终结器

```cpp
// finalizer.cpp
using namespace System;

ref class R
{
    int ID;
public:
    R(int id) : ID(id) { Console::WriteLine("R constructor {0}", ID); }
    ~R() { Console::WriteLine("R destructor {0}", ID); }
    !R() { Console::WriteLine("R finalizer {0}", ID); }
};

void MakeObjects()
{
    R^ r;
    R r1(0);
    for (int i = 1; i < 7; i++)
    {
        r = gcnew R(i);
    }
}

int main()
{
    MakeObjects();
    // 通常，你应该避免调用 GC::Collect 并强制进行垃圾回收，
    // 而应让垃圾回收线程自行决定最佳回收时机；
    // 我在这里这样做是为了说明一个观点。
    GC::Collect();
}
```

以下是清单 6-15 的输出：

```
R constructor 0
R constructor 1
R constructor 2
R constructor 3
R constructor 4
R constructor 5
R constructor 6
R destructor 0
R finalizer 5
R finalizer 6
R finalizer 4
R finalizer 3
R finalizer 2
R finalizer 1
```

你会注意到析构函数只被调用了一次，而终结器被调用了六次。

析构函数是针对在 `MakeObjects` 中使用栈语义创建的对象，在该对象超出作用域时被调用的。对于未显式删除的句柄类型，析构函数不会被调用。

终结器是在垃圾回收运行时被调用的（在此例中是通过调用 `GC::Collect` 强制触发的）。如果你的终结器执行了重要操作，你会希望你的析构函数调用你的终结器，以确保清理操作能够及时发生，而不是等待一个垃圾回收周期。调用析构函数会抑制终结器。现在尝试移除对 `GC::Collect` 的调用并重新运行程序。即使进程可能已经关闭，终结器仍然会被调用六次。当进程结束时，终结器会被运行。

终结器不应被常规使用；事实上，如果能够避免，你应该避免使用。一个可能的用途是在无法确定析构函数是否被调用的情况下，对非托管资源进行最后的清理。非托管资源的例子包括本机文件句柄、设备上下文等。然而，.NET Framework 为大多数此类非托管资源提供了包装类，例如 `HWnd` 类和 `SafeHandle` 类族。当使用包装类时，包装类会负责它们自己的清理工作。终结器特别难以正确编写，因为当它们执行时，其成员可能已被释放、正在终结过程中，或者已经终结完毕。此外，为了真正健壮，它们需要正确处理各种罕见情况，例如被多次调用。当运行时调用终结器时，其他线程会被自动锁定，因此无需在终结器内部获取锁。

如果实现了终结器，你应该有一个析构函数，并且应该建议你类的用户调用该析构函数，因为依赖终结来执行清理操作效率非常低下。

基本模式如清单 6-16 所示。

### 清单 6-16. 使用析构函数和终结器的模式

```cpp
// destructor_and_finalizer.cpp

ref class ManagedResource
{
public:
    void Free() { /* 释放资源 */ }
};

class NativeResource
{
public:
    void Free() { /* 释放资源 */ }
};

ref class R
{
    ManagedResource^ resource1;
    NativeResource* nativeResource;
public:
    ~R()
    {
        // 你可以在此处清理希望及时释放的托管资源。
        // 如果不这样做，它们最终会被垃圾回收器清理掉。
        // 如果析构函数未被调用，GC 最终会清理它们。
        resource1->Free();
        this->!R();
    }
    !R()
    {
        // 清理垃圾回收器不知道如何清理的非托管资源。
        // 这段代码不应放在析构函数中，因为析构函数可能不会被调用。
        nativeResource->Free();
    }
};
```

从我刚才关于析构函数抑制终结器的说法中，你可能已经猜到，对于使用栈语义创建的对象，终结器不会被直接调用。当具有栈语义的对象在函数作用域结束时被销毁，析构函数会被调用，但终结器不会。

释放资源的代码应该写在终结器中，而析构函数应该调用终结器。这样，无论析构函数是否被调用，你都知道你的清理代码会被执行。如果析构函数被调用，清理会执行，因为析构函数调用了终结器，而终结器执行了清理。如果析构函数未被调用，终结器最终会被垃圾回收器或应用程序关闭进程调用，也就是说，当应用程序域（CLR 术语，指应用程序所有名称存在的整个空间）关闭时。

在清单 6-17 中，一个文件使用本机文件句柄（一种非托管资源）打开。另一个文件使用 `StreamWriter` 类打开。

### 清单 6-17. 处理托管和非托管资源

```cpp
// file_converter.cpp

#include <stdio.h>

#include <string.h>

#include <stdlib.h>

#include <vcclr.h> // 用于 PtrToStringChars
```

```cpp
using namespace System;

using namespace System::IO;

// 一个本机类
```

```cpp
class FileNative
{
    // CRT 文件指针
    FILE* fp;
public:
    void Open(const char* filename)
    {
        int err = fopen_s(&fp, filename, "r");
        if (err)
        {
            printf("打开文件 %s 时出错。错误代码 %d。\n", filename, err);
        }
    }
    int Read(char* line)
    {
        int val = fread(line, 1, 1, fp);
        if (feof(fp))
        {
            return 0;
        }
        return val;
    }
    void Close()
    {
        if (fp)
            fclose(fp);
    }
};
```

```cpp
// 一个包含托管资源 (StreamWriter) 和本机资源 (fileNative，一个包含本机文件的本机类) 的托管类
ref class FileConverter
{
    FileNative* fileNative;
    StreamWriter^ sw;
public:
    FileConverter(String^ source_file)
    {
        fileNative = new FileNative();
        pin_ptr<const wchar_t> wfilename = PtrToStringChars(source_file);
        size_t convertedChars = 0;
        size_t sizeInBytes = ((source_file->Length + 1) * 2);
        errno_t err = 0;
        char *filename = (char *)malloc(sizeInBytes);
        err = wcstombs_s(&convertedChars,
                         filename, sizeInBytes,
                         wfilename, sizeInBytes);
        if (err != 0)
            printf_s("wcstombs_s 失败！\n");
        fileNative->Open(filename);
    }
    void Convert(String^ dest_file)
    {
        String^ text;
        char ptr[1024];
        int len;
        try
        {
            sw = gcnew StreamWriter(dest_file);
        }
        catch(Exception^ e)
        {
            Console::WriteLine("发生错误。{0}", e->Message);
        }
        while ((len = fileNative->Read(ptr)) != 0)
        {
            // 此版本的字符串构造函数接受
            // 一个 char* 指针、一个偏移量和一个字符数，
            // 用于从字符数组的一部分创建字符串。
            text = gcnew String(ptr, 0, len);
            Console::Write(text);
            sw->Write(text);
        }
    }
    // 一种无需等待清理即可立即关闭文件的方法。
    void Close()
    {
        if (sw != nullptr)
            sw->Close();
        fileNative->Close();
    }
    // 析构函数：关闭托管文件流，并调用终结器。
    ~FileConverter()
    {
        if (sw != nullptr)
            sw->Close();
        this->!FileConverter();
    }
    // 终结器：关闭本机文件句柄。
    !FileConverter()
    {
        fileNative->Close();
    }
};
```

```cpp
int main(array<String^> ^ args)
{
    if (args->Length < 2)
    {
        Console::WriteLine("用法：file_converter <源文件> <目标文件>");
        return -1;
    }
    // 尝试 true 和 false 两个值。
    bool stack_semantics = true;
    if (stack_semantics)
    {
        // 使用栈语义创建 Converter，因此当 main 退出时，
        // 析构函数（和终结器）会被调用。
        FileConverter converter(args[0]);
        converter.Convert(args[1]);
    }
    else
    {
        // 使用堆语义创建 Converter。析构函数不会被调用，
        // 因此必须通过调用 Close 方法来关闭文件。从终结器中关闭文件是行不通的，
        // 因为 StreamWriter 对象可能处于无效状态。
        FileConverter^ converter = gcnew FileConverter(args[0]);
        converter->Convert(args[1]);
        converter->Close(); // 或者：delete converter;
    }
}
```

## 终结器的陷阱

你应该意识到，在终结器中，你的对象可能已经被部分销毁。同样位于堆上的任何托管对象可能已经被销毁，因为垃圾回收器可能已经清理了它们。终结器代码不应假设任何托管对象仍然有效。假设你想避免在使用堆语义时调用 `Close`，如清单 6-17 所示，并决定将流的关闭操作移到终结器中，如清单 6-18 所示。

### 清单 6-18. 在终结器中关闭流

```cpp
!FileConverter()
{
    if (sw != nullptr)
        sw->Close(); // 此处有问题
    fileNative->Close();
}
```

问题在于，底层流对象可能已经被垃圾回收过程释放，从而会抛出异常。这很可能会导致进程崩溃。通常，引用类型的对象在终结器中可能处于无效状态。值类型的对象以及尚未清理的非托管对象可以安全使用。

我注意到，许多试图学习 C++/CLI 析构和终结的人，尚未完全理解析构和终结的工作原理，他们发现自己无法记住是析构函数应该调用终结器，还是反过来。

记住这种模式的关键是记住终结器代码非常受限。你不能在终结器中访问托管对象。析构函数中没有这种限制。

因此，如果析构函数负责释放托管资源，那么终结器就不可能调用析构函数，因为那会使析构函数代码受到与终结器代码相同的限制，这可能会阻止某些清理工作的进行。

让我们再看一个例子，清单 6-19，它应该能清楚地说明终结器的危险。

### 清单 6-19. 一个危险的终结器

```cpp
// finalizer_pitfalls.cpp
#using "System.dll"
#using "System.Data.dll"
using namespace System;
using namespace System::Data::SqlClient;

ref class DataConnection
{
    SqlConnection^ conn;
public:
    DataConnection()
    {
        conn = gcnew SqlConnection(
            "Server=(local);Uid=sa;Pwd=****;Initial Catalog=master");
        conn->Open();
    }
    // ... 更多代码 ...
    ~DataConnection()
    {
        this->!DataConnection();
    }
    !DataConnection()
    {
        try {
            Console::WriteLine("正在关闭连接...");
            conn->Close();
        }
        catch(Exception^ e)
        {
            Console::WriteLine("发生错误！" + e->Message);
        }
    }
};
```

```cpp
void UseData()
{
    DataConnection connection1;
    DataConnection^ connection2 = gcnew DataConnection();
    // 使用连接。
}

int main()
{
    UseData();
    // 强制进行垃圾回收，以说明问题。
    GC::Collect();
}
```

这里，我们创建了两个连接对象，这次使用的是 `SqlConnection`。一个连接在函数 `UseData` 中使用栈语义声明；另一个使用堆语义创建。

当 `UseData` 函数退出时，`connection1` 的析构函数被调用，但 `connection2` 的析构函数未被调用，它变成了一个孤立对象。然后，当发生垃圾回收时（本例中通过调用 `GC::Collect` 人为强制触发，但在实际代码中原则上也可能在某个时刻发生），会生成一个异常。在这种情况下，报告的错误是“发生错误！内部 .Net Framework 数据提供程序错误 1”。

更多时候，你可能没有捕获到异常，进程就会直接崩溃。问题是，哪里出错了？在你意识到发生了什么之前，这些错误可能极难诊断。这里的问题在于，你不能依赖托管对象在从终结器调用时仍然存在。另一方面，从析构函数中引用这些对象是安全的，因为当析构函数运行时，对象及其所有成员仍然完好无损。在这种情况下，你应该将数据连接关闭操作移到析构函数中，并确保调用 `delete` 或使用栈语义来强制调用析构函数并关闭连接。

底线是，对于持有资源的类，你不能忽略调用 `delete`。

如果这看起来令人失望，请记住，托管环境可能非常擅长清理内存，但它并非设计为为其他资源提供同样的自动清理功能。对于这些资源，最佳实践是让每个*带有析构函数的类*的 `gcnew` 都对应一个 `delete`，或者更好的是，使用栈语义。

## 总结

在本章中，你了解了 C++/CLI 引用类和值类（以及结构体），以及它们与本机类的区别。你还了解了类初始化以及 `literal` 和 `initonly` 成员。

你已经了解了如何实现一个完整的类示例——拼字游戏。你还学习了如何在引用类型和值类型中使用 `this` 指针，以及如何在程序集中控制对类型的访问。你看到了如何在托管类中持有指向本机类型的指针，反之亦然。最后，你学习了对象清理，包括析构函数和终结器。

在下一章中，你将深入研究 .NET 类的成员，特别是属性、运算符和事件。