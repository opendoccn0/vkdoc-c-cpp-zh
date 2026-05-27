# 26. 类型转换

摘要

将表达式从一种类型转换为另一种类型称为类型转换。这可以隐式或显式地完成。

将表达式从一种类型转换为另一种类型称为类型转换。这可以隐式或显式地完成。

## 隐式转换

当表达式需要转换为其兼容类型之一时，编译器会自动执行隐式转换。例如，基本数据类型之间的任何转换都可以隐式完成。

`long a = 5;   // int 隐式转换为 long`

`double b = a; // long 隐式转换为 double`

这些隐式的基本类型转换可以进一步分为两种：提升和降级。当表达式被隐式转换为更大的类型时发生提升，而当表达式转换为更小的类型时发生降级。由于降级可能导致信息丢失，这些转换在大多数编译器上会产生警告。如果潜在的信息丢失是有意的，可以通过使用显式转换来抑制警告。

```cpp
// 提升
long   a = 5;  // int 提升为 long
double b = a;  // long 提升为 double

// 降级
int  c = 10.5; // 警告：可能丢失数据
bool d = c;    // 警告：可能丢失数据
```

## 显式转换

第一种显式转换继承自 C 语言，通常称为 C 风格转换。只需将所需的数据类型放在需要转换的表达式左侧的括号中即可。

```cpp
int  c = (int)10.5; // double 降级为 int
char d = (char)c;   // int 降级为 char
```

### C++ 转换

C 风格转换适用于基本数据类型之间的大多数转换。然而，当涉及到类和指针之间的转换时，它可能过于强大。为了对不同类型的转换进行更精细的控制，C++ 引入了四种新的转换，称为命名转换或新式转换。这些转换是：`static`、`reinterpret`、`const` 和 `dynamic` 转换。

```cpp
static_cast<new_type> (expression)
reinterpret_cast<new_type> (expression)
const_cast<new_type> (expression)
dynamic_cast<new_type> (expression)
```

如上所示，它们的格式是在转换名称后面跟上尖括号括起来的新类型，然后是括号内要转换的表达式。这些转换允许更精确地控制转换的执行方式，这反过来使编译器更容易捕获转换错误。相比之下，C 风格转换将 `static`、`reinterpret` 和 `const` 转换合并为一个操作。因此，如果使用不当，该转换更有可能导致细微的转换错误。

## Static 转换

`static` 转换在兼容类型之间执行转换。它类似于 C 风格转换，但限制更多。例如，C 风格转换允许一个整型指针指向一个字符。

```cpp
char c = 10;       // 1 字节
int *p = (int*)&c; // 4 字节
```

由于这导致一个 4 字节的指针指向 1 字节的已分配内存，写入此指针将导致运行时错误或覆盖某些相邻内存。

```cpp
*p = 5; // 运行时错误：栈损坏
```

与 C 风格转换相比，`static` 转换允许编译器检查指针和所指对象的数据类型是否兼容，这使得程序员能够在编译期间捕获这种不正确的指针赋值。

```cpp
int *q = static_cast<int*>(&c); // 编译时错误
```

## Reinterpret 转换

为了强制进行指针转换，就像 C 风格转换在后台所做的那样，可以使用 `reinterpret` 转换来代替。

```cpp
int *r = reinterpret_cast<int*>(&c); // 强制转换
```

此转换处理某些不相关类型之间的转换，例如从一种指针类型到另一种不兼容的指针类型。它将简单地执行数据的二进制复制，而不改变底层的位模式。请注意，这种底层操作的结果是系统相关的，因此不可移植。如果无法完全避免，则应谨慎使用。

## Const 转换

第三个 C++ 转换是 `const` 转换。它主要用于添加或移除变量的 `const` 修饰符。

```cpp
const int myConst = 5;
int *nonConst = const_cast<int*>(&myConst); // 移除 const
```

尽管 `const` 转换允许更改常量的值，但这样做仍然是无效代码，可能导致运行时错误。例如，如果常量位于只读内存区域，就可能发生这种情况。

