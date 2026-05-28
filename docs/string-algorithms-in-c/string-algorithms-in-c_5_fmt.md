# 5. 近似搜索

我们并不总是满足于找到模式完全匹配的位置。有时，例如，我们可能希望找到某个单词的所有出现位置，并包含该单词拼写错误的情况。搜索“近似匹配”被称为近似搜索。我们将研究一种基于后缀树的方法和一种基于 BWT 的方法。考虑到上一章的实验结果，采用 BWT 方法而非后缀数组方法似乎有些奇怪，但这是有原因的：我们可以为 BWT 方法添加一个技巧，使其比精确搜索中最有效的后缀树解决方案更快。

## 局部比对与 CIGAR 表示法

近似匹配是指我们可以通过编辑键（`key`）使其在某个位置与目标匹配。可执行的操作包括：

*   **替换**：将一个字符替换为另一个字符
*   **插入**：插入一个字符
*   **删除**：删除一个字符

如果经过编辑的模式在某个位置匹配成功，我们就说可以在该位置*比对*该模式。其核心思想是：在概念上，我们将模式置于参考序列上近似匹配的位置，然后描述如何编辑参考序列以使其与模式一致——即，是更改参考序列中的某个字符（替换），删除参考序列中存在但模式中不存在的字符，还是插入模式中存在但参考序列中不存在的字符。

对于匹配和替换操作，模式与参考序列的字符上下对齐。插入字符时，我们在参考序列中用短横线表示（插入的字符与参考序列中的任何字符都不匹配，但此处是它应被插入的位置）。删除字符时，我们在模式中用短横线表示（如果未删除，该字符本应在此位置）。以下为两个示例：

```
AACTTTCTGAA
...TTAAAAAATTTCT-AACAACA...
*     *
AACTTTCTG-AA
...TGGAAAA-TTTCTGGAATGGAT...
*      *
```

第一个比对中有一个替换操作（A 应替换模式中的 C），以及一个插入操作（G，在比对序列中以短横线表示；该位置原本没有字符，但此处是必须插入的位置）。第二个比对中有一个插入操作（C，同样在下方序列中以短横线表示）和一个删除操作（G）。

这种比对方式也称为*局部*比对。*全局*比对则是编辑一个字符串以使其与另一个字符串的整个序列完全匹配。本书不讨论全局比对。

在报告近似匹配结果时，我们需要同时报告匹配的位置以及模式需要如何编辑才能实现匹配。直接报告比对结果并不方便，但我们可以报告模式所需的变换操作。例如，我们可以用字符串形式报告：`M` 表示匹配，`S` 表示替换，`I` 表示插入，`D` 表示删除。上述两个比对的操作为 `MMSMMMMMIMM` 和 `MMIMMMMMMDMM`。*CIGAR* 格式是这种操作序列的压缩形式。当出现连续相同操作时，它用操作次数加操作符表示。CIGAR 不区分 `M` 和 `S`；如果知道一个字符应位于另一个字符之上，我们总能判断是匹配还是替换。第一个比对的 CIGAR 为 `8M1I2M`，第二个为 `2M1I6M1D2M`。第一个 CIGAR 中有 8 个 `M`，而操作序列中只有两个 `M`，这是因为在 CIGAR 中 `M` 也用于表示替换。

在匹配模式时，我发现最简便的方法是先逐个收集每个变换步骤（即第一种格式），然后在完成后将其转换为 CIGAR 字符串进行报告。下面的 `edits_to_cigar()` 函数接收一个由字母表示编辑操作的字符串，并生成对应的 CIGAR 字符串：

```
static const char *scan(
const char *edits
) {
const char *p = edits;
while (*p == *edits)
++p;
return p;
}
void edits_to_cigar(
char *cigar_buffer,
const char *edits
) {
while (*edits) {
const char *next = scan(edits);
cigar_buffer = cigar_buffer + sprintf(
cigar_buffer, "%d%c",
(int)(next - edits), *edits
);
edits = next;
}
*cigar_buffer = '\0';
}
```

这段代码可能有点难懂。`sprintf()` 函数将内容写入 `cigar_buffer` 的开头，并返回写入字符串的长度。将该长度加到 `cigar_buffer` 上，我们就得到了下次调用 `sprintf()` 时继续写入的位置指针。表达式 `(int)(next - edits)` 给出了扫描过的字符数，而 `*edits` 则是重复该次数的操作。

```
cigar_buffer = cigar_buffer + sprintf(
cigar_buffer, "%d%c",
(int)(next - edits), *edits
);
```

## 暴力搜索法

进行近似匹配最直接的方法是：构造出与模式在特定编辑距离（即更改次数）内的所有字符串，然后进行精确搜索。我们将所有这些字符串称为模式的*编辑云*，并可以通过递归方式构造它们。

### 构建编辑云

从模式构建字符串和 CIGAR 的一种简单方法是递归处理三种操作（如果将匹配分为（实际）匹配和错配，则为四种操作）。假设我们已经处理了模式到某个点，例如，一个 `pattern_front` 指针。将修改后的字符串放入缓冲区，并有一个指针 `string_front` 指向下一个应添加字符的位置，同时将已进行的编辑操作放入另一个缓冲区，其中指针 `edit_fronts` 指向下一个应添加内容的位置。该情况如图 5-1 所示。

