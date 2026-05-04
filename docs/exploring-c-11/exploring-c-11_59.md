# 59. 动态内存

**摘要**

声明指针固然不错，但真正的程序需要做更多事情。下一步是学习如何在运行时动态创建新对象。你的程序将完全控制这些对象的生命周期，仅在程序使用完它们时才销毁对象。本次探索将详细介绍如何动态分配和释放内存。同时，它将继续开发探索 58 中的`artifact`及相关类。

声明指针固然不错，但真正的程序需要做更多事情。下一步是学习如何在运行时动态创建新对象。你的程序将完全控制这些对象的生命周期，仅在程序使用完它们时才销毁对象。本次探索将详细介绍如何动态分配和释放内存。同时，它将继续开发探索 58 中的`artifact`及相关类。

不过，我想提醒你，不要立即在你的程序中使用动态内存。我们还有几次探索要进行，每一次都建立在前一次的基础上。你需要掌握全局，其中包括更安全的指针和动态内存管理方法。

## 分配内存

`new`表达式为新对象分配内存，调用构造函数初始化该对象，并返回新分配并构造好的对象的地址。其语法是`new`关键字，后跟基类型，再后跟可选的初始化器。

`int *pointer{` `new int{42}` `};`

`std::cout << *pointer << '\n'; // 输出 42`

`*pointer = 10;                 // 将 int 值改为 10`

`new`表达式返回一个左值的地址。该左值的类型是你在`new`关键字后提供的类型。适用常规的初始化规则。如果初始化器是一组空花括号，则新分配的对象会被零初始化（参见探索 32），这意味着所有成员都被初始化为已知的零值。如果完全省略花括号，则新对象会被默认初始化，这意味着内置类型的对象将保持未初始化状态。这通常是不好的做法，因此我建议所有`new`表达式都提供初始化器，如下所示：

`int *good{new int{}}; // *good == 0`

`int *bad{new int};    // 如果读取 *bad，行为未定义`

与其他初始化器一样，如果要初始化类类型对象，且构造函数接受多个参数，请用逗号分隔参数。

`rational* piptr{new rational{355, 113}};`

如果 C++环境内存不足，无法满足`new`请求，它会抛出`std::bad_alloc`异常（在`<new>`中声明）。

一旦分配并初始化完成，动态分配的对象会一直存在，直到你使用`delete`表达式（如下一节所述）将其销毁。



## 释放内存

当程序不再需要某个通过 `new` 表达式分配的对象时，必须使用 `delete` 表达式释放该对象。其语法为 `delete` 关键字后跟指向待删除对象的指针。

`int *tmp{new int{42}};`

`// 使用 *tmp`

`delete tmp;`

删除对象后，所有指向该对象的指针都将失效。确保绝不解引用、复制或以其他方式使用这些指针是你的责任。删除对象后，你唯一能对指针变量做的就是为其赋予一个新值。

动态对象比其他对象更难处理，因为它们给作为程序员的你带来了更大的负担——你需要管理它们的生命周期。几乎任何错误都会导致未定义行为。最常见的几种错误包括：

*   在 `delete` 后使用指针
*   对同一对象多次调用 `delete`
*   程序终止前未能删除对象

大多数程序员都熟悉段错误、访问冲突等问题。如果你未能遵守这些规则，这些实际上是你可能遇到的最温和的行为。

如果能解引用前测试指针是否有效，那该多好。可惜你不能。确保程序永不解引用无效指针或试图以其他方式误用指针的唯一方法，是在编写使用指针和动态内存的程序时极度小心。这就是为什么我直到本书较晚的章节才介绍这些主题。

幸运的是，C++ 提供了一些工具来帮助你：其中之一是一种特殊的指针值，你可以将其赋给任何指针变量，表示“指向空值的指针”。你不能解引用指向空值的指针，但可以复制和赋值这些指针，最重要的是，可以将指针变量与“指向空值的指针”值进行比较。换句话说，当程序删除一个对象时，它应该将“指向空值的指针”值赋给指针变量。通过确保每个指针变量存储的是有效指针或“指向空值的指针”，你可以在解引用前安全地测试指针是否有效。

## 指向空值的指针

“指向空值的指针”称为空指针，你可以使用 `nullptr` 关键字表示空指针。使用 `nullptr` 初始化指针变量，作为赋值源或函数参数，如下所示：

`int* ptr{nullptr};`

`ptr = nullptr;`

如果用空花括号初始化指针，也会得到空指针。也就是说，以下声明是等价的：

`int* ptr1{};`

`int* ptr2{nullptr};`

我更喜欢显式表达，因此总是使用 `nullptr`。

过时的空指针

在 C++ 03 中，空指针用整数字面量 `0` 表示。在此之前，C 程序员使用 `NULL` 表示空指针。不幸的是，一些不守规矩的 C 和 C++ 程序员也在非指针表达式中使用 `NULL` 表示零。有些 C++ 程序员继续使用 `NULL` 而不是 `0`。可以想象，这导致了各种问题，从而催生了 `nullptr` 关键字的发明。

所有新代码都应使用 `nullptr`。`nullptr` 关键字的加入在清晰性上是一次重大飞跃，我甚至不遗余力地修改旧代码以使用 `nullptr`。通常，我不会对现有的、能正常运行的代码进行修改以添加 C++ 11 特性，但 `nullptr` 是个例外。

指针变量中实际存储的位由实现定义。特别是，你不能对用于表示 `nullptr` 的位做任何假设。但无论这些位是什么，当你将指针零初始化或使用 `nullptr` 时，C++ 都会为你的环境使用正确的地址。

关于空指针，你还有另一个保证：无论 C++ 环境使用什么值来表示它们，任何真实对象的地址都不会等于该值。因此，你可以在删除对象后将空指针赋给变量，以此标记该指针对象不再指向任何内容。

