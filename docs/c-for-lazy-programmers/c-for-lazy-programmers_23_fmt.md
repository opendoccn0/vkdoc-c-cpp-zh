# 23. 标准模板库

每个程序员都应该自己编写`vector`类、`list`类等等吗？哦，当然不是。所以早些时候，标准模板库（STL）被开发出来并纳入了标准。在 STL 中，你会找到像`list`和`vector`这样的容器；我们已经使用过的`string`；以及常用的函数，如`swap`、`find`和`copy`。

你还会发现它对效率有一种令人恼火的强调。我说“令人恼火”是因为 STL 通过禁用你可能想做但效率低下的操作来提升效率。例如，如果你想对`list`使用`operator[]`，那还是算了吧：它耗时太长（O(N) 时间）。STL 的创造者认为，如果你需要这个，你可以使用`vector`。他们是对的。但我仍然觉得恼火。

我们总得想办法访问链表的元素。怎么做？现在就来处理这个问题。

## 迭代器

`list`没有`operator[]`。`Entry*`是私有的。我们该怎么办？

STL 的`list`类提供了`迭代器`：用于指示我们在`list`中的位置，并可以遍历它。示例 23-1 展示了如何使用它们。

```
//对 myList 的每个元素执行 doSomethingTo，从头到尾
for (list::iterator i = myList.begin(); i != myList.end(); ++i)
    doSomethingTo (*i);
```

示例 23-1 使用迭代器

`iterator`类型是`list<T>`的一个成员，就像我们的`Entry`结构体一样，只是它是公开可用的。如图所示，它通常从`begin()`开始，即列表的起始位置，并一直前进直到到达`end()`（图 23-1）。

`end()`指向的不是最后一个元素，而是最后一个元素之后的位置。我们用它来判断是否越界，并使用`!=`而不是`<`来进行测试。（一个迭代器是否小于另一个迭代器是未定义的——但它们是否相等是定义的。）

![../images/477913_1_En_23_Chapter/477913_1_En_23_Fig1_HTML.png](img/477913_1_En_23_Fig1_HTML.png)

图 23-1

一个列表，包含其`begin()`和`end()`访问函数，以及一个指向第二个元素的迭代器`i`。`end()`指向最后一个元素之后的位置

`++i`和`i++`按预期工作：它们将你带到下一个元素。

要获取迭代器所引用的对象，而不是迭代器本身，请在前面加上`*`，如示例 23-1 所示。

就这么简单！

你的反应是不是有点像“但迭代器到底是什么？”？

形式上，正如所描述的：它是一个指向列表中某个元素的东西，当你使用`++`时，它会移动到下一个元素。

非正式地说……它不完全是一个指针，但它确实指向某个东西。你可以像使用指针一样，对它使用`*`和`->`。但是`++`意味着移动到列表中的下一个元素，而不是像指针那样移动到下一个内存地址。如果你愿意，可以把它想象成一个增强版的指针——或者是一个可以放在某个条目上，并在需要时移动到下一个条目的手指——但它实际上是一个类，类似于示例 23-2 中的内容。

```
template <class T>
class List
{
public:
    class BadPointer{};                    //另一个异常类
    ...
private:
    ...
    Entry* start_;                         //指向第一个元素
    Entry* end_;                           //...指向最后一个元素
public:
    class iterator                         //List 的迭代器
    {
    public:
        iterator(const iterator& other)  : where_(other.where_) {}
        iterator(Entry* where = nullptr) : where_(where)        {}
        const iterator& operator= (const iterator& other)
        {
            where_ = other.where_;
        }
        bool operator== (const iterator& other) const
        {
            return where_ == other.where_;
        }
        bool operator!= (const iterator& other) const
        {
            return !((*this) == other);
        }
        const iterator& operator++()    //前置递增，如 ++i
        {
            if (where_->next_ == nullptr) throw BadPointer();
            else where_ = where_->next_;
            return *this;
        }
        iterator operator++ (int)       //后置递增，如 i++
        {
            iterator result = *this; ++(*this); return result;
        }
        T& operator* ()
        {
            if (where_->next_ == nullptr) throw BadPointer();
            return where_->data_;
        }
        T* operator->()//是的，这就是正确的做法。它有效！
        {
            if (where_->next_ == nullptr) throw BadPointer();
            return &(where_->data_);
        }
    private:
        Entry* where_;
    };
    iterator       begin() { return iterator(start_); }
    iterator       end  () { return iterator(end_  ); }
};
```

