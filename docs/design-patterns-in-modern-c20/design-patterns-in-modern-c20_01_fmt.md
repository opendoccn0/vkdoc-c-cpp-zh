# 1. 引言
设计模式这个话题听起来枯燥、学术乏味，而且老实说，在几乎所有能想到的编程语言中——甚至包括像 `JavaScript` 这样并非真正面向对象的编程语言——都已经被讨论得烂透了。那么，为什么还要再写一本关于它的书呢？我知道，如果你正在读这段话，你可能时间有限，需要决定这本书是否值得投入。
这本书存在的主要原因是，`C++` 再次“伟大起来”。在经历了长期的停滞之后，它现在正在发展和成长。尽管它必须应对与 `C` 语言向后兼容的问题，但好事正在发生——它们可能不会总是以我们期望的速度发生，但这是 `C++` 语言标准演进方式的一个副产品。
现在，谈到设计模式——我们不应忘记，最初的 *设计模式* 一书^(¹) 出版时，示例使用的是 `C++` 和 `Smalltalk`。自那以后，许多编程语言已将设计模式直接融入语言本身：例如，`C#` 通过其内置的事件支持（以及相应的 `event` 关键字）直接融入了观察者模式。`C++` 并没有这样做，至少在语法层面没有。尽管如此，像 `std::function` 这样的类型的引入，确实让许多编程场景变得简单多了。
设计模式也是一项有趣的探索，研究一个特定问题如何以多种不同方式解决，这些方式具有不同的技术复杂度和不同的权衡取舍。有些模式或多或少是必不可少且不可避免的，而其他模式则更像是一种科学上的好奇心（但尽管如此，本书仍会讨论它们，因为我追求完备性）。
读者应该意识到，针对某些问题（例如观察者模式）的全面解决方案通常会导致过度工程化，即创建出比大多数典型场景所需复杂得多的结构。虽然过度工程化很有趣（嘿，你既能解决问题，又能给同事留下深刻印象），但在现实世界中，考虑到时间和预算限制，这通常并不可行。

## 本书面向的读者
本书旨在成为经典 `GoF` 书的现代更新版，专门针对 `C++` 编程语言。我的意思是，你们中有多少人还在写 `Smalltalk`？我猜不会很多。^(²)
本书的目标是研究如何将现代 `C++`（当前可用的最新版本 `C++`）应用于经典设计模式的实现。同时，它也试图充实任何可能对 `C++` 开发者有用的新模式和方法。
最后，在某些地方，本书简直就是现代 `C++` 的技术演示，展示了其一些最新特性（例如概念）如何使难题变得更容易解决。

## 关于代码示例
本书中的示例都适合投入生产，但为了便于阅读，做了一些简化：
*   很多时候，你会发现我使用 `struct` 而不是 `class`，以避免在太多地方编写 `public` 关键字。
*   我会避免使用 `std::` 前缀，因为它会影响可读性，尤其是在代码密度高的地方。如果我使用了 `string`，你可以肯定我指的是 `std::string`。
*   我会避免添加虚析构函数，而在实际应用中，在某些地方添加它们可能是有意义的。
*   在某些情况下，我通过值创建和传递参数，以避免 `shared_ptr`/`make_shared` 等的泛滥。智能指针增加了另一层复杂性，它们与本书介绍的设计模式的集成通常留给读者作为练习。
*   我有时会省略那些对于使类型功能完备所必需的其他代码元素（例如移动构造函数），因为它们占用太多篇幅。使类型功能完备本身通常是一个独立的挑战，与当前讨论的主题有些无关。
*   在很多情况下，我会省略 `const`，而在正常情况下，使用它实际上是有意义的。常量正确性常常导致 `API` 接口的分裂和加倍，这在书籍格式中效果不佳。
你应该知道，大多数示例都利用了现代 `C++`（`C++ 14`、`17`、`20` 及更高版本），并且通常使用编写时开发者可用的最新 `C++` 语言特性。例如，当 `C++14` 允许我们自动推断返回类型时，你不会看到很多以 `-> decltype(...)` 结尾的函数签名。没有一个示例针对特定的编译器，但如果某些内容在你选择的编译器上无法工作，^(³) 你需要寻找变通方法。
在某些时候，我会参考其他编程语言，如 `C#` 或 `Kotlin`。注意到其他语言的设计者如何实现特定功能通常很有趣。`C++` 对从其他语言借用通用思想并不陌生：例如，`auto` 以及变量声明和返回类型上的类型推断的引入，在许多其他语言中都有体现。

