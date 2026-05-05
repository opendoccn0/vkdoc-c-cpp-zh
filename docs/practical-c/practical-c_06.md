# 6. 字符串工具

在 C 语言中，字符串是以空字符结尾的字符数组。你可以使用标准头文件 `string.h` 中声明的一系列函数来操作它们，但这有两个缺点：

*   在运行时定义新 C 字符串的唯一方法是从堆中分配内存，并且你有责任在不再需要该字符串时释放已分配的内存。未能这样做会导致内存泄漏，随着时间的推移，会消耗所有可用内存并导致崩溃。与动态分配字符串相关的一个常见错误是在使用完内存块之前就释放了它：一切似乎都会正常工作，直到你再次分配该内存区域并尝试将其用于不同目的。
*   C 字符串操作是不安全的，因为 C 语言不提供运行时检查来确保你对字符串的更新在其边界内。一个常见的错误是修改字符串超出其末尾，从而破坏内存并导致严重的崩溃。

在本章中，我将向你展示如何使字符串更安全。这会增加一些开销，但为确保避免内存泄漏和内存损坏，这是一个很小的代价。使 C 字符串更安全的两件事是：

*   在 C 语言提供的标准内存管理之上增加一层缓冲区管理。
*   根据字符串边界检查更新。

本章使用“字符串”一词来指代两个不同的实体：标准的以空字符结尾的字符串和封装标准字符串的结构。我将标准字符串称为 C 字符串，但仅在必要时才这样做，以避免混淆这两种类型。

正如你将看到的，本章描述的功能严重依赖宏。正如你在第 2 章中学到的，当同一个参数在宏主体中出现多次时，宏是不安全的。本章的其余部分描述了宏的“不安全”版本，因为这通常使宏更容易理解。但宏的两个版本都包含在本书附带的源代码中。



## 字符串分配与释放

确保所有已分配内存都被释放的最佳方法是建立一个自动机制来替你完成，例如：

```
STR_setup;
...
Str *a_new_string = STR_new("whatever you like");
...
STR_dismantle;
```

其中，`STR_setup` 是一个宏，用于定义一个空的字符串指针栈；`STR_new()` 是一个宏，用于分配一个新字符串，将其设置为 `"whatever you like"`，并将其压入栈中；而 `STR_dismantle` 是一个宏，用于释放栈上的所有字符串。

清单 6-1 展示了 `Str` 的类型定义以及这三个宏的展开形式。

```
typedef struct Str Str;
struct Str {
char   *s;    // C 字符串
Str    *up;   // 栈中上一级
Str    *down; // 栈中下一级
size_t size;  // 分配块的大小
Str    **stack_p;
};
#define STR_setup {       \
Str *str_stack = NULL;
#define STR_list() str_list(str_stack)
#define STR_new(s) str_new(&str_stack, 0, s, '\0')
#define STR_release(str) str_release(&(str))
#define STR_release_all() str_release_all(str_stack)
#define STR_dismantle          \
str_release_all(str_stack);  \
}
清单 6-1.
动态字符串机制
```

如你所见，`Str` 是一个结构体，它将一个 C 字符串、两个指向同类型结构的指针以及一个指向另一个 `Str` 指针的指针组合在一起。`size` 组件仅用于调试，你可以通过在 `str.h` 中将 `STR_LOG` 的 `#define` 从 `1` 改为 `0` 来关闭它。

`STR_setup` 在打开一个花括号后定义了一个空栈，而 `STR_dismantle` 在释放所有已分配的字符串后关闭该花括号。花括号很重要，因为除了限定字符串及其栈的作用域外，它还能防止内存泄漏：一段包含 `STR_setup` 但没有 `STR_dismantle` 的代码将无法编译。

显然，如果你执意要制造混乱，你总能做到，但关键在于你不会因疏忽而犯错。只要你不乱动这些宏，它们就能防止你犯下许多错误。

除了清单 6-1 中展示的宏之外，`str.h` 还定义了以下宏：

```
#define STR_crash(e) str_crash(e, __FILE__, __LINE__)
#define STR_list_str(str) str_list(str)
#define STR_new_str(str, s) str_new(&(str), 0, s, '\0')
#define STR_newn(len, s, c) str_new(&str_stack, len, s, c)
#define STR_newn_str(str, len, s) str_new(&(str), len, s, c)
#define STR_release_all_str(str) str_release_all(str)
```

`STR_new()` 分配一个新的 `Str`，其字符数恰好足以存储整个现有字符串 `s` 的副本；而 `STR_newn()` 则分配一个长度为 `len` 的新 C 字符串，如果 `s` 比 `len` 长，则截断 `s` 的副本，如果 `s` 较短，则用最后一个参数提供的字符填充 `s` 的副本。

你可以使用 `STR_crash()` 来报告灾难性问题并中止程序。

请注意，大多数宏都有两个版本，其中一个版本在其名称后附加了 `_str`（唯一的例外是 `STR_crash()`、`STR_setup`、`STR_release()` 和 `STR_dismantle`）。不带后缀的版本依赖于局部变量 `str_stack`，而带后缀的版本则从作为参数传递的 `Str` 结构中获取栈指针。这是可行的，因为 `Str` 的 `stack_p` 组件始终提供指向栈的指针。

这些宏依赖于以下五个函数：

```
void str_crash(char *e, char *file, int line);
void str_list(Str *str);
Str *str_new(Str **str_p, size_t len, char *s, char pad);
void str_release(Str **str);
void str_release_all(Str *str);
```

### str_new()

`str_new()` 的完整代码如清单 6-2 所示。

```
1\. //--------------------------------------------------------------------- str_new
2\. Str *str_new(Str **str_p, size_t len, char *s, char pad) {
3\. #if STR_LOG
4\.   if (pad == '\0') printf("=== str_new: %p %zu \"%s\" '\\0'", *str_p, len, s);
5\.   else printf("=== str_new: %p %zu \"%s\" '%c'", *str_p, len, s, pad);
6\. #endif
7\.   Str **str_stack_p = str_p;
8\.   if (*str_stack_p != NULL) {
9\.     str_stack_p = (*str_p)->stack_p;
10\.     if (str_stack_p == NULL) {
11\.       STR_crash("str_new: Str->stack_p found to be NULL");
12\.       }
13\.     }
14.
15\.   // 如果 len > 0，则为终止的 '\0' 加 1。总得有人来做这件事，
16\.   // 而且用户需要一个能容纳 len 个字符空间的 C 字符串...
17\.   if (len == 0  &&  s != NULL) len = strlen(s);
18\.   size_t size = sizeof(Str) + ((len == 0) ? 0 : len + 1);
19.
20\.   // 分配所需的内存块。
21\.   void *blk = malloc(size);
22\.   if (blk == NULL) {
23\.     char mess[40];
24\.     sprintf(mess, "str_new: Failed to allocate %lu bytes", size);
25\.     STR_crash(mess);                                                         // ==>
26\.     }
27.
28\.   // 将块地址压入 Str 栈。
29\.   Str *new_str = (Str *)blk;
30\.   new_str->up = NULL;
31\.   new_str->down = *str_stack_p;
32\.   new_str->size = size;
33\.   new_str->stack_p = str_stack_p;
34\.   if (*str_stack_p != NULL) (*str_stack_p)->up = new_str;
35\.   *str_stack_p = new_str;
36.
37\.   // 处理 C 字符串。
38\.   char *chars = NULL;
39\.   if (len > 0) {
40\.     chars = (char *)(blk + sizeof(Str));
41\.     size_t n_copy = 0;
42\.     if (s != NULL) {
43\.       size_t s_size = strlen(s);
44\.       n_copy = (s_size < len) ? s_size : len;
45\.       memcpy(chars, s, n_copy);
46\.       }
47\.     if (n_copy < len) memset(chars + n_copy, pad, len - n_copy);
48\.     chars[len] = '\0';
49\.     }
50\.   new_str->s = chars;
51.
52\. #if STR_LOG
53\.   printf("-> %p\n", blk);
54\. #endif
55\.   return new_str;
56\.   } // str_new
清单 6-2.
str_new()
```

清单 6-3 展示了 `str_crash()`。

```
//------------------------------------------------------------------- str_crash
void inline str_crash(char *e, char *file, int line) {
fprintf(stderr, "STR error \"%s\" (file %s; line %d)\n", e, file, line);
fflush(stderr);
abort();
} // str_crash
清单 6-3.
str_crash()：报告灾难性问题
```

`str_new()` 的行为由最后两个参数 `len` 和 `s` 的值决定（清单 6-2 的第 2 行）。第一个参数 `str_p` 隐藏在宏 `STR_new()` 和 `STR_newn()` 内部，并通过相应的 `_str` 宏显式地作为参数传递。在第一种情况下，它是指向默认栈的指针；而在第二种情况下，它是指向属于你想要添加新字符串的栈的 `Str` 的指针。

当你分配一个栈的第一个字符串时，必须使用不带 `_str` 的形式，因为还没有现成的字符串可以作为 `_str` 宏的第一个参数传递。在这种情况下，第一个参数（以及第 7 行定义和设置的 `str_stack_p`）指向一个包含 `NULL` 指针的变量。因此，第 8 行的 `if` 语句条件不成立。

但是，当你分配后续字符串并决定使用某个 `_str` 宏时，`str_p` 包含一个变量的地址，该变量包含一个指向现有 `Str` 的指针。因此，第 8 行的 `if` 条件成立，并且在第 9 行你将 `str_stack_p` 设置为包含栈指针的变量的地址（该指针存储在你作为第一个参数传递的字符串的 `stack_p` 组件中）。在这种情况下，`str_stack_p` 不允许为 `NULL`，因为这意味着你正在使用一个已被释放或已损坏的 `Str` 结构作为宏的第一个参数。这就是为什么如果 `str_stack_p` 为 `NULL`，你唯一能做的就是崩溃程序（第 11 行）。

`len` 决定了 `str_new()` 为 C 字符串分配多少空间。



如果 `len` 为 `0`，该函数会从堆中精确分配足够的内存空间，将作为第三个参数传入的字符串内容复制到新分配的 `Str` 结构的 `s` 组件中。这意味着你可以通过调用 `STR_new(NULL)` 来获得一个新的空 `Str`。

如果 `len` 大于 `0` 且 `s` 为 `NULL`，该函数会从堆中分配 `len+1` 个字符，以及存储新 `Str` 结构所需的内存，并将结构的 `s` 组件设置为指向第一个未用于 `Str` 结构的字符。然后，它会将新的 C 字符串初始化为空格。

最后，如果参数 `len` 和 `s` 都不为零，该函数的处理方式与 `s` 为 `NULL` 时类似，但不会将整个分配的 C 字符串初始化为空格，而是将 `s` 复制到其中。当 `s` 包含的字符数超过 `len` 时，该函数仅将 `s` 的前 `len` 个字符复制到新分配的 C 字符串中。当 `s` 的字符数少于 `len` 时，`str_new()` 在将 `s` 复制到新的 C 字符串后，会用空格填充剩余部分。

请注意，无法创建一个 C 字符串长度为 0 的 `Str`。如果你执行以下任一操作：

```
Str *str = STR_new("");
```

或

```
Str *str = STR_newn(0, "", ' ');
```

都不会创建 C 字符串。也就是说，`str->s` 不会指向一个空的 C 字符串，而是保持为 `NULL`。这是因为在清单 6-2 的第 18 行，当 `len == 0` 时，没有为终止符 `'\0'` 分配空间。然后，与第 18 行一致，第 48 行（设置终止符 `'\0'`）仅在 `len > 0` 时执行（在第 39 行检查）。

我不明白为什么你会分配一个带有空 C 字符串的 `Str` 结构，但如果你想要这样做，你或许可以将第 18 行替换为：

```
size_t size = sizeof(Str) + len + 1;
```

并移除第 39 行中 `len > 0` 的检查。这看起来足够简单，但我可能忽略了一些东西，而且由于我没有尝试过，如果它不起作用，请不要抱怨！

清单 6-2 的第 18 行确保，如果 `len` 大于 `0`，在为其分配空间时会添加一个额外的字符用于 C 字符串的终止。使用 `0` 来决定是否将作为第三个参数传入的整个字符串复制到新分配的 C 字符串，意味着你无法分配一个空的 C 字符串。也就是说，分配的 C 字符串将始终至少包含一个字符（除了末尾的 `'\0'`）。如果你正在考虑将 `0` 改为 `-1`，请再想想：`len` 的类型是 `size_t`，它是无符号的。你不能向 `str_new()` 传递一个负数作为第二个参数。

第 18 行计算要分配的内存块大小，即 `Str` 结构的大小加上新 C 字符串所需的字符数。其思路是在第 21 行一次性分配你所需的所有内容。

第 29 行仅为了方便而存在，这样你可以编写更清晰的代码，避免不必要的类型转换。

在第 30 到 35 行，你将新分配的 `Str` 结构推入现有的字符串栈顶。

对我来说，使用栈（即后进先出）比使用队列（即先进先出）更有“编程意义”，因为当你处理完字符串并释放所有内容时，以相反的顺序（从最后分配的开始）将内存块归还给堆会更优雅（并且可能效率稍高）。

第 38 到 50 行处理了由 `len` 和 `s` 的值引起的所有可能情况。如果 `len` 不为 `0` 且 `s` 为 `NULL`，你只需要做：