示例 23-2 List 的迭代器类

现在，我们无需拆解`List`就能访问其内容了。

### …`vector`也是如此

`list`需要迭代器。但 STL 也为`vector`和其他容器提供了迭代器，并且 STL 专家建议使用它们。为什么？

- **便于代码重写。** 考虑`vector`的这两个代码版本：

    ```
    for (int i = 0; i < v.size(); ++i)
        doSomething(v[i]);
    ```

    和

    ```
    for (vector::iterator i = v.begin(); i != v.end(); ++i)
        doSomething(*i);
    ```

    我写了这个，后来想，不，我现在发现`vector`不是最佳选择；`list`更好。

    如果我使用了第一个版本，那么两行代码都需要进行重大修改。如果我使用了第二个版本，我只需要将`vector`改为`list`。

- **`vector`的某些成员函数已经需要迭代器。** 例如`insert`。

- **泛型编程。** 假设你可能想对某个容器（任何容器）执行某个操作。

    ```
    ... find(digits.begin(), digits.end(), 7); //里面有没有 7？
    ```

    既然`list`的版本必须有迭代器，那么`vector`的版本也有迭代器。这样，你只需学习一种调用函数的方式，无论你选择哪种容器，它都能工作。本章后面关于`algorithm`的部分将介绍 STL 提供的许多此类函数中的几个。

但是，如果你像以前一样对`vector`使用`int index`，天也不会塌下来。

### `const`和反向迭代器

使用迭代器时，经常会出现意外的类型冲突。考虑以下代码：

```
class EmptyList {};                  //异常
template <class T>
double findAverageLength(const List& myList)
{
    if (myList.empty()) throw EmptyList();
    double sum = 0;
    for (List::iterator i = myList.begin();
         i != myList.end();
         ++i)
        sum += i->size();
    return sum / myList.size();
}
```

编译器给出的错误信息归结为：`vec`是`const`，但你却对其使用了`iterator`，这是一个类型冲突。

这就是 STL 阻止你对`const`容器使用迭代器并执行可能修改容器操作的方式。解决方案：

```
template <class T>
double findAverageLength(const List& myList)
{
    if (myList.empty()) throw EmptyList();
    double sum = 0;
    for (List::const_iterator i = myList.begin();
         i != myList.end();
         ++i)
        sum += i->size();
    return sum / myList.size();
}
```

就这么简单。

如果你愿意，可以反向遍历容器（注意`rbegin`和`rend`——与`begin`和`end`相同，只是方向相反）：

```
for (list::reverse_iterator i=myList.rbegin();
     i !=myList.rend();
     --i)
    doSomethingTo (*i); //myList 必须是非 const 的
```

…或者同时进行反向和`const`操作：

```
for (List::const_reverse_iterator i = myList.begin();
     i != myList.end();
     ++i)
    sum += i->size();
```

要知道使用哪个：

- 要遍历容器，请使用`iterator`。

- 如果容器是`const`，请使用`const_iterator`。

- 如果要反向遍历，请在某个地方加上`reverse_`。

为了熟悉迭代器，我建议做练习 3 和 4。

### 防错指南

- **你收到一条长得无法阅读的错误信息：**

    ```
    conversion from 'std::__cxx11::list<std::pair<int, std::__cxx11::basic_string<char> > >::const_iterator' {aka 'std::_List_const_iterator<std::pair<int, std::__cxx11::basic_string<char> > >'} to non-scalar type 'std::__cxx11::list<std::pair<int, int> >::const_iterator' {aka 'std::_List_const_iterator<std::pair<int, int> > >'} requested
    ```

    删掉看起来不重要的部分。这样我们得到：

    ```
    conversion from list<pair<int,string>>::const_iterator to list<pair<int,int>>::const_iterator requested
    ```

    我的错误现在很明显：我忘记了我想要一个什么类型的`pair`。容易读多了。

- **你收到好几页的错误信息，报告系统库中的错误。** 在信息中查找你自己的文件名，并重点关注那些错误。

### 练习

1.  在上一章中，有一个练习要求为`List`配备反向遍历功能。利用这一点，将`reverse_iterator`和`const_reverse_iterator`整合到`List`类中。

