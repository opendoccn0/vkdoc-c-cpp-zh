# 11. 实现“XY-chain”

该策略是 Y-wing 的扩展。因此，这两个策略共享大量代码也就不足为奇了。

顶层策略函数是 `xy_chain()`（见清单 11-1）。与 `y_wing()` 类似，其目的是为 `pairs_find()` 函数（见清单 10-3、10-4、10-5 和 10-6）提供一个标准的 `f_ptr_t` 接口（见清单 3-1 中的 `def.h`）。`pairs_find()` 针对每个候选数字执行 `xy_chain_digit()`（见清单 11-2），而 `xy_chain_digit()` 又使用 `xy_chain_step()`（见清单 11-4）来追踪作为 XY-chain 策略核心的单元格链。为了确定数独网格中两个不同单元格影响的区域，`xy_chain_step()` 执行了工具函数 `intersection()`（见清单 10-8），该函数又调用了 `footprint()`（见清单 10-9）。

## 清单 11-1. `xy_chain.c`

```c
/* xy_chain.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/

#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "pairs_find.h"
#include "xy_chain.h"

int xy_chain() {
#ifdef LOG_IN_OUT
  printf("--- xy_chain >>>\n");
#endif
  int result = pairs_find(DEF_XY_CHAIN);
#ifdef LOG_IN_OUT
  printf("<<< xy_chain ---\n");
#endif
  return result;
}
```

## xy_chain_digit( )

`xy_chain_digit()` 的目的是启动以特定数字开头的链。

## 清单 11-2. `xy_chain_digit.c`

```c
/* xy_chain_digit.c
*
* 版权所有 (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/

#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "pairs_data.h"
#include "xy_chain_digit.h"
#include "xy_chain_step.h"

int xy_chain_digit(int i0) {
#ifdef LOG_IN_OUT
  printf("--- xy_chain_digit (%d) >>>\n", i0);
#endif
  int n_found = 0;
  for (int i1 = 1; i1 <= 9 && n_found == 0; i1++) {
    for (int i01 = 0; i01 < n_x_pairs[i0][i1] && n_found == 0; i01++) {
      // 标记 x_pairs[i0][i1][ROW][i01] 和 x_pairs[i0][i1][COL][i01]
      // 以避免在链中多次使用同一个单元格
      int kR01 = x_pairs[i0][i1][ROW][i01];
      int kC01 = x_pairs[i0][i1][COL][i01];
      x_pairs[i0][i1][ROW][i01] += 10;
      x_pairs[i1][i0][ROW][i01] += 10;
      // 启动链。
      {
        int kB01 = x_pairs[i0][i1][BOX][i01];
        chain_info_struct_t i0_info;
        chain_info_struct_t i1_info;
        i0_info.digit = i0;
        i1_info.digit = i1;
        i1_info.coords[ROW] = i0_info.coords[ROW] = kR01;
        i1_info.coords[COL] = i0_info.coords[COL] = kC01;
        i1_info.coords[BOX] = i0_info.coords[BOX] = kB01;
        i0_info.next = &i1_info;
        i1_info.next = NULL;
        n_found += xy_chain_step(&i0_info, 1);
      }
      // 恢复网格。
      x_pairs[i0][i1][ROW][i01] -= 10;
      x_pairs[i1][i0][ROW][i01] -= 10;
    } // for (int i01..
  } // for (int i1 = 1..
#ifdef LOG_IN_OUT
  printf("<<< xy_chain_digit (%d) ---\n", i0);
#endif
  return n_found > 0;
}
```

与 `y_wing_digit()` 类似，前两个 `for` 循环依次遍历所有包含以 `i0` 为候选数的显式数对（naked pair）的单元格。在选定链的起始单元格后，`xy_chain_digit()` 通过将其行 ID 加 10 来标记该单元格为已使用。这是为了避免 `xy_chain_step()` 在扩展链时再次使用它。选择值 10 可以简化检查：行 ID 小于 9 的单元格是空闲的，而行 ID 大于 9 的单元格已经是链的一部分。由于 `x_pairs` 是对称的，因此需要同时标记 `x_pairs[i0][i1]` 和 `x_pairs[i1][i0]`。显然，`xy_chain_digit()` 在处理完一个单元格后会恢复原始的行 ID，以便同一个单元格可以用于其他链。

