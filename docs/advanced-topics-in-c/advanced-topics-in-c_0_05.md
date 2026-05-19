# 第 5 章 栈与队列

在本章中，我们将解释以下内容：

*   抽象数据类型的概念
*   什么是栈
*   如何使用数组实现栈
*   如何使用链表实现栈
*   如何创建供其他程序使用的头文件
*   如何为通用数据类型实现栈
*   如何将表达式从中缀转换为后缀
*   如何计算算术表达式
*   什么是队列
*   如何使用数组实现队列
*   如何使用链表实现队列

5.1 抽象数据类型

我们熟悉声明给定类型（例如 `double`）的变量，然后对这些变量执行操作（例如，加、乘、赋值），而无需知道这些变量在计算机中**如何**存储的概念。在这种情况下，编译器设计者可以更改 `double` 变量的存储方式，而程序员不必修改任何使用 `double` 变量的程序。这就是抽象数据类型的一个例子。

*抽象数据类型*允许用户操作该数据类型，而无需了解该数据类型在计算机中是如何表示的。换句话说，对用户而言，他只需要知道可以对该数据类型执行哪些操作。实现该数据类型的人可以自由更改其实现，而不会影响用户。

在本章中，我们将展示如何将栈和队列实现为抽象数据类型。

5.2 栈

*栈*是一种线性列表，其中项目在一端添加，并从同一端删除。这个概念可以用放在桌子上的一“摞盘子”来形象说明，一个叠在另一个上面。当需要盘子时，从摞顶取走。当洗好一个盘子时，它被添加到摞顶。请注意，如果现在需要盘子，取走的是这个“最新”的盘子。栈体现了“后进先出”的特性。

为了说明栈的概念，我们将使用一个整数栈。我们的目标是定义一个名为 `Stack` 的数据类型，以便用户可以声明此类型的变量并以各种方式操作它。这些方式有哪些？

如前所述，我们需要向栈中添加一个项目；常用的术语是 *push*（压入）。我们还需要从栈中取出一个项目；常用的术语是 *pop*（弹出）。

在我们尝试从栈中取出东西之前，最好确保栈中有东西，换句话说，它不为*空*。我们需要一个操作来测试栈是否为空。

有了这三个操作——*push*、*pop* 和 *empty*——让我们说明如何使用它们来读取一些数字并以相反的顺序打印它们。例如，假设我们有这些数字：

```
        36 15 52 23
```

并且我们想要打印以下内容：

```
        23 52 15 36
```

我们可以通过将每个新数字添加到栈 `S` 的顶部来解决这个问题。在所有数字都被放入栈后，我们可以将栈描绘如下：

```
        23      （栈顶）
        52
        15
        36      （栈底）
```

接下来，我们一次一个地移除数字，并在移除时打印每个数字。

我们需要一种方法来指示何时所有数字都已读取完毕。我们将使用 `0` 来结束数据。解决这个问题的逻辑可以表示如下：

```
        创建一个空栈 S
        读取(num)
        当 (num != 0) 时 {
           将 num 压入 S
           读取(num)
        }
        当 (S 不为空) 时 {
           从 S 弹出到 num //将 S 顶部的数字存储到 num 中
           打印 num
        }
```

我们现在展示如何实现一个整数栈及其操作。

5.2.1 使用数组实现栈



在栈（存储整数）的数组实现中，我们使用一个整数数组（例如 `ST`）来存储数字，并使用一个整数变量（例如 `top`）来保存栈顶元素的下标（索引）。

由于我们使用数组，需要知道其大小才能声明它。我们需要根据问题信息来确定数组的合理大小。我们将使用符号常量 `MaxStack`。如果尝试向栈中压入超过 `MaxStack` 个元素，我们将报告*栈溢出*错误。

我们可以使用以下代码定义数据类型 `Stack`：

```
        typedef struct {
           int top;
           int ST[MaxStack];
        } StackType, *Stack;
```

`top` 的有效取值范围是从 `0` 到 `MaxStack-1`。初始化栈时，我们将 `top` 设置为无效下标 `-1`。

现在，我们可以这样声明一个栈变量 `S`：

```
        Stack S;
```

请注意，`Stack` 被声明为指向我们称为 `StackType` 的结构体的指针。因此，例如，`S` 是一个指向由变量 `top` 和数组 `ST` 组成的结构体的指针。这是必要的，因为 `top` 和 `ST` 需要被 *push* 和 *pop* 例程修改，并且这些修改需要被调用函数（例如 `main`）知晓。这可以通过向它们传递指针来实现，实际上就是传递 `Stack` 变量。

要使用栈，首要任务是创建一个空栈。这通过为 `StackType` 分配存储空间，将其地址赋给一个 `Stack` 变量，并将 `top` 设置为 `-1` 来完成。我们可以使用以下代码：

```
        Stack initStack() {
           Stack sp = (Stack) malloc(sizeof(StackType));
           sp -> top = -1;
           return sp;
        }
```

例如，在 `main` 中，我们可以这样声明并初始化一个栈 `S`：

```
        Stack S = initStack();
```

当这条语句执行时，内存中的情况可以用图 5-1 来表示。

![9781430264002_Fig05-01.jpg](img/9781430264002_Fig05-01.jpg)

图 5-1. 栈在内存中的数组表示

这表示空栈。在使用栈时，我们需要一个函数来判断栈是否为空。我们可以使用以下代码：

```
        int empty(Stack S) {
           return (S -> top == -1);
        }
```

这仅仅是检查 `top` 的值是否为 `-1`。

栈的主要操作是 *push* 和 *pop*。要将一个项目 `n` 压入栈，我们必须将其存储在 `ST` 中，并更新 `top` 使其指向它。基本思路如下：

```
        将 top 加 1
        将 ST[top] 设置为 n
```

但是，我们必须防止在栈已满时尝试向其中添加内容。当 `top` 的值为 `MaxStack-1`（最后一个元素的下标）时，栈已满。在这种情况下，我们将报告栈已满并终止程序。以下是 `push` 函数：

```
        void push(Stack S, int n) {
           if (S -> top == MaxStack - 1) {
              printf("\nStack Overflow\n");
              exit(1);
           }
           ++(S -> top);
           S -> ST[S -> top] = n;
        }
```

为了说明，在将数字 36、15、52 和 23 压入 `S` 之后，内存中的情况如图 5-2 所示。

![9781430264002_Fig05-02.jpg](img/9781430264002_Fig05-02.jpg)

图 5-2. 压入 36、15、52 和 23 后的栈视图

最后，要从栈中弹出一个项目，我们返回 `top` 位置的值，并将 `top` 减 `1`。基本思路如下：

```
        将 hold 设置为 ST[top]
        将 top 减 1
        返回 hold
```

