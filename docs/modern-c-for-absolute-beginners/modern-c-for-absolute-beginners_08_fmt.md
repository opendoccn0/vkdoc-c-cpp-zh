# 7. 语句

本章将一般性地解释语句——以分号（`;`）结尾的表达式，以及语言本身内置的语句。

## 7.1 引言

什么是`语句`？语句是以分号符号（`;`）结尾的表达式。例如，`x + y`是一个`表达式`，但`x + y;`是一个`语句`。让我们列出一些我们已经使用过的简单语句：

- `int x;` – 包含声明的语句
- `int x = 123;` – 包含初始化的语句
- `x = 123;` – 简单的赋值语句
- `z = x + y;` – 包含多个表达式的语句
- `x++;` – 包含后缀自增表达式的语句
- `printf("Hello World!");` – 函数调用语句

除了最后一条语句外，每条语句都称为`表达式语句`，因为它们仅由`表达式`组成。最后一条语句是`函数调用语句`。我们常说语句是`执行`的，而表达式是`求值`的。

让我们编写一个简单的源代码示例来解释这些术语：

```c
#include <stdio.h>
int main(void)
{
    int x = 123;
    int y = 456;
    int z = x + y;
    printf("结果是: %d\n", z);
}
```

*输出：*

```
结果是: 579
```

在此示例中，函数`main()`内部的语句按`顺序`一条接一条地执行。函数体内用`{ }`标记的语句也称为`复合语句`。整个块通常被称为`语句块`或代码块。

注意：在标记代码块结束的右花括号`}`后面没有分号。

现在，术语问题已经解决，让我们来学习`内置`语句。这些语句是C编程语言本身的一部分。它们具有保留名称和特殊语法，可以分为以下几类：

选择语句（条件语句）：
- `if`语句
- `if-else`语句
- `switch`语句

迭代语句或循环：
- `for`语句
- `while`语句
- `do-while`语句

## 7.2 选择语句

选择语句根据某个表达式（条件）来执行其他语句。如果该表达式的计算结果不是`0`，则继续执行其他语句。这里，我们将解释以下选择语句：
- `if`语句
- `if-else`语句
- `switch`语句

### 7.2.1 if

`if`语句的语法如下：

```
if (some_condition)
    some_statement;
```

`if`语句首先检查一个表达式（条件）。条件由圆括号`()`括起来。如果该条件（表达式）计算结果为真（任何非`0`的值），则执行指定的语句。如果条件为假（条件计算结果为`0`），则不执行该语句。

以下示例使用`if`语句执行单个`printf`语句：

```c
#include <stdio.h>
int main(void)
{
    int x = 123;
    if (x < 150)
        printf("The x is less than 150.\n");
}
```

`if`语句首先检查条件。在我们的例子中，它检查`x`是否小于某个任意数字`150`。如果是，则条件为真，并执行`printf`语句。如果条件为假，则不会执行`printf`调用。

`if`语句也可以执行用花括号`{}`标记的语句块/多条语句。语法如下：

```
if (some_condition)
{
    some_statement_1;
    some_statement_2;
    some_statement_3;
    // ...
}
```

一个使用`if`语句执行语句块的示例：

```c
#include <stdio.h>
int main(void)
{
    int x = 123;
    if (x < 150)
    {
        printf("The x is less than 150.\n");
        printf("This is a second statement.\n");
    }
}
```

*输出：*

```
The x is less than 150.
This is a second statement.
```

`if`语句是逻辑运算符`&&`和`||`的完美使用场景，这些运算符可以作为条件表达式的一部分出现。一个使用逻辑与运算符`&&`的示例：

```c
#include <stdio.h>
int main(void)
{
    int x = 123;
    int y = 456;
    if (x < 150 && y > 150)
    {
        printf("The condition is true.\n");
    }
}
```

*输出：*

```
The condition is true.
```

