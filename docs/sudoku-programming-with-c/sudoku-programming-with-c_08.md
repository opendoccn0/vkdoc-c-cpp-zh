# 8. 实现“行列-宫格交互”

正如我在第 2 章中解释的，行列-宫格交互与宫格-行列交互类似，因为它们都关注行（或列）与宫格的交集。因此，这两种策略的实现非常相似也就不足为奇了。

通用函数 `pointing_line()`（见代码清单 8-1）为数独中的每个可能的宫格执行 `pointing_line_box()`（见代码清单 8-2）。

## pointing_line( )

这个函数非常简单，我将直接展示它，无需进一步说明。

代码清单 8-1\. pointing_line.c

`/* pointing_line.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "def.h"`

`#include "pointing_line.h"`

`#include "pointing_line_box.h"`

`int pointing_line() {`

`#ifdef LOG_IN_OUT`

  `printf("--- pointing_line >>>\n");`

`#endif`

  `int result = FALSE;`

  `for (int k = 0; k < 9  &&  !result; k++) {`

    `result |= pointing_line_box(k, box[k]);`

    `}`

`#ifdef LOG_IN_OUT`

  `printf("<<< pointing_line ---\n");`

`#endif`

  `return result;`

  `}`



## pointing_line_box( )

这个函数实际上比 `box_line_unit()` 更简单（对比清单 8-2 与清单 7-2 和 7-3）。

**清单 8-2.** pointing_line_box.c

`/* pointing_line_box.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "cleanup_around.h"`

`#include "def.h"`

`#include "pointing_line_box.h"`

`#include "remove_candidate.h"`

`int pointing_line_box(int squid, char box[9][2]) {`

`#ifdef LOG_IN_OUT`

`printf("--- pointing_line_box >>>\n");`

`#endif`

`int result = FALSE;`

`int rc[10][2];`

`for (int i = 0; i < 10; i++) {`

`for (int k = 0; k < 2; k++) {`

`rc[i][k] = -1;`

`}`

`}`

`for (int k = 0; k < 9; k++) {`

`int kR = box[k][ROW];`

`int kC = box[k][COL];`

`char *elem = grid[kR][kC];`

`if (elem[0] > 1) {`

`for (int i = 1; i <= 9; i++) {`

`if (elem[i]) {`

`for (int krc = 0; krc < 2; krc++) {`

`if (rc[i][krc] == -1) {`

`rc[i][krc] = box[k][krc];`

`}`

`else if (box[k][krc] != rc[i][krc]) {`

`rc[i][krc] = -2;`

`}`

`} // for (int krc..`

`} // if (elem[i]..`

`} // for (int i..`

`} // if (elem[0]..`

`} // for (int k..`

`int log_printed = FALSE;`

`int kRC[2] = {0};`

`for (int i = 1; i <= 9; i++) {`

`for (int krc = 0; krc < 2; krc++) {`

`if (rc[i][krc] >= 0) {`

`kRC[krc] = rc[i][krc];`

`for (int kk = 0; kk < 9; kk++) {`

`kRC[1-krc] = kk;`

`int kR = kRC[ROW];`

`int kC = kRC[COL];`

`if (squid != kR/3*3+kC/3) {`

`char *elem = grid[kR][kC];`

`if (elem[i]) {`

`result = TRUE;`

`#ifdef LOG_POINTING_LINE`

`if (!log_printed && !silent) {`

`printf("pointing_line_box: all"`

`" candidates for %d of box %d"`

`" are in ", i, squid`

`);`

`if (krc == ROW) {`

`printf("row %d\n", kR);`

`}`

`else {`

`printf("column %d\n", kC);`

`}`

`log_printed = TRUE;`

`}`

`#endif`

`remove_candidate("pointing_line_box",`

`i, kR, kC`

`);`

`if (grid[kR][kC][0] == 1) {`

`cleanup_around(kR, kC);`

`}`

`} // if (elem[i]..`

`} // if (squid..`

`} // for (int kk..`

`} // if (rc[i][k]..`

`} // for (int k..`

`} // for (int i..`

`#ifdef LOG_IN_OUT`

`printf("<<< pointing_line_box ---\n");`

`#endif`

`return result;`

`}`

第一个大型 for 循环，和往常一样，用于收集信息。这次是关于一个宫格内的元素。数组 `rc` 初始化为 -1，用于存储候选数的行 ID 和列 ID。图 8-1 展示了一个示例，可以帮助你理解如何使用这个数组。

![A978-1-4842-0995-0_8_Fig1_HTML.jpg](img/A978-1-4842-0995-0_8_Fig1_HTML.jpg)