`int* ptr{new int{42}};`

`delete ptr;`

`ptr = nullptr;`

一个良好的编程实践是确保没有指针变量保留无效值。将 `nullptr` 赋给指针变量是实现这一目标的一种方法。

一种常见惯用法是利用短路求值（探索 12）来测试空指针，如果指针非空，则使用它。

`if (ptr != nullptr and ptr->needs_work())`

`do_work(ptr);`

C++ 新手经常问的一个问题是，为什么编译器不生成代码，在 `delete` 表达式的操作中自动赋值空指针。有两个关键原因。

*   `delete` 表达式接受右值作为参数，不一定是可修改的指针。因此，它可能没有可修改的对象。
*   程序可能有多个指针存储相同的地址。删除对象会使所有这些指针失效。`delete` 表达式无法修改所有这些指针，因为它不知道它们的存在。它只知道作为 `delete` 表达式参数的那个地址。因此，修改 `delete` 的参数并不能解决这个问题。你可以通过不复制指针来最小化这个问题的范围。

C++ 本身对空指针也有一些用途。你可以向 `delete` 表达式提供空指针值，它会安全地忽略该删除请求。如果你愿意，可以要求 `new` 表达式在无法为新对象分配足够内存时返回空指针而不是抛出异常。只需在 `new` 关键字后添加 `(std::nothrow)`，并确保检查 `new` 返回的指针。括号是必需的，`std::nothrow` 在 `<new>` 中声明。

`int *pointer{` `new (std::nothrow) int{42}` `};`

`if (pointer != nullptr)`

`// 对 pointer 执行某些操作...`

大多数程序不需要 `#include <new>`。只有当你使用 `std::nothrow` 或捕获 `std::bad_alloc` 时才需要该头文件。

如果你定义指针变量时未初始化，该变量的初始值是垃圾。这很糟糕，你是在自找麻烦——不要这样做。如果没有有效的地址作为指针的初始值，请使用 `nullptr`。


## 实现标准容器

你是否曾好奇标准容器究竟是如何工作的？例如，如果我让你实现 `std::map` 或 `std::set`，你能做到吗？完整且高质量地实现任何一个标准容器都异常困难，但掌握其基本原理并不难。

标准要求关联容器具有对数复杂度。也就是说，查找和插入操作必须具有对数性能，这几乎强制要求使用树形结构来实现。大多数标准 C++ 库都使用红黑树。快速上网搜索就能找到实现红黑树的算法——甚至包括可运行的代码。平衡树的细节掩盖了指针的有趣用法，因此我们选择一个更简单的容器：`list`。

`list` 类模板实现了一个常见的双向链表。我们从 `list` 类模板本身的简化定义开始，如清单 59-1 所示。

**清单 59-1. 定义 `list` 类模板**

`template<class T>`

`class list`

`{`

`public:`

   `list()`

  `: head_{nullptr}, tail_{nullptr}, size_{0}`

  `{}`

  `∼list() { clear(); }`

  `void clear();               ///< 删除列表中的所有节点。将大小重置为 0。`

  `void push_back(T const& x); ///< 添加到尾部。`

  `void pop_back();            ///< 从尾部删除。`

  `// 为简洁起见，省略了其他有用的函数...`

`private:`

  `class node`

  `{`

  `public:`

    `node(T const& key)`

    `: next_{nullptr}, prev_{nullptr}, value_{key}`

    `{}`

    `node* next_;`

    `node* prev_;`

    `T     value_;`

  `};`

  `node* head_;       ///< 列表的起始位置`

  `node* tail_;       ///< 列表的结束位置`

  `std::size_t size_; ///< 列表中的节点数量`

`};`

`list` 有许多插入和删除函数。为简单起见，清单 59-2 只实现了 `push_back` 和 `pop_back`。

**清单 59-2. 实现 `list::push_back` 和 `list::pop_back`**

`template<class T>`

`void list<T>::push_back(T const& x)`

`{`

    `node* n{new node{x}};`

    `if (tail_ == nullptr)`

        `head_ = tail_ = n;`

    `else`

    `{`

        `n->prev_ = tail_;`

        `tail_->next = n;`

    `}`

    `++size_;`

`}`

`template<class T>`

`void list<T>::pop_back()`

`{`

    `node* n{tail_};`

    `if (head_ == tail_)`

        `head_ = tail_ = nullptr;`

    `else`

    `{`

        `tail_ = tail_->prev_;`

        `tail_->next_ = nullptr;`

    `}`

    `--size_;`

    `delete n;`

`}`

注意 `pop_back` 如何从列表中移除节点，确保列表处于有效状态，然后释放内存。还要注意 `pop_back` 不需要将 `n` 设置为空指针。相反，函数直接返回；它没有机会引用已释放内存的地址。这两种技术有助于确保程序正确处理动态内存。

## 添加变量

现在回到你在探索 58 中开始的依赖关系示例。让我们添加一个新特性：变量。如果输入行只包含一个字符串，并且该字符串包含一个等号，那么它就是一个变量赋值。变量名在等号左边；值在右边。在这个过度简化的示例中，等号周围或变量值中不允许有空格。

一个工件可以包含一个变量引用，它由一个美元符号后跟括号中的变量名组成。变量的值会替换其所在字符串中的引用。如果变量未定义，则自动将其定义为空字符串。

`NUM=1`

`target$(NUM) source$(NUM)`

`NUM=2`

`target$(NUM) source$(NUM)`

`source1 hdrX`

`source2 hdrY`

`all target1`

`all target2`

目标 `all` 依赖于 `target1` 和 `target2`。相应地，`target1` 依赖于 `source1`，`target2` 依赖于 `source2`。最后，`source1` 依赖于 `hdrX`，`source2` 依赖于 `hdrY`。

