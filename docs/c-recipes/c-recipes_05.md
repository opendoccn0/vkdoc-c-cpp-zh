# 5. 函数与结构体中的指针

在本章中，你将借助指针探索函数和结构体的能力。当然，你也可以在不使用指针的情况下使用函数和结构体。然而，使用指针后，执行相同任务所需的代码行数会更少。

## 5-1. 向函数传递引用参数

### 问题

你想通过向函数传递引用参数来设置成员的信用额度值。该信用额度由一个整数表示，并且可以从 `main()` 函数或用户自定义函数中设置。

### 解决方案

编写一个按引用传递参数的 C 程序，具体要求如下：

*   程序创建两个整型变量 `intCC1` 和 `intCC2` 来存储成员的信用额度，并为它们赋予预定值。程序还会在屏幕上显示这些值。
*   程序定义函数 `changeCreditCount()`，在该函数中，整型变量 `intCC1` 和 `intCC2`（代表信用额度）作为引用参数传递。除了 `main()` 函数外，`changeCreditCount()` 函数也可以设置信用额度的值。
*   程序从 `changeCreditCount()` 函数中更改信用额度的值。新的信用额度值会显示在屏幕上。当 `changeCreditCount()` 执行完毕，控制权返回 `main()` 函数时，程序再次显示信用额度的值，以验证在 `changeCreditCount()` 中设置的信用额度值保持不变。

#### 代码

以下是按照这些规范编写的 C 程序代码。在文本编辑器中输入以下 C 程序，并将其保存在文件夹 `C:\Code` 中，文件名为 `ref.c`：

```c
/* 在此程序中，参数通过引用传递以设置信用额度。 */
/* BL */
#include                                                  /* L1 */
/* BL */
void changeCreditCount(int *p1, int *p2);                          /* L2 */
/* BL */
main()                                                             /* L3 */
{                                                                  /* L4 */
int intCC1 = 15, intCC2 = 20;                                     /* L5 */
printf("计算机控制权在 main() 函数中\n");               /* L6 */
printf("intCC1 = %d 且 intCC2 = %d\n", intCC1, intCC2);          /* L7 */
changeCreditCount(&intCC1, &intCC2);                              /* L8 */
printf("计算机控制权已返回 main() 函数\n");          /* L9 */
printf("intCC1 = %d 且 intCC2 = %d\n", intCC1, intCC2);          /* L10 */
return(0);                                                        /* L11 */
}                                                                  /* L12 */
/* BL  */
void changeCreditCount(int *p1, int *p2)                           /* L13 */
{                                                                  /* L14 */
printf("计算机控制权在 changeCreditCount() 函数中\n"); /* L15 */
printf("*p1 和 *p2 的初始值：\n");                     /* L16 */
printf("*p1 = %d 且 *p2 = %d\n", *p1, *p2);                     /* L17 */
*p1 = *p1 * 4;                                                   /* L18 */
*p2 = *p2 * 4;                                                   /* L19 */
printf("现在 *p1 和 *p2 的值已更改\n");               /* L20 */
printf("*p1 = %d 且 *p2 = %d\n", *p1, *p2);                     /* L21 */
return;                                                          /* L22 */
}                                                                  /* L23 */
```

编译并执行此程序，屏幕上将显示以下文本行：

```
计算机控制权在 main() 函数中
intCC1 = 15 且 intCC2 = 20
计算机控制权在 changeCreditCount() 函数中
*p1 和 *p2 的初始值：
*p1 = 15 且 *p2 = 20
现在 *p1 和 *p2 的值已更改
*p1 = 60 且 *p2 = 80
计算机控制权已返回 main() 函数
intCC1 = 60 且 intCC2 = 80
```


### 工作原理

当您通过引用传递参数并更改被调用函数中参数的值时，调用函数中实参的值也会随之改变。您可以利用这一特性，从 `main()` 函数或用户自定义函数中设置信用额度的值。

当您通过引用传递参数时，实际上是将指针传递给了被调用函数。当您打算通过引用传递参数时，需要执行以下操作：

*   在函数调用中，为每个实参加上取地址运算符 `&`（如第 8 行所示）。
*   在函数原型（如第 2 行所示）和函数定义（如第 13 行所示）中，为每个形参加上间接运算符 `*`。

第 2 行包含了函数 `changeCreditCount()` 的原型。在第 2 行中，形参 `p1` 和 `p2` 前面都加上了间接运算符 `*`，如下所示：

```
void changeCreditCount(int *p1, int *p2);       /* L2，通过引用传递参数 */
```

从第 13 行到第 23 行的代码块包含了函数 `changeCreditCount()` 的定义。在 `main()` 函数内部，第 5 行声明了两个 `int` 类型的变量 `intCC1` 和 `intCC2`，并分别初始化为 15 和 20。在第 7 行，屏幕上显示了 `intCC1` 和 `intCC2` 的值。在第 8 行，调用了函数 `changeCreditCount()`。此处重现了第 8 行，以便您快速参考：

```
changeCreditCount(&intCC1, &intCC2);            /* L8，通过引用传递参数 */
```

在函数 `changeCreditCount()` 内部，数据存储在形参 `p1` 和 `p2` 中。由于实参是通过引用传递的，变量 `p1` 和 `p2` 实际上就是变量 `intCC1` 和 `intCC2` 的别名。

在第 17 行，屏幕上显示了 `p1` 和 `p2` 的值，这些值实际上就是 `intCC1` 和 `intCC2` 的当前值，而它们又分别是 15 和 20。在第 18 行和第 19 行，`p1` 和 `p2` 的值被更新为 60 和 80。在第 21 行，屏幕上显示了 `p1` 和 `p2` 更新后的值（即 60 和 80）。第 22 行是 `return` 语句。执行完第 22 行后，控制权返回到 `main()` 函数。接下来，执行 `main()` 函数中的第 9 行，执行完该行后，屏幕上会显示消息“计算机控制权已回到 `main()` 函数”。在第 10 行，屏幕上显示了 `intCC1` 和 `intCC2` 的值（现在为 60 和 80），然后程序执行完毕。请注意，由于函数 `changeCreditCount()` 中的变量 `p1` 和 `p2` 实际上就是 `main()` 中变量 `intCC1` 和 `intCC2` 的别名，因此当第 18 行和第 19 行更新 `p1` 和 `p2` 的值时，`main()` 中的 `intCC1` 和 `intCC2` 的值也会自动更新。

## 5-2\. 显示嵌套结构中存储的数据

### 问题

您希望访问嵌套结构中的成员和嵌入成员，然后在屏幕上显示这些结构中存储的数据。图 5-1 显示了结构中存储的数据，图 5-2 以图表形式展示了该结构。

![A433744_1_En_5_Fig2_HTML.jpg](img/A433744_1_En_5_Fig2_HTML.jpg)

图 5-2.

结构体 `biodata` 的图示表示，该结构体包含结构体 `joiningDate` 作为其成员。请注意，`joiningDate` 是 `struct date` 类型的一个结构体变量。

