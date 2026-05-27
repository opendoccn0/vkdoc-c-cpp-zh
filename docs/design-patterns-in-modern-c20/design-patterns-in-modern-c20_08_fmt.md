# 6. 适配器

我以前经常旅行，一个让我能把欧洲插头插进英国或美国插座^((15))的旅行适配器，很好地类比了适配器模式的工作原理：我们有一个接口，但我们想要一个不同的接口，在接口之上构建一个适配器就能达到我们的目的。

## 场景

这里有一个简单的例子：假设你正在使用一个非常擅长绘制像素的库。而另一方面，你处理的是几何对象——线条、矩形之类的。你想继续使用这些对象，但也需要渲染，所以你需要*适配*你的几何图形到基于像素的表示。

我们通过定义两个简单的领域对象来开始演示：一个`Point`类，表示笛卡尔空间中的二维点（可以假设直接对应屏幕网格），以及一个由起点和终点定义的`Line`线段。

```
struct Point
{
    int x, y;
};

struct Line
{
    Point start, end;
};
```

现在让我们来理论化矢量几何。一个典型的矢量对象很可能由一组`Line`对象定义。与其继承自`vector<Line>`，我们可以只定义一对纯虚的迭代器方法：

```
struct VectorObject
{
    virtual vector<Line>::iterator begin() = 0;
    virtual vector<Line>::iterator end() = 0;
};
```

这样，如果你想定义，比如说，一个`Rectangle`，你可以将一组线条保存在一个`vector<Line>`类型的字段中，并简单地暴露其端点：

```
struct VectorRectangle : VectorObject
{
    VectorRectangle(int x, int y, int width, int height)
    {
        lines.emplace_back(Line{ Point{x, y}, Point{x + width, y} });
        lines.emplace_back(Line{ Point{x + width, y}, Point{x + width, y + height} });
        lines.emplace_back(Line{ Point{x, y}, Point{x, y + height} });
        lines.emplace_back(Line{ Point{x, y + height}, Point{x + width, y + height} });
    }

    vector<Line>::iterator begin() override {
        return lines.begin();
    }

    vector<Line>::iterator end() override {
        return lines.end();
    }

private:
    vector<Line> lines;
};
```

现在，这是设置好的场景。假设我们想在屏幕上绘制线条。甚至是矩形！不幸的是，我们做不到，因为唯一的绘图接口实际上是这样的：

```
void DrawPoints(CPaintDC& dc, vector<Point>::iterator start, vector<Point>::iterator end)
{
    for (auto i = start; i != end; ++i)
        dc.SetPixel(i->x, i->y, 0);
}
```

我在这里使用了 MFC（微软基础类库）中的`CPaintDC`类，特别是`SetPixel()`方法，你可能已经猜到，它会在特定坐标处设置特定的像素颜色（在我们的例子中，`0` = 黑色）。

我们场景中的问题很简单：我们需要提供像素坐标来渲染图形，但我们只有矢量对象。

## 适配器

假设我们要绘制几个矩形：

```
vector<shared_ptr<VectorObject>> vectorObjects{
    make_shared<VectorRectangle>(10,10,100,100),
    make_shared<VectorRectangle>(30,30,60,60)
};
```

为了绘制这些对象，我们需要将每个对象从一系列线段转换为大量点。为此，我们创建一个单独的适配器类，用于存储这些点，并以一对迭代器的形式暴露它们。

```
struct LineToPointAdapter
{
    typedef vector<Point> Points;

    LineToPointAdapter(Line& line)
    {
        // TODO
    }

    virtual Points::iterator begin() { return points.begin(); }
    virtual Points::iterator end() { return points.end(); }

private:
    Points points;
};
```

从线段到点的转换直接在构造函数中完成，因此该适配器是`即时`的：^(¹⁶) 它一旦被构造就会立即执行其工作。实际的转换代码也相当简单：

```
LineToPointAdapter(Line& line)
{
    int left = min(line.start.x, line.end.x);
    int right = max(line.start.x, line.end.x);
    int top = min(line.start.y, line.end.y);
    int bottom = max(line.start.y, line.end.y);
    int dx = right - left;
    int dy = line.end.y - line.start.y;

    // 我们只支持垂直或水平线段
    if (dx == 0)
    {   // 垂直
        for (int y = top; y <= bottom; ++y)
        {
            points.emplace_back(Point{ left, y });
        }
    }
    else if (dy == 0)
    {   // 水平
        for (int x = left; x <= right; ++x)
        {
            points.emplace_back(Point{ x, top });
        }
    }
}
```

上述代码很简单：我们只处理完全垂直或水平的线段，忽略其他所有情况。无论线段是水平还是垂直，我们都构造一组相邻的点，以像素的形式表示这些线段。我们避免了斜线以及与之相关的平滑表示问题（例如，抗锯齿）。

现在，我们可以使用这个适配器来实际渲染一些对象。我们取之前定义的两个矩形，并像这样简单地渲染它们：

```
for (const auto& obj : vectorObjects)
{
    for (const auto& line : *obj)
    {
        LineToPointAdapter lpo{ line };
        DrawPoints(dc, lpo.begin(), lpo.end());
    }
}
```

以下是具体过程：

*   我们获取一个`shared_ptr<GraphicObject>`的向量，并遍历其中的每一个对象。
*   我们直接对解引用的对象进行迭代（即`*obj`），这会调用其成员`begin()/end()`函数。
*   对于迭代到的每一条线段，我们构造一个单独的`LineToPointAdapter`。
*   最后，我们调用`DrawPoints()`，它会遍历适配器在后台生成的点的集合。

