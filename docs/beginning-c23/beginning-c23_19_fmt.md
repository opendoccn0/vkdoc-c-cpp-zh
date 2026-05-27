# 20. 容器与算法

标准库提供了数量庞大的类型和函数，并且随着每个新版本 C++ 标准的发布，这个数量还在不断增加。我们不可能在这本书中全面介绍标准库的全部范围和内容。要全面了解这个庞大且不断增长的库的所有可能性、细节和复杂性，我们强烈推荐 Peter Van Weert 和 Marc Gregoire 即将出版的 *C++23 标准库快速参考*。好的在线参考资料也存在，但这些资料很难让你快速了解标准库提供的每一项功能。

尽管如此，任何 C++ 的介绍如果不至少简要讨论一下*容器*和*算法*，以及将它们粘合在一起的*迭代器*，都是不完整的。用 C++ 编写的程序很少不使用这些概念。毫无疑问，对于 C++20 的 `<ranges>` 模块中的*视图*和*范围适配器*，情况很快也会如此。因此，本章的目标是为你提供这些概念的高级概述。我们将重点放在底层原理和思想以及常见用法习惯上，而不是列出和展示每一个单独的函数和功能。我们的目标不是为你提供详尽的参考；为此，我们建议你参考前面提到的参考著作。相反，我们旨在为你提供足够的知识，使你能够阅读、理解并有效地浏览此类参考资料。

在本章中，你将学习

*   除了 `std::vector<>` 和 `std::array<>` 之外，标准库还提供了哪些容器
*   所有容器类型之间的区别、它们的优缺点，以及如何在它们之间进行选择
*   如何使用迭代器遍历任何容器的元素
*   什么是标准库算法以及如何有效地使用它们
*   范围（range）和视图（view）之间的区别
*   基于范围的算法和范围适配器如何让你以更紧凑、更优雅的方式执行复杂的算法操作

## 容器

我们在第 5 章已经介绍了两种最常用的容器：`std::array<T,N>` 和 `std::vector<T>`。当然，并非所有容器都将元素存储在数组中。组织数据的方式数不胜数，每种方式都旨在让某种操作更高效。数组非常适合线性遍历元素，但不太适合快速查找特定元素。如果你要在干草堆里找一根针，线性遍历所有草秆可能不是最快的方法。如果你将数据组织成所有针都自动聚集在某个共同区域，那么检索针就会容易得多。这就是集合（set）和映射（map）的用武之地（统称为*关联容器*）。不过，在介绍它们之前，我们先更广泛地了解一下不同的*序列容器*。

### 序列容器

*序列容器*是一种按顺序、以某种线性排列、一个接一个地存储其元素的容器。元素存储的顺序完全由容器的使用者决定。`std::array<>` 和 `std::vector<>` 都是序列容器，但标准库还定义了另外三种此类容器类型。这五种序列容器中的每一种都基于不同的数据结构。在本节中，我们将依次简要介绍它们。

#### 数组

`std::array<T,N>` 和 `std::vector<T>` 都基于一个由 `T` 元素组成的内置数组，这正是你在第 5 章学到的类型。使用这些容器的优点是它们比内置数组更容易使用，并且几乎不可能被误用。

`std::array<>` 和 `std::vector<>` 之间的关键区别在于，前者基于一个*静态*大小的数组，而后者基于一个在自由存储区中分配的*动态*数组。因此，对于 `array<>`，你始终需要在编译时指定元素数量，这在一定程度上限制了该容器的可能用例。另一方面，`vector<>` 能够在你不断添加元素时动态增长其数组。它的实现方式与我们在第 18 章的 `Array<>` 模板的 `push_back()` 函数中所做的方式非常相似——只是使用了更高效的技术。

从第 5 章你已经对这两种序列容器相当熟悉了。此时我们还想补充的主要内容是如何在 `vector<>` 的中间添加或删除元素（使用 `insert()` 或 `erase()`），而不仅仅是在末尾（使用 `push_back()` 或 `pop_back()`）。不过，我们只有在介绍了迭代器之后才能做到这一点，因此我们将在本章后面讨论。

#### 列表

在所有替代数组的数据结构中，最简单的无疑是*链表*。你在本书中至少已经遇到过两次链表，第一次是在第 12 章处理 `Truckload` 类时，另一次是在第 17 章实现 `Stack<>` 模板时。如果你还记得，`Truckload` 本质上是一个 `Box` 对象的容器。在内部，它将每个单独的 `Box` 存储在一个名为 `Package` 的嵌套类对象中。除了一个 `Box` 之外，每个 `Package` 对象还包含一个指向列表中下一个 `Package` 的指针，从而将一长串微小的 `Package` 对象链接在一起。更多细节请参考第 12 章。第 17 章的 `Stack<>` 类本质上类似，只是它使用更通用的术语 `Node` 而不是 `Package` 作为其嵌套类的名称。

标准库的 `<forward_list>` 和 `<list>` 模块提供了两种以类似方式实现的容器类型：

*   `std::forward_list<T>` 将 `T` 值存储在所谓的单向链表中。术语*单向*指的是链表中的每个节点只有一个指向另一个节点（即列表中的下一个节点）的链接。这种数据结构与你的 `Truckload` 和 `Stack<>` 类型完全类似。回想一下，`Truckload` 类本可以简单地使用 `std::forward_list<std::shared_ptr<Box>>`，而创建 `Stack<T>` 模板如果使用普通的 `std::forward_list<T>` 会容易得多。
*   `std::list<T>` 将 `T` 值存储在*双向链表*中，其中每个节点不仅有一个指向列表中下一个节点的指针，还有一个指向前一个节点的指针。对于练习 12-7，你创建了一个基于类似数据结构的 `Truckload` 类。

理论上，这些链表容器相对于其他序列容器的关键优势在于，它们便于在序列中间插入和删除元素。如果你在 `vector<>` 的中间插入一个元素——如前所述，我们稍后会展示如何操作——`vector<>` 必须首先将插入点之后的所有元素向右移动一个位置。此外，如果分配的数组不够大，无法容纳更多元素，则必须分配一个更大的新数组，并将所有元素移动到其中。而对于链表，在中间插入元素几乎没有任何开销。你只需要创建一个新节点并重新连接一些下一个和/或上一个指针即可。

然而，链表的主要缺点是它们缺乏*随机访问*能力。`array<>` 和 `vector<>` 被称为*随机访问容器*，因为你可以通过给定的索引立即跳转到任何元素。这种能力通过 `array<>` 和 `vector<>` 的下标运算符 `operator[]`（当然还有它们的 `at()` 函数）暴露出来。但是对于链表，如果不先遍历包含其他元素的整个节点链，你就无法访问列表中的任何元素（对于 `forward_list<>`，你必须始终从列表的第一个节点开始——即所谓的*头节点*；对于 `list<>`，你可以从任一端开始）。如果你必须先线性遍历列表的一半才能到达中间位置，那么能够在列表中间高效插入的意义就不大了！

另一个缺点是链表通常表现出特别差的内存局部性。列表的节点往往分散在自由存储区的内存中，这使得计算机更难快速获取所有元素。因此，线性遍历链表比线性遍历 `array<>` 或 `vector<>` 要慢得多。

这些缺点的结合引出了以下观察：

**提示**

虽然链表是练习指针和动态内存编程的好素材，但在生产代码中使用它们的需求非常罕见。`vector<>` 几乎总是更好的选择。即使有时需要在中间插入或删除元素，`vector<>` 通常仍然是更高效的选择（当今的计算机非常擅长移动内存块！）。

在我们多年的 C++ 编程生涯中，从未在实际中用过链表。因此，我们在此不再进一步讨论它们。

#### 双端队列

第五个也是最后一个顺序容器是 `std::deque<>`。术语 *deque* 是 *double-ended queue*（双端队列）的缩写，发音为 /dɛk/，与单词 *deck*（如一副纸牌）的发音完全相同。它是一种混合型数据结构，具有以下优点：

*   与 `array<>` 和 `vector<>` 一样，`deque<>` 是一个*随机访问容器*，这意味着它具有常数时间的 `operator[]` 和 `at()` 操作。
*   与 `list<>` 一样，`deque<>` 允许你在序列的两端以常数时间添加元素。而 `vector<>` 仅支持在序列的尾部进行常数时间的添加（在头部插入至少需要将所有其他元素向右移动一个位置）。
*   与 `vector<>` 不同，当在序列的前端或后端添加或删除元素时，`deque<>` 的元素永远不会被移动到另一个更大的数组中。这意味着，只要你不在序列中间使用本章后面介绍的函数进行插入或删除操作，存储在容器内的元素的 `T*` 指针（以及迭代器；参见后文）将保持有效。

根据我们的经验，后一个优点主要是让 `deque<>` 在某些时候变得有用（在序列两端插入的需求出奇地少），尤其是在其他数据结构存储指向 `deque<>` 内部数据的指针的更复杂场景中。不过，在日常使用中——这占了超过 95% 的情况——你首选的顺序容器仍然应该是 `std::vector<>`。

以下示例展示了 `deque<>` 的基本用法：

```cpp
// Ex20_01.cpp - 使用 std::deque
import std;

int main()
{
    std::deque my_deque;  // deque 允许在序列两端高效插入
    my_deque.push_back(2);     
    my_deque.push_back(4);
    my_deque.push_front(1);
    my_deque[2] = 3;           // deque 是一个随机访问顺序容器
    
    std::print("my_deque 中有 {} 个元素: ", my_deque.size());
    for (int element : my_deque) // deque 与所有容器一样，是一个范围
        std::print("{} ", element);
    std::println("");
}
```

这段代码无需进一步解释。它产生以下输出：

```
my_deque 中有 3 个元素: 1 2 3
```

在 `Ex20_01` 的末尾，我们遍历了 `my_deque` 的元素，逐个打印它们。我们这样做是为了说明 `deque<>` 与任何容器一样，可以在基于范围的 `for` 循环中使用。但 `std::println()` 也可以直接打印容器（参见第 5 章）。例如，`Ex20_01` 的输出语句大致等同于以下语句：

```cpp
std::println("my_deque 中有 {} 个元素: {:n}", my_deque.size(), my_deque);
```

如第 5 章所述，`n` 格式化标志会抑制默认情况下包围格式化顺序容器的方括号。不过，与往常一样，你无法抑制标准格式化中分隔各个元素的逗号。因此，`println()` 语句的输出如下：

```
my_deque 中有 3 个元素: 1, 2, 3
```

#### 关键操作

所有标准容器——不仅仅是顺序容器——都提供一组类似的函数，具有相似的名称和行为。所有容器都有 `empty()`、`clear()` 和 `swap()` 函数，并且几乎所有容器都有 `size()` 函数（唯一的例外是 `std::forward_list<>`）。所有容器都可以使用 `==` 和 `!=` 进行比较，除了无序关联容器之外的所有容器都可以使用 `<`、`>`、`<=`、`>=` 和 `<=>` 进行比较。然而，正如我们在本章引言中所说，我们的目的不是为你提供详细完整的参考。为此，我们已经建议你参考其他资料。我们在这里想为你提供的是各种顺序容器关键区别操作的简要概述。

除了固定大小的 `std::array<>` 之外，你可以自由地在序列的前端、后端甚至中间的某个位置添加或删除任意数量的元素。下表展示了五种顺序容器——`vector<>` (**V**)、`array<>` (**A**)、`forward_list<>` (**F**)、`list<>` (**L**) 和 `deque<>` (**D**)——提供的用于插入、删除或访问其元素的一些最重要操作。如果某个方格被填充，则表示相应的容器支持该操作。

| 操作 | V | A | L | F | D | 描述 |
| --- | --- | --- | --- | --- | --- | --- |
| `push_front()`<br>`prepend_range()`<br>`pop_front()` | □ | □ | ■ | ■ | ■ | 在序列前端添加或删除元素。 |
| `push_back()`<br>`append_range()`<br>`pop_back()` | ■ | □ | ■ | □ | ■ | 在序列后端添加或删除元素。 |
| `insert()`<br>`insert_range()`<br>`erase()` | ■ | □ | ■ | ■ | ■ | 在任意位置插入或删除元素。如本章后面所述，你使用迭代器来指示插入或删除元素的位置。（注意：`forward_list<>` 对应的成员函数称为 `insert_after()`、`insert_range_after()` 和 `erase_after()`。） |
| `front()` | ■ | ■ | ■ | ■ | ■ | 返回序列中第一个元素的引用。 |
| `back()` | ■ | ■ | ■ | □ | ■ | 返回序列中最后一个元素的引用。 |
| `operator[]`<br>`at()` | ■ | ■ | □ | □ | ■ | 返回给定索引处元素的引用。 |
| `data()` | ■ | ■ | □ | □ | □ | 返回底层数组起始位置的指针。这对于传递给遗留函数或 C 库非常有用。 |

### 栈与队列

本节涵盖三个相关的类模板：`std::stack<>`、`std::queue<>` 和 `std::priority_queue<>`。它们被称为*容器适配器*，因为从技术上讲，它们本身并不是容器。相反，它们封装了五个顺序容器之一（默认情况下是 `vector<>` 或 `deque<>`），然后使用该容器来实现一组特定的、非常有限的成员函数。例如，虽然 `stack<>` 通常由 `deque<>` 支持，但这个 `deque<>` 被严格保持为 `private`。它永远不会允许你从封装的 `deque<>` 的前端添加或删除元素，也不会允许你通过索引访问其任何元素。换句话说，容器适配器采用了第 12 章介绍的数据隐藏原则，强制你仅以非常特定的方式使用封装的容器。因此，对于这些特定但常见的顺序数据使用场景，使用适配器比直接使用容器本身更安全且更不容易出错。

#### LIFO 与 FIFO 语义

`std::stack<T>` 是一个具有*后进先出*（LIFO）语义的容器——最后放入的 `T` 元素将最先被取出。你可以将其比作自助餐厅里的一摞盘子。新盘子被放在顶部，将其他盘子向下压。顾客从顶部取走盘子，也就是这摞盘子中最后放上去的那个。你已经在第 17 章中创建了自己的 `Stack<>` 模板。

`std::queue<>` 与 `stack<>` 类似，但具有*先进先出*（FIFO）语义。你可以将其比作夜店门口的队列。先于你到达的人会比你更早被允许进入（前提是你没有贿赂门卫——当然，`queue<>` 是无法贿赂的！）。

以下示例清晰地展示了这两种容器适配器之间的区别：

```cpp
// Ex20_02.cpp - Working with stacks and queues
import std;
int main()
{
    std::stack stack;
    for (int i {}; i < 10; ++i)
        stack.push(i);
    std::print("The elements coming off the top of the stack:   ");
    while (!stack.empty())
    {
        std::print("{} ", stack.top());
        stack.pop();
    }
    std::println("");

    std::queue queue;
    for (int i {}; i < 10; ++i)
        queue.push(i);
    std::print("The elements coming from the front of the queue: ");
    while (!queue.empty())
    {
        std::print("{} ", queue.front());
        queue.pop();    // pop() is a void function!
    }
    std::println("");
}
```

该程序展示了两种适配器的典型用法，首先是栈，然后是队列。尽管相同的十个元素以相同的顺序被添加到两者中，但输出结果证实它们将以相反的顺序被取出：

```
The elements coming off the top of the stack:    9 8 7 6 5 4 3 2 1 0
The elements coming from the front of the queue: 0 1 2 3 4 5 6 7 8 9
```

请注意，`pop()` 函数不返回任何元素。你必须先使用 `top()` 或 `front()` 来访问这些元素，具体取决于你使用的是哪个适配器。（毫不意外，各种序列容器的所有 `pop_front()` 和 `pop_back()` 成员也是如此。）

`std::stack<>` 和 `queue<>` 除了示例中使用的成员函数外，只提供了少数几个成员函数。两者都有常规的 `size()`、`empty()` 和 `swap()` 函数，但仅此而已。正如我们所说，这些适配器的接口是专门为一种特定用途而量身定制的，并且仅适用于该用途。

**注意**

由于缺少 `begin()` 和 `end()` 功能（见后文），栈和队列不是范围。这意味着，例如，你不能在基于范围的 `for` 循环中使用它们，也不能与本章后面讨论的任何算法一起使用。你也不能检查栈或队列中除栈的 `top()` 元素或队列的 `front()` 和 `back()` 元素之外的内容。（不过，你可以直接使用 `std::print()` 和 `format()` 函数打印容器适配器。）

**提示**

