# 8. STL 算法

STL 提供了一组算法，这些算法可以与它提供的容器一起使用。所有这些算法都使用迭代器。迭代器是一种抽象机制，允许在许多不同的 STL 集合上进行遍历操作。本章涵盖迭代器以及一些不同的算法及其用途。

## 方案 8-1：使用迭代器定义容器内的序列

### 问题

你有一个 STL 容器，并希望在该容器内标记一个从特定点开始和结束的序列。

### 解决方案

STL 提供了与所有容器一起使用的迭代器，可用于表示容器内序列的开始和结束。该序列可以包含容器中的每个节点，也可以包含容器中节点的子集。

### 工作原理

迭代器的设计旨在以类似于指针的方式工作。它们的语法最终也非常相似。你可以在代码清单 8-1 中看到迭代器的使用。

```cpp
#include
#include
#include
using namespace std;
int main(int arcg, char* argv[])
{
    using IntVector = vector;
    using IntVectorIterator = IntVector::iterator;
    IntVector myVector{ 0, 1, 2, 3, 4 };
    for (IntVectorIterator iter = myVector.begin(); iter != myVector.end(); ++iter)
    {
        cout << "The value is: " << *iter << endl;
    }
    return 0;
}
```

**代码清单 8-1** 将迭代器与 `vector` 结合使用

在代码清单 8-1 的 `main` 函数中创建了一个 `int` 类型的 `vector`。使用类型别名创建了一个新的 `IntVector` 类型来表示这种集合类型。第二个别名用于表示与此集合一起使用的 `iterator` 的类型。可以看到，`iterator` 类型是通过最初的 `vector` 类型来访问的。这是必要的，因为 `iterator` 也必须操作与 `vector` 本身相同的对象类型。将迭代器类型包含在 `vector` 类型中，可以让你同时为两者指定要操作的类型，在本例中为 `int32_t`。

在 `for` 循环中，使用 `iterator` 类型来获取对 `myVector` 集合开头和结尾的引用。`vector` 的 `begin` 和 `end` 方法返回迭代器。如果表示集合开头的 `iterator` 等于表示集合结尾的迭代器，则称该集合为空。这是 `iterator` 与指针共有的第一个特性：它们是可以比较的。

`for` 循环中的 `iter` 变量被初始化为 `vector::begin` 方法返回的值。`for` 循环一直执行，直到 `iter` 变量等于 `vector::end` 方法返回的 `iterator`。这表明集合中的值序列可以由两个 `iterator` 表示，一个在序列的开头，一个在序列的结尾。`iterator` 提供了一个递增运算符，允许将 `iterator` 移动到序列中的下一个元素。这就是 `for` 循环中的 `iter` 变量如何被初始化为 `begin` 返回的 `iterator`，并与 `end` 进行比较，直到序列遍历完成。这也是 `iterator` 与指针共有的另一个特性：递增或递减会将迭代器移动到序列中的下一个或上一个元素。

**注意**
并非所有迭代器都支持递增和递减操作。在接下来的段落中，你会看到一些这样的情况。

关于 `iterator` 需要介绍的最后一个重要操作是解引用运算符。你可能从标准指针操作中熟悉它，这是迭代器与指针共有的最后一个特性。从代码清单 8-1 中可以看到，解引用运算符用于检索 `iterator` 所代表的值。在这个例子中，解引用用于从集合中检索每个迭代器，以便发送到控制台。图 8-1 展示了这种情况。

![图 8-1](img/326982_2_En_8_Fig1_HTML.jpg)
**图 8-1** 遍历 `myVector` 集合时代码清单 8-1 的输出

尝试在不使用解引用运算符的情况下打印 `iterator` 会导致编译错误，因为 `cout::<<` 运算符不支持 `iterator` 类型。

代码清单 8-1 中的代码使用的是标准的前向迭代器。这种类型的迭代器提供对容器中每个元素的非常量访问。代码清单 8-2 展示了此属性的含义。

