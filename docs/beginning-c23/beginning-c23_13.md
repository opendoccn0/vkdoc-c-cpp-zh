# 14. 继承

在本章中，你将探讨面向对象编程的核心主题之一：*继承*。继承是一种通过重用和扩展现有类定义来创建新类的方法。继承也是实现*多态*的基础。我们将在下一章讨论多态，因此你将在那里学到的内容是继承概念中不可或缺的一部分。继承中存在一些细微之处，我们将通过展示具体过程的代码来逐一厘清。

在本章中，你将学习

*   继承如何融入面向对象编程的思想

*   什么是基类和派生类，以及它们之间的关系

*   如何基于现有类定义新类

*   使用 `protected` 关键字作为类成员的访问说明

*   构造函数在派生类中的行为以及调用时会发生什么

*   析构函数在类层次结构中的行为

*   在类定义中使用 `using` 声明

*   什么是多重继承

*   如何在类层次结构中的类型之间进行转换

## 类与面向对象编程

我们首先回顾一下到目前为止你学到的关于类的知识，并解释这些知识如何引出本章将要介绍的概念。在第 12 章中，我们解释了类的概念，即类是你为满足自身应用需求而定义的一种类型。在第 13 章中，你学习了如何重载基本运算符，使其能够作用于你的类类型对象。应用面向对象编程解决问题的第一步是识别与问题相关的实体类型，确定每种类型的特征以及解决问题所需的操作。然后，你可以定义类及其操作，从而提供以类实例形式编程解决问题所需的一切。

任何类型的实体都可以用类来表示——从完全抽象的（如复数的数学概念）到非常具体的（如一棵树或一辆卡车）。类定义描述了一组共享共同属性的*集合*。因此，类不仅是一种数据类型，也可以是对一组现实世界对象的定义，或者至少是足以解决给定问题的近似表示。

在许多现实世界的问题中，所涉及实体的*类型*是相互关联的。例如，狗是一种特殊的动物。狗拥有动物的所有属性，外加一些表征狗的特征。因此，定义 `Animal` 和 `Dog` 类型的类应该以某种方式相关联。由于狗是一种特殊类型的动物，你可以说任何 `Dog` *也是*一个 `Animal`。你会期望类定义能反映这一点。另一种不同类型的关系体现在汽车和发动机上。你不能说 `Automobile` *是*一个 `Engine`，反之亦然。但你可以说 `Automobile` *拥有*一个 `Engine`。在本章中，你将看到如何通过类来表达 *is a*（是一个）和 *has a*（拥有一个）关系。

### 层次结构

在前面的章节中，我们定义了 `Box` 类来表示一个矩形盒子。`Box` 对象的定义属性仅仅是三个正交维度。你可以将这个基本定义应用于现实世界中发现的多种矩形盒子：纸板箱、木箱、糖果盒、麦片盒等等。所有这些盒子都有三个正交维度，在这方面它们就像通用的 `Box` 对象。然而，它们各自还有其他属性，例如它们设计用来盛放的东西、制造材料或上面印刷的标签。你可以将它们描述为特殊类型的 `Box` 对象。

例如，`Carton` 类可以具有与 `Box` 对象相同的属性——即三个维度——外加其复合材料这一额外属性。然后，你可以通过使用 `Carton` 定义来进一步特化，描述一个 `FoodCarton` 类，这是一种专门设计用来盛放食物的特殊 `Carton`。`FoodCarton` 对象将拥有 `Carton` 对象的所有属性，以及一个用于模拟内容的额外成员。当然，`Carton` 对象拥有 `Box` 对象的属性，因此 `FoodCarton` 对象也将拥有这些属性。图 14-1 展示了表达这些关系的类之间的连接。

![](img/326945_7_En_14_Fig1_HTML.png)

一个层次结构中的类图。类 Food Carton 具有属性，如长度、宽度、高度、材料和内容。类 Carton 从类 Food Carton 继承属性，如长度、宽度、高度和材料。类 Box 从类 Carton 继承长度、宽度和高度。

图 14-1

层次结构中的类

`Carton` 类是 `Box` 类的扩展。你可以说 `Carton` 类是*派生*自 `Box` 类的。类似地，`FoodCarton` 类派生自 `Carton` 类。通常使用指向层次结构中更通用类的箭头来图示这种关系。统一建模语言（UML）也使用这种表示法，它是可视化面向对象软件程序设计的实际标准方式。图 14-1 是一个简化的 UML *类图*，并附加了一些注释以作说明。

通过用一个类来指定另一个类，你正在开发一个相互关联的类的层次结构。一个类通过添加额外属性（即通过*特化*）从另一个类派生而来，从而使新类成为更通用类的特化版本。在图 14-1 中，层次结构中的每个类都拥有 `Box` 类的*所有*属性，这精确地说明了类继承的机制。你可以完全独立地定义 `Box`、`Carton` 和 `FoodCarton` 类，但通过将它们定义为相关类，你将获得巨大的好处。让我们看看这在实践中是如何运作的。



## 类中的继承

首先，我们将介绍用于相关类的术语。给定一个类 `A`，假设你创建了一个新类 `B`，它是类 `A` 的特化版本。类 `A` 是*基*类，类 `B` 是*派生*类。你可以将 `A` 视为“父类”，将 `B` 视为“子类”。基类有时也被称为派生它的类的*超类*，而派生类则是其基类的*子类*。派生类自动包含其基类的所有成员变量，并且（在我们将讨论的一些限制下）包含所有成员函数。派生类*继承*其基类的成员变量和成员函数。

如果类 `B` 是*直接*基于类 `A` 定义的派生类，那么类 `A` 是 `B` 的*直接基类*。类 `B` *派生自* `A`。在前面的例子中，`Carton` 类是 `FoodCarton` 的直接基类。由于 `Carton` 是基于 `Box` 类定义的，因此 `Box` 类是 `FoodCarton` 类的*间接基类*。`FoodCarton` 类的对象将拥有从 `Carton` 继承的成员，包括 `Carton` 类从 `Box` 类继承的成员。图 14-2 展示了派生类从基类继承成员的方式。

![](img/326945_7_En_14_Fig2_HTML.png)

基类和派生类的类图。基类包括成员变量和成员函数等属性。派生类包含一个基类子对象，该子对象拥有从基类继承的属性，并且还有自己的成员变量和成员函数。

图 14-2

派生类从基类继承的成员

如你所见，派生类拥有来自基类的完整成员变量和函数集，外加其自身的成员变量和函数。因此，每个派生类对象都包含一个完整的基类子对象，以及其自身的成员。

### 继承 vs. 聚合与组合

类继承不仅仅是让一个类的成员出现在另一个类中的手段。有一个重要的思想支撑着整个概念：派生类对象应该是基类对象的合理特化。要判断在特定实例中是否如此，你可以应用*是一个*测试，即任何派生类对象*是一个*基类对象。换句话说，派生类应该定义基类所表示对象的一个子集。我们之前解释过，`Dog` 类可能派生自 `Animal` 类，因为狗*是一种*动物；更准确地说，`Dog` 对象是特定类型 `Animal` 对象的合理表示。另一方面，`Table` 类不应派生自 `Dog` 类。尽管 `Table` 和 `Dog` 对象都有一个共同属性，即它们通常都有四条腿，但 `Table` 对象无论如何都不能被视为 `Dog`，反之亦然。

*是一个*测试是一个很好的初步检查，但它并非万无一失。例如，假设你定义了一个 `Bird` 类，该类除其他特性外，还反映了大多数鸟类会飞这一事实。现在，鸵鸟*是一种*鸟，但从 `Bird` 类派生一个 `Ostrich` 类是毫无意义的，因为鸵鸟不会飞！问题源于对 `Bird` 对象的定义不佳。你实际上需要一个不具有飞行能力的基类作为属性。然后你可以派生两个子类，一个用于会飞的鸟，另一个用于不会飞的鸟。如果你的类通过了*是一个*测试，你应该通过询问是否存在任何关于基类（或对基类的要求）不适用于派生类的情况来再次检查。如果存在，那么派生可能不合理。从 `Animal` 派生 `Dog` 是合理的，但像我们描述的那样从 `Bird` 派生 `Ostrich` 则不合理。

