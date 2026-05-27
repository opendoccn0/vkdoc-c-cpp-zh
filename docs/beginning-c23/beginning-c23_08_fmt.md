# 9. 词汇类型

有些数据类型会像 `int` 或 `double` 等基本类型一样，成为你日常词汇的一部分。你会随时随地使用它们：在函数签名中、在算法中、作为类的成员变量（稍后介绍）等等。我们将此类类型称为词汇类型。在现代 C++ 中，它们是编写可理解、可维护且安全代码的基石之一。

事实上，你已经知道一些词汇类型，包括 `std::unique_ptr<>`、`std::shared_ptr<>`、`std::string`、`std::array<>` 和 `std::vector<>`。到目前为止，这些类型有一个共同点：它们取代了核心语言中某些不安全且不方便的类型（原始指针、`const char*` 字符串、底层动态内存等）。^(³⁷) 我们在本章中介绍的三种词汇类型类似，但存在的理由略有不同。它们旨在使你的代码更具自文档性、更高效且更少重复。

在本章中，你将学习

*   如何最好地编码函数的可选输入

*   如何定义根据输入或应用程序当前状态可能返回值也可能不返回值的函数

*   如何最好地定义接受字符串但不修改它们的函数

*   如何定义一个单一函数，使其能够操作你提供的任何顺序范围，无论是 C 风格数组、`vector` 还是任何其他顺序容器

## 处理可选值

在编写自定义函数时，你经常会遇到可选输入参数，或者只有在一切正常时才能返回值的函数。请看以下示例：

```
int find_last(const std::string& s, char char_to_find, int start_index);
```

从这个原型可以看出，`find_last()` 函数会在给定字符串中从后往前搜索指定字符，并从给定的起始索引开始搜索。一旦找到，它将返回该字符最后一次出现的索引。但如果该字符在字符串中不存在呢？又或者你希望算法搜索整个字符串？如果传入 `-1` 作为第三个参数，它是否有效？遗憾的是，如果没有接口文档或查看实现代码，我们无从得知该函数的行为。

传统的解决方案是，当调用者希望函数使用默认设置时，选择某些特定值作为输入；或者当无法计算出实际值时，返回某些特定值。对于数组或字符串索引，典型的选择是 `-1`。因此，`find_last()` 的一个可能规范是：如果 `char_to_find` 在给定 `string` 中不存在，则返回 `-1`；如果传入 `-1` 或任何负值作为 `start_index`，则搜索整个字符串。事实上，`std::string` 在其自身的 `find()` 函数中就使用了这种技术；只不过它使用的是常量 `std::string::npos` 而非 `-1`（`std::size_t` 是无符号类型，因此 `-1` 不是有效值）。

问题在于，通常很难记住每个函数如何编码“未提供输入”或“未计算结果”。不同库之间，甚至同一库内部，约定往往各不相同。有些可能在失败时返回 `0`，有些则返回负数。有些接受 `nullptr` 作为输入，有些则不然。诸如此类。

为了帮助函数的使用者，可选参数通常会赋予一个有效的默认值。示例如下：

```
int find_last(const std::string& s, char char_to_find, int start_index = -1);
```

然而，这种技术并不适用于返回值。另一个问题是，通常可能没有明显的方法来编码可选值。第一个原因可能是可选值的类型。试想一下，例如，如何编码一个可选的 `bool`？第二个原因可能是具体情境。假设你需要定义一个函数来读取某个配置文件。那么你可能会定义如下形式的函数：

```
int read_int_setting(const std::string& fileName, const std::string& settingName);
```

但如果配置文件中不包含给定名称的设置，该怎么办？由于这被设计成一个通用函数，你不能事先假定某个 `int` 值（如 `0`、`-1` 或任何其他值）不是所请求设置的有效值。传统的变通方法包括：

```
// 如果未找到设置，则返回调用者提供的 'default' 值
int read_int_setting(const string& file, const string& settingName, int default);
// 将设置输出到输出参数，如果找到则返回 true；否则返回 false
bool read_int_setting(const string& file, const string& settingName, int& output);
```

虽然这些方法可行，但 C++ 标准库提供了一个更好的替代方案：`std::optional<>`。这种词汇类型将使你的函数声明更加清晰易读。

注意

