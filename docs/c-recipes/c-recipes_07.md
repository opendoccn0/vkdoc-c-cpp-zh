# 7. 自引用结构

自引用结构是一种结构，其成员之一是指向该结构本身的指针。自引用结构的通用语法如下：

```
struct tag {
member1;
member2;
- - - -
struct tag *next;
};
```

这里，`next` 是一个指向结构 `struct tag` 本身的指针变量。请注意此处给出的自引用结构示例：

```
struct members {
char name[20];
struct members *next;
};
```

## 7-1\. 以交互方式生成数字列表

### 问题

你想要以交互方式生成一个数字列表。



### 解决方案

编写一个 C 程序，用于生成一个数字列表，具体要求如下：

*   程序以交互方式确定列表的大小；即列表大小不是预先固定的。
*   程序使用 `calloc()` 函数动态分配列表所需的内存。
*   列表使用一个简单的临时公式生成的数字进行填充。

#### 代码

以下是按照这些规范编写的 C 程序代码。在文本编辑器中输入以下 C 程序，并将其保存在 `C:\Code` 文件夹中，文件名为 `srs1.c`：

```
/* 本程序使用 calloc() 函数进行动态内存分配。 */
#include                                                  /* L1 */
/* BL */
main()                                                             /* L2 */
{                                                                  /* L3 */
int n, i, j;                                                      /* L4 */
int *ptr, *list[10];                                              /* L5 */
printf("请输入一个整数作为列表大小 (1 <= n <= 20): ");      /* L6 */
scanf("%d", &n);                                                  /* L7 */
for(i = 0; i < 10; i++) {                                        /* L8 */
list[i] = (int *) calloc(n, sizeof(int));                       /* L9 */
for(j = 0; j < n; j++)                                          /* L10 */
*(list[i] + j) = i + j + 10;                                  /* L11 */
}                                                                /* L12 */
/* BL  */
printf("显示列表中各项的值\n");              /* L13 */
for(i = 0; i < 10; i++) {                                       /* L14 */
printf("List[%d]: ", i);                                       /* L15 */
for(j = 0; j < n; j++) {                                       /* L16 */
printf("%d ", *(list[i] + j));                                /* L17 */
}                                                              /* L18 */
printf("\n");                                                   /* L19 */
}                                                                /* L20 */
/* BL  */
return(0);                                                       /* L21 */
}                                                                  /* L22 */
```

编译并执行此程序。以下是该程序的一次运行示例：

```
请输入一个整数作为列表大小 (1 <= n <= 20): 20
显示列表中各项的值
List[0]: 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29
List[1]: 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30
List[2]: 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31
List[3]: 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32
List[4]: 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33
List[5]: 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34
List[6]: 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35
List[7]: 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36
List[8]: 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37
List[9]: 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38
```

### 工作原理

`calloc()` 函数用于为数组动态分配内存。你也可以使用 `malloc()` 函数为数组动态分配内存。但对于数组来说，`calloc()` 更为方便。与 `malloc()` 不同，`calloc()` 函数会将整个分配的内存初始化为空字符值（`'\0'`）。与 `malloc()` 一样，`calloc()` 函数也返回一个指向 void 的指针，该指针指向所分配内存块的第一个字节。使用 `calloc()` 函数的语句通用语法如下：

```
ptr = (dataType *) calloc (n, size);
```

这里，`ptr` 是一个指向 `dataType` 类型变量的指针；`dataType` 是任何有效的数据类型，例如 `int`、`char`、`float` 等；`size` 是一个整数（或计算结果为整数的表达式），表示每个对象所需的字节数（例如，如果数组类型是 `int`，则 `size` 为 2）；`n` 是一个整数（或计算结果为整数的表达式），表示对象的数量（例如，如果数组包含十个元素，则 `n` 为 10）。此函数分配一个连续的内存块，其字节大小至少为 `n × size`。如果无法分配所需的内存，则返回一个 `NULL` 指针。

在第 5 行代码中，你声明了一个包含十个元素的指向 `int` 的指针数组，并将其命名为 `list`。这意味着你拥有十个指向 `int` 的指针，并且可以使用符号 `list[i]` 来引用其中任何一个。你将把包含 `n` 个 `int` 类型值的列表附加到每个指针上，而 `n` 的值将由用户在运行时输入。第 7 行代码接受输入的 `n` 值。第 8 到 12 行代码包含嵌套的 `for` 循环。在第 9 行代码中，你动态分配了内存。为了方便你快速参考，这里再次列出第 9 行代码：

```
list[i] = (int *) calloc(n, sizeof(int));                           /* L9 */
```

这行代码执行后，会预留 `n` 个内存块（每个块包含 2 个字节，即 `int` 的大小），并返回一个强制转换为 `(int *)` 类型的指针，然后将其赋值给 `list[i]`。现在，你可以将包含 `n` 个 `int` 值的列表赋值给 `int` 指针 `list[i]`。当然，你在第 10 到 11 行代码中已经将包含 `n` 个 `int` 值的列表赋值给了 `list[i]`，这两行代码包含执行 `n` 次迭代的内部 `for` 循环。赋值操作在第 11 行代码中完成，如你所见，这里将任意值赋给了 `list[i]`。

列表中被赋值的值会在第 14 到 20 行代码中显示在屏幕上，这些代码包含嵌套的 `for` 循环。

## 7-2\. 使用匿名变量创建链表

### 问题

你想使用匿名变量创建一个链表。

### 解决方案

编写一个 C 程序来创建一个链表，具体要求如下：

*   程序使用通过 `malloc()` 函数创建的匿名变量。
*   程序创建一个名为 `members` 的结构体。该结构体的一个成员是名为 `name` 的 `char` 类型数组。为 `name` 分配适当的值，并在屏幕上显示这些名称。



#### 代码

以下是根据这些规范编写的 C 程序代码。请在文本编辑器中输入以下 C 程序，并将其保存在文件夹 `C:\Code` 中，文件名为 `srs2.c`：

