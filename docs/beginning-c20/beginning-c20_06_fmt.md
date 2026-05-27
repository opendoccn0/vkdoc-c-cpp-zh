# 7. 处理字符串

本章将介绍如何比 C 风格字符串（存储在 `char` 元素数组中）所提供的机制更有效、更安全地处理文本数据。

在本章中，你将学习

* 如何创建 `string` 类型的变量
* `string` 类型的对象有哪些可用操作以及如何使用它们
* 如何将各种片段拼接成一个完整的 `string`
* 如何在字符串中搜索特定字符或子字符串
* 如何修改现有字符串
* 如何将诸如 `"3.1415"` 之类的字符串转换为相应的数字
* 如何处理包含 Unicode 字符的字符串
* 什么是原始字符串字面量

## 更好的字符串类

你已经了解了如何使用 `char` 类型的元素数组来存储以空字符结尾的（C 风格）字符串。`<cstring>` 模块提供了大量用于处理 C 风格字符串的函数，包括拼接字符串、搜索字符串和比较字符串等功能。所有这些操作都依赖于空字符的存在来标记字符串的结尾。如果空字符缺失或被覆盖，许多此类函数会愉快地越过字符串末尾在内存中继续前进，直到在某处找到空字符或发生某种灾难性事件导致进程终止。即使你的进程幸存下来，也常常会导致内存被随意覆盖。一旦发生这种情况，一切都无法预料！因此，使用 C 风格字符串本质上是不安全的，并且构成了严重的安全风险。幸运的是，有更好的替代方案。

C++ 标准库的 `<string>` 模块定义了 `std::string` 类型，它比以空字符结尾的字符串更易于使用。`string` 类型由一个类（更准确地说，是一个类模板）定义，因此它不是基本类型之一。`string` 类型是一种复合类型，即由多个数据项组合而成的类型，这些数据项最终由基本数据类型定义。除了构成字符串的字符之外，`string` 对象还包含其他数据，例如字符串中的字符数。由于 `string` 类型在 `<string>` 模块中定义，因此在使用 `string` 对象时，你必须导入此模块。`string` 类型名称在 `std` 命名空间中定义，因此你需要使用 `using` 声明才能以非限定形式使用该类型名称。我们将首先解释如何创建 `string` 对象。

### 定义字符串对象

一个 `string` 类型的对象包含一个由 `char` 类型字符组成的序列，该序列可以为空。以下语句定义了一个包含空字符串的 `string` 类型变量：

```cpp
std::string empty;               // 一个空字符串
```

该语句定义了一个 `string` 对象，你可以使用名称 `empty` 来引用它。在此例中，`empty` 包含一个没有字符的字符串，因此其长度为零。

你可以在定义 `string` 对象时使用字符串字面量对其进行初始化：

```cpp
std::string proverb {"Many a mickle makes a muckle."};
```

`proverb` 是一个 `string` 对象，它包含初始化器中所示字符串字面量的一个副本。在内部，`string` 对象封装的字符数组也始终以空字符结尾。这样做是为了确保与众多期望 C 风格字符串的现有函数兼容。

不过，所有 `std::string` 函数的定义方式都使得你通常无需再担心终止空字符。例如，你可以使用其 `length()` 函数获取 `string` 对象的字符串长度，该函数不接受任何参数。此长度从不包含字符串终止字符：

```cpp
std::cout << proverb.length();         // 输出 29
```

该语句调用 `proverb` 对象的 `length()` 函数，并将其返回的值输出到 `cout`。字符串长度的记录由对象自身负责维护。也就是说，为了确定封装字符串的长度，`string` 对象无需遍历整个字符串来查找终止空字符。当你追加一个或多个字符时，长度会自动增加相应的量，如果移除字符，长度则会减少。

注意：你可以使用两种类似的方法将 `std::string` 对象转换为 C 风格字符串。第一种是调用其 `c_str()` 成员函数（*C-string* 的缩写）：

```cpp
const char* proverb_c_str = proverb.c_str();
```

这种转换始终会得到一个 `const char*` 类型的 C 风格字符串。因此，此指针不能用于修改 `string` 的字符，只能用于访问它们。第二种选择是 `data()` 成员函数，它会返回一个 `char*` 指针（注释标记¹⁵）：

```cpp
char* proverb_data = proverb.data();
```

只有在调用遗留的 C 风格函数时，才应将字符串转换为 C 风格字符串。在你自己的代码中，我们建议始终使用 `std::string` 对象（或等效对象），因为它们比普通的 `char` 数组更安全、更方便。

初始化 `string` 对象还有其他一些可能性。例如，你可以使用字符串字面量中的初始序列：

```cpp
std::string part_literal { "Least said soonest mended.", 5 };  // "Least"
```

列表中的第二个初始化器指定了要用于初始化 `part_literal` 对象的、来自第一个初始化器的序列长度。

你不能使用单引号括起来的单个字符来初始化 `string` 对象——必须使用双引号括起来的字符串字面量，即使它只是一个字符。但是，你*可以*使用任意数量的给定字符实例来初始化一个字符串。你可以像这样定义并初始化一个表示“困倦”的 `string` 对象：

```cpp
std::string sleeping(6, 'z');
```

`string` 对象 `sleeping` 将包含 `"zzzzzz"`。字符串长度为 `6`。如果你想定义一个更适合“浅睡者”的 `string` 对象，可以这样写：

```cpp
std::string light_sleeper(1, 'z');
```

这将用字符串 `"z"` 初始化 `light_sleeper`。

警告：要使用重复的字符值初始化 `string`，绝不能像这样使用花括号：

```cpp
std::string sleeping{6, 'z'};
```

这种花括号语法确实可以编译，但肯定达不到你的预期。在我们的示例中，字面量 `6` 会被解释为一个字母字符的代码，这意味着 `sleeping` 将被初始化为某个晦涩的双字母单词，而不是预期的 `"zzzzzz"`（注释标记¹⁶）。如果你还记得，在上一章中，你已经遇到过 C++ 近乎统一的初始化语法与 `std::vector<>` 类似的古怪特性。

另一个选项是使用现有的 `string` 对象来提供初始值。假设你已经定义了 `proverb`，你可以基于它定义另一个对象：

```cpp
std::string sentence {proverb};
```

`sentence` 对象将使用 `proverb` 包含的字符串字面量进行初始化，因此它也将包含 `"Many a mickle makes a muckle."`，并且长度为 `29`。

你可以像数组一样，使用从 `0` 开始的索引值来引用 `string` 对象中的字符。你可以使用一对索引值来标识现有 `string` 的一部分，并用它来初始化一个新的 `string` 对象。示例如下：

```cpp
std::string phrase {proverb, 0, 13};  // 用从索引 0 开始的 13 个字符初始化
```

图 7-1 说明了此过程。

![../images/326945_6_En_7_Chapter/326945_6_En_7_Fig1_HTML.png](img/326945_6_En_7_Fig1_HTML.png)

图 7-1. 从现有字符串的一部分创建新字符串

花括号初始化器中的第一个元素是初始化字符串的来源。第二个元素是 `proverb` 中开始初始化子字符串的字符索引，列表中的第三个初始化器是子字符串中的字符数。因此，`phrase` 将包含 `"Many a mickle"`。

警告：`{proverb, 0, 13}` 初始化器中的第三个条目 `13` 是子字符串的*长度*，*而不是索引*，它表示子字符串的最后一个（或最后一个之后的一个）字符。因此，要提取例如子字符串 `"mickle"`，你应该使用初始化器 `{proverb, 7, 6}`，而不是 `{proverb, 7, 13}`。这是一个常见的混淆和错误来源，尤其是对于那些有 JavaScript 或 Java 等语言经验的人来说，在这些语言中，子字符串通常使用起始和结束索引来指定。

为了显示创建了哪个子字符串，你可以将 `phrase` 对象插入到输出流 `cout` 中：

```cpp
std::cout << phrase << std::endl;  // Many a mickle
```

因此，你可以像输出 C 风格字符串一样输出字符串对象。`string` 对象也支持从 `cin` 进行提取：

```cpp
std::string name;
std::cout > name;                  // 按 Enter 键结束输入
```

这会读取字符，直到遇到第一个空白字符，该空白字符会结束输入过程。读取的内容存储在 `string` 对象 `name` 中。通过此过程，你无法输入包含嵌入空格的文本。当然，读取包含空格的完整短语也是可能的，只是不能使用 `>>`。我们稍后会解释如何做到这一点。

总而言之，在本节中，我们描述了定义和初始化 `string` 对象的六种选项；以下注释标识了每种情况下的初始化字符串：

1. 无初始化器（或空花括号 `{}`）：
```cpp
std::string empty;                       // 字符串 ""
```
2. 包含字符串字面量的初始化器：
```cpp
std::string proverb{ "Many a mickle makes a muckle." };  // 给定的字面量
```
3. 包含现有 `string` 对象的初始化器：
```cpp
std::string sentence{ proverb };         // 复制 proverb
```
4. 包含字符串字面量后跟字面量中要用于初始化字符串对象的序列长度的初始化器：
```cpp
std::string part_literal{ "Least said soonest mended.", 5 };  // "Least"
```
5. 包含重复计数后跟要重复的字符字面量的初始化器，该字符字面量用于初始化 `string` 对象（注意圆括号！）：
```cpp
std::string open_wide(5, 'a');           // "aaaaa"
```
6. 一个包含现有 `string` 对象的初始化器，以及指定子字符串起始位置的索引和子字符串的长度：
```cpp
std::string phrase{proverb, 5, 8};       // "a mickle"
```

第七种选项（完整列表请参阅标准库参考）是从现有的 `std::string` 对象和仅一个整数来创建一个 `string`。生成的 `string` 对象将包含一个从给定索引开始的子字符串。示例如下：

```cpp
std::string string{ "Consistency is the key to success" };
std::string part_string{ string, 15 };  // "the key to success"
```

注意：虽然这第七种构造函数与 `std::string` 的 `substr()` 成员函数（本章稍后讨论）一致，但不幸的是，它与我们讨论的第四种构造函数*高度不一致*，后者是从字符串字面量而不是 `string` 对象开始的。

```cpp
std::string part_literal{"Consistency is the key to success", 15}; // "Consistency is "
```

### 字符串对象的操作

`string` 对象支持许多操作。最简单的或许是赋值。你可以将字符串字面量或另一个 `string` 对象赋值给一个 `string` 对象。示例如下：

```cpp
std::string adjective {"hornswoggling"}; // 定义 adjective
std::string word {"rubbish"};            // 定义 word
word = adjective;                        // 修改 word
adjective = "twotiming";                 // 修改 adjective
```

第三条语句将 `adjective` 的值（即 `"hornswoggling"`）赋给 `word`，因此 `"rubbish"` 被替换。最后一条语句将字面量 `"twotiming"` 赋给 `adjective`，因此原始值 `"hornswoggling"` 被替换。因此，执行这些语句后，`word` 将包含 `"hornswoggling"`，而 `adjective` 将包含 `"twotiming"`。

