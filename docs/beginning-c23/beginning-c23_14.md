# 15. 多态

多态是面向对象编程中如此强大的特性，以至于你将在大多数 C++ 程序中使用它。多态要求你使用派生类，因此本章内容在很大程度上依赖于我们在前一章中介绍的与派生类继承相关的概念。

在本章中，你将学习

*   什么是多态，以及如何让你的类获得多态行为
*   什么是虚函数
*   什么是函数覆盖，以及它与函数重载有何不同
*   虚函数的默认参数值如何使用
*   何时以及为何需要虚析构函数
*   如何在类层次结构中进行类型转换
*   什么是纯虚函数
*   什么是抽象类

## 理解多态

多态是许多面向对象语言提供的一种能力。在 C++ 中，多态总是涉及使用指向对象的指针或引用来调用成员函数。多态仅对共享公共基类的类起作用。我们将通过一个涉及更多盒子的示例来展示多态如何工作，但首先，我们将解释指向基类的指针的作用，因为它是该过程的基础。

### 使用基类指针

在上一章中，你看到了派生类类型的对象如何包含基类类型的子对象。换句话说，你可以将每个派生类对象视为一个基类对象。因此，你始终可以使用指向基类的指针来存储派生类对象的地址；实际上，你可以使用指向任何直接或间接基类的指针来存储派生类对象的地址。图 15-1 展示了 `Carton` 类如何通过单继承从 `Box` 基类派生，以及 `CerealPack` 类如何通过多重继承从 `Carton` 和 `FoodContainer` 基类派生。它说明了如何使用指向基类的指针来存储派生类对象的地址。

![](img/326945_7_En_15_Fig1_HTML.png)

一个用于存储地址的类图。类 CerealPack（公有继承自 Carton 和公有继承自 FoodContainer）继承自类 Carton（公有继承自 Box），而类 Carton 继承自类 Box（存储 Cereal 对象的地址）和类 FoodContainer（存储 Carton 对象的地址）。

图 15-1

在基类指针中存储派生类对象的地址

反过来则*不*成立。例如，你不能使用 `Carton*` 类型的指针来存储 `Box` 类型对象的地址。这合乎逻辑，因为指针类型包含了它可以指向的对象类型。派生类对象是其基类的特化——它*是一个*基类对象——因此使用指向基类的指针来存储其地址是合理的。然而，基类对象绝对*不是*派生类对象，因此指向派生类类型的指针不能指向它。派生类总是包含其每个基类的完整子对象，但每个基类仅代表派生类对象的一部分。

我们来看一个具体的例子。假设你从 `Box` 类派生出两个类来表示不同类型的容器：`Carton` 和 `ToughPack`。再假设这些派生类型的体积计算方式不同。对于由纸板制成的 `Carton`，你可能只需稍微减小体积以考虑材料的厚度。对于 `ToughPack` 对象，你可能需要大幅减少可用体积以容纳保护性包装。`Carton` 类的定义可能如下所示：

```
class Carton : public Box
{
public:
double volume() const;
// 类的详细信息...
};
```

`ToughPack` 类可能具有类似的定义：

```
class ToughPack : public Box
{
public:
double volume() const;
// 类的详细信息...
};
```

给定这些类定义（函数定义稍后给出），你可以按如下方式声明并初始化一个指针：

```
Carton carton {10.0, 10.0, 5.0};
Box* box {&carton};
```

指针 `box`（类型为指向 `Box` 的指针）已用 `carton` 的地址初始化。这是可能的，因为 `Carton` 派生自 `Box`，因此包含一个 `Box` 类型的子对象。你可以使用同一个指针来存储 `ToughPack` 对象的地址，因为 `ToughPack` 类也派生自 `Box`：

```
ToughPack hardcase {12.0, 8.0, 4.0};
box = &hardcase;
```

`box` 指针可以包含任何以 `Box` 为基类的类对象的地址。指针的类型 `Box*` 被称为其*静态类型*。由于 `box` 是指向*基*类的指针，它还具有一个*动态类型*，该类型根据它所指向的对象类型而变化。当 `box` 指向一个 `Carton` 对象时，其动态类型是指向 `Carton` 的指针。当 `box` 指向一个 `ToughPack` 对象时，其动态类型是指向 `ToughPack` 的指针。当 `box` 指向一个 `Box` 类型的对象时，其动态类型与其静态类型相同。多态的魔力正源于此。在我们将要解释的条件下，你可以使用 `box` 指针来调用一个在基类和每个派生类中都定义的函数，并根据 `box` 的动态类型在运行时选择实际调用的函数。考虑以下语句：

```
double volume = box->volume();   // 存储所指向对象的体积
```

如果 `box` 包含一个 `Carton` 对象的地址，那么此语句将为该 `Carton` 对象调用 `volume()`。如果它指向一个 `ToughPack` 对象，那么此语句将为 `ToughPack` 调用 `volume()`。如果满足前述条件，这对于任何从 `Box` 派生的类都有效。如果满足条件，表达式 `box->volume()` 可以根据 `box` 指向的对象产生不同的行为。也许更重要的是，适用于 `box` 所指向对象的行为随后会在运行时自动选择。

多态是一种强大的机制。经常会出现无法预先确定对象具体类型的情况——无论是在设计时还是编译时。换句话说，就是类型只能在运行时确定的情况。这可以使用多态轻松处理。多态通常用于交互式应用程序，其中输入的类型取决于用户的意愿。例如，一个允许绘制不同形状（圆形、直线、曲线等）的图形应用程序，可能会为每种形状类型定义一个派生类，并且这些类都有一个名为 `Shape` 的公共基类。程序可以将用户创建的对象的地址存储在类型为 `Shape*` 的指针 `shape` 中，并使用诸如 `shape->draw()` 的语句来绘制形状。这将为所指向的形状调用 `draw()` 函数，因此这一个表达式可以绘制任何类型的形状。让我们更深入地了解继承函数的行为。



### 调用继承函数

在深入探讨多态的具体细节之前，我们需要进一步解释继承成员函数的行为。为此，我们将修改 `Box` 类，使其包含一个函数，用于打印由熟悉的 `volume()` 函数计算出的 `Box` 对象的可用体积。类定义的新版本如下（稍后我们会讨论模块划分）：

```
// Box.cppm - boxes 模块中 box 分区的模块分区接口文件
export module boxes:box;
import std;
export class Box
{
public:
Box() : Box{ 1.0, 1.0, 1.0 } {}
Box(double l, double w, double h) : m_length {l}, m_width {w}, m_height {h} {}
// 打印 Box 对象可用体积的函数
void printVolume() const
{ std::println("Box usable volume is {}", volume()); }
// 计算 Box 对象体积的函数
double volume() const { return m_length * m_width * m_height; }
// 3 个公共 getter 函数：getLength()、getWidth() 和 getHeight()（为简洁起见省略）
private:
double m_length, m_width, m_height;
};
```

接下来，我们将定义一个以 `Box` 为基类的 `ToughPack` 类。`ToughPack` 对象包含包装材料以保护其内容，因此其容量仅为基本 `Box` 对象的 87%。因此，派生类中需要一个不同的 `volume()` 函数来体现这一点：

```
// ToughPack.cppm - tough_pack 分区的分区接口文件
export module boxes:tough_pack;
import :box;   // 导入 box 分区以使用 Box 作为基类
export class ToughPack : public Box
{
public:
// 继承 Box(length, width, height) 构造函数
using Box::Box;
// 计算 ToughPack 体积的函数，预留 13% 用于包装
double volume() const { return 0.87 * getLength() * getWidth() * getHeight(); }
};
```

可以想象，派生类 `ToughPack` 中可能还有其他成员。但为了简单起见，我们暂时保持简洁，专注于继承函数的工作方式。这里的思路是，当你为 `ToughPack` 类的对象调用继承的 `printVolume()` 函数时，它能够调用派生类版本的 `volume()` 函数。

到目前为止，我们总是在各自的模块中定义每个类。但在本章中，我们想向你展示一些其他选项。对于 `Ex15_01`，我们将两个类——`Box` 和 `ToughPack`——定义在同一个模块 `boxes` 中。而且，由于一个包含两个如此庞大类的文件会非常笨重（开个玩笑——实际上是为了说明这种有趣的可能性），我们将这个模块拆分为两个分区——`boxes:box` 和 `boxes:tough_pack`。

为了将 `Box` 用作 `ToughPack` 的基类，我们首先需要将 `boxes:box` 分区导入到 `boxes:tough_pack` 分区中。负责此操作的模块导入声明如下：

```
import :box;   // 导入 box 分区以使用 Box 作为基类
```

由于你只能导入同一模块的分区，因此在此声明中无需指定 `boxes` 模块名称。事实上，你甚至*不允许*编写 `import boxes:box;`——无论是在同一模块内，还是在任何其他源文件中。模块只能整体导入，而模块分区只能在同一模块的其他文件中导入。

现在我们有了这两个模块分区——每个分区由一个分区接口文件组成——我们仍然需要创建模块的主接口文件。这个文件将整个模块粘合在一起。如第 11 章所述，每个模块恰好需要一个主接口文件（一个以 `export module` *名称*`;` 开头的文件）。对于 `boxes` 模块，该文件只需重新导出模块的两个分区：

```
// Boxes.cppm - 主模块接口文件
export module boxes;
export import :box;           // 导出所有分区
export import :tough_pack;
```

有了这个主模块接口文件，我们现在可以看看调用继承的 `printVolume()` 函数是否如预期那样工作：

```
// Ex15_01.cpp - 派生类中继承函数的行为
import boxes;
int main()
{
Box box {20.0, 30.0, 40.0}; // 创建一个 box
ToughPack hardcase {20.0, 30.0, 40.0}; // 创建一个 tough pack - 相同尺寸
box.printVolume();          // 显示基类 box 的体积（调用 box 的 volume()）
hardcase.printVolume();     // 显示派生类 box 的体积（调用 hardcase 的 volume()）
}
```

不幸的是，当我们运行程序时，得到了这个相当令人失望的输出：

```
Box usable volume is 24000
Box usable volume is 24000
```

派生类对象 `hardcase` 的容量应该比基类对象少 13%（还记得吗？是为了预留包装材料），所以程序显然*没有*按预期工作。难道是那 13% 带来了厄运？

让我们试着找出问题所在。`main()` 中第二次调用 `printVolume()` 是针对派生类 `ToughPack` 的对象，但显然这一点没有被考虑进去。问题在于，当 `volume()` 函数被 `Box` 的 `printVolume()` 函数调用时，编译器将其固定为基类中定义的 `volume()` 版本。无论你如何调用 `printVolume()`，它永远不会调用 `ToughPack` 版本的 `volume()` 函数。它总是调用 `Box` 版本的 `volume()`。

当函数调用在程序执行前以这种方式被固定下来时，这被称为函数调用的*静态解析*，或*静态绑定*。术语*早期绑定*也常被使用。在此示例中，`Box::volume()` 函数在程序编译和链接时被绑定到 `Box::printVolume()` 内部的调用。每次调用 `printVolume()` 时，它都会使用这个静态绑定的 `Box::volume()` 函数。

但是，如果不是通过 `printVolume()`，而是直接为 `ToughPack` 对象调用 `volume()` 函数呢？作为进一步的实验，让我们在 `main()` 中添加语句，直接调用 `ToughPack` 对象的 `volume()` 函数，以及通过基类指针调用它：

```
std::println("hardcase volume is {}", hardcase.volume());
Box* hardcaseBox {&hardcase};
std::println("hardcase volume through a Box* pointer is {}", hardcaseBox->volume());
```

将这些语句放在 `main()` 的末尾。现在运行程序，你将得到以下输出：

```
Box usable volume is 24000
Box usable volume is 24000
hardcase volume is 20880
hardcase volume through a Box* pointer is 24000
```

这很有启发性。你可以看到，对派生类对象 `hardcase` 调用 `volume()` 会调用派生类的 `volume()` 函数，这正是你想要的。然而，通过基类指针 `hardcaseBox` 的调用却被解析为基类版本的 `volume()`，尽管 `hardcaseBox` 包含的是 `hardcase` 的地址^(⁵⁷)。换句话说，这两个调用都是静态解析的。编译器按如下方式实现这些调用：

