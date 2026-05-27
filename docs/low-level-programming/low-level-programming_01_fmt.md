# C 预处理器高级用法

## `#` 与 `##` 运算符

`#` 符号用于引用符号内容。清单 9-54 展示了一个示例。

```c
// 清单 9-54. macro_str.c
#define mystr hello
#define res #mystr
puts( res ); /* 将被替换为 puts("hello") */
```

`##` 运算符则更有趣。它允许我们动态地形成符号名称。清单 9-55 展示了一个示例。

```c
// 清单 9-55. macro_concat.c
#define x1 "Hello"
#define x2 " World"
#define str(i) x##i
puts( str(1) ); /* str(1) -> x1 -> "Hello" */
puts( str(2) ); /* str(2) -> x2 -> " World" */
```

## 模拟参数化多态（泛型）

在 C 语言中，我们可以通过依赖预处理器来模仿一些高级语言特性（如泛型）。清单 9-56 展示了一个示例。

```c
// 清单 9-56. c_parametric_polymorphism.c
#include <stdio.h>
#include <stdbool.h>

#define pair(T) pair_##T
#define DEFINE_PAIR(T) struct pair(T) { \
    T fst; \
    T snd; \
}; \
bool pair_##T##_any(struct pair(T) pair, bool (*predicate)(T)) { \
    return predicate(pair.fst) || predicate(pair.snd); \
}
#define any(T) pair_##T##_any

DEFINE_PAIR(int)

bool is_positive( int x ) { return x > 0; }

int main( int argc, char** argv ) {
    struct pair(int) obj;
    obj.fst = 1;
    obj.snd = -1;
    printf("%d\n", any(int)(obj, is_positive) );
    return 0;
}
```

首先，我们包含了`stdbool.h`文件以访问`bool`类型，正如我们在 9.1.3 节中所说的。

- `pair(T)` 当像这样调用时：`pair(int)`，将被替换为字符串 `pair_int`。
- `DEFINE_PAIR` 是一个宏，当像这样调用时：`DEFINE_PAIR(int)`，将被替换为清单 9-57 中所示的代码。

请注意每行末尾的反斜杠：它们用于转义换行符，从而使此宏跨越多行。宏的最后一行不以反斜杠结尾。

这段代码定义了一个名为 `struct pair_int` 的新结构类型，它本质上包含两个整数字段。如果我们用 `T` 以外的参数实例化这个宏，我们将得到一对不同类型的元素。

然后定义了一个函数，对于每个宏实例化，该函数将有一个特定的名称，因为参数名称 `T` 被编码到其名称中。在我们的例子中，它是 `pair_int_any`，其目的是检查对中的两个元素是否满足条件。它接受对本身作为第一个参数，条件作为第二个参数。顾名思义，该条件本质上是一个指向接受 `T` 并返回 `bool` 的函数的指针，即一个谓词。

`pair_int_any` 在第一个元素上启动条件函数，然后在第二个元素上启动。

使用时，`DEFINE_PAIR` 定义了保存给定类型两个元素的结构，以及用于处理它的函数。对于每种类型，我们只能拥有这些函数和结构定义的一个副本，但我们需要它们，因此我们希望为我们想要使用的每种类型实例化一次 `DEFINE_PAIR`。

```c
// 清单 9-57. macro_define_pair.c
struct pair_int {
    int fst;
    int snd;
};
bool pair_int_any(struct pair_int pair, bool (*predicate)(int)) {
    return predicate(pair.fst) || predicate(pair.snd);
}
```

- 然后定义了一个宏 `#define any(T) pair_##T##_any`。请注意，它的唯一目的显然是根据类型形成一个有效的函数名。它允许我们以一种相当优雅的方式调用 `pair_##T##_any`：`any(int)`，就好像它是一个返回函数指针的函数一样。

因此，在语法上，我们非常接近参数多态性的概念：我们提供了一个额外的参数 (`int`)，用于确定另一个参数 (`struct pair_int`) 的类型。当然，它不如函数式语言中的类型参数，甚至不如 C# 或 Scala 中的泛型类型参数那么好，但它总算是某种东西。

