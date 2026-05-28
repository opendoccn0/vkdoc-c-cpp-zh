# 15. 生成数独

要生成一个有效的数独谜题，你需要完成以下两个步骤：先生成一个完整的数独终盘，然后从中移除一些数字，使得仅凭剩下的提示数能推导出唯一解。

这听起来简单，实则不然——尤其是检查解是否唯一的那部分工作。

接下来我要介绍的数独生成器，是我编写的第四个版本。前三个生成器都较为笨拙，它们使用了我为求解器开发的策略，并且因为我做出的一些糟糕选择而受到了严重影响。

## 生成已解的数独

当我开始着手开发生成器时，我已经知道我想要生成大量的数独。因此，我从一开始就内置了文件支持。清单 15-1 展示了全局定义文件，而清单 15-2 则展示了生成器的开头部分，直至并包括生成已解数独的代码。

清单 15-1. `def.h`——生成器的全局定义

```c
/* def.h
*
* Definitions and declarations
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/

#ifndef DEF
#define DEF

// General definitions
#define FALSE  0
#define TRUE   1

// Used in some strategies for clarity
#define ROW 0
#define COL 1
#define BOX 2

extern char *unit_names[3];

// grid declarations
extern char grid[9][9];
extern char row[9][9][2];
extern char col[9][9][2];
extern char box[9][9][2];
extern char solved[9][9];

// Flags
extern int silent;

// Patch because Windows doesn't recognize srandom() and random()
#ifdef __WIN32__
#define srandom srand
#define random rand
#endif

#endif
```

在 Mac 和 PC 上使用不同的随机数生成器带来的副作用是：使用相同随机种子生成的谜题在两个系统上是不同的。我认为这不是问题。我用 `srand()` 和 `rand()` 执行了大量测试，并且相当确信，即使每个单独的谜题不同，第 16 章中的统计分析仍然是完全有效的。

清单 15-2. `sudoku_gen.c`——第 1 部分：生成已解的数独

```c
/* sudoku_gen.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include "brute_comp.h"
#include "count_solved.h"
#include "def.h"
#include "display.h"
#include "display_string.h"
#include "fill.h"
#include "inconsistent_grid.h"
#include "inconsistent_unit.h"
#include "init.h"
#include "in_box.h"
#include "list_solved.h"
#include "multi_html.h"
#include "save_html.h"

#define LOG_TO_FILE___NO
#define FILE_NAME "puzzles.txt"
#define SAVE_HTML_PUZZLE
#define SAVE_HTML_SOLUTION

// N_GRIDS is defined in multi_html.h.
// When N_GRIDS is between 2 and 5, it triggers the creation of multi-grid
// puzzles. With any other value, the Generator creates a classic Sudoku.
#define DO_MULTI_GRID (N_GRIDS >= 2  &&  N_GRIDS <= 5)

// Parameters
#define N_SET_QUADS 5
#define N_SET_PAIRS 10
#define N_SET_CELLS 0
#define ADDITIONAL_CELLS TRUE
#define FIRST_SEED 123456
#define N_SEEDS 1

// Global variables
char *unit_names[3] = {"row", "column", "box"};
char grid[9][9];
char row[9][9][2];
char col[9][9][2];
char box[9][9][2];
char puzzle[9][9];
int silent = FALSE;

// Variables and functions local to this module
char solved[9][9];
int r_1[81];
int c_1[81];
int k_cell;
int remove_quads(int k_puz);
int remove_pairs(int k_puz);
void make_clue_list(void);
int remove_clues(int k_puz);
void remove_more_clues(int k_puz);
int check_uniqueness(void);

// The following table identifies the box of grid 0 that overlaps with other
// grids when creating multi-grid Sudokus.
// The first box refers to puzzle0 and second one to the other puzzle:
//
// N_GRIDS  kPuz=1  kPuz=2  kPuz=3  kPuz=4
//     2    b0-b8
//     3    b0-b8   b8-b0
//     4    b0-b8   b8-b0   b2-b6
//     5    b0-b8   b8-b0   b2-b6   b6-b2
//
// Puzzle:     0   1   2   3   4
int box0[] = {-1,  0,  8,  2,  6};

//======================================================================== main

int main(int argc, char *argv[]) {
  printf("*** sudoku_gen ***\n");
  char mess[32];
  int n_seeds = N_SEEDS;
  int k_try = 0;

#if DO_MULTI_GRID
  // When creating multi-grid puzzles, set n_seed to the number of
  // puzzles that are needed and prepare to write the puzzles to file
  n_seeds = N_GRIDS;
#endif

  // Open a file to log the results
  FILE *fp = NULL;
#ifdef LOG_TO_FILE
  fp = fopen(FILE_NAME, "a");
  if (fp == NULL) {
    printf("无法打开文件 '%s' 进行读取\n", FILE_NAME);
    return EXIT_FAILURE;                                                //==>
  }
#endif

  // 尝试给定范围内的所有种子
```

## 数独生成器代码解析

```c
unsigned long start_time = clock();

for (int k_seed = 0; k_seed < n_seeds; k_seed++) {

int seed = FIRST_SEED + k_seed;

srand(seed);

int brute_result;

int n;

// 不断重复生成，直到找到唯一解

char puzzle_string[82];

char solution_string[82];

do {

// 生成一个已解出的数独

do { init(); } while (fill());

// 保存已解出的数独

for (int k = 0; k < 9; k++) {

for (int j = 0; j < 9; j++) {

solved[k][j] = grid[k][j];

puzzle[k][j] = grid[k][j];

}

}
```

乍一看，可执行代码开始之前的定义与求解器的定义类似。我会在需要时讲解参数，但请先关注数独网格的定义。生成数独时，与求解数独不同，无需跟踪候选数。因此，网格数组少了一个维度，未解单元格直接设为 0。

另外请注意，除了 `grid[9][9]`，还有 `puzzle[9][9]` 和 `solved[9][9]`。生成器在此存储一个谜题及其参考解，之后必须将同一谜题的所有后续尝试解与之匹配，以确保唯一性。

如你所见，你使用 `FIRST_SEED` 和 `N_SEEDS`，配合后续 `for` 循环的控制变量 `k_seed`，为每个要生成的谜题设定不同的伪随机序列。有效种子是 0 到 2,147,483,647 之间的任意值，每个值生成器都极有可能产生不同的谜题。你无法保证不同种子一定产生不同谜题，但在创建了数千个谜题后，我尚未遇到不成立的情况。

注释“此模块的变量和函数”下方声明的函数，是我从主程序中拆分出来的代码片段，旨在使代码更易理解，尽管主程序只执行它们一次。我会在讲解到移除线索时解释这些变量和函数。

变量 `n` 和 `brute_result` 的用途也会随着本章的推进而逐渐清晰。

清单 15-2 未显示与 `do` 循环关联的 `while` 条件，但 `do` 之前的解释性注释暂时足以说明问题。我们一步一步来。

第一个有趣的部分在于语句：

`do { init(); } while (fill());`

这就是你完成所有生成工作的地方。要理解它，你需要查看 `init()` 和 `fill()`（分别见清单 15-3 和清单 15-4）。

### 生成器的 `init()`

清单 15-3. 生成器的 init.c

```c
/* init.c
 *
 * 版权所有 (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */

#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "init.h"

void init() {
  // 初始化数独数组
  for (int k = 0; k < 9; k++) {
    for (int j = 0; j < 9; j++) {
      grid[k][j] = 0;
      row[k][j][0] = k;
      row[k][j][1] = j;
      col[j][k][0] = k;
      col[j][k][1] = j;
      box[k/3*3+j/3][k%3*3+j%3][0] = k;
      box[k/3*3+j/3][k%3*3+j%3][1] = j;
    }
  }
}
```

生成器的 `init()` 比第 3 章中描述的求解器对应函数更简单，因为生成器的数独网格不跟踪单元格候选数，而且也没有输入字符串需要处理。因此，你只需初始化四个数组：`grid[][]`、`row[][][]`、`col[][][]` 和 `box[][][]`。

### `fill()`

清单 15-4. fill.c

```c
/* fill.c
 *
 * 版权所有 (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */

#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "display.h"
#include "fill.h"
#include "fill_digit.h"

int fill(void) {
  int problem_found = FALSE;
  int i;
  int kkount = 0;
  for (i = 1; i <= 9 && kkount < 729; i++) {
    int kount = 0;
    do {
      kount++;
      problem_found = fill_digit((char)i);
      if (!silent) printf("fill %d [%d %d]: %s\n",
              i, kount, kkount, (problem_found) ? "failed" : "succeeded"
              );
    } while (problem_found && kount < 9);
    if (problem_found) {
      for (int k = 0; k < 9; k++) {
        for (int j = 0; j < 9; j++) {
          if (grid[k][j] == i || grid[k][j] == i-1) grid[k][j] = 0;
        }
      }
      i -= 2;
    } // if (problem_found..
    kkount++;
  }
  return problem_found || kkount >= 729;
}
```

`fill()` 使用 `fill_digit()` 逐个数字（从 1 到 9）填充数独网格。正如你将在下一节中看到的，`fill_digit()` 依赖随机生成器从可用单元格中选择。由于在 9x9 矩阵中，不可能的组合远多于有效的数独，`fill_digit()` 经常失败。发生这种情况时，`fill()` 会清除当前数字，并从上一个数字重新尝试。它从当前数字减去 2，因为 `i` 会在 `for` 循环末尾自动递增。这导致以 `i` 减 1 的状态重新进入 `for` 循环内的代码。

