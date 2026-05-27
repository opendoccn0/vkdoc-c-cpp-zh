# 7. 函数式编程

在过去的几年里，一种编程范式经历了一场复兴，它常被视为面向对象编程的一种对立面。我们所说的就是*函数式编程*。

最早的函数式编程语言之一是 `Lisp`（大写的“LISP”是更古老的拼写方式，因为该语言名称是“LISt Processing（列表处理）”的缩写）。它由美国计算机科学家和认知科学家约翰·麦卡锡于 1958 年在麻省理工学院（MIT）设计。麦卡锡还创造了“人工智能”（AI）这一术语，并将 `Lisp` 用作 AI 应用的编程语言。`Lisp` 基于所谓的 *Lambda 演算*（λ 演算），这是一种由美国数学家阿隆佐·邱奇在 20 世纪 30 年代提出的形式化模型。

## Lambda 演算

要找到一份轻松易懂的 Lambda 演算入门介绍并不容易。许多关于该主题的文章都写得非常学术化，需要具备良好的数学和逻辑知识。我在此不打算解释 Lambda 演算，因为它并非本书的重点。但你在互联网上可以找到无数解释；只需使用你信任的搜索引擎，就能获得成百上千条结果。

Lambda 演算可以被视为最简单、最小的编程语言。它由两部分组成：**一个单一的函数定义模式** 和 **一个单一的变换规则**。这两个组成部分足以创建一个通用模型，用于形式化描述函数式编程语言，如 `LISP`、`Haskell`、`Clojure` 等。

事实上，`Lisp` 是一个计算机编程语言家族。`Lisp` 衍生出了多种方言。例如，任何使用过著名 Emacs 文本编辑器家族成员（如 `GNU Emacs` 或 `X Emacs`）的人，都知道 `Emacs Lisp` 这种方言，它被用作扩展和自动化的脚本语言。

使用 `Lisp` 开发且值得注意的函数式编程语言包括：

- `Scheme`：一种具有静态绑定的 `Lisp` 方言，于 20 世纪 70 年代在麻省理工学院人工智能实验室（AI Lab）开发。
- `Miranda`：第一种获得商业支持的纯惰性函数式语言。
- `Haskell`：一种通用的纯函数式编程语言，以美国逻辑学家和数学家哈斯凯尔·布鲁克斯·柯里命名。
- `Erlang`：由瑞典电信公司爱立信开发，主要专注于构建大规模可扩展和高可靠性的实时软件系统。
- `F#`（发音为 F sharp）：一种多范式编程语言，是微软 .NET 框架的成员。`F#` 的主要范式是函数式编程，但它也允许开发者切换到 .NET 生态系统的命令式/面向对象世界。
- `Clojure`：由 Rich Hickey 创建的 `Lisp` 编程语言的现代方言。`Clojure` 是纯函数式的，运行在 Java 虚拟机和*公共语言运行时*（CLR；微软 .NET 框架的运行时环境）上。

函数式编程语言的使用仍然不如其命令式同类（如面向对象语言）广泛，但它们的普及程度正在增加。例如 `JavaScript` 和 `Scala`，它们诚然都是多范式语言（即它们并非纯函数式）。这两种语言都变得越来越流行，尤其是在 Web 开发中，部分原因在于它们的函数式编程能力。

这足以让我们深入探讨这个主题，探究这种编程风格究竟是怎么回事，并讨论现代 C++ 在这方面提供了什么。

## 什么是函数式编程？

很难找到一个被普遍接受的函数式编程（有时缩写为 FP）定义。人们经常读到，函数式编程是一种整个程序完全由纯函数构建的编程风格。这立即引出一个问题：在这种语境下，“纯函数”是什么意思？我们将在下一节中讨论这个问题。这个定义基本上是正确的：函数式编程的基础是数学意义上的函数。程序通过函数的组合以及函数与函数链的求值来构建。

就像面向对象（参见第 6 章）一样，函数式编程是一种编程范式。这意味着它是一种关于软件构建的思维方式。然而，函数式编程范式也常常通过其被赋予的所有积极特性来定义。这些被认为优于其他编程范式（尤其是面向对象）的特性如下：

- **通过避免（全局）共享可变状态来消除副作用。** 在纯函数式编程中，函数调用没有任何副作用。纯函数的这一重要特性将在下一节“什么是函数？”中详细讨论。
- **不可变数据和对象。** 在纯函数式编程中，所有数据都是*不可变的*，也就是说，一旦创建了数据结构，它就永远不能被更改。相反，如果我们将一个函数应用于一个数据结构，结果会创建一个新的数据结构，它要么是全新的，要么是旧数据结构的变体。一个令人愉快的后果是，不可变数据具有线程安全的巨大优势。
- **函数组合和高阶函数。** 在函数式编程中，函数可以像数据一样被处理。你可以将函数存储在变量中。你可以将函数作为参数传递给其他函数。函数可以作为结果从其他函数返回。函数可以轻松地链式调用。换句话说，函数是该语言的*一等公民*。
- **更好且更简单的并行化。** 并发本质上很困难。软件设计者在多线程环境中必须注意许多事情，而这些事情在只有单个执行线程时通常无需担心。并且在这种程序中查找错误可能非常痛苦。但是，如果函数调用从未产生任何副作用，没有全局状态，并且我们只处理不可变的数据结构，那么使软件可并行化就容易得多。相反，使用命令式语言（如面向对象语言），你需要锁定和同步机制来保护数据不被多个线程同时访问和操作（关于如何在 C++ 中创建不可变类对象，请参见第 9 章中“不可变性的力量”一节）。
- **易于测试。** 如果纯函数具备这里提到的所有积极特性，那么它们也非常容易测试。在测试用例中，无需考虑全局可变状态或其他副作用。

我们将看到，在 C++ 中以函数式风格编程并不能自动完全确保所有这些积极方面。例如，如果我们需要一个不可变数据类型，我们必须以我将在第 9 章中解释的方式来设计它。但现在，让我们更深入地探讨这个主题，并讨论核心问题：在函数式编程中，什么是函数？

### 什么是函数？

在软件开发中，我们会发现许多被称为“函数”的东西。例如，软件应用为用户提供的某些功能也常被称为程序的函数。在 C++ 中，类的方法有时被称为成员函数。计算机程序的子程序通常也被视为函数。毫无疑问，这些例子在广义上也是“函数”，但它们并非函数式编程中所讨论的函数。

当我们在函数式编程中谈论函数时，我们指的是**真正的数学函数**。这意味着我们将函数视为一组输入参数与一组允许的输出参数之间的关系，其中每组输入参数恰好对应一组输出参数。简化为一个简单通用的公式，函数就是像这样的表达式：`y=f(x)`。

这个简单的公式定义了任何函数的基本模式。它表达了 y 的值依赖于且仅依赖于 x 的值。另一个重要点是，对于相同的 x 值，y 的值始终相同！换句话说，函数 `f` 将 x 的任何可能值映射到唯一的一个 y 值。在数学和计算机编程中，这被称为**引用透明性**。

### 引用透明性

在函数式编程中经常被提及的一个关键优势是，纯函数始终是引用透明的。

“引用透明性”一词源于分析哲学，这是对 20 世纪初以来发展起来的某些哲学流派的统称。分析哲学基于一种传统，最初主要使用理想语言（形式逻辑）或通过分析日常使用的自然语言来运作。“引用透明性”这一术语归功于美国哲学家、逻辑学家威拉德·范·奥曼·奎因（1908 – 2000）。

