# 13. 职责链

考虑公司不当行为的典型例子：内幕交易，当交易员利用内幕信息交易被抓个正着时。这该怪谁？如果管理层不知情，那是交易员的责任。但也许交易员的同伙也参与了，那么团队经理可能就要负责。或者，这种做法可能是制度性的，那么 CEO 就要承担责任。

这是一个职责链的例子：你有一个系统的几个不同元素，它们可以一个接一个地处理消息。作为一个概念，它相当容易实现，因为所有需要的就是使用一个列表。

## 场景

想象一个电脑游戏，每个生物都有一个名字和两个特征值——`attack` 和 `defense`：

```
struct Creature
{
string name;
int attack, defense;
// 构造函数和 << 在此处
};
```

随着生物在游戏中前进，它可能会获得一件物品（例如，一把魔法剑），或者它最终可能会被施以魔法。无论哪种情况，它的攻击和防御值都会被我们称之为 `CreatureModifier` 的东西修改。

此外，同时应用*多个*修改器的情况并不少见，因此我们需要能够将修改器堆叠在一起，允许它们按照被附加的顺序应用。

让我们看看如何实现这一点。



## 指针链

我们将按如下方式实现 `CreatureModifier`：

```
class CreatureModifier
{
CreatureModifier* next{nullptr};
protected:
Creature& creature; // 替代方案：指针或 shared_ptr
public:
explicit CreatureModifier(Creature& creature)
: creature(creature) {}
void add(CreatureModifier* cm)
{
if (next) next->add(cm);
else next = cm;
}
virtual void handle()
{
if (next) next->handle(); // 关键！
}
};
```

这里发生了很多事情，让我们逐一讨论：

*   该类接收并存储一个它计划修改的 `Creature` 对象的引用。
*   该类本身并没有做太多事情，但它并非抽象类：其所有成员都有实现。
*   `next` 成员指向当前修饰器之后的一个可选的 `CreatureModifier`。这当然意味着它所指向的修饰器是 `CreatureModifier` 的一个继承者。
*   `add()` 函数将另一个生物修饰器添加到修饰器链中。这是通过递归方式完成的：如果当前修饰器为 `nullptr`，则将其设置为该修饰器；否则，遍历整个链并将其添加到末尾。
*   `handle()` 函数仅处理链中的下一个项目（如果存在）；它本身没有行为。它是 `virtual` 的这一事实意味着它旨在被重写。

到目前为止，我们只是实现了一个简陋的、仅支持追加的单向链表。但当我们开始从它继承时，事情有望变得更加清晰。例如，下面是你如何创建一个将生物 `attack` 值加倍的修饰器：

```
class DoubleAttackModifier : public CreatureModifier
{
public:
explicit DoubleAttackModifier(Creature& creature)
: CreatureModifier(creature) {}
void handle() override
{
creature.attack *= 2;
CreatureModifier::handle();
}
};
```

好了，我们终于有所进展了。这个修饰器继承自 `CreatureModifier`，并在其 `handle()` 方法中做了两件事：将 `attack` 值加倍，并调用基类的 `handle()`。第二部分至关重要：能够应用修饰器*链*的唯一方式是每个继承者在其自身的 `handle()` 实现末尾不要忘记调用基类方法。

这是另一个更复杂的修饰器。该修饰器将 `attack` 为 2 或更低的生物的防御力增加 1：

```
class IncreaseDefenseModifier : public CreatureModifier
{
public:
explicit IncreaseDefenseModifier(Creature& creature)
: CreatureModifier(creature) {}
void handle() override
{
if (creature.attack <= 2) creature.defense += 1;
CreatureModifier::handle();
}
};
```

同样，我们在末尾调用了基类方法。将所有内容整合在一起，我们现在可以创建一个生物并对其应用一组修饰器：

```
Creature goblin{ "Goblin", 1, 1 };
CreatureModifier root{ goblin };
DoubleAttackModifier r1{ goblin };
DoubleAttackModifier r1_2{ goblin };
IncreaseDefenseModifier r2{ goblin };
root.add(&r1);
root.add(&r1_2);
root.add(&r2);
root.handle();
cout << goblin << endl;
// name: Goblin attack: 4 defense: 1
```

如你所见，这个地精变成了 4/1，因为它的攻击力被加倍了两次，而防御修饰器虽然被添加了，但并未影响其防御值。

这里还有另一个有趣的点。假设你决定对一个生物施法，使其无法获得任何增益。这容易做到吗？实际上相当容易，因为你只需避免调用基类的 `handle()`。这样就能避免执行整个链：

```
class NoBonusesModifier : public CreatureModifier
{
public:
explicit NoBonusesModifier(Creature& creature)
: CreatureModifier(creature) {}
void handle() override
{
// 这里什么都不做！
}
};
```

就是这样！现在，如果你将 `NoBonusesModifier` 放置在链的*开头*，则后续元素都不会被应用。这引发了一个关于如何处理责任链（CoR）的有趣观点。在大多数情况下，你会遇到责任链以单向链表的形式实现，项目被追加到末尾。但在某些情况下，你可以自定义这个列表，例如，在某种 `map<int, Modifier*>` 或类似结构中按优先级对项目进行排序。



## 责任链模式

上述指针链的例子非常刻意。在现实世界中，我们希望生物能够任意获得和失去增益效果，而仅支持追加的链表无法实现这一点。此外，我们也不希望像之前那样永久修改生物的基础属性——相反，我们希望保持修改的临时性。

