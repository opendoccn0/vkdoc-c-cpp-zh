# 6. 实现“隐藏”策略

两种“隐藏”策略，即隐藏数对和隐藏三数组，具有相同的总体设计：首先，它们构建包含每个候选数字的单元格列表；然后，分析这些列表，查看其中是否隐藏着数对或三数组。

与第 5 章中描述的裸数策略一样，你使用两个函数来实现每个隐藏策略：一个函数将策略应用于一个单元，另一个函数为数独的每一行、每一列和每一个宫执行该单元函数。同样，与裸数策略一样，你会发现用于数对和三数组的两个通用函数（代码清单 6-1 和 6-2）几乎完全相同。

## 代码清单 6-1. `hidden_pair.c`

```c
/* hidden_pair.c
 *
 * Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */

#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "hidden_pair.h"
#include "hidden_pair_unit.h"

int hidden_pair() {
#ifdef LOG_IN_OUT
  printf("--- hidden_pair >>>\n");
#endif
  int result = FALSE;
  for (int k = 0; k < 9  &&  !result; k++) {
    if (   hidden_pair_unit("row", row[k])
        || hidden_pair_unit("column", col[k])
        || hidden_pair_unit("box", box[k])
        ) {
      result = TRUE;
    }
  }
#ifdef LOG_IN_OUT
  printf("<<< hidden_pair ---\n");
#endif
  return result;
}
```

## 代码清单 6-2. `hidden_triple.c`

```c
/* hidden_triple.c
 *
 * Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */

#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "hidden_triple.h"
#include "hidden_triple_unit.h"

int hidden_triple() {
#ifdef LOG_IN_OUT
  printf("--- hidden_triple >>>\n");
#endif
  int result = FALSE;
  for (int k = 0; k < 9  &&  !result; k++) {
    if (   hidden_triple_unit("row", row[k])
        || hidden_triple_unit("column", col[k])
        || hidden_triple_unit("box", box[k])
        ) {
      result = TRUE;
    }
  }
#ifdef LOG_IN_OUT
  printf("<<< hidden_triple ---\n");
#endif
  return result;
}
```

## `hidden_pair_unit()` 函数

`hidden_pair_unit()` 的第一部分（参见代码清单 6-3）为每个候选数构建了单元格坐标列表。

## 代码清单 6-3. `hidden_pair_unit.c` – 第 1 部分

```c
/* hidden_pair_unit.c
 *
 * Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */

#include <stdio.h>
#include <stdlib.h>
#include "cleanup_around.h"
#include "def.h"
#include "hidden_pair_unit.h"
#include "remove_candidate.h"

int hidden_pair_unit(char *what, char unit[9][2]) {
#ifdef LOG_IN_OUT
  printf("--- hidden_pair_unit (%s) >>>\n", what);
#endif
  int result = FALSE;
  int n[10] = {0};
  int coords[10][2][2];

  for (int j1 = 0; j1 < 9; j1++) {
    int kR = unit[j1][ROW];
    int kC = unit[j1][COL];
    char *elem = grid[kR][kC];
    if (elem[0] > 1) {
      for (int i = 1; i <= 9; i++) {
        if (elem[i] != FALSE) {
          if (n[i] < 2) {
            coords[i][n[i]][ROW] = kR;
            coords[i][n[i]][COL] = kC;
          }
          n[i]++;
        } // if (elem[i]..
      } // for (int i..
    } // if (elem[0]..
  } // for (int j1..
```

数组 `coords` 存储包含每个候选数的单元格的行和列 ID，而向量 `n` 则对这些单元格进行计数。为了更清晰，请参考图 6-1 中的示例。

![A978-1-4842-0995-0_6_Fig1_HTML.jpg](img/A978-1-4842-0995-0_6_Fig1_HTML.jpg)
图 6-1. 包含隐藏数对的宫

你处理的第一个单元格是 `(6,3)`。它会产生以下赋值：

```c
coords[3][0][0] = 6;
coords[3][0][1] = 3;
n[3] = 1;
coords[5][0][0] = 6;
coords[5][0][1] = 3;
n[5] = 1;
coords[6][0][0] = 6;
coords[6][0][1] = 3;
n[6] = 1;
```

