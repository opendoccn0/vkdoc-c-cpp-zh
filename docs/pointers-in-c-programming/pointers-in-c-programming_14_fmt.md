# 14. 泛型列表和树

现在我们回到列表和树，并考虑如何使它们像我们在第 10 章中使动态数组泛型化那样变得泛型化。我们在那里使用的技术，即使用 `void` 指针或使用宏生成代码，同样适用于列表和树，但我们将采用不同的方法。

对于列表和树，我们处理的不是连续分配的内存块，因此原则上，链接和节点可以具有任意大小。泛型数据结构需要知道定义链接或节点的位，但如果我们分配内存来存储链接和节点旁边的额外数据，这完全不会影响泛型代码。如果我们将链接或节点结构放入用户数据结构中，泛型代码就可以使用它们。我们必须让用户来分配所有数据。如果泛型代码不知道用户数据，它就无法为其分配空间，也无法初始化它——但一旦内存存在，它作为更大块的一部分被分配就无关紧要了。

然而，我们无法完全独立于用户数据来实现数据结构。例如，我们需要一种删除链接和节点的方法。也许我们可以从结构中取消链接和节点的链接，并将其返回给用户，让他来释放它们，从而解决这个问题。或者，我们可以让用户提供一个函数指针来处理释放操作。对于搜索树，我们需要比较节点以保持搜索树的顺序，这里我们需要用户提供一个比较运算符。函数指针是一个自然的选择。通常，用户必须为各种操作提供函数。这是一个设计选择：他们是在调用数据结构操作时提供一个函数，还是我们应该将函数与数据结构一起存储，通常会是这两种方法的混合。在接下来的章节中，我们将采用混合方式，对于预期在数据结构实例生命周期内保持恒定的操作，我们将函数指针添加到列表和树中；对于预期用户可能希望使用不同回调的操作，我们将函数指针参数添加到操作中。

## 泛型链表

如果我们从（双向）链表中移除所有用户数据（在之前的实现中，这些数据仅仅是一个整数），那么剩下的就只有指向链表节点的两个指针。

```c
typedef struct link {
    struct link *prev;
    struct link *next;
} link;
```

我们对链表节点执行的大多数操作并不关心节点中的数据；它们只操作指针，而这些函数在我们精简后的结构上同样能正常工作。

```c
static inline
void connect(link *x, link *y)
{ x->next = y; y->prev = x; }
static inline
void connect_neighbours(link *x)
{ x->next->prev = x; x->prev->next = x; }
static inline
void link_after(link *x, link *y)
{
    y->prev = x; y->next = x->next;
    connect_neighbours(y);
}
static inline
void link_before(link *x, link *y)
{
    link_after((x)->prev, y);
}
// 这次，unlink 会将 x 的指针设置为 NULL。
// 我们不希望回调函数在节点被移除后修改链表。
static inline
void unlink(link *x)
{
    if (!x->prev || !x->next) return;
    x->next->prev = x->prev;
    x->prev->next = x->next;
    x->prev = x->next = 0;
}
```

然而，对于链表节点，我们可能希望存储函数指针，以便用户能够对其进行参数化。我将添加一个用于释放节点内存的函数和一个用于打印节点的函数。当然，你可能需要的操作取决于你的具体应用。你可能不需要打印链表，因此可以省略该函数。你的应用程序可能持有所有待删除节点的引用，因此链表无需了解释放函数。另一方面，你可能还有其他希望链表提供的操作，这些操作将依赖于用户提供的函数。无论你向链表添加哪些函数，你需要编写的代码都将是类似的。

我将编写一个包含函数指针的结构体，并将其命名为 `list_type`。当你创建一个新链表时，必须通过这样一个 `struct` 来提供其“类型”。一个链表将包含这些函数以及我们用于循环链表的“头”节点。

```c
typedef struct list_type {
    void   (*free)(link *);
    void  (*print)(link *);
} list_type;
typedef struct list {
    link head;
    list_type type;
} list;
```

我们在第 4 章中使用的许多链表操作只需要稍作修改，就能与新的 `list` 结构配合使用。我们需要操作 `struct` 中的 `head` 成员，而不是直接操作链表中的哑元元素。除此之外，并没有什么令人惊讶的地方：

```c
static inline
link *head(list *x)  { return &x->head; }
static inline
link *front(list *x) { return head(x)->next; }
static inline
link *back(list *x)  { return head(x)->prev; }
static inline
bool is_empty(list *x) { return head(x) == front(x); }
static inline
void append(list *x, link *link)  { link_before(head(x), link); }
static inline
void prepend(list *x, link *link) { link_after(head(x), link); }
```

