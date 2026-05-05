# 9. 实现“线”策略

正如我在第 2 章中已经说过的，线策略依赖于平行行和列。你可以用三个小函数 `lines_2()`、`lines_3()` 和 `lines_4()`（分别参见清单 9-1、9-2 和 9-3）来实现所有线策略，这些函数设置参数，然后执行一个名为 `lines()` 的通用函数（参见清单 9-4）。



## lines_2( )

其思路是逐一生成所有可能的两个行 ID 组合，然后将它们传递给`lines()`进行处理。可能的行对数量为（C[9,2]表示：从九个对象中每次取两个的组合数）。

`C` [9,2] `= 9*8 / 2! = 36`

代码清单 9-1\. lines_2.c

`/* lines_2.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "def.h"`

`#include "lines.h"`

`#include "lines_2.h"`

`int lines_2() {`

`#ifdef LOG_IN_OUT`

  `printf("--- lines_2 >>>\n");`

`#endif`

  `int result = FALSE;`

  `char comb[2];`

  `for (int kRC = 0; kRC < 2 && !result; kRC++) {`

    `for (int k1 = 0; k1 < 8 && !result; k1++) {`

      `for (int k2 = k1+1; k2 < 9 && !result; k2++) {`

        `comb[0] = k1;`

        `comb[1] = k2;`

        `for (int i = 1; i <= 9 && !result; i++) {`

          `result |= lines(kRC, comb, 2, i);`

          `}`

        `} // for (int k2..`

      `} // for (int k1..`

    `} // for int kRC..`

`#ifdef LOG_IN_OUT`

  `printf("<<< lines_2 ---\n");`

`#endif`

  `return result;`

  `}`

要构建行 ID 的组合，你需要两个 for 循环：最外层循环从 0 运行到 7，而最内层循环从 1 运行到 8。在最内层循环内部，两个变量`k1`和`k2`会依次遍历值对`[0 1]`、`[0 2]`、... `[0 8]`、`[1 2]`、... `[1 8]`、... `[7 8]`，然后你将它们通过小型向量`comb`传递给`lines()`。

如果你将由`kRC`控制的 for 循环放在`k1`和`k2`循环内部，那么你需要对`comb[0]`和`comb[1]`进行赋值的次数将会减半。但是，先尝试行再尝试列的想法比在行和列之间交替进行更为优雅。这与逻辑无关，但是，嘿，现代计算机完成额外的 72 次赋值需要多长时间呢？

如果你在想，可以直接将`k1`和`k2`传递给`lines()`，请再想想：对于`lines_4()`，你将需要四个行 ID。你可以定义四个 ID，但在应用`lines_3()`时向`lines()`传递一个虚拟参数，以及在应用`lines_2()`时传递两个虚拟参数的想法并不吸引人。

## lines_3( )

`lines_3()`与`lines_2()`的唯一区别在于，你构建的是三个行 ID 的组合，而不是两个。可能的三行组合数量为

`C` [`9,3`] `= 9*8*7 / 3! = 84`

代码清单 9-2\. lines_3.c

`/* lines_3.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "def.h"`

`#include "lines.h"`

`#include "lines_3.h"`

`int lines_3() {`

`#ifdef LOG_IN_OUT`

  `printf("--- lines_3 >>>\n");`

`#endif`

  `int result = FALSE;`

  `char comb[3];`

  `for (int kRC = 0; kRC < 2 && !result; kRC++) {`

    `for (int k1 = 0; k1 < 7 && !result; k1++) {`

      `for (int k2 = k1+1; k2 < 8 && !result; k2++) {`

        `for (int k3 = k2+1; k3 < 9 && !result; k3++) {`

          `comb[0] = k1;`

          `comb[1] = k2;`

          `comb[2] = k3;`

          `for (int i = 1; i <= 9 && !result; i++) {`

            `result |= lines(kRC, comb, 3, i);`

            `}`

          `} // for (int k3..`

        `} // for (int k2..`

      `} // for (int k1..`

    `} // for int kRC..`

`#ifdef LOG_IN_OUT`

  `printf("<<< lines_3 ---\n");`

`#endif`

  `return result;`

  `}`

## lines_4( )

`lines_4()`与前两个函数的唯一区别在于，你构建的是四个行 ID 的组合，而不是三个或两个。可能的四行组合数量为

`C` [`9,4`] `= 9*8*7*6 / 4! = 126`

代码清单 9-3\. lines_4.c

`/* lines_4.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "def.h"`

`#include "lines.h"`

`#include "lines_4.h"`

`int lines_4() {`

`#ifdef LOG_IN_OUT`

  `printf("--- lines_4 >>>\n");`

