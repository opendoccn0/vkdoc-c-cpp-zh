# 3. 做出决策

在本章中，你将通过添加最强大的编程工具之一——比较表达式值的能力，并根据比较结果选择执行一组语句或另一组语句——来极大地扩展你能编写的程序范围以及你能构建到程序中的灵活性。这意味着你将能够控制语句执行的顺序。

在本章中，你将学习

*   如何基于算术比较做出决策
*   什么是逻辑运算符以及如何使用它们
*   更多关于从键盘读取数据的内容
*   如何编写一个可用作计算器的程序

## 决策过程

程序中的决策，其核心在于根据数据选择执行一组程序语句而非另一组。从根本上说，这与日常生活中的决策并无不同。除非你财务自由，否则每天早上你都必须决定去上班是否是个好主意。你可能会思考以下问题：

*   我感觉好吗？如果答案是否定的，就继续躺着。如果答案是肯定的，就去上班。

你可以将其改写为：

*   如果我感觉良好，我就去上班。否则，我就继续躺着。

这是一个直截了当的决策。后来，在吃早餐时，你可能会注意到下雨了，于是你开始思考：

*   如果雨下得和昨天一样大，我就坐公交车。如果雨下得比昨天大，我就开车去上班。否则，我就冒险走路去。

这是一个更复杂的决策过程。它基于降雨量的几个不同级别做出决策，并且可能产生三种不同的结果。所有这些决策都涉及比较。让我们从探索如何在 C 语言中比较数值开始。

### 算术比较

在 C 语言中进行比较涉及一些新的运算符。你有六个*关系运算符*用于比较两个值，如表 3-1 所示。

表 3-1 关系运算符

| 运算符 | 比较 |
| --- | --- |
| `<` | 左操作数*小于*右操作数 |
| `<=` | 左操作数*小于或等于*右操作数 |
| `==` | 左操作数*等于*右操作数 |
| `!=` | 左操作数*不等于*右操作数 |
| `>` | 左操作数*大于*右操作数 |
| `>=` | 左操作数*大于或等于*右操作数 |

每个操作的结果都是 `int` 类型。如果比较结果为真，则每个操作的结果为 1；如果比较结果为假，则结果为 0。你可能还记得上一章的内容，从 C23 开始，`stdbool.h` 不再是必需的，因为符号 `true` 和 `false` 现在是关键字，并为它们赋值。因此，`2 != 3` 的结果为 `true`，`5L > 3L` 和 `6 <= 12` 也是如此。表达式 `2 == 3`、`5 < 4` 和 `1.2 >= 1.3` 的结果都是值 0，即 `false`。

这些表达式被称为*逻辑表达式*或*布尔表达式*，因为它们只产生两个值之一：`true` 或 `false`。由于关系运算符产生布尔结果，你可以将结果存储在 `bool` 类型的变量中，例如：

```
bool result = 5 < 4;                   // result 将为 false
```

请记住，任何非零的数值在转换为 `bool` 类型时都会产生 `true`。这意味着你可以将算术表达式的结果赋值给 `bool` 变量，如果结果非零则存储 `true`，否则存储 `false`。

**注意**

`等于`运算符由*两个*连续的等号（`==`）组成。你几乎肯定会偶尔误用一个等号。在你发现问题之前，这会造成相当大的混乱。如果你输入 `my_weight = your_weight`，这是一个赋值操作，将 `your_weight` 的值存储到变量 `my_weight` 中。如果你输入表达式 `my_weight == your_weight`，你是在比较两个值：你在询问它们是否完全相同——而不是让它们变得相同。如果你在打算使用 `==` 的地方使用了 `=`，编译器通常无法确定这是一个错误，因为两者都可能是有效的。

### 基本 if 语句

现在你已经有了用于比较的关系运算符，你需要一个允许你做出决策的语句。最简单的是 `if` 语句。如果你想将自己的体重与别人的体重进行比较，并根据结果打印不同的句子，你可以像下面这样编写程序的主体：

```
int my_weight = 169;                        // 体重，单位磅
int your_weight = 175;                      // 体重，单位磅
if(your_weight > my_weight)
printf("你比我重。\n");
if(your_weight < my_weight)
printf("我比你重。\n");
if(your_weight == my_weight)
printf("我们体重完全相同。\n");
```

这里有三个 `if` 语句。每个比较的表达式都出现在紧跟在关键字 `if` 后面的括号内。如果比较结果为 `true`，则执行紧跟在 `if` 之后的语句；如果结果为 `false`，则跳过该语句。请注意每个 `if` 后面的语句是如何缩进的。这是为了表明它依赖于 `if` 测试的结果。

让我们逐行分析代码，看看它是如何工作的。第一个 `if` 测试 `your_weight` 的值是否大于 `my_weight` 的值。这将输出消息：

```
你比我重。
```

这是因为 `your_weight` 大于 `my_weight`。当括号内的表达式计算结果为 `true` 时，将执行紧随其后的语句。然后执行将继续到下一个 `if` 语句。在这种情况下，括号内的表达式为 `false`。紧跟在 `if` 之后的语句将被跳过，因此不会显示该消息。只有当 `your_weight` 小于 `my_weight` 时，才会显示该消息。第三个 `if` 后面的语句也将被跳过，因为我们的体重不相同。这些语句的总体效果是打印一条消息，该消息将取决于 `your_weight` 是大于、小于还是等于 `my_weight`。只会显示一条消息，因为其中只有一个条件可以为 `true`。

`if` 语句的一般形式或语法是：

```
if(expression)
Statement1;
Next_statement;
```

请注意，第一行末尾没有分号。这是因为包含 `if` 关键字的行和下一行是绑定在一起的，构成一个单独的语句。第二行可以直接写在第一行后面，像这样：

```
if(expression) Statement1;
```

然而，为了清晰起见，在大多数情况下，人们通常将 `Statement1` 放在新的一行。

括号中的 `expression` 可以是任何结果为 `true` 或 `false` 的表达式。如果表达式为 `true`，则执行 `Statement1`，之后程序继续执行 `Next_statement`。如果表达式为 `false`，则跳过 `Statement1`，执行立即从 `Next_statement` 继续。如图 3-1 所示。

![](img/311070_7_En_3_Fig1_HTML.png)
两个流程图展示了 if 语句的操作。左侧：一个决策，“是否下雨？”，如果否，则直接走向“步行上班”；如果是，则走向“带伞”，然后“步行上班”。右侧：如果“表达式 == true”为否，则执行“下一条语句”；如果是，则执行“语句 1”，然后执行“下一条语句”。

图 3-1 `if` 语句的操作

不要忘记我之前关于数值转换为 `bool` 类型时会发生什么。因为 `if` 语句的控制表达式预期产生一个布尔结果，编译器会安排将产生数值结果的 `if` 表达式的结果转换为 `bool` 类型。你有时会在程序中看到这被用来测试计算结果是否非零。下面是一个说明这一点的语句：

```
if(count)
printf("count 的值不为零。\n");
```

只有当 `count` 不为 0 时，这段代码才会产生输出，因为 `count` 的值为 0 会导致 `if` 表达式的值为 `false`。而 `count` 的任何非零值都会使该表达式的值为 `true`。

**动手试一试：检查条件**

在这个程序中，用户输入一个 1 到 10 之间的数字，程序会输出该数字与 5 或 6 的关系：

```
// 程序 3.1 if 语句的简单示例
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
int main(void)
{
    int number = 0;
    printf("\n 请输入一个 1 到 10 之间的整数：");
    scanf("%d",&number);
    if(number > 5)
        printf("你输入的是 %d，它大于 5\n", number);
    if(number < 6)
        printf("你输入的是 %d，它小于 6\n", number);
    return 0;
}
```

该程序的示例输出如下：

```
请输入一个 1 到 10 之间的整数：7
你输入的是 7，它大于 5
```

或

```
请输入一个 1 到 10 之间的整数：3
你输入的是 3，它小于 6
```

**工作原理**

和往常一样，你在开头添加了一条注释，以提醒自己程序的功能。你包含了 `<stdio.h>` 头文件，以便使用 `printf()` 和 `scanf()` 函数。接着是程序 `main()` 函数的开始部分。该函数返回一个整数值，如关键字 `int` 所示：

```
// 程序 3.1 if 语句的简单示例
#include <stdio.h>
int main(void)
{
```

在 `main()` 函数体的前三个语句中，你在提示用户输入数据后，从键盘读取了一个整数：

```
int number = 0;
printf("\n 请输入一个 1 到 10 之间的整数：");
scanf("%d",&number);
```

你声明了一个名为 `number` 的整型变量，并将其初始化为 `0`，然后提示用户输入一个 1 到 10 之间的数字。接着使用 `scanf()` 函数读取该值，并将其存储在 `number` 中。

下一条语句是一个 `if` 语句，用于测试输入的值：

```
if(number > 5)
    printf("你输入的是 %d，它大于 5\n", number);
```

你将 `number` 中的值与 5 进行比较。如果 `number` 大于 5，则执行下一条语句（显示一条消息），然后程序继续执行下一部分。如果 `number` 不大于 5，则跳过 `printf()`。你使用了 `%d` 转换说明符来输出用户输入的整数值。

接着是另一个 `if` 语句，将 `number` 与 6 进行比较：

```
if(number < 6)
    printf("你输入的是 %d，它小于 6\n", number);
```

如果 `number` 小于 6，则执行下一条语句以显示一条消息。否则，跳过 `printf()` 并结束程序。由于输入的数字要么小于 6，要么大于 5，因此只会显示两条可能消息中的一条。

`if` 语句使你能够有选择地处理输入内容以及最终如何处理它。例如，如果你有一个变量，并且希望在某一点将其值限制在特定范围内，即使程序中可能产生更高的值，你也可以这样写：

```
if(x > 90)
    x = 90;
```

这将确保如果有人输入的 `x` 值大于 90，你的程序会自动将其改为 90。如果你的程序只能处理特定范围内的值，这将非常有用。你还可以检查某个值是否低于给定数字，如果不是，则将其设置为该数字。通过这种方式，你可以确保该值在给定范围内。当然，当你的程序执行此类操作时，最好输出一条消息。

最后，你有一个 `return` 语句，用于结束程序并将控制权返回给操作系统：

```
return 0;
```

### 扩展 `if` 语句：`if-else`

你可以通过一个小小的补充来扩展 `if` 语句，从而获得更大的灵活性。假设昨天下了一点雨。你可以这样写：

*   如果今天的雨比昨天的雨大，
*   我会带上我的雨伞。
*   否则
*   我会带上我的夹克。
*   然后我会去上班。

这正是 `if-else` 语句所提供的决策方式。`if-else` 语句的语法如下：

```
if(表达式)
语句 1;
else
语句 2;
下一条语句;
```

这里，你面临一个二选一的情况。根据 `表达式` 的结果是 `true` 还是 `false`，你总是会执行 `语句 1` 或 `语句 2`：

*   如果 `表达式` 求值为 `true`，则执行 `语句 1`，程序继续执行 `下一条语句`。
*   如果 `表达式` 求值为 `false`，则执行 `else` 关键字后面的 `语句 2`，程序继续执行 `下一条语句`。

这里涉及的操作顺序如图 3-2 所示。

![](img/311070_7_En_3_Fig2_HTML.png)

两个流程图描述了 `if-else` 语句的操作。左侧：如果“是否下雨？”的答案为“是”，则带伞步行上班。如果“否”，则穿夹克步行上班。右侧：如果“表达式 == true”为“否”，则执行语句 2 和下一条语句。如果“是”，则执行语句 1 和下一条语句。

图 3-2

`if-else` 语句的操作

**动手试一试：使用 `IF` 分析数字**

假设你以单价 3.50 美元销售一种产品，对于订购数量超过 10 件的订单，你提供 5% 的折扣。你可以使用 `if-else` 语句来计算并输出给定数量的价格：

```c
// 程序 3.2 使用 if 语句决定折扣
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
int main(void)
{
    const double unit_price = 3.50;                     // 单价（美元）
    int quantity = 0;
    printf("请输入你想购买的数量：");                    // 提示信息
    scanf(" %d", &quantity);                            // 读取输入
    // 测试订单数量是否符合折扣条件
    double total = 0.0;                                 // 总价
    if(quantity > 10)                                   // 5% 折扣
        total = quantity*unit_price*0.95;
    else                                                // 无折扣
        total = quantity*unit_price;
    printf("购买 %d 件的价格为 $%.2f\n", quantity, total);
    return 0;
}
```

该程序的典型输出如下：

```
请输入你想购买的数量：20
购买 20 件的价格为 $66.50
```

**工作原理**

一旦程序读取了订购数量，`if-else` 语句就完成了所有工作：

