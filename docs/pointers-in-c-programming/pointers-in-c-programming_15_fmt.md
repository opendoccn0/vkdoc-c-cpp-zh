# 15. 引用计数垃圾回收

跟踪何时应该释放内存，以便我们始终记得执行释放操作，并且永远不对同一块内存调用两次`free()`，这有时会很复杂。在函数分配一些内存、使用它、然后在函数返回前释放它的场景中，几乎不会出现问题。如果你有多个退出点，即在多个地方执行`return`，你必须确保无论以何种方式退出函数，都能释放所有内容，但除非函数极其复杂，否则这是可控的。然而，一旦你开始使用堆分配的数据结构，即使是像链表和树这样简单的结构，事情也会变得更加复杂。同一块内存可能被多个地方引用，你无法在移除最后一个引用之前释放它（此时你必须释放）。

回顾第 11 章中单向链表的第一个版本，我们有一个`new_link()`函数，用于创建一个带有指向链表中下一个链接的`next`指针的新链接。通过它，我们可以创建链表：

```
list x = new_link(11, new_link(12, NULL));
list y = new_link(1, new_link(2, x));
```

现在，`x`是一个包含元素 11 和 12 的链表，而`y`是一个包含元素 1、2、11 和 12 的链表。`y`中的最后两个链接与`x`共享。只要我们需要`x`，就不能释放`y`，因为那样会破坏`x`的链接。同样，在使用`y`时也不能释放`x`，因为那样会破坏`y`的最后两个链接。

这是一个简单的例子，当然，如果我们想释放`y`，我们可以通过编码来绕过删除前两个链接而不删除最后两个链接的问题，但你应该不难想到，事情可能会比这复杂得多。当我们开始用指向子结构的指针来构建数据结构时，跟踪我们引用了哪些内存，以及哪些内存可以且应该释放，就会变得复杂。这就是为什么大多数现代编程语言都具备不同程度的自动垃圾回收机制。但 C 语言没有，所以我们必须自己处理并实现自己的策略。

当我们遇到这种情况时，最简单的内存管理方法之一就是引用计数。其思路非常简单：为每个对象分配一个计数器，用于跟踪对该对象的引用数量。当你添加一个引用时，计数器递增；当你移除一个引用时，计数器递减。如果计数器归零，说明你不再需要该对象，于是释放它。

举一个简单的例子，假设我们有堆分配的整数。我们可以为每个整数添加一个计数器，如下代码所示，并将每个新对象的计数器初始化为 1——创建该对象的人很可能需要一个引用并拥有一个指向它的指针，因此这就是我们计数的引用。我们可以用`free()`释放这些对象，因为它们不包含任何需要递归释放的内容，但在示例中，我添加了一个在对象被释放时打印信息的函数，以便更容易跟踪。我们不直接调用该函数；而是使用另外两个内存管理函数：`incref()`用于添加引用，`decref()`用于移除引用。当你想要另一个指向该对象的指针时，调用`incref()`；当你想要移除一个引用时，调用`decref()`：

```
#include 
#include 
struct rc_int {
    int refcount;
    int value;
};
struct rc_int *new_rc_int(int i)
{
    struct rc_int *p = malloc(sizeof *p);
    if (p) {
        *p = (struct rc_int){
            .refcount = 1, .value = i
        };
    }
    return p;
}
void free_rc_int(struct rc_int *i)
{
    printf("Freeing %d\n", i->value);
    free(i);
}
struct rc_int *incref(struct rc_int *p)
{
    if (p) p->refcount++;
    return p;
}
struct rc_int *decref(struct rc_int *p)
{
    if (p && --p->refcount == 0) {
        free_rc_int(p);
        return 0;
    }
    return p;
}
int main(void)
{
    struct rc_int *i = new_rc_int(42);
    struct rc_int *j = incref(i);
    decref(i); // 递减...
    decref(j); // 递减并删除...
    return 0;
}
```

在`incref()`和`decref()`中，我们都允许传入`NULL`指针。如果可能的话，编写不需要将`NULL`视为特殊情况的代码会更简单，如果我们让这两个函数在输入为`NULL`时返回`NULL`，就可以编写更简洁的代码。例如，在`main()`函数中，我们没有检查分配错误，因为代码在`NULL`指针上也能正确运行。当然，在实践中，我们*在某个地方*确实需要非`NULL`指针，但我们可以将这个问题推迟到必须处理的时候。

这就是引用计数的全部思路，但当然，你需要一些实践才能使其正常工作，否则本章到这里就该结束了。仅仅添加一个计数器，并不意味着我们在内存管理方面就万事大吉了。我们仍然需要知道何时递增和递减计数器。不过，这大多可以在每个函数的基础上处理，而不需要了解整个程序以及指针如何全局连接。为了演示如何传统地使用引用计数，我将回到我们熟悉的链表和树。

## 带引用计数的不可变链表

假设我们有一个应用程序，需要处理列表，并且希望这些列表是*不可变*的。这意味着，如果你持有某个列表的引用，该列表就永远不会改变。它始终包含相同顺序的相同元素。这种不可变性使得数据共享变得容易。如果两个列表，其中一个列表是另一个列表的后缀，那么它们可以共享较短列表中的所有链接。由于我们无法更改任何链接，因此较长的列表不必担心其后缀会因为我们操作较短列表而改变。当不同的结构可以共享子结构时，不可变数据结构可以减少内存使用；它们对于所谓的持久化数据结构非常有用，这种数据结构在各种算法中都有应用，并且还能缓解并发程序中的一些问题。因此，不可变列表并非我为本章节凭空捏造的人为限制；在实际应用中确实需要它们。如果你需要它们，并且希望它们之间共享后缀，那么引用计数就是内存管理的理想策略。

我们可以像这样定义一个不可变列表的链接：

```
struct link {
    int refcount;
    struct link * const next;
    int           const value;
};
typedef struct link *list;
```

`next`指针和`value`都是`const`类型，因此我们无法修改链接的数据或该链接之后的列表。显然，`refcount`不是`const`类型，因为即使列表是不可变的，我们也需要跟踪对任何给定链接的引用数量。

