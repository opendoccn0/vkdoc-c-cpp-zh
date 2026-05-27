# 3. 用 C 编程语言实现算法

算法通常旨在实现为计算机程序。编程语言提供了一组原始的标准运算符和规则。在本章中，我们将使用这些元素来编写 C 语言程序。

C 语言诞生于贝尔实验室。`C` 是一种用于开发应用程序的有用语言，它允许我们将算法转换为程序并定义函数。它在教学上很有意义，因为它是一种仍在使用的语言，并且拥有许多开发环境（例如，我们将使用 `Dev-C++`，你可以免费下载）。`C` 语言也易于学习，并能生成高效的程序。最后，`C` 语言的语法与其他重要的语言（由其衍生而来）相似，例如 `C++`、`Java` 和 `JavaScript`。

`C` 源文件的扩展名为 `.c`。一旦文件被编译，就会生成一个与源文件同名的可执行文件。

源程序通常有一个包含库/文件定义（由标签 `#include` 引入）和所用变量的部分，以及一个包含代码的部分（由标签 `main()` 引入）。为了便于阅读程序，你应该对你编写的程序进行缩进，如下例所示，其中有三个层级（在此例中，由花括号标识）：

```
第一层级{
缩进 ➔ 第二层级{
缩进 ➔ 第三层级{
} 第三层级的闭合花括号
} 第二层级的闭合花括号
} 第一层级的闭合花括号
```

在下一节中，我们将分析用于开发本章程序的基本命令。

## C 代码基础

我们的程序将始终以命令 `#include <stdio.h>` 开头，这是一个预处理命令，告诉 `C` 编译器在编译前包含 `stdio.h` 文件。程序执行开始的主函数由命令 `main()`（或 `int main()`）指示。

```
main(){
/*
我们的程序
*/
}
```

花括号用于打开和闭合一组代码行。

`/*...*/` 中的行是程序中的注释。注释对于解释程序很重要，并且在创建可执行文件时会被编译器忽略。

变量是计算机内存中用于存储数据的位置，由一个称为 `标识符` 的唯一名称指示。

为标识符选择一个有意义且易于理解和操作的名称非常重要！

常量是在程序执行期间不能更改的特定实体（也由 `标识符` 指示）。

最后，还有关键字，它们是编程中使用的保留字（例如 `int`、`void`、`main` 等）。常见的开发环境可以帮助你识别关键字并编写良好的代码。

### 基本/原始类型

基本或原始类型是用于指定变量以存储数据值的简单数据类型。它们包括以下内容：

*   整数类型

*   浮点类型

*   字符类型

### 派生类型

派生类型是复杂的数据类型，通常由原始类型构建而成。它们包括以下内容：

*   数组

*   指针

*   结构体

#### 数组

此数据结构用于在单个变量中存储多个相同类型的值。声明数组的语法如下：

```
int exampleOfArrayOfInteger[100]; /* 此语句声明了一个整数数组 */
char exampleOfArrayOfChar[100]; /* 此语句声明了一个字符数组 */
```

#### 指针

指针用于访问内存并操作变量的地址，因此如果 `var` 是一个变量，那么 `&var` 就是其在内存中的地址。指针变量是一种特殊类型的变量，它保存的是内存地址而不是数据。它通过解引用运算符（`*`）来定义，如下例所示：

```
FILE *fil;  /* fil 是一个 FILE 类型的指针变量 */
```

#### 结构体

结构体将不同类型的项组合成单一类型，如下例所示：

```
struct address{
char city[15];
int postal_code[5];
};
```

### `void` 类型

`void` 类型表示没有可用的/返回的值。

### 变量声明

声明变量的语法如下：

```
type variable_name;
```

以下是一些示例：

```
int a;
float b; double f;
char c;
```

### 布尔类型

布尔类型（一种存储 `true` 或 `false` 值的类型）并未被定义为原始类型。然而，它可能是决策块中使用的重要数据类型，因此我们将简单地使用命令 `typedef` 来定义一个新类型。语法如下：

```
typedef int bool; /* 定义 bool 类型 */
#define true 1 /* true 为 1 */
#define false 0 /* false 为 0 */
```

### 算术运算符

运算符指定要对变量和常量执行的操作。以下是常见的数学运算：

*   加法或一元加（`+`）

*   减法或一元减（`-`）

*   乘法（`*`）

*   除法（`/`）

*   取模除法（`%`）

### 关系运算符

以下是关系运算符：

*   大于（`>`）：25 `>` 16 为 `TRUE`

*   小于（`<`）：40 `<` 50 为 `TRUE`

*   大于或等于（`>=`）：55 `>=` 55 为 `TRUE`

*   小于或等于（`<=`）：33 `<=` 44 为 `TRUE`

*   等于（`==`）：100 `==` 100 为 `TRUE`；7 `==` 8 为 `FALSE`

*   不等于（`!=`）：7 `!=` 8 为 `TRUE`；100 `!=` 100 为 `FALSE`

*   与（`&&`）

*   或（`| |`）

*   非（`!`）

### 函数

函数是用于执行操作的代码块。它们通常在程序中被多次调用，但只定义一次。即使函数在程序中只被调用一次，它们也用于组织代码。

函数有一个声明，提供结构信息，例如返回值（函数返回的值，由函数声明开头的数据类型定义）或输入参数（在括号内传递给函数的输入变量）。

函数的代码可以位于程序的开头（在调用它的主程序之前）或程序的末尾。在后一种情况下，需要一个原型（提供结构信息的函数蓝图），因为主程序必须知道函数的存在。以下是声明原型的语法：

```
int multipleOfAReadValue (int value);
/* 一个返回读取值倍数的函数 */
...
```

以下是创建函数的语法：

```
int multipleOfAReadValue (int value){
/*
代码
*/
}
```

示例：

```
float media (int a, int b)
{
return ((a+b)/2);
}
void swap (int *a, int *b)
{
int temp;
temp =a;
a=b;
b= temp;
}
```

### 库函数

`C` 语言中一个可用的函数（在库 `stdio.h` 中）是 `printf(message)`，它在屏幕上显示来自程序的消息。另一个函数是 `scanf()`，它从标准输入读取数据。

在 `printf()` 内部，例如，有一个转换格式字符串 `%d`（用于整数）。如果此转换格式字符串与参数匹配，则值会正确显示。

