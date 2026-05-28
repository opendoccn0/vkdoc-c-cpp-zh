# 24. 练习

## 24.1 定义与取消定义宏

编写一个程序，用于定义、使用然后取消定义一个宏。宏名称及其内容可任意指定：

```
#include <stdio.h>
// 定义宏
#define MAX 999
int main(void)
{
printf("宏已定义。名称 MAX 存在。\n");
int x = MAX;
printf("赋给宏的变量值为：%d\n", x);
// 取消定义宏
#undef MAX
printf("宏已取消定义。名称 MAX 不再存在。\n");
}
```

*输出：*

```
宏已定义。名称 MAX 存在。
赋给宏的变量值为：999
宏已取消定义。名称 MAX 不再存在。
```

## 24.2 条件编译

编写一个程序，定义一个名为 `MY_CONDITIONAL_MACRO` 的任意宏。基于宏的存在与否执行条件编译。使用 `#define`、`#ifdef` 和 `#endif` 指令：

```
#include <stdio.h>
#define MY_CONDITIONAL_MACRO
int main(void)
{
#ifdef MY_CONDITIONAL_MACRO
printf("这段代码将被编译。\n");
#endif
#ifdef NON_EXISTING_MACRO
printf("这段代码不会被编译。\n");
#endif
}
```

*输出：*

```
这段代码将被编译。
```

## 24.3 内置宏

编写一个程序，使用内置宏名称。程序输出语句的行号、文件名、文件创建日期、被调用函数的名称以及当前使用的 C 标准：

```
#include <stdio.h>
void myfunction()
{
printf("被调用的函数名称为：%s\n", __func__);
}
int main(void)
{
printf("该语句位于第：%d 行\n", __LINE__);
printf("源文件名为：%s\n", __FILE__);
printf("文件创建于：%s\n", __DATE__);
myfunction();
printf("使用的 C 标准为：%ld\n", __STDC_VERSION__);
}
```

*输出：*

```
该语句位于第：10 行
源文件名为：source.c
文件创建于：Dec 18 2023
被调用的函数名称为：myfunction
使用的 C 标准为：201112
```

## 24.4 函数式宏

编写一个程序，定义两个类似函数的宏。第一个宏接受两个参数，返回两者中较小的值。第二个宏也接受两个参数，返回两者中较大的值。在主程序中调用这些宏：

```
#include <stdio.h>
#define MY_MIN(a, b) (((a) < (b)) ? (a) : (b))
#define MY_MAX(a, b) (((a) > (b)) ? (a) : (b))
int main(void)
{
int x = 123;
int y = 456;
printf("MY_MIN 宏展开为：%d。\n", MY_MIN(x, y));
printf("MY_MAX 宏展开为：%d。\n", MY_MAX(x, y));
}
```

*输出：*

```
MY_MIN 宏展开为：123。
MY_MAX 宏展开为：456。
```