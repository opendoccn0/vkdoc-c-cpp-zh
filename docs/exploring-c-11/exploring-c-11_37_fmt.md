# 37. 继承

## 摘要

上一篇探索介绍了通用的面向对象编程原则。现在是时候看看如何将这些原则应用于 C++了。

上一篇探索介绍了通用的面向对象编程原则。现在是时候看看如何将这些原则应用于 C++了。

## 派生类

定义派生类与定义其他类类似，区别在于需要在冒号后指定基类的访问级别和名称。请参阅清单 37-1 中为支持图书馆而定义的一些简单类示例。图书馆中的每个项目都是某种作品：书籍、杂志、电影等。为简单起见，`work` 类只有两个派生类：`book` 和 `periodical`。

### 清单 37-1. 定义派生类

```cpp
class work
{
public:
  work() = default;
  work(work const&) = default;
  work(std::string const& id, std::string const& title) : id_{id}, title_{title} {}
  std::string const& id()    const { return id_; }
  std::string const& title() const { return title_; }
private:
  std::string id_;
  std::string title_;
};

class book : public work
{
public:
  book() : work{}, author_{}, pubyear_{} {}
  book(book const&) = default;
  book(std::string const& id, std::string const& title, std::string const& author,
       int pubyear)
    : work{id, title}, author_{author}, pubyear_{pubyear}
  {}
  std::string const& author() const { return author_; }
  int pubyear()               const { return pubyear_; }
private:
  std::string author_;
  int pubyear_; ///< 出版年份
};

class periodical : public work
{
public:
  periodical() : work{}, volume_{0}, number_{0}, date_{} {}
  periodical(periodical const&) = default;
  periodical(std::string const& id, std::string const& title, int volume,
             int number,
             std::string const& date)
    : work{id, title}, volume_{volume}, number_{number}, date_{date}
  {}
  int volume()              const { return volume_; }
  int number()              const { return number_; }
  std::string const& date() const { return date_; }
private:
  int volume_;       ///< 卷号
  int number_;       ///< 期号
  std::string date_; ///< 出版日期
};
```

当你使用 `struct` 关键字定义类时，默认访问级别是 `public`。对于 `class` 关键字，默认是 `private`。这些关键字也会影响派生类。除极少数情况外，`public` 是这里正确的选择，这也是我在清单 37-1 中编写这些类时使用的。

同样在清单 37-1 中，请注意初始化列表有一些新内容。派生类可以（并且应该）通过列出基类名称及其初始化器来初始化其基类。你可以通过传递正确的参数来调用任何构造函数。如果你在初始化列表中省略了基类，编译器将使用基类的默认构造函数。

你认为如果基类没有默认构造函数会发生什么？

*   _____________________________________________________________

试试看。将 `work` 的默认构造函数从 `= default` 改为 `= delete`，然后尝试编译清单 37-1 的代码。（添加一个简单的 `main()` 函数，以确保你编写了一个完整的程序，并且务必 `#include` 所有必要的头文件。）会发生什么？

*   _____________________________________________________________

没错；编译器会报错。你收到的具体错误信息因编译器而异。我收到类似以下的信息：

```
$ g++ -ansi -pedantic list3701err.cpp
list3701err.cpp: 在构造函数 'book::book()' 中：
list3701err.cpp:17:41: 错误：使用了已删除的函数 'work::work()'
book() : work{}, author_{}, pubyear_{0} {}
 ^
list3701err.cpp:4:3: 错误：在此处声明
work() = delete;
 ^
list3701err.cpp: 在构造函数 'periodical::periodical()' 中：
list3701err.cpp:33:56: 错误：使用了已删除的函数 'work::work()'
periodical() : work{}, volume_{0}, number_{0}, date_{} {}
 ^
list3701err.cpp:4:3: 错误：在此处声明
work() = delete;
 ^
```

基类总是在成员之前被初始化，从类树的根开始。你可以通过编写从构造函数中打印消息的类来亲自观察这一点，如清单 37-2 所示。

### 清单 37-2. 从构造函数打印消息以说明构造顺序

```cpp
#include <iostream>
class base
{
public:
  base() { std::cout << "base\n"; }
};
class middle : public base
{
public:
  middle() { std::cout << "middle\n"; }
};
class derived : public middle
{
public:
  derived() { std::cout << "derived\n"; }
};
int main()
{
  derived d;
}
```

你期望清单 37-2 中的程序输出什么？

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

试试看。你实际得到的输出是什么？

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

你猜对了吗？________________ 为了确保全面，我得到的结果如下：

`base`

