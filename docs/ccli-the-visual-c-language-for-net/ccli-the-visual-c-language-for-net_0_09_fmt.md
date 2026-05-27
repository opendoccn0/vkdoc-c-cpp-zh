# 第 9 章 接口

`接口`可以包含方法声明（包括属性和事件）和静态方法，但不能包含实例方法定义和实例数据成员。如你所知，接口在 `C++/CLI` 中部分取代了多重继承。然而，这里不使用“继承自”这个词，而是使用“实现”，因为实现接口的类必须为接口中声明的所有实例方法提供方法体，即使它是一个抽象类。

■ **注意** 尽管 CLI 本身允许实现接口的抽象类保留未实现的方法，但在 `C++/CLI` 中是不允许的。

你可能习惯于在经典 `C++` 中使用指向基类的指针或引用来编写多态函数。你也可以通过接口句柄来实现这一点。通常，如果你希望代码能用于各种可能不相关的对象（例如，一个以接口句柄为参数的方法），你会编写使用接口句柄的代码。只要所有这些对象类型都实现了该接口，你就可以使用该函数，而无需知道实际的基础对象类型。而且，由于每个实现接口的类都定义了自己对接口方法的实现，因此实现同一接口的不同类的行为可能差异很大。

## 接口与抽象类

抽象类和接口在功能上有些相似，但在 `CLI` 编程中有不同的用途。一个类可以实现多个接口，但只能从一个类派生。在设计良好的类库中，派生类与抽象基类之间的关系通常被称为“is-a”关系。接口关系则略有不同——实现接口的类与接口之间的关系可以描述为“as-a”。通过特定接口 `I` 访问类型 `R` 的对象，相当于将类型 `R` 的对象“当作”一个 `I` 来处理。你也可以说实现接口就像履行一份契约。接口通常封装对象行为的某些方面，而不是像抽象基类那样封装对象的身份。快速浏览 `.NET` Framework 接口可以发现，许多接口都有“-ible”或“-able”后缀：`IEnumerable`、`IComparable`、`IDisposable`。通常（但并非总是如此），接口与对象能够参与的特定活动相关。

在实际应用中，抽象类在库的后续版本中更容易修改。如果你发布了一个包含接口的库，随后又发布了包含新方法的新版本库，那么所有使用该接口的人都必须在其类中添加该方法。而对于抽象类，你可以选择提供该方法的虚实现，因此只要该实现对于任何派生类来说是可接受的，抽象类的用户就无需进行任何更改。对于接口，则没有选择：任何实现修改后接口的类都必须添加该实现。根据具体情况，这可能是可取的，也可能不可取。

## 声明接口

清单 9-1 展示了如何在 `C++/CLI` 中声明和使用接口。上下文关键字 `interface` 与 `class` 一起使用。接口的所有成员自动为 `public`，因此在接口声明中无需访问说明符。任何其他访问控制说明符都会导致错误。

接口的使用方式类似于基类，不同之处在于接口列表中可以指定多个接口。实现接口方法的方法必须是虚方法。

### 清单 9-1. 声明和实现接口

```cpp
// interface.cpp

interface class IInterface
{
    void f();
    int g();
};

ref class R : IInterface
{
public:
    // 需要 virtual 关键字来实现接口方法。
    virtual void f() { }
    virtual int g() { return 1; }
};
```

如果要实现多个接口，它们之间用逗号分隔，位于基类列表中，如清单 9-2 所示。

### 清单 9-2. 实现多个接口

```cpp
// interfaces_multiple.cpp

interface class IA { void f(); };
interface class IB { void g(); };

// 实现多个接口：
ref class R : IA, IB
{
public:
    virtual void f() {}
    virtual void g() {}
};
```

类名后冒号后面的基类列表列出了所有要实现的接口和基类（如果指定），顺序不限。引用类型的隐式基类 `Object`，或值类型的隐式基类 `System::ValueType`，可以显式列出，如清单 9-3 所示。

### 清单 9-3. 显式指定隐式基类

