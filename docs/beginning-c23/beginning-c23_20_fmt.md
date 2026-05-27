# 21. 受约束模板与概念

模板定义了 C++ 实体的参数化族，例如函数（第 10 章）或类类型（第 17 章）。在实践中，模板大多参数化于看似任意的类型。然而，大多数模板不能为任意类型实例化；至少不会没有错误。例如，二元 `std::max<>()` 函数模板只能为支持 `<` 运算符的类型实例化。而 `std::vector<>` 和 `std::optional<>` 类模板可能无法为引用类型、`void` 或数组类型实例化。无论你是否意识到，你自己的大多数模板也有类似的限制。

所有这些模板的一个共同点是，对其模板类型参数的限制都是*隐式*的，并且源于依赖类型的值如何使用，通常深埋在模板代码内部。没有任何东西*显式*阻止你为没有 `<` 运算符的值调用 `max<>()`，或尝试创建诸如 `vector<int[]>` 或 `optional<int&>` 类型的对象。只是这样做会导致大量通常难以理解的模板实例化错误。而且，在模板头部没有任何指示的情况下，你怎么知道哪些参数可以使用，哪些不能使用？除了剖析模板代码之外，你最好的办法是查找代码注释或在线 API 文档——众所周知，这些往往缺乏。

在本章中，你将学习

*   什么是概念，以及设计良好的概念具有哪些品质
*   如何定义你自己的概念
*   如何使用标准库提供的概念
*   如何使用约束显式编码对模板类型参数的限制，以及为什么这样做能使你的模板更易于使用
*   什么是基于约束的函数模板重载，以及它如何允许你为选定的类型族特化你的算法或数据结构
*   概念可以在模板上下文之外使用，以约束占位符类型，例如 `auto`、`auto*`、`const auto&`

你在本章中学习的所有语言和库特性都是在 C++20 中引入的。

## 无约束模板

到目前为止你定义的所有模板，以及 C++20 之前标准库中的所有模板，都是*无约束模板*。尽管这类模板几乎总是对其模板参数带有*隐式*要求，但在其定义中没有任何内容*显式*说明这些要求是什么。这使得人们很难发现这些模板可以或应该如何使用。更糟糕的是，每当你意外地将模板与不合适的类型参数一起使用时，编译器通常会向你倾倒大量令人困惑的错误信息。作为（极端的）例子，我们邀请你尝试编译下面这个看似无害的程序。

```
// Ex21_01.cpp – 类模板实例化错误
import std;
class MyClass { /* 只是一个虚拟类 */ };
int main()
{
  std::vector v;
  MyClass one, other;
  auto biggest{ std::max(one, other) };
  std::set objects;
  objects.insert(MyClass{});
  std::list numbers{ 4, 1, 3, 2 };
  std::sort(begin(numbers), end(numbers));
}
```

我们在 2020 年将这段程序喂给某个编译器时，它产生了近 2000 行（！）的错误信息，而表现稍好的编译器也勉强将其控制在 500 行以下。在这片错误的丛林中，最多只能找到一些间接线索，告诉你做错了什么。如果你是模板新手，祝你好运能从中理出头绪！

当然，你对这些特定的模板并不陌生。那么在继续阅读之前，你知道我们在所有四种情况下做错了什么吗？

正如我们在本章引言中提到的，`vector<>` 不能为引用类型实例化（就像你不能使用 `new int&[...]` 创建引用的动态数组一样），而 `std::max()` 的二元重载仅适用于支持 `operator <` 的对象。结合第 20 章的内容，你也知道不要将不支持 `<` 的对象插入到*有序*集合中。

只有 `Ex21_01` 的最后一个例子可能不太明显。尝试对整数列表进行排序会有什么问题呢？如果你查看生成的大量错误信息，很可能看起来像这样：

```
[...]
error: invalid operands to binary expression (...)
std::__lg(__last - __first) * 2,
~~~~~~ ^ ~~~~~~~
note: candidate: [...]
[...]
note: candidate: [...]
[...]
[...] note: in instantiation of function template specialization 'std::__sort, __cxx::__ops::_Iter_less_iter>' requested here
std::__sort(__first, __last, _cxx::__ops::__iter_less_iter());
^
[...] note: in instantiation of function template specialization [...] requested here
std::sort(begin(numbers), end(numbers));
^
[...]
```

每当你误用像 `std::sort()` 这样的无约束模板时，编译器会盲目地从大量模板中实例化代码块，尝试编译所有代码，然后开始抱怨每一个无法编译的语句或表达式——通常会有很多这样的错误。在我们对 `std::sort(begin(numbers), end(numbers))` 的错误列表进行大量删减后，我们只突出显示了其中一个错误（实际上有多个）：“二元表达式的操作数无效”？哪个二元表达式？

事实是，你并不关心。你不关心具体哪些表达式编译失败，编译器为每个表达式排除了哪些候选（错误列表中的众多“候选”注释），也不关心所有这些错误可以追溯到模板代码的哪些行。你只关心*你的代码*中*哪里*出错了，*做错了什么*，以及理想情况下如何修复。

要找出代码中哪里出错，你通常需要从大量无关的诊断信息中层层向下查找。也就是说，最有价值的信息通常位于此类错误列表的末尾。而找出*做错了什么*往往更加困难。你可以做的一件事是查看实例化模板的声明。在我们的例子中，我们追溯到对 `std::sort()` 的调用，其声明可能如下所示：

```
template
void sort(_RandomAccessIterator first, _RandomAccessIterator last);
```

我们很幸运。编写这个特定标准库实现的人知道不要使用 `T` 作为此模板类型参数的名称。因此从这个名称我们可以推断出 `std::sort()` 期望随机访问迭代器（参见第 20 章）。然而从第 20 章可知，`std::list<>` 只提供双向迭代器。无法直接跳转到链表中的某个特定点；你必须线性遍历节点链。这就是链表迭代器不支持 `+`、`–`、`+=`、`-=` 或 `[]` 运算符的原因——而 `std::sort()` 的实现必然会用到其中一些运算符。

**提示**

你应该改用列表容器的 `sort()` 成员函数来对其元素进行排序。

## 约束模板

因此，在编译诸如 `Ex21_01.cpp` 这样的代码时，我们会得到大量错误，其原因是编译器首先会完全实例化所有相关模板，以及这些模板所使用的所有模板，依此类推。这通常会导致大量代码中充斥着无效的声明和/或语句。在编译这些代码时，编译器会遇到许多不同的问题。由此产生的错误消息大多只指向模糊的、间接的症状，而这些症状源于模板内部深处某个黑暗的角落。从这些错误消息追溯到其根本原因（无效的模板参数）有时可能颇具挑战性。

不妨将此与调用一个常规函数（例如这个 `getLength()` 函数）进行对比：

```
std::size_t getLength(const std::string& s) { return s.length(); }
```

例如，当你调用 `getLength(1.23f)` 时，编译器不会通过指出 `1.23f` 没有 `length()` 成员来分散你的注意力。相反，它只会简单地告知你，你不能用参数 `1.23f` 调用 `getLength()`，因为 `float` 无法转换为 `std::string`。清晰且直击要点。事实上，编译器根本不会查看函数体。它所需的所有信息都在函数的签名中。而这些信息对你来说也同样唾手可得。

通过向模板的参数添加*约束*，你可以为模板实现同样的特性，即：

*   从模板头部就能立即清楚哪些模板参数是允许的，哪些是不允许的。
*   仅当模板参数满足所有约束时，模板才会被实例化。因此，你绝不应再看到因不当实例化模板而得到的无数晦涩错误。其意图是，一旦模板的所有约束都得到满足，实例化后的代码总能无错误地编译通过。
*   反之，任何违反模板约束的行为都会导致一条更接近问题根本原因的错误消息，即你试图使用不当的模板参数来使用模板。

例如，`std::ranges` 命名空间中的所有算法都是*受约束的函数模板*。作为预览，定义在 `std::ranges` 命名空间中的受约束版本的 `std::sort()` 看起来像这样（经过一定简化）：

```
template 
void sort(Iter first, Iter last);
// 参见第 10 章了解简化的函数模板语法...
void sort(std::ranges::random_access_range auto&& r);
```

`std::random_access_iterator<>` 和 `std::ranges::random_access_range<>` *概念*对这些模板的类型参数表达了*类型约束*。尽管我们尚未解释什么是概念和类型约束，但我们相信你大致能想象它们在 `sort()` 示例中的语义。无需再查看模板体就能知道允许用哪些类型来实例化这些模板；模板头部会告诉你。至少，为模板添加约束显然已经使代码更具*自文档性*。

但这些约束不仅对你而言有意义。它们还能让编译器免于徒劳地尝试编译用无效模板参数实例化的代码，这反过来也让你免于在由此产生的错误洪流中艰难跋涉。例如，你可以将 `Ex21_01` 中的 `std::sort()` 语句替换为使用受约束的 `std::ranges::sort()` 模板：

```
std::list numbers{ 4, 1, 3, 2 };
std::ranges::sort(numbers);
```

在我们尝试使用的一个编译器上，我们得到了一系列编译器错误，开头如下：

```
[...] error: no matching function for call [...]
std::ranges::sort(numbers);
^~~~~~~~~~~~~~~~~
[...] note: candidate template ignored: constraints not satisfied [...]
[...] note: because 'std::list &' does not satisfy 'random_access_range'
```

虽然我们仍然省略了一些杂乱信息（顺便说一句，你的 IDE 肯定也能帮你处理这些），但这些错误实际上已经好得超乎合理预期了。第一条消息清楚地告诉你*在哪里*做错了，而随后的注释则相当充分地解释了*做错了什么*。如果你将这些消息与我们之前从无约束的 `std::sort()` 模板实例化中收到的消息进行比较，这一点尤其令人印象深刻。

至此，本章的主要结论应该已经明确：如果可用，始终使用受约束的模板，并且始终约束你自己的模板（至少是那些你打算在代码库中重用或与他人共享的模板）。不过，在我们展示如何向自己的模板添加约束之前，我们必须先介绍用于表达其需求的语言特性：概念。

**提示**

