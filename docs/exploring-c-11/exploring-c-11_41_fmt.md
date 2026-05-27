# 41. 使用多个源文件

## 摘要
真正的程序很少能容纳在单个源文件中，我知道你已经迫不及待，渴望探索 C++ 如何处理构成单个程序的多个源文件。本次探索将向你展示基础知识。高级技术，例如共享库（DLL、共享对象等），超出了本书的范围，并且有时涉及特定于编译器的特性，这些特性将语言扩展到了标准之外。你必须查阅编译器文档以了解详细信息。

## 多源文件
基本原则是，你可以在任何源文件中定义任何函数或全局对象。编译器并不关心哪个文件包含什么内容。只要它拥有所需每个名称的声明，它就能将源文件编译成目标文件。（在这种术语不幸重合的情况下，目标文件与 C++ 程序中的对象无关。）要创建最终的程序，你必须将所有目标文件链接在一起。链接器不关心哪个文件包含哪个定义；它只需为编译器生成的每个名称引用找到一个定义即可。

之前的探索在清单 40-9 中展示了一个生成唯一 ID 的简单程序。现在让我们重写该程序，将 `generate_id` 类放在一个名为 `generate_id.cpp` 的文件中，并将 `main` 放在另一个名为 `main.cpp` 的文件中。清单 41-1 展示了 `generate_id.cpp` 文件。

### 清单 41-1：`generate_id` 成员在 `generate_id.cpp` 中的定义
```cpp
class generate_id
{
public:
  generate_id() : counter_{0} {}
  long next();
private:
  short counter_;
  static short prefix_;
  static short const max_counter_{32767};
};

// 生产代码中应将初始前缀切换为随机数。
// short generate_id::prefix_{static_cast<short>(std::rand())};
short generate_id::prefix_{1};
short const generate_id::max_counter_;

long generate_id::next()
{
  if (counter_ == max_counter_)
    counter_ = 0;
  else
    ++counter_;
  return static_cast<long>(prefix_) * (max_counter_ + 1) + counter_;
}
```

你可以编译 `generate_id.cpp` 文件，但不能链接它。要创建一个有效的 C++ 程序，你必须有一个 `main` 函数，如清单 41-2 所示。由于 `main` 使用了 `generate_id` 类，它需要该类的定义，但不需要该类成员的定义。

### 清单 41-2：`main.cpp` 文件中 ID 生成程序的 `main` 函数
```cpp
#include <iostream>

class generate_id
{
public:
  generate_id() : counter_{0} {}
  long next();
private:
  short counter_;
  static short prefix_;
  static short const max_counter_{32767};
};

int main()
{
  generate_id gen{};           // 创建一个 ID 生成器
  for (int i{0}; i != 10; ++i)
    std::cout << gen.next() << '\n';
}
```

现在编译这两个源文件并将它们链接在一起，以生成一个可工作的 C++ 程序。只要两个源文件属于同一个项目，集成开发环境（IDE）会为你处理这些细节。如果你使用命令行工具，你可以调用同一个编译器，但不要在命令行中列出源文件名，而只列出目标文件名。或者，你也可以通过在一次编译中列出所有源文件名，同时进行编译和链接。验证该程序的行为是否与清单 40-9 中的程序完全相同。

这就是基本思路，但细节当然要稍微复杂一些。在本探索的剩余部分，我们将更仔细地研究这些细节。

## 声明与定义
乍一看，你会注意到两个源文件都包含 `generate_id` 类的相同定义。这立即引发了一个问题：如果定义在一个文件中更改了，而另一个文件没有更改，会发生什么？让我们来找出答案。将 `next()` 函数重命名为 `next_id()`，如清单 41-3 所示。

### 清单 41-3：仅在 `main.cpp` 中重命名成员函数
```cpp
#include <iostream>

class generate_id
{
public:
  generate_id() : counter_{0} {}
  long next_id();
private:
  short counter_;
  static short prefix_;
  static short const max_counter_{32767};
};

int main()
{
  generate_id gen{};           // 创建一个 ID 生成器
  for (int i{0}; i != 10; ++i)
    std::cout << gen.next_id() << '\n';
}
```

