# 47. 头文件中应该放什么？

本章解释头文件中应该放什么和不应该放什么。通常，当我们想在多个源文件之间共享数据时，我们会创建一个公共头文件，并将其包含在每个源文件中。对于以下示例，我们将使用两个源文件和一个公共头文件：

*   `myheaderfile.h` – 共享头文件
*   `source.c` – 主源文件
*   `source2.c` – 第二个源文件

一个好的做法是使用*包含守卫/头文件守卫*来保护`myheaderfile.h`文件的内容：

```c
#ifndef MYHEADERFILE_H
#define MYHEADERFILE_H
// 头文件源代码放在这里
#endif
```

## 47.1 共享宏

我们可以将宏定义包含在头文件中。这样，该宏就能在多个源文件/翻译单元中访问。`myheaderfile.h`文件内容如下：

```c
#ifndef MYHEADERFILE_H
#define MYHEADERFILE_H
#define MYMACRO 123
#endif
```

然后，我们在`source.c`文件中包含该头文件：

```c
#include "myheaderfile.h"
#include <stdio.h>
void myfunction(); // 声明定义在 source2.c 中的函数
int main(void)
{
    printf("从 main 函数调用宏: %d\n", MYMACRO);
    myfunction();
}
```

接着，我们在`source2.c`文件中包含同一个头文件：

```c
#include "myheaderfile.h"
#include <stdio.h>
void myfunction(void)
{
    printf("从 source2.c 中的函数调用宏: %d\n", MYMACRO);
}
```

我们使用以下语法编译这两个源文件：

```bash
gcc -Wall source.c source2.c -std=c11 -pedantic && ./a.out
```

*输出：*

```
Calling macro from a main: 123
Calling macro from a function inside a source2.c: 123
```

总结：我们创建了一个公共头文件，并将宏定义代码放入其中。然后，我们在两个源文件中都包含了该头文件。现在，`MYMACRO`既可以在`source.c`的`main`函数（以及任何其他函数）中访问，也可以在`source2.c`的`myfunction`函数（以及任何其他函数）中访问。

请注意，我们还需要在`source.c`中创建`myfunction`的声明才能调用它。下一节将解释如何将函数声明移到我们的头文件中。

## 47.2 函数声明

当我们想要在多个源文件之间共享对全局函数的访问时，我们将这些函数声明放在一个公共头文件中。如果某个函数在任何源文件的文件作用域内定义，并且我们希望在其它源文件中使用它，我们就将该函数的声明放在一个共享头文件中。`myheaderfile.h`文件示例：

```c
#ifndef MYHEADERFILE_H
#define MYHEADERFILE_H
void myfunction(); // 函数声明
// 此函数定义在 source2.c 文件中
#endif
```

`source.c`文件内容：

```c
#include "myheaderfile.h"
#include <stdio.h>
int main(void)
{
    printf("调用定义在 source2.c 文件中的函数:\n");
    myfunction();
}
```

`source2.c`文件：

```c
#include "myheaderfile.h"
#include <stdio.h>
// 函数定义
void myfunction(void)
{
    printf("此函数定义在 source2.c 中。\n");
}
```

我们编译这两个源文件，并观察到以下输出：

```
Calling a function defined in the source2.c file:
This function is defined inside the source2.c.
```

总结：在我们的`myheaderfile.h`中，我们提供了`myfunction`的声明。然后，我们在两个源文件中都包含了该头文件。`myfunction`函数本身定义在`source2.c`文件的全局/文件作用域内。现在，我们可以从任何包含了`myheaderfile.h`文件的源文件中调用`myfunction`函数。我们说该函数现在具有*共享访问*权限。

## 47.3 共享的 `extern` 变量和常量

对于共享的全局变量或常量，事情比仅仅将变量定义放在共享文件中要复杂一些。我们需要将共享变量的声明放在头文件中，并将它们标记为`extern`。然后，我们只需要在某个源文件中定义它们一次。

`extern`说明符表示该名称具有外部链接，并且可以在多个源文件/翻译单元中访问。全局名称（包括函数）默认是`extern`的，我们不需要在全局函数上显式使用`extern`。`extern`也意味着该对象将具有静态存储期。

虽然全局变量的使用存在争议，但这种方法允许我们为所有共享常量和变量提供一个集中的位置。`myheaderfile.h`文件如下：

```c
#ifndef MYHEADERFILE_H
#define MYHEADERFILE_H
// 共享常量和变量的声明
extern const int MY_MAX;
extern const char *MY_MESSAGE;
extern const double MY_PI;
// 共享变量
extern int mysharedint;
extern double myshareddouble;
#endif
```

`source.c`文件如下：

```c
#include "myheaderfile.h"
#include <stdio.h>
// myfunction 声明
void myfunction(void);
int main(void)
{
    printf("从 source.c 访问共享常量:\n");
    printf("%d, %s, %f\n", MY_MAX, MY_MESSAGE, MY_PI);
    printf("从 source.c 访问共享全局变量:\n");
    printf("%d %f\n", mysharedint, myshareddouble);
    myfunction(); // 定义在 source2.c 文件中
}
```

`source2.c`文件如下：

```c
#include "myheaderfile.h"
#include <stdio.h>
// 共享常量定义
const int MY_MAX = 123;
const char *MY_MESSAGE = "This is a constant string.";
const double MY_PI = 3.14;
// 共享变量定义
int mysharedint = 123;
double myshareddouble = 456.789;
void myfunction(void)
{
    printf("\n 从 source2.c 访问共享常量:\n");
    printf("%d, %s, %f\n", MY_MAX, MY_MESSAGE, MY_PI);
    printf("从 source2.c 访问共享全局变量:\n");
    printf("%d %f\n", mysharedint, myshareddouble);
}
```

*输出：*

```
Accessing shared constants from source.c:
123, This is a constant string., 3.140000
Accessing shared global variables from source.c:
123 456.789000
Accessing shared constants from source2.c:
123, This is a constant string., 3.140000
Accessing shared global variables from source2.c:
123 456.789000
```

对于共享全局变量和共享常量，事情稍微复杂一些。首先，我们需要在`myheaderfile.h`文件中声明共享变量和常量，并将它们标记为`extern`。然后，我们只需要在其中一个源文件中*定义一次*它们。通过在两个源文件中都包含共享的`myheaderfile.h`文件，我们可以从任何源文件访问共享全局变量。

头文件不应提供定义，只应提供声明。源文件不应包含外部声明，只应包含定义。

## 47.4 其他头文件

我们的头文件在需要时也可以包含其他头文件。例如，我们用户自定义的头文件可以同时包含标准库和用户自定义的头文件。

包含其他头文件的`myheaderfile.h`文件可以如下所示：


```
#ifndef MYHEADERFILE_H
#define MYHEADERFILE_H
#include  // 包含标准库头文件
#include "userdefined.h" // 包含用户自定义头文件
#endif
```
