# 6. 字符与字符串

## 字符串 `<string>`

C++ 支持 *C 风格字符串*——以空字符（`'\0'`，ASCII 码为零）结尾的普通 C 风格字符数组。C 标准库提供了多个头文件，其中包含用于操作此类字符串的函数。然而，直接使用 C 风格字符串存在严重缺陷。与使用普通数组类似（相比于使用例如 `std::vector`），C 风格字符串不知道自身大小，并且需要你自行分配所需内存。同时，你还需要确保这些 C 风格字符串始终正确以空字符结尾。因此，我们建议你不要直接使用 C 风格字符串，而应使用 C++ 标准库提供的类似容器的抽象。

`<string>` 头文件定义了四种不同的字符串类型，每种对应一种不同的类 `char` 类型：

|   | 字符串类型 | 字符类型 | 典型字符大小 |
|---|------------|----------|--------------|
| 窄字符串 | `std::string` | `char` | 8 位 |
| 宽字符串 | `std::wstring` | `wchar_t` | 16 或 32 位 |
| UTF-16 字符串 | `std::u16string` | `char16_t` | 16 位 |
| UTF-32 字符串 | `std::u32string` | `char32_t` | 32 位 |

第一列中的名称仅为指示性，因为字符串对于其所包含的类 `char` 项（技术上称为*代码单元*）所使用的字符编码完全无关。例如，窄字符串可用于存储 ASCII 字符串，也可用于存储使用 UTF-8 或 DBCS 编码的字符串。

在本节中，我们将主要使用 `std::string`。但所有内容同样适用于其他所有类型。除非另有说明，后续章节讨论的区域设置和正则表达式功能仅要求为窄字符串和宽字符串实现。

所有四种字符串类型都是同一个类模板 `std::basic_string<CharT>` 的实例化。`basic_string<CharT>` 本质上是一个 `vector<CharT>`，并附加了一些函数和重载，以方便常见的字符串操作或与 C 风格字符串（`const CharT*`）兼容。`vector` 的所有成员也适用于字符串，但放置函数（对字符用处不大）除外。这意味着，与 .NET、Python 和 Java 等其他主流语言不同，C++ 中的字符串是可变的。这也意味着，例如，字符串可以轻松地与第 4 章中介绍的所有算法一起使用：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figa_HTML.png](img/417649_2_En_6_Figa_HTML.png)

本节剩余部分将重点介绍字符串相对于 `vector` 所增加的功能。关于字符串与 `vector` 共有的函数，请参考第 3 章。需要注意的一点是，字符串特有的函数和重载大多基于索引而非迭代器。例如，上例中的最后三行可以更方便地写成：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figb_HTML.png](img/417649_2_En_6_Figb_HTML.png)

或

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figc_HTML.png](img/417649_2_En_6_Figc_HTML.png)

在使用字符串索引时，与 `end()` 迭代器等价的是 `basic_string::npos`。这个常量始终用于表示半开区间（即表示“直到字符串末尾”），并且，正如你接下来将看到的，它还被用作 `find()` 类函数的“未找到”返回值。

### 在字符串中搜索

字符串提供了六个成员函数来搜索子串或字符：`find()` 和 `rfind()`、`find_first_of()` 和 `find_last_of()`，以及 `find_first_not_of()` 和 `find_last_not_of()`。它们总是成对出现：一个从前向后搜索，一个从后向前搜索。所有这些函数都具有以下形式的五个相同重载：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figd_HTML.png](img/417649_2_En_6_Figd_HTML.png)

大多可选的 `pos` 参数是搜索开始的索引。对于向后搜索的函数，`pos` 的默认值是 `npos`。

要搜索的模式可以是单个字符或字符串，后者可以表示为 C++ 字符串、以空字符结尾的 C 字符串、使用前 `n` 个值的字符缓冲区，或字符串视图（C++17 的 `string_view` 类型将在本章后面讨论）。(`r`)`find()` 函数搜索完整模式的出现，而 `find_xxx_of()` / `find_xxx_not_of()` 系列函数搜索模式中出现/未出现的任何单个字符。结果是从开头或末尾开始的第一次出现的（起始）索引，如果未找到匹配项，则为 `npos`。

#### 提示

从 C++17 开始，`<algorithm>` 头文件提供了更高效的查找子串算法。这些将在第 4 章中解释。

### 修改字符串

要修改字符串，你可以使用 `vector` 中已知的所有成员，包括 `erase()`、`clear()`、`push_back()` 等（参见第 3 章）。额外的函数或具有字符串特定重载的函数包括 `assign()`、`insert()`、`append()`、`+=` 和 `replace()`。它们的行为应该显而易见；只有 `replace()` 可能需要一些解释。不过，首先，让我们介绍一下这五个函数所具有的大量有用重载。它们通常具有以下形式：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Fige_HTML.png](img/417649_2_En_6_Fige_HTML.png)

对于移动字符串，也定义了 `assign(string&&)`。由于 `+=` 运算符本质上只有一个参数，因此自然只可能使用 C++ `string`、C 风格字符串和初始化列表重载。

与 `vector` 中的对应函数类似，对于 `insert()`，标记为 `(*)` 的重载返回的是 `iterator` 而非 `string`。可能出于同样的原因，`insert()` 函数还有以下两个额外的重载：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figf_HTML.png](img/417649_2_En_6_Figf_HTML.png)

只有 `insert()` 和 `replace()` 需要 `Position`。对于 `insert()`，这通常是一个索引（`size_t`），但最后两个重载除外，它们使用迭代器（再次类似于 `vector::insert()`）。对于 `replace()`，`Position` 是一个范围，可以使用两个 `const_iterator`（不适用于 `substring` 重载）或使用起始索引和长度（不适用于最后两个重载）来指定。

换句话说，`replace()` 并不像你可能期望的那样，将给定字符或字符串的出现替换为另一个。相反，它将指定的子范围替换为一个新的序列——一个字符串、子串、填充模式等——其长度可能不同。你之前看到了一个使用它的例子（2 是被替换范围的长度）：

```cpp
s.replace(s.find("be"), 2, "are");
```

要替换子串或给定模式的所有出现，你可以使用正则表达式和本章后面解释的 `std::regex_replace()` 函数。要替换单个字符，第 4 章中的通用 `std::replace()` 和 `replace_if()` 算法也是一个选择。

最后一个与 `vector` 对应函数有显著区别的修改函数是 `erase()`：除了两个基于迭代器的重载之外，它还有一个使用索引的重载。使用它可以擦除尾部或子范围，或者，如果你愿意，可以 `clear()` 它：

```cpp
string& erase(size_t pos = 0, size_t len = npos);
```

### 构造字符串

除了创建空字符串的默认构造函数外，该构造函数与上一小节中的函数具有相同的七个重载，当然还包括一个用于 `string&&` 的重载。（与其他容器一样，所有字符串构造函数也有一个用于自定义分配器的可选参数，但这仅用于高级用途。）

从 C++14 开始，各种字符类型的 `basic_string` 对象也可以通过附加后缀 `s` 从相应的字符串字面量构造。该字面量运算符定义在 `std::literals::string_literals` 命名空间中：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figg_HTML.png](img/417649_2_En_6_Figg_HTML.png)

### 字符串长度

要获取 `string` 的长度，你可以使用典型的容器成员 `size()` 或其特定于字符串的别名 `length()`。两者都返回字符串包含的类 `char` 元素的数量。但请注意：C++ 字符串对所使用的字符编码是不可知的，因此它们的长度等于技术上所谓的*代码单元*数量，这可能大于*码点*或*字符*的数量。并非所有字符都表示为单个代码单元的著名编码是可变长度的 Unicode 编码 UTF-8 和 UTF-16：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figh_HTML.png](img/417649_2_En_6_Figh_HTML.png)

获取码点数量的一种方法是首先转换为 UTF-32 编码的字符串，使用本章后面介绍的字符编码转换工具。

### 复制（子）字符串

另一个具有字符串特定别名的 `vector` 函数（除了 `size()`）是 `data()`，其等价形式为 `c_str()`。两者都返回指向内部字符数组的 `const` 指针（不进行复制）。要改为将字符串复制到 C 风格字符串，请使用 `copy()`：

```cpp
size_t copy(char* out, size_t len, size_type pos = 0) const;
```

这将从 `pos` 开始的 `len` 个 `char` 值复制到 `out`。也就是说，它也可以用于复制子字符串。要创建子字符串作为 C++ 字符串，请使用 `substr()`：

```cpp
string substr(size_t pos = 0, size_t len = npos) const;
```

### 比较字符串

字符串可以使用非成员比较运算符（`==`、`<`、`>=` 等）或其 `compare()` 成员与其他 C++ 字符串或 C 风格字符串进行字典序比较。后者是一个所谓的*三路比较*函数，具有如下列出的多个重载。带有 `std::string` 的重载也适用于 `string_view` 参数（`string_view` 将在下一节中解释）：

```cpp
int compare(const string& str) const noexcept;
int compare(size_type pos1, size_type n1, const string& str
[, size_type pos2, size_type n2 = npos]) const;
int compare(const char* s) const;
int compare(size_type pos1, size_type n1, const char* s
[, size_type n2]) const;
```

`pos1`/`pos2` 是第一个/第二个字符串中比较应开始的位置，`n1`/`n2` 是要从第一个/第二个字符串比较的字符数。如果两个字符串相等，则返回值为零；如果第一个字符串小于/大于第二个字符串，则返回值为负数/正数。

#### 注意

将三路比较函数误认为是检查相等性的函数是一个常见错误，如下面的代码片段所示：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figi_HTML.png](img/417649_2_En_6_Figi_HTML.png)

这会产生与预期相反的效果。如果两个字符串相等，`compare()` 计算结果为零，如果转换为布尔值，则变为 `false`。

## 字符串视图 ![../images/417649_2_En_6_Chapter/417649_2_En_6_Figj_HTML.gif](img/417649_2_En_6_Figj_HTML.gif) `<string_view>`

`std::string_view` 充当字符序列的非拥有、只读视图，功能上几乎等同于 `const std::string&` 类型的引用。主要区别在于，使用 `std::string_view` 时，你永远不会无意中复制底层字符序列。考虑这个提取给定文件名扩展名的函数（为简单起见，假设总是存在扩展名）：

```cpp
std::string extension(const std::string& fileName) {
return fileName.substr(fileName.rfind('.') + 1);
}
```

要计算 `extension("my_pic.png")`，至少复制了两个字符序列：首先将 `"my_pic.png"` 复制到与 `fileName` 参数绑定的临时 `std::string` 对象中，然后将 `"png"` 复制到从函数返回的 `std::string` 对象中。当然，对于这个玩具示例，不必要地复制只读输入字符串的开销完全可以忽略不计，但通常这种成本可能很显著。

传统上，避免此类开销涉及为字符串字面量、C 风格空终止字符串等添加多个重载。这不仅意味着更多的工作，而且这些重载也无法访问 `std::string` 提供的便捷成员函数（例如 `substr()` 和 `rfind()`）。

从 C++17 开始，你可以简单地编写如下所示的 `extension()` 函数：

