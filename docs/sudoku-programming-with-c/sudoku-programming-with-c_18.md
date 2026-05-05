# 18. 多格数独

当你将两个或多个经典谜题部分重叠组合时，就得到了一个多格数独。例如，图 18-1 展示了一个双数独。

![A978-1-4842-0995-0_18_Fig1_HTML.jpg](img/A978-1-4842-0995-0_18_Fig1_HTML.jpg)

图 18-1. 双数独

解双数独时，你需要像平常一样分别解这两个 9x9 谜题，但每当你在图 18-1 中灰色标记的某个单元格中填入一个解时，该解对两个谜题都有效。



## 多种多样的多宫格数独

为了探索如何将多个数独网格组合成复合谜题，我们先将多宫格数独简化为其宫格的轮廓，如图 18-2 中的示例所示。

![A978-1-4842-0995-0_18_Fig2_HTML.jpg](img/A978-1-4842-0995-0_18_Fig2_HTML.jpg)

图 18-2.

多宫格数独的简化表示

图 18-2 中的所有谜题都通过其中一个角部宫格重叠，但你也可以重叠两个、三个、四个甚至六个宫格，如图 18-3 所示。

![A978-1-4842-0995-0_18_Fig3_HTML.jpg](img/A978-1-4842-0995-0_18_Fig3_HTML.jpg)

图 18-3.

重叠宫格数超过一个的双重数独

你还可以通过旋转和翻转获得新的配置。例如，通过旋转图 18-2 中的第三个谜题，可以得到另外三种配置，如图 18-4 所示。

![A978-1-4842-0995-0_18_Fig4_HTML.jpg](img/A978-1-4842-0995-0_18_Fig4_HTML.jpg)

图 18-4.

通过旋转和翻转现有配置得到的新配置

理论上，你可以组合的网格数量没有限制。关于一个非常复杂的配置示例，请深吸一口气，看看图 18-5（未重叠的宫格没有用白色表示，否则你将难以看清网格中的空洞）。

![A978-1-4842-0995-0_18_Fig5_HTML.jpg](img/A978-1-4842-0995-0_18_Fig5_HTML.jpg)

图 18-5.

一个非常复杂的多宫格数独

如果你对这种“怪兽级”数独感兴趣，恐怕你得自己制作生成器版本了，因为本书只会向你展示如何创建四种多宫格数独配置：图 18-2 中的前两个，加上图 18-6 中所示的那些（第二个是“武士数独”），它们采用单宫格重叠，无旋转，无翻转。

![A978-1-4842-0995-0_18_Fig6_HTML.jpg](img/A978-1-4842-0995-0_18_Fig6_HTML.jpg)

图 18-6.

包含四个和五个网格的多宫格数独

我省略了图 18-2 中的第三种配置，因为它的形状不太吸引我，同时也是为了简化代码。我最初也放弃了图 18-6 左侧的四网格配置，但在完成两网格、三网格和五网格谜题的实现后，我意识到完全相同的代码也适用于四网格谜题。我只需要将一个 if 条件从

`(N_GRIDS == 2  ||  N_GRIDS == 3  ||  N_GRIDS == 5)`

改为

`(N_GRIDS >= 2  &&  N_GRIDS <= 5)`

这个改动太好了，不容忽视，尽管我不得不承认，我觉得四网格配置甚至不如形似米老鼠头的三网格配置吸引人！

## 如何连接网格

要完全理解生成器的代码，你需要熟悉连接网格时出现的问题。首先，图 18-7 展示了我如何对网格进行编号以形成多宫格数独。

![A978-1-4842-0995-0_18_Fig7_HTML.jpg](img/A978-1-4842-0995-0_18_Fig7_HTML.jpg)

图 18-7.

网格编号

考虑图 18-1 所示的最简单的多网格谜题情况，只有网格 0 和网格 1。网格 1 的宫格 8 与网格 0 的宫格 0 重叠。这意味着三个线索数字 1、4 和 9 同时属于两个网格。但这也意味着，当两个宫格完全解出时，它们的内容必须保持相同。

如你所知，当你配置生成器创建多个谜题时（通过将 `N_SEEDS` 设置为大于 1 的值），程序会先填充每个谜题的网格，然后开始处理。

但是，如果你要生成两个网格并将它们组合成一个双重数独，你必须修改生成器，使得谜题 1 的宫格 8 中的九个数字的顺序与谜题 0 的宫格 0 中的顺序完全相同。

你有两种选择：要么预先定义第二个网格的宫格 8，使其从一开始就匹配；要么随机填充第二个网格，然后通过“操作”数字来实现匹配。

正如你很快会看到的，生成器使用了第二种方案。为了理解其工作原理，假设图 18-8 左侧的宫格是谜题 0 的宫格 0 的解，而右侧的宫格是网格 1 的宫格 8 的解。

![A978-1-4842-0995-0_18_Fig8_HTML.jpg](img/A978-1-4842-0995-0_18_Fig8_HTML.jpg)

图 18-8.

网格 0 的宫格 0 与网格 1 的宫格 8——不匹配

阅读完第 17 章后，你应该能轻松理解数独数字只是符号的一种特定选择。那么，你只需要将网格 1 中（整个谜题中，而不仅仅是宫格 8 中）的所有 3 改为 5，所有 4 改为 8……所有 1 改为 6。如果你这样做了，两个宫格就会匹配！

一旦你使两个谜题的共享宫格完全相同，你还需要确保从谜题 1 的宫格 8 中移除所有且仅移除那些你已经从谜题 0 的宫格 0 中移除的线索。只有这样，你才能将两个谜题整合起来。



## 生成器的工作原理

在编写了经典数独的生成器之后，为了实现多网格谜题，你需要修改 `sudoku_gen.c` 并添加几个新模块。

为了查看所有改动并理解它们如何协同工作，让我们浏览一下主程序的完整代码，如清单 18-1 所示。请注意，所有新代码以及你在第 15 章中已经看到的相关部分，都以**粗体**显示。

**清单 18-1.** sudoku_gen.c——为多网格数独修改后的版本

