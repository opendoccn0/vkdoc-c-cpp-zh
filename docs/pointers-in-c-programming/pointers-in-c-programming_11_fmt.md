# 11. 链表

现在我们将焦点转向一种不同的数据结构，即所谓的`递归数据结构`。这类数据结构是通过自身来定义的，而在 C 语言中，实现它们的唯一途径就是使用指针。如果你随手拿起一本算法书，其中描述的数据结构很可能有一半以上都是递归的，因此我们显然只能浅尝辄止地探讨这个主题，但在本章以及接下来的两章中，我们将看到一些示例。

递归数据结构是指包含自身类型成员的数据结构。在本章中，我们将研究链表，其定义如下：

1.  链表可以为空。
2.  或者链表包含一个元素和一个链表（即链表的“尾部”）。

我们将在第 4 章中对其进行略微修改，届时链表将引用`另外两个`链表。在第 12 章中，我们将介绍一种搜索树，其定义为：

1.  树可以为空。
2.  或者树包含一个值和两个子树。

在这两种情况下，第 2 项都是递归部分。

我们可以尝试像这样实现链表的定义（请注意，这不是有效的 C 语言代码，无法编译）：

```c
struct list; // 前向声明
struct empty_list {};
struct nonempty_list {
int value;
struct list tail;
};
struct list {
enum { EMPTY, NON_EMPTY } tag;
union {
struct empty_list empty;
struct nonempty_list non_empty;
} list;
};
```

这是对该定义的直接翻译。定义中的“或者”自然可以用 `union` 来表示，并且我们有两种情况：空和非空。这里，非空链表包含的元素是一个整数。我们需要一个标签，即 `enum`，来区分它们，并将其放入一个链表 `struct` 中。这并不是直接的递归，因为 `struct list` 并不包含 `struct list`，但它是间接递归的，因为 `struct list` 包含一个 `struct nonempty_list`，而后者又包含一个 `struct list`。

这个定义过于复杂，因为我们不需要为空链表定义一个空的 `struct`，所以我们可以像这样定义链表，这样它就是明显的递归结构：

```c
struct list {
bool is_empty;
int value;
struct list tail;
};
```

这里有一个标志位来指示链表是否为空，以及如果非空时所需的值。

这个定义行不通，也不可能行得通，因为要为 `struct list` 分配内存，我们必须为内嵌的 `struct list` 分配内存，这样就需要无限的内存。递归有一个基本情况，即空链表，对于任何给定的实例，这意味着我们使用有限的内存，但如果以这种方式定义链表，我们就必须分配无限的内存。

指针前来救场。我们可以使用指向链表的指针，而不是将链表的尾部嵌入到结构体中。无论尾部有多大，指针占用的内存都是有限的。

在 C 语言中，指针是实现递归数据结构的必要且充分条件。对于链表这样的递归数据结构，我们（通常）永远不必担心分配溢出之类的问题，因此在这方面实现起来更简单。处理递归数据结构主要是一个移动指针以实现我们目标的问题。当然，这也会带来新的问题。我们需要小心地正确设置指针。如果对象以复杂的方式连接，确保内存被正确释放通常也更成问题。因此，这是我们即将遇到的一系列新挑战。我们看到的这些数据结构，即链表和搜索树，是最简单的几种，但它们很好地说明了处理递归数据结构所需的编程方式。

## 单向链表

“链表为空，或者包含一个元素和一个尾部”的定义就是所谓的`单向链表`，因为非空递归部分只引用一个尾部。我们可以像这样实现它们：

```c
struct link {
int value;
struct link *next;
};
```

我将这个结构体命名为 `link` 而不是 `list`。链表将是一个指向这种链接序列或链的指针。如果链表为空，则该指针为 NULL；否则，它将指向一个链接，我们可以在其中找到链表的第一个值以及指向链中下一个链接的指针。因此，更新为指针/链接表示后的链表定义是：

1.  空链表表示为 NULL。
2.  或者指向一个 `struct link` 的指针，该结构体包含一个 `value` 和一个指向链表的指针 `next`。

我们可以使用以下方式分配一个链接：

```c
struct link *new_link(int val, struct link *next)
{
struct link *link = malloc(sizeof *link);
if (!link) return 0;
link->value = val;
link->next = next;
return link;
}
```

我们从 `sizeof *link` 获取要分配的内存大小（当 `link` 指向一个 `struct link` 时，它就是该结构体的大小）。`sizeof` 运算符不会导致溢出——如果你能表示一个 `struct`，那么你就可以为其分配 `malloc()` 大小。因此，无需担心溢出，但当然我们仍然可能遇到分配错误，所以 `malloc()` 可能返回 NULL，在这种情况下我们必须放弃。我们返回一个 NULL 指针，以便用户处理错误。否则，我们设置 `value` 和 `next` 成员。

忽略分配错误，我们可以使用以下方式构造一个包含数字 1、2 和 3 的链表：

```c
struct link *list =
new_link(1, new_link(2, new_link(3, 0)));
```

由于 C 语言在调用函数之前会先计算函数参数，因此我们将首先计算 `new_link(3, 0)`，它会创建一个 `value` 为 3、`next` 为 NULL 指针的链接；参见图 11-1 的右上角。在这里，我将 NULL 指针绘制为末端带有一条短线的指针。我通常会用这种方式绘制 NULL 指针，或者当图形过于杂乱时，完全省略它们。在说明数据结构时，我会将各个 `struct` 绘制为方框，将指针绘制为箭头。

当我们调用 `new_link(2, - )` 时（其中 `"-"` 是 `new_link(3, 0)` 的结果），我们会创建一个新的链接，即图 11-1 的中间部分，其值为 2，`next` 指针指向第一次调用产生的链接。然后，当我们调用 `new_link(1, - )` 时（图 11-1 的左下角），我们会创建一个值为 1 的链接，其 `next` 指向 `new_link(2, - )` 产生的链接。你可以将 `new_link()` 视为向链表头部添加一个值，但我们也可以为此创建一个显式操作：

```c
struct link *prepend(struct link *list, int val)
{
// new_link() 在分配错误时返回 0，
// 我们只需传递这个错误。
return new_link(val, list);
}
```

使用

```c
struct link *list =
new_link(1, new_link(2, new_link(3, 0)));
```

如果任何一次分配失败，我们就会遇到问题。如果第一次分配 `new_link(3, 0)` 失败，我们最终得到的链表将包含 1 和 2，而不是 1、2 和 3。这不是我们想要的，但情况还不算太糟。然而，如果其他 `new_link()` 调用之一失败，情况就会稍微糟糕一些。失败的调用看起来像一个空链表，因为函数返回 `NULL`，但该函数调用的输入是一个已分配的链接。如果函数调用失败，我们就失去了对该内存的访问权限。我们的程序不再有指向它的指针，我们也无法获得一个指针，因此我们无法 `free()` 它。我们或许应该更加小心。

![../images/500158_1_En_11_Chapter/500158_1_En_11_Fig1_HTML.png](img/500158_1_En_11_Fig1_HTML.png)

图 11-1

`new_link(1, new_link(2, new_link(3, 0)));`

我们可以编写一个函数来释放整个链表。这意味着它必须释放链表链中的所有链接，而不仅仅是第一个链接（我们可以用 `free()` 轻松释放第一个链接）。代码可能如下所示：

```c
void free_list(struct link *list)
{
while (list) {
// 记住下一个节点，因为在 free(list) 之后无法获取它
struct link *next = list->next;
free(list);
list = next;
}
}
```

在 `while` 循环中，`list` 是一个指针，要么是 `NULL`（此时我们完成操作并退出循环），要么指向一个有效的链接。我们需要释放该链接，但还需要继续处理它的 `next` 指针。如果我们先释放链接，那么就不再拥有指向该链接的有效指针，因此无法安全地获取 `next`，所以我们先提取 `next`，然后释放，再继续循环。

# 链表操作与内存管理

## 遍历与查找

使用 `while (list) { ... }` 结构是遍历以这种方式实现的链表的典型做法。我们利用 `NULL` 指针求值为 `false` 的特性，只需记住在循环体末尾将 `list` 更新为 `list->next`。例如，如果你想打印整数链表中的元素，可以这样写：

```c
void print_list(struct link *list)
{
    printf("[ ");
    while (list) {
        printf("%d ", list->value);
        list = list->next;
    }
    printf("]\n");
}
```

如果你想判断某个整数是否在链表中，可以这样写：

```c
bool contains(struct link *list, int val)
{
    while (list) {
        if (list->value == val)
            return true;
        list = list->next;
    }
    return false;
}
```

这是相同的模式，几乎所有遍历链表的循环都会遵循这种模式。

## 构造与错误处理

既然我们可以释放链表，那么当尝试构造链表时，也能处理分配错误。如果构造失败，我们可以（例如）删除已构造的部分，得到一个空链表，而不是一个不完整的链表，同时避免内存泄漏。下面的函数从数组构造链表，但如果遇到分配错误，它会清理并返回 `NULL`：

```c
struct link *make_list(int n, int array[n])
{
    struct link *list = 0;
    for (int i = n - 1; i >= 0; i--) {
        struct link *link = new_link(array[i], list);
        if (!link) { // 分配错误 -- 清理
            free_list(list);
            return 0;
        }
        list = link;
    }
    return list;
}
```

它从数组的末尾开始反向构造链表。请记住，`new_link()` 会将新元素添加到链表头部，所以如果我们从左到右遍历数组，得到的链表元素顺序会是相反的。变量 `list` 保存当前链表的头节点，在 `for` 循环体末尾，当我们确认分配成功时，将其更新为 `link`。

## 追加操作的问题

在链表头部添加元素是一个快速操作。我们分配一个新的 `struct link`，设置一个值和一个指针，仅此而已。但追加元素呢？这既更慢，而且代码也更复杂：

```c
struct link *append(struct link *list, int val)
{
    if (!list) return new_link(val, 0);
    struct link *last = list;
    while (last->next) {
        last = last->next;
    }
    last->next = new_link(val, 0);
    // 如果没有设置最后一个链接，则说明发生了分配错误，应返回 0。
    // 否则返回新链表
    if (!last->next) return 0;
    else return list;
}
```

如果要追加元素，不可避免地需要找到链表中的最后一个链接。对于单向链表，我们只能直接访问链表的第一个链接（但本章后面会通过双向链表解决这个问题）。因此，我们需要遍历尽可能多的链接。然而，我们现在不能使用 `while (list)` 模式，因为当找到链表末尾时，`list` 会是 `NULL`，而我们正好越过了目标链接。我们必须找到最后一个链接，即 `next` 为 `NULL` 的那个链接。所以，我们必须使用 `while (list->next)` 来获取它。在代码中，我将变量命名为 `last`，以表示我们正在寻找最后一个链接。但是，如果初始指针是 `NULL`，这种方法就行不通了。因为当我们写 `last->next` 时，会解引用一个 `NULL` 指针，这是未定义行为（几乎肯定会导致程序崩溃）。我们必须将空链表作为特殊情况处理。

