# 11. 享元模式

享元（有时也称为*令牌*或*cookie*）是一个临时组件，充当对某物的“智能引用”。通常，享元用于拥有大量非常相似的对象，并且希望最小化用于存储所有这些值的内存量的场景。

让我们来看一些该模式变得相关的场景。



## 用户名

想象一下一款大型多人在线游戏。我敢打赌，里面肯定不止一个叫 John Smith 的用户——原因很简单，这是一个很常见的名字。所以，如果我们反复存储这个名字（以 ASCII 格式），每个这样的用户至少需要花费 11 个字节，甚至更多。相反，我们可以将名字存储一次，然后为每个使用该名字的用户存储一个指针。假设用户名确实会重复，这就能节省不少空间。

也许，将名字拆分为名和姓更有意义：这样一来，Fitzgerald Smith 就可以用两个指针来表示，分别指向名和姓。实际上，如果我们使用索引而不是指针，可以进一步减少使用的字节数。你总不会期望有 2⁶⁴ 个不同的名和姓吧？

首先，我们可以 `typedef` 一个用于键的数据类型。之后也可以对其进行调整。

```
typedef uint16_t key;
```

有了这个定义，我们可以像下面这样定义一个用户：

```
struct User
{
User(const string& first_name, const string& last_name)
: first_name{add(first_name)}, last_name{add(last_name)} {}
```

⋮

```
protected:
key first_name, last_name;
static bimap names;
static key seed;
static key add(const string& s) { ... }
};
```

如你所见，构造函数使用调用私有 `add()` 函数的结果来初始化成员 `first_name` 和 `last_name`。这个函数根据需要将键值对（键由 `seed` 生成）插入到 `names` 结构中。我在这里使用了 `boost::bimap`（双向映射），因为它更容易查找重复项——请记住，如果名或姓已经存在于 bimap 中，我们只需返回其索引即可。

以下是 `add()` 函数的实现：

```
static key User::add(const string& s)
{
auto it = names.right.find(s);
if (it == names.right.end())
{
// 添加它
names.insert({++seed, s});
return seed;
}
return it->second;
}
```

这是一个相当标准的“获取或添加”机制的实现。如果你之前没有接触过 `bimap`，可能需要查阅其文档以了解更多关于其工作原理的信息。^(²³)

那么现在，如果我们想要实际*暴露*名和姓（这些字段是 `protected` 的，并且类型是 `key`，没什么大用！），我们可以提供相应的 getter 和 setter：

```
const string& get_first_name() const
{
return names.left.find(last_name)->second;
}
const string& get_last_name() const
{
return names.left.find(last_name)->second;
}
```

例如，要定义 `User` 的流输出运算符，你可以简单地这样写：

```
friend ostream& operator<<(ostream& os, const User& obj)
{
return os
<< "first_name: " << obj.get_first_name()
<< " last_name: " << obj.get_last_name();
}
```

就是这样。我不打算提供节省空间的具体统计数据（这实际上取决于你的样本大小以及你选择如何编码字符串），但希望显而易见的是，在存在大量重复用户名的情况下，节省的空间是显著的——特别是如果你为键选择更小的数据类型。

## Boost.Flyweight

在前面的例子中，我手动实现了一个享元模式，尽管我可以直接使用 Boost 库中现成的。`boost::flyweight` 类型名副其实：它构建了一个节省空间的享元。

这使得 `User` 类的实现变得相当简单：

```
struct User2
{
flyweight first_name, last_name;
User2(const string& first_name, const string& last_name)
: first_name{first_name},
last_name{last_name} {}
};
```

你可以通过运行以下代码来验证它*确实*是一个享元：

```
User2 john_doe{ "John", "Doe" };
User2 jane_doe{ "Jane", "Doe" };
cout << boolalpha <<
(&jane_doe.last_name.get() == &john_doe.last_name.get()); // true
```

## 字符串范围

如果我们调用 `string::substring()`，它应该返回一个全新构造的字符串吗？这个问题尚无定论：如果你想操作它，那当然可以；但如果你希望子字符串的更改能影响原始对象呢？一些编程语言（例如 Swift、Rust）明确地将子字符串作为*范围*返回，这同样是享元模式的一种实现，除了允许我们通过该范围操作底层对象之外，还能节省内存使用量。

在 C++ 中，字符串范围的等价物是 `string_view`，并且对于数组也有其他变体——总之是为了避免复制数据！在 C++ 中，`string_view` 的出现远晚于 `string` 数据类型，其使用方式的整合方式是允许从 `string` 进行隐式转换，即：

```
string s = "hello world!";
string_view sv = string_view(s).substr(0, 5);
```

我们将构建一个非常简单的字符串范围。我们假设某个容器类中存储了一些文本，我们想要获取该文本的一个范围并将其大写，类似于文字处理器或 IDE 可能做的事情。我们*可以*直接修改底层文本并就此了事，但假设我们希望保持纯文本的原始状态，仅在使用流输出运算符时才将字母大写。

