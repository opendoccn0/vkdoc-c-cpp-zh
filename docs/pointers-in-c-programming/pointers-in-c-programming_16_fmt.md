# 16. 分配池

在本书最后一章，我们将实现自己的内存分配例程。我们不会实现`malloc()`等函数的全部通用功能。很少有必要尝试复制已有的代码——这些代码通常经过优化和全面测试。相反，我们将实现针对需要分配大量等大小对象的场景优化的分配例程，在此类场景中，我们可以提升通用代码（需处理任意大小对象分配）的性能。

分配内存存在一定开销，尽管`malloc()`通常非常快。它可能涉及系统调用，而系统调用可能代价高昂——不过大多数运行时系统中，分配和`free()`函数通常拥有一个内存池，可以从中分配内存，从而缓解此问题。尽管如此，为了跟踪哪些内存正在使用、正确处理内存块大小以及再次释放正确大小的内存，仍需要一些簿记工作。然而，常见情况是：你有一个数据结构，需要多个相同大小的对象，例如链表中的链接或树中的节点。针对这种情况，我们可以实现一个内存池，每次需要时从中分配固定大小的块。我们无需搜索合适大小的内存块，因为所有块大小相同，任何空闲块都可用。当然，我们需要为池获取内存，这需要`malloc()`，但只要分配大块内存，就能最小化昂贵的分配操作，大部分时间使用廉价分配。

如果在数据结构中使用这种分配池，还能获得另一个好处。当数据结构使用完毕需要释放时，无需逐个释放池中的对象。例如，你无需像使用`free()`那样遍历树来释放所有节点。相反，你可以整体释放分配池，从而释放树节点使用的内存。

那么，让我们深入实现一个分配池。

## 树节点的简单内存池

我们从最简单的情况开始。假设我们有一个`struct node`结构体，需要为其创建一个内存池，并且假设我们预先知道所需节点的最大数量。如果我们在树中使用节点时只分配而不释放它们——至少在我们释放整棵树并可以释放整个内存池之前——我们可以像在第九章[500158_1_En_9_Chapter.xhtml]中实现最简单的动态数组那样来实现一个内存池。我们分配一块能够容纳固定数量节点的内存块，每次需要新节点时，就获取下一个空闲块。内存池的`struct`结构与动态数组的类似：

```
struct node_pool {
size_t size, used;
struct node *pool;
};
```

当我们分配一个新的内存池时，我们需要为该结构体以及`struct node`对象的内存块分配内存：

```
struct node_pool *new_pool(size_t capacity)
{
struct node_pool *pool = malloc(sizeof *pool);
if (!pool) return 0;
pool->pool = malloc(capacity * sizeof *pool->pool);
if (!pool->pool) { free(pool); return 0; }
pool->size = capacity;
pool->used = 0;
return pool;
}
```

当我们释放一个内存池时，需要先释放存储节点的内存块，然后再释放`struct node_pool`本身：

```
void free_pool(struct node_pool *pool)
{
free(pool->pool);
free(pool);
}
```

最后，当我们需要一个节点时，就从池中获取下一个空闲块：

```
struct node *node_alloc(struct node_pool *pool)
{
if (pool->used == pool->size) return 0; // 池已用尽
return &pool->pool[pool->used++];
}
```

如果我们需要的节点数量超过了已分配的内存容量，那就无能为力了。但这也不算太糟糕；在很多应用中，我们事先就知道需要多少树节点或链表节点。不过，这并非大多数情况，因此如果能在需要时扩展内存池就更好了。

## 添加扩容功能

当需要扩展数组时，我们自然会想到使用`realloc()`。但对于内存池，请抑制这种冲动。当我们从内存池中分配节点时，我们返回的是池中数组的地址。如果对该数组使用`realloc()`，就必须将数据复制到新的内存位置。然而，已经分配出去的指针并不会被更新。它们仍然指向原始的内存缓冲区。如果你在内存中移动了一个对象，所有指向它的指针都必须更新到新地址。查找并更新所有指向某个对象地址的指针并非易事，我绝不建议你尝试这样做。实际上，这几乎是不可能的。

我们需要在不移动任何现有对象的情况下扩展内存池。这其实并不是问题，只要我们不需要将对象存储在连续的内存中即可。对于数组，我们需要连续存储，但毕竟我们不需要内存池像数组那样工作，因此我们不受此限制。如果需要扩大池，我们可以分配一个新的内存块来容纳更多节点，并开始从那里分配节点。对我们来说，这个内存块可以位于内存中的任何位置。