```c
double total = 0.0;                                 // 总价
if(quantity > 10)                                   // 5% 折扣
    total = quantity*unit_price*0.95;
else                                                // 无折扣
    total = quantity*unit_price;
```

所需数量的总价将存储在变量 `total` 中。如果 `quantity` 大于 10，则执行第一个赋值语句，该语句应用 5% 的折扣。否则，执行第二个赋值语句，该语句不应用任何折扣。计算结果通过 `printf()` 语句输出：

```c
printf("购买 %d 件的价格为 $%.2f\n", quantity, total);
```

`%d` 说明符适用于 `quantity`，因为它是一个 `int` 类型的整数。`%.2f` 说明符适用于浮点变量 `total`，并以小数点后两位的格式输出该值。

关于这个程序，有几点值得一提。首先，你可以通过将 `if-else` 和 `printf()` 语句替换为以下代码，用一个简单的 `if` 语句来解决这个问题：

```c
double discount = 0.0;                               // 允许的折扣
if(quantity > 10)
    discount = 0.05;                                  // 5% 折扣
printf("\nThe price for %d is $%.2f\n", quantity,
    quantity*unit_price*(1.0-discount));
```

这大大简化了代码。`printf()` 调用中的表达式应用了已设置的折扣，要么是 0，要么是 5%。通过使用变量存储折扣值，代码中发生的事情也更加清晰。

第二点是，浮点变量并不适合涉及货币的计算，因为可能会发生舍入。只要金额不是特别大，一种替代方案是使用整数值，只存储美分，例如：

```c
const long unit_price = 350L;                       // 单价，单位：美分
int quantity = 0;
printf("Enter the number that you want to buy:");   // 提示信息
scanf(" %d", &quantity);                            // 读取输入
long discount = 0L;                                 // 允许的折扣
if(quantity > 10)
    discount = 5L;                                    // 5% 折扣
long total_price = quantity*unit_price*(100-discount)/100;
long dollars = total_price/100;
long cents = total_price%100;
printf("\nThe price for %d is $%ld.%ld\n", quantity, dollars, cents);
```

当然，你也可以将每个货币值的美元和美分分别存储在不同的整型变量中。这会稍微复杂一些，因为在算术运算过程中，你需要跟踪美分值何时达到或超过 100，并相应地更新美元和美分值。

### 在 `if` 语句中使用代码块

你可以将 `if` 语句中的 `Statement1` 或 `Statement2`，甚至两者都替换为用花括号 `{}` 括起来的语句块。这意味着，当 `if` 表达式的值为真时，只需将这些语句放在花括号内，就可以提供多条要执行的语句。我可以通过考虑一个现实生活中的场景来说明其机制：

*   如果天气晴朗：
    *   我会步行去公园，吃野餐，然后步行回家。
*   否则
    *   我会待在家里，看足球，喝啤酒。

涉及语句块的 `if` 语句的一般形式如下：

```c
if(expression)
{
    StatementA1;
    StatementA2;
    ...
}
else
{
    StatementB1;
    StatementB2;
    ...
}
Next_statement;
```

当 `expression` 求值为 `true` 时，`if` 条件后面花括号之间的块中的所有语句都将被执行。如果 `expression` 求值为 `false`，则 `else` 后面花括号之间的所有语句都将被执行。无论哪种情况，执行都会继续到 `Next_statement`。注意缩进。花括号本身没有缩进，但花括号之间的语句有缩进。这清楚地表明，左花括号和右花括号之间的所有语句都属于同一个整体。

**注意**

虽然我一直在讨论在 `if` 语句中使用语句块来代替单个语句，但这只是一个通用规则的一个例子。在任何可以使用单个语句的地方，你同样可以使用花括号括起来的语句块。这也意味着你可以将一个语句块嵌套在另一个语句块内部。

### 嵌套 `if` 语句

`if` 语句内部也可以包含 `if` 语句。这被称为`嵌套 if`，例如：

*   如果天气好，
    *   我会去院子里。
    *   并且如果天气足够凉爽，
        *   我会坐在阳光下。
    *   否则
        *   我会坐在阴凉处。
*   否则
    *   我会待在室内。
*   然后我会喝点柠檬水。

用编程术语来说，这对应于以下内容：

```c
if(expression1)                             // 天气好吗？
{
    StatementA;                               // 是 - 去院子里
    if(expression2)                           // 足够凉爽吗？
        StatementB;                             // 是 - 坐在阳光下
    else
        StatementC;                             // 否 - 坐在阴凉处
}
else
    StatementD;                               // 天气不好 - 待在室内
StatementE;                                // 无论如何都喝柠檬水
```

这里，第二个 `if` 条件 `expression2` 仅在第一个 `if` 条件 `expression1` 为 `true` 时才会被检查。用花括号将 `StatementA` 和第二个 `if` 括起来是必要的，这样才能使这两条语句都成为 `expression1` 为 `true` 时要执行的部分。注意 `else` 是如何与其所属的 `if` 对齐的。其逻辑如图 3-3 所示。

![](img/311070_7_En_3_Fig3_HTML.png)

嵌套 `if` 语句的两个流程图。左侧：如果天气好的答案是“否”，则待在室内并喝柠檬水。如果是“是”，则坐在院子里，如果凉爽则坐在阳光下。如果不凉爽，则坐在阴凉处。右侧：如果表达式 1 为真，则执行语句 A，表达式 2 为真，则执行语句 B 和 E。

图 3-3

嵌套 `if` 语句

**试一试：分析数字**

现在，你将通过另外几个示例来练习你的 `if` 技能。这个程序测试你输入的数字是奇数还是偶数，如果数字是偶数，它还会测试该数字的一半是否也是偶数：

```c
// 程序 3.3 使用嵌套 if 分析数字
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <limits.h>                // 用于 LONG_MAX
int main(void)
{
    long test = 0L;                 // 存储要检查的整数
    printf("Enter an integer less than %ld:", LONG_MAX);
    scanf(" %ld", &test);
    // 通过检查除以 2 后的余数来测试奇偶性
    if(test % 2L == 0L)
    {
        printf("The number %ld is even", test);
        // 现在检查该数字的一半是否也是偶数
        if((test/2L) % 2L == 0L)
        {
            printf("\nHalf of %ld is also even", test);
            printf("\nThat's interesting isn't it?\n");
        }
    }
    else
        printf("The number %ld is odd\n", test);
    return 0;
}
```

输出将类似于这样：

```
Enter an integer less than 2147483647:20
The number 20 is even
Half of 20 is also even
That's interesting isn't it?
```

或者这样：

```
Enter an integer less than 2147483647:999
The number 999 is odd
```

**工作原理**

输入提示使用了 `LONG_MAX` 符号，该符号由 `<limits.h>` 头文件中的宏定义。它指定了 `long` 类型的最大值。从输出中可以看到，在我的系统上，`long` 值的上限是 `2147483647`（在你的系统中，可能会得到 `9223372036854775807`；这是因为它们分别是 32 位和 64 位编译器的值）。

第一个 `if` 条件测试是否为偶数：

```c
if(test % 2L == 0L)
```

对于任何偶数，除以 2 后的余数将为 0。当表达式为 `true` 时，将执行后面的块：

```c
{
    printf("The number %ld is even", test);
    // 现在检查该数字的一半是否也是偶数
    if((test/2L) % 2L == 0L)
    {
        printf("\nHalf of %ld is also even", test);
        printf("\nThat's interesting isn't it?\n");
    }
}
```

在输出一条值为偶数的消息后，你还有另一个 `if` 语句。这被称为嵌套 `if`，因为它位于第一个 `if` 内部。嵌套 `if` 的条件将原始值除以 2，并使用与第一个 `if` 语句相同的机制测试结果是否为偶数。在嵌套 `if` 条件中，表达式 `test/2L` 周围多了一对括号。这些括号并非严格必要，但它们有助于使逻辑更清晰。让程序更易于理解是良好编程风格的精髓。如果嵌套 `if` 条件的结果为 `true`，则嵌套 `if` 后面代码块中的两个 `printf()` 语句将被执行。

尝试添加代码，将嵌套 `if` 改为 `if-else`，使其输出 `"Half of %ld is odd"`。

如果原始输入值不是偶数，则执行 `else` 关键字后面的语句：

```c
else
    printf("The number %ld is odd\n", test);
```

**注意**　你可以在另一个 `if` 内部的任何位置嵌套 `if`，但我不建议你广泛使用这种技巧。如果这样做，你的程序很可能会变得非常难以理解，并且你更容易犯错。

要使嵌套 `if` 语句在条件为 `false` 时输出一条消息，你需要在右花括号后面插入以下内容：

```c
else
    printf("\nHalf of %ld is odd", test);
```

### 测试字符

`char` 值可以表示为整数，也可以表示为引号内的键盘字符，例如 `'A'`。别忘了，存储为 `char` 类型的值可能是有符号或无符号的，具体取决于编译器如何实现该类型。当 `char` 类型为有符号时，值的范围是 -128 到 +127。当 `char` 为无符号类型时，值的范围是 0 到 255。以下是比较 `char` 类型值的几个示例：

```
'Z' >= 'A'      'Q' <= 'P'      'B' <= 'b'      'B' != 66
```

第一个表达式为 `true`，因为 `'Z'` 的代码值为 90，而 `'A'` 的代码值为 65。第二个表达式为 `false`，因为 `'Q'` 的代码大于 `'P'` 的代码。第三个表达式为 `true`。这是因为小写字母的 ASCII 码比其对应的大写字母高 32。最后一个表达式为 `false`。值 66 确实是字符 `'B'` 的十进制 ASCII 码。

**动手试一试：将大写字母转换为小写字母**

这个示例使用了一些新的逻辑运算符。该程序会将输入的任何大写字母转换为小写字母：

```c
// Program 3.4 Converting uppercase to lowercase
#define _CRT_SECURE_NO_WARNINGS
#include 
int main(void)
{
    char letter = 0;                          // 存储一个字符
    printf("Enter an uppercase letter:");     // 提示输入
    scanf("%c", &letter);                     // 读取一个字符
    // 检查输入是否为大写
    if(letter >= 'A')                         // 是否大于等于 A？
        if(letter <= 'Z')                     // 并且是否小于等于 Z？
        {                                     // 它是大写字母
            letter = letter - 'A' + 'a';      // 从大写转换为小写
            printf("You entered an uppercase %c\n", letter);
        }
        else                                  // 它不是大写字母
            printf("Try using the shift key! I want a capital letter.\n");
    return 0;
}
```

该程序的示例输出可能如下所示：

```
Enter an uppercase letter:G
You entered an uppercase g
```

或

```
Enter an uppercase letter:s
Try using the shift key! I want a capital letter.
```

**工作原理**

在前三个语句中，你声明了一个名为 `letter` 的 `char` 类型变量，提示用户输入一个大写字母，并将输入的字符存储在 `letter` 中：

```c
char letter = 0;                          // 存储一个字符
printf("Enter an uppercase letter:");     // 提示输入
scanf("%c", &letter);                     // 读取一个字符
```

如果输入的是大写字母，则 `letter` 中的字符必须在 `'A'` 和 `'Z'` 之间，因此下一个 `if` 检查该字符是否大于或等于 `'A'`：

```c
if(letter >= 'A')                         // 是否大于等于 A？
```

如果表达式为 `true`，则继续执行嵌套 `if`，测试 `letter` 是否小于或等于 `'Z'`：

```c
if(letter <= 'Z')                         // 并且是否小于等于 Z？
```

如果此表达式为 `true`，则通过执行 `if` 后面的语句块将字符转换为小写并输出一条消息：

```c
{                                         // 它是大写字母
    letter = letter - 'A' + 'a';          // 从大写转换为小写
    printf("You entered an uppercase %c\n", letter);
}
```

另外，另一种方法是将两个 `if` 语句合并为一个，使用 `&&`（AND）运算符：

```c
if((letter >= 'A') && (letter <= 'Z'))
```

要将字母转换为小写，你需要从 `letter` 中减去字符 `'A'` 的编码，然后加上字符 `'a'` 的编码。如果 `letter` 包含 `'A'`，减去 `'A'` 会得到 `0`，再加上 `'a'` 就会得到 `'a'`。如果 `letter` 包含 `'B'`，减去 `'A'` 会得到 `1`，再加上 `'a'` 就会得到 `'b'` 的编码。你可以看到这种转换适用于任何大写字母。请注意，虽然这种方法在 ASCII 编码下工作良好，但在某些编码系统（例如扩展二进制编码的十进制交换码 EBCDIC）中却行不通，因为这些系统中字母的字符编码不是连续排列的。另一种转换为小写的技巧是使用位运算，这将在本章后面讨论（不过对于心急的读者，代码片段是 `letter = (letter | ' ');`）。如果你想确保转换在任何编码下都能工作，可以使用标准库函数 `tolower()`。如果传入的字符是大写字母，该函数会将其转换为小写；否则，它会原样返回该字符的编码值。要使用此函数，你需要在源文件中包含头文件 `ctype.h`。这个头文件还声明了互补函数 `toupper()`，它可以将小写字母转换为大写。