## 关于开发者工具
本书中的代码示例旨在兼容现代 `C++` 编译器，例如 `Clang`、`GCC` 和 `MSVC`。我通常假设你使用的是可用的最新编译器版本，因此会使用我能用到的最新、最强大的语言特性。在某些情况下，高级语言示例可能需要降级以适配较早的编译器；而在另一些情况下，则可能无法正常工作。当然，如果我使用了任何实验性语言特性，在编译器达到必要的 `C++` 语言支持水平之前，它们可能无法在所有编译器中正常工作。
就开发者工具而言，本书并未专门聚焦于此，因此，只要你拥有最新的编译器，就应该能够顺利运行这些示例：大多数示例都是独立的单个 `.cpp` 文件，但一些涉及复杂依赖或静态初始化的示例则分布在多个文件中。无论如何，我想借此机会提醒你，像 `CLion` 或 `ReSharper C++` 这样高质量的开发者工具能极大地改善开发体验。只需投入少量资金，你就能获得大量额外功能，这些功能直接转化为编码速度的提升和所生成代码质量的提高。

## 第二版前言
世界正在变化。其中一些变化，比如我们目前正在经历的全球疫情，有点令人担忧。另一方面，一些变化是好的：`C++20` 标准终于获得批准，并且模块和概念等 `C++20` 语言特性正在流行的 `C++` 编译器中崭露头角。
当然，在任何给定的编译器中，我们距离完整的实现还有很长的路要走。例如，即使我们能够在自己的代码中使用模块，我们仍然需要等待标准库、`Boost` 和其他流行库的模块化实现。但我们目前所拥有的已经改变了设计模式的实现方式。例如，如果过去我们想确保模板参数实现了某个接口，我们会使用 `static_assert`。但现在，借助 `C++20`，我们可以利用概念，这些概念是可重用的（避免了复制粘贴）并且是自描述的。
随着 `C++` 的不断演进，我们都能感觉自己仿佛踏上了一场永无止境、且越来越好的旅程。唯一的挑战是学习如何利用所有这些新功能，我希望本书能成为应对这一挑战的有用工具。祝阅读愉快！

## 重要概念
在开始之前，我想简要提一下本书中将会引用到的 `C++` 世界中的一些关键概念。这些概念都不是特别高深，大多数有经验的 `C++` 开发者都会熟悉它们。

### 奇异递归模板模式
我不知道它是否有资格被列为一种独立的*设计*模式，但奇异递归模板模式（`CRTP`）在 `C++` 世界中无疑是一种模式。其思想很简单：继承者将*自身*作为模板参数传递给其基类。
```
struct Foo : SomeBase
{
...
}
```
为什么会有人这么做呢？嗯，一个原因是为了能够在基类实现中访问类型化的 `this` 指针。
例如，假设 `SomeBase` 的每个继承者都实现了迭代所需的 `begin()/end()` 对。你如何在 `SomeBase` 的成员函数中（而不是在继承者类中）迭代该对象呢？直觉告诉我们不能，因为 `SomeBase` 本身并没有提供 `begin()/end()` 接口。但是，如果你使用 `CRTP`，派生类可以将关于*自身*的信息传递给基类：
```
struct MyClass : SomeBase
{
    class iterator {
        // 在此处定义你的迭代器
    }
    iterator begin() const { ... }
    iterator end() const { ... }
}
```
这意味着，在基类内部，你可以将 `this` 转换为派生类类型：
```
template <typename Derived>
struct SomeBase
{
    void foo()
    {
        for (auto& item : *static_cast<Derived*>(this))
        {
            ...
        }
    }
}
```
当在 `MyClass` 的实例上调用 `foo()` 时，`this` 指针会从 `SomeBase*` 转换为 `MyClass*`。然后我们解引用该指针，并使用基于范围的 `for` 循环对其进行迭代，该循环在幕后调用了 `MyClass::begin()` 和 `MyClass::end()`。
关于这种方法的具体示例，请参阅第 8 章“组合模式”。

### 混入继承
在 `C++` 中，可以定义一个类继承自其自身的模板参数，即：
```
template <typename T> struct Mixin : T
{
    ...
}
```
这种方法被称为*混入继承*，它允许类型的层次化组合。例如，你可以创建一个 `Foo<Bar<Baz>> x;` 的实例，它实现了所有三个类的特性，而无需实际构造一个全新的 `FooBarBaz` 类型。
混入继承与概念一起使用时特别有用，因为它允许我们对混入继承自的类型施加约束，并让我们能够确定性地使用基类特性，而无需依赖编译时错误来告诉我们做错了什么。
关于这种方法的具体示例，请参阅第 9 章“装饰器模式”。