### 连接字符串

你可以使用加法运算符连接字符串；其技术术语是`拼接`。你可以像这样连接之前定义的对象：

```cpp
std::string description {adjective + " " + word + " whippersnapper"};
```

执行此语句后，`description` 对象将包含字符串 `"twotiming hornswoggling whippersnapper"`。你可以看到，使用 `+` 运算符可以将字符串字面量与 `string` 对象连接起来。这是因为 `+` 运算符已被重新定义，对 `string` 对象具有特殊含义。当一个操作数是 `string` 对象，另一个操作数是另一个 `string` 对象或字符串字面量时，`+` 操作的结果是一个新的 `string` 对象，其中包含连接在一起的两个字符串。

请注意，你`不能`使用 `+` 运算符连接两个字符串字面量。`+` 运算符的两个操作数中必须始终有一个是 `string` 类型的对象。例如，以下语句将无法编译：

```cpp
std::string description {" whippersnapper" + " " + word};     // 错误！！
```

问题在于编译器会尝试按如下方式计算初始化值：

```cpp
std::string description {(" whippersnapper" + " ") + word};   // 错误！！
```

换句话说，它首先计算的表达式是 `(" whippersnapper" + " ")`，而 `+` 运算符不能同时以两个字符串字面量作为操作数。好消息是，你至少有五种方法可以解决这个问题：

*   自然，你可以将前两个字符串字面量写成一个字符串字面量：`{" whippersnapper " + word}`。
*   你可以省略两个字面量之间的 `+`：`{" whippersnapper" " " + word}`。编译器会将序列中的两个或多个字符串字面量连接成一个字面量。
*   你可以引入括号：`{"whippersnapper" + (" " + word)}`。首先计算括号内连接 `" "` 与 `word` 的表达式，生成一个 `string` 对象，然后可以使用 `+` 运算符将其与第一个字面量连接。
*   你可以使用熟悉的初始化语法将其中一个或两个字面量转换为 `std::string` 对象：`{std::string{" whippersnapper"} + " " + word}`。
*   你可以通过向字面量添加后缀 `s` 来将其中一个或两个字面量转换为 `std::string` 对象，例如 `{" whippersnapper"s + " " + word}`。要使此方法生效，你首先需要添加 `using namespace std::string_literals;` 指令。你可以将此指令添加到源文件的开头，或函数内部局部使用。一旦此指令在作用域内，将字母 `s` 附加到字符串字面量会将其转换为 `std::string` 对象，就像将 `u` 附加到整数字面量会将其转换为 `unsigned` 整数一样。

理论部分到此为止。是时候进行一些实践了。以下程序从键盘读取你的名和姓：

```cpp
// Ex7_01.cpp
// 连接字符串
import ;
import ;
int main()
{
    std::string first;                             // 存储名
    std::string second;                            // 存储姓
    std::cout > first;                             // 读取名
    std::cout > second;                            // 读取姓
    std::string sentence {"Your full name is "};   // 创建基本句子
    sentence += first + " " + second + ".";        // 用姓名扩充
    std::cout << sentence << std::endl;            // 输出句子
    std::cout << "The string contains "            // 输出其长度
              << sentence.length() << " characters." << std::endl;
}
```

以下是一个示例输出：

```text
Enter your first name: Phil
Enter your second name: McCavity
Your full name is Phil McCavity.
The string contains 32 characters.
```

在定义了两个空的 `string` 对象 `first` 和 `second` 之后，程序提示输入名，然后输入姓。输入操作将读取直到第一个空白字符为止的任何内容。因此，如果你的名字由多个部分组成，例如 Van Weert，此程序将不允许你输入。例如，如果你为姓输入 Van Weert，`>>` 运算符将仅从流中提取 Van 部分。你将在本章后面学习如何读取包含空格的字符串。

获取姓名后，你创建另一个用字符串字面量初始化的 `string` 对象。`sentence` 对象与 `+=` 赋值运算符右操作数产生的 `string` 对象连接：

```cpp
sentence += first + " " + second + ".";             // 用姓名扩充
```

右操作数将 `first` 与字面量 `" "` 连接，然后将 `second` 附加到该结果，最后将字面量 `"."` 附加到该结果，以生成最终结果，该结果与 `+=` 运算符的左操作数连接。此语句表明 `+=` 运算符也适用于 `string` 类型的对象，其方式与基本类型类似。该语句等效于以下语句：

```cpp
sentence = sentence + (first + " " + second + "."); // 用姓名扩充
```

最后，程序使用流插入运算符输出 `sentence` 的内容及其包含的字符串长度。

#### 提示

`std::string` 对象的 `append()` 函数是 `+=` 运算符的替代方案。使用它，你可以将前面的示例编写如下：

```cpp
sentence.append(first).append(" ").append(second).append(".");
```

在其基本形式中，`append()` 并不那么有趣——除非你喜欢打字，或者键盘上的 + 键坏了。但当然，它远不止于此。`append()` 函数比 `+=` 更灵活，因为它允许例如连接子字符串或重复字符：

```cpp
std::string compliment("~~~ What a beautiful name... ~~~");
sentence.append(compliment, 3, 22);       // 追加 " What a beautiful name"
sentence.append(3, '!');                  // 追加 "!!!"
```

### 拼接字符串与字符

除了两个 `string` 对象，或一个 `string` 对象与一个字符串字面量，你还可以拼接一个 `string` 对象与单个字符。例如，`Ex7_01` 中的字符串拼接也可以写成如下形式（另请参阅 `Ex7_01A.cpp`）：

```cpp
sentence += first + ' ' + second + '.';
```

另一种选择，仅用于说明可能性，是使用以下两条语句：

```cpp
sentence += first + ' ' + second;
sentence += '.';
```

不过，和之前一样，你不能拼接两个单独的字符。`+` 运算符的其中一个操作数必须始终是 `string` 对象。

为了观察将字符相加的另一个陷阱，你可以将 `Ex7_01` 中的拼接替换为以下变体：

```cpp
sentence += second;
sentence += ',' + ' ';
sentence += first;
```

令人惊讶的是，这段代码可能确实能编译通过。但一次可能的运行会话可能如下所示：

```text
Enter your first name: Phil
Enter your second name: McCavity
Your full name is McCavityLPhil.
The string contains 31 characters.
```

注意到最终 `sentence` 的长度从 32 降到了 31 吗？输出的第三行揭示了原因：`McCavity` 和 `Phil` 之间的逗号和空格字符不知何故神秘地融合成了一个大写字母 L。发生这种情况的原因是编译器不会拼接两个字符；相反，它会将两个字符的字符码相加。任何编译器都会对基本拉丁字符使用 ASCII 码（ASCII 编码在第 1 章中解释过）。`','` 的 ASCII 码是 44，而 `' '` 字符的 ASCII 码是 32。它们的和 32 + 44 等于 76，这恰好是大写字母 `'L'` 的 ASCII 码。

请注意，如果你将代码写成如下形式，这个例子本可以正常工作：

```cpp
sentence += second + ',' + ' ' + first;
```

原因与之前类似，编译器会从左到右计算这条语句，就好像存在以下括号一样：

```cpp
sentence += ((second + ',') + ' ') + first;
```

使用这条语句，两个拼接操作数中总有一个是 `std::string`。令人困惑吗？也许有点。不过，`std::string` 拼接的一般规则其实很简单：拼接从左到右计算，并且只有当拼接运算符 `+` 的其中一个操作数是 `std::string` 对象时，才能正确工作。

#### 注意

到目前为止，我们一直使用字面量来初始化 `string` 对象或与之拼接——无论是字符串字面量还是字符字面量。在我们使用字符串字面量的所有地方，你当然也可以使用任何其他形式的 C 风格字符串：`char[]` 数组、`char*` 变量，或任何能求值为这些类型的表达式。类似地，所有涉及字符字面量的表达式，与任何能得出 `char` 类型值的表达式配合使用时，也能同样正常工作。

### 拼接字符串与数字

C++ 中的一个重要限制是，你只能将 `std::string` 对象与字符串或字符拼接。与大多数其他类型（例如 `double`）的拼接通常会导致编译失败：

```cpp
const std::string result_string{ "The result equals: "};
double result = std::numbers::pi;
std::cout << (result_string + result) << std::endl;     // 编译器错误！
```

更糟糕的是，这种拼接有时能编译通过，却会产生不期望的结果，因为数字可能再次被当作字符码处理。这里有一个例子（字母 `'E'` 的 ASCII 码是 69）：

```cpp
std::string song_title { "Summer of '" };
song_title += 69;
std::cout << song_title << std::endl;    // Summer of 'E
```

这个限制一开始可能会让你感到沮丧，尤其是如果你习惯在 Java 或 C# 等语言中处理字符串的话。在这些语言中，编译器会隐式地将任何类型的值转换为字符串。但 C++ 并非如此：在 C++ 中，你必须自己显式地将这些值转换为字符串。有几种方法可以实现这一点。对于基本数值类型的值，一种快速简便的方法是使用 `<string>` 模块中定义的 `std::to_string()` 函数族：

```cpp
const std::string result_string{ "The result equals: "};
double result = std::numbers::pi;
std::cout << (result_string + std::to_string(result)) << std::endl;  // 3.141593
std::string song_title { "Summer of '" };
song_title += std::to_string(69);
std::cout << song_title << std::endl;    // Summer of '69
```

但是，你无法控制 `std::to_string()` 使用的格式。例如，对于浮点数，`std::to_string()` 总是使用精度为 6 的定点输出。如果你想要更多控制，当然可以使用 `std::format()` 代替（通常此时无需字符串拼接）：

```cpp
std::cout << std::format("The result equals: {:.15f}\n", result);    // 3.141592653589793
std::cout << std::format("Summer of '{:x}\n", 105); // Summer of '69 (105 的十六进制表示)
```

### 访问字符串中的字符

你可以像操作字符数组一样，使用方括号内的索引值来引用字符串中的特定字符。`string` 对象中的第一个字符的索引值为 `0`。例如，你可以用 `sentence[2]` 来引用 `sentence` 中的第三个字符。你可以在赋值运算符的左侧使用这种表达式，因此你既可以*替换*单个字符，也可以访问它们。下面的循环将 `sentence` 中的所有字符转换为大写：

```cpp
for (size_t i {}; i < sentence.length(); ++i)
    sentence[i] = static_cast<char>(std::toupper(sentence[i]));
```

这个循环依次对字符串中的每个字符应用 `toupper()` 函数，并将结果存储回 `string` 中的相同位置。你最好在此处添加一个 `static_cast<>` 来消除编译器关于隐式窄化转换的警告（C 函数 `toupper()` 返回 `int` 类型的值，而不是我们期望的 `char` 类型）。第一个字符的索引值为 `0`，最后一个字符的索引值比字符串长度小 `1`，因此只要 `i < sentence.length()` 为 `true`，循环就会继续。

`string` 对象是一个范围，因此你也可以使用基于范围的 `for` 循环来实现：

