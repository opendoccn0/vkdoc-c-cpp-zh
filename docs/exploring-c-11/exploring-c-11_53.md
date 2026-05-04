# 53. 容器

**摘要**

到目前为止，你使用过的标准容器只有 `vector` 和 `map`。我在探索 9 中提到了 `array`，在探索 44 中提到了 `list`，但从未深入探讨过。本探索将介绍其余容器，并讨论容器的一般性质。当第三方库实现额外的容器时，它们通常会遵循标准库设定的模式，并使其容器满足相同的要求。

到目前为止，你使用过的标准容器只有 `vector` 和 `map`。我在探索 9 中提到了 `array`，在探索 44 中提到了 `list`，但从未深入探讨过。本探索将介绍其余容器，并讨论容器的一般性质。当第三方库实现额外的容器时，它们通常会遵循标准库设定的模式，并使其容器满足相同的要求。



## 容器的属性

容器类型实现了常见的数据结构，例如树、列表、数组等。它们都有一个共同目的：将一组相似的对象存储在一个容器对象中。你可以将容器视为一个单一实体：进行比较、复制、赋值等操作。你也可以访问容器中的各个元素。区分不同容器类型的关键在于容器内部如何存储元素，这进而影响了访问和修改容器中元素的速度。

标准容器主要分为两大类：序列容器和关联容器。区别在于，你可以控制序列容器中元素的顺序，但不能控制关联容器中的顺序。因此，关联容器在访问和修改其内容方面提供了更好的性能。标准序列容器包括 `array`（固定大小）、`deque`（双端队列）、`forward_list`（单向链表）、`list`（双向链表）和 `vector`（可变长数组）。`forward_list` 类型的工作方式与其他容器不同（由于单向链表的特性），用于特定用途。本书不涉及 `forward_list`，但你可以在任何 C++ 11 参考手册中找到它。

关联容器又分为两个子类别：有序容器和无序容器。有序容器以数据相关的顺序存储键，该顺序由 `<` 运算符或调用者提供的仿函数决定。虽然标准没有指定任何特定的实现，但复杂度要求基本上决定了有序关联容器是作为平衡二叉树实现的。无序容器在哈希表中存储键，因此顺序对你的代码来说并不重要，并且会随着你向容器添加元素而改变。

另一种划分关联容器的方式是将其分为集合和映射。集合类似于数学中的集合：它们有成员，并且可以测试成员资格。映射类似于存储键/值对的集合。集合和映射可以要求唯一键，也可以允许重复键。集合类型包括 `set`（唯一键，有序）、`multiset`（允许重复键，有序）、`unordered_set` 和 `unordered_multiset`。映射类型包括 `map`、`multimap`、`unordered_map` 和 `unordered_multimap`。

不同的容器具有不同的特性。例如，`vector` 允许快速访问任何元素，但在中间插入元素很慢。另一方面，`list` 提供对任何元素的快速插入和删除，但仅提供双向迭代器，不支持随机访问。无序容器不允许比较整个容器。

C++ 标准以复杂度的形式定义了容器特性，复杂度用大 O 表示法表示。回想一下你在算法入门课程中学到的知识：O(1) 是常数复杂度，但并未说明常数具体是多少。O(n) 是线性复杂度：如果容器有 n 个元素，执行 O(n) 操作所需的时间与 n 成正比。对已排序数据的操作通常是对数级的：O(log n)。

表 53-1 总结了所有容器及其特性。插入、删除和查找列显示了这些操作的平均情况复杂度，其中 N 是容器中的元素数量。对于序列容器，查找意味着查找特定索引处的元素。对于关联容器，它意味着按值查找特定元素。“No”表示该容器根本不支持该操作。

表 53-1.

容器及其特性总结

| 类型 | 头文件 | 插入 | 删除 | 查找 | 迭代器 |
| --- | --- | --- | --- | --- | --- |
| array | <array> | No | No | O(1) | 随机访问 |
| deque | <deque> | O(N)* | O(N)* | O(1) | 随机访问 |
| forward_list | <forward_list> | O(1) | O(1) | O(N) | 前向 |
| list | <list> | O(1) | O(1) | O(N) | 双向 |
| map | <map> | O(log N) | O(log N) | O(log N) | 双向 |
| multimap | <map> | O(log N) | O(log N) | O(log N) | 双向 |
| multiset | <set> | O(log N) | O(log N) | O(log N) | 双向 |
| set | <set> | O(log N) | O(log N) | O(log N) | 双向 |
| unordered_map | <unordered_map> | O(1) | O(1) | O(1) | 前向 |
| unordered_multimap | <unordered_map> | O(1) | O(1) | O(1) | 前向 |
| unordered_multiset | <unordered_set> | O(1) | O(1) | O(1) | 前向 |
| unordered_set | <unordered_set> | O(1) | O(1) | O(1) | 前向 |
| vector | <vector> | O(N)* | O(N)* | O(1) | 随机访问 |

