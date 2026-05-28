# 4. 列表、栈和队列

我们都熟悉列表：用非常通用的术语来说，列表是一个有序的条目集合，而在编程语言的上下文中，这些条目是简单或结构化的数据类型。单个列表可以包含混合类型的条目，但在本章中，你只会看到同构列表，其中所有条目都是单一数据类型的值。

尽管 C 语言不是面向对象的语言，但通过查看为了完成任何有意义的任务，你需要对列表执行哪些操作来开始处理列表，是很有意义的：

- 创建一个空列表（用计算机科学的术语来说，你需要一个构造函数）
- 向列表添加条目（因为只处理空列表没什么用）
- 了解列表中的内容
- 从列表中移除条目
- 在完成列表操作后删除它（即，你需要一个析构函数）

这相当明显。但如果你更详细地考虑这些操作，你会立即意识到需要更详细地定义它们。例如，你在列表的哪里添加条目？在末尾、开头还是中间某个位置？而且，实际上，你如何定义列表的开头和结尾？从列表中移除条目时也是如此。

还有一些你迟早需要对列表执行的额外操作。例如，本章第一段中使用的通用术语“有序集合”仅意味着在列表中，每个条目要么在其他每个条目之前，要么在其之后，但你可能会希望根据特定标准对列表重新排序（即，对其进行排序）。那么，在列表中搜索特定条目呢？

但我们有点操之过急了。

## 列表的多种形式

图 4-1 展示了一个通用列表。

![A372471_1_En_4_Fig1_HTML.jpg](img/A372471_1_En_4_Fig1_HTML.jpg)

**图 4-1. 通用列表**

数字 0 到 5 提供了项目的排列顺序。你可以想象通过向空列表中依次添加 0、1 等元素来构建这个列表。

有趣的部分在于考虑如何从列表中移除元素。有两种基本机制，分别形成了栈和队列。图 4-2 展示了如何从栈中移除元素。

![A372471_1_En_4_Fig2_HTML.jpg](img/A372471_1_En_4_Fig2_HTML.jpg)

**图 4-2. 栈**

如果你将图 4-2 逆时针旋转 90 度，就会明白为什么“栈”是这种数据结构最恰当的名称。栈数据结构的行为与手枪弹匣（或步枪弹匣）完全一致：你从顶部按与压入顺序相反的顺序弹出子弹。事实上，`push` 和 `pop` 正是向栈中添加和移除数据项的操作名称。如果提到枪械让你感到不适，我深表歉意，但我找不到更好的例子了。你看，你可以从一摞书的中间抽出一本，但你不能从弹匣的中间取出一颗子弹。

栈遵循 **后进先出（LIFO）** 原则。虽然“先进后出”这个说法同样适用于描述栈，但大家都使用 LIFO。

图 4-3 展示了如何从队列中移除元素。

![A372471_1_En_4_Fig3_HTML.jpg](img/A372471_1_En_4_Fig3_HTML.jpg)

**图 4-3. 队列**

在队列中，你通过将项目插入到尾部来入队，通过从头部移除项目来出队。也就是说，第一个进入的项目也是第一个出去的（FIFO）。队列数据结构的行为就像一排等待进入剧院的人。事实上，在美国以外，人们不“排队”，他们“列队”。并且遵循从队尾加入、从队首离开的规则，因为不允许任何人“插队”！

## 栈

当应用于栈时，你可以在列表上执行的操作变为：

- 创建和删除栈
- 将项目压入栈和从栈中弹出
- 了解栈中的内容

本节将解释如何以两种不同的方式实现栈：作为数组和作为链表。

### 基于数组的栈

实现列表最简单的方式是数组，而栈就是列表。

#### 创建和删除栈

代码清单 4-1 展示了 `lst_new_stack_a()`。所有与基于数组的列表相关的函数和宏都以 `_a` 结尾。

```c
//------------------------------------------------------------- lst_new_stack_a
void lst_new_stack_a(void ***stack_ptr, int n) {
  if (n 
    }
  int *ptr = malloc(n * sizeof(void *) + 2 * sizeof(int));
  if (ptr == NULL) {
    fprintf(stderr, "lst_new_stack_a: failed to allocate %d-stack\n", n);
    fflush(stderr);
    abort();                                                             // -->
    }
  int *capacity = ptr++;
  *capacity = n;
  int *size = ptr++;
  *size = 0;
  void **stack = (void **)ptr;
  for (int k = 0; k < n; k++) stack[k] = NULL;
  *stack_ptr = stack;
  } // lst_new_stack_a
```

**代码清单 4-1. `lst_new_stack_a()`**

第一个参数 `stack_ptr` 是 `lst_new_stack_a()` 将要存储新栈地址的地址。第二个参数 `n` 定义了你想在新栈中存储的最大项目数。

不要被三个星号搞糊涂了：最右边的星号存在是因为每个项目都以 `void` 指针的形式存储在栈中；中间的星号是必需的，因为栈是一个项目数组（即类型为 `void **`）；最左边的星号表示该参数是一个指向指针数组的指针，这是必需的，以便你可以在函数内部设置调用程序中的栈地址。

尽管项目的地址以 `void` 指针的形式存储在栈中，但你可以创建任何数据类型的栈。很可能，你会将项目定义为一个结构体，如下面的简单示例所示：

```c
typedef struct item_t { int value; } item_t;
```

然后，栈就是一个项目数组：

```c
item_t **stack_a = NULL;
```

要分配一个包含五个项目的新栈，你可以像这样调用 `lst_new_stack_a()`：

```c
lst_new_stack_a(5, &stack_a);
```

但是，如果你这样做，编译器会发出警告，因为 `lst_new_stack_a()` 期望其第二个参数的类型为 `void ***`，而 `&stack_a` 的类型是 `item ***`。警告不会导致编译中止，但你应该尽可能消除警告，因为它们会让你变得自满，并且在你意识到之前，你就可能忽略了一个本不该忽视的警告。解决方案是定义以下宏：

```c
#define LST_new_stack_a(stack, n) lst_new_stack_a((void ***)&(stack), n)
```

这让你可以调用 `lst_new_stack_a()` 而不会产生警告，并且更简单：

```c
LST_new_stack_a(stack_a, 5);
```

在 `lst_new_stack_a()` 中，你首先要做的是分配一块内存来存储栈本身和两个整数。你需要这两个整数来记住你最多可以向栈中压入多少个项目，以及在任意给定时刻实际压入了多少个。你想要做的是将这两个值保存在分配的内存块的最开始位置，第 9 到 12 行展示了如何做到这一点。请注意，你可以简单地写 `ptr++` 来向前移动地址，因为你将 `ptr` 定义为了一个指向 `int` 的指针。因此，`++` 运算符将 `ptr` 向前移动存储一个 `int` 所需的字节数。

在第 13 和 14 行清空栈之后，你将栈地址存储到 `stack_ptr` 指向的位置，这样就完成了。

一旦你使用完栈，必须释放 `lst_new_stack_a()` 中分配的内存块。为了以干净安全的方式做到这一点，你可以使用代码清单 4-2 中所示的宏 `LST_free_stack_a()`。

```c
#define LST_free_stack_a(ptr) {   \
int **_ptr = (int **)&(ptr);  \
if (*_ptr != NULL) {          \
free(*_ptr - 2);            \
*_ptr = NULL;               \
}                           \
}
```

**代码清单 4-2. `LST_free_stack_a()`**

定义 `_ptr` 有两个目的：首先，它让你可以在三个不同的地方使用 `ptr` 的值，而只需引用 `ptr` 一次；其次，它让你可以轻松计算要释放的内存块的地址。

第一个原因是由于预处理器是文本替换宏。因此，在宏中只引用一次参数可以保护你免受参数具有副作用时引起的问题。例如，如果你用 `a_var++` 作为参数调用 `A_macro(p)`，而 `A_macro()` 引用了 `p` 两次，那么宏会将 `a_var` 的值增加 2，而不是 1。

第二个原因是，通过将栈指针类型转换为指向`int`的指针，你只需从中减去 2 即可获得要释放的内存块的地址。

## 压栈、弹栈与信息查询

清单 4-3 展示了函数`lst_push_a()`。

```c
1\. //------------------------------------------------------------------ lst_push_a
2\. int lst_push_a(void **stack, void *item) {
3\.   if (stack == NULL) {
4\.     fprintf(stderr, "lst_push_a: stack pointer is NULL\n");
5\.     fflush(stderr);
6\.     abort();                                                             // -->
7\.     }
8\.   int capacity = LST_get_capacity_a(stack);
9\.   int size = LST_get_size_a(stack);
10\.   int done = 0;
11\.   if (size < capacity) {
12\.     stack[size++] = item;
13\.     Set_size(stack, size);
14\.     done = 1;
15\.     }
16\.   return done;
17\.   } // lst_push_a
清单 4-3.
lst_push_a()
```