要创建一个链表，我们需要用户提供一个 `list_type`。然后我们可以分配 `list` 结构，将 `head` 成员中的指针设置为指向 `head` 自身，并将链表指针复制到新的 `struct` 中。

```c
list *new_list(list_type type)
{
    list *list = malloc(sizeof *list);
    if (list) {
        *list = (struct list){
            .head = { .next = &list->head,
                      .prev = &list->head },
            .type = type
        };
    }
    return list;
}
```

我选择将函数指针复制到 `struct` 中，而不是持有一个指向 `list_type` 对象的指针。这是一个有些随意的选择。它使用户无需担心 `list_type` 对象的内存管理，但代价是每个 `list` 结构中都包含 `list_type` 的副本。然而，我预计在我设想的应用中，同一类型的链表不会有很多。节点可能很多，所以如果不需要，我不会将函数指针放在那里——无论如何，链表实现不会知道我在用户定义的节点中放了什么——但我可以接受将指针嵌入到链表对象中。

要释放一个链表，我们必须遍历所有节点并释放它们。我们有内嵌的 `free` 函数指针来帮助我们。然而，我们必须对用户在此处提供 `NULL` 指针的情况做出选择。我们可以将其视为错误并忽略该问题。如果我们尝试调用该函数，程序会崩溃，但如果我们不允许 `NULL` 指针，这将是接口的一部分。我们也可以决定提供一个默认函数，例如 `free()`。这样，如果用户没有提供函数，我们就假设节点是堆分配的对象，可以使用 `free()` 来释放。我将选择第三种方案：如果没有提供 `free` 函数，那么我们就不释放节点。

```c
void free_list(list *x)
{
    void (*free_link)(link *) = x->type.free;
    // 只有当我们有 free 函数时才能释放。
    // 否则，假设我们不应该释放。
    if (free_link) {
        link *lnk = front(x);
        while (lnk != head(x)) {
            link *next = lnk->next;
            free_link(lnk);
            lnk = next;
        }
    }
    free(x);
}
```

用户可能会将栈分配或全局变量放入链表中。谁知道用户在你没注意的时候会做什么？只要他们没有提供 `free` 函数指针，我们就不会释放节点。如果他们希望释放节点，就必须提供一个函数——否则，这里可能会发生内存泄漏。这是一个设计选择，你可以选择不同的做法。

对于打印链表，我将做出不同的选择。如果用户没有提供打印函数，我将提供一个默认的打印函数：

```c
// 默认打印函数
static void print_link(link *lnk)
{
    printf("%p", (void *)lnk);
}
void print_list(list *x)
{
    void (*print)(link *) =
        (x->type.print) ? x->type.print : print_link;
    printf("[ ");
    for (link *lnk = front(x);
         lnk != head(x); lnk = lnk->next) {
        print(lnk);
        putchar(' ');
    }
    printf("]\n");
}
```

这同样是一个随意的选择。

对于某些操作，我们可能希望向操作本身（而非链表）提供一个函数指针。有些操作我们可以想象需要对其本身进行参数化，而不是期望每次调用该操作都使用一个（链表）全局回调。例如，我们可能想要一个函数，用于查找链表中满足某个谓词的下一个节点。该谓词是操作的一部分，而不是链表的属性，它为我们提供了一种遍历链表子集的方法。我们可以像这样实现这样一个函数：

```
link *find_link(list *x, link *from, bool (*p)(link *))
{
    for (link *lnk = from;
         lnk != head(x);
         lnk = lnk->next) {
        if (p(lnk)) return lnk;
    }
    return 0;
}
```

在这里，我们从节点 `from` 开始向后搜索直到链表末尾，如果找到满足谓词 `p`（一个以节点为输入并返回布尔值的函数）的节点，我们就返回它。如果没有找到节点，则返回 NULL；这似乎是表明我们无法找到搜索目标的好方法。

如果你想遍历节点，你应该从链表的第一个元素（头节点之后的节点，对于链表 `x` 来说是 `front(x)`）开始，并像这样使用该函数：

```
for (link *lnk = find_link(x, front(x), p);
     lnk;
     lnk = find_link(x, lnk->next, p)) {
    // 执行某些操作
}
```

如何编写一个能够查看用户数据的谓词，以及如何从节点中获取用户数据，将在后面介绍。请注意，你必须在增量部分从 `lnk->next` 继续搜索。否则，你会立即再次得到 `lnk`，因为它已经满足了谓词（除非你在“执行某些操作”中改变了这一点）。

在第 4 章中，我们有一个函数可以删除所有具有特定值的节点。借助函数指针，我们可以将其泛化，同时得到一个泛型函数。给这个函数（我们称之为 `delete_if()`）一个谓词函数指针作为参数，然后删除满足该谓词的节点。

