# 19. 继承

本章的目的是使我们能够在相似类之间复用代码。

## 继承的基础知识

在 C++入门教材中，有一条不成文的规定：必须用一个员工记录的例子来讲解。所以，下面就是我的例子（示例 19-1）。这很合理。我个人实在想不出比员工记录更令人兴奋的东西了。

```
//Class Employee
//      -- from _C++ for Lazy Programmers_
#ifndef EMPLOYEE_H
#define EMPLOYEE_H
#include 
#include 
#include "date.h"
class Employee
{
public:
Employee () {}
Employee (const Employee&) = delete;
Employee (const std::string& theFirstName,
const std::string& theLastName,
const Date& theDateHired, int theSalary);
const Employee& operator= (const Employee&) = delete;
void print(std::ostream&) const;
//access functions
const std::string& firstName () const { return firstName_;   }
const std::string& lastName  () const { return lastName_;    }
const Date&        dateHired () const { return dateHired_;   }
int   salary                 () const { return salary_;      }
bool  isOnPayroll            () const { return isOnPayroll_; }
int badPerformanceReviews    () const
{
return badPerformanceReviews_;
}
void  quit                   ()       { isOnPayroll_ = false;}
void  start                  ()       { isOnPayroll_ = true; }
void  meetWithBoss           () { ++badPerformanceReviews_;  }
private:
std::string firstName_, lastName_;59
Date dateHired_;
int  salary_;
bool isOnPayroll_;
int  badPerformanceReviews_;
};
inline
std::ostream& operator<< (std::ostream& out, const Employee& foo)
{
foo.print (out); return out;
}
#endif //EMPLOYEE_H
```
示例 19-1
`Employee` 类

由于我使用了`Date`类，我需要将前面章节中的`date.h`和`date.cpp`复制到新项目的文件夹中。对于 g++用户来说，这一步就完成了；Visual Studio 用户则需要右键点击项目，选择“添加”、“现有项”，依此类推（图 19-1）。

![../images/477913_1_En_19_Chapter/477913_1_En_19_Fig1_HTML.jpg](img/477913_1_En_19_Fig1_HTML.jpg)
图 19-1
在 Visual Studio 中添加现有项

并非所有员工都一样。如果我读到的内容——尤其是在斯科特·亚当斯的《呆伯特》中——是准确的话，那么经理和其他员工一样，有姓名和薪水，但还有一些额外的特征：雇佣和解雇的权力、低智商，以及折磨员工的癖好。

为`Manager`编写一个全新的类，并重复`Employee`中已有的`firstName`、`lastName`和`salary`等部分，将是冗余的。因此，我们将让`Manager`成为`Employee`的一个子类（或派生类、子类），如示例 19-2 所示。这就是**继承**。

```
//Class Manager
//      -- from _C++ for Lazy Programmers_
#ifndef MANAGER_H
#define MANAGER_H
#include "employee.h"
using Meeting = std::string;
class Manager: public Employee
{
public:
Manager ();
Manager (const Manager&) = delete;
Manager (const std::string& theFirstName,
const std::string& theLastName,
const Date&   theDateHired,
int           theSalary);
~Manager () { delete [] schedule_; }
const Manager& operator= (const Manager&) = delete;
void hire (Employee& foo) const { foo.start (); }
void fire (Employee& foo) const { foo.quit  (); }
void laugh()              const
{
std::cout << firstName() << " says: hee-hee!\n";
}
void torment (Employee&) const;
private:
Meeting*    schedule_;
int         howManyMeetingsOnSchedule_;
void        copy (const Manager& other);
};
#endif //MANAGER_H
```
示例 19-2
`Manager` 类

`class Manager: public Employee` 意味着 `Manager` 是 `Employee` 的一个子类，并且 `Employee` 拥有的一切，`Manager` 也都拥有（图 19-2）。暂时不用担心 `public` 这个词。

![../images/477913_1_En_19_Chapter/477913_1_En_19_Fig2_HTML.png](img/477913_1_En_19_Fig2_HTML.png)
图 19-2
继承的工作原理。`Employee` 中的所有内容也都在 `Manager` 中——但如果它是 `private` 的，则不可见

因此，以下代码是合法的：

```
Manager  alfred ("Alfred E.", "Neumann", Date (10, 1,1952),
OBSCENELY_LARGE_SALARY);
//firstName, salary 继承自 Employee
cout << alfred.firstName() << " makes " << alfred.salary ()
<< " per month!\n";
```