`#endif`

  `int result = FALSE;`

  `char comb[4];`

  `for (int kRC = 0; kRC < 2 && !result; kRC++) {`

    `for (int k1 = 0; k1 < 6 && !result; k1++) {`

      `for (int k2 = k1+1; k2 < 7 && !result; k2++) {`

        `for (int k3 = k2+1; k3 < 8 && !result; k3++) {`

          `for (int k4 = k3+1;`

               `k4 < 9 && !result;`

               `k4++`

               `) {`

            `comb[0] = k1;`

            `comb[1] = k2;`

            `comb[2] = k3;`

            `comb[3] = k4;`

            `for (int i = 1; i <= 9 && !result; i++) {`

              `result |= lines(kRC, comb, 4, i);`

              `}`

            `} // for (int k4..`

          `} // for (int k3..`

        `} // for (int k2..`

      `} // for (int k1..`

    `} // for int kRC..`

`#ifdef LOG_IN_OUT`

  `printf("<<< lines_4 ---\n");`

`#endif`

  `return result;`

  `}`



## lines( )

这是实现行策略逻辑的地方（参见清单 9-4）。

**清单 9-4.** lines.c

`/* lines.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include <string.h>`

`#include "cleanup_around.h"`

`#include "def.h"`

`#include "lines.h"`

`#include "remove_candidate.h"`

`int lines(int kRC, char *comb, int n, int i) {`

`#ifdef LOG_IN_OUT`

  `printf("--- lines (%s) [", unit_names[kRC]);`

  `for (int k = 0; k < n; k++) printf("%d", comb[k]);`

  `printf("] %d >>>\n", i);`

`#endif`

  `int result = FALSE;`

  `int list[9] = {0};`

  `int n_list = 0;`

  `int abort = FALSE;`

  `for (int k = 0; k < n && !abort; k++) {`

    `int kk[2];`

    `kk[0] = comb[k];`

    `for (int j = 0; j < 9 && !abort; j++) {`

      `kk[1] = j;`

      `int kR = kk[kRC];`

      `int kC = kk[1-kRC];`

      `char *elem = grid[kR][kC];`

      `if (elem[i]) {`

        `if (elem[0] == 1) {`

          `abort = TRUE;`

          `}`

        `else {`

          `if (!list[j]) n_list++;`

          `list[j] = TRUE;`

          `}`

        `} // if (elem[i]..`

      `} // for (int j..`

    `} // for (int k..`

  `if (!abort && n_list == n) {`

    `int log_printed = FALSE;`

    `for (int jj = 0; jj < 9; jj++) {`

      `if (list[jj]) {`

        `int kk[2];`

        `kk[1] = jj;`

        `for (int k = 0; k < 9; k++) {`

          `if (memchr(comb, k, n) == NULL) {`

            `kk[0] = k;`

            `int kR = kk[kRC];`

            `int kC = kk[1-kRC];`

            `char *elem = grid[kR][kC];`

            `if (elem[i]) {`

              `result = TRUE;`

`#ifdef LOG_LINES`

              `if (!log_printed && !silent) {`

                `printf("lines(%d): the %ss", n,`

                       `unit_names[kRC]`

                       `);`

                `for (int k1 = 0; k1 < n; k1++) {`

                  `printf(" %d", comb[k1]);`

                  `}`

                `printf(" let us eliminate %d from the"`

                       `%ss", i, unit_names[1-kRC]`

                       `);`

                `for (int k1 = 0; k1 < 9; k1++) {`

                  `if (list[k1]) printf(" %d", k1);`

                  `}`

                `printf("\n");`

                `log_printed = TRUE;`

                `}`

`#endif`

              `remove_candidate("lines", i, kR, kC);`

              `if (grid[kR][kC][0] == 1) {`

                `cleanup_around(kR, kC);`

                `}`

              `} // if (elem[i]..`

            `} // if (memchr(..`

          `} // for (int k..`

        `} // if (list[jj]..`

      `} // for (int jj..`

    `} // if (!abort..`

`#ifdef LOG_IN_OUT`

  `printf("<<< lines (%s) [", unit_names[kRC]);`

  `for (int k = 0; k < n; k++) printf("%d", comb[k]);`

  `printf("] %d ---\n", i);`

`#endif`

  `return result;`

  `}`

`comb` 中存储了 `n` 个行 ID。它们可以是行 ID 或列 ID，具体取决于 `kRC` 的值（0 表示行，1 表示列）。要判断行策略是否适用，你必须统计并识别包含数字 `i` 候选数的交叉行（如果 `kRC == ROW` 则为列，如果 `kRC == COL` 则为行）。由于行策略仅适用于未解出的单元格，如果你发现 `i` 解出了你检查的任何一个单元格，就必须中止 `lines()` 的执行。

要理解该算法的工作原理，请看图 9-1 中的示例。

![A978-1-4842-0995-0_9_Fig1_HTML.jpg](img/A978-1-4842-0995-0_9_Fig1_HTML.jpg)

**图 9-1.** lines-2 的一个示例

## 一个示例

