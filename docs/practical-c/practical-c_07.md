# 7. 动态数组

C 语言中数组的大小在编译时就已经确定。在上一章中，你学习了如何定义动态分配的 C 字符串，即字符数组。在本章中，你将看到如何在运行时定义任意类型的数组。如果你还没有阅读第 6 章，我建议你快速浏览一遍，以便将其作为本章的参考。

话虽如此，这并不意味着你可以立即将第 6 章的字符串函数和宏转换为适用于任意元素类型，因为这种转换会立即遇到两个障碍：

*   C 字符串以空字符结尾，而其他类型的数组没有等效的结束元素（尽管你可以引入一个）。
*   数组元素的大小（以字节为单位）取决于其类型。因此，数组元素可以是任意大小。

但是，经过一些调整，你可以将用于字符串的通用设计策略迁移到所有数组。

## 数组分配与释放

与字符串类似，你需要定义一个包含所有数组参数的结构体，以及用于操作此类结构体的宏（参见代码清单 7-1）。

```
1\. typedef struct Dar Dar;
2\. struct Dar {
3\.   Dar    *up;   // 栈中高一层级
4\.   Dar    *down; // 栈中低一层级
5\.   size_t size;  // 数组元素的大小
6\.   size_t n;     // 数组中元素的数量
7\.   Dar    **stack_p;
8\.   };
9.
10\. #define DAR_setup {       \
11\.   Dar *dar_stack = NULL;
12.
13\. #define DAR_get_len(ar) ({                                   \
14\.   void *_ar = ar;                                            \
15\.   size_t _len = 0;                                           \
16\.   if (_ar) _len = ((Dar *)((void *)(_ar) - sizeof(Dar)))->n; \
17\.   _len;                                                      \
18\.   })
19\. #define DAR_list() dar_list(dar_stack)
20\. #define DAR_new(var, ne) dar_new(&dar_stack, sizeof(var), ne)
21\. #define DAR_new_a(ar, ne) dar_new(&dar_stack, sizeof(*(ar)), ne)
22\. #define DAR_release(array) dar_release(&(array))
23\. #define DAR_release_all() dar_release_all(&(dar_stack))
24.
25\. // 最后执行的宏
26\. #define DAR_dismantle           \
27\.   dar_release_all(&dar_stack);  \
28\.   }
代码清单 7-1.
动态数组的机制
```

如果你将代码清单 7-1 与展示动态分配字符串的结构体和宏的代码清单 6-1 进行比较，你会注意到一些显著差异。

`Str` 结构体有一个提供已分配块大小的组件，而 `Dar` 有两个组件，分别提供数组元素的大小和数量。

除了将 `STR` 替换为 `DAR`（顺便提一下，它代表动态数组）之外，代码清单 7-1 和 6-1 之间的唯一区别在于分配新数组的宏。这有两个原因：首先，你可以用一个现有字符串初始化一个新的动态字符串，但对于数组则不能这样做；其次，所有字符串都是相同类型（即 `char` 数组），而数组则不然。

### 分配数组

代码清单 7-2 展示了 `dar_new()` 函数。

```
1\. //--------------------------------------------------------------------- dar_new
2\. void *dar_new(Dar **dar_stack_p, size_t el_size, size_t n_el) {
3\. #if DAR_LOG
4\.   printf("=== dar_new: %p %zu %zu",
5\.       *dar_stack_p, el_size, n_el);
6\. #endif
7.
8\.   // 计算所需内存块的大小并分配它。
9\.   size_t size = sizeof(Dar) + el_size * n_el;
10\.   void *blk = calloc(size, 1);
11\.   if (blk == NULL) {
12\.     char mess[40];
13\.     sprintf(mess, "dar_new: Failed to allocate %zu bytes", size);
14\.     DAR_crash(mess);                                                     // -->
15\.     }
16.
17\.   // 计算要返回的地址。
18\.   void *array = blk + sizeof(Dar);
19.
20\.   // 将块地址推入 dar 栈。
21\.   Dar *new_dar = (Dar *)blk;
22\.   new_dar->up = NULL;
23\.   new_dar->down = *dar_stack_p;
24\.   new_dar->size = el_size;
25\.   new_dar->n = n_el;
26\.   new_dar->stack_p = dar_stack_p;
27\.   if (*dar_stack_p != NULL) (*dar_stack_p)->up = new_dar;
28\.   *dar_stack_p = new_dar;
29.
30\. #if DAR_LOG
31\.   printf(" --> %p (%p) %ul %ul\n", *dar_stack_p, array, *dar_stack_p, array);
32\. #endif
33\.   return array;
34\.   } // dar_new
代码清单 7-2.
dar_new()
```

在第 10 行使用 `calloc()` 而不是 `malloc()` 确保了新分配的数组被清零。第 18 行设置了实际数组的地址，使其紧跟在用于存储 `Dar` 结构的空间之后。在第 21 到 26 行初始化 `Dar` 结构后，在第 27 和 28 行将其推入数组栈。这相当直接。

要执行该函数，你可以选择两个宏。第一个宏 `DAR_new()`（如代码清单 7-1 的第 20 行所示）使用其第一个参数来计算数组元素的大小，以便将其传递给 `dar_new()`。其主要目的是对调用程序“隐藏”数组栈指针。第二个宏 `DAR_new_a()` 允许你创建一个与现有数组类型相同且位于同一栈上的新数组。

在第 14 行调用的宏 `DAR_crash()` 定义如下：