同样，我们必须防止尝试从空栈中取出内容。如果栈为空且调用了 `pop`，我们应该怎么做？我们可以简单地报告错误并终止程序。然而，更好的做法是返回某个“异常”值，以指示栈为空。在我们的 `pop` 函数中，我们采用了后一种方法：

```
        int pop(Stack S) {
           if (empty(S)) return RogueValue; //一个符号常量
           int hold = S -> ST[S -> top];
           --(S -> top);
           return hold;
        }
```

请注意，尽管我们编写的 `pop` 函数在栈为空时被调用会执行合理的操作，但更好的做法是程序员在调用 `pop` 之前先确认栈*不*为空（使用 `empty` 函数）。

现在我们编写程序 P5.1，它读取一些以 `0` 结尾的数字，并按逆序打印它们。以下是程序的一次示例运行：

```
        请输入一些整数，以 0 结尾
        1 2 3 4 5 6 7 8 9 0

逆序数字
        9 8 7 6 5 4 3 2 1
```

*程序 P5.1*

```
        #include <stdio.h>
        #include <stdlib.h>
        #define RogueValue -9999
        #define MaxStack 10

typedef struct {
           int top;
           int ST[MaxStack];
        } StackType, *Stack;

int main() {
           Stack initStack();
           int empty(Stack);
           void push(Stack, int);
           int pop(Stack);
           int n;
           Stack S = initStack();
           printf("请输入一些整数，以 0 结尾\n");
           scanf("%d", &n);
           while (n != 0) {
              push(S, n);
              scanf("%d", &n);
           }
           printf("逆序数字\n");
           while (!empty(S))
              printf("%d ", pop(S));
           printf("\n");
        } //end main

Stack initStack() {
           Stack sp = (Stack) malloc(sizeof(StackType));
           sp -> top = -1;
           return sp;
        } //end initStack

int empty(Stack S) {
           return (S -> top == -1);
        } //end empty

void push(Stack S, int n) {
           if (S -> top == MaxStack - 1) {
              printf("\nStack Overflow\n");
              exit(1);
           }
           ++(S -> top);
           S -> ST[S -> top]= n;
        } //end push

int pop(Stack S) {
           if (empty(S)) return RogueValue;
           int hold = S -> ST[S -> top];
           --(S -> top);
           return hold;
        }   //end pop
```

重要的是要观察到，`main` 中使用栈的代码是通过函数 `initStack`、`push`、`pop` 和 `empty` 来操作的，并且没有对栈元素的存储方式做任何假设。这是抽象数据类型的标志——用户无需了解其实现方式即可使用它。

接下来，我们将使用链表来实现栈，但 `main` 函数在解决逆序打印数字的问题时将保持不变。

5.2.2 使用链表实现栈

栈的数组实现具有简单高效的优点。然而，一个主要缺点是需要知道声明数组的大小。必须做出一些合理的猜测，但这可能最终导致数组太小（程序必须终止）或太大（浪费存储空间）。

为了克服这个缺点，可以使用链表。现在，我们只在需要时才为元素分配存储空间。

栈被实现为一个链表，新项目添加到链表的头部。当我们需要弹出栈时，移除头部的项目。

我们将 `Stack` 数据类型定义为指向链表的指针，该链表由其“top”变量定义。因此，一个 `Stack` 变量指向一个变量，该变量指向链表中的第一个项目。与数组实现的情况一样，这是必要的，以便在 `push` 和 `pop` 例程中所做的更改能够被调用函数知晓。我们将使用以下声明：



```
        typedef struct node {
           int num;
           struct node *next;
        } Node, *NodePtr;

typedef struct {
           NodePtr top;
        } StackType, *Stack;
```

按顺序将 `36`、`15`、`52` 和 `23` 压入栈 `S` 后，我们可以将其形象地表示为图 5-3 所示。`S` 是一个指向 `top` 的指针，而 `top` 则是指向栈元素链表的指针。

![9781430264002_Fig05-03.jpg](img/9781430264002_Fig05-03.jpg)

图 5-3. 压入 36、15、52 和 23 后的栈视图

空栈的表示形式如图 5-4 所示。

![9781430264002_Fig05-04.jpg](img/9781430264002_Fig05-04.jpg)

图 5-4. 空栈

创建一个空栈需要为 `StackType` 结构分配存储空间，该结构包含一个单独的指针变量 `top`，并将 `top` 设置为 `NULL`。以下是 `initStack` 函数：

```
        Stack initStack() {
           Stack sp = (Stack) malloc(sizeof(StackType));
           sp -> top = NULL;
           return sp;
        }
```

我们可以通过以下方式测试栈是否为空：

```
        int empty(Stack S) {
           return (S -> top == NULL);
        }
```

这仅仅是检查 `top` 是否为 `NULL`。

要将一个元素压入栈，我们需要为一个节点分配存储空间，并将其添加到链表的头部。以下是 `push` 函数：

```
        void push(Stack S, int n) {
           NodePtr np = (NodePtr) malloc(sizeof(Node));
           np -> num = n;
           np -> next = S -> top;
           S -> top = np;
        }
```

要从栈中弹出一个元素，我们首先检查栈是否为空。如果为空，则返回一个无效值。如果不为空，则返回链表头部的元素，并删除包含该元素的节点。以下是 `pop` 函数：

```
        int pop(Stack S) {
           if (empty(S)) return RogueValue;
           int hold = S -> top -> num;
           NodePtr temp = S -> top;
           S -> top = S -> top -> next;
           free(temp);
           return hold;
        }
```

将这些函数与程序 P5.1 中的 `main` 函数组合在一起，就得到了程序 P5.2，该程序读取一组以 `0` 结尾的数字，并按逆序打印它们。

*程序 P5.2*

```
        #include <stdio.h>
        #include <stdlib.h>
        #define RogueValue -9999

typedef struct node {
           int num;
           struct node *next;
        } Node, *NodePtr;

typedef struct stackType {
           NodePtr top;
        } StackType, *Stack;

int main() {
           Stack initStack();
           int empty(Stack);
           void push(Stack, int);
           int pop(Stack);
           int n;

Stack S = initStack();
           printf("Enter some integers, ending with 0\n");
           scanf("%d", &n);
           while (n != 0) {
              push(S, n);
              scanf("%d", &n);
           }
           printf("Numbers in reverse order\n");
           while (!empty(S))
              printf("%d ", pop(S));
           printf("\n");
        } //end main

Stack initStack() {
           Stack sp = (Stack) malloc(sizeof(StackType));
           sp -> top = NULL;
           return sp;
        }

int empty(Stack S) {
           return (S -> top == NULL);
        }

void push(Stack S, int n) {
           NodePtr np = (NodePtr) malloc(sizeof(Node));
           np -> num = n;
           np -> next = S -> top;
           S -> top = np;
        }

int pop(Stack S) {
           if (empty(S)) return RogueValue;
           int hold = S -> top -> num;
           NodePtr temp = S -> top;
           S -> top = S -> top -> next;
           free(temp);
           return hold;
        }
```