词汇类型，特别是 `std::optional<>`，在本书后半部分定义你自己的类时同样非常有用。例如，一个 `Car` 对象可以有一个 `optional<SpareTire>`，一个 `Person` 对象可以有一个 `optional<string>` 作为中间名，或者一个 `Boat` 对象可以有一个 `optional<Engine>`。不过，现在我们仅通过函数来演示这些新的词汇类型。

### std::optional

标准库提供了 `std::optional<>`，旨在替代我们之前展示的所有可选值的隐式编码方式。使用这种词汇类型，任何可选输入或输出都可以通过 `std::optional<>` 显式声明，如下所示：

```
std::optional find_last(const std::string& s, char c, std::optional startIndex);
std::optional read_int_setting(const std::string& file, const std::string& setting);
```

现在，所有可选输入和输出都在函数原型的代码层面被显式标记出来。不再需要额外的文档或查看实现来了解哪些是可选的。结果是清晰、自文档化的函数声明。你的代码立即变得更容易理解和使用。

注意

`std::optional<>` 是一个类模板，就像 `std::vector<>` 和 `std::array<>` 一样。你可以用任何类型 `T` 实例化它，从而得到该类型的一个新的可选版本。稍后你将学习如何创建自己的类模板，但使用一个类模板应该不再有任何问题。

让我们通过一些实际代码来看看 `std::optional<>` 的基本用法：

```
// Ex9_01.cpp - 使用 std::optional
import std;
std::optional find_last(
const std::string& string, char to_find,
std::optional start_index = std::nullopt); // 或：... start_index = {});
int main()
{
const auto string{ "Growing old is mandatory; growing up is optional." };
const std::optional found_a{ find_last(string, 'a') };
if (found_a)
std::println("Found the last a at index {}", *found_a);
const auto found_b{ find_last(string, 'b') };
if (found_b.has_value())
std::println("Found the last b at index {}", found_b.value());
// 下面这行会报错（无法将 optional 转换为 size_t）
// const std::size_t found_c{ find_last(string, 'c') };
const auto found_early_i{ find_last(string, 'i', 10) };
if (found_early_i != std::nullopt)
std::println("Found an early i at index {}", *found_early_i);
}
std::optional find_last(
const std::string& string, char to_find, std::optional start_index
)
{
// 以下代码不适用于空字符串
if (string.empty())
return std::nullopt;     // 或：'return std::optional{};'
// 或：'return {};'
// 确定后续循环的起始索引：
std::size_t index{ start_index.value_or(string.size() - 1) };
while (true)  // 这里永远不要使用 while (index >= 0)，因为 size_t 始终 >= 0！
{
if (string[index] == to_find) return index;
if (index == 0) return std::nullopt;
--index;
}
}
```

该程序产生的输出如下：

```
Found the last a at index 46
Found an early i at index 4
```

为了展示 `std::optional<>`，我们定义了一个之前用作示例的 `find_last()` 函数的变体。注意，由于 `find_last()` 使用无符号的 `size_t` 索引而非 `int` 索引，`-1` 作为第三个参数的默认值变得不那么明显。我们将其替换为一个等于 `std::nullopt` 的默认值。这个特殊常量由标准库定义，用于初始化尚未分配 `T` 值的 `optional<T>` 对象。稍后你将看到为什么这也是函数参数的一个有用默认值。

在函数原型之后，是程序的 `main()` 函数。在 `main()` 中，我们调用了三次 `find_last()`，在某个示例字符串中搜索字母 `'a'`、`'b'` 和 `'i'`。这些调用本身并没有什么特别之处。如果你想要一个非默认的起始索引，只需向 `find_last()` 传递一个数字，就像我们在第三次调用中所做的那样。编译器会隐式地将这个数字转换为 `std::optional<>` 对象，正如你所期望的那样。不过，如果你接受默认的起始索引，则可以省略相应的参数。默认参数值会负责创建一个空的 `optional<>`。

以下是 `main()` 函数中两个最有趣的要点：

*   如何检查 `find_last()` 返回的 `optional<>` 值是空的，还是被赋予了实际值
*   如何随后从该 `optional<>` 中提取这个值