```
#define DAR_crash(e) dar_crash(e, __FILE__, __LINE__)
```

代码清单 7-3 展示了函数 `dar_crash()`，它与代码清单 6-3 中展示的 `str_crash()` 几乎相同。

```
//------------------------------------------------------------------- dar_crash
void *dar_crash(char *e, char *file, int line) {
fprintf(stderr, "DAR error \"%s\" (file %s; line %d)\n", e, file, line);
fflush(stderr);
abort();
return NULL;
} // dar_crash
代码清单 7-3.
dar_crash()：报告灾难性问题
```

以下是你如何使用 `DAR_new()` 来分配一个包含四个 `double` 的数组：

```
double d;
double *dd = DAR_new(d, 4);
```

如果你不想仅仅为了分配数组而定义一个 `double` 变量，并且手头没有其他 `double` 变量，你也可以这样写：

```
double *dd = DAR_new((double)0, 4);
```

如前所述，你也可以使用宏 `DAR_new_a()`（如代码清单 7-1 的第 21 行所示）来分配一个新数组，该宏使用你所需类型的现有数组的地址。例如，如果 `dd` 是一个 `double` 数组（无论是在编译时定义还是如上所示动态定义），你可以按如下方式定义另一个 `double` 数组：

```
double *ddd = DAR_new_a(dd, 10);
```

请注意，即使数组地址是 `NULL`，该宏也能工作，因为 `sizeof()` 不执行任何内存访问。这意味着你也可以像下面这样调用该宏，尽管我不确定你为什么要这样做，因为使用 `DAR_new()` 更简单：

```
double *ddd = DAR_new_a((double *)NULL, 10);
```



### 释放数组

当不再需要某个数组时，你可以通过调用宏 `DAR_release()` 来释放其占用的内存，该宏的唯一参数就是该数组：

```
#define DAR_release(array) dar_release((void **)&(array))
```

清单 7-4 展示了 `dar_release()` 函数。

```
1\. //----------------------------------------------------------------- dar_release
2\. void dar_release(void **array_p) {
3\.   void *array = *array_p;
4\.   if (array == NULL) return;                                              //-->
5\.   Dar *dar = (Dar *)(array - sizeof(Dar));
6\. #if DAR_LOG
7\.   printf("=== dar_release: %p %p %zu %zu\n", *dar->stack_p, dar,
8\.       dar->size, dar->n);
9\. #endif
10.
11\.   Dar *up = dar->up;
12\.   Dar *down = dar->down;
13\.   if (up == NULL) { // dar 位于栈顶
14\.     if (down == NULL) {
15\.       *dar->stack_p = NULL; // 栈中没有其他数组
16\.       }
17\.     else {
18\.       *dar->stack_p = down;
19\.       down->up = NULL;
20\.       }
21\.     }
22\.   else if (down == NULL) { // dar 位于栈底
23\.     up->down = NULL;
24\.     }
25\.   else { // dar 位于栈中间
26\.     up->down = down;
27\.     down->up = up;
28\.     }
29\.   free(dar);
30\.   *array_p = NULL; // 强制在再次使用时导致崩溃
31\.   } // dar_release
清单 7-4.
dar_release()
```

`dar_release()` 的唯一参数是调用程序中变量的地址，该变量保存着已分配数组（即其第一个元素）的地址。如果函数原型是

```
void dar_hypothetical_release(void *array);
```

那么宏将会是

```
DAR_hypothetical_release(array) dar_hypothetical_release(array)
```

编译器会在函数内部创建变量 `array`，并将已分配数组的地址复制到其中，然后你就可以用这个地址来释放已分配的内存。那么，为什么要费事地传递变量地址而不是其内容呢？唯一的原因是为了能够在函数内部重置调用程序中的变量。这一点在清单 7-4 的第 31 行实现，这样调用程序就会“忘记”数组在释放前所在的位置（除非你将变量复制到了其他地方）。

释放已分配的内存块并不会改变其中包含的数据。只有后续的分配操作才会修改它。因此，如果你在释放后访问该内存块，它在一段不确定的时间内仍然会包含有效（或部分有效）的数据。我并不是说你会有意这样做，但这可能是由于程序中的 bug 导致的。而且由于部分数据可能仍然有效，你可能会发现很难定位这个 bug，它会偶尔且不可预测地出现。通过重置原本保存已分配内存块地址的变量，你可以让这种 bug 变得更容易预测，因为它会导致程序崩溃。而更容易预测的 bug 也更容易修复。

第 5 行的检查确保你不会试图释放一个已经释放过或从未分配过的数组。它只能保护你免受同一数组的多次释放，因为如前所述，你在调用程序中重置了它的地址。

该函数与 `str_release()` 几乎相同（参见清单 6-4）。如果你还没有阅读第 6 章，我建议你至少看一下专门介绍 `str_release()` 的部分。你会发现它有助于完全理解 `dar_release()` 的工作原理。

如果你想释放所有动态数组，而不是为每个数组分别调用 `DAR_release()`，你应该使用

```
#define DAR_release_all() dar_release_all(&(dar_stack))
```

清单 7-5 展示了 `dar_release_all()` 函数。

```
//------------------------------------------------------------- dar_release_all
void dar_release_all(Dar **stk_p) {
#if STR_LOG
printf("=== dar_release_all\n");
#endif
if (stk_p != NULL) {
while (*stk_p != NULL) {
Dar *p = *stk_p;
*stk_p = (*stk_p)->down;
memset(p, 0, sizeof(Dar) + p->size * p->n);
free(p);
}
}
} // dar_release_all
清单 7-5.
dar_release_all()
```