```
std::println("hardcase volume is {}", hardcase.ToughPack::volume());
Box* hardcaseBox {&hardcase};
std::println("hardcase volume through a Box* pointer is {}",
hardcaseBox->Box::volume());
```

通过指针进行的静态函数调用仅由指针类型决定，而不是由它所指向的对象决定。换句话说，它由指针的*静态类型*决定，而不是对象的*动态类型*。指针 `hardcaseBox` 的静态类型是指向 `Box` 的指针，因此任何使用 `hardcaseBox` 的静态调用都会调用 `Box` 的成员函数。

注意



任何通过基类指针进行的函数调用，如果是在编译时静态解析的，那么它调用的都是基类的函数。这不仅适用于我们最新示例中的 `hardcaseBox` 这样的指针，也适用于基类成员函数中的（隐式）`this` 指针（例如，前面 `Box::printVolume()` 函数中的情况）。

我们期望的是程序在运行时，而不是在编译时，来决定调用哪个 `volume()` 函数。我们希望这种决定是基于所指向对象的*动态类型*，而不是基于指针的静态类型。因此，如果为派生类对象调用了 `printVolume()`，那么即使是通过基类指针调用 `volume()`，也应该始终调用派生类的 `volume()` 函数，而不是基类的版本。这种操作被称为*动态绑定*或*迟后绑定*。为了实现这一点，我们必须告诉编译器，`Box` 中的 `volume()` 函数以及从 `Box` 派生的类中对该函数的任何重写都是特殊的，对它们的调用需要动态解析。我们可以通过在基类中将 `volume()` 指定为*虚函数*来达到这种效果，这将导致对 `volume()` 的调用成为*虚函数调用*。

## 虚函数

当你在基类中将一个函数指定为虚函数时，你就是在向编译器表明，你希望对任何从该基类派生的类中的函数调用进行动态绑定。虚函数通过在基类中使用 `virtual` 关键字来声明，如图 15-2 所示。将一个类描述为*多态*意味着它至少包含一个虚函数。

![](img/326945_7_En_15_Fig2_HTML.png)

一段伪代码展示了一个虚函数。所调用的 volume 函数由 box 所指向的对象的类型决定。通过在基类中使用 virtual 关键字来声明虚函数。对 volume 进行虚函数调用。

图 15-2

调用虚函数

在基类中指定为 `virtual` 的函数，在所有直接或间接从该基类派生的类中都将成为虚函数。无论你是否在派生类中将该函数指定为 `virtual`，情况都是如此。为了获得多态行为，每个派生类可以实现其自己的虚函数版本（尽管这不是必须的——我们稍后会讨论这一点）。你使用类型为指向基类对象的指针或引用的变量来进行虚函数调用。图 15-2 说明了如何通过指针动态解析对虚函数的调用。指向基类类型的指针用于存储类型对应于某个派生类的对象的地址。它可以指向图中所示的三个派生类中的任何一个对象，当然，也可以指向一个基类对象。当调用执行时，指针所指向的对象的类型决定了调用哪个 `volume()` 函数。

请注意，使用对象进行的虚函数调用*始终*是静态解析的。你*只有*通过指针或引用才能获得对虚函数调用的动态解析。将派生类类型的对象存储在基类类型的变量中会导致派生类对象被切片，从而失去其派生类的特性。话虽如此，让我们来实际体验一下虚函数。为了让前面的示例按预期工作，只需要对 `Box` 类做一个非常小的改动。我们只需在 `volume()` 函数的定义前添加 `virtual` 关键字：

```
export class Box
{
public:
// 类的其余部分与之前相同...
// 计算 Box 对象体积的函数
virtual double volume() const { return m_length * m_width * m_height; }
// ...
};
```

注意

如果成员函数定义在类定义之外，则*不得*在函数定义中添加 `virtual` 关键字；这样做会导致错误。你只能在类定义内部的声明或定义中添加 `virtual`。

为了更有趣一点，让我们在一个名为 `Carton` 的新类中以稍微不同的方式实现 `volume()` 函数。以下是类定义：

```
// Carton.cppm
export module boxes:carton;
import :box;
import std;
export class Carton : public Box
{
public:
// 显式调用基类构造函数的构造函数
Carton(double l, double w, double h, std::string_view mat = "cardboard")
: Box{l, w, h}, m_material{mat}
{}
// 计算 Carton 对象体积的函数
double volume() const
{
return std::max(getLength() - 0.5, 0.0)
* std::max(getWidth() - 0.5, 0.0)
* std::max(getHeight() - 0.5, 0.0);
}
private:
std::string m_material;
};
```



`Carton`对象的`volume()`函数假设材料厚度为 0.25，因此从每个维度减去 0.5 以考虑纸箱的侧面。如果由于某种原因创建的`Carton`对象有一个或多个维度小于 0.5，我们会将纸箱的体积设置为`0`。另一种选择是冒着最终得到负体积的风险，或者——这可能更糟（因为此类错误可能更难发现）——从两个负值的乘积中得到正体积。

我们将保持`Ex15_01`的`boxes`模块的其余部分不变。因此，在将`Box::volume()`变为虚函数并为`Carton`类创建新的模块分区后，你只需将`export import :carton;`添加到主模块接口文件中，就可以尝试使用虚函数了。以下是包含`main()`的源文件代码：

```
// Ex15_02.cpp - 使用虚函数
import std;
import boxes;
int main()
{
Box box {20.0, 30.0, 40.0};
ToughPack hardcase {20.0, 30.0, 40.0};        // 派生类盒子 - 相同尺寸
Carton carton {20.0, 30.0, 40.0, "Plastic"};  // 另一个派生类盒子
box.printVolume();        // Box 的体积
hardcase.printVolume();   // ToughPack 的体积
carton.printVolume();     // Carton 的体积
// 现在使用基类指针...
Box* base {&box};        // 指向 Box 类型
std::println("\n 通过基类指针访问的 box 体积是 {}", base->volume());
base->printVolume();
base = &hardcase;        // 指向 ToughPack 类型
std::println("通过基类指针访问的 hardcase 体积是 {}", base->volume());
base->printVolume();
base = &carton;          // 指向 Carton 类型
std::println("通过基类指针访问的 carton 体积是 {}", base->volume());
base->printVolume();
}
```

产生的输出应如下所示：

```
Box 可用体积是 24000
Box 可用体积是 20880
Box 可用体积是 22722.375
通过基类指针访问的 box 体积是 24000
Box 可用体积是 24000
通过基类指针访问的 hardcase 体积是 20880
Box 可用体积是 20880
通过基类指针访问的 carton 体积是 22722.375
Box 可用体积是 22722.375
```

请注意，我们没有在`Carton`或`ToughPack`类的`volume()`函数中添加`virtual`关键字。在基类中应用于函数`volume()`的`virtual`关键字足以确定派生类中该函数的所有定义也将是`virtual`的。你也可以选择在派生类函数中使用`virtual`关键字，如图 15-2 所示。是否这样做是个人偏好的问题。我们将在本章后面再讨论这个选择。

现在程序显然在做我们想要的事情。对`box`对象调用`printVolume()`会调用基类版本的`volume()`，因为`box`是`Box`类型。接下来对`ToughPack`对象`hardcase`调用`printVolume()`。它调用从`Box`类继承的`printVolume()`函数，但`printVolume()`中对`volume()`的调用被解析为`ToughPack`类中定义的版本，因为`volume()`是一个虚函数。因此，你会得到为`ToughPack`对象正确计算的体积。对`carton`对象的第三次`printVolume()`调用会调用`Carton`类版本的`volume()`，因此你也会得到正确的结果。

接下来，你使用指针`base`直接调用`volume()`函数，并通过非虚函数`printVolume()`间接调用它。该指针首先包含`Box`对象`box`的地址，然后依次包含两个派生类对象的地址。每个对象的输出结果显示，在每种情况下都会自动选择适当的`volume()`函数版本，因此你清楚地看到了多态性的实际应用。

### 虚函数操作的要求

要使函数具有“虚”行为，其在派生类中的定义必须与基类中的定义具有相同的签名。例如，如果基类函数是`const`，那么派生类函数也必须是`const`。通常，派生类中虚函数的返回类型也必须与基类中的相同，但有一个例外：当基类中的返回类型是指向类类型的指针或引用时。在这种情况下，派生类版本的虚函数可以返回比基类更特化类型的指针或引用。我们不会进一步深入讨论这一点，但如果你在其他地方遇到，这些返回类型相关的技术术语是*协变*。

如果派生类中函数的名称和参数列表与基类中声明的虚函数相同，那么返回类型必须符合虚函数的规则。如果不符，派生类函数将无法编译。另一个限制是虚函数不能是模板函数。

在标准的面向对象编程术语中，派生类中重新定义基类虚函数的函数被称为*覆盖*该函数。与基类虚函数同名的函数只有在其余签名完全匹配时才会覆盖该函数；如果不匹配，派生类中的函数就是一个新函数，它会*隐藏*基类中的函数。后者正是我们在上一章讨论重复成员函数名称时看到的情况。

这意味着，如果你尝试在派生类中对虚函数使用不同的参数或不同的`const`说明符，那么虚函数机制将无法工作。派生类中的函数将定义一个新的、不同的函数——这个新函数将使用在编译时建立并固定的静态绑定。

你可以通过从`Carton`类的`volume()`定义中删除`const`关键字并再次运行`Ex15_02`来测试这一点。`Carton`中的`volume()`函数签名不再与`Box`中的虚函数匹配，因此派生类的`volume()`函数不再是虚函数。因此，解析是静态的，因此通过基类指针或甚至通过`printVolume()`函数间接调用的`Carton`对象的函数是基类版本。

注意

`static`成员函数不能是`virtual`的。顾名思义，静态函数的调用总是静态解析的。即使你在多态对象上调用`static`成员函数，该成员函数也会使用对象的静态类型进行解析。这给了我们另一个理由，始终通过类名而不是对象名来调用`static`成员函数。也就是说，始终使用`MyClass::myStaticFunction()`而不是`myObject.myStaticFunction()`。这可以非常清楚地表明不要期望多态性。



### 使用 override 说明符

在派生类中指定虚函数时很容易出错。如果你在从 `Box` 派生的类中定义了 `Volume()`——注意大写的 `V`——它不会是虚函数，因为基类中的虚函数是 `volume()`。这意味着对 `Volume()` 的调用将被静态解析，而类中的虚函数 `volume()` 将从基类继承。代码可能仍能编译并执行，但结果不正确。类似地，如果你在派生类中定义了一个 `volume()` 函数，但忘记指定 `const`，那么这个函数将重载而非覆盖基类函数。这类错误很难发现。你可以通过在派生类中为每个虚函数声明使用 `override` 说明符来防范此类错误，如下所示：

```
class Carton : public Box
{
public:
double volume() const override
{
// 函数体与之前相同...
}
// 类的详细信息与 Ex15_02 中相同...
};
```

`override` 说明符与 `virtual` 一样，只出现在类定义内部。它不能应用于成员函数的外部定义。`override` 说明符会促使编译器验证基类是否声明了一个具有相同签名的虚类成员。如果没有，编译器会将包含 `override` 说明符的定义标记为错误（试试看！）。

提示

始终在虚函数覆盖的声明中添加 `override` 说明符。首先，这能保证你在编写时没有在函数签名中犯任何错误。其次，也许更重要的是，它能保护你和你的团队，在基类函数签名发生变化时，不会忘记修改任何现有的函数覆盖。

有些人认为添加 `override` 关键字已经能让任何阅读你代码的人清楚地知道这是一个虚函数，因此无需再对虚函数覆盖应用 `virtual` 关键字。其他风格指南则坚持始终添加 `virtual`，因为这能更明显地表明它涉及一个虚函数。没有绝对正确的答案。在本书中，我们将 `virtual` 关键字的使用限制在基类函数中，并对派生类中的所有虚函数覆盖应用 `override` 说明符。但如果你觉得有帮助，也可以随意在函数覆盖中包含 `virtual` 关键字。