对于前者，`main()` 按顺序展示了三种替代方案：让编译器将 `optional<>` 隐式转换为布尔值、调用 `has_value()` 函数，或者将 `optional<>` 与 `nullopt` 进行比较。对于后者，`main()` 展示了两种替代方案：你可以使用 `*` 运算符，或者调用 `value()` 函数。然而，直接将 `optional<size_t>` 返回值赋值给 `size_t` 是不可行的。编译器无法将 `optional<size_t>` 类型的值转换为 `size_t` 类型的值。

在 `find_last()` 的函数体中，除了空字符串和无符号索引类型带来的一些有趣挑战外，请特别注意与 `optional<>` 相关的另外两个方面。首先，注意返回值是直接的。要么返回 `std::nullopt`，要么返回一个实际值。编译器会将这两者都转换为合适的 `optional<>`。其次，我们在那里使用了 `value_or()`。如果 `optional<> start_index` 包含一个值，此函数将返回与 `value()` 相同的结果；如果不包含值，`value_or()` 则直接计算为你作为参数传入的值。因此，`value_or()` 函数是等效的 `if`-`else` 语句或条件运算符表达式（这些语句或表达式会先调用 `has_value()`，再调用 `value()`）的一个受欢迎的替代方案。

注意

`Ex9_01` 涵盖了关于 `std::optional<>` 的大部分知识。一如既往，如果你需要了解更多，请查阅你最喜欢的标准库参考文档。不过，有一点需要指出，除了 `*` 运算符，`std::optional<>` 还支持 `->` 运算符；也就是说，在下面的例子中，最后两条语句是等价的：

`std::optional<std::string> os{ "Falling in life is inevitable--staying down is optional." };if (os) std::println("{}", (*os).size());if (os) std::println("{}", os->size());`

请注意，虽然这种语法让 `optional<>` 对象看起来和用起来都像指针，但它们绝对不是指针。每个 `optional<>` 对象都包含赋值给它的任何值的一个副本，并且这个副本并不保存在自由存储区中。也就是说，复制指针不会复制它指向的值，而复制 `optional<>` 总是会复制存储在其中的整个值。

### std::expected

C++23 新增了 `std::expected<T,E>`，这是一种与 `std::optional<T>` 非常相似的词汇类型。一个典型的用途是从一个*预期*返回类型 `T` 值的函数中返回 `std::expected<T,E>`，但该函数偶尔可能无法做到这一点。与 `std::optional<T>` 的区别在于，`std::expected<T,E>` 永远不会为空。每当预期的 `T` 值缺失时，`std::expected<T,E>` 会携带一个类型为 `E` 的*错误*。当然，这个错误应该提供更多关于*为什么* `T` 值缺失的信息。至少，错误值是一些整型错误码（在 C 风格 API 中也广泛使用）。不过，理想情况下，错误对象应携带更多信息，这些信息可能有助于诊断甚至从错误中恢复（无法访问或已损坏的文件路径、无法到达的 URL、解析 XML 文件失败的行号，等等）。

注意

`std::expected<T,E>` 对象中的错误与我们在第 16 章讨论的异常密切相关。两者服务于完全相同的目的：不仅指示发生了意外/异常情况，而且理想情况下，还能告知出了什么问题、在哪里出问题以及为什么出错。两种错误报告方法各有千秋；没有一种是完美的。我们将由你来决定如何报告和处理错误（当然，是在阅读第 16 章之后）。不过，最重要的是，你要为你的应用程序制定一个一致且完整的错误处理策略。你用来报告错误的机制总是次于你投入精力编写系统化、健壮的错误处理代码的意愿。在每一个环节，你都必须问自己可能出什么问题，无论可能性有多小，并决定你的应用程序如何最好地应对。

下面这个在其他方面毫无意义的例子（在线版本见 `Ex9_02`）展示了 `std::expected<>` 的典型用法：

```
enum class Error { WhoopsADaisy, DisasterStruck, OhMy };
std::expected concoctSomeWhatchamacallit(int wobble)
{
if (wobble < 0)
return std::unexpected{ Error::WhoopsADaisy };/* 注意：不是 return Error::WhoopsADaisy;！ */
else
return std::string{ "Some superb doohickey" };
}
```