为了启动链，`xy_chain_digit()` 构建了前两个链接，分别对应第一个数对中的每个数字（关于链接类型的定义，请参见清单 11-3 中的 `chain_info_struct`），并将其传递给 `xy_chain_step()`（请参见清单 11-4）。

## 清单 11-3. `xy_chain_step.h`

```c
/* xy_chain_step.h
*
* XY-Chain 策略：沿链移动直至末端。
*
* 返回被移除的候选数数量。
*
* 版权所有 (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/

#ifndef XY_CHAIN_STEP
#define XY_CHAIN_STEP

typedef struct chain_info_struct *chain_info_struct_p;

typedef struct chain_info_struct {
  int number;
  int coords[3];
  chain_info_struct_p next;
} chain_info_struct_t;

extern int chain_length;
int xy_chain_step(chain_info_struct_p info, int depth);

#endif
```

结构体 `chain_info_struct` 包含一个候选数字、该候选数所在单元格的坐标，以及一个指向同类型结构体（即链的下一个链接）的指针。

## xy_chain_step( )

这里是完成所有工作的地方。这个函数相当庞大，但我从不赞成将一个大型函数拆分成多个独立的函数，除非有“自然”的方法可以做到。在这种情况下，我认为将算法分散到多个函数中会显得笨拙且令人困惑。

## 清单 11-4. `xy_chain_step.c`

```c
/* xy_chain_step.c
*
* 版权所有 (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/

#include <stdio.h>
#include <stdlib.h>
#include "cleanup_around.h"
```

#include "def.h"
#include "intersection.h"
#include "pairs_data.h"
#include "remove_candidate.h"
#include "xy_chain_step.h"

#define MAX_DEPTH 8

int chain_length;

