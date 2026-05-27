# 13. 运算符重载

在本章中，你将学习如何为你的类添加对诸如加法和减法等运算符的支持，以便它们可以应用于对象。这将使你定义的类型行为更接近基本数据类型，并提供一种更自然的方式来表达对象之间的某些操作。你已经看到类如何拥有操作对象成员变量的成员函数。运算符重载使你能够编写成员函数，从而将基本运算符应用于类对象。

在本章中，你将学习：

* 什么是运算符重载
* 你可以为自己的数据类型实现哪些运算符
* 如何实现重载运算符的成员函数
* 如何以及何时将运算符函数实现为普通函数
* 如何为类实现自定义的比较和算术运算符
* 太空船运算符如何极大地简化比较运算符的定义
* 如何让编译器为你生成比较运算符
* 重载 `<<` 运算符如何使你自定义类型的对象能够被流式输出到，例如，`std::cout`
* 如何重载一元运算符，包括递增和递减运算符
* 如果你的类表示一个值的集合，如何重载数组下标运算符（非正式地称为方括号运算符 `[]`）
* 如何将类型转换定义为运算符函数
* 什么是拷贝赋值以及如何实现你自己的赋值运算符

## 为类实现运算符

上一章中的 `Box` 类可能是为一个主要关注盒子体积的应用程序而设计的。对于这样的应用程序，你显然需要能够基于体积比较盒子，以便确定它们的相对大小。在 `Ex12_17` 中，有以下代码：

```
if (nextBox->compare(*largestBox) > 0)
    largestBox = nextBox;
```

如果能够改为编写以下代码，岂不是很好？

```
if (*nextBox > *largestBox)
    largestBox = nextBox;
```

使用大于运算符比原始代码清晰得多，也更容易理解。你可能还希望使用诸如 `box1 + box2` 这样的表达式来添加两个 `Box` 对象的体积，或者将 `Box` 乘以 `10 * box1` 以获得一个能够容纳十个 `box1` 盒子的新 `Box` 对象。我们将解释如何通过实现重载类类型对象的基本运算符的函数来实现所有这些以及更多功能。

### 运算符重载

*运算符重载*使你能够将标准运算符（如 `+`、`–`、`*`、`<` 等）应用于你自己类类型的对象。事实上，你可能已经在使用标准库类型的对象时使用过几个这样的重载运算符，而可能没有意识到它们是以重载函数的形式实现的。例如，你使用 `<` 和 `==` 等运算符比较过 `std::string` 对象，使用 `+` 连接过 `string`，并使用重载的 `<<` 运算符将它们发送到 `std::cout` 输出流。这凸显了运算符重载的美妙之处。如果应用得当，它会带来非常自然、优雅的代码——那种你凭直觉就想编写，并且无需思考就能阅读的代码。

要为你自己的类型定义对象的运算符，你需要做的就是编写一个实现所需行为的函数。在大多数情况下，运算符函数定义与你迄今为止编写的任何其他函数定义相同。主要区别在于函数名称。重载给定运算符的函数名称由 `operator` 关键字后跟你正在重载的运算符组成。理解运算符重载如何工作的最佳方法是逐步完成一个示例。在下一节中，我们将首先解释如何为 `Box` 类实现小于运算符 `<`。

### 实现重载运算符

作为类成员实现的二元运算符有*一个*参数。稍后我们将解释为什么只有一个参数。以下是在 `Box` 类定义中重载 `<` 运算符的成员函数：

```
class Box
{
public:
    bool operator<(const Box& aBox) const;     // 重载的“小于”运算符
    // 其余 Box 类定义与之前相同...
};
```

由于你正在实现比较操作，返回类型为 `bool`。当使用 `<` 比较两个 `Box` 对象时，`operator<()` 函数将被调用。该函数将作为左操作数对象的成员被调用，而参数将是右操作数，因此 `this` 将指向左操作数。由于该函数不会改变任一操作数，因此参数和函数都被指定为 `const`。为了理解其工作原理，请考虑以下语句：

```
if (box1 < box2)
    std::cout << "box1 is less than box2" << std::endl;
```

`if` 表达式将导致运算符函数被调用。该表达式等价于函数调用 `box1.operator<(box2)`。如果你愿意，也可以在 `if` 语句中这样写：

```
if (box1.operator<(box2))
    std::cout << "box1 is less than box2" << std::endl;
```

这表明，重载的二元运算符本质上只是一个具有两个特殊属性的函数：它有一个特殊的名称，并且可以通过在运算符的两个操作数之间书写该运算符来调用该函数。

了解表达式 `box1 < box2` 中的操作数如何映射到函数调用，使得实现重载运算符变得容易。图 13-1 展示了其定义。

![../images/326945_6_En_13_Chapter/326945_6_En_13_Fig1_HTML.png](img/326945_6_En_13_Fig1_HTML.png)

图 13-1. 重载小于运算符

引用函数参数避免了不必要的参数复制。`return` 表达式调用 `volume()` 成员来计算 `this` 指向的对象的体积，并使用基本的 `<` 运算符将其与 `aBox` 的体积进行比较。因此，如果 `this` 指向的对象的体积小于作为参数传递的对象的体积，则返回 `true`，否则返回 `false`。

注意：我们在图 13-1 中使用 `this` 指针只是为了显示与第一个操作数的关联。此处不必显式使用 `this`。

让我们通过一个示例来验证其是否有效。以下是 `Box.cppm` 的内容：

```
// Box.cppm
export module box;
export class Box
{
public:
    // 构造函数
    Box() = default;
    Box(double l, double w, double h) : m_length{l}, m_width{w}, m_height{h} {}
    double volume() const { return m_length * m_width * m_height; }
    // 访问器
    double getLength() const { return m_length; }
    double getWidth()  const { return m_width; }
    double getHeight() const { return m_height; }
    bool operator<(const Box& aBox) const     // 小于运算符
    { return volume() < aBox.volume(); }
private:
    double m_length {1.0};
    double m_width {1.0};
    double m_height {1.0};
};
```

所有成员函数（包括运算符函数）都在类内部定义。你也可以在类外部实现运算符函数。在这种情况下，函数定义必须如图 13-1 所示。也就是说，`Box::` 限定符必须紧跟在 `operator` 关键字之前。

下面是一个用于测试 `Box` 对象小于运算符的小程序：

```
// Ex13_01.cpp
// 实现小于运算符
import ;
import ;
import box;
int main()
{
    std::vector boxes {Box {2.0, 2.0, 3.0}, Box {1.0, 3.0, 2.0},
                       Box {1.0, 2.0, 1.0}, Box {2.0, 3.0, 3.0}};
    Box smallBox {boxes[0]};
    for (const auto& box : boxes)
    {
        if (box < smallBox) smallBox = box;
    }
    std::cout << "最小的盒子尺寸为 "
              << smallBox.getLength() << 'x'
              << smallBox.getWidth()  << 'x'
              << smallBox.getHeight() << std::endl;
}
```

这将产生以下输出：

```
最小的盒子尺寸为 1x2x1
```

`main()` 函数首先创建一个用四个 `Box` 对象初始化的向量。你任意假设第一个数组元素是最小的，并用它来初始化 `smallBox`，这当然会涉及复制构造函数。基于范围的 `for` 循环将 `boxes` 的每个元素与 `smallBox` 进行比较，并将更小的元素通过赋值语句存储到 `smallBox` 中。循环结束时，`smallBox` 包含体积最小的 `Box` 对象。如果你想跟踪 `operator<()` 函数的调用，可以为其添加一条输出语句。

请注意，`smallBox = box;` 语句表明赋值运算符适用于 `Box` 对象。这是因为编译器在类中提供了默认版本的 `operator=()`，它会将右操作数成员的值复制到左操作数的成员中，就像复制构造函数所做的那样。这并不总是令人满意的，你将在本章后面看到如何定义自己的赋值运算符版本。

### 非成员运算符函数

在上一节中，你了解到运算符重载可以定义为成员函数。大多数运算符也可以作为常规的非成员函数实现。例如，由于 `volume()` 函数是 `Box` 类的 `public` 成员，你也可以轻松地将 `operator<()` 实现为普通函数。其定义如下：

```
export bool operator<(const Box& box1, const Box& box2)
{
    return box1.volume() < box2.volume();
}
```

以这种方式定义运算符后，前面的示例将以相同的方式工作。当然，你不能将此版本的运算符函数声明为 `const`；`const` 仅适用于类的成员函数。该运算符定义被导出，以便可以在 `box` 模块外部使用。

即使运算符函数需要访问类的 `private` 成员，仍然可以通过将其声明为类的 `friend` 来将其实现为普通函数。不过，一般来说，如果函数必须访问类的 `private` 成员，最好尽可能将其定义为类成员。

提示：始终在与运算符所操作对象的类相同的命名空间中定义非成员运算符。由于我们的 `Box` 类是全局命名空间的一部分，因此前面的 `operator<()` 也应在全局命名空间中。

### 为运算符提供完整支持

为某个类实现诸如 `<` 这样的运算符会带来一些预期。你可以编写像 `box1 < box2` 这样的表达式，但 `box1 < 25.0` 或 `10.0 < box2` 呢？当前的 `operator<()` 无法处理这两种情况。当你为一个类实现重载运算符时，需要考虑该运算符可能被使用的各种场景。

警告：在第 12 章中，我们敦促你为大多数单参数构造函数添加关键字 `explicit`。否则，这些构造函数会被用于隐式转换，这可能导致意想不到的结果，从而引发错误。例如，假设你为 `Box` 定义了一个非显式的单参数构造函数，如下所示：

```
Box(double side) : Box{side,side,side} {}  // 立方体形状 Box 的构造函数
```

那么像 `box1 < 25.0` 这样的表达式就能编译通过，因为编译器会注入一个从 `double` 到 `Box` 的隐式转换。但 `box1 < 25.0` 实际上会比较 `box1` 的体积与一个尺寸为 25×25×25 的 `Box` 的体积，而不是与体积 `25.0` 进行比较。因此，显然，立方体形状 `Box` 的构造函数必须像我们之前得出的结论那样，确实是 `explicit` 的！既然你不能依赖隐式转换来方便 `Box` 对象与数字之间的比较，那么你就需要额外做一些工作来支持诸如 `box1 < 25.0` 这样的表达式。

你可以通过为 `operator<()` 添加额外的重载来轻松支持这些比较 `Box` 对象的可能性。我们首先添加一个 `<` 函数，其中第一个操作数是 `Box` 对象，第二个操作数是 `double` 类型。你需要在 `Box` 类定义的 `public` 部分添加以下成员声明：

```
bool operator<(double value) const;     // 比较 Box 体积 < double 值
```

作为左操作数的 `Box` 对象将通过隐式指针 `this` 在函数中访问，右操作数是 `value`。实现这个函数与第一个运算符函数一样简单；函数体中只有一个语句：

```
// 比较 Box 对象的体积与一个常量
bool Box::operator<(double value) const
{
    return volume() < value;
}
```

处理像 `10.0 < box2` 这样的表达式并不更难；只是方式不同。*成员*运算符函数总是将 `this` 指针作为左操作数。在这种情况下，左操作数是 `double` 类型，因此你不能将该运算符实现为成员函数。这给你留下了两个选择：将其实现为普通运算符函数，或者将其实现为 `friend` 函数。因为你不需要访问类的 `private` 成员，你可以将其实现为普通函数：

```
// 比较一个常量与 Box 对象的体积
export bool operator<(double value, const Box& aBox)
{
    return value < aBox.volume();
}
```

现在，你为 `Box` 对象提供了三个重载版本的 `<` 运算符，以支持所有三种小于比较的可能性。让我们看看实际效果。我们假设你已经按照描述修改了 `Box.cppm`。

下面是一个使用 `Box` 对象的新比较运算符函数的程序：

```
// Ex13_02.cpp
// 使用 Box 对象的重载 '小于' 运算符
import ;
import ;
import ;
import box;
// 显示 Box 尺寸
void show(const Box& box)
{
    std::cout << std::format("Box {}x{}x{}",
        box.getLength(), box.getWidth(), box.getHeight()) << std::endl;
}
int main()
{
    std::vector boxes {Box {2.0, 2.0, 3.0}, Box {1.0, 3.0, 2.0},
                       Box {1.0, 2.0, 1.0}, Box {2.0, 3.0, 3.0}};
    const double minVolume{6.0};
    std::cout << "体积小于 " << minVolume << " 的对象是：\n";
    for (const auto& box : boxes)
        if (box < minVolume) show(box);
    std::cout << "体积大于 " << minVolume << " 的对象是：\n";
    for (const auto& box : boxes)
        if (minVolume < box) show(box);
}
```

你应该会得到以下输出：

```
体积小于 6 的对象是：
Box 1x2x1
体积大于 6 的对象是：
Box 2x2x3
Box 2x3x3
```

