# 14. 命令模式

考虑一个简单的变量赋值，例如 `meaningOfLife = 42`。变量被赋值了，但没有任何地方记录这次赋值发生。没有人能给我们之前的值。我们无法将赋值这个*事实*序列化到某处。这是有问题的，因为如果没有变更记录，我们就无法回滚到之前的值、执行审计或进行基于历史的调试。^(²⁷)

命令设计模式提出，不直接通过 API 操作对象，而是向它们发送*命令*：关于如何执行操作的指令。命令不过是一个数据类，其成员描述了做什么以及如何做。让我们看一个典型的场景。

## 场景

让我们尝试建模一个典型的银行账户，它有余额和透支限额。我们将在其上实现 `deposit()` 和 `withdraw()` 函数：

```
struct BankAccount
{
    int balance = 0;
    int overdraft_limit = -500;

    void deposit(int amount)
    {
        balance += amount;
        cout << "deposited " << amount << ", balance is now " << balance << "\n";
    }

    void withdraw(int amount)
    {
        if (balance - amount >= overdraft_limit)
        {
            balance -= amount;
            cout << "withdrew " << amount << ", balance is now " << balance << "\n";
        }
    }
};
```

当然，我们现在可以直接调用成员函数，但假设出于审计目的，我们需要记录每一笔存款和取款，并且我们不能在 `BankAccount` 内部执行此操作——因为——你猜怎么着——我们已经设计、实现并测试了这个类。

## 实现命令模式

我们首先定义一个命令接口。

```
struct Command
{
    virtual void call() const = 0;
};
```

定义好接口后，我们现在可以用它来定义一个 `BankAccountCommand`，该命令将封装与银行账户操作相关的信息：

```
struct BankAccountCommand : Command
{
    BankAccount& account;
    enum Action { deposit, withdraw } action;
    int amount;

    BankAccountCommand(BankAccount& account, const Action action, const int amount)
        : account(account), action(action), amount(amount) {}
```

命令中包含的信息包括：

*   要操作的账户。
*   要执行的操作；选项集合和存储这些选项的变量都在一个声明中定义。
*   存款或取款的金额。

一旦客户端提供了这些信息，我们就可以接收并使用它来执行存款或取款操作：

```
    void call() const override
    {
        switch (action)
        {
            case deposit:
                account.deposit(amount);
                break;
            case withdraw:
                account.withdraw(amount);
                break;
        }
    }
};
```

通过这种方法，我们可以创建命令，然后直接在命令上执行对账户的修改：

```
BankAccount ba;
BankAccountCommand cmd{ba, BankAccountCommand::deposit, 100};
cmd.call();
```

这将在我们的账户中存入 100 美元。很简单！如果你担心我们仍然将原始的 `deposit()` 和 `withdraw()` 成员函数暴露给客户端，你可以将它们设为 `private`，并直接将 `BankAccountCommand` 声明为友元类。

## 撤销操作

由于命令封装了关于对 `BankAccount` 进行某种修改的所有信息，它同样可以回滚此修改，并将其目标对象恢复到之前的状态。

首先，我们需要决定是否将撤销相关操作放入我们的 `Command` 接口中。为了简洁起见，我在这里会这样做，但通常来说，这是一个需要遵循我们在本书开头讨论过的接口隔离原则的设计决策。例如，如果你预见到某些命令是最终性的，不适用于撤销机制，那么将 `Command` 拆分为，比如，`Callable` 和 `Undoable` 可能是有意义的。

无论如何，这是更新后的 `Command`；请注意我特意从函数中移除了 **const**：

```
struct Command
{
    virtual void call() = 0;
    virtual void undo() = 0;
};
```

下面是一个 `BankAccountCommand::undo()` 的简单实现，其动机基于（不正确但能工作的）假设，即账户存款和取款是对称操作：

```
    void undo() override
    {
        switch (action)
        {
            case withdraw:
                account.deposit(amount);
                break;
            case deposit:
                account.withdraw(amount);
                break;
        }
    }
};
```

为什么这个实现有问题？因为如果你试图取款金额相当于一个发达国家的 GDP，操作不会成功，但在回滚交易时，我们无法判断它失败了！

为了获取这个信息，我们修改 `withdraw()` 使其返回一个成功标志：

```
bool withdraw(int amount)
{
    if (balance - amount >= overdraft_limit)
    {
        balance -= amount;
        cout << "取款 " << amount << "，当前余额 " << balance << "\n";
        return true;
    }
    return false;
}
```

这样好多了！我们现在可以修改整个 `BankAccountCommand` 来做两件事：

*   在取款时设置一个 `success` 标志。
*   在调用 `undo()` 时使用这个标志。