如果我们想向模式中添加一个插入操作，我们会跳过模式中的当前符号，不向字符串添加任何内容，但会在编辑操作中记录该操作。`pattern_front` 和 `edits_front` 会递增。如果你觉得在插入操作中不向字符串添加符号很奇怪，那么请记住，插入是我们为了将字符串转换为模式而执行的操作。我们在模式中跳过的符号正是我们插入到那里的符号。替换和匹配是相同的操作（除了替换会增加编辑距离）。我们向字符串添加一个字符，递增 `string_front`，递增 `pattern_front` 使其越过匹配或替换的字符，并在编辑缓冲区中记录该操作。对于删除操作，我们执行的操作与匹配几乎相同。我们向字符串添加一个字符，递增 `string_front`，并向编辑缓冲区添加一个 `D`。与匹配的区别在于我们不递增 `pattern_front`。我们插入到字符串中的字符在模式中被删除，因此我们应该从当前位置继续递归。

该思想在以下函数中实现；我将在代码清单之后解释 `at_beginning` 变量。

![../images/490521_1_En_5_Chapter/490521_1_En_5_Fig1_HTML.png](img/490521_1_En_5_Fig1_HTML.png)

图 5-1

用于构建编辑云的递归


```
void recursive_generator(
const uint8_t *pattern_front,
const uint8_t *alphabet,
// 避免初始删除。
bool at_beginning,
// 在此处写入编辑后的字符串。
uint8_t *string_front,
// 保存完整缓冲区的起始位置
// 以便我们可以报告字符串。
uint8_t *string,
// 我们在此处写入输出的 CIGAR。
char *cigar,
// 我们在此处构建编辑字符串。
char *edits_front,
// 并在报告时使用编辑缓冲区的起始位置
char *edits,
int max_edit_distance)
{
if (*pattern_front == '\0') {
// 没有更多模式需要匹配...
// 终止缓冲区并报告。
*string_front = '\0';
*edits_front = '\0';
edits_to_cigar(cigar, edits);
report(string, cigar);
} else if (max_edit_distance == 0) {
// 我们不能再进行编辑，因此只需将
// 模式移动到缓冲区并报告。
uint32_t rest = strlen((char *)pattern_front);
for (uint32_t i = 0; i < rest; ++i) {
string_front[i] = pattern_front[i];
edits_front[i] = 'M';
}
string_front[rest] = cigar[rest] = '\0';
edits_to_cigar(cigar, edits);
report(string, cigar);
} else {
// 递归
// 插入
*edits_front = 'I';
recursive_generator(pattern_front + 1,
alphabet,
false,
string_front, string,
cigar,
edits_front + 1, edits,
max_edit_distance - 1);
// 删除
if (!at_beginning) {
for (const uint8_t *a = alphabet; *a; a++) {
*string_front = *a;
*edits_front = 'D';
recursive_generator(pattern_front,
alphabet,
at_beginning,
string_front + 1,
string,
cigar,
edits_front + 1, edits,
max_edit_distance - 1);
}
}
// 匹配/替换
for (const uint8_t *a = alphabet; *a; a++) {
if (*a == *pattern_front) {
*string_front = *a;
*edits_front = 'M';
recursive_generator(pattern_front + 1,
alphabet,
false,
string_front + 1,
string,
cigar,
edits_front + 1, edits,
max_edit_distance);
} else {
*string_front = *a;
*edits_front = 'M';
recursive_generator(pattern_front + 1,
alphabet,
false,
string_front + 1,
string,
cigar,
edits_front + 1, edits,
max_edit_distance - 1);
}
}
}
}
```

我使用 `at_beginning` 变量来避免初始删除。我们很难避免许多编辑序列会导致相同的字符串，但我们知道所有以删除开始或结束的编辑操作，其字符串与不包含这些删除操作的编辑操作相同。每当我们到达模式的末尾时，我们报告结果，并且不会将可能的删除操作也作为结果添加。因此，终端删除自然被避免了。如果我们只在已经执行了插入或匹配操作后才执行删除，我们就可以避免初始删除。`at_beginning` 参数正是确保了这一点。

为了获得递归的迭代器版本，我们需要一个显式栈。栈帧将包含我们执行操作所需的信息以及关于要执行哪个操作的信息。我发现最简单的方法是使用四个操作：一个用于创建递归调用，另外三个用于插入、删除和匹配。栈帧如下所示：

```
enum edit_op {
RECURSE,
INSERTION,
DELETION,
MATCH
};
struct deletion_info {
char a;
};
struct match_info {
char a;
};
struct edit_iter_frame {
enum edit_op op;
// 我们要删除或匹配的字符
uint8_t a;
// 我们是否已经插入或匹配？
bool at_beginning;
// 缓冲区的指针
const uint8_t *pattern_front;
uint8_t *string_front;
char *cigar_front;
// 剩余编辑次数
int max_dist;
// 栈的其余部分
struct edit_iter_frame *next;
};
```

删除和匹配操作需要知道要向字符串添加哪个字符。在递归函数中，我们在递归调用之前将这些字符放入缓冲区。使用显式栈，我们需要遍历字母表来推送操作，如果我们只是更新字符串缓冲区，那么除了最后放入的字符外，所有其他字符都会被覆盖。相反，我们将字符记住在栈帧中，并在执行操作时将其添加到字符串中。

向栈中推送信息是直接的。

```
static struct edit_iter_frame *
push_edit_iter_frame(
enum edit_op op,
bool at_beginning,
const uint8_t *pattern_front,
uint8_t *string_front,
char *cigar_front,
int max_dist,
struct edit_iter_frame *next
) {
struct edit_iter_frame *frame =
malloc(sizeof(struct edit_iter_frame));
frame->op = op;
frame->at_beginning = at_beginning;
frame->pattern_front = pattern_front;
frame->string_front = string_front;
frame->cigar_front = cigar_front;
frame->max_dist = max_dist;
frame->next = next;
return frame;
}
```