```cpp
std::string_view extension(std::string_view fileName) {
return fileName.substr(fileName.rfind('.') + 1);
}
```

现在 `extension("my_pic.png")` 不再复制任何字符序列。并且这个相同的函数同样适用于 `std::string` 或 C 风格 `char*` 指针。

#### 注意

`const std::string_view&` 作为参数类型也可以。但由于 `string_view` 通常只保存一个指针和一个大小，复制 `string_view` 的成本足够低，可以通过值传递它们。

`string_view` 对象只有允许你*查看*字符串的 `const` 方法，仅此而已。也就是说，你不能通过其接口修改底层字符数组。尽管如此，因为它可以避免不必要的复制，且几乎没有成本，通常应优先使用 `std::string_view` 而不是 `const std::string&` 类型的引用。它几乎总是 `const std::string&` 的直接替代品，除了以下细微差别：

*   `string_view` 不提供 `c_str()`，只提供 `data()`。原因是与 `string` 不同，`string_view` 并不总是指向在 `data()` + `size()` 处有空终止符的缓冲区。

*   从 `string_view` 创建 `string` 对象需要显式构造（以避免无意中的复制）。反过来，`string` 对象会隐式转换为 `string_view`（得益于 C++17 中添加的转换运算符）。

*   `string_view` 提供 `remove_prefix(`*n*`)` 和 `remove_suffix(`*n*`)` 成员函数，用于创建新的 `string_view`，分别表示从开头或结尾移除 *n* 个字符的子字符串。

要从字符串字面量创建 `string_view`，你可以使用定义在 `std::literals::string_view_literals` 命名空间中的 `""sv` 字面量运算符。与往常一样，`literals` 和 `string_view_literals` 都是内联命名空间：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figk_HTML.png](img/417649_2_En_6_Figk_HTML.png)

#### 注意

`string_view` 不会复制或取得底层字符数组的所有权。你有责任确保此字符数组的生命周期长于 `string_view`。为纯字符串字面量创建 `string_view` 始终是安全的。

`<string_view>` 头文件还定义了 `std::wstring_view`、`u16string_view` 和 `u32string_view`，用于对由 `char` 以外的字符类型组成的字符串和字符序列提供不可修改的视图。与往常一样，所有四种 `string_view` 类型都是 `basic_string_view<CharT>` 模板实例化的别名。

## 字符分类 `<cctype>`、`<cwctype>`

`<cctype>` 和 `<cwctype>` 头文件提供了一系列函数，分别用于对 `char` 和 `wchar_t` 字符进行分类。这些函数是 `std::is`*类别*`(int)` 和 `std::isw`*类别*`(wint_t)`，其中*类别*对应表 6-1 中的某个值（`wint_t` 是整数类型的别名）。如果给定字符属于该类别，所有函数均返回非零的 `int` 值，否则返回零。

表 6-1.

12 种标准字符类别

| 类别 | 描述 |
| --- | --- |
| `cntrl` | 控制字符：所有非`print`字符。包括‘`\0`’、‘`\t`’、‘`\n`’、‘`\r`’等。 |
| `print` | 可打印字符：数字、字母、空格、标点符号等。 |
| `graph` | 有图形表示的字符：除‘ ’之外的所有`print`字符。 |
| `blank` | 在一行内分隔单词的空白字符。至少包括‘ ’和‘`\t`’。 |
| `space` | 空白字符：至少包括所有`blank`字符、‘`\n`’、‘`\r`’、‘`\v`’和‘`\f`’。绝不会是`alpha`字符。 |
| `digit` | 十进制数字（`0`–`9`） |
| `xdigit` | 十六进制数字（`0`–`9`、`A`–`F`、`a`–`f`） |
| `alpha` | 字母字符。至少包括所有`lowercase`和`uppercase`字符，且绝不会是`cntrl`、`digit`、`punct`和`space`字符。 |
| `lower` | 小写`alpha`字母（默认语言环境下为`a`–`z`） |
| `upper` | 大写`alpha`字母（默认语言环境下为`A`–`Z`） |
| `alnum` | 字母数字字符：所有`alpha`和`digit`字符的并集。 |
| `punct` | 标点符号（默认语言环境下为 ``! " # $ % & ' ( ) * + , - . / : ; < = > ? @ [ \ ] ^ _ ` { &#124; } ~``）。绝不会是`space`或`alnum`字符。 |

相同的头文件还提供了 `tolower()` / `toupper()` 和 `towlower()` / `towupper()` 函数，用于大小写字符之间的转换。字符同样使用 `int` 和 `wint_t` 表示。如果转换未定义或不可能，这些函数会直接返回其输入值。

所有字符分类和转换函数仅针对可分别表示为 `unsigned char` / `wchar_t` 的 `int` / `wint_t` 输入，以及宏 `EOF` / `WEOF` 的值进行定义。后两个宏展开为用于表示文件或流结束的（负）整数（`EOF` 是 *end-of-file* 的缩写）。

所有这些函数的具体行为取决于当前生效的 C 语言环境。语言环境将在本章后面详细解释，但本质上这意味着当前的语言和区域设置可能导致被视为字母、小写、大写、数字、空白等的字符集不同。表 6-1 列出了不同字符类别之间的一般属性和关系，并给出了默认 `"C"` 语言环境下的一些示例。

### 注意

在本章后面的“本地化”部分，你会看到 `<locale>` 头文件也提供了一系列 `std::is`*类别*`()` 和 `std::tolower()` / `toupper()` 的重载（均以字符类型为模板），这些重载使用给定的 C++ `locale` 而非当前生效的 `C` 语言环境。

## 字符编码转换 `<locale>`、`<codecvt>`

### 注意

我们在本节中解释的大部分功能现已弃用。（具体来说，`<codecvt>` 头文件定义的三个转换类（表 6-3），以及 `<locale>` 中的 `std::wstring_convert` 和 `wbuffer_convert` 辅助类，已在 C++17 中弃用）。此外，主流实现对这些设施的支持从一开始就并不理想。因此，为了以可移植的方式操作 Unicode 编码文本，我们建议你改用第三方库。可行的候选方案包括功能强大的 ICU 库或 Boost.Locale。

*字符编码*决定了*码点*（许多但并非所有码点都是字符）如何表示为二进制的*码元*。示例包括 ASCII（使用 7 位码元的经典编码）、固定长度的 UCS-2 和 UCS-4 编码（分别使用 16 位和 32 位码元），以及三种主要的 Unicode 编码：固定长度的 UTF-32（每个码点使用单个 32 位码元）和可变长度的 UTF-8 与 UTF-16 编码（分别将每个码点表示为一个或多个 8 位或 16 位码元；UTF-8 最多 4 个码元，UTF-16 最多 2 个）。Unicode 以及各种字符编码和转换的细节足以写成一本书；我们在此解释你在实践中进行编码转换所需了解的内容。

包含底层编码转换逻辑的对象的类模板是 `std::codecvt<CharType1, CharType2, State>`（`cvt` 很可能是 `converter` 的缩写）。它定义在 `<locale>` 中（正如你在下一节中看到的，这实际上是一个*语言环境 facet*）。前两个参数是用于表示两种编码的码元的 C++ 字符类型。对于所有标准实例化，`CharType2` 都是 `char`。`State` 是一个高级参数，我们不再进一步解释（所有标准特化都使用来自 `<cwchar>` 的 `std::mbstate_t`）。

表 6-2 中列出的四个 `codecvt` 特化定义在 `<locale>` 中。此外，`<codecvt>` 头文件定义了表 6-3 中列出的三个 `std::codecvt` 子类。^(¹⁶) 对于这些子类，`CharT` 对应于 `codecvt` 基类的 `CharType1` 参数；如前所述，`CharType2` 始终是 `char`。

表 6-3.

`<codecvt>` 中定义的字符编码转换类

| `codecvt_utf8<CharT>` `codecvt_utf16<CharT>` | UCS-2（对于 16 位 `CharT`）或 UCS-4（对于 32 位 `CharT`）与 UTF-8/UTF-16 之间的转换。UTF-16 字符串也使用 8 位 `char` 表示，因此这适用于二进制 UTF-16 编码。 |
| `codecvt_utf8_utf16<CharT>` | UTF-16 与 UTF-8 之间的转换（`CharT` 必须至少为 16 位）。 |

表 6-2.

`<locale>` 中定义的字符编码转换类

| `codecvt<char,char,mbstate_t>` | 恒等转换 |
| `codecvt<char16_t,char,mbstate_t>` | UTF-16 与 UTF-8 之间的转换 |
| `codecvt<char32_t,char,mbstate_t>` | UTF-32 与 UTF-8 之间的转换 |
| `codecvt<wchar_t,char,mbstate_t>` | 本地宽字符编码与窄字符编码之间的转换（实现相关） |

虽然 `codecvt` 实例理论上可以直接使用，但使用来自 `<locale>` 的 `std::wstring_convert<CodecvtT, WCharT=wchar_t>` 类要容易得多。这个辅助类便于在 `char` 字符串和（通常更宽的）字符类型 `WCharT` 的字符串之间进行双向转换。尽管名称具有误导性（已过时），`wstring_convert` 也可以与 `u16string` 或 `u32string` 等进行相互转换，而不仅仅是 `wstring`。它提供了以下成员：

| 成员 | 描述 |
| --- | --- |
| (构造函数) | 存在接受指向现有 `CodecvtT` 指针（由 `wstring_convert` 接管所有权）和初始状态（不进一步讨论）的构造函数。两者均为可选。最后一个构造函数接受两个错误字符串：一个由 `to_bytes()` 在失败时返回，另一个由 `from_bytes()` 返回（后者可选）。 |
| `from_bytes()` | 将单个 `char` 或 `char` 字符串（C 风格的 `char*` 字符串、`std::string` 或由两个 `char*` 指针界定的序列）转换为 `std::basic_string<WCharT>` 并返回结果。失败时抛出 `std::range_error`，除非在构造时提供了错误字符串：在这种情况下，将返回该错误字符串。 |
| `to_bytes()` | 从 `WCharT` 到 `char` 的逆向转换，具有类似的重载。 |
| `converted()` | 返回上一次 `from_bytes()` 或 `to_bytes()` 转换处理的输入字符数。 |
| `state()` | 返回当前状态（主要是 `mbstate_t`：不进一步讨论）。 |

回顾 `std::string` 长度部分中的以下示例：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figl_HTML.png](img/417649_2_En_6_Figl_HTML.png)

要将此字符串转换为 UTF-32，你希望以下代码是可行的：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figm_HTML.png](img/417649_2_En_6_Figm_HTML.png)

不幸的是，这无法编译。对于在 `<codecvt>` 中定义的转换器子类，这可以编译。但 `codecvt` 基类的析构函数是 `protected`（像所有标准 locale 方面一样：稍后讨论），而 `wstring_convert` 的析构函数会调用它来删除其拥有的转换器实例。这个设计缺陷可以通过使用如下辅助包装器来规避：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Fign_HTML.png](img/417649_2_En_6_Fign_HTML.png)

为了使代码能够编译，^(¹⁷) 你需要将第一行替换为以下内容：