### 传统的静态多态
想象一下，你想要构建一个警报系统，通过不同的方式（电子邮件、短信、`Telegram` 等）通知某人某个事件。在 `CRTP` 范式下，你可以实现一个类似于下面的基础 `Notifier` 类：
```
template <typename TImpl>
class Notifier {
public:
    void AlertSMS(string_view msg)
    {
        impl().SendAlertSMS(msg);
    }
    void AlertEmail(string_view msg)
    {
        impl().SendAlertEmail(msg);
    }
private:
    TImpl& impl() { return static_cast<TImpl&>(*this); }
    friend TImpl;
};
```
由于 `TImpl` 是一个模板参数，我们可以毫无顾忌地调用它的方法，因为我们知道，即使我们没有明确指定 `TImpl` 必须继承自 `Notifier`（我们很快就会这样做），编译器也会检查 `AlertSMS()` 和 `AlertEmail()` 方法是否确实存在。
这允许我们定义一个通过所有渠道发送警报的方法：
```
template <typename TImpl>
void AlertAllChannels(Notifier<TImpl>& notifier, string_view msg)
{
    notifier.AlertEmail(msg);
    notifier.AlertSMS(msg);
}
```
现在剩下的就是构建 `Notifier` 的实现。例如，你可以构建一个用于测试的空操作（参见空对象模式）通知器：
```
struct TestNotifier: public Notifier<TestNotifier>
{
    void SendAlertSMS(string_view msg){}
    void SendAlertEmail(string_view msg){}
};
```
你可以用它来什么都不做！
```
TestNotifier tn;
AlertAllChannels(tn, "testing!"); // 只是测试！
```
虽然这是一种可行的方法，但它存在缺陷，即：
*   我们最终得到了两个并行的 `API`，即 `AlertSMS()`/`SendAlertSMS()`。我们不能将这些方法命名为相同的名称，因为那样一个会隐藏另一个（并且你的 `IDE` 会报错）。
*   整个 `impl()` 的东西很奇怪，感觉没有必要。你会期望警报方法在基类中是虚函数，并在实现类中被重写。
*   没有明确强制要求 `TImpl` 具有任何特定的接口；我们尝试调用一些东西在运行时检查它们，但实现者并不知道我们调用了什么以及在何处调用。概念可以帮助解决这个问题。

### 使用概念实现静态多态
这里的解决方案是引入一个概念，要求存在相关的成员函数：
```
template <typename TImpl>
concept IsANotifier = requires(TImpl impl) {
    impl.AlertSMS(string_view{});
    impl.AlertEmail(string_view{});
};
```
现在，我们不再需要基类 `Notifier`：我们可以直接构造 `AlertAllChannels` 方法，它期望某个类型拥有所有 `AlertXxx()` 方法：
```
template <typename TImpl>
    requires IsANotifier<TImpl>
void AlertAllChannels(TImpl& impl, string_view msg)
{
    impl.AlertSMS(msg);
    impl.AlertEmail(msg);
}
```
在这个函数中，模板参数 `TImpl` 需要支持 `IsANotifier` 概念。我们可以创建一个符合此要求的类：
```
struct TestNotifier
{
    void AlertSMS(string_view msg) {}
    void AlertEmail(string_view msg) {}
};
```
并且像以前一样继续使用它。如你所见，我们完全避免了基类的概念。

### 属性
属性是一个值得提及的话题，尽管它们并非 `C++` 标准的一部分。尽管属性已经在其他编程语言中一次又一次地证明了自身价值，但许多 `C++` 编程纯粹主义者仍然认为它们不应该成为 `C++` 的一部分，并且最好以库解决方案的形式实现——老实说，这种方式效果并不特别好。
一个*属性*无非就是一个（通常是私有的）字段以及一个 `getter` 和 `setter` 的组合。在标准 `C++` 中，属性看起来如下：
```
class Person
{
    int age;
public:
    int get_age() const { return age; }
    void set_age(int value) { age = value; }
};
```
许多语言（例如 `C#`、`Kotlin`）通过将属性直接内建到编程语言中来将其概念内部化。虽然 `C++` 没有这样做（并且在可预见的未来也不太可能这样做），但有一个非标准的声明说明符叫做 `property`，你可以在大多数编译器（`MSVC`、`Clang`、`Intel`）中使用它：
```
class Person
{
    int age_;
public:
    int get_age() const { return age_; }
    void set_age(int value) { age_ = value; }
    __declspec(property(get=get_age, put=set_age)) int age;
};
```
这里发生的是，在 `__declspec(property(...))` 字段声明中，你使用关键字 `get` 和 `put` 指定了 `getter` 和 `setter`。这随后成为一个虚拟字段——它不会导致任何内存分配，但尝试访问此字段或向其写入的操作会被编译器分别替换为对 `getter` 和 `setter` 的调用。
它可以像下面这样使用：
```
Person p;
p.age = 20; // 调用 p.set_age(20)
```
那些不喜欢 `C++` 语言扩展的人通常将属性暴露为 `getter` 和 `setter` 方法的组合，通常通过将字段保持为私有，并暴露一对名称相同（重载）且与它们所暴露的字段同名的函数：
```
class Person
{
    int _age;
public:
    int age() const { return _age; }
    void age(int value) { _age = value; }
}
```
为什么这个讨论很重要？就其本身而言，`getter` 和 `setter` 可能看起来毫无用处：如果你有一个希望别人修改的字段，将其公开为 `public` 就完事了！然而，如果你想执行额外的操作——例如，通知订阅者某个字段已更改——那么 `setter` 正是应该放置某些代码的地方。这就是我们在讨论观察者设计模式时会遇到的情况。

