# 第 8 章 继承

`C++/CLI` 类的继承模型与 `C++` 中的不同。不支持（托管类类型的）多重继承。相反，`C++/CLI` 引用类型只能从一个基类继承，但可以实现多个接口。这是 `CLI` 中唯一支持的继承模型，因此 `C#` 和 `VB .NET` 等语言支持与 `C++/CLI` 相同的模型。该模型的其他特性包括能够指定与基类虚函数同名的函数是打算覆盖该函数，还是一个同名的新函数。

此继承模型背后的理念基于几个想法。一个想法是，当不同基类中的方法名称冲突时，类类型的多重继承会导致大量歧义调用。在具有虚基类的大型继承层次结构中，消除方法调用歧义的规则相当复杂且不易理解。另一个问题是处理同一基类在继承链中出现多次的情况。在这种情况下，基类可以是虚基类，这意味着最派生对象中应该只存在一个基类实例；或者是非虚基类，在这种情况下，基对象的独立实例会为继承树中的每次出现而存在。初始化也是一个棘手的问题——虚基类必须由最派生对象初始化（以避免层次结构中哪个类应该执行此操作的歧义）。这非常复杂，作为一种语言特性，大多数人发现很难学会所有规则。

多重继承有其优点。`iostreams` 库被设计为菱形继承层次结构，其根节点是一个虚基类 `ios`，我可以看到这种设计是有道理的。`istream` 和 `ostream` 类都继承自 `ios`，而 `iostream` 同时继承自 `istream` 和 `ostream`。虚基类 `ios` 为输入流（`istream`）和输出流（`ostream`）提供了一些通用功能，例如状态标志，而 `iostream` 将输入和输出流组合成一个可以处理两者的流。这是一个多重继承运行良好的例子。然而，有些人也看到了一些非常复杂的继承层次结构，需要用细齿梳子才能解开。也许这些问题的责任应该归咎于创建这些层次结构的库设计者，而不是语言设计者。

我将在下一章（涵盖接口）中回到这个讨论。由于 `CLI` 继承模型确实允许接口的多重继承，因此它相当具有表现力，并且大多数人认为它足够灵活，可以处理真正的、完全的多重继承所支持的大多数问题。当然，毫无疑问会有一些多重继承的粉丝指出一些设计模式，这些模式似乎绝对需要 `C++` 的多重继承。从技术上讲，如果你的设计需要，你仍然可以在 `C++/CLI` 程序中创建和使用基于多重继承的本机 `C++` 类层次结构（只要你没有使用安全模式）。只是它不能是托管类型。

`C++/CLI` 中的继承与经典 `C++` 的另一个区别是没有私有或受保护的继承。继承始终是公开的，但 `public` 关键字是可选的。私有继承在经典 `C++` 中有时用于继承实现：它旨在建模“拥有”关系，这也可以通过将类型作为字段包含来建模。

有时有人说值类型不能参与继承。这并不完全正确；值类型可以实现接口，但不能从其他值类或引用类型继承。值类型确实继承自 `System::ValueType`，尽管它们必须被装箱才能实现这种继承关系。未装箱的值类型没有用于参与多态的虚函数表。

## 继承层次结构中的名称冲突

`C++/CLI` 提供了一些额外的方式，用于控制派生类中的函数是覆盖基类函数，还是仅仅提供一个隐藏基类函数的新函数。问题是，为什么要这样做？答案与更新基类到新版本时出现的实际问题有关。库供应商经常向其基类添加新函数（包括虚函数）以支持新特性。这些库的使用者通常拥有自己的类，这些类使用了库的基类。库使用者的派生类与库供应商的基类之间可能会产生方法名冲突。

为了更具体地说明，假设我们正在创建一个冒险游戏，玩家需要对抗众多怪物。我们的游戏是可扩展的，因此我们发布了游戏库，开发者可以通过继承我们库中的 `Monster` 类型来创建自己的怪物类型。游戏中除了怪物之外还有其他对象，例如武器、盔甲等（都由 `Item` 类表示）以及游戏地图上的瓦片。因此，我们的层次结构如清单 8-1 所示。

**清单 8-1.** *怪物层次结构*
```cpp
// game_library.cpp

public ref class GameObject
{
};

public ref class Monster : GameObject
{
};

public ref class MapTile : GameObject
{
};

public ref class Item : GameObject
{
};
```