以下是 `printf()` 的转换说明符：

*   `%c`：字符

*   `%s`：字符串

*   `%d` 或 `%i`：十进制整数

*   `%f`：十进制记数法中的浮点数

*   `%u`：无符号十进制整数

*   `%o`：八进制整数

*   `%x`：十六进制整数，使用小写字母

*   `%X`：十六进制整数，使用大写字母

### 语句

序列或语句表示一条以分号结尾的指令，或由两个大括号 `{` 和 `}` 分隔的指令序列。

```
{
指令 1;
指令 2;
指令 3;
}
```

`if` 语句测试某些条件（测试结果可以是 `true` 或 `false`）。如果计算的表达式为真，则执行 *指令 1*（或执行大括号中的指令序列）。如果计算的表达式为假，并且存在由 `else` 部分标识的替代指令集（在本例中为 *指令 2*），则执行 *指令 2*（或指令序列）。该结构具有以下语法：

```
if (条件检查)
指令 1;
else /* 替代指令 */
指令 2;
```

`switch` 语句测试一个变量的值，并根据测试结果将执行分派到不同的代码块。计算的表达式与每个 `case` 的值进行比较。如果某个 `case` 与 `expression` 的值匹配，则执行该 `case` 块中的指令（例如，如果 `expression` 匹配 `value1`，则执行 *1-instructions*）。`break` 关键字跳出 `case` 块；否则，`switch` 语句会继续针对剩余的测试检查该值，这通常不是我们想要的。最后，`default` 关键字标识一个 `case` 块，该块定义了一组指令，当没有 `case` 匹配时执行这些指令。你可以看到，缺少 `break` 语句会导致 `default` 代码以及相应的 `case` 语句都被执行。该结构具有以下语法：

```
switch( expression )
{
case value1:
1-instructions;
break;
...
case valueN:
N-instructions;
break;
default:
default-instructions;
break;
}
```

**循环**可以执行由两个大括号`{`和`}`分隔的指令序列，只要达到由关键字`while`标识的指定*条件检查*。表达式可以在循环开始时或循环结束时计算。请注意，在第一种情况（`while`循环）中，指定的*条件*在执行指令之前进行检查，而在第二种情况（`do-while`循环）中，*条件*在执行指令之后进行检查，因此它至少会运行一次。

*   `while`循环语法，在第2章中表示为`while`循环，如下所示：

```
while (条件检查)
{
指令 1;
指令 2;
指令 3;
}
```

*   `do-while`循环语法，在第2章中表示为`repeat`循环，如下所示：

```
do
{
指令 1;
指令 2;
指令 3;
}
while (条件检查)
```

*   `for`循环用于当确切知道循环中的指令块将被执行多少次时。在这种情况下，使用一个巧妙的表达式，其特点是在块指令之前执行一次的*初始语句*，一个定义为在计算结果为真时退出循环的*条件检查*，以及在指令块执行后执行的*增量*。

```
for (初始化
语句; 条件检查; 增量)
{
指令 1;
指令 2;
指令 3;
}
```

## Dev-C++ 环境

你可以从[`https://sourceforge.net/projects/orwelldevcpp/`](https://sourceforge.net/projects/orwelldevcpp/)免费下载`Dev-C++`环境，它兼容不同的C语言标准。然后你可以启动可执行文件。它是一个简单的集成开发环境（`IDE`），你可以用它来运行本书中包含的所有示例。

为了能够编译（和运行）示例，你只需要选择文件 ➤ 新建 ➤ 源代码文件，如图3-1所示，然后插入C代码（你可以复制粘贴代码清单）。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig1_HTML.jpg](img/492269_1_En_3_Fig1_HTML.jpg)

图 3-1

`Dev-C++`环境，创建一个新文件

要运行示例，你需要点击“执行”按钮，然后点击“编译并运行”。在运行程序之前，你需要保存文件。默认扩展名是`.cpp`而不是`.c`，因此你必须更改扩展名才能以正确的方式保存文件。参见图3-2。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig2_HTML.jpg](img/492269_1_En_3_Fig2_HTML.jpg)

图 3-2

`Dev-C++`环境，编译并运行一个示例

## C 语言程序

在接下来的章节中，我们将开发第2章中解释的算法的程序。请记住始终使用可接受的缩进风格，以使你的代码更易于阅读。

### 三数之和

本示例重点介绍了C语言编程中的一些基本元素。

回顾一下算法的流程图可能会很有趣，如图3-3所示。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig3_HTML.png](img/492269_1_En_3_Fig3_HTML.png)

图 3-3

“三数之和”算法流程图

首先，需要读取一个输入值，如灰色形状的输入块所示。

我们需要读取三个整数，可以通过以下代码实现：

```c
printf("Enter number a: ");
scanf("%d", &a);
```

第一条命令在屏幕上打印一条消息，第二条命令从键盘读取输入值（在按下键盘上的回车键后）。它将值存储到由指针`&a`寻址的位置。输入格式由`%d`设定。

以下代码计算输入值的和：

```c
sum = a+b+c;
```

最后，以十进制格式显示总和。

```c
printf("Sum: %d",sum);
```

它显示的是值`Sum`（而不是像`scanf`函数那样的地址）。输出格式由`%d`设定。

在程序的开头，有`#include`命令，其中包含了函数`printf`和`scanf`的声明。

最后，需要注意的是，每行代码的末尾都有一个分号（;），用于表示该行的结束。

#### 源程序与程序输出

C代码如下所示：

```c
#include <stdio.h>
int a,b,c,sum;
main() {
printf("Enter number a: ");
scanf("%d",&a);
printf("Enter number b: ");
scanf("%d",&b);
printf("Enter number c: ");
scanf("%d",&c);
sum = a+b+c;
printf("Sum: %d",sum);
}
```

图3-4显示了程序输出。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig4_HTML.png](img/492269_1_En_3_Fig4_HTML.png)

图 3-4

“三数之和”的程序输出

### 循环中的 n 个数求和

在“循环中的*n*个数求和”算法中，可以突出显示循环结构。您可能想回顾一下该算法的流程图，如图第2章的2-8所示。

首先，需要读取`N`，即要读取的数值个数。

```c
printf("Enter how many number to add: ");
scanf("%d",&N);
```