这个`if`语句中的条件表明：如果同时满足*x小于150*且*y大于150*，则整个条件为真，并执行`printf`语句。现在让我们编写一个类似的示例，但使用逻辑或运算符`||`：

```c
#include <stdio.h>
int main(void)
{
    int x = 123;
    int y = 456;
    if (x < 150 || y > 150)
    {
        printf("The condition is true.\n");
    }
}
```

*输出：*

```
The condition is true.
```

这个条件检查是否x小于150或y大于150。如果其中任一条件为真，则整个表达式为真，并在代码块内调用/执行`printf`函数。

要在`if`语句条件中使用否定运算符`!`，我们可以这样写：

```c
#include <stdio.h>
int main(void)
{
    int x = 0;
    if (!x)
    {
        printf("The condition is true.\n");
    }
}
```

*输出：*

```
The condition is true.
```

在这个例子中，否定运算符`!`对`x`的值取反。由于`x`是`0`，否定运算符将其变为`1`，代表`true`，使得整个`!x`表达式为`true`。现在条件为`true`，`if`语句执行包含我们`printf`函数的代码块。

注意：在`if`和其他条件语句中，始终使用`{}`标记的代码块是一种良好的实践，即使代码块中只包含一条语句也是如此。这是出于可读性的考虑。

### 7.2.2 if-else

除了`if`语句，还有`if-else`变体。`if-else`语句的语法如下：

```
if (some_condition)
    some_statement_1;
else
    some_statement_2;
```

`if-else`语句检查条件值，如果条件为真，则执行`some_statement1`。如果条件为假，则执行`else`关键字后面的`some_statement_2`。示例：

```c
#include <stdio.h>
int main(void)
{
    int x = 123;
    if (x < 150)
        printf("The condition is true. X is less than 150.\n");
    else
        printf("The condition is false. X is not less than 150.\n");
}
```

*输出：*

```
The condition is true. X is less than 150.
```

这个示例使用一个简单的条件来检查`x`是否小于某个任意数字`150`。如果条件为真，则执行第一个`printf`函数。否则，当`x`不小于`150`时（条件为假），执行第二个`printf`语句。

要在`if`或`else`部分中执行多条语句，我们用代码块`{}`将语句括起来：

```c
#include <stdio.h>
int main(void)
{
    int x = 123;
    if (x < 150)
    {
        printf("The condition is true. X is less than 150.\n");
        printf("This is the second statement in the if-block.\n");
    }
    else
    {
        printf("The condition is false. X is not less than 150.\n");
        printf("This is the second statement in the else-block.\n");
    }
}
```

*输出：*

```
The condition is true. X is less than 150.
This is the second statement in the if-block.
```

如前所述，在执行条件语句中的语句时，使用代码块`{}`是一种良好的实践，即使只有一条语句需要执行也是如此。

# 第7章 控制语句

## 7.2 分支语句

### 7.2.1 if 语句示例

```c
#include <stdio.h>
int main(void)
{
    int x = 123;
    if (x < 150)
    {
        printf("The condition is true. X is less than 150.\n");
    }
    else
    {
        printf("The condition is false. X is not less than 150.\n");
    }
}
```

*输出：*

```
The condition is true. X is less than 150.
```

### 7.2.3 switch

`switch` 语句根据整型表达式的值来执行代码。其语法如下：

```c
switch (expression)
{
case value_1:
    statements;
    break;
case value_2:
    statements;
    break;
case value_3:
    statements;
    break;
default:
    statement;
    break;
}
```

上述代码是一个 `switch` 语句的蓝图。让我们将前面冗长的语法分解成伪代码片段，并逐一分析 `switch` 语句的结构。

`switch` 语句会计算括号内表达式的值，其后是用 `{}` 标记的 `switch` 语句体。括号内的表达式必须是 `char`、`int`、`signed`、`unsigned` 或 `enum` 类型（我们将在本书后面介绍枚举）。到目前为止，它看起来像这样：

```c
switch (expression)
{
}
```