`/* sudoku_gen.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include <string.h>`

`#include <time.h>`

`#include "brute_comp.h"`

`#include "count_solved.h"`

`#include "def.h"`

`#include "display.h"`

`#include "display_string.h"`

`#include "fill.h"`

`#include "inconsistent_grid.h"`

`#include "inconsistent_unit.h"`

`#include "init.h"`

`#include "in_box.h"`

`#include "list_solved.h"`

`#include "multi_html.h"`

`#include "save_html.h"`

`#define LOG_TO_FILE___NO`

`#define FILE_NAME "puzzles.txt"`

`#define SAVE_HTML_PUZZLE`

`#define SAVE_HTML_SOLUTION`

`// N_GRIDS 在 multi_html.h 中定义。`

`// 当 N_GRIDS 在 2 到 5 之间时，会触发创建多网格谜题。`

`// 对于任何其他值，生成器会创建一个经典数独。`

`#define DO_MULTI_GRID (N_GRIDS >= 2`  `&&`  `N_GRIDS <= 5)`

`// 参数`

`#define N_SET_QUADS 5`

`#define N_SET_PAIRS 10`

`#define N_SET_CELLS 0`

`#define ADDITIONAL_CELLS TRUE`

`#define FIRST_SEED 123456`

`#define N_SEEDS 1`

`// 全局变量`

`char *unit_names[3] = {"row", "column", "box"};`

`char grid[9][9];`

`char row[9][9][2];`

`char col[9][9][2];`

`char box[9][9][2];`

`char puzzle[9][9];`

`int silent = FALSE;`

`// 本模块的局部变量和函数`

`char solved[9][9];`

`int r_1[81];`

`int c_1[81];`

`int k_cell;`

`int remove_quads(int k_puz);`

`int remove_pairs(int k_puz);`

`void make_clue_list(void);`

`int remove_clues(int k_puz);`

`void remove_more_clues(int k_puz);`

`int check_uniqueness(void);`

`// 下表标识了在创建多网格数独时，网格 0 与其他网格重叠的宫。`

`// 第一个宫指的是 puzzle0，第二个宫指的是其他谜题：`

`//`

`// N_GRIDS  kPuz=1  kPuz=2  kPuz=3  kPuz=4`

`//     2    b0-b8`

`//     3    b0-b8   b8-b0`

`//     4    b0-b8   b8-b0   b2-b6`

`//     5    b0-b8   b8-b0   b2-b6   b6-b2`

`//`

`// 谜题:     0   1   2   3   4`

`int box0[] = {-1,  0,  8,  2,  6};`

`//======================================================================== main`

`int main(int argc, char *argv[]) {`

`printf("*** sudoku_gen ***\n");`

`char mess[32];`

`int n_seeds = N_SEEDS;`

`k_try = 0;`

`#if DO_MULTI_GRID`

`// 创建多网格谜题时，将 n_seed 设置为你需要的谜题数量`

`n_seeds = N_GRIDS;`

`#endif`

`// 打开一个文件来记录结果`

`FILE *fp = NULL;`

`#ifdef LOG_TO_FILE`

`fp = fopen(FILE_NAME, "a");`

`if (fp == NULL) {`

`printf("无法打开文件 '%s' 进行读取\n", FILE_NAME);`

`return EXIT_FAILURE;                                                  //==>`

`}`

`#endif`

`// 尝试给定范围内的所有种子`

`unsigned long start_time = clock();`

`for (int k_seed = 0; k_seed < n_seeds; k_seed++) {`

`int seed = FIRST_SEED + k_seed;`

`srand(seed);`

`int brute_result;`

`int n;`

`// 重复生成过程，直到找到唯一解`

`char puzzle_string[82];`

`char solution_string[82];`

`do {`

`// 生成一个已解出的数独`

`do { init(); } while (fill());`

`// 保存已解出的数独`

`for (int k = 0; k < 9; k++) {`

`for (int j = 0; j < 9; j++) {`

`solved[k][j] = grid[k][j];`

`puzzle[k][j] = grid[k][j];`

`}`

`}`

`#if DO_MULTI_GRID`

`if (k_seed > 0) {`

`// 如果你正在创建多网格谜题，并且已经创建了第一个谜题（puzzle 0），`

`// 则会到达此处。`

`int k0 = box0[k_seed]/3*3;`

`int j0 = box0[k_seed]%3*3;`

`int kk = overlapping_box[k_seed]/3*3;`

`int jj = overlapping_box[k_seed]%3*3;`



`// 构建数字查找表，用于在创建后续网格时匹配谜题 0`

`char map[10] = {0};`

`for (int k = 0; k < 3; k++) {`

`for (int j = 0; j < 3; j++) {`

`map[(int)grid[(kk + k)][jj + j]] =`

`multi_string[0][SOL][(k0 + k)*9 + j0 + j] - '0'`

`;`

`}`

`}`

`// 转换网格中的数字并保存修改后的网格`

`for (int k = 0; k < 9; k++) {`

`for (int j = 0; j < 9; j++) {`

`grid[k][j] = map[(int)grid[k][j]];`

`solved[k][j] = grid[k][j];`

`puzzle[k][j] = grid[k][j];`

`}`

`}`

`// 使与谜题 0 重叠的方块与谜题 0 的对应方块完全相同`

`for (int k = 0; k < 3; k++) {`

`for (int j = 0; j < 3; j++) {`

`grid[(kk + k)][jj + j] =`

`multi_string[0][PUZ][(k0 + k)*9 + j0 + j] - '0'`

`;`

`}`

`}`

`}`

`#endif`

`//========= 移除 N_SET_QUADS 组四元线索`

`if (N_SET_QUADS > 0) {`

`int success = remove_quads(k_seed);`

`if (!success) {`

`brute_result = BRUTE_COMP_DIFFERENT;`

`goto skip;                                                      //==>`

`}`

`}`

`//========= 移除 N_SET_PAIRS 组二元线索`

`if (N_SET_PAIRS > 0) {`

