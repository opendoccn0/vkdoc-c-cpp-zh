# 5. 输入/输出

在 C++ 中，输入和输出（简称`I/O`）主要通过一种称为*流*的抽象机制进行。流允许你在不了解目标或来源细节的情况下执行`I/O`操作。无论是命令行界面、字符串还是文件——流都提供了一种简单统一的接口来与它们通信。

在本章中，我们首先介绍不同的 C++ 流库。接着，讨论 C++17 的`<filesystem>`库，它允许你检查并操作文件系统中的文件。最后，我们简要介绍一些有用的 C 风格`I/O`函数作为本章的结尾。

## 使用流进行输入/输出

标准库提供的流类按层次结构和一组头文件组织，如图 5-1 所示。

![../images/417649_2_En_5_Chapter/417649_2_En_5_Fig1_HTML.png](img/417649_2_En_5_Fig1_HTML.png)

图 5-1.

流相关类的层次结构

更准确地说，该库定义了名为`basic_ios`、`basic_ostream`、`basic_istringstream`等的模板，所有这些模板都以字符类型为参数。层次结构中的所有类（`ios_base`除外）都是这些模板的类型别名，模板类型实参为`char`或`wchar_t`。例如，`ostream`是`basic_ostream<char>`的别名，`wifstream`是`basic_ifstream<wchar_t>`的别名。本章其余部分仅使用`char`别名。

除了图 5-1 中描绘的头文件外，还有`<iosfwd>`和`<iostream>`头文件：

*   `<iosfwd>`仅包含所有流相关类型的前向声明。

*   `<iostream>`包含`<ios>`、`<streambuf>`、`<istream>`、`<ostream>`和`<iosfwd>`，同时自身添加了标准输入和输出流 (`w`)`cin`、(`w`)`cout`、(`w`)`cerr`和(`w`)`clog`。

请注意，有点令人困惑的是，`<iostream>`并非定义`std::iostream`的头文件（至少不是直接定义）——该类型实际上是在`<istream>`头文件中定义的。

该库还提供了`std::basic_streambuf`、`basic_filebuf`和`basic_stringbuf`模板及其各种类型别名，以及`istreambuf_iterator`和`ostreambuf_iterator`。这些是*流缓冲区*（或在其上工作），并且是其他流类（如`ostream`、`ifstream`等）实现的基础。流缓冲区和迭代器将在本章后面讨论。

### 辅助类型 `<ios>`

以下辅助类型在`<ios>`中定义：

| 类型 | 描述 |
| --- | --- |
| `std::streamsize` | 有符号整数类型的别名，用于表示`I/O`操作期间传输的字符数，或表示`I/O`缓冲区的大小。 |
| `std::streamoff` | 有符号整数类型的别名，用于表示流中的偏移量。 |
| `std::fpos` | 一个类模板，包含流中的绝对位置，以及一个将其转换为`streamoff`的转换运算符。支持某些算术运算：可以将`streamoff`加到`fpos`上或从中减去，得到`fpos`（使用`+`、`-`、`+=`或`-=`）；可以比较两个`fpos`对象（使用`==`或`!=`），或相减得到`streamoff`（使用`-`）。提供了预定义的类型别名：针对字符类型`char`和`wchar_t`的`std::streampos`和`wstreampos`。 |

### 格式化方法 (std::ios_base) `<ios>`

定义在`<ios>`中的`ios_base`类是所有输入输出流类的基类。它负责跟踪格式化选项和标志，以控制数据的读写方式。以下方法用于操作文本格式化：

| 方法 | 描述 |
| --- | --- |
| `precision()``precision(streamsize)` | 返回浮点数输入输出的精度，或更改精度并返回旧值。精度的语义取决于设置了哪个`floatfield`格式化标志（见表 5-1 和 5-2）。如果设置了`fixed`或`scientific`，则精度指定小数点*之后**精确*显示多少位数字，即使这意味着要添加尾随零。如果两者都未设置，则它表示*最多*显示多少位数字，同时计算小数点*之前和之后*的数字（这种情况下不会添加零）。如果两者都设置了，则忽略精度。 |
| `width()``width(streamsize)` | 返回下一个字段的宽度，或更改宽度并返回旧值。此宽度指定了某些输入输出操作要输出的最小字符数。为了达到这个最小值，会添加填充字符（稍后解释）。仅对下一次输入输出操作生效。 |
| `getloc()``imbue(locale)` | 返回输入输出期间使用的`locale`，或更改 locale 并返回旧值。有关 locale 的详细信息，请参见第 6 章。 |
| `flags()``flags(fmtflags)` | 返回当前设置的格式化标志，或替换当前标志并返回旧标志。表 5-1 列出了所有可用的`fmtflags`标志，这些标志可以按位组合。 |
| `setf(fmtflags)``unsetf(fmtflags)` | 设置或取消设置单个标志，而不影响其他标志。返回更新前的标志。 |
| `setf(fmtflags flags,`     `fmtflags mask)` | 设置`flags`，同时取消设置同一组中的其他标志，该组由`mask`指定。表 5-2 列出了预定义的掩码。例如，`setf(right | fixed, adjustfield | floatfield)`设置`right`和`fixed`标志，同时取消设置`left`、`internal`和`scientific`标志。 |

你也可以通过流式传输下一节讨论的某个输入输出操纵器来修改标志。

### 注意

流格式化设置大多是*粘性的*，这意味着它们会影响流上所有后续的输入输出操作。唯一的例外是`width()`：大多数流输入输出操作会将宽度参数重置为零（表示“未指定”）。要以相同的宽度读/写多个值，需要在每次输入输出操作之前重复调用`width()`（或相应的输入输出操纵器`setw()`：见后文）。

表 5-2.

定义在`<ios>`中的`std::ios_base::fmtflags`掩码

| 标志 | 描述 |
| --- | --- |
| `basefield` | `dec | oct | hex` |
| `adjustfield` | `left | right | internal` |
| `floatfield` | `scientific | fixed` |

表 5-1.

定义在`<ios>`中的`std::ios_base::fmtflags`格式化标志

| 标志 | 描述 |
| --- | --- |
| `boolalpha` | 对于布尔值的输入输出，使用`true`和`false`代替`1`和`0`。 |
| `left`,`right`, `internal` | 输出为`左`对齐（填充字符添加在右侧），或`右`对齐（填充在左侧），或在中间填充进行调整。`internal`适用于数值和货币值，指定的填充点位于数值与其任何前缀（符号、数制基数和/或货币符号）之间。否则，`internal`等同于`right`。不同对齐选项的结果在示例部分展示。 |
| `scientific`, `fixed` | 如果这两个标志都未设置，则对浮点数输入输出使用默认表示法（例如`0.0314`）。否则，使用科学计数法（`3.140000e-02`）或定点表示法（`0.031400`）。如果两者组合使用，即`scientific | fixed`，则使用十六进制浮点数表示法（`0x1.013a92p-5`）。 |
| `dec`, `oct`, `hex` | 对整数输入输出使用十进制、八进制或十六进制基数。 |
| `showbase` | 对于整数输入输出，写入或期望使用`dec`、`oct`或`hex`指定的基数前缀。执行货币输入输出时，`std::put_money()`会在值前加上依赖于 locale 的货币符号，而`std::get_money()`则需要一个货币符号前缀。 |
| `showpoint` | 对于浮点数输入输出，始终使用依赖于 locale 的小数点分隔符字符，即使小数部分为零。 |
| `showpos` | 对于非负数值的输入输出，使用`+`字符。 |
| `skipws` | 指示所有格式化输入操作（稍后解释）跳过前导空白。 |
| `unitbuf` | 强制每次输出操作后刷新输出。关于刷新的讨论，请参考`std::ostream`部分。 |
| `uppercase` | 指示浮点数和十六进制整数输出操作使用大写字母代替小写字母。 |

流的初始格式化设置如下（技术上由直接派生自`std::ios_base`的流基类`std::ios`设置）：

*   格式化标志设置为`skipws | dec`。

*   精度设置为 6。

*   字段宽度设置为 0。

*   填充字符设置为空格字符 (`' '`)。

### 注意

除了本节讨论的文本格式化函数外，`ios_base`类还提供了一组更高级的成员函数，以方便创建用户自定义的输入输出操纵器。我们将在本章后面讨论这些内容。

### I/O 操纵器 `<ios>`、`<iomanip>`

操纵器允许你使用`operator<<`和`operator>>`来更改标志，而无需使用`flags(fmtflags)`或`setf()`。

`<ios>`头文件在全局`std`作用域中定义了针对表 5-1 中所有标志的`I/O`操纵器：例如`std::scientific`、`std::left`等。对于属于表 5-2 中定义的掩码一部分的标志，`I/O`操纵器会使用该掩码。例如，`std::dec`实际上会调用`ios_base::setf(dec, basefield)`。

对于`boolalpha`、`showbase`、`showpoint`、`showpos`、`skipws`、`uppercase`和`unitbuf`，也存在对应的否定操纵器，它们名称相同但带有`no`前缀：例如`std::noboolalpha`。

除了`std::fixed`和`scientific`之外，还有`std::hexfloat`（`scientific | fixed`）和`std::defaultfloat`（未设置`floatfield`标志）操纵器。

此外，`<iomanip>`头文件定义了以下操纵器：

| 操纵器 | 描述 |
| --- | --- |
| `setiosflags(fmtflags)``resetiosflags(fmtflags)` | 设置/取消设置给定的`fmtflags`。 |
| `setbase(int)` | 更改整数`I/O`使用的进制。如果值不是`16`（`hex`）、`8`（`oct`）或`10`（`dec`），则将进制设置为`10`。 |
| `setfill(char)` | 更改填充字符。请参见后面的示例。 |
| `setprecision(int)` | 更改浮点输出的小数位数，效果如同使用`ios_base::precision()`设置。 |
| `setw(int)` | 设置下一个字段的宽度。请参见示例。 |
| `get_money(m&,bool=false)``put_money(m&,bool=false)` | 读取或写入货币值。如果布尔值为`true`，则使用国际货币字符串（例如`"USD "`）；否则使用货币符号（例如`"$"`）。`m`的类型可以是`std::string`或`long double`。有关货币格式化的更多详细信息，请参见第 6 章。 |
| `get_time(tm*, char*)``put_time(tm*, char*)` | 读取或写入日期/时间。其格式与第 2 章中讨论的`std::strftime()`相同。 |
| `quoted(s, char='"',                  char="\\")` | 读取或写入带引号的字符串`s`。在输出时，会在`s`周围添加引号字符（默认为`'"'`），并且`s`中出现的每个引号和转义字符都会被转义（默认转义字符为`'\\'`）。输入时则执行逆变换。本章后面关于如何实现你自己的`operator<<`和`operator>>`的部分给出了此操纵器的示例。 |

除了`std::setw()`之外，所有`I/O`操纵器都是*粘性的*：一旦被流式处理，它们就会影响同一流上的所有后续`I/O`操作。不过，`setw()`不是粘性的：对于每个你想要以非默认宽度格式进行流式处理的值，都需要重复使用此操纵器。下一节包含一个示例。

### 示例

此代码片段还需要`<locale>`：

![../images/417649_2_En_5_Chapter/417649_2_En_5_Figa_HTML.png](img/417649_2_En_5_Figa_HTML.png)

