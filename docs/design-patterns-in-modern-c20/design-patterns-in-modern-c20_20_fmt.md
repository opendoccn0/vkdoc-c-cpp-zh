# 中介者

我们编写的大部分代码中，不同的组件（类）通过直接引用或指针相互通信。然而，在某些情况下，你并不希望对象感知到彼此的存在。或者，也许你`确实`希望它们相互感知，但你仍然不希望它们通过指针或引用进行通信，因为这些指针或引用可能会失效，而你最不希望发生的事情就是解引用一个`nullptr`。

中介者设计模式是一种促进组件间通信的机制。自然，中介者本身需要被每个参与的组件所访问，这意味着它应该是一个全局的`static`变量，或者，作为一种替代方案，只是一个注入到每个组件中的引用。

## 聊天室

典型的互联网聊天室是中介者设计模式的经典示例，因此在我们转向更复杂的例子之前，先来实现它。

聊天室中参与者的最简实现可以简单如下：

```cpp
struct Person
{
  string name;
  ChatRoom* room{nullptr};
  vector chat_log;
  Person(const string& name);
  void receive(const string& origin, const string& message);
  void say(const string& message) const;
  void pm(const string& who, const string& message) const;
};
```

我们有一个包含 `name`（用户 ID）、聊天记录以及指向所在 `ChatRoom` 的指针的 `Person` 结构体。它有一个构造函数和三个成员函数，具体如下：

*   `receive()` 用于接收消息。通常，该函数会在用户屏幕上显示消息，并将其添加到聊天记录中。请注意，不同用户的聊天记录可能截然不同。

*   `say()` 允许用户向房间内的所有人广播消息。

*   `pm()` 是私信功能。你需要指定消息接收者的名称。

`say()` 和 `pm()` 都只是将操作转发给聊天室。说到聊天室，让我们实际实现一下 `ChatRoom`——它并不特别复杂：

```cpp
struct ChatRoom
{
  vector people; // 假设只追加
  void join(Person* p);
  void broadcast(const string& origin, const string& message);
  void message(const string& origin, const string& who,
               const string& message);
};
```

对于实际存储聊天室参与者列表，是使用指针、引用还是 `shared_ptr`，最终由你决定：唯一的限制是 `vector<>` 不能存储引用。我在这里决定使用指针。`ChatRoom` 的 API 非常简单：

*   `join()` 让一个人加入房间。我们不会实现 `leave()`，而是将这个概念推迟到本章后续的示例中。

*   `broadcast()` 将消息发送给除最初发送者之外的所有人。

*   `message()` 发送一条私信。

`join()` 的实现如下：

```cpp
void ChatRoom::join(Person* p)
{
  string join_msg = p->name + " joins the chat";
  broadcast("room", join_msg);
  p->room = this;
  people.push_back(p);
}
```

就像经典的 IRC 聊天室一样，我们会向房间内的所有人广播有人加入的消息。这里的 `origin` 被指定为 `"room"`，而不是加入者本人。然后我们设置该人的 `room` 指针，并将其添加到房间的人员列表中。

现在，让我们看看 `broadcast()` 成员函数。这是将消息发送给每个房间参与者的地方。请记住，每个参与者都有自己的 `Person::receive()` 函数来处理消息，因此实现相对简单：

```cpp
void ChatRoom::broadcast(const string& origin, const string& message)
{
  for (auto p : people)
    if (p->name != origin)
      p->receive(origin, message);
}
```

是否要阻止广播消息转发给自己是一个值得商榷的问题，但我在这里主动避免了这种情况。不过，其他所有人都会收到消息。

最后，这是使用 `message()` 实现的私信功能：

```cpp
void ChatRoom::message(const string& origin,
                       const string& who, const string& message)
{
  auto target = find_if(begin(people), end(people),
    & { return p->name == who; });
  if (target != end(people))
  {
    (*target)->receive(origin, message);
  }
}
```

这会在 `people` 列表中搜索收件人，如果找到收件人（因为谁知道呢，他们可能已经离开了房间），则将消息发送给该人。

