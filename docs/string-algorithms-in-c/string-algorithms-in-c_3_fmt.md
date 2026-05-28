# 3. 后缀树

后缀树是字符串算法中的基础数据结构。它通过字符串的所有后缀来捕捉字符串的结构，并以此结构作为许多算法的基础。我们仅将其用于搜索，在对被搜索字符串进行线性预处理后，它能实现对模式的线性搜索。

假设你已经列出了字符串 `$` 的所有后缀，其中包含哨兵字符 `$`（在 C 语言中，通常且在本章中始终为零）。哨兵字符在此处至关重要，你必须在后缀树中始终包含它。因此，我们拥有后缀 `$[0, n + 1]`、`$[1, n]`、`$[2, n]`、...、`$[n, n + 1]`，这些后缀显然包含了字符串的所有信息（第一个后缀就是整个字符串）。如果我们要在 `x` 中搜索模式 `p`，那么我们可以找到那些以 `p` 为前缀的后缀，即后缀 `$[j, n]` 满足 `p = $[j, j + m]`。逐个将 `p` 与所有后缀进行匹配效率不高，需要 `O(nm)` 时间，而且如果我们显式列出所有后缀，在此基础上还需要 `O(n²)` 的时间和空间。然而，如果我们构建一个所有后缀的字典树，就可以在 `O(m)` 时间内完成搜索。考虑图 3-1 中的字典树。它包含了字符串 `mississippi$` 的所有后缀。哨兵字符保证了叶子节点和后缀之间存在一一对应关系。要搜索一个模式，只需沿着字典树向下移动，直到出现不匹配或到达模式末尾。如果到达模式末尾，那么该点以下的叶子节点就是模式在字符串中出现的位置。例如，如果我们从根节点搜索字符串“ss”，就会到达图 3-1 中的白色节点。该节点在树中的叶子节点（2 和 5）就是“ss”在“`mississippi$`”中出现的位置索引，即索引 2 和 5。

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig1_HTML.png](img/490521_1_En_3_Fig1_HTML.png)

图 3-1：“mississippi”的后缀字典树

以标准方式（一次一个字符串）构建这个“后缀字典树”所需的时间与添加到字典树中的序列长度之和成正比，因此构建这个后缀字典树需要 `O(n²)` 的预处理空间和时间。后缀树是一种包含字符串所有后缀的树，但它利用了一组后缀中的结构，将空间和时间复杂度都降低到 `O(n + m)`。

## 压缩字典树和后缀表示

后缀树是一种包含所有后缀的字典树，但它是*压缩*的。这意味着我们并不将每个字符表示为字典树中的一条边，而是合并那些节点出度为 1 的边；参见图 3-2 左侧的树。^(²) 由于我们只有一个字符串，所有边都是该字符串的子序列，因此我们可以高效地将边字符串表示为字符串中的索引或指针。图 3-2 右侧的树展示了后缀树的实际表示。符号 `[i, j]` 表示从 `i` 到 `j`，包含 `i` 但不包含 `j`，即 `j` 是最后一个索引的下一个位置。

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig2_HTML.png](img/490521_1_En_3_Fig2_HTML.png)

图 3-2：后缀树：概念与实际

哨兵字符保证了字符串的后缀与后缀树的叶子节点之间存在一一对应关系。由于每个内部节点至少有两个子节点，节点总数不可能超过 `2n − 1`，边的数量也是如此，因此后缀树可以在 `O(n)` 空间内存储。

在实现中，我们不会使用索引，而是使用指向字符串的指针。这在许多情况下更为方便，并且我们总是可以通过指针减去字符串来获得索引。我们用一个 `range` 结构来表示边，并将其放入每个节点中。节点 `v` 中的 `range` 表示 `v` 与其父节点 `p(v)` 之间的边标签。

```c
struct range {
    const uint8_t *from;
    const uint8_t *to;
};

static inline uint32_t range_length(struct range r) {
    return (uint32_t)(r.to - r.from);
}
```

`range_length()` 是一个便捷函数，展示了如何从指针转换为长度，在这种情况下，它将是从 `r.to` 所指向字符串的偏移量。

在最简单的构造算法中，每个节点需要一个 `range`、一个 `sibling` 列表和一个 `child` 列表，如果节点是叶子节点，还需要一个 `suffix label`。在更高级的两种算法中，我们还需要一个 `parent` 指针和一个 `suffix link` 指针。`parent` 指针的作用不言自明，而 `suffix link` 指针将在本章后面介绍 McCreight 算法时解释。

有了节点所需的所有信息，结构如下所示：

```c
struct suffix_tree_node {
    uint32_t leaf_label;
    struct range range;
    struct suffix_tree_node *parent;
    struct suffix_tree_node *sibling;
    struct suffix_tree_node *child;
    struct suffix_tree_node *suffix_link;
};

static inline uint32_t edge_length(
    struct suffix_tree_node *n
) {
    return range_length(n->range);
}
```

`edge_length()` 函数只是另一个辅助函数，不出意外地，我们可以用它来获取通向该节点的边的长度。

我们可以使用根节点作为后缀树的类型——就像我们对字典树所做的那样——但通常我们需要访问构建树所用的字符串。所有边上都有指向字符串的指针，但在本章的一些算法中，我们需要将它们视为索引，这很容易通过将边的指针减去指向字符串的指针来实现。因此，我们使用一个 `suffix_tree` 结构，并在其中存储一个指向字符串的指针。

```c
struct suffix_tree {
    const uint8_t *string;
    uint32_t length;
    struct suffix_tree_node *root;
    struct suffix_tree_node_pool pool;
};
```

`pool` 变量用于高效地分配节点。我们拥有的节点数量有一个上限，因此我们可以为树预先分配一个节点池，而不是为每个节点使用 `malloc()` 和 `free()`。这加快了构建速度，并使释放树变得更容易——我们可以释放整个池，而不必遍历树来释放单个节点。

```c
struct suffix_tree_node_pool {
    struct suffix_tree_node *nodes;
    struct suffix_tree_node *next_node;
};
```

当我们需要一个新节点时，可以从节点池中获取。`new_node()` 函数根据后缀树（从中获取节点池）以及表示边标签的两个指针来构造一个节点。

```c
static struct suffix_tree_node *
new_node(
    struct suffix_tree *st,
    const uint8_t *from,
    const uint8_t *to
) {
    struct suffix_tree_node *v = st->pool.next_node++;
    v->leaf_label = 0;
    v->range.from = from;
    v->range.to = to;
    v->parent = 0;
    v->sibling = 0;
    v->child = 0;
    v->suffix_link = 0;
    return v;
}
```

此函数应保留在 `.c` 文件中，不作为公共接口的一部分。我们不希望用户随意插入节点。后缀树应通过构造算法来构建。

要释放后缀树，首先需要释放节点。这是一项简单的任务，因为我们拥有节点池，只需调用一次 `free()` 即可释放。

```c
void free_suffix_tree(struct suffix_tree *st) {
    // 不要释放字符串；我们不管理它。
    free(st->pool.nodes);
    free(st);
}
```

释放后缀树时，我们不应释放字符串。这是用户的责任，也是接口的一部分；字符串被声明为 `const`，并且我们将在所有构造算法中使用 `const` 字符串。

在分配新树时，我们分配 `struct` 来设置字符串和长度变量。然后分配用作节点池的数组。最后，创建一个根节点，并将其父节点设为其自身，后缀链接也设为其自身（暂时忽略后缀链接，稍后会讲到）。在构造树时添加根节点，可以使所有其他函数更易于编写，因为它们避免了处理节点为空时的特殊情况。

# 朴素构造算法

构建后缀树最简单的方法是将其视为一个字典树，并逐个插入字符串，从第一个后缀开始。由于树是压缩的，我们不能完全将其视为字典树，但可以在沿边扫描时逐个字符查看，实际上执行了与构建字典树相同的工作。这种朴素方法在 `naive_suffix_tree()` 函数中实现：

```
struct suffix_tree *naive_suffix_tree(
    const uint8_t *string
) {
    struct suffix_tree *st = alloc_suffix_tree(string);
    // 我们手动插入第一个后缀，以确保所有内部节点至少有一个子节点。
    // 否则，第一个后缀的根节点将是一个特殊情况，
    // 我们不希望在后续代码中处理它。
    struct suffix_tree_node *first =
        new_node(st, st->string, st->string + st->length);
    st->root->child = first;
    first->parent = st->root;

    const uint8_t *xend = st->string + st->length;
    for (uint32_t i = 1; i < st->length; ++i) {
        struct suffix_tree_node *leaf =
            naive_insert(st, st->root, string + i, xend);
        leaf->leaf_label = i;
    }
    return st;
}
```

