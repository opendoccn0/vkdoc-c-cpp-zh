# 12. 代理模式

在观察装饰器设计模式时，我们看到了增强对象功能的不同方式。代理设计模式与之类似，但其目标是在提供特定内部增强的同时，尽可能精确地保留正在使用的 API。

代理模式并非单一模式，因为人们构建的代理种类繁多，且服务于完全不同的目的。在本章中，我们将介绍几种不同的代理对象，你可以在网上和文献中找到更多相关内容。

## 智能指针

代理模式最简单、最直接的例子就是智能指针。智能指针是对普通指针的封装，它同时维护一个引用计数并重载某些运算符，但总的来说，它提供了与普通指针相同的接口：

```cpp
struct BankAccount
{
void deposit(int amount) { ... }
};
BankAccount *ba = new BankAccount;
ba->deposit(123);
auto ba2 = make_shared();
ba2->deposit(123); // 相同的 API！
```

因此，智能指针也可以用作普通指针的替代品。例如，无论 `ba` 是指针还是智能指针，`if (ba) { ... }` 都是有效的。在这两种情况下，`*ba` 都能获取到底层对象。以此类推。

当然，它们也存在差异，最明显的一点是，你无需对智能指针调用 `delete`。但除此之外，它确实尽可能地接近普通指针。

## 属性代理

在其他编程语言中，“属性”一词用于表示（后备）字段及其 getter/setter 方法的组合。C++ 中没有内置的属性支持；^(²⁴) 最常见的方法是创建一对与底层字段名称相似的 get/set 方法。然而，这意味着要操作 `x.foo`，我们必须分别调用 `x.get_foo()` 和 `x.set_foo(value)`。但是，如果我们希望在保持字段访问语法（即继续编写 `x.foo`）的同时，赋予其特定的访问器/修改器行为，我们可以构建一个*属性代理*。

本质上，属性代理是一个可以在使用语义上伪装成普通字段的类。我们可以这样定义它：

```cpp
template <typename T>
struct Property
{
T value;
Property(const T initial_value)
{
*this = initial_value; // 调用 operator =
}
operator T()
{
// 执行某些 getter 操作
return value;
}
T operator =(T new_value)
{
// 执行某些 setter 操作
return value = new_value;
}
};
```

在上述实现中，我在通常需要自定义（或直接替换）的位置添加了注释，这些位置大致对应于 getter/setter 的位置。例如，一种可能的自定义是在 setter 中添加额外的通知代码，以实现可观察属性（遵循观察者模式）。

我们的 `Property<T>` 类本质上可以作为底层类型 `T` 的直接替代品，无论 `T` 是什么类型。它通过简单地允许与 `T` 之间的隐式转换来实现，两者都在幕后使用 `value` 字段。现在，你可以用此类型替换普通字段：

```cpp
struct Creature
{
Property<int> strength{ 10 };
Property<int> agility{ 5 };
};
```

对字段的典型操作同样适用于属性代理类型的字段：

```cpp
Creature creature;
creature.agility = 20;      // 调用 Property::operator =
auto x = creature.strength; // 调用 Property::operator T
```

属性代理的一个可能扩展是引入伪强类型，例如通过使用 `Property<T, int Tag>`，使得具有不同意图的值由不同的类型定义。例如，当你希望对同类类型进行某种算术运算时，这很有用，比如两个 `strength` 值可以相加，但 `strength` 和 `agility` 值不能相加。

## 虚拟代理

如果你试图解引用一个 `nullptr` 或未初始化的指针，那无异于自找麻烦。然而，在某些场景下，你希望对象仅在访问时才被构造，而不想过早分配它，因此将其保留为 `nullptr` 或类似状态，直到实际使用时才真正创建。

这种方法被称为*延迟实例化*或*懒加载*。如果你确切知道哪里需要延迟行为，可以提前规划并为此做出特殊安排。但如果你不确定，可以构建一个代理，它接收现有对象并使其具备延迟特性。我们称之为*虚拟*代理，因为底层对象可能根本不存在，所以我们访问的不是具体对象，而是虚拟对象。

想象一个典型的 `Image` 接口：

```cpp
struct Image
{
virtual void draw() = 0;
};
```

一个实现了 `Image` 接口的 `Bitmap` 的即时（与延迟相反）实现，会在构造时从文件加载图像，即使该图像实际上并不需要用于任何操作。（没错，以下代码是模拟实现。）

```cpp
struct Bitmap : Image
{
Bitmap(const string& filename)
{
cout << "Loading image from " << filename << endl;
// 图像在此处加载
}
void draw() override
{
cout << "Drawing image " << filename << endl;
}
};
```

构造这个 `Bitmap` 的行为本身就会触发图像加载：