如果类未能通过*是一个*测试，那么你可能不应该使用类派生。在这种情况下，你可以检查*有一个*测试。如果一个类对象包含另一个类的实例，则它通过了*有一个*测试。你可以通过将第二个类的对象作为第一个类的成员变量来包含它来实现这一点。我们之前提到的 `Automobile` 和 `Engine` 类就是一个例子。`Automobile` 对象会将 `Engine` 对象作为成员变量；它很可能还会将其他主要子组件作为成员变量，例如 `Transmission` 和 `Differential` 类型。这种类型的关系称为*聚合*。

如果父对象中包含的子对象不能独立于其父对象存在，那么它们的关系称为*组合*而非聚合。组合的一个例子是 `House` 和 `Room` 之间的关系，如果 `Room` 在没有 `House` 的情况下无法存在。如果你删除一个 `House`，其所有 `Room` 通常也会被删除。聚合的一个例子是 `Class`–`Student` 关系。如果 `Student` 的 `Class` 被取消，`Student` 通常不会因此消失。

当然，在类的定义中包含哪些内容取决于具体的应用。有时，使用类继承仅仅是为了组合一组能力，使得派生类成为封装一组特定功能的信封。即便如此，派生类通常也代表一组以某种方式相关的功能。让我们看看从一个类派生另一个类的代码是什么样的。



### 派生类

我们再次从前面章节中 `Box` 类的基本版本开始：

```
// Box.cppm - 定义 Box 类
export module box;
export class Box
{
public:
Box() = default;
Box(double length, double width, double height)
: m_length{length}, m_width{width}, m_height{height}
{}
double volume() const { return m_length * m_width * m_height; }
// 访问器
double getLength() const { return m_length; }
double getWidth()  const { return m_width; }
double getHeight() const { return m_height; }
private:
double m_length {1.0};
double m_width  {1.0};
double m_height {1.0};
};
```

我们将以这个 `Box` 类作为基类，定义 `Carton` 作为派生类。`Carton` 对象与 `Box` 对象类似，但多了一个成员变量，用于指示其制造材料。

```
// Carton.cppm - 以 Box 类为基类定义 Carton 类
export module carton;
import std;
import box;
export class Carton : public Box
{
public:
explicit Carton(std::string_view material = "Cardboard")  // 构造函数
: m_material{material} {}
private:
std::string m_material;
};
```

我们将这个新类放在一个名为 `carton` 的新模块中。`import` 声明 `box` 模块是必要的，因为该模块定义（并导出）了 `Box` 类，而 `Box` 类是 `Carton` 的基类。`Carton` 类定义的第一行表明 `Carton` 确实派生自 `Box`。基类名称跟在冒号后面，冒号将其与派生类名称（此处为 `Carton`）分隔开。`public` 关键字是一个*基类访问说明符*，它决定了如何从 `Carton` 类内部访问 `Box` 的成员。我们稍后会进一步讨论这一点。

在其他方面，`Carton` 类的定义看起来与其他类无异。它包含一个新成员 `m_material`，由构造函数初始化。构造函数为描述 `Carton` 对象材料的字符串定义了一个默认值，因此这也是 `Carton` 类的默认构造函数。`Carton` 对象包含基类 `Box` 的所有成员变量，外加额外的成员变量 `m_material`。由于它们继承了 `Box` 对象的所有特性，因此 `Carton` 对象也是 `Box` 对象。`Carton` 类存在一个明显的缺陷：它没有定义允许设置继承成员值的构造函数（也就是说，目前所有 `Carton` 的尺寸都是 1×1×1）。但我们稍后会回到这个问题。首先，让我们看看这些类定义在示例中如何工作：

```
// Ex14_01.cpp - 定义并使用派生类
import std;
import box;
import carton;
int main()
{
// 创建一个 Box 对象和两个 Carton 对象
Box box {40.0, 30.0, 20.0};
Carton carton;
Carton chocolateCarton {"Solid bleached board"};  // 经典 SBB
// 检查它们 - 首先是尺寸
std::println("box 占用 {} 字节", sizeof box);
std::println("carton 占用 {} 字节", sizeof carton);
std::println("chocolateCarton 占用 {} 字节", sizeof chocolateCarton);
// 然后是体积...
std::println("box 体积为 {}", box.volume());
std::println("carton 体积为 {}", carton.volume());
std::println("chocolateCarton 体积为 {}", chocolateCarton.volume());
std::println("chocolateCarton 长度为 {}", chocolateCarton.getLength());
// 取消下面任一行的注释将导致错误...
// box.m_length = 10.0;
// chocolateCarton.m_length = 10.0;
}
```

我们得到以下输出：

```
box 占用 24 字节
carton 占用 56 字节
chocolateCarton 占用 56 字节
box 体积为 24000
carton 体积为 1
chocolateCarton 体积为 1
chocolateCarton 长度为 1
```

`main()` 函数创建了一个 `Box` 对象和两个 `Carton` 对象，并输出了每个对象占用的字节数。输出结果符合预期——`Carton` 对象比 `Box` 对象大。`Box` 对象有三个 `double` 类型的成员变量；在几乎所有机器上，每个变量占用 8 个字节，因此总共是 24 个字节。两个 `Carton` 对象大小相同：56 字节（至少在我们测试的编译器配置下如此）。每个 `Carton` 对象额外占用的内存归因于成员变量 `m_material`，因此它的大小等于一个包含材料描述的 `string` 对象。`Carton` 对象的体积输出显示，`volume()` 函数确实被 `Carton` 类继承，并且尺寸具有默认值 `1.0`。下一条语句显示，访问器函数也被继承，并且可以针对派生类对象调用。

取消最后两条语句中任意一条的注释，都会导致编译器报错。`Carton` 类继承的成员变量在基类中是 `private` 的，它们在派生类 `Carton` 中仍然是 `private` 的，因此无法从类外部访问。不过，还有更多内容。尝试将此函数作为 `public` 成员添加到 `Carton` 类定义中：

```
double cartonVolume() const { return m_length * m_width * m_height; }
```

这无法编译。原因是，虽然 `Box` 的成员变量被继承，但它们是以 `Box` 类的 `private` 成员身份被继承的。`private` 访问说明符决定了成员对该类是完全私有的。它们不仅无法从 `Box` 类外部访问，也无法从继承它们的类内部访问。

对派生类对象继承成员的访问，不仅取决于它们在基类中的访问说明，还取决于*基类中的访问说明符*和*派生类中基类的访问说明符*两者。我们接下来会进一步探讨。

## 类的受保护成员

基类的 `private` 成员只能被基类的成员函数访问，这至少可以说是很不方便的。通常，你希望基类的成员能够从派生类内部*访问*，但同时又*受保护*，不受外部干扰。除了类成员的 `public` 和 `private` 访问说明符之外，你还可以将成员声明为 `protected`。在类内部，`protected` 关键字与 `private` 关键字效果相同。`protected` 成员无法从类外部访问，除非通过被指定为 `friend` 的函数。然而，在派生类中情况有所不同。声明为 `protected` 的基类成员可以在派生类的成员函数中自由访问，而基类的 `private` 成员则不能。

我们可以修改 `Box` 类，使其拥有 `protected` 成员变量：

```
class Box
{
public:
// 类的其余部分与之前相同...
protected:
double m_length {1.0};
double m_width {1.0};
double m_height {1.0};
};
```

`Box` 的成员变量仍然不能被普通的全局函数访问，但现在可以在派生类的成员函数中访问。

提示

成员变量通常应始终为 `private`。前面的例子只是为了说明可能性。一般来说，`protected` 成员变量会引入与 `public` 成员变量类似的问题，只是程度较轻。我们将在下一节中更详细地探讨这一点。



## 继承类成员的访问级别

在 `Carton` 类的定义中，我们使用以下语法将 `Box` 基类指定为 `public`：`class Carton : public Box`。通常，基类访问说明符有三种可能：`public`、`protected` 或 `private`。如果在 `class` 定义中省略基类访问说明符，则默认为 `private`（在 `struct` 定义中，默认为 `public`）。例如，如果在 `Ex14_01` 的 `Carton` 类定义顶部直接编写 `class Carton : Box` 而完全省略说明符，则假定 `Box` 的访问说明符为 `private`。你已经知道，类成员的访问说明符也有三种类型。同样，选择也是相同的：`public`、`protected` 或 `private`。基类访问说明符会影响派生类中继承成员的访问状态。共有九种可能的组合。我们将在以下段落中介绍所有可能的组合，尽管其中一些组合的实用性要到下一章学习多态时才会显现。

首先，让我们考虑基类的 `private` 成员是如何在派生类中继承的。无论基类访问说明符是 `public`、`protected` 还是 `private`，基类的 `private` 成员*始终*对基类保持 `private`。正如你所见，继承的 `private` 成员是派生类的 `private` 成员，因此它们在派生类外部是不可访问的。它们对派生类的成员函数也是不可访问的，因为它们对基类是 `private` 的。