这些列表与第 11 章中单链表的第一版非常相似，当时我们在区分哪些操作会返回空列表、哪些操作会报告错误时遇到了问题，因为错误和空列表都是用`NULL`指针表示的。为了避免这种情况，我们可以将空列表显式表示为一个特殊的链接。如果列表指针是`NULL`，则表示错误；如果是空列表，则指向指定的链接。

因此，指向列表的`NULL`指针表示错误：

```
static inline
bool is_error(struct link *x) { return x == 0; }
```

并且我们定义一个可以通过函数`get_NIL()`获取的特殊地址，作为空列表：

```
struct link *get_NIL(void);
static inline
bool is_nil(struct link *x) { return x == get_NIL(); }
```

我们可以将特殊链接定义为`get_NIL()`函数中的一个静态变量：

```
struct link *get_NIL(void)
{
    static struct link NIL_LINK = { .refcount = 1 };
    return &NIL_LINK;
}
```

这样，每次获取空列表时，我们都会得到同一个链接。空列表的初始引用计数为 1，但它应该像其他对象一样被递增和递减——但绝不能递减超过递增的次数，因为我们显然不希望冒删除它的风险。

为了避免意外地将空列表的引用计数递减得比递增多，我们可以使用一个宏来访问它。每次在表达式中使用该宏时，它都会递增引用计数。

```
#define NIL incref(get_NIL())
```

我们不应该使用这个宏来检查是否为空列表，因为像`NIL == NIL`这样的测试会将引用计数递增两次。这其实不是问题，只要我们不将空列表的计数器递减到零，就没问题。不过，为了保持一致性，我们只应在后续也会递减引用计数时，才递增引用计数。当我们使用`NIL`时，我们递增了计数，因此只应在最终也会递减计数的表达式中使用它。编写`NIL`会给我们一个“新的”空列表，我们应该这样理解它。

`incref()`/`decref()`和释放内存的代码与带引用计数的整数示例非常相似。当需要实际释放一个链接时，`decref()`函数会调用另一个函数`free_link()`。该函数将在后面列出。


```
struct link *incref(struct link *link)
{
if (link) link->refcount++;
return link;
}
void free_link(struct link *link);
struct link *decref(struct link *link)
{
if (link && --link->refcount == 0) {
free_link(link);
return 0;
}
return link;
}
```

现在，我们几乎可以编写列表函数了，但在开始之前，我们需要制定关于如何递增和递减列表引用的基本规则。这些规则确保我们正确地递增和递减，从而在需要时始终拥有有效的引用，并在不再需要时始终递减引用。本质上，这归结为确定函数何时负责递增其接收的输入引用，以及何时负责递减其持有的引用。

以计算列表长度的函数为例。稍后我们会看到两个版本，但现在我们假设有一个函数 `length()` 可以返回长度，并且 `new_link()` 的工作方式与第 11 章相同，即创建一个新链接。现在考虑这段代码：

```
list x = new_link(1, new_link(2, NIL));
int len1 = length(x);
int len2 = length(new_link(1, new_link(2, NIL)));
```

我们使用 `NIL` 表示空列表，因此在我们构造的两个列表中，每个列表创建的空列表都有独立的引用：第一个是在创建 `x` 时，第二个是在创建匿名列表并立即对其调用 `length()` 时。当我们调用 `length()` 时，它会递增/递减其输入吗？假设它既不递增也不递减，并且 `x` 持有指向其第一个链接的唯一引用。那么，如果 `length()` 不改变任何东西，我们得到长度，`x` 保持不变，仍然持有对该列表的唯一引用。这没问题，但第二次调用 `length()` 可能会有问题。在这里，我们通过两次调用 `new_link()` 创建了一个列表，然后调用 `length()`——它既不递增也不递减任何东西——一旦 `length()` 返回，我们就失去了对新列表的访问。这会导致两个链接的内存泄漏。

另一方面，如果 `length()` 递减其输入，那么它会在代码的第三行释放新列表，但同时也会递减第一行中 `x` 的引用。如果 `x` 是该列表的唯一引用，那么在 `length()` 中递减引用会释放该列表，导致 `x` 指向已释放的内存。如果 `length()` 递减引用，并且我们希望在调用 `length()` 后保留 `x`，那么我们应该在调用 `length()` 之前执行 `incref(x)`：

```
int len1 = length(incref(x));
```

无论 `length()` 是哪种版本——获取输入所有权并释放它，或者不这样做——都是不错的选择。我们只需要小心谨慎，始终清楚我们正在使用哪种类型的函数。

在本节中，我将编写两种类型的函数，以说明如何编写这两种类型。但在实践中，我建议选择一种约定，并在所有函数中使用它，或者至少在你提供给用户的所有函数中使用它，以最大限度地减少混淆。为了避免本章中的混淆，我将使用两个“关键字”`borrows` 和 `takes` 来注释我们的函数，分别表示函数将保持输入不变（`borrows`）或函数将获取引用的所有权（`takes`）并递减引用。我们可以通过预处理器定义将这些关键字添加到代码中：

```
#define borrows
#define takes
```

预处理器会将它们展开为空字符串，因此它们在代码中没有语义含义，但我们可以在函数参数旁边编写这些关键字。这通常不是我建议你在代码中做的事情——无论如何，我建议你只使用两种方法中的一种——但这是我的书，我说在本章中这样做是可以的。^(¹²)

一个“借用”（`borrows`）参数的函数不应减少该参数的引用计数，也不应将其传递给另一个“获取”（`takes`）参数的函数，因为这相当于传递了一个借用函数并不拥有的引用。一个“获取”（`takes`）参数的函数应始终对该参数执行 `decref()` 操作，或将其传递给另一个拥有该参数所有权的函数。

为了使代码中的“所有权转移”更加明确，我们可以使用另一个宏 `transfer()`：

```
#define transfer(x) x
```

这个宏同样不执行任何实际操作；它唯一的作用是明确表示我们正在将所有权传递给其他人。不要 `transfer()` 一个你不拥有的引用。如果你借用了某个引用，并且想要将其转交，请先对其执行 `incref()` 操作。这样你就拥有了自己的引用，然后就可以转交这个属于你自己的引用了。

