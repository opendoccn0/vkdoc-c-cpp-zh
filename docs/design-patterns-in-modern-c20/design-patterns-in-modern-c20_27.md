# 24. 访问者

一旦你有了一个类型层次结构，除非你能访问源代码，否则不可能向层次结构中的每个成员添加一个函数。这是一个需要一些预先规划的问题，并催生了访问者模式。

这里有一个简单的例子：假设你已经解析了一个由 `double` 值和加法运算符组成的数学表达式（当然，是使用解释器模式！），例如：

```
(1.0 + (2.0 + 3.0))
```

这个表达式可以表示为类似于下面的层次结构：

```
struct Expression
{
// 这里什么都没有（暂时）
};
struct DoubleExpression : Expression
{
double value;
explicit DoubleExpression(const double value)
: value{value} {}
};
struct AdditionExpression : Expression
{
Expression *left, *right;
AdditionExpression(Expression* const left, Expression* const right)
: left{left}, right{right} {}
~AdditionExpression()
{
delete left; delete right;
}
};
```

给定这个对象层次结构，假设你想向不同的 `Expression` 继承者添加一些行为（目前我们只有两个，但这个数字可以增长）。你会怎么做？

## 侵入式访问者

我们将从最直接的方法开始，这种方法违反了开闭原则。本质上，我们将跳入我们已经写好的代码，并修改 `Expression` 接口（以及相关的每个派生类）：

```
struct Expression
{
virtual void print(ostringstream& oss) = 0;
};
```

除了违反开闭原则，这种修改还依赖于一个假设，即你确实能够访问层次结构的源代码——这并非总是有保证的。但总得有个开始，对吧？所以通过这个改变，我们需要在 `DoubleExpression`（这很简单，所以我在这里省略了）以及 `AdditionExpression` 中实现 `print()`：

```
struct AdditionExpression : Expression
{
Expression *left, *right;
...
void print(ostringstream& oss) override
{
oss print(oss);
oss print(oss);
oss << ")";
}
};
```

哦，这很有趣！我们正在多态地、递归地在子表达式上调用 `print()`。太棒了，让我们测试一下：

```
auto e = new AdditionExpression{
new DoubleExpression{1},
new AdditionExpression{
new DoubleExpression{2},
new DoubleExpression{3}
}
};
ostringstream oss;
e->print(oss);
cout << oss.str() << endl; // 打印 (1+(2+3))
```

嗯，这很简单。但现在想象一下，你的层次结构中有十个类（顺便说一句，在现实场景中这并不罕见），你需要添加一些新的 `eval()` 操作。那就需要在十个不同的类中进行十次修改。但开闭原则并不是真正的问题。

真正的问题是单一职责原则。你看，像打印这样的问题是一个独立的关注点。与其声明每个表达式都应该打印自身，为什么不引入一个知道如何打印表达式的 `ExpressionPrinter` 呢？并且，稍后，你可以引入一个知道如何执行实际计算的 `ExpressionEvaluator`。所有这些都不会以任何方式影响 `Expression` 层次结构。

## 反射式打印机

既然我们已经决定创建一个*独立的*打印机组件，让我们去掉 `print()` 成员函数（但当然保留基类）。这里有一个注意事项：你不能让 `Expression` 类为空。为什么？因为只有当你实际在其中拥有一些 `virtual` 内容时，你才能获得多态行为。所以，现在，让我们在其中放一个虚析构函数，这样就够了！

```
struct Expression
{
virtual ~Expression() = default;
};
```

现在让我们尝试实现一个 `ExpressionPrinter`。我们的第一反应可能是写出类似这样的代码：

```
struct ExpressionPrinter
{
void print(DoubleExpression *de, ostringstream& oss) const
{
oss value;
}
void print(AdditionExpression *ae, ostringstream& oss) const
{
oss left, oss);
oss right, oss);
oss << ")";
}
};
```

这段代码无法编译。C++ 知道，比如说，`ae->left` 是一个 `Expression`，但由于它不会在运行时检查类型（与各种动态类型语言不同），它不知道应该调用哪个 `print()` 的重载。太糟糕了！

这里能做什么呢？嗯，只有一件事——移除重载并在运行时检查类型：



```
struct ExpressionPrinter
{
void print(Expression *e)
{
if (auto de = dynamic_cast(e))
{
oss value;
}
else if (auto ae = dynamic_cast(e))
{
oss left, oss);
oss right, oss);
oss << ")";
}
}
string str() const { return oss.str(); }
private:
ostringstream oss;
};
```