```
/* This program implements a simple linear linked list. */
/* Function malloc() is used to create the components of list. */
/* BL */
#include                                                  /* L1 */
#include                                                 /* L2 */
#include                                                 /* L3 */
/* BL */
struct members {                                                   /* L4 */
char name[20];                                                   /* L5 */
struct members *next;                                            /* L6 */
};                                                                 /* L7 */
/* BL */
typedef struct members node;                                       /* L8 */
/* BL */
void display(node *start);                                         /* L9 */
/* BL */
main()                                                             /* L10 */
{                                                                  /* L11 */
node *start;                                                     /* L12 */
/* BL  */
start = (node *) malloc(sizeof(node));                           /* L13 */
strcpy(start->name, "lina");                                     /* L14 */
start->next = (node *) malloc(sizeof(node));                     /* L15 */
strcpy(start->next->name, "mina");                               /* L16 */
start->next->next = (node *) malloc(sizeof(node));               /* L17 */
strcpy(start->next->next->name, "bina");                         /* L18 */
start->next->next->next = (node *) malloc(sizeof(node));         /* L19 */
strcpy(start->next->next->next->name, "tina");                   /* L20 */
start->next->next->next->next = NULL;                            /* L21 */
/* BL  */
printf("Names of all the members:\n");                           /* L22 */
display(start);                                                  /* L23 */
/* BL  */
return(0);                                                       /* L24 */
}                                                                  /* L25 */
/* BL  */
void display(node *start)                                          /* L26 */
{                                                                  /* L27 */
int flag = 1;                                                     /* L28 */
/* BL  */
do {                                                              /* L29 */
printf("%s\n", start->name);                                    /* L30 */
if(start->next == NULL)                                         /* L31 */
flag = 0;                                                     /* L32 */
start = start->next;                                            /* L33 */
} while (flag);                                                  /* L34 */
/* BL  */
return;                                                           /* L35 */
}                                                                  /* L36 */
```

编译并执行此程序，屏幕上将显示以下文本行：

```
Names of all the members:
lina
mina
bina
tina
```

### 工作原理

首先，请注意此程序的显著特点：

*   结构体 `members` 的声明放在函数 `main()` 外部，因此其作用域为 `extern`，任何函数都可以无障碍地访问它。
*   使用 `typedef`，将类型名 `struct members` 改为 `node`，因为较短的名称更方便读写。

请注意第 13 行到第 21 行的代码块。图 7-1 说明了这些代码行的工作原理；该图由九个示意图组成，每个代码行对应一个示意图。此程序的显著特点是，这里使用的 `node` 类型变量是匿名的，并且是借助动态内存分配函数 `malloc()` 创建的。这就是创建和处理链表的方式。在创建和处理链表的程序中，你很少会看到命名变量。

![A433744_1_En_7_Fig1a_HTML.jpg](img/A433744_1_En_7_Fig1a_HTML.jpg)![A433744_1_En_7_Fig1b_HTML.jpg](img/A433744_1_En_7_Fig1b_HTML.jpg)

图 7-1.

程序 srs2 执行期间的内存快照

执行第 13 行后，为 `node` 类型的匿名变量分配了一个内存块，并将指针 `start` 指向它。执行第 14 行后，字符串 `"lina"` 被复制到该内存块中为 `name` 保留的槽位中。执行第 15 行后，又为 `node` 类型的匿名变量分配了一个内存块（这是第二个），并将指针 `start->next` 指向它。执行第 16 行后，字符串 `"mina"` 被复制到第二个内存块中为 `name` 保留的槽位中。执行第 17 行后，又为 `node` 类型的匿名变量分配了一个内存块（这是第三个），并将指针 `start->next->next` 指向它。

执行第 18 行后，字符串 `"bina"` 被复制到第三个内存块中为 `name` 保留的槽位中。执行第 19 行后，又为 `node` 类型的匿名变量分配了一个内存块（这是第四个），并将指针 `start->next->next->next` 指向它。执行第 20 行后，字符串 `"tina"` 被复制到第四个内存块中为 `name` 保留的槽位中。执行第 21 行后，指针 `start->next->next->next->next` 被赋值为 `NULL`。现在它是一个不指向任何地方的 `NULL` 指针。

第 23 行调用了函数 `display()`，该函数在屏幕上显示所有四个名字。

## 7-3. 从链表中删除一个组件

### 问题

你想从链表中删除一个组件。

### 解决方案

编写一个 C 程序，从链表中删除一个组件，具体要求如下：

*   该程序使用函数 `malloc()` 创建链表组件，实现一个简单的线性链表。
*   该程序从该链表中删除几个组件。

#### 代码

以下是根据这些规范编写的 C 程序代码。请在文本编辑器中输入以下 C 程序，并将其保存在文件夹 `C:\Code` 中，文件名为 `srs3.c`：


```c
/* 该程序实现了一个简单的线性链表。 */
/* 使用函数 malloc() 来创建链表的各个节点。 */
/* 链表中的部分节点被删除。 */
/* 空行 */
#include                                                  /* L1 */
#include                                                 /* L2 */
#include                                                 /* L3 */
/* 空行 */
struct members {                                                   /* L4 */
char name[20];                                                   /* L5 */
struct members *next;                                            /* L6 */
};                                                                 /* L7 */
/* 空行 */
typedef struct members node;                                       /* L8 */
/* 空行 */
void display(node *start);                                         /* L9 */
/* 空行 */
main()                                                             /* L10 */
{                                                                  /* L11 */
node *start, *temp = NULL;                                       /* L12 */
/* 空行  */
start = (node *) malloc(sizeof(node));                           /* L13 */
strcpy(start->name, "lina");                                     /* L14 */
start->next = (node *) malloc(sizeof(node));                     /* L15 */
strcpy(start->next->name, "mina");                               /* L16 */
start->next->next = (node *) malloc(sizeof(node));               /* L17 */
strcpy(start->next->next->name, "bina");                         /* L18 */
start->next->next->next = (node *) malloc(sizeof(node));         /* L19 */
strcpy(start->next->next->next->name, "tina");                   /* L20 */
start->next->next->next->next = NULL;                            /* L21 */
/* 空行  */
printf("所有成员的名字:\n");                           /* L22 */
display(start);                                                  /* L23 */
/* 空行  */
printf("\n 删除第一个节点 - lina\n");                   /* L24 */
temp = start->next;                                              /* L25 */
free(start);                                                     /* L26 */
start = temp;                                                    /* L27 */
temp = NULL;                                                     /* L28 */
display(start);                                                  /* L29 */
/* 空行  */
printf("\n 删除非第一个节点 - bina\n");               /* L30 */
temp = start->next->next;                                        /* L31 */
free(start->next);                                               /* L32 */
start->next = temp;                                              /* L33 */
temp = NULL;                                                     /* L34 */
display(start);                                                  /* L35 */
/* 空行  */
return(0);                                                       /* L36 */
}                                                                  /* L37 */
/* 空行  */
void display(node *start)                                          /* L38 */
{                                                                  /* L39 */
int flag = 1;                                                     /* L40 */
/* 空行  */
do {                                                              /* L41 */
printf("%s\n", start->name);                                    /* L42 */
if(start->next == NULL)                                         /* L43 */
flag = 0;                                                     /* L44 */
start = start->next;                                            /* L45 */
} while (flag);                                                  /* L46 */
/* 空行  */
return;                                                           /* L47 */
}                                                                  /* L48 */
```

编译并执行该程序，屏幕上将显示以下文本：