以下代码将总和设置为0：

```c
sum = 0;
```

现在，可以研究下图中灰色输入块所示的三种循环结构。

#### while 循环

图3-5展示了`while`循环。虚线框内的块是循环中的操作。`while`命令以粗体文本标识，而`i`的初始化(`i=0`)和递增(`i++`)是循环的一部分，并在不同的代码行中设置，如下面的代码清单所示：

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig5_HTML.png](img/492269_1_En_3_Fig5_HTML.png)

图 3-5

“循环中的 n 个数求和”算法的 while 循环

```c
i=0;
while (i<N){
...
i++;
}
```

#### for 循环

`for`循环包含索引`i`的初始化、测试条件和索引递增，如图3-6所示。虚线框内的块是循环中的操作。`for`命令以三个灰色形状标识，并在单行代码中设置，如下面的代码清单所示：

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig6_HTML.png](img/492269_1_En_3_Fig6_HTML.png)

图 3-6

“循环中的 n 个数求和”算法的 for 循环

```c
for (i=0; i<N; i++){
...
}
```

#### do-while 循环

图3-7展示了`do-while`循环。虚线框内的块是循环中的操作。`do-while`命令以一个灰色形状标识，位于循环块的末尾，而`i`的初始化(`i=0`)和递增(`i++`)是循环的一部分，并在不同的代码行中设置，如下面的代码清单所示：

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig7_HTML.png](img/492269_1_En_3_Fig7_HTML.png)

图 3-7

“循环中的 n 个数求和”算法的 do-while 循环

```c
i=0;
do
{
...
i++;
} while (i<N);
```

##### while 循环的源程序

`while`循环的C代码（带有一些缩进）如下所示：

```c
#include <stdio.h>
int N;
int i;
int sum;
int number;
main() {
printf("Enter how many number to add: ");
scanf("%d",&N);
i=0;
while (i<N){
printf(" Enter number %d:",i+1);
scanf("%d", &number);
sum = sum + number;
i++;
}
printf("Sum: %d",sum);
}
```

##### for 循环的源程序

`for`循环的C代码（带有一些缩进）如下所示：

# 循环与数组的C语言实例

### 循环求和示例

```c
#include 
int N;
int i;
int sum;
int number;
main() {
    printf("Enter how many number to add: ");
    scanf("%d",&N);
    for (i=0;i<N;i++){
        printf(" Enter number %d:",i+1);
        scanf("%d", &number);
        sum = sum + number;
    }
    printf("Sum: %d",sum);
}
```

#### `do-while` 循环的源程序

`do-while` 循环的 C 代码（带有一些缩进）如下所示：

```c
#include 
int N;
int i;
int sum;
int number
main() {
    printf("Enter how many number to add: ");
    scanf("%d",&N);
    i=0;
    do{
        printf(" Enter number %d:",i+1);
        scanf("%d", &number);
        sum = sum + number;
        i++;
    } while (i<N);
    printf("Sum: %d",sum);
}
```

#### 程序输出

图 3-8 显示了程序输出，这三种循环的输出是相同的。

![程序输出示意图](img/492269_1_En_3_Fig8_HTML.png)

图 3-8 “循环中的 n 个数求和”的程序输出

请注意，基于索引 `i` 测试的 `while` 循环需要索引的递增（即 `i++`）。这避免了无限循环。尝试注释掉该命令，亲自看看错误吧！

### 在数组中存储数字

本示例创建了一个长度为 `N` 的数组并为其赋值。我们假设 `N` 是变量，但其最大值为 100！在这段代码中，我们将看到如何在 C 语言中创建数组。

首先，定义一个包含 100 个元素的数组。

```c
int arr[100];
```

然后，可以定义两种类型的循环来向数组中填充数字。

您可以使用 `while` 循环，如下所示：

```c
i=0;
while (i<N){
    printf(" Enter number in position %d:",i);
    scanf("%d", &arr[i]);
    i++;
}
```

您可以使用 `for` 循环，如下所示：

```c
for (i=0; i<N; i++){
    printf(" Enter number in position %d:",i);
    scanf("%d", &arr[i]);
}
```

请注意，在这种情况下，`for` 循环比 `while` 循环更简单。

#### 源程序与程序输出

C 代码如下所示：

```c
#include 
int N;
int i;
int arr[100];
main() {
    printf("Enter array length (max 100): ");
    scanf("%d",&N);
    i=0;
    while (i<N){
        printf(" Enter number in position %d:",i);
        scanf("%d", &arr[i]);
        i++;
    }
    /*
    //Alternative for loop
    for (i=0; i<N; i++){
        printf(" Enter number in position %d:",i);
        scanf("%d", &arr[i]);
    }
    */
    printf("Numbers of the array:");
    for(i=0;i<N;i++) {
        printf("%d;", arr[i]);
    }
}
```

图 3-9 显示了程序输出。

![程序输出示意图](img/492269_1_En_3_Fig9_HTML.png)

图 3-9 “在数组中存储数字”的程序输出

### 数组练习

在本练习中，元素存储在一个长度为 `N` 的数组中，并计算百分比和总和。

具体来说，结果元素按逆序打印。只需改变循环条件，从最后一个索引 (`N-1`) 开始，到第一个索引 (`0`) 结束，步长为 `-1`。

现在我们定义并使用浮点输入，如下所示：

*   `float arr[50], p, sum=0`

百分比以数学方式定义如下：

*   `arr[i]=(( arr[i]/100.0)*p);`

#### 源程序与程序输出

C 代码如下所示：

```c
#include 
int N, i;
float arr[50], p, sum=0;
main() {
    p=0;
    printf("Enter percentage : \n");
    scanf("%f",&p); //percentage of 50%
    printf("Enter array length(max 50):\n");
    scanf("%d", &N);
    for (i=0; i=0;i--) {
        printf("%f \n", arr[i]);
    }
    printf("Sum = %f", sum);
}
```

图 3-10 展示了程序输出。

![程序输出示意图](img/492269_1_En_3_Fig10_HTML.png)

图 3-10 “数组练习”的程序输出

### 将十进制数转换为二进制数

本示例将展示一个将十进制数转换为二进制数的算法解决方案。

首先，初始化数组，并将每个元素设置为 0。然后读取十进制输入并进行控制（`0<N<255`）。

