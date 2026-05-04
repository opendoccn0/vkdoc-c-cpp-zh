# 3. 容器

C++ 标准库提供了一系列不同的数据结构，称为*容器*，你可以用它们来存储数据元素的集合。容器与*算法*协同工作，算法将在第 4 章中描述。容器和算法的设计方式使得它们无需了解彼此。它们之间的交互是通过*迭代器*完成的。所有容器都提供迭代器，而算法只需要迭代器就能执行其工作。

本章首先解释迭代器的概念，然后描述所有顺序容器、容器适配器和关联容器。我们以对 C++ *分配器*的简要描述结束本章。

## 迭代器 **<iterator>**

迭代器是容器和算法之间的粘合剂。它们提供了一种以统一方式枚举容器中所有元素的方法，而无需了解容器的任何细节。以下列表简要提及了标准提供的最重要的迭代器类别，随后的表格解释了可以对它们执行的所有操作：

*   *前向迭代器 (F)*：支持前向迭代的输入迭代器
*   *双向迭代器 (B)*：可以向前和向后移动的前向迭代器
*   *随机访问迭代器 (R)*：支持跳转到任意索引或偏移量处元素的双向迭代器

在下表中，`T` 是一个迭代器类型，`a` 和 `b` 是 `T` 的实例，`t` 是 `T` 所指向类型的实例，`n` 是一个整数。

| 操作 | 描述 | F | B | R |
| --- | --- | --- | --- | --- |
| `T  a`, ~`T()`, `T  b(a)`, `b  =  a` | 默认构造函数、析构函数、拷贝构造函数、拷贝赋值 | ■ | ■ | ■ |
| `a  ==  b`, `a  !=  b` | 相等与不等运算符 | ■ | ■ | ■ |
| `*a`, `a->m`, `*a  =  t`, `*a++  =  t` | 解引用 | ■ | ■ | ■ |
| `++a`, `a++`, `*a++` | 自增运算符 | ■ | ■ | ■ |
| `--a`, `a--`, `*a--` | 自减运算符 | □ | ■ | ■ |
| `a[n]` | 随机访问 | □ | □ | ■ |
| `a  +  n`, `n  +  a`, `a  -  n`, `a  +=  n`, `a  -=  n` | 算术运算符。向前或向后移动迭代器 | □ | □ | ■ |
| `a  -  b` | 计算迭代器之间的距离 | □ | □ | ■ |
| `a  <  b`, `a  >  b`,`a  <=  b`, `a  >=  b` | 关系运算符 | □ | □ | ■ |

由此可知，随机访问迭代器与 C++ 指针非常相似。实际上，指向常规 C 风格数组的指针满足随机访问迭代器的所有要求，因此也可以与第 4 章中的算法一起使用。某些顺序容器甚至可能（通过类型别名）使用常规指针作为迭代器。然而，对于更复杂的数据结构，这是不可能的，迭代器被实现为小型类。

所有符合标准库规范的容器都必须提供 `iterator` 和 `const_iterator` 成员类型。此外，支持反向迭代的容器必须提供 `reverse_iterator` 和 `const_reverse_iterator` 成员类型。例如，整数 `vector` 的反向迭代器类型是 `std::vector<int>::reverse_iterator`。

### 迭代器标签

泛型算法可以使用类型特征表达式 `std::iterator_traits<Iter>::iterator_category`，根据其迭代器参数的类别来优化其实现（通常与例如 `std::enable_if` 或 C++17 的 `constexpr  if` 语句结合使用）。例如，将在后续章节中解释的 `std::distance()` 函数，可能会使用此技术在线性计算两个迭代器之间距离的较慢实现（适用于前向和双向迭代器）和简单相减两个迭代器的更高效实现（适用于随机访问迭代器）之间进行选择。

对于给定的 `Iter` 类型，`iterator_category` 会求值为所谓*迭代器标签*之一的类型别名，这些标签是仅为在模板元编程中使用而定义的空类型。这些标签类型被命名为 `std::`*类别*`_iterator_tag`，其中可能的 *类别* 值包括 `forward`、`bidirectional` 和 `random_access`。^(⁶)

因此，如果你实现自己的迭代器，你应该指定其标签。你可以通过向你的实现添加一个指向某个迭代器标签类型的静态类型别名成员 `iterator_category`，或者通过为你的类型特化 `std::iterator_traits` 以提供正确的标签类型来实现这一点。

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figa_HTML.gif](img/417649_2_En_3_Figa_HTML.gif) **注意** `<iterator>` 头文件还定义了一个 `std::iterator<>` 类模板，它旨在作为自定义迭代器类型的基类。除其他外，它定义了 `iterator_category` 别名。然而，此模板已被弃用。

### 用于获取迭代器的非成员函数

所有容器都支持返回各种迭代器的成员函数。然而，标准也提供了可用于获取此类迭代器的非成员函数。此外，这些非成员函数在容器、C 风格数组和 `initializer_lists` 上的工作方式相同。提供的非成员函数如下：

| 非成员函数 | 描述 |
| --- | --- |
| `begin()` / `end()` | 分别返回指向第一个元素或最后一个元素之后位置的迭代器 |
| `cbegin()` / `cend()` | `begin()` 和 `end()` 的 `const` 版本 |
| `rbegin()` / `rend()` | 分别返回指向最后一个元素或第一个元素之前位置的反向迭代器 |
| `crbegin()` / `crend()` | `rbegin()` 和 `rend()` 的 `const` 版本 |

解引用由 `const` 版本（也称为*常量迭代器*）返回的迭代器会产生 `const` 引用，因此不能用于修改容器或数组中的元素。*反向迭代器*允许你以相反的顺序遍历容器的元素：从最后一个元素开始，向第一个元素移动。当你递增一个反向迭代器时，它实际上会移动到底层容器中的前一个元素。

以下是如何在 C 风格数组上使用此类非成员函数的示例：

```
int myArray[] = { 1,2,3,4 };
const auto beginIter = std::cbegin(myArray);
const auto endIter = std::cend(myArray);
for (auto iter = beginIter; iter != endIter; ++iter)
std::cout << *iter << std::endl;
```

然而，建议你使用基于范围的 `for` 循环来遍历 C 风格数组或标准库容器的所有元素，而不是使用上述方式。它更简洁明了。例如：

```
int myArray[] = { 1,2,3,4 };
for (const auto& element : myArray)
std::cout << element << std::endl;
```

不过，你并不总能使用基于范围的 `for` 循环版本。例如，如果你想遍历元素并删除其中一些元素，那么你需要使用迭代器版本。



### 迭代器的非成员操作

以下非成员操作可用于对所有类型的迭代器执行随机访问操作。当对不支持随机访问的迭代器（参见前文）调用这些操作时，实现会自动回退到适用于该迭代器的方法（例如线性遍历）：

*   `std::distance(iter1,  iter2)`：返回两个迭代器之间的距离。

*   `std::advance(iter,  dist)`：将迭代器前进给定距离，不返回任何值。如果迭代器是双向或随机访问的，距离可以为负。

*   `std::next(iter,  dist=1)`：等价于 `advance(iter,  dist)` 并返回 `iter`。

*   `std::prev(iter,  dist=1)`：等价于 `advance(iter,  -dist)` 并返回 `iter`。仅适用于双向和随机访问迭代器。

## 顺序容器

以下部分描述了五种顺序容器：`vector`、`deque`、`array`、`list` 和 `forward_list`。与其他容器相比，`std::vector` 容器会进行更详细的讨论。然而，一旦你学会了如何使用一个容器，你就知道如何使用其他容器了。本节末尾提供了一个参考，列出了顺序容器支持的所有可用方法。

### std::vector **<vector>**

`vector` 将其元素连续存储在内存中。它类似于堆分配的 C 风格数组，但更安全、更易用，因为 `vector` 会自动释放内存并扩容以容纳新元素。

#### 构造

与所有标准库容器一样，`vector` 以其存储的对象类型为模板参数。以下代码展示了如何定义一个整数类型的 `vector`：

```
std::vector myVector;
```

可以使用花括号初始化器指定初始元素：

```
std::vector myVector1 = { 1,2,3,4 };
std::vector myVector2{ 1,2,3,4 };
```

你也可以构造一个具有特定大小的 `vector`。例如：

```
std::vector myVector(100, 1);
```

这将创建一个包含 `100` 个值为 `1` 的元素的 `myVector`。第二个参数是可选的。如果省略，新元素将被零初始化，对于整数类型即为 `0`。

### 注意

在构造数字类型的 `vector` 时，请注意统一初始化。例如，以下语句不会构造一个包含 100 个值为 1 的 `vector`，而是构造一个仅包含两个值（100 和 1）的 `vector`：

`std::vector<int> myVector{100, 1};`