保持另一个源文件不变。你预期会发生什么？

*   _____________________________________________________________

*   _____________________________________________________________

编译并链接该程序。实际发生了什么？

*   _____________________________________________________________

*   _____________________________________________________________

当编译 `main.cpp` 时，编译器看到了 `next_id` 的声明和对 `next_id` 的调用。就它而言，一切正常。然而，链接器在 `main` 目标文件中看到了对 `next_id` 的调用，但在 `generate_id` 目标文件中没有找到 `next_id` 的定义。因此，链接器发出错误消息并拒绝创建可执行程序文件：

```
list4103.o: In function 'main':
list4103.cpp:18: undefined reference to 'generate_id::next_id()'
collect2: error: ld returned 1 exit status
```

一个更微妙的更改是在 `counter` 之前添加一个新的数据成员，如清单 41-4 所示。

### 清单 41-4：仅在 `main.cpp` 中添加新的数据成员
```cpp
#include <iostream>
#include <ostream>

class generate_id
{
public:
  generate_id() : counter_{0} {}
  long next();
private:
  int unused_;
  short counter_;
  static short prefix_;
  static short const max_counter_{32767};
};

int main()
{
  generate_id gen{};           // 创建一个 ID 生成器
  for (int i{0}; i != 10; ++i)
    std::cout << gen.next() << '\n';
}
```

保持另一个源文件不变，你预期会发生什么？

*   _____________________________________________________________

*   _____________________________________________________________

编译、链接并运行该程序。实际发生了什么？

*   _____________________________________________________________

# C++ 头文件与未定义行为

请记住，该程序应该产生相同的结果。这个程序与早期版本之间的确切数字序列应该相同。问题在于你再次陷入了未定义行为。

尽管 `main` 函数认为 `unused_` 数据成员确实未被使用，但 `next()` 函数对 `counter_` 数据成员的认知恰好与 `unused_` 数据成员位于同一地址。这很糟糕——非常糟糕。但如果你没有仔细观察，可能会错过它。虽然一切皆有可能，但最可能的情况是，该程序生成了一串唯一的 ID，如果你没有查看实际值，而只是在程序中使用了 `generate_id` 类，你可能永远不会注意到。至少，在你将程序移植到不同环境之前不会。不同的编译器或链接器可能能够检测到此错误。不同的操作系统可能导致程序崩溃。一旦你进入未定义行为的领域，一切皆有可能。

类或函数定义在所有文件中必须完全相同，否则结果将是未定义的。编译器或链接器不需要检测此类错误。

你已经得到了警告。

为了避免这类问题，你必须将 `generate_id` 类的定义放在一个文件中，并以某种方式在每个使用该类的源文件中使用该文件。这样，你可以确保每个源文件都使用相同的 `generate_id` 定义。

你必须编写自己的 `#include` 文件。

## `#include` 文件

请记住，编译器在调用函数时只需要函数的声明，而不需要其定义。如果你将声明放在单独的文件中，然后在每个调用该函数的源文件中通过 `#include` 包含该文件，就能确保编译器每次看到相同的声明，从而生成正确的函数调用代码。对于类也是如此。将类定义单独放在一个文件中，然后在每个需要它的源文件中通过 `#include` 包含该文件。清单 41-5 展示了包含 `generate_id` 类的 `#include` 文件。`#include` 文件的常见命名约定是使用 `.h` 或 `.hpp` 扩展名（表示头文件或 C++ 头文件），有时也使用 `.hh` 或 `.hxx`。某些文件需要保持与 C 语言的兼容性，这些文件通常使用 `.h` 作为扩展名。对于所有其他文件，我更喜欢使用 `.hpp`，因为它与我用于 C++ 源文件的 `.cpp` 扩展名形成了很好的对应关系。因此，将此文件命名为 `generate_id.hpp`。如果你对源文件使用 `.cc` 扩展名，那么你可能喜欢对头文件使用 `.hh` 扩展名，`.cxx` 和 `.hxx` 同理。