## SOLID 设计原则
`SOLID` 是一个缩写词，代表以下设计原则（及其缩写）：
*   单一职责原则 (`SRP`)
*   开闭原则 (`OCP`)
*   里氏替换原则 (`LSP`)
*   接口隔离原则 (`ISP`)
*   依赖倒置原则 (`DIP`)
这些原则由 `Robert C. Martin` 在 21 世纪初提出——事实上，它们只是从 `Robert` 的书籍和博客中阐述的数十条原则中挑选出来的五条。^(⁴) 这五个特定主题普遍渗透在关于模式和软件设计的讨论中，因此在我们深入探讨设计模式之前（我知道你们都迫不及待想看到它们），我们将简要回顾一下 `SOLID` 原则的内容。

## 单一职责原则

假设你决定记录一本关于你最私密想法的日记。这本日记有一个标题和若干条目。你可以像下面这样建模：

```
struct Journal
{
string title;
vector entries;
explicit Journal(const string& title) : title{title} {}
};
```

现在，你可以添加一个向日记中添加条目的功能，并在条目前面加上它在日记中的序号。这很容易：

```
void Journal::add(const string& entry)
{
static int count = 1;
entries.push_back(boost::lexical_cast(count++)
+ ": " + entry);
}
```

然后日记可以这样使用：

```
Journal j{"Dear Diary"};
j.add("I cried today");
j.add("I ate a bug");
```

将这个函数作为 `Journal` 类的一部分是有意义的，因为添加日记条目正是日记需要做的事情。保存条目是日记的职责，因此任何与此相关的事情都是合理的。

现在假设你决定通过将日记保存到文件来实现持久化。你将以下代码添加到 `Journal` 类中：

```
void Journal::save(const string& filename)
{
ofstream ofs(filename);
for (auto& s : entries)
ofs << s << endl;
}
```

这种方法是有问题的。日记的职责是*保存*日记条目，而不是将它们写入磁盘。如果你将磁盘写入功能添加到 `Journal` 和类似的类中，那么对持久化方法的任何更改（例如，你决定写入云端而不是磁盘）都需要在每个受影响的类中进行大量微小的更改。

我想在此暂停并指出一点：一种导致我们不得不在大量类中进行大量微小更改的情况，无论这些类是否相关（例如在层次结构中），通常是一种*代码坏味*——表明某些地方不太对劲。现在，这确实取决于具体情况：如果我们正在重命名一个在数百个地方使用的符号，我认为这通常是可以的，因为 ReSharper、CLion 或我们使用的任何 IDE 实际上都可以让我们执行重构并使更改传播到所有地方。但是，当我们需要完全重写一个接口时……嗯，这可能是一个非常痛苦的过程！

因此，我们声明持久化是一个独立的关注点，最好在一个单独的类中表达，例如：

```
struct PersistenceManager
{
static void save(const Journal& j, const string& filename)
{
ofstream ofs(filename);
for (auto& s : j.entries)
ofs << s << endl;
}
};
```

而这正是我们所说的*单一职责*：每个类只有一个职责，因此只有一个需要改变的理由。`Journal` 只有在需要处理与条目存储相关的更多事情时才需要更改——例如，我们可能希望每个条目前面加上时间戳，那么我们会更改 `add()` 函数来实现这一点。另一方面，如果我们想更改持久化机制，那么这将在 `PersistenceManager` 中更改。

一个违反 SRP 的反模式^(⁵)的极端例子被称为*上帝对象*。上帝对象是一个巨大的类，它试图处理尽可能多的关注点，成为一个难以处理的庞然大物。

幸运的是，上帝对象很容易被识别，并且由于源代码控制系统（只需计算成员函数的数量），可以快速找到负责的开发者并给予适当的惩罚。

## 开闭原则

假设数据库中有一系列（纯属虚构的）产品。每个产品都有颜色和尺寸，定义如下：

```
enum class Color { Red, Green, Blue };
enum class Size { Small, Medium, Large };
struct Product
{
string name;
Color color;
Size size;
};
```