```
using cvt = Deletable<codecvt_utf8<wchar_t>>;
```

要使用这些转换器的潜在区域设置特定变体（请参阅下一节），请使用以下代码（除了 `""` 之外，也可以使用其他区域设置名称）：

```
using cvt = Deletable<codecvt_utf8<wchar_t>>;
std::wstring_convert<cvt> convertor(new cvt(""));
```

一个相关的类是 `wbuffer_convert<CodecvtT, WCharT=wchar_t>`，它包装了一个 `basic_streambuf<char>` 并使其充当 `basic_streambuf<WCharT>`（流缓冲区在第 5 章中进行了非常简要的解释）。`wbuffer_convert` 实例通过可选的 `basic_streambuf<char>*`、`CodecvtT*` 和状态来构造。包装缓冲区的获取器和设置器都称为 `rdbuf()`，并且可以使用 `state()` 获取当前转换状态。

以下代码构造了一个接受宽字符串但将其写入 UTF-8 编码文件的流（需要 `<fstream>`）：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figo_HTML.png](img/417649_2_En_6_Figo_HTML.png)

## 本地化 `<locale>`

日期、货币值和数字的文本表示受区域和文化惯例的支配。为了说明，以下三个句子是类似的，但使用了当地货币、数字和日期格式编写：

```
In the U.S., John Doe has won $100,000.00 on the lottery on 3/14/2015.
In India, Ashok Kumar has won ₹ 1,00,000.00 on the lottery on 14-03-2015.
En France, Monsieur Brun a gagné 100.000,00 € à la loterie sur 14/3/2015.
```

在 C++ 中，所有与以*区域设置特定*方式（即适应本地条件）处理文本相关的参数和功能都包含在 `std::locale` 对象中。这些不仅包括刚刚说明的数字值和日期的格式化，还包括区域设置特定的字符串排序和转换。

### 区域设置名称

标准 `locale` 对象由*区域设置名称*构造：

```
std::locale(const char* locale_name);
std::locale(const std::string& locale_name);
```

这些名称通常由两个字母的 ISO-639 *语言代码*后跟两个字母的 ISO-3166 *国家代码*组成。然而，确切的格式是平台特定的：例如，在 Windows 上，美式英语区域设置的名称是 `"en-US"`，而在基于 POSIX 的系统上则是 `"en_US"`。大多数平台支持，或者有时要求，额外的规范，例如区域代码、字符编码等。请查阅您平台的文档以获取支持的区域设置名称和选项的完整列表。

只有两个可移植的区域设置名称，`""` 和 `"C"`：

*   使用 `""`，您可以根据程序的执行环境（即操作系统）获取用户偏好的区域和语言设置来构造一个 `std::locale`。

*   `"C"` 区域设置表示*经典*或*中性*区域设置，这是所有 C 和 C++ 程序默认使用的标准化、可移植的区域设置。

使用 `"C"` 区域设置，前面的示例句子变为：

```
Anywhere, a C/C++ programmer may win 100000 on the lottary on 3/14/2015.
```

### 提示

当写入旨在供计算机程序读取的文件（配置文件、数字数据输出等）时，强烈建议您使用中性的 `"C"` 区域设置，以避免解析时出现问题。当向用户显示值时，您应该考虑使用基于用户偏好的区域设置（`""`）。

### 全局区域设置

活动的*全局区域设置*会影响各种格式化或解析文本的标准 C++ 函数，最直接的是本章后面讨论的正则表达式算法和在第 5 章中看到的 I/O 流。是存在一个程序范围的全局区域设置实例还是每个执行线程一个，这取决于实现。

全局区域设置始终以经典的 `"C"` 区域设置开始。要设置全局区域设置，您可以使用静态的 `std::locale::global()` 函数。要获取当前活动全局区域设置的副本，只需默认构造一个 `std::locale`。例如：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figp_HTML.png](img/417649_2_En_6_Figp_HTML.png)

### 注意

为避免竞态条件，标准 C++ 对象（例如新创建的流或 `regex` 对象）总是在构造时复制全局 `locale`。因此，调用 `global()` 不会影响现有对象，包括 `std::cout` 和 `<iostream>` 的其他标准流。要更改它们的区域设置，您必须调用它们的 `imbue()` 成员。

### 基本的 std::locale 成员

下表列出了 `std::locale` 提供的大多数基本函数，不包括复制成员。用于组合或自定义区域设置的更高级成员将在本节末尾附近讨论：

| 成员 | 描述 |
| --- | --- |
| `global()` | 用于设置活动全局区域设置的静态函数（前面已讨论）。 |
| `classic()` | 返回对经典 `"C" locale` 的常量引用的静态函数。 |
| `locale()` | 默认构造函数：创建全局区域设置的副本。 |
| `locale(name)` | 从区域设置名称构造，如前所述。如果传递了不存在的名称，则抛出 `std::runtime_exception`。 |
| `name()` | 返回区域设置名称（如果有）。如果 `locale` 表示自定义或组合的区域设置（稍后讨论），则返回 `"*"`。 |
| `==` / `!=` | 比较两个 `locale` 对象。自定义或组合的区域设置仅当它们是同一个对象或一个是另一个的副本时才相等。 |

### 语言环境刻面

从前一小节可以明显看出，`std::locale` 的公共接口提供的功能并不多。所有的本地化功能实际上都是以*刻面*的形式提供的。每个 `locale` 对象都封装了多个这样的刻面，可以通过 `std::use_facet<FacetType>()` 函数获取对它们的引用。下面的示例使用了经典语言环境的数字标点刻面，来打印该语言环境用于格式化浮点数的小数点符号：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figq_HTML.png](img/417649_2_En_6_Figq_HTML.png)

对于所有标准刻面，由 `use_facet()` 返回结果所引用的实例不能被复制、移动、交换或删除。该刻面由给定的 `locale`（共同）拥有，并会与拥有它的（最后一个）`locale` 一起被销毁。当请求一个给定的 `locale` 并未拥有的 `FacetType` 时，会抛出 `bad_cast` 异常。要验证某个刻面是否存在，可以使用 `std::has_facet<FacetType>()`。

### 注意

切勿执行类似 `auto& f = use_facet<...>(std::locale("..."));` 的操作：刻面 `f` 由临时的 `locale` 对象拥有，因此使用它很可能会导致程序崩溃。

默认情况下，`locale` 包含了本节后续介绍的所有刻面的特化版本，每个刻面至少针对 `char` 和 `wchar_t` 字符类型进行了特化（其他最低要求将在本节中讨论）。实现可能包含更多刻面，程序甚至可以自行添加自定义刻面，具体将在后文说明。

接下来，我们将按顺序讨论表 6-4 中列出的 12 个标准刻面类，并按类别分组进行介绍。之后，我们将展示如何组合不同语言环境的刻面以及如何创建自定义刻面。虽然这可能不是大多数程序员会经常使用的功能，但偶尔确实需要自定义刻面。无论如何，了解本地化的范围和各种影响是值得的，并且在开发显示或处理用户文本的程序（即大多数程序）时，应牢记这些知识。

表 6-4.

12 个基本刻面类概览（按类别分组）

| 类别 | 刻面 |
| --- | --- |
| 数值 | `numpunct<C>`, `num_put<C>`, `num_get<C>` |
| 货币 | `moneypunct<C, International>`, `money_put<C>`, `money_get<C>` |
| 时间 | `time_put<C>`, `time_get<C>` |
| 字符类型 | `ctype<C>`, `codecvt<C1, C2, State>` |
| 排序 | `collate<C>` |
| 消息 | `messages<C>` |

#### 数值格式化

`numeric` 和 `monetary` 类别的刻面遵循相同的模式：有一个 `punct` 刻面（*标点*的缩写）包含特定于语言环境的格式化参数，以及一个 `put` 刻面和一个 `get` 刻面，分别负责实际的值格式化和解析。后两个刻面主要用于第 5 章介绍的流对象。它们用于读写值的具体格式，由 `punct` 刻面中设置的参数以及使用流成员或流操纵器设置的其他参数共同决定。

##### 数值标点

`std::numpunct<CharT>` 刻面提供了用于检索以下与数值和布尔值格式化相关信息的功能：

*   `decimal_point()`：返回小数分隔符
*   `thousands_sep()`：返回千位分隔符字符
*   `grouping()`：返回一个编码了*数字分组*的 `std::string`
*   `truename()` 和 `falsename()`：返回表示布尔值的文本形式的 `basic_string<CharT>`

在本节开头的彩票示例中，数值 `100000.00` 使用了三种不同的语言环境进行格式化：“`100,000.00`”、“`1,00,000.00`”和“`100.000,00`”。前两种语言环境分别使用逗号（`,`）和点号（`.`）作为千位分隔符和小数分隔符，而第三种语言环境则正好相反。

`grouping()` 返回的数字被编码为一个 `char` 值序列，指示每个分组中的数字位数，从最右边分组中的位数开始。序列中的最后一个 `char` 也用于所有后续分组。例如，大多数语言环境将数字每三位一组，编码为 `"\3"`。（注意：不要使用 `"3"`，因为 `'3'` ASCII 字符对应的 `char` 值是 51；即 `'3' == '\51'`。）然而，对于印度语言环境，如“`1,00,000.00`”所示，只有最右边的分组包含三位数字；所有其他分组只包含两位。这被编码为 `"\3\2"`。要表示无限分组，可以在最后一个位置使用 `std::numeric_limits<char>::max()` 值。空的 `grouping()` 字符串表示根本不应使用任何分组，例如经典的 `"C"` 语言环境就是这种情况。

##### 数值的格式化和解析

`std::num_put` 和 `num_get` 刻面构成了第 5 章中描述的 `<<` 和 `>>` 流运算符的实现，并提供了两组具有以下签名的方法：

```
Iter put(Iter target, ios_base& stream, char fill, X value)
Iter get(Iter begin, Iter end, ios_base& stream, iostate& error, X& result)
```