## 包含

在 C 语言中，对于指针类型，包含是相当容易实现的。其思想是每个结构体的地址与其第一个成员的地址相同。

看一下清单 9-58 中所示的示例。

```c
// 清单 9-58. c_inclusion.c
#include <stdio.h>

struct parent {
    const char* field_parent;
};
struct child {
    struct parent base;
    const char* field_child;
};
void parent_print( struct parent* this ) {
    printf( "%s\n", this->field_parent );
}
int main( int argc, char** argv ) {
    struct child c;
    c.base.field_parent = "parent";
    c.field_child = "child";
    parent_print( (struct parent*) &c );
    return 0;
}
```

函数 `parent_print` 接受一个类型为 `parent*` 的参数。正如 `child` 的定义所示，它的第一个字段的类型是 `parent`。因此，每当我们有一个有效的指针 `child*` 时，就存在一个指向 `parent` 实例的指针，该指针与前一个相等。因此，当期望一个指向 `parent` 的指针时，传递一个指向 `child` 的指针是安全的。

然而，类型系统并不知道这一点；因此，您必须将指针 `child*` 转换为 `parent*`，如调用 `parent_print( (struct parent*) &c );` 所示。在这种情况下，我们可以将类型 `struct parent*` 替换为 `void*`，因为任何指针类型都可以转换为 `void*`（参见 9.1.5 节）。

## 重载

在 C11 之前，C 语言中不可能实现自动重载。直到最近，人们还将参数类型名称包含在函数名称中，以在给定某个基本名称的情况下提供不同的“重载”。现在，较新的标准包含了一个特殊的宏，它根据参数类型进行扩展：`_Generic`。它有广泛的用途。

`_Generic` 宏接受一个表达式 *E*，然后接受多个关联子句，用逗号分隔。每个子句的形式为 `类型名: 字符串`。实例化时，*E* 的类型会与关联列表中的所有类型进行比对，冒号右侧对应的字符串将是实例化结果。

在清单 9-59 所示的示例中，我们将定义一个宏 `print_fmt`，它可以根据参数类型选择合适的 `printf` 格式说明符，以及一个宏 `print`，它形成对 `printf` 的有效调用，然后输出换行符。

`print_fmt` 将表达式 `x` 的类型与两种类型之一进行匹配：`int` 和 `double`。如果 `x` 的类型不在此列表中，则执行 `default` 情况，提供一个相当通用的 `%x` 说明符。然而，如果没有 `default` 情况，如果您向 `print_fmt` 提供一个类型为 `long double` 的表达式，程序将无法编译。因此，在这种情况下，省略 `default` 情况可能是明智的，这样当我们不确定该怎么做时，强制编译中止。

```c
// 清单 9-59. c_overload_11.c
#include <stdio.h>

#define print_fmt(x) (_Generic( (x), \
    int: "%d",\
    double: "%f",\
    default: "%x"))

#define print(x) printf( print_fmt(x), x ); puts("");

int main(void) {
    int x = 101;
    double y = 42.42;
    print(x);
    print(y);
    return 0;
}
```

我们可以使用 `_Generic` 来编写一个宏，该宏将包装一个函数调用，并根据参数类型选择*名称不同*的函数之一。

# 9.4.4 强制转换

C 语言本身内置了几种强制转换。我们主要讨论的是指针到 `void*` 的转换及其反向转换，以及整数转换，这些在 9.1.4 节中已有描述。据我们所知，没有办法添加用户定义的强制转换或任何看起来至少有点类似的东西，类似于 Scala 的隐式函数或 C++ 的隐式转换。

如您所见，C 语言以某种形式允许所有四种多态性。

# 9.5 总结

在本章中，我们对 C 语言类型系统进行了广泛的研究：数组、指针、常量类型。我们学习了如何创建简单的函数指针，了解了 `sizeof` 的注意事项，复习了字符串，并开始习惯于更好的代码实践。然后我们学习了结构体、联合体和枚举。最后，我们简要讨论了主流编程语言中的类型系统和多态性，并提供了一些高级代码示例，以演示如何使用纯 C 语言实现类似的结果。在下一章中，我们将更深入地研究将代码组织到项目中的方法以及在此上下文中重要的语言属性。

