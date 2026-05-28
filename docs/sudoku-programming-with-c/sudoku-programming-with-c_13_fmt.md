# 13. 实现“回溯”

正如我在第 2 章中解释过的，回溯是“猜测”的一种委婉说法。当你用尽所有已知策略时，只能选择一个尚未解出的单元格，并尝试其候选数之一。如果遇到矛盾，你需要将数独网格恢复到做出任意选择之前的状态，并尝试另一个候选数——这就是回溯中“回退”的含义。

采用前几章所述分析策略的求解器程序，成功解出了 30,000 个生成谜题中的 99.85%（详见第 14-16 章），但对于剩余的 0.15%，回溯是唯一能解出谜题的方法。在 30,000 个谜题中，有 38 个需要猜测一次。在剩余的谜题中，有 6 个需要猜测两次。

西澳大利亚大学的戈登·罗伊尔维护着一个专门收录最小数独的网站（[`http://staffhome.ecm.uwa.edu.au/∼00013890/sudokumin.php`](http://staffhome.ecm.uwa.edu.au/%E2%88%BC00013890/sudokumin.php)）——即恰好包含 17 个提示数的谜题。从该网站你可以下载 49,151 个（截至 2015 年 2 月 4 日）保证有唯一解的最小数独。毫不意外，其中许多都非常困难，求解器在 1,918 个案例中不得不求助于回溯。其中最难的（见图 13-1）需要猜测八次。

![A978-1-4842-0995-0_13_Fig1_HTML.jpg](img/A978-1-4842-0995-0_13_Fig1_HTML.jpg)

图 13-1. 最难数独

在最小数独列表中，你还会发现一个可能是最难但仍可通过分析（无需猜测）解出的谜题（见图 13-2）。为了找到解，求解器应用了 32 个策略序列（非连续，且忽略清理和裸单数）：2 次裸对、3 次指向线、4 次唯一环、5 次宫线、3 次指向线，以及 15 次 XY 链。

![A978-1-4842-0995-0_13_Fig2_HTML.jpg](img/A978-1-4842-0995-0_13_Fig2_HTML.jpg)

图 13-2. 最难分析数独

清单 13-1 展示了如何实现回溯策略。

清单 13-1. backtrack.c – 未优化版本

```
/* backtrack.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/

#include <stdio.h>
#include <stdlib.h>
#include "backtrack.h"
#include "cleanup_around.h"
#include "count_solved.h"
#include "def.h"
#include "display_strats_in_clear.h"
#include "solve.h"

#define MAX_DEPTH 10

int backtrack(int depth) {
#ifdef LOG_IN_OUT
    printf("--- backtrack (%d) >>>\n", depth);
#endif

    int result = FALSE;
    char grid_backup[9][9][10];
    int done = FALSE;

    // 选择单元格
    for (int k = 0; k < 9 && !done; k++) {
        for (int j = 0; j < 9 && !done; j++) {
            if (grid[k][j][0] > 1) {
                // 处理单元格
                char *elem = grid[k][j];
                if (!silent) {
                    for (int kd = 0; kd < depth; kd++) {
                        printf("  ");
                    }
                    printf("backtrack (%d): (%d,%d) has candidates", depth, k, j);
                    for (int i = 1; i <= 9; i++) {
                        if (elem[i]) printf(" %d", i);
                    }
                    printf("\n");
                } // if (!silent..

                int n_candidates = elem[0];
                int n_failures = 0;

                for (int i = 1; i <= 9 && !done; i++) {
                    if (elem[i]) {
                        // 保存网格当前状态
                        for (int k1 = 0; k1 < 9; k1++) {
                            for (int j1 = 0; j1 < 9; j1++) {
                                for (int i1 = 0; i1 <= 9; i1++) {
                                    grid_backup[k1][j1][i1] = grid[k1][j1][i1];
                                }
                            } // for (int j1..
                        } // for (int k1..

                        // 强制一个解
                        for (int i1 = 1; i1 <= 9; i1++) {
                            elem[i1] = FALSE;
                        }
                        elem[i] = TRUE;
                        elem[0] = 1;

                        int orig_silent = silent;
                        silent = TRUE;
                        cleanup_around(k, j);

                        // 尝试解谜
                        solve();
                        silent = orig_silent;

                        // 检查结果
                        int do_restore = FALSE;
                        if (problem_found) {
                            problem_found = FALSE;
                            do_restore = TRUE;
                            n_failures++;
                            if (!silent) {
                                for (int kd = 0; kd < depth; kd++) printf("  ");
                                printf("backtrack (%d): %d unsuccessful\n", depth, i);
                            }
                        } // if (problem_found..
                        else {
                            if (!silent) {
                                for (int kd = 0; kd < depth; kd++) printf("  ");
                                printf("backtrack (%d): %d successful (%d solved)\n",
                                       depth, i, count_solved());
                                for (int kd = 0; kd < depth; kd++) printf("  ");
                                printf("backtrack (%d) strategies:", depth);
                                display_strats_in_clear();
                                printf("\n");
                            }
                            if (count_solved() == 81) {
                                strats_used[n_strats_used] = 40+depth;
                                n_strats_used++;
                                done = TRUE;
                                result = TRUE;
                            }
                            else {
                                int success = (depth < MAX_DEPTH)
                                    ? backtrack(depth + 1)
                                    : TRUE;
                                if (success) {
                                    done = TRUE;
                                    result = TRUE;
                                }
                                else {
                                    do_restore = TRUE;
                                    n_failures++;
                                }
                            }
                        } // if (problem_found.. else..

                        // 如果失败，将网格恢复到原始内容
                        if (do_restore) {
                            for (int k1 = 0; k1 < 9; k1++) {
                                for (int j1 = 0; j1 < 9; j1++) {
                                    for (int i1 = 0; i1 <= 9; i1++) {
                                        grid[k1][j1][i1] =
                                            grid_backup[k1][j1][i1];
                                    }
                                } // for (int j1..
                            } // for (int k1..
                        } // if (do_restore..
                    } // if (elem[i]..
                } // for (int i..

                // 当所有候选数都失败时，返回
                if (n_failures == n_candidates) done = TRUE;
            } // if (grid[k][j][0]..
        } // for (int j..
    } // for (int k..

#ifdef LOG_IN_OUT
    printf("<<< backtrack (%d) ---\n", depth);
#endif
    return result;
}
```

前两个`for`循环以及紧随其后的`if`语句从左上角开始扫描数独网格，并选择第一个未解出的单元格。然后，由控制变量`i`控制的`for`循环及其后的`if`语句逐一尝试候选数。

为了尝试一个候选数，`backtrack()`执行三个步骤：设置当前候选数（即由`i`标识的那个）以解出其单元格；通过执行`solve()`尝试解出修改后的谜题；并检查`solve()`是否成功找到解。如果失败，则将`i`设置为下一个候选数并再次尝试。显然，你必须在每次尝试前保存网格，并在每次失败尝试后恢复网格。

`display_strats_in_clear()`是一个小函数，将在下一节中描述。其名称已说明一切。

为了判断`solve()`是否成功，`backtrack()`检查全局变量`problem_found`是否保持为`FALSE`，以及已解出的单元格数量是否达到 81。

你只在`remove_candidate()`（见清单 3-10）中将`problem_found`设置为`TRUE`。当`remove_candidate()`从某个单元格中移除最后一个候选数时会发生这种情况。显然，如果一个单元格不能包含任何候选数，则意味着该谜题无解。也就是说，这意味着`backtrack()`选择了错误的`i`。

如果`problem_found`保持为`FALSE`，但已解出的单元格数量少于 81，则意味着一次猜测不够，`backtrack()`必须在部分解出的谜题上递归执行自身。这发生在以下代码行中：

```
int success = (depth < MAX_DEPTH)
    ? backtrack(depth + 1)
    : TRUE;
if (success) {
    done = TRUE;
    result = TRUE;
} else {
    do_restore = TRUE;
    n_failures++;
}
```

十次递归调用的限制完全是任意的。事实上，正如我在本章开头关于最难数独所说的，我见过的`depth`最高值是 8。

## display_strats_in_clear()

这是一个简单的工具函数，仅由 `backtrack()` 使用，用于将 0–3 级的策略代码转换为 `clear` 中的策略名称（参见清单 13-2）。

### 清单 13-2. display_strats_in_clear.c

```c
/* display_strats_in_clear.c
 *
 * Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */
#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "display_strats_in_clear.h"

void display_strats_in_clear() {
    for (int k = 0; k < n_strats_used; k++) {
        int level = strats_used[k] / 10;
        int k_strat = strats_used[k] - level * 10;
        printf(" '%s'", strat_all_names[level][k_strat]);
    }
    printf("\n");
}
```

## 优化

你可能会觉得，选择从第一个有多个候选数的单元格开始回溯并非最高效的选择。

为什么不选一个只有两个候选数的单元格呢？那么，其中一个必定是正确的。这没错，但请考虑，在两个选项之间做选择时，你获得的信息量肯定少于选项更多时获得的信息量。也就是说，在一对候选数中做选择，更有可能留下谜题中未解决的部分，从而迫使你进行更多的回溯。此外，谜题中可能根本不存在这样的数对。因此，`backtrack()` 需要能够在找不到数对时寻找有三个候选数的单元格，如果没有三候选数单元格则寻找有四个候选数的单元格，以此类推。这会使函数比现在更加复杂。

鉴于上述考虑，当 `backtrack()` 从具有最多候选数的单元格开始时，效果可能更好。为此，你需要替换或删除清单 13-1 中加粗高亮的代码行。优化后的版本如清单 13-3 所示，其中新代码行以粗体显示。

### 清单 13-3. backtrack.c–优化版

```c
/* backtrack.c
 *
 * Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */
#include <stdio.h>
#include <stdlib.h>
#include "backtrack.h"
#include "cleanup_around.h"
#include "count_solved.h"
#include "def.h"
#include "display_strats_in_clear.h"
#include "solve.h"

#define MAX_DEPTH 10

int backtrack(int depth) {
#ifdef LOG_IN_OUT
    printf("--- backtrack (%d) >>>\n", depth);
#endif
    int result = FALSE;
    char grid_backup[9][9][10];
    // 选择单元格
    int k;
    int j;
    {
        int max_i = -1;
        int row_max_i;
        int col_max_i;
        for (k = 0; k < 9 && max_i < 9; k++) {
            for (j = 0; j < 9 && max_i < 9; j++) {
                if (grid[k][j][0] > max_i) {
                    max_i = grid[k][j][0];
                    row_max_i = k;
                    col_max_i = j;
                }
            }
        }
        k = row_max_i;
        j = col_max_i;
    }
    // 处理单元格
    char *elem = grid[k][j];
    if (!silent) {
        for (int kd = 0; kd < depth; kd++) printf("  ");
        printf("backtrack (%d): (%d,%d) 的候选数为", depth, k, j);
        for (int i = 1; i <= 9; i++) {
            if (elem[i]) printf(" %d", i);
        }
        printf("\n");
    } // if (!silent..
    for (int i = 1; i <= 9 && !result; i++) {
        if (elem[i]) {
            // 保存网格的当前状态
            for (int k1 = 0; k1 < 9; k1++) {
                for (int j1 = 0; j1 < 9; j1++) {
                    for (int i1 = 0; i1 <= 9; i1++) {
                        grid_backup[k1][j1][i1] = grid[k1][j1][i1];
                    }
                } // for (int j1..
            } // for (int k1..
            // 强制一个解
            for (int i1 = 1; i1 <= 9; i1++) {
                elem[i1] = FALSE;
            }
            elem[i] = TRUE;
            elem[0] = 1;
            int orig_silent = silent;
            silent = TRUE;
            cleanup_around(k, j);
            // 尝试求解谜题
            solve();
            silent = orig_silent;
            // 检查结果
            if (problem_found) {
                problem_found = FALSE;
                if (!silent) {
                    for (int kd = 0; kd < depth; kd++) ("  ");
                    printf("backtrack (%d): %d 不成功\n", depth, i);
                }
            } // if (problem_found..
            else {
                if (!silent) {
                    for (int kd = 0; kd < depth; kd++) {
                        printf("  ");
                    }
                    printf("backtrack (%d): %d 成功 (%d 已解)\n",
                           depth, i, count_solved()
                    );
                    for (int kd = 0; kd < depth; kd++) printf("  ");
```

`printf("backtrack (%d) 策略:", depth);`

`display_strats_in_clear();`

`printf("\n");`

`}`

`if (count_solved() == 81) {`

`strats_used[n_strats_used] = 40 + depth;`

`n_strats_used++;`

`result = TRUE;`

`}`

`else if (depth < MAX_DEPTH) {`

`result = backtrack(depth + 1);`

`}`

`} // if (problem_found.. else..`

`// 如果不成功，将网格恢复到原始内容`

`if (!result) {`

`for (int k1 = 0; k1 < 9; k1++) {`

`for (int j1 = 0; j1 < 9; j1++) {`

`for (int i1 = 0; i1 <= 9; i1++) {`

`grid[k1][j1][i1] = grid_backup[k1][j1][i1];`

`}`

`} // for (int j1..`

`} // for (int k1..`

`} // if (do_restore..`

`} // if (elem[i]..`

`} // for (int i..`

`#ifdef LOG_IN_OUT`

`printf("<<< backtrack (%d) ---\n", depth);`

`#endif`

`return result;`

`}`

如你所见，该函数变得更简单，循环更少，控制变量也更少。同时效率也更高。

请注意，`backtrack()` 并非仅仅依靠“暴力破解”来寻找解。相反，它利用了使用分析策略的 `solve()`。100% 的暴力破解方法会尝试一个单元格中的所有可能数字，再尝试另一个单元格中的所有可能数字，依此类推，直到最终找到解。你可以非常简单地实现这种策略，但效率极低，并且需要很长时间才能找到解。此外，它也无法为你提供任何关于谜题相对难度的指示。

## 示例

作为示例，我想向你展示一个需要求解器回溯五次（即最大`depth`为 4）的数独。

在分析策略发挥作用后，部分求解的谜题如图 13-3 所示，其中已解出 24 个单元格。

![A978-1-4842-0995-0_13_Fig3_HTML.jpg](img/A978-1-4842-0995-0_13_Fig3_HTML.jpg)

图 13-3.

一个困难数独——1

清单 13-4 展示了回溯日志。

清单 13-4. 回溯日志

```
backtrack (0): (6,3) has candidates 2 4 5 7 8 9
backtrack (0): 2 successful (27 solved)
backtrack (0) strategies:none
backtrack (1): (4,7) has candidates 3 4 5 6 7
backtrack (1): 3 unsuccessful
backtrack (1): 4 successful (30 solved)
backtrack (1) strategies:none
backtrack (2): (7,5) has candidates 3 5 6 8 9
backtrack (2): 3 successful (31 solved)
backtrack (2) strategies:none
backtrack (3): (8,1) has candidates 2 5 6 8 9
backtrack (3): 2 unsuccessful
backtrack (3): 5 successful (34 solved)
backtrack (3) strategies:none
backtrack (4): (0,2) has candidates 2 4 6 8
backtrack (4): 2 unsuccessful
backtrack (4): 4 unsuccessful
backtrack (4): 6 unsuccessful
backtrack (4): 8 unsuccessful
backtrack (3): 6 unsuccessful
backtrack (3): 8 unsuccessful
backtrack (3): 9 unsuccessful
backtrack (2): 5 unsuccessful
backtrack (2): 6 unsuccessful
backtrack (2): 8 unsuccessful
backtrack (2): 9 unsuccessful
backtrack (1): 5 unsuccessful
backtrack (1): 6 unsuccessful
backtrack (1): 7 unsuccessful
backtrack (0): 4 successful (26 solved)
backtrack (0) strategies:none
backtrack (1): (7,5) has candidates 2 3 5 6 8 9
backtrack (1): 2 unsuccessful
backtrack (1): 3 successful (27 solved)
backtrack (1) strategies:none
backtrack (2): (8,5) has candidates 1 2 5 6 8 9
backtrack (2): 1 successful (36 solved)
backtrack (2) strategies:none
backtrack (3): (4,7) has candidates 3 4 5 6 7
backtrack (3): 3 unsuccessful
backtrack (3): 4 unsuccessful
backtrack (3): 5 unsuccessful
backtrack (3): 6 unsuccessful
backtrack (3): 7 unsuccessful
backtrack (2): 2 unsuccessful
backtrack (2): 5 unsuccessful
backtrack (2): 6 unsuccessful
backtrack (2): 8 successful (32 solved)
backtrack (2) strategies:none
backtrack (3): (5,3) has candidates 1 2 5 7 9
backtrack (3): 1 unsuccessful
backtrack (3): 2 unsuccessful
backtrack (3): 5 unsuccessful
backtrack (3): 7 unsuccessful
backtrack (3): 9 unsuccessful
backtrack (2): 9 unsuccessful
backtrack (1): 5 successful (81 solved)
backtrack (1) strategies:none
sudoku: the final grid contains 81 solved cells
```

让我们跟随前几次迭代。`backtrack()` 选择从 `(6,3)` 开始工作，因为它是找到的第一个具有最多候选数（六个）的单元格。为了尝试解出该单元格，`backtrack()` 将其设为 2，这是该单元格中最低的候选数（选择其他候选数没有理由）。日志报告说，`solve()` 通过清理 `(6,3)` 周围的候选数移除了部分候选数，但无法应用任何其他策略（因此显示 `strategy:none`）。这使得谜题解出了 27 个单元格，如图 13-4 所示，其中更新的单元格以灰色标记。

![A978-1-4842-0995-0_13_Fig4_HTML.jpg](img/A978-1-4842-0995-0_13_Fig4_HTML.jpg)

图 13-4.

一个困难数独——2

由于已解出的单元格数量少于 81，`backtrack()` 递归地执行自身。此时没有更多具有六个候选数的单元格，第一个具有五个候选数的单元格是 `(4,7)`。第一个可能的数字是 3，但尝试失败。要了解这是如何发生的，你可以在 `backtrack.c` 中插入两行代码，之后在运行求解器后再将其移除。

第一行代码是

```c
if (depth == 1 && i == 3 && k == 4 && j == 7) silent = FALSE;
```

你应该将其插入到语句

`solve();`

之前。这将使策略在回溯期间生成日志条目，而通常情况下不会如此。

第二行代码会中止求解器。

`if (depth == 1 && i == 3 && k == 4 && j == 7) exit(0);`

并且应紧跟在注释

`// 如果不成功，则将网格恢复为原始内容`

之前。

你得到的是一个日志，其相关部分如清单 13-5 所示。其中加粗的两行也是在清单 13-4 中高亮显示的行。

清单 13-5\. 回溯时错误选择的日志

```
backtrack (1): (4,7) has candidates 3 4 5 6 7
unique_unit: 2 in (2,7) is unique within the row
unique_unit: removed 4 from (2,7)
unique_unit: removed 7 from (2,7)
cleanup_unit [column of (2,7)]: removed 2 from (7,7)
cleanup_unit [column of (2,7)]: removed 2 from (8,7)
unique_unit: 2 in (5,1) is unique within the box
unique_unit: removed 7 from (5,1)
unique_unit: removed 8 from (5,1)
unique_unit: removed 9 from (5,1)
cleanup_unit [column of (5,1)]: removed 2 from (8,1)
unique_unit: 2 in (7,6) is unique within the column
unique_unit: removed 6 from (7,6)
unique_unit: removed 8 from (7,6)
cleanup_unit [row of (7,6)]: removed 2 from (7,0)
unique_unit: 2 in (8,0) is unique within the box
unique_unit: removed 5 from (8,0)
unique_unit: removed 9 from (8,0)
unique_unit: 9 in (4,0) is unique within the box
unique_unit: removed 7 from (4,0)
cleanup_unit [row of (4,0)]: removed 9 from (4,3)
cleanup_unit [row of (4,0)]: removed 9 from (4,5)
cleanup_unit [column of (4,0)]: removed 9 from (7,0)
cleanup_unit [row of (7,0)]: removed 5 from (7,3)
cleanup_unit [row of (7,0)]: removed 5 from (7,4)
cleanup_unit [row of (7,0)]: removed 5 from (7,5)
cleanup_unit [row of (7,0)]: removed 5 from (7,7)
cleanup_unit [column of (7,0)]: removed 5 from (1,0)
cleanup_unit [box of (7,0)]: removed 5 from (6,1)
cleanup_unit [box of (7,0)]: removed 5 from (8,1)
unique_unit: 8 in (5,6) is unique within the column
unique_unit: removed 1 from (5,6)
unique_unit: removed 7 from (5,6)
cleanup_unit [row of (5,6)]: removed 8 from (5,7)
cleanup_unit [box of (5,6)]: removed 8 from (3,7)
unique_unit: 5 in (0,1) is unique within the box
unique_unit: removed 8 from (0,1)
cleanup_unit [row of (0,1)]: removed 5 from (0,3)
cleanup_unit [row of (0,1)]: removed 5 from (0,4)
unique_unit: 1 in (1,6) is unique within the column
unique_unit: removed 4 from (1,6)
unique_unit: removed 7 from (1,6)
cleanup_unit [row of (1,6)]: removed 1 from (1,3)
cleanup_unit [row of (1,6)]: removed 1 from (1,5)
cleanup_unit [box of (1,6)]: removed 1 from (2,8)
unique_unit: 8 in (0,3) is unique within the row
unique_unit: removed 4 from (0,3)
cleanup_unit [column of (0,3)]: removed 8 from (7,3)
cleanup_unit [row of (7,3)]: removed 9 from (7,4)
cleanup_unit [row of (7,3)]: removed 9 from (7,5)
cleanup_unit [column of (7,3)]: removed 9 from (1,3)
cleanup_unit [column of (7,3)]: removed 9 from (5,3)
cleanup_unit [column of (7,3)]: removed 9 from (8,3)
cleanup_unit [box of (7,3)]: removed 9 from (6,5)
cleanup_unit [box of (7,3)]: removed 9 from (8,4)
cleanup_unit [box of (7,3)]: removed 9 from (8,5)
cleanup_unit [column of (0,3)]: removed 8 from (8,3)
cleanup_unit [box of (0,3)]: removed 8 from (2,5)
unique_unit: 9 in (1,5) is unique within the row
unique_unit: removed 5 from (1,5)
unique_unit: 5 in (1,3) is unique within the box
unique_unit: removed 4 from (1,3)
cleanup_unit [column of (1,3)]: removed 5 from (4,3)
cleanup_unit [row of (4,3)]: removed 7 from (4,6)
cleanup_unit [row of (4,6)]: removed 6 from (4,5)
cleanup_unit [column of (4,5)]: removed 5 from (6,5)
cleanup_unit [row of (6,5)]: removed 6 from (6,1)
cleanup_unit [row of (6,1)]: removed 9 from (6,8)
cleanup_unit [column of (6,1)]: removed 9 from (8,1)
cleanup_unit [row of (8,1)]: removed 6 from (8,4)
cleanup_unit [row of (8,1)]: removed 6 from (8,5)
cleanup_unit [row of (8,1)]: removed 6 from (8,7)
cleanup_unit [row of (8,1)]: removed 6 from (8,8)
cleanup_unit [row of (6,5)]: removed 6 from (6,6)
cleanup_unit [row of (6,6)]: removed 4 from (6,8)
cleanup_unit [column of (6,6)]: removed 4 from (0,6)
```



`cleanup_unit [row of (0,6)]: removed 6 from (0,8)`

`cleanup_unit [column of (0,6)]: removed 6 from (4,6)`

`*** No candidates left in (4,6)`

`strategy: after 'unique-loop' the grid contains 53 solved cells`

`backtrack (1): 3 unsuccessful`

当 `remove_candidate()` 记录“`no candidates left in (4,6)`”时，它还会将变量 `problem_found` 设置为 `TRUE`。这导致 `backtrack()` 记录 3 不成功，并尝试 4。这发生在 `depth` 1。当达到 `depth` 4 时，单元格 `(0,2)` 的所有四个候选数都失败。这意味着该数独无解，`backtrack()` 必须返回到 `depth` 3 并尝试下一个可用的候选数。当 `depth` 3、2 和 1 的所有候选数也都无法提供解时，`backtrack()` 返回到 `depth` 0 并尝试单元格 `(6,3)` 的第二个候选数（即 4）。当 `backtrack()` 到达 `depth` 3 时，它发现 `(4,7)` 中的所有候选数都失败。它会不断在深度上上下移动，直到成功解出所有 81 个单元格。

事实证明，求解器只需要两次猜测就能解出这个谜题，如表 13-1 所示。

表 13-1. 求解猜测

| `Depth` | 单元格 | 数字 |
| --- | --- | --- |
| 0 | `(6,3)` | 4 |
| 1 | `(7,5)` | 5 |

## 总结

本章讲述了如何解决无法通过分析求解的谜题。你现在知道了计算机程序如何解决所有谜题，即使它需要借助猜测。在第 14 章中，你将学习当有数千个（或更多）谜题需要求解时该怎么做。