关于函数参数中引用的规则只是策略的一半。另一半则取决于我们对函数返回指针的期望。函数返回的是需要我们负责减少引用计数的新引用，还是返回给我们一个“借用”的引用，如果我们想保留它，就需要对其执行 `incref()` 操作？两种方法都有效，但就我而言，规定函数始终返回一个引用给调用者的规则感觉更合理。当你获得函数调用的结果时，该函数不再持有该引用——毕竟函数调用已经结束——因此，要么是它创建了一个引用，你肯定需要拥有它；要么是它借用了某个引用然后交给了你，而它本身无权转交这个引用。我将遵循以下规则：如果一个函数返回一个引用，它就是将这个引用交给调用者。如果它借用了这个引用，它必须先执行 `incref()` 操作，这样它才有权将其转交。

有了这些规则，让我们来编写用于创建和释放链节点的函数：

```
list new_link(int head, takes list tail)
{
if (is_error(tail)) return tail;
list link = malloc(sizeof *link);
if (!link) { decref(tail); return 0; }
struct link link_data = {
.refcount = 1,
.next  = transfer(tail), // 转交引用
.value = head
};
// 下面解释为何使用 memcpy()
memcpy(link, &link_data, sizeof *link);
return transfer(link);
}
```

当我们创建一个新节点时，我们向 `new_link()` 提供一个值和一个链节点，并且我们明确地将该链节点交给函数，正如我们在 `tail` 参数前使用的 `takes` 关键字所表明的那样。如果 `tail` 是一个空指针，也就是说，它是我们视为错误的结果，那么我们就不会将其放入新节点。通常，如果输入中包含任何错误列表，我们会返回一个错误。因此，我们首先检查错误，如果 `tail` 是错误则传播它。否则，我们分配新节点。分配可能失败，在这种情况下，我们应该返回 NULL 以指示发生了错误。但在返回之前，我们必须减少 `tail` 的引用计数。此时函数拥有 `tail`，并且负责减少其引用计数。

如果分配成功，我们初始化该节点。我们将 `tail` 通过 `transfer()` 转移给节点，因此节点现在拥有该引用。我们首先初始化一个栈上分配的节点，然后使用 `memcpy()` 移动数据，这种构造方式是为了绕过 `value` 和 `next` 的 `const` 属性，没有其他目的。一旦新节点初始化完成，我们就将其交给调用者。该节点初始化时引用计数为 1，调用者现在拥有这唯一的引用。

当我们需要释放一个节点时，即当它的引用计数在 `decref()` 中降至零时，我们会调用 `free_link()`：

```
void free_link(struct link *link)
{
decref(link->next);
free(link);
}
```

我们必须执行 `decref(link->next)`，因为我们正在删除的节点持有对其 `next` 节点的引用，而这个引用现在即将消失。

作为编写列表函数的预热，先考虑一个用于打印列表的函数。一个借用引用的版本可能如下所示：

```
void print_list(borrows list x)
{
assert(!is_error(x));
printf("[ ");
while (!is_nil(x)) {
printf("%d[%d] ", x->value, x->refcount);
x = x->next;
}
printf("]\n");
}
```

由于我们借用了列表，完成后无需对其执行 `decref()` 操作。如果我们改为获取列表，则必须这样做：

```
void print_list(takes list x)
{
assert(!is_error(x));
printf("[ ");
struct link *l = x; // 使用单独的指针
while (!is_nil(l)) {
printf("%d[%d] ", l->value, l->refcount);
l = l->next;
}
printf("]\n");
decref(x); // 记得对获取的列表执行 decref
}
```


# 遍历与引用计数

我们遍历列表，因此需要一个单独的变量来进行遍历。否则，完成后我们将无法对正确的列表执行 `decref()` 操作。在这两个函数中，我们都不拥有 `x` 之后链节点的所有权。只要我们持有对 `x` 的引用，后续的链节点就不会被释放——只要存在对它们的引用，它们就不会消失，而只要 `x` 存在，对它的引用就存在。

那么之前那个臭名昭著的 `length()` 函数呢？一个借用版本的实现可能如下所示：

```c
int length_rec(borrows list x, int acc)
{
assert(!is_error(x));
if (is_nil(x))
return acc;
else
return length_rec(x->next, acc + 1);
}
static inline
int length(borrows list x)
{ return length_rec(x, 0); }
```

我选择将其实现为尾递归函数，没有其他原因，只是为了让后续实现“获取”（`takes`）其参数的版本时更有趣一些。编译器会将其转换为循环，如果我们愿意，也可以轻松地手动实现。递归函数使用一个累加器 `acc` 来计数我们遍历过的节点数，我使用另一个函数来为累加器提供默认值 0。对于借用版本，引用计数并没有什么特别之处；我们像处理任何指针数据结构一样，在递归中遍历列表。

使用这个函数，之前的代码：

```c
list x = new_link(1, new_link(2, NIL));
int len1 = length(x);
int len2 = length(new_link(1, new_link(2, NIL)));
```

在第二次调用 `length()` 时会发生内存泄漏，因为我们获得了一个引用但从未减少其计数。为了使第二次调用正常工作，我们需要一个获取其参数的函数，它可能如下所示：

```c
int length_rec(takes list x, int acc)
{
assert(!is_error(x));
if (is_nil(x)) {
decref(x);
return acc;
} else {
struct link *next = incref(x->next);
decref(x);
return length_rec(transfer(next), acc + 1);
}
}
static inline
int length(takes list x)
{ return length_rec(transfer(x), 0); }
```