回到 `Person` 的 `say()` 和 `pm()` 实现，如下所示：

```cpp
void Person::say(const string& message) const
{
  room->broadcast(name, message);
}
void Person::pm(const string& who, const string& message) const
{
  room->message(name, who, message);
}
```

至于 `receive()`，嗯，这是一个在屏幕上显示消息并将其添加到聊天记录的好地方。

```cpp
void Person::receive(const string& origin, const string& message)
{
  string s{ origin + ": \"" + message + "\"" };
  cout << "[" << name << "'s chat session] " << s << "\n";
  chat_log.emplace_back(s);
}
```

我们在这里多走了一步，不仅显示消息来自谁，还显示我们当前所在的聊天会话是谁的——这对于诊断谁在何时说了什么会很有用。

以下是我们要运行的场景：

```cpp
ChatRoom room;
Person john{ "john" };
Person jane{ "jane" };
room.join(&john);
room.join(&jane);
john.say("hi room");
jane.say("oh, hey john");
Person simon("simon");
room.join(&simon);
simon.say("hi everyone!");
jane.pm("simon", "glad you could join us, simon");
```

以下是程序产生的输出：

```
[john's chat session] room: "jane joins the chat"
[jane's chat session] john: "hi room"
[john's chat session] jane: "oh, hey john"
[john's chat session] room: "simon joins the chat"
[jane's chat session] room: "simon joins the chat"
[john's chat session] simon: "hi everyone!"
[jane's chat session] simon: "hi everyone!"
[simon's chat session] jane: "glad you could join us, simon"
```

请参见图 17-1 以直观了解此聊天会话中涉及的调用。

![../images/465539_2_En_17_Chapter/465539_2_En_17_Fig1_HTML.jpg](img/465539_2_En_17_Fig1_HTML.jpg)

图 17-1

可视化的聊天会话

## 带事件的中介者

在聊天室的例子中，我们遇到了一个一致的主题：每当有人发布消息时，参与者都需要得到通知。这似乎是观察者模式的完美应用场景（本书后续会讨论）：中介者拥有一个所有参与者共享的事件；参与者可以订阅该事件以接收通知，也可以触发该事件，从而引发上述通知。

C++ 本身并未内置事件（与 C# 等语言不同），因此我们将在本演示中使用一个库解决方案。`Boost.Signals2` 为我们提供了所需的功能，尽管术语略有不同：我们通常谈论的是`信号`（生成通知的对象）和`槽`（处理通知的函数）。

我们不再重做聊天室，而是来看一个更简单的例子：想象一场足球比赛，有球员和一名足球教练。当教练看到自己的球队得分时，自然会想祝贺球员。当然，他们需要一些关于事件的信息，比如`谁`进了球，以及他们到目前为止进了多少球。

我们可以为任何类型的事件数据引入一个基类：

```cpp
struct EventData
{
  virtual ~EventData() = default;
  virtual void print() const = 0;
};
```

我添加了 `print()` 函数，以便每个事件都可以打印到命令行，还添加了一个虚析构函数，让 ReSharper 不再抱怨。现在，我们可以从这个类派生，以存储一些与进球相关的数据：

```cpp
struct PlayerScoredData : EventData
{
  string player_name;
  int goals_scored_so_far;
  PlayerScoredData(const string& player_name,
                   const int goals_scored_so_far)
      : player_name(player_name),
        goals_scored_so_far(goals_scored_so_far) {}
  void print() const override
  {
    cout << player_name << " has scored! (their "
         << goals_scored_so_far << " goal)" << "\n";
  }
};
```

我们将再次构建一个中介者，但它将`没有任何行为`！有了事件驱动的架构，这些行为就不再需要了：

```cpp
struct Game
{
  signal events; // observer
};
```

实际上，你甚至可以只用一个全局的 `signal` 变量，完全不用创建 `Game` 类，但我们在这里遵循的是最小惊讶原则，如果将一个 `Game&` 注入到某个组件中，我们就知道那里存在一个清晰的依赖关系。