```
void delete_if(list *x, bool (*p)(link *))
{
    void (*free)(link *) = x->type.free;
    link *lnk = front(x);
    while (lnk != head(x)) {
        link *next = lnk->next;
        if (p(lnk)) {
            unlink(lnk);
            if (free) free(lnk);
        }
        lnk = next;
    }
}
```

要删除一个链接，我们当然需要类型中的 `free` 指针。如果它为 NULL，我们就无法释放链接，但我们会始终调用 `unlink()`，因此该链接仍会从列表中移除。

我认为这些操作对于我们的列表来说已经足够了。我相信你可以根据给出的示例，自行推导出如何添加更多函数。现在，是时候探索如何向链接提供用户数据了，因为列表实现本身并不了解这些数据。无论如何，用户数据必须向列表提供 `link` 结构，并且我们应该能够根据需要，在用户结构和链接结构之间进行强制类型转换。

### 强制转换为链接类型

正如我们在第 13 章中看到的，我们可以利用一个技巧来实现某种形式的多态：如果你将数据放在 `struct` 的顶部，那么在正确地进行强制类型转换后，它看起来就会像那种类型的数据。假设你有一个类型 `T`，并且我们定义：

```
typedef struct S {
    T t;
    // 更多内容
} S;
```

那么，我们可以将任何指向类型 `S` 的对象的指针强制转换为 `T` 指针，并将 `S` 对象的顶部视为 `T` 对象；同时，我们也可以将指针从 `T *` 强制转换回 `S *`，从而得到原始对象。不过，这里需要小心。你不能安全地将任意 `T *` 强制转换为 `S *`。显然，你不能解引用并将任何 `T` 对象当作 `S` 对象来访问——这样的对象不会有“更多内容”的数据。根据指针的表示方式，你甚至可能无法将所有指向 `T` 的指针表示为指向 `S` 的指针，因为结构体 `S` 可能有更严格的对齐要求，这会影响指针的表示。但是，如果你只处理指向类型 `S` 的对象的指针，那么你可以安全地将它们强制转换为 `T *`，将这些指针传递给函数，并取回结果；而你得到的 `T *` 指针——因为它们实际上指向的是 `S` 对象——可以强制转换回 `S *`。

对于列表而言，这意味着如果我们把一个 `link` 作为 `struct` 的第一个元素，我们就可以定义包含任意数据的链接 `struct`。列表的 `head` 的类型是 `link`，而不是我们定义的更大的链接类型，因此你未必能将 `head` 链接强制转换为用户类型，但一开始你就不应该这样做。它不包含任何用户数据。前面提到的通用列表函数不会使用列表头来调用用户函数，而且如果你愿意，也很容易避免这种情况。

举个例子，我们可能需要一个整数列表，我们可以为链接定义这个 `struct`：

```
struct int_link {
    link link;
    int value;
};
typedef struct int_link ilink;
ilink *new_int_link(int value)
{
    ilink *lnk = malloc(sizeof *lnk);
    if (lnk) lnk->value = value;
    return lnk;
}
```

`list_type` 中的 `print` 和 `free` 指针是接受 `link` 作为参数的函数，但如果我们只插入指向 `ilink` 的指针，那么在我们打算用于整数列表的函数中，就可以安全地将 `link *` 强制转换为 `ilink *`，并且我们可以将整数列表的类型定义为：

```
void print_int_link(link *lnk)
{
    printf("%d", ((ilink *)lnk)->value);
}
void free_int_link(link *lnk)
{
    free(lnk); // 无需特殊处理
}
list_type int_list = {
    .free = free_int_link,
    .print = print_int_link
};
```

我们可能用于 `find_link()` 或 `delete_if()` 的谓词，可以检查链接中的值是否为偶数，只需将链接强制转换为整数链接类型并检查值即可：

```
bool is_even(link *l)
{
    ilink *link = (ilink *)l;
    return link->value % 2 == 0;
}
```

你可以像下面这个小程序一样使用整数列表：

```
int main(void)
{
    list *x = new_list(int_list);
    for (int i = 0; i < 10; i++) {
        append(x, (struct link *)new_int_link(i));
    }
    print_list(x);
    ilink *lnk = (ilink *)find_link(x, front(x), is_even);
    printf("%d\n", lnk->value);
    for (link *lnk = find_link(x, front(x), is_even);
         lnk;
         lnk = find_link(x, lnk->next, is_even)) {
        printf("%d ", ((ilink *)lnk)->value);
    }
    printf("\n");
    delete_if(x, is_even);
    print_list(x);
    free_list(x);
    // 使用栈分配的链接
    ilink l1 = { .value = 13 };
    ilink l2 = { .value = 42 };
    struct list_type type = {
        .print = print_int_link,
        .free = 0 // 不要释放栈分配的链接
    };
    x = new_list(type);
    append(x, (struct link *)&l1);
    append(x, (struct link *)&l2);
    print_list(x);
    free_list(x);
    return 0;
}
```