这个版本的内容稍微丰富一些。由于我们接收了 `x` 参数，因此我们有责任递减其引用计数，这在基础情形和递归情形中都必须执行。严格来说，在基础情形（即列表为空时）递减引用计数并非必要，因为我们无论如何都不会释放空列表，但通用规则是：如果我们获取了一个引用，就应该调用 `decref()`，所以我们照此执行。在递归情形中，我们需要访问 `x->next`，但如果 `decref(x)` 释放了 `x`（当我们持有对 `x` 的唯一引用时就会发生），那么 `x->next` 也可能随之被释放。为了防止这种情况，我们需要获取对 `x->next` 自身的引用，因此我们调用 `incref(x->next)`。即使我们不担心调用 `decref(x)` 时 `x->next` 会消失，在任何情况下调用 `incref(x->next)` 也是恰当的。因为我们要将其 `transfer()` 给递归调用，而它并非我们所能随意赠予的。持有对 `x->next` 引用的是 `x`，而不是我们，如果我们想将其赠予他人，就需要拥有自己的引用。因此，仅从避免违规操作的角度考虑，我们在进行递归调用之前就应该 `incref(x->next)`。之所以必须在 `decref(x)` 之前执行此操作，是因为递减 `x` 的引用计数器可能会释放它。通常，我们必须将 `decref(x)` 视为与 `free(x)` 类似，而我们知道，在调用 `free(x)` 之后，就不应再访问 `x->next` 了。`decref(x)` 也是如此。我们需要 `incref(x->next)` 以便将其 `transfer()` 给递归调用，我们需要 `decref(x)` 因为我们获取了它，并且我们必须按照当前的顺序执行这些操作，因为调用 `decref(x)` 之后我们就无法再获取 `x->next` 了。

使用这个版本，当我们编写以下代码时：

```c
list x = new_link(1, new_link(2, NIL));
int len1 = length(x);
int len2 = length(new_link(1, new_link(2, NIL)));
```

第二次调用 `length()` 会按预期工作并释放我们创建的链接，因此不会发生内存泄漏。然而，第一次调用将 `x` 传递给了 `length(x)`，因此我们应该编写：

```c
int len1 = length(transfer(x));
```

以明确表示调用后 `x` 不再可用，或者我们应该编写：

```c
int len1 = length(incref(x));
```

以便在调用后保留我们自己的引用。

## 列表反转函数

一个用于反转列表的借用函数如下所示：

```c
list reverse_rec(borrows list x, borrows list acc)
{
if (is_error(x) || is_error(acc)) {
return 0;
}
if (is_nil(x)) {
return transfer(incref(acc));
} else {
return reverse_rec(x->next,
new_link(x->value,
transfer(incref(acc))));
}
}
static inline
list reverse(borrows list x)
{ return reverse_rec(x, get_NIL()); }
```

我们实际上并没有反转列表。列表是不可变的，所以我们无法做到。我们是在创建一个新列表，其中包含原始列表中的元素，但顺序相反。这又是一个带有累加器的递归函数，并且使用一个辅助函数为累加器提供默认值。我们应该从一个空列表开始，但这里不能使用 `NIL`。那会创建一个对空列表的新引用，而由于此函数不获取其输入的所有权，我们不应该为其创建新引用。因此，我们需要使用 `get_NIL()`。

该函数沿着列表 `x` 进行递归，在每一层取出 `x` 中的值并将其放入一个新链接中，该链接将新值前置到当前的 `acc` 之前。一旦递归到达末尾，即 `x` 为空时，`acc` 中就包含了反转后的列表。由于 `acc` 是我们借用的引用，并且我们的规则是函数应返回对象的新引用，因此在返回累加器时，我们必须 `incref(acc)`。在创建新链接的递归调用中，我们也应该记得 `incref(acc)`。`new_link()` 函数会获取其引用参数，而由于我们只是借用了 `acc`，我们必须获取一个引用才能将其赠予出去。

一个同时获取两个参数的函数如下所示：

```c
list reverse_rec(takes list x, takes list acc)
{
if (is_error(x) || is_error(acc)) {
decref(x); decref(acc);
return 0;
}
if (is_nil(x)) {
decref(x);
return transfer(acc);
} else {
int value = x->value;
struct link *next = incref(x->next);
decref(x);
return reverse_rec(transfer(next), new_link(value, transfer(acc)));
}
}
static inline
list reverse(takes list x)
{ return reverse_rec(x, NIL); }
```

累加器的默认参数现在是 `NIL`，因为我们希望给函数传递一个对空列表的新引用。如果任一输入列表包含错误值，我们会报告错误，但由于我们拥有这些列表的所有权，在返回之前（包括出现错误时）我们必须对它们调用 `decref()`，因此我们首先执行此操作。在基础情形中，我们应该返回 `acc`。我们拥有它，所以无需 `incref()` 即可将其赠予出去，但由于我们也拥有 `x`，并且没有将其赠予出去，我们必须对其调用 `decref()`。在递归情形中，我们需要在 `decref(x)` 之前提取 `x` 的 `value` 和 `next`。我们需要将 `x->next` 传递给递归调用，因此与 `length()` 类似，我们在进行递归调用之前先获取它的一个新引用。在递归调用中，我们将累加器 `transfer()` 给递归调用，因此不应再对该引用调用 `decref()`。

如果你想拼接两个借用的列表，可以使用以下函数：

# 引用计数技术详解

```c
list concat(borrows list x, borrows list y)
{
if (is_error(x) || is_error(y)) {
return 0;
}
if (is_nil(x)) {
return transfer(incref(y));
} else {
return new_link(x->value, concat(x->next, transfer(incref(y))));
}
}
```
其中唯一与引用计数相关的部分是，要记住我们只是借用了`y`，因此不能将其赠予出去。当我们返回它或将其传递给一个`takes`参数的函数时，我们是在赠予一个引用，因此在这两种情况下，我们都需要先获取对`y`的一个引用。

一个获取列表所有权的拼接函数如下所示：
```c
list concat(takes list x, takes list y)
{
if (is_error(x) || is_error(y)) {
decref(x); decref(y);
return 0;
}
if (is_nil(x)) {
decref(x);
return transfer(y);
} else {
int value = x->value;
struct link *next = incref(x->next);
decref(x);
return new_link(value, concat(transfer(next), transfer(y)));
}
}
```

## 添加编译器扩展（不可移植！）

在函数中散布着用于`decref()`所有函数“接管”参数的代码，这会使代码难以阅读。如果我们拥有一个引用的所有权，除非我们将其转让，否则我们就有责任递减它，这没有其他办法。不过，一些编译器，至少据我所知有`clang`、`gcc`和`icc`，提供了一个扩展，可以让这件事稍微容易一些。这`不是`标准C，但如果你是为特定编译器编写代码，并且知道它不必在其他地方编译，你可以利用这一点。这里我简要地举个例子。

