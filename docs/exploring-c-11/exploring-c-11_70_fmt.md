# 71. 项目 4：计算器

## 摘要

现在是时候通过编写一个简单的文本计算器来应用你在本书中学到的所有知识了。例如，如果你输入 `1 + 2`，计算器会打印出 `3`。这个项目可以像你希望或敢于尝试的那样复杂。我建议从小处着手，逐步、增量地增加功能。

首先，编写一个简单的解析器来读取数字和运算符。如果你熟悉解析器生成器，例如 Bison 或 Antlr，请直接使用它们。如果你喜欢冒险，可以尝试了解 Spirit，它是 Boost 项目的一部分。Spirit 利用 C++ 运算符重载来实现类似 BNF 的语法，从而无需额外工具即可在 C++ 中编写解析器。如果你不想涉及其他工具或库，我建议使用一种简单的类似 LISP 的语法，这样你就不必把所有时间都花在解析器上。本书网站上的代码实现了一个简单的递归下降解析器。首先实现基本的算术运算符：`+`、`-`、`*` 和 `/`。对所有数字使用 `double` 类型。在除以零时做一些有帮助的事情。

然后添加变量和 `=` 运算符。用一些有用的常量（例如 `pi`）初始化计算器。

一个重大的飞跃不是在输入每个表达式时立即求值，而是创建一个解析树。这需要在解析器上做一些工作，更不用说添加解析树类了，即用于表示表达式、变量和值的类。

有了变量和解析树，定义函数和调用用户自定义函数就只是更小的一步了。

最后，添加将函数保存到文件以及从文件加载函数的功能。现在你可以创建有用函数的库了。

如果你真的雄心勃勃，可以尝试支持多种类型。使用 `pimpl` 惯用法（探索 63）来定义一个 `number` 类和一个 `number_impl` 类。让计算器使用 `number` 类，从而使其与 `number_impl` 类解耦。为你想要支持的类型实现派生类：整数、双精度浮点数、有理数等。

如你所见，这类项目可以一直持续下去，只要你愿意。总会有新的功能可以添加。只需确保以小的增量逐步添加功能。

同样，你精通 C++ 的旅程永无止境。总会有新的惊喜——就在下一个项目的拐角处，在下一次编译器升级的过程中等待着你。在我撰写本文时，标准化委员会正在完成下一版 C++ 语言标准 C++ 14 的工作。之后将是下一个语言修订周期，接着再下一个，再下一个。

我祝你在旅途中好运，并希望你喜欢未来的探索之旅。

# 索引

## A
`absval` 函数模板
访问级别
类 vs. 结构体
普通旧数据
公有/私有
公有 vs. 私有
算法
另请参阅 泛型算法；数据转换
二分查找算法
比较
`lexicographical_compare` 算法
`mismatch` 函数
测试算法
`copy`
`data`
`delete`
元素
`equal` 函数
`getline` 函数
迭代器
参见 迭代器
线性查找算法
`non_letter` 函数
回文测试
谓词
数据重组
建议
`reverse` 函数
简单网页搜索
`sort` 函数
实参依赖查找（ADL）
优点
编译器
定义
数值命名空间
`operator(<<)`
实参传递
算术赋值运算符
算术运算符
数组和向量
另请参阅 向量
赋值运算符
另请参阅 构造函数
完整定义（有理数和运算符）
显式使用 `this->`
自由函数
`int` 参数
关联容器
自定义函数对象
擦除
哈希函数对象
插入
映射
有序容器
集合
无序容器

## B
大数和小数
字节大小的整数
整数算术
整数字面量
长整数
重载决议
短整数
类型转换
用户定义字面量
二分查找算法
位域
`bit` 类模板
位掩码
整数赋值运算符
位运算符
格式化标志
`setf` 函数
`skipws` 和 `noskipws` 操纵器
`unsetf` 函数
`unset` 函数
溢出
可移植性
安全移位
有符号和无符号类型
类型转换
无符号字面量
无符号类型
移位运算符
身体质量指数（BMI）
提示
示例用户会话
布尔类型

