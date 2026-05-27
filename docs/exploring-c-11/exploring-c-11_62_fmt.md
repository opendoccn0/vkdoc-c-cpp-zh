# 63. 智能指针

## 摘要

`std::unique_ptr` 类模板是所谓智能指针的一个例子。智能指针的行为与任何其他指针非常相似，但具有额外的特性和功能。本探索将更深入地了解 `unique_ptr` 和其他智能指针。

## 重新审视 unique_ptr

探索 61 介绍了 `unique_ptr` 作为管理动态分配对象的一种方式。`unique_ptr` 类模板重载了解引用（`*`）和成员访问（`->`）运算符，并允许你像使用指针一样使用 `unique_ptr` 对象。同时，它扩展了普通指针的行为，使得当 `unique_ptr` 对象被销毁时，它会自动删除它所持有的指针。这就是为什么 `unique_ptr` 被称为智能指针——它就像一个普通指针，只是更智能。使用 `unique_ptr` 有助于确保内存得到正确管理，即使在出现意外异常的情况下也是如此。

如果使用得当，`unique_ptr` 的关键特性是，恰好只有一个 `unique_ptr` 对象拥有某个特定的指针。你可以移动 `unique_ptr` 对象。每次移动时，移动的目标都会成为该指针的新所有者。

你也可以通过调用 `release()` 成员函数强制 `unique_ptr` 放弃对其指针的所有权。`release()` 函数返回原始指针，如下所示：

```cpp
std::unique_ptr<int> ap{new int{42}};
int* ip{ap.release()};
delete ip;
```

调用 `reset` 成员函数可以告诉 `unique_ptr` 接管一个不同的指针。`unique_ptr` 对象会控制新指针并删除其旧指针。不带参数时，`reset()` 将 `unique_ptr` 设置为空指针。

```cpp
std::unique_ptr<int> ap{new int{42}};
ap.reset(new int{10}); // 删除指向 42 的指针
ap.reset();            // 删除指向 10 的指针
```

`get()` 成员函数检索原始指针，但不影响 `unique_ptr` 的所有权。`unique_ptr` 模板还重载了解引用（`*`）和成员（`->`）运算符，使它们的工作方式与普通指针相同。这些函数不影响指针的所有权。

```cpp
std::unique_ptr<rational> rp{new rational{420, 10}};
int n{rp->numerator()};
rational r{*rp};
rational *raw_ptr{rp.get()};
```

当 `unique_ptr` 持有指向数组的指针时（即模板参数是数组类型，例如 `unique_ptr<int[]>`），它支持下标运算符，而不是 `*` 和 `->`。

为了强制执行其所有权语义，`unique_ptr` 具有移动构造函数和移动赋值运算符，但删除了其复制构造函数和复制赋值运算符。如果你在类中将 `unique_ptr` 用作数据成员，编译器会隐式删除该类的复制构造函数和复制赋值运算符。

因此，使用 `unique_ptr` 可能让你无需考虑类的析构函数，但你仍然需要考虑构造函数和赋值运算符。这是对“如果你必须处理其中一个，就必须处理所有特殊成员”这一准则的微小调整。编译器的默认行为通常是正确的，但你可能希望实现一个执行深拷贝或其他非默认行为的复制构造函数。

## 可复制的智能指针

有时，你并不想要独占所有权。在某些情况下，多个对象会共享一个指针的所有权。当没有任何对象拥有该指针时，内存会被自动回收。`std::shared_ptr` 智能指针类型实现了共享所有权。

一旦你将指针交付给 `shared_ptr`，该 `shared_ptr` 对象就拥有了那个指针。当 `shared_ptr` 对象被销毁时，它会删除该指针。`shared_ptr` 与 `unique_ptr` 的区别在于，你可以使用常规语义自由地复制和赋值 `shared_ptr` 对象。与 `unique_ptr` 不同，`shared_ptr` 拥有拷贝构造函数和拷贝赋值运算符。`shared_ptr` 对象会维护一个引用计数，因此赋值操作仅会增加引用计数，而无需转移所有权。当一个 `shared_ptr` 对象被销毁时，它会减少引用计数。当计数归零时，指针被删除。因此，你可以随心所欲地创建任意多个副本，将 `shared_ptr` 对象存储在容器中，传递给函数，从函数中返回，复制、移动、赋值它们，尽情使用。就是这么简单。清单 63-1 展示了 `shared_ptr` 的复制方式与 `unique_ptr` 不同。