5.3 创建栈头文件

现在我们已经创建了一套用于操作整数栈的声明和函数，可以将它们整合到一个文件中，以便*任何*用户都能访问它们，而无需在其程序中重复编写代码。为了说明这一点，我们创建一个名为 `stack.h` 的文件，并将以下内容放入其中：

```
        #include <stdlib.h>
        #define RogueValue -9999

typedef struct node {
           int num;
           struct node *next;
        } Node, *NodePtr;

typedef struct stackType {
           NodePtr top;
        } StackType, *Stack;

Stack initStack() {
           Stack sp = (Stack) malloc(sizeof(StackType));
           sp -> top = NULL;
           return sp;
        }

int empty(Stack S) {
           return (S -> top == NULL);
        } //end empty

void push(Stack S, int n) {
           NodePtr np = (NodePtr) malloc(sizeof(Node));
           np -> num = n;
           np -> next = S -> top;
           S -> top = np;
        } //end push

int pop(Stack S) {
           if (empty(S)) return RogueValue;
           int hold = S -> top -> num;
           NodePtr temp = S -> top;
           S -> top = S -> top -> next;
           free(temp);
           return hold;
        } //end pop
```

接下来，我们将 `stack.h` 放入 C 函数的“包含库”中。通常，大多数 C 编译器都会有一个名为 `include` 的文件夹。这个文件夹与包含 `stdio.h`、`string.h` 等文件的文件夹是同一个。只需将 `stack.h` 放入此文件夹即可。¹ 现在，任何想要使用栈函数的程序都必须包含以下声明：

```
        #include <stack.h>
```

例如，程序 P5.2 现在可以写成程序 P5.3。

*程序 P5.3*

```
        #include <stdio.h>
        #include <stack.h>

int main() {
           int n;
           Stack S = initStack();
           printf("Enter some integers, ending with 0\n");
           scanf("%d", &n);
           while (n != 0) {
              push(S, n);
              scanf("%d", &n);
           }
           printf("\nNumbers in reverse order\n");
           while (!empty(S))
              printf("%d ", pop(S));
           printf("\n");
        }
```

请注意，由于栈的声明和函数被隐藏在 `stack.h` 中，这个程序变得简短了许多。

5.4 通用栈类型

为了简化说明，我们一直使用整数栈。我们提醒您注意程序中那些与使用整数这一决定相关的部分。

*   在 `Node` 的声明中，我们声明了一个名为 `num` 的 `int` 类型变量。
*   在 `push` 中，我们传递了一个 `int` 类型的参数。
*   在 `pop` 中，我们返回了一个 `int` 类型的结果。

`initStack` 和 `empty` 不需要任何更改。

这意味着，例如，如果我们需要一个字符栈，就必须在上述所有位置将 `int` 改为 `char`。对于其他类型的栈，也需要进行类似的更改。

如果能在需要不同类型栈时尽量减少所需的更改，那就太好了。我们现在将展示如何实现这一点。

我们的第一个泛化方案允许我们拥有*任何*类型的栈，包括结构体。例如，如果我们有一个表示分数的结构体（参见第 2 章的第 2.4 节），我们就可以拥有一个分数栈。我们也可以拥有诸如 `int`、`char` 和 `double` 等基本类型的栈。为此，我们声明一个名为 `StackData` 的结构体；该结构体将包含构成栈元素的一个或多个字段。

考虑以下内容：

```
        typedef struct {
           //在此声明所有数据字段
           char ch; //例如
        } StackData;
```

无论我们想要哪种类型的栈，都可以在结构体内声明数据字段。在前面的例子中，如果我们想要一个字符栈，就声明一个 `char` 类型的字段。

现在，一个链表节点将由两个字段组成：一个 `StackData` 类型的数据字段，以及一个指向下一个节点的指针字段。以下是其声明：



```
        typedef struct node {
           StackData data;
           struct node *next;
        } Node, *NodePtr;
```

与之前相比，唯一的变化是我们使用了 `StackData` 而非 `int`。

`push` 的主要变化体现在函数头部。我们将：

```
        void push(Stack S, int n)
```

改为：

```
        void push(Stack S, StackData d)
```

在函数体中，我们将：

```
        np -> num = n;
```

改为：

```
        np -> data = d;
```

`pop` 的主要变化同样体现在函数头部。我们将：

```
        int pop(Stack S)
```

改为：

```
        StackData pop(Stack S)
```

在函数体中，我们将：

```
        int hold = S -> top -> num;
```

改为：

```
        StackData hold = S -> top -> data;
```

作为变化，我们将编写 `pop` 函数，使其在调用时若栈为空，则打印一条消息并终止程序。

经过这些修改，现在可以轻松更改我们想要使用的栈类型。我们只需要修改 `StackData` 的声明，包括我们为栈元素所需的一个或多个字段。

举例来说，假设我们想读取一行数据并将其反转打印。我们需要一个字符栈。我们按如下方式声明 `StackData`：

```
        typedef struct {
           char ch;
        } StackData;
```

假设以下语句存储在一个包含文件 `stack.h` 中：

```
        #include <stdlib.h>

typedef struct node {
           StackData data;
           struct node *next;
        } Node, *NodePtr;

typedef struct stackType {
           NodePtr top;
        } StackType, *Stack;

Stack initStack() {
           Stack sp = (Stack) malloc(sizeof(StackType));
           sp -> top = NULL;
           return sp;
        }

int empty(Stack S) {
           return (S -> top == NULL);
        }

void push(Stack S, StackData d) {
           NodePtr np = (NodePtr) malloc(sizeof(Node));
           np -> data = d;
           np -> next = S -> top;
           S -> top = np;
        }

StackData pop(Stack S) {
           if (empty(S)) {
              printf("\nAttempt to pop an empty stack\n");
              exit(1);
           }
           StackData hold = S -> top -> data;
           NodePtr temp = S -> top;
           S -> top = S -> top -> next;
           free(temp);
           return hold;
        }
```

`StackData` 的声明*不*包含在此处。这是可取的，因为每个用户可能需要不同类型的栈，并且必须有机会声明她希望 `StackData` 成为的任何类型。她可以在自己的程序中完成此操作，如程序 P5.4 所示，该程序读取一行输入并将其反转打印。

*程序 P5.4*

```
        #include <stdio.h>

typedef struct {
           char ch;
        } StackData;

#include <stack.h>

int main() {
           StackData temp;
           char c;
           Stack S = initStack();
           printf("Type some data and press Enter\n");
           while ((c = getchar()) != '\n') {
              temp.ch = c;
              push(S, temp);
           }
           printf("\nData in reverse order\n");
           while (!empty(S))
              putchar(pop(S).ch);
           putchar('\n');
        } //end main
```

注意 `#include stack.h` 的位置——它位于 `StackData` 声明*之后*。这是必要的，因为 `stack.h` 中的某些函数/声明引用了 `StackData`。

