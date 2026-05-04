# 65. 枚举

摘要

C++ 中定义类型的最后一种机制是 `enum` 关键字，它是枚举（enumeration）的缩写。C++ 11 中的枚举有两种风格。一种风格源于 C 语言，有一些奇怪的特性。另一种风格解决了这些特性，对你来说可能更有意义。本节探索将从新的风格开始。

C++ 中定义类型的最后一种机制是 `enum` 关键字，它是枚举（enumeration）的缩写。C++ 11 中的枚举有两种风格。一种风格源于 C 语言，有一些奇怪的特性。另一种风格解决了这些特性，对你来说可能更有意义。本节探索将从新的风格开始。

## 限定作用域枚举

枚举类型是一种用户定义的类型，它定义了一组标识符作为该类型的值。使用 `enum class` 关键字定义枚举类型，后跟新类型的名称，再跟一个可选的冒号和整数类型，最后在花括号中列出枚举字面量。你也可以用 `struct` 代替 `class`；它们在枚举声明中可以互换。以下代码展示了一些枚举类型的示例：

`enum class color { black, red, green, yellow, blue, magenta, cyan, white };`

`enum class sign : char { negative, positive };`

`enum class flags : unsigned { boolalpha, showbase, showpoint, showpos, skipws };`

`enum class review : int { scathing = -2, negative, neutral, positive, rave };`

限定作用域枚举定义了一个全新的类型，该类型与所有其他类型不同。类型名称也是一个作用域名称，所有枚举项的名称都在该作用域内声明。由于枚举项是限定作用域的，你可以在多个限定作用域枚举中使用相同的枚举项名称。

冒号后的类型必须是整数类型。如果省略冒号和类型，编译器会隐式使用 `int`。这个类型被称为底层类型。枚举值存储时就好像它是底层类型的值一样。

每个枚举项都命名一个编译时常量。每个枚举项的类型都是枚举类型。你可以通过将枚举类型强制转换为其底层类型来获取整数值，也可以将整数类型强制转换为枚举类型。编译器不会自动执行这些转换。清单 65-1 展示了一种实现 `std::ios_base::openmode` 类型的方法（回顾探索 14 中的内容）。该类型必须支持按位运算符来组合 `out`、`trunc`、`app` 等，这可以通过将枚举值转换为 `unsigned`，执行操作，再强制转换回 `openmode` 来实现。

清单 65-1. 实现 `openmode` 类型的一种方法

`enum class openmode : unsigned { in, out, binary, trunc, app, ate };`

`openmode operator|(openmode lhs, openmode rhs)`

`{`

`return static_cast<openmode>(`

`static_cast<unsigned>(lhs) | static_cast<unsigned>(rhs) );`

`}`

`openmode operator&(openmode lhs, openmode rhs)`

`{`

`return static_cast<openmode>(`

`static_cast<unsigned>(lhs) & static_cast<unsigned>(rhs) );`

`}`

`openmode operator∼(openmode arg)`

`{`

`return static_cast<openmode>( ∼static_cast<unsigned>(arg) );`

`}`

当你声明一个枚举项时，可以通过在枚举项名称后跟一个等号和一个常量表达式来提供一个整数值。该表达式可以使用同一类型中先前声明的枚举项作为整数常量。如果省略值，编译器会将前一个值加一。如果省略第一个枚举项的值，编译器会使用零。例如：

`enum class color : unsigned { black, red=0xff0000, green=0x00ff00, blue=0x0000ff,`

`cyan = blue|green, yellow=red|green, magenta=red|blue, white=red|blue|green };`

你可以前向声明一个枚举类型，类似于前向声明类类型的方式。如果省略花括号中的枚举项列表，它会告诉编译器类型名称及其底层类型，这样你就可以使用该类型来声明函数参数、数据成员等。你可以在单独的声明中提供枚举项：

`enum class deferred : short;`

`enum class deferred : short { example, of, forward, declared, enumeration };`

前向声明的枚举也称为不透明声明。使用不透明声明的一种方式是在头文件中声明类型，但在单独的源文件中提供枚举项。如果不透明类型在类或命名空间中声明，请确保在提供完整类型定义时限定类型名称。例如，如果头文件包含：

`class demo {`

`enum hidden : unsigned;`

`...`

`};`

源文件可能会声明仅供实现使用、而非类用户使用的枚举项，如下所示：

`#include "demo.hpp"`

`enum demo::hidden : unsigned { a, b, c };`

编译器会隐式定义枚举的比较运算符。正如你所料，它们通过比较底层整数值来工作。编译器不提供其他运算符，例如 I/O、自增、自减等。

限定作用域枚举的工作方式基本符合人们对枚举类型的预期。既然名为“限定作用域”枚举，你肯定会问自己：“什么是非限定作用域枚举？”你将会大吃一惊。



