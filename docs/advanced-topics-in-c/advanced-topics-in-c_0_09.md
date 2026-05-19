# 第 9 章 二叉树简介

在本章中，我们将解释以下内容：

*   树与二叉树的区别
*   如何对二叉树执行前序、中序和后序遍历
*   如何在计算机程序中表示二叉树
*   如何根据给定数据构建二叉树
*   什么是二叉搜索树以及如何构建一棵二叉搜索树
*   如何编写程序对一段文字中的单词进行词频统计
*   如何使用数组作为二叉树的表示
*   如何编写一些递归函数来获取二叉树的信息
*   如何从二叉搜索树中删除一个节点

9.1 树

一棵*树*是一个有限的节点集合，满足以下条件：

*   (a)   存在一个特别指定的节点，称为树的*根*。
*   (b)   其余节点被划分为 *m* ≥ 0 个不相交的集合 T[1]、T[2]、…、T[m]，并且这些集合中的每一个本身都是一棵树。

树 T[1]、T[2]、…、T[m] 被称为根的*子树*。我们使用递归定义，因为递归是树结构的内在特征。图 9-1 展示了一棵树。按照惯例，根绘制在顶部，树向下生长。

![9781430264002_Fig09-01.jpg](img/9781430264002_Fig09-01.jpg)

图 9-1. 一棵树

根是 `A`。有三棵子树，分别以 `B`、`C` 和 `D` 为根。以 `B` 为根的树有两棵子树，以 `C` 为根的树没有子树，以 `D` 为根的树有一棵子树。树中的每个节点都是一棵子树的根。

节点的*度*是指该节点拥有的子树数量。可以将其视为从该节点出发的线条数量。例如，度(`A`) = 3，度(`C`) = 0，度(`D`) = 1，度(`G`) = 3。

我们使用术语*父节点*、*子节点*和*兄弟节点*来指代树中的节点。例如，父节点 `A` 有三个子节点，分别是 `B`、`C` 和 `D`；父节点 `B` 有两个子节点，分别是 `E` 和 `F`；父节点 `D` 有一个子节点 `G`，而 `G` 又有三个子节点：`H`、`I` 和 `J`。请注意，一个节点可能是一个节点的子节点，同时又是另一个节点的父节点。

兄弟节点是指具有相同父节点的子节点。例如，`B`、`C` 和 `D` 是兄弟节点；`E` 和 `F` 是兄弟节点；`H`、`I` 和 `J` 是兄弟节点。

在一棵树中，一个节点可以有多个子节点，但除了根节点之外，只能有一个父节点。根节点没有父节点。换句话说，非根节点恰好有一条*指向*它的连线。

*终端*节点（也称为*叶子*）是度为 0 的节点。*分支*节点是非终端节点。在图 9-1 中，`C`、`E`、`F`、`H`、`I` 和 `J` 是叶子节点，而 `A`、`B`、`D` 和 `G` 是分支节点。

树的*矩*是指树中节点的数量。图 9-1 中的树的矩为 10。

树的*权*是指树中叶子节点的数量。图 9-1 中的树的权为 6。

节点的*层级*（或*深度*）是指从根节点到该节点路径上必须经过的分支数量。根节点的层级为 0。

在图 9-1 的树中，`B`、`C` 和 `D` 位于层级 1；`E`、`F` 和 `G` 位于层级 2；`H`、`I` 和 `J` 位于层级 3。节点的层级是衡量该节点在树中深度的指标。

树的*高度*是指树中的层级数量。图 9-1 中的树的高度为 4。请注意，树的高度比其最高层级大 1。

如果子树 T[1]、T[2]、…、T[m] 的相对顺序很重要，则该树是*有序*树。如果顺序不重要，则该树是*定向*树。

*森林*是零个或多个不相交树的集合，如图 9-2 所示。

![9781430264002_Fig09-02.jpg](img/9781430264002_Fig09-02.jpg)

图 9-2. 一个由三棵不相交树组成的森林

虽然一般树有一定的研究价值，但迄今为止最重要的一种树是二叉树。

9.2 二叉树

*二叉树*是非线性数据结构的一个经典例子——将其与线性列表（我们可以识别第一个元素、下一个元素和最后一个元素）进行比较。二叉树是更通用的*树*数据结构的一个特例，但它是最有用、应用最广泛的一种树。二叉树最好使用以下递归定义来定义：

*一棵二叉树*

*   (a)   是空的

*或者*

*   (b)   由一个根节点和两棵子树（左子树和右子树）组成，每棵子树本身也是一棵二叉树



该定义的一个结果是，一个节点总是拥有两个子树，其中任何一个都可能为空。另一个结果是，如果一个节点有*一个*非空子树，那么区分该子树是在左侧还是右侧就很重要。示例如下：

![9781430264002_unFig09-01.jpg](img/9781430264002_unFig09-01.jpg)

第一个示例的右子树为空，而第二个示例的左子树为空。然而，作为*树*，它们是相同的。

以下是二叉树的示例。

这是一棵只有一个节点（即根节点）的二叉树：

![9781430264002_unFig09-02.jpg](img/9781430264002_unFig09-02.jpg)

以下是具有两个节点的二叉树：

![9781430264002_unFig09-03.jpg](img/9781430264002_unFig09-03.jpg)

以下是具有三个节点的二叉树：

![9781430264002_unFig09-04.jpg](img/9781430264002_unFig09-04.jpg)

以下是所有左子树为空和所有右子树为空的二叉树：

![9781430264002_unFig09-05.jpg](img/9781430264002_unFig09-05.jpg)

这是一棵二叉树，其中除叶子节点外，每个节点恰好有两个子树；这被称为*完全*二叉树：