如果向空链表追加元素，我们希望得到一个只有一个元素的链表，因此如果 `append()` 的输入是 `NULL`，我们就返回一个新链接（其 `next` 指针为 0）。否则，我们可以搜索最后一个链接，一旦找到，就分配一个新链接，并让最后一个链接的 `next` 指针指向它；见图 11-2。在图中，原始链接是图 11-1 中的那个，包含三个链接，值为 1、2 和 3，然后我们将 4 追加到链表中。

![../images/500158_1_En_11_Chapter/500158_1_En_11_Fig2_HTML.png](img/500158_1_En_11_Fig2_HTML.png)

图 11-2

向单向链表追加元素

这意味着我们为 4 创建一个新链接，其 `next` 指针为 `NULL`，然后修改链接 3 原来的 `next` 指针（用虚线箭头表示），使其不再为 `NULL`，而是指向这个新链接。

然而，分配可能会失败。我们仍然可以将分配的结果赋给最后一个链接的 `next` 指针——如果分配失败，它仍然保持为 `NULL`——但我们需要报告错误。因此，如果分配失败，我们将返回一个 `NULL` 指针。否则，返回原始链表。通过返回原始链表，我们得到一条规则：`append()` 要么在分配失败时返回 `NULL`，要么返回将值追加到链表后的结果——即通过将值追加到输入链表而得到的新链表。无论输入是空链表还是包含值，我们都会得到相同的结果——更新后的链表。

我承认，这不是一个漂亮的接口。可能发生的情况有好几种。错误会返回 `NULL`，这没问题。但在成功分配的情况下，如果输入不为 `NULL`，我们会修改输入；如果输入为 `NULL`，则返回一个全新的链表。如果我们总是想要一个新链表，可以通过复制输入中的元素来创建一个。这里我不列出代码，但如果你想测试自己，实现它是一个很好的练习。如果你不想保留链表的不同副本，这又会带来新的麻烦，因为那样你就必须记得在不再需要输入时释放它。另一方面，如果你*有时*得到副本，有时得不到，那么像这样的代码会发生什么：

```c
struct link *list1 = make_list(n, array);
struct link *list2 = append(list1, val);
```

`make_list()` 函数可能返回 `NULL` 指针，所以 `list1` 可能为 `NULL`。如果是这样，那么 `list2` 就是一个全新的链表。如果不是，并且 `append()` 没有失败，那么 `list1` 和 `list2` 是指向同一个链表的指针。那么，你应该 `free()` 两个链表还是只释放其中一个？如果它们相同，你只能释放一个。如果它们不同，你必须释放两个。当然，你可以测试它们是否相同。这还不是本节内存管理中最棘手的问题——情况会更糟，但我们将在下一节通过对代码进行小幅修改来缓解它。尽管如此，这说明了我们必须担心将 `append` 的结果赋值给一个新链表的问题。

释放内存的问题并不仅限于 `append()`。我们在 `prepend()` 中也遇到了类似的问题。请看以下代码：

```c
struct link *list1 = make_list(n, array);
struct link *list2 = prepend(list, -1);
// 一些代码
free_list(list1);
free_list(list2);
```

如果 `list1` 是 `NULL`，一切正常。我们向它前面添加一个链接得到 `list2`，然后可以安全地释放 `list1` 中的空指针和 `list2` 中的那个链接。但如果 `list1` 包含一个链接链，那么 `list2`（假设 `prepend()` 成功）将由一个链接和一段与 `list1` 共享的列表组成。当我们释放 `list1` 时，会释放 `list2` 中第一个链接之后的所有链接，因此当我们调用 `free_list(list2)` 时，可以安全地释放第一个链接，但其余链接已经不存在了。如果我们尝试对它们调用 `free()`，就会导致未定义行为（并且不会带来任何好结果）。这里的问题不在于 `prepend()` 有时会返回一个新列表，有时会返回一个旧列表，而在于它返回的列表中，除了一个链接之外，其余所有链接都与旧列表共享。（同样，我们将在下一节中改进这一点。）我只是想先向你展示一个直接解决方案中存在的问题，这样你就能认识到这些问题的存在，并在将来保持谨慎，而不会因为一个更好的解决方案就得出结论，认为事情很简单，没什么可担心的。实际上，问题确实存在。

更自然地使用 `prepend()`（我们围绕 `new_link()` 编写的包装函数）和 `append()` 的方式如下：

```c
list = append(list, 6);
list = prepend(list, 0);
```

我们总是在修改列表时更新它，因此我们总是将结果重新赋值给列表。不幸的是，这行不通。如果分配失败，这些函数会返回 `NULL` 指针，而如果我们把结果赋值给列表，就会丢失对已有已分配内存的访问。这会造成内存泄漏。在更新现有指针之前，我们始终需要测试返回值。

# 链表操作：连接、反转与错误处理

## 演进的代码风格：从错误处理到简化

```c
struct link *new_list = append(list, 6);
if (!list) {
    perror("列表错误：");
    exit(1); // 直接退出
}
list = new_list;
new_list = prepend(list, 0);
if (!list) {
    perror("列表错误：");
    exit(1); // 直接退出
}
list = new_list;
```

如果你不介意丢失已经放入列表中的值，例如，如果你无论如何都无法处理分配错误，并且遇到错误时必须退出，那么你可以通过删除操作的输入来简化用户的代码：

```c
struct link *prepend(struct link *list, int val)
{
    struct link *new_list = new_link(val, list);
    if (!new_list) free_list(list);
    return new_list;
}
struct link *append(struct link *list, int val)
{
    struct link *val_link = new_link(val, 0);
    if (!val_link) {
        free_list(list);
        return 0;
    }
    if (!list) return val_link;
    struct link *last = list;
    while (last->next) {
        last = last->next;
    }
    last->next = val_link;
    return list;
}
```

在这两个函数中，我们尽早分配新链接，如果分配失败，则释放输入并返回 `NULL`。否则，我们无错误地处理操作。使用这些操作，你可以始终将列表操作的结果赋值回列表本身，并通过检查它是否为 `NULL` 来判断是否有错误。

```c
list = append(list, 6);
if (!list) goto error;
list = prepend(list, 0);
if (!list) goto error;
```

## 链接操作：连接、反转

但让我们先放下分配问题，来看几个不向列表添加新元素的操作，因此不会出现分配失败的情况。一个简单的操作是连接。给定两个列表，构造一个包含两个列表中所有链接的新列表：

```c
struct link *concatenate(struct link *x,
    struct link *y)
{
    if (!x) return y;
    struct link *last = x;
    while (last->next) {
        last = last->next;
    }
    last->next = y;
    return x;
}
```

我们需要找到第一个列表中的最后一个链接，以便将第二个列表添加到它后面，因此如果 `x` 为空，我们需要特殊处理。如果为空，则返回 `y`。空列表与另一个列表的连接结果就是第二个列表中的链接，所以这样是可行的。否则，我们找到最后一个链接，通过将其 `next` 指针设置为指向 `y` 中的第一个链接，我们就完成了连接。

由于我们没有分配新链接，该函数不会失败。不过，你仍然需要小心内存管理。如果你编写

```c
struct link *list3 = concatenate(list1, list2);
```

那么你现在有三个指向链接的指针：`list1`、`list2` 和 `list3`。`list2` 列表保持不变。无论它是否为空都没有影响；我们没有更改它的任何链接；我们只是让 `list1` 中的最后一个链接指向了它。也就是说，*如果 `list1` 不为空*，我们就让 `list1` 中的最后一个链接指向了它。如果 `list1` 为空，那么 `list3` 就是 `list2` 的别名。如果 `list1` 不为空，那么 `list3` 就是（修改后的）`list1` 的别名。当然，当我们需要释放列表时，这就成了一个问题。如果我们释放 `list2`，那么我们就释放了 `list2`（以及 `list1`，如果它不为空的话）中的尾部链接。如果我们释放 `list1`，并且它一开始就是空的，那么我们就什么也没释放（因为 `free(0)` 什么也不做）。但如果 `list1` 不为空，我们就释放了所有三个列表。我们释放了 `list3`，因为它是修改后的 `list1` 的别名；我们也释放了 `list2`，因为 `free_list()` 会释放列表中的所有链接，这包括我们从 `list2` 获得的那些链接。唯一安全的做法是释放 `list3`，并且在追加之后永远不再使用 `list1` 和 `list2`。

在追加两个列表之后，最好的做法是将输入视为已销毁，并且不再查看它们。第一个参数（除非为空）已被修改，而第二个参数是你无法安全释放的。如果你不希望有一个以这种方式销毁输入的连接操作，你应该编写一个复制两个列表的版本。为了测试你对链表的理解，这是另一个我推荐你做的很好的练习。

如果你有一个 `concatenate()` 操作，那么你可以基于它来实现 `append()`：

```c
struct link *append(struct link *list, int val)
{
    return concatenate(list, new_link(val, 0));
}
```

这是一种实现该操作的简单方法，但并不是一个好主意。`new_link()` 的分配可能会失败，而 `concatenate()` 不会注意到这一点。因此，我们只是将分配错误添加到了本身就问题重重的 `concatenate()` 函数中。当然，通常来说，使用一个操作来实现另一个操作并不是一个坏主意，但这里的具体选择并不好。

## 实现细节与注意事项

举一个稍微复杂一点的例子，下面是一个反转列表的函数：

```c
struct link *reverse(struct link *list)
{
    if (!list) return 0;
    struct link *next = list->next;
    struct link *reversed = list;
    reversed->next = 0;
    while (next) {
        struct link *next_next = next->next;
        next->next = reversed;
        reversed = next;
        next = next_next;
    }
    return reversed;
}
```

图 11-3 展示了该函数对一个包含值 1、2、3、4（按此顺序）的列表执行时的步骤。原始列表及其四个链接如 A) 所示。在 B) 中，我们设置了 `while` 循环之前的指针。如果输入列表为空，我们需要特殊处理，因为我们需要能够引用列表中的下一个链接，而空列表中没有这样的链接，因此我们在到达此步骤之前处理这种情况。如果列表非空，我们获取一个指向列表中第二个链接的指针 `next`，让 `reversed` 指向第一个链接，并将第一个链接的 `next` 设置为 `NULL`。`reversed` 指针将保存反转后的列表，而反转后的列表必须以输入的第一个链接结尾，这正是此时它所做的事情。循环中的一个不变式是：`reversed` 保存了到目前为止已处理链接的反转结果。第一个链接的 `next` 指针被设置为 `NULL`，因为 `reversed` 应该在该链接之后结束。旧的指针值用虚线表示，新的和未更改的指针用实线表示。

