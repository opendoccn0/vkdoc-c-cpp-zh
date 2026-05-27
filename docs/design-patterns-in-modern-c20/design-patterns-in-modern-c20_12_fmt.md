# 10. 外观模式

首先，让我们解决语言问题：字母 `Ç` 上的那个小钩子叫做*软音符*，这个字母本身发音为 S，所以单词“façade”发音为 *fah-saad*。你们中特别吹毛求疵的人欢迎在代码中使用字母 `Ç`/`ç`，因为大多数编译器都能很好地处理它，但你需要将源代码保存为合适的编码（我推荐 UTF-8），以便编译器正确处理。^(19)

现在，关于模式本身……本质上，我能想到的最好的类比是典型的房子。当你买房子时，你通常关心的是外观和内部。你不太关心内部结构：电气系统、隔热、卫生设施之类的东西。这些部分都同样重要，但我们希望它们能“正常工作”而不出问题。你更可能购买新家具，而不是更换锅炉的线路。

同样的想法也适用于软件：有时你需要以一种简单的方式与一个复杂的系统交互。这里的“系统”可以指一组组件，或者仅仅是一个具有相当复杂 API 的单个组件。

## 幻方生成器

虽然一个恰当的外观模式演示需要我们构建真正复杂、值得在其前面放置外观的系统，但让我们考虑一个简化的例子：生成幻方的过程。幻方是一个矩阵，例如：

![$$ \left[\begin{array}{l}1\kern0.5em 14\kern0.5em 14\kern0.5em 4\\ {}11\kern0.5em 8\kern0.5em 6\kern0.5em 9\\ {}\begin{array}{cccc}8&amp; 10&amp; 10&amp; 5\end{array}\\ {}\begin{array}{cccc}13&amp; 2&amp; 3&amp; 15\end{array}\end{array}\right] $$](images/465539_2_En_10_Chapter/465539_2_En_10_Chapter_TeX_Equa.png)

如果你将任意行、任意列或任意对角线上的数值相加，都会得到相同的数字——在这个例子中是 33。如果我们想生成自己的幻方，可以将其想象为三个不同子系统的交互：

*   `Generator`：一个组件，仅用于生成特定大小的随机数序列
*   `Splitter`：一个组件，接收一个矩形矩阵，并输出一个包含矩阵中所有行、列和对角线的集合
*   `Verifier`：一个组件，用于检查传入的所有列表的和是否相等

我们首先实现 `Generator`：

```
struct Generator
{
virtual vector generate(const int count) const
{
vector result(count);
generate(result.begin(), result.end(),
[&]() { return 1 + rand()%9; });
return result;
}
}
```

`Generator` 可以为我们提供一个特定大小的向量，其中填充了由特定算法生成的随机值。这里为了简洁，我使用了简单的 `rand()`。要生成一个幻方，我们调用 `generate()` 方法 N 次来生成 N 行，从而得到一个 N×N 的方阵。

下一个组件称为 `Splitter`，它接收生成的二维矩阵，并从中提取出代表矩阵所有行、列和对角线的唯一元素。例如，给定一个输入矩阵：

![$$ \left[\begin{array}{l}1\kern0.5em 2\\ {}\begin{array}{cc}3&amp; 4\end{array}\end{array}\right] $$](images/465539_2_En_10_Chapter/465539_2_En_10_Chapter_TeX_Equb.png)

分割器将生成以下值集合：

![$$ \left[\begin{array}{l}1\kern0.5em 2\\ {}\begin{array}{cc}3&amp; 4\end{array}\\ {}\begin{array}{cc}1&amp; 3\end{array}\\ {}\begin{array}{cc}2&amp; 4\end{array}\\ {}\begin{array}{cc}1&amp; 4\end{array}\\ {}\begin{array}{cc}2&amp; 3\end{array}\end{array}\right] $$](images/465539_2_En_10_Chapter/465539_2_En_10_Chapter_TeX_Equc.png)

这些值代表了初始 2×2 矩阵的所有行、列和对角线。`Splitter` 的接口如下：

```
struct Splitter
{
vector> split(vector> array) const
{
// 实现已省略
}
};
```

`Splitter` 的实现相当冗长，因此我在此省略了——具体细节请查看源代码。如你所见，`Splitter` 返回一个向量的向量（一个二维矩阵）。