现在，我们希望为给定的产品集合提供某些筛选功能。我们制作了一个类似如下的筛选器：

```
struct ProductFilter
{
typedef vector Items;
};
```

现在，为了支持按颜色筛选产品，我们定义了一个成员函数来实现这一功能：

```
ProductFilter::Items ProductFilter::by_color(
Items items, Color color)
{
Items result;
for (auto& i : items)
if (i->color == color)
result.push_back(i);
return result;
}
```

我们当前按颜色筛选产品的方法没有问题。代码投入生产，但过了一段时间，老板过来要求我们也实现按尺寸筛选。于是，我们跳回 `ProductFilter.cpp`，添加以下代码，然后重新编译：

```
ProductFilter::Items ProductFilter::by_size(
Items items, Size size)
{
Items result;
for (auto& i : items)
if (i->size == size)
result.push_back(i);
return result;
}
```

这感觉像是彻底的重复，不是吗？为什么我们不直接编写一个接受谓词（一个返回 `bool` 的 `std::function`）的通用方法呢？嗯，一个原因可能是不同形式的筛选可以用不同的方式完成：例如，某些记录类型可能已被索引，需要以特定方式搜索；某些数据类型可能适合在 GPU 上搜索，而其他类型则不适合。

我们的代码投入生产，但老板再次回来告诉我们，现在需要同时按颜色*和*尺寸进行搜索。那么，除了再添加一个函数，我们还能做什么呢？

```
ProductFilter::Items ProductFilter::by_color_and_size(
Items items, Size size, Color color)
{
Items result;
for (auto& i : items)
if (i->size == size && i->color == color)
result.push_back(i);
return result;
}
```

从这个场景中，我们希望贯彻*开闭原则*，该原则指出一个类型应对扩展开放，但对修改关闭。换句话说，我们希望筛选是可扩展的（也许在不同的编译单元中），而无需修改它（并重新编译那些已经正常工作且可能已交付给客户端的代码）。

我们如何实现这一点？首先，我们从概念上（单一职责原则！）将筛选过程分为两部分：一个筛选器（一个接收所有项目并只返回部分项目的流程）和一个规约（应用于数据元素的谓词定义）。

我们可以为规约接口做一个非常简单的定义：

```
template  struct Specification
{
virtual bool is_satisfied(T* item) = 0;
};
```

在上述代码中，类型 `T` 可以是任何我们选择的类型：它当然可以是 `Product`，但也可以是其他东西。这使得整个方法具有可重用性。

接下来，我们需要一种基于 `Specification<T>` 进行筛选的方法。你猜对了，这是通过定义一个 `Filter<T>` 来实现的：

```
template  struct Filter
{
virtual vector filter(
vector items,
Specification& spec) const = 0;
};
```

同样，我们只是在指定一个名为 `filter` 的函数的签名，该函数接收所有项目和一个规约，并返回所有符合规约的项目。这里假设项目存储为 `vector<T*>`，但实际上，你可以向 `filter()` 传递一对迭代器，或者一些专门为遍历集合而设计的自定义接口。遗憾的是，C++ 语言未能标准化枚举或集合的概念，而其他编程语言（例如 .NET 的 `IEnumerable`）中则存在此概念。

基于上述内容，改进后的筛选器的实现很简单：

```
struct BetterFilter : Filter
{
vector filter(
vector items,
Specification& spec) override
{
vector result;
for (auto& p : items)
if (spec.is_satisfied(p))
result.push_back(p);
return result;
}
};
```

你可以将传入的 `Specification<T>` 视为一个强类型版本的 `std::function`，它仅被限制为一定数量的可能筛选规约。

现在，这是简单部分。要制作一个颜色筛选器，你需要创建一个 `ColorSpecification`：

```
struct ColorSpecification : Specification
{
Color color;
explicit ColorSpecification(const Color color) : color{color} {}
bool is_satisfied(Product* item) override {
return item->color == color;
}
};
```

有了这个规约，并给定一个产品列表，我们现在可以按如下方式筛选它们：

```
Product apple{ "Apple", Color::Green, Size::Small };
Product tree{ "Tree", Color::Green, Size::Large };
Product house{ "House", Color::Blue, Size::Large };
vector all{ &apple, &tree, &house };
BetterFilter bf;
ColorSpecification green(Color::Green);
auto green_things = bf.filter(all, green);
for (auto& x : green_things)
cout name << " is green";
```

这段代码会找到“Apple”和“Tree”，因为它们都是绿色的。现在，我们唯一尚未实现的是按尺寸*和*颜色搜索（或者，实际上，解释如何按尺寸*或*颜色搜索，或混合不同标准）。答案是，你只需创建一个规约*组合器*。例如，对于逻辑与，你可以按如下方式实现：^(⁶)

