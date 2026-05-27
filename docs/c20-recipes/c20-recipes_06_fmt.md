# 7. STL 容器

标准模板库（STL）由一组标准功能组成，实现者必须支持这些功能。制定标准可以确保只要提供的实现符合该标准，代码就能在不同的平台和操作系统上互换使用。该标准的一大部分定义了一组可用于存储数据结构的容器。本章将探讨每种 STL 容器在不同场景下的实用性。

注意：字符串容器已在第 3 章中介绍过。

## 方案 7-1：存储固定数量的对象

### 问题

你需要在程序中存储固定数量的对象。

### 解决方案

C++ 提供了可用于此目的的内置数组；然而，与其他 STL 容器相比，STL 数组提供了更灵活的接口。

### 工作原理

C++ 支持自语言诞生以来就存在的内置数组。如果你之前用 C 或 C++ 编程过，应该对此很熟悉。清单 7-1 展示了一个标准的 C 风格数组。

```
#include 
#include 
using namespace std;
int main(int argc, char* argv[])
{
const uint32_t numberOfElements{ 5 };
int32_t normalArray[numberOfElements]{ 10, 65, 3000, 2, 49 };
for (uint32_t i{ 0 }; i < numberOfElements; ++i)
{
cout << normalArray[i] << endl;
}
return 0;
}
清单 7-1
一个 C 风格数组
```

这段代码展示了在 C++ 中使用 C 风格数组的方法。该数组包含五个整数，`main` 函数中有一个 `for` 循环，用于遍历数组并打印每个位置的值。也可以使用基于范围的 `for` 循环来遍历 C 风格数组。清单 7-2 展示了具体做法。

```
#include 
#include 
using namespace std;
int main(int argc, char* argv[])
{
const uint32_t numberOfElements{ 5 };
int32_t normalArray[numberOfElements]{ 10, 65, 3000, 2, 49 };
for (auto&& number : normalArray)
{
cout << number << endl;
}
return 0;
}
清单 7-2
对 C 风格数组使用基于范围的 for 循环
```

清单 7-2 中的 `main` 函数利用基于范围的 for 循环来遍历数组。当你不需要数组索引值时，这是一种非常有用的结构。

注意：清单 7-2 中的基于范围的 for 循环使用了看起来像右值引用的语法。但事实并非如此。如果你不确定这段代码的工作原理，或者不清楚左值和右值的区别，请前往第 2 章。

C 风格数组在许多情况下都很有用；然而，现代 C++ 还提供了另一种版本的数组，可以与 STL 迭代器和算法一起使用。清单 7-3 展示了如何定义一个 STL `array`。

```
#include 
#include 
#include 
int main(int argc, char* argv[])
{
const uint32_t numberOfElements{ 5 };
std::array stlArray{ 10, 65, 3000, 2, 49 };
for (uint32_t i = 0; i < numberOfElements; ++i)
{
std::cout << stlArray[i] << std::endl;
}
for (auto&& number : stlArray)
{
std::cout << number << std::endl;
}
return 0;
}
清单 7-3
使用 STL array
```

清单 7-3 展示了 STL `array` 的定义方式：将数组中存储的类型及其包含的元素数量传递给类型模板。一旦定义了 `array`，它就可以与普通的 C 风格数组互换使用。这是因为基于范围的 for 循环可以遍历这两种类型的数组，并且 STL array 定义了一个数组运算符重载，允许使用 `[]` 访问元素。

注意：使用 STL `array` 容器相比 C 风格数组的主要优势在于，它可以访问 STL 迭代器和算法。

数组将其对象存储在连续的内存块中。这意味着每个数组元素的地址在内存中是相邻的。这使得它们在遍历时非常高效。数组通常能带来极佳的缓存一致性，从而在处理器从 RAM 读取数据到本地缓存时减少停顿。对于性能至关重要且需要固定数量对象的算法来说，数组是绝佳的选择。

## 方案 7-2：存储数量不断增长的对象

### 问题

有时在编译时，你无法确定需要在数组中存储多少个对象。

### 解决方案

STL 提供了 `vector` 模板，允许动态增长的数组。

### 工作原理

`vector` 的工作方式与 `array` 非常相似。清单 7-4 展示了 `vector` 的定义以及两种 `for` 循环的风格。