这里 `X` 可以是 `bool`、`long`、`long long`、`unsigned int`、`unsigned long`、`unsigned long long`、`double`、`long double` 或 `void` 指针。对于 `get()`，`unsigned short` 和 `float` 也是可能的。这些方法要么格式化给定的数值 `value`，要么尝试解析范围 [`begin`, `end`) 内的字符。在这两种情况下，`ios_base` 参数都是对流的引用，从中获取语言环境和格式化信息（包括流的格式化标志和精度：参见第 [5 章）。

所有 `put()` 函数在写入格式化的字符序列后，简单地返回 `target`。如果格式化后的长度小于 `stream.width()`，则使用 `fill` 字符进行填充（填充规则参见第 5 章）。

如果解析成功，`get()` 会将数值存储到 `result` 中。如果输入与格式不匹配，`result` 会被设置为零，并且 `iostate` 参数中会设置 `failbit`（参见第 5 章）。如果解析后的值对于类型 `X` 来说太大/太小，也会设置 `failbit`，并且 `result` 会被设置为 `std::numeric_limits<X>::max()`/`lowest()`（参见第 1 章）。如果到达了输入的末尾（可能是成功或失败），则会设置 `eofbit`。函数会返回一个指向解析序列之后第一个字符的迭代器。

此处我们不展示示例代码，但这些刻面与接下来要介绍的货币格式化刻面类似，对于后者我们会提供一个完整的示例。

#### 货币格式化

##### 货币标点符号

`std::moneypunct<CharType, International=false>` 这一 facet 提供了用于获取以下货币值格式化相关信息的函数：

*   `decimal_point()`、`thousands_sep()` 和 `grouping()`：与之前看到的数字标点符号成员类似。
*   `frac_digits()`：返回小数点后的数字位数。典型值为 `2`。
*   `curr_symbol()`：如果模板参数 `International` 为 `false`，则返回货币符号，例如 `'€'`；如果 `International` 为 `true`，则返回国际货币代码（通常为三个字母）后跟一个空格，例如 `"EUR "`。
*   `pos_format()` 和 `neg_format()`：返回一个 `money_base::pattern` 结构（稍后讨论），描述正负货币值的格式化方式。
*   `positive_sign()` 和 `negative_sign()`：返回用于正负货币值的格式化 `string`。

后四个成员需要更多解释。它们使用了定义在 `std::money_base`（`moneypunct` 的基类）中的类型。`money_base::pattern` 结构定义为 `struct pattern{ char field[4]; }`，是一个包含四个 `money_base::part` 枚举值的数组，支持的值如下：

| part | 描述 |
| --- | --- |
| `none` | 可选的空白字符，但当 `none` 出现在最后时除外。 |
| `space` | 至少一个空白字符。 |
| `symbol` | 货币符号 `curr_symbol()`。 |
| `sign` | `positive_sign()` 或 `negative_sign()` 返回的第一个字符。其余字符出现在格式化货币值的末尾。 |
| `value` | 货币值。 |

例如，假设 `neg_format()` 的模式是 `{none, symbol, sign, value}`，货币符号是 `'$'`，`negative_sign()` 返回 `"()"`，并且 `frac_digits()` 返回 `2`。那么值 `-123456` 将被格式化为 `"$(1,234.56)"`。

#### 注意

对于美国和许多欧洲区域设置，`frac_digits()` 等于 `2`，这意味着未格式化的值应以美分而非美元或欧元表示。但情况并非总是如此：例如，对于日本区域设置，`frac_digits()` 为 `0`。

##### 货币值的格式化与解析

`std::money_put` 和 `money_get` 这两个 facet 处理货币值的格式化和解析，主要用于第 5 章讨论的 `put_money()` 和 `get_money()` I/O 操纵器。这些 facet 提供以下形式的方法：

```
Iter put(Iter target, bool intl, ios_base& stream, char fill, X value)
Iter get(Iter begin, Iter end, bool intl, ios_base& stream,
         iostate& error, X& result)
```

这里 `X` 是 `std::string` 或 `long double`。参数的行为和含义与之前讨论的 `num_put` 和 `num_get` 类似。如果 `intl` 为 `false`，则使用像 `$` 这样的货币符号；否则，使用像 `"USD "` 这样的字符串。

以下示例说明了如何使用这些 facet，尽管通常你只需使用 `std::put_money()` / `std::get_money()`（需要使用 `<cassert>` 和 `<sstream>`）：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figr_HTML.png](img/417649_2_En_6_Figr_HTML.png)

#### 时间和日期格式化

`std::time_get` 和 `time_put` 这两个 facet 处理时间和日期的解析与格式化，并为第 5 章中看到的 `get_time()` 和 `put_time()` 操纵器提供支持。它们提供具有以下签名的方法：

```
Iter put(Iter target, ios_base& stream, char fill, tm* value, const char* from, const char* to)
Iter put(Iter target, ios_base& stream, char fill, tm* value, char format, char modifier)
Iter get(Iter begin, Iter end, ios_base& stream, iostate& error,
         tm* result, const char* from, const char* to)
Iter get(Iter begin, Iter end, ios_base& stream, iostate& error,
         tm* result, char format, char modifier)
```

这里 `<format>` 可以是 `'const char* from, const char* to'`，指向一个使用与第 2 章中 `strftime()` 相同语法表示的时间格式化模式；或者是 `'char format, char modifier'`，一个带有可选修饰符的单一时间格式说明符。参数的行为和含义与数字和货币格式化 facet 类似。`std::tm` 结构也在第 2 章中解释。只有格式化模式中提到的传入 `tm` 的成员才会被使用/写入。

除了通用的 `get()` 函数外，`time_get` facet 还有一系列更受限的解析函数，它们都具有以下签名：

| 成员 | 描述 |
| --- | --- |
| `get_time()` | 尝试将时间解析为 `%H:%M:%S` 格式。 |
| `get_date()` | 尝试使用依赖于 facet 的 `date_order()` 成员值的格式来解析日期：`no_order`：`%m%d%y`，`dmy`：`%d%m%y`，`mdy`：`%m%d%y`，`ymd`：`%y%m%d`，或 `ydm`：`%y%d%m`。此 `date_order()` 枚举值反映了区域设置的 `%X` 日期格式。 |
| `get_weekday()` `get_monthname()` | 尝试解析工作日或月份的名称，可能是缩写形式。 |
| `get_year()` | 尝试解析年份。是否支持两位数的年份取决于你的实现。 |

```
Iter get_x(Iter begin, Iter end, ios_base& stream, iostate& error, tm*)
```

#### 字符分类、转换和转换

##### 字符分类与转换

`ctype<CharType>` 面片提供了一系列依赖于语言环境的字符分类与转换函数，包括之前见过的 `<cctype>` 和 `<cwctype>` 头文件中函数的等价实现。

在接下来列出的字符分类函数中，定义了一个位掩码类型 `ctype_base::mask` 的 12 个成员常量（`ctype_base` 是 `ctype` 的基类），每个字符类别对应一个。这些常量的名称与表 6-1 中给出的类别名称相同。虽然它们的值未指定，但 `alnum == alpha|digit` 且 `graph == alnum|punct`。下表列出了所有分类函数（输入字符范围使用两个 `CharType*` 指针 `b` 和 `e` 表示）：

| 成员 | 描述 |
| --- | --- |
| `is(mask, c)` | 检查给定字符 `c` 是否属于 `mask` 指定的任何字符类别。 |
| `is(b, e, mask*)` | 识别范围 [`b`, `e`) 中每个字符所属所有类别的完整 `mask` 值，并将结果存储到最后一个参数指向的输出范围中。返回 `e`。 |
| `scan_is(mask, b, e)` `scan_not(mask, b, e)` | 扫描字符范围 [`b`, `e`)，并返回指向第一个属于/不属于 `mask` 指定任何类别的字符的指针。如果未找到，则结果为 `e`。 |

相同的面片还提供以下转换函数：