为了探讨版本控制问题，假设该游戏库的一个客户端有一个 `Scroll` 类（见清单 8-2），代表写在卷轴上的魔法咒语。该类支持一个调用咒语的 `Read` 方法：

**清单 8-2.** *魔法咒语类*
```cpp
// client_game.cpp
#using "game_library.dll"

ref class Scroll : Item
{
public:
    void Read() { /* 读取卷轴并调用咒语 */ }
};
```

假设我们正在发布库的新版本，并添加了从文件读取和写入 `GameObject` 实例的功能。因此，我们添加了 `Read` 和 `Write` 方法，如清单 8-3 所示。

**清单 8-3.** *游戏对象的新功能*
```cpp
public ref class GameObject
{
public:
    void Initialize();
    virtual void Read() { /* 从文件读取数据 */ }
    virtual void Write() { /* 将数据写入文件 */ }
};
```

这些方法是虚函数，以便派生类在需要时可以读取和写入自己的信息。

问题是，当用户升级到新版本时会发生什么？在 `C++` 中，可能发生的情况是，用于读取卷轴的虚 `Read` 方法会静默地覆盖用于从文件读取的 `Read` 方法。然后，在运行时，当我们尝试读取数据时（如清单 8-4 所示），`Scroll` 类中的 `Read` 函数会被调用，游戏角色会施放一个咒语——这完全不是预期的行为！

**清单 8-4.** *意外调用方法的读取操作*
```cpp
void GameObject::Initialize()
{
    if (reading_from_file)
    {
        Read(); // 哎呀！调用了 Scroll 方法。
    }
    // ...
}
```

理想情况下，编译器应该捕获任何冲突，并允许新库的使用者适当地处理这些冲突。如果发生名称冲突，用户可以重命名派生类函数，或采取其他措施来消除冲突。在某些情况下，当供应商的基类实现了你原本在派生类中实现的功能时，你可能会决定删除自己版本的这个功能。无论如何，你都需要有意识地决定该怎么做。

这个问题最初由 `CLI` 的设计者解决。`C++/CLI` 遵循相同的模式。`CLI` 的设计者决定通过使覆盖在所有情况下都显式化来消除意外覆盖。你必须使用 `override` 关键字或 `new` 关键字来指定派生类的函数是旨在替换基类函数还是隐藏它。否则，你会收到编译器错误。这种设计意味着，当你将基类升级到新版本时，在问题发生之前，你就能在编译时知道应用程序的派生类是否存在冲突。

## 在虚函数上使用 `new` 关键字

如果我们想指定派生类函数是一个新函数，而不是要重写基类函数，我们就在函数签名后附加 `new`，如清单 8-5 所示。

**清单 8-5.** *使用 `new` 来重写重写*
```cpp
// new_method.cpp
using namespace System;

// 游戏库的类
ref class GameObject
{
public:
    void Initialize(bool fromFile)
    {
        if (fromFile)
        {
            Read();
        }
        else
        {
            // 其他代码
        }
    }

    virtual void Read()
    {
        Console::WriteLine("GameObject::Read");
    }
};

ref class Item : GameObject
{
    // ...
};

// 用户的类
ref class Scroll : Item
{
public:
    virtual void Read() new
    {
        // 在游戏环境中读取卷轴。
        Console::WriteLine("Scroll::Read");
    }
};

int main()
{
    Scroll^ scroll = gcnew Scroll();
    Item^ item = scroll;
    item->Initialize(true);
    scroll->Read();
}
```

清单 8-5 的输出如下：
```
GameObject::Read
Scroll::Read
```

你可能会好奇 `new` 关键字在这里被用于不同的上下文。这难道不是问题吗？这不是问题，因为编译器对 `new` 关键字的使用上下文很敏感。

## 在虚方法上使用 `override` 关键字

上下文关键字 `override` 用于表示有意重写一个虚函数。由于在重写虚函数时必须使用 `new` 和 `override`，因此你总是被迫有意识地决定你新创建的函数是打算重写虚函数，还是完全作为一个新函数。

有些方法经常被重写。`Object` 上的 `ToString` 方法通常被重写以提供特定类型的输出。在第 7 章（清单 7-8）中，你看到了一个重写 `ToString` 方法的类：
```cpp
class ElementType
{
public:
    virtual String^ ToString() override
    {
        return String::Format(
```

# 元素符号、原子序数与原子量

