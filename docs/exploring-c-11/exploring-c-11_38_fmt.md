# 38. 虚函数

### 摘要

派生类很有趣，但你能用它们做的事情并不多——至少目前如此。下一步是了解 C++ 如何实现类型多态，本节探索将带你踏上这段旅程。

派生类很有趣，但你能用它们做的事情并不多——至少目前如此。下一步是了解 C++ 如何实现类型多态，本节探索将带你踏上这段旅程。

## 类型多态

回顾探索 36，类型多态是指类型 B 的变量能够呈现从 B 派生的任何类的“形式”。显而易见的问题是：“如何实现？”C++ 中的关键在于使用一个神奇的关键字在基类中声明一个成员函数，并在派生类中使用另一个神奇的关键字实现该函数。这个神奇的关键字告诉编译器你想要调用类型多态，然后编译器实现多态魔法。定义一个基类引用类型的变量，并用派生类类型的对象初始化它。当你为对象调用多态函数时，编译后的代码会检查对象的实际类型，并调用该函数的派生类实现。将函数转变为多态函数的神奇关键字是 `virtual`。派生类则使用 `override` 标记。

例如，假设你希望能够以标准（大致）的书目格式打印图书馆中的任何作品（参见清单 37-1）。对于书籍，我使用以下格式：

> 作者，标题，年份。

对于期刊，我使用：

> 标题，卷号(期号)，日期。

向每个类添加一个 `print` 成员函数来打印这些信息。由于此函数在每个派生类中具有不同的行为，因此该函数是多态的，所以在基类的 `print` 声明前使用 `virtual` 关键字，并在每个派生类声明后使用 `override`，如清单 38-1 所示。

### 清单 38-1. 向每个从 `work` 派生的类添加多态 `print` 函数

```cpp
class work
{
public:
    work() = default;
    work(work const&) = default;
    work(std::string const& id, std::string const& title) : id_{id}, title_{title} {}
    virtual ∼work() {}
    std::string const& id()    const { return id_; }
    std::string const& title() const { return title_; }
    virtual void print(std::ostream&) const {}
private:
    std::string id_;
    std::string title_;
};

class book : public work
{
public:
    book() : work{}, author_{}, pubyear_{0} {}
    book(book const&) = default;
    book(std::string const& id, std::string const& title, std::string const& author,
         int pubyear)
        : work{id, title}, author_{author}, pubyear_{pubyear}
    {}
    std::string const& author() const { return author_; }
    int pubyear()               const { return pubyear_; }
    void print(std::ostream& out)
        const override
    {
        out << author() << ", " << title() << ", " << pubyear() << ".";
    }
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
    void print(std::ostream& out)
        const override
    {
        out << title() << ", " << volume() << '(' << number() << "), " <<
            date() << ".";
    }
private:
    int volume_;       ///< 卷号
    int number_;       ///< 期号
    std::string date_; ///< 出版日期
};
```

### 提示

在基类中编写存根函数（例如 `print()`）时，省略参数名称。编译器只需要参数类型。如果参数或变量未被使用，某些编译器会发出警告，即使编译器没有发出警告，对于阅读你代码的人来说，这也是一个明确的信号，表明这些参数未被使用。

一个拥有 `work` 对象引用的程序可以调用 `print` 成员函数来打印该作品，并且由于 `print` 是多态的（即虚函数），C++ 环境会施展其魔法，确保根据 `work` 对象实际上是 `book` 还是 `periodical` 来调用正确的 `print` 函数。要查看此演示，请阅读清单 38-2 中的程序。

### 清单 38-2：调用`print`函数

```cpp
#include <iostream>
#include <string>
// 清单 38-1 的全部内容应在此处
... 为简洁起见省略 ...

void showoff(work const& w)
{
    w.print(std::cout);
    std::cout << '\n';
}

int main()
{
    book sc{"1", "The Sun Also Crashes", "Ernest Lemmingway", 2000};
    book ecpp{"2", "Exploring C++", "Ray Lischner", 2013};
    periodical pop{"3", "Popular C++", 13, 42, "January 1, 2000"};
    periodical today{"4", "C++ Today", 1, 1, "January 13, 1984"};
    showoff(sc);
    showoff(ecpp);
    showoff(pop);
    showoff(today);
}
```