```cpp
// interface_list.cpp

using namespace System;

interface class IA {};
interface class IB {};

ref class Base : IA // 正确
{ };

ref class Derived : Base, IA // 正确：基类在前。
{ };

ref class A : Object, IA // 正确：可以显式声明 Object。
{ };

value class V : ValueType, IA // 正确：值类继承自 ValueType。
{ };

ref class B : IB, Base // 正确。基类不必出现在第一位（与 C# 不同）。
{ };
```

## 接口实现其他接口

接口声明本身也可以要求实现其他接口。使用这种构造时，意味着实现该接口的类必须实现接口体中声明的所有方法，以及添加到基类列表中的接口所声明的任何方法。清单 9-4 说明了这种模式。

### 清单 9-4. 接口继承

```cpp
// interfaces_implementing_interfaces.cpp

interface class IA { void f(); };
interface class IB : IA { void g(); };

ref class R : IB
{
public:
    virtual void f() {}
    virtual void g() {}
};
```

当接口继承自其他接口时，方法声明中不使用 `new` 和 `override` 说明符。这些说明符仅适用于类继承。事实上，一个有趣的情况是，一个类既从基类继承了一个方法，又从一个接口实现了同名方法。在这种情况下，`new` 将指示该方法与基类方法不同（参见清单 9-5）。

### 清单 9-5. 使用 new 实现接口方法

```cpp
// base_and_interface.cpp

using namespace System;

ref class B
{
public:
    virtual void f() { Console::WriteLine("B::f"); }
    virtual void g() { Console::WriteLine("B::g"); }
};

interface class I
{
    void f();
    void g();
};

ref class C : B, I
{
public:
    // f 实现了 I::f，但未覆盖 B::f
    virtual void f() new
    {
        Console::WriteLine("C::f");
    }

    // g 覆盖了 B::g 并实现了 I::g
    virtual void g() override
    {
        Console::WriteLine("C::g");
    }
};

int main()
{
    B^ b = gcnew B();
    C^ c = gcnew C();
    I^ i = c;

    // 使用 new 说明符时的行为
    b->f(); // 调用 B::f
    c->f(); // 调用 C::f
    i->f(); // 调用 C::f，因为 C::f 实现了 I::f
    B^ bc = c; // b 指向 C 的实例
    bc->f(); // 调用 B::f，因为 C::f 不相关

    // 使用 override 说明符时的行为
    b->g(); // 调用 B::g
    c->g(); // 调用 C::g
    i->g(); // 调用 C::g，因为 C::g 实现了 I::g
    bc->g(); // 调用 C::g，因为 C::g 覆盖了 B::g
}
```

清单 9-5 的输出如下：

```
B::f
C::f
C::f
B::f
B::g
C::g
C::g
C::g
```

## 包含属性和事件的接口

接口可以包含属性和事件，但不能包含字段。实现类必须实现普通属性的 `get` 和 `set` 方法，或实现事件。这可以通过在实现类中重新声明普通属性或事件来实现，如清单 9-6 所示。

### 清单 9-6. 实现属性和事件

```cpp
// interface_properties_events.cpp

using namespace System;

interface class I
{
    property int P1;
    event EventHandler^ E;
    property int P2
    {
        int get();
        void set(int v);
    }
};

ref class R : I
{
    int value;
public:
    virtual property int P1;
    virtual event EventHandler^ E;
    virtual property int P2
    {
        int get() { return value; }
        void set(int v) { value = v; }
    }
};
```

## 接口名称冲突

接口方法与类方法之间，或同一类实现的多个接口的方法之间，可能会发生名称冲突。当类的方法与接口方法冲突时，可以使用上一章中介绍的显式实现语法来指定哪个方法实现接口方法（参见清单 9-7）。

### 清单 9-7. 消除名称冲突歧义

```cpp
// class_interface_method_ambiguity.cpp

using namespace System;

interface class IA
{
    void f();
};

ref class A : IA
{
public:
    // 注意此处未使用 new。
    void f()
    {
        Console::WriteLine("A::f");
    }
```

// 显式实现语法

```cpp
// 显式实现语法

virtual void fIA() = IA::f
{
    Console::WriteLine("A::fIA implementing IA::f");
}
};
int main()
{
    A^ a = gcnew A();
    IA^ ia = a;
    ia->f();
    a->f();
}
```

