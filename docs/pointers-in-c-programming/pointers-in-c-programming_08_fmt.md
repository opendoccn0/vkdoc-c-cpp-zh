# 8. 通过范围表示子字符串

第 7 章中的迭代器让我感到困扰的一点是，当我们搜索单词或整数时，并没有得到匹配到的字符串。我们只得到了一个指向匹配起始位置的指针。如果我们想知道匹配的长度，就需要再次搜索匹配的结束位置。要提取单词，我们要么将它们复制到另一个字符串中，要么需要一种表示子字符串的方法。这两种方法都很容易实现，但更有趣的是表示和处理子字符串，因此在本章中，我们将尝试一种能够处理此问题的字符串表示形式。我们不会为另一种字符串表示形式实现完整的库，但会提供足够的内容作为起点，以备你日后有此需求。

使用零终止字符来定义字符串结尾的问题在于，我们无法在字符串内部终止一个子字符串。如果我们在那里添加一个零字符，那么整个字符串就会在那个位置被终止。零终止是字符串的一种简单解决方案。它将终止符嵌入字符串内部，因此即使我们从字符串内部的某个起始点开始修改字符串，也无需额外的簿记来知道字符串的结束位置。但现在我们需要一种替代方案。有两个显而易见的解决方案：记录子字符串的起始位置和长度，或者记录其起始位置和结束位置。这两种方案是等价的。如果我们有一个指向字符串起始位置的指针 `begin`，以及它的长度 `n`，那么 `begin + n` 就是指向字符串末尾后一个位置的指针。反之，如果我们有指向起始位置的指针 `begin` 和指向末尾后一个位置的指针 `end`，那么 `end - begin` 就是它的长度。

![../images/500158_1_En_8_Chapter/500158_1_En_8_Fig1_HTML.png](img/500158_1_En_8_Fig1_HTML.png)

图 8-1 子字符串的范围表示

选择是任意的，但我将采用指向子字符串起始和结束位置的指针；见图 8-1。在图中，我们有两个重叠的字符串：`foobarbazqux` 和 `bar`。由于没有终止符，除非检查指针，否则你无法看出 `bar` 字符串位于较长的 `foobarbazqux` 字符串内部。我选择了起始/结束（即范围）表示法，因为它类似于我们在第 5 章和第 6 章中表示数组范围的方式，因此我们对此很熟悉。我们可以这样定义数据结构：

```c
struct range {
  char *begin;
  char *end;
};
typedef struct range substr;
```

我将 `struct` 命名为 `range`，但字符串类型命名为 `substr`，因为我打算将 `range` 数据结构用于子字符串之外的更多用途。它稍后也将成为迭代器设计模式的一部分。

我将让返回 `substr` 对象或将其作为参数传递的函数按值传递它们。它们是很小的对象，只有两个指针，而且在几乎所有使用这种字符串表示的函数中，我们无论如何都需要将这两个指针传递给函数，因此我们不妨将它们作为 `struct` 的一部分来传递。使用按值传递可以让我们在函数参数中使用创建字符串的表达式。我们不能取表达式的地址，需要变量才能做到，因此按引用传递无法实现这一点。按值返回极大地简化了我们的代码，因为我们无法返回局部变量的地址——它们在调用者使用之前就会消失——而且我们还没有学习如何在堆上分配内存。

当我们创建一个 `substr` 对象时，我们创建了一个带有 `begin` 和 `end` 字段的 `struct`，我们可以使用这个宏来节省一些打字量：

```c
#define SUBSTR(b,e) \
    (substr){ .begin = (b), .end = (e) }
```

如果你有一个以零结尾的 C 字符串，我们可以找到零终止符并获取指向它的指针。该指针将指向最后一个“真实”字符之后的位置，并在我们的新表示法中充当结束指针：

```c
substr as_substr(char *s)
{
    char *x = s;
    while (*x) x++;
    return SUBSTR(s, x);
}
```

如果你有一个缓冲区 `s`，并且想要获取其中从索引 `i` 到 `j` 的子串，可以这样做：

```c
substr slice(char *s, int i, int j)
{
    assert(i <= j);
    return SUBSTR(s + i, s + j);
}
```

作为该结构的一个不变条件，我们要求 `begin` 和 `end` 始终指向同一个已分配的缓冲区（有一个例外），并且要求 `begin <= end`。这两个指针可以相等，如果相等，则表示一个空字符串。但我们不允许 `end` 出现在 `begin` 之前。那么字符串的长度始终是 `end - begin`。该表示法的一个特殊情况是，我们允许 `begin` 为 `NULL`。我们可以利用这一点在函数中测试特殊情况，例如，表示我们搜索了某个子串但未找到，或者我们可以使用这个 `NULL` 子串来表示迭代器终止。