请注意，由于函数参数是指向栈指针的指针，一旦你完成了 `while` 循环，就会自动将调用程序中的栈指针设置为 `NULL`。

清单 7-1 还包含了宏 `DAR_get_len(ar)`，用于获取数组的长度（第 13 到 18 行）。要列出栈的内容，你可以使用以下宏：

```
#define DAR_list() dar_list(dar_stack)
```

清单 7-6 展示了 `dar_list()` 函数。

```
//-------------------------------------------------------------------- dar_list
void dar_list(Dar *stk) {
if (!stk) printf("Nothing to list\n");
while (stk != NULL) {
printf("%p %zu %zu\n", stk, stk->size, stk->n);
stk = stk->down;
}
} // dar_list
清单 7-6.
dar_list()
```

`dar_list()` 比动态字符串对应的 `str_list()`（参见清单 6-6）简单得多。这是因为 `dar_list()` 只打印数组的元数据（地址、元素大小和元素数量），而 `str_list()` 还会打印字符串本身。`dar_list()` 无法打印数组的内容，因为它不知道数组的类型。不幸的是，C 语言不允许你保存和检索变量的类型。

清单 7-7 展示了一些分配和释放的示例。

```
printf("------- Example of allocation and release\n");
DAR_setup;
int i;
printf("ii:\t");
int *ii = DAR_new(i, 20);
float f;
printf("ff:\t");
float *ff = DAR_new(f, 10);
printf("dd:\t");
double *dd = DAR_new((double)0, 4);
printf("ddd:\t");
double *ddd = DAR_new_a(dd, 10);
printf("iii:\t");
int *iii = DAR_new_a(ii, 15);
char c;
printf("cc:\t");
char *cc = DAR_new(c, 50);
printf("iiii:\t");
int **iiii = DAR_new(ii, 3);
printf("\nDAR_list:\n");
DAR_list();
printf("\ndd:\t");
DAR_release(dd);
printf("ff:\t");
DAR_release(ff);
printf("ii:\t");
DAR_release(ii);
printf("cc:\t");
DAR_release(cc);
printf("iii:\t");
DAR_release(iii);
printf("\nDAR_list:\n");
DAR_list();
printf("\niiii:\t");
DAR_release(iiii);
printf("ddd:\t");
DAR_release(ddd);
printf("iii:\t");
DAR_release(iii);
printf("\n\nDAR_list:\n");
DAR_list();
DAR_dismantle;
清单 7-7.
分配与释放示例
```

清单 7-8 展示了执行清单 7-7 中代码时生成的输出。

```
------- Example of allocation and release
ii:   === dar_new: (nil) 4 20 --> 0x789010 (0x789038)
ff:   === dar_new: 0x789010 4 10 --> 0x789090 (0x7890b8)
dd:   === dar_new: 0x789090 8 4 --> 0x7890f0 (0x789118)
ddd:  === dar_new: 0x7890f0 8 10 --> 0x789140 (0x789168)
iii:  === dar_new: 0x789140 4 15 --> 0x7891c0 (0x7891e8)
cc:   === dar_new: 0x7891c0 1 50 --> 0x789230 (0x789258)
iiii: === dar_new: 0x789230 8 3 --> 0x7892a0 (0x7892c8)
DAR_list:
0x7892a0 8 3
0x789230 1 50
0x7891c0 4 15
0x789140 8 10
0x7890f0 8 4
0x789090 4 10
0x789010 4 20
dd:   === dar_release: 0x7892a0 0x7890f0 8 4
ff:   === dar_release: 0x7892a0 0x789090 4 10
ii:   === dar_release: 0x7892a0 0x789010 4 20
cc:   === dar_release: 0x7892a0 0x789230 1 50
iii:  === dar_release: 0x7892a0 0x7891c0 4 15
DAR_list:
0x7892a0 8 3
0x789140 8 10
iiii: === dar_release: 0x7892a0 0x7892a0 8 3
ddd:  === dar_release: 0x789140 0x789140 8 10
iii:
DAR_list:
Nothing to list
清单 7-8.
分配与释放示例——输出
```



### 多栈操作

你可以在同一个函数内创建不同的栈，并同时对它们进行操作，如代码清单 7-9 和 7-10 所示。

```
1\. printf("\n------- 多栈示例\n");
2\. printf("=== 设置栈 1\n");
3\. DAR_setup; // 第一个栈
4.
5\. printf("ii_1 (栈 1):\t");
6\. int *ii_1 = DAR_new((int)0, 10);
7.
8\. printf("dd_1 (栈 1):\t");
9\. double *dd_1 = DAR_new((double)0, 8);
10.
11\. printf("\n=== 设置栈 2\n");
12\. DAR_setup; // 第二个栈
13.
14\. printf("ff_2 (栈 2):\t");
15\. float *ff_2 = DAR_new((float)0, 7);
16.
17\. printf("ff_1 (栈 1):\t");
18\. float *ff_1 = DAR_new_dar(ii_1, (float)0, 5);
19.
20\. printf("cc_2 (栈 2):\t");
21\. float *cc_2 = DAR_new_dar(ff_2, (char)0, 6);
22.
23\. printf("\nDAR_list_dar (栈 1):\n");
24\. DAR_list_dar(dd_1);
25.
26\. printf("dd_1 (栈 1):\t");
27\. DAR_release(dd_1);
28.
29\. printf("\nDAR_list (栈 2):\n");
30\. DAR_list();
31.
32\. printf("\n=== 拆除栈 2\n");
33\. DAR_dismantle; // 第二个栈
34.
35\. printf("\nDAR_list (栈 1):\n");
36\. DAR_list();
37.
38\. printf("\n=== 拆除栈 1\n");
39\. DAR_dismantle; // 第一个栈
代码清单 7-9.
多数组栈示例
```