但这不能无限进行下去。因此，在循环 729 次后，`fill()` 放弃并返回失败指示。然后，主程序中的 `do` 循环通过执行 `init()` 清理数独网格，并重新启动 `fill()`。为什么是 729？它是 9 乘以 81（即 9 的立方）。这似乎是个不错的值。实际要求是尝试次数显著大于 81，这样 `fill()` 就不会轻易放弃。

如果你将 `silent` 设为 `FALSE` 启动生成器，以下是 `fill()` 记录到标准输出的一个示例：

```
fill 1 [1 0]: succeeded
fill 2 [1 1]: succeeded
fill 3 [1 2]: succeeded
fill 4 [1 3]: succeeded
fill 5 [1 4]: succeeded
fill 6 [1 5]: succeeded
fill 7 [1 6]: failed
fill 7 [2 6]: failed
fill 7 [3 6]: succeeded
fill 8 [1 7]: failed
fill 8 [2 7]: failed
fill 8 [3 7]: failed
fill 8 [4 7]: failed
fill 8 [5 7]: succeeded
fill 9 [1 8]: succeeded
```

以下是另一个包含回溯的示例。

```
fill 1 [1 0]: succeeded
fill 2 [1 1]: succeeded
fill 3 [1 2]: succeeded
fill 4 [1 3]: succeeded
fill 5 [1 4]: failed
fill 5 [2 4]: succeeded
fill 6 [1 5]: failed
fill 6 [2 5]: failed
fill 6 [3 5]: succeeded
```


`fill 7 [1 6]: failed`

`fill 7 [2 6]: failed`

`fill 7 [3 6]: failed`

`fill 7 [4 6]: failed`

`fill 7 [5 6]: failed`

`fill 7 [6 6]: failed`

`fill 7 [7 6]: failed`

`fill 7 [8 6]: failed`

`fill 7 [9 6]: failed`

`fill 6 [1 7]: failed`

`fill 6 [2 7]: failed`

`fill 6 [3 7]: failed`

`fill 6 [4 7]: failed`

`fill 6 [5 7]: succeeded`

`fill 7 [1 8]: failed`

`fill 7 [2 8]: failed`

`fill 7 [3 8]: failed`

`fill 7 [4 8]: succeeded`

`fill 8 [1 9]: succeeded`

`fill 9 [1 10]: succeeded`

两个示例都成功解出了数独，日志中最后一条记录显示 `fill()` 成功放置了 9，证实了这一点。但现在来看看 `fill_digit()`（见清单 15-5），其中包含一个有趣的算法。

### `fill_digit()`

清单 15-5\. fill_digit.c

```c
/* fill_digit.c
 *
 * Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */

#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "fill_digit.h"

int fill_digit(char i) {
    const int other_box[9][2][2] = {  // [当前宫格][行/列][..]
        {/* 0 */ {-1    }, {-1    }},
        {/* 1 */ { 0, -1}, {-1    }},
        {/* 2 */ { 0,  1}, {-1    }},
        {/* 3 */ {-1    }, { 0, -1}},
        {/* 4 */ { 3, -1}, { 1, -1}},
        {/* 5 */ { 3,  4}, { 2, -1}},
        {/* 6 */ {-1    }, { 0,  3}},
        {/* 7 */ { 6, -1}, { 1,  4}},
        {/* 8 */ { 6,  7}, { 2,  5}},
    };
    int solved_cells[2][9] = {{-1, -1, -1, -1, -1, -1, -1, -1, -1}};
    int problem_found = FALSE;
    int n_cells;
    int cell[9][2];

    for (int kB = 0; kB < 9 && !problem_found; kB++) {
        problem_found = TRUE;
        n_cells = 0;
        for (int k = 0; k < 9; k++) {
            int kR = box[kB][k][ROW];
            int kC = box[kB][k][COL];
            if (grid[kR][kC] == 0) {
                int rc[2];
                rc[ROW] = kR;
                rc[COL] = kC;
                int conflict = FALSE;
                for (int kRC = 0; kRC < 2 && !conflict; kRC++) {
                    int kkS = other_box[kB][kRC][0];
                    if (kkS >= 0) {
                        if (rc[kRC] == solved_cells[kRC][kkS]) {
                            conflict = TRUE;
                        }
                        else {
                            kkS = other_box[kB][kRC][1];
                            if (kkS >= 0 && rc[kRC] == solved_cells[kRC][kkS]) {
                                conflict = TRUE;
                            }
                        }
                    } // if (kkS..
                } // for (int kRC..
                if (!conflict) {
                    cell[n_cells][ROW] = kR;
                    cell[n_cells][COL] = kC;
                    n_cells++;
                }
            } // if (grid[kR][kC]..
        } // for (int k..
        // 选取宫格中的一个单元格
        if (n_cells > 0) {
            problem_found = FALSE;
            int kE = rand() % n_cells;
            solved_cells[ROW][kB] = cell[kE][ROW];
            solved_cells[COL][kB] = cell[kE][COL];
            grid[solved_cells[ROW][kB]][solved_cells[COL][kB]] = i;
        }
    } // for (int kB..

    if (problem_found) {
        // 将网格恢复至初始状态
        for (int m = 0; m < 9 && solved_cells[ROW][m] >= 0; m++) {
            grid[solved_cells[ROW][m]][solved_cells[COL][m]] = 0;
        }
    }

    return problem_found;
}
```

要理解该算法的工作原理，首先必须清楚 `other_box` 的用途及其结构。为了方便起见，我在此处将图 15-1 作为带有宫格 ID 的图示重现，该图你已在第 1 章中作为图 1-3 见过。

![A978-1-4842-0995-0_15_Fig1_HTML.jpg](img/A978-1-4842-0995-0_15_Fig1_HTML.jpg)

图 15-1. 宫格 ID（重复）

想象一下，你希望在每个宫格中放置一个数字 7（仅仅因为我喜欢 7）。从宫格 0 开始，你可以将其放在任意位置。

当你想在宫格 1 中放置一个 7 时，必须确保它所在的行不同于宫格 0 中已放置的 7 所在的行。而当你想在宫格 2 中放置一个 7 时，你只剩下一个行可选，因为宫格 2 中可用的行取决于宫格 0 和 1 中已被 7 占据的行。

如果将上一段中所有“行”字替换为“列”字，那么对宫格 1 和 2 的推理同样适用于宫格 3 和 6。

宫格 4 则不同，因为要找出哪些单元格仍可用于放置 7，你必须排除宫格 3 中已使用的行和宫格 1 中已使用的列。

你已经明白了。最困难的宫格是宫格 8（显然假设你按顺序处理宫格），因为排除宫格 6 和 7 中已使用的行以及宫格 2 和 5 中已使用的列后，你只剩下一个单元格。

无论如何，就行而言，一个宫格最多依赖于另外两个宫格；就列而言，也最多依赖于另外两个宫格。`other_box` 的目的就是存储这些依赖关系。它的第一个索引是宫格 ID，从 0 到 8。第二个索引区分行和列（记住 `ROW` 是 0，`COL` 是 1）。第三个维度存储每个宫格所依赖的宫格 ID。例如，`other_box[5][ROW][0]` 包含 3，`other_box[5][ROW][1]` 包含 4，因为宫格 5 必须避免与宫格 3 和 4 的行冲突。类似地，`other_box[5][COL][]` 包含 2 和 -1，因为宫格 5 必须避免与宫格 2 的列冲突。-1 表示在处理宫格 5 时，没有其他宫格的列需要考虑。这就是为什么 `other_box[0][ROW][]` 和 `other_box[0][COL][]` 的第一个位置都设置为 -1：宫格 0 不依赖于任何其他宫格。

如果你认为 `fill_digit()` 永远不会失败，请再想想。你没有考虑到的是，随着 `fill()` 从数字 1 处理到 9，数独网格中可用的位置越来越少。`fill_digit(1)` 总是会成功，`fill_digit(2)` 几乎总是成功，`fill_digit(3)` 很可能成功，以此类推。但是当你处理到较大的数字时，可能就没有解了。事实上，即使是第二个数字的放置也可能失败。如果你不信，请看图 15-2。你会把宫格 8 的 2 放在哪里？

![A978-1-4842-0995-0_15_Fig2_HTML.jpg](img/A978-1-4842-0995-0_15_Fig2_HTML.jpg)

图 15-2. 一次失败的 `fill_digit()`


# 数独生成算法详解

## fill_digit()函数与回溯机制

因为它可能失败，所以`fill_digit()`有必要记住它已求解的数独网格中所有单元格的坐标，以便在必要时将修改过的单元格恢复为原始的空闲状态。如果不这样做，它就必须每次都从宫格 0 开始，并希望成功。实际上，`fill_digit()`的行为就像试图通过回溯到最后一个分叉点来寻找迷宫路径，而不是在每次遇到死胡同时都回到入口。数组`solved_cells`记录了`fill_digit()`已经完成的工作：每当它为某个宫格找到解时，它就会将该坐标保存在`solved_cells`中。例如，在图 15-2 的例子中，当算法将宫格 7 的 1 放置在`(6,3)`时，它会按如下方式更新`solved_cells`：
```
solved_cells[ROW][7] = 6;
solved_cells[COL][7] = 3;
```