现在我们在 C) 中启动 `while` 循环，并在其中获取 `next` 链接的 `next` 值。稍后我们需要它来继续循环，因为此时我们已经更改了 `next` 所指向的链接。我们仅为此目的需要它，因此暂时不对 `next_next` 做任何操作。然而，现在我们获取了 `next` 所指向的链接，并将其前置到 `reversed` 中。将其前置到 `reversed` 使其成为当前反转链接列表中的第一个元素，这维持了不变式。我们通过更新指针来实现前置操作。`next` 链接的 `next` 指针应指向 `reversed`（此处更改它正是我们需要 `next_next` 的原因），而 `reversed` 应指向 `next`，这样该链接现在就成为反转列表的前端。

![../images/500158_1_En_11_Chapter/500158_1_En_11_Fig3_HTML.png](img/500158_1_En_11_Fig3_HTML.png)

图 11-3

反转单向链表

当我们进入 D) 时，首先更新 `next`，使其指向新的下一个链接。我们在循环体末尾执行此操作，但在图中我将其列为代码中的第一条语句，因为这是我们在 C) 和 D) 之间所做的更改。现在我们执行与进入 C) 时相同的操作。我们将当前的 `next` 链接前置到 `reversed`，并在 `next_next` 中记住 `next->next` 链接。之后，`reversed` 保存了值 3、2 和 1（如果你顺着 `reversed` 指向的实线追踪，这一点应该很清楚）。在 E) 中，我们处理最后一个链接。此时，`next_next` 变为 `NULL`，因此我们在处理完成后终止 `while` 循环，而 `reversed` 保存了反转后的列表。

像这样操作指针是处理递归数据结构不可或缺的一部分。这个例子是本章中我们将看到的最复杂的，但并非异常复杂。如果你需要以非平凡的方式操作数据结构，像图中那样画出你希望如何重新排列指针会很有帮助。这可能会变得复杂，但绘图能极大地帮助理解。

我们要考虑的最后一个操作是删除所有具有给定值的链接。实现如下所示：

```c
struct link *delete_value(struct link *list,
int val)
{
if (!list) return 0;
if (list->value == val) {
struct link *next = list->next;
free(list);
return delete_value(next, val);
} else {
list->next = delete_value(list->next, val);
return list;
}
}
```

这是一个递归解决方案，它指出：在空列表中删除所有出现的 `val` 的结果是空列表（还能是什么呢？）。如果第一个链接的值是 `val`，那么结果是从列表剩余部分删除 `val` 后得到的结果；最后，如果第一个值不是 `val`，那么结果是当前值后跟从列表剩余部分删除 `val` 的结果。在这里，“后跟”是通过将递归调用的结果赋值给当前链接的 `next` 指针来处理的。在删除链接的情况下，我们在调用 `free()` 之前获取其 `next` 指针，否则我们将需要解引用一个已删除的链接，这是未定义行为。

该函数不会失败；我们不会尝试分配任何新内存，但这当然并不意味着我们完全免受内存管理问题的困扰。如果你编写

```c
delete_value(list, 42);
```

那么 `list` 现在还是一个有效的指针吗？这取决于情况。如果 `list` 中的第一个链接的值是 42，我们已经删除了该链接，但 `list` 仍然指向它。它指向一块已释放的内存，因此是无效的。如果 `list` 为空，或者其第一个链接中没有 42，那么 `list` 现在保存的是更新后的列表，其中所有出现的 42 都已被删除。

然而，使用这个函数，解决方案很简单。编写以下代码总是安全的：

```c
list = delete_value(list, 42);
```

因为你得到了更新后的列表。当我们没有删除第一个链接时，它可能与输入是同一个地址，但如果我们确实得到了一个不同的地址，那就是没有 42 的列表，这正是我们想要的。

总而言之，在本节中，我们看到了如何使用一个包含指向相同 `struct` 类型指针的成员的 `struct` 来实现递归数据结构——单向链表。我们还看到了如何在该类型上实现各种操作。尽管数据结构很简单，但我们了解到内存管理存在许多潜在陷阱。我们必须处理分配错误，但这是最不令人担忧的问题。真正的问题是在分配后正确地释放内存。

正确地释放内存几乎始终是递归数据结构的一个关注点。问题在于它们往往为同一块内存创建别名。例如，当我们进行拼接时，最终会得到一个指向另一个列表尾部部分的引用。如果我们通过尾部引用删除列表，那么从前端开始的链接链最终会遇到已释放的内存，而我们无法处理这种情况。如果我们从前端释放，那么对第二个列表的原始引用将指向已释放的内存。

虽然这种别名有时是不可避免的，但我们通常可以通过为操作提供更好的接口来缓解它，我们将在下一节中这样做。我承认，我们在本节中实现的接口在安全内存管理方面非常糟糕。但我想在展示一个好的解决方案之前，先向你展示一个糟糕的解决方案，这样你就能意识到问题所在，并欣赏好的解决方案。

下一章中的解决方案涉及对我们表示列表的方式进行（非常）轻微的更改，并且考虑到本书的主题，它自然涉及一个指针。然后，我们几乎所有的问题都消失了。在第 15 章中，我们将看到另一种处理递归数据结构之间别名的方法。

## 添加一层间接引用

内存管理问题的首要原因在于，我们的操作返回的新列表可能引用了输入列表也引用的链接。我们可以修改实现方式，直接修改输入列表而非返回新列表。这样就不必为每个返回的列表创建新副本，而是通过操作实现确保不会创建多个指向同一链接的列表。执行前插或后插操作时，我们更新现有列表；执行拼接操作时，我们将链接从一个列表移动到另一个列表，使第二个列表不再持有这些链接。由于我们目前使用的列表表示形式（指向链接的指针）存在两个限制，无法实现上述操作：我们无法修改调用方的变量，因此它们不再指向函数的输入；也无法修改表示为空指针的空列表。解决这两个问题的方案就是增加一层间接引用：列表将不再是指向链接的指针，而是指向*链接指针*的指针。

以这种方式增加一层间接引用在许多应用中都很实用。这本质上就是通过引用调用函数的场景。如果我们需要修改调用方持有的变量，就必须获取指向这些变量的指针，因此需要处理指向链接指针的指针。这样一来，空列表不再是无法修改的空指针，而是指向空指针的指针。我们可以通过修改指针指向的值来修改此类列表。我们可以沿用相同的 `link` 定义及其分配函数来配合新列表：

```c
struct link {
int value;
struct link *next;
};
struct link *new_link(int val, struct link *next)
{
struct link *link = malloc(sizeof *link);
if (!link) return 0;
link->value = val;
link->next = next;
return link;
}
```

我将重命名释放函数，分别提供用于释放链接内存的函数和用于释放列表的函数。释放链接链的函数与之前相同，但改名为 `free_links()`：

```c
void free_links(struct link *list)
{
while (list) {
struct link *next = list->next;
free(list);
list = next;
}
}
```

现在我们将 `list` 定义为指向 `struct link` 指针的指针，并提供一个宏来测试它是否表示空列表（此时它指向空指针）。为方便起见并提高代码可读性，我们还提供一个宏来获取列表中的链接：

```c
typedef struct link ** list;
#define is_list_empty(x)  (*(x) == 0)
#define list_links(x)      *(x)
```

我们仍然可以在堆上分配列表。它们具有不同的类型，但我们可以分配任何能获取大小的类型（当然可以通过 `sizeof` 获取）。如果分配成功，列表的初始值应为空列表，因此它指向的指针应为空：

```c
list new_list(void)
{
list x = malloc(sizeof *x);
if (x) *x = 0;
return x;
}
```

释放列表时，应先释放其指向的链接，再释放列表本身：

```c
void free_list(list x)
{
free_links(list_links(x));
free(x);
}
```

在许多情况下，新的表示形式不会改变任何内容。如果函数仅遍历链接（如 `print_list()` 或 `contains()`），唯一的变化是应使用 `list_links()` 从列表中获取链接：

```c
void print_list(list x)
{
printf("[ ");
struct link *link = list_links(x);
while (link) {
printf("%d ", link->value);
link = link->next;
}
printf("]\n");
}
bool contains(list x, int val)
{
struct link *links = list_links(x);
while (links) {
if (links->value == val)
return true;
links = links->next;
}
return false;
}
```

在创建或修改列表时，我们会看到变化，但大多数情况下代码看起来仍然相同；我们只是几乎免费获得了一些好处。以之前的 `make_list()` 函数为例。它看起来与之前大致相同，但通过创建列表而非链接指针，我们获得了一些优势。

```c
list make_list(int n, int array[n])
{
list x = new_list();
if (!x) return 0;
for (int i = n - 1; i >= 0; i--) {
struct link *link =
new_link(array[i], list_links(x));
if (!link) { // 分配错误 -- 清理
free_list(x);
return 0;
}
list_links(x) = link;
}
return x;
}
```

我们首先分配一个列表，以完成这项操作。如果分配失败，我们需要报告错误，因此最好提前处理。之后，我们可以像之前版本中使用链接指针一样使用列表的链接。它最初是空列表，随着我们更新它，链接被添加到列表中。代码与之前完全相同，只是如果分配失败，我们需要释放整个列表。我们调用`free_list()`来执行此操作。在之前的版本中我们也调用了`free_list()`，但该函数仅删除链接（当时我们没有区分列表和链接），但此处不能使用`free_links()`函数。

如果我们成功分配了所有链接，则返回列表，这改进了之前函数的接口。使用上一节的`make_list()`时，我们无法区分失败和空列表。当然，我们可以在调用函数前检查`n`，从而判断是否期望返回空列表，但空列表和错误都会返回空指针。使用新的表示形式，空指针不是空列表，反之亦然。空列表是指向空指针的指针，这与空指针不同。新的`make_list()`函数在出错时返回空指针，否则返回列表，且空列表不会与空指针混淆。

`prepend()`函数看起来也与之前类似。我们创建一个链接，如果失败则返回错误。如果成功，新链接的`next`指针指向输入列表。之前，我们返回新链接，现在输入列表和调用代码中可能同时存在对输入字符串的引用：调用代码中的引用和新链接中的`next`指针。现在，我们修改输入列表，使其指向新链接。由于新的表示形式，我们可以修改输入列表。

```c
int prepend(list x, int val)
{
struct link *link =
new_link(val, list_links(x));
if (!link) return 0;
list_links(x) = link;
return 1;
}
```

对于`append()`和`concatenate()`函数，我将编写一个辅助函数，用于在列表非空时获取链接链中的最后一个链接。它类似于上一节中执行此操作的`while`循环：