现在，让我们探讨基类的 `public` 和 `protected` 成员是如何继承的。在所有其他情况下，继承的成员可以被派生类的成员函数访问。基类的 public 和 protected 成员的继承规则如下：

1.  当基类说明符为 `public` 时，继承成员的访问状态保持不变。因此，在派生类中，继承的 `public` 成员是 `public` 的，继承的 `protected` 成员是 `protected` 的。

2.  当基类说明符为 `protected` 时，基类的 `public` 和 `protected` 成员都作为 `protected` 成员被继承。

3.  当基类说明符为 `private` 时，继承的 `public` 和 `protected` 成员对派生类变为 `private`，因此它们可以被派生类的成员函数访问，但如果它们被另一个派生类继承，则无法被访问。

这在图 14-3 中进行了总结。能够在派生类中更改继承成员的访问级别为你提供了一定程度的灵活性，但请记住，你只能使访问级别更严格；你不能放宽基类中指定的访问级别。

![](img/326945_7_En_14_Fig3_HTML.png)

一个类图。基类分为 public、protected 和 private，每个类包含 public、protected 和 private 成员属性。派生类从每个基类继承属性，分别对应 public 和 protected、protected 和 protected、private 和 private，但不可访问。

图 14-3

基类说明符对继承成员可访问性的影响

### 访问说明符与类层次结构

图 14-4 展示了继承成员的可访问性仅受基类中成员访问说明符的影响。在派生类内部，基类的 `public` 和 `protected` 成员始终可访问，而基类的 `private` 成员永远不可访问。从派生类外部来看，只有基类的 `public` 成员可能被访问，并且这仅在基类被声明为 `public` 时才成立。

![](img/326945_7_En_14_Fig4_HTML.png)

一个派生类的类图。包含一个基类，其 public 和 protected 成员在内部始终可访问，private 成员永远不可访问。从外部看，仅当基类为 public 时，public 成员才可访问，而 protected 和 private 成员永远不可访问。

图 14-4

访问说明符对基类成员的影响

如果基类访问说明符是 `public`，则继承成员的访问状态保持不变。通过使用 `protected` 和 `private` 基类访问说明符，你可以实现两件事：

*   你可以阻止从派生类外部访问基类的 `public` 成员——这两种说明符都能做到这一点。如果基类有 `public` 成员函数，那么这是一个严重的步骤，因为基类的类接口正在从派生类的公共视图中移除。

*   你可以影响派生类的继承成员在以该派生类为基类的另一个类中如何被继承。

图 14-5 展示了基类的 `public` 和 `protected` 成员如何作为 `protected` 成员传递给另一个派生类。通过 `private` 继承的基类成员在任何进一步的派生类中都将不可访问。在大多数情况下，`public` 基类访问说明符最为合适，同时基类成员变量声明为 `private` 或 `protected`。在这种情况下，基类子对象的内部细节对派生类对象来说是内部的，因此不属于派生类对象的公共接口的一部分。实际上，由于派生类对象*是一个*基类对象，你会希望基类接口在派生类中被继承，这意味着基类必须被指定为 `public`。

![](img/326945_7_En_14_Fig5_HTML.png)

一个类图。以 protected 基类派生的类中，public 和 protected 成员被继承且可能可访问，但 private 成员被继承但不可访问。以 private 基类派生的类中，public、protected 和 private 成员都被继承但不可访问。

图 14-5

影响继承成员的访问说明

构造函数通常不会被继承，这是有充分理由的，但你将在本章后面看到如何使构造函数在派生类中被继承。



### 在类层次结构中选择访问说明符

定义类层次结构时需要考虑两个方面：每个类成员的访问说明符，以及每个派生类中的基类访问说明符。类的`public`成员定义了该类的对外接口，通常不应包含任何成员变量。事实上：

提示

按照规则，类的成员变量应始终为`private`。如果类外部的代码需要访问成员变量，则应添加`public`或`protected`的 getter 和/或 setter 函数。

（此做法不适用于结构体。`struct`通常不定义任何成员函数；它们通常仅由一组`public`成员变量组成。）

这一广泛接受的准则源于第 12 章解释的数据隐藏原则。回顾一下，至少有四个充分理由说明应仅通过一组定义良好的接口函数来访问或修改成员变量。简要概括如下：

*   数据隐藏允许你保持对象状态的完整性。

*   它减少了与外部代码的耦合和依赖关系，从而便于类的内部表示或其接口函数具体实现的演进与变更。

*   它允许你注入额外的代码，以便在每次访问和/或修改成员变量时执行。除了有效性和健全性检查外，这还可能包括日志记录和调试代码，例如变更通知机制。

*   它便于调试，因为大多数开发环境支持在函数调用上设置所谓的调试断点。在 getter 和 setter 上设置断点，可以更轻松地追踪哪些代码在何时读取或写入成员变量。

大多数程序员都遵守避免使用`public`成员变量的规则。然而，人们常常忘记的是，`protected`成员变量与`public`成员变量有许多相同的缺点：

*   没有任何机制能阻止派生类使对象状态失效，这可能会破坏*类不变量*——即对象状态中应始终成立的属性——而基类中的代码正依赖于这些不变量。

*   一旦派生类直接操作基类的成员变量，在不修改所有派生类的情况下，就无法更改基类的内部实现。

*   如果派生类可以绕过基类中为 public getter 和 setter 函数添加的任何额外代码，这些代码将变得无效。

*   当成员变量被修改时，使用断点暂停调试会话至少会变得更加困难；如果派生类可以直接访问它们，那么在读取时暂停则完全不可能。

因此，除非有充分的理由不这样做，否则始终将成员变量设为`private`。

注意

为了保持代码示例简短，本书中有时会使用`protected`成员变量。但这种简化在专业质量的代码中是不允许的。

不属于类`public`接口的成员函数也不应从类外部直接访问，这意味着它们应为`private`或`protected`。为特定函数选择哪种访问说明符，取决于你是否希望允许从派生类内部访问。如果是，则使用`protected`；否则，使用`private`。

### 更改继承成员的访问说明

你可能希望免除某个特定基类成员受`protected`或`private`基类访问说明符的影响。通过一个示例更容易理解这一点。假设你从`Ex14_01`中的`Box`类派生出`Carton`类，但将`Box`作为`private`基类。所有从`Box`继承的成员在`Carton`中都将变为`private`，但你希望`volume()`函数在派生类中保持`public`，就像它在基类中一样。你可以使用`using`声明来恢复某个特定继承成员（该成员在基类中为`public`）的`public`状态。

这本质上与命名空间的`using`声明相同。你可以通过如下定义`Carton`类，强制`volume()`函数在派生类中为`public`：

```
class Carton : private Box
{
public:
explicit Carton(std::string_view mat = "Cardboard") : m_material {mat} {}
using Box::volume;   // 以 public 方式继承
private:
std::string m_material;
};
```

类定义定义了一个作用域，而类定义中的`using`声明将一个名称引入该类作用域。成员访问说明符适用于`using`声明，因此`volume`名称被引入`Carton`类的`public`部分，从而覆盖了基类`volume()`成员的`private`基类访问说明符。该函数将在`Carton`类中以`public`方式继承，而非`private`。代码下载中的`Ex14_01A`展示了这一效果。

这里需要注意几点。首先，当你对基类成员的名称应用`using`声明时，必须使用基类名称限定该名称，因为这指定了该成员名称的上下文。其次，对于成员函数，你不需要提供参数列表或返回类型——只需提供限定名称。这意味着重载函数总是作为一个整体被引入。第三，`using`声明同样适用于派生类中继承的成员变量。

你可以使用`using`声明来覆盖基类中原始的`public`或`protected`基类访问说明符。例如，如果`volume()`函数在`Box`基类中是`protected`，你可以通过在`Carton`的`public`部分使用相同的`using`声明，使其在派生类`Carton`中变为`public`。但是，你不能使用`using`声明来放宽基类`private`成员的访问说明，因为`private`成员无法在派生类中访问。



## 派生类中的构造函数

如果你在 `Ex14_01` 的 `Carton` 类和 `Box` 类的构造函数中添加输出语句并重新运行示例，你就会看到创建 `Carton` 对象时会发生什么。你需要定义默认的 `Box` 和 `Carton` 类构造函数，使其包含输出语句。创建每个 `Carton` 对象时，总是会先调用 `Box` 的默认构造函数，然后再调用 `Carton` 类的构造函数。

