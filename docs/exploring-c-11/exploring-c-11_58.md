# 58. 指针

摘要

很少有主题能像指针一样，给程序员（尤其是 C++ 新手）带来如此多的困惑。指针是必要的、强大的、多功能的，但也可能是危险的，并且是许多错误的根本原因，因此它既是祸根也是福音。指针在许多标准库功能的背后辛勤工作，任何严肃的应用程序或库都不可避免地会以某种方式使用指针。只要小心谨慎地使用，指针将成为你 C++ 程序员工具箱中不可或缺的工具。

很少有主题能像指针一样，给程序员（尤其是 C++ 新手）带来如此多的困惑。指针是必要的、强大的、多功能的，但也可能是危险的，并且是许多错误的根本原因，因此它既是祸根也是福音。指针在许多标准库功能的背后辛勤工作，任何严肃的应用程序或库都不可避免地会以某种方式使用指针。只要小心谨慎地使用，指针将成为你 C++ 程序员工具箱中不可或缺的工具。

## 一个编程问题

在深入探讨语法和语义之前，请考虑以下问题。现实中的 C++ 项目通常包含多个源文件，每个源文件又包含多个头文件。在你工作期间，你会多次编译和重新编译项目。每次编译时，最好只重新编译那些已更改的文件，或者包含已更改头文件的文件。不同的开发环境有不同的工具来决定重新编译哪些文件。IDE 通常自行做出这些决定；在其他环境中，像 `make`、`jam` 或 `scons` 这样的独立工具会检查项目中的文件，并决定哪些需要重新编译。

在本探索及后续探索中要解决的问题是，编写一个简单的工具，用于决定编译哪些文件并假装编译它们。（实际调用外部程序超出了本书的范围，因此你不会学习如何编写一个完整的构建工具。）

基本思想很简单：要生成一个可执行程序，你必须将源文件编译成目标文件，并将目标文件链接起来形成程序。可执行程序依赖于目标文件，而目标文件又依赖于源文件。另一种术语将程序称为目标，目标文件是其依赖项。反过来，一个目标文件也可以是一个目标，其依赖项是源文件及其包含的头文件。

如你所知，要将单个源文件编译成单个目标文件，编译器可能需要读取许多额外的头文件。这些头文件中的每一个都是目标文件的依赖项。因此，一个头文件可以是许多目标文件的依赖项。用更专业的术语来说，目标和依赖项形成了一个有向无环图（DAG），我将其称为依赖图。

注意

循环图，例如 A 依赖于 B，B 又依赖于 A，在现实世界中是一个坏主意，通常表明设计有缺陷或考虑不周。为简单起见，在本探索及后续探索中，我将忽略这种错误情况。

任何参与过大型项目的人都知道，依赖图可能变得极其复杂。某些头文件可能由其他程序生成，因此头文件是目标，生成程序是其依赖项，而生成程序本身又是目标，拥有自己的依赖项。

IDE 和像 `make` 这样的程序会分析依赖图，并确定必须首先构建哪些目标，以确保每个目标的依赖项都得到满足。因此，如果 A 依赖于 B，B 依赖于 C，那么 `make` 必须首先构建 C（如果它是一个目标），然后是 B，最后是 A。`make` 用来确定构建目标的正确顺序的关键算法是拓扑排序。

拓扑排序并未包含在许多计算机科学专业学生的典型算法课程中。该算法也没有出现在许多教科书中。然而，任何全面的算法书籍都包含拓扑排序。

注意

关于拓扑排序的一本好书是《算法导论（第三版）》，作者是 T. H. Cormen、C. E. Leiserson 和 R. L. Rivest（MIT Press，2009 年）。我的解决方案实现了练习 22.4-5。

C++ 标准库不包含拓扑排序算法，因为它不是一个顺序算法。它作用于图，而 C++ 库没有标准的图类。（Boost 有一个包含拓扑排序的图库，但为了确保每个人都能使用本探索，我们将编写自己的拓扑排序函数。）



我们将通过编写一个伪`make`程序来开始本次探索——即一个读取 makefile 的程序：该文件描述了一组目标及其依赖关系，程序会执行拓扑排序以确定构建目标的顺序，并按正确的构建顺序打印出这些目标。为了简化程序，我们将输入限制为一个文本文件，该文件以字符串对的形式声明依赖关系，每行文本包含一对字符串。第一个字符串是目标名称，第二个字符串是依赖项名称。如果一个目标有多个依赖项，输入文件必须在多行中列出该目标，每行一个依赖项。一个目标可以是另一个目标的依赖项。输入文件中行的顺序并不重要。目标是编写一个程序，按顺序打印出目标，以便类似`make`的程序能够先构建第一个目标，并按顺序进行，从而确保所有目标在作为依赖项被需要之前都已构建完成。

