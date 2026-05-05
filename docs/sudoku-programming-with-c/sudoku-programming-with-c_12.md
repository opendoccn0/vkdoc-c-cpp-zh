# 12. 实现“矩形”策略

矩形策略是第一个并非简单策略扩展的第三级策略。正如我在第 2 章中解释的，该策略依赖于形成矩形图案的单元格集合。你可以通过函数 `rectangle()`、`rectangle_pattern()`、`rectangle_cell()` 和 `rectangle_step()` 来实现它（分别参见代码清单 12-1、12-2、12-3 和 12-4）。

## rectangle()

要编写矩形策略的程序，你需要检查所有可能的矩形单元格图案，并沿着包含图案四个角的四个宫格追踪链条。

只有以下九种四宫格组合是可能的：(0,1,4,3)、(0,2,5,3)、(0,1,7,6)、(0,2,8,6)、(1,2,5,4)、(1,2,8,7)、(3,4,7,6)、(3,5,8,6) 和 (4,5,8,7)，如图 12-1 所示，该图用其 ID 标出了宫格，但未显示其中的单元格。

![A978-1-4842-0995-0_12_Fig1_HTML.jpg](img/A978-1-4842-0995-0_12_Fig1_HTML.jpg)

图 12-1.

矩形策略的图案

`rectangle()` 遍历这九种组合，并对每一种组合执行函数 `rectangle_pattern()`，如代码清单 12-1 所示。

代码清单 12-1. rectangle.c

`/* rectangle.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "def.h"`

`#include "rectangle.h"`

`#include "rectangle_cell.h"`

`#include "rectangle_pattern.h"`

`int rectangle() {`

`#ifdef LOG_IN_OUT`

  `printf("--- rectangle >>>\n");`

`#endif`

  `int result = FALSE;`

  `int pattern[9][4] = {`

      `{0,1,4,3}, {0,2,5,3}, {0,1,7,6},`

      `{0,2,8,6}, {1,2,5,4}, {1,2,8,7},`

      `{3,4,7,6}, {3,5,8,6}, {4,5,8,7}`

      `};`

  `for (int k = 0; k < 9  && !result; k++) {`

    `result = rectangle_pattern(pattern[k]);`

    `}`

`#ifdef LOG_IN_OUT`

  `printf("<<< rectangle ---\n");`

`#endif`

  `return result;`

  `}`

请注意，你按顺时针方向从左上角开始列出每个组合的宫格。方向以及你选择哪个宫格 ID 放在第一位并不重要。重要的是你按顺序列出 ID，以便能够追踪穿过这些宫格的单元格链条。

## rectangle_pattern()

进入 `rectangle_pattern()` 时，你设置了包含矩形四个角单元格的四个宫格。但只有当图案中的所有宫格都至少包含一个未解单元格时，继续处理才有意义。检查这一点是合理的，因为矩形是一种复杂的策略，你会在更简单的策略已尽其所能之后才尝试使用它。

以下代码段的目的就在于此，你可以在函数的开头找到它（参见代码清单 12-2）：

`int cells = TRUE;`

`for (int kB = 0; kB < 4 && cells; kB++) {`

`cells = FALSE;`

`int sID = pattern[kB];`

`for (int kE = 0; kE < 9 && !cells; kE++) {`

`int kR = box[sID][kE][ROW];`

`int kC = box[sID][kE][COL];`

`if (grid[kR][kC][0] > 1) cells = TRUE;`

`}`

`}`

外层 for 循环遍历图案的四个宫格，内层 for 循环遍历每个宫格的元素。你在进入外层循环前将变量 `cells` 设置为 `TRUE`，并在进入内层循环前将其设置为 `FALSE`。一旦内层循环在某个宫格的元素中找到未解单元格，它就会退出，因为无需知道该宫格是否包含多个未解单元格。一旦扫描某个宫格未能找到未解单元格，外层循环就会退出。在这种情况下，`rectangle_pattern()` 会直接返回，而不尝试应用该策略。

代码清单 12-2. rectangle_pattern.c

`/* rectangle_pattern.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "def.h"`

`#include "rectangle_cell.h"`

`#include "rectangle_pattern.h"`

`int rectangle_pattern(int pattern[4]) {`

