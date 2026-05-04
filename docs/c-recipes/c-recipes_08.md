# 8. 栈与队列

栈是一种抽象数据结构。具体来说，栈是一个元素列表，你可以向其中插入元素，也可以从中删除元素。这个列表一端开放，另一端封闭。插入和删除操作只能从开放端进行。栈也被称为后进先出（LIFO）数据结构。食堂里的一摞盘子就是 LIFO 的例子。在这摞盘子中，服务员将盘子放置（插入）在顶部，顾客则从顶部取走（删除）盘子。

从栈中插入和删除元素的操作，在专业术语中分别称为压栈（pushing）和弹栈（popping）。

注意

术语 push 表示向栈中插入一个元素。术语 pop 表示从栈中删除一个元素。

栈可以通过数组和链表来实现。以下是栈的一些应用场景：

*   将代数表达式从一种形式转换为另一种形式。通常，这些形式包括中缀表达式、前缀表达式和后缀表达式。
*   计算代数表达式的值。
*   在函数调用时存储变量。
*   反转字符串。

队列也是一种抽象数据结构，与栈有些类似。然而，与栈不同，队列两端都是开放的。一端称为前端，另一端称为后端。插入操作在后端进行，删除操作在前端进行。队列也被称为先进先出（FIFO）数据结构。循环队列是一种特殊类型的队列，其中前端与后端相连。

队列可以通过数组和链表来实现。队列用于以下情况：

*   在打印机中，用于打印队列中的文件
*   从二级存储系统访问文件
*   在操作系统中，用于调度等待执行的任务
*   在包含多个不同地点售票窗口的订票系统中
*   在实现图的广度优先遍历时

## 8-1. 用数组实现栈

### 问题

你想用数组实现一个栈。

### 解决方案

编写一个 C 程序，用数组实现一个栈，具体要求如下：

*   程序定义四个函数：`stackMenu()`、`displayStack()`、`popItem()` 和 `pushItem()`。`stackMenu()` 的作用是在屏幕上显示一个菜单，为用户提供选项。`displayStack()` 的作用是在屏幕上显示栈中存储的元素。`popItem()` 的作用是从栈中弹出元素。`pushItem()` 的作用是将元素压入栈中。
*   要压入栈的元素是 `int` 类型的数据值。该栈的最大容量仅为八个元素。
*   栈是一个 `int` 类型的数组。

#### 代码

以下是按照这些规范编写的 C 程序代码。在文本编辑器中输入以下 C 程序，并将其保存在文件夹 `C:\Code` 中，文件名为 `stack1.c`：


```
/* 该程序利用数组实现了一个栈。 */
/* BL */
# include                                                  /* L1 */
# include                                                 /* L2 */
# define STACKSIZE 8                                                /* L3 */
/* BL */
int stack[STACKSIZE];                                              /* L4 */
int intTop = 0;                                                    /* L5 */
int stackMenu(void);                                               /* L6 */
void displayStack(void);                                           /* L7 */
void popItem(void);                                                /* L8 */
void pushItem(void);                                               /* L9 */
/* BL */
void main()                                                        /* L10 */
{                                                                  /* L11 */
int intChoice;                                                   /* L12 */
do {                          /* do-while 语句开始 */    /* L13 */
intChoice = stackMenu();                                       /* L14 */
switch(intChoice) {         /* switch 语句开始 */      /* L15 */
case 1:                                                      /* L16 */
pushItem();                                                /* L17 */
break;                                                     /* L18 */
case 2:                                                      /* L19 */
popItem();                                                 /* L20 */
break;                                                     /* L21 */
case 3:                                                      /* L22 */
displayStack();                                            /* L23 */
break;                                                     /* L24 */
case 4:                                                      /* L25 */
exit(0);                                                   /* L26 */
}                           /* switch 语句结束 */        /* L27 */
fflush(stdin);                                                 /* L28 */
} while(1);                   /* do-while 语句开始 */    /* L29 */
}                                                                  /* L30 */
/* BL  */
int stackMenu()                                                    /* L31 */
{                                                                  /* L32 */
int intChoice;                                                   /* L33 */
printf("\n\n 输入 1 将一个元素压入栈。");          /* L34 */
printf("\n 输入 2 从栈中弹出一个元素。");             /* L35 */
printf("\n 输入 3 在屏幕上显示栈内容。");       /* L36 */
printf("\n 输入 4 停止程序的执行。");          /* L37 */
printf("\n 输入你的选择 (0 <= N <= 4): ");                     /* L38 */
scanf("%d", &intChoice);                                         /* L39 */
return(intChoice);                                               /* L40 */
}                                                                  /* L41 */
/* BL  */
void displayStack()                                                /* L42 */
{                                                                  /* L43 */
int intIndex;                                                     /* L44 */
if(intTop == 0) {                                                /* L45 */
printf("\n\n 栈为空。");                             /* L46 */
return;                                                        /* L47 */
}                                                                /* L48 */
else {                                                           /* L49 */
printf("\n\n 栈中的元素:\n");                                  /* L50 */
for(intIndex = intTop - 1; intIndex >= 0; intIndex--)            /* L51 */
printf("\n%d", stack[intIndex]);                                      /* L52 */
}                                                                /* L53 */
}                                                                  /* L54 */
/* BL  */
void popItem()                                                     /* L55 */
{                                                                  /* L56 */
if(intTop == 0) {                                                /* L57 */
printf("\n\n 栈已空。");                             /* L58 */
return;                                                        /* L59 */
}                                                                /* L60 */
else                                                             /* L61 */
printf("\n\n 弹出的元素: %d ", stack[--intTop]);            /* L62 */
}                                                                  /* L63 */
/* BL  */
void pushItem()                                                    /* L64 */
{                                                                  /* L65 */
int intData;                                                     /* L66 */
if(intTop == STACKSIZE) {                                        /* L67 */
printf("\n\n 栈已满。");                     /* L68 */
return;                                                        /* L69 */
}                                                                /* L70 */
else {                                                           /* L71 */
printf("\n\n 输入元素 K (0 <= K <= 30000) : ");            /* L72 */
scanf("%d", &intData);                                         /* L73 */
stack[intTop] = intData;                                       /* L74 */
intTop = intTop + 1;                                           /* L75 */
printf("\n\n 元素已压入栈中");                   /* L76 */
}                                                                /* L77 */
}                                                                  /* L78 */
```

