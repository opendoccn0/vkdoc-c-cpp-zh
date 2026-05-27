# 9. 装饰器模式

你正在使用同事编写的一个类，并希望扩展该类的功能。在不修改原始代码的情况下，你会怎么做？一种方法是继承：创建一个派生类，添加所需的功能，甚至可能`override`某些内容，这样就大功告成了。

没错，但这并不总是有效，原因有很多。例如，你通常不会想继承`std::vector`，因为它缺少虚析构函数，也无法继承`int`（这根本不可能）。但继承失效的最关键原因在于，当你需要`多种`增强功能，并且希望根据单一职责原则将这些增强功能保持分离时。

装饰器模式允许我们增强现有类型，而无需修改原始类型（从而违反开闭原则），也不会导致派生类型数量的爆炸式增长。

## 场景

以下是我所说的`多种`增强功能：假设我们有一个名为`Shape`的类，用于表示图形形状（圆形、正方形等），我们需要为形状赋予颜色或透明度值。我们可以创建两个继承类，分别命名为`ColoredShape`和`TransparentShape`，但随后我们还需要考虑到有人会想要一个`ColoredTransparentShape`。因此，为了支持两种增强功能，我们生成了三个类；如果我们有三种增强功能，则需要七个（七个！）不同的类。图 9-1 展示了一个维恩图，显示了三个集合相交产生的所有分区。

![../images/465539_2_En_9_Chapter/465539_2_En_9_Fig1_HTML.jpg](img/465539_2_En_9_Fig1_HTML.jpg)

图 9-1 三个集合的组合数量。更多集合的交集将变得越来越难以可视化

别忘了，我们实际上还需要不同的形状（`Square`、`Circle`等）——它们应该继承自哪个基类？如果使用 3 种增强功能和 2 种不同的形状，类的数量将跃升至 14 个。显然，这是一种难以管理的情况——即使你使用代码生成工具也是如此！

让我们为此编写一些代码。假设我们定义了一个名为`Shape`的抽象类：

```
struct Shape
{
    virtual string str() const = 0;
};
```

在这个抽象类中，`str()`是一个虚函数，我们将用它来提供特定形状的文本表示，这对于我们基于控制台的演示非常有用。

现在，我们可以实现继承自`Shape`的形状，例如`Circle`或`Square`：

```
struct Circle : Shape
{
    float radius;
    explicit Circle(const float radius)
        : radius{radius} {}
    void resize(float factor) { radius *= factor; }
    string str() const override
    {
        ostringstream oss;
        oss << "A circle of radius " << radius;
        return oss.str();
    }
}; // Square 实现已省略
```

我们已经知道，仅靠普通的继承无法为我们提供一种有效的方式来增强形状，因此我们必须转向组合——这是装饰器模式用于增强对象的机制。实际上，有两种不同的方法可以实现这一点——以及其他几种模式——我们需要讨论：

*   `动态组合`允许你在运行时组合某些内容，通常通过传递引用来实现。它提供了最大的灵活性，因为组合可以在运行时根据用户输入等事件发生。

*   `静态组合`意味着对象及其增强功能在编译时通过使用模板进行组合。这意味着对象的确切增强集必须在编译时已知，因为之后无法修改。

如果这听起来有点晦涩难懂，别担心——我们将以动态和静态两种方式实现装饰器，所以一切很快就会变得清晰。

## 动态装饰器

假设我们想用一点颜色来增强形状。我们使用组合而不是继承来实现一个`ColoredShape`，它只需引用一个已构造的`Shape`并对其进行增强：

```
struct ColoredShape : Shape
{
    Shape& shape;
    string color;
    ColoredShape(Shape& shape, const string& color)
        : shape{shape}, color{color} {}
    string str() const override
    {
        ostringstream oss;
        oss << shape.str() << " has the color " << color;
        return oss.str();
    }
};
```