## 无作用域枚举

无作用域枚举类型定义了一个新类型，该类型与其他类型不同。新类型是一种整数位掩码类型，带有一组预定义的掩码值。如果你没有指定底层类型，编译器会选择一种内置整数类型；具体类型由实现定义。定义无作用域枚举的方式与有作用域枚举相同，只是必须省略 `class`（或 `struct`）关键字。

编译器不会为枚举类型定义算术运算符，留给你自行定义这些运算符。编译器会隐式地将无作用域枚举值转换为其底层整数值，但若要转换回来，则必须使用显式类型转换。使用枚举类型名，就像使用带整数参数的构造函数一样，或者使用 `static_cast`。

`enum color { black, blue, green, cyan, red, magenta, yellow, white };`

`int c1{yellow};`

`color c2{ color(c1 + 1) };`

`color c3{ static_cast<color>(c2 + 1) };`

将枚举称为“位掩码”可能让你觉得奇怪，但这正是标准定义无作用域枚举实现的方式。假设你定义了以下枚举：

`enum sample { low=4, high=256 };`

`sample` 类型对象的允许值是区间 [sample(0), sample(511)] 内的所有值。允许值是所有能放入一个位域的位掩码值，该位域必须能容纳枚举项中最大和最小的位掩码值。因此，为了存储值 256，枚举类型必须能够存储多达 9 位。作为副作用，任何 9 位值（即最大为 511 的整数）对该枚举类型都是有效的。

你可以将枚举类型用于位域（探索 64）。你有责任确保位域足够大，能够存储所有可能的枚举值，如下所示：

`class demo {`

  `color okay  : 3; // 足够大`

  `color small : 2; // 哎呀，位数不够，但仍是有效的 C++`

`};`

编译器会允许你声明一个过小的位域；如果幸运的话，你的编译器会就此问题发出警告。

C++ 从 C 语言继承了这种 `enum` 定义。早期的实现缺乏正式模型，因此当标准委员会试图确定正式语义时，他们所能做的最好的事情就是捕捉当时现有编译器的行为。在 C++ 11 中，他们发明了有作用域枚举，试图提供一种合理的方式来定义枚举。

## 字符串与枚举

有作用域和无作用域枚举的一个缺陷是 I/O 支持。C++ 不会为枚举隐式创建任何 I/O 运算符。你需要自行处理。无作用域枚举项可以隐式提升为底层类型并作为整数打印，但仅此而已。如果你想使用枚举项的名称，则必须自己实现 I/O 运算符。一个难点是，C++ 没有提供任何通过反射或内省机制来发现字面量名称的方法。相反，你必须重复信息，并希望自己不会犯任何错误。

为了实现能够读写字符串的 I/O 运算符，你必须能够将字符串映射到枚举值，反之亦然。假设字符串与枚举值之间的转换会频繁发生。你应该使用什么数据结构来将字符串转换为枚举值？________________ 你应该使用什么数据结构来进行反向转换？________________ 如果你知道枚举项不是任意值，而是遵循编译器分配的隐式值，你可以使用 `std::array` 将值映射到字符串；否则，请使用 `std::unordered_map`。为了减少程序中冗余信息的数量，编写一个辅助函数来同时填充这两个数据结构。

假设你定义了一个语言类型，枚举了你最喜欢的计算机语言。实现 `to_string(language)` 函数，将语言作为字符串返回；以及 `from_string()` 函数，将字符串转换为语言。如果输入无效，则抛出 `std::out_of_range`。编写一个函数 `void initialize_languages()`，用于初始化内部数据结构。

有关 `language` 类的字符串转换代码，请参见清单 65-2。

**清单 65-2. 将 `language` 值与字符串相互映射**

`#include <array>`

`#include <istream>`

`#include <stdexcept>`

`#include <string>`

`#include <vector>`

`#include <unordered_map>`

`enum class language { apl, low=apl, c, cpp, forth, haskell, jovial, lisp, scala, high=scala };`

`std::unordered_map<std::string, language> from_string_map_;`

`std::array<std::string, 8> to_string_map_;`

`void store(std::string const& name, language lang)`

`{`

`from_string_map_.emplace(name, lang);`

`to_string_map_.at(static_cast<int>(lang)) = name;`

`}`

`void initialize_language()`

`{`

`store("apl", language::apl);`

`store("c", language::c);`

`store("cpp", language::cpp);`

`store("forth", language::forth);`

`store("haskell", language::haskell);`

`store("jovial", language::jovial);`

`store("lisp", language::lisp);`

`store("scala", language::scala);`

`}`

`std::string const& to_string(language lang)`

`{`