```cpp
Bitmap img{ "pokemon.png" }; // Loading image from pokemon.png
```

这并非我们想要的效果。我们想要的是这样一种位图：它仅在调用 `draw()` 方法时才加载自身。现在，我猜我们可以回头修改 `Bitmap` 使其变得延迟，但假设它已经固定且不可修改（甚至不可继承）。

在这种情况下，我们可以构建一个虚拟代理，它将聚合原始的 `Bitmap`，提供相同的接口，并复用原始 `Bitmap` 的功能：

```cpp
struct LazyBitmap : Image
{
LazyBitmap(const string& filename)
: filename(filename) {}
~LazyBitmap() { delete bmp; }
void draw() override
{
if (!bmp)
bmp = new Bitmap(filename);
bmp->draw();
}
private:
Bitmap *bmp{nullptr};
string filename;
};
```

就是这样。如你所见，这个 `LazyBitmap` 的构造函数要“轻量”得多：它所做的只是存储要加载图像的文件名，仅此而已——图像不会立即加载。

所有魔法都发生在 `draw()` 中：在这里，我们检查 `bmp` 指针，看底层的（即时加载的！）位图是否已被构造。如果尚未构造，我们就构造它，然后调用它的 `draw()` 函数来实际绘制图像。

现在假设我们有一个使用 `Image` 类型的 API：

```cpp
void draw_image(Image& img)
{
cout << "About to draw the image" << endl;
img.draw();
cout << "Done drawing the image" << endl;
}
```

我们可以使用 `LazyBitmap` 的实例（而不是 `Bitmap`）来调用该 API（多态万岁！），以延迟加载的方式渲染图像：

```cpp
LazyBitmap img{ "pokemon.png" };
draw_image(img); // 图像在此处加载
// About to draw the image
// Loading image from pokemon.png
// Drawing image pokemon.png
// Done drawing the image
```

就是这样，我们的虚拟代理实现了懒加载！

## 通信代理

假设你在一个 `Bar` 类型的对象上调用成员函数 `foo()`。你通常的假设是 `Bar` 已分配在与运行代码相同的机器上，并且你同样期望 `Bar::foo()` 在同一进程中执行。

现在，想象你做了一个设计决策，要将 `Bar` 及其所有成员迁移到网络上的另一台机器上。但你仍然希望旧代码能正常工作！如果你想保持原样，就需要一个*通信代理*——一个能够“通过网络”代理调用，并在必要时收集结果的组件。

让我们实现一个简单的乒乓服务来说明这一点。首先，我们定义一个接口：

```cpp
struct Pingable
{
virtual wstring ping(const wstring& message) = 0;
};
```

如果我们在进程内构建乒乓服务，可以如下实现 `Pong`：

```cpp
struct Pong : Pingable
{
wstring ping(const wstring& message) override
{
return message + L" pong";
}
};
```

基本上，你向一个 `Pong` 发送 ping，它会在消息末尾附加单词 `" pong"` 并返回该消息。注意，我没有使用 `ostringstream&`，而是在每次调用时创建一个新字符串：这个 API 很容易作为 Web 服务来复制。

我们现在可以尝试这个设置，看看它在进程内如何工作：

```cpp
void tryit(Pingable& pp)
{
wcout << pp.ping(L"ping") << "\n";
}
Pong pp;
for (int i = 0; i < 3; ++i)
{
tryit(pp);
}
```

最终结果是我们按预期打印了三次 `"ping pong"`。

那么现在，假设你决定将 `Pingable` 服务迁移到遥远的 Web 服务器上。也许你甚至决定使用其他平台，例如 ASP.NET，而不是 C++：

```csharp
[Route("api/[controller]")]
public class PingPongController : Controller
{
[HttpGet("{msg}")]
public string Get(string msg)
{
return msg + " pong";
}
} // 成就解锁：在 C++ 书中使用 C#
```

有了这个设置，我们将构建一个名为 `RemotePong` 的通信代理，用于替代 `Pong`。微软的 REST SDK 在这里派上了用场。^(²⁵)

```cpp
struct RemotePong : Pingable
{
wstring ping(const wstring& message) override
{
wstring result;
http_client client(U("http://localhost:9149/"));
uri_builder builder(U("/api/pingpong/"));
builder.append(message);
pplx::task task = client.request(
methods::GET, builder.to_string())
.then(=
{
return r.extract_string();
});
task.wait();
return task.get();
}
};
```

如果你不熟悉 REST SDK，前面的代码可能看起来有点令人困惑；除了 REST 支持外，该 SDK 还使用了并发运行时，这是一个用于（你猜对了）并发支持的微软库。

实现之后，我们现在只需做一个更改：