```
#include 
#include 
#include 
using namespace std;
int main(int argc, char* argv[])
{
vector stlVector{ 10, 65, 3000, 2, 49 };
for (uint32_t i = 0; i < stlVector.size(); ++i)
{
std::cout << stlVector[i] << std::endl;
}
for (auto&& number : stlVector)
{
std::cout << number << endl;
}
return 0;
}
清单 7-4
使用 STL vector
```

`vector` 和 `array` 定义的主要区别在于缺少大小。由于 `vector` 是可调整大小的，因此限制其可包含的元素数量意义不大。这一点体现在 `main` 函数中的传统 `for` 循环中。你可以看到，循环结束条件通过将索引与 `size` 方法返回的值进行比较来检查是否完成。在这种情况下，`size` 将返回 5，因为 `vector` 包含五个元素。清单 7-5 让你看到 `vector` 可以在运行时调整大小，这与 `array` 不同。

```
#include 
#include 
#include 
using namespace std;
int main(int argc, char* argv[])
{
vector stlVector{ 10, 65, 3000, 2, 49 };
cout << "The size is: " << stlVector.size() << endl;
stlVector.emplace_back( 50 );
cout << "The size is: " << stlVector.size() << endl;
for (auto&& number : stlVector)
{
std::cout << number << endl;
}
return 0;
}
清单 7-5
调整 vector 的大小
```

清单 7-5 的输出结果如图 7-1 所示。

![../images/326982_2_En_7_Chapter/326982_2_En_7_Fig1_HTML.jpg](img/326982_2_En_7_Fig1_HTML.jpg)

图 7-1 清单 7-5 生成的输出，显示一个正在增长的 `vector`

图 7-1 显示，在调用 `emplace_back` 后，`vector` 的大小从 5 增长到了 6。基于范围的 for 循环打印出存储在 `vector` 中的所有值。你可以看到 `emplace_back` 已将值添加到 `vector` 的末尾。

`vector` 调整大小的方式是由实现定义的，这意味着这取决于你所使用的库的供应商。所有实现都使用类似的方法进行操作。它们通常会在内部为新 `array` 分配内存，该数组包含 `vector` 的当前大小以及一些用于新值的可变数量的空槽位。清单 7-6 包含的代码使用 `capacity` 方法来确定 `vector` 在调整大小之前能够存储多少个元素。

```
#include 
#include 
#include 
using namespace std;
int main(int argc, char* argv[])
{
vector stlVector
{
1,
2,
3,
4,
5,
6,
7,
8,
9,
10,
11,
12,
13,
14,
15,

};
cout << "The size is: " << stlVector.size() << endl;
cout << "The capacity is: " << stlVector.capacity() << endl;
stlVector.emplace_back(17);
cout << "The size is: " << stlVector.size() << endl;
cout << "The capacity is: " << stlVector.capacity() << endl;
for (auto&& number : stlVector)
{
std::cout << number << std::endl;
}
return 0;
}
清单 7-6
调整大小的 vector
```

清单 7-6 中的代码创建了一个包含 16 个元素的 `vector`。图 7-2 显示了添加新元素对 `vector` 容量的影响。

![../images/326982_2_En_7_Chapter/326982_2_En_7_Fig2_HTML.jpg](img/326982_2_En_7_Fig2_HTML.jpg)

图 7-2 输出显示使用 Microsoft Visual Studio 2013 STL 时 `vector` 容量的增加

图 7-2 显示，向 `vector` 添加一个值并不会导致其大小增加一个元素。微软决定其 STL 的实现会将 `vector` 的容量增加 50%。当向一个大小为 16 的 `vector` 添加一个新元素时，会为八个新元素增加容量。

也可以将元素添加到 `vector` 中除末尾之外的其他位置。清单 7-7 展示了如何使用 `emplace` 方法来实现此目的。

```
#include 
#include 
#include 
using namespace std;
int main(int argc, char* argv[])
{
vector stlVector
{
1,
2,
3,
4,

};
auto iterator = stlVector.begin() + 2;
stlVector.emplace(iterator, 6);
for (auto&& number : stlVector)
{
std::cout << number << std::endl;
}
return 0;
}
清单 7-7
向 vector 中的任意位置添加元素
```

