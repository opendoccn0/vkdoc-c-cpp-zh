# 14. 练习

## 14.1 一个简单的函数

编写一个程序，定义一个 `void` 类型的函数，名为 `printMessage()`。该函数在标准输出上输出一条简单的消息。从 `main` 函数中调用这个用户自定义函数：

```
#include 
void printMessage()
{
printf("来自函数的 Hello World!。\n");
}
int main(void)
{
printMessage();
}
```

*输出：*

```
来自函数的 Hello World!。
```

## 14.2 函数声明与定义

编写一个程序，声明并定义一个 `void` 类型的函数，名为 `printMessage()`。该函数在标准输出上输出一条简单的消息。从 `main` 函数中调用这个用户自定义函数：

```
#include 
void printMessage(); // 函数声明
int main(void)
{
printMessage(); // 函数调用
}
void printMessage() // 函数定义
{
printf("来自函数的 Hello World!。\n");
}
```

*输出：*

```
来自函数的 Hello World!。
```

## 14.3 按值传递参数

编写一个程序，定义一个函数，该函数按值接受一个参数。在其函数体内，将参数加一。在 `main` 程序中调用该函数：

```
#include 
void byValue(int arg)
{
arg++;
}
int main(void)
{
int x = 123;
printf("函数调用前的值: %d\n", x);
byValue(x);
printf("函数调用后的值: %d\n", x);
}
```

*输出：*

```
函数调用前的值: 123
函数调用后的值: 123
```

## 14.4 按指针/地址传递参数

编写一个程序，定义一个函数，该函数通过指针（一个地址）接受一个参数。在其函数体内，将参数加一。在 `main` 程序中通过传递局部变量的地址来调用该函数：

```
#include 
void byAddress(int *arg)
{
(*arg)++;
}
int main(void)
{
int x = 123;
printf("函数调用前的值: %d\n", x);
byAddress(&x);
printf("函数调用后的值: %d\n", x);
}
```

*输出：*

```
函数调用前的值: 123
函数调用后的值: 124
```

## 14.5 函数 – 多个参数

编写一个程序，定义一个名为 `multiply` 的函数。该函数接受两个 `int` 类型的参数，将它们相乘，并返回结果。在 main 函数内部调用该函数。将函数调用的结果赋值给一个局部变量并打印结果：

```
#include 
int multiply(int a, int b)
{
return a * b;
}
int main(void)
{
int x = 123;
int y = 456;
int z = multiply(x, y);
printf("结果是: %d\n", z);
}
```

*输出：*

```
结果是: 56088
```