从 C++17 开始，如果模板类型参数可以从构造函数参数中推导出来，则在构造容器时可以省略它们 ![../images/417649_2_En_3_Chapter/417649_2_En_3_Figb_HTML.gif](img/417649_2_En_3_Figb_HTML.gif)：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figc_HTML.png](img/417649_2_En_3_Figc_HTML.png)

#### 访问元素

可以使用 `operator[]` 访问 `vector` 中的元素，它返回对特定零基索引处元素的引用，其行为与 C 风格数组完全相同。例如：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figd_HTML.png](img/417649_2_En_3_Figd_HTML.png)

使用 `operator[]` 时不进行边界检查。如果需要边界检查，请使用 `at()` 方法：如果给定索引越界，它会抛出 `std::out_of_range` 异常。

`front()` 可用于获取对第一个元素的引用，`back()` 返回对最后一个元素的引用。

要访问保存 `vector` 元素的连续动态内存数组，可以使用 `data()` 方法。这在与期望 C 风格数组的函数交互时特别有用：

```
int* data = myVector.data();
```

### 注意

在旧代码中，你经常看到使用 `&myVector[0]` 代替，但此表达式对于空容器本质上是不安全的。即使使用 `data()` 也需要小心：对于空 `vector`，`data()` 是否返回 `nullptr`（而不是指向空、以 null 结尾的数组的指针）是由实现定义的。

#### 迭代器

`vector` 支持随机访问迭代器。你可以使用 `begin()` 或 `cbegin()` 成员获取指向 `vector` 中第一个元素的非常量或常量迭代器。`end()` 和 `cend()` 方法用于获取指向最后一个元素之后位置的迭代器。`rbegin()` 和 `crbegin()` 返回指向最后一个元素的反向迭代器，`rend()` 和 `crend()` 返回指向第一个元素之前位置的反向迭代器。

与往常一样，你也可以使用前面解释的等效非成员函数，例如 `std::begin()`、`std::cbegin()` 等。

#### 添加元素

向 `vector` 添加元素的一种方法是使用 `push_back()`。例如，向 `myVector` 添加两个整数可以按如下方式完成：

```
std::vector myVector;
myVector.push_back(11);
myVector.push_back(2);
```

另一种选择是使用 `insert()` 方法，它需要一个迭代器，指向新元素应插入位置的前一个位置。例如：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Fige_HTML.png](img/417649_2_En_3_Fige_HTML.png)

与任何修改操作一样，插入通常会使现有迭代器失效。因此，在循环中插入时，应使用以下惯用法：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figf_HTML.png](img/417649_2_En_3_Figf_HTML.png)

这样做的原因是 `insert()` 返回一个指向已插入元素的有效迭代器（更一般地，指向第一个插入的元素，稍后讨论）。同时，请确保不要在此类循环中缓存结束迭代器，因为 `insert()` 可能会使其失效。

使用 `insert()`，你还可以在 `vector` 中的任何位置插入一个元素范围，或连接（追加）两个 vector。执行此操作时，你无需自行调整 `vector` 的大小；`insert()` 会为你处理。例如：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figg_HTML.png](img/417649_2_En_3_Figg_HTML.png)

`insert()` 还有两个额外的重载，用于插入初始化列表或给定数量的某个元素的副本。使用与之前相同的初始 `v1`：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figh_HTML.png](img/417649_2_En_3_Figh_HTML.png)

除了构造一个新元素然后将其传递给 `insert()` 或 `push_back()` 之外，还可以使用*原位构造*方法（例如 `emplace()` 或 `emplace_back()`）就地构造元素。前者 `emplace()` 是单元素 `insert()` 的对应方法，后者是 `push_back()` 的对应方法。例如，你可以通过以下两种类似的方式在 `Person` 对象的 `vector` 末尾添加一个新的 `Person`：

```
std::vector persons;
persons.push_back(Person("Sheldon", "Cooper"));
persons.emplace_back("Leonard", "Hofstadter");
```

原位构造函数的参数会被完美转发到元素的构造函数中。如果避免了临时对象的创建（如前面的示例），原位构造通常更高效。这在复制成本高昂时尤其有用。它甚至可能是添加不可复制元素的唯一方法。

与此相关的是：容器的添加和插入成员通常完全支持将元素移动进容器，同样是为了避免创建不必要的副本（移动语义在第 2 章中解释）。例如：

```
Person person("Howard", "Wolowitz");
persons.push_back(std::move(person));
```



#### 大小与容量

`vector` 具有大小（size），即 `vector` 中包含的元素数量。你可以使用 `size()` 查询它。使用 `empty()` 检查 `vector` 是否为空。

`vector` 可以使用 `resize()` 调整大小。例如：

```
std::vector myVector;
myVector.resize(100, 12);
```

这将 `vector` 的大小设置为 100 个元素。如果需要创建新元素，它们会被初始化为 12。第二个参数同样是可选的；省略时，新元素会被零初始化。

除了大小之外，`vector` 还具有容量（capacity），由 `capacity()` 返回。容量是它无需分配更多内存即可存储的元素总数（包括 `vector` 中已有的元素）。如果添加的元素数量超过容量允许的范围，`vector` 必须执行重新分配，因为它需要在内存中连续存储所有元素。重新分配意味着分配一个新的、更大的内存块，并将 `vector` 中的所有当前元素转移到新位置（如果支持移动操作且已知不会抛出异常，则移动它们；否则复制它们；参见第 2 章）。

如果你知道将要添加多少元素，预先分配足够的容量以避免重新分配通常有助于提升性能。否则可能会导致显著的性能损失。你可以使用 `reserve()` 预分配内存：

```
myVector.reserve(100);
```

请注意，这并非为 100 个*额外*元素预留容量；它只是确保 `myVector` 的总容量至少为 100。为已非空的 `vector` 预留容量以存储 100 个额外元素，应如下操作：

```
myVector.reserve(myVector.size() + 100);
```

#### 移除元素

`vector` 中的最后一个元素可以使用 `pop_back()` 移除，而 `erase()` 用于移除其他元素。`erase()` 有两个重载：

*   `erase(iter)`：移除给定迭代器指向的元素
*   `erase(first, last)`：移除由两个迭代器指定的元素范围，即 `first`, `last`)

当你移除元素时，`vector` 的大小会改变，但其容量不变。如果你想回收未使用的内存，可以使用 `shrink_to_fit()`。然而，这只是一个提示，实现可能会忽略它。

要移除所有元素，可以使用 `clear()`。这同样不影响容量。一个经典的、在清空容器同时保证其内存被回收的惯用法是与一个空容器交换：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figi_HTML.png 当作用域退出时，原先的空容器（现在包含所有元素）被销毁，留下原始容器为空。这个惯用法可以更简洁地写成：![../images/417649_2_En_3_Chapter/417649_2_En_3_Figj_HTML.png](img/417649_2_En_3_Figj_HTML.png)

### 注意

当你打算移除容器中的所有元素时，不要混淆 `empty()` 和 `clear()`。`empty()` 仅返回一个布尔值，根本不会清空容器。

#### 移除-擦除惯用法

如果你需要从 `vector` 中移除多个元素，可以编写自己的循环来遍历所有元素，并对需要移除的元素调用 `erase()`。然而，问题在于 `erase()` 会使所有指向被移除元素及其之后元素的迭代器失效。由于这包括当前迭代器和 `end()` 迭代器，你必须格外小心，避免出错。

以下示例展示了一种典型模式，可用于安全地从 vector 中移除所有等于 2 的元素：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figk_HTML.png](img/417649_2_En_3_Figk_HTML.png)

注意，在 `erase()` 之后不再使用旧的 `it`，并且结束迭代器也绝对不能缓存。

为避免错误，始终建议使用标准算法而不是手写循环。要移除多个元素，可以使用*移除-擦除惯用法*。此模式首先使用 `std::remove()` 或 `remove_if()` 算法。正如我们在第 4 章中解释的，这些算法实际上并不移除元素。相反，它们将所有需要保留的元素移动到开头，同时保持这些元素的相对顺序。这些算法返回一个指向最后一个要保留元素之后位置的迭代器。下一步通常是在容器上调用 `erase()`，以真正擦除从 `remove()` 或 `remove_if()` 返回的迭代器开始到末尾的元素。例如：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figl_HTML.png](img/417649_2_En_3_Figl_HTML.png)

第二行中对 `remove()` 的调用将所有要保留的元素移动到 `vector` 的开头。其他元素（即要移除的元素）的内容可能因库实现而异。

上述 `remove()` 和 `erase()` 调用也可以合并为一行：

```
vec.erase(std::remove(begin(vec), end(vec), 2), end(vec));
```

### 注意

