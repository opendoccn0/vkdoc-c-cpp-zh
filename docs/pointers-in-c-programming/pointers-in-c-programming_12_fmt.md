# 12. 搜索树

*搜索树*，或者在本章中特指二叉搜索树，也是递归定义的。二叉搜索树要么是一棵*空树*，要么是一个包含一个值和两棵子树（左子树和右子树）的*节点*。此外，我们要求节点中的值大于其左子树中的所有值，且小于其右子树中的所有值。正是这最后一个性质使得搜索树对许多算法具有吸引力。如果我们知道较小的值在左边，较大的值在右边，我们就可以高效地在树中进行搜索，我们将会看到这一点。

图 12-1 展示了三棵不同的搜索树，其中包含整数 1、3、6 和 8。我将空树显示为“接地”符号，但传统上我们不在图中显示它们，在后续的图中，我将省略它们。在 A) 中，根节点持有值 1，它有一个空的左子树，其右子树的根节点持有值 3。在 B) 中，根节点持有值 6，并且同时拥有左子树和右子树。左侧子树的根节点持有值 3，右侧子树的根节点持有值 8。C) 中的所有树都有空的右子树。显而易见，一组值的树表示并不唯一，因为有很多种方式可以组织这些值，使它们满足这些性质。不过，这种组织方式会影响搜索时的性能。当你想找到持有值 `v` 的节点（如果有的话）时，你从树的根节点开始。如果根节点的值就是 `v`，那么你就完成了，可以返回该节点。如果不是，你判断 `v` 是否小于根节点的值，如果是，则应在左子树（其中存放较小的值）中搜索。另一方面，如果 `v` 更大，则在右子树中搜索。如果你到达一棵空树，则说明该值不在树中。

![../images/500158_1_En_12_Chapter/500158_1_En_12_Fig1_HTML.png](img/500158_1_En_12_Fig1_HTML.png)

图 12-1：三棵不同的搜索树，包含数字 1、3、6 和 8

搜索所需的时间与树的高度成正比，而树的高度可能与树中元素的数量成正比（如图 12-1 中 A) 和 C) 的情况）。如果树是平衡的，即所有节点的左右子树深度大致相同，那么深度与元素数量成对数关系。有许多保持搜索树平衡的策略，但我建议你参考算法与数据结构的教科书来深入探索。在本章中，我们只关注实现该数据结构的策略。为简单起见，我们只考虑包含整数且无重复值的树。

## 树的操作

我们希望实现以下操作：

1.  判断一个值是否在树中
2.  向树中插入一个新元素
3.  从树中删除一个值

当然，我们还应该有在树使用完毕后释放其内存的代码。

### 包含（Contains）

如果我们在树 `t` 中搜索值 `v`，那么：

1.  如果 `t` 为空，我们报告 `v` 不在其中。
2.  如果 `t` 中的值是 `v`，那么我们报告它存在。
3.  否则，如果 `v` 小于 `t` 中的值，我们在 `t` 的左子树中查找；如果 `v` 更大，我们在 `t` 的右子树中查找。

这是一个递归操作，我们有两个基准情况：`t` 为空，或者 `t` 持有我们正在寻找的值。递归情况涉及搜索子树，我们可以根据 `t` 根节点的值来确定搜索哪棵子树。

### 插入（Insert）

如果我们想向树 `t` 中插入一个值 `v`，那么：

1.  如果 `t` 为空，我们应该创建一棵只有一个叶节点的树，该节点持有值 `v`，并且左右子树均为空。
2.  如果 `t` 有一个值，并且就是 `v`，那么我们保持 `t` 不变。它已经拥有该值，并且定义中的顺序性质阻止搜索树持有多个相同的值。
3.  否则，如果 `v` 小于 `t` 中的值，则将其插入 `t` 的左子树；如果 `v` 更大，则将其插入 `t` 的右子树。

同样，这是一个递归操作。基准情况再次是空树或根节点值为 `v` 的树，递归情况则是插入左子树或右子树。

### 删除

删除是操作中最复杂的一种。整体流程如下：

1.  如果 `t` 为空，则操作完成。
2.  如果 `t` 的值为 `v`，则删除 `t` 并用一个子树替换它（见下文）。
3.  否则，根据 `v` 是小于还是大于 `t` 中的值，从左侧或右侧子树中删除 `v`。

第 2 步是操作比其他步骤更复杂的地方。要删除树根中的值，我们需要构建一棵仍然包含所有剩余值的树。这里有两种情况。第一种，当 `t` 最多只有一个非空子树时，我们可以直接替换它；第二种，如果它的两个子树都非空，我们将 `t` 中的值替换为其左子树中的最大值，然后从该左子树中移除该值。

考虑第一种情况，即 `t` 至少有一个空子树，并参考图 12-2。在图中，`t` 是以黑色节点为根的树，灰色三角形代表（可能的）非空树。如果我们用 `t` 的非空子树替换 `t`，我们就删除了该值，因为任何值在树中最多出现一次。如果 `t` 是左子树，则 `t` 子树中的所有值都小于 `t` 父节点中的值；如果 `t` 是右子树，则所有值都大于 `t` 父节点中的值。因此，用 `t` 的子树替换 `t` 将满足搜索树的顺序属性。

如果 `t` 的两个子树都非空，我们不能用其中一个替换 `t`，但可以这样做：在整个树中找到小于 `v` 的最大值。由于它必须小于 `v`，该值一定在 `t` 的左子树中，并且由于它应该是最大的，它一定位于该子树的最右侧节点中；参见图 12-3。要获取这个值，我们进入 `t` 的左子树，然后只要存在非空的右子树，就沿着树向下遍历。当我们到达一个右子树为空的节点时，我们就找到了目标。我们取出该值，并将 `t` 的值更新为该值。现在我们已经从树中删除了 `v`，但有了两个相同的值副本，即最右侧节点中的值。我们需要去掉其中一个。然而，根据定义，最右侧节点有一个空的右子树，因此我们可以按照前一种情况删除该节点。所以，我们从 `t` 的左子树中删除 `t` 的新值，然后操作完成。

![../images/500158_1_En_12_Chapter/500158_1_En_12_Fig3_HTML.png](img/500158_1_En_12_Fig3_HTML.png)

图 12-3：在具有两个非空子树的树中删除一个值

![../images/500158_1_En_12_Chapter/500158_1_En_12_Fig2_HTML.png](img/500158_1_En_12_Fig2_HTML.png)

图 12-2：在最多有一个非空子树的树中删除

通过获取右子树中的最左侧值也可以同样有效地完成此过程，但我们选择左子树中的最右侧值更多是出于传统而非其他原因。

### 释放

当我们释放树所占用的内存时：

