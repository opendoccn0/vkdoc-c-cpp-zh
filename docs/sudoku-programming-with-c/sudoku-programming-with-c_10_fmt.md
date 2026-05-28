# 10. 实现"Y-wing"

Y-wing 策略相当复杂，这在其实现的复杂性中得到了体现。

Y-wing（以及你将在第 11 章中看到的 XY-chain）实现的关键是两个数组，为了方便起见，它们被定义在各自独立的模块中（见清单 10-1）。

清单 10-1. `pairs_data.c`

```c
/* pairs_data.c
 *
 * Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */

#include "pairs_data.h"

char n_x_pairs[10][10] = {{0}};
char *x_pairs[10][10][3] = {{{0}}};
```

`n_x_pairs` 统计每两个候选数所有可能组合的对数，而 `x_pairs` 存储包含这些对的单元格坐标，其中 `x_pairs` 的第三个索引用于标识坐标（见清单 3-1 中的 `def.h`）。

```c
#define ROW 0
#define COL 1
#define BOX 2
```

注意，`x_pairs` 是一个指针表，因为可能存在多个具有相同数字组合的对。

顶层策略函数是 `y_wing()`（见清单 10-2）。其目的是为函数 `pairs_find()` 提供标准的 `f_ptr_t` 接口（再次参见 `def.h`），该函数在 Y-wing 和 XY-chain 之间共享。

然后，`pairs_find()`（见清单 10-3、10-4、10-5 和 10-6）针对每个候选数执行 `y_wing_digit()`（见清单 10-7）。

为了确定数独网格中哪一区域受到两个不同单元格的影响，`y_wing_digit()` 使用了工具函数 `intersection()`（见清单 10-8），而该函数又执行了 `footprint()`（见清单 10-9）。

这听起来确实令人困惑，解释各个函数如何相互作用的唯一方法是一次研究一个，从顶层函数开始。

清单 10-2. `y_wing.c`

```c
/* y_wing.c
 *
 * Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */

#include <stdio.h>
#include <stdlib.h>

#include "def.h"
#include "pairs_find.h"
#include "y_wing.h"

int y_wing() {
#ifdef LOG_IN_OUT
  printf("--- y_wing >>>\n");
#endif

  int result = pairs_find(DEF_Y_WING);

#ifdef LOG_IN_OUT
  printf("<<< y_wing ---\n");
#endif

  return result;
}
```

如你所见，`y_wing()` 非常简单。所有工作都在 `pairs_find()` 内部完成。在第 11 章中，你将看到 `y_wing()` 和 `xy_chain()` 之间的唯一区别是将 `pairs_find()` 的参数从 `DEF_Y_WING` 改为 `DEF_XY_CHAIN`。这是可行的，因为 Y-wing 和 XY-chain 实际上是相同的策略，但前者应用于三个单元格，而后者需要四个或更多单元格。将它们分开考虑是有意义的，因为人类玩家发现 Y-wing 比 XY-chain 更容易应用。

## pairs_find()

`pairs_find()` 的目的是识别数独网格中所有存在的显性数对。由于 C 语言不支持动态数组，`pairs_find()` 在执行 `y_wing_digit()` 之前需要三个步骤：首先，它统计数对的数量，以便计算存储数对列表所需的内存空间；然后，它从堆中分配所需的内存；最后，它填充数对列表。

清单 10-3 展示了如何进行初始计数。

清单 10-3. `pairs_find.c` – 第 1 部分：初始计数

```c
/* pairs_find.c
 *
 * Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */

#include <stdio.h>
#include <stdlib.h>

#include "def.h"
#include "pairs_data.h"
#include "pairs_find.h"
#include "xy_chain_digit.h"
#include "y_wing_digit.h"

int pairs_find(int chain_type) {
#ifdef LOG_IN_OUT
  printf("--- pairs_find (%d) >>>\n", chain_type);
#endif

  int result = FALSE;

  for (int k = 0; k <= 9; k++) {
    for (int j = 0; j <= 9; j++) {
      n_x_pairs[k][j] = 0;
    }
  }

  for (int k = 0; k < 9; k++) {
    for (int j = 0; j < 9; j++) {
      char *elem = grid[k][j];
      if (elem[0] == 2) {
        int nn[2] = {0, 0};
        int n = 0;
        for (int i = 1; j <= 9 && n < 2; i++) {
          if (elem[i] == TRUE) {
            nn[n] = i;
            n++;
          }
        }
        n_x_pairs[nn[0]][nn[1]]++;
        n_x_pairs[nn[0]][0]++;
        n_x_pairs[nn[1]][nn[0]]++;
        n_x_pairs[nn[1]][0]++;
        n_x_pairs[0][0]++;
      } // if (elem[0]..
    } // for (int j..
  } // for (int k..
```