```
template  struct AndSpecification : Specification
{
Specification& first;
Specification& second;
AndSpecification(Specification& first,
Specification& second)
: first{first}, second{second} {}
bool is_satisfied(T* item) override
{
return first.is_satisfied(item) && second.is_satisfied(item);
}
};
```

现在，你可以基于更简单的 `Specifications` 自由创建复合条件。重用我们之前创建的 `green` 规约，查找既绿色又大的东西现在变得非常简单：

```
SizeSpecification large(Size::Large);
ColorSpecification green(Color::Green);
AndSpecification green_and_large{ large, green };
auto big_green_things = bf.filter(all, green_and_big);
for (auto& x : big_green_things)
cout name << " is large and green";
// Tree is large and green
```

我们创建了很多代码和相当多的数据结构——请参考图 1-1 进行直观了解！

![../images/465539_2_En_1_Chapter/465539_2_En_1_Fig1_HTML.jpg](img/465539_2_En_1_Fig1_HTML.jpg)

图 1-1

规约模式类图

当然，还可以进行许多修饰。例如，借助 C++ 的强大功能，你可以简单地为两个 `Specification<T>` 对象引入一个 `operator &&`，从而使按两个（或更多！）标准进行筛选的过程变得极其简单：

```
template  struct Specification
{
virtual bool is_satisfied(T* item) = 0;
AndSpecification operator &&(Specification& other)
{
return AndSpecification(*this, other);
}
};
```

当然，事后添加运算符违反了开闭原则，因此作为替代方案，你——或者使用 `Specification` 的客户端——可以在稍后的全局作用域中添加一个运算符：

```
template  AndSpecification operator&&
(const Specification& first,
const Specification& second)
{
return { first, second };
}
```

这可以使我们的示例稍微简化一些：

```
SizeSpecification large(Size::Large);
ColorSpecification green(Color::Green);
auto big_green_things = bf.filter(all, green && large);
for (auto& x : big_green_things)
cout name << " is large and green" << endl;
```

遗憾的是，你仍然无法编写类似下面的一行代码：

```
auto green_and_big =
ColorSpecification(Color::Green)
&& SizeSpecification(Size::Large);
```

因为这些临时对象会消亡，而构造函数不会延长它们的生命周期。有一些方法可以使其工作，但这超出了我们当前讨论的范围。

那么，让我们回顾一下什么是开闭原则，以及这个示例是如何贯彻它的。基本上，开闭原则指出，你不应该需要回到你已经编写并测试过的代码中去修改它。而这正是我们在这里遵循的准则！我们创建了 `Specification<T>` 和 `Filter<T>`，从那时起，我们所要做的就是实现这两个接口中的任何一个（而不修改接口本身）来实现新的筛选机制。这就是“对扩展开放，对修改关闭”的含义。

### 里氏替换原则

里氏替换原则以芭芭拉·利斯科夫命名，它指出：如果一个接口接受类型为 `Parent` 的对象，那么它也应该同样能接受类型为 `Child` 的对象，而不会导致任何问题。让我们来看一个违反 LSP 的例子。

这是一个矩形类；它包含宽度和高度，以及一系列用于计算面积的 getter 和 setter 方法：

```cpp
class Rectangle
{
protected:
    int width, height;
public:
    Rectangle(const int width, const int height)
        : width{width}, height{height} { }
    int get_width() const { return width; }
    virtual void set_width(const int width) { this->width = width; }
    int get_height() const { return height; }
    virtual void set_height(const int height) { this->height = height; }
    int area() const { return width * height; }
};
```

现在，假设我们创建了一种特殊的 `Rectangle`，叫做 `Square`。这个对象重写了 setter 方法，以便同时设置宽度和高度：

```cpp
class Square : public Rectangle
{
public:
    Square(int size): Rectangle(size,size) {}
    void set_width(const int width) override {
        this->width = height = width;
    }
    void set_height(const int height) override {
        this->height = width = height;
    }
};
```

这种方法很糟糕。你现在可能还看不出来，因为它看起来确实人畜无害：setter 只是同时设置了两个维度，能出什么问题呢？好吧，我们可以轻松地构造一个接受 `Rectangle` 的函数，当传入一个正方形时，它就会出问题：

```cpp
void process(Rectangle& r)
{
    int w = r.get_width();
    r.set_height(10);
    cout << "expected area = " << (w * 10)
         << ", got " << r.area() << endl;
}
```

这个函数将公式 `面积 = 宽度 × 高度` 视为一个不变式。它获取宽度，设置高度，并理所当然地期望乘积等于计算出的面积。但是，用 `Square` 调用这个函数会导致不匹配：

