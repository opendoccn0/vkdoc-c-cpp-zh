# 30. 练习

## 30.1 标准输入

编写一个程序，从标准输入接受两个类型分别为 `int` 和 `double` 的变量。使用 `fgets` 函数将输入存储到缓冲区中。使用 `sscanf` 函数将缓冲区内容提取到变量中：

```
#include 
int main(void)
{
printf("Enter an int and a double and press : \n");
char buffer[50];
int x;
double d;
// 读取输入并将其存储在缓冲区字符串中
if (fgets(buffer, 50, stdin) != NULL)
{
// 从缓冲区字符串读取到我们的变量中
sscanf(buffer, "%d %lf", &x, &d);
printf("You entered: %d and %f\n", x, d);
}
else
{
printf("Failure. No characters are read.\n");
}
}
```

*输出：*

```
Enter an int and a double and press :
123 456.789
You entered: 123 and 456.789000
```

当使用 `sscanf` 函数扫描 `double` 类型时，我们需要使用 `%lf` 格式说明符。对于 `float` 类型，简单的 `%f` 就足够了。

## 30.2 标准输出

编写一个程序，定义几个内置类型的变量。在 `printf` 函数内部使用适当的格式说明符打印这些变量：

```
#include 
int main(void)
{
char c = 'A';
int x = 123;
double d = 456.789;
size_t size = sizeof(long);
int *p = &x;
long l = 12345678910L;
char str[] = "Hello World!";
printf("Type char: %c\n", c);
printf("Type int: %d\n", x);
printf("Type double: %f\n", d);
printf("Type size_t: %zu\n", size);
printf("Pointer type: %p\n", (void *)p);
printf("Type long: %ld\n", l);
printf("Character array: %s\n", str);
}
```

*输出：*

```
Type char: A
Type int: 123
Type double: 456.789000
Type size_t: 8
Pointer type: 0x7ffcc5acd424
Type long: 12345678910
Character array: Hello World!
```