![9781430264002_unFig09-06.jpg](img/9781430264002_unFig09-06.jpg)

这是一棵普通的二叉树：

![9781430264002_unFig09-07.jpg](img/9781430264002_unFig09-07.jpg)

9.3 遍历二叉树

在许多应用中，我们希望以某种系统的方式访问二叉树的节点。目前，我们可以将“访问”理解为简单地打印节点中的信息。对于一棵有 *n* 个节点的树，假设每个节点只访问一次，则有 *n*! 种访问方式。

例如，对于一棵包含三个节点 A、B 和 C 的树，我们可以按以下任意顺序访问它们：ABC、ACB、BCA、BAC、CAB 和 CBA。并非所有这些顺序都有用。我们将定义三种有用的顺序：前序、中序和后序。

这是***前序遍历***：

1.  访问根节点。
2.  以前序遍历方式遍历左子树。
3.  以前序遍历方式遍历右子树。

请注意，该遍历是递归定义的。在第 2 步和第 3 步中，我们必须重新应用前序遍历的定义，即“访问根节点，依此类推”。

对下图进行*前序遍历*：

![9781430264002_unFig09-08.jpg](img/9781430264002_unFig09-08.jpg)

结果为 `A B C`。

对下图进行*前序遍历*：

![9781430264002_unFig09-09.jpg](img/9781430264002_unFig09-09.jpg)

结果为 C E F H B G A N J K。

这是***中序遍历***：

1.  以中序遍历方式遍历左子树。
2.  访问根节点。
3.  以中序遍历方式遍历右子树。

这里我们先遍历左子树，然后访问根节点，最后遍历右子树。

对下图进行*中序遍历*：

![9781430264002_unFig09-10.jpg](img/9781430264002_unFig09-10.jpg)

结果为 `B A C`。

对下图进行*中序遍历*：

![9781430264002_unFig09-11.jpg](img/9781430264002_unFig09-11.jpg)

结果为 F H E B C A G J N K。

这是***后序遍历***：

1.  以后序遍历方式遍历左子树。
2.  以后序遍历方式遍历右子树。
3.  访问根节点。

这里我们在*访问根节点之前*先遍历左子树和右子树。

对下图进行*后序遍历*：

![9781430264002_unFig09-12.jpg](img/9781430264002_unFig09-12.jpg)

结果为 B C A。

对下图进行*后序遍历*：

![9781430264002_unFig09-13.jpg](img/9781430264002_unFig09-13.jpg)

结果为 H F B E A J K N G C。

请注意，这些遍历的名称来源于我们访问根节点的位置相对于左右子树遍历的顺序。作为另一个例子，考虑一棵可以表示以下算术表达式的二叉树：

```
        (54 + 37) / (72 – 5 * 13)
```

这是对应的树：

![9781430264002_unFig09-14.jpg](img/9781430264002_unFig09-14.jpg)

树的叶子节点包含操作数，分支节点包含运算符。对于包含运算符的节点，左子树表示第一个操作数，右子树表示第二个操作数。

前序遍历结果为：`/ + 54 37 – 72 * 5 13`

中序遍历结果为：`54 + 37 / 72 – 5 * 13`

后序遍历结果为：`54 37 + 72 5 13 * - /`



后序遍历可以结合栈来对表达式求值。算法如下：

```
        初始化一个栈 S，使其为空
        当未到达遍历终点时
           获取下一个元素 x
           如果 x 是操作数，将其压入 S
           如果 x 是运算符，从 S 中弹出其操作数，应用该运算符，并将结果压入 S

结束循环
        弹出 S；// 这就是表达式的值

```

考虑后序遍历序列：`54 37 + 72 5 13 * - /`。其求值过程如下：

1.  下一个元素是 54；将 54 压入 `S`；`S` 包含 `54`。
2.  下一个元素是 37；将 37 压入 `S`；`S` 包含 `54 37`（栈顶在右侧）。
3.  下一个元素是 +；从 `S` 中弹出 37 和 54；对 54 和 37 应用 +，得到 91；将 91 压入 `S`；`S` 包含 `91`。
4.  下一个元素是 72；将 72 压入 `S`；`S` 包含 `91 72`。
5.  接下来的元素是 5 和 13；将它们压入 `S`；`S` 包含 `91 72 5 13`。
6.  下一个元素是 *；从 `S` 中弹出 13 和 5；对 5 和 13 应用 *，得到 65；将 65 压入 `S`；`S` 包含 `91 72 65`。
7.  下一个元素是 –；从 `S` 中弹出 65 和 72；对 72 和 65 应用 –，得到 7；将 7 压入 `S`；`S` 包含 `91 7`。
8.  下一个元素是 /；从 `S` 中弹出 7 和 91；对 91 和 7 应用 /，得到 13；将 13 压入 `S`；`S` 包含 `13`。
9.  已到达遍历终点；弹出 `S`，得到 13——即表达式的结果。

请注意，当从栈中弹出操作数时，第一个弹出的是第二个操作数，第二个弹出的是第一个操作数。这对于加法和乘法没有影响，但对于减法和除法则很重要。

9.4 表示二叉树

二叉树中的每个节点至少包含三个字段：一个存储节点数据的字段、一个指向左子树的指针，以及一个指向右子树的指针。例如，假设每个节点要存储的数据是一个单词。我们首先定义一个包含三个字段的结构体，如下所示：

```
        typedef struct treenode {
           NodeData data;
           struct treenode *left, *right;
        } TreeNode, *TreeNodePtr;
```