`int success = remove_pairs(k_seed);`

`if (!success) {`

`brute_result = BRUTE_COMP_DIFFERENT;`

`goto skip;                                                      //==>`

`}`

`}`

`//========= 移除 N_SET_CELLS 个单独线索，然后继续移除更多`

`make_clue_list();`

`k_cell = 0;`

`if (N_SET_CELLS > 0) {`

`int success = remove_clues(k_seed);`

`if (!success) {`

`brute_result = BRUTE_COMP_DIFFERENT;`

`goto skip;                                                      //==>`

`}`

`}`

`if (ADDITIONAL_CELLS` `&&` `k_cell < 81) remove_more_clues(k_seed);`

`//========= 检查解是否真正唯一`

`brute_result = check_uniqueness();`

`//========= 完成`

`for (int k = 0; k < 9; k++) {`

`for (int j = 0; j < 9; j++) {`

`grid[k][j] = puzzle[k][j];`

`}`

`}`

`n = count_solved();`

`if (!silent && fp == NULL) {`

`display();`

`sprintf(mess, "seed %d %d", seed, n);`

`display_string(mess);`

`printf("该谜题包含 %d 个线索:", n);`

`list_solved(stdout);`

`}`

`skip:                                                                    // <==`

`k_try++;`

`printf("%d: %s\n",`

`k_try,`

`(brute_result == BRUTE_COMP_DIFFERENT) ? "否" : "是"`

`);`

`} while (brute_result == BRUTE_COMP_DIFFERENT);`

`// 将谜题和解保存到字符串中`

`int kar = 0;`

`for (int k = 0; k < 9; k++) {`

`for (int j = 0; j < 9; j++) {`

`puzzle_string[kar] = puzzle[k][j] + '0';`

`solution_string[kar] = solved[k][j] + '0';`

`kar++;`

`}`

`}`

`puzzle_string[kar] = '\0';`

`solution_string[kar] = '\0';`

`#if DO_MULTI_GRID`

`// 保存谜题和解字符串，以便稍后合并为多网格数独`

`for (int i = 0; i < 82; i++) { // 同时复制末尾的 '\0'`

`multi_string[k_seed][PUZ][i] = puzzle_string[i];`

`multi_string[k_seed][SOL][i] = solution_string[i];`

`}`

`#endif`

`#ifdef SAVE_HTML_PUZZLE`

`save_html(puzzle_string, seed, "p");`

`#endif`

`#ifdef SAVE_HTML_SOLUTION`

`save_html(solution_string, seed, "s");`

`#endif`

`if (fp != NULL) {`

`printf("#%d\n", k_seed);`

`fprintf(fp, "%s\t%d", puzzle_string, seed);`

`if (brute_result != BRUTE_COMP_DIFFERENT) {`

`fprintf(fp, "\t%d", n);`

`list_solved(fp);`

`}`

`fprintf(fp, "\n");`

`}`

`} // for (k_seed..`

`#if DO_MULTI_GRID`

`multi_html(FIRST_SEED, PUZ);`

`multi_html(FIRST_SEED, SOL);`

`#endif`

`unsigned long end_time = clock();`

`printf("********* 耗时 %ld 微秒\n", end_time - start_time);`

`if (fp != NULL) fclose(fp);`

`return EXIT_SUCCESS;`

`}`

第一个相关部分是包含了 `in_box.h` 和 `multi_html.h`（`in_box.c` 见清单 18-2，`multi_html.c` 见清单 18-3）。本质上，`in_box()` 检查某个单元格是否属于某个方块，而 `multi_html()` 是 `save_html()` 的扩展，后者你在第 15 章中已经了解过。

这一行

`#define DO_MULTI_GRID (N_GRIDS >= 2  &&  N_GRIDS <= 5)`



允许你轻松地在 `sudoku_gen.c` 中开关仅在生成多网格谜题时执行的代码。你只需在 `multi_html.h` 中将 `N_GRIDS` 设置为 1，即可让生成器的行为与第 15 章中描述的一致。

清单 18-1 突出了四个声明

`int remove_quads(int k_puz);`

`int remove_pairs(int k_puz);`

`int remove_clues(int k_puz);`

`void remove_more_clues(int k_puz);`

因为我为原始生成器编写用于创建经典数独的函数不需要任何参数，因为每个函数创建的谜题都只包含一个网格。

你使用一维数组

`int box0[] = {-1,  0,  8,  2,  6};`

来确定网格 0 的哪些宫与其他网格重叠。例如，`box0[3]` 是 2，因为网格 3 相对于网格 0 位于右上角，而网格 0 的宫 2 就在那里。

语句

`n_seeds = N_GRIDS;`

是你告诉生成器需要创建与复合数独中出现的网格数量相同的网格的地方。请注意，`n_seeds` 最初允许你通过一次运行生成器创建多个谜题。这对于多网格数独是不可能的，因为在我所描述的实现中，生成器依赖 `n_seeds` 来创建单个复合谜题。如果你需要创建多个多网格数独，你应该能够调整现有代码来实现。例如，你可以在循环内部嵌套一个生成 `N_GRIDS` 个数独的循环，并使用控制变量 `k_seed`。你唯一需要小心的是初始化/重置所有受影响的变量。

下一块条件代码更为重要，但请注意，它仅在 `k_seed` 大于 0 时执行。换句话说，生成器创建多网格数独的第一个谜题（即 `k_seed == 0` 时）的方式，与创建经典的单网格谜题完全相同。

当 `DO_MULTI_GRID` 为真且你正在创建 `k_seed > 0` 的谜题时，你需要“处理当前谜题的数字”，正如我在“如何连接网格”一节中简要描述的那样，以便当前谜题和谜题 0 的两个重叠宫变得完全相同。

两个表达式 `box0[k_seed]/3*3` 和 `box0[k_seed]%3*3` 给出了谜题 0 与当前谜题共享的左上角单元格的坐标。这是因为 `box0[]` 标识了谜题 0 的重叠宫。例如，如果你当前正在生成谜题 3，`box0[3]` 是 2，这与谜题 0 的重叠宫是右上角的事实一致。那么，`k0` 是 2/3*3 = 0（因为整数除法的结果会被截断），`j0` 是 2%3*3 = 2*3 = 6（因为 2 除以 3 的余数是 2）。