始终优先使用 `std::ranges` 命名空间中的算法，而非 `std` 命名空间中的算法。这不仅是为了直接操作范围（参见第 20 章），也是在使用显式迭代器对时。得益于其模板参数上的约束，如果你犯了错误，这些算法应该能产生更好的错误消息。另一个额外好处是，许多 `std::ranges` 算法接受一个可选的投影函数参数（另请参见第 20 章）。

## 概念

从概念上讲，*概念*是一组命名的*需求*。我们将需求分为三类：

*   *语法需求*。例如，对于 `i` 是一个随机访问迭代器，诸如 `i + n`、`i -= n` 和 `i[n]` 这样的表达式对于整型 `n` 都应该是有效的。
*   *语义需求*。一个对象提供了必要的运算符使得 `i + n`、`i -= n` 和 `i[n]` 能够编译通过，并不代表这些运算符的行为也符合我们对随机访问迭代器的期望。例如，`i[n]` 应该等价于 `*(i + n)`，`i -= n` 等价于 `i += -n`，而 `i += n` 等价于 `n` 次 `++i`（对于正数 `n`）。`++i` 之后的 `--i` 应该让你回到起点，`&(i += n)` 应该等于 `&i`，等等。语义需求通常比语法需求多得多。
*   *复杂度需求*。诸如 `i + n` 和 `i -= n` 这样的表达式需要在常数时间内求值，无论 `n` 的大小如何。因此，不允许实现将这些运算符用 `++` 或 `--` 运算符来实现。

然而，我们唯一能放入实际代码中的需求是语法需求。这也是编译器能够明确强制执行的唯一一类需求（自动验证语义或复杂度需求充其量非常困难，而且通常被证明是不可能的）。但这并不意味着其他需求就不那么重要——恰恰相反，一个概念所隐含的语义和复杂度需求往往比语法需求重要得多。

**提示**

以代码注释和/或其他代码文档的形式，明确指定一个概念中所有非显而易见的语义和复杂度需求。

**警告**

避免使用仅包含语法需求（例如“有一个 + 运算符”）的概念。随机访问迭代器、数字、字符串等都有 + 运算符，但它们显然建模了完全不同的概念。一个概念的首要意图是建模某种*语义*概念（例如“迭代器”、“数字”、“范围”或“全序”），并带有*语义*需求（“行为如同内置指针”或“遵循算术性质，如交换律、传递律或结合律”）。我们只能通过编码和强制执行概念的语法方面来近似实现这一点，这一事实并不会削弱其重要性。

### 概念定义与表达式

*概念定义* 是一组命名*约束*的模板，其中每个约束为一个或多个模板参数规定一项或多项要求。通常，它具有以下形式：

```
template <模板参数列表>
concept 概念名称 = 约束表达式;
```

与其他模板类似，概念的参数列表指定一个或多个模板参数。与往常一样，这些参数主要是类型参数，尽管技术上允许非类型模板参数（需遵循通常的限制）。然而，与其他模板不同，概念永远不会被编译器实例化，也不会生成可执行代码。相反，应将概念视为编译器在编译时评估的函数，用于判断一组实参是否满足给定的约束。

概念定义体中的约束是逻辑表达式，由类型为 `bool`（且必须是 `bool`；不允许类型转换）的一个或多个常量表达式通过合取（`&&`）和/或析取（`||`）组成。如第 8 章所述，*常量表达式*是编译器可以在编译时评估的任何表达式。以下是一个简单示例：

```
template <typename T>
concept Small = sizeof(T) <= sizeof(int);
```

我们说，如果类型 `T` 满足其约束表达式，则它*模型化*了某个概念。因此，如果 `T` 类型对象的物理大小不超过单个 `int` 的大小，则类型 `T` 模型化 `Small<>`。

要验证给定类型是否模型化某个概念，可以使用*概念表达式*。概念表达式由概念名称后跟尖括号内的模板实参列表组成。例如，`Small<char>` 和 `Small<short>` 等表达式求值为 `true`，而 `Small<double>` 和 `Small<std::string>` 通常求值为 `false`。

概念通常完全或至少部分地通过其他概念的概念表达式来定义。以下是一些示例：

```
template <typename T>
concept Integer = SignedInteger<T> || UnsignedInteger<T>;
template <typename I>
concept RandomAccessIterator = BidirectionalIterator<I>
                                && /* 随机访问迭代器的额外语法要求... */;
```

因此，如果类型 `I` 模型化 `SignedInteger<>` 或 `UnsignedInteger<>`（两者均为假设概念），则它模型化 `Integer<>`。而要使类型模型化 `RandomAccessIterator<>`，它必须首先模型化 `BidirectionalIterator<>` 概念。当然，最终你需要的不仅仅是概念表达式。你还需要表达概念的实际语法要求，例如上述针对 `RandomAccessIterator<>` 的特定要求。为此，通常使用*要求表达式*。

### 要求表达式

`requires` 表达式采用以下形式之一：

```
requires { 要求序列 }
requires (参数列表) { 要求序列 }
```

其可选参数列表类似于函数定义的参数列表（但不允许默认实参值）。它用于引入 `requires` 表达式体内部的类型化变量（不允许常规变量声明）。在该体中，你可以通过这些参数名称构建表达式。请注意，`requires` 表达式的参数永远不会绑定到实际实参，其体中的表达式也永远不会被执行。编译器对这些表达式所做的全部工作就是检查它们是否构成有效的 C++ 代码。通过后续章节的示例，这一点将变得清晰。

`requires` 表达式的体由一系列*要求*组成。每个要求以分号结尾，可以是*简单要求*、*复合要求*、*类型要求*或*嵌套要求*。下面我们逐一介绍这些要求类型。

## 简单要求

*简单要求*由任意 C++ 表达式语句组成，如果该表达式作为实际可执行代码的一部分能够无错误地编译，则该要求得到满足。以下示例展示了之前 `RandomAccessIterator<>` 概念定义的更完整版本：

```cpp
template <typename Iter>
concept RandomAccessIterator = BidirectionalIterator<Iter>
&& requires (Iter i, Iter j, int n)
{
    i + n; i - n; n + i;
    i += n; i -= n;
    i[n];
    i < j; i > j; i <= j; i >= j;
    i == j; i != j;
    i - j;
};
```

这个 `requires` 表达式包含十个简单要求。如果所有对应表达式都有效，则其求值为 `true`。在此示例中，所有表达式都对两个参数名称应用了某种运算符，但也可以使用任何形式的表达式，包括字面量、函数调用、构造函数调用、类型转换、类成员访问等。你在这些表达式中使用的所有变量必须是全局变量或在参数列表中引入的变量。也就是说，你不能像下面这样以常规方式声明局部变量：

```cpp
requires (Iter i, Iter j)
{
    int n;                                 /* 错误：不是表达式语句 */
    i + n; i - n; n + i; i += n; i -= n; i[n]; /* 错误：未声明的标识符 n */
    i < j; i > j; i <= j; i >= j; i == j; i != j;
    i - j;
}
```

### 提示

为了更好地表达实际要求，你应该为 `requires` 表达式中未在任何有效要求其为非 `const` 的表达式中的每个参数的类型添加 `const` 限定符。如有必要，你可以引入同一类型的 `const` 和非 `const` 变量。以下是如何按此思路改进 `RandomAccessIterator<>` 的定义：

```cpp
template <typename Iter>
concept RandomAccessIterator = BidirectionalIterator<Iter>
&& requires (const Iter i, const Iter j, Iter k, const int n)
{
    i + n; i - n; n + i; i[n];    // 要求能在 const 操作数上工作
    k += n; k -= n;               // 只有这些（左）操作数必须是非 const 的
    i < j; i > j; i <= j; i >= j; // 要求能在 const 操作数上工作
    i == j; i != j;               // 要求能在 const 操作数上工作
    i - j;                        // 要求能在 const 操作数上工作
};
```

## 复合要求

*复合要求*与简单要求类似；除了断言给定表达式必须有效之外，复合要求还可以禁止该表达式抛出异常和/或约束其求值结果的类型。复合要求可以有以下几种形式。

```cpp
{ expr };                    // expr 是一个有效表达式（等同于 expr;）
{ expr } noexcept;           // expr 有效且从不抛出异常
{ expr } -> type-constraint; // expr 有效且其类型满足 type-constraint
{ expr } noexcept -> type-constraint;
```

第一种形式 `{` *expr* `};` 完全等同于对应的简单要求。然而，`noexcept` 关键字增加了要求：*expr* 必须已知从不抛出异常。换句话说，要满足 `noexcept` 要求，*expr* 调用的任何函数都必须是 `noexcept` 的（无论是显式还是隐式；参见第 16 章）。作为此类复合要求的一个示例，下面是一个针对析构函数不得抛出的类型的概念：

```cpp
template <typename T>
concept NoExceptDestructible = requires (T& value) { { value.~T() } noexcept; };
```

由于析构函数大多是隐式 `noexcept` 的（参见第 16 章），几乎所有类型都满足 `NoExceptDestructible<>`。请注意，即使是像 `int` 或 `double` 这样的基础类型，也表现得好像它们有一个公有析构函数，正是为了便于实现此类泛型表达式。

### 警告

复合要求的表达式花括号内没有分号。但一如既往，整个复合要求之后有一个分号。同时注意不要忘记表达式周围的花括号（特别是因为 `->` 本身也是一个有效运算符！）。

复合要求最常见的用途是约束表达式求值结果的类型。例如，在我们的 `RandomAccessIterator<>` 示例中，迭代器仅仅支持所有十个必需的运算符是不够的；我们还期望 `i + n` 的结果是一个新的迭代器，`i < j` 可以转换为 `bool`，等等。考虑到这一点，以下是更新后的定义：

```cpp
template <typename Iter>
concept RandomAccessIterator = BidirectionalIterator<Iter>
&& requires(const Iter i, const Iter j, Iter k, const int n)
{
{ i - n } -> std::same_as<Iter>;
{ i + n } -> std::same_as<Iter>;   { n + i } -> std::same_as<Iter>;
{ k += n }-> std::same_as<Iter&>;  { k -= n }-> std::same_as<Iter&>;
{ i[n] }  -> std::same_as<typename std::iterator_traits<Iter>::reference>;
{ i < j } -> std::convertible_to<bool>;
// ... 同样适用于 i > j, i = j
};
```