### 使用偏移量

将 `link struct` 放在用户自定义链接结构的顶部，在你想将数据用于多个通用数据结构时，这种方法工作得很好。但想象一下，你想将数据放入多个链表——或者同时放入一个链表和一个树中。如果通用 `struct` 必须位于你的 `struct` 顶部，那么你就需要复制实际数据，以便它能放入多个对象中。或者将数据放在别处，只在链接和节点中保留指向它的指针。必须将通用 `struct` 放在数据 `struct` 的顶部似乎限制性太强了，这是因为无论你是否将通用数据放在结构体的顶部，通用代码都能正常工作。这些代码只需要它们的地址，并不关心这些地址是否位于你的 `struct` 的零偏移处。问题在于如何从通用代码中取回你的数据 `struct`。有一种解决方案可以让你将通用结构（或多个结构）嵌入到你想要的任何位置。

# 链表

假设我想将同一份数据放入两个链表中，一个让我按正向顺序遍历，另一个让我按反向顺序遍历。我知道我们用一个双向链表就能做到这一点，但请先顺着这个思路；这只是一个例子。我们需要将同一个对象链接到两个独立的链表中，因此它需要包含两个 `link` 结构。它可能看起来像这样：

```c
typedef struct double_link {
  link forward_link;
  link backward_link;
  int value;
} dlink;
dlink *new_dlink(int value)
{
  dlink *link = malloc(sizeof *link);
  if (link) link->value = value;
  return link;
}
```

如果我给你一个 `link *` 指针，而你想查看 `dlink *` 指针，你该如何获取它？在一般情况下，答案是：你无法获取。我们没有一种通用的方法来确定我们指向的是 `dlink` 中的 `forward_link` 还是 `backward_link` 部分。也许我们可以使用一些（可能不可移植的）技巧，但我怀疑在完全可移植的 C 语言中能做的事情不多。然而，我们并不是随意接收随机的 `link *` 值。我们知道我们从哪个链表中获取了一个链接。如果它来自正向链表，那么我们的 `link *` 必须指向 `forward_link`；如果它来自反向链表，那么它必须指向 `backward_link`。如果我知道 `link *` 指向的是这两个中的哪一个，我就能获取包含该链接的 `dlink` 结构的地址。

来自 `<stddef.h>` 的 `offsetof()` 宏（我们之前见过）告诉我们任何成员在 `struct` 中的偏移量。如果我调用

```
offsetof(dlist, forward_link)
```

我将得到 `forward_link` 在 `dlink` 中的偏移量。这个值是我需要从 `dlink` 的开头移动多少字节（技术上来说是 `char`）才能到达 `forward_link`。因此，对于一个指向 `dlink` 的指针 `p`，`forward_link` 将位于

```
(char *)p + offsetof(dlist, forward_link)
```

这里需要 `(char *)` 强制转换，因为 `offsetof()` 给出了要前进的字节数，但直接加到 `p` 上会以 `sizeof(dlink)` 为单位进行移动。无论如何，如果我能通过加上这个偏移量从指向 `dlink` 的指针到达其 `forward_link`，那么我也能反向操作。如果我有一个指向 `forward_link` 的指针，我可以减去

```
offsetof(dlist, forward)
```

并得到它所在的 `dlink`。以下宏将利用这个计算，从指向结构体内部成员的指针获取包含该成员的结构体：

```c
#define struct_ptr(p, type, member) \
  ((type *)((char *)p - offsetof(type, member)))
```

在下面的代码中，我们使用这个 `struct_ptr()` 宏从其内部的两个通用 `link struct` 中获取用户自定义的链接。请注意，我们必须为两种链表类型提供不同的函数，因为 `struct_ptr()` 宏需要知道我们使用的是哪个成员。回调函数会知道我们应该使用哪个嵌入的链接，并且这是在此实现中我们能够跟踪这一点的唯一方法。