我想到的扩展是`__attribute__((cleanup(f)))`，如果你将其放在声明变量的位置，它会告诉编译器，当变量超出作用域时，使用该变量的地址调用函数`f()`。我们将把它用于列表，因此我们可以定义：
```c
void list_cleanup(struct link **x)
{ decref(*x); }
#define autoclean_list \
list __attribute__((cleanup(list_cleanup)))
```
回调函数将使用变量的地址被调用，由于我们处理的是列表，即`struct link *`指针，因此地址将是指向这些指针的指针，即`struct link **`。当回调被调用时，我们想要递减变量的值，即它所指向的内容，因为那是指向链接的指针。这就是`list_cleanup()`所做的。`autoclean_list`宏定义了一个新类型`autoclean_list`，它是一个带有回调属性的列表。声明一个`autoclean_list`类型的变量，当变量超出作用域时，回调就会被调用。

这里的列表`x`
```c
autoclean_list x = new_link(1, new_link(2, NIL));
```
当`x`超出作用域时，将自动被递减（并释放）。

这个编译器扩展不适用于函数参数——否则对我们的目的会很方便——但它适用于局部变量。要将其用于函数参数，我们可以将参数重新赋值给局部变量。一个在分配错误时自动删除`tail`的`new_link()`版本可能如下所示：
```c
list new_link(int head, takes list tail_)
{
autoclean_list tail  = tail_;
if (is_error(tail)) return 0;
list new_link = malloc(sizeof *new_link);
if (new_link) {
struct link link_data = {
.refcount = 1,
.next  = incref(tail),
.value = head
};
memcpy(new_link, &link_data, sizeof *new_link);
}
return transfer(new_link);
}
```
当我们将`tail`添加到链接时，我们需要`incref(tail)`，而不是`transfer(tail)`，因为当函数返回时它会被`decref()`。

对于`new_link()`来说，我们从中获益不多，但考虑一下`length()`：
```c
int length_rec(takes list x_, int acc)
{
autoclean_list x = x_;
if (is_nil(x)) {
return acc;
} else {
return length_rec(incref(x->next), acc + 1);
}
}
```
现在我们摆脱了在递归调用之前获取`x->next`的代码，因为`decref(x)`直到`x`超出作用域时才会被调用，而这在我们进行函数调用之后才会发生。因此，递归情况下的代码变得更自然。`reverse()`和`concat()`也是如此：
```c
list reverse_rec(takes list x_, takes list acc_)
{
autoclean_list x = x_, acc = acc_;
if (is_error(x) || is_error(acc)) return 0;
if (is_nil(x)) {
return incref(acc);
} else {
return reverse_rec(incref(x->next),
new_link(x->value, incref(acc)));
}
}
list concat(takes list x_, takes list y_)
{
autoclean_list x = x_, y = y_;
if (is_error(x) || is_error(y)) return 0;
if (is_nil(x)) {
return incref(y);
} else {
return new_link(x->value,
concat(incref(x->next), incref(y)));
}
}
```
只需将输入赋值给`autoclean_list`类型的局部变量，我们就能在函数的每个退出点自动插入`decref()`。我们无需担心在`decref()`之后访问链接——这不会发生，因为只要它们还在作用域内，我们就不会`decref()`它们。

不过，尾递归优化将不会被应用，至少在我检查过的编译器上是这样，因此如果你采用这种方法，会在速度效率上有所损失。正因如此，并且因为它不再是符合标准的C，这不是我会推荐的方法，但你现在知道存在这种可能性了。

## 通用引用计数器

在掌握了整数和列表的引用计数器之后，我们可能会问自己，是否可以实现引用计数垃圾回收的通用代码，答案毫不意外是肯定的。我们所有用于通用数据结构的技巧都适用于为用户数据添加引用计数器。我们可以将计数器嵌入到数据中，如果它位于结构体的顶部，我们可以进行强制类型转换；如果不是，我们可以使用第14章中的`struct_ptr(p,type,member)`宏。不过，为了学习一些新东西，我们将采用一种不同的方法，这种方法还可以让引用计数器数据结构对用户不透明。我们将提供以下接口：
```c
void *rc_alloc(size_t size, void cleanup(void *, void *));
void *incref(void *p);
// 在回调中递减时使用此函数
void *decref_ctx(void *p, void *ctx);
// 其他情况使用此函数
static inline void decref(void *p)
{ decref_ctx(p, 0); }
```
其中，我们只通过`void`指针暴露引用计数的内存。如果你想要引用计数的内存，可以使用`rc_alloc()`来分配，该函数的第二个参数是一个用于释放内存的回调。该回调将被调用，传入你需要释放的内存以及一个“秘密”数据结构，我们用它来避免在释放级联释放其他对象时发生递归。`incref()`和`decref()`函数的工作方式与之前相同，但还有一个`decref_ctx()`函数，用于在回调中进行递减操作。如果你调用这个版本，并传入回调的第二个参数，就可以避免递归。

为了使我们的代码更易于理解，我们仍将使用这些宏，但请记住，对于通用用户接口，我们可能希望使用更好的名称。
```c
// 注解宏
#define borrows
#define takes
#define transfer(x) x
```
这些就是我们在头文件中暴露的所有函数和宏。其余功能，我们隐藏在一个`.c`文件中，这样我们就可以根据需要对其进行修改。

# 引用计数器的内存布局与实现

## 核心概念与簿记信息

表示引用计数器所需的数据必须驻留在内存的某个位置，但我们提供给用户的地址是供他们随意使用的，因此我们不能将地址放在那里。相反，我们将把我们的簿记信息放在这些地址之前。实际上，我们是在结构体的顶部放置引用计数器，只不过我们不需要结构体。用户不必使用 `struct`，可以对任何数据（例如字符串）进行引用计数，而且我们不需要用户了解我们如何处理簿记的任何信息。我们将使用 `malloc()` 分配内存，将我们的簿记信息放在我们获得的内存的前几个地址中，然后返回指向该数据之后内存的指针。

