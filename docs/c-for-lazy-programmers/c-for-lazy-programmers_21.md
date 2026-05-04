# 21. 虚函数与多重继承

虚函数和多重继承在我编写的大多数类中并不常见——但当我需要它们时，我就真的需要它们。



## 虚函数

**多态**本质上就是用同一个词表达不同的含义。我们一直在使用它。以运算符 `+` 为例，我们用它来对 `int` 类型、`double` 类型以及 `string` 类型进行加法运算。这些操作在概念上相似，但在机器层面执行方式截然不同。

另一个例子是函数 `start`，它可以应用于汽车、飞机或割草机。每种情况下，函数体都会不同（转动钥匙、执行飞行检查、拉动启动绳），但函数名是相同的。

考虑一下在计算机屏幕上绘制二维图形时可能需要的类：圆形、矩形、正方形，或许还有文本块。这些图形有很多共同点：位置、颜色，以及绘制和移动的能力。我们可以将这些共同特性称为“形状”特性，并创建一个 `Shape` 类来容纳它们（图 21-1）。

图 21-1 建立了类的层次结构，示例 21-1 和 21-2 展示了一些相关的类定义。

```
//Shape 类，用于 SSDL 库
//            -- 摘自《C++ for Lazy Programmers》
#ifndef SHAPE_H
#define SHAPE_H
#include "SSDL.h"
struct Point2D  //如果这是一个功能完整的类，生活会轻松很多
{               //  包含运算符+、=等……但这留作练习。
int x_, y_;     
};
class Shape
{
public:
Shape(int x = 0, int y = 0, const char* text = "");
Shape(const Shape& other)           { *this = other;        }
virtual ~Shape() { if (description_) delete[] description_; }
//颜色
void  setColor(const SSDL_Color& c) { color_ = c;           }
const SSDL_Color&  color   () const { return color_;        }
//访问函数
const Point2D&  location   () const { return location_;     }
const char*     description() const { return description_;  }
//绘制
void   drawAux() const;
void   draw   () const
{
SSDL_SetRenderDrawColor(color()); drawAux();
}
//移动
void moveBy(int deltaX, int deltaY)
{
moveTo(location_.x_ + deltaX, location_.y_ + deltaY);
}
void moveTo(int x, int y)
{
location_.x_ = x;    //这里用 Point2D::operator=会很有帮助！
location_.y_ = y;
}
private:
Point2D    location_;
SSDL_Color color_;
char*      description_;  //使用 char*而非 std::string 有助于
//说明本章内容如何影响动态内存
void copy(const char*);   //用于复制描述信息
};
#endif
示例 21-1
shape.h
```

![../images/477913_1_En_21_Chapter/477913_1_En_21_Fig1_HTML.png](img/477913_1_En_21_Fig1_HTML.png)

图 21-1

*Shape* 的层次结构

`Shape` 包含了所有形状共有的内容，例如 `color_`。注意函数 `draw`：它使用 `SSDL_SetRenderDrawColor` 告诉 SSDL 开始使用该 `Shape` 的颜色，然后调用 `drawAux`，这是一个执行实际绘图的“辅助”函数。`drawAux` 对于 `Circle`（将使用 `SSDL_RenderDrawCircle`）、`Text`（将调用 `SSDL_RenderText`）等会有所不同。`Circle` 的 `drawAux` 如示例 21-2 所示。

```
//Circle 类，用于 SSDL 库
//       -- 摘自《C++ for Lazy Programmers》
#ifndef CIRCLE_H
#define CIRCLE_H
#include "shape.h"
class Circle: public Shape
{
public:
Circle () : radius_ (0)  {}
Circle (const Circle& c) { *this = c; }
Circle (int x, int y, int theRadius, const char* txt="") :
Shape (x, y, txt), radius_ (theRadius)
{
}
const Circle& operator= (const Circle& c)
{
Shape::operator=(c); radius_ = c.radius(); return *this;
}
int radius () const { return radius_; }
void drawAux() const
{
SSDL_RenderDrawCircle (location().x_, location().y_, radius());
}
private:
int radius_;
};
#endif
示例 21-2
circle.h
```

这段代码无法工作：编译器抱怨在 `Shape::draw` 中调用的 `Shape::drawAux` 没有被编写。它是对的。`Circle` 的 `drawAux` 已经编写，但 `Shape::draw` 对 `Circle` 的函数一无所知。