首先，我们确保根节点至少有一条出边——否则，我们需要处理没有出边的情况，而这是我们将在所有其他函数中避免的特殊情况。将第一个后缀设置为根节点的第一个子节点（并将其父指针指向根节点）后，我们遍历所有剩余的后缀，并使用以下 `naive_insert()` 函数插入它们。该函数将返回代表该后缀的新叶子节点，并相应地设置其标签。

`naive_insert()` 函数接收后缀树、一个用于搜索的起始节点（在 `naive_suffix_tree()` 中为根节点），以及由起始指针（后缀 `i` 的起始位置为 `x + i`）和结束指针（在 `naive_suffix_tree()` 中为字符串的末尾）表示的字符串。

首先，`naive_insert()` 检查起始节点 `v` 是否有出边。如果没有，则此处应添加字符串，因此我们创建一个新节点，并使用 `insert_child()`（代码见下文）将其作为 `v` 的子节点插入。如果有出边，则沿边扫描。我们获取边区间起始位置的指针 `s`，并拥有指向待插入字符串起始位置的指针 `x`。只要 `s` 和 `x` 指向相同的字符，我们就沿边扫描；图 3-3 展示了沿边扫描如何映射到后缀树字符串中的区间扫描。在图中，变量 `from` 和 `to` 定义了所扫描边的区间，`s` 是边中已扫描到的位置，`x` 是待插入字符串中已扫描到的位置，`xend` 是待插入字符串的末尾。

如果发现不匹配，则需要将边一分为二，并添加一条指向叶子节点的边。我们使用本节稍后描述的 `split_edge()` 函数来完成此操作。如果到达边区间的末尾，则必须从边末端的节点 `w` 继续。我们通过递归调用来实现。

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig3_HTML.png](img/490521_1_En_3_Fig3_HTML.png)

图 3-3 通过在字符串中扫描来沿边扫描

```
static struct suffix_tree_node *
naive_insert(
    struct suffix_tree *st,
    struct suffix_tree_node *v,
    const uint8_t *x,
    const uint8_t *xend
) {
    // 查找与 *x 匹配的子节点。
    struct suffix_tree_node *w = find_outgoing_edge(v, x);
    if (!w) {
        // 没有匹配的出边，
        // 因此必须在此处插入。
        struct suffix_tree_node *leaf = new_node(st, x, xend);
        insert_child(v, leaf);
        return leaf;
    } else {
        // 有一条边可以继续走！
        const uint8_t *s = w->range.from;
        for (; s != w->range.to; ++s, ++x) {
            if (*s != *x) {
                struct suffix_tree_node *u =
                    split_edge(st, w, s);
                struct suffix_tree_node *leaf =
                    new_node(st, x, xend);
                insert_child(u, leaf);
                return leaf;
            }
        }
        // 成功走完这条边，因此从下一个节点继续。
        // 该调用是尾递归的，因此编译器通常会将其优化为循环。
        return naive_insert(st, w, x, xend);
    }
}
```

`find_outgoing_edge()` 函数的功能正如你所预期。它遍历节点的子节点，检查每条边的首字符是否与我们要查找的字符匹配，如果找到则返回该节点。如果遍历完所有子节点（即到达兄弟指针为 null 的节点），则返回 null。

```
static struct suffix_tree_node *
find_outgoing_edge(
    struct suffix_tree_node *v,
    const uint8_t *x
) {
    struct suffix_tree_node *w = v->child;
    while (w) {
        if (*(w->range.from) == *x) break;
        w = w->sibling;
    }
    return w;
}
```

向节点添加子节点最简单的方法是将其插入到链表结构的头部。然而，这会导致子节点列表按照插入边的顺序反向排序，从实际效果来看，相当于随机排序。在某些算法中，我们需要按字典序遍历树以查看后缀。如果我们按照子节点的起始符号对它们进行排序，那么只需进行深度优先遍历，对于每个节点，按照子节点列表中的顺序依次迭代即可。在正确位置插入子节点需要稍多一些工作，但除了一个特殊情况外，大部分操作都很直接。如果新子节点的符号小于第一个节点的符号，我们将子节点插入到头部。否则，我们遍历现有子节点，直到找到一个字母大于新子节点符号的节点，然后将子节点插入到该位置。如果到达最后一个节点（其兄弟指针为 null），则将新子节点追加到末尾。插入子节点后，必须记得将其父节点设置为添加它的节点。

```
static struct suffix_tree *
alloc_suffix_tree(
    const uint8_t *string
) {
    struct suffix_tree *st =
        malloc(sizeof(struct suffix_tree));
    st->string = string;
    uint32_t slen = (uint32_t)strlen((char *)string);
    st->length = slen + 1; // 我们使用 '\0' 作为哨兵。

    // 这是所有节点度数至少为 2 的树中节点的最大数量。
    // 当字符串为空时存在一种特殊情况——这通常只会在测试中发生，
    // 但无论如何还是需要考虑。
    // 在这种情况下，应该有两个节点而不是一个（根节点和一个子节点）。
    uint32_t pool_size = st->length == 1
        ? 2 : (2 * st->length - 1);
    st->pool.nodes =
        malloc(pool_size * sizeof(struct suffix_tree_node));
    st->pool.next_node = st->pool.nodes;

    st->root = new_node(st, 0, 0);
    st->root->parent = st->root;
    st->root->suffix_link = st->root;
    return st;
}
```

## 插入与删除操作

```c
static void insert_child(
    struct suffix_tree_node *parent,
    struct suffix_tree_node *child
) {
    // 分割边时需要用到此逻辑。
    if (!parent->child) {
        parent->child = child;
        return;
    }
    const char x = *child->range.from;
    struct suffix_tree_node *w = parent->child;
    if (x < out_letter(w)) {
        child->sibling = parent->child;
        parent->child = child;
    } else {
        // 找到 w，使得它是第一个出边字母大于新子节点字母的节点。
        while (w->sibling && x > out_letter(w->sibling))
            w = w->sibling;
        child->sibling = w->sibling;
        w->sibling = child;
    }
    child->parent = parent;
}
```

`out_letter()` 函数返回一条边的首字符：

```c
inline static char out_letter(
    struct suffix_tree_node *v
) {
    return *(v->range.from);
}
```

## 分割边的函数

最后，我们来看一下在不匹配时分割边的函数。考虑图 3-4，左侧是我们已经扫描过的边以及不匹配的位置。我们需要在不匹配的位置（即变量 `s` 指向的位置）分割这条边。因此，向下通往新节点的边必须从指针 `from` 到 `s`，而新节点下方的边必须从 `s` 到指针 `to`。我们将插入一个新的叶子节点作为新节点的第二条出边，该叶子节点在调用函数中必须从指针 `x` 到 `xend`，但在此函数中我们只分割边并创建新节点 `u`。另一条边在此函数外部添加。在 `split_edge()` 函数的实现中，节点 `w` 和 `s` 都是参数。我们从 `w` 的父指针获取节点 `v`，创建节点 `u`，并将其边的起点设置为 `w` 边的 `from`，终点设置为 `s`。现在 `u` 的父节点应为 `v`，其（目前唯一的）子节点应为 `w`。我们将 `w` 的起始位置更新为 `s`（它已经具有正确的终点），并更新节点的子节点和父节点指针。我们必须从 `v` 的子节点中移除 `w`——它现在是 `u` 的子节点——并将 `u` 作为 `v` 的新子节点插入。我们返回新节点，以便调用者可以将叶子节点作为其子节点插入。

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig4_HTML.png](img/490521_1_En_3_Fig4_HTML.png)

**图 3-4 分割一条边**

```c
static struct suffix_tree_node *
split_edge(
    struct suffix_tree *st,
    struct suffix_tree_node *w,
    const uint8_t *s
) {
    struct suffix_tree_node *v = w->parent;
    struct suffix_tree_node *u =
        new_node(st, w->range.from, s);
    u->parent = v;
    u->child = w;
    w->range.from = s;
    w->parent = u;
    remove_child(v, w);
    insert_child(v, u);
    return u;
}
```

`split_edge()` 的返回值是新节点，我们用它来添加新的叶子节点。如果这样做，我们只需要在分割边时使用 `s` 指针。我们无法从 `w` 边和指针 `s` 创建范围从 `x` 到 `xend` 的叶子节点边，因此如果我们希望 `split_edge` 同时插入叶子节点，则需要向函数传递更多参数。在 `naive_insert()` 中，我们已经知道 `x` 和 `xend`，因此我们在那里创建叶子节点并将其作为新节点的第二个子节点插入。这通过以下代码完成：