在检查栈指针不为空且栈未满之后，只需将新项添加到数组中空闲的位置并返回即可。函数成功时返回`1`。很简单。

两个宏

```c
#define LST_get_capacity_a(st) (*((int *)(st) - 2))
#define LST_get_size_a(st) (*((int *)(st) - 1))
```

让你轻松获取栈的最大容量及其当前大小，而

```c
#define Set_size(st, val) {*((int *)(st) - 1) = val;}
```

则用于设置栈的大小。`Set_size()`的名称中没有包含`lst_`前缀，因为该宏是列表库的局部宏。

通常，为了避免编译器警告并保持一致性，你应该通过宏来调用`lst_push_a()`：

```c
#define LST_push_a(stack, item) lst_push_a((void **)(stack), (void *)&(item))
```

清单 4-4 展示了函数`lst_top_a()`，它具有检索并弹出栈顶元素的双重功能。

```c
1\. //------------------------------------------------------------------- lst_top_a
2\. void *lst_top_a(void **stack, int remove) {
3\.   if (stack == NULL) {
4\.     fprintf(stderr, "lst_pop_a: stack pointer is NULL\n");
5\.     fflush(stderr);
6\.     abort();                                                             // -->
7\.     }
8\.   int size = LST_get_size_a(stack);
9\.   void *item = NULL;
10\.   if (size > 0) {
11\.     size--;
12\.     item = stack[size];
13\.     if (remove) {
14\.       stack[size] = NULL;
15\.       Set_size(stack, size);
16\.       }
17\.     }
18\.   return item;
19\.   } // lst_top_a
清单 4-4.
lst_top_a()
```

如果栈为空，`lst_top_a()`返回空值。如果`remove`参数为`true`，则清除栈数组中弹出项的指针，并更新栈的大小（第 14 和 15 行）。

两个宏

```c
#define LST_pop_a(stack) lst_top_a((void **)(stack), 1)
#define LST_top_a(stack) lst_top_a((void **)(stack), 0)
```

让你执行`lst_top_a()`来弹出或仅查看栈顶元素。

为方便起见，我定义了两个宏来检查栈是否为空或已满：

```c
#define LST_is_empty_a(st) (LST_get_size_a(st) == 0)
#define LST_is_full_a(st) ({                         \
int *_st = (int *)st;                            \
LST_get_capacity_a(_st) == LST_get_size_a(_st);  \
})
```

这两个宏可以检查参数是否为`NULL`，但这项工作就留给你了。

清单 4-5 展示了函数`lst_list_a()`，它用于列出栈的内容。

```c
1\. //------------------------------------------------------------------ lst_list_a
2\. void lst_list_a(void **ptr) {
3\.   if (ptr == NULL) {
4\.     fprintf(stderr, "lst_list_a: stack pointer is NULL\n");
5\.     fflush(stderr);
6\.     abort();                                                             // -->
7\.     }
8\.   int capacity = LST_get_capacity_a(ptr);
9\.   int size = LST_get_size_a(ptr);
10\.   printf("capacity=%d size=%d\n", capacity, size);
11\.   for (int k = 0; k < capacity; k++) {
12\.     printf("%d: %p", k, &ptr[k]);
13\.     if (k < size) printf(" %p\n", ptr[k]);
14\.     printf("\n");
15\.     }
16\.   } // lst_list_a
清单 4-5.
lst_list_a()
```

相当直接。例如，如果你执行清单 4-6 中的代码，会得到以下输出：

```
capacity=5 size=2
0: 0x1026018 0x7ffe8834bee0
1: 0x1026020 0x7ffe8834bef0
2: 0x1026028
3: 0x1026030
4: 0x1026038
```

```c
typedef struct item_t { int value; } item_t;
item_t **stack_a = NULL;
LST_new_stack_a(stack_a, 5);
item_t fi = { 111 };
LST_push_a(stack_a, fi);
item_t second = { 222 };
LST_push_a(stack_a, second);
LST_list_a(stack_a);
清单 4-6.
列出栈的内容
```

仅仅查看地址并不是很有用，但像`lst_list_a()`这样的通用函数无法做得更多，因为它不了解项的结构。为了改进这个基本函数，你可以添加一个指向回调函数的指针作为参数，该回调函数知道如何处理这些项。

首先，你需要编写一个专门用于处理栈中项的函数。由于显示项的函数只需要知道项的地址，并且不需要返回任何值，因此它可以具有简单的原型`void fun(void *)`。然后，你向`lst_list_a()`添加参数`void (*fun)(void *)`，该参数定义了一个指向你刚刚编写的函数的指针。要在`lst_list_a()`内部调用你的回调函数，只需执行`fun(item_p)`，其中`item_p`是你想要显示的项的地址。清单 4-7 展示了`lst_list_a()`的改进版本，它可以处理回调函数。

### 函数 `lst_list_a()` 的改进

```
1\. //------------------------------------------------------------------ lst_list_a
2\. void lst_list_a(void **ptr, void (*fun)(void *)) {
3\.   if (ptr == NULL) {
4\.     fprintf(stderr, "lst_list_a: stack pointer is NULL\n");
5\.     fflush(stderr);
6\.     abort();                                                             // -->
7\.     }
8\.   int capacity = LST_get_capacity_a(ptr);
9\.   int size = LST_get_size_a(ptr);
10\.   printf("capacity=%d size=%d\n", capacity, size);
11\.   for (int k = 0; k < capacity; k++) {
12\.     printf("%d: %p", k, &ptr[k]);
13\.     if (k < size) {
14\.       printf(" %p", ptr[k]);
15\.       if (fun) (*fun)(ptr[k]);
16\.       }
17\.     printf("\n");
18\.     }
19\.   } // lst_list_a
清单 4-7.
改进后的 `lst_list_a()`
```

如你所见，你只需将清单 4-5 的第 13 行替换为清单 4-7 的第 13 到 16 行。实际上唯一的增加是第 15 行。检查函数指针是否为 `NULL` 可以让你通过传递 `NULL` 作为最后一个参数来使用相同的列表函数而不带回调。以下两个宏让你可以方便地使用 `lst_list_a()`：

```
#define LST_list_a(st) lst_list_a((void **)(st), NULL)
#define LST_list_a_plus(st, fun) lst_list_a((void **)(st), fun)
```

如果你将清单 4-6 代码中的

```
LST_list_a(stack_a);
```

替换为

```
LST_list_a_plus(stack_a, print_value);
```

你会得到以下输出：

```
capacity=5 size=2
0: 0x1bbd018 0x7ffc02e4e370  111
1: 0x1bbd020 0x7ffc02e4e380  222
2: 0x1bbd028
3: 0x1bbd030
4: 0x1bbd038
```

函数 `print_value()` 很简单：

```
void print_value(void *item) {
printf("%5d", ((item_t *)item)->value);
}
```

### 关于基于数组的栈的更多内容

基于数组的栈易于实现，但有一个缺点：你需要预先决定栈要容纳多少个元素。不过，真的必须这样吗？清单 4-8 展示了函数 `lst_set_capacity_a()`，它允许你更改栈的容量。

```
1\. //---------------------------------------------------------- lst_set_capacity_a
2\. int lst_set_capacity_a(void ***stack_ptr, int n) {
3\.   int possible = 0;
4\.   if (n > 0) {
5\.     void **stack = *stack_ptr;
6\.     if (stack == NULL) {
7\.       fprintf(stderr, "lst_set_capacity: stack pointer is NULL\n");
8\.       fflush(stderr);
9\.       abort();                                                           // -->
10\.       }
11\.     int size = LST_get_size_a(stack);
12\.     possible = (size <= n);
13\.     if (possible) {
14\.       void **new_stack = malloc((n + 2) * sizeof(void *));
15\.       if (new_stack == NULL) {
16\.         possible = 0;
17\.         } else {
18\.         for (int k = 0; k < size && stack[k]; k++) new_stack[k] = stack[k];
19\.         }
20\.       free((int *)*stack_ptr - 2);
21\.       *stack_ptr = new_stack;
22\.       }
23\.     }
24\.   return possible;
25\.   } // lst_set_capacity_a
清单 4-8.
`lst_set_capacity_a()`
```

该算法很简单：分配一个具有请求容量的新栈，将当前栈中的元素复制到新栈中，释放旧栈，并将调用程序中的栈指针替换为新栈的地址。如果请求的栈大小足够容纳当前栈中的所有元素，则该函数返回 `true`。

下面是一个宏，你可以用它以简单一致的方式调用 `lst_set_capacity_a()`：

```
#define LST_set_capacity_a(stack, n) lst_set_capacity_a((void ***)&(stack), n)
```