两个定义

`int kk = overlapping_box[k_seed] / 3 * 3;`

`int jj = overlapping_box[k_seed] % 3 * 3;`

对当前谜题执行相同的操作。`overlapping_box[]` 在 `multi_html.c` 中定义如下：

`int overlapping_box[] = {0, 8, 0, 6, 2};`

因此，例如，谜题 3 与谜题 0 重叠的宫是左下角。相应地，`overlapping_box[3]` 是 6，重叠区域的左上角单元格坐标为 `(6,6)`。

一旦你知道了两个重叠宫的左上角单元格，你就可以将当前谜题宫中的数字映射到谜题 0 宫中的对应数字：

`char map[10] = {0};`

`for (int k = 0; k < 3; k++) {`

`for (int j = 0; j < 3; j++) {`

`map[(int)grid[(kk + k)][jj + j]] =`

`multi_string[0][SOL][(k0 + k)*9 + j0 + j] - '0'`

`;`

`}`

`}`

其中 `SOL` 和 `multi_string[][][]` 在 `multi_html.h` 中定义如下：

`#define PUZ 0`

`#define SOL 1`

`extern char multi_string[N_GRIDS][2][82];`

`multi_string[][][]` 用于保存多网格数独的所有数独字符串（包括已解谜题和未解谜题）。

映射是一个字符数组，其中每个字符的位置对应于当前谜题重叠宫中的一个数字，而该字符则是谜题 0 重叠宫中的对应数字。

例如，对于图 18-8 中的两个重叠宫，算法结果是将 `map[1]` 到 `map[9]` 设置为字符 `675834291`。图 18-8 指的是一个双数独。因此，两个重叠宫是谜题 0 的宫 0 和谜题 1 的宫 8。相应地，`(k0,j0)` 是 `(0,0)`，`(kk,jj)` 是 `(6,6)`。在两个循环的第一次迭代中，`k` 和 `j` 都设置为 0，映射赋值结果为 `map[3] = '5'`。第二次赋值是 `map[4] = '8'`，第三次是 `map[2] = '7'`，依此类推，直到映射完成，得到 `map[1] = '6'`。

一旦映射完成，就可以轻松地转换当前谜题：

`for (int k = 0; k < 9; k++) {`

`for (int j = 0; j < 9; j++) {`

`grid[k][j] = map[(int)grid[k][j]];`

`}`

`}`

在谜题创建过程的这个阶段，你需要做的最后一件事是从网格中移除在创建谜题 0 时移除的那些线索。你只需用谜题 0 的宫覆盖 `grid` 中当前谜题的宫即可。

`for (int k = 0; k < 3; k++) {`

`for (int j = 0; j < 3; j++) {`

`grid[(kk + k)][jj + j] =`

`multi_string[0][PUZ][(k0 + k)*9 + j0 + j] - '0'`

`;`

`}`

`}`

你会记得，当我在第 15 章的“移除线索以制作谜题”一节中描述 `remove_*()` 函数时，我曾说过在

`for (int k = 0; k < 4; k++) {`

`int kR = quad[k][ROW];`

`int kC = quad[k][COL];`

`if (kPuz == 0  ||  !in_box(kR, kC, overlapping_box[kPuz])) {`

`grid[kR][kC] = 0;`

`}`

`}`

中，从坐标为 `(kR,kC)` 的单元格中移除线索的条件性原因将在第 18 章中变得清晰。你现在知道，当生成器从多网格数独的谜题 1 到 4 中移除线索时，这些谜题的一个宫已经与谜题 0 的对应宫完全相同。因此，你必须确保 `remove_*()` 函数保持这些宫不变。这正是条件 `(kPuz == 0 || !in_box(kR, kC, overlapping_box[kPuz])` 的作用。第一部分告诉你谜题 0 只是一个标准谜题。但当 `kPuz` 不为 0 时，你只想从除预格式化（即重叠）宫之外的宫中移除线索。由于 `in_box()` 在单元格属于给定宫时返回 `TRUE`，如清单 18-2 所示，你只需将当前单元格和重叠宫的 ID 传递给 `in_box()`，即可识别可以安全移除线索的单元格。

清单 18-2\. in_box.c

`/* in_box.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -  http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "in_box.h"`

`int in_box(int kR, int kC, int kB) {`

`int kkR = kB / 3 * 3;`

`int kkC = kB % 3 * 3;`

`return (kR >= kkR  &&  kR < kkR + 3  &&  kC >= kkC  &&  kC < kkC + 3);`

`} // in_box`

创建多网格谜题所需的下一块条件代码将已解和未解谜题保存在数组 `multi_string[][][]` 中：

`for (int i = 0; i < 82; i++) { // 同时复制末尾的 '\0'`

`multi_string[k_seed][PUZ][i] = puzzle_string[i];`

`multi_string[k_seed][SOL][i] = solution_string[i];`

`}`

这是必要的，因为你需要所有两到五个谜题，才能通过以下方式显示多网格谜题及其解答：

`multi_html(FIRST_SEED, PUZ);`

`multi_html(FIRST_SEED, SOL);`

我将在下一节中描述这些内容。



## 显示多宫格数独

在第 15 章中，你了解了如何使用 `save_html()`（清单 15-25）将谜题保存到磁盘。若要以 HTML 格式将多宫格数独保存到磁盘，首先需要将各个独立谜题的网格合并起来。对于多宫格谜题，与 `save_html.c` 对应的模块是清单 18-3 中所示的 `multi_html.c`。

**清单 18-3\. multi_html.c**

`/* multi_html.c`

`*`

`* 此模块必须能够显示所有不同类型的多宫格`

`* 谜题（仅显示宫格）：`

`*`

`* +---+---+---+`

`* |   |   |   |`

`* +---+---+---+`

`* |   | 1 |   |`

