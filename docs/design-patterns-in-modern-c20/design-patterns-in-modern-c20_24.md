# 21. 状态

我必须承认：我的行为受我的状态支配。如果睡眠不足，我会有点疲惫。如果我喝了酒，我就不会开车。这些都是*状态*，它们支配着我的行为：我的感受，我能做什么和不能做什么。

当然，我可以从一种状态转换到另一种状态。我可以去喝杯咖啡，这会将我从困倦状态转变为清醒状态（我希望如此！）。所以我们可以把咖啡看作一个*触发器*，它促使我从困倦状态转换到刚刚清醒的状态。这里，让我笨拙地为你说明一下：^(³⁶)

```
coffee
sleepy --------> alert
```

因此，状态设计模式是一个非常简单的想法：状态控制行为，状态可以改变，唯一悬而未决的问题是*谁*来触发状态改变。

从根本上说，有两种方式：

*   状态是带有行为的实际类，这些行为将实际状态从一种切换到另一种。
*   状态和转换只是枚举。我们有一个称为*状态机*的特殊组件来执行实际的转换。

这两种方法都是可行的，但第二种方法才是最常见的。我们将对两者都进行探讨，但我必须承认我会对第一种方法一带而过，因为这不是人们通常的做法。



## 状态驱动的状态转换

我们先从一个最简单的例子开始：电灯开关。它只能处于*开*和*关*两种状态。我们将构建一个模型，其中任何状态都能切换到其他状态：虽然这反映了状态设计模式的“经典”实现（如 GoF 书中所描述），但这并不是我推荐的做法。

首先，我们来建模电灯开关。它只需要一个指向当前状态的指针，以及某种从一种状态切换到另一种状态的方法：

```
class LightSwitch
{
State *state{nullptr};
public:
LightSwitch()
{
state = new OffState();
}
void set_state(State* state)
{
this->state = state;
}
};
```

这一切看起来非常合理。现在我们可以定义`State`，在这个特定例子中，它将是一个具体的类。

```
struct State
{
virtual void on(LightSwitch *ls)
{
cout << "灯已经亮了\n";
}
virtual void off(LightSwitch *ls)
{
cout << "灯已经关了\n";
}
};
```

这个实现远非直观，以至于我们需要慢慢仔细地讨论它，因为从一开始，`State`类的设计就毫无道理。

首先，`State`不是抽象的！你可能会认为，一个你无法（或没有理由！）到达的状态应该是抽象的。但它不是。

其次，`State`允许从一种状态切换到另一种状态。这……对于一个理性的人来说，毫无意义。想象一下电灯开关：是开关在改变状态。状态本身不应该改变*自身*，然而这里看起来它恰恰就是这么做的。

第三，也许最令人困惑的是，`State::on/off`的默认行为声称我们*已经*处于这个状态！当我们实现完这个例子的其余部分时，这一点会稍微变得清晰一些。

现在我们实现开和关两种状态：

```
struct OnState : State
{
OnState() { cout << "灯亮了\n"; }
void off(LightSwitch* ls) override;
};
struct OffState : State
{
OffState() { cout << "灯灭了\n"; }
void on(LightSwitch* ls) override;
};
```

`OnState::off`和`OffState::on`的实现允许状态自身切换到另一个状态！代码如下：

```
void OnState::off(LightSwitch* ls)
{
cout set_state(new OffState());
delete this;
} // OffState::on 同理
```

这就是状态切换发生的地方。这个实现包含了一个奇怪的`delete this`调用，这在现实世界的 C++中并不常见。`delete this`对状态的初始分配位置做了一个非常危险的假设。这个例子可以用智能指针重写，但使用普通指针和堆分配清楚地表明了状态在这里被主动销毁。如果状态有析构函数，它会被触发，你可以在这里执行额外的清理工作。

当然，我们也希望开关本身能够切换状态，代码如下：

```
class LightSwitch
{
...
void on() { state->on(this); }
void off() { state->off(this); }
};
```

所以，综合起来，我们可以运行以下场景：

```
LightSwitch ls; // 灯灭了
ls.on();        // 正在开灯...
// 灯亮了
ls.off();       // 正在关灯...
// 灯灭了
ls.off();       // 灯已经关了
```

我必须承认：我不喜欢这种方法，因为它不直观。当然，状态可以被通知（观察者模式）我们正在进入它。但是，状态自身切换到另一个状态的想法——也就是 GoF 书中状态模式的“经典”实现——似乎并不特别令人满意。

如果我们笨拙地说明从`OffState`到`OnState`的转换，它需要被表示为：

```
LightSwitch::on() -> OffState::on()
OffState -------------------------------------> OnState
```

另一方面，从`OnState`到`OnState`的转换使用了基类`State`，它会告诉你已经处于该状态：

```
LightSwitch::on() -> State::on()
OnState ----------------------------------> OnState
```

这里给出的例子可能看起来特别刻意，所以我们现在将看另一个手工搭建的设置，其中状态和转换被简化为枚举成员。

## 手工状态机

让我们尝试为一个典型的电话通话定义一个状态机。首先，我们将描述电话的状态：