最后，一个 `while` 循环将余数存入数组元素中（第一个余数存入 `v[0]`，第二个存入 `v[1]`，以此类推），并计算商（`N=N/2`）作为循环的新输入值（即新的被除数）。

当商等于 0（`N==0`）时，循环结束。

重新审视该算法是很有趣的，如图 3-11 所示。

![算法流程图](img/492269_1_En_3_Fig11_HTML.png)

图 3-11 “将十进制数转换为二进制数”算法的流程图

请注意，在此示例中，用于退出循环的条件基于对商的测试（以灰色形状标识），而使用索引 `i` 的递增是为了将余数存储在数组中（该数组表示二进制数）。

在该算法中，使用了两个数学函数（虚线框中的两个块）。

*   `mod` 函数，返回两个数相除后的余数：C 语言中的 `N%2`
*   `div` 函数，返回两个数相除后的商：C 语言中的 `N/2`

#### 源程序与程序输出

C 代码如下所示：

```c
#include 
int N;
int i;
int v[8];
int quotient;
main() {
    //initializing an array
    for (i=0; i255)  {
        while (N255){
            printf("Enter an integer number N (0=0;i--) {
                printf("%d", v[i]);
            }
        }
```

图 3-12 展示了程序输出。测试也针对范围（`0<N<255`）之外的两个数字进行了：低于（-48）和高于（900）。

![程序输出示意图](img/492269_1_En_3_Fig12_HTML.png)

图 3-12 “将十进制数转换为二进制数”的程序输出

### 最大值/最小值查找

在此示例中，元素存储在一个长度为 `N` 的数组中。存在两个与最大值和最小值候选值的比较，这两个候选值被设置为数组的第一个元素，如下代码片段所示：

```c
min=arr[0];
max=arr[0];
```

如果数组中的某个元素小于最小值，则将最小值设置为该元素。如果数组中的某个元素大于最大值，则将最大值设置为该元素，如下代码片段所示：

```c
if (arr[i]max)
    max=arr[i];
```

#### 源程序与程序输出

C 代码如下所示：

```c
#include 
int min;
int max;
int N;
int i;
int arr[100];
main() {
    printf("Enter array length (max 100): ");
    scanf("%d",&N);
    i=0;
    while (imax)
        max=arr[i];
    }
    printf("max: %d \n", max);
    printf("min: %d \n", min);
}
```

图 3-13 展示了程序输出。

![程序输出示意图](img/492269_1_En_3_Fig13_HTML.png)

图 3-13

# “最大值/最小值查找”的程序输出

## 线性/顺序查找

在此示例中，元素存储在一个长度为`N`的数组中。变量`search_key`包含从输入读取的值。如果找到搜索值，则可以退出循环，因此定义了一个布尔变量（通过`typedef`命令），如下列表所示：

```c
typedef int bool;
#define true 1
#define false 0
```

输入值如下：
*   数组长度`N`
*   数组元素`arr[i]`
*   我们要在数组中搜索的`search_key`

变量`found`在循环开始时被设置为`false`。
*   `found=false;`

在程序结束时，如果找到的值是`false`，换句话说，未找到搜索值，则会显示一条消息。

### 源程序与程序输出

C 代码如下所示：

```c
#include 
int N;
int i;
int search_key;
typedef int bool;
#define true 1
#define false 0
bool found;
int arr[100];
main() {
printf("Enter array length (max 100): ");
scanf("%d",&N);
i=0;
while (i<N){
printf(" Enter number in position %d:",i);
scanf("%d", &arr[i]);
i++;
}
printf("Enter the search_key: ");
scanf("%d",&search_key);
found=false;
for(i=0; i<N && found==false; i++) {
if (arr[i]==search_key) {
found =true;
printf("search key is in position: %d \n",i);
}
}
if (found ==false) {
printf("the search key was not found in the array");
}
}
```

图 3-14 展示了成功查找的程序输出。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig14_HTML.png](img/492269_1_En_3_Fig14_HTML.png)
*图 3-14 成功“线性/顺序查找”的程序输出*

图 3-15 展示了失败查找的程序输出。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig15_HTML.png](img/492269_1_En_3_Fig15_HTML.png)
*图 3-15 失败“线性/顺序查找”的程序输出*

## 二分查找

在以下算法中，元素存储在一个长度为`N`且按非递减顺序排序的数组中。变量`search_key`包含从输入读取的值。

然后，在循环之前，设置索引。

```c
lft=0;
rig=N-1;
pos=-1;
```

循环持续进行，直到找到搜索键（换句话说，变量`pos`的值发生变化）或循环条件到达数组末尾，如下代码所示：

```c
while (lft<=rig && pos==-1)
```

请注意，用于退出循环的条件并非基于索引`i`的递增测试。

在程序结束时，如果变量`pos`为`-1`，换句话说，未找到搜索值，则会显示一条消息。

### 源程序与程序输出

C 代码如下所示：

```c
#include 
int N,i;
int lft, rig, mdl, pos;
int search_key;
int arr[100];
main() {
printf("Enter array length (max 100): ");
scanf("%d",&N);
i=0;
while (i<N){
printf("Enter number in position %d:",i);
scanf("%d", &arr[i]);
i++;
}
printf("Enter the search_key: ");
scanf("%d",&search_key);
lft=0;
rig=N-1;
pos=-1;
while(lft<=rig && pos==-1)
{
mdl=(lft+rig+1)/2;
if(arr[mdl]== search_key)
pos=mdl;
else
{
if(search_key<arr[mdl])
rig=mdl-1;
else
lft=mdl+1;
}
}
if(pos!=-1)
printf("search key is in position: %d \n", pos);
else
printf("the search key was not found in the array");
}
```

图 3-16 展示了成功查找（`search_key=75`）的程序输出。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig16_HTML.png](img/492269_1_En_3_Fig16_HTML.png)
*图 3-16 成功“二分查找”的程序输出*

图 3-17 展示了失败查找（`search_key=50`）的程序输出。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig17_HTML.png](img/492269_1_En_3_Fig17_HTML.png)
*图 3-17 失败“二分查找”的程序输出*

## 冒泡排序