```
所有成员的名字:
lina
mina
bina
tina
删除第一个节点 - lina
mina
bina
tina
删除非第一个节点 - bina
mina
tina
```


### 工作原理

链表的一个显著特点是能够轻松地插入和删除其中的元素。而在数组中，删除或插入一个元素则是一项麻烦的任务。图 7-2 展示了如何从链表中删除一个元素。删除链表中第一个元素的过程与删除其他元素略有不同。

![A433744_1_En_7_Fig2_HTML.jpg](img/A433744_1_En_7_Fig2_HTML.jpg)

图 7-2.

删除链表中元素的一般过程

在第 13 至 21 行，创建了一个包含四个元素的链表，如图 7-2 (a) 所示。在第 25 至 28 行，第一个元素（`lina`）被从链表中删除。在第 31 至 34 行，（现在的）第二个元素（`bina`）被从链表中删除。图 7-3 展示了从链表中移除第一个元素（`lina`）的过程。图 7-4 展示了从链表中移除（现在的）第二个元素（`bina`）的过程。

![A433744_1_En_7_Fig4_HTML.jpg](img/A433744_1_En_7_Fig4_HTML.jpg)

图 7-4.

从线性链表中删除第二个元素 (bina)，程序 srs3

![A433744_1_En_7_Fig3_HTML.jpg](img/A433744_1_En_7_Fig3_HTML.jpg)

图 7-3.

从线性链表中删除第一个元素，程序 srs3

首先，考虑从链表中移除第一个元素（`lina`）。此处重现第 25 至 28 行，以便快速参考：

```
temp = start->next;                                                /* L25 */
free(start);                                                       /* L26 */
start = temp;                                                      /* L27 */
temp = NULL;                                                       /* L28 */
```

在第 25 行，指针 `temp` 被指向第二个元素（`mina`），如图 7-3 (a) 所示。在第 26 行，分配给第一个元素（`lina`）的内存被释放。结果，第一个元素被销毁，如图 7-3 (b) 所示。此时，指针 `start` 的内容相当于垃圾值。在第 27 行，指针 `start` 被指向（现在的）第一个元素（`mina`），如图 7-3 (c) 所示。删除过程至此完成。但指针 `temp` 仍然指向第一个元素。纯粹主义者可能会反对这种情况。因此，为了安抚纯粹主义者，在第 28 行将指针 `temp` 赋值为 `NULL`。但在专业程序中，你不会看到第 28 行，因为它是对程序性能的无用负担。如果 `temp` 指向链表，你应该直接忽略它。

现在考虑从链表中移除（现在的）第二个元素（`bina`）。此处重现第 31 至 34 行，以便快速参考：

```
temp = start->next->next;                                          /* L31 */
free(start->next);                                                 /* L32 */
start->next = temp;                                                /* L33 */
temp = NULL;                                                       /* L34 */
```

在第 31 行，指针 `temp` 被指向第三个也是最后一个元素（`tina`），如图 7-4 (a) 所示。在第 32 行，分配给第二个元素（`bina`）的内存被释放；结果，第二个元素（`bina`）被销毁，如图 7-4 (b) 所示。此时，第一个元素（`mina`）中指针的内容相当于垃圾值。在第 33 行，第一个元素（`mina`）中的指针被指向第二个也是最后一个元素（`tina`），如图 7-4 (c) 所示。删除过程至此完成。但为了安抚纯粹主义者，我在第 34 行将 `temp` 赋值为 `NULL`。在开发专业程序时，你不会使用第 34 行，因为它是对程序性能的无用负担。

## 7-4. 向链表中插入一个元素

### 问题

你想要向链表中插入一个元素。

### 解决方案

编写一个 C 程序，向链表中插入一个元素，具体要求如下：

*   该程序使用 `malloc()` 函数创建一个简单的线性链表来生成链表的元素。
*   该程序向此链表中插入几个元素。



#### 代码

以下是按照这些规范编写的 C 程序代码。在文本编辑器中输入以下 C 程序，并将其保存到文件夹`C:\Code`中，文件名为`srs4.c`：

```
/* This program implements a simple linear linked list using the function malloc(). */
/* Couple of components are inserted in the list after creating it. */
/* BL */
#include                                                  /* L1 */
#include                                                 /* L2 */
#include                                                 /* L3 */
/* BL */
struct members {                                                   /* L4 */
char name[20];                                                   /* L5 */
struct members *next;                                            /* L6 */
};                                                                 /* L7 */
/* BL */
typedef struct members node;                                       /* L8 */
/* BL */
void display(node *start);                                         /* L9 */
/* BL */
main()                                                             /* L10 */
{                                                                  /* L11 */
node *start, *temp;                                              /* L12 */
/* BL  */
start = (node *) malloc(sizeof(node));                           /* L13 */
strcpy(start->name, "lina");                                     /* L14 */
start->next = (node *) malloc(sizeof(node));                     /* L15 */
strcpy(start->next->name, "mina");                               /* L16 */
start->next->next = (node *) malloc(sizeof(node));               /* L17 */
strcpy(start->next->next->name, "bina");                         /* L18 */
start->next->next->next = NULL;                                  /* L19 */
/* BL  */
printf("Names of all the members:\n");                           /* L20 */
display(start);                                                  /* L21 */
/* BL  */
printf("\nInserting sita at first position\n");                  /* L22 */
temp = (node *) malloc(sizeof(node));                            /* L23 */
strcpy(temp->name, "sita");                                      /* L24 */
temp->next = start;                                              /* L25 */
start = temp;                                                    /* L26 */
display(start);                                                  /* L27 */
/* BL  */
printf("\nInserting tina between lina and mina\n");              /* L28 */
temp = (node *) malloc(sizeof(node));                            /* L29 */
strcpy(temp->name, "tina");                                      /* L30 */
temp->next = start->next->next;                                  /* L31 */
start->next->next = temp;                                        /* L32 */
display(start);                                                  /* L33 */
/* BL  */
return(0);                                                       /* L34 */
}                                                                  /* L35 */
/* BL  */
```

```
void display(node *start)                                          /* L36 */
{                                                                  /* L37 */
int flag = 1;                                                     /* L38 */
/* BL  */
do {                                                              /* L39 */
printf("%s\n", start->name);                                    /* L40 */
if(start->next == NULL)                                         /* L41 */
flag = 0;                                                     /* L42 */
start = start->next;                                            /* L43 */
} while (flag);                                                  /* L44 */
/* BL  */
return;                                                           /* L45 */
}                                                                  /* L46 */
```

编译并执行此程序，屏幕上将显示以下文本行：

```
Names of all the members:
lina
mina
bina
Inserting sita at first position
sita
lina
mina
bina
Inserting tina between lina and mina
sita
lina
tina
mina
bina
```

