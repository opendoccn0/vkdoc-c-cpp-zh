# 第 2 章 C++/CLI 语言特性快速浏览

本章的目标是通过在扩展示例的上下文中简要介绍大多数新的语言特性，让你对 C++/CLI 有一个总体了解，详细内容留待后续章节。到本章结束时，你将清楚了解最重要变更的范围，并能够开始编写一些代码。

## 基本类型

CLI 包含一个名为通用类型系统（CTS）的新类型系统的定义。.NET 语言的任务是将其自身的类型系统映射到 CTS。表 2-1 显示了 C++/CLI 的映射关系。

**表 2-1. 基本类型与通用类型系统**

| CLI 类型 | C++/CLI 关键字 | 声明 | 描述 |
| :--- | :--- | :--- | :--- |
| `Boolean` | `bool` | `bool isValid = true;` | `true` 或 `false` |
| `Byte` | `unsigned char` | `unsigned char c = 'a';` | 8 位无符号整数 |
| `Char` | `wchar_t` | `wchar_t wc = 'a'` 或 `L'a'` | Unicode 字符 |
| `Double` | `double` | `double d = 1.0E-13;` | 8 字节双精度浮点数 |
| `Int16` | `short` | `short s = 123;` | 16 位有符号整数 |
| `Int32` | `long, int` | `int i = -1000000;` | 32 位有符号整数 |
| `Int64` | `__int64, long long` | `__int64 i64 = 2000;` | 64 位有符号整数 |
| `SByte` | `char` | `char c = 'a';` | 有符号 8 位整数 |
| `Single` | `float` | `float f = 1.04f;` | 4 字节单精度浮点数 |

**表 2-1. 基本类型与通用类型系统（续）**

| CLI 类型 | C++/CLI 关键字 | 声明 | 描述 |
| :--- | :--- | :--- | :--- |
| `UInt16` | `unsigned short` | `unsigned short s = 15;` | 无符号 16 位整数 |
| `UInt32` | `unsigned long, unsigned int` | `unsigned int i = 500000;` | 无符号 32 位整数 |
| `UInt64` | `unsigned __int64, unsigned long long` | `unsigned __int64 i64 = 400;` | 无符号 64 位整数 |
| `Void` | `void` | `n/a` | 无类型数据或无数据 |

在本书中，术语*托管类型*指的是表 2-1 中提到的任何 `CLI` 类型，或下一节中提到的任何聚合类型（`ref class`、`value class` 等）。

## 聚合类型

C++ 中的聚合类型包括结构体、联合体、类等。C++/CLI 提供了托管聚合类型。CTS 支持几种聚合类型：

• `ref class` 和 `ref struct`，表示对象的引用类型
• `value class` 和 `value struct`，通常表示值的小型对象
• `enum class`
• `interface class`，仅包含接口，没有实现，由类和其他接口继承
• 托管数组
• 参数化类型，即包含至少一个未指定类型的类型，当使用该参数化类型时，该未指定类型可由实际类型替换。

让我们通过编写一些代码来共同探索这些概念，建立一个简单的原子和放射性衰变模型。首先，考虑一个原子。开始时，我们想要模拟它的位置以及它是什么类型的原子。在这个初始模型中，我们将原子视为曾经被认为的台球那样，在量子革命改变这一切之前。因此，我们暂时认为原子在三维空间中有一个确定的位置。在经典 C++ 中，我们可能会创建一个类似下面清单中的类，选择反映*原子序数*——即质子数，它决定了元素类型；以及*同位素数*——即质子数加中子数，它决定了该元素的同位素。同位素数在实际应用（以及地缘政治方面）可能造成非常无害或极其爆炸性的差异。例如，你可能听说过碳定年法，通过测量放射性碳-14 的含量来确定木材或其他有机材料的年龄。碳的同位素数可以是 12、13 或 14。最常见的碳同位素是碳-12，而碳-14 是一种放射性同位素。你可能也听说过很多关于铀同位素的争议。铀-238（仅具有轻微放射性）和铀-235（核弹的主要成分）之间存在巨大的地缘政治差异。