```
memset(chars, ' ', len);
chars[len] = '\0';
```

如果 `s` 是一个非 `NULL` 指针，在第 43 到 45 行，你将 `s` 的前 `len` 个字符复制到 `chars`（如果 `s` 的长度不超过 `len` 个字符，则复制整个 `s`）。然后，如果 `s` 比 `chars` 短，你在第 47 行用 `pad` 字符填充 `chars` 的剩余部分。

### str_release()

`str_release()` 的完整代码如清单 6-4 所示。

```
1\. //----------------------------------------------------------------- str_release
2\. void str_release(Str **str_p) {
3\.   Str *str = *str_p;
4\.   if (str == NULL) return;                                                //==>
5\. #if STR_LOG
6\.   printf("=== str_release: %p %p \"%s\"\n", *str->stack_p, str, str->s);
7\. #endif
8.
9\.   Str *up = str->up;
10\.   Str *down = str->down;
11\.   if (up == NULL) { // str 位于栈顶
12\.     if (down == NULL) {
13\.       *str->stack_p = NULL; // 栈中没有其他字符串
14\.       }
15\.     else {
16\.       *str->stack_p = down;
17\.       down->up = NULL;
18\.       }
19\.     }
20\.   else if (down == NULL) { // str 位于栈底
21\.     up->down = NULL;
22\.     }
23\.   else { // str 位于栈中间
24\.     up->down = down;
25\.     down->up = up;
26\.     }
27\.   free(str);
28\.   *str_p = NULL; // 如果再次使用，可能会强制导致崩溃
29\.   } // str_release
清单 6-4.
str_release()
```

第 4 行是对尝试双重释放字符串的“宽容”反应：它简单地忽略该操作。

一个更激烈的替代方案可能是中止程序。要做到这一点，你只需要将第 4 行的 `return` 替换为类似 `CRASH("Attempted to release a NULL pointer")` 的语句。

`str_release()` 需要做的就是将 `Str` 结构从栈中移除（第 9 到 26 行），并通过 `free()`（第 27 行）将其归还给堆。图 6-1 以图形方式展示了如何从栈中间“解钩”一个字符串。

![A372471_1_En_6_Fig1_HTML.jpg](img/A372471_1_En_6_Fig1_HTML.jpg)

图 6-1.

从栈中间移除一个字符串

在图 6-1 的上半部分，B->up 是 A（清单 6-4 的第 8 行），B->down 是 C（第 10 行）。要移除 B，如图所示的下半部分，A->down 需要指向 C（第 24 行），而 C->up 需要指向 A（第 25 行）。

但是，如果你需要移除位于栈顶或栈底的结构呢？请查看图 6-2。

![A372471_1_En_6_Fig2_HTML.jpg](img/A372471_1_En_6_Fig2_HTML.jpg)

图 6-2.

从栈顶或栈底移除一个字符串

要移除顶部的 `Str`（图 6-2 中的 A），你需要将 B->up 设置为 `NULL`；而要移除底部的 `Str`（图中的 B），你需要将 A->down 设置为 `NULL`。在编程上，你可以很容易地确定 A 是顶部，因为 A->up 是 `NULL`。类似地，B 显然位于栈底，因为 B->down = `NULL`。

总之，为了涵盖到目前为止检查的所有可能性，你需要执行以下操作：

```
if (str->up == NULL) { // str 位于栈顶
str->down->up = NULL;
// 同时将栈地址设置为 str->down
}
if (str->down == NULL) { // str 位于栈底
str->up->down = NULL;
}
if (str->down != NULL  &&  str->down != NULL) { // str 位于栈中间
str->down->up = str->up;
str->up->down = str->down;
}
```

但还有一个你尚未考虑的情况：如果你想移除栈中唯一的字符串怎么办？在这种情况下，`up` 和 `down` 都是 `NULL`。你需要执行以下操作：

```
if (str->down == NULL  &&  str->down == NULL) { // str 是栈中唯一的元素
// 将栈地址设置为 NULL
}
```

如果你重新组织这四种情况以最小化 `if` 语句的数量，就会得到清单 6-4 中的代码。

在我们继续之前，请注意第 4 行与第 28 行一起，可以防止你在尝试两次释放同一个字符串时造成混乱。但是，显然，如果你执行类似以下操作：

```
Str *str1 = str;
STR_release(str);
STR_release(str1);
```

程序将会崩溃，因为第一次执行 `STR_release()` 会将 `str` 设置为 `NULL`，但 `str1` 保持不变。



### str_release_all()

`str_release_all()` 的完整代码如代码清单 6-5 所示。

```
//------------------------------------------------------------- str_release_all
void str_release_all(Str *str) {
#if STR_LOG
printf("=== str_release_all\n");
#endif
if (str != NULL) {
Str **stack_p = str->stack_p;
while (*stack_p != NULL) {
Str *p = *stack_p;
*stack_p = (*stack_p)->down;
p->down = NULL;
p->s = NULL;
p->stack_p = NULL;
p->up = NULL;
free(p);
}
}
} // str_release_all
代码清单 6-5.
str_release_all()
```

在学习了 `str_release()` 之后，`str_release_all()` 应该就很简单了。请注意，操作完成后无需将栈指针设置为 `NULL`，因为底部字符串的 `down` 组件已被设置为 `NULL`。另外还要注意，在这种情况下，你不能用 `do` 循环替换 `while` 循环；否则，你将无法在空栈上调用 `str_release_all()`，这会有导致崩溃的严重风险。

作为释放整个栈后防止重复使用字符串的额外保护措施，在释放结构体之前，栈上每个 `Str` 内的所有指针都会被设置为 `NULL`。这遵循了“宁可崩溃，也不使用无效指针”的原则。

### str_list()

`str_list()` 的完整代码如代码清单 6-6 所示。

```
1\. //-------------------------------------------------------------------- str_list
2\. void str_list(Str *str) {
3\.   if (str == NULL  ||  (str = *str->stack_p) == NULL) {
4\.     printf("Nothing to list\n");
5\.     }
6\.   while (str != NULL) {
7\.     char *s = (char *)((void *)str + sizeof(Str));
8\.     size_t s_len = str->size - sizeof(Str);
9\.     if (s_len > 0) s_len--;
10\.     printf("%p %zu\n\tallocated(%zu):\t\"", str, str->size, s_len);
11\.     for (int i = 0; i s == NULL) printf("\tcurrent(0):\tnull\n");
14\.     else printf("\tcurrent(%zu):\t\"%s\"\n", strlen(str->s), str->s);
15\.     str = str->down;
16\.     }
17\.   } // str_list
代码清单 6-6.
str_list()
```

以下是一个列表条目的示例：

```
0x94b100 40
allocated(5):    "12345"
current(5):      "12345"
```

利用 `Str` 的 `size` 组件，你可以计算已分配字符串的长度（第 8 行），并尽可能安全地显示该字符串（第 11 和 12 行），而无需依赖其终止符 `NULL`。

我很少在 `if` 语句的条件中使用赋值操作。我在第 3 行这样做了，因为我不喜欢另一种写法。否则，你就得将第 3 到第 5 行替换为类似下面的代码：

```
if (str == NULL) {
printf("Nothing to list\n");
}
else {
str = *str->stack_p);
if (str == NULL) printf("Nothing to list\n");
}
```

最初，当 `str_release_all()` 发现空栈时，显示的文字是 `"List empty"`。但那是在我引入 `STR_release_all_str()` 之前。有了这个新宏，很容易就能以 `NULL` 指针作为参数来执行 `str_release_all()` 函数。原来的提示信息因此变得有些不准确了。

### 一些示例

代码清单 6-7 展示了一个用于测试字符串分配和释放的函数。

```
1\. //----------------------------------------------------- test_allocation_release
2\. void test_allocation_release(void) {
3\.   STR_setup;
4.
5\.   Str *str_12345 = STR_new("12345");
6\.   Str *str_10_NULL = STR_newn_str(str_12345, 10, NULL, ' ');
7\.   Str *str_8_abcdef = STR_newn_str(str_10_NULL, 8, "abcdef", '\0');
8\.   Str *str_6_abcdefghi = STR_newn(6, "abcdefghi", ' ');
9\.   STR_list_str(str_6_abcdefghi);
10.
11\.   printf("-------------------------------------------------------A\n");
12.
13\.   STR_release(str_6_abcdefghi);
14\.   STR_list_str(str_12345);
15\.   STR_release(str_10_NULL);
16\.   STR_list_str(str_8_abcdef);
17.
18\.   printf("-------------------------------------------------------B\n");
19.
20\.   str_8_abcdef->s[2] = '{';
21\.   str_8_abcdef->s[3] = '}';
22\.   str_8_abcdef->s = "this is good!";
23\.   STR_list();
24.
25\.   printf("-------------------------------------------------------C\n");
26.
27\.   str_10_NULL = STR_newn(10, NULL, '@');
28\.   (void)STR_new("12345");
29\.   STR_release(str_12345);
30\.   STR_list();
31\.   STR_release_all_str(str_10_NULL);
32\.   STR_list();
33.
34\.   printf("-------------------------------------------------------D\n");
35.
36\.   Str *str_1 = STR_new("1");
37\.   STR_release(str_1);
38\.   STR_list();
39.
40\.   STR_dismantle;
41.
42\.   } // test_allocation_release
代码清单 6-7.
test_allocation_release()
```

在分配了一些字符串（第 5 到 8 行）之后，它在第 13 行释放了栈顶的字符串，并在第 15 行释放了栈中间的一个字符串。在第 20 和 21 行，它修改了一个已分配的字符串，并在第 22 行用一个预定义的字符串替换了它。在第 29 行，它释放了栈底部的字符串（因为 `str_12345` 是第一个被分配的）。最后，在第 37 行，它释放了栈中唯一的字符串。

代码清单 6-8 展示了 `test_allocation_release()` 产生的输出。



```
1\. === str_new: (nil) 0 "12345" '\0'-> 0x250d010
2\. === str_new: 0x250d010 10 "(null)" ' '-> 0x250d050
3\. === str_new: 0x250d050 8 "abcdef" '\0'-> 0x250d090
4\. === str_new: 0x250d090 6 "abcdefghi" ' '-> 0x250d0d0
5\. 0x250d0d0 47
6\.     allocated(6):   "abcdef"
7\.     current(6):     "abcdef"
8\. 0x250d090 49
9\.     allocated(8):   "abcdef"
10\.     current(6):     "abcdef"
11\. 0x250d050 51
12\.     allocated(10):    "          "
13\.     current(10):      "          "
14\. 0x250d010 46
15\.     allocated(5):    "12345"
16\.     current(5):      "12345"
17\. -------------------------------------------------------A
18\. === str_release: 0x250d0d0 0x250d0d0 "abcdef"
19\. 0x250d090 49
20\.     allocated(8):    "abcdef"
21\.     current(6):      "abcdef"
22\. 0x250d050 51
23\.     allocated(10):    "          "
24\.     current(10):      "          "
25\. 0x250d010 46
26\.     allocated(5):    "12345"
27\.     current(5):      "12345"
28\. === str_release: 0x250d090 0x250d050 "          "
29\. 0x250d090 49
30\.     allocated(8):    "abcdef"
31\.     current(6):      "abcdef"
32\. 0x250d010 46
33\.     allocated(5):    "12345"
34\.     current(5):      "12345"
35\. -------------------------------------------------------B
36\. 0x250d090 49
37\.     allocated(8):    "ab{}ef"
38\.     current(13):     "this is good!"
39\. 0x250d010 46
40\.     allocated(5):    "12345"
41\.     current(5):      "12345"
42\. -------------------------------------------------------C
43\. === str_new: 0x250d090 10 "(null)" '@'-> 0x250d050
44\. === str_new: 0x250d050 0 "12345" '\0'-> 0x250d0d0
45\. === str_release: 0x250d0d0 0x250d010 "12345"
46\. 0x250d0d0 46
47\.     allocated(5):    "12345"
48\.     current(5):      "12345"
49\. 0x250d050 51
50\.     allocated(10):    "@@@@@@@@@@"
51\.     current(10):      "@@@@@@@@@@"
52\. 0x250d090 49
53\.     allocated(8):    "ab{}ef"
54\.     current(13):     "this is good!"
55\. === str_release_all
56\. Nothing to list
57\. -------------------------------------------------------D
58\. === str_new: (nil) 0 "1" '\0'-> 0x250d090
59\. === str_release: 0x250d090 0x250d090 "1"
60\. Nothing to list
61\. === str_release_all
清单 6-8.
`test_allocation_release()` 的输出
```

`test_allocation_release()`（清单 6-7）中第 5 行第一个字符串的分配，由清单 6-8 第 1 行的 `str_new()` 记录为：

```
=== str_new: (nil) 0 "12345" '\0'-> 0x250d010
```

操作前栈的地址是 `(nil)`（即 `NULL`），`str_new()` 的另外两个参数显示为：`len` 参数为 `0`，`s` 参数为预定义字符串 `"12345"`。新分配字符串的地址（与分配后栈的地址一致）是 `0x250d010`。

之后，程序分配了一个包含 10 个字符的 C 字符串且没有预定义字符串的字符串。接着，它分配了两个带有预定义字符串的 `Str`，这两个预定义字符串分别比分配的 C 字符串短和长。