^*在容器中间进行插入和删除操作的复杂度为 O(N)，但在容器末尾进行这些操作时，若分摊到多次操作上，则为 O(1)。`deque` 还允许在容器开头进行分摊后的 O(1) 插入和删除操作。

## 成员类型

每个容器都提供了一些有用的类型和类型别名作为其成员。本节将频繁使用其中几个：

### value_type

这是容器存储的类型的同义词。例如，`vector<double>` 的 `value_type` 是 `double`，`std::list<char>::value_type` 是 `char`。使用标准的类型别名可以使容器代码的编写和阅读更加容易。本探索的其余部分将广泛使用 `value_type`。

映射容器存储键/值对，因此 `map<Key, T>`（以及 `multimap`、`unordered_map` 和 `unordered_multimap`）的 `value_type` 是 `std::pair<const Key, T>`。键类型是 `const`，因为将元素添加到关联容器后，你不能更改键。容器的内部结构依赖于键，因此更改键会违反排序约束。

#### key_type

关联容器将 `key_type` 声明为第一个模板参数的类型别名——例如，`map<int, double>::key_type` 是 `int`。对于集合类型，`key_type` 和 `value_type` 是相同的。

#### reference

这是对 `value_type` 的引用的同义词。除了极少数情况外，`reference` 等同于 `value_type&`。

#### const_reference

`const_reference` 是对 const `value_type` 的引用的同义词。除了极少数情况外，`const_reference` 等同于 `value_type const&`。

#### iterator

这是迭代器类型。它可能是一个类型别名，但更可能是一个类，其定义依赖于实现。重要的是，此类型满足迭代器的要求。每个容器类型都实现特定类别的迭代器，如表 53-1 所述。

#### const_iterator

`const_iterator` 是用于 const 元素的迭代器类型。它可能是一个类型别名，但更可能是一个类，其定义依赖于实现。重要的是，此类型满足 const 元素迭代器的要求。每个容器类型都实现特定类别的迭代器，如表 53-1 所述。

#### size_type

`size_type` 是内置整数类型之一的类型别名（具体是哪种取决于实现）。它表示序列容器的索引或容器的大小。



## 容器中可以存放什么

为了将某个条目存入容器，该条目的类型必须满足一些基本要求。你必须能够复制或移动该条目，并使用复制或移动操作对其进行赋值。对于内置类型，这是自动完成的。对于类类型，你通常也具备这种能力。编译器甚至会为你编写构造函数和赋值运算符。到目前为止，本书中的所有类都满足这些基本要求；在探索 59 之前，你无需担心不符合要求的类。

序列容器本身不需要比较条目是否相等；它们只需根据需要复制或移动元素。当它们需要复制时，会假定副本与原对象完全相同。

有序关联容器需要一个排序函数对象。默认情况下，它们使用名为 `std::less<key_type>` 的标准函数对象，而该对象又使用 `<` 运算符。你可以提供一个自定义的函数对象，前提是它实现了严格弱排序，该排序由以下要求定义：

*   如果 a < b 且 b < c，那么 a < c。
*   a < a 始终为假。
*   条目存入容器后，顺序不会改变。

C++ 新手程序员常犯的一个错误是违反规则 2，典型表现是使用 `<=` 而不是 `<`。违反严格弱排序规则会导致未定义行为。有些库提供调试模式，可以检查你的函数对象以确保其有效。如果你的库有这种模式，请使用它。

无序关联容器需要一个哈希函数对象和一个相等性函数对象。默认的哈希函数对象是 `std::hash<key_type>`（在 `<functional>` 中声明）。标准库为内置类型和 `string` 提供了特化版本。如果你将自定义类存入无序容器，则必须提供自己的哈希函数对象。最简单的方法是特化 `hash`。清单 53-1 展示了如何为 `rational` 类型特化 `hash`。你只需提供函数调用运算符，其返回类型必须是 `std::size_t`（一种由实现定义的整数类型）。

**清单 53-1. 为 `rational` 类型特化 `hash` 模板**

`#include <array>`

`#include "rational.hpp"`