**清单 41-5. `generate_id` 类的 `#include` 文件**

```cpp
/// 用于生成唯一 ID 号的类。
class generate_id
{
public:
  generate_id() : counter_{0} {}
  long next();
private:
  short counter_;
  static short prefix_;
  static short const max_counter_{32767};
};
```

要使用 `generate_id.hpp` 文件，你需要在源文件中通过 `#include` 包含它，但应使用双引号而不是尖括号。清单 41-6 展示了 `generate_id.cpp` 的新版本。

**清单 41-6. 重写 `generate_id.cpp` 以 `#include` `generate_id.hpp` 文件**

```cpp
#include "generate_id.hpp"

// 对于生产代码，切换到随机数作为初始前缀。
// short generate_id::prefix_{static_cast<short>(std::rand())};
short generate_id::prefix_{1};
short const generate_id::max_counter_;

long generate_id::next()
{
  if (counter_ == max_counter_)
    counter_ = 0;
  else
    ++counter_;
  return prefix_ * (max_counter_ + 1) + counter_;
}
```

类似地重写 `main.cpp`。编译这两个源文件并链接生成的目标文件以创建你的程序（或者让 IDE 为你完成）。确保程序的行为与之前相同。将你重写的 `main.cpp` 与我的进行比较，我的版本如清单 41-7 所示。

**清单 41-7. 重写 `main.cpp` 以 `#include` `generate_id.hpp` 文件**

```cpp
#include <iostream>
#include "generate_id.hpp"

int main()
{
  generate_id gen{};           // 创建一个 ID 生成器
  for (int i{0}; i != 10; ++i)
    std::cout << gen.next() << '\n';
}
```

### 引号与尖括号

现在你可能想知道为什么我告诉你在 `#include` 指令中使用引号而不是尖括号。区别在于，你应该只对标准库和系统头文件使用尖括号，尽管一些第三方库也推荐使用尖括号。对于其他所有情况，请使用双引号。C++ 标准故意对此规定得比较模糊，建议尖括号用于系统提供的头文件，而引号用于其他头文件。附加库的供应商在命名其库文件以及是否需要尖括号或双引号方面采取了不同的方法。

对于你自己的文件，重要的一点是编译器必须能够找到你所有的 `#include` 文件。最简单的方法是将它们与源文件放在同一个目录或文件夹中。随着项目变得越来越大、越来越复杂，你可能希望将所有 `#include` 文件移动到一个单独的区域。在这种情况下，你必须查阅编译器文档，了解如何告知编译器该单独区域的位置。`g++` 和其他 UNIX 及类 UNIX 命令行工具的用户通常使用 `-I` 选项（大写字母 I）。微软的命令行编译器使用 `/I`。IDE 有一个项目选项，你可以通过它向搜索 `#include` 文件的路径列表中添加一个目录或文件夹。

对于许多编译器来说，尖括号和引号之间的唯一区别在于查找文件的位置。少数编译器还有特定于该编译器的其他差异。

在源文件中，我喜欢将所有标准头文件按字母顺序列在一起，并首先列出它们，然后是特定于程序的 `#include` 文件（也按字母顺序排列）。这种组织方式让我很容易确定一个源文件是否 `#include` 了某个特定的头文件，并帮助我根据需要添加或删除 `#include` 指令。

### 嵌套的 `#include` 指令

一个 `#include` 文件可以 `#include` 另一个文件。例如，考虑清单 41-8 中的 `vital_stats` 类（类似于清单 34-1 中的 `record` 类，用于记录一个人的生命体征统计信息，包括身体质量指数）。

**清单 41-8. 用于记录个人生命体征统计信息的 `vital_stats` 类**