```c
// 仅当链接非空时调用此函数
struct link *last_link(struct link *x)
{
// 从 x 开始时，始终存在一个链接可以获取下一个
struct link *prev = x;
while (prev->next) {
prev = prev->next;
}
return prev;
}
```

现在，对于后插操作，我们有两种情况。如果输入列表为空，则没有最后一个链接，因此应将新创建的链接作为列表的（整个）链接链。否则，需要获取链接链中的最后一个链接，并将新链接作为其`next`。

```c
int append(list x, int val)
{
struct link *val_link = new_link(val, 0);
if (!val_link) return 0;
if (is_list_empty(x)) {
list_links(x) = val_link;
} else {
last_link(list_links(x))->next = val_link;
}
return 1;
}
```

拼接操作类似。我们有两种情况：如果`x`为空，则将其链接链设置为`y`中的链接；如果`x`有链接，则找到最后一个链接，并将其`next`设置为`y`中的链接。无论哪种情况，我们都应从`y`中移除链接，以避免两个列表包含相同的链接，因此在返回前执行此操作。

```c
void concatenate(list x, list y)
{
if (is_list_empty(x)) {
list_links(x) = list_links(y);
} else {
last_link(list_links(x))->next =
list_links(y);
}
// 移除对旧 y 链接的别名引用
*y = 0;
}
```

如果你需要一个将元素从一个列表复制到另一个列表的函数，可以使用`concatenate()`来实现。释放现有的链接，然后将这些链接连接到列表中（在此过程中将它们从第二个列表中移除）。

```c
void copy_list(list x, list y)
{
free_links(list_links(x));
concatenate(x, y);
}
```

在`append()`和`concatenate()`中，处理空列表与非空列表这两种情况，以及设置链接指针的代码，看起来非常相似。如果我们以`append()`的情况为例：

```c
if (is_list_empty(x)) {
list_links(x) = val_link;
} else {
last_link(list_links(x))->next = val_link;
```

我们可以设想一个`last_next()`操作，它能够让我们得到：

```
last_next(x) => *x
```

如果`x`是空的，以及：

```
last_next(x) => last_link(*x)->next
```

否则。如果我们有这样的操作，就可以将两种情况简化为一种：

```
last_next(x) = val_link;
```

我们能实现这样的操作吗？不完全能，但非常接近。

我们需要一个地址来写入`val_link`——要么是`*x`，要么是最后一个链接中的`next`值。如果我们编写一个函数来提供这个地址：

```c
struct link **last_next(struct link **x)
{
if (*x == 0) return x;
struct link *prev = *x;
while (prev->next) {
prev = prev->next;
}
return &prev->next;
}
```

我们就可以将这两个函数写成：

```c
int append(list x, int val)
{
struct link *val_link = new_link(val, 0);
if (!val_link) return 0;
*last_next(x) = val_link;
return 1;
}
void concatenate(list x, list y)
{
*last_next(x) = list_links(y);
*y = 0;
}
```

由于`last_next()`返回的是我们应该写入`val_link`或`y`的链接的地址，我们需要在赋值之前进行解引用，因此就有了`*last_next(x)`这个表达式。

如果你想把列表放在栈上，而不是通过`new_list()`在堆上分配，然后再用`free_list()`释放，你也可以这样做。你所需要的只是存储列表所包含的链接指针的内存。因此，最简单的解决方案是在栈上放置一个链接指针，并使用它的地址。为了让我们的代码更易读，我们可以给它起一个不同的名字。我们可以将`stack_list`类型定义为我们已在栈上分配的列表，如下所示：

```c
typedef struct link * stack_list;
```

你不能释放这样的列表，因为你并没有在栈上分配它，但你仍然应该释放它的链接。一个用于释放链接，并在释放后将指针设置为 NULL 以使其成为空列表的宏，可以像这样：

```c
#define free_stack_list(x) \
do { free_links(x); x = 0; } while(0)
```

要从中获取一个列表，你需要取它的地址，但如果你想要一个更具信息性的操作，你可以再次使用一个宏：

```c
#define stack_to_list(x) (&x)
```

你可以像使用列表一样使用它，例如，作为复制操作的目标，代码如下：

```c
x = make_list(n, array);
stack_list z = 0;
copy_list(stack_to_list(z), x);
free_list(x);
free_stack_list(z);
```

如果你现在想测试自己，可以尝试实现其他操作。它们的工作方式与最初的列表实现相同；你只需记住要更新输入，而不是返回新的列表。

```c
void delete_value(list x, int val)
{
// 我们可以使用之前的实现，但要更新
// x...
}
void reverse(list x)
{
// 我们可以使用之前的实现，但要更新
// x...
}
```

不过，我会等到下一节再重新实现这两个函数。在那里，我们会尝试一种略有不同的表示方式，因此我可以在实现中减少一两行代码。然而，这是一个非常微小的改动，所以如果你准备好了，应该在继续阅读之前现在就尝试实现这些函数。

## 添加一个哑元元素

# 增加间接寻址与使用哑元元素简化链表实现

增加一层间接寻址可以解决许多问题，但根据我的经验，一个相关的技巧能解决更多问题。如果你有一个数据结构，需要处理特殊情况，例如由 NULL 指针表示的空列表，那么通常情况下，如果你向该结构添加一个或多个“哑元”元素，这些特殊情况就会消失。如果你编写的代码需要测试一个或多个指针是否为 NULL，通常可以通过确保它们*不是* NULL 来简化代码。向数据结构中添加不代表真实数据，但作为哑元存在的对象。

单向链表很简单，所以我们在这里尝试它不会获得太多好处——我们在上一节中已经获得了大部分好处，当时我们将列表从指向链接的指针改为指向链接指针的指针——我们摆脱了用 NULL 表示空列表的方式。因此，这种方法可能会让你觉得用处不大。在下一章中，我们会获得更多一点好处，但你必须相信我的话：对于复杂的数据结构，你通常可以获益良多。本书中没有足够的篇幅来展示足够有趣的数据结构。无论如何，即使我们只获得了一点点好处，你也会看到，通过在每个列表的开头添加一个简单的哑元元素，我们获得了上一节中的所有好处，并且在某些地方，我们编写了稍微更简单的代码。

好了，继续。列表再次成为指向链接的指针，但我们永远不会接受一个列表是 NULL，除非是为了从函数返回错误。相反，一个列表由一个我们不将其视为其所持有数据一部分的元素组成。它是一个“头”链接或“哑元”链接。如果你分配一个列表，你就分配一个链接。如果你把一个列表放在栈上，你就把一个链接放在栈上（然后将其地址作为列表使用）。但第一个链接不是真实数据的一部分。

## 哑元链表的基本定义与操作

因此，列表只不过是一个 `typedef`，我们可以定义一些宏来包装对链接分配和释放的调用：

```
typedef struct link * list;
#define new_list()   new_link(0, 0)
#define free_list(x) free_links(x)
```

`make_list()` 函数看起来与上一节中的非常相似。我们分配一个列表，如果分配成功，我们再分配链接。唯一的区别是我们在代码中写 `x->next` 而不是 `list_links(x)`。

```
list make_list(int n, int array[n])
{
list x = new_list();
if (!x) return 0;
for (int i = n - 1; i >= 0; i--) {
struct link *link = new_link(array[i], x->next);
if (!link) { // 分配错误 -- 清理
free_list(x);
return 0;
}
x->next = link;
}
return x;
}
```

如果你不修改列表，你也可以像以前一样处理它，但是当你遍历链接时，你需要从 `x->next` 开始。第一个链接不是真实数据。

```
void print_list(list x)
{
printf("[ ");
struct link *link = x->next;
while (link) {
printf("%d ", link->value);
link = link->next;
}
printf("]\n");
}
bool contains(list x, int val)
{
struct link *link = x->next;
while (link) {
if (link->value == val)
return true;
link = link->next;
}
return false;
}
```

`prepend()` 中也没有什么令人惊讶的地方：

```
int prepend(list x, int val)
{
struct link *link = new_link(val, x->next);
if (!link) return 0;
x->next = link;
return 1;
}
```

但是对于 `append()` 和 `concatenate()`，我们得到了稍微更易读的代码。至少，如果你觉得

```
*last_next(x) = val_link;
```

难以阅读，那么现在会更易读。因为一个列表总是至少有一个链接，所以总是存在最后一个链接。我们不需要 `last_next()` 这个技巧来获取一个可以追加的链接。我们可以找到最后一个链接，它总是存在，然后我们可以写入它的 `next` 成员。

```
struct link *last_link(list x)
{
struct link *prev = x;
while (prev->next) {
prev = prev->next;
}
return prev;
}
int append(list x, int val)
{
struct link *link = new_link(val, 0);
if (!link) return 0;
last_link(x)->next = link;
return 1;
}
void concatenate(list x, list y)
{
last_link(x)->next = y->next;
y->next = 0;
}
```

在这里，与第二种列表表示法相比，我们并没有获得太多优势，但我发现这段代码可读性更强，并且与我们最初的实现相比，这是一个进步。如果我们直接采用虚拟链接的解决方案，你可能会同意我们在这里有所收获。

## 使用哑元元素的删除与反转操作

使用 `delete_value()` 函数，我们也获得了一些好处。因为输入列表总是有一个链接，我们可以这样做：想象我们将列表分成两部分，一部分是直到某个链接（我们称之为 `front`）的链接，其中所有需要删除的元素都已移除，另一部分是剩余部分，从 `front->next` 开始，我们仍需在此处进行删除。我们可以先将 `front` 设置为列表。虚拟元素中的值不计入，因此直到并包括 `front` 的所有内容都不包含该值。现在我们反复查看 `front->next`。如果 `front->next` 包含该值，我们就将其移除（将 `front->next` 设置为 `front->next->next` 并调用 `free()`）。否则，我们可以将 `front` 移动到 `front->next`，因为该链接不包含该值，然后我们可以从该链接继续。这个想法可以这样实现：

```
void delete_value(list x, int val)
{
struct link *front = x, *next = 0;
while (front) {
while ( (next = front->next) &&
next->value == val ) {
front->next = next->next;
free(next);
}
front = next;
}
}
```

我们也可以在没有虚拟元素的情况下使用这个算法（我在上一节中将实现 `delete_value()` 留作练习，你可以尝试实现这个解决方案）。然而，如果没有虚拟元素，设置第一个 `front` 指针会更加困难。

在 `reverse()` 函数中，我们避免了列表为空时的特殊情况。当然，处理空列表并非沉重的负担，因为空列表的反转结果就是空列表本身，但这种情况被消除了。当我们开始时，我们总是会有一个 `next` 指针。我们可以使用列表本身来存储之前需要的 `reversed` 指针。一旦我们有了指向列表 `next` 链接的指针，我们就不再需要在输入中记住它，这意味着我们可以将输入的 `next` 用于 `reversed`，并且当我们完成反转时，反转后的链接已经存储在那里了。