这些辅助宏使得检查 `NULL` 和空字符串以及获取其长度更加容易。

```c
#define null_substr(x)  ((x).begin == 0)
#define empty_substr(x) ((x).begin == (x).end)
#define substr_len(x)   ((x).end - (x).begin)
```

为了更容易地返回 `NULL` 子串，我们定义了一个常量：

```c
static substr const NULL_SUBSTR = { .begin = 0 };
```

如果我们有了自己的字符串表示法，但需要将其转换为 C 的表示法，一种选择是将字符串复制到缓冲区并以零结尾。下面的函数实现了这一点。我们不在其中检查缓冲区溢出，而是将这一责任留给调用者。函数的调用者可以轻松且高效地检查缓冲区的长度是否至少为 `substr_len(x) + 1`。

```c
char *substr_to_buf(char *to, substr from)
{
    while (from.begin != from.end) {
        *to++ = *from.begin++;
    }
    *to = '\0';
    return to;
}
```

该函数隐含地假设你不会写入 `from` 所指向的缓冲区范围。如果你这样做了，那么你可能会在复制完成之前覆盖正在复制的字符串。该函数并非设计用于处理此类情况，因此它不会处理。我们稍后会编写一个能正确处理此类情况的复制函数。

当我们处理 `substr` 对象时，我们可以对缓冲区溢出采取更谨慎的态度。如果这些对象被创建时指向一个有效的缓冲区，那么我们就有了一个可以写入的有效范围，并且在我们的代码中，我们可以确保永远不会写入该范围之外。

由于 C 的 I/O 函数假定字符串是以零结尾的，因此我们无法将它们与我们的新表示法一起使用。但当然，我们可以轻松地编写自己的 I/O 函数。我不会写很多，但作为一个示例，以下函数将一个字符串写入标准输出：

```c
void print_substr(substr s)
{
    while (s.begin != s.end) {
        putchar(*s.begin++);
    }
}
```

我们可以创建图 8-1 中的两个字符串，并像这样打印它们：

```c
char buf[] = "foobarbaz";
substr string = as_substr(buf);
substr bar = slice(buf, 3, 6);
print_substr(string); printf("\n");
print_substr(bar); printf("\n");
```

如果你的 `substr` 结束于底层 C 字符串的零终止符处，那么你当然仍然可以使用像 `printf()` 这样的函数：

```c
printf("my favorite string is \"%s\"\n",
       string.begin);
```

但如果不是这样，你最终会打印超出字符串范围的内容，直到遇到下一个零终止符——如果存在的话，因为我们并不要求我们的 `substr` 对象指向一个 C 字符串，只要求它们有一个底层的 `char` 缓冲区。

当然，如果你想将子串与 `printf()` 一起使用，可以复制它：

```c
char tmp[substr_len(bar) + 1];
substr_to_buf(tmp, bar);
printf("my second favorite string is \"%s\"\n",
       tmp);
```

或者，如果底层缓冲区不是只读的（例如 C 字面量字符串），你可以在写入之前插入一个零终止符，并在之后恢复该字符。以下两个函数处理这种情况：

```c
char zero_term(substr s)
{
    char c = *s.end;
    *s.end = '\0';
    return c;
}
void restore_term(substr s, char c)
{
    *s.end = c;
}
```

你可以像这样使用它们：

```c
char c = zero_term(bar);
printf("%s\n", bar.begin);
restore_term(bar, c);
```

# 引言

在这个例子中，它能正常工作是因为我们使用了一个 `char` 数组作为底层缓冲区。如果我们之前对 `buf` 使用了字面量字符串，那么行为将是未定义的。

在本章的剩余部分，我们将不关心如何与 C 字符串及我们的 `substr` 对象进行相互转换。我们将探索如何编写自己的字符串库——或者至少是一个玩具版本——并且我们始终可以根据需要编写处理转换或 I/O 的代码。

## 基本操作

作为热身练习，我们可以实现几个简单的字符串操作。在本书中，我们已经多次实现了反转功能，因此可以从这里开始。这是一个熟悉的函数，在反转 `substr` 对象时，基本没有太大变化：

```c
void substr_rev(substr s)
{
    if (empty_substr(s)) return;
    char * restrict x = s.begin;
    char * restrict y = s.end - 1;
    for (; x < y; x++, y--) {
        char c = *x; *x = *y; *y = c; // 交换
    }
}
```