```c
struct suffix_tree_node *u = split_edge(st, w, s);
struct suffix_tree_node *leaf = new_node(st, x, xend);
insert_child(u, leaf);
```

## 移除子节点的函数

完成算法所需的最后一个函数是从节点的子节点列表中移除子节点。我们有三种情况：如果列表为空——在这种情况下，我们什么也不做。如果是第一个子节点——在这种情况下，我们将子节点列表更改为第一个兄弟节点，这也会移除该子节点。在最后一种情况下，节点位于列表中间的某个位置，因此我们遍历列表，如果找到该节点，则将其解除链接。

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig5_HTML.png](img/490521_1_En_3_Fig5_HTML.png)

**图 3-5 后缀数组和最长公共前缀数组**

```c
static void remove_child(
    struct suffix_tree_node *v,
    struct suffix_tree_node *w
) {
    if (!v->child) return;
    if (v->child == w) {
        v->child = w->sibling;
        w->sibling = 0;
    } else {
        struct suffix_tree_node *u = v->child;
        while (u->sibling) {
            if (u->sibling == w) {
                u->sibling = w->sibling;
                w->sibling = 0;
                return;
            }
            u = u->sibling;
        }
    }
}
```

## 后缀树与 SA 和 LCP 数组

在本节中，我们简要介绍两个特殊数组与后缀树之间的紧密关系。这些数组是下一整章的主题，但本节我们只考虑如何利用它们来构建后缀树。如果你列出字符串的所有后缀，然后对其进行排序（见图 3-5），*后缀数组*（SA）就是这种排序顺序下的后缀索引。*最长公共前缀*（LCP）数组是一个后缀与其在排序顺序中上一个后缀的最长公共前缀——即图 3-5 中带下划线的前缀。在本节中，我们将看到，我们可以在线性时间内从后缀树构建这些数组，也可以在线性时间内从这两个数组构建后缀树。

### 构建 SA 和 LCP 数组

如果我们按字母顺序对子节点进行深度优先遍历后缀树，我们将按排序顺序看到所有叶子节点，这一观察结果应该显而易见。因此，如果我们记录已看到的叶子节点数量，并用它来索引后缀数组，那么只需在遍历树时将叶子节点放入计数器的索引位置，即可构建后缀数组。

获取 LCP 数组则稍微复杂一些。如果我们设*分支长度*为从根节点向下到节点 `v` 所读取字符串的总长度，那么 `v` 的所有子节点将共享一个恰好为该长度的前缀。因此，如果我们遍历*除第一个子节点外的*所有子节点，我们将至少拥有这个最长公共前缀。子节点的子节点将共享更长的前缀，但我们可以通过递归来处理。第一个子节点的问题在于，虽然它与其他子节点共享该前缀，但它不与后缀数组中的前一个字符串共享该前缀。

请参考图 3-6。字母代表分支长度，数字代表树中的叶子节点。请注意，任何子树中最左侧的节点与其兄弟节点相比，其 LCP 值都更低。如果我们遍历树并记录向左共享了多少，我们就可以为每个叶子节点输出该数值。对于节点的第一个子节点，我们将这个左共享数值原封不动地向下传递到树中；而对于其余子树，我们则通过添加子节点父节点的边长度来更新该值。

接下来是算法的实现，我们使用以下结构来引用这两个数组，并记录下次遇到叶子节点时需要更新数组中的哪个索引。

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig6_HTML.png](img/490521_1_En_3_Fig6_HTML.png)

**图 3-6 分支长度与 LCP 数组**

```c
struct sa_lcp_data {
    uint32_t *sa;
    uint32_t *lcp;
    uint32_t idx;
};
```

在函数 `st_compute_sa_and_lcp()` 中，我们创建并初始化一个该结构的实例，然后调用递归函数 `lcp_traverse()`，以根节点作为输入节点，同时传入左共享分支长度和节点的分支长度。

`void st_compute_sa_and_lcp(struct suffix_tree *st, uint32_t *sa, uint32_t *lcp) { struct sa_lcp_data data; // 类型已在前文定义 data.sa = sa; data.lcp = lcp; data.idx = 0; uint32_t shared_depth = 0; uint32_t branch_depth = 0; lcp_traverse(st->root, &data, shared_depth, branch_depth); }`

在遍历过程中，每次遇到叶子节点时，我们都会更新 SA 和 LCP 数组；我们将共享的左深度传播给第一个节点，并在递归调用中使用当前节点的深度作为左深度和节点深度。

```c
static void lcp_traverse(struct suffix_tree_node *v, struct sa_lcp_data *data, uint32_t left_depth, uint32_t node_depth) {
    if (!v->child) {
        // 叶子节点
        data->sa[data->idx] = v->leaf_label;
        data->lcp[data->idx] = left_depth;
        data->idx++;
    } else {
        // 内部节点
        // 第一个子节点的处理方式应与其余子节点不同；
        // 它的分支深度不同，因为 LCP 是相对于 v 的前一个兄弟节点中
        // 上一个叶子节点的最后一个节点而言的。
        struct suffix_tree_node *child = v->child;
        uint32_t this_depth = node_depth + edge_length(v);
        lcp_traverse(child, data, left_depth, this_depth);
        for (child = child->sibling; child; child = child->sibling) {
            // 处理其余子节点
            lcp_traverse(child, data, this_depth, this_depth);
        }
    }
}
```

由于整个算法是一个深度优先遍历，并且在每个节点上执行常数时间操作，因此运行时间与树的大小相同，即 `O(n)`。

### 从 SA 和 LCP 数组构建后缀树

我们可以通过概念上对树进行深度优先遍历的同时构建它，从而从 SA 和 LCP 数组构建后缀树。我们插入后缀的顺序与朴素方法不同；我们按照后缀数组的顺序插入，因此先插入 `sa[0]`，然后插入 `sa[1]`，依此类推。插入第一个后缀时，我们添加一条从根节点到标记为 `sa[0]` 的叶子节点的边。然后我们分割该边以插入 `sa[1]` 和一条指向它的边。对于 `sa[2]`，我们从 `sa[1]` 开始，确定应该在何处断开一条边并插入新的叶子节点。这可以在通向 `sa[1]` 的边上，也可以在其上方的边上（见图 3-7），但不能在通向 `sa[0]` 的边上，因为 `sa[1]` 在字典序上小于 `sa[2]`，这意味着它必须位于通向 `sa[1]` 的边的右侧或上方。我们继续以这种方式插入 `sa[3]`、`sa[4]` 等，方法是首先向上移动树以找到它们应该插入的位置，然后插入新的叶子节点。你可以将其视为深度优先遍历。当你插入一个新的叶子节点时，你会向下进入递归（当然非常快，因为你只插入一条边），而当你向上移动树以找到要分割的边时，你实际上是从深度优先递归中返回。

![图 3-7: sa[2] 的可能放置位置](img/490521_1_En_3_Fig7_HTML.png)

该算法的主函数如下所示：

```c
struct suffix_tree *
lcp_suffix_tree(const uint8_t *string, uint32_t *sa, uint32_t *lcp) {
    struct suffix_tree *st = alloc_suffix_tree(string);
    uint32_t first_label = sa[0];
    struct suffix_tree_node *v =
        new_node(st, st->string + sa[0], st->string + st->length);
    v->leaf_label = first_label;
    st->root->child = v;
    v->parent = st->root;
    for (uint32_t i = 1; i < st->length; ++i) {
        v = lcp_insert(st, i, sa, lcp, v);
    }
    return st;
}
```

我们首先将 `sa[0]` 添加到树中，并将变量 `v` 设置为新的叶子节点。然后我们使用 `lcp_insert()` 迭代地添加剩余的叶子节点，该函数返回新插入的叶子节点。这个叶子节点被函数用作插入下一个叶子节点的起点。

对于执行繁重工作的函数 `lcp_insert()`，请参考图 3-8。如果我们位于 `sa[i-1]` 的叶子节点，并且它与 `sa[i]` 共享的最长前缀是 `lcp[i]`，那么新的叶子节点应该插入到从根节点到 `sa[i-1]` 路径上向下 `lcp[i]` 个符号的位置，或者从 `sa[i-1]` 叶子节点向上 `n-sa[i-1]-lcp[i]` 个符号的位置。我们可以从 `sa[i-1]` 向上搜索该距离，并在那里断开边（或者如果我们没有碰到边，则在一个节点中插入新的叶子节点）。