```cpp
#include <istream>
#include <ostream>
#include <string>

class vital_stats
{
public:
  vital_stats() : height_{0}, weight_{0}, bmi_{0}, sex_{'?'}, name_{}
  {}
  bool read(std::istream& in, int num);
  void print(std::ostream& out, int threshold) const;
private:
  int compute_bmi() const; ///< 根据 height_ 和 weight_ 返回 BMI
  int height_;             ///< 身高（厘米）
  int weight_;             ///< 体重（千克）
  int bmi_;                ///< 身体质量指数
  char sex_;               ///< 'M' 表示男性，'F' 表示女性
  std::string name_;       ///< 姓名
};
```

由于 `vital_stats` 类使用了 `std::string`，因此 `vital_stats.hpp` 文件应 `#include <string>`。类似地，`std::istream` 在 `<istream>` 中定义，`std::ostream` 在 `<ostream>` 中定义。通过将所有必要的 `#include` 指令添加到 `vital_stats.hpp` 文件中，你减轻了使用 `vital_stats.hpp` 的程序员的负担。

标准库头文件的工作方式相同。任何特定的头文件都可能`#include`其他头文件。标准库的实现可以自由地`#include`其他标准头文件中的任意、全部或零个。因此，假设你`#include <string>`但忘记了 I/O 流头文件。使用某个编译器和库，你的项目可能编译并运行成功，因为该特定实现的`<string>`恰好`#include`了`<istream>`和`<ostream>`。直到你将源代码迁移到不同平台时，你才会注意到这个错误。另一种实现可能工作方式不同。突然且意外地，你的编译器对在第一平台上完美运行的源代码发出一连串错误消息。这个错误很容易修复，也很容易避免，只需检查所有文件，确保每个文件`#include`了它所需的所有头文件。

头文件包含其他头文件的一个后果是，任何单个头文件可能在单个源文件中被多次包含。例如，假设你的源文件包含了`<string>`，但`generate_id.hpp`也包含了它。这意味着你的源文件多次包含了同一个头文件`<string>`。对于标准库头文件，多次包含同一个头文件是无害的。那么你的文件呢？如果`generate_id.cpp`多次`#include "generate_id.hpp"`会发生什么？试试看。会发生什么？C++ 不允许你在同一个源文件中多次定义一个类、函数或对象，而`generate_id.hpp`包含一个类定义。因此，如果你多次`#include`该文件，编译器会发出错误消息。下一节将解释如何防止此问题。

### 包含守卫

你不能在源文件中多次定义同一个类、函数或对象。另一方面，你无法阻止任何人多次包含你的头文件。你必须以某种方式确保编译器只看到一次定义，即使源文件多次包含你的头文件。幸运的是，C++ 提供了额外的`#`指令来帮助你。

最广泛使用的惯用法是选择一个名称来唯一标识你的头文件，例如`VITAL_STATS_HPP_`或`GENERATE_ID_HPP_`，然后使用该名称来控制头文件的编译。将以下两行作为头文件的前两行：

```
#ifndef GENERATE_ID_HPP_
#define GENERATE_ID_HPP_
```

接下来，将以下内容作为头文件的最后一行：

```
#endif
```

惯例是使用全大写字母，因为程序中不应有其他名称由全大写字母组成。我使用文件名，但将点号（`.`）和其他在 C++ 标识符中不允许的字符转换为下划线（`_`）。我使用尾随下划线来进一步确保避免与其他名称冲突。（请记住，不允许使用以下划线开头的名称，也不允许使用包含两个连续下划线的名称。）

`#ifndef`指令的意思是“如果未定义”。该指令控制编译器是正常编译源代码，还是跳过文件的整个部分。如果该名称未定义，则正常进行编译。如果已定义，编译器会快速跳过文件，直到找到`#endif`，从而忽略你想要保护的这些定义。

`#define`指令用于定义一个名称。因此，当编译器第一次处理此头文件时，该名称未定义，`#ifndef`条件为真，编译器正常处理这些定义。在它正常处理的代码中，就包括`#define`。如果该文件被多次包含，则第二次及以后该名称已定义，`#ifndef`指令为假，因此编译器会跳过文件的主体部分，不会尝试多次编译这些定义。

#### 错误建议