派生类对象的创建方式始终如此，即使存在多层派生也不例外。派生类的每个构造函数总是从调用其基类的构造函数开始。然后，该基类构造函数再调用其自身的基类构造函数，依此类推，直到到达一个不从任何其他类派生的类为止。其效果是，最先被完全求值的构造函数是最基类的构造函数，接着是直接派生类的构造函数，依此类推，直到最后求值最派生类的构造函数。仔细想想，这很合理。派生类对象内部包含一个完整的基类对象，这个基类对象需要在派生类对象的其余部分创建之前被创建出来。如果该基类本身又是从另一个类派生而来的，那么同样的规则也适用。

虽然在 `Ex14_01` 中，基类的默认构造函数是自动调用的，但情况并非必须如此。你可以在派生类构造函数的初始化列表中调用特定的基类构造函数。这将使你能够使用非默认的构造函数来初始化基类的成员变量。它还允许你根据传递给派生类构造函数的数据，选择调用特定的基类构造函数。让我们在另一个示例中看看它是如何工作的。

以下是 `Box` 类的新版本：

```
export class Box
{
public:
// 构造函数
Box(double l, double w, double h) : m_length{l}, m_width{w}, m_height{h}
{ std::println("Box(double, double, double) called."); }
explicit Box(double side) : Box{side, side, side}
{ std::println("Box(double) called."); }
Box() { std::println("Box() called."); }   // 默认构造函数
double volume() const { return m_length * m_width * m_height; }
// 访问器
double getLength() const { return m_length; }
double getWidth()  const { return m_width; }
double getHeight() const { return m_height; }
protected:                                   // 设为 protected 以便于本章后续的示例
double m_length {1.0};                     // （通常应为 private）
double m_width {1.0};
double m_height {1.0};
};
```

所有三个 `Box` 构造函数在被调用时都会打印一条消息。`Carton` 类如下所示：

```
export class Carton : public Box
{
public:
Carton() { std::println("Carton() called."); }
explicit Carton(std::string_view material) : m_material{material}
{ std::println("Carton(string_view) called."); }
Carton(double side, std::string_view material) : Box{side}, m_material{material}
{ std::println("Carton(double,string_view) called."); }
Carton(double l, double w, double h, std::string_view material)
: Box{l, w, h}, m_material{material}
{ std::println("Carton(double, double, double, string_view) called."); }
private:
std::string m_material {"Cardboard"};
};
```

这个类有四个构造函数，包括一个默认构造函数。你必须在此处定义它，因为如果你定义了任何构造函数，编译器将不会提供默认的默认构造函数。一如既往，我们将单参数构造函数声明为 `explicit`，以避免不必要的隐式转换。

注意

调用基类构造函数的表示法与在构造函数中初始化成员变量的表示法相同。这是完全一致的。本质上，你是在使用传递给 `Carton` 构造函数的参数来初始化 `Carton` 对象中的 `Box` 子对象。

以下是用于练习派生类 `Carton` 的代码：

```
// Ex14_02.cpp - 在派生类构造函数中调用基类构造函数
import std;
import carton;         // 用于 Carton 类
int main()
{
// 创建四个 Carton 对象
Carton carton1;                 std::println("");
Carton carton2 {"White-lined chipboard"}; std::println("");
Carton carton3 {4.0, 5.0, 6.0, "PET"};    std::println("");
Carton carton4 {2.0, "Folding boxboard"}; std::println("");
std::println("carton1 volume is {}", carton1.volume());
std::println("carton2 volume is {}", carton2.volume());
std::println("carton3 volume is {}", carton3.volume());
std::println("carton4 volume is {}", carton4.volume());
}
```

输出如下：

```
Box() called.
Carton() called.
Box() called.
Carton(string_view) called.
Box(double, double, double) called.
Carton(double,double,double,string_view) called.
Box(double, double, double) called.
Box(double) called.
Carton(double,string_view) called.
carton1 volume is 1
carton2 volume is 1
carton3 volume is 120
carton4 volume is 8
```

输出显示了在 `main()` 中创建的四个 `Carton` 对象各自调用了哪些构造函数：

*   创建第一个 `Carton` 对象 `carton1` 时，首先求值 `Box` 类的默认构造函数，然后求值 `Carton` 类的默认构造函数。
*   创建 `carton2` 时，先求值 `Box` 的默认构造函数，然后求值带有一个 `string_view` 参数的 `Carton` 构造函数。
*   创建 `carton3` 对象时，先求值带有三个参数的 `Box` 构造函数，然后求值带有四个参数的 `Carton` 构造函数。
*   创建 `carton4` 时，会导致调用两个 `Box` 构造函数，因为 `Carton` 构造函数调用的、带有一个 `double` 类型参数的 `Box` 构造函数，在其初始化列表中又调用了带有三个参数的 `Box` 构造函数。

这一切都与构造函数从最基类到最派生类按顺序求值是一致的。每个派生类构造函数都会调用一个基类构造函数。如果用户定义的派生类构造函数没有在其初始化列表中显式调用基类构造函数，则将调用默认构造函数。

你永远不能在派生类构造函数的初始化列表中初始化基类的成员变量。即使这些成员是 `protected` 或 `public` 的也不行。例如，尝试将 `Ex14_02` 中的第四个（也是最后一个）`Carton` 类构造函数替换为以下代码：

```
// 此构造函数无法编译！
Carton::Carton(double l, double w, double h, std::string_view material)
: m_length{l}, m_width{w}, m_height{h}, m_material{material}
{ std::println("Carton(double, double, double, string_view) called."); }
```

你可能会认为这能行得通，因为 `m_length`、`m_width` 和 `m_height` 是公开继承的 `protected` 基类成员，因此 `Carton` 类构造函数应该能够访问它们。然而，编译器会报错，指出 `m_length`、`m_width` 和 `m_height` *不是* `Carton` 类的成员。即使你将 `Box` 类的成员变量设为 `public`，情况也是如此。如果你想显式地初始化继承来的成员变量，原则上可以在派生类构造函数的*函数体*中完成。以下构造函数定义是可以编译的：

```
// 可以编译的构造函数！
Carton::Carton(double l, double w, double h, std::string_view material)
: m_material{material}
{
m_length = l;  // 这些通常应在基类构造函数中初始化...
m_width = w;
m_height = h;
std::println("Carton(double, double, double, string_view) called.");
}
```



当 `Carton` 构造函数的主体开始执行时，对象的基类部分已经创建完成。在本例中，`Carton` 对象的基类部分是通过隐式调用 `Box` 类的默认构造函数创建的。随后，你可以毫无问题地引用非 `private` 基类成员的名称。不过，如果可能的话，最好始终将构造函数参数转发给适当的基类构造函数，并让基类负责初始化继承而来的成员。

### 派生类中的复制构造函数

你已经知道，当使用同一个类的另一个对象来创建并初始化一个新对象时，会调用复制构造函数。如果你没有定义自己的版本，编译器会提供一个默认的复制构造函数，它通过逐成员复制原始对象来创建新对象。现在，让我们来研究派生类中的复制构造函数。为此，我们将在 `Ex14_02` 的类定义中添加内容。首先，我们通过在类定义的 `public` 部分插入以下代码，为基类 `Box` 添加一个复制构造函数：

```
// 复制构造函数
Box(const Box& b) : m_length{b.m_length}, m_width{b.m_width}, m_height{b.m_height}
{ std::println("Box 复制构造函数"); }
```

注意

你在第 12 章中已经看到，复制构造函数的参数*必须*是引用。

这段代码通过复制原始值来初始化成员变量，并生成一些输出，以便跟踪复制构造函数何时被调用。

以下是 `Carton` 类复制构造函数的初次尝试：

```
// 复制构造函数
Carton(const Carton& carton) : m_material {carton.m_material}
{ std::println("Carton 复制构造函数"); }
```

让我们看看这是否有效（实际上不会有效！）：

```
// Ex14_03.cpp - 使用派生类复制构造函数
import std;
import carton;    // 用于 Carton 类
int main()
{
// 声明并初始化一个 Carton 对象
Carton carton(20.0, 30.0, 40.0, "Expanded polystyrene");
std::println("");
Carton cartonCopy(carton);   // 使用复制构造函数
std::println("");
std::println("carton 的体积是 {}", carton.volume());
std::println("cartonCopy 的体积是 {}", cartonCopy.volume());
}
```