作为与栈容量相关的另一种机制，你可能会决定在栈满时实现自动扩展。你只需要在几个地方修改 `lst_push_a()` 即可（请参考清单 4-3）。

首先，你必须将第一个参数 `void **stack` 替换为 `void ***stack_ptr`。这将使得更改调用程序中的栈地址成为可能，并且你需要能够这样做，以便用更大的栈数组替换当前的栈数组。

然后，在第 10 行正下方，你必须添加以下几行代码：

```
if (size >= capacity) {
int new_capacity = (int)(capacity * 1.1) + 1;
if (lst_set_capacity(stack_ptr, new_capacity)) {
capacity = new_capacity;
}
}
```

显然，`size` 不可能超过 `capacity`，因为每次调用 `lst_push_a()` 时它只增加 1。因此，在超过 `capacity` 之前，它总是等于 `capacity`。但采取防御性编程是一个好习惯。

最后，在第 2 行下方插入栈的定义：

```
void **stack = *stack_ptr;
```

添加到 `new_capacity` 的 `1` 是为了应对初始栈容量小于 10 的情况。请注意，如果栈扩展失败，`capacity` 保持不变，并且该函数返回，而不会将新元素压入栈中。

我还没有测试过这些更改，但它们应该能工作。如果你发现任何错误，请告诉我！即使在少量语句中犯错也是多么容易，这真是令人惊讶……

作为进一步的改进，你可以使用 10%（或任何其他比例）作为默认值，并在 `lst_new_stack_a()` 中提供一个额外的参数来设置其实际值，而不是硬编码 10% 的容量增长。但当然，这样一来，由于每个栈都有自己的增量，你将被迫将该值存储在栈本身中，与容量和大小值一起存储。

清单 4-9 展示了基于数组的栈函数的示例，清单 4-10 展示了相应的输出。

### 链表栈

如果在条目结构中添加一个指针，就可以轻松实现栈，而无需分配内存。以下是新的 `item_t` 结构体：

```c
typedef struct item_t item_t;
struct item_t {
    item_t *next;
    int    value;
};
```

由于无需分配内存，启动一个栈只需定义一个指向条目的指针并将其初始化为 `NULL`：

```c
item_t *stack = NULL;
```

除了向 `item_t` 添加指针，你也可以定义一个栈条目结构体，将每个条目“在幕后”封装起来：

```c
typedef struct lst_item_t lst_item_t;
struct lst_item_t {
    lst_item_t *next;
    void       *item_p; // 指向实际压入的条目
};
```

---

清单 4-9 基于数组的栈的使用示例：

```c
//---------- Array-based stacks.
printf("=== Array-based stacks\n");
// Allocate the stack
item_t **stack_a = NULL;
LST_new_stack_a(stack_a, 7);
LST_list_a(stack_a);
printf("\n=== Reducing stack capacity to 3\n");
LST_set_capacity_a(stack_a, 3);
LST_list_a(stack_a);
// Push two items onto the stack.
item_t fi = { NULL, 111 };
printf("pushed %d: %s\n", fi.value,
    (LST_push_a(stack_a, fi)) ? "ok": "stack full");
item_t second = { NULL, 222 };
printf("pushed %d: %s\n", second.value,
    (LST_push_a(stack_a, second)) ? "ok": "stack full");
LST_list_a(stack_a);
printf("\n=== Listing the stack with a call-back function\n");
LST_list_a_plus(stack_a, print_value);
printf("The stack is%s empty!\n", ((LST_is_empty_a(stack_a)) ? "" : " not"));
printf("The stack is%s full!\n", ((LST_is_full_a(stack_a)) ? "" : " not"));
// Pop them.
item_t *it = NULL;
do {
    it = LST_pop_a(stack_a);
    printf("popped %p", it);
    if (it) printf(": %d\n", it->value);
    else printf("\n");
} while (it);
printf("The stack is%s empty!\n", ((LST_is_empty_a(stack_a)) ? "" : " not"));
// Fill up the stack to capacity.
printf("\n=== Filling up the stack to capacity\n");
for (int j = 0; j < LST_get_capacity_a(stack_a) + 1; j++) {
    printf("pushed %d: %s\n", fi.value,
        (LST_push_a(stack_a, fi)) ? "ok": "stack full");
}
printf("The stack is%s full!\n", ((LST_is_full_a(stack_a)) ? "" : " not"));
LST_list_a(stack_a);
// Change the stack maximum size.
printf("\n=== Attempting to resize the stack with too small capacity\n");
printf("Setting capacity to 2 %s\n",
    (LST_set_capacity_a(stack_a, 2)) ? "succeeded" : "failed");
printf("Setting capacity to 4 %s\n",
    (LST_set_capacity_a(stack_a, 4)) ? "succeeded" : "failed");
// Create a second stack.
printf("\n=== Create a second stack\n");
item_t **stack_b = NULL;
LST_new_stack_a(stack_b, 2);
printf("pushed %d to the second stack: %s\n", second.value,
    (LST_push_a(stack_b, second)) ? "ok": "stack full");
printf("pushed %d to the second stack: %s\n", second.value,
    (LST_push_a(stack_b, second)) ? "ok": "stack full");
// List both stacks.
printf("stack_a: ");
LST_list_a_plus(stack_a, print_value);
printf("stack_b: ");
LST_list_a_plus(stack_b, print_value);
// Release the stacks.
LST_free_stack_a(stack_a);
LST_free_stack_a(stack_b);
```

清单 4-10 基于数组的栈的使用示例——输出：

```
capacity=7 size=0
0: 0x1841018
1: 0x1841020
2: 0x1841028
3: 0x1841030
4: 0x1841038
5: 0x1841040
6: 0x1841048
=== Reducing stack capacity to 3
capacity=3 size=0
0: 0x1841068
1: 0x1841070
2: 0x1841078
pushed 111: ok
pushed 222: ok
capacity=3 size=2
0: 0x1841068 0x7fff648ced70
1: 0x1841070 0x7fff648ced80
2: 0x1841078
=== Listing the stack with a call-back function
capacity=3 size=2
0: 0x1841068 0x7fff648ced70  111
1: 0x1841070 0x7fff648ced80  222
2: 0x1841078
The stack is not empty!
The stack is not full!
popped 0x7fff648ced80: 222
popped 0x7fff648ced70: 111
popped (nil)
The stack is empty!
=== Filling up the stack to capacity
pushed 111: ok
pushed 111: ok
pushed 111: ok
pushed 111: stack full
The stack is full!
capacity=3 size=3
0: 0x1841068 0x7fff648ced70
1: 0x1841070 0x7fff648ced70
2: 0x1841078 0x7fff648ced70
=== Attempting to resize the stack with too small capacity
Setting capacity to 2 failed
Setting capacity to 4 succeeded
=== Create a second stack
pushed 222 to the second stack: ok
pushed 222 to the second stack: ok
stack_a: capacity=4 size=3
0: 0x1841098 0x7fff648ced70  111
1: 0x18410a0 0x7fff648ced70  111
2: 0x18410a8 0x7fff648ced70  111
3: 0x18410b0
stack_b: capacity=2 size=2
0: 0x18410c8 0x7fff648ced80  222
1: 0x18410d0 0x7fff648ced80  222
```

# 链表栈的实现与宏操作

但这样一来，每个新条目都需要一个这样的结构体，这会导致分配一小块内存。不知道你作何感想，但我觉得这种堆的碎片化相当令人不快。与其采用这种费力（且脆弱）的解决方案，不如使用本章前面描述的基于数组的栈。

请注意，对于基于数组的栈，你可以将同一个条目多次压入同一个栈，但对于链表栈则不能这样做，因为每次连续压入都会破坏栈。准确地说，这会使重复条目第一个实例下方的条目变得不可达，并将栈变成一个循环，导致灾难性后果。

## 防止条目重复的方案

防止条目重复的明显解决方案是扫描栈，验证该条目的地址是否尚未存在于栈中。但这效率相当低。另一种方法是在条目结构体中添加一个标志组件，例如 `int stacked`，将其初始化为 `0`，并在将条目添加到栈时将其设置为 `1`。这种方法对基于数组和基于链表的栈都有效，但如果同一个条目需要添加到多个栈中，就会引发问题。

## 链表栈的宏操作

清单 4-11 展示了用于对链表栈执行压入、弹出和信息操作的宏。