你期望的输出是什么？

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

尝试运行。你实际得到的输出是什么？

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

`showoff`函数无需了解`book`或`periodical`类。就它而言，`w`是对`work`对象的引用。你唯一能调用的成员函数是那些在`work`类中声明的。然而，当`showoff`调用`print`时，如果对象的真实类型是`book`或`periodical`，它将调用`book`的`print`或`periodical`的`print`。

编写一个输出运算符（`operator<<`），通过调用`work`对象的`print`成员函数来打印它。将你的解决方案与我的解决方案（如清单 38-3 所示）进行比较。

### 清单 38-3：类`work`的输出运算符

```
std::ostream& operator<<(std::ostream& out, work const& w)
{
    w.print(out);
    return out;
}
```

编写输出运算符是完全正常的。只需确保将`w`声明为引用。多态魔法不会发生在普通对象上，只会发生在引用上。使用这个运算符，你可以将任何派生自`work`的对象写入输出流，它将使用其`print`函数进行打印。

### 提示

`const`关键字（如果存在）必须始终位于`override`之前。尽管像`virtual`这样的说明符可以与函数的返回类型自由混合（即使结果很奇怪，例如`int virtual long function()`），但`const`限定符和`override`说明符必须遵循严格的顺序。

## 虚函数

在 C++中，多态函数被称为虚函数，这得益于`virtual`关键字。一旦一个函数被定义为虚函数，它在每个派生类中仍然是虚函数。在派生类中，虚函数必须具有相同的名称、相同的返回类型以及相同数量和类型的参数（但参数名称可以不同）。

派生类不需要实现虚函数。如果它没有实现，它会像非虚函数一样继承基类的函数。当派生类实现了一个虚函数时，这被称为覆盖（override）该函数，因为派生类的行为覆盖了本应从基类继承的行为。

在派生类中，`override`说明符是可选的，但有助于防止错误。如果你在派生类中不小心打错了函数名或参数，编译器可能会认为你在定义一个全新的函数。通过添加`override`，你告诉编译器你打算覆盖基类中声明的虚函数。如果编译器在基类中找不到匹配的函数，它会发出错误消息。

向库类中添加一个`movie`类。`movie`类表示录制在磁带或光盘上的电影或影片。与`book`和`periodical`一样，`movie`类派生自`work`。为简单起见，定义`movie`除了从`work`继承的成员外，还有一个整数运行时间（以分钟为单位）。暂时不要覆盖`print`。将你的类与清单 38-4 进行比较。

### 清单 38-4：添加类`movie`

```
class movie : public work
{
public:
    movie() : work{}, runtime_{0} {}
    movie(movie const&) = default;
    movie(std::string const& id, std::string const& title, int runtime)
        : work{id, title}, runtime_{runtime}
    {}
    int runtime() const { return runtime_; }
private:
    int runtime_; ///< 运行时长（分钟）
};
```

现在修改清单 38-2 中的测试程序，以创建并打印一个`movie`对象。如果你愿意，可以利用新的输出运算符，而不是调用`showoff`。将你的程序与清单 38-5 进行比较。

### 清单 38-5：使用新的`movie`类

```
#include <iostream>
#include <string>
// 清单 38-1 的全部内容应在此处
// 清单 38-3 的全部内容应在此处
// 清单 38-4 的全部内容应在此处
... 为简洁起见省略 ...
int main()
{
    book sc{"1", "The Sun Also Crashes", "Ernest Lemmingway", 2000};
    book ecpp{"2", "Exploring C++", "Ray Lischner", 2006};
    periodical pop{"3", "Popular C++", 13, 42, "January 1, 2000"};
    periodical today{"4", "C++ Today", 1, 1, "January 13, 1984"};
    movie tr{"5", "Lord of the Token Rings", 314};
    std::cout << sc << '\n';
    std::cout << ecpp << '\n';
    std::cout << pop << '\n';
    std::cout << today << '\n';
    std::cout << tr << '\n';
}
```

你期望输出的最后一行是什么？

*   _____________________________________________________________

尝试运行。你得到了什么？

*   _____________________________________________________________

因为`movie`没有覆盖`print`，它继承了基类`work`的实现。`work`类中`print`的定义什么都不做，所以打印`tr`对象时什么也不会输出。

