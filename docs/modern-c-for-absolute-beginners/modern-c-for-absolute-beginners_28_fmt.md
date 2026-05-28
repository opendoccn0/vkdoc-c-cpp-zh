# 27. 练习

## 27.1 动态内存分配

编写一个程序，使用解引用指针的大小，为 `double` 和 `int` 动态分配空间。之后释放内存块：

```
#include 
#include 
int main(void)
{
// 为 double 分配空间
double *p1 = malloc(sizeof(double));
if (p1)
{
*p1 = 123.456;
printf("值为：%f\n", *p1);
}
free(p1);
// 为 int 分配空间
int *p2 = malloc(sizeof *p2);
if (p2)
{
*p2 = 789;
printf("值为：%d\n", *p2);
}
free(p2);
}
```

*输出：*

```
值为：123.456000
值为：789
```

## 27.2 动态内存分配：数组

编写一个程序，为包含五个 `double` 的数组动态分配空间。使用 `for` 循环设置并打印所有数组元素。之后释放内存：

```
#include 
#include 
int main(void)
{
// 为 5 个 double 分配空间
double *p = malloc(5 * sizeof(double));
if (p)
{
printf("值为：\n");
for (int i = 0; i < 5; i++)
{
p[i] = i;
printf("%.2f ", p[i]);
}
}
free(p);
}
```

*输出：*

```
值为：
0.00 1.00 2.00 3.00 4.00
```

## 27.3 动态内存调整大小

编写一个程序，为包含五个整数的数组动态分配内存，然后将分配的内存块调整为容纳十个整数。之后释放内存：

```
#include 
#include 
int main(void)
{
int *p = malloc(5 * sizeof(int));
if (p)
{
printf("已分配 %zu 字节。\n", 5 * sizeof(int));
}
int *pnew = realloc(p, 10 * sizeof(int));
if (pnew)
{
printf("正在调整分配的内存大小...\n");
printf("内存块现在长度为 %zu 字节。\n", 10 * sizeof(int));
// 调整大小成功，释放 realloc 返回的指针
free(pnew);
}
else
{
// 调整大小失败，释放原始指针
free(p);
}
}
```

*输出：*

```
已分配 20 字节。
正在调整分配的内存大小...
内存块现在长度为 40 字节。
```

## 27.4 自动存储与分配存储

编写一个程序，定义两个变量。第一个变量具有自动存储期，第二个变量具有分配存储期：

```
#include 
#include 
int main(void)
{
int x = 123;
printf("具有自动存储期的变量：%d\n", x);
int *p = malloc(sizeof(int));
printf("具有分配存储期的变量：%p\n", (void *)p);
free(p); // 在此处手动释放 p
} // x 在此处自动释放
```

*输出：*

```
具有自动存储期的变量：123
具有分配存储期的变量：0x555fd1ec16b0
```