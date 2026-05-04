# 29. 头文件

当项目规模增长时，通常会将代码拆分到不同的源文件中。此时，接口和实现通常会分离。接口被放置在头文件中，头文件通常与源文件同名，并具有 `.h` 文件扩展名。此头文件包含源文件中需要被项目中其他编译单元访问的实体的前向声明。一个编译单元由一个源文件（`.cpp`）和任何包含的头文件（`.h` 或 `.hpp`）组成。

## 为何使用头文件

C++ 要求所有内容在使用前必须先声明。仅仅编译同一项目中的源文件是不够的。例如，如果一个函数放在 `MyFunc.cpp` 中，而同一项目中另一个名为 `MyApp.cpp` 的文件尝试调用它，编译器将报告找不到该函数。

```
// MyFunc.cpp
void myFunc() {}
// MyApp.cpp
int main()
{
myFunc(); // 错误：找不到 myFunc 标识符
}
```

要使其正常工作，该函数的原型必须包含在 `MyApp.cpp` 中。

```
// MyApp.cpp
void myFunc(); // 原型
int main()
{
myFunc(); // 正确
}
```

## 使用头文件

如果将原型放在名为 `MyFunc.h` 的头文件中，并通过 `#include` 指令将该头文件包含到 `MyApp.cpp` 中，则会更加方便。这样，如果对 `MyFunc` 进行了任何更改，则无需更新 `MyApp.cpp` 中的原型。此外，任何想要使用 `MyFunc` 中共享代码的源文件只需包含这一个头文件即可。

```
// MyFunc.h
void myFunc(); // 原型
// MyApp.cpp
#include "MyFunc.h"
```



## 头文件中应包含的内容

就编译器而言，头文件和源文件之间没有区别。这种区分只是概念上的。关键思想在于，头文件应包含实现文件的接口——即其他源文件需要使用的代码。这可能包括共享常量、宏和类型别名。

```
// MyApp.h - 接口
#define DEBUG 0
const double E = 2.72;
typedef unsigned long ulong;
```

如前所述，头文件可以包含源文件中定义的共享函数的原型。

```
void myFunc(); // 原型
```

此外，共享类通常在头文件中声明，而其方法则在源文件中实现。

```
// MyApp.h
class MyClass
{
public:
void myMethod();
};
// MyApp.cpp
void MyClass::myMethod() {}
```

与函数类似，全局变量在定义它们的编译单元之外被引用之前，需要先进行前向声明。这可以通过将共享变量放在头文件中，并用关键字 `extern` 标记来实现。该关键字表示该变量在另一个编译单元中初始化。函数默认是 extern 的，因此函数原型不需要包含此说明符。请记住，全局变量和函数可以在程序中多次外部声明，但只能定义一次。

```
// MyApp.h
extern int myGlobal;
// MyApp.cpp
int myGlobal = 0;
```

需要注意的是，不鼓励使用共享全局变量。这是因为程序越大，就越难追踪哪些函数访问和修改了这些变量。更推荐的做法是仅按需将变量传递给函数，以最小化这些变量的作用域。

头文件不应包含任何可执行语句，但有两个例外。首先，如果共享类方法或全局函数被声明为 `inline`，则该函数必须在头文件中定义。否则，从另一个源文件调用内联函数将导致“无法解析的外部符号”错误。请注意，`inline` 修饰符会覆盖通常适用于代码实体的单一定义规则。

```
// MyApp.h
inline void inlineFunc() {}
class MyClass
{
public:
void inlineMethod() {}
};
```

第二个例外是共享模板。当遇到模板实例化时，编译器需要访问该模板的实现，以便用填充好的类型参数创建其实例。因此，模板的声明和实现通常一起放在头文件中。

```
// MyApp.h
template
class MyTemp { /* ... */ };
// MyApp.cpp
MyTemp o;
```

在许多编译单元中使用相同类型实例化模板会导致编译器和链接器执行大量冗余工作。为了防止这种情况，C++11 引入了 extern 模板声明。标记为 `extern` 的模板实例化向编译器发出信号，表示不要在此编译单元中实例化该模板。

```
// MyApp.cpp
MyTemp b; // 在此处完成实例化
// MyFunc.cpp
extern MyTemp a; // 抑制冗余实例化
```

如果一个头文件需要其他头文件，通常也会包含这些文件，以使头文件独立。这确保了所有需要的内容都按正确顺序包含，从而为每个需要该头文件的源文件解决了潜在的依赖问题。

```
// MyApp.h
#include  // 包含 size_t
void mySize(std::size_t);
```

请注意，由于头文件主要包含声明，因此包含的任何额外头文件不应影响程序的大小，尽管它们可能会减慢编译速度。

## 内联变量

从 C++17 开始，除了函数和方法之外，变量也可以指定为内联。这允许在头文件中定义常量和静态变量，因为 `inline` 修饰符移除了通常禁止此操作的单一定义规则。一旦定义了内联变量，所有引用该头文件的编译单元都将使用相同的定义。

```
struct MyStruct
{
static const int a;
inline static const int b = 10; // 替代方案
};
inline int const MyStruct::a = 10;
```

`constexpr` 关键字隐含了内联，因此声明为 `constexpr` 的变量也可以在头文件中初始化。但是，此类变量必须初始化为编译时常量。

```
struct MyStruct {
static constexpr int a = 10;
};
```

