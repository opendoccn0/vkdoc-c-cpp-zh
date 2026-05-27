# 27. 冷门知识（不太推荐）

这些特性确实存在；在极少数情况下可能有用；但我几乎从不使用它们。

## `protected` 成员与 `protected` 继承

考虑示例 27-1 中的类。`Phone` 有一个成员 `numCalls_`，用于记录所有 `Phone` 对象曾经拨打过的所有通话次数。有一个函数可以修改它，但它是私有的，因为我们确实只应该在执行 `call()` 时更新 `numCalls_`。

```
class Phone
{
public:
    void call() { /* 执行一些操作，然后 */ incNumCalls(); }
    static int numCalls() { return numCalls_; }
private:
    void incNumCalls   () { ++numCalls_;      }
    static int numCalls_;
};
示例 27-1
Phone 类
```

但现在，人类文明迎来了曙光，出现了 `MobilePhone`。当它们拨打电话时，也需要增加那个数字。但它们无法访问 `Phone::incNumCalls()`，因为它是私有的。而且我们出于充分的理由已经决定不将其设为公有。我们还能做什么呢？

C++ 提供了另一种访问说明符：`protected`（受保护的，见示例 27-2）。外部世界无法看到它（就像私有成员一样），但它对子类是可见的。问题解决了。

```
class Phone
{
public:
    void call() { /* 执行一些操作，然后 */ incNumCalls(); }
    static int numCalls() { return numCalls_; }
protected:
    void incNumCalls   () { ++numCalls_;      }
private:
    static int numCalls_;
};
class MobilePhone : public Phone
{
public:
    void call() { /* 处理基站相关操作，然后 */ incNumCalls(); }
};
示例 27-2
Phone 和 MobilePhone 通过 protected 共享家族秘密
```

`protected` 还为我们提供了一种新的继承方式。假设当你进行移动通话时，需要一些额外的安全性。那么在 `MobilePhone` 中，我将弃用旧的 `call` 并添加一个新函数 `secureCall`。

```
class MobilePhone :  Phone
{
public:
    void secureCall()
    {
        makeSecure ();
        /* 处理基站相关操作 */
        incNumCalls();
    }
    void makeSecure (); // 具体实现方式略
};
```

使用公有继承（图 27-1）时，子类中成员的访问权限与父类中相同。不会添加新的访问限制。

但这会让外部世界在 `MobilePhone` 对象上使用不安全的、继承而来的 `call` 函数。也许私有继承（如图 27-2 所示）会更好？看起来确实如此。

![../images/477913_1_En_27_Chapter/477913_1_En_27_Fig2_HTML.png](img/477913_1_En_27_Fig2_HTML.png)
图 27-2 带有 protected 成员的私有继承

![../images/477913_1_En_27_Chapter/477913_1_En_27_Fig1_HTML.png](img/477913_1_En_27_Fig1_HTML.png)
图 27-1 带有 protected 成员的公有继承

现在，我要为 `MobilePhone` 添加一个子类：`SatellitePhone`。它的通话方式不同：

```
class SatellitePhone : public MobilePhone
{
public:
    void secureCall()
    {
        makeSecure ();
        /* 处理卫星相关操作 */
        incNumCalls();
    }
    //makeSecure 是继承来的，并且是公有的
};
```

问题：`SatellitePhone` 无法使用 `incNumCalls`。私有继承将其放入了 `MobilePhone` 的私有部分。

我们可以使用受保护继承，如图 27-3 所示。它类似于公有继承，只是继承来的公有成员会变成受保护的。

![../images/477913_1_En_27_Chapter/477913_1_En_27_Fig3_HTML.png](img/477913_1_En_27_Fig3_HTML.png)
图 27-3 受保护继承以及 `SatellitePhone` 问题的解决方案

现在子类都是安全的，并且所有类都能按需访问 `incNumCalls()`。

```
Phone P;            P.call();
MobilePhone MP;    MP.secureCall();
SatellitePhone SP; SP.secureCall();
assert(Phone::numCalls() == 3); // 断言将成功
```

在你拥有孙子类之前，使用私有继承还是受保护继承根本无关紧要。即使有了孙子类，可能也无关紧要。我几乎从不需要 `protected` 成员或受保护继承。

## 模板特化

你通常也不需要这个，但当你需要的时候……

假设我有一个 `Superhero*` 类型的 `Vector`（第 20 章的 `Vector`）。（很可能我正在处理 `Superhero` 的子类，就像第 21 章的 `Shape` 一样。）`Superhero` 可以通过 `<<` 打印，所以 `Vector::print` 应该可以正常工作：