容器适配器通常用于管理代表任务的元素，这些任务需要在无法同时执行所有任务的环境中被执行。如果独立或连续的任务被调度，那么 `queue<>` 通常是最自然的数据结构。任务只需按照它们被请求的顺序执行。如果这些任务代表其他已调度或挂起任务的子任务，那么你通常希望所有子任务先完成，然后再启动或恢复它们的父任务。此时，`stack<>` 是最简单的方法（请注意，这也是 C++ 执行函数的方式——使用调用*栈*！）。

因此，FIFO 和 LIFO 对于大多数简单的任务调度应用非常有用；对于更复杂的场景，可能需要基于优先级的调度。这正是 `std::priority_queue<>` 所提供的，我们接下来将简要介绍这个容器适配器。

#### 优先队列

最后一个容器适配器是 `std::priority_queue<>`，它与 `queue<>` 一样由同一个 `<queue>` 模块定义。你可以将优先队列比作*真正*夜店的排队方式；也就是说，某些客人群体将优先于其他人进入。具有更高优先级的客人——VIP、漂亮女士，甚至是夜店老板的傻侄子——优先于那些优先级较低的客人。另一个类比是你当地超市或公交车站的排队，残疾人和孕妇可以插队。

与其他适配器类似，元素通过 `push()` 添加到 `priority_queue<>`，并通过 `pop()` 取出。要访问队列中的下一个元素，请使用 `top()`。元素从 `priority_queue<T>` 中取出的顺序由比较函数对象决定。默认情况下，使用 `std::less<T>` 函数对象（参见第 19 章）。你可以用自己的比较函数对象覆盖这个默认值。关于如何使用优先队列的更多细节，请参考标准库文档。

**注意**

在日常用语中，通常是具有*最高*优先级的元素优先。然而，在 `priority_queue<>` 中，队列的前端（或者更准确地说，`top()`）默认将是使用 `<` 比较时*最小*的元素。要使具有最高优先级的元素首先上升到 `top()`，你可以通过 `std::greater<>` 覆盖默认的比较函数对象。你可以按如下方式实例化模板来实现：`std::priority_queue<T, std::vector<T>, std::greater<>>`（第一个可选的模板类型参数决定了底层的序列容器）。

### 关联容器

C++ 标准库提供了两种*关联容器*：集合和映射。我们现在依次讨论它们。

#### 集合

*集合*是一种容器，其中每个元素最多只能出现一次。添加一个与集合中已有元素相等的第二个元素不会产生任何效果。通过一个简单的示例最容易说明这一点：

```cpp
// Ex20_03.cpp - 使用集合
import std;
int main()
{
    std::set my_set;
    // 以任意顺序插入元素 1 到 4：
    my_set.insert(1);
    my_set.insert(4);
    my_set.insert(3);
    my_set.insert(3);  // 元素 3 和 1 被添加了两次
    my_set.insert(1);
    my_set.insert(2);
    std::println("my_set 中有 {} 个元素: {:n}", my_set.size(), my_set);
    std::println("元素 1 出现了 {} 次", my_set.count(1));
    // 与所有容器一样，集合也是范围...
    int sum {};
    for (int x : my_set) sum += x; // ...因此可用于基于范围的 for 循环
    std::println("元素之和为 {}", sum);
    my_set.erase(1);   // 移除元素 1 一次
    std::println("执行 erase(1) 后，my_set 包含 {} 个元素: {:n}", my_set.size(), my_set);
    my_set.clear();    // 移除所有元素
    std::println("执行 clear() 后，my_set 包含 {} 个元素: {:n}", my_set.size(), my_set);
}
```

执行此代码将产生以下输出：

```
my_set 中有 4 个元素: 1, 2, 3, 4
元素 1 出现了 1 次
元素之和为 10
执行 erase(1) 后，my_set 包含 3 个元素: 2, 3, 4
执行 clear() 后，my_set 包含 0 个元素:
```

**注意**

如果你从 `Ex20_03` 中省略 `:n` 格式说明符，你会注意到默认情况下，格式化后的关联容器会被花括号 `{`...`}` 包围，而不是像数组和顺序容器那样使用方括号 `[`...`]`。

集合容器没有“push”或“pop”成员函数。相反，你总是通过 `insert()` 添加元素，并通过 `erase()` 移除它们。你可以按任意顺序添加任意数量的元素。但是，第二次添加相同的元素不会产生任何效果。尽管在 `Ex20_03` 中，我们将值 `1` 和 `3` 添加了两次到 `my_set`，但输出清楚地表明这两个元素在容器中只存储了一次。

你通常会使用集合容器来管理或收集无重复元素的集合。它们在高效检查是否包含某个给定元素方面也表现出色。要检查某个给定元素是否包含在集合中，你可以使用其 `contains()`、`count()` 或 `find()` 成员函数。`contains()` 返回一个布尔值；对于集合容器，`count()` 总是返回 `0` 或 `1`（参见 `Ex20_03`）；`find()` 返回一个迭代器。我们将在你全面了解迭代器之后，稍后进一步讨论 `find()`。

标准库提供了三种类型的集合容器：`std::set<>`、`std::flat_set<>` 和 `unordered_set<>`。本质上，它们都提供完全相同的功能。例如，你可以将 `Ex20_03` 中的 `std::set<>` 替换为 `std::flat_set<>` 或 `std::unordered_set<>`，该示例的运行效果基本相同。然而，在内部，它们使用截然不同的数据结构来组织数据。我们现在更详细地了解一下不同类型的集合。

**提示**

我们只讨论 `std::set<>`、`flat_set<>` 和 `unordered_set<>`。不过，标准库也提供了 `std::multiset<>`、`flat_multiset<>` 和 `unordered_multiset<>`。与集合容器不同，多重集合容器（也称为*包*或*多重集*）可以多次包含同一个元素（对于这些容器，`count()` 因此可能返回大于 `1` 的数字）。除此之外，它们与对应的集合容器共享完全相同的功能和优势（快速元素检查和检索、类似的基础数据结构等）。如果你能使用集合，那么你也能使用多重集合。

##### 有序集合

鉴于其中一种集合类型被命名为 `std::unordered_set<>`，可以推断其他类型——`std::set<>` 和 `std::flat_set<>`——的元素是*有序的*。这一点从 `Ex20_03` 中也很明显：即使你以某种任意顺序添加了元素 `1` 到 `4`，输出也证实了容器会以某种方式组织其元素，使其变得有序——这是有充分理由的。对数据进行排序使得快速查找给定元素变得容易得多。想象一下，如果字典中的所有单词都以某种任意顺序打乱，那么找到 *capricious* 的定义需要多长时间！

**提示**

通过对元素进行排序，有序集合的 `insert()`、`erase()`、`find()`、`contains()` 和 `count()` 操作具有对数时间复杂度。如果“对数”这个术语对你来说没有意义，这意味着即使对于一个相当大的集合，比如包含 1 亿个元素，这些操作也永远不会超过 26 到 27 步就能完成（log2 ≈ 26.5）。因此，需要极其庞大的元素数量，才能使对数操作变得比常数时间内完成的操作明显更慢。

默认情况下，`std::set<T>` 和 `flat_set<T>` 使用 `<` 对其元素进行排序。如果 `T` 是一个类类型，默认情况下，它必须重载运算符 `<` 或运算符 `<=>`（参见第 13 章）。我们说“默认情况下”，是因为你可以通过提供不同的比较运算符来覆盖 `set<>` 对其元素进行排序的方式。例如，你可以将 `Ex20_03` 中 `my_set` 的定义替换为以下内容：

```cpp
std::set<int, std::greater<>> my_set;
```

那么 `my_set` 的元素将按从高到低的顺序排序。`std::set<>` 类模板的第二个类型参数是可选的（默认为 `std::less<T>`）。你可以指定任何一等函数类型（参见第 19 章），其实例在被调用时比较两个 `T` 元素，如果传递给其第一个参数的元素应排在传递给第二个参数的元素之前，则返回 `true`。有序容器通常默认构造比较运算符，但如有必要，你也可以自己将其传递给 `set<>` 的构造函数。例如，如果你想使用函数指针，就需要这样做（这就是为什么在自定义关联容器时，你通常会创建一个函数对象类型）。

```cpp
std::set<int> my_set{ &myComparisionFunction };
```

###### 平面集合

C++23 向标准库添加了 `std::flat_set<>`。与 `std::unordered_set<>` 相比，`std::flat_set<>` 更是 `std::set<>` 的直接替代品，只是具有不同的时间和空间效率特性。对于那些了解数据结构的人来说：`std::set<>` 由*平衡树*（通常是*红黑树*）支持，而 `flat_set<>` 仅由一个有序的顺序容器支持。

与 `std::stack<>`、`queue<>` 和 `priority_queue<>` 一样，`std::flat_set<>` 是一个*容器适配器*，这意味着它使用底层的随机访问序列容器来存储其元素。默认情况下，此容器的类型是 `std::vector<>`，但如果你愿意，也可以像这样使用 `deque<>`：

```cpp
std::flat_set<int, std::less<>, std::deque<>> my_flat_set;
```

然而，与 `std::stack<>`、`queue<>` 和 `priority_queue<>` 不同，`std::flat_set<>` 拥有一个功能完备的容器 API，主要镜像了 `std::set<>` 的 API。例如，平面集合是范围，因此可用于基于范围的 `for` 循环和算法。

**提示**

与基于树的集合相比，平面集合消耗更少的内存，并提供更快的元素查找和迭代（这在很大程度上归功于其优越的内存局部性）。另一方面，基于树的集合在插入和删除元素方面更胜一筹，特别是当元素无法高效移动和/或元素数量增长时（对于平面集合，插入或删除元素具有线性最坏情况复杂度，而不是对数复杂度）。

然而，要确定哪种集合类型更适合你的应用程序，唯一的方法是在真实的代表性输入上测量它们的性能。但在你这样做之前，请确保这值得付出努力；毕竟，对于大多数应用程序来说，任何一种选择都能提供足够好的性能。实际上，关于是使用有序集合还是无序集合的问题也是如此，接下来将讨论这一点。

##### 无序集合

与有序集合不同，`unordered_set<>` 自然不对其元素进行排序——至少不会按对你特别有用的任何顺序排列。相反，它由*哈希表*或*哈希映射*支持。因此，`unordered_set<>` 的所有操作通常都以接近常数时间运行，使其可能比常规的 `set<>` 更快。对于大多数常见变量类型——包括所有基本类型、指针、字符串和智能指针——`unordered_set<>` 再次可以作为 `std::set<>` 或 `std::flat_set<>` 的直接替代品（当然，前提是你的代码不依赖元素的顺序）。不过，在将自定义类类型的对象存储到无序关联容器之前，你必须先定义一个*哈希函数*。关于如何操作，你可以查阅标准库参考文档。

**提示**

基准测试表明，对于许多实际数据集和操作，无序集合通常比有序集合更快（遍历所有元素除外，在这种情况下，扁平集合因显而易见的原因无可匹敌）。如前所述，确定哪种数据结构最优的唯一方法是进行测量。测量才能知晓。但在测量之前，要知道在大多数情况下，两种选择都能充分满足性能要求。因此，如果编写比较运算符比编写有效的哈希函数更容易——通常确实如此——那么你应该坚持使用有序关联容器，直到性能测量表明需要进一步优化。

## 映射

*映射*或*关联数组*容器最好理解为字典或电话簿的泛化。给定一个特定的*键*（一个单词或人名），你想要存储或快速检索关联的*值*（定义或电话号码）。映射中的键必须唯一；值则不必（字典允许同义词，电话簿原则上允许不同的人共享同一个电话号码）。

类似于 `std::set<T>`、`flat_set<T>` 和 `unordered_set<T>`，标准库提供了三种映射类型：`std::map<Key,Value>`、`flat_map<Key,Value>` 和 `unordered_map<Key,Value>`。与大多数容器模板不同，这些映射模板至少需要两个模板类型参数：一个用于确定键的类型，另一个用于确定值的类型。让我们通过一个快速示例来阐明这一点：

```
// Ex20_04.cpp - std::map 的基本使用
import std;
int main()
{
    std::map phone_book;
    phone_book["Joe"] = 202'456'1111;
    phone_book["Jill"] = 202'456'1111;
    phone_book["Francis"] = 39'06'6982;
    phone_book["Charles"] = 44'020'7930'4832;
    std::println("教皇的电话号码是 {}", phone_book["Francis"]);
    for (const auto& [name, number] : phone_book)
        std::println("{} 可以通过 {} 联系到", name, number);
}
```

这将产生以下结果（注意元素如何按键排序）：

```
教皇的电话号码是 39066982
Charles 可以通过 4402079304832 联系到
Francis 可以通过 39066982 联系到
Jill 可以通过 2024561111 联系到
Joe 可以通过 2024561111 联系到
```

在 `Ex20_04` 中，`phone_book` 被定义为一个 `map<>`，其键类型为 `std::string`，值类型为 `unsigned long long`（人们很少有负数的电话号码）。它将字符串与数字唯一关联。没有两个键可以相同。该示例也证实了值没有这样的限制；同一个电话号码可以多次插入。

你通常使用映射的方式与数组或随机访问顺序容器非常相似：通过其数组下标运算符 `[]`。只是对于映射，你不一定（必须）通过连续的整数（通常称为索引）来寻址值；相反，原则上你可以使用任何你喜欢的类型的键。

适用于 `std::set<>` 的大部分内容也适用于 `std::map<>`。两个容器都对元素进行排序；两者都由平衡树支持；两者都允许配置其比较运算符；两者都有类似的扁平和无序对应版本——`std::flat_map<>` 和 `std::unordered_map<>`（后者是教科书式的*哈希表*或*哈希映射*）；等等。我们没有必要更详细地重复这些属性及其后果。接下来，我们将重点讨论映射特有的主题。首先，我们详细说明如何遍历其元素，然后在开发一个稍大的示例时，进一步深入探讨其 `[]` 运算符有些特殊的行为。

注意

当然，也存在 `std::multimap<>`、`flat_multimap<>` 和 `unordered_multimap<>`。这三种都允许将多个值与同一个键关联。换句话说，`std::multimap<K, V>` 是 `std::map<K, std::vector<V>>` 的替代方案，但具有不同的时间和空间效率。

### 映射的元素

为了遍历其 `phone_book` 容器的元素，`Ex20_04` 使用了一种你之前未见过的语法：

```
for (const auto& [name, number] : phone_book)
    std::println("{} 可以通过 {} 联系到", name, number);
```

这种语法自 C++17 起可用。了解如何使用更熟悉的 C++11 语法来表达这个循环是很有启发性的：

```
for (const auto& element : phone_book)
    std::println("{} 可以通过 {} 联系到", element.first, element.second);
```

事实上，更富启发性的是写出 `element` 冗长的类型名称：

```
for (const std::pair& element : phone_book)
    std::println("{} 可以通过 {} 联系到", element.first, element.second);
```

这告诉你映射容器中包含的元素本质上是键值对。你在第 17 章的练习中曾简要接触过 `std::pair<>` 类型。它是一个用于建模一对值（可能类型不同）的类的基本模板。你可以通过公共成员变量 `first`（类型为 `T1`）和 `second`（类型为 `T2`）访问 `pair<T1,T2>` 中包含的两个值。

不过，显然 `auto []` 语法比通过显式使用 `first` 和 `second` 访问键和值项要简洁得多。这种语法引入了*结构化绑定声明*，或简称为*结构化绑定*。为了进一步说明，考虑以下代码片段：

```
std::pair my_pair{ false, 77.50 };    // 推导类型：std::pair
auto [my_bool, my_number] = my_pair;
```

在 C++17 之前，你总是必须以更冗长的方式编写：

```
std::pair my_pair{ false, 77.50 };
bool my_bool = my_pair.first;
double my_number = my_pair.second;
```

或者，使用 `std::tie()` 标准库函数：

```
bool my_bool;
double my_number;
std::tie(my_bool, my_number) = my_pair;
```

无论哪种方式，结构化绑定显然都更加优雅。`Ex20_04` 中的循环还表明，你可以很自然地将 `auto []` 语法与 `const` 和 `&` 结合使用。我们将在下一小节构建的稍大示例中再次使用结构化绑定。

提示

结构化绑定不仅适用于 `std::pair<>`。它们也适用于任何只有公共成员变量的其他类型（包括大多数 `struct` 类型；参见第 12 章）、C 风格数组以及特定类如 `std::array<>` 和 `std::tuple<>`（`std::tuple<>` 是 `std::pair<>` 对任意数量元素的泛化）。你甚至可以通过特化一系列模板使其适用于你自己的类类型，但这需要你自行查阅相关资料；我们在此不进行讨论。