`* +---+---+---+---+---+         N_GRIDS == 2（双数独）`

`* |   |   |   |   |   |`

`* +---+---+---+---+---+`

`*         |   | 0 |   |`

`*         +---+---+---+`

`*         |   |   |   |`

`*         +---+---+---+`

`*`

`* +---+---+---+`

`* |   |   |   |`

`* +---+---+---+`

`* |   | 1 |   |`

`* +---+---+---+---+---+`

`* |   |   |   |   |   |`

`* +---+---+---+---+---+`

`*         |   | 0 |   |           N_GRIDS == 3`

`*         +---+---+---+---+---+`

`*         |   |   |   |   |   |`

`*         +---+---+---+---+---+`

`*                 |   | 2 |   |`

`*                 +---+---+---+`

`*                 |   |   |   |`

`*                 +---+---+---+`

`*`

`* +---+---+---+   +---+---+---+`

`* |   |   |   |   |   |   |   |`

`* +---+---+---+   +---+---+---+`

`* |   | 1 |   |   |   | 3 |   |`

`* +---+---+---+---+---+---+---+`

`* |   |   |   |   |   |   |   |`

`* +---+---+---+---+---+---+---+`

`*         |   | 0 |   |           N_GRIDS == 4`

`*         +---+---+---+---+---+`

`*         |   |   |   |   |   |`

`*         +---+---+---+---+---+`

`*                 |   | 2 |   |`

`*                 +---+---+---+`

`*                 |   |   |   |`

`*                 +---+---+---+`

`*`

`* +---+---+---+   +---+---+---+`

`* |   |   |   |   |   |   |   |`

`* +---+---+---+   +---+---+---+`

`* |   | 1 |   |   |   | 3 |   |`

`* +---+---+===+===+===+---+---+`

`* |   |   I   |   |   I   |   |`

`* +---+---+---+---+---+---+---+`

`*         I   | 0 |   I           N_GRIDS == 5（武士数独）`

`* +---+---+---+---+---+---+---+   （中央谜题被高亮显示）`

`* |   |   I   |   |   I   |   |`

`* +---+---+===+===+===+---+---+`

`* |   | 4 |   |   |   | 2 |   |`

`* +---+---+---+   +---+---+---+`

`* |   |   |   |   |   |   |   |`

`* +---+---+---+   +---+---+---+`

`*`

`* 单元格边框的定义与 save_html.c 中相同，但其位置`

`* 以及 HTML 表格的大小取决于谜题的类型。`

`*`

`* 版权所有 (C) 2015  Giulio Zambon  -  http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include <string.h>`

`#include "def.h"`

`#include "in_box.h"`

`#include "multi_html.h"`

`// 定义多宫格所需的行数和列数`

`#if N_GRIDS == 2`

`#define SIZE 15`

`#else`

`#define SIZE 21`

`#endif`

`char multi_string[N_GRIDS][2][82];`

`// 下表标识了在创建多宫格数独时，每个网格中与网格 0 的角部宫格重叠的宫格。`

`//`

`// N_GRIDS  kPuz=1  kPuz=2  kPuz=3  kPuz=4`

`//     2      8`

`//     3      8       0`

`//     4      8       0       6`

`//     5      8       0       6       2`

`//`

`// 谜题：               0  1  2  3  4`

`int overlapping_box[] = {0, 8, 0, 6, 2};`

`void multi_html(int seed, int what) {`

`char *header_1 =`

`"<!DOCTYPE html PUBLIC \"-//W3C//DTD XHTML 1.0 Strict//EN\" "`

`"\"` `http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd\">\n` `"`

`"<html xmlns=\"` `http://www.w3.org/1999/xhtml\">\n` `"`

`"<head>\n"`

`"<title>"`

`;`

`char *header_2 =`

`"</title>\n"`

`"<meta http-equiv=\"Content-type\" "`

`"content=\"text/html;charset=UTF-8\"/>\n"`

`"<style type=\"text/css\">\n"`

`"table {empty-cells:show; border-collapse:collapse;}\n"`

`"td {\n"`

`"  width:50px; height:50px;\n"`

`"  border-style:solid; border-width:1px; border-color:#000000;\n"`

`"  text-align:center; vertical-align:middle;\n"`

`"  font-family:Arial, Verdana, Sans-serif; font-size:2em;\n"`

`"  }\n"`



`".c0 {border-top-width:3px; border-left-width:3px;}\n"`

`".c1 {border-top-width:3px;}\n"`

`".c2 {border-top-width:3px; border-right-width:3px;}\n"`

`".c3 {border-left-width:3px;}\n"`

`".c4 {}\n"`

`".c5 {border-right-width:3px;}\n"`

`".c6 {border-bottom-width:3px; border-left-width:3px;}\n"`

`".c7 {border-bottom-width:3px;}\n"`

`".c8 {border-bottom-width:3px; border-right-width:3px;}\n"`

`".c_ {border-top-width:0px; border-right-width:0px; "`

`"border-bottom-width:0px; border-left-width:0px;}\n"`

`"</style>\n</head>\n<body>\n<table>\n"`

`;`

`char *footer = "</table>\n</body>\n</html>";`

`// 每个谜题在多重网格中的偏移量（行/列）（谜题 0 位于中央）：`

`//                  0      1       2       3        4`

`int offs[5][2] = {{6,6}, {0,0}, {12,12}, {0,12}, {12,0}};`

`// 合并后的多字符串（+1 是为了能够用 '\0' 关闭每个字符串）。`

`char multi_s[SIZE][SIZE + 1];`

`for (int k = 0; k < SIZE; k++) {`

`for (int j = 0; j < SIZE; j++) {`

`multi_s[k][j] = ' ';`

`}`

`multi_s[k][SIZE] = '\0';`

`}`

`// 将各个谜题复制到它们所属的位置。`

`// 重叠的格子会被设置两次，先为谜题 0 设置，再为另一个谜题设置。`

`// 但这没关系，因为两个格子是相同的。`