**清单 63-1. 使用 `shared_ptr`**

```cpp
#include <iostream>
#include <memory>
#include <vector>

class see_me
{
public:
  see_me(int x) : x_{x} { std::cout <<  "see_me(" << x_ << ")\n"; }
  ∼see_me()             { std::cout << "∼see_me(" << x_ << ")\n"; }
  int value() const     { return x_; }
private:
  int x_;
};

std::shared_ptr<see_me> does_this_work(std::shared_ptr<see_me> x)
{
  std::shared_ptr<see_me> y{x};
  return y;
}

int main()
{
  std::shared_ptr<see_me> a{}, b{};
  a = std::make_shared<see_me>(42);
  b = does_this_work(a);
  std::vector<std::shared_ptr<see_me>> v{};
  v.push_back(a);
  v.push_back(b);
}
```

创建 `shared_ptr` 的最佳方式是调用 `make_shared`。模板参数是你想要创建的类型，函数参数会直接传递给构造函数。由于实现细节的原因，以任何其他方式构造新的 `shared_ptr` 实例在空间和时间上都会略微低效。

使用 `shared_ptr`，你可以重新实现清单 58-5 中的程序。旧程序使用工件映射表来管理所有工件的生命周期。虽然方便，但没有理由将工件绑定到这个映射表上，因为该映射表仅用于解析。在实际程序中，大部分工作在于实际构建目标，而不是解析输入。当程序开始构建目标时，所有解析对象都应该已被释放并早已消失。

重写清单 58-5 中的工件查找部分，动态分配工件对象，并全程使用 `shared_ptr` 来引用工件指针。我的解决方案见清单 63-2。

**清单 63-2. 使用智能指针管理工件**

```cpp
std::map<std::string, std::shared_ptr<artifact>> artifacts;

std::shared_ptr<artifact>
lookup_artifact(std::string const& name)
{
  std::shared_ptr<artifact> a{artifacts[name]};
  if (a.get() == nullptr)
  {
    a = std::make_shared<artifact>(name);
    artifacts[name] = a;
  }
  return a;
}
```

如果更加小心谨慎，你也可以使用 `unique_ptr` 代替 `shared_ptr`，但这会导致对代码其余部分进行更大的改动。由于维护引用计数存在开销，你应该始终优先使用 `unique_ptr` 而非 `shared_ptr`。但如果你需要共享所有权，`shared_ptr` 就是你的选择。在所有情况下，都没有理由使用原始指针来代替智能指针。

## 智能数组

回顾探索 61，分配单个对象与分配对象数组是完全不同的。因此，智能指针也必须区分指向单个对象的智能指针和指向对象数组的智能指针。在 C++ 标准中，这种区分是明确定义的：`unique_ptr` 对标量和数组有单独的特化。另一方面，`shared_ptr` 默认只适用于单个对象。要处理数组，你必须向构造函数提供第二个参数：`std::default_delete<T[]>()`。第二个参数告诉 `shared_ptr` 如何删除其指针。标准库提供了 `std::default_delete<T[]>` 来使用 `delete[]` 删除指针。例如：


`std::shared_ptr<int> array_ptr{ new int[10], std::default_delete<int[]>{} };`

## Pimpl 惯用法

不，这不是拼写错误。尽管程序员多年来一直在谈论程序中的"粉刺"和"疣子"，通常指那些难看但不可避免的代码片段，但 Herb Sutter 将"pointer-to-implementation"（指向实现的指针）这个短语与这些"粉刺"联系起来，创造了 pimpl 惯用法。