`namespace std {`

`template<class T>`

`class hash<rational<T>>`

`{`

`public:`

  `std::size_t operator()(rational<T> const& r)`

  `const`

  `{`

    `return hasher_(r.numerator()) + hasher_(r.denominator());`

  `}`

`private:`

  `std::hash<T> hasher_;`

`};`

`} // 命名空间 std 结束`

默认的相等性函数对象是 `std::equal_to<T>`（在 `<functional>` 中声明），它使用 `==` 运算符。如果两个条目相等，它们的哈希值也必须相等（但反之则不一定成立）。

当你向容器中插入一个条目时，容器会保留该条目的一个副本，或者你可以将一个对象移入容器。当你删除一个条目时，容器会销毁该条目。当你销毁一个容器时，它会销毁其所有元素。下一节将更详细地讨论插入和删除操作。

## 插入与删除

我已经展示了许多在 `vector` 和 `map` 中插入和删除元素的示例。本节将更深入地探讨这个主题。除了 `array` 和 `forward_list`，其他容器类型都遵循一些基本模式。`array` 类型具有固定大小，因此它不提供任何插入或删除函数。而 `forward_list` 有自己的处理方式，因为单向链表无法直接插入或删除元素。所有其他容器都遵循本节描述的规范。

### 在序列容器中插入

你可以选择多个成员函数来向序列容器中插入条目。最基本的函数是 `emplace`，它会在容器中就地构造一个条目。其形式如下：

`iterator emplace(iterator here, args…)`

*   在位置 `here` 之前立即构造一个新条目并将其插入集合中，返回一个指向新添加条目的迭代器。`args` 可以是零个或多个传递给 `value_type` 构造函数的参数。如果 `here` 是 `end()`，则该条目会在容器末尾构造。

如果你有已经构造好的对象，可以调用 `insert`，它有三种重载形式：

`iterator insert(iterator here, value_type item)`

*   通过复制或移动将 `item` 插入到位置 `here` 之前，并返回一个指向新添加条目的迭代器。如果 `here` 是 `end()`，则 `item` 会被追加到容器末尾。

`void insert(iterator here, size_type n, value_type const & item)`

*   在 `here` 所指位置之前插入 `n` 个 `item` 的副本。如果 `here` 是 `end()`，则这些条目会被追加到容器末尾。

`template<class InputIterator> void insert(iterator here, InputIterator first, InputIterator last)`

*   将范围 `[first, last)` 中的值复制到容器中，从 `here` 之前的位置开始。

另外还有两个函数用于在容器开头添加条目（`emplace_front` 和 `push_front`），以及两个函数用于在容器末尾添加条目（`emplace_back` 和 `push_back`）。`emplace` 函数将其所有参数传递给新元素的构造函数；`push` 函数则将其唯一参数复制或移入容器。容器类型只提供那些能以常数复杂度实现的函数。因此，`vector` 提供 `emplace_back` 和 `push_back`，但不提供 `emplace_front` 或 `push_front`。`list` 和 `deque` 都提供全部四个函数。

### 从序列容器中删除

`erase` 函数用于从容器中擦除或删除条目。序列容器实现了两种形式的 `erase`：

`iterator erase(iterator pos)`

*   删除 `pos` 所指的条目，并返回一个指向后续条目的迭代器。如果删除的是最后一个条目，则返回 `end()`。如果尝试删除 `end()`，或者 `pos` 是另一个容器对象的迭代器，则行为未定义。

`iterator erase(iterator first, iterator last)`

*   删除范围 `[first, last)` 中的所有条目，并返回一个指向紧接在最后一个被删除条目之后的条目的迭代器。如果删除的是容器中的最后一个条目，则返回 `end()`。如果迭代器顺序错误或指向不同的容器对象，则行为未定义。

`clear()` 函数用于删除容器中的所有元素。除了基本的删除函数外，序列容器还提供 `pop_front` 来删除集合的第一个元素，以及 `pop_back` 来删除最后一个元素。容器只有在能以常数复杂度实现这些函数时，才会提供它们。哪些序列容器实现了 `pop_back`？

*   _____________________________________________________________

哪些序列容器实现了 `pop_front`？

*   _____________________________________________________________

与 `push` 函数类似，`vector` 提供 `pop_back`，而 `list` 和 `deque` 同时提供 `pop_back` 和 `pop_front`。



### 在关联容器中插入

