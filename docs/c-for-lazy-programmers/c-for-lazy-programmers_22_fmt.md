# 22. 链表

`Vector` 类的一个问题是添加元素所需的时间：O(N)，其中 N 是 `Vector` 中已有的元素数量。

因此，这里介绍另一种维护序列的方案，该方案更新速度更快。

## 什么是列表以及为何使用它们

城市各处有一群超级英雄正在待命。他们有一套相互通知的方案，以便在需要动用超能力时联系彼此：每位英雄都持有另一位英雄的电话号码，而那位英雄又持有下一位的号码，直到列表中的最后一位英雄没有号码为止。（见图 22-1。）

![../images/477913_1_En_22_Chapter/477913_1_En_22_Fig1_HTML.png](img/477913_1_En_22_Fig1_HTML.png)

图 22-1

我们的城市，三位超级英雄组成一个链表。神奇女孩排在首位，号码是 555-0169；略懂先生是 555-0145；神童是 555-0126

在计算机中，我们不使用电话号码，而是使用内存地址。这种数据结构保存着每个人所持有的信息：

```cpp
struct Superhero
{
    std::string name_;      // 超级英雄的名字
    Superhero*  next_;      // 下一位超级英雄的地址
};
```

请记住，`Superhero*` 表示指向 `Superhero` 的指针——即在计算机内存中查找 `Superhero` 的位置，就像第 21 章中 `Shape*` 表示查找 `Shape` 的位置一样。神童排在最后，她的下一个电话号码是“无”，因此我们将她的 `next_` 字段设置为 `nullptr`，这是 C++ 中表示“空”的特殊指针。

假设我们想在列表中添加另一位英雄。操作快速而简单：将当前列表中第一位英雄的号码给他。他会将这个号码存入自己的 `next_` 字段。然后记住*他的*联系方式作为新的第一个号码（见图 22-2）。

![../images/477913_1_En_22_Chapter/477913_1_En_22_Fig2_HTML.png](img/477913_1_En_22_Fig2_HTML.png)

图 22-2

添加了杀虫喷雾侠之后的同一个链表

更正式地说，算法如下：

```
创建一个新的 Superhero 结构体
将新人的名字存入 Superhero
将指向列表起始位置的指针存入 Superhero，作为 "next"
让列表的新起始位置成为新 Superhero 的地址
```

这里没有循环，也没有递归，因此时间复杂度为 O(1)。相比 `Vector` 的 O(N) 是一个巨大的改进！

但假设我们想查看第 `i` 个元素（无论 `i` 是多少）——即使用 `operator[]`。我们该如何实现？对于 `Vector`，只需 `contents_[index]`——没有循环，没有重复，因此是 O(1)。而在这里，我们必须顺序访问：

```
当前位置 = 起始位置;
for j = 0; j < 索引; ++j
    当前位置 = 下一个 Superhero 的地址;
如果超出列表末尾，则抛出异常;
返回当前位置的名字;
```

这*确实*有一个循环——其时间复杂度为 O(索引)。平均而言，这将是 O(N/2)，即 O(N)。

表 22-1 展示了在特定任务中如何判断 `Vector` 或 `List` 哪个更优。如果你进行大量查找操作（`operator[]`），`Vector` 更快。如果你进行大量添加操作（`push_back` 或 `push_front`），`List` 更快。

表 22-1

部分 `Vector` 和 `List` 函数所需时间

| 函数 | 效率（`Vector`） | 效率（`List`） |
| --- | --- | --- |
| `operator[]` | O(1) | O(N) |
| `operator=` | O(N) | O(N) |
| `copy constructor` | O(N) | O(N) |
| `push_back` | O(N) | 未编写 |
| `push_front` | 未编写 | O(1) |

我经常使用 `Vector`，因为我发现我更多时候是在查找序列，而不是构建序列。如果序列很小，影响不大。如果序列很大，你应该更加注意选择最佳方案。

现在让我们开始编写 `List`。我们将放弃超级英雄的类比，并将 `List` 设为模板（示例 22-1）。

```cpp
//类 List：一个链表类
//      来自《为懒惰程序员准备的 C++》
#ifndef LIST_H
#define LIST_H
template <typename T>
class List
{
public:
    List ();
    List (const List & other);
    ~List();
    const List & operator= (const List & other);
    bool operator== (const List & other) const;
    int  size () const;
    bool empty() const;
    void push_front(const T& newElement);   //在开头添加 newElement
    void pop_front ();                      //从开头移除一个元素
    const T& front () const;                //查看开头元素
    void print(std::ostream&) const;
private:
    struct Entry
    {
        T      data_;
        Entry* next_;
    };
    Entry* start_;        //指向列表中的第一个元素
};
```