开始：

```
struct BankAccountCommand : Command
{
    ...
    bool withdrawal_succeeded;

    BankAccountCommand(BankAccount& account, const Action action,
                       const int amount)
        : ..., withdrawal_succeeded{false} {}

    void call() override
    {
        switch (action)
        {
            ...
            case withdraw:
                withdrawal_succeeded = account.withdraw(amount);
                break;
        }
    }
};
```

现在你明白为什么我从 `Command` 的成员中移除了 `const` 吗？既然我们正在给成员变量 `withdrawal_succeeded` 赋值，我们就不能再声称 `call()` 是 `const` 的了。我想我本可以在 `undo()` 上保留它，但这样做好处甚微。

好了，现在我们有了标志，可以改进 `undo()` 的实现：

```
    void undo() override
    {
        switch (action)
        {
            case withdraw:
                if (withdrawal_succeeded)
                    account.deposit(amount);
                break;
            ...
        }
    }
};
```

嗒哒！我们终于可以以一致的方式撤销取款命令了。

当然，这个练习的目的是说明，除了存储要执行的操作信息外，命令还可以存储一些对审计等有用的中间信息：如果你检测到一系列 100 次失败的取款尝试，你可以调查潜在的黑客攻击。

## 组合命令

从账户 A 向账户 B 转账的过程可以用两个命令来模拟：

1.  从 A 提取 X 美元
2.  向 B 存入 X 美元

如果我们不必分别创建并调用这两个命令，而是能够创建并调用一个封装了这两个命令的单一命令，那就太好了。这正是我们稍后将要讨论的组合设计模式的核心思想。

让我们定义一个组合命令的骨架。我将从 `vector<BankAccountCommand>` 继承——这可能会带来问题，因为 `std::vector` 没有虚析构函数，但在我们的场景中这不是问题。所以，这是一个非常简单的定义：

```
struct CompositeBankAccountCommand : vector<BankAccountCommand>, Command
{
    CompositeBankAccountCommand(const initializer_list<BankAccountCommand>& items)
        : vector<BankAccountCommand>(items) {}

    void call() override
    {
        for (auto& cmd : *this)
            cmd.call();
    }

    void undo() override
    {
        for (auto it = rbegin(); it != rend(); ++it)
            it->undo();
    }
};
```

`CompositeBankAccountCommand` 既是一个 `vector`，也是一个 `Command`，这符合组合设计模式的定义。我添加了一个接受初始化列表的构造函数（非常有用！），并实现了 `undo()` 和 `redo()` 操作。请注意，`undo()` 过程会以相反的顺序遍历命令；希望我不必解释*为什么*你会希望这是默认行为。

那么，现在专门用于转账的组合命令该如何定义呢？我会这样定义：

```
struct MoneyTransferCommand : CompositeBankAccountCommand
{
    MoneyTransferCommand(BankAccount& from,
                         BankAccount& to, int amount) :
        CompositeBankAccountCommand
        {
            BankAccountCommand{from, BankAccountCommand::withdraw, amount},
            BankAccountCommand{to, BankAccountCommand::deposit, amount}
        } {}
};
```

这里我们复用了基类的构造函数，用两个命令来初始化对象，然后复用了基类的 `call()/undo()` 实现。

但是等等，这不太对，对吧？基类的实现并不完全适用，因为它们没有考虑失败的情况。如果我从 A 取款失败，就不应该将这笔钱存入 B：整个命令链应该自行取消。

为了支持这个想法，需要进行更彻底的修改。我们需要：

*   向 `Command` 添加一个 `succeeded` 标志。
*   记录*每个*操作的成功或失败。
*   确保命令只有在最初成功时才能被撤销。
*   引入一个新的中间类 `DependentCompositeCommand`，它非常谨慎地处理命令的回滚。

在调用每个命令时，只有在前一个命令成功的情况下我们才执行它；否则，我们只需将 `success` 标志设置为 `false`。

```
    void call() override
    {
        bool ok = true;
        for (auto& cmd : *this)
        {
            if (ok)
            {
                cmd.call();
                ok = cmd.succeeded;
            }
            else
            {
                cmd.succeeded = false;
            }
        }
    }
};
```

无需重写 `undo()`，因为我们的每个命令都会检查自己的 `success` 标志，并且仅当该标志为 `true` 时才撤销操作。图 14-1 展示了一个直观的总结。

![图 14-1 组合命令类图](img/465539_2_En_14_Fig1_HTML.jpg)

图 14-1

组合命令类图