`middle`

`derived`

请记住，如果你在初始化器中省略了基类，或者完全省略了初始化器列表，则会调用基类的默认构造函数。清单 37-2 只包含默认构造函数，因此发生的情况是：`derived` 的构造函数首先调用 `middle` 的默认构造函数。`middle` 的构造函数首先调用 `base` 的默认构造函数，而 `base` 的构造函数除了执行其函数体外无事可做。然后它返回，`middle` 的构造函数体执行并返回，最后让 `derived` 运行其函数体。

## 成员函数

派生类继承基类的所有成员。这意味着派生类可以调用任何公有成员函数并访问任何公有数据成员。派生类的任何用户也可以这样做。因此，你可以调用 `book` 对象的 `id()` 和 `title()` 函数，并且会调用 `work::id()` 和 `work::title()` 函数。

访问级别会影响派生类，因此派生类无法访问基类的任何私有成员。（在探索 66 中，你将了解到第三种访问级别，它可以将成员与外部窥探隔离开来，同时允许派生类访问。）因此，`periodical` 类无法访问 `id_` 或 `title_` 数据成员，因此派生类无法意外更改 `work` 的标识或标题。通过这种方式，访问级别确保了类的完整性。只有声明数据成员的类才能更改它，因此它可以验证所有更改、阻止更改，或者以其他方式控制谁以及如何更改该值。

如果派生类声明了一个与基类同名的成员函数，则在派生类中只能看到派生类的函数。派生类中的函数被称为 `遮蔽` 了基类中的函数。通常，你应该避免这种情况，但在某些情况下，你非常希望使用相同的名称，而又不遮蔽基类函数。在下一个探索中，你将了解其中一种情况。稍后，你将学习其他情况。

## 析构函数

当一个对象被销毁时——可能是因为定义它的函数结束并返回——有时你需要执行一些清理工作。类有另一个特殊的成员函数，它在对象被销毁时执行清理。这个特殊的成员函数被称为析构函数。

与构造函数类似，析构函数没有返回值。析构函数的名称是类名前面加上波浪号（`∼`）。清单 37-3 为清单 37-2 中的示例类添加了析构函数。

**清单 37-3. 析构函数的调用顺序**

```cpp
#include <iostream>

class base
{
public:
    base()  { std::cout << "base\n"; }
    ∼base() { std::cout << "∼base\n"; }
};

class middle : public base
{
public:
    middle()  { std::cout << "middle\n"; }
    ∼middle() { std::cout << "∼middle\n"; }
};

class derived : public middle
{
public:
    derived()  { std::cout << "derived\n"; }
    ∼derived() { std::cout << "∼derived\n"; }
};

int main()
{
    derived d;
}
```

你期望清单 37-3 中的程序输出什么？

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

尝试运行它。你实际得到了什么？

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

你答对了吗？________________ 当一个函数返回时，它会以与构造顺序相反的顺序销毁所有局部对象。当析构函数运行时，它首先通过执行析构函数的函数体来销毁最派生的类。然后它会调用直接基类的析构函数。因此，在下面的示例中，析构函数以与构造相反的顺序运行。

`base`

`middle`

`derived`

`∼derived`

`∼middle`

`∼base`

如果你不编写析构函数，编译器会为你生成一个平凡的析构函数。无论你是自己编写，还是编译器隐式生成析构函数，在每个析构函数体执行完毕后，编译器都会安排为每个数据成员调用析构函数，然后从最派生类开始，为基类执行析构函数。对于这些示例中的简单类，编译器生成的析构函数工作得很好。稍后，你将发现析构函数更有趣的用途。目前，主要目的只是为了可视化对象的生命周期。

仔细阅读清单 37-4。

**清单 37-4. 构造函数和析构函数**

```cpp
#include <iostream>
#include <vector>

class base
{
public:
    base(int value) : value_{value} { std::cout << "base(" << value << ")\n"; }
    base() : base{0} { std::cout << "base()\n"; }
    base(base const& copy)
        : value_{copy.value_}
        { std::cout << "copy base(" << value_ << ")\n"; }
    ∼base() { std::cout << "∼base(" << value_ << ")\n"; }

    int value() const { return value_; }

    base& operator++()
    {
        ++value_;
        return *this;
    }

private:
    int value_;
};

class derived : public base
{
public:
    derived(int value): base{value} { std::cout << "derived(" << value << ")\n"; }
    derived() : base{} { std::cout << "derived()\n"; }
    derived(derived const& copy)
        : base{copy}
        { std::cout << "copy derived(" << value() << "\n"; }
    ∼derived() { std::cout << "∼derived(" << value() << ")\n"; }
};

derived make_derived()
{
    return derived{42};
}

base increment(base b)
{
    ++b;
    return b;
}

void increment_reference(base& b)
{
    ++b;
}

int main()
{
    derived d{make_derived()};
    base b{increment(d)};
    increment_reference(d);
    increment_reference(b);
    derived a(d.value() + b.value());
}
```