如果表达式 `letter <= 'Z'` 的值为 `false`，程序会直接跳转到 `else` 后面的语句并显示另一条消息：

```c
else                                    // 它不是大写字母
    printf("Try using the shift key! I want a capital letter.\n");
```

不过，这里有个问题。如果输入的字符小于 `'A'` 会怎样？第一个 `if` 没有对应的 `else` 子句，因此程序会直接结束，不输出任何内容。为了解决这个问题，你必须在程序末尾添加另一个 `else` 子句。完整的嵌套 `if` 结构如下：

```c
// 检查输入是否为大写字母
if(letter >= 'A')                       // 是否大于等于 A？
    if(letter <= 'Z')                   // 并且是否小于等于 Z？
    {                                   // 它是大写字母
        letter = letter - 'A' + 'a';    // 从大写转换为小写
        printf("You entered an uppercase %c\n", letter);
    }
    else                                // 它不是大写字母
        printf("Try using the shift key! I want a capital letter.\n");
else
    printf("You didn't enter a letter\n");
```

现在你总能收到一条消息了。注意缩进，它用于表明哪个 `else` 属于哪个 `if`。缩进并不决定归属关系，它只是提供视觉上的提示。一个 `else` 总是属于紧挨着它、且尚未被其他 `else` 匹配的那个 `if`。最初的 `if` 代码和这里的代码在风格上都不太好。如果在外层 `if` 条件周围加上一对花括号，代码会清晰得多：

```c
if(letter >= 'A')                       // 是否大于等于 A？
{
    if(letter <= 'Z')                   // 并且是否小于等于 Z？
    {                                   // 它是大写字母
        letter = letter - 'A' + 'a';    // 从大写转换为小写
        printf("You entered an uppercase %c\n", letter);
    }
    else                                // 它不是大写字母
        printf("Try using the shift key! I want a capital letter.\n");
}
else
    printf("You didn't enter a letter\n");
```

现在毫无疑问，当 `letter` 不小于 `'A'` 时，会执行内部的 `if`-`else` 结构，而最后一个 `else` 属于外层的 `if`。

然而，仍然存在问题。尝试再次运行示例并输入 `[`。这次，你会收到一条提示你使用 Shift 键的消息，但这根本没用。如果你查看附录 B，会发现 `[` 的编码既大于 `'A'` 也大于 `'Z'`，但它根本不是一个字母。在内部的 `else` 中，我们实际上需要检查输入的字符编码是否不小于 `'a'`，并且也不大于 `'z'`。实现此功能的代码如下：

```c
if(letter >= 'A')                       // 是否大于等于 A？
{
    if(letter <= 'Z')                   // 并且是否小于等于 Z？
    {                                   // 它是大写字母
        letter = letter - 'A' + 'a';    // 从大写转换为小写
        printf("You entered an uppercase %c\n", letter);
    }
    else                                // 它不是大写字母
    {
        if(letter >= 'a')               // 是否大于等于 a？
        {
            if(letter <= 'z')           // 并且是否小于等于 z？
                printf("You entered a lowercase letter.\n");
            else
                printf("Try using the shift key! I want a capital letter.\n");
        }
        else
            printf("You didn't enter a letter\n");
    }
}
else
    printf("You didn't enter a letter\n");
```

现在，只有当你输入小写字母时，才会收到“使用 Shift 键”的消息；如果你输入任何非字母字符，则会收到正确的消息。谁能想到区分大小写字母会这么复杂呢？包含上述代码的版本可以在代码下载中找到，文件名为 `Program3_04A.c`。

### 逻辑运算符

有时，仅对决策执行单一测试是不够的。你可能希望组合两个或多个值的检查，并且仅当它们全部为 `true` 时才执行某个操作。这正是上一个例子中的情况。你想判断一个字母是否不小于 `'A'` 且不大于 `'Z'`。或者，你可能希望在一组条件中的一个或多个为 `true` 时执行某个计算。还有其他组合情况。例如，你可能只在自己感觉良好*并且*是工作日时才去上班。仅仅因为你感觉很好，并不意味着你想在周六或周日去上班。或者，你可以说，如果你感觉不舒服*或者*是周末，你就会待在家里。这些正是逻辑运算符旨在处理的情况。

#### 与运算符 `&&`

逻辑 `AND` 运算符 `&&` 是一个二元运算符，它组合两个逻辑表达式——即两个计算结果为 `true` 或 `false` 的表达式。考虑这个表达式：

```
test1 && test2
```

如果表达式 `test1` 和 `test2` 的计算结果都为 `true`，则此表达式的计算结果为 `true`。如果其中一个或两个操作数为 `false`，则运算结果为 `false`。

使用 `&&` 运算符最明显的地方是在 `if` 表达式中。下面是一个例子：

```c
if(age > 12 && age < 20)
    printf("You are officially a teenager.");
```

只有当 `age` 的值在 `13` 到 `19` 之间（含两端）时，`printf()` 语句才会被执行。

当然，`&&` 运算符的操作数可以是 `bool` 变量。你可以将上面的语句替换为以下内容：

```c
bool test1 = age > 12;
bool test2 = age < 20;
if(test1 && test2)
    printf("You are officially a teenager.");
```

两个检查 `age` 值的逻辑表达式的结果被存储在变量 `test1` 和 `test2` 中。现在，使用 `bool` 变量作为操作数，`if` 表达式就简单多了。

自然，你可以在一个表达式中使用多个这样的逻辑运算符：

```c
if(age > 12 && age < 20 && savings > 5000)
    printf("You are a rich teenager.");
```

所有三个条件都必须为 `true`，`printf()` 才会被执行。也就是说，只有当 `age` 的值在 13 到 19 之间（含两端）*并且* `savings` 的值大于 5,000 时，`printf()` 才会被执行。

#### OR 运算符 `||`

逻辑 `OR` 运算符 `||` 适用于需要检查两个或多个条件中任意一个为 `true` 的情况。如果 `||` 运算符的任一操作数或两个操作数为 `true`，则结果为 `true`。只有当两个操作数均为 `false` 时，结果才为 `false`。以下是使用该运算符的示例：

```c
if(a < 10 || b > c || c > 50)
    printf("至少有一个条件为真。");
```

只有当三个条件 `a<10`、`b>c` 或 `c>50` 中*至少*有一个为 `true` 时，`printf()` 才会执行。例如，当 `a`、`b` 和 `c` 的值均为 9 时，就会满足此情况。当然，当两个或三个条件都为 `true` 时，`printf()` 也会执行。

你可以组合使用 `&&` 和 `||` 逻辑运算符，如下面的代码片段所示：

```c
if((age > 12 && age < 20) || savings > 5000)
    printf ("要么你是青少年，要么你很富有，或者两者兼而有之。");
```

如果 `age` 的值在 12 到 20 之间，或者 `savings` 的值大于 5,000，或者两者都满足，则 `printf()` 语句会执行。如你所见，当组合使用更多运算符时，事情可能会变得令人困惑。`||` 运算符左侧表达式周围的括号并非严格必要，但我加上它们是为了让条件更容易理解。使用布尔变量会有所帮助。你可以将前面的语句替换为以下内容：

```c
bool over_12 = age > 12;
bool under_20 = age < 20;
bool age_check = over_12 && under_20;
bool savings_check = savings > 5000;
if(age_check || savings_check)
    printf ("要么你是青少年，要么你很富有，或者两者兼而有之。");
```

现在你使用 `bool` 声明了四个布尔变量。你应该能看到 `if` 语句本质上与之前相同的测试一起工作。当然，你也可以一步定义 `age_check` 的值，如下所示：

```c
bool age_check = age > 12 && age < 20;
bool savings_check = savings > 5000;
if(age_check || savings_check)
    printf ("要么你是青少年，要么你很富有，或者两者兼而有之。");
```

这减少了使用的变量数量，同时仍然使代码相当清晰。

#### NOT 运算符!

最后但同样重要的是逻辑`NOT`运算符，用`!`表示。`!`运算符是一元运算符，因为它只应用于一个操作数。逻辑`NOT`运算符反转逻辑表达式的值：`true`变为`false`，`false`变为`true`。假设你有两个变量`a`和`b`，其值分别为 5 和 2；那么表达式`a>b`为`true`。如果使用逻辑`NOT`运算符，则表达式`!(a>b)`为`false`。我建议你尽可能避免使用此运算符；它往往会导致代码难以理解。作为如何不使用`NOT`的示例，你可以将前面的示例重写如下：

```
if((!(age >= 12) && !(age <= 20)) || !(savings <= 5000))
{
printf("\n 你既不是青少年且富有 ");
printf("也不是不富有且是青少年，\n");
printf("或者既不是非青少年也不是非富有。");
}
```

如你所见，解开这些“非”变得极其困难！

##### 试一试：转换字母的更好方法

在本章前面，你尝试了一个程序，提示用户输入一个大写字符。该程序使用嵌套的`if`来确保输入的类型正确，然后输出对应的小写字母到命令行，或者输出一条提示输入类型错误的备注。

现在你可以看到，所有这些都不是完全必要的，因为你可以像这样实现相同的结果：

```
// 程序 3.5   更简单的字母测试方法
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
int main(void)
{
char letter = 0;                               // 存储输入的字符
printf("请输入一个大写字母:");                 // 提示输入
scanf(" %c", &letter);                         // 读取输入字符
if((letter >= 'A') && (letter <= 'Z'))         // 验证是否为大写字母
{
letter += 'a'-'A';                           // 转换为小写
printf("你输入了一个大写字母 %c。\n", letter);
}
else
printf("你没有输入大写字母。\n");
return 0;
}
```

输出要么表明你没有输入大写字母，要么告诉你输入的是哪个大写字母。

###### 工作原理

这个版本比文件`Program3_04A.c`中的版本更好。比较两个程序中测试输入的机制，你会发现第二个解决方案要简洁得多。现在，你不再使用令人困惑的嵌套`if`语句，而是在一条语句中检查输入的字符是否大于等于`'A'`*并且*小于等于`'Z'`。注意，你在两个待检查的表达式周围添加了额外的括号。在这种情况下它们并非必需，但无害，并且让你或任何其他程序员对执行顺序毫无疑问。

还有一种稍微简单的方法来表达转换为小写：

```
letter += 'a'-'A';                           // 转换为小写
```

现在你使用`+=`运算符将`'a'`和`'A'`之间的差值加到存储在`letter`中的字符代码值上。同样，这里我们可以使用一个巧妙的位运算技巧来转换为小写，如程序 3.4 所述，并在本章后面详细介绍。也有类似的技巧可以转换为大写。

如果你在源代码中添加`ctype.h`标准头文件的`#include`指令，可以使代码更简单。这个头文件声明了`isalpha()`、`isupper()`和`islower()`函数，用于测试你作为参数传递的字符。如果参数分别是字母、大写或小写，它们会返回`true`。它还声明了`toupper()`和`tolower()`函数，分别用于将字符转换为大写和小写。程序的代码可以这样编写：

```
#include <stdio.h>
#include <ctype.h>
int main(void)
{
char letter = 0;                          // 存储一个字符
printf("请输入一个大写字母:");            // 提示输入
scanf("%c", &letter);                     // 读取一个字符
if(isalpha(letter) && isupper(letter))
printf("你输入了一个大写字母 %c。\n", tolower(letter));
else
printf("你没有输入大写字母。\n");
return 0;
}
```

`tolower()`函数返回的小写字母直接传递给`printf()`函数。

### 条件运算符

*条件运算符*会根据逻辑表达式的求值结果为`true`或`false`，在两个表达式之间选择一个进行求值。

由于涉及三个操作数——逻辑表达式以及另外两个表达式——因此该运算符也被称为*三元运算符*。使用条件运算符的表达式的一般形式如下：

```
condition ? expression1 : expression2
```

请注意运算符与操作数之间的排列关系。`?`字符跟在逻辑表达式`condition`之后。`?`右侧是两个操作数`expression1`和`expression2`，它们代表两种选择。如果`condition`求值为`true`，则运算结果为`expression1`的值；如果`condition`求值为`false`，则结果为`expression2`的值。请注意，只会对`expression1`或`expression2`中的一个进行求值。通常这无关紧要，但有时却很重要。你可以在如下所示的语句中使用条件运算符：

```
x = y > 7 ? 25 : 50;
```

如果`y`大于 7，该语句会将`x`设置为 25，否则设置为 50。这是一种简洁的简写方式，能达到与以下代码相同的效果：

```
if(y > 7)
x = 25;
else
x = 50;
```