```cpp
for (char& ch : sentence)
    ch = static_cast<char>(std::toupper(ch));
```

将 `ch` 指定为引用类型，可以在循环内修改字符串中的字符。此循环和上一个循环都需要包含 `<cctype>` C 头文件才能编译。

你可以在 `Ex5_10.cpp` 的一个版本中练习这种数组风格的访问方法，该版本用于统计字符串中元音和辅音的数量。新版本将使用 `string` 对象。它还将演示你可以使用 `getline()` 函数读取包含空格的文本行：

```cpp
// Ex7_02.cpp
// 访问字符串中的字符
import std;
import std.compat;
#include <iostream>
int main()
{
    std::string text;                          // 存储输入
    std::cout << "Enter a line of text:\n";
    std::getline(std::cin, text);              // 读取一行，包括空格
    unsigned vowels {};                        // 元音计数
    unsigned consonants {};                    // 辅音计数
    for (size_t i {}; i < text.length(); ++i)
    {
        if (std::isalpha(text[i]))               // 检查是否为字母
        {
            switch (std::tolower(text[i]))         // 转换为小写
            {
                case 'a': case 'e': case 'i': case 'o': case 'u':
                    ++vowels;
                    break;
                default:
                    ++consonants;
                    break;
            }
        }
    }
    std::cout << "Your input contained " << vowels << " vowels and "
              << consonants << " consonants." << std::endl;
}
```

以下是输出示例：

```
Enter a line of text:
A nod is as good as a wink to a blind horse.
Your input contained 14 vowels and 18 consonants.
```

`text` 对象最初包含一个空字符串。你使用 `getline()` 函数从键盘读取一行到 `text` 中。这个版本的 `getline()` 在 `<string>` 模块中声明；你之前使用的 `getline()` 版本在 `<iostream>` 模块中声明。此版本从第一个参数（此处为 `cin`）指定的流中读取字符，直到读取到换行符，并将结果存储在第二个参数（此处为 `text`）指定的 `string` 对象中。这次你无需担心输入中有多少个字符。`string` 对象会自动容纳输入的任意数量的字符，并且长度会记录在该对象中。

你可以通过使用带有第三个参数的 `getline()` 版本来更改表示输入结束的分隔符，该参数指定输入结束的新分隔符：

```cpp
std::getline(std::cin, text, '#');
```

这会读取字符，直到读取到 `'#'` 字符。因为在这种情况下换行符不表示输入结束，所以你可以输入任意多行，它们都将被合并成一个字符串。输入的任何换行符都将存在于字符串中。

你使用 `for` 循环以与 `Ex5_10.cpp` 大致相同的方式统计元音和辅音。当然，你也可以改用基于范围的 `for` 循环：

```cpp
for (const char ch : text)
{
    if (std::isalpha(ch))            // 检查是否为字母
    {
        switch (std::tolower(ch))      // 转换为小写
        {
            // ...
```

这段代码（可在 `Ex7_02A.cpp` 中找到）比原始代码更简单、更易于理解。不过，与 `Ex5_10.cpp` 相比，在此示例中使用 `string` 对象的主要优势仍然在于你无需担心输入字符串的长度。

### 访问子字符串

你可以使用 `string` 对象的 `substr()` 函数从中提取子字符串。该函数需要两个参数。第一个是子字符串开始的索引位置，第二个是子字符串中的字符数。该函数将子字符串作为 `string` 对象返回。示例如下：

```cpp
std::string phrase {"The higher the fewer."};
std::string word1 {phrase.substr(4, 6)};    // "higher"
```

这会从 `phrase` 中提取从索引位置 `4` 开始的六个字符的子字符串，因此在第二条语句执行后，`word1` 将包含 `"higher"`。如果你为子字符串指定的长度超出了 `string` 对象的末尾，那么 `substr()` 函数只会返回一个包含直到字符串末尾字符的对象。以下语句演示了此行为：

```cpp
std::string word2 {phrase.substr(4, 100)};  // "higher the fewer."
```

当然，`phrase` 中并没有 100 个字符，更不用说子字符串了。在这种情况下，结果将是 `word2` 包含从索引位置 `4` 到末尾的子字符串，即 `"higher the fewer."`。你可以通过省略长度参数，仅提供指定子字符串第一个字符索引的第一个参数来获得相同的结果：

```cpp
std::string word {phrase.substr(4)};        // "higher the fewer."
```

此版本的 `substr()` 也会返回从索引位置 `4` 到末尾的子字符串。如果你省略 `substr()` 的两个参数，则将选择整个 `phrase` 作为子字符串。

如果你为子字符串指定的起始索引超出了 `string` 对象的有效范围，则会抛出 `std::out_of_range` 类型的*异常*，并且你的程序将异常终止——除非你已经实现了一些处理异常的代码。你还不知道如何做到这一点，但我们将在第 16 章中讨论异常以及如何处理它们。

> **注意**
> 
> 与之前一样，子字符串始终使用其起始索引和长度来指定，而不是使用其起始和结束索引。从 JavaScript 或 Java 等语言迁移时，请牢记这一点！

### 比较字符串

在示例 `Ex7_02` 中，你使用索引访问 `string` 对象中的单个字符以进行比较。当你使用索引访问字符时，结果类型为 `char`，因此你可以使用比较运算符来比较单个字符。你也可以使用任何比较运算符来比较整个 `string` 对象。以下是你可以使用的比较运算符：

```
<   <=   >   >=   ==   !=   <=>
```

你可以使用这些运算符来比较两个 `string` 类型的对象，或者将一个 `string` 对象与字符串字面量或 C 风格字符串进行比较。在比较 `string` 对象时，`<=>` 运算符会产生一个 `std::strong_ordering` 类型的结果（参见第 4 章）——但更多细节将在下一小节中介绍。

对于所有七个运算符，操作数会逐字符进行比较，直到找到一对不同的字符，或者到达任一或两个操作数的末尾。当一对字符不同时，通过字符编码的数值比较来确定哪个字符串的值更小。如果没有找到不同的字符对，且字符串长度不同，则较短的字符串“小于”较长的字符串。如果两个字符串包含相同数量的字符，且所有对应字符的编码都相等，则这两个字符串相等。由于你比较的是字符编码，因此比较显然是区分大小写的。

这种字符串比较算法的技术术语是*字典序比较*，这只是一个花哨的说法，意思是字符串的排序方式与字典或电话簿中的排序方式相同。

你可以使用以下 `if` 语句来比较两个 `string` 对象：

```cpp
std::string word1 {"age"};
std::string word2 {"beauty"};
if (word1 < word2)
    std::cout << word1 << " comes before " << word2 << '.' << std::endl;
else
    std::cout << word2 << " comes before " << word1 << '.' << std::endl;
```

执行这些语句将产生以下输出：

```
age comes before beauty.
```

这表明那句老话一定是真的。

前面的代码看起来很适合使用条件运算符。你可以使用以下语句产生类似的结果：

```cpp
std::cout << word1 << (word1 < word2 ? " comes " : " does not come ")
          << "before " << word2 << '.' << std::endl;
```

让我们在一个实际示例中比较字符串。这个程序读取任意数量的名字，并将它们按升序排序：

```cpp
// Ex7_03.cpp
// 比较字符串
import std;    // 用于流 I/O
import std.format;      // 用于字符串格式化
import std.string;      // 用于字符串类型
import std.vector;      // 用于 vector 容器
int main()
{
    std::vector<std::string> names;     // 名字的向量
    std::string input_name;             // 存储一个名字
    for (;;)                            // 无限循环（使用 break 停止）
    {
        std::cout << "Enter a name followed by Enter (leave blank to stop): ";
        std::getline(std::cin, input_name);     // 读取一个名字
        if (input_name.empty())                 // 空行则停止
            break;
        names.push_back(input_name);            // 存储名字
    }
    bool sorted {false};                        // 排序标志
    while (!sorted)                             // 冒泡排序循环
    {
        sorted = true;                          // 假设已排序
        for (size_t i {1}; i < names.size(); ++i)
        {
            if (names[i] < names[i-1])
            { // 顺序错误 - 交换名字
                names[i].swap(names[i-1]);
                sorted = false;
            }
        }
    } while (!sorted);
    // 找到最长名字的长度
    size_t max_length{};
    for (const auto& name : names)
        if (max_length < name.length())
            max_length = name.length();
    size_t field_width {max_length + 4};        // 名字之间的间隔
    size_t count {};                            // 输出计数
    for (const auto& name : names)
    {
        std::cout << std::format("{:>{}}", name, field_width); // 右对齐 + 动态宽度
        if (!(++count % 5)) std::cout << std::endl;
    }
    std::cout << std::endl;
}
```

以下是该程序的一个示例会话：

```
Enter a name followed by Enter (leave blank to stop): Zebediah
Enter a name followed by Enter (leave blank to stop): Meshach
Enter a name followed by Enter (leave blank to stop): Eshaq
Enter a name followed by Enter (leave blank to stop): Abednego
Enter a name followed by Enter (leave blank to stop): Moses
Enter a name followed by Enter (leave blank to stop): Job
Enter a name followed by Enter (leave blank to stop): Bathsheba
Enter a name followed by Enter (leave blank to stop):
In ascending sequence the names you entered are:
Abednego  Bathsheba      Eshaq        Job    Meshach
Moses   Zebediah
```

一个无限 `for` 循环从用户那里收集名字，直到读取到空行为止。为了检查空输入，我们使用了 `empty()` 函数——这是 `std::string` 与 `std::vector<>` 共有的众多函数之一（本章后面会看到）。

这些名字存储在一个由 `string` 元素组成的向量中。如你所知，使用 `vector<>` 容器意味着可以容纳无限数量的名字。容器还会根据需要获取内存来存储字符串对象，并在向量销毁时释放内存。容器还会跟踪有多少个名字，因此无需单独计数。

> **注意**
> 
> `std::string` 可以存储在容器中这一事实，是 `string` 对象相对于常规 C 风格字符串的另一个主要优势；普通的 `char` 数组不能存储在容器中。

排序使用的是你之前见过的应用于数值的相同冒泡排序算法（在 `Ex5_09` 中）。由于你需要比较向量中的连续元素并在必要时交换它们，`for` 循环遍历向量元素的索引值；基于范围的 `for` 循环在这里不适用。`for` 循环中的 `names[i].swap(names[i-1])` 语句交换了两个 `string` 对象的内容；换句话说，它与以下赋值序列具有相同的效果：

```cpp
auto temp = names[i];      // 顺序错误 - 交换名字
names[i] = names[i-1];
names[i-1] = temp;
```

> **提示**
> 
> 大多数标准库类型都提供了 `swap()` 函数。除了 `std::string`，这还包括所有容器类型（如 `std::vector<>` 和 `std::array<>`）、所有智能指针类型以及更多其他类型。但 `std` 命名空间也定义了一个非成员函数模板，可以达到相同的效果：
> 
> ```cpp
> std::swap(names[i], names[i-1]);
> ```
> 
> 这个非成员模板函数的优点是它也适用于基本类型，如 `int` 或 `double`。你可以在 `Ex5_09` 中尝试一下（不过你可能需要先导入 `<utility>` 模块，因为基本的 `std::swap()` 函数模板是在那里定义的）。