你在代码清单 7-9 的第 3 行设置了一个“外部”栈，在第 12 行设置了一个“内部”栈。在第 33 行拆除内部栈之前，你可以在任一栈上创建和移除数组。

请注意，当同时有多个栈处于活动状态时，每次拆除操作会自动应用于你最后设置的那个栈。为了清晰起见，你可以像下面的示例那样使用缩进：

```
DAR_setup;                        // 设置栈 1
..使用栈 1..
DAR_setup;                      // 设置栈 2
..使用栈 1 和 2..
DAR_setup;                    // 设置栈 3
..使用栈 1、2 和 3..
DAR_dismantle;              // 拆除栈 3
DAR_setup;                    // 设置栈 4
..使用栈 1、2 和 4..
DAR_dismantle;              // 拆除栈 4
..使用栈 1 和 2..
DAR_dismantle;                // 拆除栈 2
..使用栈 1..
DAR_dismantle;                  // 拆除栈 1
```

如你所见，在代码清单 7-9 的第 18 行和第 26 行，尽管最内层（即默认）栈是栈 2，但你分别分配和释放了链接到栈 1 的数组。不过，你只能将新数组推入到非空的外部栈。这是因为你需要能够将标识栈的数组地址传递给 `DAR_new_dar()`。例如，在代码清单 7-9 的第 18 行，你使用 `ii_1` 来告知 `DAR_new_dar()`，新的浮点数数组将被推入到栈 1。

代码清单 7-10 展示了代码清单 7-9 中语句的输出。

```
------- 多栈示例
=== 设置栈 1
ii_1 (栈 1): === dar_new: (nil) 4 10 --> 0x1483090 (0x14830b8)
dd_1 (栈 1): === dar_new: 0x1483090 8 8 --> 0x14831c0 (0x14831e8)
=== 设置栈 2
ff_2 (栈 2): === dar_new: (nil) 4 7 --> 0x14832a0 (0x14832c8)
ff_1 (栈 1): === dar_new_dar: 0x14830b8 4 5
=== dar_new: 0x14831c0 4 5 --> 0x14830f0 (0x1483118)
cc_2 (栈 2): === dar_new_dar: 0x14832c8 1 6
=== dar_new: 0x14832a0 1 6 --> 0x14832f0 (0x1483318)
DAR_list_dar (栈 1):
0x14830f0 4 5
0x14831c0 8 8
0x1483090 4 10
dd_1 (栈 1): === dar_release: 0x14830f0 0x14831c0 8 8
DAR_list (栈 2):
0x14832f0 1 6
0x14832a0 4 7
=== 拆除栈 2
DAR_list (栈 1):
0x14830f0 4 5
0x1483090 4 10
=== 拆除栈 1
代码清单 7-10.
多数组栈示例——输出
```

用于扩展和列出非默认栈的两个宏如下：

```
#define DAR_new_dar(ar, var, ne) dar_new_dar((void *)(ar), sizeof(var), ne)
#define DAR_list_dar(ar) dar_list_dar((void *)(ar))
```

`dar_new_dar()`（见代码清单 7-11）和 `dar_list_dar()`（见代码清单 7-12）这两个函数相当简单，因为你只需要它们分别调用 `dar_new()` 和 `dar_list()`。

```
//----------------------------------------------------------------- dar_new_dar
void *dar_new_dar(void *ar, size_t el_size, size_t n_el) {
#if DAR_LOG
printf("=== dar_new_dar: %p %zu %zu\n", ar, el_size, n_el);
#endif
void *array = NULL;
if (ar) {
Dar *dar_p = ar - sizeof(Dar);
array = dar_new(dar_p->stack_p, el_size, n_el);
}
return array;
} // dar_new_dar
代码清单 7-11.
dar_new_dar()
```

```
//---------------------------------------------------------------- dar_list_dar
void dar_list_dar(void *ar) {
if (ar) {
Dar *dar_p = ar - sizeof(Dar);
dar_list(*dar_p->stack_p);
}
else {
printf("没有内容可列出\n");
}
} // dar_list_dar
代码清单 7-12.
dar_list_dar()
```



## 更改数组大小

一旦能够动态分配数组，你的第一个愿望很可能是能够扩展它们。

遗憾的是，你无法简单地向现有数组添加元素。对于运行时分配的数组，你可以做的是创建一个新的、更大的数组，将原始数组的元素复制进去，然后释放不再需要的较小数组。

显然，只有在没有将原始数组和/或其一个或多个元素的地址存储在某个变量中时，才能执行此类操作；否则，当你访问已释放回堆（并可能已重新分配）的内存位置时，很可能会造成混乱。

清单 7-13 展示了 `dar_resize()` 函数，它允许你将数组的元素移动到一个不同大小的数组中。