如果一个函数是引用透明的，这意味着无论何时我们用相同的输入值调用该函数，都会得到相同的输出。换句话说，理论上我们可以直接用函数的结果值替换函数调用，而这种替换不会产生任何影响。这使得我们可以将函数像不透明的盒子一样串联起来。

引用透明性直接引出了纯函数的概念。

### 纯函数 vs 非纯函数

清单 7-1 展示了 C++ 中一个纯函数的简单示例。

```
[[nodiscard]] double square(const double value) noexcept {
    return value * value;
};
```

清单 7-1：C++ 中纯函数的一个简单示例

可以很容易地看出，`square()` 的输出值完全取决于传递给函数的参数 `value`，因此用相同的参数 `value` 两次调用 `square()` 每次都会产生相同的结果。我们没有副作用，因为如果这个函数的任何一次调用完成，它不会留下任何可能影响后续 `square()` 调用的“痕迹”。这种完全独立于外部状态、没有副作用、对相同输入产生相同输出且引用透明的函数，被称为**纯函数**。

相比之下，命令式编程范式（如过程式或面向对象编程）并不能保证无副作用，如清单 7-2 中的示例所示。

```
#include <iostream>
class Clazz {
public:
    int functionWithSideEffect(const int value) noexcept {
        return value * value + someKindOfMutualState++;
    }
private:
    int someKindOfMutualState { 0 };
};
int main() {
    Clazz instanceOfClazz { };
    std::cout << instanceOfClazz.functionWithSideEffect(3) << std::endl; // 输出: "9"
    std::cout << instanceOfClazz.functionWithSideEffect(3) << std::endl; // 输出: "10"
    std::cout << instanceOfClazz.functionWithSideEffect(3) << std::endl; // 输出: "11"
    return 0;
}
```

清单 7-2：一个演示类的成员函数可能导致副作用的示例

在这个例子中，每次调用这个名称可疑的成员函数 `Clazz::functionWithSideEffect()` 都会改变类 `Clazz` 实例的内部状态。结果，尽管传递给函数参数的参数始终相同，但每次调用该成员函数都会返回不同的结果。在过程式编程中，通过过程操作全局变量也会产生类似的效果。即使总是用相同的参数调用，也可能产生不同输出的函数被称为**非纯函数**。另一个表明函数是非纯函数的明确标志是，在不使用其返回值的情况下调用它是否有意义。如果你能这样做，那么这个函数必定有某种副作用。

在单线程执行环境中，全局状态可能会引发一些问题和麻烦。但现在想象一下，你有一个多线程执行环境，其中多个线程以非确定性的顺序运行并调用函数。在这样的环境中，全局状态或实例的对象级状态通常是有问题的，可能导致不可预测的行为或微妙的错误。

## 现代 C++ 中的函数式编程

信不信由你，函数式编程一直是 C++ 的一部分！使用这种多范式语言，你始终能够以函数式风格进行编程，即使是用 C++98。我之所以能这么说，是因为自 C++ 诞生以来就存在众所周知的**模板元编程**（TMP）。

### 使用 C++ 模板进行函数式编程

许多 C++ 开发者知道，*模板元编程*是一种技术，编译器在将源代码翻译成目标代码之前，会利用所谓的模板来生成 C++ 源代码。许多程序员可能没有意识到的是，模板元编程实际上就是函数式编程，并且它是*图灵完备*的。

#### 图灵完备性

*图灵完备*这一术语，以著名的英国计算机科学家、数学家、逻辑学家和密码分析家艾伦·图灵（1912 – 1954）的名字命名，通常用于定义什么能使一种语言成为“真正的”编程语言。如果一种编程语言能够解决图灵机理论上可计算的任何可能问题，那么它就被称为图灵完备。*图灵机*是由艾伦·图灵发明的一种抽象理论机器，作为计算的理想化模型。

实际上，没有哪个计算机系统是真正图灵完备的。原因在于，理想的图灵完备性需要无限的内存和无界的递归，而当今的计算机系统无法提供这些条件。因此，一些系统通过模拟无界内存来近似实现图灵完备性，但它们仍受底层硬件的物理限制。

作为证明，我们将仅使用 TMP 计算两个整数的最大公约数（GCD）。两个均不为零的整数的最大公约数是能同时整除这两个给定整数的最大正整数。参见代码清单 7-3。

```
#include <iostream>

template<unsigned int x, unsigned int y>
struct GreatestCommonDivisor {
    static const unsigned int result = GreatestCommonDivisor<y, x % y>::result;
};

template<unsigned int x>
struct GreatestCommonDivisor<x, 0> {
    static const unsigned int result = x;
};

int main() {
    std::cout << "40 和 10 的最大公约数是：" << GreatestCommonDivisor<40, 10>::result
              << "\n366 和 60 的最大公约数是：" << GreatestCommonDivisor<366, 60>::result
              << std::endl;
    return 0;
}
```

代码清单 7-3：使用模板元编程计算最大公约数

这是程序生成的输出：

```
40 和 10 的最大公约数是：10
366 和 60 的最大公约数是：6
```

这种在编译时使用模板计算 GCD 的方式之所以引人注目，是因为它属于真正的函数式编程。所使用的两个类模板完全是无状态的。没有*可变变量*，这意味着一旦变量被初始化，其值就不能改变。在模板实例化过程中，会启动一个递归过程，当第 9-11 行的特化类模板生效时，该过程停止。并且，如前所述，模板元编程具有图灵完备性，这意味着使用这种技术可以在编译时完成任何可设想的计算。

嗯，模板元编程无疑是一个强大的工具，但也有一些缺点。特别是，如果大量使用模板元编程，代码的可读性和可理解性可能会大打折扣。TMP 的语法和惯用法有时并不容易理解。当出现问题时，用户可能会面对冗长且常常令人费解的错误信息，尽管使用 C++20 的概念（参见第 5 章）现在可以大大减少这种情况。当然，广泛使用模板元编程也会增加编译时间。因此，TMP 无疑是设计和开发通用多用途库（一个杰出的例子无疑是 C++ 标准库）的合适方式，但在现代且精心编写的应用程序代码中，只有在需要这种通用编程（例如，为了最小化代码重复）时才应使用它。

自 C++11 起，不再需要仅使用模板元编程来进行编译时计算。借助常量表达式（`constexpr`；参见第 5 章中关于编译时计算的章节），可以轻松地将 GCD 实现为一个普通的递归函数，如代码清单 7-4 所示。

```
constexpr unsigned int greatestCommonDivisor(const unsigned int x,
                                            const unsigned int y) noexcept {
    return y == 0 ? x : greatestCommonDivisor(y, x % y);
}
```

代码清单 7-4：一个可在编译时求值的递归 GCD 函数

顺便提一下，这背后的数学算法被称为*欧几里得算法*，或*欧几里得算法*，以古希腊数学家欧几里得命名。

自 C++17 起，数值算法 `std::gcd()` 已成为 C++ 标准库的一部分（定义在 `<numeric>` 头文件中），因此无需再自行实现。参见代码清单 7-5。

```
#include <numeric>
#include <iostream>
int main() {
    constexpr auto result = std::gcd(40, 10);
    std::cout << result << std::endl;
    return 0;
}
```

代码清单 7-5：使用 `std::gcd()` 计算 GCD 的示例，需要 `<numeric>` 头文件