还要注意，栈函数处理的是数据类型 `StackData`。即使我们想要一个“字符栈”，字符也必须先存储在 `StackData` 变量（使用 `temp`）中，然后才能压入栈中。类似地，`pop` 返回一个 `StackData` 值；我们必须检索返回值的 `ch` 字段才能获取字符。

以下是程序 P5.4 的示例运行：

```
        Type some data and press Enter
        Was it a rat I saw?

Data in reverse order
        ?was I tar a ti saW
```

再举一个例子，如果程序员需要处理分数栈，她可以使用以下代码：



```
        typedef struct {
           int num;
           int den;
        } StackData;
```

5.4.1 示例：十进制转二进制

考虑将一个正整数从十进制转换为二进制的问题。我们可以使用一个整数栈 `S`，通过反复除以 2 并保存余数来实现。算法如下：

```
        初始化 S 为空
        读取数字 n
        while (n > 0) {
          将 n % 2 压入 S
          n = n / 2
        }
        while (S 不为空) 输出 pop(S)
```

该算法实现为程序 P5.5。

*程序 P5.5*

```
        #include <stdio.h>

typedef struct {
           int bit;
        } StackData;

#include <stack.h>

int main() {
           StackData temp;
           int n;
           Stack S = initStack();
           printf("请输入一个正整数: ");
           scanf("%d", &n);
           while (n > 0) {
              temp.bit = n % 2;
              push(S, temp);
              n = n / 2;
           }
           printf("\n 其二进制表示为 ");
           while (!empty(S))
              printf("%d", pop(S).bit);
           printf("\n");
        } //end main

```

再次注意，每个位都必须存储在一个 `StackData` 变量中（这里使用了 `temp`）。程序 P5.5 的一次运行示例如下：

```
        请输入一个正整数: 99

其二进制表示为 1100011
```

5.5 中缀转后缀

考虑表达式 7 + 3 * 4。它的值是多少？如果不知道哪个运算应该先执行，我们可能会从左到右计算为 (7 + 3 = 10) * 4 = 40。然而，正常的算术规则规定乘法*优先级高于*加法。这意味着，在像 7 + 3 * 4 这样的表达式中，乘法 (*) 在加法 (+) 之前执行。据此，其值为 7 + 12 = 19。

当然，我们可以使用括号强制先执行加法，例如 (7 + 3) * 4。这里，括号表示先执行 +。

这些都是*中缀*表达式的例子；运算符 (+， *) 位于其操作数*之间*。中缀表达式的一个缺点是需要使用括号来覆盖正常的*优先级规则*。

另一种表示表达式的方法是使用*后缀*表示法。这里，运算符位于其操作数*之后*，并且无需使用括号来指定先执行哪些运算。例如，后缀形式为

```
        7 + 3 * 4 是 7 3 4 * +
```

而

```
        (7 + 3) * 4 的后缀形式是 7 3 + 4 *
```

一个有用的观察是，操作数在中缀和后缀形式中出现的顺序相同，但运算符的顺序和位置不同。

为什么后缀表示法有用？如前所述，我们不需要括号来指定运算符的优先级。但更重要的是，它是计算表达式的一种便捷形式。

给定表达式的后缀形式，可以按如下方式求值：

```
        初始化一个栈 S 为空
        while 未到达表达式末尾
           从表达式中获取下一个项 x
           if x 是操作数，将其压入 S
           if x 是运算符，从 S 中弹出其操作数，应用该运算符并将结果压入 S
        endwhile
        弹出 S； // 这是表达式的值
```

考虑表达式 (7 + 3) * 4，其后缀形式为 7 3 + 4 *。通过从左到右遍历来求值。

1.  下一个项是 7；将 7 压入 S；S 包含 `7`。
2.  下一个项是 3；将 3 压入 S；S 包含 `7 3`（栈顶在右侧）。
3.  下一个项是 +；从 S 中弹出 3 和 7；对 7 和 3 应用 +，得到 10；将 10 压入 S；S 包含 `10`。
4.  下一个项是 4；将 4 压入 S；S 包含 `10 4`。
5.  下一个项是 *；从 S 中弹出 4 和 10；对 10 和 4 应用 *，得到 40；将 40 压入 S；S 包含 `40`。
6.  我们已到达表达式末尾；弹出 S，得到 40——表达式的结果。

注意，当从栈中弹出操作数时，第一个弹出的是第二个操作数，第二个弹出的是第一个操作数。这对于加法和乘法无关紧要，但对于减法和除法则很重要。作为练习，将以下表达式转换为后缀形式，并使用前面的算法逐步演示其求值过程：(7 – 3) * (9 – 8 / 4)。

当然，最大的问题是如何将中缀表达式转换为后缀？在介绍算法之前，我们注意到它将使用一个*运算符栈*。我们还需要一个*优先级表*，给出运算符的相对优先级。给定任意两个运算符，该表将告诉我们它们是否具有相同的优先级（如 + 和 -），以及如果不相同，哪个优先级更高。

随着算法的进行，它将输出给定表达式的后缀形式。

算法如下：

1.  初始化一个运算符栈 `S` 为空。
2.  从中缀表达式中获取下一个项 `x`；如果没有，则转到步骤 8（`x` 可以是操作数、左括号、右括号或运算符）。
3.  如果 `x` 是操作数，输出 `x`。
4.  如果 `x` 是左括号，将其压入 `S`。
5.  如果 `x` 是右括号，从 `S` 中弹出项并输出弹出的项，直到左括号出现在 `S` 的顶部；弹出左括号并丢弃。
6.  如果 `x` 是运算符，则执行以下操作：

```
    while (S 不为空) 且 (左括号不在 S 顶部) 且
     (与 x 优先级相等或更高的运算符在 S 顶部)
       弹出 S 并输出弹出的项
    将 x 压入 S
    ```

7.  从步骤 2 重复。
8.  弹出 `S` 并输出弹出的项，直到 `S` 为空。

建议你针对以下表达式逐步执行该算法：

```
        3 + 5
        7 – 3 + 8
        7 + 3 * 4
        (7 + 3) * 4
        (7 + 3) / (8 – 2 * 3)
        (7 – 8 / 2 / 2) * ((7 – 2) * 3 – 6)
```

让我们编写一个程序，读取简化的中缀表达式并输出其后缀形式。我们假设操作数是单个数字整数。运算符可以是 +、–、* 或 / 之一。允许使用括号。运算符的通常优先级适用：+ 和 – 具有相同的优先级，低于 * 和 / 的优先级，而 * 和 / 具有相同的优先级。左括号被视为优先级非常低的运算符，低于 + 和 – 的优先级。

我们将通过一个函数 `precedence` 来实现，该函数给定一个运算符，返回一个表示其优先级的整数。只要保持运算符的相对优先级，实际返回的值并不重要。我们将使用以下内容：

