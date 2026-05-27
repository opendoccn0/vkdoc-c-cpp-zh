# 3. 工厂模式

> 我遇到了一个问题，并尝试使用 Java，现在我有了一个 `ProblemFactory`。
>
> ——老 Java 笑话

本章同时涵盖了两个 GoF 模式：*工厂方法*和*抽象工厂*。这些模式密切相关，因此我们将一起讨论它们。

## 场景

我们将考虑一个非常简单的建筑模型，其中建筑物由墙壁构成。一面墙是一种结构，包含：

*   定义墙体底部两个端点的二维起点和终点
*   墙体的*基准高度*，即墙体底部相对于某个基准线的 *z* 坐标
*   墙体的高度

我们可以将这个墙体建模为：

```
class Wall
{
Point2D start, end;
int elevation, height;
public:
Wall(Point2D start, Point2D end, int elevation, int height)
: start{start}, end{end}, elevation{elevation}, height{height} { }
};
```

为了让情况稍微复杂一些，我们可以将这个“薄”墙扩展为一个包含墙体宽度（即厚度）和材质信息的 `SolidWall`：

```
enum class Material
{
brick,
aerated_concrete,
drywall
};
class SolidWall : public Wall
{
int width;
Material material;
public:
SolidWall(Point2D start, Point2D end, int elevation,
int height, int width, Material material)
: Wall{start, end, elevation, height},
width{width}, material{material} {}
};
```

目前，这两个类都有可以直接调用的公有构造函数。然而，对于 `SolidWall`，假设我们决定引入一些现实世界的约束。例如，假设：

*   加气混凝土不能用于地下建筑。
*   砖墙的最小宽度为 120 毫米。^(¹²)

这些约束需要被整合到 `SolidWall` 的构造过程中，但如何实现呢？由于构造函数无法返回任意数据类型，一种合理的输入验证方式是抛出异常：

```
SolidWall::SolidWall(const Point2D start, const Point2D end,
const int elevation,
const int height, const int width,
const Material material)
: Wall{start, end, elevation, height},
width{width}, material{material}
{
if (elevation < 0 && material == Material::aerated_concrete)
throw invalid_argument("elevation");
if (width < 120 && material == Material::brick)
throw invalid_argument("width");
}
```

有很多原因表明这可能不是最佳方法。首先，有人可能会认为验证是一个独立的关注点，如果这些检查的数量和复杂性增加，将它们包含在构造函数中会显得不妥。但真正的问题在于我们受限于异常：例如，我们无法简单地拒绝构造一个 `SolidWall`，并返回某个错误码或空值。

事实上，如果我们使用砌块材料，就不能使用任意墙体。问题在于，生产这些砌块的工厂只生产对建筑商最有用的一些固定尺寸。因此，我们自己也只能建造特定类型的墙体。

## 工厂方法

现在，让我们暂时从构造函数中移除验证代码，并将构造函数设为受保护的。然后，我们可以添加一对静态方法，用于构造具有预定义尺寸和材质的 `SolidWall`：

```
class SolidWall : public Wall
{
int width;
Material material;
protected:
SolidWall(const Point2D start, const Point2D end,
const int elevation,
const int height, const int width, const Material material);
public:
static SolidWall create_main(Point2D start, Point2D end,
int elevation, int height)
{
return SolidWall{start, end, elevation, height,
375, Material::aerated_concrete};
}
static unique_ptr create_partition(Point2D start, Point2D end,
int elevation, int height)
{
return make_unique(start, end, elevation,
height, 120, Material::brick);
}
};
```

返回对象的方式完全由你决定。在构造主墙（375 毫米加气混凝土）的情况下，我们按值返回构造的对象。在第二种方法中，用于创建隔墙，我们使用 120 毫米砖块，并以 `unique_ptr` 的形式返回墙体。

这两个静态方法都称为*工厂方法*。它们强制用户创建这些特定类型的墙体，而不是任意类型的墙体。工厂方法的使用方式如下：