在 `main()` 之前定义的 `show()` 函数会输出作为参数传入的 `Box` 对象的详细信息。这只是一个在 `main()` 中使用的辅助函数。输出显示重载的运算符正在工作。同样，如果你想查看它们何时被调用，可以在每个定义中添加一个输出语句。当然，你不需要单独的函数来比较 `Box` 对象与整数。当这种情况发生时，编译器会在调用现有函数之一之前插入一个到 `double` 类型的隐式转换。

## 可以重载的运算符

大多数运算符都可以重载。虽然你不能重载每一个运算符，但这些限制并非特别苛刻。例如，你不能重载的著名运算符包括条件运算符（`?:`）和 `sizeof`。不过，几乎所有其他运算符都是可以重载的，这给了你相当大的发挥空间。表 13-1 列出了所有你可以重载的运算符。

表 13-1. 可以重载的运算符

| 运算符 | 符号 | 非成员 |
| --- | --- | --- |
| 二元算术运算符 | `+  -  *  /  %` | 是 |
| 一元算术运算符 | `+  -` | 是 |
| 位运算符 | `~  &  &#124;  ^  <<  >>` | 是 |
| 逻辑运算符 | `!  &&  &#124;&#124;` | 是 |
| 赋值运算符 | `=` | 否 |
| 复合赋值运算符 | `+=  -=  *=  /=  %=  &=  &#124;=  ^=  <<=  >>=` | 是 |
| 递增/递减运算符 | `++  --` | 是 |
| 比较运算符 | `<  >  <=  >=  ==  !=  <=>` | 是 |
| 数组下标运算符 | `[]` | 否 |
| 函数调用运算符 | `()` | 否 |
| 转换为类型 `T` 的运算符 | `T` | 否 |
| 取地址和解引用运算符 | `&  *  ->  ->*` | 是 |
| 逗号运算符 | `,` | 是 |
| 分配和释放运算符 | `new  new[]  delete  delete[]` | 仅 |
| 用户定义字面量运算符 | `""_` | 仅 |

大多数运算符既可以重载为类的成员函数，也可以重载为类外部的非成员函数。这些运算符在表 13-1 的第三列中标记为“是”。然而，有些运算符只能实现为成员函数（标记为“否”），而另一些则只能实现为非成员函数（标记为“仅”）。

在本章中，你将学习何时以及如何重载几乎所有上述运算符，除了表中最后四类。取地址和解引用运算符主要用于实现类似指针的类型，例如你之前遇到的 `std::unique_ptr<>` 和 `std::shared_ptr<>` 智能指针模板。部分原因是标准库已经为这类类型提供了出色的支持，因此你通常不需要自己重载这些运算符。最后三类运算符在用户代码中重载的频率甚至更低。

### 限制与关键准则

运算符重载虽然灵活且功能强大，但也存在一些限制。从某种意义上说，该语言特性的名称已经揭示了这一点：运算符`重载`。也就是说，你只能`重载已有的`运算符。这意味着以下几点：

*   你`不能发明新的`运算符，例如 `?`、`===` 或 `<>`。
*   你`不能改变`现有运算符的操作数数量、结合性或优先级，也不能改变运算符操作数的求值顺序。
*   作为一条规则，你`不能覆盖`内置运算符。因此，重载运算符的签名通常至少涉及一个类类型。我们将在下一章更详细地讨论`覆盖`这一术语，但在这里，它意味着你不能修改现有运算符对基本类型或数组类型的操作方式。换句话说，例如，你不能让整数加法执行乘法运算。虽然看看会发生什么会很有趣，但我们相信你会同意这是一个合理的限制。

尽管存在这些限制，但在运算符重载方面你仍有相当大的自由度。但这并不意味着你`可以`重载某个运算符，就`应该`去重载它。如有疑问，请始终牢记以下关键准则：

**提示**

运算符重载的主要目的是提高使用你类的代码的编写便利性和可读性。重载运算符能使代码更紧凑这一事实应始终排在第二位。紧凑但难以理解甚至具有误导性的代码对任何人都没有好处。确保你的代码既易于编写又易于阅读才是关键。由此产生的一个结果是，你应不惜一切代价避免重载运算符的行为与其内置对应版本不符。

显然，让你的标准运算符版本与其常规用法保持合理一致，或者至少在其含义和操作上直观易懂，是一个好主意。为一个类重载一个执行乘法等效操作的 `+` 运算符是不明智的。但情况可能比这更微妙。假设我们像这样为 `Box` 对象定义相等运算符：

```cpp
bool Box::operator==(const Box& aBox) const { return volume() == aBox.volume(); }
```

这看起来合理，并且与我们之前定义的 `<` 运算符很好地类似。尽管如此，这种非常规的 `==` 运算符定义很容易导致混淆。例如，假设我们创建了这两个 `Box` 对象：

```cpp
Box oneBox { 1, 2, 3 };
Box otherBox { 1, 1, 6 };
```

那么你会认为这两个盒子“相等”吗？很可能答案是否定的。毕竟，它们的尺寸差异很大。如果你订购了一个尺寸为 1 × 2 × 3 的盒子，收到一个尺寸为 1 × 1 × 6 的盒子，你肯定不会满意。然而，根据我们对 `operator==()` 的定义，表达式 `oneBox == otherBox` 将求值为 `true`。这很容易导致误解，从而产生错误。

以下是大多数程序员期望的 `Box` 相等运算符的定义方式：

```cpp
bool Box::operator==(const Box& otherBox) const
{
    return m_width == otherBox.m_width
        && m_length == otherBox.m_length
        && m_height == otherBox.m_height;
}
```

使用哪种定义取决于你的应用程序以及你期望 `Box` 的使用方式。但在这种情况下，我们相信最好坚持使用第二个更直观的 `operator==()` 定义。原因是它可能导致的意外最少。当程序员看到 `==` 时，他们想到的是“等于”，而不是“体积相同”。如果需要，你总是可以引入一个名为 `hasSameVolumeAs()` 的成员函数来检查体积是否相等。是的，`hasSameVolumeAs()` 比 `==` 需要更多的输入，但它确实能确保你的代码保持可读性和可预测性——而这要重要得多！

本章剩余的大部分内容将教你关于运算符重载的类似约定。除非你有充分的理由，否则不应偏离这些约定。

**警告**

我们关于运算符的关键准则的一个具体结果是，你永远不应该重载逻辑运算符 `&&` 或 `||`。如果你希望为你的类对象提供逻辑运算符，通常更可取的做法是重载 `&` 和 `|`。

原因是重载的 `&&` 和 `||` 永远不会完全像它们的内置对应版本那样工作。回顾第 4 章，如果内置 `&&` 运算符的左操作数求值为 `false`，则其右操作数不会被求值。类似地，对于内置 `||` 运算符，如果左操作数求值为 `true`，则右操作数永远不会被求值。你永远无法通过重载运算符获得这种所谓的`短路求值`。^(³⁵) 因为重载运算符本质上等同于一个常规函数，所以在进入函数体之前，重载运算符的所有操作数总是会被求值。对于重载的 `&&` 和 `||` 运算符，这意味着左右操作数将始终被求值。由于任何 `&&` 和 `||` 运算符的用户都会期望熟悉的短路求值行为，重载它们很容易导致一些微妙的错误。而重载 `&` 和 `|` 时，你则明确表示不期望短路求值。

## 运算符函数惯用法

本章剩余部分将全面介绍关于运算符重载的时机与方式的通用模式及最佳实践。运算符函数实际上只有少数严格限制，但灵活性越大，责任也越大。我们将教你何时以及如何重载各类运算符，以及 C++程序员在此领域通常遵循的各种约定。遵循这些约定后，你的类及其运算符将具备可预测的行为，从而易于使用并降低出现错误的概率。

所有可重载的二元运算符的运算符函数形式均与上一节所见一致。当重载运算符`Op`且左操作数为该运算符所属类的对象时，定义重载的成员函数形式如下：

```cpp
ReturnType operator Op(Type right_operand);
```

原则上，你可以完全自由地选择`ReturnType`，或为任意数量的参数`Types`创建重载。是否将成员函数声明为`const`也完全由你决定。除参数数量外，语言对运算符函数的签名或返回类型几乎没有限制。不过对于大多数运算符，存在一些应尽量遵循的公认约定。这些约定几乎总是源于内置运算符的默认行为方式。例如对于`<`、`>=`和`!=`等比较运算符，`ReturnType`通常为`bool`。由于这些运算符通常不修改操作数，它们通常被定义为接受按值或按`const`引用传递参数的`const`成员——但绝不会接受非`const`引用。然而除了约定和常识外，没有任何规则阻止你从`operator<()`返回字符串，或创建使用时会令`Box`体积翻倍的`!=`运算符，甚至引发半个地球外的台风。你将在本章剩余部分了解更多相关约定。

你也可以使用以下形式将大多数二元运算符实现为非成员函数：

```cpp
ReturnType operator Op(const ClassType& left_operand, Type right_operand);
```

`ClassType`是你正在重载运算符的类。`Type`可以是任何类型，包括`ClassType`。从表 13-1 可知，唯一无法以非成员函数形式实现的二元运算符是赋值运算符`operator=()`。

如果二元运算符的左操作数是`Type`类型，且`Type`并非定义运算符函数的类，则该函数必须实现为此形式的全局运算符函数：

```cpp
ReturnType operator Op(Type left_operand, const ClassType& right_operand);
```

本章稍后将提供更多关于选择成员与非成员运算符函数形式的指导原则。

运算符函数的参数数量没有灵活性——无论是作为类成员还是全局函数。你*必须*使用特定运算符规定的参数数量。定义为成员函数的一元运算符通常不需要参数。后置递增和后置递减运算符是例外，你将在后续看到。`ClassType`类中一元运算符`Op`的成员函数通用形式如下：

```cpp
ClassType& operator Op();
```

自然，定义为全局函数的一元运算符具有单个参数即操作数。一元运算符`Op`的全局运算符函数原型如下：

```cpp
ClassType& operator Op(/*const*/ ClassType& obj);
```

我们不会逐一演示每个运算符的重载示例，因为大多数与你已见过的类似。不过我们将详细解释那些重载时具有特殊性的运算符。首先从比较运算符的讨论收尾开始。

## 支持所有比较运算符

为`Box`类实现`<`和`==`后，仅剩`>`、`<=`、`>=`和`!=`。当然你可以继续逐一定义这些运算符，这完全没问题。只需额外编写十个函数，轻而易举。然而 C++20 提供了更具吸引力的替代方案——而且堪称超凡脱俗！

如果你为类重载了三路比较运算符`<=>`，C++20 会自动免费提供对所有四个*关系运算符*（`<`、`>`、`<=`和`>=`）的完整支持。同样，如果重载了`==`，C++20 也会确保`!=`正常工作。因此在 C++20 中，几乎不再需要自定义`<`、`>`、`<=`、`>=`或`!=`运算符。你仍需重载的比较运算符仅剩`<=>`和/或`==`。以下是针对`Box`类的实现方式：

```cpp
// Box.cppm
export module box;
import <compare>;  // 用于 std::partial_ordering（见第 4 章）

export class Box
{
public:
    // ...
    // 与 Ex13_02 相同的构造函数和成员函数，但移除 operator==(const Box& otherBox) const
    std::partial_ordering operator<=>(const Box& otherBox) const
    {
        return volume() <=> otherBox.volume();
    }
    std::partial_ordering operator<=>(double otherVolume) const
    {
        return volume() <=> otherVolume;
    }
    bool operator==(const Box& otherBox) const
    {
        return m_length == otherBox.m_length
            && m_width  == otherBox.m_width
            && m_height == otherBox.m_height;
    }
private:
    double m_length {1.0};
    double m_width {1.0};
    double m_height {1.0};
};
```

`<=>`运算符的重载应返回`<compare>`模块定义的三种比较类别类型之一：`std::partial_ordering`、`weak_ordering`或`strong_ordering`（见第 4 章）。此处我们选择了`std::partial_ordering`。

如前所述，我们认为体积相同的两个盒子并不相等，除非它们尺寸也相同。将它们标记为`等价`是合理的，没错，但它们并不`相等`（关于“等价”与“相等”的区别见第 4 章）。因此排除了`std::strong_ordering`。

剩下`partial_ordering`和`weak_ordering`。在第 4 章中你已看到，使用`<=>`运算符比较两个浮点值会得到`partial_ordering`类型的结果。原因在于一个或两个操作数可能为非数值。虽然我们不期望`Box`的尺寸会出现非数值，但也没有机制能完全阻止这种情况（异常可提供帮助：见第 16 章）。这意味着至少理论上，`Box`的`volume()`也可能为非数值。因此理论上比较两个`Box`可能产生`std::partial_ordering::unordered`。更不用说`Box::operator<=>(double)`的输入同样可能为非数值。这就是为什么`partial_ordering`不仅是最简单的选择，也是我们两个`<=>`重载的合适选择。