简而言之，pimpl 是一个将实现细节隐藏在实现类中的类，而公共接口对象仅持有指向该实现对象的指针。你无需强迫类的使用者去分配和释放对象、管理指针以及跟踪对象的生命周期，而是可以提供一个更易于使用的类。具体来说，使用者可以像对待 `int` 和其他内置类型一样，将类的实例视为值来使用。

pimpl 包装器负责管理 pimpl 对象的生命周期。它通常实现特殊的成员函数：拷贝和移动构造函数、拷贝和移动赋值运算符以及析构函数。它将其余大部分成员函数委托给 pimpl 对象。包装器的使用者完全无需关心这些细节。

因此，我们将重写 `artifact` 类，使其包装一个 pimpl——即一个指向 `artifact_impl` 类的指针。`artifact_impl` 类将执行实际工作，而 `artifact` 仅通过其 pimpl 转发所有函数。使 pimpl 成为可能的语言特性是：声明一个类名而不提供该类的定义，如下所示：

`class artifact_impl;`

这种类声明通常称为前向声明，它告知编译器 `artifact_impl` 是一个类的名称。该声明没有向编译器提供关于该类的更多信息，因此该类类型是不完整的。对于不完整类型，你能进行的操作会受到诸多限制。特别是，你不能定义该类型的任何对象或数据成员，也不能将不完整类用作函数参数或返回类型。你不能引用不完整类的任何成员。但是，在定义对象、数据成员、函数参数和返回类型时，你可以使用指向该类型的指针或引用。特别是，你可以在 `artifact` 类中使用指向 `artifact_impl` 的指针。

普通的类定义是一个完整的类型定义。你可以将前向声明与同一类名的类定义混合使用。一种常见模式是：头文件（如 `artifact.hpp`）声明一个前向声明；然后源文件补充完整的类定义。

因此，`artifact` 类的定义可以包含一个数据成员，该成员是指向 `artifact_impl` 类的指针，甚至是一个指向 `artifact_impl` 的智能指针，即使编译器只知道 `artifact_impl` 是一个类，而不知道其任何细节。这意味着 `artifact.hpp` 头文件独立于 `artifact_impl` 的实现。实现细节被隐藏在一个单独的文件中，你程序的其他部分可以完全不受 `artifact_impl` 影响地使用 `artifact` 类。在大型项目中，这种隔离屏障极其重要。

编写 `artifact.hpp` 头文件并不困难。首先对 `artifact_impl` 进行前向声明。在 `artifact` 类中，成员函数的声明与原始类相同。将数据成员更改为一个指向 `artifact_impl` 的指针。最后，为两个 `artifact` 对象重载 `operator<`。通过比较名称来实现比较操作。阅读清单 63-3 以了解该类的一种可能实现。

### 清单 63-3. 定义 `artifact` Pimpl 包装器类

```
#ifndef ARTIFACT_HPP_
#define ARTIFACT_HPP_

#include <chrono>
#include <memory>
#include <string>

class artifact_impl;

class artifact
{
public:
    typedef std::chrono::system_clock clock;
    artifact();
    artifact(std::string const& name);
    artifact(artifact const&) = default;
    ∼artifact() = default;
    artifact& operator=(artifact const&) = default;

    std::string const& name() const;
    clock::time_point mod_time() const;
    std::string expand(std::string str) const;
    void build();
    clock::time_point get_mod_time();
    void store_variable(std::string const& name, std::string const& value);

private:
    std::shared_ptr<artifact_impl> pimpl_;
};

inline bool operator<(artifact const& a, artifact const& b)
{
    return a.name() < b.name();
}

#endif // ARTIFACT_HPP_
```

该头文件定义了 `artifact` 类，除了 `pimpl_` 数据成员外，完全没有提及 `artifact_impl`。

下一步是编写源文件 `artifact.cpp`。编译器在此处需要 `artifact_impl` 类的完整定义，从而使 `artifact_impl` 成为一个完整类，因此需要包含 `artifact_impl.hpp` 头文件。`artifact` 类本身并不做太多工作，而是将每个操作都委托给 `artifact_impl` 类。详情请参见清单 63-4。

