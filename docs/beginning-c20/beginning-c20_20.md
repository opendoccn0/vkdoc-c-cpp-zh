# 21. 受约束的模板与概念

模板定义了 C++ 实体（如函数（第 10 章）或类类型（第 17 章））的参数化族。在实践中，模板主要针对看似任意的类型进行参数化。然而，大多数模板不能为任意类型实例化；至少不能不出错。例如，二元 `std::``max<>()` 函数模板只能为支持 `<` 运算符的类型实例化。而 `std::``vector<>` 和 `std::``optional<>` 类模板可能无法为引用类型、`void` 或数组类型实例化。无论你是否意识到，你自己的大多数模板也有类似的限制。

所有这些模板的一个共同点是，对其模板类型参数的限制都是*隐式*的，并且源于依赖类型的值如何使用，通常深埋在模板代码内部。没有任何东西*显式地*阻止你为没有 `<` 运算符的值调用 `max<>()`，或者试图创建诸如 `vector<int[]` `>` 或 `optional<int&>` 类型的对象。只是这样做会导致大量通常难以理解的模板实例化错误。而且，在模板头部没有任何指示的情况下，你怎么知道哪些参数可以使用，哪些不能使用？除了剖析模板代码之外，你最好的办法是查找代码注释或在线 API 文档——众所周知，这些往往都是缺乏的。

在本章中，你将学习

*   什么是概念，以及设计良好的概念具有哪些品质

*   如何定义你自己的概念

*   如何使用标准库提供的概念

*   如何使用约束显式地对模板类型参数进行限制编码，以及为什么这样做能使你的模板更易于使用

*   什么是基于约束的模板特化，以及它如何允许你为特定类型的族特化你的算法或数据结构

*   概念可以在模板上下文之外使用，以约束占位符类型，例如 `auto`、`auto*`、`const auto&`

你在本章中学习到的所有语言和库特性都是 C++20 中的新特性。



## 无约束模板

到目前为止你定义的所有模板，以及 C++20 之前标准库中的所有模板，都是所谓的*无约束模板*。尽管这类模板几乎总是对其模板参数带有*隐式*要求，但在其定义中没有任何内容*显式*说明这些要求是什么。这使得人们很难发现这些模板可以或应该如何被使用。雪上加霜的是，每当你意外地使用了一个带有不合适类型参数的模板时，你的编译器通常会向你倾倒一大堆令人困惑的错误信息。作为一个（极端的）例子，我们邀请你尝试编译下面这个看起来无害的程序。

```
// Ex21_01.cpp – 类模板实例化错误
import ;
import ;
import ;
import ;
class MyClass { /* 只是一个虚拟类 */ };
int main()
{
std::vector v;
MyClass one, other;
auto biggest = std::max(one, other);
std::set objects;
objects.insert(MyClass{});
std::list numbers{ 4, 1, 3, 2 };
std::sort(begin(numbers), end(numbers));
}
```

我们将这个程序喂给一个编译器，它产生了近 2000 (!) 行错误信息，而表现第二好的编译器也勉强将其控制在 500 行以下。在这片错误的丛林中，深处隐藏着一些充其量只能间接提示你做错了什么的线索。如果你是个模板新手，祝你好运能从中理出头绪！

但当然，你对这些特定的模板并不陌生。那么，在继续阅读之前：你知道我们在所有四个案例中做错了什么吗？

正如我们在本章引言中提到的，`vector<>` 不能为引用类型实例化（就像你不能使用 `new int&[...]` 创建引用的动态数组一样），而 `std::``max()` 的二元重载只适用于支持 `operator <` 的对象。并且，在刚读完第 20 章之后，你当然也知道不要将不支持 `<` 的对象插入到*有序*集合中。

只有 `Ex21_01` 的最后一个案例可能不那么明显。尝试对一个整数列表进行排序会有什么问题呢？为了找出答案，让我们看看我们库代码中 `std::``sort()` 的声明：

```
template
void sort(RandomAccessIterator first, RandomAccessIterator last);
```

我们很幸运：编写这个特定标准库实现的人知道不应该使用 `T` 作为这个模板类型参数的名称。所以从这个名称我们可以推断出 `std::sort()` 期望的是随机访问迭代器（参见第 20 章）。然而，从第 20 章中你知道 `std::list<>` 只提供双向迭代器。直接跳转到链表中的某个特定点是不可能的（你总是需要线性遍历节点链），这就是为什么链表迭代器不支持 `+`、`–`、`+=`、`-=` 或 `[]` 运算符——而 `std::``sort()` 的实现必然会用到其中一些。

提示

你应该改用列表容器的 `sort()` 成员函数来对其元素进行排序。

## 约束模板

编译像 `Ex21_01.cpp` 这样的代码时，我们会得到那么多错误的原因在于，编译器首先会完全实例化所有相关的模板，以及这些模板所使用的所有模板，依此类推。这通常会导致产生大量代码，其中充斥着无效的声明和/或语句。在编译这些代码时，编译器当然会遇到许多不同的问题。此外，由此产生的错误信息大多只指向模糊的、间接的症状，这些症状源于模板内部深处某个黑暗的角落。从这些信息回溯到它们的根本原因（无效的模板参数）有时可能颇具挑战性。

不妨将此与调用一个常规函数（例如这个 `getLength()` 函数）进行比较：

```
size_t getLength(const std::string& s) { return s.length(); }
```

例如，当你调用 `getLength(1.23f)` 时，编译器不会通过声明 `1.23f` 没有 `length()` 成员来分散你的注意力。相反，它只是简单地通知你，你不能用参数 `1.23f` 调用 `getLength()`，因为 `float` 不能转换为 `std::``string`。清晰且直击要点。事实上，编译器根本不需要查看函数体：它需要的所有信息都在函数的签名中可用。当然，这些信息对你来说也同样唾手可得。

通过向模板的参数添加所谓的*约束*，你可以为模板实现相同的特性，即：

*   从模板头部可以立即清楚地看出哪些模板参数是允许的，哪些是不允许的。
*   只有当模板参数满足所有约束时，模板才会被实例化。因此，你绝不应该再看到因不当实例化模板而产生的无数晦涩错误。其意图是，一旦模板的所有约束都得到满足，实例化的代码总能无错误地编译通过。
*   相反，任何违反模板约束的行为都会导致一条更接近问题根本原因的错误信息，即你试图使用带有不当模板参数的模板。

例如，`std::``ranges` 命名空间中的所有算法都是*受约束的函数模板*。这不仅包括我们在第 20 章中讨论的基于范围的算法，还包括 `std` 命名空间中传统的基于迭代器对的算法的受约束等价物。例如，当你将 `Ex21_01.cpp` 中的最后一条语句替换为 `std::``ranges::sort(begin(numbers)` `, end(numbers)` `)` 时，你应该会得到一个比使用无约束算法时清晰得多的错误信息^(⁵⁹)：

```
error: use of function 'void std::ranges::sort(Iter, Iter) [with Iter = std::_List_iterator]' with unsatisfied constraints
|      std::ranges::sort(numbers.begin(), numbers.end());
[...]
constraints not satisfied in instantiation of 'void std::ranges::sort(Iter, Iter)':
[...]
required for the satisfaction of 'std::random_access_iterator'
[...]
the required expression '(i - n)' is invalid [...]
the required expression '(i + n)' is invalid [...]
the required expression '(i += n)' is invalid [...]
the required expression '(i -= n)' is invalid [...]
the required expression 'i[n]' is invalid [...]
the required expression '(i < j)' is invalid
[...]
```

提示

始终优先使用 `std::ranges` 命名空间中的算法，而不是 `std` 命名空间中的算法，即使在使用迭代器对时也是如此。得益于其模板参数上的约束，当你犯错时，这些算法应该会产生更好的错误信息。另一个好处是，许多 `std::ranges` 算法接受一个可选的投影函数参数（参见第 20 章）。

在我们展示如何向自己的模板添加约束之前，我们必须首先介绍用于表达其要求的语言特性：概念。



## 概念

从概念上讲，一个*概念*是一组具名的*要求*。我们区分三类要求：

*   *语法要求*。例如，对于`i`是一个随机访问迭代器，表达式如`i + n`、`i -= n`和`i[n]`对于整型`n`都必须是有效的。

*   *语义要求*。一个对象提供了必要的运算符使得`i + n`、`i -= n`和`i[n]`能够编译通过，并不意味着它们的实现符合我们对随机访问迭代器的期望。例如，`i[n]`应该等价于`*(i + n)`，`i -= n`等价于`i += -n`，而`i += n`等价于对`i`执行`n`次`++i`（对于正数`n`）。在`++i`之后执行`--i`应该让你回到起点，`&(i += n)`应该等于`&i`，等等。语义要求通常比语法要求多得多。

*   *复杂度要求*。对于随机访问迭代器`i`，要求表达式如`i + n`和`i -= n`在常数时间内求值，无论`n`的大小如何。因此，实现不允许用运算符`++`或`--`来实现这些运算符。