```
const auto main_wall = SolidWall::create_main({0,0}, {0,3000}, 2700, 3000);
cout << main_wall << "\n";
// start: (0,0) end: (0,3000) elevation: 2700 height: 3000
// width: 375 material: aerated concrete
```

将构造函数设为受保护是可选的：如果这种模式适合你，你可以同时保留一些预定义的工厂方法*和*一个公有的完全初始化构造函数。或者，如果你不打算从这个类继承，也可以将其设为私有。

## 工厂

你会注意到，在工厂方法中，我们移除了验证。其中一些验证已不再必要，但我们仍然不允许在地下使用加气混凝土。例如，我们可以像这样重新定义工厂方法：

```
static shared_ptr create_main(Point2D start,
Point2D end, int elevation, int height)
{
if (elevation < 0)
return nullptr;
return make_shared(start, end, elevation, height, 375, Material::aerated_concrete);
}
```

请注意，这里的设计选择是使用 `shared_ptr`，并在验证失败时返回一个默认值。这允许我们的工厂方法在某些参数不满足条件时可以说“不”：

```
// 这将失败
const auto also_main_wall =
SolidWall::create_main({0,0}, {10000,0}, -2000, 3000);
if (!also_main_wall)
cout << "Main wall not created\n";
```

但想象一下，如果内墙不能与其他内墙相交，该如何实现？你需要跟踪到目前为止创建的所有隔墙，但应该将这些信息存储在哪里？将其存储在 `SolidWall` 中是没有意义的——特别是当类似的机制也需要多态交互时。

为了解决这个问题，我们引入一个*工厂*：一个独立的类，其职责是构造特定类型的对象。我们可以将 `WallFactory` 定义为：

```
class WallFactory
{
static vector<weak_ptr<Wall>> walls;
public:
static shared_ptr<Wall> create_main(Point2D start,
Point2D end, int elevation, int height)
{
// 与之前相同
}
static shared_ptr<SolidWall> create_partition(Point2D start, Point2D end,
int elevation, int height)
{
const auto this_wall =
new SolidWall{start, end, elevation, height, 120, Material::brick};
// 确保我们不与其他墙体相交
for (const auto wall: walls)
{
if (auto p = wall.lock())
{
if (this_wall->intersects(*p))
{
delete this_wall;
return nullptr;
}
}
}
shared_ptr<SolidWall> ptr(this_wall);
walls.push_back(ptr);
return ptr;
}
};
```

这段代码将每个构造的墙体存储在一个 `vector<weak_ptr<Wall>>` 中。我们首先使用传统方式（即使用 `new`）构造一个 `SolidWall`，然后检查它是否与任何现有墙体相交。如果相交，我们 `delete` 它并返回一个默认指针。否则，我们将原始指针包装成 `shared_ptr`，将其存储为 `weak_ptr`，然后返回它。

这里需要注意几个重要事项：

*   如果我们希望保持 `SolidWall` 的构造函数为私有或受保护，`SolidWall` 类必须声明 `friend class WallFactory`，这明显违反了开闭原则（`OCP`）。
*   即使我们声明了友元类，我们仍然无法使用 `make_shared`。这里这不是问题（因为我们保留了 `weak_ptr`），但通常情况下，这也可能是一个问题。

现在，我们可以开始使用工厂来代替它所创建的类：

```
const auto partition = WallFactory::create_partition(
{2000,0}, {2000,4000}, 0, 2700);
cout << *partition << "\n";
// start: (2000,0) end: (2000,4000) elevation: 0
// height: 2700 width: 120 material: brick
```

## 工厂方法与多态

工厂方法的一个优势在于，无论它们属于被构造的对象还是位于独立的工厂中，这类方法都可以返回多态类型。当然，这排除了按值返回的可能性（因为会导致切片问题），但我们可以返回指针——无论是普通指针还是智能指针。

以下是一个示例：假设我们决定引入一个 `enum class`，用于指定我们需要的是基础墙体（记住，我们有一个 `Wall` 基类）还是 `SolidWall`（可以是主墙或隔断墙）。

