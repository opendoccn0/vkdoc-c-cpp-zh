# 20. 模板

我会编写一个接受 `int` 的函数或类，然后再编写一个完全相同的但接受 `string` 的，然后再编写一个完全相同的但接受 `Ubergeek` 的吗？这听起来可不够懒！本章使我们能够*一次*编写，使用模板。

## 函数模板

回顾第 8 章中用于交换 `int` 的这个函数：

```cpp
void swap (int& arg1, int& arg2)
{
int temp = arg2; arg2 = arg1; arg1 = temp;
}
```

这对于 `int` 来说没问题，但如果我想要 `double` 呢？`string` 呢？`Heffalump` 呢？我可不想为我遇到的每种类型都编写新版本！以下是解决方案。

```cpp
template <typename T>
void swap (T& arg1, T& arg2)
{
T temp = arg2; arg2 = arg1; arg1 = temp;
}
```

这是一个 `函数模板`：它本身不是一个函数，而是关于一旦知道我们想要的类型后如何*制造*一个函数的指令。

`template <typename T>` 告诉编译器这将是一个模板，并且我们期望改变的东西是我们称之为 `T` 的类型。`T` 是一种空白，当我们决定想要什么时，它将被一种类型填充。

示例 20-1 展示了如何使用它。

```cpp
//一个使用函数模板的完全无用的程序
//      -- 摘自《C++ for Lazy Programmers》
template <typename T>
void swap(T& arg1, T& arg2)
{
T temp = arg2; arg2 = arg1; arg1 = temp;
}
int main ()
{
int    I = 10  , J = 20  ;
double M =  0.5, N =  1.5;
swap (I, J);
swap (M, N);
//swap (I, N); //不行：无法确定 T 应该是什么
return 0;
}
```
示例 20-1 使用 `swap` 函数模板

编译器在遇到 `swap (I, J);` 这一行之前不会创建*任何* `swap` 函数。然后它注意到 `I` 和 `J` 都是 `int`，因此它将模板中的 `T` 替换为 `int`，并创建一个接受两个 `int` 的 `swap` 函数。

在下一行，它为 `double` 生成了一个 `swap`。

我将函数模板放在 `main` 函数*之上*。如果编译器在使用它之前看不到它，它将不知道*如何*创建该函数——它还没有读取指令。因此，函数模板放在程序的开头或放在 `.h` 文件中以代替原型。

总而言之，要将函数转换为函数模板：

1. 在前面加上 `template <typename T>` 或类似内容。
2. 将你正在使用的类型改为 `T` 或 `const T&`。如果是在类类型会使用拷贝构造函数的地方——返回类型或不带 `&` 的参数——`const T&` 将防止不必要的复制。
3. 将新的函数模板放在你原来放原型的地方。

### 防错指南

* 链接时，编译器说找不到该函数，但你可以在程序后面或另一个 `.cpp` 文件中看到它。 参见步骤 3。

其他可能的错误：

* 在不应该的时候将 `int` 转换为 `T`/`const T&`。 我有这段用于搜索 `int` 数组的代码：

    ```cpp
    bool contains (int array[], int howMany, int item)
    {
    for (int i = 0; i < howMany; ++i)
    if (array[i] == item)
    return true;
    return false;
    }
    ```

    并将其转换为：

    ```cpp
    template <typename T>
    bool contains (T array[], const T& howMany, const T& item)
    {
    for (int i = 0; i < howMany; ++i)
    if (array[i] == item)
    return true;
    return false;
    }
    ```

    如果它是一个字符串数组，那么 `howMany` 是 `const string&` 就没有意义了！它应该保持为 `int`。

* 使用了对于类型 `T` 不能正确工作的运算符。 假设我尝试用 `!=` 比较两个 `T` 或使用 `=`——但 `T` 是一个数组。`!=` 和 `=` 不能与数组一起正常工作。

    ```cpp
    template <typename T>
    void copy (T& thing1, const T& thing2)
    {
    if (thing1 != thing2) thing1 = thing2;
    ...
    }
    ```

    或者，我可能将函数模板用于一个甚至没有 `!=` 或 `=` 的类型。该模板将无法编译。

    通常的解决方法是只对有意义的东西使用模板。你（正确）编写的类应该没问题，因为你编写了 `=` 和其他相关的操作符。

### 练习

1. 编写并使用一个函数模板，该模板将打印你提供的任何类型的项，并用 `*` 括起来。
2. 编写并使用一个函数模板 `prompt`，它在使用 `cin` 获取输入之前打印“?”，然后将读取的内容作为 `&` 参数返回。它应该能够读取 `cin` 可以处理的任何类型。
3. 编写函数模板 `sqr` 来计算任何数值类型的值的平方。

## `Vector` 类