以下是清单 9-7 的输出：

```
A::fIA implementing IA::f
A::f
```

如您所见，调用的方法取决于是通过接口还是通过对象来访问该方法。现在，让我们转向一个类实现两个同名接口的情况。

C++/CLI（以及 C# 和 VB .NET 等其他 CLI 语言）中的继承与 Java 等其他语言中的接口继承不同。Java 与 CLI 的接口继承模型之间的主要区别在于，CLI 中的接口彼此独立，而在 Java 中，当出现名称冲突时（例如，同一类型实现的多个接口具有同名方法），接口之间可能会相互干扰。

在 Java 继承模型中，这种歧义必须解析为单个方法。而在 CLI 继承模型中，这两种方法都可以在类型上使用，并且您可以根据所使用的接口指针来访问它们。此规则类似于 COM 中接口所使用的规则。

这实际上意味着，当您创建一个实现两个具有相似方法名称的接口的类时，您无需担心可能出现的名称冲突。在 Java 中，创建一个能够同时有效实现两个接口的方法可能很困难。而在基于 CLI 的语言中，这两种方法可以共存，并且所使用的接口句柄决定了调用哪个方法。

显式接口实现是一种语言构造，允许你处理存在名称冲突的接口。你需要为每个包含该方法的接口创建一个方法定义，并以特定方式标记，使编译器知道这是通过给定接口句柄类型访问时应使用的方法版本。如果不是通过接口句柄，而是通过对象类型的句柄访问，则调用代码必须通过在调用中指定接口来消除歧义。

请考虑代码清单 9-8。

**代码清单 9-8.** *通过指定接口消除歧义*

```cpp
// interface_name_collision.cpp

using namespace System;

interface class I1 { void f(); };

interface class I2 { void f(); };

ref class R : I1, I2
{
public:
    virtual void f()
    { Console::WriteLine("R::f"); }
};

int main()
{
    R^ r = gcnew R();
    r->f(); // R::f() 同时实现了 I1 的 f 和 I2 的 f
}
```

代码清单 9-8 中的名称冲突并非错误，输出也如你所料：`R::f`

在代码清单 9-8 中，类 `R` 中的函数 `f` 同时实现了 `I1` 和 `I2` 版本的 `f`。如果存在冲突的函数在两个接口中具有相同的含义，这可能是可取的，

但如果接口对 `f` 的含义和功能有不同的理解，则需要分别显式实现从每个接口继承的函数。该语言提供了实现此功能的支持，如代码清单 9-9 所示。

**代码清单 9-9.** *分别实现继承的函数*

```cpp
// explicit_interface_implementation.cpp

using namespace System;

interface class I1 { void f(); };

interface class I2 { void f(); };

ref class R : I1, I2
{
public:
    virtual void f1() = I1::f
    {
        Console::WriteLine("R::f1 == I1::f");
    }
    virtual void f2() = I2::f
    {
        Console::WriteLine("R::f2 == I2::f");
    }
};

int main()
{
    R^ r = gcnew R();
    I1^ i1 = r;
    I2^ i2 = r;
    r->f1(); // 正确 -- 通过对象调用。
    r->f2(); // 正确 -- 通过对象调用。
    // r->f(); // 错误：f 不是 R 的成员。
    i1->f(); // 正确 -- 调用 f1。
    i2->f(); // 正确 -- 调用 f2。
    // r->I1::f(); // 编译器错误："直接调用将在运行时失败"。
    // r->I1::f1(); // 错误：f1 不是 I1 的成员。
}
```

最后两个调用不受支持。代码清单 9-9 的输出如下：

```
R::f1 == I1::f
R::f2 == I2::f
R::f1 == I1::f
R::f2 == I2::f
```

## 接口与访问控制

你还可以强制某个方法*仅*通过接口可用，而*不*作为对象实例上的方法使用。使用显式实现语法，你可以设置一个私有方法，该方法显式实现接口方法。尝试通过类句柄或对象在类外部调用该方法将产生编译错误。该方法可以通过接口调用而不会出错（参见代码清单 9-10）。