`#ifdef LOG_IN_OUT`

`printf("--- rectangle_pattern (");`

`for (int k = 0; k < 4; k++) {`

`if (k > 0) printf(",");`

`printf("%d", pattern[k]);`

`}`

`printf(") >>>\n");`

`#endif`

`int result = FALSE;`

`int cells = TRUE;`

`for (int kB = 0; kB < 4 && cells; kB++) {`

`cells = FALSE;`

`int sID = pattern[kB];`

`for (int kE = 0; kE < 9 && !cells; kE++) {`

`int kR = box[sID][kE][ROW];`

`int kC = box[sID][kE][COL];`

`if (grid[kR][kC][0] > 1) cells = TRUE;`

`}`

`}`

`if (cells) {`

`for (int kB = 0; kB < 4  &&  !result; kB++) {`

`int seq[4];`

`for (int k = 0; k < 4; k++) {`

`int kk = (kB + k) % 4;`

`seq[k] = pattern[kk];`

`}`

`int sID = seq[0];`

`for (int kE = 0; kE < 9  &&  !result; kE++) {`

`int kR = box[sID][kE][ROW];`

`int kC = box[sID][kE][COL];`

`if (grid[kR][kC][0] > 1) result = rectangle_cell(seq, kR, kC);`

`} // for (int kE..`

`} // for (int kB..`

`} // if (cells..`

`#ifdef LOG_IN_OUT`

`printf("<<< rectangle_pattern (");`

`for (int k = 0; k < 4; k++) {`

`if (k > 0) printf(",");`

`printf("%d", pattern[k]);`

`}`

`printf(") ---\n");`

`#endif`

`return result;`

`}`

矩形策略可能导致在四个宫格中任何一个未解单元格中移除某个候选数。因此，`rectangle_pattern()` 第二部分的目的是尝试从所有四个宫格的每个可能单元格开始应用矩形策略。为了确定起始单元格，它首先通过以下代码选择起始宫格：

`for (int kB = 0; kB < 4; kB++)`

然后，它构建一个宫格 ID 序列，其中选定的宫格排在第一位。为此，它利用了取模运算符：

`int seq[4];`

`for (int k = 0; k < 4; k++) {`

`int kk = (kB + k) % 4;`

`seq[k] = pattern[kk];`

`}`

循环执行完毕后，起始宫格 ID 始终出现在 `seq[0]` 中，其他三个 ID 则按正确顺序（任意选择为顺时针方向）完成序列。

一旦确定了起始宫格并准备好了宫格序列，`rectangle_pattern()` 只需对起始宫格中的每个未解单元格执行 `rectangle_cell()` 即可。



## rectangle_cell()

`rectangle_cell()` 的作用是，针对某个单元格中包含的每一个候选数，建立并启动一条链。这正是清单 12-3 中以粗体高亮显示的 for 循环所执行的操作。

清单 12-3. rectangle_cell.c

`/* rectangle_cell.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "cleanup_around.h"`

`#include "def.h"`

`#include "rectangle_cell.h"`

`#include "rectangle_step.h"`

`#include "remove_candidate.h"`

`int rectangle_cell(int seq[4], int kR, int kC) {`

`#ifdef LOG_IN_OUT`

  `printf("--- rectangle_cell [");`

  `for (int k = 0; k < 4; k++) {`

    `if (k > 0) printf(",");`

    `printf("%d", seq[k]);`

    `}`

  `printf("] (%d,%d) >>>\n", kR, kC);`

`#endif`

  `int result = FALSE;`

  `char *elem = grid[kR][kC];`

  `for (int i = 1; i <= 9`  `&&`  `!result; i++) {`

    `if (elem[i]) {`

      `int res = rectangle_step(seq, 0, kR, kC, i, kR, kC);`

      `if (res == 0) {`

`#ifdef LOG_RECTANGLE`

        `if (!silent) {`

          `printf("rectangle_cell: %d in (%d,%d) leads to contradiction"`

              `" when chained through the boxes [%d,%d,%d,%d]\n",`

              `i, kR, kC, seq[0], seq[1], seq[2], seq[3]`

              `);`

          `}`