添加一个 `expand` 函数，它接受一个字符串，展开变量，并返回结果。如果变量的展开结果包含更多的变量引用怎么办？我建议展开所有变量，并重新展开字符串，直到没有更多变量需要展开为止。`std::string` 类有许多有用的成员函数：`find()` 函数搜索子字符串或字符的首次出现，并返回子字符串的索引，或常量 `std::string::npos` 表示“未找到”。索引类型是 `std::string::size_type`。传递一个可选的第二个参数来指定搜索的起始位置。

`std::string::size_type pos{str.find('$', 4)}; // 从索引 4 开始搜索`

`substr()` 成员函数接受两个参数，一个起始位置和一个长度，并返回一个子字符串。第二个参数是可选的；省略它表示“字符串的剩余部分”。`replace()` 函数有几种形式。它用一个新字符串替换一个子字符串。传递要替换的子字符串的起始索引和长度，后跟替换字符串。

`str.replace(start, length, replacement);`

现在，使用一个全局映射来存储变量。将其命名为 `variables`。清单 59-3 展示了我对 `expand` 函数的实现。

**清单 59-3. 展开变量**

`typedef std::map<std::string, std::string> variable_map;`

`variable_map variables{};`

`std::string expand(std::string str)`

`{`

`std::string::size_type start{0}; // 从这里开始搜索`

`while (true)`

`{`

`// 查找美元符号。`

`std::string::size_type pos{str.find('$', start)};`

`if (pos == std::string::npos)`

`// 没有更多的美元符号。`

`return str;`

`if (pos == str.size() - 1 or str[pos + 1] != '(')`

`// 不是变量引用。跳过美元符号，`

`// 并继续搜索。`

`start = pos + 1;`

`else`

`{`

`std::string::size_type end{str.find(')', pos)};`

`if (end == std::string::npos)`

`// 没有右括号。`

`return str;`

`// 获取变量名。`

`std::string varname{str.substr(pos + 2, end - pos - 2)};`

`// 替换整个变量引用。`

`str.replace(pos, end - pos + 1, variables[varname]);`

`// 扫描替换文本以查找更多变量。`

`start = pos;`

`}`

`}`

`}`

现在修改输入函数，使其能够识别变量定义，解析定义以提取变量名和值，并将变量及其值存储在 `variables` 映射中。清单 59-4 展示了我如何重写 `main` 函数来解析变量定义。

**清单 59-4. 解析变量定义**

`void parse_graph(std::istream` `&` `in, dependency_graph` `&` `graph)`

`{`

`std::string line{};`

`while (std::getline(in, line))`

`{`

`std::string target_name{}, dependency_name{};`

`std::istringstream stream{line};`

`if (stream >> target_name >> dependency_name)`

`{`

`artifact* target{lookup_artifact(expand(target_name))};`

`artifact* dependency{lookup_artifact(expand(dependency_name))};`

`graph.store_dependency(target, dependency);`

`}`

`else if (not target_name.empty())`

`{`

`std::string::size_type equal{target_name.find('=')};`



`if (equal == std::string::npos)`

`// 输入行中目标没有依赖项，`

`// 因此报告错误。`

`std::cerr << "格式错误的输入：目标 " << target_name <<`

`" 后必须跟一个依赖项名称\n";`

`else`

`{`

`std::string variable_name{target_name.substr(0, equal)};`

`std::string variable_value{target_name.substr(equal+1)};`

`variables[variable_name] = variable_value;`

`}`

`}`

`// 否则忽略空行`

`}`

`}`

`int main()`

`{`

`dependency_graph graph{};`

`parse_graph(std::cin, graph);`

`try {`

`// 获取按逆序排序的工件。`

`std::vector<artifact*> sorted;`

`graph.sort(std::back_inserter(sorted));`

`// 然后按正确顺序打印工件。`

`for (auto it(sorted.rbegin()), end(sorted.rend());`

`it != end;`

`++it)`

`{`

`std::cout << (*it)->name() << '\n';`

`}`

`} catch (std::runtime_error const& ex) {`

`std::cerr << ex.what() << '\n';`

`return EXIT_FAILURE;`

`}`

`}`

现在似乎是时候将输入处理提取到自己的函数 `parse_graph` 中了。到目前为止，这些修改还没有使用动态内存，至少没有显式使用。（你认为 `std::string` 类在其实现中使用了动态内存吗？）下一步是允许为每个目标设置变量。也就是说，如果输入以目标名称开头，并且第二个字符串不是依赖项名称，而是一个变量定义，那么该定义仅适用于该目标。

`NUM=1`

`target$(NUM) SRC=1`

`target$(NUM) source$(SRC)`

`target2      source$(NUM)`

`target2      source$(SRC)`

`NUM` 变量是全局的，因此 `target2` 依赖于 `source1`。`SRC` 变量仅适用于 `target1`，因此 `target1` 依赖于 `source1`。另一方面，`target2` 依赖于 `source`，而不是 `source2`，因为 `target2` 没有 `SRC` 变量，而未知变量会展开为空字符串。

一种实现方式是为每个工件添加一个映射对象。然而，大多数工件并没有变量，因此这样做可能会造成浪费。另一种实现方式使用动态内存，并且仅当目标至少有一个变量时才分配映射。要查找目标的变量，只需在全局映射中查找。要查找依赖项的变量，首先检查目标的映射，然后检查全局映射。

随着程序的发展，目标和依赖项之间的差异越来越大。这是意料之中的，因为在现实生活中，它们是非常不同的。例如，目标会有动作，因此你可以构建它们。你可能会认为现在是重构的好时机，可以创建两个派生类：`target` 和 `dependency`。只有目标类可以拥有变量的映射。如果你决定现在进行此重构，我会给你额外加分。然而，为了保持解决方案的简单性，我将尽可能少地修改代码。