```cpp
#include
#include
#include
using namespace std;
int main(int arcg, char* argv[])
{
    using IntVector = vector;
    using IntVectorIterator = IntVector::iterator;
    IntVector myVector(5, 0);
    int32_t value{ 0 };
    for (IntVectorIterator iter = myVector.begin(); iter != myVector.end(); ++iter)
    {
        *iter = value++;
    }
    for (IntVectorIterator iter = myVector.begin(); iter != myVector.end(); ++iter)
    {
        cout << "The value is: " << *iter << endl;
    }
    return 0;
}
```

**代码清单 8-2** 使用非常量迭代器

如果你将代码清单 8-2 与代码清单 8-1 进行比较，你会发现 `myVector` 集合的初始化方式不同。代码清单 8-2 将 `vector` 初始化为包含五个值为 0 的副本。然后，一个 `for` 循环遍历 `vector`，并使用 `iterator` 解引用运算符将后递增的值变量赋值给 `myVector` 中的每个位置。这是可能的，因为 `iterator` 类型具有非常量性质。如果你希望使用一个已知不应具有对其值的写权限的 `iterator`，那么你可以使用 `const_iterator`，如代码清单 8-3 所示。

```cpp
#include
#include
#include
using namespace std;
int main(int arcg, char* argv[])
{
    using IntVector = vector;
    using IntVectorIterator = IntVector::iterator;
    using ConstIntVectorIterator = IntVector::const_iterator;
    IntVector myVector(5, 0);
    int32_t value{ 0 };
    for (IntVectorIterator iter = myVector.begin(); iter != myVector.end(); ++iter)
    {
        *iter = value++;
    }
    for (ConstIntVectorIterator iter = myVector.cbegin(); iter != myVector.cend(); ++iter)
    {
        cout << "The value is: " << *iter << endl;
    }
    return 0;
}
```

**代码清单 8-3** 使用 `const_iterator`

代码清单 8-3 在第二个 `for` 循环中使用 `vector::cbegin` 和 `vector::cend` 方法来访问 `myVector` 的元素，而不提供写权限。任何尝试将值赋给 `const_iterator` 的行为都会在尝试构建程序时导致编译错误。C++ 集合提供的 `iterator` 和 `const_iterator` 类型都是前向迭代器的示例。这意味着它们都按照你期望的顺序遍历集合，从头到尾。STL 集合还支持 `reverse_iterator` 和 `const_reverse_iterator` 类型。这些允许你向后遍历序列。代码清单 8-4 展示了使用 `reverse_iterator` 从高到低初始化 `myVector` 集合。

```cpp
#include
#include
#include
using namespace std;
int main(int arcg, char* argv[])
{
    using IntVector = vector;
    using IntVectorIterator = IntVector::iterator;
    using ConstIntVectorIterator = IntVector::const_iterator;
    using ReverseIntVectorIterator = IntVector::reverse_iterator;
    using ConstReverseIntVectorIterator = IntVector::const_reverse_iterator;
    IntVector myVector(5, 0);
    int32_t value { 0 };
    for (ReverseIntVectorIterator iter = myVector.rbegin(); iter != myVector.rend(); ++iter)
    {
        *iter = value++;
    }
    for (ConstIntVectorIterator iter = myVector.cbegin(); iter != myVector.cend(); ++iter)
    {
        cout << "The value is: " << *iter << endl;
    }
    return 0;
}
```

**代码清单 8-4** 使用 `reverse_iterator` 初始化 `myVector`

代码清单 8-4 展示了 `reverse_iterator` 应与 `vector` 提供的 `rbegin` 和 `rend` 方法一起使用。递增 `reverse_iterator` 会导致它在集合中向后移动。图 8-2 展示了 `myVector` 集合以相反顺序存储了这些值。

![图 8-2](img/326982_2_En_8_Fig2_HTML.jpg)
**图 8-2** `myVector` 中的值以相反顺序排列

图 8-2 中的输出也可以使用代码清单 8-5 中的代码实现，该代码使用 `const_reverse_iterator` 来打印这些值。