1.  释放一棵空树，什么也不做——它已经被释放了。
2.  否则，先释放左子树和右子树，然后释放树本身。

### 递归数据结构与递归函数

我们在实现列表时没有讨论这一点，因为列表操作起来特别简单。然而，对于递归数据结构，通常用递归的方式来思考其操作也很有用。递归解决方案通常比相应的迭代解决方案更直接，因为它们与数据结构紧密匹配。但是，它们是有代价的。如果我们递归地解决问题，递归调用可能会填满调用栈，幸运的话会导致程序崩溃，或者更糟，破坏我们的内存。对于搜索树，这通常不是问题。如果我们保持搜索树平衡，那么递归深度与树中节点数成对数关系。这意味着我们可以将节点数翻倍，而递归调用只需深入一层。不幸的是，我们在本章中不会编写平衡树，所以这对我们没什么帮助。即使我们确实有平衡树，函数调用也存在一些开销，如果我们不使用递归，这些开销是可以避免的。

那么，当从编程角度来看，最佳解决方案是简洁的递归代码，但执行约束阻止我们使用递归时，我们该怎么办？我们将通过本章中对树所需的操作来探讨这个问题，但简短的答案是，有时递归不是问题，你可以安全地使用递归函数。所谓的*尾递归*就是这种情况。如果一个函数调用自身，但立即返回递归调用的结果——也就是说，它不对递归调用的结果进行任何进一步处理，只是返回它——那么这个函数就被称为尾递归。那么递归就完全不是必需的。大多数编译器，如果你开启优化，会将此类函数转换为循环，调用它们只涉及一个栈帧。你不会冒填满栈的风险，并且除了第一次调用之外，你不会产生任何函数调用开销。如果你的编译器不为你做这件事，你自己重写这样一个函数也很简单。我们将看到几个此类递归的例子。

我们并不总能得到尾递归的解决方案。在树中，如果我们需要在一个节点的两个子树上都进行递归，例如释放内存，那么最多只有一个递归调用可以是函数本身的结果。当你处于这种情况时，你可能不得不在堆上分配一个显式栈。堆上的可用内存比栈上多，这缓解了超出栈空间的问题。然而，用显式栈替换调用栈并不总是那么简单。调用栈所做的不仅仅是把新调用压入栈中；当你完成一个递归调用时，你还需要返回到调用函数中的正确位置。你必须在自己的代码中模拟函数调用，虽然有时很容易，但也可能变得复杂。我们将看到几个使用显式栈的例子，并讨论为什么在我们需要它们来处理树的情况下，这样做并不可取。

如果我们考虑使用显式栈来做诸如释放树中节点之类的事情，还有另一个问题。如果栈需要我们分配堆内存——为了能够处理任意大的树，它必须这样做——那么操作可能会失败。如果`malloc()`返回`NULL`，我们就遇到了错误。我们必须处理这个问题，但如果我们需要内存来完成递归树遍历，那我们就麻烦了。像释放内存这样的事情绝不应该失败——*必须*永不失败——因为实际上不可能从中恢复。即使我们可以从失败中恢复，我们也可能会泄漏内存。更好的做法是找到一个解决方案，我们可以重用已有的内存来解决问题。当然，对此没有通用的解决方案。我们可以重用哪些内存以及如何安排现有内存，取决于我们拥有的数据结构。只要你稍微努力一下，通常都会有解决方案。我们将看到一种修改搜索树的方法，它允许我们在不使用递归、显式栈或任何额外内存的情况下遍历和删除树。

内容还有很多，请继续阅读。

## 直接实现

我们首先将操作直接翻译成 C 语言代码。这会带来一些问题，特别是在错误处理和效率方面，但我们很快就会解决这些问题。

树的数据结构与列表示例中的预期一致。我们有一个包含一个值和两个子树的节点，子树必须是指向节点类型`struct`的指针。我们还定义了一个类型`stree`，它是指向`struct node`的指针：
```
struct node {
int value;
struct node *left;
struct node *right;
};
typedef struct node *stree;
```
与列表类似，我们编写一个函数来分配基本的`struct`。之前是`struct link`；现在是`struct node`。该函数将成员值作为输入，但在插入函数中，我们只会插入新的叶子节点，因此我们为此情况添加一个宏。
```
struct node *node(int value, stree left, stree right)
{
struct node *n = malloc(sizeof *n);
if (n) *n = (struct node) {
.value = value, .left = left, .right = right
};
return n;
}
#define leaf(V) node(V, 0, 0)
```
函数中的`if`语句检查`malloc()`是否返回了非`NULL`值，如果是，则将`struct node`的值赋给`n`。你也可以将函数实现为：
```
struct node *node(int value, stree left, stree right)
{
struct node *n = malloc(sizeof *n);
if (n) {
n->value = value;
n->left = left;
n->right = right
};
return n;
}
```
没有特别充分的理由偏好其中一个版本；我只是碰巧喜欢第一个。