### 函数式对象（仿函数）

从 C++ 诞生之初就一直可以实现的是定义和使用所谓的*函数式对象*，也简称为*仿函数*（另一个同义词是*函数对象*）。从技术上讲，仿函数或多或少只是一个定义了括号运算符，即 `operator()` 的类。在实例化这些类之后，它们几乎可以像函数一样使用。

根据 `operator()` 是否有零个、一个或两个参数，仿函数分别被称为*生成器*、*一元函数*或*二元函数*。我们先来看一个生成器。

## 生成器

顾名思义，“生成器”这类函数对象用于产生某些东西。参见清单 7-6。

```
class IncreasingNumberGenerator {
public:
    [[nodiscard]] int operator()() noexcept { return number++; }
private:
    int number { 0 };
};
```

**清单 7-6 生成器示例：一个无参调用的函数对象**

其工作原理非常简单：每次调用 `IncreasingNumberGenerator::operator()` 时，成员变量 `number` 的当前值会返回给调用者，并且该成员变量的值会增加 1。下面的使用示例会在标准输出上打印从 0 到 2 的数字序列：

```
int main() {
    IncreasingNumberGenerator numberGenerator { };
    std::cout << numberGenerator() << std::endl;
    std::cout << numberGenerator() << std::endl;
    std::cout << numberGenerator() << std::endl;
    return 0;
}
```

还记得我在第 5 章算法部分引用的 Sean Parent 的话吗：不要使用原始循环！为了用一定数量的递增数值填充 `std::vector<T>`，我们不应该手动编写循环。相反，我们可以使用 `std::generate` 或 `std::ranges::generate`（自 C++20 起），两者都定义在 `<algorithm>` 头文件中。这两个函数模板都会将某个范围内的每个元素赋值为由给定生成器对象生成的值。因此，我们可以编写如清单 7-7 所示简单且可读性强的代码，使用 `IncreasingNumberGenerator` 用递增的数字序列填充一个向量。

```
#include <vector>
#include <algorithm>

using Numbers = std::vector<int>;

int main() {
    const std::size_t AMOUNT_OF_NUMBERS { 100 };
    Numbers numbers(AMOUNT_OF_NUMBERS);
    std::ranges::generate(numbers, IncreasingNumberGenerator());
    // ...现在 'numbers' 包含从 0 到 99 的值...
    return 0;
}
```

**清单 7-7 使用 `std::ranges::generate` 用递增数字序列填充向量**

不难想象，这类函数对象**不**满足纯函数的严格要求。生成器通常具有可变状态，也就是说，当调用 `operator()` 时，这些函数对象通常会产生一些副作用。在我们的例子中，可变状态由名为 `IncreasingNumberGenerator::number` 的私有成员变量表示，该变量在每次调用括号运算符后都会递增。

### `std::iota` (自 C++11 起) 和 `std::ranges::iota_view` (自 C++20 起)

自 C++11 起，`<numeric>` 头文件包含了一个名为 `std::iota()` 的函数模板，其名称来源于编程语言 APL 中的函数符号 ⍳ (Iota)。它不是一个生成器函数对象，但可以用于以优雅的方式用递增的值序列填充容器。自 C++20 起，这个函数模板也被指定为 `constexpr`，因此可以在编译时计算中使用。

因此，前面代码示例中填充向量的那一行也可以写成如下形式：

```
std::iota(begin(numbers), end(numbers), 0);
```

随着自 C++20 起引入的 Ranges 库，还有另一种通过重复递增初始值来生成元素序列的方法：Range 工厂 `std::ranges::iota_view`（定义在 `<ranges>` 头文件中）：

```
auto view = std::ranges::iota_view { 0, 100 };
std::vector<int> numbers(std::begin(view), std::end(view));
// ...现在 'numbers' 包含从 0 到 99 的值...
```

另一个生成器类型函数对象的例子是清单 7-8 中展示的随机数生成器函数对象类模板。这个函数对象封装了基于所谓的梅森旋转算法（定义在 `<random>` 头文件中）初始化并使用伪随机数生成器所需的所有内容。

```
#include <random>
#include <concepts>

template <std::integral NUMTYPE>
class RandomNumberGenerator {
public:
    RandomNumberGenerator() {
        mersenneTwisterEngine.seed(randomDevice());
    }
    [[nodiscard]] NUMTYPE operator()() {
        return distribution(mersenneTwisterEngine);
    }
private:
    std::random_device randomDevice;
    std::uniform_int_distribution<NUMTYPE> distribution;
    std::mt19937_64 mersenneTwisterEngine;
};
```

**清单 7-8 封装伪随机数生成器的生成器函数对象类模板**

清单 7-9 展示了如何使用 `RandomNumberGenerator` 函数对象。

```
#include "RandomGenerator.h"
#include <vector>
#include <algorithm>
#include <iostream>
#include <functional>

using Numbers = std::vector<int>;
const std::size_t AMOUNT_OF_NUMBERS { 100 };

Numbers createVectorFilledWithRandomNumbers() {
    RandomNumberGenerator randomNumberGenerator { };
    Numbers randomNumbers(AMOUNT_OF_NUMBERS);
    std::generate(begin(randomNumbers), end(randomNumbers), std::ref(randomNumberGenerator));
    return randomNumbers;
}

void printNumbersOnStdOut(const Numbers& numbers) {
    for (const auto& number : numbers) {
        std::cout << number << std::endl;
    }
}

int main() {
    auto randomNumbers = createVectorFilledWithRandomNumbers();
    printNumbersOnStdOut(randomNumbers);
    return 0;
}
```

**清单 7-9 用 100 个随机数填充向量**

## 一元函数

接下来，让我们看一个一元函数对象的例子，这是一种括号运算符带有一个参数的函数对象。参见清单 7-10。

```
class ToSquare {
public:
    [[nodiscard]] constexpr int operator()(const int value) const noexcept { return value * value; }
};
```

**清单 7-10 一元函数对象示例**

顾名思义，这个函数对象会对传递给括号运算符的值进行平方运算。但这并非总是如此，因为一元函数对象也可以拥有私有成员变量，从而具有可变状态。对全局变量的读写访问也是可能的（……尽管这在当今不应是常态）。

有了 `ToSquare` 函数对象，我们现在可以扩展前面的示例，并将其应用于包含递增整数序列的向量。参见清单 7-11。

```
#include <vector>
#include <algorithm>

using Numbers = std::vector<int>;

int main() {
    const std::size_t AMOUNT_OF_NUMBERS { 100 };
    Numbers numbers(AMOUNT_OF_NUMBERS);
    std::generate(begin(numbers), end(numbers), IncreasingNumberGenerator());
    std::transform(begin(numbers), end(numbers), begin(numbers), ToSquare());
    // ...待续...
    return 0;
}
```

**清单 7-11 向量中所有 100 个数字被平方**

所使用的算法 `std::transform`（定义在 `<algorithm>` 头文件中）会将给定的函数或函数对象应用于一个范围（由前两个参数定义），并将结果存储到另一个范围（由第三个参数定义）中。在我们的例子中，这两个范围是相同的。

## 谓词

*谓词*是一种特殊的函数对象。如果一元函数对象只有一个参数，并且返回布尔值以指示某项测试的 `true` 或 `false` 结果，则称其为*一元谓词*，如清单 7-12 所示。