如你所见，`ColoredShape`本身就是一个`Shape`（符合公开`str()`的接口），但它也保留了对它所装饰的形状的引用——这里是一个普通的引用，但你可以随意使用指针、`shared_ptr`或其他东西。

除了关于形状颜色的额外信息外，`ColoredShape`还可以拥有额外的成员函数，例如：

```
void ColoredShape::make_dark() {
    if (constexpr auto dark = "dark "; !color.starts_with(dark))
        color.insert(0, dark);
}
```

好吧，这有点滥用`constexpr`、if-init 和 C++20 的`starts_with()`。请注意，这个函数晚了大约 20 年，我相信你会同意这一点。

以下是你如何使用这个装饰器：

```
Circle circle{0.5f};
ColoredShape redCircle{circle, "red"};
cout << redCircle.str();
// A circle of radius 0.5 has the color red
redCircle.make_dark();
cout << redCircle.str();
// A circle of radius 0.5 has the color dark red
```

如果我们现在想要另一种为形状添加透明度的增强功能，这也很简单：

```
struct TransparentShape : Shape
{
    Shape& shape;
    uint8_t transparency;
    TransparentShape(Shape& shape, const uint8_t transparency)
        : shape{shape}, transparency{transparency} {}
    string str() const override
    {
        ostringstream oss;
        oss << shape.str() << " has "
            << static_cast<int>(transparency) / 255.f*100.f
            << "% transparency";
        return oss.str();
    }
};
```

我们现在有了一个增强功能，它接受 0-255 范围内的透明度值，并将其报告为百分比值。我们现在可以单独使用这个增强功能：

```
Square square{3};
TransparentShape demiSquare{square, 85};
cout << demiSquare.str();
// A square with side 3 has 33.333% transparency
```

但这种动态方法的好处是，我们可以将`ColoredShape`和`TransparentShape`组合在一起，创建一个同时具有颜色和透明度的形状：

```
Circle c{23};
ColoredShape cs{c, "green"};
TransparentShape myCircle{cs, 64};
cout << myCircle.str();
// A circle of radius 23 has the color green has 25.098%
// transparency
```

如果你打算用一行代码创建这样的结构，则必须对代码进行调整。目前，你不能编写如下代码：

```
TransparentShape{ColoredShape{Circle{23}, "green"}, 64};
```

要使其工作，你需要更改存储对被装饰对象引用的方式，例如使用右值引用、常量引用或其他机制。在 MSVC 中，由于其非标准扩展允许将右值引用绑定到左值，因此`可以`工作，但这是一个不可移植的解决方案。

现在，公平地说，你`可以`做的一件事（尽管意义不大）是多次重复使用同一个装饰器。例如，拥有一个`ColoredShape{ColoredShape{...}}`没有意义，但它`会`工作，并给出有些矛盾的结果。如果你决定通过断言或一些 OOP 魔法来对抗它——嗯，你可以这样做，但我想知道你将如何处理类似

```
ColoredShape{TransparentShape{ColoredShape{...}}}
```

这种情况。检测起来要困难得多，尽管这是可能的，但我认为根本不值得检查。我们需要假设程序员`有一定的`理智。

## 静态装饰器

你是否注意到，在设置场景时，我们为 `Circle` 提供了一个名为 `resize()` 的函数，但它并非 `Shape` 接口的一部分？正如你可能猜到的，由于它不属于 `Shape`，你实际上无法从装饰器中调用它。我的意思是：

```
Circle circle{3};
ColoredShape redCircle{circle, "red"};
redCircle.resize(2); // 无法编译！
```

假设你并不真正关心是否能在运行时组合对象，但你确实`非常`在意能否访问被装饰对象的所有字段和成员函数。那么，是否有可能构建这样一个装饰器呢？

实际上，这是可行的，而且是通过模板和继承来实现的——但并非那种会导致状态空间爆炸的继承。相反，我们将应用一种称为混入继承的方法，即类继承自其自身的模板参数。

思路如下——我们将创建一个新的 `ColoredShape`，它继承自一个模板参数。