条件运算符使你能够简洁地表达某些内容。使用条件运算符可以非常简单地写出求两个变量最大值或最小值的表达式。例如，你可以编写一个比较两个薪水并取其中较大者的表达式，如下所示：

```
your_salary > my_salary ? your_salary : my_salary
```

当然，你也可以在更复杂的表达式中使用条件运算符。在之前的程序 3.2 中，你使用`if-else`语句计算了产品的批量价格。单价为每件 3.50 美元，购买数量超过 10 件可享受 5% 的折扣。你可以通过条件运算符一步完成此类计算：

```
total_price = unit_price*quantity*(quantity > 10 ? 0.95 : 1.0);
```

###### 动手试一试：使用条件运算符

这种折扣业务可以转化为一个简短的示例。假设产品单价仍为 3.50 美元，但现在你提供三个折扣等级：购买超过 50 件享受 15% 折扣，超过 20 件享受 10% 折扣，超过 10 件享受原来的 5% 折扣。以下是处理方法：

```
// 程序 3.6 多级折扣
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
int main(void)
{
const double unit_price = 3.50;           // 单价（美元）
const double discount1 = 0.05;            // 超过 10 件的折扣
const double discount2 = 0.1;             // 超过 20 件的折扣
const double discount3 = 0.15;            // 超过 50 件的折扣
double total_price = 0.0;
int quantity = 0;
printf("请输入您要购买的数量：");
scanf(" %d", &quantity);
total_price = quantity*unit_price*(1.0 -
(quantity > 50 ? discount3 : (
quantity > 20 ? discount2 : (
quantity > 10 ? discount1 : 0.0))));
printf("购买 %d 件的价格为 $%.2f\n", quantity, total_price);
return 0;
}
```

程序的一些典型输出如下：

```
请输入您要购买的数量：60
购买 60 件的价格为 $178.50
```

###### 工作原理

这里有趣的部分是计算输入数量总价的语句。该语句使用了三个条件运算符，因此需要稍作解析：

```
total_price = quantity*unit_price*(1.0 -
(quantity > 50 ? discount3 : (
quantity > 20 ? discount2 : (
quantity > 10 ? discount1 : 0.0))));
```

通过将其分解成几部分，你可以理解它是如何得出正确结果的。基本价格由表达式`quantity*unit_price`产生，它只是将单价乘以订购数量。其结果必须乘以一个取决于数量的因子。如果数量超过 50，基本价格必须乘以`(1.0-discount3)`。这是通过如下表达式确定的：

```
(1.0 - quantity > 50 ? discount3 : something_else)
```

如果这里的`quantity`大于 50，表达式将求值为`(1.0-discount3)`，赋值语句的右侧部分就完成了。否则，它将为`(1.0 - something_else)`，其中`something_else`是另一个条件运算符的结果。

当然，如果`quantity`不大于 50，它可能仍然大于 20，在这种情况下，你希望`something_else`为`discount2`。这由出现在语句中`something_else`位置的条件运算符产生：

```
(quantity > 20 ? discount2 : something_else_again)
```

如果`quantity`的值大于 20，这将使`something_else`为`discount2`，这正是你想要的；否则为`something_else_again`。你希望如果`quantity`大于 10，`something_else_again`为`discount1`，否则为 0。占据语句中`something_else_again`位置的最后一个条件运算符实现了这一点：

```
(quantity > 10 ? discount1 : 0.0)
```

就是这样！

尽管其外观奇特，但你会发现在 C 程序中条件运算符的出现相当频繁。本书及其他地方示例中会看到该运算符的一个非常方便的应用，即根据表达式的值来改变消息或提示的内容。例如，如果你想显示一条消息，指示一个人拥有的宠物数量，并且希望消息在单数和复数之间自动切换，你可以这样写：

```
printf("You have %d pet%s.", pets, pets == 1 ? "" : "s" );
```

当你想要输出一个字符串时，使用`%s`说明符。如果`pets`等于 1，将在`%s`的位置输出一个空字符串；否则，将输出`"s"`。因此，如果`pets`的值为 1，该语句将输出以下消息：

```
You have 1 pet.
```

然而，如果变量`pets`为 5，你将得到以下输出：

```
You have 5 pets.
```

你可以使用这种机制，以多种不同方式根据表达式的值来改变输出消息：例如用`she`代替`he`，用`wrong`代替`right`，等等。

### 运算符优先级：谁先执行？

在本章示例中你使用了大量括号，现在是时候重新审视运算符优先级了。`运算符优先级`决定了表达式中运算符的执行顺序。这种优先级顺序会显著影响表达式的结果。例如，假设你要处理求职申请，只想接受 25 岁及以上且毕业于哈佛或耶鲁的申请人。以下是你可以用条件表达式表示的年龄条件：

```
Age >= 25
```

假设你用变量`Yale`和`Harvard`（取值可为`true`或`false`）来表示毕业院校。现在你可以将条件写成如下形式：

```
Age >= 25 && Harvard || Yale
```

不幸的是，这会导致争议，因为你现在会接受 25 岁以下的耶鲁毕业生。实际上，这条语句会接受任何年龄的耶鲁毕业生。但如果你是哈佛毕业的，则必须年满 25 岁才能被接受。由于运算符优先级，这个表达式实际上等同于：

```
(Age >= 25 && Harvard) || Yale
```

所以现在你接受了所有耶鲁毕业生。我敢肯定那些穿着 Y 字领运动衫的人会声称这理应如此，但你真正的意图其实是：

```
Age >= 25 && (Harvard || Yale)
```

由于运算符优先级，你必须在表达式中加上括号，以强制运算顺序符合你的需求。

通常，表达式中运算符的优先级决定了你是否需要添加括号来获得期望的结果。但如果你不确定所用运算符的优先级，加上括号也并无坏处。表 3-2 展示了 C 语言中所有运算符的优先级顺序，从顶部的最高优先级到底部的最低优先级。

表中列出了不少我们尚未涉及的运算符。你将在本章稍后的“位运算符”部分看到运算符`~`、`<<`、`>>`、`&`、`^`和`|`；其余运算符将在本书后续章节中学习。

表中同一行出现的所有运算符具有相同的优先级。在表达式中，优先级高的运算符会在优先级低的运算符之前执行。相同优先级的运算符的执行顺序由其结合性决定，结合性决定了它们是从左到右还是从右到左进行运算。自然，表达式周围的括号位于运算符列表的最顶端，因为它们会覆盖所有其他优先级规则。

**表 3-2**

运算符优先级顺序

| 优先级 | 运算符 | 描述 | 结合性 |
| --- | --- | --- | --- |
| `1` | `( )``[]``.``->``++ --` | 括号表达式数组下标通过对象选择成员通过指针选择成员后缀递增和前缀递减 | 从左到右 |
| `2` | `+  -``++ --``!  ~``*``&``sizeof``(type)` | 一元正号和负号前缀递增和前缀递减逻辑非和按位取反解引用（也称为间接运算符）取地址表达式或类型的大小显式转换为`type`，例如`(int)`或`(double)` | 从右到左 |
| `3` | `*  /  %` | 乘法、除法和取模（求余） | 从左到右 |
| `4` | `+  -` | 加法和减法 | 从左到右 |
| `5` | `<<  >>` | 按位左移和按位右移 | 从左到右 |
| `6` | `<  <=``>  >=` | 小于和小于等于大于和大于等于 | 从左到右 |
| `7` | `==  !=` | 等于和不等于 | 从左到右 |
| `8` | `&` | 按位与 | 从左到右 |
| `9` | `^` | 按位异或 | 从左到右 |
| `10` | `&#124;` | 按位或 | 从左到右 |
| `11` | `&&` | 逻辑与 | 从左到右 |
| `12` | `&#124;&#124;` | 逻辑或 | 从左到右 |
| `13` | `?:` | 条件运算符 | 从右到左 |
| `14` | `=``+=  -=``/=  *=``%=``<<=  >>=``&=  &#124;=``^=` | 赋值加法赋值和减法赋值除法赋值和乘法赋值取模赋值按位左移赋值和按位右移赋值按位与赋值和按位或赋值按位异或赋值 | 从右到左 |
| `15` | `,` | 逗号运算符 | 从左到右 |

从表 3-2 可以看出，所有比较运算符的优先级都低于二元算术运算符，而二元逻辑运算符的优先级又低于比较运算符。因此，先进行算术运算，然后是比较运算，最后是逻辑组合运算。赋值运算符位于此列表的末尾，因此只有在所有其他运算完成后才会执行赋值。条件运算符则紧贴在赋值运算符之上。

请注意，`!`运算符在逻辑运算符集合中优先级最高。因此，当你想要对整个逻辑表达式的值取反时，在逻辑表达式周围加上括号至关重要。

**试一试：清晰使用逻辑运算符**

假设你需要为一个大型制药公司编写一个面试申请人的程序。该程序应为符合特定教育条件的申请人提供面试机会。符合以下任一条件的申请人应被接受面试：

1.  25 岁以上、学习化学且非耶鲁毕业的毕业生
2.  耶鲁毕业且学习化学的毕业生
3.  哈佛毕业、学习经济学且年龄不超过 28 岁的毕业生
4.  耶鲁毕业、年龄超过 25 岁且未学习化学的毕业生

实现此策略的一个程序如下：

```c
// 程序 3.7 混乱的招聘政策
#define _CRT_SECURE_NO_WARNINGS
#include 
int main(void)
{
int age = 0;             // 申请人的年龄
int college = 0;         // 毕业院校代码
int subject = 0;         // 所学专业代码
bool interview = false;  // true 表示接受，false 表示拒绝
// 获取申请人信息
printf("\n 就读哪所大学？1-哈佛，2-耶鲁，3-其他：");
scanf("%d",&college);
printf("\n 所学专业？1-化学，2-经济学，3-其他：");
scanf("%d", &subject);
printf("\n 申请人年龄？");
scanf("%d",&age);
// 审核申请人
if((age > 25 && subject == 1) && (college == 3 || college == 1))
interview = true;
if(college == 2 && subject == 1)
interview = true;
if(college == 1 && subject == 2 && !(age > 28))
interview = true;
if(college == 2 && (subject == 2 || subject == 3) && age > 25)
interview = true;
// 输出面试决定
if(interview)
printf("\n\n 安排面试\n");
else
printf("\n\n 拒绝申请\n");
return 0;
}
```

该程序的输出应如下所示：

```
就读哪所大学？1-哈佛，2-耶鲁，3-其他：2
所学专业？1-化学，2-经济学，3-其他：1
申请人年龄？24
安排面试
```

**工作原理**

该程序的工作方式相当直接。唯一的复杂之处在于审核候选人所需的运算符和`if`语句数量：

```c
if((age>25 && subject==1) && (college==3 || college==1))
interview =true;
if(college==2 && subject ==1)
interview = true;
if(college==1 && subject==2 && !(age>28))
interview = true;
if(college==2 && (subject==2 || subject==3) && age>25)
interview = true;
```

最后的`if`语句用于判断是否邀请申请人参加面试；它使用了变量`interview`：

```c
if(interview)
printf("\n\n 安排面试");
else
printf("\n\n 拒绝申请");
```

变量`interview`初始化为`false`，但只要满足任一条件，就将其赋值为`true`。`if`表达式就是变量`interview`本身。

不过，这段代码可以简化很多。让我们看看哪些条件会导致面试。你可以用表达式来指定每个条件，如表 3-3 所示。

**表 3-3**

选择候选人的表达式

| 条件 | 表达式 |
| --- | --- |
| 年龄超过 25 岁、学习化学且非耶鲁毕业的毕业生 | `age > 25 && subject == 1 && college != 2` |
| 耶鲁毕业且学习化学的毕业生 | `college == 2 && subject == 1` |
| 哈佛毕业、学习经济学且年龄不超过 28 岁的毕业生 | `college == 1 && subject == 2 && age <= 28` |
| 耶鲁毕业、年龄超过 25 岁且非化学专业的毕业生 | `college == 2 && age > 25 && subject != 1` |

只要这四个条件中有一个为真，变量`interview`就应设为`true`，因此你可以使用`||`运算符将它们组合起来，为变量`interview`赋值：

```c
interview = (age>25 && subject == 1 && college!=2) ||
(college==2 && subject==1) ||
(college==1 && subject==2 && age25 && subject!=1);
```

现在你完全不需要用`if`语句来检查条件了。只需存储由这些表达式组合产生的逻辑值`true`或`false`即可。事实上，你甚至可以直接将组合后的检查表达式放入最后的`if`中，从而完全省去变量`interview`：

```c
if((age>25 && subject == 1 && college!=2) || (college == 2 && subject == 1) ||
(college == 1 && subject == 2 && age  25 && subject != 1))
printf("\n\n 安排面试\n");
else
printf("\n\n 拒绝申请\n");
```