上述代码实际上是一个可用的解决方案：

```
auto e = new AdditionExpression{
new DoubleExpression{ 1 },
new AdditionExpression{
new DoubleExpression{ 2 },
new DoubleExpression{ 3 }
}
};
ExpressionPrinter ep;
ep.print(e);
cout << ep.str() << endl; // 输出 "(1+(2+3))"
```

这种方法有一个相当显著的缺点：编译器不会检查你是否*确实*为层次结构中的每一个元素都实现了打印功能。^(³⁷) 当添加新元素时，你可以继续使用 `ExpressionPrinter` 而无需修改，但它会直接跳过任何新类型的元素。

同样重要的是要认识到，类型转换检查对顺序敏感：如果你有一个包含 `Parent` 和 `Child` 的层次结构，你需要先检查 `Child`，再检查 `Parent`；如果搞错了顺序，你将永远无法正确处理 `Child`。现在想象一个复杂的继承层次结构——你的 `visit()` 实现将与层次结构中的继承顺序紧密耦合。如果这个过程能自动完成就好了，但手动操作既容易出错又非常繁琐。

尽管如此，这种方法仍然提供了一个可行的解决方案。说真的，你完全可以就此止步，不再深入探索访问者模式：`dynamic_cast` 并*没有*那么昂贵，而且我认为许多开发者会记得在 `if` 语句中覆盖每一种对象类型。

## 什么是分发？

每当人们谈论访问者时，总会提到*分发*这个词。它是什么？简单来说，“分发”是一个确定调用哪个函数的问题——具体来说，就是需要多少条信息才能调用正确的函数。

这里有一个简单的例子：

```
struct Stuff {}
struct Foo : Stuff {}
struct Bar : Stuff {}
void func(Foo* foo) {}
void func(Bar* bar) {}
```

现在，如果我创建一个普通的 `Foo` 对象，用 `func()` 调用它不会有任何问题：

```
Foo *foo = new Foo;
func(foo); // 没问题
```

但如果我决定将其转换为基类指针，编译器将不知道调用哪个重载：

```
Stuff *stuff = new Foo;
func(stuff); // 糟糕！
// 我们是调用 foo(Foo*) 还是 foo(Bar*)？
```

现在，让我们从多态的角度来思考这个问题：有没有*任何*方法可以强制系统在不进行运行时（`dynamic_cast` 及类似）检查的情况下调用正确的重载？事实证明是有的。

你看，当你在一个 `Stuff` 对象上调用某个方法时，该调用*可以*是多态的（得益于虚函数表），并且可以被分发到必要的组件，而该组件又可以调用必要的重载。这被称为*双重分发*，因为：

1.  首先，你在实际对象上执行一个多态调用。
2.  在多态调用内部，你调用重载函数。由于在对象内部，`this` 具有精确的类型（例如，`Foo*` 或 `Bar*`），因此会触发正确的重载。

我的意思是：

```
struct Stuff {
virtual void call() = 0;
}
struct Foo : Stuff {
void call() override { func(this); }
}
struct Bar : Stuff {
void call() override { func(this); }
}
void func(Foo* foo) {}
void func(Bar* bar) {}
```

你能看出这里发生了什么吗？我们不能仅仅在 `Stuff` 中塞入一个通用的 `call()` 实现：不同的实现*必须*放在各自的类中，以便 `this` 指针具有合适的类型。

这种实现允许你编写以下代码：

```
Stuff *stuff = new Foo;
stuff->call(); // 实际上调用了 func(stuff);
```

## 经典访问者

访问者设计模式的“经典”实现使用了双重分发。关于访问者成员函数的命名有一些约定：

*   访问者的成员函数通常被称为 `visit()`。
*   在整个层次结构中实现的成员函数通常被称为 `accept()`。

我们现在可以丢弃 `Expression` 基类中的那个虚析构函数了，因为我们实际上有别的要放在那里——虚函数 `accept()`：

```
struct Expression
{
virtual void accept(ExpressionVisitor *visitor) = 0;
};
```

如你所见，我们的代码引用了一个名为 `ExpressionVisitor` 的（抽象）类，它可以作为各种访问者（如 `ExpressionPrinter`、`ExpressionEvaluator` 等）的基类。我在这里选择使用指针，但你也可以使用引用。

现在，`Expression` 的每一个继承者都*必须*以相同的方式实现 `accept()`，即：

```
void accept(ExpressionVisitor* visitor) override
{
visitor->visit(this);
}
```