从新的 `artifact` 类开始。除了新的映射之外，添加一个 `expand` 成员函数，该函数隐藏了两级查找的细节。将你的解决方案与我的解决方案进行比较，如清单 59-5 所示。

清单 59-5. 向 `artifact` 类添加变量存储和查找功能

`#ifndef ARTIFACT_HPP_`

`#define ARTIFACT_HPP_`

`#include <chrono>`

`#include <string>`

`#include "variables.hpp"`

`class artifact`

`{`

`public:`

`typedef  std::chrono::system_clock clock;`

`artifact()`

`: name_{}, mod_time_{clock::time_point{}}, variables_{nullptr}`

`{}`

`artifact(std::string const& name)`

`: name_{name}, mod_time_{get_mod_time()}, variables_{nullptr}`

`{}`

`∼artifact()`

`{`

`delete variables_;`

`}`

`std::string const& name()     const { return name_; }`

`clock::time_point  mod_time() const { return mod_time_; }`

`std::string        expand(std::string str) const`

`{`

`return ::expand(str, variables_);`

`}`

`/// 构建一个目标。`

`/// 完成动作后（尚未实现），`

`/// 更新修改时间。`

`void build();`

`/// 查找工件的修改时间。`

`/// 如果工件不存在（因此必须构建）`

`/// 或由于任何其他原因无法获取时间，`

`/// 则返回 time_point{}。`

`clock::time_point get_mod_time()`

`{`



`// 实际程序应从操作系统获取此信息`
`// 本程序返回当前时间`
`return clock::now();`
`}`

`/// 存储每个目标（target）的变量`
`void store_variable(std::string const` `&` `name, std::string const` `&` `value)`
`{`
`if (variables_ == nullptr)`
`variables_ = new variable_map;`
`(*variables_)[name] = value;`
`}`

`private:`
`std::string name_;`
`clock::time_point mod_time_;`
`variable_map* variables_;`
`};`

`#endif // ARTIFACT_HPP_`

请注意，新的析构函数无需测试 `variables_` 变量是否被设置。该值要么是空指针，要么是某个映射（map）的地址。`delete` 表达式能处理这两种情况并做出正确操作：对空指针不做任何事，对地址则删除其内存。因此，这个析构函数易于编写和理解。

我在新的头文件 `variables.hpp` 中隐藏了一些细节，如清单 59-6 所示。

**清单 59-6. `variables.hpp` 文件**

`#ifndef VARIABLES_HPP_`
`#define VARIABLES_HPP_`
`#include <map>`
`#include <string>`
`typedef std::map<std::string, std::string> variable_map;`
`extern variable_map global_variables;`

`/// 使用局部映射和全局映射展开字符串中的变量`
`/// @param str 要展开的字符串`
`/// @param local_variables 可选的局部映射；可以为空`
`/// @return 展开后的字符串`
`std::string expand(std::string str, variable_map const* local_variables);`
`#endif // VARIABLES_HPP_`

新的 `expand` 函数的实现在 `variables.cpp` 中，如清单 59-7 所示。

**清单 59-7. `variables.cpp` 文件实现了 `expand` 函数**

`#include "variables.hpp"`
`variable_map global_variables{};`

`// 获取变量的值。首先尝试局部变量；如果未找到，`
`// 则尝试全局变量。如果仍未找到，则用空字符串定义该名称，`
`// 并返回空字符串。后续对同一名称的查找将找到空字符串。`
`// 读者练习：在首次使用未定义变量名称时打印一条消息。`
`std::string get_value(std::string const` `&` `name, variable_map const* local_variables)`
`{`
`if (local_variables != nullptr)`
`{`
`variable_map::const_iterator iter{local_variables->find(name)};`
`if (iter != local_variables->end())`
`return iter->second;`
`}`
`return global_variables[name];`
`}`

`std::string expand(std::string str, variable_map const* local_variables)`
`{`
`std::string::size_type start{0}; // 从此处开始搜索`
`while (true)`
`{`
`// 查找美元符号`
`std::string::size_type pos{str.find('$', start)};`
`if (pos == std::string::npos)`
`// 没有更多美元符号`
`return str;`
`if (pos == str.size() - 1 or str[pos + 1] != '(')`
`// 不是变量引用`
`// 跳过美元符号，继续搜索`
`start = pos + 1;`
`else`
`{`
`std::string::size_type end{str.find(')', pos)};`
`if (end == std::string::npos)`
`// 没有右括号`
`return str;`
`// 获取变量名称`
`std::string varname{str.substr(pos + 2, end - pos - 2)};`
`// 替换整个变量引用`
`std::string value{get_value(varname, local_variables)};`
`str.replace(pos, end - pos + 1, value);`
`// 在替换后的文本中扫描更多变量`
`start = pos;`
`}`
`}`
`}`

剩下的唯一任务是更新解析器。修改 `parse_graph` 函数以解析目标特定的变量。将你的解决方案与清单 59-8 中的我的方案进行比较。

**清单 59-8. 向 `parse_graph` 添加每个目标（per-target）的变量**

`void parse_graph(std::istream& in, dependency_graph& graph)`
`{`
`std::string line{};`
`while (std::getline(in, line))`
`{`
`std::string target_name{}, dependency_name{};`
`std::istringstream stream{line};`
`if (stream >> target_name >> dependency_name)`
`{`
`artifact* target{lookup_artifact(expand(target_name, 0))};`
`std::string::size_type equal{dependency_name.find('=')};`
`if (equal == std::string::npos)`
`{`
`// 这是一个依赖项规范`
`artifact* dependency{lookup_artifact(target->expand(dependency_name))};`
`graph.store_dependency(target, dependency);`
`}`
`else`
`// 这是一个目标特定的变量`
`target->store_variable(dependency_name.substr(0, equal-1),`
`dependency_name.substr(equal+1));`
`}`
`else if (not target_name.empty())`
`{`
`std::string::size_type equal{target_name.find('=')};`
`if (equal == std::string::npos)`
`// 输入行有一个目标但没有依赖项，`
`// 因此报告错误`
`std::cerr << "格式错误的输入：目标 " << target_name <<`
`" 必须后跟一个依赖项名称\n";`
`else`
`global_variables[target_name.substr(0, equal)] =`
`target_name.substr(equal+1);`
`}`
`// 否则忽略空行`
`}`
`}`