我们不需要重写这些函数——直接使用它们即可。任何可以对 `Employee` 执行的操作，都可以对 `Manager` 执行——因为 `Manager` *是*一个 `Employee`。

## 构造函数和析构函数

当我们编写 `Manager` 的构造函数时，我们肯定希望调用 `Employee` 的构造函数。没问题：我们可以使用与初始化数据成员相同的语法。

```
Manager::Manager (const string& theFirstName,
const string& theLastName,
const Date& theDateHired,
int theSalary) :
Employee (theFirstName, theLastName, theDateHired, theSalary),
schedule_ (nullptr), howManyMeetingsOnSchedule_ (0)
{
}
```

构造函数按以下顺序执行：

*   调用“:”后面的构造函数，首先调用父类构造函数（即使你把它放在后面）。
*   然后执行 `{}` 中的内容（本例中为空）。

如果你没有指定要调用哪个父类构造函数，则会调用默认构造函数。

当一个 `Manager` 对象超出作用域时，首先调用其自身的析构函数，然后调用其父类的析构函数。（然后是其祖父类的析构函数，如果有的话，依此类推。）你不需要考虑这个——它是自动完成的。

### 练习

对于这些练习，请确保：

1.  一张眼镜处方（图 19-3）列出了：**球镜度数**或屈光度、用于双焦点的**附加**度数，以及用于散光的数据（**柱镜度数**、**轴位**）。两只眼睛分别称为“OD”和“OS”，而不是“左眼”和“右眼”，因为还有什么比用奇怪的拉丁缩写来称呼你的眼球更酷的呢？
    编写并测试一个类，用于包含并整齐打印这些信息。

    ![../images/477913_1_En_19_Chapter/477913_1_En_19_Fig3_HTML.png](img/477913_1_En_19_Fig3_HTML.png)
    图 19-3
    一张眼镜处方

*   **数据成员是私有的**（当然）。
*   **暂时不要使用访问函数**。这是为了确保子类只能访问自己的数据，而不能访问其父类的数据。例如，要打印信息，子类应调用其父类的打印函数，然后打印自己的数据成员。

编写并测试一个用于隐形眼镜的子类，以包含并打印这些信息以及更多内容：**基弧**和**直径**，这些数字用于确保镜片舒适地贴合眼球。

2.  接受特殊教育的儿童可能有一个“IEP”，即个别化教育计划，用于阐明存在哪些特殊需求以及学校将如何满足这些需求。编写并测试一个用于学生记录（姓名，以及其他看起来相关的信息）的类，以及一个用于有 IEP 的学生记录的子类。你可以将 IEP 设为一个简单的字符串。

## 继承的概念

子类也是我们在计算机之外思考问题的一部分。在生物学中，*动物*是*生物*的子类，哺乳动物是*动物*的子类，*人类*是*哺乳动物*的子类，而*极客*是*人类*的子类（图 19-4）。在每种情况下，子类都拥有超类（或称父类、基类）的所有特征，并额外增加了一些特征。动物是一种能够移动的生物；极客则是一种编程水平高到连神灵都为之赞叹的人类。

你不是人类的*子类*，因为你本身不是一个类。你是人类的一个*实例*。（在此向我的外星读者致歉。）

![../images/477913_1_En_19_Chapter/477913_1_En_19_Fig4_HTML.png](img/477913_1_En_19_Fig4_HTML.png)
图 19-4
一个类层次结构。极客是人类，人类是哺乳动物，以此类推

现在正好可以提一下面向对象思维中常用的一个区分，即*是*（is-a）与*有*（has-a）的区别。

一个极客*是*人类（也是哺乳动物等）。一个极客*有*一台电脑。所以当上帝创造极客时，祂的代码大概是这样写的：

```
class Ubergeek: public Human //一个极客是(is-a)人类
{
...
private:
Computer myComputer_;  //一个极客有(has-a)一台电脑
};
```

因此，一个`Ubergeek`*拥有*的东西放在私有部分。而一个`Ubergeek`*是*什么则写在第一行。

![../images/477913_1_En_19_Chapter/477913_1_En_19_Fig5_HTML.jpg](img/477913_1_En_19_Fig5_HTML.jpg)
图 19-5
柏拉图和亚里士多德，历史上最早就面向对象编程展开争论的两个人。大概吧

