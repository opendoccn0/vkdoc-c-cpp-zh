# 2. 精确搜索的经典算法

我们通过研究精确搜索的经典算法来开启本书，即在字符串中查找模式字符串精确匹配的位置。这个问题非常基础，以至于在计算机发展的早期就受到了广泛关注，到目前为止，已经有数十种甚至数百种方法。在本章中，我们将看到一些经典算法。

回想一下，每当我们有一个算法需要循环遍历应被报告的结果时，我们都会使用迭代器。所有迭代器都必须被初始化，并且当不再需要迭代器时，必须释放它们所持有的资源。当我们循环时，我们有一个函数，当有内容要报告时返回 true，当循环结束时返回 false。迭代器报告的值被放入一个结构中，我们将其传递给迭代到下一个要报告值的函数。对于本章中的算法，我们使用要搜索的字符串、要搜索的模式以及两个字符串的长度来初始化迭代器。遍历模式的所有出现位置遵循以下结构：

```
struct iterator iter;
struct match match;
iter_init(iter, x, strlen(x), p, strlen(p));
while (next_func(&iter, &match)) {
// 处理出现位置
}
iter_dealloc(&iter);
```

当我们报告一个出现位置时，我们会得到匹配的位置，因此迭代器用于报告的结构如下：

```
struct match {
uint32_t pos;
};
```

## 朴素算法

最直观的精确搜索方法是在字符串 *x* 中迭代移动，使用索引 *j* 在概念上让模式串 *p* 沿着 *x* 滑动，并在每个索引位置用另一个索引 *i* 开始将模式串与字符串进行匹配（见图 2-1）。该算法包含两个循环：外层循环遍历 *x* 的索引 *j*，内层循环遍历 *p* 的索引 *i*，沿途比较 *x*[*i* `+` *j*] 与 *p*[*i*]。我们运行内层循环直到发现不匹配或到达模式串末尾。若发现不匹配，则将 *p* 向前移动一位并重新尝试匹配；若到达模式串末尾，则在位置 *j* 报告一次匹配，然后递增索引以便从下一个位置开始匹配。当索引 *j* 大于 *n* − *m* 时，停止外层循环，因为此时已无足够空间进行不会超出 *x* 末尾的匹配。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig1_HTML.png](img/490521_1_En_2_Fig1_HTML.png)

*图 2-1 使用朴素方法进行精确搜索*

当发现不匹配时，我们终止对 *x*[*i* `+` *j*] 和 *p*[*i*] 的比较。因此，在最佳情况下（即 *p* 的第一个字符从未与 *x* 中的字符匹配），算法运行时间为 *O*(*n*)，其中 *n* 是 *x* 的长度。在最坏情况下，我们在每个位置都匹配到 *p* 的末尾，此时运行时间为 *O*(*nm*)，其中 *m* 是 *p* 的长度。

使用迭代器实现该算法时，迭代器需要记住待搜索的字符串和待搜索的模式串——这样我们就不必在每次递增迭代器时都传递这些参数，从而避免因使用错误字符串而引入潜在错误——同时我们还需记录已搜索到字符串中的位置。

```
struct naive_match_iter {
const uint8_t *x; uint32_t n;
const uint8_t *p; uint32_t m;
uint32_t current_index;
};
```

初始化迭代器时，我们记录两个字符串并将当前索引设为零——在开始迭代之前，我们位于字符串的起始位置。

```
void init_naive_match_iter(
struct naive_match_iter *iter,
const uint8_t *x, uint32_t n,
const uint8_t *p, uint32_t m
) {
iter->x = x; iter->n = n;
iter->p = p; iter->m = m;
iter->current_index = 0;
iter->current_index = 0;
}
```

递增迭代器时，我们遵循前述算法，但外层循环从迭代器中保存的索引开始。我们在此索引处开始外层循环搜索，并在每个新索引处尝试用内层循环匹配模式串。如果发现不匹配的字符，则跳出内层循环；如果内层循环到达末尾，则表示匹配成功并报告结果。在返回之前，我们设置迭代器索引并将匹配位置存储在 `match` 结构中。

```
bool next_naive_match(
struct naive_match_iter *iter,
struct match *match
) {
uint32_t n = iter->n, m = iter->m;
const uint8_t *x = iter->x;
const uint8_t *p = iter->p;
if (m > n) return false;
if (m == 0) return false;
for (uint32_t j = iter->current_index; j < n - m + 1; ++j) {
uint32_t i;
for (i = 0; i < m; ++i) {
if (x[i + j] != p[i]) break;
}
if (i == m) {
iter->current_index = j + 1;
match->pos = j;
return true;
}
}
return false;
}
```

以下代码：

```
if (m > n)  return false;
if (m == 0) return false;
```

确保模式串有可能匹配且不为空。我们也可以在初始化迭代器时进行这些检查，但由于无法在初始化时报告匹配不可能的情况，因此将这些检查放在“next”函数中。

初始化迭代器时我们并未分配任何资源，因此释放时也无需执行任何操作。不过我们仍然需要释放函数，以便在使用迭代器时始终遵循相同的设计模式。这样，如果将来需要在迭代器中释放某些资源，所有使用该迭代器的代码（应该）都已添加了相应的处理。

```
void dealloc_naive_match_iter(
struct naive_match_iter *iter
) {
// 此处无需执行任何操作...
}
```

## 边界数组与边界搜索

可以在最佳和最坏情况下都实现 *O*(*n* `+` *m*) 的运行时间，目前已有多种算法可实现这一目标。我们将在后续章节中介绍几种。第一种算法基于所谓的字符串*边界*。

### 边界与边界数组

字符串的边界是指既是该字符串前缀又是其后缀的任意子串；参见图 2-2。例如，字符串 *x* `=` *ababa* 的边界有 *aba*、*a* 以及空字符串。每个字符串至少有一个边界——即空字符串。通过暴力方法可以列出所有边界。对于 *x* 中的每个索引 *i*，测试子串 *x*[`0,` *i*] 是否与字符串 *x*[*n* − *i*, *n*] 匹配。这种方法每次比较的时间复杂度为 *O*(*n*)，并且我们需要对所有可能的边界进行此操作，这意味着最终运行时间为 *O*(*n*²)。正如我们将看到的，可以在线性时间内计算出最长边界。我们的计算方式表明，有时“少即是多”；我们将计算比最长后缀长度更多的信息。我们将要计算的是*边界数组*。该数组对于每个索引 *i*，存储字符串 *x*[0, *i*] 的最长边界的长度。考虑 *x* = *ababa*。对于索引 0，我们有字符串 *a*，其边界为 *a*，因此边界数组的第一个元素是 1。字符串 *ab* 只有平凡的非空边界，因此边界数组值为 0。下一个字符串是 *aba*，边界为 *a*，因此我们再次得到 1。现在 *abab* 的边界为 *ab*，因此边界数组存储 2。完整字符串 *x* = *ababa* 的边界为 *aba*，因此其边界数组看起来像 `ba = [1, 0, 1, 2, 3]`。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig2_HTML.png](img/490521_1_En_2_Fig2_HTML.png)

*图 2-2 一个具有三个边界的字符串*

关于边界和边界数组，我们可以得出以下观察结果：*x*[0, *i*] 的最长边界要么是空字符串，要么是 *x*[0, *i* − 1] 的某个边界的扩展。如果 *x*[*i*] 处的字母是 *a*，那么 *x*[0, *i*] 的边界是某个字符串 *y* 后跟 *a*。字符串 *y* 必须同时出现在 *x*[0, *i* − 1] 的开头和结尾（参见图 2-3），因此它是 *x*[0, *i* − 1] 的一个边界。*x*[0, *i*] 的最长边界是 *x*[0, *i* − 1] 的最长边界中后跟 *a* 的那个（如果字符串 *x* 以 *a* 开头，则可能是空边界），或者如果不存在可以用 *a* 扩展的边界，则为空边界。

另一个观察结果是，如果一个字符串有两个边界，那么较短的边界是较长边界的一个边界；参见图 2-4。

结合这两个观察结果，我们得到了一种计算边界数组的方法。第一个字符串只有空边界作为其唯一边界，之后，我们可以利用直到 `i` − 1 的边界数组来计算 `x[0, i]` 的最长边界长度。我们首先测试是否可以用 `x[i]` 扩展最长边界，如果可以，则 `ba[i] = ba[i − 1] + 1`。否则，我们查看第二长的边界，它必须是 `x[0, ba[i − 1]]` 的最长边界。如果此边界后的字符是 `x[i]`，则 `ba[i] = ba[ba[i − 1]] + 1`。我们继续这种方式，直到找到一个可以扩展的边界（参见图 2-5）。如果到达空边界，则有一个特殊情况——要么我们可以扩展空边界，因为 `x[0] = x[i]`，此时 `ba[i] = 1`；要么我们无法扩展边界，因为 `x[0] ≠ x[i]`，此时 `ba[i] = 0`。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig5_HTML.png](img/490521_1_En_2_Fig5_HTML.png)

图 2-5

寻找可以用字母 a 扩展的最长边界

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig4_HTML.png](img/490521_1_En_2_Fig4_HTML.png)

图 2-4

较短的边界总是较长边界的边界

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig3_HTML.png](img/490521_1_En_2_Fig3_HTML.png)

图 2-3

扩展一个边界

边界数组构造算法的一种实现如下所示：

```
ba[0] = 0;
for (uint32_t i = 1; i < m; i++) {
    uint32_t b = ba[i - 1];
    while (b > 0 && x[i] != x[b])
        b = ba[b - 1];
    ba[i] = (x[i] == x[b]) ? b + 1 : 0;
}
```

对于长度为 `m` 的字符串 `x`，运行时间为 `m`。很容易看出外层循环只运行了 `m` 次迭代，但可能不太容易看出内层循环的总迭代次数被限制在 `m` 次以内。但请注意，在外层循环中，每次迭代我们最多将 `b` 增加 1。我们可以在内层循环的最后一条语句中将 `b` + 1 赋值给 `ba[i]`，然后在下次迭代的第一行获取该值，但在其他任何地方我们都不会增加值。在内层循环中，我们总是减小 `b`——当我们得到 `b` − 1 的边界时，我们总是得到一个比 `b` 小的值。我们不允许 `b` 在内层循环中降到零以下，因此该循环的总迭代次数受限于外层循环增加 `b` 的次数。每次迭代最多增加 1，因此 `b` 最多减少 `m` 次，所以内层循环的总迭代次数被限制在 `O(m)` 以内。

## 使用边界进行精确搜索

我们构建边界数组的目的是进行精确搜索，那么这个数组如何帮助我们呢？想象一下，我们构建一个字符串，由搜索的模式 `p` 开头，后跟被搜索的字符串 `x`，两者之间用一个哨兵字符（`$`）分隔，该字符不会出现在这两个字符串的其他位置，即 `y = p$x`。哨兵确保所有边界的长度都小于 `p` 的长度 `m`，并且只要出现长度为 `m` 的边界，就必然存在一个 `p` 的出现（见图 2-6）。图中，索引指向的是 `p$x` 字符串，而非 `x`，但你可以通过减去 `m` + 1 来重新映射。匹配的起始索引是 `i` − `m` + 1，而不是更自然的 `i` − `m`，因为索引 `i` 位于匹配的末尾，而不是其后一个位置。

我们可以在线性时间内构造字符串 `p$x`，并在线性时间 `O(m + n)` 内计算边界数组，同时报告匹配出现的位置。不过，你不需要创建这个拼接后的字符串。你可以为 `p` 构建边界数组，然后在计算 `x` 的边界数组时使用它。你可以假想 `p` 被前置到了 `x` 前面。这样做时，`p` 和 `x` 之间的哨兵就是 C 字符串 `p` 中的空终止哨兵。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig6_HTML.png](img/490521_1_En_2_Fig6_HTML.png)

图 2-6

使用边界数组进行搜索

一个使用此算法搜索字符串的迭代器必须包含 `p` 的边界数组、我们在 `x` 中已到达的索引，以及来自边界数组构建算法的 `b` 变量。