■ **问题 163** `&` 和 `*` 运算符的用途是什么？

■ **问题 164** 如何从地址 `0x12345` 读取一个整数？

■ **问题 165** 字面量 `42` 具有什么类型？

■ **问题 166** 如何创建 `unsigned long`、`long` 和 `long long` 类型的字面量？

■ **问题 167** 为什么我们需要 `size_t` 类型？

■ **问题 168** 如何将值从一种类型转换为另一种类型？

■ **问题 169** C89 中有布尔类型吗？

■ **问题 170** 什么是指针类型？

■ **问题 171** 什么是 `NULL`？

■ **问题 172** `void*` 类型的用途是什么？

■ **问题 173** 什么是数组？

■ **问题 174** 任何连续的内存单元都可以被解释为数组吗？

■ **问题 175** 尝试访问数组边界之外的元素时会发生什么？

■ **问题 176** 数组和指针之间有什么联系？

第 9 章 ■ 类型系统

■ **问题 177** 是否可以声明一个指向函数的指针？

■ **问题 178** 如何为某种类型创建别名？

■ **问题 179** 参数是如何传递给 `main` 函数的？

■ **问题 180** `sizeof` 运算符的用途是什么？

■ **问题 181** `sizeof` 是在程序执行期间计算的吗？

■ **问题 182** 为什么 `const` 关键字很重要？

■ **问题 183** 什么是结构体类型，为什么我们需要它们？

■ **问题 184** 什么是联合体类型？它们与结构体类型有何不同？

■ **问题 185** 什么是枚举类型？它们与结构体类型有何不同？

■ **问题 186** 存在哪些类型的类型系统？

■ **问题 187** 存在哪些类型的多态性，它们之间有什么区别？

# 第 10 章 代码结构

在本章中，我们将研究如何更好地将代码拆分为多个文件，以及存在哪些相关的语言特性。对于大型项目来说，将函数和类型定义混杂在单个文件中远非方便。大多数程序被拆分为多个模块。我们将研究这带来了哪些好处，以及每个模块在链接之前的样子。

## 10.1 声明和定义

C 语言编译器历史上被编写为单遍程序。这意味着它们应该遍历文件一次并立即翻译它。然而，这对我们来说意义重大。当调用一个函数，而它尚未被定义时，编译器将拒绝这样的程序，因为它不知道这个名称代表什么。虽然我们知道我们打算在此处调用一个函数，但对编译器来说，这只是一个未定义的标识符，并且由于单遍翻译，编译器无法向前查找并尝试找到定义。

在简单的线性依赖情况下，我们可以在所有函数被使用之前定义它们。然而，存在循环依赖的情况，此时这种方案不起作用，即相互递归的定义，无论是结构体还是函数。

对于函数，存在两个函数相互调用的情况。显然，无论我们以何种顺序定义它们，我们都无法在编译器看到对它们的调用之前同时定义它们。清单 10-1 展示了一个示例。

清单 10-1. `fun_mutual_recursive_bad.c`

```c
void f(void) {

g(); /* 编译器问：`g` 是什么？ */

}

void g(void) {

f();

}
```

对于结构体，我们讨论的是两种结构类型。每种类型都有一个指针类型的字段，指向另一个结构的实例。清单 10-2 展示了一个示例。

清单 10-2. `struct_mutual_recursive_bad.c`

```c
struct a {

struct b* foo;

};

struct b {

struct a* bar;

};
```

© Igor Zhirkov 2017

I. Zhirkov, *低级编程*, DOI 10.1007/978-1-4842-2403-8_10

第 10 章 ■ 代码结构

解决方案是使用分离的声明和定义。当声明先于定义时，它被称为**前向声明**。

### 10.1.1 函数声明

对于函数，声明看起来像没有函数体的定义，以分号结束。清单 10-3 展示了一个示例。