然而，我们唯一能放入实际代码中的要求是语法要求。这也是编译器能够确定性地强制执行的唯一一类要求（自动验证语义或复杂度要求充其量非常困难，并且已被证明在一般情况下是不可能的）。但这并不意味着其他要求不那么重要——恰恰相反，一个概念所隐含的语义和复杂度要求通常甚至比语法要求重要得多。

提示

以代码注释和/或其他代码文档的形式，明确指定一个概念的所有非显而易见的语义和复杂度要求。

警告

避免使用仅包含语法要求（例如“有一个+运算符”）的概念。随机访问迭代器、数字、字符串等都有+运算符，但它们显然建模了完全不同的概念。一个概念的意图首先是建模某种*语义*概念（例如“迭代器”、“数字”、“范围”或“全序”），并带有*语义*要求（“行为类似内置指针”或“遵循算术性质，如交换律、传递律或结合律”）。我们只能通过编码和强制执行概念的语法方面来近似这一点，但这并不会减损其重要性。

### 概念定义与表达式

一个*概念定义*是一组具名*约束*的模板，其中每个约束为一个或多个模板参数规定了一个或多个要求。通常，它具有以下形式：

```
template 
concept 名称 = 约束;
```

与其他模板类似，概念的参数列表指定了一个或多个模板参数。与往常一样，这些参数主要是类型参数，尽管技术上允许非类型模板参数（有通常的限制）。然而，与其他模板不同，概念永远不会被编译器实例化。它们永远不会产生可执行代码。相反，概念应被视为编译器在编译时评估的函数，用于确定一组参数是否满足给定的约束。

概念定义主体中的约束是逻辑表达式，由一个或多个`bool`类型（且必须是`bool`；不允许类型转换）的常量表达式通过合取（`&&`）和/或析取（`||`）组成。*常量表达式*是编译器可以在编译时评估的任何表达式。以下是一个简单的例子：

```
template 
concept Small = sizeof(T) <= sizeof(int);
```

我们说一个类型`T`如果满足其约束表达式，则它*建模*了一个概念。因此，如果`T`对象的物理大小不大于单个`int`的大小，则类型`T`建模`Small<>`。

要验证给定类型是否建模了一个概念，你需要使用*概念表达式*。概念表达式由一个概念名称后跟尖括号内的模板实参列表组成。例如，表达式`Small<char>`和`Small<short>`求值为`true`，而`Small<double>`和`Small<std::string>`通常求值为`false`。

概念通常完全或至少部分地由其他概念的概念表达式定义。以下是一些例子：

```
template 
concept Integer = SignedInteger || UnsignedInteger;
template 
concept RandomAccessIterator = BidirectionalIterator
&& /* 随机访问迭代器的额外语法要求... */;
```

因此，如果类型`I`建模了`SignedInteger<>`或`UnsignedInteger<>`（两者都是假设的概念），则它建模`Integer<>`。并且，要使一个类型建模`RandomAccessIterator<>`，它必须首先建模`BidirectionalIterator<>`概念。当然，最终你需要的不仅仅是概念表达式。你最终需要表达一个概念的实际语法要求，例如前面提到的`RandomAccessIterator<>`特有的要求。为此，你通常使用*requires* *表达式*。

### Requires 表达式

一个`requires`表达式采用以下形式之一：

```
requires { 要求 }
requires (参数列表) { 要求 }
```

其可选的参数列表类似于函数定义的参数列表（尽管不允许默认参数值）。你用它来引入`requires`表达式主体内部的类型化变量（那里不允许常规变量声明）。然后，在该主体中，你使用这些参数名称形成表达式。请注意，`requires`表达式的参数永远不会绑定到实际参数，其主体中的表达式也永远不会被执行。编译器对这些表达式所做的全部工作就是检查它们是否构成有效的 C++ 代码。在接下来的章节中，通过示例，这一切都会变得清晰。

`requires`表达式的主体接下来由一系列*要求*组成。每个要求以分号结尾，并且可以是*简单要求*、*复合要求*、*类型要求*或*嵌套要求*。我们现在依次来看每种要求类型。



#### 简单需求

一个*简单需求*由一个任意的 C++ 表达式语句组成，如果该表达式作为真实可执行代码的一部分能够无错误编译，则该需求得到满足。以下示例展示了之前 `RandomAccessIterator<>` 概念定义的更完整版本：

```
template 
concept RandomAccessIterator = BidirectionalIterator
&& requires (Iter i, Iter j, int n)
{
i + n; i - n; n + i; i += n; i -= n; i[n];
i  j; i = j;
};
```

这个 `requires` 表达式由十个简单需求组成。如果所有对应的表达式都有效，则其计算结果为 `true`。在此示例中，所有表达式都对两个参数名称应用了某个运算符，但当然也可以使用任何形式的表达式，包括字面量、函数调用、构造函数调用、类型转换、类成员访问等。你在这些表达式中使用的所有变量必须是全局变量或在参数列表中引入的变量。也就是说，你不能像下面这样以常规方式声明局部变量：

```
requires (Iter i, Iter j)
{
int n;                                 /* 错误：不是表达式语句 */
i + n; i - n; n + i; i += n; i -= n; i[n]; /* 错误：未声明的标识符 n */
i  j; i = j;
}
```

提示

为了更好地表达实际需求，你应该为 `requires` 表达式中每个未在任何有效需要其为非 `const` 的表达式中使用的参数类型添加 `const` 限定符。如有必要，你可以引入同一类型的 `const` 和非 `const` 变量。以下是你如何沿着这些思路细化 `RandomAccessIterator<>` 定义的方法：

```
template 
concept RandomAccessIterator = BidirectionalIterator
&& requires (const Iter i, const Iter j, Iter k, const int n)
{
i + n; i - n; n + i; i[n];    // 需要在 const 操作数上工作
k += n; k -= n;               // 只有这些（左）操作数必须是非 const 的
i  j; i = j; // 需要在 const 操作数上工作
};
```

#### 复合需求

*复合需求*与简单需求类似；不同之处在于，除了断言给定表达式必须有效之外，复合需求还可以禁止该表达式抛出异常，和/或约束其计算结果的类型。复合需求可以采用以下形式。

```
{ expr };                    // expr 是一个有效表达式（与 expr; 相同）
{ expr } noexcept;           // expr 有效且从不抛出异常
{ expr } -> type-constraint; // expr 有效且其类型满足 type-constraint
{ expr } noexcept -> type-constraint;
```

第一种形式 `{` *expr* `}` `;` 完全等同于相应的简单需求。然而，`noexcept` 关键字增加了要求，即 *expr* 必须已知从不抛出异常。换句话说，要满足 `noexcept` 需求，*expr* 调用的任何函数都必须是 `noexcept` 的（显式或隐式；参见第 16 章）。作为此类复合需求的一个示例，这里有一个针对其析构函数不得抛出的类型的概念：

```
template 
concept NoExceptDestructible = requires (T& value) { { value.~T() } noexcept; };
```

由于析构函数大多是隐式 `noexcept` 的（参见第 16 章），几乎所有类型都满足 `NoExceptDestructible<>`。请注意，即使是像 `int` 或 `double` 这样的基础类型，其行为也如同拥有一个公有析构函数，正是为了便于实现此类泛型表达式。

警告

复合需求的花括号内的表达式后面没有分号。但一如既往，整个复合需求后面有一个分号。同时注意不要忘记表达式周围的花括号（特别是因为 `->` 本身也是一个有效运算符！）。

复合需求最常见的用途是约束表达式计算结果的类型。例如，在我们的 `RandomAccessIterator<>` 示例中，迭代器支持所有十个必需的运算符是不够的；我们还期望 `i + n` 产生一个新的迭代器，`i < j` 可转换为 `bool`，等等。考虑到这一点，以下是更新后的定义：

```
template
concept RandomAccessIterator = BidirectionalIterator
&& requires(const Iter i, const Iter j, Iter k, const int n)
{
{ i - n } -> std::same_as;
{ i + n } -> std::same_as;   { n + i } -> std::same_as;
{ k += n }-> std::same_as;  { k -= n }-> std::same_as;
{ i[n] }  -> std::same_as;
{ i  std::convertible_to;
// ... 对于 i > j, i = j 同理
};
```

`std::same_as<>` 和 `std::convertible_to<>` 是 `<concepts>` 标准库模块中最常用的两个概念。顾名思义，它们的用法应该相当不言自明。

`RandomAccessIterator<>` 中的复合需求现在断言：`i - n`、`i` + `n` 和 `n + i` 都必须产生一个类型为 `Iter` 的新迭代器（运算符 `+` 和 `-` 作用于 `const Iter` 且不改变 `i`）；`k += n` 和 `k -= n` 应计算为引用 `Iter` 类型的值（例如，对于类类型迭代器，这些运算符预期返回 `*this`）；并且 `i[n]` 的类型应与 `*i` 的类型相同。`decltype()` 是一个特殊运算符，用于获取给定表达式的类型。最后，四个比较运算符必须计算为可（隐式或显式）转换为 `bool` 的类型。

警告