为了保持灵活性，我们根据一个称为 `NodeData` 的通用数据类型来定义 `TreeNode`。任何想要使用 `TreeNode` 的程序都必须提供自己的 `NodeData` 定义。

例如，如果节点中的数据是整数，`NodeData` 可以这样定义：

```
        typedef  struct {
           int num;
        } NodeData;
```

如果数据是字符，也可以使用类似的定义。但我们并不局限于单字段数据。可以使用任意数量的字段。稍后，我们将编写一个程序来统计一段文字中单词的词频。每个节点将包含一个单词及其词频。对于该程序，我们将 `NodeData` 定义如下：

```
        typedef  struct {
           char word[MaxWordSize+1];
           int freq;
        } NodeData;
```

除了树的节点之外，我们还需要知道树的根节点。请记住，一旦知道了根节点，我们就可以通过左指针和右指针访问树中的所有节点。因此，二叉树完全由其根节点定义。我们定义一个包含单个字段 `root` 的 `BinaryTree` 结构体，如下所示：

```
        typedef struct {
           TreeNodePtr root;
        } BinaryTree;
```

9.5 构建二叉树

让我们编写一个函数来构建二叉树。假设我们要构建一个只包含单个节点的树：

![9781430264002_unFig09-15.jpg](img/9781430264002_unFig09-15.jpg)

数据将以 `A @ @` 的形式提供。

每个 `@` 表示一个空指针的位置。要构建下面的树，我们将以 `A B @ @ C @ @` 的形式提供数据：

![9781430264002_unFig09-16.jpg](img/9781430264002_unFig09-16.jpg)

每个节点之后紧跟着它的左子树，然后是它的右子树。

相比之下，要构建下面的树，我们将以 `A B @ C @ @ @` 的形式提供数据：

![9781430264002_unFig09-17.jpg](img/9781430264002_unFig09-17.jpg)

`C` 后面的两个 `@` 表示它的左子树和右子树（均为空），最后一个 `@` 表示 `A` 的右子树（为空）。而要构建下面的树，我们以 `C E F @ H @ @ B @ @ G A @ @ N J @ @ K @ @` 的形式提供数据：

![9781430264002_unFig09-18.jpg](img/9781430264002_unFig09-18.jpg)

给定这种格式的数据，以下函数将构建树并返回指向其根节点的指针。它从 `in` 指定的文件中读取数据。`MaxWordSize` 是一个 `#defined` 常量。

```
        TreeNodePtr buildTree(FILE * in) {
           char str[MaxWordSize+1];
           fscanf(in, "%s", str);
           if (strcmp(str, "@") == 0) return NULL;
           TreeNodePtr p = (TreeNodePtr) malloc(sizeof(TreeNode));
           strcpy(p -> data.word, str);
           p -> left = buildTree(in);
           p -> right = buildTree(in);
           return p;
        } //end buildTree
```

该函数使用了以下 `NodeData` 的定义：

```
        typedef struct {
           char word[MaxWordSize+1];
        } NodeData;
```

假设树的数据存储在文件 `btree.in` 中。我们可以使用以下代码创建一个二叉树 `bt`：

```
        FILE * in = fopen("btree.in", "r");
        BinaryTree bt;
        bt.root = buildTree(in);
```

构建树之后，我们应该检查它是否构建正确。一种方法是执行遍历。假设我们要按前序打印 `bt` 的节点。我们可以编写如下函数：

```
        void preOrder(TreeNodePtr node) {
           void visit(TreeNodePtr);
           if (node != NULL) {
              visit(node);
              preOrder(node -> left);
              preOrder(node -> right);
           }
        } //end preOrder
```

其中 `visit` 可以编写为：

```
        void visit(TreeNodePtr node) {
           printf("%s ", node -> data.word);
        } //end visit
```

我们可以为中序和后序编写类似的函数。程序 P9.1 从文件中读取数据，构建一棵二叉树，并打印该树的前序、中序和后序遍历结果。

***程序 P9.1***

```
        #include <stdio.h>
        #include <string.h>
        #include <stdlib.h>

#define MaxWordSize 20

typedef struct {
           char word[MaxWordSize+1];
        } NodeData;

typedef struct treeNode {
           NodeData data;
           struct treeNode *left, *right;
        } TreeNode, *TreeNodePtr;

typedef struct {
           TreeNodePtr root;
        } BinaryTree;

int main() {
           TreeNodePtr buildTree(FILE *);
           void preOrder(TreeNodePtr);
           void inOrder(TreeNodePtr);
           void postOrder(TreeNodePtr);

FILE * in = fopen("btree.in", "r");
           BinaryTree bt;
           bt.root = buildTree(in);
           printf("\n 前序遍历结果为: ");
           preOrder(bt.root);
           printf("\n\n 中序遍历结果为: ");
           inOrder(bt.root);
           printf("\n\n 后序遍历结果为: ");
           postOrder(bt.root);
           printf("\n\n");
           fclose(in);
        } // end main

TreeNodePtr buildTree(FILE * in) {
           char str[MaxWordSize+1];
           fscanf(in, "%s", str);
           if (strcmp(str, "@") == 0) return NULL;
           TreeNodePtr p = (TreeNodePtr) malloc(sizeof(TreeNode));
           strcpy(p -> data.word, str);
           p -> left = buildTree(in);
           p -> right = buildTree(in);
           return p;
        } //end buildTree

void visit(TreeNodePtr node) {
           printf("%s ", node -> data.word);
        } //end visit

void preOrder(TreeNodePtr node) {
           void visit(TreeNodePtr);
           if (node != NULL) {
              visit(node);
              preOrder(node -> left);
              preOrder(node -> right);
           }
        } //end preOrder
```


