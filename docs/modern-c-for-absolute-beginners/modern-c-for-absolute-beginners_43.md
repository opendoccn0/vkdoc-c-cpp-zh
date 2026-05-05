# 39. 不要重复释放已分配的内存

尝试*两次*释放已分配的内存会导致未定义行为。以下示例展示了错误使用两个 `free` 语句的情况：

```
#include 
#include 
int main(void)
{
printf("分配内存...\n");
int *p = malloc(sizeof(int));
*p = 123;
printf("值为：%d\n", *p);
printf("释放两次 - 未定义行为。\n");
free(p);
free(p); // 未定义行为
}
```

*可能的输出：*

```
分配内存...
值为：123
释放两次 - 未定义行为。
free(): 在 tcache 2 中检测到双重释放
已中止（核心已转储）
```

在此示例中，我们错误地通过调用第二个 `free(p);` 语句尝试释放已经释放的内存。

正确的方法是*只释放一次*已分配的内存：

```
#include 
#include 
int main(void)
{
printf("分配内存...\n");
int *p = malloc(sizeof(int));
*p = 123;
printf("值为：%d\n", *p);
printf("只释放一次内存。\n");
free(p); // 正确
}
```

*输出：*

```
分配内存...
值为：123
只释放一次内存。
```