`#endif`

        `remove_candidate("rectangle_cell", i, kR, kC);`

        `if (grid[kR][kC][0] == 1) {`

          `cleanup_around(kR, kC);`

          `}`

        `result = TRUE;`

        `} // if (res..`

      `else if (res == -2) {`

        `result = TRUE;`

        `}`

      `} // if (elem[i]..`

    `} // for (int i..`

`#ifdef LOG_IN_OUT`

  `printf("<<< rectangle_cell [");`

  `for (int k = 0; k < 4; k++) {`

    `if (k > 0) printf(",");`

    `printf("%d", seq[k]);`

    `}`

  `printf("] (%d,%d) ---\n", kR, kC);`

`#endif`

  `return result;`

  `}`

也就是说，如果 `rectangle_step()`（见清单 12-4）返回零，则意味着矩形策略检测到了一个矛盾，此时你可以从当前起始框的当前起始单元格（即坐标为 `(kR,kC)` 的单元格）中，移除当前数字（即数字 `i`）的候选数。像往常一样，当你移除一个候选数时，你还需要检查这是否导致了一个裸单数，如果是，则对其周围进行清理。

## rectangle_step()

这里是完成核心工作的地方。算法很复杂，`rectangle_step()` 还会递归调用自身，以便从一个框移动到下一个框。但让我们来看看它是如何工作的（请参考清单 12-4）。

清单 12-4. rectangle_step.c

`/* rectangle_step.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "cleanup_around.h"`

`#include "def.h"`

`#include "rectangle_cell.h"`

`#include "rectangle_step.h"`

`#include "remove_candidate.h"`

`int rectangle_step(int seq[4], int kBeq, int kR, int kC, int kN,`

`int iR, int iC`

`) {`

`#ifdef LOG_IN_OUT`

`printf("--- rectangle_step [");`

`for (int k = kBeq; k < 4; k++) {`

`printf("%d", seq[k]);`

`if (k < 3) printf(",");`

`}`

`printf("] (%d,%d) %d >>>\n", kR, kC, kN);`

`#endif`

`int result = 0;`

`int kB = seq[kBeq+1];`

`if (kBeq == 3) kB = seq[0];`

`int n = 0;`

`int rows[9] = {0, 0, 0, 0, 0, 0, 0, 0, 0};`

`int cols[9] = {0, 0, 0, 0, 0, 0, 0, 0, 0};`

`for (int kE = 0; kE < 9` `&&` `result >= 0; kE++) {`

`int kkR = box[kB][kE][0];`

`int kkC = box[kB][kE][1];`

`char *elem = grid[kkR][kkC];`

`if (elem[0] == 1) {`

`if (elem[kN] != FALSE) {`

`result = -1;`

`}`

`} // if (elem[0]..`

`else if (elem[kN] != FALSE` `&&` `kkR != kR` `&&` `kkC != kC) {`

`rows[n] = kkR;`

`cols[n] = kkC;`

`n++;`

`} // if (elem[0].. else..`

`} // for (int kE..`

`if (n > 0 || kBeq == 3) {`

`if (kBeq < 3) {`

`for (int k = 0; k < n && result >= 0; k++) {`

`int res = rectangle_step(seq, kBeq+1, rows[k], cols[k], kN, iR, iC);`

`if (res < 0) {`

`result = res;`

`}`

`else {`

`result |= res;`

`}`

`} // for (int k..`

`} // if (kBeq..`

`else {`

`for (int k = 0; k < n && result == 0; k++) {`

`if (rows[k] == iR && cols[k] == iC) {`

`result = 1;`

`}`

`} // for (int k..`

`} // if (kBeq.. else..`

`} // if (n > 0..`

`else if (n == 0 && result != -1) {  // the pointing line strategy applies`

`result = -2;`

`#ifdef LOG_POINTING_LINE`

`if (!silent) {`

`printf("rectangle_step: %d cannot solve (%d,%d) because all the %ds "`

`"in box %d are aligned with it (pointing line strategy)\n",`

`kN, kR, kC, kN, kB`

`);`

`}`

`#endif`

`remove_candidate("rectangle_step", kN, kR, kC);`

`if (grid[kR][kC][0] == 1) {`

`cleanup_around(kR, kC);`

`}`

`} // if (n > 0.. else if (n..`