在本章中，我们将共同创建一个模拟放射性衰变的程序，特别参考碳定年法中使用的碳-14 衰变。我们将从一个相当粗糙的例子开始，但到本章结束时，我们将使用 C++/CLI 结构使其变得更好。放射性衰变是原子通过原子核的某种改变而转变为另一种原子的过程。这些改变导致原子转变为不同的元素。例如，碳-14 通过发射一个电子并转变为氮-14 来进行放射性衰变。这种类型的放射性衰变被称为 β-（*贝塔负*或简称*贝塔*）衰变，并且总是导致原子核中的一个中子转变为质子，从而使原子序数增加 1。其他衰变形式包括 β+（*贝塔正*或*正电子*）衰变，其中发射一个正电子，或 α 衰变，其中从原子核中射出 α 粒子（两个质子和两个中子）。图 2-1 展示了碳-14 的贝塔衰变。

**图 2-1. 贝塔衰变。碳-14 通过发射一个电子衰变为氮-14。中子以黑色显示；质子以灰色显示。**

清单 2-1 展示了我们模拟原子的原生 C++ 类。

**清单 2-1. 在原生 C++ 中模拟原子**

```cpp
// atom.cpp

class Atom
{
private:
    double pos[3];
    unsigned int atomicNumber;
    unsigned int isotopeNumber;

public:
    Atom() : atomicNumber(1), isotopeNumber(1)
    {
        // 假设我们最常使用氢原子，
        // 因此有一个默认构造函数，假定你正在
        // 创建一个氢原子。
        pos[0] = 0; pos[1] = 0; pos[2] = 0;
    }

    Atom(double x, double y, double z, unsigned int a, unsigned int n)
        : atomicNumber(a), isotopeNumber(n)
    {
        pos[0] = x; pos[1] = y; pos[2] = z;
    }

    unsigned int GetAtomicNumber() { return atomicNumber; }
    void SetAtomicNumber(unsigned int a) { atomicNumber = a; }
    unsigned int GetIsotopeNumber() { return isotopeNumber; }
    void SetIsotopeNumber(unsigned int n) { isotopeNumber = n; }
    double GetPosition(int index) { return pos[index]; }
    void SetPosition(int index, double value) { pos[index] = value; }
};
```

你可以使用以下命令行在 C++/CLI 中编译这个未修改的类：`cl /clr atom.cpp`

这将是一个有效的 C++/CLI 程序。这是因为 C++/CLI 是 C++ 的超集，因此任何 C++ 类或程序都是 C++/CLI 类或程序。在 C++/CLI 中，清单 2-1 中的类型（或任何可以用经典 C++ 编写的类型）都是本机类型。

## 引用类

回想一下，托管类型使用 `ref class`（或 `value class` 等），而本机类在声明中仅使用 `class`。引用类通常被非正式地称为 *ref 类* 或 *ref 类型*。如果我们只是将 `class Atom` 改为 `ref class Atom`，看看这是否能使其成为有效的引用类型，会发生什么？（`/LD` 选项告诉链接器生成 DLL 而不是可执行文件。）

```cmd
C:\ >cl /clr /LD atom1.cpp
atom1.cpp(4) : error C4368: 无法将 'pos' 定义为托管类型 'Atom' 的成员：不支持混合类型
```

嗯，这行不通。看起来有些东西我们不能在托管类型中使用。编译器告诉我们，我们试图在引用类型中使用本机类型，这是不允许的。（在第 12 章中，你将看到如何使用互操作功能来实现一些混合。）

我提到过有一种叫做托管数组的东西。使用它来代替本机数组应该能解决这个问题，如清单 2-2 所示。

**清单 2-2. 使用托管数组**

```cpp
// atom_managed.cpp

ref class Atom
{
private:
    array<double>^ pos; // 声明托管数组。
    unsigned int atomicNumber;
    unsigned int isotopeNumber;

public:
    Atom()
    {
        // 我们需要为位置值分配空间。
        pos = gcnew array<double>(3);
        pos[0] = 0; pos[1] = 0; pos[2] = 0;
        atomicNumber = 1;
        isotopeNumber = 1;
    }

    Atom(double x, double y, double z, unsigned int atNo, unsigned int n)
        : atomicNumber(atNo), isotopeNumber(n)
    {
        // 创建托管数组。
        pos = gcnew array<double>(3);
    }
};
```