清单 10-3. `fun_decl_def.c`

```c
/* 这是声明 */

void f( int x );

/* 这是定义 */

void f( int x ) {

puts( "Hello!" );

}
```

这样的声明有时被称为**函数原型**。每当你使用一个函数体尚未定义或在另一个文件中定义的函数时，你应该首先编写它的原型。

在函数原型中，参数名称可以省略，如清单 10-4 所示。

清单 10-4. `fun_proto_omit_arguments.c`

```c
int square( int x );

/* 等同于 */

int square( int );
```

总结一下，对于函数，有两种情况被认为是正确的。

1.  先定义函数，然后调用（参见清单 10-5）。

清单 10-5. `fun_sc_1.c`

```c
int square( int x ) { return x * x; }

...

int z = square(5);
```

2.  先有原型，然后调用，最后定义函数（参见清单 10-6）。

清单 10-6. `fun_sc_2.c`

```c
int square( int x );

...

int z = square(5);

...

int square( int x ) { return x * x; }
```

清单 10-7 展示了一个典型的错误情况，其中函数体在调用之后声明，但调用之前没有声明。

清单 10-7. `fun_sc_3.c`

```c
int z = square( 5 );

...

int square( int x ) { return x * x; }
```

### 10.1.2 结构体声明

定义一个递归数据结构（例如[**链表**](http://dx.doi.org/10.1007/978-1-4842-2403-8_5#Sec22)）是很常见的。每个元素存储一个值和指向下一个元素的链接。最后一个元素存储 `NULL` 而不是有效的指针，以标记列表的结束。清单 10-8 展示了链表的定义。

清单 10-8. `list_definition.c`

```c
struct list {

int value;

struct list* next;

};
```

然而，在两种相互递归的结构体的情况下，你必须为至少其中一个添加前向声明。清单 10-9 展示了一个示例。

清单 10-9. `mutually_recursive_structures.c`

```c
struct b; /* 前向声明 */

struct a {

int value;

struct b* next;

};

/* 无需前向声明 struct a，因为它已经定义了 */

struct b {

struct a* other;

};
```

如果带标签的类型只有声明而没有定义，则称为**不完整类型**。在这种情况下，我们可以自由地使用指向它的指针，但我们永远不能创建这种类型的变量、解引用它或处理这种类型的数组。函数不能返回这种类型的实例，但类似地，它们可以返回一个指针。清单 10-10 展示了一个示例。

清单 10-10. `incomplete_type_example.c`

```c
struct llist_t;

struct llist_t* f() { ... } /* 可以 */

struct llist_t g(); /* 可以 */

struct llist_t g() { ... } /* 不行 */
```

这些类型有一个非常特定的用例，我们将在[第 13 章](http://dx.doi.org/10.1007/978-1-4842-2403-8_13)中详细阐述。

## 10.2 从其他文件访问代码

### 10.2.1 其他文件中的函数

当然，可以从其他文件调用函数或引用全局变量。要执行调用，您必须将所调用函数的原型添加到当前文件中。例如，您有两个文件：`square.c`，其中包含函数 `square`，以及 `main_square.c`，其中包含 `main` 函数。清单 10-11 和清单 10-12 展示了这些文件。

清单 10-11. square.c

```
int square( int x ) { return x * x; }
```

清单 10-12. main_square.c

```
#include <stdio.h>

int square( int x );

int main(void) {

printf( "%d\n", square( 5 ) );

return 0;

}
```

每个代码文件都是一个独立的模块，因此就像汇编语言一样独立编译。一个 `.c` 文件被翻译成一个目标文件。由于出于教学目的，我们坚持使用 ELF（可执行与可链接格式）文件；让我们打开生成的目标文件，看看里面有什么。请参考清单 10-13 查看 `main_square.o` 目标文件中的符号表，以及清单 10-14 查看 `square.o` 文件。符号表格式的解释请参考 5.3.2 节。

清单 10-13. main_square

```
> gcc -c -std=c89 -pedantic -Wall main_square.c

> objdump -t main_square.o

main.o: file format elf64-x86-64

SYMBOL TABLE:

0000000000000000 l df *ABS* 0000000000000000 main.c

0000000000000000 l d .text 0000000000000000 .text

0000000000000000 l d .data 0000000000000000 .data

0000000000000000 l d .bss 0000000000000000 .bss

0000000000000000 l d .note.GNU-stack

0000000000000000 .note.GNU-stack

0000000000000000 l d .eh_frame

0000000000000000 .eh_frame

0000000000000000 l d .comment

0000000000000000 .comment

0000000000000000 g F .text 000000000000001c main

0000000000000000 *UND* 0000000000000000 square
```

第 10 章 ■ 代码结构

清单 10-14. square

```
> gcc -c -std=c89 -pedantic -Wall square.c

> objdump -t square.o

square.o: file format elf64-x86-64

SYMBOL TABLE:

0000000000000000 l df *ABS* 0000000000000000 square.c

0000000000000000 l d .text 0000000000000000 .text

0000000000000000 l d .data 0000000000000000 .data

0000000000000000 l d .bss 0000000000000000 .bss

0000000000000000 l d .note.GNU-stack

0000000000000000 .note.GNU-stack

0000000000000000 l d .eh_frame

0000000000000000 .eh_frame

0000000000000000 l d .comment

0000000000000000 .comment

0000000000000000 g F .text 0000000000000010 square
```

如您所见，所有函数（即 `square` 和 `main`）都已成为全局符号，正如第二列中的字母 `g` 所暗示的那样，尽管没有以某种特殊方式标记。这意味着所有函数都像汇编语言中用 `global` 关键字标记的标签一样——换句话说，对其他模块可见。

位于 `main_square.c` 中的 `square` 函数原型被归入未定义部分。

```
0000000000000000 *UND* 0000000000000000 square
```

GCC 为您提供了访问整个编译器工具链的权限，这意味着它不仅翻译文件，还使用适当的参数调用链接器。它还将文件与标准 C 库链接起来。

链接后，由于标准库和实用符号（例如 `.gnu.version`）的存在，符号表变得更加丰富。

■ 问题 188 使用 `gcc -o main main_square.o square.o` 行编译 `main` 文件。使用 `objdump -t main` 研究其目标表。关于函数 `main` 和 `square`，你能得出什么结论？

## 10.2.2 其他文件中的数据

如果存在一个定义在其他 `.c` 文件中且我们想要引用的全局变量，它应该被声明，最好（但不是必须）使用 `extern` 关键字。您不应该初始化 `extern` 变量；否则，编译器会发出警告。

清单 10-15 和清单 10-16 展示了从另一个文件使用全局变量的第一个示例。

清单 10-15. square_ext.c

```
extern int z;

int square( int x ) { return x * x + z; }
```

第 10 章 ■ 代码结构

清单 10-16. main_ext.c

```
int z = 0;

int square( int x );

int main(void) {

printf( "%d\n", square( 5 ) );

return 0;

}
```

C 标准将 `extern` 关键字标记为可选的。我们建议您永远不要省略 `extern` 关键字，以便您可以轻松区分您究竟想在哪个文件中创建变量。

然而，如果您确实省略了 `extern` 关键字，当没有提供初始化时，编译器如何区分变量定义和声明？考虑到文件是分开编译的，这一点尤其有趣。

为了研究这个问题，我们将使用 `nm` 工具查看目标文件的符号表。

我们编写文件 `main.c` 和 `other.c`，然后使用 `-c` 标志将它们编译成 `.o` 文件，然后链接它们。清单 10-17 显示了命令序列。

清单 10-17. glob_build

```
> gcc -c -std=c89 -pedantic -Wall -o main.o main.c

> gcc -c -std=c89 -pedantic -Wall -o other.o other.c

> gcc -o main main.o other.o
```

有一个名为 `x` 的全局变量。它在 `main.c` 中没有被赋值，但在 `other.c` 中被初始化了。

使用 `nm` 我们可以快速查看符号表，如清单 10-18 所示。我们有意缩短了主可执行文件的表格，以避免用服务符号使列表变得混乱。

清单 10-18. glob_nm

```
> nm main.o

0000000000000000 T main

U printf

0000000000000004 C x

> nm other.o

0000000000000000 D x

> nm main

0000000000400526 T main

U printf@@GLIBC_2.2.5

0000000000601038 D x
```

正如我们所见，在 `main.o` 中，对应于变量 `int x` 的符号 `x` 被标记为标志 `C`（全局公共），而在另一个目标文件 `main.o` 中，它被标记为 `D`（全局数据）。可以有任意多个类似的全局公共符号，在生成的可执行文件中，它们都将被合并为一个。

但是，您不能在同一个源文件中多次声明同一个符号；您最多只能有一个声明和一个定义。

第 10 章 ■ 代码结构

## 10.2.3 头文件

所以，我们现在知道如何将代码拆分为多个文件了。每个使用外部定义的文件都应该在实际使用之前编写其声明。然而，当文件数量增长时，维护一致性变得困难。一种常见的做法是使用头文件来简化维护。

假设有两个文件：`main_printer.c` 和 `printer.c`。清单 10-19 和 10-20 展示了它们。

清单 10-19. main_printer.c

```
void print_one(void);

void print_two(void);

int main(void) {

print_one();

print_two();

return 0;

}
```

清单 10-20. printer.c

```
#include <stdio.h>

void print_one(void) {
```

# 第10章 代码结构

## 10.3 标准库

`puts( "One" );`

}

void print_two(void) {

puts( "Two" );

}

这是现实世界中的场景。为了在某个文件 `other.c` 中使用 `printer.c` 文件中的函数，您必须在 `other.c` 的开头写下 `printer.c` 中定义的函数的原型。要在第三个文件中使用它们，您也必须在第三个文件中写下它们的原型。那么，既然我们可以创建一个单独的文件，只包含函数和全局变量的声明（而不是定义），然后借助预处理器将其包含进来，为什么还要手动操作呢？

我们将修改这个示例，引入一个新的头文件 `printer.h`，其中包含来自 `printer.c` 的所有声明。清单 10-21 展示了这个头文件。

***清单 10-21.*** `printer.h`

```c
void print_one( void );

void print_two( void );
```

现在，每当您想使用 `printer.c` 中定义的函数时，只需将以下行放在当前代码文件的开头：

```c
#include "printer.h"
```

预处理器会用 `printer.h` 的内容替换这一行。清单 10-22 展示了新的主文件。

***清单 10-22.*** `main_printer_new.c`

```c
#include "printer.h"

int main(void) {

print_one();

print_two();

return 0;

}
```

■ **注意** 头文件本身不会被编译。编译器只将它们视为 `.c` 文件的一部分。

这种机制看起来类似于 Java 或 C# 等语言中的模块或库导入，但其本质却截然不同。因此，说 `#include "some.h"` 这一行意味着“导入一个名为 some 的库”是非常错误的。包含一个文本文件并不是导入一个库！正如我们所知，静态库本质上与编译 `.c` 文件产生的目标文件相同。因此，对于一个示例文件 `f.c`，其流程如下：

• `f.c` 的编译开始。

• 预处理器遇到 `#include` 指令，并“原样”包含相应的 `.h` 文件。

• 每个 `.h` 文件包含函数原型，这些原型将在代码翻译后成为符号表中的条目。

• 对于每个这样的类似导入的条目，链接器将在其输入的所有目标文件中搜索一个已定义的符号（在`.data, .bss`或`.text`段中）。它会在某个地方找到这样的符号，并将该导入条目与之链接。

这个符号可能在 C 标准库中找到。

但是等等，我们是否将标准库作为输入提供给了链接器？我们将在下一节讨论这个问题。

## 10.4 预处理器

我们已经使用过与标准库部分对应的头文件，例如 `stdio.h`。它们包含的不是标准函数本身，而是它们的原型。您不必相信这一点，因为您可以自己验证。

为此，创建一个仅包含一行 `#include <stdio.h>` 的文件 `p.c`。然后在其上启动 `GCC`，提供 `-E` 标志以在预处理后停止并将结果输出到 `stdout`。使用 `grep` 工具搜索 `printf` 的出现，您将找到它的原型，如清单 10-23 所示。

***清单 10-23.*** `printf_check_header`

```bash
> cat p.c
#include <stdio.h>

> gcc -E -pedantic -ansi p.c | grep " printf"
extern int printf (const char *__restrict__format, ...);
```

我们暂时不讨论 `restrict` 关键字，就假装它不存在。包含在我们测试文件 `p.c` 中的文件 `stdio.h` 显然包含了 `printf` 的函数原型（注意行尾的分号！），该原型没有函数体。最后一个参数位置的三个点表示参数数量可变。这个特性将在[第 14 章](http://dx.doi.org/10.1007/978-1-4842-2403-8_14)中讨论。对于您通过包含 `stdio.h` 而获得访问权限的任何函数，都可以进行相同的实验。

`GCC` 是一种通用接口：您可以使用它单独编译文件而不进行链接（`-c` 标志），您可以在多个文件上执行包括链接在内的整个编译周期，但您也可以通过向 `GCC` 提供 `.o` 文件作为输入来间接调用链接器：

```bash
gcc -o executable_file obj1.o obj2.o ...
```

执行链接时，`GCC` 不仅仅是盲目地调用 `ld`。它还会为其提供正确版本的 C 库或多个库。可以使用 `-l` 标志指定额外的库。

在最常见的场景中，C 库由两部分组成：

• **静态部分**（通常称为 `crt0` – C RunTime，零代表“最开始”）包含 `_start` 例程，该例程执行标准实用程序结构的初始化，这是此特定库实现所要求的。然后它调用 `main` 函数。在 Intel 64 架构中，命令行参数被传递到栈上。这意味着 `_start` 应该将 `argc` 和 `argv` 从栈复制到 `rdi` 和 `rsi`，以遵守函数调用约定。

如果您链接单个文件并在链接前后检查其符号表，您会看到相当多的新符号，这些符号源自 `crt0`，例如熟悉的 `_start`，它是真正的入口点。

• **动态部分**，包含函数和全局变量本身。由于这些被绝大多数正在运行的应用程序使用，因此不复制它而是在它们之间共享是明智的，这样可以实现整体更小的内存消耗和更好的局部性。我们将通过在编译后的示例文件 `main_ldd.c` 上使用 `ldd` 工具来证明它的存在，该文件如清单 10-24 所示。它将帮助我们定位标准 C 库。清单 10-25 显示了 `ldd` 的输出。

***清单 10-24.*** `main_ldd.c`

```c
#include <stdio.h>

int main( void )
{

printf("Hello World!\n");

return 0;

}
```

***清单 10-25.*** `ldd_locating_libc`

```bash
> gcc main.c -o main

> ldd main
linux-vdso.so.1 (0x00007fff4e7fc000)

libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f2b7f6bf000)

/lib64/ld-linux-x86-64.so.2 (0x00007f2b7fa76000)
```

这个文件链接了三个动态库。

1.  `ld-linux` 本身就是动态库加载器，它负责搜索和加载可执行文件所需的所有动态库。

2.  `vdso`，代表“虚拟动态共享对象”，是一个小的实用程序库，C 标准库在某些情况下使用它来加速与内核的通信。

3.  最后，`libc` 本身，包含了标准函数的可执行代码。

然后，由于标准库只是另一个 ELF 文件，我们将启动 `readelf` 来打印其符号表，并亲自查看 `printf` 条目。清单 10-26 显示了结果。第一个条目确实是我们正在使用的 `printf`；`@@` 后面的标签标记了符号版本，用于提供同一函数的不同版本。使用旧函数版本的旧软件将继续使用它们，而新软件可以切换到编写得更好、更新的变体，而不会破坏兼容性。

***清单 10-26.*** `printf_lib_entry`

```bash
> readelf -s /lib/x86_64-linux-gnu/libc.so.6 | grep " printf"
596: 0000000000050d50 161 FUNC GLOBAL DEFAULT 12

printf@@GLIBC_2.2.5

1482: 0000000000050ca0 31 FUNC GLOBAL DEFAULT 12

printf_size_info@@GLIBC_2.2.5

1890: 0000000000050480 2070 FUNC GLOBAL DEFAULT 12

printf_size@@GLIBC_2.2.5
```

■ **问题 189** 尝试使用 `nm` 工具而不是 `readelf` 来查找相同的符号。

除了使用 `#define` 定义全局常量外，预处理器还被用作解决多重包含问题的变通方法。首先，我们将简要回顾相关的预处理器特性。

`#define` 指令用于以下典型形式：

• `#define FLAG` 意味着预处理器符号 `FLAG` 已定义，但其值为空字符串（或者，您可以说它没有值）。这个符号在替换中基本没用，但我们可以检查一个定义是否存在，并基于它包含一些代码。

• `#define MY_CONST 42` 是一种熟悉的定义全局常量的方式。每当 `MY_CONST` 在程序文本中出现时，它都会被替换为 `42`。

# 第 10 章 代码结构

`#define MAX(a, b) ((a)>(b))?(a):(b)` 是一个带参数的宏替换。一行代码 `int x = MAX(4+3, 9)` 随后将被替换为：`int x = ((4+3)>(9))?(4+3):(9)`。

## 宏参数用括号括起来
请注意，宏体中的所有参数都应该用括号括起来。这确保了作为参数传递给宏的复杂表达式能被正确解析。

想象一个简单的宏 `SQ`。
```
#define SQ(x) x*x
```
一行代码 `int z = SQ(4+3)` 随后将被替换为
```
int z = 4 + 3 * 4 + 3
```
由于乘法的优先级高于加法，这将被解析为 `4 + (3*4) + 3`，这并非我们想要形成的表达式。

如果您希望定义额外的预处理器符号，您也可以在启动 `gcc` 时使用 `-D` 键来提供它们。例如，您不必编写 `#define SYM VALUE`，而是可以启动 `gcc -DSYM=VALUE`，或者对于简单的 `#define SYM`，使用 `gcc -DSYM`。

最后，我们需要一个宏条件：`#ifdef`。这个指令允许我们根据一个符号是否被定义，来包含或排除预处理文件中的某个文本片段。

如果 `SYMBOL` 被定义，您可以包含 `#ifdef SYMBOL` 和 `#endif` 之间的行，如清单 10-27 所示。

清单 10-27. `ifdef_ex.c`
```
#ifdef SYMBOL

/*code*/

#endif
```

如果 `SYMBOL` 被定义，您可以包含 `#ifdef SYMBOL` 和 `#endif` 之间的行，或者包含其他代码，如清单 10-28 所示。

清单 10-28. `ifdef_else_ex.c`
```
#ifdef SYMBOL

/*code*/

#else

/*other code*/

#endif
```

您也可以声明某些代码仅当某个符号未被定义时才被包含，如清单 10-29 所示。

清单 10-29. `ifndef_ex.c`
```
#ifndef MYFLAG

/*code*/

#else

/*other code*/

#endif
```

### 10.4.1 包含守卫
一个文件对于任何给定的符号最多可以包含一个声明和一个定义。虽然您不会编写重复的声明，但您很可能会使用头文件，而这些头文件可能包含其他头文件，依此类推。要知道当前文件中将存在哪些声明并不容易：您必须浏览每个头文件，以及它们包含的每个头文件，等等。

例如，有三个文件：`a.h`、`b.h` 和 `main.c`，如清单 10-30 所示。

清单 10-30. `inc_guard_motivation.c`
```
/* a.h */

void a(void);

/* b.h */

#include "a.h"

void b(void);

/* main.c */

#include "a.h"

#include "b.h"
```

预处理后的 `main.c` 文件会是什么样子？我们将启动 `gcc -E main.c`。清单 10-31 显示了结果。

清单 10-31. `multiple_inner_includes.c`