`switch` 语句体可以包含一个或多个 `case` 标签。每个 `case` 标签都有一个*常量表达式*，其类型为 `char`、`int`、`signed`、`unsigned` 或 `enum`，后跟一个冒号（`:`）。现在 `switch` 语句看起来像这样：

```c
switch (expression)
{
case value_1:
case value_2:
case value_3:
}
```

如果 `case:` 标签内的常量表达式的值与表达式的值匹配，则执行该 `case` 标签内的语句。该语句后需要跟一个 `break;` 语句。`break` 或 `return` 语句会退出 `switch` 语句。如果我们省略 `break;` 语句，代码将会“穿透”，这意味着下一个 `case` 标签中的代码也会被执行。现在，我们的 `switch` 语句看起来像这样：

```c
switch (expression)
{
case value_1:
    some_statement;
    break;
case value_2:
    some_statement;
    break;
case value_3:
    some_statement;
    break;
}
```

最后，还有一个 `default:` 标签。如果没有一个 `case` 标签的值与表达式的值匹配，则执行 `default:` 标签内的语句。在 `default` 标签中也放置一个 `break` 语句是一个好习惯。我们完整的伪代码 `switch` 语句现在看起来像这样：

```c
switch (expression)
{
case value_1:
    statements;
    break;
case value_2:
    statements;
    break;
default:
    statement;
    break;
}
```

现在，我们准备编写一个使用 `switch` 语句的完整源代码示例：

```c
#include <stdio.h>
int main(void)
{
    int x = 123;
    switch (x)
    {
    case 100:
        printf("The value of x is 100.\n");
        break;
    case 123:
        printf("The value of x is 123.\n");
        break;
    case 456:
        printf("The value of x is 456.\n");
        break;
    default:
        printf("None of the above values matches the value of x.\n");
        break;
    }
}
```

*输出：*

```
The value of x is 123.
```

此示例将整型变量 `x` 初始化为 `123`。然后，它使用 `switch` 语句检查 `x` 的值是否等于 `100`、`123` 或 `456`。由于第二个 `case` 标签确实检查了值 `123`，因此执行该标签中的 `printf` 语句。

现在让我们编写一个使用 `char` 类型的示例：

```c
#include <stdio.h>
int main(void)
{
    char c = 'a';
    switch (c)
    {
    case 'a':
        printf("The value of c is 'a'.\n");
        break;
    case 'b':
        printf("The value of c is 'b'.\n");
        break;
    case 'c':
        printf("The value of c is 'c'.\n");
        break;
    default:
        printf("None of the above values matches the value of c.\n");
        break;
    }
}
```

*输出：*

```
The value of c is 'a'.
```

我们将一个 `char` 变量初始化为 `'a'`。`switch` 语句检查匹配的值，并执行相应 `case` 标签中的代码。我们现在使用的是 `char` 类型。这意味着 `case` 标签中的常量表达式现在可以使用用单引号 `''` 标记的*字符常量*。在这里，第一个 `case` 标签内的值与变量 `c` 的值匹配，因此执行该标签内的语句。

当我们想要检查多个值并据此执行相应操作时，我们使用 `switch` 语句。`switch` 语句相当于拥有多个 `if` 分支。

## 7.3 迭代语句

迭代语句允许我们多次/重复地执行其他语句。这些语句也称为*循环*。C 语言中有三种不同的循环：

*   `while` 循环

*   `do-while` 循环

*   `for` 循环

### 7.3.1 while

`while` 语句的语法如下：

```c
while(some_expression)
{
    some_statements;
}
```

当括号内的表达式为真/不等于 0 时，`while` 语句会执行一条或多条语句。一个简单的示例，打印一条消息`五`次：

```c
#include <stdio.h>
int main(void)
{
    int mycounter = 0;
    while (mycounter < 5)
    {
        printf("Hello World from a while loop.\n");
        mycounter++;
    }
}
```