**代码清单 9-10.** *使用私有方法实现接口*

```cpp
// interface_private.cpp

interface class IInterface
{
    void f();
    int g();
};

ref class R : IInterface
{
    // 实现接口需要 virtual 关键字。
    virtual void f() sealed = IInterface::f
    { }

public:
    virtual int g() { return 1; }
};

int main()
{
    R^ r = gcnew R();
    IInterface^ ir = r;
    ir->f(); // f 可以通过接口调用。
    // r->f(); // 错误：f 是私有的。
    r->g(); // 正确
}
```

## 接口与静态成员

除了虚方法之外，接口还可以拥有静态方法和静态字段。像代码清单 9-11 中的代码是合法的。接口上的静态方法是非虚的，就像所有静态方法一样，因此如果你的实现类也定义了一个同名方法，那将是不同的方法。调用哪个方法取决于方法的访问方式。

**代码清单 9-11.** *包含静态字段和方法的接口*

```cpp
// interfaces_static.cpp

using namespace System;

interface class IA
{
    static int i = 6;
    static const int j = 100;
    static void f() { Console::WriteLine("IA::f " + i); }
};

ref class A : IA
{
public:
    static void f() { Console::WriteLine("A::f " + IA::j); }
};

int main()
{
    A^ a = gcnew A();
    IA^ ia = a;
    ia->f(); // 通过接口句柄调用 IA::f
    a->f(); // 通过对象句柄调用 A::f
    IA::f(); // 调用 IA::f
    A::f(); // 调用 A::f
    a->IA::f(); // 调用 IA::f
}
```

以下是清单 9-11 的输出：

```
IA::f 6
A::f 100
IA::f 6
A::f 100
IA::f 6
```

## 接口中的文本

接口可以包含文本字段，但不能包含非常量静态字段。回顾第 6 章，通过 `#using` 导入常量的程序集不会将静态常量字段视为常量，而文本字段在这种情况下则会被视为常量（参见清单 9-12）。

**清单 9-12.** *在接口中使用文本*

```cpp
// interfaces_constants.cpp

interface class I
{
    static const int i = 100; // 正确：允许静态成员
    literal int j = 50; // 正确：允许文本
    // const int k; // 错误：非常量字段
};
```

## 常用的 .NET Framework 接口

.NET Framework 使用了大量接口。任何使用 .NET Framework 进行编程的人都应该了解最常见的那些接口。下面我将介绍其中的几个。

### `IComparable`

当你希望自己的类型支持排序算法（该算法需要调用同类型对象之间的比较方法）时，可以实现 `IComparable`。`IComparable` 可以说是你能想象到的最简单的接口，因为它只有一个方法 `CompareTo`。`CompareTo` 接受一个 `Object` 作为参数，因此你应该检查对象的类型以确保比较有意义。`IComparable` 也有一个泛型形式。泛型形式使用类型化参数而非非类型化参数，因此无需检查传入对象的类型。这些常见 .NET Framework 接口的泛型形式是在 .NET 2.0 中引入的，并且优先于非泛型形式。清单 9-13 是使用 `IComparable` 泛型形式的示例。

**清单 9-13.** *使用泛型 `IComparable`*

```cpp
// message_comparable_generic.cpp

using namespace System;

enum class SortByEnum
{
    SortByDate,
    SortByFrom,
    SortBySubject
};

ref class Message : IComparable<Message^>
{
public:
    static property SortByEnum SortCriterion;
    property DateTime DateReceived;
```

# `IEnumerable` 和 `IEnumerator`

实现了 `IEnumerable` 的类的实例可以使用 `for each` 语句进行迭代。我们希望能够编写的代码可能如下所示（我们将在本章后面的清单 9-15 中开发代表扑克牌的 `Card` 类）：
```cpp
for each (Card c in deck)
{
    Console::WriteLine("{0} of {1}", c.Rank, c.Suit.ToString());
}
```
要在自己的数据结构中使用 `for each`，必须实现 `IEnumerable`。`IEnumerable` 声明了一个单一方法：`GetEnumerator`。`GetEnumerator` 方法返回一个 `IEnumerator` 句柄。实际返回的类型是一个枚举器，即你定义的一个实现 `IEnumerator` 接口的对象。`IEnumerator` 接口的代码如清单 9-14 所示。