pos[0] = x; pos[1] = y; pos[2] = z;

}

// 类声明的其余部分保持不变。

};

因此，我们有了一个包含托管数组的`ref class Atom`，其余代码仍然有效。在托管类型系统中，数组类型是一种继承自`Object`的类型，就像CTS中的所有类型一样。请注意用于声明数组的语法。我们使用类似模板参数的尖括号来指定数组的类型。不要被误导——它并不是真正的模板类型。

注意，我们还使用了句柄符号，表明`pos`是一个类型的句柄。此外，我们使用`gcnew`来创建数组，在构造函数参数中指定类型和元素数量，而不是在声明中使用方括号。托管数组是一种引用类型，因此数组及其值都分配在托管堆上。

那么，究竟可以在托管类型中嵌入哪些字段呢？你可以嵌入CTS中的类型，包括原始类型，因为它们都在CLI中有对应项：`double`对应`System::Double`，依此类推。你不能使用本机数组或本机子对象。但是，有一种方法可以在托管类中引用本机类，你将在第12章中看到。

## 值类

你可能想知道，是否像上一章中的`Hello`类型一样，你也可以将`Atom`创建为值类型。如果你只是将`ref`改为`value`并重新编译，你会收到一条错误消息，指出“值类型不能定义特殊成员函数”——这是因为默认构造函数的定义被视为特殊成员函数。多亏了编译器，值类型的行为总是像它们有一个内置的默认构造函数，该构造函数将数据成员初始化为其默认值（例如，零、`false`等）。实际上，并没有发出构造函数，但字段由CLR初始化为其默认值。这使得值类型的数组能够非常高效地创建，但当然也将其用途限制在零值有意义的情况下。

假设你试图满足编译器要求并移除默认构造函数。现在，你制造了一个问题。如果你使用内置的默认构造函数创建一个原子，你会得到原子序数为零的原子，这根本就不是一个原子。值类型数组不会调用构造函数；相反，它们会利用运行时对值类型字段的零初始化。因此，如果你想创建原子数组，就必须在构造后对它们进行初始化。你当然可以在类中添加一个`Initialize`函数来完成这项工作，但如果后来有其他程序员在初始化之前尝试使用这些原子，就会得到无意义的结果（见清单2-3）。

### 清单2-3. *C++/CLI 版本的海森堡不确定性*
```cpp
void atoms()
{
    int n_atoms = 50;
    array<Atom>^ atoms = gcnew array<Atom>(n_atoms);
    // 在数组创建和初始化之间，原子处于无效状态。
    // 不要在这里调用 GetAtomicNumber！
    for (int i = 0; i < n_atoms; i++)
    {
        atoms[i].Initialize( /* ... */ );
    }
}
```

根据这个特定缺点对你的重要程度，你可能会认为值类型根本行不通。你必须审视问题，并确定值类型中可用的特性是否足以有效地对问题进行建模。清单2-4提供了一个值类型绝对有意义的示例：一个`Point`类。

### 清单2-4. *为 3D 空间中的点定义值类型*
```cpp
// value_struct.cpp
value struct Point3D
{
    double x;
    double y;
    double z;
};
```

使用这个结构体代替数组后，`Atom`类看起来就像清单2-5所示。

### 清单2-5. *使用值类型代替数组*
```cpp
ref class Atom
{
private:
    Point3D position;
    unsigned int atomicNumber;
    unsigned int isotopeNumber;

public:
    Atom(Point3D pos, unsigned int a, unsigned int n)
        : position(pos), atomicNumber(a), isotopeNumber(n)
    { }

Point3D GetPosition()
    {
        return position;
    }

void SetPosition(Point3D new_position)
    {
        position = new_position;
    }

// 其余代码保持不变。
};
```

值类型`Point3D`被用作成员、返回值和参数类型。在所有情况下，你使用它时都不需要句柄。稍后你会看到，你可以拥有一个指向值类型的句柄，但按照此代码的写法，当值类型被用作参数或返回值时，它会被复制。