这将产生以下输出：

```
Box(double, double, double) 被调用。
Carton(double,double,double,string_view) 被调用。
Box() 被调用。
Carton 复制构造函数
carton 的体积是 24000
cartonCopy 的体积是 1
```

一切都不对劲。显然，`cartonCopy` 的体积与 `carton` 不同，但输出也显示了原因。为了复制 `carton` 对象，你调用了 `Carton` 类的复制构造函数。`Carton` 复制构造函数应该复制 `carton` 的 `Box` 子对象，为此它*应该*调用 `Box` 的复制构造函数。然而，输出清楚地表明，实际上调用的是*默认*的 `Box` 构造函数。

如果你不明确告诉 `Carton` 复制构造函数去调用 `Box` 复制构造函数，它就不会这样做。编译器知道它必须为对象 `carton` 创建一个 `Box` 子对象，但如果你不指定如何创建，编译器不会去猜测你的意图——它只会创建一个默认的基类对象。

对此，显而易见的修复方法是在 `Carton` 复制构造函数的初始化列表中调用 `Box` 复制构造函数。只需将复制构造函数定义改为这样：

```
Carton(const Carton& carton) : Box{carton}, m_material{carton.m_material}
{ std::println("Carton 复制构造函数"); }
```

`Box` 复制构造函数被调用，并以 `carton` 对象作为参数。`carton` 对象的类型是 `Carton`，但它同样也是一个完全合格的 `Box` 对象。`Box` 类复制构造函数的参数是对 `Box` 对象的引用，因此编译器会将 `carton` 作为 `Box&` 类型传递，这会导致只有 `carton` 的基类部分被传递给 `Box` 复制构造函数。如果你再次编译并运行该示例，输出将如下所示：

```
Box(double, double, double) 被调用。
Carton(double,double,double,string_view) 被调用。
Box 复制构造函数
Carton 复制构造函数
carton 的体积是 24000
cartonCopy 的体积是 24000
```

输出显示构造函数按正确的顺序被调用。特别是，`Box` 复制构造函数在进入 `Carton` 复制构造函数的主体之前，先初始化了 `carton` 的 `Box` 子对象。作为验证，你可以看到 `carton` 和 `cartonCopy` 对象的体积现在是相同的。

### 派生类中的默认构造函数

你知道，如果你为一个类定义了一个或多个构造函数，编译器将不会提供默认的默认构造函数。你还知道，你可以使用 `default` 关键字告诉编译器无论如何都要插入一个默认构造函数。你可以将 `Ex14_02` 中 `Carton` 类定义的默认构造函数替换为以下语句：

```
Carton() = default;
```

现在，即使你已经定义了其他构造函数，编译器也会提供一个定义。编译器为派生类提供的定义会调用基类构造函数，因此它看起来像这样：

```
Carton() : Box{} {};
```

如果基类没有非 `private` 的默认构造函数，或者其默认构造函数被删除（无论是隐式删除还是使用 `= deleted` 显式删除），那么派生类的默认化默认构造函数将被隐式删除。换句话说，在派生类中添加 `= default` 与添加 `= delete` 效果相同。

为了演示这一点，你可以执行以下步骤。从 `Ex14_02` 开始。首先，将 `Carton` 类的默认构造函数替换为 `Carton() = default;`（如前所述），并移除 `Carton` 中接受 `string_view` 的 `explicit` 构造函数（该构造函数也依赖于 `Box` 的默认构造函数）。接下来，删除 `main()` 程序中调用后一个构造函数的行，但务必保留默认构造 `Carton` 的那一行。之后，你可以通过以下三种方式之一修改 `Box` 类的默认构造函数：要么移除它，要么将其替换为 `Box() = delete;`，要么将其设为 `private`。在任何情况下，`Carton` 类和 `carton` 模块都会继续正常编译（即使使用了默认化的默认构造函数），但 `main()` 函数中对 `Carton` 的默认构造将导致编译错误。此错误通常会告知你，`Carton` 的默认化默认构造函数确实已被隐式删除。

本节讨论的 `Ex14_02` 的不同变体可在线获取，分别为 `Ex14_04`（其中可以无错误地调用 `Carton` 的默认化默认构造函数）以及 `Ex14_04A`、`Ex14_04B` 和 `Ex14_04C`（其中 `Box` 的继承默认构造函数未定义、被删除或不可访问的变体）。



### 继承构造函数

基类的构造函数通常不会在派生类中被继承。这是因为派生类通常需要初始化额外的成员变量，而基类构造函数对此一无所知。不过，你可以通过在派生类中添加 `using` 声明来继承直接基类的构造函数。以下是 `Ex14_02` 中 `Carton` 类的一个版本如何继承 `Box` 类的构造函数：

```
class Carton : public Box
{
using Box::Box;  // 继承 Box 类的构造函数
public:
Carton(double length, double width, double height, std::string_view mat)
: Box{length, width, height}, m_material{mat}
{ std::println("Carton(double, double, double, string_view) called."); }
private:
std::string m_material {"Cardboard"};
};
```

如果 `Box` 类的定义与 `Ex14_02` 中相同，那么 `Carton` 类将继承三个构造函数：`Box(double, double, double)`、`Box(double)` 和 `Box()`。派生类中的构造函数将如下所示：

```
Carton(double length, double width, double height) : Box {length, width, height} {}
explicit Carton(double side) : Box{side} {}
Carton() : Box{} {}
```

每个继承而来的构造函数都具有与基类构造函数相同的参数列表，并在其初始化列表中调用基类构造函数。每个构造函数的主体都是空的。你可以向从直接基类继承构造函数的派生类中添加更多构造函数，正如 `Carton` 类的示例所示。

与常规成员函数不同，（非 `private` 的）构造函数总是使用与基类中相应构造函数相同的访问说明符进行继承。因此，即使 `using Box::Box` 声明位于 `Carton` 类的隐式 `private` 部分，从 `Box` 继承而来的构造函数仍然是 `public` 的。如果 `Box` 类有 `protected` 构造函数，那么它们在 `Carton` 中也会被继承为 `protected` 构造函数。

注意

你可以将构造函数继承声明放在类定义的任何位置。实际上，为了清晰起见，通常会将它们放在类定义的 `public` 部分。我们将 `Carton` 类的该声明放在其隐式 `private` 部分的唯一原因是为了说明此类声明的位置对继承构造函数的访问说明符没有影响。

你可以通过修改 `Ex14_02` 在 `main()` 中创建以下对象来尝试这一点：

```
Carton cart;                                         // 调用继承的默认构造函数
Carton cube { 4.0 };                                 // 调用继承的构造函数
Carton copy { cube };                                // 调用默认拷贝构造函数
Carton carton {1.0, 2.0, 3.0};                       // 调用继承的构造函数
Carton cerealCarton (50.0, 30.0, 20.0, "Chipboard"); // 调用 Carton 类的构造函数
```

最终的程序可在网上找到，名为 `Ex14_05`。`Box` 构造函数中的输出语句将显示，在调用继承的构造函数时，它们确实被调用了。

## 继承下的析构函数

销毁派生类对象涉及派生类析构函数*和*基类析构函数。你可以通过在 `Box` 和 `Carton` 类定义中添加带有输出语句的析构函数来演示这一点。你可以修改 `Ex14_03` 的正确版本中的类定义。将析构函数定义添加到 `Box` 类：

```
// 析构函数
~Box() { std::println("Box destructor"); }
```

以及 `Carton` 类：

```
// 析构函数
~Carton() { std::println("Carton destructor. Material = {}", m_material); }
```

当然，如果类分配了自由存储区内存并将地址存储在原始指针中，那么定义类析构函数对于避免内存泄漏至关重要。`Carton` 析构函数输出材料信息，这样你就可以通过为每个对象分配不同的材料来区分哪个 `Carton` 对象正在被销毁。让我们看看这些类的行为：

```
// Ex14_06.cpp - 类层次结构中的析构函数
import std;
import carton;   // 用于 Carton 类
int main()
{
Carton carton;
Carton candyCarton{50.0, 30.0, 20.0, "SBB"};    // 固体漂白板
std::println("carton volume is {}", carton.volume());
std::println("candyCarton volume is {}", candyCarton.volume());
}
```

以下是输出：

```
Box() called.
Carton() called.
Box(double, double, double) called.
Carton(double,double,double,string_view) called.
carton volume is 1
candyCarton volume is 30000
Carton destructor. Material = SBB
Box destructor
Carton destructor. Material = Cardboard
Box destructor
```