```
        int precedence(char c) {
           if (c == '(') return 0;
           if (c == '+' || c == '-') return 3;
           if (c == '*' || c == '/') return 5;
        } //end precedence
```

我们也可以使用 `switch` 语句编写 `precedence`，如下所示：

```
        int precedence(char c) {
           switch (c) {
              case '(': return 0;
              case '+':
              case '-': return 3;
              case '*':
              case '/': return 5;
           }//end switch
        } //end precedence
```

实际值 0、3 和 5 并不重要。只要它们能表示运算符的相对优先级，任何值都可以使用。

我们需要一个函数来读取输入并返回下一个非空白字符。行尾字符将表示表达式的结束。以下是该函数（我们称之为 `getToken`）：

```
        char getToken() {
           char ch;
           while ((ch = getchar()) == ' ') ; //空循环体
           return ch;
        } //end getToken
```

运算符栈只是一个字符栈，我们将使用以下内容来实现它：

```
        typedef struct {
           char ch;
        } StackData;
```



算法的第 6 步要求我们比较栈顶运算符与当前运算符的优先级。如果我们能够在不移除栈顶元素的情况下“窥视”它，这将变得很容易。为此，我们编写了函数 `peek`，并将其添加到 `stack.h` 文件中，该文件包含了栈的声明和函数。

```
        StackData peek(Stack S) {
           if (!empty(S)) return S -> top -> data;
           printf("\nAttempt to peek at an empty stack\n");
           exit(1);
        }
```

综合以上内容，我们现在编写程序 P5.6，该程序实现了将中缀表达式转换为后缀表达式的算法。

读取表达式并转换为后缀形式的任务委托给了 `readConvert`。该函数将后缀形式输出到一个字符数组 `post` 中。为了不让错误检查使代码变得杂乱，我们假设 `post` 足够大，能够容纳转换后的表达式。该函数返回后缀表达式中元素的数量。

函数 `printPostfix` 仅用于打印后缀表达式。

以下是程序 P5.6 的示例运行结果：

```
        Type an infix expression and press Enter
        (7 – 8 / 2 / 2) * ((7 – 2) * 3 – 6)

The postfix form is
        7 8 2 / 2 / - 7 2 – 3 * 6 - *
```

*程序 P5.6*

```
        #include <stdio.h>
        #include <ctype.h>
        typedef struct {
           char ch;
        } StackData;

#include <stack.h>

int main() {
           int readConvert(char[]);
           void printPostfix(char[], int);
           char post[50];

int n = readConvert(post);
           printPostfix(post, n);
        } //end main

int readConvert(char post[]) {
           char getToken(void), token, c;
           int precedence(char);
           StackData temp;
           int h = 0;
           Stack S = initStack();
           printf("Type an infix expression and press Enter\n");
           token = getToken();
           while (token != '\n') {
              if (isdigit(token)) post[h++] = token;
              else if (token == '(') {
                 temp.ch = token;
                 push(S, temp);
              }
              else if (token == ')')
                 while ((c = pop(S).ch) != '(') post[h++] = c;
              else {
                 while (!empty(S) && precedence(peek(S).ch) >= precedence(token))
                    post[h++] = pop(S).ch;
                 temp.ch = token;
                 push(S, temp);
              }
              token = getToken();
           } //end while
           while (!empty(S)) post[h++] = pop(S).ch;
           return h; //the size of the expression
        } //end readConvert

void printPostfix(char post[], int n) {
           printf("\nThe postfix form is \n");
           for (int h = 0; h < n; h++) printf("%c ", post[h]);
           printf("\n");
        } //end printPostfix

char getToken() {
           char ch;
           while ((ch = getchar()) == ' ') ; //empty body
           return ch;
        } //end getToken

int precedence(char c) {
           if (c == '(') return 0;
           if (c == '+' || c == '-') return 3;
           if (c == '*' || c == '/') return 5;
        } //end precedence
```

程序 P5.6 假设给定的表达式是有效的。然而，它可以很容易地修改，以识别某些类型的无效表达式。例如，如果缺少右括号，当到达表达式末尾时，栈中会有一个左括号。（如果括号匹配，则不会有左括号。）类似地，如果缺少左括号，当遇到右括号并在栈中扫描（缺失的）左括号时，将找不到它。

强烈建议你修改程序 P5.6，使其能够捕获括号不匹配的表达式。你还应该修改它，以处理任何整数操作数，而不仅仅是单个数字。另一个修改是处理其他运算，例如 `%`、`sqrt`（平方根）、`sin`（正弦）、`cos`（余弦）、`tan`（正切）、`log`（对数）、`exp`（指数）等。

5.5.1 计算后缀表达式

程序 P5.6 将表达式的后缀形式存储在字符数组 `post` 中。我们现在编写一个函数，给定 `post`，计算该表达式并返回其值。该函数使用了第 5.5 节开头描述的算法。

我们需要一个*整数*栈来保存操作数和中间结果。回想一下，我们需要一个*字符*栈来保存运算符。如果我们按如下方式声明 `StackData`，就可以巧妙地处理这两种栈：

```
        typedef struct {
           char ch;
           int num;
        } StackData;
```

我们使用 `char` 字段作为运算符栈，使用 `int` 字段作为操作数栈。以下是 `eval` 函数：

```
        int eval(char post[], int n) {
           int a, b, c;
           StackData temp;

Stack S = initStack();
           for (int h = 0; h < n; h++) {
              if (isdigit(post[h])) {
                 temp.num = post[h] - '0'; //convert to integer
                 push(S, temp);
              }
              else {
                 b = pop(S).num;
                 a = pop(S).num;
                 if (post[h] == '+') c = a + b;
                 else if (post[h] == '-') c = a - b;
                 else if (post[h] == '*') c = a * b;
                 else c = a / b;
                 temp.num = c;
                 push(S, temp);
              } //end outer else
           } //end for
           return pop(S).num;
        } //end eval
```

我们可以通过将 `eval` 添加到程序 P5.6 中，并在 `main` 中放置其原型（如下所示）来测试它：

```
        int eval(char[], int);
```

我们还将 `StackData` 的声明更改为上面所示，并在 `main` 中添加以下语句作为最后一条语句：

```
        printf("\nIts value is %d\n", eval(post, n));
```

以下是修改后程序的示例运行结果：

```
        Type an infix expression and press Enter
        (7 – 8 / 2 / 2) * ((7 – 2) * 3 – 6)

The postfix form is
        7 8 2 / 2 / - 7 2 – 3 * 6 - *

Its value is 45
```

5.6 队列

*队列*是一种线性列表，其中元素在一端添加，在另一端删除。常见的例子有银行、超市、音乐会或体育赛事中的队列。人们应该在队尾加入，从队首离开。可以预见，队列数据结构对于模拟这些现实生活中的队列非常有用。