使用移除-擦除惯用法时一个常见的错误（可能长时间不被发现）是忘记将结束迭代器作为第二个参数传递给 `erase()`。在我们的示例中，该参数以粗体标记。没有它，你只会删除一个元素：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figm_HTML.png](img/417649_2_En_3_Figm_HTML.png)

#### std::vector<bool>

`vector<bool>` 是 `vector<T>` 针对布尔元素的特化。它允许 C++ 标准库实现以节省空间的方式存储布尔值，但这并非强制要求。它具有与 `vector<T>` 相同的接口，并额外增加了一个 `flip()` 方法来翻转 `vector<bool>` 中的所有位。

此特化类似于稍后讨论的 `std::bitset`。区别在于 `bitset` 具有固定大小，而 `vector<bool>` 可以根据需要动态增长和收缩。

仅建议在需要节省内存时使用 `vector<bool>` 和 `bitset`；否则，请使用 `vector<std::uint_fast8_t>`：在访问、遍历或赋值值时，它通常具有更优越的性能。

#### 复杂度

`vector` 上常见操作的复杂度如下：

*   *插入*：在末尾为均摊常数时间 O(1)；否则与从插入点到 vector 末尾的距离成线性关系，即 O(N)
*   *删除*：在末尾为 O(1)，否则与到 vector 末尾的距离成线性关系，即 O(N)
*   *访问*：O(1)

尽管稍后讨论的 `list` 和 `forward_list` 在理论上具有更好的插入和删除复杂度，但 `vector` 在实践中通常更快，因此应作为你的默认顺序容器。如有疑问，请始终使用性能分析器来比较它们在你应用程序中的性能。



### std::deque **<deque>**

与 `vector` 非常相似，`deque`^(⁷) 是一个顺序容器，支持通过 `operator[]` 及其迭代器对其元素进行随机访问。然而，与 `vector` 不同的是，`deque` 并非将所有元素存储在一个连续的数组中。相反，它以一种特殊方式组织数据，使得在队列的*两端*进行插入和删除操作——*deque* 是 *double-ended queue*（双端队列）的缩写——具有以下吸引人的特性：

1.  这些操作始终在常数时间内完成。
2.  这些操作永远不需要复制或移动任何其他元素。
3.  这些操作永远不会使指向其他元素的指针或引用失效。

对于 `vector` 来说，这些特性仅在修改数组尾部时成立，并且前提是操作不会超出其容量。

`deque` 上的操作与 `vector` 几乎相同，只有一些细微差别。`deque` 也没有容量的概念，因此 `capacity()`、`reserve()` 和 `shrink_to_fit()` 不可用。此外，除了 `push_back()` 和 `pop_back()` 之外，`deque` 还提供了（常数时间的）`push_front()` 和 `pop_front()` 方法。

以下是使用 `deque` 的示例：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Fign_HTML.png](img/417649_2_En_3_Fign_HTML.png)

#### 复杂度

`deque` 上常见操作的复杂度如下：

*   *插入*：在队列两端（前端和后端）为 O(1)，常数时间；否则为 O(N)，线性时间，与插入点到开头或结尾的距离成正比
*   *删除*：在前端和后端为 O(1)；否则为 O(N)，线性时间，与到开头或结尾的距离成正比
*   *访问*：O(1)

### std::array **<array>**

`array` 是一个固定大小的容器，其大小在编译时作为模板参数指定。它同样支持 `operator[]` 和随机访问迭代器。

以下定义了一个包含三个整数的数组：

```
std::array myArray;
```

这些整数是*未初始化*的。所有其他容器默认会对其元素进行零初始化。这是因为 `std::array` 被设计为尽可能接近 C 风格数组。当然，你也可以在定义 `array` 时初始化元素。初始化值的数量必须等于或小于 `array` 的大小。如果你指定了更多的值，将会导致编译错误。未指定值的元素将被零初始化。例如：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figo_HTML.png](img/417649_2_En_3_Figo_HTML.png)

这也意味着以下代码会将所有元素零初始化：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figp_HTML.png](img/417649_2_En_3_Figp_HTML.png)

模板参数可以从（非空的）初始化列表中推导出来：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figq_HTML.png](img/417649_2_En_3_Figq_HTML.png)

有一个特殊方法 `fill()`，它用某个特定值填充 `array`。例如：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figr_HTML.png](img/417649_2_En_3_Figr_HTML.png)

#### 复杂度

*   *插入*：不可用
*   *删除*：不可用
*   *访问*：O(1)

### std::list 和 std::forward_list **<list>**、**<forward_list>**

`list` 将其元素存储为双向链表，而 `forward_list` 将其存储为单向链表。这带来了一些影响。

首先，由于两者都将元素非连续地存储在内存中，因此无法在常数时间内访问这些容器的任意元素。出于这个原因，`list` 和 `forward_list` 也不提供 `operator[]`。要访问任一列表容器的特定元素，你总是需要使用迭代器执行线性搜索。`list` 支持双向迭代器，因此你可以从开头或结尾开始；`forward_list` 仅支持前向迭代器，因此你总是需要从头开始。

然而，一旦你到达容器中的正确位置，在该位置进行插入和删除操作是高效的，因为它们只需要修改几个链接。这些插入和删除操作永远不会使指向其他元素的迭代器或引用失效。

除了缺乏随机访问之外，第二个缺点是，基于列表的容器的元素可能在内存中分散，这会因缓存未命中次数的增加而损害遍历列表时的性能。

### 提示

鉴于其缺点，只有在性能分析器显示 `list` 或 `forward_list` 对你的用例更高效时才使用它们。然而，大多数情况下，即使你需要频繁插入或删除，`vector` 也会更高效。

`list` 和 `forward_list` 支持的操作同样与 `vector` 类似，只有一些细微差别。`list` 或 `forward_list` 没有容量，因此不支持任何与容量相关的方法。两者都支持 `front()`，它返回对第一个元素的引用。`list` 还支持 `back()`，返回对最后一个元素的引用。`forward_list` 是唯一没有 `size()` 成员的容器。

#### 复杂度

`list` 和 `forward_list` 具有相似的复杂度：

*   *插入*：一旦到达正确位置，为 O(1)
*   *删除*：一旦到达正确位置，为 O(1)
*   *访问*：访问第一个元素（对于 `list` 和 `forward_list`）或最后一个元素（仅对于 `list`）为 O(1)；否则为 O(N)

#### 列表特有算法

由于 `list` 和 `forward_list` 存储元素的方式，它们提供了一些实现特定算法的成员函数。下表列出了 `list` (L) 和 `forward_list` (F) 提供的算法：

| 操作 | L | F | 描述 |
| --- | --- | --- | --- |
| `merge()` | ■ | ■ | 合并两个已排序的列表。被合并的列表会被清空。 |
| `remove()` | ■ | ■ | 从列表中移除与给定值匹配的元素。 |
| `remove_if()` | ■ | ■ | 从列表中移除满足给定谓词的元素。 |
| `reverse()` | ■ | ■ | 反转列表的内容。 |
| `sort()` | ■ | ■ | 对元素进行排序。 |
| `splice()` | ■ | □ | 将元素从另一个列表移动到*指定位置之前*。 |
| `splice_after()` | □ | ■ | 将元素从另一个列表移动到*指定位置之后*。 |
| `unique()` | ■ | ■ | 将连续的重复元素替换为单个元素。 |

对于除 `splice()` 和 `splice_after()` 之外的所有这些算法，都有通用的版本可用，这些将在第 4 章中解释。这些通用版本适用于所有类型的容器，但列表容器提供了更高效的特殊实现。

以下是使用其中一些列表算法的示例：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figs_HTML.png](img/417649_2_En_3_Figs_HTML.png)

### 顺序容器参考

以下小节概述了 `vector` (V)、`deque` (D)、`array` (A)、`list` (L) 和 `forward_list` (F) 支持的所有操作，并按类别划分。

#### 迭代器

| 操作 | V | D | A | L | F | 描述 |
| --- | --- | --- | --- | --- | --- | --- |
| `begin()``end()` | ■ | ■ | ■ | ■ | ■ | 返回指向第一个元素或最后一个元素之后位置的迭代器 |
| `cbegin()``cend()` | ■ | ■ | ■ | ■ | ■ | `begin()` 和 `end()` 的 `const` 版本 |
| `rbegin()``rend()` | ■ | ■ | ■ | ■ | □ | 返回指向最后一个元素或第一个元素之前位置的反向迭代器 |
| `crbegin()``crend()` | ■ | ■ | ■ | ■ | □ | `rbegin()` 和 `rend()` 的 `const` 版本 |
| `before_begin()` | □ | □ | □ | □ | ■ | 返回指向 `begin()` 返回的元素之前一个元素的迭代器 |
| `cbefore_begin()` | □ | □ | □ | □ | ■ | `before_begin()` 的 `const` 版本 |