这个练习的重点是观察析构函数的行为。析构函数调用的输出表明了对象销毁的两个方面。首先，你可以看到特定对象的析构函数被调用的顺序，其次，你可以看到对象被销毁的顺序。输出记录的析构函数调用对应以下操作：

| 析构函数输出 | 被销毁的对象 |
| --- | --- |
| `Carton destructor. Material = SBB.` | `candyCarton` 对象 |
| `Box destructor.` | `candyCarton` 的 `Box` 子对象 |
| `Carton destructor. Material = Cardboard.` | `carton` 对象 |
| `Box destructor.` | `carton` 的 `Box` 子对象 |

这表明构成派生类对象的各个对象是按照与创建时*相反*的顺序销毁的。`carton` 对象最先创建，最后销毁；`candyCarton` 对象最后创建，最先销毁。选择这种顺序是为了确保你永远不会得到一个处于非法状态的对象。一个对象只有在被定义之后才能被使用——这意味着任何给定的对象只能包含指向（或引用）已经创建好的对象的指针（或引用）。通过在可能指向（或引用）它的任何对象*之前*销毁给定对象，可以确保析构函数的执行不会导致任何无效的指针或引用。

因此，派生类对象的析构函数调用顺序与该对象的构造函数调用顺序相反。派生类析构函数首先被调用，然后基类析构函数被调用，正如示例所示。图 14-6 展示了一个三层类层次结构的情况。

![](img/326945_7_En_14_Fig6_HTML.png)

一个类的层次结构图。类 foodcarton 公有继承 carton，包含 carton 子对象和 box 子对象；类 carton 公有继承 box，包含 box 子对象；类 box 是基类。这是析构函数序列。构造函数序列则相反。

图 14-6

派生类对象的析构函数调用顺序



## 重复的成员变量名

基类和派生类可能各自拥有同名的成员变量。更糟糕的是，基类与间接基类中也可能出现同名变量。当然，这种情况容易造成混淆，你绝不应在自己的类中刻意制造这种设计。然而，某些情况或疏忽可能导致不幸的命名冲突，有时无法通过重命名冲突实体来解决。那么，当基类和派生类的成员变量同名时会发生什么？

名称重复并不妨碍继承，你可以区分基类和派生类中同名的成员。假设你有一个定义如下的 `Base` 类：

```
class Base
{
public:
Base(int value = 10) : m_value{value} {}    // 构造函数
protected:
int m_value;
};
```

该类仅包含一个成员变量 `m_value` 和一个构造函数。你可以从 `Base` 派生一个 `Derived` 类，如下所示：

```
class Derived : public Base
{
public:
Derived(int value = 20) : m_value{value} {}  // 构造函数
int total() const;                           // 成员变量的总值
protected:
int m_value;
};
```

派生类有一个名为 `m_value` 的成员变量，同时也会继承基类的 `m_value` 成员。可以看到，这已经开始变得令人困惑！我们将通过编写 `total()` 函数的定义，展示如何在派生类中区分这两个名为 `m_value` 的成员。在派生类成员函数内部，单独的 `m_value` 指的是在该作用域内声明的成员，即派生类成员。基类成员在另一个作用域中声明，要从派生类成员函数访问它，必须使用基类名称限定成员名。因此，你可以这样编写 `total()` 函数：

```
int Derived::total() const
{
return m_value + Base::m_value;
}
```

表达式 `Base::m_value` 引用基类成员，而单独的 `m_value` 引用在 `Derived` 类中声明的成员。

## 重复的成员函数名

当基类和派生类的成员函数同名时会发生什么？这涉及两种情况。第一种是函数同名但参数列表不同。虽然函数签名不同，但这*并非*函数重载的情况。这是因为重载函数必须在同一作用域内定义，而每个类（基类或派生类）都定义了一个独立的作用域。事实上，作用域是理解这种情况的关键。派生类成员函数会*隐藏*同名的继承成员函数。因此，当基类和派生类成员函数同名时，如果你想访问基类成员函数，必须通过 `using` 声明将基类成员函数的限定名称引入派生类的作用域。之后，派生类对象可以调用这两个函数中的任意一个，如图 14-7 所示。

![](img/326945_7_En_14_Fig7_HTML.png)

13 行伪代码展示了类 base 具有公共成员，使用 doThat 函数；类 derived 具有公共基类，也使用 doThat 函数。类 base 和类 derived 的成员函数同名。类 derived 继承了具有相同成员函数的类 base。

图 14-7

继承与成员函数同名的函数

第二种可能性是两个函数具有相同的函数签名。你仍然可以通过使用类名作为基类函数的限定符来区分继承的函数和派生类函数：

```
Derived object;            // 对象声明
object.Base::doThat(3);    // 调用函数的基类版本
```

关于后一种情况，目前我们能讨论的内容远不止这些。这个主题与*函数覆盖*密切相关，而函数覆盖又与多态性紧密相关。我们将在下一章更深入地探讨这个问题。

## 多重继承

到目前为止，你的派生类都派生自*单个*直接基类。然而，你并不局限于这种结构。一个派生类可以根据应用需求拥有任意多个直接基类。这被称为*多重继承*，与之相对的是使用单个基类的*单继承*。这为继承带来了巨大的潜在复杂性，这或许就是多重继承的使用频率远低于单继承的原因。由于复杂性，最好谨慎使用多重继承。我们仅解释多重继承工作原理的基本概念。

### 多个基类

多重继承涉及使用两个或多个基类来派生一个新类，因此情况会立即变得更加复杂。派生类是其基类的特化这一概念，在这种情况下意味着派生类定义的对象同时是两个或多个不同且独立的类类型的特化。在实践中，多重继承很少以这种方式使用。更常见的是，多个基类用于将基类的特性组合在一起，形成一个包含其基类功能的复合对象，有时被称为*混入*编程。这通常是为了实现上的便利，而不是反映对象之间的任何特定关系。例如，你可能考虑某种编程接口——比如用于图形编程。一个全面的接口可以打包在一组类中，每个类定义了一个自包含的接口，提供某种特定功能，例如绘制二维形状。然后，你可以使用这些类中的几个作为基类，创建一个新类，精确提供应用程序所需的功能集。

为了探讨多重继承的一些影响，我们将从一个包含 `Box` 和 `Carton` 类的层次结构开始。假设你需要一个表示食品包装的类，例如一盒麦片。可以通过单继承来实现，从 `Carton` 类派生一个新类，并添加一个成员变量来表示内容（类似于图 14-1 所示），但你也可以使用图 14-8 所示的层次结构来实现。

![](img/326945_7_En_14_Fig8_HTML.png)

多重继承的类图。类 cereal pack 具有公共 carton 和公共 Food Container，派生自两个基类：类 carton（具有公共 box，而 box 派生自单个基类 box）和类 Food Container。

图 14-8

多重继承示例

`CerealPack` 类的定义如下：

```
class CerealPack : public Carton, public FoodContainer
{
// 类的详细信息...
};
```

每个基类在类头部的冒号后指定，基类之间用逗号分隔。每个基类都有自己的访问说明符，如果省略访问说明符，则默认为 `private`，与单继承相同。`CerealPack` 类将继承*两个*基类的*所有*成员，因此这将包括间接基类 `Box` 的成员。与单继承的情况一样，每个继承成员的访问级别由两个因素决定：基类中成员的访问说明符和基类访问说明符。一个 `CerealPack` 对象包含两个子对象：一个 `FoodContainer` 子对象和一个 `Carton` 子对象，而 `Carton` 子对象又包含一个 `Box` 类型的子对象。



### 继承成员的歧义性

多重继承可能会引发问题。我们将构建一个示例来展示可能遇到的各种复杂情况。`Box` 类与 `Ex14_02` 中的相同，但我们将对该示例中的 `Carton` 类稍作扩展：

```
export class Carton : public Box
{
public:
// 与 Ex14_02 相同的 4 个构造函数（均包含输出语句）...
// 一个新构造函数
Carton(double l, double w, double h, std::string_view m, double density, double thickness)
: Carton{l, w, h, m}
{
m_thickness = thickness; m_density = density;
std::println("Carton(double, double, double, string_view, double, double) called.");
}
// 拷贝构造函数
Carton(const Carton& carton) : Box{carton}, m_material{carton.m_material},
m_thickness{carton.m_thickness}, m_density{carton.m_density}
{
std::println("Carton copy constructor");
}
// 析构函数
~Carton()
{
std::println("Carton destructor. Material = {}", m_material);
}
double getWeight() const
{
return 2.0 * (m_length * m_width + m_width * m_height + m_height * m_length)
* m_thickness * m_density;
}
private:
std::string m_material {"Cardboard"};
double m_thickness {0.125};   // 材料厚度，单位英寸
double m_density {0.2};       // 材料密度，单位磅/立方英寸
};
```

