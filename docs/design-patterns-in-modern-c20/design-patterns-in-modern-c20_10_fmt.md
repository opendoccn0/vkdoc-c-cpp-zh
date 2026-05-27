# 8. 组合模式

对象通常由其他对象组成（换句话说，它们聚合了其他对象），这是生活中的一个事实。请记住，我们在本书这一部分的开头已经约定将聚合和组合视为等同。

对象能够表明自身由某些东西组成的方式非常有限。字段本身并不构成接口，除非你提供虚的 getter 和 setter 方法。你可以通过实现`begin()/end()`成员来表明类是由对象集合组成的，但请记住，这实际上并没有说明太多信息：毕竟，你可以在这些方法中做*任何*你想做的事情。类似地，你可以尝试通过迭代器类型定义来表明自己是某个*特定*类型的容器，但真的会有人去检查它吗？

使用`begin()/end()`对的一种替代方案是使用协程。这些特殊函数的主要作用是允许调用者暂停执行，但一个副产品是它们能有效地暴露生成器，这些生成器可以产生一个“可恢复”的值序列。我们通常谈论的是生成器*函数*，所以如果你想定义一个生成器*类*，你就必须做出设计选择，确定主要的生成器函数放在哪里。一种选择是创建一个函数对象，如下所示：

```cpp
class Values
{
public:
generator operator()()
{
co_yield 1;
co_yield 2;
co_yield 3;
}
};
```

这允许我们在一个常见的`for`循环中调用这个函数对象，并获取这些值，如下所示：

```cpp
Values v;
for (auto i : v())
cout << i << ' '; // 1 2 3
```

另一方面，这种选择并不能以任何方式帮助提高可发现性。C++ API 的创建者通常完全忽略可发现性，但我认为直接向客户端传达这一事实非常重要。我*可以*尝试临时定义一个标记接口：

```cpp
template  class Contains
{
virtual generator operator()() = 0;
};
```

但这仍然是一种折中的办法。

另一种表明自己是容器的方式是……继承自一个容器。这通常是没问题的：即使 STL 容器没有虚析构函数，如果你自己的析构函数中也不需要做任何事情，并且你也不希望别人继承你的类型，那么一切都没问题——放心地继承`vector`吧，不会发生什么坏事。

那么，回到问题本身，组合模式是关于什么的呢？本质上，我们试图为单个对象和对象组提供相同的接口。当然，定义一个接口并在两个对象中实现它很容易。但同样，你也可以尝试在适用的情况下利用鸭子类型机制，例如`begin()/end()`。^(¹⁷) 总的来说，鸭子类型是一个*糟糕的主意*，因为它依赖于隐式知识，而不是在某个接口中明确定义。顺便说一句，没有什么能阻止你使用`begin()`和`end()`来定义一个显式接口，但迭代器类型是什么呢？

## 数组支持属性

组合设计模式通常应用于整个类，但在此之前，我想向你展示它如何应用于属性层面。我所说的*属性*，当然指的是类的字段以及这些字段向 API 使用者暴露的方式。

想象一个电脑游戏，其中的生物具有不同的数值特征。每个生物可以有`strength`值、`agility`值等等。所以这很容易定义：

```cpp
class Creature
{
int strength, agility, intelligence;
public:
int get_strength() const
{
return strength;
}
void set_strength(int strength)
{
Creature::strength = strength;
}
// 其他 getter 和 setter 方法在此
};
```

到目前为止，一切顺利。但现在想象一下，你想计算该生物的一些聚合统计数据。例如，你想知道其所有统计数据的总和、所有统计数据的平均值，以及最大值。由于我们的数据分散在多个字段中，我们最终会得到如下的实现：

```cpp
class Creature
{
// 其他成员在此
int sum() const {
return strength + agility + intelligence;
}
double average() const {
return sum() / 3.0;
}
int max() const {
return ::max(::max(strength, agility), intelligence);
}
};
```

这种实现方式因多种原因而令人不快：