## 适配器临时对象

然而，我们的代码存在一个主要问题：`DrawPoints()`会在每次可能需要的屏幕刷新时被调用，这意味着适配器会像无数次一样，为相同的线段对象重新生成相同的数据。我们能对此做些什么呢？

一方面，我们可以在应用程序启动时预定义所有点，例如：

```
vector<Point> points;

for (auto& o : vectorObjects)
{
    for (auto& l : *o)
    {
        LineToPointAdapter lpo{ l };
        for (auto& p : lpo)
            points.push_back(p);
    }
}
```

然后`DrawPoints()`的实现简化为：

```
DrawPoints(dc, points.begin(), points.end());
```

但让我们暂时假设原始的`vectorObjects`集合可能会发生变化。我们不知道它们将如何变化，但我们确实希望为所有未变化的对象缓存点数据，并为已修改的对象重新生成点数据。

首先，为了避免重新生成，我们需要唯一标识线段的方法，这间接意味着我们需要唯一标识点的方法。ReSharper的`生成 | 哈希函数`功能来帮忙了：

```
struct Point
{
    int x, y;

    friend size_t hash_value(const Point& obj)
    {
        size_t seed = 0x725C686F;
        boost::hash_combine(seed, obj.x);
        boost::hash_combine(seed, obj.y);
        return seed;
    }
};

struct Line
{
    Point start, end;

    friend size_t hash_value(const Line& obj)
    {
        size_t seed = 0x719E6B16;
        boost::hash_combine(seed, obj.start);
        boost::hash_combine(seed, obj.end);
        return seed;
    }
};
```

我选择了 Boost 的哈希实现。现在，我们可以构建一个新的`LineToPointCachingAdapter`，使其缓存点，并仅在必要时重新生成它们。其实现几乎相同，除了以下几点细微差别。

首先，适配器现在有一个缓存，它是一个从计算出的哈希值到点集的映射：

```
static map<size_t, Points> cache;
```

这里的`size_t`类型正是 Boost 哈希函数返回的类型。现在，当需要迭代生成的点时，我们按如下方式提供它们：

```
virtual Points::iterator begin() { return cache[line_hash].begin(); }
virtual Points::iterator end() { return cache[line_hash].end(); }
```

以下是算法中有趣的部分：在生成点之前，我们检查它们是否已经生成。如果已经生成，我们就直接退出；如果没有，我们就生成它们并将其添加到缓存中：

```
LineToPointCachingAdapter(Line& line)
{
    static boost::hash<Line> hash;
    line_hash = hash(line); // 注意：line_hash 是一个字段！
    if (cache.find(line_hash) != cache.end())
        return; // 我们已经有了

    Points points;
    // 与之前相同的代码
    cache[line_hash] = points;
}
```

太好了！多亏了哈希函数和缓存，我们大幅减少了转换的次数。唯一剩下的问题是在旧点不再需要时将其移除。这个具有挑战性的问题留给读者作为练习。

## 双向转换器

构建用户界面时的一个问题是如何将 UI 控件输入映射到变量。例如，一个需要数字输入的文本字段，在设计上总是将其内部状态存储为`string`，而我们可能想要做的是将值记录为数字，并进一步执行一些验证以确保输入的是有效数字。

很多时候，我们想要的是`双向绑定`：我们希望 UI 输入能够修改底层变量（例如，类字段），但同时，我们也要确保如果变量在后台被修改，UI 能够相应地更新。

我们可以通过引入一个基类来定义一个独立的双向转换器，例如：

```
template <typename TFrom, typename TTo>
class Converter
{
public:
    virtual TTo Convert(const TFrom& from) = 0;
    virtual TFrom ConvertBack(const TTo& to) = 0;
};
```

因此，你可以显式地定义一个转换器，例如，在整数和字符串之间：

```
class IntToStringConverter : Converter<int, string>
{
public:
    string Convert(const int &from) override
    {
        return to_string(from);
    }

    int ConvertBack(const string &to) override
    {
        int result;
        try {
            result = stoi(to);
        }
        catch (...)
        {
            return numeric_limits<int>::min();
        }
        return result;
    }
};
```

以下是它的使用方法：

```
IntToStringConverter converter;
cout << converter.Convert(123) << "\n"; // 123
cout << converter.ConvertBack("456") << "\n"; // 456
cout << converter.ConvertBack("xyz") << "\n"; // -2147483648
```

最后一个例子特别有趣，因为它意味着如果用户输入的内容无法解析为`int`，我们将返回最小的数值。在现实世界中，这并不是最佳方法，因为在大多数情况下，你会希望事先应用一些验证并显示错误消息。

在现实世界中，我们需要同时处理许多问题：不仅要有适配器来转换值，还要有验证，并且转换要在变化时自动完成（通过观察者模式）。

## 摘要

适配器是一个非常简单的概念：它允许你将已有的接口适配成你需要的接口。适配器唯一真正的问题在于，在适配过程中，有时为了满足其他接口，你最终会生成临时数据。当这种情况发生时，我们就需要引入缓存：确保只在必要时才生成新数据。哦，如果你希望在缓存对象发生变化时清理过期的数据，还需要多做一点工作。

我们尚未真正解决的另一个问题是`惰性求值`：当前的适配器实现会在创建时立即执行转换。如果你希望只在适配器被实际`使用`时才进行转换呢？这相当容易实现，留给读者作为练习。

脚注 1   2