### 统计单词数

那些微小的玩具示例就到此为止吧。让我们来看一个更有实际内容的 `std::map<>` 使用示例。`map` 的一个可能用途是统计字符串中不重复的单词。让我们基于 `Ex8_17` 的示例来看看这是如何实现的。我们将使用以下类型别名和函数原型：

```
// 类型别名
using Words = std::vector;
using WordCounts = std::map;
// 函数原型
Words extractWords(std::string_view text, std::string_view separators = " ,.!?\"\n");
WordCounts countWords(const Words& words);
void showWordCounts(const WordCounts& wordCounts);
std::size_t maxWordLength(const WordCounts& wordCounts);
```

`extractWords()` 函数是 `Ex8_17` 中同名函数的一个微小变体；因此你应该完全能够自行定义它。该函数从给定的文本中提取所有独立的单词。单词被定义为与给定分隔符不同的任意字符序列。

我们这里的主要关注点是 `countWords()` 函数。你可能已经猜到，它的工作是统计输入 `vector<>` 中每个独立单词出现的次数。为了统计所有不重复的单词，该函数使用了一个 `std::map<std::string_view, std::size_t>`。在这个映射中，单词是键，与每个键关联的值是该单词在 `words` 向量中出现的次数。因此，该函数每次遇到一个新单词时，都需要在 `map` 中插入一个新的键/值对。而当再次看到同一个单词时，其计数需要递增。这两个操作都可以用一行代码实现：

```
WordCounts countWords(const Words& words)
{
    WordCounts result;
    for (const auto& word : words)
        ++result[word];
    return result;
}
```

下面这行代码完成了所有工作：

```
++result[word];
```

要理解这一点，我们需要更好地解释映射容器的数组索引运算符 `operator[]` 的工作原理：

*   如果给定键已经关联了一个值，该运算符会简单地返回该值的左值引用。对此引用应用 `++` 运算符，就会将已存储在映射中的值递增到 `2` 或更高。

*   但如果给定键尚未关联任何值，该运算符会先在 `map` 中插入一个新的键/值对。这个新元素的值会被零初始化（如果涉及类类型的对象，则进行默认构造）。一旦新元素被插入，运算符就会返回一个指向这个零初始化值的引用。在 `countWords()` 中，我们随后立即将得到的 `size_t` 值递增为 `1`。

来自 `Ex8_18` 的 `maxWordLength()` 函数需要稍作修改，因为我们希望它使用存储在 `map` 中的单词。为简洁起见，我们稍后只输出在文本中出现超过一次的单词，因此最好在这里也忽略它们：

```
std::size_t maxWordLength(const WordCounts& wordCounts)
{
    std::size_t max{};
    for (const auto& [word, count] : wordCounts)
        if (count >= 2 && max < word.length()) max = word.length();
    return max;
}
```

最后，所有出现至少两次的单词通过 `showWordCounts()` 函数输出。

```
void showWordCounts(const WordCounts& wordCounts)
{
    const std::size_t field_width{maxWordLength(wordCounts) + 1};
    const std::size_t words_per_line{5};
    std::size_t words_in_line{}; // 当前行中的单词数
    char previous_initial{};
    for (const auto& [word, count] : wordCounts)
    {
        if (count {}} ({:2})", word, field_width, count);
        previous_initial = word[0];
    }
    std::println("");
}
```

我们使用了 `map<>` 这一事实自动确保了所有单词按字母顺序排序，这也使得我们能够轻松地按字母顺序打印它们。特别地，`showWordCounts()` 将以相同字母开头的单词分组到同一行。除此之外，`showWordCounts()` 并没有包含太多你在类似输出函数中未曾多次见过的内容。因此，我们相信可以跳过进一步的解释，直接在一个完整示例中查看其运行效果：

```
// Ex20_05.cpp - 使用映射
import std;
// 类型别名
using Words = std::vector;
using WordCounts = std::map;
// 函数原型
Words extractWords(std::string_view text, std::string_view separators = " ,.!?\"\n");
WordCounts countWords(const Words& words);
void showWordCounts(const WordCounts& wordCounts);
std::size_t maxWordLength(const WordCounts& wordCounts);

int main()
{
    std::string text;    // 要统计单词的字符串
    // 从键盘读取一个字符串
    std::println("输入一个以 * 结尾的字符串：");
    getline(std::cin, text, '*');
    Words words{ extractWords(text) };
    if (words.empty())
    {
        std::println("文本中没有单词。");
        return 0;
    }
    WordCounts wordCounts{ countWords(words) };
    showWordCounts(wordCounts);
}
// 如前所述，extractWords()、countWords()、showWordCounts()
// 和 maxWordLength() 函数的实现。
```

如果你编译并运行这个程序，一次可能的会话如下所示：

```
输入一个以 * 结尾的字符串：
Nobody expects the Spanish Inquisition! Our chief weapon is surprise! Surprise and fear. Fear and surprise. Our two weapons are fear and surprise - and ruthless efficiency! Our three weapons are fear, and surprise, and ruthless efficiency, and an almost fanatical devotion to the Pope. Our four, no, among our weapons are such elements as fear, surpr- I'll come in again.*
Our ( 4)
and ( 7)        are ( 3)
efficiency ( 2)
fear ( 4)
ruthless ( 2)
surprise ( 4)
the ( 2)
weapons ( 3)
```

## 迭代器

你首次接触迭代器的概念是在第 12 章，当时我们使用迭代器以一种优雅的方式遍历给定 `Truckload` 容器中的所有 `Box` 对象。为此，你只需向 `Truckload` 对象请求一个 `Iterator` 对象，然后就可以使用该迭代器的 `getFirstBox()` 和 `getNextBox()` 成员，在一个简单的循环中检索所有 `Box` 对象：

```
auto iterator{ my_truckload.getIterator() };
for (auto box { iterator.getFirstBox() }; box != nullptr; box = iterator.getNextBox())
{
    std::println("{}", to_string(*box));
}
```

这个迭代器概念实际上是一种经典且广泛应用的面向对象设计模式。标准库也大量使用了它，正如你将在本章中发现的那样。然而，在深入探讨之前，让我们先进一步思考一下，为什么迭代器是一种如此有吸引力的模式。

### 迭代器设计模式

迭代器允许你以高效、统一的方式遍历任何容器类对象中包含的一组元素。这种方法具有若干优势，下面将逐一讨论。

之前的 `Truckload` 示例是一个极佳的起点。如果你还记得，`Truckload` 对象内部使用（单向）链表来存储其 `Box` 对象。具体来说，`Truckload` 将每个单独的 `Box` 存储在其嵌套类 `Package` 的专用实例中。除了 `Box` 之外，每个 `Package` 对象还包含一个指向链表中下一个 `Package` 的指针。如果你忘记了，请参阅第 12 章了解更多细节。或者，更好的做法是，先不要回溯到第 12 章！我们这里的重点恰恰是，你无需了解 `Truckload` 的任何内部机制，就能遍历其所有的 `Box` 对象。作为 `Truckload` 类的使用者，你只需要学习其 `Iterator` 类简单明了的公共接口即可。

库编写者通常会为其所有容器类型定义具有类似接口的 `Iterator`。例如，标准库的所有容器都是如此，我们稍后会讨论。采用这种方法，就可以用完全相同的方式遍历不同的容器——无论是数组、链表，还是某些更复杂的数据结构。这样一来，你完全不需要知道特定容器内部是如何工作的，就能检查其元素！除此之外，这还能带来如下代码特性：

*   **易于编写和理解。**
*   **无错误且健壮。** 与在潜在复杂的数据结构中遍历指针相比，使用迭代器时出错的空间要小得多。
*   **高效。** 例如，正如本章前面所讨论的，链表数据结构的一个重要限制是，如果不先遍历某个元素之前的所有其他元素，就无法跳转到具有给定索引的任意元素。例如，在 `Truckload` 中，你只能通过从链表头部开始，沿着大量的 `next` 指针才能找到所需的 `Box`。这意味着下面这种形式的循环会特别低效：

```
    for (std::size_t i {}; i < my_truckload.getNumBoxes(); ++i)
    {
    std::println("{}", to_string(*my_truckload[i]));
    }
    ```

在这样的循环中，每次调用数组下标运算符 `[]` 都会涉及从第一个 `Package`（链表头部）开始遍历迭代器的链表，一直走到第 `i` 个 `Package`。也就是说，随着 `for` 循环的每次迭代，获取第 `i` 个 `Box` 的引用所需的时间会越来越长。而 `Iterator` 的 `getNextBox()` 函数则没有这个问题，因为它始终包含一个指向 `Package` 的指针，从而可以在常数时间内获取下一个 `Box`。

*   **灵活且可维护。** 你可以轻松更改容器的内部表示，而无需担心破坏任何遍历其元素的外部代码。例如，在本章之后，应该可以轻松地使用 `vector<>` 而不是自定义链表来重新实现 `Truckload` 类，同时为其自身及其 `Iterator` 类保留相同的公共函数。
*   **易于调试。** 你可以向迭代器的成员函数添加额外的调试语句和断言。典型的例子是边界检查。库编写者通常会有条件地添加此类检查，以便在有助于调试的低效构建配置中启用它们。如果外部代码直接操作内部指针或数组，这一切都不可能实现。

> **注意**
> 迭代器与我们在第 12 章中解释的数据隐藏概念共享许多这些优势，这并不奇怪。数据隐藏正是迭代器和其他面向对象设计模式所做的。它们将复杂性和实现细节隐藏在熟悉、易用的公共接口之后，从而对对象的用户隐藏起来。

统一迭代器的另一个明显优势是，它们有助于创建适用于任何容器类型迭代器的函数模板——这些函数可以操作任何元素范围，无论这些元素是包含在例如 `vector`、`list` 还是 `set` 中。由于所有迭代器都具有类似的接口，这些函数模板因此不再需要了解容器的内部工作原理。正是这个想法，结合一等函数（参见第 19 章），驱动了标准库算法库中的高阶函数，我们将在本章的最后部分讨论这些函数。

### 标准库容器的迭代器

标准库的所有容器类型——以及大多数第三方 C++ 库的容器类型——都提供完全类似的迭代器。无论你使用哪种容器，你都可以用相同的方式遍历它们存储的元素。你可以通过同名的函数创建新的迭代器对象，以相同的方式访问迭代器当前引用的元素，并以相同的方式前进到下一个元素。这些迭代器的公共接口与我们之前讨论的 `Truckload Iterator` 略有不同，但总体思路保持不变。

#### 创建和使用标准迭代器

为给定容器创建迭代器最常用的方法是调用其 `begin()` 成员函数。每个标准容器都提供了这个函数。示例如下：

```
std::vector letters{ 'a', 'b', 'c', 'd', 'e' };  // 推导类型：std::vector
auto my_iter{ letters.begin() };
```

对于类型为 `ContainerType` 的容器，其迭代器类型始终是 `ContainerType::iterator`，它要么是一个具体类型，要么是一个类型别名。因此，我们的 `my_iter` 变量完整定义如下：

```
std::vector::iterator my_iter{ letters.begin() };
```

可以肯定地说，容器迭代器类型是 C++11 的 `auto` 类型推导真正让我们的生活变得轻松许多的典型例子！

通过运算符重载的魔力（参见第 13 章），标准库容器提供的每个迭代器都模拟了指针的行为。例如，要访问 `my_iter` 迭代器当前引用的元素，可以应用其解引用运算符：

```
std::println("{}", *my_iter);       // a
```

由于 `begin()` 总是返回指向容器中第一个元素的迭代器，因此这条语句将简单地打印出字母 `a`。

与指针一样，解引用后的迭代器会生成对容器中实际存储元素的引用。在我们的示例中，`*my_iter` 因此会生成一个类型为 `char&` 的引用。由于这个表达式显然是一个左值引用，你也可以将其用在赋值操作的左侧，例如：

```
*my_iter = 'x';
std::println("{}", letters[0]);     // x
```

当然，迭代器能做的远不止访问容器的第一个元素。正如你从第 6 章回忆起的，指针支持算术运算符 `++`、`--`、`+`、`-`、`+=` 和 `-=`，你可以用它们从一个数组元素移动到下一个（或上一个）。使用 `vector<>` 迭代器的方式完全相同。示例如下：

```
++my_iter;                          // 将 my_iter 移动到下一个元素
std::println("{}", *my_iter);       // b
my_iter += 2;                       // 将 my_iter 向前移动两个元素
std::println("{}", *my_iter--);     // d
std::println("{}", *my_iter);       // c（迭代器在上一条语句中通过后置递减运算符被修改）
auto copy{ my_iter };               // 创建 my_iter 的副本（指向 c）
my_iter += 2;                       // 将 my_iter 向前移动两个元素
std::println("{}", *copy);          // c（副本不受移动 my_iter 的影响）
std::println("{}", *my_iter);       // e
std::println("{}", my_iter - copy); // 2
```

这段代码（你可以在 `Ex20_06` 中找到完整版本）在这一点上应该不言自明，因为所有这些都与指针操作完全类似。这甚至适用于我们示例中的最后一行，它可能比其他行稍微不那么明显。也就是说，两个 `vector<>` 迭代器相减会得到一个有符号整型值，该值反映了两个迭代器之间的距离。

> **提示**
> 迭代器还提供了一个成员访问运算符（非正式地称为箭头运算符）`->`，用于访问它们所引用元素的成员变量或函数。也就是说，假设 `string_iter` 是一个指向 `std::string` 类型元素的迭代器；那么 `string_iter->length()` 是 `(*string_iter).length()` 的简写——再次强调，这与指针的行为完全一致。本章后面我们会看到更多具体的例子。

#### 不同类型的迭代器

我们在上一小节示例中使用的迭代器是所谓的随机访问迭代器。在所有迭代器类别中，随机访问迭代器提供了最丰富的操作集。标准容器返回的所有迭代器都支持运算符 `++`、`*` 和 `->`，以及 `==` 和 `!=`。但除此之外，还存在一些差异。任何限制都可以从各种容器底层数据结构的性质中得到解释：

*   `std::forward_list<>` 的迭代器不支持 `--`、`-=` 或 `-`。原因在于迭代器没有（高效的）方式回到前一个元素。单向链表中的每个节点只有一个指向列表中下一个元素的指针。这类迭代器被称为*前向迭代器*。其他可能只支持前向迭代器的容器是无序关联容器。
*   另一方面，`std::list<>` 的迭代器确实支持 `--` 递减运算符（前置和后置递减）。在双向链表中回到前一个节点是微不足道的。然而，一次跳跃多个元素仍然无法高效完成。为了阻止这种用法，`std::list<>` 迭代器不提供例如 `+=`、`-=`、`+` 或 `--` 运算符。基于树的排序关联容器的迭代器也有同样的限制，因为遍历底层树数据结构的节点类似于遍历双向链表的节点。这类迭代器被称为*双向迭代器*——原因显而易见。
*   唯一提供 `+=`、`-=`、`+` 和 `-`，以及比较运算符 `<`、`<=`、`>`、`>=` 和 `<=>` 的迭代器是*随机访问迭代器*。所有随机访问序列容器（`std::vector<>`、`array<>` 和 `deque<>`）都提供随机访问迭代器，装饰它们的扁平关联容器（`std::flat_set<>`、`flat_multiset<>`、`flat_map<>` 和 `flat_multimap<>`）也是如此。

> **注意**
> 了解并理解这些术语，只有在查阅标准库参考文档时才变得重要，尤其是本章后面讨论的通用算法库部分。每个算法模板的参考文档都会指定它期望作为输入的迭代器类型——前向迭代器、双向迭代器或随机访问迭代器。

这三种迭代器类别形成了一个层次结构。也就是说，每个随机访问迭代器也是一个有效的双向迭代器，每个双向迭代器也是一个前向迭代器。因此，对于一个需要例如前向迭代器的算法，你当然也可以传递一个随机访问迭代器。为完整起见，你的标准库参考文档在此上下文中也可能使用术语*输入迭代器*和*输出迭代器*。这些是更理论化的概念，指的是比前向迭代器要求更少的迭代器。实际上，标准容器创建的每个迭代器始终是一个有效的输入或输出迭代器。

> **注意**
> 如前所述，`std::stack<>`、`queue<>` 和 `priority_queue<>` 容器适配器根本不提供任何迭代器——甚至不提供前向迭代器。它们的元素只能通过 `top()`、`front()` 或 `back()` 函数（视情况而定）来访问。

#### 遍历容器的元素