最终得到一个更简短的程序，尽管可读性稍差一些。

## 多项选择题

多项选择题在编程中经常出现。例如，根据候选人来自六所不同大学中的哪一所来选择不同的行动方案。另一个例子是，根据今天是星期几来选择执行特定的语句集。在 C 语言中，有两种处理多项选择情况的方法。一种是`if`语句的一种形式，称为`else-if`，它提供了处理多项选择的最通用方式。另一种是`switch`语句，它在特定选择的选择方式上有所限制；但在适用的情况下，它提供了一种非常简洁且易于理解的解决方案。我们先来看`else-if`语句。

### 使用 else-if 语句处理多项选择

使用`else-if`语句从一组选项中选择一个的语法如下：

```c
if(choice1)
// 选项 1 的语句或语句块
else if(choice2)
// 选项 2 的语句或语句块
else if(choice3)
// 选项 3 的语句或语句块
/* ... 以此类推 ...   */
else
// 默认的语句或语句块
```

每个`if`表达式可以是任何内容，只要结果为`true`或`false`即可，我相信你还记得这等价于非零或零。如果第一个`if`表达式`choice1`为`false`，则执行下一个`if`。如果`choice2`为`false`，则继续执行下一个`if`。如此继续，直到找到一个为`true`的表达式，此时执行该`if`对应的语句或语句块。这结束了该序列，接下来执行`else-if`语句序列之后的语句。

如果所有`if`条件都为`false`，则执行最后一个`else`后面的语句或语句块。你可以省略这个最后的`else`，在这种情况下，如果所有`if`条件都为`false`，序列将不执行任何操作。下面是一个简单的示例：

```c
if(salary= 100000
```

请注意，在第一个`if`条件之后，你不需要测试下限。这是因为如果执行到某个特定的`if`，那么之前的测试必定为`false`。然而，在你学习编码的初期，如果冗余代码有助于实现更易读的代码，那么保留冗余代码是好的。在你积累更多经验并发布更优雅的代码之前，不必担心这种编码方式。

由于任何逻辑表达式都可以用作`if`条件，因此该语句非常灵活，允许你从几乎任何一组选项中进行选择。`switch`语句没有那么灵活，但在许多情况下使用起来更简单。我们来看看`switch`语句。

### switch 语句

`switch` 语句使你能够根据一个整数表达式的结果，从一组可能的操作中选择一个来执行。我们先通过一个简单的例子来说明它是如何工作的。

假设你正在举办一场抽奖活动。假设 35 号票获得一等奖，122 号票获得二等奖，78 号票获得三等奖。你可以使用 `switch` 语句来检查中奖票号，如下所示：

```c
switch(ticket_number)
{
case 35:
printf("恭喜！你获得了一等奖！");
break;
case 122:
printf("你运气真好——获得了二等奖。");
break;
case 78:
printf("你运气真好——获得了三等奖。");
break;
default:
printf("太遗憾了，你没有中奖。");
break;
}
```

关键字 `switch` 后括号内表达式的值（本例中为 `ticket_number`）决定了花括号中的哪条语句将被执行。如果 `ticket_number` 的值与某个 `case` 关键字后指定的值匹配，则执行其后的语句。例如，如果 `ticket_number` 的值为 `122`，则会显示以下消息：

```
你运气真好——获得了二等奖。
```

`printf()` 后面的 `break` 语句的作用是跳过该块内的其他语句，并继续执行紧跟右花括号之后的语句。如果你省略了某个特定 case 的 `break` 语句，那么当该 case 的语句执行完毕后，程序会继续执行下一个 case 的语句。如果 `ticket_number` 的值与任何 case 值都不匹配，则执行 `default` 关键字后面的语句，因此你会得到默认消息。这里的 `default` 后面的 `break` 语句并非严格必要，因为它是最后一个 case，但最好总是包含它，因为你以后可能会向 switch 中添加更多 case。case 语句可以按任意顺序排列，`default` 和 `break` 也是 C 语言中的关键字。

`switch` 语句的一般描述方式如下：

```c
switch(integer_expression)
{
case constant_expression_1:
statements_1;
break;
....
case constant_expression_n:
statements_n;
break;
default:
statements;
break;
}
```

测试的是 `integer_expression` 的值。如果该值与某个由 `constant_expression_n` 定义的 case 值匹配，则执行该 case 值后面的语句。如果 `integer_expression` 的值与所有 case 值都不匹配，则执行 `default` 后面的语句。因为你不可能合理地期望选择多个 case，所以所有 case 值必须不同。如果它们相同，在尝试编译程序时将会收到错误消息。case 值必须是常量表达式，即可以由编译器求值的表达式。这意味着 case 值不能依赖于程序执行时才确定的值。当然，测试表达式 `integer_expression` 可以是任何值，只要它求值为一个整数即可。

你可以省略 `default` 关键字及其关联的语句。如果没有 case 值与 `integer_expression` 的值匹配，则什么也不会发生。但请注意，所有关联的 `constant_expression` 的 case 值必须不同。`break` 语句会跳转到右花括号之后的语句。

注意标点符号和格式。第一个 `switch` 表达式末尾没有分号，因为它与后面的代码块构成一个单独的语句。`switch` 语句的主体总是用花括号括起来。case 的 `constant_expression` 值后面跟一个冒号，并且每个后续语句照常以分号结尾。

由于枚举类型是一种整数类型，你可以使用枚举类型的变量来控制 `switch`。示例如下：

```c
enum Weekday {Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday};
enum Weekday today = Wednesday;
switch(today)
{
case Sunday:
printf("今天是星期日。");
break;
case Monday:
printf("今天是星期一。");
break;
case Tuesday:
printf("今天是星期二。");
break;
case Wednesday:
printf("今天是星期三。");
break;
case Thursday:
printf("今天是星期四。");
break;
case Friday:
printf("今天是星期五。");
break;
case Saturday:
printf("今天是星期六。");
break;
}
```

这个 `switch` 会选择与变量 `today` 的值相对应的 case，因此在本例中，消息将是今天是星期三。这个 `switch` 中没有 `default` case，但你可以添加一个来防止 `today` 出现无效值。

你可以将多个 case 值与一组语句关联起来。你也可以使用结果为 `char` 类型值的表达式作为 `switch` 的控制表达式。假设你从键盘读取一个字符到 `char` 类型的变量 `ch` 中。你可以像这样在 `switch` 中对这个字符进行分类：

```c
switch(tolower(ch))
{
case 'a': case 'e': case 'i': case 'o': case 'u':
printf("该字符是元音字母。\n");
break;
case 'b': case 'c': case 'd': case 'f': case 'g': case 'h': case 'j': case 'k':
case 'l': case 'm': case 'n': case 'p': case 'q': case 'r': case 's': case 't':
case 'v': case 'w': case 'x': case 'y': case 'z':
printf("该字符是辅音字母。\n");
break;
default:
printf("该字符不是字母。\n");
break;
}
```

因为你使用了在 `ctype.h` 头文件中声明的 `tolower()` 函数将 `ch` 的值转换为小写，所以你只需要测试小写字母。当 `ch` 包含任何元音字母的字符代码时，你会输出一条相应的消息，因为对于对应元音字母的五个 case 值，你执行了相同的 `printf()` 语句。类似地，当 `ch` 包含辅音字母时，你会输出一条合适的消息。如果 `ch` 包含的代码既不是辅音也不是元音，则执行 `default` case。

你可以利用你之前见过的 `ctype.h` 头文件中的 `isalpha()` 函数来简化 `switch`。如果作为参数传递的字符是字母字符，该函数返回一个非零整数（因此为 `true`）；如果该字符不是字母，则返回 0（`false`）。因此，你可以使用以下代码产生与之前 `switch` 相同的结果：

```c
if(!isalpha(ch))
printf("该字符不是字母。\n");
else
{
switch(tolower(ch))
{
case 'a': case 'e': case 'i': case 'o': case 'u':
printf("该字符是元音字母。\n");
break;
default:
printf("该字符是辅音字母。\n");
break;
}
}
```

`if` 语句测试 `ch` 是否不是字母，如果是这样，则输出一条消息。如果 `ch` 是字母，则 `switch` 语句将判断它是元音还是辅音。五个元音 case 值产生一种输出，而 `default` case 产生另一种输出。因为你知道当 `switch` 语句执行时 `ch` 包含一个字母，所以如果 `ch` 不是元音，它一定是辅音。

除了我提到的 `tolower()`、`toupper()` 和 `isalpha()` 函数之外，`ctype.h` 头文件还声明了几个其他有用的字符测试函数。完整的集合如表 3-4 所示。

表 3-4 字符测试函数

| 函数 | 测试内容 |
| --- | --- |
| `islower()` | 小写字母 |
| `isupper()` | 大写字母 |
| `isalnum()` | 大写或小写字母或十进制数字 |
| `iscntrl()` | 控制字符 |
| `isprint()` | 任何可打印字符（包括空格） |
| `isgraph()` | 任何可打印字符（不包括空格） |
| `isdigit()` | 十进制数字（`'0'`–`'9'`） |
| `isxdigit()` | 十六进制数字（`'0'`–`'9'`、`'A'`–`'F'`、`'a'`–`'f'`） |
| `isblank()` | 标准空白字符（空格、`'\t'`） |
| `isspace()` | 空白字符（空格、`'\n'`、`'\t'`、`'\v'`、`'\r'`、`'\f'`） |
| `ispunct()` | 对于 `isspace()` 和 `isalnum()` 均返回 `false` 的可打印字符 |
| `isalpha()` | 大写或小写字母 |
| `tolower()` | 转换为小写 |
| `toupper()` | 转换为大写 |

在每种情况下，如果函数检测到它所测试的内容，则返回一个非零整数值（解释为 `true`），否则返回 0（`false`）。

让我们通过一个示例来看看 `switch` 语句的实际应用。

**试一试：挑选幸运数字**

这个示例假设你正在运营一个彩票游戏，其中有三个中奖号码。参与者需要猜中一个中奖号码，而 `switch` 语句旨在结束悬念，并告诉他们可能赢得的任何有价值的奖品：

```c
// 程序 3.8 幸运彩票
#define _CRT_SECURE_NO_WARNINGS
#include 
int main(void)
{
int choice = 0;            // 选择的数字
// 获取用户输入的数字
printf("Pick a number between 1 and 10 and you may win a prize! ");
scanf("%d", &choice);
// 检查无效选择
if((choice > 10) || (choice < 1))
choice = 11;             // 选择无效输入的消息
switch(choice)
{
case 7:
printf("Congratulations!\n");
printf("You win the collected works of Amos Gruntfuttock.\n");
break;                 // 跳转到代码块末尾
case 2:
printf("You win the folding thermometer-pen-watch-umbrella.\n");
break;                 // 跳转到代码块末尾
case 8:
printf("You win the lifetime supply of aspirin tablets.\n");
break;                 // 跳转到代码块末尾
case 11:
printf("Try between 1 and 10\. You wasted your guess.\n");
// 没有 break - 因此继续执行下一条语句
default:
printf("Sorry, you lose.\n");
break;                 // 防御性 break - 以防新增 case
}
return 0;
}
```

该程序的典型输出如下：

```
Pick a number between 1 and 10 and you may win a prize! 3
Sorry, you lose.
```

或

```
Pick a number between 1 and 10 and you may win a prize! 7
Congratulations!
You win the collected works of Amos Gruntfuttock.
```

或者如果你输入了一个无效数字：

```
Pick a number between 1 and 10 and you may win a prize! 92
Try between 1 and 10\. You wasted your guess.
Sorry, you lose.
```

**工作原理**

你首先做了些常规操作。声明了一个整型变量 `choice`。然后要求用户输入一个 1 到 10 之间的数字，并将用户输入的值存储在 `choice` 中：

```c
int choice = 0;                 // 选择的数字
// 获取用户输入的数字
printf("Pick a number between 1 and 10 and you may win a prize! ");
scanf("%d", &choice);
```

在进一步操作之前，你检查用户是否真的输入了 1 到 10 之间的数字：

```c
// 检查无效选择
if((choice > 10) || (choice < 1))
choice = 11;             // 选择无效输入的消息
```

如果值不是这个范围，你自动将其改为 11。你并非必须这样做，但为了确保用户知道自己的错误，你将变量 `choice` 设置为 11，从而产生由该 case 值的 `printf()` 生成的错误消息。

接下来是 `switch` 语句，它将根据 `choice` 的值从其后花括号内的 case 中进行选择：

```c
switch(choice)
{
...
}
```

如果 `choice` 的值为 7，将执行对应的 case：

```c
case 7:
printf("Congratulations!\n");
printf("You win the collected works of Amos Gruntfuttock.\n");
break;                 // 跳转到代码块末尾
```

