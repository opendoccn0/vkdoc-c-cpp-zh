# 28. 头文件

摘要

当项目规模扩大时，通常会将代码拆分为不同的源文件。发生这种情况时，接口和实现通常是分离的。接口放在头文件中，头文件通常与源文件同名，并带有 .h 文件扩展名。此头文件包含源文件中需要被项目中其他文件访问的实体的前向声明。

当项目规模扩大时，通常会将代码拆分为不同的源文件。发生这种情况时，接口和实现通常是分离的。接口放在头文件中，头文件通常与源文件同名，并带有 .h 文件扩展名。此头文件包含源文件中需要被项目中其他文件访问的实体的前向声明。



## 为何要使用头文件

C++ 要求所有内容在使用前必须先声明。仅仅编译同一项目中的源文件是不够的。例如，如果一个函数放在 `MyFunc.c` 中，而同一项目中另一个名为 `MyApp.c` 的文件试图调用它，编译器将报告找不到该函数。

`// MyFunc.c`

`void myFunc()`

`{`

  `// ...`

`}`

`// MyApp.c`

`int main()`

`{`

  `myFunc(); // 错误：找不到 myFunc 标识符`

`}`

要解决这个问题，需要在 `MyApp.c` 中包含该函数的原型。

`// MyApp.c`

`void myFunc(); // 原型`

`int main()`

`{`

  `myFunc();    // 正确`

`}`

## 使用头文件

如果将原型放在名为 `MyFunc.h` 的头文件中，并通过 `#include` 指令将该头文件包含到 `MyApp.c` 中，操作会更加便捷。这样，如果对 `MyFunc` 做了任何修改，就无需更新 `MyApp.c` 中的原型。此外，任何想要使用 `MyFunc` 中共享代码的源文件，只需包含这一个头文件即可。

`// MyFunc.h`

`void myFunc(); // 原型`

`// MyApp.c`

`#include "MyFunc.h"`

## 头文件中应包含什么

对于编译器而言，头文件和源文件没有区别。这种区分只是概念上的。关键思想是，头文件应包含实现文件的接口——即其他源文件需要使用的代码。这可能包括共享的常量和宏。

`// MyApp.h - 接口`

`#define PI 3.14`

`const double E = 2.72;`

头文件还可以包含源文件中定义的共享函数的原型。

`void myFunc();`

此外，共享类通常定义在头文件中，而其方法则在源文件中实现。

`// MyApp.h`

`class MyClass`

`{`

 `public:`

  `void myMethod();`

`};`

`// MyApp.c`

`void MyClass::myMethod() {}`

头文件不应包含任何可执行语句，但有两个重要的例外。首先，如果共享类的成员函数或全局函数被声明为 `inline`，则该函数必须在头文件中定义。否则，从另一个源文件调用该内联函数将导致“无法解析的外部符号”错误。

`// MyApp.h`

`inline void myFunc() {}`

`class MyClass`

`{`

 `public:`

  `void myMethod() {}`

`};`

第二个例外是共享模板。由于模板在需要时才被编译，共享类或函数模板的实现必须与其声明一起放在头文件中。

`template<class T>`

`void templateFunction()`

`{`

  `// ...`

`}`

## 包含守卫

使用头文件时，需要牢记的一点是：每个代码实体在每个源文件中只能定义一次。因此，多次包含同一个头文件很可能会导致编译错误。为了避免这种多重定义的问题，可以使用一些预处理指令来创建所谓的“包含守卫”。包含守卫的创建方式是将头文件的开头包裹在一个 `#ifndef` 块中，该块检查特定于该头文件的宏。只有当该宏未定义时，文件才会被包含。随后定义该宏，从而有效防止该文件被再次包含。

`// MyApp.h`

`#ifndef MYAPP`

`#define MYAPP`

`// ...`

`#endif`

Mikael Olsson C++ 快速语法参考 10.1007/978-1-4302-6278-7 © Apress 2013 索引 A 访问级别 取地址运算符 (&) 聚合初始化 数组 箭头运算符 (->) 赋值运算符 (=) B 基类 bool break C catch char cin 类 类成员 代码块 逗号运算符 (,) 注释 编译 连接运算符 (+) 条件语句 const const_cast 构造函数 continue 拷贝初始化 cout 自定义转换 D 数据类型 声明符列表 声明 递减运算符 (--) 默认构造函数 define #define delete 降级 解引用运算符 (*) 派生类 析构函数 直接初始化 点运算符 (.) double do-while 向下转型 动态分配 动态数组 dynamic_cast E #elif #else 封闭类 #endif enum #error 转义字符 异常 异常处理 显式转换 表达式 F false 字段 float for 前向声明 friend 函数 函数重载 G goto H 头文件 你好世界 I, J, K IDE 标识符 if #if #ifdef #ifndef 隐式转换 #include 包含守卫 递增运算符 (++) 继承 初始化 inline 插入运算符 (<<) 实例 实例成员 实例化 int iostream 迭代 L #line 逻辑与运算符 (&&) 逻辑非运算符 (!) 逻辑或运算符 (||) long long double long long 循环 M 主函数 方法 取模运算符 (%) 多维数组 多重继承 N 命名转换 命名空间 new new 初始化 新式转换 空指针 O 对象 运算符 运算符重载 覆盖 P, Q 指针 #pragma 预处理器 基本类型 private 提升 protected 原型 public R 引用 reinterpret_cast return S 作用域 作用域解析运算符 (::) 分号 (;) short signed sizeof 语句 static 静态分配 static_cast std string struct switch T 模板 模板特化 三元运算符 (?:) this throw true try 类型转换 typedef typename U #undef union unsigned 向上转型 using using namespace V 值初始化 变量 virtual void W, X, Y, Z while