![A433744_1_En_5_Fig1_HTML.jpg](img/A433744_1_En_5_Fig1_HTML.jpg)

图 5-1.

显示五名特工个人数据的表格

#### 解决方案

编写一个 C 程序，该程序使用指向结构体的指针来访问嵌套结构中的成员和嵌入成员，然后在屏幕上显示这些结构中存储的数据，具体要求如下：

*   程序创建一个名为 `date` 的结构体来存储成员的入职日期。程序创建结构体 `biodata` 来存储成员的个人数据，并且结构体 `date` 也是结构体 `biodata` 的一个成员（参见图 5-1 和图 5-2）。为节省空间，仅使用图 5-1 中显示的前两条记录。
*   程序创建两个 `struct biodata` 类型的变量，并为其赋予合适的值。
*   程序使用指向结构体的指针来检索存储在结构体中的数据，并在屏幕上显示这些数据。

#### 代码

以下是按照这些规范编写的 C 程序代码。在文本编辑器中键入以下 C 程序，并将其保存在文件夹 `C:\Code` 中，文件名为 `stru1.c`：

```
/* 本程序使用指向结构体的指针来访问嵌套结构中的嵌入成员。 */
/* 然后将结构体中的数据在屏幕上显示出来。 */
/* BL */
#include                                                  /* L1 */
/* BL */
main()                                                             /* L2 */
{                                                                  /* L3 */
struct date {                                                     /* L4 */
int month;                                                      /* L5 */
int day;                                                        /* L6 */
int year;                                                       /* L7 */
};                                                                /* L8 */
struct biodata {                                                  /* L9 */
char name[15];                                                  /* L10 */
int rollno;                                                     /* L11 */
int age;                                                        /* L12 */
float weight;                                                   /* L13 */
struct date joiningDate;                                        /* L14 */
};                                                                /* L15 */
struct biodata *ptr1, sa1 = {"Dick", 1, 21, 70.6F, 10, 18, 2006};  /* L16 */
struct biodata *ptr2, sa2 = {"Robert", 2, 22, 75.8F, 8, 24, 2007}; /* L17 */
ptr1 = &sa1;                                                       /* L18 */
ptr2 = &sa2;                                                       /* L19 */
/* BL  */
printf("Biodata of Secret Agent # 1: \n");                         /* L20 */
printf("\tName: %s\n", (*ptr1).name);                              /* L21 */
printf("\tRoll Number: %d\n", (*ptr1).rollno);                     /* L22 */
printf("\tAge: %d years \n", (*ptr1).age);                         /* L23 */
printf("\tWeight: %.1f kg\n", (*ptr1).weight);                     /* L24 */
printf("\tJoining Date: %d/%d/%d\n\n", (*ptr1).joiningDate.month,  /* L25 */
(*ptr1).joiningDate.day, (*ptr1).joiningDate.year);        /* L26 */
/* BL  */
printf("Biodata of Secret Agent # 2: \n");                         /* L27 */
printf("\tName: %s\n", ptr2->name);                                /* L28 */
printf("\tRoll Number: %d\n", ptr2->rollno);                       /* L29 */
printf("\tAge: %d years \n", ptr2->age);                           /* L30 */
printf("\tWeight: %.1f kg\n", ptr2->weight);                       /* L31 */
printf("\tJoining Date: %d/%d/%d\n", ptr2->joiningDate.month,      /* L32 */
ptr2->joiningDate.day, ptr2->joiningDate.year);             /* L33 */
/* BL  */
return(0);                                                        /* L34 */
}                                                                  /* L35 */
```

编译并执行此程序，屏幕上将显示以下文本行：

```
Biodata of Secret Agent # 1:
Name: Dick
Roll Number: 1
Age: 21 years
Weight: 70.6 kg
Joining Date: 10/18/2006
Biodata of Secret Agent # 2:
Name: Robert
Roll Number: 2
Age: 22 years
Weight: 75.8 kg
Joining Date: 8/24/2007
```



### 工作原理

在第 4 至 8 行中，定义了结构体 `date`。在第 9 至 15 行中，定义了结构体 `biodata`。结构体 `date` 是结构体 `biodata` 的一个成员。在第 16 至 17 行中，声明了类型为 `biodata` 的变量 `sa1` 和 `sa2`，并用合适的值进行了初始化。在同一行（即第 16 至 17 行）中，还声明了指向结构体 `biodata` 的指针 `ptr1` 和 `ptr2`。在第 18 行中，指针 `ptr1` 被设置为指向变量 `sa1`。在第 19 行中，指针 `ptr2` 被设置为指向变量 `sa2`。

在跨越第 20 至 26 行的代码块中，屏幕上显示了分配给变量 `sa1`（即特工#1 的个人资料）的数据。第 21 行在屏幕上显示了特工#1 的姓名，此处将其复制出来供您快速参考：

```
printf("\tName: %s\n", (*ptr1).name);               /* L21 */
```

使用结构 `(*ptr1).name` 来检索存储在 `sa1` 中的字符串 `name`。在其余行（即第 22 至 26 行）中使用了类似的结构来检索存储在 `sa1` 中的数据。第 25 行和第 26 行代表一条语句，但由于它非常长，因此显示在两行中。在这条语句中，使用结构 `(*ptr1).joiningDate.month` 来检索月份，使用结构 `(*ptr1).joiningDate.day` 来检索日期，使用结构 `(*ptr1).joiningDate.year` 来检索特工#1 的出生年份。

在跨越第 27 至 33 行的代码块中，屏幕上显示了分配给变量 `sa2`（即特工#2 的个人资料）的数据。与前面的代码块相比，此代码块使用了不同的结构来检索存储在变量 `sa2` 中的数据。第 28 行在屏幕上显示了特工#2 的姓名，此处将其复制出来供您快速参考：

```
printf("\tName: %s\n", ptr2->name);                 /* L28 */
```

使用结构 `ptr2->name` 来检索存储在 `sa2` 中的字符串 `name`。在其余行（即第 29 至 33 行）中使用了类似的结构来检索存储在 `sa2` 中的数据。第 32 行和第 33 行代表一条语句，但由于它非常长，因此放在两行中。在这条语句中，使用结构 `ptr2->joiningDate.month` 来检索月份，使用结构 `ptr2->joiningDate.day` 来检索日期，使用结构 `ptr2->joiningDate.year` 来检索特工#2 的出生年份。

结构 `(*ptr).joiningDate.month` 和 `ptr->joiningDate.month` 可以在 `scanf()` 语句中使用，如下所示：

```
scanf("%d", &agent.joiningDate.month);
scanf("%d", &(*ptr).joiningDate.month);
scanf("%d", &ptr->joiningDate.month);
```

执行后，这些行中的任意一行都会从键盘接收一个整数值，并将其赋值给 `agent.joiningDate.month`。

结构 `(*ptr).joiningDate.month` 和 `ptr->joiningDate.month` 也可以在赋值语句中使用，如下所示：