对于每个宫格（即对于`kB`从 0 到 8 的每个值），控制变量为`k`的 for 循环会将当前宫格中所有尚未求解且不与当前宫格所依赖的宫格中包含相同数字的单元格冲突的单元格坐标保存到数组`cell`中。

举个例子，让我们跟踪一下在图 15-2 的情况下，当`fill_digit()`为数字 2 处理宫格 5 时，控制变量为`k`的 for 循环内部发生了什么。在处理完宫格 0 到 4 之后，`solved_cells`包含以下值：
```
宫格 ID:  0  1  2  3  4  5  6  7  8
solved_cells[ROW]:  0  2  1  4  5 -1 -1 -1 -1
solved_cells[COL]:  1  4  6  2  3  x  x  x  x
```
其中`x`表示未定义，因为`fill_digit()`没有初始化列字段。

`k == 0`设置`kR = box[5][0][ROW]`（即 3）并且`kC = box[5][0][COL]`（即 6）。由于`grid[3][6]`为 0，`fill_digit()`将`rc[ROW]`设置为 3，`rc[COL]`设置为 6，之后它进入控制变量`kRC`设置为`ROW`的 for 循环，并按如下方式设置`kkS`：
```
kkS = other_box[5][ROW][0]   // 即 3
```
这意味着`solved_cells[ROW][kkS] == 4`。宫格 3 中包含 2 的单元格位于第 4 行。由于`rc[ROW] == 3`，这意味着没有冲突。`fill_digit()`将`kkS`设置为`other_box`中存储的第二个值：
```
kkS = other_box[5][ROW][1]   // 即 4
```
如果当前格子仅与另一个格子存在行依赖关系，那么`kkS`的第二个值将是 -1。实际上，你需要将`rc[ROW]`与以下内容进行比较：
```
solved_cells[ROW][4] == 5
```
包含数字 2 的格子 4 位于第 5 行。同样，这里没有冲突。for 循环继续执行，此时`kRC`被设置为`COL`。这一次：
```
kkS = other_box[5][COL][0]   // 即 2
```
这意味着`solved_cells[COL][2] == 6`。包含数字 2 的格子 2 位于第 6 列。但这与`rc[COL]`完全相同！`conflict`被设置为`TRUE`，这导致以`kRC`为控制变量的 for 循环退出，并且跳过将格子坐标保存到`cell`中的步骤。

当`k == 1`时，下一次迭代意味着`kR = box[5][1][ROW] = 3`，`kC = box[5][1][COL] = 7`。这个格子是空闲的，并且不会引起任何冲突。因此，`fill_digit()`可以保存其坐标：
```
cell[0][ROW] = 3;
cell[0][COL] = 7;
n_cells = 1;
```
当`k`超过 8 时，for 循环退出，并且`cell = (3,7), (3,8)`，`n_cells = 2`。也就是说，`fill_digit()`在格子 5 中有两个格子可以选择放置数字 2。在示例中，它随机选择了`(3,8)`，这导致无法在格子 8 中放置数字 2。

## 移除线索以生成谜题

从概念上讲，这很简单：只要谜题有唯一解，就一次移除一个线索。当你发现谜题有多个解时，回退一次移除操作，谜题就完成了。

然而，在实践中，从一次移除多个线索开始是有意义的。首先，因为你无论如何对线索过多的谜题不感兴趣；其次，因为你可以对称地移除线索组，从而使生成的谜题看起来有些对称。没有逻辑上的理由偏好更对称的谜题，但它们更赏心悦目。

你可以先移除一些四元组格子，然后移除一些二元组格子，最后再移除单个格子。为此，你需要列出所有可能的对称四元组、所有可能的对称二元组以及所有格子。然后，以随机顺序排列列表中的元素，这样在需要时就可以按顺序遍历这些列表。另一种方法是在需要时随机选取四元组、二元组和格子，但提前准备好列表会更整洁。

图 15-3 展示了一些对称四元组格子的示例。总共有 20 种可能的四元组，你可以通过将左上角格子放置在图 15-3 中所有灰色位置来识别它们。

![A978-1-4842-0995-0_15_Fig3_HTML.jpg](img/A978-1-4842-0995-0_15_Fig3_HTML.jpg)

图 15-3. 对称四元组格子的示例

图 15-4 展示了一些对称二元组格子的示例。总共有 40 种可能的二元组，要识别它们全部，你只需将其中一个格子放置在图 15-4 的灰色区域中。

![A978-1-4842-0995-0_15_Fig4_HTML.jpg](img/A978-1-4842-0995-0_15_Fig4_HTML.jpg)

图 15-4. 对称二元组格子的示例

清单 15-6 展示了生成器中移除线索的部分。

**清单 15-6. sudoku_gen.c——第 2 部分：从四元组、二元组和格子中移除线索**

```c
//========= 移除 N_SET_QUADS 个四元组线索
if (N_SET_QUADS > 0) {
    int success = remove_quads(k_seed);
    if (!success) {
        brute_result = BRUTE_COMP_DIFFERENT;
        goto skip;                                          //==>
    }
}

//========= 移除 N_SET_PAIRS 个二元组线索
if (N_SET_PAIRS > 0) {
    int success = remove_pairs(k_seed);
    if (!success) {
        brute_result = BRUTE_COMP_DIFFERENT;
        goto skip;                                          //==>
    }
}

//========= 移除 N_SET_CELLS 个单个线索，然后继续移除更多
make_clue_list();
k_cell = 0;
if (N_SET_CELLS > 0) {
    int success = remove_clues(k_seed);
    if (!success) {
        brute_result = BRUTE_COMP_DIFFERENT;
        goto skip;                                          //==>
    }
    if (ADDITIONAL_CELLS && k_cell < 81) remove_more_clues(k_seed);
}
```

如你所见，生成器执行`remove_quads()`来移除`N_SET_QUADS`个四元组，执行`remove_pairs()`来移除`N_SET_PAIRS`个二元组，并执行`remove_clues()`来移除`N_SET_CELLS`个单个线索。变量`k_cell`是在模块开头定义的变量之一。稍后你将看到，生成器使用它来跟踪已移除或尝试移除的随机单个线索的数量。如果在移除`N_SET_CELLS`个单个线索后，`k_cell`尚未达到 81 且`ADDITIONAL_CELLS`被设置，这意味着生成器尚未耗尽可以尝试移除的线索列表。因此，它会通过执行`remove_more_clues()`来尝试移除更多单个线索。

请注意我是如何使用`goto`语句跳出嵌套循环的。对许多程序员来说，使用`goto`是一种禁忌，但为了避免在此处使用`goto`，你不得不添加四个 if 语句。这会增加最大缩进层级，最终降低代码的可读性。编程是一项理性的活动，不应沦为禁忌的奴隶。

`goto skip` 语句会导致跳转到大型 `do` 循环的末尾，而该循环的 `while` 条件你仍需查看。当它被执行时，生成器会从 `do` 处重新开始，从头填充一个新的数独，然后再次尝试先移除四元线索组，接着是成对线索，最后是单个线索。

在清单 15-7 中，请跟随 `remove_quads()` 内部发生的情况：

## 清单 15-7. sudoku_gen.c – `remove_quads()`

```c
#define N_QUADS 20

int remove_quads(int kPuz) {
    // 构建一个待四元化的随机单元格列表
    int r_4[N_QUADS];
    int c_4[N_QUADS];
    {
        char quads[9][9] = {{0}};
        for (int k = 0; k < N_QUADS; k++) {
            int kR;
            int kC;
            do {
                int kk = rand() % N_QUADS;
                kR = kk >> 2;
                kC = kk - (kR << 2);
            } while (quads[kR][kC] > 0);
            r_4[k] = kR;
            c_4[k] = kC;
            quads[kR][kC] = 1;
        }
    }
    // 更改四元组，直到得到匹配的解
    int k_quad = -1;
    int n_quads = 0;
    while (n_quads < N_SET_QUADS && k_quad < N_QUADS-1) {
        k_quad++;
        n_quads++;
        int quad[4][2] = {{0}}; // [索引][行/列]
        int kR = r_4[k_quad];
        int kC = c_4[k_quad];
        quad[0][ROW] = kR;
        quad[0][COL] = kC;
        quad[1][ROW] = kR;
        quad[1][COL] = 8 - kC;
        if (kR == 4) {
            quad[2][ROW] = kC;
            quad[2][COL] = kR;
            quad[3][ROW] = 8 - kC;
            quad[3][COL] = kR;
        }
        else {
            quad[2][ROW] = 8 - kR;
            quad[2][COL] = kC;
            quad[3][ROW] = 8 - kR;
            quad[3][COL] = 8 - kC;
        }
        if (!silent) printf("已移除四元组 %d:", k_quad);
        for (int k = 0; k < 4; k++) {
            int kR = quad[k][ROW];
            int kC = quad[k][COL];
            // 以下 'if' 仅在创建多网格谜题时需要
            if (kPuz == 0  ||  !in_box(kR, kC, overlapping_box[kPuz])) {
                grid[kR][kC] = 0;
            }
            if (!silent) printf("(%d,%d)", kR, kC);
        }
        if (!silent) printf("\n");
        // 移除后保存数独谜题
        for (int k = 0; k < 9; k++) {
            for (int j = 0; j < 9; j++) {
                puzzle[k][j] = grid[k][j];
            }
        }
        // 使用 brute() 求解并查看解是否匹配
        // 参考解
        int brute_result = brute_comp();
        if (!silent) printf("移除四元组 %d 后的暴力求解结果: %s\n",
                            k_quad, brute_comp_err[brute_result]
        );
        // 如果不匹配，则回溯
        if (brute_result != BRUTE_COMP_OK) {
            if (!silent) printf("回溯上一个四元组\n");
            puzzle[kR][kC] = solved[kR][kC];
            puzzle[kR][8-kC] = solved[kR][8-kC];
            puzzle[8-kR][kC] = solved[8-kR][kC];
            puzzle[8-kR][8-kC] = solved[8-kR][8-kC];
            n_quads--;
        }
        // 将谜题恢复到求解前的状态
        for (int k = 0; k < 9; k++) {
            for (int j = 0; j < 9; j++) {
                grid[k][j] = puzzle[k][j];
            }
        }
    } // while (n_quads..
    int success = n_quads == N_SET_QUADS;
    if (!silent) {
        if (success) {
            printf("移除四元组后剩余 %d 个线索\n", count_solved());
            display();
            // 移除四元组后保存数独谜题
            for (int k = 0; k < 9; k++) {
                for (int j = 0; j < 9; j++) {
                    grid[k][j] = puzzle[k][j];
                }
            }
        }
        else {
            printf("移除四元组时无唯一解。运行中止。\n");
        }
    }
    return success;
} // remove_quads
```