为了帮助澄清术语，我将工件（artifact）定义为可以是目标、依赖项或两者兼有的字符串。如果你已经了解拓扑排序的算法，现在就可以直接实现该程序。否则，请继续阅读以了解`topological_sort`的一种实现方式。为了表示依赖关系图，我们使用一个集合的映射（map of sets）。映射的键是依赖项，值是将该键列为依赖项的目标集合。这看起来与你通常组织目标和依赖项的方式相反，但正如你在清单 58-1 中所见，它使得拓扑排序的实现变得相当简单。由于`topological_sort`函数是可重用的，因此它是一个模板函数，并且使用节点（node）而非工件、目标和依赖项来工作。

清单 58-1. 有向无环图的拓扑排序

`#ifndef TOPOLOGICAL_SORT_HPP_`

`#define TOPOLOGICAL_SORT_HPP_`

`#include <deque>`

`#include <stdexcept>`

`/// topological_sort() 的辅助函数。`

`/// 查找图中所有没有入边的节点，`

`/// 即值为空的节点。将每个这样的节点从图中移除`

`/// 并添加到集合 @p nodes 中。`

`/// @param[in,out] graph 节点/集合对的映射`

`/// @param[in,out] nodes 没有入边的节点队列`

`template<class Graph, class Nodes>`

`void topsort_clean_graph(Graph& graph, Nodes& nodes)`

`{`

`for (auto iter(graph.begin()), end(graph.end()); iter != end;)`

`{`

`if (iter->second.empty())`

`{`

`nodes.push_back(iter->first);`

`graph.erase(iter++);  // 在 erase 使迭代器失效前先推进迭代器`

`}`

`else`

`++iter;`

`}`

`}`

`/// 有向无环图的拓扑排序。`

`/// 图是一个以节点为键、节点集合为值的映射。`

`/// 边从值指向键。排序后的节点列表`

`/// 以逆序复制到输出迭代器中。`

`/// @param graph 图`

`/// @param sorted 输出迭代器`

`/// @throws std::runtime_error 如果图中包含环`

`/// @pre Graph::key_type == Graph::mapped_type::key_type`

`template<class Graph, class OutIterator>`

`void topological_sort(Graph graph, OutIterator sorted)`

`{`

`std::deque<typename Graph::key_type> nodes{};`

`// 从没有入边的节点集合开始。`

`topsort_clean_graph(graph, nodes);`

`while (not nodes.empty())`

`{`

`// 取出第一个要处理的节点，将其输出到 sorted，`

`// 并从图中移除。`

`typename Graph::key_type n{nodes.front()};`

`nodes.pop_front();`

`*sorted = n;`

`++sorted;`

`// 从图中擦除 n`

`for (auto& node : graph)`

`{`

`node.second.erase(n);`

`}`

`// 移除 n 后，找到任何不再`

`// 有入边的节点。`

`topsort_clean_graph(graph, nodes);`

`}`

`if (not graph.empty())`

`throw std::invalid_argument("依赖关系图中包含环");`

`}`

`#endif // TOPOLOGICAL_SORT_HPP_`



现在你已经有了 `topological_sort` 函数，请实现一个伪 `make` 程序，用于读取和解析输入、构建依赖图、调用 `topological_sort` 并打印排序结果。保持简单，将工件（目标和依赖项）视为字符串。因此，依赖图是一个映射，键类型为 `std::string`，值类型为 `std::set<std::string>`。将你的解决方案与清单 58-2 进行对比。

清单 58-2. 伪 `make` 程序初稿

`#include <algorithm>`

`#include <cstdlib>`

`#include <iostream>`

`#include <iterator>`

`#include <sstream>`

`#include <stdexcept>`

`#include <string>`

`#include <unordered_map>`

`#include <unordered_set>`

`#include <vector>`

`#include "topological_sort.hpp"`

`typedef std::string artifact; ///< 一个目标、依赖项，或两者皆是`

`class dependency_graph`

`{`

`public:`

