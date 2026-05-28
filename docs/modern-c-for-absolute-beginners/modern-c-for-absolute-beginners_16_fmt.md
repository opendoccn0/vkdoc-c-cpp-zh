# 15. 结构体

结构体是一种拥有*成员*的类型。这些成员可以是其他类型的变量。

## 15.1 结构体简介

结构体声明的语法如下：

```
struct 结构体名
{
    类型名 成员名 _1;
    类型名 成员名 _2;
    // ...
};
```

结构体也是一种*类型*。这种类型的名称就是结构体的名称。结构体是变量的集合，是将变量分组并组织数据的绝佳方式。

让我们编写一个简单的示例，声明一个包含三个成员的结构体：

```
#include 
struct MyStruct
{
    char c;
    int x;
    double d;
};
int main(void)
{
    printf("已声明一个类型为 struct MyStruct 的结构体。\n");
}
```

*输出：*

```
已声明一个类型为 struct MyStruct 的结构体。
```

此示例声明了一个名为 `MyStruct` 的结构体。结构体名称 `MyStruct` 也被称为*标签*。该结构体有三个不同的成员。第一个成员的类型是 `char`，名为 `c`。其余两个成员是其他类型，我们给它们起了不同的名字：`x` 和 `d`。结构体声明以右花括号后的分号结束，如 `};` 所示。

现在，我们可以声明一个 `struct MyStruct` 类型的变量 `s`，方法是将变量名放在结构体的右花括号之后：

```
#include 
struct MyStruct
{
    char c;
    int x;
    double d;
} s;
int main(void)
{
    printf("已声明结构体类型 struct MyStruct。\n");
    printf("已声明 struct MyStruct 类型的变量 s。\n");
}
```

*输出：*

```
已声明结构体类型 struct MyStruct。
已声明 struct MyStruct 类型的变量 s。
```

或者在 `main` 函数内部编写 `struct MyStruct s;`：

```
#include 
struct MyStruct
{
    char c;
    int x;
    double d;
};
int main(void)
{
    printf("已声明结构体类型 struct MyStruct。\n");
    struct MyStruct s;
    printf("已声明 struct MyStruct 类型的变量 s。\n");
}
```

两个示例都声明了一个名为 `MyStruct` 的结构体以及一个该 `struct MyStruct` 类型的变量 `s`。我们说 `s` 是一个 `struct MyStruct` 类型的结构体。我们可以利用 `typedef` 声明来消除定义结构体类型时冗长的 `struct MyStruct` 写法：

```
#include 
typedef struct MyStruct MyStruct;
struct MyStruct
{
    char c;
    int x;
    double d;
};
int main(void)
{
    MyStruct s;
    printf("已声明 MyStruct 类型的变量 s。\n");
}
```

`typedef struct MyStruct MyStruct;` 语句为 `struct MyStruct` 类型创建了一个*别名*。这个别名现在简称为 `MyStruct`，因此我们在声明此类型的变量时可以省略 `struct` 部分。

为结构体类型创建别名的另一种方法是使用以下代码：

```
#include 
typedef struct
{
    char c;
    int x;
    double d;
} MyStruct;
int main(void)
{
    MyStruct s;
    printf("已声明 MyStruct 类型的变量 s。\n");
}
```

## 15.2 初始化

结构体可以通过提供包含逗号分隔值的初始化列表来*初始化*，例如 `{值 _1, 值 _2, 值 _n}`：

```
#include 
typedef struct
{
    char c;
    int x;
    double d;
} MyStruct;
int main(void)
{
    MyStruct s = {'a', 123, 456.789};
    printf("已初始化 MyStruct 类型的变量 s。\n");
    printf("成员 c 的值为 %c\n", s.c);
    printf("成员 x 的值为 %d\n", s.x);
    printf("成员 d 的值为 %f\n", s.d);
}
```

*输出：*

```
已初始化 MyStruct 类型的变量 s。
成员 c 的值为 a
成员 x 的值为 123
成员 d 的值为 456.789000
```

成员 `c` 被初始化为 `'a'`，成员 `x` 被初始化为 `123`，成员 `d` 被赋值为 `456.789`。成员按照它们声明的顺序进行初始化。