在程序的后半部分，有两个基于范围的 `for` 循环。你可以编写这样的循环，因为 `vector<>` 容器表示一个范围。第一个基于范围的 `for` 循环确定了最长名字的长度。我们在第二个循环中需要这个最大长度来垂直对齐名字。该循环中格式化单个名字的表达式如下所示：

```cpp
std::format("{:>{}}", name, field_width)   // 右对齐 (>) + 动态宽度 ({})
```

这包含了一个你尚未遇到的结构：*动态宽度*。也就是说：输出的宽度不像你习惯的那样硬编码在格式字符串中，而是取自第二个输入参数 `field_width`。你使用*嵌套替换字段* `{}` 来指定动态宽度，该字段在运行时会被替换为 `std::format()` 的参数之一。假设在我们的示例中 `field_width` 等于 `11`，那么这个格式化表达式就等同于以下内容：

```cpp
std::format("{:>11}", name)                // 右对齐 (>) + 宽度 11
```

嵌套替换字段可以选择包含一个参数标识符，例如以支持乱序参数，但不能包含其他格式规范。以下是一个示例，我们交换了 `format()` 的第二个和第三个参数：

```cpp
std::format("{1:>{0}}", field_width, name) // 右对齐 (>) + 动态宽度 ({})
```

你也可以使用嵌套替换字段来实现*动态精度*。除了宽度和精度之外，格式规范的其他部分都不能用嵌套替换字段替换。

#### 三路比较

回顾第 4 章，*三路比较*通过单个表达式判断一个值是小于、大于还是等于另一个值。对于整数和浮点数等基本类型，这样做其实意义不大。但对于字符串等复合对象，三路比较就很有用了。为了说明这一点，请看下面这些优美的代码行：

```cpp
std::string s1{ "Little Lily Lovelace likes licking lollipops." };
std::string s2{ "Little Lily Lovelace likes leaping lizards." };
if (s1 < s2) ...
else if (s1 > s2) ...
else ...
```

当程序确定 `s1 < s2` 这个第一个 `if` 语句的条件为 `false` 时（因为 l*i*cking 中的 *i* 在 l*e*aping 中的 *e* 之后），原则上它已经可以推断出 `s1 > s2` 将为 `true`。然而，为了计算 `s1 > s2`，比较过程会从头开始重新进行：“Little Lily Lovelace 等等”。三路比较函数的存在就是为了克服这种低效问题。

从 C++20 开始，有两种方法可以对 `string` 对象执行三路比较：新的 `<=>` 运算符和较旧的 `compare()` 函数。因此，你可以使用 `<=>` 或 `compare()` 来改进我们可爱的 Lily Lovelace 比较的性能，如下所示：

| 方式 | 示例 |
| :--- | :--- |
| 使用 `<=>` 运算符 | `const auto order = s1 <=> s2;`<br>`if (std::is_lt(order)) ...`<br>`else if (std::is_gt(order)) ...`<br>`else ...` |
| 使用 `compare()` 函数 | `const int comp = s1.compare(s2);`<br>`if (comp < 0) ...`<br>`else if (comp > 0) ...`<br>`else ...` |

你已经从第 4 章了解了 `<=>`、`is_lt()` 和 `is_gt()`，所以这里不会感到意外（如前所述，`order` 的类型是 `std::strong_ordering`）。

表达式 `s1.compare(s2)` 类似地比较 `string` 对象 `s1` 的内容与 `compare()` 的参数 `s2` 的内容。与飞船运算符不同，`compare()` 成员函数将比较结果作为 `int` 类型的值返回。如果 `s1` 大于 `s2`，则返回正整数；如果 `s1` 等于 `s2`，则返回零；如果 `s1` 小于 `s2`，则返回负整数。

这两种替代方案都可以将 `string` 对象与另一个 `string` 对象、字符串字面量或 C 风格字符串进行比较。那么你应该优先选择哪一种呢？我们推荐 C++20 的飞船运算符 `<=>`。首先，这个运算符使后续代码更具可读性，尤其是对于那些不熟悉 `compare()` 等旧式三路比较函数返回值的开发者。此外，`compare()` 还有以下注意事项：

> **警告**
>
> 一个常见的错误是编写 `if (s1.compare(s2))` 形式的 `if` 语句，并假设如果 `s1` 和 `s2` 相等，该条件将计算为 `true`。但实际结果恰恰相反。对于相等的操作数，`compare()` 返回零，而零会转换为布尔值 `false`。要比较相等性，应改用 `==` 运算符。

另一方面，表达式 `if (s1 <=> s2)` 无法编译。`s1 <=> s2` 的类型是 `std::strong_ordering`，这是一种类类型，特意设计为不能转换为布尔值。

### 使用 compare() 比较子字符串

不过，`compare()` 函数确实有一个优于 `<=>` 运算符的地方：它更加灵活。例如，你可以用它来比较 `string` 对象的子字符串与参数：

```cpp
std::string word1 {"A jackhammer"};
std::string word2 {"jack"};
const int result{ word1.compare(2, word2.length(), word2) };
if (result == 0)
    std::cout << word1 << " contains " << word2 << " starting at index 2" << std::endl;
```

初始化 `result` 的表达式将 `word1` 中从索引位置 `2` 开始的四个字符的子字符串与 `word2` 进行比较。如图 7-2 所示。

![图 7-2. 使用 `compare()` 比较子字符串](img/326945_6_En_7_Fig2_HTML.png)

`compare()` 的第一个参数是 `word1` 中要与 `word2` 比较的子字符串的第一个字符的索引位置。第二个参数是子字符串中的字符数，通常明智地指定为第三个参数 `word2` 的长度。显然，如果你指定的子字符串长度与第三个参数的长度不同，那么子字符串和第三个参数根据定义就是不等的。

你可以使用 `compare` 函数来搜索子字符串。下面是一个示例：

```cpp
std::string text {"Peter Piper picked a peck of pickled peppers."};
std::string word {"pick"};
for (size_t i{}; i < text.length() - word.length() + 1; ++i)
    if (text.compare(i, word.length(), word) == 0)
        std::cout << "text contains " << word << " starting at index " << i << std::endl;
```

这个循环在 `text` 中的索引位置 `12` 和 `29` 处找到了 `word`。循环变量的上限允许将 `text` 中最后 `word.length()` 个字符与 `word` 进行比较。这不是最高效的搜索实现。当找到 `word` 时，更高效的做法是安排下一个要检查的 `text` 子字符串再向后移动 `word.length()` 个字符，但前提是 `text` 末尾之前仍有 `word.length()` 个字符。不过，有更简单的方法来搜索字符串对象，你很快就会看到。

你可以使用 `compare()` 函数比较一个 `string` 的子字符串与另一个 `string` 的子字符串。这需要向 `compare()` 传递*五个*参数！下面是一个示例：

```cpp
std::string text {"Peter Piper picked a peck of pickled peppers."};
std::string phrase {"Got to pick a pocket or two."};
for (size_t i{}; i < text.length() - 3; ++i)
    if (text.compare(i, 4, phrase, 7, 4) == 0)
        std::cout << "text contains " << phrase.substr(7, 4)
        << " starting at index " << i << std::endl;
```

多出的两个参数是 `phrase` 中子字符串的索引位置及其长度。`phrase` 的子字符串与 `text` 的子字符串进行比较。

还没完！`compare()` 函数还可以将 `string` 对象的子字符串与以空字符结尾的字符串进行比较。

```cpp
std::string text{ "Peter Piper picked a peck of pickled peppers." };
for (size_t i{}; i < text.length() - 3; ++i)
    if (text.compare(i, 4, "pick") == 0)
        std::cout << "text contains \"pick\" starting at index " << i << std::endl;
```

这段代码的输出将与之前的代码相同；`"pick"` 在索引位置 `12` 和 `29` 处被找到。

还有另一种选择，即通过指定字符数来选择以空字符结尾的字符串的前 `n` 个字符。循环中的 `if` 语句可以如下所示：

```cpp
if (text.compare(i, 4, "picket", 4) == 0)
    std::cout << "text contains \"pick\" starting at index " << i << std::endl;
```

`compare()` 的第四个参数指定了在比较中要使用的 `"picket"` 中的字符数。

> **注意**
>
> 你已经看到 `compare()` 函数可以愉快地处理不同数量的各种类型的参数。我们之前简要提到的 `append()` 函数也是如此。这里你看到的是多个同名但不同的函数。这些被称为*重载函数*，你将在下一章学习如何以及为何创建它们。

### 使用 substr() 比较子字符串

当然，如果你记不住更复杂的 `compare()` 函数中参数的顺序，可以使用 `substr()` 函数来提取 `string` 对象的子字符串。然后，在许多情况下，你可以将结果与比较运算符一起使用。例如，要检查两个子字符串是否相等，可以编写如下测试代码：

```cpp
std::string text {"Peter Piper picked a peck of pickled peppers."};
std::string phrase {"Got to pick a pocket or two."};
for (size_t i{}; i < text.length() - 3; ++i)
    if (text.substr(i, 4) == phrase.substr(7, 4))
        std::cout << "text contains " << phrase.substr(7, 4)
        << " starting at index " << i << std::endl;
```

与之前使用 `compare()` 函数的等效操作不同，这段新代码很容易理解。当然，它的效率会稍低一些（因为创建了临时子字符串对象），但在这里，代码的清晰度和可读性远比微小的性能提升重要。事实上，这是一条重要的生活准则。你应该始终选择正确且可维护的代码，而不是容易出错、晦涩难懂的代码，即使后者可能快几个百分点。只有当基准测试表明性能有显著提升时，才应该把事情复杂化。

> **提示**
>
> 假设创建临时子字符串对象真的让你很困扰（其实不应该，但假设你是一位对每个字节和时钟周期都斤斤计较的顽固 C++ 开发者）。那么你可以将前面示例中的前两行替换为：
>
> ```cpp
> std::string_view text {"Peter Piper picked a peck of pickled peppers."};
> std::string_view phrase {"Got to pick a pocket or two."};
> ```
>
> 你将在第 9 章全面了解 `string_view`，但简而言之，`string_view` 允许你使用与 `std::string` 相同的高级函数来检查任何类型的字符序列（在我们的例子中：字符串字面量），并且额外保证它永远不会复制任何（子）字符串。`string_view` 对象只允许你*查看*字符串的字符（因此得名），而不能修改、添加或删除它们。

### 检查字符串的开头或结尾

有时，需要检查字符串是否以给定的子字符串开头或结尾。当然，你同样可以使用 `compare()` 或 `substr()` 来实现。例如，像这样：