通过仅定义*三个*运算符函数（而非原本需要的*十七个*！），我们最新的`Box`类现已*完整*支持所有*七个*比较运算符（`<`、`>`、`<=`、`>=`、`==`、`!=`和`<=>`）。这意味着你不仅可以使用这些运算符中的任意一个比较两个`Box`，还可以使用`<`、`>`、`<=`、`>=`或`<=>`将`Box`与`double`类型的值进行比较（反之亦然！）。以下程序证实了这一点：

```cpp
// Ex13_03.cpp
// 重载 <=> 和 == 以全面支持所有比较运算符
import <iostream>;
import <format>;
import <vector>;
import <string>;
import box;

void show(const Box& box)
{
    std::cout << box.getLength() << "x" << box.getWidth() << "x" << box.getHeight();
}

int main()
{
    std::vector<Box> boxes {Box {2, 3, 2}, Box {3, 1, 4}, Box {1, 2, 3}, Box {2, 3, 2}};
    const Box theBox {2, 3, 2};
    for (const auto& box : boxes)
        if (theBox > box) show(theBox); std::cout << " 大于 "; show(box); std::cout << std::endl;  // > 运算符生效
    std::cout << std::endl;
    for (const auto& box : boxes)
        if (theBox != box) { show(theBox); std::cout << " 不等于 "; show(box); std::cout << std::endl; } // != 运算符生效
    std::cout << std::endl;
    for (const auto& box : boxes)
        if (6.0 <= box)                     // 没错，甚至 double <= Box 也能生效！！
        { std::cout << "6 小于或等于 "; show(box); std::cout << std::endl; }
}
```

该程序的最后几行证明，即使是 `6.0 <= box` 也确实能开箱即用（请原谅这个双关语）。这非常了不起，因为我们并未定义任何以 `double` 作为第一个操作数类型的运算符。`6.0 <= box` 之所以能生效，是因为当 C++20 编译器找不到专用的 `<=` 运算符时，它会尝试将 `x <= y` 形式的表达式重写为 `is_lteq(x <=> y)` 或 `is_gteq(y <=> x)`^(³⁶)，并按此顺序进行（有关这些命名比较函数，请参见第 4 章）。因此，表达式 `6.0 <= box` 会被评估为如同 `is_gteq(box <=> 6.0)`（注意操作数顺序的交换！）。

编译器类似地会将所有包含 `<`、`>` 或 `>=` 的表达式重写为使用 `<=>` 运算符的形式（前提是未找到专用的运算符）。

然而，编译器*不会*将包含 `==` 或 `!=` 的表达式重写为使用 `<=>` 的形式。通常，这样做可能会导致性能欠佳^(³⁷)。幸运的是，编译器会将包含 `!=` 的表达式重写为使用 `==` 运算符的形式，因此至少我们不再需要为 `!=` 提供重载。

**提示**

即使编译器永远不会这样做，你当然也可以自由地将 `==` 表达为 `<=>` 的形式。事实上，在很多情况下这都能正常工作。

然而，对于 `Box` 类，我们已经论证了为什么我们更倾向于使用真正的相等运算符，而不是比较体积是否相等的运算符。因此，我们采用了之前定义的相等运算符。从 `Ex13_03` 的输出中，你将看到编译器确实使用 `==` 运算符来评估 `theBox != box`，而不是 `<=>` 运算符；否则输出中就不会包含“`Box 3x1x4 不等于 Box 2x3x2`”这一行（两个 `Box` 的体积相同，都是 `12`）。

**提示**

你当然也可以创建 `==` 运算符的重载，用于将你的类的对象与其他类型的值进行比较。同样，每种类型只需一个重载即可，因为编译器会在需要时为你交换 `==` 和 `!=` 表达式中的操作数顺序。

（我们将在本章末尾的练习中要求你完成一个相关示例。）

**注意**

标准库的 `<utility>` 模块在 `std::rel_ops` 命名空间中提供了一组运算符模板，这些模板根据类型 `T` 的 `<` 和 `==` 运算符，为任何类型 `T` 定义运算符 `<=`、`>`、`>=` 和 `!=`。不过，这个解决方案存在不少缺陷，不应再继续使用。

## 默认比较运算符

与早期版本的 C++ 相比，最多只需实现两个比较运算符已是巨大的进步。然而，即使只定义两个运算符，也很快就会变成一项枯燥、重复的苦差事。更糟糕的是：这是一项容易出错、枯燥且重复的苦差事。以你在 `Ex13_03` 中为 `Box` 类编写的 `==` 运算符为例（此处将其移出类定义以便说明）：

```cpp
bool Box::operator==(const Box& otherBox) const
{
    return m_length == otherBox.m_length
        && m_width  == otherBox.m_width
        && m_height == otherBox.m_height;
}
```

现在想象一下，如果 `Box` 还有十几个成员变量。或者你需要为十几个类定义相同的运算符。是不是既枯燥又重复？再想象一下，几个月后你向 `Box` 类添加了一个成员变量。你有多容易忘记更新这个 `==` 运算符？请相信我们：我们已经在遗留代码中遇到过许多过时的比较运算符（以及由它们引起的一些细微错误！）。

幸好，我们认识一个真正擅长批量生成重复代码的家伙：我们忠实的老朋友——C++20 编译器。而且他根本不觉得这很枯燥。你只需礼貌地请求，他就会愉快地为你生成（更重要的是，永久维护！）你的比较运算符。所需的语法与你用于默认构造函数的语法类似（参见第 12 章）：

```cpp
bool Box::operator==(const Box& otherBox) const = default;
```

当然，你可以（并且通常会）直接在类内部将这些运算符设为默认。在这种情况下，你需要省略 `Box::` 前缀。一个默认的 `==` 运算符会按照成员变量的声明顺序比较所有成员变量——就像你最初为 `Box` 编写的 `==` 运算符一样。因此，对于 `Box` 类，将 `==` 运算符设为默认效果完美。你可以在 `Ex13_03A` 中找到按此思路简化的 `Box` 类。

> **警告**
>
> 如果 `MyClass` 的所有成员变量都没有可访问且未被删除的 `==` 运算符，那么为 `MyClass` 默认化 `==` 将导致一个隐式删除的 `==` 运算符。也就是说，`= default` 此时的效果等同于添加 `= delete`（有关此语法，另请参见第 12 章）。

虽然原则上你可以默认化所有七个比较运算符（`==`、`!=`、`<=>`、`<`、`>`、`<=` 和 `>=`），但通常只需默认化 `<=>` 和/或 `==` 就足够了。因此，通常情况下，你永远不需要默认化其他五个运算符中的任何一个。^(³⁸) 现在让我们来看看如何默认化 `<=>` 运算符。例如，为了进一步减小 `Ex13_03A` 中 `Box` 类的大小，你可以像这样默认化其 `<=>` 运算符（当然，也可以直接在类定义内部进行）：

```cpp
std::partial_ordering Box::operator<=>(const Box& otherBox) const = default;
```

事实上，你甚至可以进一步减少输入，在此处使用 `auto` 作为返回类型（另请参见第 8 章）。编译器随后会根据类的成员变量的 `<=>` 运算符来推导返回类型。由于 `Box` 类的所有三个成员变量都是 `double` 类型，编译器对于以下定义确实会推导出 `std::partial_ordering`：

```cpp
auto Box::operator<=>(const Box& otherBox) const = default;
```

> **提示**
>
> 每当你默认化 `<=>` 运算符时，编译器也会添加一个默认的 `==` 运算符。因此，如果所有比较运算符的默认行为都符合你的要求，你只需默认化一个运算符函数即可：`<=>`。简单又轻松！

那么，默认的 `<=>` 运算符究竟做了什么呢？自然，`Box` 的默认 `<=>` 运算符不会根据 `volume()` 来比较盒子。等到编译器能自行判断 `Box` 应该按体积比较的那一天，也就是我们该赶紧去关闭天网的时候了。不，实际上，这个默认的 `<=>` 运算符执行的是所谓的*按成员字典序比较*。换句话说，它会按照成员变量的声明顺序，使用它们各自的 `<=>` 运算符，逐一比较左右操作数的所有对应成员变量。一旦发现一对不相等的变量，就会返回它们的比较结果。

为了澄清这一点，对于 `Box` 类，生成的 `<=>` 函数等价于以下代码：

```cpp
std::partial_ordering Box::operator<=>(const Box& otherBox) const
{
    // 关于 'if (initialization; condition)' 语法，请参见第 4 章
    if (std::partial_ordering order = (m_length <=> otherBox.m_length); std::is_neq(order))
        return order;
    if (std::partial_ordering order = (m_width <=> otherBox.m_width); std::is_neq(order))
        return order;
    return m_height <=> otherBox.m_height; // 即使两个高度相等也返回...
}
```

这显然已经是一大段代码了。因此，如果按成员字典序比较适合你的需求，那么编译器能为你生成（并维护！）这段代码，真是一大幸事。然而，对于我们的 `Box` 类，我们不会使用默认的 `<=>` 运算符；我们将坚持使用基于体积的定义。原因是这个定义更符合我们目前在应用程序中使用 `Box` 的方式。^(³⁹)

> **注意**
>
> 如果 `MyClass` 的所有成员变量都没有一个可访问且未被删除的 `<=>` 运算符，那么 `auto MyClass::operator<=>(const MyClass&) const = default;` 将再次导致生成一个被删除的 `<=>` 运算符。如下文所述，这种情况下，你最好不要使用 `auto` 作为返回类型。

上述警告在当下尤其重要：因为三路比较运算符 `<=>` 是 C++20 的新特性，许多类类型尚不支持它。当然，所有基本类型以及标准库中的所有相关类型都已经支持。但用户自定义类型通常还不支持 `<=>`。

不过，也并非全是坏消息：幸运的是，许多遗留类型至少支持 `<` 和 `==` 运算符。而且幸运的是，C++20 编译器能够合成默认的 `<=>` 运算符，对于这些遗留类型的变量，它会使用它们的 `==` 和 `<` 运算符，而不是它们缺失的 `<=>` 运算符。你唯一需要做的就是通过指定默认 `<=>` 运算符应使用的比较类别来帮助编译器。也就是说，如果默认的 `<=>` 运算符要使用 `==` 和 `<` 来比较遗留类型的成员变量，你就不能使用 `auto` 作为返回类型；此时你必须显式指定 `std::partial_ordering`、`std::weak_ordering` 或 `std::strong_ordering` 作为返回类型。

关于比较运算符，我们想说的就是这些。总结如下：

> **提示**
>
> 要允许*在你自定义类的两个对象之间*进行任意和所有比较，你只需定义两个运算符：`<=>` 和 `==`。并且通常将它们定义为成员函数。此外，在许多情况下，这些运算符重载可以（*并且应该！*）被默认化，这样编译器就会为你生成（并*维护！*）它们。每当你默认化 `<=>` 运算符时——我们之前没提过——编译器也会添加一个默认的 `==` 运算符，除非你显式定义了一个。你甚至可以让编译器 `auto` 推导默认 `<=>` 运算符的返回类型，但这仅在所有成员变量都支持 `<=>` 时才能实现。否则，你应该显式指定 `std::partial_ordering`、`std::weak_ordering` 或 `std::strong_ordering`，以允许编译器基于类成员变量的 `<` 和 `==` 运算符来合成一个 `<=>` 运算符。
>
> 要允许*在你的类对象与某些其他类型的值之间*进行任意和所有比较，你同样只需重载 `<=>` 和/或 `==`。而且，你也不再需要为此使用非成员函数：C++20 编译器会在需要时方便地为你交换操作数的顺序。不过，不同类型之间的比较运算符永远不能被默认化。除非等到天网获得自我意识并接管控制权，那才有可能。

现在，我们该把注意力转向其他运算符了。我们从最常见的 `<<` 运算符重载家族开始，因为这将很快在后续示例中证明其用处。

## 重载输出流的 << 运算符

到目前为止，我们一直在定义特定的函数来将 `Box` 对象输出到 `std::cout`。例如，在本章中，我们定义了几个名为 `show()` 的函数，然后在如下语句中使用它们：

```cpp
show(box);
```

或者这样：

```cpp
show(theBox, " is greater than ", box);
```

现在我们知道了如何重载运算符；不过，我们可以通过重载输出流的 `<<` 运算符，让 `Box` 对象的输出语句感觉更自然。这样一来，我们就可以简单地这样写：

```cpp
std::cout << box;
```

以及这样：

```cpp
std::cout << theBox << " is greater than " << box;
```