如果 `begin` 和 `end` 指向同一位置，那么 `y` 最终会指向 `begin` 的前一个位置，因此我们永远不会进入 `for` 循环，一切都会按预期工作。然而，从 `begin` 减去 1 只有在那个位置位于我们正在操作的已分配内存范围内时，才能保证得到一个有效的指针。这*极*不可能成为问题——我无法想象我们必须在哪种架构上工作——但为了完全符合标准，我们不应该从一个可能指向缓冲区起始位置的指针中减去 1。避免这种情况很容易，这就是为什么我们在函数开头有 `empty_substr()` 检查的原因。

如果字符串不为空，我们会得到一个指向第一个元素的指针 `x`，以及一个指向最后一个元素的指针 `y`。最后一个元素位于 `end` 之前一个位置，因为我们的数据结构规定 `end` 应指向最后一个字符之后的位置。在反转过程中，这两个指针指向同一个缓冲区，但它们不应指向相同的字符（除了它们在中间相遇时，这无关紧要）。因此，我们可以将指针声明为 `restrict`。这在这个函数中不会给我们带来任何编译器优化，因为我们在移动指针之前，每个指针只取值一次。尽管如此，当一个指针不应能够读取通过另一个指针写入的值时，我们不妨声明这一点。将来，我们可能会更改实际的取值操作，届时可能会有优化收益。如果将来情况相反，我们需要指针访问重叠的数据，我们随时可以再次移除 `restrict`。在这里，它主要起到向程序员注释数据不重叠的作用。

除此之外，反转函数的工作方式与我们之前看到的一样。我们将 `x` 向上移动，`y` 向下移动，沿途交换 `char`，当它们在字符串中间相遇时停止。

另一个类似简单的操作是交换两个子字符串。它们可以来自同一个缓冲区或不同的缓冲区，但如果它们在同一个缓冲区中，我们将要求它们不重叠。交换重叠的字符串意味着什么，除非重叠部分在两个字符串中完全相同，否则定义不明确。因此，我们只交换不重叠的字符串。其代码很简单，近乎琐碎：

```c
void swap_substr(substr x, substr y)
{
    char * restrict p = x.begin;
    char * restrict q = y.begin;
    for (; p != x.end && q != y.end; p++, q++) {
        char c = *p; *p = *q; *q = c; // 交换
    }
}
```

要使用此函数进行正确的交换，两个子字符串应具有相同的长度。否则，只有较长字符串的部分内容会被移动。这个检查我们也留给调用者，但我们仍然确保不会写入任一子字符串之外。即使调用者没有检查交换是否合适，我们也不希望发生缓冲区溢出。当我们拥有所有必要信息来避免缓冲区溢出时（就像我们的表示方式那样，与 C 语言的普通缓冲区不同），我们就应该利用它来编写防御性代码。

比前面那些函数更有用的是通用复制函数。在这里，我们还应该考虑子字符串是否可能重叠。`strcpy()` 函数指出，如果输入和输出重叠，则行为未定义，因此我们在第 7 章中编写的函数隐式假设它们不重叠。如果字符串重叠但目标地址低于源地址，它仍然可以工作，但如果情况相反，则会失败。我们可以做得更好。

问题在于，如果复制的源和目标重叠，那么我们在复制之前就有覆盖部分源数据的风险。考虑图 8-2，其中我们有重叠的字符串 `x` 和 `y`。如果我们想将 `x` 写入 `y`，并且我们从左侧开始，我们首先将 `f` 复制到 `y` 的第一个位置。然而，这恰好是重叠区域的第一个字母，现在 `bar` 中的 `b` 消失了。当我们在复制过程中到达它时，我们已经用 `foo` 替换了 `bar`，最终 `y` 会变成 `foofoo`。但是，如果我们改为从右侧开始，我们会在到达重叠区域之前将 `bar` 写入 `y` 的非重叠部分，最终得到正确的 `foobar`。如果我们反向复制，即从 `y` 复制到 `x`，那么从左侧复制会有效——我们会在开始写入 `x` 之前将重叠的 `bar` 复制到 `x` 的开头，但现在从右侧复制则无效。如果两个子字符串重叠，我们必须根据它们的位置选择复制的方向。如果目标位于左侧，我们可以从左侧复制；但如果目标位于右侧，则必须从右侧复制。

![图 8-2](img/500158_1_En_8_Fig2_HTML.png)

图 8-2 复制重叠的子字符串

我们不应将较长的字符串复制到较短的字符串中。这样做有写入缓冲区之外的风险。我们的数据结构告诉我们，我们可以写入子字符串的 `end`，但我们不知道之后是否有任何有效的内存可供写入。然而，将较短的字符串写入较长的字符串并没有什么问题。这通常很有用，例如，如果我们想拼接多个字符串。因此，我们将尽可能多地从源字符串复制到目标字符串，如果到达目标末尾则停止。如果我们在到达目标末尾之前完成复制，我们希望调用者知道我们复制了多少内容。我们可以通过多种方式实现这一点，例如，返回一个新的 `substr`，该子字符串从目标字符串中的下一个空闲字符开始，到目标字符串的末尾结束。