这里的主要要点是，虽然你可以从类型 `T` 的值（或任何可转换为类型 `T` 的值；例如，我们例子中的 `const char[]` 字面量首先需要转换为 `std::string` 对象）创建 `std::expected<T,E>`，但你*不能*直接从类型 `E` 的值创建 `std::expected<T,E>`。即使类型 `T` 和 `E` 之间没有歧义（如我们的例子所示），也不存在从 `E` 到 `std::expected<T,E>` 的隐式转换。相反，创建包含错误的 `std::expected<T,E>` 的推荐方法是创建一个 `std::unexpected<E>` 类型的值。

警告

与 `std::optional<T>` 不同，默认构造的 `std::expected<T,E>` 携带一个默认构造的 `T` 值。因此，对于 `std::optional<>`，像 `return {};` 这样的语句表示*失败*（它等价于 `return std::null_opt;`），而对于 `std::expected<T,E>`，它则表示*成功*（并且等价于 `return T{};`）！

除了能够携带错误之外，`std::expected<T,E>` 与 `std::optional<T>` 基本类似。例如，访问值的成员函数完全类似（`has_value()`、`value()`、`value_or()`、`*`、`->` 等）。只增加了一个额外的成员函数；你可以通过恰如其名的 `error()` 函数访问嵌入的错误值，前提是（且仅当）`has_value()` 为 `false`。一如既往，请查阅标准库参考文档以获取所有可用成员的完整列表。

## 字符串视图：新的常量字符串引用

从前一章中，你已经了解到，将输入参数按 `const` 引用传递而非按值传递的主要动机是避免不必要的复制。例如，过于频繁地复制较大的 `string` 对象，在时间和内存方面都可能变得相当昂贵。假设你有一个函数，它不会修改作为输入接收的字符串。那么，此时你的自然直觉应该是将相应参数声明为 `const string&`。例如，我们在 `Ex8_08` 的 `find_words()` 函数中就曾这样做过。

```cpp
void find_words(vector& words, const string& text, const string& separators);
```

然而，遗憾的是，`const string&` 参数并非完美无缺。虽然它们确实避免了复制 `std::string` 对象，但仍然存在一些缺点。为了说明原因，假设我们稍微修改一下 `Ex8_08` 中的 `main()` 函数，如下所示：

```cpp
int main()
{
    std::string text;       // 要搜索的字符串
    std::println("Enter some text terminated by *:");
    std::getline(std::cin, text, '*');
    // const std::string separators {" ,;:.\"!?'\n"};
    std::vector words;    // 找到的单词
    find_words(words, text, " ,;:.\"!?'\n"); /* 不再使用 'separators' 常量！ */
    list_words(words);
}
```

唯一的区别在于，我们不再将分隔符字符存储在一个单独的 `separators` 常量中。相反，我们直接将它们作为第三个参数传递给 `find_words()`。你可以轻松验证，这仍然可以编译并正确运行。

那么第一个问题是：*为什么*这能编译并运行？毕竟，`find_words()` 的第三个参数期望一个对 `std::string` 对象的引用，但我们现在传递的参数是一个类型为 `const char[]` 的字符串字面量——一个字符数组——因此它肯定不是一个 `std::string` 对象。自然，你会回想起前一章的答案：编译器一定应用了某种形式的隐式转换。也就是说，函数的引用实际上不会指向该字面量，而是指向编译器在内存中某个位置静默创建的某个*临时 `std::string` 对象*。（我们将在后续章节中详细解释对于非基本类型，这种转换是如何工作的。）在这种情况下，临时 `string` 对象将使用字符串字面量中所有字符的*副本*进行初始化。

作为细心的读者，你现在应该意识到为什么按 `const` 引用传递字符串存在一些缺陷。我们使用引用的动机是为了避免复制。但是，唉，当字符串字面量被传递给 `const` 引用到 `std::string` 的参数时，它们仍然会被复制。它们会被复制到由隐式转换产生的临时 `std::string` 对象中。

这就引出了本节的第二个也是真正的问题：我们如何创建那些从不复制输入字符串参数（甚至包括字符串字面量或其他字符数组）的函数？我们不想为此退回到使用 `const char*`。那样做不仅需要单独传递字符串的长度以避免总是扫描终止空字符，而且还会错过 `std::string` 提供的所有优秀且安全的函数。

