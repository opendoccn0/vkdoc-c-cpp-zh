# 15. 类

到目前为止，我们所涵盖的内容本质上是对 C 语言进行了一些微调，特别是 `cin` 和 `cout`。现在是时候加入让 C++ 成为 C++ 的东西了：类。



## 编写类

下面是一个用于存储日历日期的类类型。

```
class Date
{
int days_;
int months_;
int years_;
};
...
Date arrival;// 类类型的变量被称为“对象”
// 在求职面试中使用这个术语会让你显得很专业
```

我们本可以用 `struct` 来实现同样的功能。和 `struct` 一样，我们可以声明这种类型的变量，将它们作为参数传递，通过“.”访问其成员，等等——看起来非常相似。但接下来我们将获得新的代码复用和错误避免方式。

第一种方式：我不希望 `day_`、`month_` 和 `year_` 能被程序的任意部分访问；它们可能会被搞乱。我将只允许某些特定的函数访问它们，这些函数被称为**成员函数**。

**对象的隐喻：私有数据及其访问成员函数。** 考虑现实世界中的对象。一个对象——比如一个橡胶球——具有一些特性：它可能是红色的、有弹性的、有一定质量和成分。你不能随意地随时设置这些特性——你能把一个真实球的颜色字段设置为蓝色吗？能告诉它变得像羽毛一样轻吗？相反，对象本身提供了你可以与之交互的方式。你不能直接设置颜色字段，但可以给它上色。你不能直接改变它的质量，但可以做些改变质量的事情，比如切割或燃烧它。你不能把它的位置设置为垂直向上 90 公里，但可以扔它，看看它能飞多远。

我们将以同样的方式设计我们的类：包含特性，以及我们决定用于与这些特性交互的适当方法。

这旨在作为一种自然的思考类类型变量的方式：**对象**。（因此有了“面向对象”这个术语。）

那么，对 `Date` 来说，什么操作是合适的呢？首先，你可以打印它（示例 15-1）。

```
class Date
{
public:
void print (ostream&);45
private:
int days_;
int months_;
int years_;
};
...
Date arrival;
...
arrival.print (cout);
示例 15-1
Date 类：一个简单版本
```

`public` 部分用于外部世界（例如 `main`）可以访问的内容：也就是说，`main` 可以告诉一个 `Date` 对象打印自身。`private` 部分用于只有 `Date` 自身可以直接访问的部分。（如果你不指定，默认都是私有的——但明确指定是个好习惯。）^(⁴⁶)

类的 BNF 大致如下：

```
class 
{
public:

private:

};
```

看看示例 15-1 中的 `print` 调用。为什么我们不需要告诉 `arrival` 关于日、月、年的信息？它已经知道了——它本身就包含这些信息！但它不知道我们是想打印到 `cout` 还是文件，所以我们必须告诉它这一点。

我还没说*如何*打印。下面是具体实现。

```
void Date::print (std::ostream& out)
{
out << days_ << '-' << months_ << '-' << years_;
}
```

这里的“`Date::`”告诉编译器：“这不仅仅是一个名为 `print` 的函数——它是属于 `Date` 的那个。”

当你调用它时：

```
arrival.print (cout);
```

……它会打印谁的 `days_`？是 `arrival` 的。

如果你使用的是真正对程序员友好的编辑器（我绝对把 Microsoft Visual Studio 算在内），你会注意到当你输入 `appointment.` 时，编辑器会列出可用的成员函数（见图 15-1）——目前只有 `print`，但我们很快会有更多。你可以点击一个，它会自动为你粘贴。添加左括号后，它会提醒你期望的参数类型。

对于 `Date::` 也是如此。它会列出可用的成员。

如果没有出现，别担心：有时编辑器会犯糊涂。

![../images/477913_1_En_15_Chapter/477913_1_En_15_Fig1_HTML.jpg](img/477913_1_En_15_Fig1_HTML.jpg)

图 15-1

