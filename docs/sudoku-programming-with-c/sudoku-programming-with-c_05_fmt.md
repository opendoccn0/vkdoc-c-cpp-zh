# 5. 实现“裸”策略

三种裸策略——裸对、裸三和裸四——都遵循相同的一般原则：逐个单元进行，首先列出所有包含裸多重数（即对、三或四）的单元格，然后处理在单元内出现正确次数的多重数。如果听起来令人困惑，请继续阅读，一切将变得清晰。

为避免重复解释，我们首先说明，每种裸策略的实现都由两个函数组成：一个函数将策略应用于特定单元，另一个函数对数独的每个单元（即行、列和宫）执行该单元函数。你在第 4 章中已经遇到过这种结构，并且还会多次见到。如果你查看这三个通用函数（代码清单 5-1、5-2 和 5-3），你会发现它们在概念上是相同的。

代码清单 5-1. naked_pair.c

```c
/* naked_pair.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/
#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "naked_pair.h"
#include "naked_pair_unit.h"

int naked_pair() {
#ifdef LOG_IN_OUT
printf("--- naked_pair >>>\n");
#endif
int result = FALSE;
for (int k = 0; k < 9  &&  !result; k++) {
if (   naked_pair_unit("row", row[k])
|| naked_pair_unit("column", col[k])
|| naked_pair_unit("box", box[k])
) {
result = TRUE;
}
}
#ifdef LOG_IN_OUT
printf("<<< naked_pair ---\n");
#endif
return result;
}
```

代码清单 5-2. naked_triple.c

```c
/* naked_triple.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/
#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "naked_triple.h"
#include "naked_triple_unit.h"

int naked_triple() {
#ifdef LOG_IN_OUT
printf("--- naked_triple >>>\n");
#endif
int result = FALSE;
for (int k = 0; k < 9  &&  !result; k++) {
if (   naked_triple_unit("row", row[k])
|| naked_triple_unit("column", col[k])
|| naked_triple_unit("box", box[k])
) {
result = TRUE;
}
}
#ifdef LOG_IN_OUT
printf("<<< naked_triple ---\n");
#endif
return result;
}
```

代码清单 5-3. naked_quad.c

```c
/* naked_quad.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/
#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "naked_quad.h"
#include "naked_quad_unit.h"

int naked_quad() {
#ifdef LOG_IN_OUT
printf("--- naked_quad >>>\n");
#endif
int result = FALSE;
for (int k = 0; k < 9  &&  !result; k++) {
if (   naked_quad_unit("row", row[k])
|| naked_quad_unit("column", col[k])
|| naked_quad_unit("box", box[k])
) {
result = TRUE;
}
}
#ifdef LOG_IN_OUT
printf("<<< naked_quad ---\n");
#endif
return result;
}
```

你可以创建一个单一函数来执行相应的单元函数，如代码清单 5-4 所示（警告：该代码从未经过测试，且 C 模块未包含在本书附带的源码中）。

代码清单 5-4. naked.c（未测试）

```c
/* naked.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/
#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "naked.h"
#include "naked_pair_unit.h"
#include "naked_triple_unit.h"
#include "naked_quad_unit.h"

int naked(int multiplicity) {
#ifdef LOG_IN_OUT
printf("--- naked(%d) >>>\n", multiplicity);
#endif
typedef int (*naked_f_ptr_t)(char*, char[9][2]);
naked_f_ptr_t naked_all[] = {
NULL,
NULL,
naked_pair_unit,
naked_triple_unit,
naked_quad_unit
};
int result = FALSE;
for (int k = 0; k < 9  &&  !result; k++) {
if (   naked_all[multiplicity]("row", row[k])
|| naked_all[multiplicity]("column", col[k])
|| naked_all[multiplicity]("box", box[k])
) {
result = TRUE;
}
}
#ifdef LOG_IN_OUT
printf("<<< naked(%d) ---\n", multiplicity);
#endif
return result;
}
```

那么，`naked(multiplicity)` 将替代 `naked_pair()`、`naked_triple()` 和 `naked_quad()`。诚然，这样做可以消除代码中的一些重复，但每个策略函数都需要符合 `def.h` 中定义的标准原型：

```c
typedef int (*f_ptr_t)(void);
```

因此，你需要创建以下外壳函数：

```c
int naked_pair()   { return naked(2); }
int naked_triple() { return naked(3); }
int naked_quad()   { return naked(4); }
```