### 使用 final

有时你可能希望阻止成员函数在派生类中被覆盖。例如，这可能是因为你想限制派生类修改类接口行为的方式。你可以通过将函数指定为 `final` 来实现这一点。你可以像这样指定，来防止 `Carton` 类中的 `volume()` 函数被从 `Carton` 派生的类中的定义所覆盖：

```
class Carton : public Box
{
public:
double volume() const override final
{
// 函数体与之前相同...
}
// 类的详细信息与 Ex15_02 中相同...
};
```

在以 `Carton` 为基类的类中尝试覆盖 `volume()` 将导致编译器错误。这确保了只有 `Carton` 版本的函数可用于派生类对象。`override` 和 `final` 关键字的顺序无关紧要——因此 `override final` 和 `final override` 都是正确的——但两者都必须放在 `const` 或函数签名的任何其他部分之后。

注意

原则上，你可以声明一个既是 `virtual` 又是 `final` 的成员函数，即使它不覆盖任何基类成员。不过，这将是自相矛盾的。你添加 `virtual` 是为了允许函数覆盖，而你添加 `final` 是为了阻止它们。请注意，组合使用 `override` 和 `final` 并不矛盾。这只是表明你禁止对你正在覆盖的函数进行任何进一步的覆盖。

你也可以将整个类指定为 `final`，如下所示：

```
class Carton final : public Box
{
public:
double volume() const override
{
// 函数体与之前相同...
}
// 类的详细信息与 Ex15_02 中相同...
};
```

现在编译器将不允许 `Carton` 被用作基类。无法再从 `Carton` 类进行进一步的派生。请注意，这次在一个本身没有基类的类上使用 `final` 是完全合理的。然而，在一个 `final` 类中引入新的 `virtual` 函数（即不覆盖基类函数的虚函数）是没有意义的。

注意

`final` 和 `override` 不是关键字，因为将它们设为关键字可能会破坏在它们引入之前编写的代码。这意味着你可以在代码中将 `final` 和 `override` 用作变量名甚至类名。但这并不意味着你应该这样做；这只会造成混淆。

### 虚函数与类层次结构

如果你希望函数在使用基类指针调用时被视为虚函数，那么你必须在基类中将其声明为虚函数。你可以在基类中拥有任意数量的虚函数，但并非所有虚函数都需要在层次结构中最基础的基类中声明。这一点在图 15-3 中进行了说明。

![](img/326945_7_En_15_Fig3_HTML.png)

层次结构中虚函数的类图。volume 函数在所有类中都是虚函数，doThat 函数在 carton、crate 和 packet 类中是虚函数，而 doThis 函数在 ToughPack、BigPack 和 TinyPack 类中是虚函数。

图 15-3

层次结构中的虚函数

当你将一个函数在类中指定为虚函数时，该函数在所有直接或间接从该类派生的类中都是虚函数。在图 15-3 中从 `Box` 类派生的所有类都继承了 `volume()` 函数的虚特性，即使它们没有重复 `virtual` 关键字。你可以通过 `Box*` 类型的指针为这些类类型中的任何对象调用 `volume()`，因为该指针可以包含层次结构中任何类对象的地址。

`Crate` 类没有定义 `volume()`，因此对于 `Crate` 对象，将调用从 `Carton` 继承的版本。它作为虚函数被继承，因此可以多态地调用。

一个 `Carton*` 类型的指针 `carton` 也可以用来调用 `volume()`，但仅限于 `Carton` 类以及以 `Carton` 为基类的两个类（`Crate` 和 `Packet`）的对象。

`Carton` 类及其派生类也包含虚函数 `doThat()`。这个函数也可以使用 `Carton*` 类型的指针进行多态调用。当然，你不能使用 `Box*` 类型的指针为这些类调用 `doThat()`，因为 `Box` 类没有定义函数 `doThat()`。

类似地，可以使用 `ToughPack*` 类型的指针为 `ToughPack`、`BigPack` 和 `TinyPack` 类型的对象调用虚函数 `doThis()`。当然，同一个指针也可以用于为这些类类型的对象调用 `volume()` 函数。



### 访问说明符与虚函数

派生类中虚函数的访问说明符可以与基类中的说明符不同。当通过基类指针调用虚函数时，基类中的访问说明符决定了该函数是否可访问，而与所指向对象的类型无关。如果虚函数在基类中是 `public` 的，那么对于任何派生类，都可以通过指向基类的指针（或引用）调用它，无论派生类中的访问说明符是什么。我们可以通过修改之前的示例来演示这一点。修改 `Ex15_02` 中的 `ToughPack` 类定义，将 `volume()` 函数设为 `protected`，并在其声明中添加 `override` 关键字，以确保它确实覆盖了基类中的虚函数：

```
export class ToughPack : public Box
{
public:             // 可选：构造函数无论何种情况都作为 public 继承
using Box::Box;   // 继承 Box(length, width, height) 构造函数
protected:
// 计算 ToughPack 体积的函数，允许 13% 的包装余量
double volume() const override { return 0.87 * getLength() * getWidth() * getHeight(); }
};
```

`main()` 函数变化很小，只添加了一条被注释掉的语句：

```
// Ex15_03.cpp - 访问说明符与虚函数
import std;
import boxes;
int main()
{
Box box {20.0, 30.0, 40.0};
ToughPack hardcase {20.0, 30.0, 40.0};         // 派生类盒子 - 相同尺寸
Carton carton {20.0, 30.0, 40.0, "Plastic"};   // 另一个不同的派生类盒子
box.printVolume();                             // Box 的体积
hardcase.printVolume();                        // ToughPack 的体积
carton.printVolume();                          // Carton 的体积
std::println("");
// 取消下面语句的注释将导致错误
// std::println("hardcase volume is {}\n", hardcase.volume());
// 现在使用基类指针...
Box* base {&box};                              // 指向 Box 类型
std::println("box volume through base pointer is {}", base->volume());
base->printVolume();
base = &hardcase;                              // 指向 ToughPack 类型
std::println("hardcase volume through base pointer is {}", base->volume());
base->printVolume();
base = &carton;                                // 指向 Carton 类型
std::println("carton volume through base pointer is {}", base->volume());
base->printVolume();
}
```

毫不意外，这段代码在其他方面与上一个示例产生相同的输出。尽管 `volume()` 在 `ToughPack` 类中被声明为 `protected`，你仍然可以通过从 `Box` 类继承的 `printVolume()` 函数为 `hardcase` 对象调用它。你也可以通过指向基类的指针 `base` 直接调用它。但是，如果你取消注释使用 `hardcase` 对象直接调用 `volume()` 函数的语句，代码将无法编译。

这里的关键在于调用是动态解析还是静态解析。当你使用类对象时，调用由编译器静态确定。为 `ToughPack` 对象调用 `volume()` 会调用该类中定义的函数。由于 `volume()` 函数在 `ToughPack` 中是 `protected` 的，因此对 `hardcase` 对象的调用无法编译。所有其他调用都在程序执行时解析；它们是多态调用。在这种情况下，基类中虚函数的访问说明符会被所有派生类继承。这与派生类中的显式说明符无关；显式说明符仅影响静态解析的调用。

因此，访问说明符根据对象的*静态*类型决定函数是否可以被调用。其结果是，将函数覆盖的访问说明符改为比基类函数更严格的说明符在某种程度上是徒劳的。这种访问限制很容易通过使用指向基类的指针来绕过。`Ex15_03` 中 `ToughPack` 的 `printVolume()` 函数就展示了这一点。

提示

函数的访问说明符决定了你是否可以*调用*该函数；但它对于决定你是否可以*覆盖*它完全不起作用。其结果是，你可以*覆盖*给定基类的 `private virtual` *函数*。事实上，通常建议将虚函数声明为私有。

从某种意义上说，私有虚函数让你两全其美。一方面，该函数是私有的，意味着它不能从类外部调用。另一方面，该函数是虚函数，允许派生类覆盖并自定义其行为。换句话说，即使你实现了多态，你仍然可以完美控制这种 `private virtual` 成员函数在何时何地被调用。这个函数可以是更复杂算法中的单个步骤，一个只有在算法所有先前步骤都正确执行后才能执行的步骤。或者，它可能是一个只能在获取特定资源后才能调用的函数，例如在执行必要的线程同步之后。

其背后的基本思想与数据隐藏相同。你对成员的访问限制越多，就越容易确保它们不会被错误使用。一些经典的面向对象设计模式——最突出的是*模板方法*模式——最好使用 `private virtual` 函数来实现。这些模式对我们来说有点过于高级，无法在此详细讨论。只需理解访问说明符和覆盖是两个正交的概念，并始终牢记将虚函数声明为私有是一个可行的选择。



### 虚函数中的默认实参值

默认实参值是在编译时处理的，因此在虚函数参数中使用默认实参值时，可能会得到意想不到的结果。如果虚函数的基类声明包含默认实参值，并且你通过基类指针调用该函数，那么你始终会得到基类版本函数中的默认实参值。派生类版本函数中的任何默认实参值都不会生效。我们可以通过修改之前的示例来快速演示这一点，即在所有三个类的 `volume()` 函数中引入一个带有默认实参值的参数。将 `Box` 类中 `volume()` 函数的定义修改如下：

```
virtual double volume(int i=5) const
{
std::print("(Box argument = {})        ", i);
return m_length * m_width * m_height;
}
```

在 `Carton` 类中，应修改为：

```
double volume(int i = 50) const override
{
std::print("(Carton argument = {})     ", i);
return std::max(getLength() - 0.5, 0.0)
* std::max(getWidth() - 0.5, 0.0)
* std::max(getHeight() - 0.5, 0.0);
}
```

最后，在 `ToughPack` 类中，你可以如下定义 `volume()`，并再次将其设为 `public`：

```
public:
double volume(int i = 500) const override
{
std::print("(ToughPack argument = {})  ", i);
return 0.87 * getLength() * getWidth() * getHeight();
}
```

显然，此参数在此处除了演示默认值如何分配外，没有其他用途。

对类定义进行这些修改后，你可以使用上一个示例中的 `main()` 函数来测试默认参数值，在该函数中，取消注释直接为 `hardcase` 对象调用 `volume()` 成员的那一行。完整程序可在下载文件 `Ex15_04` 中找到。你将得到以下输出：

```
(Box argument = 5)        Box usable volume is 24000
(ToughPack argument = 5)  Box usable volume is 20880
(Carton argument = 5)     Box usable volume is 22722.375
(ToughPack argument = 500)  hardcase volume is 20880
(Box argument = 5)        box volume through base pointer is 24000
(Box argument = 5)        Box usable volume is 24000
(ToughPack argument = 5)  hardcase volume through base pointer is 20880
(ToughPack argument = 5)  Box usable volume is 20880
(Carton argument = 5)     carton volume through base pointer is 22722.375
(Carton argument = 5)     Box usable volume is 22722.375
```

除了一个调用外，每次调用 `volume()` 时，默认参数值都是为基类函数指定的值，即 `5`。例外情况是当你使用 `hardcase` 对象调用 `volume()` 时。这会被静态解析为 `ToughPack` 类中的 `volume()`，因此会使用 `ToughPack` 类中指定的默认参数值。所有其他调用都是动态解析的，因此即使执行函数的是派生类，也会应用基类中指定的默认参数值。

## 多态集合

当处理所谓的多态或异构对象集合（即包含不同动态类型对象的基类指针集合的别称）时，多态性变得特别有趣。集合的例子包括普通的 C 风格数组，以及标准库中更现代、更强大的 `std::array<>` 和 `std::vector<>` 模板。

我们将使用 `Ex15_03` 中的 `Box`、`Carton` 和 `ToughPack` 类以及一个修改后的 `main()` 函数来演示这一概念：