我们也可以使用所谓的*指定初始化器*来初始化结构体。这允许我们不仅按照成员声明的顺序，而且可以按照*任意顺序*来初始化结构体。我们使用 `{.成员名 _1 = 值 _1, .成员名 _2 = 值 _2, .成员名 _n = 值 _n}` 语法来指定成员名称及其对应的值。示例：

```
#include 
typedef struct
{
    char c;
    int x;
    double d;
} MyStruct;
int main(void)
{
    MyStruct s = {.x = 123, .c = 'a', .d = 456.789};
    printf("已初始化 MyStruct 类型的变量 s。\n");
    printf("成员 c 的值为 %c\n", s.c);
    printf("成员 x 的值为 %d\n", s.x);
    printf("成员 d 的值为 %f\n", s.d);
}
```

这里，我们先初始化了成员 `x`，然后是 `c`，最后是 `d`。我们使用*成员访问运算符* (`.`) 来打印各个成员的值。

以下变体也是有效的，它在同一语句中声明结构体并初始化变量：

```
#include 
struct MyStruct
{
    char c;
    int x;
    double d;
} s = {'c', 123, 456.789};
int main(void)
{
    printf("结构体已初始化。\n");
    printf("成员 c 的值为 %c\n", s.c);
    printf("成员 x 的值为 %d\n", s.x);
    printf("成员 d 的值为 %f\n", s.d);
}
```

## 15.3 成员访问运算符

要访问单个结构体成员，我们使用变量 `s` 的名称，后跟*成员访问运算符* `.`，再后跟相应成员的名称：

```
#include 
typedef struct
{
    char c;
    int x;
    double d;
} MyStruct;
int main(void)
{
    MyStruct s = {'a', 123, 456.789};
    printf("已初始化 MyStruct 类型的变量 s。\n");
    printf("成员 c 的值为 %c\n", s.c);
    printf("成员 x 的值为 %d\n", s.x);
    printf("成员 d 的值为 %f\n", s.d);
}
```

*输出：*

```
已初始化 MyStruct 类型的变量 s。
成员 c 的值为 a
成员 x 的值为 123
成员 d 的值为 456.789000
```

这里，我们通过使用 `变量名.成员名` 语法（如 `s.c`、`s.x` 和 `s.d`）来访问并打印各个成员。这个*成员访问运算符* `.` 也被称为*点运算符*。

要访问和更改各个成员的值，我们编写：

```
#include 
typedef struct
{
    char c;
    int x;
    double d;
} MyStruct;
int main(void)
{
    MyStruct s = {'a', 123, 456.789};
    printf("已初始化 MyStruct 类型的变量 s。\n");
    printf("正在更改成员值...\n");
    s.c = 'b';
    s.x = 456;
    s.d = 789.101;
    printf("成员 c 的值为 %c\n", s.c);
    printf("成员 x 的值为 %d\n", s.x);
    printf("成员 d 的值为 %f\n", s.d);
}
```

*输出：*

```
已初始化 MyStruct 类型的变量 s。
正在更改成员值...
成员 c 的值为 b
成员 x 的值为 456
成员 d 的值为 789.101000
```

在此示例中，我们使用成员访问运算符来访问、更改和打印各个成员的值。

## 15.4 复制结构体

我们可以将一个结构体类型的变量赋值（复制）给另一个相同类型的变量。赋值时，我们是在复制成员的值，赋值运算符 `=` 会复制成员的值：

## 15.4 结构体赋值

让我们从一个简单的结构体赋值示例开始。

```
#include <stdio.h>
typedef struct
{
    char c;
    int x;
    double d;
} MyStruct;
int main(void)
{
    MyStruct s1 = {'a', 123, 456.789};
    MyStruct s2;
    s2 = s1; /* 复制成员的值 */
    printf("已将 s1 的值复制到 s2。\n");
    printf("成员 s2.c 的值为 %c\n", s2.c);
    printf("成员 s2.x 的值为 %d\n", s2.x);
    printf("成员 s2.d 的值为 %f\n", s2.d);
}
```