```
1\. //------------------------------------------------------------------ dar_resize
2\. void dar_resize(void **ar1_p, int i1, int n1, int i2, size_t n2) {
3\. #if DAR_LOG
4\.   printf("=== dar_resize: %p %d %d %d %zu\n", *ar1_p, i1, n1, i2, n2);
5\. #endif
6\.   if (!*ar1_p) {
7\.     char mess[50];
8\.     sprintf(mess, "dar_resize: input array pointer is null");
9\.     DAR_crash(mess);                                                     // -->
10\.     }
11\.   if (i2 = n2) {
12\.     char mess[50];
13\.     sprintf(mess, "dar_resize: output (%d..%zu) invalid", i2, n2);
14\.     DAR_crash(mess);                                                     // -->
15\.     }
16\.   void *ar1 = *ar1_p;
17\.   Dar *dar1_p = ar1 - sizeof(Dar);
18\.   if (!n1) n1 = dar1_p->n - i1;
19\.   if (i1 = dar1_p->n) {
20\.     char mess[50];
21\.     sprintf(mess, "dar_resize: input (%d..%d) invalid", i1, i1 + n1 - 1);
22\.     DAR_crash(mess);                                                     // -->
23\.     }
24\.   if (n1 > n2 - i2) {
25\.     char mess[50];
26\.     sprintf(mess, "dar_resize: from %d bytes to %zu", n1, n2 - i2);
27\.     DAR_crash(mess);                                                     // -->
28\.     }
29\.   size_t size = dar1_p->size;
30\.   void *ar2 = dar_new(dar1_p->stack_p, size, n2);
31\.   (void)memcpy(ar2 + i2 * size, ar1 + i1 * size, n1 * size);
32\.   dar_release(ar1_p);
33\.   *ar1_p = ar2;
34\.   } // dar_resize
清单 7-13.
dar_resize()
```

四个数值参数的用法最好通过图表来说明（见图 7-1）。

![A372471_1_En_7_Fig1_HTML.jpg](img/A372471_1_En_7_Fig1_HTML.jpg)

图 7-1.

将元素移动到新数组

图 7-1 展示了以下调用的结果：

```
dar_resize(&array1, 2, 3, 0, 6);
```

`array1` 是图 7-1 上半部分所示的长度为 8 的数组。`dar_resize()` 分配一个长度为 6 (`n2`) 的数组，并将 `array1` 中从元素 2 (`i1`) 开始的三个元素 (`n1`) 复制到新数组中从元素 0 (`i2`) 开始的位置。之后，它释放 `array1` 并将其替换为新数组。

`dar_resize()` 的大部分代码用于检查输入参数：第 6 行检查输入数组的地址是否为 `NULL`；第 11 行检查输出索引和数组大小；第 19 行检查输入索引和元素数量；第 24 行检查输入范围是否适合从指定位置放入输出数组。

第 18 行实现了该函数的一个特性：如果将 `n1` 设置为 0，`dar_resize()` 会自动将其设置为最大值，从而复制从 `i1` 到数组末尾的范围。

第 30 行分配新数组，其元素大小与原始数组相同（在第 29 行获取）。

在第 31 行，你将所有必要的元素从输入数组复制到输出数组。通过使用 `memcpy()`，你可以以最高效的方式完成此操作。请注意，你不需要知道数组的类型，只需要知道每个元素占用多少字节。第一个参数是目标地址，通过将第 30 行分配的数组地址（即 `ar2`）加上每个数组元素占用的字节数（即第 29 行计算的 `size`）乘以指定的目标偏移量（即 `i2`）得到。`memcpy()` 的第二个参数的计算方式与第一个类似，但针对原始数组（即 `ar1`），偏移量为 `i1`。最后，通过将要移动的元素数量（即 `n1`）乘以每个元素的大小（即 `size`）来计算 `memcpy()` 的第三个参数。

此操作保证有效，因为 C99 标准规定 C 编译器必须将数组元素紧密打包在一起，不得为达到字对齐而添加任何填充。如果数组元素之间存在间隙，则要复制的内存量将取决于计算机的字长，甚至可能取决于编译器。

一旦你构建了 `ar2`，使其从位置 `i2` 开始包含 `ar1` 中从元素 `i1` 开始的 `n1` 个元素，你就在第 32 行释放了 `ar1`。然后，在第 33 行，你在调用程序中将 `ar1`（已失效）的地址替换为 `ar2` 的地址。

第 32 行释放原始数组的操作必须发生在第 33 行将其替换为新数组之前。这是合理的，因为否则你将会释放刚刚分配的数组。

要使用 `dar_resize()`，你可以调用以下两个宏之一：

```
#define DAR_resize(ar, i1, n1, i2, n2) \
dar_resize((void **)&(ar), i1, n1, i2, n2)
#define DAR_extend(ar, nn) dar_resize((void **)&(ar), 0, 0, 0, nn);
```

第一个宏允许你根据需要设置所有参数，而第二个宏则将数组替换为具有相同类型和内容的更大数组。

清单 7-14 展示了一些数组大小调整的示例。