```c
#define LST_list_stack(st) LST_list_stack_plus(st, lst_do_nothing)
#define LST_list_stack_plus(st, fun) {  \
    item_t *_next = st;                 \
    int k = 0;                          \
    if (_next) {                        \
      while (_next) {                   \
        printf("%3d: %p", k++, _next);  \
        fun(_next);                     \
        printf("\n");                   \
        _next = _next->next;            \
        }                               \
      }                                 \
    else {                              \
      printf("Stack empty\n");          \
      }                                 \
    }
#define LST_pop(st) ({                       \
    item_t **_stack_p = &(st);               \
    item_t *_item_p = *_stack_p;             \
    if (_item_p) *_stack_p = _item_p->next;  \
    _item_p;                                 \
    })
#define LST_push(st, it) {                     \
    item_t **_stack_p = &(st);                 \
    item_t *_item_p = &(it);                   \
    if (*_stack_p) _item_p->next = *_stack_p;  \
    else _item_p->next = NULL;                 \
    *_stack_p = _item_p;                       \
    }
#define LST_stack_size(st) ({  \
    item_t *_item_p = st;      \
    int _k = 0;                \
    while (_item_p) {          \
      _k++;                    \
      _item_p = _item_p->next; \
      }                        \
    _k;                        \
    })
#define LST_top(st) (st)
#define LST_is_empty(sta) (LST_stack_size(sta) == 0)
```

清单 4-11. 处理链表栈的宏

## `LST_push()` 宏解析

`LST_push()`（第 23 至 29 行）与其基于数组的栈对应版本类似，接受两个参数：一个栈和一个条目。第 24 和 25 行的目的是避免多次引用每个输入参数。之后，如你所见，该宏所做的只是将新条目链接到当前栈顶条目（如果有的话）的前面。

## `LST_pop()` 宏解析

`LST_pop()`（第 17 至 22 行）甚至更简单，因为它只需要将栈顶条目（如果有的话）从链中移除。

## `LST_stack_size()` 宏解析

`LST_stack_size()` 比其基于数组的对应版本（`LST_get_size_a()`）更复杂，因为链表栈不会在变量中维护栈的大小。因此，`LST_stack_size()` 需要从顶部向下测量 `next` 组件链的长度，直到到达第一个压入栈的条目，该条目的 `next` 被设置为 `NULL`。

## 列表操作与回调函数

对于基于数组的栈，`LST_list_a_plus()` 将回调函数 `print_value()` 传递给函数 `lst_list_a()`，而仅列出地址的宏 `LST_list_a()` 在调用 `lst_list_a()` 时将回调参数设置为 `NULL`。

如果你尝试对链表栈执行相同操作，编译器会拒绝第 9 行中产生的 `NULL(_next)`。并且，即使你仅在 `fun` 不为 `NULL` 时执行 `fun(_next)`，编译器仍然会报告错误。一个简单的解决方案是使用一个空函数作为回调来打印仅包含地址的列表。这就是函数 `lst_do_nothing()` 的目的，它有一个空函数体。

## 使用 `typeof()` 增强泛用性

请注意，用于链表栈的宏通常“知道” `item_t` 类型。如果你使用 `gcc` 编译器编译代码，则可以使用 `typeof()` 函数。然后，你可以替换清单 4-11 中的以下几行。

```c
item_t *_stack = st;  \
item_t **_stack_p = &(st);  \
item_t *_item_p = *_stack_p;  \
item_t **_stack_p = &(st);  \
item_t *_item_p = &(it);  \
item_t *_item_p = st;  \
```

替换为

```c
typeof(st) _next = st;  \
typeof(st) *_stack_p = &(st);  \
typeof(st) _item_p = *_stack_p;  \
typeof(it) **_stack_p = &(st);  \
typeof(it)  *_item_p = &(it);  \
typeof(st) _item_p = st;  \
```

从而使宏无需“知道” `item_t` 的存在即可工作。要使用 `typeof()`，你需要将编译器选项 `-std=c99` 替换为 `-std=gnu99`。

不幸的是，我还没有找到任何“优雅”的方法让宏在不“知道” `item_t` 的 `next` 组件名为 `next` 的情况下工作。

## 移除对 `next` 名称依赖的取巧方法

我确实找到了一种“取巧”的方法来从宏中移除对 `next` 的依赖。我会向你描述它，这样你就又多了一个编程技巧，但我不鼓励你使用它，因为它会使代码更难以维护。

关键问题在于，它仅在 `next` 是 `item_t` 的第一个组件时才有效。其思路是，如果你定义一个结构体（例如 `lst_item_t`），其第一个元素是一个指针（例如命名为 `nxt`），并将 `item_t` 类型转换为此结构体，你就可以使用新结构体的组件名（即 `nxt`）来引用该指针，而无需知道它在 `item_t` 中如何命名。非常巧妙！

以下是它在实践中的工作方式。首先，在 `lists.h` 中定义以下类型：

```c
typedef struct lst_item_t lst_item_t;
struct lst_item_t {
    lst_item_t *nxt;
};
```

然后，作为示例，清单 4-12 展示了如何修改 `LST_pop()`（行号与清单 4-11 中原始版本的行号对应）。

## 队列

当应用于队列时，列表操作变为：
*   创建和删除队列
*   入队和出队一个项目
*   了解队列中的内容

正如我们对栈所做的那样，我们将研究以数组和链表形式实现的队列。

### 基于数组的队列

正如你将看到的，以数组形式实现队列与实现栈类似，但并不完全相同。

#### 创建和删除队列

在向栈添加/移除项目时，你只需要一个指针，但在处理队列时，你需要两个指针。这是因为你将项目添加到队列的一端，并从另一端移除它们，如图 4-3 所示。

因此，例如，如果你有一个容量为五个项目的队列，在添加四个项目并移除两个项目之后（假设移除操作总是在队列包含要移除的项目时执行），指针将如图 4-4 所示。

![A372471_1_En_4_Fig4_HTML.jpg](img/A372471_1_En_4_Fig4_HTML.jpg)

图 4-4. 入队 4 个，出队 2 个

当队列创建为空时，入队和出队索引都指向第 0 个元素。然后，每次入队和出队操作都会将相应的索引向右移动。如果你出队图 4-4 中灰色的两个项目，索引将会重合，这在队列为空时总是如此，无论索引指向数组的哪个元素。

如果你再添加一个项目，入队索引将指向元素 5，即数组的最后一个元素。然后，如果你再添加一个项目，入队索引会回绕并指向元素 0。出队索引的行为方式相同。换句话说，出队索引追逐着入队索引，并且只有在队列变为空时才会追上它。

清单 4-15 展示了 `lst_new_queue_a()`。它对应于清单 4-1 中所示的 `lst_new_stack_a()`。

```
1\. //------------------------------------------------------------- lst_new_queue_a
2\. void lst_new_queue_a(void ***queue_ptr, int n) {
3\.   if (n 
7\.     }
8\.   int *ptr = malloc((n + 1) * sizeof(void *) + 3 * sizeof(int));
9\.   if (ptr == NULL) {
10\.     fprintf(stderr, "lst_new_queue_a: 无法分配 %d-队列\n", n);
11\.     fflush(stderr);
12\.     abort();                                                             // -->
13\.     }
14\.   int *i_enq_p = ptr++;
15\.   *i_enq_p = 0;
16\.   int *capacity_p = ptr++;
17\.   *capacity_p = n;
18\.   int *i_deq_p = ptr++;
19\.   *i_deq_p = 0;
20\.   void **queue = (void **)ptr;
21\.   for (int k = 0; k <= n; k++) queue[k] = NULL; // <=, 不是 <
22\.   *queue_ptr = queue;
23\.   } // lst_new_queue_a
```
清单 4-15. `lst_new_queue_a()`

如果你比较 `lst_new_queue_a()` 和 `lst_new_stack_a()` 中分配内存的两行，你会看到两个差异。

首先，你通过将 `n` 加 1 来为队列分配一个额外的元素。这意味着在向容量为 N 的队列添加 N 个项目后，数组的一个元素保持为空。这个额外元素的目的是避免当队列完全满时两个索引重合。仍然可以区分队列为空和队列已满这两种状态，但只能通过保存队列大小或至少一个指示队列状态的标志。引入一个缓冲元素更简洁，并且使算法更简单。

其次，虽然栈需要两个参数（容量和大小），但队列需要三个参数：入队索引、容量和出队索引。

这是因为在栈中，最后添加（即压入）的项目也是第一个被移除（即弹出）的项目，这意味着你在同一个位置（即栈顶）执行这两个操作。对于队列，你在两个不同的位置添加和移除项目，因此你可以分别对它们进行操作：你在队列的末尾添加项目，并从队列的前端移除它们。如果你想象一个物理队列，比如人们在游乐园排队等候进入某个游乐设施，这一点就会变得完全清晰。在任何时候都必须清楚谁是第一个，谁是最后一个！当你自己“入队”到队伍末尾时，你必须等待所有在你前面的人前进之后，游乐设施的助手才能将你“出队”。