示例 22-1

`List` 类，第一个版本

它与 `Vector` 类似，不同之处在于：

*   我们使用 `push_front` 而不是 `push_back`。

*   数据成员不同。

*   我省略了 `operator[]`。它的效率如此低下，以至于在多年抱怨*我不在乎它效率低，只要让我用就行！*之后，我向社区妥协并省略了它。无论如何，我们将在下一章中介绍一种更合适的方式来访问成员。

现在让我们编写其中一些函数，从默认构造函数开始。

## `List<T>::List ()`

将默认的 `List` 设为空是合理的。我们如何指定一个列表为空？按照惯例，当指针 `start_` 为 `nullptr` 时即为空。你可以说它指向空——因为列表中没有任何内容。

```cpp
template <typename T>
class List
{
public:
    List () { start_ = nullptr; }
    ...
};
```

## `void List<T>::push_front (const T& newElement);`

当我们开始执行 `push_front` 时，我们拥有原始的 `List`，其中包含 `start_`；以及一个 `newElement`。我们需要将 `newElement` 添加到开头，如图 22-3 所示。

![../images/477913_1_En_22_Chapter/477913_1_En_22_Fig3_HTML.png](img/477913_1_En_22_Fig3_HTML.png)

图 22-3

向 *List* 添加新元素之前和之后

以下是实现方法：

```
创建一个 Entry
将 newElement 存入其 data 字段
将旧的 start 存入其 next 字段
将新 Entry 的地址存入 start
```

看起来相当直接。以下是代码实现。

```cpp
template <typename T>
void List<T>::push_front (const T& newElement)
{
    Entry* newEntry   = new Entry; //创建一个 Entry
    (*newEntry).data_ = newElement;//将 newElement 存入其 data 字段
    (*newEntry).next_ = start_;    //将旧的 start 版本
                                   //  存入其 next 字段
    start_            = newEntry;  //将新 Entry 的地址
                                   //  存入 start
}
```

让我们逐行分析。

第一行 `Entry* newEntry = new Entry;` 使用动态内存创建新的 `Entry`。就像第 21 章中使用 `new Shape` 一样，我们每次只分配一个 `Entry`，而不是一个数组，因此不需要 `[]`。

在第二行中，`newEntry` 是新 `Entry` 的地址，因此 `*newEntry` 就是该 `Entry` 本身。因此 `(*newEntry).name_` 是其 `name_` 字段。第三行类似。

第四行将 `newEntry` 的地址存储在 `List` 的 `start_` 字段中，这样我们就能记住在哪里找到它。我们的新 `Entry` 现在指向 `List` 的其余部分。如果 `List` 中有元素，那很好；我们能看到它们。如果 `List` 为空，那么指向列表其余部分的指针就是 `nullptr`。这也很好：我们就知道那是结尾了。

## void List<T>::pop_front()

……一个用于移除第一个元素的函数。以下是我的初次尝试。（为简洁起见，我只展示代码，但当然我会先编写算法。）

```cpp
template <typename T>
void List<T>::pop_front()
{
    if (empty()) throw Underflow();
    delete start_;              //删除该元素
    start_ = (*start_).next_;   //让 start_ 指向下一个元素
}
```

（请记住，如第 21 章所述，我们使用 `delete` 而非 `delete []` —— 因为我们使用 `new` 时没有带 `[]`，分配的不是数组，而是一个单独的 `Entry`。）

假设我们要从列表中移除“杀虫喷雾侠”。图 22-4 展示了初始状态。

![../images/477913_1_En_22_Chapter/477913_1_En_22_Fig4_HTML.png](img/477913_1_En_22_Fig4_HTML.png)

图 22-4

准备执行 *pop_front*

我来逐步追踪一下。列表是否为空？没问题。现在我们删除 `start_` 指向的内容，得到图 22-5。

![../images/477913_1_En_22_Chapter/477913_1_En_22_Fig5_HTML.png](img/477913_1_En_22_Fig5_HTML.png)

图 22-5

我们在 *pop_front* 中删除了元素。不对，这样不行……

然后我们访问 `(*start_).next_`。但 `start_` 指向的内容已被删除，不复存在。列表剩余部分的地址丢失了。程序崩溃！

也许我们可以换个顺序：只有在*确定*不再需要某个元素之后，才去删除它。

```cpp
template <typename T>
void List<T>::pop_front()
{
    if (empty()) throw Underflow();
    Entry* temp = start_;      //存储待删除元素的位置
    start_ = (*start_).next_;  //让 start_ 指向 start_ 之后的下一个元素
    delete temp;               //删除该元素
}
```

现在来看看执行过程。

我们检查空列表条件；没问题。