实现责任链的一种方式是通过一个集中式组件。该组件可以维护游戏中*所有*可用修饰符的列表，并通过确保应用所有相关增益效果，来方便查询特定生物的攻击或防御值。

我们将要构建的这个组件称为*事件代理*。由于它与每个参与组件相连，因此体现了中介者设计模式；此外，由于它通过事件响应查询，它还利用了本书后面讨论的观察者设计模式。

让我们开始构建。首先，我们将定义一个名为 `Game` 的结构体，它代表正在进行的游戏：

```
struct Game // 中介者
{
signal queries;
};
```

我们使用 Boost.Signals2 库来维护一个名为 `queries` 的*信号*。这使我们能够触发此信号，并由每个槽（监听组件）处理它。但事件与查询生物的攻击或防御值有什么关系呢？

想象一下，你想要查询一个生物的某项属性。你当然可以尝试直接读取字段，但请记住——我们需要在最终值确定之前应用所有修饰符。因此，我们将查询封装在一个独立的对象中（这就是命令模式^(²⁶)），定义如下：

```
struct Query
{
string creature_name;
enum Argument { attack, defense } argument;
int result;
};
```

我们在这里所做的是将查询生物特定值的概念封装起来。要进行查询，我们需要提供生物的名称并指定我们感兴趣的属性。正是这个值（实际上是对它的引用）将由 `Game::queries` 构建并使用，以应用修饰符并返回最终的 `value`。

现在，让我们继续定义 `Creature`。它与我们之前的定义非常相似。在字段方面唯一的区别是增加了一个对 `Game` 的引用：

```
class Creature
{
Game& game;
int attack, defense;
public:
string name;
Creature(Game& game, ...) : game{game}, ... { ... }
// 其他成员在此
};
```

请注意，`attack` 和 `defense` 现在是私有的。这意味着要获取*最终*（修饰后）的攻击值，你需要调用一个单独的 getter 函数，例如：

```
int Creature::get_attack() const
{
Query q{ name, Query::Argument::attack, attack };
game.queries(q);
return q.result;
}
```

这就是神奇之处！我们不是简单地返回一个值或静态地应用某个基于指针的链，而是创建一个带有正确参数的 `Query`，然后将查询发送给订阅了 `Game::queries` 的组件处理。每个订阅的组件都有机会修改基准的 `attack` 值。

现在让我们实现修饰符。同样，我们将创建一个基类，但这次它不会包含 `handle()` 方法：

```
class CreatureModifier
{
Game& game;
Creature& creature;
public:
CreatureModifier(Game& game, Creature& creature)
: game(game), creature(creature) {}
};
```

修饰符基类并不特别有趣。事实上，你完全可以不使用它，因为它所做的只是确保构造函数使用正确的参数调用。但既然我们采用了这种方法，现在让我们继承 `CreatureModifier`，看看如何执行实际的修改：

```
class DoubleAttackModifier : public CreatureModifier
{
connection conn;
public:
DoubleAttackModifier(Game& game, Creature& creature)
: CreatureModifier(game, creature)
{
conn = game.queries.connect(&
{
if (q.creature_name == creature.name &&
q.argument == Query::Argument::attack)
q.result *= 2;
});
}
~DoubleAttackModifier() { conn.disconnect(); }
};
```

所有魔法都发生在构造函数（和析构函数）中；不需要额外的方法。在构造函数中，我们使用 `Game` 引用来获取 `Game::queries` 信号并连接到它，指定一个将攻击力翻倍的 lambda 表达式。自然，lambda 表达式必须进行一些检查：我们需要确保我们正在增强正确的生物（通过名称比较），并且我们关注的属性确实是 `attack`。这两条信息都保存在 `Query` 引用中，以及我们修改的初始 `result` 值。

我们还注意存储信号连接，以便在对象销毁时断开连接。这样，我们可以临时应用修饰符，并在修饰符超出作用域时让其失效。

将所有内容整合在一起，我们得到以下代码：

```
Game game;
Creature goblin{ game, "Strong Goblin", 2, 2 };
cout << goblin;
// name: Strong Goblin attack: 2 defense: 2
{
DoubleAttackModifier dam{ game, goblin };
cout << goblin;
// name: Strong Goblin attack: 4 defense: 2
}
cout << goblin;
// name: Strong Goblin attack: 2 defense: 2
```

这里发生了什么？在修改之前，哥布林是 2/2 的属性。然后，我们创建了一个作用域，在该作用域内，哥布林受到 `DoubleAttackModifier` 的影响，因此在该作用域内，它是一个 4/2 的生物。一旦我们退出作用域，修饰符的析构函数被触发，它将自己从代理中断开，从而在查询时不再影响数值。因此，哥布林再次恢复为 2/2 的生物。

## 总结

责任链是一种非常简单的设计模式，它允许组件依次处理命令（或查询）。CoR 最简单的实现是简单地创建一个指针链，理论上，你可以用一个普通的 `vector` 或 `list`（如果需要快速删除）来替换它。

一个更复杂的代理链实现，同时利用了中介者和观察者模式，允许我们在事件（信号）上处理查询，让每个订阅者修改最初传递的对象（这是一个贯穿整个链的单一引用），然后将最终值返回给客户端。

脚注 1