`std::same_as<>` 和 `std::convertible_to<>` 是两种常用于表达复合要求中*类型约束*的概念。顾名思义，它们的用法应该相当直观。`RandomAccessIterator<>` 中的复合要求现在断言：`i - n`、`i` + `n` 和 `n + i` 都必须产生一个类型为 `Iter` 的新迭代器（运算符 `+` 和 `-` 作用于 `const Iter` 且不改变 `i` 的值），`k += n` 和 `k -= n` 应求值为 `Iter` 引用类型的值（例如，对于类类型迭代器，这些运算符预期返回 `*this`），并且 `i[n]` 的类型应与 `*i` 的类型相同。`decltype()` 是一个特殊运算符，用于返回给定表达式的类型。最后，四个比较运算符必须求值为一个可以（隐式或显式）转换为 `bool` 的类型。

### 警告

复合要求中的 `->` 箭头后面必须紧跟一个*类型约束*（稍后定义），绝不能是*类型*。虽然很诱人，但以下语法是*不*允许的：

```cpp
requires(const Iter i, const Iter j, Iter k, const int n)
{
{ i - n } -> Iter;  /* 错误：Iter 是一个类型，不是类型约束！ */
// ...
};
```

*类型约束*，如同概念表达式一样，由一个概念名称后跟零个或多个尖括号内的模板参数组成。然而，类型约束的特殊之处在于，你指定的模板参数总是比概念定义中的模板参数少一个。对于一元概念，类型约束中的模板参数列表因此变为空。这种空的参数列表 `<>` 可以（并且通常）省略。例如，以下代码可能是随机访问容器概念的起始部分：

```cpp
template <typename Container>
concept RandomAccessContainer = requires (Container c)
{
{ c.begin() } -> RandomAccessIterator;   // 是 RandomAccessIterator<...> 的简写
// ...
};
```

尽管我们的 `RandomAccessIterator<>` 概念有一个类型参数，但在用作类型约束时它接受零个参数。标准库中的 `std::same_as<>` 或 `std::convertible_to<>` 概念同样有两个模板参数，然而在之前 `RandomAccessIterator<>` 的概念定义中，我们始终只指定了一个参数。

其工作原理是，`->` 左侧表达式的类型会被插入到类型约束中已指定的任何参数之前。因此，对于形式为 `{` *expr* `} -`> *concept*`<`*Args*`...>;` 的复合要求，实际求值的概念表达式是 *concept*`<decltype(`*expr*`),` *Args*`...>`。

## 类型要求与嵌套要求

类型要求与嵌套要求具有以下形式：

```cpp
typename name;         // name 是有效的类型名称
requires constraints;  // 与 'template <typename T> concept = constraints;' 相同
```

两者都相对直接。接下来，我们勾勒一个可能的 `String<>` 概念的部分内容，该概念同时使用了类型要求和嵌套要求（`std::ranges::range<>` 和 `std::integral<>` 是标准库定义的概念——其语义应显而易见）：

```cpp
template <typename S>
concept String = std::ranges::range<S> && requires(S& s, const S& cs)
{
typename S::value_type;
requires Character<typename S::value_type>;
{ cs.length() } -> std::integral<size_t>;
{ s[0] } -> std::same_as<typename S::value_type&>;
{ cs[0] } -> std::convertible_to<typename S::value_type>;
{ s.data() } -> std::same_as<typename S::value_type*>;
{ cs.data() } -> std::same_as<const typename S::value_type*>;
// ...
};
```

### 注意

在 `String<>` 概念定义中，除了第一次出现的 `typename` 关键字外，其余所有 `typename` 关键字都是必需的，以便让编译器正确解析模板。原因正如你可能从第 17 章回忆的那样，`S::value_type` 是一个依赖类型名称。你可能还会注意到，我们没有像在 `RandomAccessIterator<>` 中那样定义一个额外的整数变量，而是走了一条捷径，直接在 `s[0]` 和 `cs[0]` 表达式中使用了整数字面量 `0`。

`String<>` 的 `requires` 表达式中的第一个要求是*类型要求*。如果 `S::value_type` 命名了一个嵌套类、枚举类型或类型别名，则该要求得到满足。

第二个要求是*嵌套要求*，它由一个单一约束组成，要求（依赖）类型 `S::value_type` 满足 `Character<>` 概念。由于此约束仅引用模板类型参数 `S`，你也可以将其从 `requires` 表达式中提取出来。只有当嵌套要求的约束引用了由外部 `requires` 表达式的参数列表引入的变量时，嵌套要求才是必要的。

### 提示

类型要求的另一个常见用途是检查给定的类模板是否可以为给定类型进行（显式）实例化。此类类型要求的形式如下：

```cpp
typename MyClassTemplate<Args...>;  // MyClassTemplate 可以用 Args... 实例化
```

为完整起见，我们在 `String<>` 中使用的 `Character<>` 概念可以定义如下：

```cpp
template <typename C>
concept Character = std::same_as<std::remove_cv_t<C>, char>
|| std::same_as<std::remove_cv_t<C>, char8_t>
|| std::same_as<std::remove_cv_t<C>, char16_t>
|| std::same_as<std::remove_cv_t<C>, char32_t>
|| std::same_as<std::remove_cv_t<C>, wchar_t>;
```

为了与诸如 `std::integral<>` 之类的标准概念保持一致（顺便提一下，所有字符类型也满足 `std::integral<>`），我们倾向于对于所有字符类型 `C`，`Character<C>` 和 `Character<const C>` 都为 `true`。为此，我们使用标准*类型特征* `std::remove_cv_t<>` 来从类型 `C` 中剥离诸如 `const` 之类的限定符。你应该将类型特征视为对类型进行操作的编译时函数。在这种情况下，`std::remove_cv_t<>` 将一种类型转换为另一种类型。例如，`std::remove_cv_t<char>` 和 `std::remove_cv_t<const char>` 都会求值为类型 `char`。请注意，`Character<>` 的定义也再次说明 `std::same_as<>` 实际上是一个二元概念。

### 断言类型满足概念

在定义自己的类类型时，你会希望验证它们是否满足某些概念。反之，在定义新概念时，你会希望验证它们是否被某些类型所满足。你可以通过*静态断言*来实现这两者。通常，`static_assert(`*expr*`);` 是一种特殊声明，如果常量表达式 *expr* 求值为 `false`，则会导致编译错误。由于概念表达式与其他表达式一样是常量表达式，你也可以在静态断言中使用它们。以下是一个应用此想法来确认我们之前的概念定义确实有效的示例。

```cpp
// Ex21_02.cpp – 断言类型满足概念
import std;
template <typename T>
concept BidirectionalIterator = true; // 欢迎进一步完善所有要求...
// 在此处包含之前这些（有时是部分的）概念定义：
// NoExceptDestructible, String, Character, 和 RandomAccessIterator。
static_assert(NoExceptDestructible<int>);
static_assert(NoExceptDestructible<std::string>);
static_assert(String<std::string>);
static_assert(!String<int>);
static_assert(Character<char>);
static_assert(Character<wchar_t>);
static_assert(RandomAccessIterator<std::vector<int>::iterator>);
static_assert(!RandomAccessIterator<std::list<int>::iterator>);
static_assert(RandomAccessIterator<int*>);
```

### 标准概念

标准库同样提供了丰富的概念。例如，我们之前定义的大多数概念在标准库中都有对应的版本。`NoExceptDestructible<>` 等价于 `<concepts>` 模块中的 `std::destructible<>`（包含 `noexcept` 要求），`RandomAccessIterator<>` 与 `<iterator>` 模块中的 `std::random_access_iterator<>` 几乎相同，而 `RandomAccessContainer<>` 则被泛化为 `<ranges>` 模块中的 `std::ranges::random_access_range<>`（并非所有范围都是容器）。

本质上，这些标准概念的构建方式与我们类似。例如，`std::random_access_iterator<>` 是基于 `std::bidirectional_iterator<>` 和 `std::totally_ordered<>` 定义的，后者结合了类型 `<`、`>`、`<=`、`>=`、`!=` 和 `==` 运算符的所有典型要求。然而，总体而言，标准库的概念将比我们目前设计的概念更完善、更精细。它们在标准化过程中经过了严格的审查，并在多次迭代中不断完善，同时借鉴了早期原型在实际使用中的经验。因此，我们的建议是：

> **提示**
> 只要可能，应优先使用标准库或其他成熟库中定义的现有概念，这不仅是为了保持一致性和互操作性，还因为编写有用的概念实际上非常困难，可能需要多次迭代才能完全正确。

标准库提供了超过 100 个概念，远非本书所能详尽覆盖。因此，我们仅在本节末尾简要概述最重要的概念类别，以及你可以在哪些模块中找到它们。在本章剩余部分及其练习中，我们也会尽量从最常用的类别中各举一个例子。如需所有概念的完整列表及详细规范，请查阅标准库参考文档。

`<concepts>` 模块提供了核心语言概念（`same_as<>`、`derived_from<>`、`convertible_to<>`……）、算术概念（`integral<>`、`floating_point<>`……）、常见对象操作概念（`copyable<>`、`assignable_from<>`、`default_initializable<>`……）、比较概念（`totally_ordered<>`、`equality_comparable<>`……）以及类函数实体概念（`invocable<>`、`predicate<>`、`equivalence_relation<>`……）。如果你并非专门处理迭代器或范围，`<concepts>` 是寻找合适概念的最佳起点。

`<iterator>` 模块提供了广泛的迭代器概念（`input_or_output_iterator<>`、`forward_iterator<>`、`random_access_iterator<>`……）、`<concepts>` 中某些概念的间接变体（`indirectly_copyable<>`、`indirect_binary_predicate<>`……），以及基于迭代器的算法的其他常见要求（`swappable<>`、`sortable<>`……）。一般来说，`indirect_*concept*<Iter>` 等价于 `*concept*<iter_value_t<Iter>>`，其中 `iter_value_t<Iter>` 得到的是 `Iter` 类型迭代器所指向值的类型。`<iterator>` 模块提供的其他在定义迭代器要求时有用的类型特征包括 `projected<>` 和 `iter_difference_t<>`。

最后，`<ranges>` 模块毫不意外地提供了 `range<>` 和 `view<>` 概念，以及它们的各种细化版本。`range<>` 的许多细化版本与相关迭代器概念相对应：`input_range<>`、`bidirectional_range<>` 等等。