这样的复制函数可以如下所示：

```c
#define MIN(a,b) (((a) < (b)) ? (a) : (b))

substr copy_substr(substr to, substr from)
{
    if (empty_substr(from)) return to;
    size_t n = MIN(substr_len(from), substr_len(to));
    if (to.begin < from.begin) {
        // 从左到右复制
        for (size_t i = 0; i < n; i++) {
            to.begin[i] = from.begin[i];
        }
    } else {
        // 从右到左复制
        char * p = to.begin + n;
        char * q = from.begin + n;
        while (n > 0) {
            p--; q--; n--;
            *p = *q;
        }
    }
    return SUBSTR(to.begin + n, to.end);
}
```

我们取最短的字符串长度来计算实际应操作的区间。这是在两个方向复制之前放置指针的最简单方法。当我们从右侧复制时，我们在测试是否到达区间起始位置之前先递减并赋值。区间在起始和结束方面是不对称的，因为结束指针指向最后一个字符之后的一个地址，而起始指针指向第一个字符。由于这种差异，如果从空字符串开始，从右侧复制的代码将无法工作，因此我们在函数开头明确处理这种情况。

我们使用两个 `begin` 指针来确定是从左侧还是从右侧复制。我们不测试它们是否实际重叠，因为我们可以以任何一种方式复制它们。从技术上讲，如果 `begin` 指针不指向同一个已分配的缓冲区，比较它们属于未定义行为。尽管如此，如果它们不指向同一个缓冲区，那么它们就不会重叠，因此我们并不关心比较的结果——无论测试结果如何，复制操作仍然有效。

为了比较字符串，我们也可以自己编写函数。事实上，我们必须这样做，因为 C 语言的 `strcmp()` 只能处理以零结尾的字符串。实现 `strcmp()` 相当直接，因为你只需逐字符比较字符串，直到发现差异，如果遇到零字符则跳出循环。对于 `substr` 字符串，我们也可以采用几乎相同的方法，但必须区别处理遍历完其中一个或两个字符串的情况。

使用零结尾字符串时，除非比较两个完全相同的字符串，否则最终总会发现差异；至少，当到达其中一个字符串的末尾时，我们会看到一个零字符。如果一个字符串是另一个字符串的前缀，那么它们在该点之前完全相同，而字符串排序规则规定较短的字符串应更小。如果我们在发现两个字符串字符不同时跳出循环，这也能捕获一个字符串是另一个字符串前缀的情况。我们能够正确地将较短的字符串识别为字典序更小的字符串，因为它包含零字符。使用我们新的字符串表示形式，当看到不同字符时，我们仍然可以确定顺序；但除此之外，我们必须继续比较直到最短字符串的末尾，然后判断两个字符串中哪一个更短。实现方式如下：

# 子字符串比较与排序

```c
int substr_cmp(substr x, substr y)
{
while (x.begin != x.end && y.begin != y.end) {
if (*x.begin  *y.begin) return +1;
x.begin++; y.begin++;
}
// 我们已经到达其中一个子字符串的末尾。
// 如果它们长度相同，则相等，
// 否则，较短的字符串最小
if (x.begin < x.end) return +1;   // x 更长
if (y.begin < y.end) return -1; // y 更长
return 0; // 字符串相等
}
```

我们不能直接将该函数与 `qsort()` 一起使用，因为我们为它提供了与 `strcmp()` 相同的接口，但通过一个包装器，你现在可以对 `substr` 对象进行排序：

```c
#include 
#include 
#include 
#include "substr.h"
int cmp_func(void const *x, void const *y)
{
substr const *a = x;
substr const *b = y;
return substr_cmp(*a, *b);
}
int main(void)
{
char const *x = "foobarbaz";
int n = strlen(x);
substr suffixes[n];
for (int i = 0; i < n; ++i) {
suffixes[i] = slice((char *)x, i, n);
}
qsort(suffixes, n, sizeof *suffixes, cmp_func);
for (int i = 0; i < n; ++i) {
print_substr(suffixes[i]); putchar('\n');
}
return 0;
}
```

在程序中，假设

```c
#include "substr.h"
```

为你提供了我们编写的 `substr` 函数的定义。

我们本可以继续花些时间实现操作 `substr` 字符串表示形式的函数，但在继续之前，我认为是时候看看最初促使我们采用新表示形式的迭代器问题了。