清单 7-7 使用迭代器将值 6 放入 `vector` 的第三个位置。此操作会在必要时增加 `vector` 的容量，并将该位置之后的所有元素向右移动一位。图 7-3 显示了此操作的输出。

![../images/326982_2_En_7_Chapter/326982_2_En_7_Fig3_HTML.jpg](img/326982_2_En_7_Fig3_HTML.jpg)

图 7-3 清单 7-7 的输出，显示插入到 `vector` 中第三个位置的元素

也可以从 `vector` 中移除元素。清单 7-8 展示了使用指向最后一个元素的迭代器来移除 `vector` 中每个元素的代码。

```
#include 
#include 
#include 
using namespace std;
int main(int argc, char* argv[])
{
vector stlVector
{
1,
2,
3,
4,
5,
6,
7,
8,
9,
10,
11,
12,
13,
14,
15,

};
cout  0)
{
auto iterator = stlVector.end() - 1;
stlVector.erase(iterator);
}
cout << endl << endl << "The size is: " << stlVector.size() << endl;
cout << "The capacity is: " << stlVector.capacity() << endl << endl;
for (auto&& number : stlVector)
{
std::cout << number << ", ";
}
std::cout << std::endl;
return 0;
}
清单 7-8
从 vector 中移除元素
```

清单 7-8 的 `main` 函数中的 `while` 循环逐个擦除 `vector` 中的每个元素。这会改变 `vector` 的大小，但不会改变其容量。清单 7-9 添加了用于减少 `vector` 容量的代码。

```
#include 
#include 
#include 
using namespace std;
int main(int argc, char* argv[])
{
vector stlVector
{
1,
2,
3,
4,
5,
6,
7,
8,
9,
10,
11,
12,
13,
14,
15,

};
while (stlVector.size() > 0)
{
auto iterator = stlVector.end() - 1;
stlVector.erase(iterator);
if ((stlVector.size() * 2) == stlVector.capacity())
{
stlVector.shrink_to_fit();
}
cout << "The size is: " << stlVector.size() << endl;
cout << "The capacity is: " << stlVector.capacity() << endl << endl;
}
return 0;
}
清单 7-9
减少 vector 的容量
```

当 `while` 循环移除元素时，它还会检查 `vector` 的大小何时达到容量的一半。当满足此条件时，会调用 `shrink_to_fit` 方法。图 7-4 显示了 `shrink_to_fit` 对 `vector` 容量的影响。

![../images/326982_2_En_7_Chapter/326982_2_En_7_Fig4_HTML.jpg](img/326982_2_En_7_Fig4_HTML.jpg)

图 7-4 `shrink_to_fit` 对 `vector` 容量的影响

调整 `vector` 的大小（无论是增大还是减小）都会带来性能开销。必须分配新的内存，并且内部数组中的元素必须从一个数组转移到另一个数组。在这种情况下，建议做两件事：

*   计算出运行时可以添加到 `vector` 的最大元素数量，并使用 `reserve` 方法仅分配一次所需的内存量。

*   确定是否可以完全避免使用 `vector`，而使用 `array` 来创建一个对象池。这可以通过使用诸如最近最少使用算法之类的方案重用数组中的元素来实现。

## 方案 7-3：存储一组不断变化的元素

### 问题

你有一组数据，需要不断地在任意位置插入和删除元素。

### 解决方案

STL 提供了两种容器，能够高效地在容器中间进行插入和删除操作。它们是 `list` 和 `forward_list` 容器。

## 工作原理

`array` 和 `vector` 容器将元素存储在连续的内存中。这利用了现代 CPU 架构的优势，使得对集合的迭代非常快速。`array` 容器在运行时不能添加或删除元素；只能修改元素。`vector` 容器可以添加和删除元素，但这需要重新分配内存，并将所有元素从旧内存块转移到新内存块。

另一方面，`list` 容器并不将元素存储在连续的内存块中。相反，列表中的每个元素都存储在一个独立的节点中，该节点包含指向列表中下一个和上一个元素的指针。这使得 `list` 容器能够进行双向遍历。`forward_list` 只存储指向下一个元素的指针，而不存储指向上一个元素的指针，因此只能从前向后遍历。在列表中添加和删除元素，只需更新指向列表结构中下一个和上一个节点的指针，操作非常简单。