另一方面，我们可以如下定义 `ExpressionVisitor`：

```
struct ExpressionVisitor
{
virtual void visit(DoubleExpression* de) = 0;
virtual void visit(AdditionExpression* ae) = 0;
};
```

注意，我们*必须*为所有对象定义重载；否则，在实现相应的 `accept()` 时会出现编译错误。我们现在可以继承这个类来定义我们的 `ExpressionPrinter`：

```
struct ExpressionPrinter : ExpressionVisitor
{
ostringstream oss;
string str() const { return oss.str(); }
void visit(DoubleExpression* de) override;
void visit(AdditionExpression* ae) override;
};
```

`visit()` 函数的实现应该相当明显，因为我们已经见过不止一次了，但我还是再展示一次：

```
void ExpressionPrinter::visit(AdditionExpression* ae)
{
oss left->accept(this);
oss right->accept(this);
oss << ")";
}
```

注意，现在的调用*发生在*子表达式本身之上，再次利用了双重分发。至于新的双重分发访问者的用法，如下所示：

```
void main()
{
auto e = new AdditionExpression{
// 和之前一样
};
ostringstream oss;
ExpressionPrinter ep;
ep.visit(e);
cout << ep.str(); // (1+(2+3))
}
```

### 实现另一个访问者

那么，这种方法有什么优点呢？优点是你只需要在整个层次结构中实现 `accept()` 成员*一次*。你永远不需要再触碰层次结构中的任何成员。例如，假设你现在想要一种评估表达式结果的方法。这很容易：

```
struct ExpressionEvaluator : ExpressionVisitor
{
double result;
void visit(DoubleExpression* de) override;
void visit(AdditionExpression* ae) override;
};
```

但需要记住的是，`visit()` 目前被声明为一个 `void` 方法，所以实现看起来可能有点奇怪：

```
void ExpressionEvaluator::visit(DoubleExpression* de)
{
result = de->value;
}
void ExpressionEvaluator::visit(AdditionExpression* ae)
{
ae->left->accept(this);
auto temp = result;
ae->right->accept(this);
result += temp;
}
```

我们处理 `AdditionExpression` 的方式是无法从 `accept()` 返回值的一个副产品，并且有点棘手。本质上，我们评估左部分并缓存该值。然后我们评估右部分（因此 `result` 被设置），然后将其增加我们缓存的值，从而产生总和。这代码并不直观！

尽管如此，它仍然可以正常工作：

```
auto e = new AdditionExpression{ /* 和之前一样 */ };
ExpressionPrinter printer;
ExpressionEvaluator evaluator;
printer.visit(e);
evaluator.visit(e);
cout << printer.str() << " = " << evaluator.result << endl;
// 输出 "(1+(2+3)) = 6"
```

并且，以同样的方式，你可以添加许多其他不同的访问者，遵守开闭原则（OCP）并在此过程中享受乐趣。图 24-1 展示了一个我们构建的不同结构的类图。

![../images/465539_2_En_24_Chapter/465539_2_En_24_Fig1_HTML.jpg](img/465539_2_En_24_Fig1_HTML.jpg)

图 24-1

经典访问者类图

## 无环访问者



现在是个好时机来提一下，访问者设计模式实际上有两种变体。它们是：

*   **循环访问者**，基于函数重载。由于层级结构（必须知道访问者的类型）和访问者（必须知道层级结构中*每一个*类）之间存在循环依赖，这种方法的使用仅限于不常更新的稳定层级结构。

*   **非循环访问者**，基于 RTTI。其优点是对被访问的层级结构没有限制，但正如你可能猜到的，这会带来性能影响。

实现非循环访问者的第一步是实际的访问者接口。我们不为层级结构中的每一种类型都定义一个 `visit()` 重载，而是尽可能让事情变得通用：

```
template <typename T>
struct Visitor
{
  virtual void visit(Visitable<T>& obj) = 0;
};
```

我们需要领域模型中的每个元素都能够接受这样一个访问者，但由于每个特化都是唯一的，我们引入了一个*标记接口*——一个除了虚析构函数外什么都没有的空类：

```
struct VisitorBase // 标记接口
{
  virtual ~VisitorBase() = default;
};
```

这个类是空的，但我们*会*将它作为参数，用于我们实际想要访问的任何对象的 `accept()` 方法中。现在，我们可以像下面这样重新定义之前的 `Expression` 类：