一个迭代器将持有缓冲区的起始位置、一个用于将编辑字符串转换为 CIGAR 表示的 `cigar` 缓冲区，以及一个指向该帧下方栈剩余部分的指针。

```
struct edit_iter {
const uint8_t *pattern;
const char *alphabet;
uint8_t *string;
char *edits;
char *cigar;
struct edit_iter_frame *frames;
};
```

当我们初始化一个迭代器时，我们会分配所需的缓冲区。无论我们探索的最大编辑距离是多少，编辑操作的数量永远不会超过字符串长度的两倍。如果我们删除所有字符然后再插入它们，就会得到这个最大值，这是我们可以创建的最远距离的字符串。因此，这是我们所需缓冲区大小的一个上限。分配缓冲区后，我们将第一个递归推入栈中。

```
void init_edit_iter(
struct edit_iter *iter,
const uint8_t *pattern,
const char *alphabet,
int max_edit_distance
) {
uint32_t n = 2 * (uint32_t)strlen((char *)pattern);
iter->pattern = pattern;
iter->alphabet = alphabet;
iter->string = malloc(n); iter->string[n - 1] = '\0';
iter->edits = malloc(n);  iter->edits[n - 1] = '\0';
iter->cigar = malloc(n);
iter->frames = push_edit_iter_frame(
RECURSE,
true,
iter->pattern,
iter->string,
iter->edits,
max_edit_distance,

);
}
```


## 迭代编辑模式

当我们递增迭代器时，会检查是否已到达模式末尾或允许的编辑次数上限。无论哪种情况，我们都会报告一次匹配。如果未达到条件，则从当前帧执行操作，然后通过递归调用进入下一帧。关于该函数无需赘述；它紧密遵循了递归版本的逻辑。

```c
struct edit_pattern {
    const uint8_t *pattern;
    const char *cigar;
};
bool next_edit_pattern(
    struct edit_iter *iter,
    struct edit_pattern *result
) {
    if (iter->frames == 0) return false;
    // 弹出栈顶帧
    struct edit_iter_frame *frame = iter->frames;
    iter->frames = frame->next;
    const uint8_t *pattern = frame->pattern_front;
    uint8_t *buffer = frame->string_front;
    char *cigar = frame->cigar_front;
    if (*pattern == '\0') {
        // 没有更多模式需要匹配...
        *buffer = '\0';
        *cigar = '\0';
        edits_to_cigar(iter->cigar, iter->edits);
        result->pattern = iter->string;
        result->cigar = iter->cigar;
        free(frame);
        return true;
    } else if (frame->max_dist == 0) {
        // 无法再进行编辑，因此直接将模式移动到字符串并报告。
        uint32_t rest = (uint32_t)strlen((char *)pattern);
        for (uint32_t i = 0; i < rest; i++) {
            buffer[i] = pattern[i];
        }
        buffer[rest] = '\0';
        *cigar = '\0';
        edits_to_cigar(iter->cigar, iter->edits);
        result->pattern = iter->string;
        result->cigar = iter->cigar;
        free(frame);
        return true;
    }
    switch (frame->op) {
        case RECURSE:
            for (const char *a = iter->alphabet; *a; a++) {
                if (!frame->at_beginning) {
                    iter->frames = push_edit_iter_frame(
                        DELETION,
                        false,
                        frame->pattern_front,
                        frame->string_front,
                        frame->cigar_front,
                        frame->max_dist,
                        iter->frames
                    );
                    iter->frames->a = *a;
                }
                iter->frames = push_edit_iter_frame(
                    MATCH,
                    false,
                    frame->pattern_front,
                    frame->string_front,
                    frame->cigar_front,
                    frame->max_dist,
                    iter->frames
                );
                iter->frames->a = *a;
            }
            iter->frames = push_edit_iter_frame(
                INSERTION,
                false,
                frame->pattern_front,
                frame->string_front,
                frame->cigar_front,
                frame->max_dist,
                iter->frames
            );
            break;
        case INSERTION:
            *cigar = 'I';
            iter->frames = push_edit_iter_frame(
                RECURSE,
                false,
                frame->pattern_front + 1,
                frame->string_front,
                frame->cigar_front + 1,
                frame->max_dist - 1,
                iter->frames
            );
            break;
        case DELETION:
            if (frame->at_beginning) break;
            *buffer = frame->a;
            *cigar = 'D';
            iter->frames = push_edit_iter_frame(
                RECURSE,
                false,
                frame->pattern_front,
                frame->string_front + 1,
                frame->cigar_front + 1,
                frame->max_dist - 1,
                iter->frames
            );
            break;
        case MATCH:
            if (frame->a == *pattern) {
                *buffer = frame->a;
                *cigar = 'M';
                iter->frames = push_edit_iter_frame(
                    RECURSE,
                    false,
                    frame->pattern_front + 1,
                    frame->string_front + 1,
                    frame->cigar_front + 1,
                    frame->max_dist,
                    iter->frames
                );
            } else {
                *buffer = frame->a;
                *cigar = 'M';
                iter->frames = push_edit_iter_frame(
                    RECURSE,
                    false,
                    frame->pattern_front + 1,
                    frame->string_front + 1,
                    frame->cigar_front + 1,
                    frame->max_dist - 1,
                    iter->frames
                );
            }
            break;
    }
    free(frame);
    return next_edit_pattern(iter, result); // 递归...
}
```