### 工作原理

在列表开头插入组件的过程与在列表其他位置插入组件的过程略有不同。本程序处理了这两种情况。图 7-5 展示了在线性链表中插入新组件的通用过程。

![A433744_1_En_7_Fig5_HTML.jpg](img/A433744_1_En_7_Fig5_HTML.jpg)

图 7-5.

在线性链表中插入新组件的通用过程

在第 23 至 26 行，一个新组件（`sita`）被插入到列表的开头。图 7-6 展示了这一过程。在第 29 至 32 行，一个新组件（`tina`）被插入到列表的组件`lina`和`mina`之间，如图 7-7 所示。

![A433744_1_En_7_Fig7a_HTML.jpg](img/A433744_1_En_7_Fig7a_HTML.jpg)![A433744_1_En_7_Fig7b_HTML.jpg](img/A433744_1_En_7_Fig7b_HTML.jpg)

图 7-7.

不在列表开头插入新组件（sita），程序 srs4

![A433744_1_En_7_Fig6a_HTML.jpg](img/A433744_1_En_7_Fig6a_HTML.jpg)![A433744_1_En_7_Fig6b_HTML.jpg](img/A433744_1_En_7_Fig6b_HTML.jpg)

图 7-6.

在列表开头插入新组件（sita），程序 srs4

考虑第 23 至 26 行的代码块。执行第 23 行后，为`node`类型的匿名变量分配了一个内存块，指针`temp`指向该内存块，如图 7-6 (a)所示。执行第 24 行后，字符串`"sita"`被复制到新分配内存块中为`name`预留的槽位，如图 7-6 (b)所示。执行第 25 行后，指针`temp->next`指向列表中的第一个组件（`lina`），如图 7-6 (c)所示。执行第 26 行后，指针`start`指向新创建的组件`sita`，如图 7-6 (d)所示。指针`temp`仍然指向组件`sita`。可以为指针`temp`赋一个`NULL`值，但这会略微影响程序的性能。建议忽略指针`temp`，而不是为其赋`NULL`值。

现在考虑第 29 至 32 行的代码块。执行第 29 行后，为`node`类型的匿名变量分配了一个内存块，指针`temp`指向该内存块，如图 7-7 (a)所示。执行第 30 行后，字符串`"tina"`被复制到新分配内存块中为`name`预留的槽位，如图 7-7 (b)所示。执行第 31 行后，指针`temp->next`指向列表中的第三个组件（`mina`），如图 7-7 (c)所示。执行第 32 行后，指针`start->next->next`指向新创建的组件`tina`，如图 7-7 (d)所示。指针`temp`仍然指向组件`tina`。可以为指针`temp`赋一个`NULL`值，但这会略微影响程序的性能（即执行时间增加）。建议忽略指针`temp`，而不是为其赋`NULL`值。

## 7-5\. 在交互式会话中创建链表

### 问题

你希望在交互式会话中创建一个链表。



### 解决方案

编写一个 C 程序，在交互式会话中创建一个链表，具体要求如下：

*   程序使用`malloc()`函数创建链表组件，实现一个简单的线性链表。
*   程序接收用户在程序执行期间输入的组件数据，然后将这些数据显示在屏幕上。

#### 代码

以下是按照这些要求编写的 C 程序代码。在文本编辑器中输入以下 C 程序，并将其保存在文件夹`C:\Code`中，文件名为`srs5.c`：

```
/* This program implements a simple linear linked list. */
/* Components of list are created in interactive session. */
/* BL */
#include                                                  /* L1 */
#include                                                 /* L2 */
#include                                                 /* L3 */
/* BL */
struct members {                                                   /* L4 */
char name[20];                                                   /* L5 */
struct members *next;                                            /* L6 */
};                                                                 /* L7 */
/* BL */
typedef struct members node;                                       /* L8 */
/* BL */
void display(node *start);                                         /* L9 */
void create(node *start);                                          /* L10 */
/* BL  */
main()                                                             /* L11 */
{                                                                  /* L12 */
node *start, *temp;                                              /* L13 */
/* BL  */
start = (node *) malloc(sizeof(node));                           /* L14 */
temp = start;                                                    /* L15 */
create(start);                                                   /* L16 */
/* BL  */
start = temp;                                                    /* L17 */
printf("\nNames of all the members:\n");                         /* L18 */
display(start);                                                  /* L19 */
/* BL  */
return(0);                                                       /* L20 */
}                                                                  /* L21 */
/* BL  */
void display(node *start)                                          /* L22 */
{                                                                  /* L23 */
int flag = 1;                                                     /* L24 */
/* BL  */
do {                                                              /* L25 */
printf("%s\n", start->name);                                    /* L26 */
if(start->next == NULL)                                         /* L27 */
flag = 0;                                                     /* L28 */
start = start->next;                                            /* L29 */
} while (flag);                                                  /* L30 */
/* BL  */
return;                                                           /* L31 */
}                                                                  /* L32 */
/* BL  */
void create(node *start)                                           /* L33 */
{                                                                  /* L34 */
int flag = 1;                                                     /* L35 */
char ch;                                                          /* L36 */
printf("Enter name: ");                                           /* L37 */
/* BL  */
do {                                                             /* L38 */
scanf(" %[^\n]", start->name);                                 /* L39 */
printf("Any more name? (y/n): ");                              /* L40 */
scanf(" %c", &ch);                                             /* L41 */
if(ch == 'n'){                                                 /* L42 */
flag = 0;                                                    /* L43 */
start->next = NULL;                                          /* L44 */
}                                                              /* L45 */
else {                                                         /* L46 */
start->next = (node *) malloc(sizeof(node));                 /* L47 */
start = start->next;                                         /* L48 */
printf("Enter name: ");                                      /* L49 */
}                                                              /* L50 */
} while (flag);                                                  /* L51 */
/* BL  */
return;                                                          /* L52 */
}                                                                  /* L53 */
```

编译并执行此程序。该程序的一次运行示例如下：

```
Enter name: lina
Any more name? (y/n): y
Enter name: mina
Any more name? (y/n): y
Enter name: bina
Any more name? (y/n): y
Enter name: tina
Any more name? (y/n): n
Names of all the members:
lina
mina
bina
tina
```



### 工作原理

这是一个交互式程序。处理链表的专业程序必然是交互式的。在交互式程序中，链表在编译时无法确定其组件数量。因此，该程序使用了一个 `do-while` 循环，其中包含创建新组件并填充数据的基本语句。创建完一个组件后，程序会询问用户是否要再创建一个组件。如果用户回答“否”，则循环终止；否则，循环继续。

程序启动时，执行第 13 行，其中声明了两个指针变量 `start` 和 `temp`，类型均为 `pointer to node`。在第 14 行，为 `node` 类型的匿名变量分配了一块内存，并将指针 `start` 指向该内存，如图 7-1 (a) 所示。