编译并执行该程序。以下是该程序的一次运行示例：

```
输入 1 将一个元素压入栈。
输入 2 从栈中弹出一个元素。
输入 3 在屏幕上显示栈内容。
输入 4 停止程序的执行。
输入你的选择 (0 <= N <= 4): 1
输入元素 K (0 <= N < 30000): 2468
输入 1 将一个元素压入栈。
输入 2 从栈中弹出一个元素。
输入 3 在屏幕上显示栈内容。
输入 4 停止程序的执行。
输入你的选择 (0 <= N <= 4): 1
输入元素 K (0 <= N < 30000): 3200
输入 1 将一个元素压入栈。
输入 2 从栈中弹出一个元素。
输入 3 在屏幕上显示栈内容。
输入 4 停止程序的执行。
输入你的选择 (0 <= N <= 4): 1
输入元素 K (0 <= N < 30000): 4555
输入 1 将一个元素压入栈。
输入 2 从栈中弹出一个元素。
输入 3 在屏幕上显示栈内容。
输入 4 停止程序的执行。
输入你的选择 (0 <= N <= 4): 3
栈中的元素:

输入 1 将一个元素压入栈。
输入 2 从栈中弹出一个元素。
输入 3 在屏幕上显示栈内容。
输入 4 停止程序的执行。
输入你的选择 (0 <= N <= 4): 2
弹出的元素: 4555
输入 1 将一个元素压入栈。
输入 2 从栈中弹出一个元素。
输入 3 在屏幕上显示栈内容。
输入 4 停止程序的执行。
输入你的选择 (0 <= N <= 4): 3
栈中的元素:

输入 1 将一个元素压入栈。
输入 2 从栈中弹出一个元素。
输入 3 在屏幕上显示栈内容。
输入 4 停止程序的执行。
输入你的选择 (0 <= N <= 4): 4
```



### 工作原理

该程序定义了四个函数：`stackMenu()`、`displayStack()`、`popItem()` 和 `pushItem()`。第 31 至 41 行定义了 `stackMenu()` 函数。第 42 至 54 行定义了 `displayStack()` 函数。第 55 至 63 行定义了 `popItem()` 函数。第 64 至 78 行定义了 `pushItem()` 函数。数组 `stack` 和变量 `intTop` 被放置在所有函数之外，以确保其作用域为全局。`main()` 函数中的几乎所有代码都放在一个 `do-while` 循环内，以便这些代码行可以方便地重复执行。在第 14 行，调用了 `stackMenu()` 函数。该函数在用户面前显示菜单，并提示用户输入选择。选项如下：输入 1 将元素压入栈，输入 2 从栈中弹出元素，输入 3 在屏幕上显示栈内容，输入 4 停止程序执行。用户输入的选择由 `stackMenu()` 函数返回，并赋值给 `int` 类型变量 `intChoice`。第 15 至 27 行包含一个 `switch` 语句。`intChoice` 中存储的值被传递给该 `switch` 语句。根据 `intChoice` 的值，`switch` 语句调用相应的函数。对于选项 1，调用 `pushItem()` 函数；对于选项 2，调用 `popItem()` 函数；对于选项 3，调用 `displayStack()` 函数；对于选项 4，调用 `exit()` 函数以终止程序执行。

## 8-2\. 将栈实现为链表

### 问题

你希望将栈实现为链表。

### 解决方案

编写一个 C 程序，将栈实现为链表，具体要求如下：

*   程序定义五个函数：`getnode()`、`stackMenu()`、`displayStack()`、`popItem()` 和 `pushItem()`。`stackMenu()` 的作用是在屏幕上显示菜单，为用户提供选项。`displayStack()` 的作用是在屏幕上显示栈中存储的元素。`popItem()` 的作用是从栈中弹出元素。`pushItem()` 的作用是将元素压入栈。
*   压入栈的元素为 `int` 类型的数据值。该栈的最大容量仅为八个元素。
*   将栈实现为存储 `int` 值的链表。

#### 代码

以下是按照这些规范编写的 C 程序代码。请在文本编辑器中输入以下 C 程序，并将其保存到文件夹 `C:\Code` 中，文件名为 `stack2.c`：