"Element {0} Symbol {1} Atomic Number {2} Atomic Weight {3}", Name, Symbol, AtomicNumber, AtomicWeight);

}

// ...

};

其他方法则较少被重写，例如 `Object` 上的 `Equals` 方法。

继续角色扮演游戏的例子，假设我们需要修改 `Read` 方法，因为我们将法术信息存储在文件中，所以需要在 `Read` 方法中进行一些额外的解析。我们使用 `override` 来为 `Scroll` 类实现与 `GameObject` 类不同的 `Read` 虚函数，如清单 8-6 所示。

**清单 8-6.** 使用 `override` 实现虚函数

```cpp
// override.cpp

using namespace System;

// 游戏库的类
ref class GameObject
{
public:
    void Initialize(bool fromFile)
    {
        if (fromFile)
        {
            Read();
        }
        else
        {
            // 其他代码
        }
    }

    virtual void Read()
    {
        // 为 GameObject 从文件进行常规读取
        Console::WriteLine("GameObject::Read");
    }
};
```

**217**

```cpp
ref class Item : GameObject
{
    // ...
};

// 用户的类
ref class Scroll : Item
{
public:
    virtual void Read() override
    {
        // 针对 scroll 类从文件进行特殊读取
        Console::WriteLine("Scroll::Read");
    }
};

int main()
{
    Scroll^ scroll = gcnew Scroll();
    Item^ item = scroll;
    item->Initialize(true);
    scroll->Read();
}
```

以下是清单 8-6 的输出：

```
Scroll::Read
Scroll::Read
```

如果你两者都需要呢？是否可能在同一个类中拥有两个相同的方法，一个用于重写，另一个是新的？你不能声明两个具有相同参数列表的 `Read` 方法，但你可以通过使用清单 8-7 所示的语法显式指定要重写的函数，来实现重写对 `GameObject` 的 `Read` 方法的任何虚调用的效果。

**清单 8-7.** 显式指定要重写的函数

```cpp
// explicit_override.cpp

using namespace System;

// 游戏库的类
ref class GameObject
{
public:
    void Initialize(bool fromFile)
    {
        if (fromFile)
        {
            Read();
        }
        else
        {
            // 其他代码
        }
    }

    virtual void Read()
    {
        Console::WriteLine("GameObject::Read");
    }
};
```

**218**

```cpp
ref class Item : GameObject
{
    // ...
};

// 用户的类
ref class Scroll : Item
{
public:
    virtual void GameObjectRead() = GameObject::Read
    {
        // 读取文件并进行额外解析。
        Console::WriteLine("Scroll::GameObjectRead");
    }

    virtual void Read() new
    {
        // 读取卷轴。
        Console::WriteLine("Scroll::Read");
    }
};

int main()
{
    Scroll^ scroll = gcnew Scroll();
    Item^ item = scroll;
    item->Initialize(true);
    scroll->Read();
}
```

清单 8-7 的输出如下所示：

**219**

```
Scroll::GameObjectRead
Scroll::Read
```

通过指定你要重写的函数，你可以为重写使用不同的名称，从而为你的 `Scroll` 类的功能保留 `Read` 名称。

## 抽象类

在经典 C++ 中，抽象类是包含一个或多个纯虚方法的任何类。

C++/CLI 具有相同的概念，但不是隐式的，而是使用 `abstract` 关键字显式声明这样的类。

与经典 C++ 一样，C++/CLI 中的抽象类不能被实例化；它们通常用作基类。单个方法可以通过两种方式声明为抽象——旧的方式是使用纯说明符（即函数原型后附加那个奇怪的 `= 0`），或者使用函数上的上下文关键字 `abstract`；也就是说，

```
virtual void f() = 0;
```

等同于

```
virtual void f() abstract;
```

如果你使用上述任一语法将类中的任何函数声明为抽象，这会使该类成为抽象类，但并不要求该类被声明为抽象类。然而，即使没有任何抽象方法，你也可以将类或结构体声明为抽象。

抽象类的派生类本身可以是抽象的，但层次结构中的第一个非抽象类必须为所有从抽象基类继承的抽象方法提供实现或继承实现（并且，正如你将在下一章中看到的，也包括来自接口的任何抽象方法）。清单 8-8 展示了一个示例。

**清单 8-8.** 声明抽象类