```
void reverse(list x)
{
struct link *next = x->next;
x->next = 0;
while (next) {
struct link *next_next = next->next;
next->next = x->next;
x->next = next;
next = next_next;
}
}
```

## 总结与内存管理

我们从一个简单的链表代码开始，但存在与内存管理相关的各种问题。我们通过增加一层间接引用来解决这些问题，因此列表变得不仅仅是指向链接的指针。这第一步帮助我们消除了链接之间的别名，这些别名在释放内存时可能会造成灾难性后果。如果我们编写函数时足够小心，只要能够修改输入列表，就可以避免这些问题。在每个列表的开头添加一个虚拟元素并没有增加太多复杂性，但我仍然建议，当你需要一层间接引用时，始终使用虚拟元素。你可以免费获得这种间接引用——你已经拥有了处理真实元素所需的所有代码，并且可以将其重用于虚拟元素——而且采用这种方法时，你通常可以免费避免一些特殊情况。

我们通过消除不同引用导致别名的可能性来摆脱内存管理问题，但这当然只有在不需要不同变量共享数据时才是一种选择。如果你无法避免多个变量或结构引用同一块已分配的数据，那么你必须有一个删除它的策略。正确的策略可能高度依赖于应用程序，但我们将在本书后面看到一些通用方法。目前，只要我们的函数不泄漏内存，并且使输入和输出处于用户可依赖的一致状态，我们就满意了。

## 双向链表

对于单向链表，我们可以直接访问链中的第一个链接，并且必须遍历列表才能访问其他链接。如果我们需要删除一个链接，我们需要有一个指向它前面链接和后面链接的指针，这样我们才能连接它们。我们可以通过`next`指针访问下一个链接，但前一个链接是我们必须在遍历列表时跟踪的，或者我们必须从头开始搜索才能找到它。在另一个链接`x`之后插入一个新链接`y`很容易。我们只需将`y->next = x->next`，然后`x->next = y`。但是，在`x`之前插入`y`需要我们能访问`x`之前的链接（这样我们才能在该链接之后插入），这再次要求我们从正在实现的算法中拥有指向它的指针，或者我们必须搜索它。使用双向链表，我们可以跟踪任何给定链接的前一个和后一个链接。我们有两个指针，`prev`指向前一个链接，`next`指向后一个链接。

![../images/500158_1_En_11_Chapter/500158_1_En_11_Fig4_HTML.png](img/500158_1_En_11_Fig4_HTML.png)

图 11-4：一个包含元素 1、2 和 3 并在开头和结尾有虚拟链接的双向链表

```c
struct link {
    int value;
    struct link *prev;
    struct link *next;
};

struct link *new_link(int val,
                      struct link *prev,
                      struct link *next)
{
    struct link *link = malloc(sizeof *link);
    if (!link) return 0;
    link->value = val;
    link->prev = prev;
    link->next = next;
    return link;
}
```

有了两个指针，我们需要担心更多的特殊情况。其中一个或两个指针都可能为`NULL`，因此直接的实现会留下大量的情况检查。然而，正如我在上一节中暗示的，添加虚拟元素可以大大减少对特殊情况的处理。如果我们在每个列表的开头和结尾添加一个虚拟链接（见图 11-4），那么所有真实的链接总是具有非`NULL`的`prev`和`next`指针，这使得操作列表变得非常容易。

只要一个链接指针不为`NULL`，它的`prev`和`next`指针也不为`NULL`。这意味着我们可以访问相邻链接中的数据，并且只要这些相邻链接不是虚拟链接，它们的`prev`和`next`指针也不为`NULL`。

![../images/500158_1_En_11_Chapter/500158_1_En_11_Fig5_HTML.png](img/500158_1_En_11_Fig5_HTML.png)

图 11-5：一个带有虚拟头节点的循环链表

然而，这并不完美。如果链接是真实的而非虚拟的，我们不必检查其`prev`和`next`是否为`NULL`，但在某些情况下，我们需要一个链接的邻居也具有非`NULL`的`prev`和`next`链接。这意味着我们必须检查邻居是否为虚拟链接，这又留下了几乎同样多的特殊情况需要检查。如果我们能确保即使是虚拟链接也有邻居，我们的代码会变得更简单，但我们应该让它们指向什么呢？

一个简单的解决方案是所谓的循环链表。我们将为每个列表使用一个虚拟链接，称为头节点。它的`next`指向列表中的第一个真实链接，它的`prev`指向列表中的最后一个真实链接。如果列表为空，头节点的两个指针都指向头节点本身；见图 11-5。使用这种表示法，所有链接都有邻居。

循环链表不一定非要用虚拟元素作为头节点，有些算法和数据结构依赖于循环链表，其中任何链接都可以充当头节点（这样我们就可以移动头节点以适应我们处理的数据）。然而，就我们的目的而言，使用虚拟元素更容易，因为它为我们提供了一种空列表的表示方式，而不仅仅是`NULL`指针。

为了给自己提供有信息量的名称，我们可以将列表头`typedef`为一个链接。

```c
typedef struct link list_head;
```

如果我们愿意，可以在栈上声明一个头节点，并使用这个宏将其初始化为一个空列表：

```c
#define init_list_head(x) \
    (list_head){ .prev = &(x), .next = &(x) }
```

你可以这样使用它：

```c
list_head head = init_list_head(head);
```

用于创建一个空链表的头节点。

我们实现的操作将通过引用方式接收头节点，因此我们将链表定义为指向头节点的指针（当然，这等同于指向链接的指针）。

```c
typedef list_head *list;
```

要在堆上分配一个链表，我们必须分配一个链接（可以使用之前的`new_link()`函数完成）。头节点是一个哑节点，因此其中存放什么值并不重要。我们无法在调用`new_link()`时设置指针，因为在分配头节点之前我们还没有它的地址，但我们可以使用`init_list_head()`：

```c
list new_list(void)
{
    struct link *head = new_link(0, 0, 0);
    if (!head) return 0;
    *head = init_list_head(*head);
    return head;
}
```

要将头节点用作链表，需要获取其地址。要获取链表中的第一个或最后一个“真实”元素，可以使用以下宏：

```c
#define front(x)    (x)->next
#define last(x)     (x)->prev
```

如果链表为空，它们会返回头节点本身，因此你可以通过以下方式测试链表是否为空：

```c
#define is_empty(x) ((x) == front(x))
```

如果你想将头节点设置为空链表，需要重新初始化它：

```c
#define clear_head(head) \
    do { (head) = init_list_head(head); } while(0)
```

如果你有一个链表（即指向头节点的指针），可以这样做：

```c
#define clear_list(x) clear_head(*(x))
```

但这并不会释放它所持有的链接，因此如果需要，我们得先编写代码来释放它们。

要释放链接，我们必须遍历它们。在上一节中，只要当前链接不为`NULL`我们就能继续遍历，但现在当我们沿着`next`指针链前进时，链接永远不会是`NULL`。相反，我们必须一直遍历直到回到头节点。除此之外，没有其他新内容。`free_links()`函数会删除链表中的所有（真实）链接：

```c
void free_links(list_head *head)
{
    struct link *link = front(head);
    while (link != head) {
        struct link *next = link->next;
        free(link);
        link = next;
    }
    clear_list(head);
}
```

它还会清除头节点，即将其设置为空链表，这样我们就不会在释放链接后冒险访问已释放的链接。

`free_list()`还会释放堆上分配的链表。

```c
#define free_list(x) \
    do { free_links(x); free(x); x = 0; } while(0)
```

这是一个宏，因此我们可以在释放链表后将链表指针设置为`NULL`。这有时能让代码更安全，但当然前提是`x`是链表的唯一引用。但既然我们要释放它，它理应是唯一引用，如果不是这样，那就存在更大的问题了。

如果你有一个栈上分配的头节点，请使用`free_links()`；但如果你在堆上分配了链表，请使用`free_list()`。

## 链接操作

链接的一个简单操作是连接它们。如果我们有链接`x`和`y`，并且希望`y`跟在`x`后面，那么我们可以通过将`x`的`next`设置为`y`，并将`y`的`prev`设置为`x`来连接它们。

```c
static inline
void connect(struct link *x, struct link *y)
{
    x->next = y;
    y->prev = x;
}
```

![../images/500158_1_En_11_Chapter/500158_1_En_11_Fig6_HTML.png](img/500158_1_En_11_Fig6_HTML.png)

图 11-6：连接两个链接

当我们连接 `x` 和 `y` 时，我们将 `x` 中的 `next` 指针移向 `y`，从而丢失了对 `x` 之后链接的访问；见图 11-6。同样，当我们把 `y->prev` 指向 `x` 时，我们也丢失了对 `y` 之前链接的访问。`y` 之前的链接仍然通过其 `next` 指向 `y`，`x` 之后的链接也仍然通过其 `prev` 指向 `x`，但除非我们从其他地方访问这些链接，否则它们就丢失了（这意味着如果我们处理不当，就会造成内存泄漏）。如图所示，很容易将链接置于不一致的状态，即对于某个链接 `x`，`x->prev->next != x` 或 `x->next->prev != x`。这是我们应在代码中避免的情况，但更新过程中的中间状态常常如此。

我将这个操作写成了一个 `inline` 函数，因为它很短，最适合内联。自 C99 以来，该语言就有了 `inline` 关键字，它作为编译器提示，建议如果内联能生成更高效的代码，则应将函数内联。

```
inline
void connect(struct link *x, struct link *y)
{
x->next = y;
y->prev = x;
}
```

我想使用 `inline`，但这需要额外的工作。仅仅定义一个 `inline` 函数是不够的；如果编译器决定不内联，你还必须为其提供一个链接器符号。如果不提供，你很可能会遇到链接器错误。当然，你可以指定要从定义中生成一个外部链接函数。

```
extern inline
void connect(struct link *x, struct link *y)
{
x->next = y;
y->prev = x;
}
```

但现在，在任何包含该定义的编译单元中，你都会得到该函数的一个副本，包括链接符号，这肯定会给你带来链接器错误！

相反，标准解决方案是像我一样将 `inline` 函数声明为 `static`。这样，如果函数没有被内联，编译器会生成一个函数，但它只在编译单元内可见，因此不会出现链接器错误。然而，对于编译器没有内联的每个函数，你都会得到重复的代码。这并不完美，你可以设置编译环境来做得更好，但对我们来说已经足够了。

如果我们有一个链接 `x`，并希望确保它的 `prev` 和 `next` 链接指向自身，可以使用以下操作：

```
static inline
void connect_neighbours(struct link *x)
{
x->next->prev = x;
x->prev->next = (x);
}
```

它确保 `x` 至少与其邻居处于一致状态。