```c
/* 该程序使用链表实现了一个栈。 */
/* BL */
# include                                                 /* L1 */
# include                                                /* L2 */
/* BL */
struct intStack                                                    /* L3 */
{                                                                  /* L4 */
int element;                                                     /* L5 */
struct intStack *next;                                           /* L6 */
};                                                                 /* L7 */
typedef struct intStack node;                                      /* L8 */
node *begin=NULL;                                                  /* L9 */
node *top = NULL;                                                  /* L10 */
/* BL */
node* getnode()                                                    /* L11 */
{                                                                  /* L12 */
node *temporary;                                                 /* L13 */
temporary=(node *) malloc( sizeof(node)) ;                       /* L14 */
printf("\n 请输入元素 (0 元素);                              /* L16 */
temporary -> next = NULL;                                        /* L17 */
return temporary;                                                /* L18 */
}                                                                  /* L19 */
/* BL  */
void pushItem(node *newnode)                                       /* L20 */
{                                                                  /* L21 */
node *temporary;                                                 /* L22 */
if( newnode == NULL ) {                                          /* L23 */
printf("\n 栈已完全填满");                                   /* L24 */
return;                                                        /* L25 */
}                                                                /* L26 */
if(begin == NULL) {                                              /* L27 */
begin = newnode;                                             /* L28 */
top = newnode;                                               /* L29 */
}                                                              /* L30 */
else {                                                         /* L31 */
temporary = begin;                                           /* L32 */
while( temporary -> next != NULL)                            /* L33 */
temporary = temporary -> next;                             /* L34 */
temporary -> next = newnode;                                 /* L35 */
top = newnode;                                               /* L36 */
}                                                              /* L37 */
printf("\n 元素已压入栈中");                    /* L38 */
}                                                                  /* L39 */
/* BL */
void popItem()                                                     /* L40 */
{                                                                  /* L41 */
node *temporary;                                                 /* L42 */
if(top == NULL) {                                                /* L43 */
printf("\n 栈已空");                                /* L44 */
return;                                                        /* L45 */
}                                                                /* L46 */
temporary = begin;                                               /* L47 */
if( begin -> next == NULL) {                                     /* L48 */
printf("\n 弹出的元素是: %d ", top -> element);            /* L49 */
begin = NULL;                                                  /* L50 */
free(top);                                                     /* L51 */
top = NULL;                                                    /* L52 */
}                                                                /* L53 */
else {                                                           /* L54 */
while(temporary -> next != top) {                              /* L55 */
temporary = temporary -> next;                               /* L56 */
}                                                              /* L57 */
temporary -> next = NULL;                                      /* L58 */
printf("\n 弹出的元素是: %d ", top -> element);           /* L58 */
free(top);                                                     /* L59 */
top = temporary;                                               /* L60 */
}                                                                /* L61 */
}                                                                  /* L62 */
/* BL */
void displayStack()                                                /* L63 */
{                                                                  /* L64 */
node *temporary;                                                 /* L65 */
if(top == NULL) {                                                /* L66 */
printf("\n 栈已空 ");                               /* L67 */
}                                                                /* L68 */
else {                                                           /* L69 */
temporary = begin;                                             /* L70 */
printf("\n 栈中的元素 : ");                          /* L71 */
printf("\n 最左侧元素代表栈底  :  ");          /* L72 */
printf("最右侧元素代表栈顶 \n\n");              /* L73 */
printf("%d", temporary -> element);                            /* L74 */
while(temporary != top) {                                      /* L75 */
temporary = temporary -> next;                               /* L76 */
printf("\t%d ", temporary -> element);                       /* L77 */
}                                                              /* L78 */
}                                                                /* L79 */
}                                                                  /* L80 */
/* BL  */
int stackMenu()                                                    /* L81 */
{                                                                  /* L82 */
int intChoice;                                                  /* L83 */
printf("\n\n 输入 1 向栈中压入一个元素。 ");          /* L84 */
printf("\n 输入 2 从栈中弹出一个元素。 ");              * L85 */
printf("\n 输入 3 在屏幕上显示栈。");       /* L86 */
printf("\n 输入 4 停止程序执行。");          /* L87 */
printf("\n 请输入您的选择 (0 <= N <= 4): ");                  /* L88 */
scanf("%d", &intChoice);                                        /* L89 */
return intChoice;                                               /* L90 */
}                                                                 /* L91 */
/* BL */
void main()                                                       /* L92 */
{                                                                 /* L93 */
int intChoice;                                                  /* L94 */
node *newnode;                                                  /* L95 */
do {                                                            /* L96 */
intChoice = stackMenu();                                      /* L97 */
switch(intChoice) {                                           /* L98 */
case 1:                                                     /* L99 */
newnode = getnode();                                      /* L100 */
pushItem(newnode);                                        /* L101 */
break;                                                    /* L102 */
case 2:                                                     /* L103 */
popItem();                                                /* L104 */
break;                                                    /* L105 */
case 3:                                                     /* L106 */
displayStack();                                           /* L107 */
break;                                                    /* L108 */
case 4:                                                     /* L109 */
exit(0);                                                  /* L110 */
}                                                             /* L111 */
fflush(stdin);                                                /* L112 */
} while( 1 );                                                   /* L113 */
}                                                                 /* L114 */
```


编译并执行此程序。以下是该程序的一次运行示例：

