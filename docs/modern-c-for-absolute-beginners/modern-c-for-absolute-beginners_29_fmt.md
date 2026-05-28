# 28. 标准输入与输出

C 标准库提供了函数，允许我们从标准输入接收数据/字符，并将数据/字符输出到*标准输出*。*标准输入*通常是键盘。*标准输出*通常是我们输出数据的显示器/控制台窗口。

## 28.1 标准输入

本章描述了一些允许我们从标准输入/键盘接收数据的函数。这里，我们提到 `scanf` 和 `fgets` 函数。值得注意的是，这些函数本身并非语言的一部分，而是标准库的一部分。

### 28.1.1 scanf

`scanf` 函数允许我们从标准输入接受格式化数据，并将其存储到一个或多个变量中。该函数在 `<stdio.h>` 头文件中声明，并具有以下签名：

`int scanf(const char* format, …)`

该函数接受以下参数：*格式说明符* 和 *变量的地址*，这些变量将存储/保存输入数据。格式说明符用于解释/格式化来自标准输入的数据。变量的地址用于存储读取到的数据。该函数返回成功赋值的变量数量，如果发生错误则返回 EOF。

要从键盘接受单个字符并将其存储到我们的 `char` 变量中，我们会使用 `%c` 格式说明符和一个 `char` 变量的地址：

```c
#include 
int main(void)
{
printf("Enter a single character: ");
char mychar;
scanf("%c", &mychar);
printf("You entered: %c\n", mychar);
}
```

*输出：*

```
Enter a single character: a
You entered: a
```

要从键盘接受一个整数并将其存储到我们的 `int` 变量中，我们使用 `%d` 格式说明符和一个 `int` 变量的地址。示例：

```c
#include 
int main(void)
{
printf("Enter an integer number: ");
int x;
scanf("%d", &x);
printf("You entered: %d\n", x);
}
```

*输出：*

```
Enter an integer number: 123
You entered: 123
```

要从标准输入接受多个值，我们可以使用多个由空格分隔的格式说明符，以及多个由逗号分隔的变量地址。例如，要从键盘接受一个 `int` 和一个 `double`，我们编写：

```c
#include 
int main(void)
{
printf("Enter an integer and a double: ");
int x;
double d;
scanf("%d %lf", &x, &d);
printf("You entered: %d and %lf\n", x, d);
}
```

*输出：*

```
Enter an integer and a double: 123 456.789
You entered: 123 and 456.789000
```

注意
`scanf` 函数不执行边界检查，可能会导致缓冲区溢出。

### 28.1.2 sscanf

`sscanf` 函数从字符数组缓冲区读取数据，而不是从标准输入读取。它根据提供的格式说明符，将读取的数据存储到一个由逗号分隔的变量列表中。该函数具有以下语法：

```c
int sscanf ( const char * buffer, const char * format, ...);
```

要将字符数组缓冲区提取到单独的变量中，我们编写：

```c
#include 
int main(void)
{
char buff[50] = "A 123 456.789";
char c;
int x;
double d;
sscanf(buff, "%c %d %lf", &c, &x, &d);
printf("The values are: %c, %d and %lf\n", c, x, d);
}
```

*输出：*

```
The values are: A, 123 and 456.789000
```

在这个例子中，字符缓冲区 `"A 123 456.789"` 被 `sscanf` 函数内部的 `"%c %d %f"` 格式描述符匹配。如果缓冲区中的字符串包含逗号分隔的值 `"A,123,456.789"`，我们将在 `sscanf` 函数中使用 `"%c,%d,%f"` 说明符来匹配它们。

### 28.1.3 fgets

在接受字符串时，使用 `fgets` 函数比使用 `scanf` 更好。`scanf` 可能导致所谓的*缓冲区溢出*。当读取的字符数大于缓冲区大小时，就会发生缓冲区溢出。这在尝试接受一个大于缓冲区大小的字符串时发生。`fgets` 函数在这方面是安全的，不会导致上述错误。`fgets` 函数定义在 `<stdio.h>` 头文件中，接受三个参数，并具有以下签名：

```c
char *fgets(char *str, int char_count, FILE *stream_name);
```

`fgets` 函数从给定的流中读取输入/字符，并将读取的字符存储到由 `str` 指向的字符数组/缓冲区中。当我们按下 ENTER 键，或者在流中遇到换行符时，该函数会停止读取输入。我们传入代表键盘的 `stdin` 参数来从键盘读取（接受输入）。

以下示例从键盘读取输入并将其存储到我们的字符数组中。一个省略了错误检查的简单示例：

```c
#include 
int main(void)
{
// error checking omitted
printf("Enter a string: ");
char str[10];
fgets(str, 10, stdin);
printf("You entered: %s\n", str);
}
```

*输出：*

```
Enter a string: Sample string
You entered: Sample st
```

此示例从键盘接受输入并将其存储到 `str` 缓冲区中。它最多接受九个字符，保留第十个位置给空字符 ‘\0’。任何剩余的字符都会被丢弃。