因此，我们可以将一个池拆分成多个子池，每个子池是一块连续的内存，但各个子池可以位于任意位置。我们可以通过链表将它们链接在一起，以便进行管理。

这个想法最直接的实现方式是让子池包含一个指向下一个子池的指针，以及一个固定大小的节点数组：

```
#define SUBPOOL_SIZE 1P24 // 一个任意数值...
struct subpool {
struct subpool *next;
struct node nodes[SUBPOOL_SIZE];
};
struct subpool *new_subpool(struct subpool *next)
{
struct subpool *pool = malloc(sizeof *pool);
if (pool) pool->next = next;
return pool;
}
```

我们也可以为子池中的数据使用灵活数组成员，并在其前面加上指向下一个子池的指针，像这样分配它们：

```
struct subpool {
struct subpool *next;
struct node nodes[];
};
struct subpool *new_subpool(size_t capacity,
struct subpool *next)
{
struct subpool *pool = 0;
size_t size = offsetof(struct subpool, nodes) +
(sizeof *pool->nodes) * capacity;
pool = malloc(size);
if (pool) pool->next = next;
return pool;
}
```

通过这种方法，我们可以分配不同大小的子池，并可能在运行时根据使用的算法调整子池的大小。不过，这里我假设每个子池使用固定大小。

我们仍然需要跟踪池中有多少空闲槽位，但无需在子池中执行此操作。我们将在池本身中进行记账，记录顶层子池中有多少空闲槽位：

```
struct node_pool {
size_t free_slots;
struct subpool *subpools;
};
```

创建池时，我们同时创建顶层子池，然后将`free_slots`计数器设置为`SUBPOOL_SIZE`，以表示顶层子池中的所有槽位都可供使用：

```
struct node_pool *new_pool(void)
{
struct node_pool *pool = malloc(sizeof *pool);
if (!pool) return 0;
struct subpool *subpool = new_subpool(0);
if (!subpool) { free(pool); return 0; }
pool->free_slots = SUBPOOL_SIZE;
return pool;
}
```

释放池时，我们需要释放所有子池。由于我们已经熟悉如何遍历链表，这并不复杂：

```
void free_pool(struct node_pool *pool)
{
struct subpool *sp = pool->subpools;
while (sp) {
struct subpool *next = sp->next;
free(sp);
sp = next;
}
free(pool);
}
```

在分配节点时，我们需要管理子池。我们将保持一个不变性：所有空闲槽位都位于顶层节点中，并且这些空闲槽位位于索引`free_slots - 1`向下到0的位置。如果还有空闲槽位，那么下一个可分配的节点将位于顶层子池的索引`free_slots - 1`处，因此我们可以返回该节点的地址并递减空闲槽位计数器。如果没有空闲槽位可用，则必须先分配一个新的子池：

# 实现一个通用内存池

## 节点分配池

```c
struct node *node_alloc(struct node_pool *pool)
{
    if (!pool->free_slots) {
        struct subpool *new_top = new_subpool(pool->subpools);
        if (!new_top) return 0;
        pool->subpools = new_top;
        pool->free_slots = SUBPOOL_SIZE;
    }
    return &pool->subpools->nodes[--(pool->free_slots)];
}
```

### 添加释放功能

我们能否也从池中释放已分配的节点？当然，当我们释放整个池时，可以释放所有内存，因此真正的问题是，我们能否将节点占用的内存标记为空闲，以便后续分配重用。我们可以通过将空闲节点槽链接成链表来实现这一点，其中分配操作取链表前端的槽，而释放操作则将新释放的节点添加到链表前端。

我们不需要将这种可用槽列表实现为包含节点的链接。任何用作节点的内存都不应在空闲列表中，而列表中的任何节点也不应被用作节点。因此，我们可以使用`union`将列表嵌入到与节点相同的内存中，该联合体要么是链表指针，要么是节点：

```c
union node_free_list {
    union node_free_list *next_free;
    struct node node;
};
struct subpool {
    struct subpool *next;
    union node_free_list nodes[SUBPOOL_SIZE];
};
```

### 分配新的子池

当我们分配一个新的子池时，它将包含`SUBPOOL_SIZE`个空闲节点，我们需要将这些节点链接成一个空闲列表。如果我们遍历`nodes[]`数组中的所有槽，将它们视为`union`中的空闲列表指针，并将它们指向数组中下一个索引的地址，我们就完成了链接。对于最后一个索引，我们将`next_free`设置为`NULL`，以表示它是最后一个空闲槽。