```
// Ex15_06.cpp - 智能指针的多态向量
import std;
import boxes;
int main()
{
// 注意：这种创建混合集合的首次尝试是个坏主意（对象切片！）
std::vector boxes;
boxes.push_back(Box{20.0, 30.0, 40.0});
boxes.push_back(ToughPack{20.0, 30.0, 40.0});
boxes.push_back(Carton{20.0, 30.0, 40.0, "plastic"});
for (const auto& box : boxes)
box.printVolume();
std::println("");
// 接下来，我们创建一个正确的多态向量：
std::vector> polymorphicBoxes;
polymorphicBoxes.push_back(std::make_unique(20.0, 30.0, 40.0));
polymorphicBoxes.push_back(std::make_unique(20.0, 30.0, 40.0));
polymorphicBoxes.push_back(std::make_unique(20.0, 30.0, 40.0, "plastic"));
for (const auto& box : polymorphicBoxes)
box->printVolume();
}
```

此示例的输出如下：

```
Box usable volume is 24000
Box usable volume is 24000
Box usable volume is 24000
Box usable volume is 24000
Box usable volume is 20880
Box usable volume is 22722.375
```

程序的第一部分展示了如何*不*创建多态集合。如果你按值将派生类对象赋值到基类对象的 `vector<>` 中，一如既往，会发生对象切片。也就是说，只有与基类对应的子对象被保留。该向量通常没有空间来存储完整的对象。对象的动态类型也会被转换为基类的类型。如果你想要多态性，你必须始终使用指针或引用。

对于程序第二部分中正确的多态向量，我们可以使用普通 `Box*` 指针的 `vector<>`——即类型为 `std::vector<Box*>` 的向量——并在其中存储指向动态分配的 `Box`、`ToughPack` 和 `Carton` 对象的指针。这样做的缺点是，我们必须记得在程序结束时 `delete` 这些 `Box` 对象。

你已经知道，标准库提供了所谓的智能指针来帮助解决这个问题。智能指针允许我们安全地使用指针，而无需一直担心删除对象的问题。

在 `polymorphicBoxes` 向量中，我们存储了类型为 `std::unique_ptr<Box>` 的元素，这些是指向 `Box` 对象的智能指针。这些元素可以存储 `Box` 或任何从 `Box` 派生的类对象的地址，因此这与您目前看到的原始指针完全类似。幸运的是，如输出所示，多态性在智能指针中仍然有效。当你在自由存储区创建对象时，智能指针仍然提供多态行为，同时消除了任何内存泄漏的可能性。

提示

要获得内存安全的多态对象集合，你可以在 `std::vector<>` 和 `array<>` 等容器中存储 `std::unique_ptr<>` 和 `shared_ptr<>` 等智能指针。



## 通过指针销毁对象

在处理派生类对象时，使用基类指针是非常常见的做法，因为这是利用虚函数的关键。如果使用指向自由存储区中对象的指针或智能指针，那么在销毁派生类对象时可能会出现问题。若为各个显示消息的 `Box` 类添加析构函数，就能看到这个问题。从 `Ex15_06` 的文件开始，为 `Box` 基类添加一个析构函数，使其在被调用时显示一条消息：

```
export class Box
{
public:
Box() : Box{ 1.0, 1.0, 1.0 } {}
Box(double l, double w, double h) : m_length {l}, m_width {w}, m_height {h} {}
~Box() { std::println("Box destructor called"); }
// Box 类的其余部分保持不变...
};
```

对 `ToughPack` 和 `Carton` 类也执行相同操作。即添加如下形式的析构函数：

```
~ToughPack() { std::println("ToughPack destructor called"); }
```

以及

```
~Carton() { std::println("Carton destructor called"); }
```

无需修改 `main()` 函数。完整程序位于代码下载中的 `Ex15_07`。其输出末尾包含以下十几行内容（在此之前看到的输出对应于各个 `Box` 元素被推入并切片到第一个 `vector<>` 中的过程；但这部分并非我们此处要分析的内容）：

```
...
Box usable volume is 24000
Box usable volume is 24000
Box usable volume is 20880
Box usable volume is 22722.375
Box destructor called
Box destructor called
Box destructor called
Box destructor called
Box destructor called
Box destructor called
```

显然，我们遇到了问题。所有六个对象都直接调用了相同的基类析构函数，尽管其中四个是派生类的对象。即使对于存储在多态向量中的对象也是如此。自然，这种行为的原因是析构函数像其他任何函数一样是静态解析而非动态解析的。为了确保为派生类调用正确的析构函数，我们需要对析构函数进行动态绑定。我们需要的是虚析构函数。

警告

你可能会认为，对于 `ToughPack` 或 `Carton` 这样的类对象，调用错误的析构函数没什么大不了的，因为它们的析构函数基本上是空的。这些派生类的析构函数并没有执行任何关键的清理任务，所以即使不被调用又有什么危害呢？事实是，C++ 标准明确规定，对指向派生类对象的基类指针应用 `delete` 会导致未定义行为，除非该基类具有虚析构函数。因此，虽然调用错误的析构函数看似无害，即使在程序执行期间，原则上也可能发生任何事情。如果幸运的话，它是良性的，不会发生坏事。但它同样可能导致内存泄漏，甚至使程序崩溃。

### 虚析构函数

为了确保始终为在自由存储区中分配的派生类对象调用正确的析构函数，你需要*虚类析构函数*。要在派生类中实现虚析构函数，只需在基类的析构函数声明中添加关键字 `virtual`。这向编译器发出信号，表明通过指针或引用参数进行的析构函数调用应具有动态绑定，因此将在运行时选择要调用的析构函数。这使得从基类派生的每个类中的析构函数都是虚的，尽管派生类析构函数具有不同的名称；为此目的，析构函数被视为特殊情况。

你可以通过在 `Ex15_07` 的 `Box` 类的析构函数声明中添加 `virtual` 关键字来观察这种效果：

```
export class Box
{
public:
Box() : Box{ 1.0, 1.0, 1.0 } {}
Box(double l, double w, double h) : m_length {l}, m_width {w}, m_height {h} {}
virtual ~Box() { std::println("Box destructor called"); }
// Box 类的其余部分保持不变...
};
```

由于声明了虚基类析构函数，所有派生类的析构函数将自动成为虚函数。如果再次运行该示例，输出将证实这一点：

```
...
Box usable volume is 24000
Box usable volume is 24000
Box usable volume is 20880
Box usable volume is 22722.375
Box destructor called
ToughPack destructor called
Box destructor called
Carton destructor called
Box destructor called
Box destructor called
Box destructor called
Box destructor called
```

如果不是为了说明而添加了输出消息，`~Box()` 析构函数的主体本应是一个空的 `{}` 块。不过，我们建议你使用 `default` 关键字声明析构函数，而不是使用这样的空块。这使得默认实现的使用更加明显。对于我们的 `Box` 类，你应该这样写：

```
virtual ~Box() = default;
```

`default` 关键字可用于编译器通常会为你生成的所有成员。这包括析构函数，但也包括构造函数和赋值运算符（如你之前所见）。请注意，编译器生成的析构函数永远不会是虚函数，除非你显式声明它们为虚函数。

提示

当预期（甚至只是可能）进行多态使用时，你的类必须具有虚析构函数，以确保你的对象始终被正确销毁。这意味着一旦一个类至少有一个虚成员函数，其析构函数也应该是虚的——无论是由于在其自身定义中显式使用 `virtual` 说明符，还是由于基类中的虚析构函数而隐式实现。

（唯一不需要遵循此准则的情况是当非虚析构函数为 `protected` 时，但这是一种相当特殊的情况。）

提示

定义派生类时，你可以向析构函数添加 `override`。如果至少没有一个基类具有虚析构函数，这将引发编译器错误。实际上，你甚至可以仅为了强制基类的析构函数是（并且永远保持）虚函数，而添加带有 `override` 说明符的默认析构函数。例如，对于 `Carton` 类，这样的定义如下所示：

`~Carton() override = default; // 如果 ~Box() 不是虚函数则报错`



## 类对象指针之间的转换

你可以将派生类指针隐式转换为基类指针，这种转换对直接基类和间接基类都适用。例如，我们先定义一个指向 `Carton` 对象的智能指针：

```
auto* carton{ new Carton{ 30, 40, 10 } };  // 通常应使用智能指针...
```

你可以将嵌入在此智能指针中的指针隐式转换为指向 `Box` 的指针，`Box` 是 `Carton` 的直接基类：

```
Box* box_pointer{ carton };
```

结果得到一个指向 `Box` 的指针，该指针被初始化为指向新的 `Carton` 对象。从示例 `Ex15_05` 和 `Ex15_06` 可知，这种多态形式同样适用于引用和智能指针。例如，可以通过以下方式从 `carton` 获取对 `Box` 的引用：

```
Box& box_reference{ *carton };
```

注意

通常，本节讨论的关于指针的所有内容同样适用于引用。不过，我们不会每次都明确重复这一点，也不会总是给出引用的类似示例。

接下来，我们看看如何将派生类类型的指针转换为间接基类的指针。假设你定义了一个以 `Carton` 为 `public` 基类的 `CerealPack` 类。`Box` 是 `Carton` 的直接基类，因此也是 `CerealPack` 的间接基类。因此，你可以编写以下代码：

```
CerealPack cerealPack{ 30, 40, 10, "carton" };
Box* box {&cerealPack};                     // 隐式转换为指向基类的指针
```

该语句将 `&cerealPack` 的地址从 `CerealPack` 指针类型转换为 `Box` 指针类型。如果 `Box` 类不可访问，则此转换不合法。你也可以使用 `static_cast<>()` 运算符显式指定类型转换，但这不是必需的：

```
Box* box {static_cast(&cerealPack)};  // 显式转换为指向基类的指针
```

将派生类指针转换为基类指针类型的结果，是指向目标类型子对象的指针。在思考类类型指针的转换时，很容易感到困惑。请记住，指向类类型的指针只能指向该类型的对象或派生类类型的对象，反之则不行。具体来说，`Carton*` 类型的指针可以包含 `Carton` 类型对象（可能是 `CerealPack` 对象的子对象）或 `CerealPack` 类型对象的地址。它不能包含 `Box` 类型对象的地址，因为 `CerealPack` 对象是一种特化的 `Carton`，而 `Box` 对象则不是。图 15-4 展示了指向 `Box`、`Carton` 和 `CerealPack` 对象的指针之间的可能性。

![](img/326945_7_En_15_Fig4_HTML.png)

一个用于指针转换的类图。CerealPack 类对象包含 carton 对象，而 carton 对象又包含 box 对象。指针被转换为直接基类（即 carton 对象），指针也被转换为间接基类（即 box 对象）。

图 15-4

在类层次结构中向上转换指针

尽管我们到目前为止讨论了在类层次结构中向上转换指针，但有时也可以进行反向转换。将指针从基类向下转换为派生类则有所不同；转换是否成功取决于基类指针所指向对象的类型。要使从基类指针（如 `box`）到派生类指针（如 `carton`）的静态转换合法，基类指针必须指向 `Carton` 对象中的 `Box` 子对象。如果不是这种情况，转换的结果是未定义的。换句话说，将会发生糟糕的事情。

图 15-5 展示了从包含 `Carton` 对象地址的指针 `box` 进行的静态转换。转换为 `Carton*` 类型是可行的，因为对象本身就是 `Carton` 类型。另一方面，转换为 `CerealPack*` 类型的结果是未定义的，因为不存在这种类型的对象。

![](img/326945_7_En_15_Fig5_HTML.png)

一个用于指针转换的类图。该类包含带有 box 对象的 carton 对象。指针被转换为直接基类，即类层次结构中的 box 对象。

图 15-5

在类层次结构中向下转换指针

如果你对静态转换的合法性有任何疑问，就不应使用它。尝试在类层次结构中向下转换指针是否成功，取决于指针是否包含目标类型对象的地址。静态转换不会检查这一点，因此如果你在不确定指针指向什么的情况下尝试进行转换，将面临未定义结果的风险。因此，当你想在层次结构中向下转换时，需要采用不同的方式——一种可以在运行时检查转换是否有效的方式。

## 动态转换