从第 6 章中，你已经了解了如何使用指针和指针算术遍历数组。例如，要打印数组中的所有元素，可以使用以下循环：

```
int numbers[] { 1, 2, 3, 4, 5 };
for (int* pnumber {numbers}; pnumber < numbers + std::size(numbers); ++pnumber)
{
std::print("{} ", *pnumber);
}
std::println("");
```

你可以用完全相同的方式遍历 `vector` 的所有元素：

```
std::vector numbers{ 1, 2, 3, 4, 5 };  // 推导类型：std::vector
for (auto iter {numbers.begin()}; iter < numbers.begin() + numbers.size(); ++iter)
{
std::print("{} ", *iter);
}
std::println("");
```

这个循环的问题在于它使用了两种仅限随机访问迭代器支持的操作：`<` 和 `+`。因此，如果 `numbers` 的类型是 `std::list<int>` 或 `std::set<int>`，这个循环将无法编译。以下是表达相同循环的更常规方式：

```
for (auto iter {numbers.begin()}; iter != numbers.end(); ++iter)
{
std::print("{} ", *iter);
}
```

这个新循环与我们之前使用的循环等价，只是这次它适用于任何标准容器。从概念上讲，容器的 `end()` 成员返回的迭代器指向“最后一个元素之后的位置”。一旦迭代器递增到等于容器的 `end()` 迭代器——也就是说，一旦迭代器递增到超过容器的最后一个元素——你就应该明确地中止循环。虽然解引用指向容器实际边界之外的迭代器会发生什么是未定义的，但这样做绝无好处。

> **提示**
> 在 C++ 中，你通常使用 `iter != numbers.end()` 而不是 `iter < numbers.end()`，因为前向迭代器和双向迭代器不要求支持通过 `<` 进行比较。你也通常使用 `++iter` 而不是 `iter++`，因为前置递增运算符往往更高效（回顾第 13 章，后置递增运算符通常必须在将迭代器移动到下一个元素之前创建并返回其副本）。

以下示例使用完全相同的循环来遍历 `list<>` 中包含的所有元素：

```
// Ex20_07.cpp - 遍历 list 的元素
import std;
int main()
{
std::print("输入一系列正数，以 -1 结束：");
std::list numbers;
while (true)
{
signed number{-1};
std::cin >> number;
if (number == -1) break;
numbers.push_back(static_cast(number));
}
std::print("你输入了以下数字：");
for (auto iter {numbers.begin()}; iter != numbers.end(); ++iter)
{
std::print("{} ", *iter);
}
std::println("");
}
```

一次可能的会话可能如下所示：

```
输入一系列正数，以 -1 结束：4 8 15 16 23 42 -1
你输入了以下数字：4 8 15 16 23 42
```

当然，每个容器本身也是一个范围，范围可以用于基于范围的 `for` 循环（参见第 5 章）。例如，`Ex20_07` 中的 `for` 循环可以替换为以下更简单的基于范围的 `for` 循环：

```
for (auto number : numbers)
{
std::print("{} ", number);
}
```

> **提示**
> 要遍历容器中的所有元素，始终使用基于范围的 `for` 循环。只有在循环体内明确需要访问迭代器以进行更高级处理，或者只想遍历容器元素的子范围时，才应使用更冗长且复杂的基于迭代器的循环。

我们将在后面看到循环体需要访问迭代器的示例。

# 迭代器与容器操作

## 常量迭代器

到目前为止，我们使用的所有迭代器都是*可变*（或*非常量*）迭代器。你可以通过解引用可变迭代器，或者对于类类型的元素，通过其成员访问运算符 `->` 来修改该迭代器引用的元素。示例如下：

```
// Ex20_08.cpp - 通过可变迭代器修改元素
import std;
import box; // 来自 Ex11_04
int main()
{
std::vector boxes{ Box{ 1.0, 2.0, 3.0 } }; // 包含 1 个 Box 的 std::vector
auto iter{ boxes.begin() };
std::println("{} ", iter->volume());       // 6 == 1.0 * 2.0 * 3.0
*iter = Box{ 2.0, 3.0, 4.0 };
std::println("{} ", iter->volume());       // 24 == 2.0 * 3.0 * 4.0
iter->setHeight(7.0);
std::println("{} ", iter->volume());       // 42 == 2.0 * 3.0 * 7.0
}
```

这个例子并没有什么新奇或令人惊讶的地方。我们想指出的重点是，除了类型为 `ContainerType::iterator` 的可变迭代器（见前文）之外，每个容器还提供了类型为 `ContainerType::const_iterator` 的*常量迭代器*。解引用常量迭代器会得到对常量元素的引用（在我们的示例中是 `const Box&`），并且其 `->` 运算符只允许你以 `const` 方式访问成员变量或调用 `const` 成员函数。

通常有两种方法可以获得常量迭代器：

*   调用 `cbegin()` 或 `cend()` 而不是 `begin()` 或 `end()`。这些成员函数名称中的 `c` 代表 `const`。你可以尝试在 `Ex20_08` 中将 `begin()` 改为 `cbegin()` 来测试这一点。

*   在 `const` 容器上调用 `begin()` 或 `end()`。如果容器是 `const` 的，这些函数会返回常量迭代器；只有当容器本身是可变的时，结果才会是可变迭代器。（你在第 12 章中看到了如何通过函数重载实现这种效果，即定义一个函数的 `const` 重载和一个非 `const` 重载。）你也可以通过在 `Ex20_08` 中 `boxes` 的 `vector<>` 声明前添加关键字 `const` 来尝试这一点。

如果你通过这两种方式之一将 `Ex20_08` 中的 `iter` 变为常量迭代器，那么包含语句 `*iter = Box{ 2.0, 3.0, 4.0 };` 和 `iter->setHeight(7.0);` 的行将无法编译。通过常量迭代器修改元素是不可能的。

> **提示**
>
> 就像在变量声明中尽可能添加 `const` 是一种良好实践一样，你也应该在适用的情况下使用常量迭代器。这可以防止你或任何其他人在不希望或不应修改元素的上下文中意外修改元素。

例如，`Ex20_07` 中的 `for` 循环只是打印容器中的所有元素。这显然不应该修改这些元素。因此，你可以像这样编写循环：

```
for (auto iter{ numbers.cbegin() }; iter != numbers.cend(); ++iter)
{
std::print("{} ", *iter);
}
```

> **注意**
>
> 集合和映射容器*仅*提供常量迭代器。对于这些类型，`begin()` 和 `end()` 始终返回常量迭代器，即使在非常量容器上调用也是如此。与往常一样，这些限制很容易通过这些容器的性质来解释。例如，`std::set<>` 会对其元素进行排序。如果你允许用户通过迭代器在遍历过程中修改此类元素的值，那么维护这种排序不变性显然变得不可行。这也是映射容器的迭代器指向 `std::pair<const Key, Value>` 元素的原因；一旦插入到映射中，你就不应该再修改键了。

## 在序列容器中插入和删除元素

在第 5 章中，我们介绍了 `push_back()` 和 `pop_back()`——这两个函数分别用于向大多数序列容器添加元素和从中移除元素。它们只有一个限制：这些函数只允许你操作序列的最后一个元素。在本章前面，你还看到了 `push_front()` 的实际应用，这是一个类似的函数，某些序列容器用它来向序列的开头添加元素。这固然很好，但如果你需要在序列中间插入或删除元素呢？难道这不应该也是可行的吗？

答案是：你可以在任何位置插入和删除元素！既然你已经了解了迭代器，我们终于可以向你展示如何操作了。也就是说，要指定插入位置或要删除的元素，你需要提供迭代器。除了 `std::array<>` 之外，所有序列容器都提供了各种 `insert()` 和 `erase()` 函数，它们接受迭代器或迭代器范围来实现这一目的。

我们先从一个简单的例子开始，向一个向量的开头添加单个元素：

```
std::vector numbers{ 2, 4, 5 };     // 推导类型：std::vector
numbers.insert(numbers.begin(), 1); // 向序列开头添加单个元素
std::println("{}", numbers);        // [1, 2, 4, 5]
```

你作为 `insert()` 的第二个参数提供的元素会被插入到*紧靠*第一个参数所指定迭代器位置*之前*。因此，这段代码的输出是 `[1, 2, 4, 5]`。

当然，你可以在任何想要的位置 `insert()` 新元素。例如，以下代码将数字 `3` 添加到 `numbers` 序列的正中间：

```
numbers.insert(numbers.begin() + numbers.size() / 2, 3); // 在中间添加
std::println("{}", numbers);                             // [1, 2, 3, 4, 5]
```

此外，`insert()` 函数还有几个重载版本，允许你一次添加多个元素。过去，这些重载的一个常见用途是将一个 `vector<>` 追加到另一个：

```
std::vector more_numbers{ 6, 7, 8 };
numbers.insert(numbers.end(), more_numbers.begin(), more_numbers.end());
std::println("{}", numbers);   // [1, 2, 3, 4, 5, 6, 7, 8]
```

与所有 `insert()` 的重载一样，第一个参数再次指示新元素将被添加到的位置*紧靠之后*。在这个例子中，我们选择了 `end()` 迭代器，这意味着我们在当前序列的“末尾之后”位置之前插入——换句话说，也就是在最后一个元素之后。传递给函数第二和第三参数的两个迭代器指示了要插入的元素范围。在我们的示例中，这个范围对应整个 `more_numbers` 序列。

> **注意**
>
> 在标准 C++ 中，元素范围使用半开区间表示。在第 7 章中，你看到 `std::string` 的许多成员函数接受通过 `std::size_t` 索引指定的半开字符区间。诸如 `insert()` 和 `erase()` 之类的容器成员同样使用通过迭代器对表示的半开区间。如果你提供两个迭代器 `from` 和 `to`，那么该范围包含半开区间 [`from`, `to`) 中的所有元素。也就是说，该范围包含 `from` 迭代器指向的元素，但不包含 `to` 迭代器指向的元素。这也意味着你可以安全地将 `end()` 迭代器用作 `to` 迭代器——这很幸运，因为这些“末尾之后”的迭代器不指向任何元素，因此永远不应被解引用。实际上，`<algorithm>` 和 `<numeric>` 模块（本章稍后讨论）中几乎所有算法模板都有接受半开迭代器范围的重载。

尽管使用迭代器对很有趣（其实并不有趣……），但 C++23 引入了诸如 `insert_range()` 和 `append_range()` 之类的函数，它们更适合将范围插入到现有容器中。我们可以用正在进行的示例轻松说明这一点：

```
std::vector some_more{ 9, 10 };
// numbers.insert(numbers.end(), some_more.begin(), some_more.end()); // 繁琐
// numbers.insert_range(numbers.end(), some_more);  // 更简洁
numbers.append_range(some_more);                    // 最简洁
```

与 `insert()` 相反的操作称为 `erase()`。以下语句序列逐一删除了我们之前使用 `insert()` 和 `append_range()` 添加的相同元素：

```
numbers.erase(numbers.end() - 5, numbers.end());     // 删除最后 5 个元素
numbers.erase(numbers.begin() + numbers.size() / 2); // 删除中间元素
numbers.erase(numbers.begin());                      // 删除第一个元素
std::println("{}", numbers);   // [2, 4, 5]
```

带有两个参数的 `erase()` 重载删除一个元素范围；带有一个参数的重载仅删除单个元素（请记住这个区别；本章后面还会再次提到它！）。

我们在本节中使用的示例的完整源代码可以在 `Ex20_09` 中找到。

> **注意**
>
> 大多数容器都提供类似的 `insert()` 和 `erase()` 函数（唯一的例外是 `std::array<>`）。当然，集合和映射容器不允许你指定在*何处* `insert()` 元素（只有序列容器可以），但它们确实允许你 `erase()` 与迭代器或迭代器范围对应的元素。更多详细信息，请查阅你的标准库参考文档。

## 在迭代过程中修改容器

在前几节中，我们展示了如何遍历容器中的元素，以及如何执行 `insert()` 和 `erase()` 操作。接下来一个合乎逻辑的问题是：如果你在遍历容器的*同时*执行 `insert()` 或 `erase()` 操作，会发生什么？

除非另有说明（详情请查阅标准库参考文档），对容器的任何修改都会导致该容器所有已创建的迭代器*失效*。任何对失效迭代器的进一步使用都会导致未定义行为，这可能会引发从不可预测的结果到程序崩溃等各种问题。考虑以下函数模板（回顾第 10 章，使用 `auto&` 占位符作为参数类型使其成为简写函数模板定义）：

```
void removeEvenNumbers(auto& numbers)
{
auto from{ numbers.begin() }, to{ numbers.end() };
for (auto iter {from}; iter != to; ++iter)           /* 错误！！ */
{
if (*iter % 2 == 0)
numbers.erase(iter);
}
}
```

其意图是编写一个模板，从各种类型的容器中移除所有偶数——无论是 `vector<int>`、`deque<unsigned>`、`list<long>`、`set<short>` 还是 `unordered_set<unsigned>`。

问题在于，这个模板包含两个严重但相当常见的错误，这两个错误都是由循环体中的 `erase()` 触发的。一旦你修改了序列（例如通过 `erase()`），通常应该停止使用任何现有的迭代器。然而 `removeEvenNumbers()` 中的循环忽略了这一点。相反，即使在调用了 `erase()` 之后，它仍然继续使用 `to` 和 `iter` 这两个迭代器。执行这段代码会发生什么无法预料，但几乎可以肯定不会是所期望的结果。

更具体地说，一旦你第一次调用 `erase()`，`to` 迭代器就不再指向“最后一个元素的下一个位置”，而是（至少在原则上）指向“最后一个元素的后两个位置”。这意味着你的循环很可能会解引用实际的 `end()` 迭代器，从而带来灾难性后果。你可以通过在每次 `for` 循环迭代后请求一个新的 `end()` 迭代器来轻松解决这个问题，如下所示：

```
for (auto iter {numbers.begin()}; iter != numbers.end(); ++iter)  /* 仍然错误！！ */
{
if (*iter % 2 == 0)
numbers.erase(iter);
}
```

不过，这个新循环仍然大错特错，因为它在调用 `erase()` 后继续使用 `iter` 迭代器。这通常也会导致灾难性后果。例如，对于链表，`erase()` 很可能会释放 `iter` 所指向的节点，这意味着接下来的 `++iter` 操作将变得高度不可预测。对于 `std::set()`，`erase()` 甚至可能重新调整整个树结构，以便将元素重新有序排列。任何进一步的迭代也会变得风险重重。

这是否意味着，如果不每次都从 `begin()` 重新开始，就无法从容器中移除多个单独的元素？幸运的是，并非如此，因为那样做效率会特别低下。这仅仅意味着你必须遵循以下模式：

```
void removeEvenNumbers(auto& numbers)    /* 正确！ */
{
for (auto iter {numbers.begin()}; iter != numbers.end(); )
{
if (*iter % 2 == 0)
iter = numbers.erase(iter);
else
++iter;
}
}
```

大多数 `erase()` 和 `insert()` 函数会返回一个迭代器，你可以用它来继续迭代。这个迭代器将指向刚刚插入或删除的元素之后的一个元素（如果删除的是容器中的最后一个元素，则等于 `end()`）。

> **警告**
>
> 不要偏离我们刚刚列出的标准模式。例如，`erase()` 或 `insert()` 返回的迭代器本身不应再递增，这就是为什么我们将 `for` 循环经典的 `++iter` 语句移到了循环体中的 `else` 分支！

> **提示**
>
> 这种模式相对容易出错，并且对于序列容器来说效率甚至相当低下。在本章后面，我们将介绍经典的 *remove-erase* 惯用法以及较新的 `erase()` 和 `erase_if()` 非成员函数，在可能的情况下，你应该优先使用它们，而不是这种容易出错的循环。然而，在遍历序列的同时插入元素时，你仍然需要自己显式地编写这种形式的循环。

以下示例对我们刚刚开发的 `removeEvenNumbers()` 模板进行了测试。尽管这里使用的是 `vector<int>` 容器，但我们也可以使用前面提到的任何类型：

```
// Ex20_10.cpp
// 在遍历容器的同时移除所有满足特定条件的元素
import std;
std::vector fillVector_1toN(int N); // 用 1, 2, ..., N 填充一个向量
void removeEvenNumbers(auto& numbers);
int main()
{
const int num_numbers{15};
auto numbers{ fillVector_1toN(num_numbers) };
std::println("原始数字集合: {:n}", numbers);
removeEvenNumbers(numbers);
std::println("保留的数字: {:n}", numbers);
}
std::vector fillVector_1toN(int N)
{
std::vector numbers;
for (int i {1}; i <= N; ++i)
numbers.push_back(i);
return numbers;
}
```