关联容器的所有插入函数都遵循一种通用的返回类型模式。允许重复键的容器（`multimap`、`multiset`、`unordered_multimap`、`unordered_multiset`）会返回一个指向新添加元素的迭代器。唯一键容器（`map`、`set`、`unordered_map`、`unordered_set`）则返回一个 `pair<iterator, bool>`：迭代器指向容器中的元素，布尔值在元素被添加时为 `true`，若元素已存在则为 `false`。在本节中，返回类型统一表示为 `return`。如果元素已存在，则现有元素保持不变，新元素被忽略。

通过调用以下两个 `emplace` 函数之一，可以在关联容器中构造一个新元素：

*   `return emplace(args…)`
    *   在容器中的正确位置构造一个新元素，并将 `args` 传递给 `value_type` 的构造函数。

`iterator emplace_hint(iterator hint, args…)`

*   在尽可能靠近 `hint` 的位置构造一个新元素，并将 `args` 传递给 `value_type` 的构造函数。
*   对于有序容器，如果元素的位置紧跟在 `hint` 之后，则插入操作具有常数复杂度。否则，复杂度为对数级别。如果你需要向有序容器中存储大量元素，并且这些元素已经有序，那么将最近插入元素的位置作为提示（hint）可以节省一些时间。

与序列容器一样，你也可以调用 `insert` 函数向关联容器中插入元素。与序列容器的一个关键区别是，你无需提供插入位置（不过有一种形式允许你提供一个位置作为提示）。

*   `return` `insert(value_type item)`
    *   将 `item` 移动或复制到容器中。

`iterator insert(iterator hint, value_type item)`

*   将 `item` 移动或复制到容器中尽可能靠近 `hint` 的位置，其行为与之前描述的 `emplace_hint` 相同。

`template<class InputIterator>void insert(InputIterator first, InputIterator last)`

*   将范围 `[first, last)` 内的值复制到容器中。对于有序容器，如果范围 `[first, last)` 内的元素已经排序，则能获得最佳性能。

编写一个程序，从标准输入读取一个字符串列表，并将其存入一个 `set` 字符串集合中。使用 `emplace_hint` 函数。保存返回值，作为插入下一个元素时的提示。找一个大字符串列表作为输入。制作该列表的两个副本，一个按排序顺序，另一个按随机顺序。（如果你在定位或准备输入文件时需要帮助，请参阅本书的网站。）比较你的程序读取这两个输入文件时的性能。

编写同一程序的另一个版本，这次使用简单的单参数 `emplace` 函数。再次使用两个输入文件运行该程序。比较所有四种变体的性能：带提示与不带提示的插入，以及排序与未排序的输入。

清单 53-2 展示了一个使用 `emplace_hint` 的简单程序形式。

**清单 53-2. 向集合中插入时使用提示位置**

`#include <iostream>`

`#include <set>`

`#include <string>`

`int main()`

`{`

  `std::set<std::string> words{};`

  `std::set<std::string>::iterator hint{words.begin()};`

  `std::string word{};`

  `while(std::cin >> word)`

    `hint = words.emplace_hint(hint, std::move(word));`

`}`

当我用一个包含超过 20 万个单词的文件运行该程序时，使用提示且输入已排序的程序执行时间约为 1.6 秒。不带提示的形式则需要 2.2 秒。对于随机顺序的输入，两个程序运行时间都在 2.3 秒左右。如你所见，当输入已经排序时，提示可以带来性能差异。具体细节取决于库的实现；你的实际结果可能会有所不同。

### 从关联容器中删除

`erase` 函数用于从容器中擦除或删除元素。关联容器实现了两种形式的 `erase`：

`void erase(iterator pos)iterator erase(iterator pos)`

*   删除 `pos` 所指向的元素；复杂度为常数，可能在多次调用中均摊。有序容器不返回值；无序容器返回一个指向后继元素（或 `end()`）的迭代器。如果尝试删除 `end()`，或者 `pos` 是另一个容器对象的迭代器，则行为未定义。

`void erase(iterator first, iterator last)iterator erase(iterator first, iterator last)`

*   删除范围 `[first, last)` 内的所有元素。有序容器不返回值；无序容器返回一个指向最后一个被删除元素之后元素的迭代器。如果删除了容器中的最后一个元素，则返回 `end()`。如果迭代器顺序错误或指向不同的容器对象，则行为未定义。

与序列容器一样，`clear()` 会删除容器中的所有元素。

### 异常

如果抛出异常，容器会尽力保持有序状态。异常有两个潜在来源：容器本身和容器中的元素。大多数成员函数不会因无效参数而抛出异常，因此容器自身最常见的异常来源是 `std::bad_alloc`，即当容器内存耗尽且无法插入新元素时。

