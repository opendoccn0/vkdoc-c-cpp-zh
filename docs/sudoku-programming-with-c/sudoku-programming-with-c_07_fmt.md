# 7. 实现“宫行/宫列”

与大多数策略一样，你使用两个函数来实现“宫行/宫列”：一个通用函数，符合 `def.h` 中定义的 `f_ptr_t` 类型；另一个函数用于处理单个单元。通用函数 `box_line()`（参见清单 7-1）对数独的每一行和每一列执行 `box_line_unit()`（参见清单 7-2 和 7-3）。

## box_line( )

`box_line()` 非常直观，但请注意，它向 `box_line_unit()` 传递了一个标志，以区分行和列。这实际上并非严格必要，但它能使日志条目更清晰。

清单 7-1. box_line.c

```c
/* box_line.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/

#include <stdio.h>
#include <stdlib.h>
#include "box_line.h"
#include "box_line_unit.h"
#include "def.h"

int box_line() {
#ifdef LOG_IN_OUT
    printf("--- box_line >>>\n");
#endif

    int result = FALSE;
    for (int k = 0; k < 9  &&  !result; k++) {
        if (box_line_unit(ROW, row[k])  ||  box_line_unit(COL, col[k])) {
            result = TRUE;
        }
    }

#ifdef LOG_IN_OUT
    printf("<<< box_line ---\n");
#endif

    return result;
}
```

## box_line_unit( )

与许多其他策略一样，`box_line_unit()` 也包含两个 `for` 循环：一个用于收集信息（见代码清单 7-2），另一个用于进行分析（见代码清单 7-3）。

代码清单 7-2. box_line_unit.c——第 1 部分

```c
/* box_line_unit.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/

#include <stdio.h>
#include <stdlib.h>
#include "box_line_unit.h"
#include "cleanup_around.h"
#include "def.h"
#include "remove_candidate.h"

int box_line_unit(int row_col, char line[9][2]) {
#ifdef LOG_IN_OUT
    printf("--- box_line_unit (%s) >>>\n", unit_names[row_col]);
#endif

    int result = FALSE;
    int b[10];
    for (int i = 0; i < 10; i++) { b[i] = -1; }
    int rc[10];

    for (int j1 = 0; j1 < 9; j1++) {
        int kR = line[j1][ROW];
        int kC = line[j1][COL];
        char *elem = grid[kR][kC];
        if (elem[0] > 1) {
            for (int i = 1; i <= 9; i++) {
                if (elem[i] != FALSE) {
                    int kB = kR/3*3 + kC/3;
                    if (b[i] == -1) {
                        b[i] = kB;
                        rc[i] = (row_col == ROW) ? kR : kC;
                    }
                    else if (b[i] != kB) {
                        b[i] = -2;
                    }
                } // if (elem[i]..
            } // for (int i..
        } // if (elem[0]..
    } // for (int j1..
```

你将信息收集到两个向量中，每个数字候选对应一个元素：`b`（初始化为 -1）存储每个候选所在的宫格 ID。`rc` 存储该候选在行（或列）中的单元格索引——即，如果单元是行，则为列 ID；如果单元是列，则为行 ID。像往常一样，要理解算法，请查看图 7-1 中的示例。

![A978-1-4842-0995-0_7_Fig1_HTML.jpg](img/A978-1-4842-0995-0_7_Fig1_HTML.jpg)

图 7-1.

宫格-行列交互示例

如果你查看第 3 行，会发现数字 3 的所有候选都在宫格 4 中。因此，由于第 3 行必须包含数字 3，这意味着宫格 4 中数字 3 的其他三个候选（即单元格 `(4,3)`、`(4,4)` 和 `(4,5)` 中的候选）都可以被移除。

当代码清单 7-2 中的大 `for` 循环执行时，它会遍历第 3 行的所有单元格。在忽略前四个已求解的单元格后，它到达 `(3,4)`。然后，在检查每个数字候选对应的 `b` 元素是否仍为 -1 之后，它进行以下赋值，每个在单元格 `(3,4)` 中找到的候选对应两个赋值：

`b[1] = 4;   // 宫格 ID`
`rc[1] = 4;  // 列 ID`
`b[3] = 4;`
`rc[3] = 4;`
`b[6] = 4;`
`rc[6] = 4;`