```
printf("\n------- Examples of array resizing\n");
DAR_setup;
int *int1 = DAR_new((int)0, 10);
for (int k = 0; k < 10; k++) int1[k] = k + 100;
for (int k = 0; k < 10; k++) printf("%4d", int1[k]);
printf("\n\n");
printf("Extend to 12\n");
DAR_extend(int1, 12);
for (int k = 0; k < 12; k++) printf("%4d", int1[k]);
printf("\n\n");
printf("Reduce to 9 and copy 5 elements from old [3] to new [4]\n");
DAR_resize(int1, 3, 5, 4, 9);
for (int k = 0; k < 9; k++) printf("%4d", int1[k]);
printf("\n\n");
printf("Reduce to 3 but keep the last element at the end\n");
DAR_resize(int1, 8, 1, 2, 3);
for (int k = 0; k < 3; k++) printf("%4d", int1[k]);
printf("\n\n");
char *c1 = DAR_new((char)0, 10);
sprintf(c1, "abcdefghi");
printf("%s\n\n", c1);
printf("Reduce to 6 and copy the last 6 elements\n");
DAR_resize(c1, strlen(c1) - 5, 6, 0, 6);
printf("%s\n\n", c1);
printf("DAR_list:\n");
DAR_list();
DAR_dismantle;
清单 7-14.
数组大小调整示例
```

清单 7-15 展示了执行清单 7-14 中代码时生成的输出。

```
------- Examples of array resizing
=== dar_new: (nil) 4 10 --> 0xba0090 (0xba00b8)
100 101 102 103 104 105 106 107 108 109
Extend to 12
=== dar_resize: 0xba00b8 0 0 0 12
=== dar_new: 0xba0090 4 12 --> 0xba0330 (0xba0358)
=== dar_release: 0xba0330 0xba0090 4 10
100 101 102 103 104 105 106 107 108 109   0   0
Reduce to 9 and copy 5 elements from old [3] to new [4]
=== dar_resize: 0xba0358 3 5 4 9
=== dar_new: 0xba0330 4 9 --> 0xba0090 (0xba00b8)
=== dar_release: 0xba0090 0xba0330 4 12
0   0   0   0 103 104 105 106 107
Reduce to 3 but keep the last element at the end
=== dar_resize: 0xba00b8 8 1 2 3
=== dar_new: 0xba0090 4 3 --> 0xba02f0 (0xba0318)
=== dar_release: 0xba02f0 0xba0090 4 9
0   0 107
=== dar_new: 0xba02f0 1 10 --> 0xba0390 (0xba03b8)
abcdefghi
Reduce to 6 and copy the last 6 elements
=== dar_resize: 0xba03b8 4 6 0 6
=== dar_new: 0xba0390 1 6 --> 0xba03d0 (0xba03f8)
=== dar_release: 0xba03d0 0xba0390 1 10
efghi
DAR_list:
0xba03d0 1 6
0xba02f0 4 3
清单 7-15.
数组大小调整示例——输出
```



## 数组复制与拷贝

这个过程很简单，因为 `dar_resize()` 已经完成了制作数组副本所需的一切工作。

你只需为 `dar_resize()` 添加一个新参数，用于指示新数组地址的存储位置，然后对该函数进行少量修改即可。

新的函数原型如下：

```
void dar_resize(void **ar1_p, int i1, int n1, void **ar2_p, int i2, size_t n2);
```

然后，将清单 7-13 的第 32 和 33 行替换为以下代码：

```
if (ar2_p) {
*ar2_p = ar2;
}
else {
dar_release(ar1_p);  // 原第 32 行
*ar1_p = ar2;        // 原第 33 行
}
```

是不是很简单？

更新 `dar_resize()` 后，你需要相应地修改调整大小的宏：

```
#define DAR_extend(ar, nn) dar_resize((void **)&(ar), 0, 0, NULL, 0, nn);
#define DAR_resize(ar, i1, n1, i2, n2) \
dar_resize((void **)&(ar), i1, n1, NULL, i2, n2)
```

并且，显然，你需要定义新的宏来执行复制操作，同时保持原始数组不变：

```
#define DAR_clone(ar1, ar2) dar_resize((void **)&(ar1), 0, 0, \
(void **)&(ar2), 0, 0);
#define DAR_copy(ar1, i1, n1, ar2, i2, n2)                     \
dar_resize((void **)&(ar1), i1, n1, (void **)&(ar2), i2, n2)
```

注意到什么了吗？

`DAR_clone()` 将 `0` 作为最后一个参数传递给 `dar_resize()`。这是必要的，因为 `DAR_clone()` 不知道 `ar1`（因此也不知道 `ar2`）有多少个元素。这迫使你对 `dar_resize()` 再做一个小改动：在清单 7-13 的第 11 行，只有当 `n2 < 0` 时程序才会崩溃，而不是当 `n2 <= 0` 时；然后，如果 `n2` 为零，在第 23 行之后，将其设置为原始数组的元素数量。

为避免混淆，清单 7-16 展示了 `dar_resize()` 的最终版本。更新或新增的行用 at 符号（`@`）标记。

```
. //------------------------------------------------------------------ dar_resize
@ void dar_resize(void **ar1_p, int i1, int n1,
@     void **ar2_p, int i2, size_t n2) {
. #if DAR_LOG
.   printf("=== dar_resize: %p %d %d %d %zu\n", *ar1_p, i1, n1, i2, n2);
. #endif
.   if (!*ar1_p) {
.     char mess[50];
.     sprintf(mess, "dar_resize: 输入数组指针为空");
.     DAR_crash(mess);                                                     // -->
.     }
@   if (i2 < 0 || (n2 > 0 && i2 >= n2)) {
.     char mess[50];
.     sprintf(mess, "dar_resize: 输出 (%d..%zu) 无效", i2, n2);
.     DAR_crash(mess);                                                     // -->
.     }
.   void *ar1 = *ar1_p;
.   Dar *dar1_p = ar1 - sizeof(Dar);
.   if (!n1) n1 = dar1_p->n - i1;
.   if (i1 < 0 || i1 + n1 > dar1_p->n) {
.     char mess[50];
.     sprintf(mess, "dar_resize: 输入 (%d..%d) 无效", i1, i1 + n1 - 1);
.     DAR_crash(mess);                                                     // -->
.     }
@   if (!n2) n2 = dar1_p->n;
.   if (n1 > n2 - i2) {
.     char mess[50];
.     sprintf(mess, "dar_resize: 从 %d 字节到 %zu", n1, n2 - i2);
.     DAR_crash(mess);                                                     // -->
.     }
.   size_t size = dar1_p->size;
.   void *ar2 = dar_new(dar1_p->stack_p, size, n2);
.   (void)memcpy(ar2 + i2 * size, ar1 + i1 * size, n1 * size);
@   if (ar2_p) {
@     *ar2_p = ar2;
@     }
@   else {
.     dar_release(ar1_p);
.     *ar1_p = ar2;
@     }
.   } // dar_resize
清单 7-16.
dar_resize()——最终版本
```