### 额外内容

您当地的哲学教授可能会因为我说了下面的话而想毙了我，但面向对象编程确实非常……柏拉图式。

柏拉图认为类（“理型”）才是终极真实的存在，而具体的实例——即我们术语中的对象或变量——只是那种终极真实的不完美范例。所以`Human`是真实的东西；你和我只是实例。

而在激进唯物主义中——这是与柏拉图最远的距离——类并不真实；只有物质对象才是真实的。当然，既然激进唯物主义本身不是一个物质对象，这可能是个问题，但懒惰的哲学，不像懒惰的编程，超出了本书的讨论范围。

亚里士多德则认为事物本身是真实的，而类则是它们固有的本质。你是真实的，而`Human`就是你的真实本质。他采取了折中的观点。

无论现实中如何，C++ 是柏拉图式的：类是第一位的。（你必须先有类定义，然后才能创建该类型的变量。）

## 纸牌游戏的类

人们喜欢在电脑上玩纸牌游戏，所以让我们创建一些类来帮助我们构建各种纸牌游戏。代码复用。

我将在示例 19-3 中提供`Card`类，并赋予它任何类都应具备的东西：默认构造函数和拷贝构造函数、`operator=`、访问函数以及 I/O。我还增强了第 10 章中的`Rank`和`Suit`枚举。

```
//Card 类
//  -- 来自《为懒惰程序员准备的 C++》
#ifndef CARD_H
#define CARD_H
#include 
//Rank 和 Suit：Card 的组成部分
//我将它们设为全局，这样在使用时就不必反复写
// "Card::" 了。
enum Rank {ACE=1, JACK=11, QUEEN, KING};
enum Suit {HEARTS, DIAMONDS, CLUBS, SPADES};
enum Color{BLACK, RED};
inline
Color toColor(Suit s)
{
if (s == HEARTS || s == DIAMONDS) return RED; else return BLACK;
}
std::ostream& operator> (std::istream& in, Rank& r);
std::istream& operator>> (std::istream& in, Suit& s);
class BadRankException {};  //当 Rank 超出范围时使用
class BadSuitException {};  //当 Suit 超出范围时使用
//...以及 Card 类。
class Card
{
public:
Card (Rank r = Rank(0), Suit s = Suit(0)) :
rank_ (r), suit_ (s)
{
}
Card (const Card& other) { *this = other; }
const Card& operator= (const Card& other)
{
rank_ = other.rank(); suit_ = other.suit (); return *this;
}
bool operator== (const Card& other) const
{
return rank() == other.rank () && suit() == other.suit();
}
bool operator!= (const Card& other) const
{
return !(*this==other);
}
Suit  suit () const { return suit_;            }
Rank  rank () const { return rank_;            }
Color color() const { return toColor (suit()); }
void print (std::ostream &out) const { out > (std::istream& in,        Card& foo)
{
foo.read  (in);  return in;
}
#endif //CARD_H
```
示例 19-3
`Card` 类（`card.h`）。`card.cpp` 在本书的源代码中

### 继承层次结构

我们可能会创建的一些游戏：

`空当接龙`（图 19-6）。左上方是单元格，每个单元格可以存放一张牌；右上方是基座，每个基座从一张 A 开始，然后是 2，以此类推，且花色相同；底部是牌堆，随机发牌。你可以从牌堆中取出一张牌，或者如果牌堆顶部的牌颜色交替且数值递减，则可以添加一张牌。例如，如果你有一个空闲单元格，你可以将一张黑色 10 移动到那张方块 J 上。

![../images/477913_1_En_19_Chapter/477913_1_En_19_Fig6_HTML.jpg](img/477913_1_En_19_Fig6_HTML.jpg)

图 19-6 空当接龙

`克朗代克`（图 19-7）。与空当接龙类似，它有基座（右上方）；它还有一个牌库、一个弃牌堆以及底部自己类型的牌堆。

![../images/477913_1_En_19_Chapter/477913_1_En_19_Fig7_HTML.jpg](img/477913_1_En_19_Fig7_HTML.jpg)

图 19-7 克朗代克纸牌

`红心大战`、`黑桃`以及其他使用牌库和手牌的多玩家游戏。