```cpp
RemotePong pp; // 原来是 Pong
for (int i = 0; i < 3; ++i)
{
tryit(pp);
}
```

就这样，你得到了相同的输出，但实际的实现可能正在地球另一端的 Docker 容器中的 ASP.NET 上运行。

## 值代理

顾名思义，值代理是单个值的代理。值代理通常包装基本类型，并根据其用途提供增强的功能。

考虑一个需要将某些值传递给函数的示例。该函数可能接受具体的固定值，但它也可以从预定义集合中接受一个*随机*值，并在运行时选择具体值。

一种方法是修改此函数并引入多个重载，但我们将改为修改函数参数类型。让我们引入一个辅助类 `Value<T>`：

```cpp
template  struct Value
{
virtual operator T() const = 0;
};
```

这个类只有一个纯虚成员，当编译器认为此类转换可能有用时，它会执行到类型 `T` 的隐式转换。

在此基础上，我们可以引入一个表示常量值的类 `Const<T>`：

```cpp
template  struct Const : Value
{
const T v;
Const() : v{} {}
Const(T v) : v{v} {}
operator T() const override
{
return v;
}
};
```

该类充当类型 `T` 的包装器，并在有人请求时返回包含的值。还要注意，它的构造函数不是 `explicit` 的。这意味着我们可以像这样使用它：

```cpp
const Const life{42};
cout << life/2 << "\n"; // 21
```

以类似的方式，我们可以继承 `Value<T>` 来引入一个值，该值在多个不同选项中随机选择，每个选项具有相等的概率：

```cpp
template  struct OneOf : Value
{
vector values;
OneOf() : values{{T{}}} {} // :)
OneOf(initializer_list values) : values{values} {}
operator T() const override
{
return values[rand() % values.size()];
}
};
```

这允许我们用一组值初始化容器，并在有人请求时随机生成其中一个：

```cpp
OneOf stuff{ 1, 3, 5 };
cout << stuff << "\n"; // 将打印 1、3 或 5
```

我们现在可以在应用程序中使用这些类型。例如，假设你正在为你的应用程序测试一个新的深色主题。不过，你不知道你的客户是否会喜欢它。你可以定义一个函数，例如：

```cpp
void draw_ui(const Value& use_dark_theme)
{
if (use_dark_theme)
cout << "使用深色主题\n";
else
cout << "使用普通主题\n";
}
```

现在，当你执行 A/B 测试时，可以按如下方式调用该函数：

```cpp
OneOf dark{true, false};
draw_ui(dark);
```

一旦你确定用户确实更喜欢深色主题，你可以简单地将变量替换为 `Const`，就大功告成了：

```cpp
Const dark{true};
draw_ui(dark);
```

请注意，不幸的是，无法简单地调用 `draw_ui(true)`，因为没有从 `bool` 到 `const Value<bool>&` 的隐式转换。

另一种方法是“正常地”指定接收函数：

```cpp
void draw_ui(bool use_dark_theme)
{
if (use_dark_theme)
cout << "使用深色主题\n";
else
cout << "使用普通主题\n";
}
```

然后在调用点指定参数，即：

```cpp
OneOf dark{true, false};
draw_ui(dark);
// 或者
draw_ui(true);
```

两种方法之间的区别显而易见。

当你传递对 `Value` 的引用时，你需要继续操作层次结构中的对象，但在函数内部，你可以多次使用隐式转换来生成值——并且这些值在每次调用时可能不同！

另一方面，在调用点使用 `Value` 意味着你可以将其替换为诸如 `true` 之类的字面量，而不会丧失通用性。这种方法也遵循了最小惊讶原则，因为任何看到 `Value<T>` 作为参数类型的客户端都将不得不花费宝贵的时间来搜索这个类型层次结构并学习如何使用它。

## 总结

本章介绍了一些代理。与装饰器模式不同，代理不会试图通过添加新成员来扩展对象的功能（除非别无他法）——它所做的只是增强现有成员的底层行为。代理旨在作为即插即用的替代品。

存在多种不同的代理：

*   **属性代理**是替代对象的替身，可以替换字段并在赋值和/或访问期间执行额外操作。

*   **值代理**替换单个（标量）值，同时为其增加额外的功能。

*   **虚拟代理**提供对底层对象的虚拟访问，并可以实现诸如懒加载之类的行为。你可能感觉像是在与一个真实对象交互，但底层实现可能尚未创建，并且可以按需加载。

*   **通信代理**允许我们更改对象的物理位置（例如，将其移动到云端），但允许我们使用相同的 API。

*   **日志代理**允许你在调用底层函数之外执行日志记录。

还有很多其他类型的代理，而且你自行构建的代理很可能不会落入某个预先存在的类别，而是会执行一些特定于你领域的操作。

脚注 1   2