```cpp
#include
#include
#include
using namespace std;
int main(int arcg, char* argv[])
{
    using IntVector = vector;
    using IntVectorIterator = IntVector::iterator;
    using ConstIntVectorIterator = IntVector::const_iterator;
    using ReverseIntVectorIterator = IntVector::reverse_iterator;
    using ConstReverseIntVectorIterator = IntVector::const_reverse_iterator;
    IntVector myVector(5, 0);
    int32_t value{ 0 };
    for (IntVectorIterator iter = myVector.begin(); iter != myVector.end(); ++iter)
    {
        *iter = value++;
    }
    for (ConstReverseIntVectorIterator iter = myVector.crbegin();
         iter != myVector.crend();
         ++iter)
    {
        cout << "The value is: " << *iter << endl;
    }
    return 0;
}
```

**代码清单 8-5** 使用 `const_reverse_iterator` 反向打印 `myVector`

代码清单 8-5 使用 `const_reverse_iterator` 以及 `crbegin` 和 `crend` 方法，从最后一个元素到第一个元素遍历集合，并以相反顺序打印这些值。

迭代器将在本章的其余部分扮演重要角色，因为它们被用作 STL 提供的算法的输入。

## 配方 8-2：对容器中的每个元素调用函数

### 问题

你有一个容器，希望用一种简单的方法对每个元素调用一个函数。

### 解决方案

STL 提供了 `for_each` 函数，它接受一个起始迭代器、一个结束迭代器以及一个函数，该函数会对这两个迭代器之间的每个元素进行调用。

### 工作原理

`for_each` 函数可以传入两个迭代器。这两个迭代器定义了容器中需要遍历的起点和终点。第三个参数是一个函数，该函数会对每个元素进行调用。元素本身会被传入该函数。清单 8-6 展示了 `for_each` 函数的用法。

```cpp
#include
#include
#include
#include
using namespace std;
int main(int argc, char* argv[])
{
    vector myVector
    {
        1,
        2,
        3,
        4,

    };
    for_each(myVector.begin(), myVector.end(),
        [](int32_t value)
        {
            cout << value << endl;
        });
    return 0;
}
```

**清单 8-6** `for_each` 算法

清单 8-6 中的代码创建了一个包含五个元素的 `vector`，这些元素是数字 1 到 5。`for_each` 函数接收由 `begin` 和 `end` 方法返回的迭代器，以定义应传递给参数 3 中提供的函数的值的范围。参数 3 是一个未命名函数或 lambda 表达式。

lambda 表达式的方括号表示捕获列表。该列表用于允许 lambda 表达式访问其创建所在函数中存在的变量。在本例中，我们没有从函数中捕获任何变量。圆括号表示参数列表。清单 8-1 中的 lambda 表达式接受一个 `int32_t` 作为参数，因为这是 `vector` 中存储的类型。花括号表示函数体，与标准函数体的作用相同。执行此代码将产生如图 8-3 所示的输出。

![图 8-3](img/326982_2_En_8_Fig3_HTML.jpg)
**图 8-3** 清单 8-6 中 `for_each` 和 lambda 表达式生成的输出

之所以生成此输出，是因为 `for_each` 算法将 `myVector` 中每个位置的整数传递给提供的函数（在本例中是一个 lambda 表达式）。

## 配方 8-3：查找容器中的最大值和最小值

### 问题

有时你会希望找到容器中的最大值或最小值。

### 解决方案

STL 提供了允许你在 STL 容器中查找最大值和最小值的算法。这些算法是 `min_element` 和 `max_element` 函数。

### 工作原理

#### 查找容器中的最小值

`min_element` 函数通过接受一个指向给定序列开头和结尾的 `iterator` 来工作。它会遍历此序列并找到该序列中包含的最小值。清单 8-7 展示了该算法的用法。

```cpp
#include <vector>
#include <algorithm>
#include <iostream>
using namespace std;

int main(int argc, char* argv[])
{
    vector<int> myVector{ 4, 10, 6, 9, 1 };
    auto minimum = min_element(myVector.begin(), myVector.end());
    cout << "Minimum value: " << *minimum << endl;
    return 0;
}
```
**清单 8-7 使用 `min_element` 算法**