我们需要一种方法，让 `Shape::draw` 调用 `drawAux` 的*正确*版本：对于 `Circle` 调用 `Circle::drawAux`，对于 `Text` 调用 `Text::drawAux`，依此类推。

解决方案是：**虚函数**。

```
class Shape
{
public:
...
virtual void drawAux ();
...
};
示例 21-3
带有虚函数的 Shape 类
```

在示例 21-3 的版本中，我们告诉 `Shape` 类：“每当你调用 `drawAux` 时，如果有子类的版本，就使用子类的版本。”

需要告诉 `Circle` 它的 `drawAux` 正在覆盖一个虚函数，所以我们也要这样做（示例 21-4）。^(⁶¹)

```
class Circle: public Shape
{
...
void drawAux () const override;
...
};
示例 21-4
带有 override 说明符的 Circle 类
```

### 幕后原理

以前，给定类的对象只存储数据成员（图 21-2）。它不会将成员函数与对象一起存储在内存中，因为这会浪费空间。

![../images/477913_1_En_21_Chapter/477913_1_En_21_Fig2_HTML.png](img/477913_1_En_21_Fig2_HTML.png)

图 21-2

使用虚函数之前的 *Circle* 对象

但现在，对象还包含了任何虚函数的地址（图 21-3），因此它能记住要调用哪个版本。

![../images/477913_1_En_21_Chapter/477913_1_En_21_Fig3_HTML.png](img/477913_1_En_21_Fig3_HTML.png)

图 21-3

使用虚函数的 *Circle* 对象

我们增加了一些开销：每个 `Circle` 中为 `drawAux` 函数增加了一个额外的指针。但这是很小的开销——无需担心。

### 纯虚函数与抽象基类

下一个问题：我们到底该如何编写 `Shape::draw()`？

除非我们指定它是哪种*类型*的 `Shape`——除非它是 `Circle` 或其他子类——否则这个问题没有答案。所以我们将采取简单的方法：我们不会为 `Shape` 编写它，而是告诉编译器：“你不能拥有一个仅仅是 `Shape` 的 `Shape`，而这个函数就是原因。”示例 21-5 展示了如何实现。

```
class Shape
{
public:
...
virtual void drawAux ()=0;
...
};
示例 21-5
带有纯虚函数的 Shape 类。这使得 Shape 成为一个“抽象”类
```

通过添加 `=0`，我们将 `drawAux` 变成了一个**纯虚函数**，并将 `Shape` 变成了一个**抽象类**，这意味着你不能用它来声明变量：

```
Shape myShape;    //不行，不能这样做，编译器会阻止你
Circle myCircle;  //没问题：它是一个形状，但也是一个 Circle，
//   并且我们可以为 Circle 调用 drawAux
```



### 为什么虚函数通常意味着使用指针

示例 21-6 展示了一些我们可能想对 `Shape` 执行的操作：将它们放入一个向量中，并对向量中的每个 `Shape` 执行某些操作（例如 `draw()`）。

```
//Program to show, and move, the Olympics symbol
//It uses Circle, and a subclass of Shape called Text
//           -- from _C++ for Lazy Programmers_
#include 
#include "circle.h"
#include "text.h"
int main (int argc, char** argv)
{
SSDL_SetWindowSize (500, 300); //make smaller window
//Create Olympics symbol
std::vector olympicSymbol;
enum {RADIUS = 50};
//consisting of five circles
olympicSymbol.push_back (Circle ( 50,  50, RADIUS));
olympicSymbol.push_back (Circle (150,  50, RADIUS));
olympicSymbol.push_back (Circle (250,  50, RADIUS));
olympicSymbol.push_back (Circle (100, 100, RADIUS));
olympicSymbol.push_back (Circle (200, 100, RADIUS));
//plus a label
olympicSymbol.push_back (Text (150,150,"Games of the Olympiad"));
//color those circles (and the label)
SSDL_Color olympicColors[] = { BLUE,
SSDL_CreateColor (0, 255, 255) /*yellow*/,
BLACK, GREEN, RED, BLACK };
for (unsigned int i = 0; i < olympicSymbol.size(); ++i)
olympicSymbol[i].setColor (olympicColors [i]);
//do a game loop
while (SSDL_IsNextFrame ())
{
SSDL_DefaultEventHandler ();
SSDL_RenderClear (WHITE);      //clear the screen
//draw all those shapes
for (unsigned int i = 0; i < olympicSymbol.size(); ++i)
olympicSymbol[i].draw ();
//move all those shapes
for (unsigned int i = 0; i < olympicSymbol.size(); ++i)
olympicSymbol[i].moveBy (1, 1);
}
return 0;
}
示例 21-6
一个（不成功的）尝试使用 `Shape` 序列
```