总而言之，代码重复并不严重，而且实现也更简单。但在第 9 章中，你将看到如何通过一个通用函数来实现所有“线”策略，因为在这种情况下，如果保持策略分离，你将不得不重复大量代码。

## naked_pair_unit( )

该函数由两个主要部分组成：第一部分准备包含显式数对（naked pairs）的单元格列表（参见代码清单 5-5），第二部分处理该列表（参见代码清单 5-6）。

代码清单 5-5. naked_pair_unit.c – 第 1 部分

```c
/* naked_pair_unit.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/
#include <stdio.h>
#include <stdlib.h>
#include "cleanup_around.h"
#include "def.h"
#include "naked_pair_unit.h"
#include "remove_candidate.h"
```

### naked_pair_unit 函数逻辑详解

`naked_pair_unit` 函数是数独求解器中用于执行“显性数对”删减策略的核心部分。其基本逻辑是遍历一个单元（行、列或宫），找出所有恰好包含两个候选数的单元格（即显性数对），然后从该单元的其他所有单元格中移除这两个候选数。

#### 代码逻辑分析

首先，函数通过一系列向量来收集单元中显性数对的信息：

```c
int i1[9] = {0};
int i2[9] = {0};
int kRow[9] = {0};
int kCol[9] = {0};
int kk[9] = {0};
```

- `i1`：显性数对中的一个候选数。
- `i2`：显性数对中的另一个候选数。
- `kRow`：包含该显性数对的单元格的行索引。
- `kCol`：包含该显性数对的单元格的列索引。
- `kk`：该单元格在当前单元（行、列或宫）中的位置索引。

#### 算法步骤

1. **遍历单元，收集数对信息**：
   函数首先遍历单元中的所有九个单元格。对于每个单元格，如果其候选数数量为2（`elem[0] == 2`），则记录其坐标和两个候选数，并将计数器 `n_pair` 加1。
   ```c
   for (int k = 0; k < 9; k++) {
       // ... 检查单元格是否包含两个候选数
       n_pair++;
   }
   ```

2. **检查并执行删减**：
   如果找到的数对数量大于1（`n_pair > 1`），则通过双重循环检查所有数对组合，寻找“显性数对”（即两个单元格包含完全相同的两个候选数）。
   ```c
   if (n_pair > 1) {
       for (int k1 = 0; k1 < n_pair - 1; k1++) {
           for (int k2 = k1 + 1; k2 < n_pair; k2++) {
               if (i1[k1] == i1[k2] && i2[k1] == i2[k2]) {
                   // 找到一个显性数对，开始在其他单元格中移除候选数
               }
           }
       }
   }
   ```
   - **找到显性数对后**：遍历单元内的所有单元格（`for (int k = 0; k < 9; k++)`），跳过构成数对的两个单元格（`k != kk[k1] && k != kk[k2]`）。
   - **移除候选数**：对于其他单元格，如果其包含数对中的任何一个候选数（`i1[k1]` 或 `i2[k1]`），则调用 `remove_candidate()` 函数移除该候选数。如果移除操作导致该单元格只剩一个候选数，则调用 `cleanup_around()` 进行进一步处理。

3. **记录与日志**：
   使用 `printed` 标志确保每对显性数对只被记录一次，且仅当实际移除了候选数时才记录。相关日志信息在 `#ifdef LOG_NAKED_PAIR` 条件编译块中输出。

4. **函数返回**：
   函数返回 `result`，如果执行了任何候选数移除操作，则返回 `TRUE`，否则返回 `FALSE`。

#### 设计说明

- **向量 `kk` 的冗余性**：代码中指出，通过 `kk` 记录单元格位置看似冗余，因为理论上可以通过单元类型和坐标计算出来。但直接记录位置简化了逻辑，避免了在函数中处理不同单元类型（行、列、宫）的复杂性。
- **候选数移除的优化**：为了优雅地处理“可能只移除一个候选数”的情况，代码没有重复编写相似的移除逻辑，而是先将待移除的候选数存入一个小型向量 `i_remove` 中，然后统一循环调用 `remove_candidate()`。这提高了代码的可读性和可维护性。

#### 示例过程

以图 5-1 为例，函数执行过程如下：
1. 检查到单元格 `(3,0)` 包含数对 `[2,3]`，记录信息并将 `n_pair` 设为1。
2. 检查到单元格 `(4,1)` 包含数对 `[3,9]`，记录信息并将 `n_pair` 设为2。
3. 检查到单元格 `(5,0)` 包含数对 `[2,3]`，记录信息并将 `n_pair` 设为3。