## 清单 9-14. `IEnumerator`
```cpp
interface class IEnumerator
{
    property Object^ Current;
    bool MoveNext();
    void Reset();
};
```

清单 9-15 是一个实现 `IEnumerable` 的数据结构示例，因此它支持使用 `for each` 语句进行迭代。关于这段代码，有几点需要注意。首先，某些方法实现了两个不同的版本。我们需要实现 `IEnumerable` 中的 `GetEnumerator`，但我们使用了显式接口实现，使该方法变为私有，并实现了一个不同的公共 `GetEnumerator`。`for each` 语句将使用非虚方法，从而带来一定的效率提升。我们对 `CardEnumerator::Current` 属性也做了同样的处理；显式接口实现必须放在访问器方法上，而不是属性上。

其次，`CardEnumerator` 是一个嵌套类。到目前为止，我还没有专门讨论过嵌套类，但它们在 C++/CLI 中的工作方式与在经典 C++ 中相同。嵌套使实现更加整洁，因为否则我们需要前向声明或一些外部定义，因为 `Cards` 和 `CardEnumerator` 会相互引用。

第三，我们在迭代集合之前创建了集合的快照。这是实现 `IEnumerable` 时经常被忽视但非常重要的部分。当集合发生变化时，枚举该集合会使枚举失效。有几种方法可以处理这个问题。

一种方法是在枚举开始时创建集合的快照。根据实现方式，这可能会很慢。更快的方法是添加一个布尔字段 `changed`，并在修改集合的方法（如 `Shuffle` 方法）中将其设置为 `true`。然后，`MoveNext` 和 `Current` 属性会检查此字段，如果已设置，则抛出 `InvalidOperationException`。在第 11 章中，当你看到如何实现泛型链表时，会遇到后一种方法。

这两种方法会产生略有不同的运行时行为。使用快照方法，我们可以调用修改集合的方法，这些方法会影响原始集合，但不会影响我们正在迭代的副本。使用另一种方法，每当集合被修改时，都会生成一个 `InvalidOperationException`。