### 清单 63-4. 实现 `artifact` 类

```
#include "artifact.hpp"
#include "artifact_impl.hpp"

artifact::artifact() : pimpl_{std::make_shared<artifact_impl>()} {}

artifact::artifact(std::string const& name)
: pimpl_(std::make_shared<artifact_impl>(name))
{}

std::string const& artifact::name() const
{
    return pimpl_->name();
}

artifact::clock::time_point artifact::mod_time() const
{
    return pimpl_->mod_time();
}

std::string artifact::expand(std::string str) const
{
    return pimpl_->expand(str);
}

void artifact::build()
{
    pimpl_->build();
}

artifact::clock::time_point artifact::get_mod_time()
{
    return pimpl_->get_mod_time();
}

void artifact::store_variable(std::string const& name, std::string const& value)
{
    pimpl_->store_variable(name, value);
}
```

你在 `artifact_impl.hpp` 头文件中定义 `artifact_impl` 类。这个类看起来与最初的 `artifact` 类几乎相同。清单 63-5 展示了 `artifact_impl` 类的定义。

### 清单 63-5. 定义 Artifact 实现类

```
#ifndef ARTIFACT_IMPL_HPP_
#define ARTIFACT_IMPL_HPP_

#include <cstdlib>
#include <chrono>
#include <memory>
#include <string>
#include "variables.hpp"

class artifact_impl
{
public:
    typedef std::chrono::system_clock clock;
    artifact_impl();
    artifact_impl(std::string const& name);
    artifact_impl(artifact_impl&&) = default;
    artifact_impl(artifact_impl const&) = delete;
```


`∼artifact_impl() = default;`

`artifact_impl& operator=(artifact_impl&&) = default;`

`artifact_impl& operator=(artifact_impl&) = delete;`

`std::string const& name()     const { return name_; }`

`clock::time_point  mod_time() const { return mod_time_; }`

`std::string        expand(std::string str) const;`

`void               build();`

`clock::time_point  get_mod_time();`

`void store_variable(std::string const& name, std::string const& value);`

`private:`

`std::string name_;`

`clock::time_point mod_time_;`

`std::unique_ptr<variable_map> variables_;`

`};`

`#endif // ARTIFACT_IMPL_HPP_`

`artifact_impl`类并不令人意外。其实现与旧的`artifact`实现类似，只是`variables_`数据成员现在由`unique_ptr`管理，而非显式代码。这意味着编译器会为你编写移动构造函数、移动赋值运算符和析构函数。

现在是时候再次重写`lookup_artifact`函数了。重写清单 59-4、59-8 和 63-4，以使用新的`artifact`类。这次，`artifacts`映射直接存储`artifact`对象。`dependency_graph`类也必须使用`artifact`而非`artifact*`。请参阅清单 63-6，了解重写程序的一种方式。

**清单 63-6. 重写程序以使用新的 `artifact` 值类**