执行两个 `printf()` 调用，然后 `break` 将跳转到该代码块右花括号之后的语句（在本例中，由于是 `return` 语句，因此程序结束）。

接下来的两个 case 也是如此：

```c
case 2:
printf("You win the folding thermometer-pen-watch-umbrella.\n");
break;                 // 跳转到代码块末尾
case 8:
printf("You win the lifetime supply of aspirin tablets.\n");
break;                 // 跳转到代码块末尾
```

这些对应于变量 `choice` 的值为 2 或 8。

下一个 case 略有不同：

```c
case 11:
printf("Try between 1 and 10\. You wasted your guess.\n");
// 没有 break - 因此继续执行下一条语句
```

这里没有 `break` 语句，因此在显示消息后，执行会继续到 `default` case 的 `printf()`。这样做的结果是，如果 `choice` 被设置为 11，你将得到两行输出。在这种情况下这是完全合适的，但通常你会在每个 case 的末尾放置一个 `break` 语句。从程序中移除 `break` 语句并尝试输入 7，看看为什么。你会得到任何特定 case 之后的所有输出消息。

`default` case 是：

```c
default:
printf("Sorry, you lose.\n");
break;                 // 防御性 break - 以防新增 case
```

如果 `choice` 的值与任何其他 case 值都不匹配，则会选择此 case。这里你也有一个 `break` 语句。虽然严格来说并非必需，但许多程序员会在 `default` case 语句或 `switch` 中的最后一个 case 之后放置一个 `break` 语句。这为将来在代码块末尾添加更多 `case` 语句提供了可能性。如果在这种情况下你忘记在最后一个 case 之后添加 `break`，`switch` 将不会按你的预期工作。`case` 语句在 `switch` 中可以按任意顺序排列，并且 `default` 不必是最后一个。

**试一试：是或否**

让我们看看 `switch` 语句的实际应用，它由一个 `char` 类型的变量控制，该变量的值由用户输入。你将提示用户输入 `'y'` 或 `'Y'` 执行一个操作，输入 `'n'` 或 `'N'` 执行另一个操作。这个程序本身可能看起来没什么用，但你会遇到许多情况，程序需要问这个问题，然后根据结果执行某些操作（例如，保存文件）。

## 程序 3.9 测试 case
```c
// 程序 3.9 测试 case
#define _CRT_SECURE_NO_WARNINGS
#include 
int main(void)
{
    char answer = 0;                // 存储输入的字符
    printf("Enter Y or N: ");
    scanf(" %c", &answer);
    switch(answer)
    {
        case 'y': case 'Y':
            printf("You responded in the affirmative.\n");
            break;
        case 'n': case 'N':
            printf("You responded in the negative.\n");
            break;
        default:
            printf("You did not respond correctly...\n");
            break;
    }
    return 0;
}
```

典型输出如下：

```
Enter Y or N: y
You responded in the affirmative.
```

### 工作原理

当你将变量`answer`声明为`char`类型时，你也趁机将其初始化为 0。然后你要求用户输入一些内容，并像往常一样存储该值：

```c
char answer = 0;                // 存储输入的字符
printf("Enter Y or N: ");
scanf(" %c", &answer);
```

`switch`语句使用存储在`answer`中的字符来选择`case`：

```c
switch(answer)
{
...
}
```

`switch`中的第一个`case`考虑了用户输入大写或小写字母`Y`的可能性：

```c
case 'y': case 'Y':
printf("You responded in the affirmative.\n");
break;
```

值`'y'`和`'Y'`都会导致执行相同的`printf()`。通常，你可以像这样将任意多个`case`组合在一起。请注意其标点符号：两个`case`只是依次排列，每个`case`值后面都有一个终止冒号。

负输入的处理方式类似：

```c
case 'n': case 'N':
printf("You responded in the negative.\n");
break;
```

如果输入的字符与任何`case`值都不匹配，则会选择`default`分支：

```c
default:
printf("You did not respond correctly...\n");
break;
```

请注意`default`分支中`printf()`语句后的`break`语句，以及合法的`case`值。和之前一样，这会使执行在此时中断，并继续执行`switch`语句结束后的代码。同样，如果没有它，后续`case`的语句也会被执行，并且，除非在合法`case`之前有`break`语句，否则后续的语句（包括`default`语句）也会被执行。

当然，你也可以使用`toupper()`或`tolower()`函数来简化`switch`中的`case`。通过使用其中一个函数，你可以将`case`数量几乎减半：

```c
switch(toupper(answer))
{
    case 'Y':
        printf("You responded in the affirmative.\n");
        break;
    case 'N':
        printf("You responded in the negative.\n");
        break;
    default:
        printf("You did not respond correctly...\n");
        break;
}
```

请记住，如果你想使用`toupper()`函数，需要包含`ctype.h`的`#include`指令。

### goto 语句

`if`语句让你能够根据测试条件，在两个语句块中选择一个执行。这是一个强大的工具，可以让你改变自然的执行顺序。你不再需要从 A 到 B 到 C 到 D。你可以先到 A，然后决定是否跳过 B 和 C，直接到 D。

另一方面，`goto`语句则是一个生硬的工具。它指示语句流*无条件地*改变——不经过 Go，不收取 200 美元，或者直接进监狱。当你的程序遇到`goto`时，它就会这样做。它会直接跳转到你指定的位置，而不检查任何值，也不询问用户这是否是他们真正想要的。

我只会非常简短地提及`goto`语句，因为它并不像最初看起来那么出色。`goto`语句的问题在于它看起来太容易了。这听起来可能有些反常，但关键的字眼是*看起来*。它感觉如此简单，以至于你可能会忍不住到处使用它，而在这些地方使用其他语句会更好。这可能导致代码严重混乱。

当你使用`goto`语句时，代码中要跳转到的位置由该位置的*语句标签*定义。语句标签的定义方式与变量名完全相同，即由字母和数字组成的序列，且第一个字符必须是字母。语句标签后面跟一个冒号（`:`），以将其与所标记的语句分隔开。如果你觉得这听起来像`switch`中的`case`标签，那你就说对了。`case`标签就是语句标签。C23 为`goto`语句引入了一个可选的属性列表。我们将在第 [9] 章中详细介绍这些属性。

与其他语句一样，`goto`语句以分号结尾：

```c
[[attributes]] goto there;
```

目标语句必须具有与`goto`语句中相同的标签，在本例中为`there`。正如我所说，标签写在它所应用的语句之前，并用冒号将标签与语句的其余部分分隔开，如下例所示：

```c
there: x = 10;                    // 一个带标签的语句
```

`goto`语句可以与`if`语句结合使用，如下例所示：

```c
...
if(dice == 6)
    goto Waldorf;
else
    goto Jail;                      // 跳转到标签为 Jail 的语句
Waldorf:
    comfort = high;
    ...
    // 防止执行流落入 Jail 的代码
Jail:                             // 标签本身。程序控制流被发送到这里
    comfort = low;
    ...
```

你掷骰子。如果得到 6，你就去`Waldorf`；否则，你就去`Jail`。这看起来似乎完全没问题；但至少，这令人困惑。要理解执行顺序，你需要寻找目标标签。充斥着`goto`的代码非常难以理解，当出现问题时甚至更难以修复。因此，最好尽可能避免使用`goto`语句。理论上，总是可以避免使用`goto`语句，但有一两个实例中它是一个有用的选项。众所周知，计算机科学家 Dijkstra 曾发起反对`goto`语句的运动；这被称为“意大利面条式代码”，这为模块化、面向对象编程及其他范式提供了力量。你将在第 [4] 章中了解循环，但现在要知道，从深度嵌套的循环的最内层循环中退出，使用`goto`语句比其他机制要简单得多。

## 位运算符

在进入本章的大示例之前，我们先来研究一组运算符。它们看起来与你之前见过的逻辑运算符有些相似，但实际上截然不同。这些运算符被称为*位运算符*，因为它们对整数值中的位进行操作。共有六种位运算符，如表 3-5 所示。

**表 3-5**

| 运算符 | 描述 |
| --- | --- |
| `&` | 按位 `AND` 运算符 |
| `\|` | 按位 `OR` 运算符 |
| `^` | 按位异或 `OR` (`XOR`) 运算符 |
| `~` | 按位 `NOT` 运算符，也称为 1 的补码运算符 |
| `>>` | 按位右移运算符 |
| `<<` | 按位左移运算符 |

所有这些运算符仅适用于整数类型。`~`运算符是单目运算符——它作用于一个操作数——而其他运算符都是双目运算符。

按位 `AND` 运算符`&`对其操作数的对应位进行组合，其规则是：如果两个位都是 1，则结果位为 1；否则，结果位为 0。假设你声明了以下变量：

```c
int x = 13;
int y = 6;
int z = x & y;                     // 对 x 和 y 的对应位进行 AND 运算
```

在第三条语句之后，`z`的值将为 4（二进制 100）。这是因为`x`和`y`中的对应位按如下方式组合：

| `x` | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `y` | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| `x & y` | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |

显然，变量实际拥有的位数比我这里展示的要多，但额外的位全部为 0。变量`x`和`y`中只有一处对应位同时为 1，即从右数第三位；这是唯一一个`AND`运算结果为 1 的情况。

> **警告**
>
> 切勿混淆位运算符和逻辑运算符，这一点非常重要。通常，表达式`x & y`产生的结果与`x && y`截然不同。你可以尝试一下看看。

按位 `OR` 运算符`|`的规则是：如果对应位中有一个或两个为 1，则结果为 1；否则结果为 0。我们来看一个具体示例。如果你使用`|`运算符将相同的`x`和`y`值组合起来，例如以下语句：

```c
int z = x | y;                    // 对 x 和 y 的位进行 OR 运算
```

结果将如下所示：

| `x` | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `y` | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| `x \| y` | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 |

因此，存储在`z`中的值将为 15（二进制 1111）。

按位 `XOR` 运算符`^`的规则是：如果两个位不同，则结果为 1；如果相同，则结果为 0。再次使用相同的初始值，请看以下语句：

```c
int z = x ^ y;                    // 对 x 和 y 的位进行异或运算
```

这将导致`z`包含值 11（二进制 1011），因为位按如下方式组合：

| `x` | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `y` | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| `x ^ y` | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 1 |

单目运算符`~`会翻转其操作数的位，即 1 变为 0，0 变为 1。你可以像之前一样将此运算符应用于值为 13 的`x`：

```c
int z = ~x;                       // 存储 x 的 1 的补码
```

执行此语句后，`z`的值将为 -14。位设置如下：

| `x` | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `~x` | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 |

值 1111 0010 是负整数的二进制补码表示中的 -14。如果你不熟悉二进制补码形式并想了解它，附录 A 中有相关描述。

C23 声明二进制补码形式是唯一接受的表示形式，例如，对于有符号 8 位类型，其范围为 –128 到 127。

```c
// 程序 3.09e 寻找极限值
#include <stdio.h>            //用于命令行输入和输出
#include <limits.h>         // 用于整数类型的极限值
int main(void)
{
    printf("char 类型的变量存储的值从 %d 到 %d\n", CHAR_MIN, CHAR_MAX);
    return 0;
}
```

移位运算符将左操作数的位向右操作数指定的位数移动。你可以使用以下语句指定左移操作：

```c
int value = 12;
int shiftcount = 3;                  // 要移动的位数
int result = value << shiftcount;    // 左移 shiftcount 位
```

变量`result`将包含值 96。`value`中的二进制数是 `0000 1100`。这些位向左移动三位，右侧补入 0，因此 `value << shiftcount` 的值作为二进制数将是 `0110 0000`。

右移运算符将位向右移动，但它比左移稍微复杂一些。对于`unsigned`值，左侧（位右移后空出的位置）补入的位用 0 填充。让我们看看这在实践中是如何工作的。假设你声明一个变量：

```c
unsigned int value = 65372U;
```

作为一个 2 字节变量中的二进制值，这是 `1111 1111 0101 1100`。

假设你现在执行以下语句：

```c
unsigned int result = value >> 2;      // 右移两位
```

`value`中的位将向右移动两位，左端补入 0，结果值将存储在`result`中。在二进制中，这将是 `0011 1111 1101 0111`，即十进制值 16343。

对于负的有符号值，最左边的位将为 1，右移的结果取决于你的系统。在大多数情况下，符号位会被传播，因此右侧补入的位是 1 位，但在某些系统上，这种情况下也会补入 0。让我们看看这如何影响结果。假设你用以下语句定义一个变量：

```c
int new_value = -164;
```

这恰好与你之前使用的无符号值具有相同的位模式 `1111 1111 0101 1100`；请记住，这是该值的二进制补码表示。假设你现在执行以下语句：

```c
int new_result = new_value >> 2;       // 右移两位
```