```
enum class WallType
{
basic,
main,
partition
};
```

我们可以定义以下多态工厂方法：

```
static shared_ptr<Wall> create_wall(WallType type, Point2D start,
Point2D end, int elevation, int height)
{
switch (type)
{
case WallType::main:
return make_shared<SolidWall>(start, end, elevation, height,
375, Material::aerated_concrete);
case WallType::partition:
return make_shared<SolidWall>(start, end, elevation, height,
120, Material::brick);
case WallType::basic:
//return make_shared<Wall>(start, end, elevation, height);
return shared_ptr<Wall>{new Wall(start, end, elevation, height)};
}
return nullptr;
}
```

为了简化，我再次移除了该方法中的所有验证痕迹。如你所见，这里的返回类型是 `shared_ptr<Wall>`，但在某些情况下，我们构造的是 `shared_ptr<SolidWall>`。以下是使用该方法的方式：

```
const auto also_partition =
WallFactory::create_wall(WallType::partition, {0,0}, {5000,0}, 0, 4200);
if (also_partition)
cout << *(dynamic_pointer_cast<SolidWall>(also_partition)) << "\n";
```

在使用多态工厂方法时，需要注意一些显而易见的问题：任何非 `virtual` 的内容都将从基类中获取。例如，如果 `Wall` 和 `SolidWall` 都定义了 `ostream& operator<<`，那么在没有使用 `dynamic_pointer_cast` 的情况下，你只会看到 `Wall` 部分的输出。

## 嵌套工厂

到目前为止，我们从构造函数到工厂的迁移路径如下：

*   我们将对象的构造函数设为 `protected`。
*   我们将工厂声明为被构造对象的 `friend`。如果你有一个类型层次结构，则需要为层次结构中的每个元素都执行此操作——这非常不方便！
*   我们在工厂方法内部创建对象，并将它们作为 `shared_ptr` 返回。请注意，在工厂方法内部，我们不调用 `make_shared`——因为遗憾的是，我们无法这样做。

这一切的最大问题是对象与其创建工厂之间的纠缠。如果工厂是在对象*之后*构造的，并且我们控制着源代码，那么包含 `friend` 声明明显违反了 `OCP`（开闭原则）。但如果工厂是为一个你甚至不拥有的对象而创建的，那么将其设为友元甚至是不可能的。

如果你从一开始就准备将工厂和对象纠缠在一起，那么还有第三种选择需要考虑。这种方法就是创建一个*嵌套*（内部）工厂，即将工厂定义在对象内部：

```
class Wall
{
// 其他成员同前
private:
class BasicWallFactory
{
BasicWallFactory() = default;
public:
shared_ptr<Wall> create(const Point2D start,
const Point2D end,
const int elevation, const int height)
{
Wall* wall = new Wall(start, end, elevation, height);
return shared_ptr<Wall>(wall);
}
};
public:
static BasicWallFactory factory;
};
```

关于 `BasicWallFactory` 类，有几点需要注意：

*   工厂本身位于 `private` 块中，并且有一个私有构造函数。这样做是为了防止任何人直接初始化它。
*   与我们之前看到的示例不同，工厂方法不是静态的。
*   `Wall` 类将工厂暴露为一个静态字段。^(¹³)

这允许我们按如下方式使用工厂：

```
auto basic = Wall::factory.create({0,0}, {5000,0}, 0, 3000);
cout << *basic << "\n";
```

如果你改变这里展示的设计，则需要做出完全不同的选择。例如，如果你将 `BasicWallFactory` 类放在 `public` 块中，则无需在工厂中放入 `friend` 声明。或者，例如，如果你觉得同时使用 `::` 和 `.` 很烦人，你也可以将工厂的方法设为静态，并像 `Wall::factory::create()` 这样调用工厂方法。

## 抽象工厂