现在假设我们想在另一个链接 `x` 之后插入一个链接 `y`；见图 11-7。我们可以通过将 `y` 的 `prev` 指针连接到 `x`，将其 `next` 指针连接到 `x->next` 来实现，这样它就有了正确的邻居，然后我们连接邻居，使 `x->next` 指向 `y`，`y->next` 指回 `y`。在代码中，该操作如下所示：

```
static inline
void link_after(struct link *x, struct link *y)
{
y->prev = x;
y->next = x->next;
connect_neighbours(y);
}
```

这段代码利用了 `x` 有一个可以更新的 `next` 链接。如果 `next` 或 `prev` 指针可能为 `NULL`，我们就需要处理特殊情况。由于我们有哑头节点，这不成问题。

如果你想在另一个链接之前而不是之后插入链接，可以这样做：

```
#define link_before(x, y)    \
link_after((x)->prev, y)
```

这假设 `x` 有一个 `prev` 链接，这是一个有效的链接，但这一点也由虚拟链接保证。当然，`x` 和 `x->prev` 都可能是虚拟链接，但代码并不关心我们存储在链接中的值，所以它不在乎。就这段代码而言，链接就是链接。

![../images/500158_1_En_11_Chapter/500158_1_En_11_Fig7_HTML.png](img/500158_1_En_11_Fig7_HTML.png)

图 11-7

在链接 x 之后插入链接 y

如果我们想插入值（这显然是我们的目标），我们需要分配链接来保存它们。在某些情况下，我们希望将分配工作留给调用者；例如，请参见第 14 章。这样他们就可以处理分配错误，而我们的代码则无需为此操心。但现在，我们可以提供一个在链接之前插入值的函数：

```
int insert_val_after(struct link *after, int val)
{
struct link *link =
new_link(val, after, after->next);
if (!link) return 0;
connect_neighbours(link);
return 1;
}
```

与分配内存的开销相比，内联所能节省的时间微不足道，因此在此处进行内联几乎没有什么好处。

除了分配一个新链接之外，这里没有太多新内容。我们使用 `connect_neighbours()` 而不是 `insert_after()`，因为我们在分配时已经设置了新链接的邻居，但我们同样可以调用 `insert_after()`。

如果你想在某个链接之前插入一个值，可以使用宏：

```
#define insert_val_before(before, val) \
insert_val_after((before)->prev, val)
```

这只是一个围绕 `insert_val_after()` 的包装器，我们从 `before` 中获取 `prev` 链接。这里不需要一个函数。

如果我们想从链表中移除一个链接，我们应该让它的前一个和后一个链接指向它之外；前一个链接的 `next` 应该指向该链接的 `next`，后一个链接的 `prev` 应该指向该链接的 `prev`（见图 11-8）。

这个操作实现起来相当直接：

```
static inline
void unlink(struct link *x)
{
x->next->prev = x->prev;
x->prev->next = x->next;
}
```

我们将保留链接的指针不变，因此它们仍然指向原来的前一个和后一个链接。在我们解除链接后，即使该链接不再是链表的一部分，访问这些指针可能仍然有用。

![../images/500158_1_En_11_Chapter/500158_1_En_11_Fig8_HTML.png](img/500158_1_En_11_Fig8_HTML.png)

图 11-8

解除链接 x

如果你想删除一个链接，你应该在解除链接的同时释放它。下面的函数实现了这一点：

```
static inline
void delete_link(struct link *x)
{
unlink(x); free(x);
}
```

## 链表操作

给定一个链表，我们可能想要在其头部或尾部添加元素。这两种操作都有两个版本：第一种是我们已经有一个想要添加到头部或尾部的链接，此时可以使用 `link_after()` 或 `link_before()` 操作；第二种是我们有一个值并且需要分配一个链接，此时可以使用 `insert_val_after()` 和 `insert_val_before()` 操作。将现有操作转换为头部/尾部添加操作，只需给它们起新名字：

```
#define prepend_link link_after
#define append_link  link_before
#define prepend      insert_val_after
#define append       insert_val_before
```

当然，我们不必定义这些宏。我们同样可以使用现有的宏。但给它们起替代名称可以使我们代码的意图更加明确。当然，一个缺点是编译器错误可能更难阅读，因为当遇到错误时，编译器必须解释宏的展开。因此，你更喜欢哪种方式是一个品味问题。

`make_list()` 函数看起来差不多，但比单向链表的情况稍微简单一些。对于循环链表，我们可以直接访问链表中的最后一个元素，因此 `append()` 是一个快速操作。这意味着我们不需要为了在头部添加而反向遍历数组。我们可以从头开始正向遍历数组并逐个在尾部添加。

```
list make_list(int n, int array[n])
{
list x = new_list();
if (!x) return 0;
for (int i = 0; i < n; i++) {
if (!append(x, array[i])) {
free_list(x);
return 0;
}
}
return x;
}
```

我们首先分配头节点（如果分配失败则报告错误）。之后，我们逐个在尾部添加数组元素。如果在 `append()` 操作中出现分配错误，我们释放链表并返回 `NULL`。否则，我们成功创建了链表并可以返回它。

当我们需要遍历链表中的所有链接时，情况就有点不同了。我们从链表的头节点开始，就像我们在为单向链表引入虚拟节点时所做的那样。这一点没有改变。我们可以使用 `front()` 宏获取我们需要查看的第一个链接，该宏返回头节点的 `next` 链接。但是，之前我们通过 `next` 指针持续迭代直到遇到 `NULL`，而现在我们需要一个不同的终止条件。对于循环链表，我们*永远*不会遇到 `NULL`。当我们处理完所有链接时，我们将回到链表的头节点。这就是我们必须与每个链接进行比较的对象。

`print_list()` 函数如下所示：

```
void print_list(list x)
{
printf("[ ");
struct link *link = front(x);
while (link != x) {
printf("%d ", link->value);
link = link->next;
}
printf("]\n");
}
```

我们通过 `front(x)` 获取第一个 `link`。如果链表为空，我们将得到头节点本身，因此 `link == x` 是可能的。当这种情况发生时，我们永远不会进入循环，这正是我们想要的。如果链表中没有元素，那么我们就不应该打印任何内容。如果 `link` 不是 `x`，我们就进行迭代。我们打印当前值，并将 `link` 移动到下一个链接。一旦 `link` 一路遍历回到头节点，循环条件 `link != x` 为假，我们就终止。

规则是这样的：从 `front(x)` 开始，只要 `link != x` 就进行迭代，并且在每次迭代中执行 `link = link->next`。作为一个明确展示这三个步骤的 `for` 循环，该函数将如下所示：

```
void print_list(list x)
{
printf("[ ");
for (struct link *link = front(x);
link != x;
link = link->next) {
printf("%d ", link->value);
}
printf("]\n");
}
```

`contains()` 函数也需要遍历链表，它遵循相同的模式：

```
bool contains(list x, int val)
{
for (struct link *link = front(x);
link != x;
link = link->next) {
if (link->value == val)
return true;
}
return false;
}
```

要拼接两个列表 `x` 和 `y`，并将结果放入 `x`，我们必须将 `x` 的最后一个元素 `last(x)` 连接到 `y` 的第一个元素 `front(y)`，然后将 `y` 的最后一个链接 `last(y)` 连接到 `x`；见图 11-9。在 A) 中，我们有两个操作前的列表。当我们将 `last(x)` 连接到 `front(y)` 时，我们进入 B) 状态。此时 `x` 和 `y` 都处于不一致状态，因为它们的 `last(x)` 和 `front(y)` 链接没有指回它们自身，但这没关系。我们暂时还不需要一致性。我们将 `last(y)` 连接到 `x`，即 C) 状态，现在 `x->prev` 指向 `last(y)`，如果我们沿着 `x` 的链接绕圈，我们会遍历 `x` 和 `y` 的所有链接，并在遍历完所有链接后回到 `x`。

这使得 `x` 拥有了所有链接，而 `y` 处于不一致状态——它指向的链接没有指回它自身——因此我们应在操作完成后清除它，以避免未来出现问题。在代码中，它看起来像这样：

```
void concatenate(list x, list y)
{
connect(last(x), front(y));
connect(last(y), x);
clear_list(y);
}
```

使用循环列表获取最后一个元素比上一节中的单向链表更快。在单向链表中，获取列表的最后一个链接所需时间与列表中的链接数量成正比，但在这里是常数时间。因此，使用我们当前的列表，拼接操作是常数时间操作，而之前是线性时间操作。

![../images/500158_1_En_11_Chapter/500158_1_En_11_Fig9_HTML.png](img/500158_1_En_11_Fig9_HTML.png)

图 11-9

拼接 `x` 和 `y`，一般情况

我们不会删除 `y`，而是将其清空。如果调用者不再需要它，必须自行释放。我们也可以在这里释放它，但这只是改变了 API。这是一个设计选择。

这个过程看起来像是如果 `x`、`y` 或两者都为空时会有特殊情况，因为那时各种 `front()`、`back()` 和头链接会重叠。但幸运的是（更多是运气而非设计），情况并非如此。当一个或两个列表为空时，同样的过程仍然有效。考虑 `x` 为空的情况，此时 `x = back(x)`；见图 11-10。当我们连接 `back(x)` 和 `front(y)` 时，我们将 `x->prev` 指向 `front(y)`，并将 `front(y)->prev` 指向 `x`。这不会改变 `back(y)`，当我们连接 `back(y)` 到 `x` 时，`x->prev` 变为 `back(y)`，我们再次得到一个从 `x` 开始并结束于 `x` 的完整链接环（以及一个不一致的 `y`，我们最后会将其清空）。

如果 `y` 为空（见图 11-11），则 `y = front(y) = last(y)`。我们将 `last(x)` 连接到 `front(y) = y`，得到 B) 中的情况，其中 `last(x)->next` 指向 `y`，`y->prev` 指向 `last(x)`，这使得 `last(x)=last(y)`（记住 `last(y)` 是 `y->prev` 指向的链接）。然后，当我们在 C) 中将 `last(y)` 连接到 `x` 时，我们将 `last(x)` 指回 `x`（`x->prev` 指向 `last(y)`，而它已经指向那里了）。`y` 列表被破坏，这在拼接后总是如此，但 `x` 恢复到了原始状态，这正是我们将其与空列表拼接时想要的结果。

如果两个列表都为空，如图 11-12 A) 所示，连接 `last(x)` 到 `front(y)` 意味着将 `x->next` 指向 `y`，`y->prev` 指向 `x`，即 B) 状态。这使得 `back(y) = x`，因此当我们连接 `back(y)` 到 `x` 时，我们将 `x->next` 重新指向 `x`，并且 `x` 回到了起始状态。我们再次破坏了 `y`，但谁在乎 `y` 呢？