`typedef std::unordered_map<artifact, std::unordered_set<artifact>> graph_type;`

`void store_dependency(artifact const& target, artifact const& dependency)`

`{`

`graph_[dependency].insert(target);`

`graph_[target]; // 确保 target 存在于图中`

`}`

`graph_type const& graph() const { return graph_; }`

`template<class OutIter>`

`void sort(OutIter sorted)`

`const`

`{`

`topological_sort(graph_, sorted);`

`}`

`private:`

`graph_type graph_;`

`};`

`int main()`

`{`

`dependency_graph graph{};`

`std::string line{};`

`while (std::getline(std::cin, line))`

`{`

`std::string target{}, dependency{};`

`std::istringstream stream{line};`

`if (stream >> target >> dependency)`

`graph.store_dependency(target, dependency);`

`else if (not target.empty())`

`// 输入行有一个目标但没有依赖项，`

`// 因此报告错误。`

`std::cerr << "格式错误的输入：目标 " << target <<`

`" 后面必须跟一个依赖项名称\n";`

`// 否则忽略空行`

`}`

`try {`

`// 获取工件。排序会以逆序存储它们。`

`std::vector<artifact> sorted{};`

`graph.sort(std::back_inserter(sorted));`

`// 然后按正确顺序打印它们。`

`std::copy(sorted.rbegin(), sorted.rend(),`

`std::ostream_iterator<artifact>(std::cout, "\n"));`

`} catch (std::runtime_error const& ex) {`

`std::cerr << ex.what() << '\n';`

`return EXIT_FAILURE;`

`}`

`}`

那么，DAG 和拓扑排序与本次探索的主题有什么关系呢？我想你永远不会问这个问题。让我们通过让问题稍微更现实一些，来构建一个稍微复杂一点的问题。

一个真正的 `make` 程序必须跟踪关于工件的更多信息，特别是其最后修改时间。如果任何依赖项比目标更新，目标还会有一个要执行的操作列表。因此，用类来表示工件比用字符串更有意义。你可以根据 `make` 程序的需要，向该类添加任何功能。

标准 C++ 没有任何用于查询文件修改时间的函数。目前，我们暂且回避这个问题，为每个工件虚构一个时间。当前的重要任务是将附加信息与工件关联起来。`<chrono>` 头文件声明了一个时间类型，其限定名称相当冗长：

`std::chrono::system_clock::time_point`

忽略操作，你可以像清单 58-3 所示那样定义 `artifact` 类型。

清单 58-3. 工件的新定义

`#ifndef ARTIFACT_HPP_`

`#define ARTIFACT_HPP_`

`#include <chrono>`

`#include <string>`

`class artifact`

`{`

`public:`

`typedef  std::chrono::system_clock clock;`

`artifact() : name_{}, mod_time_{clock::time_point{}} {}`

`artifact(std::string const& name)`

`: name_{name}, mod_time_{get_mod_time()}`

`{}`

`std::string const& name()     const { return name_; }`

`clock::time_point  mod_time() const { return mod_time_; }`

`/// 构建一个目标。`

`/// 完成操作后（尚未实现），`

`/// 更新修改时间。`

`void build();`

`/// 查找工件的修改时间。`

`/// 如果工件不存在（因此必须构建）或由于任何其他原因`

`/// 无法获取时间，则返回 time_point{}。`



`/// 另请参阅 boost::file_system::last_write_time。`

`clock::time_point get_mod_time()`

`{`

`// 实际程序应从操作系统获取此信息。`

`// 本程序返回当前时间。`

`return clock::now();`

`}`

`private:`

`std::string name_;`

`clock::time_point mod_time_;`

`};`

`#endif // ARTIFACT_HPP_`

现在我们遇到了一个问题。在这个程序的第一版中，两个字符串指向同一个工件，是因为它们的内容相同。名为“program”的目标与名为“program”的依赖项是同一个工件，因为它们的拼写相同。当工件不再仅仅是一个字符串时，这种方案就失效了。当你构建一个目标并更新其修改时间时，你希望该工件的所有使用之处都能得到更新。也就是说，工件名称的每一次使用都必须与该名称对应的单个工件对象相关联。

有什么想法吗？以你目前对 C++ 的理解，这是可以做到的，但你可能需要停下来思考一下。