```
class IsAnOddNumber {
public:
    [[nodiscard]] constexpr bool operator()(const int value) const noexcept {
        return (value % 2) != 0;
    }
};
```

**清单 7-12 谓词示例**

现在，我们可以使用 `std::erase_if` 算法将此谓词应用于数字序列，以删除所有奇数。请参见清单 7-13。

```
#include <vector>
#include <algorithm>

// ...
using Numbers = std::vector<int>;

int main() {
    const std::size_t AMOUNT_OF_NUMBERS = 100;
    Numbers numbers(AMOUNT_OF_NUMBERS);
    std::generate(begin(numbers), end(numbers), IncreasingNumberGenerator());
    std::transform(begin(numbers), end(numbers), begin(numbers), ToSquare());
    std::erase_if(numbers, IsAnOddNumber());
    // ...
    return 0;
}
```

**清单 7-13 使用 `std::erase_if` 从向量中删除所有奇数**

> **注意**：除非你使用的是 C++20 语言标准，否则你需要应用 Erase-Remove 惯用法来从向量中删除奇数，这在第 3 章“构建抽象有时很困难”一节的边栏中已有解释。

为了以更灵活和通用的方式使用函数对象，通常将其实现为类模板。因此，我们可以将一元函数对象 `IsAnOddNumber` 重构为类模板，使其能够用于所有整数类型，例如 `short`、`int`、`unsigned int`、`uint64_t` 等。使用新的 C++20 概念可以轻松实现这一点，如清单 7-14 所示。

```
#include <concepts>

template <std::integral T>
class IsAnOddNumber {
public:
    [[nodiscard]] constexpr bool operator()(const T value) const noexcept {
        return (value % 2) != 0;
    }
};
```

**清单 7-14 确保模板参数为整数数据类型**

在 `main()` 函数体内使用谓词的位置（即调用 `std::erase_if` 函数的地方）现在需要稍作调整：

```
// ...
std::erase_if(numbers, IsAnOddNumber<int>());
// ...
```

如果我们不小心将 `IsAnOddNumber` 模板用于非整数数据类型（例如 `double`），编译器将生成有意义的错误消息。

清单 7-15 展示了完整的示例，并使用 `std::for_each` 和 `PrintOnStdOut` 函数对象将向量内容输出到 `stdout`。

```
#include <vector>
#include <algorithm>
#include <iostream>
#include <concepts>

class IncreasingNumberGenerator {
public:
    [[nodiscard]] int operator()() noexcept { return number++; }
private:
    int number { 0 };
};

class ToSquare {
public:
    [[nodiscard]] constexpr int operator()(const int value) const noexcept {
        return value * value;
    }
};

template <std::integral T>
class IsAnOddNumber {
public:
    [[nodiscard]] constexpr bool operator()(const T value) const noexcept {
        return (value % 2) != 0;
    }
};

class PrintOnStdOut {
public:
    void operator()(const auto& printable) const {
        std::cout << printable << std::endl;
    }
};

using Numbers = std::vector<int>;

int main() {
    const std::size_t AMOUNT_OF_NUMBERS = 100;
    Numbers numbers(AMOUNT_OF_NUMBERS);
    std::generate(begin(numbers), end(numbers), IncreasingNumberGenerator());
    std::transform(begin(numbers), end(numbers), begin(numbers), ToSquare());
    std::erase_if(numbers, IsAnOddNumber<int>());
    std::for_each(cbegin(numbers), cend(numbers), PrintOnStdOut());
    return 0;
}
```

**清单 7-15 包含所有三种函数对象类型的完整代码示例**

我在此处再次完整展示该示例的原因是我们将在本章后面部分对其进行改进。

最后但同样重要的是，让我们结束关于函数对象的这一节，并看看二元函数对象。

## 二元函数对象

如前所述，二元函数对象是一种类似函数的对象，它接受两个参数。如果这样的函数对象对其两个参数进行操作以执行某些计算（例如加法）并返回该操作的结果，则称为*二元运算符*。如果这样的函数对象通过某项测试返回布尔值，如清单 7-16 所示，则称为*二元谓词*。

```
class IsGreaterOrEqual {
public:
    [[nodiscard]] bool operator()(const auto& value1, const auto& value2) const noexcept {
        return value1 >= value2;
    }
};
```

**清单 7-16 一个比较两个参数的二元谓词示例**

> **注意**：在 C++11 之前，根据函数对象参数的数量，从模板 `std::unary_function` 和 `std::binary_function`（均在 `<functional>` 头文件中定义）派生函数对象是一种良好实践。这些模板在 C++11 中已被标记为弃用，并从 C++17 起已从标准库中移除。

## 绑定器与函数包装器

C++ 函数式编程的下一步发展，源于 2005 年发布的《C++ 技术报告 1》（TR 1）草案，该草案的正式名称为标准 ISO/IEC TR 19768:2007《C++ 库扩展》。TR 1 规定了 C++ 标准库的一系列扩展，其中包含函数式编程的扩展。这份技术报告是后来 C++11 标准的库扩展提案，事实上，13 个提案库中有 12 个（经过细微修改）最终被纳入 2011 年发布的新语言标准。

在函数式编程方面，TR 1 引入了两个函数模板 `std::bind` 和 `std::function`，它们定义在 `<functional>` 库头文件中。

函数模板 `std::bind` 是一个用于函数及其参数的绑定器包装器。你可以获取一个函数（或函数指针、函数对象），并将实际值“绑定”到该函数的一个或全部参数上。换句话说，你可以从现有函数或函数对象中创建新的类函数对象。让我们从一个简单的例子开始，如清单 7-17 所示。

```
#include <iostream>
#include <functional>
[[nodiscard]] constexpr double multiply(const double multiplicand,
                                        const double multiplier) noexcept {
    return multiplicand * multiplier;
}
int main() {
    const auto result1 = multiply(10.0, 5.0);
    auto boundMultiplyFunctor = std::bind(multiply, 10.0, 5.0);
    const auto result2 = boundMultiplyFunctor();
    std::cout << "result1 = " << result1 << ", result2 = " << result2 << std::endl;
    return 0;
}
清单 7-17
使用 std::bind 包装 multiply() 二元函数
```

在这个例子中，`multiply()` 函数与两个浮点数常量（`10.0` 和 `5.0`）一起，使用 `std::bind` 进行了包装。这些数字常量代表绑定到两个函数参数 `multiplicand` 和 `multiplier` 的实际参数。结果，我们得到了一个新的类函数对象，存储在 `boundMultiplyFunctor` 变量中。然后可以像普通函数对象一样，使用括号运算符调用它。

也许你会想，这很好，但我不明白。它的目的是什么？绑定器函数模板的实际好处是什么？

实际上，`std::bind` 实现了编程中所谓的`部分应用`（或`部分函数应用`）。部分应用是一个过程，其中只有一部分函数参数被绑定到值或变量，而另一部分尚未绑定。未绑定的参数用占位符 `_1`、`_2`、`_3` 等替换，这些占位符定义在命名空间 `std::placeholders` 中。参见清单 7-18。

```
#include <iostream>
#include <functional>
[[nodiscard]] constexpr double multiply(const double multiplicand,
                                        const double multiplier) noexcept {
    return multiplicand * multiplier;
}
int main() {
    using namespace std::placeholders;
    auto multiplyWith10 = std::bind(multiply, _1, 10.0);
    std::cout << "result = " << multiplyWith10(5.0) << std::endl;
    return 0;
}
清单 7-18
部分函数应用示例
```