我们需要插入到通向叶子节点的新边上的指针是后缀中的 `lcp[i]`，即 `sa[i]+lcp[i]`，因为这是我们在共享了 `lcp[i]` 之后后缀剩余的部分；见图 3-9。我们不知道被断开的边上的指针在哪里，它们不一定在 `sa[i-1]`、`sa[i]` 或 `lcp[i]` 处，但我们会知道，根据我们开始向上爬边时还剩多少距离需要搜索，就能知道我们在边上向上爬了多远。如果我们称这个距离为 `length_up`，那么断开点的指针位于 `to-length_up`。

![图 3-8: sa[i-1]、lcp[i] 和后缀树之间的关系](img/490521_1_En_3_Fig8_HTML.png)

![图 3-9: 插入 sa[i] 时分割边](img/490521_1_En_3_Fig9_HTML.png)

基于之前的观察，实际实现起来就很简单了。我们从刚才的计算中得到需要向上移动的长度，然后获取需要攀爬的当前边的长度。接着，我们进入一个循环，该循环会让我们向上移动若干条边，直到我们一路遍历到插入点。在循环中，每次迭代，我们都从需要向上攀爬的长度中减去当前边的长度（毕竟我们刚刚向上移动了这么多），然后移动到父节点，并获取下一条边的长度。我们重复这个过程，直到遇到一条长度大于或等于下一条边的边，或者直到新的边长度为零。在第一种情况下，我们找到了边上的插入点；在第二种情况下，我们到达了一个节点，需要将新的叶子节点作为该节点的子节点插入。

```c
static struct suffix_tree_node *
lcp_insert(struct suffix_tree_node *v) {
    struct suffix_tree_node *new_leaf =
        new_node(st, st->string + sa[i] + lcp[i], st->string + st->length);
    new_leaf->leaf_label = sa[i];
    uint32_t length_up = st->length - sa[i-1] - lcp[i];
    uint32_t v_edge_len = edge_length(v);
    while ((length_up >= v_edge_len) && (length_up != 0)) {
        length_up -= v_edge_len;
        v = v->parent;
        v_edge_len = edge_length(v);
    }
    if (length_up == 0) {
        append_child(v, new_leaf);
    } else {
        struct suffix_tree_node *u =
            split_edge(st, v, v->range.to - length_up);
        // 将叶子节点追加到新节点
        // （该节点恰好有另一个子节点）。
        u->child->sibling = new_leaf;
        new_leaf->parent = u;
    }
    return new_leaf;
}
```

## McCreight 算法

这里有一个新函数 `append_child()`。它用于向子节点列表中添加一个子节点。虽然也可以用 `insert_child()` 函数实现，但这个方法更简单，因为我们知道要插入的边应该放在列表的末尾。

```c
static void append_child(
struct suffix_tree_node *v,
struct suffix_tree_node *w
) {
struct suffix_tree_node *child = v->child;
while (child->sibling) {
child = child->sibling;
}
child->sibling = w;
w->parent = v;
}
```

要理解运行时间是线性的，可以观察到我们构建树的过程本质上是一次深度优先遍历。我们不会在递归向下时遍历节点（这只会让运行时间更快），但每次我们向上移动树时，都对应于遍历中从递归返回。如果这一点不清楚，我鼓励你在纸上演练几个例子，直到你明白这是怎么回事。

另一种论证运行时间的方法是使用平摊分析，这与我们用于边界数组、KMP 和 Aho-Corasick 算法的方法类似。考虑我们开始一次迭代的叶子节点的深度，*v* 的节点深度为 *d*(*v*)。节点深度 *d*(*v*) 是从节点 *v* 到根节点的路径上的节点数量。当我们向上搜索时，我们会减少深度，但减少的量不会超过 *d*(*v*)。找到节点或边之后，我们可能会增加所有字典序小于当前插入后缀的节点的深度（当我们分割一条边时），或者保持它们不变（当我们向节点插入一个子节点时）。然而，当我们插入字典序更大的后缀时，我们永远不会再探索树的那个部分。我们会查看比该点更靠近根节点的节点和边，但我们永远不会再回到那个子树，因为算法中永远不会插入一个字典序更小的字符串。因此，我们可以忽略这些深度的增加，只考虑插入新叶子节点时深度的增加。这个增加量最多为 1。在每次迭代中，算法最多将深度增加 1（对于树的相关部分），而深度减少的量不会超过增加的量，因此，由于树中有 *O*(*n*) 个叶子节点，我们得到了线性运行时间。

如果我们使用 SA 和 LCP 数组来构建后缀树，但又需要后缀树来生成这些数组，这就成了一个循环问题。然而，我们将在下一章看到，我们可以在不使用后缀树的情况下，在线性时间内构建这些数组。我们还将看到，在下一节中，我们可以在没有这两个数组的情况下，在线性时间内构建后缀树。使用 SA 和 LCP 算法构建后缀树的一个好处是，当你预期会在一段时间内对同一个字符串进行多次搜索时，可以更容易地使用后缀树预处理字符串，然后将其序列化到文件中。这两个数组很容易写入字符串，而序列化树结构本身则意味着要保存一个带有指针的结构，并在从文件读取树时重建它们。

McCreight 算法允许我们在没有字符串本身之外的任何额外数据结构的情况下，在线性时间内构建后缀树。它按照后缀在字符串中出现的顺序插入后缀：*x*[0, *n*]$、*x*[1, *n*]$、……，这与朴素算法相同，不同之处在于它插入下一个后缀的速度比朴素算法更快。它像 SA 和 LCP 算法一样，跟踪最后插入的叶子节点，但它实现线性构建时间的两个技巧是不同的。从我们插入的最新叶子节点开始，我们使用一个指针跳转到树中其他位置的某个子树，下一个叶子节点应该插入到那里。然后，我们在该子树中搜索插入点，首先使用一种比朴素算法更快的搜索方法，然后使用朴素算法中的慢速扫描方法来搜索后缀的最后一部分。

在开始之前，我们需要定义一些术语和符号：任何后缀 *y* = *x*[*i*, *n*]$ 都可以分成两个可能为空的子串 *y* = `h(y)t(y)`，其中 `h(y)` 是与更长后缀 *x*[ *j*, *n*]$，*j* < *i* 的前缀匹配的最长字符串。这只是另一种说法，表示 `h(y)` 是插入后缀 *i* 时在树中向下走的距离，也就是说，它是树中我们需要为后缀 *i* 插入新叶子节点的位置。我们将这两个字符串称为后缀 *i* 的*头部* `h(y)` 和*尾部* `t(y)`。为方便起见，我们将使用 *i* 来表示后缀 *x*[*i*, *n*]$ 的字符串，即，如果 *y* = *x*[*i*, *n*]$，那么 `h(i)` = `h(y)` 且 `t(i)` = `t(y)`。

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig10_HTML.png](img/490521_1_En_3_Fig10_HTML.png)

图 3-10

通过找到头部并追加尾部来插入后缀 *i*

我们在朴素算法中所做的是从根节点开始，一个字符一个字符地搜索到后缀 *i* 将从现有树分叉出去的点，也就是说，我们搜索 `h(i)`，然后插入一个标签为 `t(i)` 的新叶子节点。我们使用朴素搜索算法，一次一个字符地搜索，当我们无法继续向下遍历树时，就找到了 `h(i)`。我们不需要插入那个字符串——根据定义，它已经在树中了——但我们需要一个新的叶子节点，以及后缀的剩余部分 `t(i)`，放在通向该叶子节点的边上；见图 3-10。在 McCreight 算法中，我们本质上做同样的事情，但我们利用后缀的结构来更快地搜索 `h(i)`。

对于一个字符串 *ay*，将其*后缀链接* `s(ay)` 定义为移除第一个符号后的字符串，即 `s(ay)` = *y*，对于空字符串有特殊情况 `s(ε)` = ε。如果 *v* 是树中的一个节点，并且 *ay* 是从根节点到 *v* 读取到的字符串，那么 `s(v)` 是从根节点向下读取时能找到 *y* 的节点。我们将在算法中看到，树中的所有节点都有一个后缀链接，该链接也是一个节点，因此我们可以将它们表示为从节点到节点的指针。跳转这些指针是 McCreight 算法的第一个技巧。

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig11_HTML.png](img/490521_1_En_3_Fig11_HTML.png)

图 3-11

后缀的头部长度大于或等于前一个后缀的后缀链接