Microsoft Visual Studio IntelliSense 提示函数原型信息

## 构造函数

我们已经知道初始化变量是明智的做法。在类中，我们有一种特殊类型的函数，称为**构造函数**（通常缩写为“ctor”），它负责执行初始化（见示例 15-2）。

```
// 一个打印约会时间并演示 Date 类的程序
// ...（目前）功能不多
//  -- 摘自《C++ for Lazy Programmers》
#include 
using namespace std;
class Date
{
public:
Date (int theDays, int theMonths, int theYears); // 构造函数
void print (std::ostream& out);
private:
int days_;
int months_;
int years_;
};
Date::Date (int theDays, int theMonths, int theYears) :
days_ (theDays), months_ (theMonths), years_ (theYears)
// theDays 是传入 Date 构造函数的参数。
// days_ 是它将要初始化的成员变量。
{
}
void Date::print (std::ostream& out)
{
out << days_ << '-' << months_ << '-' << years_;
}
int main ()
{
Date appointment (31,1,2595);47
cout << "我将在未来与你相见，日期是 ";
appointment.print (cout);
cout << " . . . 请把我记在日程里！\n";
return 0;
}
示例 15-2
Date 类及其使用程序
```

构造函数的名称总是与其类名相同。当你声明一个 `Date` 类的变量时，它会调用这个函数来初始化成员变量。（没有返回类型；本质上，构造函数“返回”对象本身。）

函数的第二行——`days_ (theDays), months_ (theMonths), years_ (theYears)`——告诉它将 `days_` 初始化为等于 `theDays`，以此类推。当我们到达 `{}` 时，已经没有其他事情可做，所以这次 `{}` 是空的。

你也可以在函数体内使用 `=` 进行初始化：

```
Date::Date (int theDays, int theMonths, int theYears)
{
days_ = theDays; months_ = theMonths; years_ = theYears;
}
```

但使用 `()` 的成员初始化语法更常见，更不容易出错（参见防错指南部分），并且在某些情况下是必需的，所以现在养成这个习惯会更省事。

为了可视化成员函数如何与数据成员交互，请考虑示例 15-2 中发生的情况的示意图。`main` 的第一个操作是为 `appointment` 分配空间并调用其构造函数（图 15-2），传入参数。我将构造函数画在 `main` 外部，因为它*确实*是一个独立的函数……但它是 `appointment` 的一部分，所以我将用虚线将其与数据成员统一起来。

![../images/477913_1_En_15_Chapter/477913_1_En_15_Fig2_HTML.png](img/477913_1_En_15_Fig2_HTML.png)

图 15-2

调用 `Date` 构造函数

构造函数将 `theDays` 复制到 `days_`，将 `theMonths` 复制到 `months_`，将 `theYears` 复制到 `years_`（图 15-3）。

![../images/477913_1_En_15_Chapter/477913_1_En_15_Fig3_HTML.png](img/477913_1_En_15_Fig3_HTML.png)

图 15-3

`Date` 构造函数初始化 `appointment` 的数据成员

完成后，构造函数消失（图 15-4）。

![../images/477913_1_En_15_Chapter/477913_1_En_15_Fig4_HTML.png](img/477913_1_En_15_Fig4_HTML.png)

图 15-4

`Date` 构造函数执行完毕

这展示了（例如）成员 `days_` 和构造函数参数 `theDays` 的不同角色：`days_` 是持久的，并记住约会的日期部分；`theDays` 是 `Date::Date` 用来将信息从 `main` 传递到 `days_` 的参数，并在 `Date::Date` 执行完毕后消失。

之后，`main` 继续执行，打印 `"我将在未来与你相见，日期是 "`，然后进入 `appointment` 的 `print` 函数，该函数知道所有关于 `days_`、`months_` 和 `years_` 的信息（图 15-5）。

![../images/477913_1_En_15_Chapter/477913_1_En_15_Fig5_HTML.png](img/477913_1_En_15_Fig5_HTML.png)