`#ifdef LOG_IN_OUT`

`printf("<<< rectangle_step [");`

`for (int k = kBeq; k < 4; k++) {`

`printf("%d", seq[k]);`

`if (k < 3) printf(",");`

`}`

`printf("] (%d,%d) %d return=%d ---\n", kR, kC, kN, result);`

`#endif`

`return result;`

`}`

`rectangle_step()` 的参数如下：

`seq[4]`  框 ID 序列，链的起始框位于第一个位置。

`kBeq`      链中的当前框，初始为 0，然后是 1、2 和 3。

`kR,kC`    链中当前单元格的坐标。

`kN`          你正在寻找的数字。

`iR,iC`    链的起始单元格坐标。

下面这个小算法确保当到达链的末尾时，指向下一个框的变量被设置为起始框：

`int kB = seq[kBeq+1];`

`if (kBeq == 3) kB = seq[0];`

首先，`rectangle_step()` 会列出下一个框中所有包含 `kN` 作为候选数，但与当前单元格不对齐的单元格（清单 12-4 中高亮显示的行）。如果该候选数恰好是某个单元格中的唯一候选数（即，如果 `elem[0] == 1` 且 `elem[kN]` 为真），则意味着当前数字在下一个框中已被解出。因此，你可以中止对当前数字应用该策略（通过将 `result` 设置为 -1）。请注意，当这种情况发生时，`n` 保持为 0，从而导致 `rectangle_step()` 跳过其余语句。如果你跟踪从 `rectangle_step()` 返回到 `rectangle_cell()` 的过程，你会看到当 `rectangle_step()` 返回非零值时，`rectangle_cell()` 会继续处理下一个候选数。

关键部分在于以这一行开头的代码：

`if (n > 0 || kBeq == 3) {`

要理解这个算法，你需要遍历表 12-1 中列出的所有可能性。

表 12-1.

`rectangle_step()` 中的可能性

|   | n == 0 | n > 0 |
| --- | --- | --- |
| kBeq < 3 | 情况 A | 情况 B |
| kBeq == 3 | 情况 C | 情况 D |

正如你稍后将看到的，解释相当复杂。但不要灰心：我将逐步引导你完成图 12-2 中所示的示例。

![A978-1-4842-0995-0_12_Fig2_HTML.jpg](img/A978-1-4842-0995-0_12_Fig2_HTML.jpg)

图 12-2.

一个矩形示例



### 情况 A：`n == 0` 且 `kBeq < 3`

要理解发生了什么，你需要考虑 `result` 的值。

当清单 12-4 中高亮的算法发现当前数字已经解出了下一个宫格中的一个单元格时，`result` 的值为 -1。当这种情况发生时，你不需要做任何事。`rectangle_cell()` 随后会尝试下一个数字（如果当前数字小于 9）。

如果 `result` 不为 -1，无论当前是哪个宫格（即，对于 `kBeq` 的任何值），`n` 为 0 这一事实告诉你，高亮的算法在下一个宫格中没有找到任何与当前单元格不对齐且包含当前数字作为候选数的单元格。换句话说，下一个宫格中当前数字的所有候选数都与当前单元格对齐。但请稍等！这恰恰就是应用于包含当前单元格的宫格的指向对策略。因此，`rectangle_step()` 可以从当前单元格中移除当前数字。之后，它将 `return` 设置为 -2，以告知 `rectangle_cell()` 它不应再为当前单元格尝试其他数字，因为一个候选数已被移除。这反过来会中止矩形策略。

请注意，求解器在尝试更复杂策略之前先尝试简单策略的机制，排除了在尝试矩形策略时遇到指向对应用的可能性。但不覆盖这种可能性就像编写一个没有 `default` 的 `switch` 语句：不安全的编程。

### 情况 B：`n > 0` 且 `kBeq < 3`

条件为 `(n > 0 || kBeq == 3)` 和 `(kBeq < 3)` 的两个 if 语句均成立。

`n` 不为零意味着清单 12-4 中高亮的算法在下一个宫格中至少一个未解单元格中找到了当前数字的候选数，且该单元格与当前单元格不对齐。这些正是你要寻找的候选数，它们可能导致初始单元格中的候选数被移除。