```
template <typename T>
struct ColoredShape : T
{
    string color;
    string str() const override
    {
        ostringstream oss;
        oss << T::str() << " has the color " << color;
        return oss.str();
    }
    // 其余代码省略
};
```

一个值得关注的问题是如何确保类型参数 `T` 继承自 `Shape`。这里有两种选择：

*   使用静态断言，即：

*   使用概念（concepts）。

```
template <typename T>
struct ColoredShape2 : T
{
    static_assert(is_base_of_v<Shape, T>,
        "模板参数必须是 Shape");
    // 其余代码与之前相同
};
```

有了 `ColoredShape<T>` 和 `TransparentShape<T>` 的实现，我们现在可以将它们组合成一个带颜色且透明的形状：

```
ColoredShape<TransparentShape<Square>> square{"blue"};
square.size = 2;
square.transparency = 0.5;
cout << square.str();
// 可以调用 square 自身的成员
square.resize(3);
```

这难道不棒吗？嗯，很棒但并不完美：我们似乎失去了对构造函数的完全使用，因此尽管能够初始化最外层的类，却无法在一行代码中完整构造一个具有特定尺寸、颜色和透明度的形状。

为了锦上添花（装饰！），让我们为 `ColoredShape` 和 `TransparentShape` 添加转发构造函数。这些构造函数将接受两个参数：第一个参数是当前模板类特有的参数，第二个参数是一个通用参数包，我们将把它转发给基类。我的意思是：

```
template <typename T>
struct TransparentShape : T
{
    uint8_t transparency;
    template <typename... Args>
    TransparentShape(const uint8_t transparency, Args...args)
        : T(std::forward<Args>(args)...)
        , transparency{ transparency } {}
    // ... 其余代码
}; // ColoredShape 同理
```

重申一下，这个构造函数可以接受任意数量的参数，其中第一个参数用于初始化透明度值，其余参数则简单地转发给基类的构造函数（无论基类是什么）。不幸的是，参数集的顺序必须颠倒。

构造函数参数的数量自然必须正确，如果参数数量或值类型不正确，程序将无法编译。这也会对构造函数的调用方式施加某些限制，因为转发构造函数总是会根据实际可用的构造函数来尝试“填充”它们。在嵌套构造函数存在重载的情况下，你可能无法用单行语法实例化所需的对象。

哦，还有一点，务必不要将这些构造函数设为 `explicit`，否则在组合装饰器时，你会违反 C++ 的复制列表初始化规则。那么，现在来实际使用一下这些好东西吧？

```
ColoredShape<TransparentShape<Square>> sq{ "red", 51, 5 };
cout << sq.str();
// 一个边长为 5、透明度为 20%、颜色为红色的正方形
```

瞧！如你所见，构造函数参数被“分配”到了继承链的各个构造函数中：值 `"red"` 进入 `ColoredShape`，`51` 进入 `TransparentShape`，而值 `5` 则被传递给 `Square`。

## 函数装饰器

虽然装饰器模式通常应用于类，但它同样可以应用于函数。例如，假设代码中某个特定操作给你带来了麻烦：你想记录该操作被调用的所有时间，并在 Excel 中分析统计数据。当然，这可以通过在调用前后添加一些代码来实现，即：

```
cout << "进入函数 XYZ\n";
// 执行工作
cout << "退出函数 XYZ\n";
```

这种方法可行，但在关注点分离方面并不理想：我们真正想要的是将日志记录功能存储在某处，以便能够复用并在必要时增强它。

有多种方法可以实现这一点。一种方法是简单地将整个工作单元作为一个函数传递给某个日志记录组件，类似于下面这样：

```
struct Logger
{
    function func;
    string name;
    Logger(const function& func, const string& name)
        : func{func}, name{name} {}
    void operator()() const
    {
        cout << "进入 " << name << "\n";
        func();
        cout << "退出 " << name << "\n";
    }
};
```

使用这种方法，你可以编写如下代码：