#### 大小与容量

| 操作 | V | D | A | L | F | 描述 |
| --- | --- | --- | --- | --- | --- | --- |
| `size()` | ■ | ■ | ■ | ■ | □ | 返回元素数量 |
| `max_size()` | ■ | ■ | ■ | ■ | ■ | 返回容器可存储的最大元素数量 |
| `resize()` | ■ | ■ | □ | ■ | ■ | 调整容器大小 |
| `empty()` | ■ | ■ | ■ | ■ | ■ | 若容器为空则返回 `true`，否则返回 `false` |
| `capacity()` | ■ | □ | □ | □ | □ | 返回容器的当前容量 |
| `reserve()` | ■ | □ | □ | □ | □ | 预留容量 |
| `shrink_to_fit()` | ■ | ■ | □ | □ | □ | 提示将容器容量缩减至与其大小匹配 |

#### 访问

| 操作 | V | D | A | L | F | 描述 |
| --- | --- | --- | --- | --- | --- | --- |
| `operator[]` | ■ | ■ | ■ | □ | □ | 返回给定索引位置元素的引用。不对索引进行边界检查。 |
| `at()` | ■ | ■ | ■ | □ | □ | 返回给定索引位置元素的引用。若给定索引位置越界，则抛出 `std::out_of_range` 异常。 |
| `data()` | ■ | □ | ■ | □ | □ | 返回指向 `vector` 或 `array` 数据的指针。若 `size()` 为零，可能返回 `nullptr`。 |
| `front()` | ■ | ■ | ■ | ■ | ■ | 返回第一个元素的引用。在空容器上调用行为未定义。 |
| `back()` | ■ | ■ | ■ | ■ | □ | 返回最后一个元素的引用。在空容器上调用行为未定义。 |

#### 修改器

| 操作 | V | D | A | L | F | 描述 |
| --- | --- | --- | --- | --- | --- | --- |
| `assign()` | ■ | ■ | ■ | ■ | ■ | 用以下内容替换容器内容：• 给定值的 N 个副本，或• 给定范围内的元素副本，或• 给定 `initializer_list` 中的元素 |
| `clear()` | ■ | ■ | □ | ■ | ■ | 删除所有元素；大小变为零。 |
| `emplace()` | ■ | ■ | □ | ■ | □ | 在给定迭代器指向的元素之前原位构造单个新元素。迭代器参数后跟零个或多个参数，这些参数直接转发给元素的构造函数。 |
| `emplace_back()` | ■ | ■ | □ | ■ | □ | 在末尾原位构造单个新元素。 |
| `emplace_after()` | □ | □ | □ | □ | ■ | 在现有元素之后原位构造单个新元素。 |
| `emplace_front()` | □ | ■ | □ | ■ | ■ | 在开头原位构造单个新元素。 |
| `erase()` | ■ | ■ | □ | ■ | □ | 擦除元素。 |
| `erase_after()` | □ | □ | □ | □ | ■ | 擦除现有迭代器位置之后的元素。 |
| `fill()` | □ | □ | ■ | □ | □ | 用给定元素填充容器。 |
| `insert()` | ■ | ■ | □ | ■ | □ | 在给定迭代器指向的元素之前插入一个或多个元素。 |
| `insert_after()` | □ | □ | □ | □ | ■ | 在给定迭代器指向的元素之后插入一个或多个元素。 |
| `push_back()``pop_back()` | ■ | ■ | □ | ■ | □ | 在末尾添加一个元素，或相应地移除最后一个元素。 |
| `push_front()``pop_front()` | □ | ■ | □ | ■ | ■ | 在开头添加一个元素，或相应地移除第一个元素。 |
| `swap()` | ■ | ■ | ■ | ■ | ■ | 在常数时间内交换两个容器的内容，但对于 `array` 需要线性时间。 |

#### 非成员函数

顺序容器支持以下非成员函数：

| 操作 | 描述 |
| --- | --- |
| `==`, `!=`, `<`, `<=`, `>`, `>=` | 比较两个容器中的值（按字典序） |
| `std::swap()` | 交换两个容器的内容 |
| `std::size()` | 返回元素数量（不适用于 `std::forward_list`） |
| `std::empty()` | 返回容器是否为空 |
| `std::data()` | 与 `data()` 成员函数相同（仅限 `array` 和 `vector`） |

`std::swap()`、`size()`、`empty()` 和 `data()` 也适用于非容器类型——尤其是 C 风格数组——这使得它们在操作任意数据范围的函数模板中特别有用。在模板上下文之外，你可能会发现 `std::size()` 是最值得记住的函数。^(⁸) 示例如下：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figt_HTML.png](img/417649_2_En_3_Figt_HTML.png)

这显然比老式方法方便得多：

```
std::cout << sizeof(array) / sizeof(array[0]) << std::endl;
```

`<array>` 头文件定义了一个额外的非成员函数 `std::get<Index>()`，以及辅助类型 `std::tuple_size` 和 `std::tuple_element`，它们与第 2 章中为元组和 pair 定义的函数和类型等效。

## std::bitset **<bitset>**

`bitset` 是一个存储固定数量位的容器。位的数量通过模板参数指定。例如，以下代码创建了一个包含 10 位的 `bitset`，所有位初始化为 0：

```
std::bitset myBitset;
```

各个位的值可以通过向构造函数传递整数或传递位的字符串表示来初始化。例如：

```
std::bitset myBitset("1001");
```

`bitset` 可以通过 `to_ulong()`、`to_ullong()` 和 `to_string()` 转换为整数或字符串。

### 复杂度

*   *插入*：不可用

*   *删除*：不可用

*   *访问*：O(1)

### 参考

#### 访问

| 操作 | 描述 |
| --- | --- |
| `all()``any()``none()` | 如果所有位、至少一位或没有位被设置，则分别返回 `true`。 |
| `count()` | 返回被设置的位数。 |
| `operator[]` | 访问给定索引处的位。不执行边界检查。 |
| `test()` | 访问给定索引处的位。若给定索引越界，则抛出 `std::out_of_range`。 |
| `==`, `!=` | 如果两个 `bitset` 相等或不相等，则分别返回 `true`。 |
| `size()` | 返回 `bitset` 可以容纳的位数。 |
| `to_string()``to_ulong()``to_ullong()` | 将 `bitset` 分别转换为 `string`、`unsigned long` 或 `unsigned long long`。 |

#### 操作

| 操作 | 描述 |
| --- | --- |
| `flip()` | 翻转所有位的值 |
| `reset()` | 将所有位或特定位置的位设置为 `false` |
| `set()` | 将所有位设置为 `true`，或将特定位置的位设置为特定值 |

此外，`bitset` 支持所有位运算符：`~`、`&`、`&=`、`^`、`^=`、`|`、`|=`、`<<`、`<<=`、`>>` 和 `>>=`。

## 容器适配器

容器适配器构建在其他容器之上，以提供不同的接口。它们阻止你直接访问底层容器，并强制你使用其特殊接口。以下三节概述了可用的容器适配器——`queue`、`priority_queue` 和 `stack`——随后是一节提供示例和参考。

### std::queue **<queue>**

`queue` 表示一个具有先进先出（FIFO）语义的容器。你可以将其比作夜总会的队列。在你之前到达的人将允许在你之前进入。

`queue` 需要访问前端和后端，因此底层容器必须支持 `back()`、`front()`、`push_back()` 和 `pop_front()`。标准 `list` 和 `deque` 支持这些方法，可用作底层容器。默认容器是 `deque`。以下是 `queue` 的模板定义：

```
template>
class queue;
```

`queue` 的复杂度如下：

*   *插入*：对于 `list` 作为底层容器为 O(1)；对于 `deque` 为均摊 O(1)

*   *删除*：对于 `list` 和 `deque` 作为底层容器为 O(1)

*   *访问*：不可用



### std::priority_queue **<queue>**

`priority_queue` 与 `queue` 类似，但会根据优先级存储元素。优先级最高的元素位于队列前端。以夜店为例，VIP 会员享有更高优先级，可以比非 VIP 会员优先入场。

`priority_queue` 需要底层容器支持随机访问，并且只需能在容器尾部（而非头部）进行修改。因此，底层容器必须支持随机访问、`front()`、`push_back()` 和 `pop_back()`。`vector` 和 `deque` 是可选的底层容器，其中 `vector` 是默认选项。以下是 `priority_queue` 的模板定义：

```
template,
class Compare = std::less>
class priority_queue;
```

为了确定优先级，元素会通过 `Compare` 模板类型参数指定的仿函数对象进行比较。默认情况下，该参数为 `std::less`，如第 2 章所述，除非特化，否则它会委托给元素类型 `T` 的 `operator<`。可以选择向 `priority_queue` 构造函数提供一个 `Compare` 实例；如果没有提供，则会默认构造一个。