`lst_new_queue_a()` 的其余部分应该很清晰。只有一点可能需要澄清。虽然对于栈，在清单 4-1 的第 19 行，你重置了 `n` 个元素（`0 <= k < n`），但对于队列（见清单 4-15 的第 21 行），你重置了 n+1 个元素（`0 <= k <= n`）。这是因为为队列分配了额外的元素。

与栈一样，你通过一个宏来调用队列分配函数：

```
#define LST_new_queue_a(queue, n) lst_new_queue_a((void ***)&(queue), n)
```

并且，与栈一样（见清单 4-2），你通过一个宏来释放队列（见清单 4-16）。

```
#define LST_free_queue_a(ptr) {   \
int **_ptr = (int **)&(ptr);  \
if (*_ptr != NULL) {          \
free(*_ptr - 3);            \
*_ptr = NULL;               \
}                           \
}
```
清单 4-16. `LST_free_queue_a()`

如你所见，你需要 `typeof(item_t *)` 来对结果进行类型转换。

清单 4-13 展示了一些如何使用链表栈宏的示例，清单 4-14 则展示了它们的输出。

```
//---------- 链表栈。
printf("=== 链表栈\n");
item_t *stack = NULL;
item_t item_1 = { NULL, 100 };
LST_push(stack, item_1);
item_t item_2 = { NULL, 200 };
LST_push(stack, item_2);
printf("已压入两个项目\n");
LST_list_stack(stack);
printf("\n 带回调的链表栈\n");
LST_list_stack_plus(stack, print_value);
item_t *item = LST_top(stack);
if (item) printf("栈顶元素: %d\n", LST_top(stack)->value);
else printf("栈为空\n");
printf("栈大小: %d\n", LST_stack_size(stack));
printf("\n 弹出 %d\n", LST_pop(stack)->value);
printf("栈大小: %d\n", LST_stack_size(stack));
LST_list_stack_plus(stack, print_value);
printf("\n 弹出 %d\n", LST_pop(stack)->value);
printf("栈大小: %d\n", LST_stack_size(stack));
LST_list_stack_plus(stack, print_value);
item = LST_top(stack);
if (item) printf("栈顶元素: %d\n", LST_top(stack)->value);
else printf("栈顶元素: 栈为空\n");
```
清单 4-13. 链表栈的使用示例

```
=== 链表栈
已压入两个项目
0: 0x7ffdb6552ec0
1: 0x7ffdb6552eb0
带回调的链表栈
0: 0x7ffdb6552ec0  200
1: 0x7ffdb6552eb0  100
栈顶元素: 200
栈大小: 2
弹出 200
栈大小: 1
0: 0x7ffdb6552eb0  100
弹出 100
栈大小: 0
栈为空
栈顶元素: 栈为空
```
清单 4-14. 链表栈的使用示例——输出

```
17\. #define LST_pop(st) ({                             \
18\.     lst_item_t **_stack_p = (lst_item_t **)&(st);  \
19\.     lst_item_t *_item_p = *_stack_p;               \
20\.     if (_item_p) *_stack_p = _item_p->nxt;         \
21\.     (typeof(st))_item_p;                           \
22\.     })
```
清单 4-12. `LST_pop()` 的一个取巧版本

请注意，`LST_free_stack_a()` 和 `LST_free_queue_a()` 之间的唯一区别是参数的数量（分别为两个和三个）。如果你想比我更简约，你可以定义

```
#define LST_free_a(ptr, n) {      \
int **_ptr = (int **)&(ptr);  \
if (*_ptr != NULL) {          \
free(*_ptr - (n));          \
*_ptr = NULL;               \
}                           \
}
```

然后

```
#define LST_free_stack_a(ptr) LST_free_a(ptr, 2)
#define LST_free_queue_a(ptr) LST_free_a(ptr, 3)
```

#### 入队、出队与信息查询

队列索引的环绕意味着队列中的元素通常不会像栈那样整齐地排列在数组的第一个元素之后且没有空隙。你可能会遇到多种配置，如图 4-5 中的示例所示。

![A372471_1_En_4_Fig5_HTML.jpg](img/A372471_1_En_4_Fig5_HTML.jpg)

图 4-5. 一些可能的队列配置

所有入队、出队和显示函数都必须处理这些情况。

代码清单 4-17 展示了函数 `lst_enqueue_a()`。它相当于栈的函数 `lst_push_a()`（见代码清单 4-3）在队列中的对应实现。

```
1\. //--------------------------------------------------------------- lst_enqueue_a
2\. int lst_enqueue_a(void **queue, void *item) {
3\.   if (queue == NULL) {
4\.     fprintf(stderr, "lst_enqueue_a: queue pointer is NULL\n");
5\.     fflush(stderr);
6\.     abort();                                                             // -->
7\.     }
8\.   int done = 0;
9\.   if (!LST_q_is_full_a(queue)) {
10\.     int *i_enq_p = (int *)queue - 3;
11\.     int i_enq = *i_enq_p;
12\.     queue[i_enq++] = item;
13\.     if (i_enq > LST_get_q_capacity_a(queue)) i_enq = 0; // >, not >=
14\.     *i_enq_p = i_enq;
15\.     done = 1;
16\.     }
17\.   return done;
18\.   } // lst_enqueue_a
```

代码清单 4-17. `lst_enqueue_a()`

`lst_enqeue_a()` 使用了宏 `LST_q_is_full()`，因为计算队列大小不像获取栈大小那样直接。然后它使用入队索引将元素添加到队列中（代码清单 4-17 的第 12 行）。栈中不需要处理的一个情况是，当入队索引到达数组末尾时需要环绕（第 13 行）。请注意，这里使用了严格的大于比较，因为数组比队列容量多一个元素。

代码清单 4-18 展示了调用 `lst_enqueue_a()` 的宏、检查队列是否已满的宏，以及其他一些实用宏。

```
#define LST_enqueue_a(qq, item) lst_enqueue_a((void **)(qq), (void *)&(item))
#define LST_q_is_full_a(q) ({                            \
int *_qq = (int *)q;                                 \
LST_get_q_size_a(_qq) >= LST_get_q_capacity_a(_qq);  \
})
#define LST_get_q_size_a(q) ({                    \
int *_q = (int *)(q);                         \
int _i_deq = 0;                               \
int _i_enq = 0;                               \
if (_q) {                                     \
_i_deq = (*--_q);                           \
int _i_cap = (*--_q);                       \
_i_enq = (*--_q);                           \
if (_i_enq < _i_deq) _i_enq += _i_cap + 1;  \
}                                           \
_i_enq - _i_deq;                              \
})
#define LST_get_q_capacity_a(q) (*((int *)(q) - 2))
#define LST_q_is_empty_a(q) ({  \
int *_q = (int *)(q);       \
*(_q - 3) == *(_q - 1);     \
})
```

代码清单 4-18. 基于数组的队列的一些宏

与往常一样，当宏需要多次引用参数时，会定义局部变量。同时请注意，由于 `LST_q_is_full()` 使用了 `LST_get_q_size_a()` 和 `LST_get_q_capacity_a()`，因此需要保持参数和局部变量的名称不同，以避免程序执行展开代码时发生意外。

`LST_get_q_size()` 包含的语句可能比你预期的要多，因为它需要处理两个索引的环绕。请注意，如果你试图计算一个未初始化队列的大小，该宏会返回 `0`，而不是中止程序。

`LST_q_is_empty()` 比 `LST_q_is_full()` 更简单，因为它只需要检查入队索引和出队索引是否相同。如果相同，则队列为空。显然，你也可以像下面这样定义该宏：

```
#define LST_q_is_empty_a(q) (LST_get_q_size_a(q) == 0)
```

但通过比较索引来检查队列是否为空似乎更简洁、更简单。

与栈的 `lst_top_a()`（见代码清单 4-4）对应的队列函数是 `LST_first_a()`，如代码清单 4-19 所示。

```
1\. //----------------------------------------------------------------- lst_first_a
2\. void *lst_first_a(void **queue, int remove) {
3\.   if (queue == NULL) {
4\.     fprintf(stderr, "lst_first_a: queue pointer is NULL\n");
5\.     fflush(stderr);
6\.     abort();                                                             // -->
7\.     }
8\.   void *item = NULL;
9\.   if (!LST_q_is_empty_a(queue)) {
10\.     int *i_deq_p = (int *)queue - 1;
11\.     int i_deq = *i_deq_p;
12\.     item = queue[i_deq];
13\.     if (remove) {
14\.       queue[i_deq++] = NULL;
15\.       if (i_deq > LST_get_q_capacity_a(queue)) i_deq = 0;
16\.       *i_deq_p = i_deq;
17\.       }
18\.     }
19\.   return item;
20\.   } // lst_first_a
```

代码清单 4-19. `lst_first_a()`