队列也存在于计算机内部。可能有多个作业等待执行，它们被保存在一个队列中。例如，多个人可能各自请求在网络打印机上打印某些内容。由于打印机一次只能处理一个作业，其他作业必须排队。

我们希望对队列执行的基本操作如下：

*   向队列添加一个元素；我们称之为*入队*。
*   从队列中取出一个元素；我们称之为*出队*。
*   检查队列是否为空。
*   检查队列头部的元素。

与栈类似，我们可以使用数组或链表轻松实现队列数据结构。为了说明，我们将使用一个整数队列。

5.6.1 使用数组实现队列

在（整数）队列的数组实现中，我们使用一个整数数组（例如 `QA`）来存储数字，并使用两个整数变量（`head` 和 `tail`）分别指示队列头部的元素和队列尾部的元素。

由于我们使用数组，需要知道其大小才能声明它。我们需要了解问题的一些信息，以确定数组的合理大小。我们将使用符号常量 `MaxQ`。在我们的实现中，如果队列中有 `MaxQ-1` 个元素，并且我们尝试再添加一个元素，则队列将被声明为已满。

我们使用以下代码来定义数据类型 `Queue`：

```
        typedef struct {
           int head, tail;
           int QA[MaxQ];
        } QType, *Queue;
```



`head` 和 `tail` 的有效取值范围是从 `0` 到 `MaxQ-1`。当我们初始化一个队列时，会将 `head` 和 `tail` 都设置为 `0`。

现在，我们可以通过以下方式声明一个*队列变量* `Q`：

```
        Queue Q;
```

请注意，`Queue` 被声明为一个指向我们称为 `QType` 的结构体的指针。因此，例如，`Q` 是一个指向由变量 `head`、`tail` 和数组 `QA` 组成的结构体的指针。这是必要的，因为 `head`、`tail` 和 `QA` 需要被 `enqueue` 和 `dequeue` 例程修改，并且这些修改需要被调用函数（比如 `main`）知晓。这可以通过向它们传递一个指针来实现，实际上就是传递 `Queue` 变量。

要使用队列，首要任务是创建一个空队列。这通过为 `QType` 分配存储空间，将其地址赋值给一个 `Queue` 变量，并将 `head` 和 `tail` 设置为 `0` 来完成。稍后我们会看到为什么 `0` 是一个合适的值。我们可以使用以下代码：

```
        Queue initQueue() {
           Queue qp = (Queue) malloc(sizeof(QType));
           qp -> head = qp -> tail = 0;
           return qp;
        }
```

例如，在 `main` 函数中，我们可以这样声明并初始化一个队列 `Q`：

```
        Queue Q = initQueue();
```

当这条语句执行时，内存中的状态可以如图 Figure 5-5 所示。

![9781430264002_Fig05-05.jpg](img/9781430264002_Fig05-05.jpg)

图 5-5. 队列的数组表示

这表示一个空队列。在处理队列时，我们需要一个能判断队列是否为空的函数。我们可以使用以下代码：

```
        int empty(Queue Q) {
           return (Q -> head == Q -> tail);
        }
```

稍后我们会看到，根据我们实现 `enqueue` 和 `dequeue` 操作的方式，只要 `head` 和 `tail` 的值相等，队列就是空的。这个值不一定是 `0`。实际上，它可以是 `0` 到 `MaxQ-1` 中的任意值，这些是 `QA` 的有效下标。

考虑如何向队列中添加一个元素。在真实的队列中，人们从队尾加入。我们在这里也采用同样的方式：递增 `tail`，然后将元素存储在 `tail` 所指示的位置。

例如，要向队列中添加 `36`，我们将 `tail` 递增到 `1`，并将 `36` 存储在 `QA[1]` 中；`head` 保持在 `0`。

如果我们接着向队列中添加 `15`，它将被存储在 `QA[2]` 中，`tail` 变为 `2`。

如果我们再向队列中添加 `52`，它将被存储在 `QA[3]` 中，`tail` 变为 `3`。

此时内存中的状态将如图 Figure 5-6 所示。

![9781430264002_Fig05-06.jpg](img/9781430264002_Fig05-06.jpg)

图 5-6. 添加 36、15 和 52 后队列的状态

请注意，`head` 指向实际队首元素“前面一个位置”，而 `tail` 指向队列中的最后一个元素。

现在考虑从队列中取出元素。要取出的元素是队首的那个。为了移除它，我们必须先递增 `head`，然后返回 `head` 所指向的值。

例如，如果我们移除 `36`，`head` 将变为 `1`，它指向 `15` 的“前面一个位置”，而 `15` 现在是队首元素。请注意，`36` 仍然保留在数组中，但无论从哪个角度看，它都不再属于队列。

假设我们现在向队列中添加 `23`。它将被放置在位置 `4`，此时 `tail` 为 `4`，`head` 为 `1`。现在的状态如图 Figure 5-7 所示。

![9781430264002_Fig05-07.jpg](img/9781430264002_Fig05-07.jpg)

图 5-7. 移除 36 并添加 23 后队列的状态

队列中有三个元素；`15` 在队首，`23` 在队尾。

考虑一下，如果我们持续向队列中添加元素而不取出任何元素，会发生什么。`tail` 的值会不断增加，直到达到 `MaxQ-1`，即 `QA` 的最后一个有效下标。如果此时还需要添加另一个元素，我们该怎么办？

我们*可以*说队列已满并停止程序。然而，还有两个空闲位置，`0` 和 `1`。更好的做法是尝试使用其中一个。这引出了*循环队列*的概念。在这里，我们将数组中的位置视为按圆形排列：位置 `MaxQ-1` 之后是位置 `0`。

因此，如果 `tail` 的值是 `MaxQ-1`，递增它就会将其设置为 `0`。

假设我们从未从队列中取出任何元素。`head` 的值仍然是 `0`。那么，如果在尝试添加元素时，`tail` 从 `MaxQ-1` 递增到了 `0` 呢？此时它和 `head` 的值相同。在这种情况下，我们声明队列已满。

即使位置 `0` 中没有存储任何东西（因此它可以用来存放另一个元素），我们仍然这样做。采用这种方法的原因是，它简化了我们检测队列何时为空、何时为满的代码。

需要强调的是，当队列被声明为满时，它包含 `MaxQ-1` 个元素。

现在我们可以编写 `enqueue` 函数，用于向队列中添加一个元素。

```
        void enqueue(Queue Q, int n) {
           if (Q -> tail == MaxQ - 1) Q -> tail = 0;
           else ++(Q -> tail);
           if (Q -> tail == Q -> head) {
              printf("\nQueue is full\n");
              exit(1);
           }
           Q -> QA[Q -> tail] = n;
        } //end enqueue
```

我们首先递增 `tail`。如果这样做之后，它的值与 `head` 相同，我们就声明队列已满。否则，我们将新元素存储在 `tail` 位置。