在美式系统上，输出如下（`hex`不影响`put_money()`）：

```
Left:     $1.23__
Right:    __$1.23
Internal: 0x___7b
```

如果在输出右对齐值之前我们没有重复使用非粘性的`setw(7)`操纵器，那么该行的输出将会是`"Right: $1.23"`（没有额外的两个下划线填充）。

### std::ios `<ios>`

在`<ios>`中定义的`ios`类继承自`ios_base`，并提供了一些方法来检查和修改流的*状态*，该状态是表 5-3 中列出的状态标志的按位组合。

表 5-3.

`<ios>`中定义的`std::ios_base::iostate`状态常量

| iostate | 描述 |
| --- | --- |
| `goodbit` | 流不处于任何错误状态。未设置任何位：即状态为 0。 |
| `badbit` | 流处于不可恢复的错误状态。 |
| `failbit` | 输入或输出操作失败。例如，将数值读入整数时，如果该数值导致整数溢出，则可能会设置`failbit`。 |
| `eofbit` | 流已到达末尾。此位仅由输入操作设置。 |

#### 流状态

提供了以下与状态相关的方法：

| 方法 | 描述 |
| --- | --- |
| `good()``eof()``bad()``fail()` | 如果分别满足以下条件，则返回`true`：既未设置`badbit`、也未设置`failbit`、也未设置`eofbit`；设置了`eofbit`；设置了`badbit`；或者设置了`failbit`或`badbit` |
| `operator!()` | 等同于`fail()` |
| `operator bool()` | 等同于`!fail()`（此转换运算符被标记为`explicit`） |
| `rdstate()` | 返回当前的`ios_base::iostate`状态 |
| `clear(state)` | 如果附加了有效的流缓冲区（见后文），则将流的状态更改为给定的状态；否则将其设置为`state | badbit` |
| `setstate(state)` | 调用`clear(state | rdstate())` |

### 注意

不要使用 `good()` 来判断一个或多个流输入操作是否成功（以及你尝试读取的数据是否安全可用）：

![../images/417649_2_En_5_Chapter/417649_2_En_5_Figb_HTML.png](img/417649_2_En_5_Figb_HTML.png)

虽然这看起来合理，但当流到达末尾时（即设置了 `eofbit`），`good()` 会返回失败。因此，大多数情况下，你应该改写成如下形式：

![../images/417649_2_En_5_Chapter/417649_2_En_5_Figc_HTML.png](img/417649_2_En_5_Figc_HTML.png)

你应该使用 `good()` 来判断流是否可用于后续的 I/O 操作，示例如下（因此我们将 `good()` 称为*可继续使用*检查）：

![../images/417649_2_En_5_Chapter/417649_2_En_5_Figd_HTML.png](img/417649_2_En_5_Figd_HTML.png)

`std::ios` 的默认初始化会在存在有效流缓冲区（详见后文）时将状态设置为 `goodbit`，否则设置为 `badbit`。

#### 错误处理

默认情况下，流操作通过设置流的状态位（`good`、`bad`、`fail` 和 `eof`）来报告错误，但不会抛出异常。不过，可以通过 `exceptions()` 方法启用异常。该方法要么返回当前的异常掩码，要么接受一个异常掩码。该掩码是 `std::ios_base::iostate` 状态标志的按位组合（见表 5-3）。对于掩码中设置为 1 的每个状态标志，当该状态位在流中被设置时，流就会抛出异常。

例如，以下代码尝试使用文件流（定义在 `<fstream>` 中，本章后面会详细解释）打开一个不存在的文件。不会抛出任何异常；只会将流的失败位设置为 1：

![../images/417649_2_En_5_Chapter/417649_2_En_5_Fige_HTML.png](img/417649_2_En_5_Fige_HTML.png)

如果你想改用异常，代码可以重写如下：

![../images/417649_2_En_5_Chapter/417649_2_En_5_Figf_HTML.png](img/417649_2_En_5_Figf_HTML.png)

可能的输出是：

```
ios_base::failbit set: iostream stream error
```

#### 其他方法

除了与状态相关的方法外，`ios` 还定义了以下方法：

| 方法 | 描述 |
| --- | --- |
| `fill()`、`fill(char)` | 返回当前填充字符，或更改它并返回旧值。你也可以使用 `setfill()` 操纵器来更改它。 |
| `copyfmt()` | 从另一个 `ios` 实例复制所有格式化信息、`locale`、回调和异常掩码。状态不会被复制。 |
| `tie()`、`tie(ostream*)` | 返回当前绑定的输出流作为 `std::ostream*` 指针（如果没有绑定的流则返回 `nullptr`），或替换它并返回旧值（如果有）。每次对 `this` 流执行输入或输出操作时，都会刷新绑定到 `this` 流的输出流。刷新操作将在关于 `std::ostream` 的章节中讨论。 |
| `narrow()`、`widen()` | 以特定于语言环境的方式，将宽字符转换为其窄字符等价形式，反之亦然。有关语言环境的详细信息，请参见第 6 章。 |

### std::ostream **<ostream>**

`ostream` 类支持对基于 `char` 的流进行格式化输出和非格式化输出。格式化输出意味着写入内容的格式可以受到格式化选项的影响，例如字段宽度、浮点数的十进制位数等。格式化输出通常也受流的 `locale` 影响，如第 6 章所述。非格式化输出则只是按原样写入字符或字符缓冲区。

`ostream` 提供了一个 `swap()` 方法和以下高级输出操作。如果未提及返回类型，则该操作返回一个 `ostream&`，允许操作链式调用：

表 5-4.

`<ios>` 中定义的 `std::ios_base::seekdir` 常量

| seekdir | 描述 |
| --- | --- |
| `beg` | 流的起始位置 |
| `end` | 流的结束位置 |
| `cur` | 流中的当前位置 |

| 操作 | 描述 |
| --- | --- |
| `operator<<` | 将格式化数据写入流。 |
| `put(char)`、`write(const char*, n)` | 将单个字符或 `n` 个字符以非格式化方式写入流。 |
| `fpos tellp()`、`seekp(pos)`、`seekp(off, dir)` | 返回或更改流中的当前位置。这些方法名中的 `p` 是 `put` 的缩写，表示这些方法作用于输出流。`seekp()` 接受一个绝对位置（`fpos`）或一个偏移量（`streamoff`）和一个起始偏移的方向（`seekdir`：见表 5-4）。 |
| `flush()` | 强制将缓冲区刷新到目标。刷新和缓冲将在表 5-4 之后进一步详细讨论。 |

出于性能原因，输出流并不总是直接写入其目标输出，而是首先写入某个内存缓冲区（另见后文），直到准备好一次性写入更大的数据块。例如，对于写入硬盘驱动器，写入更少、大小合适的较大数据块远比连续写入许多小数据块高效得多。

#### I/O 操纵器

`<ostream>` 还定义了以下额外的 I/O 操纵器：

| 操纵器 | 描述 |
| --- | --- |
| `ends` | 向流写入 `'\0'`（空字符） |
| `flush` | 刷新流。等同于在 `ostream` 上调用 `flush()` |
| `endl` | 向流写入 `widen('\n')` 并刷新它 |

#### 注意

要小心使用 `endl`，尤其是在循环中输出数据时。因为每次使用 `endl` 都会刷新流，重复且过早地使用它可能会妨碍缓冲，从而损害性能。通常更好的做法是只输出 `'\n'` 字符，并且仅在输出大量数据后（如果需要的话）才显式刷新。

#### 全局输出流 **<iostream>**

`<iostream>` 头文件提供了以下全局 `ostream` 实例：

*   `cout` / `wcout`：输出到标准 C 输出流 `stdout`
*   `cerr` / `wcerr`：输出到标准 C 错误流 `stderr`
*   `clog` / `wclog`：输出到标准 C 错误流 `stderr`

`(``w``)``cerr` 和 `(``w``)``clog` 分别用于输出错误信息和日志信息。它们的目标是实现相关的。

`(``w``)``cout` 自动绑定到 `(``w``)``cin`。这意味着对 `(``w``)``cin` 的输入操作会导致 `(``w``)``cout` 刷新其缓冲区。`(``w``)``cout` 也自动绑定到 `(``w``)``cerr`，因此对 `(``w``)``cerr` 的任何输出操作都会导致 `(``w``)``cout` 刷新。

`std::ios_base` 提供了一个名为 `sync_with_stdio()` 的静态方法，用于在每次输出操作后将这些全局 `ostream` 与底层的 C 流同步。这确保了它们使用相同的缓冲区，允许你安全地混合使用 C++ 和 C 风格的输出。它还保证了标准流是线程安全的：即不存在数据竞争。不过，字符交错仍然是可能的。

#### 注意

在使用标准流 `cout`、`cerr`、`clog` 和 `cin`（稍后讨论）时，你无需处理平台相关的行尾字符。例如，在 Windows 上，一行通常以 `\r\n` 结尾，而在 Linux 上则以 `\n` 结尾。但是，这种转换会自动为你完成，因此你始终可以使用 `\n`。

#### 示例

以下示例演示了三种不同的输出方法：

```cpp
std::cout << "PI = " << 3.1415 << std::endl;
std::cout.put('\t');
std::cout.write("C++", 3);
```

### std::istream **<istream>**

`istream` 类支持基于 `char` 的流的格式化和非格式化输入。它提供了 `swap()` 以及以下高级输入操作。除非另有说明，这些操作返回一个 `istream&`，便于链式调用：