```cpp
*nonConst = 10; // 潜在的运行时错误
```

`const` 转换主要用于当有一个函数接受非常量指针参数，但实际上并不修改所指对象的情况。

```cpp
void print(int *p) { std::cout << *p; }
```

然后可以通过使用 `const` 转换将常量变量传递给该函数。

```cpp
print(&myConst); // 错误：无法转换
                  // const int* 到 int*
print(nonConst); // 允许
```

## C 风格转换与新式转换

请记住，C 风格转换也可以移除 `const` 修饰符，但同样，由于它在后台执行此转换，因此 C++ 转换更可取。使用 C++ 转换的另一个原因是，它们比 C 风格转换更容易在源代码中找到。这一点很重要，因为转换错误可能难以发现。使用 C++ 转换的第三个原因是它们写起来很繁琐。由于在许多情况下可以避免显式转换，这是有意为之，以便程序员寻找不同的解决方案。

## Dynamic 转换

第四个也是最后一个 C++ 转换是 `dynamic` 转换。它仅用于将对象指针和对象引用转换为继承层次结构中的其他指针或引用类型。它是唯一通过执行运行时检查来确保被指向的对象可以转换的转换，该检查确认指针指向目标类型的完整对象。为了使此运行时检查成为可能，对象必须是多态的。也就是说，该类必须定义或继承至少一个虚函数。这是因为编译器只会为这类对象生成所需的运行时类型信息。

## Dynamic 转换示例

在下面的示例中，使用 `dynamic` 转换将 `MyChild` 指针转换为 `MyBase` 指针。这种派生类到基类的转换成功，因为 `Child` 对象包含一个完整的 `Base` 对象。

```cpp
class MyBase { public: virtual void test() {} };
class MyChild : public MyBase {};

int main()
{
  MyChild *child = new MyChild();
  MyBase  *base = dynamic_cast<MyBase*>(child); // ok
}
```

下一个示例尝试将 `MyBase` 指针转换为 `MyChild` 指针。由于 `Base` 对象不包含完整的 `Child` 对象，此指针转换将失败。为了指示这一点，`dynamic` 转换返回一个空指针。这提供了一种方便的方法来检查转换在运行时是否成功。

```cpp
MyBase  *base = new MyBase();
MyChild *child = dynamic_cast<MyChild*>(base);
if (child == 0) std::cout << "返回空指针";
```

如果转换的是引用而不是指针，那么 `dynamic` 转换将通过抛出 `bad_cast` 异常来失败。这需要使用 try-catch 语句来处理。

```cpp
#include <exception>
// ...
try { MyChild &child = dynamic_cast<MyChild&>(*base); }
catch(std::bad_cast &e)
{
  std::cout << e.what(); // bad dynamic_cast
}
```

## Dynamic 转换还是 Static 转换

使用 `dynamic` 转换的优点是它允许程序员在运行时检查转换是否成功。缺点是执行此检查会带来性能开销。因此，在第一个示例中，使用 `static` 转换更可取，因为派生类到基类的转换永远不会失败。

```cpp
MyBase *base = static_cast<MyBase*>(child); // ok
```

然而，在第二个示例中，转换可能成功也可能失败。如果 `MyBase` 对象包含一个 `MyBase` 实例，它将失败；如果包含一个 `MyChild` 实例，它将成功。在某些情况下，这可能直到运行时才能知道。在这种情况下，`dynamic` 转换是比 `static` 转换更好的选择。

```cpp
// 对于 MyChild 对象成功
MyChild *child = dynamic_cast<MyChild*>(base);
```

如果使用 `static` 转换而不是 `dynamic` 转换来执行基类到派生类的转换，转换不会失败。它将返回一个指向不完整对象的指针。解引用这样的指针可能导致运行时错误。

```cpp
// 允许，但无效
MyChild *child = static_cast<MyChild*>(base);
// 解引用不完整的 MyChild 对象
(*child);
```