此外，当它被用作`position`字段的成员时，它会占用包含它的`Atom`类的内存布局中的空间，而不是存在于一个独立的位置。这与托管数组实现不同，在托管数组实现中，`pos`数组中的元素位于一个独立的堆位置。使用这个值结构体对该类进行密集计算应该比数组实现更快。这就是值类型的优势所在——它们对于小型对象非常高效。

## 枚举类

到目前为止，你已经看到了除接口类和枚举类之外的所有托管聚合类型。枚举类（或简称*enum class*）非常直接。它看起来很像经典的C++枚举，并且像C++枚举一样，它定义了一系列命名值。它实际上是一种值类型。清单2-6是一个枚举类的示例。

### 清单2-6. *声明一个枚举类*
```cpp
// elements_enum.cpp
enum class Element
{
    Hydrogen = 1, Helium, Lithium, Beryllium, Boron, Carbon, Nitrogen, Oxygen, Fluorine, Neon
    // ... 为简洁起见，省略了其他 100 种左右的元素
};
```

虽然我们可以按照汤姆·莱勒的歌曲《元素》（一首以《少将之歌》曲调演唱的经典歌曲）中出现的顺序列出它们，但我们将按原子序数递增的顺序列出它们，这样我们就可以轻松地在元素类型和原子序数之间进行转换。

枚举类类型上的方法提供了一些额外的功能，这是旧的C++枚举所不具备的。例如，你可以在枚举上调用`ToString`方法，并用它来打印命名值。这是可能的，因为枚举类类型与所有.NET类型一样，派生自`Object`，而`Object`有一个`ToString`方法。.NET Framework的`Enum`类型重写了`ToString`，该实现将枚举的命名值作为`String`返回。如果你曾经在C或C++中编写过繁琐的`switch`语句来为枚举值生成字符串，你会欣赏这种便利性。我们可以通过向`Atom`类添加新的`GetElementType`方法，将这个`Element`枚举用于我们的`Atom`类，如清单2-7所示。

### 清单2-7. *在 Atom 类中使用枚举*
```cpp
ref class Atom
{
    // ...
    Element GetElementType()
    {
        return safe_cast<Element>( atomicNumber );
    }

void SetElementType(Element element)
    {
        atomicNumber = safe_cast<unsigned int>(element);
    }

String^ GetElementString()
    {
        return GetElementType().ToString();
    }
};
```

注意这段代码中的几点。我们没有使用经典的C++`static_cast`（或`dynamic_cast`），而是使用了一种在C++/CLI中引入的转换构造：`safe_cast`。*安全转换*是一种在需要时会在运行时进行有效性检查的转换。实际上，这里并没有检查该值是否在枚举定义值的范围内，因此这实际上等同于`static_cast`。

由于`safe_cast`对于更复杂的转换更安全，因此建议在针对CLR的代码中普遍使用它。但是，如果必须在运行时执行类型检查，则可能会损失性能。编译器会确定是否确实需要类型检查，因此如果不需要，代码的效率与其他形式的转换一样高。如果类型检查失败，`safe_cast`会抛出异常。使用`dynamic_cast`也会导致运行时类型检查，唯一的区别是`dynamic_cast`永远不会抛出异常。在这个特定情况下（清单2-7），编译器知道枚举值转换为无符号整数永远不会失败。

## 接口类

接口在经典C++中是不可用的，尽管可以通过使用抽象基类来创建类似接口的东西，其中所有方法都是纯虚的（用`= 0`声明），这意味着它们没有实现。即便如此，这样的类与接口并不完全相同。接口类没有字段，也没有方法实现；抽象基类可以有这些。此外，一个类可以继承多个接口类，而托管类型只能继承一个非接口类。