```cpp
// abstract_classes.cpp

// 注意 abstract 关键字跟在类名之后。
ref class GameObject abstract
{
    int ID;

public:
    // 一个没有提供实现的抽象方法
    virtual void ReadFromFile() abstract;

    // 一个带有实现的非抽象虚方法
    virtual void UpdateID(int id)
    {
        ID = id;
    }
};
```

**220**

```cpp
ref class Monster : GameObject
{
public:
    // 重写基类的抽象函数
    virtual void ReadFromFile() override
    {
        // 读取该类型数据的代码
    }
};
```

正如你在清单 8-8 中看到的，`abstract` 修饰符出现在类名之后。如果这看起来奇怪，只需意识到它允许 `abstract` 成为一个上下文关键字而不是普通关键字，从而防止如果你的代码中有一个名为 `abstract` 的标识符时出现问题。

可以使用抽象类类型创建句柄，并且它们可用于引用非抽象派生类的实例。这允许你定义以抽象基类作为句柄类型的方法，这些方法将适用于任何派生类的实例。

值类型可以被声明为抽象。由于值类型也是 *密封的*（如下一节所述），这样的类将是抽象且密封的。无法创建此类类型的实例，尽管你可以调用其静态方法，但你必须提供这些方法的实现。

抽象类与接口之间存在诸多差异。抽象类可以继承自非抽象类。在抽象类中，不仅可以声明实例函数（包括属性）和实例字段，还可以对其进行定义。而这些在接口类中都是不可能的。在设计库（尤其是你打算通过新版本进行更新的库）时，这一差异对选择使用抽象类还是接口有着重大影响。抽象类在后续版本中更容易修改。如果你向接口添加一个方法，那么所有实现该接口的类都必须实现这个新方法。

如果你向抽象类添加一个方法，你可以在该类中提供实现。你只需向抽象类添加一个非抽象方法即可。

## 密封类

`sealed` 修饰符可应用于方法、类或结构体。标记为 `sealed` 的方法不能被派生类重写。标记为 `sealed` 的类和结构体不能被继承。密封类的语法如清单 8-9 所示。

**221**

**清单 8-9.** 密封类语法

```cpp
// sealed.cpp

ref class C sealed
{
};

ref class B : C // 错误：无法从密封类继承。
{
};
```

值类隐式是密封的；在类声明中使用 `sealed` 并非错误，尽管它不是必需的。

与 `abstract` 类似，`sealed` 修饰符也可以用于单个函数。密封类型表示类中的所有函数都是密封的，但当用于单个函数时，`sealed` 表示只有该函数不能被重写。

派生类可以在密封基类函数上使用 `new`；然而，它们不能使用 `override`。如果你在密封基类函数上使用 `new`，你是在创建一个完全无关的方法。

`abstract` 或 `sealed` 修饰符适用于重载函数的各个重载版本。

因此，一系列函数重载中的某一个可以被密封，但这并不妨碍其他重载在派生类中被重写。

## 抽象与密封

你可以同时使用 `abstract` 和 `sealed`。应用于类型时，这会使该类型更像一个命名空间或“静态类”。你无法创建此类类型的任何实例，但可以在该类型上定义静态字段和方法，如清单 8-10 所示。

**清单 8-10.** 一个抽象密封类

```cpp
// abstract_sealed.cpp

using namespace System;

ref class A abstract sealed
{
    static int i = 1;
    static int j = 2;

public:
    static A() { Console::WriteLine("A::A()"); }
    static void f() { Console::WriteLine("A::f " + i); }
    static void g() { Console::WriteLine("A::g " + j); }
};
```

**222**

```cpp
int main()
{
    A::f();
    A::g();
}
```

清单 8-10 的输出如下：

```
A::A()
A::f 1
A::g 2
```

修饰符 `abstract` 和 `sealed` 的顺序可以互换。

## 虚属性

属性参与类似继承的机制，但值得讨论一些细节。

属性的 `getter` 和 `setter` 方法可以是虚方法。`virtual` 关键字可以应用于属性本身，从而同时应用于 `get` 和 `set` 方法，或者应用于单独的 `get` 和 `set` 方法。

重写基类虚属性的属性不能写成简单属性，因为那样就无法使其与基类属性有任何不同。

你可以使用一个完全指定的属性成功重写基类的简单属性，如清单 8-11 所示。`get` 和 `set` 方法必须完全指定，并且 `override` 修饰符必须分别应用于它们。