```
struct Expression
{
  virtual ~Expression() = default;
  virtual void accept(VisitorBase& obj)
  {
    using EV = Visitor<Expression>;
    if (auto ev = dynamic_cast<EV*>(&obj))
      ev->visit(*this);
  }
};
```

所以，新的 `accept()` 方法是这样工作的：我们接收一个 `VisitorBase`，然后尝试将其转换为 `Visitor<T>`，其中 `T` 是我们当前所在的类型。如果转换成功，说明该访问者知道如何访问我们的类型，于是我们调用它的 `visit()` 方法。如果转换失败，则什么也不做。理解为什么 `obj` 本身没有一个我们可以调用的 `visit()` 方法*至关重要*。如果有的话，就需要为每一个想要调用它的类型提供一个重载，而这正是引入循环依赖的原因。

不幸的是，这种 `accept()` 的实现需要添加到层级结构的每个成员中，并使用 `dynamic_cast` 来检查相应的类型。你可以尝试通过引入宏来简化这个过程，但这确实是你能做的唯一一件事——不可能引入某种 CRTP 并仍然使其全部正常工作（试试看——创建一个 `Visitable<TChild>`，看看会怎样）。

在我们的模型的其他部分实现了 `accept()` 之后，我们可以通过再次定义一个 `ExpressionPrinter` 来将所有内容整合在一起，但这次，它看起来如下：

```
struct ExpressionPrinter : VisitorBase,
                          Visitor<DoubleExpression>,
                          Visitor<AdditionExpression>
{
  void visit(DoubleExpression &obj) override;
  void visit(AdditionExpression &obj) override;
  string str() const { return oss.str(); }
private:
  ostringstream oss;
};
```

在这里，我们实现了 `VisitorBase` 标记接口，以及针对我们想要访问的每一个 `T` 的 `Visitor<T>`。如果我们省略了某个特定的类型 `T`（例如，假设我注释掉了 `Visitor<DoubleExpression>`），程序仍然会编译，并且相应的 `accept()` 调用（如果发生的话）将简单地作为空操作执行。

在前面的代码中，`visit()` 方法的实现与经典访问者实现中的几乎完全相同，结果也是如此。图 24-2 展示了我们构建的结构。

![../images/465539_2_En_24_Chapter/465539_2_En_24_Fig2_HTML.jpg](img/465539_2_En_24_Fig2_HTML.jpg)

图 24-2

非循环访问者类图

非循环访问者的一个缺点是到处使用 `dynamic_cast` 所带来的性能开销。经验证据表明，它比经典访问者慢大约 10 倍。为了降低性能开销，有一些 RTTI 的替代方案，例如各种 CTTI 库（如 Boost.TypeIndex），它们试图用编译时标签来装饰类，这些标签可用于类型比较。与 RTTI 相比，其性能优势通常非常显著。

## 变体与 **std::visit**

虽然与经典的访问者模式没有直接关系，但值得一提 `std::visit`，仅仅因为它的名字暗示了与访问者模式有关。本质上，`std::visit` 是一种访问变体类型中正确部分的方法。

这里有一个例子：假设你有一个地址，地址的一部分是一个名为 `house` 的字段。现在，房子可以只是一个数字（如“123 London Road”），也可以有一个名字，比如“Montefiore Castle”。所以你可以像下面这样定义变体：

```
variant<string, int> house;
// house = "Montefiore Castle";
house = 221;
```

两种赋值都是有效的。但是如果我们决定打印房子的名字或号码呢？为此，我们可以首先定义一个类型，该类型对变体内部的不同成员类型具有函数调用重载：

```
struct AddressPrinter
{
  void operator()(const string& house_name) const {
    cout << "A house called " << house_name << "\n";
  }
  void operator()(const int house_number) const {
    cout << "House number " << house_number << "\n";
  }
};
```

现在，这个类型可以与 `std::visit()` 结合使用，这是一个将访问者应用于变体类型的库函数：

```
AddressPrinter ap;
visit(ap, house); // House number 221
```

借助一些现代 C++ 魔法，也可以就地定义一组访问者函数。我们需要做的是构造一个类型为 `auto&` 的 lambda，获取底层类型，使用 `if constexpr` 进行比较，并相应地进行处理：

```
visit([](auto& arg) {
  using T = decay_t<decltype(arg)>;
  if constexpr (is_same_v<T, string>)
  {
    cout << "A house called " << arg.c_str() << "\n";
  }
  else
  {
    cout << "House number " << arg << "\n";
  }
}, house);
```

当然，除了就地构造和使用 lambda 之外，也可以将其保存在一个变量中以便后续重用。

## 总结