任一列表只包含一个元素的情况也不需要特殊处理。如果 `front(x)=last(x)` 或 `front(y)=last(y)`，我们在 `connect()` 操作中只会触及它们的一个指针，拼接操作就像它们是不同链接一样正常工作。

删除所有出现的某个值与单向链表的情况类似，区别在于我们不需要跟踪前一个链接，因此可以移除一个。每个链接已经有一个指向前一个链接的指针，因此取消链接并删除单个链接很容易。不过，你仍然需要在删除当前链接之前获取它的 `next` 指针，因为一旦释放了一个链接，就无法再获取其内容。1 2

![../images/500158_1_En_11_Chapter/500158_1_En_11_Fig12_HTML.png](img/500158_1_En_11_Fig12_HTML.png)

图 11-12

当两个列表都为空时拼接 `x` 和 `y`

![../images/500158_1_En_11_Chapter/500158_1_En_11_Fig11_HTML.png](img/500158_1_En_11_Fig11_HTML.png)

图 11-11

当 `y` 为空时拼接 `x` 和 `y`

![../images/500158_1_En_11_Chapter/500158_1_En_11_Fig10_HTML.png](img/500158_1_En_11_Fig10_HTML.png)

图 11-10

当 `x` 为空时拼接 `x` 和 `y`

```
void delete_value(list x, int val)
{
struct link *link = front(x);
while (link != x) {
struct link *next = link->next;
if (link->value == val)
delete_link(link);
link = next;
}
}
```

反转比单向链表更容易。你可以直接访问循环双向链表的开头和结尾，因此可以像第 6 章中对数组所做的那样进行反转。从指向两端的指针开始，交换值，然后向前/向后移动指针，当它们相遇时停止。

## 排序双向链表

```
#define swap_int(x,y) \
do { int tmp = (x); (x) = (y); (y) = tmp; } while(0)
void reverse(list x)
{
struct link *left = front(x);
struct link *right = last(x);
while (left != right) {
swap_int(left->value, right->value);
left = left->next; right = right->prev;
}
}
```

当然，这只有在链接中存储的值很小时才会快。这里我们使用的是整数，交换很快，但没有什么能阻止我们实现每个链接持有大量数据的列表。就此而言，我们可能正在编写不知道链接持有何种内容的通用代码；见第 14 章。幸运的是，有一种更简单的方法来反转双向链表，而且同样快。我们可以交换每个链接中的指针。

```
#define swap_p(x,y) \
do { struct link *tmp = (x); (x) = (y); (y) = tmp; } while(0)
void reverse(list x)
{
struct link *p = x;
do {
swap_p(p->prev, p->next);
p = p->prev;
} while (p != x);
}
```

当我们交换一个链接中的 `prev` 和 `next` 指针时，列表会处于不一致状态。该链接的邻居不会指回它。然而，如果我们沿着整个列表交换一圈，我们将得到一个一致的、反转后的列表。考虑图 11-13 中的示例，我们反转一个包含元素 1、2 和 3 的列表。`next` 指针用实线绘制，`prev` 指针用虚线绘制。要按顺序读取链接，请从 `front(x)` 开始沿着实线箭头回到 `x`。在 A) 中，反转列表之前，你得到 1、2 和 3。现在，反转时，我们首先将 `p` 指向 `x`，即 A) 状态，然后翻转其 `prev`/`next` 进入 B) 状态。翻转后的指针用较粗的线条显示。要到达下一个链接，我们不能使用 `p->next`——它会将我们带到 `last(x)` 而不是 `front(x)`——但我们可以使用 `p->prev` 到达它之前的 `next`。它会将我们带到包含 1 的链接，我们处于 B) 状态。此时，列表处于不一致状态。从 `p` 开始，我们可以沿着 `next` 指针遍历尚未处理的链接，直到到达 `x`，但链接 `x` 与其邻居不匹配。我们将在处理链接时修复这个问题。

![../images/500158_1_En_11_Chapter/500158_1_En_11_Fig13_HTML.png](img/500158_1_En_11_Fig13_HTML.png)

图 11-13 通过交换 next/prev 指针来反转列表

我们再次交换 `p->next` 和 `p->prev`，最终到达 C) 状态。我们面前仍有未处理的链接——这很好，因为我们需要处理它们——并且链接 `x` 和 1 已正确连接；1 是 `last(x)`，在反转后的链表中它本应如此，且 1 的 `next` 指针将其连接到 `x`。链接 1 和 2 之间的连接尚未正确，但当我们进入 D) 时，它们将被正确连接。通常，从 `p->prev` 出发，我们可以沿着 `next` 指针回溯到 `x`，并以与起始顺序相反的顺序获取已处理的链接。`p` 之后的链接，即从 `p` 开始沿着 `next` 指针访问的链接，则按原始顺序提供未处理的链接。随着我们继续，在示例中这是最后一步，我们翻转链接 3 中的指针以进入 E)，现在我们得到了一个一致的链表。对于所有链接 `q`，有 `q == q->prev->next` 和 `q == q->next->prev`，并且从 `x` 出发，我们可以绕圈遍历以获取所有链接。但由于所有链接都被交换了，我们按逆时针方向绕圈，从而以相反顺序获取链接。

如果我们从一个空链表开始，我们仍然会交换 `x` 的 `prev` 和 `next` 指针，因为我们使用的是 `do-while` 循环，而不是通常的 `while` 循环。我们使用 `do-while` 是因为我们不想在第一个链接（即 `x`）处终止。然而，这并非问题。如果 `x` 为空，那么交换 `prev` 和 `next` 会得到原始的（空）链表。

如果你想复制一个链表呢？你不能简单地将一个链表的头指向另一个链表的链接，因为那样我们得到的链表将不一致。如果我们想要两个包含相同元素的链表，它们需要有独立的链接，这意味着我们需要将一个链表中的所有值复制到新链接中以形成副本。幸运的是，这相当直接。我们可以遍历第一个链表，获取值，并将它们追加到第二个链表中。

```
list copy_list(list x)
{
list res = new_list();
if (!res) return 0;
for (struct link *p = front(x);
p != x; p = p->next) {
if (!append(res, p->value)) {
free_list(res);
return 0;
}
}
return res;
}
```

复制时唯一的复杂之处在于我们需要处理分配错误。这意味着我们需要检查头节点是否成功分配，并且需要检查每次 `append()` 的状态。如果从 `append()` 中看到错误，我们必须在返回 NULL 之前释放已创建的链表，以避免内存泄漏。

那么比较两个链表以确定它们是否相等（即包含相同的值且顺序相同）呢？这里，我们需要一个循环来遍历两个链表中的链接。如果我们逐对遍历链接，当看到不同的值时，就可以判定链表不相等。如果没有不同，我们将在至少到达其中一个链表的末尾时终止。如果我们同时到达两个链表的末尾，那么链表相等；但如果只到达了其中一个链表的末尾，它们显然不相等——毕竟一个比另一个长。

```
bool equal(list x, list y)
{
struct link *p = front(x);
struct link *q = front(y);
while ( (p != x) && (q != y) ) {
if (p->value != q->value)
return false;
p = p->next; q = q->next;
}
return (p == x) && (q == y);
}
```

当同时到达 `x` 和 `y` 的末尾时，测试 `(p == x) && (q == y)` 为真，否则为假。

### 选择排序

选择排序的工作原理如下：你遍历整个列表，在身后构建一个已排序的列表，每次迭代时，从剩余节点中找出最小值，并将其追加到已排序列表的末尾。如果你每次都取最小值，并且已排序列表初始为空，那么当处理完成时，你就能得到一个有序列表。如果是在数组上实现选择排序，你需要通过交换操作将最小元素移动到下一个未排序元素的位置；但对于链表，我们可以直接移动节点而无需交换。通过正确设置 `prev` 和 `next` 指针，我们可以将最小节点从未排序列表中移除，并追加到已排序列表的末尾。

主函数如下所示，我将随后解释两个辅助函数 `get_smallest()` 和 `move_links()`：

```
void selection_sort(list x)
{
list_head sorted = init_list_head(sorted);
while (!is_empty(x)) {
struct link *next = get_smallest(x);
unlink(next);
append_link(&sorted, next);
}
move_links(x, &sorted);
}
```

# 排序算法实现

我们为已排序列表使用一个栈分配的列表头。由于这个列表仅在排序过程中使用，因此无需在堆上分配。接着，我们迭代地找出最小节点，将其从现有列表中移除（使`x`的长度减一），并追加到`sorted`中。由于每次迭代都会从`x`中移除一个节点，它最终会变为空，此时所有节点都位于`sorted`中。至此，`while`循环终止。剩下的工作就是将节点移回`x`，这样`x`现在就包含了已排序的节点。

查找最小节点需要遍历`x`的剩余节点。

```
struct link *get_smallest(list x)
{
assert(!is_empty(x));
struct link *p = front(x);
struct link *res = p;
while (p != x) {
if (p->value < res->value)
res = p;
p = p->next;
}
return res;
}
```

该函数假设输入列表非空（在`selection_sort()`中确实如此），这意味着`front(x)`中有一个值。在我们目前看到的节点中，第一个节点必然是值最小的，因此我们获取它的引用`res`（作为结果）。接着我们遍历所有节点，如果发现某个节点的值比当前`res`指向的值更小，就更新`res`使其指向这个新节点。循环结束后，我们已经遍历了`x`中的所有节点，此时`res`指向的就是值最小的节点。

排序完成后，已排序列表位于`sorted`中，而`x`为空。我们需要将节点移回`x`，以便调用者获得已排序的列表；`sorted`是一个局部变量，函数返回后就会失效。为了将节点移回，我们需要正确连接它们，使得`x->next`指向`sorted`中的第一个节点，`x->prev`指向最后一个节点。仅当`sorted`非空时才应执行此操作，否则会使`x`的`prev`和`next`指向一个即将被释放的变量。将节点移回`x`的函数可能如下所示：

```
void move_links(list x, list y)
{
if (!is_empty(y)) {
connect(x, front(y));
connect(last(y), x);
}
}
```

如果调用该函数时`x`非空，那么原有的节点将会丢失，除非`y`为空（此时`x`保持不变）。对于我们的`selection_sort()`函数来说，这不是问题。我们总是有一个空的`x`，因此即使`y`也为空，我们仍然能得到正确的结果。如果你想要一个始终能正常工作的版本，可以先释放`x`的节点。这可以确保在修改`x`的链接时不会发生内存泄漏，并且由于`free_links()`会将输入设置为空列表，我们就能保证之后`x`为空。这样的版本可能如下所示：

```
void move_links(list x, list y)
{
free_links(x);
if (!is_empty(y)) {
connect(x, front(y));
connect(last(y), x);
clear_list(y);
}
}
```

在这里，我们还清空了`y`，以避免它仍然指向现在属于`x`的节点。对于`selection_sort()`来说，`sorted`在移动节点后就会超出作用域，因此这不是问题；但在更通用的场景下，我们应该让`y`处于不再引用不属于它的节点的状态。