考虑前面的图示。如果我们删除 `15` 和 `52`，状态将变为如图 Figure 5-8 所示。

![9781430264002_Fig05-08.jpg](img/9781430264002_Fig05-08.jpg)

图 5-8. 移除 15、52 后的队列

现在，`head` 的值为 `3`，`tail` 的值为 `4`，队列中有一个元素 `23`，位于位置 `4`。如果我们删除这最后一个元素，`head` 和 `tail` 都将变为 `4`，队列将为空。这表明，当 `head` 和 `tail` 的值相等时，队列为空，正如之前所述。

现在我们可以编写 `dequeue` 函数，用于从队列中移除一个元素。

```
        int dequeue(Queue Q) {
           if (empty(Q)) {
              printf("\nAttempt to remove from an empty queue\n");
              exit(1);
           }
           if (Q -> head == MaxQ - 1) Q -> head = 0;
           else ++(Q -> head);
           return Q -> QA[Q -> head];
        }   //end dequeue
```

如果队列为空，则报告错误并终止程序。如果不为空，我们递增 `head` 并返回 `head` 位置的值。再次注意，如果 `head` 的值是 `MaxQ-1`，递增它会将其设置为 `0`。

与栈的情况类似，我们可以创建一个名为 `queue.h` 的文件，并将我们的声明和函数存储在其中，以便其他程序使用。到目前为止，`queue.h` 将包含如下所示的内容：

```
        #include <stdlib.h>

typedef struct {
           int head, tail;
           int QA[MaxQ];
        } QType, *Queue;

Queue initQueue() {
           Queue qp = (Queue) malloc(sizeof(QType));
           qp -> head = qp -> tail = 0;
           return qp;
        }

int empty(Queue Q) {
           return (Q -> head == Q -> tail);
        }

void enqueue(Queue Q, int n) {
           if (Q -> tail == MaxQ - 1) Q -> tail = 0;
           else ++(Q -> tail);
           if (Q -> tail == Q -> head) {
              printf("\nQueue is full\n");
              exit(1);
           }
           Q -> QA[Q -> tail] = n;
        }

int dequeue(Queue Q) {
           if (empty(Q)) {
              printf("\nAttempt to remove from an empty queue\n");
              exit(1);
           }
           if (Q -> head == MaxQ - 1) Q -> head = 0;
           else ++(Q -> head);
           return Q -> QA[Q -> head];
        }
```



为了测试我们的队列操作，我们编写了程序 P5.7，该程序读取一个整数，并按逆序打印其各位数字。例如，如果读取了 `12345`，程序将打印 `54321`。从右侧提取各位数字，并将其存储在一个队列中。然后逐个取出队列中的项并打印。

*程序 P5.7*

```
        #include <stdio.h>
        #define MaxQ 10
        #include <queue.h>

int main() {
           int n;
           Queue Q = initQueue();
           printf("请输入一个正整数: ");
           scanf("%d", &n);
           while (n > 0) {
              enqueue(Q, n % 10);
              n = n / 10;
           }
           printf("\n 逆序的数字: ");
           while (!empty(Q))
              printf("%d", dequeue(Q));
           printf("\n");
        }
```

请注意头文件语句的顺序。用户可以自由定义 `MaxQ` 的值；该值将被 `queue.h` 中的声明所使用。

5.6.2 使用链表实现队列

与栈类似，我们可以使用链表来实现队列。这样做的好处是我们无需事先决定要处理多少个项。我们将使用两个指针，`head` 和 `tail`，分别指向队列中的第一个和最后一个项。图 5-9 展示了当四个项（36、15、52 和 23）被添加到队列时的数据结构。

![9781430264002_Fig05-09.jpg](img/9781430264002_Fig05-09.jpg)

图 5-9. 队列的链表表示

我们将实现队列，使其能够与一种通用数据类型配合工作，该数据类型将存储在一个名为 `QueueData` 的结构体中。我们将使用以下框架：

```
        typedef struct {
           //在此声明所有数据字段
           int num; //例如
        } QueueData;
```

无论我们想要哪种队列，都在结构体内声明数据字段。在前面的例子中，如果我们想要一个整数队列，就声明一个 `int` 类型的字段。

一个链表节点将由两个字段组成：一个 `QueueData` 类型的数据字段，以及一个指向下一个节点的字段。以下是其声明：

```
        typedef struct node {
           QueueData data;
           struct node *next;
        } Node, *NodePtr;
```

我们将 `Queue` 数据类型定义为一个指向包含两个 `NodePtr`（`head` 和 `tail`）的结构体的指针，如下所示：

```
         typedef struct {
           NodePtr head, tail;
        } QueueType, *Queue;
```

我们可以使用以下语句声明一个队列：

```
        Queue Q;
```

空队列 `Q` 由图 5-10 表示。

![9781430264002_Fig05-10.jpg](img/9781430264002_Fig05-10.jpg)

图 5-10. 一个空队列（链表表示）

创建一个空队列涉及为一个 `QueueType` 结构体分配存储空间，该结构体包含两个变量 `head` 和 `tail`，并将它们设置为 `NULL`。以下是函数 `initQueue`：

```
        Queue initQueue() {
           Queue qp = (Queue) malloc(sizeof(QueueType));
           qp -> head = NULL;
           qp -> tail = NULL;
           return qp;
        }
```

我们可以使用以下代码测试队列是否为空：

```
        int empty(Queue Q) {
           return (Q -> head == NULL);
        }
```

这仅仅是检查 `head` 是否为 `NULL`。

要向队列添加一个项，我们需要为一个节点分配存储空间，并将其添加到链表的尾部。以下是 `enqueue`：

```
        void enqueue(Queue Q, QueueData d) {
           NodePtr np = (NodePtr) malloc(sizeof(Node));
           np -> data = d;
           np -> next = NULL;
           if (empty(Q)) {
              Q -> head = np;
              Q -> tail = np;
           }
           else {
              Q -> tail -> next = np;
              Q -> tail = np;
           }
        }
```

如果队列为空，新项将成为队列中唯一的项；`head` 和 `tail` 被设置为指向它。如果队列不为空，则将尾部的项指向新项，并更新 `tail` 使其指向新项。

要从队列中取出一个项，我们首先检查队列是否为空。如果为空，则打印一条消息并结束程序。如果不为空，则返回队列头部的项，并删除包含该项的节点。

如果通过移除一个项，`head` 变成了 `NULL`，这意味着队列为空。在这种情况下，`tail` 也被设置为 `NULL`。

以下是 `dequeue`：

```
        QueueData dequeue(Queue Q) {
           if (empty(Q)) {
              printf("\n 试图从空队列中移除元素\n");
              exit(1);
           }
           QueueData hold = Q -> head -> data;
           NodePtr temp = Q -> head;
           Q -> head = Q -> head -> next;
           if (Q -> head == NULL) Q -> tail = NULL;
           free(temp);
           return hold;
        } //end dequeue
```