```
enum class State
{
off_hook,
connecting,
connected,
on_hold,
on_hook
};
```

现在我们也可以定义状态之间的转换，同样作为一个`enum class`：

```
enum class Trigger
{
call_dialed,
hung_up,
call_connected,
placed_on_hold,
taken_off_hold,
left_message,
stop_using_phone
};
```

现在，这个状态机的确切*规则*，即哪些转换是可能的，需要被存储在某处。

```
map>> rules;
```

这有点笨拙，但本质上，映射的键是我们*从*哪个`State`转移，值是一组`Trigger-State`对，表示在该状态下可能的触发条件以及使用该触发条件后进入的状态。

让我们初始化这个数据结构：

```
rules[State::off_hook] = {
{Trigger::call_dialed, State::connecting},
{Trigger::stop_using_phone, State::on_hook}
};
rules[State::connecting] = {
{Trigger::hung_up, State::off_hook},
{Trigger::call_connected, State::connected}
};
// 更多规则在此
```

我们还需要一个起始状态，如果我们希望状态机在到达某个状态后停止执行，我们还可以添加一个退出（终止）状态：

```
State currentState{ State::off_hook },
exitState{ State::on_hook };
```

完成这些之后，我们不一定需要构建一个单独的组件来实际运行（我们使用术语*编排*）状态机。例如，如果我们想构建一个电话的交互模型，我们可以这样做：

```
while (true)
{
cout > input;
if (input  rules[currentState].size())
{
cout << "选项不正确。请重试。" << "\n";
goto select_trigger;
}
currentState = rules[currentState][input].second;
if (currentState == exitState) break;
}
```

首先，是的，我确实使用了`goto`；这是一个很好的例子，说明它在何处是合适的。至于算法本身，我们让用户选择当前状态下的一个可用触发条件（`operator <<`已经在后台为`State`和`Trigger`实现了），并且，如果触发条件有效，我们就通过之前创建的`rules`映射转换到该状态。

最后，如果我们到达的状态是退出状态，我们就跳出循环。以下是程序的一个示例交互：

```
电话当前处于挂机状态
选择一个触发条件：
0\. 拨号
1\. 挂断电话

电话当前正在连接中
选择一个触发条件：
0\. 挂断
1\. 通话已连接

电话当前已连接
选择一个触发条件：
0\. 留言
1\. 挂断
2\. 保持通话

电话当前处于保持状态
选择一个触发条件：
0\. 取消保持
1\. 挂断

电话当前处于挂机状态
选择一个触发条件：
0\. 拨号
1\. 挂断电话

我们已结束使用电话
```

这个手工打造的状态机的主要优点是它非常容易理解：状态和转换是普通的枚举，转换集定义在一个简单的`std::map`中，而开始和结束状态是简单的变量。



## 基于 Switch 的状态机

在我们对状态机的探索中，从用类表示状态这一不必要复杂的经典示例，到用枚举成员表示状态的手工示例，现在我们体验最后一步退化：不再为转换使用专用数据类型。

但我们的简化不会止步于此：我们将不再从一个方法调用跳转到另一个，而是将自己限制在一个无限循环的 `switch` 语句中，通过状态的变化来检查状态并执行转换。

我希望你考虑的场景是一个密码锁。该锁有一个四位数的密码（例如 `1234`），你一次输入一位数字。在输入密码时，如果输错，你会得到 `"FAILED"` 输出；但如果所有数字都输入正确，你会得到 `"UNLOCKED"` 并退出状态机。

我们仍然使用枚举来编码状态：

```
enum class State
{
locked,
failed,
unlocked
};
```

我们想要运行的整个场景可以放在一个代码清单中：

```
const string code{"1274"};
auto state{State::locked};
string entry;
while (true)
{
switch (state)
{
case State::locked:
{
entry += (char)getchar();
getchar(); // 消耗回车
if (entry == code)
{
state = State::unlocked;
break;
}
if (!code.starts_with(entry))
{
state = State::failed;
}
break;
}
case State::failed:
cout << "FAILED\n";
return;
case State::unlocked:
cout << "UNLOCKED\n";
return;
}
}
```

以下是使用正确密码时的示例交互：

```

UNLOCKED
```

以下是在密码输入过程中出错时的交互：

```

FAILED
```

如你所见，这仍然是一个状态机，尽管它缺乏任何结构。你无法从顶层审视它并判断所有可能的状态和转换是什么。除非你仔细检查代码，否则不清楚转换是如何发生的——而且我们很幸运这里没有 `goto` 语句在 case 之间跳转！

这种基于 Switch 的状态机方法适用于状态和转换数量非常少的场景。它在结构、可读性和可维护性方面有所欠缺，但如果你需要快速实现一个状态机，并且懒得将所有转换规则作为单独的数据结构列出，它可以作为一个快速补丁。

总的来说，这种方法不可扩展且难以管理，因此我不建议在生产代码中使用它。唯一的例外是，如果这样的机器是基于某个外部模型通过代码生成创建的。

## 使用 Boost.MSM 的状态机