`remove_quads()` 的第一部分生成可被四元化的随机单元格列表——即图 15-3 中灰色区域的单元格。为此，它会持续执行

```c
int kk = random() % N_QUADS;
kR = kk >> 2;
kC = kk - (kR << 2);
```

直到在数独网格上找到一个空闲位置。右移两位和左移两位操作分别等同于除以 4 和乘以 4。我一直喜欢用位移操作来替换除以或乘以 2 的幂的运算。对于优化编译器来说，这没有区别，但对我来说，这有点怀旧地提醒了我过去不得不处理汇编语言的日子。当然，欢迎你将 `>> 2` 替换为 `/4`，将 `<< 2` 替换为 `*4`。顺便提一下，左移周围的括号是不必要的。它们之所以存在，只是因为 Eclipse 否则会发出不合理的警告。

无论如何，`remove_quads()` 会将其选中的单元格的行列坐标保存在 `r_4` 和 `c_4` 中。

该函数的第二部分是 `remove_quads()` 实际从数独网格中移除四元线索组的地方。它使用 `k_quad` 变量来标识当前正在移除的四元组，并使用 `n_quad` 来计数已移除的四元组。它首先将四个对称单元格的坐标保存在 `quad[][]` 中，然后通过以下循环移除它们（此处去掉了注释和 `printf`）：

```c
for (int k = 0; k < 4; k++) {
    int kR = quad[k][ROW];
    int kC = quad[k][COL];
    if (kPuz == 0  ||  !in_box(kR, kC, overlapping_box[kPuz])) {
        grid[kR][kC] = 0;
    }
}
```

使从坐标 `(kR,kC)` 的单元格中移除线索成为条件性的原因将在第 18 章中变得清晰，届时你将了解多网格数独（武士数独是其特例）。在那里，你还会找到 `in_box()` 的描述。目前，你可以简单地忽略它，因为在生成经典数独时，`kPuz` 始终为 0。因此，该条件始终为真，坐标 `(kR,kC)` 处的线索总是被移除。

移除线索后，`remove_quads()` 将数独网格保存到恰如其名的变量 `puzzle` 中，并尝试使用暴力算法（在下一节中解释）求解它。如果暴力求解的结果与移除前的数独网格（即存储在数组 `solved` 中的网格）不匹配，`remove_quads()` 会将数独网格恢复到移除当前四元组之前的状态，并尝试下一个四元组。

为避免混淆，或许我应该在此重申：`solved` 存储参考解，`grid` 是各种算法执行工作的场所，而 `puzzle` 则用于在生成过程的不同阶段保存谜题的当前状态。

## 清单 15-8. sudoku_gen.c – `remove_pairs()`

`remove_pairs()`（见清单 15-8）与 `remove_quads()` 非常相似。

```c
#define N_PAIRS 40

int remove_pairs(int kPuz) {
    // 构建一个待配对的随机单元格列表
    int r_2[N_PAIRS];
    int c_2[N_PAIRS];
    {
        char pairs[9][9] = {{0}};
```

# 数独生成器中的线索移除逻辑

## 概述

在移除了 `N_SET_QUADS` 中定义数量的四元组后，生成器会移除数对，但前提是移除四元组时执行的暴力算法成功找到了与原始解匹配的解。然后，在移除了 `N_SET_PAIRS` 中定义数量的数对后，生成器会移除单个线索，但同样，前提是移除数对时执行的暴力算法成功找到了与原始解匹配的解。

当涉及到移除单个线索时，你需要做一些细微的调整（参见清单 15-9 和清单 15-10）。

## 清单 15-9. sudoku_gen.c – `make_clue_list()`

```c
void make_clue_list() {
  char singles[9][9] = {{0}};
  for (int k = 0; k < 81; k++) {
    int kR;
    int kC;
    do {
      int kk = rand() % 81;
      kR = kk / 9;
      kC = kk - kR * 9;
    } while (singles[kR][kC] > 0);
    r_1[k] = kR;
    c_1[k] = kC;
    singles[kR][kC] = 1;
  }
} // make_clue_list
```

第一个区别是，线索列表的创建和移除设定数量单个线索的操作必须在不同的函数中。这是必要的，因为当 `N_SET_CELLS == 0` 时，生成器也需要一个随机单个线索的列表。四元组的单元格列表位于 `remove_quads()` 内部，数对的单元格列表位于 `remove_pairs()` 内部，但如果单个线索的单元格列表位于 `remove_clues()` 内部，那么只有当 `N_SET_CELLS > 0` 时才会创建它。这将导致你无法将 `N_SET_CELLS` 设置为 0，同时仍然通过将 `ADDITIONAL_CELLS` 设置为 `TRUE` 来移除额外的线索。

第二个区别是，你必须将 `k_cell`（它相当于 `remove_quads()` 中的 `k_quad` 和 `remove_pairs()` 中的 `k_pair`）保持在 `remove_clues()` 函数外部，否则生成器会丢失已移除的单个线索的记录，并且无法移除额外的单个线索。

## 清单 15-10. sudoku_gen.c – `remove_clues()`

```c
int remove_clues(int kPuz) {
  int success = TRUE;
  int n_cells = 0;
  while (n_cells < N_SET_CELLS && success) {
    int kR;
    int kC;
    do {
      kR = r_1[k_cell];
      kC = c_1[k_cell];
      if (grid[kR][kC] == 0) {
        if (!silent) printf("1 单元格 %d: (%d,%d) 与四元组"
                            " 或数对重叠\n", k_cell, kR, kC);
      }
      k_cell++;
    } while (grid[kR][kC] == 0 && k_cell < 81);
    if (k_cell > 81) {
      if (!silent) printf("1 移除 %d 个线索后没有更多可用单元格。"
                          " 运行中止。\n", n_cells);
      success = FALSE;
    }
    // 以下 'if' 仅在创建多网格谜题时需要
    else if (kPuz == 0  ||  !in_box(kR, kC, overlapping_box[kPuz])) {
      grid[kR][kC] = 0;
      n_cells++;
      if (!silent) printf("1 线索移除 %d, 移除"
                          " 单元格 %d: (%d,%d)\n", n_cells, k_cell-1, kR, kC);
      // 移除后保存数独谜题
      for (int k = 0; k < 9; k++) {
        for (int j = 0; j < 9; j++) {
          puzzle[k][j] = grid[k][j];
        }
      }
      // 使用 brute() 求解，并检查解是否与参考解匹配
      // 参考解
      int brute_result = brute_comp();
      if (!silent) printf("移除数对 %d 后的暴力求解结果: %s\n",
                          k_pair, brute_comp_err[brute_result]);
      // 如果不匹配，则回溯
      if (brute_result != BRUTE_COMP_OK) {
        if (!silent) printf("回溯上一对数对\n");
        puzzle[kR][kC] = solved[kR][kC];
        puzzle[8-kR][8-kC] = solved[8-kR][8-kC];
        n_pairs--;
      }
      // 将谜题恢复至求解前的状态
      for (int k = 0; k < 9; k++) {
        for (int j = 0; j < 9; j++) {
          grid[k][j] = puzzle[k][j];
        }
      }
    } // if (k_pair..
  } // while (n_pairs..
  int success = n_pairs == N_SET_PAIRS;
  if (!silent) {
    if (success) {
      printf("移除数对后剩余 %d 个线索\n", count_solved());
      display();
      // 移除数对后保存数独谜题
      for (int k = 0; k < 9; k++) {
        for (int j = 0; j < 9; j++) {
          grid[k][j] = puzzle[k][j];
        }
      }
    }
    else {
      printf("移除数对时无唯一解。运行中止。\n");
    }
  }
  return success;
} // remove_pairs
```