*输出：*

```
已将 s1 的值复制到 s2。
成员 s2.c 的值为 a
成员 s2.x 的值为 123
成员 s2.d 的值为 456.789000
```

在此示例中，我们有两个 `MyStruct` 类型的变量，名为 `s1` 和 `s2`。我们用一些任意值初始化了 `s1`。然后，我们使用 `s2 = s1;` 语句将值从 `s1` 复制到 `s2`。我们也可以说我们将 `s1` 赋值给了 `s2`。会创建 `s1` 成员值的副本，然后将其赋值给 `s2` 的相应成员。现在，两个结构体变量具有相同的值。请记住，此时更改一个结构体的值不会影响另一个结构体的值，反之亦然。

## 15.5 结构体指针

我们也可以使用*结构体指针*。让我们看看如何创建一个指向结构体的指针，并将其赋值为一个现有结构体变量的地址：

```
#include <stdio.h>
struct MyStruct
{
    char c;
    int x;
    double d;
};
int main(void)
{
    struct MyStruct s = {'a', 123, 456.789};
    struct MyStruct *ps = &s;
    printf("成员 c 的值为 %c\n", (*ps).c);
    printf("成员 x 的值为 %d\n", (*ps).x);
    printf("成员 d 的值为 %f\n", (*ps).d);
}
```

*输出：*

```
成员 c 的值为 a
成员 x 的值为 123
成员 d 的值为 456.789000
```

这里，我们声明了一个简单的结构体。然后，在主程序中，我们初始化了一个该 `struct MyStruct` 类型的变量 `s`。接着，我们声明了一个变量 `ps`，它是一个指向该结构体类型的指针。我们用数据对象 `s` 的地址来初始化这个变量。要通过指针访问结构体成员，我们使用 `*` 符号对指针进行解引用。然后，我们使用成员访问运算符，后跟成员名称，如 `(*ps).c`，来访问并打印成员的值。`.` 运算符的优先级高于 `*` 运算符，因此我们必须使用括号来确保解引用操作在成员访问之前发生。

另一种通过指针访问结构体成员的方法是使用*箭头运算符* `->`。该运算符同时解引用指向结构体的指针并访问其成员。示例：

```
#include <stdio.h>
typedef struct
{
    char c;
    int x;
    double d;
} MyStruct;
int main(void)
{
    MyStruct s = {'a', 123, 456.789};
    MyStruct *ps = &s;
    printf("成员 c 的值为 %c\n", ps->c);
    printf("成员 x 的值为 %d\n", ps->x);
    printf("成员 d 的值为 %f\n", ps->d);
}
```

*输出：*

```
成员 c 的值为 a
成员 x 的值为 123
成员 d 的值为 456.789000
```

使用 `->` 运算符替代了同时使用解引用 `(*)` 和成员访问运算符 `(.)` 的需求，因为它同时完成了这两个操作。要访问单个成员，我们无需编写 `(*ps).c` 表达式，只需简单地写成 `ps->c` 即可。

## 15.6 自引用结构体

一个结构体可以包含一个指向其自身结构体类型的指针字段。这个字段不是结构体的实例，而是一个指向结构体类型的指针。示例：

```
struct MyStruct
{
    int x;
    struct MyStruct* next;
};
```

这个声明允许我们创建多个 `struct MyStruct` 类型的对象，用于表示一个*单向链表*。

要声明一个可以表示*双向链表*的结构体，我们需要两个指针字段，一个指向链表中的前一个元素，另一个指向链表中的下一个元素。示例：

```
struct MyStruct
{
    int x;
    struct MyStruct* previous;
    struct MyStruct* next;
};
```

类似地，要声明一个表示二叉树节点的结构体，我们可以这样写：

```
struct MyNode
{
    int x;
    struct MyNode* left;
    struct MyNode* right;
};
```

## 15.7 结构体作为函数参数

我们可以将结构体用作函数参数。函数参数是*按值*传递的，这意味着函数会创建参数的副本并继续使用该副本进行操作。原始参数不受函数影响。要按值传递结构体，我们这样写：