我们希望模拟放射性衰变。由于大多数原子并非放射性，我们不想在`Atom`类中添加放射性方法，但确实需要另一个类，比如`RadioactiveAtom`，用于放射性建模。我们将让它继承自`Atom`，并添加放射性衰变的额外功能。将所有放射性方法定义在一起可能会很有用，这样我们就能在另一个类中使用它们。谁知道呢，也许我们最终会想要一个`Ion`类的版本，它也实现了放射性方法，这样我们就能拥有带电荷的放射性原子之类的。在经典C++中，我们可能会倾向于使用多重继承。我们可以创建一个同时继承自`Ion`和`RadioactiveAtom`的`RadioactiveIon`类。但在C++/CLI中我们不能这样做（至少在托管类型中不行），因为C++/CLI中的托管类型只能有一个直接基类。然而，一个类可以根据需要实现任意多个接口类，因此这是一个很好的解决方案。接口定义了一组相关的方法；实现一个接口表明该类型支持该接口所定义的功能。.NET Framework中的许多接口名称都以“able”结尾，例如`IComparable`、`IEnumerable`、`ISerializable`等，这表明接口处理的是对象以某种方式行为的“能力”。继承自`IComparable`接口表明你的类型对象支持比较功能；继承自`IEnumerable`表明你的类型支持通过.NET Framework枚举器进行迭代；等等。

如果你习惯了多重继承，你可能喜欢它，也可能不喜欢。起初我觉得它很酷，直到我尝试使用多重继承和虚基类编写一个复杂的类型系统，发现随着层次结构变得复杂，很难判断会调用哪个虚方法。我曾确信编译器调用了错误的方法，并提交了一个错误报告，其中包含我那个乱糟糟的继承层次结构的简化版本。在那之后，我对多重继承的热情就降低了。无论你对C++中多重继承有何看法，C++/CLI类型的继承规则使用起来要稍微容易一些。

使用接口，清单2-8中的代码展示了实现`IRadioactive`接口的`RadioactiveAtom`的实现。

注意基类和接口列表中缺少`public`关键字。在C++/CLI中，继承始终是公开的，因此不需要`public`关键字。

### 清单2-8. *定义和实现接口*

```cpp
// atom_interfaces.cpp

interface class IRadioactive
{
    void AlphaDecay();
    void BetaDecay();
    double GetHalfLife();
};

ref class RadioactiveAtom : Atom, IRadioactive
{
    double half_life;
    void UpdateHalfLife()
    {
        // ...
    }

public:
    // 原子释放一个 alpha 粒子
    // 因此它失去两个质子和两个中子。
    virtual void AlphaDecay()
    {
        SetAtomicNumber(GetAtomicNumber() - 2);
        SetIsotopeNumber(GetIsotopeNumber() - 4);
        UpdateHalfLife();
    }

// 原子释放一个电子。
    // 一个中子转变为一个质子。
    virtual void BetaDecay()
    {
        SetAtomicNumber(GetAtomicNumber() + 1);
        UpdateHalfLife();
    }

virtual double GetHalfLife()
    {
        return half_life;
    }
};
```

计划是最终建立一个代表时间递增的循环，并在每一步“掷骰子”以查看每个原子是否衰变。如果衰变，我们希望调用适当的衰变方法，要么是β衰变，要么是α衰变。`RadioactiveAtom`类的这些衰变方法将根据原子衰变成的新同位素来更新原子的原子序数和同位素数。此时，在现实中，原子可能仍然具有放射性，并且可能会进一步衰变。此时我们必须更新半衰期。在接下来的几节中，我们将继续开发这个示例。

前面的部分演示了托管聚合类型的声明和使用，包括`ref`类、值类、托管数组、枚举类和接口类。在下一节中，你将了解模拟对象“has-a”关系的特性：属性、委托和事件。

## 模拟“has-a”关系的元素

到目前为止，你可能已经注意到我们的`Atom`类中有很多以`Get`和`Set`开头的方法，用于捕获对象与对象属性之间的“has-a”关系。添加一些C++/CLI特性仅仅是为了在语言中捕获这种常用模式。这样做有助于标准化常见的编码实践，从而使代码更具可读性。C++/CLI中支持“has-a”关系的语言特性包括*属性*和*事件*。

### 属性

C++/CLI为属性提供了语言支持。*属性*是类中由值（或索引属性的索引值集）表示的元素。许多对象都有属性，即使一开始它们看起来可能是一个微不足道的补充，但将其作为一等语言构造确实让生活更轻松。让我们更改所有`Get`和`Set`方法，改用属性。为简单起见，我们将回到没有接口的示例（见清单2-9）。

#### 清单2-9. *使用属性*