和往常一样，函数的第一部分收集信息，第二部分处理信息。让我们看看当 `comb` 包含 `[0 8]`、`kRC == COL` 且 `i == 4`（并且 `n == 2`，因为这是 `lines_2()` 的一个示例）时，`lines()` 的第一部分会发生什么。

最外层循环的控制变量 `k` 依次选择每一列，而第二个循环的控制变量 `j` 则遍历该列的所有单元格。通过使用 `kRC` 来索引小向量 `kk`，你可以确定当前单元格 `(kR,kC)` 的坐标。

如果该单元格包含数字 `i` 的候选数（当 `elem[i] != 0` 时）以及其他候选数（当 `elem[0] != 1` 时），则递增单元格计数器 `n_list`，并将 `list` 中与该单元格对应的元素设置为 `TRUE`。由于 `n_list` 和 `list` 都是在进入第一个循环之前定义并初始化为零的，因此它们汇总了扫描组合中两列的结果。这就是为什么你只在第一次遇到新的交叉行时才递增 `n_list`（它用于统计交叉行）。要完全理解算法的工作原理，请跟随我们逐步更新这两个变量，观察扫描两列的过程。

你扫描的第一列是第 0 列（你扫描一列是因为在示例中 `kRC` 被设置为 `COL`，并且列 ID 为 0，因为 `comb` 被设置为 `[0 8]`），寻找数字 4（因为在示例中 `i` 被设置为 4）。第一个包含数字 4 候选数的单元格是 `(2,0)`，这导致了以下赋值：

`n_list = 1;`

`list[2] = TRUE;`

第 0 列中下一个包含数字 4 候选数的单元格是 `(5,0)`，相应的赋值是：

`n_list = 2;`

`list[5] = TRUE;`

然后你开始扫描第 8 列（列 ID 是 `comb` 中的第二个，它被设置为 `[0 8]`）。由于数字 4 的候选数只出现在第 2 行和第 5 行，因此 `n_list` 和 `list` 都保持不变。

`lines()` 的第二部分首先检查 `n_list`。对于数字 4 的列组合 `[0 8]`，`n_list` 为 2，与 `n` 匹配。这意味着 lines-2 策略适用。你只需要检查它是否会导致实际移除候选数。

作为反例，假设你查看的是列组合 `[0 7]` 而不是 `[0 8]`，那么在扫描第 7 列时，你会按如下方式设置 `n_list` 和 `list`：

处理 `(0,7)` 时：

`n_list = 3;`

`list[0] = TRUE;`

处理 `(2,7)` 时：

`n_list = 4;`

`list[0] = TRUE;`

处理 `(8,7)` 时：

`n_list = 5;`

`list[8] = TRUE;`

与组合 `[0 8]` 的情况相反，在这种情况下你会立即返回失败，因为 `n_list` 与 `n` 不同（5 而不是 2）。

要判断你是否可以移除 ID 存储在 `list` 中的交叉行（在示例中为行）内数字 `i` 的候选数，你需要遍历 `list`（使用 `jj` 循环），并且只扫描那些 `list[jj]` 为 `TRUE` 的交叉行。你将交叉行 ID 存储到 `list` 中，正是为了能够快速遍历它们。

在扫描交叉行时，你显然不希望移除属于组合中行（在示例中为列）的候选数。为了确保跳过这些单元格，你使用了标准 `string` 库中的字符搜索函数 `memchr()`。你可以这样做，因为 `comb` 是一个字符向量而不是整数向量，并且你这样做正是为了能够使用 `memchr()`。如果使用整数数组，你将需要把

`if (memchr(comb, k, n) == NULL)`

替换为

`if (k != comb[0] && k != comb[1])`

但是这样一来，行数 `n` 就会被硬编码为 2。要处理 `lines_3()` 和 `lines_4()`，你将需要类似这样的代码：

`int go_on = FALSE;`

`switch (n) {`

`case 4: go_on = (k != comb[3]);`

`case 3: go_on &= (k != comb[2]);`

`case 2: go_on &= (k != comb[0] && k != comb[1]);`

`break;`

`default:`

`printf("*** lines: programming error (%d)\n", n);`

`break;`

`}`

`if (go_on) { ...`

但这会显得不够优雅。



在继续之前需要提醒一点：当对某种方式不一致的数独网格进行操作时，`lines()` 的实现会产生不可预测的结果。例如，如果某个单元格求解后本应移除的候选数未被移除，`lines()` 就会彻底"崩溃"。但应用此策略时，你必须假设网格是一致的且干净的；否则，为了安全起见，你需要将代码编写得极其复杂，几乎无法阅读。

以下是你所分析示例的日志条目：

`lines(2): the columns 0 8 let us eliminate 4 from the rows 2 5`

`lines: removed 4 from (2,7)`

`lines: removed 4 from (5,2)`

`lines: removed 4 from (5,6)`

## 总结

本章描述了"行"策略的实现。在第 10 章中，你将学习如何实现第二级策略中的最后一个："Y-wing"。