```
Enter 1 to Push an Element into the Stack.
Enter 2 to Pop an Element from the Stack.
Enter 3 to Display the Stack on the Screen.
Enter 4 to Stop the Execution of the Program.
Enter your choice (0 <= N <= 4): 1
Enter Element (0 <= K <= 30000): 222
Element is pushed into the Stack.
Enter 1 to Push an Element into the Stack.
Enter 2 to Pop an Element from the Stack.
Enter 3 to Display the Stack on the Screen.
Enter 4 to Stop the Execution of the Program.
Enter your choice (0 <= N <= 4): 1
Enter Element (0 <= K <= 30000): 333
Element is pushed into the Stack.
Enter 1 to Push an Element into the Stack.
Enter 2 to Pop an Element from the Stack.
Enter 3 to Display the Stack on the Screen.
Enter 4 to Stop the Execution of the Program.
Enter your choice (0 <= N <= 4): 1
Enter Element (0 <= K <= 30000): 444
Element is pushed into the Stack.
Enter 1 to Push an Element into the Stack.
Enter 2 to Pop an Element from the Stack.
Enter 3 to Display the Stack on the Screen.
Enter 4 to Stop the Execution of the Program.
Enter your choice (0 <= N <= 4): 3
Elements in the stack:
Left-Most Element Represents Bottom : Right-Most Element Represents Top
222     333     444
Enter 1 to Push an Element into the Stack.
Enter 2 to Pop an Element from the Stack.
Enter 3 to Display the Stack on the Screen.
Enter 4 to Stop the Execution of the Program.
Enter your choice (0 <= N <= 4): 2
Popped Element is: 444
Enter 1 to Push an Element into the Stack.
Enter 2 to Pop an Element from the Stack.
Enter 3 to Display the Stack on the Screen.
Enter 4 to Stop the Execution of the Program.
Enter your choice (0 <= N <= 4): 3
Elements in the stack:
Left-Most Element Represents Bottom : Right-Most Element Represents Top
222     333
Enter 1 to Push an Element into the Stack.
Enter 2 to Pop an Element from the Stack.
Enter 3 to Display the Stack on the Screen.
Enter 4 to Stop the Execution of the Program.
Enter your choice (0 <= N <= 4): 4
```

### 工作原理

该程序定义了五个函数：`getnode()`、`stackMenu()`、`displayStack()`、`popItem()` 和 `pushItem()`。第 11 至 19 行定义了函数 `getnode()`。第 20 至 39 行定义了函数 `pushItem()`。第 40 至 62 行定义了函数 `popItem()`。第 63 至 80 行定义了函数 `displayStack()`。第 81 至 91 行定义了函数 `stackMenu()`。第 92 至 114 行定义了 `main()` 函数。`main()` 函数中的几乎所有代码都放在一个 `do-while` 循环中，以便这些代码行可以方便地重复执行。当用户向栈中压入一个元素时，会调用函数 `pushItem()`。当用户从栈中弹出一个元素时，会调用函数 `popItem()`。当用户想要在屏幕上显示栈时，会调用函数 `displayStack()`。

在第 97 行，调用了函数 `stackMenu()`。该函数向用户显示菜单，并请用户输入一个选项。选项如下：输入 1 向栈中压入一个元素，输入 2 从栈中弹出一个元素，输入 3 在屏幕上显示栈，输入 4 停止程序的执行。用户输入的选项由 `stackMenu()` 函数返回，并赋值给 `int` 类型变量 `intChoice`。

第 98 至 111 行包含一个 `switch` 语句。`intChoice` 中存储的值被传递给这个 `switch` 语句。根据 `intChoice` 的值，`switch` 语句调用相应的函数。对于选项 1，调用函数 `pushItem()`。对于选项 2，调用函数 `popItem()`。对于选项 3，调用函数 `displayStack()`。对于选项 4，调用函数 `exit()`，该函数会终止程序的执行。

## 8-3\. 将中缀表达式转换为后缀表达式

### 问题

你想要将一个中缀表达式转换为后缀表达式。

### 解决方案

编写一个 C 程序，将中缀表达式转换为后缀表达式，具体要求如下：