但是，我们该如何重载这个 `<<` 运算符呢？在深入探讨之前，我们先回顾一下第二条语句具体是如何工作的。首先，我们添加括号来明确 `<<` 运算符的结合性：

```cpp
((std::cout << theBox) << " is greater than ") << box;
```

最内层的 `<<` 表达式会首先被求值。因此，以下写法是等价的：

```cpp
auto& something = (std::cout << theBox);
(something << " is greater than ") << box;
```

自然，这能工作的唯一方式是，`something`（即最内层表达式的结果）本身是一个流的引用。为了进一步说明，我们也可以使用 `operator<<()` 的函数调用表示法，如下所示：

```cpp
auto& stream1 = operator<<(std::cout, theBox);
(stream1 << " is greater than ") << box;
```

再经过几步类似的改写，我们可以详细列出编译器求值整个语句的每一步：

```cpp
auto& stream0 = std::cout;
auto& stream1 = operator<<(stream0, theBox);
auto& stream2 = operator<<(stream1, " is greater than ");
auto& stream3 = operator<<(stream2, box);
```

虽然这相当冗长，但它清楚地说明了我们想要表达的观点。这个特定的 `operator<<()` 重载接受两个参数：一个流对象的引用（左操作数）和要输出的实际值（右操作数）。然后它返回一个新的流引用，该引用可以传递给链中的下一个 `operator<<()` 调用。这就是我们在第 12 章中称之为*方法链*的一个例子。

一旦你理解了这一点，解读为 `Box` 对象重载此运算符的函数定义就应该很直接了：

```cpp
std::ostream& operator<<(std::ostream& stream, const Box& box)
{
    stream << std::format("Box({:.1f}, {:.1f}, {:.1f})",
        box.getLength(), box.getWidth(), box.getHeight());
    return stream;
}
```

第一个参数将左操作数标识为一个 `std::ostream` 对象，第二个参数将右操作数指定为一个 `Box` 对象。标准输出流 `cout` 的类型是 `std::ostream`。当然，我们不能将运算符函数添加到 `std::ostream` 的定义中，因此必须将其定义为非成员函数。由于 `Box` 对象的尺寸是公开可访问的，我们不需要使用友元声明。返回值是，并且始终应该是，与运算符左操作数所引用的同一个流对象的引用。

> **注意**
>
> 我们使用了 `std::format()` 来控制 `Box` 三个维度格式化的宽度。这样做是因为你对这个函数最熟悉。当然，你也可以在这里使用 `std::setw()` 和 `std::fixed` 流操纵器（简要介绍见第 2 章）。

与此相关的是：你实际上也可以扩展 `<format>` 框架，以允许诸如 `std::format("我的新盒子，{:.1f}，太棒了！", box)` 这样的表达式。也就是说，你可以让 `std::format()` 知道如何格式化你自己类 `Box` 的对象，并支持诸如 `.1f` 这样的格式化选项。但由于这涉及到特化一个类模板，我们将其留给你在第 17 章的练习中自行解决（别担心，我们会给你一些提示……）。

为了测试我们的 `<<` 运算符，你可以将其定义添加到 `Ex13_03A` 的 `box` 模块中（别忘了从模块中 `export` 该函数）。然后在 `Ex13_03A` 的 `main()` 函数中，你可以将诸如 `show(theBox, " 大于 ", box)` 这样的表达式替换为使用 `<<` 运算符的等价表达式：

```cpp
std::cout << theBox << " is greater than " << box << std::endl;
```

你可以在 `Ex13_04` 中找到最终的程序。

> **注意**
>
> 标准库流类的 `<<` 和 `>>` 运算符是重载运算符不必总是与内置运算符等价的主要例子——回想一下，内置的 `<<` 和 `>>` 运算符执行的是整数的按位移位！另一个很好的例子是使用 `+` 和 `+=` 运算符连接字符串的惯例，你已经在 `std::string` 对象上反复使用过它。直到现在你可能都没有过多思考这些表达式如何以及为何能工作，这恰恰证明了，如果使用得当，重载运算符可以带来非常自然的编码体验。

# 重载算术运算符

我们将通过探讨如何为 `Box` 类重载加法运算符，来解释如何重载算术运算符。这是一个有趣的例子，因为加法是一种涉及创建并返回新对象的二元运算。这个新对象将是其两个操作数 `Box` 对象的“和”（你可以自行定义其含义）。

两个 `Box` 对象的“和”可能意味着什么？我们可以考虑几种可能性，但由于盒子的主要用途是盛放物品，因此其容积能力是首要关注点。所以，我们可以合理地假设两个盒子的和是一个能够同时容纳这两个盒子的新盒子。基于这个假设，我们将两个 `Box` 对象的和定义为一个足够大、能够容纳这两个原始盒子（一个叠放在另一个之上）的 `Box` 对象。这与该类可能用于包装的概念是一致的，因为将多个 `Box` 对象相加会得到一个能够容纳所有这些对象的 `Box` 对象。

你可以通过如下简单方式实现加法运算符。新对象的 `m_length` 成员将是参与求和的两个对象的 `m_length` 成员中的较大者，`m_width` 成员也以类似方式确定。如果 `m_height` 成员是两个操作数的 `m_height` 成员之和，那么生成的 `Box` 对象就能容纳这两个 `Box` 对象。通过修改构造函数，我们将确保对象的 `m_length` 成员始终大于或等于 `m_width` 成员。

图 13-2 展示了将两个 `Box` 对象相加后产生的 `Box` 对象。由于此加法的结果是一个新的 `Box` 对象，因此实现加法的函数必须返回一个 `Box` 对象。如果重载 `+` 运算符的函数是一个成员函数，那么在 `Box` 类定义中该函数的声明可以如下所示：

![../images/326945_6_En_13_Chapter/326945_6_En_13_Fig2_HTML.png](img/326945_6_En_13_Fig2_HTML.png)

图 13-2. 两个 Box 对象相加得到的结果对象

```
Box operator+(const Box& aBox) const;       // 两个 Box 对象相加
```

`aBox` 参数是 `const` 的，因为该函数不会修改作为右操作数的实参。它是一个 `const` 引用，以避免不必要的右操作数复制。该函数本身被指定为 `const`，因为它不会改变左操作数。`Box.cppm` 中该成员函数的定义如下：

```cpp
// 用于两个 Box 对象相加的运算符函数
Box Box::operator+(const Box& aBox) const
{
// 新对象具有更大的长度和宽度，以及高度之和
return Box{ std::max(m_length, aBox.m_length),
std::max(m_width, aBox.m_width),
m_height + aBox.m_height };
}
```

按照算术运算符的惯例，会创建一个局部 `Box` 对象，并将其*副本*返回给调用程序。当然，由于这是一个新对象，绝不能通过引用返回它。盒子的尺寸使用 `std::max()` 计算，该函数简单地返回两个给定参数中的最大值。它由 `<algorithm>` 模块中的一个函数模板实例化而来。此模板适用于任何支持 `operator<()` 的参数类型。当然，也存在一个类似的 `std::min()` 函数模板用于计算两个表达式的最小值。

我们可以通过一个示例来了解加法运算符的工作原理。我们将再次从 `Ex13_04` 中的 `box` 模块开始：

```cpp
// Box.cppm
export module box;
import ;
import ;
import ;    // 用于 std::partial_ordering
import ;  // 用于 min() 和 max() 函数模板
export class Box
{
public:
Box() = default;       // 默认构造函数
Box(double length, double width, double height)
: m_length{ std::max(length,width) }
, m_width { std::min(length,width) }
, m_height{ height }
{}
double volume() const; // 计算体积的函数
// 访问器
double getLength() const { return m_length; }
double getWidth() const  { return m_width; }
double getHeight() const { return m_height; }
// 为比较运算符提供完整支持的函数
std::partial_ordering operator(const Box& aBox) const;
std::partial_ordering operator(double value) const;
bool operator==(const Box& aBox) const = default;
Box operator+(const Box& aBox) const;   // 两个 Box 对象相加的函数
private:
double m_length {1.0};
double m_width {1.0};
double m_height {1.0};
};
// ... 包含以下定义
//      - Ex13_03A 中的 operator() 成员函数
//      - Ex13_04 中的 operator<<() 非成员函数
//      - 新的 operator+() 成员函数
```

第一个重要的区别是第二个构造函数，它使用 `std::min()` 和 `max()` 来确保 `Box` 的长度始终大于其宽度。第二个区别当然是增加了 `operator+()` 的声明。

以下是尝试运行的代码：

```cpp
// Ex13_05.cpp
// 使用 Box 对象的加法运算符
import ;
import ;
import ;
import ;       // 用于随机数生成
import ;   // 用于 std::bind()
import box;
auto createUniformPseudoRandomNumberGenerator(double max)
{
std::random_device seeder;      // 用于获取种子的真随机数生成器（较慢）
std::default_random_engine generator{seeder()};    // 高效的伪随机生成器
std::uniform_real_distribution distribution{1.0, max}; // 在 [1, max) 区间内生成
return std::bind(distribution, generator);         // ... 将它们绑定在一起！
}
int main()
{
const double limit {99};       // Box 尺寸的上限
auto random { createUniformPseudoRandomNumberGenerator(limit) };
const size_t boxCount {20}; // 要创建的 Box 对象数量
std::vector boxes;     // Box 对象的向量
// 创建 20 个 Box 对象
for (size_t i {}; i < boxCount; ++i)
boxes.push_back(Box{ random(), random(), random() });
size_t first {};            // 第一对中第一个 Box 对象的索引
size_t second {1};          // 第一对中第二个 Box 对象的索引
double minVolume {(boxes[first] + boxes[second]).volume()};
for (size_t i {}; i < boxCount - 1; ++i)
{
for (size_t j {i + 1}; j < boxCount; j++)
{
if (boxes[i] + boxes[j] < minVolume)
{
first = i;
second = j;
minVolume = (boxes[i] + boxes[j]).volume();
}
}
}
std::cout << "体积之和最小的两个盒子是 "
<< boxes[first] << " 和 " << boxes[second] << '\n';
std::cout << std::format("第一个盒子的体积是 {:.1f}\n",
boxes[first].volume());
std::cout << std::format("第二个盒子的体积是 {:.1f}\n",
boxes[second].volume());
std::cout << "这两个盒子的和是 " << (boxes[first] + boxes[second]) << '\n';
std::cout << std::format("和的体积是 {:.1f}", minVolume) << std::endl;
}
```

我们得到了以下输出：

```
体积之和最小的两个盒子是 Box(39.8, 4.9, 17.0) 和 Box(24.7, 8.8, 25.6)
第一个盒子的体积是 3341.7
第二个盒子的体积是 5586.6
这两个盒子的和是 Box(39.8, 8.8, 42.6)
和的体积是 14964.9
```

每次运行程序时，你可能会得到不同的结果。有关 `createUniformPseudoRandomNumberGenerator()` 函数的解释，请参阅第 12 章。

`main()` 函数生成一个包含 20 个 `Box` 对象的 `vector`，这些对象的尺寸在 1 到 99 之间随机。然后，嵌套的 `for` 循环测试所有可能的 `Box` 对象对，以找到组合后体积最小的那一对。内层循环中的 `if` 语句使用 `operator+()` 成员函数生成一个 `Box` 对象，该对象是当前这对对象之和。接着，（隐式地）使用 `operator<=>()` 成员函数将生成的 `Box` 对象与 `minVolume` 的值进行比较（请记住：编译器本质上会将 `boxes[i] + boxes[j] < minVolume` 重写为 `std::is_lt(boxes[i] + boxes[j] <=> minVolume)`）。输出结果显示一切正常。我们建议你为运算符函数和 `Box` 构造函数添加检测代码，以便观察它们被调用的时机和频率。

当然，你可以在更复杂的表达式中使用重载的加法运算符来对 `Box` 对象求和。例如，你可以这样写：

```cpp
Box box4 {box1 + box2 + box3};
```

这会调用 `operator+()` 成员函数两次，创建一个代表这三个对象之和的 `Box` 对象，然后将其传递给 `Box` 类的复制构造函数来创建 `box4`。结果是得到一个 `Box` 对象 `box4`，它可以容纳其他三个相互堆叠的 `Box` 对象。

## 基于另一个运算符实现一个运算符

事物总是相互关联的。如果你为一个类实现了加法运算符，就不可避免地会让人期望 `+=` 运算符也能工作。如果你打算同时实现这两个运算符，值得注意的是，你可以非常经济地基于 `+=` 来实现 `+`。

首先，我们将为 `Box` 类定义 `+=`。因为涉及赋值，按照惯例，该运算符函数应返回一个引用：

```cpp
// 重载的 += 运算符
Box& Box::operator+=(const Box& aBox)
{
// 新对象具有更大的长度和宽度，以及高度之和
m_length = std::max(m_length, aBox.m_length);
m_width  = std::max(m_width, aBox.m_width);
m_height += aBox.m_height;
return *this;
}
```