`// 如果只想设置一次，只需在 (multi_s[baseR + kR][baseC + kC] == ' ') 时进行设置即可。`

`for (int kPuz = 0; kPuz < N_GRIDS; kPuz++) {`

`int baseR = offs[kPuz][ROW];`

`int baseC = offs[kPuz][COL];`

`char *s = multi_string[kPuz][what];`

`for (int i = 0; i < 81; i++) {`

`int kR = i / 9;`

`int kC = i - kR * 9;`

`multi_s[baseR + kR][baseC + kC] = (s[i] == '0') ? '.' : s[i];`

`}`

`}`

`for (int k = 0; k < SIZE; k++) printf("%s\n", multi_s[k]);`

`printf("\n");`

`// 最后，将 HTML 保存到磁盘`

`char f_name[64] = {0};`

`sprintf(f_name, "%d_%d%c.html", seed, N_GRIDS, (what == SOL) ? 's' : 'p');`

`FILE *fp = fopen(f_name, "w");`

`if (fp == NULL) {`

`printf("无法打开文件 '%s' 进行写入\n", f_name);`

`}`

`else {`

`fprintf(fp, "%s%d%s", header_1, seed, header_2);`

`for (int kRow = 0; kRow < SIZE; kRow++) {`

`char *s = multi_s[kRow];`

`fprintf(fp, "<tr>");`

`for (int i = 0; i < SIZE; i++) {`

`if (s[i] == ' ') {`

`fprintf(fp, "<td class=\"c_\"> </td>");`

`}`

`else {`

`fprintf(fp, "<td class=\"c%d\" style=\"background-color:%s\">%c</td>",`

`kRow % 3 * 3 + i % 3,`

`(what == SOL  ||  (s[i] == '.') ? "White" : "LightGray"),`

`((s[i] == '.') ? ' ' : s[i])`

`);`

`}`

`}`

`fprintf(fp, "</tr>\n");`

`}`

`fprintf(fp, "%s\n", footer);`

`fclose(fp);`

`}`

`}`

开头的注释展示了各个谜题如何组合成一个多重网格数独。诚然，既然你已经从图 18-2 和图 18-6 中了解了多重网格数独，我本可以省略这个注释。但我承认，在绘制了漂亮的图表（在编写生成这些图表的代码之前）之后，我不忍心将它们丢弃，并以“源代码应该有良好的注释”为借口保留了下来。

第一段有趣的代码是：

`// 定义多重网格所需的行数和列数`

`#if N_GRIDS == 2`

`#define SIZE 15`

`#else`

`#define SIZE 21`

`#endif`

如果你查看图 18-2 和图 18-6，或者模块开头注释中的漂亮图表，你会发现双数独的宽度和高度都是 15 个单元格。所有其他多重网格数独的宽度和高度都是 21 个单元格。通过将`SIZE`的定义设为与`N_GRIDS`关联的 C 预处理器指令，你可以定义数组来存储恰好所需大小的多重网格。

正如你在第 15 章末尾所学到的，`save_html()`定义了九种样式，命名为`c0`到`c8`，其作用是在 HTML 中渲染一个宫内的九个单元格，并带有适当的边框。`multi_html()`使用了完全相同的样式，因为这些样式分别适用于每个宫，无论一个谜题中有多少个宫。

但如果仅此而已，以双数独为例，它看起来会像图 18-9 所示。

![A978-1-4842-0995-0_18_Fig9_HTML.jpg](img/A978-1-4842-0995-0_18_Fig9_HTML.jpg)

图 18-9.

双数独的粗略表示

要移除空单元格的边框，你只需添加`c_`样式，并将其用于包含空格而非数字的单元格。

为了让谜题更有趣，你可以为包含提示数的单元格添加背景色，如图 18-10 至 18-13 所示。

![A978-1-4842-0995-0_18_Fig10_HTML.jpg](img/A978-1-4842-0995-0_18_Fig10_HTML.jpg)

图 18-10.

一个整洁的双数独

请注意，图 18-10 至 18-12 中谜题 0 的三个实例都是相同的，谜题 1 的实例也是如此；对于图 18-11 和图 18-12 中两个较大的谜题，谜题 2 的实例也是如此。

![A978-1-4842-0995-0_18_Fig12_HTML.jpg](img/A978-1-4842-0995-0_18_Fig12_HTML.jpg)

图 18-12.

一个武士数独

![A978-1-4842-0995-0_18_Fig11_HTML.jpg](img/A978-1-4842-0995-0_18_Fig11_HTML.jpg)

图 18-11.

一个三重数独

这说明所有三个多重网格谜题都是在选择了相同的`FIRST_SEED`（在`sudoku_gen.c`中定义，设置为 123456 以创建示例）的情况下生成的。在创建多重网格谜题时，你需要记住这一点。网格并不会仅仅因为数量变化而变得不同。



## 设计者多网格数独

在第 17 章中，你了解了如何创建线索形成预定义图案的谜题。你可以将同样的方法应用于多网格数独，效果显著。但必须谨慎选择图案。

代码清单 18-4 展示了生成器主程序的第三个（也是最后一个）版本。和往常一样，我高亮显示了新增部分。

**代码清单 18-4.** sudoku_gen.c——main()的最终版本

`/* sudoku_gen.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include <string.h>`

`#include <time.h>`

`#include "brute_comp.h"`

`#include "count_solved.h"`

`#include "def.h"`

`#include "display.h"`

`#include "display_string.h"`

`#include "fill.h"`

`#include "inconsistent_grid.h"`

`#include "inconsistent_unit.h"`

`#include "init.h"`

`#include "in_box.h"`

`#include "list_solved.h"`

`#include "multi_html.h"`

`#include "save_html.h"`

`#define LOG_TO_FILE___NO`

`#define FILE_NAME "puzzles.txt"`

`#define SAVE_HTML_PUZZLE`

`#define SAVE_HTML_SOLUTION`

`#define DO_PATTERN`

`// N_GRIDS 在 multi_html.h 中定义。`

`// 当 N_GRIDS 介于 2 和 5 之间时，会触发创建多网格谜题。`