常见的分组包括：
- **牌库**：可以洗牌并从顶部发牌。
- **弃牌堆**（丢弃牌堆）：可以将一张牌放在顶部，或从顶部取走一张。
- **单元格**：类似于弃牌堆，可以向单元格添加牌或从顶部取牌——但只能有一张牌。
- **基座**：全部为同一花色，从 A 开始依次递增。
- **手牌**：可以向其中添加牌，也可以取出任意一张想要的牌。
- `空当接龙牌堆`：添加牌时，颜色交替且数值递减；可以取走一张牌。
- `克朗代克牌堆`：更复杂；留作练习。

所有这些都有两个共同点：内容和大小。它们还有更多共同点吗？

我认为单元格*是*一种弃牌堆，因为与之交互的方式相同：添加一张牌，从顶部取走一张。它只是对大小有限制。

除此之外，我认为没有。你不能说基座是牌库的一种特殊情况，或者说克朗代克牌堆是弃牌堆的一种特殊情况。（其中一些可能只是观点问题。）但它们都有一个共同点：它们都是牌的集合。所以我们可以有一个`CardGroup`类，并从中继承。（`Hand`是一个没有添加任何东西的`CardGroup`，所以我们将`Hand`设为`CardGroup`的别名：`using Hand = CardGroup;`）。

因此，我提出了图 19-8 中的继承层次结构，它基于`CardGroup`（示例 19-4）。

![../images/477913_1_En_19_Chapter/477913_1_En_19_Fig8_HTML.png](img/477913_1_En_19_Fig8_HTML.png)

图 19-8 用于牌组的类层次结构

```cpp
//CardGroup 类（用于扑克牌）
//  -- 摘自《C++ for Lazy Programmers》
#ifndef CARDGROUP_H
#define CARDGROUP_H
#include
#include "card.h"
class OutOfRange  {};         //异常类
class IllegalMove {};
class CardGroup
{
public:
enum {MAX_SIZE = 208};    //如果有人想玩超过 4 副牌的游戏，请修改此值。
CardGroup ()                      { howMany_ = 0;              }
CardGroup (const CardGroup& other){ *this    = other;          }
CardGroup (const Card& other)
{
howMany_ = 0; addCard (other);
}
const CardGroup& operator= (const CardGroup&);
bool operator== (const CardGroup& other) const;
bool operator!= (const CardGroup& other) const
{
return !(*this == other);
}
Card& operator[] (unsigned int index);
Card  operator[] (unsigned int index) const;
Card remove         (unsigned int index);
Card top            () const { return (*this)[size()-1];  }
Card removeTop      ()       { return remove (size()-1);  }
unsigned int size   () const { return howMany_;           }
bool         isEmpty() const { return size() == 0;        }
bool         isFull () const { return size() >= MAX_SIZE; }
//addCard 不会检查添加牌是否合法。
//在发牌过程中创建 CardGroup 时需要此函数。
void addCard (const Card&);
//确保添加牌的操作合法，然后添加
void addCardLegally (const Card& other)
{
if (isFull ()) throw IllegalMove();
addCard (other);
}
void print (std::ostream&) const;
private:
unsigned int howMany_;
Card contents_ [MAX_SIZE];
};
inline
std::ostream& operator<< (std::ostream& out, const CardGroup& foo)
{
foo.print(out); return out;
}
using Hand = CardGroup;
#endif //CARDGROUP_H
```
示例 19-4 cardgroup.h

### `private` 继承

考虑 `Waste` 类。我们不应该允许通过 `operator[]` 对 `Waste` 进行随机访问；你只能查看 `Waste` 牌堆的*顶部*牌。

为了限制访问，我们更改继承类型：

```cpp
class Waste: private CardGroup
{
...
```

这使得 `CardGroup` 的公有成员进入 `Waste` 的私有部分（图 19-9）。

![../images/477913_1_En_19_Chapter/477913_1_En_19_Fig9_HTML.png](img/477913_1_En_19_Fig9_HTML.png)

图 19-9 公有继承 (a) 和私有继承 (b)。如果任何继承来的公有成员必须在子类中保持私有，则使用私有继承。

`operator[]` 现在是私有的——很好——但 `CardGroup` 中还有一些公有成员是*我们*希望 `Waste` 对外部可用的：例如 `isEmpty` 和 `print`。由于它们现在是私有的，我们创建同名的新的公有函数，这些函数简单地调用父类的函数，如示例 19-5 所示。