`priority_queue` 的复杂度如下：

*   *插入：* 当底层容器为 `vector` 或 `deque` 时，均摊 O(log(N))
*   *删除：* 当底层容器为 `vector` 或 `deque` 时，O(log(N))
*   *访问：* 不支持

### std::stack **<stack>**

`stack` 是一种具有后进先出（LIFO）语义的容器。你可以将其比作自助餐厅里的一摞盘子。新盘子放在顶部，将其他盘子向下压。顾客从顶部取走盘子，也就是这摞盘子中最后放上去的那个。

为了实现 LIFO 语义，`stack` 要求底层容器支持 `back()`、`push_back()` 和 `pop_back()`。`vector`、`deque` 和 `list` 是可选的底层容器，其中 `deque` 是默认选项。以下是 `stack` 的模板定义：

```
template>
class stack;
```

`stack` 的复杂度如下：

*   *插入：* 当底层容器为 `list` 时，O(1)；当底层容器为 `vector` 和 `deque` 时，均摊 O(1)
*   *删除：* 当底层容器为 `list`、`vector` 和 `deque` 时，O(1)
*   *访问：* 不支持

### 示例

以下示例演示了如何使用这些容器适配器。代码后的表格显示了当容器 `cont` 分别被定义为 `queue`、`priority_queue` 或 `stack` 时程序的输出：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figu_HTML.png](img/417649_2_En_3_Figu_HTML.png)

| `queue<Person>` | `priority_queue<Person>` | `stack<Person>` |
| --- | --- | --- |
| Doug BPhil WStu PAlan G | Stu P^(⁹)Doug BPhil WAlan G | Alan GStu PPhil WDoug B |

### 参考

| 操作 | 描述 |
| --- | --- |
| `emplace()` | *队列*：在尾部就地构造一个新元素*优先级队列*：就地构造一个新元素*栈*：在顶部就地构造一个新元素 |
| `empty()` | 如果为空则返回 `true`，否则返回 `false` |
| `front()``back()` | *队列*：返回第一个或最后一个元素的引用*优先级队列*：不适用*栈*：不适用 |
| `pop()` | *队列*：从队列中移除第一个元素*优先级队列*：移除优先级最高的元素*栈*：移除顶部元素 |
| `push()` | *队列*：在队列尾部插入一个新元素*优先级队列*：插入一个新元素*栈*：在顶部插入一个新元素 |
| `size()` | 返回元素数量 |
| `swap()` | 交换两个队列或栈的内容 |
| `top()` | *队列*：不适用*优先级队列*：返回优先级最高元素的引用*栈*：返回顶部元素的引用 |

`queue` 和 `stack` 支持与顺序容器相同的非成员函数集：`==`、`!=`、`<`、`<=`、`>`、`>=` 和 `std::swap()`。`priority_queue` 仅支持 `std::swap()` 非成员函数。

## 有序关联容器

有四种有序关联容器：`std::map`、`multimap`、`set` 和 `multiset`，我们将依次进行解释。我们不会重复介绍与之前看到的顺序容器类似的成员函数（`begin()`、`end()`、`size()`、`clear()` 等）。关于这些，请参考本节末尾所有可用函数的概述。我们从 `std::map` 开始，会进行更详细的解释。一如既往，其他关联容器的使用方法大多类似。

### std::map **<map>**

`map` 是一种存储键值对元素的数据结构，每个元素使用第 2 章中解释的 `pair` 工具类表示。在任意时刻，每个键最多只能关联一个值。

定义 `map` 时，需要同时指定键类型和值类型。你也可以立即使用花括号初始化器来初始化 `map`：

```
std::map myMap{ {Person("Jenne"), 1}, {Person("Bart"), 2} };
```

### 注意

在上述语句中，编译器无法推导出 `map` 的两个模板参数。原因在于，它无法从初始化器列表中的值推导出预期的元素类型 `std::pair<const Person,int>`。

`std::map<Key,  Value>` 的迭代器是双向迭代器，指向 `std::pair<const  Key,  Value>`。例如：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figv_HTML.png](img/417649_2_En_3_Figv_HTML.png)

与所有有序关联容器一样，`map` 的元素按照键值递增的顺序存储和枚举，而不是按照这些元素插入的顺序。这就是为什么在前面的示例中，`begin(myMap)` 指向键为 `Person("Bart")` 的元素，而不是 `Person("Jenne")`。

`map<K,V>` 相对于 `vector<pair<K,V>>` 的优势在于，`map` 允许你快速赋值和检索与给定键关联的值。一种方法是使用其 `[]` 运算符：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figw_HTML.png](img/417649_2_En_3_Figw_HTML.png)

注意它与数组的相似性：唯一明显的区别是元素通过 `Key` 类型的值进行索引，而不是通过连续的整数。这就是为什么 `map` 有时也被称为*关联数组*。

在下一节中，我们将讨论如何插入新元素。你可以使用 `erase()` 移除元素，可以向其传递一个迭代器或直接传递一个键：

```
myMap.erase(Person("Bart"));
```



### 在 Map 中插入元素

表 3-1 列出了将单个 `key`-`value` 元素插入 `map` 的六种方式。第二、三、四列指出了它们之间的一些差异（这些差异将在后文解释）。最后一列指示其他有序关联容器中是否存在同名成员。

表 3-1.

向 Map 中插入元素的六种方式。“N/A”表示“不适用”，“?”表示“未指定”

| 基本用法 | 覆盖 | 窃取 | 提示 | 仅限 Map |
| --- | --- | --- | --- | --- |
| `map[key]  =  value;` | 是 | N/A | 否 | 是 |
| `map.insert({key,value});``map.insert(std::pair(key,value));` | 否 | ? | 是 | 否 |
| `map.insert_or_assign(key,value);` ![../images/417649_2_En_3_Chapter/417649_2_En_3_Figx_HTML.gif](img/417649_2_En_3_Figx_HTML.gif) | 是 | N/A | 是 | 是 |
| `map.emplace(key,value);` | 否 | ? | 否 | 否 |
| `map.emplace_hint(hint,key,value);` | 否 | ? | 仅 | 否 |
| `map.try_emplace(key,value);` ![../images/417649_2_En_3_Chapter/417649_2_En_3_Figy_HTML.gif](img/417649_2_En_3_Figy_HTML.gif) `map.try_emplace(key,args...);` ![../images/417649_2_En_3_Chapter/417649_2_En_3_Figz_HTML.gif](img/417649_2_En_3_Figz_HTML.gif) | 否 | 否 | 是 | 是 |

#### 方括号运算符

你不仅可以使用 `operator[]` 访问现有元素（如前所示），还可以用它添加新元素。如果给定键尚未关联任何值，`operator[]` 会插入一个新元素，将该键与一个默认构造的新值关联起来，然后返回对该值的引用。这意味着你可以像下面这样，向前文示例中的 `myMap` 添加一个新元素：

```
myMap[Person("Peter")] = 3;
```

### 提示

`operator[]` 可能会修改容器，这一事实意味着你不能在 `const map` 上使用它。要从 `const map` 访问元素，你可以改用 `at()` 成员函数。但要注意：当给定键未关联值时，`at()` 会抛出 `std::out_of_range` 异常。另一种选择是 `find()` 方法，它返回一个指向所请求键值 `pair` 的迭代器，或者返回 `end()` 迭代器。

#### insert() 和 insert_or_assign()

向 `map` 添加元素的第二种选择是使用其 `insert()` 方法，如下所示（请记住：`map` 的*元素*是一个键值 *pair*）：

```
myMap.insert(std::pair(Person("Marc"), 4));
```

或者，使用花括号初始化器进行简写：

```
myMap.insert({ Person("Marc"), 4 });
```

`insert()` 的其他重载允许你一次添加多个元素。你可以通过迭代器范围或初始化器列表来提供这些元素。`insert()` 是表 3-1 中唯一允许一次插入多个元素的成员。

`insert()` 从不覆盖先前与给定键关联的值。假设 `Person("Marc")` 之前仍然映射到 `4`。那么：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figaa_HTML.png](img/417649_2_En_3_Figaa_HTML.png)

要更新现有的映射，你可以使用方括号运算符或 `insert_or_assign()`：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figab_HTML.png](img/417649_2_En_3_Figab_HTML.png)

请注意，你不需要向 `insert_or_assign()` 传递 `std::pair` 元素。相反，你传递一个键，后跟一个值。以下示例说明了这一点：

```
std::map inverseMap;
inverseMap.insert({ 3, Person("Peter", "Van Weert") });
inverseMap.insert_or_assign(5, Person("Marc", "Gregoire"));
```

#### emplace() 和 try_emplace()