图 15-5

调用 `appointment` 的 `print` 函数

### 成员函数参数的金科玉律

不要传入对象的数据成员。函数已经知道它们。



### 防错指南

*   **构造函数被调用了，但数据成员从未被初始化。** 如果我们使用这个构造函数

    ```
    Date::Date (int theDays, int theMonths, int theYears)
    {
    theDays      = days_;
    theMonths    = months_;
    theYears     = years_;
    }
    ```

    我们会得到奇怪的输出，比如

    ```
    I'll see in you in the future, on -858993460--858993460--858993460 . . . pencil me in!
    ```

    我把 `days_` 和 `theDays` 搞反了，所以我是在*从*我想要初始化的数据成员（它显然包含 -858993460——对于未初始化的变量，你永远不知道会是什么）复制*到*那个包含我想要值的参数（图 15-6）。

    ![../images/477913_1_En_15_Chapter/477913_1_En_15_Fig6_HTML.png](img/477913_1_En_15_Fig6_HTML.png)

    图 15-6

    一个完全搞反了的构造函数

    如果你在 `{` 之前使用带 `()` 的初始化方法，这种情况就不会发生。如果你试图初始化错误的东西，它会报告一个错误。

    ```
    Date::Date (int theDays, int theMonths, int theYears) :
    days_ (theDays), months_ (theMonths), years_ (theYears)...
    ```

### 练习

1.  编写一个 `Time` 类，用于记录早上起床、午睡等时间。包含相关的数据成员、一个打印函数和一个合适的构造函数。

2.  编写并测试一个函数 `Time currentTime()`。它将调用 `time`（就像我们在初始化随机数生成器时那样），获取自 1970 年 1 月 1 日以来的秒数。我们只关心自午夜以来的秒数。将其转换为秒、分钟和小时，并返回当前的 `Time`。它*不是* `Time` 的成员函数。

3.  为 `Date` 程序增加一个函数 `Date currentDate ()`，该函数像上一个问题一样调用 `time`，并获取当前的 `Date`。该函数*不是* `Date` 的成员函数。我之前关于时间从 1970 年 1 月 1 日开始计算的假设在你的机器上正确吗？

4.  （较难）为 `Date` 添加一个函数 `Date::totalDays ()`，该函数返回从公元前 1 年 12 月 31 日到该日期的总天数。你需要处理闰年。本书的示例代码中提供了一个解决方案。

5.  （较难）为 `Date` 添加一个函数 `Date::normalize ()`，用于在 `Date` 的一个或多个字段超出范围时进行修正：例如，`Date tooFar (32, 12, 1999);` 将使 `tooFar` 成为日期 1-1-2000。该函数应由构造函数调用。本书的示例代码中提供了一个解决方案。

    有没有更简单的方法来编写 `normalize` 和 `totalDays`？

## **const** 对象，**const** 成员函数…

考虑以下代码。

```
const Date PEARL_HARBOR_DAY (7, 12, 1941);
cout << "A date which will shall live in infamy is ";
PEARL_HARBOR_DAY.print (cout);
cout << ".\n";
```

将 `PEARL_HARBOR_DAY` 视为常量是合理的，因为它永远不会改变。（除非你有一台可用的时间机器。）然而，如果我们将其设为 `const`，代码将无法编译。为什么？

C++ 区分了可以修改对象的成员函数和不能修改对象的成员函数。这是一种防止错误的方法。如果 `print` 是那种可以修改 `Date` 的函数，我们就不应该允许它在常量 `Date` 上被调用。

由于 `print` 对于 `const` 对象*是*安全的，我们将这样告诉 C++：

```
class Date
{
...
void print (std::ostream&) const;
...
};
void Date::print (std::ostream& out) const
{
out << days_ << '-' << months_ << '-' << years_;
}
```

