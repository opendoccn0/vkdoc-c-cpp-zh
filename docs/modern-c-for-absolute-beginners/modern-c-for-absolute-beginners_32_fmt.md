# 31. 头文件和源文件

我们的 C 源代码可以分割成多个文件，这些文件被称为`头文件`和`源文件`。这些文件是包含 C 源代码的纯文本文件。按照惯例，头文件使用`.h`扩展名，源文件使用`.c`扩展名。当然也可以使用其他扩展名。

标准库头文件通过将头文件名放在尖括号`<>`中来包含，如下所示：

```
#include <stdio.h>
```

而用户自定义的头文件通过将头文件名放在双引号中来包含：

```
#include "someheader.h"
```

通常，我们可以将变量和函数的声明/接口放在头文件中，而将实现/定义放在源文件中。简单来说，我们在头文件中声明内容，在源文件中包含该头文件，并在源文件中定义内容。这样，我们可以组织代码，并将声明与定义分离开。

当编译开始时，被包含的头文件的内容会与源文件拼接在一起。这会生成一个源代码文件，即所谓的`翻译单元`。因此，使用`#include "someheader.h"`等同于手动将整个头文件的内容输入到我们的源文件中。

将声明放在头文件中，允许我们将这些声明共享给多个源文件。例如，让我们创建一个名为`myutils.h`的头文件，在其中声明一些函数，例如：

```
#include <stdio.h>
void myFunction();
```

然后，让我们创建一个名为`myutils.c`的源文件，在其中包含这个头文件并定义一个函数：

```
#include "myutils.h"
void myFunction()
{
    printf("Declared in a header file and defined in a source file.\n");
}
```

最后，我们在主`source.c`文件中包含`myutils.h`头文件并调用该函数：

```
#include <stdio.h>
#include "myutils.h"
int main(void)
{
    myFunction();
}
```

**输出：**

```
Declared in a header file and defined in a source file.
```

要编译这个程序，我们必须编译所有源文件：

`gcc -Wall source.c myutils.c -std=c11 -pedantic && ./a.out`

最后要做的一件事是在共享的头文件中添加`代码保护`。代码保护是一个宏，用于防止头文件内容被多次包含。现在我们的`myutils.h`头文件看起来像下面这样：

```
#ifndef MY_UTILS_H
#define MY_UTILS_H
#include <stdio.h>
void myFunction();
#endif
```

我们仍然使用`#include "myutils.h"`指令在多个文件中包含我们的头文件。但现在，代码保护确保了在编译多个文件时，头文件的源代码只被包含一次。和之前一样，我们使用以下命令编译：

```
gcc -Wall source.c myutils.c -std=c11 -pedantic && ./a.out
```

或者，将`-std=c11`标志替换为`-std=c2x`以针对即将到来的 C23 标准进行编译。