另一种实现方式可能如下所示：

```
void move_links(list x, list y)
{
free_links(x);
if (!is_empty(y)) {
*x = *y;
connect_neighbours(x);
clear_list(y);
}
}
```

在这里，我们将`y`的全部内容（包括`prev`和`next`指针）赋值给`x`。这很可能比两次调用`connect()`以及各调用一次`front()`和`last()`更快。它正确设置了`x`的指针，但我们仍然需要让首尾节点指回`x`，这正是`connect_neighbours()`所做的事情。

如果能够快速地将`struct link`的全部内容从一个地址复制到另一个地址，那么这个版本比之前的版本更快。当节点只包含两个指针和一个整数时，情况确实如此。如果你在节点中打包了更多数据，那么权衡可能会发生变化。如果你使用泛型列表（第14章），其中节点携带的数据超出了`struct link`结构体所包含的范围，那么你只会复制节点的一部分（详见第14章）。然而，当节点是列表的头节点时，这不会成为问题。

## 插入排序

插入排序算法的工作原理是扫描整个列表，在当前值后方维护一个已排序的子列表，并在每次迭代中取出下一个值，将其插入到当前索引后方已排序的正确位置。如果对数组进行排序，我们通过向左交换元素来插入下一个值，直到找到正确位置；但对于链表，我们可以直接解除下一个值的链接，并将其插入到已排序序列中。

```
void insertion_sort(list x)
{
list_head sorted = init_list_head(sorted);
struct link *p = front(x);
while (p != x) {
struct link *next = p->next;
unlink(p);
insert_sorted(&sorted, p);
p = next;
}
move_links(x, &sorted);
}
```

在这个实现中，`p`遍历整个列表，我们逐个解除值的链接并插入到`sorted`列表中，最后再将`sorted`列表移回`x`。这与在数组中的实现方式类似，但由于我们是从`x`中解除链接，因此可以稍微简化代码。我们可以迭代地移除列表的头部——当我们持续解除`p`的链接时，`p`始终指向头部。于是代码变为：

```
void insertion_sort(list x)
{
list_head sorted = init_list_head(sorted);
while (!is_empty(x)) {
struct link *p = front(x);
unlink(p);
insert_sorted(&sorted, p);
}
move_links(x, &sorted);
}
```

给定一个已排序列表和一个链接，将链接插入到正确位置是直接的。遍历列表，直到找到第一个值大于待插入链接的节点，然后将新链接插入到该节点之前。

```
void insert_sorted(list x, struct link *link)
{
struct link *p = front(x);
while (p != x && p->value < link->value)
p = p->next;
link_before(p, link);
}
```

存在一种可能性：新链接的值大于列表中所有链接的值（至少当列表为空时会发生这种情况）。然而，对于我们的循环链表，如果在循环条件中先测试终止条件再测试当前链接的值`p->value`，就能像处理其他链接一样处理这种情况。如果我们在遇到更大值之前到达了列表末尾，那么新链接应放在列表末尾，这意味着将其放在列表头部之前——这正是我们正在做的。

这个`insert_sorted()`函数从左侧开始搜索，并在找到更大值时停止。它完成了预期功能，但搜索方向与传统数组版插入排序相反。如果使用这种插入方式进行排序，相同值的链接顺序会被反转；用算法术语来说，这个实现是“不稳定的”。如果我们希望保留相同值链接的原有顺序，应将新链接放在现有相同值链接的后面，而不是前面。不过修复起来很简单：从右侧而非左侧插入。

```
void insert_sorted(list x, struct link *link)
{
struct link *p = last(x);
while (p != x && p->value > link->value)
p = p->prev;
link_after(p, link);
}
```

## 归并排序

归并排序是一种分治算法，这意味着我们寻求一种递归的排序解决方案。其思路是：将列表分成两部分，递归地对它们进行排序，然后合并结果。递归的基准情况是列表为空或长度为1，此时列表已经有序。

```
void merge_sort(list x)
{
if (is_empty(x) || front(x)->next == x)
return; // 长度为零或一的列表已排序
list_head y = init_list_head(y);
split_list(x, &y);
merge_sort(x); merge_sort(&y);
merge(x, &y);
}
```

列表`y`分配在栈上，因为无需在堆上为其分配内存。

## 链表算法

在数组版的归并排序中，分割通常意味着将前半部分元素放入第一个列表，后半部分元素放入第二个列表。这在数组中很容易实现，因为我们可以通过索引来标识序列，获取中间索引只需将序列长度除以二。然而对于链表，我们必须遍历所有链接来统计长度，然后再回溯列表找到应该断开的位置。一个更简单的解决方案是遍历列表，每隔一个链接就将其移动到另一个列表。

```c
void split_list(list x, list y)
{
    assert(is_empty(y));
    struct link *p = front(x);
    while (p != x) {
        struct link *q = p->next;
        unlink(p); append_link(y, p);
        if (q == x) return;
        p = q->next;
    }
}
```

我们让 `p` 遍历列表，并用 `q` 指向 `p` 后面的链接。解除 `p` 的链接并将其移动到另一个列表，然后更新 `p`，从而跳过 `q`，使 `q` 保留在原列表中。如果 `q` 是列表的头部，我们不应跳过它——否则会回到列表起点——因此当这种情况发生时，我们中断迭代并从函数返回。

合并两个已排序列表意味着遍历它们，每次迭代中取出两个列表前端中较小的元素，放入输出列表。可以这样实现：

```c
void merge(list x, list y)
{
    list_head merged = init_list_head(merged);
    struct link *p = front(x), *q = front(y);
    while( (p != x) && (q != y) ) {
        struct link *smallest;
        if (p->value < q->value) {
            unlink(p);
            smallest = p; p = p->next;
        } else {
            unlink(q);
            smallest = q; q = q->next;
        }
        append_link(&merged, smallest);
    }
    concatenate(&merged, x);
    concatenate(&merged, y);
    move_links(x, &merged);
}
```

我们将 `p` 和 `q` 分别指向两个列表的起始位置。然后只要未到达任一列表的末尾，就继续循环：找出两个值中较小的那个，解除其链接（并将对应指针移动到下一个链接）。解除链接后我们仍能获取 `p->next` 和 `q->next`，因为在解除链接操作中我们保留了链接的指针。当然，在追加链接后这些指针会指向别处，但我们是在更新指针之后才进行追加操作的。我们将最小的链接追加到输出列表中。当到达任一列表的末尾时，循环结束。除非一开始两个列表都为空，否则另一个列表会剩余一些元素，但我们知道这些元素都大于当前结果中的元素，因此可以直接将它们连接到结果末尾。我们无需测试哪个列表为空，因为即使连接两个列表，其中一个为空也不会造成任何问题。我们通过 `x` 返回结果，因此最后一步是将合并后的链接移回 `x`。选择通过 `x` 返回是一种设计决策，但通过其中一个输入列表返回可以避免在堆上分配结果列表。无论如何，输入列表在此过程中都会被销毁；我们已经移走了它们的所有链接。

由于在合并时我们从列表中移除了链接，可以稍微简化代码。如果我们将结果复制到输出中，原始列表将保持不变，并且需要遍历变量 `p` 和 `q`。因此，如果你想要一个不销毁输入的 `merge()` 函数，只需对上述函数稍作修改。但既然我们确实会销毁输入，不妨充分利用这一点。我们可以直接获取列表的前端元素，并在每次迭代中解除最小元素的链接，而不是使用变量 `p` 和 `q`。这样的实现可能如下所示：

```c
void merge(list x, list y)
{
    list_head merged = init_list_head(merged);
    while( !is_empty(x) && !is_empty(y) ) {
        struct link *smallest =
            (front(x)->value < front(y)->value)
            ? front(x) : front(y);
        unlink(smallest);
        append_link(&merged, smallest);
    }
    concatenate(&merged, x);
    concatenate(&merged, y);
    move_links(x, &merged);
}
```

这里，我们同样在两个列表都还有链接时循环，但直接从列表前端选取最小的链接。我们解除链接并追加，`unlink()` 操作会使 `smallest->next` 成为其列表的新前端，因此我们仍然可以访问它。除此之外，该函数的工作方式与前一个版本相同。

### 快速排序

快速排序算法因其操作开销低而得名。其理论预期运行时间并不优于归并排序，但在移动对象时涉及的操作更少且更简单——至少在数组上是如此。如果对链表进行快速排序，操作就没那么简单了。不过，我们仍然可以实现它，以了解该算法如何在列表上工作。

快速排序也是一种分治算法，其递归的基准情况与归并排序相同——空列表或只有一个元素的列表已经是有序的。递归情况同样将列表分成两部分，但策略不同。我们从列表中选取一个值，即*基准值*，然后将列表分成小于或等于基准值的元素和大于基准值的元素两部分。我们对这两部分分别排序。现在，由于一部分中的所有元素都小于另一部分中的所有元素，并且这两部分都已排序，因此将两者连接起来就能得到有序列表。

危险之处在于完全按照我描述的方式操作，因为你最终可能会得到其中一部分为空的情况。例如，如果基准值是列表中的最大元素，那么所有元素都小于或等于它。这样我们就会对原始数据进行递归，陷入无限递归。为避免这种情况，我们在递归时将基准值单独取出，并在排序完成后将其放回两个有序列表之间。它必须大于或等于第一个列表中的所有元素——因为我们正是这样构造列表的——这样我们仍然能得到一个有序列表。

完整的算法（不包括分区部分）如下所示：

```c
void quick_sort(list x)
{
    if (is_empty(x) || front(x)->next == x)
        return; // 长度为零或一的列表已排序
    // 移除基准值，以确保每次递归都减小问题规模
    struct link *first = front(x); unlink(first);
    int pivot = first->value;
    list_head y = init_list_head(y);
    partition(x, &y, pivot);
    quick_sort(x); quick_sort(&y);
    append_link(x, first); // 将 first 重新放回列表
    concatenate(x, &y);
}
```

分区操作看起来很像我们之前见过的许多函数。遍历链表，当遇到值大于基准值的节点时，将其移除并放入第二个列表：

```c
void partition(list x, list y, int pivot)
{
    assert(is_empty(y));
    struct link *p = front(x);
    while (p != x) {
        struct link *next = p->next;
        if (p->value > pivot) {
            unlink(p); append_link(y, p);
        }
        p = next;
    }
}
```

我认为到现在为止，你已经掌握了双向循环链表。大多数针对它们的算法看起来都像我们之前见过的东西，并且都涉及更新 `prev` 和 `next` 指针——因为链表本质上只有这些——而且通常涉及简单的链接和取消链接操作。祝你实验列表时玩得开心；我们将进入下一个主题。