```
struct border_match_iter {
const uint8_t *x; uint32_t n;
const uint8_t *p; uint32_t m;
uint32_t *border_array;
uint32_t i; uint32_t b;
};
```

初始化迭代器时，我们将其索引设置为零。毕竟，这是我们开始在 `x` 中搜索的位置。我们还将迭代器的 `b` 变量设置为零。我们假想搜索是在一个哨兵之后开始的，因此 `x` 起始索引处的最长边界长度为零。然后我们分配并计算边界数组。

```
void init_border_match_iter(
struct border_match_iter *iter,
const uint8_t *x, uint32_t n,
const uint8_t *p, uint32_t m
) {
iter->x = x; iter->n = n;
iter->p = p; iter->m = m;
iter->i = iter->b = 0;
uint32_t *ba = malloc(m * sizeof(uint32_t));
compute_border_array(p, m, ba);
iter->border_array = ba;
}
```

由于我们在初始化迭代器时分配了边界数组，因此在释放它时需要再次释放该数组。

```
void dealloc_border_match_iter(
struct border_match_iter *iter
) {
free(iter->border_array);
}
```

我实现的下一个迭代器的递增函数中，有三分之一的工作是为迭代器中的变量设置别名，这样我就不必分别为变量 `b` 和 `m` 编写 `iter->b` 和 `iter->m`。除此之外，还有检查是否可能存在匹配的测试，我们在上一节中也看到过，然后又是边界数组构建算法，只不过我们从不更新数组，而是在得到长度为 `m` 的边界时进行报告。

```
bool next_border_match(
struct border_match_iter *iter,
struct match *match
) {
const uint8_t *x = iter->x;
const uint8_t *p = iter->p;
uint32_t *ba = iter->border_array;
uint32_t b = iter->b;
uint32_t m = iter->m;
uint32_t n = iter->n;
if (m > n) return false;
if (m == 0) return false;
for (uint32_t i = iter->i; i < n; ++i) {
while (b > 0 && x[i] != p[b])
b = ba[b - 1];
b = (x[i] == p[b]) ? b + 1 : 0;
if (b == m) {
iter->i = i + 1;
iter->b = b;
match->pos = i - m + 1;
return true;
}
}
return false;
}
```

当我们报告一个出现时，我们自然会在报告结构中设置匹配的位置，并记住边界和索引位置。

## Knuth-Morris-Pratt 算法

# KMP算法概述

Knuth-Morris-Pratt (KMP) 算法也使用边界来实现最佳和最坏情况下的运行时间 *O*(*n* + *m*)，但它使用边界的方式略有不同。然而，在介绍该算法之前，我想让你相信，我们可以从概念上以两种不同的方式在 `x` 中移动模式 `p`；见图 2-7。

我们可以让 `j` 作为 `x` 中的一个索引，并假想 `p` 从那里开始。当我们测试 `p` 是否在那里匹配时，我们使用一个指向 `p` 的指针 `i`，并随着 `i` 的增加，将 `x`[`j` + `i`] 与 `p`[`i`] 进行比较。要将 `p` 移动到 `x` 中的另一个位置，我们改变 `j`，例如，要将 `p` 向右滑动一个位置，我们将 `j` 增加 1。

或者，我们可以假想 `p` 对齐在位置 `j` − `i`，其中 `j` 是 `x` 中的某个索引，`i` 是 `p` 中的某个索引。如果我们改变 `i`，我们就移动了 `j` − `i`，从而移动了 `p`。例如，如果我们想将 `p` 向右移动一步，我们可以将 `i` 减 1。要理解 KMP 算法的工作原理，用第二种方式思考移动 `p` 是很有用的。在匹配字符时，我们会递增 `j` 和 `i` 索引，但当出现不匹配时，我们通过递减 `i` 来移动 `p`。

## 算法思想

KMP 算法的思想是，像在朴素算法中那样沿着 `x` 移动 `p`，但在出现不匹配时移动得更快一些。我们使用索引 `j` 指向 `x`，使用索引 `i` 指向 `p`。当我们扫描 `x` 时，我们将 `x`[`j`] 与 `p`[`i`] 进行匹配，并且模式在索引 `j` − `i` 处与 `x` 对齐。我们可以通过修改 `i` 或 `j` 来移动 `p` 的位置。

考虑算法中的这样一个位置：我们已经将 `p`[0, `i`] 与 `x`[`j` − `i`, `j`] 匹配，但遇到了不匹配。在朴素算法中，我们会将 `p` 向右移动一步，然后从该位置开始重新匹配 `p`。我们会将 `i` 设置为零，以便从 `p` 的开头开始匹配，并将 `j` 递减为 `j` − `i` + 1，以便在匹配 `p` 的新位置进行匹配。使用 KMP 算法，我们将跳过那些我们知道 `p` 不可能匹配的位置，并且我们使用边界来实现这一点。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig7_HTML.png](img/490521_1_En_2_Fig7_HTML.png)

图 2-7：从概念上看待匹配的两种方式

## 边界的应用

如果我们已经将 `p` 匹配到索引 `i`，然后遇到了不匹配，我们知道唯一可能找到匹配的下一个位置是这样一个位置：我们将 `p`[0, `i` − 1] 的一个边界与我们已经匹配的字符串 `x`[`j` − `i`, `j` − 1] 的一个后缀对齐；见图 2-8。它必须是 `p`[0, `i` − 1] 的边界，而不是 `p`[0, `i`] 的边界，尽管从图中看后者可能是一个更好的选择。然而，我们知道 `p`[0, `i`] 在最后一个索引处不匹配，因此我们需要模式直到索引 `i` − 1 的一个边界。

当我们移动 `p` 时，必须小心不要将其滑过可能的匹配位置，但如果我们选择 `p`[0, `i` − 1] 的最长边界，那么这种情况就不会发生。对齐最长边界会将模式移动最短的距离，使得一个边界与 `x`[`j` − `i`, `j` − 1] 的一个后缀匹配。当我们在索引 `i` 处遇到不匹配时，我们通过将 `i` 减小到 `ba`[`i` − 1] 来将 `p` 移动到下一个可能的匹配位置。关于这个想法的可视化，请参见图 2-9。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig8_HTML.png](img/490521_1_En_2_Fig8_HTML.png)

图 2-8：边界与 KMP 算法背后的观察

## 受限边界数组

当我们移动 `p` 以将某个边界与已匹配的字符串对齐时，该边界后的字符仍有可能与 `x`[`j`] 不匹配。要选择一个能确保下一个字符匹配的边界并不简单，但我们可以轻松避免在与之前完全相同的字符上失配。我们需要修改边界数组，使其不包含那些下一个字符与边界后字符相同的边界。我们将这种移除了边界 `p`[0, `ba`[`i`]] 和 `p`[`i` − `ba`[`i`], `i`]（其中 `p`[`ba`[`i`] + 1] = `p`[`i` + 1]）的边界数组称为**受限边界数组**。

我们可以通过从左到右扫描边界数组，并在字符匹配时跳过该边界来计算这个受限数组。被跳过的边界的最长边界，其后的字符不会与我们所跳过的边界后的字符相同。如果相同，我们在处理较长边界时就已经将其跳过了。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig9_HTML.png](img/490521_1_En_2_Fig9_HTML.png)

图 2-9：计算失配时应跳过的距离

计算受限边界数组的核心逻辑如下：

```c
for (uint32_t i = 0; i < m - 1; i++) {
    while (ba[i] > 0 && pattern[ba[i]] == pattern[i + 1])
        ba[i] = ba[ba[i] - 1];
}
```

## 算法实现

KMP 算法的迭代器需要保存边界数组以及索引 `i` 和 `j`。

```c
struct kmp_match_iter {
    const uint8_t *x; uint32_t n;
    const uint8_t *p; uint32_t m;
    uint32_t *ba;
    uint32_t j, i;
};
```

初始化过程包括计算边界数组，并对其进行修改以排除那些后面跟着相同字符的边界。

```c
void init_kmp_match_iter(
    struct kmp_match_iter *iter,
    const uint8_t *x, uint32_t n,
    const uint8_t *p, uint32_t m
) {
    iter->x = x; iter->n = n;
    iter->p = p; iter->m = m;
    iter->j = 0; iter->i = 0;
    uint32_t *ba = malloc(m * sizeof(uint32_t));
    ba[0] = 0;
    computed_restricted_border_array(p, m, ba);
    iter->ba = ba;
}
```

基础边界数组和受限边界数组的计算函数：

```c
void compute_border_array(
    const uint8_t *x,
    uint32_t m,
    uint32_t *ba
) {
    ba[0] = 0;
    for (uint32_t i = 1; i < m; i++) {
        uint32_t b = ba[i - 1];
        while (b > 0 && x[i] != x[b])
            b = ba[b - 1];
        ba[i] = (x[i] == x[b]) ? b + 1 : 0;
    }
}
void computed_restricted_border_array(
    const uint8_t *x,
    uint32_t m,
    uint32_t *ba
) {
    compute_border_array(x, m, ba);
    for (uint32_t i = 0; i < m - 1; i++) {
        while (ba[i] > 0 && x[ba[i]] == x[i + 1])
            ba[i] = ba[ba[i] - 1];
    }
}
```

由于我们为边界数组分配了内存，因此必须在释放函数中将其释放。

```c
void dealloc_kmp_match_iter(
    struct kmp_match_iter *iter
) {
    free(iter->ba);
}
```

## 匹配流程

下一个函数从迭代器中获取信息。然后，它会持续迭代，直到索引 `j` 到达无法再进行匹配的位置，或者直到我们找到一个需要报告的匹配。我们通过同时递增 `i` 和 `j` 来扫描文本和模式，只要字符匹配就继续；如果 `i` 达到 `m`，我们就知道找到了一个匹配。为了将 `p` 移动到下一个位置，如果 `i` 为零，则 `j` 增加 1（这样我们需要从 `p` 的开头开始匹配）；如果 `i` 不为零，则使用边界数组减小 `i`。如果有匹配需要报告，我们用当前的循环状态更新迭代器，并返回匹配发生的位置 `j` − `m`。

我们使用布尔值来表示是否找到匹配，是因为无论是否找到匹配，都需要更新索引。我选择这种方案是为了避免重复代码，但你也可以将更新代码写两次。

要证明该算法在线性时间内运行，我们需要两个观察。首先，索引 *j* 永远不会减小，这将其步数上限限制为 *n*。这个变量并非每次迭代都会增加，但当 *j* 不增加时，*i* 会减小。当 *i* 减小时，我们通过增加 *j* − *i*（即 *p* 的起始位置在 *x* 下的位置）来将 *p* 向右移动。我们从不向左移动 *p*，因此 *p* 向前移动的步数也受 *n* 限制。所以，在每次迭代中，我们要么增加 *j*，要么移动 *p*，而这两种操作都受限于 *n* 步。这意味着 KMP 算法具有线性上界。

![从右向左匹配](img/490521_1_En_2_Fig10_HTML.png)

图 2-10

从右向左匹配

## 博耶-摩尔-霍斯普尔算法