还有一个 `emplace()` 方法，允许你就地构造一个新的键值对。你向它传递与构造键值 `pair` 时相同的参数。在实践中，这通常仍然是一个键和一个值。例如：

```
inverseMap.emplace(6, Person("Christophe", "Pichaud"));
```

为了避免使用 `emplace()` 创建任何临时对象，你可以使用*分段构造*和 `forward_as_tuple()`，如第 2 章所述（请记住：`emplace()` 的所有参数都会被转发给 `std::pair` 的构造函数）：

```
inverseMap.emplace(std::piecewise_construct, std::forward_as_tuple(6),
std::forward_as_tuple("Christophe", "Pichaud"));
```

如果你改用 `try_emplace()`，值对象的就地构造会自动完成。此方法的参数再次略有不同：你传递一个键，后跟构造一个值所需的参数：

```
inverseMap.try_emplace(6, "Christophe", "Pichaud");
```

`emplace()` 和 `try_emplace()` 之间的第二个区别更加微妙。对于*已经*映射的键，`try_emplace()` 是唯一保证绝对*不做任何事*的插入函数。以下示例将阐明这一点。假设键 6 之前已经映射。请问自己：在以下代码片段中，`powers` 对象会发生什么？

```
Person powers("Mark", "Powers");
inverseMap.emplace(6, std::move(powers));
```

`emplace()` 和 `insert()` 一样，从不覆盖，因此最终添加操作会被丢弃。这一点很清楚。但标准并未规定，在插入操作最终被丢弃之前，`powers` 的内容是否会被先移动（例如，移入某个临时的 `pair` 元素）。据说，如果给定键已经映射，`emplace()` 和 `insert()` 可能会“窃取”一个值。如果你使用 `try_emplace()`，标准保证 `powers` *不会*被窃取；也就是说，其内容*不会*被移动。

#### 提示

大多数插入成员（见表 3-1）允许将可选的“提示”迭代器作为第一个参数传递。如果这个“提示”指向新元素应插入位置*之后*的位置，则插入操作以分摊常数时间完成。否则，插入操作是对数时间。

#### 返回值

如果未使用提示，在 `map` 中插入单个元素的成员通常返回一个 `std::pair`，其中包含以下两个值（按给定顺序）：

*   一个迭代器，指向新插入的元素（一个新的键值对）或阻止插入的已存在元素
*   一个布尔值，如果插入了新元素则为 `true`，否则为 `false`

以下是一个示例，我们使用结构化绑定（C++17 中新增的语法）来分解 `std::pair`：

```
auto [iter, inserted] = inverseMap.insert({ 6, Person("Marc") });
if (!inserted)
std::cout second;
```

如果使用了提示，则只返回迭代器。如果一次插入多个值，则返回类型始终为 `void`。

### std::multimap **<map>**

`multimap` 与 `map` 基本类似，不同之处在于它允许同一个键同时与多个值关联。元素当然按键排序，并且具有相同键的元素会按照插入顺序存储：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figac_HTML.png](img/417649_2_En_3_Figac_HTML.png)

`multimap` 没有方括号运算符，也没有 `insert_or_assign()` 或 `try_emplace()` 成员。其插入成员不返回 `pair`，而是简单地返回一个指向已插入元素的迭代器。



### std::set 和 std::multiset **<set>**

`set` 与 `map` 类似，但它不存储键值对，只存储唯一的键，没有值（这是标准中的定义，我们也遵循此定义；有些人可能更倾向于将其视为没有键的值）。`multiset` 支持重复的键。

它只有一个模板类型参数：键类型。如果提供了初始值，这个模板参数可以被推导出来。`insert()` 方法接受单个键，而不是一个 `pair`。例如：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figad_HTML.png](img/417649_2_En_3_Figad_HTML.png)

`insert()` 的重载形式与 `map` 和 `multimap` 类似，并且也有类似的原位构造（emplacement）函数。移除操作同样通过 `erase()` 完成。

`set` 或 `multiset` 的迭代器是双向的，并且指向实际的键，而不是一个 `pair`。键始终是排序的。

### 元素的顺序

有序关联容器以有序的方式存储其元素。默认情况下，使用 `std::less<Key>` 进行排序，除非特化，否则它依赖于 `Key` 类型的 `operator<`。你可以通过指定 `Compare` 模板类型参数来更改比较函数对象类型。以下是所有四种有序关联容器的近乎完整的模板定义：

```
template>
class map;
template>
class multimap;
template>
class set;
template>
class multiset;
```

如果没有向这些容器的构造函数传递 `Compare` 函数对象实例（到目前为止的所有示例都是如此），则会默认构造一个。

### 提示

推荐用于有序关联容器的函数对象是所谓的*透明运算符函数对象*（参见第 2 章），例如 `std::less<>`（`std::less<void>` 的简写），因为这可以提高所谓*异质查找*的性能。例如，一个从 `string` 到 `int` 且使用透明运算符函数对象的 `map` 声明如下：

std::map<std::string, int, std::less<>> myStringMap;

当在查找中使用字符串字面量（或 `string_view`：参见第 6 章）作为键时，这种类型的 `map` 比常规的 `std::map<std::string, int>` 更高效：`std::less<>` 避免了创建临时的 `std::string` 对象。

### 搜索

如果你想查找某个键是否存在于关联容器中，可以使用以下方法：

*   `find()`：返回指向找到元素的迭代器（对于 map 是键值对），如果未找到给定键，则返回尾后迭代器。

*   `count()`：返回与给定键匹配的键的数量。对于 `map` 或 `set`，结果只能是 0 或 1，而对于 `multimap` 或 `multiset`，结果可能大于 1。

*   `lower_bound()`：返回一个迭代器，指向第一个键*不小于*给定键的元素。如果容器中不存在该键，则可能返回尾后迭代器。

*   `upper_bound()`：返回一个迭代器，指向第一个键*大于*给定键的元素。如果没有元素具有给定键，则与 `lower_bound()` 相同。

*   `equal_range()`：返回一个包含两个迭代器的 `std::pair`：`lower_bound()` 和 `upper_bound()`。这对应于具有给定键的元素（如果存在）的半开区间。

### 提示

`upper_bound()` 的结果（以及对于未映射键的 `lower_bound()` 的结果）可以作为我们之前讨论的插入成员函数的合适提示迭代器。

### 在容器间移动节点 ![../images/417649_2_En_3_Chapter/417649_2_En_3_Figae_HTML.gif](img/417649_2_En_3_Figae_HTML.gif)

有序关联容器通常使用基于节点的数据结构（通常是红黑树）实现。以下代码高效地将一个这样的节点从 `myMap` 移动到 `myOtherMap`。在此过程中不会复制甚至移动任何元素；只会更新节点之间的链接：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figaf_HTML.png](img/417649_2_En_3_Figaf_HTML.png)

由 `extract()` 返回的节点句柄不能被复制，只能被移动。

来自 `map` 的节点也可以插入到 `multimap` 中，反之亦然。在 `set` 和 `multiset` 之间传输节点也是如此。唯一的要求是目标容器与源容器具有完全相同的元素类型。比较函数对象的类型不必相同。

`std::map` 和 `set` 的基于节点的 `insert()` 重载不返回 `pair`，而是返回一个类型为 *Container*`::insert_return_type` 的 `struct`。这个 `struct` 具有以下三个公共数据成员（按此顺序）：

*   `position`：一个迭代器，指向插入的元素、阻止插入的元素，或者如果给定的节点句柄为空，则指向 `end()`
*   `inserted`：如果插入了新元素则为 `true`；否则为 `false`
*   `node`：如果未发生插入，则为（已移动的）节点句柄的值

### 合并容器 ![../images/417649_2_En_3_Chapter/417649_2_En_3_Figag_HTML.gif](img/417649_2_En_3_Figag_HTML.gif)

你可以使用 `merge()` 成员函数合并两个关联容器。只要两个有序关联容器具有完全相同的元素类型，就可以合并它们。这意味着你永远不能将 `set` 合并到 `map` 中，但例如，你可以将 `multiset` 合并到 `set` 中：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figah_HTML.png](img/417649_2_En_3_Figah_HTML.png)

前面的示例还说明，无法移动到目标容器中的元素（因为该容器不允许重复键）会保留在源容器中。

### 复杂度

所有四种有序关联容器的复杂度相同：

*   *插入*：如果提供了正确的提示（插入点之后的一个位置），则为均摊常数时间；否则为 O(log(N))。
*   *删除*：O(log(N))
*   *访问*：O(log(N))



### 参考

以下小节概述了 `map` (M)、`multimap` (MM)、`set` (S) 和 `multiset` (MS) 所支持的所有操作，并按类别进行了划分。

#### 迭代器

所有有序关联容器都支持与 `vector` 容器相同的一组迭代器相关方法：`begin()`、`end()`、`cbegin()`、`cend()`、`rbegin()`、`rend()`、`crbegin()` 和 `crend()`。