```c
void inOrder(TreeNodePtr node) {
           void visit(TreeNodePtr);
           if (node != NULL) {
              inOrder(node -> left);
              visit(node);
              inOrder(node -> right);
           }
        } //end inOrder

void postOrder(TreeNodePtr node) {
           void visit(TreeNodePtr);
           if (node != NULL) {
              postOrder(node -> left);
              postOrder(node -> right);
              visit(node);
           }
        } //end postOrder
```

如果 `btree.in` 包含 `C E F @ H @ @ B @ @ G A @ @ N J @ @ K @ @`，那么程序将构建如下树：

![9781430264002_unFig09-19.jpg](img/9781430264002_unFig09-19.jpg)

并打印输出：

```
   前序遍历结果为：C E F H B G A N J K
   中序遍历结果为：F H E B C A G J N K
   后序遍历结果为：H F B E A J K N G C
```

`buildTree` 方法并不局限于单个字符数据；任何字符串（不包含空白字符，因为我们使用 `%s` 读取数据）都可以使用。

例如，如果 `btree.in` 包含

```
           hat din bun @ @ fan @ @ rum kit @ @ win @ @
```

那么程序 P9.1 将打印：

```
   前序遍历结果为：hat din bun fan rum kit win
   中序遍历结果为：bun din fan hat kit rum win
   后序遍历结果为：bun fan din kit win rum hat
```

作为练习，请画出这棵树并验证这些结果是否正确。

顺便提一下，二叉树的中序遍历和前序遍历可以唯一地确定这棵树。中序遍历和后序遍历也是如此。然而，前序遍历和后序遍历并不能唯一地确定一棵树。换句话说，可能存在两棵*不同*的树 A 和 B，使得 A 的前序遍历和后序遍历分别与 B 的前序遍历和后序遍历相同。作为练习，请给出这样一个树的例子。

**9.6 二叉搜索树**

考虑用图 9-3 中所示的三个字母单词构建的一棵可能的二叉树。

![9781430264002_Fig09-03.jpg](img/9781430264002_Fig09-03.jpg)

图 9-3. 包含一些三个字母单词的二叉搜索树

这是一种特殊的二叉树。它具有这样的性质：对于*任意*节点，其左子树中的单词“小于”该节点处的单词，而其右子树中的单词“大于”该节点处的单词。（这里，“小于”和“大于”指的是字母顺序。）

这样的树被称为*二叉搜索树*（BST）。它有助于使用类似于对数组进行二分查找的方法来搜索给定的键。

考虑搜索 `ria`。从根节点开始，将 `ria` 与 `ode` 比较。由于 `ria`（按字母顺序）大于 `ode`，我们可以得出结论：如果它在这棵树中，那么它一定在右子树中。之所以如此，是因为左子树中的所有节点都小于 `ode`。

沿着 `ode` 的右子树，接下来我们将 `ria` 与 `tee` 比较。由于 `ria` 小于 `tee`，我们沿着 `tee` 的左子树查找。然后我们将 `ria` 与 `ria` 比较，搜索成功结束。

但是，如果我们正在搜索 `fun` 呢？

1.  `fun` 小于 `ode`，所以我们向左走。
2.  `fun` 小于 `lea`，所以我们再次向左走。
3.  `fun` 大于 `era`，所以我们必须向右走。

但由于 `era` 的右子树为空，我们可以得出结论：`fun` 不在树中。如果需要将 `fun` 添加到树中，请注意我们也找到了它必须被添加的位置。它必须作为 `era` 的右子树添加，如图 9-4 所示。

![9781430264002_Fig09-04.jpg](img/9781430264002_Fig09-04.jpg)

图 9-4. 添加 fun 后的 BST

因此，二叉搜索树不仅便于搜索，而且如果未找到某个项，也可以轻松地将其插入。它结合了二分查找的速度优势和链表的易于插入特性。

图 9-3 中绘制的树是针对给定的七个单词的最优二叉搜索树。这意味着，对于这些单词而言，它是可能的最佳树，因为无法用这些单词构建出更浅的二叉树。它查找一个键所需的比较次数与对包含这些单词的线性数组进行二分查找的次数相同。

但这并不是这些单词唯一可能的搜索树。假设单词是一个一个输入的，并且每输入一个单词，就将其添加到树中，同时保持树仍然是二叉搜索树。最终构建的树将取决于单词输入的顺序。例如，假设单词按以下顺序输入：

```
           mac  tee  ode  era  ria  lea  vim
```

最初树是空的。当 `mac` 输入时，它成为树的根节点。

*   接下来输入 `tee`，与 `mac` 比较。由于 `tee` 更大，它被插入为 `mac` 的右子树。
*   接下来输入 `ode`，它大于 `mac`，所以我们向右走；`ode` 小于 `tee`，所以它被插入为 `tee` 的左子树。
*   接下来是 `era`，它小于 `mac`，所以它被插入为 `mac` 的左子树。

到目前为止构建的树如图 9-5 所示。

![9781430264002_Fig09-05.jpg](img/9781430264002_Fig09-05.jpg)

图 9-5. 添加 mac, tee, ode, era 后的 BST

*   接下来是 `ria`，它大于 `mac`，所以我们向右走；它小于 `tee`，所以我们向左走；它大于 `ode`，所以它被插入为 `ode` 的右子树。

按照此过程，`lea` 被插入为 `era` 的右子树，`vim` 被插入为 `tee` 的右子树，得到如图 9-6 所示的最终树。

![9781430264002_Fig09-06.jpg](img/9781430264002_Fig09-06.jpg)

图 9-6. 添加所有七个单词后的 BST