我们添加了两个成员变量，用于记录制作 `Carton` 对象的材料厚度和密度；一个允许设置所有成员变量的新构造函数；以及一个新的成员函数 `getWeight()`，用于计算空 `Carton` 对象的重量。新构造函数在其初始化列表中调用了另一个 `Carton` 类的构造函数，因此它是一个委托构造函数，正如你在第 12 章中所见。委托构造函数不能在初始化列表中包含其他初始化项，因此 `m_density` 和 `m_thickness` 的值必须在构造函数体内设置。

`FoodContainer` 类将描述食品（例如早餐麦片）的相关属性，这些食品可以装在纸盒中。该类将拥有三个成员变量，分别用于存储内容物的名称、体积和密度。以下是类定义，我们将其从一个恰如其分地命名为 `food` 的模块中导出：

```
// food.cppm – FoodContainer 类
export module food;
import std;
export class FoodContainer
{
public:
FoodContainer() { std::println("FoodContainer() called."); }
FoodContainer(std::string_view name) : name {name}
{ std::println("FoodContainer(string_view) called."); }
FoodContainer(std::string_view name, double density, double volume)
: name {name}, density {density}, volume {volume}
{ std::println("FoodContainer(string_view,double,double) called."); }
~FoodContainer() { std::println("FoodContainer destructor"); }
double getWeight() const { return volume * density; }
protected:
std::string name {"cereal"};  // 食品类型
double volume {};             // 立方英寸
double density {0.03};        // 磅/立方英寸
};
```

除了构造函数和析构函数，该类还有一个 `public` 成员函数 `getWeight()`，用于计算内容物的重量。

请注意，我们故意没有遵循常规惯例：我们没有为所有成员变量名称添加 `m_` 前缀，也没有将这些变量设为 `private`。我们这样做仅仅是为了在后续说明一些潜在问题。你可能还注意到，`FoodContainer` 构造函数中的两个成员初始化列表，使用与参数完全相同的名称来初始化三个成员变量。这仅仅是为了说明这是可行的——但绝不是推荐的做法！

我们将以 `Carton` 和 `FoodContainer` 类作为 `public` 基类来定义 `CerealPack` 类：

```
// cereal.cppm - 定义一盒麦片的类
export module cereal;
import std;
import carton;
import food;
export class CerealPack : public Carton, public FoodContainer
{
public:
CerealPack(double length, double width, double height, std::string_view cerealType)
: Carton {length, width, height, "Chipboard"}, FoodContainer {cerealType}
{
std::println("CerealPack constructor");
FoodContainer::volume = 0.9 * Carton::volume();   // 设置食品容器的体积
}
~CerealPack()
{
std::println("CerealPack destructor");
}
};
```

该类同时继承自 `Carton` 和 `FoodContainer` 类。构造函数仅需要外部尺寸和麦片类型。`Carton` 对象的材料在初始化列表的 `Carton` 构造函数调用中设置。一个 `CerealPack` 对象将包含两个子对象，分别对应两个基类。每个子对象都通过 `CerealPack` 构造函数初始化列表中的构造函数调用进行初始化。请注意，`FoodContainer` 类的 `volume` 成员变量默认值为零，因此在 `CerealPack` 构造函数体内，该值是根据纸盒的尺寸计算得出的。此处必须对从 `FoodContainer` 类继承的 `volume` 成员变量的引用进行限定，因为它与通过 `Carton` 从 `Box` 继承的函数名称相同。你可以通过此处及其他类中的输出语句，追踪构造函数和析构函数的调用顺序。

现在我们尝试创建一个 `CerealPack` 对象，并使用以下简单程序计算其体积和重量：

```
// Ex14_07 - 使用多重继承 - 无法编译！
import std;
import cereal;       // 用于 CerealPack 类
int main()
{
CerealPack cornflakes {8.0, 3.0, 10.0, "Cornflakes"};
std::println("cornflakes volume is {:.3}", cornflakes.volume());
std::println("cornflakes weight is {:.3}", cornflakes.getWeight());
}
```

不幸的是，这里存在一个问题。程序无法编译。困难在于我们在基类中愚蠢地使用了一些非唯一的函数名称。名称 `volume` 作为函数从 `Box` 继承，同时又作为成员变量从 `FoodContainer` 继承；而 `getWeight()` 函数则从 `Carton` 和 `FoodContainer` 继承到了 `CerealPack` 类中。因此，这里存在不止一个歧义问题。

当然，在编写用于继承的类时，首先应避免重复成员名称。解决此问题的理想方案是重写你的类。如果你无法重写这些类——例如，基类来自某个库——那么你将被迫在 `main()` 中限定函数名称。你可以修改 `main()` 中的输出语句以使代码正常工作：

```
std::println("cornflakes volume is {:.3}", cornflakes.Carton::volume());
std::println("cornflakes weight is {:.3}", cornflakes.FoodContainer::getWeight());
```

经过此修改，程序将能够编译并运行，并产生以下输出：

```
Box(double, double, double) called.
Carton(double,double,double,string_view) called.
FoodContainer(string_view) called.
CerealPack constructor
cornflakes volume is 240
cornflakes weight is 6.48
CerealPack destructor
FoodContainer destructor
Carton destructor. Material = Chipboard
Box destructor
```

从输出中可以看出，这种麦片能让你的一天有个扎实的开始——单包重量就超过六磅。你还可以看到，构造函数和析构函数的调用顺序与单继承情况下的模式相同。构造函数从最基类到最派生类沿层次结构向下运行，而析构函数则按相反顺序运行。`CerealPack` 对象在其继承链的两个分支上都有子对象，并且所有这些子对象的构造函数都参与了 `CerealPack` 对象的创建过程。



另一种让 `Ex14_07` 编译通过的方法，是向两个基类中的任意一个添加引用类型转换（我们转换为引用而非类类型本身，以避免创建新对象）：

```
std::println("cornflakes volume is {:.3}", static_cast(cornflakes).volume());
std::println("cornflakes weight is {:.3}",
static_cast(cornflakes).getWeight());
```

按照此思路编写的可运行版本，可在代码下载中找到，文件名为 `Ex14_07A`。

然而，我们当前 `CerealPack` 类的用户必须始终使用这些笨拙的变通方法来消除 `volume()` 和 `getWeight()` 成员的歧义，这显然非常不便。幸运的是，即使无法重命名这些成员（无论出于何种原因），你也可以防止这种情况发生。`using` 关键字允许你一劳永逸地明确规定：`CerealPack` 的体积应始终使用 `Carton` 的 `volume()` 成员计算，而其重量应始终使用 `FoodContainer` 的 `getWeight()` 成员计算。`CerealPack` 类的定义随后变为如下形式（参见 `Ex14_07B`）：

```
export class CerealPack : public Carton, public FoodContainer
{
public:
// 构造函数和析构函数与之前相同...
using Carton::volume;
using FoodContainer::getWeight;
};
```

在本章前面部分，你曾遇到过类似使用 `using` 关键字从基类继承构造函数的情况。在此场景中，你使用它来精挑细选，指定多重继承的成员函数应从哪个基类继承。现在，`CerealPack` 的用户——或者更通俗地说，早餐食用者——可以简单地这样编写代码：

```
std::println("cornflakes volume is {:.3}", cornflakes.volume());
std::println("cornflakes weight is {:.3}", cornflakes.getWeight());
```

显然，当对于应使用哪个多重继承的成员有明确答案时，最后这种方案是首选。如果在类定义中就已经消除了继承的歧义，就能避免类的用户费力去处理那些必然会出现的编译器错误。

### 重复继承

前面的示例演示了当基类的成员名称重复时，歧义是如何产生的。多重继承中另一种歧义情况是，当派生对象包含某个基类的多个子对象版本时。你不能将一个类多次用作直接基类，但最终可能会导致*间接*基类的重复。假设 `Ex14_07` 中的 `Box` 和 `FoodContainer` 类本身派生自一个名为 `Common` 的类。图 14-9 展示了所创建的类层次结构。

![](img/326945_7_En_14_Fig9_HTML.png)

一个类图。类 CerealPack 公有继承自 Carton 和 FoodContainer；Carton 公有继承自 Box；FoodContainer 公有继承自 Common；Box 公有继承自 Common。