这种非连续存储会导致遍历列表时的性能损失。CPU 缓存无法始终预加载列表中的下一个元素；因此，对于需要频繁遍历的数据集，应避免使用这些结构。它们的优势在于能够快速插入和删除节点。清单 7-10 展示了 `list` 容器的使用。

```cpp
#include <iostream>
#include <list>
#include <iterator>
using namespace std;
int main(int argv, char* argc[])
{
    list myList{ 1, 2, 3, 4, 5 };
    myList.emplace_front(6);
    myList.emplace_back(7);
    auto forwardIter = myList.begin();
    ++forwardIter;
    ++forwardIter;
    myList.emplace(forwardIter, 9);
    auto reverseIter = myList.end();
    --reverseIter;
    --reverseIter;
    --reverseIter;
    myList.emplace(reverseIter, 8);
    for (auto&& number : myList)
    {
        cout << number << endl;
    }
    return 0;
}
清单 7-10
使用 `list`
```

清单 7-10 的 `main` 函数中使用的 `list` 容器允许通过 `begin()` 或 `end()` 返回的迭代器进行向前和向后遍历。图 7-5 包含了遍历该 `list` 时生成的输出，你可以看到添加元素的任意顺序。

![../images/326982_2_En_7_Chapter/326982_2_En_7_Fig5_HTML.jpg](img/326982_2_En_7_Fig5_HTML.jpg)

图 7-5

遍历清单 7-10 中 `list` 容器时的输出

清单 7-11 展示了使用 `forward_list` 的类似代码。

```cpp
#include <iostream>
#include <forward_list>
#include <iterator>
using namespace std;
int main(int argv, char* argc[])
{
    forward_list myList{ 1, 2, 3, 4, 5 };
    myList.emplace_front(6);
    auto forwardIter = myList.begin();
    ++forwardIter;
    ++forwardIter;
    myList.emplace_after(forwardIter, 9);
    for (auto&& number : myList)
    {
        cout << number << endl;
    }
    return 0;
}
清单 7-11
使用 `forward_list`
```

与清单 7-10 相比，清单 7-11 中有一些不同之处。`forward_list` 不包含 `emplace()` 和 `emplace_back()` 方法。它包含 `emplace_front()` 和 `emplace_after()`，允许你将元素添加到 `forward_list` 的开头，或者 `forward_list` 中某个特定位置之后。

## 配方 7-4：在支持快速查找的容器中存储排序对象

### 问题

你有一个大型对象集合，希望它们保持有序，并且需要频繁查找以找到特定信息。

### 解决方案

STL 提供了 `set` 和 `map` 容器，它们可以自动对其对象进行排序，并提供非常快速的搜索特性。

### 工作原理

`set` 和 `map` 容器是关联式容器。这意味着它们将数据元素与一个键关联起来。对于 `set` 而言，键就是对象或值本身；而对于 `map`，键则是与对象或值一同提供的另一个值。

这些容器通过二叉搜索树实现，这也是它们能够提供自动排序和快速查找特性的原因。二叉搜索树通过比较对象的键来运作。如果一个对象的键小于当前节点的键，则将其添加到左侧；如果大于，则添加到右侧。

注意：实际上，你可以为这两个容器提供一个函数，用于自行指定排序顺序。

清单 7-12 展示了如何创建一个将元素从小到大排序的 `set`。

```cpp
#include <iostream>
#include <set>
#include <string>
#include <cstdint>
using namespace std;
class SetObject
{
private:
    string m_Name;
    int32_t m_Key{};
public:
    SetObject(int32_t key, const string& name)
        : m_Name{ name }
        , m_Key{ key }
    {
    }
    SetObject(int32_t key)
        : SetObject(key, "")
    {
    }
    const string& GetName() const
    {
        return m_Name;
    }
    int32_t GetKey() const
    {
        return m_Key;
    }
    bool operator<(const SetObject& other) const
    {
        return m_Key < other.m_Key;
    }
};
int main(int argv, char* argc[])
{
    set<SetObject> mySet
    {
        { 6, "Six" },
        { 3, "Three" },
        { 4, "Four" },
        { 1, "One" },
        { 2, "Two" }
    };
    for (auto&& number : mySet)
    {
        cout << number.GetName() << endl;
    }
    return 0;
}
清单 7-12
使用 `set`
```