`// 对于任何其他值，生成器将创建一个经典数独。`

`#define DO_MULTI_GRID (N_GRIDS >= 2  &&  N_GRIDS <= 5)`

`// 参数`

`#define N_SET_QUADS 5`

`#define N_SET_PAIRS 10`

`#define N_SET_CELLS 0`

`#define ADDITIONAL_CELLS TRUE`

`#define FIRST_SEED 12345`

`#define N_SEEDS 1`

`// 全局变量`

`char *unit_names[3] = {"行", "列", "宫"};`

`char grid[9][9];`

`char row[9][9][2];`

`char col[9][9][2];`

`char box[9][9][2];`

`char solved[9][9];`

`int silent = TRUE;`

`// 本模块的局部变量和函数`

`char puzzle[9][9];`

`int r_1[81];`

`int c_1[81];`

`int k_cell;`

`int remove_quads(int k_puz);`

`int remove_pairs(int k_puz);`

`void make_clue_list(void);`

`int remove_clues(int k_puz);`

`void remove_more_clues(int k_puz);`

`int check_uniqueness(void);`

`// 下表标识了创建多网格数独时，网格 0 中与其他网格重叠的宫。`

`// 第一个宫指 puzzle0，第二个宫指其他谜题：`

`//`

`// N_GRIDS  kPuz=1  kPuz=2  kPuz=3  kPuz=4`

`//     2    b0-b8`

`//     3    b0-b8   b8-b0`

`//     4    b0-b8   b8-b0   b2-b6`

`//     5    b0-b8   b8-b0   b2-b6   b6-b2`

`//`

`// 谜题：     0   1   2   3   4`

`int box0[] = {-1,  0,  8,  2,  6};`

`#ifdef DO_PATTERN`

`const char KEEP0[82] =`

`"..1.1.1.."`

`".1..1..1."`

`"1..1.1..1"`

`"..1…1.."`

`"11..1..11"`

`"..1…1.."`

`"1..1.1..1"`

`".1..1..1."`

`"..1.1.1.."`

`;`

`const char KEEP1[82] =`

`"..11111.."`

`".1.....1."`

`"1..111..1"`

`"1.1…1.1"`

`"1.1.1.1.1"`

`"1.1…1.1"`

`"1..111..1"`

`".1.....1."`

`"..11111.."`

`;`

`const char KEEP2[82] =`

`"..11111.."`

`".1.....1."`

`"1..111..1"`

`"1.1…1.1"`

`"1.1.1.1.1"`

`"1.1…1.1"`

`"1..111..1"`

`".1.....1."`

`"..11111.."`

`;`

`const char KEEP3[] =`

`"..11111.."`

`".1.....1."`

`"1..111..1"`

`"1.1…1.1"`

`"1.1.1.1.1"`

`"1.1…1.1"`

`"1..111..1"`

`".1.....1."`

`"..11111.."`

`;`

`const char KEEP4[] =`

`"..11111.."`

`".1.....1."`

`"1..111..1"`

`"1.1…1.1"`

`"1.1.1.1.1"`

`"1.1…1.1"`

`"1..111..1"`

`".1.....1."`

`"..11111.."`

`;`

`const char *KEEPS[5] = { KEEP0, KEEP1, KEEP2, KEEP3, KEEP4 };`

`#endif`

`//======================================================================== main`

`int main(int argc, char *argv[]) {`

`printf("*** sudoku_gen ***\n");`

`char mess[32];`

`int n_seeds = N_SEEDS;`

`int k_try = 0;`

`#if DO_MULTI_GRID`

`// 创建多网格谜题时，将 n_seed 设置为你需要的谜题数量`

`n_seeds = N_GRIDS;`

`#endif`

`// 打开一个文件来记录结果`

`FILE *fp = NULL;`

`#ifdef LOG_TO_FILE`

`fp = fopen(FILE_NAME, "a");`

`if (fp == NULL) {`

`printf("无法打开文件 '%s' 进行读取\n", FILE_NAME);`

`return EXIT_FAILURE;                                                  //==>`

`}`

`#endif`

`// 尝试给定范围内的所有种子`

`unsigned long start_time = clock();`

`for (int k_seed = 0; k_seed < n_seeds; k_seed++) {`



`int seed = FIRST_SEED + k_seed;`

`srand(seed);`

`int brute_result;`

`int n;`

`// 不断重复生成，直到找到唯一解`

`char puzzle_string[82];`

`char solution_string[82];`

`do {`

`// 生成一个已解开的数独`

`do { init(); } while (fill());`

`// 保存已解开的数独`

`for (int k = 0; k < 9; k++) {`

`for (int j = 0; j < 9; j++) {`

`solved[k][j] = grid[k][j];`

`puzzle[k][j] = grid[k][j];`

`}`

`}`

`#if DO_MULTI_GRID`

`if (k_seed > 0) {`

`// 如果你正在创建多网格谜题，并且已经创建了第一个（谜题 0），则会到达此处。`

`int k0 = box0[k_seed]/3*3;`

`int j0 = box0[k_seed]%3*3;`

`int kk = overlapping_box[k_seed]/3*3;`

`int jj = overlapping_box[k_seed]%3*3;`

`// 构建数字查找列表，以便在创建后续网格时与谜题 0 匹配。`

`char map[10] = {0};`

`for (int k = 0; k < 3; k++) {`

`for (int j = 0; j < 3; j++) {`

`map[(int)grid[(kk + k)][jj + j]] =`

`multi_string[0][SOL][(k0 + k)*9 + j0 + j] - '0'`

`;`

`}`

`}`

`// 转换网格中的数字并保存修改后的网格`

`for (int k = 0; k < 9; k++) {`

`for (int j = 0; j < 9; j++) {`

`grid[k][j] = map[(int)grid[k][j]];`

`solved[k][j] = grid[k][j];`

`puzzle[k][j] = grid[k][j];`

`}`

`}`

`#ifndef DO_PATTERN`

`// 使与谜题 0 重叠的宫格与谜题 0 的对应宫格完全相同`