*   在计算所有统计数据的总和时，我很容易犯错并遗漏其中一个。
*   在计算平均值时，我使用了一个真正的*魔法数字* 3.0，它对应于计算中使用的字段数量。
*   在计算最大值时，我必须构建嵌套的`max()`调用。

这段代码本身就很糟糕，但现在想象一下再向其中添加一个属性。这将需要对`sum()`、`average()`、`max()`以及任何其他聚合计算进行非常糟糕的重构。这能避免吗？嗯，事实证明是可以的。

使用*数组支持属性*的方法如下。首先，我们为所有需要的属性定义枚举成员，然后创建一个适当大小的数组：

```cpp
class Creature
{
enum Abilities { str, agl, intl, count };
array abilities;
};
```

前面的枚举定义有一个额外的值叫做`count`，它告诉我们总共有多少个元素。请注意，我们使用的是`enum`，而不是`enum class`，这使得使用这些成员稍微容易一些。

我们现在可以为力量、敏捷等属性定义 getter 和 setter 方法，将它们映射到我们的支持数组中，例如：

```cpp
int get_strength() const { return abilities[str]; }
void set_strength(int value) { abilities[str] = value; }
// 其他属性同理
```

你的 IDE 不会为你生成这种代码，但为了灵活性，这是值得付出的小代价。

现在，精彩的部分来了：我们对`sum()`、`average()`和`max()`的计算变得非常简单，因为在所有这些情况下，我们所要做的就是遍历一个数组：

```cpp
int sum() const {
return accumulate(abilities.begin(), abilities.end(), 0);
}
double average() const {
return sum() / (double)count;
}
int max() const {
return *max_element(abilities.begin(), abilities.end());
}
```

这难道不棒吗？代码不仅更容易编写和维护，而且向类中添加一个新属性就像添加一个新的枚举成员和一对 getter-setter 方法一样简单；聚合计算完全不需要改变！

## 分组图形对象

想象一下像 PowerPoint 这样的应用程序，你可以选择多个不同的对象并将它们作为一个整体拖动。然而，如果你选择单个对象，你也可以单独抓取它。渲染也是如此：你可以渲染单个图形对象，也可以将多个形状组合在一起，它们会作为一个组被绘制出来。

这种方法的实现相当简单，因为它仅依赖于一个像下面这样的单一接口：

```cpp
struct GraphicObject
{
virtual void draw() = 0;
};
```

现在，从名称来看，你可能会认为`GraphicObject`总是标量的，也就是说，它总是代表单个项目。但请思考一下：几个矩形和圆形组合在一起代表一个**组合**图形对象（这也是组合设计模式名称的由来）。因此，就像我可以定义一个圆形一样：

```cpp
struct Circle : GraphicObject
{
void draw() override
{
cout << "Circle" << endl;
}
};
```

类似地，我可以定义一个由其他几个图形对象组成的`GraphicObject`。是的，这种关系可以是无限递归的：

```cpp
struct Group : GraphicObject
{
string name;
explicit Group(const string& name)
: name{name} {}
void draw() override
{
cout << "Group " << name << " contains:" << endl;
for (auto o : objects)
o->draw();
}
vector<GraphicObject*> objects;
};
```

无论是标量的`Circle`还是任何`Group`，只要它们都实现了`draw()`函数，就都是可绘制的。`Group`维护了一个指向其他图形对象的指针向量（这些对象也可以是`Group`！），并使用该向量来渲染自身。

以下是此 API 的使用方式：

```cpp
Group root("root");
Circle c1, c2;
root.objects.push_back(&c1);
Group subgroup("sub");
subgroup.objects.push_back(&c2);
root.objects.push_back(&subgroup);
root.draw();
```

上述代码生成以下输出：

```
Group root contains:
- Circle
- Group sub contains:
- Circle
```

这就是……组合设计模式最简单的实现，尽管它使用了我们自己定义的自定义接口。现在，如果我们尝试采用其他更标准化的对象迭代方法，这种模式会是什么样子呢？

## 神经网络

机器学习是当下的热门话题，我希望它能持续下去，否则我就得更新这一段了。机器学习的一部分涉及人工神经网络的使用：这是一种试图模仿我们大脑中神经元工作方式的软件结构。