答案在于 `std::string_view`，这是 `<string_view>` 模块中定义的一种类型。此类型的值在行为上类似于 `const std::string` 类型的值——注意这里的 `const`！——只有一个区别：创建 `string_view` 从不涉及复制任何字符。即使是从字符串字面量创建也是如此。它在内部仅使用字符串长度的副本和一个指向某个外部字符序列的指针。`string_view` 不关心字符本身存储在哪里：是在 `std::string` 对象内部、作为字符串字面量，还是作为普通的 C 风格字符串。对于 `string_view` 以及使用它的代码来说，这完全没有区别。从某种意义上说，`string_view` 抽象了你正在操作的具体文本数据类型，使你能够轻松编写一个单一函数，该函数可以高效且有效地处理此类输入。

> **提示**
>
> 对于输入字符串参数，始终使用 `std::string_view` 类型，而不是 `const std::string&`。（虽然使用 `const std::string_view&` 也没有问题，但你也可以按值传递 `std::string_view`。因为它不涉及复制整个字符数组，所以初始化或复制一个 `string_view` 非常廉价。）

由于 `string_view` 被设计为适用于字符串字面量，因此它们确实有一个重要的限制：底层字符串的字符*永远不能*通过 `string_view` 的接口进行修改。`string_view` 本质上是 `const` 的。即使是非常量的 `string_view` 也不允许你更改底层字符串的字符。套用“老板”的话来说，你可以查看，但不能触碰。但这通常已经足够了，正如下一节中的示例所证明的那样。

> **注意**
>
> 除了用于 `char` 元素字符串的 `std::string_view` 之外，还存在 `std::wstring_view`、`std::u8string_view`、`std::u16string_view` 和 `std::u32string_view`，用于宽字符或 Unicode 字符串的视图。由于它们都是同一个类模板（`std::basic_string_view<CharType>`）的实例化，因此它们的行为完全类似。

### 使用字符串视图函数参数

为了避免无意中复制字符串字面量和其他字符序列，`Ex8_08` 中的 `find_words()` 函数最好声明如下：

```cpp
void find_words(vector& words, string_view text, string_view separators);
```

`std::string_view` 类型大多可以作为 `const std::string&` 和 `const std::string` 的直接替代品。但在我们的示例中并非完全如此。巧合吗？当然不是！我们选择这个示例正是为了解释用 `string_view` 替换 `const std::string&` 可能出错的原因。为了让 `find_words()` 函数定义能够使用新的改进签名进行编译，你必须稍微修改它，如下所示（完整程序见 `Ex9_02.cpp`）：

```cpp
void find_words(vector& words, string_view text, string_view separators)
{
    size_t start{ text.find_first_not_of(separators) }; // 第一个单词起始索引
    size_t end{};                                       // 单词结束索引
    while (start != string_view::npos)                  // 查找单词
    {
        end = text.find_first_of(separators, start + 1);  // 查找单词结尾
        if (end == string::npos)                          // 是否找到分隔符？
            end = text.length();                            // 未找到，则设为文本末尾
        words.push_back(std::string{text.substr(start, end - start)});  // 存储单词
        start = text.find_first_not_of(separators, end + 1);           // 查找下一个单词的首字母
    }
}
```

我们必须做的修改在倒数第二条语句中，该语句原本不包含显式的 `std::string{` … `}` 初始化：

```cpp
words.push_back(text.substr(start, end - start));
```

然而，编译器会拒绝任何将 `std::string_view` 对象隐式转换为 `std::string` 类型值的操作（你可以试试！）。这种刻意限制背后的理由是，你通常使用 `string_view` 来避免字符串复制操作，而将 `string_view` 转换回 `std::string` 总是会涉及复制底层字符数组。为了防止你意外进行此操作，编译器不允许隐式进行这种转换。你必须始终显式地添加这种方向的转换。

> **注意**
>
> 还有另外两种情况，`string_view` 并不完全等同于 `const string`。首先，`string_view` 不提供将其转换为 `const char*` 数组的 `c_str()` 函数。幸运的是，它确实与 `std::string` 共享 `data()` 函数，在大多数情况下，该函数是等效的。其次，`string_view` 不能使用加法运算符（`+`）进行拼接。要在拼接表达式中使用 `string_view` 值 `my_view`，你必须先将其转换为 `std::string`，例如使用 `std::string{my_view}`。