当迭代器使用完毕后，我们需要移除栈中可能剩余的内容（以防我们在到达栈底之前停止迭代），并释放缓冲区。

```c
void dealloc_edit_iter(
    struct edit_iter *iter
) {
    struct edit_iter_frame *frame = iter->frames;
    while (frame) {
        struct edit_iter_frame *next = frame->next;
        free(frame);
        frame = next;
    }
    free(iter->string);
    free(iter->edits);
    free(iter->cigar);
}
```

一旦为某个模式创建了编辑云，你就可以使用任何你选择的确切模式匹配算法。然而，字符串的数量会随着最大编辑距离呈指数级增长。我们通常无法避免这一点；递归的本质就是如此。但如果我们能在探索编辑的同时进行搜索，就可以在确定无法进一步匹配模式时提前终止。利用后缀树和 BWT 搜索，我们正好可以做到这一点。

## 后缀树

如果我们在后缀数组中搜索近似匹配，可以通过中止递归搜索来停止搜索，前提是超过了允许的编辑次数。在我的实现中，初始化迭代器时，我会收集所有匹配命中的 CIGAR 和根节点。虽然可以一次迭代一个命中，但代码会变得难以阅读，因此我选择了这种方法。我还决定将搜索编写为递归函数。我预计模式不会很长，因此递归深度不会太深。如果递归深度成为问题，将递归栈替换为显式栈是很容易的。我将命中结果收集在两个向量中：一个保存存在命中的树的根节点，另一个保存用于该命中的 CIGAR。在存储命中结果时，我需要复制函数生成的 CIGAR，为此我使用了以下函数：

```c
uint8_t *str_copy(const uint8_t *x)
{
    uint32_t n = strlen((char *)x);
    uint8_t *copy = malloc(sizeof(uint8_t) * n + 1);
    strncpy((char *)copy, (char *)x, n);
    copy[n] = 0;
    return copy;
}
```

迭代器将持有后缀树，以便在需要时访问它。它还持有我们收集命中结果的两个向量。为了遍历命中结果，我们有一个标志 `processing_tree`，用于指示我们是否正在遍历树的过程中。最后，它持有一个索引，指示我们正在处理哪棵树，以及一个用于实际处理的叶子迭代器。

```c
struct st_approx_match_iter {
    struct suffix_tree *st;
    struct pointer_vector nodes;
    struct string_vector cigars;
    bool processing_tree;
    uint32_t current_tree_index;
    struct st_leaf_iter leaf_iter;
};
```

在搜索命中结果时，我们还需要三个字符串缓冲区——一个用于保存到目前为止的操作，一个指向该缓冲区起始位置的指针（用于在需要时从中构建 CIGAR），以及一个用于构建 CIGAR 的缓冲区。

# 后缀树近似匹配的实现

## 数据结构与初始化

```c
struct collect_nodes_data {
    struct st_approx_match_iter *iter;
    char *edits_start;
    char *edits;
    char *cigar_buffer;
};
```

迭代器的初始化紧密遵循了我们在上一节中使用的递归。一个区别是，我们使用指针 `x` 来查看当前正在处理的字符，并使用另一个指针 `end` 来表示边的末尾，从而在后缀树的边上进行搜索。我们还有一个指向模式当前位置的指针 `p`，以及一个指向编辑字符串当前位置的指针 `edits`。然后，我们有一个标志 `at_beginning`，用于指示我们是否已经看到插入或匹配操作，从而避免初始删除（类似于我们之前所做的）。最后，我们有一个计数器，用于跟踪剩余编辑操作的数量。

## 核心匹配函数

该函数应该相对容易阅读。如果到达构建后缀的字符串末尾，我们将终止搜索。

如果到达该点，我们知道无法继续匹配。如果没有剩余编辑操作，我们也会终止搜索。如果已到达模式末尾，我们通过将当前 CIGAR 和当前节点添加到向量中来报告结果。如果到达正在扫描的边的末尾，我们将从该节点的子节点继续搜索。如果前面讨论的情况都不适用，那么我们将使用不同的编辑操作进行递归。

```c
static void collect_approx_hits(
    struct collect_nodes_data *data,
    struct suffix_tree_node *v,
    bool at_beginning,
    const uint8_t *x, const uint8_t *end,
    const uint8_t *p,
    char *edits,
    int edits_left
) {
    struct suffix_tree *st = data->iter->st;
    // 我们需要知道这个值，以确保不会越过字符串末尾（访问不应访问的内存）。
    const uint8_t *string_end = st->string + st->length;
    if (x == string_end)
        return; // 不要越过缓冲区末尾。
    if (edits_left < 0) {
        // 我们使用了过多的编辑操作，因此无法匹配。
        return;
    }
    if (edits_left == 0 && x == end) {
        // 我们到达了模式串末尾，且没有剩余编辑操作：这是一个匹配。
        // 将匹配信息记录到迭代器中。
        string_vector_append(
            &data->iter->cigars,
            str_copy((uint8_t*)data->cigar_buffer));
        pointer_vector_append(
            &data->iter->nodes, (void *)v);
        return;
    }
    if (x == end) {
        // 边已耗尽：在子节点上递归。
        recurse_children(
            data, v,
            at_beginning,
            edits, p, edits_left);
        return;
    }
    if (edits_left == 0 && *x != *p) {
        // 无法再进行任何编辑操作，且至少需要一次替换。
        return;
    }
    // 递归
    int match_cost = *p != *x;
    *edits = 'M';
    collect_approx_hits(
        data, v,
        false,
        x + 1, end,
        p + 1,
        edits + 1,
        edits_left - match_cost,
    );
    if (!at_beginning) {
        *edits = 'D';
        collect_approx_hits(
            data, v,
            false,
            x + 1, end,
            p, edits + 1,
            edits_left - 1
        );
    }
    *edits = 'I';
    collect_approx_hits(
        data, v,
        false,
        x, end,
        p + 1, edits + 1,
        edits_left - 1
    );
}
```

