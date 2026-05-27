# 17. 运算符

你可能见过这个错误：

```cpp
char string1[] = "Hello", string2[] = "Hello";
if (string1 == string2) ...
```

这个条件判断会失败，因为数组的 `==` 比较的是内存地址，而非内容，而这两个地址是不同的。

这也会引发问题：

```cpp
string2 = string1;
```

它复制给 `string1` 的不是 `string2` 的内容，而是其地址。`string1` 的内容就此丢失。这种做法既浪费资源又容易出错：

```cpp
string2[1] = 'a';      //string1 变成了 "Hallo"，尽管它
//在这里根本没被提及！
```

所以，让我们创建自己的字符串类，强制运算符按照我们的意愿行事，从此再也不用为此烦恼。

附录 B 列出了 C++ 允许我们重载的运算符。简而言之：几乎任何运算符都可以，但不能自己创造新的运算符。

## 基础字符串类

```cpp
class String
{
public:
    String (const char* other=""); //从 char* 转换的构造函数；
                                  //  默认构造函数
    String (const String &other);
private:
    char* contents_;
};
```

我希望我的 `String` 类能处理任意长度的字符串，因此我将使用动态内存，就像第 14 章那样。

有两种合理的默认值设置方式：

*   设为 `nullptr`。按照惯例，`nullptr` 表示“无”，因此这很合理。
    如果这样做，我需要在每个函数访问 `contents_` 之前检查它是否为 `nullptr`。工作量太大了。

*   设为一个长度为 1、仅包含 `'\0'` 的字符数组，即 `""`（空字符串）。我将采用这种方式。

现在我来编写构造函数。^(⁵²)

```cpp
String::String (const char* other = "")//从 char* 转换的构造函数，
//  以及默认构造函数
{
    contents_ = new char[strlen(other) + 1];
    //+1 是为末尾的 '\0' 预留空间
    strcpy(contents_, other);
}
String::String (const String &other)
{
    contents_ = new char[strlen(other.contents_) + 1];
    strcpy(contents_, other.contents_);
}
```

这段代码有太多冗余。也许我可以让一个构造函数把工作委托给另一个？当然可以。这种“委托构造函数”让另一个构造函数完成所有工作。代码复用，减少输入，太棒了。

```cpp
String (const String &other) : String (other.c_str())     {}
```

现在我要创建一些新函数。这些函数放在类定义内部：

```cpp
const char* c_str() const { return contents_;              }
int         size () const { return (int) strlen (c_str()); }
//效率低下！有没有更好的方法？
```

## 析构函数

使用动态分配的数组时，我们需要在完成后用 `delete []` 释放内存。但 `contents_` 是 `String` 的私有成员，因此 `main` 函数无法做到这一点。也不应该由它来做：这是 `String` 自己的职责。它需要一个在 `String` 使用完毕后被调用的函数。

这就是析构函数（通常缩写为“dtor”）。

```cpp
String::~String () { if (contents_) delete [] contents_; }
//为什么是 "if (contents_)?" 出于谨慎。删除 nullptr 会导致崩溃。
```

这个函数名为 `"~"` 加上类名，每当 `String` 对象消失时（例如，当 `String` 在函数内部声明且函数结束时），它会被自动调用。

这样做的好处是：

*   工作量更少：只需编写一次即可。
*   自动执行，因此你不会忘记。

只要记住黄金法则，内存管理就会变得容易得多。

### 析构函数黄金法则

如果在类中使用了动态内存，务必编写析构函数。

我再补充一条黄金法则。你可以违反它，但遵守它确实能减少错误。

### 动态内存黄金法则

如果可能，尽量不要使用动态内存。如果必须使用，尝试将其封装在类内部，并通过析构函数进行清理。

析构函数也可以用于变量生命周期结束时的其他事情……但我从不这样做。

## 二元和一元运算符