在这里，我们必须小心谨慎，我觉得我必须强调这一点，因为我见过无数人忘记它。如果你使用这个技巧，并且给用户的地址高于你自己从 `malloc()` 获得的地址，你必须考虑对齐问题。我们从 `malloc()` 获得的地址保证可以放置任何数据结构。但这对于该地址的任何偏移量来说并不成立。如果我们编写一个函数，将一些信息放在前几个地址中，然后返回一个偏移量，我们必须确保用户的数据可以放在该偏移量处。否则，在某些架构上，对于某些数据，我们的引用计数器将会出错。调试其原因将是一场噩梦。

## 对齐问题与 C11 解决方案

如果你的编译器支持 C11（在撰写本文时该标准已有九年历史，我认为应该支持），那么正确实现这一点就很容易。`<stddef.h>` 中定义了一个名为 `max_align_t` 的类型，它保证具有任何类型中最大的对齐约束。如果一个 `max_align_t` 可以位于某个地址，那么任何类型都可以。我们可以将 `max_align_t` 与灵活数组成员结合使用（我们在第 10 章中为了相同目的广泛使用了它们）。如果我们在数据之后放置一个类型为 `max_align_t[]` 的空数组，那么它获得的偏移量将是有效的返回值，无论用户想要引用计数的数据是什么。

如果你没有 `max_align_t`（因为你使用的是较早版本 C 标准的编译器），那么我认为没有可移植的方法可以在程序内部计算出最大对齐值。毕竟，标准中添加这个类型是有原因的。如果你无法从系统文档中获取信息，一种概率性的方法是使用 `malloc()` 分配大量小块内存，并检查有多少低位是零。使用 `malloc()`，你保证会获得最大对齐的地址，如果某个非零位存在，那它一定高于最大对齐值。当然，这不是最优方法，因为你可能运气不好，推断出比实际需要更高的对齐值。但如果你无法从文档中获取信息，我不知道还有什么更好的方法。我将假设我们有一个 C11 编译器，并且可以使用 `max_align_t`。

## 引用计数器结构体

我们的引用计数器将如下所示：

```c
struct refcount {
    union { size_t rc; void *stack; };
    void (*cleanup)(void *, void *);
    max_align_t user_data[];
};
```

`rc` 成员是计数器，`cleanup()` 指针用于清理回调，而 `user_data[]` 数组用于对齐。`stack` 指针是我们用来在删除对象时避免递归的，稍后我会解释。`rc` 和 `stack` 变量位于一个匿名 `union` 中，因为我们永远不会同时使用它们。当我们持有对象的引用时使用 `rc`，在删除对象时使用 `stack`。将它们放在一个联合中可以节省空间。在我的电脑上，指针和 `size_t` 都是 8 字节。将 `rc` 和 `stack` 放在一个 `union` 中，整个结构体占用 16 字节，这也恰好是 `max_align_t` 的对齐约束。如果你想知道你机器上的最大对齐值，可以包含 `<stdalign.h>` 并使用 `alignof(max_align_t)`。它可能与我的不同，但在我的电脑上，用于引用计数的 16 字节是我在向通用数据添加簿记信息时可能使用的最小内存。

## 内存地址计算与分配

如果我们将引用计数数据放在用户数据之前，我们需要在地址之间来回移动的操作。我们可以使用 `user_data` 成员获取用户数据，并使用 `struct_ptr()` 获取引用计数数据：

```c
#define struct_ptr(p,type,member)                  \
    (type *)((char *)p - offsetof(type, member))
#define refcount_mem(p)                            \
    struct_ptr(p, struct refcount, user_data)
#define user_mem(rc)                               \
    (void *)(rc->user_data)
```

当我们分配内存时，我们分配用户所需的字节数加上引用计数器数据的大小，初始化引用计数器，然后返回用户数据：

```c
void *rc_alloc(size_t size, void (*cleanup)(void *, void *))
{
    struct refcount *mem = malloc(sizeof *mem + size);
    if (!mem) return 0;
    mem->rc = 1;
    mem->cleanup = cleanup;
    return user_mem(mem);
}
```

对于灵活数组成员，结构体的 `sizeof` 不一定能给出数组的位置，而 `offsetof()` 可以，因此你也可以使用：

```c
#define RCSIZE offsetof(struct refcount, user_data)
void *rc_alloc(size_t size, void (*cleanup)(void *, void *))
{
    struct refcount *mem = malloc(RCSIZE + size);
    if (!mem) return 0;
    mem->rc = 1;
    mem->cleanup = cleanup;
    return user_mem(mem);
}
```

不过，我不担心这个。当 `sizeof` 与灵活数组成员的偏移量不同时，是因为对齐问题。这种情况发生在数组的对齐约束低于结构体本身时。对于 `max_align_t` 不会发生这种情况，因此 `sizeof(struct refcount)` 应该与 `offsetof(struct refcount, user_data)` 相同。结构体末尾的填充是为了实现对齐，当我们明确追求 `max_align_t` 的对齐时，就不需要了。

## 引用计数操作

`incref()` 中没有什么新内容。它的工作方式与之前完全相同，只是我们需要调整作为输入接收的地址，以获取引用计数元数据。我们得到一个指向用户数据的指针，并且应该返回相同的指针，但我们需要引用计数器的地址来更新它。

```c
void *incref(void *p)
{
    if (!p) return p;
    struct refcount *mem = refcount_mem(p);
    mem->rc++;
    return p;
}
```

因为我想避免在删除对象时递归（毕竟我们不想耗尽栈空间），所以在递减操作中有更多工作要做。这里的想法是使用嵌入的 `stack` 变量，一旦我们不再需要计数器，就可以自由使用它。如果我们调用 `decref_ctx(p,x)`，我们将 `x` 用作指向待删除对象栈的指针。如果 `x` 是 `NULL`，我们进行顶层删除，并将删除该对象。如果 `x` 不是 `NULL`，我们只需将对象放入栈中，稍后删除。

我们使用函数 `cleanup()` 来删除对象：

```c
void cleanup(struct refcount *stack)
{
    while (stack) {
        if (stack->cleanup)
            stack->cleanup(user_mem(stack), stack);
        struct refcount *next = stack->stack;
        free(stack);
        stack = next;
    }
}
```

