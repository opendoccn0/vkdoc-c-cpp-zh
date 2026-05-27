# 19. 空对象

我们并不总能选择我们使用的接口。例如，我更希望我的车能自己把我送到目的地，而不需要我把 100% 的注意力都放在路上和那些在我旁边驾驶的危险疯子身上。软件也是如此：有时你并不真正需要某个功能，但它作为接口需求的一部分被内置了。这意味着即使你不需要这个特定的功能，你也必须提供一些值。
那么你该怎么办呢？你创建一个空对象。

## 场景

假设你继承了一个使用以下接口的库：
```cpp
struct Logger
{
    virtual ~Logger() = default;
    virtual void info(const string& s) = 0;
    virtual void warn(const string& s) = 0;
};
```
这个接口被用于银行账户操作：
```cpp
class BankAccount
{
    shared_ptr<Logger> log;
public:
    string name;
    int balance = 0;
    BankAccount(const shared_ptr<Logger>& logger,
                const string& name, int balance)
        : log{logger}, name{name}, balance{balance}  {  }
    // 更多成员在此
};
```
事实上，`BankAccount` 可以有类似于以下的成员函数：
```cpp
void BankAccount::deposit(int amount)
{
    balance += amount;
    log->info("Deposited $" + to_string(amount)
              + " to " + name + ", balance is now $" + to_string(balance));
}
```
那么，这里的问题是什么？嗯，如果你*确实*需要日志记录，那没问题，你只需实现你自己的日志记录类：
```cpp
struct ConsoleLogger : Logger
{
    void info(const string& s) override
    {
        cout << "INFO: " << s << endl;
    }
    void warn(const string& s) override
    {
        cout << "WARNING!!! " << s << endl;
    }
};
```
然后你就可以直接使用它了。但是如果你*根本不需要日志记录*呢？这就是你需要空对象的地方。

### 空对象

再看一下 `BankAccount` 的构造函数：
```cpp
BankAccount(const shared_ptr<Logger>& logger,
            const string& name, int balance)
```
由于构造函数接受一个日志记录器，假设你可以仅仅传递一个未初始化的 `shared_ptr<Logger>` 就蒙混过关是*不安全的*。`BankAccount` *可能*会在内部调度之前检查指针，但你不知道它是否这样做，而且没有额外的文档，这是无法判断的。
因此，唯一可以合理传递给 `BankAccount` 的东西就是一个空对象——一个符合接口但不包含任何功能的类：
```cpp
struct NullLogger final : Logger
{
    void info(const string& s) override {}
    void warn(const string& s) override {}
};
```
现在，你可以使用 `make_shared` 创建一个 `NullLogger` 实例，并将其传递给每个期望接收 `shared_ptr<Logger>` 引用的组件。此外，如果你正在使用依赖注入，你可以确保这个值自动注入到正确的位置。
自然，将空对象也设为单例是有意义的，因为这种对象在大多数情况下是无状态的。你可以显式地将其转换为单例（参见单例章节），或者简单地在你的 DI 容器中将该组件配置为单例。
值得注意的是，当涉及到返回值或操作内部状态的函数时，这种方法有其局限性。例如，如果任何一个调用返回一个 `bool` 成功标志，空对象实现可能会为了安全起见，确定性地返回 `true` 值。但是，在更复杂的场景中，可能没有一种可预测的方法来创建一个能确保与其消费者交互时一致性的空对象。

## `shared_ptr` *并非*空对象

需要特别注意的是，`shared_ptr` 和其他智能指针类本身*并非*空对象。空对象是指能保持正确操作（执行空操作）的对象。但对未初始化的智能指针进行调用会导致程序崩溃：
```cpp
shared_ptr<int> n;
int x = *n + 1; // 糟糕！
```
有趣的是，从调用角度来看，我们无法让智能指针变得“安全”。换句话说，你无法编写出这样的智能指针：当 `foo` 未初始化时，`foo->bar()` 能神奇地变成空操作。原因在于前缀 `*` 和后缀 `->` 运算符都只是代理了底层（原始）指针。而指针成员函数调用是无法执行空操作的。

## 设计改进