`STR_list()` 显示第三个字符串，该字符串在清单 6-7 的第 7 行通过以下代码分配：

```
Str *str_8_abcdef = STR_newn_str(str_10_NULL, 8, "abcdef", '\0');
```

显示结果如下：

```
0x250d090 49
allocated(8):    "abcdef"
current(6):      "abcdef"
```

虽然分配了八个字符，但末尾的两个字符没有显示，因为使用了 `NULL` 字符进行填充，而 `str_list()` 在遇到第一个 `NULL` 时会停止显示字符（清单 6-6 的第 11 行）。

请注意，在一种情况下，已释放字符串的内存块被再次分配：输出第 2 行（测试函数第 6 行）中地址为 `0x250d050` 处分配的 51 字节，在输出第 28 行（函数第 15 行）被释放，然后在输出第 43 行（函数第 27 行）被再次分配。

函数的第 20 到 22 行表明，你可以正常访问和替换已分配的 C 字符串。输出的第 52 到 54 行显示，在包含 `"ab{}ef\0\0"` 的 C 字符串中分配然后修改的八个字符仍然是 `Str` 结构的一部分，但在执行函数第 22 行后，该结构的 `s` 组件指向常量字符串 `"this is good!"`。

尽管 `Str` 结构已经“忘记”了指向 `"ab{}ef\0\0"` 的指针，但这不会导致内存泄漏，因为该 C 字符串是作为以 `Str` 结构开头的内存块的一部分分配的。因此，`free()` 会将 C 字符串与 `Str` 结构一起释放。

当你不再需要已分配的 C 字符串时，可能会想将其释放回堆，同时保留 `Str` 结构。最简单的方法是执行：

```
my_str = (Str *)realloc((void *)my_str, sizeof(Str));
```

这行得通，但前提是 `my_str` 指向的地址保持不变。否则，栈中最多会有两个指针失效（`my_str->up->down` 和 `my_str->down->up`，除非 `my_str->up` 和 `my_str->down` 中有一个或两个为 `NULL`）。此外，如果你将 `my_str` 赋值给了其他变量，比如 `my_str1 = my_str`，那么 `my_str1` 也会失效。

你不能依赖已分配块的地址保持不变，即使新块比原始块小（就像上面释放 `Str` 结构的 C 字符串时总是出现的情况一样）。我的建议是，不要担心为 C 字符串分配的空间。

另一件事：如果需要，你可以用一行代码重新激活最初分配的 C 字符串（是的，我已经测试过）：

```
if (str->size > sizeof(Str)) str->s = (char *)((void *)str + sizeof(Str));
```

其中 `str` 的类型是 `(Str *)`。



### 多栈

你可以在同一个函数内创建不同的栈，并同时对它们进行操作，如清单 6-9 所示。

```
1\. //-------------------------------------------------------- test_multiple_stacks
2\. void release_fun(Str *str) {
3\.   STR_release(str);
4\.   }
5\. void test_multiple_stacks(void) {
6\.   STR_setup;
7\.     printf("------------------------------------------ outer stack\n");
8\.     Str *str_1 = STR_new("1");
9\.     Str *str_2 = STR_new("2");
10\.     Str *str_3 = STR_new("3");
11\.     STR_list();
12\.     STR_setup;
13\.       printf("---------------------------------------- inner stack\n");
14\.       Str *str_1 = STR_new("1");
15\.       Str *str_2 = STR_new("2");
16\.       STR_list();
17\.       STR_release(str_2);
18\.       Str *str_4 = STR_new_str(str_3, "4");
19\.       STR_release(str_3);
20\.       release_fun(str_4);
21\.       printf("str_3=%p; str_4=%p\n", str_3, str_4);
22\.       STR_list();
23\.       STR_dismantle;
24\.     printf("------------------------------------------ outer stack\n");
25\.     STR_list();
26\.   STR_dismantle;
27\.   } // test_multiple_stacks
清单 6-9.
test_multiple_stacks()
```

清单 6-10 展示了该程序的输出。

```
------------------------------------------ outer stack
=== str_new: (nil) 0 "1" '\0'-> 0x1b77090
=== str_new: 0x1b77090 0 "2" '\0'-> 0x1b77050
=== str_new: 0x1b77050 0 "3" '\0'-> 0x1b770d0
0x1b770d0 42
allocated(1):   "3"
current(1):     "3"
0x1b77050 42
allocated(1):   "2"
current(1):     "2"
0x1b77090 42
allocated(1):   "1"
current(1):     "1"
---------------------------------------- inner stack
=== str_new: (nil) 0 "1" '\0'-> 0x1b77010
=== str_new: 0x1b77010 0 "2" '\0'-> 0x1b77110
0x1b77110 42
allocated(1):   "2"
current(1):     "2"
0x1b77010 42
allocated(1):   "1"
current(1):     "1"
=== str_release: 0x1b77110 0x1b77110 "2"
=== str_new: 0x1b770d0 0 "4" '\0'-> 0x1b77110
=== str_release: 0x1b77110 0x1b770d0 "3"
=== str_release: 0x1b77110 0x1b77110 "4"
str_3=(nil); str_4=0x1b77110
0x1b77010 42
allocated(1):   "1"
current(1):     "1"
=== str_release_all
------------------------------------------ outer stack
0x1b77050 42
allocated(1):   "2"
current(1):     "2"
0x1b77090 42
allocated(1):   "1"
current(1):     "1"
=== str_release_all
清单 6-10.
test_multiple_stacks() 的输出
```

在外部栈分配了 `str_1` 到 `str_3` 之后，程序启动了内部栈并分配了 `str_1` 和 `str_2`。这两个变量“隐藏”了外部栈的 `str_1` 和 `str_2`，因此，当在函数的第 17 行（输出的第 23 行）释放 `str_2` 时，被释放的是内部栈的 `str_2`。在函数的第 18 行，`str_4` 被添加到外部栈（输出的第 24 行）。当在函数的第 19 行（输出的第 25 行）通过 `STR_release()` 释放 `str_3`，并在函数的第 20 行（输出的第 26 行）通过调用 `release_fun()` 释放 `str_4` 时，它们会从外部栈中移除，因为在内部栈的块语句中没有定义 `str_3` 和 `str_4`。

一切看起来都很好，但现在请看输出的第 27 行：虽然 `str_3` 是 `NULL`，但 `str_4` 仍然保留着它被释放前的值。这是因为在 `release_fun()` 内部调用 `STR_release()` 时，重置的是 `str` 而不是 `str_3`。

这个问题很容易修复。你只需要将 `release_fun()` 修改如下：

```
void release_fun(Str **str) {
STR_release(*str);
}
```

并在函数的第 20 行这样调用它：

```
release_fun(&str_4);
```

但这说明了，如果你不够小心，具有副作用的函数可能会引发问题。

显然，只要 `STR_setup` 和 `STR_dismantle` 的配对不交叉，你就可以定义多个栈。

## 字符串格式化

在澳大利亚（如同在英国），反问句“一段绳子有多长？”被用来表示某物无法给出一个有限的度量。但当你想要使用 `sprintf()` 来格式化一个 C 字符串时，这个问题就变得一点也不反问了。

例如，如果你想写：

```
sprintf(the_string, "Invalid input: %ld\n", a_long);
```

`the_string` 必须包含多少个字符？你可以数一下文本中的字符数，但 `a_long` 会占用多少空间呢？

标准的技术是让 `the_string` 足够长，以容纳可能的最大字符数。也许对于上面的例子，你会选择 32（一个不错的 2 的幂，尽管这并不相关）。嗯，我刚刚在我的电脑上检查了 `LONG_MAX` 的值，发现为了完全安全，`the_string` 至少需要包含 35 个字符（包括结尾的 `NULL`）。

C 语言提供了计算 `printf` 输出长度的函数，但很少有人费心去使用它们。本节描述的 `str_printf()` 函数以及两个相关的宏 `STR_printf()` 和 `STR_printf_str()` 会为你完成这项工作。请参阅清单 6-11 了解如何使用它们的示例。

```
//----------------------------------------------------------------- test_printf
void test_printf(void) {
#include 
STR_setup;
printf("------------------------------------------------------\n");
Str *str1 = STR_printf("Invalid input: %ld", LONG_MAX);
STR_printf_str(str1, "%s%p 0x%x %1.3f", "&str1=", str1, 16, 1.2);
STR_list();
STR_dismantle;
} // test_printf
清单 6-11.
test_printf()
```

`test_printf()` 的输出如清单 6-12 所示。

```
=== str_printf: (nil) "Invalid input: %ld"
=== str_new: (nil) 34 "(null)" ' '-> 0x2173010
=== str_printf: 0x2173010 "%s%p 0x%x %1.3f"
=== str_new: 0x2173010 26 "(null)" ' '-> 0x2173070
0x2173070 67
allocated(26):  "&str1=0x2173010 0x10 1.200"
current(26):    "&str1=0x2173010 0x10 1.200"
0x2173010 75
allocated(34):  "Invalid input: 9223372036854775807"
current(34):    "Invalid input: 9223372036854775807"
=== str_release_all
清单 6-12.
test_printf() 的输出
```

如你所见，分配的 C 字符串的长度恰好等于格式化后的字符串的长度。我们首先来看一下这两个宏：

```
#define STR_printf(fmt, ...) str_printf(&str_stack, fmt, __VA_ARGS__)
#define STR_printf_str(str, fmt, ...) str_printf(&(str), fmt, __VA_ARGS__)
```

这些宏中没有什么特别之处（如果你好奇的话，`VA` 代表可变参数）；你只需要记住，宏中的省略号要被替换为特殊的标识符 `__VA_ARGS__`。清单 6-13 展示了 `str_printf()` 函数。

```
1\. //------------------------------------------------------------------ str_printf
2\. Str *str_printf(Str **str_p, char *fmt, ...) {
3\. #if STR_LOG
4\.   printf("=== str_printf: %p \"%s\"\n", *str_p, fmt);
5\. #endif
6\. #include 
7\.   va_list va;
8\.   va_start(va, fmt);
9\.   size_t n = vsnprintf(NULL, 0, fmt, va);
10\.   va_end(va);
11\.   Str *str = str_new(str_p, n, NULL, ' ');
12\.   va_start(va, fmt);
13\.   vsprintf(str->s, fmt, va);
14\.   va_end(va);
15\.   return str;
16\.   } // str_printf
清单 6-13.
str_printf()
```

`va_start()` 接受一个 `va_list` 类型的变量和函数中省略号之前的最后一个参数（即 `fmt`）作为参数。

`vsnprintf()` 与 `snprintf()` 类似，接受一个指向字符串的指针（用于写入格式化输出）、可以写入输出字符串的最大字符数，以及一个包含格式化信息的字符串。同样，与 `snprintf()` 类似，它返回无法放入输出字符串的字符数。

但是，与 `snprintf()` 不同的是，`vsnprintf()` 接受一个 `va_list` 类型的变量中的剩余参数，而不是以逗号分隔的列表形式。



当你在清单 6-13 的第 9 行调用`vsnprintf()`时，你传递了`0`作为可写入的最大字符数。因此，`vsnprintf()`无法写入任何内容，并返回它无法写入的字符串总长度（以字符数计）。

然后你可以调用`str_new()`，传入存储格式化字符串所需的确切长度（第 11 行）。

最后，在第 13 行，你可以使用`vsprintf()`将格式化字符串写入刚刚分配的 C 字符串。

在使用相同参数列表两次调用`v*printf()`函数之间，你需要调用`va_end()`和`va_start()`，因为`v*printf()`函数在处理参数时会消耗它们。

在进行此类编程时，极易在某处忽略字符串结尾的`NULL`，这可能导致延迟且偶发的灾难性后果。因此，检查所有终止字符是否已考虑在内尤为重要。`vsnprintf()`（如同`snprintf()`）在其返回值中不计算终止字符，但需要为其预留空间。例如，如果第二个参数是`4`，而要写入的输出由单词`"stop"`组成，`vsnprintf()`会将`"sto"`写入输出，并在其后附加终止`NULL`，然后返回`1`，因为它无法写入`'p'`。

因此，当你在第 9 行告诉`vsnprintf()`它不能写入任何字符时，它返回的数字是待写入文本的长度（不含终止`NULL`），即使它无法将`NULL`写入输出。这正是你需要的数字，因为`str_new()`会自动加`1`来存储终止`NULL`（清单 6-2 的第 18 行）。然后你可以使用`vsprintf()`（其名称中没有`'n'`）在清单 6-13 的第 13 行写入字符串，因为你知道空间是可用的。

## 字符串信息

本节描述一些宏，它们帮助你获取`Str`结构体内容的信息（参见清单 6-14）。

```
#define STR_display(str) {                                               \
printf("%p:\n    up=%p down=%p size=%zu stack=%p\n",                 \
str, (str)->up, (str)->down, (str)->size, *(str)->stack_p);          \
printf("    s(%lu)=\"%s\"\n", (str)->size - sizeof(Str), (str)->s);  \
}
#define STR_len(str) ((str != NULL && (str)->s != NULL) ? strlen((str)->s) : 0)
#define STR_len_allocated(str) ((str != NULL) ? ((str)->size-sizeof(Str)) : 0)
#define STR_char(str, k)                                          \
((str)->s != NULL && (strlen((str)->s) > k && k >= 0)         \
? (str)->s[k]                                                 \
: (STR_crash("STR_char: Character outside a string"), '\0'))
#define STR_string(str) ((str)->s)
清单 6-14.
信息宏
```