以下是该程序的输出结果。

```
原始数字集合: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15
保留的数字: 1, 3, 5, 7, 9, 11, 13, 15
```

## 数组的迭代

### 数组的迭代器

迭代器的行为类似于指针——事实上，任何指针也都是有效的迭代器。更准确地说，任何原始指针都可以充当随机访问迭代器。这一观察结果使得我们将在下一节讨论的通用算法模板能够同时对数组和容器进行迭代。实际上，在任何原本会使用迭代器的场景中，都可以使用数组指针。回想一下 `Ex20_09` 中的以下语句：

```cpp
std::vector more_numbers{ 6, 7, 8 };
numbers.insert(numbers.end(), more_numbers.begin(), more_numbers.end());
```

现在假设 `more_numbers` 变量被定义为一个内置数组。那么，追加这些数字的一种方法是利用数组-指针对偶性，结合指针算术和 `std::size()` 函数，如第 5 章所述：

```cpp
int more_numbers[] { 6, 7, 8 };
numbers.insert(numbers.end(), more_numbers, more_numbers + std::size(more_numbers));
```

虽然这种方法完全可行，但还有一种更简洁、更统一的方式。为此，你可以使用 `std::begin()` 和 `std::end()` 非成员函数模板：

```cpp
int more_numbers[] { 6, 7, 8 };
numbers.insert(numbers.end(), std::begin(more_numbers), std::end(more_numbers));
```

这些函数模板不仅适用于数组，也适用于任何容器：

```cpp
std::vector more_numbers{ 6, 7, 8 };
numbers.insert(std::end(numbers), std::begin(more_numbers), std::end(more_numbers));
```

当与容器一起使用时，由于 C++ 中非成员函数的名称解析方式，你甚至不必显式指定 `std::` 命名空间：

```cpp
std::vector more_numbers{ 6, 7, 8 };
numbers.insert(end(numbers), begin(more_numbers), end(more_numbers));
```

毫不奇怪，也存在 `cbegin()` 和 `cend()` 非成员函数，它们可以为数组或容器创建相应的 `const` 迭代器：

```cpp
std::vector more_numbers{ 6, 7, 8 };
int even_more_numbers[]{ 9, 10 };
numbers.insert(end(numbers), cbegin(more_numbers), cend(more_numbers));
numbers.insert(end(numbers), std::cbegin(even_more_numbers), std::cend(even_more_numbers));
```

这种语法的简洁性和统一性使其成为我们在本章剩余部分指定范围的首选方式。当然，为容器使用 `begin()` 和 `end()` 成员函数也完全没有问题。

> **提示**
>
> C++23 的 `numbers.append_range(even_more_numbers)` 也适用于 C 风格数组（具有已知边界），并且在这里甚至更好，因为它完全隐藏了所有迭代器对的操作。

## 算法

标准库的通用算法结合了本书前面探讨的各种概念的优势，例如函数模板（第 10 章）、一等函数和高阶函数（第 19 章）以及迭代器（本章前面部分）。你会发现，当这些算法与 C++11 的 lambda 表达式（第 19 章）结合使用时，它们特别强大且富有表现力。

> **注意**
>
> 标准库的 `<algorithm>` 和 `<numeric>` 模块总共提供了超过 100 种算法，远非我们在此能够涵盖。我们将重点介绍最常用的算法（在本章及章末练习中），以及许多算法中反复出现的常见模式。一旦掌握了这些，处理其他算法几乎总是类似的。我们建议你之后浏览一下标准库参考文档，以了解有哪些可用的算法。

在本节中，我们首先介绍传统的基于迭代器对的算法。从 C++20 开始，我们预计这些算法将逐渐被淘汰，并被我们在本章最后一节介绍的功能等效的基于范围的算法所取代。不过，基于迭代器的算法在未来一段时间内仍将在遗留代码中普遍存在。

### 第一个示例

第 19 章中定义的一些高阶函数已经接近某些标准算法。还记得 `findOptimum()` 模板吗？它看起来如下：

```cpp
template <typename T, typename Comparison>
const T* findOptimum(const std::vector<T>& values, Comparison compare)
{
    if (values.empty()) return nullptr;
    const T* optimum{ &values[0] };
    for (std::size_t i {1}; i < values.size(); ++i)
    {
        if (compare(values[i], *optimum))
        {
            optimum = &values[i];
        }
    }
    return optimum;
}
```

虽然已经相当通用，但这个模板仍然有两个不幸的限制：
*   它仅适用于存储在 `vector<>` 类型容器中的元素。
*   它仅在你想要考虑给定集合的所有元素时有效。如果不先将元素全部复制到一个新容器中，就无法只考虑这些元素的子集。

你可以通过使用迭代器进一步泛化模板来轻松解决这两个缺点：

```cpp
template <typename Iterator, typename Comparison>
Iterator findOptimum(Iterator begin, Iterator end, Comparison compare)
{
    if (begin == end) return end;
    Iterator optimum{ begin };
    for (Iterator iter{ ++begin }; iter != end; ++iter)
    {
        if (compare(*iter, *optimum))
        {
            optimum = iter;
        }
    }
    return optimum;
}
```

这个新版本没有上述两个问题：
*   迭代器可用于遍历所有容器和数组类型的元素。
*   新模板通过仅传递完整 `begin()`, `end()` 迭代器范围的一部分，即可轻松处理子范围。

`<algorithms>` 模块提供了一个完全相同的算法。只是它不叫 `findOptimum()`，而是 `std::max_element()`。既然有 `max_element()`，当然也有 `min_element()`。让我们通过调整上一章的一些示例来看看它们的作用：

```cpp
// Ex20_11.cpp - 你的第一个算法：std::min_element() 和 max_element()
import std;

int main()
{
    std::vector numbers{ 91, 18, 92, 22, 13, 43 };

    std::println("最小元素: {}", *std::min_element(begin(numbers), end(numbers)));
    std::println("最大元素: {}", *std::max_element(begin(numbers), end(numbers)));

    int number_to_search_for {};
    std::print("请输入一个数字: ");
    std::cin >> number_to_search_for;

    auto nearer { [=](int x, int y) {
        return std::abs(x - number_to_search_for) < std::abs(y - number_to_search_for);
    }};

    std::println("最接近 {} 的数字是 {}",
        number_to_search_for, *std::min_element(begin(numbers), end(numbers), nearer));
    std::println("离 {} 最远的数字是 {}",
        number_to_search_for, *std::max_element(begin(numbers), end(numbers), nearer));
}
```

从这个例子中首先注意到的是，对于 `min_element()` 和 `max_element()`，比较回调函数是可选的。两者都提供了一个没有第三个参数的重载——这两个重载都使用小于运算符 `<` 来比较元素。除此之外，这些标准算法完全按照你的预期工作：

```
最小元素: 13
最大元素: 92
请输入一个数字: 42
最接近 42 的数字是 43
离 42 最远的数字是 92
```

> **提示**
>
> `<algorithm>` 模块还提供了 `std::minmax_element()`，你可以使用它一次性获取给定范围内的最小和最大元素。该算法返回一个 `pair<>` 迭代器，具有预期的语义。因此，你可以将 `Ex20_11` 中的最后两条语句替换为：
>
> ```cpp
> const auto [nearest, furthest] {
>     std::minmax_element(begin(numbers), end(numbers), nearer) };
> std::println("最接近 {} 的数字是 {}", number_to_search_for, *nearest);
> std::println("离 {} 最远的数字是 {}", number_to_search_for,
>     *furthest);
> ```
>
> 关于 `pair<>` 模板和 `auto []` 语法的介绍，请参考本章前面的内容。

### 查找元素

标准库提供了多种算法用于在元素范围内搜索元素。在上一小节中，我们介绍了 `min_element()`、`max_element()` 和 `minmax_element()`。你可能最常使用的两个相关算法是 `std::find()` 和 `find_if()`。第一个算法 `std::find()` 用于在范围内搜索等于给定值的元素（它使用 `==` 运算符比较值）。第二个算法 `find_if()` 则期望一个一等回调函数作为参数。它使用这个回调函数来确定任何给定元素是否满足所需特征。

为了尝试它们，让我们回到一个老朋友：`Box` 类。因为 `std::find()` 需要比较两个 `Box` 对象，你需要一个重载了 `operator==()` 的 `Box` 变体。例如，来自 `Ex13_03` 的 `box` 模块就完全适用：

```cpp
// Ex20_12.cpp – 查找盒子。
import std;
import box;      // 来自 Ex13_03

int main()
{
    std::vector boxes{ Box{1,2,3}, Box{5,2,3}, Box{9,2,1}, Box{3,2,1} };

    // 定义一个 lambda 函数对象来打印 find() 或 find_if() 的结果：
    auto print_result = [&boxes] (auto result)
    {
        if (result == end(boxes))
            std::println("未找到盒子。");
        else
            std::println("在位置 {} 找到匹配的盒子", result - begin(boxes));
    };

    // 查找一个精确的盒子
    Box box_to_find{ 3,2,1 };
    auto result{ std::find(begin(boxes), end(boxes), box_to_find) };
    print_result(result);

    // 查找体积大于 box_to_find 的盒子
    const auto required_volume{ box_to_find.volume() };
    result = std::find_if(begin(boxes), end(boxes),
        required_volume { return box > required_volume; });
    print_result(result);
}
```

输出如下：

```
在位置 3 找到匹配的盒子
在位置 1 找到匹配的盒子
```

`find()` 和 `find_if()` 都会返回一个指向找到元素的迭代器，如果未找到符合搜索条件的元素，则返回范围的结束迭代器。

> **注意**
>
> 如果未找到元素，返回的是待搜索范围的结束迭代器，而不是容器的结束迭代器。尽管在许多情况下这两者是相同的（在 `Ex20_12` 中就是如此），但这并非总是成立。

标准库提供了几种变体。以下列表展示了其中一部分。更多详细信息请查阅标准库参考文档。
*   `find_if_not()` 与 `find_if()` 类似，不同之处在于它搜索第一个使给定回调函数返回 `false`（而非 `true`）的元素。
*   `find_first_of()` 在一个元素范围内搜索第一个与另一个给定范围中任何元素匹配的元素。
*   `adjacent_find()` 搜索两个相等或满足给定谓词的连续元素。
*   `search()` / `find_end()` 在一个元素范围内搜索另一个元素范围。前者返回第一个匹配项，而后者返回最后一个匹配项。
*   `binary_search()` 检查给定元素是否存在于已排序的范围内。通过利用输入范围中元素已排序的事实，它可以比 `find()` 更快地找到所需元素。元素比较使用 `<` 运算符或用户提供的比较回调函数。

> **注意**
>
> 在本章前面，我们解释了 set 和 map 容器本身非常擅长查找元素。因为它们了解其数据的内部结构，所以它们查找元素的速度比任何通用算法都要快得多。因此，这些容器提供了一个 `find()` 成员函数，你应该始终使用它，而不是通用的 `std::find()` 算法。通常，只要容器提供了功能上等同于算法的成员函数，你就应该始终使用前者。

### 处理多个输出值

`find()`、`find_if()`、`find_if_not()`——这三个算法都搜索满足特定条件的第一个元素。但如果你想要找到所有满足条件的元素呢？如果你浏览标准库提供的所有算法，你会发现没有一个像 `find_all()` 这样命名的算法。幸运的是，至少有三种算法可以让你获取给定范围内满足给定条件的所有元素：

*   `std::remove_if()` 可用于移除所有不满足条件的元素。我们将在下一小节讨论此算法。
*   `std::partition()` 重新排列范围内的元素，使得满足回调条件的元素被移到范围的前部，而不满足条件的元素被移到后部。我们将在后面的练习中留给你尝试这个选项。
*   `std::copy_if()` 可用于将所有需要的元素复制到第二个输出范围。

```cpp
// Ex20_13.cpp - 提取所有奇数。
import std;
std::set fillSet_1toN(int N);   // 用 1, 2, ..., N 填充一个集合
int main()
{
    const int num_numbers{20};
    const auto numbers{ fillSet_1toN(num_numbers) };
    std::vector odd_numbers( numbers.size() ); // 注意：不是 { numbers.size() }!
    auto end_odd_numbers{ std::copy_if(begin(numbers), end(numbers), begin(odd_numbers),
    [](int n) { return n % 2 == 1; }) };
    odd_numbers.erase(end_odd_numbers, end(odd_numbers));
    std::println("奇数是: {:n}", odd_numbers);
}
```

`fillSet_1toN()` 函数类似于 `Ex20_10` 中的 `fillVector_1toN()` 函数。现在编写这个应该已经是常规操作了。

让我们转而关注程序中重要的三行代码：那些将所有奇数从 `numbers` 复制到 `odd_numbers` 的代码。`std::copy_if()` 的前两个参数是输入迭代器。它们确定了可能需要被复制的元素范围。第四个参数中的回调函数则决定了哪些元素被实际复制。然而，这里特别值得注意的是 `copy_if()` 的第三个参数。这是你遇到的第一个输出迭代器的例子——一个决定算法将其输出写入何处的迭代器。其工作原理最好通过一些代码来解释。在将所有函数调用（包括 lambda 表达式的调用）内联之后，`Ex20_13` 中的 `copy_if()` 语句执行如下：

```cpp
auto output_iter{ begin(odd_numbers) };
for (auto input_iter{ begin(numbers) }; input_iter != end(numbers); ++input_iter)
    if (*input_iter % 2 == 1)
        *output_iter++ = *input_iter;     // <-- 输出迭代器的工作原理
// return output_iter;
auto end_odd_numbers = output_iter;
```

算法需要输出的每个元素都会被赋值给输出迭代器当前指向的位置。请记住，解引用迭代器会得到一个（左值）引用。在我们的例子中，这意味着表达式 `*output_iter` 的类型是 `int&`。每次赋值后，输出迭代器都会递增，为接收下一个输出做好准备。

如果使用普通的输出迭代器，至关重要的是目标范围——即 `Ex20_13` 中的 `vector<> odd_numbers`——必须足够大，以容纳算法将输出的所有元素。由于你并不总能预先知道会有多少个元素，因此可能被迫分配一个比实际需求更大的内存缓冲区。这正是你在 `Ex20_13` 中看到的情况：`odd_numbers` 使用一个包含 `numbers.size()` 个元素（全部为零）的动态数组进行初始化。由于这个数组足够大，可以容纳所有数字，因此它绝对足够大，可以容纳所有奇数。但结果证明，它的大小是实际需求的两倍。为此，`std::copy_if()` 算法会返回一个指向输出范围中最后一个被复制元素之后位置的迭代器。你可以使用这个迭代器从目标容器中擦除所有多余的元素，就像 `Ex20_13` 中所做的那样。

注意

切记不要忘记 `erase()` 调用的第二个参数！它必须是容器的结束迭代器。如果你忘记了这个第二个参数，`erase()` 将只会擦除作为第一个参数传入的迭代器所指向的单个元素。（换句话说，在 `Ex20_13` 中，这样只会从 `odd_numbers` 中擦除一个原始的零元素！）

许多算法都以类似于 `std::copy_if()` 的方式将输出复制或移动到目标范围（例如 `std::copy()`、`move()`、`replace_copy()`、`replace_copy_if()`、`remove_copy()`——这样的列表还有很多……）。对于所有这些算法，原则上你都可以使用相同的模式：保守地分配一个过大的目标范围，然后使用算法返回的迭代器将其缩小到合适的大小。

然而，这种模式虽然有时仍然有用，但显然笨拙、冗长且容易出错。幸运的是，有一种更好的方法。对于 `Ex20_13`，你可以改用以下两条语句（参见 `Ex20_13A`）：

```cpp
std::vector odd_numbers;
std::copy_if(begin(numbers), end(numbers), back_inserter(odd_numbers),
    [](int n) { return n % 2 == 1; });
```

使用这种技术，无需过度分配，因此之后也无需调用 `erase()` 来删除任何冗余元素。相反，你通过 `std::back_inserter()` 函数创建一个特殊的“伪”迭代器。在我们的示例中，`copy_if()` 通过这个特殊输出迭代器赋值的每个元素，都会被有效地转发给 `odd_numbers` 的 `push_back()` 函数——也就是你在创建迭代器时传递给 `back_inserter()` 的那个容器。最终结果是一样的——所有奇数都被添加到 `odd_numbers` 中——但这次你用了更少的代码，更重要的是，代码更加清晰，并且出错的空间也大大减少。

