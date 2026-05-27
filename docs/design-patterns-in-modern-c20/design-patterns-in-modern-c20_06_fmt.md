# 5. 单例模式

> “在讨论要舍弃哪些模式时，我们发现我们仍然爱它们全部。（其实不是——我赞成舍弃单例模式。它的使用几乎总是一种设计坏味道。）”
>
> ——埃里希·伽玛

单例模式是设计模式（相当有限的）历史上最令人讨厌的设计模式。然而，仅仅这样说，并不意味着你不应该使用单例：马桶刷也不是最令人愉快的工具，但有时它确实是必要的。

单例设计模式源于一个非常简单的想法：你的应用程序中应该只有一个特定组件的实例。例如，一个将数据库加载到内存并提供只读接口的组件是单例模式的主要候选者，因为存储多个相同的数据集确实没有意义，只会浪费内存。事实上，你的应用程序可能受到限制，以至于两个或更多数据库实例根本无法放入内存，或者会导致内存不足，从而导致程序出现故障。

## 单例作为全局对象

解决此问题最直接的方法就是约定不再实例化该对象超过一次：

```cpp
struct Database
{
/**
* \brief 请不要创建多个实例。
*/
Database() {}
};
```

这种方法的问题在于，除了你的开发者同事可能直接忽略这个建议之外，对象还可能以不易察觉的方式被创建，使得对构造函数的调用不那么明显。这可能是任何情况——拷贝构造/赋值、`make_unique()` 调用，或者使用 IoC 容器。

脑海中浮现的最直接的想法是提供一个单一的静态全局对象：

```cpp
static Database database{};
```

全局静态对象的问题在于，它们在不同编译单元中的初始化顺序是未定义的。这可能导致不良后果，例如一个全局对象引用了另一个尚未初始化的全局对象。此外还有可发现性的问题：客户端如何知道存在一个全局变量？发现类相对容易一些，因为 `转到类型` 给出的结果集比在 `::` 之后进行自动补全要小得多。

缓解这个问题的一种方法是提供一个全局（或成员）函数，该函数暴露所需的对象：

```cpp
Database& get_database()
{
static Database database;
return database;
}
```

可以调用此函数来获取对数据库的引用。但是，你应该注意，自 C++11 起才保证其线程安全性，并且你应该检查你的编译器是否真的准备好在静态对象初始化期间插入锁以防止并发访问。

当然，这种情况很容易变糟：如果 `Database` 决定在其析构函数中使用其他同样暴露的单例，程序很可能会崩溃。这引发了一个更具哲学性的问题：单例引用其他单例是否合适？

## 经典实现

先前实现中完全被忽略的一个方面是阻止额外对象的构造。拥有一个全局静态的 `Database` 并不能真正阻止任何人创建另一个实例。

我们可以轻松地让那些想要创建多个对象实例的人日子不好过——只需在构造函数中放置一个静态计数器，并在值递增时 `throw` 异常：

```cpp
struct Database
{
Database()
{
static int instance_count {0};
if (++instance_count > 1)
throw exception("Cannot make >1 database!");
}
};
```

这是一种特别不友好的解决问题的方法：尽管它通过抛出异常来阻止创建多个实例，但它未能传达我们不希望任何人多次调用构造函数的事实。即使你为此添加了大量文档，我保证仍然会有某个可怜的家伙在某个不确定的环境中尝试多次调用它。很可能还是在生产环境中！

阻止显式构造 `Database` 的唯一方法是再次将其构造函数设为私有，并将前面提到的函数作为成员函数引入，以返回唯一的实例：

```cpp
struct Database
{
protected:
Database() { /* 执行你需要执行的操作 */ }
public:
static Database& get()
{
// 自 C++11 起线程安全
static Database database;
return database;
}
Database(Database const&) = delete;
Database(Database&&) = delete;
Database& operator=(Database const&) = delete;
Database& operator=(Database &&) = delete;
};
```