*动态转换*是在运行时执行的转换。`dynamic_cast<>()` 运算符执行动态转换。你只能将此运算符应用于多态类类型的指针和引用，即包含至少一个虚函数的类类型。原因是只有指向多态类类型的指针才包含 `dynamic_cast<>()` 运算符检查转换有效性所需的信息。该运算符专门用于在层次结构中的类类型之间转换指针或引用。当然，你要转换的类型必须是同一类层次结构中的类的指针或引用。你不能将 `dynamic_cast<>()` 用于其他任何用途。我们将首先讨论动态转换指针。



### 动态转换指针

动态转换有两种类型。第一种是“沿层级向下转换”，即从指向直接或间接基类型的指针转换为指向派生类型的指针。这被称为*向下转换*。第二种可能性是跨层级转换，这被称为*交叉转换*。图 15-6 展示了这两种情况。

![](img/326945_7_En_15_Fig6_HTML.png)

一个类图。类 CerealPack 公有继承自 Carton 和 FoodContainer，其中 Carton 公有继承自 Box。从指向 Box 类型的指针到指向 FoodContainer 类型的指针是交叉转换，而到指向 Carton 类型的指针是向下转换。

图 15-6

向下转换与交叉转换

对于一个类型为 `Box*`、包含 `CerealPack` 对象地址的指针 `box`，你可以编写如图 15-6 所示的向下转换，如下所示：

```
Carton* carton {dynamic_cast<Carton*>(box)};
```

`dynamic_cast<>()` 运算符的写法与 `static_cast<>()` 运算符相同。目标类型放在 `dynamic_cast` 后的尖括号中，而要转换为新类型的表达式放在圆括号中。要使此转换合法，`Box` 和 `Carton` 类必须包含虚函数，无论是声明的还是继承的成员。要使上述转换生效，`box` 必须指向 `Carton` 对象或 `CerealPack` 对象，因为只有这些类型的对象才包含 `Carton` 子对象。如果转换不成功，指针 `carton` 将被设置为 `nullptr`。

图 15-6 中的交叉转换可以编写如下：

```
FoodContainer* foodContainer {dynamic_cast<FoodContainer*>(box)};
```

与之前的情况一样，`FoodContainer` 类和 `Box` 类都必须是多态的，转换才能合法。只有当 `box` 包含 `CerealPack` 对象的地址时，转换才能成功，因为这是唯一包含 `FoodContainer` 对象且可以通过 `Box*` 类型指针引用的类型。同样，如果转换不成功，`nullptr` 将被存储在 `foodContainer` 中。

使用 `dynamic_cast<>()` 沿类层级向下转换可能会失败，但与静态转换不同，结果将是 `nullptr` 而不仅仅是“未定义”。这为你如何使用它提供了线索。假设你有一个由指向 `Box` 的指针指向的某种对象，并且你想调用 `Carton` 类的非虚成员函数。基类指针只允许你调用派生类的虚成员函数，但 `dynamic_cast<>()` 运算符可以让你调用非虚函数。如果 `surface()` 是 `Carton` 类的非虚成员函数，你可以通过以下语句调用它：

```
dynamic_cast<Carton*>(box)->surface();
```

这显然是有风险的，实际上并不比使用 `static_cast<>()` 好多少。你需要确保 `box` 指向一个 `Carton` 对象，或者指向一个以 `Carton` 类为基类的类的对象。如果不是这样，`dynamic_cast<>()` 运算符返回 `nullptr`，调用的结果再次变得未定义。为了解决这个问题，你可以使用 `dynamic_cast<>()` 运算符来确定你打算做的事情是否有效。示例如下：

```
Carton* carton {dynamic_cast<Carton*>(box)};
if (carton)
  carton->surface();
```

因为你通常只需要在 `if` 语句的 `if` 分支中使用 `carton` 变量，所以将 `dynamic_cast<>` 移到 `if` 语句的条件中是很常见的做法：

```
if (Carton* carton {dynamic_cast<Carton*>(box)})
  carton->surface();
```

这样可行，因为任何变量定义也是一个表达式，其计算结果为新定义变量的值，在我们的示例中即为 `carton` 的值。

事实上，编码规范通常建议像这样缩小 `carton` 变量的作用域，因为这可以防止在代码后续部分意外使用 `nullptr`。也就是说，如果在 `if` 语句的条件内部定义，变量仅存在于该 `if` 语句的作用域内。（不过，你仍然可以在 `if`-`else` 语句的 `else` 分支中使用这样的变量。）在 `if` 语句之后，它就不再存在了。

请注意，如果你愿意，你也可以通过将局部变量定义与 `nullptr` 检查分开，使 `nullptr` 检查更加明确，如下所示（关于 `if (`*初始化*`; `*条件*`)` 语法，请参考第 4 章）：

```
if (Carton* carton {dynamic_cast<Carton*>(box)}; carton != nullptr)
  carton->surface();
```

无论哪种方式，只有当转换结果不为 `nullptr` 时，你才会调用 `surface()` 成员函数。

警告

一个常见的错误是过于频繁地使用动态转换，尤其是在多态更合适的情况下。如果你在任何时候发现以下形式的代码，请知道你可能需要重新考虑类设计：

```
Base* base = ...;    // 从一个指向 Base 的指针开始
// 在 if-else 语句链中动态转换为任意数量的派生类型
if (auto derived1 = dynamic_cast<Derived1*>(base); derived1 != nullptr)
  derived1->DoThis();
else if (auto derived2 = dynamic_cast<Derived2*>(base); derived2 != nullptr)
  derived2->do_this();
...
else if (auto derivedN = dynamic_cast<DerivedN*>(base); derivedN != nullptr)
  derivedN->doThat();
```

通常情况下，此类代码应替换为基于多态的解决方案。在我们虚构的示例中，你可能应该在 `Base` 类中创建一个名为 `doThisOrThat()` 的函数，并在任何需要不同实现的派生类中重写它。然后整个代码块就简化为：

```
Base* base = ...;    // 从一个指向 Base 的指针开始
base->doThisOrThat();
```

这不仅更短，而且如果在某个时候添加了另一个从 `Base` 派生的 `DerivedX` 类，它仍然可以正常工作。这正是多态的力量。你的代码不需要知道所有可能的派生类，无论是现在还是将来。它只需要知道基类的接口。任何使用动态转换来模拟这种机制的尝试都注定是次优的。

虽然我们之前的例子显然是虚构的，但不幸的是，我们在实际代码中确实经常看到这种模式出现。因此，我们建议你对此非常谨慎！

我们有时遇到的与 `dynamic_cast` 误用相关的另一个症状（尽管频率较低）是对 `this` 指针进行动态转换。这种不明智的代码可能看起来像这样：

```
void Base::DoSomething()
{
  if (dynamic_cast<Derived*>(this))    // 永远不要这样做！
  {
    /* 改为执行其他操作... */
    return;
  }
  ...
}
```

这里正确的解决方案是使 `DoSomething()` 函数成为虚函数，并在 `Derived` 中重写它。向下转换 `this` 指针从来都不是一个好主意，所以请永远不要这样做！基类的代码无权引用派生类。这种模式的任何变体都应替换为多态的应用。

提示

通常，利用多态可能涉及你将一个函数拆分为多个函数，然后你可以重写其中一些函数。如果你感兴趣，这再次与前面提到的*模板方法*设计模式有关。你可以在网上或关于设计模式的书籍中找到更多信息。



### 动态转换与 const

与 `static_cast<>()` 一样，你不能使用 `dynamic_cast<>()` 移除 `const` 限定。如果你要转换的指针类型是 `const`，那么目标指针类型也必须是 `const`。如果你想从 `const` 指针转换为非 `const` 指针，必须首先使用 `const_cast<>()` 运算符将其转换为与原始类型相同的非 `const` 指针。不过请记住，通常不推荐使用 `const_cast<>()`。大多数情况下，你只能使用 `const` 指针或引用是有充分理由的，这意味着绕过 `const` 限定使用 `const_cast<>` 可能会导致意外或不一致的状态。

## 调用虚函数的基类版本

你已经知道，通过指向派生类对象的指针或引用调用虚函数的派生类版本很容易——这种调用是动态进行的。但是，当你实际上想为派生类对象调用基类函数时，应该怎么做呢？

如果你在派生类中覆盖了虚基类函数，通常会发此后者是前者的轻微变体。本章一直在使用的 `ToughPack` 类的 `volume()` 函数就是一个很好的例子：

```
// 计算 ToughPack 体积的函数，允许 13% 的包装空间
double volume() const override { return 0.87 * getLength() * getWidth() * getHeight(); }
```

显然，这个 `return` 语句中的 `getLength() * getWidth() * getHeight()` 部分正是基类 `Box` 中计算 `volume()` 所用的公式。在这种情况下，你需要重新输入的代码量有限，但情况并非总是如此。如果能直接调用该函数的基类版本，效果会好得多。

在我们的示例中，一个看似合理的初步尝试可能是这样的：

```
double volume() const override { return 0.87 * volume(); }  // 无限递归！
```

然而，如果你这样写，`volume()` 覆盖函数只是在调用自身，而自身又会再次调用自身，如此循环往复……你明白了吧；这会导致我们在第 8 章中提到的无限递归，从而导致程序崩溃（如果你的编译器没有直接拒绝这段代码的话）。解决方案是明确指示编译器调用函数的基类版本（包含此修改的 `ToughPack.cppm` 可在 `Ex15_08` 中找到）：

```
double volume() const override { return 0.87 * Box::volume(); }
```

像这样在函数覆盖内部调用基类版本是很常见的。不过，在某些罕见情况下，你可能也想在其他地方做类似的事情。`Box` 类提供了一个机会，让我们看看为什么可能需要这样的调用。计算 `Carton` 或 `ToughPack` 对象的体积损失可能很有用；一种方法是计算基类和派生类 `volume()` 函数返回的体积之差。你可以通过使用类名限定来强制静态调用基类的虚函数。假设你有一个按如下方式定义的指针 `box`：

```
Carton carton {40.0, 30.0, 20.0};
Box* box {&carton};
```

你可以用以下语句计算 `Carton` 对象的总体积损失（另请参阅 `Ex15_08`）：

```
double difference{ box->Box::volume() - box->volume() };
```

表达式 `box->Box::volume()` 调用了 `volume()` 函数的基类版本。类名与作用域解析运算符一起，标识了一个特定的 `volume()` 函数，因此这将是一个在编译时解析的静态调用。

你不能使用类名限定符来强制在通过基类指针的调用中选择特定的派生类函数。表达式 `box->Carton::volume()` 无法编译，因为 `Carton::volume()` 不是 `Box` 类的成员。通过指针调用函数，要么是对指针类类型的成员函数进行静态调用，要么是对虚函数进行动态调用。

通过派生类对象调用虚函数的基类版本可以类似地进行。你可以用以下语句计算 `carton` 对象的体积损失：

```
double difference{ carton.Box::volume() - carton.volume() };
```



## 从构造函数或析构函数中调用虚函数

`Ex15_09` 演示了从构造函数和析构函数内部调用虚函数时会发生什么。一如既往，我们从 `Box` 类开始，在其相关成员中包含必要的调试语句：

```
// Box.cppm
export module boxes:box;
import std;
export class Box
{
public:
Box(double length, double width, double height)
: m_length {length}, m_width {width}, m_height {height}
{
std::println("Box constructor called for a Box of volume {}", volume());
}
virtual ~Box()
{
std::println("Box destructor called for a Box of volume {}", volume());
}
// 计算 Box 体积的函数
virtual double volume() const { return m_length * m_width * m_height; }
void printVolume() const
{
std::println("The volume from inside Box::printVolume() is {}", volume());
}
private:
double m_length, m_width, m_height;
};
```

我们还需要一个派生类，它重写了 `Box::volume()`：

```
export module boxes:tough_pack;
import std;
import :box;
export class ToughPack : public Box
{
public:
ToughPack(double length, double width, double height)
: Box{length, width, height}
{
std::println("ToughPack constructor called for a Box of volume {}", volume());
}
~ToughPack() override
{
std::println("ToughPack destructor called for a Box of volume {}", volume());
}
// 计算 ToughPack 体积的函数，允许 13% 的包装空间
double volume() const override { return 0.87 * Box::volume(); }
};
```