当处理 `(3,5)` 时，这两个向量保持不变，因为尽管这三个数字对应的 `b` 元素不再是 -1，但它们包含的宫格 ID 与之前处理的单元格 `(3,4)` 相同。

但是，当你处理 `(3,6)` 时，宫格 ID 是 5——即，与 `b[1]` 和 `b[6]` 中为在 `(3,6)` 找到的数字 1 和 6 存储的值不同。因此，`b[1]` 和 `b[6]` 被设置为 -2。

你忽略 `(3,7)` 和 `(3,8)`，因为它们已经求解。

扫描结束时，第 3 行的两个向量如下所示：

```
0   1   2   3   4   5   6   7   8   9
b:  -1  -2  -1   4  -1  -1  -2  -1  -1  -1
rc: -1   4  -1   4  -1  -1   4  -1  -1  -1
```

你可以看到，只有与数字 3 关联的 `b` 元素是非负的。当 `box_line()` 扫描第 8 列时，也会发生类似的情况。

```
0   1   2   3   4   5   6   7   8   9
b:  -1  -2   5  -2  -1  -1  -2  -1  -1  -1
rc: -1   1   4   0  -1  -1   0  -1  -1  -1
```

在这种情况下，`b` 的非负元素是与数字 2 关联的那个。请注意，一行中可能有多个数字在 `b` 中具有非负元素。例如，如果 `(4,8)` 中没有数字 3 的候选，那么 `b[3]` 将保持设置为 2，而不是被覆盖为 -2。但这次扫描并未发生，因为 `box_line()` 在前一次扫描导致移除 `(4,3)`、`(4,4)` 和 `(4,5)` 中的 3 之后返回了。

代码清单 7-3. box_line_unit.c——第 2 部分

```c
    for (int i = 1; i <= 9; i++) {
        if (b[i] >= 0) {
            int log_printed = FALSE;
            int kB = b[i];
            int kL = rc[i];

            for (int kE = 0; kE < 9; kE++) {
                int kR = box[kB][kE][ROW];
                int kC = box[kB][kE][COL];
                int kRC = (row_col == ROW) ? kR : kC;

                if (kRC != kL) {
                    char *elem = grid[kR][kC];
                    if (elem[i] != FALSE) {
                        result = TRUE;
#ifdef LOG_BOX_LINE
                        if (!log_printed && !silent) {
                            printf("box_line_unit: all candidates "
                                   "for %d of %s %d are in box %d\n",
                                   i, unit_names[row_col], kL, kB);
                            log_printed = TRUE;
                        }
#endif
                        remove_candidate("box_line_unit",
                                         i, kR, kC);
```

```
if (grid[kR][kC][0] == 1) {
    cleanup_around(kR, kC);
}
} // if (elem[i]..
} // if (kRC..
} // for (int kE..
} // if (b[i]..
} // for (int i..
#ifdef LOG_IN_OUT
printf("<<< box_line_unit (%s) ---\n",
    unit_names[row_col]
);
#endif
return result;
}
```

当代码清单 7-3 中的大 for 循环执行时，你忽略`b`中除大于或等于零的元素之外的所有元素。然后，你遍历由`b[i]`给出的宫格 ID 对应的所有元素，并移除所有列 ID（或行 ID）与`rc[i]`中保存的值不同的`i`的候选。

在示例中，执行`box_line()`会产生以下日志条目：

```
box_line_unit: all candidates for 3 of row 3 are in box 4
box_line_unit: removed 3 from (4,3)
box_line_unit: removed 3 from (4,4)
box_line_unit: removed 3 from (4,5)
```

随后是：

```
box_line_unit: all candidates for 2 of column 8 are in box 5
box_line_unit: removed 2 from (4,7)
box_line_unit: removed 2 from (5,7)
```

当`box_line()`在唯一候选、显式数对和隐式数对策略未能移除任何候选后，第二次成功执行时，会发生上述情况。

## 本章小结

本章解释了如何实现宫格-行列交互策略。第 8 章 描述了一个类似策略的实现：行列-宫格交互，这是第 1 级策略中的最后一个。