解释：我们将一个表示计数器的变量初始化为 `0`。`while` 语句计算括号内的表达式 `mycounter < 5`。如果该表达式为真/非 0，则 `while` 循环执行 `while` 循环体内的代码。此过程重复，直到 `mycounter < 5` 变为假/0。在此示例中，`while` 循环体内有两条语句。第一条语句打印一条简单的消息，第二条语句 `mycounter++;` 将计数器加一。在某个时刻，`mycounter` 将获得值 5，导致条件 `mycounter < 5` 变为 0，`while` 语句结束。通常，`while` 循环可能执行 0 次或更多次，因为其条件在开头。

### 7.3.2 do-while

`do-while` 语句的语法如下：

```c
do
{
    some_statements;
} while (some_expression);
```

`do-while` 循环在条件/表达式为真/非 0 时，持续执行语句。换句话说，它重复执行一个代码块，直到条件变为 0/假。`do-while` 语句保证其体内的语句*至少执行一次*。这是因为条件位于末尾，在 `do-while` 代码块之后。让我们编写一个使用 `do-while` 循环显示五次消息的示例：

```c
#include <stdio.h>
int main(void)
{
    int mycounter = 0;
    do
    {
        printf("Hello World from a do-while loop.\n");
        mycounter++;
    } while (mycounter < 5);
}
```

解释：该示例将整型变量初始化为 0。然后 `do-while` 代码块执行 `printf` 和 `mycounter++` 语句。接着检查条件 `mycounter < 5`。如果条件计算结果为非 0，则再次执行代码块内的代码。一旦 `mycounter` 达到值 5，条件 `mycounter < 5` 计算结果为 0，`do-while` 循环退出。

### 7.3.3 for

`for`循环的基本结构如下：

```c
for (初始化; 条件; 迭代;)
{
    // 循环体
}
```

只要`条件`为真，`for`循环就会重复执行其循环体中的语句。除了条件之外，`for`循环还包含`初始化`和`迭代`部分。

`for`循环在初始化部分初始化一个计数器变量，检查条件，执行循环体，然后在迭代部分递增或递减计数器。只要条件为真，循环就会继续执行循环体中的语句。

简而言之，`for`循环就像一个`while`循环，但它有自己的`计数器`、一个`条件`和一个`迭代`部分。让我们编写一个示例，打印五次消息：

```
#include 
int main(void)
{
for (int i = 0; i < 5; i++)
{
printf("Hello World from a for loop.\n");
}
}
```

解释：在`for`循环部分，我们声明了一个名为`i`的整数变量并将其初始化为0。这个变量将作为我们的计数器，并且这个表达式只计算一次。接下来，计算条件`i < 5`。如果计算结果为真/非0，则执行`for`循环体中的语句。然后，在`i++;`部分将`i`变量递增1。现在，整个过程（除了初始化部分）重复进行。当`i`达到5时，条件`i < 5`计算结果为0，`for`循环退出。

要执行循环体十次，我们将条件重写为`i < 10,`等等。计数器也可以在迭代部分使用前缀变体：

```
#include 
int main(void)
{
for (int i = 0; i < 5; ++i)
{
printf("Hello World from a for loop.\n");
}
}
```

要打印出计数器的值，我们编写：

```
#include 
int main(void)
{
for (int i = 0; i < 5; i++)
{
printf("Counter value: %d\n", i);
}
}
```

计数器变量`i`的类型也可以是`size_t`（代表无符号整数类型）、`unsigned`等类似类型。

计数器本身不必从0开始，它可以从任何数字开始。按照惯例，它从0开始。`for`循环通常用于打印数组元素，这些元素本身也是从0开始索引的。当我们学习`数组`和`数组索引`时，我们将更详细地介绍这一点。

简而言之，`for`循环是一种方便的方式，可以在访问索引/计数器的同时，重复执行给定（固定）次数的语句。一个例子是遍历数组元素。我们将在后续章节中讨论这个主题。