`kBeq < 3` 意味着你尚未扫描完当前模式的所有四个宫格（否则，从 0 开始的 `kBeq` 将被设置为 `3`）。

因此，你需要继续扫描宫格，并通过递归执行 `rectangle_step()` 来实现。

`rectangle_step()` 可以返回负值、零或正值。如你所见，负结果（-1 或 -2）是要求中止当前数字或整个矩形。因此，你只需将其传递下去。

如果值为 0 或正数，则意味着所有“更深层”的 `rectangle_step()` 执行都已成功。0 和正返回值之间的唯一区别在于，当返回 0 时，`rectangle_step()` 没有找到额外的候选数。但你并不关心候选数的数量。你只想确定是否存在至少一个这样的候选数。在这种情况下，模式中四个宫格间的链条存在一条替代路径，并且你知道在递归执行 `rectangle_step()` 之前 `n` 已经大于 0（否则，你不会处于“情况 B”）。

为了处理非负的结果值，你只需从当前 `rectangle_step()` 的执行中返回 `result |= res;`（`result += res;` 也可以，尽管“或”运算更贴近算法的逻辑）。当“递归井”中的第一个 `rectangle_step()` 返回到 `rectangle_cell()` 时，返回 0 意味着模式中的任何宫格都没有不对齐的候选数。在没有替代方案的情况下，第一个和最后一个宫格中两个候选数之间的冲突将告诉你，初始单元格中的候选数不可能解出它。

### 情况 C：`n == 0` 且 `kBeq == 3`

条件为 `(n > 0 || kBeq == 3)` 的 if 语句成立，但第二个条件为 `(kBeq < 3)` 的 if 语句不成立。

回想一下，`n` 告诉你下一个宫格中有多少个未解单元格包含当前候选数，且这些单元格与当前单元格不对齐。此外，`kBeq == 3` 告诉你下一个宫格是模式中的初始宫格——即包含你试图用矩形策略移除的初始候选数的那个宫格。如果 `n` 为 0，由于下一个（即初始）宫格中的所有候选数都与当前单元格对齐，因此可以推断出该初始候选数也与当前单元格对齐。这正是你要寻找的矛盾：选择该候选数使得它不可能成为解。

由于 `n == 0`，你根本不会进入 for 循环，并返回 0，导致 `rectangle_cell()` 从初始单元格中移除该候选数。

### 情况 D：`n > 0` 且 `kBeq == 3`

这种情况将你带到与情况 C 相同的 for 循环，其中 `k` 遍历由 `rows[]` 和 `cols[]` 索引的所有 `n` 个单元格。但这一次，由于 `n > 0`，至少存在一个单元格。如果在该循环中，这些单元格中包含了坐标为 `(iR,iC)` 的初始单元格（因为列表包含与当前单元格不对齐的单元格），则意味着初始单元格和最终单元格之间没有冲突，并且对于初始单元格的当前候选数，矩形策略失败。

你所要做的就是向 `rectangle_cell()` 返回一个非 0 的值，以便它可以尝试其他候选数（如果有的话）。

## 一个示例

在图 12-2 中，与矩形策略应用相关的单元格是那些带有灰色背景的单元格。假设宫格 1 的 9 在 `(1,5)`。那么，`(1,7)` 和 `(1,8)` 不能包含 9，并且宫格 2 的 9 必须在 `(2,8)`。如果 9 解出了 `(2,8)`，那么 `(6,8)` 就不能包含 9，并且宫格 8 的 9 必须在 `(7,7)`。但如果 9 解出了 `(7,7)`，宫格 7 中剩下的唯一 9 的候选数就在 `(6,5)`。由于这与 9 解出 `(1,5)` 的初始假设相冲突，你必须得出结论：`(1,5)` 不能包含 9。

到目前为止一切顺利，但让我们看看程序是如何做到的。我们选取它尝试将 `rectangle()` 应用于第六个模式（1、2、8 和 7）时的解决方案，通过执行 `rectangle_pattern()`。

`rectangle_pattern()` 遍历所有可能的四个宫格序列：(1,2,8,7)、(2,8,7,1)、(8,7,1,2) 和 (7,1,2,8)。你感兴趣的是第一个序列。前两个单元格 `(0,4)` 和 `(1,4)` 没有导致任何候选数被移除。然后，`rectangle_pattern()` 为单元格 `(1,5)` 执行 `rectangle_cell()`（正如你已经知道的，这将导致 9 被移除）。