**图 8-1.** 指向线示例

第一个 for 循环查找那些在正在扫描的宫格内，其候选数排列在同一行或同一列的数字。你可能找不到任何这样的数字，但如果找到了，你无法预先知道它们属于单一行还是单一列。你唯一能确定的是，它要么是行，要么是列，但不会两者都是。如果你对此有疑问，请考虑一下：要同时沿行和列对齐，一组单元格必须缩减到只有一个，而你对已经解出的数字不感兴趣。

接下来看看当你用 `pointing_line_box()` 扫描宫格 4 时会发生什么。由于你忽略了所有已解出的单元格，你处理的第一个单元格坐标是 `(4,3)`。数组的所有元素仍然设置为 -1。因此，你进行以下赋值（记住 `ROW == 0` 且 `COL == 1`）：

`rc[2][ROW] = 4;`

`rc[2][COL] = 3;`

`rc[5][ROW] = 4;`

`rc[5][COL] = 3;`

`rc[7][ROW] = 4;`

`rc[7][COL] = 3;`

当你处理 `(4,5)` 时，你进行以下赋值：

`rc[2][COL] = -2;`

`rc[5][COL] = -2;`

`rc[7][COL] = -2;`

也就是说，你将列设置为 -2，因为 `(4,5)` 属于第 5 列，而数组中存储的列是 3。然后，当你处理 `(5,4)` 时，你进行以下操作：

`rc[5][ROW] = -2;`

`rc[7][ROW] = -2;`

这是因为当前行是 5，而 `rc` 中存储的行是 4。在循环结束时，数组包含以下值：

`0   1   2   3   4   5   6   7   8   9`

`rc[*][ROW]:  -1  -1   4  -1  -1  -2  -1  -2  -1  -1`

`rc[*][COL]:  -1  -1  -2  -1  -1  -2  -1  -2  -1  -1`

如你所见，唯一非负的值是 `rc[2][ROW]`，它等于 4。这意味着在检查当前宫格（即宫格 4）时，数字 2 的所有候选数都在第 4 行（由 `rc[2][ROW]` 的值给出）——也就是说，在构成宫格 4 与第 4 行相交的三个单元格中（即 `(4,3)`、`(4,4)` 和 `(4,5)`，但 `(4,4)` 可以忽略，因为它已经解出）。由于其中一个必须是解，你可以从第 4 行的其余部分中移除数字 2 的所有其他候选数。在这个例子中，这意味着移除 `(4,2)` 中的 2。

控制变量 `krc` 允许你使用相同的代码来处理行和列。在 `pointing_line_box()` 的第二部分，即分析第一部分结果的部分，`krc` 的使用稍微复杂一些，因为你必须能够同时访问两个坐标。解决方案是定义一个小向量 `kRC` 并应用以下技巧（哦！我的意思是算法）：

`1  int kRC[2] = {0};`

`2  for (int krc = 0; krc < 2; krc++) {`

`3    if (rc[i][krc] >= 0) {`

`4      kRC[krc] = rc[i][krc];`

`5      for (int kk = 0; kk < 9; k++) {`

`6        kRC[1-krc] = kk;`

`7        int kR = kRC[ROW];`

`8        int kC = kRC[COL];`

`9        ...`

在第 4 行，你将找到的非负行 ID 或列 ID 赋值给 `kRC[krc]`。如果你在处理行，`krc` 为 0。因此，第 4 行的语句设置 `kRC[0]`（即 `kRC[ROW]`）。第 5 行 for 循环的控制变量 `kk` 代表列 ID，第 6 行的赋值等价于 `kRC[COL] = kk`，因为 `1-krc` 等于 1。

另一方面，如果你在处理列，`krc` 为 1，第 4 行设置 `kRC[1]`（即 `kRC[COL]`）。然后，`kk` 代表行 ID，第 6 行的赋值等价于 `kRC[ROW] = kk`，因为 `1-krc` 等于 0。

总之，无论你处理的是行还是列，你都能在第 7 行和第 8 行正确地设置 `kR` 和 `kC`。

其余的分析应该很清楚了：如果你正在查看的单元格不属于同一个宫格（即，如果 `squid != kR/3*3+kC/3`），你可以从中移除数字 `i` 的任何候选数。以下是生成的日志条目：

`pointing_line_box: all candidates for 2 of box 4 are in row 4`

`pointing_line_box: removed 2 from (4,2)`

## 总结

现在你已经学会了如何实现指向线，这是第 1 级策略中的最后一个，是时候学习“线”策略了。第 9 章 描述了该组中的所有三个策略：第 2 级的“线-2”以及第 3 级的“线-3”和“线-4”。