清单 7-12 的 `main` 函数中定义的 `set` 使用五个 `SetObject` 实例进行了初始化。每个实例都存储了一个整数键和该键的 `string` 表示形式。默认情况下，`set` 会将其包含的元素从低到高排序。这一点在图 7-6 中得到了验证。

![../images/326982_2_En_7_Chapter/326982_2_En_7_Fig6_HTML.jpg](img/326982_2_En_7_Fig6_HTML.jpg)

图 7-6

清单 7-12 中代码生成的输出

类对象的排序是通过运算符重载实现的。`SetObject` 类重载了 `<` 和 `>` 运算符，这使得该类能够与这些运算符一起使用。当添加新元素时，`set` 会调用一个比较函数，该函数决定了元素在 `set` 中应出现的顺序。**默认情况**下会调用元素上的 `<` 运算符。如你所见，`SetObject` 类在运算符中比较 `m_Key` 变量，以确定它们应被存储的顺序。

清单 7-13 展示了如何修改默认的 `set`，使其将元素从高到低排序。

```cpp
#include <iostream>
#include <set>
#include <string>
#include <cstdint>
#include <functional>
using namespace std;
class SetObject
{
private:
    string m_Name;
    int32_t m_Key{};
public:
    SetObject(int32_t key, const string& name)
        : m_Name{ name }
        , m_Key{ key }
    {
    }
    SetObject(int32_t key)
        : SetObject(key, "")
    {
    }
    const string& GetName() const
    {
        return m_Name;
    }
    int32_t GetKey() const
    {
        return m_Key;
    }
    bool operator<(const SetObject& other) const
    {
        return m_Key < other.m_Key;
    }
};
int main(int argv, char* argc[])
{
    set<SetObject, greater<SetObject>> mySet
    {
        { 6, "Six" },
        { 3, "Three" },
        { 4, "Four" },
        { 1, "One" },
        { 2, "Two" }
    };
    for (auto&& number : mySet)
    {
        cout << number.GetName() << endl;
    }
    return 0;
}
清单 7-13
在 `set` 中将元素从高到低排序
```

清单 7-12 和清单 7-13 之间唯一的区别在于，后者为 `set` 添加了第二个模板参数。清单 7-13 提供了来自 `<functional>` 头文件的 `greater` 模板。该模板会从一个函数中创建一个方法，该方法可以对两个 `SetObject` 实例调用 `>` 运算符。你可以想象，默认的 `set` 隐含了一个 `less` 参数：

```
set<SetObject, less<SetObject>>
```

图 7-7 展示了元素从高到低排序的 `set` 所产生的输出结果。

![../images/326982_2_En_7_Chapter/326982_2_En_7_Fig7_HTML.jpg](img/326982_2_En_7_Fig7_HTML.jpg)

图 7-7

使用 `greater` 从高到低排序的 `set`

清单 7-14 展示了如何在初始化后向 `set` 添加元素。

```cpp
#include <iostream>
#include <set>
#include <string>
#include <cstdint>
#include <functional>
using namespace std;
class SetObject
{
private:
    string m_Name;
    int32_t m_Key{};
public:
    SetObject(int32_t key, const string& name)
        : m_Name{ name }
        , m_Key{ key }
    {
    }
    SetObject(int32_t key)
        : SetObject(key, "")
    {
    }
    const string& GetName() const
    {
        return m_Name;
    }
    int32_t GetKey() const
    {
        return m_Key;
    }
    bool operator<(const SetObject& other) const
    {
        return m_Key < other.m_Key;
    }
};
int main(int argv, char* argc[])
{
    set<SetObject, greater<SetObject>> mySet
    {
        { 6, "Six" },
        { 3, "Three" },
        { 4, "Four" },
        { 1, "One" },
        { 2, "Two" }
    };
    mySet.emplace(5, "Five");
    for (auto&& number : mySet)
    {
        cout << number.GetName() << endl;
    }
    return 0;
}
清单 7-14
向 `set` 添加元素
```

如清单 7-14 所示，`emplace()` 方法可用于向 `set` 添加新元素。图 7-8 显示，在 `greater` 排序规则下，新元素被插入到了 `set` 中的正确位置。

![../images/326982_2_En_7_Chapter/326982_2_En_7_Fig8_HTML.jpg](img/326982_2_En_7_Fig8_HTML.jpg)