神经网络的核心元素当然是*神经元*。一个神经元可以根据其输入产生一个（通常是数值型的）输出值，我们可以将该值馈送到网络中的其他连接上。我们只关心连接本身，因此我们将神经元建模如下：

```cpp
struct Neuron
{
vector<Neuron *> in, out;
unsigned int id;
Neuron()
{
static int id = 1;
this->id = id++;
}
};
```

我加入了`id`字段用于标识。现在，你可能想要做的是将一个神经元连接到另一个神经元，这可以通过以下方式实现：

```cpp
template <typename T> void connect_to(T& other)
{
out.push_back(&other);
other.in.push_back(this);
}
```

这个函数做的事情相当可预测：它在当前（`this`）神经元和另一个神经元之间建立连接。到目前为止一切顺利。

现在，假设我们还想创建神经元*层*。一个层就是简单地将特定数量的神经元组合在一起。让我们犯下从`vector`继承的“原罪”：

```cpp
struct NeuronLayer : vector<Neuron>
{
NeuronLayer(int count)
{
while (count --> 0)
emplace_back(Neuron{});
}
};
```

看起来不错，对吧？我甚至还加入了箭头运算符`-->`供你欣赏。^(¹⁸) 但现在，我们遇到了一点小问题。

问题在于：我们希望神经元能够连接到神经元层。概括地说，我们希望以下代码能够工作：

```cpp
Neuron n1, n2;
NeuronLayer layer1, layer2;
n1.connect_to(n2);
n1.connect_to(layer1);
layer1.connect_to(n1);
layer1.connect_to(layer2);
```

如你所见，我们需要处理四种不同的情况：

1.  神经元连接到另一个神经元
2.  神经元连接到层
3.  层连接到神经元
4.  层连接到另一个层

你可能已经猜到，我们绝不可能为`connect_to()`成员函数创建四个重载。如果有三个不同的类——你真的会考虑创建九个函数吗？我不这么认为。

相反，我们要做的是插入一个基类——由于多重继承，我们完全可以做到这一点。那么，下面这个方案如何？

```cpp
template <typename Self>
struct SomeNeurons
{
template <typename T> void connect_to(T& other)
{
for (Neuron& from : *static_cast<Self*>(this))
{
for (Neuron& to : other)
{
from.out.push_back(&to);
to.in.push_back(&from);
}
}
}
};
```

`connect_to()`的实现绝对值得讨论。如你所见，它是一个模板成员函数，接受`T`类型参数，然后遍历`*this`和`T&`的神经元，成对地互连每一对。但有一个注意事项：我们不能直接遍历`*this`，因为这会得到`SomeNeurons&`，而我们想要的是实际的类型。

这就是为什么我们被迫将`SomeNeurons`设为一个模板类，其中模板参数`Self`指向继承类。然后，我们在解引用并遍历其内容之前，将`this`指针强制转换为`Self*`。这意味着`Neuron`必须继承自`SomeNeurons<Neuron>`——这是为方便起见付出的小小代价。

剩下的就是在`Neuron`和`NeuronLayer`中实现`SomeNeurons::begin()`和`end()`，以便基于范围的`for`循环能够正常工作。

由于`NeuronLayer`继承自`vector<Neuron>`，因此不需要显式实现`begin()/end()`对——它已经自动存在了。但`Neuron`确实需要一种方法来迭代……它自身。它需要将自身作为唯一的可迭代元素产生。这可以按如下方式实现：

```cpp
Neuron* begin() override { return this; }
Neuron* end() override { return this + 1; }
```

我会给你一点时间来体会这个设计的巧妙之处。正是这种魔法使得`SomeNeurons::connect_to()`成为可能。简而言之，我们让一个单一的（标量）对象表现得像一个可迭代的对象集合。这使得以下所有用法成为可能：

```cpp
Neuron neuron, neuron2;
NeuronLayer layer, layer2;
neuron.connect_to(neuron2);
neuron.connect_to(layer);
layer.connect_to(neuron);
layer.connect_to(layer2);
```