```
if (!silent) printf("1 移除单元格 %d 后的暴力求解结果: %s\n",
    k_cell-1, brute_comp_err[brute_result]
);

// 如果不匹配，则回溯
if (brute_result != BRUTE_COMP_OK) {
    if (!silent) printf("1 回溯上一个单元格\n");
    puzzle[kR][kC] = solved[kR][kC];
    n_cells--;
}

// 将谜题恢复至求解前的状态
for (int k = 0; k < 9; k++) {
    for (int j = 0; j < 9; j++) {
        grid[k][j] = puzzle[k][j];
    }
}

} // if (k_cell.. else ..
} // while (n_cells..

if (success) {
    // 移除单个线索后保存数独谜题
    for (int k = 0; k < 9; k++) {
        for (int j = 0; j < 9; j++) {
            grid[k][j] = puzzle[k][j];
        }
    }
    if (!silent) {
        printf("移除 %d 个单个线索后剩余 %d 个线索\n",
            count_solved(), n_cells
        );
        display();
    }
}

return success;
} // remove_clues
```

对于初始测试，你可以将 `N_SET_QUADS` 设置为 5，`N_SET_PAIRS` 设置为 10，`N_SET_CELLS` 设置为 0。在生成器执行 `remove_more_clues()` 之前，结果是一个包含 `81 – N_SET_QUADS*4 - N_SET_PAIRS*2 - N_SET_CELLS*0 = 41` 个线索的谜题。

`remove_more_clues()`（参见清单 15-11）与其他 `remove_` 函数的主要区别在于，它会一直运行，直到暴力算法无法找到解为止。之后，它只需要恢复最后移除的线索，就能得到一个有效的谜题。这就是生成器最小化每个谜题中线索数量的方法。

清单 15-11\. sudoku_gen.c – remove_more_clues()

```
void remove_more_clues(int kPuz) {
    int brute_result;
    do {
        int kR;
        int kC;
        do {
            kR = r_1[k_cell];
            kC = c_1[k_cell];
            if (grid[kR][kC] == 0) {
                if (!silent) printf("2 单元格 %d: (%d,%d) 与四元组"
                    " 或数对重叠\n", k_cell, kR, kC
                );
            }
            k_cell++;
        } while (grid[kR][kC] == 0 && k_cell < 81);

        // 以下 'if' 的第二部分仅在创建
        // 多网格谜题时需要
        if (k_cell <= 81  &&
            (kPuz == 0  ||  !in_box(kR, kC, overlapping_box[kPuz]))
        ) {
            grid[kR][kC] = 0;
            if (!silent) printf("2 线索移除 %d, 移除"
                " 单元格 %d: (%d,%d)\n", 81-count_solved(), k_cell-1, kR, kC
            );
            // 移除后保存数独谜题
            for (int k = 0; k < 9; k++) {
                for (int j = 0; j < 9; j++) {
                    puzzle[k][j] = grid[k][j];
                }
            }
            // 使用 brute() 求解，并检查解是否与参考解匹配
            brute_result = brute_comp();
            if (!silent) printf("2 移除单元格 %d 后的暴力求解结果: %s\n",
                k_cell-1, brute_comp_err[brute_result]
            );
            // 将谜题恢复至求解前的状态
            for (int k = 0; k < 9; k++) {
                for (int j = 0; j < 9; j++) {
                    grid[k][j] = puzzle[k][j];
                }
            }
        } // if (k_cell..
    } while (brute_result == BRUTE_COMP_OK && k_cell < 81);

    // 恢复最后移除的线索
    if (brute_result != BRUTE_COMP_OK) {
        int kR = r_1[k_cell-1];
        int kC = c_1[k_cell-1];
        puzzle[kR][kC] = solved[kR][kC];
    }
} // remove_more_clues
```

### `brute_comp()`

此函数具有双重目的：尝试执行暴力算法以解决数独谜题，并分析其结果（参见清单 15-12 和清单 15-13）。

清单 15-12\. brute_comp.h

```
/* brute_comp.h
 *
 * 通过执行 brute() 解决数独，然后将结果与参考值进行比较
 *
 * 返回码见下方
 *
 * 版权所有 (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */

#ifndef BRUTE_COMPARE
#define BRUTE_COMPARE

// 如果你修改了以下列表，请相应修改 brute_comp_err
#define BRUTE_COMP_OK            0
#define BRUTE_COMP_DIFFERENT     1
#define BRUTE_COMP_TIMEOUT       2
#define BRUTE_COMP_INCONSISTENT  3
#define BRUTE_COMP_IMPOSSIBLE    4
#define BRUTE_COMP_PROBLEM       5

extern const char *brute_comp_err[];
int brute_comp(void);

#endif
```

清单 15-13\. brute_comp.c

```
/* brute_comp.c
 *
 * 版权所有 (C) 2015  Giulio Zambon  - http://zambon.com.au/
 *
 */

#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#include "brute.h"
#include "brute_comp.h"
#include "def.h"
#include "inconsistent_grid.h"

// 这些明文消息必须与 brute_comp.h 中定义的代码匹配
const char *brute_comp_err[] = {
    /* 0 */ "与参考值相同",
    /* 1 */ "与参考值不同",
    /* 2 */ "超时",
    /* 3 */ "网格不一致",
    /* 4 */ "谜题无解",
    /* 5 */ "未知结果"
};

int brute_comp() {
    int result = BRUTE_COMP_PROBLEM;
    int brute_result = brute();

    switch (brute_result) {
        case BRUTE_SUCCESSFUL:
            result = BRUTE_COMP_OK;
            for (int kk = 0; kk < 9 && result == BRUTE_COMP_OK; kk++) {
                for (int jj = 0; jj < 9 && result == BRUTE_COMP_OK; jj++) {
                    if (solved[kk][jj] != grid[kk][jj]) result = BRUTE_COMP_DIFFERENT;
                }
            }
            if (inconsistent_grid()) result = BRUTE_COMP_INCONSISTENT;
            break;
        case BRUTE_IMPOSSIBLE:
            result = BRUTE_COMP_IMPOSSIBLE;
            break;
        case BRUTE_TIMEOUT:
```

`result = BRUTE_COMP_TIMEOUT;`
`break;`
`default:`
`result = BRUTE_COMP_PROBLEM;`
`break;`
`}`
`return result;`
`}`

`brute_comp()`的代码几乎微不足道。请注意，与依赖分析策略进行回溯的求解器不同，生成器采用了真正的暴力方法，因此无需包含求解器的策略。使用暴力解决数独的有趣算法位于`brute()`中（参见清单 15-14 和清单 15-15）。

## 清单 15-14. `brute.h`

```c
/* brute.h
*
* 通过暴力解决数独
*
* 返回码见下方
*
* 版权所有 (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/
#ifndef BRUTE
#define BRUTE

#define BRUTE_SUCCESSFUL  0
#define BRUTE_IMPOSSIBLE -1
#define BRUTE_TIMEOUT    -2
#define BRUTE_MAX_TIME 10

int brute(void);

#endif
```

## 清单 15-15. `brute.c`

```c
/* brute.c
*
* 版权所有 (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include "brute.h"
#include "def.h"
#include "inconsistent_unit.h"

int brute() {
    int result = BRUTE_SUCCESSFUL;
    unsigned long start_time = clock()/CLOCKS_PER_SEC;
    unsigned long this_time;
    char initial[9][9];

    for (int k = 0; k < 9; k++) {
        for (int j = 0; j < 9; j++) {
            initial[k][j] = grid[k][j];
        }
    }

    int k = 0;
    int j = 0;
    do {
        do {
            if (initial[k][j] == 0) {
                int i = grid[k][j] + 1;
                if (i > 9) {
                    grid[k][j] = 0;
                    do {
                        do { j--; } while (j >= 0 && initial[k][j] != 0);
                        if (j < 0) {
                            k--;
                            if (k < 0) {
                                result = BRUTE_IMPOSSIBLE;
                                goto done;                                        //==>
                            }
                            j = 8;
                        }
                    } while (initial[k][j] != 0);
                } // if (i..
                else {
                    grid[k][j] = i;
                    int kB = k/3*3+j/3;
                    if (    !inconsistent_unit("row", k, row[k])
                         && !inconsistent_unit("column", j, col[j])
                         && !inconsistent_unit("box", kB, box[kB])
                       ) {
                        j++;
                    }
                } // if (i.. else
            } // if (initial[k][j]..
            else {
                j++;
            }
            this_time = clock()/CLOCKS_PER_SEC;
            if (this_time - start_time > BRUTE_MAX_TIME) {
                result = BRUTE_TIMEOUT;
                goto done;                                                        //==>
            }
        } while (j < 9);
        k++;
        j = 0;
    } while (k < 9);

done:
    return result;
}
```

超时时间间隔`BRUTE_MAX_TIME`设为10秒完全是随意的。我只是觉得等待更长时间很无聊，而且在大多数情况下，即使是在几年前的老电脑上，10秒也足够用暴力法解出一个谜题了。