```
template <typename T>
void Vector::print (ostream& out) const
{
    for (int i = 0; i < size(); ++i)
        out << (*this)[i] << '/';
}
```

我添加了一些 `Superhero`：Somewhat Competent Boy、Amazing Girl 等等，然后像这样打印：

```
cout << superheroes << endl;
```

得到的结果是：

```
0x2fc7f80/0x2fc7fa0/0x2fc7fc0/0x2fc6de8/
```

真有趣。为什么这么奇怪？

它做了我们告诉它的事。我们给了它一个指针的 `Vector`，并告诉它打印它们，果然，它打印了指针，也就是内存地址。

我们将添加一个新版本的 `Vector::print`，这样如果元素类型是 `Superhero*`，它就会打印 `Superhero` 本身（示例 27-3）。

```
template<>
void Vector<Superhero*>::print (ostream& out) const
{
    for (unsigned int i = 0; i < size(); ++i)
        out << *((*this)[i]) << '/';
}
示例 27-3
一个模板特化
```

开头的 `template<>` 表明这是一个模板的**特化**：我们不是在告诉 C++ 如何打印*任何* `Vector`，而只是 `Superhero*` 类型的 `Vector`。

这是我们的新输出：`Somewhat Competent Boy/Amazing Girl/Superpolite Man/Wunderkind/`

关于模板特化的更多信息，请参阅 Bjarne Stroustrup 的《C++ 程序设计语言》或互联网。

### 练习

1.  编写一个函数 `printBase3`，它以三进制打印一个 `int`。然后编写一个 `Vector<T>::print` 的特化版本，以三进制打印所有 `int`。
2.  编写一个函数 `isOrdered`，如果 `std::pair` 的 `first` 小于（`<`）其 `second`，则返回 `true`。
    ……除非 first 和 second 是 `const char*`，在这种情况下，它使用 `strcmp` 来进行判断。

## `friend`（友元），以及为什么你不该使用它

本节的示例使用了文件 I/O（第 13 章）。

考虑一个使用地图的程序。它读取几个`Area`（区域），如图 27-4 所示，每个区域都有一个名称和边界框（该`Area`向北、南、西、东延伸的范围）。然后程序报告哪个`Area`最靠北。示例 27-4 和 27-5 展示了源代码，为简洁起见省略了部分代码。

![../images/477913_1_En_27_Chapter/477913_1_En_27_Fig4_HTML.jpg](img/477913_1_En_27_Fig4_HTML.jpg)
图 27-4 一个包含四个`Area`的地图，其中一个`Area`显示了边界框

```
//Program to read in regions from a file, and tell which
//  is furthest north.
//      -- from _C++ for Lazy Programmers_
#include <iostream>
#include <fstream>
#include <vector>
#include "area.h"
using namespace std;
int main ()
{
    vector<Area> myAreas;
    ifstream infile("regions.txt");
    if (!infile)
    {
        cerr << "Couldn't open regions.txt\n";
        return 1;
    }
    Area area;
    while (infile >> area)
        if (infile) myAreas.push_back (area);
    //find the northernmost Area
    int northernmostIndex = 0;
    for (unsigned int i = 1; i < myAreas.size(); ++i)
        if (furtherNorthThan (myAreas[i],myAreas[northernmostIndex]))
            northernmostIndex = i;
    //print it
    cout << "The northernmost area is "
         << myAreas [northernmostIndex]
         << endl;
    return 0;
}
示例 27-5
findNorthernmostArea.cpp
```

```
//Class Area
//Each Area is read in as
//      <top> <bottom> <left> <right> <name>
//  as in
//  8 2 1 4 Blovinia
//...and that's what an Area contains
//      -- from _C++ for Lazy Programmers_
#ifndef AREA_H
#define AREA_H
#include <iostream>
#include <string>
class Area
{
public:
    enum Direction { NORTH, SOUTH, EAST, WEST };
    enum           { DIRECTIONS = 4 };
    Area () {}
    Area (const Area& other);
    const Area& operator= (const Area& other);
    void read  (std::istream& in );
    void print (std::ostream& out) const { out << boundingBox_[NORTH] << ' '
                                               << boundingBox_[SOUTH] << ' '
                                               << boundingBox_[WEST]  << ' '
                                               << boundingBox_[EAST]  << ' '
                                               << name_ << ' '; }
    // Friend function declaration
    friend bool furtherNorthThan (const Area& a, const Area& b);
private:
    int    boundingBox_[DIRECTIONS]; // north, south, west, east
    std::string name_;
    void setBoundingBox (int top, int bottom, int left, int right);
    int  getBoundingBox (Direction d) const { return boundingBox_[d]; }
};
std::istream& operator>> (std::istream& in,  Area&      a);
std::ostream& operator<< (std::ostream& out, const Area& a);
bool furtherNorthThan (const Area& a, const Area& b)
{
    return a.getBoundingBox (Area::NORTH) > b.getBoundingBox (Area::NORTH);
}
#endif //AREA_H
示例 27-4
area.h
```