如果你尝试向容器中插入单个元素，并且操作失败（可能是因为元素的拷贝构造函数抛出了异常，或者容器内存耗尽），容器将保持不变。

如果你尝试插入多个元素，并且其中一个元素在插入过程中抛出异常（例如，元素的拷贝构造函数抛出了异常），大多数容器不会回滚更改。只有 `list` 和 `forward_list` 类型会回滚到其原始状态。其他容器会保持容器处于有效状态，并且已成功插入的元素会保留在容器中。

当删除一个或多个元素时，容器本身不会抛出异常，但它们可能需要移动（或者对于有序容器，需要比较）元素；如果元素的移动构造函数抛出了异常（这种情况极不可能发生），则删除操作可能不完整。但无论如何，容器都会保持有效状态。

为了使这些保证仍然有效，析构函数不得抛出异常。

**提示**

永远不要在析构函数中抛出异常。



## 序列容器

在本书中，容器最常见的用途是将元素添加到 `vector` 的末尾。程序随后可能会使用标准算法来改变顺序，例如按升序排序、随机打乱顺序等。除了 `vector` 之外，其他序列容器还包括 `array`、`deque` 和 `list`。

序列容器的主要区别特征在于其复杂度特性。如果你经常需要在序列中间进行插入和删除操作，那么 `list` 可能是更好的选择。如果你只需要在序列的一端进行插入和删除操作，请使用 `vector`。如果容器的大小是编译时确定的固定常量，请使用 `array`。如果序列中的元素必须连续存储（在单个内存块中），请使用 `array` 或 `vector`。

以下各节将更详细地介绍每种容器类型。每节都使用相同的程序进行比较。该程序构建一副扑克牌，然后为自己和用户各随机选择一张牌。点数高的牌获胜。程序运行十次后退出。程序采用不放回的方式——也就是说，每局游戏结束后，不会将用过的牌放回牌堆。为了随机选牌，程序使用了清单 43-5 中的 `randomint` 类。请将类定义保存在名为 `randomint.hpp` 的文件中，或从本书网站下载该文件。清单 53-5 展示了示例程序使用的 `card` 类。如需完整的类定义，请从本书网站下载 `card.cpp`。

**清单 53-5. `card` 类，用于表示一张扑克牌**

`#ifndef CARD_HPP_`

`#define CARD_HPP_`

`#include <iosfwd>`

`/// 表示一张标准西方扑克牌。`

`class card`

`{`

`public:`

  `typedef char suit;`

  `static suit const spades   {4};`

  `static suit const hearts   {3};`

  `static suit const clubs    {2};`

  `static suit const diamonds {1};`

  `typedef char rank;`

  `static rank const ace   {14};`

  `static rank const king  {13};`

  `static rank const queen {12};`

  `static rank const jack  {11};`

  `card() : rank_{0}, suit_{0} {}`

  `card(rank r, suit s) : rank_{r}, suit_{s} {}`

  `void assign(rank r, suit s);`

  `suit get_suit() const { return suit_; }`

  `rank get_rank() const { return rank_; }`

`private:`

  `rank rank_;`

  `suit suit_;`

`};`

`bool operator==(card a, card b);`

`bool operator!=(card a, card b);`

`std::ostream& operator<<(std::ostream& out, card c);`

`std::istream& operator>>(std::istream& in, card& c);`

`/// 在某些游戏中，A 是最大的。在另一些游戏中，A 是最小的。根据游戏规则使用不同的比较函数对象。`

`bool acehigh_compare(card a, card b);`

`bool acelow_compare(card a, card b);`

`/// 按明确定义的顺序生成连续的扑克牌，即 2-10、J、Q、K、A。先出方块，然后是梅花、红桃、黑桃。`

`/// 生成 52 张牌后，从头开始循环。`

`class card_generator`

`{`

`public:`

  `card_generator();`

  `card operator()();`

`private:`

  `card card_;`

`};`

`#endif`

### array 类模板

`array` 类型是一个固定大小的容器，因此你不能调用 `insert` 或 `erase`。要使用 `array`，需要指定一个基础类型和一个作为编译时常量表达式的大小，如下所示：

`std::array<double, 5> five_elements;`

如果你用少于数组大小的值来初始化 `array`，剩余的值将被初始化为零。如果完全省略初始化器，那么如果值类型是类类型，编译器会调用默认初始化器；否则，数组元素将保持未初始化状态。由于 `array` 不能改变大小，你不能在游戏后简单地删除用过的牌。为了保持代码简单，程序在每局游戏后将牌放回牌堆。清单 53-6 展示了使用 `array` 的“比大小”程序（有放回）。

