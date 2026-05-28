# 20. 输入处理

当 C 程序执行时，它可以接受从命令行传递给它的参数。这些命令行参数对于从代码外部控制程序的行为非常有用。这些参数被传递给 `main` 函数，该函数随后被设置为接受两个参数，如下所示。

```
int main(int argc, char* argv[]) {}
```

整数 `argc` 是传递的参数数量，`argv` 是指向提供的命令行参数的指针数组。第一个参数 `argv[0]` 是程序的名称，因此当没有传递参数时，`argc` 中的参数计数从 1 开始。如果主机环境中没有程序名称，则第一个元素将是一个空字符串。下面给出了一个打印所有参数的简单程序。

```
#include 
int main(int argc, char* argv[]) {
    int i;
    for(i=0; i<argc; i++) {
        printf("Argument %d is: %s\n", i, argv[i]);
    }
}
```

当程序从终端窗口执行时，字符串参数列在文件名之后，用空格分隔。如果参数本身包含空格，则可以用双引号分隔。在以下示例中，前面的程序被编译并使用两个参数执行。

```
gcc myapp.c -o myapp.exe
./myapp.exe test "Hello World"
Argument 0 is myapp.exe
Argument 1 is test
Argument 2 is Hello World
```

## 键盘输入

来自命令行的输入也可以在程序运行时传递给程序，例如使用 `scanf` 函数。此函数的第一个参数是一个格式化字符串，它使用与 `printf` 相同的占位符，例如 `%d` 用于接受 `int` 类型。第二个参数是一个变量的地址，该变量将保存预期输入类型的值。

```
#define _CRT_SECURE_NO_DEPRECATE
#include  /* scanf */
int main(void)
{
    int a, b, c;
    printf("Enter first number: ");
    scanf("%d", &a);
    printf("Enter second number: ");
    scanf("%d", &b);
    c = a + b;
    printf("%d + %d = %d\n", a,b,c);
}
```

Visual Studio 认为 `scanf` 不安全，因此要将其与该编译器一起使用，你需要使用此代码开头看到的 `define` 指令。给定正确的输入（然后按回车键），该函数将按预期执行。

```
gcc myapp.c -o myapp.exe
./myapp.exe
Enter first number: 2
Enter second number: 3
2 + 3 = 5
```

`scanf` 函数不执行边界检查，因此当一次读取多个字符时，它容易受到缓冲区溢出的影响。一个更健壮的处理用户输入的函数是 `fgets`，它读取一串文本，直到出现换行符。此函数接受三个参数：缓冲区、要读取的最大字符数（包括空字符）以及要读取的流。在这种情况下，流是标准输入流，由 `stdin` 指定。

```
#include  /* fgets */
int main(void)
{
    char name[10];
    printf("Enter your name: ");
    fgets(name, 10, stdin);
    printf("Hi %s", name);
}
```

请记住，标记输入结束的换行符将包含在字符串中。如果提供的字符串太长，则只有前九个字符加上 `NULL` 字符会存储在此 `char` 数组中。

```
gcc myapp.c -o myapp.exe
./myapp.exe
Enter your name: Tom
Hi Tom
```

## 文件输入与输出

将文件写入硬盘驱动器允许程序存储即使在程序关闭后仍然存在的数据。可以使用 `fopen` 函数打开文件进行读取或写入。此函数返回一个指向文件处理器的指针，它接受两个参数：要打开的文件（如果需要，包括路径）和文件的访问模式。将访问模式指定为 `"w+"` 将创建一个空文件并返回一个允许读取和写入的处理器。打开后，可以使用 `printf` 的一个变体 `fprintf` 将内容写入文件。请注意，文件处理器作为第一个参数传递给此函数。完成此任务后，应通过将文件处理器传递给 `fclose` 函数来关闭它以释放资源。

```
#define _CRT_SECURE_NO_DEPRECATE /* 用于 Visual Studio */
#include  /* fopen, fprintf, fclose */
int main(void)
{
    /* 创建并打开一个文件用于读/写 */
    FILE *fp = fopen ("file.txt", "w+");
    /* 向文件写入文本 */
    fprintf(fp, "%s\n%s", "Hello", "World");
    /* 关闭文件 */
    fclose(fp);
}
```

现在，在与程序相同的文件夹中创建了一个文本文件。我们将使用另一个程序读取其内容。首先，通过将 `r` 参数传递给 `fopen` 来打开文件进行读取。使用 `fgets` 函数，在循环中逐行读取文件，直到到达文件末尾，这由返回 `NULL` 指示。读取完所有内容后，关闭文件。

```
#define _CRT_SECURE_NO_DEPRECATE /* 用于 Visual Studio */
#include  /* fopen, fgets, fclose */
int main(void)
{
    char buf[100];
    FILE *fp = fopen("file.txt", "r");
    while(fgets(buf,100,fp)!=NULL) {
        printf("Line contains: %s\n", i, buf);
    }
    fclose(fp);
}
```

## 错误处理

应检查文件处理函数的返回值，以确保每个操作都成功执行。例如，在本例中，如果要读取的文件缺失，`fopen` 将会失败。除了返回 `NULL` 之外，该函数还会设置 `errno` 整数。许多标准 C 库函数都使用这个变量来指示发生了何种错误。该变量由 `errno.h` 头文件提供，在程序启动时其值为零，表示没有错误。在调用库函数之前，应将此变量重置为零，因为库函数在无错误发生时永远不会自行重置它。

```
#define _CRT_SECURE_NO_DEPRECATE /* 用于 Visual Studio */
#include  /* fopen, fclose */
#include  /* errno */
int main(void)
{
    errno = 0;
    FILE *fp = fopen("missing.txt", "r");
    if(fp == NULL) {
        perror("文件读取失败");
        return 1; /* 失败 */
    }
    fclose(fp);
    return 0; /* 成功 */
}
```

这里看到的 `perror` 函数会根据当前的 `errno` 值打印一条描述性的错误信息。

```
gcc myapp.c -o myapp.exe
./myapp.exe
文件读取失败: 没有那个文件或目录
```