### 朴素方法

解决这个问题的一个非常愚蠢的方法是定义一个 `bool` 数组，其大小与纯文本字符串匹配，标志指示是否将该字符大写。我们可以这样实现：

```
class FormattedText
{
string plainText;
bool *caps;
public:
explicit FormattedText(const string& plainText)
: plainText{plainText}
{
caps = new bool[plainText.length()];
}
~FormattedText()
{
delete[] caps;
}
};
```

现在，我们可以创建一个实用方法来大写文本中特定范围的字母。

```
void capitalize(int start, int end)
{
for (int i = start; i <= end; ++i)
caps[i] = true;
}
```

现在，我们可以定义一个利用布尔掩码的流输出运算符：

```
friend ostream& operator<<(ostream& os,
const FormattedText& obj)
{
string s;
for (int i = 0; i < obj.plainText.length(); ++i)
{
char c = obj.plainText[i];
s += (obj.caps[i] ? toupper(c) : c);
}
return os << s;
}
```

别误会，这种方法确实有效：

```
FormattedText ft("This is a brave new world");
ft.capitalize(10, 15);
cout << ft; // This is a BRAVE new world
```

但是，再次强调，为每个字符定义一个布尔标志是非常愚蠢的，因为只需要起始和结束标记就足够了。这种方法也无法扩展。想象一下，如果你还想给文本加下划线或使其变为斜体——在这种情况下，你会引入更多浪费空间的布尔数组。当然，布尔值确实支持一定程度的压缩（我们就不提 `vector<bool>` 了！），但即便如此，这种方法仍然很浪费。

让我们尝试再次使用享元模式。



### 享元模式实现

接下来，我们实现一个运用享元设计模式的 `BetterFormattedText`。首先，定义外部类和作为享元的嵌套类 `TextRange`：

```
class BetterFormattedText
{
public:
struct TextRange
{
int start, end;
bool capitalize{false};
// 此处可添加其他选项，例如粗体、斜体等
// 判断当前范围是否覆盖特定位置
bool covers(int position) const
{
return position >= start && position <= end;
}
};
private:
string plain_text;
vector<TextRange> formatting;
public:
BetterFormattedText(const string& plain_text)
: plain_text(plain_text) {}
TextRange& get_range(int start, int end)
{
formatting.emplace_back(TextRange{ start, end });
return *formatting.rbegin();
}
friend ostream& operator<<(ostream& os,
const BetterFormattedText& obj)
{
string s;
for (size_t i = 0; i < obj.plain_text.length(); i++)
{
auto c = obj.plain_text[i];
for (const auto& rng : obj.formatting)
{
if (rng.covers(i) && rng.capitalize)
c = toupper(c);
s += c;
}
}
return os << s;
}
};
```

如你所见，`TextRange` 仅存储其作用的起始和结束位置，以及实际的格式信息——是否将文本转换为大写，以及其他格式选项（例如粗体、斜体等）。它只有一个成员函数 `covers()`，用于判断该格式是否需要应用于给定位置的字符。

`BetterFormattedText` 存储了一个 `TextRange` 享元对象的 `vector`，并能够按需创建新的享元：

```
TextRange& get_range(int start, int end)
{
formatting.emplace_back(TextRange{ start, end });
return *formatting.rbegin();
}
```

这段代码中发生了三件事：

1.  创建了一个新的 `TextRange` 对象。
2.  将其移入 vector 中。
3.  返回对最后一个元素的引用。

在我们的实现中，并没有检查重复的范围——这其实也符合享元模式节省空间的理念。

现在，我们可以为 `BetterFormattedText` 实现 `operator<<`：

```
friend ostream& operator<<(ostream& os,
const BetterFormattedText& obj)
{
string s;
for (size_t i = 0; i < obj.plain_text.length(); i++)
{
auto c = obj.plain_text[i];
for (const auto& rng : obj.formatting)
{
if (rng.covers(i) && rng.capitalize)
c = toupper(c);
s += c;
}
}
return os << s;
}
```

同样，我们遍历每个字符，检查是否有任何范围覆盖该字符。如果有，就应用该范围指定的格式，此处是大写。注意，这种设置允许范围自由重叠。当然，对每个范围进行线性搜索效率不高，但我们在此处更关注内存节省而非性能。

现在，我们可以使用构建好的类来将之前相同的单词转换为大写，不过 API 略有不同，更加灵活：

```
BetterFormattedText bft("This is a brave new world");
bft.get_range(10, 15).capitalize = true;
cout << bft; // This is a BRAVE new world
```

## 总结

享元模式本质上是一种节省空间的技术。其具体表现形式多种多样：有时享元作为 API 令牌返回，允许你对创建它的对象进行修改；有时享元是隐式的，隐藏在幕后——就像我们 `User` 示例中的情况，客户端无需知道享元正在被使用。

脚注 1

