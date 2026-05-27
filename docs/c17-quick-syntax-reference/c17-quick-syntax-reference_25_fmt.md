# 26. 类型转换

将表达式从一种类型转换为另一种类型称为类型转换。这可以隐式或显式地完成。

## 隐式转换

当表达式需要转换为其兼容类型之一时，编译器会自动执行隐式转换。例如，基本数据类型之间的任何转换都可以隐式完成。

```cpp
long a = 5; // int 隐式转换为 long
double b = a; // long 隐式转换为 double
```

这些隐式基本类型转换可以进一步分为两种：提升和降级。当表达式被隐式转换为更大的类型时发生提升，而当将表达式转换为更小的类型时发生降级。由于降级可能导致信息丢失，这些转换会在大多数编译器上生成警告。如果潜在的信息丢失是有意的，可以通过使用显式转换来抑制警告。

```cpp
// 提升
long a = 5; // int 提升为 long
double b = a; // long 提升为 double
// 降级
int  c = 10.5; // 警告：可能丢失数据
bool d = c; // 警告：可能丢失数据
```

## 显式转换

第一种显式转换是从 C 语言继承而来的，通常称为 C 风格转换。只需将所需的数据类型放在需要转换的表达式左侧的括号中即可。

```cpp
int c = (int)10.5; // double 降级为 int
char d = (char)c; // int 降级为 char
```

### C++ 转换

C 风格转换适用于基本数据类型之间的大多数转换。然而，当涉及到对象和指针之间的转换时，它可能过于强大。为了对可能的不同类型转换获得更大的控制权，C++ 引入了四种新的转换，称为命名转换或新式转换。这些转换是 `static_cast`、`reinterpret_cast`、`const_cast` 和 `dynamic_cast`。

```cpp
static_cast (expression) reinterpret_cast (expression) const_cast (expression) dynamic_cast (expression)
```

如下所示，它们的格式是包含转换的名称，将新类型放在尖括号中，后跟要转换的表达式（放在括号中）。这些转换允许更精确地控制应如何执行转换，这反过来使编译器更容易捕获转换错误。相比之下，C 风格转换将 `static_cast`、`reinterpret_cast` 和 `const_cast` 合并为一个操作。因此，如果使用不当，该转换更有可能导致细微的转换错误。

## 静态转换

`static_cast` 在兼容类型之间执行转换。它类似于 C 风格转换，但限制更多。例如，C 风格转换允许整型指针指向一个字符。

```cpp
char c = 10; // 1 字节
int *p = (int*)&c; // 4 字节
```

由于这导致一个四字节指针指向一字节的已分配内存，写入此指针将导致运行时错误或覆盖某些相邻内存。

```cpp
*p = 5; // 运行时错误：栈损坏
```

与 C 风格转换相比，`static_cast` 允许编译器检查指针和所指对象的数据类型是否兼容，这使程序员能够在编译期间捕获这种不正确的指针赋值。

```cpp
int *q = static_cast(&c); // 编译时错误
```

## 重解释转换

为了像 C 风格转换在后台所做的那样强制进行指针转换，应改用 `reinterpret_cast`。

```cpp
int *r = reinterpret_cast(&c); // 强制转换
```

此转换处理某些不相关类型之间的转换，例如从一种指针类型到另一种不兼容的指针类型。它将简单地执行数据的二进制复制，而不改变底层位模式。请注意，这种底层操作的结果是系统相关的，因此不可移植。如果无法完全避免，则应谨慎使用。

## 常量转换

第三种 C++ 转换是 `const_cast`。它主要用于添加或移除变量的 `const` 修饰符。

```cpp
const int myConst = 5;
int *nonConst = const_cast(&a); // 移除 const
```

尽管 `const_cast` 允许更改常量的值，但这样做仍然是无效代码，可能导致运行时错误。例如，如果常量位于只读内存区域，就可能发生这种情况。

```cpp
*nonConst = 10; // 潜在的运行时错误
```

