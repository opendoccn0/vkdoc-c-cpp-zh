# 16. 迭代器

每当你开始处理复杂的数据结构时，都会遇到`遍历`的问题。这可以通过不同的方式处理，但遍历（例如 `vector`）最常见的方式是使用一种称为`迭代器`的东西。

简单来说，迭代器是一个可以指向集合中某个元素，并且知道如何移动到集合中下一个元素的对象。因此，它只需要实现 `++` 运算符和 `!=` 运算符（这样你就可以比较两个迭代器，检查它们是否指向同一个东西）。仅此而已。

C++ 标准库大量使用了迭代器，因此我们将讨论它们的使用方式，然后我们将看看如何创建自己的迭代器以及迭代器的局限性。

## 标准库中的迭代器

假设你有一个名字列表，例如：

```cpp
vector names{ "john", "jane", "jill", "jack" };
```

如果你想获取 `names` 集合中的第一个名字，可以调用一个名为 `begin()` 的函数。这个函数不会按值或按引用返回第一个名字；相反，它会返回一个迭代器：

```cpp
vector::iterator it = names.begin(); // begin(names)
```

`begin()` 函数既作为 `vector` 的成员函数存在，也作为全局函数存在。全局函数对于数组（C 风格数组，而非 `std::array`）特别有用，因为它们不能有成员函数。

所以 `begin()` 返回一个迭代器，你可以将其视为指针：对于 `vector` 来说，它具有类似的机制。例如，你可以解引用迭代器来打印实际的名字：

```cpp
cout << "first name is " << *it << "\n";
// first name is john
```

我们得到的迭代器知道如何`前进`，即移动到指向下一个元素。重要的是要认识到 `++` 指的是向前移动的概念，也就是说，它与指针的 `++`（增加内存地址）不同。

```cpp
++it; // now points to jane
```

我们还可以使用迭代器（与指针相同的方式）来修改它指向的元素：

```cpp
it->append(" goodall"s);
cout << "second name is " << *it << "\n";
// second name is jane goodall
```

现在，`begin()` 的对应函数当然是 `end()`，但它并不指向最后一个元素——相反，它指向最后一个元素*之后*的元素。这是一个笨拙的图示：

```
1 2 3 4
begin() ^       ^ end()
```

你可以使用 `end()` 作为终止条件。例如，让我们使用我们的 `it` 迭代器变量打印剩余的名字：

```cpp
while (++it != names.end())
{
cout << "another name: " << *it << "\n";
}
// another name: jill
// another name: jack
```

除了 `begin()` 和 `end()`，我们还有 `rbegin()` 和 `rend()`，它们允许我们在集合中向后移动。在这种情况下，你可能已经猜到，`rbegin()` 指向最后一个元素，而 `rend()` 指向第一个元素之前的一个位置。

```cpp
for (auto ri = rbegin(names); ri != rend(names); ++ri)
{
cout << *ri;
if (ri + 1 != rend(names)) // iterator arithmetic
cout << ", ";
}
cout << endl;
// jack, jill, jane goodall, john
```

这里有两件事值得指出。首先，即使我们正在向后遍历 `vector`，我们仍然在迭代器上使用 `++` 运算符。其次，我们被允许进行算术运算：同样，当我写 `ri + 1` 时，这指的是 `ri` *之前*的元素，而不是之后。

我们也可以有常量迭代器，它们不允许修改对象：它们通过 `cbegin()/cend()` 返回，当然，也有反向变体 `crbegin()/crend()`：

```cpp
vector::const_reverse_iterator jack = crbegin(names);
// won't work
*jack += " reacher";
```

最后，值得一提的是现代 C++ 的瑰宝，一种`基于范围的 for 循环`，它作为从容器的 `begin()` 一直迭代到其 `end()` 的简写：

```cpp
for (auto& name : names)
cout << "name = " << name << "\n";
```

注意，这里的迭代器会自动解引用：变量 `name` 是一个引用，但你也可以按值迭代。

## 遍历二叉树

让我们来实践经典的计算机科学练习——遍历二叉树。首先，我们需要定义树的节点如下：

```cpp
template  struct Node
{
T value;
Node *left{nullptr};
Node *right{nullptr};
Node *parent{nullptr};
BinaryTree* tree{nullptr};
};
```

每个节点都包含指向其 `left` 和 `right` 分支的指针、指向父节点（如果有的话）的指针，以及指向整棵树的指针。节点可以独立构造，也可以在构造时指定其子节点：

```cpp
explicit Node(const T& value)
: value(value) {}
Node(const T& value, Node* const left, Node* const right)
: value{value}, left{left}, right{right}
{
this->left->tree = this->right->tree = tree;
this->left->parent = this->right->parent = this;
}
```

最后，我们引入一个工具成员函数来设置 `tree` 指针。该函数会递归地作用于 `Node` 的所有子节点：

```cpp
void set_tree(BinaryTree* t)
{
tree = t;
if (left) left->set_tree(t);
if (right) right->set_tree(t);
}
```

有了这些基础，我们现在可以定义一个名为 `BinaryTree` 的结构体——正是这个结构体将支持迭代操作。

```cpp
template  struct BinaryTree
{
Node* root = nullptr;
explicit BinaryTree(Node* const root)
: root{ root }
{
root->set_tree(this);
}
};
```

现在我们可以为树定义迭代器。遍历二叉树有三种常见方式，我们首先实现的是前序遍历：