首先，观察到 `s(h(i-1))` 是 `h(i)` 的一个前缀。考虑 `h(i-1)`。这个字符串表示当我们插入后缀 *i* − 1 时，在树中向下扫描直到发现不匹配所经过的距离。因此，存在一个更长的后缀 *k* < *i* − 1，其前缀与 `h(i-1)` 匹配，随后出现不匹配（可能存在与后缀 *i* − 1 匹配更长的字符串，但根据定义，在插入 *i* − 1 时这是最长的匹配）。现在考虑 `h(i)`。这是与已插入字符串前缀匹配的最长前缀。如果我们查看后缀 *k* + 1，会发现它将匹配 `s(h(i-1))`；参见图 3-11。因为至少匹配到后缀 *k* + 1 的这一点，所以 `s(h(i-1))` 必定是 `h(i)` 的一个前缀。如果我们只有后缀 *k* + 1 匹配到这一点，那么恰好有 `h(i)=s(h(i-1))`，但可能存在更长的字符串与后缀 *i* 的前缀匹配；毕竟，此后缀以不同字符开头，并且可能存在其他后缀也如此并匹配更长的前缀。无论如何，我们知道 `s(h(i-1))` 是 `h(i)` 的一个前缀。

如果我们有一个从 `h(i-1)` 指向 `s(h(i-1))` 的指针，那么我们可以跳过这个前缀，在搜索 `h(i)` 时直接越过它。本质上，这就是我们要做的，只不过在需要时我们并没有这个后缀链接。算法中的一个不变性将是：除了我们插入的最后一个叶节点的父节点可能没有后缀链接外，所有节点都有后缀链接。不必担心，我们可以做一些几乎同样好的事情。虽然 `h(i-1)` 可能没有后缀链接指针，但其父节点有 `p(h(i-1))` ↦ `s(p(h(i-1)))`。这个后缀链接也是 `h(i)` 的一个前缀。参见图 3-12。虚线箭头是我们保证拥有的指针，而点状箭头是我们希望拥有但可能没有的指针。

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig12_HTML.png](img/490521_1_En_3_Fig12_HTML.png)

图 3-12

头部、后缀链接及其“跳转指针”

算法的整体步骤如下：我们首先创建第一个叶节点并将其连接到根节点。之后，我们按顺序处理每个后缀，并获取我们插入的最后一个叶节点的父节点（图 3-13 和代码中的 `h(i-1)`）。作为算法的一个不变性，所有节点（*可能除了* `h(i-1)` *之外*）都将有一个后缀链接指针。在插入第一个叶节点后，这一性质显然成立。不过，根节点本身有一个后缀链接。我们在 `alloc_suffix_tree()` 中将根节点的后缀链接设置为指向自身，因此尽管我们需要在递增 *i* 时设置后缀链接以确保不变性，但此时它已经满足。

# 后缀树构建算法

从叶节点 `i - 1` 的父节点（代码和图 3-13 中称为 `v`）开始，我们调用一个函数 `suffix_search()`，该函数返回 `s(h(i - 1))`（代码中称为 `w`）。这就是 `v` 的后缀链接，因此我们设置该指针以确保循环下一次迭代的不变性。由于 `s(h(i - 1))` 是 `h(i)` 的一个前缀，因此 `h(i)` 字符串位于 `s(h(i - 1))` 的子树中的某处。所以我们需要从节点 `w` 开始进一步搜索。我们分两步完成。

首先，利用后缀链接跳转到 `s(p(h(i - 1)))`，然后从那里搜索 `w`。在搜索过程中（图中称为“扫描 1”），我们可以比朴素搜索更快地移动。我们知道从 `s(p(h(i - 1)))` 到 `s(h(i - 1))` 的字符串已经在树中，这意味着我们可以从一个节点跳到另一个节点，而不必沿着边逐个扫描。在每个节点处，我们需要找出哪条出边与 `s(h(i - 1))` 中的当前符号匹配，以选择后缀树中的正确路径，但在沿着边移动时我们不需要比较字符。我们不知道 `h(i)` 距离 `s(h(i - 1))` 有多远，因此在搜索的这一部分，我们需要使用朴素扫描（图中称为“扫描 2”）。`suffix_search()` 的细节将在下文描述。

![图 3-13 搜索后缀 i 的头部](img/490521_1_En_3_Fig13_HTML.png)

主函数的实现如下所示：

```
struct suffix_tree *
mccreight_suffix_tree(
const uint8_t *x
) {
struct suffix_tree *st = alloc_suffix_tree(x);
uint32_t n = st->length;
struct suffix_tree_node *leaf =
new_node(st, x, x + st->length);
leaf->parent = st->root; st->root->child = leaf;
leaf->leaf_label = 0;
for (uint32_t i = 1; i < n; ++i) {
// 获取 p(i-1) = h(i-1) = v 的后缀
struct suffix_tree_node *v = leaf->parent;
struct suffix_tree_node *w = suffix_search(st, v);
v->suffix_link = w;
// 使用朴素搜索查找剩余后缀的头部
if (leaf->parent != st->root) {
const uint8_t *y = leaf->range.from;
const uint8_t *z = leaf->range.to;
leaf = naive_insert(st, w, y, z);
} else {
// 从顶部开始搜索整个后缀
leaf = naive_insert(st, w, x + i, x + n);
}
// 继续处理下一个后缀
leaf->leaf_label = i;
}
return st;
}
```

对于图 3-13 中的“朴素搜索”和“扫描 2”，根据是否需要从根节点开始搜索，有两种情况。一般情况是当 `h(i - 1)` 非空时（这也意味着它不是根节点）。通过 `suffix_search()`，我们已经将 `h(i)` 搜索到了 `s(h(i - 1))` 这一点。我们需要继续搜索的字符串是 `t(i - 1)`（参见图 3-14 A）。我们搜索 `t(i - 1)` 是因为它使代码稍微简单一些，而且无论如何，这与我们从 `s(h(i - 1))` 向字符串末尾搜索时所要搜索的字符串是相同的（参见该图）。我们将继续搜索 `t(i - 1)`，直到出现不匹配，此时我们就找到了 `h(i)`。

![图 3-14 扫描 2 的几种情况](img/490521_1_En_3_Fig14_HTML.png)

如果 `h(i - 1)` 为空（即根节点），则我们不能从 `t(i - 1)` 开始搜索。字符串 `t(i - 1)` 是整个后缀 `x[i - 1, n]$`（参见图 3-14 B）。我们需要扫描整个后缀 `x[i, n]$` 来找到 `h(i)`。

现在，`suffix_search()` 函数负责为节点 `v` 找到 `s(v) = w`；参见图 3-13 和图 3-15。为此，它使用了两个操作：先向上移动到 `p(v)`，然后跳转到 `s(p(v))`，接着在“扫描 1”步骤中从那里搜索到 `w`。如果从 `p(v)` 到 `v` 的边上的边标签是从 `x` 到 `y` 的字符串（即，表示 `v` 的节点中的指针范围是从 `x` 到 `y`），那么在我们完成了父节点和后缀跳转之后，需要搜索的正是这个字符串。

根据 `v` 和 `p(v)` 在树中的位置，有四种情况；参见图 3-16。(A) 可能 `v` 是根节点。由于根节点的后缀就是它本身，因此 `w` 就是根节点，所以我们的函数可以直接返回它。(B) `v` 可能是根节点的子节点，其边标签只有一个字符。单个字符的后缀是空字符串，即根节点，因此我们同样可以返回根节点。(C) 另一种可能是 `v` 的父节点是根节点，但边标签较长，即从指针 `x` 到指针 `y` 的字符串。在这种情况下，我们必须从根节点开始搜索从 `x + 1` 到 `y` 的字符串，这里将 `x` 加 1 的原因与之前从根节点使用朴素算法搜索时必须加 1 的原因相同（参见前文）。最后，(D) 情况是 `p(v)` 不是根节点，因此我们可以分别沿着父节点和后缀链接指针，从 `v` 跳转到 `s(p(v))`。从这个点开始，我们必须搜索从 `x` 到 `y` 的字符串，因为这是 `p(v)` 和 `v` 之间缺失的字符串。

![图 3-15 后缀搜索的一般情况](img/490521_1_En_3_Fig15_HTML.png)

处理这四种情况的代码可以如下所示：

![图 3-16 查找节点 v 后缀的四种情况](img/490521_1_En_3_Fig16_HTML.png)