## 清单 9-15. 枚举扑克牌
```cpp
// cards_enumerable.cpp
using namespace System;
using namespace System::Text;
using namespace System::Collections;

enum class SuitEnum { Diamonds, Clubs, Hearts, Spades };

// 表示一张扑克牌
value struct Card
{
    SuitEnum Suit;
    unsigned int Rank;
    literal int CHAR_HEART = 3; // ANSI 红心字符
    literal int CHAR_DIAMOND = 4; // ANSI 方块字符
    literal int CHAR_CLUB = 5; // ANSI 梅花字符
    literal int CHAR_SPADE = 6; // ANSI 黑桃字符

    // 使用 ANSI 扑克牌值渲染双字符扑克牌。
    virtual String^ ToString() override
    {
        StringBuilder^ s = gcnew StringBuilder();
        if (Rank <= 0 || Rank > 13)
            throw gcnew InvalidOperationException();
        else if (Rank < 11)
        {
            s->Append(Rank);
        }
        else
        {
            switch (Rank)
            {
                case 11: // J
                    s->Append("J");
                    break;
                case 12: // Q
                    s->Append("Q");
                    break;
                case 13: // K
                    s->Append("K");
                    break;
                default:
                    throw gcnew InvalidOperationException();
            }
        }
        switch (Suit)
        {
            case SuitEnum::Clubs:
                s->Append(CHAR_CLUB, 1);
                break;
            case SuitEnum::Hearts:
                s->Append(CHAR_HEART, 1);
                break;
            case SuitEnum::Diamonds:
                s->Append(CHAR_DIAMOND, 1);
                break;
            case SuitEnum::Spades:
                s->Append(CHAR_SPADE, 1);
                break;
            default:
                throw gcnew InvalidOperationException();
        }
        return s->ToString();
    }
};

// Cards: 表示一组牌的集合
ref class Cards : IEnumerable
{
    array<Card>^ card_array;
    literal int K = 13; // 国王牌的序号位置

    property String^ From;
    property String^ Subject;
    property String^ Body;

    Message(DateTime dt, String^ from, String^ subject, String^ body)
    {
        DateReceived = dt;
        From = from;
        Subject = subject;
        Body = body;
    }

    virtual int CompareTo(Message^ msg)
    {
        switch (SortCriterion)
        {
            case SortByEnum::SortByDate:
                return this->DateReceived.CompareTo(msg->DateReceived);
            case SortByEnum::SortByFrom:
                return this->From->CompareTo(msg->From);
            case SortByEnum::SortBySubject:
                return this->Subject->CompareTo(msg->Subject);
            default:
                throw gcnew InvalidOperationException();
        }
    }
    // 其他方法...
};

// 按排序顺序打印消息头。
void PrintHeaders(array<Message^>^ messages, SortByEnum sortOrder)
{
    Message::SortCriterion = sortOrder;
    Array::Sort(messages);

    for (int i = 0; i < messages->Length; i++)
    {
        Console::WriteLine("Received: {0} From: <{1}> Subject: {2}",
            messages[i]->DateReceived,
            messages[i]->From,
            messages[i]->Subject);
    }
    Console::WriteLine();
}

int main()
{
    // 创建一些消息。
    array<Message^>^ message_array =
    {
        gcnew Message( DateTime(2006, 1, 12), "Nancy Carlisle", "Dog Jokes", ""),
        gcnew Message( DateTime(2006, 1, 15), "George Jones", "Bark mulch order", ""),
        gcnew Message( DateTime(2006, 1, 2), "George Jones", "Bark mulch offer", ""),
        gcnew Message( DateTime(2005, 12, 31), "Jeni Hogenson", "Wedding Anniversary", "")
    };

    PrintHeaders(message_array, SortByEnum::SortByDate);
    PrintHeaders(message_array, SortByEnum::SortByFrom);
    PrintHeaders(message_array, SortByEnum::SortBySubject);
}
```

# C++/CLI 中的接口

## 枚举集合