在第 15 行，将 `start` 的值赋给 `temp`。这一步与组件的创建无关。在第 15 行，将 `start` 的值保存在 `temp` 中，以便在第 19 行调用 `display()` 函数时使用这个保存的值。

在第 16 行，调用了 `create()` 函数。请注意第 33 至 53 行中 `create()` 函数的定义。在第 35 和 36 行声明了两个变量。在第 37 行，程序要求你输入第一个组件的名称。在前面的运行示例中，我输入了名称 `lina`。然后 `do-while` 循环开始，执行第 39 行。第 39 行包含一个 `scanf()` 函数，它接受通过键盘为第一个组件输入的 `name`，并将其复制到为第一个组件分配的内存块中为 `name` 预留的槽位中，如图 7-1 (b) 所示。接着，第 40 行向用户提问：`Any more items? (y/n)`。对此问题，用户通过输入 `y` 回答“是”。这个字母在第 41 行被赋值给 `char` 类型的变量 `ch`。

然后是第 42 至 50 行的 `if-else` 语句。如果用户对前述问题输入 `n` 作为回答，则执行第 43 和 44 行；如果用户输入的是 `y` 而非 `n`，则执行第 47 至 49 行。由于用户输入了 `y`，因此执行第 47 至 49 行。在第 47 行，为 `node` 类型的匿名变量分配了一块内存，并将指针 `start->next` 指向该内存，如图 7-1 (c) 所示。在第 48 行，将指针 `start` 设置为指向链表中的第二个组件。第二个组件中的指针现在被重新定义为 `start->next`。第 48 行在每次迭代中都会重置 `start` 的值。正因为第 48 行，你在这个程序中不会看到像 `start->next->next->next->next` 这样长的链式调用。图 7-1 (a) 显示了执行第 48 行后的内存快照。在第 49 行，程序要求用户输入第二个组件的名称。在前面的运行示例中，用户为第二个组件输入了名称 `mina`。

现在开始循环的第二次迭代。接着执行第 39 行，将用户输入的名称 (`mina`) 复制到第二个组件中为 `name` 预留的槽位中。在第 40 行，程序向用户提问：`Any more items? (y/n)`。对此问题，用户通过输入 `y` 回答“是”。因此，计算机控制权跳转到第 47 行，在此为链表的第三个组件分配一块内存，并使指针 `start->next`（即第二个组件中的指针）指向这第三个组件，如图 7-8 (b) 所示。执行第 48 行后，指针 `start` 被设置为指向链表中的第三个组件，如图 7-8 (c) 所示。第三个组件中的指针现在被重新定义为 `start->next`。在第 49 行，程序要求用户输入第三个组件的名称。在前面的运行示例中，用户为第三个组件输入了名称 `bina`。

![A433744_1_En_7_Fig8a_HTML.jpg](img/A433744_1_En_7_Fig8a_HTML.jpg)![A433744_1_En_7_Fig8b_HTML.jpg](img/A433744_1_En_7_Fig8b_HTML.jpg)

图 7-8.
程序 srs5 的内存快照

现在开始循环的第三次迭代。接着执行第 39 行，将用户输入的名称 (`bina`) 复制到第三个组件中为 `name` 预留的槽位中。在第 40 行，程序向用户提问：`Any more items? (y/n)`。对此问题，用户通过输入 `y` 回答“是”。因此，计算机控制权跳转到第 47 行，在此为链表的第四个组件分配一块内存，并使指针 `start->next`（即第三个组件中的指针）指向这第四个组件，如图 7-8 (d) 所示。

执行第 48 行后，指针 `start` 被设置为指向链表中的第四个组件，如图 7-8 (e) 所示。第四个组件中的指针现在被重新定义为 `start->next`。在第 49 行，程序要求用户输入第三个组件的名称。在前面的运行示例中，用户为第四个组件输入了名称 `tina`。

现在开始循环的第四次迭代。接着执行第 39 行，将用户输入的名称 (`tina`) 复制到第四个组件中为 `name` 预留的槽位中。在第 40 行，程序向用户提问：`Any more items? (y/n)`。对此问题，用户通过输入 `n` 回答“否”。因此，执行第 43 和 44 行。在第 43 行，`int` 类型的变量 `flag` 被赋值为 0。在第 44 行，第四个组件中的指针被赋值为 `NULL`，如图 7-8 (f) 所示。现在循环迭代终止。因此，`create()` 函数的执行也终止，计算机控制权返回到 `main()` 函数。

接着执行第 17 行。现在 `start` 被设置为指向第一个组件 `lina`，如图 7-1 (i) 所示。在第 15 行中保存 `start` 的初始值正是为了这个目的。

## 7-6\. 处理线性链表

### 问题

你想要创建一个专业的程序来处理线性链表。

### 解决方案

编写一个 C 程序，创建一个专业的程序来处理线性链表，具体要求如下：

*   该程序以交互方式创建一个线性链表。
*   创建链表后，可以向其中插入任意数量的组件。
*   可以从该链表中删除任意数量的组件。
*   该程序能够清空现有链表以创建新链表。
*   该程序在创建链表后、插入组件后以及删除组件后，都会在屏幕上显示链表。
*   该程序配备了一个菜单，大致如下所示：
    *   选择所需操作。
    *   输入 1 创建新链表。
    *   输入 2 在链表中插入一个组件。
    *   输入 3 从链表中删除一个组件。
    *   输入 4 结束会话。
    *   现在输入一个数字（1、2、3 或 4）。
*   程序开始执行时，此菜单会出现在屏幕上。用户需要输入一个合适的数字（1、2、3 或 4）来表示其选择。理想情况下，用户应先输入 1，然后创建合适的链表。链表创建后，会显示在屏幕上，并且用户会返回到此菜单。现在用户可以输入 2 在链表中插入一个新组件。此外，用户可以输入 3 从链表中删除一个组件。用户也可以输入 1 来创建一个新链表。在这种情况下，现有的链表会被销毁。最后，用户可以输入 4 来终止程序的执行。



#### 代码

以下是按照这些规范编写的 C 程序代码。请在文本编辑器中输入以下 C 程序，并将其保存在文件夹 `C:\Code` 中，文件名为 `srs6.c`：