```cpp
std::string text {"Start with the end in mind."};
if (text.compare(0, 5, "Start") == 0)
    std::cout << "The text starts with 'Start'." << std::endl;
if (text.substr(text.length() - 3, 3) != "end")
    std::cout << "The text does not end with 'end'." << std::endl;
```

但这段代码在可读性方面并不出色，而且也很容易搞错那些烦人的子字符串索引。幸运的是，C++20 引入了两个有用的成员函数来解决这个问题：`starts_with()` 和 `ends_with()`：

```cpp
std::string text {"Start with the end in mind."};
if (text.starts_with("Start"))
    std::cout << "The text starts with 'Start'." << std::endl;
if (!text.ends_with("end"))
    std::cout << "The text does not end with 'end'." << std::endl;
```

这段代码完全可读，并且不可能出错。除了 C 风格字符串或 `string` 对象，这两个函数也适用于单个字符：

```cpp
if (text.ends_with('.'))
    std::cout << "The text ends with a period.";
```

此外，`starts_with()` 和 `ends_with()` 在空字符串上使用总是完全安全的（当然，对于空字符串，它们总是^(¹⁸)返回 `false`）。而 `[]`、`front()`、`back()` 或 `substr()` 则不是这样。

### 搜索字符串

除了 `compare()`，你还有很多其他在 `string` 对象中进行搜索的替代方法。它们都涉及返回索引的函数。我们将从最简单的搜索类型开始。`string` 对象有一个 `find()` 函数，用于查找子字符串在其中的索引。你也可以用它来查找给定字符的索引。你要搜索的子字符串可以是另一个 `string` 对象或字符串字面量。下面是一个展示这些选项的小例子：

```cpp
// Ex7_04.cpp
// 在字符串中搜索
import std;
int main()
{
    std::string sentence {"Manners maketh man"};
    std::string word {"man"};
    std::cout << sentence.find(word) << std::endl;  // 输出 15
    std::cout << sentence.find("Ma") << std::endl;  // 输出 0
    std::cout << sentence.find('k') << std::endl;   // 输出 10
    std::cout << sentence.find('x') << std::endl;   // 输出 std::string::npos
}
```

在每个输出语句中，通过调用 `sentence` 的 `find()` 函数从开头进行搜索。该函数返回所搜索内容首次出现的第一个字符的索引。在最后一条语句中，字符串中没有找到 `'x'`，因此返回值 `std::string::npos`。这是一个在 `<string>` 模块中定义的常量。它表示字符串中的非法字符位置，用于指示搜索失败。

在我们的计算机上，`Ex7_04` 因此产生了这四个数字：

```
15
0
10
18446744073709551615
```

从输出可以看出，`std::string::npos` 被定义为一个非常大的数字。更具体地说，它是 `size_t` 类型所能表示的最大值。对于 64 位平台，这个值等于 2⁶⁴-1，一个大约 10¹⁹ 数量级的数字——即 1 后面跟着 *19* 个零。因此，你不太可能处理到长度足以让 `npos` 成为有效索引的字符串。给你一个概念：据我们上次统计，你可以将英文版维基百科的所有字符放入一个仅有 210 亿字符的字符串中——这仍然比 `npos` 小大约 8.78 亿倍。

当然，你可以使用 `npos` 通过如下语句来检查搜索是否失败：

```cpp
if (sentence.find('x') == std::string::npos)
    std::cout << "Character not found" << std::endl;
```

> **注意**
>
> 当用作布尔值时，`std::string::npos` 常量求值为 `true`，而不是 `false`。唯一求值为 `false` 的数值是零，而零是一个完全有效的索引值。因此，你应该注意不要编写如下代码：
>
> ```cpp
> if (!sentence.find('x'))  // 哎呀...
>     std::cout << "Character not found" << std::endl;
> ```
>
> 虽然这个 `if` 语句读起来似乎合理，但它实际做的事情却毫无意义。当字符 `'x'` 在索引 `0` 处被找到时，它会打印 `"Character not found"`，也就是说，对于所有以 `'x'` 开头的 `sentence` 都会如此。

#### 在子字符串中搜索

`find()` 函数的另一种变体允许你从指定位置开始搜索字符串的一部分。例如，沿用之前定义的 `sentence`，你可以这样写：

```cpp
std::cout << sentence.find("an", 1) << std::endl;     // 输出 1
std::cout << sentence.find("an", 3) << std::endl;     // 输出 16
```

每条语句都从第二个参数指定的索引开始，搜索 `sentence` 直到字符串末尾。第一条语句找到字符串中 `"an"` 的第一次出现。第二条语句找到第二次出现，因为搜索从索引位置 `3` 开始。

你也可以通过将 `string` 对象指定为 `find()` 的第一个参数来搜索它。示例如下：

```cpp
std::string sentence {"Manners maketh man"};
std::string word {"an"};
int count {};                                         // 出现次数计数
for (size_t i {}; i <= sentence.length() - word.length(); )
{
    size_t position = sentence.find(word, i);
    if (position == std::string::npos)
        break;
    ++count;
    i = position + 1;
}
std::cout << '"' << word << "\" occurs in \"" << sentence
          << "\" " << count << " times." << std::endl;   // 2 次...
```

字符串索引的类型是 `size_t`，因此存储 `find()` 返回值的 `position` 也是该类型。循环索引 `i` 定义了 `find()` 操作的起始位置，因此它也是 `size_t` 类型。`word` 在 `sentence` 中的最后一次出现必须至少从 `sentence` 末尾往回 `word.length()` 个位置开始，因此循环中 `i` 的最大值是 `sentence.length() - word.length()`。循环中没有递增 `i` 的表达式，因为这是在循环体中完成的。

如果 `find()` 返回 `npos`，则未找到 `word`，因此循环通过执行 `break` 语句结束。否则，`count` 递增，并将 `i` 设置为找到 `word` 位置之后的一个位置，为下一次迭代做准备。你可能会认为应该将 `i` 设置为 `i + word.length()`，但这将无法找到重叠的出现，例如在字符串 `"ananas"` 中搜索 `"ana"` 的情况。

你还可以在 `string` 对象中搜索 C 风格字符串或字符串字面量的子字符串。在这种情况下，`find()` 的第一个参数是以空字符结尾的字符串，第二个参数是你想要开始搜索的索引位置，第三个参数是你想要作为搜索目标的空字符结尾字符串的字符数。示例如下：

```cpp
std::cout << sentence.find("ananas", 8, 2) << std::endl; // 输出 16
```

这将在 `sentence` 中搜索 `"ananas"` 的前两个字符（即 `"an"`），从 `sentence` 中的位置 `8` 开始（即在 `Manners` 之后）。以下变体展示了更改参数的效果：

```cpp
std::cout << sentence.find("ananas", 0, 2) << std::endl; // 输出 1
std::cout << sentence.find("ananas", 8, 3) << std::endl; // 输出 std::string::npos
```

第一次搜索现在从 `sentence` 的开头查找 `"an"`，并在索引 `1` 处找到它。第二次搜索查找 `"ana"` 但失败，因为该子字符串不在 `sentence` 中。

下面是一个程序，它在 `string` 对象中搜索给定的子字符串，并确定该子字符串出现的次数：

```cpp
// Ex7_05.cpp
// 在子字符串中搜索
import ;
import ;
int main()
{
    std::string text;          // 要搜索的字符串
    std::string word;          // 要查找的子字符串
    std::cout << "Enter the string to be searched and press Enter:\n";
    std::getline(std::cin, text);
    std::cout << "Enter the string to be found and press Enter:\n";
    std::getline(std::cin, word);
    size_t count{};            // 子字符串出现次数计数
    size_t index{};            // 字符串索引
    while ((index = text.find(word, index)) != std::string::npos)
    {
        ++count;
        index += word.length();  // 按完整单词前进（忽略重叠出现）
    }
    std::cout << "Your text contained " << count << " occurrences of \""
              << word << "\"." << std::endl;
}
```

以下是一些示例输出：

```
Enter the string to be searched and press Enter:
Smith, where Jones had had "had had", had had "had". "Had had" had had the examiners' approval.
Enter the string to be found and press Enter:
had
Your text contained 10 occurrences of "had".
```

`"had"` 只出现了十次。`"Had"` 不计入，因为它以大写字母开头。程序在 `text` 中搜索 `word` 中的字符串，两者都通过 `getline()` 从标准输入流读取。输入由换行符终止，即按下 Enter 键时发生。搜索在 `while` 循环中进行，只要 `text` 的 `find()` 函数不返回 `npos`，循环就会继续。返回 `npos` 表示从指定索引到字符串末尾未在 `text` 中找到搜索目标，因此搜索结束。在每次迭代中，当返回的值不是 `npos` 时，表示已在 `text` 中找到 `word` 中的字符串，因此 `count` 递增，并且 `index` 按字符串长度递增；这假设我们不搜索重叠的出现。这个循环中发生了很多事情，为了帮助你理解执行过程，图 7-3 展示了该过程。

![图 7-3. 搜索字符串](img/326945_6_En_7_Fig3_HTML.png)

#### 搜索一组字符中的任意一个

假设你有一个字符串——可能是一段散文——想要将其拆分成单个单词。你需要找到分隔符的位置，这些分隔符可能是多种不同字符中的任意一种，例如空格、逗号、句号、冒号等等。一个能够在字符串中查找给定字符集中任意字符的函数会很有帮助。这正是 `string` 对象的 `find_first_of()` 函数的功能：

```cpp
std::string text {"Smith, where Jones had had \"had had\", had had \"had\"."
                  " \"Had had\" had had the examiners' approval."};
std::string separators {" ,.\""};
std::cout << text.find_first_of(separators) << std::endl;       // 输出 5
```

要查找的字符集由你作为参数传递给 `find_first_of()` 函数的 `string` 对象定义。`text` 中第一个出现在 `separators` 里的字符是逗号，因此最后一条语句会输出 `5`。你也可以将分隔符集指定为一个以空字符结尾的字符串。例如，如果你想查找 `text` 中的第一个元音字母，可以这样写：

```cpp
std::cout << text.find_first_of("AaEeIiOoUu") << std::endl;     // 输出 2
```

`text` 中的第一个元音字母是 `'i'`，位于索引位置 `2`。

你可以使用 `find_last_of()` 函数从 `string` 对象的末尾向前搜索，以找到给定字符集中字符的*最后*一次出现。例如，要查找 `text` 中的最后一个元音字母，可以这样写：

```cpp
std::cout << text.find_last_of("AaEeIiOoUu") << std::endl;      // 输出 92
```

`text` 中的最后一个元音字母是 `approval` 中的第二个 `'a'`，位于索引 `92`。

你可以为 `find_first_of()` 和 `find_last_of()` 指定一个额外的参数，用于指定搜索过程开始的索引。如果第一个参数是一个以空字符结尾的字符串，则还有一个可选的第三个参数，用于指定要包含字符集中的多少个字符。

另一个选项是查找*不在*给定字符集中的字符。`find_first_not_of()` 和 `find_last_not_of()` 函数可以实现这一点。要查找 `text` 中第一个非元音字母的字符位置，可以这样写：