请注意，得到的树与最优搜索树截然不同。查找给定单词所需的比较次数也发生了变化。例如，`ria` 现在需要四次比较；之前需要三次，而 `lea` 现在需要三次，之前只需要两次。但这并非全是坏消息；`era` 现在需要两次比较，而之前需要三次。

可以证明，如果单词以随机顺序输入，那么对于一棵有 *n* 个节点的树，查找给定单词的平均时间大约是最优搜索树平均时间的 1.4 倍，即 1.4log[2] *n*。

但最坏情况呢？如果单词按字母顺序输入，那么构建的树将如图 9-7 所示。

![9781430264002_Fig09-07.jpg](img/9781430264002_Fig09-07.jpg)

图 9-7. 退化树

搜索这样一棵树就退化成了对链表的顺序查找。这种树被称为*退化*树。某些单词顺序会产生一些非常不平衡的树。作为练习，请画出以下单词顺序所得到的树：

*   vim  tee  ria  ode  mac  lea  era
*   era  vim  lea  tee  mac  ria  ode
*   vim  era  lea  tee  ria  mac  ode
*   lea  mac  vim  tee  era  ria  ode

**9.7 构建二叉搜索树**

我们现在编写一个函数，用于在二叉搜索树中查找或插入一个项。假设之前对 `TreeNode` 和 `BinaryTree` 的定义，我们编写函数 `findOrInsert`。该函数在树中搜索一个 `NodeData` 项 `d`。如果找到，则返回指向该节点的指针。如果未找到，则将该项插入到树中的适当位置，并且该函数返回指向新节点的指针。

```c
        TreeNodePtr findOrInsert(BinaryTree bt, NodeData d) {
        //搜索 d；如果找到，返回指向包含 d 的节点的指针
        //否则，插入一个包含 d 的节点，并返回指向新节点的指针
           TreeNodePtr newTreeNode(NodeData);
```


if (bt.root == NULL) return newTreeNode(d);
           TreeNodePtr curr = bt.root;
           int cmp;
           while ((cmp = strcmp(d.word, curr -> data.word)) != 0) {
              if (cmp < 0) { //尝试左子树
                 if (curr -> left == NULL) return curr -> left = newTreeNode(d);
                 curr = curr -> left;
              }
              else { //尝试右子树
                 if (curr -> right == NULL) return curr -> right = newTreeNode(d);
                 curr = curr -> right;
              }
           }
           //d 已在树中；返回指向该节点的指针
           return curr;
        } //结束 findOrInsert

创建新节点的任务委托给了 `newTreeNode`。

```
        TreeNodePtr newTreeNode(NodeData d) {
           TreeNodePtr p = (TreeNodePtr) malloc(sizeof(TreeNode));
           p -> data = d;
           p -> left = p -> right = NULL;
           return p;
        } //结束 newTreeNode
```

该函数为节点分配存储空间，将 `d` 存入 `data` 字段，并将左右指针设置为 `NULL`。它返回指向所创建节点的指针。

9.7.1 示例：词频统计

我们将通过编写一个程序来统计一段文字中单词的词频，以此说明目前所学的概念。我们将单词存储在一棵二叉搜索树中。对于每个输入的单词，在树中搜索该单词。如果未找到该单词，则将其添加到树中，并将其词频计数设置为 1。如果找到该单词，则将其词频计数增加 1。输入结束后，对树进行中序遍历即可按字母顺序输出单词。

首先，我们必须定义 `NodeData` 结构。该结构包含两个字段：单词及其词频。定义如下：

```
        typedef struct {
           char word[MaxWordSize+1];
           int freq;
        } NodeData;

```

在我们的程序中，我们将单词定义为任意连续的大写或小写字母序列。所有单词在处理前都会转换为小写。我们将编写一个名为 `getWord` 的函数来读取单词。

构建搜索树的算法要点如下：

```
        创建空树；将根节点设置为 NULL
        while (还有下一个单词) {
           获取单词
           在树中搜索单词；如果必要则插入，并将词频设置为 0
           词频加 1 // 对于旧单词或新插入的单词
        }
       打印单词和词频
```

现在我们编写程序 P9.2，用于统计文件 `wordFreq.in` 中单词的词频。该程序直接反映了上述算法。

***程序 P9.2***