提示

`<iterator>` 模块定义了 `back_inserter()`、`front_inserter()` 和 `inserter()` 函数，这些函数创建“伪”输出迭代器，当对这些迭代器解引用后赋值时，它们会分别转发给 `push_back()`、`push_front()` 和 `insert()`。当算法需要将值输出到容器时，请使用这些函数。

### 移除-擦除惯用法

通常你需要从容器中删除所有满足特定条件的元素。在本章前面的 `Ex20_10` 的 `removeEvenNumbers()` 函数中，我们向你展示了如何使用一个相当复杂的 `for` 循环来实现这一点，该循环遍历容器的所有元素，检查元素是否满足条件，如果满足，则调用容器的 `erase()` 来移除该元素。然而，以这种方式实现可能既低效又容易出错。以 `vector<>` 为例。如果你从 `vector<>` 的中间移除一个元素，所有后续元素都需要向下移动以填补被移除元素的空缺。这是非常低效的（它表现出二次复杂度）。此外，当你在遍历容器时从容器中移除元素时，需要格外小心地正确处理迭代器，如前所述。这很容易出错。因此，`移除-擦除惯用法`以及下一小节讨论的更高级的辅助函数，是从容器中移除元素更有效的方法。

顾名思义，`移除-擦除惯用法`通常涉及调用 `remove()` 或 `remove_if()` 算法，然后调用容器的 `erase()` 成员函数。

注意

像 `remove()` 和 `remove_if()` 这样的算法实际上并不会从容器中移除任何元素。它们不能这样做，因为它们只能访问迭代器。由于无法访问容器或其成员函数，算法不可能调用 `erase()` 来擦除任何元素。相反，这些算法通过将所有需要保留的元素移动到输入范围的前部来运作。

当你将 `remove()` 和 `remove_if()` 等算法应用于序列容器的整个范围时，所有应该被擦除的元素都会聚集到序列的尾部。为此，`remove()` 和 `remove_if()` 会返回一个指向第一个应被擦除元素的迭代器。你通常使用这个迭代器作为容器的 `erase()` 方法的第一个参数，以擦除任何多余的元素。首先你执行 `remove()`，然后执行 `erase()`。这就是该惯用法的名称由来：移除-擦除。

让我们通过一些实际代码来看看 `移除-擦除惯用法` 是如何工作的。你可以使用与 `Ex20_10` 相同的程序，只是这次将 `removeEvenNumbers()` 替换为以下版本：

```cpp
void removeEvenNumbers(std::vector& numbers)
{
    // 使用 remove_if() 算法移除所有偶数
    auto first_to_erase{ std::remove_if(begin(numbers), end(numbers),
        [](int number) { return number % 2 == 0; }) };
    // 擦除从 first_to_erase 开始（包括该元素）到末尾的所有元素
    numbers.erase(first_to_erase, end(numbers));
}
```

结果程序（可在 `Ex20_14` 中找到）的输出应保持不变：

```
原始数字集合：1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15
保留的数字：1, 3, 5, 7, 9, 11, 13, 15
```

了解如果从 `removeEvenNumbers()` 中删除调用 `numbers.erase()` 的那一行会发生什么，可能会很有启发。如果这样做，输出几乎肯定会变成以下这样：

```
原始数字集合：1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15
保留的数字：1, 3, 5, 7, 9, 11, 13, 15, 9, 10, 11, 12, 13, 14, 15
```

如你所见，`remove_if()` 只是将所有需要保留的元素（奇数 `1` 到 `15`）移动到范围的前部，而将范围的后部留得一片混乱。也就是说，该算法不会费心将偶数也整齐地移动到范围的后部。这样做只会浪费时间。范围的后部本就是要被擦除的，所以即使那里还留有奇数也没关系。^(⁷⁵) 像 `remove()` 和 `remove_if()` 这样的算法，其后总是应该跟着一个对 `erase()` 的调用。总是如此。如果你也希望将偶数移动到范围的后部，可以使用 `std::partition()`。

注意

请务必小心——我们怎么强调都不为过——不要忘记 `erase()` 调用的第二个参数！它必须是容器的结束迭代器。如果你忘记了这个第二个参数，`erase()` 将只会擦除作为第一个参数传入的迭代器所指向的单个元素。例如，在 `Ex20_14` 中，这样只会移除数字 `9`。

#### 擦除函数

与循环中要么递增迭代器、要么将 `erase()` 的结果赋值给迭代器（如 `Ex20_10` 中原始的 `removeEvenNumbers()` 函数）相比，基于算法的 `erase-remove` 惯用法已经是一大进步。但它仍然容易出错（很容易忘记 `erase()` 的第二个参数！），而且代码也相当冗长（仅仅为了删除一些元素就要调用两个函数？）。因此，C++20 添加了非成员函数模板 `std::erase(容器, 值)` 和/或 `std::erase_if(容器, 函数)`。例如，使用 `std::erase_if()`，你可以将 `Ex20_14` 中的 `removeEvenNumbers()` 简化为如下形式：

```cpp
void removeEvenNumbers(std::vector& numbers)
{
    std::erase_if(numbers, [](int number) { return number % 2 == 0; });
}
```

很简洁，对吧？最终的程序可在 `Ex20_14A` 中找到。

提示

对于集合或映射，没有 `std::erase()` 非成员函数，只有 `std::erase_if()` 函数。你应该改用这些容器的 `erase()` *成员*函数。

注意

不能因为现在有了 `std::erase()` 和 `std::erase_if()`，就不再需要了解 `erase-remove` 惯用法了。当然，`std::erase()` 和 `std::erase_if()` 应该取代该惯用法的所有同名应用——即先调用 `std::remove()` 或 `remove_if()`，再调用 `erase()` 的组合。但同样的惯用法也适用于其他算法——那些尚无类似 `std::erase()` 等效物的算法。我们建议你参考练习 20-8 中的示例。

### 排序

数组和序列容器的另一个关键操作是对其元素进行排序。你可能需要这样做来向用户按排序顺序呈现这些元素，但通常这也是进一步算法处理（例如 `std::binary_search()`、`std::merge()`、`std::set_intersection()` 等）的先决条件。

`std::sort()` 算法对元素范围进行排序。传递给该算法的前两个参数是要排序范围的起始迭代器和结束迭代器。第三个参数是一个可选的比较器。如果未提供比较器，则元素按升序排序。也就是说，如果应用于字符串范围，字符串将按字典序排序。以下示例对字符串范围进行了两次排序，首先按字典序，然后按每个字符串的长度排序：

```cpp
// Ex20_15.cpp – 排序字符串
import std;
int main()
{
    std::vector names{"Frodo Baggins", "Gandalf the Gray",
        "Aragon", "Samwise Gamgee", "Peregrin Took", "Meriadoc Brandybuck",
        "Gimli", "Legolas Greenleaf", "Boromir"};
    // 按字典序排序名称
    std::sort(begin(names), end(names));
    std::println("按字典序排序的名称: {:n}", names);
    // 按长度排序名称
    std::sort(begin(names), end(names),
        [](const auto& left, const auto& right) { return left.length() < right.length(); });
    std::println("按长度排序的名称: {:n}", names);
}
```

输出如下：

```
按字典序排序的名称:
Aragon, Boromir, Frodo Baggins, Gandalf the Gray, Gimli, Legolas Greenleaf, Meriadoc Brandybuck, Peregrin Took, Samwise Gamgee
按长度排序的名称:
Gimli, Aragon, Boromir, Peregrin Took, Frodo Baggins, Samwise Gamgee, Gandalf the Gray, Legolas Greenleaf, Meriadoc Brandybuck
```

其他与排序相关的算法包括 `std::stable_sort()`（它保证不会重新排序相等的元素，例如 `Ex20_15` 中长度相等的字符串 `"Peregrin Took"` 和 `"Frodo Baggins"`）、`std::partial_sort()` / `partial_sort_copy()`（仅对前几个元素进行排序）以及 `std::is_sorted()`。在某种程度上，`std::sort()` 的反面是 `std::shuffle()`，它以随机顺序排列元素。

### 并行算法

C++17 标准库最显著的补充之一是大多数算法的并行版本。如今几乎每台计算机都有多个处理核心。即使是现在最普通的手机也有多个处理核心。默认情况下，算法只使用其中一个核心。所有其他核心则可能闲置一旁，羡慕那个能包揽所有工作的核心。这实在是一种遗憾。当处理大量数据时，如果算法能将工作分配给所有可用核心，运行速度会快得多。使用 C++17，这变得易如反掌。例如，要在 `Ex20_15` 中并行排序护戒队，你只需告诉算法使用并行执行策略，如下所示：

```cpp
std::sort(std::execution::par, begin(names), end(names));
```

（`<execution>` 标准库模块也提供了其他执行策略，但我们在此不讨论。）

当然，护戒队只有九名成员，你不太可能注意到任何差异。不过，如果萨鲁曼或索伦要对其部队的名称进行排序，并行执行就更有意义了。

几乎每个算法都可以通过这种方式并行化。这几乎不费吹灰之力，而收益可能非常显著。因此，在处理较大数据集时，始终要记住这个选项。

提示

`<algorithm>` 模块还定义了 `for_each()` 算法，你现在可以用它来并行化许多常规的基于范围的 `for` 循环。不过要注意，循环的每次迭代必须能够独立执行，否则会遇到数据竞争。然而，数据竞争和并发编程的其他方面不在本书的讨论范围之内。

注意

我们接下来讨论的基于范围的算法（尚？）没有并行化的重载。要并行化算法执行，你仍然必须使用我们在此讨论的传统迭代器对算法。

## 范围与视图

回顾迭代器模式的优点——简单、健壮、高效、灵活、可维护、可调试——你可能会注意到，我们并没有包括“生成简洁优雅的代码”。确实如此；任何 C++ 开发者都会证实，使用迭代器对可能导致冗长且笨拙的代码。这比直接操作底层数据结构要好得多，但仍然不如你期望的那样简洁优雅。而这正是 C++20 的范围和视图发挥作用的地方。它们在迭代器之上添加了一个强大的额外抽象层，使你能够比以往任何时候都更舒适、更优雅地操作数据范围。

接下来，我们从基础开始，即传统的基于迭代器对的算法的现代基于范围的替代方案。

### 基于范围的算法

到目前为止，你写过多少次 `begin()` 和 `end()` 了？我们敢打赌，你肯定已经受够了（想象一下我们多年来摆弄迭代器对时的感受！）。这确实是不必要的繁琐。以 `Ex20_15` 为例，你曾写过这样的代码：

```
std::sort(begin(names), end(names));
```

直观上，你想对 `names` 进行排序。你想对一个容器进行排序。一个值的范围。总是要在这种意图和迭代器对之间进行转换，很快就会变得枯燥乏味。而且这会导致代码冗长且笨拙。迭代器对虽然有用且强大，但它们过于细节化，过于底层。

在 C++20 中，`std` 命名空间中的大多数算法都在 `std::ranges` 命名空间中有了对应的模板，允许你直接对范围进行操作，而不是使用迭代器对。得益于此，我们之前的 `std::sort()` 语句现在可以并且应该更优雅地写成如下形式：

```
std::ranges::sort(names);
```

有效的范围包括容器、静态大小数组、字符串、字符串视图、`std::span<>`（参见第 9 章）等等——基本上任何支持 `begin()` 和 `end()` 的东西都可以。在内部，基于范围的算法仍然使用迭代器工作，但作为库的使用者，你不再需要频繁地接触它们。这才是应有的状态。一个好的、易于使用的 API 会隐藏实现细节（比如迭代器这样的细节……而迭代器本身又隐藏了各种其他底层细节……）。

在 `Ex20_11A`、`Ex20_12A`、`Ex20_13B`、`Ex20_14B` 和 `Ex20_15A` 中，你可以找到之前所有的算法示例，但这次使用的是基于范围的算法，而不是基于迭代器对的算法。除了 `Ex20_14B` 可能有点特殊外，其他大部分都非常直接。与 `std::remove_if()` 不同，`std::ranges::remove_if()` 返回一个 `std::ranges::subrange<>` 对象。这个子范围表示你应该擦除的元素范围。你可以查阅标准库参考文档了解 `subrange<>` 的所有成员，但对于我们的示例来说，只需知道它作为一个范围，提供了 `begin()` 和 `end()` 就足够了：

```
void removeEvenNumbers(std::vector& numbers)
{
    // 使用 remove_if() 算法移除所有偶数
    const auto range_to_erase
    { std::ranges::remove_if(numbers, [](int number) { return number % 2 == 0; }) };
    // 擦除返回的子范围中的所有元素
    numbers.erase(range_to_erase.begin(), range_to_erase.end());
}
```

请注意，在这种情况下，我们在 `Ex20_14A` 中介绍的 `std::erase_if()` 函数仍然更加简洁和优雅。不过，基于范围的算法仍然比它们对应的基于迭代器对的算法更胜一筹，减少了对繁琐的 `begin()`-`end()` 参数对的需求。

坦率地说，如果这就是 C++20 中范围所能提供的全部功能，我们早就欣喜若狂了。但还有更多，多得多的内容。`<ranges>` 模块提供了一种全新的、非常强大的范围类型，称为视图。不过，在继续讨论视图之前，先快速介绍一下基于范围算法的另一个非常好的特性，称为投影。

**注意**
就像迭代器一样（见前文），你有不同类型的范围：前向范围、双向范围、随机访问范围等等。它们的分类大多与底层迭代器的分类相对应。不过，这种区别只有在阅读基于范围算法的规范时才变得重要。例如，`std::ranges::sort()` 只适用于随机访问范围。因此，你不能将这个基于范围的算法应用于，比如说，一个 `std::list<>`。

#### 投影

与 `std` 命名空间中的对应算法不同，许多（如果不是大多数）`std::ranges` 算法都支持一个称为投影的额外特性。假设你想对一个 `Box` 序列进行排序，并且你想按它们的高度而不是体积进行排序。在 C++17 中，你可以这样实现：

```
std::sort(begin(boxes), end(boxes),
    [](const Box& one, const Box& other) { return one.getHeight() < other.getHeight(); });
```

从 C++20 开始，你可以用以下代码替换它：

```
std::ranges::sort(boxes, std::less{}, [](const Box& box) { return box.getHeight(); });
```

在元素被传递给比较函数之前，它首先会经过一个投影函数。在这个例子中，投影函数在将所有 `Box` 对象交给通用的 `std::less<>{}` 函数对象之前，先将它们转换为其高度。换句话说，`std::less<>{}` 函数对象始终接收两个 `double` 类型的值，完全不知道我们实际上是在对 `Box` 对象进行排序，而不是 `double` 值。

可选的投影参数甚至可以是一个指向（无参数）成员函数的指针，或者指向一个（公有）成员变量的指针。其纯粹优雅之处最好通过一个例子来说明：

```
std::ranges::sort(boxes, std::less{}, &Box::getHeight);
// 或者 std::ranges::sort(boxes, std::less{}, &Box::m_height); 如果 m_height 是公有的
```

然后，投影要么通过在每个对象上调用给定的成员函数来实现，要么通过从每个对象读取给定成员变量的值来实现。

### 视图

冗长并非经典迭代器对算法唯一的缺点。它们同样难以组合。假设你有一个名为 `boxes` 的 `Box` 容器，并且想要获取其中所有足够大、能容纳某个 `required_volume` 体积的 `Box` 对象的指针。由于输出应该由 `Box*` 指针组成，而不是 `Box` 对象的副本，因此你不能像 `Ex20_13` 那样使用 `copy_if()`。于是你查阅标准库参考，了解到 `std::transform()` 算法可以将一种类型（`Box`）的元素范围转换为另一种类型（`Box*`）的元素范围。但令你惊讶的是，你找不到一个 `transform_if()` 算法来仅转换元素的子集。在 C++20 之前，你总是需要至少两步才能完成这样的任务。以下是一种方案：

```
std::vector<Box*> box_pointers;
std::transform(begin(boxes), end(boxes), back_inserter(box_pointers),
    [](Box& box) { return &box; });
std::vector<Box*> large_boxes;
std::copy_if(begin(box_pointers), end(box_pointers), back_inserter(large_boxes),
    [=](Box* box) { return *box >= required_volume; });
```

你首先将所有 `Box` 对象转换为 `Box*` 指针，然后仅复制那些指向足够大 `Box` 的指针。显然，对于这样一个简单的任务，代码量过于庞大。而且，这段过于庞大的代码性能也不尽如人意：