## 特殊成员函数

程序看似能运行，但仍有改进空间。按当前写法，若复制 `artifact` 类对象将触发未定义行为。为理解问题所在，请查看程序清单 59-9。

**程序清单 59-9：动态内存的简单封装**

`#include <iostream>`

`class wrapper`

`{`

`public:`

`wrapper(int x) : p_{new int{x}} {}`

`∼wrapper()                      { delete p_; }`

`int value() const               { return *p_; }`

`private:`

`int* p_;`

`};`

`void print(wrapper w)`

`{`

`std::cout << w.value() << '\n';`

`}`

`wrapper increment(wrapper w)`

`{`

`return wrapper(w.value() + 1);`

`}`

`int main()`

`{`

`wrapper w{42};`

`print(increment(w));`

`}`

请预测该程序的输出。

*   _____________________________________________________________

该行为未定义，因此我无法准确预测它在您系统上的表现。最可能的情况是程序因某种内存违规而崩溃。也有可能程序运行后没有任何可见的失败迹象，甚至可能打印出看似随机的数值（而非 43）。

那么问题出在哪里？构造函数分配了一个 `int`；析构函数删除一个 `int`；看起来一切正确。问题出在复制构造函数上。

> “什么复制构造函数？”你问道。“编译器为你创建的复制构造函数。”我回答。“哦，那个复制构造函数啊。”你恍然大悟地回应。

编译器会隐式为你编写复制构造函数、赋值运算符、析构函数等，执行逐成员复制、赋值和销毁（以及其他操作）。在本例中，复制构造函数忠实地复制了 `p_` 数据成员。因此，原始对象和副本都包含相同的指针。先被销毁的对象会释放内存，导致另一个对象持有悬空指针——一个无效指针。当那个对象被销毁时，它会再次尝试删除 `p_`，但该内存已被释放。多次删除同一地址属于未定义行为（除非后续的 `new` 表达式恰好返回了同一地址）。

解决此类问题的一种方法是禁止复制，正如你在探索 33 中学到的：

`class nocopy {`

`public:`

`nocopy(int x) : p_{new int{x}} {}`

`∼nocopy()                      { delete p_; }`

`nocopy(nocopy const&) = delete;`

`void operator=(nocopy const&) = delete;`

`private:`

`int* p_;`

`};`

另一方面，这意味着你无法复制或赋值这些对象，这有些局限。另一种解决方案是进行深拷贝——即分配并复制动态内存。程序清单 59-10 展示了将此方案应用于程序清单 59-9 的结果。

**程序清单 59-10：进行深拷贝**

`#include <iostream>`

`class wrapper`

`{`

`public:`

`wrapper(int x)            : p_{new int{x}}         {}`

`wrapper(wrapper const& w) : p_{new int{w.value()}} {}`

`∼wrapper()                        { delete p_; }`

`wrapper& operator=(wrapper w)`

`{`

`swap(w);`

`return *this;`

`}`

`void swap(wrapper& w)`

`{`

`int* tmp{w.p_};`

`w.p_ = p_;`

`p_ = tmp;`

`}`

`int value() const                 { return *p_; }`

`private:`

`int* p_;`

`};`

`void print(wrapper w)`

`{`

`std::cout << w.value() << '\n';`

`}`

`wrapper increment(wrapper w)`

`{`

`return wrapper{w.value() + 1};`

`}`

`int main()`

`{`

`wrapper w{42};`

`print(increment(w));`

`}`

赋值运算符的实现很有趣，不是吗？实现该运算符有多种方式。`swap` 惯用法具有简洁的优点。标准库为标准容器定义了 `swap` 函数，任何像样的库都会将 `swap` 实现为轻量级、快速的函数（如果容器允许的话）。通常，这些 `swap` 函数的工作方式类似于 `wrapper::swap`：它们复制几个指针。赋值运算符的巧妙之处在于，它通过值（而非引用）接收参数。编译器使用复制构造函数创建赋值源对象的副本；然后 `swap` 函数将当前的 `p_` 值与副本进行交换。赋值运算符返回后，副本将被释放，从而清理原始指针，使对象拥有赋值源的深拷贝——这正是你想要的结果。这不是最优的实现，但在你通过后续探索学到更多之前，它简单且足够。

深拷贝在某些情况下很好，但在其他情况下则很浪费。伪 `make` 程序永远不应该复制 `artifact` 对象。程序中的每个 `artifact` 对象代表现实世界中的一个单独工件，现实世界不会凭空复制，因此程序也不应如此。相反，你可以将真实对象从一个地方移动到另一个地方。那么，为什么不在程序中移动 `artifact` 对象呢？这正是下一个探索的主题。



## 临时对象

历史上，临时对象曾是不必要数据拷贝的常见来源。例如，假设你有一个字符串向量，并希望将一个字符串追加到向量末尾。向量会分配一个数组来存储其数据（具体细节将在探索 62 中说明）。在 C++ 03 及许多其他语言中，向量类会确保有足够空间，然后将字符串拷贝到向量中。如果向量没有足够空间容纳新对象，它必须通过分配一个更大的新数组来腾出空间，然后将所有字符串从旧数组拷贝到新数组中。

减少拷贝的一种方法是在向量中仅存储指针。拷贝指针很快，但这需要为每个对象进行动态内存分配。在栈上创建对象比使用动态内存快得多。