图 7-8

显示新元素已被添加到 `set` 中的正确位置

`map` 容器与 `set` 容器非常相似，区别在于 `map` 的键是独立于对象值存储的。清单 7-15 展示了创建 `map` 容器的代码。

```cpp
#include <iostream>
#include <map>
#include <string>
#include <cstdint>
#include <utility>
using namespace std;
class MapObject
{
private:
    string m_Name;
public:
    MapObject(const string& name)
        : m_Name{ name }
    {
    }
    const string& GetName() const
    {
        return m_Name;
    }
};
int main(int argv, char* argc[])
{
    map<int32_t, MapObject> myMap
    {
        pair(6, MapObject("Six")),
        pair(3, MapObject("Three")),
        pair(4, MapObject("Four")),
        pair(1, MapObject("One")),
        pair(2, MapObject("Two"))
    };
    myMap.emplace(5, MapObject("Five"));
    for (auto&& number : myMap)
    {
        cout << number.second.GetName() << endl;
    }
    return 0;
}
清单 7-15
创建 `map`
```

清单 7-15 使用 `map` 替代 `set`，实现了与清单 7-14 中代码完全相同的结果。`MapObject` 类既不包含键，也不包含任何用于比较使用此类实例化的对象的重载运算符。这是因为 `map` 的键是独立于数据存储的。元素通过 `pair` 模板添加到 `map` 中，每个 `pair` 将一个键值与一个对象关联起来。

`map` 的代码比 `set` 更冗长；然而，它所包含的对象可以更简单。当键与类中其余数据无关时，`map` 是比 `set` 更好的选择。具有自然顺序且已经可比较的对象，是存储在 `set` 中的理想候选。

指向 `map` 的迭代器也是一个 `pair`。可以通过迭代器上的 `second` 字段检索其包含的 `MapObject`，而 `first` 则存储键值。遍历 `map` 或 `set` 是一项较慢的操作，因为元素不存储在连续的内存中。关联式容器的主要优势在于其快速的查找能力，而排序则是一个次要优势，出于性能原因应谨慎使用。

## 方案 7-5：在容器中存储未排序元素以实现极速查找

### 问题

你有一组数据，这些数据不需要排序，但会被用于频繁的查找和数据检索。

### 解决方案

STL 为此提供了 `unordered_set` 和 `unordered_map` 容器。

### 工作原理

`unordered_set` 和 `unordered_map` 容器以哈希映射的形式实现。哈希映射能够提供对象的常量时间插入、删除和查找操作。常量时间意味着无论容器中有多少元素，这些操作所花费的时间都是相同的。

由于 `unordered_set` 和 `unordered_map` 是哈希映射，它们依赖于提供的哈希函数，该函数可以将你的数据转换为数值。清单 7-16 展示了如何创建一个集合来存储可被哈希和比较的用户自定义类。

```cpp
#include <iostream>
#include <unordered_set>
#include <functional>
#include <string>
#include <forward>
using namespace std;
class SetObject;
namespace std
{
template<>
class hash<SetObject>
{
public:
template<typename... Args>
size_t operator()(Args&&... setObject) const
{
return hash<string>()((forward<Args>(setObject...)).GetName());
}
};
}
class SetObject
{
private:
string m_Name;
size_t m_Hash{};
public:
SetObject(const string& name)
: m_Name{ name }
, m_Hash{ hash<SetObject>()(*this) }
{
}
const string& GetName() const
{
return m_Name;
}
const size_t& GetHash() const
{
return m_Hash;
}
bool operator==(const SetObject& other) const
{
return m_Hash == other.m_Hash;
}
};
int main(int argv, char* argc[])
{
unordered_set<SetObject> mySet;
mySet.emplace("Five");
mySet.emplace("Three");
mySet.emplace("Four");
mySet.emplace("One");
mySet.emplace("Two");
for(auto& obj : mySet)
cout << obj.GetName() << " " << obj.GetHash() << endl;
}
return 0;
}
清单 7-16
使用 `unordered_set`
```

使用 `unordered_set` 存储类对象需要一些难以理解的代码。首先，我们对 `hash` 模板进行了偏特化。这使我们能够创建一个可以为 `SetObject` 类生成哈希值的函数。这是通过传递一个 `SetObject` 实例并调用针对 `string` 的 STL `hash` 函数来实现的。`SetObject` 实例通过*通用引用*和 `forward` 函数传递给 `()` 运算符，以实现*完美转发*。