| 成员 | 描述 |
| --- | --- |
| `tolower(c)` `toupper(c)` `tolower(b, e)` `toupper(b, e)` | 对单个字符（返回结果）或字符范围 [`b`, `e`)（原地转换；返回 `e`）执行大写转小写或小写转大写的转换。无法转换的字符保持不变。 |
| `widen(c)` `widen(b, e, o)` | 将 `char` 值转换为面片的字符类型，作用于单个字符（返回结果）或字符范围 [`b`, `e`)（转换后的字符放入从 `*o` 开始的输出范围；返回 `e`）。转换后的字符绝不会属于其源字符原本不属于的类别。 |
| `narrow(c, d)` `narrow(b, e, d, o)` | 转换为 `char`；与 `widen()` 相反。然而，仅对于 96 个*基本源字符*（除 `$`、`` ` `` 和 `@` 之外的所有 `space` 和 `printable` ASCII 字符），保证满足关系 `widen(narrow(c,0)) == c`。如果没有现成的转换字符可用，则使用给定的默认 `char d`。 |

`<locale>` 头文件为 `ctype` 面片中同样存在于 `<cctype>` 和 `<cwctype>` 中的函数定义了一系列便捷函数：`std::is`*class*`(c, locale&)`，其中 *class* 是表 6-1 中的名称，以及 `tolower(c, locale&)` / `toupper(c, locale&)`。例如，前一组函数的实现都具有以下形式：

```
template <class CharT>
bool isclass(CharT c, const std::locale& l) {
    return std::use_facet<ctype<CharT>>(l).is(class, c);
}
```

##### 字符编码转换

`std::codecvt` 面片在两种*字符编码*之间转换字符序列。这在之前的“字符编码转换”部分已有说明，因为这些面片在语言环境上下文之外也很有用。每个 `std::locale` 至少包含表 6-2 中列出的四个 `codecvt` 特化的实例，它们实现了可能依赖于语言环境的转换器。第 5 章的流在宽字符串和窄字符串之间转换时会隐式使用这些转换器。由于不推荐直接使用这些底层面片，此处不解释其成员。请始终使用“字符编码转换”部分讨论的辅助类。

## 字符串排序与哈希

`std::collate<CharType>` 面片实现了以下依赖于语言环境的字符串排序比较和哈希函数。所有字符序列均使用起始（包含）和结束（不包含）的 `CharType*` 指针指定：

| 成员 | 描述 |
| --- | --- |
| `compare()` | 依赖于语言环境的两个字符序列三路比较，如果第一个序列排在第二个之前则返回 -`1`，两者等价则返回 `0`，否则返回 `+1`。不一定与朴素的字典序序列比较相同。 |
| `transform()` | 将给定字符序列转换为特定的规范化形式，并以 `basic_string<CharType>` 形式返回。对两个转换后的字符串应用朴素的字典序排序（如使用它们的 `operator<`）会得到与对未转换序列应用面片的 `compare()` 函数相同的结果。 |
| `hash()` | 返回给定序列的 `long` 类型哈希值（哈希相关参见第 3 章），对于所有 `transform()` 得到相同规范化形式的序列，该哈希值相同。 |

`std::locale` 本身也是一个类似 `std::less<std::basic_string<CharT>>` 的函数对象（参见第 2 章），它使用其 `collate<CharT>` 面片的 `compare()` 函数比较两个 `basic_string<CharT>`。以下示例首先使用 `std::string` 的 `operator<` 对法语字符串进行排序，然后使用法语语言环境（要使用的语言环境名称与平台相关）。除 `<locale>` 外，此代码还需要 `<vector>`、`<string>` 和 `<algorithm>`：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figs_HTML.png](img/417649_2_En_6_Figs_HTML.png)

## 消息检索

`std::messages<CharT>` 面片有助于从消息目录中检索文本消息。这些目录本质上是将一系列整数映射到本地化字符串的关联数组。原则上，这可用于例如根据错误类别和代码检索翻译后的错误消息（参见第 8 章）。哪些目录可用以及它们如何组织完全取决于平台。有些平台使用标准化的消息目录 API（例如 POSIX 的 `catgets()` 或 GNU 的 `gettext()`），而其他平台可能不提供任何目录（Windows 通常就是这种情况）。该面片提供以下函数：

| 成员 | 描述 |
| --- | --- |
| `open(n,l)` | 基于给定的平台特定字符串 `n`（一个 `basic_string<CharT>`）并为给定的 `std::locale l` 打开一个目录。返回某个有符号整数类型 `catalog` 的唯一标识符。 |
| `get(c,set,id,def)` | 从具有给定 `catalog` 标识符 `c` 的目录中，检索由 `set` 和 `id`（两个 `int` 值，其解释与目录相关）标识的消息，并将其作为 `basic_string<CharT>` 返回。如果未找到此类消息，则返回 `def`。 |
| `close(c)` | 关闭具有给定 `catalog` 标识符 `c` 的目录。 |

## 组合与自定义语言环境

`<locale>` 库的构造在设计上非常灵活，便于组合或自定义语言环境面片。

### 组合 Facet

`std::locale` 提供了 `combine<FacetType>(const locale& c)`，它会返回调用 `combine()` 的 `locale` 的一个副本，但其中 `FacetType` 类型的 facet 会从给定的参数中复制而来。下面是一个示例（`put_money()` I/O 操纵器需要 `<iomanip>` 头文件）：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figt_HTML.png](img/417649_2_En_6_Figt_HTML.png)

或者，`std::locale` 有一个构造函数，它接受一个基础 `locale` 和一个覆盖的 facet，其功能与 `combine()` 相同。例如，前面示例中创建 `combined` 的过程可以表示如下：

```
locale combined(locale::classic(), &use_facet>(chinese));
```

此外，`std::locale` 还有多个构造函数，可以一次性覆盖一个或多个类别中的所有 facet（`String` 可以是 `std::string` 或表示特定 locale 名称的 C 风格字符串）：

```
locale(const locale& base, String name, category cat)
locale(const locale& base, const locale& overrides, category cat)
```

对于表 6-4 中列出的六个类别中的每一个，`std::locale` 都定义了一个同名的常量。`std::locale::category` 类型是一种位掩码类型，这意味着可以使用按位运算符组合类别。例如，`all` 常量被定义为 `collate | ctype | monetary | numeric | time | messages`。这些构造函数可用于创建一个与之前类似的 `combined` facet：

```
locale combined(locale::classic(), chinese, locale::monetary);
```

### 自定义 Facet

facet 的所有公有函数 `func()` 只是简单地调用 facet 上一个名为 `do_func()` 的受保护虚方法。你可以通过继承现有 facet 并重写这些 `do` 方法来实现自定义 facet。

第一个简单示例更改了 `numpunct` facet 的行为，使其在布尔输入和输出中使用字符串 `"yes"` 和 `"no"` 而不是 `"true"` 和 `"false"`：

```
class yes_no_numpunct : public std::numpunct {
protected:
virtual string_type do_truename() const override { return "yes"; }
virtual string_type do_falsename() const override { return "no"; }
};
```

你可以通过将此自定义 facet 浸入（imbue）到流中来使用它。以下代码将 `"yes / no"` 打印到控制台：

```
std::cout.imbue(std::locale(std::cout.getloc(), new yes_no_numpunct));
std::cout << std::boolalpha << true << " / " << false << std::endl;
```

请记住，facet 是引用计数的，因此 `std::locale` 的析构函数会正确地清理你的自定义 facet。

从诸如 `numpunct` 和 `moneypunct` 这样的 facet 派生的缺点是，这些通用基类实现了与 locale 无关的行为。为了从一个特定于 locale 的 facet 开始，可以使用诸如 `numpunct_byname` 这样的 facet 类。对于到目前为止看到的所有 facet，除了 `numeric` 和 `monetary` 的 `put` 和 `get` facet 之外，都存在一个同名的 facet 子类，但附加了 `_byname`。它们通过传递一个 locale 名称（`const char*` 或 `std::string`）来构造，然后其行为就像从相应的 `locale` 中取出的一样。你可以从这些 facet 派生，以仅修改给定 locale 的 facet 的特定方面。

下一个示例修改了货币标点 facet，以便使用会计中的标准格式进行输出：负数放在括号之间，并且以特定方式进行填充。通过从 `std::moneypunct_byname` 开始（`string_type` 在 `std::moneypunct` 中定义），你无需覆盖 locale 的货币符号或大多数其他设置即可实现此目的：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figu_HTML.png](img/417649_2_En_6_Figu_HTML.png)

然后可以按如下方式使用此 facet（有关 `<iomanip>` 的流 I/O 操纵器的详细信息，请参见第 5 章）：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figv_HTML.png](img/417649_2_En_6_Figv_HTML.png)

此程序的输出应为：

```
$   1,000.00
$     (5.00)
```

理论上，你可以通过直接从 `std::facet` 继承来创建一个新的 facet 类，并使用相同的构造函数将其添加到 `locale` 中，以便稍后在你自己的库代码中使用。唯一额外的要求是，你需要定义一个默认构造的、类型为 `std::locale::id` 的静态常量，名为 `id`。

## C 语言环境 `<clocale>`

来自 C 标准库的与 locale 相关的函数（包括 `<cctype>` 中的大多数函数以及 `<cstdio>` 和 `<ctime>` 中的 I/O 操作）不会直接受到全局 C++ `locale` 的影响。相反，它们由相应的 C locale 控制。这个 C locale 可以通过以下两个函数之一来更改：

*   `std::locale::global()` 保证会修改 C locale 以匹配给定的 C++ `locale`，前提是后者有名称。否则，它对 C locale 的影响（如果有）是由实现定义的。

*   使用 `<clocale>` 中的 `std::setlocale()` 函数。这不会以任何方式影响 C++ 全局 `locale`。

换句话说，当使用标准 locale 时，C++ 程序应该简单地调用 `std::locale::global()`。然而，为了在组合多个 locale 时编写可移植代码，你必须同时调用 C++ 和 C 函数，因为并非所有实现在将 `global()` C++ locale 更改为组合后的 `locale` 时，都会按预期设置 C locale。操作如下：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figw_HTML.png](img/417649_2_En_6_Figw_HTML.png)

`setlocale()` 函数接受一个单一的类别编号（不是位掩码类型；支持的值至少包括 `LC_ALL`、`LC_COLLATE`、`LC_CTYPE`、`LC_MONETARY`、`LC_NUMERIC` 和 `LC_TIME`）和一个 locale 名称，所有这些都与它们的 C++ 对应项类似。成功时，它返回一个指向可重用全局缓冲区的 `char*` 指针，该指针指向活动 C locale 的名称；失败时返回 `nullptr`。如果为 locale 名称传递了 `nullptr`，则不会修改 C locale。

不幸的是，C locale 的功能远不如 C++ 强大：无法自定义 facet 或选择单个 facet 进行组合，这使得通常无法使用可移植代码来使用此类高级 locale。

`<clocale>` 头文件还有一个函数：`std::localeconv()`。它返回一个指向全局 `std::lconv struct` 的指针，该结构体的公有成员等同于 `std::numpunct`（`decimal_point`、`thousands_sep`、`grouping`）和 `std::moneypunct` facet（`mon_decimal_point`、`mon_thousands_sep`、`mon_grouping`、`positive_sign`、`negative_sign`、`currency_symbol`、`frac_digits` 等）的功能。这些值应被视为只读：写入它们会导致未定义行为。

## 正则表达式 `<regex>`

正则表达式是一种模式的文本表示形式，用于与字符的目标序列进行匹配。例如，正则表达式 `ab*a` 匹配任何以字符 `a` 开头、后跟零个或多个 `b`、并以 `a` 结尾的目标序列。正则表达式可用于在目标中搜索或替换特定模式，或验证其是否与所需模式匹配。稍后你将看到如何使用 `<regex>` 库执行这些操作；首先，我们将介绍如何形成和创建正则表达式。

### ECMAScript 正则表达式语法

用于以文本形式表达模式的语法由语法定义。默认情况下，`<regex>` 使用的是 ECMAScript 脚本语言（以其广泛使用的方言 JavaScript、JScript 和 ActionScript 而闻名）所用语法的修改版本。以下是该语法的简明、全面参考。

一个正则表达式模式是多个项序列的析取，每个项要么是一个原子、一个断言，要么是一个量化的原子。支持的原子和断言分别列于表 6-5 和 6-6 中，表 6-7 展示了原子如何被量化以表达重复模式。这些项无需分隔符直接连接，然后可选地使用 `|` 运算符组合成析取。允许空的析取项，`pattern`|` 匹配给定的模式或空序列。一些示例可以阐明这一点：

*   `\r\n?|\n` 匹配所有主流平台的换行序列（即 `\r`、`\r\n` 或 `\n`）。

*   `<(.+)>(.*)</\1>` 使用反向引用来匹配闭合标签，并在中间添加额外的分组以便检索第二个子匹配项（稍后讨论），从而匹配形式为 `<`*TAG*`>`*anything*`</`*TAG*`>` 的类 XML 序列。

*   `(?:\d{1,3}\.){3}\d{1,3}` 匹配 IPv4 地址。不过，这个简单的版本也会匹配非法地址，例如 `999.0.0.1`，并且糟糕的分组导致之后无法检索到四个匹配的数字。请注意，如果没有 `?:`，`\1` 仍然只会引用第三个匹配的数字。

## 提示

在 C++ 程序中将正则表达式作为字符串字面量输入时，所有反斜杠都必须转义。第一个示例变为`"\\r\\n?|\\n"`。因为这既繁琐又容易混淆，我们建议改用原始字符串字面量：例如，`R"(\r\n?|\n)"`。请记住，周围的括号是原始字符串字面量表示法的一部分，并不构成正则表达式分组。

原子和断言之间的区别在于，前者会消耗目标序列中的字符（通常是一个），而后者则不会。模式中的（量化的）原子逐个消耗目标字符，同时在模式和目标序列中从左到右推进。要使断言匹配，目标中的当前位置必须满足特定条件（可以将其视为键入文本时的插入符位置）。

### 字符类

字符类是一个`[d]`或`[^d]`原子，它定义了一组它可以匹配（对于`[d]`）或不能匹配（对于`[^d]`）的字符。类定义*d*是一个*类原子*序列，每个类原子可以是：

*   单个字符。

*   形式为*from*`-`*to*的字符范围（边界包含在内）。