```
agent.joiningDate.month = agent.joiningDate.month + 3;
(*ptr).joiningDate.month = (*ptr).joiningDate.month + 3;
ptr->joiningDate.month = ptr->joiningDate.month + 3;
```

执行后，这些行中的任意一行都会将 `agent.joiningDate.month` 的值增加 3。

现在，简单介绍一下点运算符和箭头运算符。

#### 点运算符

在以下代码中，您为 `sa1` 分配了合适的值：

```
strcpy(sa1.name, "Dick");                                          /* L1 */
sa1.rollno = 1;                                                    /* L2 */
sa1.age = 21;                                                      /* L3 */
sa1.weight = 70.6F;                                                /* L4 */
```

请注意，使用以下结构访问结构体的单个成员：

```
structureVariableName.memberName
```

将 `structureVariableName` 连接到 `memberName` 的点号（`.`）称为结构体成员运算符。此处给出的结构可以像普通变量一样在程序中使用。例如，请注意此处给出的行：

```
sa1.age = sa1.age + 1;                                             /* L5 */
sa1.weight = sa1.weight + 2.3;                                     /* L6 */
```

执行第 5 行后，`sa1.age` 的值增加 1（从 21 变为 22）。执行第 6 行后，`sa1.weight` 的值增加 2.3（从 70.6 变为 72.9）。



#### 箭头运算符

请注意下面给出的这段代码：

```
struct biodata {                                                   /* L1 */
char name[15];                                                   /* L2 */
int rollno;                                                      /* L3 */
int age;                                                         /* L4 */
float weight;                                                    /* L5 */
};                                                                 /* L6 */
struct biodata *ptr, agent = {"Dick", 1, 21, 70.6F};               /* L7 */
ptr = &agent;                                                      /* L8 */
printf("Biodata of secret agent:\n");                              /* LL */
printf("Name: %s\n", (*ptr).name);                                 /* L9 */
printf("Roll Number: %d\n", (*ptr).rollno);                        /* L10 */
printf("Age: %d years \n", (*ptr).age);                            /* L11 */
printf("Weight: %.1f kg\n\n", (*ptr).weight);                      /* L12 */
```

这段代码执行后，会在屏幕上显示以下文本行：

```
Biodata of secret agent:
Name: Dick
Roll Number: 1
Age: 21 years
Weight: 70.6 kg
```

在这段代码中，结构体 `biodata` 在第 1 至 6 行声明。在第 7 行，你声明了一个指向 `biodata` 结构体的指针 `ptr` 和一个 `struct biodata` 类型的变量 `agent`。在第 8 行，指针 `ptr` 被设置为指向变量 `agent`。在第 9 至 12 行，你在屏幕上显示该特工的个人信息。请注意如何使用指针 `ptr` 访问 `agent` 的成员。结构体 `*ptr` 可以替代变量 `agent` 使用。因此，以下几行代码是完全等效的：

```
printf("Name: %s\n", agent.name);
printf("Name: %s\n", (*ptr).name);
```

这两行代码中的任意一行执行后，都会在屏幕上显示以下文本行：

```
Name: Dick
```

另外，请注意在结构体 `(*ptr).name` 中，`*ptr` 周围的圆括号是必需的，因为结构体成员运算符 `.` 的优先级高于 `*`。结构体 `*ptr.name` 意味着 `*(ptr.name)`，这在这是非法的，因为 `name` 不是指针，因此不能被解引用。

指向结构体的指针使用非常频繁；因此，提供了一种称为箭头运算符的替代符号作为简写。这个箭头运算符就是 `->`。例如，下面给出的结构体：

```
ptr->name
```

……完全等效于以下任意一种结构体：

```
agent.name
(*ptr).name
```

这意味着以下几行代码是完全等效的：

```
printf("Name: %s\n", agent.name);
printf("Name: %s\n", (*ptr).name);
printf("Name: %s\n", ptr->name);
```

这三行代码中的任意一行执行后，都会在屏幕上显示以下文本行：

```
Name: Dick
```

同样，以下几行代码是完全等效的：

```
printf("Roll Number: %d\n", agent.rollno);
printf("Roll Number: %d\n", (*ptr).rollno);
printf("Roll Number: %d\n", ptr->rollno);
```

这三行代码中的任意一行执行后，都会在屏幕上显示以下文本行：

```
Roll Number: 1
```

同样，以下几行代码是完全等效的：

```
printf("Age: %d years \n", agent.age);
printf("Age: %d years \n", (*ptr).age);
printf("Age: %d years \n", ptr->age);
```

这三行代码中的任意一行执行后，都会在屏幕上显示以下文本行：

```
Age: 21 years
```

涉及指针的结构体也可以用在 `scanf()` 语句中。请注意下面给出的代码行：

```
scanf("%d", &agent.age);
scanf("%d", &(*ptr).age);
scanf("%d", &ptr->age);
```

这三行代码中的任意一行执行后，都会接受通过键盘输入的整数值，并将其赋值给 `agent.age`。

涉及指针的结构体也可以用在赋值语句中。请注意下面给出的代码行：

```
agent.age = agent.age + 5;
(*ptr).age = (*ptr).age + 5;
ptr->age = ptr->age + 5;
```

这三行代码中的任意一行执行后，都会将 `agent.age` 的值增加 5。

另外，请注意，可以在第 6 行声明指针 `ptr` 和变量 `agent`，并省略第 7 行。这意味着前面给出的第 1 至 7 行的代码段，可以用以下代码段替换：

```
struct biodata {                                                   /* L1 */
char name[15];                                                   /* L2 */
int rollno;                                                      /* L3 */
int age;                                                         /* L4 */
float weight;                                                    /* L5 */
} *ptr, agent = {"Dick", 1, 21, 70.6F};                            /* L6 */
```

## 5-3. 使用函数构建结构体

### 问题

你想使用一个函数来构建一个结构体。

### 解决方案

编写一个 C 程序，将结构体的各个成员传递给一个函数，以便该函数使用这些数据构建一个结构体并返回它，具体要求如下：

*   程序创建一个名为 `rectangle` 的结构体，该结构体包含两个 `int` 类型的成员 `height` 和 `width`。程序创建两个 `struct rectangle` 类型的变量 `rect1` 和 `rect2`。
*   程序创建一个函数 `makeIt()`，该函数接受成员 `height` 和 `width` 的值作为输入参数。程序调用函数 `makeIt()` 并将合适的 `height` 和 `width` 值作为输入参数传递给它。函数 `makeIt()` 使用这些输入参数构建并返回结构体 `rectangle`，然后将其赋值给变量 `rect1` 和 `rect2`。
*   然后将存储在 `rect1` 和 `rect2` 中的数据在屏幕上显示出来。



#### 代码

以下是按照这些规范编写的 C 程序代码。在文本编辑器中输入以下 C 程序，并将其保存到文件夹 `C:\Code` 中，文件名为 `stru2.c`：