在执行任何其他操作之前，`pairs_find()` 会重置计数器数组 (`n_x_pairs`)。仅初始化是不够的，因为 `n_x_pairs` 和 `x_pairs` 是全局定义的。因此，它们在 `pairs_find()` 的连续执行之间会保留其值。

两个 `for` 循环逐个单元格地扫描整个网格，对 `elem[0]` 的检查确保只处理显性数对。你使用小向量 `nn` 来存储当前数对的数字。注意，加粗的两行使数组对称。也就是说，`n_x_pairs[i1][i2] == n_x_pairs[i2][i1]`。这并非严格必要，但它使得无论先使用数对中的哪个成员都能访问到相同的值，从而使数组的使用更加方便。还要注意，数组行和列的第 0 个元素存储的是总数。

一旦知道了数对的数量，就可以分配存储其坐标所需的内存，如清单 10-4 所示。

清单 10-4. `pairs_find.c` – 第 2 部分：内存分配

```c
  char *data_block = (char*)malloc(
    n_x_pairs[0][0] * sizeof(char*) * 3
  );

  if (data_block != NULL) {
    char *offset = data_block;
    for (int i1 = 1; i1 <= 9; i1++) {
      for (int i2 = 1; i2 <= 9; i2++) {
        for (int kkk = 0; kkk < 3; kkk++) {
          x_pairs[i1][i2][kkk] = offset;
          offset += n_x_pairs[i1][i2];
        }
      } // for (int i2..
    } // for (int i1..
  } // if (data_block..
  else {
    printf("*** pairs_find: malloc failure\n");
    exit(EXIT_FAILURE);
  }
```

`n_x_pairs[0][0]` 包含数对的总数。由于数组 `x_pairs` 为每个数对存储三个指针（一个用于行 ID，一个用于列 ID，一个用于宫 ID），`data_block` 必须至少有 `n_x_pairs[0][0]*sizeof(char*)*3` 字节的空间。一旦将空间提供给 `pairs_find()`，你就将 `x_pairs` 的 300 个元素设置为指向 `data_block` 内恰好具有保存数对坐标所需空间的位置。

这是一个精细的操作，因为偏移量计算错误将导致不可预测的错误和崩溃。

### pairs_find 函数的填充与清理

无论如何，一旦设置好 `x_pairs`，就需要填充它。为此，请参考清单 10-5。

**清单 10-5. pairs_find.c – 第 3 部分：x_pairs**

```c
for (int i1 = 1; i1 <= 9; i1++) {
    for (int i2 = 1; i2 <= 9; i2++) {
        n_x_pairs[i1][i2] = 0;
    }
}
for (int k = 0; k < 9; k++) {
    for (int j = 0; j < 9; j++) {
        char *elem = grid[k][j];
        if (elem[0] == 2) {
            int nn[2] = {0, 0};
            int n = 0;
            for (int i = 1; j <= 9 && n < 2; i++) {
                if (elem[i] == TRUE) {
                    nn[n] = i;
                    n++;
                }
            } // for (int i..
            int i1 = nn[0];
            int i2 = nn[1];
            int n = n_x_pairs[i1][i2];
            n_x_pairs[i1][i2]++;
            n_x_pairs[i2][i1]++;
            x_pairs[i1][i2][ROW][n] = (char)k;
            x_pairs[i1][i2][COL][n] = (char)j;
            x_pairs[i1][i2][BOX][n] = (char)(k/3*3+j/3);
            x_pairs[i2][i1][ROW][n] = (char)k;
            x_pairs[i2][i1][COL][n] = (char)j;
            x_pairs[i2][i1][BOX][n] = (char)(k/3*3+j/3);
        } // if (elem[0]..
    } // for (int j..
} // for (int k..
```

为了填充 `x_pairs`，你重新统计数对，并在统计的同时保存它们的坐标。但请注意，用于重置 `n_x_pairs` 的 `for` 循环并未清除数组的第一个元素（即索引中有一个或两个为零的元素）。这是因为，虽然你需要与各个数字关联的计数器来逐步填充 `x_pairs`，但你不需要总数。因此，清除它们然后再重新累加是没有意义的。