只要栈上还有对象，它就会迭代删除，但在删除之前，它会调用用户的回调。如果用户记得使用 `decref_ctx()` 函数进行递减，递归删除将进入栈中。否则，用户的对象仍然会被删除，但会通过 `decref()` 递归调用 `cleanup()`。

`decref_ctx()` 递减计数器，如果需要删除，它会执行以下两种操作之一。如果它有第二个参数（我称之为 `ctx`，表示“删除上下文”），它会将对象放入清理栈中。发生这种情况时，我们已经处于删除过程中，将对象放入栈中会安排它稍后删除。如果 `ctx` 是 `NULL`，我们会立即开始清理该对象。

## 带引用计数的搜索树

```
void *decref_ctx(void *p, void *ctx)
{
if (!p) return p; // 接受 NULL，就像 free() 那样...
struct refcount *mem = refcount_mem(p);
if (--mem->rc == 0) {
// 将 rc/stack 的内存改为 NULL 栈
mem->stack = 0;
if (ctx) {
// 安排删除
struct refcount *stack = ctx;
mem->stack = stack->stack;
stack->stack = mem;
} else {
// 开始清理
cleanup(mem);
}
return 0; // 引用现在已消失...
}
return p;
}
```

让我们通过实现不可变搜索树来试用我们新颖的通用引用计数器。不可变树由不可变节点组成，而不可变节点是指其所有值以及左右子树均为 `const` 的节点：

```
struct node {
int const val;
struct node * const left;
struct node * const right;
};
```

我们将在节点上使用引用计数，但在使用通用引用计数函数时，无需在节点中嵌入任何计数器信息。

与本章前面的列表类似，我们需要区分“空”和“错误”，并将使用 NULL 指针来表示发生了某种分配错误。这意味着我们必须为空的树使用一个真实对象，并且由于所有空树都是相同的，我们可以为此使用一个全局对象。但是，如果我们在节点上使用引用计数，并且打算将空树视为一种无需特殊处理的节点，那么空树节点必须通过 `rc_alloc()` 函数进行分配。我们不能为全局变量这样做，但可以采用处理空列表的方法，即提供一个函数，该函数返回一个表示空树的特殊地址。它将持有一个静态变量，我们无法在定义时对其进行初始化，但可以在返回之前检查它是否为 NULL，然后进行初始化。

```
struct node *get_EMPTY(void)
{
static struct node *empty_node = 0;
if (!empty_node) empty_node = rc_alloc(sizeof *empty_node, 0);
if (!empty_node) abort(); // 没有它什么都无法工作
return empty_node;
}
```

我们可以使用宏来获取空树的新引用，并使用谓词来测试节点是否为空或错误，就像我们对列表所做的那样。

```
#define EMPTY incref(get_EMPTY())
static inline
bool is_empty(borrows struct node *t)
{ return t == get_EMPTY(); }
static inline
bool is_error(borrows struct node *t)
{ return t == 0; }
```

我们不初始化空树的节点部分，因为我们不打算将其用作真正的节点。该对象的目的是指示一棵空树，仅此而已。当然，对于真正的节点，我们需要初始化，相应的函数可以如下所示：

```
struct node *new_node(int val,
takes struct node *left,
takes struct node *right)
{
struct node *n = 0;
if (is_error(left) || is_error(right)) goto done;
n = rc_alloc(sizeof *n, free_node);
if (!n) goto done;
memcpy(n,
&(struct node) {
.val = val, .left = incref(left), .right = incref(right)
},
sizeof *n);
done:
decref(left); decref(right);
return n;
}
```

控制流与我们之前看到的略有不同，但之所以这样设计，是为了让函数只有一个出口点，这样我更容易记住对函数 `takes` 的两个树参数调用 `decref()`。结果将是节点 `n`，在通过可能发生错误的点之前，我们将其保持为 NULL。如果任一输入树是错误，我们将跳转到函数末尾的标签 `done` 处，并对两个树调用 `decref()`。其中至少有一个会是 NULL，但 `decref()` 可以处理这种情况。如果无法为 `n` 分配内存，我们也会跳转到 `done`，在那里对两个树调用 `decref()` 并返回 NULL（此时 `n` 仍然是 NULL）。如果我们通过了错误测试和分配，那么我们就创建一个节点并将数据移入新分配的内存中。在这里，我们对两个树调用 `incref()`。如果不这样做，当我们稍后调用 `decref()` 时，它们会在返回前丢失。如果我们不在这里调用 `incref()`，那么就需要为失败和成功分别设置出口点。代码可能如下所示：

```
void free_node(void *p, void *ctx); // 回调函数（见下文）
struct node *new_node(int val,
takes struct node *left,
takes struct node *right)
{
if (is_error(left) || is_error(right)) goto error;
struct node *n = rc_alloc(sizeof *n, free_node);
if (!n) goto error;
memcpy(n,
&(struct node) {
.val   = val,
.left  = transfer(left),
.right = transfer(right)
},
sizeof *n);
// 成功
return n;
error:
decref(left); decref(right);
return 0;
}
```

只要我们记得通过函数中的任何路径递减引用或释放它们，就没问题。但是，你不能同时将它们交给新节点 *并且* 调用 `decref()`。我觉得第一个版本更容易阅读，但你的看法可能不同。

`rc_alloc()` 函数的回调函数如下所示：

```
void free_node(void *p, void *ctx)
{
struct node *n = p;
decref_ctx(n->left, ctx);
decref_ctx(n->right, ctx);
}
```

当一个节点的引用计数达到零时，我们会在这里以 `void` 指针的形式得到它。它指向一个 `struct node`，因为我们是这样分配的，所以我们可以进行类型转换。为了释放它，我们必须递减子树的引用计数，以释放该节点对它们持有的引用。我们使用该函数作为回调时获得的 `ctx` 参数，这样引用计数代码就可以避免递归调用。

在这些树上实现 `contains()` 函数很简单。我们可以尝试一个 `borrows` 版本，假设用户不希望我们在查询树的同时删除它：