`STR_char(str, k)` 等价于 `str->s[k]`，但它会检查 `str->s` 是否为 `NULL`，以及 `k` 是否在字符串边界内。如果你需要访问大量字符，这可能会产生显著的开销。你可以做的是，在编写代码时使用 `STR_char()`，但在测试后关闭检查：

```
#define STR_DEBUG 1
#if STR_DEBUG
#define STR_char(str, k)                                          \
((str)->s != NULL && (strlen((str)->s) > k && k >= 0)         \
? (str)->s[k]                                                 \
: (STR_crash("STR_char: Character outside a string"), '\0'))
#else
#define STR_char(str, k) (str)->s[k]
#endif
```

我不会再提及这一点，但同样的考虑显然也适用于其他宏。

清单 6-15 展示了一个函数，其中包含了清单 6-14 中所有宏的示例，而清单 6-16 展示了该函数的输出。

```
1\. //------------------------------------------------------------------- test_info
2\. void test_info(void) {
3\.   STR_setup;
4\.     printf("--------------------------------------------------info\n");
5\.     Str *empty = STR_new(NULL);
6\.     STR_display(empty);
7\.     printf("--- \"%s\"\n", STR_string(empty));
8\.     printf("--- STR_len(empty) = %zu\n", STR_len(empty));
9.
10\.     printf("\n");
11\.     Str *str = STR_new("0123456789ABCDEF");
12\.     STR_display(str);
13\.     printf("--- STR_char(\"%s\", %d) = %c\n", STR_string(str), 12,
14\.         STR_char(str, 12));
15\.     printf("--- Replacing the C string with \"Goofy\"\n");
16\.     str->s = "Goofy";
17\.     printf("--- String lengths (\"%s\"): current=%zu allocated=%zu\n",
18\.         STR_string(str), STR_len(str), STR_len_allocated(str));
19\.   STR_dismantle;
20\.   } // test_info
清单 6-15.
test_info()
```

```
1\. --------------------------------------------------info
2\. === str_new: (nil) 0 "(null)" '\0'-> 0x116b010
3\. 0x116b010:
4\.     up=(nil) down=(nil) size=40 stack=0x116b010
5\.     s(0)="(null)"
6\. --- "(null)"
7\. --- STR_len(empty) = 0
8.
9\. === str_new: 0x116b010 0 "0123456789ABCDEF" '\0'-> 0x116b040
10\. 0x116b040:
11\.     up=(nil) down=0x116b010 size=57 stack=0x116b040
12\.     s(17)="0123456789ABCDEF"
13\. --- STR_char("0123456789ABCDEF", 12) = C
14\. --- Replacing the C string with "Goofy"
15\. --- String lengths ("Goofy"): current=5 allocated=17
16\. === str_release_all
清单 6-16.
test_info() 的输出
```

清单 6-16 的第 3 至 5 行和第 10 至 12 行展示了`STR_display()`对于未初始化的`Str`以及包含 16 个字符 C 字符串的`Str`的输出。请注意，第 12 行显示长度为 17，因为它计算的是分配块大小（即 57）与`Str`结构体大小（即 40）之间的差值。因此，它包含了字符串终止的`NULL`。

## 字符串更新

在本节中，我将描述用于设置字符串中的字符、复制字符串、将字符串转换为大写或小写以及移除字符串部分的宏和函数。

你可以在宏中设置单个字符，无需函数：

```
#define STR_set_char(str, k, c) {                                            \
if((str)->s != NULL && strlen((str)->s) > k && k >= 0) (str)->s[k] = c;  \
else STR_crash("STR_set_char: character outside a string");              \
}
```

显然，你根本不需要宏。例如，要将字符串的第 38 个字符设置为`'k'`，除了输入`STR_set_char(str, 38, 'k')`，你也可以直接输入`str->s[38] = 'k'`。但如果字符串只有 30 个字符长呢？没有宏内置的边界检查，你就会遇到麻烦。正如我在`STR_char()`中所说，你可能希望修改宏，使其仅在设置了`STR_DEBUG`时才执行检查。这完全取决于你！

但让我们来看一些更有趣的内容。



### 字符串复制

“字符串复制”这个表述可能指代两种不同的操作：

*   创建一个与现有字符串完全相同的新字符串
*   将一个字符串的内容复制到另一个现有字符串中

但第一种操作是“复制一份”，而非“复制”。术语“复制”似乎仅当目标字符串已存在时才适用。第二种操作的问题在于，目标字符串可能比源字符串短，在这种情况下无法进行完整复制。你可以将这两种操作“混合”起来：仅在现有目标字符串过短时分配一个新的目标字符串。这种解决方案的问题在于，新字符串在内存中的位置会不同，这会导致任何其他指向原始目标字符串的现有引用失效。

最合理的解决方案似乎是：在必要时进行截断或填充的复制。清单 6-17 展示了五个如何复制字符串的示例。

```
1\. printf("\n-------------------------------------------copy_string\n");
2\. str = STR_new("0123456789");
3.
4\. size_t len = STR_copy_string(str, "Giulio", '$');
5\. printf("--- %zu character%s copied: \"%s\"\n\n",
6\.     len, (len == 1) ? "" : "s", STR_string(str));
7.
8\. len = STR_copy_string(str, "Giulio", '\0');
9\. printf("--- %zu character%s copied: \"%s\"\n\n",
10\.     len, (len == 1) ? "" : "s", STR_string(str));
11.
12\. len = STR_copy_string(str, "Giulio Zambon", '%');
13\. printf("--- %zu character%s copied: \"%s\"\n\n",
14\.     len, (len == 1) ? "" : "s", STR_string(str));
15.
16\. len = STR_copy_string(str, "", '+');
17\. printf("--- %zu character%s copied: \"%s\"\n\n",
18\.     len, (len == 1) ? "" : "s", STR_string(str));
19.
20\. len = STR_copy_string(str, NULL, '$');
21\. printf("--- %zu character%s copied: \"%s\"\n\n",
22\.     len, (len == 1) ? "" : "s", STR_string(str));
清单 6-17.
test_update()——字符串复制
```

`STR_copy_string()` 的第一个参数指向目标 `Str`；第二个参数是源字符串；第三个参数是必要时用于填充的字符。清单 6-17 中代码的输出如清单 6-18 所示。

```
1\. -------------------------------------------copy_string
2\. === str_new: (nil) 0 "0123456789" '\0'-> 0x1105060
3\. === str_copy_string: "Giulio" '$' -> 0x1105060
4\. --- 6 characters copied: "Giulio$$$$"
5.
6\. === str_copy_string: 0x1105060 "Giulio" '\0'
7\. --- 6 characters copied: "Giulio"
8.
9\. === str_copy_string: "Giulio Zambon" '%' -> 0x1105060
10\. --- 10 characters copied: "Giulio Zam"#
11.
12\. === str_copy_string: "" '+' -> 0x1105060
13\. --- 0 characters copied: "++++++++++"
14.
15\. === str_copy_string: "(null)" '$' -> 0x1105060
16\. --- 0 characters copied: "++++++++++"
清单 6-18.
test_update() 的输出——字符串复制
```

清单 6-17 中的第一个示例（第 4 至 6 行）将 `str` 中的初始值 `"0123456789"` 替换为 `"Giulio"`，并使用 $ 符号进行填充。输出（清单 6-17）的第 4 行显示，`STR_copy_string()` 在返回值中不计算填充字符，它只计算 `"Giulio"` 的 6 个字母。

代码第 8 至 10 行的第二个示例使用 `NULL` 字符进行填充。这使得目标字符串在输出第 7 行显示时看起来与源字符串完全相同，因为第一个 `NULL` 被解释为终止符，而其他四个 `NULL`（剩余的三个填充字符加上原始终止符）被忽略。显然，原始 `str` 的所有 10 个字符（加上终止 `NULL`）仍然被更新后的字符串占用。

代码第 12 至 14 行的第三个示例尝试用 `"Giulio Zambon"` 的 13 个字符覆盖 `str` 的 10 个字符。输出第 10 行显示字符串被截断。显然，不需要填充。

代码第 16 至 18 行的第四个示例将一个空字符串复制到 `str`。其目的是展示，当你这样做时，目标字符串会被填充字符填满，如输出第 13 行所示。

最后，代码第 20 至 22 行的第五个示例展示了当你尝试复制一个 NULL 字符串时会发生什么。也许并不意外，`str_copy_string()` 会保持目标字符串不变，如输出第 16 行所示。

宏 `STR_copy_string()` 只是对应函数的别名：

```
#define STR_copy_string(str, st, pad) str_copy_string(str, st, pad)
```

`str_copy_string()` 的代码如清单 6-19 所示。

```
1\. //------------------------------------------------------------- str_copy_string
2\. size_t str_copy_string(Str *str, char *s, char pad) {
3\. #if STR_LOG
4\.   if (pad == '\0') printf("=== str_copy_string: %p \"%s\" '\\0'\n", str, s);
5\.   else printf("=== str_copy_string: \"%s\" '%c' -> %p\n", s, pad, str);
6\. #endif
7\.   if (str == NULL) {
8\.     STR_crash("str_copy_string: destination Str pointer NULL");
9\.     }
10\.   else if ((str)->s == NULL) {
11\.     STR_crash("str_copy_string: destination string pointer NULL");
12\.     }
13\.   size_t n_copy = 0;
14\.   if (s != NULL) {
15\.     size_t len = strlen(s);
16\.     size_t space = str->size - sizeof(Str);
17\.     if (space > 0) {
18\.       space--;
19\.       n_copy = (len > space) ? space : len;
20\.       if (n_copy > 0) (void)memcpy(str->s, s, n_copy);
21\.       if (n_copy s[n_copy], pad, space - n_copy);
22\.       str->s[space] = '\0';
23\.       }
24\.     }
25\.   return n_copy;
26\.   } // str_copy_string
清单 6-19.
str_copy_string()
```

在检查目标是一个有效的字符串之后（第 7 至 12 行），它计算源字符串的长度（第 15 行）以及目标 `Str` 中为 C 字符串分配的空间（第 16 行）。请注意，如果 `space > 0`（第 17 行检查的条件），它至少为 `2`，因为 `str_new()` 不允许分配空字符串。因此，任何包含 `Str` 结构的 C 字符串在终止符 `'\0'` 之前至少包含一个字符。结果，在第 18 行递减之后，`space` 至少为 `1`，确保至少复制一个字符。


### 字符串转换

如果你包含了 `<ctype.h>`，就可以使用两个标准函数 `toupper()` 和 `tolower()` 来转换单个字符。

但我们希望能够转换整个字符串。为了以一种便捷的方式实现这一点，并且避免重复代码，你可以定义一个函数来处理这两种操作，如代码清单 6-20 所示。

```
1\. //---------------------------------------------------------- str_to_upper_lower
2\. void str_to_upper_lower(Str *str, int (*f)(int)) {
3\. #if STR_LOG
4\.   printf("=== str_to_upper_lower(%p)\n", str);
5\. #endif
6\.   if (str != NULL && str->s != NULL) {
7\.     char *s = str->s;
8\.     while (*s != '\0') {
9\.       *s = (*f)(*s);
10\.       s++;
11\.       }
12\.     }
13\.   } // str_to_upper_lower
代码清单 6-20.
str_to_upper_lower()
```

请注意，第三个参数接受一个函数指针，该函数接受一个 `int` 作为唯一参数并返回一个 `int`，就像两个标准字符转换函数一样。

如果你定义两个宏：

```
#define STR_toupper(str) str_to_upper_lower(str, &toupper)
#define STR_tolower(str) str_to_upper_lower(str, &tolower)
```

你就可以将函数的选择“隐藏”在宏名称的背后。

一些经验不足的 C 语言程序员可能会对第 9 行的语句感到困惑，但如果你考虑到，如果 `f` 是一个函数指针（记住你传递了 `&toupper` 或 `&tolower` 作为参数），那么 `*f` 就是函数本身。因此，你可以想象用 `toupper()` 或 `tolower()` 替换 `(*f)()`，就像这样：

```
*s = toupper(*s);
```

那么，第 9 行就变得显而易见了：它只是取出字符串的第一个字符，在转换后将其存回同一位置。

`*f` 周围的括号是必需的，因为函数调用的括号优先级高于解引用星号（即获取函数的地址）。因此，如果你写成：

```
*s = *f(*s);
```

实际上你是在做以下事情：

```
*s = *(f(*s));
```