```cpp
Square s{5};
process(s); // expected area = 50, got 25
```

从这个例子（我承认有点刻意）中得出的结论是：`process()` 完全无法接受派生类型 `Square` 来替代基类型 `Rectangle`，从而违反了 LSP。如果你给它传入一个 `Rectangle`，一切正常，所以问题可能需要一段时间才会在你的测试（或生产环境——希望不会！）中暴露出来。

解决方案是什么？嗯，有很多。就我个人而言，我认为 `Square` 这个类型根本不应该存在：相反，我们可以创建一个工厂（参见第 3 章，“工厂模式”），用于创建矩形和正方形：

```cpp
struct RectangleFactory
{
    static Rectangle create_rectangle(int w, int h);
    static Rectangle create_square(int size);
};
```

你可能还想要一种方法来检测一个 `Rectangle` 实际上是否是一个正方形：

```cpp
bool Rectangle::is_square() const
{
    return width == height;
}
```

在这种情况下，最极端的做法是在 `Square` 的 `set_width()`/`set_height()` 中抛出一个异常，声明这些操作不受支持，你应该改用 `set_size()`。然而，这违反了最少惊讶原则，因为你期望调用 `set_width()` 会做出有意义的改变……我说的对吧？

### 接口隔离原则

好的，这是另一个虽然刻意但适合说明问题的例子。假设你决定定义一个多功能打印机：一种可以打印、扫描和传真文档的设备。于是你这样定义它：

```cpp
struct MyFavouritePrinter /* : IMachine */
{
    void print(vector<Document> docs) override;
    void fax(vector<Document> docs) override;
    void scan(vector<Document> docs) override;
};
```

这没问题。现在，假设你决定定义一个接口，所有计划制造多功能打印机的人都必须实现它。那么，你可以在你最喜欢的 IDE 中使用“提取接口”功能，你会得到类似下面的内容：

```cpp
struct IMachine
{
    virtual void print(vector<Document> docs) = 0;
    virtual void fax(vector<Document> docs) = 0;
    virtual void scan(vector<Document> docs) = 0;
};
```

这是一个问题。之所以是问题，是因为这个接口的某些实现者可能只需要打印功能，而不需要扫描或传真功能。然而，你却强迫他们实现这些额外的功能：当然，他们可以让这些功能都变成空操作，但何必自找麻烦呢？

因此，接口隔离原则建议你将接口拆分，以便实现者可以根据自己的需求进行选择和实现。由于打印和扫描是不同的操作（例如，扫描仪不能打印），我们为它们定义独立的接口：

```cpp
struct IPrinter
{
    virtual void print(vector<Document> docs) = 0;
};
struct IScanner
{
    virtual void scan(vector<Document> docs) = 0;
};
```

然后，打印机或扫描仪就可以只实现所需的功能：

```cpp
struct Printer : IPrinter
{
    void print(vector<Document> docs) override;
};
struct Scanner : IScanner
{
    void scan(vector<Document> docs) override;
};
```

现在，如果我们确实需要一个 `IMachine` 接口，我们可以将其定义为上述接口的组合：

```cpp
struct IMachine: IPrinter, IScanner /* IFax 等等 */
{
};
```

当你需要在具体的多功能设备中实现这个接口时，这就是要使用的接口。例如，你可以使用简单的委托来确保 `Machine` 重用特定 `IPrinter` 和 `IScanner` 提供的功能：

```cpp
struct Machine : IMachine
{
    IPrinter& printer;
    IScanner& scanner;
    Machine(IPrinter& printer, IScanner& scanner)
        : printer{printer},
          scanner{scanner}
    {
    }
    void print(vector<Document> docs) override {
        printer.print(docs);
    }
    void scan(vector<Document> docs) override
    {
        scanner.scan(docs);
    }
};
```

类似地，如果你引入了一个额外的接口（例如 `IFax`），你可以将其作为装饰器的一部分合并进来。整个类集如图 1-2 所示。

![图 1-2](img/465539_2_En_1_Fig2_HTML.jpg)

图 1-2 接口隔离原则类图

所以，简单总结一下，这里的想法是将复杂接口的各个部分分离成独立的接口，以避免强迫实现者实现他们并不真正需要的功能。每当你为某个复杂的应用程序编写插件，却得到一个包含 20 个令人困惑的函数需要实现，并且其中充斥着各种空操作和 `return nullptr` 的接口时，API 的作者很可能违反了 ISP。

### 依赖倒置原则

依赖倒置原则的原始定义如下：^(⁷)

1.  *高层模块不应依赖低层模块。两者都应依赖抽象。*