从 `lst_top_a()` 修改得到 `lst_first_a()` 的方式，与从 `lst_push_a()` 修改得到 `lst_enqueue_a()` 的方式类似。同样，对栈大小的检查变成了对宏的调用（此处为第 9 行的 `LST_q_is_empty()`），并且需要添加一条语句来环绕相关的队列索引（第 15 行）。

## 队列操作宏与辅助函数

为了更方便地控制 `remove` 参数，你可以使用以下两个宏：

```
#define LST_dequeue_a(qq) lst_first_a((void **)(qq), 1)
#define LST_first_a(qq) lst_first_a((void **)(qq), 0)
```

不出所料，列出队列元素与列出栈元素非常相似，如代码清单 4-20 所示。

```
1\. //----------------------------------------------------------------- lst_list_qa
2\. void lst_list_qa(void **q, void (*fun)(void *)) {
3\.   if (q == NULL) {
4\.     fprintf(stderr, "lst_list_qa: queue pointer is NULL\n");
5\.     fflush(stderr);
6\.     abort();                                                             // -->
7\.     }
8\.   int *i_p = (int *)q;
9\.   int i_deq = *--i_p;
10\.   int capacity = *--i_p;
11\.   int i_enq = *--i_p;
12\.   int size = i_enq - i_deq;
13\.   if (size < 0) size += capacity + 1;
14\.   printf("capacity=%d size=%d\n", capacity, size);
15\.   for (int k = 0; k < capacity + 1; k++) {
16\.     printf("%d: %p", k, &q[k]);
17\.     if (q[k]) {
18\.       printf(" %p", q[k]);
19\.       if (fun) (*fun)(q[k]);
20\.       }
21\.     printf("\n");
22\.     }
23\.   } // lst_list_qa
代码清单 4-20.
lst_list_qa()
```

当你将 `lst_list_qa()` 与其栈对应函数 `lst_list_a()`（见代码清单 4-7）进行比较时，会看到现在熟悉的添加了一条处理索引环绕的语句（第 13 行）。列出队列与列出栈的主要区别在于，栈元素整齐地排列在数组的第一个元素之后且没有空隙，而队列元素则不然。因此，对于栈，你可以通过检查 `k < size` 来识别指向元素的数组索引（代码清单 4-7 的第 13 行），而对于队列，你必须检查每个元素是否不为 `NULL`。

这并非什么大问题，对于栈你也可以这样做，但这使得在出队一个元素时清除数组元素成为一项要求（代码清单 4-19 的第 14 行）；否则，“遗留”的指针会让人误以为该元素仍在队列中。

实际上，现在想来，栈的处理不需要任何检查。你只需要替换代码清单 4-7 中第 11 到 18 行的循环（为了方便，我在此处重现）：

```
11\.   for (int k = 0; k < capacity; k++) {
12\.     printf("%d: %p", k, &ptr[k]);
13\.     if (k < size) {
14\.       printf(" %p", ptr[k]);
15\.       if (fun) (*fun)(ptr[k]);
16\.       }
17\.     printf("\n");
18\.     }
```

以及以下两个循环：

```
for (int k = 0; k < size; k++) {
printf("%d: %p %p", k, &ptr[k], ptr[k]);
if (fun) (*fun)(ptr[k]);
printf("\n");
}
for (int k = size; k < capacity; k++) printf("%d: %p\n", k, &ptr[k]);
```

但我把实现更改的决定留给你（需要说明的是，我尚未测试过）。无论如何，你可以使用以下宏来列出带或不带回调的队列。

```
#define LST_list_qa(qq) lst_list_qa((void **)(qq), NULL)
#define LST_list_qa_plus(qq, fun) lst_list_qa((void **)(qq), fun)
```

## 更多关于基于数组的队列

你可以使用清单 4-21 中所示的函数 `lst_set_q_capacity_a()` 来更改队列的容量。栈对应的函数是 `lst_set_capacity_a()`（参见清单 4-8）。

```
1\. //-------------------------------------------------------- lst_set_q_capacity_a
2\. int lst_set_q_capacity_a(void ***q_ptr, int n) {
3\.   int possible = 0;
4\.   if (n > 0) {
5\.     void **q = *q_ptr;
6\.     if (q == NULL) {
7\.       fprintf(stderr, "lst_set_q_capacity: queue pointer is NULL\n");
8\.       fflush(stderr);
9\.       abort();                                                           // -->
10\.       }
11\.     int *i_p = (int *)q;
12\.     int *i_deq_p = --i_p;
13\.     int capacity = *--i_p;
14\.     int *i_enq_p = --i_p;
15\.     int size = *i_enq_p - *i_deq_p;
16\.     if (size  capacity) k_orig = 0;
25\.           }
26\.         i_p = (int *)new_q;
27\.         *(i_p - 3) = size;
28\.         *(i_p - 1) = 0;
29\.         }
30\.       free((int *)*q_ptr - 3);
31\.       *q_ptr = new_q;
32\.       }
33\.     }
34\.   return possible;
35\.   } // lst_set_q_capacity_a
清单 4-21.
lst_set_q_capacity_a()
```

当我开始开发 `lst_set_q_capacity_a()` 时，我被众多可能性所困扰，图 4-5 展示了其中一些例子。要确定新队列的最小容量（允许将原始队列复制到新队列中）非常棘手。我原本打算在不更改索引的情况下将一个队列复制到另一个队列中。但后来我意识到，唯一重要的是队列的大小。也就是说，原始数组中有多少个元素被占用。

当前函数遵循原始队列的出队索引（包括可能的回绕），将每个元素复制到新队列的开头。这带来了一个意想不到的好处：新队列被完全填满。这意味着，如果你想打包一个队列，只需调用 `lst_set_q_capacity_a()`，并将新容量设置为与当前容量相同即可。第 24 行是回绕出队索引的地方。

你可以通过以下宏来调用 `lst_set_q_capacity_a()`：

```
#define LST_set_q_capacity_a(qq, n) lst_set_q_capacity_a((void ***)&(qq), n)
```

清单 4-22 展示了基于数组的队列函数示例，清单 4-23 展示了相应的输出结果。我包含了几个示例，以展示队列在后续入队和出队操作中如何变化。

## 基于数组的队列