也就是说，你试图将 `f`（它是一个函数指针）当作函数来执行（但它不是）。查看运算符优先级的一个好地方是 [`en.cppreference.com/w/c/language/operator_precedence`](http://en.cppreference.com/w/c/language/operator_precedence)。它显示函数调用的括号优先级为 1，而解引用星号（他们称之为间接访问）优先级为 2。显然，如果你不确定默认优先级，或者想消除过于严格的开发环境发出的警告，你总是可以使用额外的括号来手动设置优先级，但你可能希望在这方面保持极简风格，这样当你看到额外的括号时，就知道它们必须存在。

该函数的逻辑很简单：遍历字符串，一次转换一个字符，直到遇到终止的 `NULL`。

### 字符串清理

我所说的字符串清理是指：

*   将所有非打印字符替换为空格
*   删除所有前导空格
*   删除所有尾随空格
*   将所有连续的空格序列替换为单个空格

例如，考虑字符串 `" \t  Giulio \t \x15 \r Zambon\t\t \x19\r"`。在执行上述四个操作后，它将变成这样：`"Giulio Zambon"`。代码清单 6-21 展示了如何实现这一点。

```
1\. //---------------------------------------------------------------- str_clean_up
2\. void str_clean_up(Str *str) {
3\. #if STR_LOG
4\.   printf("=== str_clean_up: %p\n", str);
5\. #endif
6\.   if (str != NULL && str->s != NULL) {
7\.     char *s0 = str->s;
8\.     char *s1 = s0;
9\.     while (*s0 > '\0' && *s0  ' ') {
18\.           *s1++ = *s0;
19\.           space_set = 0;
20\.           }
21\.         else if (!space_set) {
22\.           *s1++ = ' ';
23\.           space_set = 1;
24\.           }
25\.         s0++;
26\.         }
27\.       if (s1 > str->s) { // 我们做了一些操作
28\.         *s1-- = '\0';
29\.         if (*s1 == ' ') *s1 = '\0'; // 删除尾随空格
30\.         }
31\.       }
32\.     }
33\.   } // str_clean_up
代码清单 6-21.
str_clean_up()
```

在进行一些初始检查后，你定义了两个指向给定 `Str` 的 C 字符串的指针（第 7 行和第 8 行的 `s0` 和 `s1`）。你使用 `s0` 作为输入，`s1` 作为输出。由于清理操作只删除字符，如果你从左到右处理字符串，`s1` 将始终与 `s0` 重合或位于其“左侧”。因此，写入 `s1` 永远不会破坏你尚未检查的 `s0` 中的字符。

你也可以这样定义：

```
char *s = str->s;
int k0 = 0;
int k1 = 0;
```

并分别用 `s[k0]` 和 `s[k1]` 替换 `*s0` 和 `*s1`，但使用指针更紧凑，而且在我看来更简洁。

第 9 行是你跳过前导空格和非打印字符的地方。请注意，你不能跳过 `NULL`，否则你会遍历整个计算机的内存！

第 10 行的检查以及第 11 行和第 12 行对 `s1` 的设置处理了整个输入字符串可能只由空格和非输入字符组成的情况。在这种情况下，你将其压缩为单个空格。

第 15 行定义的 `space_set` 是一个状态变量：当设置为零时，表示你检查过的 `s0` 的前一个字符是你想要保留的字符（即既不是空格也不是非打印字符）。换句话说，当最后一个字符是空格或非打印字符时，`space_set` 为 `true`。

当当前输入字符（即 `s0` 指向的字符）需要保留时，执行第 18 行和第 19 行。因此，你将其复制到 `s1` 指向的位置，并递增 `s1`。但你也会重置 `space_set`。这意味着，每当你遇到连续几个可打印字符时，你会反复清除 `space_set`。你可能会问：为什么我们不在必要时才设置它呢？比如：

```
if (space_set) space_set = 0;
```

但是，谁能说检查非零然后跳转在计算上比直接设置为零更经济呢？我不确定。关键是，我总是尽可能避免检查。而且，无论如何，直接赋值更清晰。

如果第 17 行的 `if` 语句失败，意味着当前字符要么是空格，要么是非打印字符。只有当它是第一个这样的字符时你才需要做些什么，因为你希望将连续的空格和非打印字符序列缩减为单个空格。

如果是第一个（即如果 `space_set` 为 `false`），你向输出写入一个空格（第 22 行），并记住你在输入中遇到了空格或非打印字符（第 23 行）。

无论如何，无论你在输入中遇到了什么，你都会递增输入指针（第 25 行）并继续。

在遍历完整个输入字符串后，你在第 27 行检查你是否更改了输出指针。如果是这种情况，你知道输出字符串至少包含一个字符，并且你用 `NULL` 结束它（第 28 行）。

但是等一下！如果存在尾随空格和非打印字符呢？嗯，如果存在，它们将被压缩成单个空格。因此，你只需要检查字符串的最后一个字符是否是空格。如果是，你用 `NULL` 覆盖它（第 29 行），就完成了。



### 字符串移除

有时，移除字符串的一部分会很有用。为此，你可以使用以下宏之一：

```
#define STR_remove(str, from, before) str_remove(str, from, before)
#define STR_remove_from(str, from) str_remove(str, from, STR_len(str))
#define STR_remove_before(str, before) str_remove(str, 0, before)
```

函数 `str_remove()` 会从字符串中移除从位置 `from`（包含）到位置 `before`（不包含）之间的字符。清单 6-22 展示了五个使用示例（`str` 已被定义为 `Str *` 类型），清单 6-23 则展示了代码的输出结果。

```
printf("\n------------------------------------------------remove\n");
str = STR_new("0123456789ABCDEF");
printf("\n");
printf("--- Remove four characters in the middle\n");
STR_remove(str, 5, 9);
printf("--- \"%s\"\n\n", STR_string(str));
printf("--- Remove the first three characters\n");
STR_remove_before(str, 3);
printf("--- \"%s\"\n\n", STR_string(str));
printf("--- Remove the last character\n");
STR_remove_from(str, STR_len(str) - 1);
printf("--- \"%s\"\n\n", STR_string(str));
printf("--- Remove all characters except the first one\n");
STR_remove_from(str, 1);
printf("--- \"%s\"\n\n", STR_string(str));
printf("--- Remove all characters\n");
STR_remove_from(str, 0);
printf("--- \"%s\"\n\n", STR_string(str));
清单 6-22.
test_update()—移除
```

```
------------------------------------------------remove
=== str_new: 0x13ff010 0 "0123456789ABCDEF" '\0'-> 0x13ff0a0
--- Remove four characters in the middle
=== str_remove from 0x13ff0a0: from 5 before 9
--- "012349ABCDEF"
--- Remove the first three characters
=== str_remove from 0x13ff0a0: from 0 before 3
--- "349ABCDEF"
--- Remove the last character
=== str_remove from 0x13ff0a0: from 8 before 9
--- "349ABCDE"
--- Remove all characters except the first one
=== str_remove from 0x13ff0a0: from 1 before 8
--- "3"
--- Remove all characters
=== str_remove from 0x15f8010: from 0 before 1
--- ""
清单 6-23.
test_update()—移除 的输出
```

函数 `str_remove()` 如清单 6-24 所示。

```
1\. //------------------------------------------------------------------ str_remove
2\. void str_remove(Str *str, size_t from, size_t before) {
3\. #if STR_LOG
4\.   printf("=== str_remove from %p: from %zu before %zu\n", str, from, before);
5\. #endif
6\.   if (str != NULL && str->s != NULL && *str->s != '\0') {
7\.     size_t len = strlen(str->s);
8\.     if (from = len || before > len || before s);
14\.       }
15\.     char *s = str->s;
16\.     strcpy(s + from, s + before);
17\.     }
18\.   } // str_remove
清单 6-24.
str_remove()
```

如你所见，该函数的大部分代码用于检查：`str` 不为 `NULL` 且包含非空字符串（第 6 行），索引 `from` 和 `before` 有效（第 8 行），以及 `from` 在 `before` 之前（第 9 行）。

如果你想省去所有检查，可以用以下三个宏来替换调用 `str_remove()` 的宏：

```
#define STR_remove(str, from, before) \
strcpy((str)->s + (from), (str)->s + (before))
#define STR_remove_from(str, from) { *((str)->s + (from)) ='\0' }
#define STR_remove_before(str, before) strcpy((str)->s, (str)->s + (before))
```

## 搜索

你曾多少次需要在字符串中查找某个字符或子串的首次或最后一次出现？在本节中，你将学习如何查找字符和子串。

### 查找字符

为了应对大多数情况，你需要四种不同的方式来在字符串中搜索特定字符，具体取决于以下两个选择：

*   从左到右/从右到左
*   区分大小写/忽略大小写

此外，当从左到右搜索时，你应该能够从字符串中除开头以外的某个位置开始搜索；同样，从右到左搜索时，也应能从除结尾以外的某个位置开始。

综上所述，这产生了以下八个宏：

```
#define STR_first_c(str, c)                str_first_c(str, c, 0, 0)
#define STR_first_c_from(str, c, from)     str_first_c(str, c, 0, from)
#define STR_first_cc(str, c)               str_first_c(str, c, 1, 0)
#define STR_first_cc_from(str, c, from)    str_first_c(str, c, 1, from)
#define STR_last_c(str, c)                 str_last_c(str, c, 0, STR_len(str))
#define STR_last_c_before(str, c, before)  str_last_c(str, c, 0, before)
#define STR_last_cc(str, c)                str_last_c(str, c, 1, STR_len(str))
#define STR_last_cc_before(str, c, before) str_last_c(str, c, 1, before)
```

如你所见，它们依赖于两个函数：`str_first_c()` 和 `str_last_c()`。这两个函数的第一个参数是要搜索的字符串；第二个参数是你要查找的字符；第三个参数决定搜索是否区分大小写（值为 `1` 且宏名称中用 `cc` 代替 `c`）；第四个参数指定搜索的起始位置。



#### 从左到右

清单 6-25 展示了一些从左到右搜索的示例，搜索的输出结果如清单 6-26 所示。

```
printf("----------------------------------------------find character\n");
Str *str0 = STR_new("YnH 7j *^jnHN5DFgy");
char *s = STR_string(str0);
char *p = STR_first_c(str0, '-');
display_sub(s, p);
p = STR_first_c(str0, 'y');
display_sub(s, p);
p = STR_first_c(str0, 'Y');
display_sub(s, p);
p = STR_first_c(str0, 'N');
display_sub(s, p);
p = STR_first_cc_from(str0, 'N', 1);
display_sub(s, p);
p = STR_first_cc_from(str0, 'N', 2);
display_sub(s, p);
Listing 6-25.
Left-to-Right Character Searches
```

```
=== str_new: (nil) 0 "YnH 7j *^jnHN5DFgy" '\0'-> 0x1a7f010
=== str_first_c 0x1a7f010 '-' ignore case: false from: 0
--- "YnH 7j *^jnHN5DFgy"
*** not found ***
=== str_first_c 0x1a7f010 'y' ignore case: false from: 0
--- "YnH 7j *^jnHN5DFgy"
17                  "y"
=== str_first_c 0x1a7f010 'Y' ignore case: false from: 0
--- "YnH 7j *^jnHN5DFgy"
0 "YnH 7j *^jnHN5DFgy"
=== str_first_c 0x1a7f010 'N' ignore case: false from: 0
--- "YnH 7j *^jnHN5DFgy"
12             "N5DFgy"
=== str_first_c 0x1a7f010 'N' ignore case: true from: 1
--- "YnH 7j *^jnHN5DFgy"
1  "nH 7j *^jnHN5DFgy"
=== str_first_c 0x1a7f010 'N' ignore case: true from: 2
--- "YnH 7j *^jnHN5DFgy"
10           "nHN5DFgy"
Listing 6-26.
Output of Left-to-Right Character Searches
```

函数 `display_sub()` 是一个简单的函数（见清单 6-27），它会在输入字符串的正下方显示搜索结果，方便你直观地检查发生了什么。

```
//----------------------------------------------------------------- display_sub
void display_sub(char *s, char *p) {
printf("--- \"%s\"\n", s);
if (p == NULL) {
printf("     *** not found ***\n\n");
}
else {
printf("%3zu ", p - s);
int k = (int)(p - s);
for (int i = 0; i < k; i++) printf(" ");
printf("\"%s\"\n\n", p);
}
} // display_sub
Listing 6-27.
main.c: display_sub()
```

现在你已经熟悉了这些宏，是时候看看执行实际工作的两个函数了。清单 6-28 展示了 `str_first_c()`。

```
1\. //----------------------------------------------------------------- str_first_c
2\. char *str_first_c(Str *str, char c, int ignore, size_t from) {
3\. #if STR_LOG
4\.   printf("=== str_first_c %p \'%c\' ignore case: %s from: %zu\n",
5\.       str, c, (ignore) ? "true" : "false", from);
6\. #endif
7\.   char *p = NULL;
8\.   if (str != NULL && str->s != NULL && *str->s != '\0') {
9\.     if (from >= strlen(str->s)) {
10\.       Str *e = STR_printf_str(str,
11\.           "str_first: from >= length (%zu >= %zu)",
12\.           from, strlen(str->s));
13\.       STR_crash(e->s);
14\.       }
15\.     char *s = str->s + from;
16\.     if (ignore) {
17\.       char c_u = toupper(c);
18\.       char c_l = tolower(c);
19\.       while (p == NULL && *s != '\0') {
20\.         if (*s == c_u || *s == c_l) p = s;
21\.         else s++;
22\.         }
23\.       }
24\.     else {
25\.       p = strchr(s, c);
26\.       }
27\.     }
28\.   return p;
29\.   } // str_first_c
Listing 6-28.
str_first_c()
```

和往常一样，函数中相当一部分代码用于检查参数的有效性。搜索算法位于第 15 到 26 行。

如果搜索区分大小写，`str_first_c()` 会使用标准函数 `strchr()`。这让你可以轻松地通过将 `STR_DEBUG` 设置为 `0` 来关闭因检查带来的额外开销。你只需将本节开头展示的宏 `STR_first_c()` 和 `STR_first_c_from()` 替换为以下两个即可：

```
#define STR_first_c(str, c)            strchr((str)->s, c)
#define STR_first_c_from(str, c, from) strchr((str)->s + from, c)
```

但当搜索需要不区分大小写时，你就不能这样做了。第 17 和 18 行将变量 `c_u` 和 `c_l` 分别设置为待搜索字符的大写和小写版本。

要找到你正在寻找的字符，你只需要逐个字符扫描字符串，并在当前字符与 `c_u` 或 `c_l` 匹配时停止。



#### 从右到左

清单 6-29 和 6-30 分别展示了从右到左进行搜索的示例代码及其输出。

```
p = STR_last_c(str0, 'n');
display_sub(s, p);
p = STR_last_cc(str0, 'n');
display_sub(s, p);
p = STR_last_cc_before(str0, 'n', STR_last_cc(str0, 'n') - STR_string(str0));
display_sub(s, p);
p = STR_last_c(str0, 'Y');
display_sub(s, p);
p = STR_last_cc(str0, 'Y');
display_sub(s, p);
清单 6-29.
从右到左的字符搜索
```

```
=== str_last_c 0x252d010 'n' ignore case: false before: 18
--- "YnH 7j *^jnHN5DFgy"
10           "nHN5DFgy"
=== str_last_c 0x252d010 'n' ignore case: true before: 18
--- "YnH 7j *^jnHN5DFgy"
12             "N5DFgy"
=== str_last_c 0x252d010 'n' ignore case: true before: 18
=== str_last_c 0x252d010 'n' ignore case: true before: 12
--- "YnH 7j *^jnHN5DFgy"
10           "nHN5DFgy"
=== str_last_c 0x252d010 'Y' ignore case: false before: 18
--- "YnH 7j *^jnHN5DFgy"
0 "YnH 7j *^jnHN5DFgy"
=== str_last_c 0x252d010 'Y' ignore case: true before: 18
--- "YnH 7j *^jnHN5DFgy"
17                  "y"
清单 6-30.
从右到左字符搜索的输出
```

请注意，第三次搜索利用了一次搜索来确定最右侧 `'n'` 的位置，以便能够查找倒数第二个。

`str_last_c()` 的代码如清单 6-31 所示。

```
1\. //------------------------------------------------------------------ str_last_c
2\. char *str_last_c(Str *str, char c, int ignore, size_t before) {
3\. #if STR_LOG
4\.   printf("=== str_last_c %p \'%c\' ignore case: %s before: %zu\n",
5\.       str, c, (ignore) ? "true" : "false", before);
6\. #endif
7\.   char *p = NULL;
8\.   if (str != NULL && str->s != NULL && *str->s != '\0') {
9\.     if (before > strlen(str->s)) {
10\.       Str *e = STR_printf_str(str,
11\.           "str_last_c: before > length (%zu > %zu)",
12\.           before, strlen(str->s));
13\.       STR_crash(e->s);
14\.       }
15\.     else if (before == 0) {
16\.       STR_crash("str_last_c: before == 0");
17\.       }
18\.     char *s0 = str->s;
19\.     char *s = s0 + before - 1;
20\.     if (ignore) {
21\.       char c_u = toupper(c);
22\.       char c_l = tolower(c);
23\.       while (p == NULL && s >= s0) {
24\.         if (*s == c_u || *s == c_l) p = s;
25\.         else s--;
26\.         }
27\.       }
28\.     else {
29\.       p = find_last_c(s0, c, before);
30\.       }
31\.     }
32\.   return p;
33\.   } // str_last_c
清单 6-31.
str_last_c()
```

第 21 至 26 行执行的不区分大小写搜索，与 `str_first_c()`（清单 6-28）第 17 至 22 行的搜索几乎相同。唯一值得注意的区别是，从左到右搜索时需要查找 `'\0'`，而从右到左搜索时需要检查当前字符的指针是否位于字符串的开头。此外，从左到右扫描时，一旦遇到 `NULL` 就完全结束；而在反向搜索中，到达字符串开头时仍需处理当前字符（因此第 23 行的条件使用了 `>=` 而非简单的 `>`）。

由于标准 C 库没有提供与从左到右搜索的 `strchr()` 等效的从右到左字符搜索函数，你需要自行编写代码（见清单 6-32）。

```
//----------------------------------------------------------------- find_last_c
char *find_last_c(char *s0, char c, size_t before) {
char *p = NULL;
char *s = s0 + before - 1;
while (p == NULL && s >= s0) {
if (*s == c) p = s;
else s--;
}
return p;
} // find_last_c
清单 6-32.
find_last_c()
```

如你所见，它与 `str_last_c()`（清单 6-31）的第 18 至 27 行几乎相同。为区分大小写的反向搜索编写一个单独的函数只是出于方便，因为稍后你会看到，在 `str_last()` 中反向搜索子串时也需要它。

### 查找子串

用于搜索子串的宏与搜索字符的宏非常相似，区别在于子串搜索始终区分大小写：

```
#define STR_first(str, s)               str_first(str, s, 0)
#define STR_first_from(str, s, from)    str_first(str, s, from)
#define STR_last(str, s)                str_last(str, s, STR_len(str))
#define STR_last_before(str, s, before) str_last(str, s, before)
```

因此，我不再赘述更多示例。你可以在本书附带的源代码中找到它们。但我仍会向你展示 `str_first()` 和 `str_last()` 这两个函数。

#### 从左到右

清单 6-33 展示了 `str_first()`。

```
1\. //------------------------------------------------------------------- str_first
2\. char *str_first(Str *str, char *s, size_t from) {
3\. #if STR_LOG
4\.   printf("=== str_first %p \"%s\" from: %zu\n", str, s, from);
5\. #endif
6\.   char *p = NULL;
7\.   if (str != NULL && str->s != NULL && *str->s != '\0' &&
8\.       s != NULL && *s != '\0') {
9\.     if (from >= strlen(str->s)) {
10\.       Str *e = STR_printf_str(str,
11\.           "str_first: from >= length (%zu >= %zu)",
12\.           from, strlen(str->s));
13\.       STR_crash(e->s);
14\.       }
15\.     p = strstr(str->s + from, s);
16\.     }
17\.   return p;
18\.   } // str_first
清单 6-33.
str_first()
```

与 `str_first_c()`（清单 6-28 第 25 行）中的区分大小写搜索类似，`str_first()` 也依赖于一个标准 C 函数。这次是 `strstr()`（清单 6-33 第 15 行）。

这意味着，你可以再次使用 `STR_DEBUG` 来关闭函数内置的检查（尽管我建议仅在彻底测试代码后才这样做）：

```
#define STR_first(str, ss)                                                   \
(((ss) == NULL || strlen(ss) == 0) ? NULL : strstr((str)->s, ss))
#define STR_first_from(str, ss, from)                                        \
(((ss) == NULL || strlen(ss) == 0) ? NULL : strstr((str)->s + from, ss))
```

这些宏比直接映射到 `strchr()` 的字符搜索宏更复杂。这是由于 `strstr()` 的行为所致。当你执行类似

```
char *ss = strstr(s, "");
```

`strstr()` 返回 0，而执行

```
char *ss = strstr(s, NULL);
```

时，程序会崩溃。条件赋值确保了宏在这两种情况下都返回 `NULL`，这与 `str_first()` 的行为一致。



#### 从右向左

清单 6-34 展示了 `str_last()`。

```
1\. //-------------------------------------------------------------------- str_last
2\. char *str_last(Str *str, char *s, size_t before) {
3\. #if STR_LOG
4\.   printf("=== str_last %p \"%s\" before: %zu\n", str, s, before);
5\. #endif
6\.   char *p = NULL;
7\.   if (str != NULL && str->s != NULL && *str->s != '\0' &&
8\.       s != NULL && *s != '\0') {
9\.     if (before > strlen(str->s)) {
10\.       Str *e = STR_printf_str(str,
11\.           "str_last: before > length (%zu > %zu)",
12\.           before, strlen(str->s));
13\.       STR_crash(e->s);
14\.       }
15\.     else if (before == 0) {
16\.       STR_crash("str_last: before == 0");
17\.       }
18\.     char *s0 = str->s;
19\.     size_t n = strlen(s);
20\.     char *q = NULL;
21\.     char c = *s;
22\.     int keep_going = 1;
23\.     do {
24\.       q = find_last_c(s0, c, before);
25\.       if (q != NULL) {
26\.         if (strncmp(q, s, n)) {
27\.           before = q - s0;
28\.           }
29\.         else {
30\.           p = q;
31\.           keep_going = 0;
32\.           }
33\.         }
34\.       else {
35\.         keep_going = 0;
36\.         }
37\.       } while (keep_going);
38\.     }
39\.   return p;
40\.   } // str_last
清单 6-34.
str_last()
```

该算法从右向左搜索字符串，寻找待查找子串的第一个字符（第 24 行）。为此，它使用了 `find_last_c()`（参见清单 6-32）。如果未找到该字符，则在第 35 行重置 `keep_going`，从而强制函数返回 `NULL`。如果找到该字符，则检查从该位置开始的字符串是否与待查找的字符串匹配（第 26 行）。如果匹配，则搜索成功，函数返回 `find_last_c()` 提供的地址：第 30 行保存该地址，第 31 行重置 `keep_going` 标志以跳出 `do` 循环。

但如果第 26 行的 `strncmp()` 返回非零值，则将 `before` 移动到 `find_last_c()` 找到的字符位置，`do` 循环进入下一次迭代。此过程持续进行，直到 `keep_going` 变为 `false`，这可能是由于找到了子串，或者因为第 24 行的 `find_last_c()` 返回了 `NULL`。

## 替换

在字符串中替换单个字符或子串并不困难：搜索字符串并对其进行操作即可实现替换。但要替换特定字符或子串的所有出现则稍微复杂一些。这正是本节要讨论的内容。

### 替换字符

清单 6-35 展示了一些字符替换的示例。

```
printf("-----------------------------------------replace character\n");
Str *str0 = STR_new("YnH 7j *^jnHN5DFgy");
Str *str1 = STR_newn(STR_len(str0), STR_string(str0), ' ');
STR_replace_c(str1, 'n', 'x');
printf("--- %s ->\n    %s\n", STR_string(str0), STR_string(str1));
STR_copy_string(str1, STR_string(str0), ' ');
STR_replace_cc(str1, 'n', 'x');
STR_replace_cc(str1, 'Y', 'z');
printf("--- %s ->\n    %s\n", STR_string(str0), STR_string(str1));
STR_release_all();
清单 6-35.
替换字符
```

这两个宏

```
#define STR_replace_c(str, old, new) str_replace_c(str, old, new, 0)
#define STR_replace_cc(str, old, new) str_replace_c(str, old, new, 1)
```

使用了函数

```
void str_replace_c(Str *str, char old, char new, int keep);
```

其中第四个参数决定了在替换时是否保留原始字符的大小写。但当第四个参数设置为 `true` 时，也意味着对要替换字符的搜索是大小写不敏感的。

清单 6-36 展示了清单 6-35 中替换操作的结果。

```
-----------------------------------------replace character
=== str_new: (nil) 0 "YnH 7j *^jnHN5DFgy" '\0'-> 0x1ae3010
=== str_new: 0x1ae3010 18 "YnH 7j *^jnHN5DFgy" ' '-> 0x1ae3060
=== str_replace_c 0x1ae3060 'n' -> 'x' keep case: false
--- YnH 7j *^jnHN5DFgy ->
YxH 7j *^jxHN5DFgy
=== str_copy_string: "YnH 7j *^jnHN5DFgy" ' ' -> 0x1ae3060
=== str_replace_c 0x1ae3060 'n' -> 'x' keep case: true
=== str_replace_c 0x1ae3060 'Y' -> 'z' keep case: true
--- YnH 7j *^jnHN5DFgy ->
ZxH 7j *^jxHX5DFgz
=== str_release_all
清单 6-36.
替换字符的输出
```

在第一个示例中，你将 `'n'` 替换为 `'x'`，但区分大小写。结果，字符串中的两个 `'n'` 被替换为 `'x'`，但 `'N'` 保持不变。

在第二个示例中，你将 `'n'` 替换为 `'x'`，但保留了字符的大小写。同时，你还将 `'Y'` 替换为 `'z'`，也是大小写不敏感的。结果，两个 `'n'` 被替换为 `'x'`，`'N'` 被替换为 `'X'`，`'Y'` 被替换为 `'Z'`，`'y'` 被替换为 `'z'`。

请注意，当 `keep` 为 `true` 时，给定的字符是大写还是小写无关紧要。

清单 6-37 展示了 `str_replace_c()` 的源代码。

```
1\. //--------------------------------------------------------------- str_replace_c
2\. void str_replace_c(Str *str, char old, char new, int keep) {
3\. #if STR_LOG
4\.   printf("=== str_replace_c %p \'%c\' -> \'%c\' keep case: %s\n",
5\.       str, old, new, (keep) ? "true" : "false");
6\. #endif
7\.   if (str != NULL && str->s != NULL) {
8\.     char *s = str->s;
9\.     if (keep) {
10\.       char old_u = toupper(old);
11\.       char new_l = tolower(new);
12\.       char new_u = toupper(new);
13\.       while (*s != '\0') {
14\.         if (toupper(*s) == old_u) {
15\.           if (isupper(*s)) *s = new_u;
16\.           else *s = new_l;
17\.           }
18\.         s++;
19\.         }
20\.       }
21\.     else {
22\.       while (*s != '\0') {
23\.         if (*s == old) *s = new;
24\.         s++;
25\.         }
26\.       }
27\.     }
28\.   } // str_replace_c
清单 6-37.
str_replace_c()
```

当 `keep` 为 `false` 时，搜索和替换非常简单（清单 6-37 的第 22 至 25 行）。

对于大小写不敏感的替换，你使用大写字母进行比较（第 14 行），但请注意，你也可以同样使用小写字母进行比较。然后，当找到匹配项时，你检查旧字符的大小写，以便相应地设置新字符。



### 替换子字符串

子字符串的替换仅区分大小写，但有一个额外的复杂性：你不能用更长的子字符串来替换原有的子字符串。清单 6-38 展示了四个子字符串替换的示例。

```
printf("\n-----------------------------------------replace substring\n");
str0 = STR_new("xxx.....xxxx....xxx");
str1 = STR_newn(STR_len(str0), STR_string(str0), ' ');
STR_replace(str1, "xxx", "ZZZ");
printf("--- %s ->\n    %s\n", STR_string(str0), STR_string(str1));
STR_copy_string(str1, STR_string(str0), ' ');
STR_replace(str1, "xxxx", "ZZZ");
printf("--- %s ->\n    %s\n", STR_string(str0), STR_string(str1));
STR_copy_string(str1, STR_string(str0), ' ');
STR_replace(str1, "xxxxx", "ZZZ");
printf("--- %s ->\n    %s\n", STR_string(str0), STR_string(str1));
STR_replace(str1, "xxxx", "");
printf("--- %s ->\n    %s\n", STR_string(str0), STR_string(str1));
Listing 6-38.
Replacing a Substring
```

在第三个示例中，你尝试替换一个不存在的字符串；而在第四个也是最后一个示例中，你将一个字符串替换为空字符串。清单 6-39 展示了这些示例的输出。

```
-----------------------------------------replace substring
=== str_new: (nil) 0 "xxx.....xxxx....xxx" '\0'-> 0x1ae3010
=== str_new: 0x1ae3010 19 "xxx.....xxxx....xxx" ' '-> 0x1ae3060
=== str_replace 0x1ae3060 "xxx" -> "ZZZ"
--- xxx.....xxxx....xxx ->
ZZZ.....ZZZx....ZZZ
=== str_copy_string: "xxx.....xxxx....xxx" ' ' -> 0x1ae3060
=== str_replace 0x1ae3060 "xxxx" -> "ZZZ"
--- xxx.....xxxx....xxx ->
xxx.....ZZZ....xxx
=== str_copy_string: "xxx.....xxxx....xxx" ' ' -> 0x1ae3060
=== str_replace 0x1ae3060 "xxxxx" -> "ZZZ"
--- xxx.....xxxx....xxx ->
xxx.....xxxx....xxx
=== str_replace 0x1ae3060 "xxxx" -> ""
--- xxx.....xxxx....xxx ->
xxx.........xxx
Listing 6-39.
Output of Replacing a Substring
```

最后一个示例的结果也可以通过以下方式实现：

```
STR_replace(str1, "xxxx", "");
```

使用

```
STR_remove(str1, 8, 12);
```

或者

```
size_t where = STR_first(str1, "xxxx") - STR_string(str1);
STR_remove(str1, where, where + STR_len(str1));
```

或者使用 `STR_last()` 代替 `STR_first()`。但这之所以可行，仅仅是因为 `str1` 中只包含一个 `"xxxx"` 实例。

清单 6-40 展示了 `str_replace()` 的源代码。

```
1\. //----------------------------------------------------------------- str_replace
2\. void str_replace(Str *str, char *old, char *new) {
3\. #if STR_LOG
4\.   printf("=== str_replace %p \"%s\" -> \"%s\"\n", str, old, new);
5\. #endif
6\.   if (str != NULL && str->s != NULL && *str->s != '\0'
7\.       && old != NULL && *old != '\0' && new != NULL) {
8\.     size_t l_new = strlen(new);
9\.     size_t l_old = strlen(old);
10\.     if (l_new > l_old) {
11\.       Str *e = STR_printf_str(str,
12\.           "str_replace: new (\"%s\") longer than old (\"%s\")",
13\.           new, old);
14\.       STR_crash(e->s);
15\.       }
16\.     char *from = str->s;
17\.     char *to = from;
18\.     char *p = from;
19\.     while (p != NULL) {
20\.       p = strstr(from, old);
21\.       if (p != NULL) {
22\.         size_t dist = p - from;
23\.         strncpy(to, from, dist);
24\.         to += dist;
25\.         from += dist + l_old;
26\.         strncpy(to, new, l_new);
27\.         to += l_new;
28\.         }
29\.       }
30\.     strcpy(to, from);
31\.     }
32\.   } // str_replace
Listing 6-40.
str_replace()
```

由于替换是原地进行的，你从三个指向字符串开头的指针开始：`from` 指向输入字符串，并随着搜索的进行而移动；`to` 用于构建替换后的新版本字符串；`p` 用于执行搜索。

你不能使用 `from` 进行搜索，因为你需要记住最后一个被替换的子字符串结束的位置：你使用 `p` 进行搜索（第 20 行）；如果搜索成功，你计算需要将原始字符串中的多少个字符复制到新的（绝不会更长）字符串中（第 22 行）。在第 23 行复制这些字符后，你在第 24 行将输出指针重新定位到这些字符之后，并在第 25 行将输入指针重新定位到新找到的待替换子字符串之后。最后，你在第 26 行将替换字符串复制到输出，并将输出指针重新定位到其后。

第 30 行用于将紧随最后一个被替换子字符串实例之后的字符复制到输出字符串。请注意，`strcpy()` 也会复制终止的 `NULL` 字符，至此，操作完成。



## 提取子字符串

能够从字符串中提取子字符串非常有用。你可以通过以下三个宏来实现，而无需定义新函数：

```
#define STR_sub(str, from, before)                                 \
str_new(&(str), (before) - (from), (str)->s + (from), ' ')
#define STR_sub_from(str, from)                                    \
str_new(&(str), STR_len(str) - (from), (str)->s + (from), ' ')
#define STR_sub_before(str, before)                                \
str_new(&(str), (before), (str)->s, ' ')
```

但如果你希望添加一些检查，以确保不会超出字符串的边界，你可能会更喜欢使用以下宏：

```
#define STR_sub(str, from, before)  str_sub(str, from, before)
#define STR_sub_from(str, from)     str_sub(str, from, STR_len(str))
#define STR_sub_before(str, before) str_sub(str, 0, before)
```

具体工作由清单 6-41 中展示的函数完成。

```
//--------------------------------------------------------------------- str_sub
Str *str_sub(Str *str, size_t from, size_t before) {
#if STR_LOG
printf("=== str_sub from %p: from %zu before %zu\n", str, from, before);
#endif
Str *new_str = NULL;
if (str != NULL && str->s != NULL && *str->s != '\0') {
size_t len = strlen(str->s);
if (from = len || before > len || before s);
}
new_str = str_new(&str, before - from, str->s + from, ' ');
}
return new_str;
} // str_sub
清单 6-41.
str_sub()
```

无论使用哪种方式，你都可以执行清单 6-42 中展示的示例。

```
STR_setup;
printf("\n-----------------------------------------------extract\n");
Str *str0 = STR_new("0123456789ABCDEF");
printf("\n");
printf("--- Extract four characters from the middle\n");
Str *str = STR_sub(str0, 5, 9);
printf("--- \"%s\"\n\n", STR_string(str));
printf("--- Extract the first three characters\n");
str = STR_sub_before(str0, 3);
printf("--- \"%s\"\n\n", STR_string(str));
printf("--- Extract the last character\n");
str = STR_sub_from(str0, STR_len(str0) - 1);
printf("--- \"%s\"\n\n", STR_string(str));
printf("--- Extract all characters except the first one\n");
str = STR_sub_from(str0, 1);
printf("--- \"%s\"\n\n", STR_string(str));
printf("--- Clone the string (i.e., extract all characters)\n");
str = STR_clone(str0);
printf("--- \"%s\"\n\n", STR_string(str));
STR_dismantle;
清单 6-42.
提取子字符串
```

最后一个示例展示了宏 `STR_clone()` 的用法：

```
#define STR_clone(str) str_new(&str, STR_len(str), STR_string(str), ' ')
```

你也可以像下面这样使用 `str_sub()`：

```
#define STR_clone(str) str_sub(str, 0, STR_len(str))
```

但何必多此一举呢？当你提取整个字符串时，`str_sub()` 中额外的检查总是会成功通过。

如果你使用调用 `str_sub()` 的宏，清单 6-43 展示了执行清单 6-42 代码时你将得到的输出。

```
-----------------------------------------------extract
=== str_new: (nil) 0 "0123456789ABCDEF" '\0'-> 0x17e6010
--- Extract four characters from the middle
=== str_sub from 0x17e6010: from 5 before 9
=== str_new: 0x17e6010 4 "56789ABCDEF" ' '-> 0x17e6060
--- "5678"
--- Extract the first three characters
=== str_sub from 0x17e6010: from 0 before 3
=== str_new: 0x17e6010 3 "0123456789ABCDEF" ' '-> 0x17e60a0
--- "012"
--- Extract the last character
=== str_sub from 0x17e6010: from 15 before 16
=== str_new: 0x17e6010 1 "F" ' '-> 0x17e60e0
--- "F"
--- Extract all characters except the first one
=== str_sub from 0x17e6010: from 1 before 16
=== str_new: 0x17e6010 15 "123456789ABCDEF" ' '-> 0x17e6120
--- "123456789ABCDEF"
--- Clone the string (i.e., extract all characters)
=== str_new: 0x17e6010 16 "0123456789ABCDEF" ' '-> 0x17e6160
--- "0123456789ABCDEF"
=== str_release_all
清单 6-43.
提取子字符串的输出
```

当你使用“简化版”宏时，唯一能看到的区别是以 `"=== str_sub"` 开头的日志条目，因为这些条目是在 `str_sub()` 内部生成的。

但请注意，由于 `str_sub()` 中包含检查，不调用它的宏行为会有所不同。例如，如果你尝试提取一个 `before <= from` 的子字符串，`str_sub()` 会引发异常，但显然，不调用 `str_sub()` 的“简化版”宏则不会。特别是，当 `before == from` 时，它们会提取整个字符串；而当 `before < from` 时，它们会导致程序崩溃。

这就是问题的关键所在：不检查输入，后果自负！


## 连接字符串

在 C 语言中，你可以使用 `strcat()` 连接两个字符串，如下例所示：

```
char s0[20] = "bla bla";
char s1[10] = "Xblu blu";;
...
char *s = strcat(s0, s1);
```

连接操作产生的结果等同于执行以下代码：

```
char *s0 = "bla blaXblu blu";
char *s = s0;
```

换句话说，`strcat()` 会将 `s1` 写入 `s0` 的末尾（前提是有足够的空间），然后返回 `s0` 的地址。另一个用于连接字符串的标准 C 函数 `strncat()` 的工作方式与 `strcat()` 类似，唯一的区别在于它允许你指定要将 `s1` 中的多少个字符追加到 `s0`。

我可能没有告诉你任何你不知道的事情，但我希望确保我们从相同的基础出发。

除了不检查输入参数（这虽然非常高效，但可能导致灾难性后果）这个常见问题外，`strcat()` 还有一个限制：它只能连接两个字符串。你可以像这样操作：

```
strcat(strcat(strcat(s0, s1), s2), s3);
```

但如果能向函数传递任意数量的字符串，比如这样：

```
super_strcat(s0, s1, s2, s3);
```

那就更好了。

这正是 `str_concat()` 所实现的功能：

```
Str *str_concat(Str **str0, ...);
```

`str_concat()` 与 `strcat()` 的另一个不同之处在于，它会创建一个包含合并后 C 字符串的新 `Str`，而不是将后续字符串追加到第一个字符串上。这种策略消除了写入超出第一个字符串末尾的风险。

清单 6-44 展示了一些示例，清单 6-45 展示了它们的输出。

```
STR_setup;
printf("------------------------------------------------concat\n");
Str *strA = STR_new("55555");
Str *strB = STR_new("333");
STR_setup;
Str *strC = STR_new("4444");
Str *strD = STR_new("22");
printf("\n--- Concatenating \"%s\", \"%s\", \"%s\", and \"%s\"\n",
strA->s, strB->s, strC->s, strD->s);
Str *str = STR_concat(strA, strB, strC, strD);
printf("--- Result: \"%s\"\n", str->s);
printf("\n--- Concatenating \"%s\" and \"%s\"\n", strA->s, strD->s);
str = STR_concat(strA, strD);
printf("--- Result: \"%s\"\n", str->s);
printf("\n--- Concatenating \"%s\" and \"%s\"\n", strB->s, strA->s);
str = STR_concat_str(strA, strB, strA);
printf("--- Result: \"%s\"\n", str->s);
strB = STR_new("");
printf("\n--- Concatenating \"%s\" with \"%s\", \"%s\", and \"%s\"\n",
strB->s, strA->s, strB->s, strC->s);
str = STR_concat(strB, strA, strB, strC);
printf("--- Result: \"%s\"\n", str->s);
STR_dismantle;
printf("\n--- Concatenating \"%s\" on its own!\n", strA->s);
Str *str = STR_concat(strA);
printf("--- Result: \"%s\"\n", str->s);
STR_dismantle;
清单 6-44.
连接字符串
```

`STR_concat()` 将新字符串推入默认栈，而 `STR_concat_str()` 则允许你指定目标栈。

```
------------------------------------------------concat
=== str_new: (nil) 0 "55555" '\0'-> 0x1539010
=== str_new: 0x1539010 0 "333" '\0'-> 0x1539050
=== str_new: (nil) 0 "4444" '\0'-> 0x1539090
=== str_new: 0x1539090 0 "22" '\0'-> 0x15390d0
--- Concatenating "55555", "333", "4444", and "22"
=== str_concat: 0x15390d0 ...
=== str_new: 0x15390d0 14 "(null)" '\0'-> 0x1539110
--- Result: "55555333444422"
--- Concatenating "55555" and "22"
=== str_concat: 0x1539110 ...
=== str_new: 0x1539110 7 "(null)" '\0'-> 0x1539150
--- Result: "5555522"
--- Concatenating "333" and "55555"
=== str_concat: 0x1539010 ...
=== str_new: 0x1539050 8 "(null)" '\0'-> 0x1539190
--- Result: "33355555"
=== str_new: 0x1539150 0 "" '\0'-> 0x15391d0
--- Concatenating "(null)" with "55555", "(null)", and "4444"
=== str_concat: 0x15391d0 ...
=== str_new: 0x15391d0 9 "(null)" '\0'-> 0x1539200
--- Result: "555554444"
=== str_release_all
--- Concatenating "55555" on its own!
=== str_concat: 0x1539190 ...
=== str_new: 0x1539190 5 "(null)" '\0'-> 0x1539090
--- Result: "55555"
=== str_release_all
清单 6-45.
连接字符串的输出
```

倒数第二个示例表明，你可以在任何位置连接未初始化的字符串。

最后一个示例表明，你可以连接单个字符串。不过，即使你将其视为克隆现有字符串的另一种方式，这也没什么意义。

此外，`str_printf()` 也支持可变数量的参数（参见清单 6-13）。在这种情况下，该函数所做的只是将参数列表传递给 `vsprintf()`，而 `str_concat()` 必须处理这些参数。其棘手之处在于，无法知道参数列表中有多少个参数！

像 `printf()` 这样的函数知道何时停止，因为跟在格式化字符串后面的参数必须与各个格式说明符匹配。

例如，在

```
printf("The length of \"%s\" is %zu\n", a_string, strlen(a_string));
```

中，`printf()` 使用可变参数列表中的第一个参数满足格式 `%s`，使用第二个参数满足 `%zu`。之后，由于没有更多的格式需要满足，`printf()` 停止扫描后续参数。

如果你在网上搜索，会发现大多数示例都涉及告诉函数需要处理多少个参数。也就是说，标准技术是编写一个具有以下原型的函数：

```
Str *counted_str_concat(int n_str, Str **str0, ...);
```

然后，该函数通过 `n_str` “知道”要处理多少个字符串。但这很丑陋：调用函数时，你需要先数一下要连接的字符串数量。

另一种可能性是在要连接的字符串列表之后编写一个可识别的 `Str`。你可以像这样调用这样一个函数：

```
Str *result = ended_str_concat(str0, str1, str2, str3, str_recognizable);
```

然后，该函数可以遍历参数列表，并在遇到特殊的 `Str` 时停止。这比“计数”函数要好，但并非完全令人满意：你会多少次忘记在列表末尾编写可识别的字符串？

要了解如何借助宏来实现这一点，请看以下两个定义：

```
#define STR_concat(...)           str_concat(&str_stack, __VA_ARGS__, NULL)
#define STR_concat_str(str0, ...) str_concat(&(str0), __VA_ARGS__, NULL)
```

作为最后一个参数传递给 `str_concat()` 的 `NULL` 就是可识别的字符串，它消除了定义终止字符串的需要。你按如下方式声明函数：

```
Str *str_concat(Str **str0, ...);
```

使用宏有两个优点：第一个优点（与本章中你已经看到的其他大多数宏共享）是，你不需要指定默认栈或记住在 `str0` 之前写一个取地址符 `&`；另一个优点是，你不可能忘记在函数的最后一个参数处写一个 `NULL`。

宏定义中的省略号（匹配任意数量的参数）会被转换为关键字 `__VA_ARGS__`，而该关键字又匹配函数中的省略号。当你调用函数时，编译器通过将参数的值从最后一个参数开始压入栈来传递参数，这样第一个参数就是函数中第一个被弹出的参数。因此，你传递给任一宏的参数都紧挨在 `NULL` 之上被压栈，而 `&str_stack` 或 `&str0` 则被压在最上面。该函数只看到一个参数列表，这意味着它可以通过查找 `NULL` 来确定参数的数量。我承认我为这个技巧感到自豪，我从未在任何地方看到过提及它！

清单 6-46 展示了 `str_concat()`。



```
1\. //------------------------------------------------------------------ str_concat
2\. Str *str_concat(Str **str0, ...) {
3\. #if STR_LOG
4\.   printf("=== str_concat: %p ...\n", *str0);
5\. #endif
6\.   Str **str_stack_p = str0;
7\.   if (*str_stack_p != NULL) {
8\.     str_stack_p = (*str0)->stack_p;
9\.     if (str_stack_p == NULL) {
10\.       STR_setup;
11\.       Str *e = STR_printf("str_concat: Invalid reference Str (%p)", str0);
12\.       STR_crash(e->s);
13\.       STR_dismantle;
14\.       }
15\.     }
16.
17\.   // 首先确定字符串的数量及其总长度。
18\.   size_t tot_l = 0;
19\.   va_list va;
20\.   Str *str_k = NULL;
21\.   va_start(va, str0);
22\.   int n = 0;
23\.   do {
24\.     str_k = va_arg(va, Str *);
25\.     if (str_k != NULL) {
26\.       if (str_k->s != NULL) tot_l += strlen(str_k->s);
27\.       n++;
28\.       }
29\.     } while (str_k != NULL);
30\.   va_end(va);
31.
32\.   // 然后创建输出字符串，并将输入字符串复制到其中。
33\.   Str *new_str = str_new(str_stack_p, tot_l, NULL, '\0');
34\.   char *s = new_str->s;
35\.   va_start(va, str0);
36\.   for (int k = 0; k s != NULL) {
39\.       size_t len = strlen(str_k->s);
40\.       (void)memcpy(s, str_k->s, len);
41\.       s += len;
42\.       }
43\.     }
44\.   va_end(va);
45.
46\.   return new_str;
47\.   } // str_concat
清单 6-46.
str_concat()
```

`str_concat()` 会遍历参数列表两次：第一次在第 23 行到第 29 行，用于累加所有字符串的长度；第二次在第 36 行到第 43 行，用于实际执行拼接操作。

第一个循环会一直持续，直到遇到 `NULL` 字符串为止，该 `NULL` 字符串始终跟在调用程序中传递给宏的字符串之后。

最初，第 26 行和第 36 行没有 `if` 语句，但我添加了它们，否则 `str_concat()` 将无法处理未初始化的字符串。

## 更多功能？

显然，可以添加更多的函数和宏。例如，Java 提供了 `String` 方法 `startsWith(String)` 和 `endsWith(String)`。你可以用类似下面的方式轻松实现等效的宏：

```
#define STR_starts_with(str, ss) (!strncmp((str)->s, ss, strlen(ss)))
#define STR_ends_with(str, ss)                              \
(!strcmp((str)->s + strlen((str)->s) - strlen(ss), ss))
```

然后或许可以开发相应的函数来检查输入参数。但何时停止呢？

## 总结

在本章中，你学习了如何构建一个函数库，以改进 C 语言中字符串的标准处理方式。表 6-1 列出了所有函数及其关联的宏，而表 6-2 列出了额外的宏。

表 6-2.

额外宏列表

| 宏 | 描述 |
| --- | --- |
| `STR_char(str, k)` | 返回 `Str` 的 C 字符串中的第 `k` 个字符。 |
| `STR_clone(str)` | 创建一个与给定 `Str` 完全相同的新 `Str`。 |
| `STR_dismantle` | 释放一个字符串栈。 |
| `STR_display(str)` | 在 `stdout` 上打印 `Str` 结构的所有组件。 |
| `STR_len(str)` | 返回 `Str` 中 C 字符串的长度。 |
| `STR_len_allocated(str)` | 返回 `Str` 中已分配的 C 字符串的大小。 |
| `STR_set_char(str, k, c)` | 将 `Str` 的 C 字符串中的第 `k` 个字符设置为 `c`。 |
| `STR_setup` | 初始化一个字符串栈。 |
| `STR_string(str)` | 返回 `Str` 的 C 字符串。 |

表 6-1.

函数及其关联宏列表

| 函数声明 | 描述和宏 |
| --- | --- |
| `void str_clean_up(Str *str);` | 将所有空格和不可打印字符的序列替换为单个空格，并移除前导和尾随空格。 `#define STR_clean_up(str)` |
| `Str *str_concat(Str **str0, ...);` `警告：应通过宏调用。` | 将任意数量的 `Str` 连接成一个新的 `Str`。 `#define STR_concat(...)` `#define STR_concat_str(str0, ...)` |
| `void str_copy_string(Str *str, char *s, char pad)` | 将一个字符串复制到 `Str`，可能进行截断或填充。 #define STR_copy_string(str, s, pad) |
| `void str_crash(char *e, char *file, int line);` | 报告灾难性错误并中止程序。 `#define STR_crash(e)` |
| `char *str_first(Str *str, char *s, size_t from);` | 查找子字符串的首次出现位置，可从开头开始或不从开头开始。 `#define STR_first(str, s)` `#define STR_first_from(str, s, from)` |
| `char *str_first_c(Str *str, char c, int ignore, size_t from);` | 查找字符的首次出现位置，可区分大小写或不区分，可从开头开始或不从开头开始。 `#define STR_first_c(str, c)` `#define STR_first_c_from(str, c, from)` `#define STR_first_cc(str, c)` `#define STR_first_cc_from(str, c, from)` |
| `char *str_last(Str *str, char *s, size_t before);` | 查找子字符串的最后一次出现位置，可在给定位置之前查找或不。 `#define STR_last(str, s)` `#define STR_last_before(str, s, before)` |
| `char *str_last_c(Str *str, char c, int ignore, size_t before);` | 查找字符的最后一次出现位置，可区分大小写或不区分，可在给定位置之前查找或不。 `#define STR_last_c(str, c)` `#define STR_last_c_before(str, c, before)` `#define STR_last_cc(str, c)` `#define STR_last_cc_before(str, c, before)` |
| `void str_list(Str *str);` | 列出栈中的所有字符串。 `#define STR_list()` `#define STR_list_str(str)` |
| `Str *str_new(Str **str_p, size_t len, char *s);` | 分配一个新字符串并将其添加到栈中。 `#define STR_new(s)` `#define STR_new_str(str, s)` |
| `Str *str_printf(Str **str_p, char *fmt, ...);` | 返回一个包含格式化 C 字符串的新 `Str`。 `#define STR_printf(fmt, ...)` `#define STR_printf_str(str, fmt, ...)` |
| `void str_release(Str **str);` | 从栈中移除一个字符串并释放它。 `#define STR_release(str)` |
| `void str_release_all(Str *str);` | 释放栈中的所有字符串。 `#define STR_release_all()` `#define STR_release_all_str(str)` |
| `void str_remove(Str *str, size_t from, size_t before);` | 从字符串中移除一个范围内的字符。 `#define STR_remove(str, from, before)` `#define STR_remove_from(str, from)` `#define STR_remove_before(str, before)` |
| `void str_replace(Str *str, char *old, char *new);` | 将子字符串的所有出现替换为新的子字符串，前提是新子字符串长度不超过原字符串。 `#define STR_replace(str, old, new)` |
| `void str_replace_c(Str *str, char old, char new, int keep);` | 将字符的所有出现替换为新字符，可选择保持大小写。 `#define STR_replace_c(str, old, new, 0)` `#define STR_replace_cc(str, old, new, 1)` |
| `Str *str_sub(Str *str, size_t from, size_t before);` | 从 `Str` 中提取一个子字符串并将其保存到新的 `Str` 中。 `#define STR_sub(str, from, before)` `#define STR_sub_from(str, from)` `#define STR_sub_before(str, before)` |
| `void str_to_upper_lower(Str *str, int (*f)(int));` | 将字符串转换为大写或小写。 `#define STR_tolower(str)` `#define STR_toupper(str)` |