在以下算法中，变量`N`、`i`、`j`、`temp`和`arr[]`被初始化，元素存储在一个长度为`N`的可排序元素数组中。需要注意的是，这是第一个包含两个循环的示例。
*   一个外部循环，用于扫描数组的所有元素
    ```c
    for(i=0; i<N; i++) {
    ...
    }
    ```
*   一个内部循环，用于分析数组中需要查找最小元素并将其置于数组顶部的部分
    ```c
    for(j=N-1; j>i; j--) {
    ...
    }
    ```

在这种情况下，只要测试块`arr[j] < arr[j-1]`为真，就会执行一次交换操作。

```c
if(arr[j]<arr[j-1]) {
temp=arr[j];
arr[j]=arr[j-1];
arr[j-1]= temp;
}
```

比较总是从数组的末尾开始（`j=N-1`），并在第一个未排序的元素处结束（`j>i`）。

最后，显示排序后的数组。

### 源程序与程序输出

C 代码如下所示：

```c
#include 
int N,i,j;
int temp;
int arr[100];
main() {
printf("Enter array length (max 100): ");
scanf("%d",&N);
i=0;
while (ii; j--) {
if(arr[j]<arr[j-1]) {
temp=arr[j];
arr[j]=arr[j-1];
arr[j-1]= temp;
}
}
}
printf(" Sorted array:\n");
for(i=0;i<N;i++)
printf("%d\n",arr[i]);
}
```

图 3-18 显示了程序输出。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig18_HTML.png](img/492269_1_En_3_Fig18_HTML.png)
*图 3-18 “冒泡排序”的程序输出*

## 选择排序

在以下算法中，变量`N`、`i`、`j`、`imin`、`temp`和`arr[]`被初始化，元素存储在一个长度为`N`的可排序元素数组中。需要注意的是，在这个示例中有两个循环。
*   一个外部循环，用于扫描数组的所有元素
    ```c
    for(i=0; i<N; i++) {
    ...
    }
    ```
*   一个内部循环，用于分析数组中需要查找最小索引的部分
    ```c
    for(j=i+1;j<N;j++) {
    if(arr[j]<arr[imin])
    imin=j;
    }
    ```

在这种情况下，会搜索`imin`，并且如果块`arr[j] < arr[j-1]`为真，则将其设置为`j`的当前值。

在内部循环结束时，会在数组的两个元素`arr[i]`（将存放最小值）和`arr[imin]`（当前存放由刚找到的索引`imin`标识的最小值）之间进行交换。

```c
temp=arr[i];
arr[i]=arr[imin];
arr[imin]=temp;
```

比较总是从第一个未排序的元素开始（`j=i+1`），并在数组末尾结束（`j<N`）。

最后，显示排序后的数组。

### 源程序与程序输出

C 代码如下所示：

# C语言算法示例与函数传递

以下是选择排序的C语言实现：

```c
#include 
int N,i,j;
int imin,temp;
int arr[100];
main() {
printf("Enter array length(max 100): ");
scanf("%d",&N);
i=0;
while (i<N){
printf(" Enter number in position %d:",i);
scanf("%d", &arr[i]);
i++;
}
for(i=0;i<N-1;i++) {
imin=i;
for(j=i+1;j<N;j++) {
if(arr[j]<arr[imin])
imin=j;
}
temp=arr[i];
arr[i]=arr[imin];
arr[imin]=temp;
}
printf(" Sorted array:\n");
for(i=0;i<N;i++)
printf("%d \n",arr[i]) ;
}
```

图 3-19 显示了程序输出。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig19_HTML.png](img/492269_1_En_3_Fig19_HTML.png)

图 3-19 “选择排序”的程序输出

请注意，通过在内部循环中插入一些显示指令，可以获得一种日志，用于解释排序算法的演变过程，如图 3-20 所示。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig20_HTML.png](img/492269_1_En_3_Fig20_HTML.png)

图 3-20 “选择排序日志”的程序输出

可以使用之前的代码清单，并将以下代码行以灰色高亮显示：

```c
for(i=0;i<N-1;i++) {
imin=i;
for(j=i+1;j<N;j++) {
if(arr[j]<arr[imin])
imin=j;
}
printf("\n imin = %d ",imin) ;
temp=arr[i];
arr[i]=arr[imin];
arr[imin]=temp;
for(k=0;k<N;k++)
printf(" \n arr[%d]:%d ",k,arr[k]) ;
}
```

### 两个有序数组的合并

在此算法中，变量`N`、`M`、`i`、`j`和`k`，以及数组`v`、`w`和`z`被初始化，元素存储在两个长度分别为`N`和`M`且按非递减顺序排序的数组中。合并后的数组（`z`）按非递减顺序排序，长度为`N+M`。

请注意，在此示例中，主循环的特点是使用了一个复杂的`for`结构，包含三个初始化表达式和两个条件，如下列代码所示（以灰色高亮显示）：

```c
for (i=0,j=0,k=0;  i<N && j<M;k++) {
if(v[i]<w[j]) {
z[k]=v[i];
i++;
} else {
z[k]=w[j];
j++;
}
}
```

最后，最终的数组由较大的数组填充，并显示出来。

#### 源程序与程序输出

C 代码如下所示：

```c
#include 
int N, M,i,j,k;
int v[100];
int w[100];
int z[200];
main() {
printf("Enter array length of v (max 100): ");
scanf("%d",&N);
i=0;
while (i<N){
printf(" Enter number in position %d:",i);
scanf("%d", &v[i]);
i++;
}
printf("Enter array length of w (max 100): ");
scanf("%d",&M);
j=0;
while (j<M){
printf(" Enter number in position %d:",j);
scanf("%d", &w[j]);
j++;
}
for (i=0,j=0,k=0;i<N && j<M;k++) {
if(v[i]<w[j]) {
z[k]=v[i];
i++;
} else {
z[k]=w[j];
j++;
}
}
if (j<M) {
while(j<M) {
z[k]=w[j];
k++;j++;
}
} else
if (i<N)
{
while(i<N) {
z[k]=v[i];
k++;i++;
}
}
printf(" Merged array (array z):\n");
for(k=0;k<M+N;k++) {
printf("number in position %d: %d\n",k,z[k]);
}
}
```

图 3-21 显示了程序输出。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig21_HTML.png](img/492269_1_En_3_Fig21_HTML.png)

图 3-21 “两个有序数组的合并”的程序输出

### 函数与子程序

