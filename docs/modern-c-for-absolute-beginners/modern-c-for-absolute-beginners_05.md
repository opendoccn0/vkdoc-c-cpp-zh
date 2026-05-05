# 4. 练习

## 4.1 带注释的 Hello World

让我们编写一个包含注释的程序，它在一行输出“Hello World!”消息，并在新的一行输出“C rocks!”：

```
#include 
int main(void)
{
// 这是一个注释
/* 这是一个
多行注释 */
printf("Hello World.\n");
printf("C rocks!.\n");
}
```

*输出：*

```
Hello World.
C rocks!.
```

### 4.1.1 声明

编写一个程序，分别声明四个类型为 `char`、`int`、`float` 和 `double` 的变量：

```
int main(void)
{
char c;
int x;
float f;
double d;
}
```

### 4.1.2 定义

编写一个程序，分别声明并初始化四个类型为 `char`、`int`、`float` 和 `double` 的变量：

```
int main(void)
{
char c = 'a';
int x = 123;
float f = 123.456f;
double d = 789.101112;
}
```

### 4.1.3 输出值

编写一个程序，初始化并打印四个类型分别为 `char`、`int`、`float` 和 `double` 的变量：

```
#include 
int main(void)
{
char c = 'a';
int x = 123;
float f = 123.456f;
double d = 789.101112;
printf("%c\n", c);
printf("%d\n", x);
printf("%f\n", f);
printf("%f\n", d);
}
```

*输出：*

```
a

123.456001
789.101112
```