该算法在概念上很简单：按顺序遍历所有未解单元格，并尝试用1来求解。如果1与其他数字冲突，则尝试2。如果2也导致冲突，则尝试3，依此类推，直到找到一个不引起任何冲突的数字。此时，进入下一个单元格并执行相同操作。如果1到9的所有数字都导致冲突，则清空该单元格，回退到上一个单元格，并递增在那里找到的数字。该算法会反复前进和回退，直到完成数独。不过，其实现并非易事。为了解释其工作原理，请参考图15-5中的示例。它展示了一个在移除五个四元组、十个对子和四个单独单元格后生成的谜题。

![A978-1-4842-0995-0_15_Fig5_HTML.jpg](img/A978-1-4842-0995-0_15_Fig5_HTML.jpg)

图 15-5.
一个需要用`brute()`求解的谜题

要理解`brute()`，请重点关注`grid[k][j]`出现在赋值语句左侧的代码行。这样的行只有两处，为了让你更容易理解，我已将它们加粗显示。`grid[k][j] = i`是`brute()`尝试一个数字的地方，而`grid[k][j] = 0`则是它在回退到上一个单元格之前重置当前单元格的地方。

如果你在`brute()`尝试一个数字的语句之后插入一个`printf`来显示行、列和数字，你将得到清单15-16中所示的条目列表（仅限1078个条目中的前140个）。

### 清单 15-16. 追踪`brute()`

`(0,1)1 (0,1)2 (0,3)1 (0,3)2 (0,3)3 (0,3)4 (0,5)1 (0,5)2 (0,5)3 (0,7)1 (0,7)2 (0,7)3 (0,7)4 (0,7)5 (0,7)6 (0,7)7 (0,7)8 (0,7)9 (0,5)4 (0,5)5 (0,5)6 (0,5)7 (0,5)8 (0,5)9 (0,3)5 (0,3)6 (0,3)7 (0,3)8 (0,3)9 (0,1)3 (0,1)4 (0,1)5` `(0,1)6` `(0,3)1 (0,3)2 (0,3)3 (0,3)4 (0,5)1 (0,5)2 (0,7)1 (0,7)2 (0,7)3 (0,8)1 (0,8)2 (0,8)3 (0,8)4 (0,8)5 (0,8)6 (0,8)7 (0,8)8 (1,1)1 (1,1)2 (1,4)1 (1,4)2 (1,4)3 (1,4)4 (1,4)5 (1,4)6 (1,4)7 (1,4)8 (1,4)9 (1,5)1 (1,6)1 (1,6)2 (1,6)3 (1,6)4 (1,6)5 (1,6)6 (1,6)7 (1,7)1 (1,7)2 (1,7)3 (1,7)4 (1,7)5 (1,7)6 (1,7)7 (1,7)8 (1,7)9 (1,6)8 (1,6)9 (1,5)2 (1,5)3 (1,5)4 (1,5)5 (1,5)6 (1,5)7 (1,5)8 (1,5)9 (1,1)3 (1,1)4 (1,1)5 (1,1)6 (1,1)7 (1,4)1 (1,4)2 (1,4)3 (1,4)4 (1,4)5 (1,4)6 (1,4)7 (1,4)8 (1,4)9 (1,5)1 (1,6)1 (1,6)2 (1,7)1 (1,7)2 (1,7)3 (1,7)4 (1,7)5 (1,7)6 (1,7)7 (1,7)8 (1,7)9 (1,6)3 (1,6)4 (1,6)5 (1,6)6 (1,6)7 (1,6)8 (1,6)9 (1,5)2 (1,5)3 (1,5)4 (1,5)5 (1,5)6 (1,5)7 (1,5)8 (1,5)9 (1,1)8` `(1,1)9` `(0,8)9 (0,7)4 (0,7)5 (0,7)6 (0,7)7 (0,7)8 (0,7)9 (0,5)3 (0,7)1`

从图15-5的谜题左上角开始扫描，第一个未解单元格是`(0,1)`。由于未解单元格用零表示，因此语句

`int i = grid[k][j] + 1;`

将`i`设置为1。由于`i`不大于9，`brute()`将`grid[0][1]`设置为1并打印第一个条目。

但是第 0 行已经有一个 `1` 了。因此，为第 0 行调用的 `inconsistent_unit()` 发现了一个不一致，并且 `j`（即列索引）没有递增。控制权返回到第二个 `do` 语句的开头，使用相同的行和列 ID，在此处你将 `i` 设置为 `2`。

由于 `i` 仍然不大于 `9`，`brute()` 将 `grid[0][1]` 设置为 `2`，打印第二个条目，并执行 `inconsistent_unit()`。这次没有不一致，`brute()` 将 `j` 递增到 `2`。由于 `initial[0][3] == 1`（即该单元格已解），`brute()` 将 `j` 递增到 `3` 并打印清单 15-16 中的第三个条目。

从这些条目中，你可以看到 `brute()` 在成功用 `4` 求解 `(0,3)` 之前，尝试用 `1`、`2` 和 `3` 均失败。类似地，`brute()` 用 `3` 求解了 `(0,5)`。但是当 `brute()` 尝试求解 `(0,7)` 时，它发现所有数字都导致冲突。结果，测试 `i > 9` 成功，并且 `(0,7)` 被重置为 `0`。

赋值语句 `grid[k][j] = 0` 后面的两个 `do` 循环的目的是使之前由 `brute()` 求解的单元格成为当前单元格。你不能简单地递减 `j` 来回到前一列，因为你可能正位于一行的第一个单元格。在这种情况下，前一个单元格位于上一行。此外，当前单元格紧邻的前一个单元格可能在进入 `brute()` 之前就已经被求解了。

在这个例子中，从 `(0,7)` 开始，`do { j--; } while (j >= 0 && initial[k][j] != 0);` 中的 `do` 循环迭代了两次，并将 `j` 设置为 `5`。`(0,5)` 的当前值是 `3`。这就是为什么 `(0,7)9` 之后的条目是 `(0,5)4`。不幸的是，没有其他值可以求解 `(0,5)`。`(0,3)` 也是同样的情况。结果是 `(0,1)` 被逐步递增到 `6`（第一个加粗条目）。

一切顺利了一段时间：`brute()` 试探性地完成了第 0 行的求解 (961472538) 并开始处理第 1 行。但在 81 个条目之后，它发现以当前的第 0 行，没有数字可以求解 `(1,1)`（第二个加粗条目）。

这次，从 `(1,1)` 开始，回溯 `do` 循环 `do { j--; } while (j >= 0 && initial[k][j] != 0);` 退出时 `j` 被设置为 -1。

结果，`k`（行 ID）从 `1` 递减到 `0`，并且 `j` 被设置为 `8`。这种“回绕”就是 `brute()` 通过行首进行回溯的方式。请注意，如果 `k` 低于 `0`，则意味着该谜题无解。你知道正在查看的谜题是可解的（因为你从一个有效的已完成网格开始生成它），但是当你将使用 `brute()` 来彻底验证解的唯一性时，这个检查将是必要的。

你之前将 `(0,8)` 保留为 `8`，正如你所见，`(1,1)9` 之后的条目是 `(0,8)9`。事实证明，还需要进一步的回溯，但到现在为止，你应该已经对 `brute()` 的工作原理有了相当清晰的认识。

## 用于生成器的 `inconsistent_unit()`

正如我之前对 `init()` 所做的那样，我将求解器版本的 `inconsistent_unit()` 适配到了生成器数独网格的更简单表示上（见清单 15-17）。`inconsistent_grid()` 本质上与求解器的版本相同，如清单 3-17 所示。

**清单 15-17. 用于生成器的 `inconsistent_unit.c`**

```c
/* inconsistent_unit.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/

#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "inconsistent_unit.h"

int inconsistent_unit(char *what, int kG, char unit[9][2]) {
  int result = FALSE;
  int i_vect[10] = {0};
  for (int k = 0; k < 9 && !result; k++) {
    int kR = unit[k][ROW];
    int kC = unit[k][COL];
    int i = grid[kR][kC];
    if (i > 0) {
      if (i_vect[i] == FALSE) {
        i_vect[i] = TRUE;
      }
      else {  // 我们遇到了重复的解
        result = TRUE;
      }
    } // if (i..
  } // for (int k..
  return result;
}
```

## 检查解的唯一性

移除线索后便得到了一个有效的数独谜题。但你必须完全确定其解是唯一的。此时，唯一性的验证仅基于一个事实：即通过暴力破解得到的谜题解与参考解完全相同。

但尚不清楚所有不同的解题方式是否都会得到相同的有效解。为确保万无一失，生成器会执行如代码清单 15-18 所示的 `check_uniqueness()` 函数。`check_uniqueness()` 函数本身如代码清单 15-19 所示。

**代码清单 15-18. sudoku_gen.c——第 3 部分：检查唯一性**

```c
//========= 检查解是否真正唯一
brute_result = check_uniqueness();
```

**代码清单 15-19. sudoku_gen.c – check_uniqueness()**