```cpp
ref class Atom
{
private:
    array<double>^ pos;

public:
    Atom(double x, double y, double z, unsigned int a, unsigned int n)
    {
        pos = gcnew array<double>(3);
        pos[0] = x; pos[1] = y; pos[2] = z;
        AtomicNumber = a;
        IsotopeNumber = n;
    }

property unsigned int AtomicNumber;
    property unsigned int IsotopeNumber;

property Element ElementType
    {
        Element get()
        {
            return safe_cast<Element>(AtomicNumber);
        }

void set(Element element)
        {
            AtomicNumber = safe_cast<int>(element);
        }
    }

property double Position[int]
    {
        // 如果索引超出范围，数组访问将
        // 抛出 IndexOutOfRange 异常。
        double get(int index) {
            return pos[index];
        }

void set(int index, double value)
        {
            pos[index] = value;
        }
    }
};
```

我们创建了四个属性：`AtomicNumber`、`IsotopeNumber`、`ElementType`和`Position`。我们特意使用了三种不同的方式来定义这些属性，以说明你可以用属性做什么。`ElementType`属性是标准的、常用的形式。属性被命名，后跟一个包含`get`和`set`方法的块，这些方法具有完整的原型和实现。访问器的名称必须是`get`和`set`，尽管你不必同时实现两者。如果你只实现其中一个，则该属性变为只读或只写。`AtomicNumber`和`IsotopeNumber`属性是所谓的平凡属性。*平凡属性*会自动为其创建getter和setter方法：还要注意，我们移除了`atomicNumber`和`isotopeNumber`字段。它们不再需要，因为私有字段会自动为平凡属性创建。第三种类型的属性称为*索引属性*或*向量属性*。非索引属性称为*标量属性*。索引属性`Position`使用看起来像数组索引的语法来实现。向量属性在方括号中接受一个值，并使用该值作为索引来确定返回什么值。

还要注意，在类的其余主体中，我们像使用字段一样使用属性名称。这就是属性如此方便的原因。在赋值表达式中，当访问或赋值属性时，会隐式地适当调用属性的`get`和`set`方法。

`AtomicNumber = safe_cast<int>(element);` // 隐式调用`set`访问器。在某些情况下，你可以使用复合赋值运算符（`+=`、`-=`等）以及属性的后缀或前缀运算符来简化语法。例如，考虑`RadioactiveAtom`类中的`AlphaDecay`方法。它可以写成如清单2-10所示的形式。

**23**

### 清单 2-10. *在属性中使用复合赋值运算符*
```cpp
virtual void AlphaDecay()
{
    AtomicNumber -= 2;
    IsotopeNumber -= 4;
    UpdateHalfLife();
}
```

## 委托和事件

托管类型可能具有用于事件的额外构造。事件基于*委托*，委托是一种托管类型，类似于功能增强的函数指针。委托实际上不仅仅是一个函数指针，因为它们可以引用一整套方法，而不仅仅是一个。此外，当引用非静态方法时，它们会同时引用对象和要在该对象上调用的方法。正如你将看到的，声明委托和调用委托的语法都比使用函数指针或成员指针的相应语法更简单。

继续讨论放射性问题，我们现在将使用委托来实现放射性衰变。原子具有一定的衰变概率。在特定时间间隔内衰变的概率可以根据半衰期使用以下公式确定：`衰变概率 = ln 2 / 半衰期 * 时间步长`

常数 λ，称为衰变常数，用于表示 `ln 2 / 半衰期`，因此也可以简化为：`衰变概率 = λ * 时间步长`

清单 2-11 演示了如何创建委托类型，在本例中为 `DecayProcessFunc`。`RadioactiveAtoms` 类有一个名为 `DecayProcess` 的属性，该属性属于该委托类型。此属性可以设置为 β 衰变函数（此处为 β 负衰变）、α 衰变函数，或者可能是其他一些罕见的放射性衰变类型。

委托同时指示对象和方法。这是委托与经典 C++ 中的成员函数指针之间的主要区别。清单 2-11 提供了完整的代码，其中委托代码已突出显示。我已删除了清单 2-8 中使用的接口，因为它不是当前讨论的核心。