这很直接。你只需根据 `Box` 对象加法的定义，通过添加右操作数来修改左操作数（即 `*this`）。现在，你可以使用 `operator+=()` 来实现 `operator+()`，因此 `operator+()` 的定义简化为如下形式：

```cpp
// 用于相加两个 Box 对象的函数
Box Box::operator+(const Box& aBox) const
{
Box copy{*this};
copy += aBox;
return copy;
}
```

函数体的第一行调用复制构造函数，创建左操作数的一个副本用于加法。然后调用 `operator+=()` 函数，将右操作数对象 `aBox` 添加到新的 `Box` 对象中。最后返回这个对象。

复合赋值运算符返回 `this` 引用的惯例，其动机在于它能够支持诸如以下语句——即在更大的表达式中使用赋值表达式结果的语句。为了便于实现这一点，大多数修改其左操作数的运算符，按照惯例要么返回 `this` 的引用，要么（如果作为非成员函数实现）返回第一个参数的引用。你在 `<<` 流运算符中已经看到了这种用法，并且在讨论递增和递减运算符的重载时还会再次遇到。

`Ex13_06` 包含一个 `box` 模块，该模块源自 `Ex13_05` 中的模块，但加法运算符是按照本节描述的方式实现的。有了这个新的 `Box` 定义，你可以轻松修改 `Ex13_05` 的 `main()` 函数，并尝试新的 `+=` 运算符。例如，在 `Ex13_06.cpp` 中，我们是这样做的：

```cpp
int main()
{
// 像之前在 Ex13_05 中一样生成 boxCount 个随机 Box 对象...
Box sum{0, 0, 0};              // 从一个空的 Box 开始
for (const auto& box : boxes)  // 然后添加所有随机生成的 Box 对象
sum += box;
std::cout << "The sum of {} random boxes is {:.1f}", boxCount, sum) << std::endl;
}
```

提示：始终基于相应的算术赋值运算符 *op=*`()` 来实现二元算术运算符 *op*`()`。

## 成员函数与非成员函数

`Ex13_05` 和 `Ex13_06` 都将 `operator+()` 定义为 `Box` 类的成员函数。然而，你也可以很容易地将这个加法运算实现为非成员函数。以下是此类函数的原型：

```cpp
Box operator+(const Box& aBox, const Box& bBox);
```

因为 `Box` 对象的尺寸可以通过 `public` 成员函数访问，所以不需要 `friend` 声明。但即使成员变量的值不可访问，你仍然可以将该运算符定义为 `friend` 函数，这就引出了一个问题：这些选项中哪一个最好？成员函数？非成员函数？还是 `friend` 函数？

在你所有的选项中，`friend` 函数通常被认为是最不可取的。虽然并非总有可行的替代方案，但 `friend` 声明会破坏数据隐藏，因此应尽可能避免。

然而，在成员函数和非友元非成员函数之间进行选择，并不总是那么明确。运算符函数是类功能的基础，因此我们更倾向于将它们实现为类成员。这使得这些运算成为类型不可分割的一部分，从而将其置于封装的核心位置。因此，你的默认选项可能应该是将运算符重载定义为成员函数。但至少有两种情况，你应该将它们实现为非成员函数。

首先，在某些情况下，你别无选择，只能将它们实现为非成员函数，即使这意味着你必须求助于 `friend` 函数。这些情况包括二元运算符的重载，其中第一个参数要么是基本类型，要么是与你当前编写的类不同的类型。我们已经看到了这两类例子：

```cpp
bool operator<(double value, const Box& box);         // double 不能有成员
ostream& operator<<(ostream& stream, const Box& box); // 不能添加 ostream 成员
```

注意：一旦某个运算符的一个重载需要是非成员函数，为了保持一致性，你可能会决定将所有其他重载也变成非成员函数。例如，假设你为 `Box` 类定义了一个乘法运算符（留作练习）：

```cpp
bool operator*(double, const Box&); // 必须是非成员函数
bool operator*(const Box&, double); // 对称情况，通常为了保持一致性而这样做
```

这两个重载中只有第一个真正需要是非成员函数。C++20 编译器只会尝试为运算符 `<`、`>`, `<=`, `>=`, `==`, `!=` 和 `<=>` 交换操作数顺序（参见前文）。因此，要为任何其他二元运算符（如 `+`、`-`、`*`、`/`、`%`、`|` 和 `&`）获得混合类型支持，你仍然需要至少一个非成员函数。不过，将另一个操作数顺序的函数也变成非成员函数，可以让你在源代码中将这些声明很好地分组在一起。

但还有一个原因可能让你有时更倾向于非成员函数而非成员函数，那就是当你希望二元运算符的左操作数发生隐式转换时。我们将在下一小节讨论这种情况。

### 运算符函数与隐式转换

正如本章及前几章所述，允许从 `double` 隐式转换为 `Box` 并非良策。因为此类转换会导致不良结果，所以 `Box` 对应的单参数构造函数应声明为 `explicit`。但并非所有单参数构造函数都如此。例如，你在第 12 章练习中编写的 `Integer` 类就是一个很好的例子。其核心定义如下：

```cpp
class Integer
{
public:
Integer(int value = 0) : m_value{value} {}
int getValue() const { return m_value; }
void setValue(int value) { m_value = value; }
private:
int m_value;
};
```

对于这个类，允许隐式转换并无害处。主要原因在于 `Integer` 对象与 `int` 的相似度远高于 `Box` 与 `double` 的相似度。其他无害（且便捷！）的隐式转换示例还包括字符串字面量到 `std::string` 对象，或 `T` 值到 `std::optional<T>` 对象的转换。

对于允许隐式转换的类，重载运算符作为成员函数的一般准则通常会发生变化。以 `Integer` 类为例，你自然希望为 `Integer` 对象提供二元算术运算符，例如 `operator+()`。当然，你也希望它们能处理 `Integer + int` 和 `int + Integer` 形式的加法。显然，你可以像为 `Box` 的 `+` 运算符那样定义三个运算符函数——两个成员函数和一个非成员函数。但还有一种更简便的方法：只需定义一个非成员运算符函数，如下所示：

```cpp
Integer operator+(const Integer& one, const Integer& other)
{
    return one.getValue() + other.getValue();
}
```

将此函数与 `Integer` 的简单类定义一起放入 `integer` 模块中。再为 `-`、`*`、`/` 和 `%` 添加类似的函数。由于 `int` 值会隐式转换为 `Integer` 对象，这五个运算符函数就足以让以下测试程序正常运行。如果不依赖隐式转换，你需要至少 15 个函数定义才能覆盖所有可能性！

```cpp
// Ex13_07.cpp
// 隐式转换减少了运算符函数的数量
import ;
import integer;
int main()
{
    const Integer i{1};
    const Integer j{2};
    const auto result = (i * 2 + 4 / j - 1) % j;
    std::cout << result.getValue() << std::endl;
}
```

之所以需要使用非成员函数来允许任一操作数的隐式转换，是因为编译器永远不会对成员函数的左操作数执行转换。也就是说，如果你将 `operator/()` 定义为成员函数，那么像 `4 / j` 这样的表达式将无法编译。

提示：运算符重载应主要实现为成员函数。仅当无法使用成员函数，或希望为第一个操作数启用隐式转换时，才使用非成员函数。

## 重载一元运算符

到目前为止，我们只看到了重载二元运算符的示例。但当然，你也可以重载一元运算符。为了便于说明，假设对箱子（`Box`）的一个常见操作是“旋转”，即交换其宽度和长度。如果这个操作确实频繁使用，你可能会考虑为其引入一个运算符。由于旋转只涉及单个 `Box`——不需要额外的操作数——你必须从可用的一元运算符中选择一个。可行的候选有 `+`、`-`、`~`、`!`、`&` 和 `*`。其中，`operator~()` 似乎是个不错的选择。与二元运算符一样，一元运算符既可以定义为成员函数，也可以定义为普通函数。再次以 `Ex13_04` 中的 `Box` 类为例，前一种可能性如下所示：

```cpp
class Box
{
public:
    // 构造函数
    Box(double l, double w, double h) : m_length{l}, m_width{w}, m_height{h} {}
    Box operator~() const
    {
        return Box{m_width, m_length, m_height}; // 交换宽度和长度
    }
    // Box 类的其余部分与之前相同...
};
```

按照惯例，`operator~()` 返回一个新对象，就像我们看到的那些不修改左操作数的二元算术运算符一样。将 `Box` 的“旋转”运算符定义为非成员函数现在也应该很容易：

```cpp
Box operator~(const Box& box)
{
    return Box{ box.getWidth(), box.getLength(), box.getHeight() };
}
```

有了这些运算符重载中的任何一个，你就可以编写如下代码：

```cpp
Box someBox{ 1, 2, 3 };
std::cout << ~someBox << std::endl;
```

你可以在 `Ex13_08` 中找到这个示例。如果运行该程序，你将得到以下结果：

```
Box(2.0, 1.0, 3.0)
```

注意：可以说，这个运算符重载违反了本章前面提出的关键准则。虽然它显然能生成非常紧凑的代码，但并不一定能产生自然、可读的代码。如果不查看类定义，你的任何程序员同事都很难猜到表达式 `~someBox` 的作用。因此，除非 `~someBox` 这种写法在包装和箱子领域是普遍惯例，否则你最好在此处定义一个普通函数，例如 `rotate()` 或 `getRotatedBox()`。

## 重载自增和自减运算符

`++` 和 `--` 运算符为类中实现它们的函数带来了一个新问题，因为它们的行为取决于它们是位于操作数的前面还是后面。每个运算符需要两个函数：一个用于前缀形式，另一个用于后缀形式。这两个运算符的后缀形式是通过一个类型为 `int` 的虚拟参数来与前缀形式区分的。该参数仅用于区分这两种情况，除此之外并无他用。为任意类 `MyClass` 重载 `++` 的函数声明如下：

```cpp
class MyClass
{
public:
    MyClass& operator++();          // 重载的前缀自增运算符
    const MyClass operator++(int);  // 重载的后缀自增运算符
    // MyClass 类的其余定义...
};
```

前缀形式的返回类型通常需要是对当前对象（即 `*this`）的引用，且该对象已执行了自增操作。以下是 `Box` 类前缀形式的一种实现方式：

```cpp
Box& Box::operator++()   // 前缀 ++ 运算符
{
    ++m_length;
    ++m_width;
    ++m_height;
    return *this;
}
```

这段代码只是将每个维度都加一，然后返回当前对象。

对于运算符的后缀形式，你应该在修改原始对象*之前*创建它的一个副本；然后在对对象执行自增操作后，返回原始对象的*副本*。以下是 `Box` 类的实现方式：

```cpp
const Box Box::operator++(int)  // 后缀 ++ 运算符
{
    auto copy{*this};  // 创建当前对象的副本
    ++(*this);         // 使用前缀运算符自增当前对象...
    return copy;       // 返回未自增的副本
}
```

实际上，上述函数体可用于通过其前缀形式来实现任何后缀自增运算符。虽然可选，但后缀运算符的返回值有时会声明为 `const`，以防止诸如 `theObject++++` 这样的表达式通过编译。这类表达式既不优雅，又令人困惑，并且与运算符的正常行为不一致。如果你不将返回类型声明为 `const`，则可能允许这种用法。

提示：始终通过前缀自增运算符 `operator++()` 来实现后缀自增运算符 `operator++(int)`。

在线下载中的 `Ex13_09` 示例包含一个小型测试程序，该程序将前缀和后缀的自增与自减运算符添加到 `Ex13_04` 的 `Box` 类中，然后在以下 `main()` 函数中对它们进行简单测试：

```cpp
int main()
{
    Box theBox {3.0, 1.0, 3.0};
    std::cout << "我们的测试 Box 是 " << theBox << std::endl;
    std::cout << "后缀自增求值结果为原始对象: "
              << theBox++ << std::endl;
    std::cout << "后缀自增之后: " << theBox << std::endl;
    std::cout << "前缀自减求值结果为自减后的对象: "
              << --theBox << std::endl;
    std::cout << "前缀自减之后: " << theBox << std::endl;
}
```

该测试程序的输出如下：

```
Our test Box is Box(3.0, 1.0, 3.0)
Postfix increment evaluates to the original object: Box(3.0, 1.0, 3.0)
After postfix increment: Box(4.0, 2.0, 4.0)
Prefix decrement evaluates to the decremented object: Box(3.0, 1.0, 3.0)
After prefix decrement: Box(3.0, 1.0, 3.0)
```

注意：自增或自减运算符的后缀形式返回的值应始终是原始对象在自增或自减之前的副本；前缀形式返回的值应始终是对当前（即已自增或自减）对象的引用。原因在于，这正是相应的内置运算符对基本类型的处理方式。