> **注意**
> 我们的 `String<>` 概念在标准库中没有直接对应的版本，这无疑是因为大多数字符串算法可以轻松泛化为接受任何范围，而不仅仅是字符范围。例如，经典的 Boyer-Moore 字符串搜索算法等算法，在标准库中被泛化后，原则上可以操作任何范围（参见 `std::search()` 和 `std::boyer_moore_searcher<>`）。

## Requires 子句

你可以通过在模板参数列表和模板主体之间添加一个 *requires 子句*来约束模板类型参数。模板的参数列表和可选的 `requires` 子句共同构成了*模板头*。因此，一个*受约束模板*的总体轮廓如下：

```
template 参数列表 requires 约束条件
模板主体;
```

模板 `requires` 子句中的*约束条件*部分与概念定义（或 `requires` 表达式中的嵌套要求）完全类似。换句话说，它是一个或多个 `bool` 类型常量表达式的合取或析取。

作为第一个基本示例，我们将约束第 10 章中的一个老朋友：`larger<>()` 模板。

```
template 参数列表 requires 约束条件
const T& larger(const T& a, const T& b) { return a > b ? a : b; }
```

你总是从分析模板的要求开始。从语法上讲，`larger<T>()` 只要求两件事：你可以使用 `>` 运算符比较两个 `T` 类型的值，并且比较结果可以隐式转换为 `bool`。第一种（通常不太好的）选择是直接在模板的 `requires` 子句中将这组最小要求编码为*临时约束*：

```
template <typename T>
requires requires (const T x)  { {x > x} -> std::convertible_to<bool>; }
const T& larger(const T& a, const T& b) { return a > b ? a : b; }
```

这里关键字 `requires` 连续出现了两次，因为我们在模板的 `requires` *子句*中使用了 `requires` *表达式*——这是一种 `bool` 类型的常量表达式，你也可以在概念定义之外使用。显然，`requires requires` 的语法非常别扭。不过，通常情况下你不会经常使用它。通常，你会通过 `concept` 定义为从第二个 `requires` 开始的部分命名，然后使用概念表达式代替未命名的 `requires` 表达式。

此外，我们示例中的临时约束纯粹是语法层面的，与任何语义概念几乎没有关联。因此，一旦明确了最小要求集，通常最好寻找描述这些要求的合适概念（通常还包含其他相关要求）。例如，用于约束具有比较运算符的类型的标准概念是 `std::totally_ordered<>`：

```
template <typename T>
requires std::totally_ordered<T>
const T& larger(const T& a, const T& b) { return a > b ? a : b; }
```

这个概念表达式添加了比严格所需更多的要求。`std::totally_ordered<T>` 要求 `T` 的*所有*比较和相等运算符（`<`、`>`、`<=`、`>=`、`==` 和 `!=`）都存在并按预期工作；而不仅仅是它的 `>` 运算符。但从语义（数学）上讲，全序正是 `larger<>()` 所需要的：例如，如果 `T` 类型的值只是部分有序，那么两个值之间可能不存在较大的那个。

> **注意**
> 说到偏序，你应该知道 `float`、`double` 和 `long double` 也满足 `std::totally_ordered<>`，尽管存在不可比较的非数值（参见第 4 章和第 13 章）。据我们所知，`totally_ordered<>` 隐式地添加了一个*前置条件*，即不要将非数值传递给实例化函数的相应参数。换句话说，如果 `T` 受 `totally_ordered<>` 约束，那么使用非数值 `T` 值的行为至少在原则上是未定义的。顺便说一句，这对我们的 `larger<>()` 模板来说是完全可接受的。当涉及非数值时，“较大”这个概念就失去了所有意义。

其他前置条件的例子包括：“不要使用会导致溢出的数字”、“不要使用 `nullptr`”、“`first <= last`”、“不要使用带环的图”等等。概念（concepts）约束类型，而前置条件则约束值。尽管前置条件大多与类型和概念正交（并非所有操作相同类型的操作都具有相同的前置条件），但 `totally_ordered<>` 表明，概念的语义含义也可能为模板实例化带来前置条件。

通常，施加比严格所需更多的要求——就像我们为 `larger<T>()` 要求 `std::totally_ordered<T>` 那样——会促进创建具有可预测、连贯操作集的类型，这也是我们在运算符重载章节中所倡导的。要求比当前所需更多，还能确保你可以在不担心使用模板头部过于狭窄的要求未涵盖的操作的情况下，继续演进模板的实现。一般来说，你希望避免事后向模板头部添加要求，因为这样做可能会破坏现有代码。

> **提示**
> 始终指定有意义的语义要求。约束类型参数的首选工具是概念。设计得当的概念与清晰的语义概念相关联，并对完整、连贯的操作集施加要求。

有时要求涉及多个模板参数。例如，以下是第 10 章中另一个 `larger<>()` 模板的约束版本：

```
template <typename T1, typename T2>
requires std::totally_ordered_with<T1, T2> && std::common_with<T1, T2>
decltype(auto) larger(const T1& a, const T2& b) { return a > b ? a : b; }
```

对于类型 `T1` 和 `T2` 要建模 `std::totally_ordered_with<>`，运算符 `<`、`>`、`<=`、`>=`、`==` 和 `!=` 都必须存在，并且对于任一类型的操作数（可能混合使用）行为符合预期。注意，这一要求意味着 `T1` 和 `T2` 也必须建模 `std::totally_ordered<>`。

对于类型 `T1` 和 `T2` 要建模 `std::common_with<T1, T2>`，`T1` 和 `T2` 还必须有一个*公共类型*，即两种类型都能隐式转换到的类型。例如，`int` 和 `double` 的公共类型是 `double`。两个类类型的公共类型是它们最具体的公共基类，以此类推。显然，如果 `T1` 和 `T2` 没有公共类型，就无法为 `larger()` 模板确定合适的返回类型。（注意，在我们当前的实现中，我们依赖条件运算符 `?:` 的语义来为我们确定返回类型。）

> **提示**
> 约束所有模板参数，尤其是从模块导出的模板。未约束的参数应属例外情况。

### 简写符号

到目前为止，你使用 `typename` 关键字（或者在你兴致高昂时使用 `class` 关键字）引入每个模板类型参数。但自从引入概念以来，你也可以使用*类型约束*来引入类型参数。示例如下：

```
template <std::totally_ordered T>
const T& larger(const T& a, const T& b) { return a > b ? a : b; }
```

你已经在复合要求的 `->` 箭头之后见过类型约束，因此，形式为 *概念*`<`*参数...*`> T` 的模板参数等价于一个常规类型参数 `typename T`，并在模板的 `requires` 子句中添加了约束 *概念*`<T,` *参数...*`>`。对于一元概念如 `std::totally_ordered<>`，空尖括号 `<>` 通常从类型约束中省略。

> **提示**
> 对具有单一约束的类型参数使用简写符号。这使模板头部更紧凑、更易读。如果要求由多个约束组合而成，则视情况而定：有时你可以将其中一个约束以清晰且有意义的方式提升为类型约束（参见后面的 `Ex21_04` 示例）；其他时候，将所有约束一起放在 `requires` 子句中会更清晰。

简写符号也适用于具有多个参数的概念。适用性良好的概念包括 `std::convertible_to<>` 和 `std::derived_from<>`，如下面的假设示例所示：

```
template <std::derived_from<Base> T>
void foo(const T& x);
template <std::convertible_to<int> T>
void bar(const T& x);
```

> **注意**
> `std::derived_from<>` 约束相当于 Java 中的有界类型参数（语法为 `T extends SomeBaseClass`）和 C# 中的泛型类型约束（形式为 `where T : SomeBaseClass`）。

如果类型约束跨越多个模板参数，你也可以通过引用左侧已定义的类型参数来使用简写符号。不过，这样做是否比简单地将要求添加到 `requires` 子句中更优雅，仍有争议。例如，在下一个示例中，我们认为简写符号并没有带来改进。

```
template <std::totally_ordered T1, typename T2>
requires std::common_with<T1, T2>
decltype(auto) larger(const T1& a, const T2& b) { return a > b ? a : b; }
```

## 约束函数模板

作为约束函数模板的进一步练习，我们回顾一下第 20 章中用作示例的基于迭代器的 `findOptimum<>()` 模板。其定义如下：

```cpp
template <typename Iterator, typename Comparison>
Iterator findOptimum(Iterator begin, Iterator end, Comparison compare)
{
    if (begin == end) return end;
    Iterator optimum{ begin };
    for (Iterator iter{ ++begin }; iter != end; ++iter)
    {
        if (compare(*iter, *optimum)) optimum = iter;
    }
    return optimum;
}
```

一如既往，第一步是确定该模板两个参数的最低要求。我们邀请您花点时间思考一下……

即使对于这样一个简单的模板，也已经存在相当多的要求。显然，`Iterator` 类型的值应该是某种迭代器。更具体地说，它们应该支持前缀递增（`++`）、相等比较（`==` 和 `!=`）、解引用（使用一元 `*` 运算符），以及复制构造和赋值（用于初始化和更新 `optimum`）。其次，`Comparison` 类型的值应该是接受两个值的一等函数。不过，它们的函数参数类型不是 `Iterator`，而是这些迭代器所引用的元素类型（即 `*iter` 和 `*optimum` 的类型）。

一旦明确了要求，就应该将它们映射到现有的概念上。由于我们处理的是迭代器，`<iterator>` 模块显然是入手之处。你能为我们的模板找到合适的概念吗？（为此你需要一份标准库参考。）

因为 `findOptimum<Iterator>()` 会读取 `*iter` 和 `*optimum`，所以 `Iterator` 至少必须符合 `std::input_iterator<>` 模型。但仅此还不够，原因有几个。首先，`input_iterator<>` 不要求迭代器支持 `==` 或 `!=` 比较，也不要求它们可复制。其次，输入迭代器允许是*单遍迭代器*。使用单遍迭代器，你只能遍历（隐含的）元素序列一次，并且只有在尚未推进迭代器时才能访问当前元素。在我们的例子中，如果 `Iterator` 迭代器是（可复制的）单遍迭代器，那么就无法保证在递增 `iter` 后仍能解引用 `optimum`。范围及其元素可能就此消失。在 `input_iterator<>` 之后，受约束迭代器的细化级别是 `forward_iterator<>`。这个概念增加了可比较相等性、可复制性以及*多遍*保证，因此非常适合约束我们的 `Iterator` 参数。（所有双向迭代器、随机访问迭代器和连续迭代器也都是前向迭代器。）