## 重新审视单词迭代器

在第 7 章中，我们使用了函数 `find_word()`：

```c
char *find_word(char *x)
{
while (*x && !isalpha(*x))
x++;
return x;
}
```

来查找单词（或者说我们定义为单词的内容）中的第一个字符，并且我们使用了函数 `skip_word()`：

```c
char *skip_word(char *x)
{
while (*x && isalpha(*x))
x++;
return x;
}
```

来移动到单词后的第一个字符。我们将这两个函数结合起来，得到了一个迭代器，它可以识别字符串中单词出现的位置，但该迭代器并未提供实际的单词。我们需要将迭代器与对 `skip_word()` 的调用结合起来才能获取单词。现在我们有了可以表示子字符串的字符串表示形式，就可以更新迭代器来获取实际的单词了。

返回我们找到的单词很简单。我们可以从迭代器函数返回一个 `substr`。我们之前将找到的单词本身用作迭代器，从上一个单词的末尾开始搜索下一个单词，现在我们可以再次这样做。然而，为了尝试不同的方法，这次我将添加一个显式的迭代器对象。在循环遍历单词之前，我们初始化一个迭代器对象，然后反复调用同一个迭代器上的函数来获取下一个单词，直到字符串中的单词被遍历完毕。我们仍然会从上一个单词的末尾（对于第一个单词，则从字符串开头）开始搜索下一个单词，但通过显式的迭代器，我们将返回的令牌（token）的职责与迭代的职责分离开来。这也为我们提供了一个保存完整字符串信息的地方，这样我们就能在移出缓冲区之前停止迭代。我们从迭代器返回的单词仅包含该单词的子字符串，因此无论如何我们都需要额外的信息来进行迭代。

迭代器对象不必很复杂。我们正在 `substr` 中搜索第一个/下一个出现位置，因此一种自然的表示形式就是简单的 `substr`。然而，我们将为迭代器定义一个单独的类型，以使此类对象的意图更加清晰。

```c
typedef substr substr_iter;
```

迭代器函数应接收一个迭代器对象，找到下一个出现位置，将其返回，并更新迭代器，以便为下一次调用做好准备。因为我们必须更新迭代器，所以我们通过引用传递它，即作为指针传递。为了指示没有更多单词可以迭代，我们必须返回一个可以识别为此含义的特殊对象，而我们很有远见地定义了这样一个对象。如果我们返回 `NULL_SUBSTR`（一个 `begin` 为 `NULL` 指针的 `substr`），那么就表示没有更多单词了。

单词迭代器如下所示：

```c
substr next_word(substr_iter *iter)
{
char *begin = find_word(iter->begin);
if (*begin == '\0') {
// 没有更多单词
return NULL_SUBSTR;
}
char *end = skip_word(begin);
iter->begin = end;
return SUBSTR(begin, end);
}
```

迭代器包含我们应该搜索的区间，因此我们从 `iter->begin` 开始，使用 `find_word()` 搜索单词的开头。如果没有找到单词，那么我们应该停止迭代，因此返回 `NULL_SUBSTR`。否则，我们找到单词的结束位置；搜索从识别出的单词开头开始，并将找到的内容作为 `substr` 返回。

你可以像这样使用迭代器（你可以从 `substr.h` 头文件中获取相关函数）：

```c
#include 
#include "substr.h"
int main(void)
{
char const *x = "\tfoo    bar123baz\nqux321";
substr_iter iter = as_substr((char *)x);
for (substr word = next_word(&iter);
!null_substr(word);
word = next_word(&iter)) {
print_substr(word); printf("\n");
}
return 0;
}
```

它将打印

```
foo
bar
baz
qux
```

我们首先将迭代器设置为整个字符串，然后反复调用 `next_word(&iter)`（通过引用传递），直到看到空子字符串。

我们也可以重写第 7 章中用于复制单词的函数，改用单词迭代器。然后，我们需要将其与上一节中的 `copy_substr()` 函数结合使用。我们可以遍历一个字符串并获取所有单词，然后将它们复制到目标字符串中。复制函数会返回一个 `substr`，其中包含我们已复制到的字符串的剩余部分，因此我们可以反复向其复制。如果我们正确实现了 `copy_substr()`（我认为我们已经做到了），那么在使用它时，我们无需担心缓冲区溢出之类的问题。我们可以持续向输出字符串写入，即使它已经被完全填满，因为 `copy_substr()` 不会写入超出其输入边界的部分，而在那种情况下，输入将是一个空字符串。我们不需要检查已经写入了多少；只要从迭代器中获取到单词，我们就可以持续写入。