和之前一样，我们可以将这些声明和函数（除了 `QueueData`）存储在一个名为 `queue.h` 的文件中，以便其他程序使用。`queue.h` 的内容如下所示：

```
        #include <stdlib.h>

typedef struct node {
           QueueData data;
           struct node *next;
        } Node, *NodePtr;

typedef struct queueType {
           NodePtr head, tail;
        } QueueType, *Queue;

Queue initQueue() {
           Queue qp = (Queue) malloc(sizeof(QueueType));
           qp -> head = NULL;
           qp -> tail = NULL;
           return qp;
        } //end initQueue

int empty(Queue Q) {
           return (Q -> head == NULL);
        } //end empty

void enqueue(Queue Q, QueueData d) {
           NodePtr np = (NodePtr) malloc(sizeof(Node));
           np -> data = d;
           np -> next = NULL;
           if (empty(Q)) {
              Q -> head = np;
              Q -> tail = np;
           }
           else {
              Q -> tail -> next = np;
              Q -> tail = np;
           }
        } //end enqueue

QueueData dequeue(Queue Q) {
           if (empty(Q)) {
              printf("\n 试图从空队列中移除元素\n");
              exit(1);
           }
           QueueData hold = Q -> head -> data;
           NodePtr temp = Q -> head;
           Q -> head = Q -> head -> next;
           if (Q -> head == NULL) Q -> tail = NULL;
           free(temp);
           return hold;
        } //end dequeue
```

要使用这些函数，用户只需声明他想要的 `QueueData` 类型。为了说明这一点，我们重写了程序 P5.7，该程序读取一个整数并按逆序打印其各位数字。它被展示为程序 P5.8。

*程序 P5.8*

```
        #include <stdio.h>
        typedef struct {
           int num;
        } QueueData;
        #include <queue.h>

int main() {
           int n;
           QueueData temp;
           Queue Q = initQueue();
           printf("请输入一个正整数: ");
           scanf("%d", &n);
           while (n > 0) {
              temp.num = n % 10;
              enqueue(Q, temp);
              n = n / 10;
           }
           printf("\n 逆序的数字: ");
           while (!empty(Q))
              printf("%d", dequeue(Q).num);
           printf("\n");
        } //end main
```

请注意，`QueueData` 的声明必须放在 `#include <queue.h>` 之前。此外，由于 `enqueue` 期望一个 `QueueData` 类型的参数，整数的各位数字必须先存储在一个 `QueueData` 变量的 `int` 字段中（此处使用了 `temp`），然后再传递给 `enqueue`。



栈和队列对系统程序员和编译器编写者而言至关重要。我们已经了解了栈如何用于算术表达式的求值。它们还用于实现函数的“调用”和“返回”机制。考虑以下情况：函数 `A` 调用函数 `C`，函数 `C` 调用函数 `B`，函数 `B` 调用函数 `D`。当一个函数返回时，计算机如何确定返回到哪里？我们将展示如何使用栈来实现这一点。

假设我们有以下情况，其中像 `100` 这样的数字代表*返回地址*，即函数返回时要执行的下一条指令的地址：

```
        function A      function B      function C      function D
            .               .               .               .
            C;              D;              B;              .
        100:            200:            300:
            .               .               .               .
```

当 `A` 调用 `C` 时，地址 `100` 被压入栈 `S`。当 `C` 调用 `B` 时，`300` 被压入 `S`。当 `B` 调用 `D` 时，`200` 被压入 `S`。此时，栈的状态如下所示，控制权在 `D` 中：

```
        （栈底）100  300  200（栈顶）
```

当 `D` 执行完毕并准备返回时，栈顶的地址（`200`）被弹出，程序继续在该地址执行。请注意，这是紧跟在调用 `D` 之后的地址。

接下来，当 `B` 执行完毕并准备返回时，栈顶的地址（`300`）被弹出，程序继续在该地址执行。请注意，这是紧跟在调用 `B` 之后的地址。

最后，当 `C` 执行完毕并准备返回时，栈顶的地址（`100`）被弹出，程序继续在该地址执行。请注意，这是紧跟在调用 `C` 之后的地址。

自然，队列数据结构用于模拟现实生活中的队列。它们也用于在计算机中实现队列。在多道程序环境中，多个作业可能需要在等待特定资源（如处理器时间或打印机）时排队。

在处理更高级的数据结构（如树和图）时，栈和队列也被广泛使用。我们将在第 9 章中讨论树。

习题 5

1.  什么是抽象数据类型？
2.  什么是栈？可以在栈上执行的基本操作有哪些？
3.  什么是队列？可以在队列上执行的基本操作有哪些？
4.  修改程序 P5.6，使其能够识别括号不匹配的中缀表达式。
5.  程序 P5.6 适用于单位数操作数。修改它以处理任何整数操作数。
6.  修改程序 P5.6，使其能够处理包含 %、平方根、正弦、余弦、正切、对数、指数等运算的表达式。
7.  使用整数数组 `post` 来保存算术表达式的后缀形式，满足以下条件：
    *   正数表示操作数。
    *   -1 表示 +。
    *   -2 表示 -。
    *   -3 表示 *。
    *   -4 表示 /。
    *   0 表示表达式结束。
8.  展示表达式 `(2 + 3) * (8 / 4) - 6` 的 `post` 数组内容。
9.  编写一个函数 `eval`，给定 `post`，返回表达式的值。
10. 编写声明/函数来实现一个存储 `double` 类型值的栈。
11. 编写声明/函数来实现一个存储 `double` 类型值的队列。
12. 优先级队列是一种根据优先级编号将项目添加到队列中的队列。优先级编号较高的作业比优先级编号较低的作业更靠近队列头部。一个作业被添加到队列中时，位于所有优先级较低的作业之前，但位于所有优先级大于或等于它的作业之后。
13. 编写声明和函数来实现一个优先级队列。队列中的每个项目都有一个作业编号（整数）和一个优先级编号。至少实现以下函数：(i) 初始化一个空队列，(ii) 将作业添加到队列中的适当位置，(iii) 删除并处理队列头部的作业，(iv) 给定一个作业编号，从队列中移除该作业。
14. 确保你的函数无论队列处于何种状态都能正常工作。
15. 输入行包含一个仅由小写字母组成的单词。解释如何使用栈来判断该单词是否为回文。
16. 展示如何使用两个栈来实现一个队列。
17. 展示如何使用两个队列来实现一个栈。
18. 栈 `S1` 包含一些任意顺序的数字。使用另一个栈 `S2` 作为临时存储，展示如何对 `S1` 中的数字进行排序，使得最小的数字在 `S1` 的顶部，最大的数字在底部。

¹ 某些编译器可能已经有一个名为 `stack.h` 的文件。在这种情况下，你可以将你的声明添加到此文件中，或者为你的文件使用其他名称。