```c
void print_dlink(dlink *link)
{
  printf("%d", link->value);
}
void print_forward(link *link)
{
  print_dlink(struct_ptr(link, dlink, forward_link));
}
void print_backward(link *link)
{
  print_dlink(struct_ptr(link, dlink, backward_link));
}
void free_dlink(dlink *link)
{
  // 我们必须从两个链表中都取消链接
  // 然后才能安全地释放该链接。
  unlink(&link->forward_link);
  unlink(&link->backward_link);
  free(link);
}
void free_forward(link *link)
{
  free_dlink(struct_ptr(link, dlink, forward_link));
}
void free_backward(link *link)
{
  free_dlink(struct_ptr(link, dlink, backward_link));
}
list_type forward_type = {
  .free  = free_forward,
  .print = print_forward
};
list_type backward_type = {
  .free  = free_backward,
  .print = print_backward
};
bool is_forward_even(link *l)
{
  dlink *link = struct_ptr(l, dlink, forward_link);
  return link->value % 2 == 0;
}
int main(void)
{
  list *forward = new_list(forward_type);
  list *backward = new_list(backward_type);
  if (!forward || !backward) abort(); // 错误处理
  for (int i = 0; i < 10; i++) {
    dlink *link = new_dlink(i);
    prepend(forward, &link->forward_link);
    prepend(backward, &link->backward_link);
  }
  print_list(forward);
  print_list(backward);
  // 尝试修改 forward 中的第一个链接...
  dlink *link = struct_ptr(front(forward), dlink, forward_link);
  link->value = 42;
  // 现在两个链表都发生了变化（因为它们是同一个链接）
  print_list(forward);
  print_list(backward);
  // 删除偶数...
  delete_if(forward, is_forward_even);
  // 从两个链表中移除它们
  print_list(forward);
  print_list(backward);
  free_list(forward);
  free_list(backward);
  return 0;
}
```

# 通用搜索树

对于搜索树，我们同样可以采用与列表类似的处理方式。我们可以创建一个通用的 `struct`，仅包含节点的结构，并让用户分配包含此类 `node` 结构的更大对象。`node` 结构可能如下所示：

```c
typedef struct node {
  struct node *parent;
  struct node *left;
  struct node *right;
} node;
```

本章我选择了一个带有父指针的节点。我们将实现的大多数操作并不需要这个额外的指针，但我希望能够通过指向节点的指针从树中删除节点。当树中存储的数据独立于树存在时（如果节点仅仅是嵌入的 `struct`，情况便是如此），仅通过指针就能从树中移除节点会非常方便。如果我们有一个节点，但不知道它属于哪棵树，我们仍然可以将其移除。有了 `parent` 指针，我们就能做到这一点。否则，我们需要通过搜索来找到节点在树中的位置，而这只有在同时拥有树的引用时才能做到——但我们可能并没有这个引用。稍后实现删除操作时，你将看到我们如何利用 `parent` 指针来完成这一任务。

对于树结构，我们需要函数指针来处理无法直接从通用节点完成的操作。与列表类似，我会在类型中添加 `print` 和 `free` 函数，但我们还需要一些能够比较节点的功能，以便确定节点的顺序。这里，我们可以选择使用节点上的比较函数，但我将比较过程拆分为两步。第一步是从节点中获取一个*键*（即节点中用于比较的相关数据），第二步是比较键。这将使搜索树更容易用作表。例如，如果我们想要一个从字符串到整数的表，节点需要同时保存作为键的字符串和作为值的整数，但当我们在树中查找字符串时，我们不需要为此创建一个节点。我们可以仅使用字符串作为键来进行查找。

我将按如下方式实现函数指针表和树 `struct`：

## 树结构定义

以下是树的核心数据结构定义：

```c
typedef struct stree_type {
void const *   (*key)  (node *n);
int            (*cmp)  (void const *x,
void const *y);
void           (*print)(node *n);
void           (*free) (node *n);
} stree_type;
typedef struct stree {
node root; // 哑节点
stree_type type;
} stree;
```

在 `stree` 结构中，我们使用一个哑 `node` 作为树的根。哑节点的用途与所有哑元素相同；我们可以避免处理一些特殊情况。如果我们有一个树的哑根，就可以确保所有“真实”节点都有一个非 NULL 的 `parent` 指针。真正的树将从根的左子节点开始。

## 接口

这是我们将要实现的接口：

```c
stree    *new_tree(stree_type type);
static inline bool is_empty_tree(stree *tree)
{ return tree->root.left == 0; }
void   insert_node(stree *tree, node *n);
void    print_tree(stree *tree);
void     free_tree(stree *tree);
node    *find_node(stree *tree, void const *key);
void   remove_node(node *n);
void   delete_node(stree *tree, node *n);
static inline
bool contains(stree *tree, void const *key)
{ return !!find_node(tree, key); }
static inline
void delete_key(stree *tree, void const *key)
{
node *x = find_node(tree, key);
if (x) delete_node(tree, x);
}
```