```c
struct subpool *new_subpool(struct subpool *next)
{
    struct subpool *pool = malloc(sizeof *pool);
    if (!pool) return 0;
    // 链接子池
    pool->next = next;
    // 链接空闲节点槽
    for (size_t i = 0; i < SUBPOOL_SIZE - 1; i++)
        pool->nodes[i].next_free = &pool->nodes[i + 1];
    pool->nodes[SUBPOOL_SIZE - 1].next_free = 0;
    return pool;
}
```

### 创建一个新池

池本身将有一个指向空闲列表前端的指针，当我们创建一个新池时，我们将空闲指针设置为顶层子池中的第一个索引。该索引是我们为子池创建的链中的第一个空闲槽。

```c
struct node_pool {
    union node_free_list *next_free;
    struct subpool *subpools;
};
struct node_pool *new_pool(void)
{
    struct node_pool *pool = malloc(sizeof *pool);
    if (!pool) return 0;
    struct subpool *subpool = new_subpool(0);
    if (!subpool) { free(pool); return 0; }
    pool->subpools = subpool;
    pool->next_free = &subpool->nodes[0];
    return pool;
}
```

### 释放整个池

我们不需要修改释放池的函数。我们不需要遍历空闲列表或以任何方式处理单个节点，因此释放池仍然只是释放其包含的所有子池。

```c
void free_pool(struct node_pool *pool)
{
    struct subpool *sp = pool->subpools;
    while (sp) {
        struct subpool *next = sp->next;
        free(sp);
        sp = next;
    }
    free(pool);
}
```

### 分配一个节点

要从池中分配一个节点，我们可以返回空闲列表前端的节点，并更新空闲列表使其指向链中的下一个节点。如果`next_free`指针为`NULL`，则没有可用槽，我们必须分配一个新的子池。完成后，我们就有了一个新的空闲节点列表，该列表从子池数组的第一个索引开始。

```c
struct node *node_alloc(struct node_pool *pool)
{
    if (pool->next_free == 0) {
        struct subpool *new_top = new_subpool(pool->subpools);
        if (!new_top) return 0;
        // 成功，因此将新池添加到列表中
        new_top->next = pool->subpools;
        pool->next_free = &new_top->nodes[0];
    }
    struct node *node = &pool->next_free->node;
    pool->next_free = pool->next_free->next_free;
    return node;
}
```

### 释放一个节点

当我们想要释放一个节点时，我们可以将其占用的内存重新解释为池中使用的联合体类型。我们交给用户的就是这种类型的内存，虽然他们将其用作`struct node`，但我们可以将其强制转换回其真实形式。^(¹³) 如果我们将内存解释为联合体类型，就可以写入其中的`next_free`指针，从而将其置于空闲列表的前端。

```c
void free_node(struct node_pool *pool, struct node *node)
{
    union node_free_list *free_list =
        (union node_free_list *)node;
    free_list->next_free = pool->next_free;
    pool->next_free = free_list;
}
```

## 通用池

如果我们能为`struct node`对象编写一个分配池，当然也可以为任何其他类型编写。但正如本书中考虑的其他数据结构一样，考虑一种能够处理所有类型的实现是值得的。我们能否实现这样一个通用的分配池，使其不关心我们将从中分配内存的具体类型？

在使用节点分配池时，我们从未显式利用池中的对象属于特定类型这一事实，因此泛化代码似乎应该是直截了当的。而且这并不太难。但我们确实在几个方面隐式地利用了我们知道底层类型这一事实，现在我们需要在没有编译器帮助的情况下处理这个问题。当我们在子池中处理`struct node`数组时，编译器为我们计算了数组的大小，并确保满足节点的对齐约束。这正是我们现在需要手动处理的事情。

### 设计通用块大小

我们将以`block_size`大小的块来处理原始内存，形式为通过`char *`指针访问的缓冲区。我们将计算这个大小，使其同时满足大小和对齐要求。这意味着与类型`T`的`sizeof(T)`含义相同：如果我们可以将对象放置在地址`a`处，那么对于所有整数`i`，我们也可以将其放置在`a + i * block_size`处。在子池中，我们将有一个指向下一个子池的指针和一个指向原始数据的指针：

```c
struct subpool {
    char *data;
    struct subpool *next;
};
```