```
/* 该程序使用一个函数，该函数接受结构体各个成员的值， */
/* 构建一个结构体，并将其返回。 */
/* BL */
#include                                                  /* L1 */
/* BL */
struct rectangle {                                                 /* L2 */
int height;                                                       /* L3 */
int width;                                                        /* L4 */
};                                                                 /* L5 */
/* BL */
struct rectangle makeIt(int height, int width);                    /* L6 */
/* BL */
main()                                                             /* L7 */
{                                                                  /* L8 */
struct rectangle rect1, rect2;                                    /* L9 */
rect1 = makeIt(20, 30);                                           /* L10 */
rect2 = makeIt(40, 80);                                           /* L11 */
/* BL  */
printf("Dimensions of rect1: \n");                                /* L12 */
printf("height: %d\n", rect1.height);                             /* L13 */
printf("width: %d\n\n", rect1.width);                             /* L14 */
/* BL */
printf("Dimensions of rect2: \n");                                /* L15 */
printf("height: %d\n", rect2.height);                             /* L16 */
printf("width: %d\n\n", rect2.width);                             /* L17 */
/* BL  */
return(0);                                                        /* L18 */
}                                                                  /* L19 */
/* BL  */
struct rectangle makeIt(int height, int width)                     /* L20 */
{                                                                  /* L21 */
struct rectangle myRectangle;                                    /* L22 */
myRectangle.height = height;                                     /* L23 */
myRectangle.width = width;                                       /* L24 */
return myRectangle;                                              /* L25 */
}                                                                  /* L26 */
```

编译并执行该程序，屏幕上将显示以下文本行：

```
Dimensions of rect1:
height: 20
width: 30
Dimensions of rect2:
height: 40
width: 80
```

### 工作原理

在跨越第 2 行到第 5 行的代码块中，定义了结构体 `rectangle`。它由两个 `int` 类型的成员组成，即 `height` 和 `width`。这两个成员的值作为参数传递给函数 `makeIt()`，该函数构建一个矩形，然后返回结构体 `rectangle`。跨越第 20 行到第 26 行的代码块定义了函数 `makeIt()`。函数 `makeIt()` 中的参数名称被选择为与结构体中的成员名称相同（即 `height` 和 `width`），以保持逻辑简单。

结构体 `rectangle` 的作用域被设置为外部（它在任何函数之外声明），以便可以从任何函数访问它。第 6 行由函数原型组成。在第 9 行中，声明了两个类型为 `struct rectangle` 的变量 `rect1` 和 `rect2`。

在第 10 行中，调用了函数 `makeIt()`，并提供了参数 20 和 30 作为参数 `height` 和 `width` 的值。函数 `makeIt()` 返回一个结构体 `rectangle`，其成员值已相应设置（即 `height` 为 20，`width` 为 30），并且这个返回的结构体被赋值给变量 `rect1`。

类似地，在第 11 行中，调用了函数 `makeIt()`，但使用了不同的参数（40 和 80）。`makeIt()` 返回的结构体随后被赋值给变量 `rect2`。

第 12 行到第 17 行显示了属于结构体 `rect1` 和 `rect2` 的成员的值。

## 5-4\. 通过将结构体传递给函数来修改其中的数据

### 问题

你想通过将结构体传递给函数来修改其中的数据。

### 解决方案

编写一个符合以下规范的 C 程序，该程序将一个结构体作为输入参数传递给一个函数，该函数重置此结构体中的数据并将其返回：

*   程序创建一个结构体 `rectangle`，该结构体又包含两个 `int` 类型的成员 `height` 和 `width`。程序还创建两个类型为 `struct rectangle` 的变量 `rect1` 和 `rect2`，并用合适的值初始化这些变量。屏幕上会显示存储在 `rect1` 和 `rect2` 中的数据。
*   程序创建一个名为 `doubleIt()` 的函数，该函数接受类型为 `struct rectangle` 的变量（即 `rect1` 或 `rect2`）作为输入参数，重置此变量的数据，然后返回此变量。使用这些返回的变量，重置变量 `rect1` 和 `rect2`。
*   存储在 `rect1` 和 `rect2` 中的重置数据将再次显示在屏幕上。



#### 代码

以下是按照这些规范编写的 C 程序代码。请在文本编辑器中输入以下 C 程序，并将其保存到文件夹 `C:\Code` 中，文件名为 `stru3.c`：

```
/* 该程序使用一个接受结构体作为输入参数的函数 */
/* 并在修改其中的数据后返回该结构体。 */
/* BL */
#include                                                  /* L1 */
/* BL */
struct rectangle {                                                 /* L2 */
int height;                                                       /* L3 */
int width;                                                        /* L4 */
};                                                                 /* L5 */
/* BL */
struct rectangle doubleIt(struct rectangle ourRect);               /* L6 */
/* BL */
main()                                                             /* L7 */
{                                                                  /* L8 */
struct rectangle rect1 = {10, 15}, rect2 = {25, 35};              /* L9 */
/* BL  */
printf("修改前 rect1 的尺寸：\n");                                 /* L10 */
printf("高度: %d\n", rect1.height);                                /* L11 */
printf("宽度: %d\n\n", rect1.width);                               /* L12 */
/* BL  */
rect1 = doubleIt(rect1);                                          /* L13 */
/* BL  */
printf("修改后 rect1 的尺寸：\n");                                 /* L14 */
printf("高度: %d\n", rect1.height);                                /* L15 */
printf("宽度: %d\n\n", rect1.width);                               /* L16 */
/* BL */
printf("修改前 rect2 的尺寸：\n");                                 /* L17 */
printf("高度: %d\n", rect2.height);                                /* L18 */
printf("宽度: %d\n\n", rect2.width);                               /* L19 */
/* BL  */
rect2 = doubleIt(rect2);                                          /* L20 */
/* BL  */
printf("修改后 rect2 的尺寸：\n");                                 /* L21 */
printf("高度: %d\n", rect2.height);                                /* L22 */
printf("宽度: %d\n\n", rect2.width);                               /* L23 */
/* BL  */
return(0);                                                        /* L24 */
}                                                                  /* L25 */
/* BL  */
struct rectangle doubleIt (struct rectangle ourRect)               /* L26 */
{                                                                  /* L27 */
ourRect.height = 2 * ourRect.height;                             /* L28 */
ourRect.width = 2 * ourRect.width;                               /* L29 */
return ourRect;                                                  /* L30 */
}                                                                  /* L31 */
```

编译并执行该程序，屏幕上将显示以下文本行：

```
修改前 rect1 的尺寸：
高度: 10
宽度: 15
修改后 rect1 的尺寸：
高度: 20
宽度: 30
修改前 rect2 的尺寸：
高度: 25
宽度: 35
修改后 rect2 的尺寸：
高度: 50
宽度: 70
```

### 工作原理

第 2 至 5 行定义了结构体 `rectangle`。结构体 `rectangle` 包含两个 `int` 类型的成员，即 `height` 和 `width`。第 6 行包含了函数 `doubleIt()` 的原型。