宫 ID 并非严格必要，因为你总是可以根据行 ID 和列 ID 计算出来，但保留它们很方便，并且通常能使策略代码更具可读性。

最后，准备好 `n_x_pairs` 和 `x_pairs` 后，就可以执行 `y_wing_digit()` 了（见清单 10-6）。

**清单 10-6. pairs_find.c – 第 4 部分：执行 Y-wing**

```c
typedef int (*chain_funct_ptr_t)(int);
chain_funct_ptr_t chain_functs[] = {
    y_wing_digit, xy_chain_digit
};
for (int i = 1; i <= 9 && !result; i++) {
    if (n_x_pairs[i][0] >= 2) {
        result |= chain_functschain_type;
    }
} // for (int i..
free(data_block);
#ifdef LOG_IN_OUT
printf("<<< pairs_find (%d) ---\n", chain_type);
#endif
return result;
}
```

查看代码，就能明白为什么一开始要引入 `pairs_find()`：识别显性数对对于不止一种策略是必要的。因此，将公共代码提取到一个单独的函数中是合理的。在 `"intersection()"` 一节中，你会看到该函数也采用了同样的做法。

注意，一旦某个策略成功，尝试所有数字的 `for` 循环就会中止。这是因为任何移除操作都会改变数独网格。因此，在移除操作之后，`n_x_pairs` 和 `x_pairs` 不再反映其当前状态。

`pairs_find()` 的最后一部分还有另一个非常重要的功能：释放通过 `malloc()` 分配的内存块。始终需要释放所有已分配的内存，而最佳时机是在退出分配该内存的函数之前。

## y_wing_digit()

此函数用于实现 Y-wing 策略。由于它需要多个嵌套循环，无法将其拆解成可单独学习的部分。你必须一口气完整地理解它（参见清单 10-7）。

**清单 10-7. y_wing_digit.c**

```c
/* y_wing_digit.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/
#include <stdio.h>
#include <stdlib.h>
#include "cleanup_around.h"
#include "def.h"
#include "intersection.h"
#include "pairs_data.h"
#include "remove_candidate.h"
#include "y_wing_digit.h"
int y_wing_digit(int i0) {
#ifdef LOG_IN_OUT
printf("--- y_wing_digit (%d) >>>\n", i0);
#endif
#define A 0
#define B 1
#define C 2
int success = FALSE;
// +-------+
// | i0+i1 |
// +-------+-------+
// | i1+i2 | i2+i0 |
// +-------+-------+
int coords[3][3];    // [cell][unit]
for (int i1 = 1; i1 <= 9; i1++) {
    for (int i1k = 0; i1k < n_x_pairs[i0][i1]; i1k++) {
        // 如果执行到这里，说明 i0 与 i1 配对，
        // i1k 遍历 i0 与 i1 的所有配对
        coords[A][ROW] = x_pairs[i0][i1][ROW][i1k];
        coords[A][COL] = x_pairs[i0][i1][COL][i1k];
        coords[A][BOX] = x_pairs[i0][i1][BOX][i1k];
        for (int i2 = 1; i2 <= 9; i2++) {
            if (i2 != i0) {
                for (int i2k = 0; i2k < n_x_pairs[i1][i2]; i2k++) {
                    // 如果执行到这里，说明 i1 与 i2 配对，
                    // i2k 遍历 i1 与 i2 的所有配对
                    coords[B][ROW] = x_pairs[i1][i2][ROW][i2k];
                    coords[B][COL] = x_pairs[i1][i2][COL][i2k];
                    coords[B][BOX] = x_pairs[i1][i2][BOX][i2k];
                    if (i2 > i1 &&
                       (   coords[A][ROW] == coords[B][ROW]
                        || coords[A][COL] == coords[B][COL]
                        || coords[A][BOX] == coords[B][BOX]
                       )
                    ) {
                        for (int i3k = 0; i3k < n_x_pairs[i2][i0]; i3k++) {
                            // 如果执行到这里，说明 i2 与 i0 配对，
                            // i3k 遍历 i2 与 i0 的所有配对
                            coords[C][ROW] = x_pairs[i2][i0][ROW][i3k];
                            coords[C][COL] = x_pairs[i2][i0][COL][i3k];
                            coords[C][BOX] = x_pairs[i2][i0][BOX][i3k];
                            if (    coords[C][ROW] != coords[A][ROW]
                                && coords[C][COL] != coords[A][COL]
                                && coords[C][BOX] != coords[A][BOX]
                                && (    coords[C][ROW] == coords[B][ROW]
                                    || coords[C][COL] == coords[B][COL]
                                    || coords[C][BOX] == coords[B][BOX]
                                )
                            ) {
                                int printed = FALSE;
```