在此例中，你可以看到使用了一个 `vector` 来存储 `integer` 元素。`min_element` 函数接收表示 `vector` 所包含序列开头和结尾的 `iterator`。该算法返回一个指向包含最小值的元素的 `iterator`。这里我使用了 `auto` 来避免写出迭代器类型的完整形式（即 `vector<int>::iterator`）。在输出值的行中，可以清楚地看到返回了一个迭代器。需要使用指针解引用运算符从迭代器中检索 `integer` 值。你可以看到代码生成的输出，如图 8-4 所示。

![../images/326982_2_En_8_Chapter/326982_2_En_8_Fig4_HTML.jpg](img/326982_2_En_8_Fig4_HTML.jpg)
**图 8-4 清单 8-7 的输出，显示了检索到的最小值**

清单 8-7 中的容器展示了一个简单的情况，即容器存储整数值。这种情况很简单，因为两个 `int` 变量已经可以使用 `<` 运算符进行比较。你可以通过在自己的类中提供重载的 `<` 运算符，将 `min_element` 用于自定义类。你可以在清单 8-8 中看到一个示例。

```cpp
#include <vector>
#include <algorithm>
#include <iostream>
using namespace std;

class MyClass
{
private:
    int m_Value;
public:
    MyClass(const int value)
        : m_Value{ value }
    {
    }

    int GetValue() const
    {
        return m_Value;
    }

    bool operator<(const MyClass& other) const
    {
        return m_Value < other.m_Value;
    }
};

int main(int argc, char* argv[])
{
    vector<MyClass> myVector{ 4, 10, 6, 9, 1 };
    auto minimum = min_element(myVector.begin(), myVector.end());
    if (minimum != myVector.end())
    {
        cout << "Minimum value: " << (*minimum).GetValue() << endl;
    }
    return 0;
}
```
**清单 8-8 将 `min_element` 与包含 `<` 运算符的类结合使用**

清单 8-8 与清单 8-7 的不同之处在于，它使用了 `MyClass` 对象的 `vector`，而不是 `integer` 值的 `vector`。然而，对 `min_element` 的调用完全相同。在本例中，`min_element` 调用将遍历序列，并使用添加到 `MyClass` 类中的 `<` 运算符来查找最小值。在这种情况下，还需要防止到达序列的末尾，因为末尾元素不会指向有效对象，因此解引用并调用 `GetValue` 很可能会导致崩溃。

另一种比较非基本类型的方法是直接向 `min_element` 函数提供一个比较函数。此选项在清单 8-9 中展示。

```cpp
#include <vector>
#include <algorithm>
#include <iostream>
using namespace std;

class MyClass
{
private:
    int m_Value;
public:
    MyClass(const int value)
        : m_Value{ value }
    {
    }

    int GetValue() const
    {
        return m_Value;
    }
};

bool CompareMyClasses(const MyClass& left, const MyClass& right)
{
    return left.GetValue() < right.GetValue();
}

int main(int argc, char* argv[])
{
    vector<MyClass> myVector{ 4, 10, 6, 9, 1 };
    auto minimum = min_element(myVector.begin(), myVector.end(), CompareMyClasses);
    if (minimum != myVector.end())
    {
        cout << "Minimum value: " << (*minimum).GetValue() << endl;
    }
    return 0;
}
```
**清单 8-9 将单独的函数与 `min_element` 结合使用**

在清单 8-9 中，我们向 `min_element` 函数提供了一个指向比较函数的指针。该函数用于比较从 `MyClass` 的 `GetValue` 方法返回的值。比较函数以非常特定的方式构造，接受两个参数，这两个参数都是对 `MyClass` 对象的常量引用。如果第一个参数被评估为小于第二个参数，则该函数应返回 `true`。选择名称 `left` 和 `right` 是为了帮助可视化 `<` 运算符的通常外观。对 `min_element` 的调用被修改为包含第三个参数，即指向 `CompareMyClasses` 函数的指针。清单 8-8 和 8-9 中显示的代码产生的输出与图 8-4 中显示的输出相同。