我们提供了指向缓冲区 `str` 的指针，这是一个包含十个字符的简单数组。然后我们告诉 `fgets` 函数它应该接受多少个字符：`10`（实际上是九个，因为第十个位置保留给空字符）。这个数字通常与数组大小相同。最后，通过第三个参数，我们告诉函数从哪里接受输入，在我们的例子中是键盘（由 `stdin` 表示）。

如果函数成功，它会返回指向我们提供的缓冲区的指针，在我们的例子中是 `str`。如果失败，函数返回 NULL。以下是包含错误检查的完整示例：

```c
#include 
int main(void)
{
printf("Enter a string: ");
char str[10];
if (fgets(str, 10, stdin) != NULL)
{
printf("You entered: %s\n", str);
}
else
{
printf("Failure. No characters are read.\n");
}
}
```

*输出：*

```
Enter a string: Sample string
You entered: Sample st
```

## 28.2 标准输出

本节描述允许我们将数据写入/输出到*标准输出流*的函数，在大多数情况下，标准输出流就是我们的控制台窗口。

### 28.2.1 printf

`printf` 函数将格式化的字符串发送/输出到标准输出。它可以读取我们的变量，根据格式说明符对其进行格式化，并将它们放入输出字符串中。该函数具有以下签名：

```c
int printf(const char *message, var1, var2...);
```

要向控制台窗口输出一个简单的字符串，我们编写：

```c
#include 
int main(void)
{
printf("This message ends with a new-line character.\n");
}
```

*输出：*

```
This message ends with a new-line character.
```

要输出变量的值，我们编写：

```c
#include 
int main(void)
{
char c = 'A';
int x = 123;
double d = 456.789;
printf("The values are: %c, %d, and %3.2lf\n", c, x, d);
}
```

*输出：*

```
The values are: A, 123, and 456.79
```

我们使用了三种不同的格式说明符 `%c`、`%d` 和 `%f` 来格式化 `char`、`int` 和 `double` 值。格式说明符描述了变量的内容应如何格式化以用于输出。格式说明符也充当值的占位符，是输出字符串中的一个占位符。

# 格式说明符

格式说明符还可以包含输出值所需的长度/字符数。例如，要使用三个字符位表示整数部分、两个字符位表示小数部分来输出 `double` 值 `123.456`，我们使用 `%3.2f` 格式说明符：

```c
#include <stdio.h>
int main(void)
{
    double d = 123.456;
    printf("%3.2lf\n", d);
}
```

`输出：`

```
123.46
```

此示例显示四舍五入到小数点后第二位。变量的值保持不变。

以下列表包含一些最常用的`格式说明符`：

*   `%c` – 写入一个字符，用于 `char` 类型
*   `%s` – 写入一个字符串，用于 `char` 数组
*   `%d` 或 `%i` – 写入（转换）一个整数，用于 `char`、`short` 或 `int` 类型
*   `%u` – 用于 `unsigned char`、`unsigned short` 或 `unsigned int`
*   `%ld` – 输出一个 `long int`
*   `%f` – 将 `float` 或 `double` 值输出为十进制表示形式
*   `%lf` – 将 `double` 值输出为十进制表示形式
*   `%x` – 写入 `char`、`short` 或 `int` 的十六进制表示形式

### 28.2.2 puts

此函数仅用于向标准输出（控制台窗口）写入一个字符串和一个换行符。该函数定义在 `<stdio.h>` 头文件中，语法如下：

```c
int puts(const char *message);
```

要使用此函数，我们输入：

```c
#include <stdio.h>
int main(void)
{
    puts("This is a puts() message.");
}
```

`输出：`

```
This is a puts() message.
```

该函数向标准输出输出一条简单的消息。它还会在输出字符串的末尾额外添加一个换行符。这使我们无需在消息末尾显式输入 `\n` 字符。

### 28.2.3 fputs

另一个用于写入输出流的函数是 `fputs`。该函数将空终止字符串写入指定的输出流。此函数定义在 `<stdio.h>` 头文件中，具有以下签名：

```c
int fputs(const char *message, FILE *stream_name);
```

要写入标准输出，我们提供消息字符串和用于`标准输出`的 `stdout` 参数。示例：

```c
#include <stdio.h>
int main(void)
{
    fputs("This is a fputs() message.\n", stdout);
}
```

`输出：`

```
This is a fputs() message.
```

### 28.2.4 putchar

`putchar` 函数向标准输出输出/写入一个字符。该函数在 `<stdio.h>` 头文件中声明，语法如下：

```c
int putchar (int ch);
```

要向标准输出写入单个字符，我们使用：

```c
#include <stdio.h>
int main(void)
{
    char c = 'A';
    putchar(c);
}
```

`输出：`

```
A
```

要逐个字符地打印字符数组（不进行错误检查），我们编写：

```c
#include <stdio.h>
int main(void)
{
    char arr[] = "Hello!";
    for (size_t i = 0; i < 7; i++)
    {
        putchar(arr[i]);
    }
}
```

`输出：`

```
Hello!
```

如果函数无法打印该字符，它将返回一个等于 `EOF` 的 `int` 值。