```cpp
std::cout << text.find_first_not_of("AaEeIiOoUu") << std::endl; // 输出 0
```

第一个非元音字母的字符显然是第一个字符，位于索引 `0`。

让我们在一个实际示例中尝试这些函数。这个程序从字符串中提取单词。它结合使用了 `find_first_of()` 和 `find_first_not_of()`。代码如下：

```cpp
// Ex7_06.cpp
// 在字符串中搜索字符集中的字符
import ;
import ;
import ;
import ;
int main()
{
    std::string text;                                     // 要搜索的字符串
    std::cout << "输入一些文本，以 * 结束：\n";
    std::getline(std::cin, text, '*');
    const std::string separators {" ,.\""};
    std::vector<std::string>  words;                       // 找到的单词
    size_t start { text.find_first_not_of(separators) };  // 第一个单词的起始索引
    while (start != std::string::npos)                    // 查找单词
    {
        size_t end = text.find_first_of(separators, start + 1); // 查找单词结尾
        if (end == std::string::npos)                       // 是否找到了分隔符？
            end = text.length();                              // 没有，则设置为文本末尾
        words.push_back(text.substr(start, end - start));   // 存储单词
        start = text.find_first_not_of(separators, end + 1); // 查找下一个单词的第一个字符
    }
    std::cout << "您的字符串包含以下 " << words.size() << " 个单词：\n";
    size_t count{};                                       // 输出计数
    for (const auto& word : words)
    {
        std::cout << std::format("{:15}", word);
        if (!(++count % 5))
            std::cout << std::endl;
    }
    std::cout << std::endl;
}
```

以下是一个示例输出：

```
输入一些文本，以 * 结束：
To be, or not to be, that is the question.
Whether tis nobler in the mind to suffer the slings and
arrows of outrageous fortune, or by opposing, end them.*
您的字符串包含以下 30 个单词：
To             be             or            not             to
be           that             is            the       question
Whether            tis         nobler             in            the
mind             to         suffer            the         slings
and         arrows             of     outrageous        fortune
or             by       opposing            end           them
```

`string` 变量 `text` 将包含从键盘读取的字符串。该字符串通过 `getline()` 函数从 `cin` 读取，并指定星号作为终止字符，这允许输入多行文本。`separators` 变量定义了单词分隔符的集合。它被定义为 `const`，因为这些分隔符不应被修改。这个示例中值得关注的部分是对字符串的分析。

你将第一个单词的第一个字符的索引记录在 `start` 中。只要这是一个有效的索引（即一个不等于 `npos` 的值），你就知道 `start` 包含了第一个单词的第一个字符的索引。`while` 循环查找当前单词的结尾，将单词作为子字符串提取出来，并将其存储在 `words` 向量中。同时，它还将搜索下一个单词第一个字符索引的结果记录在 `start` 中。循环持续进行，直到找不到第一个字符为止，此时 `start` 将包含 `npos`，从而终止循环。

`while` 循环中的最后一次搜索可能会失败，导致 `end` 的值为 `npos`。如果 `text` 以字母结尾，或者以任何不属于指定 `separators` 的字符结尾，就可能发生这种情况。为了处理这种情况，你在 `if` 语句中检查 `end` 的值，如果搜索确实失败，则将 `end` 设置为 `text` 的长度。这将指向字符串末尾之后的一个字符（因为索引从 `0` 开始，而不是 `1`），因为 `end` 应该对应于单词中最后一个字符*之后*的位置。

#### 反向搜索字符串

`find()` 函数从字符串开头或指定索引位置开始，向前搜索。`rfind()` 函数（名称源自反向查找）则反向搜索字符串。`rfind()` 的变体形式与 `find()` 相同。你可以搜索整个 `string` 对象，查找定义为另一个 `string` 对象或以空字符结尾的字符串的子串。你也可以搜索单个字符。示例如下：

```cpp
std::string sentence {"Manners maketh man"};
std::string word {"an"};
std::cout << sentence.rfind(word)  << std::endl;    // 输出 16
std::cout << sentence.rfind("man") << std::endl;    // 输出 15
std::cout << sentence.rfind('e')   << std::endl;    // 输出 11
```

每次搜索都会找到 `rfind()` 参数的最后一次出现位置，并返回找到的第一个字符的索引。图 7-4 展示了 `rfind()` 的用法。

![图 7-4. 反向搜索字符串](img/326945_6_En_7_Fig4_HTML.png)

以 `word` 作为参数进行搜索，会找到字符串中 `"an"` 的最后一次出现位置。`rfind()` 函数返回所查找子串中第一个字符的索引位置。

如果子串不存在，则再次返回 `npos`。例如，以下语句将产生如下结果：

```cpp
std::cout << sentence.rfind("miners") << std::endl; // 输出 std::string::npos
```

`sentence` 不包含子串 `"miners"`，因此该语句将返回并显示 `npos`。图 7-4 中展示的另外两个搜索与第一个类似。它们都从字符串末尾开始反向搜索，寻找参数的第一次出现位置。

与 `find()` 一样，你可以为 `rfind()` 提供额外参数来指定反向搜索的起始索引；当第一个参数是 C 风格字符串时，还可以添加第三个参数。第三个参数指定从该 C 风格字符串中取多少个字符作为要搜索的子串。

### 修改字符串

一旦你搜索到字符串并找到了目标，很可能想要以某种方式修改该字符串。你已经看到如何使用方括号内的索引来选择 `string` 对象中的单个字符。你还可以在 `string` 对象的指定索引处插入字符串，或替换子串。毫不意外，插入字符串使用名为 `insert()` 的函数，替换字符串中的子串则使用名为 `replace()` 的函数。我们先介绍插入字符串。

## 插入字符串

最简单的插入方式可能是在一个 `string` 对象的指定位置之前插入另一个 `string` 对象。以下是一个示例：

```cpp
std::string phrase {"We can insert a string."};
std::string words {"a string into "};
phrase.insert(14, words);
```

图 7-5 展示了其效果。`words` 字符串被插入到 `phrase` 中索引 `14` 的字符之前。操作完成后，`phrase` 将包含字符串 `"We can insert a string into a string."`。

![../images/326945_6_En_7_Chapter/326945_6_En_7_Fig5_HTML.png](img/326945_6_En_7_Fig5_HTML.png)

图 7-5.

将一个字符串插入到另一个字符串中

你也可以将空字符结尾的字符串插入到 `string` 对象中。例如，你可以通过以下语句实现与上一操作相同的结果：

```cpp
phrase.insert(14, "a string into ");
```

当然，在插入之前，空字符结尾的字符串中的 `'\0'` 字符会被丢弃。

更高级的用法是将一个 `string` 对象的子串插入到另一个 `string` 对象中。你需要为 `insert()` 提供两个额外参数：一个指定要插入子串的第一个字符的索引，另一个指定子串中的字符数。示例如下：

```cpp
phrase.insert(13, words, 8, 5);
```

这会将 `words` 中从位置 `8` 开始的五个字符的子串插入到 `phrase` 中索引位置 `13` 之前。假设 `phrase` 和 `words` 包含之前的字符串，这会将 `" into"` 插入到 `"We can insert a string."` 中，使得 `phrase` 变为 `"We can insert into a string."`。

类似地，也有一个功能用于将空字符结尾字符串中的若干字符插入到 `string` 对象中。以下语句产生与上一语句相同的结果：

```cpp
phrase.insert(13, " into something", 5);
```

这会将 `" into something"` 的前五个字符插入到 `phrase` 中索引 `13` 的字符之前。

甚至还有一个版本的 `insert()` 用于插入一系列相同的字符：

```cpp
phrase.insert(16, 7, '*');
```

这会在 `phrase` 中索引 `16` 的字符之前插入七个星号。`phrase` 随后将包含毫无信息量的句子 `"We can insert a *******string."`。

## 替换子字符串

你可以用另一个字符串替换 `string` 对象中的任意子字符串——即使插入的字符串与待替换的子字符串长度不同。我们将回到一个经典示例，像这样定义 `text`：

```cpp
std::string text {"Smith, where Jones had had \"had had\", had had \"had\"."};
```

你可以用以下语句将 `"Jones"` 替换为一个不那么常见的名字：

```cpp
text.replace(13, 5, "Gruntfuttock");
```

第一个参数是 `text` 中待替换子字符串第一个字符的索引，第二个参数是子字符串的长度。因此，这会将 `text` 中从索引 `13` 开始的五个字符替换为 `"Gruntfuttock"`。如果现在输出 `text`，结果如下：

```
Smith, where Gruntfuttock had had "had had", had had "had".
```

注意

与往常一样，`replace()` 的第二个参数是长度，而不是第二个索引。

更实际的应用是先搜索待替换的子字符串。示例如下：

```cpp
const std::string separators {" ,;:.\"!'\n"};              // 单词分隔符
size_t start {text.find("Jones")};                         // 查找子字符串
size_t end {text.find_first_of(separators, start + 1)};    // 查找结尾
text.replace(start, end - start, "Gruntfuttock");
```

这段代码在 `text` 中查找 `"Jones"` 第一个字符的位置，并用它初始化 `start`。接着，通过 `find_first_of()` 函数在 `separators` 中搜索分隔符，找到 `"Jones"` 最后一个字符之后的字符。这些索引位置被用于 `replace()` 操作。

替换字符串可以是 `string` 对象，也可以是以空字符结尾的字符串。如果是前者，你可以指定起始索引和长度来选择子字符串作为替换字符串。例如，之前的替换操作也可以这样写：

```cpp
std::string name {"Amos Gruntfuttock"};
text.replace(start, end - start, name, 5, 12);
```

这些语句与之前使用 `replace()` 的效果相同，因为替换字符串从 `name` 的位置 `5`（即字符 `'G'`）开始，包含 12 个字符。

如果第一个参数是以空字符结尾的字符串，你可以指定作为替换字符串的字符数量。示例如下：

```cpp
text.replace(start, end - start, "Gruntfuttock, Amos", 12);
```

这次，被替换的字符串由 `"Gruntfuttock, Amos"` 的前 12 个字符组成，因此效果与之前的替换操作相同。

另一种可能性是将替换字符串指定为某个字符的重复。例如，你可以用以下语句将 `"Jones"` 替换为三个星号：

```cpp
text.replace(start, end - start, 3, '*');
```

这假设 `start` 和 `end` 已按之前的方式确定。结果是 `text` 将包含以下内容：

```
Smith, where *** had had "had had", had had "had".
```

让我们通过一个示例来尝试替换操作。以下程序将字符串中所有出现的给定单词替换为另一个单词：

```cpp
// Ex7_07.cpp
// 替换字符串中的单词
import ;
import ;
int main()
{
std::string text;                                   // 待修改的字符串
std::cout > word;
std::string replacement;                            // 待替换的单词
std::cout > replacement;
if (word == replacement)                            // 确认有操作可执行
{
std::cout << "单词与其替换词相同。\n"
<< "操作已中止。" << std::endl;
return 1;
}
size_t start {text.find(word)};                      // 单词首次出现的索引
while (start != std::string::npos)                   // 查找并替换所有出现
{
text.replace(start, word.length(), replacement);   // 替换单词
start = text.find(word, start + replacement.length());
}
std::cout << "\n 您输入的字符串现在为：\n" << text << std::endl;
}
```