#### 大小

所有关联容器都支持以下方法：

| 操作 | 描述 |
| --- | --- |
| `empty()` | 如果容器为空，则返回 `true`，否则返回 `false` |
| `max_size()` | 返回可以存储的最大元素数量 |
| `size()` | 返回元素的数量 |

#### 访问与查找

| 操作 | M | MM | S | MS | 描述 |
| --- | --- | --- | --- | --- | --- |
| `at()` | ■ | □ | □ | □ | 返回对具有给定键的元素的引用。如果给定的键不存在，则抛出 `std::out_of_range` 异常。 |
| `operator[]` | ■ | □ | □ | □ | 返回对具有给定键的元素的引用。如果该键尚不存在，则使用该键默认构造一个元素。 |
| `count()` | ■ | ■ | ■ | ■ | 返回匹配给定键的元素数量。 |
| `find()` | ■ | ■ | ■ | ■ | 查找匹配给定键的元素。 |
| `lower_bound()` | ■ | ■ | ■ | ■ | 返回指向第一个键不小于给定键的元素的迭代器。 |
| `upper_bound()` | ■ | ■ | ■ | ■ | 返回指向第一个键大于给定键的元素的迭代器。 |
| `equal_range()` | ■ | ■ | ■ | ■ | 返回匹配给定键的元素范围，表示为一对迭代器。该范围等价于调用 `lower_bound()` 和 `upper_bound()`。 |

#### 修改器

所有关联容器都支持以下方法：

| 操作 | 描述 |
| --- | --- |
| `clear()` | 清空容器。 |
| `emplace()` | 就地构造一个新元素。不会覆盖现有元素。 |
| `emplace_hint()` | 与 `emplace()` 相同，但带有一个提示，实现可能使用该提示来加速插入。其他插入成员也重载以允许可选的提示。 |
| `erase()` | 移除特定位置的元素、一个范围内的元素，或所有匹配给定键的元素。 |
| `extract()` | 提取一个节点，以便高效地插入到另一个容器中。 |
| `insert()` | 插入新元素或从另一个容器提取的节点。从不覆盖现有元素。 |
| `merge()` | 将给定的容器合并到当前容器中。如果目标容器不允许重复键，则具有重复键的元素会保留在源容器中。 |
| `swap()` | 交换两个容器的内容。 |

`std::map` 额外支持以下插入替代方案。其他有序关联容器均不支持这些操作 ![../images/417649_2_En_3_Chapter/417649_2_En_3_Figai_HTML.gif](img/417649_2_En_3_Figai_HTML.gif)。

| 操作 | 描述 |
| --- | --- |
| `insert_or_assign()` | 插入一个新元素，或覆盖现有键值对的值。 |
| `try_emplace()` | 就地构造一个新的键值对。如果给定的键已存在映射，则不执行任何操作。 |

#### 观察器

所有关联容器都支持以下观察器：

| 操作 | 描述 |
| --- | --- |
| `key_comp()` | 返回用于比较键的函数对象 |
| `value_comp()` | 返回用于基于键比较键值对的函数对象 |

#### 非成员函数

所有有序关联容器都支持与顺序容器类似的一组非成员函数：`operator==`、`!=`、`<`、`<=`、`>`、`>=`、`std::swap()`、`std::size()` 和 `std::empty()`。

## 无序关联容器 **<unordered_map>**、**<unordered_set>**

标准库定义了以下四种无序关联容器：`unordered_map`、`unordered_multimap`、`unordered_set` 和 `unordered_multiset`。它们与对应的有序容器（`map`、`multimap`、`set` 和 `multiset`）完全类似，区别在于它们不对元素进行排序，而是将元素存储在所谓的*哈希映射*的桶中。

### 哈希映射

*哈希映射*或*哈希表*是一种高效的数据结构，将其元素存储在桶中。^(¹⁰) 从概念上讲，该映射包含一个指向桶的指针数组，而桶本身是元素数组或链表。通过一种称为*哈希*的数学公式，计算出一个哈希整数值，然后将其转换为桶索引。两个元素如果得到相同的桶索引，则存储在同一个桶内。

哈希映射允许非常快速地检索元素。要检索一个元素，计算其哈希值，从而得到桶编号。如果该桶中有多个元素，则在该单个桶内执行快速（通常是线性）搜索以找到正确的元素。

### 模板类型参数

无序关联容器允许您通过指定额外的模板类型参数，来自定义自己的哈希函数以及判断两个键是否相等的方式。以下是所有无序关联容器近乎完整的模板定义：

```
template,
class KeyEqual = std::equal_to> class unordered_map;
template,
class KeyEqual = std::equal_to> class unordered_multimap;
template,
class KeyEqual = std::equal_to> class unordered_set;
template,
class KeyEqual = std::equal_to> class unordered_multiset;
```

### 注意

哈希函数应与相等函数在以下意义上兼容：两个相等的键应映射到相同的哈希值。

### 哈希函数

如果太多键产生相同的哈希值（桶索引），哈希映射的性能就会下降。在最坏的情况下，所有元素都落入同一个桶中，所有查找和插入操作都将变为线性操作。

标准库提供了以下 `std::hash` 模板（基础模板定义在 `<functional>` 中，但也包含在 `<unordered_xxx>` 头文件中）：

```
template struct hash;
```

为多种类型提供了特化，例如 `bool`、`char`、`int`、`long`、`double` 和 `std::string`。如果您想计算自己对象类型的哈希值，可以实现自己的哈希函数对象类。但是，我们建议您改为实现 `std::hash` 的特化。

以下是一个示例，说明如何为引言中定义的 `Person` 类实现 `std::hash` 特化。它使用 `string` 对象的标准 `std::hash` 特化来计算名字和姓氏的哈希值。然后通过异或操作将两个哈希值组合起来：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figaj_HTML.png](img/417649_2_En_3_Figaj_HTML.png)

简单地异或值通常不能产生足够随机分布的整数，但如果两个操作数都已经是哈希值，则可以认为是可以接受的。编写合适哈希函数的细节超出了本书的范围。

### 提示

虽然禁止向 `std` 命名空间添加类型或函数，但添加模板特化是完全合法的。另请注意，我们在第 2 章中建议在类型自身的命名空间中特化 `std::swap()`，这一建议并不适用于 `std::hash`。因为 `std::hash` 是一个类而不是函数（如 `swap()`），所以 ADL 不适用（参见第 2 章的讨论）。



### 复杂度

所有四种无序关联容器的复杂度相同：

*   *插入操作：* 平均 O(1)，最坏情况 O(N)
*   *删除操作：* 平均 O(1)，最坏情况 O(N)
*   *访问操作：* 平均 O(1)，最坏情况 O(N)

一个良好的哈希函数是实现 O(1) 性能的关键。哈希函数将不同键映射到同一哈希值的概率越高，无序关联容器的性能就越会退化至 O(N)。

### 提示

基准测试表明，无序关联容器通常比其有序版本更快，因此当你在有序和无序关联容器之间犹豫不决时，默认选择无序容器是个好主意。当然，除非你需要有序遍历，或者定义一个良好的哈希函数过于困难（定义小于运算符通常更容易）。尽管有这条经验法则，但确定哪种容器在你的用例中性能最佳的唯一方法，是使用真实数据和操作对不同的选项进行基准测试。

### 参考

所有无序关联容器都支持与有序关联容器相同的方法，但反向迭代器、`lower_bound()` 和 `upper_bound()` 除外。以下小节概述了 `std::unordered_map`、`unordered_multimap`、`unordered_set` 和 `unordered_multiset` 支持的所有额外操作，并按类别划分。

#### 观察器

所有无序关联容器都支持以下观察器：

| 操作 | 描述 |
| --- | --- |
| `hash_function()` | 返回用于哈希键的哈希函数 |
| `key_eq()` | 返回用于对键执行相等性测试的函数 |

#### 桶接口

所有无序关联容器都支持以下桶接口：

| 操作 | 描述 |
| --- | --- |
| `begin(int)``end(int)cbegin(int)``cend(int)` | 返回指向给定索引桶中第一个元素或最后一个元素之后位置的迭代器 |
| `bucket(key)` | 返回给定键所在桶的索引 |
| `bucket_count()` | 返回桶的数量 |
| `bucket_size(int)` | 返回给定索引桶中的元素数量 |
| `max_bucket_count()` | 返回可以创建的最大桶数量 |

#### 哈希策略

所有无序关联容器都支持以下哈希策略方法：