也就是说，`(6,3)` 的坐标被保存到了它所包含的三个候选数中。`(6,4)` 被跳过，而 `(6,5)` 则产生以下赋值：

```c
coords[3][1][0] = 6;
coords[3][1][1] = 5;
n[3] = 2;
coords[6][1][0] = 6;
coords[6][1][1] = 5;
n[6] = 2;
```

现在，当你处理 `(7,3)` 时，情况就不同了。

```c
n[3] = 3;
coords[5][1][0] = 7;
coords[5][1][1] = 3;
n[5] = 2;
n[6] = 3;
coords[8][0][0] = 7;
coords[8][0][1] = 3;
n[8] = 1;
```

`coords` 只为两个单元格的坐标预留了空间，而候选数 3 和 6 此前已经出现过两次。因此，尽管你递增了包含候选数 3 和 6 的单元格计数器，但并未保存这些单元格的坐标。

当你处理 `(7,4)` 时，这种情况再次发生。

```c
n[3] = 4;
n[5] = 3;
```

你跳过 `(7,5)`，在处理 `(8,3)` 时，你进行了以下赋值：

```c
n[3] = 5;
n[5] = 4;
n[6] = 4;
coords[7][0][0] = 8;
coords[7][0][1] = 3;
n[7] = 1;
coords[8][1][0] = 8;
coords[8][1][1] = 3;
n[8] = 2;
coords[9][0][0] = 8;
coords[9][0][1] = 3;
n[9] = 1;
```

你跳过 `(8,4)`，然后通过处理 `(8,5)` 完成该单元。

```c
n[3] = 6;
n[6] = 5;
coords[7][1][0] = 8;
coords[7][1][1] = 5;
n[7] = 2;
n[8] = 3;
coords[9][1][0] = 8;
coords[9][1][1] = 5;
```

`n[9] = 2;`

图 6-2 总结了赋值的最终结果。

![A978-1-4842-0995-0_6_Fig2_HTML.jpg](img/A978-1-4842-0995-0_6_Fig2_HTML.jpg)

图 6-2. 按候选数列出单元格

尽管该表显示了所有未解数字的两个单元格坐标，但只有 7 和 9 出现在两个单元格中，因为只有它们的 `n` 等于 2。此外，由于它们出现在相同的两个单元格中，它们形成了两个数对。如果它们是这两个单元格中仅有的两个候选数，那么它们就是显性数对，但正如你所知，`(8,3)` 和 `(8,5)` 还包含其他候选数，因此它们是隐藏数对。

顺便提一下，在这个列表中，`n` 永远不会是 1，因为在求解器尝试使用隐藏数对时，唯一数法已经移除了所有只出现一次的候选数。

现在，你只需要看看 `hidden_pair_unit()` 是如何得出相同结论的，以及得出结论后会发生什么。为此，你需要参考代码清单 6-4。

### 代码清单 6-4. `hidden_pair_unit.c` – 第 2 部分

```
for (int i = 1; i <= 9; i++) {
    if (n[i] == 2) {
        int log_printed = FALSE;
        for (int ii = i+1; ii <= 9; ii++) {
            if (n[ii] == 2
            && coords[i][0][ROW] == coords[ii][0][ROW]
            && coords[i][0][COL] == coords[ii][0][COL]
            && coords[i][1][ROW] == coords[ii][1][ROW]
            && coords[i][1][COL] == coords[ii][1][COL]
            ) {
                for (int kCell = 0; kCell < 2; kCell++) {
                    int kR = coords[i][kCell][ROW];
                    int kC = coords[i][kCell][COL];
                    char *elem = grid[kR][kC];
                    if (elem[0] > 2) {
                        result = TRUE;
#ifdef LOG_HIDDEN_PAIR
                        if (log_printed == FALSE && !silent) {
                            printf("hidden_pair_unit: %d and %d"
                            " are only in (%d,%d) and "
                            "(%d,%d) of the same %s\n",
                            i, ii, coords[i][0][0],
                            coords[i][0][1],
                            coords[i][1][0],
                            coords[i][1][1], what
                            );
                            log_printed = TRUE;
                        }
#endif
                        for (int iii = 1; iii <= 9; iii++) {
                            if (    elem[iii] != FALSE
                            && i != iii
                            && ii != iii
                            ) {
                                remove_candidate("hidden_pair_unit",
                                    iii, kR, kC
                                );
                            }
                        }
                    } // if (elem[0]..
                } // for (int kCell..
            } // if (n[ii]..
        } // for (int ii..
    } // if (n[i]..
} // for (int i..
```