`()` 后面的 `const` 关键字告诉编译器：这个函数对于常量对象是安全的。它同时也告诉编译器，在编译 `print` 时，如果对数据成员做了任何修改，则生成一个错误。

有时，如果你遇到大量错误，可能会想把程序中的 `const` 关键字全部去掉。这不是个好主意。这个特性确实能保护我们免受真正的错误困扰。

### 防错指南

*   **你遇到了关于从** `const` **转换的错误。** 这通常意味着你在成员函数原型（以及函数体的第一行）的末尾忘记了一个 `const`。

*   **它说你的成员函数体与原型不匹配，但它们看起来明明一样。** 检查一下它们是否都是 `const`，或者都不是。

## …以及 `const` 参数

假设我们想将一个 `Date` 传递给函数 `fancyDisplay`，该函数以某种有趣的方式打印时间。

```
void fancyDisplay (Date myDate, ostream& out)
{
cout << "*************\n";
cout << "* "; myDate.print (out); cout << " *\n";
cout << "*************\n";
}
```

我没有为 `myDate` 使用 `&`，所以传入的不是 `myDate` 本身，而是一个副本。

从某种意义上说，这没问题，因为我们不想修改 `myDate`。但是复制比仅仅复制一个 `int` 开销更大——开销是其三倍，因为它有三个 `int`。随着我们创建更大的类，我们可能会发现这会降低程序的速度。

这是一个部分修复方案：

```
void fancyDisplay (Date& myDate, ostream& out);
```

这并不完美，因为现在我们允许 `fancyDisplay` 修改 `myDate`！还需要一件事。

```
void fancyDisplay (const Date& myDate, ostream& out);
```

现在 `fancyDisplay` 不会花时间复制 `myDate`，*并且*不能修改它。

### 对象作为函数参数的金科玉律

如果你想修改作为参数传入的对象，将其传递为 `TheClass& object`。

如果你不想修改，则将其传递为 `const TheClass& object`。

## 多个构造函数

我们不必将自己限制在一个构造函数上。我们可能希望有其他方式来创建 `Date`：

```
Date d (21, 12, 2000);         //使用我们旧的构造函数...
Date e (d);                    //e 现在与 d 完全相同
Date f;                        //现在是一个无参数的
Date dateArray [MAX_DATES];    //仍然无参数
Date g (22000);                //22000 天——差不多一辈子
```

让我们逐一分析。

### 拷贝构造函数

`Date` 的拷贝构造函数是那个唯一参数是另一个 `Date` 的构造函数。我们这样称呼它，因为它会制作一个副本（废话）。

```
Date::Date (const Date& other) :                  //"拷贝"构造函数
days_(other.days_), months_(other.months_), years_(other.years_)
{
}
```

这个声明使用了它：

```
Date e (d);
```

这个也使用了它：

```
Date e = d; //看起来像 =，但实际上是在调用拷贝构造函数
```

`=` 形式被称为“语法糖”：并非真正必要，但能使代码更易读。

拷贝构造函数还有另一个特别之处。如果 C++ 需要制作一个 `Date` 的副本，它会**隐式**地调用它，也就是说，无需你明确指示。两个例子：

```
void doSomethingWithDate (Date willBeCopied);
//我很少这样做，但如果我做了...
Date currentDate (); //没有 &，所以它返回一个副本
```

如果你不编写拷贝构造函数会怎样？C++ 会做出它认为最佳的复制猜测，而这个猜测有时会危险地错误。一个好的规则是：*始终指定拷贝构造函数*。

### 默认构造函数

```
Date::Date () :                             //"默认"构造函数
days_ (1), months_ (1), years_ (1)    //默认是公元 1 年 1 月 1 日
{
}
...
Date f;
Date dateArray[MAX_DATES];
```

如果你不知道如何初始化你的 `Date`，你可以不告诉它任何东西，它会使用它的**默认构造函数**：即不接受任何参数的构造函数。我们在处理数组时也这样做。所以我们总是编写默认构造函数。

### 提示