注意，我们通过隐藏构造函数并删除拷贝/移动构造函数/赋值运算符，完全消除了创建 `Database` 实例的任何可能性。在 C++11 之前的时代，你只需将拷贝构造函数/赋值设为 `private` 即可达到大致相同的效果。作为手动执行此操作的替代方案，你可能想了解一下 `boost::noncopyable`，这是一个你可以继承的类，它添加了类似的隐藏成员的定义……但它不影响移动构造/赋值。

我将再次重申，如果 `database` 依赖于其他静态或全局变量，在其析构函数中使用它们是不安全的，因为这些对象的销毁顺序是不确定的，你实际上可能正在调用已经被销毁的对象。

最后，在一个特别巧妙的技巧中，你可以将 `get()` 实现为堆分配（这样只有指针是静态的，而不是整个对象）。

```cpp
static Database& get() {
static Database* database = new Database();
return *database;
}
```

此实现依赖于 `Database` 存活到程序结束的假设，并且使用指针而不是引用确保析构函数（即使你创建了一个，如果创建了，它必须是 `public` 的）永远不会被调用。不，这段代码不会导致内存泄漏。

### 线程安全

正如我已经提到的，以之前的方式初始化单例自 C++11 起是线程安全的，这意味着如果两个线程同时调用 `get()`，我们永远不会遇到数据库被创建两次的情况。

在 C++11 之前，你会使用一种称为双重检查锁定的方法来构造单例。一个典型的实现如下所示：

```cpp
struct Database
{
// 与之前相同的成员，但随后...
static Database& instance();
private:
static boost::atomic instance;
static boost::mutex mtx;
};
Database& Database::instance()
{
Database* db = instance.load(boost::memory_order_consume);
if (!db)
{
boost::mutex::scoped_lock lock(mtx);
db = instance.load(boost::memory_order_consume);
if (!db)
{
db = new Database();
instance.store(db, boost::memory_order_release);
}
}
}
```

由于本书关注的是现代 C++，我们不再深入探讨这种方法。

## 单例模式的问题

假设我们的数据库包含一个首都城市及其人口数量的列表：

```
Tokyo

New York

... 等等
```

我们的单例数据库将要遵循的接口是：

```cpp
class Database
{
public:
virtual int get_population(const string& name) = 0;
};
```

我们有一个成员函数，用于获取指定城市的人口数量。现在，假设这个接口被一个名为 `SingletonDatabase` 的具体实现所采用，它和我们之前实现单例的方式相同：

```cpp
class SingletonDatabase : public Database
{
SingletonDatabase() { /* 从数据库读取数据 */ }
map capitals;
public:
SingletonDatabase(SingletonDatabase const&) = delete;
void operator=(SingletonDatabase const&) = delete;
static SingletonDatabase& get()
{
static SingletonDatabase db;
return db;
}
int get_population(const string& name) override
{
return capitals[name];
}
};
```

数据库的构造函数从一个文本文件中读取各个首都的名称和人口数量，并将它们存储在一个 `map` 中。`get_population()` 方法被用作访问器，用于获取指定城市的人口数量。

正如我们之前指出的，像我们定义的这个单例，其真正问题在于它在其他组件中的使用。我的意思是：假设基于上述内容，我们构建一个用于计算多个不同城市人口总和的组件：

```cpp
struct SingletonRecordFinder
{
int total_population(vector names)
{
int result = 0;
for (auto& name : names)
result += SingletonDatabase::get().get_population(name);
return result;
}
};
```

问题在于，`SingletonRecordFinder` 现在严重依赖于 `SingletonDatabase`。这给测试带来了问题：如果我们想检查 `SingletonRecordFinder` 是否正常工作，我们需要使用实际数据库中的数据，即：

```cpp
TEST(RecordFinderTests, SingletonTotalPopulationTest)
{
SingletonRecordFinder rf;
vector names{ "Seoul", "Mexico City" };
int tp = rf.total_population(names);
EXPECT_EQ(17500000 + 17400000, tp);
}
```

这是一个糟糕的单元测试。它试图读取一个真实的数据库（这通常不是你想频繁做的事情），而且它非常脆弱，因为它依赖于数据库中的具体数值。如果首尔的人口数量发生变化（也许是因为朝鲜开放了边境？），那么测试就会失败。当然，许多人在与真实数据库隔离的持续集成系统上运行测试，这使得这种方法更加不可靠。