可以想象一种更严格的机制，即组合命令仅在其*所有*部分都成功时才成功（想想转账场景，取款成功但存款失败——你希望它继续执行吗？）——这实现起来稍微困难一些，我再次将其作为练习留给读者。

本节的整个目的是说明，当考虑到现实世界的业务需求时，一个简单的基于命令的方法会变得多么复杂。你是否*真的需要*这种复杂性……嗯，这取决于你。

## 命令查询分离

命令查询分离（CQS）的概念是指，系统中的操作大致可分为以下两类：

*   **命令**，即指示系统执行某些涉及状态变更但不产生值的操作的指令。
*   **查询**，即请求信息，这些请求产生值但不改变状态。

任何当前直接暴露其状态以供读写操作的对象，都可以隐藏其状态（将其设为 `private`），然后，不再提供 getter 和 setter 对，而是提供一个单一的接口。我的意思是：假设我们有一个 `Creature`，它有两个属性，叫做 `strength` 和 `agility`。我们可以这样定义这个生物：

```
class Creature
{
    int strength, agility;
public:
    Creature(int strength, int agility)
        : strength{strength}, agility{agility} {}

    void process_command(const CreatureCommand& cc);
    int process_query(const CreatureQuery& q) const;
};
```

如你所见，没有 getter 和 setter，但我们确实有两个（只有两个！）API 成员，叫做 `process_command()` 和 `process_query()`，它们旨在用于与 `Creature` 对象的*所有*交互。这两个都是专用的类，与 `CreatureAbility` 枚举一起定义如下：

```
enum class CreatureAbility { strength, agility };

struct CreatureCommand
{
    enum Action { set, increaseBy, decreaseBy } action;
    CreatureAbility ability;
    int amount;
};

struct CreatureQuery
{
    CreatureAbility ability;
};
```

如你所见，命令描述了你想要更改哪个成员、如何更改以及更改多少。查询对象仅指定要查询的内容，我们假设查询的结果从函数返回，而不是设置在查询对象本身中（如果其他对象影响此对象，正如我们已经看到的，这就是你应该采用的方式）。

所以，这里是 `process_command()` 的定义：

```
void Creature::process_command(const CreatureCommand &cc)
{
    int* ability;

    switch (cc.ability)
    {
        case CreatureAbility::strength:
            ability = &strength;
            break;
        case CreatureAbility::agility:
            ability = &agility;
            break;
    }

    switch (cc.action)
    {
        case CreatureCommand::set:
            *ability = cc.amount;
            break;
        case CreatureCommand::increaseBy:
            *ability += cc.amount;
            break;
        case CreatureCommand::decreaseBy:
            *ability -= cc.amount;
            break;
    }
}
```

这里是更简单的 `process_query()` 定义：

```
int Creature::process_query(const CreatureQuery &q) const
{
    switch (q.ability)
    {
        case CreatureAbility::strength: return strength;
        case CreatureAbility::agility: return agility;
    }
    return 0;
}
```

如果你希望对这些命令和查询进行日志记录或持久化，现在你只需要在两个地方进行处理。所有这一切唯一真正的问题是，对于只想以熟悉的方式操作对象的用户来说，这个 API 使用起来有多困难。

幸运的是，如果我们愿意，我们总是可以制造 getter/setter 对；这些只需使用适当的参数调用 `process_` 方法即可：

```
void Creature::set_strength(int value)
{
    process_command(CreatureCommand{
        CreatureCommand::set, CreatureAbility::strength, value
    });
}

int Creature::get_strength() const
{
    return process_query(CreatureQuery{CreatureAbility::strength});
}
```

不可否认，这只是对 CQS 系统内部实际发生情况的一个非常简单的说明，但它希望能让你了解如何将*所有*对象接口拆分为命令和查询部分。

## 摘要

命令设计模式很简单：其基本思想是，对象之间可以通过封装指令的特殊对象进行通信，而不是将这些指令作为参数传递给某个方法。

有时，你并不希望这样的对象修改目标或使其执行特定操作；相反，你想用这样的对象从目标处查询某个值，在这种情况下，我们通常称这样的对象为查询。虽然在大多数情况下，查询是一个不可变对象，依赖于方法的返回类型，但*确实*存在一些情况（例如，参见责任链模式中的中介链示例），你希望返回的结果能被其他组件修改。但组件本身仍然不会被修改，只有结果会被修改。

命令在用户界面系统中被广泛使用，用于封装典型操作（例如复制或粘贴），然后允许通过多种不同方式调用同一个命令。例如，你可以通过顶层应用程序菜单、工具栏上的按钮或按下键盘快捷键来执行复制操作。最后，这些操作可以组合成宏——一系列可被录制并随后随意重放的操作序列。