此时，双重循环会比较数对组合 `[0,2]`（对应单元格 `(3,0)` 和 `(5,0)`），发现它们包含相同的数对 `[2,3]`。随后，函数会遍历单元内其他所有单元格，并从中移除候选数 `2` 和 `3`。

![A978-1-4842-0995-0_5_Fig1_HTML.jpg](img/A978-1-4842-0995-0_5_Fig1_HTML.jpg)

*图 5-1: 包含显性数对的宫格示例*

在定义了向量`i_remove[2]`和计数器`n_remove`之后，当你移除某个数字的候选数时，将其值存储在`i_remove`中，并在`n_remove`中计数。然后，在检查完一个单元格中数对的两个数字后，你可以轻松决定是否记录该显式数对。请参考以粗体突出显示的代码。

此外，为了确保无论可以移除多少个候选数，显式数对的发现都只显示一次，你可以将记录语句包裹在`if(!printed)`条件语句中。你将变量`printed`初始化为`FALSE`，然后在打印后立即将其设置为`TRUE`。

## `naked_triple_unit()`

不出所料，该策略的实现与`naked_pair()`的实现非常相似（参见清单 5-7）。

### 清单 5-7. `naked_triple_unit.c`

```
/* naked_triple_unit.c
 *
 * Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */

#include <stdio.h>
#include <stdlib.h>
#include "cleanup_around.h"
#include "def.h"
#include "naked_triple_unit.h"
#include "remove_candidate.h"

int naked_triple_unit(char *what, char unit[9][2]) {
#ifdef LOG_IN_OUT
  printf("--- naked_triple_unit (%s) >>>\n", what);
#endif

  int result = FALSE;

  int i1[9] = {0};
  int i2[9] = {0};
  int i3[9] = {0};
  int kRow[9] = {0};
  int kCol[9] = {0};
  int kk[9] = {0};
  int n_triple = 0;

  // 列出包含裸三元组的单元格。
  for (int k = 0; k < 9; k++) {
    int kR = unit[k][0];
    int kC = unit[k][1];
    char *elem = grid[kR][kC];
    if (elem[0] == 3) {
      kRow[n_triple] = kR;
      kCol[n_triple] = kC;
      kk[n_triple] = k;
      for (int i = 1;
           i <= 9 && i3[n_triple] == 0;
           i++
      ) {
        if (elem[i] == TRUE) {
          if (i1[n_triple] == 0) {
            i1[n_triple] = i;
          }
          else if (i2[n_triple] == 0) {
            i2[n_triple] = i;
          }
          else {
            i3[n_triple] = i;
          }
        } // if (elem[i]..
      } // for (int i..
      n_triple++;
    } // if (elem[0]..
  } // for (int k..

  if (n_triple > 2) {
    for (int k1 = 0; k1 < n_triple - 2; k1++) {
      for (int k2 = k1 + 1; k2 < n_triple - 1; k2++) {
        for (int k3 = k2 + 1; k3 < n_triple; k3++) {
          if (    i1[k1] == i1[k2]
              && i1[k1] == i1[k3]
              && i2[k1] == i2[k2]
              && i2[k1] == i2[k3]
              && i3[k1] == i3[k2]
              && i3[k1] == i3[k3]
          ) {
            int printed = FALSE;
            for (int k = 0; k < 9; k++) {
              if (    k != kk[k1]
                  && k != kk[k2]
                  && k != kk[k3]
              ) {
                int kR = unit[k][0];
                int kC = unit[k][1];
                char *elem = grid[kR][kC];
                int i_remove[3];
                int n_remove = 0;
                if (elem[i1[k1]] == TRUE) {
                  i_remove[n_remove] = i1[k1];
                  n_remove++;
                  result = TRUE;
                }
                if (elem[i2[k1]] == TRUE) {
                  i_remove[n_remove] = i2[k1];
                  n_remove++;
                  result = TRUE;
                }
                if (elem[i3[k1]] == TRUE) {
                  i_remove[n_remove] = i3[k1];
                  n_remove++;
                  result = TRUE;
                }
#ifdef LOG_NAKED_TRIPLE
                if (    n_remove > 0
                    && !printed
                    && !silent
                ) {
                  printf("naked_triple_unit: (%d,%d),"
                         " (%d,%d), and contain"
                         " (%d,%d) in the same %s only"
                         " contain %d, %d, and %d\n",
                         kRow[k1], kCol[k1], kRow[k2],
                         kCol[k2], kRow[k3], kCol[k3],
                         what, i1[k1], i2[k1], i3[k1]
                  );
                  printed = TRUE;
                }
#endif
                for (int ki = 0;
                     ki < n_remove;
                     ki++
                ) {
                  remove_candidate(
                      "naked_triple_unit",
                      i_remove[ki], kR, kC
                  );
                  if (grid[kR][kC][0] == 1) {
                    cleanup_around(kR, kC);
                  }
                }
              } // if (k..
            } // for (int k..
          } // if (i1[k1]..
        } // for (int k3..
      } // for (int k2..
    } // for (int k1..
  } // if (n_triple..

#ifdef LOG_IN_OUT
  printf("<<< naked_triple_unit (%s) ---\n", what);
#endif
  return result;
}
```