```c
//---------- 基于数组的队列。
printf("\n\n=== 基于数组的队列\n");
// 分配队列
item_t **q_a = NULL;
LST_new_queue_a(q_a, 3);
printf("容量: %d\n", LST_get_q_capacity_a(q_a));
printf("大小: %d\n", LST_get_q_size_a(q_a));
printf("队列%s 为空\n", LST_q_is_empty_a(q_a) ? "" : "不");
item_t it1 = { NULL, 1 };
printf("\n 入队 it1 %s 成功\n", (LST_enqueue_a(q_a, it1)) ? "" : "不");
printf("大小: %d\n", LST_get_q_size_a(q_a));
printf("队列%s 已满\n", LST_q_is_full_a(q_a) ? "" : "不");
item_t it2 = { NULL, 2 };
printf("\n 入队 it2 %s 成功\n", (LST_enqueue_a(q_a, it2)) ? "" : "不");
printf("大小: %d\n", LST_get_q_size_a(q_a));
printf("队列%s 已满\n", LST_q_is_full_a(q_a) ? "" : "不");
item_t it3 = { NULL, 3 };
printf("\n 入队 it3 %s 成功\n", (LST_enqueue_a(q_a, it3)) ? "" : "不");
printf("大小: %d\n", LST_get_q_size_a(q_a));
printf("队列%s 已满\n", LST_q_is_full_a(q_a) ? "" : "不");
item_t it4 = { NULL, 4 };
printf("\n 入队 it4 %s 成功\n", (LST_enqueue_a(q_a, it4)) ? "" : "不");
printf("\nLST_list_qa_plus: ");
LST_list_qa_plus(q_a, print_value);
item_t *it_p = LST_dequeue_a(q_a);
printf("\n 出队元素 %p %d\n", it_p, (it_p) ? it_p->value : -1);
LST_list_qa_plus(q_a, print_value);
printf("\n 入队 it4 %s 成功\n", (LST_enqueue_a(q_a, it4)) ? "" : "不");
LST_list_qa_plus(q_a, print_value);
it_p = LST_dequeue_a(q_a);
printf("\n 出队元素 %p %d\n", it_p, (it_p) ? it_p->value : -1);
LST_list_qa_plus(q_a, print_value);
item_t it5 = { NULL, 5 };
printf("\n 入队 it5 %s 成功\n", (LST_enqueue_a(q_a, it5)) ? "" : "不");
LST_list_qa_plus(q_a, print_value);
it_p = LST_dequeue_a(q_a);
printf("\n 出队元素 %p %d\n", it_p, (it_p) ? it_p->value : -1);
LST_list_qa_plus(q_a, print_value);
printf("\n 入队 it1 %s 成功\n", (LST_enqueue_a(q_a, it1)) ? "" : "不");
LST_list_qa_plus(q_a, print_value);
it_p = LST_dequeue_a(q_a);
printf("\n 出队元素 %p %d\n", it_p, (it_p) ? it_p->value : -1);
LST_list_qa_plus(q_a, print_value);
printf("\n 入队 it2 %s 成功\n", (LST_enqueue_a(q_a, it2)) ? "" : "不");
LST_list_qa_plus(q_a, print_value);
it_p = LST_dequeue_a(q_a);
printf("\n 出队元素 %p %d\n", it_p, (it_p) ? it_p->value : -1);
LST_list_qa_plus(q_a, print_value);
printf("\n 入队 it3 %s 成功\n", (LST_enqueue_a(q_a, it3)) ? "" : "不");
LST_list_qa_plus(q_a, print_value);
printf("\n 创建一个更大容量的新队列%s\n",
(LST_set_q_capacity_a(q_a, 4)) ? "成功" : "失败");
LST_list_qa_plus(q_a, print_value);
//
printf("\n 创建一个原始容量的新队列%s\n",
(LST_set_q_capacity_a(q_a, 3)) ? "成功" : "失败");
LST_list_qa_plus(q_a, print_value);
//
printf("\n 创建一个更小容量的新队列%s\n",
(LST_set_q_capacity_a(q_a, 2)) ? "成功" : "失败");
LST_list_qa_plus(q_a, print_value);
it_p = LST_dequeue_a(q_a);
printf("\n 出队元素 %p %d\n", it_p, (it_p) ? it_p->value : -1);
LST_list_qa_plus(q_a, print_value);
it_p = LST_dequeue_a(q_a);
printf("\n 出队元素 %p %d\n", it_p, (it_p) ? it_p->value : -1);
LST_list_qa_plus(q_a, print_value);
it_p = LST_first_a(q_a);
printf("第一个元素 %p %d\n", it_p, (it_p) ? it_p->value : -1);
printf("\n 创建一个容量为 1 的新队列%s\n",
(LST_set_q_capacity_a(q_a, 1)) ? "成功" : "失败");
LST_list_qa_plus(q_a, print_value);
//
printf("\n 创建一个容量为 0 的新队列%s\n",
(LST_set_q_capacity_a(q_a, 0)) ? "成功" : "失败");
LST_list_qa_plus(q_a, print_value);
it_p = LST_dequeue_a(q_a);
printf("\n 出队元素 %p %d\n", it_p, (it_p) ? it_p->value : -1);
LST_list_qa_plus(q_a, print_value);
it_p = LST_dequeue_a(q_a);
printf("\n 出队元素 %p %d\n", it_p, (it_p) ? it_p->value : -1);
// 释放队列。
LST_free_queue_a(q_a);
```

### 清单 4-22. 基于数组的队列的使用示例

# 基于数组的队列

```
容量: 3
大小: 0
队列为空
入队 it1 完成
大小: 1
队列未满
入队 it2 完成
大小: 2
队列未满
入队 it3 完成
大小: 3
队列已满
入队 it4 未完成
LST_list_qa_plus: 容量=3 大小=3
0: 0x177801c 0x7ffdde294040    1
1: 0x1778024 0x7ffdde294050    2
2: 0x177802c 0x7ffdde294060    3
3: 0x1778034
出队元素 0x7ffdde294040 1
容量=3 大小=2
0: 0x177801c
1: 0x1778024 0x7ffdde294050    2
2: 0x177802c 0x7ffdde294060    3
3: 0x1778034
入队 it4 完成
容量=3 大小=3
0: 0x177801c
1: 0x1778024 0x7ffdde294050    2
2: 0x177802c 0x7ffdde294060    3
3: 0x1778034 0x7ffdde294070    4
出队元素 0x7ffdde294050 2
容量=3 大小=2
0: 0x177801c
1: 0x1778024
2: 0x177802c 0x7ffdde294060    3
3: 0x1778034 0x7ffdde294070    4
入队 it5 完成
容量=3 大小=3
0: 0x177801c 0x7ffdde294080    5
1: 0x1778024
2: 0x177802c 0x7ffdde294060    3
3: 0x1778034 0x7ffdde294070    4
出队元素 0x7ffdde294060 3
容量=3 大小=2
0: 0x177801c 0x7ffdde294080    5
1: 0x1778024
2: 0x177802c
3: 0x1778034 0x7ffdde294070    4
入队 it1 完成
容量=3 大小=3
0: 0x177801c 0x7ffdde294080    5
1: 0x1778024 0x7ffdde294040    1
2: 0x177802c
3: 0x1778034 0x7ffdde294070    4
出队元素 0x7ffdde294070 4
容量=3 大小=2
0: 0x177801c 0x7ffdde294080    5
1: 0x1778024 0x7ffdde294040    1
2: 0x177802c
3: 0x1778034
入队 it2 完成
容量=3 大小=3
0: 0x177801c 0x7ffdde294080    5
1: 0x1778024 0x7ffdde294040    1
2: 0x177802c 0x7ffdde294050    2
3: 0x1778034
出队元素 0x7ffdde294080 5
容量=3 大小=2
0: 0x177801c
1: 0x1778024 0x7ffdde294040    1
2: 0x177802c 0x7ffdde294050    2
3: 0x1778034
入队 it3 完成
容量=3 大小=3
0: 0x177801c
1: 0x1778024 0x7ffdde294040    1
2: 0x177802c 0x7ffdde294050    2
3: 0x1778034 0x7ffdde294060    3
创建更大容量的新队列成功
容量=4 大小=3
0: 0x177805c 0x7ffdde294040    1
1: 0x1778064 0x7ffdde294050    2
2: 0x177806c 0x7ffdde294060    3
3: 0x1778074
4: 0x177807c
创建原始容量的新队列成功
容量=3 大小=3
0: 0x177801c 0x7ffdde294040    1
1: 0x1778024 0x7ffdde294050    2
2: 0x177802c 0x7ffdde294060    3
3: 0x1778034
创建更小容量的新队列失败
容量=3 大小=3
0: 0x177801c 0x7ffdde294040    1
1: 0x1778024 0x7ffdde294050    2
2: 0x177802c 0x7ffdde294060    3
3: 0x1778034
出队元素 0x7ffdde294040 1
容量=3 大小=2
0: 0x177801c
1: 0x1778024 0x7ffdde294050    2
2: 0x177802c 0x7ffdde294060    3
3: 0x1778034
出队元素 0x7ffdde294050 2
容量=3 大小=1
0: 0x177801c
1: 0x1778024
2: 0x177802c 0x7ffdde294060    3
3: 0x1778034
首个元素 0x7ffdde294060 3
创建大小为 1 的新队列成功
容量=1 大小=1
0: 0x177809c 0x7ffdde294060    3
1: 0x17780a4
创建大小为 0 的新队列失败
容量=1 大小=1
0: 0x177809c 0x7ffdde294060    3
1: 0x17780a4
出队元素 0x7ffdde294060 3
容量=1 大小=0
0: 0x177809c
1: 0x17780a4
出队元素 (nil) -1
清单 4-23.
基于数组的队列使用示例——输出
```

## 链表队列

与链表栈类似，你可以完全通过宏来实现链表队列。但这里有一个问题。当你将基于数组的栈功能复制到基于链表的栈实现时，表示一个栈只需要一个指向其顶部元素的指针。当你对队列执行类似操作时，则需要两个指针：一个指向第一个元素，另一个指向最后一个元素。没有前者就无法出队，没有后者就无法入队。

为了解决这个问题，你在 `lists.h` 中定义了以下结构体类型：

```c
typedef struct lst_queue_t {
void *first;
void *last;
} lst_queue_t;
```

这使得你可以按如下方式定义一个新队列：

```c
lst_queue_t queue = {};
```

然后，你可以使用清单 4-24 中所示的宏来处理链表队列。

处理后的Markdown文档如下：

```markdown
清单 4-24.

```c
#define LST_dequeue(q) ({                   \
    lst_queue_t *_q_p = &(q);               \
    item_t *_it_p = _q_p->first;            \
    if (_it_p) {                            \
      _q_p->first = _it_p->next;            \
      if (_it_p->next) _it_p->next = NULL;  \
      else _q_p->last = NULL;               \
      }                                     \
    _it_p;                                  \
    })
#define LST_enqueue(q, it) {                               \
    lst_queue_t *_q_p = &(q);                              \
    item_t *_it_p = &(it);                                 \
    if (_q_p->last) ((item_t *)_q_p->last)->next = _it_p;  \
    else _q_p->first = _it_p;                              \
    _q_p->last = _it_p;                                    \
    _it_p->next = NULL;                                    \
    }