在第 9 行，声明了两个 `struct rectangle` 类型的变量 `rect1` 和 `rect2`，并用合适的值对其进行了初始化。第 10 至 12 行显示了存储在 `rect1` 中的数据。在第 13 行，调用了函数 `doubleIt()`。在此函数调用中，输入参数是 `rect1`，并且 `doubleIt()` 返回的值也被赋值给了 `rect1`。第 26 至 31 行定义了函数 `doubleIt()`。该函数接受一个 `struct rectangle` 类型的变量作为输入，将其成员的值加倍，并返回该变量修改后的值。第 14 至 16 行显示了修改后存储在 `rect1` 中的数据。

第 17 至 19 行显示了 `rect2` 成员的值。在第 20 行，调用了函数 `doubleIt()`。该函数的参数是 `rect2`，并且该函数返回的值被赋值给了 `rect2`。此函数仅将 `rect2` 成员的值加倍。第 21 至 23 行显示了经 `doubleIt()` 修改后 `rect2` 成员的值。

在此程序中，结构体 `rectangle` 是在任何函数外部声明的，因此其作用域是 `外部的`。任何函数都可以访问结构体 `rectangle`。

## 5-5. 通过向函数传递指向结构体的指针来修改结构体中的数据

### 问题

你想通过向函数传递指向结构体的指针来修改结构体中的数据。

### 解决方案

编写一个 C 程序，通过向函数传递指向结构体的指针来修改结构体中的数据，具体要求如下：

*   程序创建一个名为 `rectangle` 的结构体，该结构体包含两个 `int` 类型的成员，即 `height` 和 `width`。程序还创建两个 `struct rectangle` 类型的变量 `rect1` 和 `rect2`，并用合适的值初始化这些变量。屏幕上会显示存储在 `rect1` 和 `rect2` 中的数据。
*   程序创建一个名为 `doubleIt()` 的函数，该函数接受指向 `struct rectangle` 的指针（例如 `&rect1`）作为输入参数，并修改 `rect1` 中的数据。
*   修改后存储在 `rect1` 中的数据会再次显示在屏幕上。然后对 `rect2` 重复此过程。



#### 代码

以下是按照这些规范编写的 C 程序代码。请在文本编辑器中输入以下 C 程序，并将其保存到文件夹 `C:\Code` 中，文件名为 `stru4.c`：

```
/* 该程序使用一个接受指向结构体的指针作为输入参数的函数 */
/* 并修改该结构体中的数据。 */
/* BL */
#include                                                  /* L1 */
/* BL */
struct rectangle {                                                 /* L2 */
int height;                                                       /* L3 */
int width;                                                        /* L4 */
};                                                                 /* L5 */
/* BL */
void doubleIt(struct rectangle *ptr);                              /* L6 */
/* BL */
main()                                                             /* L7 */
{                                                                  /* L8 */
struct rectangle rect1 = {10, 15}, rect2 = {25, 35};              /* L9 */
/* BL  */
printf("修改前 rect1 的尺寸：\n");                                 /* L10 */
printf("高度: %d\n", rect1.height);                               /* L11 */
printf("宽度: %d\n\n", rect1.width);                              /* L12 */
/* BL  */
doubleIt(&rect1);                                                  /* L13 */
/* BL  */
printf("修改后 rect1 的尺寸：\n");                                 /* L14 */
printf("高度: %d\n", rect1.height);                               /* L15 */
printf("宽度: %d\n\n", rect1.width);                              /* L16 */
/* BL  */
printf("修改前 rect2 的尺寸：\n");                                 /* L17 */
printf("高度: %d\n", rect2.height);                               /* L18 */
printf("宽度: %d\n\n", rect2.width);                              /* L19 */
/* BL  */
doubleIt(&rect2);                                                  /* L20 */
/* BL  */
printf("修改后 rect2 的尺寸：\n");                                 /* L21 */
printf("高度: %d\n", rect2.height);                               /* L22 */
printf("宽度: %d\n\n", rect2.width);                              /* L23 */
/* BL  */
return(0);                                                        /* L24 */
}                                                                  /* L25 */
/* BL  */
void doubleIt (struct rectangle *ptr)                              /* L26 */
{                                                                  /* L27 */
ptr->height = 2 * ptr->height;                                   /* L28 */
ptr->width = 2 * ptr->width;                                     /* L29 */
return;                                                          /* L30 */
}                                                                  /* L31 */
```

编译并执行该程序，屏幕上将显示以下文本：

```
修改前 rect1 的尺寸：
高度: 10
宽度: 15
修改后 rect1 的尺寸：
高度: 20
宽度: 30
修改前 rect2 的尺寸：
高度: 25
宽度: 35
修改后 rect2 的尺寸：
高度: 50
宽度: 70
```

### 工作原理

第 2 至 5 行定义了结构体 `rectangle`。结构体 `rectangle` 包含两个 `int` 类型的成员，即 `height` 和 `width`。该结构体声明在任何函数之外，因此其作用域为 `external`。任何函数都可以访问结构体 `rectangle`。第 6 行包含了函数 `doubleIt()` 的原型。该函数接受一个指向 `struct rectangle` 的指针作为输入，然后将结构体成员（即 `height` 和 `width`）的值加倍。该函数不返回任何值，其返回类型为 `void`。

在第 9 行中，声明了两个 `struct rectangle` 类型的变量 `rect1` 和 `rect2`，并使用合适的初始值对其进行了初始化。第 10 至 12 行显示了 `rect1` 成员的值。在第 13 行中，调用了函数 `doubleIt()`。该函数的参数是 `&rect1`。该函数将 `rect1` 成员的值加倍。第 14 至 16 行显示了经过 `doubleIt()` 修改后 `rect1` 成员的值。

第 17 至 19 行显示了 `rect2` 成员的值。在第 20 行中，调用了函数 `doubleIt()`。该函数的参数是 `&rect2`。该函数将 `rect2` 成员的值加倍。第 21 至 23 行显示了经过 `doubleIt()` 修改后 `rect2` 成员的值。

第 26 至 31 行包含了函数 `doubleIt()` 的定义。

## 5-6\. 使用结构体数组存储和检索数据

### 问题

你想使用结构体数组来存储和检索数据。

### 解决方案

编写一个 C 程序，使用结构体数组存储和检索数据，具体要求如下：

*   程序声明一个名为 `biodata` 的结构体。程序创建一个名为 `agents` 的 `struct biodata` 类型数组。
*   程序以批量模式用合适的数据填充数组 `agents` 的元素。图 5-1 显示了存储在该数组中的数据。为节省篇幅，仅使用图 5-1 中所示的前两条记录。
*   程序在屏幕上显示填充到数组元素中的数据。



#### 代码

以下是按照这些规范编写的 C 程序代码。在文本编辑器中输入以下 C 程序，并将其保存在文件夹 `C:\Code` 中，文件名为 `stru5.c`：