这个测试在理念上也是不好的。记住，我们想要一个单元测试，其中我们测试的单元是 `SingletonRecordFinder`。然而，我们编写的测试并不是单元测试，而是集成测试，因为记录查找器使用了 `SingletonDatabase`，所以实际上我们是在同时测试两个系统。如果你想要的是集成测试，那倒没什么问题，但我们更希望单独测试记录查找器。

所以我们知道，我们不想在测试中使用真实的数据库。我们能否用一个我们可以在测试中控制的虚拟组件来替换数据库呢？嗯，在我们当前的设计中，这是不可能的，而正是这种不灵活性导致了单例模式的失败。

那么，我们能做什么呢？首先，我们需要停止显式地依赖 `SingletonDatabase`。因为我们只需要一个实现了 `Database` 接口的东西，所以我们可以创建一个新的 `ConfigurableRecordFinder`，它允许我们配置数据的来源：

```cpp
struct ConfigurableRecordFinder
{
explicit ConfigurableRecordFinder(Database& db)
: db{db} {}
int total_population(vector names)
{
int result = 0;
for (auto& name : names)
result += db.get_population(name);
return result;
}
Database& db;
};
```

我们现在使用 `db` 引用，而不是显式地使用单例。这让我们可以创建一个专门用于测试记录查找器的虚拟数据库：

```cpp
class DummyDatabase : public Database
{
map capitals;
public:
DummyDatabase()
{
capitals["alpha"] = 1;
capitals["beta"] = 2;
capitals["gamma"] = 3;
}
int get_population(const string& name) override {
return capitals[name];
}
};
```

现在，我们可以重写我们的单元测试，以利用这个 `DummyDatabase`：

```cpp
TEST(RecordFinderTests, DummyTotalPopulationTest)
{
DummyDatabase db{};
ConfigurableRecordFinder rf{ db };
EXPECT_EQ(4, rf.total_population(
vector{"alpha", "gamma"}));
}
```

这个测试更加健壮，因为如果实际数据库中的数据发生变化，我们不必调整单元测试的值——虚拟数据保持不变。此外，它还开辟了有趣的可能性。我们现在可以针对空数据库，或者比如说，一个大小超过可用 RAM 的数据库来运行测试。你明白我的意思。

### 每线程单例

我们之前提到了与单例构造相关的线程安全，但单例自身操作的线程安全呢？可能的情况是，不是应用程序中所有线程共享一个单例，而是每个线程需要一个单例。

每线程单例的构造与我们之前看到的相同，只是变量现在被标记为 `thread_local`：

```cpp
class PerThreadSingleton
{
PerThreadSingleton()
{
id = this_thread::get_id();
}
public:
thread::id id;
static PerThreadSingleton& get()
{
thread_local PerThreadSingleton instance;
return instance;
}
};
```

为了说明目的，我们的代码保留了线程 ID；如果你不需要，可以不保留它。现在，为了验证我们确实在每个线程中只得到一个实例，我们可以运行类似下面的代码：

```cpp
thread t1([]()
{
cout << "t1: " << PerThreadSingleton::get().id << "\n";
});
thread t2([]()
{
cout << "t2: " << PerThreadSingleton::get().id << "\n";
cout << "t2 again: " << PerThreadSingleton::get().id << "\n";
});
t1.join();
t2.join();
```

这将输出：

```
t2: 22712
t1: 22708
t2 again: 22712
```

线程局部单例可以解决一些特殊问题。例如，假设你有一个类似下面的依赖图：

```
需要     需要
A ------> B ------> C
需要
A ------> C
```

现在，假设你生成了 20 个线程，每个线程都创建了一个 `A` 的实例。组件 `A` 需要 `C` 两次：一次是直接需要，另一次是通过 `B` 间接需要。现在，如果 `C` 是有状态的并且在每个线程中都被修改，你就不能拥有一个全局的 `CSingleton`，但你可以做的是创建每线程单例。这样，操作 `A` 将自身以及通过 `B` 间接地使用同一个 `C` 实例。