```cpp
literal int CARDS_IN_DECK = 52; // 一副牌中的牌数

public:
    Cards()
    {
        // 创建一副标准牌组。
        card_array = gcnew array<Card>(CARDS_IN_DECK + 1);
        for (int i = 1; i <= K; i++)
        {
            card_array[i].Suit = SuitEnum::Diamonds;
            card_array[i].Rank = i;
            card_array[i + K].Suit = SuitEnum::Clubs;
            card_array[i + K].Rank = i;
            card_array[i + 2*K].Suit = SuitEnum::Hearts;
            card_array[i + 2*K].Rank = i;
            card_array[i + 3*K].Suit = SuitEnum::Spades;
            card_array[i + 3*K].Rank = i;
        }
    }

    Cards(const Cards% c)
    {
        card_array = gcnew array<Card>(c.card_array->Length);
        for (int i = 0; i < c.card_array->Length; i++)
        {
            card_array[i] = c.card_array[i];
        }
    }

    // 默认索引属性。允许使用
    // Cards[i] 语法按索引获取牌。
    property Card default[int]
    {
        Card get(int index)
        {
            return card_array[index];
        }
        void set(int index, Card card)
        {
            card_array[index] = card;
        }
    }

    // 此集合中的牌数
    property int Count
    {
        int get()
        {
            return card_array->Length;
        }
    }

    // 洗牌此集合中的牌。
    void Shuffle()
    {
        // 交换 5000 张牌。
        Random^ random = gcnew Random();
        for (int i = 0; i < 5000; i++)
        {
            int card1 = (int)Math::Ceiling(random->NextDouble() * CARDS_IN_DECK);
            int card2 = (int)Math::Ceiling(random->NextDouble() * CARDS_IN_DECK);
            Card temp = this[card1];
            this[card1] = this[card2];
            this[card2] = temp;
        }
    }

private:
    // IEnumerable::GetEnumerator 方法
    // 编译器要求将私有虚方法标记为 sealed。
    virtual System::Collections::IEnumerator^ GetEnumeratorNonGeneric() sealed
        = System::Collections::IEnumerable::GetEnumerator
    {
        return GetEnumerator();
    }

public:
    // 为提高效率而设的非虚 GetEnumerator 方法；虚
    // 方法调用非虚方法。For each 使用
    // 非虚方法。
    IEnumerator^ GetEnumerator()
    {
        return (IEnumerator^) gcnew CardEnumerator(this);
    }

    // 嵌套的枚举器类
    ref class CardEnumerator : IEnumerator
    {
        int current;
        Cards^ cards;

    public:
        CardEnumerator(Cards^ cards_in)
        {
            // 通过调用复制构造函数快照集合。
            cards = gcnew Cards(*cards_in);
            // 枚举器应始终从第一个元素 *之前* 开始，因此
            // 在基于零的集合中为 -1，但此处为 0。
            current = 0;
        }

    private:
        // 实现 IEnumerator Current 属性
        virtual property Object^ _Current
        {
            // 在 get 方法上使用显式接口实现语法，而不是属性。编译器要求将私有
            // 虚方法标记为 "sealed"。
            Object^ get() sealed = System::Collections::IEnumerator::Current::get
            {
                return Current;
            }
        }

    public:
        // 为获得最大效率而设的非虚 Current 属性
        property Card Current
        {
            Card get()
            {
                if (current <= 0 || current >= cards->Count )
                    throw gcnew InvalidOperationException();
                return cards[current];
            }
        }

        // 实现 IEnumerator::MoveNext 方法。
        virtual bool MoveNext()
        {
            current++;
            if (current <= 0 || current > cards->Count)
                throw gcnew InvalidOperationException();
            else
                return current < cards->Count;
        }

        // 实现 IEnumerator::Reset 方法。
        virtual void Reset()
        {
            current = 0;
        }
    };
};

void PrintAll(Cards^ deck)
{
    for each (Card c in deck)
    {
        Console::Write("{0} ", c, c.Rank, c.Suit);
        // 对迭代没有影响，因为集合是快照
        // 但 deck 在下次使用时将保持洗牌状态
        deck->Shuffle();
    }
    Console::WriteLine();
}

int main()
{
    Cards^ deck = gcnew Cards();
    PrintAll(deck);
    PrintAll(deck);
}
```

清单 9-15 的输出将类似于：

1♦ 2♦ 3♦ 4♦ 5♦ 6♦ 7♦ 8♦ 9♦ 10♦ J♦ Q♦ K♦ 1♣ 2♣ 3♣ 4♣ 5♣ 6♣ 7♣ 8♣ 9♣ 10♣ J♣ Q♣ K♣
1♥ 2♥ 3♥ 4♥ 5♥ 6♥ 7♥ 8♥ 9♥ 10♥ J♥ Q♥ K♥ 1♠ 2♠ 3♠ 4♠ 5♠ 6♠ 7♠ 8♠ 9♠ 10♠ J♠ Q♠ K♠
1♠ 3♦ 4♣ 9♥ 5♦ Q♦ 2♥ 4♠ J♠ Q♣ K♣ 9♣ 7♣ J♣ 1♥ K♠ J♦ 10♠ 3♣ 8♣ 1♣ 10♥ 3♥ 6♦ 3♠ 6♠
8♠ 5♣ 2♣ 9♠ 5♠ 8♦ 4♦ Q♠ 4♥ 7♥ 2♠ 8♥ 6♥ 10♣ J♥ 9♦ K♦ 2♦ 5♥ K♥ 7♦ 1♦ 7♠ 10♦ 6♣ Q♥

与 `IComparable` 类似，`IEnumerable` 接口同时具有泛型和非泛型两种形式。泛型形式继承自非泛型形式，因此如果你的类实现了泛型形式，就必须同时实现 `IEnumerable` 和 `IEnumerable<T>`。这将为你提供两个版本的 `GetEnumerator`：一个泛型版本，一个非泛型版本。

当然，.NET Framework 中还定义了许多其他接口。其中许多接口旨在由你的类实现，以便利用框架中的某些功能。

## 接口与动态加载类型