更不用说，如果你要引入一个新的容器（比如某个`NeuronRing`），你所要做的就是继承`SomeNeurons<NeuronRing>`并实现`begin()/end()`，这个新类将立即能够连接到`Neuron`和`NeuronLayer`。

### 封装组合模式

我们可以构建一个基类来指示一个对象是标量：

```cpp
template <typename T> class Scalar : public SomeNeurons<T>
{
public:
T* begin() { return reinterpret_cast<T*>(this); }
T* end() { return reinterpret_cast<T*>(this) + 1; }
};
```

这里我们一举两得：我们从`SomeNeurons`继承了`connect_to()`方法，同时也为标量值实现了`begin()/end()`对。因此，我们可以将`Neuron`类定义为：

```cpp
class Neuron : public Scalar<Neuron>
{
// 与之前相同
}
```

并像以前一样继续使用它。

### 概念性改进

目前，`SomeNeuron`类通过鸭子类型连接包含`Neuron`的对象。我们可以做一个小的改进，显式要求两个连接的类型都必须是可迭代的。为此，我们定义一个概念：

```cpp
template<typename T>
concept Iterable =
requires(T& t)
{
t.begin();
t.end();
} || requires (T& t)
{
begin(t);
end(t);
};
```

然而，这个概念的作用有限。我们很容易写出类似这样的代码：

```cpp
template <typename Self> //  // <-- 没问题
void connect_to(T& other)
{
// 和之前一样
}
};
```

将`connect_to()`的参数声明为`Iterable`是没问题的。但将类的类型参数`Self`声明为`Iterable`则完全是另一回事。一开始，你可能会认为它“应该能正常工作”，这情有可原，但实际上它不行。

考虑之前`Scalar`类的定义。由于它继承自`SomeNeurons<T>`，我们需要约束`T`为可迭代的：

```cpp
template <typename T> class Scalar : public SomeNeurons<T>
{
// 和之前一样
};
```

然而，这种方法使得`Neuron`类的定义变得不可能。记住，`Neuron`的定义是：

```cpp
struct Neuron : Scalar<Neuron>
```

由于`Scalar`显式要求其类型参数是可迭代的，我们就要求`Neuron`*在定义时*就是可迭代的，而它实际上是通过继承`Scalar`才变得可迭代，在此之前并非如此。请注意，即使改变继承顺序也无济于事。例如，如果你阻止`Scalar`继承自`SomeNeurons`，然后将`Neuron`定义为：

```cpp
struct Neuron : Scalar<Neuron>, SomeNeurons<Neuron>
```

尽管后一个父类的需求完全由前一个满足，但代码*仍然*无法编译。我能说什么呢，我猜概念启用的 CRTP 是不可能的。

### 概念与全局运算符

现在，我必须承认，拥有一个只包含单个函数的基类有点代码坏味道。我们勉强可以容忍它，因为 C++ 不支持扩展方法（这本来可以轻松解决这个问题），但让我们看一个例子，在这个例子中我们将完全摆脱 `SomeNeurons` 基类。

在我的演示中，我假设我们想使用运算符而不是继承的方法来连接结构。`->` 运算符是一个自然的选择，但遗憾的是，这个运算符只能是*成员*函数，这通常又会让我们回到使用基类的想法，因为这样的函数确实可以在基类中定义。

然而，狡猾一点，我们将引入一个不同的东西：运算符 `-->`，它当然只是 `--` 和 `>` 运算符的组合。这个系统的技巧是一个两步过程：

1.  定义一个非成员运算符 `--`，它返回一个特殊的代理类。

2.  给这个代理类赋予成员 `>` 运算符，该运算符是之前 `connect_to()` 的功能副本。

首先，`--` 运算符看起来是这样的：

```
template <typename T>
ConnectionProxy operator--(T&& item, int)
{
    return ConnectionProxy{item};
}
```

这是完整的代理类：