我知道我在这里编写了清晰、注释良好的代码（而且我也很谦虚），所以不再进一步解释。但是当`furtherNorthThan`尝试访问`boundingBox_`时，编译器会报隐私违规错误。它是对的：`boundingBox_`*是*私有的。

C++ **友元**是解决此问题的方法。如果一个函数与某个类的关系如此紧密，以至于它完全可以成为一个成员函数——但将其设为成员函数又不方便——那么你可以授予它访问所有成员（包括私有成员）的权限，就像它本身就是成员一样。方法如下：在类`Area`的某处（我把它放在顶部，这样位置始终固定），为函数添加一个`friend`声明（示例 27-6）。

```
class Area
{
    friend bool furtherNorthThan (const Area& a, const Area& b);
    ...
};
示例 27-6
Area 的友元
```

现在程序应该可以正常编译，并报告 Morgravia 是最靠北的区域。

你也可以将一个类声明为`friend`：

```
class Area
{
    friend class OtherClassITrust;
    ...
```

或者将其他类的某个成员函数声明为友元：

```
class Area
{
    friend void OtherClassIPartlyTrust::functionIFullyTrust();
    ...
```

这是个好主意吗？

根据 Marshall Cline 和 C++ Super-FAQ 的说法，^(⁷⁶)是的。他认为`friend`函数是公共接口的一部分，就像公共成员函数一样。它不会违反安全性，而只是安全性的另一部分。

我理解他的观点，但我想不出一个不能用其他方式实现的例子。在示例 27-4 中，我们可以将

```
bool furtherNorthThan (const Area& a, const Area& b);
```

替换为

```
bool Area::furtherNorthThan (const Area& b) const;
```

这就是我们对像`<`这样的运算符所做的。为什么这个不也这样做呢？

我以前将流 I/O 运算符`>>`和`<<`设为它们所打印/读取的类的友元；现在，我让它们调用成员函数`print`和`read`。使用`friend`可能更简单，但差别不大。

如果你想使用它，请按照专家的建议使用：用于与所讨论的类紧密相关的事物，以便它们可以被视为该类对外接口的一部分。我敢打赌你不会经常用到它。

## 用户自定义转换

我们是否应该添加一种方法，以便在需要时从`String`隐式转换为`const char*`？这很合理：许多内置函数期望一个`char*`，你可能更喜欢`myInFile.open (filename);`而不是`myInFile.open (filename.c_str())`，尤其是在你第 100 次输入它的时候。所以我们将添加它（示例 27-7）。

```
class String
{
public:
    ...
    const char* c_str    () const      { return contents_;            }
    operator const char* () const      { return c_str ();             }
    //will implicitly cast from String to const char*
    ...
};
示例 27-7
String，带有一个用户自定义的转换运算符
```

对于`myInFile.open`的调用来说，这工作得很好。然后我们尝试一个简单的字符串比较：

```
if (str1 == "END")
    cout << "Looks like we've reached the END.\n";
```

它不再能编译——会报出关于歧义或重载过多的错误。

这是对的：现在有*两种*方法可以匹配运算符`==`的参数：将`"END"`隐式转换为另一个`String`，并使用`String`的`==`进行比较；或者使用转换运算符将`str1`隐式转换为`char*`，并使用`char*`的`==`进行比较。

解决方案是在函数前面加上关键字`explicit`：^(⁷⁷)`explicit operator const char* () const { return c_str (); }`

现在我们可以进行转换，但必须*明确说明*我们要进行转换：`myInFile.open ((const char*) filename);`

这可行，但我们是否比使用`filename.c_str()`获得了什么好处呢？

我似乎从未找到一种既安全又省时地使用此功能的方法。也许你会找到。

### 练习

在每个练习中，最好使用`explicit`来避免歧义。

1.  为之前练习中的`Point2D`类添加一个转换为`double`的运算符。`Point2D`的`double`版本是其模长：![$$ \sqrt{{\mathrm{x}}²+{\mathrm{y}}²} $$](img/477913_1_En_27_Chapter_TeX_IEq1.png)。
2.  为`Fraction`类添加一个转换为`double`的运算符。例如，1/2 的`double`版本是 0.5（当然）。

脚注 1   2   3