我们的最后一个组件 `Verifier`，用于检查这些列表的和是否都相等：

```
struct Verifier
{
bool verify(vector> array) const
{
if (array.empty()) return false;
auto expected = accumulate(array[0].begin(),
array[0].end(), 0);
return all_of(array.begin(), array.end(), =
{
return accumulate(inner.begin(), inner.end(), 0) == expected;
});
}
};
```

好了，现在我们有了三个不同的子系统，它们需要协同工作才能生成随机的幻方。但它们用起来方便吗？如果我们将这些类交给客户，他们很难正确地操作它们。那么，我们如何改善他们的体验呢？

答案很简单：我们构建一个外观，本质上是一个包装类，它隐藏了所有这些实现细节，并提供一个非常简单的接口。当然，它在幕后使用了所有这三个类：

```
struct MagicSquareGenerator
{
vector> generate(int size)
{
Generator g;
Splitter s;
Verifier v;
vector> square;
do
{
square.clear();
for (int i = 0; i < size; ++i)
square.emplace_back(g.generate(size));
} while (!v.verify(s.split(square)));
return square;
}
};
```

就是这样！现在，如果客户想要生成一个 3×3 的幻方，他们只需调用：

```
MagicSquareGenerator gen;
auto square = gen.generate(3);
```

然后他们会得到类似这样的结果：

![$$ \left[\begin{array}{l}3\kern0.5em 1\kern0.5em 5\\ {}\begin{array}{ccc}5&amp; 3&amp; 1\end{array}\\ {}\begin{array}{ccc}1&amp; 5&amp; 3\end{array}\end{array}\right] $$](images/465539_2_En_10_Chapter/465539_2_En_10_Chapter_TeX_Equd.png)

### 微调

很多时候，你希望允许高级用户通过附加功能来自定义和扩展外观的行为。例如，一个幻方外观可能希望允许用户提供自定义的数字生成器。为了实现这一点，首先，我们将 `Generate()` 改为将每个子系统作为模板参数：

```
template 
struct MagicSquareGenerator
{
vector> generate(int size)
{
G g;
S s;
V v;
// 其余代码与之前相同
}
}
```

如果需要，我们可以添加进一步的限制，要求参数 `G`、`S` 和 `V` 继承自相应的类。

现在，如果用户希望确保一行中的所有值都是唯一的，他们可以创建一个 `UniqueGenerator`，确保生成的集合中的所有数字都是唯一的：

```
struct UniqueGenerator : Generator
{
vector generate(const int count) const override
{
vector result;
do
{
result = Generator::generate(count);
} while (set(result.begin(),result.end()).size()
!= result.size());
return result;
}
};
```

然后，我们可以将这个新的生成器注入到外观中，从而获得一个不同的幻方。请注意，我们只提供了第一个模板参数，`Splitter` 和 `Verifier` 使用了默认值。

```
MagicSquareGenerator gen;
auto square = gen.generate(3);
```

这会得到：

![$$ \left[\begin{array}{l}8\kern0.5em 1\kern0.5em 6\\ {}\begin{array}{ccc}3&amp; 5&amp; 7\end{array}\\ {}\begin{array}{ccc}4&amp; 9&amp; 2\end{array}\end{array}\right] $$](images/465539_2_En_10_Chapter/465539_2_En_10_Chapter_TeX_Eque.png)

当然，用这种方式生成幻方非常不实用，但这个例子展示的是，你可以将不同系统之间的复杂交互隐藏在一个外观背后，并且还可以加入一定程度的可配置性，以便用户在需要时自定义机制的内部操作。

## 构建交易终端

我在量化金融和算法交易领域投入了大量时间。你可能也猜得到，一个好的交易终端需要将信息快速传递给交易员的大脑：你希望所有内容都能以最快速度渲染，没有任何延迟。

大多数金融数据（图表除外）实际上都是以纯文本形式呈现的：黑底白字。从某种程度上说，这与操作系统中的终端/控制台/命令行界面的工作方式类似。

终端窗口的第一部分是*缓冲区*。这是存储已渲染字符的地方。缓冲区是一块矩形的内存区域，通常是一维^(20)或二维的 `char` 或 `wchar_t` 数组。缓冲区可以远大于终端窗口的可视区域，因此它可以存储一些历史输出，供你回滚查看。