这看起来合理：创建一个 `Shape` 序列，然后绘制它们。但这样行不通。原因之一是 `Shape` 现在是一个抽象类；既然你不能创建一个仅仅是 `Shape` 的对象，你当然也不能创建一个由它们组成的向量。

另一个原因是，例如 `olympicSymbol[0]` 只有存储单个 `Shape` 的空间。这意味着它只有存放 `color_`、`location_`、`description_` 以及一个指向 `drawAux` 的指针的空间。你要把 `Circle` 的 `radius_` 存放在哪里？`Text` 对象的 `contents_` 呢？根本没有空间！

要解决这个问题，我们需要动态内存。是的，我知道：懒惰的程序员会避免使用动态内存，因为它容易出错且编写起来更困难。但有时你不得不使用它。在这种情况下，当你使用 `new` 创建一个 `Circle` 时，它会分配所需的内存大小。

示例 21-7 展示了如何实现。这与我们之前使用动态内存的方式略有不同：之前，我们需要一个数组，所以我们使用 `[]`：`char* str = new char [someSize]`，并用 `delete [] str` 来清理。这次，每次分配一个 `Shape`，我们只分配*一个* `Shape`。所以我们省略了 `[]`：使用 `new Circle` 而不是 `new Circle []`；使用 `delete` 而不是 `delete []`。

我们将在下一章中获得更多关于分配/释放单个元素的练习。

```
//Program to show, and move, the Olympics symbol
//It uses Circle, and a subclass of Shape called Text
//           -- from _C++ for Lazy Programmers_
#include 
#include "circle.h"
#include "text.h"
int main (int argc, char** argv)
{
SSDL_SetWindowSize (500, 300); //make smaller window
//Create Olympics symbol
std::vector olympicSymbol;
enum {RADIUS = 50};
//consisting of five circles
olympicSymbol.push_back (new Circle ( 50,  50, RADIUS));
olympicSymbol.push_back (new Circle (150,  50, RADIUS));
olympicSymbol.push_back (new Circle (250,  50, RADIUS));
olympicSymbol.push_back (new Circle (100, 100, RADIUS));
olympicSymbol.push_back (new Circle (200, 100, RADIUS));
//plus a label
olympicSymbol.push_back
(new Text (150,150,"Games of the Olympiad"));
//color those circles (and the label)
SSDL_Color olympicColors[] = { BLUE,
SSDL_CreateColor (0, 255, 255) /*yellow*/,
BLACK, GREEN, RED, BLACK };
for (unsigned int i = 0; i < olympicSymbol.size(); ++i)
(*olympicSymbol[i]).setColor (olympicColors [i]);
//do a game loop
while (SSDL_IsNextFrame ())
{
SSDL_DefaultEventHandler ();
SSDL_RenderClear (WHITE);      //clear the screen
//draw all those shapes
for (unsigned int i = 0; i < olympicSymbol.size(); ++i)
(*olympicSymbol[i]).draw ();
//move all those shapes
for (unsigned int i = 0; i < olympicSymbol.size(); ++i)
(*olympicSymbol[i]).moveBy (1, 1);
}
//Done with our dynamic memory -- throw it back!
for (unsigned int i = 0; i < olympicSymbol.size(); ++i)
delete olympicSymbol [i];
return 0;
}
示例 21-7
一个成功使用 `Shape` 向量来显示和移动复杂符号的程序。输出结果见图 21-4
```

![../images/477913_1_En_21_Chapter/477913_1_En_21_Fig4_HTML.jpg](img/477913_1_En_21_Fig4_HTML.jpg)

图 21-4

示例 21-7 中奥运符号程序的输出

在这段代码中，我们维护的向量类型不是 `Shape`，而是 `Shape*`。这样，当我们使用 `new` 创建一个 `Circle` 或 `Text` 时，它可以为我们分配一块大小恰好适合该子类的内存。

由于 `olympicSymbol[i]` 是一个指针，我们不再写 `olympicSymbol[i].draw ()`，而是写 `(*olympicSymbol[i]).draw ()`。^(⁶²)

最后，与使用动态内存时一样，我们在使用完毕后用 `delete` 将内存归还。