### 清单 2-11. *使用委托*

```cpp
// radioactive_decay.cpp

using namespace System;

// 声明一个不带参数的委托类型。
delegate void DecayProcessFunc();

enum class Element; // 与之前相同
ref class Atom; // 与之前相同，但不包含位置数据
```

```cpp
ref class RadioactiveAtom : Atom
{
public:
    RadioactiveAtom(int a, int n, bool is_stable, double half_life)
        : Atom(a, n)
    {
        IsStable = is_stable;
        HalfLife = half_life;
        Lambda = Math::Log(2) / half_life;
    }

    // 原子释放一个 α 粒子
    // 因此它失去两个质子和四个中子。
    virtual void AlphaDecay()
    {
        AtomicNumber -= 2;
        IsotopeNumber -= 4;
        Update();
    }

    // 原子释放一个电子。
    void BetaDecay()
    {
        AtomicNumber++;
        Update();
    }

    property bool IsStable;
    property double HalfLife;
    property double Lambda;

    void Update()
    {
        // 在这种情况下，我们假设它衰变为一个稳定的原子核。
        // nullptr 是 C++/CLI 中引用未赋值句柄的方式。
        DecayProcess = nullptr;
        IsStable = true;
    }

    // 声明委托属性。当原子衰变时，我们将调用它。
    property DecayProcessFunc^ DecayProcess;

}; // ref class RadioactiveAtom
```

```cpp
void SimulateDecay(int a, int n, double halflife, int step, int max_time, int num_atoms, int seed)
{
    array<RadioactiveAtom^>^ atoms = gcnew array<RadioactiveAtom^>(num_atoms);

    // 初始化数组。
    // 我们不能在此处使用 for each 语句，因为 for each
    // 语句不允许修改 atoms 数组。
    for (int i = 0; i < num_atoms; i++)
    {
        atoms[i] = gcnew RadioactiveAtom(a, n, false, halflife);
        // 创建委托。
        atoms[i]->DecayProcess =
            gcnew DecayProcessFunc(atoms[i], &RadioactiveAtom::BetaDecay);
    }

    Random^ rand = gcnew Random(seed);
    for (int t = 0; t < max_time; t++)
    {
        for each (RadioactiveAtom^ atom in atoms)
        {
            if ((!atom->IsStable) && atom->Lambda * step > rand->NextDouble())
            {
                // 调用委托。
                atom->DecayProcess->Invoke();
            }
        }
    }
}

int main()
{
    // 碳-14。原子序数：6 同位素数：14
    // 半衰期 5730 年
    // 原子数 10000
    // 最大时间 10000
    // 随机数种子 7757
    SimulateDecay(6, 14, 5730, 1, 10000, 10000, 7757);
}
```

委托代码包括一个委托声明，指示委托函数可以具有的参数和返回类型。然后，是创建委托的点。委托是一种引用类型，因此你使用句柄来引用它，并使用 `gcnew` 来创建委托。如果委托要引用非静态成员函数，请调用委托构造函数，该构造函数同时接受对象指针和要调用的方法，使用取地址运算符 (`&`) 和限定的方法名。如果你要将委托分配给静态方法，则省略对象，只传递第二个参数来指示方法，如下所示：

```cpp
atoms[i]->DecayProcess =
    gcnew DecayProcessFunc(&RadioactiveAtom::SomeStaticMethod);
```

到目前为止，我们已经使用了委托，但没有使用事件。*事件*是一种抽象，表示正在发生的事情。称为*事件处理程序*的方法可以挂接到事件上，以某种方式响应事件。事件的类型是委托，但正如你所见，委托本身可以独立于事件使用。委托在事件源（可能是用户操作，或其他代码发起的某些操作）与以某种方式响应该操作的对象和函数之间形成链接。在本例中，`RadioactiveAtom` 类将有一个 `Decay` 事件，声明如清单 2-12 所示。

### 清单 2-12. *声明事件*

```cpp
ref class RadioactiveAtom
{
    // 其他代码...
    // 事件声明
    event DecayProcessFunc^ Decay;
};
```

我们不直接调用委托，而是在客户端代码中使用函数调用语法来调用事件。挂接事件的代码看起来与委托属性相同（参见清单 2-13）。