约束 `Comparison` 最合适的概念稍微难找一些：`std::indirect_strict_weak_order<>`。因此，我们模板的完整声明如下：

```cpp
template <std::forward_iterator Iterator, std::indirect_strict_weak_order Comparison>
Iterator findOptimum(Iterator begin, Iterator end, Comparison compare);
```

在 `indirect_strict_weak_order` 中，`strict` 指的是 `Comparison` 关系对于相等的元素应求值为 `false`（例如，`<` 和 `>` 是*严格*关系，`<=` 和 `>=` 则不是），`weak` 将该关系置于偏序和全序之间，而 `indirect` 如前所述，表示 `Comparison` 函数比较的不是 `Iterator` 值，而是这些迭代器所引用的值。你也可以等效地使用“直接”的 `strict_weak_order<>` 概念来编写此约束，但那样你需要先使用 `<iterator>` 模块中的 `iter_value_t<>` 或 `iter_reference_t<>` 自行转换 `Iterator` 类型。以下是实现方法：

```cpp
template <std::forward_iterator Iterator,
          std::strict_weak_order<std::iter_reference_t<Iterator>> Comparison>
Iterator findOptimum(Iterator begin, Iterator end, Comparison compare);
```

注意

对于函数模板，你还可以添加一个*尾随* `requires` *子句*，即出现在函数参数列表之后的 `requires` 子句。你甚至可以将尾随 `requires` 子句与常规 `requires` 子句和/或使用简写符号指定的约束结合起来。以下是 `findOptimum<>` 函数模板的等效声明。

```cpp
// 所有约束移至尾随 requires 子句
template <typename Iter, typename Comp>
Iter findOptimum(Iter begin, Iter end, Comp compare)
requires std::forward_iterator<Iter> && std::indirect_strict_weak_order<Comp>;
// 常规和尾随 requires 子句的组合
template <typename Iter, typename Comp> requires std::forward_iterator<Iter>
Iter findOptimum(Iter begin, Iter end, Comp compare)
requires std::indirect_strict_weak_order<Comp>;
// 尾随返回类型约束简写模板的参数类型
template <typename Iter, typename Comp>
Iter findOptimum(Iter begin, Iter end, auto compare)
requires std::indirect_strict_weak_order<Comp>;
```

## 约束类模板

约束类模板与约束函数模板完全类似。由于大多数类模板，即使是最基本的类模板，也不能为任意类型实例化，因此约束大多数类模板参数也是一种良好实践。

在第 17 章中，我们开发了一个简单的 `Array<>` 模板。你可能还记得，在开发过程中，我们已经提到了其类型参数的大部分要求。现在只需将这些要求转化为约束，最好转化为概念表达式。以下是这样一个受约束的 `Array<>` 模板的概要：

```cpp
template <typename T> requires std::default_initializable<T> && std::destructible<T>
class Array
{
public:
    explicit Array(std::size_t size = 0);
    ~Array();
    // ...
};
```

要使用 `new[]` 运算符创建类型 `T` 的动态数组，该类型需要可默认初始化。这排除了没有可访问默认构造函数的类型，以及引用类型和 `void` 等类型。为了之后能够 `delete[]` 该数组，类型的析构函数必须是公开且非删除的。（如前所述，`std::destructible<>` 还要求此析构函数为 `noexcept`，但这完全是我们所期望的。）

以下是 `Array<>` 中依赖这些约束的两个成员模板：

```cpp
template <typename T> requires std::default_initializable<T> && std::destructible<T>
Array<T>::Array(std::size_t size) : m_elements {new T[size] {}}, m_size {size}
{}
template <typename T> requires std::default_initializable<T> && std::destructible<T>
Array<T>::~Array() { delete[] m_elements; }
```

这里需要注意的主要一点是，在成员模板的定义中，必须重复受约束类模板的 `requires` 子句（尽管至少有一个主流编译器允许省略，但 C++ 标准要求重复整个模板头）。

### 受约束的类成员

有时，某些成员比其他成员有更多的要求。我们的 `Array<>` 模板也是如此。例如，`Array<T>` 的拷贝成员要求类型 `T` 具有公开且未被删除的拷贝赋值运算符。在类模板中，这转化为针对特定成员的额外 `requires` 子句。因此，一个完全受约束的 `Array<>` 模板可能如下所示：

```cpp
template <typename T> requires std::default_initializable<T> && std::destructible<T>
class Array
{
public:
    explicit Array(std::size_t size = 0);
    ~Array();
    Array(const Array& array) requires std::copyable<T>;
    Array& operator=(const Array& rhs) requires std::copyable<T>;
    Array(Array&& array) noexcept requires std::movable<T>;
    Array& operator=(Array&& rhs) noexcept requires std::movable<T>;
    void push_back(T value) requires std::movable<T>;
    // ...
};
```

要定义受约束的类成员的模板，你必须同时重复模板类头部的 `requires` 子句（如果有）和该成员额外的 `requires` 子句。不过，只有前者可以成为成员模板头部的一部分；后者应指定为尾随的 `requires` 子句。例如，对于 `Array<T>` 的拷贝构造函数模板，你必须按如下方式指定其两个 `requires` 子句：

```cpp
template <typename T> requires std::default_initializable<T> && std::destructible<T>
Array<T>::Array(const Array& array) requires std::copyable<T>
: Array{ array.m_size }
{
    std::ranges::copy_n(array.m_elements, m_size, m_elements);
}
```

另请注意，我们将第 17 章中的 `for` 循环替换为对 `copy_n()` 的调用。标准拷贝算法通常比简单的 `for` 循环拷贝数组快得多。

当然，约束这些成员并不会阻止你将 `Array<>` 对象用于不可拷贝和/或不可移动的类型。只要编译器不必实例化任何违反其约束的成员，这样做仍然是完全可能的（另请参见第 17 章）。我们在下面的示例中通过创建和移动一些 `Array<std::unique_ptr<int>>` 变量来演示这一点。然而，取消注释试图拷贝此类 `Array<>` 的行将导致约束违反。

```cpp
// Ex21_03.cpp – 违反未实例化类成员的约束
import array;
import std;
// 断言 Array> 是一个有效类型
static_assert(requires { typename Array<std::unique_ptr<int>>; });
int main()
{
    Array<std::unique_ptr<int>> tenSmartPointers(10);
    Array<std::unique_ptr<int>> target;
    // target = tenSmartPointers;   /* 约束未满足：不可拷贝 */
    target = std::move(tenSmartPointers);
    target.push_back(std::make_unique<int>(123));
}
```

注意

由于我们当前 `Array<>` 的实现（间接地）在拷贝和移动*构造函数*中使用了拷贝和移动*赋值*（并且对两个赋值运算符都使用了拷贝并交换技术），从技术上讲，分别要求 `assignable_from<T&, const T&>` 和 `assignable_from<T&, T&&>` 就足够了，而不是要求 `copyable<T>` 和 `movable<T>`。但这会阻止我们以后优化构造函数以使用某种形式的构造（首先默认初始化所有对象，然后立即覆盖它们，就像我们现在做的那样，效率并不高）。而且，要求语义上一致的操作集也绝无坏处。

## 基于约束的重载

有时，相同的功能、算法或数据结构可以根据其操作的值类型以不同的方式实现。如第 10 章所述，重载是处理这种情况的一种方法。但是，如果多个相关类型需要类似的处理（即超出指针或引用类型，因为那时你可以针对例如 `T*` 或 `T&` 类型进行特化），第 10 章中介绍的基本重载技术就不够了。随着 C++20 中 `requires` 子句的引入，你终于可以以一种通用、简单、可读的方式为不同类型组进行重载。你只需定义同一模板的多个版本，仅约束条件不同即可。然后，编译器会根据模板参数满足的约束条件，实例化最合适的模板。

**提示**

`constexpr if` 语句是函数模板重载的可行替代方案和/或强大补充；请参见第 10 章。

作为基于约束的函数模板重载的示例，我们将实现我们自己的 `std::distance<>()` 版本，这是一个用于确定两个任意迭代器之间距离的函数模板。

```
// Ex21_04.cpp – 基于约束的函数模板重载
import std;
// 前置条件：递增 first 最终会到达 last
template <typename Iter>
requires std::equality_comparable<Iter>
auto distanceBetween(Iter first, Iter last)
{
    std::print("通过线性遍历确定距离：");
    std::iter_difference_t<Iter> result {};
    while (first != last) { ++first; ++result; }
    return result;
}

template <typename Iter>
requires std::random_access_iterator<Iter>
auto distanceBetween(Iter first, Iter last)
{
    std::print("在常数时间内确定距离：");
    return last - first;
}

int main()
{
    std::list l{ 'a', 'b', 'c' };
    std::vector v{ 1, 2, 3, 4, 5 };
    float a[] = { 1.2f, 3.4f, 4.5f };
    std::println("{}", distanceBetween(cbegin(l), cend(l)));
    std::println("{}", distanceBetween(begin(v), end(v)));
    std::println("{}", distanceBetween(a, a + std::size(a)));
}
```

在 `Ex21_04.cpp` 中，我们为两种 `distanceBetween()` 函数定义了模板：一种适用于任何迭代器类型的低效版本，以及一种仅适用于随机访问迭代器的高效版本。这些模板头部的唯一区别在于对 `Iter` 参数的约束。

第一个模板使用了 `std::input_or_output_iterator<>`，这是最通用的迭代器概念。所有迭代器类型都符合 `std::input_or_output_iterator<>`。由于该概念不要求迭代器可以使用 `==` 或 `!=` 进行比较，因此你还需要单独添加该要求。这个模板还很好地展示了如何用 `requires` 子句中的一些额外约束来补充简写符号（参数列表中的 `input_or_output_iterator` 类型约束）。

第二个模板使用了 `std::random_access_iterator<>`。众所周知，随机访问迭代器是唯一支持减法运算符的迭代器。这允许你通过单个表达式立即计算出两个此类迭代器之间的距离。考虑到 `std::random_access_iterator<>` 的复杂度要求，该表达式还应在常数时间内求值——因此比第一个模板的 `while` 循环快得多。