## 子节点递归函数

我已将对节点子节点进行递归的代码移到了一个单独的函数中，如下所示：

```c
static void recurse_children(
    struct collect_nodes_data *data,
    struct suffix_tree_node *v,
    bool at_beginning,
    char *edits,
    const uint8_t *p,
    int max_edits
) {
    struct suffix_tree_node *child = v->child;
    while (child) {
        const uint8_t *x = child->range.from;
        const uint8_t *end = child->range.to;
        collect_approx_hits(data, child, at_beginning,
                            x, end, p, edits, max_edits);
        child = child->sibling;
    }
}
```

## 迭代器初始化

在初始化迭代器时，我们分配用于构建 CIGAR 的字符串以及用于收集匹配结果的向量，然后递归地收集匹配结果。我们还初始化了叶子迭代器。这个叶子迭代器的实例化并不用于任何实际用途——我们会在下一个函数中再次初始化它——但通过始终保持迭代器处于初始化状态，我们确保释放函数总能释放其中的资源。在初始化结束时，我们标记当前不处于遍历叶子的过程中——下一个函数的第一步将从第一棵树开始——并将当前树索引设置为零，以便下一个函数从那里开始。

```c
void init_st_approx_iter(
    struct st_approx_match_iter *iter,
    struct suffix_tree *st,
    const uint8_t *pattern,
    int edits
) {
    iter->st = st;
    uint32_t n = strlen((char *)pattern);
    struct collect_nodes_data data;
    data.iter = iter;
    data.edits_start = data.edits = malloc(2*n + 1);
    data.cigar_buffer = malloc(2*n + 1);
    init_pointer_vector(&iter->nodes, 10);
    init_string_vector(&iter->cigars, 10);
    collect_approx_hits(&data, st->root, true,
                        st->root->range.from, st->root->range.to,
                        pattern, data.edits, edits, 0);
    free(data.edits_start);
    free(data.cigar_buffer);
    // 我们仅初始化此迭代器以简化资源管理。
    // 除了解分配并立即重新初始化的情况外，
    // 我们始终保持此迭代器处于初始化状态。
    init_st_leaf_iter(&iter->leaf_iter, st, st->root);
    iter->processing_tree = false;
    iter->current_tree_index = 0;
}
```

## 匹配结果与迭代

对于每个匹配，我们要报告的信息是匹配位置和 CIGAR：

```c
struct st_approx_match {
    uint32_t pos;
    const char *cigar;
};
```

在递增迭代器时，我们检查是否处于叶子迭代过程中。如果不是，则需要选择下一棵树，或者在没有更多树时终止迭代。当我们有一棵树时，初始化叶子向量并标记当前正在处理一棵树。然后递归调用该函数以处理新情况。如果正在处理一棵树，则递增叶子迭代器。如果确实有更多树，则初始化叶子迭代器以处理下一棵树。递归调用以获取下一棵树并开始处理它。

## 迭代器操作

当迭代器被释放时，需要释放的资源包括节点向量、CIGAR 字符串和 CIGAR 向量，以及叶子迭代器。

```c
bool next_st_approx_match(
struct st_approx_match_iter *iter,
struct st_approx_match *match
) {
if (!iter->processing_tree) {
if (iter->current_tree_index == iter->nodes.used) {
return false;
}
dealloc_st_leaf_iter(&iter->leaf_iter);
init_st_leaf_iter(
&iter->leaf_iter, iter->st,
pointer_vector_get(
&iter->nodes,
iter->current_tree_index
)
);
iter->processing_tree = true;
return next_st_approx_match(iter, match);
} else {
struct st_leaf_iter_result res;
bool more_leaves =
next_st_leaf(&iter->leaf_iter, &res);
if (!more_leaves) {
iter->processing_tree = false;
iter->current_tree_index++;
return next_st_approx_match(iter, match);
} else {
uint32_t i = iter->current_tree_index;
match->pos = res.leaf->leaf_label;
match->cigar = (const char *)iter->cigars.data[i];
return true;
}
}
}
```

释放 `st_approx_match_iter` 结构的函数如下：

```c
void dealloc_st_approx_iter(
struct st_approx_match_iter *iter
) {
dealloc_pointer_vector(&iter->nodes);
for (uint32_t i = 0; i < iter->cigars.used; ++i) {
free(iter->cigars.data[i]);
}
dealloc_string_vector(&iter->cigars);
dealloc_st_leaf_iter(&iter->leaf_iter);
}
```

## Li-Durbin 算法

你可以采用与后缀树相同的方法进行 BWT 搜索——编写一个递归函数，在搜索过程中探索所有编辑操作，直到可用编辑操作无法继续匹配为止——但 Li-Durbin 算法在此基础上增加了一个新思路。他们为 BWT 搜索构建了一个额外的表格，用于提前终止搜索。该表格给出了匹配字符串剩余部分所需的最少编辑次数，如果当前编辑次数小于这个最小值，则递归停止。