#define LST_first(q) (q.first)
#define LST_list_queue(q) LST_list_queue_plus(q, lst_do_nothing)
#define LST_list_queue_plus(q, fun) {   \
    item_t *_next = (q).first;          \
    int k = 0;                          \
    if (_next) {                        \
      while (_next) {                   \
        printf("%3d: %p", k++, _next);  \
        fun(_next);                     \
        printf("\n");                   \
        _next = _next->next;            \
        }                               \
      }                                 \
    else {                              \
      printf("队列为空\n");          \
      }                                 \
    }
#define LST_queue_size(q) ({    \
    item_t *_it_p = (q).first;  \
    int _k = 0;                 \
    while (_it_p) {             \
      _k++;                     \
      _it_p = _it_p->next;      \
      }                         \
    _k;                         \
    })
#define LST_q_is_empty(q) (LST_queue_size(q) == 0)
```
处理链表队列的宏

与清单 4-11 中所示的链表栈宏相比，并没有全新的内容。但有几个点值得注意。

首先，你必须初始化新队列，使得 `first` 和 `last` 指针都为空。否则几乎必然会导致程序崩溃。这很明显，不是吗？

在 `LST_dequeue()` 中，你保存了指向第一个元素的指针 `_it_p`（第 3 行），并且仅当该指针不为 `NULL` 时才继续执行实际的出队操作。第 5 行非常直接：你将队列的起始位置设置为下一个元素。但这还不够：如果你刚刚出队的元素后面没有其他元素，那就意味着 `next` 指针为 `NULL`。但这同时也意味着你在第 5 行将队列的 `first` 指针设置为了 `NULL`。接着，你还必须将队列的 `last` 指针也设置为 `NULL`（第 7 行）。换句话说，如果你从队列中移除其最后一个元素，你必须留下一个格式正确的空队列。

严格来说，第 6 行是不必要的。它所做的只是确保被出队元素的 `next` 指针为 `NULL`。虽然你不需要重置它，但完全地将元素出队会更整洁（也更安全）。

`LST_queue_size()` 和 `LST_stack_size()` 之间唯一的区别在于访问第一个/顶部元素的方式：对于队列是 `(q).first`（清单 4-24 的第 37 行），而对于栈则直接是 `st`（清单 4-11 的第 31 行）。如果你愿意，你可以定义一个名为 `LST_size()` 的宏，它接受第一个元素作为参数，然后通过下面两个单行宏来调用它：

```
LST_queue_size(q)  LST_size((q).first)
LST_stack_size(st) LST_size(st)
```

但这似乎并非必要。类似地，你也可以合并列表宏：

```
LST_list_queue_plus(q, fun)  LST_list((q).first, fun, "Queue")
LST_list_stack_plus(st, fun) LST_list(st, fun, "Stack")
```

然后，你只需要将清单 4-11 的第 14 行和清单 4-24 的第 33 行替换为：

```
printf("%s empty\n", what); \
```

其中 `what` 是 `LST_list()` 第三个参数的名称。

我把这些修改留给你来决定。我对此没有意见，因为出于调试目的，你可能希望为栈添加一个 `printf()`，而不为队列添加，反之亦然。

关于 `LST_q_is_empty()`，你不能简单地比较队列结构的第一个和最后一个指针，因为在基于数组的队列中，第二个索引指向一个空闲的数组元素，而在链表队列中，第二个指针指向一个已入队的元素。因此，当队列只包含一个元素时，链表队列的队列结构中的这两个指针也是相同的。

与栈一样，请记住，你可以将同一个元素多次入队到基于数组的队列中，但不能入队到链表队列中。这是因为，与栈的情况类似，这样做会破坏指针链，导致灾难性后果。

清单 4-25 展示了一些用于链表队列的宏使用示例，清单 4-26 显示了相应的输出。
```

# 链表队列

```c
//---------- 链表队列。
printf("\n\n=== 链表队列\n");
lst_queue_t queue = {};
item_t first = { NULL, 101 };
item_t second = { NULL, 202 };
item_t third = { NULL, 303 };
printf("\n 入队第一个元素\n");
LST_enqueue(queue, first);
printf("入队第二个元素\n");
LST_enqueue(queue, second);
printf("入队第三个元素\n");
LST_enqueue(queue, third);
LST_list_queue_plus(queue, print_value);
printf("队列大小: %d\n", LST_queue_size(queue));
item_t *it_ptr = LST_dequeue(queue);
printf("\n 出队元素 %p %d\n", it_ptr, (it_ptr) ? it_ptr->value : -1);
it_ptr = LST_dequeue(queue);
printf("\n 出队元素 %p %d\n", it_ptr, (it_ptr) ? it_ptr->value : -1);
item_t fourth = { NULL, 404 };
printf("入队第四个元素\n");
LST_enqueue(queue, fourth);
LST_list_queue_plus(queue, print_value);
it_ptr = LST_dequeue(queue);
printf("\n 出队元素 %p %d\n", it_ptr, (it_ptr) ? it_ptr->value : -1);
it_ptr = LST_first(queue);
printf("第一个元素: %p %d\n", it_ptr, it_ptr->value);
it_ptr = LST_dequeue(queue);
printf("\n 出队元素 %p %d\n", it_ptr, (it_ptr) ? it_ptr->value : -1);
it_ptr = LST_dequeue(queue);
printf("\n 出队元素 %p %d\n", it_ptr, (it_ptr) ? it_ptr->value : -1);
printf("队列大小: %d\n", LST_queue_size(queue));
LST_list_queue_plus(queue, print_value);
```

## 链表队列的使用示例输出

```
=== 链表队列
入队第一个元素
入队第二个元素
入队第三个元素
0: 0x7ffd58604250  101
1: 0x7ffd58604260  202
2: 0x7ffd58604270  303
队列大小: 3
出队元素 0x7ffd58604250 101
出队元素 0x7ffd58604260 202
入队第四个元素
0: 0x7ffd58604270  303
1: 0x7ffd58604280  404
出队元素 0x7ffd58604270 303
第一个元素: 0x7ffd58604280 404
出队元素 0x7ffd58604280 404
出队元素 (nil) -1
队列大小: 0
队列为空
```

## 总结

在本章中，你了解了栈和队列之间的区别，并学习了如何将它们实现为数组和链表。特别是，你学习了如何实现表 4-1 中总结的宏。

### 表 4-1. 栈和队列的宏

| 用途 |   | 栈 |   | 队列 |
| --- | --- | --- | --- | --- |
|   | 基于数组 | 链表 | 基于数组 | 链表 |
| 创建新 | `LST_new_stack_a` |   | `LST_new_queue_a` |   |
| 释放 | `LST_free_stack_a` |   | `LST_free_queue_a` |   |
| 获取容量 | `LST_get_capacity_a` |   | `LST_get_q_capacity_a` |   |
| 获取大小 | `LST_get_size_a` | `LST_stack_size` | `LST_get_q_size_a` | `LST_queue_size` |
| 测试是否为空 | `LST_is_empty_a` | `LST_is_empty` | `LST_q_is_empty_a` | `LST_q_is_empty` |
| 测试是否为满 | `LST_is_full_a` |   | `LST_q_is_full_a` |   |
| 列出 | `LST_list_a` `LST_list_a_plus` | `LST_list_stack` `LST_list_stack_plus` | `LST_list_qa` `LST_list_qa_plus` | `LST_list_queue` `LST_list_queue_plus` |
| 获取第一个元素 | `LST_top_a` | `LST_top` | `LST_first_a` | `LST_first` |
| 添加元素 | `LST_push_a` | `LST_push` | `LST_enqueue_a` | `LST_enqueue` |
| 移除元素 | `LST_pop_a` | `LST_pop` | `LST_dequeue_a` | `LST_dequeue` |
| 设置容量 | `LST_set_capacity_a` |  | `LST_set_q_capacity_a` |  |

请注意，在链表实现的栈和队列中，不需要创建、释放、获取或设置容量，也不需要测试是否为满。

### 表 4-2. 基于数组的栈和队列的函数

表 4-2 总结了用于基于数组的列表的函数。链表实现唯一需要的函数是空函数 `lst_do_nothing()`。

| 用途 | 栈 | 队列 |
| --- | --- | --- |
| 创建新 | `lst_new_stack_a` | `lst_new_queue_a` |
| 列出 | `lst_list_a` | `lst_list_qa` |
| 获取或移除第一个元素 | `lst_top_a` | `lst_first_a` |
| 添加元素 | `lst_push_a` | `lst_enqueue_a` |
| 设置容量 | `lst_set_capacity_a` | `lst_set_q_capacity_a` |