```cpp
//Waste 类
//      -- 摘自《C++ for Lazy Programmers》
#ifndef WASTE_H
#define WASTE_H
#include "cardgroup.h"
class Waste: private CardGroup
{
public:
Waste () {}
Waste (const Waste&     other) : CardGroup (other) {}
Waste (const CardGroup& other) : CardGroup (other) {}
const Waste & operator= (const Waste& other) = delete;
bool operator==         (const Waste& other) const
{
return CardGroup::operator== (other);
}
bool isEmpty        () const { return CardGroup::isEmpty ();  }
bool isFull         () const { return CardGroup::isFull  ();  }
unsigned int size   () const { return CardGroup::size ();     }
Card top            () const { return CardGroup::top();       }
Card removeTop      ()       { return CardGroup::removeTop(); }
void addCardLegally (const Card& foo)
{
CardGroup::addCardLegally (foo);
}
void print (std::ostream& out) const{ CardGroup::print (out); }
};
inline
std::ostream& operator<< (std::ostream& out, const Waste& foo)
{
foo.print (out); return out;
}
#endif //WASTE_H
```
示例 19-5 waste.h 中的 Waste 类，使用私有继承

### 隐藏继承的成员函数

`Waste` 从 `CardGroup` 继承了一个成员函数 `isFull`，当 `Waste` 有 `MAX_SIZE` 张牌时返回 true。它的子类 `Cell` 有一个不同的版本。如果你对 `Cell` 对象调用 `isFull`，它会使用哪个版本？

`Cell::isFull` **隐藏**了继承来的版本。要使用 `Waste` 的版本，你必须指定：`myCell.Waste::isFull ()`。我们不会在类外部做如此糟糕的事情，但可能会在像示例 19-6 中的 `Cell::addcardLegally` 这样的成员函数内部这样做。

```cpp
//Cell 类
//  -- 摘自《C++ for Lazy Programmers》
#ifndef CELL_H
#define CELL_H
#include "waste.h"
class Cell: public Waste
{
public:
Cell ()                                      {}
Cell(const Cell& other) : Waste (other)      {}
const Cell& operator= (const Cell& other) = delete;
//公有继承，因此 Waste 的所有公有成员都在这里...
bool isFull    () const {return ! isEmpty (); }
void addCardLegally (const Card& card)
{
if (isFull ()) throw IllegalMove (); //Cell 必须为空
else Waste::addCardLegally (card);
}
};
#endif //CELL_H
```
示例 19-6 cell.h

### 蒙大拿纸牌游戏

蒙大拿纸牌接龙使用了 `Cell` 和 `Deck`，因此它应该能很好地检验我们的类层次结构。

规则：将所有牌以 4 行 13 列的网格形式发牌，移除 A 牌，就会得到如图 19-10 所示的一团乱局。

![图 19-10](img/477913_1_En_19_Fig10_HTML.jpg)

图 19-10

一局蒙大拿纸牌游戏

你的目标是整理出 4 行从 2 到 K 的序列，每行花色相同。

唯一有效的移动是将一张牌放入空单元格。你放入的牌必须与它左边的牌花色相同且点数连续；例如，你只能在 2♥后面放 3♥。如果它位于最左列，则必须放一张 2。K 后面的空格不可用。

当你卡住时，重新发所有不在左侧以 2 开头的同花色序列中的牌。你共有 4 次发牌机会。

一个可运行的程序（移除了 `Deck`——这是一个练习）包含在本书附带的代码中；示例 19-7 到 19-9 展示了重点部分。