以下是输出示例：

```
输入一个以 * 结尾的字符串：
A rose is a rose is a rose.*
输入要替换的单词：rose
输入要替换 rose 的字符串：dandelion
您输入的字符串现在为：
A dandelion is a dandelion is a dandelion.
```

需要替换单词的字符串通过 `getline()` 读入 `text`。可以输入任意多行，并以星号终止。要替换的单词及其替换词通过提取运算符读取，因此不能包含空白字符。如果要替换的单词与替换词相同，程序会立即结束。

`word` 首次出现的索引位置用于初始化 `start`。这在 `while` 循环中使用，该循环查找并替换 `word` 的连续出现。每次替换后，`text` 中 `word` 下一次出现的索引被存入 `start`，为下一次迭代做准备。当 `text` 中不再有 `word` 出现时，`start` 将包含 `npos`，从而结束循环。然后输出 `text` 中修改后的字符串。

## 从字符串中删除字符

你始终可以使用 `replace()` 函数从 `string` 对象中删除子字符串：只需将替换字符串指定为空字符串即可。但还有一个专门用于此目的的函数 `erase()`。通过指定第一个字符的索引位置和长度来标识要删除的子字符串。例如，你可以像这样从 `text` 中删除前六个字符：

```cpp
text.erase(0, 6);    // 删除前 6 个字符
```

更常见的用法是使用 `erase()` 删除之前搜索到的特定子字符串，因此更典型的示例如下：

```cpp
std::string word {"rose"};
size_t index {text.find(word)};
if (index != std::string::npos)
text.erase(index, word.length());  // 第二个参数是长度，不是索引！
```

这段代码在 `text` 中搜索 `word`，确认存在后，使用 `erase()` 将其删除。通过调用 `word` 的 `length()` 函数获取要删除的子字符串中的字符数。

`erase()` 函数也可以使用一个参数或不带参数；示例如下：

```cpp
text.erase(5);       // 删除除前 5 个字符外的所有字符
text.erase();        // 删除所有字符
```

执行最后一条语句后，`text` 将成为一个空字符串。另一个用于删除 `string` 对象中所有字符的函数是 `clear()`：

```cpp
text.clear();
```

注意

另一个常见错误是调用带单个参数 `i` 的 `erase(i)`，试图删除给定索引 `i` 处的单个字符。然而，`erase(i)` 的实际效果完全不同。它会删除从索引 `i` 处开始直到字符串末尾的*所有*字符！要删除索引 `i` 处的单个字符，应改用 `erase(i,1)`。

使用 C++20，你可以通过非成员函数 `std::erase()` 轻松删除所有出现的给定字符。在此示例中，它展示了从我们最喜欢的类头韵电影台词中删除字符的效果：

```cpp
std::string s{ "The only verdict is vengeance; a vendetta, held as a votive not in vain."};
std::erase(s, 'v');
std::cout << s;  // The only erdict is engeance; a endetta, held as a otie not in ain.
```

### std::string 与 std::vector<char>

你可能已经注意到，`std::string` 与 `std::vector<char>` 很相似。两者都是 `char` 元素的动态数组，并且都提供了 `[]` 运算符来模拟普通的 `char[]` 数组。但它们的相似之处远不止于此。`std::string` 对象几乎支持 `std::vector<char>` 的所有成员函数。显然，这包括你在第 5 章中已经了解的 `vector<>` 函数：

*   `string` 有一个 `push_back()` 函数，用于在字符串末尾（终止字符之前）插入一个新字符。不过，这个函数并不常用，因为 `std::string` 对象支持更方便的 `+=` 语法来追加字符。

*   `string` 有一个 `at()` 函数，与 `[]` 运算符不同，它会对给定的索引进行边界检查。

*   `string` 有一个 `size()` 函数，它是 `length()` 的别名。之所以添加后者，是因为谈论“字符串的长度”比谈论“字符串的大小”更常见。

*   `string` 提供了 `front()` 和 `back()` 便捷函数，用于访问其第一个和最后一个字符（不包括空终止字符）。

*   `string` 支持一系列 `assign()` 函数来重新初始化它。这些函数接受的参数组合类似于首次初始化 `string` 时可以在花括号初始化器之间使用的参数组合。因此，例如 `s.assign(3, 'X')` 会将 `s` 重新初始化为 `"XXX"`，而 `s.assign("Reinitialize", 2, 4)` 会用 `"init"` 覆盖字符串对象 `s` 的内容。

如果说本章明确了一件事，那就是 `std::string` 远不止是一个简单的 `std::vector<char>`。除了 `vector<char>` 提供的函数之外，它还提供了大量额外且有用的函数，用于常见的字符串操作，例如拼接、子串访问、字符串搜索和替换等。当然，`std::string` 知道终止其 `char` 数组的空字符，并知道在 `size()`、`back()` 和 `push_back()` 等成员中考虑到这一点。

## 将字符串转换为数字

在本章前面，你了解到可以使用 `std::to_string()` 将数字转换为字符串。但反过来呢：如何将诸如 `"123"` 和 `"3.1415"` 这样的字符串转换为数字？在 C++ 中有几种方法可以实现这一点，但 `<string>` 模块再次为你提供了最简单的选择。它的 `std::stoi()` 函数，是“string to `int`”的缩写，将给定的字符串转换为 `int`：

```cpp
std::string s{ "123" };
int i{ std::stoi(s) };      // i == 123
```

`<string>` 模块同样在 `std` 命名空间内提供了 `stol()`、`stoll()`、`stoul()`、`stoull()`、`stof()`、`stod()` 和 `stold()`，用于将 `string` 分别转换为 `long`、`long long`、`unsigned long`、`unsigned long long`、`float`、`double` 和 `long double` 类型的值。

## 国际字符的字符串

你会记得第 1 章中提到，国际上使用的字符远多于标准 ASCII 字符集定义的 128 个。例如，法语和西班牙语经常使用带重音的字母，如 ê、á 或 ñ。而俄语、阿拉伯语、马来语或日语等语言使用的字符当然与 ASCII 标准定义的字符完全不同。单个 8 位 `char` 可能表示的 256 个不同字符远远不足以表示所有这些可能的字符。仅中文字符就包含数万个字符！

支持多种国家字符集是一个高级主题，因此我们只介绍 C++ 提供的基本工具，而不详细说明如何应用它们。因此，本节只是为你提供一个指引，当你需要处理不同的国家字符集时，可以查阅此处。对于可能包含扩展字符集的字符串，你可能有四种选择：

*   你可以定义包含 `wchar_t` 类型字符的 `std::wstring` 对象——`wchar_t` 是 C++ 实现内置的*宽字符类型*。

*   对于 *n* 等于 `8`、`16` 或 `32`，你可以定义 `std::u`*n*`string` 对象来存储 UTF-*n* 编码的字符串，使用 `char`*n*`_t` 类型的字符（每个字符至少 *n* 位，但通常恰好是 *n* 位）。

`<string>` 模块定义了所有这些类型。

注意

 `<string>` 模块定义的所有五种字符串类型实际上都只是同一个类模板 `std::basic_string<CharType>` 特定实例化的类型别名。例如，`std::string` 是 `std::basic_string<char>` 的别名，而 `std::wstring` 是 `std::basic_string<wchar_t>` 的简写。这解释了为什么所有字符串类型都提供完全相同的函数集。在学习第 17 章中如何创建自己的类模板后，你会更好地理解其工作原理。

### wchar_t 字符的字符串

在 `<string>` 模块中定义的 `std::wstring` 类型存储 `wchar_t` 类型的字符字符串。你使用 `wstring` 类型的对象的方式与使用 `string` 类型的对象基本相同。你可以使用以下语句定义一个宽字符串对象：

```cpp
std::wstring quote;
```

你可以在双引号之间编写包含 `wchar_t` 类型字符的字符串字面量，但需要加上 `L` 前缀，以区别于包含 `char` 字符的字符串字面量。因此，你可以像这样定义并初始化一个 `wstring` 变量：

```cpp
std::wstring saying {L"The tigers of wrath are wiser than the horses of instruction."};
```

开双引号前的 `L` 指定该字面量由 `wchar_t` 类型的字符组成。如果没有它，你将得到一个 `char` 字符串字面量，并且该语句将无法编译。

要输出宽字符串，请使用 `wcout` 流。示例如下：

```cpp
std::wcout << saying << std::endl;
```

我们在 `string` 对象上下文中讨论的几乎所有函数同样适用于 `wstring` 对象，因此我们不再赘述。其他功能，例如 `to_wstring()` 函数，只是在名称中多了一个 `w`，但其他方面完全等效。只需记住，在使用 `wstring` 对象时，为字符串和字符字面量指定 `L` 前缀，就不会有问题！

`wstring` 类型的一个问题是，宽字符串字面量使用的字符编码以及接受宽字符字符串的函数所期望的字符编码是由实现定义的，因此可能因编译器而异。Windows 操作系统的原生 API 通常期望使用 UTF-16 编码的字符串。因此，在为 Windows 编译时，`wchar_t` 字符串通常也由 2 字节的 UTF-16 编码字符组成。然而，大多数其他实现使用 4 字节的 UTF-32 编码的 `wchar_t` 字符。因此，如果你需要支持可移植的多国字符集，最好使用 `u8string`、`u16string` 或 `u32string` 类型，这些类型将在下一节中介绍。

### 包含 Unicode 字符串的对象

`<string>` 模块定义了另外三种类型来存储 Unicode 字符的字符串。`std::u8string`（C++20 新增）/ `u16string` / `u32string` 类型的对象分别存储 `char8_t` / `char16_t` / `char32_t` 类型的字符序列。它们旨在分别包含使用 UTF-8、UTF-16 和 UTF-32 编码的字符序列。与 `wstring` 对象类似，你可以使用相应类型的字面量来初始化这些类型的对象。示例如下：

```cpp
std::u8string quote{u8"Character is the real foundation of success."};// char8_t 字符
std::u16string question {u"Whither atrophy?"};                        // char16_t 字符
std::u32string sentence {U"This sentance contains three errars."};    // char32_t 字符
```

这些语句表明，包含 `char8_t` 字符的字符串字面量以 `u8` 为前缀，包含 `char16_t` 字符的字面量以 `u` 为前缀，包含 `char32_t` 字符的字面量以 `U` 为前缀。`u8string`、`u16string` 和 `u32string` 类型的对象拥有与 `string` 类型相同的函数集。

