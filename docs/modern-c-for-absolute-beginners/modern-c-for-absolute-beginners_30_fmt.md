# 29. 文件输入与输出

文件是一个字节数组，通常存储在驱动器等介质上。我们可以使用几个 C 标准库函数对文件进行读写操作。以下各节将解释工作流程和所使用的函数。

## 29.1 文件输入

为了能够从文件读取数据，我们需要使用几个函数。工作流程如下：

*   使用 `fopen` 函数打开一个文件以供读取。
*   使用 `fgets` 函数从文件中读取一行文本。
*   完成后，使用 `fclose` 函数关闭文件。

我们首先创建一个名为 `myfile.txt` 的文本文件，并用任意文本填充它。然后将该文本文件放在与可执行文件相同的文件夹中。一个省略了错误检查的简单示例：

```c
#include <stdio.h>
int main(void)
{
    char str[100];
    FILE *fp = fopen("myfile.txt", "r"); // 打开一个文件
    while (fgets(str, 100, fp) != NULL) // 读取一行文本
    {
        printf("%s", str); // 打印该行文本
    }
    fclose(fp); // 关闭文件
}
```

*可能的输出：*

```
This is line no. 1
Sample text
Hello World!
```

语句 `FILE *fp = fopen("myfile.txt", "r");` 使用 `fopen` 函数打开一个文件以供读取。`fopen` 函数返回一个指向由 `FILE *` 类型表示的文件流的指针。该函数接受两个参数。第一个参数是 `文件名`，在我们的例子中是 `"myfile.txt"`。第二个参数是 `读取模式`，在我们的例子中是 `"r"`，它指定我们正在打开一个文件以供读取。

然后，在循环内部，我们使用 `fgets` 函数从文件中逐行读取：`while (fgets(str, 100, fp) != NULL)`。

在 `while` 循环内部，我们使用 `printf` 函数打印读取的行。当到达文件末尾时，`fgets` 函数返回 `NULL`，`while` 循环退出。

最后，我们使用 `fclose(fp);` 语句关闭文件句柄。所有这些函数都定义在 `<stdio.h>` 头文件中。

为了检查文件是否能够打开，我们使用 `if (!fp)` 表达式检查指针的值。如果它为 `NULL`，则文件打开失败，我们退出程序：

```c
#include <stdio.h>
int main(void)
{
    char str[100];
    FILE *fp = fopen("myfile.txt", "r"); // 打开一个文件以供读取
    if (!fp)
    {
        printf("Error opening the file. Exiting...\n");
        return 1; // 退出程序并返回错误
    }
    while (fgets(str, 100, fp) != NULL) // 读取一行文本
    {
        printf("%s", str); // 打印该行文本
    }
    fclose(fp); // 关闭文件
}
```

*可能的输出：*

```
This is line no. 1
Sample text
Hello World!
```

## 29.2 文件输出

要写入文件，我们按顺序使用几个函数。写入文件时的工作流程如下：

*   使用 `fopen` 函数打开一个文件以供写入。
*   使用 `fprintf` 函数写入文件。
*   写入完成后，使用 `fclose` 函数关闭文件。

以下示例创建一个名为 `myfile.txt` 的文件，并向其中写入一行文本：

```c
#include <stdio.h>
int main(void)
{
    FILE *fp = fopen("myfile.txt", "w"); // 打开一个文件以供写入
    fprintf(fp, "%s", "my line of text"); // 写入一行文本
    fclose(fp); // 关闭文件
}
```

此语句打开/创建一个文件以供写入：`FILE *fp = fopen("myfile.txt", "w");`。`fopen` 函数返回一个指向文件流的指针，即我们的 `fp`。然后我们使用 `fprintf` 函数向此流/文件写入一行文本。`fprintf` 函数与 `fprint` 类似，但多接受一个参数：指向文件流的指针。

完成文件写入后，我们需要通过使用 `fclose(fp);` 语句将文件指针 `fp` 传递给 `fclose` 函数来关闭文件句柄。

要写入两行文本，我们使用以下示例：

```c
#include <stdio.h>
int main(void)
{
    FILE *fp = fopen("myfile.txt", "w"); // 打开一个文件以供写入
    fprintf(fp, "%s\n%s", "Line 1", "Line 2"); // 写入两行
    fclose(fp); // 关闭文件
}
```