```
/* 本程序使用了结构体数组。 */
/* BL */
#include                                                  /* L1 */
/* BL */
main()                                                             /* L2 */
{                                                                  /* L3 */
struct biodata {                                                 /* L4 */
char name[15];                                                 /* L5 */
int rollno;                                                    /* L6 */
int age;                                                       /* L7 */
float weight;                                                  /* L8 */
} ;                                                              /* L9 */
/* BL */
struct biodata agents[2];                                        /* L10 */
/* Bl  */
strcpy(agents[0].name, "Dick");                                  /* L11 */
agents[0].rollno = 1;                                            /* L12 */
agents[0].age = 21;                                              /* L13 */
agents[0].weight = 70.6F;                                        /* L14 */
/* BL  */
strcpy(agents[1].name, "Robert");                                /* L15 */
agents[1].rollno = 2;                                            /* L16 */
agents[1].age = 22;                                              /* L17 */
agents[1].weight = 75.8F;                                        /* L18 */
/* BL  */
printf("Biodata of Secret Agent # 1: \n");                       /* L19 */
printf("\tName: %s\n", agents[0].name);                          /* L20 */
printf("\tRoll Number: %d\n", agents[0].rollno);                 /* L21 */
printf("\tAge: %d years \n", agents[0].age);                     /* L22 */
printf("\tWeight: %.1f kg\n\n", agents[0].weight);               /* L23 */
/* BL  */
printf("Biodata of Secret Agent # 2: \n");                       /* L24 */
printf("\tName: %s\n", agents[1].name);                          /* L25 */
printf("\tRoll Number: %d\n", agents[1].rollno);                 /* L26 */
printf("\tAge: %d years \n", agents[1].age);                     /* L27 */
printf("\tWeight: %.1f kg\n", agents[1].weight);                 /* L28 */
/* BL  */
return(0);                                                       /* L29 */
}                                                                  /* L30 */
```

编译并执行此程序，屏幕上将显示以下文本行：

```
Biodata of Secret Agent # 1:
Name: Dick
Roll Number: 1
Age: 21 years
Weight: 70.6 kg
Biodata of Secret Agent # 2:
Name: Robert
Roll Number: 2
Age: 22 years
Weight: 75.8 kg
```

### 工作原理

在第 4 至 9 行，创建了结构体 `biodata`。在第 10 行，创建了一个名为 `agents` 的结构体数组，其类型为 `struct biodata`。该数组仅包含两个元素：`agents[0]` 和 `agents[1]`。

*   `agents[0]` 用于存储图 5-1 中显示的第一条记录。
*   `agents[1]` 用于存储图 5-1 中显示的第二条记录。

在第 11 至 14 行，数组的第一个元素 `agents[0]` 被填充了数据。在第 15 至 18 行，数组的第二个元素 `agents[1]` 被填充了数据。

访问数组元素中的单个结构体成员时，使用如下所示的结构：

```
arrayElementName.memberName
```

这里，点号 (`.`) 是结构体成员运算符。例如，第一个数组元素 `agents[0]` 中的成员 `age` 可以通过以下结构访问：

```
agents[0].age
```

在第 19 至 23 行，填充到 `agents[0]` 中的数据被显示在屏幕上。在第 24 至 28 行，填充到 `agents[1]` 中的数据被显示在屏幕上。

在这个程序中，你为数组元素的各个成员赋值。你能初始化数组元素吗？当然可以！你可以这样做。请注意下面这段代码：

```
struct biodata {                                                   /* L1 */
char name[15];                                                   /* L2 */
int rollno;                                                      /* L3 */
int age;                                                         /* L4 */
float weight;                                                    /* L5 */
} ;                                                                /* L6 */
/* BL */
struct biodata agents[2] =                                         /* L7 */
{                                  /* L8 */
{"Dick", 1, 21, 70.6F},        /* L9 */
{"Robert", 2, 22, 75.8F}       /* L10 */
};                                 /* L11 */
```

在这段代码中，你声明了一个名为 `agents` 的数组，它包含两个元素，并使用图 5-1 中前两条记录的数据作为初始值来初始化这些元素。将程序 `stru6` 中的第 10 至 18 行替换为上面这段代码中的第 7 至 11 行，程序同样可以正常运行。

## 5-7\. 在交互模式下使用结构体数组存储和检索数据

### 问题

你希望在交互模式下使用结构体数组来存储和检索数据。

### 解决方案

编写一个 C 程序，使用结构体数组存储和检索数据，具体要求如下：

*   程序声明一个名为 `biodata` 的结构体。程序创建一个名为 `agents` 的数组，其类型为 `struct biodata`。
*   程序在交互模式下用合适的数据填充数组 `agents` 的元素。图 5-1 显示了要存储在该数组中的数据。
*   程序在屏幕上显示填充到数组元素中的数据。



#### 代码

以下是按照这些规范编写的 C 程序代码。在文本编辑器中输入以下 C 程序，并将其保存在文件夹 `C:\Code` 中，文件名为 `stru6.c`：

```
/* 一个使用结构体数组的交互式程序。 */
/* BL */
#include                                                  /* L1 */
/* BL */
main()                                                             /* L2 */
{                                                                  /* L3 */
int i;                                                           /* L4 */
struct biodata {                                                 /* L5 */
char name[15];                                                 /* L6 */
int rollno;                                                    /* L7 */
int age;                                                       /* L8 */
float weight;                                                  /* L9 */
} ;                                                              /* L10 */
/* BL  */
struct biodata agents[5];                                         /* L11 */
/* BL  */
for(i = 0; i < 5; i++) {                                          /* L12 */
printf("\n 请输入特工 #%d 的生物数据：\n", i+1);                  /* L13 */
printf("姓名：");                                                /* L14 */
scanf("%s", &agents[i].name);                                   /* L15 */
printf("编号：");                                               /* L16 */
scanf("%d", &agents[i].rollno);                                 /* L17 */
printf("年龄：");                                               /* L18 */
scanf("%d", &agents[i].age);                                    /* L19 */
printf("体重：");                                               /* L20 */
scanf("%f", &agents[i].weight);                                 /* L21 */
}                                                                 /* L22 */
/* BL  */
printf("\n 您输入的数据现在将");                                   /* L23 */
printf("显示在屏幕上。\n\n");                                     /* L24 */
for(i = 0; i < 5; i++) {                                          /* L25 */
printf("特工 #%d 的生物数据：\n", i+1);                          /* L26 */
printf("\t 姓名：%s\n", agents[i].name);                          /* L27 */
printf("\t 编号：%d\n", agents[i].rollno);                       /* L28 */
printf("\t 年龄：%d 岁\n", agents[i].age);                       /* L29 */
printf("\t 体重：%.1f 公斤\n\n", agents[i].weight);              /* L30 */
}                                                                 /* L31 */
/* BL  */
return(0);                                                       /* L32 */
}                                                                  /* L33 */
/* BL  */
linkfloat()                                                        /* L34 */
{                                                                  /* L35 */
float number = 10, *pointer;                                     /* L36 */
pointer = &number;                                               /* L37 */
number = *pointer;                                               /* L38 */
return(0);                                                       /* L39 */
}                                                                  /* L40 */
```