我们需要在输出中用空格分隔单词。使用一个可用的 `copy_substr()` 也能轻松处理这一点。如果我们有一个分隔符 `substr`，我们可以安全地将其写入输出字符串中，放在单词之间。但第一个或最后一个单词存在特殊情况。如果我们在每个单词后都写入一个分隔符，那么完成时就会多写一个，因为最后一个单词后面不应该写分隔符。我们可以在循环结束后回退一个字符，但必须首先确保我们确实进入了循环；如果从未写入任何单词，我们就不想删除字符。类似地，如果我们在每个单词前都写入一个分隔符，那么第一个单词前就会多写一个。一个简单的解决方案是在过程中更改分隔符。我们从空字符串开始，可以安全地将其写在第一个单词之前，然后在第一个单词之后，将其改为空格。该解决方案如下所示：

```c
substr copy_words(substr to, substr from)
{
// 记住起始位置
char *begin = to.begin;
// sep 用于在单词之间放置空格，
// 但不在第一个单词之前放置
substr sep = as_substr("");
// 空字符串 substr_iter iter = from;
for (substr word = next_word(&iter);
!null_substr(word);
word = next_word(&iter)) {
to = copy_substr(to, sep);
to = copy_substr(to, word);
// 第一次迭代后，sep 应始终为空格
sep = as_substr(" ");
}
return SUBSTR(begin, to.begin);
}
```

# 子字符串操作与迭代器

在函数开头，我们记住了输出字符串的起始位置。我们希望返回包含所有单词的字符串，但函数中的 `to` 每次写入时都会移动。当迭代器处理完毕时，`to.begin` 指向单词之后的第一个字符，因此我们希望返回从原始起始位置到该位置的子字符串。

如果你想要一个压缩版本，可以像上一章那样，将同一个字符串同时作为输入和输出调用 `copy_words()`。

```c
substr compact_words(substr s)
{
return copy_words(s, s);
}
```

在复制单词时，我们不会修改任何稍后需要读取的输入部分，因此这是安全的。

其他迭代器的实现也同样简单。我们不再重复编写查找整数的迭代器代码，而是尝试一些新东西。比如，一个查找字符串所有出现位置的迭代器如何？

我们可以像这样在一个字符串中搜索另一个字符串的首次出现：

```c
substr find_occurrence(substr x, substr y)
{
int n = substr_len(x);
int m = substr_len(y);
if (m > n) return NULL_SUBSTR;
char *s = x.begin, *end = x.end - m;
for (; s < end; s++) {
if (strncmp(s, y.begin, m) == 0) {
return SUBSTR(s, s + m);
}
}
return NULL_SUBSTR;
}
```

该函数在字符串 `x` 中搜索 `y` 的出现。首先，我们获取字符串的长度，`n` 对应 `x`，`m` 对应 `y`。如果搜索的字符串比被搜索的字符串长，则不可能找到匹配，因此我们返回空子字符串来表示这一点。否则，地址 `x.end - m` 不会比 `x.begin` 更靠左，因此我们可以指向那里，并且这是可能匹配的最后一个位置——在该位置右侧，`y` 太长而无法匹配。

从这里开始，我们逐个位置进行比较，将 `s` 指向的字符串与 `y` 中的子字符串进行比较。我们使用标准库的 `strncmp()` 函数。它逐字符比较字符串，但最多只比较 `m` 个字符，因此不会超出较短字符串的边界。这不是搜索字符串的最快方法，但对于我们这里的目的来说已经足够快了，关于更好的方法，我会推荐你参考关于字符串算法的书籍。

如果找到匹配，那么 `s` 指向匹配的开始位置，并且我们知道匹配长度为 `m` 个字符，因此我们返回 `SUBSTR(s, s + m)`。如果在循环中没有找到匹配，则返回空子字符串来表示这一点。

## 迭代所有出现位置

对于迭代器，我们必须首先搜索一个出现。如果找到，我们应该更新迭代器。这里，我们有两种选择：迭代所有出现，或仅迭代不重叠的出现。如果我们想找到所有出现，应该将迭代器移动到刚找到的出现之后一个位置。如果我们只想要不重叠的出现，应该将迭代器移动到刚找到的出现的末尾。我们可以将此选择作为迭代器的一个选项。

```c
substr next_occurrence(substr_iter *iter,
substr s,
int overlaps)
{
substr occ = find_occurrence(*iter, s);
if (!null_substr(occ)) {
iter->begin = overlaps ? occ.begin + 1 : occ.end;
}
return occ;
}
```

在下面的示例程序中，第一次搜索（不包括重叠匹配）将报告索引 0 和 4 处的匹配，但包含重叠匹配的搜索还将包括索引 2 和 6 处的匹配。