给定一个类型 `struct`，我们可以创建一棵树。我们可以检查它是否为空（如果哑根的左子节点为 NULL，则为空）。我们可以插入节点、打印和释放树，这些功能不言自明。我们将有一个通过键查找节点的函数（如果没有具有给定键的节点，则返回 NULL）。我们可以从树中移除一个节点——它会将其从树结构中移除，但不会删除它。此函数不需要树作为输入。我们可以用它来将我们拥有引用的节点与其所在的树解耦，而无需拥有树的引用。我们也可以删除一个节点，它会将其从结构中移除，然后使用存储的 `free` 函数。为此，你需要树，因为树保存了 `free` 指针。如果你想检查树中是否存在某个键，可以获取相应的节点并检查它是否为 NULL。如果你想删除一个键，也可以找到该节点，如果它不为 NULL，则将其删除。

## 初始化函数

分配树的函数没有什么特别之处。我们必须要求提供 `key` 和 `cmp` 函数，因为它们对于搜索树的运行至关重要，但除此之外，它只是一个简单的初始化函数。

```c
stree *new_tree(stree_type type)
{
// key 和 cmp 总是必需的。其余
// 是可选的。
if (!(type.key && type.cmp)) return 0;
stree *tree = malloc(sizeof *tree);
if (tree) {
*tree = (stree) {
.root = { .parent = 0, .left = 0, .right = 0 },
.type = type
};
}
return tree;
}
```

## 查找位置

在树中搜索时，我们使用一个修改过的 `find_loc()` 函数。它必须使用树类型中的 `key` 和 `cmp` 函数进行比较。除此之外，它遵循与第 12 章相同的逻辑。

```c
// 查找父节点和子节点
node **find_loc(stree *tree, void const *key,
node **n, node **p)
{
void const * (*get_key)(node *n) = tree->type.key;
int (*cmp)(void const *x, void const *y) = tree->type.cmp;
while (*n) {
int cmpres = cmp(key, get_key(*n));
if (cmpres == 0) return n;
*p = *n;
if (cmpres < 0) n = &(*n)->left;
else            n = &(*n)->right;
}
return n;
}
```

## 查找节点

一旦有了 `find_loc()`，查找节点的函数就很简单了：

```c
node *find_node(stree *tree, void const *key)
{
node *parent = &tree->root;
node **real_tree = &parent->left;
return *find_loc(tree, key, real_tree, &parent);
}
```

## 插入节点

当我们插入一个节点时，我们期望用户已经为其分配并初始化了内存，因此不会出现分配失败的情况。但是，我们需要处理新节点中的键已经存在于树中的情况，因为按照我们实现的树，不能有两个具有相同键的节点。一个简单的解决方案是移除旧节点。其语义是，如果我们将树用作表，那么我们已经用新值替换了该键的旧值。

```c
void insert_node(stree *tree, node *n)
{
node *parent = &tree->root;
node **real_tree = &parent->left;
void const *key = tree->type.key(n);
node **target = find_loc(tree, key, real_tree, &parent);
if (*target) { // 移除旧节点
delete_node(tree, *target);
}
*target = n;
n->parent = parent;
n->left = n->right = 0; // 叶子节点
}
```

在这个函数中，我们找到应该插入节点的位置，如果键已经存在，则删除旧节点。然后，我们将新节点插入到正确的位置，将节点的 `parent` 指针连接到其新的父节点，并将其子节点设置为 NULL，使其成为叶子节点。

`remove_node()` 函数的行为与我们之前使用的删除函数完全相同，只是我们不需要初始搜索节点。我们已经有了节点及其父节点，因此可以直接进行移除。如果节点有一个空的子节点，我们可以直接移除它；否则，我们必须用其最右侧的子节点替换它。

```c
node **rightmost(node **n, node **p)
{
    while ((*n)->right) {
        *p = *n;
        n = &(*n)->right;
    }
    return n;
}

void remove_node(node *n)
{
    if (!n->parent) {
        // 没有父节点的节点不在树中
        // （它们可能之前已被移除）
        return;
    }
    // 获取要替换的位置。
    node **loc = (n == n->parent->left)
                     ? &n->parent->left : &n->parent->right;

    if (!(n->left && n->right)) {
        // 有一个空子节点...
        *loc = n->left ? n->left : n->right;
        if (*loc) (*loc)->parent = n->parent;
    } else {
        node *rm_parent = n;
        node **rm_ref = rightmost(&n->left, &rm_parent);
        node *rm = *rm_ref;
        *rm_ref = rm->left;
        if (*rm_ref) (*rm_ref)->parent = rm_parent;

        // 我们现在不能简单地移动值，而必须
        // 重新连接指针...
        *loc = rm; // 使 *loc 指向 rm
        *rm = *n;  // 复制结构体（即指针）
        // 像这样复制结构体时，我们只复制
        // 它们类型中包含的位，因此只复制
        // 三个指针，而不复制实际节点中可能存在的其他内容。
    }

    // 现在，为了使代码更安全，我们在调用 free 函数之前
    // 将指针置为 NULL。
    n->left = n->right = n->parent = 0;
}
```