编译并执行此程序。该程序的一次运行结果如下：

```
请输入特工 #1 的生物数据：
姓名：Dick
编号：1
年龄：21
体重：70.6
请输入特工 #2 的生物数据：
姓名：Robert
编号：2
年龄：22
体重：75.8
请输入特工 #3 的生物数据：
姓名：Steve
编号：3
年龄：20
体重：53.7
请输入特工 #4 的生物数据：
姓名：Richard
编号：4
年龄：19
体重：83.1
请输入特工 #5 的生物数据：
姓名：Albert
编号：5
年龄：18
体重：62.3
您输入的数据现在将显示在屏幕上。
特工 #1 的生物数据：
姓名：Dick
编号：1
年龄：21 岁
体重：70.6 公斤
特工 #2 的生物数据：
姓名：Robert
编号：2
年龄：22 岁
体重：75.8 公斤
特工 #3 的生物数据：
姓名：Steve
编号：3
年龄：20 岁
体重：53.7 公斤
特工 #4 的生物数据：
姓名：Richard
编号：4
年龄：19 岁
体重：83.1 公斤
特工 #5 的生物数据：
姓名：Albert
编号：5
年龄：18 岁
体重：62.3 公斤
```

### 工作原理

在第 5 到 10 行，创建了结构体 `biodata`。在第 11 行，创建了一个名为 `agents` 的数组，其类型为 `struct biodata`。第 12 到 22 行包含一个 `for` 循环，该循环执行五次迭代，并通过键盘接受用户输入的数据以填充数组。用户从图 5-1 中输入五位特工的数据。在单次迭代中，接受一位特工的数据并填充到数组的对应元素中。

在第 23 到 31 行，存储在数组 `agents` 中的五位特工的数据被显示在屏幕上。第 25 到 31 行包含一个 `for` 循环，该循环执行五次迭代，并显示存储在数组 `agents` 中的五位特工的数据。在单次迭代中，一位特工的数据被显示在屏幕上。

请注意使用结构体数组而非单个变量的好处。现在你可以使用一个 `for` 循环来处理输入和输出。

另外，请注意，与之前仅处理两位特工生物数据的程序相比，这个程序虽然处理了五位特工的生物数据，但代码更简短。

第 34 到 40 行包含的代码是函数 `linkfloat()` 的定义。如果你不包含此函数，程序在运行时会崩溃，并在屏幕上显示以下消息：“浮点格式未链接。程序异常终止。”当 `scanf()` 函数即将接受第一个成员的 `weight` 浮点数值时，程序会崩溃。为防止此程序异常终止，你需要在程序中的某处包含此函数，最好放在程序末尾。无需调用此函数。

## 5-8\. 使用函数指针调用函数

### 问题

你想使用函数指针（pointer-to-function）来调用一个函数。

### 解决方案

编写一个 C 程序，使用函数指针调用函数，具体要求如下：

*   程序声明函数指针 `ptrFunc`。
*   程序声明两个函数 `sum()` 和 `add()`。这些函数执行数字的加法运算。这些函数的返回类型为 `int`。
*   程序使用函数指针 `ptrFunc` 调用函数 `sum()` 和 `add()`。



#### 代码

以下是按照这些规范编写的 C 程序代码。在文本编辑器中输入以下 C 程序，并将其保存到文件夹 `C:\Code` 中，文件名为 `point19.c`：

```
/* This program uses a pointer-to-function to invoke functions.  */
/* BL */
#include                                                  /* L1 */
/* BL */
int sum (double n1, double n2);                                    /* L2 */
int add(int m1, int m2);                                           /* L3 */
/* BL */
main()                                                             /* L4 */
{                                                                  /* L5 */
int r;                                                           /* L6 */
int (*ptrFunc)();                                                /* L7 */
/* BL */
ptrFunc = sum;                                                   /* L8 */
r = (*ptrFunc)(2.3, 4.5);                                        /* L9 */
printf("(int)(2.3 + 4.5) = %d\n", r);                            /* L10 */
/* BL  */
ptrFunc = add;                                                   /* L11 */
r = (*ptrFunc)(10, 15);                                          /* L12 */
printf("10 + 15 = %d\n", r);                                     /* L13 */
/* BL  */
return(0);                                                       /* L14 */
}                                                                  /* L15 */
/* BL */
int sum(double j1, double j2)                                      /* L16 */
{                                                                  /* L17 */
int result;                                                       /* L18 */
result = (int)(j1 + j2);                                          /* L19 */
return(result);                                                   /* L20 */
}                                                                  /* L21 */
/* BL  */
int add(int k1, int k2)                                            /* L22 */
{                                                                  /* L23 */
return(k1 + k2);                                                  /* L24 */
}                                                                  /* L25 */
```

编译并执行此程序，屏幕上将显示以下文本行：

```
(int) (2.3 + 4.5) = 6
10 + 15 = 25
```

### 工作原理

在第 2 行，声明了函数 `sum()` 的原型。`sum()` 的返回类型是 `int`，它有两个 `double` 类型的参数。在第 3 行，声明了函数 `add()` 的原型。`add()` 的返回类型是 `int`，它有两个 `int` 类型的参数。在第 6 行，声明了一个 `int` 类型的变量 `r`，用于临时存储函数 `sum()` 和 `add()` 返回的值。在第 7 行，声明了一个函数指针 `ptrFunc`（该函数的返回类型必须是 `int`）。

在第 8 行，指针 `ptrFunc` 被设置为指向函数 `sum()`。在第 9 行，通过指针 `ptrFunc` 调用函数 `sum()`，并向函数 `sum()` 传递了两个 `double` 类型的参数（2.3 和 4.5）。同时，`sum()` 返回的值被赋给变量 `r`。在第 10 行，变量 `r` 的值被显示在屏幕上。

在第 11 行，指针 `ptrFunc` 被设置为指向函数 `add()`。在第 12 行，通过指针 `ptrFunc` 调用函数 `add()`，并向函数 `add()` 传递了两个 `int` 类型的参数（10 和 15）。同时，`add()` 返回的值被赋给变量 `r`。在第 13 行，变量 `r` 的值被显示在屏幕上。

第 16 行到第 21 行是函数 `sum()` 的定义。在这个函数中，两个 `double` 类型的参数相加，对结果执行强制类型转换操作以将其类型更改为 `int`，然后返回结果。

第 22 行到第 25 行是函数 `add()` 的定义。在这个函数中，两个 `int` 类型的参数相加，然后返回结果。

如果你觉得这个程序的逻辑难以理解，那么可以考虑另一个更容易理解的程序 `point20`。

首先，请注意以下通用语法：

1.  声明一个函数指针
2.  将该指针设置为指向一个函数
3.  使用该指针调用那个函数

以下是通用语法：

```
returnType functionName (parameterList);                           /* L1 */
returnType (*pointerToFunction)();                                 /* L2 */
pointerToFunction = functionName;                                  /* L3 */
(*pointerToFunction)(argumentList);                                /* L4 */
pointerToFunction(argumentList);                                   /* L5 */
```

