# 21. 函数指针

函数不是变量，但我们仍然可以拥有*指向函数的指针*或*函数指针*。例如，如果我们有一个简单的函数：

```c
void myfunction()
{
    printf("Hello World from a function.\n");
}
```

如果我们想声明一个指向该函数的函数指针，可以这样写：

```c
void (*fp)();
```

由于`*`运算符的优先级，我们需要将函数指针名称括在括号中。

函数指针的返回类型与函数的返回类型匹配，在本例中为`void`。要将函数赋值给函数指针，我们这样写：

```c
fp = myfunction;
```

现在，我们可以使用函数指针调用函数：

```c
#include <stdio.h>
void myfunction()
{
    printf("Hello World from a function.\n");
}
int main(void)
{
    void (*fp)();
    fp = myfunction;
    fp();
}
```

*输出：*

```
Hello World from a function.
```

假设我们的函数有一个`char *`类型的参数。在这种情况下，我们需要修改函数指针声明以包含该参数的类型：

```c
#include <stdio.h>
void myfunction(char *arg)
{
    printf("%s\n", arg);
}
int main(void)
{
    void (*fp)(char *);
    fp = myfunction;
    fp("This is a function argument.");
}
```

*输出：*

```
This is a function argument.
```

类似地，如果函数有多个参数，我们也要在函数指针声明中匹配这些参数的类型：

```c
#include <stdio.h>
void myfunction(char *arg1, int arg2)
{
    printf("%s %d\n", arg1, arg2);
}
int main(void)
{
    void (*fp)(char *, int);
    fp = myfunction;
    fp("The value of an int argument is:", 123);
}
```

*输出：*

```
The value of an int argument is: 123
```

请注意，我们不需要显式释放函数指针。