**清单 53-6. 使用 `array` 玩“比大小”游戏**

`#include <array>`

`#include <iostream>`

`#include "card.hpp"`

`#include "randomint.hpp" // 清单 43-5`

`int main()`

`{`

  `std::array<card, 52> deck;`

  `std::generate(deck.begin(), deck.end(), card_generator{});`

  `randomint picker{0, deck.size() - 1};`

  `for (int i{0}; i != 10; ++i)`

  `{`

    `card const& computer_card{deck.at(picker())};`

    `std::cout << "我抽到了 " << computer_card << '\n';`

    `card const& user_card{deck.at(picker())};`

    `std::cout << "你抽到了 " << user_card << '\n';`

    `if (acehigh_compare(computer_card, user_card))`

      `std::cout << "你赢了。\n";`

    `else`

      `std::cout << "我赢了。\n";`

  `}`

`}`

### deque 类模板

`deque`（发音为“deck”）表示一个双端队列。在开头或结尾进行插入和删除操作很快，但如果需要在其他位置插入或删除，复杂度则是线性的。大多数情况下，你可以像使用 `vector` 一样使用 `deque`，因此可以运用你使用 `vector` 的经验来编写“比大小”程序。采用不放回的方式：即每局游戏结束后，通过从容器中删除这两张牌来丢弃它们。清单 53-7 展示了我是如何使用 `deque` 编写“比大小”程序的。

**清单 53-7. 使用 `deque` 玩“比大小”游戏**

`#include <deque>`

`#include <iostream>`

`#include "card.hpp"`

`#include "randomint.hpp"`

`int main()`

`{`

  `std::deque<card> deck(52);`

  `std::generate(deck.begin(), deck.end(), card_generator{});`

  `for (int i{0}; i != 10; ++i)`

  `{`

    `std::deque<card>::iterator pick{deck.begin() + randomint{0, deck.size()-1}()};`

    `card computer_card{*pick};`

    `deck.erase(pick);`

    `std::cout << "我抽到了 " << computer_card << '\n';`

    `pick = deck.begin() + randomint{0, deck.size() - 1}();`

    `card user_card{*pick};`

    `deck.erase(pick);`

    `std::cout << "你抽到了 " << user_card << '\n';`

    `if (acehigh_compare(computer_card, user_card))`

      `std::cout << "你赢了。\n";`

    `else`

      `std::cout << "我赢了。\n";`

  `}`

`}`

### list 类模板

`list` 表示一个双向链表。在列表的任何位置进行插入和删除操作都很快，但不支持随机访问。因此，“比大小”程序使用了迭代器和 `advance` 函数（探索 44）。请编写使用 `list` 的“比大小”程序。将你的解决方案与清单 53-8 中的我的解决方案进行比较。

**清单 53-8. 使用 `list` 玩“比大小”游戏**

`#include <iostream>`

`#include <list>`

`#include "card.hpp"`

`#include "randomint.hpp"`

`int main()`

`{`

  `std::list<card> deck(52);`

  `std::generate(deck.begin(), deck.end(), card_generator{});`

  `for (int i{0}; i != 10; ++i)`

  `{`

    `std::list<card>::iterator pick{deck.begin()};`

    `std::advance(pick, randomint{0, deck.size() - 1}());`

    `card computer_card{*pick};`

    `deck.erase(pick);`

    `std::cout << "我抽到了 " << computer_card << '\n';`

    `pick = std::next(deck.begin(), randomint{0, deck.size() - 1}());`

    `card user_card{*pick};`

    `deck.erase(pick);`

    `std::cout << "你抽到了 " << user_card << '\n';`

    `if (acehigh_compare(computer_card, user_card))`

      `std::cout << "你赢了。\n";`

    `else`

      `std::cout << "我赢了。\n";`

  `}`

`}`

`deque` 类型支持随机访问迭代器，因此它可以直接向 `begin()` 加上一个整数来选牌。但 `list` 使用双向迭代器，因此必须调用 `advance()` 或 `next()`；清单 53-8 演示了这两种方法。请注意，你也可以对 `deque` 调用 `advance()` 或 `next()`，其实现仍然会使用加法运算。



### vector 类模板