```c
#include 
#include "substr.h"
int main(void)
{
substr x = as_substr("xaxaxaxaxaxa");
substr y = as_substr("xaxa");
substr_iter iter = x;
printf("在 %s 中搜索 %s\n", y.begin, x.begin);
for (substr occ = next_occurrence(&iter, y, 0);
!null_substr(occ);
occ = next_occurrence(&iter, y, 0)) {
printf("在索引 %d 处找到出现\n",
(int)(occ.begin - x.begin));
}
iter = x;
printf("在 %s 中搜索 %s\n", y.begin, x.begin);
for (substr occ = next_occurrence(&iter, y, 1);
!null_substr(occ);
occ = next_occurrence(&iter, y, 1)) {
printf("在索引 %d 处找到出现\n",
(int)(occ.begin - x.begin));
}
return 0;
}
```

迭代器返回的出现本身作为子字符串并不有趣。我们知道自己在搜索什么，如果得到任何非空子字符串，我们就会得到那个字符串。但我们可以使用 `substr` 对象中的指针来识别匹配发生的位置。

## 替换字符串

在本章的最后，我们将探讨另一种操作以及两个相关函数，它们将揭示当前字符串表示方式存在的问题，并作为下一章（我们将从堆中分配内存）的铺垫。我们将研究如何将一个子字符串替换为另一个，并将删除和插入子字符串视为该操作的特殊情况。

假设我们有一个字符串 `z`，其中包含一个子字符串 `x`（我们要求调用者确保 `x` 包含在 `z` 中），并且我们想用另一个字符串 `y` 替换 `x`，那么一种简单的情况是，我们可以将结果写入另一个字符串 `out`。这本质上就是复制子字符串。首先，我们将 `z` 中位于 `x` 之前的部分复制到 `out` 中，然后复制 `y`，最后复制 `z` 中位于 `x` 之后的部分。我们可以返回我们写入的 `out` 的子字符串。参见图 8-3。

![../images/500158_1_En_8_Chapter/500158_1_En_8_Fig3_HTML.png](img/500158_1_En_8_Fig3_HTML.png)

图 8-3 将一个子字符串替换为另一个

为了使此操作生效，我们还需要确保 `y` 不包含在我们复制 `y` 之前所写入的 `out` 的那部分中。这也是我们留给调用者来确保的事情。如果我们使用 `copy_substr()` 完成所有复制，则无需担心写入超出 `out` 的边界。在此实现中

```c
substr replace_substr(substr out,
substr z, substr x,
substr y)
{
substr tmp = out;
tmp = copy_substr(tmp, SUBSTR(z.begin, x.begin));
tmp = copy_substr(tmp, y);
tmp = copy_substr(tmp, SUBSTR(x.end, z.end));
return SUBSTR(out.begin, tmp.begin);
}
```

我们使用一个临时的 `substr` 变量 `tmp` 进行复制。它初始化为完整的 `out` 字符串，并且由于我们将每次复制的结果赋值给它，它的 `begin` 指针会随着每次复制而前移。在复制完 `z` 的最后一部分后，它的 `begin` 指向我们复制的最后一个字符之后的首个字符，因此它应该成为我们返回的 `substr` 的结尾。

![../images/500158_1_En_8_Chapter/500158_1_En_8_Fig4_HTML.png](img/500158_1_En_8_Fig4_HTML.png)

图 8-4 能够处理原地替换的替换操作

如果你用 `z` 等于 `out`（或者 `z` 仅包含在 `out` 的前半部分）来调用此函数，函数可能会失败。如果替换字符串 `y` 比 `x` 长，我们在复制 `z` 的最后部分之前就会覆盖它。我们可以通过在复制 `y` 之前先复制 `z` 中位于 `x` 右侧的部分来解决这个问题。这只需要进行一点计算来确定该字符串应被复制到的索引位置。我们可以计算出如果未移除 `x`，它在 `out` 中的偏移量；该偏移量是从 `z` 开头到 `x` 的距离，即 `x.begin - z.begin`。这就是 `y` 将被插入的位置。在此基础上，我们必须加上 `y` 的长度，才能得到 `z` 剩余部分应被复制到的位置。如果 `y` 太长，盲目地加上长度可能会得到一个超出 `out` 范围的指针，因此我们必须使用该索引与 `out` 结尾两者中的最小值。参见图 8-4 了解偏移量的位置。

# 字符串替换、删除与插入

