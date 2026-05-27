# 18. 备忘录

当我们研究命令设计模式时，我们注意到记录每一个更改的列表理论上允许你将系统回滚到任何时间点——毕竟，你已经保留了所有修改的记录。

然而，有时你并不真正关心重放系统的状态，但你确实关心能够在需要时将系统回滚到特定状态。

这正是备忘录模式所做的：它存储系统的状态，并将其作为一个专用的、只读的、没有自身行为的对象返回。这个“令牌”（如果你愿意这么称呼的话）只能用于将其反馈回系统，以恢复到它所代表的状态。

## 银行账户

让我们以之前创建过的银行账户为例：

```cpp
class BankAccount
{
const int balance = 0;
public:
explicit BankAccount(const int balance)
: balance(balance) {}
```

这次，我们决定创建一个仅包含 `deposit()` 方法的银行账户。与之前示例中返回 `void` 不同，`deposit()` 现在将返回一个 `Memento`：

```cpp
Memento deposit(int amount)
{
balance += amount;
return { balance };
}
```

然后，这个 `Memento` 将可用于将账户回滚到之前的状态：

```cpp
void restore(const Memento& m)
{
balance = m.balance;
}
```

至于 `Memento` 本身，我们可以采用一个简单的实现：

```cpp
class Memento final
{
int balance;
public:
Memento(int balance)
: balance(balance) {}
friend class BankAccount;
};
```

这里需要指出两点：

*   `Memento` 类是不可变的。想象一下，如果你能够改变余额：你就能将账户回滚到一个从未有过的状态！

*   `Memento` 将 `BankAccount` 声明为友元类。这使得账户能够使用 `balance` 字段。另一种同样可行的方案是将 `Memento` 设为 `BankAccount` 的内部类。

以下是使用这种设置的方法：

```cpp
void memento()
{
BankAccount ba{ 100 };
auto m1 = ba.deposit(50);
auto m2 = ba.deposit(25);
cout << ba << "\n"; // 余额：175
// 撤销到 m1
ba.restore(m1);
cout << ba << "\n"; // 余额：150
// 重做
ba.restore(m2);
cout << ba << "\n"; // 余额：175
}
```

这个实现已经足够好了，尽管还有一些缺失。例如，你永远无法获得代表开户余额的 `Memento`，因为构造函数无法返回值。你可以在其中塞入一个指针，但这看起来有点丑陋。

## 撤销与重做

如果你要存储 `BankAccount` 生成的每一个 `Memento` 呢？在这种情况下，你会遇到类似于我们实现 `Command` 模式时的情况，其中撤销和重做操作是这种记录过程的副产品。让我们看看如何利用 `Memento` 实现撤销/重做功能。

我们将引入一个新的银行账户类 `BankAccount2`，它会保存自己生成的每一个 `Memento`：

```cpp
class BankAccount2 // 支持撤销/重做
{
int balance = 0;
vector> changes;
int current;
public:
explicit BankAccount2(const int balance) : balance(balance)
{
changes.emplace_back(make_shared(balance));
current = 0;
}
```

我们现在解决了回到初始余额的问题：初始变更的 `Memento` 也被存储了。当然，这个 `Memento` 实际上并没有被返回，所以要回滚到它，嗯，我想你可以实现某个 `reset()` 函数之类的——完全取决于你。

在前面的代码中，我们使用 `shared_ptr` 来存储 `Memento`，并且也使用 `shared_ptr` 来返回它们。此外，我们使用 `current` 字段作为变更列表中的“指针”，这样如果我们决定撤销并后退一步，我们总可以重做并恢复到刚刚拥有的状态。

现在，这是 `deposit()` 函数的实现：

```cpp
shared_ptr deposit(int amount)
{
balance += amount;
auto m = make_shared(balance);
changes.push_back(m);
++current;
return m;
}
```

现在有趣的部分来了（顺便说一句，我们仍在列出 `BankAccount2` 的成员）。我们添加一个基于 `Memento` 恢复账户状态的方法：

```cpp
void restore(const shared_ptr& m)
{
if (m)
{
balance = m->balance;
changes.push_back(m);
current = changes.size() - 1;
}
}
```

恢复过程与我们之前看到的显著不同。首先，我们实际上检查了 `shared_ptr` 是否已初始化——这很重要，因为我们现在有一种表示空操作的方法：只需返回一个默认值。此外，当我们恢复一个 `Memento` 时，我们实际上会将该 `Memento` 推入变更列表，以便撤销操作能正确地作用于它。

现在，这是（相当棘手的）`undo()` 的实现：

```cpp
shared_ptr undo()
{
if (current > 0)
{
--current;
auto m = changes[current];
balance = m->balance;
return m;
}
return{};
}
```

只有当 `current` 指针大于零时，我们才能执行 `undo()`。如果是这种情况，我们将指针向后移动，获取该位置的变更，应用它，然后返回该变更。如果我们无法回滚到之前的 `Memento`，则返回一个默认构造的 `shared_ptr`，我们会在 `restore()` 中对其进行检查。