为了确保*所有*内存都被归还，我们需要下一节的内容。



### 虚析构函数

考虑示例 21-7 中使用的 `Text` 对象，即包含“Games of the Olympiad.”的那个对象。示例 21-8 展示了它的实现。

```
//Text 类，用于 SSDL 库
//            ——摘自《C++ for Lazy Programmers》
#ifndef TEXT_H
#define TEXT_H
#include "shape.h"
class Text: public Shape
{
public:
Text (const char* txt = "")    { copy (txt);      }
Text (const Text& other) : Shape (other)
{
copy (other.contents_);
}
Text (int x, int y, const char* txt = "") : Shape(x, y)
{
copy(txt);
}
~Text () override { if (contents_) delete contents_; }
const Text& operator=(const Text& other);
const char* contents () const { return contents_; }
void drawAux         () const override
{
SSDL_RenderText (contents_, location().x_, location().y_);
}
private:
char* contents_;
void copy (const char* txt);//用于复制 contents_
};
#endif
示例 21-8
text.h
```

它使用动态内存来分配其字符数组。自然，当我们使用完毕后，需要将其释放。但 `main` 中本应执行此操作的语句——

```
for (int i = 0; i < olympicSymbol.size(); ++i)
delete olympicSymbol [i];
```

——却未能做到。`olympicSymbol [i]` 是一个指向 `Shape` 的指针，而非指向 `Text`；因此它只会删除属于 `Shape` 的内容。它并不知道 `Text` 的 `contents_`。

解决方案仍然是使用*确实*知道该信息的析构函数版本：即 `Text` 的版本。我们通过将 `Shape` 的析构函数设为虚函数，并将 `Text` 的析构函数设为重写来实现：**virtual** `Shape::~Shape () { if (description_) delete[] description_; }`

```
Text::~Text  () override  { if (contents_) delete contents_; }
```

现在，当调用 `Shape` 上的析构函数时，`Shape` 将知道该调用哪个版本。如果它是一个 `Text`，那么调用的析构函数将是 `Text::~Text ()`——该析构函数执行完毕后，会接着调用父类 `Shape` 的析构函数，无论析构函数是否为虚函数，析构函数都会如此执行。

在构建继承层次结构时，很容易忘记是否在这个或那个类中使用了虚函数。而且，在编写父类时，无法预知是否有后代类会使用动态内存。因此，只要存在任何动态分配子类的可能性——而你又如何能预知呢？——就应该将析构函数设为虚函数。

虚函数黄金法则

（常规版本）如果在类层次结构中使用了虚函数，请将析构函数设为虚函数。

（强化版本）由于在编写一个类时，你无法预知编写子类的人会做什么……请将所有析构函数都设为虚函数。没有例外。

我在 `Text` 中使用了 `char* contents_`，并在 `Shape` 中使用了 `char* description_`，以明确表明我们需要析构函数。但如果我们改用 C++ 的 `string` 类，同样的情况也会发生：当你删除一个实际指向 `Text` 的 `Shape` 指针时，`delete` 不会知道它实际上是一个 `Text`，也不会知道要告诉 `string contents_` 去调用*它自己的*析构函数。因此，你仍然需要为 `Shape` 提供一个虚析构函数：

```
virtual Shape::~Shape ()              { }
```

### 继承与移动构造函数/移动赋值运算符（可选）

如果你为 `Shape` 及其子类编写了移动构造函数和移动赋值运算符，你可能会发现 `Shape` 的版本工作正常，但当你尝试从 `Circle` 中使用它时：

```
Circle (Circle&& c) : Shape (c) //不，这样不行……
{
radius_ = c.radius();
}
```

……它却调用了 `Shape` 的常规复制构造函数。

当你使用 `Circle` 的移动构造函数时，是因为 C++ 认为被复制的对象是一个“右值”，即一个你可以安全地使用、修改甚至破坏的对象，因为它不会再被使用，所以我们完全可以安全地窃取其内存。

但在构造函数内部，我们需要保留该对象直到我们完成操作，因此它的右值属性被移除了。所以我们调用 `Shape (c)` 时，它不会使用移动构造函数。

C++ 的解决方案是强制将其恢复为右值以进行该调用：

```
#include  //用于 std::move
...
Circle (Circle&& c) : Shape (std::move (c))
{
radius_ = c.radius();
}
```

移动赋值运算符的工作原理相同：