最外层的 `for` 循环，使用控制变量 `i`，遍历所有数字，而紧接在循环内部的 `if` 语句将处理范围限制在恰好出现在两个单元格中的候选数上。使用控制变量 `ii` 的 `for` 循环确保 `i` 和 `ii` 共同构成所有理论上的可能数对，但同样，你只考虑那些恰好出现在两个单元格中的 `ii`。不过，第二个 `if` 做了更多的事情：它检查 `i` 和 `ii` 出现的单元格的坐标是否完全相同。因此，如果第二个 `if` 条件成立，你就知道找到了一个双候选数对。

剩下唯一要做的事情就是检查包含你数对的两个单元格是否还包含其他候选数，然后你就可以移除这些候选数（如果不包含，你找到的是显性数对，而不是隐藏数对）。你通过检查两个单元格（由 `kCell` 的值索引）各自的 `elem[0]` 是否大于 2 来完成此操作。

以图 6-1 中的示例为例，结果是我们可以从 `(8,3)` 中消除候选数 3、5、6 和 8，并从 `(8,5)` 中消除候选数 3、6 和 8。日志条目非常令人满意。

```
hidden_pair_unit: 7 and 9 are only in (8,3) and (8,5) of the same box
hidden_pair_unit: removed 3 from (8,3)
hidden_pair_unit: removed 5 from (8,3)
hidden_pair_unit: removed 6 from (8,3)
hidden_pair_unit: removed 8 from (8,3)
hidden_pair_unit: removed 3 from (8,5)
hidden_pair_unit: removed 6 from (8,5)
hidden_pair_unit: removed 8 from (8,5)
```

你肯定已经注意到，每当需要访问数独网格时，你都会使用一个名为 `elem` 的变量（代表“元素”）。实际上，这样做并没有强制性的理由。例如，你可以将代码清单 6-4 中加粗的三个语句替换为以下两个：

```
if (grid[kR][kC][0] > 2) {
...
if (grid[kR][kC][iii] != FALSE && i != iii && ii != iii) {
```

但是 `elem` 使代码更具可读性。同样的考虑也适用于 `kR` 和 `kC`，它们并非绝对必要。实际上，一些程序员可能会发现，通过用 `elem` 来“隐藏” `grid[kR][kC]`，反而使代码的可读性变差。归根结底，这只是个人品味问题。

## `hidden_triple_unit()`

`hidden_triple_unit()` 与 `hidden_pair_unit()` 的唯一显著区别在于，在 `hidden_triple_unit()` 中（参见清单 6-5），你需要寻找三个候选数的三元组，而不是两个候选数的二元组。

### 清单 6-5. `hidden_triple_unit.c`

```
/* hidden_triple_unit.c
 *
 * Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */
#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "hidden_triple_unit.h"
#include "remove_candidate.h"

int hidden_triple_unit(char *what, char unit[9][2]) {
#ifdef LOG_IN_OUT
  printf("--- hidden_triple_unit (%s) >>>\n", what);
#endif
  int result = FALSE;
  int n[10] = {0};
  int coords[10][3][2];
  for (int j1 = 0; j1 < 9; j1++) {
    int kR = unit[j1][ROW];
    int kC = unit[j1][COL];
    char *elem = grid[kR][kC];
    if (elem[0] > 1) {
      for (int i = 1; i <= 9; i++) {
        if (elem[i] != FALSE) {
          if (n[i] < 3) {
            coords[i][n[i]][ROW] = kR;
            coords[i][n[i]][COL] = kC;
          }
          n[i]++;
        } // if (elem[i]..
      } // for (int i..
    } // if (elem[0]..
  } // for (int j1..
```