`boxes` 的主模块接口文件一如既往地简单：

```
export module boxes;
export import :box;
export import :tough_pack;
```

在这个例子中，主程序也同样简单。它所做的只是创建一个派生类 `ToughPack` 的实例，然后显示其体积：

```
// Ex15_09.cpp - 从构造函数和析构函数中调用虚函数
import boxes;
int main()
{
ToughPack toughPack{1.0, 2.0, 3.0};
toughPack.printVolume();   // 应打印体积，等于 1x2x3 的 87%，即 5.22
}
```

这是生成的输出：

```
Box constructor called for a Box of volume 6
ToughPack constructor called for a Box of volume 5.22
The volume from inside Box::printVolume() is 5.22
ToughPack destructor called for a Box of volume 5.22
Box destructor called for a Box of volume 6
```

首先关注此输出的中间一行，它是 `toughPack.printVolume()` 函数调用的结果。`ToughPack` 重写了 `volume()`，因此如果你在 `ToughPack` 对象上调用 `volume()`，你会期望使用 `ToughPack` 的版本，即使这个调用源自基类函数（如 `Box::printVolume()`）内部。输出清楚地表明这正是所发生的情况。`Box::printVolume()` 打印出的体积为 `0.87 * 1 * 2 * 3`，即 `5.22`，符合预期。

现在，让我们看看如果你不是从常规的基类成员函数（如 `printVolume()`）中调用 `volume()`，而是从基类构造函数中调用它，会发生什么。输出中的第一行显示 `volume()` 返回了 `6`。因此，很明显调用的是 `Box` 的原始函数，而不是 `ToughPack` 的重写版本！这是为什么呢？你从上一章会回想起，当构造一个对象时，其所有子对象都会首先被构造，包括其所有基类的子对象。在初始化这样一个子对象时——例如，我们 `ToughPack` 的 `Box` 子对象——派生类的对象最多只会被部分初始化。通常，在子对象尚未完全初始化时调用其成员函数是极其危险的。这就是为什么构造函数内部的所有函数调用，包括虚成员函数的调用，总是被静态解析的原因。

相反，当销毁一个对象时，其所有子对象会按照与构造时相反的顺序被销毁。因此，当基类子对象的析构函数被调用时，派生类已经被部分销毁了。因此，调用这个派生对象的成员同样是个坏主意。所以，析构函数中的所有函数调用也会被静态解析。

警告

从构造函数或析构函数内部进行的虚函数调用总是被静态解析。如果在极少数情况下，你确实需要在初始化期间进行多态调用，你应该在一个 `init()` 成员函数（通常它本身也是虚函数）中进行，然后在对象构造*完成之后*再调用它。这被称为*初始化期间的动态绑定*惯用法。

## 多态函数调用如何工作

如你所知，天下没有免费的午餐，这也适用于多态性。你以两种方式为多态性付出代价：它需要更多内存，并且虚函数调用会导致额外的运行时开销。这些后果源于虚函数调用在实际中的典型实现方式。幸运的是，这两种成本大多微乎其微，通常可以忽略不计。

例如，假设有两个类 `A` 和 `B`，它们包含相同的成员变量，但 `A` 包含虚函数，而 `B` 的所有函数都是非虚的。在这种情况下，类型 `A` 的对象比类型 `B` 的对象需要更多内存。

注意

你可以创建一个包含这两个类对象的简单程序，并使用 `sizeof` 运算符来查看带有和不带有虚函数的对象在内存占用上的差异。

内存增加的原因是，当你创建一个多态类类型的对象时，该对象中会创建一个特殊的指针。这个指针用于调用对象中的任何虚函数。该特殊指针指向一个为该类创建的函数指针表。这个表通常被称为 *vtable* 或*虚函数表*，表中为类中的每个虚函数都包含一个条目。图 15-7 对此进行了说明。

![](img/326945_7_En_15_Fig7_HTML.png)

类对象的示意图。每个具有虚函数的类的对象，除了数据成员外，还包含一个指向类 vtable 的指针。vtable 由虚函数指针组成，例如 doThis、doThat、doMore 和 doLess。

图 15-7

多态函数调用的工作原理

当通过指向基类对象的指针调用函数时，会发生以下事件序列：

1.  使用被指向对象中的 vtable 指针来找到该类的 vtable 的起始位置。

2.  在 vtable 中找到要调用的函数的条目，通常通过使用偏移量来实现。

3.  通过 vtable 中的函数指针间接调用该函数。这种间接调用比直接调用非虚函数稍慢，因此每次虚函数调用都会带来一些开销。

然而，这一点有时会被忽略，调用虚函数的开销很小，不应引起你的担忧。每个对象多出几个字节，以及略微慢一点的函数调用，是为多态性提供的强大功能和灵活性所付出的微小代价。这个解释只是为了让你知道为什么具有虚函数的对象的大小比没有虚函数的等效对象要大。

提示

唯一需要认真考虑虚函数表指针的内存开销是否值得的情况是，当你必须同时管理大量相应类型的对象时。假设你有一个 `Point3D` 类，它表示三维空间中的一个点。如果你的程序处理数百万甚至数亿个这样的点——例如，微软的 Kinect 每秒产生多达 900 万个点——那么避免在 `Point3D` 中使用虚函数可以为你节省大量内存。不过，对于大多数对象来说，虚函数表指针的成本只是微乎其微的，并且完全值得其带来的好处。



## 确定动态类型

假设你有一个指向多态类（即至少包含一个虚函数的类）对象的引用。那么，你可以使用 `typeid()` 运算符来确定该对象的动态类型。这个标准运算符返回一个对 `std::type_info` 对象的引用，该对象封装了其操作数的实际类型。与 `sizeof` 运算符类似，`typeid()` 运算符的操作数可以是一个表达式，也可以是一个类型。具体来说，`typeid()` 运算符的语义大致如下：

*   如果其操作数是一个类型，`typeid()` 会求值为一个表示该类型的 `type_info` 对象的引用。
*   如果其操作数是任何求值为多态类型引用的表达式，则该表达式会被*求值*，并且运算符会返回该求值结果所引用值的*动态类型*。
*   如果其操作数是任何其他表达式，则该表达式*不会被求值*，结果将是该表达式的*静态类型*。

我们之所以向你介绍这个更高级的运算符，是因为 `typeid()` 可以成为一个有用的学习或调试辅助工具。它使你能够轻松检查各种表达式的类型，或者观察对象的静态类型和动态类型之间的差异。

让我们创建一个程序来看看这个运算符的实际应用。我们将再次使用 `Ex15_06` 中的 `Box` 和 `Carton` 类。当然，现在你知道任何基类都应该有一个虚析构函数，所以我们自然为 `Box` 类提供了一个默认的虚析构函数。但这个微小的改动在这个例子中并不那么重要。在这里，我们将使用 `Box` 类来说明 `typeid()` 在多态类上的行为。

注意

要使用 `typeid()` 运算符，你必须始终先从标准库中导入 `<typeinfo>` 模块（要么显式导入，要么通过 `import std;` 导入）。这使得 `std::``type_info` 类可用，该类正是该运算符返回的对象的类型。请注意，类型的名称中有一个下划线，而模块的名称中没有。真是令人费解！

```
// Ex15_10.cpp - 使用 typeid() 运算符
import std;
import boxes;
// 定义简单的非多态基类和派生类：
class NonPolyBase {};
class NonPolyDerived : public NonPolyBase {};
Box& getSomeBox();              // 返回多态类型引用的函数
NonPolyBase& getSomeNonPoly();  // 返回非多态类型引用的函数
int main()
{
// 第一部分：对类型使用 typeid() 以及 == 运算符
std::println("类型 double 的名称为 {}", typeid(double).name());
std::println("1 是{}", typeid(1) == typeid(int)? "一个 int" : "不是 int");
// 第二部分：对多态引用使用 typeid()
Carton carton{ 1, 2, 3, "paperboard" };
Box& boxReference = carton;
std::println("carton 的类型是 {}", typeid(carton).name());
std::println("boxReference 的类型是 {}", typeid(boxReference).name());
std::println("它们{}相等", typeid(carton) == typeid(boxReference) ? "" : "不");
// 第三部分：对多态指针使用 typeid()
Box* boxPointer = &carton;
std::println("&carton 的类型是 {}", typeid(&carton).name());
std::println("boxPointer 的类型是 {}", typeid(boxPointer).name());
std::println("*boxPointer 的类型是 {}", typeid(*boxPointer).name());
// 第四部分：对非多态类使用 typeid()
NonPolyDerived derived;
NonPolyBase& baseRef = derived;
std::println("baseRef 的类型是 {}", typeid(baseRef).name());
// 第五部分：对表达式使用 typeid()
const auto& type_info1 = typeid(getSomeBox());       // 函数调用被求值
const auto& type_info2 = typeid(getSomeNonPoly());   // 函数调用未被求值
std::println("getSomeBox() 的类型是 {}", type_info1.name());
std::println("getSomeNonPoly() 的类型是 {}", type_info2.name());
}
Box& getSomeBox()
{
std::println("getSomeBox() 被调用...");
static Carton carton{ 2, 3, 5, "duplex" };
return carton;
}
NonPolyBase& getSomeNonPoly()
{
std::println("getSomeNonPoly() 被调用...");
static NonPolyDerived derived;
return derived;
}
```

该程序的一个可能输出如下所示：

```
类型 double 的名称为 double
1 是一个 int
carton 的类型是 class Carton
boxReference 的类型是 class Carton
它们相等
&carton 的类型是 class Carton *
boxPointer 的类型是 class Box *
*boxPointer 的类型是 class Carton
baseRef 的类型是 class NonPolyBase
getSomeBox() 被调用...
getSomeBox() 的类型是 class Carton
getSomeNonPoly() 的类型是 class NonPolyBase
```

如果你的结果看起来不同，请不要惊慌。`type_info` 的 `name()` 成员函数返回的名称并不总是那么易于人类阅读。对于某些编译器，返回的类型名称是*修饰名*，这是编译器内部使用的名称。如果是这种情况，你的结果可能看起来更像这样：

```
类型 double 的名称为 d
1 是一个 int
carton 的类型是 6Carton
boxReference 的类型是 6Carton
它们相等
&carton 的类型是 P6Carton
boxPointer 的类型是 P3Box
*boxPointer 的类型是 6Carton
baseRef 的类型是 11NonPolyBase
getSomeBox() 被调用...
getSomeBox() 的类型是 6Carton
getSomeNonPoly() 的类型是 11NonPolyBase
```

你可以查阅编译器的文档，了解如何解释这些名称，或者甚至如何将它们转换为人类可读的格式。通常，修饰名本身应该已经包含了足够的信息，供你理解本讨论。

`Ex15_10` 测试程序由五个部分组成，每个部分都说明了使用 `typeid()` 运算符的一个特定方面。我们将逐一讨论它们。

在第一部分中，我们将 `typeid()` 应用于一个硬编码的类型名称。就其本身而言，这并不那么有趣，至少在你将得到的 `type_info` 与将 `typeid()` 应用于实际值或表达式的结果进行比较之前是这样，如 `main()` 中的第二条语句所示。请注意，编译器不会对类型名称执行任何隐式转换。也就是说，`typeid(1) == int` 不是合法的 C++；你必须显式地应用 `typeid()` 运算符，如 `typeid(1) == typeid(int)`。



程序的第二部分演示了 `typeid()` 确实可用于确定多态类型对象的动态类型——这正是本节的主题。尽管 `boxReference` 变量的静态类型是 `Box&`，但程序的输出应反映出 `typeid()` 正确判断出了对象的动态类型：`Carton`。

程序的第三部分向你展示，`typeid()` 在处理指针时与处理引用的方式并不完全相同。尽管 `boxPointer` 指向一个 `Carton` 对象，但 `typeid(boxPointer)` 的结果并不代表 `Carton*`；相反，它仅仅反映了 `boxPointer` 的静态类型：`Box*`。要确定指针所指向对象的动态类型，你必须先解引用该指针。`typeid(*boxPointer)` 的结果表明这确实可行。