2.  在 for 循环中使用迭代器，编写函数在 STL 的`list`和`vector`之间进行相互转换。

1.  在 for 循环中使用迭代器，编写一个函数`reverse`，该函数返回你传入的`List`的反向副本。

2.  现在修改它，使其不再传入`List`，而是传入两个迭代器：它的`begin()`和`end()`。

3.  为`List`添加一个`const_iterator`类。

    你需要新的`const`版本的`begin`和`end`，以返回`const_iterator`而非`iterator`。

## 变得真正懒惰：范围与`auto`

以下代码可用于遍历容器：

```
for (vector::const_iterator i = myVector.begin();
     i != myVector.end();
     ++i)                       //输入量很大...
    cout << *i << ' ';
```

以下代码同样可行：

```
vector<string> myVector; ...
for (const string& i : myVector) //一个"基于范围"的 for 循环
    cout << i << ' ';   // <-- 没有 *：i 是元素，而非迭代器
```

并且这对数组也适用：

```
int myArray[] = { 0, 1, 2, 3 };
for (int  i : myArray)  cout << i << ' ';
```

很好，但我现在更懒了。让编译器去推断元素类型吧。

```
for ( auto i : myArray)  cout << i << ' ';
//过于夸张？我*确实*知道它是 int 类型...
for (auto i : myVector) cout << i << ' ';
```

你可以在任何编译器能推断出类型的变量声明中使用`auto`——也就是说，在变量被初始化的时候。我们确实需要给它一些帮助：除非我们明确指定，否则它不会自动应用`&`。

```
for (auto& i : myArray) i *= 2; //没有 & 就不会改变数组
```

如果我们希望使用`&`来避免不必要的复制，这一点也同样适用：

```
for (const auto& i : myVector) cout << i << ' ';
```

当类型名称长到我觉得手指会断掉时（比如`vector<vector<int>>::const_reverse_iterator`——啊！），我会使用`auto`。我认为对于`int`来说，这确实有些夸张了。

## `initializer_list`（可选）

从数组转向更复杂的容器时，我遗憾地放弃了一样东西：花括号初始化列表，例如`int array [] = {0, 1, 2, 3};`。逐个元素初始化要麻烦得多。

但我们也可以在自己的类中使用`{}`列表（当然，STL 中已经内置了此功能）。以下代码演示了如何在`Vector`中实现这一点。

```
#include <initializer_list> //用于 std::initializer_list
template <class T>
class Vector
{
public:
    Vector (const std::initializer_list<T>& other);
    ...
};
template <class T>
Vector<T>::Vector(const std::initializer_list<T>&  other) : Vector<T> ()
{
    for (auto i = other.begin(); i != other.end(); ++i)
        push_back(*i);
}
```

`std::initializer_list`内置了迭代器，所以这可以工作。同样，因为它内置了迭代器，下面这个更简单的版本也可以工作：

```
template <class T>
Vector<T>::Vector(const std::initializer_list<T>&  other) : Vector<T> ()
{
    for (auto i : other) push_back(i);
}
```

### 练习

1.  由于`std::initializer_list`有`begin()`和`end()`，但没有`rbegin()`和`rend()`，如果你想用它来初始化一个`List`，`List`将需要`push_back`。如果你还没有创建`List::push_back`，请创建它，并为`List`提供一个接受 initializer_list 的构造函数。

## algorithm（可选）

许多你想对容器执行的操作都包含在头文件`<algorithm>`中。以下是如何在一个名为`digits`的容器中查找元素的方法。它可以是`list`、`vector`等任何类型。

```cpp
auto i = find(digits.begin(), digits.end(), 7);
if (i != digits.end()) cout << "Found a 7!\n";
```

`find`搜索从`digits.begin()`到`digits.end()`的范围。它返回一个指向第一个等于 7 的元素的迭代器。如果没有这样的元素，则返回`digits.end()`。

以下是如何将一个容器的内容复制到另一个容器的方法。它们可以是不同类型的容器。

```cpp
copy(digits.begin(), digits.end(), back_inserter(newContainer));
```

或者只复制那些符合某些条件的元素？我们可以传入一个函数：

```cpp
bool isEven(int i) { return i % 2 == 0; }
...
copy_if(digits.begin(), digits.end(), back_inserter(evens), isEven);
```