```
//class Montana, for a game of Montana solitaire
//  -- from _C++ for Lazy Programmers_
#include "gridLoc.h"
#include "cell.h"
#include "deck.h"
#ifndef MONTANA_H
#define MONTANA_H
class Montana
{
public:
    enum { ROWS = 4, CLMS  = 13};
    enum { NUM_EMPTY_CELLS =  4}; //网格中有多少个空单元格？4 个
    enum { MAX_TURNS       =  4}; //允许多少轮？4 轮
    class OutOfRange {};          //牌位置的异常类

    Montana                  ()               {};
    Montana                  (const Montana&) = delete;
    const Montana& operator= (const Montana&) = delete;

    void play ();

private:
    //显示
    void display            () const;

    //发牌和重新发牌
    void deal               (Deck& deck, Waste& waste);
    void cleanup            (Deck& deck, Waste& waste);
    void resetGrid          (); // 清空网格

    //进行一轮游戏
    void makeLegalMove      (bool& letsQuitOrEndTurn);
    void makeMove           (const GridLoc& oldLoc,
                            const GridLoc& newLoc);
    bool detectVictory      () const;
    void congratulationsOrCondolences(bool isVictory) const;

    //处理空单元格
    void identifyEmptyCells (); //将每个空单元格的位置存储在 emptyCells_ 中
    char whichEmptyCell      (int row, int clm) const; //哪个空单元格具有这个行和列？A、B、C 还是 D？

    bool inRange(unsigned int emptyCellIndex) const //这是一个有效的单元格索引吗？必须是 0-3。
    { return (emptyCellIndex < NUM_EMPTY_CELLS); }

    //放置牌
    Cell&        cellAt(const GridLoc& loc)
    {
        if (inRange(loc)) return grid_[loc.row_][loc.clm_];
        else throw OutOfRange();
    }
    const Cell& cellAt(const GridLoc& loc) const
    {
        if (inRange(loc)) return grid_[loc.row_][loc.clm_];
        else throw OutOfRange();
    }

    bool inRange(const GridLoc& loc) const //这个位置在网格内吗？
    {
        return (0 <= loc.row_ && loc.row_ < ROWS &&
                0 <= loc.clm_ && loc.clm_ < CLMS);
    }

    bool canFollow(const Card& c, const Card& other) const //牌 c 能跟在另一张牌后面吗？
    {
        return c.suit() == other.suit() &&
               c.rank() == other.rank() + 1;
    }

    bool canGoHere(const Card& c, const GridLoc& loc) const; //牌 c 能放在这个位置吗？

    bool cellIsCorrect(int row, int clm) const //位于(row, clm)的单元格是否处于正确位置？
    {                                            //也就是说，如果它还没在那里，我们能把它放在这里吗？
        return ! grid_[row][clm].isEmpty () &&
               canGoHere(grid_[row][clm].top(), GridLoc(row, clm));
    }

    //数据成员
    Cell    grid_       [ROWS][CLMS];       //牌所在的位置
    GridLoc emptyCells_ [NUM_EMPTY_CELLS];  //空单元格所在的位置
};

#endif //MONTANA_H

示例 19-8
montana.h
```

```
//A game of Montana solitaire
//  -- from C++ for Lazy Programmers
#include <cstdlib>      //用于 srand, rand
#include <ctime>        //用于 time
#include "io.h"         //用于 bool getAnswerYorN (const char[]);
#include "montana.h"

int main ()
{
    srand ((unsigned int) time (nullptr)); //启动随机数生成器

    Montana montanaGame;

    do
        montanaGame.play ();
    while (getYorNAnswer ("再玩一次 (Y/N)? "));

    return 0;
}

示例 19-7
montana_main.cpp：一局蒙大拿纸牌游戏
```

`Montana::play` 每次被调用时都会创建一个新的 `Deck` 和 `Waste`。你可以从中看到它们是如何被使用的。`Montana::makeMove` 展示了如何使用 `Cell`（`cellAt` 返回指定位置的 `Cell`）。

`Montana::makeLegalMove` 使用了一个 try-catch 块，以防输入出错。