Y-wing 策略需要一个由三个单元格组成的微型链，每个单元格包含一对候选数的裸数对。如果用 `i0`、`i1` 和 `i2` 来标识这些数字，那么这三个单元格必须分别包含 `[i0 i1]`、`[i1 i2]` 和 `[i2 i0]` 这三对数。`A`、`B`、`C` 分别标识这三个单元格。

数组 `coords` 存储了这三个单元格的坐标，例如，`coords[A][ROW]` 表示包含 `[i0 i1]` 对的单元格的行号，`coords[C][COL]` 表示包含 `[i2 i0]` 对的单元格的列号。

第一个 `for` 循环选择 `i1`，第二个 `for` 循环选择 `[i0 i1]` 对（即单元格 `A`）。选定第一个单元格后，使用第三个 `for` 循环选择 `i2`，第四个循环选择 `[i1 i2]` 对（即单元格 `B`）。注意，只有当 `i2` 与 `i0` 不同时才接受，因为该策略要求三个不同的数字。

此时，`y_wing_digit()` 会检查 `i2` 是否大于 `i1`。这是为了避免从链的两端重复处理同一个链。例如，如果你处理了链 `[4 1]`、`[1 6]` 和 `[6 4]`，就不希望再处理 `[4 6]`、`[6 1]` 和 `[1 4]`。在同一个 `if` 语句中，还会检查前两个单元格是否至少共享一个单元。也就是说，`A` 和 `B` 必须在同一行、同一列或同一宫中。它们显然可以同时共享行和宫（或列和宫），但在此阶段，你只需检查它们的“足迹”是否有重叠，无需深入细节。

第五个（也是最后一个）大 `for` 循环选择 `[i2 i0]` 对（即单元格 `C`）。

在继续之前，会检查第二个和第三个单元格是否至少共享一个单元。这确保了你正在查看一个由三个单元格组成的链。在同一个 `if` 语句中，还会检查第三个单元格是否与第一个单元格不共享任何单元。原因是，当发生这种情况时，第一个和第三个单元格的 `i0` 无需通过链即可相互排斥，这使得 Y-wing 策略不再适用。如果此检查通过，则意味着 Y-wing 策略适用。接下来需要看的是，那些能同时“看到” `A` 和 `C` 的单元格是否包含任何需要移除的 `i0`。换句话说，你已经撒下了网，但还不知道是否捕到了东西。

为了查看是否捕获了可以移除的 `i0`，首先需要识别所有能同时看到 `A` 和 `C` 的单元格。这通过执行 `intersection()` 函数来完成。你将在下一节了解该函数的工作原理，但现在只需知道它接受两个单元格的行号和列号，并返回指向所需列表的指针。

由于 `y_wing_digit()` 不知道列表中会有多少个单元格，因此它会分配足够的空间来容纳可能的最大列表。

```c
void *mem_block = malloc(MAX_INTER_N*sizeof(struct rc_struct));
```

其中 `MAX_INTER_N` 和 `rc_struct` 都在 `def.h` 中定义如下：

```c
#define MAX_INTER_N 13
typedef struct rc_struct *rc_p_t;
typedef struct rc_struct {
    int row;
    int col;
    rc_p_t next;
} rc_struct;
```

如果移除打印日志条目的代码，Y-wing 策略的其余部分可以简化为以下内容：

```c
rc_p_t inter = intersection(coords[A][ROW],
                            coords[A][COL],
                            coords[C][ROW],
                            coords[C][COL],
                            mem_block);
rc_p_t p = inter;
rc_p_t pp = p;
while (p != NULL) {
    int kR = pp->row;
    int kC = pp->col;
    char *elem = grid[kR][kC];
    if (elem[i0]) {
        success = TRUE;
        remove_candidate("y_wing_digit", i0, kR, kC);
        if (grid[kR][kC][0] == 1) {
            cleanup_around(kR, kC);
        }
    } // if (elem[i0]..
    p = pp->next;
    pp = p;
}
```