这句话的本质含义是，如果你关注日志记录，你的报表组件不应依赖具体的 `ConsoleLogger`，而应依赖 `ILogger` 接口。在这种情况下，我们将报表组件视为高层模块（更接近业务领域），而日志记录作为基础关注点（类似于文件 I/O 或线程，但又不完全相同），则被视为低层模块。

1.  *抽象不应依赖细节。细节应依赖抽象。*

这再次强调了依赖接口或基类优于依赖具体类型。希望这句话的正确性显而易见，因为这种方法支持更好的可配置性和可测试性，尤其是当你使用一个优秀的框架来处理这些依赖关系时。

那么，现在的主要问题是：我们如何满足所有这些要求？这确实需要更多的工作，因为现在你需要明确声明，例如，`Reporting` 组件依赖 `ILogger` 接口。表达方式可能如下：

```cpp
class Reporting
{
    ILogger& logger;
public:
    Reporting(const ILogger& logger) : logger{logger} {}
    void prepare_report()
    {
        logger.log_info("Preparing the report");
        ...
    }
};
```

问题是，要初始化这个类，我们需要显式调用 `Reporting{ConsoleLogger{}}` 或类似的操作。如果 `Reporting` 依赖五个不同的接口呢？如果 `ConsoleLogger` 本身也有依赖呢？我们*可以*通过编写大量代码来管理这种情况，但还有更好的方法。

现代、流行且时尚的做法是使用依赖注入：这本质上意味着使用像 Boost.DI^(⁸) 这样的库来自动满足特定组件的依赖需求。

让我们考虑一个汽车的示例，它有一个引擎，但还需要写入日志。就目前而言，我们可以说汽车*依赖*这两者。首先，我们可以将引擎定义为：

```cpp
struct Engine
{
    float volume = 5;
    int horse_power = 400;
    friend ostream& operator<< (ostream& os, const Engine& obj)
    {
        return os
            << "volume: " << obj.volume
            << " horse_power: " << obj.horse_power;
    } // 感谢 ReSharper！
};
```

现在，由我们决定是否要提取一个 `IEngine` 接口并将其提供给汽车。也许需要，也许不需要，这通常是一个设计决策。如果你预见到会有引擎的层次结构，或者预见到为了测试目的需要一个 `NullEngine`（参见空对象模式），那么是的，你需要抽象出接口。

无论如何，我们还需要日志记录，由于这可以通过多种方式实现（控制台、电子邮件、短信、信鸽邮件等），我们可能希望有一个 `ILogger` 接口：

```cpp
struct ILogger
{
    virtual ~ILogger() {}
    virtual void Log(const string& s) = 0;
};
```

以及某种具体的实现：

```cpp
struct ConsoleLogger : ILogger
{
    ConsoleLogger() {}
    void Log(const string& s) override
    {
        cout << "LOG: " << s.c_str() << endl;
    }
};
```

现在，我们要定义的汽车依赖于引擎*和*日志组件。两者都需要，但如何存储它们完全由我们决定：我们可以使用指针、引用、`unique_ptr`/`shared_ptr` 或其他方式。我们将两个依赖组件都定义为构造函数参数：

```cpp
struct Car
{
    unique_ptr<Engine> engine;
    shared_ptr<ILogger> logger;
    Car(unique_ptr<Engine> engine,
        const shared_ptr<ILogger>& logger)
        : engine{move(engine)},
          logger{logger}
    {
        logger->Log("making a car");
    }
    friend ostream& operator<<(ostream& os, const Car& obj)
    {
        return os << "car with engine: " << *obj.engine;
    }
};
```

现在，你可能期望在初始化 `Car` 时看到 `make_unique`/`make_shared` 调用。但我们不会这样做。相反，我们将使用 Boost.DI。首先，我们将定义一个绑定，将 `ILogger` 绑定到 `ConsoleLogger`；这基本上意味着“任何时候有人请求一个 `ILogger`，就给他们一个 `ConsoleLogger`”：

```cpp
auto injector = di::make_injector(
    di::bind<ILogger>().to<ConsoleLogger>()
);
```

现在我们已经配置了注入器，可以使用它来创建一辆汽车：

```cpp
auto car = injector.create<shared_ptr<Car>>();
```

这会创建一个指向*完全初始化*的 `Car` 对象的 `shared_ptr<Car>`，这正是我们想要的。这种方法的好处在于，要更改所使用的日志记录器类型，我们只需在一个地方（`bind` 调用处）进行更改，而所有出现 `ILogger` 的地方现在都可以使用我们提供的其他日志组件。这种方法还有助于我们进行单元测试，并允许我们使用桩（或空对象模式）来代替模拟对象。

好了，理解了 SOLID 设计原则之后，我们现在可以来看看设计模式本身了！

脚注 1   2   3   4   5   6   7   8