当声明一个类类型的数组时，C++ 会使用默认构造函数。^(⁴⁸)



### 转换构造函数

构造函数调用 `Date g (22000);` 需要 `Date` 将这些过多的天数转换为更常规的年、月、日格式。我将使用前面练习 5 中的 `normalize` 函数：如果给它 22,000 天，它会将其转换为 26 天、3 个月和 61 年。

```
Date::Date (int totalDays) :            //从 int 转换的构造函数
days_ (totalDays), months_ (1), years_ (1)
{
normalize ();
}
```

`normalize` 函数被此构造函数以及任何需要它的构造函数调用，应放在私有部分。`Date` 函数会在需要时调用它，因此其他代码无需调用。^(⁴⁹)

只有一个参数（且不是 `Date` 类型）的构造函数称为**转换构造函数**，因为它将其他类型（如 `int`）转换为正在编写的类。

你也可以这样调用它：`Date g = 22000;`。

与拷贝构造函数类似，如果 C++ 需要一个 `Date` 对象，但你提供了一个 `int`，它会隐式调用此构造函数。假设你调用 `void fancyDisplay (const Date& myDate, ostream& out);` 但传入了一个 `int`：`fancyDisplay (22000, cout);`。C++ 会将 22000 转换为一个 `Date` 对象，然后 `fancyDisplay` 处理该 `Date` 对象。很棒！

### 总结

每个构造函数都有责任确保数据成员处于某种可接受的状态。不幸的是，C++ 的基本类型允许你在不初始化的情况下声明*它们*。但我们可以构造我们的类，以便 C++ 初始化所有数据成员。

由于前面提到的问题，我建议遵循以下准则：

### 构造函数黄金法则

始终指定默认构造函数和拷贝构造函数。

### 防错指南

*   **你声明了一个对象，使用了默认构造函数，但编译器无法识别它。**

    ```
    Date z ();
    z.print (); //错误信息显示 z 是一个 Date() (?)
    //或者至少不是类类型
    ```

    使用 `()` 让编译器认为你在声明一个返回 `Date` 类型的函数 `z` 的原型。我的意思是，它怎么能判断这不是你的本意呢？

    解决方案是去掉括号：`Date z;`。

*   **“非法的拷贝构造函数”或“无效的构造函数”**，当使用此拷贝构造函数原型时：`Date (Date other);`。

    假设编译器允许你调用这个函数。由于没有 `&`，它要做的第一件事就是复制 `other`。如何复制？通过调用拷贝构造函数。这意味着它必须复制 `other`。这又意味着它调用拷贝构造函数。如此循环，直到内存耗尽。

    这是**意外递归**，即函数在你无意中调用了自身。好在编译器（Visual Studio 或 g++）能捕捉到这个问题。解决方案：使用 `const &` 参数。

## 用于代码复用的默认参数

我们可以通过告诉 C++，如果某些函数没有提供参数，它应该自动填充适当的参数，从而节省更多工作。

例如，我已经厌倦了在 `myDate.print (cout);` 中指定 `cout`。通常不就是 `cout` 吗？但我不想把 `cout` 硬编码到函数中，因为我以后可能想打印到文件。

所以我修改了原型：

```
void print (ostream& out = cout) const;
```

现在我可以直接说 `myDate.print();`，编译器会认为：“他没指定，所以他肯定想要 `cout`。”

我有一个接受三个 `int` 参数的构造函数，一个接受一个 `int` 参数的，还有一个不接受参数的。如果我使用默认参数，可以将它们合并为一个函数：

```
class Date
{
public:
Date (int theDays=1, int theMonths=1, int theYears=1);
//默认值放在原型中
...
};
...
Date::Date (int theDays, int theMonths, int theYears) :
days_ (theDays), months_ (theMonths), years_ (theYears)
{
normalize ();
}
```

现在我可以使用零到三个参数调用它：