这次我们不会将数据嵌入到子池中。我们可以这样做，但数据必须位于`block_size`倍数的偏移量处，因此需要一些额外的簿记。我们无法像使用节点数组那样使用`struct`成员来存储数据。相反，我们必须为指针、`SUBPOOL_SIZE * block_size`大小的数据以及一些额外的头部信息分配内存，以便能够从子池内存起始位置以`block_size`的倍数访问数据。这并非不可能，但很繁琐。如果我们使用单独的`malloc()`内存分配来分配数据，我们知道第一个地址具有最大对齐，因此我们可以将任何对象放置在那里。

因此，现在分配一个子池涉及两次`malloc()`调用：一次用于分配池，一次用于分配数据。函数如下所示：

```c
struct subpool *new_subpool(size_t block_size,
                            struct subpool *next)
{
    struct subpool *spool = malloc(sizeof *spool);
    if (!spool) return 0;
    spool->data = malloc(SUBPOOL_SIZE * block_size);
    if (!spool->data) { free(spool); return 0; }
    spool->next = next;
    chain_subpool(spool->data, block_size);
    return spool;
}
```

其中`chain_subpool()`负责创建空闲块的链表。

由于我们现在处理的是原始内存，我们没有用于块和空闲指针的数据结构，但如果`block_size`足够大（我们将确保这一点），我们可以在每个块中放置`void`指针，并像这样将它们链接在一起：

```c
void chain_subpool(char *data, size_t block_size)
{
    // 我们需要一个 void **，以便将 void * 写入每个块。
    void **p = (void **)data + (SUBPOOL_SIZE - 1) * block_size;
    *p = 0;
    for (size_t i = 0; i < SUBPOOL_SIZE; i++) {
        p = (void **)(data + i * block_size);
        *p = data + (i + 1) * block_size;
    }
}
```

我们遍历每个块，并将其地址转换为`void **`。如果它是指向`void`指针的指针，我们就可以向其中写入一个`void`指针。因此，我们取下一个块的地址，计算方式为`data + (i + 1) * block_size`。由于`data`是一个`char`指针，我们得到的是间隔`block_size`的地址。通过这种指针运算，我们得到的是一个`char *`指针，但我们可以将这些地址写入`void`指针中。如果`p`是一个块的地址，并将其解释为`void **`，那么`*p`就是一个我们可以写入的`void`指针，而这里正是我们写入下一个块地址的位置。这段代码可能有点难以理解，但结果是，对于每个块，其`block_size`字节的前`sizeof(void *)`个字节中存储着一个地址。在最后一个块中，该值为一个 NULL 指针；我们在`*p = 0`这一行中设置了它，而对于其余块，该地址则是下一个块的起始位置。

让这一切正常工作的关键在于，`block_size`必须既能让你在块中嵌入指针，又能让你放置池要处理的对象。我们必须满足两个约束条件。块的大小必须足够大，既能容纳`void *`，又能容纳对象，因此如果你计划在池中放置类型为`T`的对象，它至少必须是`MAX(sizeof(void *), sizeof(T))`。块还必须对齐，以便你可以在每个块的起始位置同时放置`void *`和`T`对象，因此对齐方式必须是两种类型对齐方式的最大值：`MAX(alignof(void *), alignof(T))`。（请记住，你需要包含`<stdalign.h>`才能使用`alignof()`。）为了同时满足这两个约束条件，`block_size`必须是`MAX(alignof(void *), alignof(T))`的倍数，且大小至少为`MAX(sizeof(void *), sizeof(T))`，自然我们希望取满足条件的最小倍数。以下函数计算了这样一个块大小，其中类型的大小和对齐方式分别由`type_size`和`type_align`给出：

```c
#define MAX(a,b) (((a) > (b)) ? (a) : (b))
static inline
size_t aligned_block_size(size_t type_size, size_t type_align)
{
    // 块大小必须是对齐方式的倍数，且至少为 min_size。
    size_t min_size   = MAX(sizeof(void *), type_size);
    size_t align      = MAX(alignof(void *), type_align);
    size_t block_size = ((min_size - 1) / align + 1) * align;
    return block_size;
}
```

要获取类型为`T`的对象的块大小，你可以使用`aligned_block_size(sizeof(T), alignof(T))`。

我们的计划是让分配池只处理一种类型的对象，这样我们就可以在创建池时计算块大小，并将其与池一起存储（连同子池列表和空闲列表）：

```c
struct pool {
    struct subpool *top_pool;
    size_t block_size;
    void *next_free;
};
```

我们无法编写一个以类型为参数的函数，因此我们编写一个基于大小和对齐值来创建池的函数：