```c
int check_uniqueness() {
  int brute_result = BRUTE_COMP_OK;
  int incr = -8;
  while (incr < 9 && brute_result != BRUTE_COMP_DIFFERENT) {
    for (int k = 0; k < 9 && brute_result != BRUTE_COMP_DIFFERENT; k++) {
      for (int j = 0; j < 9 && brute_result != BRUTE_COMP_DIFFERENT; j++) {
        if (puzzle[k][j] == 0) {
          for (int kk = 0; kk < 9; kk++) {
            for (int jj = 0; jj < 9; jj++) {
              grid[kk][jj] = puzzle[kk][jj];
            } // for (int jj..
          } // for (int kk..
          grid[k][j] = solved[k][j] + incr;
          int kB = k/3*3+j/3;
          if (    grid[k][j] < 1
               || grid[k][j] > 9
               || inconsistent_unit("row", k, row[k])
               || inconsistent_unit("column", j, col[j])
               || inconsistent_unit("box", kB, box[kB])
          ) {
            grid[k][j] = 0;
          }
          else {
            brute_result = brute_comp();
          } // if (grid[k][j]..
        } // if (puzzle[k]j]..
      } // for (int j..
    } // for (int k..
    incr++;
    if (incr == 0) incr++;
  } // while (incr..
  return brute_result;
} // check_uniqueness
```

# 数独生成器的唯一性检查与生成器完成

## 检查解的唯一性

对于谜题中每个未解出的单元格，`check_uniqueness()` 会尝试所有与参考解中数字不同的可能数字。例如，对于图 15-5 所示的谜题，参考解中解出 `(0,1)` 的数字是 1。因此，生成器会尝试在将 `(0,1)` 设置为 2，然后设置为 3、4，依此类推直到尝试 9 之后，用暴力破解法求解该谜题。只要 `brute_comp()` 没有返回 `BRUTE_COMP_DIFFERENT`，它就会继续尝试。如果 `brute_comp()` 返回了 `BRUTE_COMP_DIFFERENT`，则意味着尽管将其一个未解出的单元格设置为与参考解不同的数字，它仍然解出了谜题。因此，正在测试的谜题没有唯一解。`check_uniqueness()` 随后返回 `BRUTE_COMP_DIFFERENT`，这会强制生成器迭代执行代码清单 15-1 中最外层的 `do` 循环——也就是说，在保持相同随机种子的情况下，从头开始生成一个全新的谜题。

为了确保考虑了所有可能性，`check_uniqueness()` 会尝试谜题中所有未解出单元格的所有可能数字。例如，图 15-5 中的谜题有 37 个线索。这意味着有 81 – 37 = 44 个未解出的单元格。因此，`check_uniqueness()` 尝试求解 44 * 8 = 352 个谜题，每个谜题有 38 个线索。谜题数量不是 44 * 9，因为 `check_uniqueness()` 不需要尝试正确的数字。

为了尝试所有可能的数字，`check_uniqueness()` 会向参考解中存储的数字加上一个介于 -8 和 +8 之间的值，并且仅当结果数字在 1 到 9 之间且不会使谜题无法求解时，才执行 `brute_comp()`。

请注意，`check_uniqueness()` 仅在 `brute_comp()` 返回 `BRUTE_COMP_DIFFERENT` 时才会做出反应。你可能不会惊讶于它忽略了 `BRUTE_COMP_TIMEOUT`、`BRUTE_COMP_INCONSISTENT`、`BRUTE_COMP_IMPOSSIBLE` 甚至 `BRUTE_COMP_PROBLEM`，但 `BRUTE_COMP_OK` 呢？如果被修改的谜题产生了相同的解，难道你不应该担心吗？事实是这不可能发生，因为通过 `brute_comp()` 找到的解与参考解至少会在 `check_uniqueness()` 修改的那个数字上有所不同。

你可能还会担心 `check_uniqueness()` 一次只修改一个单元格。那么交换两个单元格，或者更一般地，旋转任意数量的单元格呢？如果你仔细想想，就会发现这些会是多余的测试。例如，在参考解中，2 解出 `(2,1)`，8 解出 `(6,1)`。如果你交换这两个数字，就意味着你要尝试求解一个具有相同 37 个线索，外加 `(2,1)` 处为 8 和 `(6,1)` 处为 2 的谜题。但是 `check_uniqueness()` 已经尝试过求解一个在 `(2,1)` 处包含所有可能值（包括 8），然后在 `(6,1)` 处包含所有可能值（包括 2）的谜题。因此，如果交换后的谜题能得出一个解，`check_uniqueness()` 就会找到它（如果你允许的话，甚至可能找到两次）。

## 完成生成器

在检查了解的唯一性之后，生成器只需要显示一些消息并报告结果，如代码清单 15-20 所示。

**代码清单 15-20. sudoku_gen.c——第 4 部分：收尾**

```c
//========= 检查解是否真正唯一

brute_result = check_uniqueness();

//========= 完成

for (int k = 0; k < 9; k++) {

  for (int j = 0; j < 9; j++) {

    grid[k][j] = puzzle[k][j];

    }

  }

n = count_solved();

if (!silent && fp == NULL) {

  display();

  sprintf(mess, "seed %d %d", seed, n);

  display_string(mess);

  printf("The puzzle contains %d clues:", n);

  list_solved(stdout);

  }

skip:                                                     // <==

  k_try++;

  printf("%d: %s\n",

      k_try,

      (brute_result == BRUTE_COMP_DIFFERENT) ? "No" : "Yes"

      );

  } while (brute_result == BRUTE_COMP_DIFFERENT);

// 将谜题和解保存到字符串中

int kar = 0;

for (int k = 0; k < 9; k++) {

  for (int j = 0; j < 9; j++) {

    puzzle_string[kar] = puzzle[k][j] + '0';

    solution_string[kar] = solved[k][j] + '0';

    kar++;

    }

  }

puzzle_string[kar] = '\0';

solution_string[kar] = '\0';

#ifdef SAVE_HTML_PUZZLE

    save_html(puzzle_string, seed, "p");

#endif

#ifdef SAVE_HTML_SOLUTION

    save_html(solution_string, seed, "s");

#endif

    if (fp != NULL) {

      printf("#%d\n", k_seed);

      fprintf(fp, "%s\t%d", puzzle_string, seed);

      if (brute_result != BRUTE_COMP_DIFFERENT) {

        fprintf(fp, "\t%d", n);

        list_solved(fp);

        }

      fprintf(fp, "\n");

      }

    } // for (k_seed..

  unsigned long end_time = clock();

  printf("********* done in %ld microseconds\n", end_time - start_time);

  if (fp != NULL) fclose(fp);

  return EXIT_SUCCESS;

  }
```

如果通过在模块开头定义 `LOG_TO_FILE` 来请求写入文件，则写入文件的输出与求解器期望的输入格式相匹配。

`list_solved()` 是一个小型实用函数，如代码清单 15-21 所示，它打印出谜题中每个数字出现的次数。

**代码清单 15-21. list_solved.c**

```c
/* list_solved.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/
#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "list_solved.h"
void list_solved(FILE *fp) {
  if (fp == NULL) {
    fp = stdout;
    }
  char spacing = (fp == stdout) ? ' ' : '\t';
  int digits[10] = {0};
  for (int k = 0; k < 9; k++) {
    for (int j = 0; j < 9; j++) {
      if (grid[k][j] != 0) {
        digits[(int)grid[k][j]]++;
        }
      } // for (int j..
    } // for (int k..
  for (int i = 1; i <= 9; i++) {
    fprintf(fp, "%c%d", spacing, digits[i]);
    }
  }
```

## 生成器的实用工具

由于生成器使用的数独表示法比求解器更简单，我不得不调整一些实用工具。您已经见过生成器版本的 `init()` 和 `inconsistent_unit()`。在本节中，您将看到 `count_solved()`、`list_solved()`、`display()`、`display_string()` 和 `save_html()` 的代码清单（参见清单 15-22 至 15-25）。

### 清单 15-22. 生成器的 count_solved.c

```
/* count_solved.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/
#include <stdio.h>
#include <stdlib.h>
#include "count_solved.h"
#include "def.h"

int count_solved() {
  int result = 0;
  for (int k = 0; k < 9; k++) {
    for (int j = 0; j < 9; j++) {
      if (grid[k][j] != 0) result++;
    }
  }
  return result;
}
```

`list_solved()` 函数（如清单 15-22 所示）会打印出每个数字在谜题中出现的次数。

### 清单 15-23. list_solved.c

```
/* list_solved.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/
#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "list_solved.h"

void list_solved(FILE *fp) {
  if (fp == NULL) {
    fp = stdout;
  }
  char spacing = (fp == stdout) ? ' ' : '\t';
  int digits[10] = {0};
  for (int k = 0; k < 9; k++) {
    for (int j = 0; j < 9; j++) {
      if (grid[k][j] != 0) {
        digits[(int)grid[k][j]]++;
      }
    } // for (int j..
  } // for (int k..
  for (int i = 1; i <= 9; i++) {
    fprintf(fp, "%c%d", spacing, digits[i]);
  }
}
```

### 清单 15-24. 生成器的 display.c