```
bool contains(borrows struct node *tree, int val)
{
assert(!is_error(tree));
if (is_empty(tree))   return false;
if (tree->val == val) return true;
if (val < tree->val)  return contains(tree->left, val);
else                  return contains(tree->right, val);
}
```

因为我们借用了引用，所以函数中没有什么特别之处。不需要 `incref()` 或 `decref()`，因为我们不应该递减借用的节点，而且我们也没有返回需要新引用的节点。

`contains()` 的使用模式可能类似于

```
if (contains(tree, val)) { /* 执行某些操作 */ }
```

所以借用是可以的，但对于 `insert()`，我们更可能编写如下代码：

```
t = insert(t, val);
```

这告诉我们 `insert()` 可能应该获取其输入的所有权。我们正在实现不可变树，所以我们不会以修改后的形式得到 `t`。从函数调用返回的任何内容都是一个新树，它包含旧树中的元素加上 `val`。如果我们没有取回旧树，我们就丢失了对它的引用，并且没有递减它。我们不能编写

```
t = insert(decref(t), val);
```

因为这可能会在 `insert()` 开始处理 `t` 之前就释放它，所以我们必须让 `insert()` 处理递减操作。因此，我们将实现 `insert()`，使其 `takes` 其树参数：

# 不可变二叉树与引用计数

```c
struct node *insert(takes struct node *tree, int val)
{
if (is_error(tree)) return 0;
if (is_empty(tree)) {
decref(tree);
return new_node(val, EMPTY, EMPTY);
}
if (val == tree->val) return transfer(tree);
int tval = tree->val;
struct node *left = incref(tree->left);
struct node *right = incref(tree->right);
decref(tree);
if (val < tree->val) {
return new_node(tree->val,
insert(transfer(left), val),
transfer(right));
} else {
return new_node(tree->val,
transfer(left),
insert(transfer(right), val));
}
}
```

两个基础情况是错误处理：当`tree`为 `NULL` 时，返回 `NULL`；以及空树情况，此时我们递减`tree`并返回一个新节点。由于我们递减了输入，所有权处理没有问题；而`new_node()`会返回一个新引用，因此我们向用户返回一个全新引用，这也符合要求。如果发现值已存在于树中，我们可以直接返回`tree`。我们拥有它的引用，因此可以将其交给调用者。在剩余两种情况下，我们将创建一个新节点，其中包含`tree`中的值、一个现有子树，以及针对剩余树进行递归调用的结果。由于我们打算将子树交给新节点或递归调用，因此需要获取它们的新引用。我们拥有`tree`的引用，但不拥有其子树的引用，所以必须通过`incref()`获取自己的引用。之后，我们可以安全地调用`decref(tree)`，因为我们所持有引用的树不会被释放。随后，只需在正确的分支上进行直接的递归调用即可。

在删除值时，一般情况下需要获取左子树中最右侧的值。无论如何都不能修改找到的节点，因此只需获取该树中的值即可。为此，我们可以借用引用：

```c
int rightmost_value(borrows struct node *tree)
{
assert(!is_error(tree) && !is_empty(tree));
while (!is_empty(tree->right)) tree = tree->right;
return tree->val;
}
```

与`insert()`同理，我们希望`delete()`能获取输入树的所有权。我们希望可以这样编写代码：

```c
t = delete(t, val);
```

从而“更新”一棵原本不可变的树`t`。该函数可以如下实现：

```c
struct node *delete(takes struct node *tree, int val)
{
if (is_empty(tree)) return transfer(tree);
int tval = tree->val;
struct node *left = incref(tree->left);
struct node *right = incref(tree->right);
decref(tree);
if (val < tval) {
return new_node(tval, transfer(left), delete(transfer(right), val));
} else if (val > tval) {
return new_node(tval, transfer(left), delete(transfer(right), val));
} else {
if (is_empty(left))  { decref(left);  return transfer(right); }
if (is_empty(right)) { decref(right); return transfer(left);  }
int rmval = rightmost_value(left);
return new_node(rmval, delete(transfer(left), rmval),
transfer(right));
}
}
```

遇到错误时返回 `NULL` 指针；如果得到空树，则直接返回。否则，我们将返回一个新节点，其中左子树或右子树已被修改，因此需要获取子树的新引用，然后对`tree`的引用执行`decref()`。向左或向右搜索待删除节点的过程很直接。我们创建一个节点，该节点将持有其中一个现有子树（将其交给该节点），以及递归调用的结果（将另一个树的引用交给该递归调用）。当找到待删除节点时，如果任一子树为空，则递减该树并将另一个树交给调用者。否则，获取左子树中最右侧节点的值。我们只是将`left`借给`rightmost_value(left)`，因此调用后仍持有该树。拿到`rmval`后，用该值创建新节点，将`left`交给递归的`delete()`，并将`right`交给新节点。新节点即为最终结果。

## 循环结构？

如果数据存在循环结构（例如循环链表）会怎样？还能使用引用计数吗？简短的回答是：不能。如果你想将所有指针替换为引用计数指针，就无法释放存在循环依赖的内存。循环结构中相互引用的对象计数永远不会归零——除非显式打破循环，但这通常是我们希望避免的，因为这需要全局了解数据结构，而使用引用计数正是为了避免这种全局认知。

然而，在许多数据结构中，我们可以避免此问题地使用循环依赖。诀窍在于混合使用引用计数指针和“原始”或“弱”指针。例如，如果要在搜索树的节点中添加父指针，就会在节点与其子节点之间引入循环依赖。但你可以使用原始指针指向父节点。这样，只要父节点持有子节点的引用，引用计数器就会保持子节点存活，但子节点不会阻止父节点被释放。如果选择这种策略，就需要处理子节点中父节点消失的情况（如果这是个问题）。例如，如果子节点可能比父节点存活更久，你可能希望在节点的删除回调中将子节点的父指针设为 `NULL`。这并不优雅，但能解决问题。

除了引用计数，还有更高级的垃圾回收策略以及处理循环依赖的策略，但它们更复杂，超出了本书范围。引用计数能以极小的代价和开销完成大部分工作。它是许多应用的首选方法，包括许多编程语言的运行时系统。如果你发现内存管理需要额外支持，这应该是你首先探索的策略。

脚注 1