BWT 搜索算法从模式串的末尾向开头处理。如果我们从反转后的字符串构建后缀数组，并从模式串的开头向末尾搜索，那么就能找到反转后的模式串在反转字符串中的位置。这一点不难理解。如果我们同时反转字符串和模式串并进行 BWT 搜索，就能在反转字符串中定位反转后的模式串。BWT 算法并不关心搜索的是否是反转字符串。按从头到尾的顺序处理模式串，会以与反转模式串并从尾到头处理时相同的顺序向算法提供字符。

通过从开头在反转字符串的后缀数组中搜索，我们可以判断模式串的前缀是否存在于原字符串中。反转后的模式串前缀存在于反转字符串中，当且仅当该前缀存在于原字符串中。这同样适用于模式串的任意子串。我们可以通过使用原始后缀数组从模式串末尾向开头搜索，或者使用反转字符串的后缀数组从开头向末尾搜索，来判断该子串是否存在于字符串中。在构建用于让 Li-Durbin 算法提前终止的表格时，我们关注的是前缀，因此我们将在反转字符串中从头到尾进行搜索。

其思路是构建一个表格，模式串中的每个索引对应一个条目，在每个索引处记录所需编辑次数的下界。我们在模式串中从左到右进行精确匹配搜索，在反转字符串中查找。每次遇到无法匹配的情况时，我们记录至少需要一次编辑才能匹配该前缀。然后，我们从反转字符串的完整范围和前缀中已到达的位置开始，继续搜索直到无法继续匹配。在那里，我们记录至少需要两次编辑。我们继续这个过程，直到处理完整个模式串。然后，当我们在模式串中从右到左进行近似匹配时，我们始终检查匹配模式串剩余部分（剩余前缀）所需的编辑次数。如果剩余的编辑操作不足以匹配模式串，我们就停止递归。

为了在反转字符串中搜索，我们在 `bwt_table` 数据结构中添加了一个来自反转字符串后缀的 `O` 表，并在初始化函数中添加了后缀数组。我们不使用独立的表格和初始化器，而是为反转字符串的后缀数组传入一个参数，该参数可以为空。如果为空，则不使用该表；如果不为空，则从中构建 `O` 表。

```
struct bwt_table {
struct remap_table  *remap_table;
struct suffix_array *sa;
uint32_t *c_table;
uint32_t *o_table;
uint32_t *ro_table;    // 新表格
uint32_t **ro_indices; // 新表格
};
#define RO(a,i)  (bwt_table->ro_indices[i][a])
void init_bwt_table(
struct bwt_table    *bwt_table,
struct suffix_array *sa,
struct suffix_array *rsa,
struct remap_table  *remap_table
) {
assert(sa);
uint32_t alphabet_size = remap_table->alphabet_size;
bwt_table->remap_table = remap_table;
bwt_table->sa = sa;
// ---- 计算 C 表 -----------------------------------
uint32_t char_counts[remap_table->alphabet_size];
memset(char_counts, 0, remap_table->alphabet_size * sizeof(uint32_t));
for (uint32_t i = 0; i length; ++i) {
char_counts[sa->string[i]]++;
}
bwt_table->c_table = calloc(remap_table->alphabet_size, sizeof(*bwt_table->c_table));
for (uint32_t i = 1; i alphabet_size; ++i) {
C(i) = C(i-1) + char_counts[i - 1];
}
// ---- 计算 O 表 -----------------------------------
// 该表的索引从 0 到 n，因此必须具有相应大小。
// Sigma x (n + 1)
uint32_t o_size = remap_table->alphabet_size *
(sa->length + 1) *
sizeof(*bwt_table->o_table);
bwt_table->o_table = malloc(o_size);
bwt_table->o_indices =
malloc((sa->length + 1) *
sizeof(*bwt_table->o_indices));
for (uint32_t i = 0; i length + 1; ++i) {
uint32_t *ptr = bwt_table->o_table +
alphabet_size * i;
bwt_table->o_indices[i] = ptr;
}
for (uint8_t a = 0; a alphabet_size; ++a) {
O(a, 0) = 0;
}
for (uint8_t a = 0; a alphabet_size; ++a) {
for (uint32_t i = 1; i length; ++i) {
O(a, i) = O(a, i - 1) + (bwt(sa, i - 1) == a);
}
}
// 新代码
if (rsa) {
bwt_table->ro_table = malloc(o_size);
bwt_table->ro_indices =
malloc((sa->length + 1) *
sizeof(bwt_table->ro_indices));
for (uint32_t i = 0; i length + 1; ++i) {
bwt_table->ro_indices[i] =
bwt_table->ro_table +
alphabet_size * i;
}
for (uint8_t a = 0; a alphabet_size; ++a) {
RO(a, 0) = 0;
}
for (uint8_t a = 0; a alphabet_size; ++a) {
for (uint32_t i = 1; i length; ++i) {
RO(a, i) = RO(a, i - 1) + (bwt(rsa, i - 1) == a);
}
}
} else {
bwt_table->ro_table = 0;
bwt_table->ro_indices = 0;
}
}
void dealloc_bwt_table(
struct bwt_table *bwt_table
) {
free(bwt_table->c_table);
free(bwt_table->o_table);
// 新代码
if (bwt_table->ro_table) free(bwt_table->ro_table);
if (bwt_table->ro_indices) free(bwt_table->ro_indices);
}
```

近似匹配迭代器如下所示：
```
struct bwt_approx_iter {
struct bwt_table *bwt_table;
const uint8_t *remapped_pattern;
uint32_t L, R, next_interval;
struct index_vector  Ls;
struct index_vector  Rs;
struct string_vector cigars;
uint32_t m;
char *edits_buf;
uint32_t *D_table;
};
```

