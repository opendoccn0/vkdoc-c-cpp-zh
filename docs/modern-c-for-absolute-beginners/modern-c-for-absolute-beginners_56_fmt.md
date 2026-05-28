# 数值极限

C 标准库提供了帮助我们确定各种整数和浮点类型数值极限的工具。

## 整数类型极限

`<limits.h>` 头文件提供了用于检查各种整数类型和对象极限的实用宏。这里我们介绍几个。

`CHAR_BIT` 宏常量表示一个字节中的位数。示例：

```c
#include <stdio.h>
#include <limits.h>
int main(void)
{
    printf("一个字节中的位数: %d\n", CHAR_BIT);
}
```

输出：

```
一个字节中的位数: 8
```

`CHAR_MIN` 和 `CHAR_MAX` 宏表示在我们的实现中 `char` 类型可以存储的最小值和最大值。示例：

```c
#include <stdio.h>
#include <limits.h>
int main(void)
{
    printf("char 可以存储的最小值是: %d\n", CHAR_MIN);
    printf("char 可以存储的最大值是: %d\n", CHAR_MAX);
}
```

输出：

```
char 可以存储的最小值是: -128
char 可以存储的最大值是: 127
```

`INT_MIN` 和 `INT_MAX` 宏表示 `int` 类型可以容纳的最小值和最大值。示例：

```c
#include <stdio.h>
#include <limits.h>
int main(void)
{
    printf("int 可以存储的最小值是: %d\n", INT_MIN);
    printf("int 可以存储的最大值是: %d\n", INT_MAX);
}
```

输出：

```
int 可以存储的最小值是: -2147483648
int 可以存储的最大值是: 2147483647
```

`<limits.h>` 头文件中声明的其他一些宏常量包括：

*   `LONG_MIN` – `long` 类型可以容纳的最小值
*   `LLONG_MIN` – `long long` 类型可以容纳的最小值
*   `LONG_MAX` – `long` 类型可以容纳的最大值
*   `LLONG_MAX` – `long long` 类型可以容纳的最大值
*   `UCHAR_MAX` – `unsigned char` 类型可以容纳的最大值
*   `UINT_MAX` – `unsigned int` 类型可以容纳的最大值
*   `ULONG_MAX` – `unsigned long` 类型可以容纳的最大值
*   `ULLONG_MAX` – `unsigned long long` 类型可以容纳的最大值

## 浮点类型极限

作为 C 标准库的一部分，`<float.h>` 头文件定义了多个表示浮点类型最小值和最大值的宏。

`FLT_MIN` 宏表示 `float` 类型的最小正数值。示例：

```c
#include <stdio.h>
#include <float.h>
int main(void)
{
    printf("float 的最小正数值是: %e\n", FLT_MIN);
}
```

输出：

```
float 的最小正数值是: 1.175494e-38
```

在此示例中，我们使用了 `%e` 格式说明符，它将浮点值转换为指数十进制（科学计数法）表示形式。

`FLT_MAX` 宏表示 `float` 类型的最大值。示例：

```c
#include <stdio.h>
#include <float.h>
int main(void)
{
    printf("float 的最大值是: %f\n", FLT_MAX);
}
```

输出：

```
float 的最大值是: 340282346638528859811704183484516925440.000000
```

另一个重要的宏是 `FLT_EPSILON` 常量，它表示 1.0 与可以使用 `float` 类型表示的下一个数字之间的差值。示例：

```c
#include <stdio.h>
#include <float.h>
int main(void)
{
    float f = 1.0f;
    printf("f 的值是: %e\n", f);
    printf("下一个可表示的数字比它大: %e\n", FLT_EPSILON);
}
```

输出：

```
f 的值是: 1.000000e+00
下一个可表示的数字比它大: 1.192093e-07
```

其他浮点宏常量包括：

*   `DBL_EPSILON` – 1.0 与可以使用 `double` 类型表示的下一个数字之间的差值
*   `LDBL_EPSILON` – 1.0 与可以使用 `long double` 类型表示的下一个数字之间的差值
*   `DBL_MIN` – `double` 类型的最小正数值
*   `LDBL_MIN` – `long double` 类型的最小正数值
*   `DBL_MAX` – `double` 类型的最大值
*   `LDBL_MAX` – `long double` 类型的最大值