需要说明的是，`(n2 > 0 && i2 >= n2)` 外面的括号是不必要的，因为 `&&` 的优先级高于 `||`，但 Eclipse 总是烦人地建议我们加上它们。

无论如何，如果你想移动数组内一组连续元素并清除其余部分，这个改动也很有用：

```
dar_resize((void **)&(ar), i1, n1, NULL, i2, 0);
```

或者保留一个范围并清除其余部分：

```
dar_resize((void **)&(ar), i1, n1, NULL, i1, 0);
```

清单 7-17 展示了一些数组复制的示例。

```
//------- 数组复制示例
printf("\n------- 数组复制示例\n");
DAR_setup;
int *int1 = DAR_new((int)0, 10);
for (int k = 0; k < DAR_get_len(int1); k++) int1[k] = k + 100;
for (int k = 0; k < DAR_get_len(int1); k++) printf("%4d", int1[k]);
printf("\n\n");
printf("克隆:\n");
int *int2 = NULL;
DAR_clone(int1, int2);
for (int k = 0; k < DAR_get_len(int2); k++) printf("%4d", int2[k]);
printf("\n\n");
int *int3 = NULL;
printf("从旧数组 [3] 复制 5 个元素到新数组 [4]\n");
DAR_copy(int1, 3, 5, int3, 4, 0);
for (int k = 0; k < DAR_get_len(int3); k++) printf("%4d", int3[k]);
printf("\n\n");
printf("DAR_list:\n");
DAR_list();
DAR_dismantle;
清单 7-17.
数组复制示例
```

清单 7-18 展示了执行清单 7-17 中代码时生成的输出。

```
------- 数组复制示例
=== dar_new: (nil) 4 10 --> 0xac4010 (0xac4038)
100 101 102 103 104 105 106 107 108 109
克隆:
=== dar_resize: 0xac4038 0 0 0 0
=== dar_new: 0xac4010 4 10 --> 0xac4070 (0xac4098)
100 101 102 103 104 105 106 107 108 109
从旧数组 [3] 复制 5 个元素到新数组 [4]
=== dar_resize: 0xac4038 3 5 4 0
=== dar_new: 0xac4070 4 10 --> 0xac40d0 (0xac40f8)
0   0   0   0 103 104 105 106 107   0
DAR_list:
0xac40d0 4 10
0xac4070 4 10
0xac4010 4 10
清单 7-18.
数组复制示例——输出
```



## 选择数组元素

能够从数组中挑选出所有满足特定条件的元素，这难道不是很有用吗？例如，指针数组中的所有 `NULL` 元素，或者所有值大于给定阈值的元素？

我在其他地方没见过这样的函数，但无论它是否存在，我们都将在这里实现它。

第一步，也是更简单的一步，是统计这类元素的数量。清单 7-19 中展示的 `dar_count_matches()` 函数正是完成此任务的。

```
//----------------------------------------------------------- dar_count_matches
int dar_count_matches(void *ar, int (*fun)(void *)) {
int kount = 0;
if (ar) {
Dar *dar = (Dar *)(ar - sizeof(Dar));
for (int k = 0; k n; k++) {
kount += (*fun)(&ar[k * dar->size]);
}
}
return kount;
} // dar_count_matches
清单 7-19.
dar_count_matches()
```

第一个参数是数组地址，第二个参数是一个函数的地址，该函数接受一个数组元素，如果元素匹配则返回 `1`。

该函数无需知道数组类型即可工作，因为它使用元素大小来计算每个元素的地址，然后将其映射为 `(void *)`。

例如，假设你有一个名为 `ar1` 的结构体数组，定义如下：

```
typedef struct a_t {
int value;
} a_t;
```

并且你想要统计所有值大于 `3` 但小于 `6` 的元素。回调函数将如下所示：

```
int match1(void *el_p) {
a_t *e_p = el_p;
return (e_p->value > 3 && e_p->value < 6);
}
```

你可以像这样调用 `dar_count_matches()`：

```
int n_matches = dar_count_matches(ar1, match1);
```

既然你已经知道如何统计匹配项，那么将它们保存到数组中就很简单了。你只需要使用 `dar_count_matches()` 来了解索引数组需要有多少个元素。

清单 7-20 展示了 `dar_index_matches()` 函数。