```
static struct suffix_tree_node *
suffix_search(
struct suffix_tree *st,
struct suffix_tree_node *v
) {
if (v == st->root) {
// 情况 A
return v;
} else if (v->parent == st->root
&& range_length(v->range) == 1) {
// 情况 B
return st->root;
} else if (v->parent == st->root) {
// 情况 C
const uint8_t *x = v->range.from + 1;
const uint8_t *y = v->range.to;
return fast_scan(st, st->root, x, y);
} else {
// 一般情况，情况 D
const uint8_t *x = v->range.from;
const uint8_t *y = v->range.to;
struct suffix_tree_node *w =
v->parent->suffix_link;
return fast_scan(st, w, x, y);
}
}
```

`fast_scan()` 函数处理算法中的“扫描 1”部分，顾名思义，它比用于“扫描 2”的朴素搜索更快。我们用一个节点和一个字符串范围来调用它。将这些参数称为 `v`、`x` 和 `y`。我们希望它返回节点 `v` 下方的节点 `w`，该节点的路径标签拼写出从 `x` 到 `y` 的字符串；如果该节点不存在，则创建这样一个节点（这样我们每次调用该函数时总能得到一个节点）。这与树中的朴素搜索行为相同，但我们将利用这一点：当我们使用 `fast_scan()` 时，我们用一个*已知*存在于节点 `v` 下方树中的字符串来调用它。这是由观察结果 `s(h(i - 1))` 是 `h(i)` 的前缀所保证的。如果我们知道一个字符串在树中，我们就不需要将边上的每个符号都与它进行比较。如果我们知道要沿着哪条边走，就可以直接从一个节点跳到下一个节点。这就是 `fast_scan()` 所做的。^(⁴)

设`w`是边末端的节点，该边的第一个字母与我们正在搜索的第一个符号匹配，并设`s`和`t`是定义从`v`到`w`的边标签的指针。设`n`为字符串的长度，`n` = `t` − `s`，并设`z` = `x` + `n`，也就是说，`z`是我们将`x`向前移动`v`到`w`边的长度后到达的点。

对于`fast_scan()`，根据从`s`到`t`的字符串与从`x`到`y`的字符串的比较结果，我们有三种情况；参见图 3-17。(A) 两个字符串可能完全匹配。这意味着我们已经找到了要搜索的字符串，因此可以返回`w`。(B) 从`x`到`y`的字符串可能比从`s`到`t`的字符串短——我们可以通过`z` < `y`来识别这种情况。在这种情况下，我们需要为`x`到`y`字符串的结束位置创建一个新节点，并返回这个新节点，即图中的节点`u`。最后，(C) 从`x`到`y`的字符串可能比从`s`到`t`的字符串长。如果是这种情况，我们需要从节点`w`开始，递归地搜索`x`到`y`的剩余部分，即从`z`到`y`的字符串。

实现可以如下所示：

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig17_HTML.png](img/490521_1_En_3_Fig17_HTML.png)

图 3-17

快速扫描的几种情况

```
static struct suffix_tree_node *
fast_scan(
struct suffix_tree *st,
struct suffix_tree_node *v,
const uint8_t *x,
const uint8_t *y
){
// 找到与 *x 匹配的子节点。
struct suffix_tree_node * w = find_outgoing_edge(v, x);
assert(w); // 当我们搜索后缀时，这里必须存在
// 沿着边向下跳转。
uint32_t n = edge_length(w);
const uint8_t *z = x + n;
if (z == y) {
// 找到了我们应该结束的节点。
return w; // 我们完成了。
} else if (z > y) {
// 我们在到达末端节点之前就停止了，所以
// 需要分割这条边。
// 我们需要在距离 s 为 k 的位置分割边 v 到 w（标签为 [s,t]）
//
//       |---n----|
//     v o--------o w (s,t)
//     x *---*----* z
//           y
//       |-k-|
//
uint32_t k = (uint32_t)(y - x);
assert(k > 0);
const uint8_t *s = w->range.from;
const uint8_t *split_point = s + k;
return split_edge(st, w, split_point);
} else {
// 我们成功通过了这条边，
// 所以从下一个节点继续。
// 这个调用是尾递归的，
// 所以编译器会将其优化为循环。
return fast_scan(st, w, z, y);
}
}
```

快速扫描中的第二种情况，即我们分割一条边时，会留下一个只有一个子节点的节点，这违反了后缀树的不变性。这应该让我们担心，但这不是问题，因为我们在快速扫描之后立即使用朴素插入进行搜索。这个朴素搜索会在现有边上发现不匹配，并在节点`u`的出边上插入`t(i)`，从而使树恢复到满足不变性的状态。

为了理解这一点，请参见图 3-18。根据定义，`h(i − 1)`是在出现不匹配之前后缀`i − 1`的最长前缀，因此必须存在某个更长的后缀`k < i − 1`，它与`h(i − 1)`共享前缀，然后出现不匹配。设不匹配处的符号对于后缀`i − 1`是`a`，对于后缀`k`是`b`。当我们插入后缀`i`时，后缀`k + 1`一定已经被插入。后缀`k + 1`和`i`共享前缀`s(h(i − 1))`，并且`k + 1`中`s(h(i − 1))`之后的下一个字符是`b`。由于我们分割了一条边，因此从这个点继续的只有一个符号，我们必须得出结论：我们分割边之后的那个符号一定是`b`。由于`t(i − 1)`——即我们在调用`fast_scan()`之后将要搜索的字符串——以符号`a`开头，我们将立即遇到不匹配，并得出结论：`s(h(i − 1))`确实就是`h(i)`。

为了分析 McCreight 算法的运行时间，我们将其分为三个部分：(1) 跳转到父节点然后跳转到父节点的后缀时所做的总工作量，(2) 使用`fast_scan()`处理“扫描 1”时所做的总工作量，以及 (3) 使用`naive_insert()`处理“扫描 2”时所做的总工作量。

在这三部分中，(1) 很容易处理。对于插入的每个叶子节点（共有`n`个），我们沿着两个指针移动，这需要常数时间，因此 (1) 的时间复杂度为`O(n)`。

对于（2），我们将使用摊销论证。令`d(v)`为节点`v`的节点深度，即从根节点到`v`的路径上的节点数。移动到`v`的父节点`p(v)`时，深度最多减少 1。如果`v`是根节点（其父节点为自身），则`d(p(v)) = d(v)`，否则`d(p(v)) = d(v) − 1`。沿着后缀指针移动也只会使深度减少 1。考虑图 3-19。对于从根节点向下到`v`的每条路径，我们会看到多个节点，每个节点都有一个后缀链接（在算法中，节点`h(i − 1)`可能没有后缀链接，但我们从不从这个节点跳转，因此这对论证没有影响）。在下文中，我们将论证这些后缀链接中的每一个都是唯一的。在一般情况下，即图 3-19 中的 (A)，这意味着`d(s(v)) = d(v)`。(B) 一个例外情况是路径上的第一条边只有一个符号作为其标签。在这种情况下，第一个节点的后缀是根节点，且`d(s(v)) = d(v) − 1`。

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig19_HTML.png](img/490521_1_En_3_Fig19_HTML.png)

图 3-19

路径与后缀链接路径之间的关系

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig18_HTML.png](img/490521_1_En_3_Fig18_HTML.png)

图 3-18

在快速扫描中分割一条边

现在，为了理解后缀链接节点的唯一性，回顾一下树中的所有节点都对应至少一个后缀的前缀，并且同一路径上的节点中，深度最小的节点将是另一个节点的前缀。令`k`为节点`v[i]`和`v[i−1] = p(v[i])`的这样一个后缀；见图 3-20。由于`v[i−1]`和`v[i]`是不同的节点，它们之间的边标签`y`是非空的。如果我们现在看后缀`k + 1`，我们得到的是`v[i−1]`和`v[i]`的后缀，它们也被非空字符串`y`分隔开；因此，它们必须是不同的节点。

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig20_HTML.png](img/490521_1_En_3_Fig20_HTML.png)

图 3-20

后缀链接的唯一性

在（2）的每次迭代中，指针会跳转，从而使深度最多减少 2；之后，“扫描 1”（或快速扫描）会使深度增加若干节点。然而，深度增加不会超过`O(n)`——因为根本没有足够长的路径。总的来说，深度可以增加`O(n)`，再加上算法中深度减少的次数（其上限为`O(n)`）。因此，我们在（B）上花费的总时间是线性的。