*   如果大多数 `Box` 对象都无法容纳 `required_volume`，那么首先将所有 `Box*` 指针收集到一个临时向量中显然是浪费的。

*   尽管获取 `Box` 的地址仍然代价低廉，但通常转换函数可能非常昂贵。将其应用于所有元素可能效率低下。

为了解决这些问题，你可能希望*先过滤*掉不相关的对象，*然后仅转换*那些通过筛选的少数 `Box` 对象。为了纯粹用算法实现这一点，你不得不求助于更高级的中间容器，例如 `std::vector<std::reference_wrapper<Box>>`。我们现在不深入探讨这个，但我们的观点应该很明确：组合算法很快就会变得冗长且笨拙。

而这些需要组合多个算法步骤的问题，出现频率惊人地高。使用基于范围的算法，你可以非常有效地解决它们，通常甚至可以通过几种不同的方式。促成这一点的关键创新是一个名为视图的强大新概念。

**注意**
在介绍视图之前，值得指出的是，与你最初可能想的（或者至少，与我们最初想的）相反，你无法轻易地使用 `std::ranges::copy_if()` 的投影功能来解决我们“收集所有指向足够大 `Box` 的指针”的挑战。虽然以下表达式看起来完全合理，但它无法编译：

```
std::ranges::copy_if(
    boxes,                                                   // 输入范围
    back_inserter(large_boxes),                              // 输出迭代器
    [=](Box* box) { return *box >= required_volume; },       // 条件
    [](Box& box) { return &box; }                            // 投影函数对象
);
```

问题在于 `copy_if()` 的投影函数（在我们的例子中，它将 `Box&` 引用转换为 `Box*` 指针）是在将元素传递给条件函数（对我们来说，它测试 `Box` 是否足够大）*之前*应用的，而*不是*在写入 `copy_if()` 的输出迭代器之前。在我们错误的表达式中，`copy_if()` 本质上试图将 `Box` *值*塞入一个 `Box*` *指针*的向量中，这当然行不通。

#### 视图与范围

视图和范围是相似的概念。事实上，每个视图都是一个范围，但并非所有范围都是视图。形式上，视图是一个范围，其移动、销毁和复制（如果复制完全可能）的成本与该视图中元素的数量无关，因此通常可以忽略不计。例如，容器是一个范围，但不是视图。容器中的元素越多，复制和销毁它的成本就越高。另一方面，第 9 章介绍的 `string_view` 和 `span<>` 类是视图概念的实现。创建和复制这些类型的对象几乎是免费的，无论底层范围有多大。不过，就视图而言，它们仍然相当直接。它们只是完全原样、按相同顺序重现底层范围的完全相同元素。

`<ranges>` 模块提供的视图要强大得多。它们允许你改变感知底层范围的方式。可以把它想象成戴着玫瑰色眼镜看世界。例如，当通过 `transform_view` 查看一个 `Box` 范围时，你可能会看到一个高度、体积、`Box*` 指针，甚至是彩虹上跳舞的粉色毛绒独角兽的范围。而当通过 `filter_view` 查看一个 `Box` 范围时，你可能会突然看到少得多的 `Box` 对象。也许你只看到大的 `Box` 对象，只看到立方体 `Box` 对象，或者只看到带有黄色波尔卡圆点的粉色 `Box` 对象。视图允许你改变后续算法步骤感知给定范围的方式、它们感知该范围的哪些部分，以及/或者以何种顺序感知。

例如，以下语句分别创建了一个 `transform_view` 和一个 `filter_view`：

```
std::ranges::transform_view volumes_view{ boxes, &Box::volume };
std::ranges::filter_view big_box_view{ boxes,
    [=](const Box& box) { return box >= required_volume; } };
```

与投影函数一样，转换和过滤函数可以是任何一等函数，包括成员函数指针或 lambda 表达式。

与任何范围一样，你可以通过迭代器遍历视图的元素，无论是显式调用 `begin()` 和 `end()`，还是隐式通过基于范围的 `for` 循环。

```
for (auto iter{ volumes_view.begin() }; iter != volumes_view.end(); ++iter) { /* ... */ }
for (const Box& box : big_box_view) { /* ... */ }
```

这里重要的是，创建这些视图几乎没有成本，无论是在时间上还是在空间上——无论有多少个 `Box` 对象。创建一个 `transform_view` 并不会立即转换任何元素；这仅在解引用视图上的迭代器时才进行。类似地，创建一个 `filter_view` 也不会立即进行任何过滤；这仅在递增视图的迭代器时才进行。用技术术语来说，视图及其元素大多只是惰性生成，或按需生成。

#### 范围适配器

在实践中，你不会像上一节那样经常直接使用构造函数来创建这些视图。相反，你主要会使用 `std::ranges::views` 命名空间中的范围适配器，并结合重载的按位或运算符 `|`。通常，以下两种表达式是等价的：

```
std::ranges::xxx_view{ range, args }     /* 视图构造函数 */
range | std::ranges::views::xxx(args)    /* 范围适配器 + 重载的 | 运算符 */
```

由于 `std::ranges::views` 写起来相当冗长，标准库还定义了 `std::views` 作为 `std::ranges::views` 的别名。使用范围适配器，之前的那两个视图可以按如下方式创建：

```
auto volumes_view{ boxes | std::views::transform(&Box::volume) };
auto big_box_view{
    boxes | std::views::filter([=](const Box& box) { return box >= required_volume; }) };
```

这种表示法的优势在于，你可以通过链式调用 `|` 运算符来组合多个视图。例如，我们那个收集所有指向足够大 `Box` 对象的指针的问题，就可以使用范围适配器轻松解决。

```
std::ranges::copy(
    boxes | std::views::filter([=](const Box& box) { return box >= required_volume; })
          | std::views::transform([](Box& box) { return &box; }),
    back_inserter(large_boxes)
);
```

注意到现在在转换之前进行过滤是多么容易了吗？当然，如果你更倾向于先执行转换步骤，只需交换 `filter()` 和 `transform()` 适配器的顺序即可。不过，`filter()` 适配器也需要相应调整，以处理 `Box*` 指针而非 `Box&` 引用。我们邀请你尝试一下（`Ex20_16` 包含了我们先使用 `filter()` 适配 `boxes` 的解决方案，你可以以此为起点）。

**注意**
一系列范围适配器被称为管道，而 `|` 在此上下文中通常被称为管道字符或管道运算符。这种 `|` 表示法模仿了大多数 UNIX shell 用来将一个进程的输出连接到下一个进程的输入的方式。

为完整起见，这里再提供两种使用基于范围的算法和视图适配器来解决我们当前问题的方法：

```
using namespace std::ranges::views;
std::ranges::copy_if(    /* 在 copy_if() 中先使用适配器进行转换 */
    boxes | transform([](Box& box) { return &box; }),       // boxes 的输入视图
    back_inserter(large_boxes),                             // 输出迭代器
    [=](Box* box) { return *box >= required_volume; }       // copy_if() 的条件
);
std::ranges::transform(  /* 在使用算法转换前先使用适配器进行过滤 */
    boxes | filter([=](const Box& box) { return box >= required_volume; }),
    back_inserter(large_boxes),          // 输出迭代器
    [](Box& box) { return &box; }        // transform() 的转换函数对象
);
```

## 范围工厂

除了范围适配器，`<ranges>` 模块还提供了*范围工厂*。顾名思义，这些构造不会适配一个给定的范围，而是凭空产生一个新的范围。下面的示例展示了这样一个范围工厂的实际应用，并结合了几个视图适配器，其中一些对你来说可能也是新的。

```cpp
// Ex20_17.cpp – 范围工厂和范围适配器
import std;
bool isEven(int i) { return i % 2 == 0; }
int squared(int i) { return i * i; }
int main()
{
using namespace std::ranges::views;
for (int i : iota(1, 10))   // 惰性生成范围 [1,10)
std::print("{} ", i);
std::println("");
for (int i : iota(1, 1000) | filter(isEven) | transform(squared)
| drop(2) | take(5) | reverse)
std::print("{} ", i);
std::println("");
}
```

它产生以下输出：

```text
1 2 3 4 5 6 7 8 9
196 144 100 64 36
```

两个循环都调用了名称奇特的范围工厂 `std::ranges::views::iota()`（其名称将在接下来的注释中解释）。类似于管道运算符 `|` 对范围适配器的作用，调用 `iota(from, to)` 工厂函数会构造一个 `iota_view`，效果等同于 `std::ranges::iota_view{from, to}`。这个视图表示一个范围，概念上包含从 `from`（包含）到 `to`（不包含）的数字。一如既往，创建 `iota_view` 是零成本的。也就是说，它实际上并不分配或填充任何范围。相反，这些数字是在迭代视图时惰性生成的。

**注释** 名称 `iota` 指的是希腊字母 iota，写作 ⍳。这是对经典编程语言 APL 的致敬，该语言由图灵奖得主肯尼斯·E·艾弗森在 20 世纪 60 年代于其影响深远的著作 *A Programming Language*（APL 这个缩写即源于此书名）中开发。APL 编程语言使用数学符号来命名数值函数，⍳ 就是其中之一。例如，在 APL 中，⍳`3` 会生成数组 `{1 2 3}`。

第一个循环只是打印一个小型 `iota()` 范围的内容，但在第二个循环中，我们决定展示一下，先将一个更大的 `iota()` 范围通过一个相当长的适配器管道进行处理。`filter()` 和 `transform()` 适配器你已经熟悉了；`drop(n)` 产生一个 `drop_view`，它会丢弃一个范围的前 `n` 个元素（因此 `Ex20_17` 中的 `drop(2)` 丢弃了元素 `4` 和 `16`，即前两个偶数的平方）；`take(n)` 产生一个 `take_view`，它会取一个给定范围的前 `n` 个元素并丢弃其余部分（因此 `Ex20_17` 中的 `take(5)` 丢弃了 `256` 及之后的平方数）；而 `reverse` 产生一个反转给定范围的视图。我们邀请你操作 `Ex20_17` 来观察不同适配器的效果，以及改变它们顺序时会发生什么，等等。

**注释** 与大多数范围适配器不同，`std::ranges::views::reverse` 是一个变量，而不是一个函数。

一如既往，你可以查阅标准库参考，了解 `<ranges>` 模块提供的所有可用视图、范围适配器和范围工厂的概述。结合你即将在练习中遇到的范围适配器，我们相信我们已经涵盖了你会最常用到的那些。

## 通过视图进行写入

只要一个视图（或任何范围）基于非 `const` 迭代器，对其迭代器进行解引用就会得到左值引用。例如，在下面的程序中，我们使用一个 `filter_view` 来对给定范围内的所有偶数进行平方运算：

```cpp
// Ex20_18.cpp – 通过视图进行写入
import std;
bool isEven(int i) { return i % 2 == 0; }
int main()
{
std::vector numbers { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
for (int& i : numbers | std::views::filter(isEven))
i *= i;
std::println("{}", numbers);
}
```

结果如下：

```text
[1, 4, 3, 16, 5, 36, 7, 64, 9, 100]
```

如果你在 `Ex20_18` 中 `numbers` 变量的定义前加上 `const`，那么 `for` 循环中的复合赋值将无法编译。同样，如果你将 `numbers` 替换为例如 `std::ranges::views::iota(1, 11)`，也会出现相同情况，因为这是一个本质上只读的视图（该视图的元素是即时生成然后丢弃的，写入它们没有意义）。

## 将范围转换为容器

视图并非容器，它不持有任何元素。因此，当你保留一个视图时，必须确保其底层数据也持续存在。虽然这确实是一种可行方案，但有时你希望将视图中的所有元素存储起来以便将来检索。在 C++23 之前，这样做有些笨拙，因为没有专门的功能可以将范围转换为容器，或将其元素插入到容器中。幸运的是，C++23 极大地改善了这种情况。下面的示例列出了将范围元素存储到容器中的各种可用方法：

```cpp
// Ex20_19.cpp - 将范围转换为容器
import std;
bool isOdd(int i) { return i % 2 == 1; }
int main()
{
auto view{ std::views::iota(1, 11) }; // 可以是任何视图/范围...
// std::ranges::to() 范围转换：
auto deque{ std::ranges::to<std::deque<int>>(view) }; // 任意容器
auto vector{ std::ranges::to<std::vector>(view) };    // 推导元素类型
auto set{ deque | std::ranges::to<std::set>() }; // 管道语法
auto longs{ set | std::ranges::to<std::vector<long>>() };  // 元素类型转换
// 使用 std::from_range 标签的构造函数：
std::vector<int> v{ std::from_range, set | std::views::filter(isOdd) };
// xxx_range() 成员函数：
std::vector<int> v1;
v1.assign_range(view | std::views::reverse); // 赋值 10, 9, 8, 7, ..., 1
v1.append_range(std::views::repeat(-1, 3));  // 追加 3 次 -1
v1.insert_range(v1.begin() + 5, set);        // 插入任意范围
// 相同操作，但使用 C++23 之前基于迭代器对的方法：
auto odds{ set | std::views::filter(isOdd) };
std::vector<int> v2{ odds.begin(), odds.end() };
std::vector<int> v3;
const auto atoi{ view | std::views::reverse };
v3.assign(atoi.begin(), atoi.end());
const auto repeated = std::views::repeat(-1, 3);
v3.insert(v3.end(), repeated.begin(), repeated.end());  // 没有 append()！
v3.insert(v3.begin() + 5, set.begin(), set.end());
}
```

这段代码应该不言自明。要将范围转换为新容器，你的选择始终包括 `std::ranges::to<>()`（在管道末尾特别有用），或者使用容器构造函数，并将特殊的 `std::from_range` 值作为第一个参数传递（以避免重载解析中的歧义）。如前所述，要将范围的元素添加到现有容器中，所有标准容器现在也提供了以 `_range()` 结尾的各种成员函数。你可以查阅标准库参考文档，了解哪些容器提供哪些成员函数。

从 `Ex20_19` 的最后几行可以清楚地看到，如果没有这些额外的构造函数和成员函数（在 C++23 中添加），将范围的元素放入容器会变得非常不顺畅。尤其是在处理视图或管道时。要使用迭代器对，你必须先将范围存储到一个命名变量中，然后对其调用 `begin()` 和 `end()`。

**提示** 所有范围到容器的转换选项都适用于所有范围，而不仅仅是视图。例如，在 `Ex20_19` 中，我们使用 `std::ranges::to<>` 将序列容器转换为集合容器，反之亦然（甚至使用不同的元素类型），并将集合的元素插入到向量中。

## 总结

本章为你提供了对标准库中一些最重要、最常用功能的扎实入门介绍：容器、迭代器、算法、视图和范围适配器。容器使用各种数据结构组织数据，每种结构都有其优势和局限性。典型的容器，特别是顺序容器，除了添加、删除和遍历元素之外，提供的功能并不多。更高级的操作（用于操作这些容器中存储的数据）则以一组令人印象深刻、通用的高阶函数模板（称为算法）的形式提供。结合视图和范围适配器，基于范围的算法尤其构成了一个极其强大、优雅的工具箱，用于操作任意数据范围。

我们的目标从来不是让你成为所有不同容器和算法模板的专家用户。要做到这一点，需要的篇幅远超本书剩余的空间。要开始积极使用本章学到的功能，你需要定期查阅标准库参考文档——一份列出各种容器所有成员函数以及众多现有算法模板（总数超过 100 个！）的文档。即使是最资深的 C++ 开发人员，也经常需要从优秀的参考书或网站中获取指导。

在本章中，我们旨在提供一个广泛的鸟瞰式概述，侧重于通用原则、最佳实践和常见的注意事项，并提供关于如何在标准库提供的丰富功能集中进行选择的指南、典型用例和标准惯用法。简而言之，它包含了所有你无法轻易从典型参考书中提取的内容。本章涵盖的最重要要点如下：

