# 4. 实现“唯一”策略

“唯一”策略用于寻找某个单元内唯一的候选数。当同一数字的其他所有候选数都从该单元中被移除时，就会出现这种情况（见图 4-1）。

![A978-1-4842-0995-0_4_Fig1_HTML.jpg](img/A978-1-4842-0995-0_4_Fig1_HTML.jpg)
图 4-1. 行内的“唯一”情况

如果求解器在应用其他策略时，恰好从图 4-1 的单元格 7 和 8 中移除了数字 5 的候选数，那么单元格 4 中的数字 5 就成为了该行内的唯一候选数，因此，单元格 4 中数字 4 和 8 的候选数可以被移除。

为了保持一致性，这个策略本应命名为“隐性唯一数”，但我一开始用了“唯一”这个名字，后来实在不想重命名所有模块和对该策略的引用了。不过，这其实无关紧要。

要实现该策略，你需要三个相互调用的函数：`unique_loop()`、`unique()` 和 `unique_unit()`。以下各节将从最内层的函数开始逐一介绍。

## `unique_unit()`

这是完成所有实际工作的地方。它检查一个单元内是否存在唯一候选数（见清单 4-1）。

清单 4-1. `unique_unit.c`

```c
/* unique_unit.c
 *
 * Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */

#include <stdio.h>
#include <stdlib.h>
#include "cleanup_around.h"
#include "def.h"
#include "remove_candidate.h"
#include "unique_unit.h"

int unique_unit(char *what, char unit[9][2]) {
#ifdef LOG_IN_OUT
    printf("--- unique_unit (%s) >>>\n", what);
#endif
    int result = FALSE;
    int r[10];
    for (int i = 0; i < 10; i++) { r[i] = -1; }
    int c[10];
    for (int j1 = 0; j1 < 9; j1++) {
        int kR = unit[j1][0];
        int kC = unit[j1][1];
        char *elem = grid[kR][kC];
        if (elem[0] > 1) {
            for (int i = 1; i <= 9; i++) {
                if (elem[i] != FALSE) {
                    if (r[i] == -1) {
                        r[i] = kR;
                        c[i] = kC;
                    } else {
                        r[i] = -2;
                    }
                } // if (elem[i]..
            } // for (int i..
        } // if (elem[0]..
    } // for (int j1..
    for (int i = 1; i <= 9 && !problem_found; i++) {
        if (r[i] >= 0) {
            result = TRUE;
            int kR = r[i];
            int kC = c[i];
#ifdef LOG_UNIQUE
            if (!silent) {
                printf("unique_unit: %d in (%d,%d) is unique"
                       " within the %s\n", i, kR, kC, what
                );
            }
#endif
            char *elem = grid[kR][kC];
            for (int ii = 1;
                 ii <= 9 && !problem_found;
                 ii++
            ) {
                if (elem[ii] != FALSE && i != ii) {
                    remove_candidate("unique_unit", ii, kR, kC);
                }
            }
            if (!problem_found) cleanup_around(kR, kC);
        } // if (r[i]..
    } // for int i..
#ifdef LOG_IN_OUT
    printf("<<< unique_unit (%s) ---\n", what);
#endif
    return result;
}
```

为了找到唯一候选数，`unique_unit()` 依赖于两个向量（即一维数组）：`r` 用于存储行 ID，`c` 用于存储列 ID。每个向量包含十个元素，`r` 向量的元素初始设置为 -1。在第一轮遍历中，`unique_unit()` 遍历单元内的所有单元格，并将每个数字遇到的第一个候选数的坐标存储到这两个向量中。例如，假设 `unique_unit()` 正在处理图 4-2 所示的宫格。

![A978-1-4842-0995-0_4_Fig2_HTML.jpg](img/A978-1-4842-0995-0_4_Fig2_HTML.jpg)
图 4-2. 宫格内的“唯一”情况

为了构建 `r` 和 `c` 向量，在跳过 `(3,0)`（因为它已解出）并检查 `r` 向量中相关元素是否为 -1 后，`unique_unit()` 处理 `(3,1)`，执行以下操作：

```c
r[1] = 3;
c[1] = 1;
r[5] = 3;
c[5] = 1;
r[7] = 3;
c[7] = 1;
```