少数书籍和程序员建议将条件指令放在执行`#include`的文件中。例如，他们认为`main.cpp`应该这样开头：

```
#ifndef GENERATE_ID_HPP_
#include "generate_id.hpp"
#endif
```

他们是错误的。名称`GENERATE_ID_HPP_`是被包含文件内部私有的细节。你不应在该文件之外使用它，其他任何人也不应使用该名称。导出守卫名称并在文件外部使用它的所谓理由，是通过消除编译器打开和处理本会被包含的文件的需要，来提高编译速度。对于现代编译器，这种改进微乎其微。更好的解决方案是使用预编译头文件。

对于大型、复杂的程序，编译器的大部分时间和精力都花在编译包含文件上。换句话说，编译器花费大量时间一遍又一遍地重新编译相同的定义。使用预编译头文件的想法是，编译器保存一些关于它在包含文件中看到的定义的信息。当你在其他源文件中包含同一个文件时，编译器会获取其预编译数据，并通过避免重新编译相同的定义来节省时间。这种编译器技巧与 C++ 语言完全无关，纯粹是编译器程序的产物。请查阅你的编译器文档，了解如何设置和使用预编译头文件。

### 前向声明

`<istream>`头文件包含了`std::istream`的完整声明以及其他相关声明，而`<ostream>`则声明了`std::ostream`。这些类都是大型头文件中的大型类。有时，你并不需要完整的类声明。例如，在`vital_stats.hpp`中，`std::ostream`的唯一用途是声明`print()`成员函数的一个引用参数。编译器无需了解`std::ostream`的所有细节；它只需要知道`std::ostream`是一个类即可。

头文件`<iosfwd>`是一个小型头文件，它声明了`std::istream`、`std::ostream`等名称，但并未提供完整的类声明。因此，你可以通过将`<istream>`和`<ostream>`替换为`<iosfwd>`，来减少任何包含`vital_stats.hpp`的文件的编译时间。

你可以对自己的类采用相同的方法，只需在`class`关键字后声明类名，而不附带任何描述类的其他内容：

```
class ostream;
```

这被称为前向声明。当编译器只需要知道某个名称是一个类，而无需知道该类的大小或任何成员时，你可以使用前向声明。一个常见的情况是仅将某个类用作引用函数参数。

如果你的头文件使用了`<iosfwd>`或其他前向声明，请确保在`.cpp`源文件中包含完整的类声明（例如`<iostream>`）。

### 文档

回想一下探索 27 中的 Doxygen 工具。对于头文件，你现在面临一个问题：你需要在两个地方记录某些实体：头文件中的声明和源文件中的定义。一种选择是将文档放在头文件中。文档通常面向实体的使用者，而头文件是记录接口的合适位置。

另一种选择是在头文件中记录公共接口，在源文件中记录私有实现细节。Doxygen 工具无法将单个实体的两份文档合并。相反，你应该利用其条件处理功能，来编译一套接口文档和一套独立的实现文档。清单 41-9 展示了`vital_stats.hpp`头文件的最终版本。

**清单 41-9. `vital_stats.hpp`头文件**

```
#ifndef VITAL_STATS_HPP_
#define VITAL_STATS_HPP_

#include <iosfwd>
#include <string>

class vital_stats
{
public:
    /// 构造函数。将所有内容初始化为零或其他“空”值。
    vital_stats() : height_{0}, weight_{0}, bmi_{0}, sex_{'?'}, name_{}
    {}

    /// 获取此记录，覆盖数据成员。
    /// 为简洁起见，省略了错误检查。
    /// @param in 输入流
    /// @param num 序列号，用于提示用户时使用
    /// @return 成功返回 true，遇到 eof 或输入失败返回 false
    bool read(std::istream& in, int num);

    /// 将此记录打印到 @p out。
    /// @param out 输出流
    /// @param threshold 标记 BMI 大于等于此阈值的记录
    void print(std::ostream& out, int threshold) const;

    /// 返回 BMI。
    int bmi() const { return bmi_; }

    /// 返回身高（厘米）。
    int height() const { return height_; }

    /// 返回体重（千克）。
    int weight() const { return weight_; }

    /// 返回性别：'M' 表示男性，'F' 表示女性
    char sex() const { return sex_; }

    /// 返回人员姓名。
    const std::string& name() const { return name_; }

private:
    int height_;
    int weight_;
    int bmi_;
    char sex_;
    std::string name_;
};

#endif
```