> **注意**
> 模板将在第 9 章中介绍；通用引用以及左值、右值和完美转发将在第 2 章中介绍。

`SetObject` 类需要一个重载的 `==` 运算符才能在 `unordered_set` 中正常运行。如果缺少这个运算符，代码将无法编译。`m_Hash` 成员变量并非必需。我将其包含进来只是为了向你展示 `hash` 创建的值，以及如何自行调用哈希函数。如果 `m_Hash` 变量不存在，你可以比较 `m_Name` 字符串是否相等。图 7-9 显示了此代码生成的输出结果。

![../images/326982_2_En_7_Chapter/326982_2_En_7_Fig9_HTML.jpg](img/326982_2_En_7_Fig9_HTML.jpg)

图 7-9

清单 7-16 生成的输出

只要键的类型是 STL 已经能够哈希的类型，`unordered_map` 就不会有创建自定义哈希函数的困难。清单 7-17 展示了一个使用整数作为键的 `unordered_map`。

```cpp
#include <iostream>
#include <unordered_map>
#include <functional>
#include <string>
using namespace std;
class MapObject
{
private:
string m_Name;
public:
MapObject(const string& name)
: m_Name{ name }
{
}
const string& GetName() const
{
return m_Name;
}
};
int main(int argv, char* argc[])
{
unordered_map<int, MapObject> myMap;
myMap.emplace(pair<int, MapObject>(5, MapObject("Five")));
myMap.emplace(pair<int, MapObject>(3, MapObject("Three")));
myMap.emplace(pair<int, MapObject>(4, MapObject("Four")));
myMap.emplace(pair<int, MapObject>(1, MapObject("One")));
myMap.emplace(pair<int, MapObject>(2, MapObject("Two")));
for(auto& pair : myMap)
cout << pair.first << " " << pair.second.GetName() << endl;
}
return 0;
}
清单 7-17
使用 `unordered_map`
```

清单 7-17 展示了 `unordered_map` 容器将键值对作为其元素存储。`pair` 的第一个字段存储键，而 `pair` 的第二个字段存储值，在本例中是一个 `MapObject` 实例。

## 方案 7-6：使用 C++20 指定初始化

### 问题

你希望尝试 C++20 的新特性——指定初始化。

### 解决方案

Visual Studio 2019 版本 16.4 或更高版本支持 C++ 的新特性——指定初始化。不过，你需要进入项目设置，选择 C++ 语言标准为 C++ 最新工作草案，而不是 ISO C++17，因为旧版本不支持此特性。

### 工作原理

此特性引入了一种新语法，通过指定公共数据成员指示符对，然后通过直接初始化或花括号两种方式来初始化对象属性，从而初始化聚合体。C++20 提案列出了支持此新特性的理由：

1.  提高可读性和明确性。数据成员被赋予了名称。
2.  更灵活和可持续的聚合初始化。如果数据成员未直接初始化，它将接收一个默认值。但是，成员必须按顺序初始化。
3.  增加 C 和 C++ 之间的互操作性。通过与 C 的指定初始化兼容，C++ 与 C 代码的互操作性更强。

尝试使用 Visual Studio 2019 16.4 或更高版本运行以下代码，以查看此特性的实际效果。

```cpp
//指定初始化 C++ 20
//别忘了将 Visual Studio 19 设置为 C++ 最新工作草案 C++ 版本
// 20，而不是 ISO 17！
#include <iostream>
#include <string>
using namespace std;
struct person { string name; int age; int weight; float height; };
int main()
{
//两种设置值的方式：等号初始化器或花括号初始化器。
person bill{ .name{"Bill"}, .age = 22, .weight = 180, .height{6.2} };
// 如果指示符顺序与声明顺序不匹配，你会得到一个错误
person sally{ .name= "Sally", .age = 19, .weight = 120 };
// var. height 由于被省略，初始化为 0
//打印数据
cout << "Person " << bill.name << " has a height of " << bill.height << endl;
cout << "Person " << sally.name << " has a height of " << sally.height << endl;
return 0;
}
清单 7-18
C++ 20 中的指定初始化
```