### 清单 8-11. 重写一个简单属性

```cpp
// virtual_properties.cpp

using namespace System;

ref class Base
{
public:
    virtual property int Prop;
};

ref class Derived : Base
{
    int prop;
public:
    // 223
    virtual property int Prop
    {
        int get() override { return prop; }
        void set(int value) override { prop = value; }
    }
};
```

`virtual` 关键字也可以应用于单个的 `get` 和 `set` 方法，而不是应用于整个属性，如清单 8-12 所示。如果你只想重写其中一个访问器，或者需要将一个访问器设为非虚拟而另一个设为虚拟，这会很有用。

### 清单 8-12. 使用虚拟访问器

```cpp
// virtual_properties2.cpp

using namespace System;
using namespace System::Collections::Generic;

value class Isotope
{
public:
    property unsigned int IsotopeNumber;
    property unsigned int AtomicNumber;
    property double Mass;
};

ref class Element
{
    double atomicWeight;
public:
    property unsigned int AtomicNumber;
    property String^ Name;
    property String^ Symbol;
    property double AtomicWeight
    {
        virtual double get() { return atomicWeight; }
        void set(double a) { atomicWeight = a; }
    }

    Element(String^ name, String^ symbol,
            double a, double n)
    // 224
    {
        AtomicNumber = n;
        AtomicWeight = a;
        Name = name;
        Symbol = symbol;
    }
};

ref class HydrogenWithIsotopes : Element
{
    double atomicWeight;
public:
    property List<Isotope>^ Isotopes;
    property List<double>^ IsotopeAbundance;
    property double AtomicWeight
    {
        virtual double get() override
        {
            // 检查原子量是否已经计算过。
            if (atomicWeight == 0.0)
            {
                double total = 0.0;
                if (Isotopes->Count == 0)
                    return 0.0;
                for (int i = 0; i < Isotopes->Count; i++)
                {
                    total += Isotopes[i].Mass * IsotopeAbundance[i];
                }
                atomicWeight = total /* / Isotopes->Count */ ;
            }
            return atomicWeight;
        }
    }

public:
    // 225
    HydrogenWithIsotopes() : Element("Hydrogen", "H", 0.0, 1)
    {
        Isotopes = gcnew List<Isotope>();
        IsotopeAbundance = gcnew List<double>();

        Isotope isotope1; // 氢 1
        isotope1.IsotopeNumber = 1;
        isotope1.AtomicNumber = 1;
        isotope1.Mass = 1.0078250320710; // 数据来自 about.com
        Isotopes->Add(isotope1);
        IsotopeAbundance->Add(.99985);

        Isotope isotope2; // 氢 2 : 氘
        isotope2.IsotopeNumber = 2;
        isotope2.AtomicNumber = 1;
        isotope2.Mass = 2.01410177784;
        Isotopes->Add(isotope2);
        IsotopeAbundance->Add(.000115);

        Isotope isotope3; // 氢 3 : 氚
        isotope3.IsotopeNumber = 3;
        isotope3.AtomicNumber = 1;
        isotope3.Mass = 3.016049277725 ;
        Isotopes->Add(isotope3);
        IsotopeAbundance->Add(0); // 含量极小
    }
};

int main()
{
    Element e("Hydrogen", "H", 1.00794, 1);
    Console::WriteLine("AtomicWeight is listed as {0}", e.AtomicWeight);
    HydrogenWithIsotopes h;
    Console::WriteLine("AtomicWeight is computed as {0}", h.AtomicWeight);
}
```

以下是清单 8-12 的输出：

```
AtomicWeight is listed as 1.00794
AtomicWeight is computed as 1.00790548002064
```

## 特殊成员函数与继承

特殊成员函数，如构造函数、析构函数和终结器，不会被继承。

在本节中，你将看到这在继承层次结构中的影响。

### 构造函数

与经典 C++ 一样，构造函数不会被继承。每个派生类必须定义合适的构造函数。对于引用类，可以通过使用初始化列表，以常规方式从派生类构造函数中调用基类构造函数，如清单 8-13 所示。

### 清单 8-13. 调用基类构造函数