图 14-9
派生类中的重复基类

`CerealPack` 类继承了 `FoodContainer` 和 `Carton` 两个类的所有成员。`Carton` 类继承了 `Box` 类的所有成员，而 `Box` 和 `FoodContainer` 类都继承了 `Common` 类的成员。因此，如图 14-9 所示，`Common` 类在 `CerealPack` 类中被重复了。这对 `CerealPack` 类型对象的影响是：每个 `CerealPack` 对象都将包含两个 `Common` 类型的子对象。这种由重复继承引起的复杂性和歧义性通常被称为*菱形问题*——得名于类似图 14-9 的继承图形状。

可以想象，你实际上可能*允许* `Common` 类的重复。在这种情况下，你必须限定对 `Common` 类成员的每次引用，以便编译器能够判断你在特定实例中引用的是哪个继承而来的成员。你可以使用 `Carton` 和 `FoodContainer` 类名作为限定符来实现这一点，因为这两个类各自包含一个唯一的 `Common` 类型子对象。当然，在创建 `CerealPack` 对象时调用 `Common` 类的构造函数，你也需要使用限定符来指定正在初始化的是两个基对象中的哪一个。

不过，更典型的情况是，你希望*防止*基类的重复，那么让我们来看看如何做到这一点。

### 虚基类

为了避免基类的重复，你必须向编译器指明该基类在派生类中应仅出现一次。你可以通过使用 `virtual` 关键字将类指定为*虚基类*来实现。`FoodContainer` 类可以这样定义：

```
export class FoodContainer : public virtual Common
{
...
};
```

`Box` 类也需要使用虚基类来定义：

```
export class Box : public virtual Common
{
...
};
```

现在，任何将 `FoodContainer` 和 `Box` 类作为直接或间接基类使用的类，将照常继承基类的其他成员，但只会继承 `Common` 类的一个实例。派生出的 `CerealPack` 类将只继承 `Common` 基类的一个实例。由于 `CerealPack` 类中没有 `Common` 成员的重复，因此在派生类中引用这些成员时，无需对成员名称进行限定。



## 在相关类类型之间进行转换

每个派生类对象内部都包含一个基类子对象，等待被提取出来。从派生类型到其基类型的转换始终是合法且自动的。以下是一个 `Carton` 对象的定义：

```
Carton carton{40, 50, 60, "Corrugated fiberboard"};
```

我们已经看到两种将该对象转换为 `Box` 类型基类对象的方法。第一种是通过拷贝构造函数：

```
Box box{carton};
```

第二种是拷贝赋值（参见第 13 章）：

```
Box box;
box = carton;
```

这两种方法都将 `carton` 对象转换为一个新的 `Box` 类型对象，并将其副本存储在 `box` 中。所使用的赋值运算符是 `Box` 类的默认赋值运算符。当然，只会用到 `carton` 中的 `Box` 子对象部分；`Box` 对象没有空间容纳 `Carton` 特有的成员变量。这种效果被称为*对象切片*，可以理解为 `Carton` 特有的部分被切掉并丢弃了。

警告

对象切片通常需要警惕，因为它可能在你并不希望派生类对象的派生成员被切掉时发生。在下一章中，你将学习一种机制，该机制允许在处理指向基类对象的指针或引用时，保留派生类的成员甚至行为。

只要不存在歧义，沿类层次结构向上（即朝向基类）的转换就是合法且自动的。当两个基类各自包含相同类型的子对象时，就可能产生歧义。例如，如果你使用包含两个 `Common` 子对象的 `CerealPack` 类定义（如上一节所示），并初始化一个 `CerealPack` 对象 `cornflakes`，那么以下代码将产生歧义：

```
Common common{cornflakes};
```

编译器将无法确定 `cornflakes` 的转换目标是 `Carton` 的 `Common` 子对象，还是 `FoodContainer` 的 `Common` 子对象。解决方案是将 `cornflakes` 强制转换为 `Carton&` 或 `FoodContainer&`。示例如下：

```
Common common{static_cast<Carton&>(cornflakes)};
```

你无法获得沿类层次结构向下（即朝向更特化的类）的自动转换。`Box` 对象不包含任何关于可能从 `Box` 派生的类类型的信息，因此这种转换没有合理的解释。

## 本章小结

在本章中，你学习了如何基于一个或多个现有类定义新类，以及类继承如何决定派生类的构成。继承是面向对象编程的基本特征，它使得多态成为可能（多态是下一章的主题）。本章需要掌握的重点包括：

*   一个类可以从一个或多个基类派生，在这种情况下，派生类会继承其所有基类的成员。

*   单继承涉及从一个基类派生一个类。多继承涉及从两个或多个基类派生一个类。

*   对派生类继承成员的访问权限由两个因素控制：基类中成员的访问说明符，以及派生类声明中基类的访问说明符。

*   派生类的构造函数负责初始化该类的*所有*成员。这通常涉及调用基类的构造函数来初始化所有继承的成员。

*   创建派生类对象时，始终会调用所有直接和间接基类的构造函数，这些构造函数在派生类构造函数执行之前按顺序调用（从最基类到最直接的基类）。

*   派生类构造函数可以（并且通常应该）在其初始化列表中显式调用其直接基类的构造函数。如果没有显式调用，则会调用基类的默认构造函数。例如，派生类中的拷贝构造函数应始终调用所有直接基类的拷贝构造函数。

*   在派生类中声明的成员名称，如果与继承的成员名称相同，则会隐藏继承的成员。要访问被隐藏的成员，请使用作用域解析运算符，用其类名限定该成员名称。

*   你不仅可以使用 `using` 来创建类型别名，还可以用于继承构造函数（始终与基类中的访问权限相同）、修改其他继承成员的访问权限，或者继承那些本会被派生类中同名但不同签名的函数所隐藏的函数。

*   当一个具有两个或多个直接基类的派生类包含两个或多个同一类的继承子对象时，可以通过将该重复类声明为虚基类来避免重复。

练习题

以下练习让你能够尝试应用本章所学的内容。如果遇到困难，请回顾本章内容寻求帮助。如果仍然无法解决，你可以从 Apress 网站 ([`https://www.apress.com/gp/services/source-code`](https://www.apress.com/gp/services/source-code)) 下载解决方案，但这应该是最后的手段。

练习 14-1。定义一个名为 `Animal` 的基类，其中包含两个私有成员变量：一个用于存储动物 `m_name` 的字符串（例如“Fido”或“Yogi”），以及一个名为 `m_weight` 的整型成员，用于存储动物的体重（以磅为单位）。同时包含一个公有成员函数 `who()`，该函数输出一条消息，给出 `Animal` 对象的名称和体重。以 `Animal` 为公有基类，派生两个名为 `Lion` 和 `Aardvark` 的类。编写一个 `main()` 函数，创建 `Lion` 和 `Aardvark` 对象（例如，400 磅的“Leo”和 50 磅的“Algernon”），并通过为派生类对象调用 `who()` 成员，证明该成员在两个派生类中均被继承。

练习 14-2。将 `Animal` 类中 `who()` 函数的访问说明符更改为 `protected`，但保持类的其余部分不变。现在修改派生类，使得原始的 `main()` 函数无需改动仍能正常工作。

练习 14-3。在上一练习的解决方案中，将基类 `who()` 成员的访问说明符改回 `public`，并在每个派生类中实现 `who()` 函数，使得输出消息也能标识出类的名称。修改 `main()` 函数，为每个派生类对象调用基类和派生类版本的 `who()`。

练习 14-4。定义一个 `Person` 类，其中包含用于存储个人年龄、姓名和性别的成员变量。从 `Person` 派生一个 `Employee` 类，该类添加一个用于存储员工编号的成员变量。从 `Employee` 派生一个 `Executive` 类。每个派生类都应定义一个成员函数 `who()`，用于显示关于其自身的信息。在此练习中，请仔细考虑适当的数据隐藏和访问说明符。在此特定应用中，隐私问题禁止暴露个人详细信息，但对象 `who()` 成员打印的信息除外。每个类可以明确决定在那里暴露什么信息。（姓名和类型即可——类似于“Fred Smith 是一名 Employee。”）此外，不允许更改姓名或性别，但允许年龄增长和过生日。编写一个 `main()` 函数，生成一个包含五名高管的向量和一个包含五名普通员工的向量，并显示他们的信息。此外，通过调用从 `Employee` 类继承的成员函数来显示高管的信息。