`return  to_string_map_.at(static_cast<int>(lang));`

`}`

`language from_string(std::string const& text)`

`{`

`return from_string_map_.at(text);`

`}`

`std::ostream& operator<<(std::ostream& stream, language lang)`

`{`

`stream << to_string(lang);`

`return stream;`

`}`

`std::istream& operator>>(std::istream& stream, language& lang)`

`{`

`std::string text;`

`if (stream >> text)`

`lang = from_string(text);`

`return stream;`

`}`

下一个任务是确保 `initialize_language()` 被调用。常见的惯用法是定义一个初始化类。将其命名为 `initializer`。它的构造函数调用 `initialize_language()`。因此，构造一个 `initializer` 的单个实例就能确保 `language` 类被初始化，如清单 65-3 所示。

**清单 65-3. 自动初始化语言数据结构**

`class initializer {`

`public:`

`initializer() { initialize_language(); }`

`};`

`initializer init;`

命名空间作用域或全局作用域的对象在 `main()` 开始之前，或在同一文件中任何函数或对象使用之前被构造。因此，`init` 对象被早期构造，它会调用 `initialize_language()`，进而确保语言数据结构被正确初始化。

一个难点是当另一个全局初始化器必须使用 `language` 时。C++ 没有提供便捷的方法来确保一个文件中的对象在另一个文件中的对象之前被初始化。在单个文件中，对象按照声明的顺序初始化，从文件顶部开始。处理这个问题超出了本书的范围。本书中的所有示例都不依赖于跨文件的初始化顺序。事实上，大多数程序不会遇到这个问题，因为它们不使用全局或命名空间作用域的对象。所以我们可以回到眼前的问题：读写 `language` 值。



## 回顾项目

现在你已经了解了枚举类型，可以思考如何改进之前的一些项目。例如，在探索 35 中，我们为 point 类编写了一个构造函数，它使用 bool 值来区分笛卡尔坐标系和极坐标系。由于无法明确 `true` 代表笛卡尔还是极坐标，更好的解决方案是使用枚举类型，例如：

`enum class coordinate_system : bool { cartesian, polar };`

另一个可以用枚举改进的例子是来自清单 53-5 的 card 类。不要使用 int 常量来表示花色，而是使用枚举。你也可以对点数使用枚举。该枚举必须指定枚举项：数字牌以及 A、J、Q、K。选择适当的值，以便你可以将范围 [2, 10] 内的整数转换为点数并得到所需的值。你需要为花色和点数实现 `operator++`。编写你改进后的新 card 类，并与清单 65-4 中我的解决方案进行比较。

**清单 65-4. 使用枚举改进 `card` 类**

`#ifndef CARD_HPP_`

`#define CARD_HPP_`

`#include <istream>`

`#include <ostream>`

`enum class suit { nosuit, diamonds, clubs, hearts, spades };`

`enum class rank { norank=0, r2=2, r3, r4, r5, r6, r7, r8, r9, r10, jack, queen, king, ace };`

`suit&` `operator++(suit&` `s)`

`{`

   `if (s == suit::spades)`

      `s = suit::diamonds;`

  `else`

     `s = static_cast<suit>(static_cast<int>(s) + 1);`

  `return s;`

`}`

`rank operator++(rank&` `r)`

`{`

   `if (r == rank::norank or r == rank::ace)`

      `r = rank::r2;`

   `else`

      `r = static_cast<rank>(static_cast<int>(r) + 1);`

   `return r;`

`}`

`/// 表示一张标准的西方扑克牌。`

`class card`

`{`

`public:`

  `card() : rank_(rank::norank), suit_(suit::nosuit) {}`

  `card(rank r, suit s) : rank_(r), suit_(s) {}`

  `void assign(rank r, suit s);`

  `suit get_suit() const { return suit_; }`

  `rank get_rank() const { return rank_; }`

`private:`

  `rank rank_;`

  `suit suit_;`

`};`

`bool operator==(card a, card b);`

`std::ostream& operator<<(std::ostream& out, card c);`

`std::istream& operator>>(std::istream& in, card& c);`

`/// 在某些游戏中，A 是最大的。在其他游戏中，A 是最小的。根据游戏使用不同的比较函数对象。`

`bool acehigh_compare(card a, card b);`

`bool acelow_compare(card a, card b);`

`/// 按明确定义的顺序生成连续的扑克牌，即 2-10、J、Q、K、A。先方块，然后是梅花、红心、黑桃。`

`/// 生成 52 张牌后，循环并从开头重新开始。`

`class card_generator`

`{`

`public:`

  `card_generator();`

  `card operator()();`

`private:`

  `card card_;`

`};`

`#endif`

你还能用枚举改进哪些其他项目？