我们将 `temp` 设置为等于 `start_`（图 22-6）。

![../images/477913_1_En_22_Chapter/477913_1_En_22_Fig6_HTML.png](img/477913_1_En_22_Fig6_HTML.png)

图 22-6

开始执行 *pop_front*（再次尝试）

我们将 `start_` 移动到指向列表的剩余部分（图 22-7）……

![../images/477913_1_En_22_Chapter/477913_1_En_22_Fig7_HTML.png](img/477913_1_En_22_Fig7_HTML.png)

图 22-7

将 *start_* 设置到它应该指向的位置……

……然后删除我们不再需要的 `Entry`（图 22-8）。

![../images/477913_1_En_22_Chapter/477913_1_En_22_Fig8_HTML.png](img/477913_1_En_22_Fig8_HTML.png)

图 22-8

*pop_front* 现在可以正确工作了

在处理列表时，我总是在画这些方框和箭头：没有它们，我肯定会丢失指针、追踪到错误的指针等等。因此我总结出了这条黄金法则。

### 指针黄金法则

在更改或删除指针时，画出你正在操作的示意图。

## List<T>::~List()

最终，我们必须将所有那些 `Entry` 都归还回去。

我可以写一个 `while` 循环来删除它们，并画个示意图以确保不丢失任何指针，但是……我是个懒惰的程序员。我是否已经有现成的办法可以安全地归还 `Entry`？当然有：`pop_front`。

```cpp
template <typename T>
List<T>::~List () { while (!empty()) pop_front(); }
```

搞定。

## `->`：一点语法糖

写 `(*newEntry).next_` 让我按 Shift 键按得小指都酸了。幸运的是，C++ 提供了另一种完全相同的写法，不仅更容易输入，读起来也稍微容易一些：

```
newEntry->next_; // 等同于 (*currentPointer).next_;
```

下面是 `push_front` 的新版本。

```cpp
template <typename T>
void List<T>::push_front (const T& newElement)
{
    Entry* newEntry = new Entry; //创建一个 Entry
    newEntry->data_ = newElement;//将 newElement 放入其数据字段
    newEntry->next_ = start_;    //将 start_ 的旧版本放入
                                 //  其 next 字段
    start_          = newEntry;  //将新 Entry 的地址
                                 //  放入 start
}
```

## 更友好的语法：将指针用作条件

我们经常需要这样的代码：

```
if (next_ != nullptr)...
```

或者

```
while (next_ != nullptr) ...
```

考虑一下 `if` 语句（以及 `for` 循环、`while` 循环和 `do`-`while` 循环）的条件是如何工作的。`()` 之间的表达式会被求值。如果求值结果为 0，则表示假；其他任何值都为真。

嗯，`nullptr` *有点*像 0 —— 至少，它表示“空”。空、假、0，都差不多。所以你可以将

```
if (next_ != nullptr)...
```

写成

```
if (next_)...
```

“如果 `next_` 不是空；如果存在下一个元素……”这就是这个条件所表达的意思。如果你觉得方便，就使用它吧。

## 链表模板

示例 22-2 包含了前述函数的完整版本，以及一些其他函数。其中部分留作练习。

请注意 `operator=` 是如何实现的。要将一个链表设置为与另一个相等，你必须使用 `delete` 丢弃旧内存；让 `start_` 成为 `nullptr`，意味着链表现在为空；然后将另一个 `List` 的 `Entry` 复制到这个 `List` 中。

既然我们要丢弃旧内存……我们不是已经在析构函数中做了吗？是的：所以我们创建了一个 `eraseAllElements` 函数，它可以被 `operator=` 和析构函数调用，以实现代码复用。

`createEmptyList` 是另一个用于代码复用的工具函数。