*   以反斜杠（`\`）开头：相当于表 6-5 中除反向引用之外的任何原子，含义显而易见。请注意，在此上下文中，像`* + . $`这样的字符不需要转义，但字符`- [ ] : ^`可能需要。此外，在类定义内部，`\b`表示退格字符（`\u0008`）。

*   三种特殊字符类原子之一，括在嵌套的方括号内（稍后描述）。

这些描述符无需分隔符直接连接。例如，`[_a-zA-Z]`匹配下划线或 a–z 或 A–Z 范围内的单个字符，而`[^\d]`匹配任何不是十进制数字的单个字符。

第一种特殊类原子的形式为`[:name:]`。至少支持以下名称：在字符分类部分解释的所有 12 个字符类的等价物——`alnum`、`alpha`、`blank`、`cntrl`、`digit`、`graph`、`lower`、`print`、`punct`、`space`、`upper`和`xdigit`——以及`d`、`s`和`w`。在后三者中，`d`和`s`是`digit`和`space`的缩写，而`w`是*单词字符*类，`[:w:]`等价于`_[:alnum:]`（注意下划线！）。也就是说，对于经典的`"C"`语言环境，`[[:w:]] == [_a-zA-Z]`。再举一个例子，`[\D] == [^\d] == [^[:d:]] == [^[:digit:]] == [⁰-9]`。

第二种特殊类原子的形式为`[.name.]`，其中*name*是一个特定于语言环境和实现的*整理元素*名称。此名称可以是单个字符*c*，在这种情况下`[[.c.]]`等价于`[c]`。类似地，`[[.comma.]]`可能等于`[,]`。某些名称指的是多字符整理元素，即在特定字母表及其排序顺序中被视为单个字符的多个字符。后者的可能名称包括二合字母的名称：`ae`、`ch`、`dz`、`ll`、`lj`、`nj`、`ss`等。例如，`[[.ae.]]`匹配两个字符，而`[ae]`匹配一个字符。

最后，形式为`[=name=]`的类原子类似于`[.name.]`，不同之处在于它们匹配与命名整理元素属于同一*主等价类*的所有字符。本质上，这意味着在法语中`[=e=]`不仅应匹配*e*，还应匹配*é*、*è*、*ê*、*E*、*É*等。类似地，在德语中`[=ss=]`应匹配二合字母*ss*，以及 Eszett 字符（ß）。

### 贪婪与非贪婪量词

默认情况下，表 6-7 中定义的量化原子是*贪婪的*：它们首先匹配尽可能长的序列，仅当这不能导致成功匹配时才尝试较短的序列。要使它们变为*非贪婪*——即，让它们首先尝试尽可能短的序列——在量词后添加一个问号（`?`）。

例如，回想一下前面的示例`"<(.+)>(.*)</\1>"`。当在`"<b>Bold</b>, not bold, <b>bold again</b>"`中搜索或替换其第一个匹配项时，此模式匹配整个序列。而非贪婪版本`"<(.+)>(.*?)</\1>"`则仅匹配所需的`"<b>Bold</b>"`。

作为非贪婪量词的替代方案，也可以考虑使用否定字符类（可能更高效），例如`"<(.+)>([^<]*)</\1>"`。

## 正则表达式对象

`<regex>`库将正则表达式建模为`std::basic_regex<CharT>`对象。其中，至少有两个特化版本可用于窄字符串（`char`序列）和宽字符串（`wchar_t`序列）：`std::regex`和`std::wregex`。示例中使用`regex`，但`wregex`完全类似。

### 构造与语法选项

默认构造的`regex`不匹配任何序列。更有用的正则表达式是通过以下形式的构造函数创建的：

```
regex(Pattern, regex::flag_type flags = regex::ECMAScript);
```

所需的正则表达式`Pattern`可以表示为`std::string`、以空字符结尾的`char*`数组、带有`size_t`长度（从缓冲区读取的`char`数量）的`char*`缓冲区、`initializer_list<char>`，或由起始和结束迭代器形成的范围。

当给定的模式无效（括号不匹配、反向引用错误等）时，会抛出`std::regex_error`。这是一个`std::runtime_exception`，带有一个额外的`code()`成员，该成员返回类型为`std::regex_constants::error_type`的 11 种错误代码之一（例如`error_paren`、`error_backref`等）。

最后一个参数决定使用哪种语法，并可用于切换某些语法选项。`flag_type`值是`std::regex_constants::syntax_option_type`的别名。由于它是一种位掩码类型，其值可以使用`|`运算符进行组合。支持以下语法选项：

| 选项 | 效果 |
| --- | --- |
| `collate` | 形式为`[a-z]`的字符范围变为区域设置敏感。例如，对于法语区域设置，`[a-z]`应匹配*é*、*è*等。 |
| `icase` | 字符匹配以不区分大小写的方式进行。 |
| `multiline` | `^`和`$`断言（表 6-6）保证分别匹配行的开头和结尾。此选项仅对`ECMAScript`语法有效。 |
| `nosubs` | 不会在`match_results`（稍后讨论）中存储针对子表达式的子匹配。反向引用很可能也会失败。 |
| `optimize` | 提示实现优先考虑提高匹配速度，而非在构造正则表达式对象时的性能。 |
| `ECMAScript` | 使用基于 ECMAScript 的正则表达式语法（默认）。 |
| `basic` | 使用 POSIX 基本正则表达式语法（BRE）。 |
| `extended` | 使用 POSIX 扩展正则表达式语法（ERE）。 |
| `grep` | 使用 POSIX 工具`grep`的语法（一种 BRE 变体）。 |
| `egrep` | 使用 POSIX 工具`grep –E`的语法（一种 ERE 变体）。 |
| `awk` | 使用 POSIX 工具`awk`的语法（另一种 ERE 变体）。 |

在最后六个选项中，只允许指定一个；如果未指定，则默认使用`ECMAScript`。所有 POSIX 语法都比 ECMAScript 语法更旧且功能更弱。因此，使用它们的唯一原因是你已经熟悉它们，或者已有现成的正则表达式。无论如何，这里没有理由详述这些语法。

### 基本成员函数

`regex`对象主要旨在传递给稍后解释的全局函数或迭代器适配器之一，因此对其操作的成员函数并不多：

*   `regex`可以被复制、移动和交换。

*   可以使用`assign()`用新的正则表达式和可选的语法选项（重新）初始化，其签名集与其非默认构造函数完全相同。

*   `flags()`成员返回初始化时使用的语法选项标志，`mark_count()`返回其正则表达式中标记的子表达式数量（见表 6-5）。

*   正则表达式的`std::locale`由`getloc()`返回。这会在多个方面影响匹配行为，并在构造时使用活动的全局 C++ 区域设置进行初始化。构造后，可以使用`imbue()`函数更改它。

## 匹配与搜索模式

`std::regex_match()`函数验证*整个目标序列*是否与给定模式匹配，而类似的`std::regex_search()`则在目标中搜索模式的*首次出现*。如果未找到成功匹配，两者都返回`false`。这些函数模板具有一组类似的重载，所有重载都具有以下形式的签名：

```
bool regex_match (Target [, Results&], const Regex&, match_flag_type = 0);
bool regex_search(Target [, Results&], const Regex&, match_flag_type = 0);
```

除最后一个参数外，所有参数都基于相同的字符类型`CharT`进行模板化，并且至少提供了针对`char`和`wchar_t`的实现。至于参数：

| 匹配标志 | 效果 |
| --- | --- |
| `match_default` | 使用默认匹配行为（此常量的值为零）。 |
| `match_not_bol` `match_not_eol` `match_not_bow` `match_not_eow` | 目标序列中的第一个或最后一个位置不再被视为**行**/**单词**的**开始**/**结束**。影响`^`、`$`、`\b`和`\B`注释，如表 6-6 所述。 |
| `match_any` | 如果析取的多个分支匹配，则不需要找到其中最长的匹配：任何匹配都可以（例如，找到的第一个匹配，如果这能加快速度）。与 ECMAScript 语法无关，因为该语法已经规定对于析取使用最左边的成功匹配。 |
| `match_not_null` | 模式将不匹配空序列。 |
| `match_continuous` | 模式仅匹配从目标序列开头开始的序列（对于`regex_match()`是隐含的）。 |
| `match_prev_avail` | 在决定`^`、`$`、`\b`和`\B`注释的行和单词边界时，匹配算法会查看`--first`处的字符，其中`first`指向目标序列的开头。设置后，`match_not_bol`和`match_not_bow`将被忽略。在连续的目标子序列上重复调用`regex_search()`时很有用。稍后解释的迭代器能正确执行此操作，并且是枚举匹配的推荐方式。 |

*   前三个参数的典型组合是`(w)string`、`(w)smatch`、`(w)regex`。

*   除了`basic_string<CharT>`，`Target`序列也可以表示为以空字符结尾的`CharT*`数组（也用于字符串字面量）或一对标记`CharT`序列边界双向迭代器。在这两种情况下，正常的`Results`类型变为`std::(w)cmatch`。

*   用于可选匹配`Results`输出参数的`w?[sc]match`类型将在下一小节讨论。

*   传递的`Regex`对象不会被复制，因此这些函数不得（理想情况下不能）使用临时对象调用。

*   为了控制匹配行为，可以传递位掩码类型`std::regex_constants::match_flag_type`的值。支持的值如下表所示：

如果任一算法失败，则会引发`std::regex_error`。由于正则表达式的语法在构造`regex`对象时已经过验证（见上文），因此只有在算法资源耗尽时，对于非常复杂的表达式才会发生这种情况。

### 匹配结果

`std::match_results<CharIter>`本质上是一个顺序容器（参见第 3 章），其元素类型为`sub_match<CharIter>`。这些元素是`std::pair`，包含一对指向目标序列的双向`CharIter`，用于标记子匹配序列的边界。索引 0 处存放的是整个匹配的`sub_match`，其后按标记子表达式在正则表达式中左括号出现的顺序（参见表 6-5），每个子表达式对应一个`sub_match`。提供了以下模板特化：

| 目标类型 | match_results | sub_match | CharIter |
| --- | --- | --- | --- |
| `std::string` `std::wstring` | `std::smatch` `std::wsmatch` | `std::ssub_match` `std::wssub_match` | `std::string::const_iterator` `std::wstring::const_iterator` |
| `const char*` `const wchar_t*` | `std::cmatch` `std::wcmatch` | `std::csub_match` `std::wcsub_match` | `const char*` `const wchar_t*` |

#### std::sub_match

除了从`std::pair`继承的`first`和`second`成员外，`sub_match`还有第三个成员变量`matched`。如果匹配失败，或者对应的子表达式未参与匹配，则该布尔值为`false`。例如，当子表达式是未匹配的析取项的一部分，或者是使用`?`、`*`或`{0,n}`量化的未匹配原子的一部分时，就会发生后者。例如，当将`"(a)?b|(c)"`与`"b"`匹配时，匹配成功，生成的`match_result`包含两个空的`sub_match`，且它们的`matched == false`。

下表总结了`sub_match`可用的操作：

| 操作 | 描述 |
| --- | --- |
| `length()` | 匹配序列的长度（如果未`matched`，则为 0）。 |
| `str()` / 转换运算符 | 将匹配序列作为`std::basic_string`返回。 |
| `compare()` | 如果`sub_match`与给定的`sub_match`、`basic_string`或以空字符结尾的字符数组比较相等，则返回 0；如果大于/小于，则返回正/负数。 |
| `==`, `!=`, `<`, `<=`, `>`, `>=` | 用于在`sub_match`与`sub_match`、`basic_string`或字符数组之间（或反之）进行`compare()`比较的非成员运算符。 |
| `<<` | 用于输出到输出流的非成员运算符。 |

#### std::match_results

`match_results`可以被复制、移动、交换，并使用`==`和`!=`进行相等性比较。除了这些操作外，还提供以下成员函数（省略了与自定义分配器相关的函数）。请注意，与字符串不同，这里的`size()`和`length()`并不等价：

| 操作 | 描述 |
| --- | --- |
| `ready()` | 默认构造的`match_results`未就绪，在执行匹配算法后变为就绪。 |
| `empty()` | 返回`size() == 0`（如果未`ready()`或匹配失败，则返回`true`）。 |
| `size()` | 如果`ready()`且匹配成功，则返回包含的`sub_match`数量（标记子表达式数量加一）；否则返回零。 |
| `max_size()` | 由于实现或内存限制，理论上最大的`size()`。 |
| `operator[]` | 返回指定索引*n*的`sub_match`（见上文）；如果*n*`>= size()`，则返回一个`sub.matched == false`的空`sub_match sub`。 |
| `length(size_t=0)` | `results.length(n)`等价于`results[n].length()`。 |
| `str(size_t=0)` | `results.str(n)`等价于`results[n].str()`。 |
| `position(size_t=0)` | 目标序列起始位置与`results[n].first`之间的距离。 |
| `prefix()` | 返回一个`sub_match`，其范围从目标序列的起始位置（包含）到匹配的起始位置（不包含）。对于`regex_match()`始终为空。如果未`ready()`，则行为未定义。 |
| `suffix()` | 返回一个`sub_match`，其范围从整个匹配的结束位置（不包含）到目标序列的结束位置（包含）。对于`regex_match()`始终为空。如果未`ready()`，则行为未定义。 |
| `begin()`, `cbegin()`, `end()`, `cend()` | 返回指向`match_results`中包含的第一个或最后一个`sub_match`之后位置的迭代器。 |
| `format()` | 根据指定的格式格式化匹配的序列。不同的重载（基于字符串或迭代器）具有与稍后解释的`std::regex_replace()`函数类似的输出、模式和格式标志参数。任何`match_xxx`标志都会被忽略；仅使用`format_yyy`标志。 |

#### 示例

以下示例说明了 `regex_match()`、`regex_search()` 和 `match_results`（`smatch`）的用法：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figy_HTML.png](img/417649_2_En_6_Figy_HTML.png)

但枚举所有匹配的首选方法是使用下一小节讨论的迭代器。

### 匹配迭代器

`std::regex_iterator` 和 `regex_token_iterator` 类便于遍历目标序列中模式的所有匹配。与 `match_results` 类似，两者都使用字符迭代器类型（`CharIter`）进行模板化。对于最常见的情况，也存在四种类似的类型别名：迭代器类型前缀为 `s`、`ws`、`c` 或 `wc`。例如，上一小节末尾示例中的 `while` 循环可以重写如下：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figz_HTML.png](img/417649_2_En_6_Figz_HTML.png)

换句话说，`regex_iterator` 是一个前向迭代器，它枚举模式的所有 `sub_match`，就像通过重复调用 `regex_search()` 找到的一样。前面的 `for_each()` 循环不仅更短更清晰，而且通常比我们朴素的 `while` 循环更正确：例如，迭代器在第一次迭代后会设置 `match_prev_avail` 标志。只有一个重要的构造函数可用，它创建一个 `regex_iterator<CharIter>`，指向由两个双向 `CharIter` 界定的目标序列中给定 `Regex` 的第一个 `sub_match`（如果有的话）：

```
regex_iterator(CharIter, CharIter, const Regex&, match_flag_type = 0);
```

与枚举 `match_results` 的 `regex_iterator` 类似，`regex_token_iterator` 枚举这些 `match_results` 中包含的所有或特定的 `sub_match`。例如，同样的示例可以写成：

![../images/417649_2_En_6_Chapter/417649_2_En_6_Figaa_HTML.png](img/417649_2_En_6_Figaa_HTML.png)

`regex_token_iterator` 的构造函数与 `regex_iterator` 的构造函数类似，但多了一个参数，用于指示要枚举哪些 `sub_match`。为单个 `int`（如示例中）、`vector<int>`、`int[`*N*`]` 和 `initializer_list<int>` 定义了重载。例如，将示例中的 `2` 替换为 `{0,1}`，会输出 `"<b>Bold</b>"`、`"b"`、`"<b>bold again</b>"`，然后是 `"b"`。如果省略此参数，则默认为 `0`，表示仅枚举完整的模式 `sub_match`（然后示例会打印 `"<b>Bold</b>"` 和 `"<b>bold again</b>"`）。

#### 分词

`regex_token_iterator` 的最后一个参数也可以是 `-1`，这将其转变为`字段分割器`或`分词器`。这是 `<cstring>` 中 C 函数 `strtok()` 的安全替代方案。在此模式下，`regex_token_iterator` 遍历所有*不*匹配正则表达式模式的子序列。例如，它可以用于分割逗号分隔的字符串。在以下示例中，我们允许逗号分隔符前后可以有空白：

```
const std::string csv = "a, b, c,123";
const std::regex regex(R"(\s*,\s*)");
std::sregex_token_iterator beg(begin(csv), end(csv), regex, -1), end;
std::for_each(beg, end, [](auto& token) { std::cout << token << '\n'; });
```

### 替换模式

最终的的正则表达式算法 `std::regex_replace()` 会将给定模式的所有匹配项替换为另一个字符串。其函数签名如下：

```
String regex_replace(Target, Regex&, Format, match_flag_type = 0);
Out regex_replace(Out, Begin, End, Regex&, Format, match_flag_type = 0);
```

与之前一样，参数类型基于相同的字符类型 `CharT` 进行模板化，并至少支持 `char` 和 `wchar_t`。替换字符串 `Format` 以 `(w)string` 或空字符结尾的 C 风格字符串表示。对于目标序列，有两组重载。第一组将 `Target` 表示为 `(w)string` 或 C 风格字符串，并将结果作为 `(w)string` 返回。第二组使用双向字符迭代器 `Begin` 和 `End` 表示目标，并将结果复制到输出迭代器 `Out` 中。后者的返回值是一个指向最后一个输出字符之后位置的迭代器。

给定 `Regex` 的所有匹配项都会被替换为 `Format` 序列，默认情况下，该序列可以包含以下特殊字符序列：

| 格式 | 替换内容 |
| --- | --- |
| `` $`*n*` `` | 匹配项中第 *n* 个标记子表达式的副本，其中 *n* > 0 的计数方式与反向引用相同：参见表 6-5。 |
| `` `$&` `` | 整个匹配项的副本。 |
| `` `` $` `` `` | 前缀的副本，即目标中匹配项之前的部分。 |
| `` `$´` `` | 后缀的副本，即目标中匹配项之后的部分。 |
| `` `$$` `` | 一个 `$` 字符（这是唯一需要的转义）。 |

