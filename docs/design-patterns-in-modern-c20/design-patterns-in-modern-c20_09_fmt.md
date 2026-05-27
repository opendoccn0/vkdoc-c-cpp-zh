# 7. 桥接模式

如果你一直关注 C++ 编译器（特别是 GCC、Clang 和 MSVC）的最新进展，你可能会注意到编译速度正在提升。尤其是，编译器变得越来越`增量式`，因此编译器实际上可以只重新构建已更改的定义，并重用其余部分，而无需重建整个翻译单元。

我之所以提到 C++ 编译，是因为过去开发者们一直使用“一个奇特的技巧”来尝试加速编译。

当然，我指的是……

## Pimpl 惯用法

首先，让我解释一下 Pimpl 惯用法在技术层面上的运作方式。假设你决定创建一个 `Person` 类，用于存储人名并允许其打印问候语。你并没有像通常那样定义 `Person` 的成员，而是像这样定义该类：

```cpp
struct Person
{
string name;
void greet();
Person();
~Person();
class PersonImpl;
PersonImpl *impl; // 适合使用 gsl::owner 的地方
};
```

嗯，这看起来很奇怪。对于一个简单的类来说，这似乎做了很多额外的工作。让我们看看……我们有 `name` 和 `greet()` 函数，但为什么还要费心定义构造函数和析构函数？这个 `class PersonImpl` 又是什么？

你看到的是一个选择将其实现隐藏在另一个类中的类，这个类被恰当地命名为 `PersonImpl`。关键要注意的是，这个类`没有`在头文件中定义，而是位于 `.cpp` 文件中（即 `Person.cpp`，因此 `Person` 和 `PersonImpl` 位于同一位置）。它的定义非常简单：

```cpp
struct Person::PersonImpl
{
void greet(Person* p);
}
```

原始的 `Person` 类前向声明了 `PersonImpl`，并持有一个指向它的指针。正是这个指针在 `Person` 的构造函数中被初始化，并在析构函数中被销毁；如果使用智能指针让你感觉更好，请随意使用。

```cpp
Person::Person()
: impl(new PersonImpl) {}
Person::~Person() { delete impl; }
```

现在，我们来实现 `Person::greet()`，你可能已经猜到，它只是将控制权传递给 `PersonImpl::greet()`：

```cpp
void Person::greet()
{
impl->greet(this);
}
void Person::PersonImpl::greet(Person* p)
{
printf("hello %s", p->name.c_str());
}
```

所以……这就是 Pimpl 惯用法的概要，唯一的问题是`为什么？` 为什么要费尽周折，委托 `greet()` 并传递 `this` 指针？这种方法有三个优点：

*   类实现的更大比例实际上被隐藏了。如果你的 `Person` 类需要一个充满 `private/protected` 成员的丰富 API，即使客户端由于 `private/protected` 访问修饰符而永远无法访问这些成员，你也会向客户端暴露所有这些细节。使用 Pimpl，他们只能获得公共接口。

*   修改隐藏的 `Impl` 类的数据成员不会影响二进制兼容性。

*   头文件只需要包含声明所需的头文件，而不是实现所需的头文件。例如，如果 `Person` 需要一个类型为 `vector<string>` 的私有成员，你将被迫在 `Person.h` 头文件中 `#include` `<vector>` 和 `<string>`（并且这是传递性的，因此任何使用 `Person.h` 的人也会包含它们）。使用 Pimpl 惯用法，这可以在 `.cpp` 文件中完成。

这使我们能够保持一个干净、不变的头文件。其副作用是减少了编译时间。而且，对我们来说重要的是，Pimpl 惯用法实际上是桥接模式的一个很好的例证：在我们的例子中，`pimpl` `不透明指针`（不透明是透明的反义词，即你不知道它背后是什么）充当了一座桥梁，将公共接口的成员与其隐藏在 `.cpp` 文件中的底层实现连接起来。

## 桥接模式

Pimpl 惯用法是桥接设计模式的一个非常具体的例证，所以让我们看一个更通用的例子。假设你有两类（数学意义上的）对象：几何形状和可以在屏幕上绘制它们的渲染器。

正如我们演示适配器模式时一样，我们假设渲染可以以矢量和光栅形式进行（尽管我们在这里不会编写任何实际的绘图代码），并且在形状方面，我们只限于圆形。

首先，这是 `Renderer` 基类：

```cpp
struct Renderer
{
virtual void render_circle(float x, float y, float radius) = 0;
};
```

我们可以轻松地构建矢量和光栅实现；我将用一些向控制台输出内容的代码来模拟实际的渲染：

```cpp
struct VectorRenderer : Renderer
{
void render_circle(float x, float y, float radius) override
{
cout << "光栅化半径为 " << radius << " 的圆形" << endl;
}
};
struct RasterRenderer : Renderer
{
void render_circle(float x, float y, float radius) override
{
cout << "绘制一个半径为 " << radius << " 的矢量圆形" << endl;
}
};
```

基类 `Shape` 将持有一个对渲染器的引用；该形状将通过 `draw()` 成员函数支持自我渲染，并且还将支持 `resize()` 操作：

```cpp
struct Shape
{
protected:
Renderer& renderer;
Shape(Renderer& renderer) : renderer{ renderer } {}
public:
virtual void draw() = 0;
virtual void resize(float factor) = 0;
};
```

你会注意到 `Shape` 类持有一个对 `Renderer` 的引用。这恰好就是我们构建的桥梁。我们现在可以创建 `Shape` 类的实现，并提供额外的信息，例如圆心的位置和半径。

```cpp
struct Circle : Shape
{
float x, y, radius;
Circle(Renderer& renderer, float x, float y, float radius)
: Shape{renderer}, x{x}, y{y}, radius{radius} {}
void draw() override
{
renderer.render_circle(x, y, radius);
}
void resize(float factor) override
{
radius *= factor;
}
};
```

好的，这个模式很快就展现出来了，有趣的部分当然在 `draw()` 中：在这里我们使用桥接模式将 `Circle`（它包含其位置和大小信息）连接到渲染过程。而这里充当桥梁的具体东西是一个 `Renderer`，例如：

```cpp
RasterRenderer rr;
Circle raster_circle{ rr, 5,5,5 };
raster_circle.draw();
raster_circle.resize(2);
raster_circle.draw();
```

在这段代码中，桥梁是 `RasterRenderer`：你创建它并将一个引用传递给 `Circle`，此后，对 `draw()` 的调用将使用这个 `RasterRenderer` 作为桥梁来绘制圆形。如果你需要微调圆形，你可以调用 `resize()` 调整它的大小，渲染仍然可以正常工作，因为渲染器不知道也不关心 `Circle`，甚至不将其作为引用！

图 7-1 展示了我们桥接模式实现的类图。

![../images/465539_2_En_7_Chapter/465539_2_En_7_Fig1_HTML.jpg](img/465539_2_En_7_Fig1_HTML.jpg)

图 7-1 桥接模式类图

## 摘要

桥接模式是一个相当简单的概念，它充当连接器或粘合剂，将两个部分连接在一起。通过使用抽象（接口），组件之间可以相互交互，而无需真正了解具体的实现。

也就是说，桥接模式的参与者确实需要知道彼此的存在。具体来说，一个`Circle`需要引用`Renderer`，反之，`Renderer`知道如何具体绘制圆形（因此，成员函数命名为`draw_circle()`）。这与中介者模式形成对比，后者允许对象在无需直接知晓彼此存在的情况下进行通信。