在这个例子中，`multiply()` 函数的第二个参数被绑定到浮点数常量 `10.0`，但第一个参数被绑定到一个占位符。这个类函数对象（即 `std::bind()` 的返回值）存储在 `multiplyWith10` 变量中。现在，这个变量可以像函数一样使用，但我们只需要传递一个参数：要乘以 `10.0` 的值。

部分函数应用是一种适配技术，它允许我们在各种情况下使用函数或函数对象——当我们需要的功能时，但只能提供部分参数。此外，借助占位符，函数参数的顺序可以调整为客户端代码所期望的顺序。例如，可以通过以下方式将 `multiplicand` 和 `multiplier` 在参数列表中的位置互换，映射到一个新的类函数对象：

```
auto multiplyWithExchangedParameterPosition = std::bind(multiply, _2, _1);
```

在我们的 `multiply()` 函数例子中，这显然毫无意义（记住乘法的交换律），因为新的函数对象会产生与原始 `multiply()` 函数相同的结果。然而，在其他情况下，调整参数顺序可以提高函数的可用性。部分函数应用是接口适配的一种工具。

顺便提一下，特别是当函数作为返回参数时，使用关键字 `auto` 的自动类型推导（参见第 5 章“自动类型推导”一节）能提供宝贵的服务，因为如果我们检查 GCC 编译器从 `std::bind()` 调用返回的类型，它是一个以下复杂类型的对象：

```
std::_Bind_helper<void(*)(double, double), const double&, const _Placeholder<1>&>::type
```

很可怕，不是吗？在源代码中显式写出这样的类型不仅没什么帮助，而且代码的可读性也会大打折扣。多亏了关键字 `auto`，我们无需显式定义这些类型。但在那些极少数必须这样做的情况下，类模板 `std::function` 就派上了用场，它是一个通用的多态函数包装器。这个模板可以包装任意可调用对象（普通函数、函数对象、函数指针等），并管理用于存储该对象的内存。例如，要将我们的乘法函数 `multiply()` 包装到 `std::function` 对象中，代码如下：

```
std::function<double(double, double)> multiplyFunc = multiply;
auto result = multiplyFunc(10.0, 5.0);
```

现在我们已经讨论了 `std::bind`、`std::function` 以及部分应用技术，我可能要告诉你一个令人失望的消息：自 C++11 引入 lambda 表达式以来，C++ 标准库中的这些模板内容大多已很少需要了。

## Lambda 表达式

随着 C++11 的到来，该语言引入了一项值得关注的新特性：lambda 表达式！它们还有其他常用术语，如 `lambda 函数`、`函数字面量`，或简称为 `lambda`。有时它们也被称为 `闭包`，这实际上是函数式编程中的一个通用术语，但顺便提一句，这种叫法也并不完全准确。

### 闭包

在命令式编程语言中，我们习惯于这样一个事实：当程序执行离开变量定义的作用域时，该变量便不再可用。例如，如果一个函数执行完毕并返回其调用者，该函数的所有局部变量都会从调用栈中移除，并从内存中删除。

另一方面，在函数式编程中，我们可以构建一个 `闭包`，它是一个具有持久局部变量作用域的函数对象。换句话说，闭包允许将一个作用域及其部分或全部局部变量绑定到一个函数上，并且只要该函数存在，这个作用域对象就会持续存在。

在 C++ 中，由于 lambda 引入器中的捕获列表，可以借助 lambda 表达式创建此类闭包。闭包与 lambda 表达式并不相同，就像面向对象中的对象（实例）与其类不同一样。

lambda 表达式的特殊之处在于，它们通常以内联方式实现，即在应用它们的位置直接实现。这有时可以提高代码的可读性，并且编译器可以更高效地应用其优化策略。当然，lambda 函数也可以作为数据处理，例如，存储在变量中，或作为函数参数传递给所谓的`高阶函数`（参见下一节关于此主题的内容）。

lambda 表达式的基本结构如下所示：

```
[捕获列表] (参数列表) -> 返回类型声明 { lambda 体 }
```

由于本书并非 C++ 语言入门教程，我不会在此解释 lambda 表达式的所有基础知识。即使你是第一次看到这样的结构，也应该相对清楚：返回类型、参数列表和 lambda 体与普通函数几乎相同。乍一看可能不寻常的有两件事。例如，lambda 表达式没有像普通函数或函数对象那样的名称。这就是为什么在这种语境下会提到`匿名函数`。另一个引人注目的是开头的方括号，它也被称为 `lambda 引入器`。顾名思义，lambda 引入器标志着 lambda 表达式的开始。此外，引入器还可选地包含一个所谓的 `捕获列表`。

这个捕获列表之所以如此重要，是因为它列出了所有来自外部作用域、应在 lambda 体内可用的变量，以及它们应该按值（复制）还是按引用捕获。换句话说，这些就是 lambda 表达式的闭包。

一个 lambda 表达式的示例如下定义：

```
[](const double multiplicand, const double multiplier) { return multiplicand * multiplier; }
```

这就是上一节中我们熟悉的乘法函数，以 lambda 形式呈现。引入器有一个空的捕获列表，这意味着没有使用周围作用域中的任何内容。这里也没有指定返回类型，因为编译器可以轻松推导出来。

通过将 lambda 表达式赋值给一个变量，会创建一个相应的运行时对象，即所谓的闭包。实际情况确实如此：编译器会从 lambda 表达式生成一个未指定类型的仿函数类，该仿函数类在运行时被实例化并赋值给变量。捕获列表中的捕获项会被转换为仿函数对象的构造函数参数和成员变量。lambda 参数列表中的参数则被转换为仿函数括号运算符（`operator()`）的参数。参见清单 7-19。

```
#include <iostream>
int main() {
    auto multiply = [](const double multiplicand, const double multiplier) {
        return multiplicand * multiplier;
    };
    std::cout << multiply(10.0, 50.0) << std::endl;
    return 0;
}
清单 7-19
使用 Lambda 表达式计算两个双精度数的乘积
```

然而，整个过程可以更简短，因为 lambda 表达式可以在其定义处直接调用，只需在 lambda 体后面附加带参数的括号即可。参见清单 7-20。

```
int main() {
    std::cout <<
        [](const double multiplicand, const double multiplier) {
            return multiplicand * multiplier;
        }(50.0, 10.0) << std::endl;
    return 0;
}
清单 7-20
一步完成 Lambda 表达式的定义与调用
```

当然，前面的例子仅用于演示，因为以这种风格使用 lambda 毫无意义。清单 7-21 中的示例使用了两个 lambda 表达式。一个被名为 `std::transform` 的算法使用，用于将名为 `quote` 的字符串向量中的单词用尖括号括起来，并存储到另一个名为 `result` 的向量中。另一个 lambda 表达式被 `std::for_each` 使用，用于将 `result` 的内容输出到标准输出。

```
#include <iostream>
#include <vector>
#include <algorithm>
#include <iterator>
int main() {
    std::vector<std::string> quote { "That's", "one", "small", "step", "for", "a", "man,", "one", "giant", "leap", "for", "mankind." };
    std::vector<std::string> result;
    std::transform(begin(quote), end(quote), back_inserter(result),
        [](const std::string& word) { return "<" + word + ">"; });
    std::for_each(begin(result), end(result),
        [](const std::string& word) { std::cout << word << " "; });
    return 0;
}
清单 7-21
将列表中的每个单词放入尖括号
```