int xy_chain_step(chain_info_struct_p info, int depth) {
#ifdef LOG_IN_OUT
	printf("--- xy_chain_step (%d) >>>\n", depth);
#endif

	int n_found = 0;
	chain_info_struct_p next = info->next;
	chain_info_struct_p ix_info_p;

	do {
		ix_info_p = next;
		next = ix_info_p->next;
	} while (next != NULL);

	int i0 = info->digit;
	int ix = ix_info_p->digit;

	for (int iy = 1; iy <= 9 && n_found == 0; iy++) {
		for (int ixy = 0; ixy < n_x_pairs[ix][iy] && n_found == 0; ixy++) {
			int kRxy = x_pairs[ix][iy][ROW][ixy];
			if (kRxy < 9) {
				int kCxy = x_pairs[ix][iy][COL][ixy];
				int kBxy = x_pairs[ix][iy][BOX][ixy];

				if (    kRxy == ix_info_p->coords[ROW]
				     || kCxy == ix_info_p->coords[COL]
				     || kBxy == ix_info_p->coords[BOX]
				) {
					int found_something_this_time = FALSE;

					if (iy == i0 && depth > 2) {
						int printed = FALSE;
						void *mem_block = malloc(MAX_INTER_N * sizeof(struct rc_struct));
						if (mem_block == NULL) {
							printf("*** xy_chain_step: malloc failure\n");
							exit(EXIT_FAILURE);
						}

						int kR0 = info->coords[ROW];
						int kC0 = info->coords[COL];
						rc_p_t inter = intersection(kR0, kC0, kRxy, kCxy, mem_block);

						// 检查相交单元格是否包含 i0 作为候选数。
						rc_p_t p = inter;
						rc_p_t pp = p;
						while (p != NULL) {
							int kR = pp->row;
							int kC = pp->col;

							if (kR < 9 && grid[kR][kC][i0]) {
								found_something_this_time = TRUE;
								n_found++;
#ifdef LOG_XY_CHAIN
								if (!printed && !silent) {
									printf("xy_chain_step: (%d,%d):%d", info->coords[ROW], info->coords[COL], info->digit);
									next = info->next;
									printf("%d", next->digit);
									do {
										chain_info_struct_p next1 = next->next;
										if (next1 != NULL) {
											printf(" (%d,%d):%d%d", next1->coords[ROW], next1->coords[COL], next->digit, next1->digit);
										}
										next = next1;
									} while (next != NULL);
									printf(" (%d,%d):%d%d\n", kRxy, kCxy, ix, iy);
									printf("xy_chain_step: intersection of (%d,%d) and (%d,%d):", kR0, kC0, kRxy, kCxy);
									rc_p_t p = inter;
									rc_p_t pp = p;
									do {
										printf(" (%d,%d)", pp->row, pp->col);
										p = pp->next;
										pp = p;
									} while (p != NULL);
									printf("\n");
									printed = TRUE;
								} // if (!printed..
#endif

								{ // 扫描整个链以确定其长度，并更新 chain_length
									chain_info_struct_p info1 = info->next;
									chain_length = 1;
									do {
										chain_length++;
										chain_info_struct_p info2 = info1->next;
										info1 = info2;
									} while (info1 != NULL);
								}

								remove_candidate("xy_chain_step", i0, kR, kC);
								if (grid[kR][kC][0] == 1) {
									cleanup_around(kR, kC);
								}
							} // if (elem[i0]..

							p = pp->next;
							pp = p;
						}

						free(mem_block);
					} // if (iy..

					if (!found_something_this_time) {
						// 链需要被扩展
						x_pairs[ix][iy][ROW][ixy] += 10;
						x_pairs[iy][ix][ROW][ixy] += 10;

						chain_info_struct_t iy_info;
						iy_info.digit = iy;
						iy_info.coords[ROW] = kRxy;
						iy_info.coords[COL] = kCxy;
						iy_info.coords[BOX] = kBxy;
						iy_info.next = NULL;
						ix_info_p->next = &iy_info;

						// 继续沿着链前进
						if (depth < MAX_DEPTH) {
							n_found += xy_chain_step(info, depth + 1);
						}

						// 清理后续工作
						ix_info_p->next = NULL;
						x_pairs[ix][iy][ROW][ixy] -= 10;
						x_pairs[iy][ix][ROW][ixy] -= 10;
					} // if (!found_something_this_time..
				} // if (kRxy ==..
			} // if (kRxy <..
		} // for (int ixy..
	} // for (int iy..

#ifdef LOG_IN_OUT
	printf("<<< xy_chain_step (%d) ---\n", depth);
#endif

	return n_found;
}
```

`xy_chain_step()` 会遍历当前链直至其末端，并将指向最后一个链接的指针保存在 `ix_info_p` 中。为方便起见，它还会将当前链的第一个和最后一个数字分别存储在 `i0` 和 `ix` 中。前两个 `for` 循环会遍历所有包含 `ix` 的数对，其中第二个 `for` 循环内部的 `if` 语句确保该单元格不是当前链中已包含的单元格。如果该单元格尚未被使用，`xy_chain_step()` 会保存其坐标。此时，`xy_chain_step()` 可以方便地访问以下信息：

`i0`：链的第一个数字；

`ix`：当前链的最后一个数字；

`iy`：与 `ix` 配对的数字，该数字可以完成或扩展当前链；

`kRxy`、`kCxy`、`kSxy`：包含 `[ix iy]` 数对的单元格的单位 ID。

检查
```
if (    kRxy == ix_info_p->coords[ROW]
     || kCxy == ix_info_p->coords[COL]
```

```markdown
`|| kSxy == ix_info_p->coords[BOX]`

`) {`

确保包含 `[ix iy]` 的单元格与当前链的最后一个单元格至少共享一个单位——也就是说，新单元格与上一个单元格是相连的。

下一个 if 语句会判断新数字（即 `iy`）是否与初始数字（即 `i0`）相同，但同时也会确保当前链至少包含两个单元格。`iy == i0` 告诉你已经到达链的末端，但为什么还要检查链的长度呢？

如果移除了对链长度的检查，那么当 `depth == 2` 时，链就可能被完成。这意味着加上新单元格后，链的长度将达到 3。例如，链可能由单元格 `(4,2)`（数对 `[3 1]`）、`(4,0)`（数对 `[1 5]`）和 `(3,0)`（数对 `[5 3]`）组成。这将是一个 Y-wing！

实际上，你可以忽略 Y-wing 策略，直接将其作为 XY-chain 的一个特例来处理，但许多网站都会讨论 Y-wing。此外，通用的 XY-chain 实现起来更复杂，理解起来也更困难。因此，将其分开描述和实现是合理的。

所以，你只需要将 2 改为 1，就能让 XY-chain 函数处理 Y-wing。不过在实际应用中，考虑到 Y-wing 是第 2 级策略，XY-chain 是第 3 级策略，并且只有当所有第 2 级策略都无效时才会尝试第 3 级策略，你还需要禁用 Y-wing 以便 XY-chain 接管。如果完全移除这个检查，可能会出现链只包含两个单元格的情况。例如，`(4,2)` 与 `[3 1]` 和 `(4,0)` 与 `[1 3]`。但这种情况已经由裸数对策略处理了！

无论如何，在 `iy == i0` 检查之后，链就完成了。然而，你仍然需要检查是否存在 `i0` 候选数，可以从那些既能看见链的初始单元格又能看见坐标为 `(kRxy,kCxy)` 的单元格中移除。在分配一块内存来存储单元格列表后，`xy_chain_step()` 会执行 `intersection(kR0, kC0, kRxy, kCxy, mem_block)`，其中 `(kR0,kC0)` 是初始单元格的坐标。

如果你移除打印日志条目的部分，就可以轻松理解 while 循环。

如果 `iy == i0` 检查失败，或者 `depth <= 2`，或者 do 循环没有找到任何可移除的 `i0` 候选数，那么 `found_something_this_time` 将保持为 `FALSE`。这意味着你可以尝试扩展链。通过将包含 `[ix iy]` 数对的单元格追加到链中，并递归执行 `xy_chain_step()` 来实现这一点。

当遇到一个不会导致候选数被移除的 `i0` 实例时，你会扩展链，这一事实意味着链中的数对可以包含 `i0`，并且你不能将这些单元格从链中移除。这就解释了为什么在检查 `grid[kR][kC][i0]` 是否为真之前，需要满足 `kR` 小于 9 的条件。无论如何，使用标记过的行 ID（即加上了 10 的 ID）来索引数独网格会导致不可预测的结果。

你可能已经注意到，`xy_chain_step()` 最多只会递归调用自身八次。链越长，内存耗尽的风险就越高，而且无论如何，寻找包含超过九个单元格的链似乎都不太合理。

以下是一个包含最长可能链的日志条目示例：

```
xy_chain_step: (4,2):13 (3,0):35 (3,6):58 (3,2):84 (5,1):49 (7,1):94 (7,5):47 (2,5):75 (2,1):51

xy_chain_step: intersection of (4,2) and (2,1): (0,2) (1,2) (2,2) (3,1) (4,1) (5,1)

xy_chain_step: removed 1 from (2,2)
```

像往常一样，让我们稍微详细地看一个例子。

## 示例

图 11-1 展示了数字 9 的一条短链，它始于 `(8,1)`，终于 `(0,0)`。这条链允许你移除 `(1,1)`、`(6,0)` 和 `(8,1)` 中数字 9 的候选数，因为它们能被链两端的 9 所看到。

![A978-1-4842-0995-0_11_Fig1_HTML.gif](img/A978-1-4842-0995-0_11_Fig1_HTML.gif)

图 11-1.

XY-链示例

如果你将清单 11-5 所示的代码添加到 `pairs_find.c` 中（该代码已在源文件中，但被注释掉了），你将获得清单 11-6 中重现的数对列表。

清单 11-5. `pairs_find( )` – 显示数对列表

```c
for (int i1 = 1; i1 <= 9; i1++) {

if (n_x_pairs[i1][0] > 0) {

printf("\ntotal #pairs for %d: %d\n", i1,

n_x_pairs[i1][0]

);

}

for (int i2 = 1; i2 <= 9; i2++) {

if (n_x_pairs[i1][i2] > 0) {

printf("%d %d [%d]:", i1, i2,

n_x_pairs[i1][i2]

);

for (int kkk = 0;

kkk < n_x_pairs[i1][i2];

kkk++

) {

printf(" (%d,%d)", x_pairs[i1][i2][0][kkk],

x_pairs[i1][i2][1][kkk]

);

}

printf("\n");

}

}

}
```

清单 11-6. `pairs_find( )` – 数对列表示例

```
total #pairs for 1: 3

1 5 [2]: (0,1) (2,2)

1 9 [1]: (8,1)

total #pairs for 2: 3

2 7 [2]: (4,0) (4,2)

2 9 [1]: (1,1)

total #pairs for 3: 2

3 9 [2]: (2,7) (8,7)

total #pairs for 4: 7

4 5 [1]: (0,8)

4 7 [2]: (7,2) (7,6)

4 8 [1]: (6,8)

4 9 [3]: (0,0) (1,5) (2,5)

total #pairs for 5: 3

5 1 [2]: (0,1) (2,2)

5 4 [1]: (0,8)

total #pairs for 7: 4

7 2 [2]: (4,0) (4,2)

7 4 [2]: (7,2) (7,6)

total #pairs for 8: 1

8 4 [1]: (6,8)

total #pairs for 9: 7

9 1 [1]: (8,1)

9 2 [1]: (1,1)

9 3 [2]: (2,7) (8,7)

9 4 [3]: (0,0) (1,5) (2,5)
```

在尝试数字 1 到 8 无果后，`pairs_find()` 为数字 9 执行 `xy_chain_digit()`。`xy_chain_digit()` 从单元格 `(8,1)` 中的数对 `[9 1]` 开始，构建链接链 `{9,(8,1)} -> {1,(8,1)} -> NULL`，并将其传递给 `depth` 设置为 1 的 `xy_chain_step()`。

深度 1：`xy_chain_step()` 尝试使用前两个 for 循环寻找一个 `[1 iy]` 数对，仅在 `iy == 5` 时成功。找到的 `[1 5]` 位于 `(0,1)`。它将新单元格添加到链中，形成 `{9,(8,1)} -> {1,(8,1)} -> {5,(0,1)} -> NULL`，并以 `depth` 设置为 2 递归执行自身。

深度 2：`xy_chain_step()` 的前两个 for 循环寻找 `[5 iy]` 数对，立即在 `(0,1)` 找到了 `[5 1]` 数对，但该数对已被上一次 `xy_chain_step()` 的执行更改为 `(10,1)`，因此因其行 ID（即 `kRxy`）大于 9 而被丢弃。随后，它在 `(2,2)` 找到了另一个 `[5 1]` 数对。这次，`xy_chain_step()` 接受该数对并将其添加到链中，形成 `{9,(8,1)} -> {1,(8,1)} -> {5,(0,1)} -> {1,(2,2)} -> NULL`。之后，它以 `depth` 设置为 3 递归调用自身。

深度 3：`xy_chain_step()` 的前两个 for 循环寻找 `[1 iy]` 数对，发现所有包含 1 的三个数对都已被占用（即它们的单元格行 ID 大于 9）。因此，它返回 0。

深度 2：`xy_chain_step()` 通过执行以下代码移除链的最后一个单元格：

```c
ix_info_p->next = NULL;

x_pairs[ix][iy][ROW][ixy] -= 10;
```

`x_pairs[iy][ix][ROW][ixy] -= 10;`

通过这样做，它将链恢复到开始执行时的状态：`{9,(8,1)} -> {1,(8,1)} -> {5,(0,1)} -> NULL`。回到第二个 `for` 循环语句，发现两个 `[5 1]` 数对都已被尝试过。循环结束，控制权传递给第一个 `for` 循环，该循环首先将 `iy` 设置为 2，然后设置为 3。在这两种情况下，第二个 `for` 循环都无法找到数对。但是，当第一个 `for` 循环将 `iy` 设置为 4 时，第二个循环在 `(0,8)` 找到了一个 `[5 4]` 数对。由于新单元格与 `(0,1)` 共享一个单元，`xy_chain_step()` 将其添加到链中，形成 `{9,(8,1)} -> {1,(8,1)} -> {5,(0,1)} -> {4,(0,8)} -> NULL`，并以 `depth` 设置为 3 递归执行自身。

深度 3：`xy_chain_step()` 的前两个 `for` 循环寻找 `[4 iy]` 数对，在 `(0,8)` 找到了 `[5 4]`，但它已被占用。然后，它们在 `(7,2)` 和 `(7,6)` 找到了 `[4 7]`，但由于它们不与 `(0,8)` 共享任何单元而被丢弃。下一个数对，即 `(6,8)` 中的 `[4 8]`，通过了所有检查。因此，`xy_chain_step()` 将其添加到链中，形成 `{9,(8,1)} -> {1,(8,1)} -> {5,(0,1)} -> {4,(0,8)} -> {8,(6,8)} -> NULL`，并以 `depth` 设置为 4 递归执行自身。

深度 4：`xy_chain_step()` 的前两个 `for` 循环发现只有一个 `[8 iy]` 数对，显然它已被占用。我说“显然”是因为我们只有在数对中找到一个数字后才会执行 `xy_chain_step()`。现在，如果该数字只出现在一个数对中，那么这个数对正是最初将我们带到 `xy_chain_step()` 的那个，因此肯定已经被占用。由于无事可做，`xy_chain_step()` 返回 0。

深度 3：`xy_chain_step()` 在寻找更多 `[4 iy]` 数对之前，将链恢复为 `{9,(8,1)} -> {1,(8,1)} -> {5,(0,1)} -> {4,(0,8)} -> NULL`。它在 `(0,0)` 找到了 `[4 9]`。由于 `iy == i0` 且 `depth > 2`，`xy_chain_step()` 执行 `intersection(8,1,0,0,mem_block)`，该函数返回以下单元格列表：`(0,1)`、`(1,1)`、`(2,1)`、`(6,0)`、`(7,0)` 和 `(8,0)`。其中三个单元格包含需要移除的数字 9 的候选数：`(1,1)`、`(6,0)` 和 `(8,0)`。生成的日志条目如下：

```
xy_chain_step: (8,1):91 (0,1):15 (0,8):54 (0,0):49
xy_chain_step: intersection of (8,1) and (0,0): (0,1) (1,1) (2,1) (6,0) (7,0) (8,0)
xy_chain_step: removed 9 from (1,1)
cleanup_unit [row of (1,1)]: removed 2 from (1,2)
cleanup_unit [column of (1,1)]: removed 2 from (6,1)
xy_chain_step: removed 9 from (6,0)
xy_chain_step: removed 9 from (8,0)
```

`xy_chain_step()` 在寻找更多数对和数字之前，将链恢复为 `{9,(8,1)} -> {1,(8,1)} -> {5,(0,1)} -> {4,(0,8)} -> NULL`，但这次 `n_found == 3`。因此，`xy_chain_step()` 离开前两个 `for` 循环并返回 3。实际上，准确地说，第二个 `for` 循环因没有更多的 `[4 9]` 数对而退出，第一个 `for` 循环因 9 是最后一个可用数字而退出。但两个循环中都存在条件 `n_found == 0`，以便在移除候选数时终止它们，无论数字是什么，或者是否还有可用的数对。

深度 2：`xy_chain_step()` 将链恢复为 `{9,(8,1)} -> {1,(8,1)} -> {5,(0,1)} -> NULL` 并返回 3。

深度 1：`xy_chain_step()` 将链恢复为 `{9,(8,1)} -> {1,(8,1)} -> NULL` 并返回 3。

深度 0：`xy_chain_digit()` 通过以下代码移除 `x_pairs` 中最后两个单元格的标志：

```
x_pairs[i0][i1][ROW][i01] -= 10;  // 即 x_pairs[9][1][ROW][0] -= 10;
x_pairs[i1][i0][ROW][i01] -= 10;  // 即 x_pairs[1][9][ROW][0] -= 10;
```

然后返回 `TRUE`。

`pairs_find()` 退出数字循环，因为 9 是最后一个数字，但如果是其他任何数字，它也会做同样的事情，因为它只在 `result` 为 `FALSE` 时继续执行。退出循环后，它释放分配的内存并返回 `TRUE`。

## 总结

一旦你学会了如何实现本章讨论的 XY-链，第 12 章将不会带来任何问题。你将学习到 Solver 实现的最后一个策略：第 3 级“矩形”。