在表 37-1 的左侧列中填入你期望程序产生的输出。

**表 37-1. 运行清单 37-4 中程序的预期结果和实际结果**

| 预期输出 | 实际输出 |
| --- | --- |
| ___________________________________________________ |
| ___________________________________________________ |
| ___________________________________________________ |
| ___________________________________________________ |
| ___________________________________________________ |

尝试运行它。在表 37-1 的右侧列中填入实际输出，并比较两列。你全都答对了吗？________________。

以下是我系统上生成的输出，并附带一些注释。请记住，编译器在优化掉对复制构造函数的额外调用方面有一定的自由度。你可能会在输出中看到多出一两个额外的复制调用。

`base(42)                       // 在 make_derived() 内部`
`derived(42)                    // 在 make_derived() 中完成构造`
`copy base(42)                  // 在调用 increment() 时复制到 b`
`copy base(43)                  // 将 increment 的返回值复制到 main 中的 b`
`∼base(43)                      // 销毁临时返回值`
`base(87)                       // 在 main 中构造 a`
`derived(87)                    // 在 main 中构造 a`
`∼derived(87)                   // main 结束：销毁 a`
`∼base(87)                      // 销毁 a`
`∼base(44)                      // 销毁 b`
`∼derived(43)                   // 销毁 d`
`∼base(43)                      // 完成销毁 d`

注意，按引用传递（`increment_reference`）不会调用任何构造函数，因为没有构造任何对象。相反，引用被传递给函数，并且被引用的对象被递增。

顺便提一下，我还没有向你展示如何重载递增运算符，但你大概已经猜到了它是如何工作的（在类 `base` 中）。递减运算符类似。

## 访问级别

在本节探索的开头，我建议你在基类名称前使用 `public`，但从未解释原因。现在是时候为你补充细节了。

访问级别对继承的影响与对成员的影响相同。当你使用 `struct` 关键字定义类，或在基类名称前使用 `public` 关键字时，就会发生公有继承。公有继承意味着派生类以基类中成员相同的访问级别继承基类的每个成员。除非在极少数情况下，这恰恰是你想要的。

当你使用 `private` 关键字时，就会发生私有继承，并且当你使用 `class` 关键字定义类时，这是默认的继承方式。私有继承使基类的每个成员保持私有，并且派生类的用户无法访问。编译器仍然会在必要时调用基类的构造函数和析构函数，并且派生类仍然继承基类的所有成员。派生类可以调用基类的任何公有成员函数，但其他人不能通过派生类调用它们。就好像派生类将所有继承的成员重新声明为 `private`。私有继承允许派生类在不满足替换原则的情况下使用基类。这是一种高级技术，我建议你仅在适当的成人监督下尝试。

如果编译器抱怨成员不可访问，很可能你忘记在类定义中包含 `public` 关键字。尝试编译清单 37-5 来理解我的意思。

### 清单 37-5. 意外地私有继承

```
class base
{
public:
  base(int v) : value_{v} {}
  int value() const { return value_; }
private:
  int value_;
};

class derived : base
{
public:
  derived() : base{42} {}
};

int main()
{
  base b{42};
  int x{b.value()};
  derived d{};
  int y{d.value()};
}
```

编译器会发出错误消息，抱怨 `base` 是私有的或无法从 `derived` 访问，或类似的内容。

## 编程风格

如有疑问，请将数据成员和成员函数设为私有，除非并且直到你知道需要将某个成员设为公有。一旦某个成员成为公有接口的一部分，任何使用你类的人都可以自由使用该成员，并且你会有更多的代码依赖。更改公有成员意味着查找并修复所有这些依赖。保持公有接口尽可能小。如果以后需要添加成员，你可以添加，但删除成员或将其从公有更改为私有要困难得多。任何时候你需要添加成员来支持公有接口，请将支持函数和数据成员设为私有。

使用公有继承，而不是私有继承。请记住，继承的成员也会成为派生类公有接口的一部分。如果你更改了基类，可能需要在派生类中编写额外的成员，以弥补原始基类中存在但新基类中缺失的成员。下一节探索将继续讨论派生类如何与基类协同工作以提供重要功能。