vector 是一种可在运行时改变大小的数组。在末尾追加或删除元素速度很快，但在 vector 中其他位置插入或删除元素时，复杂度是线性的。请比较使用 deque 和 list 版本的高牌游戏程序。选择你偏好的版本，并将其修改为使用 vector。我的程序版本如清单 53-9 所示。

**清单 53-9. 使用 `vector` 玩高牌游戏**

`#include <iostream>`

`#include <vector>`

`#include "card.hpp"`

`#include "randomint.hpp"`

`int main()`

`{`

  `std::vector<card> deck(52);`

  `std::generate(deck.begin(), deck.end(), card_generator{});`

  `for (int i{0}; i != 10; ++i)`

  `{`

    `std::vector<card>::iterator pick{deck.begin() + randomint{0, deck.size()-1}()};`

    `card computer_card{*pick};`

    `deck.erase(pick);`

    `std::cout << "我选了 " << computer_card << '\n';`

    `pick = deck.begin() + randomint{0, deck.size() - 1}();`

    `card user_card{*pick};`

    `deck.erase(pick);`

    `std::cout << "你选了 " << user_card << '\n';`

    `if (acehigh_compare(computer_card, user_card))`

      `std::cout << "你赢了。\n";`

    `else`

      `std::cout << "我赢了。\n";`

  `}`

`}`

请注意，只需更改类型名称，就可以将程序从使用 deque 改为使用 vector。它们的用法非常相似。一个关键区别是，deque 在容器开头提供快速（常数复杂度）插入，而 vector 不具备此特性。另一个关键区别是，vector 将其所有元素存储在单个内存块中，这在与外部库交互时可能很重要。这两个因素在此处都不重要。

## 关联容器

关联容器通过控制容器中元素的顺序，提供快速的插入、删除和查找操作。有序关联容器将元素存储在一棵树中，按比较函数对象（默认为 `std::less`，它使用 `<` 运算符）排序，因此插入、删除和查找的复杂度为对数级。无序容器使用哈希表（根据调用者提供的哈希函数对象和相等性函数对象）进行访问，平均情况下复杂度为常数，但最坏情况下为线性。有关树和哈希表的更多信息，请查阅任何关于数据结构和算法的教科书。

集合存储键，映射存储键/值对。多重集合和多重映射允许重复的键。所有等价的键都存储在容器中的相邻位置。普通集合和映射要求键唯一。如果尝试插入一个已存在于容器中的键，则新键不会被插入。请记住，在有序容器中，等价性完全由调用比较函数对象决定：如果 `compare(a, b)` 为假，且 `compare(b, a)` 也为假，则意味着 `a` 和 `b` 是等价的。无序容器则调用其相等性函数对象来判断一个键是否为重复键。默认值是 `std::equal_to`（在 `<functional>` 中声明），它使用 `==` 运算符。

由于关联数组存储键的顺序依赖于键的内容，因此你不能修改存储在关联容器中的键的内容。这意味着你不能将关联容器的迭代器用作输出迭代器。因此，如果你想使用关联容器实现高牌游戏程序，可以使用 `inserter` 函数创建一个填充容器的输出迭代器。清单 53-10 展示了如何使用 `set` 实现高牌游戏程序。

**清单 53-10. 使用 `set` 玩高牌游戏**

`#include <iostream>`

`#include <iterator>`

`#include <set>`

`#include <utility>`

`#include "card.hpp"`

`#include "randomint.hpp"`

`int main()`

`{`

`typedef std::set<card, std::function<bool(card, card)>> cardset;`

`cardset deck(acehigh_compare);`

`std::generate_n(std::inserter(deck, deck.begin()), 52, card_generator{});`

`for (int i{0}; i != 10; ++i)`

`{`

`cardset::iterator pick{deck.begin()};`

`std::advance(pick, randomint{0, deck.size() - 1}());`

`card computer_card{*pick};`

`deck.erase(pick);`

`std::cout << "我选了 " << computer_card << '\n';`

`pick = deck.begin();`

`std::advance(pick, randomint{0, deck.size() - 1}());`

`card user_card{*pick};`

`deck.erase(pick);`

`std::cout << "你选了 " << user_card << '\n';`

`if (acehigh_compare(computer_card, user_card))`

`std::cout << "你赢了。\n";`

`else`

`std::cout << "我赢了。\n";`

`}`

`}`

使用关联容器时，如果你使用自定义的比较函数对象（对于有序容器）或自定义的相等性和哈希函数对象（对于无序容器），可能会遇到一些困难。你必须将函数对象类型指定为模板参数。在构造容器对象时，将一个函数对象作为参数传递给构造函数。该函数对象必须是你在模板特化中指定的类型的实例。