程序的第四部分说明，无法确定非多态类型对象的动态类型。为了测试这一点，我们快速定义了两个简单的类 `NonPolyBase` 和 `NonPolyDerived`，它们都是平凡的非多态类。尽管 `baseRef` 是一个指向动态类型为 `NonPolyDerived` 对象的引用，但 `typeid(baseRef)` 求值结果却是表达式的静态类型，即 `NonPolyBase`。如果你将 `NonPolyBase` 变成一个多态类，例如通过添加一个默认的虚析构函数，就能看到区别：

```
class NonPolyBase { public: virtual ~NonPolyBase() = default; };
```

如果你随后再次运行程序，输出应显示 `typeid(baseRef)` 现在解析为 `NonPolyDerived` 类型的 `type_info` 值。

注意

要确定对象的动态类型，`typeid()` 运算符需要所谓的运行时类型信息（简称 RTTI），通常通过对象的虚函数表（vtable）访问。^(⁵⁸) 因为只有多态类型的对象包含虚函数表引用，所以 `typeid()` 只能确定多态类型对象的动态类型。（顺便提一下，这也是 `dynamic_cast<>` 仅适用于多态类型的原因。）

在第五部分也是最后一部分中，你将了解到，当且仅当传递给 `typeid()` 作为操作数的表达式具有多态类型时，该表达式才会被求值；从程序的输出中，你应该能够看到 `getSomeBox()` 被调用了，但 `getSomeNonPoly()` 没有被调用。从某种程度上说，这是合乎逻辑的。在前一种情况下，`typeid()` 需要确定动态类型，因为 `getSomeBox()` 求值结果是对多态类型的引用。如果不执行该函数，编译器就无法确定其结果的动态类型。另一方面，`getSomeNonPoly()` 函数求值结果是对非多态类型的引用。在这种情况下，`typeid()` 运算符只需要静态类型，而编译器在编译时仅通过查看函数的返回类型就能知道这一点。

警告

由于 `typeid()` 的这种行为可能有些不可预测——有时其操作数会被求值，有时则不会^(⁵⁹)——我们建议你永远不要在 `typeid()` 的操作数中包含函数调用。如果你只将此运算符应用于变量名或类型，就能避免任何令人不快的意外。

## 纯虚函数

在某些情况下，需要一个基类，它派生出一系列子类，并且基类中有一个虚函数在每个派生类中都被重新定义，但该函数在基类中却没有有意义的定义。例如，你可以定义一个基类 `Shape`，从中派生出定义特定形状的类，如 `Circle`、`Ellipse`、`Rectangle`、`Hexagon` 等。`Shape` 类可以包含一个名为 `area()` 的虚函数，你可以为派生类对象调用它来计算特定形状的面积。然而，`Shape` 类本身不可能提供一个有意义的 `area()` 函数实现，一个能同时适用于 `Circle` 和 `Rectangle` 的实现。这就是*纯虚函数*的用武之地。

纯虚函数的目的是使函数的派生类版本能够被多态地调用。要声明一个纯虚函数（而不是一个有定义的“普通”虚函数），你使用相同的语法，但在类内部的声明中添加 `= 0`。

如果所有这些抽象术语听起来令人困惑，你可以通过查看我们刚刚提到的定义 `Shape` 类的具体示例，来了解如何声明一个纯虚函数：

```
// 形状的通用基类
class Shape
{
public:
Shape(const Point& position) : m_position {position} {}
virtual ~Shape() = default; // 记住：基类始终使用虚析构函数！
virtual double area() const = 0;       // 纯虚函数，用于计算形状的面积
virtual void scale(double factor) = 0; // 纯虚函数，用于缩放形状
// 常规虚函数，用于移动形状
virtual void move(const Point& position) { m_position = position; };
private:
Point m_position;          // 形状的位置
};
```

`Shape` 类包含一个 `Point` 类型（这是另一个类类型）的成员变量，用于存储形状的位置。它是一个基类成员，因为每个形状都必须有一个位置，并且 `Shape` 构造函数会初始化它。`area()` 和 `scale()` 函数是虚函数，因为它们用 `virtual` 关键字限定，并且它们是纯虚函数，因为参数列表后面的 `= 0` 指定了这些函数在此类中没有定义。

一个包含至少一个纯虚函数的类被称为*抽象类*。`Shape` 类包含两个纯虚函数——`area()` 和 `scale()`——所以它绝对是一个抽象类。让我们进一步看看这究竟意味着什么。



### 抽象类

尽管 `Shape` 类拥有成员变量、构造函数，甚至包含一个已实现的成员函数，但它仍然是对对象的不完整描述，因为 `area()` 和 `scale()` 函数并未定义。因此，你不允许创建 `Shape` 类的实例；该类纯粹是为了从中派生其他类而存在。由于无法创建抽象类的对象，你也不能将其按值传递给函数；`Shape` 类型的参数将无法通过编译。同样，你也不能从函数中按值返回一个 `Shape` 对象。然而，指向抽象类的指针或引用可以用作参数或返回类型，因此 `Shape*` 和 `Shape&` 这类类型在这些场景下是可行的。这一点对于实现派生类对象的多态行为至关重要。

这就引出了一个问题：“既然无法创建抽象类的实例，那为什么抽象类还要包含构造函数呢？”答案是，抽象类的构造函数用于初始化其成员变量。抽象类的构造函数将由派生类的构造函数隐式调用，或通过构造函数初始化列表调用。如果你试图从其他任何地方调用抽象类的构造函数，编译器将会报错。

提示

由于 `Shape` 构造函数仅用于派生类中的构造函数，我们也可以将其声明在 `Shape` 类的 `protected` 部分。然而，这样做虽然明确了意图，但也会有效抑制构造函数的继承。请记住，继承构造函数时，你总是会同时继承基类的访问说明符，无论你将继承声明放在派生类的哪个部分。因此，作为惯例，我们更倾向于将抽象基类的构造函数声明在 `public` 部分。

任何从 `Shape` 类派生的类都必须同时定义 `area()` 函数和 `scale()` 函数。如果没有定义，那么它也是一个抽象类。更具体地说，如果抽象基类的任何纯虚函数未在派生类中定义，那么该纯虚函数将按原样被继承，派生类也将成为一个抽象类。

为了说明这一点，你可以定义一个名为 `Circle` 的新类，它以 `Shape` 类为基类。假设你从一个 `shape` 模块中导出了 `Shape` 类，那么你可以创建一个新的 `shape.circle` 模块，并按如下方式导出 `Circle`：

```
export module shape.circle;
import shape;
import std;
// 定义圆的类
export class Circle : public Shape
{
public:
Circle(const Point& center, double radius) : Shape{center}, m_radius{radius} {}
double area() const override {
return m_radius * m_radius * std::numbers::pi;
}
void scale(double factor) override { m_radius *= factor; }
private:
double m_radius;   // 圆的半径
};
```

`area()` 和 `scale()` 函数都已定义，因此这个类不是抽象类。如果其中任何一个函数未定义，那么 `Circle` 类将是抽象的。该类包含一个构造函数，该构造函数通过调用基类构造函数来初始化基类子对象。

当然，抽象类可以包含它已定义的虚函数以及非虚函数。前者的一个例子是 `Shape` 中的 `move()` 函数。它还可以包含任意数量的纯虚函数。

注意

对于本章中的所有 `boxes` 模块，我们将每个类定义在其自己的模块分区中。对于形状，我们决定再次混合处理，将每个类定义回其各自的独立模块中。也就是说，标识符 `shape.circle` 是一个模块的名称，*而不是*分区的名称。模块分区始终具有 `module:partition` 形式的标识符（注意冒号！）。区别在于，`shape.circle` 模块可以从任何源文件导入，而分区只能从属于同一模块的源文件导入。因此，作为这些模块的用户，你总是能一次性获得所有 `Box` 类型——可以说是一揽子交易——而你必须分别导入不同的 `Shape` 类型。为了两全其美，你可以定义一个额外的总括模块，允许你轻松地一次性导入多个相关模块。例如：

```
export module shapes;
export import shape.circle;
export import shape.rectangle;
// ... 对于导出形状类的其他模块同样处理
```

如何将你的类型（和函数）打包到模块中完全取决于你。如果一组类型总是被一起使用，你可能希望将它们分组到同一个模块中。但如果类型可以或通常被独立使用，那么创建单独的模块可能更有意义。



### 抽象基类 Box

让我们来看一个使用抽象类的实际示例。为此，我们将定义一个新版本的 `Box` 类，其中 `volume()` 函数被声明为纯虚函数。作为一个多态基类，它还需要一个虚析构函数：

```
export module boxes:box;
export class Box
{
public:
Box(double l, double w, double h) : m_length {l}, m_width {w}, m_height {h} {}
virtual ~Box() = default;                   // 虚析构函数
// 常规的 getLength()、getWidth() 和 getHeight() 函数（为简洁起见省略...）
virtual double volume() const = 0;          // 计算体积的函数
private:
double m_length, m_width, m_height;
};
```

由于 `Box` 现在是一个抽象类，你不能再创建此类型的对象。尽管构造函数是 `public` 的，但除了在派生类的构造函数中调用它之外，在其他任何地方调用它都会导致编译器错误。

此示例中的 `Carton` 和 `ToughPack` 类与之前多次看到的本质上相同。它们都定义了 `volume()` 函数，因此它们不是抽象的，我们可以使用这些类的对象来展示虚函数 `volume()` 仍然像以前一样工作：

```
// Ex15_11.cpp - 使用抽象类
import std;
import boxes;
int main()
{
// Box box{20.0, 30.0, 40.0};                // 取消注释以查看编译器错误
ToughPack hardcase {20.0, 30.0, 40.0};       // 一个派生类盒子 - 相同尺寸
Carton carton {20.0, 30.0, 40.0, "plastic"}; // 另一个不同的派生类盒子
Box* base {&hardcase};                       // 基类指针 - 指向派生类地址
std::println("hardcase volume is {}", base->volume());
base = &carton;                              // 新的派生类地址
std::println("carton volume is {}", base->volume());
}
```

这将生成以下输出：

```
hardcase volume is 20880
carton volume is 22722.375
```

在 `Box` 类中将 `volume()` 声明为（纯）虚函数，确保了 `Carton` 和 `ToughPack` 类的 `volume()` 成员函数也是虚函数。因此，你可以通过指向基类的指针来调用它们，并且这些调用将被动态解析。`ToughPack` 和 `Carton` 对象的输出显示一切按预期工作。

注意

由于 `Box::volume()` 现在是一个没有函数体定义的纯虚函数，你显然不能再通过静态绑定来调用它。你也不能再像在 `Ex15_10` 中那样实现 `ToughPack` 类的 `volume()` 成员：

`double volume() const override { return 0.87 * Box::volume(); }`

如果没有 `Box::volume()` 的定义，你将不得不在此处再次写出 `getLength() * getWidth() * getHeight()`。

提示

关于纯虚函数有一个鲜为人知的事实——以至于我们或许都不应该在这里提及——那就是纯虚函数可以拥有函数体定义。也就是说，以下针对 `Box` 及其 `volume()` 的定义是完全有效的：

```
class Box
{
// ...
virtual double volume() const = 0;   // 纯虚函数...
// ...
};
// 纯虚函数的定义...（始终在类外）
double Box::volume() const { return m_length * m_width * m_height; }
```

不过，`Box` 类仍然是抽象的，并且所有派生类仍然需要重写 `volume()`。这意味着 `Box::volume()` 的函数体永远不会通过动态绑定被执行（仔细想想）。那么为什么要定义它呢？嗯，尽管它是纯虚的，你仍然可以通过*静态*绑定来调用 `Box::volume()`。这样的调用通常出现在派生类中，更具体地说，出现在重写同一个纯虚函数的函数中。按照上述方式定义了 `Box::volume()`；例如，`Ex15_11` 中 `ToughPack` 的 `volume()` 成员的定义可以保持与 `Ex15_09` 中相同：

```
// 在重写函数中静态调用纯虚基类函数...
double ToughPack::volume() const override { return 0.87 * Box::volume(); }
```