请暂停思考片刻：如果 `BankAccount` 在你的控制之下，你能改进接口使其更易用吗？这里有一些思路：
*   在所有地方添加指针检查。这能确保 `BankAccount` 端的正确性，但无法避免库用户产生困惑。请记住，你仍然没有传达出指针可能为空这一信息。
*   添加默认参数值，例如 `const shared_ptr<Logger>& logger = no_logging`，其中 `no_logging` 是 `BankAccount` 类的某个成员。即便如此，你仍然需要在每个使用该对象的位置对指针值进行检查。
*   使用 `optional` 类型。这在惯用法上是正确的，并能传达意图，但会导致传入 `optional<shared_ptr<T>>` 以及后续检查 optional 是否为空的麻烦。

## 隐式空对象

另一个激进的想法涉及对 `Logger` 接口进行双重跳转。它将日志记录过程细分为调用（我们想要一个良好的 `Logger` 接口）和操作（日志记录器实际执行的操作）。因此，请考虑以下代码：
```cpp
struct OptionalLogger : Logger
{
    shared_ptr<Logger> impl;
    static shared_ptr<Logger> no_logging;
    OptionalLogger(const shared_ptr<Logger>& logger) : impl{logger} {}
    virtual void info(const string& s) override {
        if (impl) impl->info(s); // 在此处进行空检查
    }
    // 对其他成员进行类似的检查
};
// 空对象的静态实例
shared_ptr<Logger> BankAccount::no_logging{};
```
现在，我们已经将调用与实现分离开来。接下来，我们重新定义 `BankAccount` 构造函数如下：
```cpp
shared_ptr<Logger> logger;
BankAccount(const string& name, int balance,
            const shared_ptr<Logger>& logger = no_logging)
    : log{make_shared<OptionalLogger>(logger)},
      name{name},
      balance{balance} { }
```
如你所见，这里有一个巧妙的障眼法：我们接收一个 `Logger`，但存储的是一个 `OptionalLogger` 包装器（这就是虚拟代理设计模式——参见第 12 章“代理”）。现在，所有对这个可选日志记录器的调用都是安全的——它们仅在底层对象可用时才会“发生”：
```cpp
BankAccount account{ "primary account", 1000 };
account.deposit(2000); // 不会崩溃
```
我们实现的代理对象本质上是 Pimpl 惯用法的定制版本，并内置了 `nullptr` 检查。

## 与其他模式的交互

空对象也可以与其他多种设计模式一起出现。我们之前提到过，空对象非常适合单例模式，因为在大多数情况下你不需要多个实例。至少，它被声明为 `final`。
模式交互的另一个例子是空策略，特别是当消费者依次使用多个策略时。例如，ETL（提取、转换和加载）操作可能需要分别针对数据提取、以某种方式转换数据以及将数据加载到某种数据库中的策略。如果你只想读取数据并存储，而不对数据进行任何转换，那么你可能需要为整个流程的转换部分使用空策略。
可访问的空对象可以作为访问者设计模式访问的层次结构的一部分。例如，如果数学表达式的每个元素按定义都是二元表达式，那么像 −X 这样的一元表达式就必须在伪代码中定义为 `Subtract{Value{0},Value{X}}`。这可能不是一个可行的解决方案，因为如果你编写一个 `PrinterVisitor` 来打印这样的表达式，这个访问者会打印出 `0-X` 而不是 `-X`。因此，你可能会将表达式定义为 `Subtract{Null,Value{X}}`，这样就会完全省略打印 `Null` 值，而直接按预期打印出 `-X`。访问者设计模式的某些实现可以被设计为完全忽略 `Null` 类型。
状态设计模式（参见第 21 章“状态”）的“经典”实现会执行状态驱动的状态转换，它也可以选择性地包含一个可能缺少大部分或全部行为的状态。例如，一个可配置的交通灯系统可能包含红、绿、黄三种状态，其中黄灯状态是可选的。不需要黄灯状态的客户端会替换（可能通过继承）黄灯状态，例如，转换到该状态会自动导致进一步转换到下一个状态。这自然意味着整个状态机的构建方式要能够支持这种替换。

## 总结

空对象模式提出了一个 API 设计问题：我们可以对我们所依赖的对象做出什么样的假设？如果我们使用一个指针（原始指针或智能指针），我们是否有义务在每次使用时检查这个指针？
如果你觉得没有这种义务，那么客户端实现空对象的唯一方法就是构建所需接口的空操作实现，并在需要的地方传递该实例。不过，这只在函数层面效果良好：例如，如果对象的字段也被使用，那么你就会遇到真正的麻烦。
如果你想主动支持将空对象作为参数传递的想法，你需要明确说明：要么将参数类型指定为 `std::optional`，要么给参数一个暗示内置空对象的默认值（例如 `= no_logging`），或者编写文档解释该位置期望什么类型的值。