在这段代码中，第 1 行是函数 `functionName()` 的原型，第 2 行是名为 `pointerToFunction` 的函数指针的声明。通常，第 1 行放在 `main()` 函数外部，而第 2 行到第 4 行放在 `main()` 函数内部。请注意，第 1 行和第 2 行中提到的 `returnType` 必须相同。第 1 行和第 2 行中显示的括号是必需的，不能省略。在第 3 行，`functionName` 的地址被赋给 `pointerToFunction`。在第 4 行，使用指针 `pointerToFunction` 调用函数 `functionName()`。在第 5 行，同样使用指针 `pointerToFunction` 调用函数 `functionName()`。但第 4 行给出的语法是标准的，并且更受推荐。

在文本编辑器中输入以下 C 程序，并将其保存到文件夹 `C:\Code` 中，文件名为 `point20.c`：

```
/* This program uses a pointer-to-function to invoke a function.  */
/* BL */
#include                                                  /* L1 */
/* BL */
void welcome(void);                                                /* L2 */
/* BL */
main()                                                             /* L3 */
{                                                                  /* L4 */
void (*ptrFunc)();                                               /* L5 */
ptrFunc = welcome;                                               /* L6 */
(*ptrFunc)();                                                    /* L7 */
return(0);                                                       /* L8 */
}                                                                  /* L9 */
/* BL */
void welcome(void)                                                 /* L10 */
{                                                                  /* L11 */
printf("Welcome boys and girls.\n");                              /* L12 */
return;                                                           /* L13 */
}                                                                  /* L14 */
```

编译并执行此程序，屏幕上将显示以下文本行：

```
Welcome boys and girls.
```

在这个程序中，第 2 行声明了函数 `welcome()` 的原型。`welcome()` 的返回类型是 `void`。在第 5 行，声明了一个名为 `ptrFunc` 的函数指针。请注意第 5 行中的 `void` 关键字，它表明该指针只能指向返回类型为 `void` 的函数。在第 6 行，指针 `ptrFunc` 被设置为指向函数 `welcome()`。

注意

第 6 行利用了以下事实：函数名的值实际上就是存储在内存中的函数定义的地址。

在第 7 行，使用指针 `ptrFunc` 调用（即调用）函数 `welcome()`。请注意，`ptrFunc` 是一个指针，而 `*ptrFunc` 是一个函数。

## 5-9\. 实现一个基于文本的菜单系统

### 问题

你想使用函数指针实现一个基于文本的菜单系统。



### 解决方案

编写一个 C 程序，使用函数指针实现一个基于文本的菜单系统，具体要求如下：

*   程序声明一个名为`funcPtr`的函数指针数组。在本程序中，需要实现“编辑菜单”，它包含四个菜单项：剪切、复制、粘贴和删除。
*   程序声明四个函数：`cut()`、`copy()`、`paste()`和`delete()`。当用户激活相应的菜单项时，将调用这些函数。

#### 代码

以下是按照这些规范编写的 C 程序代码。在文本编辑器中输入以下 C 程序，并将其以文件名`point21.c`保存在文件夹`C:\Code`中：

```
/* 本程序使用函数指针实现基于文本的菜单系统。 */
/* BL */
#include                                                  /* L1 */
/* BL */
void cut (int intCut);                                             /* L2 */
void copy (int intCopy);                                           /* L3 */
void paste (int intPaste);                                         /* L4 */
void delete (int intDelete) ;                                      /* L5 */
/* BL */
main()                                                             /* L6 */
{                                                                  /* L7 */
void (*funcPtr[4])(int) = {cut, copy, paste, delete};            /* L8 */
int intChoice;                                                   /* L9 */
printf("\n 编辑菜单：请输入您的选择 (0, 1, 2 或 3)。\n");    /* L10 */
printf("请不要输入除 0, 1, 2 或 3 之外的任何其他数字，以避免\n");                                    /* L11 */
printf("程序异常终止。\n");              /* L12 */
printf("输入 0 激活菜单项-剪切。\n");                  /* L13 */
printf("输入 1 激活菜单项-复制。\n");                 /* L14 */
printf("输入 2 激活菜单项-粘贴。\n");                /* L15 */
printf("输入 3 激活菜单项-删除。\n");               /* L16 */
scanf("%d", &intChoice);                                         /* L17 */
(*funcPtr[intChoice])(intChoice);                                /* L18 */
printf("谢谢。\n");                                          /* L19 */
return(0);                                                       /* L20 */
}                                                                  /* L21 */
/* BL  */
void cut (int intCut)                                              /* L22 */
{                                                                  /* L23 */
printf("您输入了 %d。\n", intCut);                             /* L24 */
printf("菜单项-剪切已激活。\n");                         /* L25 */
}                                                                  /* L26 */
/* BL  */
void copy (int intCopy)                                            /* L27 */
{                                                                  /* L28 */
printf("您输入了 %d。\n", intCopy);                            /* L29 */
printf("菜单项-复制已激活。\n");                        /* L30 */
}                                                                  /* L31 */
/* BL  */
void paste (int intPaste)                                          /* L32 */
{                                                                  /* L33 */
printf("您输入了 %d。\n", intPaste);                           /* L34 */
printf("菜单项-粘贴已激活。\n");                       /* L35 */
}                                                                  /* L36 */
/* BL  */
void delete (int intDelete)                                        /* L37 */
{                                                                  /* L38 */
printf("您输入了 %d。\n", intDelete);                          /* L39 */
printf("菜单项-删除已激活。\n");                      /* L40 */
}                                                                  /* L41 */
```

编译并执行此程序。该程序的一次运行示例如下：

```
编辑菜单：请输入您的选择 (0, 1, 2 或 3)。
请不要输入除 0, 1, 2 或 3 之外的任何其他数字，以避免
程序异常终止。
输入 0 激活菜单项-剪切。
输入 1 激活菜单项-复制。
输入 2 激活菜单项-粘贴。
输入 3 激活菜单项-删除。

您输入了 2。
菜单项-粘贴已激活。
谢谢。
```

### 工作原理

在第 2 至 5 行，声明了函数`cut()`、`copy()`、`paste()`和`delete()`的原型。在第 8 行，声明并初始化了一个名为`funcPtr`的指针数组，该数组包含四个元素。数组`funcPtr`中的指针被依次指向函数`cut()`、`copy()`、`paste()`和`delete()`（即，指针`funcPtr[0]`指向函数`cut()`，以此类推）。在第 10 至 16 行，提示用户输入一个 0 到 3 之间的整数，以激活“编辑菜单”中相应的菜单项。用户输入的选择存储在`int`变量`intChoice`中。在第 18 行，使用数组`funcPtr`中相应的指针调用对应的函数。第 22 至 26 行包含了函数`cut()`的定义。第 27 至 31 行包含了函数`copy()`的定义。第 32 至 36 行包含了函数`paste()`的定义。第 37 至 41 行包含了函数`delete()`的定义。