这些函数中的大多数应该适用于任何容器类型。`sort(digits.begin(), digits.end());`的作用正如你所想。（需要为其元素定义操作符`<`。）但如果你想对一个`list`进行排序，你必须使用它的成员函数：`myList.sort();`。自己去琢磨吧。

STL 容器没有为 I/O 重载`<<`或`>>`操作符。这可以理解，因为我们可能都希望以不同的方式打印或读取容器，但这仍然很麻烦。STL 提供了另一种打印方式，名字很奇怪：

```cpp
copy(evens.begin(), evens.end(), ostream_iterator(cout, " "));
```

`int`是我们列表中的元素类型；`cout`是输出目标，`" "`是每个元素之后要打印的内容。`" "`很可能比（比如）`", "`更好，因为后者会在最后一个元素后面也加上逗号。你需要`#include <iterator>`。

还有更多；上网搜索就能找到你需要的。cplusplus.com 和 cppreference.com 是不错的起点。

### erase-remove 惯用法

如何从容器中移除我们不想要的东西——比如说，去掉所有偶数？这看起来很有希望。我假设`digits`是 1 2 3 4 5 6 7 8 9。

```cpp
remove_if(digits.begin(), digits.end(), isEven);
```

`digits`现在变成了 1 3 5 7 9 6 8 9。嗯？

我们必须仔细阅读细则。无论你在网上哪里查，都会发现`remove`实际上并没有移除任何东西：它只是把不需要的元素移到序列的末尾，并返回一个指向新结尾应该在哪里的迭代器。那为什么它叫`remove`？我也不知道。

解决方法是使用另一个函数在新结尾处将其截断。`erase(iter1, iter2);`会删除从迭代器`iter1`到`iter2`之间的所有内容，所以我们可以用它来执行删除操作：

```cpp
erase(remove_if(digits.begin(), digits.end(), isEven),
      digits.end());
```

很抱歉让你接触到这种邪恶的东西，但现在你有了这个技巧，就可以在需要时使用它了。

### 防错指南

*   **在 for 循环中添加或删除元素导致程序崩溃。**当你对容器内容进行任何更改时，容器中已有的迭代器将失效。考虑以下代码：

    ```cpp
    for (auto i = digits.begin(); i != digits.end(); ++i)
        if (isEven(*i))
            digits.erase(i);    //删除 i 引用的元素
    // (不同的 "erase")
    ```

    问题在于，当你删除`i`所指向的元素后，`i`指向了一个不存在的元素。循环递增`i`，然后访问到另一个位于未知位置的不存在元素，程序就会失败。（它*可能*会工作。）

    `erase`返回一个指向被删除元素之后下一个元素的迭代器，所以你可以这样做，即使它看起来很丑陋：

    ```cpp
    for (auto i = digits.begin(); i != digits.end(); )
    // 这里没有 ++！
        if (isEven(*i))
            i = digits.erase(i);     //删除 *i 并将 i 移动到下一个位置
        else
            ++i;
    ```

    或者你可以使用 erase-remove 技巧，我是说惯用法：

    ```cpp
    digits.erase(remove_if(digits.begin(), digits.end(),
                           isEven),
                 digits.end());   //是不是很美妙？
    ```

### 提示

如果一个函数改变了容器的结构（比如 erase），它可能会使迭代器失效。根据需要重新声明迭代器，或者找一个能一次调用就完成你所需操作的函数，这样你就不用操心了。

### 练习题

1.  在字符串"SoxEr776asdCsdfR1234qqE..T12Ci-98jOapqwe0DweE"中隐藏着一个密码。请使用`<algorithm>`函数仅提取其中的大写字母并解读密码。

2.  （使用文件 I/O）首先，创建一个字符串文件。然后制作该文件的两个副本。在其中一个副本中，修改部分字符串的顺序和大小写。在另一个副本中，替换部分字符串。
    现在编写一个程序，该程序能将两个文件读入向量或列表，并使用 STL 函数判断这两个文件是否不同（忽略顺序和大小写）。请使用本章未涉及的 STL 函数（因此你需要上网搜索）将字符串转换为全大写或全小写。要找出一个序列中有而另一个序列中没有的元素，请考虑以下算法：

    ```
    for each element in sequence 1 (using iterators)
        use the "find" function to see if it's also in sequence 2
    ```

3.  完成上一题，但不要使用`find`和循环，而是使用`set_difference`（本章也未涉及）和`erase`。