`contains()`操作的直接实现如下所示：
```
bool contains(stree t, int val)
{
if (!t)              return false;
if (val == t->value) return true;
if (val < t->value)  return contains(t->left, val);
else                 return contains(t->right, val);
}
```
对于该操作来说，这是一个很好的解决方案，我对此没有任何改动。它很简单，直接遵循了操作的定义，并且是尾递归的。在两个递归情况下，`contains()`的返回值是递归调用`contains()`的直接结果。这意味着你的编译器很可能会将递归调用转换为生成代码中的循环。如果你不害怕查看汇编代码，你可以使用例如 godbolt.org 来检查生成的代码，我已将此函数放在链接[`https://godbolt.org/z/3adTr3`](https://godbolt.org/z/3adTr3)中。在那里，你可以看到不同编译器为此函数生成的内容。如果你在不进行优化的情况下生成代码，递归函数将包含一个或多个`call`指令。如果你开启优化，`call`指令就会消失，取而代之的是循环（形式各异，取决于编译器）。如果你想了解编译器生成的代码，Godbolt.org 是一个极好的资源。要检查尾递归函数是否被转换为循环，你通常可以检查它生成的代码是否包含`call`指令。如果你的编译器不受 godbolt.org 支持，你将需要自己生成汇编代码——编译器文档会告诉你如何操作——然后进行检查。编译器通常会将尾递归函数转换为循环。C 标准并未要求这样做，但这通常是一个安全的假设。

`insert()`操作如下所示：
```
stree insert(stree t, int val)
{
if (!t) return leaf(val); // 可能失败，但我们不处理
if (val < t->value) {
t->left = insert(t->left, val);
} else {
t->right = insert(t->right, val);
}
return t;
}
```
如果`t`为空，我们返回一个包含该值的新叶子节点。如果`val`小于`t->value`，则通过插入更新`t`的左子树；如果大于，则通过插入更新`t`的右子树。如果`t->value == val`，我们什么也不做；只是在函数末尾返回`t`。

这个函数比`contains()`问题更多。首先，`leaf()`中可能存在分配错误，在这种情况下，我们返回一个本不应为空的空树。如果我们从一个空树开始，这很容易捕获，因为我们可能会注意到向空树添加值不应该返回一个空树。然而，如果我们向非空树插入，我们会沿着树结构递归调用，在某个深处，我们插入了一个本应是叶子节点的空子树。我们无法从调用中获取任何关于此问题的信息。无论是否发生错误，我们都会得到一个指向输入树的指针。

解决此问题的一个方法是在递归插入树之前分配新的叶子节点。这样，如果发生错误，我们可以返回`NULL`，并且由于成功的插入永远不会返回空树，我们可以将其识别为错误。
```
stree insert_node(stree t, struct node *n)
{
if (!t) return n;
if (n->value == t->value) {
free(n); // 它已经在这里了
} else if (n->value < t->value) {
t->left = insert_node(t->left, n);
} else {
t->right = insert_node(t->right, n);
}
return t;
}
stree insert(stree t, int val)
{
struct node *n = leaf(val);
if (!n) return 0;
return insert_node(t, n);
}
```
当然，如果该值已经存在于树中，我们就白白分配了一个新节点，但这是在此处正确处理分配错误的代价。预先分配，即使冒着再次删除的风险，通常也是解决此类问题的可接受方案。如果你想避免额外的分配，你可以先调用`contains()`（代价是额外进行一次搜索）。

另一个问题是该函数不是尾递归的。当我们在子树中插入`val`时，我们需要相应地更新`t`的其中一个子树。当我们在递归调用之后还有更多工作要做时，我们就无法实现尾递归。因此，这里会有函数调用，带来开销以及超出栈空间的风险。

要执行删除操作，我们需要一个函数来查找树中最右侧节点的值。我们可以像这样实现一个函数：
```
int rightmost_val(stree t)
{
assert(t);
if (!t->right) return t->value;
else return rightmost_val(t->right);
}
```
我们不会用空树调用它，所以我们对此进行断言。否则，`t->right`将解引用一个`NULL`指针，这是我们始终要避免的。我们测试是否存在右子树，如果不存在，则返回`t`的值。否则，我们继续在`t`的右子树中搜索。该函数是尾递归的，使用优化编译器，你将得到一个高效的循环函数。

现在我们可以实现`delete()`：


```c
stree delete(stree t, int val)
{
if (!t) return t;
if (val == t->value) {
if (!(t->left && t->right)) {
stree subtree = t->left ? t->left : t->right;
free(t);
return subtree;
} else {
t->value = rightmost_val(t->left);
t->left = delete(t->left, t->value);
}
} else if (val value) {
t->left = delete(t->left, val);
} else if (val > t->value) {
t->right = delete(t->right, val);
}
return t;
}
```

如果我们有一个空树，结果就是树本身。如果 `t` 的值正是我们要删除的，我们就有前面讨论过的两种情况。当 `t` 不同时拥有两个子树时，我们移除 `t` 并返回它的子树。表达式

```
t->left ? t->left : t->right
```

如果左子树不为空则返回左子树，否则返回右子树。如果两个子树都为空，我们得到右子树，但这无关紧要，因为它们都是 `NULL`。如果 `t` 同时拥有两个子树，我们获取最右侧的值，将其放入 `t->value`，然后从 `t->left` 中删除它。

最后，如果 `t->value` 大于或小于 `val`，我们递归删除，并相应地更新左子树或右子树。

这个函数，像 `insert()` 一样，不是尾递归的。递归调用后更新子树阻止了这一点。

当我们释放一棵树时，我们也必须释放两个子树。该函数可以如下所示：

```c
void free_stree(stree t)
{
if (!t) return;
free_stree(t->left);
free_stree(t->right);
free(t);
}
```

显然，这也不是尾递归。我们无法将其改为尾递归，因为其中涉及两次递归调用。

如果你想从数组构建一棵树，可以编写如下函数：

```c
stree make_stree(int n, int array[n])
{
stree t = 0;
for (int i = 0; i < n; i++) {
t = insert(t, array[i]);
}
return t;
}
```

这里我们并没有递归问题，至少不是直接的问题。我们只是迭代调用了 `insert()`（而该函数确实存在递归问题）。

如果你想打印一棵树，你需要同时打印左子树和右子树，因此这里需要递归，而且同样由于两次递归调用，我们无法实现尾递归：

```c
void print_stree(stree t)
{
if (!t) return;
putchar('(');
print_stree(t->left);
putchar(',');
printf("%d", t->value);
putchar(',');
print_stree(t->right);
putchar(')');
}
```

## 按引用传递

我们在插入和删除操作中遇到的问题，与第 11 章第一个链表实现中的设计缺陷相同。我们设计的函数返回一棵新树，而不是修改现有树。这意味着递归调用返回的树需要存储到 `t` 的某个子树中。我们对链表所做的修改在这里同样适用。我们希望函数接收一棵可更新的树作为输入。这意味着空树不能是 `NULL` 指针，而必须是其他形式，或者至少如果它是 `NULL` 指针，则必须按引用传递。我们可以采用链表中的任一解决方案：使用指向指针的指针作为表示，或者使用哑节点。第一种方案在这里可行，因此我们将采用它。

我们仍然将类型 `stree` 定义为指向 `struct node` 的指针，但会修改操作，使其处理指向 `stree` 的指针，而不是 `stree` 本身。因此，函数接收指向节点指针的指针。空树是指向 `NULL` 指针的指针。

栈上的 `stree *` 指针可以很好地表示一棵树；我们只需在函数调用中按引用传递它即可。但如果你想要一个堆分配的树，我们也可以提供一个相应的函数：

```c
stree *new_stree(void)
{
stree *t = malloc(sizeof *t);
if (t) *t = 0;
return t;
}
```

该函数分配一个 `stree *` 指针，如果成功，则将指向的值设置为 `NULL`，从而创建一棵空树。

如果我们堆分配树，还应该有一个释放它们的函数。因此，让我们将之前的 `free_stree()` 函数重命名为一个明确表示仅释放节点的函数：

```c
void free_nodes(struct node *n)
{
if (!n) return;
free_nodes(n->left);
free_nodes(n->right);
free(n);
}
```

并提供一个用于释放整棵树的第二个函数。

```c
static inline
void free_stree(stree *t)
{
free_nodes(*t);
free(t);
}
```

现在，我们让操作接收一个 `stree *` 参数，这意味着我们必须解引用该参数才能获取节点。对于 `contains()`，函数变为：

```c
bool contains(stree *tp, int val)
{
assert(tp);
stree t = *tp;
if (!t)              return false;
if (val == t->value) return true;
if (val < t->value)  return contains(&t->left, val);
else                 return contains(&t->right, val);
}
```

为了使代码更易读，我将 `*tp` 转换为 `stree` 类型，以便用变量 `t` 来引用这棵树。函数中其他部分变化不大，但在递归调用中，我们必须提供树的地址，而不是树本身。因此，当递归调用 `contains()` 时，我们获取 `t` 的左子树或右子树的地址。我们需要用 `struct node` 指针的地址来调用 `contains()`，因此我们递归调用时使用 `&t->left`（左子树的地址）或 `&t->right`（右子树的地址）。`&` 运算符的绑定规则使得 `&t->left` 表示 `&(t->left)`，即 `t` 的 `left` 成员的地址，而不是 `(&t)->left`，后者是 `t` 的地址所指向结构的 `left` 成员。由于 `&t` 不是指向结构的指针，而是指向指针的指针，它没有 `left` 成员，因此表达式 `(&t)->left` 会导致类型错误。

当我们在 `insert()` 中使用指向树的指针时，我们会将其解释为应该插入的目标位置。如果目标指向 `NULL`，则说明是一棵空树，如果我们将一个节点写入目标，则相当于在那里放置了一棵树。因此，我们可以将 `insert()` 编写为：

```c
bool insert(stree *target, int val)
{
assert(target);
stree t = *target;
if (!t) {
return !!(*target = leaf(val));
}
if (val < t->value) {
return insert(&t->left, val);
} else {
return insert(&t->right, val);
}
}
```

我们再次获取 `target` 指向的树，以使代码更易读。如果它为 `NULL`，那么 `target` 是一个保存空树的地址，我们希望该地址保存一个新的叶子节点。因此，我们分配一个叶子节点并将其放入 `*target`。赋值本身也是一个表达式，所以 `(*target = leaf(val))` 会返回一个值，即赋值的右侧部分，也就是新的叶子节点。如果分配失败，我们会得到 `NULL`。如果我们像之前见过的 `!!` 技巧那样，将指针转换为布尔值，那么赋值的结果就会变成一个值：如果分配成功则为真，否则为假。我们将返回这个值，以指示插入是否成功。

递归情况没有改变，只是我们在调用时传递的是子树的地址，而不仅仅是子树本身。这意味着我们可以修改递归中使用的树，因此无需在调用后更新树。该函数现在是尾递归的。


当你在函数调用中将地址作为参数传递时，请务必小心。如果它是栈上对象的地址，你可能会遇到麻烦。这本身并没有什么问题。如果我们将一棵树（一个 `stree` 对象）放在栈上，并使用我们的操作来处理它，那么我们就拥有了一棵在栈上的树。只要我们在函数返回后不再使用它（因为那时它已经不存在了，我们当然也无法使用），一切都会正常。但是，如果我们，例如，获取了 `t` 的地址并将其传递给 `insert()` 的递归调用，我们可以写入该地址，但我们写入的将是一个局部变量。一旦 `insert()` 调用结束，我们放入其中的内容就会丢失。此外，编译器会发现我们使用了局部变量的地址，而该地址在递归调用中（每次调用都会为局部变量分配新内存）本应发生变化，因此尾递归优化将无法进行。不过，这只是一个小问题，因为如果我们试图在调用中传递局部变量的地址，函数本身就已经出错了。当然，我们这里并没有这样做。我们在函数调用中传递的地址是堆上分配的节点中的地址。

更新后的 `delete()` 也是尾递归的：

```c
stree *rightmost(stree *t)
{
assert(t && *t);
if (!(*t)->right) return t;
else return rightmost(&(*t)->right);
}
void delete(stree *target, int val)
{
assert(target);
stree t = *target;
if (!t) return;
if (val == t->value) {
if (!(t->left && t->right)) {
stree subtree = t->left ? t->left : t->right;
*target = subtree;
free(t);
} else {
stree *rm_ref = rightmost(&t->left);
stree rm = *rm_ref;
t->value = rm->value;
*rm_ref = rm->left;
free(rm);
}
} else if (val < t->value) {
delete(&t->left, val);
} else if (val > t->value) {
delete(&t->right, val);
}
}
```

![../images/500158_1_En_12_Chapter/500158_1_En_12_Fig4_HTML.png](img/500158_1_En_12_Fig4_HTML.png)

图 12-4

`rightmost()` 的返回值

我们新的 `rightmost()` 返回保存指向最右侧树指针的地址；参见图 12-4。我们沿着树的 `right` 指针向下搜索，直到找到一个 `right` 为空的节点。然而，我们在函数中使用的变量是保存树的地址，而不是树本身。因此，当我们到达最右侧节点时，`rightmost()` 调用的参数是父节点中的地址。解引用 `rightmost()` 调用的结果会得到最右侧节点，而写入该结果则会修改父节点中的 `right` 树。我们利用这一点来删除左子树中最右侧的值。我们解引用最右侧的引用，将其值放入 `t`，然后直接用其左子节点替换最右侧的树，这次无需第二次调用 `delete()`。

我们剩下的函数 `make_stree()` 和 `print_stree()` 变化不大。我们将在 `make_stree()` 中在堆上分配一个新的树指针，并在 `print_stree()` 中通过引用传递树：

```c
stree *make_stree(int n, int array[n])
{
stree *t = new_stree();
if (!t) return 0;
for (int i = 0; i < n; i++) {
if (!insert(t, array[i])) {
free_stree(t);
return 0;
}
}
return t;
}
void print_stree(stree *t)
{
if (!*t) {
printf("()");
return;
}
putchar('(');
print_stree(&(*t)->left);
putchar(',');
printf("%d", (*t)->value);
putchar(',');
print_stree(&(*t)->right);
putchar(')');
}
```

在 `print_stree()` 中，我没有费心去创建一个保存参数解引用值的变量。这里，`t` 是指向树的指针。这意味着我需要解引用 `t` 才能得到一棵树，这就是为什么你会看到诸如 `&(*t)->left` 这样的表达式。我们解引用 `t` 得到一棵树 `*t`，然后获取其中的 `left` 树 `(*t)->left`，最后获取该树的地址 `&(*t)->left`。

## 重构

`contains()`、`insert()` 和 `delete()`（除了 `rightmost()`）中的递归搜索是相同的，因此我们可以将其提取为一个独立的函数并重构代码。我们可以编写一个函数 `find_loc()`（查找位置），它返回指向包含给定值的节点的地址，或者，如果该值不在树中，则返回它应该存放的位置的地址。它看起来像这样：

```c
stree *find_loc(stree *t, int val)
{
if (!*t || (*t)->value == val)
return t;
else if (val < (*t)->value)
return find_loc(&(*t)->left, val);
else
return find_loc(&(*t)->right, val);
}
```

要检查一棵树是否包含某个值，找到其位置，然后检查那里是否有一棵树。如果有，则树包含该值；如果没有，则不包含。由于 `find_loc()` 返回树应该所在的地址，我们必须解引用它并将指针转换为布尔值：

```c
bool contains(stree *t, int val)
{
return !! *find_loc(t, val);
}
```

在 `insert()` 和 `delete()` 中，我们不再进行搜索，而是调用 `find_loc()`，然后根据找到的结果更新树：

```c
bool insert(stree *t, int val)
{
stree *target = find_loc(t, val);
if (*target) return true; // 已存在
else return !!(*target = leaf(val));
}
void delete(stree *t, int val)
{
stree *target = find_loc(t, val);
if (*target) {
stree t = *target;
if (!(t->left && t->right)) {
*target = t->left ? t->left : t->right;
free(t);
} else {
stree *rm_ref = rightmost(&t->left);
stree rm = *rm_ref;
t->value = rm->value;
*rm_ref = rm->left;
free(rm);
}
}
}
```

### 迭代函数

`contains()`、`insert()` 和 `delete()` 操作不再是递归的，但它们依赖于 `find_loc()` 和 `rightmost()`，而这两个函数是递归的。然而，这两个函数都是尾递归的，因此当你启用优化时，编译器生成的代码将不涉及函数调用。当然，如果你不愿意依赖编译器优化的“仁慈”，你可以自己将这些函数转换为迭代版本。对于尾递归函数，这通常很简单。

以 `find_loc()` 为例：

```c
stree *find_loc(stree *t, int val)
{
if (!*t || (*t)->value == val)
return t;
else if (val < (*t)->value)
return find_loc(&(*t)->left, val);
else
return find_loc(&(*t)->right, val);
}
```

我们想用循环替换递归，因此我们设置一个循环条件，当满足递归的基本情况并直接返回时，该条件应终止循环。通常，对基本条件取反即可。

```c
stree *find_loc(stree *t, int val)
{
while (*t && (*t)->value != val) {
// 循环体
}
return t;
}
```

然后，在循环体内，在通常进行递归调用的地方，改为更新函数参数。递归调用会给参数赋予新值；我们直接给它们赋予这些值。所以

```c
find_loc(&(*t)->left, val);
```

将变为

```c
t = &(*t)->left; val = val;
```

这里对 `val` 的赋值显然是不必要的。`find_loc()` 的循环版本如下所示：

## 显式栈

`free` 和 `print` 仍然使用递归。如果我们想避免超出栈空间，可以将递归从调用栈转移到显式栈。我们会看到这也会带来它自身的问题，但让我们先实现它。

表示栈的一种方式是使用单向链表。栈帧保存递归所需的信息，以及一个指向下一个栈帧的 `next` 指针。如果栈为 `NULL`，则表示栈为空。对于 `free_nodes()`，我们可以像这样实现栈和栈帧：

```
struct free_frame {
    struct node       *node;
    struct free_frame *next;
};
void free_push(struct free_frame **stack, struct node *node)
{
    if (!node) return;
    struct free_frame *frame = malloc(sizeof *frame);
    if (!frame) abort(); // 我们不容忍错误！
    *frame = (struct free_frame){ .node = node, .next = *stack };
    *stack = frame;
}
struct node *free_pop(struct free_frame **stack)
{
    struct free_frame *top = *stack;
    struct node *node = top->node;
    *stack = top->next;
    free(top);
    return node;
}
```

`push()` 和 `pop()` 函数通过引用（即指向栈帧指针的指针）来操作栈，因此它们可以修改栈。当我们调用 `push()` 时，会分配一个新的栈帧，用节点和当前栈顶对其进行初始化，然后将栈指针指向新帧，这样新帧就成为新的栈顶。如果分配失败，则终止程序。释放数据不应失败，因为我们不知道如何处理这种情况——我们很可能使程序处于不一致状态，并且极有可能导致内存泄漏。我们可以尝试恢复，以免导致整个程序崩溃，但在这里我选择放弃并调用 `abort()`。在接下来的打印代码中，我们会以稍微优雅一些的方式处理恢复。

现在，`free_nodes()` 函数将其输入压入栈，然后只要栈中有帧就循环。它弹出栈顶帧，将两个子树压入栈，然后释放节点：

```
void free_nodes(struct node *n)
{
    struct free_frame *stack = 0;
    free_push(&stack, n);
    while (stack) {
        n = free_pop(&stack);
        free_push(&stack, n->left);
        free_push(&stack, n->right);
        free(n);
    }
}
```

当我们先压入左子节点时，它会最后被处理，因为栈遵循后进先出的原则。如果我们想先处理左子树（就像递归中那样），就必须以相反的顺序压入子树。不过，在删除节点时顺序并不重要，因此先删除右子树再删除左子树也是可以的。

当打印一棵树时，我们需要先打印左子树再打印右子树，因此我们必须先压入右子树再压入左子树。然而，处理打印比这要稍微复杂一些。在递归调用前后，我们需要执行多个操作。在处理左子树之前，我们必须打印一个左括号。在左子树的递归调用之后，我们必须打印一个逗号、节点的值以及另一个逗号；只有这样才能对右子树进行递归，并且一旦右子树处理完毕，我们必须打印一个右括号。如果在递归调用后需要返回到函数中的不同状态，那么用显式栈替换调用栈通常会变得复杂。当我们转向显式栈时，有各种不同的技术和策略来处理函数的状态。尽管如此，尽管打印函数比 `free_nodes()` 更复杂，但它仍然相当简单，我们稍后实现的解决方案只是将函数中执行的各种操作压入栈。在我们的栈帧中，我们放入一个操作，可以是用于打印“(”的 `LPAR`、用于递归处理树的 `TREE`、用于打印逗号的 `COMMA`、用于打印节点值的 `VALUE`，以及用于打印“)”的 `RPAR`。对于 `TREE` 和 `VALUE`，我们需要一个关联的节点，因此栈帧中也包含一个 `struct node` 指针。

```
enum print_op {
    LPAR, TREE, COMMA, VALUE, RPAR
};
struct print_frame {
    enum print_op op;
    struct node *node;
    struct print_frame *next;
};
```

栈也是一个指向帧的指针，但我还会放入一个 `jmp_buf` 来处理分配错误。这是一个缓冲区，我们可以用它来存储程序的状态，实际上就是存储其寄存器。如果我们调用 `setjmp()` 函数，就会存储寄存器。如果我们稍后调用 `longjmp()`，就会恢复它们。恢复意味着我们重置栈指针和指令指针，因此程序会回到调用 `setjmp()` 时在栈上的位置，并且指令指针会从 `setjmp()` 调用之后立即开始执行。`setjmp()` 在存储寄存器时与在通过 `longjmp()` 返回时之间的唯一区别是：`setjmp()` 第一次返回零，而第二次返回我们传递给 `longjmp()` 的值。

`setjmp()/longjmp()` 函数是抛出和捕获异常的原始版本。我们可以返回到栈上的任意位置，并恢复程序的寄存器，但不会检查该状态是否有效。你可以使用寄存器调用 `longjmp()`，将你移动到一个早已不存在的栈帧。该机制不会清理资源，如果你在跳转过程中丢失了指向堆分配内存的指针，那么这些内存就丢失了。使用此机制时，你需要小心地释放资源，就像在函数正常返回时必须做的那样。这非常不安全，但对我们这里的目的来说已经足够了。我们有一种方法可以从嵌套的函数调用（这些调用会向栈中压入数据）返回到我们的打印函数。

因此，我们像这样定义一个栈：

```
struct print_stack {
    struct print_frame *frames;
    jmp_buf env;
};
```

并将 `push` 实现为：

```
void print_push(struct print_stack *stack,
                enum print_op op, struct node *node)
{
    struct print_frame *frame = malloc(sizeof *frame);
    if (!frame) longjmp(stack->env, 1); // 退出！
    *frame = (struct print_frame){
        .op = op, .node = node, .next = stack->frames
    };
    stack->frames = frame;
}
```

分配失败会导致 `longjmp()`，我们将在主函数中捕获它。`longjmp()` 的第二个参数（此处为 `1`）是 `setjmp()` 在恢复状态后返回的值。只要它不为零，我们就可以识别出我们已经从 `longjmp()` 返回。我们不会实现 `pop()` 操作，因为我们将在打印函数中直接处理弹出操作。

以下两个函数压入处理一个节点所需执行的操作，并执行一个从栈中弹出的操作：

```
stree *find_loc(stree *t, int val)
{
    while (*t && (*t)->value != val) {
        if (val < (*t)->value) {
            t = &(*t)->left;
        } else {
            t = &(*t)->right;
        }
    }
    return t;
}
```

类似地，使用相同过程转换得到的 `rightmost()` 的循环版本如下所示：

```
stree *rightmost(stree *t)
{
    while ((*t)->right)
        t = &(*t)->right;
    return t;
}
```

打印函数初始化栈并存储寄存器状态。然后，它调度第一个节点，并迭代地获取栈顶，从中取出操作和节点，在释放栈顶帧之后处理该操作。

```
void schedule_print(struct print_stack *stack,
struct node *node)
{
print_push(stack, RPAR, 0);
if (node->right) print_push(stack, TREE, node->right);
print_push(stack, COMMA, 0);
print_push(stack, VALUE, node);
print_push(stack, COMMA, 0);
if (node->left) print_push(stack, TREE, node->left);
print_push(stack, LPAR, 0);
}
void handle_print_op(enum print_op op, struct node *node,
struct print_stack *stack)
{
switch (op) {
case LPAR: putchar('('); break;
case RPAR: putchar(')'); break;
case COMMA: putchar(','); break;
case VALUE: printf("%d", node->value); break;
case TREE: schedule_print(stack, node); break;
}
}
```

```
void print_stree(stree *t)
{
if (!*t) return;
enum print_op op;
struct node *n = 0;
struct print_stack stack = { .frames = 0 };
if (setjmp(stack.env) != 0) goto error;
schedule_print(&stack, *t);
while (stack.frames) {
struct print_frame *top = stack.frames;
op = top->op; n = top->node;
stack.frames = top->next;
free(top);
handle_print_op(op, n, &stack);
}
return;
error:
while (stack.frames) {
struct print_frame *top = stack.frames;
stack.frames = top->next;
free(top);
}
}
```

如果遇到分配错误，`push` 函数会调用 `longjmp()`，这将导致我们从 `setjmp()` 第二次返回，但此时返回值非零。如果发生这种情况，我们 `goto` 到 `error` 标签并释放栈。在 `while` 循环中，我们必须在调用 `handle_print_op()` 之前释放 `top`。我们可能不会从 `handle_print_op` 返回——`longjmp()` 错误处理会直接将我们送到 `setjmp()`——因此我们必须让函数处于一种状态，使得 `error` 中的代码能够清理所有资源。如果我们在处理操作之前释放了 `top`，那么所有栈帧都还在栈上，错误处理代码会释放它们。

在这里，我们可以处理错误，但无法撤销将树的部分内容写入输出然后退出所造成的损害。我们打印的内容无法撤销。当我们使用显式栈时，可能会遇到需要恢复的分配错误（除非我们像 `free_nodes()` 那样放弃并中止）。在程序运行时，有很多情况需要为栈、队列等动态分配内存，但对于释放内存或无法撤销的操作，我们应该尽量避免分配。这并非总是可行，但对于遍历树来说，有一些技巧。

如果你想遍历一棵树，又不想在遍历过程中分配新内存，你有几种选择。无论我们考虑的是树还是其他对象，你始终拥有的一个通用选项是在数据结构中预留一块内存作为栈。在 `struct node` 中添加一个指针，如果需要，你可以将它们链接成一个栈。压栈和出栈的操作与之前相同，但栈指针嵌入在 `struct` 中。

```
struct node {
int value;
struct node *left;
struct node *right;
struct node *stack;
};
stree node(int value, stree left, stree right)
{
stree t = malloc(sizeof *t);
if (t) *t = (struct node){
.value = value,
.left = left, .right = right,
.stack = 0
};
return t;
}
void push_node(struct node **stack,
struct node *node)
{
if (node) {
node->stack = *stack;
*stack = node;
}
}
struct node *pop_node(struct node **stack)
{
struct node *top = *stack;
*stack = top->stack;
top->stack = 0;
return top;
}
```

然后你可以用以下代码释放节点：

```
void free_nodes(struct node *n)
{
struct node *stack = 0;
push_node(&stack, n);
while (stack) {
n = pop_node(&stack);
push_node(&stack, n->left);
push_node(&stack, n->right);
free(n);
}
}
```

然而，对于更复杂的递归，节点必须保存该算法所需的所有信息，因此结构可能会变得复杂到我们无法接受的程度。

## Morris 遍历

许多算法可以在不使用隐式或显式栈的情况下遍历树，我们将在本节中看到一种。这种算法，`Morris 遍历`，不需要我们向节点添加任何额外数据。相反，它采用一种巧妙的方式，在遍历过程中修改树以模拟递归，然后在模拟遍历返回时将其恢复到初始状态。

该算法模拟中序遍历，即先访问节点左子树中的所有节点，然后处理该节点，最后访问节点右子树中的所有节点。或者用 C 语言来说，它模拟了以下函数：

```
void inorder(struct node *n)
{
if (!n) return;
inorder(n->left);
printf("%d\n", n->value);
inorder(n->right);
}
```

Morris 遍历算法与所谓的`线索树`（也由 Morris 发明）密切相关。这些是搜索树，具有一个额外的属性。如果一棵树没有左子树或右子树，则该子树会被替换为指向树中下一个最小（左）或下一个最大（右）节点的指针。图 12-5 显示了一个示例，其中我只绘制了右子树的线索指针，因为这是我们实现遍历时唯一需要的。该树包含值 1、3、4、5、6、7 和 8。节点 1 是叶子节点，因此它没有左子树和右子树，但它有一个指向树中下一个值 3 的指针。同样，节点 4 没有子树，因此它有一个指向值为 5 的节点的指针。节点 5 有左子树，但没有右子树，因此它的（右）线索指针指向下一个值 6，依此类推。节点 8 没有右子树，但也没有值更大的节点，因此它的线索右指针为 `NULL`。

![图 12-5](img/500158_1_En_12_Fig5_HTML.png)

一棵（右）线索树

想象一下，我们需要对这样一棵树进行中序遍历。我们可以沿着左指针递归，只要还有左指针，在示例中这将把我们带到节点 1。在这里，我们无法继续向左，因此我们访问节点 1（我们已经平凡地访问了它的所有左子节点）。现在我们向右递归，即沿着它的右指针。节点 1 没有右子节点，但我们有一个“线索”指针，其作用类似于右子节点，因此从 1 向右对应于从递归返回到节点 3。当我们进入节点 3 时，我们必须向右递归，除非我们能识别出我们已经到过那里，因此，现在让我们假设我们标记了节点，以便能够判断我们已经到过节点 3 一次。如果我们能看到这一点，我们就知道我们是从左递归返回的，因此我们访问节点 3 并向右递归。在节点 5（一个我们之前没见过的节点），我们向左递归，到达节点 4，在那里我们无法继续向左。我们访问节点 4 并向右。这将我们带回节点 5，在那里我们意识到之前已经来过，因此这次我们向右而不是向左，这将我们带到节点 6。识别出之前来过这里，我们向右而不是向左，到达节点 8，并从这里开始递归。我们没来过这里，因此我们向左，到达节点 7。我们无法继续向左，因此我们向右，回到节点 8。由于我们之前已经到过节点 8 一次，我们访问该节点，然后向右。这次，没有右子节点，无论是线索的还是其他的，因此遍历结束。

# 线索二叉树的 Morris 遍历

如果我们有一棵线索树，“递归”的工作方式如下：如果我们遇到一个之前没见过的节点，我们就向左。如果我们遇到一个之前见过的节点，我们就访问它并向右。每当向右的步骤是沿着线索指针而不是真正的子树时，就发生了从递归的“返回”。

我们如何获取线索指针，以及如何识别出我们正在访问一个之前已经见过的节点？请注意，如果你有一个节点`n`，而另一个节点`m`有一个指向它的线索指针，那么`n`是树中`m`之后的下一个值。这意味着`m`是`n`的左子树中最右侧的节点。因此，我们可以通过`rightmost()`函数从`n`到达`m`。一旦到达那里，我们当然可以在其右子树中写入一个指向`n`的指针。所以，当我们第一次进入一个节点时，我们可以向下遍历并找到应该插入线索指针的节点。我们如何识别出之前已经访问过一个节点呢？如果我们在左子树中搜索最右侧的节点，并且遇到了节点本身，那么说明我们在第一次访问该节点时已经插入了线索！因此，同样的最右侧搜索会告诉我们，我们是第一次还是第二次看到某个节点。

我们可以修改`rightmost()`函数，得到一个`rightmost_to()`函数，该函数在递归过程中如果遇到指定节点就会提前停止。如果没有这个停止条件，我们就会无限递归下去，因为当我们让右子树指向一个祖先节点时，沿着右子树遍历会形成一个循环。这样的函数可以写成如下形式：

```c
stree *rightmost_to(stree *t, struct node *n)
{
if ((*t)->right == 0 || (*t)->right == n) {
return t;
} else {
return rightmost_to(&(*t)->right, n);
}
}
#define rightmost(t) rightmost_to(t, 0)
```

定义`rightmost()`宏是为了在删除操作中可以直接使用`rightmost()`，而无需传入那个奇怪的额外参数。

一个使用右线索指针的中序遍历现在看起来像这样：

```c
void morris(stree *t)
{
struct node *curr = *t;
while (curr) {
if (!curr->left) {
// 访问
printf("%d\n", curr->value);
curr = curr->right;
} else {
stree rm = *rightmost_to(&curr->left, curr);
assert(rm->right == 0 || rm->right == curr);
if (rm->right == 0) {
rm->right = curr;
curr = curr->left;
} else {
// 访问
printf("%d\n", curr->value);
rm->right = 0;
curr = curr->right;
}
}
}
}
```

如果没有左子树，就访问当前节点并向右移动。否则，判断能否在左子树的最右侧节点中找到自己。如果找不到，就将最右侧节点的右子树更新为指向当前节点，然后向左递归。如果找到了，就将最右侧节点的右子树恢复为`NULL`，访问当前节点，然后向右移动。

运行时间与树的大小成正比。对于每个（拥有左子树的）节点，你会在其左子树中搜索两次最右侧节点，但这些搜索中遍历的节点在不同节点之间不会重叠，因此每个节点在这种搜索中最多被访问两次。

在这里，你无法完全实现`print_stree()`中的递归效果，尽管你以相同的顺序访问节点。输出左括号、逗号和节点值很简单，但是当你通过右指针从递归中返回时，你会一次性向上跳过多个递归调用，而你无法知道跳过了多少层。你可以为节点添加深度信息来模拟`print_stree()`的行为，但我这里就不费事了。按顺序遍历节点对于大多数应用来说已经足够，我们很少需要知道确切的树结构。

## 无需递归和内存分配释放节点

为了释放节点，我们可以对 Morris 遍历稍作简化。既然我们无论如何都要删除整棵树，我们可以修改它（并且遍历过程中无需担心恢复树结构）。因此，当我们处理一个带有左子树的节点时，我们像之前一样在其最右侧子树中存储一个指向该节点的指针。我们不需要检查最右侧节点是否就是节点本身，因为它永远不会是。之所以永远不会是，是因为在我们向左递归之前，我们会移除左子树。由于我们要删除树，我们可以修改它，这防止了我们尝试第二次向左递归。

```c
void free_nodes(struct node *n)
{
struct node *curr = n;
while (curr) {
if (!curr->left) {
struct node *right = curr->right;
free(curr);
curr = right;
} else {
// 添加指向最右侧节点的指针，以便能够返回
(*rightmost(&curr->left))->right = curr;
// 向左递归，但确保我们永远不会再次向左移动
struct node *left = curr->left; curr->left = 0;
curr = left;
}
}
}
```

这简化了算法，并且我们为每个节点节省了一次最右侧搜索。而且我们在不占用任何额外内存的情况下释放了树，因此，如果我们使用了显式栈，释放操作不会因为栈溢出、递归深度过大或内存分配错误而失败。

## 添加父指针

在节点中嵌入栈以及使用 Morris 遍历法都存在一个问题：我们一次最多只能运行一次遍历——因为我们在树中使用了共享内存。使用 Morris 遍历时，我们还必须在树恢复到一致状态之前完成遍历（对于嵌入栈的方式，这不是问题，因为我们在新遍历中会覆盖栈）。这些策略（以及许多依赖修改树来进行遍历的相关策略）都无法实现并发。

如果我们愿意为每个节点添加一个指向其父节点的指针（根节点的父指针为`NULL`），那么我们就可以在不修改树且不动态分配内存的情况下遍历它。当然，这确实意味着要扩展节点`struct`，但对于许多平衡树的策略来说，`parent`指针无论如何都是必需的，或者至少能让代码运行得更快，所以这个代价并不高。

向`struct`添加指针非常简单：

```c
typedef struct node *stree;
struct node {
int value;
struct node *parent;
struct node *left;
struct node *right;
};
int allocated;
stree node(int value, stree parent,
stree left, stree right)
{
stree t = malloc(sizeof *t);
if (t) *t = (struct node){
.value = value, .parent = parent,
.left = left, .right = right
};
return t;
}
#define leaf(V,P) node(V, P, 0, 0)
```

但随后我们还需要将其添加到修改树的操作中。这意味着`find_loc()`必须设置父指针。我们可以在递归/循环过程中跟踪该指针，如果我们有一个通过引用传递的父指针参数，我们可以通过这种方式返回它：

```c
stree *find_loc(stree *t, int val, stree *p)
{
while (*t && (*t)->value != val) {
*p = *t;
if (val < (*t)->value) t = &(*t)->left;
else                   t = &(*t)->right;
}
return t;
}
bool contains(stree *t, int val)
{
stree parent = 0;
return !! *find_loc(t, val, &parent);
}
bool insert(stree *t, int val)
{
stree parent = 0;
stree *target = find_loc(t, val, &parent);
if (*target) return true; // 已存在
else return !!(*target = leaf(val, parent));
}
```

我们对`rightmost()`也做同样的处理，不过我们不会为`p`设置初始值，因为我们并不总是从根节点调用`rightmost()`。

```c
stree *rightmost(stree *t, stree *p)
{
while ((*t)->right) {
*p = *t;
t = &(*t)->right;
}
return t;
}
```

在删除时，我们通过第一次调用`find_loc()`获取父节点，但如果处于第二种情况，即待删除节点同时拥有左右子树，我们会从该节点（作为父节点）开始查找最右节点（毕竟，它是其左子节点的父节点）。


```
void delete(stree *t, int val)
{
stree parent = 0;
stree *loc = find_loc(t, val, &parent);
if (*loc) {
stree t = *loc;
if (!(t->left && t->right)) {
*loc = t->left ? t->left : t->right;
// 如果存在子树，更新其父指针
if (*loc) (*loc)->parent = parent;
free(t);
} else {
parent = t; // t 是 t->left 的父节点
stree *rm_ref = rightmost(&t->left, &parent);
stree rm = *rm_ref;
t->value = rm->value;
*rm_ref = rm->left;
// 如果存在子树，更新其父指针
if (*rm_ref) (*rm_ref)->parent = parent;
free(rm);
}
}
}
```

你可以通过为空树设置一个哑节点来避免在设置 `parent` 指针之前检查子节点是否为空。你可以让所有空树共享同一个哑节点，因为你永远不需要获取空树的父节点。你只需要将对空树的 `NULL` 检查替换为对树是否指向该哑节点的检查即可。

有了父指针，我们就可以遍历树了——这次我们可以实现一个合适的“递归”，在其中添加右括号来打印树结构。我们可以跟踪移动的方向，是向下还是向上，并通过比较父节点的左子节点与当前节点本身，来判断我们是从左子树还是右子树返回，从而决定下一步是向右移动还是继续向上返回。

```
#define left_child(t) \
((t)->parent && (t)->parent->left == (t))
void parent_traverse(stree t)
{
enum { DOWN, UP } state = DOWN;
while (t) {
switch (state) {
case DOWN:
// 尽可能向左递归...
while (t->left) { putchar('('); t = t->left; }
// 输出找到的叶子节点
printf("(,%d,", t->value); // 访问
// 然后如果可以，向右移动；否则向上移动。
if (t->right) { t = t->right; }
else          { putchar(')'); state = UP; }
break;
case UP:
if (!t->parent) return; // 回到根节点；遍历完成
if (left_child(t)) {
// 从左子节点返回，输出父节点
t = t->parent;
printf(",%d,", t->value); // 访问
// 然后如果可以，向右移动；否则继续向上移动
// （t 已经是父节点）
if (t->right) { t = t->right; state = DOWN; }
else          { putchar(')'); }
} else {
// 从右子节点返回，只需向上移动
putchar(')'); t = t->parent;
}
break;
}
}
}
```

使用相同类型的遍历来释放节点非常简单。在虚拟递归中从节点返回时执行此操作：

```
void parent_free(stree t)
{
struct node *p;
enum { DOWN, UP } state = DOWN;
while (t) {
switch (state) {
case DOWN:
while (t->left) { t = t->left; }
if (t->right)   { t = t->right; }
else            { state = UP; }
break;
case UP:
if (!t->parent) { free(t); return; }
if (left_child(t)) {
p = t->parent; free(t); t = p;
if (t->right)
{ t = t->right; state = DOWN; }
} else {
p = t->parent; free(t); t = p;
}
break;
}
}
}
```

关于遍历树（无论是否修改树）的算法还有很多，如果你想获得更多关于树和指针操作的经验，这是一个很好的起点。不过，对于本书而言，是时候进入下一个主题了。

脚注 1