与之前类似，只有当算法没有足够资源来评估匹配时，才会抛出 `std::regex_error`。

例如，以下代码会打印 `"d*v*w*l*d"` 和 `"debolded"`：

```
std::regex vowels("[aeiou]");
std::cout (.*?)");
std::string target = "debolded";
std::ostream_iterator out(std::cout);
std::regex_replace(out, target.cbegin(), target.cend(), bolds, "$1");
```

最后一个参数同样是 `std::regex_constants::match_flag_type`，对于 `regex_replace()`，它可用于调整正则表达式的匹配行为（使用与前面列出的相同的 `match_xxx` 值）以及替换的格式。对于后者，支持以下值：

| 格式标志 | 效果 |
| --- | --- |
| `format_default` | 使用默认格式（此常量的值为零）。 |
| `format_sed` | 使用与 POSIX 工具 `sed` 相同的语法作为 `Format`。 |
| `format_no_copy` | 目标序列中未匹配正则表达式模式的部分不会被复制到输出中。 |
| `format_first_only` | 仅替换模式的第一次出现。 |

表 6-5 中的大多数原子匹配单个字符；只有子表达式和反向引用可能匹配一个序列。任何其他单个字符也是一个原子，仅匹配该字符本身。所有原子都可以用量词修饰，如表 6-7 所示。

表 6-5.

ECMAScript 语法中所有具有特殊含义的原子