因此，目标是保留在栈上创建对象的优势，同时消除不必要的数据拷贝。例如，当向量需要扩容时，字符串会被移动到新数组中，而无需对字符串内容进行任何拷贝。当向向量末尾添加字符串时，字符串内容会被移动到向量中，无需拷贝。因此，字符串的大小无关紧要。移动一个大字符串和移动一个小字符串一样快。

关键在于编译器需要知道何时可以安全地移动数据，何时必须进行拷贝。例如，普通赋值要求对赋值源进行拷贝，以便赋值目标最终获得源的精确副本。将参数传递给函数也需要拷贝参数，除非参数被声明为引用类型。

但其他对象是临时的，编译器知道它们是临时的。编译器知道它不必从临时对象中拷贝数据。临时对象即将被销毁；它不需要保留其数据，因此数据可以移动到目标位置而无需拷贝。

为了帮助你直观理解字符串被拷贝时发生的情况，创建一个新类来包装`std::string`，并显示其拷贝构造函数和赋值运算符何时被调用。然后创建一个简单的程序，从`std::cin`读取字符串并将其添加到向量中。编写程序，并将你的程序与清单 60-1 中的程序进行比较。

**清单 60-1. 揭示字符串如何被拷贝**

`#include <iostream>`

`#include <string>`

`#include <vector>`

`class mystring : public std::string`

`{`

`public:`

`mystring() : std::string{} { std::cout << "mystring()\n"; }`

`mystring(mystring const& copy) : std::string(copy) {`

`std::cout << "mystring copy(\"" << *this << "\")\n";`

`}`

`};`

`std::vector<mystring> read_data()`

`{`

`std::vector<mystring> strings{};`

`mystring line{};`

`while (std::getline(std::cin, line))`

`strings.push_back(line);`

`return strings;`

`}`

`int main()`

`{`

`std::vector<mystring> strings{};`

`strings = read_data();`

`}`

（我将初始化风格改回了 C++ 03，这样你可以尝试用 C++ 03 和 C++ 11 编译并运行程序，纯粹为了好玩。如果你无法将编译器切换到旧模式，也没关系。本探索是关于 C++ 11 的，历史回顾只是为了娱乐。）

尝试用几行输入运行程序。每个字符串被拷贝了多少次？______。程序在`push_back()`中将`line`拷贝到向量中。当编译器将`strings`变量返回给调用者时，它知道不必拷贝向量，而是可以移动它。因此，你不会在那里得到额外的拷贝（除非你尝试了 C++ 03 实验，并看到整个向量被拷贝）。

我们如何减少字符串被拷贝的次数？`line`变量存储临时数据。程序在调用`push_back()`后没有理由保留`line`中的值。因此，我们知道将字符串内容从`line`移动到`data`中是安全的。调用`std::move()`告诉编译器它可以移动字符串到向量中。你还需要为`mystring`添加一个移动构造函数。参见清单 60-2 中的新程序。现在每个字符串被拷贝了多少次？______。

**清单 60-2. 移动字符串而非拷贝它们**

`#include <iostream>`

`#include <string>`

`#include <utility>`

`#include <vector>`

`class mystring : public std::string`

`{`

`public:`

`mystring() : std::string() { std::cout << "mystring()\n"; }`

`mystring(mystring const& copy) : std::string(copy) {`

`std::cout << "mystring copy(\"" << *this << "\")\n";`

`}`

`mystring(mystring&& move) noexcept`

`: std::string(std::move(move)) {`

`std::cout << "mystring move(\"" << *this << "\")\n";`

`}`

`};`

`std::vector<mystring> read_data()`

`{`

`std::vector<mystring> strings;`

`mystring line;`

`while (std::getline(std::cin, line))`

`strings.push_back(std::move(line));`

`return strings;`

`}`

`int main()`

`{`

`std::vector<mystring> strings;`

`strings = read_data();`

`}`

新的构造函数用双与号（&&）声明其参数。它看起来有点像引用。注意参数不是`const`的。这是因为从对象移动数据必然需要修改该对象。最后，回顾探索 45，`noexcept`说明符告诉编译器该构造函数不会抛出异常。还要注意`mystring`构造函数调用`std::move()`将其参数移动到`std::string`构造函数中。你必须对任何命名对象调用`std::move()`，即使该对象是一个特殊的&&引用。

确切的输出取决于你的库实现，但大多数库会为向量分配少量内存，并先缓慢增长以避免浪费内存。因此，仅添加几个字符串就应该显示向量重新分配其数组。表 60-1 显示了当我提供三行输入时，清单 60-1 在 C++ 03 和 C++ 11 下编译的输出，以及清单 60-2 的输出。

**表 60-1. 清单 60-1 和清单 60-2 的输出对比**

| 清单 60-1 C++ 03 | 清单 60-1 C++ 11 | 清单 60-2 C++ 11 |
| --- | --- | --- |
| mystring() mystring copy("one") mystring copy("two") mystring copy("one") mystring copy("three") mystring copy("one") mystring copy("two") mystring copy("one") mystring copy("two") mystring copy("three") | mystring() mystring copy("one") mystring copy("two") mystring copy("one") mystring copy("three") mystring copy("two") mystring copy("one") | mystring() mystring move("one") mystring move("two") mystring move("one") mystring move("three") mystring move("two") mystring move("one") |

本探索的其余部分将解释 C++如何实现这种移动功能。



## 左值、右值及其他

回顾探索 21 的内容，表达式可分为两类：左值或右值。通俗来说，左值可以出现在赋值操作的左侧，而右值则出现在右侧。向函数传递参数与赋值类似：函数参数扮演左值的角色，而实参则是右值。