最后，对于（C），考虑从`h(i − 1)`搜索`h(i)`。首先，我们跳转到`s(p(h(i − 1)))`，然后快速扫描到`s(h(i − 1))`，最后慢速扫描到`h(i)`。当我们插入`h(i + 1)`时，我们跳转并快速扫描到`s(h(i))`。如果你将这些索引视为我们构建后缀的字符串中的索引，而不是树中的节点，你会发现我们总是从一个头部慢速扫描到另一个头部，也就是说，在插入`h(i)`时，我们从`h(i − 1)`慢速扫描到`h(i)`；在插入`h(i + 1)`时，我们从`h(i)`慢速扫描到`h(i + 1)`，依此类推；见图 3-21。这些区间不重叠，并且在每次迭代中，我们将慢速扫描起始位置的指针向右移动。因此，我们在“扫描 2”上花费的总时间为`O(n)`。

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig21_HTML.png](img/490521_1_En_3_Fig21_HTML.png)

图 3-21 慢速扫描（扫描 2）的时间消耗

# 使用后缀树进行搜索

为了在字符串`x`的后缀树中搜索模式`p`，我们使用之前见过的朴素插入策略。我们沿着树中的边向下扫描，直到找到模式或发现不匹配。如果是前者，那么该边或命中节点下的子树中的叶子，就是`x`中`p`出现的位置。下面的函数实现了这一点。这里模式以空字符结尾，就像 C 字符串一样，但不要将此空字符与`x$`中的哨兵混淆。如果我们到达字符串末尾，就会有一个空字符，这就是它的用法。该函数不直接给出模式匹配的位置。它给出最小的子树，其中模式与该子树的路径标签匹配。该子树中的所有叶子都是可以在`x`中找到模式的位置。

该函数从节点`v`开始搜索`p`。如果`p`为空，则我们在节点`v`处匹配成功，并返回该节点。否则，我们找到出边（通向节点`w`的边），其第一个符号与`p`的第一个符号匹配——`p`可能就在这条边及其子树中找到。如果没有匹配的出边，则无法匹配，我们返回空指针表示这一点。假设我们确实有一条边可以扫描。然后我们将`s`设置为其起点，`t`设置为其终点。我们沿着边向下扫描的方式是递增`s`和`p`，并比较它们指向的内容。这意味着当我们运行算法时，`p`不是我们正在搜索的原始模式，而是一个指向模式中已匹配位置的指针。类似地，`s`是一个指向边中已匹配位置的指针；见图 3-22。如果我们到达模式的末尾，即`p`指向终止字符串的空符号，则匹配成功。尽管图 3-22 显示了`x`中模式匹配的一个子串（即边标签的子串），但模式也会在以`w`为根的子树中的所有其他叶子处匹配，因此我们返回这个节点。如果我们在`s`和`p`之间发现不匹配，则字符串中没有匹配，我们返回空指针。重要的是，在检查`s`和`p`处的字符是否不匹配之前，我们先测试字符串`p`是否结束。如果`p`指向终止符号而`s`没有，那么在字符串比较中会出现不匹配，但我们希望这是一个完全匹配。如果我们到达边的末尾但模式尚未耗尽，则从`w`开始递归继续搜索。模式指针已经递增到模式中应继续搜索的位置，递归继续搜索。大多数编译器会将尾递归转换为循环，因此递归带来的运行时开销很小。

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig22_HTML.png](img/490521_1_En_3_Fig22_HTML.png)

图 3-22 搜索模式时沿边扫描

```c
static struct suffix_tree_node *
st_search_internal(
    struct suffix_tree *st,
    struct suffix_tree_node *v,
    const uint8_t *p
) {
    if (*p == '\0')
        // 我们从空字符串开始搜索，
        // 因此必须已经位于正确的节点。
        return v;
    // 找到与 *x 匹配的子节点。
    struct suffix_tree_node *w = v->child;
    while (w) {
        if (*(w->range.from) == *p) break;
        w = w->sibling;
    }
    if (!w) return 0; // 模式不在此处。
    // 我们有一条边需要跟随！
    const uint8_t *s = w->range.from;
    const uint8_t *t = w->range.to;
    for (; s != t; ++s, ++p) {
        if (*p == '\0') return w; // 模式结束
        if (*s != *p)   return 0; // 不匹配
    }
    // 我们成功通过了这条边，
    // 因此从下一个节点继续。
    return st_search_internal(st, w, p);
}
```

要在整个树中搜索，我们需要从根节点开始搜索，这正是`st_search()`所做的：

```c
struct suffix_tree_node *
st_search(
    struct suffix_tree *st,
    const uint8_t *p
) {
    return st_search_internal(st, st->root, p);
}
```

## 叶子迭代器

实现树的深度优先遍历以提取匹配的索引并不困难，但对用户而言，迭代器更易于使用，这也是我们在上一章匹配算法中使用它们的理由。迭代器可能难以实现，但为了提升代码的可用性，这样做是值得的。然而，深度优先遍历的迭代器比上一章中看到的更复杂，因为深度优先遍历本质上是递归的，这意味着我们需要一个栈，而对于迭代器，我们需要一个显式的栈。显式栈还能解决另一个问题。树的递归遍历可能产生很深的递归栈，并可能超出可用的栈空间。

实现栈的一种简单方法是使用链表，我们将帧推入链表前端，并从前端弹出（自然如此）。我们的递归是针对节点的，因此我们将节点放入栈帧中。

```c
struct st_leaf_iter_frame {
    struct st_leaf_iter_frame *next;
    struct suffix_tree_node *node;
};

static struct st_leaf_iter_frame *
new_frame(struct suffix_tree_node *node)
{
    struct st_leaf_iter_frame *frame =
        malloc(sizeof(struct st_leaf_iter_frame));
    frame->node = node;
    frame->next = 0;
    return frame;
}
```

迭代器包含一个栈，迭代的结果是叶子节点。

```c
struct st_leaf_iter {
    struct st_leaf_iter_frame *stack;
};

struct st_leaf_iter_result {
    struct suffix_tree_node *leaf;
};
```

当我们从一个节点（我们希望遍历的树的根节点）初始化一个新的迭代器时，我们将该节点放入一个帧中，并将该帧作为链表。当节点为空时，即树为空，这是一种特殊情况。此时我们将栈留空。这样，我们就不必担心包含空节点的帧，并且空栈是迭代完成的明显标志。

```c
void init_st_leaf_iter(
    struct st_leaf_iter *iter,
    struct suffix_tree *st,
    struct suffix_tree_node *node
) {
    if (node) iter->stack = new_frame(node);
    else iter->stack = 0;
}
```

如果释放迭代器时栈始终为空，我们就不需要做任何事，但情况可能并非如此。在这种情况下，我们需要释放栈中的所有帧。

```c
void dealloc_st_leaf_iter(
    struct st_leaf_iter *iter
) {
    struct st_leaf_iter_frame *frame = iter->stack;
    while (frame) {
        struct st_leaf_iter_frame *next = frame->next;
        free(frame);
        frame = next;
    }
}
```

毫不意外，真正的工作是在`next_st_leaf()`中完成的。在这里，我们遵循递归会采取的步骤。如果栈中有帧，我们就获取下一个帧。如果帧中的节点有子节点，则它不是叶子，因此我们将它的子节点推入栈中（我们稍后会介绍`reverse_push()`以及为什么需要它）。如果它是叶子，我们释放该帧并返回它。如果它不是叶子，我们也会释放该帧——就在函数中几行之后——并弹出栈中的下一个帧。

```c
bool next_st_leaf(
    struct st_leaf_iter *iter,
    struct st_leaf_iter_result *res
) {
    struct st_leaf_iter_frame *frame = iter->stack;
    while (frame) {
        // 弹出帧。
        iter->stack = frame->next;
        struct suffix_tree_node *node = frame->node;
        if (node->child) {
            // 我们必须以相反的顺序推入，以进行中序深度优先遍历。
            reverse_push(iter, node->child);
        } else {
            // 叶子
            // 清理并返回结果
            free(frame);
            res->leaf = node;
            return true;
        }
        // 丢弃该帧并弹出下一个。
        free(frame);
        frame = iter->stack;
    }
    return false;
}
```

在递归中，我们看到节点子节点的顺序取决于我们将它们添加到栈中的顺序。在标准的递归实现中，我们可以依次对每个子节点调用函数，但使用显式栈，我们需要先将所有子节点推入栈，然后才能再次弹出第一个。如果我们从第一个子节点开始推入子节点，并沿着它的兄弟指针直到最后一个，那么第一个子节点将位于第二个子节点之下，第二个子节点位于第三个之下，依此类推；参见图 3-23。如果我们先推入最后一个子节点，然后是倒数第二个，依此类推，那么当我们弹出并处理节点时，这个栈将为我们提供与直接深度优先遍历相同的遍历顺序。如果你不关心遍历树的顺序，你可以使用任何一种方法，但 `reverse_push()` 函数并不比直接方法复杂多少：

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig23_HTML.png](img/490521_1_En_3_Fig23_HTML.png)