我们在从调用返回之前将节点中的指针置为`NULL`。这在回调函数中调用`remove_node()`时很有帮助，因为这里的`NULL`指针可以防止我们进行任何不必要的递归，或访问可能已被释放的数据。

`delete_node()`函数移除节点，并使用存储的`free`函数来释放它：

```c
void delete_node(stree *tree, node *n)
{
    remove_node(n);
    if (tree->type.free)
        tree->type.free(n);
}
```

用于打印和释放树的函数需要使用函数指针，但除此之外它们没有变化。我在下面列出了递归版本；如果你愿意，欢迎实现非递归和栈释放的变体。

```c
// 这次仅使用递归；避免递归的技术
// 没有改变。
static void default_print(node *n)
{
    printf("", (void*)n);
}

void print_node(void (*print)(node *n), node *n)
{
    if (!n) return;
    putchar('(');
    print_node(print, n->left);
    putchar(','); print(n); putchar(',');
    print_node(print, n->right);
    putchar(')');
}

void print_tree(stree *tree)
{
    void (*print)(node *) =
        tree->type.print ? tree->type.print : default_print;
    print_node(print, tree->root.left);
}

void free_nodes_rec(void (*free)(node *n), node *n)
{
    if (!n) return;
    free_nodes_rec(free, n->left);
    free_nodes_rec(free, n->right);
    if (free) {
        // 在回调之前移除指针
        n->left = n->right = n->parent = 0;
        free(n);
    }
}

void free_tree(stree *tree)
{
    free_nodes_rec(tree->type.free, tree->root.left);
    free(tree);
}
```

假设我们想将相同的数据同时放入链表和树中——既然我们现在有了通用数据结构选项。我们可以使用`struct_ptr()`宏来获取包含用户数据的链接和节点的`struct`，这应该很直接。例如，我们可以在一个应用程序中使用它，该应用程序希望以某种给定顺序（例如，表中的插入顺序）存储字符串，同时能够高效查找并移除表中的字符串。一个包含节点、链接和字符串的数据类型可以这样定义：

```c
typedef struct ordered_string {
    node node;
    link link;
    char const *str;
} ostring;

ostring *new_ostring(char const *str)
{
    ostring *n = malloc(sizeof *n);
    if (!n) abort();
    n->str = str;
    return n;
}
```

打印和删除函数可以这样写：

```c
void print_ordered_string(ostring *str)
{
    printf("\"%s\"", str->str);
}

void free_ordered_string(ostring *str)
{
    // 从数据结构中移除...
    unlink(&str->link);
    remove_node(&str->node);
    // 然后释放...
    free(str);
}
```

我们不能直接将这些函数用于数据结构，因为它们的类型不匹配（并且对于回调，我们需要使用`contains()`从节点/链接转换到`ostring`），但一旦我们转换了链接和节点，就可以使用这些函数。当我们释放一个`ostring`时，应该同时从链表和树中移除它，因此我们使用`unlink()`和`remove_node()`函数。在这里，我们只有结构体而没有链表或树，这些函数不需要链表或树作为参数，只需要链接或节点，这非常有用。

为了获得搜索树的函数，我们必须将这些函数适配到其接口，并将它们放入`stree_type`结构体中：

```c
void const *strnode_key(node *n)
{ return struct_ptr(n, ostring, node)->str; }

int strnode_cmp(void const *x, void const *y)
{ return strcmp(x, y); }

void strnode_print(node *n)
{ print_ordered_string(struct_ptr(n, ostring, node)); }

void strnode_free(node *n)
{ free_ordered_string(struct_ptr(n, ostring, node)); }

stree_type strnode_type = {
    .key   = strnode_key,
    .cmp   = strnode_cmp,
    .print = strnode_print,
    .free  = strnode_free
};
```

同样地，对于链表接口：

```c
void strlink_print(link *lnk)
{ print_ordered_string(struct_ptr(lnk, ostring, link)); }

void strlink_free(link *lnk)
{ free_ordered_string(struct_ptr(lnk, ostring, link)); }

list_type strlink_type = {
    .print = strlink_print,
    .free  = strlink_free
};
```