这是一个 `while` 循环，它遍历由链两端共同看到的单元格组成的链表，检查每个单元格是否包含 `i0` 的候选数，并将其移除。注意，虽然 `B` 能同时看到 `A` 和 `C`，但它包含裸数对 `[i1 i2]`，因此不可能包含 `i0`。

请注意，`y_wing_digit()` 无需检查 `intersection()` 的返回值。这是因为 `A` 和 `C` 至少总是能被 `B` 看到。因此，交集永远不会为空，并且 `while` 循环可以用 `do` 循环替代。不过，采取一定的防御性编程仍然是一种良好的编程实践。……

`y_wing_digit()` 在返回前唯一需要做的事情就是使用 `free(mem_block)` 释放内存块。

`y_wing_digit` 函数的完整代码如下：

```c
void *mem_block = malloc(MAX_INTER_N*sizeof(struct rc_struct));
if (mem_block == NULL) {
    printf("*** y_wing_digit (%d): malloc failure\n", i0);
    exit(EXIT_FAILURE);
}

rc_p_t inter = intersection(coords[A][ROW], coords[A][COL],
                            coords[C][ROW], coords[C][COL],
                            mem_block);
rc_p_t p = inter;
rc_p_t pp = p;
while (p != NULL) {
    int kR = pp->row;
    int kC = pp->col;
    char *elem = grid[kR][kC];
    if (elem[i0]) {
        success = TRUE;
#ifdef LOG_Y_WING
        if (!printed && !silent) {
            printf("y_wing_digit: (%d,%d):%d%d (%d,%d):%d%d "
                   "(%d,%d):%d%d\n",
                   coords[A][ROW], coords[A][COL], i0, i1,
                   coords[B][ROW], coords[B][COL], i1, i2,
                   coords[C][ROW], coords[C][COL], i2, i0);
            printf("y_wing_digit: intersection of (%d,%d) and "
                   "(%d,%d):", coords[A][ROW], coords[A][COL],
                   coords[C][ROW], coords[C][COL]);
            rc_p_t p1 = inter;
            rc_p_t pp1 = p1;
            do {
                if (    pp1->row != coords[B][ROW]
                     || pp1->col != coords[B][COL]
                ) {
                    printf(" (%d,%d)", pp1->row, pp1->col);
                }
                p1 = pp1->next;
                pp1 = p1;
            } while (p1 != NULL);
            printf("\n");
            printed = TRUE;
        } // if (!printed..
#endif
        remove_candidate("y_wing_digit", i0, kR, kC);
        if (grid[kR][kC][0] == 1) {
            cleanup_around(kR, kC);
        }
    } // if (elem[i0]..
    p = pp->next;
    pp = p;
}
free(mem_block);
} // if (coords[C][ROW]..
} // for (int i3k..
} // if (i2 > i1..
} // for (int i2k..
} // if (i2 != i0..
} // for (int i2..
} // for (int i1k..
} // for (int i1..
#ifdef LOG_IN_OUT
printf("<<< y_wing_digit (%d) ---\n", i0);
#endif
return success;
```

## intersection( )

# intersection 函数

此函数的目的是找出所有能够“看到”两个给定单元格的单元格，其中，如果一个单元格与另一个单元格属于同一行、同一列或同一宫，则称该单元格能看到另一个单元格。它通过对这两个单元格分别执行 `footprint()` 来实现，其中，一个单元格的足迹被视为它能看到的单元格列表。然后，只需确定哪些单元格同时出现在两个足迹列表中即可。

## 代码清单

清单 10-8. intersection.c