复合需求中的 `->` 后面必须紧跟一个*类型约束*（稍后定义），绝不能跟一个*类型*。因此，虽然很诱人，但以下语法是*不*允许的：

```
requires(const Iter i, const Iter j, Iter k, const int n)
{
{ i - n } -> Iter;  /* 错误：Iter 是一个类型，不是类型约束！ */
// ...
};
```

*类型约束*，如同概念表达式，由一个概念名称后跟零个或多个尖括号内的模板参数组成。然而，类型约束的特殊之处在于，你指定的模板参数总是比概念定义中的模板参数少一个。因此，对于一元概念，类型约束中的模板参数列表变为空。这种空的参数列表 `<>` 可以（并且通常）省略。例如，以下可能是随机访问容器概念的起点：

```
template
concept RandomAccessContainer = requires (Container c)
{
{ c.begin() } -> RandomAccessIterator;   // 是 RandomAccessIterator 的简写
// ...
};
```

尽管我们的 `RandomAccessIterator<>` 概念有一个类型参数，但在用作类型约束时它接受零个参数。标准 `std::``same_as<>` 或 `std::``convertible_to<>` 概念同样有两个模板参数，然而在之前的 `RandomAccessIterator<>` 概念定义中，我们总是只指定一个参数。

其工作原理是，`->` 左侧表达式的类型会被插入到类型约束中已指定的任何参数之前。因此，对于形式为 `{` *expr* `} -`> *concept*`<`*Args*`...>` `;` 的复合需求，实际被评估的概念表达式是 *concept*`<decltype(`*expr*`),` *Args*`...>`。



#### 类型要求与嵌套要求

类型要求与嵌套要求最终具有以下形式：

```
typename name;         // name 是有效的类型名称
requires constraints;  // 与 'template <typename T> concept = constraints;' 中的含义相同
```

两者都相对直观。以下是一个可能的 `String<>` 概念的部分实现，它同时使用了这两种要求（自解释的概念 `std::``ranges::range<>` 和 `std::``integral<>` 分别由 `<ranges>` 和 `<concepts>` 模块定义）：

```
template <typename S>
concept String = std::ranges::range<S> && requires(S& s, const S& cs)
{
typename S::value_type;
requires Character<S::value_type>;
{ cs.length() } -> std::integral<auto>;
{ s[0] } -> std::same_as<typename S::value_type&>;
{ cs[0] } -> std::convertible_to<typename S::value_type>;
{ s.data() } -> std::same_as<typename S::value_type*>;
{ cs.data() } -> std::same_as<const typename S::value_type*>;
// ...
};
```

注意

在 `String<>` 概念定义中，除了第一次出现的 `typename` 关键字外，其余所有出现都是为了让编译器正确解析模板。原因正如你可能从第 17 章回忆的那样：`S::``value_type` 是一个依赖类型名称。你可能还会注意到，我们没有像在 `RandomAccessIterator<>` 中那样额外定义一个整型变量，而是走了一条捷径，直接在 `s[0]` 和 `cs[0]` 表达式中使用了整型字面量 `0`。

`String<>` 的 `requires` 表达式中的第一个要求是*类型要求*。如果 `S::value_type` 命名了一个嵌套类、枚举类型或类型别名，则该要求得到满足。

第二个要求是*嵌套要求*，它由一个单一约束组成，要求（依赖）类型 `S::value_type` 满足 `Character<>` 概念。由于此约束仅涉及模板类型参数 `S`，你实际上也可以将其从 `requires` 表达式中提取出来。只有当嵌套要求的约束涉及由外层 `requires` 表达式的参数列表引入的变量时，它才真正必要。

提示

类型要求的另一个常见用途是检查给定的类模板是否可以为给定类型进行（显式）实例化。此类类型要求具有以下形式：

```
typename MyClassTemplate<Args...>;  // MyClassTemplate 可以用 Args... 实例化
```

为完整起见，我们在 `String<>` 中使用的 `Character<>` 概念可以定义如下：

```
template <typename C>
concept Character = std::same_as<std::remove_cv_t<C>, char>
|| std::same_as<std::remove_cv_t<C>, char8_t>
|| std::same_as<std::remove_cv_t<C>, char16_t>
|| std::same_as<std::remove_cv_t<C>, char32_t>
|| std::same_as<std::remove_cv_t<C>, wchar_t>;
```

为了与 `std::``integral<>` 等标准概念保持一致（顺便提一下，所有字符类型也满足 `std::``integral<>` 概念），我们倾向于对所有字符类型 `C` 使 `Character<C>` 和 `Character<const C>` 均为 `true`。为此，我们使用*类型特征* `std::``remove_cv_t<>`（来自 `<type_traits>` 模块）来剥离类型 `C` 上的 `const` 等限定符。你可以将类型特征视为对类型进行操作的编译时函数。在此例中，`std::``remove_cv_t<>` 将一种类型转换为另一种类型。例如，`remove_cv_t<char>` 和 `remove_cv_t<const char>` 都会求值为类型 `char`。请注意，`Character<>` 的定义也再次说明 `std::``same_as<>` 实际上是一个二元概念。

### 断言类型满足概念

在定义自己的类类型时，你会希望验证它们是否满足某些概念。反之，在定义新概念时，你会希望验证它们是否被某些类型所满足。你可以通过*静态断言*来实现这两点。通常，`static_assert(`*expr*`)` `;` 是一种特殊声明，如果常量表达式 *expr* 求值为 `false`，则会导致编译错误。由于概念表达式与其他表达式一样都是常量表达式，因此你也可以在静态断言中使用它们。以下示例应用了这一思路，以确认我们之前的概念定义确实有效。

```
// Ex21_02.cpp – 断言类型满足概念
import <concepts>;    // 用于 std::same_as 和 std::convertible_to 概念
import <ranges>;      // 用于 std::ranges::range 概念
import <type_traits>; // 用于 std::remove_cv 类型特征
import <string>;
import <vector>;
import <list>;
template <typename T>
BidirectionalIterator = true; // 欢迎进一步完善所有要求...
// 在此处包含之前的部分概念定义：
// NoExceptDestructible, String, Character, 和 RandomAccessIterator.
static_assert(NoExceptDestructible<int>);
static_assert(NoExceptDestructible<std::string>);
static_assert(String<std::string>);
static_assert(!String<std::vector<int>>);
static_assert(Character<char>);
static_assert(Character<const char>);
static_assert(RandomAccessIterator<std::vector<int>::iterator>);
static_assert(!RandomAccessIterator<std::list<int>::iterator>);
static_assert(RandomAccessIterator<int*>);
```



### 标准概念

标准库当然也提供了丰富的概念。例如，我们之前定义的大多数概念在标准库中都有对应：`NoExceptDestructible<>` 等价于 `<concepts>` 模块中的 `std::``destructible<>`（包含 `noexcept` 要求），`RandomAccessIterator<>` 与 `<iterator>` 模块中的 `std::``random_access_iterator<>` 几乎相同，而 `RandomAccessContainer<>` 则被泛化为 `<ranges>` 模块中的 `std::``random_access_range<>`（并非所有范围都是容器）。

本质上，这些标准概念的构建方式与我们类似。例如，`std::random_access_iterator<>` 是基于 `std::``bidirectional_iterator<>` 和 `std::``totally_ordered<>` 定义的，后者结合了类型对 `<`、`>`、`<=`、`>=`、`!=` 和 `==` 运算符的所有典型要求。但总体而言，标准库的概念会比我们目前设计的概念更完善、更精细。它们在标准化过程中经过了严格审查，并通过多次迭代以及借鉴早期原型在实际使用中的经验得以完善。因此，我们的建议是：

提示

只要可能，请使用标准库或其他成熟库中已有的概念。这不仅是为了保持一致性和互操作性，还因为编写有用的概念难度远超预期，可能需要多次迭代才能完全正确。

据我们统计，C++20 标准库提供了大约 100 个概念，远非本书所能详尽覆盖。因此，我们仅在本节末尾简要概述最重要的概念类别及其所在的模块。在本章及后续练习中，我们也会尽量从最常用的类别中各举一例。如需所有概念的完整列表及详细规范，请查阅标准库参考文档。

`<concepts>` 模块提供了核心语言概念（`same_as<>`、`derived_from<>`、`convertible_to<>`……）、算术概念（`integral<>`、`floating_point<>`……）、常见对象操作概念（`copyable<>`、`assignable_from<>`、`default_initializable<>`……）、比较概念（`totally_ordered<>`、`equality_comparable<>`……）以及类函数实体概念（`invocable<>`、`predicate<>`、`equivalence_relation<>`……）。如果你并非专门处理迭代器或范围，`<concepts>` 是寻找合适概念的最佳起点。

`<iterator>` 模块提供了广泛的迭代器概念（`input_or_output_iterator<>`、`forward_iterator<>`、`random_access_iterator<>`……）、`<concepts>` 中某些概念的间接变体（`indirectly_copyable<>`、`indirect_binary_predicate<>`……），以及基于迭代器的算法所需的其他常见要求（`swappable<>`、`sortable<>`……）。一般来说，`indirect_`*概念*`<Iter>` 等价于 *概念*`<iter_value_t<Iter>>`，其中 `iter_value_t<Iter>` 返回类型为 `Iter` 的迭代器所指向值的类型。`<iterator>` 模块提供的其他在定义迭代器要求时很有用的类型特征包括 `projected<>` 和 `iter_difference_t<>`。