| 原子 | 匹配内容 |
| --- | --- |
| `.` | 除行终止符外的任何单个字符。⁴ |
| `\0`, `\f`, `\n`, `\r`, `\t`, `\v` | 常见的控制字符之一：空字符、换页符 (FF)、换行符 (LF)、回车符 (CR)、水平制表符 (HT) 和垂直制表符 (VT)。 |
| `` `\c`*字母* `` | 控制字符，其代码单元等于给定 ASCII 小写或大写 *字母* 的代码单元模 32。例如，`\cj == \cJ == \n` (LF)，因为 (`j` 或 `J` 的代码单元) % 32 = (106 或 74) % 32 = 10 = LF 的代码单元。 |
| `` `\x`*hh* `` | 具有十六进制代码单元 *hh*（恰好两个十六进制数字）的 ASCII 字符。例如，`\x0A == \n` (LF)，`\x6A == J`。 |
| `` `\u`*hhhh* `` | 具有十六进制代码单元 *hhhh*（恰好四个十六进制数字）的 Unicode 字符。例如，`\u006A == J`，`\u03c0 ==` π（希腊字母 pi）。 |
| `` `[`*类*`]` `` | 给定 *类* 中的一个字符（参见正文）：`[abc]`、`[a-z]`、`[[:alpha:]]` 等。 |
| `` `[^`*类*`]` `` | 不在给定 *类* 中的一个字符（参见正文）。例如，`[⁰-9]`、`[^[:s:]]` 等。 |
| `\d` | 一个十进制数字字符（`[[:d:]]` 或 `[[:digit:]]` 的简写）。 |
| `\s` | 一个空白字符（`[[:s:]]` 或 `[[:space:]]` 的简写）。 |
| `\w` | 一个单词字符，即字母数字或下划线字符（`[[:w:]]` 或 `[_[:alnum:]]` 的简写）。 |
| `\D`, `\S`, `\W` | `\d`、`\s`、`\w` 的补集。换句话说，分别是任何非十进制数字、非空白或非单词字符（`[^[:d:]]` 等的简写）。 |
| `` `\`*字符* `` | 给定的 *字符*，原样匹配。仅对 `\ . * + ? ^ $ ( ) [ ] { } &#124;` 是必需的，因为如果不转义，它们具有特殊含义；但任何 *字符* 都可以使用，只要 `\`*字符* 没有特殊含义。 |
| `` `(`*模式*`)` `` | 匹配 *模式* 并创建一个 *标记子表达式*，使其成为一个可以被量词修饰的原子。它匹配的序列（称为 *子匹配*）可以从 `match_results` 中检索，或使用反向引用（稍后讨论）引用，无论是在周围模式中，还是在使用 `regex_replace()` 时的替换模式中。 |
| `` `(?:`*模式*`)` `` | 与上一个相同，但子表达式是 *未标记的*，意味着子匹配不会存储在 `match_results` 中，也无法被引用。 |
| `` `\`*整数* `` | 一个 *反向引用*：匹配与之前索引为 *整数* 的标记子表达式完全相同的序列。子表达式按其左括号在整个模式中出现的顺序从左到右计数，从 1 开始（注意：`\0` 匹配空字符）。 |

表 6-6 中列出的断言不消耗任何字符，只是为成功匹配模式添加条件。`match_xxx` 标志可选地传递给匹配函数或迭代器。

表 6-6.

ECMAScript 语法支持的断言

| 断言 | 如果当前位置是……则匹配 |
| --- | --- |
| `^` | 目标的开始（除非指定了 `match_not_bol`），或者紧跟在行终止符^(¹⁹)之后的位置（后者仅在指定了 `multiline` 时才保证有效）。 |
| `$` | 目标的结束（除非指定了 `match_not_eol`），或者行终止符的位置（后者仅在指定了 `multiline` 时才保证有效）。 |
| `\b` | 一个单词边界：下一个字符是单词字符，^(²⁰) 而前一个字符不是，反之亦然。如果目标以单词字符开头/结尾，则目标的开始和结束也是单词边界（并且分别未指定 `match_not_bow`/`match_not_eow`）。 |
| `\B` | 非单词边界：前一个和下一个字符要么都是单词字符，要么都是非单词字符。关于目标的开始和结束何时是单词边界，请参见 `\b`。 |
| `` `(?=`*模式*`)` `` | 一个位置，在该位置之后可以匹配给定的 *模式*。这称为 *正向先行断言*。 |
| `` `(?!`*模式*`)` `` | 一个位置，在该位置之后不会匹配给定的 *模式*。这称为 *负向先行断言*。 |

要使表 6-7 中的量词变为非贪婪模式，请在量词后添加一个额外的 `?`。

表 6-7.

可用于原子重复匹配的量词

| 量词 | 含义 |
| --- | --- |
| *原子* `*` | 贪婪地匹配 *原子* 零次或多次 |
| *原子* `+` | 贪婪地匹配 *原子* 一次或多次 |
| *原子* `?` | 贪婪地匹配 *原子* 零次或一次 |
| *原子* `{i}` | 贪婪地匹配 *原子* 恰好 `i` 次 |
| *原子* `{i,}` | 贪婪地匹配 *原子* `i` 次或更多次 |
| *原子* `{i,j}` | 贪婪地匹配 *原子* 在 `i` 到 `j` 次之间 |

### 数值转换

标准库提供了多种在字符串和数字之间进行转换的方式。在第 5 章中，你已经接触到了两种：`std::stringstream` 和 `sprintf()` / `sscanf()`。在本章中，你又看到了另外两种：`std::num_put` 和 `num_get` 本地化 facets，当然还有正则表达式库。

然而，如果你只是想快速转换单个字符串或数字，所有这些选项都显得有些冗长和繁琐。`<string>` 头文件提供了一些函数，可以通过单个、直接的表达式执行一次性转换。

目前看到的这些机制的另一个问题是，它们中没有一个是足够高效的，无法批量高效地转换大量数值。C++17 通过一个新的头文件 `<charconv>` 解决了这个问题，它提供了高性能的数值转换函数。

在本节中，我们将依次讨论这两组转换函数，从 `<string>` 提供的函数开始，以 `<charconv>` 提供的函数结束。

#### 注意

C 标准库的 `<cstdlib>`、`<cwchar>` 和 `<cinttypes>` 头文件包含更多将 C 风格字符串和字符缓冲区转换为数字的函数：`ato[i|l|ll|f]()`、`strto[l|ll|ul|ull|f|d|ld|imax|umax]()` 和 `wcsto[l|ll|ul|ull|f|d|ld|imax|umax]()`。不过，在 C++ 中几乎没有理由使用这些函数。如果你需要的是便利性，请使用 `<string>` 头文件中定义的等效函数或之前看到的流。如果性能至关重要，你应该考虑 `<charconv>` 中的函数。

# 便捷的转换函数 `<string>`

## 解析整数

为了解析由给定 `(w)string` 表示的各种类型的整数，`<string>` 头文件提供了一系列具有以下形式的非成员函数：

```
int stoi(const (w)string&, size_t* index = nullptr, int base = 10);
```

存在以下变体：`stoi()`、`stol()`、`stoll()`、`stoul()` 和 `stoull()`，其中 `i` 代表 `int`，`l` 代表 `long`，`u` 代表 `unsigned`。这些函数会跳过所有前导空白字符，然后根据 `base`（稍后解释）确定的语法解析尽可能多的字符。允许传递一个以数字开头、后跟其他字符的字符串。如果提供了 `index` 指针，它将接收第一个未被转换的字符的索引。

有效整数字符串的构成由当前的 C 语言环境定义，但它至少包括所有由以下部分（按给定顺序）组成的字符串：

*   可选的 `+` 或 `-` 符号。即使对于无符号目标类型，也允许使用减号。此时，它具有与 C++ 中无符号整数的一元减号运算符相同的语义。
*   如果 `base` 是 `8` 或 `0`，则可选的前缀 `0`（零）。
*   如果 `base` 是 `16` 或 `0`，则可选的前缀 `0x` 或 `0X`（零-x）。
*   一个非空的 `数字` 序列。有效数字的集合由给定的 `base` 决定，如下所述。

如果 `base` 在 `2` 到 `10`（含）之间，有效数字的范围是从 `0` 到 `base`-1。如果 `base` 在 `11` 到 `36` 之间，则字母 `a`/`A` 到 `z`/`Z` 范围内的字母会被添加到有效数字集合中（大写字母始终等同于小写字母）。例如，对于常用的 `base 16`，有效数字是 `0`–`9`、`a–f` 和 `A`–`F`。`base` 不能高于 `36`。

你也可以使用 `0`（零）作为 `base`。实际用于解析的基数由输入字符串中是否存在前缀决定（如果有）：如果字符串以 `0x` 或 `0X`（零-x）开头，则使用 16 进制；否则，如果它以 `0`（零）开头，则使用 8 进制；最后，如果没有找到前缀，则使用 10 进制。

## 解析浮点数

`stof()`、`stod()` 和 `stold()` 分别将给定的字符串转换为 `float`、`double` 和 `long double`。它们都具有以下形式：

```
float stof(const (w)string&, size_t* index = nullptr);
```

这些转换函数同样会消耗所有前导空白，并且如果 `index` 不是 `nullptr`，则将第一个未转换字符的索引输出到 `*index`。有效的字符串包括由以下部分组成的字符串（根据活动的 C 语言环境，可能接受其他字符串）：

*   可选的 `+` 或 `-` 符号。
*   可选的前缀 `0x` 或 `0X`（零-x），表示 `十六进制` 浮点表达式的开始。如果没有此前缀，则期望是 `十进制` 浮点表达式。
*   一个非空的 `数字` 序列，可选地包含一个 `小数点字符`。对于十六进制浮点表达式，可以使用十六进制数字（`0–9`、`a`–`f` 和 `A`–`F`）；否则只允许十进制数字（`0`–`9`）。小数点字符由活动的 C 语言环境决定。
*   可选的 `指数序列`。对于十进制浮点表达式，这是字母 `e` 或 `E`，后跟可选的 `+` 或 `-` 符号，再后跟一个非空的十进制数字序列。对于十六进制情况，期望的是 `p` 或 `P`，而不是 `e` 或 `E`。

其他有效的输入字符串包括 `INF`、`INFINITY`、`NAN` 和 `NAN(`…`)`，用于表示无穷大和（静默）非数字值，所有这些都可以选择性地以 `+` 或 `-` 符号开头，并且不区分大小写。`NAN(`…`)` 的括号内支持哪些字符序列是由实现定义的。

## 错误报告与数字格式化

`<string>` 的所有字符串到数字的转换函数，如果传递的字符串不代表有效数字，则会抛出 `std::invalid_argument` 类型的异常；如果目标类型无法表示结果，则会抛出 `std::out_of_range` 异常。

要执行相反的转换，即从数值类型转换为 (`w`)`string`，你可以使用重载函数 `std::to_`(`w`)`string()`。存在针对 `int`、`unsigned`、`long`、`unsigned long`、`long long`、`unsigned long long`、`float`、`double` 和 `long double` 参数的重载。返回值是一个 `std::`(`w`)`string`。

# 高性能转换函数 ![../images/417649_2_En_6_Chapter/417649_2_En_6_Figab_HTML.gif](img/417649_2_En_6_Figab_HTML.gif) `<charconv>`

迄今为止，在字符串与数字之间进行转换的最高效函数是由 `<charconv>` 头文件提供的：`std::from_chars()` 和 `to_chars()`。以下是它们的接口（所有基本 `整数` 和 `浮点` 类型都有重载）：

```
from_chars_result from_chars(char* b, char* e, Integer& v, int base = 10)
from_chars_result from_chars(char* b, char* e, Float& v,
chars_format format = chars_format::general)
to_chars_result to_chars(char* beg, char* end, Integer val, int base = 10)
to_chars_result to_chars(char* beg, char* end, Float val
[, chars_format format][, int precision])
```

`std::from_chars_result` 和 `to_chars_result` 都是结构体，包含以下两个成员（按给定顺序）：

*   一个名为 `ptr` 的 `const char*` 指针
*   一个名为 `ec` 的错误码，类型为 `std::errc`，该类型是在 `<system_error>` 中定义的枚举类（参见第 8 章）

除非另有说明，`ptr` 指向已读取或写入的最后一个字符的下一个位置。成功时，`ec` 等于零。失败时，它包含以下值之一：

*   `errc::invalid_argument`：如果 `from_chars()` 因未找到有效数字而失败。此时 `ptr` 等于 `b`。
*   `errc::result_out_of_range`：如果 `from_chars()` 解析的数字无法由其输出参数 `v` 表示。
*   `errc::value_too_large`：如果 `to_chars()` 的输出范围不足以表示该数字。

`std::chars_format` 是一个位掩码枚举类型，包含 `scientific`、`fixed` 和 `hex` 元素，默认值为 `general`，定义为 `fixed | scientific`。

对于 `from_chars()`，给定的 `format` 会影响可解析的字符串：如果设置了 `scientific` 但未设置 `fixed`，则指数部分不再是可选的。反之，当设置了 `fixed` 而未设置 `scientific` 时，指数部分不得出现。只要设置了 `hex`，就会假定存在 `0x` 前缀。

对于 `to_chars()`，`format` 参数具有以下效果：简单来说，默认情况下 `to_chars()` 的输出与 `printf()` 相同（参见第 5 章），使用 `%f` 或 `%e` 中生成较短字符串的那个，但限制是结果可以使用 `from_chars()` 精确地重新解析。然而，当 `format` 等于 `fixed` 时，则使用转换说明符 `%f`。类似地，`scientific` 使用 `%e`，`hex` 使用 `%a`，`general` 使用 `%g`。

这些函数之所以效率更高，部分原因在于与 `<string>` 的转换函数相比，它们具有以下限制：

*   它们与当前语言环境无关。
*   不支持 `0`（零）作为 `base`。
*   输入字符串中不允许出现 `+` 号，并且仅当目标类型为有符号类型时才允许出现 `-` 号。
*   不允许出现 `0x` 或 `0X` 前缀。

# 注意

在撰写本文时，并非所有编译器都（完全）支持这些高性能数值转换函数：在我们验证过的编译器中，只有 Visual Studio 提供了完全支持（自 2017 15.8 起），GCC 仅支持整数转换（自 GCC 8 起），而 Clang 尚未提供 `<charconv>`。更多详细信息，请查阅编译器的文档。

脚注 1   2   3   4   5