例如，清单 53-10 使用了 `acehigh_compare` 函数，并将其传递给 `deck` 的构造函数。由于 `acehigh_compare` 是一个函数，你必须指定一个函数类型作为模板参数。声明函数类型最简单的方法是使用 `std::function` 模板。模板参数看起来有点像没有名称的函数头：提供返回类型和参数类型：

`std::function<bool(card, card)>`



另一种方法是针对 `card` 类型特化 `std::less` 类模板。显式特化将实现函数调用运算符，以调用 `acehigh_compare`。利用该特化，你可以使用默认模板实参和构造函数实参。特化应声明一些标准成员类型别名。请遵循 `<functional>` 头文件中仿函数的模式。该仿函数应提供一个函数调用运算符，该运算符使用实参和返回类型，并为你的容器实现严格弱序函数。清单 53-11 展示了高牌程序的另一个版本，这次使用了 `less` 的特化。唯一真正的区别在于牌组的初始化方式。

清单 53-11. 使用 `std::less` 的显式特化玩高牌游戏

`#include <functional>`

`#include <iostream>`

`#include <iterator>`

`#include <set>`

`#include "card.hpp"`

`#include "randomint.hpp"`

`namespace std`

`{`

`template<>`

`class less<card>`

`{`

`public:`

`typedef card first_argument_type;`

`typedef card second_argument_type;`

`typedef bool result_type;`

`bool operator()(card a, card b) const { return acehigh_compare(a, b); }`

`};`

`}`

`int main()`

`{`

`typedef std::set<card> cardset;`

`cardset deck{};`

`std::generate_n(std::inserter(deck, deck.begin()), 52, card_generator{});`

`for (int i{0}; i != 10; ++i)`

`{`

`cardset::iterator pick{deck.begin()};`

`std::advance(pick, randomint{0, deck.size() - 1}());`

`card computer_card{*pick};`

`deck.erase(pick);`

`std::cout << "I picked " << computer_card << '\n';`

`pick = deck.begin();`

`std::advance(pick, randomint{0, deck.size() - 1}());`

`card user_card{*pick};`

`deck.erase(pick);`

`std::cout << "You picked " << user_card << '\n';`

`if (acehigh_compare(computer_card, user_card))`

`std::cout << "You win.\n";`

`else`

`std::cout << "I win.\n";`

`}`

`}`

要使用无序容器，你必须编写 `std::hash<card>` 的显式特化。清单 53-1 应能提供帮助。`card.hpp` 头文件已经为 `card` 声明了 `operator==`，因此你应该准备好最后一次重写高牌程序，这次使用 `unordered_set`。将你的解决方案与清单 53-12 进行比较。尽管容器类型不同，所有这些程序都惊人地相似，这是通过明智地使用迭代器、算法和仿函数才得以实现的。

清单 53-12. 使用 `unordered_set` 玩高牌游戏

`#include <functional>`

`#include <iostream>`

`#include <iterator>`

`#include <unordered_set>`

`#include "card.hpp"`

`#include "randomint.hpp"`

`namespace std`

`{`

`template<>`

`class hash<card>`

`{`

`public:`

`std::size_t operator()(card a)`

`const`

`{`

`return hash<card::suit>{}(a.get_suit()) * hash<card::rank>{}(a.get_rank());`

`}`

`};`

`} // namespace std`

`int main()`

`{`

`typedef std::unordered_set<card> cardset;`

`cardset deck{};`

`std::generate_n(std::inserter(deck, deck.begin()), 52, card_generator{});`

`for (int i(0); i != 10; ++i)`

`{`

`cardset::iterator pick{deck.begin()};`

`std::advance(pick, randomint{0, deck.size() - 1}());`

`card computer_card{*pick};`

`deck.erase(pick);`

`std::cout << "I picked " << computer_card << '\n';`

`pick = deck.begin();`

`std::advance(pick, randomint{0, deck.size() - 1}());`

`card user_card{*pick};`

`deck.erase(pick);`

`std::cout << "You picked " << user_card << '\n';`

`if (acehigh_compare(computer_card, user_card))`

`std::cout << "You win.\n";`

`else`

`std::cout << "I win.\n";`

`}`

`}`

在下一节探索中，你将踏上一段完全不同的旅程，一段涉及周游世界、探访异域风情的旅程，那里的原住民说着奇特的语言，使用奇特的字符集。这段旅程还将触及模板的一些新颖有趣的用途。

