# 22. 练习

## 22.1 结构体定义

编写一个程序，定义一个名为`Person`的简单结构体。该结构体包含`char*`、`int`和`double`字段。在`main`函数内部声明一个该结构体类型的变量，并为每个成员字段赋值。打印出这些值：
```c
#include <stdio.h>
struct Person
{
char *name;
int age;
double salary;
};
int main(void)
{
struct Person o;
o.name = "John Doe";
o.age = 35;
o.salary = 2500.00;
printf("Name: %s\n", o.name);
printf("Age: %d\n", o.age);
printf("Salary: %.2f\n", o.salary);
}
```
`输出：`
```
Name: John Doe
Age: 35
Salary: 2500.00
```

## 22.2 结构体 `typedef` 别名

编写一个程序，为结构体类型定义一个名为`TPerson`的`typedef`别名。该结构体包含`char*`、`int`和`double`字段。在`main`函数内部声明一个该结构体类型的变量，并为每个成员字段赋值。打印出这些值：
```c
#include <stdio.h>
typedef struct
{
char *name;
int age;
double salary;
} TPerson;
int main(void)
{
TPerson o;
o.name = "Sample Name";
o.age = 35;
o.salary = 2500.00;
printf("Name: %s\n", o.name);
printf("Age: %d\n", o.age);
printf("Salary: %.2f\n", o.salary);
}
```
`输出：`
```
Name: Sample Name
Age: 35
Salary: 2500.00
```

## 22.3 结构体初始化

编写一个程序，定义一个结构体。该结构体包含`char[]`、`int`和`double`字段。声明并初始化一个该结构体类型的变量。打印出这些值：
```c
#include <stdio.h>
typedef struct
{
char name[50];
int age;
double salary;
} TPerson;
int main(void)
{
TPerson o = {"John Doe", 25, 2500.00};
printf("Name: %s\n", o.name);
printf("Age: %d\n", o.age);
printf("Salary: %.2f\n", o.salary);
}
```
`输出：`
```
Name: John Doe
Age: 25
Salary: 2500.00
```

## 22.4 指向结构体的指针

编写一个程序，定义一个任意的结构体。在`main`程序中创建该结构体的一个实例。定义一个指向该结构体实例的指针变量。使用指针打印对象字段：
```c
#include <stdio.h>
typedef struct
{
char arr[50];
int x;
double d;
} TMyStruct;
int main(void)
{
TMyStruct o = {"Hello World from a struct!", 123, 456.789};
TMyStruct *p = &o;
printf("Array field: %s\n", p->arr);
printf("Integer field: %d\n", p->x);
printf("Double field: %f\n", p->d);
}
```
`输出：`
```
Array field: Hello World from a struct!
Integer field: 123
Double field: 456.789000
```

## 22.5 联合体

编写一个程序，使用`typedef`别名定义一个`union`类型。该`union`包含`char*`、`int`和`double`类型的字段。在`main`程序中创建该联合体的一个实例。修改并打印每个字段。确保只访问最后修改的字段：
```c
#include <stdio.h>
typedef union
{
char *arr;
int x;
double d;
} TMyUnion;
int main(void)
{
TMyUnion u;
u.arr = "Hello World from a union!";
printf("Union's array field: %s\n", u.arr);
u.x = 123;
printf("Union's integer field: %d\n", u.x);
u.d = 456.789;
printf("Union's double field: %f\n", u.d);
}
```
`输出：`
```
Union's array field: Hello World from a union!
Union's integer field: 123
Union's double field: 456.789000
```

## 22.6 常量与指针

编写一个程序，定义一个常量名称、一个常量指针和一个常量指向对象。这些值可以是任意的：
```c
#include <stdio.h>
int main(void)
{
// const name
const int x = 123;
// const pointer, can not use: p = "Something else";
char *const p = "Hello World";
int y = 456;
// const pointee, can not use: *p2 = 789;
const int *p2 = &y;
printf("Constant name: %d\n", x);
printf("Constant pointer: %p\n", (void *)p);
printf("Constant pointee: %d\n", *p2);
}
```
`输出：`
```
Constant name: 123
Constant pointer: 0x5570c62d0004
Constant pointee: 456
```

## 22.7 常量函数参数

编写一个程序，定义一个具有常量参数的函数。在`main`程序中调用该函数。函数参数类型和参数值可以是任意的：
```c
#include <stdio.h>
double myfunction(const int a, const double b)
{
return a / b;
}
int main(void)
{
int x = 123;
double y = 456.789;
double result = myfunction(x, y);
printf("The function call result is: %f\n", result);
}
```
`输出：`
```
The function call result is: 0.269271
```

## 22.8 枚举

编写一个程序，定义一个名为`MyEnum`的`enum`类型。该`enum`有三个枚举常量，代表任意颜色。创建一个该枚举类型的对象，并在`switch`语句中使用它。使用`switch`语句打印枚举对象的值：
```c
#include <stdio.h>
enum MyEnum
{
RED,
YELLOW,
GREEN
};
int main(void)
{
enum MyEnum myenum;
myenum = GREEN;
switch (myenum)
{
case RED:
printf("The color is red.\n");
break;
case YELLOW:
printf("The color is yellow.\n");
break;
case GREEN:
printf("The color is green.\n");
break;
default:
printf("None of the above.\n");
break;
}
}
```
`输出：`
```
The color is green.
```

## 22.9 函数指针

编写一个程序，定义两个函数。函数类型和参数类型可以是任意的。为这两个函数定义函数指针。使用函数指针调用函数：

```
#include <stdio.h>
void printmessage(const char *arg)
{
    printf("%s\n", arg);
}
double division(int a, double b)
{
    return a / b;
}
int main(void)
{
    void (*fp1)(const char *);
    double (*fp2)(int, double);
    fp1 = printmessage;
    fp2 = division;
    fp1("This is the function call through a function pointer.");
    double result = fp2(123, 456.789);
    printf("The result obtained through a function pointer is: %f\n", result);
}
```

*输出：*

```
This is the function call through a function pointer.
The result obtained through a function pointer is: 0.269271
```