```
Date Jan1_1AD;
Date convertedFromDays   (22000);
const Date CINCO_DE_MAYO (5, 5);
Date doomsday            (21, 12, 2012); //嗯，那并没有发生
```

我可以完成之前用多个构造函数所做的所有事情，但只需编写一个构造函数；而且我还免费获得了一个新的构造函数，它接受日和月参数。

这也适用于非成员函数：

```
void printRatio (int divisor, int dividend, int base=10);
```

如果某些参数有默认值而某些没有，那么有默认值的参数放在最后。编译器不希望混淆你打算省略哪些参数。

## **Date** 程序（到目前为止）

以下是我们已有的内容（示例 15-3）。`fancyDisplay` 现在有一个用于 `cout` 的默认参数。

我还添加了一个枚举类型 `Month` 以及 `isLeapYear` 和其他两个函数的原型。它们与日期相关，但不是 `Date` 的成员。

我可以让 `Month` 成为成员……但要引用（比如）`JUNE`，我必须写成 `Date::JUNE`，这很笨拙。

让 `isLeapYear` 成为 `Date` 的成员没有意义。它不需要访问 `Date` 的数据成员 `days_`、`months_` 和 `years_`。但更重要的是，它不是对 `Date` 对象执行的操作，而是对年份（一个 `int`）执行的操作。它属于 `Date` 的*范畴*，但不是 `Date` 的一个方面，所以我不让它成为成员。

```
//一个打印约会时间并演示 Date 类的程序
// ...目前功能不多
//  -- 摘自《C++ for Lazy Programmers》
#include 
using namespace std;
enum Month {JANUARY=1, FEBRUARY, MARCH, APRIL, MAY, JUNE,
JULY, AUGUST, SEPTEMBER, OCTOBER, DECEMBER};
bool isLeapYear   (int year);
int  daysPerYear  (int year);
int  daysPerMonth (int month, int year);
//我们必须指定年份，以防月份
//  是 FEBRUARY 且是闰年
class Date
{
public:
Date (int theDays=1, int theMonths=1, int theYears=1);
//由于默认参数，
//  这同时充当了接受 3 个 int 的构造函数；
//  一个新的接受日和月的构造函数；
//  从 int 转换的构造函数；
//  以及默认构造函数
Date (const Date&);       //拷贝构造函数
void print (std::ostream& out = std::cout) const;
int totalDays   () const; //自公元前 1 年 12 月 31 日以来的总天数
operator int () const { return totalDays (); }
private:
int days_;
int months_;
int years_;
void normalize  ();
};
Date::Date (int theDays, int theMonths, int theYears) :
days_ (theDays), months_ (theMonths), years_ (theYears)
{
normalize ();
}
Date::Date (const Date& other) :
days_ (other.days_), months_ (other.months_),
years_ (other.years_)
{
}
void Date::print (std::ostream& out) const
{
out << days_ << '-' << months_ << '-' << years_;
}
//Date::totalDays 和 Date::normalize 来自前面的练习
//  以及 isLeapYear, daysPerYear, 和 daysPerMonth
//  此处省略，但它们在本书的示例代码中
void fancyDisplay (const Date& myDate, ostream& out = std::cout)
{
cout << "*************\n";
cout << "* "; myDate.print (); cout << " *\n";
cout << "*************\n";
}
int main ()
{
enum {MAX_DATES = 10};
Date d (21, 12, 2000);          //使用我们旧的构造函数...
Date e = d;                     //e 现在与 d 完全相同
Date f;                         //现在是一个无参数的
Date dateArray [MAX_DATES];     //仍然无参数
Date g (22000);                 //22,000 天，差不多一辈子
cout << "这应该打印 26-3-61 并带有许多 *:\n";
fancyDisplay (22000);           //测试从 int 转换的构造函数
return 0;
}
示例 15-3
另一个使用 Date 类的程序
```

### 练习

1.  使用本章其余部分学到的知识更新 `Time` 类。

脚注 1   2   3   4   5