```
//class Montana, for a game of Montana solitaire
//  -- from C++ for Lazy Programmers
#include <iostream>
#include "deck.h"
#include "io.h"       //用于 bool getAnswerYorN (const char[]);
#include "montana.h"

using namespace std;

//进行游戏
...

void Montana::play ()
{
    Deck  deck;
    Waste waste;
    bool  isVictory = false;

    resetGrid(); //通过确保网格为空来准备发牌
    for (int turn = 1; turn <= MAX_TURNS && !isVictory; ++turn)
    {
        deal   (deck, waste);
        playOneTurn (turn);

        if (detectVictory()) isVictory = true;
    }

    congratulationsOrCondolences (isVictory);
}

//一轮
void Montana::playOneTurn (int turnNumber)
{
    cout << "Turn number " << turnNumber << endl;

    bool letsQuitOrEndTurn = false;

    do
    {
        display();
        identifyEmptyCells();

        cout << "Type a card to move and the letter of an empty cell:  \n"
             << "(e.g. '3D C' moves the 3 of Diamonds to cell C) or Q to quit.\n";
        bool isValidMove = false;

        while (! isValidMove)
        {
            char letter;
            cin >> letter;
            if (letter > 'D' || letter < 'A') letter = toupper(letter);

            if (toupper(letter) == 'Q') letsQuitOrEndTurn = true;
            else
            {
                int emptyCellIndex = toupper(letter) - 'A';

                try
                {
                    //我们要从哪个单元格移动？
                    GridLoc from;  cin >> from;

                    //我们要移动到哪个单元格？
                    GridLoc to = emptyCells_[emptyCellIndex];

                    //如果空单元格存在，并且确实是空的...
                    if (inRange(emptyCellIndex) && cellAt(to).isEmpty())
                        //如果要移动的牌存在，并且移动是合法的...
                        if (!cellAt(from).isEmpty() &&
                            canGoHere(cellAt(from).top(), to))
                        {
                            isValidMove = true;
                            makeMove(from, to);
                            emptyCells_[emptyCellIndex] = from;
                        }
                }
                catch (const BadInput&) {}
                    //读取 GridLoc 出错——只需重试
            }
        }
    } while (! isValidMove && ! letsQuitOrEndTurn);
}

示例 19-9
montana.cpp 的一部分（其余部分在本书的源代码中）
```

### 练习

1.  编写一个继承自之前 `Date` 类的子类，并添加一个 `printInText` 函数。该函数将不以数字格式（例如 12/12/2012）打印 `Date`，而是以您喜欢的 ASCII 语言打印：`doce de diciembre de 2012`（西班牙语）；`December 12, 2012`（英语）；或任何您喜欢的语言。您将使用哪种继承方式？

2.  编写一个名为 `UnixFilename` 的 `string` 子类，它不允许出现空格——它会立即将空格替换为 `_`。并且它不允许您通过更改字符串的单个字母来干扰：

    ```
    UnixFilename myFileName ("my file name");
    //变为 "my.file.name"
    myFileName[2] = ' ';     //禁止
    ```

    您将使用哪种继承方式？

3.  编写一个 `Reserve` 类。它是一组牌；唯一合法的操作是从顶部取出一张牌。它应该继承自什么？

接下来的四个练习对于第 21 章的 FreeCell 游戏练习将特别有用。

4.  （困难）为 `Pyramid` 纸牌游戏编写 `Pyramid` 类（参见图 19-11；在线查找规则）。

    ![图 19-11](img/477913_1_En_19_Fig11_HTML.jpg)

    图 19-11

    Pyramid 纸牌游戏

5.  设计一个简单的计算器类，它可以有两个数字，并能执行 +、-、* 和 / 这四种基本运算。

    现在编写一个工程师计算器类，它除了能做所有这些事情外，还能做一些其他高级功能（例如，平方根和指数运算）。您将使用哪种继承方式？

6.  为 `Deck` 类编写洗牌算法。其时间复杂度用 O 表示法表示是多少？您能将其降低到 O(N) 吗？

7.  ……并编写 `Deck` 类。

8.  编写一个 `Foundation` 类。记住，一个 `Foundation` 从 `ACE` 开始，并按花色递增，或者它可以是空的。如果调用试图添加一张不合适的牌，则抛出异常。

9.  编写 `FreeCellPile` 类。在适当的情况下抛出异常。

10. 编写 `KlondikePile` 类。Klondike 牌堆类似于 FreeCell 牌堆，你只能添加按交替颜色递减的牌，但不同之处在于，只要牌堆顶部的牌符合该标准，你就可以添加一*序列*这样的牌。例如，如果 Klondike 牌堆顶部是一张黑色 K，那么你可以将一个序列放在它上面，只要该序列以一张红色 Q 开头。你也可以从 Klondike 牌堆中移除一序列牌，只要这些牌是按交替颜色递减的。

    所以显然你需要添加和移除序列。序列是什么类？你的添加序列和移除序列函数应该属于哪个类？

    另外，一个 Klondike 牌堆底部有 0 张或多张面朝下的牌。你不能移动任何包含面朝下牌的序列。如果你移除了所有面朝上的牌，那么你就可以翻开（面朝下的）顶部牌。

    在适当的情况下抛出异常。

    确保你理解规则的最好方法是玩这个游戏，但我绝不鼓励任何人找到另一种在工作中浪费时间的方式。

11. （复杂，但不困难）编写一个 Go Fish 游戏（在线查找规则）。

脚注 1