## C
计算器
算术运算符
=运算符
解析器
生成器
解析树
pimpl 惯用法
大小写折叠
复杂情况
重音字符 vs. 非重音字符
码点
错误结果
德语字体
希腊字体
有问题的字符集
`toupper` 和 `tolower`
简单情况
C++ 代码阅读
布尔类型
注释
头文件
`main` 程序
输出运算符
程序
测试语句
语句
变量定义
字符 `char` 类型
转义序列
输入/输出流
`isalnum` 函数
本地环境
多字节字符集
换行符和可移植性
集合
Unicode
通用字符名称
宽字符
`std::wint_t`
`std::wstring` 类型
`wchar_t`
宽字符串
`is_palindrome` 函数
`std::basic_string` 模板
类
类定义
构造函数
参见 构造函数
默认和删除的构造函数
成员函数
多个数据成员
名称和成员
RAII
类型
参见 值类型
vs. `typedef`
下划线
模板
混合类型
赋值运算符
成员模板
构造函数
有理数
基类型
`rational.hpp` 头文件
`move_by` 成员函数
运算符
`point` 类模板
程序实现
`rational` 类模板
vs. `struct`
码点
命令行参数
逗号运算符
注释
比较运算符
内置比较
向量
字符串比较
复合语句
表达式
查找语句错误
`for` 循环头定义
局部定义和作用域
传达意图
`erase` 成员函数
`for` 循环
局部变量定义
`lower_bound` 算法
嵌套块
防止错误
重用名称和内存
分隔符
变量
空语句
简化解析树
语法
`while` 语句
条件运算符
`Const_iterator`
常量引用
构造函数
`point` 类
拷贝构造函数
数据成员
隐式初始化器
普通成员函数
可视化构造函数
容器
关联容器
自定义函数对象
擦除
哈希函数对象
插入
映射
有序容器
集合
无序容器
特性
异常
迭代器和引用
成员类型
`const_iterator`
`const_reference`
`iterator`
`key_type`
`reference`
`size_type`
`value_type`
要求
序列容器
`array` 类模板
`deque` 类模板
擦除
插入
`list` 类模板
`vector` 类模板
拷贝构造函数
C 风格数组
动态分配
局限性
多维数组
`std::array`
C 风格字符串
命令行参数
空字符
指针算术
`std::string`
C++ 工具
命令行
编译器选项
文档
`else`
IDE
Macintosh OS X
Microsoft Windows
Ray 的建议
简单程序
测试
货币类型
自定义类型
构造函数
数据成员
委托构造函数
点（.）运算符
成员函数
`gcd` 函数
`reduce()` 成员函数
新类型定义
重载构造函数
`struct` 关键字

## D
声明 vs. 定义
声明
定义
内联函数
成员函数
静态数据成员
静态变量
变量
递减运算符
错误程序
`for` 循环头
输入顺序
前缀和后缀
标准库
起始迭代器指向
默认构造函数
委托构造函数
依赖图
析构函数
文档
标签和 Markdown
`@brief`
一句话描述
`@b`
单词
`@c`
单词
Doxygen
代码
代码文档
配置文件
javadoc 工具
结构化注释
`@em`
单词
`@file`
文件名
`@link`
实体 文本
`@endlink`
`@mainpage`
标题
回文文档
`@param`
名称 描述
`@par`
标题
`@p`
名称
`@post`
后置条件
`@pre`
前置条件
`@return`
描述
`@`
另请参阅
`xref`, 175
动态内存
添加变量
`artifact` 类
空字符串
扩展变量
`find()` 函数
`parse_graph`
解析变量
`replace()` 函数
`substr()` 成员函数
`variables.cpp` 文件
`variables.hpp` 文件
释放内存
成员函数
拷贝构造函数
深拷贝
未定义行为
内存分配
空指针
标准容器
`list` 类模板
`list::pop_back`
`list::push_back`