### 一个恰当的动机

字符串字面量通常不大，因此你可能想知道复制它们是否真的那么重要。可能不是。但 `std::string_view` 可以从任何 C 风格字符数组创建，而该数组可以任意大。例如，在 `Ex9_02` 中，将 `separators` 参数改为 `string_view` 可能并没有带来太多好处。但对于另一个参数 `text`，它确实可以产生影响，如下代码片段所示：

```cpp
char* text = ReadHugeTextFromFile();     // 文本中最后一个字符是空字符 ('\0')
find_words(words, text, " ,;:.\"!?'\n");
delete[] text;
```

在这种情况下，假设 `char` 数组以空字符元素结尾，这是 C 和 C++ 编程中常见的约定。如果不是这种情况，你必须使用类似以下形式：

```cpp
char* text = ...;                        // 同样是大量字符...
std::size_t numCharacters = ...;         // 大量字符的数量
find_words(words, std::string_view{text, numCharacters}, " ,;:.\"!?'\n");
delete[] text;
```

无论哪种情况，关键在于，如果你使用 `std::string_view`，在将其传递给 `find_words()` 时，巨大的文本数组不会被复制，而如果使用 `const std::string&`，则会被复制。

## Span：新的引用向量或数组的方式

在 `Ex8_14` 中，你可能已经注意到前两个 `largest()` 函数都计算相同元素类型 `double` 序列的最大值。为了唤起你的记忆，以下是它们的函数原型：

```cpp
double largest(const std::vector& data);
double largest(const double data[], std::size_t count);
```

除了一个操作普通数组，另一个操作 `vector` 之外，这两个函数几乎没有区别。

当时，我们指出函数模板可以解决重复的函数重载问题。我们将在下一章讨论这一点。但对于这种特定情况——针对具有相同元素类型的序列的函数重载，C++20 提供了一种有趣的替代方案，称为 *spans*。`std::span<T>` 类模板允许你引用任何连续的 `T` 值序列——无论是 `std::vector<T>`、`std::array<T,N>` 还是 C 风格数组——而无需指定具体的数组或容器类型。

让我们通过一个示例来具体说明。你可以将 `Ex8_14` 中上述两个 `largest()` 的重载替换为单个重载，如下所示（另请参见 `Ex9_03`）：

```cpp
// double largest(const std::vector& data);
// double largest(const double data[], std::size_t count);
double largest(std::span data);
```

除了签名之外，你可以像之前为 `std::vector<double>` 实现重载一样，完全实现这个新函数：

```cpp
// 查找 double 值序列中的最大值
double largest(std::span data) /* 注意：签名尚不理想：请参见后文 */
{
    double max {data[0]};
    for (auto value : data)
        if (max < value) max = value;
    return max;
}
```

换句话说，你不仅可以在基于范围的 `for` 循环中使用 span，它们还提供了方括号运算符 `[]`，允许你通过索引访问单个元素。与 `string_view` 对象一样，`span<>` 对象可以非常高效地按值传递给函数。

> **注意**
>
> 除了范围支持和方括号运算符外，`std::span<>` 还提供了你从 `std::array<>` 和 `std::vector<>` 中已知的各种其他函数：`size()`、`empty()`、`data()`、`front()` 和 `back()`。其他函数，例如用于创建子 span 的几个成员，是 `span<>` 特有的。你可以查阅标准库参考以获取完整的成员列表。

有了这个新的 `largest()` 重载，`Ex8_14` 的 `main()` 函数几乎不需要更改。只有表达式 `largest(array, std::size(array))` 需要修改，因为 `largest()` 现在期望一个单一的 `span` 对象作为输入，而不是指针和大小。幸运的是，从指针-大小对创建 `span` 非常简单。完整写出的更新后的输出语句如下所示：

```cpp
double array[] {1.5, 44.6, 13.7, 21.2, 6.7};
// ...
std::println("The largest of array is {}",
    largest(std::span{ array, std::size(array) }));
```

哎呀！这太冗长了。幸运的是，你可以省略参数类型，仅使用花括号初始化器来调用 `largest()`，如下所示：

```cpp
std::println("The largest of array is {}", largest({ array, std::size(array) }));
```