```cpp
bool String::operator== (const String& other) const
{
    return strcmp (c_str(), other.c_str()) == 0;
}
```

使用 `==` 运算符的代码如下：

```cpp
if (stringA == stringB)...
```

当计算机执行到 `stringA == stringB` 时，它会进入 `String::operator==` 函数。^(⁵⁴) 这里使用了两个 `String` 对象。左边的 `stringA` 是“这个”对象：即拥有这个 `operator<` 函数的对象。右边的 `stringB` 是“另一个”对象，作为参数传入。

当你引用像 `other.c_str()` 这样的成员时，那是属于 `other` 的 `c_str()`。如果你不指明它属于谁，那么它就属于“这个”对象——即左边的对象。

这个函数适用于你编写的任何类——只需更改类名：

```cpp
bool String::operator!= (const String& other) const
{
    return ! (*this == other);
}
```

这些运算符是二元的：它们需要两个 `String` 对象才能工作。一元运算符只有一个参数，比如 (`-myInt)+2` 中的 `-`（“一元负号”）或 `if (! isReady)` 中的 `!`。作为一元运算符的例子，我将为 `String` 类编写 `!`。`! myString` 将表示 `myString` 为空。

```cpp
bool String::operator! () const { return ! size(); }
```

对于一元运算符，我们无需纠结使用的是哪个 `String` 对象。它就是我们所拥有的唯一一个：“这个”对象。

### 运算符黄金法则

如果一个运算符有一个参数，那么“这个”对象——即我们可以不指明其所属就能引用其成员的那个对象——是运算符调用中唯一被提及的对象。

如果一个运算符有两个参数，那么“这个”对象是运算符调用中位于运算符左侧的对象。作为参数传入的对象是位于右侧的对象。

运算符没有三个参数。^(⁵⁵)

### 练习

1.  创建一个 `Point2D` 类。你应该能够创建点（指定坐标，或默认为 (0,0)），打印它们，并比较它们。我们暂时不提供 `<` 等运算符（如果 `point1 < point2`，这意味着什么？），但我们可以用 `==` 和 `!=` 来比较它们。
2.  创建一个 `Fraction` 类。你应该能够创建分数（指定分子和分母，或默认为 0/1），打印它们，并使用所有可用的比较运算符来比较它们。

## 赋值运算符与 `*this`

我们如何将一个 `String` 赋值给另一个？

```
operator= (other)
    删除旧内存
    分配新内存，大小足以容纳 other 的内容
    复制内容
```

还有一件事 `=` 总是会做：它会返回一个值。我们通常像 `A=B;` 这样调用它，但下面这种写法也是合法的：

```cpp
A = B = C;
```

由于 `=` 是从右向左处理的，这意味着

```cpp
A = (B = C);
```

这实际上意味着，在执行 `B=C` 时，将 `C` 的值赋给 `B`，返回得到的值，并将其通过 `=` 传递给 `A`。因此，`B=C` 必须返回 `B` 变成的值。

```
operator= (other)
    删除旧内存
    分配新内存，大小足以容纳 other 的内容，并
    复制内容
    返回 "this"
```

或者

```cpp
const String& String::operator=  (const String& other)
{
    if (contents_) delete[] contents_;           //删除旧内存
    contents_ = new char[strlen(other.c_str()) + 1]; //获取新内存
    //+1 是为最后的 '\0' 预留空间
    strcpy(contents_, other.c_str());            //复制内容
    return *this;
}
```

当你在成员函数中时，`this` 被定义为“这个”对象的内存地址。由于 `this` 是一个指向对象的指针，`*this` 就是对象本身。（虽然我们可以使用不带 `*` 的 `this`，但很少这样做。）我们希望 `=` 返回“这个”对象变成的值；现在它做到了。

`*this` 始终是 `=` 应该返回的东西。由于 `+=`、`-=` 等运算符也会返回新修改的对象，因此它们也返回 `*this`。

我想我会重写转换构造函数和 `operator=`，将它们共有的代码提取出来，放到一个新的函数 `copy` 中。代码复用。

```cpp
String::String (const char* other="") { copy(other); }
const String& String::operator= (const String& other)
{
    if (contents_) delete[] contents_; copy(other.c_str());
    return *this;
}
void String::copy(const char* str)
{
    contents_ = new char[strlen(str) + 1]; //获取新内存
    //+1 是为最后的 '\0' 预留空间
    strcpy(contents_, str);                //复制内容
}
```

另一个最需要说明的是 `=` 的返回类型。

假设它是这样写的：

```cpp
String String::operator= (const String& other);
```

由于没有 `&`，它会调用拷贝构造函数来制作一个返回值的副本。这需要时间，因为它必须逐个字符地复制数组。如果我们返回的不是副本，而是对象本身（`*this`），就可以节省时间。

```cpp
String& String::operator= (const String& other);
```

但我不希望任何东西修改返回的值，所以我添加了 `const`。

```cpp
const String& String::operator= (const String& other);
```

没有安全漏洞；没有创建额外的副本。黄金法则时间到了。

### 赋值运算符的黄金法则

每个赋值运算符（`=`、`+=`、`-=` 等）都应该返回 `*this`。

……作为常量引用（例如，`const String&`）。

这是另一条规则。

### `=` 的黄金法则

始终显式定义 `=`。

原因与拷贝构造函数相同：如果你不定义，编译器会为你定义，而且它可能会以一种愚蠢的方式定义。对于 `String`，它会将其定义为复制内存地址。而我们正试图摆脱这种情况。

### 防错指南

一个常见的错误：把 `TheClassName::` 放在错误的东西前面。

```cpp
String::const String& operator=... //const 是 String 的成员？！
```

错误信息可能令人困惑，也可能清晰，具体取决于编译器。无论哪种情况，解决方法都是将 `TheClassName::` 放在函数名的左端。`const String&` 是返回类型；`String::operator=` 是函数名。

### 练习

1.  为之前练习中的 `Point2D` 类添加 `=`。
2.  为 `Fraction` 类添加 `=`。
3.  如果你这样写：`myStr = myStr;`，在 `String::operator=` 中会发生什么？修复 `=` 以避免该问题。我的答案在示例 17-2 中。

## 算术运算符

现在我们来做一个“算术”风格的运算符：`+`。我认为将 `+` 定义为连接是合理的。如果 `word=="cat"` 且 `addon=="fish"`，那么 `word+addon` 应该是 `"catfish"`。

我们将编写 `+=` 和 `+`。使用 `String` 的程序员可能两者都需要，如果他们不得不猜测我们提供了哪一个，他们有理由感到恼火。

```
operator+= (other String)
    记住旧内容
    分配新内容，大小要足够容纳 other.contents
    将旧内容复制到新内容中
    追加 other 的内容
    删除旧内容
    返回 *this
```

顺序很重要。如果我们在使用旧内容之前就删除它，就会丢失其中的内容。

```cpp
const String& String::operator+= (const String& other)
{
    char* oldContents = contents_;
    contents_ = new char [size() + other.size() + 1];
    //末尾多 1 个空间用于空字符
    strcpy (contents_, oldContents);  //将旧内容复制到新内容
    strcat (contents_, other.c_str());//追加 other 的内容
    delete [] oldContents;
    return *this;
}
```

足够好了。现在我可以直接在类定义中内联实现 `operator+`。我应该也让它返回 `const String&` 吗？

```cpp
const String& operator+ (const String& other) const
//这里有些问题...
{
    String result = *this; result += other; return result;
}
```

让我们看看调用它时会发生什么。

假设在 `main` 中，我们写了 `copied = word+addon`。首先，我们调用 `operator+`。它创建了自己的 `result`（图 17-1）。

![../images/477913_1_En_17_Chapter/477913_1_En_17_Fig1_HTML.png](img/477913_1_En_17_Fig1_HTML.png)

图 17-1

正在工作的 `operator+`（有缺陷的版本）

然后它返回自己的 `result` 并结束（图 17-2）。但是 `result` 作为 `+` 的局部变量，在 `+` 完成时被销毁，因此 `main` 得到的东西在它拿到时已经不存在了。使用它将是一个坏主意。

![../images/477913_1_En_17_Chapter/477913_1_En_17_Fig2_HTML.png](img/477913_1_En_17_Fig2_HTML.png)

图 17-2

`operator+`（有缺陷的版本）返回其值

解决方案是返回一个副本。它将一直存在，直到不再需要它。

```cpp
String String::operator+ (const String& other) const //这样更好
{
    String result = *this; result += other; return result;
}
```

### 返回的黄金法则

`const &`

局部变量不应使用 `const &` 返回。

在函数返回后仍然存在的对象，包括 `*this` 和数据成员，可以这样返回。如果它们是类类型，则应该这样返回。

为什么让 `+` 调用 `+=`，而不是反过来？`+` 会创建两个副本：局部变量 `result` 以及我们返回时创建的副本。`+=` 没有局部变量，并且返回 `const &`，因此效率相当高。如果我们让它调用 `+`，它就必须进行额外的复制。

`+` 应该始终像这里这样编写，无论我们是在添加字符串、数字还是“heffalumps”（不管它们是什么）。它可以被复制到一个个程序中。

### 练习

1.  为 `Point2D` 添加 `+`、`+=`、`-` 和 `-=`。还要添加 `*`、`*=`、`/` 和 `/=`。引用 `point1/point2` 可能没有意义，但引用 `point1/2` 确实有意义——你会将两个坐标都除以 2 来得到一个新的 `Point2D`。因此，`*`、`*=`、`/` 和 `/=` 的“other”参数将是 `int`。
2.  为 `Fraction` 添加 `+`、`-`、`*`、`/` 以及 `+=`、`-=`、`*=` 和 `/=`。

## `[]` 和 `()`

现在我们将支持使用 `[]` 来访问单个字符。

```cpp
char  String::operator[] (int index) const { return contents_[i]; }
```

我们只完成了一半，因为虽然我们可以这样写：

```cpp
char ch = myString[0];
```

但如果我们这样写：

```cpp
myString[0] = 'a';
```

编译器会报错：“需要左值。”

这意味着（非常粗略地说——我尽量简化）`=` 左侧的东西不是那种可以放在 `=` 左侧的东西：它是不可修改的。如果你想修改 `myString`，你需要的不是元素的副本，而是元素本身：

```cpp
char& String::operator[] (int index)       { return contents_[i]; }
```

编译器不会混淆吗？两个函数除了返回类型外完全相同？但它们并不完全相同：一个是 `const` 的。因此 C++ 会将 `const` 版本应用于不可修改的对象，而将非 `const` 版本应用于可修改的对象。

```cpp
const String S ("Hello");
cout << S[0] << endl;      // 正确；使用 const 版本的 []
String T("Goodbye");
T[0] = 'Z';                // 也正确；使用非 const 版本，该版本
// 返回一个可修改的对象
```

### `[ ]` 的黄金法则

如果你定义了 `[]`，你需要两个版本：

`<type>  operator[] (int index) const { ... }`

`<type>& operator[] (int index)       { ... }`

`{}` 之间的代码几乎肯定是相同的。

你也可以添加 `()` 运算符。我们可能想这样写 `mystring (2, 5)` 来获取包含字符 2 到 5 的子字符串。这是它的原型；实现请参见示例 17-2。

```cpp
String String::operator () (int start, int finish) const;
```

你可以拥有不同参数数量的 `()` 运算符。我不使用它们，因为对我来说像 `mystring (2, 5)` 这样的写法不够清晰，但如果你需要，它就在那里。

### 练习

1.  为 `Point2D` 添加 `[]`（`const` 和非 `const` 版本）。`point1[0]` 是 x 坐标，`point1[1]` 是 y 坐标。

2.  …或者为 `Fraction` 添加。`myFraction[0]` 是分子，`myFraction[1]` 是分母。

## `>>` 和 `<<`：非类成员的运算符

我还想使用 `>>` 和 `<<` 配合 `cin` 和 `cout` 或其他文件来打印 `String`。

我们不能将这些运算符写成成员函数。记住，运算符左侧的东西始终是“this”对象。但在 `cout << myString` 中，左操作数是 `cout`。如果我们将 `operator<<` 写成 `String` 的成员函数，那么 `cout` 就必须是一个 `String`。

解决办法是将运算符写成非成员函数：

```cpp
// 这放在类定义外部
ostream& operator<< (ostream& out, const String& foo);
{
...
return out;
}
```

我让它返回 `ostream&`，是因为当我将 `<<` 链式使用时（例如 `cout << X << Y`）。运算顺序是 `(cout << X) << Y`；也就是说，`cout << X` 完成其工作，然后返回其“值”`cout`，这样下一个 `<<` 就有了 `cout` 作为左操作数，并可用于打印。

这是我的第一次尝试。

```cpp
inline                                               // 在 string.h 中
std::ostream& operator<< (std::ostream& out, const String& foo)
{
out << foo.contents_; return out;
}
```

这无法编译。`foo.contents_` 是私有的。

我们可以通过一个访问函数返回 `contents_`，但这是一个更通用的解决方案：

```cpp
class String
{
public:
...
void print (std::ostream& out) const { out << c_str(); }
...
};
inline
std::ostream& operator<< (std::ostream& out, const String& foo)
{
foo.print(out); return out;
}
```

我们刚刚以一种适用于我们编写的任何类的方式解决了隐私违规问题——这是一件好事。让我们类似地处理 `cin >>`：

```cpp
void String::read (std::istream& in);
inline
std::istream& operator>> (std::istream& in, String& foo) // 没有 const！
{
foo.read (in); return in;
}
```

`String::read` 比 `String::print` 更棘手。这是我的第一次尝试。

```cpp
void String::read (istream& in) { in >> contents_; }
```

问题是，我们不知道 `contents_` 是否有足够的空间来存储输入的内容。

解决方案：

```cpp
class String
{
public:
enum {BIGGEST_READABLE_STRING_PLUS_ONE   = 256};
// 我们可以读取的最大字符串，包括 '\0'
...
};
void String::read  (std::istream& in)
{
static char buffer [BIG_NUMBER_PLUS_ONE];
in >> buffer;
*this = buffer;
}
```

这是一个权宜之计——一个不够优雅的解决方案——但足够用了。如果你担心有人可能输入超过 256 个字符，那就把 `buffer` 设得更大。

你*可以*将其他运算符函数写成非成员函数：将我们之前称为 `*this` 的对象作为第一个参数传入：

```cpp
const String& operator=  (      string& left, const string& right);
bool          operator== (const string& left, const string& right);
```

我们通常不这样做，因为这些函数显然属于 `String`，并且需要访问私有数据成员。

### 练习

在两个练习中，如果你试图读取一个 `int` 而用户输入了一个 `char`，你的 `istream in` 会进入错误状态，无法继续读取。你可以使用 `in.clear()` 来修复：

1.  为 `Point2D` 类添加 `ostream <<` 和 `istream >>` 运算符。

2.  …或者为 `Fraction` 类添加。

## `++` 和 `--`

说 `myString++` 没什么意义，所以我将切换到练习中的 `Fraction` 示例。

`myFraction++` 应该给 `myFraction` 加 1。回想一下，`++` 有两个版本：`++myFraction`，意思是加 1 并返回结果；以及 `myFraction++`，意思是加 1 并返回加之前的值。

这是前置递增版本：

```cpp
const Fraction& Fraction::operator++ ()  // 用于 ++myFraction
{
*this += 1;           // 给这个 Fraction 加 1
//（Fraction 当然可以从 int 转换？）
return *this;
}
```

我们如何区分后置递增版本？不能通过名称，也不能通过参数数量……所以 C++ 为此专门设计了一个权宜之计：

```cpp
Fraction Fraction::operator++ (int junk) // 用于 myFraction++
{
Fraction result = *this;
++(*this);           // 再次代码复用
return result;
}
```

这里的 `int` 参数实际上*就是*垃圾：它只是一个占位符，用于将这个 `++` 运算符与另一个区分开。

### 练习

1.  为 `Point2D` 添加 `++` 和 `--` 的两个版本，并进行测试。`myPoint++` 会给 `x_` 分量加 1。

2.  为 `Fraction` 添加 ++ 和 -- 的两个版本，并进行测试。

## 显式调用构造函数

这样写没问题：

```cpp
String A;
A =  "moo"; // 转换构造函数创建一个
// 包含 "moo" 的 String，传递给 =
A += "moo"; // 转换构造函数创建另一个，传递给 +=
// 现在 A == "moomoo"
```

下面是一些*行不通*的写法。

```cpp
A = "moo" + "moo";
```

当 C++ 执行 `+` 时，它不知道你想要的是属于 `String` 的 `+`，因为两个操作数都不是 `String`！所以它会使用字符数组对应的 `+`，将内存地址相加，并将 `A` 设置为一个奇怪的值。

这样写可以：

```cpp
A = String("moo") + "moo";
```

这里对 `String` 的调用是一个“对构造函数的显式调用”。它创建了一个临时的 `String` 变量，从未命名；然后 C++ 对其应用 `operator+` 调用。当它处理完这个未命名的 `String` 后，会将其删除。

这是 `Point2D` 的例子：

```cpp
myPoints[0] = Point2D (2, 5);
myPoints[1] = Point2D (3, 7);
...
```

### 练习

1.  编写一个程序，声明五个 `Point2D` 对象并通过显式调用构造函数打印它们，而不将它们命名为变量。

2.  编写一个程序，声明五个 `Fraction` 对象并通过显式调用构造函数将它们相乘，而不将它们命名为变量。

## 最终的 `String` 程序

示例 17-1 和 17-2 展示了完整的 `String` 类；示例 17-3 对其进行了测试。

```
//class String, for char arrays
//      -- from _C++ for Lazy Programmers_
#include 
#include 
#include "string.h"
using namespace std;
const String& String::operator=  (const String& other)
{
if (this == &other) return *this; //never assign *this to itself
if (contents_) delete[] contents_; copy(other.c_str());
return *this;
}
void String::copy(const char* str)
{
contents_ = new char[strlen(str) + 1]; //get new memory
//The +1 is room for final '\0'
strcpy(contents_, str);                //copy contents over
}
const String& String::operator+= (const String& other)
{
char* oldContents = contents_;
contents_ = new char [size() + other.size() + 1];
//1 extra space at the end for the null char
strcpy (contents_, oldContents);  //copy old into new
strcat (contents_, other.c_str());//append other contents
delete [] oldContents;
return *this;
}
String String::operator () (int start, int finish) const
{
//This constructs the substring
String result = *this;
strcpy (result.contents_, contents_+start);
//contents_+start is the char array that is
//  "start" characters after contents_ begins
result.contents_[finish-start+1] = '\0';
//the number of chars in this sequence
//  is the difference plus 1
return result;
}
void String::read  (std::istream& in)
{
static char buffer [BIGGEST_READABLE_STRING_PLUS_ONE];
in >> buffer;
*this = buffer;
}
Example 17-2
string.cpp
```

```
//String class
//      -- from _C++ for Lazy Programmers_
#ifndef STRING_H
#define STRING_H
#include  //uses cstring functions all over
class String
{
public:
enum {BIGGEST_READABLE_STRING_PLUS_ONE   = 256};
//biggest string we can read, incl '\0'
String (const char* other="") { copy(other);             }
String (const String &other) : String (other.c_str())   {}
//a "delegated" ctor
~String()         { if (contents_) delete [] contents_;  }
//access function
const char* c_str() const    { return contents_;         }
//other functions, not operators
int       size () const { return (int) strlen (c_str()); }
//Inefficient! Is there a better way?
bool operator! () const { return ! size();               }
//comparison operators
bool operator (const String& other) const
{
return strcmp (c_str(), other.c_str()) >  0;
}
bool operator= (const String& other) const
{
return strcmp (c_str(), other.c_str()) >= 0;
}
bool operator== (const String& other) const
{
return strcmp (c_str(), other.c_str()) == 0;
}
bool operator!= (const String& other) const
{
return ! (*this == other);
}
//assignment and concatenation
const String& operator=  (const String& other);
const String& operator+= (const String& other);
String        operator+  (const String& other) const
{
String result = *this; result += other; return result;
}
//[] and substring
char  operator[] (int index) const { return contents_[index]; }
char& operator[] (int index)       { return contents_[index]; }
String operator () (int start, int finish) const;
//I/O functions
void read  (std::istream& in );
void print (std::ostream& out) const{ out > (std::istream& in, String& foo)
{
foo.read (in); return in;
}
inline
std::ostream& operator<< (std::ostream& out, const String& foo)
{
foo.print(out); return out;
}
#endif //STRING_H
Example 17-1
string.h
```

示例 17-3 中的驱动程序使用了函数 `void assert (bool condition)`，该函数会验证 `condition` 是否为真——如果为假，则会使程序崩溃。这很好：如果出现问题，我们就能知道。

```
//Driver program to test the String class
//      -- from _C++ for Lazy Programmers_
#include 
#include   //for assert, a function which crashes
//  if the condition you give is false
//used for debugging
#include "string.h"
using namespace std;
int main ()
{
//using consts to ensure const functions are right
const String EMPTY;
const String ABC ("abc");
//Testing default ctor, conversion ctor from char*, ==, !=, !
assert (EMPTY == ""); assert (! EMPTY); assert (! (EMPTY != ""));
assert (ABC != "");                     assert (! (ABC == ""));
//Testing c_str, size ...
assert (strcmp (ABC.c_str(), "abc") == 0);
assert (ABC.size() == 3);
//Test >, >=, = "abd"));
assert (ABC   "abd"));
assert (ABC >  "abb");  assert (! (ABC = "abb");  assert (! (ABC = ABC);
//Test []
String xyz = "xyz";
assert (xyz[1] == 'y'); xyz[1] = 'Y';
assert (xyz[1] == 'Y'); xyz[1] = 'y';
assert (ABC[1] == 'b'); //const version
//Test =, ()
xyz = "xyz and more";
assert(xyz(4, 6) == "and");
//Testing copy ctor  ...
assert (ABC == String(ABC));
//Testing + (and thereby +=); =; also c_str
String ABCDEF = ABC+"def";
assert (ABCDEF == "abcdef");
assert (strcmp (ABCDEF.c_str(), "abcdef") == 0);
//Testing >
String input;
cout > input;
cout << "You entered:\t" << input << endl;
cout << "If no errors were reported, "
<< "class String seems to be working!\n";
return 0;
}
Example 17-3
A driver for String
```

### 练习

1. 使用 `assert` 和显式构造函数调用，测试你的 `Point2D` 类。
2. ……或者测试你的 `Fraction` 类。

### `#include <string>`

那么，我一直隐藏的事实是：C++ 已经拥有一个字符串类，你现在知道如何使用它了。你需要包含 `#include <string>`。其类型是 `string`，而不是 `String`。

脚注 1   2   3   4   5   6