## E
`Encode()` 函数
枚举
改进
作用域枚举
不透明声明
底层类型
字符串
`initialize_language()` I/O 运算符
`language` 类
无作用域枚举
错误消息
无效字符
命令行工具
故意错误
错误和警告
输入和输出运算符
拼写错误
源代码和编译
方括号字符（[）
符号错误
语法和语义错误
未知名称
错误状态
异常
捕获异常
自定义异常
不要抛出异常
异常建议
异常处理器
I/O 异常
程序栈/执行栈
标准异常
逻辑错误
运行时错误
抛出异常
异常安全性
自动删除指针
修复内存泄漏
`unique_ptr` 模板
构造函数
`bomb` 类
演示
`see_me` 对象
`unique_ptr`
内存泄漏
`delete` 表达式
异常和动态内存
示例程序

## F
面
字符集
I/O 操纵器
`money_get` 面
`money_put` 面
`num_get`
`numpunct`
`use_facet` 函数
文件 I/O
读取文件
写入文件
`close()`
复制整数
`ofstream` 对象
定点数
`fixed(double val)`
`fixed()` 函数
`fixed(value_type integer, value_type fraction)`
`fraction()`
`integer()`
`places`
`places10`
`round()`
`to_string()`
`value_type`
浮点数 I/O 操作
字面量
十进制值 vs. 内部值
`long double`
数值字面量
实数算术
单精度格式
数字
定义
`double`
IEC 60559
`float`
无穷大
非数字/NaN
输出
有效数字
值
特性
`for` 循环
有界循环
控制流
初始化
循环控制变量
缺失条件
非负整数
后迭代
`while` 循环
条件
计算整数和
无界循环
格式化输出
默认对齐
字段宽度
填充字符
格式化输出字段
成员函数语法
乘法表
幂程序
问题
平方和立方
`std` 命名空间
函数
实参传递
调用运算符
`const_iterator`
`const`
放置
常量引用
计数单词
声明和定义
函数调用
函数调用运算符
函数对象/函数对象
`ignore_line` 函数
`main()` 函数
多个输出参数
和
运算符重载
基类
默认实参
派生类
成员函数
重载决议
参见 重载决议
主要限制
`print` 函数
`reduce()` 函数
类型转换
按引用传递
参见 按引用传递
`print_result` 函数
`prompted_read` 函数
`return` 语句
模板
绝对值（`absval`）函数
实参
声明和定义
定义
成员函数模板
参数
`copy` 算法
`find` 算法
编写模板
函数对象

## G
泛型算法
`assert` 函数
常见编程活动
读写迭代器
标准算法
`std`
泛型函数
参见 函数，模板
GNU 编译器集合（GCC）

## H
头文件

## I, J, K
隐式转换序列（ICS）
递增（++）运算符
继承
访问级别
派生类
析构函数
成员函数
编程风格
初始化
参见 赋值运算符
输入运算符
插入器
参见 输出运算符
整数算术
整数表达式
算术运算符
命令行
除法（/）运算符
偶数/奇数整数
过程式语言解决方案
比较
零
计数
集成开发环境（IDE）
I/O 运算符
错误状态
输入运算符
输出运算符
I/O 流
I/O 文本
文件模式
`debug()` 函数
`ifstream` 类
`ofstream` 类
`out` 模式
`trunc` 模式
字符串流
错误检查
`find()` 成员函数
`istringstream`
`ostringstream`
`std::getline` 函数
`str()` 成员函数
`substr()` 函数
`unget()` 函数
文本转换
`conversion_error` 类
`from_string` 函数
`istringstream`
`ostringstream`
`to_string` 函数
I/O 宽字符
迭代器
另请参阅 泛型算法
`advance` 函数
优点
`begin()` 和 `end()` 成员函数
双向迭代器
有界循环
`char_traits`
`copy` 函数
`data.end()` 函数
错误消息
前向迭代器
输入迭代器
`iterator_advancer`
`my_advance` 函数
`random_access_iterator`
`iterator_advancer` 类模板
`iterator_traits`
末尾后一个值
`ostream_iterator`
输出迭代器
策略
`array_storage` 类模板
`break` 语句
`char` 和 `wchar_t` 类型
`newstring` 类
公有比较函数
`sentry` 类
`std::string`
存储策略
`vector_storage`
实现
随机访问迭代器
基于范围的 `for` 循环
简单接口
更简单的循环
`sort ()` 函数
排序整数
特化迭代器
`back_inserter`
基迭代器
`front_inserter`
`inserter` 函数
`istream_iterator`
`ostream_iterator`
`reverse_iterator`
`std::advance`
`std::iterator`
替换树
`type_traits`
一元和前缀运算符
工作原理
`begin()` 成员函数
`data` 向量
`empty()` 成员函数
`end` 迭代器
`end()` 成员函数
返回迭代器
序列
函数对象

## L
`Lambdas`
线性查找算法
Liskov 替换原则
字面量
十进制值 vs. 内部值
`long double`
数值字面量
实数算术
单精度格式
本地环境
字符集
经典本地环境
排序规则
默认/本地本地环境
定义
I/O 流
ISO 和 POSIX 标准
问题
逻辑运算符
非零向量元素
短路求值
符号版本
左值

## M
Macintosh OS X
`Main()` 函数
映射数据结构
映射用法概述
对
对齐单词和计数
点（.）运算符
`for` 循环
打印词频
`size()` 成员函数
搜索
数学函数
成员函数
`const`
比较
非 `const` 成员函数
`print` 成员函数
项目 1
语法
模板
类型
另请参阅（迭代器）
`at()` 成员函数
循环控制变量
作用域
运算符
排序整数
元编程
二元
用户定义字面量运算符
条件运算符
整数键类型
标准库
`constexpr` 函数
错误处理
显式类型转换运算符
成员
`typedef` 类型
元函数
`minus()` 函数
`rational` 类
`SFINAE`
可变参数模板
函数
参数包
辅助函数
`print()` 函数
`sizeof` 运算符
`static_assert`
Microsoft Windows
移动构造函数
移动数据
参见 `Std::move()` 函数
多维数组
多重继承
接口 `Hashable`
接口 `HashableString` 类
未定义行为
vs. 模板
混入
`assignment_mixin` 类模板
受保护构造函数
多个基类
虚基类
多源文件
声明和定义
`generate_id` 类
`next_id` 类定义
`extern` 变量
`#include` 文件
`#define` 指令
文档
前向声明
`#ifndef` 指令
嵌套指令
引号和尖括号
内联函数
单一定义规则（ODR）

## N
名称查找
实参依赖查找
优点
编译器
数值命名空间
`operator(<<)`
在模板中
成员访问运算符(->)
限定名称
已识别名称
`Integer` `typedef`
`now()` 函数
作用域（::）运算符
标准 `chrono` 库
静态成员函数
`value()` 函数
规则
非限定名称
命名空间
定义实体
双冒号（::）
`fixed` 类
函数声明
全局命名空间
查找函数
实参依赖查找（ADL）
`exploring_cpp::numeric::operator`
全局声明
解析器
命名空间
`token`
出现次数
命名空间名称
嵌套命名空间
可选标识符
`rational` 类模板
`std` 命名空间
未命名命名空间
`using` 声明
`using` 指令
空指针

## O
面向对象编程（OOP）
行为
书籍和杂志
类图
分类
继承
Liskov 替换原则
类型多态
老式数组
运算符
算术赋值运算符
逗号运算符
条件运算符
递增和递减运算符
短路运算符
输出运算符
重载构造函数
重载函数名称
`bool is_alpha(char ch)`
`bool is_alpha(std`
调用
`compare`
`char to_lower(char ch)`
`char to_upper(char ch)`
整数除法（`div`）
参数
打印向量
`sort` 函数
`std`
重载运算符
算术运算符
参见 算术运算符
比较有理数
相等运算符
`<` 运算符
`TEST()` 函数
平凡函数
浮点实参
数学函数
重载决议
`add()` 函数
编译器
定义
列表初始化
排名函数
算术转换
精确匹配
转换
ICS
提升
标准转换
用户定义转换
决胜局
`tree()` 函数

## P, Q
偏特化
定义
退化对
函数模板
程序实现
值模板参数
按引用传递
`Pimpls`
普通旧数据（POD）
指针算术
指针 vs. 地址
依赖图
灵活引用（`flex-ref`）
编程问题
`artifact`
依赖图
拓扑排序
基于策略的编程
后迭代
谓词
程序栈/执行栈
提升
公有/私有
纯虚函数

## R
排名函数
算术转换
精确匹配
转换
ICS
提升
标准转换
用户定义转换
资源获取即初始化（RAII）
右值

## S
作用域枚举
不透明声明
底层类型
段错误
序列容器
`array` 类模板
`deque` 类模板
擦除
插入
`list` 类模板
`vector` 类模板
短路运算符
简单输入
年龄优先程序
解释输入
姓名优先程序
执行输入和输出
读取字符串
示例输入
未定义行为
结果
未初始化 `int` 变量
有效整数
`Skipws` 和 `noskipws` 操纵器
智能数组
智能指针
迭代器
`pimpl`
`artifact` 类
`artifact_impl` 类
完整类型定义
`dependency_graph` 类
前向声明
不完整类型定义
`pimpl` 包装器
指向实现的指针
值语义
`shared_ptr`
`unique_ptr`
标准异常
另请参阅 异常
逻辑错误
运行时错误
`Std::move()` 函数
左值
成员函数
拷贝赋值运算符
拷贝构造函数
默认构造函数
析构函数
移动赋值运算符
移动构造函数
移动构造函数
右值/左值
右值
临时对象
字符串
对齐列
双引号字符
初始化变量
非空字符串
输出操作
未定义行为
变量
替换失败不是错误（`SFINAE`）
替换原则
参见 Liskov 替换原则

## T
模板
自定义比较器
函数模板
另请参阅（参见 函数模板）
实例化
特化
显式特化
隐式特化
特性
数据转换
调用
`transform`
新 `main` 函数
`remove_if`
移除元素
`sanitize` 函数
`transform` 函数
`Typedef` 声明
常见 `typedef` 声明
语法
类型
类型多态
类型同义词
类型别名
`typedef` 声明
参见（参见 `Typedef` 声明）

## U
未命名函数
捕获局部变量
`const`
捕获
`lambdas`
命名函数
重载
返回类型
无作用域枚举

## V
值类型
赋值对象
比较
复制
移动
可变参数模板
函数
参数包
辅助函数
`print()` 函数
`sizeof…` 运算符
`static_assert`
向量
另请参阅 迭代器
自由函数
`insert` 和 `erase` 项
成员函数
`sort` 函数
方括号（`data[n]`）
变量数据
虚函数
析构函数
语言特性
纯虚函数
引用和切片
类型多态
虚函数

## W, X, Y, Z
单词计数程序