```
const Circle& operator= (Circle&&       c)
{
Shape::operator=(std::move(c)); radius_ = c.radius();
return *this;
}
```

关于移动语义（即移动构造函数和移动赋值运算符的用法）的更多示例，请参阅本书源代码中的 `shapes` 项目。

### 防错指南

*   **编译器提示你的子类的** **override** **函数与基类中的任何函数都不匹配。** 你可能在函数头中遗漏了 `const`，或者函数名拼写不同，或者参数列表略有差异。

*   **编译器提示你的子类是抽象的，但它并不包含纯虚函数。** 例如，

`Circle myCircle;`

可能会报错说 `Circle` 是抽象的——但你根本没有在其中放置任何虚函数！

你可能忘记重写父类的纯虚函数。这也会使子类变成抽象的。

或者你可能忘记将相应的子类函数标记为 `override`，并且其函数头与父类的函数头不完全匹配（请参阅本“防错指南”部分的前一条目）。解决方案：添加 `override`。

### 练习题

![../images/477913_1_En_21_Chapter/477913_1_En_21_Fig5_HTML.jpg](img/477913_1_En_21_Fig5_HTML.jpg)

图 21-5

Powerup 练习，展示“虫洞”动画

1.  在这个简单的射击游戏中，一个 *powerup* 是你可以用鼠标点击击中的目标。不同类型的 powerup——FlashyPowerup、MegaPowerup 或 Wormhole——在击中时会给予不同的分数并显示不同的动画（见图 21-5）。

在本章示例代码的部分，你会找到一个用于射击 powerup 的未完成程序。它使用了 `Shape` 层次结构。要使其正常工作，你需要修改 `main.cpp` 以使用指针，并在 `Powerup` 类层次结构的正确位置添加 `virtual` 和 `override`。我建议将 `Powerup` 设为抽象类，原因与 `Shape` 相同。

1.  在第 19 章的 `CardGroup` 类层次结构中，为每个可能需要这些函数的子类添加 `isLegalToAdd` 和 `isLegalToRemove` 函数。（例如，`Cell::isLegalToAdd` 仅当单元格为空时返回 true，而 `Cell::isLegalToRemove` 仅当单元格不为空时返回 true。）

    让 `CardGroup` 的 `addCardLegally` 调用 `isLegalToAdd`，利用虚函数使其调用相应的子类版本。其他类不应拥有自己的 `addCardLegally`。

    测试以确保实际调用了正确的函数。你可能需要一些 try-catch 块。

2.  （较大项目）在练习 2 的基础上，编写一个非图形化的 FreeCell 游戏。你应该有一个 `CardGroup`（实际上是 `CardGroup*`）的数组或向量，其中包括 `FreeCellPile`、`Cell` 和 `Foundation`。让用户指定从哪个 `CardGroup` 移动一张牌或移动到哪个 `CardGroup`（例如，“F1”表示 foundation 1，“P2”表示 pile 2）。所选的 `CardGroup` 会根据其子类类型，知道使用哪个版本的 `isLegalToAdd` 或 `isLegalToRemove`：

    ```
    CardGroup* from = askUserToPickCardGroup();
    if (from->isLegalToRemove())
    //我们可以从顶部取牌吗？
    ...
    ```



## 多重继承

考虑示例 21-9 中为 3D 图形程序设计的两个类。

```
class Object
{
public:
Object ();
Object (const Object&);
...
private:
double velocity;
double acceleration;
Point3D position;
};
class Model
{
public:
Model ();
Model (const Model&);
void load (const char* filename);
void display () const;
...
private:
vector Contents;
};
示例 21-9
Object 类和 Model 类
```

类 `Object` 包含位置、速度和加速度属性，用于处理运动定律。

类 `Model` 是具有物理外观的实体，由三角形组成，这些三角形可能拼合在一起构成一个看似实心的物体。

是否存在不是 `Model` 的 `Object`？当然。你可能拥有其他格式的模型（例如球体），而不使用三角形。

是否存在不是 `Object` 的 `Model`？当然。你可能正在使用 CAD/CAM 设计用于制造的产品。

因此，`Model` 不是 `Object`，`Object` 也不是 `Model`……但让某个东西同时具备两者特性是有意义的。我将这种东西称为 `ModelObject`（图 21-6）。

![../images/477913_1_En_21_Chapter/477913_1_En_21_Fig6_HTML.png](img/477913_1_En_21_Fig6_HTML.png)

图 21-6