```cpp
// constructor_inheritance.cpp

using namespace System;

ref class MyBase
{
    int data;
public:
    MyBase() { Console::WriteLine("MyBase::MyBase()"); }
    MyBase(int data_in) : data(data_in)
    { Console::WriteLine("MyBase::MyBase(int)"); }
};

ref class Derived : MyBase
{
public:
    // 调用基类构造函数。
    Derived(int data) : MyBase(data)
    { Console::WriteLine("Derived::Derived(int)"); }
};

int main()
{
    // Derived d; // 非法：未继承无参构造函数
    MyBase b;
    Derived d(100);
}
```

清单 8-13 的输出如下所示：

```
MyBase::MyBase()
MyBase::MyBase(int)
Derived::Derived(int)
```

尽管代码看起来与你在经典 C++ 中对本机类所做的非常相似，但有一个重要的区别。初始化代码的调用顺序与经典 C++ 不同。清单 8-14 演示了这一点。在这个例子中，有一个经典 C++ 原生类型中的继承层次结构，以及引用类型中的相同层次结构。在这两种情况下，字段都由派生类构造函数初始化。代码在各方面都是并行的，但行为却不同。

### 清单 8-14. 初始化顺序

```cpp
// constructor_order.cpp

using namespace System;

class NativeClass
{
public:
    NativeClass()
    {
        Console::WriteLine("NativeClass: Field constructor.");
    }
};

ref class ManagedClass
{
public:
    ManagedClass()
    {
        Console::WriteLine("ManagedClass: Field constructor.");
    }
};

class NativeBase
{
public:
    NativeBase()
    {
        Console::WriteLine("NativeBase: Base class constructor.");
    }
};

class NativeDerived : NativeBase
{
    NativeClass field;
public:
    NativeDerived() : field()
    {
    }
};
```

## 构造函数中的虚函数

在经典 C++ 中，虚函数在构造函数中的行为与在其他地方不同。

这是因为在派生类的构造函数尚未被调用时调用其虚函数被视为不可取。相反，会调用已构造的最派生函数，这通常是正在执行构造函数的类中的虚函数版本，但如果该函数在继承树的该层级未实现，则可能是更靠近树根的函数。在 C++/CLI 中，虚函数的行为与往常一样：会调用最派生方法。既然如此，你能预测清单 8-15 的输出吗？

**清单 8-15.** *在构造函数中使用虚函数*

```cpp
// native_managed_virtual.cpp

class NativeBase
{
public:
    NativeBase()
    {
        f_virt();
    }
    virtual void f_virt()
    {
        System::Console::WriteLine("NativeBase::f_virt");
    }
};

class NativeDerived : public NativeBase
{
public:
    NativeDerived()
    {
        f_virt();
    }
    virtual void f_virt()
    {
        System::Console::WriteLine("NativeDerived::f_virt");
    }
};

ref class ManagedBase
{
public:
    ManagedBase()
    {
        f_virt();
    }
    virtual void f_virt()
    {
        System::Console::WriteLine("ManagedBase::f_virt");
    }
};

ref class ManagedDerived : ManagedBase
{
public:
    ManagedDerived()
    {
        f_virt();
    }
    virtual void f_virt() override
    {
        System::Console::WriteLine("ManagedDerived::f_virt");
    }
};

int main()
{
    NativeDerived nd;
    ManagedDerived rd;
}
```

清单 8-15 的输出如下：

```
NativeBase::f_virt
NativeDerived::f_virt
ManagedDerived::f_virt
ManagedDerived::f_virt
```

感到惊讶吗？对于 CLI 类型，虚函数分派始终是深度的，这意味着始终会调用最派生类的重写。在经典 C++中，它在构造函数中是浅度的，但在其他任何地方都是深度的。事实上，这也解释了构造函数初始化顺序的差异。由于最派生类的虚函数会被调用，函数可能会在尚未完全构造的对象上执行。让字段先初始化至少意味着当派生类的虚函数被调用时，字段将是有效的对象，尽管你仍然需要小心在构造函数中调用虚函数，并且在实现由基类构造函数调用的虚函数时，要记住对象处于部分构造状态。

要覆盖此行为，请指定完全限定作用域的基类函数，如下所示：

```cpp
ManagedBase()
{
    ManagedBase::f_virt();
}
```

## 析构函数与继承

在继承层次结构中，托管类型的析构函数行为存在差异。