图 3-23

推入子节点，直接顺序或逆序

```c
static void reverse_push(
struct st_leaf_iter *iter,
struct suffix_tree_node *child
) {
if (child->sibling)
reverse_push(iter, child->sibling);
struct st_leaf_iter_frame *child_frame =
new_frame(child);
child_frame->next = iter->stack;
iter->stack = child_frame;
}
```

如果我们想要一个遍历模式匹配位置的迭代器，我们可以将叶子迭代器包装在另一个迭代器中来实现。实现非常简单。我们遍历叶子——使用前面的迭代器——对于每个叶子，我们设置位置并返回 true。当没有更多叶子时，也就没有更多匹配了。

```c
struct st_search_iter {
struct st_leaf_iter leaf_iter;
};
struct st_search_match {
uint32_t pos;
};
void init_st_search_iter(
struct st_search_iter *iter,
struct suffix_tree *st,
const uint8_t *p
) {
struct suffix_tree_node *match = st_search(st, p);
init_st_leaf_iter(&iter->leaf_iter, st, match);
}
bool next_st_match(
struct st_search_iter *iter,
struct st_search_match *match
) {
struct st_leaf_iter_result res;
if (!next_st_leaf(&iter->leaf_iter, &res))
return false;
match->pos = res.leaf->leaf_label;
return true;
}
void dealloc_st_search_iter(
struct st_search_iter *iter
) {
dealloc_st_leaf_iter(&iter->leaf_iter);
}
```

## 比较

朴素实现的最坏情况运行时间为 *O*(*n*²)，而另外两种算法的运行时间为 *O*(*n*)，但在实践中它们的表现如何呢？朴素算法的最差输入是必须完全搜索每个后缀才能插入的情况，但对于随机字符串，我们预期在后缀的早期就会出现不匹配，因此这里应该能获得更好的运行时间。对于其他算法，很难推断其最佳和最差情况数据。对于 McCreight 算法，可以认为它也会受益于早期不匹配，因为它在每次迭代的最后一步都使用了朴素搜索算法。LCP 算法不以任何方式进行扫描，而是依赖于 SA 和 LCP 数组（当然，这又取决于后缀树底层的字符串）。该算法与后缀树的深度优先遍历密切相关，因此我们预期当节点较少时，即内部节点的分支较多时，它会更快。我们可以通过实验来验证这些直观分析是否正确——结果表明，节点的扇出是一个关键因素，扇出越大，算法运行得*越慢*。

在图 3-24 中，你可以看到三种算法在三种类型字符串上的运行时间：Equal，仅由单个符号组成的字符串；DNA，由四个符号（A、C、G、T）组成的随机序列；以及 8 位字符。图 3-25 放大了较小字符串尺寸的情况，并省略了朴素算法在 Equal 字母表上的时间测量结果。

部分结果符合我们的预期。朴素算法在单符号字符串上表现非常差，但在随机字符串上表现较好。在随机 DNA 序列上，它仍然比其他两种算法慢。使用 8 位字母表时，朴素算法和 McCreight 算法运行速度一样快——因为字母表越大，不匹配发生得越快——但请注意两点：McCreight 算法并未像预期那样以线性时间运行，并且虽然两种算法运行时间相同，但它们都比使用两个较小字母表时*更慢*。

问题出在我们用于节点子节点的链表上。我们假设字母表大小是恒定的——通常也确实如此——但我们正在比较不同字母表大小下的运行时间。字母表越大，插入节点和搜索子节点所需的时间就越长。对算法进行性能分析发现，大部分时间都花在了遍历这些链表上，并且字母表越大，这部分时间占比就越大。对于单字母字母表 Equal，节点的扇出最小——所有内部节点都有两个子节点（该字母和哨兵）。对于 McCreight 和 LCP 算法而言，就子节点链表遍历来说，这是最优情况（但对于搜索时间占主导的朴素算法来说，仍然是最差情况）。McCreight 算法在最小字母表上确实以线性时间运行，但在较大字母表上，直到所有节点都拥有字母表中大部分字符作为出边时，它才会以线性时间运行。时间取决于算法搜索所经过的节点的度数，这会影响所有算法。达到接近最大扇出（即度数等于字母表大小）所需的时间取决于字符串的长度。对于图中所示的情况，我们仍然能看到这种影响。

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig25_HTML.png](img/490521_1_En_3_Fig25_HTML.png)

图 3-25

短字符串放大图

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig24_HTML.png](img/490521_1_En_3_Fig24_HTML.png)

图 3-24

三种算法在三种不同字母表上的表现

如果链表拖慢了我们的算法，我们可以考虑另一种方案。我们可以为子节点使用一个数组，按字母表符号进行索引。这样，我们可以在常数时间内查找任何符号的边。我在图 3-26 中展示了基于数组和基于链表的算法的运行时间。基于数组的算法以线性时间运行，并且不受链表增长的影响，但它们*仍然*受到字母表大小的影响。字母表越大，每个节点需要存储的数组就越大，我们看到的 IO 效率也就越低。

最快的构建算法似乎是 LCP 算法，无论是基于链表还是基于数组。我们可以在图 3-27 中检查它们的运行时间。对于较小的字母表，基于链表的算法稍快一些；对于 8 位字母表，它在字符串长度达到约 90,000 之前更快，此后基于数组的实现所增加的额外内存开销开始显现优势。对于较小的字母表，使用链表的 LCP 算法似乎是更好的选择。

LCP 算法的速度源于它不进行任何搜索。然而，它并非仅使用字符串来构建后缀树，而是需要后缀数组 SA 和最长公共前缀数组 LCP。当我们测量算法的运行时间时，应该考虑到在使用 LCP 算法之前，我们需要*计算*这些数组。在本章中，我们已经了解了如何从后缀树计算 SA 和 LCP 数组，但我们当然不希望将这种构建过程叠加到 LCP 构建算法之上。我们绝不会为了用另一种算法重建后缀树而先构建一个后缀树。在下一章中，我们将看到如何直接从字符串构建这两个数组，并且在图 3-28 中，我展示了 LCP 算法以及包含数组构建的 LCP 算法与 McCreight 算法的比较。后缀数组的构建可能代价高昂，其时间消耗取决于字母表大小。字母表越大，构建速度越快，这或许有悖直觉，但却是事实。在下一章中，我将展示几种计算后缀数组的算法，其中两种具有此特性，本章实验中使用的是其中之一。如果我们将数组构建包含在内，那么 LCP 算法需要一个大字母表才能胜过 McCreight 算法。对于 DNA 字母表，两种算法效率相当；而对于单符号字母表（数组构建算法的最差情况），McCreight 算法要快得多。

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig27_HTML.png](img/490521_1_En_3_Fig27_HTML.png)

图 3-27

基于数组和基于链表的 LCP 构建

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig26_HTML.png](img/490521_1_En_3_Fig26_HTML.png)

图 3-26

基于数组的子节点

根据这里的实验结果，有一种场景我们会始终使用 LCP 构建算法。对我们将用于多次查询的字符串进行预处理并不罕见。例如，在生物信息学中，我们有数百万字符长的字符串，并用数百万个短模式对其进行查询。在这种场景下，我们会构建一个像`后缀数组`这样的搜索结构并将其保存到文件中，这样每次我们有新的模式要搜索时，它都是可用的。序列化`后缀树`很困难，但将两个数组写入文件并重新读取则非常简单。如果我们能从文件中读取数组，就可以使用快速的`LCP`算法从中构建`后缀树`。

![../images/490521_1_En_3_Chapter/490521_1_En_3_Fig28_HTML.png](img/490521_1_En_3_Fig28_HTML.png)图 3-28 将数组计算添加到 LCP 中

如果我们没有预先计算好的数组，那么`McCreight`算法甚至`朴素算法`都具有竞争力。显然，`朴素算法`只在大字母表的情况下才值得考虑，但其简洁性以及与`McCreight`算法相当的时间性能可能使其成为一个不错的选择。此外，如果内存是个问题，并且每个字节都很重要，你可以在没有`父指针`和`后缀链接指针`的情况下实现它；而`McCreight`算法两者都需要（`LCP`算法需要`父指针`，但不需要`后缀链接`）。

你可以在 GitHub 上找到我用于性能测试的代码：[`https://github.com/mailund/stralg/blob/master/performance/suffix_tree_construction.c`](https://github.com/mailund/stralg/blob/master/performance/suffix_tree_construction.c)。

脚注 1   2   3   4   5