| 操作 | 描述 |
| --- | --- |
| `operator>>` | 从流中读取格式化数据。所有其他输入操作均处理非格式化数据。 |
| `get(char*, count` `[`, `delim]`)`、`getline(char*, count` `[`, `delim]`)`、`read(char*, count)` | 从流中读取 `count` 个字符并存储到 `char*` 缓冲区中。`get()` 和 `getline()` 会自动添加一个终止空字符（`'\0'`），但 `read()` 不会。对于前两个函数，当遇到分隔符时输入停止，默认分隔符为 `'\n'`。`get()` 不会从流中提取分隔符，但 `getline()` 会。分隔符永远不会存储到 `char*` 缓冲区中。 |
| `streamsize readsome(``char*, count` | 将立即可用的字符（最多 `count` 个）读取到给定的 `char*` 缓冲区中。这些字符是底层流缓冲区（稍后讨论）无需等待即可返回的字符，例如用于从异步源读取数据而不阻塞。返回提取的字符数。 |
| `get(char&)`、`int get()`、`int peek()` | 从流中读取单个字符。第一个版本将读取的字符存储到 `char` 引用中。后两个返回一个整数，该整数要么是一个有效的读取字符，要么在没有可用字符时返回 `EOF`。`peek()` 不会从流中移除该字符。 |
| `unget()`、`putback(char)` | 将最后读取的字符或给定的字符放回流中，以便下一次读取操作可用。 |
| `ignore([count` `[`, `delim]])` | 从流中读取 `count` 个字符（默认为 `1`），或直到遇到给定的分隔字符（默认为 `eof`），并将其丢弃。分隔符也会被移除。 |
| `streamsize gcount()` | 返回上一次非格式化输入操作提取的字符数：`get()`、`getline()`、`read()`、`readsome()`、`peek()`、`unget()`、`putback()` 或 `ignore()`。 |
| `fpos tellg()`、`seekg(pos)`、`seekg(off, dir)` | 返回或更改流中的当前位置。`g` 是 `get` 的缩写，表示这些方法作用于输入流。`seekg()` 接受绝对位置（`fpos`）或偏移量（`streamoff`）以及偏移起始方向（`seekdir`：参见表 5-4）。 |
| `int sync()` | 将输入流与底层流缓冲区（稍后讨论）同步。这是一个高级的、很少使用的方法。 |

#### I/O 操纵器

`<istream>` 还定义了以下额外的 I/O 操纵器：

| 操纵器 | 描述 |
| --- | --- |
| `ws` | 丢弃流中当前的所有空白字符 |

#### 全局输入流 **<iostream>**

`<iostream>` 头文件提供了以下全局 `istream` 实例：

*   `cin` / `wcin`：从标准 C 输入流 `stdin` 读取

`ios_base::sync_with_stdio()` 函数也会影响 `(``w``)``cin`。请参见前面关于 `cout`、`cerr` 和 `clog` 的解释。

#### 示例

如前所述，`istream` 提供了一个 `getline()` 方法来提取字符。不幸的是，你必须传递一个大小合适的 `char*` 缓冲区。`<string>` 头文件定义了一个更易于使用的 `std::getline()` 方法，它接受一个 `std::string` 作为目标缓冲区。以下示例说明了其用法：

```cpp
int anInt;
double aDouble;
std::cout << "Enter an integer followed by some whitespace" << std::endl;
std::cin >> anInt >> aDouble;
std::cout << "int = " << anInt << ", double = " << aDouble << std::endl;
std::string message;
std::cout << "Enter a string. End input with a * and enter: " << std::flush;
std::getline(std::cin >> std::ws, message, '*');
std::cout << "You entered: '" << message << "'" << std::endl;
```

以下是该程序的一个可能输出：

```
Enter an integer followed by some whitespace
and a double, and press enter: 1    3.2
int = 1, double = 3.2
Enter a string. End input with a * and enter: This is
a multiline test*
You entered: 'This is
a multiline test'
```

### std::iostream **<istream>**

`iostream` 类定义在 `<istream>`（而非 `<iostream>`！）中，它同时继承自 `ostream` 和 `istream`，并提供高级输入和输出操作。它跟踪流中的两个独立位置：一个输入位置和一个输出位置。这就是 `ostream` 拥有 `tellp()` 和 `seekp()` 方法，而 `istream` 拥有 `tellg()` 和 `seekg()` 方法的原因：`iostream` 包含所有这四个方法，因此它们需要不同的名称。除了继承的功能外，它不提供额外的功能。

## 字符串流 **<sstream>**

字符串流允许你在 `std::string`（宽字符版本的流使用 `std::wstring`）上使用流 I/O。该库提供了 `istringstream`（输入，继承自 `istream`）、`ostringstream`（输出，继承自 `ostream`）和 `stringstream`（输入和输出，继承自 `iostream`）。继承图请参见图 5-1。这三个类都有一组类似的构造函数：

表 5-5.

`<ios>` 中定义的 `std::ios_base::openmode` 常量

| openmode | 描述 |
| --- | --- |
| `app` | append 的缩写。每次写入前定位到流的末尾。 |
| `binary` | 以二进制模式打开的流。如果未指定，则以文本模式打开流。区别请参见“文件流”部分。 |
| `in` / `out` | 分别以读取/写入模式打开的流。 |
| `trunc` | 打开流后移除其内容。 |
| `ate` | 打开流后定位到流的末尾。 |

*   `[i|o]stringstream(ios_base::openmode)`：使用给定的 `openmode`（表 5-5 中定义的标志的按位组合）构造一个新的字符串流。
*   `[i|o]stringstream(string&, ios_base::openmode)`：使用给定字符串的副本作为初始流内容，并使用给定的 `openmode` 构造一个新的字符串流。
*   `[i|o]stringstream([i|o]stringstream&&)`：移动构造函数。

前两个构造函数中的 `openmode` 有默认值：`ostringstream` 默认为 `out`，`istringstream` 默认为 `in`，`stringstream` 默认为 `out|in`。对于 `ostringstream` 和 `istringstream`，给定的 `openmode` 始终与默认值组合；例如，对于 `ostringstream`，实际的 `openmode` 是 *给定的 _openmode*`|ios_base::out`。

这三个类都只添加了两个方法：

*   `string str()`：返回底层字符串缓冲区的副本。
*   `void str(string&)`：将给定的字符串复制到底层字符串缓冲区中，替换缓冲区之前的任何内容。

### 示例

```cpp
std::ostringstream oss;
oss << "hello world";
std::istringstream iss("42 3.14");
int myInt;
double myDouble;
iss >> myInt >> myDouble;
std::cout << "int = " << myInt << ", double = " << myDouble << std::endl;
```

## 文件流 **<fstream>**

文件流允许你在文件上使用流 I/O。该库提供了 `ifstream`（输入，继承自 `istream`）、`ofstream`（输出，继承自 `ostream`）和 `fstream`（输入和输出，继承自 `iostream`）。继承图请参见图 5-1。这三个类都有一组类似的构造函数：

*   `[i|o]fstream(filename, ios_base::openmode)`：构造一个文件流，并使用给定的 `openmode` 打开指定的文件。文件可以指定为 `const char*` 或 `std::string&`。如果打开文件失败，则将状态设置为 `failbit`。
*   `[i|o]fstream([i|o]fstream&&)`：移动构造函数。

### 提示

文件流也可以通过本章稍后介绍的文件系统库中的 `path` 来打开，因为 `path` 可以隐式转换为 `string`。

这三个类都添加了以下方法：
*   `open(filename, ios_base::openmode)`：打开一个文件，类似于第一个构造函数。
*   `is_open()`：如果文件已为输入和/或输出打开，则返回 `true`。
*   `close()`：关闭当前打开的文件。任何待处理的输出都会先被写出。

构造函数和 `open()` 方法中的 `openmode`（见表 5-5）有一个默认值：`ofstream` 默认为 `out`，`ifstream` 默认为 `in`，`fstream` 默认为 `out | in`。对于 `ofstream` 和 `ifstream`，给定的 `openmode` 总是与默认值组合使用；例如，对于 `ofstream`，实际的 `openmode` 是 `given_openmode | ios_base::out`。

如果指定了 `ios_base::in` 标志，无论是否与 `ios_base::out` 组合，你试图打开的文件必须已经存在。以下代码以输入和输出方式打开一个文件，如果文件不存在则创建它：

![../images/417649_2_En_5_Chapter/417649_2_En_5_Figg_HTML.png](img/417649_2_En_5_Figg_HTML.png)

### 提示

要验证给定文件是否存在，你也可以使用本章稍后介绍的文件系统库。

如果文件以文本模式（而非二进制模式）打开，则允许库转换某些特殊字符以匹配平台的使用方式。例如，在 Windows 上，行通常以 `\r\n` 结尾，而在 Linux 上，它们通常以 `\n` 结尾。当文件以文本模式打开时，你不需要自己读写 Windows 上的 `\r`；库会为你处理这种转换。

同时支持输入和输出的 `fstream` 类，处理当前位置的方式与其他组合输入输出流（如 `stringstream`）不同。文件流只有一个位置，因此输出和输入位置始终相同。

### 提示

文件流的析构函数会自动关闭文件。

### 示例

以下示例类似于之前为字符串流给出的示例，但使用了文件。在此示例中，`ofstream` 使用 `close()` 显式关闭，而 `ifstream` 则由 `ifs` 的析构函数隐式关闭：

```cpp
const std::string filename = "output.txt";
std::ofstream ofs(filename);
ofs << "Hello, File!" << std::endl;
ofs.close();

std::ifstream ifs(filename);
int myInt;
double myDouble;
ifs >> myInt >> myDouble;
std::cout << "int = " << myInt << ", double = " << myDouble << std::endl;
```

## 流式处理自定义类型

### 自定义 << 和 >> 运算符

你可以编写自己的流输出和提取运算符 `operator<<` 和 `operator>>` 版本。以下是 `Person` 类的两个运算符示例。它使用 `std::quoted()` 操纵器来处理名称中的空格。为了示例方便，假设一个有效的 `Person` 对象需要一个非空的名字：

![../images/417649_2_En_5_Chapter/417649_2_En_5_Figh_HTML.png](img/417649_2_En_5_Figh_HTML.png)

这些运算符可以如下使用（也需要 `<sstream>`）：

![../images/417649_2_En_5_Chapter/417649_2_En_5_Figi_HTML.png](img/417649_2_En_5_Figi_HTML.png)

### 自定义 I/O 操纵器 <ios>

所有流类都提供了一组函数，这些函数本质上允许你向其实例添加状态（功能上等同于添加成员变量）。一个典型的用途（稍后我们将给出示例）是从自定义 I/O 操纵器内部将值存储在流中，然后在自定义的 `<<` 和 `>>` 运算符中使用这些值。自定义的 `locale` 方面（见第 6 章）也可以使用此状态。

以下是这些函数的简要概述（均由 `ios_base` 定义）：

| 方法 | 描述 |
| --- | --- |
| `int xalloc()` | 静态成员函数，生成一个程序范围的唯一索引，以传递给 `iword()` 和/或 `pword()`。此函数是线程安全的。 |
| `long& iword(int) void*& pword(int)` | 成员函数，返回对流实例拥有的 `long` 变量或 `void*` 指针的引用。你传递的整数索引必须首先从 `xalloc()` 获取。 |
| `register_callback(event_callback, int)` | 添加一个回调函数（作为函数指针传递），当调用 `imbue()`、`copyfmt()` 或 `~ios_base()` 时，该函数将被调用。回调无法注销。作为第二个参数传递的整数值（通常是 `xalloc()` 索引）会与回调的任何调用一起传递。 |

使用给定索引首次调用 `iword()` / `pword()` 会返回一个对零初始化值（`0L` / `nullptr`）的引用。后续对 `iword()` / `pword()` 的调用可能会使同一函数先前返回的引用失效（如果发生重新分配）。然而，与给定索引关联的值始终保留（只有 `copyfmt()` 会替换它们）。

`iword()` 和 `pword()` 成员由不相交的数组支持。这意味着相同的 `xalloc()` 索引可以同时用于两者，并且你将获得对不同内存地址的引用。

使用 `register_callback()` 注册的函数必须返回 `void` 并接受如下所示的相同参数类型：

```cpp
void my_callback(std::ios_base::event, std::ios_base&, int);
```

当流调用此类回调函数时，第三个参数是你在注册回调时传递给 `register_callback()` 的整数值（如前所述，该值通常是 `xalloc()` 获取的索引）。`std::ios_base::event` 参数将是下表中列出的枚举值之一。每个枚举值对应流调用已注册回调的时刻：

| `std::ios_base::event` | 回调被调用的时机… |
| --- | --- |
| `erase_event` | …来自 `~ios_base()` 或 `basic_ios::copyfmt()`（后者在 `iword()` 和 `pword()` 值被覆盖之前） |
| `imbue_event` | …在通过 `imbue()` 安装了新的 locale 之后 |
| `copyfmt_event` | …在 `basic_ios::copyfmt()` 替换了所有 `iword()` 和 `pword()` 值之后（但在状态位被替换之前） |

### 提示

你可以使用 `pword()` 存储指向动态分配内存的指针，然后在通过 `register_callback()` 注册的回调内部释放该内存。

#### 示例

在此示例中，我们创建了 `dot()` 和 `nodot()` I/O 操纵器，用于在打印 `Person` 的全名（默认）和仅打印名字首字母之间切换。代码如下：

![../images/417649_2_En_5_Chapter/417649_2_En_5_Figj_HTML.png](img/417649_2_En_5_Figj_HTML.png)

然后可以如下使用 `dot` 操纵器：

```cpp
Person person("Hubert", "Gruber");
std::cout << person << '\n' << dot << person << std::endl;
```

这将输出

```
Hubert Gruber
H. Gruber
```

### 提示

一个可接受参数的可移植输出流操纵器如下所示（输入流操纵器类似）：

![../images/417649_2_En_5_Chapter/417649_2_En_5_Figk_HTML.png](img/417649_2_En_5_Figk_HTML.png)

然后你可以像使用 `<iomanip>` 的操纵器一样使用 `my_manip`：

![../images/417649_2_En_5_Chapter/417649_2_En_5_Figl_HTML.png](img/417649_2_En_5_Figl_HTML.png)

## 流迭代器 <iterator>

`<iterator>` 头文件除了在第 3 章和第 4 章讨论的其他迭代器之外，还定义了两个流迭代器：`istream_iterator` 和 `ostream_iterator`。

### std::ostream_iterator

`ostream_iterator` 是一种输出迭代器，能够通过 `operator<<` 将特定类型的对象序列输出到 `ostream`。要输出的对象类型通过模板类型参数指定。它有一个构造函数，接受一个要使用的 `ostream` 引用，以及一个可选的定界符，该定界符会在每次输出后写入流中。

流迭代器与第 4 章讨论的算法结合使用时非常强大。例如，以下代码片段使用 `std::copy()` 算法将一个 `double` 类型的 `vector` 写入控制台，每个 `double` 后跟一个制表符（此外还需要 `<vector>` 和 `<algorithm>`）：

```cpp
std::vector<double> vec{ 1.11, 2.22, 3.33, 4.44 };
std::copy(std::cbegin(vec), std::cend(vec),
          std::ostream_iterator<double>(std::cout, "\t"));
```

### std::istream_iterator

`istream_iterator` 是一种输入迭代器，能够通过 `operator>>` 逐个提取 `istream` 中特定类型的对象，从而遍历这些对象。要从流中提取的对象类型通过模板类型参数指定。它有三个构造函数：
*   `istream_iterator()`：默认构造函数，生成一个指向流末尾的迭代器。
*   `istream_iterator(istream&)`：构造一个从给定 `istream` 提取对象的迭代器。
*   `istream_iterator(istream_iterator&)`：拷贝构造函数。

与 `ostream_iterator` 类似，`istream_iterator` 与算法结合使用时非常强大。以下示例使用 `for_each()` 算法结合 `istream_iterator`，从标准输入流中读取不定数量的 `double` 值，并求和以计算平均值（此外还需要 `<algorithm>`）：

```cpp
std::istream_iterator<double> begin(std::cin), end;
double sum = 0.0; int count = 0;
std::for_each(begin, end, [&](double value){ sum += value; ++count;});
std::cout << sum / count << std::endl;
```

输入通过按 Windows 上的 Ctrl+Z 或 Linux 上的 Ctrl+D，然后按 Enter 来终止。

我们的第二个示例同时使用了 `istream_iterator` 从控制台读取不定数量的 `double`，以及 `ostream_iterator` 将读取的 `double` 以制表符分隔写入 `stringstream`（此外还需要 `<sstream>` 和 `<algorithm>`）：

```cpp
std::ostringstream oss;
std::istream_iterator<double> begin(std::cin), end;
std::copy(begin, end, std::ostream_iterator<double>(oss, "\t"));
std::cout << oss.str() << std::endl;
```

## 流缓冲区 <streambuf>

如前所述，流类并不直接与内存中的字符串、磁盘上的文件等目标交互。相反，它们使用由 `std::basic_streambuf<CharType>` 定义的*流缓冲区*概念。提供了两个类型别名：`std::streambuf` 和 `std::wstreambuf`，其模板类型参数分别为 `char` 或 `wchar_t`。文件流使用 `std::(w)filebuf`，字符串流使用 `std::(w)stringbuf`，两者都继承自 `(w)streambuf`。

每个流都关联了一个流缓冲区，你可以通过 `rdbuf()` 获取指向它的指针。调用 `rdbuf(streambuf*)` 会返回当前关联的流缓冲区，并将其更改为给定的缓冲区。

流缓冲区可用于编写一个流重定向类，将一个流重定向到另一个流。作为一个基本示例，以下代码片段将所有 `std::cout` 输出重定向到一个文件（此外还需要 `<fstream>`）：

![../images/417649_2_En_5_Chapter/417649_2_En_5_Figm_HTML.png](img/417649_2_En_5_Figm_HTML.png)

### 注意

在更改标准流之一的缓冲区时，不要忘记在终止应用程序之前恢复旧缓冲区，如前面的示例所示。否则，你的代码可能会在某些库实现中崩溃。

它还可以用于实现一个 tee 类，将输出重定向到两个或多个目标流。另一个用途是轻松读取整个文件：

```cpp
std::ifstream ifs("test.txt");
std::stringstream buffer;
buffer << ifs.rdbuf();
```

流缓冲区的确切行为取决于实现。直接使用流缓冲区是一个高级主题，由于篇幅限制，我们无法在此进一步详细讨论。

## 文件系统 <filesystem>

`<filesystem>` 库允许你确定文件系统中存在哪些文件，检查并操作它们的属性，以及创建、复制和删除这些文件。不过，在深入探讨该库的功能之前，我们首先建立一些与文件、路径和路径名相关的基本术语。

### 注意

`<filesystem>` 库不提供读取或写入文件的功能：为此，你需要使用本章前面讨论的文件流。

### 文件、路径和路径名

*文件*是文件系统中保存数据的对象。在该库的术语中，*目录*也是一种*文件*。大多数人所说的“文件”——如文本文件、可执行文件或多媒体文件——被称为*常规文件*。正如后面讨论的，实现通常也支持其他文件类型，例如链接和管道。

*路径*是一系列元素的序列，用于标识文件在文件系统中的位置。它可以标识一个现有文件，也可以标识一个你即将创建的不存在的文件。*路径名*是路径的文本表示形式。

路径名可以以底层文件系统的*原生格式*表示，也可以以可移植的、所谓的库的*通用格式*表示。这种通用格式对应于 POSIX 标准（实际上：在基于 POSIX 的系统中，原生和通用路径名格式通常没有区别）。当以通用格式表示时，路径名由以下组件组成：

```
[root name][root directory][relative path]
```

其中：
*   **[root name]** 是多根文件系统的可选根名称标识。
*   **[root directory]** 是可选的*目录分隔符*。
*   **[relative path]** 是由*目录分隔符*分隔的零个或多个*文件名*序列。

在 Windows 上，`"D:"` 或 `"\\server1"` 可以是根名称的示例。类似 POSIX 的文件系统通常只有一个根。对于此类系统，路径名没有根名称。目录分隔符可以是 `"/"`，也可以是操作系统的首选分隔符（例如，Windows 上的 `"\"`）。这个首选分隔符字符可以通过 `std::filesystem::path::preferred_separator` 获取。

### 注意

原生 Windows 文件系统 API 接受正斜杠 `"/"` 和反斜杠 `"\"` 作为路径名中的目录分隔符，所有 Windows 组件和程序也应如此。Visual Studio 的 `<filesystem>` 实现也接受两者。

路径可以是*绝对路径*或*相对路径*。绝对路径明确标识文件的位置，而相对路径则仅从附加的起始位置开始标识。哪些元素确切决定路径名是绝对还是相对，取决于实现。

Windows 上的一个路径名示例是 `"C:\Windows\System32\notepad.exe"`。它表示一个绝对路径。省略根名称 `"C:"` 会使其成为相对路径（但仍带有根目录 `"\"`）。Linux 文件系统的一个路径名示例是 `"/var/log/kern.log"`。尽管它没有根名称，但它仍然是一个绝对路径。

两个特殊的（相对）路径名是 `"."`，表示当前目录，以及 `".."`，表示父目录。

### 错误报告

文件系统库中与底层文件系统交互的函数通常可能会失败——如果失败，它们会通过以下两种方式之一报告错误：

- 不带`std::error_code&`输出参数的重载在发生错误时会抛出`std::filesystem::filesystem_error`异常。
- 带`std::error_code&`输出参数的重载会将错误存储到给定的错误码中。

如果发生内存分配错误，函数也可能抛出`bad_alloc`异常（即使是带有`error_code&`输出参数的重载也不例外），除非该函数被标记为`noexcept`。

### 注意

为节省篇幅，本文后续内容将不再显示可选的`std::error_code&`参数。但请知悉，每当我们提到某个函数可能失败时，这两种错误报告机制都会存在。不过，并非所有函数都会失败：例如，我们接下来讨论的`path`类的所有成员函数都不会失败（它们完全在路径名字符串层面操作）。但许多处理`path`的非成员函数以及许多目录列表操作则可能失败。

### path类

`std::filesystem::path`表示一个路径，并以底层文件系统的“本机字符编码”，使用“本机路径名格式”存储路径名。`std::filesystem::path::value_type`是此编码所用字符类型的别名，`std::filesystem::string_type`则是`basic_string<value_type>`的别名。所有接受或返回路径名字符串的成员，在需要时都能与通用路径名格式和/或其他字符编码进行转换。

### 注意

`path`的本机路径名不一定（仅）使用首选目录分隔符——例如，在Windows上，有效的本机路径名可能混合使用`'/'`和`'\'`分隔符。在Windows上，`value_type`通常是`wchar_t`；在基于POSIX的系统上，通常是`char`。

#### 构造与赋值

你可以使用以下形式的任意构造函数，从给定的路径名创建`path`对象：`path(pathname[, locale][, format])`，其中：

- `pathname`可以是C风格字符串、`std::basic_string`、`basic_string_view`，或指向字符数组的迭代器范围。如下文所述，支持多种编码。
- `locale`（如果提供）用于将`pathname`转换为文件系统的本机编码。
- `format`是`std::filesystem::path::format`枚举类型的值。可能的取值有`native_format`、`generic_format`和`auto_format`。使用`auto_format`（默认值）时，`pathname`的解释方式由实现定义。不过，构造函数通常会检查给定`pathname`的内容，以确定它是采用本机路径名格式还是通用路径名格式。

如果你不提供`locale`，`pathname`的字符类型可以是`char`、`wchar_t`、`char16_t`或`char32_t`。此时，路径名分别假定使用本机窄字符编码、本机宽字符编码、UTF-16或UTF-32字符编码。但如果你提供了`locale`，则`pathname`的字符类型必须是`char`，并且必须使用平台的本机窄字符编码。

UTF-8路径名也可以通过`std::filesystem::u8path()`得到支持。这个非成员工厂函数从给定的UTF-8编码字符串（类型为`const char*`、`string`或`string_view`，或作为迭代器范围传入）创建一个`path`。`u8path()`始终使用`auto_format`，并且不接受`locale`。

`path`可以被复制、移动和交换。默认构造的`path`是空的。`empty()`方法检查`path`是否包含路径名。

你可以使用`operator=()`或`assign()`替换`path`的路径名。这两个方法接受与构造函数相同的字符串输入和编码，但没有`locale`或`format`参数（使用`auto_format`）。

#### 转换为字符串

你可以使用以下任意函数将`path`转换为路径名字符串：

| 方法 | 描述 |
| --- | --- |
| `c_str()` `native()` `operator string_type()` | 直接访问本机编码下的本机路径名。`c_str()`返回`const value_type*`指针，`native()`返回`const string_type&`引用。 |
| `string()` `wstring()` `u8string()` `u16string()` `u32string()` | 返回本机路径名的副本，分别使用本机窄字符编码、本机宽字符编码、UTF-8、UTF-16和UTF-32进行编码。生成的`basic_string<CharT>`所使用的字符类型分别是`char`、`wchar_t`、`char`、`char16_t`和`char32_t`。 |
| `generic_string()` `generic_wstring()` `generic_u8string()` `generic_u16string()` `generic_u32string()` | 返回以通用格式表示的路径名，使用与前一组函数相同的编码和字符类型。所有本机目录分隔符都被替换为`'/'`。 |
| `string<CharT>()` `generic_string<CharT>()` | 成员函数模板，其模板类型参数列表与`basic_string`相同，其中只有字符类型参数`CharT`是必需的。对于相同的字符类型，返回与对应常规函数相同的值（对于`char`，使用本机窄字符编码）。这些函数模板还接受一个可选的`std::allocator&`参数（关于分配器，请参见第3章）。 |

#### 分解

`path`提供了`begin()`和`end()`方法来遍历其元素。例如：

```cpp
std::filesystem::path my_path("c:/Windows/notepad.exe");
for (const std::filesystem::path& element : my_path)
std::cout << element << ", ";
```

在Windows系统上，此示例输出：

```
"c:", "/", "Windows", "notepad.exe",
```

### 注意

`path`的流插入运算符`<<`会输出被双引号包围的底层本机路径名（如同使用`std::quoted()`一样）。相应的流提取运算符`>>`也会忽略任何存在的包围引号。

如果路径以非根目录分隔符结尾，则会在迭代末尾追加一个空的`path`元素。因此，使用路径名`"c:/Windows/"`重复前面的示例会得到以下输出：

```
"c:", "/", "Windows", "",
```

下表中列出了分解`path`的其他成员。表中还展示了这些方法应用于三个示例`path`（前两个用于Windows文件系统，第三个用于POSIX系统）时返回的`path`对象的路径名。

| 方法 | `c:\Windows\notepad.exe` | `d:\` | `gonzo/.profile` |
| --- | --- | --- | --- |
| `root_name()` | `c:` | `d:` | (空) |
| `root_directory()` | `\` | `\` | (空) |
| `root_path()` | `c:\` | `d:\` | (空) |
| `relative_path()` | `Windows\notepad.exe` | (空) | `gonzo/.profile` |
| `parent_path()` | `c:\Windows` | `d:\` | `gonzo` |
| `filename()` | `notepad.exe` | (空) | `.profile` |
| `extension()` | `.exe` | (空) | (空) |
| `stem()` | `notepad` | (空) | `.profile` |

从这些示例可以看出，`path`的扩展名从文件名中最右侧的句点开始。但如果文件名的第一个字符是句点，则该句点会被忽略。特殊文件名`"."`和`".."`也没有扩展名。另请注意，仅由根元素组成的`path`的父`path`就是该`path`本身。

对于上表中的每个方法，都有一个对应的`has_x()`方法返回布尔值（例如`has_root_name()`、`has_filename()`等）。

### 注意

由于目录也是文件，如果给定的`path`指向一个目录，`filename()`将返回该目录的名称。但请记住，如果路径名以目录分隔符结尾，则会在路径末尾添加一个额外的空元素。在这种情况下，`filename()`将返回一个空的`path`（且`has_filename()`将返回`false`）。示例如下：

![../images/417649_2_En_5_Chapter/417649_2_En_5_Fign_HTML.png](img/417649_2_En_5_Fign_HTML.png)

#### 组合

有两种机制用于组合`path`：

1.  你可以通过`operator/=`、`operator/`或`append()`方法来*追加*`path`。
2.  你可以通过`operator+=`或`concat()`方法来*拼接*`path`（`path`没有`operator+`）。

关键区别在于：如果第一个路径名尚未以分隔符结尾，`/=`、`/`和`append()`会在两个路径名之间插入一个（首选）目录分隔符；而`+=`和`concat()`则直接拼接路径名，不插入任何分隔符。所有组合方法都接受`path`对象，以及与`path`构造函数相同的字符串输入（但不包含`locale`或`format`参数）。

以下是一个追加和拼接路径名的示例：

![../images/417649_2_En_5_Chapter/417649_2_En_5_Figo_HTML.png](img/417649_2_En_5_Figo_HTML.png)

假设`ind`等于`10`，上述函数将生成一个包含路径名`"c:\temp\file10.log"`的`path full_path`。

拼接操作会盲目地拼接路径名，即使这会导致无效路径。例如，如果`temp_dir`按之前定义，那么人为构造的语句`temp_dir += temp_dir;`将产生无效的路径名`"c:\tempc:\temp"`。

另一方面，追加两个`path`（`p1`和`p2`）绝不会导致无效的`path`，并且在混合绝对路径和相对路径时具有一些特殊语义：

- 如果`p2`是绝对路径，或者其根名称非空且与`p1`不同，则结果为`p2`。
- 否则，将`p2`的本地格式路径名（不含其根名称）追加到`p1`的路径名之后。如果`p2`包含根目录，则会先移除`p1`的所有根目录和整个相对路径。

![../images/417649_2_En_5_Chapter/417649_2_En_5_Figp_HTML.png](img/417649_2_En_5_Figp_HTML.png)

### 注意

双反斜杠源于`path`的流插入运算符使用了`std::quoted()`，并且反斜杠既是Windows上首选的目录分隔符，也是`std::quoted()`的默认转义字符。

#### 修改

下表列出了一些用于修改给定`path`对象的方法。

| 方法 | 描述 |
| --- | --- |
| `clear()` | 将`path`转换为空`path`。 |
| `make_preferred()` | 将所有通用目录分隔符`'/'`转换为本地首选分隔符（Windows上为`'\'`）。 |
| `remove_filename()` | 移除`path`的文件名部分（如果有）。 |
| `replace_filename(p)` | 移除`path`的文件名部分（如果有），然后像使用`/=`一样追加`p`。参数`p`可以是任何`path`，不限于单个文件名。 |
| `replace_extension(p={})` | 移除`path`的扩展名部分，然后像使用`+=`一样拼接`p`。如果`p`为空（或省略），则相当于移除扩展名。如果`p`非空且本身不以点号开头，则会在`p`之前插入一个额外的点号。 |

### 文件链接

文件系统*链接*将文件名与一个文件关联起来。多个链接可以指向同一个文件。通常，链接有两种类型：硬链接和符号链接。*硬链接*可以看作是一个`shared_ptr`：如果指向某个文件的最后一个硬链接被移除，该文件本身也会被移除。它也很像C++引用，因为硬链接通常与真实文件无法区分。另一方面，*符号链接*的行为更像原始指针：它只是文件系统存储的一个路径，指向另一个文件。如果该文件不存在，则称该符号链接为*悬空*。术语“符号链接”通常简称为*symlink*。

大多数平台都支持硬链接和符号链接。所有符合POSIX标准的操作系统都支持它们，大多数Windows系统使用的NTFS文件系统也支持。

### 警告

Windows中的*快捷方式*不是文件系统链接。像Windows资源管理器这样的应用程序只是将它们当作链接处理，但对于文件系统而言，它们只是扩展名为`.lnk`的普通文件。虽然不太为人所知，但Windows用户可以通过`mklink`命令提示符命令，或各种第三方应用程序和Windows资源管理器扩展来创建实际的符号链接或硬链接。

下表列出了所有与文件系统链接相关的函数：

| 函数 | 描述 |
| --- | --- |
| `create_hard_link(t,l)` `create_symlink(t,l)` `create_directory_symlink(t,l)` | 在`路径 l`处创建一个硬/符号链接，该链接指向目标`路径 t`处的文件。对于符号链接，目标文件不必存在。可移植代码应使用`create_directory_symlink()`来创建指向目录的符号链接，尽管在某些平台上（尤其是POSIX系统），你也可以使用`create_symlink()`来实现。 |
| `read_symlink(link)` | 返回符号链接的目标`path`。如果给定的`path`不指向符号链接文件，则失败。 |
| `copy_symlink(from,to)` | 在`路径 to`处创建一个新的符号链接，该链接指向与`from`处的符号链接相同的目标。如果后者`path`不对应于符号链接文件，则失败。 |
| `hard_link_count(path)` | 返回由`path`标识的文件系统对象的硬链接数量。 |
| `is_symlink(path)` | 如果已知`path`标识一个符号链接，则返回true；否则返回false。另请参见表5-6。 |

### 路径规范化

处于*规范形式*的通用路径名仅使用首选的目录分隔符，并且不包含任何冗余的目录分隔符或`"."`和`".."`元素。例如，在Windows上，`"/../Windows//./Temp/../win.ini"`的规范形式是`"\Windows\win.ini"`。如果一个路径的通用路径名处于规范形式，则该路径处于规范形式。

以下函数生成规范形式或接近规范形式的`path`：

| 函数 | 描述 |
| --- | --- |
| `p.lexically_normal()` | 返回一个`path`，其通用路径名是`p`的通用路径名的规范形式。此成员函数不访问文件系统，而是纯粹在*词法*层面操作——即通过检查和操作路径名字符串。这意味着规范化过程中不会解析符号链接：有关执行此操作的变体，请参见`canonical()`。 |
| `canonical(p)` | 返回一个绝对`path`，该路径指向与`p`相同的文件，但其通用路径名不包含符号链接、`"."`或`".."`元素。请注意，标准不保证生成的`path`会处于规范形式（例如，其路径名可能包含非首选或冗余的目录分隔符）。如果路径`p`不存在，则失败。 |
| `weakly_canonical(p)` | 将构成现有路径的最长前导元素序列转换为类似于`canonical()`的结果，然后追加剩余元素。生成的`path`处于规范形式。 |

### 注意

尽管空`path`的规范形式是空`path`，但当输入非空时，规范化永远不会产生空`path`。相反，像`"./"`和`"dir/.."`这样的路径会被规范化为`"."`。

### 当前工作目录

`std::filesystem::current_path()`返回与进程关联的当前*工作目录*的绝对`path`。它通常初始化为启动应用程序的目录，该目录可能对应也可能不对应于可执行文件所在的目录。这也是默认用于解析相对路径的路径，如下一小节所示。

### 绝对路径与相对路径

下表假设存在以下两个`path`用于示例：

| 函数 | 返回值说明 |
| --- | --- |
| `p.is_absolute()`, `p.is_relative()` | 若路径分别表示绝对路径或相对路径，则返回`true`，否则返回`false`。例如：`abs.is_absolute() == true`, `rel.is_relative() == true` |
| `absolute(p)` | 返回`p`转换为绝对路径后的结果。结果取决于当前工作目录。例如，假设工作目录为`"D:\temp\App1\x64"`，则`absolute(rel) == "D:\\temp\\App1\\log.txt"` |
| `p.lexically_relative(base)` | 返回`p`相对于给定基路径`base`的表示。例如：`abs.lexically_relative("c:/")` `== "Windows\\notepad.exe"`, `abs.lexically_relative("c:/Windows/")` `== "notepad.exe"`, `abs.lexically_relative("c:/Windows/Temp")` `== "..\\notepad.exe"`, `abs.lexically_relative(abs) == "."` 与后文讨论的非成员函数不同，此纯词法操作不遵循符号链接。若根名称不匹配、其中一个路径为绝对路径而另一个不是，或`base`包含根目录而`p`不包含，则返回空`path`。 |
| `p.lexically_proximate(base)` | 若`p.lexically_relative(base)`不为空则返回该值，否则返回`p`。例如：`abs.lexically_relative("d:/Temp/") == ""`, `abs.lexically_proximate("d:/Temp/") == "c:/Windows/notepad.exe"` |
| `relative(p, base = current_path())` | 等价于`weakly_canonical(p).lexically_relative(weakly_canonical(base))` |
| `proximate(p, base = current_path())` | 等价于`weakly_canonical(p).lexically_proximate(weakly_canonical(base))` |

```
std::filesystem::path abs("c:/Windows/notepad.exe");
std::filesystem::path rel("../log.txt");
```

### 注意事项

`[lexically_]relative()` / `proximate()` 函数均假定给定的`基路径`指向一个目录。因此，路径名的文件名部分始终会被视为目录名，即使它并非如此。例如：

`relative(abs, "c:/Users/log.txt") == "..\\..\\Windows\\notepad.exe"`

### 路径比较

两个路径可使用下表中的函数进行比较。

| 函数 | 描述 |
| --- | --- |
| `equivalent(p1, p2)` | 双向比较，若两个`path`在解析相对路径以及所有硬链接和符号链接后指向同一位置，则返回`true`。若任一`path`不存在则失败。 |
| `p1.compare(p2)`, `p1.compare(str)` | 三向词法比较方法（返回`int`）。不解析硬链接或符号链接：比较纯粹通过原生路径名元素的三向字符串比较（如同使用`basic_string::compare()`）进行。具体结果确定如下：• 若路径具有不同的根名称，则返回这些名称的比较结果。• 否则，若`p1`没有根目录而`p2`有，则返回负值；若`p1`有根目录而`p2`没有，则返回正值。• 否则，对所有路径元素进行逐元素的三向字符串比较，如同同时遍历两个`path`的`relative_path()`部分，并在比较前对每个元素应用`native()`。返回第一个非零值。若所有对应元素比较相等，则当`p1`元素较少时返回负值，`p2`元素较多时返回正值，否则返回零。 |
| `==`, `!=`, `<`, `<=`, `>`, `>=` | 双向词法比较运算符。语义等价于`compare()`。 |

### 文件状态

`file_status`对象存储两个属性：文件类型和文件权限。你可以通过`std::filesystem::status(path)`或在目录遍历期间从`directory_entry`获取文件的`file_status`（后文详述）。对于符号链接，`status()`返回链接目标的`file_status`。`symlink_status()`与`status()`基本等价，区别在于对于符号链接，它获取的是符号链接文件本身的状态。

除了一组带有可选类型和权限值（按此顺序）的构造函数外，`file_status`仅包含`type()`和`permissions()`的获取器和设置器。没有其他成员。

### 注意事项

修改`file_status`对实际文件没有影响。因此，通常你不会使用`file_status`的设置器（或其构造函数）。通常你会从`[` `symlink_` `]status()`函数获取`file_status`，然后使用其获取器检查文件的类型或权限。要修改文件权限，可以使用后文讨论的`permissions()`函数。文件的类型无法更改。

### 文件类型

某些文件系统提供的文件类型不仅限于常规文件、目录和链接。表 5-6 概述了可能的文件类型及其相关功能。

表 5-6.

用于确定文件类型的函数和`std::filesystem::file_type`枚举值概览

| `file_type` | 函数 | 如果文件…… |
| --- | --- | --- |
| `regular` | `is_regular_file()` | ……是常规文件。 |
| `directory` | `is_directory()` | ……是目录。 |
| `symlink` | `is_symlink()` | ……是符号链接。 |
| `block` | `is_block_file()` | ……是块特殊文件。 |
| `character` | `is_character_file()` | ……是字符特殊文件。 |
| `fifo` | `is_fifo()` | ……是 FIFO 文件（也称为管道文件）。 |
| `socket` | `is_socket()` | ……是套接字文件。 |
| | `exists()` | ……存在。 |
| `not_found` | | ……不存在。 |
| | `is_other()` | ……存在且不是常规文件、目录或符号链接。 |
| `unknown` | | ……是已存在但无法确定其类型的文件（例如，由于权限不足）。 |
| `none` | | ……是尚未确定类型的文件（例如，默认构造的 `file_status`），或者在确定其类型时发生错误的文件。 |
| | `status_known()` | ……是已确定类型的文件。即，其类型不同于 `none`（并且*不*不同于 `unknown`，正如函数名所暗示的那样！）。 |

确定文件类型的第一个选项是使用 `file_status` 的 `type()` 方法返回的 `file_type`。此作用域枚举类型的可能值列于表 5-6 的第一列（允许实现定义额外的值）。

第二个选项是表中第二列列出的函数。它们既作为 `std::filesystem` 命名空间中的非成员函数存在，也作为 `directory_entry` 的成员函数存在（参见关于目录列表的章节）。非成员函数接受 `path` 或 `file_status`。

### 提示

如果需要对给定的 `path` 调用多个 `is_`*文件类型*`(my_path)` 函数，更高效的方法是先获取 `status = file_status(my_path)`，然后使用 `is_`*文件类型*`(status)`。

### 文件权限

大多数文件系统允许对单个文件和目录设置文件权限。C++ 文件系统库支持此类权限。它提供了一个名为 `std::filesystem::perms` 的枚举，其值可以按位组合来描述文件或目录的权限。下表列出了所有可用的枚举值。

| `perms` | 值 | 描述 |
| --- | --- | --- |
| `none` | `0` | 未对该文件设置任何权限。 |
| `owner_read` `owner_write` `owner_exec` `owner_all` | `0400` `0200` `0100` `0700` | 文件所有者拥有读、写或执行权限。`owner_all` = `owner_read | owner_write | owner_exec`。 |
| `group_read` `group_write` `group_exec` `group_all` | `040` `020` `010` `070` | 文件用户组中的用户拥有读、写或执行权限。`group_all` = `group_read | group_write | group_exec`。 |
| `others_read` `others_write` `others_exec` `others_all` | `04` `02` `01` `07` | 其他用户拥有读、写或执行权限。`others_all` = `others_read | others_write | others_exec`。 |
| `all` | `0777` | 等同于 `owner_all | group_all | others_all`。 |
| `set_uid` `set_gid` | `04000` `02000` | 执行时设置用户 ID 或组 ID。适用于对可执行文件进行设置。当用户执行设置了 `set_uid` 或 `set_gid` 权限标志的文件时，该用户的权限会临时提升至可执行文件所有者或所属组的权限级别。 |
| `sticky_bit` | `01000` | 此权限的含义取决于操作系统。例如在 Linux 上，设置了 `sticky_bit` 权限标志的目录中的文件，只能由文件所有者、目录所有者或 root 用户删除或重命名。如果目录未设置 `sticky_bit` 权限，则任何对该目录拥有写和执行权限的用户都可以删除或重命名该目录中的任何文件。 |
| `mask` | `07777` | 等同于 `all | set_uid | set_gid | sticky_bit`。 |
| `unknown` | `0xFFFF` | 文件权限未知。 |

在类 Unix 系统上，`read`、`write` 和 `exec` 权限对目录具有以下语义：

*   `read` 授予列出目录中文件名称的能力。要访问文件本身或其名称之外的任何元信息，你需要 `exec` 权限。

*   `write` 授予在目录内创建、删除和重命名文件的能力。

*   `exec` 授予*搜索*目录的能力——即访问已知名称文件的内容和元信息（如文件类型、大小、权限等）。要列出目录内的文件名，仍然需要 `read` 权限。

### 注意

并非所有实现都支持所有文件权限。例如，Visual Studio 的实现基本上只区分只读文件（未设置任何 `write` 位）和非只读文件（设置了所有 `all` 位）。所有者、组或其他用户之间没有区别。

`std::filesystem::permissions()` 函数可用于修改给定文件的权限：

```
void permissions(const path& path, perms permissions
[, perm_options o = perm_options::replace]);
```

`std::filesystem::perm_options` 参数指定如何将权限应用于给定文件。它是一个具有以下值的枚举：

| `perm_options` | 描述 |
| --- | --- |
| `replace` | 给定的权限替换当前文件的权限。这是默认行为。 |
| `add` | 给定的权限与当前文件的权限进行按位或运算。 |
| `remove` | 给定权限的补码与当前文件的权限进行按位与运算。 |
| `nofollow` | 默认情况下，会修改符号链接指向的文件的权限。但是，如果指定了 `nofollow` 选项，则会修改符号链接文件本身的权限。 |

### 创建、复制、删除和重命名

表 5-7.

用于控制 `copy()` 和 `copy_file()` 操作的 `std::filesystem::copy_options` 可按位组合的枚举值

| `copy_options` | 描述 |
| --- | --- |
| **用于控制 `copy()` 或 `copy_file()` 对现有目标行为的 `copy_options`** |
| `none` | 失败并报告错误。（默认） |
| `skip_existing` | 不覆盖现有目标。 |
| `overwrite_existing` | 始终覆盖现有目标。 |
| `update_existing` | 仅当新文件更新时才覆盖现有目标。 |
| **用于控制 `copy()` 对子目录行为的 `copy_options`** |
| `none` | 跳过子目录。（默认） |
| `recursive` | 递归复制子目录。 |
| **用于控制 `copy()` 对符号链接行为的 `copy_options`** |
| `none` | 跟随符号链接，并复制它们指向的文件。（默认） |
| `copy_symlinks` | 将符号链接作为符号链接复制。 |
| `skip_symlinks` | 不复制符号链接（既不作为符号链接，也不作为它们指向的文件）。 |
| **用于控制 `copy()` 行为的 `copy_options`** |
| `none` | 复制所有内容。（默认） |
| `directories_only` | 仅复制目录结构。不复制非目录文件。 |
| `create_symlinks` | 不复制文件，而是创建指向源文件的符号链接。除非目标路径位于当前目录，否则源路径应为绝对路径。 |
| `create_hard_links` | 不复制文件，而是创建指向源文件的硬链接。 |

| 函数 | 描述 |
| --- | --- |
| `create_directory(p)`, `create_directory(p, from)` | 在给定的`路径 p`处创建一个目录。如果提供了第二个`路径`，则会从该路径必须指向的现有目录中复制某些属性（例如文件权限）。具体复制哪些属性取决于操作系统。如果创建了新目录，则返回 `true`，否则返回 `false`。如果目标目录已存在，则返回 `false`，但不会指示失败。 |
| `create_directories(p)` | 对给定路径中任何不存在的目录调用 `create_directory()`。如果创建了一个或多个新目录，则返回 `true`，否则返回 `false`。 |
| `copy(from, to)`, `copy(from, to, options)`, `copy_file(from, to)`, `copy_file(from, to, opts)` | `copy()` 复制常规文件、目录或符号链接；`copy_file()` 仅复制常规文件。如果提供了指向错误文件类型的`路径`，或者 `from` 和 `to` 是等效路径，则操作失败。具体行为由所选的 `copy_options` 标志控制：参见表 5-7。如果设置了同一选项组（表 5-7 中的分组行）中的多个标志，则 `copy()/copy_file()` 的行为是未定义的。 |
| `remove(path)` | 删除文件、符号链接或空目录。如果 `path` 对应一个非空目录，则操作失败。不追踪符号链接：即删除的是符号链接文件本身，而非其目标。如果文件存在并被移除，则返回 `true`；否则返回 `false`。 |
| `remove_all(path)` | 如果 `path` 是一个目录，则递归删除其内容，如同先调用 `remove()`，再调用 `remove(path)`。 |
| `rename(from, to)` | 移动或重命名文件。如果 `to` 是某个现有文件的`路径`，则该文件会被删除并替换。`from` 和 `to` 必须同时指向目录文件，或同时指向非目录文件。如果 `from` 和 `to` 是等效`路径`，则不执行任何操作。如果 `to` 以点或双点结尾，或者命名了一个以目录分隔符结尾的不存在的目录，则操作失败。不追踪符号链接：如果 `from` 是符号链接，则重命名的是该链接本身，而非其目标。如果 `to` 是现有的符号链接，则替换的是该链接本身，而非其目标。 |

### 文件大小与可用空间

你可以使用 `std::filesystem::file_size(const path&)` 查询文件的大小。对于常规文件，它返回当前文件大小（以字节为单位，类型为 `std::uintmax_t`，这是你平台支持的最大整数类型的别名）。始终追踪符号链接。对于任何其他类型的文件，尤其是目录，结果是实现定义的。失败时返回 `-1`。

你可以使用 `std::filesystem::resize_file(const path&, uintmax_t)` 更改文件的大小。如果增加文件大小，文件末尾将补零；否则，文件将被截断为更小的大小。

`std::filesystem::space(const path&)` 可用于获取包含给定路径的文件系统的信息。它返回一个 `std::filesystem::space_info` 结构体，包含以下 `uintmax_t` 成员：
* `capacity`：文件系统的总大小（字节）
* `free`：文件系统上的空闲字节数
* `available`：非特权进程可用的空闲字节数（小于或等于 `free`）

任何无法确定的 `space_info` 成员都会被设置为 `-1`。

### 目录列表

使用 `directory_iterator` 可以轻松遍历目录中的所有文件，如下例所示：
![../images/417649_2_En_5_Chapter/417649_2_En_5_Figq_HTML.png](img/417649_2_En_5_Figq_HTML.png)

`directory_iterator` 类型也支持基于范围的 `for` 循环（通过让 `begin(iter)` 返回 `iter`，`end(iter)` 返回一个默认构造的迭代器）：
```cpp
for (auto& entry : std::filesystem::directory_iterator("."))
    if (entry.is_regular_file())
        std::cout << entry.path().filename() << '\n';
```
要递归遍历目录结构，你可以类似地使用 `recursive_directory_iterator`：
```cpp
for (auto& entry : std::filesystem::recursive_directory_iterator("."))
    if (entry.is_regular_file())
        std::cout << entry.path().filename() << '\n';
```
一个不是结束迭代器的目录迭代器指向一个 `directory_entry`。除了常规的复制和移动成员，以及一个接受给定 `path` 的（显式）构造函数外，`directory_entry` 还提供以下成员：

| 方法 | 描述 |
| --- | --- |
| `refresh()` | 刷新 `directory_entry` 内缓存的所有文件属性。任何其他访问器函数通常返回在目录列表期间或上次刷新 `directory_entry` 时缓存的值。 |
| `path()` `operator const path&()` | 返回 `directory_entry` 所引用的 `path`。 |
| `assign(p)` | 为 `directory_entry` 分配一个新的 `path` `p`，并调用 `refresh()`。 |
| `replace_filename(p)` | 替换 `directory_entry` 路径的文件名，如同调用 `assign(path().replace_filename(p))`。这不会对底层文件系统进行更改。 |
| `file_size()` `hard_link_count()` `last_write_time()` `status()` `symlink_status()` | 返回条目文件的属性，如同在 `path()` 上调用同名的非成员函数。 |
| `is_`*文件类型*`()` `exists()` | 一组成员，其名称和语义与表 5-6 中描述的非成员函数相同（有一个例外：没有 `status_known()` 成员）。 |

`directory_iterator` 和 `recursive_directory_iterator` 都有接受 `directory_options` 作为第二个参数的构造函数，这是一个枚举，包含以下可以按位组合的值：

| `directory_options` | 描述 |
| --- | --- |
| `none` | 默认行为：既不设置 `follow_directory_symlink`，也不设置 `skip_permission_denied`。 |
| `follow_directory_symlink` | 在迭代过程中追踪指向目录的符号链接。此选项仅影响递归迭代期间遇到的子目录（因此对 `directory_iterator` 无效）。如果初始目录是符号链接，则始终追踪该链接。 |
| `skip_permission_denied` | 当迭代因权限不足而无法进入目录时，不报告错误。此选项影响初始目录和所有递归子目录。 |

对于这两种迭代器类型，目录内的迭代顺序是未指定的。特殊文件 `"."` 和 `".."` 始终被跳过。在迭代期间被删除或添加的文件是否仍会出现在迭代中，这是未指定的。

`recursive_directory_iterator` 以深度优先的方式遍历目录结构。更具体地说：如果迭代器在指向一个目录时递增，则该迭代器会先递归地列出其内容，然后再返回到父目录的迭代。它具有以下额外的方法：

| 方法 | 描述 |
| --- | --- |
| `depth()` | 返回当前的递归深度（初始为零，每次迭代器进入一个新的子目录时递增） |
| `pop()` | 放弃当前目录的迭代，并返回到父目录中文件的迭代 |
| `disable_recursion_pending()` | 阻止 `recursive_directory_iterator` 进入当前文件（如果该文件是目录）。每次迭代器递增时重置 |
| `recursion_pending()` | 检查是否已为当前文件调用了 `disable_recursion_pending()` |

## C 风格文件工具 `<cstdio>`

在 C++17 之前，`<cstdio>` 头文件中的以下 C 风格函数是标准库中唯一可移植的文件工具：

| 函数 | 描述 |
| --- | --- |
| `int remove(filename)` | 删除指定文件名的文件。成功时返回 `0`。当发生错误时，是否设置 `errno`（参见第 8 章）由实现决定。 |
| `int rename(old, new)` | 将名为 `old` 的文件重命名为 `new`。如果支持，文件也可以移动到不同的路径。成功时返回 `0`。当发生错误时，是否设置 `errno`（参见第 8 章）由实现决定。 |
| `FILE* tmpfile()` | 打开一个新建的文件，该文件具有生成的唯一名称，用于二进制输出。返回的 `FILE*` 指针可用于，例如，下一节简要讨论的 C 风格 I/O 函数。临时文件在关闭时（例如，使用 `std::fclose(FILE*)`）会自动删除。如果无法创建文件，则返回 `nullptr`。 |
| `char* tmpnam(char*)` | 创建一个唯一的、当前不存在的文件名。如果提供了 `char*` 参数，结果将存储在该指针指向的缓冲区中，并返回相同的指针。提供的 `char*` 缓冲区长度必须至少为 `L_tmpnam` 字节。如果参数为 `nullptr`，则返回指向内部静态缓冲区的指针，其中存放了文件名。如果无法生成文件名，则返回 `nullptr`。 |

### 注意
`tmpnam()` 不保证是线程安全的。它也不会创建文件，因此另一个进程始终有可能在您的进程之前创建同名的文件。`tmpfile()` 没有这些问题，但与 C++ 文件流不兼容，也不能用于创建目录。原生 API（例如 POSIX 或 Windows API）通常提供更好的创建临时文件的基元。诸如 Boost.Filesystem 和 Qt 之类的第三方库提供了合适的可移植解决方案。

## C 风格输出和输入 `<cstdio>`

除了文件工具之外，`<cstdio>` 头文件还定义了基于字符的 I/O 函数（`getc()`、`putc()` 等）和格式化 I/O 函数（`printf()`、`scanf()` 等）。所有 C 风格 I/O 功能都被类型安全的 C++ 流所取代，后者还具有定义更明确、可移植的错误处理。^(¹⁴) 不过，本节将讨论 `std::printf()` 和 `std::scanf()` 函数族，并且仅讨论这些，因为它们由于其紧凑的格式化语法，有时比 C++ 流更方便。

### std::printf() 函数族

以下 `printf()` 函数族在 `<cstdio>` 中定义：
```cpp
std::printf(const char* format, ...)
std::fprintf(FILE* file, const char* format, ...)
std::snprintf(char* buffer, size_t bufferSize, const char* format, ...)
std::sprintf(char* buffer, const char* format, ...)
```
它们分别将格式化输出写入标准输出、文件、指定大小的缓冲区或缓冲区，并返回写入的字符数。最后一个 `sprintf()` 不如 `snprintf()` 安全。它们都在 `format` 字符串之后具有可变数量的参数。还有以 `v` 为前缀的版本，它们接受 `va_list` 作为参数：例如，`vprintf(const char* format, va_list)`。对于前三个，还提供了宽字符版本：`(v)wprintf()`、`(v)fwprintf()` 和 `(v)swprintf()`。

给定的 `format` 字符串控制输出的格式化方式。此 `format` 字符串的所有字符都按原样写出，但以 `%` 开头的序列除外。格式化选项的基本语法是 `%` 后跟一个*转换说明符*。这告诉 `printf()` 如何解释可变长度参数列表中的下一个值。传递给 `printf()` 的参数必须与 `format` 中的 `%` 指令顺序相同。表 5-8 解释了可用的转换说明符。列出的预期参数类型适用于未使用长度修饰符的情况（稍后讨论）。

**表 5-8.** `printf()` 类函数的可用转换说明符

| 说明符 | 描述 |
| --- | --- |
| `d`, `i` | 将 `signed int` 参数转换为十进制表示形式 [`-`]`ddd`。 |
| `o`, `u`, `x`, `X` | 将 `unsigned int` 参数转换为八进制 (`o`)、十进制 (`u`) 或十六进制表示形式，后者使用小写 (`x`) 或大写 (`X`) 数字。 |
| `f`, `F` | 将 `double` 参数转换为十进制表示法，格式为 [`-`]`ddd.dd`（分别使用小写或大写字母表示无穷大和 NaN 值）。 |
| `e`, `E` | 将 `double` 参数转换为科学记数法：即 [`-`]`d.dde±dd` 或 [`-`]`d.ddE±dd`（同样，特殊值使用小写/大写字母）。 |
| `g`, `G` | 将 `double` 参数转换为类似于 `f`/`F` 或 `e`/`E` 的格式，以对给定值和精度更紧凑的为准。仅当指数大于或等于精度，或小于 -4 时，才使用 `e`/`E`。 |
| `a`, `A` | 将 `double` 参数转换为十六进制格式： [`-`]`0xh.hhhp±d` 或 [`-`]`0Xh.hhhP±d`（无穷大和 NaN 值像 `f`、`F` 一样打印）。 |
| `c` | 将 `int` 参数转换为单个 `unsigned char`。 |
| `s` | 参数是指向 `char` 数组的指针。精度指定要输出的最大字节数。如果未指定精度，则写入直到空终止符的所有内容。注意：*不要*将 `std::string` 对象直接作为 `%s` 修饰符的参数传递！ |
| `p` | 参数被解释为 `void` 指针，并将该指针转换为实现定义的格式。 |
| `n` | 参数是指向 `signed int` 的指针，该指针接收本次 `printf()` 调用迄今为止写出的字符数。 |
| `%` | 输出一个 `%` 字符。不得传递相应的参数。 |

# C 风格 I/O 函数与格式化详解

### 注意

C 风格的 I/O 函数不是类型安全的。如果你的转换说明符指示将某个参数值解释为 `double`，那么该参数必须是一个真正的 `double`（而不能是 `float` 或整数）。如果传入了错误的类型，代码仍然可以编译和运行，但这通常不会有好结果。这也意味着你绝不应该直接将 C++ 的 `std::string` 作为字符串转换说明符的参数传递；相反，应该像下面的示例那样使用 `c_str()`。

下面的示例打印了传统美国民谣《99 Bottles of Beer》的歌词：

```cpp
std::string bottles = "bottles of beer";
char on_wall[99];
for (int i = 99; i > 0; --i) {
    snprintf(on_wall, sizeof(on_wall), "%s on the wall", bottles.c_str());
    printf("%d %s, %d %s.\n", i, on_wall, i, bottles.c_str());
    printf("Take one down, pass it around, %d %s.\n", i-1, on_wall);
}
```

格式化选项比目前讨论的基本转换要强大得多。`%` 指令的完整语法如下（`<` 和 `>` 标签仅用于说明）：

```
%[flags][width][.precision][length_modifier]conversion
```

其中

表 5-10：所有数值转换说明符的长度修饰符

| 修饰符 | d, i | o, u, x, X | n | `a`, `A`, `e`, `E`, `f`, `F`, `g`, `G` |
| :--- | :--- | :--- | :--- | :--- |
| *(无)* | `int` | `unsigned int` | `int*` | `double` |
| `hh` | `char` | `unsigned char` | `char*` |  |
| `h` | `short` | `unsigned short` | `short*` |  |
| `l` | `long` | `unsigned long` | `long*` |  |
| `ll` | `long long` | `unsigned long long` | `long long*` |  |
| `j` | `intmax_t` | `uintmax_t` | `intmax_t*` |  |
| `z` | `size_t` | `size_t` | `size_t*` |  |
| `t` | `ptrdiff_t` | `ptrdiff_t` | `ptrdiff_t*` |  |
| `L` |  |  |  | `long double` |

表 5-9：可用标志

| 标志 | 描述 |
| :--- | :--- |
| `-` | 左对齐输出。默认情况下，输出是右对齐的。 |
| `+` | 总是输出数字的符号，即使对于正数也是如此。 |
| *空格*字符 | 如果要输出的数字是非负数或没有产生字符，则在输出前加上一个空格。如果同时指定了 `+`，则忽略此标志。 |
| `#` | 输出所谓的*替代形式*。对于 `x` 和 `X`，如果数字不为零，结果会加上 `0x` 或 `0X` 前缀。对于所有浮点说明符（`a`、`A`、`e`、`E`、`f`、`F`、`g` 和 `G`），输出始终包含小数点字符。对于 `g` 和 `G`，不会移除尾随零。对于 `o`，精度会增加，使得输出的第一个数字为零。 |
| `0` | 对于所有整数和浮点转换说明符（`d`、`i`、`o`、`u`、`x`、`X`、`a`、`A`、`e`、`E`、`f`、`F`、`g` 和 `G`），填充使用零而不是空格。如果同时指定了 `-`，或者对于所有整数说明符与精度结合使用时，则忽略此标志。 |

*   `<flags>`：零个或多个改变转换说明符含义的标志。参见表 5-9。
*   `<width>`：可选的*最小*字段宽度（绝不会进行截断：仅进行填充）。如果转换后的值的字符数少于指定的宽度，则会应用填充。默认情况下，使用空格进行填充。`<width>` 可以是一个非负整数，也可以是 `*`，后者表示从参数列表中取一个整数参数作为宽度。该宽度必须位于要格式化的值之前。
*   `<precision>`：一个点号后跟一个可选的非负整数（如果未指定，则假定为 0），或者一个 `*`，同样表示从参数列表中取一个整数参数作为精度。精度是可选的，并决定以下内容：
    *   对于 `s`，是最大字节数。默认情况下，期望一个以零结尾的字符数组。
    *   对于所有整数转换说明符（`d`、`i`、`o`、`u`、`x` 和 `X`），是要输出的最小位数。默认值：1。
    *   对于大多数浮点转换说明符（`a`、`A`、`e`、`E`、`f` 和 `F`），是小数点后要输出的位数。如果未指定，默认精度为 6。
    *   对于 `g` 和 `G`，是最大有效数字位数。默认值同样为 6。
*   `<length_modifier>`：一个可选的修饰符，用于改变要传递的参数的类型。表 5-10 概述了所有支持的数值转换修饰符。对于字符和字符串（分别是 `c` 和 `s` 转换说明符），`l` 长度修饰符（注意：这是字母 `l`）会将预期的输入类型分别从 `int` 和 `char*` 更改为 `wint_t` 和 `wchar_t*`。^(¹⁵)
*   `<conversion>`：唯一必需的组件，指定要应用于参数的转换。（参见表 5-8。）

表 5-10 中的修饰符决定了必须按指示传递的输入类型。`std::intmax_t` 和 `uintmax_t` 定义在 `<cstdint>` 中（参见第 1 章），而 `size_t` 和 `ptrdiff_t` 定义在 `<cstddef>` 中。另请注意，`long` 和 `long long` 修饰符使用的是字母 `l`，而不是数字 `1`。

#### 示例

![../images/417649_2_En_5_Chapter/417649_2_En_5_Figr_HTML.png](img/417649_2_En_5_Figr_HTML.png)

### std::scanf() 系列函数

以下 `scanf()` 系列函数定义在 `<cstdio>` 中：

```cpp
std::scanf(const char* format, ...)
std::fscanf(FILE* file, const char* format, ...)
std::sscanf(const char* buffer, const char* format, ...)
```

它们分别从标准输入、文件或缓冲区读取数据。除了这些在 `format` 字符串后带有可变数量参数的函数外，还有名称以 `v` 为前缀的版本，它们接受一个 `va_list` 作为参数：例如 `vscanf(const char* format, va_list)`。此外还提供了宽字符版本：`(v)wscanf()`、`(v)fwscanf()` 和 `(v)swscanf()`。

所有这些函数都根据给定的 `format` 字符串读取格式化数据。所使用的 `scanf()` 格式化语法与之前看到的 `printf()` 类似。格式字符串中除 `%` 开头的序列外，所有字符都仅用于与输入进行比较。这些 `%` 指令会解析值，并按顺序将其存储到函数参数所指向的位置。基本语法是一个 `%` 符号后跟表 5-11 中的一个转换说明符。最后一列显示了未指定长度修饰符时的参数类型（参见表 5-12）。

表 5-11：`scanf()` 类函数的可用转换说明符

| 说明符 | 匹配内容… | 参数 |
| :--- | :--- | :--- |
| `d` | 可选带符号的十进制整数。 | `int*` |
| `i` | 可选带符号的整数，其进制由整数的前缀决定：默认为十进制，但如果以 `0` 开头则为八进制，以 `0x` 或 `0X` 开头则为十六进制。 | `int*` |
| `o` / `u` / `x`, `X` | 可选带符号的八进制/十进制/十六进制整数。十六进制数字可选地以 `0x` 或 `0X` 开头。 | `unsigned int*` |
| `a`, `A`, `e`, `E`,`f`, `F`, `g`, `G` | 可选带符号的浮点数、无穷大或 NaN。所有八个说明符完全等价：例如，它们都能解析科学计数法。 | `float*` |
| `c` | 一个字符序列，其长度由字段宽度指定，若未指定宽度则长度为 1。 | `char*` |
| `s` | 一个非空白字符序列。 | `char*` |
| `[`…`]` | 来自预期字符集的非空字符序列。该字符集在方括号内指定，例如 `[abc]`。要匹配除某个字符集之外的所有字符，请使用 `[^abc]`。 | `char*` |
| `p` | 由 `printf()` 的 `%p` 生成的、依赖于实现的字符序列。 | `void**` |
| `n` | 不提取/解析任何输入。该参数接收从输入流中已读取的字符数。 | `int*` |
| `%` | 一个 `%` 字符。 | / |

对于除转换说明符为 `c`、`s` 或 `[...]` 之外的所有指令，任何空白字符都会被跳过，直到遇到第一个非空白字符。当到达输入字符串末尾、发生流输入错误或发生解析错误时，解析停止。返回值等于已赋值的数量，如果在开始第一次转换之前发生输入失败，则返回 `EOF`。如果到达流末尾或发生解析错误，则已赋值的数量将少于指令的数量：例如，如果在第一次转换期间发生这种情况，则返回零。

`%` 指令的完整语法如下（所有 `<` 和 `>` 标签仅用于说明）：

```
%[*][width][length_modifier]conversion
```

其中

*   `<*>`：一个可选的 `*` 符号，它使 `scanf()` 解析输入中的数据，但不将其存储到任何参数中。
*   `<width>`：可选的最大字段宽度（以字符为单位）。
*   `<length_modifier>`：可选的长度修饰符；参见表 5-12。当应用于 `c`、`s` 或 `[…]` 说明符时，`l`（字母 `l`）将所需的输入类型从 `char*` 修改为 `wchar_t*`。
*   `<conversion>`：必需。指定要应用的转换；参见表 5-11。

表 5-12：`scanf()` 类函数数值转换说明符的可用长度修饰符

| 修饰符 | d, i | o, u, x, X | n | `a`, `A`, `e`, `E`, `f`, `F`, `g`, `G` |
| :--- | :--- | :--- | :--- | :--- |
| *(无)* | `int*` | `unsigned int*` | `int*` | `float*` |
| `hh` | `char*` | `unsigned char*` | `char*` |  |
| `h` | `short*` | `unsigned short*` | `short*` |  |
| `l` | `long*` | `unsigned long*` | `long*` | `double*` |
| `ll` | `long long*` | `unsigned long long*` | `long long*` |  |
| `j` | `intmax_t*` | `uintmax_t*` | `intmax_t*` |  |
| `z` | `size_t*` | `size_t*` | `size_t*` |  |
| `t` | `ptrdiff_t*` | `ptrdiff_t*` | `ptrdiff_t*` |  |
| `L` |  |  |  | `long double*` |

表 5-12（针对 `scanf()` 函数）与对应的表 5-10（针对 `printf()` 函数）之间唯一不明显的区别是，默认情况下，浮点参数必须指向 `float` 而非 `double`。

#### 示例

```cpp
std::string s = "i: +123; d: -2.34E-3; chars: abcdef";
int i = 0; double d = 0.0; char chars[4] = { 0 };
std::sscanf(s.c_str(), "i: %i; d: %lE; chars: %[abc]", &i, &d, chars);
std::printf("i: %+i; d: %.2lE; chars: %s", i, d, chars);
```

脚注 1   2   3   4