然后 `unique_unit()` 处理 `(3,2)`。在保存数字 1 的候选数的行和列 ID 之前，它检查 `r[1]` 中存储的值，发现它不等于 -1。这意味着 `(3,2)` 中数字 1 的候选数不是扫描中遇到的第一个。因此它不可能是该单元内的唯一候选数。于是 `unique_unit()` 将 `r[1]` 设置为 -2，并继续处理 `(3,2)` 的下一个候选数，即数字 3。完成 `(3,2)` 的处理后，两个向量 `r` 和 `c` 如下所示：

```
0   1   2   3   4   5   6   7   8   9
r: -1  -2  -1   3  -1  -2  -1  -2  -1  -1
c: -1   1  -1   2  -1   1  -1   1  -1  -1
```

接着 `unique_unit()` 检查 `(4,0)`，跳过 `(4,1)`，然后检查 `(4,2)`、`(5,0)`、`(5,1)` 和 `(5,2)`。检查结束时，`r` 和 `c` 如下所示：

```
0   1   2   3   4   5   6   7   8   9
r: -1  -2  -1  -2  -1  -2  -2  -2  -2   4
c: -1   1  -1   2  -1   1   0   1   0   2
```

元素 0 从未打算被设置，因为数独数字是 1 到 9，所以它保持不变。它存在的唯一目的是避免在索引数字 1 到 9 时需要减去 1。元素 2 和 4 也保持其初始化值 -1，因为相应的数字在执行 `unique_unit()` 之前已经解出。数字 1、3、5、6、7 和 8 的行 ID 在 `unique_unit()` 发现第一个候选数之后又遇到其他候选数时被设置为 -2。相应的列 ID 在发现第一个候选数时被设置，之后不再更改。只有数字 9 对应的 `r` 元素被设置为非负值。这是因为单元格 `(4,2)` 中的数字 9 确实是该单元内的唯一候选数。

`unique_unit()` 在控制变量为 `i` 的 for 循环中，按照你刚才所做的方式遍历 `r` 向量，并从 `(4,2)` 中移除数字 5 和 8 的候选数。

## `unique()`

这个函数（见清单 4-2）对整个数独的每一行、每一列和每一个宫格执行 `unique_unit()`。正如你在第 3 章中所看到的，一旦任何更高难度级别的策略移除（或解出）了一个（或多个）候选数，求解器就会从 0 级策略重新开始。但唯一策略是 0 级策略。因此，只要它能产生结果，求解器就会持续尝试它。这就是为什么 `unique()` 会对所有 27 个可能的单元（9 行、9 列和 9 个宫格）应用 `unique_unit()`，并且，正如你很快会看到的，`unique_loop()` 会持续执行它，直到不存在唯一数字为止。

清单 4-2. `unique.c`

```c
/* unique.c
 *
 * Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */

#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "unique.h"
#include "unique_unit.h"
```

## unique\_loop( )

该函数（见代码清单 4-3）只要成功移除候选数，就会持续执行 `unique()`。

```c
int unique() {
#ifdef LOG_IN_OUT
  printf("--- unique >>>\n");
#endif
  int result = FALSE;
  for (int k = 0; k < 9; k++) {
    result |= unique_unit("row", row[k]);
    result |= unique_unit("column", col[k]);
    result |= unique_unit("box", box[k]);
  }
#ifdef LOG_IN_OUT
  printf("<<< unique ---\n");
#endif
  return result;
}
```

代码清单 4-3\. `unique_loop()`

```c
/* unique_loop.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/
#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "unique.h"
#include "unique_loop.h"
int unique_loop() {
#ifdef LOG_IN_OUT
  printf("--- unique_loop >>>\n");
#endif
  int found;
  int something = FALSE;
  do {
    found = unique();
    something |= found;
  } while (found && !problem_found);
#ifdef LOG_IN_OUT
  printf("<<< unique_loop ---\n");
#endif
  return something;
}
```

## 总结

在本章中，你学习了如何实现第 0 级唯一策略。在下一章中，我将解释如何实现“裸”策略：难度级别 1 的“裸对”以及级别 2 的“裸三”和“裸四”。