```
/* 该程序实现了一个具有专业质量的简单线性链表。 */
/* BL */
#include                                                 /* L1 */
#include                                                /* L2 */
#include                                                /* L3 */
/* BL */
struct members {                                                  /* L4 */
char name[20];                                                  /* L5 */
struct members *next;                                           /* L6 */
};                                                                /* L7 */
/* BL */
typedef struct members node;                                      /* L8 */
/* BL */
int menu(void);                                                   /* L9 */
void create(node *start);                                         /* L10 */
void display(node *start);                                        /* L11 */
node *insert(node *start);                                        /* L12 */
node *delete(node *start);                                        /* L13 */
node *location(node *start, char target[]);                       /* L14 */
/* BL  */
main()                                                            /* L15 */
{                                                                 /* L16 */
node *start = NULL, *temp;                                      /* L17 */
int selection;                                                  /* L18 */
/* BL  */
do {                                                            /* L19 */
selection = menu();                                           /* L20 */
switch(selection) {                                           /* L21 */
/* BL  */
case 1:                                                       /* L22 */
start = (node *) malloc(sizeof (node));                     /* L23 */
temp = start;                                               /* L24 */
create(start);                                              /* L25 */
start = temp;                                               /* L26 */
display(start);                                             /* L27 */
continue;                                                   /* L28 */
/* BL  */
case 2:                                                       /* L29 */
if (start == NULL) {                                         /* L30 */
printf("\n 列表为空！请选择选项 1。\n");        /* L31 */
continue;                                                 /* L32 */
}                                                           /* L33 */
start = insert(start);                                      /* L34 */
display(start);                                             /* L35 */
continue;                                                   /* L36 */
/* BL  */
case 3:                                                       /* L37 */
if (start == NULL) {                                        /* L38 */
printf("\n 列表为空！请选择选项 1。\n");        /* L39 */
continue;                                                 /* L40 */
}                                                           /* L41 */
start = delete(start);                                      /* L42 */
display(start);                                             /* L43 */
continue;                                                   /* L44 */
/* BL  */
default:                                                      /* L45 */
printf("\n 会话结束。\n");                              /* L46 */
}                                                             /* L47 */
}while(selection != 4);                                         /* L48 */
/* BL  */
return(0);                                                      /* L49 */
}                                                                 /* L50 */
/* BL  */
int menu(void)                                                    /* L51 */
{                                                                 /* L52 */
int selection;                                                   /* L53 */
do {                                                             /* L54 */
printf("\n 请选择所需操作：\n");                   /* L55 */
printf("输入 1 以创建新的链表\n");               /* L56 */
printf("输入 2 以在链表中插入一个元素\n");         /* L57 */
printf("输入 3 以从链表中删除一个元素\n");       /* L58 */
printf("输入 4 以结束会话。\n");                       /* L59 */
printf("\n 现在输入一个数字（1、2、3 或 4）：");               /* L60 */
scanf("%d", &selection);                                       /* L61 */
if((selection  4))                         /* L62 */
printf("无效数字！请重试。\n");               /* L63 */
}while((selection  4));                      /* L64 */
return(selection);                                               /* L65 */
}                                                                 /* L66 */
/* BL  */
void create(node *start)                                          /* L67 */
{                                                                 /* L68 */
int flag = 1;                                                    /* L69 */
char ch;                                                         /* L70 */
printf("输入姓名：");                                          /* L71 */
/* BL  */
do {                                                            /* L72 */
scanf(" %[^\n]", start->name);                                /* L73 */
printf("还有更多姓名吗？（y/n）：");                              /* L74 */
scanf(" %c", &ch);                                            /* L75 */
if(ch == 'n'){                                                /* L76 */
flag = 0;                                                   /* L77 */
start->next = NULL;                                         /* L78 */
}                                                             /* L79 */
else {                                                        /* L80 */
start->next = (node *) malloc(sizeof(node));                /* L81 */
start = start->next;                                        /* L82 */
printf("输入姓名：");                                     /* L83 */
}                                                             /* L84 */
} while (flag);                                                 /* L85 */
/* BL  */
return;                                                         /* L86 */
}                                                                 /* L87 */
/* BL  */
void display(node *start)                                         /* L88 */
{                                                                 /* L89 */
int flag = 1;                                                    /* L90 */
if (start == NULL){                                              /* L91 */
printf("\n 列表为空！请选择选项 1。\n");            /* L92 */
return;                                                       /* L93 */
}                                                                /* L94 */
printf("\n 列表中所有成员的姓名：\n");             /* L95 */
/* BL  */
do {                                                             /* L96 */
printf("%s\n", start->name);                                   /* L97 */
if(start->next == NULL)                                        /* L98 */
flag = 0;                                                    /* L99 */
start = start->next;                                           /* L100 */
} while (flag);                                                 /* L101 */
/* BL   */
return;                                                          /* L102 */
}                                                                 /* L103 */
/* BL   */
node *insert(node *start)                                         /* L104 */
{                                                                 /* L105 */
int flag = 1;                                                    /* L106 */
node *new, *before, *tmp;                                        /* L107 */
char newName[20];                                                /* L108 */
char target[20];                                                 /* L109 */
/* L110 */
printf("输入要插入的姓名：");                           /* L111 */
scanf(" %[^\n]", newName);                                       /* L112 */
printf("放在哪个姓名之前？如果是最后一个，请输入\"last\"：");   /* L113 */
scanf(" %[^\n]", target);                                        /* L114 */
/* Bl   */
if(strcmp(target, "last") == 0) {                                /* L115 */
tmp = start;                                                    /* L116 */
/* BL   */
do{                                                             /* L117 */
start = start->next;                                         /* L118 */
if(start->next == NULL){                                     /* L119 */
new = (node *)malloc(sizeof(node));                          /* L120 */
strcpy(new->name, newName);                                  /* L121 */
start->next = new;                                           /* L122 */
new->next = NULL;                                            /* L123 */
flag = 0;                                                    /* L124 */
}                                                             /* L125 */
}while(flag);                                                   /* L126 */
/* BL   */
start = tmp;                                                    /* L127 */
return(start);                                                  /* L128 */
}                                                                /* L129 */
/* BL   */
if(strcmp(start->name, target) == 0) {                           /* L130 */
new = (node *)malloc(sizeof(node));                             /* L131 */
strcpy(new->name, newName);                                     /* L132 */
new->next = start;                                              /* L133 */
start = new;                                                    /* L134 */
}                                                                /* L135 */
else {                                                           /* L136 */
before = location(start, target);                               /* L137 */
if (before == NULL)                                             /* L138 */
printf("\n 无效输入！请重试\n");                /* L139 */
else {                                                          /* L140 */
new = (node *)malloc(sizeof(node));                           /* L141 */
strcpy(new->name, newName);                                   /* L142 */
new->next = before->next;                                     /* L143 */
before->next = new;                                           /* L144 */
}                                                               /* L145 */
}                                                                /* L146 */
return(start);                                                   /* L147 */
}                                                                 /* L148 */
/* BL   */
node *delete(node *start)                                         /* L149 */
{                                                                 /* L150 */
node *before, *tmp;                                              /* L151 */
char target[20];                                                 /* L152 */
/* BL   */
printf("\n 输入要删除的姓名：");                          /* L153 */
scanf(" %[^\n]", target);                                        /* L154 */
/* BL   */
if(strcmp(start->name, target) == 0)                             /* L155 */
if(start->next == NULL){                                      /* L156 */
free(start);                                                /* L157 */
start = NULL;                                               /* L158 */
}                                                             /* L159 */
else                                                          /* L160 */
{                                                              /* L161 */
tmp = start->next;                                           /* L162 */
free(start);                                                 /* L163 */
start = tmp;                                                 /* L164 */
}                                                              /* L165 */
else {                                                           /* L166 */
before = location(start, target);                               /* L167 */
if(before == NULL)                                              /* L168 */
printf("\n 无效输入。请重试。\n");               /* L169 */
else {                                                          /* L170 */
tmp = before->next->next;                                     /* L171 */
free(before->next);                                           /* L172 */
before->next = tmp;                                           /* L173 */
}                                                               /* L174 */
}                                                                /* L175 */
return(start);                                                   /* L176 */
}                                                                 /* L177 */
/* BL   */
node *location(node *start, char target[])                        /* L178 */
{                                                                 /* L179 */
int flag = 1;                                                    /* L180 */
if(strcmp(start->next->name, target) == 0)                       /* L181 */
return(start);                                                 /* L182 */
else if(start->next == NULL)                                     /* L183 */
return(NULL);                                                /* L184 */
else {                                                           /* L185 */
/* BL   */
do{                                                             /* L186 */
start = start->next;                                          /* L187 */
if(strcmp(start->next->name, target) == 0)                    /* L188 */
return(start);                                               /* L189 */
if(start->next == NULL){                                      /* L190 */
flag = 0;                                                    /* L191 */
printf("无效输入。请重试。\n");                /* L192 */
}                                                             /* L193 */
}while(flag);                                                   /* L194 */
/* BL   */
}                                                                /* L195 */
return(NULL);                                                    /* L196 */
}                                                                 /* L197 */
```