```c
struct pool *new_pool_type(size_t type_size, size_t type_align)
{
    size_t block_size = aligned_block_size(type_size, type_align);
    // 检查大小溢出...
    if (SIZE_MAX / SUBPOOL_SIZE < block_size) return 0;
    struct pool *pool = malloc(sizeof *pool);
    if (!pool) return 0;
    pool->top_pool = new_subpool(block_size, 0);
    if (!pool->top_pool) { free(pool); return 0; }
    pool->block_size = block_size;
    pool->next_free = pool->top_pool->data;
    return pool;
}
```

这个函数与上一节中的函数非常相似，不同之处在于我们需要确保在将`SUBPOOL_SIZE`与`block_size`结合时不会发生大小溢出，并且我们将空闲列表中的第一个空闲块地址作为子池`data`的地址。

当然，如果能够基于类型来分配池会更方便，虽然我们无法编写一个以类型为参数的函数，但我们可以编写一个宏来实现。因此，我们可以编写一个`new_pool()`宏，它接受一个类型作为参数，获取该类型的大小和对齐规格，然后调用`new_pool_type()`函数：

```c
#define new_pool(type) new_pool_type(sizeof(type), alignof(type))
```

当我们释放一个分配池时，必须记得释放子池的数据以及子池本身，但除此之外，这个函数很简单。

```c
void free_pool(struct pool *pool)
{
    struct subpool *sp = pool->top_pool;
    while (sp) {
        struct subpool *next = sp->next;
        free(sp->data);
        free(sp);
        sp = next;
    }
    free(pool);
}
```

当我们分配新的内存块，以及将它们归还到空闲列表时，空闲列表是一个由`void`指针组成的链表。关于`void *`另一端是什么，没有任何信息，因此我们必须对看到的内容进行转换才能操作它。为了将下一个空闲内存块交付给用户，我们可以返回`pool->next_free`所指向的地址，但要更新空闲列表，我们还必须更新`pool->next_free`，使其指向列表中的下一个块。然而，如果`next_free`指向一个内存块，那么该块是空闲的，这意味着它应该包含我们可以解释为空闲列表中指针的数据。因此，我们可以将`pool->next_free`转换为`void **`，并读取它指向的`void *`。那将是下一个空闲块的地址，我们应该将`pool->next_free`更新为指向那里：

```c
void *pool_alloc(struct pool *pool)
{
    if (pool->next_free == 0) {
        struct subpool *new_top =
            new_subpool(pool->block_size, pool->top_pool);
        if (!new_top) return 0;
        pool->top_pool = new_top;
        pool->next_free = new_top->data;
    }
    void *p = pool->next_free;
    pool->next_free = *(void **)pool->next_free;
    return p;
}
```

当我们向池归还一个块时，我们反向执行相同的操作。我们获取要归还的内存，并将其解释为`void **`。这意味着我们现在认为它指向一个地址，我们可以在该地址写入一个指向当前空闲列表的指针，之后我们可以更新`next_free`使其指向刚刚释放的块。

```c
void pool_free(struct pool *pool, void *p)
{
    void **next_free = (void **)p;
    *next_free = pool->next_free;
    pool->next_free = next_free;
}
```

像我们在这里处理空闲列表那样操作原始内存，意味着我们必须格外小心。但我们确保了块的大小和对齐约束允许我们在每个块的起始位置放置`void *`数据，并且由于我们在读写块时也小心地进行类型转换，因此我们使其正常工作。

现在我们有了一个通用的分配池，我们可以从中获取大小相等的内存块，并在使用完毕后将其归还。如果我们在算法中使用该池，之后可以一次性释放所有内存块，而无需逐个释放它们。

我们可以尝试扩展我们的池，使其能够处理可变大小的内存块，但这将大大增加簿记开销，最终我们相当于在实现一个已有的 `malloc()/free()` 运行时系统。而且，我们的解决方案很可能不如一个经过高度优化且每天被成千上万用户测试的系统。

我们也可以考虑改进池，使其在子池不再使用时将其删除。然而，我同样不鼓励这样做。我们当前的实现没有跟踪一个内存块属于哪个子池，而这样做会带来大量的簿记开销。在不了解这一点的情况下，跟踪子池中最后一个内存块何时被释放是很困难的。

不，我认为这就是我对于分配池所能做到的程度了。至少，我从未将其推进得更远，但我已经成功地使用自定义分配器为链接、节点等实现了许多数据结构。现在，你也可以做到这一点。

脚注 1