到目前为止，我们一直在研究单个对象的构造。有时，你可能需要参与对象族的创建。这实际上是一种相当 `罕见` 的情况，因此与工厂方法和普通的工厂模式不同，抽象工厂是一种只出现在复杂系统中的模式。尽管如此，我们仍然需要讨论它，主要是出于历史原因。

以下是一个简单的场景：假设你在一家供应茶和咖啡的咖啡馆工作。这两种热饮是通过完全不同的设备制作的，我们可以将这两种设备都建模为某种工厂。茶和咖啡实际上既可以热饮也可以冷饮，但让我们专注于热饮。首先，我们可以定义什么是 `HotDrink`：

```cpp
struct HotDrink
{
virtual void prepare(int volume) = 0;
};
```

函数 `prepare()` 是我们用来准备特定体积热饮的方法。例如，对于 `Tea` 类型，它的实现如下：

```cpp
struct Tea : HotDrink
{
void prepare(int volume) override
{
cout << "取茶包，烧水，倒入 " << volume
<< " 毫升，加些柠檬" << endl;
}
};
```

对于 `Coffee` 类型也是如此。此时，我们可以编写一个假设的 `make_drink()` 函数，该函数接受饮品的 `名称` 并制作该饮品。给定一组离散的情况，它看起来相当繁琐：

```cpp
unique_ptr<HotDrink> make_drink(string type)
{
unique_ptr<HotDrink> drink;
if (type == "tea")
{
drink = make_unique<Tea>();
drink->prepare(200);
}
else
{
drink = make_unique<Coffee>();
drink->prepare(50);
}
return drink;
}
```

现在，请记住，不同的饮品由不同的机器制作。在我们的例子中，我们关注的是热饮，我们将通过恰如其名的 `HotDrinkFactory` 来建模：

```cpp
class HotDrinkFactory
{
public:
virtual unique_ptr<HotDrink> make() const = 0;
};
```

这个类型恰好是一个 `抽象工厂`：它是一个具有特定接口的工厂，但它是抽象的，这意味着即使它可以作为函数参数出现，例如，我们仍然需要具体的实现来实际制作饮品。例如，在制作 `Coffee` 的情况下，我们可以编写：

```cpp
class CoffeeFactory : public HotDrinkFactory
{
public:
unique_ptr<HotDrink> make() const override
{
return make_unique<Coffee>();
}
};
```

对于 `TeaFactory` 也是如此。现在，假设我们想要定义一个更高级别的接口来制作不同的饮品，无论是热饮还是冷饮。我们可以创建一个名为 `DrinkFactory` 的类型，它本身包含对各种可用工厂的引用：

```cpp
class DrinkFactory
{
map<string, unique_ptr<HotDrinkFactory>> hot_factories;
public:
DrinkFactory()
{
hot_factories["coffee"] = make_unique<CoffeeFactory>();
hot_factories["tea"] = make_unique<TeaFactory>();
}
unique_ptr<HotDrink> make_drink(const string& name)
{
auto drink = hot_factories[name]->make();
drink->prepare(200); // 哎呀！
return drink;
}
};
```

这里我们假设我们希望根据饮品的 `名称`（而不是某个整数或 `enum` 成员）来分配饮品。我们简单地创建了一个字符串与相关工厂的映射：实际的工厂类型是 `HotDrinkFactory`（我们的抽象工厂），并且我们通过智能指针而不是直接存储它们（这很合理，因为我们希望防止对象切片）。

现在，当有人想要一杯饮品时，我们找到相关的工厂（想象一下咖啡店店员走到正确的机器前），制作饮品，准备所需的精确体积（我在前面的代码中将其设置为常量；你可以随意将其提升为参数），然后返回相应的饮品。仅此而已。

## 函数式工厂

最后我想提一点：当我们使用 `工厂` 这个术语时，通常指的是以下两种情况之一：

*   一个知道如何创建对象的类
*   一个被调用时能创建对象的函数