在第 2 章中，我们了解到程序通常被划分为称为*子程序*或*函数*的块，并插入到同一个文件或不同的文件中，与主程序（`main`）链接。

各个块对以不同方式传递的参数进行操作。在下面的代码清单中，有一个示例展示了传递参数的两种主要方式。

*   **按值传递**：传递内存中值的副本，函数对其副本进行操作。在这种情况下，原始值不受更改的影响。

*   **按地址传递**：传递内存中值的地址，因此函数参数必须是一个指针，函数对原始值进行操作。

需要注意的是，在 `main` 声明之前定义的函数原型（或接口），允许函数在定义之前被使用，如下列代码所示：

```c
int sumValue(int val1,int val2);
int sumAddress(int *val1,int *val2);
```

#### 源程序与程序输出

C 代码如下所示：

```c
#include 
//变量
int a,b,result1,result2;
//按值传递
int sumValue(int val1,int val2);
//按地址传递
int sumAddress(int *val1,int *val2);
main()
{
printf("Enter a: ");
scanf("%d",&a);
printf("Enter b: ");
scanf("%d",&b);
result1 = sumValue(a,b);
printf("Passing an argument by value: %d,%d \n",a,b);
printf("sumValue: %d\n", result1);
result2 = sumAddress(&a,&b);
printf("Passing an argument by address: %d,%d \n",a,b);
printf("sumValue: %d\n", result2);
}
/*按值传递*/
int sumValue(int val1,int val2)
{
return(val1+val2);
}
/*按地址传递*/
int sumAddress(int *val1,int *val2)
{
return(*val1+*val2);
}
```

在这个例子中，结果是一样的。

图 3-22 展示了程序输出。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig22_HTML.png](img/492269_1_En_3_Fig22_HTML.png)

图 3-22 第一个求和示例的程序输出

在下面的代码中，通过添加一个常量（5）以两种方式修改输入值：

```c
#include 
//变量
int a,result1,result2;
//按值传递
int modValue(int val1);
//按地址传递
int modAddress(int *val1);
main()
{
printf("Enter a: ");
scanf("%d",&a);
result1 = modValue(a);
printf("Passing an argument by value: %d \n",a);
printf("modValue: %d\n", result1);
result2 = modAddress(&a);
printf("Passing an argument by address: %d \n",a);
printf("modValue: %d\n", result2);
}
/*按值传递*/
int modValue(int val1)
{
val1=val1+5;
return(val1);
}
/*按地址传递*/
int modAddress(int *val1)
{
*val1=*val1+5;
return(*val1);
}
```

在这个例子中，结果不同，因为在第二个函数中，原始值 `a` 也被修改了（变为 8），而在第一个函数中，只有副本被修改；实际上，值 `a` 保持不变（仍为 3），如图 3-23 所示。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig23_HTML.png](img/492269_1_En_3_Fig23_HTML.png)

图 3-23 第二个求和示例的程序输出

### 处理文本文件

在这个程序中，我们将使用 `void` 返回类型的函数，因为它们不返回值。声明了两个函数（`read` 和 `write`），如下代码所示：

```c
void read(FILE *in,char testo[M]) ;
void write (char textFile[M]);
```

在 `main` 函数中，定义了一个 `FILE` 类型的变量作为指针。

命令 `fopen` 允许我们打开文件；它位于库 `stdio.h` 中。文件打开后，使用函数 `fscanf` 将其作为字符数组读取，然后通过另一个测试函数 `feof` 的控制，一直打印到文件末尾。

#### 源程序与程序输出

C 代码如下所示：

```c
#include 
int M=100;
void read(FILE *in,char textFile[M]) ;
void write (char textFile[M]);
main(){
FILE *fil;
char textFile[M];
fil = fopen("dat.txt","r");
printf("file of char:\n");
while (!feof(fil)){
read (fil,textFile);
write (textFile) ;
}
}
void read (FILE *in,char textFile[M]){
fscanf(in,"%s",textFile);
}
void write (char textFile[M]){
printf("%s\n",textFile) ;
}
```

文件中有以下内容，如图 3-24 所示：

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig24_HTML.png](img/492269_1_En_3_Fig24_HTML.png)

图 3-24 “处理文本文件”的程序输出

*   Hello World!

*   This is your book!

### 处理栈

在这个程序中，我们将使用三个函数（`push`、`pop` 和 `print`）。主循环位于一个外部循环中，用于在每次操作结束时显示菜单。

注意，在这个例子中，程序使用了 `do-while` 循环。实际上，首先会显示一个选项菜单，因此操作（`push` 或 `pop`）取决于选择。

使用一个数组来表示栈，并定义了一个栈顶索引。

注意，在这个例子中，有三个函数。

*   函数 `push`：首先递增指针，然后将一个值插入栈中，即插入数组中，如下列代码中灰色高亮部分所示：

*   函数 `pop`：首先读取栈中的元素，然后递减指针，如下列代码中灰色高亮部分所示：

```c
void push (int stack[], int item)
{
topIndex++;
stack [topIndex] = item;
}
```

*   函数 `display`：首先检查栈是否为空（即 `topIndex` 不等于 -1），然后打印栈。它在每次操作（`push` 或 `pop`）结束时使用。

```c
int pop (int stack[])
{
int ret;
ret = stack [topIndex];
topIndex--;
return ret;
}
```

注意，在这个例子中，函数是在主代码之前定义的，因此我们不需要使用函数原型。

#### 源程序与程序输出

C 代码如下所示：

```c
#include 
#define MAX 50
int topIndex;
// PUSH 函数
void push (int stack[], int item)
{
topIndex++;
stack [topIndex] = item;
}
//POP 函数
int pop (int stack[])
{
int ret;
ret = stack [topIndex];
topIndex--;
return ret;
}
//DISPLAY 函数
void display (int stack[])
{
int i;
printf ("\nStack: ");
if (topIndex == -1)
printf ("empty");
else
{
for (i=topIndex; i>=0; --i)
printf ("\n-------\n|%d   |\n------- ",stack[i]);
}
printf ("\n");
}
//主函数
void main()
{
int stack [MAX], item;
int choiceStack;
topIndex = -1;
do
{
do
{
//主菜单
printf ("\nChoose Operation:\n");
printf ("\n1.Push");
printf ("\n2.Pop");
printf ("\n3-End Program\n");
scanf  ("%d", &choiceStack);
if (choiceStack3)
printf ("\nInvalid Choice, Try again\n");
}
while (choiceStack3);
switch (choiceStack)
{
case 1:
if (topIndex == MAX-1) printf ("\nStack is FULL\n");
else{
printf ("\nEnter the Element to be pushed: \n");
scanf  ("%d", &item);
push (stack, item);
display (stack);
}
break;
case 2:
if (topIndex == -1) printf ("\nStack is EMPTY\n");
else
{
item = pop (stack);
printf ("\nThe Popped item is: %d",item);
display (stack);
}
break;
default:
printf ("\nEND OF EXECUTION\n");
}
}
while (choiceStack != 3);
}
```