#### 在容器中查找最大值

`min_element` 函数可用于查找序列中的最小值，而 `max_element` 函数则可用于查找最大值。该函数的使用方式与 `min_element` 函数完全相同，如清单 8-10 所示。

```cpp
#include <vector>
#include <algorithm>
#include <iostream>
using namespace std;

class MyClass
{
private:
    int m_Value;
public:
    MyClass(const int value)
        : m_Value{ value }
    {
    }

    int GetValue() const
    {
        return m_Value;
    }

    bool operator<(const MyClass& other) const
    {
        return m_Value < other.m_Value;
    }
};

bool CompareMyClasses(const MyClass& left, const MyClass& right)
{
    return left.GetValue() < right.GetValue();
}

int main(int argc, char* argv[])
{
    vector<int> myIntVector{ 4, 10, 6, 9, 1 };
    auto intMinimum = max_element(myIntVector.begin(), myIntVector.end());
    if (intMinimum != myIntVector.end())
    {
        cout << "Maximum value (int): " << *intMinimum << endl << endl;
    }

    vector<MyClass> myMyClassVector{ 4, 10, 6, 9, 1 };
    auto overrideOperatorMinimum = max_element(myMyClassVector.begin(),
                                               myMyClassVector.end());
    if (overrideOperatorMinimum != myMyClassVector.end())
    {
        cout << "Maximum value: " << (*overrideOperatorMinimum).GetValue()
             << endl << endl;
    }

    auto functionComparisonMinimum = max_element(myMyClassVector.begin(),
                                                 myMyClassVector.end(),
                                                 CompareMyClasses);
    if (functionComparisonMinimum != myMyClassVector.end())
    {
        cout << "Maximum value: " << (*functionComparisonMinimum).GetValue()
             << endl << endl;
    }
    return 0;
}
```
**清单 8-10 使用 `max_element`**

清单 8-10 展示了 `max_element` 函数可以替代 `min_element` 函数使用。重要的是要认识到，`max_element` 函数仍然使用 `<` 运算符。可能看起来 `max_element` 会改用 `>` 运算符，但使用 `<` 运算符并响应 `false` 结果（而非 `true`）来指示一个值大于另一个值，同样是有效的。

## 方案 8-4. 统计序列中某个值的出现次数

### 问题

有时你可能想知道序列中某个特定值出现了多少次。

### 解决方案

STL 提供了一个名为 `count` 的算法。该算法可以搜索一个值序列，并返回所提供值出现的次数。

### 工作原理

`count` 函数接受三个参数：起始迭代器、结束迭代器以及要查找的值。根据这三项信息，该算法将返回该值出现的次数。清单 8-11 展示了该算法的使用。

```cpp
#include <vector>
#include <algorithm>
#include <iostream>
using namespace std;

int main(int argc, char* argv[])
{
    vector<int> myVector{ 3, 2, 3, 7, 3, 8, 9, 3 };
    auto number = count(myVector.begin(), myVector.end(), 3);
    cout << "The number of 3s in myVector is: " << number << endl;
    return 0;
}
```
**清单 8-11 使用 `count` 算法**

清单 8-11 中的代码将让 `count` 函数遍历序列，并返回值 3 被遇到的次数。从图 8-5 中可以看出，此操作的结果是 4。

![../images/326982_2_En_8_Chapter/326982_2_En_8_Fig5_HTML.jpg](img/326982_2_En_8_Fig5_HTML.jpg)
**图 8-5 清单 8-11 生成的输出结果**

C++ 还提供了一些特殊的谓词函数，这些函数可以与字符数据以及 `count_if` 函数结合使用。这些函数包括用于统计大写或小写字母数量、判断字符是否为字母数字、空白字符或标点符号的函数。你可以在清单 8-12 中看到所有这些函数的实际应用。