在现实世界中，状态机更加复杂。有时，你希望在到达某个状态时执行某些操作。其他时候，你希望转换是*有条件*的，也就是说，你希望仅当满足某个条件谓词时才发生转换。

当使用 Boost.MSM（元状态机）时，这是一个属于 Boost 库的状态机库，你的状态机是一个通过 CRTP 继承自 `state_machine_def` 的类：

```
struct PhoneStateMachine : state_machine_def
{
bool angry{ false };
```

我添加了一个 `bool` 值，表示呼叫者是否生气（因为被搁置）；稍后我们会用到它。现在，每个状态也可以驻留在状态机中，并且需要继承自 `state` 类：

```
struct OffHook : state {};
struct Connecting : state
{
template 
void on_entry(Event const& evt, FSM&)
{
cout << "We are connecting..." << endl;
}
// also on_exit
};
// other states omitted
```

如你所见，状态还可以定义进入或退出特定状态时发生的行为。

你也可以定义在转换时执行的行为（而不是在到达某个状态时）。转换也是类，但它们不需要继承任何东西；相反，它们需要提供一个具有特定签名的 `operator()`：

```
struct PhoneBeingDestroyed
{
template 
void operator()(EVT const&, FSM&, SourceState&, TargetState&)
{
cout << "Phone breaks into a million pieces" << endl;
}
};
```

你可能已经猜到，这些参数提供了对状态机以及你正在转换的源状态和目标状态的引用。

最后，我们有*守卫条件*：它们决定了我们是否能够首先使用某个转换。现在，我们的布尔变量 `angry` 不是 MSM 可用的形式，所以我们需要包装它：

```
struct CanDestroyPhone
{
template 
bool operator()(EVT const&, FSM& fsm, SourceState&, TargetState&)
{
return fsm.angry;
}
};
```

这定义了一个名为 `CanDestroyPhone` 的守卫条件，我们稍后可以在定义状态机时使用它。

为了定义状态机规则，Boost.MSM 使用 MPL（元编程库）。具体来说，转换表被定义为一个 `mpl::vector`，每一行依次包含：

*   源状态
*   转换
*   目标状态
*   可选的要执行的动作
*   可选的守卫条件

因此，有了所有这些，我们可以定义一些电话呼叫规则如下：

```
struct transition_table : mpl::vector ,
Row,
Row,
Row
> {};
```

我们的 `transition_table` 的最后一行最有趣：它指定我们只能在满足 `CanDestroyPhone` 守卫条件的情况下尝试销毁电话，并且当电话实际被销毁时，应执行 `PhoneBeingDestroyed` 动作。

与状态不同，像 `CallDialed` 这样的转换是可以在状态机类*外部*定义的类。它们不必继承任何基类，并且可以很容易地为空，但它们必须是类型。

现在，我们还可以添加一些其他内容。首先，我们添加起始条件，由于我们使用的是 Boost.MSM，起始条件是一个 `typedef`，而不是一个变量：

```
typedef OffHook initial_state;
```

最后，我们可以定义在没有可能的转换时执行的动作。这种情况可能发生！例如，在你摔碎电话后，你就不能再使用它了，对吧？

```
template 
void no_transition(Event const& e, FSM&, int state)
{
cout << "No transition from state " << state_names[state]
<< " on event " << typeid(e).name() << endl;
}
```

Boost MSM 将状态机分为前端（我们刚刚编写的部分）和后端（运行它的部分）。使用后端 API，我们可以从我们的状态机定义构造状态机：

```
msm::back::state_machine phone;
```

现在，假设存在一个仅打印当前状态的 `info()` 函数，我们可以尝试编排以下场景：

```
info(); // 电话当前处于挂断状态
phone.process_event(CallDialed{}); // 我们正在连接...
info(); // 电话当前正在连接
phone.process_event(CallConnected{});
info(); // 电话当前已连接
phone.process_event(PlacedOnHold{});
info(); // 电话当前处于等待状态
phone.process_event(PhoneThrownIntoWall{});
// 电话碎成一百万片
info(); // 电话当前已销毁
phone.process_event(CallDialed{});
// 从销毁状态没有针对事件 struct CallDialed 的转换
```

这就是如何定义一个更复杂、工业级强度的状态机。



## 摘要

首先，值得强调的是，Boost.MSM 是 Boost 库中两种可选的状态机实现之一，另一种是 Boost.Statechart。我确信市面上还有许多其他状态机实现。

其次，状态机远不止于此。例如，许多库支持*层次化*状态机的概念：比如，`Sick`（生病）状态可以*包含*多个不同的子状态，如`Flu`（流感）或`Chickenpox`（水痘）。如果你处于`Flu`状态，那么你也被视为处于`Sick`状态。

最后，值得再次强调的是，现代状态机与原始形式的状态设计模式之间已相去甚远。重复的 API（例如，`LightSwitch::on/off` 与 `State::on/off`）以及自删除操作的存在，都是明确的代码坏味道。请不要误解——这种方法确实可行，但它既不直观又繁琐。

脚注 1