需要提示吗？将所有工件存储在一个大向量中如何？然后创建一个依赖图，其中包含指向该向量的索引，而不是工件名称。试试看。用清单 58-3 中的新 `artifact.hpp` 头文件重写清单 58-2 中的程序。当从输入文件中读取工件名称时，在所有工件的向量中查找该名称。如果工件是新的，则将其添加到末尾。在依赖图中存储向量索引。通过查找向量中的数字来打印最终列表。将你的解决方案与清单 58-4 进行比较。

清单 58-4. 第二版，为工件添加修改时间

`#include <algorithm>`

`#include <cstdlib>`

`#include <iostream>`

`#include <iterator>`

`#include <sstream>`

`#include <stdexcept>`

`#include <string>`

`#include <unordered_map>`

`#include <unordered_set>`

`#include <vector>`

`#include "artifact.hpp"`

`#include "topological_sort.hpp"`

`typedef std::size_t artifact_index;`

`class dependency_graph`

`{`

`public:`

`typedef std::unordered_map<artifact_index, std::unordered_set<artifact_index>> graph_type;`

`void store_dependency(artifact_index target, artifact_index dependency)`

`{`

`graph_[dependency].insert(target);`

`graph_[target]; // 确保 target 存在于图中`

`}`

`graph_type const& graph() const { return graph_; }`

`template<class OutIter>`

`void sort(OutIter sorted)`

`const`

`{`

`topological_sort(graph_, sorted);`

`}`

`private:`

`graph_type graph_;`

`};`

`std::vector<artifact> artifacts{};`

`artifact_index lookup_artifact(std::string const` `&` `name)`

`{`

`auto iter( std::find_if(artifacts.begin(), artifacts.end(),`

`` `&` `name { return a.name() == name; })`

`);`

`if (iter != artifacts.end())`

`return iter - artifacts.begin();`

`// 未找到工件，因此将其添加到末尾。`

`artifacts.push_back(artifact{name});`

`return artifacts.size() - 1;`

`}`

`int main()`

`{`

`dependency_graph graph{};`

`std::string line{};`

`while (std::getline(std::cin, line))`

`{`

`std::string target_name{}, dependency_name{};`

`std::istringstream stream{line};`

`if (stream >> target_name >> dependency_name)`

`{`

`artifact_index target{lookup_artifact(target_name)};`

`artifact_index dependency{lookup_artifact(dependency_name)};`

`graph.store_dependency(target, dependency);`

`}`

`else if (not target_name.empty())`

`// 输入行有目标但没有依赖项，`

`// 因此报告错误。`

`std::cerr << "格式错误的输入：目标 " << target_name <<`

`", 必须后跟依赖项名称\n";`

`// 否则忽略空行`

`}`

`try {`

`// 以逆序获取排序后的工件索引。`

`std::vector<artifact_index> sorted{};`

`graph.sort(std::back_inserter(sorted));`

`// 然后按正确顺序打印工件。`

`for (auto it(sorted.rbegin()), end(sorted.rend());`

`it != end;`

`++it)`

`{`

`std::cout << artifacts.at(*it).name() << '\n';`

`}`

`} catch (std::runtime_error const& ex) {`

`std::cerr << ex.what() << '\n';`

`return EXIT_FAILURE;`

`}`

`}`

注意

如果你担心线性查找的性能问题，恭喜你思维敏锐。不过别担心，因为在本探索过程中，程序会不断发展和演变，我们会在完成之前消除这个性能问题。

嗯，这样是可行的，但很丑陋。通过索引查找是一种草率的编程方式。更好的做法是直接在图中存储对 `artifact` 对象的引用。啊，问题就在这里。你不能在标准容器中存储引用。容器是用来存储对象的——真正的对象。容器必须能够复制和赋值容器中的元素，但它无法对引用执行这些操作。复制一个引用实际上会复制它所引用的对象。引用不是一个程序可以操作的一等实体。

如果 C++ 有一个语言特性，它像引用一样工作，但允许你复制和赋值引用本身（而不是所引用的对象），那岂不是很好？让我们假设我们正在发明 C++ 语言，并且必须添加这个语言特性。



## 解决方案

让我们设计一种新的语言特性来解决这个编程问题。这个新特性类似于引用，但允许与标准容器一起使用。我们称其为 flex-ref，即“灵活引用”的缩写。

如果 `a` 和 `b` 都是指向 `int` 类型的 flex-ref，那么语句

`a = b;`