```
//class List:  a linked list class
//    from _C++ for Lazy Programmers_
#ifndef LIST_H
#define LIST_H
template 
class List
{
public:
class Underflow  {};                  //异常
List ()                                 { createEmptyList();  }
List (const List & other) : List ()  { copy(other);        }
~List()                                 { eraseAllElements(); }
const List & operator= (const List & other)
{
eraseAllElements (); createEmptyList(); copy(other);
return *this;
}
bool operator== (const List & other) const; //留作练习
int  size         () const;              //留作练习
bool empty        () const { return size() == 0; }
void push_front(const T& newElement);   //在头部添加新元素
void pop_front ();                      //移除头部元素
const T& front () const;                //留作练习
void print     (std::ostream&) const;   //留作练习
private:
struct Entry
{
T      data_;
Entry* next_;
};
Entry* start_;                          //指向第一个元素
void copy(const List & other);       //复制 other 的条目到
//  这个 List 中
void eraseAllElements ();               //清空链表
void createEmptyList  ()
{
start_ = nullptr;                   //链表是...空的
}
};
template 
inline 
std::ostream& operator& foo)
{
foo.print(out); return out;
}
template 
void List::eraseAllElements () { while (!empty()) pop_front(); }
template 
void List::push_front (const T& newElement)
{
Entry* newEntry = new Entry; //创建一个条目
newEntry->data_ = newElement;//将其 data_ 字段设为 newElement
newEntry->next_ = start_;    //将其 next_ 字段设为 start_
start_          = newEntry;  //让 start_ 指向新条目
}
template 
void List::pop_front()
{
if (empty()) throw Underflow();
Entry* temp = start_;   //存储要删除对象的位置
start_ = start_->next_; //让 start_ 指向 start_ 之后的下一个元素
delete temp;            //删除该元素
}
template 
void List::copy(const List & other)
{
Entry* lastEntry = nullptr;   //我们添加到这个链表的最后一个元素，
//  当我们遍历 other 链表时
Entry* otherP = other.start_; //我们在 other 链表中的当前位置？
//当未遍历完 other 链表时...
//   将其下一个元素复制到这个链表中
while (otherP)
{
//创建一个新条目，包含 other 中的当前元素；
// 将其放在我们链表的末尾（到目前为止）
Entry* newEntry = new Entry;
newEntry->data_ = otherP->data_;
newEntry->next_ = nullptr;
//如果链表为空，让 start_ 指向这个新条目
//如果不为空，让前一个条目识别新条目
//  作为下一个元素
if (empty()) start_           = newEntry;
else         lastEntry->next_ = newEntry;
lastEntry = newEntry;  //保持 lastEntry 指针更新
otherP = otherP->next_;//继续处理 other 链表中的下一个元素
}
}
#endif //LIST_H
```

示例 22-2  
`list.h`，包含 `List` 类

### 防错指南

当指针出错时，它们真的会出大问题。你很可能会遇到程序崩溃。

以下是最糟糕且最常见的指针相关错误：

*   崩溃，源于解引用 `nullptr` – 例如，当 `myPointer` 是 `nullptr` 时，使用 `*myPointer`。最佳预防措施：在引用指针所指向的内容之前（通过在前面加 `*` 或后面加 `->`），始终检查：

    ```
    if (myPointer != nullptr) ...
    ```

    当涉及指针时，多疑是件好事。

*   崩溃，源于使用未初始化的指针。解决方案：始终初始化每个指针。如果你不知道初始化为多少，就使用 `nullptr`。然后 `if (myPointer != nullptr)...` 将防止错误（参见上一段）。

*   崩溃，源于解引用指向已删除内容的指针。像我之前章节那样，用图表追踪代码的执行过程，是我所知道的最佳预防方法。一旦你拥有了一些值得信赖的函数，你就可以像我处理 `eraseAllEntries` 那样偷懒：让一个可信的函数（如 `pop_front`）去做那些危险的工作。

*   程序陷入死循环。

    ```
    Entry* p = start_;
    while (p)
    {
    ...
    }
    ```

    这里的问题是我忘了让 `while` 循环继续到下一个条目：

    ```
    p = p->next_;
    ```

    如果我把它写成 `for` 循环的形式，就不太可能忘记：

    ```
    for (Entry* p = start_; p != nullptr; p = p->next)...
    ```

### 练习

1.  编写 `List::front () const`。（此练习及除最后一个外的其余练习的答案均可在下一章的示例代码中找到。）

2.  编写 `List::size () const`。你能让它以 O(1) 时间运行吗？

3.  编写 `List` 的成员函数 `operator==`。在适当的地方使用 `->` 运算符。

4.  通过为 `Entry` 提供一个接受数据字段以及可选的 `next` 字段的构造函数，来稍微清理一下代码。这应该有助于防止忘记初始化的错误。

5.  编写 `List::print (std::ostream&) const`。

6.  （需要移动构造函数、移动 `=`）为 `List` 提供移动构造函数和移动 `=`。

7.  （较难）添加一个数据成员 `Entry::prev_`，以便你可以向后遍历链表；以及 `List::rStart_`，以便你知道从哪里开始。同时添加 `List` 成员函数 `push_back`、`pop_back`、`back` 和 `List::print_backwards`。

## #include <list>

是的，链表类也是内置的。它缺少 `print`。它缺少 `operator[]`。另一方面，它确实有 `push_back` – 参见练习 6 – 以及许多其他你可以自行查阅的函数。

那么问题来了：如果你不能使用 `[]`，你如何访问链表的元素？如果不能访问，那它几乎毫无用处！好吧，有一种方法：它叫做“迭代器”，将在下一章中介绍。

脚注 1