它包含指向 `BWT` 表和（重映射后的）模式串的指针。递归搜索时需要用到这些。在遍历命中区间时，我们使用 `L`、`R` 和 `next_interval` 变量。找到的命中区间存储在 `Ls` 和 `Rs` 向量中，对应的 CIGAR 存储在 `cigars` 向量中。`m` 变量将包含模式串的长度。我们将用它来分配 CIGAR 字符串；它告诉我们这些字符串的最大可能长度。`edits_buf` 变量指向存储编辑操作的字符串的开头，`D_table` 变量保存用于提前终止搜索的 `D` 表。

在初始化近似匹配迭代器时，我们构建下界表，在代码中称为 `D`。仅当拥有反转字符串的后缀数组时才构建该表，因此如果愿意，也可以在不使用 `D` 表的情况下进行搜索。构建 `D` 表的方法如前所述。我们执行一次常规的 BWT 搜索，只不过是在 `ro_table` 后缀数组中从头到尾进行。我们一直搜索直到区间为空，然后记录需要再增加一次编辑。

在初始化函数中，我们还处理了命中结果的递归搜索。为了避免初始删除，我采用了不同的方法，仅用于展示另一种实现方式。我们在匹配和插入操作之后才调用递归，这样就不会出现需要处理初始删除的情况。

`void init_bwt_approx_iter(struct bwt_approx_iter *iter, struct bwt_table *bwt_table, const uint8_t *remapped_pattern, int max_edits)`
```
{
    // 为递归搜索初始化资源。
    iter->bwt_table = bwt_table;
    iter->remapped_pattern = remapped_pattern;
    init_index_vector(&iter->Ls, 10);
    init_index_vector(&iter->Rs, 10);
    init_string_vector(&iter->cigars, 10);

    if (bwt_table->ro_table) {
        // 构建 D 表。
        uint32_t m = (uint32_t)strlen((char *)remapped_pattern);
        iter->D_table = malloc(m * sizeof(uint32_t));
        int min_edits = 0;
        uint32_t L = 0, R = bwt_table->sa->length;
        for (uint32_t i = 0; i < m; ++i) {
            uint32_t new_L = C(remapped_pattern[i]) + O(remapped_pattern[i], L);
            uint32_t new_R = C(remapped_pattern[i]) + O(remapped_pattern[i], R);
            if (new_L >= new_R) {
                min_edits++;
                L = 0;
                R = bwt_table->sa->length;
            } else {
                L = new_L;
                R = new_R;
            }
            iter->D_table[i] = min_edits;
        }
    } else {
        iter->D_table = 0;
    }

    // 设置编辑缓冲区。
    uint32_t m = (uint32_t)strlen((char *)remapped_pattern);
    uint32_t buf_size = 2 * m + 1;
    iter->m = m;
    iter->edits_buf = malloc(buf_size + 1);
    iter->edits_buf[0] = '\0';

    // 开始搜索。
    uint32_t L = 0, R = bwt_table->sa->length; int i = m - 1;
    struct remap_table *remap_table = bwt_table->remap_table;
    char *edits = iter->edits_buf;

    // M 操作
    unsigned char match_a = remapped_pattern[i];
    // 从 1 开始遍历字母表，以排除哨兵字符。
    for (unsigned char a = 1;
         a < remap_table->alphabet_size;
         ++a) {
        uint32_t new_L = C(a) + O(a, L);
        uint32_t new_R = C(a) + O(a, R);
        int edit_cost = (a == match_a) ? 0 : 1;
        if (max_edits - edit_cost < 0) continue;
        if (new_L >= new_R) continue;
        *edits = 'M';
        rec_approx_matching(iter, new_L, new_R, i - 1,
                            1, max_edits - edit_cost,
                            edits + 1);
    }

    // I 操作
    *edits = 'I';
    rec_approx_matching(iter, L, R, i - 1, 0,
                        max_edits - 1, edits + 1);

    // 确保从第一个区间开始。
    iter->L = m; iter->R = 0;
    iter->next_interval = 0;
}
```

递归函数紧密遵循后缀树的递归逻辑。主要区别在于处理命中结果时的 CIGAR 构建方式。我们从模式末尾向开头搜索，因此编辑操作也按此顺序构建。要为匹配结果构建 CIGAR，必须先反转编辑操作，然后再构建 CIGAR。我们不能在编辑缓冲区内部反转编辑操作，因为这会影响到所有递归调用（缓冲区是共享的）。相反，我们分配一个新字符串，将编辑操作复制进去，反转它，然后计算 CIGAR 并将其存储到命中结果向量中。