区分左值和右值的一个关键方法是，你可以获取左值的地址（使用 `operator &`）。编译器不允许你获取右值的地址，这合情合理——42 的地址是什么？

每当需要时，编译器会自动将左值转换为右值，例如，将左值作为参数传递给函数，或将左值用作赋值操作的右侧操作数。编译器将右值转换为左值的唯一情况是，当左值的类型为指向常量的引用时。例如，一个将其参数声明为 `std::string const&` 的函数可以接受一个右值 `std::string` 作为实参，此时编译器会将这个右值转换为左值。但除了这一种情况外，你无法将右值转换为左值。

在考虑对象的生命周期时，左值和右值之间的区别至关重要。你知道变量的作用域决定了它的生命周期，因此任何有名称的左值（例如变量或函数参数）的生命周期都由该名称的作用域决定。另一方面，右值是临时的。除非你将一个名称绑定到该右值（记住该名称的类型必须是常量引用），否则编译器会尽快销毁这个临时对象。

例如，在下面的表达式中，创建了两个临时的 `std::string` 对象，然后将它们传递给 `operator+` 以连接字符串。`operator+` 函数将其 `std::string const&` 参数绑定到相应的实参，从而保证这些实参至少会存活到函数返回。`operator+` 函数返回一个新的临时 `std::string`，然后将其打印到 `std::cout`：

`std::cout << std::string("concat") + std::string("enate");`

一旦 `operator+` 返回，临时的 `std::string` 对象就可以被销毁。来自 `operator+` 的临时 `std::string` 结果随后被传递给 `operator<<`，后者将其参数绑定到其实参，确保该字符串实参在函数返回前不会被销毁。在 `operator<<` 返回后，编译器可以自由地销毁连接操作产生的临时 `std::string` 结果。

`std::move()` 函数让你能够区分对象的生命周期与其包含的数据（例如构成字符串的字符或向量的元素）。该函数接受一个左值（其生命周期由作用域决定），并将其转换为右值，这样其内容就可以被视为临时的。因此，在清单 60-1 中，`line` 的生命周期由作用域决定。但在清单 60-2 中，通过调用 `std::move()`，你是在表明将 `line` 的字符串内容视为临时的是安全的。

因为 `std::move()` 将左值转换为右值，其返回类型（使用双与号）被称为右值引用。`mystring` 移动构造函数的参数也使用双与号，因此它们的类型是右值引用。单与号引用类型被称为左值引用，以便与右值引用清晰区分。

在术语上有些令人困惑的是，具有右值引用类型的表达式既属于右值表达式类别，也属于左值类别。为了稍微减少混淆，这种表达式被赋予了一个新名称：xvalue，代表“即将消亡的值”（eXpiring value）。也就是说，该表达式仍然是一个左值，可以出现在赋值操作的左侧，但它也是一个右值，因为它接近其生命周期的终点，因此你可以自由地窃取其内容。

那些不是 xvalue 的右值被赋予了一个新名称：纯右值，或 prvalue。纯右值是诸如数字字面量、算术表达式、函数调用（如果返回类型不是引用类型）等表达式。由于完全缺乏对称性，没有纯左值（pure lvalue）这一说法。相反，术语“左值”被用于指代那些不是 xvalue 的左值类别。新的术语“广义左值”（generalized lvalue，或 glvalue）适用于所有左值和 xvalue。图 60-1 描绘了新的表达式类别。

所以事实证明 `std::move()` 实际上是一个简单的函数。它接受一个左值引用作为参数，并将其转换为右值引用。这种区别对于编译器如何处理表达式很重要，但 `std::move()` 不会生成任何代码，对性能也没有影响。

![A978-1-4302-6194-0_60_Fig1_HTML.jpg](img/A978-1-4302-6194-0_60_Fig1_HTML.jpg)

图 60-1.

表达式类别

总结如下：

*   调用返回左值引用类型的函数会返回一个类别为左值的表达式。
*   调用返回右值引用类型的函数会返回一个类别为 xvalue 的表达式。
*   调用返回非引用类型的函数会返回一个类别为 prvalue 的表达式。
*   编译器将右值（xvalue 或 prvalue）实参与类型为右值引用的函数参数匹配。它将左值实参与左值引用匹配。
*   一个命名对象的类别是左值，即使该对象的类型是右值引用。
*   当你想要从实参移动数据时，使用右值引用类型（使用双与号）声明参数。
*   当你想要从左值移动数据时，调用 `std::move()` 作为赋值操作的源，或将其作为参数传递给函数。这会将左值引用转换为右值引用。



## 实现移动语义

为 `mystring` 类实现构造函数很容易，因为它只需将其参数移动到基类的移动构造函数中。但像 `std::string` 或 `std::vector` 这样的类是如何实现移动功能的呢？回到清单 59-5 中的 `artifact` 类。正如你在探索 59 末尾所学到的，由于 `variables_` 指针的存在，复制 `artifact` 会导致未定义行为。但移动 `artifact` 应该是可行的。思考一下如何移动一个 `artifact`。具体来说，需要移动什么？如何移动？

移动名称很容易，因为 `std::string` 已经知道如何移动自身。棘手的是 `variables_` 成员，它是一个指针。好吧，其实并不棘手：一个指针只有一个所有者，所以在移动它之后，将移动源中的 `variables_` 设置为 `nullptr`。尝试为 `artifact` 类编写一个移动构造函数。然后将你的解决方案与清单 60-3 中的我的方案进行比较。

**清单 60-3. 为 `artifact` 类添加移动构造函数**

`class artifact {`