| 操作 | 描述 |
| --- | --- |
| `load_factor()` | 返回桶中的平均元素数量。 |
| `max_load_factor()` | 返回或设置最大负载因子。如果负载因子超过此最大值，则会创建更多桶。 |
| `rehash()` | 将桶数量设置为特定值，并重新哈希所有当前元素。 |
| `reserve()` | 预留一定数量的桶，以便在不超出最大负载因子的情况下容纳给定数量的元素。 |

#### 非成员函数

无序关联容器支持 `operator==`、`operator!=`、`std::swap()`、`std::size()` 和 `std::empty()` 作为非成员函数。

## 分配器 **<memory>**

*分配器* 是一个负责内存分配和释放的函数对象。原则上，你可以像下面这样直接使用一个分配器：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figak_HTML.png](img/417649_2_En_3_Figak_HTML.png)

要分配足够容纳整个元素数组的未初始化内存，只需将所需的数组大小传递给 `allocate()` / `deallocate()`（而不是示例中的 `1`）。你可以在第 4 章中找到一系列用于随后填充和操作此类未初始化内存块的算法。

然而，你通常不会直接使用分配器。在标准库中，各种类型使用它们来管理其动态内存。默认情况下，它们都使用 `std::allocator<T>`，但你可以覆盖此设置。

例如，除 `array` 和 `bitset` 之外的所有容器都支持一个我们尚未展示的可选模板类型参数——它允许你指定容器应使用的分配器类型。例如，`vector` 模板的完整定义如下：

```
template>
class vector;
```

`std::basic_string`（第 6 章）也存在类似的模板参数。其他标准库类型允许你将分配器对象作为可选的构造函数参数传递。示例包括第 2 章中的 `function` 和 `shared_ptr`，以及第 7 章中的 `promise` 和 `packaged_task`。请注意，要使用非默认分配器构造 `shared_ptr`，应使用 `std::allocate_shared()`。

不过，大多数情况下，默认分配器就足够了。只有在极少数情况下，你才需要控制内存的分配方式。如果确实有这种需求，我们建议你使用标准库（见下一小节）或第三方库（如 Boost）提供的现有分配器类型。编写自己的自定义分配器是可行的，但这属于高级主题。因此，我们在此不进行讨论。



### 多态分配器 ![../images/417649_2_En_3_Chapter/417649_2_En_3_Figal_HTML.gif](img/417649_2_En_3_Figal_HTML.gif) **<memory_resource>**

容器所使用的分配器是其类型的一部分。这有时会妨碍自定义分配器的使用：例如，一个 `vector<T, allocator1>` 不能用于期望接收 `vector<T>` 或 `vector<T, allocator2>` 的函数。为了解决这个设计缺陷，C++17 引入了 `std::pmr::polymorphic_allocator<T>`。

你可以用一个指向任何派生自 `std::pmr::memory_resource` 类型的对象的指针来构造一个 `polymorphic_allocator`，之后该分配器会在此 `memory_resource` 上调用虚函数。因此，分配机制是通过运行时多态而非模板实例化来确定的。

一个默认构造的 `polymorphic_allocator` 会使用从 `std::pmr::get_default_resource()` 获取的默认内存资源。这个全局默认值可以通过 `std::pmr::set_default_resource()`（以线程安全的方式）更改。默认情况下，此默认值被设置为 `std::pmr::new_delete_resource()` 的结果，后者是一个指向全局 `memory_resource` 实例的指针，该实例简单地使用 `new` 和 `delete`。

`std::pmr::null_memory_resource()` 返回一个指向第二个同样简单的全局 `memory_resource` 的指针：这个资源会对每次分配抛出 `bad_alloc()`。我们将在接下来关于单调缓冲区的章节中给出一个说明其用途的例子。

#### 类型别名

由于 `std::vector<T, std::pmr::polymorphic_allocator<T>>` 写起来相当冗长，`<vector>` 头文件为其定义了一个别名：`std::pmr::vector<T>`。对于所有容器类型、所有 `basic_string` 别名（第 6 章）以及所有 `match_result` 别名（第 6 章），都在各自的头文件中向 `std::pmr` 命名空间添加了类似的别名。

#### 单调缓冲区

一个 `std::pmr::monotonic_buffer_resource` 会从其最新的缓冲区中顺序分配内存。如果某个缓冲区耗尽，则会从一个*上游内存资源*（默认是 `std::pmr::get_default_resource()`）分配一个新的（通常几何级数更大的）缓冲区。该类型因其从不真正释放单个块而得名。它的释放函数本身什么也不做。这样，分配和释放都可以保持极快的速度。

可以向构造函数提供一个初始缓冲区。以下是可用构造函数的概览：

```
monotonic_buffer_resource([memory_resource* upstream])
monotonic_buffer_resource(std::size_t size[, memory_resource* upstream])
monotonic_buffer_resource(void* buffer, std::size_t size
[, memory_resource* upstream])
```

对于中间的构造函数，`size` 表示尚未分配的初始第一个缓冲区的最小大小。

其他成员包括 `release()`，它释放所有拥有的缓冲区，以及 `upstream_resource()`，它返回一个指向上游内存资源的指针。

### 注意

除了传递给其构造函数的任何初始缓冲区外，所有缓冲区都由 `monotonic_buffer_resource` 拥有。它会在销毁时（或调用 `release()` 时）释放这些缓冲区。因此，此内存资源的生命周期必须长于所有使用从这些缓冲区分配的内存的对象的生命周期。

其思想是使用这个 `memory_resource` 来快速分配一组对象，然后一次性丢弃它们。另一个关键用途是将动态分配转变为静态分配。一个例子可以说明这一点。假设我们在一个知道字符串长度永远不会超过几百个字符的上下文中工作。那么你可以在栈上为其分配内存，同时仍然使用熟悉的 `std::string` 类，如下所示：

![../images/417649_2_En_3_Chapter/417649_2_En_3_Figam_HTML.png](img/417649_2_En_3_Figam_HTML.png)

这避免了动态分配的开销，如果这段代码执行多次，或者用在资源特别稀缺的环境中，这种开销的差异会很明显。

还要注意，`null_memory_resource()` 被设置为上游分配器。因此，如果栈分配的缓冲区不够用，将会引发 `bad_alloc()`。这样做是可选的，并且是为了调试目的：如果使用默认的上游分配器，`monotonic_buffer_resource` 会静默地分配一个新缓冲区，这可能会抵消预期的性能优化。

### 注意

通常最好为缓冲区大小增加一些安全余量：例如，一个默认构造的 `std::string` 可能已经分配了一些内存（用于存储空字符串）。此外，`reserve()` 和类似的成员允许分配比请求更多的内存。

#### 内存池

本节讨论的 `memory_resource` 管理一组*内存池*，每个池服务于不同（最大）大小的请求。每个池由一组*块*组成，这些块又被划分为大小相等的*区块*。一旦某个池的最新块耗尽，就会从一个*上游内存资源*获取一个新的（通常几何级数更大的）块。大小超过最大区块大小的分配请求会被转发给同一个上游分配器。

所讨论的两个 `memory_resource` 是 `std::pmr::synchronized_pool_resource` 和 `unsynchronized_pool_resource`。前者是线程安全的，并针对并发使用进行了优化，而后者在单线程中使用时效率更高。

这两种类型都提供以下形式的构造函数：

```
..._pool_resource([memory_resource* upstream])
..._pool_resource(const pool_options& options[, memory_resource* upstream])
```

默认的上游 `memory_resource` 同样由 `std::pmr::get_default_resource()` 确定。另一个可选参数的类型是 `std::pmr::pool_options`，这是一个由以下两个 `size_t` 变量组成的结构体：

*   `max_blocks_per_chunk`：每个块的最大区块数。实现也可能在更少的区块时停止增长块大小，或者为不同的池使用不同的最大块大小。

*   `largest_required_pool_block`：`memory_resource` 在不从其上游分配器分配的情况下，至少应能服务的分配大小。实际使用的区块大小可能更大。

如果这两个值中的任何一个为零，或者完全省略了 `pool_options` 参数，则会使用实现特定的默认值。

其他成员包括 `release()`，它释放所有缓冲区（与析构函数相同），以及显而易见的 getter 函数 `upstream_resource()` 和 `options()`。

### 多层容器的分配器 **<scoped_allocator>**

`std::scoped_allocator_adaptor<OuterAlloc, InnerAllocs...>` 模板可以用作容器之容器的分配器类型。它由一个类型为 `OuterAlloc` 的*外部分配器*和零个或多个可能不同类型的*内部分配器*组成。可以在构造时提供对所有适配后的分配器对象的引用。如果一个容器声明使用 `scoped_allocator_adaptor` 作为其分配器类型，它会使用其外部分配器来分配其元素。如果这些元素本身是容器，它们则会使用第一个 `InnerAllocs`，依此类推。如果容器的层级多于分配器类型，则最内层的容器会使用最后一个内部分配器。

脚注 1   2   3   4   5