该单元格包含两个候选数：6 和 9。让我们看看候选数 6，以了解矩形策略是如何失败的。`rectangle_cell()` 通过执行 `rectangle_step()` 来启动链条。

### `rectangle_step()`：针对 6，`kBeq` 为 0，链条：`(1,5)`

输入参数为

`seq[4] = {1,2,8,7}`

`kBeq   = 0`

`kR, kC = 1, 5`

`kN     = 6`

`iR, iC = 1, 5`

以下是宫格 2 中与 `(1,5)` 不对齐且包含 6 的单元格列表：

`n = 2`

`rows = {0, 0}`

`cols = {6, 7}`

由于 `n > 0` 且 `kBeq < 3`，`rectangle_step()` 递归调用自身。

### `rectangle_step()`：针对 6，`kBeq` 为 1，链条 `(1,5) (0,6)`

输入参数为

`seq[4] = {1,2,8,7}`

`kBeq   = 1`

`kR, kC = 0, 6`

`kN     = 6`

`iR, iC = 1, 5`

换句话说，你递增了 `kBeq`，它代表迭代深度，并将坐标 `(kR,kC)` 设置为 `(0,6)`，从而标识出宫格 2 列表中的第一个单元格。稍后你会处理 `(0,7)`。

以下是宫格 8 中与 `(0,6)` 不对齐且包含 6 的单元格列表：

`n = 1`

`rows = {7}`

`cols = {7}`

由于 `n > 0` 且 `kBeq < 3`，`rectangle_step()` 递归调用自身。

### `rectangle_step()`：针对 6，`kBeq` 为 2，链条 `(1,5) (0,6) (7,7)`

输入参数为

`seq[4] = {1,2,8,7}`

`kBeq   = 2`

`kR, kC = 7, 7`

`kN     = 6`

`iR, iC = 1, 5`

以下是宫格 7 中与 `(7,7)` 不对齐且包含 6 的单元格列表：

`n = 1`

`rows = {6}`

`cols = {5}`

由于 `n > 0` 且 `kBeq < 3`，`rectangle_step()` 递归调用自身。



### `rectangle_step()`：针对数字 6，`kBeq` 为 3，链为 `(1,5) (0,6) (7,7) (6,5)`

输入参数为：

`seq[4] = {1,2,8,7}`

`kBeq   = 3`

`kR, kC = 6, 5`

`kN     = 6`

`iR, iC = 1, 5`

以下是宫 1 中与 `(6,5)` 不对齐且包含数字 6 的单元格列表：

`n = 2`

`rows = {0, 1}`

`cols = {4, 4}`

这一次，`n > 0` 且 `kBeq == 3`。因此，`rectangle_step()` 执行以下代码行：

`for (int k = 0; k < n && result == 0; k++) {`

  `if (rows[k] == iR && cols[k] == iC) {`

    `result = 1;`

    `}`

  `}`

由于 `(iR,iC)` 是 `(1,5)`，而 `rows` 和 `cols` 包含 `(0,4)` 和 `(1,4)`，因此 for 循环未找到任何匹配项。结果，`rectangle_step()` 返回零。`kBeq` 为 2 和 1 的递归也返回零，因为以下代码行

`result |= res;`

将更深层迭代返回的零与其自身 `result` 的初始值 0 进行按位或运算。

当控制权返回到 `kBeq` 为 0 的迭代时，由于 `kBeq` 为 1 的迭代返回 0，`rectangle_step()` 再次递归调用自身。这得益于以下两行代码：

      `for (int k = 0; k < n && result >= 0; k++) {`

        `int res = rectangle_step(seq, kBeq+1, rows[k], cols[k], kN, iR, iC);`

请记住，对于 `kBeq` 为 0 的情况，`n` 为 2，且 `(rows[1],cols[1])` 为 `(0,7)`。

### `rectangle_step()`：针对数字 6，`kBeq` 为 1，链为 `(1,5) (0,7)`

输入参数为：

`seq[4] = {1,2,8,7}`

`kBeq   = 1`