`const_cast` 主要用于存在一个接受非常量指针参数（即使它不修改所指对象）的函数的情况。

```cpp
void print(int *p) { std::cout << *p; }
```

然后可以通过使用 `const_cast` 将常量变量传递给该函数。

```cpp
print(&myConst); // 错误：无法将 const int* 转换为 int*
print(nonConst); // 允许
```

## C 风格转型与新式转型

请记住，C 风格转型也可以移除 `const` 修饰符，但由于它是在幕后完成此转换，因此 C++ 转型更可取。使用 C++ 转型的另一个原因是，它们在源代码中比 C 风格转型更容易被找到。这一点很重要，因为转型错误可能难以发现。使用 C++ 转型的第三个原因是它们写起来令人不快。由于在许多情况下可以避免显式转换，这是有意为之，以便程序员能够寻找不同的解决方案。

## 动态转型

第四种也是最后一种 C++ 转型是 `dynamic_cast`。这种转型仅用于将对象指针和对象引用转换为继承层次结构中的其他指针或引用类型。它是唯一一种通过执行运行时检查来确保被指向的对象可以被转换的转型，该检查会验证指针是否指向目标类型的完整对象。要使此运行时检查成为可能，对象必须是多态的。也就是说，该类必须定义或继承至少一个虚函数。这是因为编译器只会为这类对象生成所需的运行时类型信息。

在以下代码段中，使用 `dynamic_cast` 将一个 `MyChild` 指针转换为 `MyBase` 指针。这种派生类到基类的转换会成功，因为 `MyChild` 对象包含一个完整的 `Base` 对象。

```cpp
class MyBase { public: virtual void test() {} };
class MyChild : public MyBase {};
int main()
{
    MyChild *child = new MyChild();
    MyBase  *base = dynamic_cast<MyBase*>(child); // 正确
}
```

下一个示例尝试将 `MyBase` 指针转换为 `MyChild` 指针。由于 `MyBase` 对象不包含完整的 `MyChild` 对象，此指针转换将失败。为了指示这一点，`dynamic_cast` 返回一个空指针。这为程序员提供了一种便捷的方式，可以在运行时检查转换是否成功。

```cpp
MyBase *base = new MyBase();
MyChild *child = dynamic_cast<MyChild*>(base);
if (child == nullptr) cout << "返回了空指针";
```

如果转换的是引用而不是指针，那么 `dynamic_cast` 将通过抛出 `bad_cast` 异常来失败。这需要使用 `try-catch` 语句来处理。

```cpp
#include <typeinfo>
#include <iostream>
using namespace std;
int main()
{
    try {
        MyChild &child = dynamic_cast<MyChild&>(*base);
    }
    catch(bad_cast &e) {
        cout << e.what(); // "bad dynamic_cast"
    }
}
```

## 动态转型还是静态转型

使用 `dynamic_cast` 的优点在于它允许程序员在运行时检查转换是否成功。缺点在于进行此检查会带来性能开销。因此，在第一个示例中，使用 `static_cast` 会更可取，因为派生类到基类的转换永远不会失败。

```cpp
MyBase *base = static_cast<MyBase*>(child); // 正确
```

然而，在第二个示例中，转换可能成功也可能失败。如果 `MyBase` 对象包含一个 `MyBase` 实例，则会失败；如果包含一个 `MyChild` 实例，则会成功。在某些情况下，这可能直到运行时才能知晓。在这种情况下，`dynamic_cast` 比 `static_cast` 是更好的选择。

```cpp
// 对于 MyChild 对象成功
MyChild *child = dynamic_cast<MyChild*>(base);
```

如果使用 `static_cast` 而不是 `dynamic_cast` 来执行基类到派生类的转换，该转换不会失败。它会返回一个指向不完整对象的指针。解引用这样的指针可能导致运行时错误。

```cpp
// 允许，但无效
MyChild *child = static_cast<MyChild*>(base);
// 解引用不完整的 MyChild 对象
(*child);
```