`std::string const& name() const { return name_; }`

`private:`

/// 根据 `height_` 和 `weight_` 计算 BMI
/// 仅在 `read()` 中调用。
`int compute_bmi() const;`

`int height_;`              ///< 身高（厘米）
`int weight_;`              ///< 体重（千克）
`int bmi_;`                 ///< 身体质量指数
`char sex_;`                ///< 'M' 表示男性，'F' 表示女性
`std::string name_;`        ///< 人员姓名
`};`

`#endif`

清单 41-10 展示了 `vital_stats.cpp` 中的实现。

### 清单 41-10. `vital_stats.cpp` 源文件

```cpp
#include <iomanip>
#include <iostream>
#include <limits>
#include <locale>
#include <string>
#include "vital_stats.hpp"

/// 跳过输入行的其余部分。
/// @param in 输入流
void skip_line(std::istream& in)
{
    in.ignore(std::numeric_limits<int>::max(), '\n');
}

int vital_stats::compute_bmi() const
{
    return static_cast<int>(weight_ * 10000 / (height_ * height_) + 0.5);
}

bool vital_stats::read(std::istream& in, int num)
{
    std::cout << "姓名 " << num << ": ";
    if (not std::getline(in, name_))
        return false;
    std::cout << "身高（厘米）: ";
    if (not (in >> height_))
        return false;
    skip_line(in);
    std::cout << "体重（千克）: ";
    if (not (in >> weight_))
        return false;
    skip_line(in);
    std::cout << "性别（M 或 F）: ";
    if (not (in >> sex_))
        return false;
    skip_line(in);
    sex_ = std::toupper(sex_, std::locale{});
    bmi_ = compute_bmi();
    return true;
}

void vital_stats::print(std::ostream& out, int threshold) const
{
    out << std::setw(6) << height_
        << std::setw(7) << weight_
        << std::setw(3) << sex_
        << std::setw(6) << bmi_;
    if (bmi_ >= threshold)
        out << '*';
    else
        out << ' ';
    out << ' ' << name_ << '\n';
}
```

## `extern` 变量

如果你定义了一个全局变量，并且希望在多个文件中使用它，那么每个使用该变量的文件中都需要一个声明。全局对象最常见的用途是定义有用的常量。例如，许多科学程序员在初次使用 C++ 时注意到的遗漏之一是标准数学头文件 `<cmath>` 缺少 π 的定义。假设你决定通过创建自己的头文件 `math.hpp` 来弥补这个疏忽。这个头文件包含 `pi` 和其他有用常量的声明。使用 `extern` 关键字声明一个全局变量，后跟变量的类型和名称。

编写 `math.hpp`，包含正确的 `#include` 保护，并声明一个名为 `pi` 的 `double` 常量。将你的文件与清单 41-11 进行比较。

### 清单 41-11. 数学常量的简单头文件

```cpp
#ifndef MATH_HPP_
#define MATH_HPP_
extern double pi;
#endif
```

项目中的一个源文件必须定义 `pi`。将该文件命名为 `math.cpp`。编写 `math.cpp`。将你的文件与清单 41-12 进行比较。

### 清单 41-12. 数学常量的定义

```cpp
#include "math.hpp"
// 比典型 double 实现支持的位数更多。
double pi{3.14159265358979323846264338327};
```

## `inline` 内联函数

通常，你会在头文件中声明函数，并在单独的源文件中定义它们，然后将源文件与程序链接。这对于自由函数和成员函数都适用。因此，大多数成员函数是与类分开定义的。