`public:`

   `typedef std::chrono::system_clock clock;`

   `artifact(artifact&& source) noexcept`

   `: name_{std::move(source.name_)}`,

     `mod_time_{std::move(source.mod_time_)}`,

     `variables_{source.variables_}`

   `{`

      `source.variables_ = nullptr;`

   `}`

   `artifact& operator=(artifact&& source) noexcept`

   `{`

      `delete variables_;`

      `variables_ = source.variables_;`

      `source.variables_ = nullptr;`

      `name_ = std::move(source.name_);`

      `mod_time_ = std::move(source.mod_time_);`

      `return *this;`

   `}`

   `... artifact 的其余部分 ...`

`};`

将 `variables_` 指针从源对象复制到目标对象，然后将源指针设置为 `nullptr`。这样，当源对象被销毁时（这很快就会发生），它会尝试删除其变量映射，但此时其指针已为空。构造函数稍微简单一些，因为你知道是从头开始。赋值运算符必须处理 `variables_` 可能已有值的情况。因此，在从源对象移动指针之前，先删除旧的变量映射。

在实现移动构造函数和移动赋值运算符时，请务必提供 `noexcept` 说明符。这告诉编译器该函数不会抛出异常。如果你的移动函数是常规的，它们所做的只是复制一些指针，因此 `noexcept` 说明符是正确的。标准库需要知道移动构造函数不会抛出异常，这样它就可以从容器的移动构造函数（也是 `noexcept`）中调用该构造函数。下一次探索将深入探讨异常这一主题。

## 右值还是左值？

所有这些 `xyz` 值可能会让人感到困惑。为了帮助你理解发生了什么，清单 60-4 展示了许多不同的表达式作为参数传递给重载的 `print()` 函数。

**清单 60-4. 检查表达式类别**

`#include <iostream>`

`#include <utility>`

`void print(std::string&& move)`

`{`

   `std::cout << "move: " << std::move(move) << '\n';`

`}`

`void print(std::string const& copy)`

`{`

   `std::cout << "copy: " << copy << '\n';`

`}`

`int main()`

`{`

   `std::string a{"a"}, b{"b"}, c{"c"};`

  `print(a);`

  `print(a + b);`

  `print(std::move(a));`

  `print(std::move(a + b));`

  `print(a + std::move(b));`

  `print(a + b + c);`

`}`

预测输出结果。

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

当我运行该程序时，得到以下输出：

> `copy: a` `move: ab` `move: a` `move: ab` `move: ab` `move: c`

确切的输出取决于你的标准库。在 `std::move` 之后，参数的值是由实现定义的。字符串通常为空，但并非总是如此。因此，你的输出可能会有所不同。

## 特殊成员函数

当你编写移动构造函数时，还应该编写移动赋值运算符，反之亦然。你还必须考虑是否以及如何编写复制构造函数和复制赋值运算符。编译器会通过隐式编写默认实现或删除特殊成员函数来帮助你。本节将更深入地探讨编译器的隐式行为以及编写你自己的特殊成员函数（构造函数、赋值运算符和析构函数）的指南。

编译器可以隐式创建以下任意或全部函数：

*   默认构造函数，例如 `name()`
*   复制构造函数，例如 `name(name const&)`
*   移动构造函数，例如 `name(name&&)`
*   复制赋值运算符，例如 `name& operator=(name const&)`
*   移动赋值运算符，例如 `name& operator=(name&&)`
*   析构函数，例如 `~name()`

一个好的指导原则是，如果你编写了这些特殊函数中的任何一个，就应该编写所有函数。你可能认为编译器的隐式函数正是你想要的，在这种情况下，你应该使用 `=default` 显式声明。这有助于维护代码的人了解你的意图。如果你知道编译器会抑制某个特殊成员，请使用 `= delete` 显式注明。

如你所知，如果你显式编写了任何构造函数，编译器会删除其隐式默认构造函数。隐式默认构造函数会使指针未初始化，因此如果你有任何指针类型的数据成员，你应该编写自己的默认构造函数来将指针初始化为 `nullptr`，或者删除默认构造函数。

如果你显式提供了移动构造函数或移动赋值运算符，编译器会删除其复制构造函数和复制赋值运算符。因此，你知道复制 `artifact` 类是不安全的。在实现移动构造函数后，你不需要复制构造函数，编译器会自动满足要求并抑制复制构造函数和复制赋值运算符。

如果你显式提供了以下任何特殊成员函数：移动赋值、复制构造函数、复制赋值或析构函数，编译器会删除其移动构造函数。

如果你显式提供了以下任何特殊成员函数：移动构造函数、复制构造函数、复制赋值或析构函数，编译器会删除移动赋值运算符。

编译器的默认行为是确保安全。如果所有数据成员和基类都允许，它会隐式创建复制和移动函数。但是，如果你开始编写自己的特殊成员，编译器会假定你最了解情况，并抑制任何可能不安全的操作。然后由你来添加对你的类有意义的特殊成员。当编译器隐式提供任何特殊成员函数时，它也会在安全且正确的情况下提供 `noexcept` 说明符，也就是说，当所有数据成员和基类也都声明该函数为 `noexcept`（或者是内置类型）时。

每当一个类分配动态内存时，你必须考虑所有特殊成员函数。确保指针类型的数据成员始终被初始化。确保移动构造函数和赋值运算符正确地将源指针设置为 `nullptr`。如果你必须实现复制构造函数或复制赋值运算符，请实现适当的深拷贝，或者以其他方式确保两个对象不会同时持有同一个指针。确保类分配的所有内容都被删除。

数据成员的要求适用于该类。因此，如果某个数据成员缺少复制构造函数，那么编译器会抑制包含该数据成员的类的隐式复制构造函数。毕竟，如果无法复制所有成员，它又怎能复制该类呢？移动函数也是如此。



如你所见，动态内存涉及许多复杂情况。下一节探索将介绍更多复杂情况——即异常。异常极大地增加了正确管理动态内存的难度，因此请务必密切关注。（不过别担心，到第 63 节探索时，你将学会如何处理所有这些复杂情况，从而轻松使用指针。）