### 作为接口的抽象类

有时，抽象类的出现仅仅是因为某个函数在类的上下文中没有合理的定义，只有在派生类中才有有意义的解释。然而，还有另一种使用抽象类的方式。一个只包含纯虚函数（没有成员变量或其他函数）的抽象类，可以用来定义在面向对象术语中通常被称为*接口*的东西。它通常代表一组相关函数的声明，这些函数支持某种特定能力——例如，一组用于通过调制解调器进行通信的函数。虽然其他编程语言如 Java 和 C# 有特定的类式语言结构来实现这一点，但在 C++ 中，你使用一个仅由纯虚函数组成的抽象类来定义接口。正如我们讨论过的，从这样一个抽象基类派生的类必须为每个虚函数定义一个实现，但每个虚函数的实现方式由实现派生类的人指定。抽象类固定了接口，但派生类中的实现是灵活的。

由于上一节中的抽象 `Shape` 和 `Box` 类有成员变量，它们并不是真正的接口类。接口的一个示例是以下定义在 `Vessel.cppm` 中的 `Vessel` 类。它所做的一切就是指定任何 `Vessel` 都有一个体积，可以通过其（纯虚）`volume()` 成员函数获取：

```
// Vessel.cppm - 定义容器的抽象类
export module vessel;
export class Vessel
{
public:
virtual ~Vessel() = default;         // 一如既往：虚析构函数！
virtual double volume() const = 0;
};
```

可以有任意数量的类实现 `Vessel` 接口。所有类都会以自己的方式实现接口的 `volume()` 函数。我们的第一个 `Vessel` 类自然是我们钟爱的 `Box` 类：

```
export module boxes:box;
import vessel;
export class Box : public Vessel
{
public:
Box(double l, double w, double h) : m_length {l}, m_width {w}, m_height {h} {}
double volume() const override { return m_length * m_width * m_height; }
private:
double m_length, m_width, m_height;
};
```

这使得任何从 `Box` 派生的类也都是有效的 `Vessel`。例如，你可以使用之前的 `Carton` 和 `ToughPack` 类（不过如果你愿意，可以在 `ToughPack` 中再次使用 `Box::volume()`）。

当然，你也可以添加另一个从 `Vessel` 派生的类。一个例子是定义一个罐头的类。以下是一个你可以放在 `Can.cppm` 中的类定义：

```
// Can.cppm - 定义给定高度和直径的圆柱形罐头的类
export module can;
import vessel;
import std;
export class Can : public Vessel
{
public:
Can(double diameter, double height)
: m_diameter {diameter}, m_height {height} {}
double volume() const override
{
return std::numbers::pi * m_diameter * m_diameter * m_height / 4;
}
private:
double m_diameter, m_height;
};
```

这定义了代表常规圆柱形罐头（例如啤酒罐）的 `Can` 对象。你可以在 `Ex15_12.cpp` 中找到将所有内容整合在一起的程序：

```
// Ex15_12.cpp - 使用接口类和间接基类
import std;
import vessel;
import boxes;
import can;
int main()
{
Box box {40, 30, 20};
Can can {10, 3};
Carton carton {40, 30, 20, "Plastic"};
ToughPack hardcase {40, 30, 20};
std::vector vessels {&box, &can, &carton, &hardcase};
for (const auto* vessel : vessels)
std::println("Volume is {:.6}", vessel->volume());
}
```

这将生成以下输出：

```
Volume is 24000
Volume is 235.619
Volume is 22722.4
Volume is 20880
```

这次，我们使用了一个指向 `Vessel` 对象的原始指针向量来执行虚函数。输出显示所有对 `volume()` 函数的多态调用都按预期工作。



在此示例中，您有一个三级类层次结构，如图 15-8 所示。

![](img/326945_7_En_15_Fig8_HTML.png)

一个三级类层次结构。类 `Carton` 和 `ToughPack` 继承自类 `Box`。类 `Box` 和 `Can` 继承自类 `Vessel`。所有类都包含作为虚函数的 `volume`。对于 `Vessel` 类，其直接基类是 `Can` 和 `Box`，间接基类是 `Carton` 和 `ToughPack`。

图 15-8

一个三级类层次结构

回顾一下，如果派生类未能定义基类中声明为纯虚函数的函数，则该函数将作为纯虚函数被继承，这会使派生类成为一个抽象类。您可以通过从 `Can` 或 `Box` 类中移除 `const` 和 `override` 关键字来演示此效果。这会使该函数与基类中的纯虚函数不同，因此派生类会继承基类版本，并且程序将无法编译。

## 本章小结

在本章中，我们涵盖了使用继承所涉及的主要概念。以下是您应牢记的基本要点：

*   多态性涉及通过指针或引用调用类的（虚）成员函数，并让该调用被动态解析。也就是说，在程序执行时，具体调用哪个函数由所指向或引用的对象决定。

*   基类中的函数可以声明为 `virtual`。在从该基类派生的类中，该函数的所有出现也将是虚函数。

*   对于打算用作基类的类，应始终将其析构函数声明为 `virtual`（通常可以与 `= default` 结合使用）。这确保了为动态创建的派生类对象正确选择析构函数。在最顶层的基类中这样做就足够了，但在其他类中这样做也无妨。

*   对于派生类中覆盖基类虚成员函数的每个成员函数，应使用 `override` 限定符。这会使编译器验证基类和派生类中的函数签名现在和将来是否始终相同。

*   `final` 限定符可用于单个虚函数覆盖，以表明该函数不能再被进一步覆盖。如果整个类被指定为 `final`，则不能再为其定义任何派生类。

*   虚函数中参数的默认参数值是静态分配的，因此，如果基类版本的虚函数存在默认值，则在动态解析的函数调用中，派生类中指定的默认值将被忽略。

*   `dynamic_cast<>` 运算符通常用于将指向多态基类的指针转换为指向派生类的指针。如果该指针不指向给定派生类类型的对象，则 `dynamic_cast<>` 的计算结果为 `nullptr`。此类型检查在运行时动态执行。

*   纯虚函数没有定义。可以通过在成员函数声明的末尾放置 `= 0` 来将基类中的虚函数指定为纯虚函数。

*   具有一个或多个纯虚函数的类称为*抽象类*，无法为其创建对象。在从抽象类派生的任何类中，必须定义所有继承的纯虚函数。如果没有定义，则该类也会成为抽象类，并且无法创建该类的对象。

练习

以下练习让您能够尝试应用本章所学的内容。如果遇到困难，请回顾本章内容寻求帮助。如果之后仍然无法解决，您可以从 Apress 网站 ([`https://www.apress.com/gp/services/source-code`](https://www.apress.com/gp/services/source-code)) 下载解决方案，但这应该是最后的手段。

练习 15-1。定义一个名为 `Animal` 的基类，包含两个成员变量：一个用于存储动物 `name`（例如 `"Fido"`）的 `string` 成员，以及一个包含 `Animal` 体重（以磅为单位）的整数成员 `weight`。同时包含一个公有成员函数 `who()`，该函数返回一个包含 `Animal` 对象名称和体重的 `string` 对象，以及一个名为 `sound()` 的纯虚函数，该函数在派生类中应返回一个表示动物叫声的 `string`。以 `Animal` 类作为公有基类，至少派生三个类——`Sheep`、`Dog` 和 `Cow`，并在每个类中适当地实现 `sound()` 函数。



定义一个名为 `Zoo` 的类，该类能够在一个 `vector<>` 容器中存储任意数量、不同类型的 `Animal` 对象的地址。编写一个 `main()` 函数，创建任意数量从 `Animal` 派生的类对象的随机序列，并将指向这些对象的指针存储在一个 `Zoo` 对象中。为简单起见，使用 `std::shared_ptr<>` 指针来传输和存储 `Animal` 对象到 `Zoo` 中。（稍后，在第 18 章中，我们将介绍移动语义，届时你也可以使用 `unique_ptr<>` 智能指针来实现。）对象的数量应从键盘输入。定义一个 `Zoo` 类的成员函数，用于输出 `Zoo` 中每只动物的信息，包括它们发出的声音文本。

练习 15-2。从练习 15-1 的解决方案开始。由于 `Cow` 对自己的体重非常敏感，因此该类的 `who()` 函数的结果不能再包含动物的体重。另一方面，`Sheep` 是反复无常的生物。它们倾向于在 `name` 前加上 `"Woolly"`——也就是说，对于一只名为 `"Pete"` 的 `Sheep`，`who()` 应返回一个包含 `"Woolly Pete"` 的字符串。除此之外，它还应反映 `Sheep` 的真实体重，即其总重量（存储在 `Animal` 基类对象中）减去羊毛的重量（由 `Sheep` 自身知道）。假设一只新 `Sheep` 的羊毛默认占其总重量的 10%。

练习 15-3。你能想到一种方法，在不覆盖 `Sheep` 类中的 `who()` 的情况下，实现练习 15-2 中的要求吗？（提示：也许 `Animal::who()` 可以调用多态函数来获取 `Animal` 的名称和体重。）

练习 15-4。为你为练习 15-2 或 15-3 创建的 `Zoo` 类添加一个 `herd()` 函数，该函数返回一个 `vector<Sheep*>`，其中包含指向 `Zoo` 中所有 `Sheep` 的指针。这些 `Sheep` 仍然是 `Zoo` 的一部分。为 `Sheep` 定义一个名为 `shear()` 的函数，用于去除它们的羊毛。该函数在正确调整 `Sheep` 对象的体重成员后，返回羊毛的重量。调整练习 15-2 中的程序，使其使用 `herd()` 收集所有 `Sheep`，收集它们所有的羊毛，然后再次输出 `Zoo` 中的信息。

提示：要从给定的 `shared_ptr<Animal>` 中提取 `Animal*` 指针，可以调用 `std::shared_ptr<>` 模板的 `get()` 函数。

额外：在本章中，你学习了两种不同的语言机制，可用于 `herd() Sheep`，即两种区分 `Sheep*` 与其他 `Animal*` 指针的技术。尝试两种方法（将其中一种注释掉）。

练习 15-5。你可能想知道，为什么在练习 15-4 中，我们要求你从使用 `Animal shared_ptr<>` 切换到原始 `Sheep*` 指针。难道不应该是 `shared_ptr<Sheep>` 吗？主要问题在于，你不能简单地将 `shared_ptr<Animal>` 转换为 `shared_ptr<Sheep>`。就编译器而言，这些是不相关的类型。但你是对的；使用 `shared_ptr<Sheep>` 可能更好，我们可能低估了你的能力。你真正需要知道的是，要在 `shared_ptr<Animal>` 和 `shared_ptr<Sheep>` 之间进行转换，不能使用内置的 `dynamic_cast<>` 和 `static_cast<>` 运算符，而应使用标准库函数 `std::dynamic_pointer_cast<>` 和 `std::static_pointer_cast<>`。例如，让 `shared_animal` 是一个 `std::shared_ptr<Animal>`。那么 `std::dynamic_pointer_cast<Sheep>(shared_animal)` 会得到一个 `std::shared_ptr<Sheep>`。如果 `shared_animal` 指向一个 `Sheep`，则生成的智能指针将指向该 `Sheep`；否则，它将包含 `nullptr`。调整练习 15-4 的解决方案，使其在所有地方正确使用智能指针。

练习 15-6。从我们之前用于介绍抽象类的 `Shape` 和 `Circle` 类开始。再创建一个 `Shape` 的派生类 `Rectangle`，它具有宽度和高度。引入一个名为 `perimeter()` 的额外函数，用于计算形状的周长。定义一个 `main()` 程序，首先用多个 `Shape` 对象填充一个多态 `vector<>`（硬编码的 `Shape` 列表即可；无需随机生成）。接下来，打印出它们面积和周长的总和，将所有 `Shape` 按 1.5 倍缩放，然后再次打印这些总和。当然，你没有忘记本书前半部分学到的内容，因此不应将所有代码放在 `main()` 内部。定义适当数量的辅助函数！

提示：对于半径为 `r` 的圆，周长（或圆周）使用公式 2π`r` 计算。

脚注 1   2   3