访问者设计模式允许我们向类型层级结构中的每一种类型添加一些行为。我们看到的实现方法包括：

*   *侵入式*：向层级结构中的每一个对象添加一个虚方法。可能（假设你有源代码访问权限），但违反了开闭原则。

*   *反射式*：添加一个单独的访问者，不需要修改对象；在需要运行时调度时使用 `dynamic_cast`。

*   *经典式*（双重分发）：整个层级结构*确实*被修改了，但只修改一次，并且以一种非常通用的方式。层级结构中的每个元素都学会了 `accept()` 一个访问者。然后我们继承访问者来增强层级结构的功能。

*   *非循环式*：与反射式变体一样，它执行类型转换以正确分发。然而，它打破了访问者和被访问者之间的循环依赖，并允许更灵活地组合访问者。

访问者经常与解释器模式一起出现：在解释了一些文本输入并将其转换为面向对象的结构之后，我们需要，例如，以特定方式渲染抽象语法树。访问者有助于在整个层级结构中传播一个 `ostringstream`（或类似的累加器对象）并整理数据。



脚注 1 索引 A 抽象工厂 CoffeeFactory 定义 DrinkFactory HotDrinkFactory prepare 函数 场景 抽象语法树 (AST) accept() 方法 适配器 双向转换器 笛卡尔空间 构造函数 矩形 临时变量 两个矩形 向量几何 反模式 append_list() 基于数组的属性 生物 枚举成员 getter/setter 实现 部分 统计 B 二叉树 默认构造函数 迭代器 迭代 节点构造 定义 * 运算符 遍历树 指针 Boost.Spirit AST 定义 解析器 打印机 桥接 适配器模式 实现模式 Pimpl 惯用法 RasterRenderer 中介 链 构造函数 生物 CreatureModifier 事件中介 游戏 结构 getter 函数 handle() 方法 修饰符 基于指针的链 查询 构建器 沟通意图 HtmlElement 类 实现 继承 参见构建器 继承 列表 对象 构建器继承 链 构造 定义 流畅接口/渲染 Person 对象 PersonDateOfBirthBuilder PersonInfoBuilder 人员信息 PersonJobBuilder Person 对象 人员姓名 模板参数 构建器 参数 API 电子邮件 流畅构建器 基于函数的技巧 MailService send_email() 方法 C 责任链 (CoR) 生物 CreatureModifier 实现 聊天室 API broadcast() 成员函数 实现 join() 成员函数 message() 输出 参与者 receive() say()/pm() 会话 代码示例 命令 定义 deposit() 函数 实现 BankAccountCommand 存款/取款 接口 修改 withdraw() 函数 命令查询分离 (CQS) API 成员 类别 生物 CreatureAbility 日志记录/持久化 process_command() process_ 方法 process_query() 通信 代理 ASP.NET 接口 Pingable 服务 Pong RemotePong REST SDK 设置 编译器理论 组合构建器 类图 成员 PersonAddressBuilder 类 PersonBuilderBase 类 PersonBuilder 类 人员信息 PersonJobBuilder 类 子构建器 组合命令 基类 构造函数 类图 CompositeBankAccountCommand 重大更改 资金转账命令 成功标志 undo()/redo() 操作 组合规约 拷贝构造 地址 组成部分 双指针 正面方法 operator= 原型 协程 C++ 属性 奇异递归模板模式 (CRTP) D 装饰器 圆形/正方形 动态组合 增强 函数式 参见函数式装饰器 Shape 类 静态组合 维恩图 依赖反转原则 (DIP) ConsoleLogger 构造函数参数 定义 依赖组件 引擎 ILogger ILogger 接口 实现 注入器 报告 deposit() 函数 设计模式 开发者工具 可发现性 领域特定语言 (DSL) 双重检查锁定 双重分发 draw_circle() 成员函数 draw() 成员函数 鸭子类型机制 动态装饰器 颜色 ColoredShape 装饰对象 成员函数 透明度 使用 E 提取接口 函数 F 外观 幻方生成器 交易终端 高级终端 缓冲区 控制台 量化金融/算法交易 工厂 方块材料 类 异常 工厂类 工厂方法 函数 内部 对象跟踪 参数 现实世界约束 SolidWall 验证 墙 WallFactor 工厂方法/多态性 流畅构建器 享元 Boost.Flyweight 定义 实现 BetterFormattedText 线性搜索 operator<< for BetterFormattedText TextRange 函数式装饰器 add() 函数 代码 函数实现 日志调用 记录器 make_ 函数 make_logger3 模板参数 函数式工厂 函子 G, H generate() 方法 生成器 get_population() 方法 全局唯一标识符 (GUID) 图形对象 API draw() 函数 GraphicObject 实现 输出 greet() 函数 Groovy 风格构建器 案例 HTML 标签 img 属性 受保护构造函数 向量参数 I 接口隔离原则 (ISP) 类图 IMachine 接口 实现 实现者 IPrinter/IScanner 多功能打印机 解释器 迭代器 定义 标准库 begin() 函数 cbegin()/cend() end() 函数 for 循环 名称 指针 rbegin()/rend() J, K Java 本地接口 (JNI) L 懒实例化/懒加载 里氏替换原则 (LSP) 计算面积 工厂 核选项 process() 矩形 正方形 M 机器学习 幻方生成器 组件 自定义数字生成器 定义 示例 实现 分割器/验证器 子系统 UniqueGenerator 中介者 定义 事件 基类 Coach 类 EventData* 中介者 输出 Player 类 PlayerScoredData print() 函数 ReSharper 设置 阶段 信号 变量 信号/槽 服务总线 中介者设计模式 备忘录 银行账户 Interop 内存模式 undo/redo 元编程库 (MPL) 元状态机 (MSM) 微优化 Microsoft 消息队列 (MSMQ) 混入继承 单态方法 N 朴素方法 嵌套工厂 BasicWallFactory 类 纠缠 friend 声明 迁移路径 神经网络 案例 组合，收缩包装 概念/全局运算符 连接 connect_to() 成员函数 改进 层 神经元 NeuronLayer SomeNeurons& 使用 向量 Null 对象 API 设计 构造函数 设计 改进 设计模式 隐式 库 成员函数 shared_ptr 数值表达式求值器 词法分析 解析 令牌 vector<Token> 解析 二元操作 eval() 函数 表达式 have_lhs 变量 整数 括号 parse() 加/减 令牌 跳过 数字字面量 O 对象构造 观察者 Boost.Signals2 库 连接 可观察对象 定义 依赖问题 可观察 <T> 属性 重入 std::set 取消订阅/线程安全 视图 观察者设计模式 老式静态多态性 开闭原则 (OCP) 颜色 ColorSpecification 组合器 过滤 Filter<T> 实现 operator && 事后添加 产品 尺寸 规约 接口 规约 模式 普通复制 P, Q 解析器 解析整数 指针链 攻击 值 CreatureModifier 生物 handle() 方法 修饰符 NoBonusesModifier 多态性 最小惊讶原则 print() 成员函数 打印机 属性代理 自定义 定义 扩展 字段 Property<T> 类 使用 原型 工厂 代理 R 正则表达式 reset() 函数 resize() 操作 run() 方法 运行时编译方法 S 序列化 地址 类型 & 运算符 Boost.Serialization 联系人 类型 反序列化 serialize() 函数 set_output_format() 函数 SetPixel() 方法 简单构建器 单一职责原则 (SRP) 单例 环境上下文 定义 全局对象 实现 前述函数 构造函数 DummyDatabas 堆分配 接口 线程安全 IoC 单态 每线程 SingletonDatabase 智能指针 状态 Boost.MSM 定义 驱动 状态转换 手工 基于 switch 的状态机 状态机 静态装饰器 ColoredShape ColoredShape<T>/TransparentShape<T> 概念 构造函数 拷贝列表初始化规则 继承 重申 resize() 函数 static_assert 静态多态性 策略模式 优势 C++ 定义 动态 sort() 静态 字符串 范围 享元 实现 朴素方法 布尔标志 实现 流输出运算符 实用方法 string_view 子串 T 模板方法 函数式方法 函数式变体 游戏模拟 琐碎变量赋值 U 撤销操作 BankAccountCommand:undo() 可调用/可撤销 undo() 取款 用户名 add() 函数 bimap getter/setter 指针 空间 流输出运算符 typedef 用户 V 值代理 A/B 测试 方法 调用点 Const Const<T> 类 暗色主题 draw_ui(true) 随机 Value<T> 类 虚构造函数 地址 clone() 方法 协变 ExtendedAddress 多态 变量 多态性 虚代理 Bitmap draw() 方法 图像接口 图像类型 LazyBitmap visit() 函数 访问者 经典 无环 双重分发 ExpressionVisitor 实现 成员函数 变体/std 分发 表达式 解释器模式 侵入式 反射式 W, X, Y, Z WebSockets with_height() 方法