从 *Model* 和 *Object* 继承 *ModelObject*

由于 `ModelObject` 既是 `Model` 又是 `Object`，它继承了二者的特性：它将像 `Object` 一样拥有位置、速度和加速度，同时从 `Model` 继承 `Triangle` 向量以及 `load` 和 `display` 函数。

我们可以使用公有或私有继承。使用 `public` 是合理的。

```
class ModelObject: public Model, public Object
{
public:
ModelObject () {}
ModelObject (const ModelObject& other)
: Model (other), Object (other)
{
}
...
};
示例 21-10
ModelObject 类：多重继承示例
```

调用父类构造函数时，使用“:”的方式与普通继承相同；但这次需要调用两个父类的构造函数（或使用它们的默认构造函数）。

虽然这种情况并不常见，但一旦遇到，会非常方便。

### 防错指南

假设我们正在制作一个角色扮演游戏。其中有一个 `Player` 类，包含 `name_` 和 `hitPoints_` 成员。它还有一个成员函数 `takeAttack (int howMuch)`，用于按给定数值减少生命值。

我们创建了两个子类：`Fighter` 和 `Magician`。`Fighter` 有一个成员 `attack`，用于攻击 `Player` 并减少其生命值。`Magician` 有一个成员 `bespell`，用于施展魔法攻击。

但有些游戏允许你为角色创建混合职业。我们将创建 `FighterMagician` 作为 `Fighter` 和 `Magician` 的子类。现在，我们有了一个既能 `attack` 又能 `bespell` 的类。很酷。

但这里有一个问题。`Fighter` 拥有成员 `hitPoints_` 和 `name_`（继承自 `Player`）。`Magician` 也拥有 `hitPoints_` 和 `name_`（继承自 `Player`）。因此，`FighterMagician` 会有两份 `hitPoints_` 和两份 `name_`！

出于某种原因，这被称为“菱形问题”。也许图 21-7 能给我们一些线索？

![../images/477913_1_En_21_Chapter/477913_1_En_21_Fig7_HTML.png](img/477913_1_En_21_Fig7_HTML.png)

图 21-7

多重继承中的菱形问题

我们无法自行解决这个问题；需要 C++ 来帮助我们。而它确实提供了帮助：它允许我们将 `Fighter` 和 `Magician` 设为“虚”基类，本质上是在说：“不要复制公共祖父类的成员。”

```
class Fighter:  virtual public Player ...
class Magician: virtual public Player ...
```

还有一个问题：由于 `Fighter` 和 `Magician` 可能调用不同的 Player 构造函数，这会导致歧义，因此 `FighterMagician` 必须显式指定它希望调用哪个 `Player` 构造函数，如下所示：

```
FighterMagician (const char* name) : Fighter ([some args]),
Magician ([some args]),
Player (name)
{
}
```

如果我们不指定，编译器将使用默认构造函数。

### 练习

1.  编写前面“防错指南”部分中的类——`Player`、`Fighter`、`Magician` 和 `FighterMagician`。

    由于你不是在制作真正的游戏，为简单起见，`attack` 和 `bespell` 都可以随机选取数值从对手的生命值中扣除。`FighterMagician` 使用 `attack` 还是 `bespell` 并不重要——只需在 `main` 中为它的战斗方式选择一种即可。

    现在让一个 `Fighter`（例如）与一个 `FighterMagician` 对战，看看谁会赢得比赛。

2.  使用 `Shape` 类，创建一个 `Composite` 类，它既是 `Shape`（因此具有 `location`、`virtual drawAux` 等），又是一个 `Shape*` 向量（因此可以由圆形、文本等组成）。确保你的 `Composite` 可以被创建、移动和显示，并且能被正确析构。

    一个棘手的问题是 `Composite` 有两种位置：一种继承自 `Shape`，另一种是其所有子组件的位置。让你的 `move` 函数更新所有位置。

3.  如果你完成了虚函数部分中的练习 1，你可以通过 `PowerupSet` 类对其进行扩展，该类既是 `Shape` 又是 `Powerup*` 向量。确保你的 `PowerupSet` 可以被创建、绘制和动画化，并且能被正确析构。`main.cpp` 中接受 `vector<Powerup>`（或类似类型）的函数应改为接受 `PowerupSet`。

    `PowerupSet` 有两种位置：一种继承自 `Shape`，另一种是其子组件的位置。让你的 `move` 函数更新所有位置。

脚注 1   2