实际上，要从`naked_pair_unit.c`得到`naked_triple_unit.c`，你只需要全局地将“pair”替换为“triple”，然后进行以下修改（在清单 5-7 中以粗体突出显示）：

在`int i2[9] = {0};`之后插入`int i3[9] = {0};`

将`if (elem[0] == 2)`改为`if (elem[0] == 3)`

在`for (int i = 1; i <= 9 && i2[n_triple] == 0; i++)`中将`i2`改为`i3`。

将

   `else {`
     `i2[n_triple] = i;`
     `}`

扩展为

   `else if (i2[n_triple] == 0) {`
     `i2[n_triple] = i;`
     `}`
   `else {`
     `i3[n_triple] = i;`
     `}`

将

   `if (n_triple > 1) {`
     `for (int k1 = 0; k1 < n_triple - 1; k1++) {`
       `for (int k2 = k1 + 1; k2 < n_triple; k2++) {`
         `if (i1[k1] == i1[k2] && i2[k1] == i2[k2]) {`

扩展为

   `if (n_triple > 2) {`
     `for (int k1 = 0; k1 < n_triple - 2; k1++) {`

```
for (int k2 = k1 + 1;
     k2 < n_triple - 1;
     k2++
) {
    for (int k3 = k2 + 1;
         k3 < n_triple;
         k3++
    ) {
        if (   i1[k1] == i1[k2]
            && i1[k1] == i1[k3]
            && i2[k1] == i2[k2]
            && i2[k1] == i2[k3]
            && i3[k1] == i3[k2]
            && i3[k1] == i3[k3]
```

在对`elem[i2[k1]]`的相同检查之后，插入

```
if (elem[i3[k1]] == TRUE) {
    i_remove[n_remove] = i3[k1];
    n_remove++;
    result = TRUE;
}
```

更新日志条目，使其显示三个单元格而不是两个。

唯一值得评论的改动是修改 5 中的`if`。其目的是检查三个三元组是否相同。当你使用`if`比较成对时，只需要检查第一对的第一个数字是否与第二对的第一个数字相同，并且第一对的第二个数字是否与第二对的第二个数字相同。对于三个三元组，你必须检查三个数字（存储在`i1`、`i2`和`i3`中）中的每一个是否都与另外两个三元组（由`k1`、`k2`和`k3`标识）中的对应数字相同。这就是为什么两次比较变成了六次。

## naked_quad_unit( )

阅读完上一节后，你应该清楚，`naked_quad_unit()`（见代码清单 5-8）可以很容易地从`naked_triplet_unit()`推导出来。请注意，函数第二部分的循环现在变成了四个，而`if`语句包含了 12 个比较。如果你想开发一个`naked_quint_unit()`，循环将变成五个，`if`语句将包含 20 个比较。

代码清单 5-8. naked_quad_unit.c