数组是个麻烦事。你可以给数组一个索引 -2000，它也会愉快地返回一些无意义的内容。如果你声明了一个能容纳 50 个元素的数组，但后来决定需要 51 个，那可就糟糕了。

我们可以通过创建一个行为更规范的、类似数组的类来解决这个问题，这个类叫做 `Vector`（参见示例 20-2 和 20-3）。

```cpp
//Vector 类：一个可变长度的 int 数组
//  -- 摘自《C++ for Lazy Programmers》
#ifndef VECTOR_H
#define VECTOR_H
class Vector
{
public:
class OutOfRange {};    //异常，用于 [] 运算符
Vector ()   { contents_ = new int[0]; howMany_ = 0; }
Vector (const Vector& other) { copy (other);        }
~Vector ()  { delete [] contents_;                  }
const Vector& operator= (const Vector& other)
{
if (contents_) delete [] contents_; copy (other);
return *this;
}
bool operator== (const Vector& other) const;
bool operator!= (const Vector& other) const
{
return !((*this) == other);
}
unsigned int size () const { return howMany_;      }
int  operator[] (unsigned int index) const;
int& operator[] (unsigned int index);
void push_back  (int newElement); //在末尾添加 newElement
void print (std::ostream&) const;
private:
int* contents_;
unsigned int howMany_;
void copy (const Vector& other);
};
inline
std::ostream& operator<< (std::ostream& out, const Vector& foo)
{
foo.print(out); return out;
}
#endif //VECTOR_H
```
示例 20-2 `vector.h`，用于 `int` 类型的 `vector`

它和 `String` 很像，只不过我不能使用 `strcpy` 之类的函数。

```cpp
//Vector 类：一个可变长度的 int 数组
//      -- 摘自《C++ for Lazy Programmers》
#include <iostream>
#include "vector.h"
bool Vector::operator==(const Vector& other) const
{
bool noDifferences = true;
//如果发现差异或元素耗尽则退出
for (unsigned int i = 0; i < size() && noDifferences; ++i)
if ((*this)[i] != other[i]) noDifferences = false;
return noDifferences;
}
int Vector::operator[] (unsigned int index) const
{
if (index >= size ()) throw OutOfRange ();
else return contents_[index];
}
int& Vector::operator[] (unsigned int index)
{
if (index >= size()) throw OutOfRange();
else return contents_[index];
}
//在末尾添加 newElement
void Vector::push_back  (int newElement)
{
int* newContents = new int [howMany_+1];
//为多出的 1 个元素腾出空间...
for (unsigned int i = 0; i < size(); ++i)
//将旧元素复制到新数组中...
newContents[i] = contents_[i];
newContents[howMany_] = newElement;  //添加新元素...
++howMany_;                          //记住我们多了一个元素...
delete [] contents_;                //丢弃旧的内容
contents_ = newContents;            //并保留新版本
}
//打印 Vector，用 [] 括起来，元素之间用空格分隔
void Vector::print (std::ostream& out) const
{
out << "[  ";
for (unsigned int i = 0; i < size(); ++i)
out << (*this)[i] << "  ";
out << ']';
}
//类似于第 17 章的 String::copy，但没有使用 strcpy
void Vector::copy(const Vector& other)
{
//将 howMany 设置为 other 的大小；分配那么多内存
contents_ = new int[howMany_ = other.size()];
//然后复制元素
for (unsigned int i = 0; i < size(); ++i)
contents_[i] = other[i];
}
```
示例 20-3 `vector.cpp`

示例 20-4 展示了如何使用它。

```cpp
//使用 int 类型 Vector 的示例
//      -- 摘自《C++ for Lazy Programmers》
#include <iostream>
#include <vector>
#include "vector.h"
using namespace std;
int main ()
{
Vector V;
for (int i = 1; i < 11; ++i) V.push_back (i);
cout << "你能数到 10 吗？伯爵会非常自豪的！\n";
cout << V << endl;
return 0;
}
```
示例 20-4 使用 `Vector`

所以，它是安全的（如果我们提供了错误的索引，它会抛出异常），并且我们可以根据需要添加任意多的元素。

## 效率（可选）

在第 22 章中，我们将介绍另一种用于存储元素的容器——“链表”。为了能够决定在某个任务中使用哪种容器——同时也是为了练习 O 表示法——让我们来考虑一下 `Vector` 成员函数的效率（时间需求）。（如果你跳过了 O 表示法，请跳过本节剩余部分。）

你可以花点时间自己判断这些函数在 O 表示法中属于哪一类。

好了，你回来了。`Vector::copy`（被 `operator=` 和拷贝构造函数使用）中有一个循环，它迭代了 `size ()` 次。`push_back` 也有这样一个循环。其他函数只有一些 `if` 语句。表 20-1 展示了一些函数的效率，其中 N 是当前数组的大小。