通过向`movie`类添加`print`来解决这个问题。现在你的`movie`类应该看起来像清单 38-6。

### 清单 38-6：向`movie`类添加`print`成员函数

```
class movie : public work
{
public:
    movie() : work{}, runtime_{0} {}
    movie(movie const&) = default;
    movie(std::string const& id, std::string const& title, int runtime)
        : work{id, title}, runtime_{runtime}
    {}
    int runtime() const { return runtime_; }
    void print(std::ostream& out)
        const override
    {
        out << title() << " (" << runtime() << " min)";
    }
private:
    int runtime_; ///< 运行时长（分钟）
};
```

在派生类中，`override` 关键字是可选的，但强烈建议使用。有些程序员也会在派生类中使用 `virtual` 关键字。在 C++ 03 中，这可以提醒阅读代码的人，该派生类函数重写了一个虚函数。`override` 说明符是在 C++ 11 中新增的，它额外具备告知编译器同样信息的功能，因此编译器可以检查你的代码，并在你犯错时发出警告。我强烈建议你在所有该使用的地方都使用 `override`。

### 语言的演进

你可能会觉得奇怪，为什么 `virtual` 关键字出现在函数头的开头，而 `override` 却出现在末尾。你正在见证语言演进过程中常常需要做出的妥协。

`override` 说明符是 C++ 11 的新特性。添加 `override` 说明符的一种方式本应是将其添加到函数说明符列表中，就像 `virtual` 一样。但是，为语言添加一个新关键字充满了困难。每个将 `override` 用作变量或其他用户定义名称的现有程序都会出错。全世界的程序员都必须检查并可能修改他们的软件，以避免使用这个新关键字。

因此，C++ 标准委员会设计了一种方法，在不将 `override` 设为保留关键字的情况下添加它。函数声明的语法将 `const` 限定符放在一个特殊位置。其他标识符不允许出现在那里，因此以类似于 `const` 的方式将 `override` 添加到成员函数的语法中很容易，并且没有破坏现有代码的风险。

其他新的语言特性以新的方式使用现有关键字，例如用于构造函数的 `=default` 和 `=delete`。但也添加了一些新关键字，它们带来了破坏现有代码的风险。因此，委员会试图选择那些不太可能与现有用户自定义名称冲突的名称。你将在本书后面看到其中一些新关键字的示例。

## 纯虚函数

`work` 类定义了 `print` 函数，但该函数没有任何实际作用。为了使其有用，每个派生类都必须重写 `print`。像 `work` 这样的基类的作者，可以通过省略函数体并替换为标记 `= 0` 来确保每个派生类正确地重写虚函数。这些标记将该函数标记为纯虚函数，这意味着该函数没有可供继承的实现，并且派生类必须重写该函数。

修改 `work` 类，使 `print` 成为一个纯虚函数。然后删除 `book` 类的 `print` 函数，看看会发生什么。会发生什么？

*   _____________________________________________________________

*   _____________________________________________________________

编译器会强制执行纯虚函数的规则。至少有一个纯虚函数的类被称为抽象类。你不能定义抽象类型的对象。修复程序。新的 `work` 类应该类似于清单 38-7。

清单 38-7. 将 `work` 定义为抽象类

```
class work
{
public:
  work() = default;
  work(work const&) = default;
  work(std::string const& id, std::string const& title) : id_(id), title_(title) {}
  virtual ∼work() {}
  std::string const& id()    const { return id_; }
  std::string const& title() const { return title_; }
  virtual void print(std::ostream & out) const = 0;
private:
  std::string id_;
  std::string title_;
};
```

## 虚析构函数

虽然你现在编写的大多数类都不需要析构函数，但我想提一个重要的实现规则。任何拥有虚函数的类都必须将其析构函数也声明为虚函数。这条规则是一个编程指南，而不是语义要求，因此当你违反它时，编译器不会通过发出消息来帮助你（尽管某些编译器可能会发出警告）。相反，你必须通过自律来强制执行此规则。

当你开始编写需要析构函数的类时，我会重复这条规则。如果你自己进行任何实验，请务必注意此规则，否则你的程序可能会出现难以察觉的问题——甚至是不那么难以察觉的崩溃。

下一次探索将继续讨论类及其在 C++ 类型系统中的关系。