当然，另一个好处是，在线程局部单例中，你不需要担心线程安全问题，因此你可以使用，例如，`map` 而不是 `concurrent_hash_map`。

## 环境上下文

假设你正在制定建筑计划。你需要为房屋的一楼添加墙壁。这些墙壁的位置各不相同，但整层楼的墙高很可能保持一致。

你可以反复在几十个方法调用中输入相同的值，但你不想这么做。你也不想声明一个变量并传递它。你希望有一种全局设置来定义墙高，其需求如下：

1.  你可以设置一个墙高，并将其作为默认值使用。
2.  但有时你想用不同的高度建造几面墙，然后再恢复到之前的值。
3.  有时你想通过 API 指定确切的高度。

在这个场景中，墙高是环境上下文的一部分：一组在特定时间点对正在执行的特定操作集有意义的状态。

你可以将环境上下文作为注入参数传递给几十个 API，但这会涉及大量参数，可能还需要大量的委托工厂！避免这种情况的唯一方法是创建一个可从应用程序内每个点访问的静态构造。

让我们开始定义环境上下文类：

```
class BuildingContext final
{
int height{0};
BuildingContext() = default;
```

如你所见，我们的环境上下文类

*   是 `final` 的：通常，支持环境上下文的继承意义不大。
*   有一个私有构造函数，因此不能直接实例化。
*   有一个用于我们计划建造的墙壁高度的属性。此属性是只读的；我们提供了一个 `get_height()` 访问器，但它不能从类外部修改。

继续，我们看到一些有趣的成员：

```
static stack stack;
// 稍后初始化为
stack BuildingContext::stack(
{BuildingContext{}});
```

我们的环境上下文在 `stack` 中静态存储了几个实例。为什么？看看我们之前列表中的需求 2。有时我们想以与当前使用高度截然不同的高度建造几面墙（例如，烟囱）。我们该怎么做？我们创建一个新状态并将其推入栈中。完成后，我们弹出栈并返回到旧值。

说到这个，以下是实现方法：

```
class Token
{
public:
~Token()
{
if (stack.size() > 1) stack.pop();
}
};
static Token with_height(int height)
{
auto copy = current();
copy.height = height;
stack.push(copy);
return Token{};
}
```

`with_height()` 方法只是一个辅助 API。它创建当前上下文的副本，修改它，然后将修改后的副本放入栈中。返回的 `Token` 是一个备忘录类，仅在其析构函数中可用。其思想是定义一个作用域并将 token 存储在其中（遗憾的是，我们不能省略变量声明），从而让析构函数将值从栈中弹出。

现在，既然我们有一个状态栈，当前的环境上下文就是栈顶的任何内容。注意我们之前定义的静态构造函数确保栈中始终至少有一个状态。

```
static BuildingContext current()
{
return stack.top();
}
```

我将省略此演示所需的大部分管道代码（详情请参阅源代码），但我想向你展示如何处理需求 3——即在需要时覆盖环境上下文值的能力。一个带有可选环境高度的 `Wall` 类可以定义为：

```
Wall::Wall(const Point2D &start, const Point2D &anEnd,
optional height = nullopt)
: start{start}, end{anEnd}
{
this->height = height.value_or(
BuildingContext::current().get_height());
}
```

因此，你可以提供自己的值（在这种情况下，`height` 将非 `null`），或者让类从环境上下文中获取它。

环境上下文的使用方式如下：

```
Building house;
// 将默认高度设置为 3000
auto _ = BuildingContext::with_height(3000);
house.walls.emplace_back(Wall{{0,0}, {5000,0}});
house.walls.emplace_back(Wall{{0,0}, {0,4000}});
{ // 临时将墙高设置为 3500
auto _ = BuildingContext::with_height(3500);
// 现在所有添加的墙壁将默认使用此高度
house.walls.emplace_back(Wall{{5000,0}, {7000,0}});
} // 作用域结束时高度恢复为 3000
// 再次使用墙高 3000
house.walls.emplace_back(Wall{{0,4000}, {3000,4000}});
// 覆盖为使用墙高 4000
house.walls.emplace_back(Wall{{0,4000}, {3000,4000}, 4000});
```