# 重载下标运算符

下标运算符 `[]` 为某些类提供了非常有趣的可能性。显然，此运算符主要针对从一组可以解释为数组的对象中选择一个，但这些对象可以包含在许多不同的容器中的任何一个中。你可以重载下标运算符来访问稀疏数组（其中许多元素为空）、关联数组甚至链表的元素。数据甚至可能存储在文件中，你可以使用下标运算符来隐藏文件输入输出操作的复杂性。

来自 `Ex12_17` 的 `Truckload` 类是一个可以支持下标运算符的类示例。`Truckload` 对象包含一组有序的对象，因此下标运算符可以提供一种通过索引值访问这些对象的方法。索引 `0` 将返回列表中的第一个对象，索引 `1` 将返回第二个，依此类推。下标运算符的内部实现将负责遍历列表以找到所需的对象。

## 基本实现

`Truckload` 类的 `operator[]()` 函数需要接受一个索引值作为参数，该索引值表示列表中的位置，并返回指向该位置 `Box` 对象的指针。`TruckLoad` 类中该成员函数的声明如下：

```cpp
class Truckload
{
public:
// 类的其余部分与之前相同...
SharedBox operator[](size_t index) const;   // 重载的下标运算符
// ...
};
```

你可以像这样实现该函数：

```cpp
SharedBox Truckload::operator[](size_t index) const
{
size_t count {};             // 包裹计数
for (Package* package{m_head}; package; package = package->m_next)
{
if (count++ == index)      // 是否到达索引位置？
return package->m_box;   // 如果是，则返回指向 Box 的指针
}
return nullptr;
}
```

`for` 循环遍历列表，每次迭代时递增 `count`。当 `count` 的值与 `index` 相同时，循环已到达索引 `index` 处的 `Package` 对象，因此返回该 `Package` 对象中指向 `Box` 对象的智能指针。如果遍历了整个列表而 `count` 仍未达到 `index` 的值，则 `index` 必定超出范围，因此返回 `nullptr`。让我们通过尝试另一个示例来看看这在实践中效果如何。

此示例将使用任何包含 `operator<<()` 的 `Box` 类，这使得将 `Box` 输出到 `std::cout` 更加容易。我们还可以移除 `Truckload` 的 `listBoxes()` 成员，并为 `Truckload` 对象添加一个重载的 `<<` 运算符用于输出到流，类似于 `Box` 类。如果你使用为练习 12-6 创建的 `Truckload` 类（其中包含一个嵌套的 `Iterator` 类），则无需 `friend` 声明即可实现此运算符函数。其定义如下：

```cpp
std::ostream& operator<<(std::ostream& stream, const Truckload& load)
{
size_t count {};
auto iterator = load.getIterator();
for (auto box = iterator.getFirstBox(); box; box = iterator.getNextBox())
{
std::cout << *box << ' ';
if (!(++count % 4)) std::cout << std::endl;
}
if (count % 4) std::cout << std::endl;
return stream;
}
```

你可以用此函数替换旧 `Truckload` 类的 `listBoxes()` 成员函数。代码与 `listBoxes()` 代码类似，区别在于现在只使用公有函数，而不是直接处理列表中的 `Package`。该函数使用了 `Box` 类的 `operator<<()` 函数。现在输出一个 `Truckload` 对象将非常简单——只需使用 `<<` 将其写入 `cout`。

如果你将数组下标运算符和流输出运算符都添加到 `Truckload` 类中，则可以使用以下程序来练习这些新运算符：

```cpp
// Ex13_10.cpp
// 使用下标运算符
import ;
import ;
import ;       // 用于随机数生成
import ;   // 用于 std::bind()
import truckload;
// 在此处添加 Ex13_05 中的 createUniformPseudoRandomNumberGenerator() 函数。
int main()
{
const double limit {99.0};    // Box 尺寸的上限
auto random = createUniformPseudoRandomNumberGenerator(limit);
Truckload load;
const size_t boxCount {16};   // 要创建的 Box 对象数量
// 创建 boxCount 个 Box 对象
for (size_t i {}; i (random(), random(), random()));
std::cout volume() > maxVolume)
{
maxIndex = i;
maxVolume = load[i]->volume();
}
++i;
}
std::cout << "\n 最大的盒子是: ";
std::cout << *load[maxIndex] << std::endl;
load.removeBox(load[maxIndex]);
std::cout << "\n 删除最大的盒子后，Truckload 包含:\n";
std::cout << load;
}
```

运行此示例时，它产生了以下输出：

```
The boxes in the Truckload are:
Box(47.7,20.3,38.5) Box(68.3,35.4,63.3) Box(10.1,81.2,4.1) Box(32.2,71.6,88.4)
Box(44.6,87.2,10.0) Box(73.3,78.2,18.7) Box(25.9,70.0,51.6) Box(42.7,49.8,71.9)
Box(35.0,82.5,74.9) Box(46.3,46.3,89.9) Box(77.0,88.5,82.1) Box(77.7,59.3,96.8)
Box(26.2,32.2,18.0) Box(58.5,75.0,21.5) Box(42.3,13.6,71.6) Box(31.3,13.6,94.4)
最大的盒子是: Box(77.0,88.5,82.1)
删除最大的盒子后，Truckload 包含:
Box(47.7,20.3,38.5) Box(68.3,35.4,63.3) Box(10.1,81.2,4.1) Box(32.2,71.6,88.4)
Box(44.6,87.2,10.0) Box(73.3,78.2,18.7) Box(25.9,70.0,51.6) Box(42.7,49.8,71.9)
Box(35.0,82.5,74.9) Box(46.3,46.3,89.9) Box(77.7,59.3,96.8) Box(26.2,32.2,18.0)
Box(58.5,75.0,21.5) Box(42.3,13.6,71.6) Box(31.3,13.6,94.4)
```

`main()` 函数现在使用下标运算符从 `Truckload` 对象访问指向 `Box` 对象的指针。从输出中可以看出，下标运算符工作正常，查找并删除最大 `Box` 对象的结果也是正确的。现在，将 `Truckload` 和 `Box` 对象输出到标准输出流的方式与基本类型相同。

> **警告**
> 对于 `Truckload` 对象，下标运算符掩盖了一个效率极低的过程。因为很容易忘记每次使用下标运算符都涉及至少从链表头部开始遍历一部分，所以在生产代码中添加此运算符之前应三思。特别是当 `Truckload` 对象包含大量 `Box` 时，使用此运算符可能会对性能造成灾难性影响。正因如此，标准库的作者决定不给它们的链表类模板 `std::list<>` 和 `std::forward_list<>` 添加任何下标运算符。重载下标运算符最好保留给那些可以通过高效的元素检索机制来支持的情况。

为了解决 `Truckload` 数组下标运算符的这个性能问题，你应该要么省略它，要么将 `Truckload::Package` 的链表替换为 `std::vector<SharedBox>`。我们最初使用链表仅仅是为了教学目的。在实际应用中，你可能永远不应该使用链表。`std::vector<>` 几乎总是更好的选择。我们将把实现此版本 `Truckload` 的工作推迟到第 20 章的练习中。

## 修改重载下标运算符的结果

你可能会遇到想要重载下标运算符并使用其返回的对象的情况，例如，将其放在赋值操作的左侧或对其调用函数。使用当前在 `Truckload` 类中实现的 `operator[]()`，如果你编写以下任一语句，程序可以编译但无法正确工作：

```cpp
load[0] = load[1];
load[2].reset();
```

这些语句可以编译并执行，但不会影响链表中的元素。你期望的是链表中的第一个指针被第二个指针替换，第三个指针被重置为 null，但这并没有发生。问题出在 `operator[]()` 的返回值上。该函数返回一个智能指针对象的*临时副本*，该副本指向与链表中原始指针相同的 `Box` 对象，但*是一个不同的指针*。每次你在赋值左侧使用 `load[0]` 时，你都会得到链表中第一个指针的一个*不同*副本。这两个语句都会执行，但只是更改了链表中指针的*副本*，而这些副本很快就会消失。

这就是为什么下标运算符通常返回数据结构内部值的引用，而不是该值的副本。然而，对于 `Truckload` 类这样做会带来一个重大挑战。你不能再从 `Truckload` 类的 `operator[]()` 中返回 `nullptr`，因为你不能返回对 `nullptr` 的引用。显然，在这种情况下你也绝不能返回对局部对象的引用。你需要设计另一种方法来处理无效索引。最简单的解决方案是返回一个不指向任何内容且永久存储在全局内存中某处的 `SharedBox` 对象。

你可以通过将以下声明添加到类的 `private` 部分，将 `SharedBox` 对象定义为 `Truckload` 类的静态成员：

```cpp
static SharedBox nullBox {};   // 指向 nullptr 的指针
```

现在我们可以将下标运算符的定义更改为：

```cpp
SharedBox& Truckload::operator[](size_t index)
{
size_t count {};            // 包计数
for (Package* package{m_head}; package; package = package->m_next)
{
if (count++ == index)     // 是否到达索引位置？
return package->m_box;  // 如果是，则返回指向 Box 的指针
}
return nullBox;
}
```

现在它返回对指针的引用，并且该成员函数不再是 `const`。以下是 `Ex13_10` 的一个扩展，用于在赋值左侧尝试下标运算符。我们只是简单地扩展了 `Ex13_10` 中的 `main()`，以展示遍历 `Truckload` 链表中的元素仍然有效：

```cpp
int main()
{
// 此处为 Ex13_10 中 main() 的所有代码...
load[0] = load[1];        // 将第二个元素复制到第一个
std::cout (*load[2] + *load[3]);
std::cout << "\n 将第二个元素设为指向第三个加第四个元素之和的指针后，"
"链表包含:\n";
std::cout << load;
}
```

你可以在 `Ex13_11.cpp` 中找到完整的程序。输出的第一部分与之前的示例类似，之后输出如下：

```
将第二个元素复制到第一个后，链表包含:
Box(85.5,33.0,56.9) Box(85.5,33.0,56.9) Box(78.3,5.4,13.9) Box(69.1,31.6,78.1)
Box(41.6,30.0,14.8) Box(23.8,22.1,97.8) Box(97.8,33.4,74.0) Box(88.4,8.3,65.7)
Box(19.8,13.7,14.6) Box(77.6,72.1,35.0) Box(87.7,51.6,15.4) Box(90.5,3.5,8.3)
Box(65.6,29.6,91.7) Box(88.8,16.5,73.7) Box(64.3,2.7,30.7) Box(69.9,51.5,85.9)
Box(29.0,20.5,76.4) Box(72.8,19.2,49.1) Box(59.9,56.3,8.9)
将第二个元素设为指向第三个加第四个元素之和的指针后，链表包含:
Box(85.5,33.0,56.9) Box(78.3,31.6,92.0) Box(78.3,5.4,13.9) Box(69.1,31.6,78.1)
Box(41.6,30.0,14.8) Box(23.8,22.1,97.8) Box(97.8,33.4,74.0) Box(88.4,8.3,65.7)
Box(19.8,13.7,14.6) Box(77.6,72.1,35.0) Box(87.7,51.6,15.4) Box(90.5,3.5,8.3)
Box(65.6,29.6,91.7) Box(88.8,16.5,73.7) Box(64.3,2.7,30.7) Box(69.9,51.5,85.9)
Box(29.0,20.5,76.4) Box(72.8,19.2,49.1) Box(59.9,56.3,8.9)
```

新输出的第一个代码块显示，前两个元素指向同一个 `Box` 对象，因此赋值操作符合预期。第二个代码块则是对 `Truckload` 对象中第二个元素赋新值的结果；新值是一个指向由第三个和第四个 `Box` 对象相加所得 `Box` 对象的指针。输出显示第二个元素指向一个由后续两个对象相加而成的新对象。为了更清晰地说明实际过程，执行此操作的语句等价于以下代码：

```cpp
load.operator[](1).operator=(
std::make_shared(load.operator[](2)->operator+(*load.operator[](3))));
```

这样清楚多了，不是吗？

> **警告**
> 本节中我们为处理下标运算符的无效索引而采用的略显笨拙的变通方法——返回一个特殊“空对象”的非常量引用——存在一个关键缺陷。或许你已经能猜到是什么了？提示：如果提供了无效索引，`operator[]()` 函数会返回 `nullBox` 的*非常量引用*。没错。这个引用是 `const` 的，意味着无法阻止调用者修改 `nullBox`。通常，允许用户修改通过运算符访问的对象正是我们的设计目标。但对于特殊的 `nullBox` 对象，这暴露了一个严重风险。它允许粗心的调用者将非空值赋给 `nullBox` 指针，这实际上会严重破坏下标运算符的功能！以下示例说明了可能出现的错误情况：