*   顺序容器以用户确定的简单线性顺序存储数据，一个接一个地排列。
*   你的首选顺序容器应该是 `std::vector<>`。其他顺序容器（特别是 `list<>`、`forward_list<>` 和 `deque<>`）在实际应用中的用途通常有限。
*   三种容器适配器——`std::stack<>`、`queue<>` 和 `priority_queue<>`——都封装了一个顺序容器，并用它来实现一组有限的操作，允许你注入元素并稍后取出。它们的区别主要在于元素取出的顺序。
*   集合是无重复元素的容器，擅长判断是否包含给定元素。
*   映射将键与值唯一关联，允许你根据键快速检索值。
*   集合和映射都有两种形式：有序和无序。如果你还需要数据的排序视图，前者特别有用；后者可能更高效，但可能需要先定义有效的哈希函数（我们在此未涉及哈希函数，但你可以在你喜欢的标准库参考文档中详细了解）。
*   从 C++23 开始，有序关联容器也有两种形式：常规和扁平。前者由平衡树支持，允许快速添加和删除元素；后者适配一个排序的顺序容器，例如允许快速遍历元素。
*   你和标准算法都可以使用迭代器来枚举任何给定容器的元素，而无需知道这些数据在物理上是如何组织的。
*   C++ 中的迭代器通常大量使用运算符重载，使其外观和感觉像指针。
*   标准库提供了超过 100 种不同的算法，大部分位于 `<algorithms>` 模块中。我们确保你最常使用的那些算法已在正文或以下练习中涵盖。
*   所有算法都基于迭代器的半开区间进行操作，并且许多算法接受一等回调函数。如果算法的默认行为不适合你，你通常可以使用 lambda 表达式来调用它。
*   从区间中检索单个元素的算法（如 `find()`、`find_if()`、`min_element()`、`max_element()` 等）通过返回一个迭代器来实现。该区间的结束迭代器始终用于表示“未找到”。
*   产生多个输出元素的算法（如 `copy()`、`copy_if()` 等）通常应始终与 `<iterator>` 模块提供的 `std::back_inserter()`、`front_inserter()` 和 `inserter()` 工具结合使用。
*   要从容器中移除元素，应使用 `std::erase()` 或 `std::erase_if()` 函数（对于集合和映射，则使用 `erase(key)` 成员函数）。在 C++20 中，除了某些较少使用的算法外，通常不再需要应用 erase-remove 惯用法。
*   你可以通过将 `std::execution::par` 执行策略作为第一个参数传递给大多数（基于迭代器对的）算法，来利用当前硬件的多处理能力。
*   在 C++20 中，`std` 命名空间中的大多数算法在 `std::ranges` 命名空间中都有对应的版本，允许你直接操作区间而不是迭代器对。
*   `<ranges>` 模块引入了各种视图，以及轻松生成和组合它们的方法。将区间通过管道传递给区间适配器时产生的视图，会改变算法下一阶段感知区间的方式；它们可以转换元素、过滤元素或重新排列元素。由区间工厂生成的视图会即时生成新元素。创建和传递视图的成本非常低：视图和/或其元素总是惰性生成的。
*   要将视图转换为容器，或将一种类型的容器转换为另一种类型，可以使用 `std::ranges::to<>()`。

## 练习

以下练习让你能够尝试本章所学的内容。如果遇到困难，请回顾本章内容寻求帮助。如果之后仍然卡住，你可以从 Apress 网站（[`www.apress.com/book/download.html`](http://www.apress.com/book/download.html)）下载解决方案，但这应该是最后的手段。

练习 20-1。在实践中，我们绝不建议你实现自己的链表数据结构来在 `Truckload` 中存储 `Box` 对象。当时，练习嵌套类和处理指针非常有意义；但通常，你应该遵循本章前面的建议，直接使用 `vector<>` 代替（准确地说，是多态 `vector<>`——参见第 15 章）。如果你需要一个序列容器，`vector<>` 几乎总是最佳选择！根据此指南，从练习 19-5 的 `Truckload` 类中移除链表。注意到你现在也可以遵循零规则了吗（参见第 18 章）？你可以将结果插入练习 18-1 的测试程序中，看看它是否仍然有效。

注意：通常，你可能也不会轻易创建自己的 `Iterator` 类型，更不用说其 API 与传统迭代器 API 不同的类型了。但是，与底层列表不同，更改 `Iterator` 是一个破坏性的 API 变更。鉴于 `Truckload` 在我们庞大的代码库中使用得如此广泛，这是一项艰巨的任务。因此，为了练习的目的，我们要求你重新设计 `Iterator` 类，同时保留其 API。

练习 20-2。将 `Ex17_04A` 中你自定义的 `Stack<>` 的两个实例替换为 `std::stack<>` 的实例。

练习 20-3。通过将 `SparseArray<>` 和链表模板类型的所有实例替换为标准容器，重新设计你对练习 17-5 的解决方案。仔细思考哪些容器类型最合适！

注意：如果你想要额外的练习，也可以对练习 17-3 和 17-4 的解决方案进行同样的操作。

练习 20-4。研究 `partition()` 算法，并使用其中一个来重新实现 `Ex20_10` 或 `Ex20_14` 中的 `removeEvenNumbers()` 函数。

练习 20-5。并非所有标准库算法都由 `<algorithms>` 模块定义。有些也由 `<numeric>` 模块定义。`accumulate()` 就是这样一个例子。研究此算法，并使用它来实现一个类似算法的函数模板，该模板计算给定迭代器区间的平均值。用一个小的测试程序来练习你新实现的模板。

练习 20-6。`<numeric>` 模块定义的另一个算法是 `iota()` 算法，你可以用它来用值 M、M+1、M+2 等填充给定区间。使用它来重新设计 `Ex20_10` 中的 `fillVector_1toN()` 函数。

练习 20-7。说到 `Ex20_10`，你当然知道，与其用从 1 到 N 的数字填充向量，不如使用一个合适的视图。并且，与其从该向量中移除元素，不如使用另一个视图。重新设计 `Ex20_10` 以使用视图。

练习 20-8。`erase()` 和 `erase_if()` 并非唯一适用 erase-remove 惯用法的算法。另一个例子是 `std::unique()`，它用于从预先排序的元素区间中移除重复项。编写一个小程序，用大量介于 `0` 和 `10'000` 之间的随机整数填充一个 `vector<>`，对该序列进行排序，移除重复项，然后打印剩余元素的数量。

练习 20-9。将你对上一个练习的解决方案并行化。

练习 20-10。在 `Ex20_15A` 的末尾，我们根据字符串长度对一个字符串区间进行了排序。想出一种方法来重写此算法调用，而不（直接）使用 `<` 运算符。（并且，不，我们不是指你应该改用 `<=>`，或者使用 `>` 然后 `reverse()`...）。

练习 20-11。编写一个函数，判断给定的整数是否为质数。如果你不知道如何实现，你总是可以从 `Ex6_05` 中提炼出一个质数测试。现在使用此函数按降序打印前 100 个质数。不要使用任何容器。当然，不用说，如果你在质数测试函数中也使用了算法和区间工厂，你会获得加分。

提示：你已经使用了 `iota(from, to)` 区间工厂，但 `iota(from)` 也是有效的。后一个工厂调用会生成一个视图，该视图在概念上包含从 `from` 开始的*无限*个连续值。由于视图的元素是惰性生成的，拥有一个至少在概念上无限大的视图是没有问题的。只需确保你不要试图穷举读取此类视图的所有元素，因为这可能需要一段时间...

练习 20-12。研究 `take_while()` 和 `drop_while()` 区间适配器，并使用它们修改你对练习 20-11 的解决方案，以输出所有小于 1,000 的质数。

### 练习 20-13。将 `Ex20_05` 中 `maxWordLength()` 函数的循环替换为合适的算法。尝试提出几种替代解决方案。

### 练习 20-14。在本练习中，你将需要几个之前未出现过的视图，因此请准备好标准库参考手册。首先，用一条语句创建一个向量，其中填充了 5 到 50 之间所有 3 的倍数。不要预先计算向量将包含多少个元素。这应该不会`花费很长时间`，特别是如果你按顺序做练习的话（这算是个提示吗？）。接着，再次用一条语句创建一个容器，将每个倍数与字符串`"zip zip"`关联起来（`重复`单词`zip`……这算不算提示中的提示？）。使用与创建向量不同的技术来创建这个映射。遍历该映射一次，将所有值变为`"zap zap"`（不是提示……），再遍历一次，将它们变为`"zop zop"`（也不是提示……）。每次遍历使用不同的技术，其中一种技术要利用一个最终之前未出现过的视图。

### 练习 20-15。从某种意义上说，本练习及接下来的两个练习是我们一段时间以来一直努力的目标。它们结合了字符串格式化（第 2 章）、字符串处理（第 7 章）、常量表达式（第 8 章和第 12 章）、继承（第 14 章）、异常（第 16 章）、类模板特化（第 17 章）以及迭代器操作和范围算法（本章）。

我们已经多次告诉过你，不仅可以让流（例如`std::cout`）与你自己的类类型对象一起工作（通过重载`<<`），`std::print()`和`std::format()`函数也可以。现在你终于可以亲自验证了。因此，这些练习的目标是确保

```
std::println("My new box, {:.2}, is fabulous!", box)
```

与以下代码效果相同：

```
std::println("My new box, Box({:.2}, {:.2}, {:.2}), is fabulous!",
    box.getLength(), box.getWidth(), box.getHeight());
```

与大多数标准库一样，`<print>`和`<format>`的格式化框架是通过模板定义的。默认情况下，驱动`std::print()`和`std::format()`函数的模板只能为基本类型和特定的标准库类型（字符串、容器等）实例化。但你可以添加自己的特化，使这些模板也能为你自己的类型实例化。由于函数模板特化存在缺陷（如第 10 章所述），允许自定义`std::print()`和`std::format()`的机制是类模板特化（第 17 章）。

对于`std::println()`等函数需要格式化的每个类型为`T`的参数，它会创建一个`std::formatter<T>`类型的对象，然后依次调用其两个成员函数：首先是`parse()`，然后是`format()`。`parse()`的工作是扫描格式规范字符串（例如`":.2"`），从中提取信息（“字段宽度必须为`2`”），并将这些信息存储在格式化器封装的成员变量中（例如，一个类型为`std::optional<unsigned>`的`m_field_width`成员）。然后，`format()`在生成表示给定类型`T`运行时参数的所需输出字符串时，会读取这些成员变量。（顺便说一句，这种两阶段方法通常允许你只调用一次`parse()`，而多次调用`format()`……）

为`std::formatter<T>`创建完全特化可能需要相当多的工作，特别是当你需要解析更复杂的格式说明符语法时。因此，在可能的情况下，你会想走捷径，利用现有的格式化器。因为格式化一个`Box`基本上归结为格式化三个`double`类型的字段，我们相信你能猜到在这里可以利用哪个格式化器。如果你确保`std::formatter<Box>`继承自该类，就可以让继承来的`parse()`成员处理所有解析工作，然后在自己的`format()`函数中使用继承来的`format()`成员来格式化`Box`的长度、宽度和高度分量。

（如果你因为不用编写函数而感到失望：耐心点，我们会在下一个练习中讲到。一步一步来……）

你的`format()`成员必须接受两个输入：显然是一个`Box`，以及一个类型为`std::format_context`的格式化上下文。`format()`需要将正确的字符序列写入一个输出迭代器（从`context.out()`获取），然后返回一个指向剩余输出应写入位置的输出迭代器。为了让你入门，以下是`format()`函数的框架：

```
auto format(const Box& box, std::format_context& context)
{
    auto iter = context.out(); // 获取输出迭代器
    /* 输出字符并同时推进输出迭代器... */
    context.advance_to(iter);  // 为后续输出准备上下文
    iter = /* 格式化，例如，长度：利用基类！ */;
    /* 以此类推... */
    return iter; // 指向最后一个输出字符之后的位置
}
```

完成`std::formatter<Box>`类模板特化，并编写一个简短的测试程序来证明其工作正常。

为了体验使用输出迭代器，至少通过输出迭代器逐个输出一些字符。尽管这很有启发性，但这样做很快就会变得乏味。我们建议你也看看`std::format_to()`。它与`std::format()`属于同一系列的函数，区别在于它格式化到输出迭代器而不是字符串。与`format()`函数本身以及所有写入输出迭代器的标准算法（如本章前面所述）一样，`std::format_to()`返回一个指向已写入输出之后一个字符位置的输出迭代器。

### 练习 20-16。在之前的练习中，你学习了如何为自定义格式化器创建`format()`函数。不过，在解析方面，你仍然完全依赖现有的`parse()`函数。虽然这非常方便，但有时你也需要解析自定义的格式说明符。或者，更可能的情况是，解析默认说明符和自定义说明符的组合。

你的下一个目标是创建一个新的`Box`格式化器，现在它还要支持一个格式化标志`n`，类似于格式化范围时同名标志（第 5 章）。如果在格式说明符的末尾指定了`n`（为简单起见），这意味着输出中应省略`"Box(...)"`。也就是说，格式化器应只生成`"`*长度*`,` *宽度*`,` *高度*`"`。

当然，要实现这一点，你的格式化器现在也需要一个`parse()`函数。`parse()`操作于一个`std::format_parse_context`。虽然这个上下文还有一些其他成员函数（如果你感兴趣，可以查一下），但在本练习中，我们只需将其视为一个字符范围。也就是说，与大多数范围对象一样，`std::format_parse_context`提供了`begin()`和`end()`成员。再次以我们之前的运行示例为例：

```
std::println("My new box, {:.2}, is fabulous!", box);
```

在解析此格式字符串时，`std::println()` 会在某个时刻创建一个 `std::formatter<Box>`，然后通过一个上下文对象调用其 `parse()` 函数。该上下文是一个范围——或者更具体地说，是一个视图——指向子字符串 `".2}..."`（该视图可能延伸至结束的 `}` 之后，也可能不延伸）。如前所述，`parse()` 的工作是遍历该字符串，从中提取所有信息（“字段宽度应为 2”），将这些信息存储在格式化器的成员中（供后续 `format()` 使用），并返回一个指向结束花括号的迭代器。每当上下文指向无效的替换字段（未知说明符、缺少花括号等）时，`parse()` 应抛出 `std::format_error`（参见第 16 章）。

一个小问题：对于形如 `"{}"` 的空替换字段，格式化框架允许传递一个空视图。在这种情况下，`parse()` 应返回上下文的 `begin()` 迭代器。当然，返回 `end()` 迭代器也可以……

正如我们在第 12 章中已经解释过的，诸如 `std::print()`、`std::println()` 和 `std::format()` 之类的函数总是在编译时完全评估 `parse()`。这意味着 `parse()` 必须是一个编译器愿意从立即函数（准确地说，是从 `consteval` 构造函数）中评估的函数。如果你忘记了如何做到这一点，请重新阅读第 12 章。否则，你的格式化器只能被那些在运行时解析格式字符串的字符串格式化函数使用，例如 `std::vprint_unicode()`、`std::vformat()` 等（我们在第 16 章中也简要提到过这些函数）。

我们不会要求你解析 `double` 类型的所有可能格式化选项，因为那确实是一项艰巨的任务（也许你以后可以尝试一个子集？）。相反，我们建议你的 `parse()` 函数提取格式字符串（在运行示例中为 `".2"`）并将其存储在一个成员中。之后，`format()` 可以使用此字符串来格式化 `Box`，例如使用以下形式的语句（这里的格式字符串不能是常量表达式，因此你需要一个 `vformat()` 函数）：

```
std::vformat_to(输出迭代器, 格式字符串,
    std::make_format_args(box 长度, 宽度, 高度));
```

不要忘记还要查找额外的格式说明符 `n`！

最后一个问题。由于 `parse()` 必须在编译时评估，它不能在运行时自由存储区分配内存（如第 8 章所述）。这意味着你不能将 `".2"` 存储在例如 `std::string` 或 `std::vector<char>` 中。相反，你必须在格式化器的成员变量中静态分配一个字符数组，该数组足够大以容纳任何可以想象的格式说明符字符串（`100` 个字符应该足够了，对吧？）。

提示：由于本章是关于范围和算法的，你可以预期在建议的 `parse()` 函数中需要使用一些基于范围的算法。我们的解决方案使用了三个：`std::ranges::empty()`、`std::ranges::find()` 和 `std::ranges::copy()`。

### 练习 20-17：最后一个想法是结合前两个练习的方法。这种组合方法可能比我们在练习 20-16 中所做的更高效（后者仍然涉及格式字符串的运行时解析）。目标与练习 20-16 完全相同，但你现在应该构造一个临时的 `std::string` 对象（回顾第 8 章：`constexpr` 函数可以分配动态数组，只要它们也删除它们），在其中放入一个像 `".2}"` 这样的字符串（注意结束花括号！），取出任何非标准说明符（即 `n`），从生成的临时字符串创建一个临时的 `std::format_parse_context`，然后将该上下文传递给 `std::formatter<double>` 子对象的 `parse()` 函数，类似于你在练习 20-15 中所做的。为了更加多样化，这次也许不要使用继承，而是提出另一种方法（我们称之为“组合”），这种方法至少在原则上可以适用于使用多个辅助格式化器？

脚注 1   2   3