这两个模板都是接受两个相同类型参数的函数模板，因此对于 `Ex21_04` 的 `main()` 函数中所有三个 `distanceBetween<>()` 的调用，编译器都会考虑这两个模板。

当只有一个模板的约束条件得到满足时，编译器会简单地实例化该模板。这一点很清楚。这就是 `Ex21_04` 中第一次调用 `distanceBetween<>()` 时发生的情况：由于 `std::list<>` 的迭代器不是随机访问迭代器，它们的类型仅满足第一个模板的约束条件。程序的输出证实了这一点：

```
Distance determined by linear traversal: 3
Distance determined in constant time: 5
Distance determined in constant time: 3
```

该输出也清楚地表明，对于另外两次调用，编译器实例化了第二个模板。（没错，原始指针同样是有效的随机访问迭代器！）问题在于：为什么？毕竟，所有随机访问迭代器都是输入迭代器，并且它们也都支持相等比较。因此，对于最后两次调用，两个模板的约束条件都得到了满足。这就引出了一个问题：编译器是如何在满足约束 `std::random_access_iterator<Iter>` 的模板和满足约束 `std::input_or_output_iterator<Iter> && std::equality_comparable<Iter>` 的模板之间做出选择的？

在所有满足约束的模板中，编译器会选择约束条件*最具体*的那个模板；或者更正式地说，会选择其约束条件*包含*（或*蕴含*）其他所有模板约束条件的那个模板。如果找不到这样的模板，编译将因歧义错误而失败。

为了确定一个约束表达式是否包含另一个，两个表达式首先会被*规范化*。这基本上意味着所有概念表达式都会被递归展开，最终得到两个由常量 `bool` 表达式的合取和析取组成的大型逻辑表达式。如果其中一个表达式能被证明在逻辑上蕴含另一个，那么它就包含另一个。

例如，`random_access_iterator<Iter>` 首先展开为 `bidirectional_iterator<Iter> && totally_ordered<Iter> && ...`，进而展开为 `forward_iterator<Iter> && ... && equality_comparable<Iter> && ...`，依此类推。这个过程会应用于 `Ex21_04` 中两个模板的约束条件，直到没有概念表达式剩余。完成后，编译器可以轻松确定第一个模板的约束合取是第二个模板约束合取的子集。换句话说，后者包含前者，因此更加具体。

**注意**

编译器的约束包含求解器仅*在语法上*比较原子表达式；它*从不*在*语义上*对它们进行推理。例如，`sizeof(T) > 4` 不会包含 `sizeof(T) >= 4`，尽管从语义上讲它更具体。

约束规范化也仅展开概念表达式；从不展开类型特征表达式。因此，类型特征表达式 `std::is_integral_v<T>` 或 `std::is_floating_point_v<T>` 不会包含 `std::is_fundamental_v<T>`。这就是为什么你应该始终使用诸如 `std::integral<T>` 这样的概念表达式，而不是看似等效的类型特征表达式（如 `std::is_integral_v<T>`）。

最后，编译器的约束包含求解器仅对逻辑合取（`&&`）和析取（`||`）进行推理，而不对逻辑否定（`!`）进行推理。它也从不展开形如 `!`*概念表达式* 的表达式。这意味着它不会推导出，例如，`!integral<T>` 包含 `!signed_integral<T>`。

**提示**

基于约束的模板重载或特化也适用于其他类型的模板，例如类模板和受约束的类成员模板。其原理始终相同。在多个具有不同满足约束集的模板中，编译器将实例化其约束在逻辑上包含所有其他约束的那个模板。

## 约束 Auto

类型约束也可用于约束占位符类型，例如 `auto`、`auto*` 和 `auto&`。基本上，在任何可以使用 `auto` 的地方，你也可以使用 *类型约束* `auto`：用于定义局部变量、引入函数返回类型推导、用于简写模板语法、用于泛型 lambda 表达式等。每当为受约束的占位符类型推导出的类型不满足其类型约束时，编译器就会报错。以下是一个示例：

```
template <typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;

Numeric auto pow4(const Numeric auto& x)
{
    const Numeric auto squared{ x * x };
    return squared * squared;
}
```

由于使用了简写模板语法，`pow4()` 是一个模板。受约束的占位符类型在模板外部也很有用。以下是一个小例子：

```
bool isProperlySized(const Box& box)
{
    const Numeric auto volume{ box.volume() };
    return volume > 1 && volume < 100;
}
```

使用受约束的占位符类型 `Numeric auto`，你实际上是在声明：就这个函数体而言，`volume` 的确切类型并不重要；唯一的要求是它符合 `Numeric<>` 模型。与无约束的 `auto` 一样，即使 `Box::volume()` 被改为返回 `double` 或 `int` 而不是 `float`，这个定义也能正常编译——即没有错误或意外的类型转换。然而，与无约束的占位符类型相比，类型约束使代码更具自文档性，并且如果约束被违反，通常会产生更有用的错误消息。毕竟，这些错误将指向变量的定义，而不是指向对该变量尝试不支持操作的位置。

当然，类型约束在此处也可以接受参数，如下例所示：

```
bool isProperlySized(const Box& box)
{
    const std::totally_ordered_with<...> auto volume{ box.volume() };
    return volume > 1 && volume < 100;
}
```

## 总结

在本章中，你学习了约束与要求、概念定义与概念表达式、`requires` 表达式与 `requires` 子句，以及如何将这些概念应用于受约束模板、基于约束的特化以及受约束占位符类型。你在本章中遇到的几乎所有语言特性都是 C++20 中新增的。你应该从本章记住以下内容：

*   作为规则，你应该使用类型约束和/或 `requires` 子句来约束所有模板参数。这样做能使你的代码更具自文档性，并且可以极大地改善当你意外使用无效参数调用受约束模板时得到的错误信息。

*   概念是一组命名的要求，通常通过概念表达式和 `requires` 表达式来定义。

*   一个定义良好的概念始终对应一个恰当的语义概念，它不仅规定了语法要求，还规定了语义和复杂度要求，并且始终针对一组完整、语义一致的操作。

*   基于约束的模板重载允许你轻松地为不同类型集合定义不同的模板。当多个模板的约束都满足时，编译器会实例化约束最具体的那一个。

*   你可以通过在 `auto` 关键字前添加类型约束来细化占位符类型，例如 `auto`、`auto*` 或 `const auto&`。其动机与受约束模板相同：自文档化和更好的错误信息。

## 练习