接口的一个常见用途是实现运行时可扩展性，例如允许用户在运行时将自己的对象添加到系统中。你可以向用户提供一个公共接口。然后，你的代码将在内部使用接口句柄编写，这样当用户的类型被加载时，他们的方法就会被调用。为了实现这一点，你需要动态加载用户的程序集，然后调用该程序集中的某个方法来创建对象，并返回一个以用户对象为底层类型的接口句柄。

你将使用 .NET Framework 的 `Assembly` 类来动态加载程序集，并使用 .NET Framework 的*反射*功能来获取动态加载程序集中的类型。反射类似于经典 C++ 中运行时类型信息（RTTI）的增强版。它比 RTTI 复杂得多，主要是因为 CLR 为 .NET Framework 类型跟踪了所有元数据。事实上，反射是使用 CLR 编写现代应用程序更容易的关键原因。由于现代应用程序通常需要比过去的单体应用程序更具可扩展性，你需要在运行时与你在编译时可能从未设想过的类型和对象进行交互。让我们回到可扩展在线角色扮演游戏的例子。

我们希望用户能够在游戏中实现他们自己的生物或怪物。我们发布一个接口，并将其分发到扩展工具包的程序集中。我们的接口可能类似于清单 9-16 所示。我们的程序集还将包含接口中使用的任何类，例如清单 9-16 中提到的 `AnimationSequence2D` 类、`Attack` 类和 `AttackTypeEnum`。

### 清单 9-16：用于扩展怪物游戏的接口

```cpp
// extension_monster.cpp
namespace MonsterExtensions
{
    // 假设 AnimationSequence2D、Attack 和 AttackTypeEnum 是公共类
    public interface class IMonster
    {
        property String^ Name;
        property int Strength;
        property AnimationSequence2D^ Frames;
        Attack^ GenerateAttack(AttackTypeEnum attacktype);
        void DefendAttack(Attack^ attack);
        // 等等。
    };
}
```

我们的用户实现用于生成攻击和防御攻击的接口方法，并实现所有必要的初始化代码来设置接口属性的值，如清单 9-17 所示。

### 清单 9-17：实现怪物游戏接口

```cpp
// mymonster.cpp
#using "extension_monster.dll"
using namespace System;
using namespace MonsterExtensions;

public ref class MyMonster : IMonster
{
public:
    virtual property String^ Name;
    virtual property int Strength;
    virtual property AnimationSequence2D^ Frames;

    virtual Attack^ GenerateAttack(AttackTypeEnum attacktype)
    {
        // 生成一次攻击。
        return gcnew Attack(/* 攻击详情在此处 */);
    }

    virtual void DefendAttack(Attack^ attack)
    {
        // 处理攻击的代码
    }
};
```

我们将提供一种使用 .NET Framework 的 `Assembly` 类加载用户程序集的方法。我们将向用户查询他们的程序集名称以及实现 `IMonster` 的类名称（参见清单 9-18）。

### 清单 9-18：加载用户程序集

```cpp
#using "IMonster.dll"
#using "extension_monster.dll"
using namespace System;
using namespace MonsterExtensions;
using namespace System::Reflection;

IMonster^ GetExtensionMonsterInterface(String^ userMonsterAssemblyFileName, String^ userMonsterClassName)
{
    Assembly^ userMonsterAssembly = Assembly::LoadFrom( userMonsterAssemblyFileName );
    IMonster^ userMonster = (IMonster^) userMonsterAssembly->CreateInstance( userMonsterClassName );
    return userMonster;
}
```

从那时起，我们将通过 `IMonster` 接口使用用户提供的类。你将在下一章中了解更多关于反射的内容。

## 总结

在本章中，你学习了 C++/CLI 中接口的设计理念，以及显式接口实现和在接口上使用属性时的特殊注意事项。你还了解了一些 .NET Framework 中常用的接口，例如 `IComparable`（它使你能够使用集合类对类型实例进行排序）和 `IEnumerable`（它使你能够在类型上使用 `for each` 语句）。

你还考虑了何时使用抽象类型以及何时最好使用接口的问题，并探讨了将接口用作动态加载类型的替身。

接下来，你将有机会了解异常和属性，并更深入地研究反射。