```c
/* intersection.c
 *
 * Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */

#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "footprint.h"
#include "intersection.h"

rc_p_t intersection(int r1, int c1, int r2, int c2, void *mem) {
#ifdef LOG_IN_OUT
    printf("--- intersection (%d,%d) (%d,%d) >>>\n",
           r1, c1, r2, c2
           );
#endif

    int cells_found = FALSE;
    rc_p_t retval = (rc_p_t)mem;
    rc_p_t foot1;
    rc_p_t foot2;

    // 为两个足迹分配内存
    void *mem_foots = malloc(
                       (FOOT_N * sizeof(rc_struct_t)) << 1
                       );
    if (mem_foots != NULL) {
        rc_p_t mem1 = (rc_p_t)mem_foots;
        rc_p_t mem2 = (rc_p_t)(
                  mem_foots + FOOT_N * sizeof(rc_struct_t)
                  );
        // 获取两个足迹
        foot1 = footprint(r1, c1, mem1);
        foot2 = footprint(r2, c2, mem2);
    }
    else {
        printf("*** intersection (%d,%d) (%d,%d): malloc"
               " failure\n", r1, c1, r2, c2
               );
        exit(EXIT_FAILURE);
    }

    // 构建两个足迹共有的单元格列表
    rc_p_t p = retval;
    rc_p_t p1 = foot1;
    rc_p_t p_prev = NULL;
    rc_p_t p_temp;
    do {
        rc_p_t p2 = foot2;
        do {
            if (p2->row == p1->row && p2->col == p1->col) {
                cells_found = TRUE;
                p->row = p1->row;
                p->col = p1->col;
                p_prev = p;
                p_temp = p + 1;
                p->next = p_temp;
                p = p_temp;
            }
            p_temp = p2->next;
            p2 = p_temp;
        } while (p2 != NULL);

        p_temp = p1->next;
        p1 = p_temp;
    } while (p1 != NULL);

    // 通过清除最后一个单元格的 'next' 指针来终止链表
    p_prev->next = NULL;

    free(mem_foots);

#ifdef LOG_IN_OUT
    printf("<<< intersection(%d,%d) (%d,%d) ---\n",
           r1, c1, r2, c2
           );
#endif

    return (cells_found) ? retval : NULL;
}
```

`FOOT_N` 在 `footprint.h` 中被定义为 20。

`intersection()` 并未试图识别两个足迹以何种方式重叠，而是采用暴力方法，将第一个足迹中每个单元格的坐标与第二个足迹中每个单元格的坐标进行比较。这种方法更安全，也更容易理解。

你本可以在 `intersection()` 内部为 `mem` 块分配内存，但在一个函数中分配内存而在其他地方释放是一种不良实践。这会使得追踪已分配的内存块变得更加困难，有时还会导致内存块未被释放，进而引发通常所说的“内存泄漏”。出于同样的原因，你在 `intersection()` 内部为 `footprint()` 的双重执行分配了所需的工作内存（即 `mem_foots`）。

# footprint 函数

此函数的任务是构建一个包含 20 个能够“看到”给定单元格的单元格的链表。`footprint()` 通过按行扫描整个网格来实现这一点。清单 10-9 中的关键 if 语句已用粗体标出。

## 代码清单

清单 10-9. footprint.c

```c
/* footprint.c
 *
 * Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */

#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "footprint.h"

rc_p_t footprint(int row, int col, void *mem) {
#ifdef LOG_IN_OUT
    printf("--- footprint >>>\n");
#endif

    rc_p_t rc = (rc_p_t)mem;
    int box = row/3*3+col/3;
    rc_p_t p = rc;
    rc_p_t next;
    for (int k = 0; k < 9; k++) {
        for (int j = 0; j < 9; j++) {
            if (k != row  ||  j != col) {
                if (k == row  ||  j == col  ||  k/3*3+j/3 == box) {
                    p->row = k;
                    p->col = j;
                    next = p + 1;
                    p->next = next;
                    p = next;
                } // if (k == row..
            } // if (k..
        } // for (int j..
    } // for (int k..

    // 通过清除最后一个单元格的 'next' 指针来终止链表
    p = rc + (FOOT_N - 1);
    p->next = NULL;

#ifdef LOG_IN_OUT
    printf("<<< footprint ---\n");
#endif

    return rc;
}
```

第一个 `if` 跳过了需要确定其足迹的单元格本身。第二个 `if` 则选出与目标单元格共享相同行 ID、列 ID 或宫 ID 的单元格。

## 示例

现在你已经了解了所有涉及的功能，接下来通过一个示例来看看该算法在实际中是如何工作的（见图 10-1）。

![A978-1-4842-0995-0_10_Fig1_HTML.jpg](img/A978-1-4842-0995-0_10_Fig1_HTML.jpg)

图 10-1. Y-wing 示例

你可以将 Y-wing 应用于三个单元格 `(4,5)`、`(8,5)` 和 `(6,3)`，并从浅灰色高亮的五个单元格中移除数字 1。由于其中四个单元格已经解出，Y-wing 最终移除了 `(4,3)` 中的数字 1。

# Y-wing 算法的实现细节

`pairs_find()` 找到了 19 个显性数对。当 `pairs_find()` 针对数字 1 执行 `y_wing_digit()` 时，我们开始跟踪程序的动作。因此 `i0` 等于 1。