`for (int k = 0; k < 3; k++) {`

`for (int j = 0; j < 3; j++) {`

`grid[(kk + k)][jj + j] =`

`multi_string[0][PUZ][(k0 + k)*9 + j0 + j] - '0'`

`;`

`}`

`}`

`#endif`

`}`

`#endif`

`#ifdef DO_PATTERN`

`for (int i = 0; i < 81; i++) {`

`if (KEEPS[k_seed][i] == '.') {`

`int k = i / 9;`

`int j = i - k * 9;`

`grid[k][j] = 0;`

`puzzle[k][j] = 0;`

`}`

`}`

`#else`

`//========= 移除 N_SET_QUADS 组四元组线索`

`if (N_SET_QUADS > 0) {`

`int success = remove_quads(k_seed);`

`if (!success) {`

`brute_result = BRUTE_COMP_DIFFERENT;`

`goto skip;                                                      //==>`

`}`

`}`

`//========= 移除 N_SET_PAIRS 组二元组线索`

`if (N_SET_PAIRS > 0) {`

`int success = remove_pairs(k_seed);`

`if (!success) {`

`brute_result = BRUTE_COMP_DIFFERENT;`

`goto skip;                                                      //==>`

`}`

`}`

`//========= 移除 N_SET_CELLS 个单独线索，然后继续移除更多`

`make_clue_list();`

`k_cell = 0;`

`if (N_SET_CELLS > 0) {`

`int success = remove_clues(k_seed);`

`if (!success) {`

`brute_result = BRUTE_COMP_DIFFERENT;`

`goto skip;                                                      //==>`

`}`

`}`

`if (ADDITIONAL_CELLS && k_cell < 81) remove_more_clues(k_seed);`

`#endif`

`//========= 检查解是否真正唯一`

`brute_result = check_uniqueness();`

`//========= 完成`

`for (int k = 0; k < 9; k++) {`

`for (int j = 0; j < 9; j++) {`

`grid[k][j] = puzzle[k][j];`

`}`

`}`

`n = count_solved();`

`if (!silent && fp == NULL) {`

`display();`

`sprintf(mess, "seed %d %d", seed, n);`

`display_string(mess);`

`printf("该谜题包含 %d 个线索:", n);`

`list_solved(stdout);`

`}`

`skip:                                                                    // <==`

`k_try++;`

`printf("%d: %s\n",`

`k_try,`

`(brute_result == BRUTE_COMP_DIFFERENT) ? "否" : "是"`

`);`

`} while (brute_result == BRUTE_COMP_DIFFERENT);`

`// 将谜题和解保存到字符串中`

`int kar = 0;`

`for (int k = 0; k < 9; k++) {`

`for (int j = 0; j < 9; j++) {`

`puzzle_string[kar] = puzzle[k][j] + '0';`

`solution_string[kar] = solved[k][j] + '0';`

`kar++;`

`}`

`}`

`puzzle_string[kar] = '\0';`

`solution_string[kar] = '\0';`

`#if DO_MULTI_GRID`

`// 保存谜题和解的字符串，以便稍后组合成多网格数独`

`for (int i = 0; i < 82; i++) { // 同时复制末尾的 '\0'`

`multi_string[k_seed][PUZ][i] = puzzle_string[i];`

`multi_string[k_seed][SOL][i] = solution_string[i];`

`}`

`#endif`

`#ifdef SAVE_HTML_PUZZLE`

`save_html(puzzle_string, seed, "p");`

`#endif`

`#ifdef SAVE_HTML_SOLUTION`

`save_html(solution_string, seed, "s");`

`#endif`

`if (fp != NULL) {`

`printf("#%d\n", k_seed);`

`fprintf(fp, "%s\t%d", puzzle_string, seed);`

`if (brute_result != BRUTE_COMP_DIFFERENT) {`

`fprintf(fp, "\t%d", n);`

`list_solved(fp);`

`}`

`fprintf(fp, "\n");`

`}`

`} // for (k_seed..`

`#if DO_MULTI_GRID`

`multi_html(FIRST_SEED, PUZ);`

`multi_html(FIRST_SEED, SOL);`

`#endif`

`unsigned long end_time = clock();`

`printf("********* 完成，耗时 %ld 微秒\n", end_time - start_time);`

`if (fp != NULL) fclose(fp);`

`return EXIT_SUCCESS;`

`}`

生成器 `main()` 函数与之前版本相比，第一个不同之处在于 `DO_PATTERN` 的定义。定义 `DO_PATTERN` 的第一个作用是启用 `KEEP*` 数组的定义。`KEEP0` 到 `KEEP4` 决定了武士数独五个网格中线索的位置。但是，如果你在 `multi_html.h` 中将 `N_GRIDS` 设置为 1，则只会创建谜题 0，并且只会使用 `KEEP0`。

一旦定义了线索模式，你需要做的就是使用它们来移除线索。你可以通过以下几行代码来实现：

`for (int i = 0; i < 81; i++) {`

`if (KEEPS[k_seed][i] == '.') {`

`int k = i / 9;`

`int j = i - k * 9;`

`grid[k][j] = 0;`

`puzzle[k][j] = 0;`

`}`

`}`

请注意，当你创建设计型多网格谜题时，无需对重叠宫格做任何处理，因为你已经通过定义 `KEEP*` 数组使它们匹配了。

许多线索模式并不能产生有效的谜题。因此，为多达五个网格定义匹配模式有时会令人有些沮丧。但结果可能非常有价值，如图 18-13 所示的武士数独就令人信服地证明了这一点。

![A978-1-4842-0995-0_18_Fig13_HTML.jpg](img/A978-1-4842-0995-0_18_Fig13_HTML.jpg)

图 18-13.

一个对称的武士数独

## 总结

本章教你如何生成多网格数独。这是本书的最后一章，现在你已经了解了我所知道的关于生成数独谜题的一切。附录 A 将告诉你如何搭建 Eclipse 开发环境。

我希望你喜欢阅读这本书，就像我喜欢写它一样。祝解谜愉快！