```cpp
Truckload load(std::make_shared(1, 2, 3));  // 创建包含单个箱子的负载
...
load[10] = std::make_shared(6, 6, 6);       // 糟糕：给 nullBox 赋值...
...
auto secondBox = load[100];                      // 访问不存在的箱子...
if (secondBox)                                   // nullBox 不再是空值！
{
std::cout volume() << std::endl; // 输出 216 (6*6*6)
}
```

如本例所示，一次对不存在的第 11 个元素的意外赋值会导致意外且不良的行为。现在 `Truckload` 在索引 `100` 处似乎有一个尺寸为 `{6, 6, 6}` 的箱子。（注意，这甚至会一次性破坏所有 `Truckload` 对象的下标运算符。因为 `nullBox` 是 `Truckload` 的静态成员，它在类的所有对象之间共享。）

由于这个危险的漏洞，你绝不应在实际程序中使用我们在此处采用的技术。在第 16 章中，你将学习一种更合适的机制来处理无效函数参数：异常。异常允许你从函数返回，而无需编造一个返回值。

# 函数对象

**函数对象**或**仿函数**是重载了函数调用运算符`()`的类的对象。函数对象可以作为参数传递，从而提供了一种传递函数的强大方式。我们将在第 19 章中深入探讨此主题。这里我们仅快速展示如何重载函数调用运算符，并通过一个基本示例让你初步了解函数对象的工作原理。

假设我们定义一个`ComputeVolume`类，如下所示：

```cpp
class ComputeVolume
{
public:
    double operator()(double x, double y, double z) const { return x * y * z; }
};
```

类中的函数调用运算符看起来像是个印刷错误。它是`operator()()`。但有了这个运算符重载，你就可以使用`ComputeVolume`对象来计算体积：

```cpp
ComputeVolume computeVolume;                      // 创建一个仿函数
double roomVolume { computeVolume(16, 12, 8.5) }; // 房间体积（立方英尺）
```

`computeVolume`对象代表一个函数，一个可以通过其函数调用运算符调用的函数。`roomVolume`的花括号初始化器中的值是对`computeVolume`对象调用`operator()()`的结果，因此该表达式等价于`computeVolume.operator()(16, 12, 8.5)`。由于函数调用运算符通常不会修改仿函数对象的任何成员变量，因此它们通常被定义为`const`成员函数。

当然，你可以在一个类中定义多个`operator()()`函数的重载：

```cpp
class ComputeVolume
{
public:
    double operator()(double x, double y, double z) const { return x*y*z; }
    double operator()(const Box& box) const { return box.volume(); }
};
```

现在，`ComputeVolume`对象也可以返回`Box`对象的体积：

```cpp
Box box{1.0, 2.0, 3.0};
std::cout << "箱子的体积是 " << computeVolume(box) << std::endl;
```

当然，这个示例还远不能让你信服函数对象的实用性。但如果我们告诉你，你之前已经遇到过一些非常有用的函数对象了呢？还记得`createUniformPseudoRandomNumberGenerator()`吗？该函数创建并使用了至少四个不同的函数对象。随机设备、伪随机数生成器、均匀分布以及`std::bind()`的结果——所有这些对象都代表一个函数。例如，伪随机数生成器代表一个每次调用时返回不同数字的函数。为了实现这一点，该对象在其成员变量中存储了某些数据。这些数据首先基于给定的种子值（理想情况下来自真正的随机源）进行初始化，然后在每次生成新数字时更新（以便为生成下一个数字做好准备）。使用普通函数无法实现这一点，因为普通函数无法存储数据。普通函数最多只能使用全局或静态变量，但这些通常不够用（尤其是在多线程应用程序中）。你需要一个函数对象来实现这一点！

如果你仍然不相信将可调用函数表示为对象是一个强大的概念，或者这一切仍然有点抽象，我们建议你参考第 19 章和第 20 章。在第 19 章中，你将全面了解函数对象（特别是 lambda 表达式）的多功能性；在第 20 章中，你将看到它们与标准库算法和容器结合使用时有多么强大。

**注意**
与大多数运算符不同，函数调用运算符必须作为成员函数重载。它们不能定义为普通函数。函数调用运算符也是唯一一个可以拥有任意数量参数且可以具有默认参数的运算符。

# 重载类型转换

你可以定义一个运算符函数作为类成员，用于将类类型转换为其他类型。转换的目标类型可以是基本类型，也可以是类类型。对于任意类`MyClass`的对象，其转换运算符函数的形式如下：

```cpp
class MyClass
{
public:
    operator OtherType() const;      // 从 MyClass 转换为 OtherType
    // MyClass 类的其余定义...
};
```

`OtherType`是转换的目标类型。请注意，这里没有指定返回类型，因为目标类型始终隐含在函数名中，因此该函数必须返回一个`OtherType`对象。

例如，你可能希望定义一个从`Box`类型到`double`类型的转换。出于应用方面的考虑，你可以决定此转换的结果是`Box`对象的体积。你可以按如下方式定义：

```cpp
class Box
{
public:
    operator double() const { return volume(); }
    // Box 类的其余定义...
};
```

那么，当你编写以下代码时，就会调用这个运算符函数：

```cpp
Box box {1.0, 2.0, 3.0};
double boxVolume{ box };     // 调用转换运算符
```

这会导致编译器插入一个隐式转换。你也可以使用以下语句显式调用该运算符函数：

```cpp
double total { 10.0 + static_cast<double>(box) };
```

你可以通过在类中将其指定为`explicit`来防止隐式调用转换运算符函数。在`Box`类中，你可以（并且很可能应该）这样写：

```cpp
explicit operator double() const { return volume(); }
```

现在，编译器将不会使用这个成员进行到`double`类型的隐式转换。

**注意**
与大多数运算符不同，转换运算符**必须**作为成员函数进行重载。它们不能定义为普通函数。它们也是唯一在`operator`关键字之前没有返回类型的运算符（相反，返回类型位于关键字**之后**）。

## 转换中的潜在歧义

当你为一个类实现转换运算符时，可能会产生歧义，从而导致编译器错误。你已经知道，构造函数也可以有效地实现转换——从`Type1`类型到`Type2`类型的转换可以通过在`Type2`类中包含一个具有如下声明的构造函数来实现：

```cpp
Type2(const Type1& theObject);  // 将 Type1 转换为 Type2 的构造函数
```

这可能会与`Type1`类中的这个转换运算符发生冲突：

```cpp
operator Type2() const;         // 从类型 Type1 转换为 Type2
```

当需要隐式转换时，编译器将无法决定使用哪个构造函数或转换运算符函数。要消除歧义，请将其中一个或两个成员声明为`explicit`。

# 重载赋值运算符

你已经遇到过几个例子，其中一个非基本类型的对象似乎被另一个对象通过赋值运算符覆盖，如下所示：

```cpp
Box oneBox{1, 2, 3};
Box otherBox{4, 5, 6};
...
oneBox = otherBox;
...
std::cout << oneBox.volume() << std::endl;    // 输出 120 (= 4 x 5 x 6)
```

但这究竟是如何工作的呢？你又如何为自己的类支持这种操作呢？

你知道编译器（有时）会隐式生成默认构造函数、复制构造函数和析构函数。不过，这并非编译器提供的全部功能。与默认复制构造函数类似，编译器也会生成一个默认的**复制赋值运算符**。对于`Box`，该运算符具有以下原型：

```cpp
class Box
{
public:
    ...
    Box& operator=(const Box& rightHandSide);
    ...
};
```

与默认复制构造函数一样，默认复制赋值运算符只是逐个复制类的所有成员变量（按照它们在类定义中声明的顺序）。你可以通过提供用户定义的赋值运算符来覆盖此默认行为，我们接下来将讨论这一点。

**注意**
赋值运算符不能定义为普通函数。它是唯一必须始终作为类成员函数进行重载的二元运算符。

## 实现拷贝赋值运算符

默认赋值运算符会将赋值号右侧对象的成员复制给左侧同类型对象的成员。对于`Box`类来说，这种默认行为完全没问题。但并非所有类都适用。考虑一个简单的`Message`类，出于某种不明智的原因，它使用了在自由存储区分配的普通 C 风格字符串。这个类的朴素定义可能如下所示：

```cpp
#include <cstring>    // 用于 std::strlen() 和 std::strcpy()
class Message
{
public:
    explicit Message(const char* text = "")
    : m_text(new char[std::strlen(text) + 1]) // 注意：包含空字符！
    {
        std::strcpy(m_text, text);       // 注意顺序：strcpy(目标地址, 源地址)！
    }
    ~Message() { delete[] m_text; }
    const char* getText() const { return m_text; }
private:
    char* m_text;
};
```

构造函数使用了 C 标准库的两个函数：`std::strlen()`和`std::strcpy()`。前者返回以空字符结尾的字符串的长度（**不**包含结尾的空字符！），而后者将一个以空字符结尾的字符串复制到另一个字符串（**包含**结尾的空字符）。

**注意**
请注意使用 C 风格字符串是多么容易出错。例如，在成员初始化列表中忘记给`strlen(text)`加`1`，那么`strcpy()`就会愉快地在新分配数组的边界之外写入一个字符。一旦发生这种情况，一切皆有可能。你的程序可能大部分时间继续正常运行；也可能偶尔崩溃；或者极少数情况下行为完全怪异。调试愉快！

你是不是开始更加欣赏`std::string`类了？但事实就是如此，`Message`类使用了 C 风格字符串，而不是`std::string`。出于某种原因……

你可以编写以下代码来调用`Message`的（默认）拷贝赋值运算符：

```cpp
Message message;
Message beware {"Careful"};
message = beware;              // 调用赋值运算符
```

这段代码可以编译并运行。但现在思考一下，在执行最后一条语句时，`Message`类的默认赋值运算符究竟做了什么。它将`beware`中的`m_text`成员复制给了`message`对象的`m_text`成员。然而，这个成员只是一个原始指针变量，因此赋值之后，我们得到了两个不同的`Message`对象，它们的`m_text`指针指向同一块内存位置。一旦这两个`Message`对象离开作用域，两个对象的析构函数就会对同一块内存位置执行`delete[]`！我们无法预知第二次`delete[]`的结果。不过，一个可能的结果是程序崩溃。

因此，很明显，对于自行管理动态分配内存的类来说，默认赋值运算符是行不通的。所以你别无选择，只能为`Message`重新定义赋值运算符。（当然，除了改用`std::string`。但你不能。出于某种原因……）

赋值运算符应返回一个引用，因此在`Message`类中，它看起来像这样：

```cpp
Message& operator=(const Message& message);    // 赋值运算符
```

参数应为`const`引用，返回类型应为非`const`引用。由于赋值运算符的代码只是将右操作数的成员数据复制到左操作数的成员，你可能会疑惑为什么它必须返回一个引用——甚至为什么需要返回任何东西。考虑一下赋值运算符在实际中是如何使用的。在常规用法中，你可以这样写：

```cpp
message1 = message2 = message3;
```

这是三个相同类型的对象，因此这条语句使`message1`和`message2`成为`message3`的副本。由于赋值运算符是右结合的，这等价于以下写法：

```cpp
message1 = (message2 = message3);
```

执行最右侧赋值的结果显然是左侧赋值的右操作数，因此你确实需要返回一些东西。用`operator=()`的术语来说，这条语句等价于：

```cpp
message1.operator=(message2.operator=(message3));
```

你之前已经多次见过这种写法。这被称为方法链！从`operator=()`返回的任何内容都可能成为另一个`operator=()`调用的参数。`operator=()`的参数是一个对象引用，因此该运算符函数必须返回左操作数，即`this`指向的对象。此外，为了避免不必要地复制返回的对象，返回类型必须是引用。

以下是`Message`赋值运算符定义的第一个合理尝试：

```cpp
Message& operator=(const Message& message)
{
    delete[] m_text;                                    // 删除之前的字符数组
    m_text = new char[std::strlen(message.m_text) + 1]; // 用新数组替换它
    std::strcpy(m_text, message.m_text);                // 复制文本（注意顺序！）
    return *this;                                       // 返回左操作数
}
```

`this`指针包含左操作数的地址，因此返回`*this`就返回了该对象。这个函数看起来没问题，似乎也能工作。在几乎所有情况下，它确实工作得很好。然而，还有一个严重的问题。假设有人这样写：

```cpp
message1 = message1;
```

有人显式写出这种代码的可能性非常低，但自赋值可能间接发生。在`operator=()`函数内部，`message`和`*this`都指向同一个对象——在我们人为的例子中就是`message1`。详细说明这条语句具体做了什么会很有启发。也就是说，执行`message1 = message1`的效果就像执行了以下代码：