必须声明 `auto _` 变量是一个不幸的结果，因为如果没有变量声明，`with_height()` 返回的 token 将立即被销毁，从而丢失我们的高度设置。也许用 `[nodiscard]` 标记该方法是个好主意。

处理作用域问题的另一种方法是在 `with_height()` 的主体中接受一个函数：

```
static void with_height(int height, function action)
{
auto copy = current();
copy.height = height;
stack.push(copy);
action();
stack.pop();
}
```

使用这种方法，你可以如下使用环境上下文：

```
BuildingContext::with_height(4000, [&]()
{
house.walls.emplace_back(Wall{{0,0}, {5000,5000}});
});
```

因此，在 lambda 的作用域内，墙高将设置为 4000，并在 `with_height()` 调用结束时恢复到之前的设置。这种方法完全省去了 `Token` 类。此外，这种方法不是线程安全的；如果你需要并发，你需要锁定该方法（也许使用互斥锁），因为否则两个调用者可以同时将值推入栈中，最终只使用一个值而不是两个不同的值。

## 单例与控制反转

显式地将组件设为单例的方法具有明显的侵入性，并且日后决定不再将该类视为单例将付出特别高昂的代价。另一种解决方案是采用一种约定，即不直接强制执行类的生命周期，而是将此功能外包给控制反转（IoC）容器。

以下是使用 Boost.DI 依赖注入框架定义单例组件的样子：

```
auto injector = di::make_injector(
di::bind.to.in(di::singleton),
// 其他配置步骤在此处
);
```

在前面的代码中，我使用字母 `I` 来表示接口类型。本质上，`di::bind` 这行代码的意思是，每当我们需要一个具有 `IFoo` 类型成员的组件时，我们就用 `Foo` 的单例实例来初始化该组件。

许多开发者认为在 DI 容器中使用单例是唯一社会可接受的单例使用方式。至少，使用这种方法，如果你需要用其他东西替换单例，你可以在一个中心位置完成：容器配置代码。另一个好处是，你无需自己实现任何单例逻辑，这可以防止可能的错误。哦，我有没有提到 Boost.DI 是线程安全的？

## 单状态模式

单状态模式是单例模式的一种变体。它是一个行为上像单例，但外观上却表现为普通类的类。

```
class Printer
{
static int id;
public:
int get_id() const { return id; }
void set_id(int value) { id = value; }
};
```

你能看出这里发生了什么吗？这个类看起来像一个带有 getter 和 setter 的普通类，但实际上它们操作的是 `static` 数据！

这看起来像是一个非常巧妙的技巧：你允许人们实例化 `Printer`，但它们都指向同一份数据。然而，用户该如何知道这一点呢？用户会愉快地实例化两个打印机，为它们分配不同的 `id`，然后当发现两者完全相同时，会感到非常惊讶！

单状态方法在一定程度上是有效的，并且有几个优点。例如，它易于继承，可以利用多态性，并且其生命周期定义得相当明确（但话说回来，你可能并不总是希望如此）。它最大的优点是，你可以获取一个已在系统中使用的现有对象，并将其修补为以单状态方式运行，只要你的系统在对象实例非复数的情况下运行良好，你就得到了一个类似单例的实现，而无需重写任何额外的代码。

缺点也很明显：它是一种侵入式方法（将普通对象转换为单状态并不容易），并且使用静态成员意味着它总是占用空间，即使不需要时也是如此。最终，单状态模式最大的缺陷在于它做出了非常乐观的假设，即类字段总是通过 getter 和 setter 暴露。如果它们被直接访问，你的重构几乎注定会失败。^((14))

## 总结

单例并非完全邪恶，但如果使用不当，它们会破坏应用程序的可测试性和可重构性。如果你确实必须使用单例，请尽量避免直接使用它（例如编写 `SomeComponent.get().foo()`），而是将其指定为一个依赖项（例如，构造函数参数），并在应用程序的单一位置（例如，控制反转容器）满足所有依赖关系。

脚注 1