```
Logger([]() { cout << "你好\n"; }, "你好函数")();
// 进入 你好函数
// 你好
// 退出 你好函数
```

还有一种选择是不将函数作为 `std::function` 传递，而是作为模板参数传递。这会导致上述代码的轻微变化：

```
template <typename Func>
struct Logger2
{
    Func func;
    string name;
    Logger2(const Func& func, const string& name)
        : func{func}, name{name} {}
    void operator()() const
    {
        cout << "进入 " << name << endl;
        func();
        cout << "退出 " << name << endl;
    }
};
```

这个实现的使用方式完全相同。我们可以创建一个实用函数来实际生成这样的日志记录器：

```
template <typename Func> auto make_logger2(Func func,
    const string& name)
{
    return Logger2{ func, name };
}
```

然后像这样使用它：

```
auto call = make_logger2([]() {cout << "你好！" << endl; }, "你好函数");
call(); // 输出与之前相同
```

你可能会问：“这有什么意义？” 嗯……我们现在有能力创建一个装饰器（内部包含被装饰的函数），并在我们选择的时间调用它。

现在，这里有一个挑战：如果你想记录函数 `add()` 的调用，该函数定义如下：

```
double add(double a, double b)
{
    cout << a << "+" << b << "=" << (a + b) << endl;
    return a + b;
}
```

但你还想获取返回值呢？是的，从日志记录器返回的返回值。这并不容易！但当然并非不可能。让我们再创建另一个版本的日志记录器：

```
template <typename R, typename... Args>
struct Logger3
{
    Logger3(function<R(Args...)> func, const string& name)
        : func{func}, name{name} {}
    R operator() (Args ...args)
    {
        cout << "进入 " << name << endl;
        R result = func(args...);
        cout << "退出 " << name << endl;
        return result;
    }
    function<R(Args...)> func;
    string name;
};
```

在上述代码中，模板参数 `R` 指的是返回值的类型，`Args` 指的是函数接受的参数类型。装饰器持有该函数并在必要时调用它；唯一的区别是 `operator()` 返回一个 `R`，这样你就不会丢失返回值。

我们可以构造另一个 `make_` 实用函数：

```
template <typename R, typename... Args>
auto make_logger3(R (*func)(Args...), const string& name)
{
    return Logger3(
        function<R(Args...)>(func),
        name);
}
```

注意，我没有使用 `std::function`，而是将第一个参数定义为一个普通的函数指针。我们现在可以使用这个函数来实例化带日志记录的调用并使用它：

```
auto logged_add = make_logger3(add, "加法");
auto result = logged_add(2, 3);
```

当然，`make_logger3` 可以被依赖注入所取代。这种方法的好处是能够：

*   通过提供空对象（参见相应章节）而不是实际的日志记录器，动态地打开和关闭日志记录。
*   禁用被记录代码的实际调用（同样，通过替换不同的日志记录器）。

总而言之，这是开发者工具箱中的另一个有用工具。我将这种方法与依赖注入的结合留给读者作为练习。

## 总结

装饰器在遵循开闭原则（`OCP`）的同时，为类增加了额外的功能。其关键方面是`可组合性`：多个装饰器可以以任意顺序应用于一个对象。我们研究了以下类型的装饰器：

*   `动态装饰器`可以存储被装饰对象的引用（甚至存储整个值，如果你愿意的话），并提供动态（运行时）可组合性，代价是无法访问底层对象自身的成员。
*   `静态装饰器`使用混入继承（继承自模板参数）在编译时组合装饰器。这失去了任何形式的运行时灵活性（你无法重新组合对象），但允许你访问底层对象的成员。这些对象也可以通过构造函数转发完全初始化。
*   `函数装饰器`可以包装代码块或特定函数，以允许行为的组合。

值得一提的是，在*不*允许多重继承的语言中，装饰器也用于通过聚合多个对象，然后提供一个接口（该接口是聚合对象接口的并集）来模拟多重继承。