意味着 `a` 的值被改变，使得 `a` 现在指向 `b` 所引用的同一个 `int` 对象。将 `a` 作为参数传递给函数时，传递的是 `a` 的值，因此如果函数为 `a` 赋了新值，该更改仅对函数局部有效（就像其他任何函数参数一样）。然而，通过使用合适的运算符，函数可以获取 `a` 所引用的 `int` 对象，并读取或修改该 `int` 对象。

你需要一种方法来获取被引用的值，因此我们必须发明一个新运算符。从迭代器中寻找灵感：给定一个迭代器，一元 `*` 运算符返回迭代器所引用的元素。让我们对 flex-ref 使用相同的运算符。因此，以下代码会打印 `a` 所引用的 `int` 值：

`std::cout << *a;`

秉承 `*` 运算符的精神，声明 flex-ref 时使用 `*`，就像使用 `&` 声明引用一样。

`int *a, *b;`

声明容器时使用相同的语法。例如，声明一个指向 `int` 类型的 flex-ref 向量。

`std::vector<int*> vec;`

`vec.push_back(a);`

`b = vec.front();`

剩下的就是提供一种让 flex-ref 引用对象的方法。为此，让我们从普通引用中寻找灵感，并使用 `&` 运算符。假设 `c` 是 `int` 类型，以下代码使 `a` 引用 `c`：

`a = &c;`

你现在应该已经猜到了，flex-ref 就是指针。变量 `a` 和 `b` 被称为“指向 `int` 的指针”。指针是一个货真价实的左值。它占用内存。存储在该内存中的值是其他左值的地址。你可以自由更改存储在该内存中的值，这会使指针指向不同的对象。

指针可以指向 `const` 对象，也可以本身是 `const` 指针，或者两者兼具。以下展示了指向 `const int` 的指针：

`int const* p;`

`p = &c;`

定义一个 `const` 指针——即指针本身是 `const` 的，因此不能作为赋值的目标，但解引用后的对象可以作为赋值目标。

`int * const q{&c};`

`*q = 42;`

与任何 `const` 对象一样，你必须提供一个初始化器，并且不能修改该指针。但是，你可以修改指针所指向的对象。

你可以定义指向指针的引用，就像你可以定义指向任何对象（除了另一个引用）的引用一样。

`int const*&r{p};`

像阅读任何其他声明一样阅读这个声明：首先找到声明符 `r`。然后从内向外阅读声明。向左看，看到 `&`，告诉你 `r` 是一个引用。向右是初始化器 `{p}`；`r` 是对 `p` 的引用（`r` 是对象 `p` 的另一个名称）。继续向左，看到 `*`，所以 `r` 是指向指针的引用。然后看到 `const`，因此你知道 `r` 是指向 `const` 某物的指针的引用。最后，`int` 告诉你 `r` 是指向 `const int` 的指针的引用。因此，初始化器是有效的，因为它的类型是指向 `int` 的指针。

反过来呢？你能定义指向引用的指针吗？简短的回答是：不能。指向引用的指针与指向引用的引用一样没有意义。引用和指针必须引用或指向一个真实的对象。当你对引用使用 `&` 运算符时，你得到的是被引用对象的地址。

你可以定义指向指针的指针。或者指向指针的指针的指针……只需跟踪指针的确切类型即可。编译器确保你只分配正确类型的表达式，如下所示：

`int x;`

`int *y;`

`int **z;`

`y = &x;`

`z = &y;`

尝试 `z = &x` 和 `y = z`。会发生什么？

*   _____________________________________________________________

因为 `x` 的类型是 `int`，`&x` 的类型是 `int*`；`y` 的类型也是 `int*`，所以你可以将 `&x` 赋值给 `y`，但不能赋值给类型为 `int**` 的 `z`。类型必须匹配，因此你也不能将 `z` 赋值给 `y`。

我花了很长时间才讲到重点，但现在你可以看到指针如何帮助解决编写依赖图的问题。然而，在深入代码之前，让我们花点时间澄清一些术语。

## 地址与指针

程序员对细节一丝不苟。我们日常使用的编译器和其他工具迫使我们如此。因此，让我们绝对清楚地理解地址和指针。

地址是一个内存位置。用 C++ 的术语来说，它是一个右值，因此你不能修改或赋值给一个地址。当程序获取一个对象的地址（使用 `&` 运算符）时，结果在该对象的生命周期内是一个常量。像其他所有右值一样，C++ 中的地址有一个类型，该类型必须是指针类型。