图 3-25 展示了输入错误值时的程序输出。图 3-26 展示了执行 `push` (1) 和 `pop` (2) 操作以及结束 (3) 时的程序输出。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig26_HTML.png](img/492269_1_En_3_Fig26_HTML.png)

图 3-26 压入和弹出整数的程序输出

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig25_HTML.png](img/492269_1_En_3_Fig25_HTML.png)

图 3-25 控制输入参数的程序输出

如果数组的大小是两个元素（`#define MAX 2`），当我们尝试插入第三个元素时，程序会显示警告，如图 3-27 所示。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig27_HTML.png](img/492269_1_En_3_Fig27_HTML.png)

图 3-27 程序输出：栈已满

最后，如果我们尝试在栈为空时弹出一个元素，程序会显示警告；见图 3-28。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig28_HTML.png](img/492269_1_En_3_Fig28_HTML.png)

图 3-28 程序输出：栈为空

### 递归算法：阶乘函数

让我们讨论一下返回整数的阶乘函数。如果考虑非递归执行，可以使用迭代方法，子程序如下：

```c
int iterativeFactorial (int n) {
int i, fatt;
fatt = 1;
if (n>1){
for (i = 1; i <=n; i++){
fatt = fatt * i;
}
}
return fatt;
}
```

另一种情况是使用递归方法。

```c
int recursiveFactorial (int n) {
int fatt;
if (n == 0 || n == 1) fatt = 1;
else {
int nn=n-1;
fatt = n * recursiveFactorial (nn);
}
```

在程序中，首先定义变量和函数原型，然后调用这两种方法。

#### 源程序与程序输出

C 代码如下所示：

# 阶乘与斐波那契数列算法

```
#include 
int n, fattIterative, fattRecursive;
int iterativeFactorial (int n) ;
int recursiveFactorial (int n);
main() {
printf("Insert n: ");
scanf("%d",&n);
fattIterative = iterativeFactorial (n);
fattRecursive = recursiveFactorial (n);
printf("Iterative factorial: %d \n", fattIterative);
printf("Recursive factorial: %d ", fattRecursive);
}
int iterativeFactorial (int n) {
int i, fatt;
fatt = 1;
if (n>1){
for (i = 1; i <=n; i++){
fatt = fatt * i;
}
}
return fatt;
}
int recursiveFactorial (int n) {
int fatt;
if (n == 0 || n == 1) fatt = 1;
else {
int nn=n-1;
fatt = n * recursiveFactorial (nn);
}
return fatt;
}
```

图 3-29 展示了程序输出。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig29_HTML.png](img/492269_1_En_3_Fig29_HTML.png)

图 3-29 递归与迭代阶乘输出

## 递归算法：斐波那契数列

为了计算斐波那契数，现在我们将尝试用最高效的算法找出斐波那契数列中的第 `n` 个数。

我们关注以下几点：

*   找到问题的正确且尽可能简单的解

*   找到在执行时间和内存方面尽可能高效的问题解

### 第一种方法

如果考虑递归展开，该算法的子程序如下：

```
int fibonacciRicorsivo(int n)
{
if (n == 0) return 0;
if (n<= 2) return 1;
else return fibonacciRicorsivo [n-1] +
fibonacciRicorsivo [n-2];
}
```

### 第二种方法

现在，我们需要做一个重要的考量：我们并不需要整个序列，而只需要第 `n` 个值！因此，用于计算斐波那契数的递归算法是缓慢的，因为它会反复计算同一个子问题的解。

因此，我们可以尝试将子问题的解存储在一个数组中。新算法如下：

```
algorithm fibonacciArray(int n) → int
if Fib is an array of integer
Fib[1] ← Fib[2] ← 1
for i = 3 to n do
Fib[i] ← Fib[i-1] + Fib[i-2]
return Fib[n]
```

如果考虑非递归展开，该算法的子程序如下：

```
int  fibonacciVettore (int n)   {
int fibonacci [M];
int i;
fibonacci [1]=1;
fibonacci [2]=1;
for (i = 3; i<= n ;i++)
fibonacci [i] = fibonacci [i-1] + fibonacci [i-2];
return fibonacci [n];
}
```

### 第三种方法

在前一种情况中，算法比第一种更快。然而，从计算角度来看，它仍然占用了不必要的内存，因为我们不需要存储所有斐波那契数。因此，我们可以通过两个变量来获取最后两个数，这两个变量的值由前两个数之和给出。为什么不使用两个变量来保存之前的解以节省时间呢？我们可以创建一个循环，只将最后两个值存储在两个变量中。

因此，我们只需尝试将最后两个值存储在两个变量中。新算法如下：

```
algorithm fibonacciVar(int n) → int
a ← b ← 1
for i = 3 to n do
c ← a+b
a ← b
b ← c
return b
```

如果考虑非递归展开，只存储最后两个感兴趣的变量，该算法的子程序如下：

```
int  fibonacciVariabili (int n)   {
int i,a,b,c;
a=1;
b=1;
for (i = 3; i<= n ;i++)
{
c = a+ b;
a = b;
b=c;
}
return b;
}
```

## 算法复杂度简介

在本节中，我们将介绍前面示例中的算法复杂度。直观地说，可以认为存储前两个值的迭代解法是在内存使用和操作次数之间提供最佳折衷的方案。

然而，哪种算法更好？是否有可能找到一种方法，让我们能够“衡量”哪种解法优于另一种？

我们可以将执行操作的数量作为指标，以获取结果。在这种情况下，我们需要只统计程序执行的最重要操作，并且这些操作对问题的求解具有意义。