```
template <typename T>
class ConnectionProxy
{
    T& item;
public:
    explicit ConnectionProxy(T& item) : item{item} {}
    template <typename U> void operator>(U& other)
    {
        for (Neuron& from : item)
        {
            for (Neuron& to : other)
            {
                from.out.push_back(&to);
                to.in.push_back(&from);
            }
        }
    }
};
```

这允许我们使用非常简洁的代码连接两个神经元：

```
Neuron n1, n2;
n1-->n2;
```

遗憾的是，这种方法的可发现性几乎为零：找到一个运算符已经够糟糕了，但要找到两个运算符的组合，对客户端来说几乎是不可能完成的挑战。但是，嘿，至少你现在知道如何定义看起来很酷的运算符了。

## 组合规约

当我介绍开闭原则时，我给出了规约模式的一个演示。该模式的关键方面是基类型 `Filter` 和 `Specification`，它们允许我们使用继承来构建一个符合 OCP 的可扩展过滤框架。该实现的一部分涉及组合器——即使用 AND 或 OR 运算符将多个规约组合在一起的规约。

`AndSpecification` 和 `OrSpecification` 都使用了两个操作数（我们称之为 `first` 和 `second`），但这个限制完全是任意的：实际上，我们可以组合两个以上的元素，而且，我们可以通过一个可重用的基类来改进 OOP 模型，例如：

```
template <typename T>
struct CompositeSpecification : Specification
{
protected:
    vector<unique_ptr<Specification<T>>> specs;
    template <typename... Specs>
    CompositeSpecification(Specs... specs)
    {
        this->specs.reserve(sizeof...(Specs));
        (this->specs.push_back(make_unique(move(specs))), ...);
    }
};
```

上面的代码接受多个规约，并将它们存储在一个拥有 `Specification<T>` 指针的向量中，从而处理了对象切片和多态向量的问题。我们不得不使用可变参数，因为 `initializer_list<Specification<T>>` 会导致切片，而且由于向量初始化器中的常量性问题，我们不得不使用 `push_back()`。

通过这种方法，`AndSpecification` 组合器现在可以实现为：

```
template <typename T>
struct AndSpecification : CompositeSpecification<T>
{
    template <typename... Specs>
    AndSpecification(Specs... specs)
        : CompositeSpecification<T>{specs...} {}
    bool is_satisfied(T* item) const override
    {
        return all_of(this->specs.begin(), this->specs.end(),
            [=](auto& s){ return s->is_satisfied(item); });
    }
};
```

这个类只是重复了构造函数（为了清晰起见，我省略了任何完美转发的提示），并提供了 `is_satisfied()` 的实现。

上述类的预期用法如下：

```
auto spec = AndSpecification{green, large, cheap};
```

如你所见，这个组合器所做的就是检查 `specs` 中的每一个规约是否都被该条目满足。类似地，如果你想实现一个 `OrCombinator`，你会使用 `any_of()` 而不是 `all_of()`。你甚至可以制作支持其他更复杂条件的规约。例如，你可以制作一个组合规约，要求条目满足其中包含的至少/至多/恰好一定数量的规约。

## 总结

组合设计模式允许我们为单个对象和对象集合提供相同的接口。这可以通过显式使用接口成员来实现，或者通过*鸭子类型*来实现——例如，基于范围的 `for` 循环不要求你继承任何东西，而是基于类型具有看起来合适的 `begin()/end()` 成员来工作。

正是这些 `begin()/end()` 成员允许一个标量类型伪装成一个“集合”。同样有趣的是，我们的 `connect_to()` 函数中的嵌套 `for` 循环能够连接这两个结构，尽管它们具有*不同的*迭代器类型：`Neuron` 返回一个 `Neuron*`，而 `NeuronLayer` 返回 `vector<Neuron>::iterator`——这两者并不完全相同。啊，模板的魔力！

最后，我必须承认，所有这些折腾都是必要的，*仅当*你想要一个*单一的成员函数*时。如果你愿意调用一个全局函数，或者你愿意有多个 `connect_to()` 实现，那么基类 `SomeNeurons` 就不是必需的。

脚注 1   2