第二种情况并不仅仅是传统意义上的 `工厂方法`。如果有人传递一个类型为 `function<>` 的参数（或者只是一个基本的函数指针），该参数返回一个类型为 `T` 的变量，这通常也被称为工厂，而不是工厂方法。这看起来可能有点奇怪，但当你考虑到“方法”就是成员函数的同义词时，这就变得合理一些了。

```cpp
void construct(function<unique_ptr<T>()> f)
{
T t = f();
// 以某种方式使用 t
}
```

幸运的是，函数可以存储在变量中，这意味着我们不仅可以存储指向工厂的指针（就像在 `DrinkFactory` 中所做的那样），还可以将准备恰好 200ml 液体的过程内部化。这是通过从工厂切换到直接使用函数块来实现的，例如：

```cpp
class DrinkWithVolumeFactory
{
map<string, function<unique_ptr<Drink>()>> factories;
public:
DrinkWithVolumeFactory()
{
factories["tea"] = [] {
auto tea = make_unique<Tea>();
tea->prepare(200);
return tea;
}; // 类似地处理 Coffee
}
};
```

当然，采用这种方法后，我们现在只能直接调用存储的工厂，即：

```cpp
inline unique_ptr<Drink>
DrinkWithVolumeFactory::make_drink(const string& name)
{
return factories[name]();
}
```

然后可以像以前一样使用它。

## 对象追踪

与调用构造函数相比，工厂使用起来稍微复杂一些（不如构造函数直观），因此如果这种权衡能带来好处就好了。使用工厂的一个好处是，你可以追踪所有已构造的对象。我们在创建 `WallFactory` 时已经见识过这一点。

其好处包括：

*   你可以知道特定类型的对象已创建了多少个。
*   你可以对整个 `类别`（数学意义上的）的对象进行修改，要么修改它们，要么完全替换它们。
*   如果你已经给出了一个智能指针，你可以查看其引用计数，以确定该对象被使用的位置数量。

服务定位器或控制反转容器可以采用这种方法。这样的容器可以将对象构造为 `shared_ptr`，但在内部存储 `weak_ptr`，这些 `weak_ptr` 随后不仅可以被检查，例如，还可以在运行时被新对象完全替换。

一旦你引入了这种构造方式，你就能够遍历所有已构造的 `MyClass` 类型的对象。请记住，由于这些是 `weak_ptr`，在某个时候你需要清理所有已 `expired()` 的指针。

这种技术允许采用“运行时编译”的方法，即在应用程序运行时，可以修改和重新编译部分源代码，并且特定对象的所有现有实例都可以透明地替换为更新后的实例，而不会中断程序或强制我们重新编译。然而，这种方法相当复杂，演示这种实现超出了本书的范围。

## 总结

让我们回顾一下术语：

*   `工厂方法` 是用于创建对象的类成员。它通常替代构造函数。
*   `工厂` 通常是一个知道如何构造对象的独立类，不过，如果你传递一个构造对象的函数（如 `function<>` 或类似形式），这个参数也被称为工厂。
*   `抽象工厂`，顾名思义，是一个抽象类，可以由提供一系列类型的具体类继承。抽象工厂在实际中很少见。

与构造函数调用相比，工厂有几个关键优势，即：

*   工厂可以说 `不`，这意味着它实际上可以不返回对象，而是返回，例如，一个默认初始化的智能指针、一个 `optional<T>` 或一个 `nullptr`。
*   工厂方法可以是多态的，因此它可以返回一个父类/接口，或其指针。它还可以通过其他方式支持返回不同的数据类型，例如，通过 `variant`。
*   命名更好且不受限制，不像构造函数名称那样。你可以随意命名工厂方法。
*   工厂可以实现缓存和其他存储优化；它也是诸如对象池或单例模式（稍后会详细介绍）等方法的自然选择。
*   工厂可用于封装其他关注点（根据关注点分离原则），例如验证。

工厂与生成器的不同之处在于，使用工厂时，你通常一次性创建对象，而使用生成器时，你通过分部分提供信息来逐步构建对象。

脚注 1   2