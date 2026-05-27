# 23. 模板方法

策略模式和模板方法模式非常相似，以至于就像工厂模式一样，我很想将它们合并成一个“骨架方法”设计模式。但我将克制住这种冲动。

策略模式和模板方法模式的区别在于：策略模式使用组合（无论是静态还是动态），而模板方法模式使用继承。但核心原则——在一个地方定义算法的骨架，在其他地方定义其实现细节——保持不变，这再次遵循了开闭原则。

## 游戏模拟

大多数棋盘游戏都非常相似：游戏开始（进行某种设置），玩家轮流行动直到决出胜负，然后宣布获胜者。无论游戏是什么——国际象棋、跳棋或其他——我们都可以按如下方式定义算法：

```cpp
class Game
{
void run()
{
start();
while (!have_winner())
take_turn();
cout << "Player " << get_winner() << " wins.\n";
}
};
```

如你所见，运行游戏的`run()`方法只是调用了一组其他方法。这些方法是纯虚函数，并且具有`protected`可见性，因此它们不会被意外地单独调用：

```cpp
protected:
virtual void start() = 0;
virtual bool have_winner() = 0;
virtual void take_turn() = 0;
virtual int get_winner() = 0;
```

公平地说，其中一些方法，尤其是返回`void`的方法，不一定必须是纯虚函数。例如，如果某些游戏没有显式的`start()`过程，那么将`start()`设为纯虚函数就违反了接口隔离原则（ISP），因为不需要它的成员仍然必须实现它。在第 22 章“策略”中，我们特意创建了一个包含虚拟空操作方法的策略，但对于模板方法，情况并非如此明确。

现在，除了这些成员之外，我们还可以拥有一些与所有游戏相关的`public`成员——玩家数量和当前玩家的索引：

```cpp
class Game
{
public:
explicit Game(int number_of_players)
: number_of_players{number_of_players} {}
protected:
int current_player{ 0 };
int number_of_players;
}; // 其他成员已省略
```

从这里开始，`Game`类可以被扩展以实现国际象棋游戏：

```cpp
class Chess : public Game
{
public:
explicit Chess() : Game{ 2 } {}
protected:
void start() override {}
bool have_winner() override { return turns == max_turns; }
void take_turn() override
{
turns++;
current_player = (current_player + 1) % number_of_players;
}
int get_winner() override { return current_player;}
private:
int turns{ 0 }, max_turns{ 10 };
};
```

国际象棋游戏涉及两名玩家，因此将其传入构造函数。然后我们重写所有必要的函数，实现一些非常简单的模拟逻辑，让游戏在十回合后结束。以下是输出结果：

```
Starting a game of chess with 2 players

玩家 1 完成第 9 回合
玩家 0 获胜。
```

基本上就是这样了！

## 函数式模板方法

虽然经典的模板方法模式利用了继承，但现代 C++也允许函数式的变体。在这种情况下，策略模式和模板方法模式之间的界限变得非常模糊，因为在这两种模式中，我们本质上讨论的都是高阶函数。

模板方法的函数式方法就是简单地定义一个独立的`run_game()`函数，它将模板化的部分作为参数传入。一如既往，在定义高阶函数时，我们有两种选择：

*   将接受的函数强类型化为函数指针、`std::function`或类似结构。
*   使用模板来松散地定义参数。这允许我们传入各种结构，从函数对象到 lambda 表达式，作为参数。

我们的函数式定义仍然会包含一个用于收集游戏相关信息的结构体：

```cpp
struct GameState
{
int current_player, winning_player;
int number_of_players;
};
```

现在我们像之前一样定义模板方法，唯一的区别是它不属于任何类，因此，不再使用旨在被重写的成员，所有这些成员都变成了模板参数：

```cpp
template <typename FnStartAction, typename FnTakeTurnAction, typename FnHaveWinnerAction>
void run_game(GameState initial_state,
FnStartAction start_action,
FnTakeTurnAction take_turn_action,
FnHaveWinnerAction have_winner_action)
{
GameState state = initial_state;
start_action(state);
while (!have_winner_action(state))
{
take_turn_action(state);
}
cout << "Player " << state.winning_player << " wins.\n";
}
```

我们的`run_game()`函数接收初始状态和一组函数或类函数对象。这些可以在任何地方定义——你可以使用像函数对象这样重量级的结构，但也很容易定义几个 lambda 函数：

```cpp
int turn{0}, max_turns{10};
GameState state{0, -1, 2};
auto start = [](GameState& s)
{
cout << "Starting a game of chess with " <<
s.number_of_players << " players\n";
};
auto take_turn = [&]()
{
cout << "Turn " << turn++ << " taken by player "
<< s.current_player << "\n";
s.current_player = (s.current_player + 1) % s.number_of_players;
s.winning_player = s.current_player;
};
auto have_winner = [&]()
{
return turn == max_turns;
};
```

注意，我们还定义了一些我们的 lambda 函数使用的额外状态（特定于我们的模拟）。所有这些组装好后，我们就可以调用我们的模板方法了：

```cpp
run_game(state, start, take_turn, have_winner);
```

这个程序的输出与之前完全相同。

## 总结

与使用组合从而分支为静态和动态变体的策略模式不同，模板方法使用继承，因此它只能是静态的，因为一旦对象被构造，就无法篡改其继承特性。

模板方法中唯一的设计决策是，你希望模板方法使用的方法是纯虚函数，还是实际上有一个函数体，即使这个函数体是空的。如果你预见到某些方法对于某些继承者来说是不必要的，那就把它们做成空操作（no-op）方法。

模板方法的函数式变体模糊了策略模式和模板方法模式之间的界限，因为它不利用面向对象编程。它不像面向对象变体那样用户友好，因为它没有将相关函数分组，也没有提供默认的空操作存根，这些存根可以在必要时才被重写。最后，基于模板的实现更加不友好，因为它没有在函数体中指定所需的函数签名。