表 20-1 某些 `Vector` 函数所需的时间

| 函数 | 效率（时间需求） |
| --- | --- |
| `size` | O(1) |
| `operator[]` | O(1) |
| `operator=` | O(N) |
| `拷贝构造函数` | O(N) |
| `push_back` | O(N) |

要点：如果你想对整个 `vector` 进行操作，所需时间为 O(N)——这并不奇怪。如果你只对单个元素进行操作，所需时间为 O(1)——*除了* `push_back`。它需要 O(N) 时间，因为你必须将旧的 `contents_` 复制到一块新的内存中。

唉，不过总比没有灵活性要好。而且可能有一些方法可以使其更快（参见练习 3）。

### 练习

1. 用 O 表示法表示，`print` 所需的时间是多少？
2. 编写 `pop_back`。它的时间需求是多少？如果不是 O(1)，那你做的工作太多了！
3. （较难）重写 `push_back`，使其不是每次添加新元素时都重新分配内存，而是每次分配足够容纳*十个*新元素的空间——并且每第十次才需要执行此操作。用 O 表示法表示，这会改变时间成本吗？你认为这样做值得吗？
4. 编写一个 `Queue` 类。它类似于 `Stack`，不同之处在于你从*相反*的一端取出元素。因此，你取出元素的顺序与放入时的顺序相同。按照惯例，你在某一端“入队”（enqueue），从另一端“出队”（dequeue）。用 O 表示法表示，入队和出队的时间分别是多少？

## 将 `Vector` 变为模板

难道我要根据想要存储整数、字符串还是 20 世纪 60 年代的摇滚音乐家，来编写一个全新的类吗？我可是个懒程序员。我*绝不*会那么做。

这就引出了**类模板**。类模板本质上是一组用于创建类的指令，就像函数模板是用于创建函数的指令一样。

我们可以通过一系列简单的修改，将 `Vector` 转换为类模板，从而存储不同类型的数据：

1.  **修改所有** `Vector` **声明，指明它是哪种类型的** `Vector`。在示例 20-5 中，`Vector` 变成了 `Vector<int>`。这是我们在那个文件中*唯一*的修改。

2.  **将** `vector.cpp` **的内容放入** `vector.h` **；然后删除** `vector.cpp`。

这与函数模板部分的情况相同：在你*调用* `push_back` 之前，适用于 `int` 类型的 `push_back` 版本并不存在。在那行代码上，编译器需要知道如何创建该函数，这意味着它需要函数模板的函数体。因此，函数体必须放在 `.h` 文件中。

3.  **在以下内容前加上** `template <typename T>`：
    1.  **类定义**
    2.  **类定义之外的每个函数体**

4.  **在适当的地方，将** `int` **替换为** `T` **或** `const T&`，就像函数模板那样。

5.  **将** `Vector` **替换为** `Vector<T>`
    1.  **当它作为** `Vector::` **的一部分时**
    2.  **任何不在类内部的地方**，例如

```cpp
std::ostream& operator& foo);
或
Vector somethingThatReturnsVector();
```

```cpp
// 使用整数 Vector 的示例
//      -- 摘自《C++ for Lazy Programmers》
#include 
#include 
#include "vector.h"
using namespace std;
int main ()
{
Vector V; // 步骤 #1：Vector 变为 Vector
for (int i = 1; i < 11; ++i) V.push_back (i);
cout << "你能数到 10 吗？伯爵会非常自豪的！\n";
cout << V << endl;
return 0;
}
示例 20-5
示例 20-4，更新为使用 Vector 的类模板
```

如果你在太多地方写了 `Vector<T>`，也没人会责怪你。但这对构造函数名称无效。

让我们看看这会得到什么结果（示例 20-6）。

```cpp
//Vector 类：一个可变长数组
//      -- 摘自《C++ for Lazy Programmers》
#ifndef VECTOR_H
#define VECTOR_H
template            // 步骤 #3 (a)：添加 template 
class Vector
{
public:
class OutOfRange {};    // 异常，用于 [] 运算符
Vector ()   { contents_ = new T[0]; howMany_ = 0; }// #4：int -> T
Vector (const Vector& other) { copy (other);      }
~Vector ()  { delete [] contents_;                }
const Vector& operator= (const Vector& other)
{
if (contents_) delete [] contents_; copy (other);
return *this;
}
bool operator== (const Vector& other) const;
bool operator!= (const Vector& other) const
{
return !((*this) == other);
}
unsigned int size () const { return howMany_;     }
const T& operator[] (unsigned int index) const;
// #4：int -> const T&
T& operator[] (unsigned int index);
void push_back  (const T& newElement);   // #4：int -> const T&
void print (std::ostream&) const;
private:
T* contents_;                      // #4：int -> T
unsigned int howMany_;
void copy (const Vector& other);
};
template                   // #3b：添加 template 
inline                                 // #5b：Vector->Vector
std::ostream& operator& foo)
{
foo.print(out); return out;
}
// #2：将 vector.cpp 的内容移到 vector.h 中
//   （仍然包含在 #ifndef 中）
template                   // #3b：添加 template 
bool Vector::operator==(const Vector& other) const
// #5a：Vector::->Vector::
{
bool noDifferences = true;
// 如果发现差异或元素耗尽则退出
for (unsigned int i = 0; i < size() && noDifferences; ++i)
if ((*this)[i] != other[i]) noDifferences = false;
return noDifferences;
}
...
#endif //VECTOR_H
示例 20-6
将 Vector 改为类模板
```