```
for (int i1 = 1; i1 <= 9; i1++) {

    if (n[i1] == 3) {

      int log_printed = FALSE;

      for (int i2 = i1+1; i2 <= 9; i2++) {

        if (

             n[i2] == 3

          && coords[i1][0][ROW] == coords[i2][0][ROW]

          && coords[i1][0][COL] == coords[i2][0][COL]

          && coords[i1][1][ROW] == coords[i2][1][ROW]

          && coords[i1][1][COL] == coords[i2][1][COL]

          && coords[i1][2][ROW] == coords[i2][2][ROW]

          && coords[i1][2][COL] == coords[i2][2][COL]

           ) {

          for (int i3 = i2+1; i3 <= 9; i3++) {

            if (

              n[i3] == 3

           && coords[i1][0][ROW] == coords[i3][0][ROW]

           && coords[i1][0][COL] == coords[i3][0][COL]

           && coords[i1][1][ROW] == coords[i3][1][ROW]

           && coords[i1][1][COL] == coords[i3][1][COL]

           && coords[i1][2][ROW] == coords[i3][2][ROW]

           && coords[i1][2][COL] == coords[i3][2][COL]

                 ) {

              for (int kCell = 0;

                   kCell < 3;

                   kCell++

                   ) {

                int kRow = coords[i1][kCell][ROW];

                int kCol = coords[i1][kCell][COL];

                char *elem = grid[kRow][kCol];

                if (elem[0] > 3) {

                  result = TRUE;

#ifdef LOG_HIDDEN_TRIPLE

                  if (    log_printed == FALSE

                        && !silent

                       ) {

                    printf("hidden_triple_unit: %d, "

                           "%d, and %d are only in "

                           "(%d,%d), (%d,%d), and "

                           "(%d,%d) of the same"

                           "%s\n", i1, i2, i3,

                           coords[i1][0][0],

                           coords[i1][0][1],

                           coords[i1][1][0],

                           coords[i1][1][1],

                           coords[i1][2][0],

                           coords[i1][2][1], what

                           );

                    log_printed = TRUE;

                    }

#endif

                  for (int ki = 1; ki <= 9; ki++) {

                    if (    elem[ki]

                         && ki != i1

                         && ki != i2

                         && ki != i3

                         ) {

                      remove_candidate(

                            "hidden_triple_unit",

                            ki,

                            kRow, kCol

                            );

                      }

                    }

                  } // if (elem[0]..

                } // for (int kCell..

              } // if (n[i3]..

            } // for (int i3..

          } // if (n[i2]..

        } // for (int i2..

      } // if (n[i1]..

    } // for (int i1..

#ifdef LOG_IN_OUT

  printf("<<< hidden_triple_unit (%s) ---\n", what);

#endif

  return result;

  }
```

第一个循环用于列出每个数字所在的单元格，它与 `hidden_pair_unit()` 中对应的循环几乎相同。唯一的区别在于，你保存的是前三个单元格的坐标，而不是前两个。

在该函数的第二部分，区别在于你需要寻找所有可能的数字三元组，而不是所有可能的数字二元组。因此，你需要将由 `i` 和 `ii` 控制的两个 `for` 循环替换为由 `i1`、`i2` 和 `i3` 控制的三个循环。这也意味着，你不再是比较两个数字的两个单元格的坐标（`[i][0]` 与 `[ii][0]` 以及 `[i][1]` 与 `[ii][1]`），而是需要比较三个数字的三个单元格的坐标（`[i1][0]` 与 `[i2][0]` 和 `[i3][0]`；`[i1][1]` 与 `[i2][1]` 和 `[i3][1]`；以及 `[i1][2]` 与 `[i2][2]` 和 `[i3][2]`）。

此外，显然，你需要相应地扩展日志条目。

## 本章小结

在本章中，你学习了如何实现隐性策略；在第 7 章中，你将学习另一种第 1 级策略：宫行/宫列。