使用博耶-摩尔-霍斯普尔（BMH）算法，最坏情况下的运行时间又回到了*O*(*nm*)，但现在最佳情况下的运行时间为*O*(*n*/*m* + *m*)，即潜在的亚线性运行时间。实现超线性速度的诀窍在于从右向左匹配模式（见图 2-10），这让我们能够利用*p*当前位置之后的匹配信息。如果在到达*p*的第一个字符之前（即在*x*中到达索引*j*之前）发生失配，我们或许可以跳过*x*[ *j*, *j*+*m*] 的剩余前缀部分而无需检查。

BMH 算法的思路很直接。要形成匹配，至少*p*的最后一个字符 *p*[*m* − 1] 应该与我们要匹配的子串的最后一个字符（即*x*[ *j* + *m* − 1]）相匹配。如果发现失配，我们不会简单地将*j*加一。相反，我们将*p*移动到下一个位置，使得*x*[ *j* + *m* − 1] 在*p*中最靠右的出现位置与之对齐；见图 2-11。我们不能包含最后一个字符，因为如果它匹配，我们将无法移动，因此“最靠右”实际上指的是非最后一个字符的最靠右位置。作为预处理步骤，我们希望构建一个“跳转表”，每当发生失配（或到达*p*的开头）时，该表能将我们移动到与*x*[ *j* + *m* − 1] 匹配的下一个位置。如果这个最后一个字符的最靠右出现位置在*p*中的索引为*k*，那么我们希望将*p*移动 *m* − 1 − *k* 个位置；见图 2-12。

![允许我们在失配后向前跳转的观察](img/490521_1_En_2_Fig11_HTML.png)

图 2-11

允许我们在失配后向前跳转的观察

在构建跳转表时，我们不能包含*p*中的最后一个字符 *p*[*m* − 1]，因为跳转对齐这个字符可能会让我们停留在当前位置。排除它意味着*p*将始终至少向右移动一个位置，也就是说，当用跳转表更新*j*时，它总会增加。构建跳转表时，我们首先将所有条目设置为*m*。如果某个字符不在*p*中，这将使我们能够完全跳过当前的 *j* +*m* −1 位置。然后我们遍历*p*，并将看到字符的位置插入表中。如果一个字符出现多次，表中将保留其最后出现的位置，因为我们是从左到右更新表的。

```c
for (uint32_t k = 0; k < 256; k++) {
    jump_table[k] = m;
}
for (uint32_t k = 0; k < m - 1; k++) {
    jump_table[pattern[k]] = m - k - 1;
}
```

显然，预处理的时间复杂度为*O*(*m*)。

在我们的 BMH 迭代器中，需要存储*p*在*x*中的当前位置*j*，并且需要存储跳转表。

![失配时的跳转长度](img/490521_1_En_2_Fig12_HTML.png)

图 2-12

失配时的跳转长度

```c
struct bmh_match_iter {
    const uint8_t *x; uint32_t n;
    const uint8_t *p; uint32_t m;
    uint32_t jump_table[256];
    uint32_t j;
};
```

初始化迭代器时，我们将*j*设置为*x*中的第一个位置，并为模式计算跳转表。

```c
void init_bmh_match_iter(
    struct bmh_match_iter *iter,
    const uint8_t *x, uint32_t n,
    const uint8_t *p, uint32_t m
) {
    iter->j = 0;
    iter->x = x; iter->n = n;
    iter->p = p; iter->m = m;
    for (uint32_t k = 0; k < 256; k++) {
        iter->jump_table[k] = m;
    }
    for (uint32_t k = 0; k < m - 1; k++) {
        iter->jump_table[p[k]] = m - k - 1;
    }
}
```

跳转表不是在堆上分配的，其大小在编译时已知，因此在释放迭代器时无需释放它。

```c
void dealloc_bmh_match_iter(
    struct bmh_match_iter *iter
) {
    // 无操作
}
```

递增迭代器时，我们从当前*j*开始搜索，但每次迭代不是将索引加一，而是用跳转表中的值来递增它。对于每个*j*位置，我们尝试从最后一个字符开始向第一个字符匹配*p*。如果匹配成功，我们报告匹配位置，并将*j*递增到下一次搜索应开始的位置。

```c
bool next_bmh_match(
    struct bmh_match_iter *iter,
    struct match *match
) {
    // 别名化以使代码更易读...
    const uint8_t *x = iter->x;
    const uint8_t *p = iter->p;
    uint32_t n = iter->n;
    uint32_t m = iter->m;
    uint32_t *jump_table = iter->jump_table;
    if (m > n)  return false;
    if (m == 0) return false;
    for (uint32_t j = iter->j;
         j <= n - m;
         j += jump_table[x[j + m - 1]]) {
        uint32_t i = m - 1;
        while (i > 0 && p[i] == x[j + i]) {
            i--;
        }
        if (i == 0 && p[0] == x[j]) {
            match->pos = j;
            iter->j = j + jump_table[x[j + m - 1]];
            return true;
        }
    }
    return false;
}
```

为了理解最坏情况运行时间为`O(nm)`，考虑一个字符串和一个只包含一个字符的模式：`x = aaa · · · a`，`p = aaa · · · a`。对于这两个字符串，我们永远不会失配，`a`的最靠右出现位置（按我们的做法排除`p`中的最后一个字符）是`m − 2`，因此我们跳转`m − 1 − k`，其中`k = m – 2`，这使我们向右移动一个位置。所以在`x`的每个位置，我们匹配`m`个字符，这给出了`O(nm)`的运行时间。对于最佳情况运行时间，再次考虑`x = aaa · · · a`，但现在模式`p = bbb · · · b`。我们总会在看到的第一个字符处失配，然后需要移动到`p`中`a`的最靠右出现位置。`p`中没有任何`a`，因此我们将`p`完全移动到位置`j + m − 1`之后。这意味着我们只查看每第`m`个字符，因此我们得到运行时间`O(n/m + m)`，其中`m`用于预处理。这两个例子当然很极端，但对于大字母表上的随机字符串或自然语言，最靠右出现位置可能远在左侧，甚至根本不在字符串中，我们就能达到接近最佳情况边界的运行时间。

我们还可以做出另一个观察，它不会改变最坏情况运行时间，但可能让我们沿着`x`跳转得更快。如果我们已经匹配到索引`i`并在那里发生失配，则没有理由将`p`放置在同一字符会失配的位置。我们有失配字符，并且知道字符在`p`中最靠右的出现位置，因此我们可以将`p`跳转到一个位置，使得`p[i]`和`x[j + i]`能够匹配。如果`x[j + i]`的最靠右出现位置在`p`中的位置为`k`，那么我们可以跳转`i − k`；见图 2-13。如果`x[j + i]`的最靠右出现位置在`p`中位于`i`的右侧，那么跳转将为负数，这是我们不希望的，因为那会使搜索向后移动，在最坏情况下可能导致无限循环。但如果我们根据上述两条规则取最大跳转长度，那么跳转规则将始终使我们至少向前移动一个字符。

![图 2-13](../images/490521_1_En_2_Chapter/490521_1_En_2_Fig13_HTML.png)

**图 2-13**

**BMH 的第二条跳转规则**

我们无法为这条规则制作跳转表，因为需要跳转的长度取决于`i`以及发生失配的字符。因此，我们在迭代器中存储“最靠右出现位置”数组。我们可以据此计算两条跳转规则。我们需要一种方法来处理不在模式中的字符，因此我们使用有符号值。这样，这些字符的索引可以是`-1`。这里，我们假设模式的长度不会超过被搜索字符串的一半，但这并非不合理，并且几乎不会成为问题。

```
struct bmh_match_iter {
const uint8_t *x; uint32_t n;
const uint8_t *p; uint32_t m;
// 使用有符号数，以便表示“未出现”
int32_t rightmost[256];
uint32_t j;
};
```

计算该数组的过程很直接。我们先将数组初始化为`-1`，如果某个字符在`p`中未找到，其对应条目就保持为`-1`。然后从左到右遍历，根据字符插入索引值。

```
void init_bmh_match_iter(
struct bmh_match_iter *iter,
const uint8_t *x, uint32_t n,
const uint8_t *p, uint32_t m
) {
iter->j = 0;
iter->x = x; iter->n = n;
iter->p = p; iter->m = m;
for (uint32_t k = 0; k < 256; k++) {
iter->rightmost[k] = -1;
}
for (uint32_t k = 0; k < m; k++) {
iter->rightmost[pattern[k]] = k;
}
}
```

跳跃表达式在算法中出现了两次，但写起来相当繁琐，且不能清晰反映实际发生的情况，因此定义一个宏来处理它是很好的做法。

```
static inline uint32_t MAX(uint32_t a, uint32_t b) {
return (((a) > (b)) ? (a) : (b));
}
#define BMH_JUMP() \
MAX(i - iter->rightmost[x[j + i]], \
(int32_t)m - iter->rightmost[x[j + m - 1]] - 1)
```

宏中的各个变量并非参数，而是硬编码用于算法内部。这使得在函数中更容易看出宏的意图，也是本书中我经常采用的方法。

递增迭代器的函数使用了这个宏，而不是之前的跳转表。它使用有符号值作为`i`，以便处理从`rightmost`数组获取`-1`的情况。除此之外，与之前的版本相比没有其他变化。

```
bool next_bmh_match(
struct bmh_match_iter *iter,
struct match *match
) {
// 使用别名使代码更易读...
const uint8_t *x = iter->x;
const uint8_t *p = iter->p;
uint32_t n = iter->n;
uint32_t m = iter->m;
int32_t  *rightmost  = iter->rightmost;
if (m > n) return false;
if (m == 0) return false;
// 我们需要处理负数，并且已经假设模式中的索引可以适配此类型。
int32_t i = m - 1;
for (uint32_t j = iter->j;
j <= n - m; j += BMH_JUMP()) {
i = m - 1;
while (i > 0 && p[i] == x[j+i]) {
i--;
}
if (i == 0 && p[0] == x[j]) {
match->pos = j;
iter->j = j + BMH_JUMP();
return true;
}
}
return false;
}
```

## 扩展的 rightmost 表

这两个组成部分在沿`x`跳跃时效果良好，但第一个部分仅关注`p`在`x`中的最后一次匹配，而另一个部分仅在失配字符的最右出现位置位于`i`左侧时才有助于跳跃。我们可以做得更好：每次发生失配时，都跳到`i 左侧`的最右位置。为此，我们需要一个能按字符和索引进行查找的表。如果字母表大小为`k`，我们将得到一个`k × m`的表。这样做仍能保持最坏情况`O(nm)`和运行时间`O(n/m + m)`，但我们可以通过为每个字符维护一个链表并在其中查找索引来节省空间。让我们在迭代器中添加这样一个链表数组：

```
struct index_linked_list {
struct index_linked_list *next;
uint32_t data;
};
struct bmh_match_iter {
const uint8_t *x; uint32_t n;
const uint8_t *p; uint32_t m;
int32_t rightmost[256];
struct index_linked_list *rightmost_table[256];
uint32_t j;
};
```

链表的实现方式并无特别之处。请参阅附录。我们需要对链表进行前插和释放操作，因此编写相应的函数。

```
static inline struct index_linked_list *
new_index_link(
uint32_t val,
struct index_linked_list *tail
) {
struct index_linked_list *link =
malloc(sizeof(struct index_linked_list));
link->data = val; link->next = tail;
return link;
}
void free_index_list(
struct index_linked_list *list
) {
while (list) {
struct index_linked_list *next = list->next;
free(list);
list = next;
}
}
```

初始化迭代器时，我们将每个位置追加到该位置字符对应的链表中。完成后，每个链表将包含与其关联字符的所有出现位置。

## BMH算法的改进

```c
void init_bmh_match_iter(
struct bmh_match_iter *iter,
const uint8_t *x, uint32_t n,
const uint8_t *p, uint32_t m
) {
iter->j = 0;
iter->x = x; iter->n = n;
iter->p = p; iter->m = m;
for (uint32_t k = 0; k < 256; k++) {
iter->rightmost[k] = -1;
iter->rightmost_table[k] = 0;
}
for (uint32_t k = 0; k < m; k++) {
iter->rightmost[p[k]] = k;
iter->rightmost_table[p[k]] =
new_index_link(k,
iter->rightmost_table[p[k]]);
}
}
```

我们在初始化函数中分配了链表节点，因此必须在析构函数中释放它们。

```c
void dealloc_bmh_match_iter(
struct bmh_match_iter *iter
) {
for (uint32_t k = 0; k < 256; k++) {
free_index_list(iter->rightmost_table[k]);
}
}
```

每个链表中的位置按降序排列，因此如果我们要查找索引`i`左侧的最右出现位置，只需扫描直到找到小于`i`的位置即可。

```c
static int32_t find_rightmost(
struct index_linked_list *list,
int32_t i
) {
while (list) {
if (list->data < i) {
return list->data;
}
list = list->next;
}
return -1;
}
```

迭代函数本身没有变化，但`BMH_JUMP()`宏发生了变化。我们不再通过表查找来获取整个字符串中的最右出现位置，而是使用`find_rightmost()`函数。除此之外，没有其他新内容。

```c
#define BMH_JUMP() \
MAX(i - find_rightmost(
iter->rightmost_table[text[j+i]], i), \
(int32_t)m - iter->rightmost[text[j+m-1]] - 1)
```

你可能会提出异议：链表中的查找并非常数时间，因此最坏情况下的运行时间可能超过`O(nm + m)`。要理解并非如此，请考虑我们需要搜索多少个节点。唯一大于`i`的索引是那些在跳跃之前我们已扫描过的`m - i`个位置。之后的第一个链接的索引将小于`i`，我们立即返回它。这意味着链表中的搜索代价并不高于我们刚刚在字符串中进行的扫描，因此运行时间最多是无链表情况下的两倍，即最坏情况`O(nm + m)`，最佳情况`O(n/m + m)`。

## Boyer-Moore

*Boyer-Moore*（BM）算法在 BMH 算法的基础上增加了两条额外的跳跃规则。这些规则利用了我们已经将模式的后缀与`x`的子串匹配这一信息。如果我们将模式后缀`p[i, m]`与`x[j + i, j + m]`匹配，那么我们可以利用关于`p[i, m]`在模式中出现或部分出现的位置的知识。有一条规则适用于`p[i, m]`在`p`中的某个位置`p[k, k + m - i]`出现的情况。如果存在一个或多个这样的子串，那么我们应该移动最右边的出现，使其与已匹配部分对齐。为了使`p`与`x`匹配，它至少必须在`p[i, m] = p[k, k + m - i]`上匹配。选择最右边的匹配子串意味着我们移动了实现这种匹配所需的最小距离，从而保证我们不会跳过潜在的匹配。由于我们在`p[i - 1] != x[j + i - 1]`处存在不匹配，我们还需要要求`p[i - 1] != p[k - 1]`。如果没有这个要求，我们可能会移动到一个位置，在下一次比较中恰好出现相同的不匹配。关于第一条跳跃规则的直观理解，请参见图 2-14。

![图 2-14](../images/490521_1_En_2_Chapter/490521_1_En_2_Fig14_HTML.png)

图 2-14 跳跃规则一

从图中可以看出，我们将`p`向右移动，以使一个子串与一个后缀对齐。这个后缀是字符串`p[k, n]`的一个边界。我们在第一个非平凡算法中使用的边界数组，对于每个`i`，给出了`p[0, i + 1]`的最长边界，并且这个边界是字符串的一个前缀。我们需要一个后缀，因此我们使用从右侧计算出的相应边界数组。我们称之为*反向边界数组*。由于我们希望前一个字符不匹配，我们以与通常边界数组相同的方式修改反向边界数组，但从右侧处理前一个字符。我们将其称为*受限反向边界数组*，只是为了给它一个名称。我们将使用该数组的一个变体来计算第一个跳跃表。并非总是存在`p[i, m]`在`p[i, m]`后缀左侧的出现，在这种情况下，此跳跃规则无法使用。当出现这种情况时，我们将跳跃规则设置为零。由于 BMH 算法中的字符规则确保我们总是至少向右移动一个位置，并且我们将取本节两条规则与上一节两条规则之间可能的最大步长，因此我们总是向前移动。

第二个跳跃表用于字符串`p[i, m]`在后缀左侧没有出现的情况。如果我们无法将这样的出现与`x[j + i, j + m]`匹配，那么我们可以尝试将`x[j + i, j + m]`的一个后缀与`p`的一个边界匹配；请参见图 2-15。如果`p`没有非平凡边界，我们将跳跃表距离设置为零。基于字符的规则将确保我们总是至少向前移动一个字符。

![图 2-15](../images/490521_1_En_2_Chapter/490521_1_En_2_Fig15_HTML.png)

图 2-15 跳跃规则二

### 跳跃规则一

为了构建第一种情况的跳跃表，可能会尝试使用边界数组来构建跳跃表。对于字符串`p`中的每个位置`i`，边界数组告诉我们与一个前缀匹配的长度，即既是`p[0, i]`的前缀又是其后缀的最长字符串的长度。如果我们从右侧而不是左侧构建边界数组，那么对于每个位置`i`，我们就知道既是`p[i, m]`的前缀又是其后缀的最长字符串的长度。

```c
void compute_reverse_border_array(
uint32_t *rba,
const uint8_t *x,
uint32_t m
) {
rba[m - 1] = 0;
for (int32_t i = m - 2; i >= 0; --i) {
uint32_t b = rba[i+1];
while (b > 0 && x[i] != x[m - 1 - b])
b = rba[m - b];
rba[i] = (x[i] == x[m - 1 - b]) ? b + 1 : 0;
}
}
```

在这里，很容易将算法修改为从右向左运行而不是从左向右运行，但一般来说，如果你想要一个边界状结构，并且可以计算从左到右的版本，而想要从右到左的版本，你可以反转字符串，构建从左到右的数组，然后再反转该数组。对于反向边界数组，它将如下所示：

```c
void compute_border_array(
const uint8_t *x,
uint32_t m,
uint32_t *ba
) {
ba[0] = 0;
for (uint32_t i = 1; i < m; ++i) {
uint32_t b = ba[i-1];
while (b > 0 && x[i] != x[b])
b = ba[b - 1];
ba[i] = (x[i] == x[b]) ? b + 1 : 0;
}
}
static void intarray_rev_n(uint32_t *x, uint32_t n)
{
uint32_t *y = x + n - 1;
while (x < y) {
uint32_t tmp = *y;
*y = *x;
*x = tmp;
x++ ; y--;
}
}
void compute_reverse_border_array(
const uint8_t *x,
uint32_t m,
uint32_t *rba
) {
uint8_t x_copy[m];
strncpy((char *)x_copy, (char *)x, m);
str_inplace_rev_n(x_copy, m);
compute_border_array(x_copy, m, rba);
intarray_rev_n(rba, m);
}
```

在这里，我将计算拆分为多个函数，以明确每一步的作用。在大多数情况下，我更喜欢反转-计算-反转的策略，因为虽然它效率稍低，但极大地减少了实现两个方向所需的工作量，并且由于代码行数更少，降低了出错的风险。

你也可以通过这种方式计算受限反向边界数组。回想一下，受限边界数组是指从数组中排除那些后面跟着字符 `*p*[*i* + 1]` 的边界；我们只保留后面字符不同的边界。如果我们反转字符串，计算受限边界数组，然后反转结果，我们就得到了*受限反向边界数组*：

```
void computed_restricted_border_array(
    const uint8_t *x,
    uint32_t m,
    uint32_t *ba
) {
    compute_border_array(x, m, ba);
    for (uint32_t i = 0; i < m; i++) {
        if (ba[i] > 0 && x[ba[i]] == x[i + 1])
            ba[i] = ba[ba[i] - 1];
    }
}

void compute_reverse_restricted_border_array(
    const uint8_t *x,
    uint32_t m,
    uint32_t *rba
) {
    uint8_t x_copy[m];
    strncpy((char *)x_copy, (char *)x, m);
    str_inplace_rev_n(x_copy, m);
    computed_restricted_border_array(x_copy, m, rba);
    intarray_rev_n(rba, m);
}
```

现在，当我们有了受限反向边界数组后，我们可以从左到右扫描，并建立一个从后缀结束位置（算法中可能发生不匹配的位置）到模式内部边界位置的指针——可能像这样（参见图 2-16）：

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig16_HTML.png](img/490521_1_En_2_Fig16_HTML.png)
图 2-16

基于反向边界的跳跃表

```
for (uint32_t i = 0; i < m - 1; i++) {
    jump[n - xrba[i] - 1] = n - xrba[i] - i;
}
```

我们从左向右处理，让每个也在 `*p*` 内部出现的后缀，并记录其出现位置。我们不会将后缀的匹配部分添加到跳转表中，因为我们希望在发生不匹配时进行跳转，因此我们获取匹配后缀左侧位置的索引。在匹配后缀处，我们在跳转表中插入应跳转的长度，即 `*n* − xrba[*i*] − *i*`。由于我们是从左向右处理，如果存在多次出现，我们将得到最右侧的那一次。

这种计算跳转表的算法听起来很有说服力，而且我见过多次实现，因此我在此提及。然而，存在一个问题：多个边界可能结束于同一个最右侧索引。考虑字符串 `*dabcacabca*`。图 2-17 左侧显示了反向边界数组，右侧显示了受限反向边界数组（即后缀与边界的前一个字符不同的反向边界数组）。如果我们根据反向边界数组构建跳转表，我们会为两个非零值得到跳转；参见图 2-18 顶部的两个箭头。我们不会看到底部的跳转，因为它跳转到了一个更长边界起始的索引。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig18_HTML.png](img/490521_1_En_2_Fig18_HTML.png)
图 2-18

边界数组跳转表

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig17_HTML.png](img/490521_1_En_2_Fig17_HTML.png)
图 2-17

反向边界数组与受限反向边界数组示例

模式中的每个索引都可能是多个边界的终点。如果我们遵循前述思路，我们只会将跳转指针设置为指向最长的边界。如果模式中有多个后缀，其最右侧出现位置起始于同一索引，那么只有最长的匹配会获得跳转规则。然而，这些边界会有不同的终点；参见图 2-19。^(¹) 这些终点是唯一的——两个不同的边界不可能有相同的终点。想象两个具有相同终点的边界，并考虑它们的起始点。在最短边界起始处，起始点与后缀边界之间必定存在不匹配。否则，边界会更长，起始点会更靠左。然而，这与较长边界必须匹配相矛盾，否则它会更短。参见图 2-20。如果较长的浅灰色字符串是一个边界，那么它必须与后缀中的“a”匹配。因此，较短字符串前面的字符也必须是“a”，这与它可能是其他字符相矛盾。因此，虽然后缀最右侧出现位置的起始点不唯一，但终点是唯一的。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig20_HTML.png](img/490521_1_En_2_Fig20_HTML.png)
图 2-20

终点的唯一性

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig19_HTML.png](img/490521_1_En_2_Fig19_HTML.png)
图 2-19

指向边界终点而非起始点

有一个称为 *Z 数组* 的数组，它捕捉了起始点与终点差异的本质。该数组与边界数组非常相似，但在每个索引 `*i*` 处，它存储了从索引 `*i*` 开始（而非像边界数组那样结束）且是 `*p*` 前缀的最长字符串 `*p*[*i*, *i* + *k*]` 的长度 `*k*`，即 `*p*[0, *k*] = *p*[*i*, *i* + *k*]`；参见图 2-21。我们需要的不是匹配前缀的字符串数组，而是匹配后缀的数组，即我们需要一个数组 `*Z'*`，其中 `*Z'*[*i*]` 包含与 `*p*` 后缀匹配的最长子字符串 `[*i* − *k*, *i*]` 的长度，即 `*p*[*i* − *k*, *i*] = *p*[*n* − *k*, *n*]`。这是反转字符串 `*p*` 的 Z 数组的反向版本，因此假设我们有一个计算 Z 数组的函数 `compute_z_array()`，我们就可以计算它。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig21_HTML.png](img/490521_1_En_2_Fig21_HTML.png)
图 2-21

Z 数组

```
void compute_reverse_z_array(
    const uint8_t *x,
    uint32_t m,
    uint32_t *Z
) {
    uint8_t x_copy[m + 1];
    strncpy((char *)x_copy, (char *)x, m); x_copy[m] = 0;
    str_inplace_rev_n(x_copy, m);
    compute_z_array(x_copy, m, Z);
    intarray_rev_n(Z, m);
}
```

在 Z 数组中，`*p*[0, *Z*[*i*]] = *p*[*i*, *i* + *Z*[*i*]]` 是 `*p*[0, *i* + *Z*[*i*]]` 的最长边界。我们无法将其扩展为 `*p*[0, *i* +*Z*[*i*]+1]` 的最长边界，因为 `*p*[*Z*[*i*]+1] ≠ *p*[*i* +*Z*[*i*]+1]`，否则从 `*i*` 开始匹配 `*p*` 前缀的最长字符串至少会再长一个字符。通过 Z 数组，我们在这个意义上免费获得了“受限边界”的效果。对于反向 Z 数组，同样成立，但针对的是边界字符串前面的字符。

### 计算 Z 数组

计算 Z 数组的朴素算法只是将字符串的每个位置与字符串的首部进行匹配，这会导致 `*O*(*n*²)` 的运行时间。

```
uint32_t match(
    const uint8_t * s1,
    const uint8_t * s2
) {
    uint32_t n = 0;
    while (*s1 && *s2 && (*s1 == *s2)) {
        ++s1;
        ++s2;
        ++n;
    }
    return n;
}

void trivial_compute_z_array(
    const uint8_t *x,
    uint32_t n,
    uint32_t *Z
) {
    Z[0] = 0;
    for (uint32_t i = 1; i < n; ++i) {
        Z[i] = match(x, x + i);
    }
}
```

`match()` 函数作用于字符串指针，只要它们未到达空终止符且当前字符相等，就进行比较。如果我们的字符串只包含一个字符，即 `*x* = *a*^(*n*)`，那么 `match()` 将遍历整个字符串 `*x*[*i*, *n*]`，平均到所有索引上为 `*O*(*n*)`，从而得到总运行时间 `*O*(*n*²)`。我们可以做得更好！

在线性时间构造算法中，我们迭代地考虑索引 `*k* = 0, 1, ..., *n* − 1`，并使用先前计算的值来计算 `*Z*[*k*]`。我们用 `*l*` 和 `*r*` 分别表示迄今为止看到的最右侧字符串的最左索引和右索引的下一个位置。作为算法中的不变量，对于所有 `*k'* < *k*`，`*Z*[*k'*]` 都已计算并可用，并且 `*l*` 和 `*r*` 指向迄今为止看到的最右侧字符串 `*x*[*l*, *l* + *Z*[*l*]]`。

需要考虑三种情况；参见图 2-22。第一种情况是当前计算的索引位于`r`的右侧。当我们已经看到由`l`和`r`指向的最右侧字符串，但后续的`k`给出了空边界时，就会出现这种情况。为了得到`Z[k]`，我们必须将`x`与`x + k`进行比较以获得匹配长度。如果此长度为零，我们将`Z[k]`设为零并移动到`k + 1`。如果匹配结果大于零，我们将`Z[k]`设为该值，并将`l`移动到`k`，将`r`移动到`k + Z[k]`；此时我们看到的最右侧字符串是从`k`开始的，更新后的索引将指向它。

在另外两种情况下，`k`位于`l`和`r`之间。这意味着字符串`x[l, r]`包含关于从`k`开始的字符串的信息，我们可以利用这些信息。令`k' = k - l`且`r' = r - l`。如果我们查看`Z[k']`（根据不变量，它是可用的），有两种可能性。要么`Z[k'] < r' - k' = r - k`，在这种情况下，从`k'`开始的字符串在索引`r'`之前结束。这意味着`x[Z[k'] + 1]`和`x[k' + Z[k'] + 1]`之间存在不匹配；参见图 2-22 中的中间情况。由于`x[l, r]`是`x`的前缀，不匹配的字符也将跟在字符串`x[k, k + Z[k']]`之后，这意味着与前缀匹配且从`k`开始的最长字符串的长度为`Z[k']`。我们更新`Z[k] = Z[k']`，并保持`l`和`r`不变；由`l`和`r`指向的字符串仍然是最右侧的。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig22_HTML.png](img/490521_1_En_2_Fig22_HTML.png)

图 2-22

Z 数组构造算法的三种情况

第三种情况是从索引`k'`开始的字符串延续到了索引`r'`之后。在这种情况下，我们知道字符串的一个前缀与字符串`x[l, r]`的一个后缀匹配，但我们不知道此前缀与从索引`k`开始的字符串还能匹配多远。为了找出匹配位置，我们必须逐字符进行匹配。然而，我们不需要从索引 1 和`k`开始搜索。我们知道前`r - k`个字符是匹配的，因此我们可以从索引`r - k`和`r`开始匹配；参见图 2-22 中的第三种情况。当我们找到正确的字符串后，我们将左指针更新为指向其起始位置，即`l = k`，并将右指针设置为字符串的结束位置，即`r = k + Z[k]`。

实现可以如下所示：

```
void compute_z_array(
const uint8_t *x,
uint32_t n,
uint32_t *Z
) {
Z[0] = 0;
if (n == 1) return; // 特殊情况
Z[1] = match(x, x + 1);
uint32_t l = 1;
uint32_t r = l + Z[1];
for (uint32_t k = 2; k = r) {
Z[k] = match(x, x + k);
if (Z[k] > 0) { l = k; r = k + Z[k]; }
} else {
uint32_t kk = k - l;
if (Z[kk] < r - k) {
// 情况 2：
Z[k] = Z[kk];
} else {
// 情况 3
Z[k] = r - k + match(x + r - k, x + r);
l = k;
r = k + Z[k];
}
}
}
}
```

为了证明运行时间是线性的，首先忽略对`match()`的调用。如果这样做，我们可以看到每种情况下都有常数次操作，因此在不进行匹配的情况下，我们显然具有线性运行时间。为了处理`match()`，我们不关心每次迭代中匹配了多少内容——这取决于字符串，并且我们对此没有太多控制权。相反，我们考虑算法一次运行中所有匹配的总和。我们从未在第二种情况下调用`match()`，因此只需考虑情况一和情况三。这里的关键观察是，我们只在`r`的右侧进行搜索，并且永远不会用相同的起始位置搜索两次。

在情况一中，要么第一个字符就不匹配，要么我们得到了一个新的字符串。在第一种情况下，我们保持`l`和`r`不变，并立即移动到下一个`k`，将其用作下一次匹配的起点。只要我们没有从匹配中得到一个字符串，我们对每个`k`的`match()`调用都使用常数时间，并且我们永远不会对同一个索引调用两次`match()`。如果我们得到了一个字符串，我们将右指针`r`移动到这个字符串的末尾。我们永远不会再看到`r`左侧的索引，因为情况一和情况三都不会搜索到`r`的左侧。在情况三的搜索以及情况一中产生非平凡结果时，我们总是将`r`移动到所有我们之前开始搜索的索引的右侧。

## 基于 Z 的跳跃表

跳跃规则需要将`p`滑动到可能存在匹配的最右侧位置。如果`i`是最右侧出现的位置，那么索引`i - rZ[i]`就是该出现位置起始处的前一个字符。如果没有出现，我们将跳跃距离设为零，这会让其他跳跃规则来决定。它匹配的前缀起始于位置`n - rZ[i]`，并且当我们遇到不匹配`p[i - rZ[i]] ≠ p[n - rZ[i] - 1]`时，应该移动`p`。因此，我们希望将索引`n - rZ[i] - 1`的跳跃距离存储在我们的跳跃表中。我们需要跳跃的距离是将`i - rZ[i]`放置到位置`n - rZ[i] - 1`所需的距离，即`n - rZ[i] - q - (i - rZ[i]) = n - i - 1`。关于跳跃规则的图示，请参见图 2-23，具体示例请参见图 2-24。

我们按如下方式构建跳跃表：首先将所有条目设为零（默认值，让其他跳跃规则控制跳跃），然后计算反向 Z 数组，并按照前述方法设置跳跃值。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig24_HTML.png](img/490521_1_En_2_Fig24_HTML.png)

图 2-24

Boyer-Moore 跳跃表示例

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig23_HTML.png](img/490521_1_En_2_Fig23_HTML.png)

图 2-23

Boyer-Moore 的第一条跳跃规则

```
uint32_t rZ[m];
compute_reverse_z_array(iter->pattern, m, rZ);
uint32_t jump1[m];
for (uint32_t i = 0; i < m; i++) {
jump1[i] = 0;
}
for (uint32_t i = 0; i < m; i++) {
jump1[m - rZ[i] - 1] = m - i - 1;
}
```

我们在迭代器初始化中执行此操作。稍后我们看完第二个跳跃表后，将看到完整的初始化过程。

我们不会测试反向 Z 值是否为零。在这种情况下，我们希望跳跃距离为零（这样就会使用其他跳跃规则），但是当 Z *确实*为零时，循环会更新最后一个索引，即`n - rZ[i] - 1 = n - 1`。在最后一次迭代中，我们会在那里写入`n - i - 1 = n - (n - 1) - 1 = 0`，这正是我们想要的结果。

### 第二个跳跃表

第二条跳跃规则用于模式内部不存在已匹配字符串的情况。在这种情况下，我们应该移动最小的必要距离，以使模式的前缀与已匹配文本的后缀相匹配；参见图 2-15。如果我们有模式的边界数组，那么整个字符串的最长边界是`ba[m - 1]`，第二长的边界是`ba[ba[m - 1]]`，依此类推。当出现不匹配时，我们需要进行跳跃，使得可能的最长边界与我们已经匹配的文本的最长后缀相匹配。如果我们匹配的字符数超过`ba[m - 1]`，那么我们应该将最长边界与已匹配的字符串对齐。如果我们匹配的字符数少于`ba[m - 1]`，那么我们不应该对齐这个边界；它只会让我们在刚刚不匹配的相同位置再次不匹配。相反，我们应该使用第二长的边界来进行跳跃。一般来说，每当我们在边界`b[i]`和`b[i+1]`（其中`b[i+1]`较短）之间出现不匹配时，我们应该使用两者中较短的，即`b[i+1]`；参见图 2-25。使用边界`b`时需要移动的距离是`m`减去其长度，即`m - b`。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig25_HTML.png](img/490521_1_En_2_Fig25_HTML.png)

图 2-25

第二条跳跃规则的跳跃范围

我们在预处理中包含了大小为零的边界。这将保证如果我们匹配了一个在模式中其他地方无法匹配的字符串，那么我们会跳过整个字符串，越过当前尝试的匹配位置。

一旦我们有了边界数组，计算这个跳跃表就很简单了。

```
uint32_t ba[m];
compute_border_array(iter->pattern, m, ba);
uint32_t jump2[m];
uint32_t b = ba[m - 1];
uint32_t jump = m - b;
for (uint32_t i = 0; i < m; i++) {
while (i >= b) {
b = ba[b];
jump = m - b;
}
jump2[i] = jump;
}
```

## 合并跳跃规则

这里我们不能取两个跳跃表的最大跳跃值，这与 BMH 算法不同，在 BMH 算法中我们可以取两个规则给出的最大字符数进行跳跃。如果存在匹配的内部字符串，我们不应该移动到整个字符串的边界。这意味着我们只应在无法使用第一条规则时使用第二条规则，即当第一条跳跃表为零时，我们才使用第二条跳跃表。我们可以合并两个跳跃表，并且仅当第一个为零时才使用第二个，方法如下：

```
// 合并跳跃表
iter->jump = malloc(m * sizeof(uint32_t));
for (uint32_t i = 0; i < m; i++) {
iter->jump[i] = jump1[i] ? jump1[i] : jump2[i];
}
```

有了所有这些跳跃表，`Boyer-Moore` 算法比之前的算法更复杂。尽管如此，如果我们将边界和 `Z` 数组功能放在单独的函数中，那么 `BM` 迭代器的初始化和使用就不会过于复杂。

让我们整合我们所见过的所有内容。我们向迭代器添加一个跳跃表：

```
struct bm_match_iter {
const uint8_t *x; uint32_t n;
const uint8_t *p; uint32_t m;
int32_t rightmost[256];
struct index_linked_list *rightmost_table[256];
uint32_t *jump;
uint32_t j;
};
```

当我们初始化迭代器时，我们计算 `BMH` 算法中的两个表；然后我们分别使用反向 `Z` 数组和反向边界数组计算两个跳跃表；最后合并这两个表。

```
void init_bm_match_iter(
struct bm_match_iter *iter,
const uint8_t *x, uint32_t n,
const uint8_t *p, uint32_t m
) {
iter->j = 0;
iter->x = x; iter->n = n;
iter->p = p; iter->m = m;
for (uint32_t k = 0; k < 256; k++) {
iter->rightmost[k] = -1;
iter->rightmost_table[k] = 0;
}
for (uint32_t k = 0; k < m; k++) {
iter->rightmost[p[k]] = k;
iter->rightmost_table[p[k]] =
new_index_link(k,
iter->rightmost_table[p[k]]);
}
uint32_t jump1[m];
uint32_t jump2[m];
for (uint32_t i = 0; i < m; i++) {
jump1[i] = 0;
jump2[i] = 0;
}
uint32_t rZ[m];
compute_reverse_z_array(iter->p, m, rZ);
for (uint32_t i = 0; i < m; i++) {
jump1[m - rZ[i] - 1] = m - i - 1;
}
uint32_t ba[m];
compute_border_array(iter->p, m, ba);
// 合并跳跃表
iter->jump = malloc(m * sizeof(uint32_t));
for (uint32_t i = 0; i < m; i++) {
iter->jump[i] = jump1[i] ? jump1[i] : jump2[i];
}
}
```

我们使用一个宏来进行跳跃；在这种情况下，我们希望取跳跃表增量与从 `BMH` 表获得的增量中的最大值。递增迭代器的函数应该使用这个宏而不是 `BMH_JUMP()`，但除此之外没有其他变化。

```
#define BM_JUMP() MAX(iter->jump[i], BMH_JUMP())
```

这是我们需要对 `next_bmh_match()` 函数进行的唯一更改，以得到 `next_bm_match()`：

```
bool next_bm_match(
struct bm_match_iter *iter,
struct match *match
) {
// 使用别名使代码更易读...
const uint8_t *x = iter->x;
const uint8_t *p = iter->p;
uint32_t n = iter->n;
uint32_t m = iter->m;
if (m > n) return false;
if (m == 0) return false;
// 我们需要处理负数，并且我们已经假设指向模式的索引可以放入此类型。
int32_t i = m - 1;
for (uint32_t j = iter->j; j <= n - m; ) {
while (i >= 0 && p[i] == x[j + i]) {
i--;
}
if (i == 0 && p[0] == x[j]) {
match->pos = j;
iter->j = j + BM_JUMP();
return true;
}
}
return false;
}
```

由于我们在初始化中分配了跳跃表，因此需要在释放函数中释放它。

```
void dealloc_bm_match_iter(
struct bm_match_iter *iter
) {
for (uint32_t k = 0; k < 256; k++) {
free_linked_list(iter->rightmost_table[k]);
}
free(iter->jump);
}
```

## Aho-Corasick

`Aho-Corasick` 算法与之前的算法不同，它不仅仅搜索单个模式，而是同时搜索一组模式。该算法使用一种数据结构，即*字典树*（`trie`，检索树的简称），它可以存储一组字符串，并提供高效的查找功能，以确定给定字符串是否在该集合中。

### 字典树

字典树，也称为前缀树，是一种树结构，其中每条边都持有一个字母，并且没有子节点拥有多条带有相同字母的出边。从根节点向下遍历，你可以读出集合中一个或多个字符串的所有前缀，当你看到集合中的一个完整字符串时，就会到达一个被标记为该字符串标签的节点；参见图 2-26。

如果你希望所有字符串都位于叶子节点（这在某些算法中很有用），那么你可以向字符串中添加一个哨兵；参见图 2-27。这会将所有字符串置于叶子节点，并且如果字符串是唯一的，你将在树的叶子节点与其包含的字符串之间获得一一映射。如果存在重复的字符串，它们最终仍会位于叶子节点，但不再存在一一映射。无论使用何种技巧，都无法阻止相同的字符串最终位于同一个节点，因此某些叶子节点将对应多个字符串。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig27_HTML.png](img/490521_1_En_2_Fig27_HTML.png)

图 2-27 带有哨兵字符串的字典树

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig26_HTML.png](img/490521_1_En_2_Fig26_HTML.png)

图 2-26 字典树数据结构

表示字典树的一种方式是让节点存储其入边的字母、一个字符串标签（如果该节点对应于集合中的一个字符串）、一个指向其父节点的指针，以及指向其兄弟节点和子节点的指针。

```
struct trie {
uint8_t in_edge_label;
int string_label;
struct trie *parent;
struct trie *sibling;
struct trie *children;
};
```

在许多算法中并不需要父指针，但在 `Aho-Corasick` 算法中我们需要它，因此我在这里将其包含在内。例如，图 2-28 是图 2-26 中字典树的表示。请注意，子指针指向的是字典树。这是因为所有子树本身也是字典树。

当我们初始化一棵字典树时，我们将边标签设置为零（稍后我们会将其更改为正确的标签），并将字符串标签设置为负一，这是默认数字，表示通往该节点的路径不是字典树所存储集合中的字符串。三个指针被设置为默认值：`null`。

## 用 C 语言表示字典树

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig28_HTML.png](img/490521_1_En_2_Fig28_HTML.png)

图 2-28

```
void init_trie(
    struct trie *trie
) {
    trie->in_edge_label = '\0';
    trie->string_label = -1;
    trie->parent = 0;
    trie->sibling = 0;
    trie->children = 0;
}
struct trie *alloc_trie(void)
{
    struct trie *trie =
        malloc(sizeof(struct trie));
    init_trie(trie);
    return trie;
}
```

我编写了两个用于初始化字典树的函数，一个假设你已经分配了一个根节点 `struct trie` 结构体，另一个则为你完成分配。当你想要一棵新的字典树时，你可以使用这些函数之一创建其根节点。根节点没有兄弟节点，但一旦我们向其中添加字符串，它就会有子节点。

当我们释放一棵字典树时，我们会递归地删除子节点和兄弟节点。我们释放它们是因为构造算法（参见下面的函数）会在堆上分配子节点。

```
void dealloc_trie(
    struct trie *trie
) {
    // 深度优先遍历释放字典树。
    if (trie->children)
        free_trie(trie->children);
    if (trie->sibling)
        free_trie(trie->sibling);
}
void free_trie(
    struct trie *trie
) {
    dealloc_trie(trie);
    free(trie);
}
```

为了构造一棵字典树，我们逐个字符串地插入输入集合。当我们添加字符串 `p[i]` 时，我们沿着字典树 `T` 向下搜索，要么在 `p[i]` 的末尾找到一个现有节点，要么发现我们无法在某个点 `k` 之后继续搜索，即 `p[i][0, k]` 匹配，但没有字符标签为 `p[i][k]` 的边。在第一种情况下，我们将节点的 `string_label` 设置为 `i`；在第二种情况下，我们必须将字符串 `p[i][k, m]` 插入到我们无法继续前进之前所到达的节点中。因此，直接的方法是找出字符串所在的位置，或者它从字典树中分叉的位置，并将其插入到那里。

每当我们需要向一个节点添加子字符串时，我们添加的字典树是一个没有分支的节点链。我们可以使用以下函数构建这样的字典树：

```
static struct trie *
string_to_trie(
    const uint8_t *str,
    int string_label
) {
    const uint8_t *s = str;
    while (*s) s++;
    struct trie *trie = 0;
    do {
        s--;
        struct trie *new_node = alloc_trie();
        new_node->in_edge_label = *s;
        new_node->string_label = string_label;
        new_node->children = trie;
        if (trie) trie->parent = new_node;
        trie = new_node;
        string_label = -1; // 这样我们只标记叶子节点...
    } while (s != str);
    return trie;
}
```

它从字符串的末尾开始，迭代地为每个字母构造一个节点，并将该节点的子节点设置为我们之前创建的节点。它在根节点中设置字符串标签，然后更新 `string_label` 变量，以便其余节点将被设置为 -1，表示它们不代表字符串。

当我们从单个序列构建字典树，或者需要将字符串的后缀添加到现有节点时，从字符串构建字典树非常有用。为了进行搜索，我们需要为字典树中的每个节点找到要跟随的边。以下函数通过遍历所有子节点 `w` 来实现这一点。`w` 变量被设置为节点的子节点，我们通过它们的兄弟指针遍历子节点。

```
struct trie *out_link(
    struct trie *v,
    uint8_t label
) {
    for (struct trie *w = v->children;
         w; w = w->sibling) {
        if (w->in_edge_label == label)
            return w;
    }
    return 0;
}
```

有了这两个辅助函数，我们可以编写一个用于向字典树添加字符串的函数。它首先检查字典树是否有任何子节点。如果没有，我们为字符串构建一棵字典树，并将其作为原始节点的子节点插入。如果有子节点，我们开始搜索。对于字符串中的每个字母，我们获取当前节点的出边，并将当前节点更新为输出的子节点。如果我们发现不匹配或到达字符串末尾，则中止循环。如果我们到达字符串末尾（当 `*str == 0` 时发生），则设置字符串标签。如果我们没有到达字符串末尾，则说明我们找到了一个节点，该节点没有将下一个字符作为边标签。我们可以获取不匹配之后模式的后缀，从中构建一棵（单字符串）字典树，然后将其添加到发生不匹配的节点的子节点中。

```
void add_string_to_trie(
    struct trie *trie,
    const uint8_t *str,
    int string_label
) {
    if (!trie->children) { // 第一个字符串是特殊情况
        trie->children = string_to_trie(str, string_label);
        trie->children->parent = trie;
        return;
    }
    while (*str) {
        struct trie *child = out_link(trie, *str);
        if (!child) {
            break;
        } else {
            trie = child;
            str++;
        }
    }
    if (*str == '\0') {
        // 字符串已在字典树中 --
        // 用标签更新。
        // 我们只允许在字符串尚未插入时这样做！
        assert(trie->string_label < 0);
        trie->string_label = string_label;
    } else {
        // 将新后缀作为父节点的子节点插入
        struct trie *new_suffix =
            string_to_trie(str, string_label);
        new_suffix->sibling = trie->children;
        trie->children = new_suffix;
        new_suffix->parent = trie;
    }
}
```

如果你想判断一个字符串是否在字典树中，可以沿着树向下搜索。如果遇到无法继续前进的节点，则该字符串不在字典树中。反之，如果到达字符串末尾，你便位于某个节点。若该节点带有字符串标签，则字符串在字典树中；否则不在。以下两个函数实现了这一思路：

```
struct trie *get_trie_node(
    struct trie *trie,
    const uint8_t *str
) {
    if (!trie->children) return 0;
    while (*str) {
        struct trie *child = out_link(trie, *str);
        if (!child) {
            return 0; // 无法找到该字符串
        } else {
            trie = child;
            str++;
        }
    }
    return trie;
}
bool string_in_trie(
    struct trie *trie,
    const uint8_t *str
) {
    struct trie *t  = get_trie_node(trie, str);
    return t && (t->string_label >= 0);
}
```

我将它们拆分为两个函数，是因为有时你需要获取字符串所在的节点，以便对其进行操作。你不能直接使用 `get_trie_node()` 作为测试。它会返回一个节点或空值，因此你可以测试字符串给定的路径上是否存在节点，但要测试它是否在字典树的字符串集合中，还必须检查字符串标签。`string_in_trie()` 函数正是为此而设计的。

首先，假设我们总能以常数时间找到给定符号的出边。我们为此使用了链表，所以表面上这似乎不成立，但我们始终假设字母表大小恒定，这使得链表搜索成为常数时间操作。当我们插入长度为 `m[i]` 的模式 `p[i]` 时，最坏情况下会沿着字典树向下搜索 `m[i]` 步，因此如果 `m` = ∑[i]`m[i]`，那么构建字典树的运行时间为 `O(m)`。

Aho-Corasick（AC）算法的工作原理与 KMP 算法类似。它沿着字符串 `x` 扫描（使用索引 `j`），同时向下搜索字典树。每当在字典树中匹配成功时，我们就递增索引 `j`（且从不递减），每当在字典树中失配时，我们就沿着 `x` 移动字典树；参见图 2-29。

# Aho-Corasick 中的匹配与失配

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig29_HTML.png](img/490521_1_En_2_Fig29_HTML.png)
图 2-29

当我们沿着 `x` 匹配时，我们向下移动字典树，逐字符匹配。字典树中当前位置下方的所有字符串都可能与 `x` 匹配。如果发生失配，我们需要将字典树向右移动到下一个可能匹配的位置。考虑通过连接从根节点向下沿字典树的边标签所能读出的任意字符串。也就是说，考虑字典树中的任意字符串，但不一定是那些带有字典树所含字符串标签的字符串。对于这样的字符串 `p`，令 `f(p)` 表示 `p` 的最长真后缀，且该后缀也能在字典树中找到。我们将这种从 `p` 到 `f(p)` 的映射称为 `p` 的*失败链接*，因为当我们在字典树中匹配深度超过 `p` 而失败时，会用到它。

## 失败链接的定义

这个失败链接的定义听起来比实际函数更复杂。它与我们之前算法中使用的边界概念相匹配，只是采用了字典树形式的边界。当发生失配时，我们希望向右移动字典树，使得字典树中某些字符串的前缀与 `x` 中正在匹配的部分对齐。如果你取 `p` 及其所有后缀 `p[1, m]`、`p[2, m]`、`p[3, m]`、…、`p[m, m]`，那么 `f(p)` 是能在字典树中找到的最长后缀，也就是说，它是这些后缀中最长的，使得当你沿字典树向下搜索时，能在看到失配之前到达字符串末尾。

对于字典树中的每个节点 `v`，我们都有从它所代表的字符串到该字符串的失败链接的映射。下面，我列出了图 2-29 中字典树叶节点的失败链接，而对于内部节点，我们在失配时进行跳转。

| `p` | `f(p)` |
| --- | --- |
| `aac` | `𝜖` |
| `abbcb` | `b` |
| `ba` | `a` |
| `bba` | `ba` |
| `bbc` | `c` |
| `ca` | `a` |
| `abb` | `bb` |
| `bb` | `b` |
| `B` | `𝜖` |
| `abba` | `bba` |

回忆一下，`𝜖` 表示空字符串。

在 Aho-Corasick 算法中，我们将失败链接表示为从每个节点指向其失败链接节点的指针。对于失败链接为空的节点，我们将指针设置为指向字典树的根节点。我们将在预处理步骤中计算失败节点。每当算法中发生失配时，我们将从当前节点移动到其失败链接——概念上就是将字典树沿着 `x` 进一步移动。

## 初始匹配算法

该算法的一个版本可能如下所示：

```c
void aho_corasick_match(
    const char *x,
    uint32_t n,
    struct trie *patterns
) {
    uint32_t j = 0;
    struct trie *v = patterns;
    while (j < n) {
        struct trie *w = out_link(v, x[j]);
        if (w != 0) {
            if (w->string_label >= 0) {
                // 字符串 hits->string_label 结束于
                // 索引 j。如果我们知道
                // hits->string_label 的长度，就可以
                // 报告起始位置。
                // 我们将在迭代器
                // 代码中这样做。
                REPORT(w->string_label, j);
            }
            v = w;
            j++;
            w = out_link(v, x[j]);
        }
        // 当到达此处时，我们不再匹配
        if (is_trie_root(v)) {
            j++;
        } else {
            v = v->failure_link;
        }
    }
}
```

我们通过每一步获取与当前 `x[j]` 匹配的出边来向下搜索字典树。使用的函数如下：

```c
struct trie *out_link(
    struct trie *v,
    uint8_t label
) {
    for (struct trie *w = v->children; w; w = w->sibling) {
        if (w->in_edge_label == label)
            return w;
    }
    return 0;
}
```

当我们看到与字典树中某个字符串匹配时，即遇到一个具有非负字符串标签的节点，我们就报告一次匹配。此时，`j` 指向匹配的*末尾*，这就是我们报告的内容（我们将在本章末尾对此进行修改）。当发生失配时，即我们找不到具有所需出标签的节点，那么匹配阶段结束，我们需要移动匹配字典树。如果当前位于根节点，则有一个特殊情况。此时，失败链接会回到根节点本身，如果使用它，我们将无法移动。因此，如果位于根节点，我们递增 `j` 而不是在字典树中跳转。我们通过测试字典树是否有父节点来判断是否位于根节点：

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig30_HTML.png](img/490521_1_En_2_Fig30_HTML.png)
图 2-30

当一个字符串是另一个字符串的子串时，匹配遗漏的问题

```c
static inline bool is_trie_root(
    struct trie *trie
) {
    return trie->parent == 0;
}
```

如果没有字符串是其他字符串的子串，该算法就能正常工作。然而，当一个字符串是另一个字符串的子串时，算法可能会完全跳过该字符串。考虑图 2-30。我们已经匹配了 `abbcb`，然后会发生失配（因为无法从该节点在字典树中继续前进）。失配意味着我们跳转到失败链接，即字符串 `b`。我们将从这里继续搜索。现在我们位于以 `b` 为根的子字典树中。并非字典树中的所有节点都有字符串标签，但假设在本例中 `bb` 有标签。这意味着我们应该报告它的出现，并且如果下一个字符是 `b`，我们就会这样做。然而，我们在已扫描的字符串中已经遇到过它，但当时因为我们在字典树的其他位置（具体是在节点 `abb`），所以从未报告过它。通过失败链接的跳转，我们已经完全越过了那个位置，并且不会再回来。子串是一个问题。

## 输出列表与匹配

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig31_HTML.png](img/490521_1_En_2_Fig31_HTML.png)
图 2-31

我们要做的是输出所有在某个位置匹配的字符串，这些字符串可以通过遍历节点的失败链接找到；参见图 2-31。从我们在字典树中到达的节点开始，所有匹配的字符串都必须是当前字典树中字符串的后缀，我们可以通过遍历失败链接来获取所有这些字符串。

当我们在 `abbcb` 中匹配第一个字符时，并没有在字典树中匹配到任何额外的字符串，但当我们匹配到 `ab` 时，同时也匹配到了以该位置结尾的 `b`。我们可以通过跟随失败链接来获取这个匹配。当我们匹配到 `abb` 时，还应该报告 `bb` 和 `b` 的匹配，我们可以通过两次跟随失败链接来获取这些匹配，首先是 `bb`，然后是 `b`。当我们匹配到 `c` 时，应该报告 `c`，同样可以通过失败链接看到这一点。最后，当我们匹配到字符串中的最后一个 `b` 时，应该报告 `b` 以及整个字符串。与这个例子不同，我们不想输出所有能从失败链接中找到的节点，而只输出那些具有非负字符串标签的节点。因此，我们跳过那些没有非负字符串标签的节点，并指向下一个具有该标签的节点。通过这种方式得到的列表就是我们所说的*输出列表*。

对于树中的每个字符串 `v`，你可以从该节点开始，沿着失败链接 `v`、`f(v)`、`f²(v)`、...、`f^n(v)` 一直遍历到根节点。根据定义，每个链接都比前一个更接近根节点，所以我们最终会到达根节点。从这条路径上看到的节点中，提取出那些具有非负字符串标签的节点。这就是输出列表。

为了验证当我们遍历输出列表时，输出了所有以索引 `j` 结尾的匹配，请注意，当我们沿着失败链接移动时，会得到所有与当前查看字符串的后缀相匹配的字符串。为了验证我们没有遗漏任何应该报告匹配的字符串，请注意，每次我们跳过一个失败链接时，都会得到可能的最长匹配，因此我们不可能跳过另一个匹配。

将输出列表添加到搜索算法中，我们得到如下代码：

```c
void aho_corasick_match(
    const uint8_t *x,
    uint32_t n,
    struct trie *patterns
) {
    uint32_t j = 0;
    struct trie *v = patterns;
    while (j < n) {
        struct trie *w = out_link(v, x[j]);
        if (w != 0) {
            struct output_list *hits = w->output;
            while (hits != 0) {
                // hits->string_label 以 j 结尾
                REPORT(hits->string_label, j);
                hits = hits->next;
            }
            v = w;
            j++;
        } else {
            if (is_trie_root(v)) {
                j++;
            } else {
                v = v->failure_link;
            }
        }
    }
}
```

这次我们像之前一样进行遍历，但在每个节点中，我们会在执行其他操作之前先遍历输出列表。除了用于报告输出之外，我们不会检查字符串标签；我们知道输出列表中只有命中项。除了遍历输出列表的循环之外，该函数中没有其他新内容。

#### 预处理

在查看算法的最终版本之前，我们将了解如何将失败链接和输出列表添加到字典树数据结构中。首先，当然需要将它们添加到 `trie` 结构中：

```
struct output_list {
int string_label;
struct output_list *next;
};
struct trie {
uint8_t in_edge_label;
int string_label;
struct trie *parent;
struct trie *sibling;
struct trie *children;
// 用于 Aho-Corasick 算法
struct trie *failure_link;
struct output_list *output;
};
```

我们用空指针初始化它们：

```
void init_trie(struct trie *trie)
{
trie->in_edge_label = '\0';
trie->string_label = -1;
trie->parent = 0;
trie->sibling = 0;
trie->children = 0;
// 用于 Aho-Corasick 算法
trie->failure_link = 0;
trie->output = 0;
}
```

为了设置所有失败链接和输出列表，我们将以广度优先的方式遍历字典树。这样，每当我们看到字典树中的一个节点时，它的父节点以及所有更靠近根节点的节点都已经设置好了它们的失败链接和输出列表。

考虑一个节点 `v`，令 `p(v)` 为其父节点，`f(p(v))` 为 `v` 的父节点的失败链接。节点 `v` 是字符串 `p(v)` 后跟某个字母 `a`（参见图 2-32 a）。`v` 的失败链接必须是 `p(v)` 后跟 `a` 的一个后缀。它不可能是一个更长的字符串，因为这会与 `f(p(v))` 是字典树中 `p(v)` 的最长后缀这一事实相矛盾；我们可以通过添加 `v` 的失败链接的第一部分来得到一个更长的后缀（参见图 2-32 b）。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig32_HTML.png](img/490521_1_En_2_Fig32_HTML.png)

图 2-32

v 与 p(v) 之间的关系

因此，`f(v)` 必须以 `p(v)` 的一个后缀开头（图 2-32 c）。它可能不是 `p(v)` 的最长后缀再拼接上 `a`——`f(p(v))` 可能没有标签为 `a` 的出边——但它会是某个后缀，我们可以通过跟随失败链接得到 `p(v)` 的所有后缀，并且我们希望选择最长的那个。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig33_HTML.png](img/490521_1_En_2_Fig33_HTML.png)

图 2-33

通过跳转父节点的失败链接来获取子节点的失败链接

为了设置节点 `v` 的失败链接，我们首先利用该节点的父节点会有一个失败链接这一事实，因此我们可以跳转到它所指向的节点 `f(p(v))`。如果在那里能找到一条与 `a` 匹配的出边，那么该出边末端的节点就是 `v` 的失败链接。我们拥有字典树中 `p(v)` 的最长后缀，并且必须将 `p(v)` 的一个后缀作为 `v` 的失败链接 `f(v)` 的初始序列。如果我们能用 `a` 扩展它，就得到了 `p(v)` 加上 `a` 的最长后缀，也就是字典树中 `v` 的最长后缀；参见图 2-33。如果我们无法扩展 `f(p(v))`，那么我们就取字典树中 `p(v)` 的下一个最长后缀 `f(f(p(v)))`，并在那里尝试，然后继续跟随失败链接，直到找到一个可以扩展的节点。如果我们以广度优先的方式处理节点，就能保证所有比 `v` 更靠近根节点的节点都已经设置好了它们的失败链接，因此 `f(p(v))` 以及所有 `f^n(p(v))` 都已设置，因为这些节点在字典树中位置更高；它们是 `p(v)` 的后缀，因此必然是更短的字符串，从而在字典树中位置更高。如果没有可以扩展的地方，那么唯一的选择就是将失败链接设置为根节点。

要实现字典树的广度优先遍历，我们需要一个队列结构。`pointer_queue` 数据结构可在附录中找到；你可以对其执行的操作与队列的预期一致，即它是一个先进先出的数据结构，`enqueue_pointer()` 将一个指针链接添加到队列尾部，`pointer_queue_front()` 返回队列头部元素，而 `dequeue_pointer()` 则移除队列中的第一个元素。当我们需要对字典树进行广度优先遍历时，需要在到达一个新节点时将该节点的所有兄弟节点加入队列，为此我们使用函数 `enqueue_siblings()`：

```
void enqueue_siblings(
struct pointer_queue *queue,
struct trie *siblings
) {
for (struct trie *s = siblings; s; s = s->sibling)
enqueue_pointer(queue, (void*)s);
}
```

要插入一个节点的所有子节点，你可以对其第一个子节点调用 `enqueue_siblings()`。

我们在处理广度优先遍历的函数 `compute_failure_link_for_node()` 中使用它。该函数创建并随后释放队列，插入根节点的子节点以启动遍历，然后只要队列中还有节点，就继续处理这些节点。

```
void compute_failure_links(
struct trie *trie
) {
// 如果已经设置了失败链接，我们不想重新计算它们。
if (trie->failure_link) return;
// 将根节点自身的失败链接设为自己。
trie->failure_link = trie;
struct pointer_queue *nodes = alloc_pointer_queue();
enqueue_siblings(nodes, trie->children);
while (!is_pointer_queue_empty(nodes)) {
struct trie *v =
(struct trie *)pointer_queue_front(nodes);
dequeue_pointer(nodes);
compute_failure_link_for_node(v, trie, nodes);
}
free_pointer_queue(nodes);
}
```

真正的工作是在 `compute_failure_link_node()` 中完成的——为特定节点设置失败链接和输出列表。正是在这里，我们搜索父节点的失败链接以找到一个可扩展的链接，并且也是在这里设置输出列表。

```
void compute_failure_link_for_node(
struct trie *v,
struct trie *root,
struct pointer_queue *queue
) {
// 广度优先遍历...
enqueue_siblings(queue, v->children);
if (is_trie_root(v->parent)) {
// 特殊情况：根节点的直接子节点应将根节点作为父节点。
v->failure_link = v->parent;
} else {
uint8_t label = v->in_edge_label;
struct trie *w = v->parent->failure_link;
struct trie *out = out_link(w, label);
while (!out && !is_trie_root(w)) {
w = w->failure_link;
out = out_link(w, label);
}
if (out) {
v->failure_link = out;
} else {
v->failure_link = root;
}
}
// 计算输出列表
if (v->string_label >= 0) {
v->output = new_output_link(v->string_label,
v->failure_link->output);
} else {
v->output = v->failure_link->output;
}
}
```

# Aho-Corasick算法

对于输出列表，请注意我们必须输出`v`的失败链接的输出链接中的所有字符串——这些字符串是`v`的后缀且带有字符串标签。如果`v`本身有字符串标签，我们也必须输出它，因此在这种情况下，我们将`v`的标签添加到列表前面；否则，我们直接取`f(v)`的输出。

在遍历中，我们使用了两个辅助函数：`is_trie_root()` 和 `new_output_link()`。我们之前见过 `is_trie_root()`，但没见过 `new_output_link()`。它看起来像这样：

```c
struct output_list *
new_output_link(
int label,
struct output_list *next
) {
struct output_list *link =
malloc(sizeof(struct output_list));
link->string_label = label;
link->next = next;
return link;
}
```

在释放字典树时，我们需要处理输出链接以及子节点和兄弟节点。不过，我们不需要扫描整个列表节点。输出列表是一个链表，但每个字符串标签最多只有一个链接，并且该链接与具有该标签的字典树节点相关联。我们不需要处理输出列表的其余部分，因为当它们对应的字典树节点被删除时，这些部分也会被处理。

```c
void dealloc_trie(
struct trie *trie
) {
// 深度优先遍历释放字典树。
if (trie->children) free_trie(trie->children);
if (trie->sibling) free_trie(trie->sibling);
if (trie->output && trie->string_label >= 0) {
free(trie->output);
}
}
```

当我们检查预处理阶段的运行时间时，我们假设字典树已经构建完成；如果你想将构建过程也考虑在内，只需将构建时间加入运行时间即可。构建字典树所需的时间等于其中所有字符串长度之和，即`O(m)`。构建失败链接可以在相同的时间内完成。

我们能否在线性时间内构建失败链接并不显而易见。对于深度为`d(v)`的每个节点`v`，原则上我们可以沿着`d(v)`个失败链接进行追踪，这会导致运行时间达到字典树节点数的平方。然而，这并不是一个紧界。为了理解这一点，考虑一个节点`v`以及到达它的路径。当我们计算失败链接时，我们采用广度优先的方式，但这里我们先考虑相当于深度优先遍历的情况。如果`v`的失败链接已设置，并且我们需要为`v`的子节点`w`计算失败链接，那么`f(w)`的节点深度最多比`f(v)`的节点深度大1。当我们计算`f(w)`时，我们可能会将失败深度减少若干步，但每次只能将其增加1。当我们沿着深度优先路径向下移动时，每一步最多可以将失败链接深度增加1，但我们减少的深度不能超过到目前为止增加的深度。因此，在这条路径上搜索后缀链接的总次数受限于该路径的深度。

## 带迭代器的算法

如果我们有一个全局的 `REPORT()` 函数（后续我们会避免使用它），那么搜索算法可以写成如下形式：

```c
void aho_corasick_match(
const uint8_t *x,
uint32_t n,
struct trie *patterns
) {
uint32_t j = 0;
struct trie *v = patterns;
while (j < n) {
struct trie *w = out_link(v, x[j]);
if (w) {
struct output_list *hits = w->output;
for (; hits != 0;
hits = hits->next) {
// 字符串 hits->string_label 结束于
// 索引 j。如果我们知道 hits->string_label
// 的长度，就可以报告其起始位置。
// 我们将在迭代器代码中实现这一点。
REPORT(hits->string_label, j);
}
v = w;
j++;
w = out_link(v, x[j]);
}
if (is_trie_root(v)) {
j++;
} else {
v = v->failure_link;
}
}
}
```

当然，我们不想要这种全局报告函数，也不想要回调函数。它们会让其他人难以使用我们的代码。我们再次希望使用迭代器。我们将用一个已经构建好的 trie 来初始化迭代器，以防算法的用户需要在多个字符串上使用该 trie 或用于其他目的，并且不希望每次都重新创建 trie。我们还需要知道模式长度，以便能够报告匹配的起始位置，而不是模式的结束位置。

```c
void init_ac_iter(
struct ac_iter *iter,
const uint8_t *x,
uint32_t n,
const uint32_t *pattern_lengths,
struct trie *patterns_trie
) {
assert(iter);
iter->x = x; iter->n = n;
iter->pattern_lengths = pattern_lengths;
iter->patterns_trie = patterns_trie;
iter->nested = true;
iter->j = 0;
iter->v = patterns_trie;
iter->w = 0;
iter->hits = 0;
// 此算法需要这些。
compute_failure_links(patterns_trie);
}
```

迭代器所需的资源都在迭代器外部管理，因此我们无需释放任何资源。

```c
void dealloc_ac_iter(struct ac_iter *iter)
{
// 空操作
}
```

用于递增迭代器的函数则更为复杂。算法中存在嵌套循环：一个外层循环遍历字符串`x`，然后是一个内层循环，通过失败链接在 trie 中进行匹配，接着还有另一个内层循环遍历输出列表。我们需要让迭代器能够停留在这些循环中的任何一个，并在递增迭代器时从同一个循环恢复执行。因此，迭代器有一个变量 `hits`，如果当前正在输出匹配结果，则该变量非空。我们检查它是否为空，如果不为空则返回一个匹配。我们使用迭代器中的另一个变量 `nested`，如果当前处于失败链接和匹配的内层循环中（即前面实现中的 `while (w)` 循环），则该变量为真。如果 `nested` 为真，我们从`w`获取出链，如果存在，则更新迭代器中的各个值，以便能够返回到循环的开头。为了重新启动循环，我们递归调用 `next_ac_match()`。如果不存在具有正确标签的出边，则应该退出内层循环，因此这里我们将 `nested` 设置为 false，并继续执行函数中处理外层循环更新的部分。在更新变量之后，我们再次通过递归调用来继续循环。编译器很可能会对递归调用进行尾调用优化，因此我们不会付出运行时性能代价，也无需担心栈空间耗尽。

```c
bool next_ac_match(
struct ac_iter *iter,
struct ac_match *match
) {
if (iter->hits) {
match->string_label = iter->hits->string_label;
// 我们使用模式长度来输出
// 匹配的起始位置，而不是结束位置。
match->index = iter->j -
iter->pattern_lengths[match->string_label];
iter->hits = iter->hits->next;
return true;
}
if (iter->nested) {
iter->w = out_link(iter->v, iter->x[iter->j]);
if (iter->w) {
iter->hits = iter->w->output;
iter->v = iter->w;
iter->j++;
iter->w = out_link(iter->v, iter->x[iter->j]);
return next_ac_match(iter, match);
} else {
iter->nested = false;
}
}
if (iter->j < iter->n) {
if (is_trie_root(iter->v)) {
iter->j++;
} else {
iter->v = iter->v->failure_link;
}
iter->nested = true;
return next_ac_match(iter, match);
}
return false;
}
```

## 时间复杂度分析

对于主算法的运行时间，我们可以采用与 KMP 算法类似的推理方式。我们从不减少`j`，而是每次匹配都增加它。我们从不将 trie 向左移动，而是在每次失配时将其向右移动。`j`和 trie 都不能超过`x`的末尾，因此运行时间为`O(n)`加上我们输出的匹配总数`z`，而`z`不是一个常数，所以总时间为`O(n + z)`。

## 比较

算法的理论分析是一回事，实际运行时间则是另一回事——而且是更重要的属性。我使用三种不同的字母表模拟了随机字符串：`EQUAL`（所有符号相同）、`DNA`（大小为 4 的字母表：A、C、G、T）以及完整的 8 位字符集。如果我们的分析（和实现）是正确的，那么朴素算法、BMH 和 BM 在 `EQUAL` 上应具有最坏情况复杂度，但当考虑随机字符串时，字母表越大，性能应该越好。其他算法无论字母表如何，都应以线性时间运行。这两类算法的相对性能取决于实现的复杂度。因此，请参考图 2-34。在该图中，我使用了 `m` = 200。这些线条是对时间测量值进行 loess 拟合的结果。行为符合预期：前三种算法在 `EQUAL` 字母表上表现不佳，但在 `DNA` 字母表上与其他算法相当。朴素算法稍快一些，因为它简单得多。对于随机字符串，BMH 和 BM 算法优于其他算法，其中 BM（两者中更复杂的一个）最快。对于最大的字母表，简单的朴素算法比 border 和 KMP 更快，而 BMH 和 BM 算法则快得多。

这些算法也依赖于 `m`，在图 2-35 中，你可以看到线性时间算法在不同 `m` 下的运行时间。在图 2-36 中，你可以看到最坏情况二次时间算法的相同情况。请注意，线性时间算法几乎不依赖于 `m`。预处理步骤存在一些依赖性，但非常微小。最坏情况二次时间算法同时依赖于 `n` 和 `m`。当我们固定 `m` 时，对于 `O(nm)` 算法，我们总是得到一条直线，但增长依赖于 `m`，正如我们所看到的。它们对于较小的 `m` 都更快，对于较大的字母表也更快（y 轴不在同一尺度上，以便你可以看到最快情况下的运行时间）。

你不太可能遇到真正的随机字符串，但基因组 DNA 数据足够接近，以至于运行时间会相同。自然语言几乎不是随机的，但已知 BMH 和 BM 在那里也表现出了亚线性性能。最佳算法取决于你的用例，但对于足够大的字母表，BM 和 BMH 很可能是好的选择。

你可以在 GitHub 上找到我用于实验的代码：[`https://github.com/mailund/stralg/blob/master/performance/match_search.c`](https://github.com/mailund/stralg/blob/master/performance/match_search.c)。

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig36_HTML.png](img/490521_1_En_2_Fig36_HTML.png)

图 2-36 不同 m 下最坏情况二次时间算法的性能

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig35_HTML.png](img/490521_1_En_2_Fig35_HTML.png)

图 2-35 线性算法对 m 的依赖性

![../images/490521_1_En_2_Chapter/490521_1_En_2_Fig34_HTML.png](img/490521_1_En_2_Fig34_HTML.png)

图 2-34 搜索算法的性能

脚注 1