```
        #include <stdio.h>
        #include <string.h>
        #include <stdlib.h>
        #include <ctype.h>
        #define MaxWordSize 20

typedef struct {
           char word[MaxWordSize+1];
           int freq;
        } NodeData;

typedef struct treeNode {
           NodeData data;
           struct treeNode *left, *right;
        } TreeNode, *TreeNodePtr;

typedef struct {
           TreeNodePtr root;
        } BinaryTree;

int main() {
           int getWord(FILE *, char[]);
           TreeNodePtr newTreeNode(NodeData);
           NodeData newNodeData(char [], int);
           TreeNodePtr findOrInsert(BinaryTree, NodeData);
           void inOrder(FILE *, TreeNodePtr);

char word[MaxWordSize+1];

FILE * in = fopen("wordFreq.in", "r");
           FILE * out = fopen("wordFreq.out", "w");

BinaryTree bst;
           bst.root = NULL;

while (getWord(in, word) != 0) {
              if (bst.root == NULL)
                 bst.root = newTreeNode(newNodeData(word, 1));
              else {
                 TreeNodePtr node = findOrInsert(bst, newNodeData(word, 0));
                 node -> data.freq++;
              }
           }

fprintf(out, "\n 单词        词频\n\n");
           inOrder(out, bst.root); fprintf(out, "\n\n");
           fclose(in);
           fclose(out);
        } // 结束 main

int getWord(FILE * in, char str[]) {
        // 将下一个单词（如果有）存入 str；单词被转换为小写
        // 如果找到单词则返回 1；否则返回 0
           char ch;
           int n = 0;
           // 跳过非字母字符
           while (!isalpha(ch = getc(in)) && ch != EOF) ; //空循环体
           if (ch == EOF) return 0;
           str[n++] = tolower(ch);
           while (isalpha(ch = getc(in)) && ch != EOF)
              if (n < MaxWordSize) str[n++] = tolower(ch);
           str[n] = '\0';
           return 1;
        } // 结束 getWord

TreeNodePtr findOrInsert(BinaryTree bt, NodeData d) {
        //搜索 d；如果找到，返回指向包含 d 的节点的指针
        //否则插入包含 d 的节点，并返回指向新节点的指针
           TreeNodePtr newTreeNode(NodeData);

if (bt.root == NULL) return newTreeNode(d);
           TreeNodePtr curr = bt.root;
           int cmp;
           while ((cmp = strcmp(d.word, curr -> data.word)) != 0) {
              if (cmp < 0) { //尝试左子树
                 if (curr -> left == NULL) return curr -> left = newTreeNode(d);
                 curr = curr -> left;
              }
              else { //尝试右子树
                 if (curr -> right == NULL) return curr -> right = newTreeNode(d);
                 curr = curr -> right;
              }
           }
           //d 已在树中；返回指向该节点的指针
           return curr;
        } //结束 findOrInsert

TreeNodePtr newTreeNode(NodeData d) {
           TreeNodePtr p = (TreeNodePtr) malloc(sizeof(TreeNode));
           p -> data = d;
           p -> left = p -> right = NULL;
           return p;
        } //结束 newTreeNode

void inOrder(FILE * out, TreeNodePtr node) {
           if (node!= NULL) {
              inOrder(out, node -> left);
              fprintf(out, "%-15s %2d\n", node -> data.word, node -> data.freq);
              inOrder(out, node -> right);
           }
        } //结束 inOrder

NodeData newNodeData(char str[], int n) {
           NodeData temp;
           strcpy(temp.word, str);
           temp.freq = n;
           return temp;
        } //结束 newNodeData
```

由于 `newTreeNode` 和 `findOrInsert` 需要 `NodeData` 结构作为参数，我们必须根据给定的 `word` 创建一个 `NodeData` 结构来传递。函数 `newNodeData` 将给定的单词和词频存储在一个 `NodeData` 结构中，并返回该结构。它在 `main` 函数的 `while` 循环中按所示方式使用。

对搜索树进行中序遍历可以按字母顺序输出单词。

当使用 `wordFreq.in` 中的以下数据运行程序 P9.2 时：

*   The quick brown fox jumps over the lazy dog. Congratulations!
*   If the quick brown fox jumped over the lazy dog then
*   Why did the quick brown fox jump over the lazy dog?
*   Why, why, why? To recuperate! Recuperate?

它产生了以下输出：

```
   单词        词频
   brown            3
   congratulations  1
   did              1
   dog              3
   fox              3
   if               1
   jump             1
   jumped           1
   jumps            1
   lazy             3
   over             3
   quick            3
   recuperate       2
   the              6
   then             1
   to               1
   why              4
```

9.8 用数组表示二叉树

一棵*完全*二叉树是指每个非叶节点都有两个非空子树，并且所有叶子都在同一层。 图 9-8 展示了一些完全二叉树。

![9781430264002_Fig09-08.jpg](img/9781430264002_Fig09-08.jpg)

图 9-8. 完全二叉树

第一棵是高度为 1 的完全二叉树，第二棵是高度为 2 的完全二叉树，第三棵是高度为 3 的完全二叉树。对于高度为 *n* 的完全二叉树，树中的节点数为 2 ^(*n*) – 1。



考虑第三棵树。我们按照图 9-9 所示对节点进行编号。

![9781430264002_Fig09-09.jpg](img/9781430264002_Fig09-09.jpg)

图 9-9. 逐层对节点进行编号

从根节点的 1 开始，我们按照从上到下、每层从左到右的顺序对节点进行编号。

观察发现，如果一个节点的标签为 *n*，则其左子树的标签为 2*n*，右子树的标签为 2*n* + 1。

如果将节点存储在一个数组 `T[1..7]` 中，如下所示：

![9781430264002_unFig09-20.jpg](img/9781430264002_unFig09-20.jpg)

那么

*   `T[1]` 是根节点。
*   `T[i]` 的左子树是 `T[2i]`（如果 2i <= 7），否则为 `null`。
*   `T[i]` 的右子树是 `T[2i+1]`（如果 2i+1 <= 7），否则为 `null`。
*   `T[i]` 的父节点是 `T[i/2]`（整数除法）。

基于此，该数组表示一棵完全二叉树。换句话说，给定数组，我们可以轻松地构建它所表示的二叉树。

如果数组中的元素个数为 2 ^(*n*) – 1（对于某个 *n*），则该数组表示一棵完全二叉树。如果元素个数是其他值，则该数组表示一棵*近完全*二叉树。

*近完全二叉树*满足以下条件：

*   (a) 除可能的最底层外，所有层都被完全填满。
*   (b) 最底层的节点（所有叶子节点）尽可能靠左。

如果按照前述方式对节点进行编号，那么所有叶子节点的标签将是 `n/2+1` 到 `n` 的连续数字。最后一个非叶子节点的标签为 `n/2`。例如，考虑一棵有十个节点的树，其绘制和编号如图 9-10 所示。

![9781430264002_Fig09-10.jpg](img/9781430264002_Fig09-10.jpg)

图 9-10. 一棵十个节点的树，逐层编号

