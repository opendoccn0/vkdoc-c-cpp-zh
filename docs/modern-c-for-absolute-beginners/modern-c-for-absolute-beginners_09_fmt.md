# 8. 练习

## 8.1 算术运算

编写一个程序，初始化两个`int`数字。声明第三个`int`变量，表示前两个整数的和。打印结果：

```c
#include <stdio.h>
int main(void)
{
    int x = 123;
    int y = 456;
    int z = x + y;
    printf("The result is: %d\n", z);
}
```

*输出：*

```
The result is: 579
```

## 8.2 整数除法

编写一个执行整数除法的程序：

```c
#include <stdio.h>
int main(void)
{
    int x = 9;
    int y = 2;
    int z = x / y;
    printf("The result is: %d\n", z);
}
```

*输出：*

```
The result is: 4
```

## 8.3 浮点除法与类型转换

编写一个程序，使用整数操作数执行浮点除法。将其中一个操作数转换为`double`类型以获得浮点结果：

```c
#include <stdio.h>
int main(void)
{
    int x = 9;
    int y = 2;
    double z = (double)x / y;
    printf("The result is: %.3f\n", z);
}
```

*输出：*

```
The result is: 4.500
```

## 8.4 相等运算符

编写一个程序，检查两个整数变量是否具有相同的值。

```c
#include <stdio.h>
int main(void)
{
    int x = 10;
    int y = 20;
    if (x == y)
    {
        printf("The values are equal.\n");
    }
    else
    {
        printf("The values are not equal.\n");
    }
}
```

*输出：*

```
The values are not equal.
```

## 8.5 关系运算符和逻辑运算符

编写一个程序，检查一个整数变量是否大于 50 且小于 100。

```c
#include <stdio.h>
int main(void)
{
    int x = 75;
    if (x > 50 && x < 100)
    {
        printf("The value is greater than 50 and less than 100.\n");
    }
    else
    {
        printf("The value is not within the (50..100) range.\n");
    }
}
```

*输出：*

```
The value is greater than 50 and less than 100.
```

## 8.6 `switch` 语句

编写一个程序，定义一个值为 2 的简单整数变量。使用 `switch` 语句检查该值是否在 `[1..3]` 范围内：

```c
#include <stdio.h>
int main(void)
{
    int x = 2;
    switch (x)
    {
        case 1:
            printf("The value is equal to 1.\n");
            break;
        case 2:
            printf("The value is equal to 2.\n");
            break;
        case 3:
            printf("The value is equal to 3.\n");
            break;
        default:
            printf("The value is not inside the [1..3] range.\n");
            break;
    }
}
```

*输出：*

```
The value is equal to 2.
```

## 8.7 迭代语句

编写一个程序，使用 `for` 循环和 `while` 循环将一个整数变量递增并打印十次：

```c
#include <stdio.h>
int main(void)
{
    printf("Using a for-loop:\n");
    for (int i = 0; i < 10; i++)
    {
        printf("%d ", i);
    }
    printf("\nUsing a while-loop:\n");
    int counter = 0;
    while (counter < 10)
    {
        printf("%d ", counter);
        counter++;
    }
}
```

*输出：*

```
Using a for loop:
0 1 2 3 4 5 6 7 8 9
Using a while loop:
0 1 2 3 4 5 6 7 8 9
```