这会将`new_value`中的值向右移动两个位位置，结果将存储在`new_result`中。如果符号位被传播（通常情况如此），则随着位向右移动，左侧将插入 1，因此`new_result`最终将为 `1111 1111 1101 0111`。这是十进制值 –41，这可能是你所期望的，因为它相当于 –164/4。然而，如果符号位没有被传播（在某些计算机上可能发生），则`new_result`中的值将为 `0011 1111 1101 0111`。因此，在这种情况下右移 2 位将值 –164 更改为 +16343，这或许是一个相当出乎意料的结果。

### 位运算符的 `op=` 用法

你可以在赋值操作符`op=`中使用所有二元位运算符，但取反运算符`~`除外，因为它是一元运算符。如第 2 章所述，形如

```c
lhs op= rhs;
```

的语句等价于

```c
lhs = lhs op (rhs);
```

这意味着如果你编写

```c
value <<= 4;
```

其效果是将整数变量`value`的内容左移四个二进制位。这与以下写法完全相同：

```c
value = value << 4;
```

其他二元运算符也可以进行类似操作。例如，你可以编写以下语句：

```c
value &= 0xFF;
```

其中`value`是一个整数变量。这等价于：

```c
value = value & 0xFF;
```

其效果是保留最右边的 8 位不变，并将其他所有位设置为 0。这被称为**掩码操作**，因为它就像在字节上放置了一个掩码（位模式），其位被隐藏在`|`运算符之后。

### 使用位运算符