`redo()` 的实现非常相似：

```cpp
shared_ptr redo()
{
if (current + 1 balance;
return m;
}
return{};
}
```

同样，我们需要能够重做某些操作：如果可以，我们就安全地执行；如果不行——我们什么都不做，并返回一个空指针。综合起来，我们现在可以开始使用撤销/重做功能：

```cpp
BankAccount2 ba{ 100 };
ba.deposit(50);
ba.deposit(25); // 余额 = 175
cout << ba << "\n";
ba.undo();
cout << "撤销 1: " << ba << "\n"; // 撤销 1: 150
ba.undo();
cout << "撤销 2: " << ba << "\n"; // 撤销 2: 100
ba.redo();
cout << "重做 2: " << ba << "\n"; // 重做 2: 150
ba.undo(); // 回到 100
```

## 内存考量

我们简化的示例演示了只保存一个变量（账户余额）的想法。在现实世界中，一个对象可能拥有多种状态，因此在存储可能无限多的对象快照时，内存考量就会发挥作用。

一个非常简单的想法是用有限大小的循环缓冲区替换 `vector`。例如，以下成员声明将只存储账户最近的五次变更，当后续变更到达时，它将简单地覆盖最旧的变更：

```cpp
class BankAccount3 // 有限撤销/重做
{
boost::circular_buffer> changes{5};
// 其余部分与之前相同
};
```

有趣的是，当使用智能指针时，这种方法不会影响客户端将账户恢复到任何早期状态的能力，即使是那些不再存储在账户有限大小缓冲区中的状态。

## 使用备忘录模式实现互操作

如果你有兴趣从另一种编程语言中使用 C++ 库，最简单的解决方案是从动态库中暴露全局的 C/C++ 函数，然后使用合适的桥接技术（例如 Java 本地接口 (JNI) 或 .NET 平台调用服务 (P/Invoke)）来调用这些函数。

如果你只想传递简单的数据片段（例如数字或数组），这其实不是什么大问题。例如，.NET 具有固定^(³⁰)数组并将其发送到“原生”端进行处理的功能。大多数情况下，它都能正常工作。

当你需要在 C++ 库内部创建一个面向对象的构造（即一个类），并希望将这个对象返回给调用者时，问题就出现了。这并不简单，因为不同语言之间没有通用的协议来传递原生代码的 OOP 结构。^(³¹) 除了使用桥接语言（例如微软的托管 C++，它是支持 .NET 的 C++ 变体）等真正奇特的解决方案外，这个问题通常通过在一端序列化（编码）所有数据，然后在另一端解包来处理。有很多方法可以做到这一点，包括简单的方法（如将数据序列化为 XML 或 JSON）以及复杂的工业级解决方案（如 Google 的 Protocol Buffers）。^(³²)

然而，在某些情况下，你并不需要返回完整的对象本身。相反，你只想返回一个句柄，以便随后可以在 C/C++ 端再次使用这个句柄。你甚至不需要来回传递对象所带来的额外内存流量。你想这样做的原因有很多，但主要原因是只希望一端来管理对象的生命周期，因为在两端都进行管理是一场没人需要的噩梦。

在这种情况下，你要做的是返回一个备忘录。这可以是任何东西——一个字符串标识符、一个整数、一个全局唯一标识符 (GUID)——任何能让你稍后引用该对象的东西。接收端随后持有这个令牌，并使用该令牌来告知原生代码何时需要对底层对象执行某些操作。

这种方法引入了生命周期管理的问题。假设我们希望底层对象在我们持有令牌期间一直存在。我们该如何实现呢？嗯，这意味着在 C++ 端，令牌会永久存在，而在另一端，我们将其包装在一个特殊的构造中（例如 .NET 中的 `IDisposable`），该构造具有一个析构函数（或等效函数），用于向 C++ 端发送消息，告知令牌已被销毁。但是，如果我们复制了令牌并拥有两个或更多实例呢？那么我们就不得不为令牌构建一个引用计数系统：这虽然可行，但会给我们的系统带来额外的复杂性。

还有一个对称的问题：如果 C++ 端销毁了令牌所代表的对象，该怎么办？这可能是显式发生的，也可能是在幕后发生的，例如在使用智能指针时。如果我们尝试使用相应的令牌，就需要进行额外的检查以确保令牌实际上有效，并且需要向原生调用返回某种有意义的返回值，以告知另一端令牌已失效。同样，这也是额外的工作。

## 总结

备忘录模式的核心在于分发可用于将系统恢复到先前状态的令牌。通常，令牌包含将系统移动到特定状态所需的所有信息，如果它足够小，你还可以用它来记录系统的所有状态，从而不仅允许将系统任意重置到先前状态，还可以对系统所处的所有状态进行受控的向后导航（撤销）和向前导航（重做）。

脚注 1   2   3