`kR, kC = 0, 7`

`kN     = 6`

`iR, iC = 1, 5`

以下是宫 8 中与 `(0,7)` 不对齐且包含数字 6 的单元格列表：

`n = 1`

`rows = {6}`

`cols = {6}`

由于 `n > 0` 且 `kBeq < 3`，`rectangle_step()` 递归调用自身。

### `rectangle_step()`：针对数字 6，`kBeq` 为 2，链为 `(1,5) (0,7) (6,6)`

输入参数为：

`seq[4] = {1,2,8,7}`

`kBeq   = 2`

`kR, kC = 6, 6`

`kN     = 6`

`iR, iC = 1, 5`

以下是宫 7 中与 `(6,6)` 不对齐且包含数字 6 的单元格列表：

`n = 2`

`rows = {7, 7}`

`cols = {4, 5}`

由于 `n > 0` 且 `kBeq < 3`，`rectangle_step()` 递归调用自身。

### `rectangle_step()`：针对数字 6，`kBeq` 为 3，链为 `(1,5) (0,7) (6,6) (7,4)`

输入参数为：

`seq[4] = {1,2,8,7}`

`kBeq   = 3`

`kR, kC = 7, 4`

`kN     = 6`

`iR, iC = 1, 5`

以下是宫 1 中与 `(7,4)` 不对齐且包含数字 6 的单元格列表：

`n = 1`

`rows = {1}`

`cols = {5}`

这一次，`n > 0` 且 `kBeq == 3`。因此，`rectangle_step()` 再次执行以下代码行：

`for (int k = 0; k < n && result == 0; k++) {`

  `if (rows[k] == iR && cols[k] == iC) {`

    `result = 1;`

    `}`

  `}`

存在一个匹配项，因为 `(iR,iC)`（即 `(1,5)`）在单元格列表中。因此，`rectangle_step()` 返回 1，`kBeq` 为 2、1 和 0 的“上层”迭代也返回 1。

当控制权返回到 `rectangle_cell()` 时，`rectangle_step()` 返回的 1 导致数字 6 的候选被忽略，并且该函数开始为数字 9 构建链。

### `rectangle_step()`：针对数字 9

`rectangle_step()` 针对数字 9 进行的迭代与您已经看到的针对数字 6 的迭代非常相似。该链经过 `(1,5)`、`(2,8)`、`(7,7)` 和 `(6,5)`，并且由于 `(6,5)` 与 `(1,5)` 对齐，因此循环

`for (int k = 0; k < n && result == 0; k++) {`

未找到匹配项。结果，所有迭代都返回零，矩形法成功。以下是相应的日志条目：

`rectangle_cell: 9 in (1,5) leads to contradiction when chained through the boxes [1,2,8,7]`

`rectangle_cell: removed 9 from (1,5)`

`cleanup_unit [row of (1,5)]: removed 6 from (1,4)`

`cleanup_unit [row of (1,5)]: removed 6 from (1,7)`

`cleanup_unit [column of (1,5)]: removed 6 from (6,5)`

`cleanup_unit [column of (1,5)]: removed 6 from (7,5)`

`cleanup_unit [box of (1,5)]: removed 6 from (0,4)`

### 矩形内的指向线

在图 12-2 的示例中，使用矩形法移除 `(1,5)` 中的 9 并清理 6 之后，您会得到如图 12-3 所示的部分解谜盘面。

![A978-1-4842-0995-0_12_Fig3_HTML.jpg](img/A978-1-4842-0995-0_12_Fig3_HTML.jpg)

图 12-3.

矩形内的指向线

如果在尝试该示例时禁用了较简单的策略，您将看到矩形法作为指向线的替代策略在起作用。以下是日志。

`rectangle_step: 6 cannot solve (7,7) because all the 6s in box 7 are aligned with it (pointing-line strategy)`

`rectangle_step: removed 6 from (7,7)`

显然，如果不禁用任何策略，您会通过唯一候选法解出 `(7,4)`，因为 `(7,4)` 中的 6 是宫 7 中唯一的 6。

## 总结

在本章中，您学习了最后一种也是最难实现的分析策略。在专门介绍“回溯法”的第 13 章中，您将学习如何用暴力法解数独谜题。