指针类型更准确地应称为地址类型，因为该类型所表示的值范围是地址。尽管如此，指针类型这个术语更为常见，因为指针对象具有指针类型。

指针类型可以表示多级间接引用——它可以表示指向指针的指针，或指向指针的指针的指针，等等。你必须用星号声明每一级指针间接引用。换句话说，`int*` 是“指向 `int` 的指针”类型，而 `int**` 是“指向 `int` 的指针的指针”。

指针是一个具有指针类型的左值。指针对象，像任何对象一样，在内存中有一个位置，程序可以在其中存储一个值。该值的类型必须与指针的类型兼容；该值必须是正确类型的地址。



## 依赖图

现在让我们回到依赖图。图中可以存储指向构件的指针。每个外部文件对应程序中的一个`artifact`对象。该构件在图中可以有多个节点指向它。如果你更新了该构件，所有指向它的节点都会看到更新。因此，当构建规则更新一个构件时，文件的修改时间可能会改变。图中该构件的所有节点会立即看到新的时间，因为它们都指向同一个对象。

剩下的问题就是这些构件存放在哪里。为简单起见，我建议使用一个以构件名称为键的`map`。映射的值是`artifact`对象（而非指针）。取映射中某个构件的地址，即可获得指向该构件的指针，并存入图中。请继续，不用等我。使用`topological_sort.hpp`和`artifact.hpp`头文件，重写清单 58-4，将`artifact`对象存储在映射中，并将`artifact`指针存储在图中。然后将你的解决方案与清单 58-5 进行对比。

**清单 58-5. 在依赖图中存储指针**

`#include <algorithm>`

`#include <cstdlib>`

`#include <iostream>`

`#include <iterator>`

`#include <map>`

`#include <sstream>`

`#include <stdexcept>`

`#include <string>`

`#include <unordered_map>`

`#include <unordered_set>`

`#include <vector>`

`#include "artifact.hpp"`

`#include "topological_sort.hpp"`

`class dependency_graph`

`{`

`public:`

`typedef std::unordered_map<artifact*, std::unordered_set<artifact*>> graph_type;`

`void store_dependency(artifact* target, artifact* dependency)`

`{`

`graph_[dependency].insert(target);`

`graph_[target]; // 确保 target 在图中`

`}`

`graph_type const& graph() const { return graph_; }`

`template<class OutIter>`

`void sort(OutIter sorted)`

`const`

`{`

`topological_sort(graph_, sorted);`

`}`

`private:`

`graph_type graph_;`

`};`

`std::map<std::string, artifact> artifacts{};`

`artifact* lookup_artifact(std::string const` `&` `name)`

`{`

`auto a( artifacts.find(name) );`

`if (a == artifacts.end())`

`artifacts.emplace(name, artifact{name});`

`return` `&` `artifacts[name];`

`}`

`int main()`

`{`

`dependency_graph graph{};`

`std::string line{};`

`while (std::getline(std::cin, line))`

`{`

`std::string target_name{}, dependency_name{};`

`std::istringstream stream{line};`

`if (stream >> target_name >> dependency_name)`

`{`

`artifact* target{lookup_artifact(target_name)};`

`artifact* dependency{lookup_artifact(dependency_name)};`

`graph.store_dependency(target, dependency);`

`}`

`else if (not target_name.empty())`

`// 输入行只有目标没有依赖，因此报告错误。`

`std::cerr << "格式错误的输入：目标 " << target_name <<`

`" 必须后跟一个依赖名称\n";`

`// 否则忽略空行`

`}`

`try {`

`// 以逆序获取排序后的构件。`

`std::vector<artifact*> sorted{};`

`graph.sort(std::back_inserter(sorted));`

`// 然后按正确顺序打印构件。`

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

解引用迭代器会得到一个指针。要通过指针调用`name()`成员函数，需使用箭头（`->`）运算符。关键在于`->`的优先级高于`*`，因此必须将`*it`放在括号中，以便先解引用迭代器。总体而言，该程序只需进行最小限度的修改，且这些修改大多是为了简化。随着程序变得越来越复杂（正如真实程序不可避免的那样），指针的简洁性和优雅性会愈发凸显。

标准容器非常有用，但有时程序需要对其对象进行更精细的控制。它必须按照自己的时间表创建和销毁对象，而不是在函数开始和结束时，或控制流进入或离开代码块时。下一次探索将通过引入动态内存来解决这个问题。