编译器知道它必须在此处创建一个 `span` 对象，因为对应的函数重载是唯一一个可以使用此花括号初始化器的重载。

但你还可以使用更短的表达式。由于编译器知道 `array` 的大小——它是一个类型为 `double(&)[5]` 的引用变量——因此大小参数是多余的。

```cpp
std::println("The largest of array is {}", largest(array));
```

仅当第一个参数是类型为 `T*` 或 `const T*` 的指针变量时，才需要额外的大小参数来创建 `span<T>` 对象，因为编译器无法从中为你推导出大小。

### 通过跨度进行写入

从概念上讲，`span<T>` 和 `string_view` 之间有一个显著区别：与 `string_view` 不同，`span<T>` 允许你重新赋值或更改底层数组中的元素。我们可以通过以下代码片段来说明这一点：

```cpp
std::vector my_vector{ 0, 2, 15, 16, 23, 42 };
std::span my_span(my_vector);
my_span.front() = 4;
my_span[1] *= 4;
std::println("{}, {}", my_vector[0], my_vector[1]);  // 4, 8
```

`std::span<T>` 的 `front()`、`back()` 和 `operator[]` 成员都返回 `T&` 引用，指向底层数组的非 `const` 元素。这允许你赋值或更改这些元素。回想一下，`string_view` 无法实现等效操作（毫无疑问，因为 `string_view` 底层的字符数组通常是字符串字面量）：

```cpp
std::string my_string{
    "Don't accept the limitations of other people who claim things are 'unchangeable'. "
    "If it's written in stone, bring your hammer and chisel."
};
std::string_view my_string_view{ my_string };
// my_string_view[0] = 'W';   /* 错误：my_string_view[0] 返回 const char& */
```

> **注意**
>
> 虽然 `span<>` 允许你重新赋值或以其他方式更改元素，但它不允许你添加或删除任何元素。也就是说，`span<>` 不提供诸如 `push_back()`、`erase()` 或 `clear()` 之类的成员。否则，`span<>` 将永远无法为 C 风格数组或 `std::array<>` 对象创建。

### 常量元素的跨度

你可以修改 `span<T>` 所支持的元素这一事实意味着，你不应该能够从例如 `const` 容器创建它。如果可以，这个 `span<>` 将提供一个后门来修改 `const` 容器的元素。你可以尝试编译以下代码片段来验证（它会失败）：

```
const std::vector my_const_vector{ 4, 8, 15, 16, 23, 42 };
std::span my_span(my_const_vector);  // 不应编译！
my_span[3] = 100;                            // 原因：这应该是不可能的...
```

不幸的是，这给我们在 `Ex9_03.cpp` 中创建的 `largest()` 函数带来了一个看似严重的问题。为了唤起你的记忆，以下是它的声明：

```
double largest(std::span data);
```

因为无法从 `const vector` 创建 `span<double>`，所以 `Ex9_03` 的 `largest()` 函数实际上完全不能替代原来的两个函数重载。例如，对于本节前面定义的 `my_const_vector`，以下调用将无法工作：

```
auto max{ largest(my_const_vector) };  // 无法编译！
```

幸运的是，解决方案很简单。要替换 `const vector<T>&`，你应该使用 `span<const T>` 而不是 `span<T>`。也就是说，你应该使用一个常量元素的跨度。`span<const T>` 的所有元素访问函数（包括 `[]` 运算符）都返回 `const T&` 引用，即使原始数组或容器是非 `const` 的。以下代码片段说明了这一点。

```
std::vector my_vector{ 4, 8, 15, 16, 23, 42 };
std::span my_const_span(my_vector);
// my_const_span[3] = 100;             // 无法编译！
```

注意
因此，`std::string_view` 与 `std::span<const char>` 最为相似。关键区别在于 `std::string_view` 提供了专为处理字符串而设计的额外成员函数。

`largest()` 函数的正确原型如下：

```
double largest(std::span data);
```

除了其签名之外，函数的定义不需要其他更改。你可以在 `Ex9_03A.cpp` 中找到生成的程序。

提示
使用 `span<const T>` 代替 `const vector<T>&`。类似地，使用 `span<T>` 代替 `vector<T>&`，除非你需要插入或删除元素。

### 固定大小的跨度