```
/* naked_quad_unit.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/
#include <stdio.h>
#include <stdlib.h>
#include "cleanup_around.h"
#include "def.h"
#include "naked_quad_unit.h"
#include "remove_candidate.h"

int naked_quad_unit(char *what, char unit[9][2]) {
#ifdef LOG_IN_OUT
    printf("--- naked_quad_unit (%s) >>>\n", what);
#endif
    int result = FALSE;
    int i1[9] = {0};
    int i2[9] = {0};
    int i3[9] = {0};
    int i4[9] = {0};
    int kRow[9] = {0};
    int kCol[9] = {0};
    int kk[9] = {0};
    int n_quad = 0;
    // 列出包含裸四数对的单元格。
    for (int k = 0; k < 9; k++) {
        int kR = unit[k][0];
        int kC = unit[k][1];
        char *elem = grid[kR][kC];
        if (elem[0] == 4) {
            kRow[n_quad] = kR;
            kCol[n_quad] = kC;
            kk[n_quad] = k;
            for (int i = 1;
                 i <= 9 && i4[n_quad] == 0;
                 i++
            ) {
                if (elem[i] == TRUE) {
                    if (i1[n_quad] == 0) {
                        i1[n_quad] = i;
                    }
                    else if (i2[n_quad] == 0) {
                        i2[n_quad] = i;
                    }
                    else if (i3[n_quad] == 0) {
                        i3[n_quad] = i;
                    }
                    else {
                        i4[n_quad] = i;
                    }
                } // if (elem[i]..
            } // for (int i..
            n_quad++;
        } // if (elem[0]..
    } // for (int k..
    if (n_quad > 3) {
        for (int k1 = 0; k1 < n_quad - 3; k1++) {
            for (int k2 = k1 + 1; k2 < n_quad - 2; k2++) {
                for (int k3 = k2 + 1; k3 < n_quad - 1; k3++) {
                    for (int k4 = k3 + 1; k4 < n_quad; k4++) {
                        if (   i1[k1] == i1[k2]
                            && i1[k1] == i1[k3]
                            && i1[k1] == i1[k4]
                            && i2[k1] == i2[k2]
                            && i2[k1] == i2[k3]
                            && i2[k1] == i2[k4]
                            && i3[k1] == i3[k2]
                            && i3[k1] == i3[k3]
                            && i3[k1] == i3[k4]
                            && i4[k1] == i4[k2]
                            && i4[k1] == i4[k3]
                            && i4[k1] == i4[k4]
                        ) {
                            int printed = FALSE;
                            for (int k = 0; k < 9; k++) {
                                if (   k != kk[k1] && k != kk[k2]
                                    && k != kk[k3] && k != kk[k4]
                                ) {
                                    int kR = unit[k][0];
                                    int kC = unit[k][1];
                                    char *elem = grid[kR][kC];
                                    int i_remove[4];
                                    int n_remove = 0;
                                    if (elem[i1[k1]] == TRUE) {
                                        i_remove[n_remove] = i1[k1];
                                        n_remove++;
                                        result = TRUE;
                                    }
                                    if (elem[i2[k1]] == TRUE) {
                                        i_remove[n_remove] = i2[k1];
                                        n_remove++;
                                        result = TRUE;
                                    }
                                    if (elem[i3[k1]] == TRUE) {
                                        i_remove[n_remove] = i3[k1];
                                        n_remove++;
                                        result = TRUE;
                                    }
                                    if (elem[i4[k1]] == TRUE) {
                                        i_remove[n_remove] = i4[k1];
                                        n_remove++;
                                        result = TRUE;
                                    }
#ifdef LOG_NAKED_QUAD
                                    if (   n_remove > 0
                                        && !printed
                                        && !silent
                                    ) {
                                        printf("naked_quad_unit: (%d,%d) "
                                               ", (%d,%d), (%d,%d), and "
                                               "(%d,%d) in the same %s "
                                               "only contain %d, %d, %d, "
                                               "and %d\n", kRow[k1],
                                               kCol[k1], kRow[k2],
                                               kCol[k2], kRow[k3],
                                               kCol[k3], kRow[k4],
                                               kCol[k4], what, i1[k1],
                                               i2[k1], i3[k1], i4[k1]
                                        );
                                        printed = TRUE;
                                    }
#endif
                                    for (int ki = 0;
                                         ki < n_remove;
                                         ki++
                                    ) {
                                        remove_candidate(
                                            "naked_quad_unit",
                                            i_remove[ki],
                                            kR, kC
                                        );
```

# 排版后的文本

```c
if (grid[kR][kC][0] == 1) {

cleanup_around(kR, kC);

}

} // if (k..

} // for (int k..

} // if (i1[k1]..

} // for (int k4..

} // for (int k3..

} // for (int k2..

} // for (int k1..

} // if (n_quad..

#ifdef LOG_IN_OUT

printf("<<< naked_quad_unit (%s) ---\n", what);

#endif

return result;

}
```

那么，你能开发一个单一的函数来处理所有裸数策略吗？也许可以，但这会使一个已经相当庞大的函数变得几乎不可读。该函数将始终包含四个 for 循环和一个六条件的 `if` 语句，区别在于，对于三数组，其中一个条件将被“关闭”；对于二数组，其中两个条件将被“关闭”。

## 本章小结

本章讲述了如何实现裸数策略。下一章与本章非常相似，将描述“隐藏”策略：第一级的隐藏数对和第二级的隐藏三数组。