```cpp
#include <string>
#include <algorithm>
#include <iostream>
#include <cctype>
using namespace std;

int main(int argc, char* argv[])
{
    string myString{ "Bruce Sutherland!" };
    auto numberOfCapitals = count_if(
        myString.begin(),
        myString.end(),
        [](auto&& character)
        {
            return static_cast<bool>(isupper(character));
        });
    cout << "The number of capital letters: " << numberOfCapitals << endl;

    auto numberOfLowercaseLetters = count_if(
        myString.begin(),
        myString.end(),
        [](auto&& character)
        {
            return static_cast<bool>(islower(character));
        });
    cout << "The number of lowercase letters: " << numberOfLowercaseLetters << endl;

    auto numberOfAlphanumericCharacters = count_if(
        myString.begin(),
        myString.end(),
        [](auto&& character)
        {
            return static_cast<bool>(isalpha(character));
        });
    cout << "The number of alphabetic characters: " << numberOfAlphanumericCharacters << endl;

    auto numberOfPunctuationCharacters = count_if(
        myString.begin(),
        myString.end(),
        [](auto&& character)
        {
            return static_cast<bool>(ispunct(character));
        });
    cout << "The number of punctuation characters: " << numberOfPunctuationCharacters << endl;

    auto numberOfWhiteSpaceCharacters = count_if(
        myString.begin(),
        myString.end(),
        [](auto&& character)
        {
            return static_cast<bool>(isspace(character));
        });
    cout << "The number of white space characters: " << numberOfWhiteSpaceCharacters << endl;
    return 0;
}
```
**清单 8-12 在 `count` 中使用字符谓词**

在清单 8-12 中，可以看到这些谓词通过 lambda 表达式传递给 `count_if` 函数。lambda 表达式是必要的，以便 `count_if` 模板能够正确满足所提供函数是一个返回 `bool` 类型的谓词这一要求。`count_if` 函数将返回所提供函数返回 `true` 的次数。你可以在图 8-6 中看到对 `count_if` 的不同调用结果。

![../images/326982_2_En_8_Chapter/326982_2_En_8_Fig6_HTML.jpg](img/326982_2_En_8_Fig6_HTML.jpg)
**图 8-6 调用清单 8-12 中代码的结果**

清单 8-12 中提供的字符串相当简单，因此很容易确认字符谓词是否按预期工作。你可以交叉核对图 8-6 的结果来确认这一点。

## 方案 8-5. 在序列中查找值

### 问题

你可能希望找到一个指向序列中第一个匹配特定值的元素的迭代器。

### 解决方案

STL 提供了 `find` 函数来获取指向序列中第一个匹配所提供值的元素的迭代器。

### 工作原理

`find` 函数可用于获取指向第一个匹配你提供的值的元素的迭代器。你可以使用它从头到尾遍历一个序列。清单 8-13 展示了如何将其与 `while` 循环结合使用，以遍历整个序列。

```cpp
#include <string>
#include <algorithm>
#include <iostream>
using namespace std;

int main(int argc, char* argv[])
{
    string myString{ "Bruce Sutherland" };
    auto found = find(myString.begin(), myString.end(), 'e');
    while (found != myString.end())
    {
        cout << "Found: " << *found << endl;
        found = find(found+1, myString.end(), 'e');
    }
    return 0;
}
```
**清单 8-13 使用 `find`**

清单 8-13 中的代码将打印出字母 e 两次，因为变量 `myString` 存储的 `string` 中有两个 e。第一次调用 `find` 返回一个指向字符串中第一个字符 *e* 实例的迭代器。然后，`while` 循环内部的调用从该迭代器之后的位置开始。这导致 `find` 函数逐步搜索所提供的数据集，并最终到达末尾。一旦发生这种情况，`while` 循环将终止。清单 8-13 中的代码生成的输出如图 8-7 所示。

![../images/326982_2_En_8_Chapter/326982_2_En_8_Fig7_HTML.jpg](img/326982_2_En_8_Fig7_HTML.jpg)
**图 8-7 执行清单 8-13 所示代码生成的输出**