这个小程序的输出如下：

### 泛型 Lambda 表达式 (C++14)

在 C++14 中，lambda 表达式得到了进一步的改进。从 C++14 开始，可以使用 `auto`（参见第 5 章关于自动类型推导的部分）作为函数或 lambda 的返回类型。换句话说，编译器将推导出类型。这样的 lambda 表达式被称为 `泛型 lambda 表达式`。

清单 7-22 展示了一个示例。

```
#include <iostream>
#include <complex>
int main() {
    auto square = [](const auto& value) noexcept { return value * value; };
    const auto result1 = square(12.56);
    const auto result2 = square(25u);
    const auto result3 = square(-6);
    const auto result4 = square(std::complex<double>(4.0, 2.5));
    std::cout << "result1 is " << result1 << "\n";
    std::cout << "result2 is " << result2 << "\n";
    std::cout << "result3 is " << result3 << "\n";
    std::cout << "result4 is " << result4 << std::endl;
    return 0;
}
清单 7-22
对多种数据类型的值应用泛型 Lambda 表达式
```

参数类型以及结果类型会根据具体参数（字面量）的类型在函数编译时自动推导（在前面的例子中，分别是 `double`、`unsigned int`、`int` 和类型为 `std::complex<T>` 的复数）。泛型 lambda 在与标准库算法交互时极其有用，因为它们具有普遍适用性。

### Lambda 模板（C++20）

继 C++14 之后发布的 C++17 语言标准扩展了 C++ lambda 表达式的功能。例如，从 C++17 开始，可以在编译时对 lambda 表达式求值，即所谓的 *constexpr lambda*。新的 C++20 标准还提供了进一步的改进，主要是针对 lambda 表达式更便捷的使用方式以及允许一些高级用例的小幅优化。

然而，C++20 中关于 lambda 表达式的一个新增功能尤其值得注意：`lambda` `模板`！

也许你现在有点惊讶，并问自己，等等！我们从 C++14 开始就有了泛型 lambda。这实际上有点像模板。我们现在还需要 lambda 模板做什么？

让我们比较两个用于乘法的 lambda 表达式，一个实现为泛型 lambda（C++14），另一个实现为模板 lambda（C++20）：

```cpp
auto multiply1 = [](const auto multiplicand, const auto multiplier) {
return multiplicand * multiplier;
};
auto multiply2 = [](const T multiplicand, const T multiplier) {
return multiplicand * multiplier;
};
```

如果你对两个参数都使用相同的类型来调用它们，你不会注意到任何区别：

```cpp
auto result1 = multiply1(10, 20);
auto result2 = multiply2(10, 20);
```

在这两种情况下，接收结果的变量中都会存储值 `200`。但是，如果我们用不同类型的参数调用这两个变体，例如，`multiplicand` 是 `int` 类型，而 `multiplier` 是 `bool` 类型，会发生什么？

```cpp
auto result3 = multiply1(10, true);
auto result4 = multiply2(10, true);
```

在这种情况下，编译器也能毫无怨言地翻译泛型模板 `multiply1`。（顺便说一句，`result3` 的结果是 `10`，因为编译器将 `true` 扩展为 `int` [*整型提升*]，其值为 `1`。）然而，对于 lambda 模板 `multiply2` 的实例化，我们会得到一个编译器错误；例如，类似这样的错误：

```
error: deduced conflicting types for parameter 'T' ('int' and 'bool')
```

使用 lambda 模板，开发者无法防止意外的错误实例化或误用 lambda。此外，C++20 的 `概念`（参见第 5 章中“概念：模板参数的要求”一节）当然可以用来对 lambda 的模板参数执行编译时验证。请参见清单 7-23。

```cpp
#include 
#include 
#include 
template 
concept Number = std::integral || std::floating_point;
int main() {
auto add = []  (const T addend1, const T addend2) {
return addend1 + addend2;
};
const std::string string1 { "Hello" };
const std::string string2 { "World" };
auto result1 = add(10, 20);                 // OK
auto result2 = add('x', 'y');                  // OK
auto result3 = add(10.0, 20.0);          // OK
auto result4 = add(string1, string2); // 编译器错误：约束未满足！
std::cout << result1 << ", " << result2 << ", " << result3 << std::endl;
return 0;
}
```
清单 7-23
Lambda 模板也可以使用 C++20 概念配备约束

在这个例子中，lambda 模板只允许用于数值数据类型（`int`、`float`、`double`……）。尽管存在一个名为 `std::string::operator+` 的运算符允许连接两个字符串，但 `Number<T>` 概念禁止了 lambda 模板的实例化。

## 高阶函数

函数式编程中的一个核心概念是所谓的 `高阶函数`。它们是一等函数的对应物。高阶函数是一个接受一个或多个其他函数作为参数，或者可以返回一个函数作为结果的函数。在 C++ 中，任何可调用对象——例如，`std::function` 包装器的实例、函数指针、由 lambda 表达式创建的闭包、手工制作的仿函数，以及任何实现了 `operator()` 的对象——都可以作为参数传递给高阶函数。

我们可以将这部分介绍保持得相对简短，因为我们已经见过并使用过几个高阶函数。C++ 标准库中的许多算法（参见第 5 章中关于算法的部分）都属于这类函数。根据其用途，它们接受一元运算符、一元谓词或二元谓词，并将其应用于容器或容器中元素的子范围。

当然，尽管 `<algorithm>` 和 `<numeric>` 头文件为不同目的提供了全面的、功能强大的高阶函数选择，但你也可以自己实现高阶函数或高阶函数模板。请参见清单 7-24。

```cpp
#include 
#include 
#include 
template
void myForEach(const CONTAINERTYPE& container, UNARYFUNCTIONTYPE unaryFunction) {
for (const auto& element : container) {
unaryFunction(element);
}
}
template
void myTransform(CONTAINERTYPE& container, UNARYOPERATIONTYPE unaryOperator) {
for (auto& element : container) {
element = unaryOperator(element);
}
}
template
class ToSquare {
public:
NUMBERTYPE operator()(const NUMBERTYPE& number) const noexcept {
return number * number;
}
};
template
void printOnStdOut(const TYPE& thing) {
std::cout  numbers { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
myTransform(numbers, ToSquare());
std::function printNumberOnStdOut = printOnStdOut;
myForEach(numbers, printNumberOnStdOut);
return 0;
}
```
清单 7-24
自制高阶函数示例

在这个例子中，我们自制的两个高阶函数模板 `myTransform()` 和 `myForEach()` 仅适用于整个容器，因为与标准库算法不同，它们没有迭代器接口。然而，关键在于，开发者可以提供 C++ 标准库中不存在的自定义高阶函数。

现在，我们将更详细地研究其中三个高阶函数，因为它们在函数式编程中扮演着重要角色。

### Map、Filter 和 Reduce

每一种严肃的函数式编程语言都必须至少提供三个有用的高阶函数：`map`、`filter` 和 `reduce`（也称为 `fold`）。即使根据编程语言的不同，它们的名称可能不同，你也能在 Haskell、Erlang、Clojure、JavaScript、Scala 以及许多其他具有函数式编程能力的语言中找到这个“三驾马车”。因此，我们可以合理地断言，这三个高阶函数构成了一种非常常见的函数式编程设计模式。