注意，叶子节点的编号是从 6 到 10。例如，如果 `H` 是 `B` 的右子树而不是左子树，那么这棵树就不是“近完全”的，因为最底层的叶子节点没有“尽可能靠左”。

以下大小为 10 的数组可以表示这棵近完全二叉树：

![9781430264002_unFig09-21.jpg](img/9781430264002_unFig09-21.jpg)

一般来说，如果树由数组 `T[1..n]` 表示，则以下结论成立：

*   `T[1]` 是根节点。
*   `T[i]` 的左子树是 `T[2i]`（如果 `2i <= n`），否则为 `null`。
*   `T[i]` 的右子树是 `T[2i+1]`（如果 `2i+1 <= n`），否则为 `null`。
*   `T[i]` 的父节点是 `T[i/2]`（整数除法）。

从另一个角度看，具有 *n* 个节点的近完全二叉树是唯一的，并且大小为 *n* 的数组就表示这棵树。

近完全二叉树中没有“空洞”；在现有节点之间没有空间添加节点。唯一可以添加节点的位置是在最后一个节点之后。

例如，图 9-11 不是“近完全”的，因为 `B` 的右子树处有一个“空洞”。

![9781430264002_Fig09-11.jpg](img/9781430264002_Fig09-11.jpg)

图 9-11. B 的右子树为空，导致这棵树不是“近完全”的

由于存在空洞，`A` 的左子树（位于位置 6）*不再*位于位置 6*2 = 12，右子树也不在位置 6*2+1 = 13。这种关系仅在树为近完全时成立。

给定一个表示具有 *n* 个节点的近完全二叉树的数组 `T[1..n]`，我们可以通过调用以下函数的 `inOrder(1, n)` 来执行树的中序遍历：

```
        void inOrder(int h, int n) {
           if (h <= n) {
              inOrder(h * 2, n);
              visit(h); //或者 visit(T[h])，如果你愿意
              inOrder(h * 2 + 1, n);
           }
        } //结束 inOrder
```

我们可以编写类似的函数用于前序和后序遍历。

与完全二叉树相比，*满二叉树*是指除了叶子节点外，每个节点都恰好有两个非空子树的二叉树。图 9-12 是一个满二叉树的例子。

![9781430264002_Fig09-12.jpg](img/9781430264002_Fig09-12.jpg)

图 9-12. 一棵满二叉树

注意，完全二叉树总是满的，但如图 9-12 所示，满二叉树不一定是完全的。近完全二叉树可能是满的，也可能不是。

图 9-13 中的树是近完全的，但不是满的（`G` 有*一个*非空子树）。

![9781430264002_Fig09-13.jpg](img/9781430264002_Fig09-13.jpg)

图 9-13. 一棵近完全但非满的二叉树

然而，如果移除节点 `A`，这棵树将既是近完全的*又是*满的。

在下一章中，我们将解释如何通过将数组解释为近完全二叉树来对其进行排序。

9.9 一些有用的二叉树函数

现在我们将向你展示如何编写一些返回二叉树信息的函数。这些函数都是递归的，反映了二叉树的递归性质。

第一个函数计算树中的节点数。

```
        int numNodes(TreeNodePtr root) {
           if (root == NULL) return 0;
           return 1 + numNodes(root -> left) + numNodes(root -> right);
        }
```

如果 `bt` 是一个 `BinaryTree`，那么 `numNodes(bt.root)` 返回树中的节点数。

下一个函数返回树中的叶子节点数：

```
        int numLeaves(TreeNodePtr root) {
           if (root == NULL) return 0;
           if (root-> left == NULL && root-> right == NULL) return 1;
           return numLeaves(root-> left) + numLeaves(root-> right);
        }
```

下一个函数返回树的高度：

```
        int height(TreeNodePtr root) {
           if (root == NULL) return 0;
           return 1 + max(height (root-> left), height (root-> right));
        }
```

其中 `max` 可以定义如下：

```
        #define max(a, b) ((a) > (b) ? (a) : (b))
```

建议你在一些示例树上测试这些函数，以验证它们返回正确的值。

9.10 二叉搜索树的删除

考虑从二叉搜索树中删除一个节点，使其仍然保持为 BST 的问题。需要考虑三种情况。

*   1.  该节点是叶子节点。
*   2.  (a) 该节点没有左子树
    (b) 该节点没有右子树
*   3.  该节点具有非空的左子树和右子树。

我们使用图 9-14 所示的 BST 来说明这些情况。

![9781430264002_Fig09-14.jpg](img/9781430264002_Fig09-14.jpg)

图 9-14. 一棵二叉搜索树

情况 1 很简单。例如，要删除 `P`，我们只需将 `N` 的右子树设置为 null。情况 2 也很简单。要删除 `A`（没有左子树），我们将其替换为它的右子树 `C`。要删除 `F`（没有右子树），我们将其替换为它的左子树 `A`。

情况 3 稍微复杂一些，因为我们需要处理两个子树。例如，如何删除 `L`？一种方法是将 `L` 替换为它的中序后继节点 `N`，该节点*必须*有一个空的左子树。为什么？因为根据定义，一个节点的中序后继节点是其右子树中的第一个节点（按顺序）。而这个第一个节点（在任何树中）是通过尽可能向左移动找到的。

由于 `N` 没有左子树，我们将它的左链接设置为 `L` 的左子树。我们将 `N` 的父节点（本例中为 `R`）的左链接设置为指向 `N` 的右子树 `P`。最后，我们将 `N` 的右链接设置为指向 `L` 的右子树，得到如图 9-15 所示的树。

![9781430264002_Fig09-15.jpg](img/9781430264002_Fig09-15.jpg)