```
#include <stdio.h>
struct MyStruct
{
    char c;
    int x;
    double d;
};
void myfunction(struct MyStruct myparameter)
{
    printf("成员 c 的值为 %c\n", myparameter.c);
    printf("成员 x 的值为 %d\n", myparameter.x);
    printf("成员 d 的值为 %f\n", myparameter.d);
}
int main(void)
{
    struct MyStruct s = {'a', 123, 456.789};
    myfunction(s);
}
```

*输出：*

```
成员 c 的值为 a
成员 x 的值为 123
成员 d 的值为 456.789000
```

这个示例使用了一个接受结构体作为参数的函数。我们有一个名为 `myparameter` 的函数参数，其类型为 `struct MyStruct`。在主程序中，我们初始化了一个 `struct MyStruct` 类型的变量 `s`。然后，我们将这个变量作为参数传递给我们的 `myfunction` 函数，该函数会打印出其成员的值。

为了避免每次都输入冗长的 `struct MyStruct` 类型名称，我们可以使用 `typedef` 来创建一个别名并简化声明：

```
#include <stdio.h>
typedef struct
{
    char c;
    int x;
    double d;
} MyStruct;
void myfunction(MyStruct myparameter)
{
    printf("成员 c 的值为 %c\n", myparameter.c);
    printf("成员 x 的值为 %d\n", myparameter.x);
    printf("成员 d 的值为 %f\n", myparameter.d);
}
int main(void)
{
    MyStruct s = {'a', 123, 456.789};
    myfunction(s);
}
```

*输出：*

```
成员 c 的值为 a
成员 x 的值为 123
成员 d 的值为 456.789000
```

现在，我们无需在声明中键入完整的 `struct MyStruct` 类型名称，只需简单地使用 `MyStruct` 名称即可。

现在让我们创建一个返回结构体值的函数。函数参数代表结构体成员的值。示例：

```
#include <stdio.h>
struct MyStruct
{
    char c;
    int x;
    double d;
};
struct MyStruct createStruct(char cparam, int xparam, double dparam)
{
    struct MyStruct temps;
    temps.c = cparam;
    temps.x = xparam;
    temps.d = dparam;
    return temps;
}
int main(void)
{
    struct MyStruct s;
    s = createStruct('c', 123, 456.789);
    printf("成员 c 的值为 %c\n", s.c);
    printf("成员 x 的值为 %d\n", s.x);
    printf("成员 d 的值为 %f\n", s.d);
}
```

*输出：*

```
成员 c 的值为 c
成员 x 的值为 123
成员 d 的值为 456.789000
```

由于结构体是一种类型，我们可以拥有一个该（结构体）类型的函数。这里，我们创建了一个名为 `createStruct` 的函数，其类型为 `struct MyStruct`。该函数接受三个参数，这些参数将用于给三个结构体成员赋值。函数体声明了一个名为 `temps` 的临时变量，类型为 `struct MyStruct`。然后，我们将参数值赋给这个临时结构体变量，并通过 `return temps;` 语句将变量 `temps` 返回给调用者。在我们的主程序中，我们声明了一个 `struct MyStruct` 类型的变量 `s`，并将其赋值为函数调用返回的值。我们使用了任意值 `'c', 123, 456.789` 作为函数参数。

当结构体变得很大时，传递指向结构体的指针比传递结构体本身更好/更高效。示例：

```c
#include 
struct MyStruct
{
char c;
int x;
double d;
};
void printStruct(struct MyStruct *myparameter)
{
printf("成员 c 的值为 %c\n", myparameter->c);
printf("成员 x 的值为 %d\n", myparameter->x);
printf("成员 d 的值为 %f\n", myparameter->d);
}
int main(void)
{
struct MyStruct s = {'a', 123, 456.789};
printStruct(&s);
}
```

*输出：*

```
成员 c 的值为 a
成员 x 的值为 123
成员 d 的值为 456.789000
```

这里，我们定义了一个名为 `printStruct` 的函数，它接受一个指向结构体的指针作为参数。由于这个函数接受指针类型，我们使用现有变量 `&s` 的地址作为参数，而不是 `s` 本身。