现在我们可以构建 `Player` 类。一个球员拥有姓名、比赛中的进球数，当然还有对中介者 `Game` 的引用：

```cpp
struct Player
{
  string name;
  int goals_scored = 0;
  Game& game;
  Player(const string& name, Game& game)
      : name(name), game(game) {}
  void score()
  {
    goals_scored++;
    PlayerScoredData ps{name, goals_scored};
    game.events(&ps);
  }
};
```

`Player::score()` 是这里有趣的函数：它使用 `events` 信号创建一个 `PlayerScoredData` 并将其发布给所有订阅者查看。谁会收到这个事件？当然是`教练`：

```cpp
struct Coach
{
  Game& game;
  explicit Coach(Game& game) : game(game)
  {
    // celebrate if player has scored (e);
    if (ps && ps->goals_scored_so_far player_name
         << "\n";
    }
  }
};
```

`Coach` 类的实现很简单；我们的教练甚至没有名字。但我们确实为它提供了一个构造函数，在其中创建了对 `game.events` 的订阅，这样每当有事情发生时，教练就能在提供的 lambda（槽）中处理事件数据。

注意，lambda 的参数类型是 `EventData*`——我们不知道是球员进球了还是被罚下了，所以我们需要 `dynamic_cast`（或类似的机制）来确定我们得到了正确的类型。

有趣的是，所有魔法都发生在设置阶段：无需为特定信号显式注册槽。客户端可以自由地使用构造函数创建对象，然后当球员进球时，通知就会被发送：

```cpp
Game game;
Player player{ "Sam", game };
Coach coach{ game };
player.score();
player.score();
player.score(); // ignored by coach
```

这将产生以下输出：

```
coach says: well done, Sam
coach says: well done, Sam
```

输出只有两行，因为在第三个进球时，教练已经不再印象深刻了。

## 服务总线作为中介者

我们对中介者的两次讨论都集中在本质上是同步的实现上：当一个组件生成某种事件时，同一执行线程上的另一个组件会处理它。这在现实世界中并非如此运作。例如，在聊天室中，聊天室参与者位于世界不同角落，而聊天室本身托管在某个中央服务器上。参与者异步地、在独立进程中发送消息并接收回复。

在实践中，你所拥有的是某种形式的双向通信，它利用了比编程语言本身提供的多得多的功能。例如，在互联网上的通用通信中，这可能会通过使用 WebSocket 来实现，这是一种在 TCP 连接上提供全双工（即双向）通信通道的机制。在企业消息交换系统中，中介者会利用任何用于发送消息的底层技术：比如 Microsoft 消息队列（MSMQ）、Azure 服务总线或类似的东西。

一旦这些通信形式变得异步，我们就会遇到另一个问题：我们如何知道消息已被送达？在我们的同步调用示例中，我们可以确定，但在你发出消息的设置中，你需要一种确保`持久性`的机制：换句话说，你需要确保，即使发生断电导致某个参与者离线，消息仍然会持久保存在某处，并一直保留到应该处理它的人重新上线。这由诸如事务性消息队列之类的独立机制来保证。

当然，有时你根本不在乎。你将消息发送到虚空之中，如果它们丢失了，那也只能自认倒霉。

## 总结

中介者设计模式本质上提出引入一个中间组件，系统中的每个组件都持有对该组件的引用，并可以通过它相互通信。通信可以通过标识符（用户名、唯一 ID 等）进行，而不是直接的内存地址。

中介者最简单的实现是一个成员列表和一个遍历该列表并执行其预期操作的函数——无论是对列表中的每个元素还是有选择性地执行。

更复杂的中介者实现可以使用事件，允许参与者订阅（和取消订阅）系统中发生的事情。这样，从一个组件发送到另一个组件的消息可以被视为事件。在这种设置中，参与者如果对某些事件不再感兴趣，或者即将完全离开系统，也很容易取消订阅这些事件。