最后，`<ranges>` 模块不出意外地提供了 `range<>` 和 `view<>` 概念，以及它们的各种细化版本。`range<>` 的许多细化版本与相关迭代器概念相对应：`input_range<>`、`bidirectional_range<>` 等等。

注意

我们的 `String<>` 概念在标准库中没有直接对应，这无疑是因为大多数字符串算法可以轻松泛化以接受任何范围，而不仅仅是字符范围。例如，经典的 Boyer-Moore 字符串搜索算法等算法，在标准库中已被泛化，原则上可以操作任何范围（参见 `std::``search()` 和 `std::``boyer_moore_searcher<>`）。



## requires 子句

通过在模板参数列表和模板主体之间添加一个 *requires* *子句*，可以约束模板类型参数。模板的参数列表和可选的 `requires` 子句共同构成了*模板头*。因此，一个*受约束模板*的通用结构如下：

```
template <模板参数列表> requires 约束条件
模板主体;
```

模板 `requires` 子句中的*约束条件*部分与概念定义（或 `requires` 表达式中的嵌套要求）完全类似。换句话说，它是一个或多个 `bool` 类型常量表达式的合取或析取。

作为第一个基本示例，我们将约束第 10 章中的一个老朋友：`larger<>()` 模板。

```
template <typename T> requires 约束条件
const T& larger(const T& a, const T& b) { return a > b ? a : b; }
```

你总是从分析模板的需求开始。从语法上讲，`larger<T>()` 只要求两件事：能够使用 `>` 运算符比较两个 `T` 类型的值，并且此比较的结果可以隐式转换为 `bool`。第一种（通常不太好的）选择是，直接在模板的 `requires` 子句中将这些需求精确编码为所谓的*特设约束*：

```
template <typename T> requires requires (T x)  { {x > x} -> std::convertible_to<bool>; }
const T& larger(const T& a, const T& b) { return a > b ? a : b; }
```

这里关键字 `requires` 连续出现了两次，因为我们在模板的 `requires` *子句*中使用了一个 `requires` *表达式*——一个与其他表达式一样的 `bool` 类型常量表达式。

然而，这种特定的特设约束纯粹是语法层面的，与任何语义概念几乎没有关联。因此，一旦明确了你的最小需求集，通常最好寻找能够规定这些需求的合适概念（通常还会附带其他相关需求）。例如，用于约束具有比较运算符的类型的概念是 `std::totally_ordered<>`（属于 `<concepts>` 模块的一部分）：

```
template <typename T> requires std::totally_ordered<T>
const T& larger(const T& a, const T& b) { return a > b ? a : b; }
```

这个概念表达式添加了比严格所需更多的需求：`std::totally_ordered<T>` 要求 `T` 的*所有*比较和相等运算符（`<`、`>`、`<=`、`>=`、`==` 和 `!=`）都按预期工作；而不仅仅是它的 `>` 运算符。但从语义（数学）上讲，全序正是 `larger<>()` 所需要的：如果 `T` 类型的值只是部分有序的，那么两个值之间可能不存在一个“较大”的值。

注意

说到偏序，你应该知道 `float`、`double` 和 `long double` 也满足 `std::totally_ordered<>` 模型，尽管存在不可比较的非数值（参见第 4 章和第 13 章）。据我们所知，`totally_ordered<>` 隐式地添加了一个所谓的*前置条件*，即不向实例化函数的相应参数传递非数值。或者换句话说，如果 `T` 受 `totally_ordered<>` 约束，那么使用非数值 `T` 值的行为，至少在原则上，是未定义的。顺便说一句，这对我们的 `larger<>()` 模板来说是完全可接受的：当涉及非数值时，“较大”这个概念就失去了所有意义。

其他前置条件的例子包括：“不要使用会导致溢出的数字”、“不要使用 `nullptr`”、“`first <= last`”、“不要使用带环的图”等等。概念约束类型，而前置条件约束值。尽管前置条件大多与类型和概念正交（并非所有操作相同类型的函数都具有相同的前置条件），但 `totally_ordered<>` 表明，概念的语义含义也可能为实例化的模板带来前置条件。

总的来说，施加比严格所需更多的需求——就像我们通过要求 `larger<T>()` 满足 `std::totally_ordered<T>` 所做的那样——会促进创建具有可预测、连贯操作集的类型，这也是我们在关于运算符重载的章节中所提倡的。要求比当前所需更多，也能确保你可以在不担心使用模板头中过于狭窄的需求未涵盖的操作的情况下，继续演进模板的实现。通常，你希望避免事后向模板头添加需求，因为这样做可能会破坏现有代码。

提示

始终指定有意义的语义需求。约束类型参数的首选工具是概念。设计良好的概念与清晰的语义概念相关联，因此会对完整、连贯的操作集施加需求。

有时需求涉及多个模板参数。例如，以下是第 10 章中众多其他 `larger<>()` 模板之一的受约束版本：

```
template <typename T1, typename T2> requires std::totally_ordered_with<T1, T2>
auto&& larger(const T1& a, const T2& b) { return a > b ? a : b; }
```

要使类型 `T1` 和 `T2` 满足 `std::totally_ordered_with<>` 模型，运算符 `<`、`>`、`<=`、`>=`、`==` 和 `!=` 对于任一类型（可能混合使用）的操作数都应按预期工作。请注意，此需求意味着 `T1` 和 `T2` 都必须满足 `std::totally_ordered<>` 模型。

提示

尽量约束所有模板参数。未受约束的参数应该是例外情况。

### 简写表示法

到目前为止，你一直使用 `typename` 关键字（当然，心情好的时候也用 `class` 关键字）来引入每个模板类型参数。从 C++20 开始，你也可以使用*类型约束*来引入类型参数。示例如下：

```
template <std::totally_ordered T>
const T& larger(const T& a, const T& b) { return a > b ? a : b; }
```

你已经在复合要求的 `->` 箭头之后见过类型约束，因此，形式为 *概念*`<`*参数...*`>` `T` 的模板参数等价于一个常规类型参数 `typename T`，并附带将约束 *概念*`<T,` *参数...*`>` 添加到模板的 `requires` 子句中。对于像 `std::totally_ordered<>` 这样的一元概念，类型约束中通常省略空尖括号 `<>`。

提示

对具有单一约束的类型参数使用简写表示法。这使模板头更紧凑、更易读。如果需求由多个约束的合取组成，有时你也可以将其中一个合取项以清晰且有意义的方式提升为类型约束（稍后参见 `Ex21_04` 的示例），尽管并非总是如此——有时将所有约束都保留在 `requires` 子句中会更清晰。

对于具有多个参数的概念，当然也可以使用简写表示法。适合这种用法的概念包括 `std::convertible_to<>` 和 `std::derived_from<>`（均来自 `<concepts>` 模块）。然而，如果一个约束跨越多个模板参数，简写表示法可以说并不总是那么优雅，如下例所示。

```
template <std::totally_ordered_with<T2> T1, typename T2>
auto&& larger(const T1& a, const T2& b) { return a > b ? a : b; }
```



## 约束函数模板

作为约束函数模板的进一步练习，我们现在回顾第 20 章中用作示例的基于迭代器的 `find_optimum<>()` 模板。其定义如下：

```
template 
Iterator find_optimum(Iterator begin, Iterator end, Comparison compare)
{
if (begin == end) return end;
Iter optimum{ begin };
for (Iter iter{ ++begin }; iter != end; ++iter)
{
if (compare(*iter, *optimum)) optimum = iter;
}
return optimum;
}
```

一如既往，第一步是确定此模板两个参数的最小需求。我们邀请您花点时间思考一下……

即使对于这样一个简单的模板，也已经存在相当多的需求。显然，`Iterator` 类型的值应该是某种迭代器。更具体地说，它们应支持前缀递增（`++`）、相等比较（`==` 和 `!=`）、解引用（使用一元 `*` 运算符），以及复制构造和赋值（用于初始化和更新 `optimum`）。其次，`Comparison` 类型的值应该是接受两个值的一级函数。不过，它们的函数参数类型不是 `Iterator`，而是这些迭代器所引用的元素类型（即 `*iter` 和 `*optimum` 的类型）。

一旦需求明确，您应尝试将它们映射到现有的概念上。由于我们正在处理迭代器，`<iterator>` 模块显然是入手之处。您能为我们的模板找到合适的概念吗？（为此您需要一份标准库参考。）