因此，你几乎不会惊讶于这些高阶函数也包含在 C++ 标准库中。而且，也许你也不会惊讶于我们已经使用过其中一些函数。

在接下来的章节中，让我们逐一看看这些函数。

#### Map

Map 可能是这三个函数中最容易理解的。借助这个高阶函数，我们可以将一个运算符函数应用于列表中的每一个元素。在 C++ 中，这个函数由标准库算法 `std::transform`（定义在 `<algorithm>` 头文件中）提供，你在之前的一些代码示例中已经见过它。

#### Filter

过滤器同样非常简单。顾名思义，这个高阶函数接收一个谓词（参见本章前面关于谓词的章节）和一个列表，并从列表中移除任何不满足谓词条件的元素。在 C++ 中，这个函数由标准库算法 `std::remove_if`（定义在 `<algorithm>` 头文件中）提供，你在之前的一些代码示例中已经见过它。

不过，这里还有一个关于 `std::remove_if` 过滤器的很好的例子。如果你患有一种名为“回文恐惧症”的疾病（这是对回文非理性恐惧的幽默说法），你可以从单词列表中过滤掉回文，如清单 7-25 所示。

```cpp
#include 
#include 
#include 
#include 
class IsPalindrome {
public:
bool operator()(const std::string& word) const {
const auto middleOfWord = begin(word) + word.size() / 2;
return std::equal(begin(word), middleOfWord, rbegin(word));
}
};
int main() {
std::vector someWords { "dad", "hello", "radar", "vector", "deleveled", "foo", "bar", "racecar", "ROTOR", "", "C++", "aibohphobia" };
someWords.erase(std::remove_if(begin(someWords), end(someWords), IsPalindrome()),
end(someWords));
std::for_each(begin(someWords), end(someWords), [](const auto& word) {
std::cout << word << ",";
});
return 0;
}
```
清单 7-25
从单词向量中移除所有回文

该程序的输出如下：

```
hello,vector,foo,bar,C++,
```

#### 归约（折叠）

归约（也称为折叠、压缩或聚合）是三个高阶函数中最强大的一个，初看可能有点难以理解。归约（折叠）是一个高阶函数，通过将二元运算符应用于值列表来获得单个结果值。在 C++ 中，这个函数由标准库算法 `std::accumulate`（定义在 `<numeric>` 头文件中）提供。有人说 `std::accumulate` 是标准库中最强大的算法。

从一个简单的例子开始，你可以轻松地获得向量中所有整数的和，如清单 7-26 所示。

```cpp
#include 
#include 
#include 
int main() {
std::vector numbers { 12, 45, -102, 33, 78, -8, 100, 2017, -110 };
const int sum = std::accumulate(begin(numbers), end(numbers), 0);
std::cout << "The sum is: " << sum << std::endl;
return 0;
}
```
清单 7-26
使用 `std::accumulate` 计算向量中所有值的和

我们使用的 `std::accumulate` 版本不期望在参数列表中显式指定二元运算符。使用此版本的函数，将计算所有值的总和。当然，你也可以提供自己的二元运算符，例如通过清单 7-27 中的 lambda 表达式。

```cpp
int main() {
std::vector numbers { 12, 45, -102, 33, 78, -8, 100, 2017, -110 };
const int maxValue = std::accumulate(begin(numbers), end(numbers), 0,
[](const int value1, const int value2) {
return value1 > value2 ? value1 : value2;
});
std::cout << "The highest number is: " << maxValue << std::endl;
return 0;
}
```
清单 7-27
使用 `std::accumulate` 查找向量中的最大值

#### 左折叠与右折叠

函数式编程通常区分折叠元素列表的两种方式：`左折叠` 和 `右折叠`。

如果我们结合第一个元素与递归结合其余元素的结果，这称为右折叠。相反，如果我们结合递归结合除最后一个元素之外的所有元素的结果与最后一个元素，此操作称为左折叠。

例如，如果我们取一个值列表，要用 `+` 运算符折叠成总和，那么左折叠操作的括号如下：`((A + B) + C) + D`。相反，对于右折叠，括号的设置如下：`A + (B + (C + D))`。在简单的结合性 `+` 运算的情况下，无论是左折叠还是右折叠，结果都不会改变。但在非结合性二元函数的情况下，元素组合的顺序可能会影响最终结果的值。

在 C++ 中，我们也可以区分左折叠和右折叠。如果我们使用带有普通迭代器的 `std::accumulate`，我们得到的是左折叠：

```
std::accumulate(begin, end, init_value, binary_operator)
```

相反，如果我们使用带有反向迭代器的 `std::accumulate`，我们得到的是右折叠：

```
std::accumulate(rbegin, rend, init_value, binary_operator)
```

#### C++17 中的折叠表达式

从 C++17 开始，该语言获得了一个有趣的新特性，称为 `折叠表达式`。折叠表达式是作为所谓的 `可变参数模板`（自 C++11 起可用）实现的；也就是说，作为可以以类型安全的方式接受可变数量参数的模板。这个任意数量的参数保存在所谓的 `参数包` 中。

C++17 新增的功能是能够直接借助二元运算符来归约参数包，即执行折叠。C++17 折叠表达式的一般语法如下：

```
( ... operator parampack )                     // 左折叠
( parampack operator ... )                     // 右折叠
( initvalue operator ... operator parampack )  // 带初始值的左折叠
( parampack operator ... operator initvalue )  // 带初始值的右折叠
```

清单 7-28 展示了一个例子，一个带有 `init` 值的左折叠。

```cpp
#include 
template
int subtractFold(int minuend, PACK... subtrahends) {
return (minuend - ... - subtrahends);
}
int main() {
const int result = subtractFold(1000, 55, 12, 333, 1, 12);
std::cout << "The result is: " << result << std::endl;
return 0;
}
```
清单 7-28
左折叠示例

请注意，由于 `operator-` 缺乏结合性，在这种情况下不能使用右折叠。折叠表达式支持 32 个运算符，包括逻辑运算符，如 `==`、`&&` 和 `||`。

清单 7-29 展示了另一个例子，它测试参数包是否包含至少一个偶数。

```cpp
#include 
template 
bool containsEvenValue(const TYPE&... argument) {
return ((argument % 2 == 0) || ...);
}
int main() {
const bool result1 = containsEvenValue(10, 7, 11, 9, 33, 14);
const bool result2 = containsEvenValue(17, 7, 11, 9, 33, 29);
std::cout << std::boolalpha;
std::cout << "result1 is " << result1 << "\n";
std::cout << "result2 is " << result2 << std::endl;
return 0;
}
```
清单 7-29
检查参数包是否包含偶数值

该程序的输出如下：

```
result1 is true
result2 is false
```

## 使用范围适配器进行管道化操作（C++20）

喜欢使用 UNIX 或 Linux 操作系统的人，尤其强调在这些系统上执行任务的一种特别便捷高效的方式：使用 Shell 编程。基本上，UNIX/Linux Shell 是一种基于命令行的人机交互界面。UNIX/Linux 操作系统提供了多种基于文本的 Shell，例如 Bash（Bourne Again Shell 的缩写）、Korn Shell 和 Z Shell。

借助这些 Shell 能够非常优雅且高效地执行复杂任务的原因之一，就是管道化的可能性。有些人认为，管道化概念于 1972 年引入，是 UNIX 历史上最重要的创新之一，或许仅次于正则表达式。基本上，管道是一种消息传递模式，描述了一个处理元素的链条。在 Shell 中，管道是一组进程（通常是小程序），通过它们的标准流链接在一起，使得每个进程的输出文本（`stdout`）直接作为输入（`stdin`）传递给下一个进程。

