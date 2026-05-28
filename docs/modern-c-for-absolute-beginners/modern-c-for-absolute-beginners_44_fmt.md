# 40. 不要对 `malloc` 的结果进行强制类型转换

在 C 语言中，我们不需要对 `malloc` 的结果进行强制类型转换。以下示例错误地进行了强制类型转换：

```c
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
printf("对 malloc 的结果进行强制类型转换。不需要！\n");
int *p = (int *)malloc(sizeof(int));
*p = 123;
printf("结果为：%d\n", *p);
free(p);
}
```

*输出：*

```
对 malloc 的结果进行强制类型转换。不需要！
结果为：123
```

此示例将 `malloc` 的结果强制转换为 `int*` 类型。这是不必要的，因为 `malloc` 的返回值类型是 `void*`。而 `void*` 可以安全且隐式地转换为正确的指针类型。强制类型转换还会增加不必要的代码混乱。正确的示例应为：

```c
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
printf("分配内存而不进行强制类型转换。\n");
int *p = malloc(sizeof(int));
*p = 123;
printf("结果为：%d\n", *p);
free(p);
}
```

*输出：*

```
分配内存而不进行强制类型转换。
结果为：123
```

此外，我们还可以将 `sizeof(int)` 表达式替换为 `sizeof *p` 表达式，以避免依赖类型名称。示例：

```c
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
printf("分配内存而不进行强制类型转换。\n");
int *p = malloc(sizeof *p);
*p = 123;
printf("结果为：%d\n", *p);
free(p);
}
```

*输出：*

```
分配内存而不进行强制类型转换。
结果为：123
```

这种强制类型转换的习惯可能源于 `C++` 世界，在 `C++` 中需要进行强制类型转换。经验法则是：在 `C` 语言中，我们不需要对 `malloc` 的结果进行强制类型转换，而在 `C++` 中，我们应该进行强制类型转换。我们应该记住，`C` 和 `C++` 是两种不同的编程语言，具有不同的规则集。