图 9-15. 在 BST 9.14 中删除 L 后的 BST



另一种理解方式是，想象将节点 N 的内容复制到节点 L 中，并将 N 的父节点的左链接设置为指向 N 的右子树。

我们将待删除的节点视为某棵子树的根节点。我们将删除该根节点，并返回一个指向重构后子树根节点的指针。以下是用伪代码编写的用于执行此任务的函数：

```
        deleteNode(TreeNode T) {
           if (T == null) return null
           if (right(T) == null) return left(T)  //情况 1 和 2b
           R = right(T)
           if (left(T) == null) return R //情况 2a
           if (left(R) == null) {
              left(R) == left(T)
              return R
           }
           while (left(R) != null) { //至少会执行一次
              P = R
              R = left(R)
           }
           //R 指向 T 的中序后继节点；
           //P 是其父节点
           left(R) = left(T)
           left(P) = right(R)
           right(R) = right(T)
           return R
        } //结束 deleteNode
```

假设我们调用 `deleteNode`，并将指向图 9-14 中节点 `L` 的指针作为参数传入。该函数将删除 `L`，并返回一个指向如下树的指针：

![9781430264002_unFig09-25.jpg](img/9781430264002_unFig09-25.jpg)

由于 `L` 是 `H` 的右子树，我们现在可以将 `H` 的右子树设置为指向这棵树。

习题 9

1.  一棵二叉树包含一个整数键字段，以及指向左子树、右子树和父节点的指针。编写构建树所需的声明以及创建空树的代码。
2.  二叉树的每个节点都有字段 `left`、`right`、`key` 和 `parent`。

编写一个函数，返回任意给定节点 `x` 的中序后继节点。提示：如果节点 `x` 的右子树为空，且 `x` 有一个后继节点 `y`，那么 `y` 是 `x` 的最低祖先节点，且 `x` 位于其*左*子树中。

编写一个函数，返回任意给定节点 `x` 的前序后继节点。

编写一个函数，返回任意给定节点 `x` 的后序后继节点。

利用这些函数，编写函数对给定的二叉树执行中序、前序和后序遍历。

3.  编写一个函数，给定二叉搜索树的根节点，删除最小的节点，并返回指向重构后树根节点的指针。
4.  编写一个函数，给定二叉搜索树的根节点，删除最大的节点，并返回指向重构后树根节点的指针。
5.  编写一个函数，给定二叉搜索树的根节点，删除根节点，并返回指向重构后树根节点的指针。编写函数，分别用 (i) 其中序后继节点和 (ii) 其中序前驱节点替换根节点。
6.  画出一棵包含五个节点的非退化二叉树，使其前序遍历和层序遍历的结果相同。
7.  编写一个函数，给定二叉树的根节点，返回树的*宽度*，即任意一层中节点的最大数量。
8.  画出两棵不同的二叉树，使得一棵树的前序和后序遍历结果与另一棵树的前序和后序遍历结果完全相同。
9.  一棵二叉搜索树包含整数。对于以下每个序列，说明它是否可能是搜索数字 `36` 时所检查的值的序列。如果不是，请说明原因。

```
             7 25 42 40 33 34 39 36
             92 22 91 24 89 20 35 36
             95 20 90 24 92 27 30 36
             7 46 41 21 26 39 37 24 36
    ```

10.  假设按以下给定顺序插入键值，画出得到的二叉搜索树 (BST)：`56 30 61 39 47 35 75 13 21 64 26 73 18`。

对于上述键值，存在一棵几乎是完全二叉搜索树的树。画出它。

列出一个能生成该几乎是完全二叉搜索树的键值顺序。

假设该几乎是完全的树存储在一维数组 `num[1..13]` 中，编写一个递归函数，以后序方式打印这些整数。

11.  在一棵包含 *n* 个节点的二叉树的每个空指针上附加一个虚构的“外部”节点。一共有多少个外部节点？

如果 `I` 是原始树节点层级之和，`E` 是外部节点层级之和，证明 `E – I` = 2*n*。（`I` 称为*内部路径长度*。）

编写一个递归函数，给定二叉树的根节点，返回 `I`。

编写一个非递归函数，给定二叉树的根节点，返回 `I`。

12.  画出节点中序和后序遍历结果如下的二叉树：

```
             中序:   G D P K E N F A T L
             后序:   G P D K F N T A L E
    ```

13.  画出节点中序和前序遍历结果如下的二叉树：

```
             中序:   G D P K E N F A T L
             前序:   N D G K P E T F A L
    ```

14.  编写一个递归函数，给定二叉树的根节点和一个键值，使用 (i) 前序、(ii) 中序和 (iii) 后序遍历搜索该键值。如果找到，返回包含该键值的节点；否则，返回 `null`。
15.  *二叉搜索树*的每个节点包含三个字段——`left`、`right` 和 `data`，含义如常；`data` 是一个正整数类型的字段。编写一个*高效*函数，给定树的根节点和 `key`，返回树中*大于* `key` 的*最小*数字。如果不存在这样的数字，返回 `-1`。
16.  将以下整数存储到数组 `bst[1..15]` 中，使得 `bst` 表示一棵完全二叉搜索树：34 23 45 46 37 78 90 2 40 20 87 53 12 15 91。
17.  编写一个程序，以 C 程序作为输入，输出该程序并添加行号，然后输出所有用户标识符的字母顺序交叉引用列表；也就是说，每个用户标识符后面跟着它出现的所有行号。如果一个标识符在给定行中出现多次，则该行号必须重复出现相应的次数。

交叉引用列表*不得*包含 C 保留字、字符串内的单词或注释内的单词。