## 方案 8-6. 对序列中的元素进行排序

### 问题

有时，容器中的数据会变得无序，而你希望重新排列这些数据。

### 解决方案

STL 提供了 `sort` 算法来对序列中的数据进行重新排序。

### 工作原理

`sort` 函数接收一个指向序列起始位置的迭代器和一个指向序列结束位置的迭代器。它会自动将迭代器之间的值按数值升序排序。你可以在代码清单 8-14 中看到演示此功能的代码。

```cpp
#include <vector>
#include <algorithm>
#include <iostream>
using namespace std;

int main(int argc, char* argv[])
{
    vector<int> myVector{ 10, 6, 4, 7, 8, 3, 9 };
    sort(myVector.begin(), myVector.end());
    for (auto&& element : myVector)
    {
        cout << element << ", ";
    }
    cout << endl;
    return 0;
}
```
**代码清单 8-14 使用 `sort` 算法**

代码清单 8-14 中的代码会将 `myVector` 中的值重新排列为升序。图 8-8 展示了这段代码生成的输出结果。

![../images/326982_2_En_8_Chapter/326982_2_En_8_Fig8_HTML.jpg](img/326982_2_En_8_Fig8_HTML.jpg)
**图 8-8 `myVector` 元素按升序排序**

如果你希望按自定义顺序（例如降序）对数据进行排序，则必须向 `sort` 算法提供一个谓词函数。代码清单 8-15 展示了如何使用谓词将数值型 `vector` 按降序排序。

```cpp
#include <vector>
#include <algorithm>
#include <iostream>
using namespace std;

bool IsGreater(int left, int right)
{
    return left > right;
}

int main(int argc, char* argv[])
{
    vector<int> myVector{ 10, 6, 4, 7, 8, 3, 9 };
    sort(myVector.begin(), myVector.end(), IsGreater);
    for (auto&& element : myVector)
    {
        cout << element << ", ";
    }
    return 0;
}
```
**代码清单 8-15 将谓词与 `sort` 一起使用**

代码清单 8-15 中 `myVector` 的数据与代码清单 8-14 中存储的数据相同。两个代码清单之间的区别在于代码清单 8-15 中使用了 `IsGreater` 函数。该函数被传递给 `sort` 函数，用于比较 `myVector` 中的值。标准的 `sort` 函数会像你在图 8-8 中看到的那样，将值从低到高排序。图 8-9 显示，代码清单 8-15 中的代码会将数字从高到低排序。

![../images/326982_2_En_8_Chapter/326982_2_En_8_Fig9_HTML.jpg](img/326982_2_En_8_Fig9_HTML.jpg)
**图 8-9 代码清单 8-15 生成的输出，数字按从高到低排序**

## 方法 8-7：在 `Set` 中查找值

### 问题

你想在一个有序的 `set` 数据中查找值。

### 解决方案

`set` 容器存储键值，是一个方便使用的工具。

### 工作原理

`find` 函数会在 set 中搜索你要查找的键。如果找到，它会返回一个“真”值，从而执行 `if` 语句；否则，返回 `else`，表示未找到任何部件。此示例还在初始创建后向有序 set 中插入了一条新记录。尝试代码清单 8-16 中演示此功能的代码。

```
//有序 set 的简单查找示例
#include 
#include 
#include 
using namespace std;
struct Inventory
{
string Name;
int SKU;
string Description;
float Price;
};
bool operator items
{
{ "hammer", 100, "standard regular hammer", 10.00 },
{ "saw", 200,  "wood saw with plastic handle", 5.99 },
{ "nails", 300, "12 size nails, 10 ct.", 2.99 },
{ "saw", 400, "metal cutting saw", 13.99 }
};
int main()
{
items.insert({ "glue", 500, "sticky", 1.99 });
if (items.find({ "glue", 0, "", 0.0 }) != items.end())
cout << "We have your part in stock!\n";
else
cout << "We could not find that part.\n";
return 0;
}
```

代码清单 8-16
使用有序 set。XE “排序算法： : : : :”