* 遇到元素时立即返回该元素。
* 递归遍历左子树。
* 递归遍历右子树。

那么，我们先从构造函数开始：

```cpp
template 
struct PreOrderIterator
{
Node* current;
explicit PreOrderIterator(Node* current)
: current{current} {}
// 其他成员在此定义
};
```

我们需要定义 `operator !=` 来与其他迭代器进行比较。由于我们的迭代器充当指针角色，这很简单：

```cpp
bool operator!=(const PreOrderIterator& other)
{
return current != other.current;
}
```

我们还需要用于解引用的 `*` 运算符：

```cpp
Node& operator*() { return *current; }
```

现在，难点来了：遍历树。这里的挑战在于我们不能使用递归算法——请记住，遍历操作发生在 `++` 运算符中，因此我们最终需要这样实现：

```cpp
PreOrderIterator& operator++()
{
if (current->right)
{
current = current->right;
while (current->left)
current = current->left;
}
else
{
Node* p = current->parent;
while (p && current == p->right)
{
current = p;
p = p->parent;
}
current = p;
}
return *this;
}
```

这段代码相当混乱！而且，它看起来完全不像你在维基百科上能找到的经典树遍历实现，原因恰恰在于我们无法使用递归。稍后我们会回到这个问题。

现在，最后一个问题是如何从 `BinaryTree` 中暴露迭代器。如果我们将其定义为树的*默认*迭代器，可以这样填充其成员：

```cpp
typedef PreOrderIterator iterator;
iterator begin()
{
Node* n = root;
if (n)
while (n->left)
n = n->left;
return iterator{ n };
}
iterator end()
{
return iterator{ nullptr };
}
```

值得注意的是，在 `begin()` 中，迭代并非从整棵树的根节点开始；而是从最左侧的可用节点开始。

现在所有部件都已就位，以下是执行遍历的方式：

```cpp
BinaryTree family{
new Node{"me",
new Node{"mother",
new Node{"mother's mother"},
new Node{"mother's father"}
},
new Node{"father"}
}
};
for (auto it = family.begin(); it != family.end(); ++it)
{
cout value << "\n";
}
```

你也可以将这种遍历形式暴露为独立对象，例如：

```cpp
class pre_order_traversal
{
BinaryTree& tree;
public:
pre_order_traversal(BinaryTree& tree) : tree{tree} {}
iterator begin() { return tree.begin(); }
iterator end() { return tree.end(); }
} pre_order;
```

使用方式如下：

```cpp
for (const auto& it: family.pre_order)
{
cout << it.value << "\n";
}
```

类似地，可以定义 `in_order` 和 `post_order` 遍历算法来暴露相应的迭代器。

## 使用协程进行迭代

在我们的遍历代码中，`operator++` 不幸地成为了一团难以阅读的混乱代码，与你在维基百科上读到的任何树遍历描述都不相符。^(²⁹) 我们的代码能工作，但仅仅是因为我们将迭代器预初始化为从最左侧节点开始而非根节点——这本身也是一件相当奇怪的事情。

这个问题之所以存在，是因为 `++` 运算符函数不可恢复：它无法在调用之间保留其栈，因此无法使用递归。那么，如果我们有一种机制能让我们鱼与熊掌兼得：拥有可恢复的函数，能够执行正确的递归呢？这正是`协程`的用武之地。

协程是 C++20 的特性。对协程的支持位于 `<coroutine>` 头文件中，但对生成器（generator）的支持目前尚未纳入标准库。因此，你需要自行寻找实现，或者检查你的编译器是否已经内置了实现。例如，在使用 MSVC 时，`generator<T>` 类型的实现可以在 `<experimental/generator>` 头文件中找到。

借助协程，我们可以如下实现后序遍历：

```cpp
generator*> post_order_impl(Node* node) const
{
if (node)
{
for (auto x : post_order_impl(node->left))
co_yield x;
for (auto y : post_order_impl(node->right))
co_yield y;
co_yield node;
}
}
generator*> post_order() const
{
return post_order_impl(root);
}
```

这难道不棒吗？算法终于再次变得可读了！此外，再也看不到 `begin()/end()` 的身影：我们只需返回一个 `generator`，这是一种专门设计用于逐步返回通过 `co_yield` 馈送给它的值的类型。在每次产出值之后，我们可以暂停执行并做其他事情（例如打印该值），然后在不丢失上下文的情况下恢复迭代。这正是使递归成为可能的原因，并允许我们编写如下代码：

```cpp
for (auto it: family.post_order())
{
cout value << endl;
}
```

协程是 C++ 的未来，它们解决了许多传统迭代器要么丑陋不堪、要么不适用的问题。

## 总结

迭代器设计模式在 C++ 中无处不在，既有显式形式，也有隐式形式（例如基于范围的 for 循环）。存在不同类型的迭代器用于遍历不同对象：例如，反向迭代器可能适用于 `vector`，但不适用于单向链表。

实现自己的迭代器只需提供 `++` 和 `!=` 运算符即可。大多数迭代器仅仅是指针的封装，旨在一次性遍历完集合后就被丢弃。

协程修复了迭代器中存在的一些问题：它们允许在调用之间保留状态——这是其他语言（例如 C#）早已实现的功能。因此，协程使我们能够编写需要逐个产出值并在调用之间保留迭代器位置的递归算法。

脚注 1