内联变量并不局限于常量表达式，如下例所示，内联变量被初始化为 1-6 之间的随机值。该值保证对于使用此头文件的所有编译单元都是相同的，即使该值直到运行时才被设置。

```
#include  // rand, srand
#include  // time
struct MyStruct {
static const int die;
};
inline const int MyStruct::die =
(srand((unsigned)time(0)), rand()%6+1); // 1-6
```

注意这里使用了逗号运算符，它首先计算左表达式，然后计算并返回右表达式。左表达式使用当前时间通过 `srand` 函数为随机数生成器设置种子。右表达式使用 `rand` 函数获取一个随机整数，并将该整数格式化为 1-6 的范围。

## 包含守卫

使用头文件时需要牢记的一点是，共享代码实体只能定义一次。因此，多次包含同一个头文件很可能会导致编译错误。防止这种情况的标准方法是使用所谓的包含守卫。包含守卫是通过将头文件的开头包裹在一个 `#ifndef` 部分中来创建的，该部分检查特定于该头文件的宏。仅当该宏未定义时，文件才会被包含。然后定义该宏，从而有效地防止文件被再次包含。

```
// MyApp.h
#ifndef MYAPP_H
#define MYAPP_H
// ...
#endif // MYAPP_H
```

在包含头文件之前检查它是否存在也是一个好主意。为此，C++17 添加了 `__has_include` 预处理器表达式，如果找到头文件，则该表达式的计算结果为 true。

```
#if __has_include("myapp.h")
#include("myapp.h")
```



索引 A 访问级别 友元修饰符 全局函数 继承成员 私有访问 受保护访问 公有访问 匿名联合 算术运算符 数组 赋值 声明 分配与初始化 动态 多维 大小 赋值运算符 B 位运算符 布尔类型 中断与继续关键字 C 字符类型 类 前置声明 内联方法 方法 对象创建 对象成员 注释 比较运算符 条件语句 if 初始化器 switch 三元运算符 控制台 编译 常量 参数 const 关键字 constexpr 函数 表达式 指南 lambda 表达式 方法参数 非常量指针 对象指针 引用 返回类型 静态字段 常量转换 构造函数 初始化 聚合初始化 拷贝初始化 默认构造函数 析构函数 直接初始化 字段初始化 实例方法 new 初始化 对象初始化 重载 特殊成员函数 统一初始化 值初始化 C 风格转换 自定义类型转换 显式 隐式 operator 关键字 D 数据类型 do-while 循环 动态分配 数组 转换 E 枚举类 关键字 常量值 转换 作用域 switch 语句 转义字符 异常处理 异常类型 重新抛出异常 std 命名空间 throw 关键字 try-catch 语句 what() 函数 显式转换 F 浮点类型 for 循环 函数 参数 auto 关键字 调用函数 decltype 关键字 默认值 定义函数 函数重载 内联函数 跳转语句 lambda 函数 参数 按地址传递 按引用传递 按值传递 原型声明 按地址返回 按引用返回 按值返回 返回多个值 return 语句 G 全局变量 GNU 编译器套件 (GCC) goto 语句 H 头文件 #include 指令 包含守卫 内联修饰符 内联变量 MyApp.cpp MyFunc.cpp 共享类 模板 Hello World I if 语句 隐式转换 自增与自减运算符 继承 构造函数 向下转换 多重 向上转换 实例 整数类型 集成开发环境 (IDE) IntelliSense iostream 头文件 J, K 跳转语句 L 语言标准 局部变量 逻辑运算符 循环 break 和 continue do-while 循环 for 循环 goto 语句 while 循环 M 多维数组 N 命名空间 别名声明 包含指令 成员导入 成员访问 嵌套 类型别名 空指针 O 运算符重载 二元 MyNum 一元 运算符 算术 赋值 位运算 比较 自增与自减 逻辑 优先级 可重载运算符 重写 基类作用域 final 修饰符 Rectangle 的 getArea 方法 Triangle 的 getArea 方法 虚方法 P, Q 指针 创建 定义 解引用 动态分配 空 指向 预处理器 属性 #define 指令 指令 #elif 指令 #else 指令 #endif 指令 #error 指令 #if 指令 #ifdef 指令 #include 指令 #line 指令 宏函数 #pragma 指令 预定义宏 #undef 指令 R 引用 创建 指针 右值 重新解释转换 右值引用 S 有符号整数 sizeof 运算符 智能指针 shared unique weak shared_ptr 解决方案资源管理器窗格 源文件 标准命名空间 静态分配 转换 字段 全局变量 局部变量 方法 字符串 比较 连接运算符 (+) 定义 编码 转义字符 函数 字面量 结构体 声明符列表 结构化绑定 switch 语句 T 模板 类模板 类模板特化 创建 函数模板 默认值与类型 折叠表达式 函数特化 多个模板参数 非类型参数 参数声明 swap 函数模板 参数 模板特化 变量 函数 可变参数函数 三元运算符 类型转换 const_cast C 风格转换 dynamic_cast 显式转换 隐式转换 reinterpret_cast static_cast U 联合类型 无符号整数 V 变量 赋值运算符 布尔值 字符类型 构造函数 初始化 数据类型 声明 浮点类型 全局变量 十六进制字面量 整数类型 字面量后缀 局部变量 八进制字面量 有符号整数 无符号整数 Visual Studio 编译 W, X, Y, Z while 循环