在这种情况下，我们可以选择计算算法的计算成本，评估以下操作的计算成本：

*   **赋值或简单指令（求和、自增、自减等）**：计算成本 = 1。

*   **复合语句**：计算成本 = 所有简单指令的成本之和。

*   **测试指令**：计算成本 = 最长指令的成本之和加上测试指令的成本。

*   **循环语句**：计算成本 = 循环内指令的成本之和加上测试指令的成本。最后，这个总和必须乘以循环的循环次数。

表 3-1 显示了结果（相对于下一段中开发的代码）。

表 3-1 斐波那契算法复杂度

| 值（输入）/斐波那契数（输出） | 递归代码 | 使用数组的迭代代码 | 使用变量的迭代代码 |
| --- | --- | --- | --- |
| 21 | 指令 1 赋值 1 | 指令 1 赋值 1 | 指令 1 赋值 1 |
| 32 | 指令 4 赋值 3 | 指令 2 赋值 7 | 指令 2 赋值 9 |
| 43 | 指令 7 赋值 5 | 指令 3 赋值 10 | 指令 3 赋值 14 |
| 55 | 指令 13 赋值 9 | 指令 4 赋值 13 | 指令 4 赋值 19 |
| 182584 | 指令 7750 赋值 5167 | 指令 17 赋值 36 | 指令 17 赋值 84 |
| 30832040 | 指令 2496118 赋值 1664079 | 指令 29 赋值 88 | 指令 29 赋值 144 |

注意，胜出的算法是最后两种。它们在计算成本上几乎持平（第三种算法比第二种使用了更多操作来实现变量的交换）。考虑到内存占用和问题的范围，可以声称已经找到了最佳结果。

### 源程序与程序输出

接下来展示 C 代码。其中引入了额外的变量，用于评估每种算法的计算成本。

# 三种方法的斐波那契数列输出

图 3-30 展示了程序输出。

![../images/492269_1_En_3_Chapter/492269_1_En_3_Fig30_HTML.png](img/492269_1_En_3_Fig30_HTML.png)

**图 3-30**

```
#include 
int num, fibRecursive, fibArray, fibVariable;
int n_instruction, n_assignment;
int fibonacciRecursive (int n) ;
int fibonacciArray (int n);
int fibonacciVariable (int n);
main() {
printf("Insert number: ");
scanf("%d",&num);
n_instruction = 0;
n_assignment = 0;
fibRecursive = fibonacciRecursive (num);
printf("\nFibonacci number recursive: %d \n", fibRecursive);
printf("n_instruction: %d \n", n_instruction);
printf("n_assignment: %d \n", n_assignment);
n_instruction = 0;
n_assignment = 0;
fibArray = fibonacciArray (num);
printf("\nFibonacci number with array: %d \n", fibArray);
printf("n_instruction: %d \n", n_instruction);
printf("n_assignment: %d \n", n_assignment);
n_instruction = 0;
n_assignment = 0;
fibVariable = fibonacciVariable (num);
printf("\nFibonacci number with variable: %d \n", fibVariable);
printf("n_instruction: %d \n", n_instruction);
printf("n_assignment: %d \n", n_assignment);
}
int fibonacciRecursive(int n)
{
int fibonacci;
//test instruction
n_instruction++;
if (n2){
//test instruction
n_instruction++;
//three assignment: i=3; fibonacci [2]=1; fibonacci [1]=1
n_assignment=n_assignment+3;
fibonacciArr [1]=1;
fibonacciArr [2]=1;
for (i = 3; i2){
//test instruction
n_instruction++;
//three assignment: i=3; a=1; b=1
n_assignment=n_assignment+3;
a=1;
b=1;
for (i = 3; i<= n ;i++)
{
//increment of index i and final test
n_assignment=n_assignment+2;
c = a+ b;
a = b;
b=c;
//a sum
n_instruction++;
//three assignment for the switch
n_assignment= n_assignment+3;
}
//one assignment
n_assignment++;
fibonacci=c;
}
return fibonacci;
}
```

索引 A `算法` 定义 `流程图` `自然语言` `算法复杂度` `C 代码`，`斐波那契` 计算成本 `斐波那契` 指示符 `算术运算符` `数组` 练习 `C 代码` `流程图` 加载输入 循环类型 输出 `数组` B `二分查找` 失败值 `流程图` 查找键 `子列表` 自底向上方法 `冒泡排序` 定义 `流程图` `迭代` 交换 业务流程模型与表示法（`BPMN`）`C 代码`基础 `布尔类型` `函数` 基本或原始类型 库函数 `main()` 命令语句 变量声明 类型 `void` D, E `数据结构` `十进制`转`二进制`数 转换算法步骤 `C 代码` `DIV` `函数` 示例 `流程图` `数学函数` `MOD` `函数` 输出 派生类型 `Dev-C++` 环境 F `阶乘函数` `C 代码` 非递归执行 `递归` 方法 `斐波那契数列` `文件` `流程图` `块` `决策块` 定义 `输入/输出块` `线` `处理块` `终端块` `for` `语句` `函数`/`子程序` `C 代码` 输入值 输出 传递参数 G `图` H `哈希表` I, J, K `标识符` L 线性/顺序查找 `链表` M, N, O 最大值/最小值查找 `合并`，已排序数组 P `指针` 原始类型 Q `队列` R `记录` `递归` `阶乘函数` `斐波那契数列` 关系运算符 `repeat` 循环 S `选择排序` 定义 `流程图` `迭代` `键比较` `栈` `数组` `C 代码` 定义 `流程图` `函数` `display` `函数` `pop` `函数` `push` 输出 `push` 和 `pop` 操作 `子程序` 警告 存储数字，`数组` `C 代码` `流程图` 加载输入 循环类型 输出 `结构化编程` 定义 `迭代` `选择` `顺序` 结构 `子程序` 求 n 个数之和 `do-while` 循环 `C 代码` `for` 循环 输出 `while` 循环 `流程图` `for` 循环 循环算法 `while` 循环 求三个数之和 `C 代码` `流程图` `include` `命令` 输出 T `文本文件` `C 代码` `fopen` 读取数据 自顶向下方法 U `统一建模语言`（`UML`） V `变量` 计数器变量 中间变量 `运算符` W, X, Y, Z `while` 循环