内联函数遵循与普通函数不同的规则。任何调用内联函数的源文件都需要该函数的定义。每个使用内联函数的源文件对该内联函数的定义不能超过一个，并且程序中所有定义必须相同。因此，头文件中函数的规则稍微复杂一些：头文件包含非内联函数的声明和内联函数的定义。单独的源文件只定义非内联函数。

内联函数有其用途，但也存在一些显著的缺点。

*   **编译时间增加**。使用内联函数时，头文件会变大，编译器在项目中的每次编译中都要做更多工作。随着源文件数量的增加，这个问题会愈发严重。
*   **更频繁的重新编译**。如果你修改了一个函数体，实际上只需要重新编译该函数体。但如果函数体位于头文件中，你最终会重新编译所有包含该头文件的源文件。通过将函数体放在单独的源文件中，只需重新编译该文件，从而节省时间。在大型项目中，节省的时间可能非常可观。

在实际程序中，分离函数声明和定义是有意义的，但这使本书变得复杂。有时我需要多个代码清单，而不是一个单一的代码清单。尽管如此，我会尽力在明智地使用内联函数以及分离声明和定义方面，展示良好的编程实践。

## 单一定义规则

编译器强制执行一条规则：每个源文件只允许有一个类、函数或对象的定义。另一条规则是：在整个程序中，一个函数或全局对象只能有一个定义。你可以在多个源文件中定义一个类，前提是所有源文件中的定义相同。

如前所述，内联函数遵循与普通函数不同的规则。你可以在多个源文件中定义一个内联函数。每个源文件对该内联函数的定义不能超过一个，并且程序中所有定义必须相同。

这些规则统称为单一定义规则（ODR）。

编译器在单个源文件内强制执行 ODR。然而，标准并不要求编译器或链接器检测任何跨多个源文件的 ODR 违规行为。如果你犯了这样的错误，就需要自己查找并修复问题。

假设你正在维护一个程序，程序的一部分是清单 41-13 中所示的头文件。

### 清单 41-13. 原始的 `point.hpp` 文件

```cpp
#ifndef POINT_HPP_
#define POINT_HPP_

class point
{
public:
  point() : point{0, 0} {}
  point(int x, int y) : x_{x}, y_{y} {}
  int x() const { return x_; }
  int y() const { return y_; }
private:
  int y_, x_;
};

#endif // POINT_HPP_
```

程序运行得很好。然而有一天，你升级了编译器版本，在重新编译程序时，新编译器发出了一条你从未见过的警告，如下所示：

> point.hpp: 在构造函数 'point::point()' 中：
> point.hpp:13: 警告：'point::x_' 将在以下之后初始化
> point.hpp:13: 警告：   'int point::y_'
> point.hpp:8: 警告：   在此处初始化时

问题在于数据成员的声明顺序与构造函数初始化列表中的数据成员顺序不同。这是一个小错误，但在更复杂的类中可能导致混淆，甚至更严重的问题。确保顺序一致是个好主意。假设你决定通过重新排列数据成员来修复这个问题。

然后你重新编译程序，但程序以神秘的方式失败了。一些回归测试通过了，一些失败了，包括过去从未失败过的简单测试。

哪里出了问题？

*  _____________________________________________________________

*  _____________________________________________________________

## 问题分析
由于信息有限，你无法确定问题所在，但最可能的情况是重新编译未能捕获所有源文件。程序的某些部分（不一定是出问题的部分）仍在使用的旧定义，而其他部分则使用新定义。程序未能遵守 ODR，导致未定义行为。具体来说，当程序将一个对象从程序的一部分传递到另一部分时，一部分程序在 `x_` 中存储了一个值，而另一部分程序则将同一数据成员读取为 `y_`。

## 解决方案
这只是 ODR 违规可能既隐蔽又严重的一个小例子。通过确保所有类定义都在各自的头文件中，并且每次修改头文件时都重新编译所有依赖的源文件，你可以避免大多数意外的 ODR 违规。

## 下一步：函数对象
现在你已经掌握了编写一些严肃程序所需的工具，是时候开始学习一些更高级的技术了。下一个探索将介绍函数对象——一种使用标准算法的强大技术。