*   该程序定义了三个函数：`lowPriority()`、`pushOpr()` 和 `popOpr()`。函数 `lowPriority()` 为中缀表达式中的每个运算符分配适当的优先级值。函数 `pushOpr()` 在将运算符压入栈后调用。函数 `popOpr()` 在从栈中弹出运算符后调用。
*   假设表达式中仅使用以下运算符之一：+、-、*、/、%、^ 和 (。

#### 代码

以下是按照这些规范编写的 C 程序代码。在文本编辑器中输入以下 C 程序，并将其保存在文件夹 `C:\Code` 中，文件名为 `stack3.c`：



```
/* 该程序将中缀表达式转换为后缀表达式。 */
/* BL */
# include                                                 /* L1 */
# include                                                /* L2 */
/* BL */
char postfixExp[60];                                               /* L3 */
char infixExp[60];                                                 /* L4 */
char operatorStack[60];                                            /* L5 */
int i=0, j=0, intTop=0;                                            /* L6 */
/* BL */
int lowPriority(char opr, char oprStack)                           /* L7 */
{                                                                  /* L8 */
int k, p1, p2;                                                   /* L9 */
char oprList[] = {'+', '-', '*', '/', '%', '^', '('};            /* L10 */
int prioList[] = {0,0,1,1,2,3,4};                                /* L11 */
if( oprStack == '(' )                                            /* L12 */
return 0;                                                      /* L13 */
for(k = 0; k  0) {                                           /* L35 */
postfixExp[j] = operatorStack[--intTop];                   /* L36 */
j++;                                                       /* L37 */
}                                                            /* L38 */
}                                                              /* L39 */
operatorStack[intTop] = opr;                                   /* L40 */
intTop++;                                                      /* L41 */
}                                                                /* L42 */
}                                                                  /* L43 */
/* BL  */
void popOpr()                                                      /* L44 */
{                                                                  /* L45 */
while(operatorStack[--intTop] != '(' ) {                         /* L46 */
postfixExp[j] = operatorStack[intTop];                         /* L47 */
j++;                                                           /* L48 */
}                                                                /* L49 */
}                                                                  /* L50 */
/* BL  */
void main()                                                        /* L51 */
{                                                                  /* L52 */
char k;                                                          /* L53 */
printf("\n 请输入中缀表达式：");                          /* L54 */
gets(infixExp);                                                  /* L55 */
while( (k=infixExp[i++]) != '\0') { /* while 语句开始。 */  /* L56 */
switch(k) {                      /* switch 语句开始。 */ /* L57 */
case ' ' :                                                   /* L58 */
break;                                            /* L59 */
case '(' :                                                   /* L60 */
case '+' :                                                   /* L61 */
case '-' :                                                   /* L62 */
case '*' :                                                   /* L63 */
case '/' :                                                   /* L64 */
case '^' :                                                   /* L65 */
case '%' :                                                   /* L66 */
pushOpr(k);                                       /* L67 */
break;                                            /* L68 */
case ')' :                                                   /* L69 */
popOpr();                                         /* L70 */
break;                                            /* L71 */
default :                                                   /* L72 */
postfixExp[j] = k;                                /* L73 */
j++;                                              /* L74 */
}                                /* switch 语句结束。 */  /* L75 */
}                                  /* while 语句结束。 */  /* L76 */
while(intTop >= 0) {               /* while 语句开始。 */ /* L77 */
postfixExp[j] = operatorStack[--intTop];                       /* L78 */
j++;                                                           /* L79 */
}                                  /* while 语句结束。 */   /* L80 */
postfixExp[j] = '\0';                                            /* L81 */
printf("\n 中缀表达式：%s ", infixExp);                   /* L82 */
printf("\n 后缀表达式：%s ", postfixExp);               /* L83 */
printf("\n 谢谢使用\n ");                                       /* L84 */
}                                                                  /* L85 */
```

编译并执行此程序。以下是该程序的几次运行示例：

第一次运行：

```
请输入中缀表达式：a+b
中缀表达式：a+b
后缀表达式：ab+
谢谢使用
```

第二次运行：

```
请输入中缀表达式：(a+b)*(c-d)
中缀表达式：(a+b)*(c-d)
后缀表达式：ab+cd-*
谢谢使用
```

第三次运行：

```
请输入中缀表达式：((a+b)/(c-d))*((e-f)/(g+h))
中缀表达式：((a+b)/(c-d))*((e-f)/(g+h))
后缀表达式：ab+cd-/ef-gh/*
谢谢使用
```

### 工作原理

该程序声明了三个函数：`lowPriority()`、`pushOpr()` 和 `popOpr()`。第 3 至 5 行定义了三个数组：`postfixExp`、`infixExp` 和 `operatorStack`。第 6 行声明了 `int` 类型变量 `i`、`j` 和 `intTop`。这些项在所有函数外部声明，因此其作用域是全局的。第 7 至 26 行定义了函数 `lowPriority()`。函数 `lowPriority()` 为中缀表达式中的每个运算符分配相应的优先级值。各运算符的优先级如下：

| 运算符 | 优先级或优先值 |
| --- | --- |
| { | 4 |
| ( | 3 |
| ^ | 2 |
| *, / | 1 |
| +, - | 0 |

第 27 至 43 行定义了函数 `pushOpr()`。该函数负责将元素压入栈中。第 44 至 50 行定义了函数 `popOpr()`。该函数负责从栈中弹出元素。第 51 至 85 行包含 `main()` 函数的代码。第 54 行提示用户输入中缀表达式。用户输入的表达式由第 55 行的 `gets()` 函数读取，并存储在 `char` 数组 `infixExp` 中。第 56 至 76 行包含一个 `while` 循环。在每次迭代开始时，读取数组 `infixExp` 中的元素并赋值给变量 `k`。如果该元素是空字符（表示数组结束），则 `while` 循环的执行终止。随后将变量 `k` 传递给 `switch` 语句。根据 `k` 的值，执行 `switch` 语句中相应的 `case`。

## 8-4\. 将中缀表达式转换为前缀表达式

### 问题

您希望将一个中缀表达式转换为前缀表达式。

### 解决方案

编写一个 C 程序，将中缀表达式转换为前缀表达式，并满足以下规范：

*   该程序定义了四个函数：`fillPre()`、`lowPriority()`、`pushOpr()` 和 `popOpr()`。函数 `fillPre()` 接受一个字符作为输入参数，并将其作为第一个元素放入数组 `prefixExp` 中。函数 `lowPriority()` 为中缀表达式中的每个运算符分配相应的优先级值。函数 `pushOpr()` 在将运算符压入栈后被调用。函数 `popOpr()` 在从栈中弹出运算符后被调用。
*   假设表达式中仅使用以下运算符之一：+、-、*、/、%、^、( 和 {。

#### 代码

以下是按照这些规范编写的 C 程序代码。在文本编辑器中输入以下 C 程序，并将其保存到文件夹 `C:\Code` 中，文件名为 `stack4.c`：



```
/* 此程序将中缀表达式转换为前缀表达式。 */
/* BL */
# include                                                 /* L1 */
# include                                                /* L2 */
/* BL */
char prefixExp[60];                                                /* L3 */
char infixExp[60];                                                 /* L4 */
char operatorStack[60];                                            /* L5 */
int n=0, intTop=0;                                                 /* L6 */
/* BL */
void fillPre(char let)                                             /* L7 */
{                                                                  /* L8 */
int m;                                                           /* L9 */
if(n == 0)                                                       /* L10 */
prefixExp[0] = let;                                            /* L11 */
else {                                                           /* L12 */
for(m = n + 1; m > 0; m--)                                     /* L13 */
prefixExp[m] = prefixExp[m - 1];                               /* L14 */
prefixExp[0] = let;                                            /* L15 */
}                                                                /* L16 */
n++;                                                             /* L17 */
}                                                                  /* L18 */
/* BL */
int lowPriority(char opr, char oprStack)                           /* L19 */
{                                                                  /* L20 */
int k, p1, p2;                                                   /* L21 */
char oprList[] = {'+', '-', '*', '/', '%', '^', ')'};            /* L22 */
int prioList[] = {0, 0, 1, 1, 2, 3, 4};                          /* L23 */
if(oprStack == ')' )                                             /* L24 */
return 0;                                                      /* L25 */
for(k = 0; k  0) {                                                 /* L47 */
fillPre(operatorStack[--intTop]);                          /* L48 */
}                                                            /* L49 */
}                                                              /* L50 */
operatorStack[intTop] = opr;                                   /* L51 */
intTop++;                                                      /* L52 */
}                                                                /* L53 */
}                                                                  /* L54 */
/* BL */
void popOpr()                                                      /* L55 */
{                                                                  /* L56 */
while(operatorStack[--intTop] != ')')                            /* L57 */
fillPre(operatorStack[intTop]);                                /* L58 */
}                                                                  /* L59 */
/* BL */
void main()                                                        /* L60 */
{                                                                  /* L61 */
char chrL;                                                       /* L62 */
int length;                                                      /* L63 */
printf("\n 请输入中缀表达式：");                          /* L64 */
gets(infixExp);                                                  /* L65 */
length = strlen(infixExp);                                       /* L66 */
while(length > 0) {              /* 第一个 while 循环开始。 */  /* L67 */
chrL = infixExp[--length];                                     /* L68 */
switch(chrL) {                 /* switch 语句开始。 */  /* L69 */
case ' ' :                                                   /* L70 */
break;                                            /* L71 */
case ')' :                                                   /* L72 */
case '+' :                                                   /* L73 */
case '-' :                                                   /* L74 */
case '*' :                                                   /* L75 */
case '/' :                                                   /* L76 */
case '^' :                                                   /* L77 */
case '%' :                                                   /* L78 */
pushOpr(chrL);                                    /* L79 */
break;                                            /* L80 */
case '(' :                                                   /* L81 */
popOpr();                                         /* L82 */
break;                                            /* L83 */
default :                                                    /* L84 */
fillPre(chrL);                                    /* L85 */
}                              /* switch 语句结束。 */    /* L86 */
}                                /* 第一个 while 循环结束。 */    /* L87 */
while( intTop > 0 ) {            /* 第二个 while 循环开始。 */ /* L88 */
fillPre( operatorStack[--intTop] );                            /* L89 */
n++;                                                           /* L90 */
}                                /* 第二个 while 循环结束。 */   /* L91 */
prefixExp[n] = '\0';                                             /* L92 */
printf("\n 中缀表达式：%s ", infixExp);                   /* L93 */
printf("\n 前缀表达式：%s ", prefixExp);                 /* L94 */
printf("\n 谢谢使用\n");                                        /* L95 */
}                                                                  /* L96 */
```

编译并执行此程序。以下是该程序的几次运行示例：

第一次运行：

```
请输入中缀表达式：a+b
中缀表达式：a+b
前缀表达式：+ab
谢谢使用
```

第二次运行：

```
请输入中缀表达式：(a+b)*(c-d)
中缀表达式：(a+b)*(c-d)
前缀表达式：*+ab-cd
谢谢使用
```

第三次运行：

```
请输入中缀表达式：((a+b)/(c-d))*((e-f)/(g+h))
中缀表达式：((a+b)/(c-d))*((e-f)/(g+h))
前缀表达式：*/+ab-cd/-ef+gh
谢谢使用
```



### 工作原理

该程序由四个函数组成：`fillPre()`、`lowPriority()`、`pushOpr()` 和 `popOpr()`。第 3 至 5 行定义了三个数组：`prefixExp`、`infixExp` 和 `operatorStack`。第 6 行声明了 `int` 类型的变量 `n` 和 `intTop`。这些变量在所有函数外部声明，因此其作用域是全局的。第 7 至 18 行定义了函数 `fillPre()`。第 19 至 38 行定义了函数 `lowPriority()`。函数 `lowPriority()` 为中缀表达式中的每个运算符分配相应的优先级值。第 39 至 54 行定义了函数 `pushOpr()`。该函数负责将元素压入栈中。第 55 至 59 行定义了函数 `popOpr()`。该函数负责从栈中弹出元素。

第 60 至 96 行包含了 `main()` 函数的代码。第 64 行提示用户输入中缀表达式。用户输入的表达式由第 65 行的 `gets()` 函数读取，并存储在 `char` 类型的数组 `infixExp` 中。该中缀表达式的长度在第 66 行计算得出，并存储在 `int` 类型的变量 `length` 中。

第 67 至 87 行构成了第一个 `while` 循环，第 88 至 91 行构成了第二个 `while` 循环。在第一个 `while` 循环中，每次迭代开始时，都会读取数组 `infixExp` 中的元素并将其赋值给变量 `chrL`。当数组 `infixExp` 中的所有元素都被读取完毕后，该循环终止。此循环包含一个跨越第 69 至 86 行的 `switch` 语句。变量 `chrL` 被传递给这个 `switch` 语句。根据 `chrL` 的值，执行相应的 `case` 分支。具体来说，运算符通过函数 `pushOpr()` 被压入栈中。在第二个 `while` 循环中，函数 `fillPre()` 被反复调用。存储在数组 `operatorStack` 中的运算符被逐一传递给该函数。最后，在第 93 和 94 行，中缀表达式和前缀表达式被显示在屏幕上。

## 8-5\. 将循环队列实现为数组

### 问题

你想将循环队列实现为数组。

### 解决方案

编写一个 C 程序，将循环队列实现为数组，具体要求如下：

*   该程序定义了四个函数：`insertCircQue()`、`deleteCircQue()`、`displayCircQue()` 和 `displayMenu()`。
*   当向循环队列中插入元素时，调用函数 `insertCirQue()`。当从循环队列中删除元素时，调用函数 `deleteCircQue()`。当在屏幕上显示循环队列时，调用函数 `displayCircQue()`。当在屏幕上显示菜单时，调用函数 `displayMenu()`。

#### 代码

以下是按照这些规范编写的 C 程序代码。在文本编辑器中键入以下 C 程序，并将其保存在文件夹 `C:\Code` 中，文件名为 `stack5.c`：



```
/* 该程序实现了一个循环队列。 */
/* BL */
# include                                                 /* L1 */
# define SIZE 8                                                    /* L2 */
/* L3 */
/* BL */
int circQue[SIZE];                                                 /* L4 */
int frontCell = 0;                                                 /* L5 */
int rearCell = 0;                                                  /* L6 */
int kount = 0;                                                     /* L7 */
/* BL */
void insertCircQue()                                               /* L8 */
{                                                                  /* L9 */
int num;                                                          /* L10 */
if(kount == SIZE) {                                               /* L11 */
printf("\n 循环队列已满。请输入除 1 以外的任意选项。\n ");                                         /* L12 */
}                                                                /* L13 */
else {                                                           /* L14 */
printf("\n 请输入数据，即一个数字 N (0 <= N <= 30000): ");    /* L15 */
scanf("%d", &num);                                             /* L16 */
circQue[rearCell] = num;                                       /* L17 */
rearCell = (rearCell + 1) % SIZE;                              /* L18 */
kount ++;                                                      /* L19 */
printf("\n 数据已插入循环队列。\n");           /* L20 */
}                                                                /* L21 */
}                                                                  /* L22 */
/* BL  */
void deleteCircQue()                                               /* L23 */
{                                                                  /* L24 */
if(kount == 0) {                                                 /* L25 */
printf("\n 循环队列已空！\n");                    /* L26 */
}                                                                /* L27 */
else {                                                           /* L28 */
printf("\n 从循环队列中删除的元素是 %d \n", circQue[frontCell]);                                           /* L30 */
frontCell = (frontCell + 1) % SIZE;                            /* L31 */
kount --;                                                      /* L32 */
}                                                                /* L33 */
}                                                                  /* L34 */
/* BL  */
void displayCircQue()                                              /* L35 */
{                                                                  /* L36 */
int i, j;                                                        /* L37 */
if(kount == 0) {                                                 /* L38 */
printf("\n 循环队列已空！\n ");                   /* L39 */
}                                                                /* L40 */
else {                                                           /* L41 */
printf("\n 循环队列中的元素如下：\n");    /* L42 */
j = kount;                                                     /* L43 */
for(i = frontCell; j != 0; j--) {                              /* L44 */
printf("%d   ", circQue[i]);                                 /* L45 */
i = (i + 1) % SIZE;                                          /* L46 */
}                                                              /* L47 */
printf("\n");                                                  /* L48 */
}                                                                /* L49 */
}                                                                  /* L50 */
/* BL  */
int displayMenu()                                                  /* L51 */
{                                                                  /* L52 */
int choice;                                                      /* L53 */
printf("\n 输入 1 插入数据。");                             /* L54 */
printf("\n 输入 2 删除数据。");                             /* L55 */
printf("\n 输入 3 显示数据。");                            /* L56 */
printf("\n 输入 4 退出程序。 ");                       /* L57 */
printf("\n 请输入您的选择：");                                 /* L58 */
scanf("%d", &choice);                                            /* L59 */
return choice;                                                   /* L60 */
}                                                                  /* L61 */
/* BL  */
void main()                                                        /* L62 */
{                                                                  /* L63 */
int choice;                                                      /* L64 */
do {                              /* do-while 循环开始。 */    /* L65 */
choice = displayMenu();                                        /* L66 */
switch(choice) {                /* switch 语句开始。 */ /* L67 */
case 1:                                                      /* L68 */
insertCircQue();                                     /* L69 */
break;                                               /* L70 */
case 2:                                                      /* L71 */
deleteCircQue();                                     /* L72 */
break;                                               /* L73 */
case 3:                                                      /* L74 */
displayCircQue();                                    /* L75 */
break;                                               /* L76 */
case 4:                                                      /* L77 */
exit(0);                                             /* L78 */
default:                                                      /* L79 */
printf("\n 无效选择，请重新输入。\n "); /* L80 */
}                               /* switch 语句结束。 */   /* L81 */
} while(1);                       /* do-while 循环结束。 */      /* L82 */
}                                                                  /* L83 */
```

编译并执行该程序。以下是该程序的一次运行示例：

```
输入 1 插入数据。
输入 2 删除数据。
输入 3 显示数据。
输入 4 退出程序。
请输入您的选择：1
请输入数据，即一个数字 N (0 <= N <= 30000): 222
数据已插入循环队列。
输入 1 插入数据。
输入 2 删除数据。
输入 3 显示数据。
输入 4 退出程序。
请输入您的选择：1
请输入数据，即一个数字 N (0 <= N <= 30000): 333
数据已插入循环队列。
输入 1 插入数据。
输入 2 删除数据。
输入 3 显示数据。
输入 4 退出程序。
请输入您的选择：1
请输入数据，即一个数字 N (0 <= N <= 30000): 444
数据已插入循环队列。
输入 1 插入数据。
输入 2 删除数据。
输入 3 显示数据。
输入 4 退出程序。
请输入您的选择：3
循环队列中的元素如下：
222   333    444
输入 1 插入数据。
输入 2 删除数据。
输入 3 显示数据。
输入 4 退出程序。
请输入您的选择：2
从循环队列中删除的元素是 222
输入 1 插入数据。
输入 2 删除数据。
输入 3 显示数据。
输入 4 退出程序。
请输入您的选择：3
循环队列中的元素如下：
333    444
输入 1 插入数据。
输入 2 删除数据。
输入 3 显示数据。
输入 4 退出程序。
请输入您的选择：4
```



### 工作原理

在代码第 2 行，循环队列的大小被限制为八个元素。第 4 行定义了一个名为`circQue`的`int`类型数组，用于存储数组中的数据元素。第 5 至 7 行定义了三个`int`类型变量：`frontCell`、`rearCell`和`kount`。该数组和这些变量定义在任何函数之外，因此它们的作用域是全局的。初始时，当队列为空时，`frontCell`和`rearCell`的值均为零；也就是说，这两个变量都指向数组`circQue`中的第一个单元。

接下来，当用户向队列中插入第一个数据元素（例如，222）时，`frontCell`的值保持为零。然而，`rearCell`的值变为 1，因为[(`rearCell` + 1) % 8] = [(0 + 1) % 8] = 1。这意味着变量`frontCell`指向数组中的第一个单元，而变量`rearCell`指向数组中的第二个元素。

接着，当用户向队列中插入第二个数据元素（例如，333）时，`frontCell`的值保持为零。然而，`rearCell`的值变为 2，因为[(`rearCell` + 1) % 8] = [(1 + 1) % 8] = 2。这意味着变量`frontCell`指向数组中的第一个单元，而变量`rearCell`指向数组中的第三个元素。

接着，当用户向队列中插入第三个数据元素（例如，444）时，`frontCell`的值保持为零。然而，`rearCell`的值变为 3，因为[(`rearCell` + 1) % 8] = [(2 + 1) % 8] = 3。这意味着变量`frontCell`指向数组中的第一个单元，而变量`rearCell`指向数组中的第四个元素。

接着，当用户删除队列中的数据元素（即 222）时，`rearCell`的值保持为 3。然而，`frontCell`的值变为 1，因为[(`frontCell` + 1) % 8] = [(0 + 1) % 8] = 1。这意味着变量`frontCell`指向数组中的第二个单元，而变量`rearCell`指向数组中的第四个元素。

该程序由四个函数组成：`insertCircQue()`、`deleteCircQue()`、`displayCircQue()`和`displayMenu()`。第 4 行定义了一个名为`circQue`的`int`类型数组。

第 8 至 22 行定义了函数`insertCircQue()`。当向循环队列中插入一个元素时，会调用此函数。第 23 至 34 行定义了函数`deleteCircQue()`。当从循环队列中删除一个元素时，会调用此函数。第 35 至 50 行定义了函数`displayCircQue()`。当需要在屏幕上显示循环队列时，会调用此函数。第 51 至 61 行定义了函数`displayMenu()`。当需要在屏幕上显示用户菜单时，会调用此函数。

第 62 至 83 行包含`main()`函数。在第 64 行，声明了一个`int`类型变量`choice`，用于存储用户的选择。第 65 至 82 行包含`do-while`循环。此循环会重复执行，直到用户终止程序。此`do-while`循环在第 67 至 81 行包含一个`switch`语句。当用户菜单显示在屏幕上时，用户输入其选择，该选择存储在名为`choice`的`int`类型变量中。此变量`choice`被传递给`switch`语句。根据`choice`的值，执行相应的`case`分支。如果`choice`的值为 1，则调用函数`insertCircQue()`。如果`choice`的值为 2，则调用函数`deleteCircQue()`。如果`choice`的值为 3，则调用函数`displayCircQue()`。如果`choice`的值为 4，则程序终止。如果`choice`为其他值，则执行默认分支，并在屏幕上显示消息“无效选择，请重新输入。”