```cpp
delete[] message1.m_text;
message1.m_text = new char[std::strlen(message1.m_text) + 1]; // 读取已回收的内存！
std::strcpy(message1.m_text, message1.m_text);            // 复制未初始化的内存！
```

因此，这条语句的结果是，你首先对`message1`的`m_text`数组执行了`delete[]`，然后`std::strlen()`试图从同一个数组中读取数据。由于`m_text`现在指向已回收的自由存储区内存，这很可能导致致命错误。但即使我们设法安全地通过了这条语句，即使`strlen()`神奇地成功获取了正确的字符串长度（真的无法预测`strlen()`在这里会返回什么），即使这样，我们也没有脱离险境。或者更准确地说，即使这样，自赋值仍然会严重出错。在第二条语句之后，`message1.m_text`现在指向一个全新的数组，其中充满了任意数量的完全随机、未初始化的字符。而这些完全随机的字符可能包含也可能不包含空字符。你能看出第三条语句可能走向何方吗？

长话短说：使用我们有缺陷的赋值运算符，对`Message`进行自赋值要么导致崩溃，要么导致`m_text`数组充满不确定数量的随机字符。这两种结果都不令人愉快。我们邀请你亲自尝试一下，看看会发生什么。

最简单、最安全的解决方案是在拷贝赋值运算符中始终首先检查左右操作数是否相同。因此，惯用的拷贝赋值运算符如下所示：

```cpp
Message& operator=(const Message& message)
{
    if (&message != this)
    {
        // 像之前一样执行操作...
    }
    return *this;     // 返回左操作数
}
```

这样你就始终安全了。如果`this`现在包含参数对象的地址，函数什么都不做，直接返回同一个对象。因此：

**提示**
一个典型的用户自定义拷贝赋值运算符应首先检查自赋值。若忘记此步骤，在意外将对象赋值给自身时可能导致致命错误。

若在`Message`类定义中添加此运算符，以下代码将展示其工作方式：

```cpp
// Ex13_12.cpp
// 定义拷贝赋值运算符
import message;

int main()
{
    Message beware {"Careful"};
    Message warning;
    warning = beware;    // 调用赋值运算符
    std::cout << "After assignment beware is: " << beware.getText() << std::endl;
    std::cout << "After assignment warning is: " << warning.getText() << std::endl;
}
```

输出将证明一切正常，程序不会崩溃！

**注意**

对于你实现的每个自定义拷贝赋值运算符，通常也应实现自定义拷贝构造函数，反之亦然。例如，对于 `Message` 类，我们现已修复拷贝赋值，但拷贝构造仍会导致两个消息指向同一字符串（从而崩溃）：

```
Message warning;
warning = beware;         // 安全，使用正确的自定义拷贝赋值运算符
Message danger{ beware }; // 危险，危险！使用了不正确的默认拷贝构造函数！
```

因此，每当你实现自定义拷贝成员时（通常不应这样做；参见第 18 章），务必同时实现两者——即始终同时实现拷贝构造函数和拷贝赋值运算符。

`Ex13_12A` 包含 `Ex13_12` 的增强版本，其中添加了正确的拷贝构造函数。

注意：你将在第 17 章遇到另一个用户自定义拷贝赋值运算符的示例，届时你将处理一个更大的示例：一个管理动态分配内存数组的类似 `vector` 的类。基于该示例，我们还将介绍一种实现正确、安全赋值运算符的标准且更优的技术：即所谓的`拷贝并交换惯用法`。本质上，这种 C++ 编程模式要求始终基于拷贝构造函数和 `swap()` 函数来重新设计拷贝赋值运算符。

## 拷贝赋值与拷贝构造

拷贝赋值运算符的调用场景与拷贝构造函数不同。以下代码片段说明了这一点：

```
Message beware {"Careful"};
Message warning;
warning = beware;                // 调用赋值运算符
Message otherWarning{warning};   // 调用拷贝构造函数
```

在第三行，你*赋值*一个新值给一个已构造的对象。这意味着使用了*赋值*运算符。然而在最后一行，你*构造*了一个全新的对象作为另一个对象的副本。因此这是通过拷贝*构造函数*完成的。如果不使用统一初始化语法，这种差异并不总是那么明显。将最后一行重写为以下形式也是合法的：

```
Message otherWarning = warning;  // 仍然调用拷贝构造函数
```

程序员有时会错误地认为这种形式等同于对隐式默认构造的 `Message` 对象进行拷贝赋值。但事实并非如此。尽管这条语句包含等号，编译器仍会在此处使用拷贝构造函数，而非赋值。赋值运算符仅在给先前已构造的现有对象赋值时才会发挥作用。

## 删除拷贝赋值运算符

与拷贝构造函数类似，你可能并不总是希望编译器为你的类生成过于积极的赋值运算符。这可能有多种原因。例如，单例和享元等经典设计模式依赖于不可复制的对象。你可以在专业文献中了解这些内容。另一个显而易见的原因当然是编译器生成的运算符会行为异常，就像我们的 `Message` 类那样。有缺陷的复制总不如禁止复制。你可以按如下方式创建一个对象不可复制的 `Message` 类：

```
class Message
{
public:
explicit Message(const char* text = "");
~Message() { delete[] m_text; }
Message(const Message&) = delete;
Message& operator=(const Message&) = delete;
const char* getText() const { return *m_text; }
private:
const char* m_text;
};
```

如果你将这个新的 `Message` 类插入 `Ex13_12A`，你会注意到 `Message` 对象确实无法再被复制。当然，在删除拷贝成员时，与实现自定义版本时的建议相同：

提示：为防止复制，务必同时删除两个拷贝成员。仅删除拷贝构造函数或仅删除拷贝赋值运算符通常不是好主意。

## 赋值不同类型

你不仅限于重载赋值运算符来复制相同类型的对象。你可以为一个类提供多个重载版本的赋值运算符。额外版本可以具有与类类型不同的参数类型，因此它们实际上是类型转换。事实上，你甚至已经见过对象被赋值为不同类型的值：

```
std::string s{"Happiness is an inside job."};
...
s = "Don't assign anyone else that much power over your life."; // 赋值 const char[]
```

在结束本章关于运算符重载的内容时，我们确信你能自行实现此类赋值运算符。只需记住，按照惯例，任何赋值运算符都应返回对 `*this` 的引用！

## 本章小结

在本章中，你学习了如何添加函数，使自定义数据类型的对象能够与基本运算符协同工作。你需要在特定类中实现哪些内容完全由你决定。你需要决定每个类应提供的功能的性质和范围。始终牢记，你正在定义一种数据类型——一个连贯的实体——并且该类需要反映其性质和特征。你还应确保重载运算符的实现不会与该运算符在其标准形式下的行为相冲突。

本章要点包括：

*   你可以在一个类中重载任意数量的运算符，以提供特定于类的行为。这样做应仅为了使代码更易于阅读和编写。
*   重载运算符应尽可能模仿其内置对应版本的行为。此规则的常见例外是标准库流的 `<<` 和 `>>` 运算符，以及用于连接字符串的 `+` 运算符。
*   运算符函数可以定义为类的成员函数或全局运算符函数。应尽可能使用成员函数。仅在没有其他方法或希望对第一个操作数进行隐式转换时，才应求助于全局运算符函数。
*   对于定义为类成员函数的一元运算符，操作数是该类对象。对于定义为全局运算符函数的一元运算符，操作数是函数参数。
*   对于声明为类成员的二元运算符函数，左操作数是该类对象，右操作数是函数参数。对于由全局运算符函数定义的二元运算符，第一个参数指定左操作数，第二个参数指定右操作数。
*   如果重载了运算符 `==` 和 `<=>`，你将自动获得运算符 `!=`、`<`、`>`、`<=` 和 `>=`。在许多情况下，你甚至可以让编译器为你生成代码。
*   实现 `+=` 运算符重载的函数可用于实现 `+` 函数。这对于所有 `op=` 运算符都成立。
*   要重载递增或递减运算符，你需要两个函数来分别提供运算符的前缀和后缀形式。实现后缀运算符的函数有一个额外的 `int` 类型参数，该参数仅用于将该函数与前缀版本区分开来。
*   为了支持自定义类型转换，你可以在转换运算符或转换构造函数与赋值运算符的组合之间进行选择。

## 练习题

以下练习让你能够尝试应用本章所学内容。如果遇到困难，请回顾本章内容寻求帮助。如果之后仍然无法解决，你可以从 Apress 网站（[`www.apress.com/book/download.html`](http://www.apress.com/book/download.html)）下载解决方案，但这应该是最后的手段。

*   **练习 13-1。** 在 `Ex13_05` 的 `Box` 类中定义一个运算符函数，该函数允许 `Box` 对象后乘一个数值，以生成一个高度为原对象 `n` 倍的新对象。这应适用于整数和小数倍数。演示你的运算符函数按预期工作。
*   **练习 13-2。** 定义一个运算符函数，该函数允许 `Box` 对象前乘一个数值，以产生与练习 13-1 中运算符相同的结果。演示此运算符有效。
*   **练习 13-3。** 重新审视你对练习 13-2 的解决方案。如果它和我们的示例解决方案类似，那么它包含两个二元算术运算符：一个用于相加两个 `Box`，另一个重载运算符用于将 `Box` 乘以数字。还记得我们说过在运算符重载的世界里，一件事总是会引出另一件事吗？虽然相减 `Box` 效果不佳，但如果你有乘以整数的运算符，你肯定也想要除以整数的运算符吧？此外，每个二元算术运算符 `op()` 都会对相应的复合赋值运算符 `op=()` 产生期望。确保使用规范模式实现所有请求的运算符！
*   **练习 13-4。** 如果我们允许 `my_box <= 6.0` 和 `6.0 <= my_box`，那么为什么不允许 `my_box == 6.0` 和 `6.0 != my_box` 呢？你需要多少个运算符函数来实现这一点？扩展 `Ex13_04` 的 `Box` 类，并测试你最新的运算符。
*   **练习 13-5。** 创建必要的运算符，使得 `Box` 对象能够用于如下 `if` 语句中：
    ```
    if (my_box) ...
    if (!my_other_box) ...
    ```
    如果 `Box` 的体积非零，则其等价于 `true`；如果其体积为零，则 `Box` 应求值为 `false`。创建一个小的测试程序，证明你的运算符按预期工作。
*   **练习 13-6。** 在练习 13-5 中，我们引导你使用两个运算符的解决方案：一个类型转换运算符和一个一元 `!` 运算符。请相信我们，这不是故意的。当我们最初创建这个练习时，我们仍然认为那是正确的解决方案。但事实证明，你实际上只需要其中一个。此外，这一点不太明显，在惯用用法中，此运算符被声明为 `explicit`，以避免在不希望的地方隐式转换为 `bool` 类型。值得庆幸的是，在 `if` 语句内部或 `!` 之后，到 `bool` 的转换总是隐式执行的，即使转换运算符被标记为 `explicit`。简化你对练习 13-5 的解决方案，并确信到 `bool` 的转换按预期工作。
*   **练习 13-7。** 实现一个名为 `Rational` 的类，它表示一个有理数。有理数可以表示为两个整数的商或分数 `n / d`，即整数分子 `n` 和非零、正整数的分母 `d`。不过，不必担心强制要求分母非零。这不是练习的重点。务必创建一个允许将有理数流式输出到 `std::cout` 的运算符。除此之外，你可以自由选择添加多少运算符以及添加哪些运算符。你可以创建运算符来支持两个 `Rational` 数之间以及 `Rational` 数与整数之间的乘法、加法、减法、除法和比较。你可以创建运算符来对 `Rational` 数取负、递增或递减。那么转换为 `float` 或 `double` 呢？实际上，你可以为 `Rational` 定义大量的运算符。我们示例解决方案中的 `Rational` 类支持超过 20 个不同的运算符，其中许多针对多种类型进行了重载。也许你能为你的 `Rational` 类想出更多有理（指合理的）运算符？不要忘记创建一个程序来测试你的运算符是否真的有效。
*   **练习 13-8。** 创建你自己的伪随机数生成器函数对象，该对象生成 0 到 100 之间的整数值，并用它替换 `Ex13_06` 中的 `createUniformPseudoRandomIntGenerator()` 函数。为了获得适当的伪随机性，你当然仍应使用 `std::random_device` 函数对象来为你的生成器设置种子。提示：在第 12 章中，我们为你提供了一个简单的数学公式，你可以用它来实现此目的。
*   **练习 13-9。** 再看一眼 `Ex13_11` 中的 `Truckload` 类。是不是缺少了一个运算符？该类有两个名为 `m_head` 和 `m_tail` 的原始指针。默认的拷贝赋值运算符会对这两个原始指针做什么？修复 `Truckload` 类的赋值操作，并修改 `main()` 函数以测试你新编写的运算符。自赋值能正常工作吗？

脚注 1   2   3   4   5   6