就是这么简单！

现在你可以将那个 `Vector` 与你选择的基类型一起使用。在示例 20-7 中，我们将其与 `string` 等类型一起使用。

```cpp
// 使用字符串 Vector 的示例
//      -- 摘自《C++ for Lazy Programmers》
#include 
#include 
#include 
#include "vector.h"
using namespace std;
int main ()
{
// 组建乐队...
Vector FabFour;
string names[] = { "John","Paul","George","Ringo" };
enum { NUM_BEATLES = 4 };
for (int i = 0; i < NUM_BEATLES; ++i)
FabFour.push_back (names[i]);
cout << FabFour << endl;
// 双关语：... 并制作一张网格
Vector<Vector<int>> Grid;
return 0;
}
示例 20-7
将新的 Vector 模板与字符串一起使用
```

### 防错指南

*   **编译器说你没有编写类模板的某个成员函数，但你确定你写了。** 是否所有内容都已移入 `.h` 文件？

*   **编译器说你的类模板不是一个类型。** 你可能在变量声明中漏掉了 `<myBaseType>`。

*   **当你声明了一个 `Vector` 的 `Vector` 时，编译器抱怨你使用了运算符** `>>`：`Vector<Vector<int>> Grid;`。

    旧编译器存在此问题。在两个闭合的 `>` 之间加一个空格：`Vector<Vector<int> > Grid;`

### 练习题

1.  将 `Vector` 的 `push_back` 和 `copy` 转换为与作为模板的 `Vector` 一起工作。我的解决方案在本书的源代码中。

2.  将第 17 章练习中的 `Point2D` 类改编为类模板。现在你可以拥有由 `double`、`int`、`float` 或任何其他合理类型构成的 `Point2D`。

3.  将之前练习中的 `Queue` 类转换为模板。

4.  将上一章的 `CardGroup` 重写为 `Vector<Card>` 的子类。

5.  （使用移动构造函数等）为 `Vector` 添加移动拷贝构造函数和移动 `=`。我的答案在本书的源代码中。

## 不寻常的类模板

你可以有多个 `typename`，如示例 20-8 所示。

```cpp
template <typename S, typename T>
struct pair
{
pair();
pair(const S& s, const T& t);
pair(const pair& other);
// 运算符 =, ==, != 等
S first;
T second;
};
int main ()
{
pair<int, const char*> P (1, "C++ for Lazy Programmers");
cout << P.first << ' ' << P.second << endl;
}
```

你可以让模板参数成为一个值，如示例 20-9 所示。

```cpp
template <int SIZE>
class Stack        // 最多包含 SIZE 个元素的字符栈
{
public:
...
bool full  () const { return howMany_ >= SIZE; }
private:
char contents_[SIZE];
int  howMany_;
};
int main (int argc, char** argv)
{
Stack<8> S;
...
}
示例 20-9
允许你指定一个整数的类模板
```

### 练习题

1.  使用上一节的 `Queue` 类模板，创建一个子类 `PriorityQueue`，其中每个项目都附带一个优先级。当你将一个新项目入队时，它会排在 `Queue` 中所有优先级较低的项目之前。你会需要 `pair`。

2.  （困难）创建一个类模板 `BigInteger`，它充当任意大小的整数。让模板参数为你希望 `BigInteger` 中包含的字节数（`unsigned char`）。支持所有合理的算术运算符和流 I/O。

3.  重写 Montana 以添加一个新选项：撤销。为了支持它，你需要保留一个 `Vector` 来存储移动记录，这样你就可以撤销你的最后一步、上一步，依此类推，直到没有更多移动可以撤销。一次移动包含什么信息？当新回合开始时，可以清空这个 `Vector`。

## `#include <vector>`

我又对你有所保留了；我不能再这样了。C++ 在 `#include <vector>` 中已经有一个 `std::vector` 类模板。它没有我们的那么酷，因为它缺少内置的 `print` 函数，但你不能要求一切完美。^(⁶⁰)

`std::swap` 和 `std::pair` 也是内置的，位于 `#include <utility>` 中。

脚注 1