因为 `find_optimum<Iterator>()` 会从 `*iter` 和 `*optimum` 两者读取数据，所以 `Iterator` 至少必须符合 `std::input_iterator<>` 模型。但仅此还不够，原因有几个。首先，`input_iterator<>` 不要求迭代器支持 `==` 或 `!=` 比较，也不要求它们可复制。其次，输入迭代器允许是*单遍迭代器*。使用单遍迭代器，您只能遍历（隐含的）元素序列一次，并且只能在尚未推进迭代器时访问当前元素。在我们的例子中，如果 `Iterator` 迭代器是（可复制的）单遍迭代器，则无法保证在递增 `iter` 后仍能解引用 `optimum`。该范围及其元素可能就此消失。在 `input_iterator<>` 之后，受约束迭代器的细化级别是 `forward_iterator<>`。此概念增加了相等比较能力、可复制性以及*多遍*保证，因此非常适合约束我们的 `Iterator` 参数。（所有双向迭代器、随机访问迭代器和连续迭代器也都是前向迭代器。）

约束 `Comparison` 最合适的概念稍微难找一些：它是 `std::indirect_strict_weak_order<>`。因此，我们模板的完整声明如下：

```
template  Comparison>
Iterator find_optimum(Iterator begin, Iterator end, Comparison compare);
```

在 `indirect_strict_weak_order` 中，`strict` 指的是 `Comparison` 关系对于相等元素应评估为 `false`（例如，`<` 和 `>` 是*严格*关系，而 `<=` 和 `>=` 则不是），`weak` 将该关系置于偏序和全序之间，而 `indirect` 如前所述，表示 `Comparison` 函数比较的不是 `Iterator` 值，而是这些迭代器所引用的值。您也可以等效地使用来自 `<concepts>` 模块的“直接”`strict_weak_order<>` 概念来编写此约束，但那样您必须首先使用 `<iterator>` 模块中的 `iter_value_t<>` 或 `iter_reference_t<>` 自行转换 `Iterator` 类型。以下是实现方法：

```
template > Comparison>
Iterator find_optimum(Iterator begin, Iterator end, Comparison compare);
```

注意

对于函数模板，您还可以添加所谓的*尾随 requires 子句*，即出现在函数参数列表之后的 `requires` 子句。您甚至可以将尾随 `requires` 子句与常规 `requires` 子句和/或使用简写符号指定的约束结合起来。因此，以下都是 `find_optimum<>` 函数模板的等效声明。

```
// 所有约束移至尾随 requires 子句
template 
Iter find_optimum(Iter begin, Iter end, Comp compare)
requires std::forward_iterator, std::indirect_strict_weak_order;
// 常规 requires 子句与尾随 requires 子句的组合
template  requires std::forward_iterator
Iter find_optimum(Iter begin, Iter end, Comp compare)
requires std::indirect_strict_weak_order;
// 约束缩写模板参数类型的尾随返回类型
template 
Iter find_optimum(Iter begin, Iter end, auto compare)
requires std::indirect_strict_weak_order;
```

## 约束类模板

约束类模板与约束函数模板完全类似。由于大多数类模板，即使是最基本的类模板，也不能为任意类型实例化，因此最好也约束大多数类模板参数。

在第 17 章中，我们开发了一个简单的 `Array<>` 模板。您可能还记得，在开发过程中，我们实际上已经提到了其类型参数的大部分需求。现在只需将这些需求转化为约束，最好转化为概念表达式。以下是这样一个受约束的 `Array<>` 模板的概要：

```
template  requires std::default_initializable && std::destructible
class Array
{
public:
explicit Array(size_t size);
~Array();
// ...
};
```

要使用 `new[]` 运算符创建类型 `T` 的动态数组，该类型必须是可默认初始化的。这排除了没有可访问默认构造函数的类型，以及引用类型和诸如 `void` 之类的类型。为了之后能够 `delete[]` 此数组，该类型的析构函数必须是公开且未被删除的。（如前所述，`std::destructible<>` 还要求此析构函数是 `noexcept` 的，但这正是我们完全可以接受的。）

以下是 `Array<>` 的两个成员模板，每个都依赖于这些约束之一：

```
template  requires std::default_initializable && std::destructible
Array::Array(size_t size) : m_elements {new T[size]}, m_size {size}
{}
template  requires std::default_initializable && std::destructible
Array::~Array() { delete m_elements; }
```

这里需要注意的主要事项是，您必须在成员模板的定义中重复受约束类模板的 `requires` 子句（尽管至少有一个主流编译器允许您省略此操作，但 C++ 标准要求您重复整个模板头）。



### 受约束的类成员

有时某些成员比其他成员有更多要求。我们的 `Array<>` 模板也是如此。例如，`Array<T>` 的拷贝成员要求类型 `T` 具有公开且未删除的拷贝赋值运算符。在类模板中，这转化为针对特定成员的额外 `requires` 子句。因此，一个完全受约束的 `Array<>` 模板可能如下所示：

```
template <typename T> requires std::default_initializable<T> && std::destructible<T>
class Array
{
public:
explicit Array(size_t size = 0);
~Array();
Array(const Array& array) requires std::copyable<T>;
Array& operator=(const Array& rhs) requires std::copyable<T>;
Array(Array&& array) noexcept requires std::movable<T>;
Array& operator=(Array&& rhs) noexcept requires std::movable<T>;
void push_back(T value) requires std::movable<T>;
// ...
};
```

要为受约束的类成员定义模板，你必须同时重复类模板头部的 `requires` 子句（如果有）和该成员额外的 `requires` 子句。不过，只有前者可以成为成员模板头部的一部分；后者应指定为尾随的 `requires` 子句。例如，对于 `Array<T>` 的拷贝构造函数模板，你必须如下指定其两个 `requires` 子句：

```
template <typename T> requires std::default_initializable<T> && std::destructible<T>
Array<T>::Array(const Array& array) requires std::copyable<T>
: Array{ array.m_size }
{
std::ranges::copy_n(array.m_elements, m_size, m_elements);
}
```

另请注意，我们将第 17 章中的 `for` 循环替换为对 `copy_n()` 的调用。标准拷贝算法通常比朴素的 `for` 循环更快地拷贝数组。

当然，约束这些成员并不会阻止你将 `Array<>` 对象用于不可拷贝和/或不可移动的类型。只要编译器不必实例化任何其约束被违反的成员，这样做仍然是完全可能的（另请参见第 17 章）。我们在以下示例中通过创建和移动一些 `Array<std::``unique_ptr<int>>` 变量来演示这一点。然而，取消注释试图拷贝此类 `Array<>` 的那一行将导致约束违反。

```
// Ex21_03.cpp – 违反未实例化类成员的约束
import array;
import <memory>;  // 用于 std::unique_ptr
// 断言 Array<std::unique_ptr<int>> 是有效类型
static_assert(requires { typename Array<std::unique_ptr<int>>; });
int main()
{
Array<std::unique_ptr<int>> tenSmartPointers(10);
Array<std::unique_ptr<int>> target;
// target = tenSmartPointers;   /* 约束未满足：copyable */
target = std::move(tenSmartPointers);
target.push_back(std::make_unique<int>(123));
}
```

注意

由于我们当前 `Array<>` 的实现（间接地）在拷贝和移动*构造函数*中使用了拷贝和移动*赋值*（并且对两个赋值运算符都使用了拷贝并交换技术），从技术上讲，分别要求 `assignable_from<T&, const T>` 和 `assignable_from<T&, T>` 就足够了，而不必要求 `copyable<T>` 和 `movable<T>`。但这会阻止我们日后优化构造函数以使用某种形式的构造（首先默认初始化所有对象，然后立即覆盖它们，就像我们现在所做的那样，效率并不高）。而且，除此之外，要求语义上一致的操作集也绝无坏处。

## 基于约束的特化

有时，相同的功能、算法或数据结构可以根据其操作的值类型以不同方式实现或应该以不同方式实现。函数重载是处理此问题的一种方法，但有时多种类型需要类似的处理。模板特化是另一种选择（参见第 17 章），但这也不总是适用。随着 C++20 中 `requires` 子句的引入，你终于可以以一种相当通用、同时仍然简单易读的方式来完成此类事情^(⁶⁰)。你只需定义同一模板的多个版本，仅约束条件不同即可。然后，编译器会根据模板参数满足哪些约束来实例化最合适的模板。

作为示例，我们将实现我们自己的 `std::distance<>()` 版本，这是一个来自 `<iterator>` 模块的模板，用于确定两个任意迭代器之间的距离。

```
// Ex21_04.cpp – 基于约束的特化
import <iterator>;  // 用于 std::equality_comparable 概念
import <concepts>;  // 迭代器概念和 iter_difference_t() 特征
import <list>;
import <vector>;
import <iostream>;
// 前置条件：递增 first 最终会到达 last
template <typename Iter> requires std::input_or_output_iterator<Iter> && std::equality_comparable<Iter>
auto distanceBetween(Iter first, Iter last)
{
std::cout << "通过线性遍历确定距离：";
std::iter_difference_t<Iter> result {};
while (first != last) { ++first; ++result; }
return result;
}
template <std::random_access_iterator Iter>
auto distanceBetween(Iter first, Iter last)
{
std::cout << "在常数时间内确定距离：";
return last - first;
}
int main()
{
std::list<char> l { 'a', 'b', 'c' };
std::vector<int> v { 1, 2, 3, 4, 5 };
float a[] = { 1.2f, 3.4f, 4.5f };
std::cout << distanceBetween(cbegin(l), cend(l)) << std::endl;
std::cout << distanceBetween(begin(v), end(v)) << std::endl;
std::cout << distanceBetween(a, a + std::size(a)) << std::endl;
}
```