在代码中，我们可以为要复制的三个子字符串创建子字符串：`z` 中到 `x` 为止的部分、`z` 中 `x` 之后的部分以及 `y`（我们已经有了）。使用我们刚才进行的计算，我们可以类似地计算出这三个字符串的目标位置。之后，我们进行复制，记得在移动完 `z` 的最后部分之后再复制 `y`。我们不需要记住 `substr_copy()` 调用返回的子字符串，除了在移动 `z` 的最后一个子字符串时得到的 `begin` 指针。我们需要它作为返回值，该返回值仍应使用此指针作为其 `end` 值。

```c
substr replace_substr(substr out,
substr z, substr x,
substr y)
{
substr z_before   = SUBSTR(z.begin, x.begin);
substr z_after    = SUBSTR(x.end, z.end);
size_t ylen       = substr_len(y);
size_t outlen     = substr_len(out);
size_t x_beg_idx  = x.begin - z.begin;
size_t y_end_idx  = MIN(x_beg_idx + ylen, outlen);
substr out_before = SUBSTR(out.begin, out.begin + x_beg_idx);
substr out_after  = SUBSTR(out.begin + y_end_idx, out.end);
substr out_y      = SUBSTR(out.begin + x_beg_idx,
out.begin + y_end_idx);
copy_substr(out_before, z_before);
char *ret_end = copy_substr(out_after, z_after).begin;
copy_substr(out_y, y);
return SUBSTR(out.begin, ret_end);
}
```

## 原地替换

如果你确定*正在*进行原地替换，而不仅仅是允许这种情况，你可以稍微简化代码。你不需要复制 `z` 的第一部分——它已经在它应该在的位置了——并且你可以避免计算某些偏移量，因为你已经从 `x` 中获得了指向它们的指针。不过，你节省的工作量并不多。

```c
substr replace_substr_inplace(substr z, substr x,
substr y)
{
size_t zlen = substr_len(z);
size_t ylen = substr_len(y);
size_t x_beg_idx = x.begin - z.begin;
size_t y_end_idx = MIN(x_beg_idx + ylen, zlen);
char *y_end = z.begin + y_end_idx;
substr in_after  = SUBSTR(x.end, z.end);
substr out_after = SUBSTR(y_end, z.end);
substr out_y     = SUBSTR(x.begin, y_end);
char *ret_end = copy_substr(out_after, in_after).begin;
copy_substr(out_y, y);
return SUBSTR(z.begin, ret_end);
}
```

## 字符串删除

如果你能替换一个字符串，那么你也能删除它。你可以用一个空字符串来替换它：

```c
substr delete_substr(substr out, substr x, substr y)
{
return replace_substr(out, x, y, as_substr(""));
}
substr delete_substr_inplace(substr x, substr y)
{
return replace_substr_inplace(x, y, as_substr(""));
}
```

同样，这里将由调用者确保字符串 `y` 包含在 `x` 中。

## 字符串插入

你也可以插入字符串。这里，我们需要一个指向原始字符串的索引，并且我们将要求调用者确保它是一个有效的索引。我们可以在代码中使用 `assert()` 来断言，但该断言仅在代码使用断言标志编译时才会被测试，如果条件不满足，程序会崩溃，因此它不会改变与调用者的约定。

通常，字符串的有效索引必须在零和字符串长度之间（不包括后者）。那里是有效字符所在的位置。然而，当我们插入时，我们可能想要追加到字符串末尾，因此我们也应该允许索引指向字符串末尾之后的一个位置。

```c
substr insert_substr(substr out, substr x, size_t index, substr y)
{
assert(index <= substr_len(x));
char *p = x.begin + index;
return replace_substr(out, x, SUBSTR(p, p), y);
}
```

对于原地版本，让索引指向字符串末尾之后是没有意义的（但为了保持一致性，我们可以允许它指向末尾之后的一个位置）。字符串不会被添加，因为它必须超出我们插入的字符串的边界，而在我们当前的框架下无法做到这一点。

```c
substr insert_substr_inplace(substr x, size_t index, substr y)
{
assert(index <= substr_len(x));
char *p = x.begin + index;
return replace_substr_inplace(x, SUBSTR(p, p), y);
}
```

## 总结与限制

我们的修改函数有一个通用模式：当我们使结果字符串变短时——删除一个字符串或用更短的字符串替换——我们会得到想要的结果。如果我们使字符串变长，那么如果写入更大的缓冲区，我们可能会得到完整的结果，否则，在复制时，右侧溢出的字符将会丢失。

我们必须以这种方式实现这些函数，因为我们受限于它们作为输入接收的缓冲区。我们无法在函数内部创建更大的缓冲区来容纳结果，因为这样分配的内存会进入栈，一旦函数返回就会被释放。要突破这个限制，我们必须在`堆`上分配内存，这正是下一章的主题。