举个例子，假设我们有一个名为 `customers.txt` 的文本文件，其中逐行列出了数百个客户姓名，每个姓名前面都有一个日期，如下所示（节选）：

```
2020-11-05,Stephan Roth
2020-11-22,John Doe
2020-10-15,Mark Powers
[...]
```

在 Bash 命令行中，我们执行以下命令序列：

```
$ cat customers.txt | sort -r > customers2.txt
```

这里会发生什么？首先，`cat` 命令（“concatenate” 的缩写）将文本文件 `customers.txt` 的内容输出到 `stdout`。这个输出流借助管道操作符（竖线：`|`）被重定向，并作为程序 `sort` 的输入流。`sort` 命令用于对文本文件中的行进行排序。在我们的例子中，我们通过命令行选项 `-r` 指定了排序顺序应为逆序。这里使用的是升序排序，而非降序排序。`sort` 命令的输出流再次被重定向，因为我们不想在屏幕上看到它的输出。相反，它应该被写入到一个新的文本文件中。大于号 `>` 告诉 Shell 将 `sort` 的输出重定向到 `customers2.txt` 文件。

在第 5 章中，我简要介绍了新的 C++20 Ranges 库。然而，我忽略了那里的一些新特性：范围适配器以及使用管道操作符进行链式调用！就像你可以在 UNIX Shell 中使用管道将命令链接在一起一样，这在 C++20 范围适配器中也是可行的。

你还记得清单 5-26 中的以下小代码示例（节选）吗？它在清单 7-30 中再次展示。

```
#include 
#include 
#include 
std::vector integers = { 2, 5, 8, 22, 45, 67, 99 };
auto view = std::views::reverse(integers); // 不会改变 'integers'
清单 7-30
来自清单 5-26 的代码片段
```

回想一下，视图是惰性求值的，即无论它应用何种变换，视图都会在有人请求元素的那一刻才执行。并且作为范围适配器，它不会修改底层范围，在我们的例子中就是名为 `integers` 的 vector。

由于它们作为适配器的特性，视图可以很容易地进行链式调用。我们现在通过添加更多视图和一些 lambda 表达式来扩展这个示例；参见清单 7-31。

```
#include  // 需要 std::ranges::for_each
#include 
#include 
#include 
int main() {
std::vector integers = { 2, 5, 8, 22, 45, 67, 99 };
auto isOdd = [] (const int value) { return value % 2 != 0; };
auto square = [] (const int value) { return value * value; };
auto printOnStdOut = [] (const int value) { std::cout << value << '\n'; };
auto view = std::views::transform(std::views::reverse(std::views::filter(integers, isOdd)),
square);
std::ranges::for_each(view, printOnStdOut);
return 0;
}
清单 7-31
链式调用范围适配器
```

程序的输出如下：

```

```

嗯，从整洁代码开发者的角度来看，这个代码示例仍然有一个不雅观的缺陷：用于创建视图的嵌套范围适配器。这只是一行代码，但乍一看很难理解这里发生了什么。想想在真实的软件应用中，嵌套的范围适配器可能会比这个相对简单的例子复杂得多。

这就是新的 C++20 管道操作符发挥作用的地方。它是“语法糖”^(⁶)，可用于更轻松地进行函数链式调用。创建 `view` 视图的那行代码也可以写成如下形式：

```
auto view = integers | std::views::filter(isOdd) | std::views::reverse |
std::views::transform(square);
```

这非常方便，不是吗？这看起来很像我们在本节开头看到的在 UNIX Shell 中构建管道的方式。你可以从左到右阅读这个表达式，轻松理解视图是如何组成的。得益于视图的强大功能，C++20 Ranges 库使开发者能够以更具函数式编程风格的代码进行编写。

在我们结束本章关于函数式编程的内容之前，我之前承诺会重新审视并改进清单 7-15 中的代码示例。利用我们现在学到的所有新函数式编程概念，我们可以重构这个示例，使其更加紧凑和优雅；参见清单 7-32。

```
#include 
#include 
#include 
template 
concept Streamable = requires (std::ostream& os, const T& value) {
{ os  (const T value) {
return (value % 2) == 0;
};
auto print = []  (const T& printable) {
std::cout << printable << '\n';
};
for (const auto& value : std::views::iota(0, 100)
| std::views::transform(toSquare)
| std::views::filter(isAnEvenNumber)) {
print(value);
}
return 0;
}
清单 7-32
重构后的代码示例
```

## 函数式编程中的整洁代码

毫无疑问，函数式编程的浪潮并未止步于 C++，这总体上是件好事。自 C++11 起，许多有用的概念已被融入我们这门历史悠久的编程语言中。

但以函数式风格编写的代码，并不自动等同于优秀或整洁的代码。过去几年函数式编程语言的日益流行，可能会让你相信函数式代码天生就比面向对象代码更易于维护、阅读和测试，且更不易出错。**但这并非绝对正确！** 相反，那些精巧复杂、处理非平凡任务的函数式代码，可能非常难以理解。

例如，让我们看一个与之前示例非常相似的简单折叠操作：

```
// 计算所有产品价格的总和
const Money sum = std::accumulate(begin(productPrices), end(productPrices), 0.0);
```

如果你在没有解释性源代码注释的情况下阅读这段代码……它能揭示意图吗？回想一下你在第 4 章中学到的关于注释的内容。每当你觉得有必要写源代码注释时，你应该首先思考如何改进代码，使注释变得多余。

因此，我们真正想阅读或编写的代码应该是这样的：

```
const Money totalPrice = buildSumOfAllPrices(productPrices);
```

你更喜欢函数式编程风格而非面向对象？好吧，但我相信你会同意 KISS、DRY 和 YAGNI（见第 3 章）在函数式编程中也是非常好的原则！你认为在函数式编程中可以忽略单一职责原则（见第 6 章）吗？别想了！如果一个函数做了不止一件事，它会导致与面向对象中类似的问题。我希望不必再强调，良好且富有表现力的命名（见第 4 章关于好名字的内容）对于函数式环境中代码的可理解性和可维护性也极其重要。永远记住，开发人员阅读代码的时间远多于编写代码的时间。

注意

无论你使用哪种编程风格，优秀软件设计的原则仍然适用！

因此，我们可以得出结论，面向对象软件设计师和程序员使用的大多数设计原则，函数式程序员同样可以使用。

就我个人而言，我更喜欢两种编程风格的平衡混合。有许多设计挑战可以完美地使用面向对象范式来解决。多态性是面向对象的一大优势。我们可以利用依赖反转原则（见第 6 章同名部分），它允许我们反转源代码和运行时依赖关系。

相反，复杂的数学计算和算法则更适合用函数式编程风格来解决。而当需要满足高性能和高效率的要求，这必然需要将某些任务并行化时，函数式编程就能发挥其王牌作用。

无论你更喜欢以面向对象的方式、函数式风格，还是两者适当混合的方式来编写软件，都应始终记住下面这句名言：

> *“永远要像那个最终维护你代码的人是个知道你住址的暴力精神病患者一样来编码。”*
> 
> ——约翰·F·伍兹，1991 年，在 comp.lang.c++新闻组的一篇帖子中

脚注 1