位运算符在学术层面看起来很有趣；它们是每个程序员都必须掌握的一套强大工具。在某些情况下，可以使用它们实现优雅的解决方案；例如，在网络领域，存在子网掩码，通过使用按位与（AND）来划分 IPv4（32 位）网络（这是一项非常重要的任务，以至于有专门的子网计算器来辅助完成；尽管如此，理解底层的位运算仍然至关重要）。在编程竞赛中，位运算被广泛使用，因为代码必须尽可能短，有时甚至需要混淆（[`www.ioccc.org`](http://www.ioccc.org)）。然而，它们到底有什么用呢？在日常程序中并不常见，但在某些领域却非常有用。按位与 `&` 和按位或 `|` 的一个主要用途是测试和设置整数变量中的单个位。借助这一能力，你可以使用单个位来存储涉及二选一的数据。例如，你可以用一个整数变量来存储一个人的多个特征。你可以用 1 位存储此人是男性还是女性，再用另外 3 位指定此人是否会说法语、德语或意大利语。你还可以用另一位来记录此人的薪水是否达到 50,000 美元或更高。因此，仅用 4 位，你就记录了一组相当丰富的数据。让我们看看具体如何实现。

只有当两个组合位都为 1 时结果才为 1，这一特性意味着你可以使用 `&` 运算符来选择整数变量的一部分，甚至只选择单个位。你首先定义一个值，通常称为**掩码**，用于选择你想要的位。该掩码在你想要保留的位位置上值为 1，在你想要丢弃的位位置上值为 0。然后，你可以将此掩码与你想要从中选择的值进行按位与（AND）运算。来看一个例子。你可以用以下语句定义掩码：

```
unsigned int male       = 0x1;         // 选择第一个（最右边）位的掩码
unsigned int french     = 0x2;         // 选择第二个位的掩码
unsigned int german     = 0x4;         // 选择第三个位的掩码
unsigned int italian    = 0x8;         // 选择第四个位的掩码
unsigned int payBracket = 0x10;        // 选择第五个位的掩码
```

在每种情况下，值为 1 的位表示特定条件为真。这些掩码在二进制中各自挑选出一个单独的位，因此你可以有一个 `unsigned int` 类型的变量 `personal_data`，用于存储关于一个人的五项信息。如果第一位是 1，则表示此人是男性；如果第一位是 0，则表示此人是女性。如果第二位是 1，则表示此人会说法语；如果为 0，则表示此人不会说法语。以此类推，直到数据值右端的全部 5 位。

因此，你可以用以下语句测试变量 `personal_data` 中是否包含德语使用者：

```
if(personal_data & german)
/* 如果此人说德语，则执行某些操作 */
```

表达式 `personal_data & german` 在对应掩码 `german` 的位为 1 时非零（即 `true`），否则为 0。

当然，你也可以将多个涉及使用掩码选择单个位的表达式与逻辑运算符组合起来。你可以用以下语句测试某人是否是一位会说法语或意大利语的女性：

```
if(!(personal_data & male) && ((personal_data & french) ||
(personal_data & italian)))
// 我们找到了一位会说法语或意大利语的女性
```

如你所见，测试单个位或位的组合非常容易。你也可以将 `if` 语句写成这样：

```
if(!(personal_data & male) && (personal_data & (french | italian)))
// 我们找到了一位会说法语或意大利语的女性
```

这里，`french`和`italian`掩码通过`OR`运算组合在一起，生成一个将这两个位都设为 1 的值。如果`personal_data`中`french`或`italian`位为 1，则将此结果与`personal_data`进行`AND`运算的结果将为 1。

你唯一需要理解的另一件事是如何设置单个位。`OR`运算符在此发挥作用。你可以使用与测试位时相同的掩码，通过`OR`运算符来设置变量中的单个位。如果你想设置`personal_data`以记录一个人说法语，可以这样写：

```
personal_data |= french;               // 将第二位设置为 1
```

提醒一下，上面的语句与下面的语句完全相同：

```
personal_data = personal_data|french;  // 将第二位设置为 1
```

`personal_data`中从右数第二位将被设置为 1，而所有其他位保持不变。由于`|`运算符的工作方式，你可以在一条语句中设置多个位：

```
personal_data |= french | german | male;
```

这将设置相应的位，以记录一位说法语和德语的男性。如果`personal_data`之前记录了此人说意大利语，该位仍会被设置，因为`OR`运算符是累加性的。如果一个位已被设置，它将保持设置状态。

那么如何重置一个位呢？假设你想将男性位改为女性。这相当于将一个 1 位重置为 0，需要使用`~`运算符配合按位`AND`：

```
personal_data &= ~male;                // 将男性重置为女性
```

这样做的原理是：`~male`会在表示男性的位上设置为 0，而所有其他位设置为 1。因此，对应于男性的位将被设置为 0：任何值与 0 进行`AND`运算结果都是 0，而所有其他位保持不变。如果另一位是 1，那么`1&1`的结果仍然是 1。如果另一位是 0，那么`0&1`的结果仍然是 0。

我使用了用位来记录特定个人数据项的例子。如果你要使用 Windows 应用程序编程接口（API）为 PC 编程，你经常会使用单个位来记录各种窗口参数的状态，因此按位运算符在这种情况下非常有用。

其他很好的例子（技巧或更恰当地说，技术）如下：

将字母转换为小写（本章前面已提及）：

```
letter =  (letter | ' ');
```

诀窍在于空格的 ASCII 值是 32，因为小写“a”是 65，大写“A”是 97（97 – 65 = 32）。

交换两个整数：这个著名的技巧用于仅使用两个整数变量来交换两个整数。其美妙之处在于我们不需要临时变量。

最常见的交换变量 x 和 y 的解法是：

```
tmp = x;
x = y;
y = tmp;
```

另一方面，以下算法也能完成同样的操作：

```
x ^= y;
y = x ^ y;
x ^= y;
```

这是一个非常著名的按位技巧，可以省去一步来交换两个整数；然而，这并非一目了然。可能不推荐初学者使用，并且可以将其封装到一个带有有意义函数名和注释的函数中。

始终要考虑这样一个建议：有时编写更长/更冗长的代码比编写精炼的代码更好（直到你对语言本身掌握得足够充分）。

如前所述，有一些按位技术可以将字符转换为小写/大写，或在这两种状态之间反转：

```
反转文本大小写：letter ^= ' ';
转换为小写：letter |= ' ';
转换为大写：letter &= '_';
```

右移和左移运算符在最后一个例子（3.9）中已经看到，分别是`n << 1;`和`n >> 1;`，并且我们可以轻松检查数字是否为奇数——`(n & 1) == 1`——当然，取反即可检查是否为偶数。

位的切换可以通过使用 XOR 运算符（^）来实现。如果与 1（掩码）进行 XOR 运算，则位会切换；如果掩码为 0，则保持其值。这样，使用位 1 掩码，我们无需关心第一位是什么值即可切换值。因此，如果我们对字符串应用掩码进行 XOR 运算，它将变成一个不同的（隐藏的）字符串，之后我们可以使用相同的掩码来恢复其原始值。这是一种流行的（简单的）加密文本的密码（尽管 XOR 可用于更高级的密码算法，但这超出了本书的范围）：

```
// 程序 3.9d XOR 切换，加密
#include 
#include 
int main(void)
{
char key = 'C';
char sentence[] = "Fibonacci allows converting miles to kms";
int len = strlen(sentence);    // 包含在 string.h 中的函数，用于获取字符串长度
// 编码消息（使用 XOR 切换位）
printf("编码后的消息：\n");
for (int i = 0; i < len; i++)
{
sentence[i] = sentence[i] ^ key;
printf("%c", sentence[i]);
}
printf("\n\n");
// 解码消息
printf("解码后的消息：\n");
for (int i = 0; i < len; i++)
{
sentence[i] = sentence[i] ^ key;
printf("%c", sentence[i]);
}
return 0;
}
```

不用担心示例中的 `string.h` 头文件。我们将在后续章节中介绍字符串。

甚至更复杂的计算也可以用按位运算完成，例如，用于检查数据包错误的 CRC（循环冗余校验），以及平均值、阶乘、素数计算、位计数、排列等。

请记住，优化源代码并不总是好的。当前的编译器足够智能（包括优化参数）来处理这些按位技巧及更多；然而，对于这种高级语言来说，它们对于管理底层计算机资源（内存、套接字等）的语句总是有帮助的。

#### 动手试一试：使用按位运算符

让我们在一个略有不同的示例中练习一些按位运算符，但使用前面讨论过的相同原理。这个示例说明了如何使用掩码从变量中选择多个位。你将编写一个程序，在变量中设置一个值，然后使用按位运算符反转十六进制数字的顺序。代码如下：

```
// 程序 3.10 练习按位运算符
#include 
int main(void)
{
unsigned int original = 0xABC;
unsigned int result = 0;
unsigned int mask = 0xF;    // 最右边的四位
printf("\n original = %X", original);
// 将第一个数字插入 result
result |= original & mask;  // 将 original 的右边 4 位放入 result
// 获取第二个数字
original >>= 4;             // 将 original 右移四位
result <<= 4;               // 为下一个数字腾出空间
result |= original & mask;  // 将 original 的右边 4 位放入 result
// 获取第三个数字
original >>= 4;             // 将 original 右移四位
result <<= 4;               // 为下一个数字腾出空间
result |= original & mask;  // 将 original 的右边 4 位放入 result
printf("\t result = %X\n", result);
return 0;
}
```

这将产生以下输出：

```
original = ABC  result = CBA
```

#### 工作原理

该程序使用了之前讨论过的掩码概念。`original`中最右边的十六进制数字是通过表达式`original & mask`将值与`mask`进行`AND`运算得到的。这会将所有其他十六进制数字设置为 0。`mask`作为二进制数的值是：

```
0000 0000 0000 1111
```

你可以看到，只有`original`中右边的 4 位被保留。这 4 位中任何为 1 的位在结果中仍为 1，任何为 0 的位仍为 0。所有其他位都将为 0，因为任何值与 0 进行`AND`运算结果都是 0。

一旦你选择了最右边的 4 位，就可以通过以下语句存储结果：

```
result |= original & mask;  // 将 original 的右边 4 位放入 result
```

`result`的内容与`|=`右侧表达式产生的十六进制数字进行`OR`运算。

要获取`original`中的第二个数字，你需要将其移动到第一个数字所在的位置。你可以通过将`original`的内容右移四个位位置来实现：

```
original >>= 4;             // 将 original 右移四位
```

第一个数字被移出并丢失。

为了给 `original` 的下一个数字腾出空间，你需要使用以下语句将 `result` 的内容左移四位：

```
result <<= 4;               // 为下一个数字腾出空间
```

现在，你需要将 `original` 中的第二个数字（此时位于第一个数字位置）插入到 `result` 中。你可以通过以下语句实现：

```
result |= original & mask;  // 将 original 的右四位放入 result
```

要获取第三个数字，只需重复此过程。显然，你可以根据需要重复任意多次。

## 位精确整数

C23 引入了 `BitInt(N)` 和 `unsigned _BitInt(N)`，以及用于最大位宽的 `BITINT_MAXWIDTH` 宏。借助它们，程序员可以定义大小精确为 N 位的整数。

在大多数应用中，传统的 8、16、32、64 位宽整数足以满足大多数整数表示的使用场景。然而，某些场景需要精确的位宽，例如密码、哈希（SHA-256）、IP 地址和 RGB 颜色模型。

此外，我们还可以为 `_BitInt(N)` 和 `unsigned _BitInt(N)` 分别添加 `wb` 和 `uwb` 整数字面量后缀。

最后但同样重要的是，需要澄清的是，目前这种特定位整数没有格式说明符；因此，我们需要使用接近的更宽范围。例如，在大多数情况下，我们可以使用 `%lld`，或者在 64 位机器上使用 `%ld`。对于以下示例，我们使用 4 位，因此 `%d` 就足够了，尽管编译器会按预期抛出警告。

```
/* 程序 10a _BitInt 示例 */
// 使用以下命令编译：clang-16 -std=c2x Program3_10a.c
#include
#include
int main(void)
{
_BitInt (4) x = 7wb;
unsigned _BitInt (4) y = 12uwb;
printf("不大于 %d\n", BITINT_MAXWIDTH);
printf("x = %d\n", x);
printf("y = %d\n", y);
return 0;
}
```

当使用 clang（当前版本）编译时，我们会遇到

```
bitint.c:16:23: warning: format specifies type 'int' but the argument has type '_BitInt(4)' [-Wformat]
printf("== %d\n", y);
```

输出为

```

```

## 现代位实用工具

用于计数 1 和 0 等！在 C23 中，位实用函数、宏和类型被引入到一个名为 `stdbit.h` 的新头文件中，非常实用。这些可用于检查多种整数类型。为了最大限度地减少与遗留代码和第三方库的冲突，所有这些项都以 `stdc_` 开头。

`stdbit.h` 仍有待实现。然而，以下是这些新函数的描述，它们将使开发人员的生活更轻松（在程序员面试中能够访问此实现将非常棒）。

这个新头文件使这类任务性能更高，且不依赖第三方库，从而使代码更加一致。

例如，要计算一个对象中的 1 位数量：

```
unsigned int stdc_count_ones_uc(unsigned char value);
unsigned int stdc_count_ones_us(unsigned short value);
unsigned int stdc_count_ones_ui(unsigned int value);
unsigned int stdc_count_ones_ul(unsigned long value);
unsigned int stdc_count_ones_ull(unsigned long long value);
generic_return_type stdc_count_ones(generic_value_type value);
```

正如我们可以推断的，这些函数的后缀类似于格式说明符的数据类型，空白表示类型通用宏。

我们可以对其余函数使用 `uc`、`us`、`ui`、`ul`、`ull` 和空后缀进行相同操作：

```
stdc_bit_ceil*()
stdc_bit_floor*()
stdc_bit_width*()
stdc_count_ones*()
stdc_count_zeros*()
stdc_first_leading_one*()
stdc_first_leading_zero*()
stdc_first_trailing_one*()
stdc_first_trailing_zero*()
stdc_has_single_bit*()
stdc_leading_ones*()
stdc_leading_zeros*()
stdc_trailing_ones*()
stdc_trailing_zeros*()
```

一个可能的功能示例（当有适当实现时）将是

```
/* 程序 3.10b 新的位运算函数。*/
#include
// 尚未实现
#include
int main(void)
{
    unsigned int ui = 48; // 0b110000
    printf("%d\n", stdc_trailing_zeros_ui(ui));
    return 0;
}
```

输出为 4。

`stdbit.h` 还提供了用于识别字节序的宏：

```
__STDC_ENDIAN_BIG__
__STDC_ENDIAN_LITTLE__
__STDC_ENDIAN_NATIVE__
```

我们可以在以下代码片段中看到它们的作用：

```
if (__STDC_ENDIAN_NATIVE__ == __STDC_ENDIAN_LITTLE__)
{
    printf("这是小端序。\n");
}
else if (__STDC_ENDIAN_NATIVE__ == __STDC_ENDIAN_BIG__)
{
    printf("这是大端序。\n");
}
else {
    printf("这是混合端序吗？\n");
}
```

附录 A 讨论了更多关于字节序的细节；我们提供了在 C23 中使用的简单示例以及与 gcc 的比较。

## 设计一个程序

你已经成功到达第 3 章的末尾，现在你将应用到目前为止所学的内容来构建一个有用的程序。

### 问题

问题是编写一个简单的计算器，能够执行加法、减法、乘法、除法以及求一个数除以另一个数的余数。程序必须允许以自然的方式输入要执行的计算，例如 5.6 * 27 或 3 + 6。

### 分析

所有涉及的数学运算都很简单，但输入的处理增加了一点复杂性。你需要对输入进行检查，以确保用户没有要求计算机执行不可能的操作。你必须允许用户一次性输入计算，例如：

```
34.87 + 5
```

或

```
9 * 6.5
```

编写此程序涉及的步骤如下：

*   获取用户希望计算机执行的计算的输入。
*   检查输入以确保其可理解。
*   执行计算。
*   显示结果。

### 解决方案

本节概述了解决问题所需的步骤。

#### 步骤 1

获取用户输入相当容易。你将使用 `printf()` 和 `scanf()`，因此需要包含 `stdio.h` 头文件。我唯一要引入的新内容是你获取输入的方式。正如我之前所说，与其分别要求用户输入每个数字，然后询问要执行的操作，不如让用户以更自然的方式输入。你可以这样做，因为 `scanf()` 的工作方式，但我将在你看到程序的第一部分后讨论其细节。让我们从读取输入的代码开始程序：

```
// 程序 3.11 一个计算器
#define _CRT_SECURE_NO_WARNINGS
#include 
int main(void)
{
    double number1 = 0.0;            // 第一个操作数，十进制数
    double number2 = 0.0;            // 第二个操作数，十进制数
    char operation = 0;              // 操作符 - 必须是 +、-、*、/ 或 %
    printf("\n 输入计算式\n");
    scanf("%lf %c %lf", &number1, &operation, &number2);
    /* 加上程序的其余代码 */
    return 0;
}
```

`scanf()` 输入函数相当智能。通常，你不需要在单独的行上输入每个输入数据项。只需要在每个输入项之间有一个或多个空白字符即可。（通过按空格键、Tab 键或 Enter 键创建空白字符。）不过在这里，你甚至不需要空白字符，因为数字由操作符分隔，并且 `scanf()` 不会将操作符作为第一个数字的一部分处理。

#### 步骤 2

接下来，你必须检查输入是否正确。最明显的检查是确认要执行的操作是否有效。你已经确定有效的操作是 `+`、`-`、`/`、`*` 和 `%`，因此你需要检查操作是否属于其中之一。

如果操作是 `/` 或 `%`，你还需要检查第二个数字是否为 0。如果右操作数为 0，这些操作是无效的。你可以使用 `if` 语句进行所有这些检查，但 `switch` 语句提供了更好的方式，因为它比一系列 `if` 语句更容易理解：

```
// Program 3.11 A calculator
#include 
int main(void)
{
    double number1 = 0.0;           // 第一个操作数值，十进制数
    double number2 = 0.0;           // 第二个操作数值，十进制数
    char operation = 0;             // 操作符 - 必须是 +, -, *, /, 或 %
    printf("\nEnter the calculation\n");
    scanf("%lf %c %lf", &number1, &operation, &number2);
    switch(operation)
    {
        case '+':                     // 加法无需检查
            /* 加法代码 */
            break;
        case '-':                     // 减法无需检查
            /* 减法代码 */
            break;
        case '*':                     // 乘法无需检查
            /* 乘法代码 */
            break;
        case '/':
            if(number2 == 0)            // 检查第二个操作数是否为零
                printf("\n\n\aDivision by zero error!\n");
            else
                /* 除法代码 */
            break;
        case '%':                     // 检查第二个操作数是否为零
            if((long)number2 == 0)
                printf("\n\n\aDivision by zero error!\n");
            else
                /* 取余代码 */
            break;
        default:                      // 如果执行到这里，操作无效
            printf("\n\n\aIllegal operation!\n");
            break;
    }
    /* 加上程序其余代码 */
    return 0;
}
```

取余运算符对 `float` 或 `double` 类型没有意义，因为它们可以表示精确结果。只对整数操作数应用 `%` 运算符才有意义。因此，在应用运算符之前，你需要将操作数转换为整数。当运算符是 `%` 时，你将第二个操作数强制转换为整数类型。这是因为仅检查第二个操作数是否为零是不够的——你必须确保 `number2` 的值在转换为 `long` 类型后不会为零。例如，值 0.5 不是零，但转换为整数后会变成零。

#### 步骤 3 和 4

现在你已经检查了输入，可以计算结果了。这里有一个选择。你可以在 `switch` 中计算每个结果并存储起来，在 `switch` 之后输出，或者直接在每个 `case` 中输出结果。我们选择后一种方法。你需要添加的代码如下：

```
// Program 3.11 A calculator
#include 
int main(void)
{
    double number1 = 0.0;            //* 第一个操作数值，十进制数  */
    double number2 = 0.0;            //* 第二个操作数值，十进制数 */
    char operation = 0;              //* 操作符 - 必须是 +, -, *, /, 或 %  */
    printf("\nEnter the calculation\n");
    scanf("%lf %c %lf", &number1, &operation, &number2);
    switch(operation)
    {
        case '+':                     // 加法无需检查
            printf("= %lf\n", number1 + number2);
            break;
        case '-':                     // 减法无需检查
            printf("= %lf\n", number1 - number2);
            break;
        case '*':                     // 乘法无需检查
            printf("= %lf\n", number1 * number2);
            break;
        case '/':
            if(number2 == 0)            // 检查第二个操作数是否为零
                printf("\n\n\aDivision by zero error!\n");
            else
                printf("= %lf\n", number1 / number2);
            break;
        case '%':                     // 检查第二个操作数是否为零
            if((long)number2 == 0)
                printf("\n\n\aDivision by zero error!\n");
            else
                printf("= %ld\n", (long)number1 % (long)number2);
            break;
        default:                      // 如果执行到这里，操作无效
            printf("\n\n\aIllegal operation!\n");
            break;
    }
    return 0;
}
```

注意在计算模运算时，如何将两个数字从 `double` 强制转换为 `long`。这是因为在 C 语言中，`%` 运算符只适用于整数。

剩下的就是尝试运行它！以下是一些典型的输出：

```
Enter the calculation
25*13
= 325.000000
```

另一个例子：

```
Enter the calculation
999/3.3
= 302.727273
```

再举一个例子：

```
Enter the calculation
7%0
Division by zero error!
```

## 本章小结

本章以一个相当复杂的示例结束。在前两章中，你可以做一些相当有用的事情，但无法在程序启动后控制操作的顺序。在本章中，你学习了如何使用用户输入的数据或执行过程中计算出的结果来决定接下来发生什么。

你学习了如何比较值，并使用 `if`、`if-else`、`else-if` 和 `switch` 语句根据比较结果确定执行顺序。你现在还知道如何使用逻辑运算符将比较结果组合成更复杂的逻辑表达式。你现在应该对在程序代码中做出决策和选择不同路径有了很好的掌握。

在下一章中，你将学习如何编写更强大的程序：能够重复执行一组语句直到满足某个条件的程序。到第 4 章结束时，这个计算器程序将只是小菜一碟。

练习

以下练习让你能够尝试本章所学的内容。如果遇到困难，请回顾本章寻求帮助。如果仍然卡住，你可以从 Apress 网站的源代码/下载区域（[`www.apress.com`](http://www.apress.com)）下载解决方案，但这应该是最后的手段。

**练习 3-1.** 编写一个程序，首先允许用户选择以下两个选项之一：

1.  将温度从摄氏度转换为华氏度。
2.  将温度从华氏度转换为摄氏度。

然后程序应提示输入温度值，并输出转换后的新值。要将摄氏度转换为华氏度，可以将值乘以 1.8 然后加上 32。要将华氏度转换为摄氏度，可以从值中减去 32，然后乘以 5，再除以 9。

**练习 3-2.** 编写一个程序，提示用户以三个整数值的形式输入日期：月份、日期和年份。例如，当用户输入 12 31 2003 时，程序应输出日期形式为 31st December 2003。

你需要确定何时在日期值后附加 *th*、*nd*、*st* 和 *rd*。不要忘记 1st、2nd、3rd 和 4th，但也要注意 11th、12th、13th 和 14th，以及 21st、22nd、23rd 和 24th。

**练习 3-3.** 编写一个程序，根据从键盘输入的数量计算价格，假设单价为 5 美元，数量超过 30 时享受 10% 的折扣，数量超过 50 时享受 15% 的折扣。

**练习 3-4.** 修改本章最后一个实现计算器的示例，让用户可以选择输入 `y` 或 `Y` 来执行另一个计算，输入 `n` 或 `N` 来结束程序。（注意：这里你必须使用 `goto` 语句，但你将在下一章学习更好的方法。）