在 `Ex21_04.cpp` 中，我们为两种 `distanceBetween()` 函数定义了模板：一种适用于任何迭代器类型的低效版本，以及一种仅适用于随机访问迭代器的高效版本。这些模板头部的唯一区别在于对其 `Iter` 参数的约束。

第一个模板使用了 `std::``input_or_output_iterator<>`，这是迭代器最通用的概念。所有迭代器类型都符合 `std::input_or_output_iterator<>`。由于该概念不要求迭代器可以使用 `==` 或 `!=` 进行比较，因此你还需要单独添加该要求。这个模板还很好地展示了如何用 `requires` 子句中的一些额外约束来补充简写符号（参数列表中的 `input_or_output_iterator` 类型约束）。

第二个模板使用了 `std::``random_access_iterator<>`。众所周知，随机访问迭代器是唯一支持减法运算符的迭代器。这允许你通过一个表达式立即计算出两个此类迭代器之间的距离。鉴于 `std::random_access_iterator<>` 的复杂度要求，该表达式还应在常数时间内求值——因此比第一个模板的 `while` 循环快得多。

这两个模板都是针对接受两个相同类型参数的函数，因此在 `Ex21_04` 的 `main()` 函数中对 `distanceBetween<>()` 的所有三次调用，编译器都会考虑这两个模板。

当仅满足一个模板的约束时，编译器会简单地实例化该模板。这一点很清楚。这就是 `Ex21_04` 中第一次调用 `distanceBetween<>()` 时发生的情况：因为 `std::``list<>` 的迭代器不是随机访问迭代器，它们的类型仅满足第一个模板的约束。程序的输出证实了这一点：

```
通过线性遍历确定距离：3
在常数时间内确定距离：5
在常数时间内确定距离：3
```



这一输出也表明，对于另外两次调用，编译器实例化了第二个模板（没错，原始指针同样是有效的随机访问迭代器！）。问题在于：为什么？毕竟，所有随机访问迭代器都是输入迭代器，并且它们也都支持相等比较。因此，对于最后两次调用，两个模板的约束条件都得到了满足。这就引出了一个问题：编译器是如何在满足约束 `std::random_access_iterator<Iter>` 的模板和满足约束 `std::input_or_output_iterator<Iter> && std::equality_comparable<Iter>` 的模板之间做出选择的？

在所有满足约束的模板中，编译器会选择约束条件*最具体*的那个模板；或者更正式地说，会选择其约束条件*包含*（或*隐含*）其他所有模板约束条件的那个模板。如果找不到这样的模板，编译将因歧义错误而失败。

为了确定一个约束表达式是否包含另一个，两个表达式首先会被*规范化*。这基本上意味着所有概念表达式都会被递归展开，最终留下两个由常量 `bool` 表达式的合取和析取组成的大型逻辑表达式。如果其中一个表达式能被证明在逻辑上隐含另一个，那么它就包含另一个。

例如，`random_access_iterator<Iter>` 首先展开为 `bidirectional_iterator<Iter> && totally_ordered<Iter> && ...`，后者又进一步展开为 `forward_iterator<I> && ... && equality_comparable<Iter> && ...`，以此类推。这个过程会应用于 `Ex21_04` 两个模板的约束条件，一直持续到不再有概念表达式剩余。完成后，编译器可以轻松确定第一个模板的约束合取是第二个模板约束合取的子集。换句话说，后者包含前者，因此更加具体。

**注意**

编译器的约束包含求解器仅*语法上*比较原子表达式；它从不*语义上*推理它们。例如，`sizeof(T) > 4` 不会包含 `sizeof(T) >= 4`，尽管从语义上讲它更具体。类似地，类型特征表达式 `is_integral_v<T>` 或 `is_floating_point_v<T>` 不会包含 `is_fundamental_v<T>`。约束规范化仅展开概念表达式，从不展开类型特征表达式。这就是为什么你应该始终使用诸如 `std::integral<T>` 这样的概念表达式，而不是看似等价的类型特征表达式如 `std::is_integral_v<T>`。

编译器的约束包含求解器仅推理逻辑合取（`&&`）和析取（`||`），不推理逻辑否定（`!`）。它也从不展开形如 `!`*概念表达式* 的表达式。这意味着它不会推导出，例如，`!integral<T>` 包含 `!signed_integral<T>`。

**提示**

基于约束的特化也适用于其他类型的模板，例如类模板和受约束的类成员模板。原理始终相同：在多个具有不同满足约束集的模板中，编译器将实例化其约束在逻辑上包含所有其他约束的那个模板。

## 约束 Auto

类型约束也可用于约束占位符类型，例如 `auto`、`auto*` 和 `auto&`。基本上，在任何可以使用 `auto` 的地方，你也可以使用 *类型约束* `auto`：用于定义局部变量、引入函数返回类型推导、用于简写模板语法、用于泛型 lambda 表达式等。每当为受约束的占位符类型推导出的类型不满足其类型约束时，编译器就会报错。以下是一个示例：

```
template 
concept Numeric = std::integral || std::floating_point;
Numeric auto pow4(const Numeric auto& x)
{
const Numeric auto squared{ x * x };
return squared * squared;
}
```

由于使用了简写模板语法，`pow4()` 在技术上当然仍然是一个模板。不过，约束占位符类型在模板之外也很有用。以下是一个小例子：

```
bool isProperlySized(const Box& box)
{
const Numeric auto volume{ box.volume() };
return volume > 1 && volume < 100;
}
```

通过使用约束占位符类型 `Numeric auto`，你实际上是在声明：就这个函数体而言，`volume` 的确切类型并不重要；唯一的要求是它符合 `Numeric<>` 模型。与无约束的 `auto` 一样，即使 `Box::volume()` 的返回类型从 `float` 改为 `double` 或 `int`，这个定义也能正常编译——即不会出现错误或意外的类型转换。然而，与无约束的占位符类型相比，类型约束使代码更具自文档性，并且一旦约束被违反，通常会产生更有用的错误信息。毕竟，这些错误将指向变量的定义，而不是指向对该变量尝试进行不支持操作的位置。

当然，类型约束在这里也可以接受参数，如下例所示：

```
bool isProperlySized(const Box& box)
{
const std::totally_ordered_with auto volume = box.volume();
return volume > 1 && volume < 100;
}
```



## 总结

在本章中，你学习了约束与需求、概念定义与概念表达式、`requires` 表达式与 `requires` 子句，以及如何将这些概念应用于受约束模板、基于约束的特化以及受约束占位符类型。你在本章中遇到的几乎所有语言特性都是 C++20 中新增的。你应该从本章记住以下内容：

*   作为规则，你应该使用类型约束和/或 `requires` 子句来约束所有模板参数。这样做能使你的代码更具自文档性，并且可能极大地改善当你意外使用无效参数调用受约束模板时得到的错误信息。

*   概念是一组命名的需求，通常通过概念表达式和 `requires` 表达式来定义。

*   一个定义良好的概念始终对应一个恰当的语义概念，它不仅规定了语法需求，还规定了语义和复杂度需求，并且始终针对一个完整、语义一致的操作集合。

*   基于约束的模板特化允许你轻松地为不同类型集合定义不同的模板。当多个模板的约束都得到满足时，编译器会实例化约束最具体的那一个。

*   你可以通过在 `auto` 关键字前添加类型约束来细化占位符类型，例如 `auto`、`auto*` 或 `const auto&`。其动机与受约束模板相同：自文档化和更好的错误信息。

练习