如果我们现在想要一个按插入顺序存储字符串，并带有一个搜索树作为映射的数据结构，可以这样定义：

# 有序字符串数据结构

## 实现

```c
typedef struct ordered_strings {
    stree *map; list *order;
} ordered_strings;

ordered_strings *new_ordered_strings(void)
{
    ordered_strings *os = malloc(sizeof *os);
    if (!os) abort(); // 处理分配错误
    os->map = new_tree(strnode_type);
    os->order = new_list(strlink_type);
    if (!os->map || !os->order) abort(); // 处理错误
    return os;
}

void add_string(ordered_strings *os, char const *str)
{
    ostring *ostr = new_ostring(str);
    if (!ostr) abort(); // 处理分配错误
    insert_node(os->map, &ostr->node);
    append(os->order, &ostr->link);
}

void remove_string(ordered_strings *os, char const *str)
{
    node *n = find_node(os->map, str);
    if (n) {
        ostring *x = struct_ptr(n, ostring, node);
        free_ordered_string(x);
    }
}
```

当我们添加一个字符串时，将其追加到链表中，这样我们就有了插入顺序；同时将其插入到树中，以便快速查找。当我们移除一个字符串时，从树中找到数据并移除它，其中 `free_ordered_string()` 会同时从链表和树中移除它。

## 索引移除

如果你想按索引从有序链表中移除数据，可以这样实现，其中使用负索引将从链表尾部开始查找：

```c
link *take_front(list *x, int idx)
{
    for (link *lnk = front(x);
         lnk != head(x); lnk = lnk->next) {
        if (idx-- == 0) return lnk;
    }
    return 0;
}

link *take_back(list *x, int idx)
{
    for (link *lnk = back(x);
         lnk != head(x); lnk = lnk->prev) {
        if (idx-- == 0) return lnk;
    }
    return 0;
}

void remove_index(ordered_strings *os, int idx)
{
    link *lnk;
    if (idx < 0) {
        lnk = take_back(os->order, -idx - 1);
    } else {
        lnk = take_front(os->order, idx);
    }
    if (!lnk) {
        // 报告错误...
        return;
    }
    ostring *x = struct_ptr(lnk, ostring, link);
    free_ordered_string(x);
}
```

这些操作是线性时间复杂度的，因此可能不是你的最佳选择，但这些函数作为示例存在，所以我可以接受。

## 性能考虑

如果我们同时释放树和链表，释放顺序会影响运行时间。如果先删除链表，每个链接被删除时都会调用 `free` 函数。当函数被调用时，链接虽然已经解除链接，但再次解除链接并无大碍——`unlink()` 函数会识别出没有需要解除的链接并直接结束。同时，你还会从回调释放器中调用 `remove_node()`，这可能会触发对 `rightmost()` 的搜索。因此，每次删除都可能触发一次树搜索。然而，如果先删除树，树删除代码会在调用回调之前将节点的指针设为 `NULL`，这样其中的 `remove_node()` 调用就不会触发搜索。而 `unlink()` 调用永远不会触发搜索。因此，通过树来删除节点/链接会比通过链表删除更快，所以我们选择这样做。

```c
void free_ordered_strings(ordered_strings *os)
{
    free_tree(os->map);
    free_list(os->order);
    free(os);
}
```

## 使用示例

对于这个数据结构，我其实并没有想到什么令人兴奋的应用场景，但你可以在这里看到它的实际使用：

```c
int main(void)
{
    ordered_strings *os = new_ordered_strings();
    add_string(os, "foo");
    add_string(os, "bar");
    add_string(os, "baz");
    add_string(os, "qux");
    add_string(os, "qax");
    print_list(os->order);
    print_tree(os->map); printf("\n\n");
    printf("removing 'bar'\n");
    remove_string(os, "bar");
    print_list(os->order);
    print_tree(os->map); printf("\n\n");
    printf("Removing index 1 (baz)\n");
    remove_index(os, 1); // baz
    print_list(os->order);
    print_tree(os->map); printf("\n\n");
    printf("Removing index -3 (foo)\n");
    remove_index(os, -3);
    print_list(os->order);
    print_tree(os->map); printf("\n\n");
    printf("all done\n");
    free_ordered_strings(os);
    return 0;
}
```

## 泛型设计思考

只要我们能将内存分配委托给数据结构的用户，实现一个泛型数据结构并不困难。我们有一个最小的 `struct`，包含数据结构所需的信息，并且这个结构必须嵌入到用户的数据中。其他所有内容都通过泛型代码处理，并辅以函数指针形式的回调函数。在这方面，链表和树并没有什么特殊之处；你可以对任何允许用户处理内存分配的数据结构采用这种方法。