编译并执行此程序。以下是该程序的一次运行示例：

```
选择所需操作：
输入 1 创建新链表
输入 2 在链表中插入一个节点
输入 3 从链表中删除一个节点
输入 4 结束会话。
现在输入一个数字（1、2、3 或 4）：1
输入姓名：lina
是否继续输入姓名？(y/n)：y
输入姓名：mina
是否继续输入姓名？(y/n)：y
输入姓名：bina
是否继续输入姓名？(y/n)：y
输入姓名：tina
是否继续输入姓名？(y/n)：n
链表中所有成员的姓名：
lina
mina
bina
tina
选择所需操作：
输入 1 创建新链表
输入 2 在链表中插入一个节点
输入 3 从链表中删除一个节点
输入 4 结束会话。
现在输入一个数字（1、2、3 或 4）：2
输入要插入的姓名：sita
插入到哪个姓名之前？如果插入到最后，请输入 "last"：lina
链表中所有成员的姓名：
sita
lina
mina
bina
tina
选择所需操作：
输入 1 创建新链表
输入 2 在链表中插入一个节点
输入 3 从链表中删除一个节点
输入 4 结束会话。
现在输入一个数字（1、2、3 或 4）：2
输入要插入的姓名：gita
插入到哪个姓名之前？如果插入到最后，请输入 "last"：bina
链表中所有成员的姓名：
sita
lina
mina
gita
bina
tina
选择所需操作：
输入 1 创建新链表
输入 2 在链表中插入一个节点
输入 3 从链表中删除一个节点
输入 4 结束会话。
现在输入一个数字（1、2、3 或 4）：2
输入要插入的姓名：rita
插入到哪个姓名之前？如果插入到最后，请输入 "last"：last
链表中所有成员的姓名：
sita
lina
mina
gita
bina
tina
rita
选择所需操作：
输入 1 创建新链表
输入 2 在链表中插入一个节点
输入 3 从链表中删除一个节点
输入 4 结束会话。
现在输入一个数字（1、2、3 或 4）：3
输入要删除的姓名：sita
链表中所有成员的姓名：
lina
mina
gita
bina
tina
rita
选择所需操作：
输入 1 创建新链表
输入 2 在链表中插入一个节点
输入 3 从链表中删除一个节点
输入 4 结束会话。
现在输入一个数字（1、2、3 或 4）：3
输入要删除的姓名：rita
链表中所有成员的姓名：
lina
mina
gita
bina
tina
选择所需操作：
输入 1 创建新链表
输入 2 在链表中插入一个节点
输入 3 从链表中删除一个节点
输入 4 结束会话。
现在输入一个数字（1、2、3 或 4）：3
输入要删除的姓名：mina
链表中所有成员的姓名：
lina
gita
bina
tina
选择所需操作：
输入 1 创建新链表
输入 2 在链表中插入一个节点
输入 3 从链表中删除一个节点
输入 4 结束会话。
现在输入一个数字（1、2、3 或 4）：1
输入姓名：dick
是否继续输入姓名？(y/n)：y
输入姓名：tom
是否继续输入姓名？(y/n)：y
输入姓名：harry
是否继续输入姓名？(y/n)：n
链表中所有成员的姓名：
dick
tom
harry
选择所需操作：
输入 1 创建新链表
输入 2 在链表中插入一个节点
输入 3 从链表中删除一个节点
输入 4 结束会话。
现在输入一个数字（1、2、3 或 4）：3
输入要删除的姓名：tom
链表中所有成员的姓名：
dick
harry
选择所需操作：
输入 1 创建新链表
输入 2 在链表中插入一个节点
输入 3 从链表中删除一个节点
输入 4 结束会话。
现在输入一个数字（1、2、3 或 4）：3
输入要删除的姓名：dick
链表中所有成员的姓名：
harry
选择所需操作：
输入 1 创建新链表
输入 2 在链表中插入一个节点
输入 3 从链表中删除一个节点
输入 4 结束会话。
现在输入一个数字（1、2、3 或 4）：3
输入要删除的姓名：harry
链表为空！请选择选项 1。
选择所需操作：
输入 1 创建新链表
输入 2 在链表中插入一个节点
输入 3 从链表中删除一个节点
输入 4 结束会话。
现在输入一个数字（1、2、3 或 4）：4
会话结束。
```

### 工作原理

该程序由六个用户自定义函数组成。它们的工作方式如下：