### 清单 2-13. *挂接并触发事件*

```cpp
// 挂接事件。
atoms[i]->Decay +=
    gcnew DecayProcessFunc(atoms[i], &RadioactiveAtom::BetaDecay);

// ...
// 触发事件。
a->Decay();
```

一个事件可以触发多个操作。你将在第 7 章中了解这些可能性。

你当然可以进一步完善设计。也许你对 `RadioactiveAtom` 的每个实例都包含自己的半衰期和 lambda 属性这一事实感到困扰。你可以改为创建一个静态数据结构来存储每种同位素类型的半衰期信息。

这个结构会是什么样子？它需要两个索引来查找：原子序数和同位素数。然而，二维数组会浪费大量空间，因为大多数单元格永远不会被使用。你可以尝试将同位素表实现为*稀疏数组*——一种可以像数组一样使用，但底层是哈希表的数据结构，以避免为未使用的元素存储空间。这种集合类型的实现可能在经典 C++ 中是一个模板。在 C++/CLI 中，它可以是一个模板，也可以是另一种参数化类型——泛型类型，下一节将对此进行描述。

## 泛型

虽然 C++/CLI 同时为本机类型和托管类型支持模板，但 C++/CLI 中还定义了另一种参数化类型：*泛型*。泛型实现了不同的目的，提供类型的运行时参数化，而模板则提供类型的编译时参数化。你将在第 11 章中探讨这种差异的影响。

.NET Framework 2.0 支持泛型，并提供了泛型集合类。其中一个是泛型 `List`，它是一个动态数组类，能够自动扩展以容纳更多数量的元素。`List` 类的定义大致如代码清单 2-14 所示。

### 代码清单 2-14. *定义一个泛型 `List` 类*

```cpp
generic <typename T>
ref class List
{
public:
    T Add(T t) { /* ... */ }
    void Remove(T t) { /* ... */ }
    // 其他方法
};
```

这个声明表明 `List` 是一个具有一个类型参数 `T` 的泛型类型。回到我们处理化学元素同位素的例子，`List` 类是表示元素同位素的一个好选择，因为每个元素都有不同数量的同位素。

泛型 `List` 集合在此类中作为属性公开。当声明 `List` 对象时，使用一个实际类型（指向 `Isotope` 的句柄）作为参数。句柄（而非直接引用类型）允许作为类型参数替换。你也可以使用不带句柄的值类型。代码清单 2-15 展示了一个具有 `Isotopes` 属性的 `ElementType` 类，该属性是特定元素同位素的列表。

### 代码清单 2-15. *一个将泛型 `List` 用作属性的引用类*

```cpp
ref class Isotope; // 为简洁起见省略实现
ref class ElementType
{
    // 其他指定元素名称、原子序数等的属性
    property List<Isotope^>^ Isotopes;
};
```

使用这种泛型类型就像使用托管数组类型一样简单。代码清单 2-16 中的代码使用 `for each` 语句遍历泛型 `List` 集合，以根据其编号查找同位素。假设有一个具有 `IsotopeNumber` 属性的 `Isotope` 类。

### 代码清单 2-16. *遍历泛型集合*

```cpp
ref class ElementType
{
    // 省略类的其他成员
    // 根据编号查找同位素。如果未找到，则返回空句柄 (nullptr)。
    Isotope^ FindIsotope(int isotope_number)
    {
        for each (Isotope^ isotope in Isotopes)
        {
            if (isotope->IsotopeNumber == isotope_number)
                return isotope;
        }
        return nullptr;
    }
};
```

关于泛型和托管模板的更完整讨论是第 11 章的主题。在此期间，我们将在本书的示例中使用泛型 `List` 类。你将在第 11 章中了解如何定义泛型类和函数。

## 总结

在本章中，你学习了 C++/CLI 的一些重要语言结构。当然，还有其他重要特性，并且每个特性都有更多内容可讲。你快速了解了原始类型、各种聚合类型、托管数组、属性、委托、事件和参数化类型。后续章节将更详细地逐一探讨这些语言方面。

不过，在此之前，让我们先看看如何编译和构建 C++/CLI 程序。