```
/* display.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/
#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "display.h"

void display() {
  char *h = "  ++---+---+---++---+---+---++---+---+---++";
  char *hh = "  ++===+===+===++===+===+===++===+===+===++";
  int jBase[] = {2, 6, 10, 15, 19, 23, 28, 32, 36};
  printf("     0   1   2    3   4   5    6   7   8\n");
  for (int k = 0; k < 9; k++) {
    if (k%3 == 0) {
      printf("%s\n", hh);
    }
    else {
      printf("%s\n", h);
    }
    //                000 000 111  111 122 222  223 333 333
    //                234 678 012  567 901 345  890 234 678
    char top[42] = "||   |   |   ||   |   |   ||   |   |   ||";
    char mid[42] = "||   |   |   ||   |   |   ||   |   |   ||";
    char bot[42] = "||   |   |   ||   |   |   ||   |   |   ||";
    char *displ[42] = {top, mid, bot};
    for (int j = 0; j < 9; j++) {
      if (grid[k][j] == 0) {
        mid[jBase[j]+1] = ' ';
      }
      else {
        mid[jBase[j]+1] = '0' + grid[k][j];
      }
    } // for (int j..
    printf("  %s\n", displ[0]);
    printf("%d %s\n", k, displ[1]);
    printf("  %s\n", displ[2]);
  }
  printf("%s\n", hh);
}
```

### 清单 15-25. 生成器的 display_string.c

```
/* display_string.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/
#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "display_string.h"

void display_string(char *name) {
  for (int k = 0; k < 9; k++) {
    for (int j = 0; j < 9; j++) {
      printf("%d", grid[k][j]);
    }
  }
  if (name != NULL) printf(" \"%s\"", name);
  printf("\n");
}
```

实用工具函数 `save_html()`（参见清单 15-26）是生成器特有的。因此，它在求解器中没有对应的函数。由于求解器处理的是已有的谜题，以图形方式显示它们并不重要。因此，`display()` 提供的简单格式就足够了。但对于生成器，您必须能够以图形形式显示谜题及其解答，以便打印出来、添加到网站或通过电子邮件发送。

### 清单 15-26. save_html.c

```
/* save_html.c
*
* Copyright (C) 2015  Giulio Zambon  - http://zambon.com.au/
*
*/
#include <stdio.h>
#include <stdlib.h>
#include "def.h"
#include "save_html.h"

void save_html(char *puzzle, int seed, char *suffix) {
  char *header_1 =
    "<!DOCTYPE html PUBLIC \"-//W3C//DTD XHTML 1.0 Strict//EN\" "
    "\"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd\">\n"
    "<html xmlns=\"http://www.w3.org/1999/xhtml\">\n"
    "<head>\n"
    "<title>"
    ;
  char *header_2 =
    "</title>\n"
    "<meta http-equiv=\"Content-type\" "
    "content=\"text/html;charset=UTF-8\"/>\n"
    "<style type=\"text/css\">\n"
    "table {empty-cells:show; border-collapse:collapse;}\n"
    "td {\n"
    "  width:50px; height:50px;\n"
    "  border-style:solid; border-width:1px; border-color:#000000;\n"
    "  text-align:center; vertical-align:middle;\n"
```

有些图形包可以让你生成图像，但它们使用起来很复杂，因此始终建议使用能完成工作的最简单工具。

严格来说，`save_html()` 与图形无关，因为它通过 HTML 表格将谜题存储在网页上。但你可以将其用作绘图的替代方案；它的缩放效果非常好，并且无论你想将谜题显示多大，它都占用相同的带宽。实际上，`save_html()` 是利用任何 Web 浏览器来完成显示图形的繁重工作。

如你所见，代码相当直接。其中大部分是作为字符串定义的 HTML 行。

一个有趣的地方是如何使用单元格的样式来显示不同粗细的边框。为此，`save_html()` 为每个宫格的每个单元格定义了不同的样式类，从左上角（`c0`，具有粗的上边框和左边框）到右下角（`c8`，具有粗的右边框和下边框）。然后，它通过计算来确定每个单元格的正确位置（以及其样式类）：

```c
kR % 3 * 3 + kC % 3
```

当使用以下语句将单元格作为 HTML 表格的元素写入磁盘时：

```c
fprintf(fp, "<td class=\"c%d\">%c</td>",
    kR % 3 * 3 + kC % 3, ((puzzle[i] == '0') ? ' ' : puzzle[i])
);
```

字符串 `c%d` 会生成相应类的名称。你正在做的是从 C 代码自动生成 HTML 代码。

注意使用换行符来确保生成的 HTML 代码可读。

### 清单 15-27. `save_html()` 的输出

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" ➥" http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html ExternalRef"> http://www.w3.org/1999/xhtml ">
<head>
<title>100</title>
<meta http-equiv="Content-type" content="text/html;charset=UTF-8"/>
<style type="text/css">
table {empty-cells:show; border-collapse:collapse;}
td {
    width:50px; height:50px;
    border-style:solid; border-width:1px; border-color:#000000;
    text-align:center; vertical-align:middle;
    font-family:Arial, Verdana, Sans-serif; font-size:2em;
}
.c0 {border-top-width:3px; border-left-width:3px;}
.c1 {border-top-width:3px;}
.c2 {border-top-width:3px; border-right-width:3px;}
.c3 {border-left-width:3px;}
.c4 {}
.c5 {border-right-width:3px;}
.c6 {border-bottom-width:3px; border-left-width:3px;}
.c7 {border-bottom-width:3px;}
.c8 {border-bottom-width:3px; border-right-width:3px;}
</style>
</head>
<body>
<table>
<tr><td class="c0">5</td><td class="c1"> </td><td class="c2">3</td>
<td class="c0"> </td><td class="c1"> </td><td class="c2"> </td>
<td class="c0">6</td><td class="c1"> </td><td class="c2">9</td>
</tr>
<tr><td class="c3">7</td><td class="c4"> </td><td class="c5"> </td>
<td class="c3"> </td><td class="c4"> </td><td class="c5"> </td>
<td class="c3"> </td><td class="c4"> </td><td class="c5">2</td>
</tr>
<tr><td class="c6"> </td><td class="c7">4</td><td class="c8">8</td>
<td class="c6">2</td><td class="c7"> </td><td class="c8">6</td>
<td class="c6">1</td><td class="c7">7</td><td class="c8"> </td>
</tr>
<tr><td class="c0"> </td><td class="c1">3</td><td class="c2"> </td>
<td class="c0">6</td><td class="c1"> </td><td class="c2">7</td>
<td class="c0"> </td><td class="c1">9</td><td class="c2"> </td>
</tr>
<tr><td class="c3"> </td><td class="c4"> </td><td class="c5"> </td>
<td class="c3"> </td><td class="c4">2</td><td class="c5"> </td>
<td class="c3"> </td><td class="c4"> </td><td class="c5"> </td>
</tr>
```

这是 `save_html()` 函数的核心 C 代码实现：

```c
char *footer = "</table>\n</body>\n</html>";
char f_name[64] = {0};
sprintf(f_name, "%d%s.html", seed, suffix);
FILE *fp = fopen(f_name, "w");
if (fp == NULL) {
    printf("无法打开文件 '%s' 进行写入\n", f_name);
}
else {
    fprintf(fp, "%s%d%s", header_1, seed, header_2);
    for (int i = 0; i < 81; i++) {
        int kR = i / 9;
        int kC = i - kR * 9;
        if (kC == 0) fprintf(fp, "<tr>");
        fprintf(fp, "<td class=\"c%d\">%c</td>",
            kR % 3 * 3 + kC % 3, ((puzzle[i] == '0') ? ' ' : puzzle[i])
        );
        if ((kC + 1) % 3 == 0) fprintf(fp, "\n");
        if (kC == 8) fprintf(fp, "</tr>\n");
    }
    fprintf(fp, "%s\n", footer);
    fclose(fp);
}
}
```

`<tr><td class="c6"> </td><td class="c7">8</td><td class="c8"> </td>`
`<td class="c6">5</td><td class="c7"> </td><td class="c8">3</td>`
`<td class="c6"> </td><td class="c7">2</td><td class="c8"> </td>`
`</tr>`
`<tr><td class="c0"> </td><td class="c1">5</td><td class="c2">7</td>`
`<td class="c0">4</td><td class="c1"> </td><td class="c2">9</td>`
`<td class="c0">2</td><td class="c1">6</td><td class="c2"> </td>`
`</tr>`
`<tr><td class="c3">8</td><td class="c4"> </td><td class="c5"> </td>`
`<td class="c3"> </td><td class="c4"> </td><td class="c5"> </td>`
`<td class="c3"> </td><td class="c4"> </td><td class="c5">7</td>`
`</tr>`
`<tr><td class="c6">4</td><td class="c7"> </td><td class="c8">6</td>`
`<td class="c6"> </td><td class="c7"> </td><td class="c8"> </td>`
`<td class="c6">3</td><td class="c7"> </td><td class="c8">8</td>`
`</tr>`
`</table>`
`</body>`
`</html>`

图 15-6 显示了该页面在 Web 浏览器中显示时的屏幕截图。

![A978-1-4842-0995-0_15_Fig6_HTML.jpg](img/A978-1-4842-0995-0_15_Fig6_HTML.jpg)

**图 15-6.** 在 Web 浏览器中显示的谜题

该代码符合 W3C 的 XHTML 1.0 和 CSS Level 2.1 标准。也许我在这方面有点过头了，但我希望确保你在任何浏览器上都不会遇到问题。为了确保万无一失，我仍然在我能找到的所有浏览器上对其进行了测试。

## 总结

在本章中，你详细了解了 Generator 的工作原理。特别是，你看到了如何使用不同的参数创建数十亿个谜题，如何将生成的谜题保存到磁盘，以及如何在 Web 浏览器中显示它们。在下一章中，你将看到生成的谜题有多难，以及如何通过一些巧妙的思考生成更多谜题。