*   `menu()`：此函数显示菜单。它不接受参数，并返回一个 `int` 值。定义在第 51 至 66 行。
*   `create()`：此函数创建一个链表。它期望接收指针 `start` 作为参数。不返回任何值。定义在第 67 至 87 行。
*   `display()`：此函数在屏幕上显示链表中的节点。定义在第 88 至 103 行。
*   `insert()`：此函数在链表中插入一个新节点。它期望接收指针 `start`（指向列表中第一个节点的指针）作为参数。成功插入后，它返回指针 `start`（如果插入是在列表的开头进行的，则 `start` 在插入后会被修改）。定义在第 104 至 148 行。第 116 至 128 行处理新节点要插入到末尾的情况。第 131 至 134 行处理新节点要插入到列表开头的情况。第 137 至 147 行处理新节点要插入到其他位置的情况。在最后一种情况（即插入到其他位置）中，会调用函数 `location()`，该函数返回一个指向目标节点前一个节点的指针。
*   `delete()`：此函数删除链表中的一个节点。定义在第 149 至 177 行。它期望接收指针 `start`（指向列表中第一个节点的指针）作为参数。成功删除后，它返回指针 `start`（如果删除的是列表中的第一个节点，则 `start` 在删除后会被修改）。第 156 至 165 行处理要删除列表中第一个节点的情况。在这种情况下，会出现两个子情况：(a) 当列表只包含一个节点时，以及 (b) 当列表包含两个或更多节点时。第 157 至 158 行处理第一个子情况，第 162 至 164 行处理第二个子情况。第 167 至 174 行处理要删除列表中非第一个节点的情况。在这段代码中，(a) 在第 167 行调用了函数 `location()`，(b) 第 168 至 169 行处理输入无效的情况，(c) 第 171 至 173 行处理成功删除非第一个节点的情况。
*   `location()`：此函数由函数 `insert()` 和 `delete()` 调用。它期望接收指针 `start`（指向列表中第一个节点的指针）和一个 `char` 字符串（包含节点的名称，例如 `lina`、`mina` 等）作为参数。它返回一个指向 `node` 的指针。定义在第 178 至 197 行。如果将第 `(n + 1)` 个节点的名称作为参数传递给此函数，则它将返回一个指向第 `n` 个节点的指针。例如，如果传递字符串 `"mina"` 作为参数，则它将返回一个指向节点 `lina` 的指针。第一个节点的名称永远不会作为参数传递给此函数。

## 7-7. 创建支持正向和反向遍历的线性链表

### 问题

你想要创建一个支持正向和反向遍历的链表。

### 解决方案

编写一个 C 程序，创建一个支持正向和反向遍历的链表，具体要求如下：

*   程序实现一个线性链表，并用合适的数据填充链表的节点。
*   程序包含两个函数，即 `showforward()` 和 `showbackward()`；这两个函数分别通过正向遍历和反向遍历在屏幕上显示节点中的数据。

#### 代码

以下是按照这些规范编写的 C 程序代码。在文本编辑器中输入以下 C 程序，并将其保存在文件夹 `C:\Code` 中，文件名为 `srs7.c`：



```
/* 该程序实现了一个支持正向和反向遍历的线性链表 */
/* BL */
#include                                                  /* L1 */
#include                                                 /* L2 */
/* BL */
struct members {                                                   /* L3 */
char name[20];                                                   /* L4 */
struct members *forward, *backward;                              /* L5 */
};                                                                 /* L6 */
/* BL */
typedef struct members node;                                       /* L7 */
/* BL */
void showforward(node *start);                                     /* L8 */
void showbackward(node *end);                                      /* L9 */
/* BL */
main()                                                             /* L10 */
{                                                                  /* L11 */
node m1, m2, m3, *start, *end;                                   /* L12 */
/* BL */
strcpy(m1.name, "lina");                                         /* L13 */
strcpy(m2.name, "mina");                                         /* L14 */
strcpy(m3.name, "bina");                                         /* L15 */
/* BL  */
start = &m1;                                                     /* L16 */
start->forward = &m2;                                            /* L17 */
start->forward->forward = &m3;                                   /* L18 */
start->forward->forward->forward = NULL;                         /* L19 */
/* BL  */
end = &m3;                                                       /* L20 */
end->backward = &m2;                                             /* L21 */
end->backward->backward = &m1;                                   /* L22 */
end->backward->backward->backward = NULL;                        /* L23 */
/* BL  */
printf("成员姓名（正向遍历）：\n");              /* L24 */
showforward(start);                                              /* L25 */
printf("\n 成员姓名（反向遍历）：\n");           /* L26 */
showbackward(end);                                               /* BL  */
return(0);                                                       /* L27 */
}                                                                  /* L28 */
/* BL  */
void showforward(node *start)                                      /* L29 */
{                                                                  /* L30 */
int flag = 1;                                                     /* L31 */
/* BL  */
do {                                                              /* L32 */
printf("%s\n", start->name);                                    /* L33 */
if(start->forward == NULL)                                      /* L34 */
flag = 0;                                                     /* L35 */
start = start->forward;                                         /* L36 */
} while (flag);                                                  /* L37 */
/* BL  */
return;                                                           /* L38 */
}                                                                  /* L39 */
/* BL  */
void showbackward(node *end)                                       /* L40 */
{                                                                  /* L41 */
int flag = 1;                                                     /* L42 */
/* BL  */
do {                                                              /* L43 */
printf("%s\n", end->name);                                      /* L44 */
if(end->backward == NULL)                                       /* L45 */
flag = 0;                                                     /* L46 */
end = end->backward;                                            /* L47 */
} while (flag);                                                  /* L48 */
/* BL  */
return;                                                           /* L49 */
}                                                                  /* L50 */
```

编译并执行该程序，屏幕上将显示以下文本：

```
成员姓名（正向遍历）：
lina
mina
bina
成员姓名（反向遍历）：
bina
mina
lina
```

### 工作原理

在该程序中，实现了一个支持正向和反向遍历的线性链表。图 7-9 展示了一个典型的支持正向和反向遍历的线性链表。

![A433744_1_En_7_Fig9_HTML.jpg](img/A433744_1_En_7_Fig9_HTML.jpg)

图 7-9.

支持正向和反向遍历的线性链表，程序 srs7

在该程序中，结构体 `member` 包含两个指向父类型的指针（见第 6 行）：`forward`（与前面程序中的 next 指针相同）和 `backward`。此外，程序中声明了两个指向 `node` 的指针，即 `start` 和 `end`。指针 `start` 与指针 `forward` 关联，指针 `end` 与指针 `backward` 关联。遍历链表中各元素的逻辑与前面程序相同。对于正向遍历，从指针 `start` 开始，借助每个元素中的指针 `forward` 向前移动。对于反向遍历，从指针 `end` 开始，借助每个元素中的指针 `backward` 向后移动。函数 `showforward()` 使用正向遍历显示成员姓名，函数 `showbackward()` 使用反向遍历显示成员姓名。虽然可以编写一个函数同时处理两种遍历方式，但为了保持简单，这里采用了两个独立的函数。