你可能还记得，对于原生类层次结构，通常建议将析构函数声明为虚函数。在经典 C++中，使用虚析构函数意味着继承层次结构中的所有析构函数都会被调用。使用非虚析构函数则会阻止这种情况发生。在 C++/CLI 中，无论析构函数是否声明为虚函数，它们都会沿着继承层次结构向上调用。这一行为变化反映了该语言的一个总体趋势，即通过将几乎普遍推荐的做法变为强制性要求，来简化开发工作。清单 8-16 演示了这一行为。

**清单 8-16.** *调用析构函数*

```cpp
// destructors_and_inheritance.cpp

using namespace System;

ref class Base
{
public:
    Base() {}
    ~Base() { Console::WriteLine("~Base"); }
};

ref class Derived : Base
{
public:
    Derived() { }
    ~Derived() { Console::WriteLine("~Derived"); }
};

// 析构函数将在 main 函数结束时被调用。
int main()
{
    Derived d;
}
```

清单 8-16 的输出为：

```
~Derived
~Base
```

因为基类析构函数被隐式调用了。最派生类的析构函数总是最先执行，这与 C++中的行为一致。

## 终结器与继承

终结器不能被继承，也不能是虚函数。与析构函数类似，当派生类的终结器被调用时，基类的终结器也会被调用，如清单 8-17 所示。

**清单 8-17.** *调用终结器*

```cpp
// finalizers_and_inheritance.cpp

using namespace System;

ref class Base
{
public:
    Base() { }
    ~Base() { Console::WriteLine("~Base"); this->!Base(); }
    !Base() { Console::WriteLine("!Base"); }
};

ref class Derived : Base
{
public:
    Derived() { }
    ~Derived() { Console::WriteLine("~Derived"); this->!Derived(); }
    !Derived() { Console::WriteLine("!Derived"); }
};

void F()
{
    // 使用栈语义创建对象。
    Derived d;
}

void G()
{
    // 使用 GC 堆创建对象。
    Derived^ dh = gcnew Derived();
    // 如果你想为此对象调用析构函数，
    // 请在此处显式调用它，或者删除该句柄。
}

int main()
{
    // 由于析构函数被调用，因此当 F 离开作用域时，
    // 终结器也会被调用。
    F();
    G();
    Console::WriteLine("在 G()之后进行回收");
    // 强制回收 dh：仅调用终结器，不调用
    // 析构函数。
    GC::Collect();
}
```

以下是清单 8-17 的输出：

```
~Derived
!Derived
~Base
!Base
在 G()之后进行回收
!Derived
!Base
```

清单 8-17 的输出显示，派生类的终结器首先被调用，然后是任何基类的终结器。如果有多个基类，则终结器会按照从最派生类到根基类的顺序被调用。

## 继承层次结构中的类型转换

如你所知，在经典 C++中，沿转换层次结构向上转换不需要显式转换。在 C++/CLI 中也是如此。例如：

```cpp
Derived^ d = gcnew Derived();
Base^ b = d;
```

沿继承层次结构向下转换则需要使用 `safe_cast` 或 `dynamic_cast`。

```cpp
Base^ b = gcnew Derived();
Derived^ d = safe_cast<Derived^>(b);
d = dynamic_cast<Derived^>(b);
```

两者都能工作，但在转换失败时行为有所不同。`dynamic_cast` 在转换失败时会返回 `nullptr`，因此需要在转换语句后检查空句柄。

而 `safe_cast` 则会抛出 `InvalidCastException` 异常。清单 8-18 展示了正确的用法：

**清单 8-18.** *正确检查转换*

```cpp
Derived^ d;

// 使用 safe_cast
try
{
    d = safe_cast<Derived^>(b);
}
catch (InvalidCastException^ e)
{
    // 处理错误
}

// 使用 dynamic_cast
d = dynamic_cast<Derived^>(b);
if (d == nullptr)
{
    // 处理错误
}
```

`safe_cast` 表明 .NET 平台的错误处理机制是异常处理。

如果你使用 .NET Framework，就需要使用异常处理。第 10 章将对此进行详细说明。

## 总结

在本章中，你学习了托管类型层次结构中继承的几个方面。你了解了虚函数中 `new` 和 `override` 的使用，方法和类型的 `abstract` 和 `sealed` 修饰符的使用，以及虚属性和事件的细节。

你还了解了类的一些特殊成员：构造函数、析构函数和终结器，并研究了它们在继承层次结构中的行为。你还学习了类层次结构中的类型转换。

在下一章中，你将探索接口。