这些练习让你能够尝试应用本章所学的一些内容。如果遇到困难，请回顾本章内容寻求帮助。如果仍然无法解决，你可以从 Apress 网站 ([`https://www.apress.com/gp/services/source-code`](https://www.apress.com/gp/services/source-code)) 下载解决方案，但这应该是最后的手段。

**练习 21-1.** 复合要求本质上只是语法糖，允许你使用更方便的语法将多个要求合并为一个。请将 `Ex21_02` 中 `RandomAccessIterator<>` 概念定义的复合要求，改写为等价的简单要求和嵌套要求。

可选加分练习：`noexcept` 也是一个运算符，可以在 `noexcept(`*表达式*`)` 形式的常量表达式中使用。如果给定的表达式已知不会抛出异常，则这样的 `noexcept` 表达式求值为 `true`。有了这个知识，应该很容易重新表述 `Ex21_02` 中的 `NoExceptDestructible<>` 概念，使其不再使用复合要求。

**练习 21-2.** 与 `std` 命名空间中的算法不同，`std::ranges` 命名空间中的算法允许迭代器对中第二个迭代器的类型与第一个迭代器的类型不同。这个第二个迭代器在标准库中被称为*哨兵*。如前所述，这些相同的算法也支持一个可选的投影参数。相应地泛化 `findOptimum<>()`（本章前面已介绍）。不要忘记约束你的模板类型参数（请参阅下面的提示）。`<iterator>` 模块再次成为一个好的起点。

提示：`std::projected<>`（`<iterator>` 模块的一部分）是一个类型特征，本质上，`std::projected<Iter, ProjectionFunction>` 给出了将 `ProjectionFunction` 类型的函数应用于类型为 `Iter` 的解引用迭代器后得到的类型。使用 `std::projected<>` 也会约束 `ProjectionFunction`，这就是为什么乍一看 `std::ranges` 中的大多数算法似乎让相应的类型不受约束。

**练习 21-3.** 虽然不常见，但概念也可以用于约束非类型模板参数。创建一个 `medianOfSorted<>()` 模板，该模板计算任何固定大小的 `span<>`（参见第 9 章）的中位数，假设输入的 span 已排序。对于奇数大小的 span，中位数就是中间元素；对于偶数大小的 span，中位数是两个中间元素的平均值。同时，确保该模板不会为空 span 实例化。

**练习 21-4.** `std::advance<>()` 是来自 `<iterator>` 模块的一个函数模板，给定一个迭代器和一个偏移量，它会产生一个新的偏移后的迭代器。因此，表达式 `std::advance(iter, 5)` 求值为一个在迭代顺序上比 `iter` 前进 `5` 个位置的迭代器。并且，对于支持负偏移的迭代器，`std::advance(iter, -1)` 是一个指向比 `iter` 早一个位置的迭代器。作为一个非常古老的模板，`std::advance<>()` 是不受约束的。创建一个受约束的等价物，它不仅适用于所有类型的迭代器，而且在所有情况下都具有最优的时间复杂度。为了增加趣味性，你不允许使用 `std::advance<>()` 或 `std::ranges::advance<>()`。（不要查看它们的实现来获取灵感！）。

**练习 21-5.** 泛化你对练习 21-3 的解决方案，使得 `medianOfSorted()` 适用于任何预排序的范围（即，不仅仅是像练习 21-3 中那样的固定大小 span），并带有适当且足够完整的类型约束。这次不要使用 `std::span<>`。同时，对其进行泛化，使得 `medianOfSorted()` 也适用于无法计算平均值（即不支持除以二）的元素类型。对于非算术类型，你可以简单地选择两个明显候选者中的第一个作为中位数。

提示：查看现有的范围约束（`std::ranges::sized_range<>`，以及其他，例如对范围迭代器的要求）和范围操作 `std::ranges::size()`、`std::ranges::begin()` 和 `std::ranges::advance()`。（你可以使用你对练习 21-4 的解决方案来代替 `std::ranges::advance()`！）。

**练习 21-6.** 在第 18 章中，我们使用一些基本的模板元编程技术创建了 `move_assign_if_noexcept<>()`。通常情况下，概念允许你以一种更易理解的方式完成同样的事情。定义一个适当的概念，并使用它来创建一个不使用任何类型特征的 `move_assign_if_noexcept<>()` 版本。

# 索引

## A
缩写  
函数模板  
`abort()`  
`abs()`  
绝对值  
抽象类  
访问器函数  
访问说明符  
`private`  
`protected`  
`public`  
访问冲突  
`acos()`  
加法  
地址  
取地址  
特设约束  
`adjacent_find()`  
聚合  
`<algorithms>`  
算法  
别名  
函数指针  
类型  
命名空间  
类型  
别名模板  
对齐  
Alpha 通道  
AND (`&&`)  
位运算符  
逻辑运算符  
匿名函数  
`append()`  
参数  
函数  
函数模板  
算术表达式  
数组  
字符  
索引  
初始化  
多维  
大小  
变量  
变长  
`array<>`  
`<array>`  
ASCII  
`as_const()`  
`asin()`  
`assert()`  
`assign()`  
`string`  
`vector<>`  
`assignable_from<>`  
赋值  
赋值运算符  
拷贝  
移动  
关联数组  
结合性  
`at()`  
`array<>`  
序列容器  
`string`  
`vector<>`  
`atan()`  
`atan2()`  
`auto`  
缩写模板  
受约束  
泛型 lambda  
在基于范围的 `for` 中  
返回类型  
变量类型  
`auto*`  
自动变量  

## B
`back()`  
序列容器  
`string`  
`vector<>`  
`back_inserter()`  
`bad_alloc`  
`bad_cast`  
`bad_function_call`  
`bad_optional_access`  
`bad_typeid`  
基类  
基类  
基类指针  
基类说明符  
`basic_string`  
`basic_string_view<>`  
`begin()`  
`bidirectional_iterator<>`  
`bidirectional_range<>`  
双端序  
大端序  
二进制加法  
二进制字面量  
二进制记法  
`binary_search()`  
绑定  
位  
`bit_and<>`  
`bit_not<>`  
`bit_or<>`  
位运算符  
AND  
组合  
补码  
逻辑  
OR  
移位  
XOR  
`bit_xor<>`  
块  
`bool`  
`boolalpha`  
布尔值  
`boyer_moore_searcher<>`  
花括号初始化器  
`break`  
`for` 循环  
从 `switch` 中  
字节  

## C
回调函数  
调用栈  
大写字母  
按值捕获  
捕获子句  
捕获默认  
情况  
`<cassert>`  
强制转换  
`const_cast<>`  
C 风格  
`dynamic_cast<>`  
重载  
`static_cast<>`  
灾难性取消  
`catch`  
捕获全部  
`cbegin()`  
`<cctype>`  
`ceil()`  
`cend()`  
`char`  
`char8_t`  
`char16_t`  
`char32_t`  
字符数组  
字符分类  
字符转换  
字符字面量  
字符  
ASCII  
转义  
表示  
Unicode  
`cin`  
`class`  
模板参数  
类定义  
类图  
类模板  
约束  
类模板实参推导 (CTAD)  
`clear()`  
容器  
`set<>`  
`string`  
`vector<>`  
`<cmath>`  
代码重复  
编码风格  
组合  
逻辑运算符  
注释  
比较字符串  
比较类别  
比较运算符  
编译器  
复杂度要求  
组合  
复合赋值  
复合要求  
复合语句  
拼接  
字符  
数字  
字符串  
概念  
定义  
`<concepts>`  
条件运算符  
`conditional_t<>`  
`const`  
成员函数  
对象  
重载  
参数  
指针  
`const`-and-back-again  
常量表达式  
常量  
`const_cast<>`  
`const` 正确性  
`consteval`  
`consteval if`  
`constexpr`  
`constexpr if`  
`constinit`  
`const` 迭代器  
受约束模板  
约束类模板  
构造函数  
委托  
继承  
容器适配器  
容器  
`continue`  
转换  
`convertible_to<>`  
`copy()`  
`copyable<>`  
拷贝并交换  
拷贝赋值运算符  
拷贝构造函数  
`copy_if()`  
`cos()`  
`count()`  
耦合  
`cout`  
协变  
`__cplusplus`  
崩溃转储  
交叉转换  
`c_str()`  
`<cstring>`  
CTAD  

## D
悬垂指针  
`data()`  
`array<>`  
序列容器  
`string`  
数据隐藏  
数据成员  
`__DATE__`  
十进制数  
声明  
`decltype(auto)`  
深拷贝  
默认构造函数  
析构函数  
switch  
情况  
默认实参值  
默认构造函数  
`default_initializable<>`  
`#define`  
定义  
委托构造函数  
`delete`  
释放  
特殊成员函数  
`delete[]`  
依赖类型  
`deque<>`  
`<deque>`  
解引用运算符  
派生类  
`derived_from<>`  
`destructible<>`  
析构函数  
菱形问题  
数字分组  
数字  
`divides<>`  
除法  
`domain_error`  
不要重复自己 (DRY)  
`double`  
双端队列  
双精度  
双向链表  
`do-while`  
向下转换  
`drop()`  
`drop_view`  
动态数组  
动态绑定  
`dynamic_cast<>`  
动态内存  
动态解析  
动态类型  

## E
早期绑定  
`#elif`  
`#elifdef`  
`#elifndef`  
`else`  
`#else`  
`empty()`  
封装  
`end()`  
字节序  
`#endif`  
`endl`  
`enum`  
枚举  
`equality_comparable<>`  
相等运算符  
默认化  
`equal_to<>`  
等价  
`equivalence_relation<>`  
`erase()`  
迭代期间  
序列容器  
`set<>`  
`vector<>`  
`#error`  
转义序列  
`<exception>`  
异常  
异常安全  
执行策略  
`_Exit()`  
`exp()`  
`expected<>`  
`explicit`  
显式对象参数  
显式模板实例化  
指数  
导出块  
导出声明  
导出导入声明  
导出模块声明  
`extern`  
外部函数  
外部链接  
外部变量  

## F
直通  
特性测试宏  
字段  
`__FILE__`  
`fill()`  
`filter()`  
`filter_view`  
`final`  
`find()`  
算法  
`string`  
`find_end()`  
`find_first_of()`  
`find_if()`  
`find_if_not()`  
`find_last_of()`  
一等函数  
先进先出 (FIFO)  
`flat_map<>`  
`flat_multiset<>`  
`flat_set<>`  
`float`  
浮点  
无穷大  
字面量  
循环控制变量  
NaN  
数字  
类型  
`floating_point<>`  
`floor()`  
`for` 循环  
基于范围的  
`for_each()`  
`format()`  
格式说明符  
格式化  
格式化范围  
前向声明  
`forward_iterator<>`  
`forward_list<>`  
分数  
碎片化  
自由存储  
友元  
类  
函数  
`front()`  
`queue<>`  
序列容器  
`string`  
`vector<>`  
`front_inserter()`  
`__func__`  
`function<>`  
`<functional>`  
函数声明  
函数定义  
函数对象  
函数覆盖  
函数指针  
函数原型  
函数  
函数签名  
函数模板  
函数模板特化  

## G
`get()`  
`unique_ptr<>`  
`getline()`  
获取器  
全局模块  
全局模块片段  
全局命名空间  
全局变量  
`greater<>`  
`greater_equal`  

## H
拥有关系  
哈希映射  
哈希表  
`__has_cpp_attribute()`  
`__has_include()`  
`has_value()`  
头文件  
头文件  
`<algorithm>`  
`<array>`  
`<cassert>`  
`<cctype>`  
`<cmath>`  
`<concepts>`  
`<cstring>`  
`<deque>`  
`<exception>`  
`<expected>`  
`<flat_map>`  
`<flat_set>`  
`<forward_list>`  
`<functional>`  
`<iomanip>`  
`<ios>`  
`<iostream>`  
`<iterator>`  
`<limits>`  
`<list>`  
`<map>`  
`<memory>`  
`<optional>`  
`<queue>`  
`<set>`  
`<span>`  
`<stack>`  
`<stack_trace>`  
`<stdexcept>`  
`<string>`  
`<string_view>`  
`<type_traits>`  
`<vector>`  
`<version>`  
头文件单元  
堆  
`hex`  
十六进制字面量  
十六进制数  
隐藏  
隐藏成员  
高阶函数  

## I, J, K
`if`  
`else`  
初始化  
语句  
语句  
`#if`  
`if consteval`  
`if constexpr`  
`#ifdef`  
`#ifndef`  
立即函数，*参见* `consteval`  
隐式转换  
隐式导入  
可导入头文件  
导入声明  
`#include`  
`#include` 防护  
不定循环  
`indirect_concept<>`  
`indirect_binary_predicate<>`  
间接运算符  
`indirectly_copyable<>`  
`indirect_strict_weak_order<>`  
`infinity()`  
信息隐藏  
继承  
继承构造函数  
初始化语句  
`for`  
`if`  
`switch`  
`initializer_list<>`  
`inline`  
函数  
变量  
内联类成员  
内联函数  
内联变量  
`input_iterator<>`  
`input_or_output_iterator<>`  
输入/输出  
输入参数  
`input_range<>`  
`insert()`  
序列容器  
`set<>`  
`string`  
`inserter()`  
实例  
类  
函数  
模板  
参数列表  
`int`  
整数除法  
整数字面量  
整数变量  
`integral<>`  
集成开发环境 (IDE)  
接口  
模块  
内部链接  
内部分区  
`invalid_argument`  
失效迭代器  
`invocable<>`  
`<iomanip>`  
`<ios>`  
`<iostream>`  
`iota()`  
算法  
范围工厂  
`iota_view`  
`isalnum()`  
`isalpha()`  
是关系  
`isblank()`  
`iscntrl()`  
`is_constant_evaluated()`  
`isdigit()`  
`is_eq()`  
`isgraph()`  
`is_gt()`  
`is_gteq()`  
`islower()`  
`is_lt()`  
`is_lteq()`  
`is_neq()`  
`is_nothrow_move_assignable_v<>`  
`isprint()`  
`ispunct()`  
`isspace()`  
`isupper()`  
`isxdigit()`  
`<iterator>`  
迭代器  
容器  
单遍  
模式  
迭代器模式  
`iter_difference_t<>`  
`iter_reference_t<>`  
`iter_value_t<>`  

## L
lambda  
捕获子句  
lambda 表达式  
lambda 引入器  
`larger<T>()`  
后进先出 (LIFO)  
迟绑定  
`length()`  
`length_error`  
`less<>`  
`less_equal<>`  
字典序比较  
生命周期  
`__LINE__`  
`#line`  
链接  
链表  
链接器  
`list<>`  
字面量  
二进制  
布尔  
字符  
数字分组  
十六进制  
整数  
八进制  
原始字符串  
字符串  
小端序  
区域设置  
局部变量  
`log()`  
`logical_and<>`  
`logical_not<>`  
逻辑运算符  
AND  
组合  
否定  
OR  
短路求值  
XOR  
`logical_or<>`  
`logic_error`  
`long`  
`long double`  
`long long`  
循环  
中断  
`do-while`  
`for`  
不定  
概述  
基于范围的 for  
跳过迭代  
`while`  
小写  
`lowest()`  
`<limits>`  
左值  

## M
宏  
定义  
标准  
取消定义  
魔数  
量级  
`main()`  
`make_shared<>()`  
`make_unique<>()`  
`T`  
`T[]`  
修饰名  
尾数  
`<map>`  
`map<>`  
数学函数  
`max()`  
算法  
`numeric_limits<>`  
`max<>()`  
`max_element()`  
成员函数  
成员初始化列表  
成员变量  
`<memory>`  
内存泄漏  
元编程  
方法链  
方法  
`min()`  
算法  
`numeric_limits<>`  
`min_element()`  
`minmax_element()`  
`minus`  
混入  
现代 C++  
模块声明  
模块实现文件  
模块接口文件  
模块链接  
模块名称  
模块分区  
实现分区  
接口分区  
模块作用域  
模块  
模块，全局  
模块 *vs*. 头文件  
模数  
`modulus`  
`move()`  
移动并交换  
移动赋值运算符  
移动构造函数  
`move_if_noexcept()`  
仅移动类型  
移动语义  
多维数组  
多重继承  
乘法  
`multiplies<>`  
`multiset<>`  
`mutable`  
lambda 表达式  
成员函数  
相互递归  

## N
名称冲突  
名称隐藏，*参见* 隐藏  
无名命名空间，*参见* 未命名命名空间  
名称  
命名空间别名  
命名空间  
窄字符  
窄化转换  
`NDEBUG`  
`negate<>`  
否定  
逻辑  
嵌套类  
嵌套类模板  
嵌套命名空间  
嵌套要求  
`new[]`  
换行符  
`noexcept`  
非成员运算符函数  
非类型模板参数  
类模板  
函数模板  
非数 (NaN)  
`not_equal_to<>`  
`npos`  
空字符  
`nullopt`  
`nullptr`  
数字  
二进制  
字节序  
浮点  
十六进制  
负数  
八进制  
另请参见另请参见  
数值稳定性  
`numeric_limits<>`  

## O
对象  
目标文件  
面向对象编程  
对象切片，*参见* 切片  
观察者  
八进制字面量  
八进制数  
单一定义规则 (ODR)  
单遍迭代器  
运算符结合性  
运算符重载  
运算符优先级  
运算符  
位（*参见* 位运算符）  
逻辑（*参见* 逻辑运算符）  
`<optional>`  
`optional<>`  
OR  
位运算符  
逻辑运算符  
`out_of_range`  
输出迭代器  
输出参数  
溢出  
重载  
`[]`  
`++ 和 --`  
`<<`  
`&&` 和 `||`  
算术运算符  
强制转换运算符  
比较运算符  
拷贝赋值  
一元运算符  
`override`  
覆盖  

## P
`pair<>`  
`par`  
并行算法  
参数列表  
类模板  
函数  
lambda 表达式  
`partial_ordering`  
分区  
按引用传递  
按右值引用传递  
按值传递  
传递数组  
多维  
指针  
指针算术  
函数指针  
多态  
`pop()`  
`pop_back()`  
序列容器  
`vector<>`  
`pop_front()`  
后缀递增/递减  
`pow()`  
`#pragma`  
`#pragma once`  
优先级  
精度  
前置条件  
`predicate<>`  
前缀递增/递减  
预处理指令  
预处理器  
预处理器运算符  
主模块接口文件  
`print()`  
`println()`  
`priority_queue<>`  
`private`  
访问说明符  
基类说明符  
过程式编程  
编程风格  
`projected<>`  
`protected`  
访问说明符  
基类说明符  
`public`  
访问说明符  
基类说明符  
纯虚函数  
作用域  
`push()`  
`push_back()`  
序列容器  
`string`  
`vector<>`  
`push_front()`  

## Q
`queue<>`  
快速排序  
`quiet_NaN()`  

## R
RAII  
随机访问容器  
随机访问迭代器  
`random_access_iterator<>`  
`random_access_range<>`  
`range<>`  
范围适配器  
基于范围的 for 循环  
范围工厂  
范围  
`ranges::range<>`  
`ranges::to()`  
原始字符串字面量  
可达性  
可读性  
递归  
递归算法  
引用  
左值  
右值  
`release()`  
`rel_ops`  
整数除法后的余数  
`remove()`  
`remove_copy()`  
`remove_cv_t<>`  
移除-擦除  
`remove_if()`  
重复继承  
`replace()`  
`replace_copy()`  
`replace_copy_if()`  
`requires 子句`  
`requires 表达式`  
`reserve()`  
`reset()`  
`optional<>`  
`shared_ptr<>`  
`unique_ptr<>`  
资源获取即初始化，*参见* RAII  
重新抛出异常  
`return`  
按值返回  
返回类型推导  
返回值优化  
`reverse()`  
`reverse_view`  
`rfind()`  
`round()`  
五法则  
零法则  
`runtime_error`  
右值引用  

## S
`same_as<>`  
作用域  
`search()`  
段错误  
语义要求  
序列容器  
`set<>`  
设置器  
浅拷贝  
`shared_ptr<>`  
`short`  
短路求值  
`signaling_NaN()`  
签名  
`signbit()`  
`signed`  
有符号整数  
简单要求  
`sin()`  
单精度  
单向链表  
`size()`  
`array<>`  
数组  
容器  
`set<>`  
`string`  
`vector<>`  
`sizeof`  
`size_t`  
切片  
智能指针  
`sort()`  
`sortable<>`  
排序  
源文件  
`source_location`  
三路比较运算符，*参见* `<=>`  
`<span>`  
`span<>`  
特化  
类  
类模板  
函数模板  
部分  
特殊成员函数  
`sqrt()`  
平方根  
栈  
`stack<>`  
`<stack>`  
`stack_trace`  
标准库  
状态  
语句  
`static`  
内部链接  
成员函数  
成员变量  
运算符重载  
变量  
`static_assert()`  
静态绑定  
`static_cast<>`  
静态常量  
静态成员变量  
静态解析  
静态类型  
静态变量  
`std`  
`std.compat`  
`<stdexcept>`  
`stod()`  
`stof()`  
`stoi()`  
`stol()`  
`stold()`  
`stoll()`  
`stoul()`  
`stoull()`  
流  
流操纵器  
`strict_weak_order<>`  
`<string>`  
`string`  
C 风格  
`std::string`  
字符串长度  
字符串字面量  
`string_view`  
`strong_ordering`  
`struct`  
结构  
结构化绑定  
子类，*参见* 派生类  
子模块  
子字符串  
访问  
擦除  
查找  
插入  
替换  
包含  
减法  
超类，*参见* 基类  
`swap()`  
`swappable<>`  
`switch`  
语法要求  

## T
`take()`  
`take_view`  
`tan()`  
模板  
类  
函数  
成员函数  
模板实参推导  
类模板  
函数模板  
模板元编程  
模板参数  
非类型  
类型  
`terminate()`  
三元运算符  
`this`  
`thread_local`  
三路比较  
三路比较运算符，*参见* `<=>`  
`throw`  
异常  
重新抛出  
`throw()`  
`__TIME__`  
`tolower()`  
`top()`  
`to_string()`  
`totally_ordered<>`  
`to_underlying()`  
`toupper()`  
尾随 requires 子句  
`transform()`  
`transform_view`  
翻译单元  
树  
三角函数  
`try`  
2 的补码表示  
类型别名  
类型推导  
`auto`  
返回类型  
模板实参  
`typedef`  
`typeid()`  
`type_info`  
`typename`  
依赖类型  
模板参数  
类型要求  
类型特征  

## U
`u8string`  
`u8string_view`  
`u16string`  
`u16string_view`  
`u32string`  
`u32string_view`  
无约束模板  
`#undef`  
下溢  
`underflow_error`  
未处理异常  
Unicode  
Unicode 字符串  
统一建模语言 (UML)  
统一初始化  
`unique_ptr<>`  
通用字符集 (UCS)  
未命名函数  
未命名命名空间  
`unordered_map<>`  
`unordered_multiset<>`  
`unordered_set<>`  
无符号整数  
大写  
`using`  
更改访问说明符  
指令  
函数指针  
类型别名  
继承构造函数  
类型别名  
`using enum`  
`using namespace`  
UTF  

## V
`value()`  
`value_or()`  
`value_type`  
变量  
变长数组  
`vector<>`  
`<version>`  
视图  
`virtual`  
析构函数  
函数  
继承  
虚函数表  
可见性  
词汇类型  
`void`  
vtable  

## W
`#warning`  
`wchar_t`  
`wcout`  
`weak_ordering`  
`weak_ptr<>`  
`what()`  
`while`  
空白  
宽字符  
宽字符串  
`wstring`  

## X, Y
XOR  

## Z
零初始化  

**脚注**
1.  这是一个C++术语表索引的排版示例。
2.  索引通常按字母顺序排列。
3.  代码符号和名称已用反引号标注。
4.  常用的头文件也包含在内。
5.  特定概念和库组件被列出。
6.  术语解释力求简洁。
7.  排版遵循标准Markdown格式。
8.  内容已按字母分组并添加标题。