这些练习让你能够尝试本章所学的一些内容。如果遇到困难，请回顾本章寻求帮助。如果仍然无法解决，你可以从 Apress 网站（[`www.apress.com/source-code`](http://www.apress.com/source-code)）下载解答，但这应该是最后的手段。

*   练习 21-1。复合需求本质上只是语法糖，它允许你使用更便捷的语法将多个需求合并为一个。请将 `Ex21_02` 中 `RandomAccessIterator<>` 概念定义的复合需求，用等价的简单需求和嵌套需求重写。

*   可选加分练习：`noexcept` 实际上也是一个运算符，可以在 `noexcept(`*表达式*`)` 形式的常量表达式中使用。如果给定的表达式已知不会抛出异常，那么这样的 `noexcept` 表达式求值为 `true`。有了这个知识，你应该也能轻松地重新表述 `Ex21_02` 中的 `NoExceptDestructible<>` 概念，使其不再使用复合需求。

*   练习 21-2。与 `std` 命名空间中的算法不同，`std::ranges` 命名空间中的算法允许迭代器对中第二个迭代器的类型与第一个迭代器的类型不同。这第二个迭代器在标准库中被称为*哨兵*。如前所述，这些相同的算法还支持一个可选的投影参数。请相应地泛化本章前面看到的 `find_optimum<>()`。不要忘记约束你的模板类型参数（参见下面的提示）。`<iterator>` 模块再次是一个很好的起点。

*   提示：`std::projected<>`（属于 `<iterator>` 模块）是一个类型特征，本质上，`std::projected<Iter, ProjectionFunction>` 会给出将类型为 `ProjectionFunction` 的函数应用于类型为 `Iter` 的解引用迭代器后得到的结果类型。使用 `std::projected<>` 也会约束 `ProjectionFunction`，这就是为什么乍一看 `std::ranges` 中的大多数算法似乎让相应的类型不受约束。

*   练习 21-3。虽然不常见，但概念也可以用来约束非类型模板参数。创建一个 `medianOfSorted<>()` 模板，用于计算任意固定大小的 `span<>`（参见第 9 章）的中位数。对于奇数大小的 span，中位数就是中间元素；对于偶数大小的 span，中位数是两个中间元素的平均值。同时确保该模板不会为空 span 实例化。

*   练习 21-4。泛化你对练习 21-3 的解答，使得 `medianOfSorted()` 同样适用于任何*固定大小的范围*（而不仅仅是那些要求引用内存中连续排列元素的固定大小 span）。寻找合适的概念来约束这些模板（我们相信你能找出应该在哪个头文件中查找）。如果你随后查看该概念的规范/定义，你也会知道应该使用什么常量表达式来确定任意固定大小范围的大小。

*   练习 21-5。`std::advance<>()` 是来自 `<iterator>` 模块的一个函数模板，给定一个迭代器和一个偏移量，它会生成一个新的偏移后的迭代器。因此，表达式 `std::advance(iter, 5)` 求值为一个在迭代顺序上比 `iter` 前进 `5` 个位置的迭代器，并且对于支持它的迭代器，`std::advance(iter, -1)` 是一个指向比 `iter` 早一个位置的迭代器。作为一个非常古老的模板，`std::advance<>()` 是不受约束的。创建一个受约束的等价版本，它不仅适用于各种迭代器，而且在所有情况下都具有最优的时间复杂度。为了增加趣味性，你当然不允许使用 `std::advance<>()`。

*   练习 21-6。在第 18 章中，我们使用一些基本的模板元编程技术创建了 `move_assign_if_noexcept<>()`。通常情况下，概念允许你以一种更易理解的方式完成同样的事情。定义一个合适的概念，并用它来创建一个不使用任何类型特征的 `move_assign_if_noexcept<>()` 版本。



脚注 1   2  索引 符号 `+` `&` 取地址运算符 位运算符 捕获 默认 `[]` `array<>` 数组 lambda 初始化器 `map<>` 序列容器 `string` 结构化绑定 `vector<>` `->` 迭代器 lambda 返回类型 成员访问运算符 `>>` 位运算符 重载 流运算符 `?:` `--` 递减运算符 迭代器 `/` `=` 捕获 默认 `==` `>` `>=` `++` 递增运算符 迭代器 `<<` 位运算符 重载 流运算符 `<` `<=` `<=>` `!` `||` `%` `*` 间接运算符 迭代器 乘法 `!=` `^` `-` A `abort()` 缩写函数模板 `abs()` 绝对值 抽象类 访问器函数 访问说明符 `private` `protected` `public` 访问冲突 `acos()` 加法 地址 取地址 临时约束 `adjacent_find()` 聚合 `<algorithms>` 算法 别名 函数指针 类型 命名空间 类型 别名模板 对齐 Alpha 通道 `AND (&&)` 位运算符 逻辑运算符 匿名函数 `append()` `<array>` 实参 函数 函数模板 算术表达式 `array<>` 数组 字符 索引 初始化 多维 大小 变量 变长 ASCII `as_const()` `asin()` `assign()` `string` `vector<>` `assignable_from<>` 赋值 赋值运算符 拷贝 移动 关联数组 结合性 `at()` `array<>` 序列容器 `string` `vector<>` `atan()` `atan2()` `auto` 缩写 模板 受约束 泛型 lambda 在基于范围的 `for` 中 返回类型 变量类型 `auto*` 自动变量 B `back()` 序列容器 `string` `vector<>` `back_inserter()` `bad_alloc` `bad_cast` `bad_function_call` `bad_optional_access` `bad_typeid` 平衡树 基类 基类 基类指针 基类说明符 `basic_string` `basic_string_view<>` `begin()` `bidirectional_iterator<>` `bidirectional_range<>` 双端序 大端序 二进制加法 二进制字面量 二进制记法 `binary_search()` 绑定 位 `bit_and<>` `bit_not<>` `bit_or<>` 位运算符 与 组合 补码 逻辑 或 移位 异或 `bit_xor<>` 块 `bool` `boolalpha` 布尔值 `boyer_moore_searcher<>` 花括号初始化器 `break` `for` 循环 从 `switch` 中跳出 字节 C C++11 C++14 C++17 C++20 回调函数 调用栈 大写字母 按值捕获 捕获子句 捕获默认值 情况 强制类型转换 C 风格 `const_cast<>` `dynamic_cast<>` 重载 `static_cast<>` 灾难性抵消 `catch` 捕获所有 `cbegin()` `<cctype>` `ceil()` `cend()` `char` `char8_t` `char16_t` `char32_t` 字符数组 字符分类 字符转换 字符字面量 字符 ASCII 转义 表示 源 Unicode `cin` `class` 模板参数 类定义 类图 类模板 约束 类模板实参推导 `clear()` 容器 `set<>` `string` `vector<>` `<cmath>` 代码重复 编码风格 组合逻辑运算符 注释 比较字符串 比较类别 比较运算符 编译器 复杂度要求 组合 复合赋值 复合要求 复合语句 拼接 字符 数字 字符串 概念 定义 `<concepts>` 条件运算符 `conditional_t<>` `const` 函数 对象 重载 参数 指针 指向常量的指针 `const` 与返回 常量 `const_cast<>` `const` 正确性 常量迭代器 约束类模板 受约束模板 构造函数 委托 继承 容器适配器 容器 `continue` 转换 `convertible_to<>` `copy()` `copyable<>` 拷贝并交换 拷贝赋值运算符 拷贝构造函数 `copy_if()` `cos()` `count()` 耦合 `cout` 协方差 崩溃转储 交叉转换 `<cstdlib>` `c_str()` `<cstring>` CTAD D 悬空指针 `data()` `array<>` 序列容器 `string` 数据隐藏 数据成员 十进制数 `decltype(auto)` 深拷贝 默认 构造函数 析构函数 switch case 默认实参值 默认构造函数 `default_initializable<>` 委托构造函数 `delete` 释放 特殊成员函数 `delete[]` 依赖类型 `deque<>` 解引用运算符 派生类 `derived_from<>` `destructible<>` 析构函数 `<deque>` 菱形问题 数字分组 数字 `distanceBetween<>()` `divides<>` 除法 `do`-`while` `domain_error` 不要重复自己 (DRY) `double` 双端队列 双精度 双向链表 向下转换 `drop()` `drop_view` 动态数组 动态绑定 `dynamic_cast<>` 动态内存 动态解析 动态类型 E 早期绑定 `else` `empty()` 封装 `end()` 字节序 `endl` `enum` 枚举 `equality_comparable<>` 相等运算符 `equal_to<>` 相等 等价 `equivalence_relation<>` `erase()` 迭代期间 序列容器 `set<>` `vector<>` 转义序列 `<exception>` 异常 异常安全性 执行策略 `_Exit()` `exp()` `explicit` 显式模板实例化 指数 导出块 导出声明 导出导入声明 导出模块声明 F 直通 字段 `fill()` `filter()` `filter_view` `final` `find()` 算法 `string` `find_end()` `find_first_of()` `find_if()` `find_if_not()` `find_last_of()` 一等函数 先进先出 (FIFO) `float` 浮点 无穷大 字面量 循环控制变量 NaN 数字 类型 `floating_point<>` `floor()` `for` 循环 基于范围的 `for_each()` 格式化 前向声明 `forward_iterator<>` `forward_list<>` 分数 碎片化 自由存储区 友元 类 函数 `front()` `queue<>` 序列容器 `string` `vector<>` `front_inserter()` `function<>` `<functional>` 函数声明 函数定义 函数对象 函数覆盖 函数指针 函数原型 函数 函数签名 函数模板 函数模板特化 G `get()` `unique_ptr<>` `getline()` 获取器 全局模块 全局模块片段 全局命名空间 全局变量 `greater_equal` `greater<>` H 拥有关系 哈希映射 哈希表 `has_value()` 头文件 `<algorithm>` `<array>` `<cctype>` `<cmath>` `<cstddef>` `<cstdlib>` `<cstring>` `<deque>` `<exception>` `<forward_list>` `<functional>` `<iomanip>` `<ios>` `<iostream>` `<iterator>` `<limits>` `<list>` `<map>` `<memory>` `<optional>` `<queue>` `<set>` `<span>` `<stack>` `<stdexcept>` `<string>` `<string_view>` `<utility>` `<vector>` 头文件 另见在线附录 A 堆 `hex` 十六进制字面量 十六进制数 隐藏 隐藏成员 高阶函数 I, J, K `if` `else` 初始化 语句 语句 隐式转换 隐式导入 可导入头文件 导入声明 `#include` 不定循环 `indirect_concept<Iter>` `indirect_binary_predicate<>` 间接运算符 `indirectly_copyable<>` `indirect_strict_weak_order<>` `infinity()` 信息隐藏 继承 继承构造函数 初始化语句 `for` `if` `switch` `initializer_list<>` `inline`。另见在线附录 A 函数 变量 `input_iterator<>` `input_or_output_iterator<>` 输入/输出 输入参数 `input_range<>` `insert()` 序列容器 `set<>` string `inserter()` 实例 `array<>` 类 函数模板 参数列表 `int` 整数除法 整数字面量 整数变量 `integral<>` 集成开发环境 (IDE) 接口 内部分区 `invalid_argument` 失效迭代器 `invocable<>` `<iomanip>` `<ios>` `<iostream>` `iota()` 算法 范围工厂 `iota_view` `isalnum()` `isalpha()` 是关系 `isblank()` `iscntrl()` `isdigit()` `is_eq()` `isgraph()` `is_gt()` `is_gteq()` `is_lt()` `is_lteq()` `islower()` `is_neq()` `is_nothrow_move_assignable_v<>` `isprint()` `ispunct()` `isspace()` `isupper()` `isxdigit()` `<iterator>` 迭代器 容器 单遍 模式 迭代器模式 `iter_difference_t<>` `iter_reference_t<>` `iter_value_t<>` `iter_value_t<Iter>` L Lambda 捕获子句 Lambda 表达式 Lambda 初始化器 `larger<T>()` 后进先出 (LIFO) 迟绑定 `length()` `length_error` `less<>` `less_equal<>` 字典序比较 生命周期 链表 链接器 `list<>` 字面量 二进制 布尔 字符 数字分组 十六进制 整数 八进制 原始字符串 字符串 小端序 区域设置 局部变量 `log()` `log10()` 逻辑 见逻辑运算符 `logical_and<>` `logical_not<>` 逻辑运算符 与 组合 非 或 短路求值 异或 `logical_or<>` `logic_error` `long` `long` `double` `long` `long` 循环 中断 `do`-`while` `for` 不定 概述 基于范围的 `for` 跳过迭代 `while` 小写 `lowest()` `<limits>` 左值 M 魔数 量级 `main()` `make_shared<>()` `make_unique<>()` `T[]` `T` 修饰名 尾数 `map<>` 数学函数 `max<>()` `max()` 算法 `numeric_limits<>` `max_element()` 成员函数 成员初始化列表 成员变量 `<memory>` 内存泄漏 元编程 方法链 方法 `min()` 算法 `numeric_limits<>` `min_element()` `minmax_element()` `minus` 混入 现代 C++ 模块 另见头文件 模块声明 分区 模块片段 模块实现文件 模块接口文件 模块名 模块分区 实现分区 接口分区 模块作用域 模块，全局 模块，全局模块片段 模数 `move()` 移动并交换 移动赋值运算符 移动构造函数 `move_if_noexcept()` 仅移动类型 移动语义 多维数组 多重继承 乘法 `multiplies<>` `multiset<>` `mutable` lambda 表达式 成员函数 相互递归 N 名称冲突 名称冲突 见名称冲突 名称隐藏 名称 命名空间别名 命名空间 窄字符 窄化转换 `negate<>` 非 逻辑 嵌套类 嵌套类模板 嵌套命名空间 嵌套要求 `new[]` 换行符 `noexcept` 非成员运算符函数 非类型模板参数 类模板 函数模板 非数 (NaN) `not_equal_to<>` `npos` 空字符 `nullopt` `nullptr` 数字 另见字面量 二进制 字节序 浮点 十六进制 负数 八进制 数值稳定性 `numeric_limits<>` O 对象 目标文件 面向对象编程 对象切片 见切片 观察者 八进制字面量 八进制数 单遍迭代器 运算符结合性 运算符重载 运算符优先级 运算符 位运算 见位运算符 逻辑运算 见逻辑运算符 `optional<>` 或 位运算符 逻辑运算符 `out_of_range` 输出迭代器 输出参数 溢出 重载 `[]` `++ 和 --` `<<` `&&` 和 `||` 算术运算符 强制类型转换运算符 比较运算符 拷贝赋值 一元运算符 `override` 覆盖 P `pair<>` `par` 并行算法 参数列表 类模板 lambda 表达式 解析 `partition()` `partial_ordering` 按引用传递 按右值引用传递 按值传递 传递数组 多维 指针 指针算术 函数指针 多态类 多态容器 多态 `pop()` `pop_back()` 序列容器 `vector<>` `pop_front()` 后缀递增/递减 `pow()` 优先级 精度 前置条件 `predicate<>` 前缀递增/递减 预处理指令 另见在线附录 A 预处理器 主模块接口文件 `priority_queue<>` `private` 基类说明符 访问说明符 过程式编程 编程风格 `projected<>` `protected` 访问说明符 基类说明符 `public` 访问说明符 基类说明符 纯虚函数 作用域 `push()` `push_back()` 序列容器 `string` `vector<>` `push_front()` Q `queue<>` 快速排序 `quiet_NaN()` R RAII 随机访问容器 随机访问迭代器 `random_access_iterator<>` `random_access_range<>` `range<>` 范围适配器 基于范围的 `for` 循环 范围工厂 范围 `ranges::range<>` 原始字符串字面量 可达性 可读性 递归 递归算法 红黑树 引用 左值 右值 `release()` `unique_ptr<>` `rel_ops` 整数除法后的余数 `remove()` `remove_copy()` `remove_cv_t<>` 移除-擦除 `remove_if()` 重复继承 `replace()` `replace_copy()` `replace_copy_if()` 要求表达式 要求子句 `reserve()` `reset()` `optional<>` `shared_ptr<>` `unique_ptr<>` 资源获取即初始化 见 RAII 重新抛出异常 返回 按值返回 返回类型推导 返回值优化 `reverse()` `reverse_view` `rfind()` `round()` 五法则 零法则 `runtime_error` 右值引用 S `same_as<>` 作用域 `search()` 段错误 语义要求 序列容器 `set<>` 设置器 浅拷贝 `shared_ptr<>` `short` 短路求值 `signaling_NaN()` 签名 `signbit()` 有符号 有符号整数 简单要求 `sin()` 单精度 单向链表 `size()` `array<>` 数组 容器 `set<>` `string` `vector<>` `sizeof` `size_t` 切片 智能指针 `sort()` `sortable<>` 排序 源文件 太空船运算符 见`<=>` `<span>` `span<>` 特化 类 类模板 函数模板 部分 特殊成员函数 `sqrt()` 平方根 栈 `stack<>` 标准库 状态 语句 `static` 变量 成员函数 成员变量 `static_assert` 静态绑定 `static_cast<>` 静态常量 静态成员变量 静态解析 静态类型 静态变量 `std` `<stdexcept>` `stod()` `stof()` `stoi()` `stol()` `stold()` `stoll()` `stoul()` `stoull()` 流 流操纵器 `strict_weak_order<>` `<string>` `string` C 风格 `std::string` 字符串长度 字符串字面量 `string_view` `strong_ordering` `struct` 结构 结构化绑定 子类 见派生类 子模块 子字符串 访问 擦除 查找 插入 替换 包含 减法 超类 见基类 `swap()` `swappable<>` `switch` 语法要求 T `take()` `take_view` `tan()` 模板 类 函数 成员函数 模板实参 模板实参推导 类模板 函数模板 模板元编程 模板参数 非类型 类型 `terminate()` 三元运算符 `this` `thread_local` 三路比较 三路比较运算符 见`<=>` `throw` 异常 重新抛出 `throw()` `tolower()` `top()` `to_string()` `totally_ordered<>` `toupper()` 尾随 requires 子句 `transform()` `transform_view` 树 三角函数 `try` 2 的补码表示 类型别名 类型推导 返回类型 模板实参 `typedef` `typeid()` `type_info` `typename` 依赖类型 模板参数 类型要求 `<type_traits>` 类型特征 U `u8string` `u8string_view` `u16string` `u16string_view` `u32string` `u32string_view` 无约束模板 下溢 `underflow_error` 未处理异常 Unicode Unicode 字符串 统一建模语言 (UML) 统一初始化 `unique_ptr<>` 通用字符集 (UCS) 未命名函数 `unordered_map<>` `unordered_multiset<>` `unordered_set<>` 无符号整数 大写 `using` 更改访问说明符 函数指针 类型别名 继承构造函数 类型别名 `using` 声明 `using` 指令 `using` `enum` 声明 UTF `<utility>` V `value()` `value_or()` `value_type` 变量 变长数组 `vector<>` `view<>` 视图 `virtual` 析构函数 函数 继承 虚函数表 可见性 词汇类型 `void` vtable W `wchar_t` `wcout` `weak_ordering` `weak_ptr<>` `what()` `while` 空白 宽字符 宽字符串 `wstring` X, Y 异或 Z 零初始化