`y_wing_digit()` 的第一个 for 循环（控制变量为 `i1`）从选择 `i1 = 1` 开始。显然，由于数对中的数字必须互不相同，`n_x_pairs[i0][i1]`（即 `n_x_pairs[1][1]`）为零，因此第二个 for 循环（控制变量为 `i1k`）从未启动。接着第一个 for 循环尝试 `i1 = 2`。这次，第二个 for 循环在 `(4,5)` 处找到了一个 `[1 2]` 数对。因此，它设置了以下值：

```
coords[A][ROW] = x_pairs[i0][i1][ROW][i1k]; // 其中 x_pairs[1][2][ROW][0] 为 4
coords[A][COL] = x_pairs[i0][i1][COL][i1k]; // 其中 x_pairs[1][2][COL][0] 为 5
coords[A][BOX] = x_pairs[i0][i1][BOX][i1k]; // 其中 x_pairs[1][2][BOX][0] 为 4
```

第三个 for 循环（控制变量为 `i2`）尝试 `i2 = 1`，但循环内紧接的 if 语句将其排除。接下来尝试 `i2 = 2`，但 `i1` 和 `i2` 不能相同，因此不存在这样的数对。于是第三个循环在进入第四个循环（控制变量为 `i2k`）之前就退出了。最后，第三个循环尝试 `i2 = 3`，并在 `(8,5)` 处找到了一个 `[2 3]` 数对，第四个循环设置了以下值：

```
coords[B][ROW] = x_pairs[i1][i2][ROW][i2k]; // 其中 x_pairs[2][3][ROW][0] 为 8
coords[B][COL] = x_pairs[i1][i2][COL][i2k]; // 其中 x_pairs[2][3][COL][0] 为 5
coords[B][BOX] = x_pairs[i1][i2][BOX][i2k]; // 其中 x_pairs[2][3][BOX][0] 为 7
```

`i2` 大于 `i1`，且单元格 A 和 B 位于同一列。因此，第四个循环内的 if 语句条件成立。

第五个 for 循环（控制变量为 `i3k`）用于查找包含 `i2` 和 `i0`（即 3 和 1）的数对，并在 `(2,7)` 处找到了一个，但第五个循环内的复杂 if 语句条件不成立。该 if 语句的目的是确保 C 和 A 不在同一单元（事实确实如此），并且 C 与 B 至少共享一个单元，但条件失败，因为 C 是 `(2,7)`，而 B 是 `(8,5)`。列表中第二个 `[3 1]` 数对位于 `(4,8)`，但由于它与 A（即 `(4,5)`）在同一行，条件也失败。最后，位于 `(6,3)` 的第三个 `[3 1]` 数对满足了所有 if 条件。因此，`y_wing_digit()` 对单元格 `(4,5)` 和 `(6,3)` 执行了 `intersection()`。

`intersection()` 返回了以下单元格列表：`(3,3)`、`(4,3)`、`(5,3)`、`(6,5)` 和 `(7,5)`。其中，只有 `(4,3)` 尚未解出且包含数字 1 的候选值，`y_wing_digit()` 将其移除。

日志条目如下：

```
y_wing_digit: (4,5):12 (8,5):23 (6,3):31
y_wing_digit: intersection of (4,5) and (6,3): (3,3) (4,3) (5,3) (6,5) (7,5)
y_wing_digit: removed 1 from (4,3)
cleanup_unit [row of (4,3)]: removed 8 from (4,4)
cleanup_unit [column of (4,3)]: removed 8 from (0,3)
cleanup_unit [row of (0,3)]: removed 3 from (0,4)
cleanup_unit [row of (0,3)]: removed 3 from (0,8)
cleanup_unit [row of (0,8)]: removed 6 from (0,4)
cleanup_unit [column of (0,8)]: removed 6 from (1,8)
cleanup_unit [column of (0,3)]: removed 3 from (6,3)
cleanup_unit [row of (6,3)]: removed 1 from (6,4)
cleanup_unit [box of (0,3)]: removed 3 from (1,4)
cleanup_unit [box of (0,3)]: removed 3 from (2,5)
```

## 总结

在本章中，你学习了 Y-wing 的实现，这将为 XY-chain 的实现奠定基础。XY-chain 是第 3 级策略，你将在第 11 章中学习，它与 line-4 策略并列为最困难的策略之一。