```cpp
#include <chrono>
#include <iostream>
#include <sstream>
#include <string>
#include "artifact.hpp"
#include "depgraph.hpp"  // 清单 58-5
#include "variables.hpp" // 清单 59-6

void parse_graph(std::istream &in, dependency_graph &graph)
{
    std::map<std::string, artifact> artifacts{};
    std::string line{};
    while (std::getline(in, line))
    {
        std::string target_name{}, dependency_name{};
        std::istringstream stream{line};
        if (stream >> target_name >> dependency_name)
        {
            artifact target{artifacts[expand(target_name, 0)]};
            std::string::size_type equal{dependency_name.find('=')};
            if (equal == std::string::npos)
            {
                // 这是一个依赖项规范
                artifact dependency{artifacts[target.expand(dependency_name)]};
                graph.store_dependency(target, dependency);
            }
            else
                // 这是一个目标特定的变量
                target.store_variable(dependency_name.substr(0, equal-1),
                                      dependency_name.substr(equal+1));
        }
        else if (not target_name.empty())
        {
            std::string::size_type equal{target_name.find('=')};
            if (equal == std::string::npos)
                // 输入行有一个目标但没有依赖项，
                // 因此报告错误。
                std::cerr << "格式错误的输入：目标 " << target_name <<
                          " 必须后跟一个依赖项名称\n";
            else
                global_variables[target_name.substr(0, equal)] =
                          target_name.substr(equal+1);
        }
        // 否则忽略空行
    }
}

int main()
{
    dependency_graph graph{};
    parse_graph(std::cin, graph);
    try {
        // 以逆序获取排序后的工件。
        std::vector<artifact> sorted{};
        graph.sort(std::back_inserter(sorted));
        // 然后按正确顺序打印工件。
        for (auto it(sorted.rbegin()), end(sorted.rend());
             it != end;
             ++it)
        {
            std::cout << it->name() << '\n';
        }
    } catch (std::runtime_error const& ex) {
        std::cerr << ex.what() << '\n';
        return EXIT_FAILURE;
    }
}
```

如你所见，使用`artifact`对象的代码更简单、更易读。管理指针的复杂性被下推到`artifact`和`artifact_impl`类中。通过这种方式，复杂性被限制在一个地方，而不会散布在整个应用程序中。由于使用`artifact`的代码现在更简单，因此出错的可能性也更小。由于复杂性被局部化，审查和彻底测试也更容易。代价是需要多花一点开发时间来编写两个类而不是一个，并且维护工作也稍多一些，因为每当`artifact`公共接口需要新函数时，该函数也必须添加到`artifact_impl`中。在很多很多情况下，收益远远超过成本，这就是为什么这个惯用法如此流行。

新的`artifact`类易于使用，因为你可以像使用`int`一样使用它。也就是说，你可以复制它、赋值它、将其存储在容器中等等，而无需担心`artifact`对象的大小或复制它的成本。你可以将`artifact`视为一个值，而不是一个庞大臃肿的对象或一个危险的指针。定义具有值语义的类使其易于使用。尽管实现起来工作量更大，但值类型的`artifact`是编写应用程序时最容易使用的化身。

## 迭代器

你可能已经注意到迭代器语法与指针语法的相似性。C++ 委员会特意将迭代器设计为模仿指针。事实上，指针满足随机访问迭代器的所有要求，因此你可以将所有的标准算法用于 C 风格数组，如下所示：

```cpp
int data[4];
std::fill(data, data + 4, 42);
```

因此，迭代器是一种智能指针。迭代器尤其智能，因为它们分为五种不同的类型（详见探索 44）。随机访问迭代器就像指针一样；其他类型的迭代器功能较少，因此它们通过“笨拙”来实现智能。

迭代器可能与指针一样危险。在其原始形式下，迭代器几乎与指针一样未经检查、不受约束且原始。毕竟，迭代器无法阻止你前进过远、解引用未初始化的迭代器、比较指向不同容器的迭代器等。迭代器的不安全实践列表相当广泛。

由于这些错误会导致未定义行为，库实现者可以自由地为每种错误选择任何结果。出于性能考虑，大多数库不会实现额外的安全检查，而是将这一责任推给程序员，由程序员根据自己的偏好来决定安全性与性能之间的权衡。

如果程序员更倾向于安全性而非性能，一些库实现会提供调试版本，其中实现了多项安全检查。标准库的调试版本可以在比较迭代器时检查它们是否指向同一个容器，如果不是则抛出异常。迭代器可以在执行解引用（`*`）操作之前检查自身是否有效。迭代器可以确保不会前进超过容器的末尾。

因此，迭代器是智能指针，因为它们可以非常非常智能。我强烈建议你充分利用标准库提供的所有安全特性。只有在测量了程序性能并发现某个特定检查显著降低了性能，并且你已通过审查和测试对较不安全的代码建立了信心之后，才逐一移除这些检查。

至此，你对指针和内存的探索告一段落。下一个主题将深入 C++ 的位与字节层面。