你还可以使用 `span<>` 类模板编写一个可以操作固定大小数组的泛型函数。你所要做的就是将这个固定大小作为第二个参数添加到模板中。例如，你可以将 `Ex8_09A`、`Ex8_09B` 和 `Ex8_09C` 中不同的 `average10()` 函数替换为如下单个函数：

```
// double average10(const double (&values)[10]);
// double average10(const std::array& values);
double average10(std::span values);
```

编写函数定义应该很简单，因此我们将其留作练习。

提示
使用 `span<T,N>` 代替 `array<T,N>&` 或 `T(&)[N]`，使用 `span<const T,N>` 代替 `const array<T,N>&` 或 `const T(&)[N]`。

## 摊要

本章篇幅较短，向你介绍了现代标准库提供的一些词汇类型：`std::optional<>`、`std::expected<>`、`std::string_view` 和 `std::span<>`。

总结如下：

*   使用 `std::optional<>` 来表示那些可能存在也可能不存在，但无需进一步解释其缺失原因的值。例如，函数的可选输入，或者返回空值相当正常的函数结果（如 `Ex9_01` 中的 `find_last()`）。

*   使用 `std::expected<>` 来表示那些通常可用，但在意外（通常是错误）情况下可能缺失的值。在后一种情况下，嵌入在 `std::expected<>` 对象中的错误值为其使用者提供了诊断甚至从意外情况中恢复的手段。

*   使用 `std::string_view` 代替 `const std::string&`，以避免无意中复制字符串字面量或其他字符数组。

*   使用 `std::span<const T>` 代替例如 `const std::vector<T>&` 参数，以使同一个函数也能适用于 C 风格数组、`std::array<>` 对象等。

*   类似地，使用 `std::span<T>` 代替 `std::vector<T>&` 参数，除非你需要添加或删除元素的能力。

*   使用 `std::span<`(`const`) `T,N>` 代替 (`const`) `std::array<T,N>&` 参数，以使同一个函数也能适用于 C 风格数组（或你知道至少包含 `N` 个元素的其他容器）。

## 练习

这些练习让你能够尝试本章所学的一些内容。如果遇到困难，请回顾本章寻求帮助。如果仍然卡住，你可以从 Apress 网站 ([`https://www.apress.com/gp/services/source-code`](https://www.apress.com/gp/services/source-code)) 下载解决方案，但这应该是最后的手段。

练习 9-1. 修改 `Ex9_01` 以使用 `std::string_view`。

练习 9-2. 修改 `Ex8_11` 以使用 `std::string_view`。

练习 9-3. 修改 `Ex8_13` 以使用词汇类型。

练习 9-4. 每当你阅读或编写代码时，“如果……会怎样？”应该是你首先想到的问题。例如，考虑 `Ex9_03` 中的 `largest()` 函数。它首先访问 `data[0]`。但如果 `data` 是空的呢？在这种情况下，你有几个选择。

首先，你可以添加一条代码注释，指定 `data` 不能为空。这被称为*前置条件*。作为调用者违反前置条件会导致未定义行为。一旦违反前置条件，一切皆有可能——或者，正如埃利·古尔丁所说：任何事情都可能发生（包括崩溃）。

其次，你可以为这种边界情况想出一个合理的行为。为函数在输入为空时能计算出的某个结果。比如说，空数组的 `largest()` 返回一个非数字值？

这两种选择有时都是可行的。但是，本着本章的精神，你能想出第三种替代方案吗？

练习 9-5. 按照承诺，编写 `Ex8_09A`、`Ex8_09B` 和 `Ex8_09C` 的另一个变体，这次 `average10()` 函数使用本章介绍的其中一种词汇类型。证明这个函数既可以用于固定大小的 C 风格数组，也可以用于 `std::array<>` 容器，并且仅适用于包含十个元素的数组。

练习 9-6. 假设你有一个 `vector<>`，并且你确切地知道它恰好包含十个元素（或至少十个元素）。那么，你能调用上一个示例中的 `average10()` 函数来计算这十个元素（或前十个元素）的平均值吗？显然不能直接调用，但这是可能的！毕竟，所有必要的数据（十个连续元素）都存在于 vector 中。你可能需要查阅标准库参考文档。

脚注 1