```c
static void rec_approx_matching(
    struct bwt_approx_iter *iter,
    uint32_t L, uint32_t R, int i,
    int edits_left,
    char *edits
) {
    struct bwt_table *bwt_table = iter->bwt_table;
    struct remap_table *remap_table = bwt_table->remap_table;
    int lower_limit =
        (i >= 0 && iter->D_table) ? iter->D_table[i] : 0;
    if (edits_left < lower_limit) return;

    if (i < 0) {
        // 命中结果！
        index_vector_append(&iter->Ls, L);
        index_vector_append(&iter->Rs, R);
        // 提取编辑操作并反转。
        *edits = '\0';
        char *rev_edits =
            (char *)str_copy((uint8_t *)iter->edits_buf);
        str_inplace_rev((uint8_t*)rev_edits);
        // 从编辑操作构建 CIGAR。
        char *cigar = malloc(2 * iter->m);
        edits_to_cigar(cigar, rev_edits);
        // 释放反转后的编辑操作；现在不再需要。
        free(rev_edits);
        string_vector_append(&iter->cigars, (uint8_t *)cigar);
        return; // 此匹配路径处理完毕...
    }

    uint32_t new_L;
    uint32_t new_R;

    // M 操作
    unsigned char match_a = iter->remapped_pattern[i];
    // 从 1 开始遍历字母表，以排除哨兵字符。
    for (unsigned char a = 1;
         a < remap_table->alphabet_size;
         ++a) {
        new_L = C(a) + O(a, L);
        new_R = C(a) + O(a, R);
        int edit_cost = (a == match_a) ? 0 : 1;
        if (edits_left - edit_cost < 0) continue;
        if (new_L >= new_R) continue;
        *edits = 'M';
        rec_approx_matching(iter, new_L, new_R, i - 1,
                            edits_left - edit_cost,
                            edits + 1);
    }

    // I 操作
    *edits = 'I';
    rec_approx_matching(iter, L, R, i - 1,
                        edits_left - 1, edits + 1);

    // D 操作
    *edits = 'D';
    for (unsigned char a = 1;
         a < remap_table->alphabet_size;
         ++a) {
        new_L = C(a) + O(a, L);
        new_R = C(a) + O(a, R);
        if (new_L >= new_R) continue;
        rec_approx_matching(
            iter, new_L, new_R, i,
            edits_left - 1, edits + 1
        );
    }
}
```

该表达式检查是否可以使用 `D` 表。只有当我们尚未到达模式开头且 `D` 表已计算（仅当拥有反转字符串的后缀数组时才会计算）时，才能使用它。

```c
int lower_limit = (i >= 0 && iter->D_table) ?
                  iter->D_table[i] : 0;
```

当递增迭代器时，我们使用 `L` 和 `R` 变量来判断当前正在处理一个区间，还是应该移动到下一个区间。如果 `R` 小于 `L`，则当前区间为空，我们移动到下一个区间。如果没有剩余区间，则返回 `false` 以报告已遍历完所有匹配结果。如果当前处于一个区间内，则提取 `CIGAR` 和区间内的当前位置（由 `iter->L` 指向）。

# 使用 BWT 进行近似搜索

## 算法实现

以下是迭代器核心函数的实现代码。

```c
bool next_bwt_approx_match(
    struct bwt_approx_iter  *iter,
    struct bwt_approx_match *match
) {
    if (iter->L >= iter->R) { // 当前区间处理完毕
        if (iter->next_interval >= iter->Ls.used)
            return false; // 没有更多区间了
        // 开始下一个区间
        iter->L = iter->Ls.data[iter->next_interval];
        iter->R = iter->Rs.data[iter->next_interval];
        iter->next_interval++;
    }
    match->cigar =
        (char *)iter->cigars.data[iter->next_interval - 1];
    match->position = iter->bwt_table->sa->array[iter->L];
    iter->L++;
    return true;
}
```

当释放迭代器时，我们释放所有向量以及`D`表（如果已计算）。

```c
static void free_strings(
    struct string_vector *vec
) {
    for (int i = 0; i < vec->used; i++) {
        free(string_vector_get(vec, i));
    }
}
void dealloc_bwt_approx_iter(
    struct bwt_approx_iter *iter
) {
    dealloc_index_vector(&iter->Ls);
    dealloc_index_vector(&iter->Rs);
    free_strings(&iter->cigars);
    dealloc_string_vector(&iter->cigars);
    free(iter->edits_buf);
    if (iter->D_table) free(iter->D_table);
}
```

## 比较

本章中，我不会将基于编辑云的精确搜索与其他算法进行比较。能够构建编辑云有助于直观理解近似搜索，而将编辑云与精确搜索结合使用，是测试更复杂算法的绝佳方式。然而在实践中，当模式变大时，编辑云的规模会急剧膨胀，因此这种方法并不实用。相反，我将比较使用后缀树和 BWT（带与不带`D`表）的搜索效果。结果如图 5-2 所示。

我分别以最大编辑距离为 1、2 和 3 进行了实验（如图顶部所示）。使用的模式长度分别为 50、100 和 150（见 x 轴）。我们可以看到，对于较小的编辑距离，各算法之间差异不大，但运行时间的差异会随着编辑距离的增大而增加。不带`D`表的 BWT 方法最慢，其次是后缀树方法，最后是带`D`表的 BWT 方法。后者速度显著更快，如果你需要进行近似搜索，它应是你的首选。

当然，构建`D`表也需要额外开销。同时构建`O`表和`RO`表所需的时间大约是仅构建`O`表的两倍（见图 5-3）。不过，你只需构建一次这些表，而搜索可能进行数百万次，因此额外的构建时间可能不成问题。

你可以在以下链接找到我用于实验的代码：

[`https://github.com/mailund/stralg/blob/master/performance/bwt_search.c`](https://github.com/mailund/stralg/blob/master/performance/bwt_search.c)

[`https://github.com/mailund/stralg/blob/master/performance/bwt_construction.c`](https://github.com/mailund/stralg/blob/master/performance/bwt_construction.c)

![../images/490521_1_En_5_Chapter/490521_1_En_5_Fig3_HTML.png](img/490521_1_En_5_Fig3_HTML.png)

图 5-3：带与不带 `D` 表的 BWT 构建

![../images/490521_1_En_5_Chapter/490521_1_En_5_Fig2_HTML.png](img/490521_1_En_5_Fig2_HTML.png)

图 5-2：近似搜索算法比较