通常，缓冲区会有一个指针（例如一个整数）来指定当前输入行。这样，当缓冲区满时，不需要重新分配所有行，只需覆盖最旧的那一行即可。

接下来是*视口*的概念。视口用于渲染特定缓冲区的一部分。缓冲区可能很大，因此视口只是从该缓冲区中截取一个矩形区域进行渲染。自然，视口的大小必须小于或等于缓冲区的大小。

最后，是控制台（终端窗口）本身。控制台显示视口，允许上下滚动，甚至接受用户输入。实际上，控制台是一个外观（Façade）：它是对背后相当复杂的设置的一种简化表示。

通常，大多数用户与单个缓冲区和视口交互。然而，*确实*可以有一个控制台窗口，例如，将区域垂直分割成两个视口，每个视口都有其对应的缓冲区。这可以通过使用诸如 `screen` 这样的 Linux 命令工具来实现。

### 高级终端

典型操作系统终端的一个问题是，如果你向它管道输入大量数据，它的速度会*极其缓慢*。例如，Windows 终端窗口（`cmd.exe`）使用 GDI 来渲染字符，这完全没有必要。在快节奏的交易环境中，你希望渲染是硬件加速的：字符应作为预渲染的纹理，通过 OpenGL 等 API 放置在表面上。^(21)

一个交易终端由*多个*缓冲区和视口组成，如图 10-1 所示。在典型的设置中，不同的缓冲区可能同时从不同的交易所或交易机器人接收数据更新，所有这些信息都需要呈现在一个屏幕上。^(22)

![../images/465539_2_En_10_Chapter/465539_2_En_10_Fig1_HTML.jpg](img/465539_2_En_10_Fig1_HTML.jpg)

图 10-1

控制台组织方式的直观说明

缓冲区提供的功能远不止一维或二维的线性存储。例如，可以定义一个 `TableBuffer`，如下所示：

```
struct TableBuffer : Buffer
{
TableBuffer(vector spec, int totalHeight) { ... }
struct TableColumnSpec
{
string header;
int width;
enum class TableColumnAlignment {
Left, Center, Right
} alignment;
}
};
```

换句话说，缓冲区可以接受一些规格说明并构建一个表格（是的，一个老式的 ASCII 格式表格！），然后将其呈现在屏幕上。

视口负责从缓冲区获取数据。它的一些特性包括：

*   它所显示的缓冲区的引用。
*   它的大小。
*   如果视口小于缓冲区，则需要指定它将显示缓冲区的哪一部分。这通过绝对 x-y 坐标来表示。
*   视口在整个控制台窗口上的位置。
*   光标的位置，假设该视口当前正在接受用户输入。

### 外观在哪里？

在这个特定系统中，控制台*本身*就是外观。在内部，控制台必须管理许多不同的对象：

```
struct Console
{
vector viewports;
Size charSize, gridSize;
...
};
```

控制台的初始化通常是一件非常复杂的事情。然而，由于它是一个外观，它实际上试图提供一个非常易于使用的 API。这可能需要传入一些合理的参数来初始化所有内部机制。

```
Console::Console(bool fullscreen, int char_width, int char_height,
int width, int height, optional client_size)
{
// 在此创建单个缓冲区和视口
// 将它们链接在一起并添加到相应的集合中
// 生成图像纹理
// 根据是否需要全屏模式计算网格大小
}
```

或者，可以将所有参数打包成一个参数对象，该对象同样具有一些合理的默认值：

```
Console::Console(const ConsoleCreationParameters& ccp) { ... }
struct ConsoleCreationParameters
{
optional client_size;
int character_width{10};
int character_height{14};
int width{20};
int height{30};
bool fullscreen{false};
bool create_default_view_and_buffer{true};
};
```

自然，任何特定的默认值集都可以有动态和静态两种变体：

*   在结构中填充的动态提供参数（如我们的 `ConsoleCreationParameters`）可以在运行时更改。
*   作为模板参数静态提供的参数。

选择哪种方式取决于这些值是否需要可变。例如，如果控制台不支持调整大小，你可以将 `width`/`height` 作为模板参数，同样带有合理的默认值。

## 总结

外观设计模式是一种在一个或多个复杂子系统前面放置一个简单接口的方法。它提供了易用性，同时，也可能为高级用户暴露自定义点，以便微调外观的操作。

脚注 1   2   3   4