原则上，你也可以使用本章详细探讨过的 `std::string` 类型来存储 UTF-8 字符的字符串。事实上，在 C++20 之前，这是存储 UTF-8 字符串的唯一方式，因为 `char8_t` 和 `std::u8string` 类型是在 C++20 中才引入的。问题在于，这样你就无法轻易区分使用 UTF-8 编码的字符串和使用实现定义的窄字符编码（通常是 UTF-8，但并非总是如此）的字符串。

> **提示**
> 理想情况下，你应该始终将 UTF-*n* 编码的字符串存储在 `std::u`*n*`string` 对象中，而将 `std::string` 和 `std::wstring` 保留给那些不需要可移植性，和/或需要与操作系统原生 API 交互的情况。不幸的是，`std::string` / `char` 长期以来一直被用于存储 UTF-8 编码的字符串，因此当你与尚未升级使用 `std::u8string` / `char8_t` 的遗留 API 交互时，可能需要采取务实的态度。

但请注意，这些 `string` 类型都不了解 Unicode 编码。例如，UTF-8 编码使用一到四个字节来编码单个字符，但操作字符串对象的函数并不会识别这一点。这意味着，如果字符串包含任何需要两个或三个字节来表示的字符，`length()` 函数将返回错误的长度，如下代码片段所示：

```cpp
std::u8string s{u8"字符串"}; // 中文单词 "string" 的 UTF-8 编码
std::cout << s.length();     // 长度：9 个编码单元，而不是 3 个中文字符！
```

> **提示**
> 在撰写本文时，标准库中对操作 Unicode 字符串的支持有限，在某些实现中甚至更少。例如，没有 `std::u`*n*`cout` 或 `std::to_u`*n*`string()`，标准正则表达式库也不支持 `u`*n*`string`。此外，在 C++17 中，标准库提供的用于在各种 Unicode 编码之间进行转换的大部分功能已被弃用。因此，如果生成和操作可移植的 Unicode 编码文本对你的应用程序很重要，那么最好使用第三方库。可行的候选库包括 ICU 和 Boost.Locale 库，或 Qt 的 `QString`。

## 原始字符串字面量

如你所知，常规字符串字面量不能包含换行符或制表符。要包含这些特殊字符，必须对它们进行转义——换行符和制表符分别变成 `\n` 和 `\t`。显然，双引号字符也必须转义为 `\"`。由于这些转义序列的存在，反斜杠字符本身也需要转义为 `\\`。

然而，有时你会发现自己需要定义包含部分甚至许多这些特殊字符的字符串字面量。不断地转义这些字符不仅繁琐，而且会使这些字面量难以阅读。以下是一些示例：

```cpp
auto path{ "C:\\ProgramData\\MyCompany\\MySoftware\\MyFile.ext" };
auto escape{ u8"The \"\\\\\" escape sequence is a backslash character, \\." };
auto text{ L"First line.\nSecond line.\nThird line.\nThe end." };
std::regex reg{ "\\*+" };  // 匹配一个或多个 * 字符的正则表达式
```

最后一个示例是*正则表达式*的一个例子——一个定义搜索和转换文本过程的字符串。本质上，正则表达式定义了要在字符串中匹配的模式，找到的模式可以被替换或重新排序。C++ 通过 `<regex>` 模块支持正则表达式，不过对此的讨论超出了本书的范围。这里的主要问题是，正则表达式字符串通常包含反斜杠字符。必须为每个反斜杠字符使用转义序列，可能会使正则表达式特别难以正确指定且非常难以阅读。

*原始字符串字面量* 就是为了解决这些问题而引入的。原始字符串字面量可以包含任何字符，包括反斜杠、制表符、双引号和换行符，因此不需要转义序列。原始字符串字面量在前缀中包含一个 `R`，除此之外，字面量的字符序列被圆括号包围。因此，原始字符串字面量的基本形式是 `R"(...)"`。括号本身不是字面量的一部分。你见过的任何类型的字面量都可以通过在 `R` 之前添加与之前相同的前缀——`L`、`u`、`U` 或 `u8`——来指定为原始字面量。使用原始字符串字面量，我们之前的示例就变成了如下形式：

```cpp
auto path{ R"(C:\ProgramData\MyCompany\MySoftware\MyFile.ext)" };
auto escape{ u8R"(The "\\" escape sequence is a backslash character, \.)" };
auto text
{ LR"(First line.
Second line.
Third line.
The end.)" };
std::regex reg{ R"(\*+)" };  // 匹配一个或多个 * 字符的正则表达式
```

在原始字符串字面量内部，不需要任何转义。这意味着你可以简单地将例如 Windows 路径序列复制粘贴到其中，甚至可以将莎士比亚的整部戏剧连同引号字符和换行符一起复制进去。在后一种情况下，你需要注意前导空白和所有换行符，因为它们以及包围的 `"( )"` 分隔符之间的所有其他字符都会被包含到字符串字面量中。

请注意，双引号甚至不需要也无法转义，这就引出了一个问题：如果你的字符串字面量本身某处包含了序列 `)"` 怎么办？也就是说，如果它包含一个 `)` 字符后跟一个 `"` 怎么办？下面是一个有问题的字面量：

```
R"(The answer is "(a - b)" not "(b - a)")"   // 错误！
```

编译器会对这个字符串字面量提出异议，因为原始字面量似乎在 `(a - b` 之后就已经中途终止了。但如果转义不可行——任何反斜杠字符都会原样复制到原始字面量中——那么你还能如何向编译器表明，该字符串字面量应该包含第一个 `)"` 序列以及 `(b - a` 之后的那个序列呢？答案是，标记原始字符串字面量开始和结束的分隔符是灵活的。你可以使用任何形式为 `"char_sequence(` 的分隔符来标记字面量的开始，只要用匹配的序列 `)char_sequence"` 标记结束即可。示例如下：

```
R"*(The answer is "(a - b)" not "(b - a)")*"
```

现在这是一个有效的原始字符串字面量。你基本上可以选择任何你想要的 `char_sequence`，只要在两端使用相同的序列即可：

```
R"Fa-la-la-la-la(The answer is "(a - b)" not "(b - a)")Fa-la-la-la-la"
```

唯一的限制是 `char_sequence` 的长度不能超过 16 个字符，并且不能包含任何括号、空格、控制字符或反斜杠字符。

## 总结

在本章中，你学习了如何使用标准库中定义的 `string` 类型。`string` 类型比 C 风格字符串更易用、更安全，因此当你需要处理字符串时，它应该是你的首选。

以下是本章的要点：

*   `std::string` 类型存储一个字符串。

*   与 `std::vector<char>` 类似，它是一个动态数组——这意味着它会在必要时分配更多内存。

*   在内部，`std::string` 对象管理的数组中仍然存在终止空字符，但这仅是为了与旧版和/或 C 函数兼容。作为 `std::string` 的用户，你通常不需要知道它的存在。所有 `string` 功能都会透明地为你处理这个遗留字符。

*   你可以将 `string` 对象存储在数组中，或者更好的方式是存储在序列容器（如 `vector<>`）中。

*   你可以使用方括号内的索引来访问和修改 `string` 对象中的单个字符。`string` 对象中字符的索引值从 `0` 开始。

*   你可以使用 `+` 运算符将 `string` 对象与字符串字面量、字符或另一个 `string` 对象连接起来。

*   如果你想连接一个基本数值类型（例如 `int` 或 `double`）的值，你必须先将这些数字转换为字符串。最简单（尽管灵活性最低）的选择是使用 `<string>` 模块中定义的 `std::to_string()` 函数模板。

*   `string` 类型的对象具有搜索、修改和提取子字符串的函数。

*   `<string>` 模块提供了诸如 `std::stoi()` 和 `std::stod()` 之类的函数，用于将 `string` 转换为 `int` 和 `double` 等数值类型的值。

*   `wstring` 类型的对象包含 `wchar_t` 类型的字符串。

*   `u`*n*`string` 类型的对象包含 `char`*n*`_t` 类型的字符串，其中 *n* 等于 `8`、`16` 或 `32`。

### 练习

以下练习让你能够尝试应用本章所学的内容。如果遇到困难，请回顾本章内容寻求帮助。如果之后仍然卡住，你可以从 Apress 网站（[www.apress.com/source-code](http://www.apress.com/source-code)）下载解决方案，但这应该是最后的手段。

*   练习 7-1。编写一个程序，读取并存储任意数量学生的名字及其成绩。计算并输出平均成绩，并以表格形式输出所有学生的姓名和成绩，每行显示三名学生的姓名和成绩。

*   练习 7-2。编写一个程序，读取任意行数输入的文本。找出并记录文本中出现的每个唯一单词，并记录每个单词出现的次数。输出单词及其出现次数。单词和次数应对齐成列。单词左对齐；次数右对齐。表格中每行应有三个单词。

*   练习 7-3。编写一个程序，从键盘读取任意长度的文本字符串，并提示输入要在该字符串中查找的单词。程序应查找并替换该单词的所有出现（不区分大小写），替换为与该单词字符数相同数量的星号。然后输出新字符串。仅替换完整的单词。例如，如果字符串是 `"Our house is at your disposal."`，要查找的单词是 `"our"`，则结果字符串应为：`"*** house is at your disposal."`，而不是 `"*** house is at y*** disposal."`。

*   练习 7-4。编写一个程序，提示输入两个单词，并判断其中一个是否是另一个的变位词。一个单词的变位词是通过重新排列其字母形成的，每个原始字母恰好使用一次。例如，*listen* 和 *silent* 互为变位词，但 *listens* 和 *silent* 不是。

*   练习 7-5。将练习 7-4 的程序泛化，使其在判断两个字符串是否为变位词时忽略空格。根据这个泛化定义，*funeral* 和 *real fun* 被视为变位词，*eleven plus two* 和 *twelve plus one* 也是如此，*desperation* 和 *a rope ends it* 也是如此。

*   练习 7-6。编写一个程序，从键盘读取任意长度的文本字符串，然后读取一个包含一个或多个字母的字符串。输出文本中所有以这些字母（大写或小写）开头的完整单词的列表。

*   练习 7-7。创建一个程序，读取用户输入的任意长整数序列，并将其放入一个 `string` 对象中。该序列的数字由空格分隔，并以 `#` 字符结束。用户可以在两个连续数字之间按或不按回车键。接下来，逐个从字符串中提取所有数字。

*   练习 7-8。*头韵句* 是一种所有单词都以相同字母开头的文本。在英语中，一个例子是“Truly tautograms triumph, trumpeting trills to trounce terrible travesties。”请用户输入一个字符串，并验证它是否是头韵句（忽略大小写）。如果是，还要输出每个单词开头的字母。注意：真正的头韵句很难拼凑，所以也许你可以稍微放宽规则？也许允许短单词来连接文本（例如“a”、“to”、“is”、“are”等），或者只要求一定百分比的单词以相同字母开头？尽情发挥吧！

*   练习 7-9。扩展你对练习 7-8 的解决方案，删除头韵句开头字母的所有出现（忽略大小写）。你可以用简单的方法（还记得你可以用来完成此操作的标准库函数吗？），但也许用困难的方法自己编写完整代码会更有趣？

脚注 1   2   3   4