```
//----------------------------------------------------------- dar_index_matches
int *dar_index_matches(void *ar, int (*fun)(void *)) {
int *ind = NULL;
if (ar) {
Dar *dar_p = (Dar *)(ar - sizeof(Dar));
int n_ind = dar_count_matches(ar, fun);
ind = dar_new(dar_p->stack_p, sizeof((int)0), n_ind);
int i = 0;
for (int k = 0; k n; k++) {
if ((*fun)(&ar[k * dar_p->size])) ind[i++] = k;
}
}
return ind;
} // dar_index_matches
清单 7-20.
dar_index_matches()
```

当你执行回调时，编译器会对 `dar_count_matches()` 和 `dar_index_matches()` 都发出警告。它显示：

```
dereferencing 'void *' pointer [enabled by default]
```

这是因为 `ar` 被定义为 `(void *)` 类型。那么，`ar[k * dar_p->size]` 就是 `void` 类型。你知道它并非如此，但编译器不知道。无论如何，你只需要数组元素的地址，以便将其传递给回调函数。

如果你在 `&` 和 `ar[]` 之间插入一个 `(char *)`，就可以消除警告，但这不是一个干净的解决方案。它之所以有效，只是因为 `sizeof(char)` 是 `1`，就像 `sizeof(void)` 一样。看来我们只能忍受这个警告了。

清单 7-21 展示了一些元素选择的示例。

```
printf("\n------- Examples of element selecting\n");
DAR_setup;
int match1(void *el_p) {
a_t *e_p = el_p;
return (e_p->value > 15 && e_p->value  15 and < 60\n");
int *ind1 = dar_index_matches(ar1, match1);
printf("#matches: %d\n", dar_count_matches(ar1, match1));
for (int i = 0; i < DAR_get_len(ind1); i++) printf("%d\n", ind1[i]);
printf("\n");
int match2(void *el_p) {
a_t **e_p = el_p;
return (*e_p != NULL);
}
a_t **ar2 = DAR_new(&el, 10);
for (int k = 2; k < DAR_get_len(ar2) / 2; k++) ar2[k] = &el;
for (int k = 0; k < DAR_get_len(ar2); k++) {
printf("%d: %p\n", k, ar2[k]);
}
printf("Looking for non-null elements\n");
int *ind2 = dar_index_matches(ar2, match2);
printf("#matches: %d\n", dar_count_matches(ar2, match2));
for (int i = 0; i < DAR_get_len(ind2); i++) printf("%d\n", ind2[i]);
printf("\n");
printf("DAR_list:\n");
DAR_list();
DAR_dismantle;
清单 7-21.
元素选择示例
```

清单 7-22 展示了执行清单 7-21 中代码时生成的输出。

```
------- Examples of element selecting
=== dar_new: (nil) 4 8 --> 0x6f9010 (0x6f9038)
0: 0
1: 11
2: 22
3: 33
4: 44
5: 55
6: 66
7: 77
Looking for values > 15 and  0x6f9060 (0x6f9088)
#matches: 4

=== dar_new: 0x6f9060 8 10 --> 0x6f90a0 (0x6f90c8)
0: (nil)
1: (nil)
2: 0x7ffc462b9450
3: 0x7ffc462b9450
4: 0x7ffc462b9450
5: (nil)
6: (nil)
7: (nil)
8: (nil)
9: (nil)
Looking for non-null elements
=== dar_new: 0x6f90a0 4 3 --> 0x6f9120 (0x6f9148)
#matches: 3

DAR_list:
0x6f9120 4 3
0x6f90a0 8 10
0x6f9060 4 4
0x6f9010 4 8
清单 7-22.
元素选择示例——输出
```

## 小结

在本章中，你学习了如何构建一个函数库来创建和操作动态数组。表 7-1 列出了所有函数及其关联的宏，而表 7-2 列出了额外的宏。

表 7-2.

额外宏列表

| 宏 | 描述 |
| --- | --- |
| `DAR_dismantle` | 释放一个数组栈。 |
| `DAR_get_len(ar)` | 返回数组的长度。 |
| `DAR_setup` | 初始化一个数组栈。 |

表 7-1.

函数及关联宏列表

| 函数声明 | 描述及宏（如适用） |
| --- | --- |
| `int dar_count_matches(void *, int (*)(void *));` | 统计数组中满足定义条件的元素数量。 |
| `void *dar_crash(char *, char *, int);` | 报告灾难性错误并中止程序。`#define DAR_crash(e)` |
| `int *dar_index_matches(void *, int (*)(void *));` | 创建数组中满足定义条件的元素的索引。 |
| `void dar_list(Dar *);` | 列出默认数组栈中的数组元数据。`#define DAR_list()` |
| `void dar_list_dar(void *);` | 列出数组栈中的数组元数据。`#define DAR_list_dar(ar)` |
| `void *dar_new(Dar **, size_t, size_t);` | 分配一个新数组并将其添加到默认数组栈中。`#define DAR_new(var, ne)` |
| `void *dar_new_dar(void *, size_t, size_t);` | 分配一个新数组并将其添加到一个数组栈中。`#define DAR_new_dar(ar, var, ne)` |
| `void dar_release(void **);` | 从栈中移除一个数组并释放它。`#define DAR_release(array)` |
| `void dar_release_all(Dar **);` | 从栈中移除所有数组并释放它们。`#define DAR_release_all()` |
| `void dar_resize(void **, int, int,` `void **, int, size_t);` | 将数组的元素复制到一个新数组中。`#define DAR_clone(ar1, ar2)` `#define DAR_copy(ar1, i1, n1, ar2, i2, n2)` `#define DAR_extend(ar, nn)` `#define DAR_resize(ar, i1, n1, i2, n2)` |

