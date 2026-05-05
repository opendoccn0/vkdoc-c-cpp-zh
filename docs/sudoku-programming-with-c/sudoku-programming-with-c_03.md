# 3. 求解器程序

主程序 `sudoku_solver.c` 接收待解的数独，执行一些检查，求解数独，并呈现最终结果。它是将程序所有不同功能模块绑定在一起的模块。

本章及后续章节列出的几个模块中，包含了一些被注释掉的代码片段，其目的是显示算法的部分或最终结果。如果你通过移除包裹它们的 `/*` 和 `*/` 来启用它们，它们将帮助你更好地理解程序的工作原理，并在需要时修改代码。

在讨论主程序本身之前，你需要研究 `def.h`（见代码清单 3-1），这个头文件包含了整个程序使用的定义和声明。

**代码清单 3-1\. def.h**

`/* def.h`

`*`

`* 定义与声明`

`*`

`* 版权所有 (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#ifndef DEF`

`#define DEF`

`// 通用定义`

`#define FALSE 0`

`#define TRUE  1`

`// 日志记录定义`

`#define LOG_FOOTPRINT`

`#define LOG_HIDDEN_PAIR`

`#define LOG_NAKED_QUAD`

`#define LOG_HIDDEN_TRIPLE`

`//#define LOG_IN_OUT`

`#define LOG_LINES`

`#define LOG_NAKED_PAIR`

`#define LOG_NAKED_TRIPLE`

`#define LOG_POINTING_LINE`

`#define LOG_RECTANGLE`

`#define LOG_REMOVE_CANDIDATE`

`#define LOG_BOX_LINE`

`#define LOG_UNIQUE`

`#define LOG_XY_CHAIN`

`#define LOG_Y_WING`

`// 用于在调用 pairs_find() 时区分 Y-wing 和 XY-chain 的定义`

`#define DEF_Y_WING  0`

`#define DEF_XY_CHAIN 1`

`// 用于构建单元格坐标链的结构体和类型定义。`

`// 这使得开发返回单元格列表的函数成为可能。`

`#define MAX_INTER_N 13`

`typedef struct rc_struct *rc_p_t;`

`typedef struct rc_struct {`

`int row;`

`int col;`

`rc_p_t next;`

`} rc_struct_t;`

`// 策略函数`

`typedef int (*f_ptr_t)(void);`

`extern f_ptr_t *strat_all[];`

`extern char **strat_all_names[];`

`extern int n_strat_all[];`

`extern int n_levels;`

`// 解决方案中使用的策略列表`

`// 0 表示 'unique'，40 表示 'backtrack'`

`// 其他策略：(策略层级) * 10 + (该层级内的策略 ID)`

`extern int strats_used[];`

`extern int n_strats_used;`

`// 在某些策略中用于清晰表达`

`#define ROW 0`

`#define COL 1`

`#define BOX 2`

`extern char *unit_names[3];`

`// sudoku_solver.c 中的数独声明`

`extern char grid[9][9][10];`

`extern char row[9][9][2];`

`extern char col[9][9][2];`

`extern char box[9][9][2];`

`// 标志位`

`extern int problem_found;`

`extern int silent;`

`extern int backtracking;`

`// 针对 Windows 不识别 srandom() 和 random() 的补丁`

`#ifdef __WIN32__`

`#define srandom srand`

`#define random rand`

`#endif`

`#` `endif`

前两行和最后一行确保多次包含 `def.h` 不会引起任何问题：

`#ifndef DEF`

`#define DEF`

`...`

`#endif`

这是一种机制，为了安全起见，你应该在所有头文件中使用它：如果与头文件名匹配的标识符未定义，则定义它并执行其余部分。否则，什么都不做。

关于 `FALSE` 和 `TRUE` 的定义，有几点需要说明。为真和假使用符号名称可以使代码更易读，但你必须记住，在 C 语言中，条件 `(an_integer == TRUE)` 仅在 `an_integer` 等于 1 时成立，而条件 `(an_integer)` 在 `an_integer` 不等于零时成立。也就是说，`(an_integer == TRUE)` 和 `(an_integer == FALSE)` 并非互斥的。如果某个变量被破坏（例如，因为你在数组边界外写入），并且 `an_integer` 被赋值为 0 或 1 以外的值，那么 `(an_integer == TRUE)` 会失败，而 `(an_integer != FALSE)` 却会成功！

我在 Mac 上开发了求解器。当我在 PC 上测试代码时，我发现 `stdlib.h` 没有声明 `srandom()` 和 `random()`，并且链接器在库中找不到它们。



由于选择使用 `srandom()` 和 `random()` 而非 `srand()` 和 `rand()`，我编写的代码无法移植到 Windows 系统！我决定坚持自己的选择，因为 `srandom()` 和 `random()` 效果更好，并在 `def.h` 中添加了以下“补丁”：

`#ifdef __WIN32__`

`#define srandom srand`

`#define random rand`

`#endif`

日志记录的定义允许你在某些事件发生时选择性地切换消息的显示，如下所示：

`#ifdef LOG_UNIQUE`

`if (!silent) {`

`printf("unique_unit: %d in (%d,%d) is unique"`

`"within the %s\n",`

`i, kR, kC, what`

`);`

`}`

`#endif`

在这个例子中，你还可以看到全局变量 `silent` 的使用。通过将其设置为 `TRUE`，你可以完全抑制日志记录。此外，最重要的是，你可以在运行时更改 `silent`。它允许你在对数独进行初始清理以及回溯时，临时抑制日志记录。

暂时忽略与 `pairs_find()` 相关的定义。你将在第 10 章和第 11 章中了解它们，这两章解释了 Y-wing 和 XY-chain 策略的实现。

定义

`typedef int (*f_ptr_t)(void);`

以及声明

`extern f_ptr_t *strat_all[];`

`extern char **strat_all_names[];`

`extern int n_strat_all[];`

`extern int n_levels;`

使得无需逐个调用，即可执行任意特定难度级别的策略序列。求解器在主程序（`sudoku_solver.c`）中按如下方式初始化数组 `strat_all`、`strat_all_names` 和 `n_strat_all`：

`// 策略数组`

`//`

`// 简单策略（级别 0）`

`f_ptr_t strat0[] = {unique_loop};`

`char *strat0_names[] = {`

`"unique-loop"`

`};`

`//`

`// 容易策略（级别 1）`

`f_ptr_t strat1[] = {naked_pair, hidden_pair, box_line, pointing_line};`

`char *strat1_names[] = {`

`"naked-pair", "hidden-pair", "box-line", "pointing-line"`

`};`

`//`

`// 中级策略（级别 2）`

`f_ptr_t strat2[] = {naked_triple, hidden_triple, lines_2,`

`naked_quad, y_wing`

`};`

`char *strat2_names[] = {`

`"naked-triple", "hidden-triple", "lines-2", "naked-quad", "Y-wing"`

`};`

`//`

`// 复杂策略（级别 3）`

`f_ptr_t strat3[] = {rectangle, xy_chain, lines_3, lines_4};`

`char *strat3_names[] = {`

`"rectangle", "XY-chain", "lines-3", "lines-4"`

`};`

`//`

`// 所有策略`

`f_ptr_t *strat_all[] = {`

`&strat0[0], &strat1[0], &strat2[0], &strat3[0]`

`};`

`char **strat_all_names[] = {`

`&strat0_names[0], &strat1_names[0], &strat2_names[0], &strat3_names[0]`

`};`

`int n_strat_all[] = {`

`sizeof(strat0)/sizeof(f_ptr_t),`

`sizeof(strat1)/sizeof(f_ptr_t),`

`sizeof(strat2)/sizeof(f_ptr_t),`

`sizeof(strat3)/sizeof(f_ptr_t)`

`};`

`int n_levels = N_LEVELS;`

首先，你初始化特定难度级别的策略组，如下面级别 1 的示例所示：

`// 容易策略（级别 1）`

`f_ptr_t strat1[] = {naked_pair, hidden_pair, box_line, pointing_line};`

`char *strat1_names[] = {`

`"naked-pair", "hidden-pair", "box-line", "pointing-line"`

`};`

然后，你初始化所有级别的数组。

由于所有实现策略的函数都没有参数并返回一个 `int` 值，你可以通过一个简单的循环来执行特定级别的所有策略，如下例所示，其中 `k_level` 是一个小于 `n_levels` 的非负数：

`for (int k_strat = 0; k_strat < n_strat_all[k_level]; k_strat++) {`

`printf("Executing %s...\n", strat_all_names[k_level][k_strat]);`

`int result = strat_all[k_level][k_strat]();`

`printf("...%s happened\n", (result)?"something":"nothing");`

`}`

为了提高代码的可读性，你也可以决定使用指针，如下所示：

`f_ptr_t *strats = strat_all[k_level];`

`char **strat_names = strat_all_names[k_level];`

`int n_strat = n_strat_all[level];`

`for (int k_strat = 0; k_strat < n_strat; k_strat++) {`

`printf("Executing %s...\n", strat_names[k_strat]);`

`int result = strats[k_strat]();`

`printf("...%s happened\n", (result)?"something":"nothing");`

`}`



`strats_used` 和 `n_strats_used` 使得求解器能够保存解决特定数独谜题所需的所有策略列表。当程序连续求解多个谜题时，这种策略使用摘要非常有用。（更多信息请参见第 14 章）。

在 `def.h` 的其余语句中，只有 `problem_found` 和 `backtracking` 的声明需要一些解释，但在此处解释它们可能会造成混淆。你将在第 13 章中找到它们的描述，该章节涉及回溯的实现。

既然你已经了解了 `def.h` 的大部分功能，现在可以看看主程序了。它的第一部分由“包含”语句组成，如代码清单 3-2 所示。

代码清单 3-2. sudoku_solver.c – 第 1 部分：包含文件

`/* sudoku_solver.c`

`*`

`* 主程序。`

`*`

`* 版权 (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include <string.h>`

`#include "backtrack.h"`

`#include "box_line.h"`

`#include "cleanup.h"`

`#include "count_candidates.h"`

`#include "count_solved.h"`

`#include "def.h"`

`#include "display.h"`

`#include "display_strats_in_clear.h"`

`#include "display_string.h"`

`#include "hidden_pair.h"`

`#include "hidden_triple.h"`

`#include "inconsistent_grid.h"`

`#include "init.h"`

`#include "lines_2.h"`

`#include "lines_3.h"`

`#include "lines_4.h"`

`#include "naked_pair.h"`

`#include "naked_quad.h"`

`#include "naked_triple.h"`

`#include "pointing_line.h"`

`#include "rectangle.h"`

`#include "solve.h"`

`#include "unique_loop.h"`

`#include "xy_chain.h"`

`#include "y_wing.h"`

请注意，这些包含文件是按字母顺序排列的。这是可行的，因为它们的顺序无关紧要。依赖包含文件的顺序是一种非常糟糕的编程实践，只会导致灾难！

在包含文件之后，是两个配置参数的定义。

`//#define USE_FILES`

`#define N_LEVELS 4  // 策略的层级`

求解器会查找 `USE_FILES` 的定义，以决定是解决文件中包含的多个谜题，还是解决通过输入参数传递给程序的单个谜题。在上面的代码中，定义前的注释使其处于非激活状态。

然后，是全局变量的定义（参见代码清单 3-3）。这些是在 `def.h` 中声明的变量。

代码清单 3-3. sudoku_solver.c – 第 2 部分：全局变量

`// 数独网格和数独索引数组`

`char grid[9][9][10];`

`char row[9][9][2];`

`char col[9][9][2];`

`char box[9][9][2];`

`// 用于清晰显示的单位名称`

`char *unit_names[3] = {"行", "列", "宫"};`

`// 简单策略（第 1 级）`

`f_ptr_t strat1[] = {`

`naked_pair, hidden_pair, box_line, pointing_line`

`};`

`char *strat1_names[] = {`

`"裸对", "隐对", "宫行/宫列",`

`"指向对"`

`};`

`int n_strat1 = sizeof(strat1)/sizeof(f_ptr_t);`

`// 中级策略（第 2 级）`

`f_ptr_t strat2[] = {`

`naked_triple, hidden_triple, lines_2,`

`naked_quad, y_wing`

`};`

`char *strat2_names[] = {`

`"裸三", "隐三", "行/列-2",`

`"裸四", "Y-Wing", "XY-Chain"`

`// 警告：附加了 "XY-chain"`

`};`

`int n_strat2 = sizeof(strat2)/sizeof(f_ptr_t);`

`// 复杂策略（第 3 级）`

`// 警告：将 XY-chain 保持在第一个位置`

`//          因为 strategy() 依赖它来设置`

`//          strats_used`

`f_ptr_t strat3[] = {`

`xy_chain, rectangle, lines_3, lines_4`

`};`

`char *strat3_names[] = {`

`"XY-Chain", "矩形", "行/列-3", "行/列-4"`

`};`

`int n_strat3 = sizeof(strat3)/sizeof(f_ptr_t);`

`// 已使用策略列表（从未超过 19 个）`

`int strats_used[50];`

`int n_strats_used;`

`// 全局标志，用于从嵌套调用中“跳出”`

`int problem_found = FALSE;`

`int silent = FALSE;`

之后，可执行语句开始，求解器会根据你是否定义了 `USE_FILES` 而遵循不同的路径。这是通过向 C 预处理器使用 `ifdef` 指令实现的：

`int main(int argc, char *argv[]) {`

`#ifdef USE_FILES`

`... 处理从文件读取的多个谜题的代码。`

`... 参见` 第 14 章。

`#else`

`... 处理从输入参数获得的单个谜题的代码。`

`#endif`

代码清单 3-4 展示了求解器如何从输入参数获取谜题定义并检查其正确性。

代码清单 3-4. sudoku_solver.c – 第 3 部分：检查

`#else`

`// 检查是否存在输入的数独字符串`

`if (argc < 2) {`

`puts("*** 你需要提供一个数独字符串");`

`return EXIT_FAILURE;`

`}`

`// 检查数独字符串是否为 81 个字符长`

`if (strlen(argv[1]) != 81) {`

`puts("*** 数独字符串必须为 81 个字符长");`

`return EXIT_FAILURE;`

`}`

`// 检查数独字符串是否仅由 0 到 9 的数字组成`

`for (int k = 0; k < 81; k++) {`

`if (argv[1][k] < '0' || argv[1][k] > '9') {`

`puts("*** 数独字符串只能包含 0 到 9 的数字");`

`return EXIT_FAILURE;`

`}`

`}`

这些并非详尽无遗且万无一失的检查，但它们能捕获一些会阻止程序运行的主要错误。

它们确保你启动程序时至少带有一个参数，第一个参数中包含的字符串长度为 81 个字符（即等于数独中的单元格数量），并且该字符串由 0 到 9 的数字组成（1 到 9 表示提示数，0 表示谜题中的空单元格）。显然，这并不意味着该字符串代表一个有效的数独谜题，因为并非所有数字序列都允许有一个（且只有一个）解，但这总比没有检查要好。关于此参数的更多信息，请参见“输入/输出”部分。

`sudoku_solver.c` 的最后一部分是你进行有趣工作的地方（参见代码清单 3-5）。

代码清单 3-5. sudoku_solver.c – 第 4 部分：求解数独

`// 打印数独字符串`

`if (argc > 2) {`

`printf("--- \"%s\"\n", argv[2]);`

`}`

`printf("--- \"%s\"\n", argv[1]);`

`// 初始化数独数组`

`init(argv[1])` `;`

`display();`

`// 通过初始清理移除不可能的数字，不显示任何日志消息`

`printf("sudoku: 初始网格包含 %d 个已解单元格\n",`

`count_solved()`

`);`

`silent = TRUE;`

`cleanup()` `;`

`silent = FALSE;`

`printf("sudoku: 初始清理后，网格包含 %d 个已解单元格\n", count_solved()`

`);`

`display();`

`// 执行策略`

`solve()` `;`

`// 必要时进行回溯`

`if (count_solved() < 81) {`

`backtracking = TRUE;`

`backtrack(0)` `;`

`backtracking = FALSE;`

`}`

`// 检查一切是否正常`

`if (inconsistent_grid()) {`

`printf("*** 网格不一致\n");`

`}`

`printf("sudoku: 最终网格包含 %d 个已解单元格\n ",`

`count_solved()`

`);`

`display();`

`display_string();`

`printf("使用的策略 %d 个: ", n_strats_used);`

`/*`

`for (int k = 0; k < n_strats_used; k++) {`

`printf(" %d", strats_used[k]);`

`}`

`printf("\n");`

`*/`

`display_strats_in_clear();`

`#endif`

`return EXIT_SUCCESS;`

`}`

`sudoku_solver.c` 通过执行四个函数来完成其工作，这些函数在代码清单 3-5 中以粗体突出显示。以下各节将详细描述前三个函数。关于 `backtrack()` 函数的描述，请参考第 13 章。



## init( )

此函数初始化数独数组，并根据输入的数独字符串填充网格（参见代码清单 3-6）。

代码清单 3-6\. init.c

`/* init.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "def.h"`

`#include "init.h"`

`void init(char *arg) {`

`#ifdef LOG_IN_OUT`

  `printf("--- init >>>\n");`

`#endif`

  `// 初始化数独数组`

  `for (int k = 0; k < 9; k++) {`

    `for (int j = 0; j < 9; j++) {`

      `grid[k][j][0] = 9;`

      `for (int i = 1; i <= 9; i++) {`

        `grid[k][j][i] = TRUE;`

        `}`

      `row[k][j][0] = k;`

      `row[k][j][1] = j;`

      `col[j][k][0] = k;`

      `col[j][k][1] = j;`

      `box[k/3*3+j/3][k%3*3+j%3][0] = k;`

      `box[k/3*3+j/3][k%3*3+j%3][1] = j;`

      `}`

    `}`

  `// 将数独字符串保存到数组中`

  `for (int k = 0; k < 81; k++) {`

    `int kR = k / 9;`

    `int kC = k – kR * 9;`

    `if (arg[k] != '0') {`

      `for (int i = 1; i <= 9; i++) {`

        `grid[kR][kC][i] = FALSE;`

        `}`

      `grid[kR][kC][arg[k] - '0'] = TRUE;`

      `grid[kR][kC][0] = 1;`

      `}`

    `}`

`/*`

  `// 显示已分配的数字`

  `for (int k = 0; k < 9; k++) {`

    `for (int j = 0; j < 9; j++) {`

      `if (grid[k][j][0] == 1) {`

        `int i = 0;`

        `do {`

          `i++;`

          `} while (grid[k][j][i] == 0);`

        `printf("%d", i);`

        `}`

      `else {`

        `printf(".");`

        `}`

      `}`

    `printf("\n");`

    `}`

`*/`

`#ifdef LOG_IN_OUT`

  `printf("<<< init ---\n");`

`#endif`

  `}`

第一组 for 循环与输入字符串无关。它设置数组 `row`、`col` 和 `box`，使它们指向数独网格（即数组 `grid`）中的正确单元格。同时，它还将网格中的每个单元格初始化为包含所有九个可能的候选数。

第二组 for 循环检查输入字符串的每个字符，当字符非零时，将网格的对应元素设置为该数字。

实际上，这很简单。

## cleanup( )

此函数使用 0 级策略“裸单数”和“清理”，从初始数独中移除尽可能多的候选数。如代码清单 3-7 所示，它只是对网格中的每个单元格执行函数 `cleanup_around()`。

代码清单 3-7\. cleanup.c

`/* cleanup.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "cleanup.h"`

`#include "cleanup_around.h"`

`#include "def.h"`

`void cleanup() {`

`#ifdef LOG_IN_OUT`

`printf("--- cleanup >>>\n");`

`#endif`

`for (int k = 0; k < 9 && !problem_found; k++) {`

`for (int j = 0; j < 9 && !problem_found; j++) {`

`if (grid[k][j][0] == 1) cleanup_around(k, j);`

`}`

`}`

`#ifdef LOG_IN_OUT`

`printf("<<< cleanup ---\n");`

`#endif`

`}`

注意，当变量 `problem_found` 不为 `FALSE` 时，两个 for 循环都会中止。正如我之前所说，我将在第 13 章中解释如何使用 `problem_found`。

函数 `cleanup_around()`（参见代码清单 3-8）对包含指定单元格的行、列和宫执行函数 `cleanup_unit()`。

代码清单 3-8. cleanup_around.c

`/* cleanup_around.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "cleanup_around.h"`

`#include "cleanup_unit.h"`

`#include "def.h"`

`void cleanup_around(int k, int j) {`

`#ifdef LOG_IN_OUT`

`printf("--- cleanup_around (%d,%d) >>>\n", k, j);`

`#endif`

`cleanup_unit("row", k, j, row[k]);`

`if (!problem_found) cleanup_unit("column", k, j, col[j]);`

`if (!problem_found) cleanup_unit("box", k, j, box[k/3*3+j/3]);`

`#ifdef LOG_IN_OUT`

`printf("<<< cleanup_around (%d,%d) ---\n", k, j);`

`#endif`

`}`

现在你需要查看 `cleanup_unit()`（参见代码清单 3-9）。

代码清单 3-9\. cleanup_unit.c

`/* cleanup_unit.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "cleanup_around.h"`

`#include "cleanup_unit.h"`

`#include "def.h"`

`#include "remove_candidate.h"`

`void cleanup_unit(char *what, int kElem, int jElem, char unit[9][2]) {`

`#ifdef LOG_IN_OUT`

`printf("--- cleanup_unit (%s) for (%d,%d) >>>\n", what, kElem, jElem);`

`#endif`

`char *elem = grid[kElem][jElem];`

`if (elem[0] == 1) {`

`int i = 0;`

`do { i++; } while (elem[i] == FALSE);`

`for (int j1 = 0; j1 < 9 && !problem_found; j1++) {`

`int kR = unit[j1][ROW];`

`int kC = unit[j1][COL];`

`if ((kR != kElem || kC != jElem) &&`

`grid[kR][kC][i] != FALSE`

`) {`

`char mess[40];`

`sprintf(mess, "cleanup_unit [%s of (%d,%d)]",`

`what, kElem, jElem`

`);`

`remove_candidate(mess, i, kR, kC);`

`if (grid[kR][kC][0] == 1` `&&` `!problem_found) {`

`cleanup_around(kR, kC);`

`}`

`}`

`}`

`}`

`#ifdef LOG_IN_OUT`

`printf("<<< cleanup_unit (%s) for (%d,%d) ---\n", what, kElem, jElem);`

`#endif`

`}`

如果 `cleanup_unit()` 发现坐标为 `(kElem,jElem)` 的单元格已解出（即 `elem[0] == 1`），它会从给定单元中移除所有与解出该单元格的数字 `i` 相同的候选数。它通过执行函数 `remove_candidate()` 来实现这一点。**加粗**部分值得更详细地审视：如果从单元格 `(kR,kC)` 中移除一个候选数后，该单元格只剩下一个候选数，则函数会为该单元格执行 `cleanup_around()`。这就是应用“裸单数”策略的方式，但有趣的是，正如你所见，`cleanup_around()` 会执行 `cleanup_unit()`。这意味着 `cleanup_unit()` 通过 `cleanup_around()` 递归地调用自身。

只有当存在明确定义的终止条件时，才能递归地执行函数，以确保递归不会无限进行下去（即直到堆栈溢出且程序崩溃）。这在求解器的情况下确实成立，因为只有当解出一个单元格时才会递归地执行 `cleanup_around()`，而一个谜题中只有 81 个单元格。

`remove_candidate()` 函数很直接（参见代码清单 3-10）。

代码清单 3-10. remove_candidate.c

`/* remove_candidate.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "def.h"`

`#include "remove_candidate.h"`

`void remove_candidate(*caller, int i, int k, int j) {`

`grid[k][j][i] = FALSE;`

`grid[k][j][0]--;`

`#ifdef LOG_REMOVE_CANDIDATE`

`if (!silent) {`

`printf("%s: removed %d from (%d,%d)\n", caller, i, k, j);`

`}`

`#endif`

`if (grid[k][j][0] < 1) {`

`if (!silent) {`

`printf("*** No candidates left in (%d,%d)\n", k, j);`

`}`

`problem_found = TRUE;`

`}`

`}`

**加粗**的语句是关键语句：第一条语句将单元格 `(k,j)` 的第 `i` 个数字设置为 `FALSE`，第二条语句将候选数计数器减一。注意，`remove_candidate()` 不会检查 `i` 是否确实是 `(k,j)` 中存在的候选数。你必须在执行该函数之前进行检查。如果对指定单元格中不存在的候选数执行 `remove_candidate()`，会导致该单元格的候选数计数器（即 `grid[k][j][0]`）错误地递减，从而造成灾难性后果。



## solve( )

函数 `solve()` 会持续执行策略函数，直到所有 81 个单元格都被解出，或者连续两次执行策略都无法移除任何一个候选数（参见代码清单 3-11）。

代码清单 3-11\. solve.c

`/* solve.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include <string.h>`

`#include "count_candidates.h"`

`#include "def.h"`

`#include "display.h"`

`#include "display_string.h"`

`#include "execute_strategies.h"`

`#include "keep_going.h"`

`#include "solve.h"`

`void solve() {`

`#ifdef LOG_IN_OUT`

`printf("--- solve >>>\n");`

`#endif`

`if (!backtracking) n_strats_used = 0;`

`int n_candidates = count_candidates();`

`int n_candidates_old = n_candidates + 1;`

`while (keep_going()  &&  n_candidates < n_candidates_old) {`

`n_candidates_old = n_candidates;`

`if (keep_going()`  `&&`  `!execute_strategies(0)) {`

`if (keep_going()`  `&&`  `!execute_strategies(1)) {`

`if (keep_going()`  `&&`  `!execute_strategies(2)) {`

`execute_strategies(3);`

`}`

`}`

`}`

`n_candidates = count_candidates();`

`}`

`#ifdef LOG_IN_OUT`

`printf("<<< solve ---\n");`

`#endif`

`}`

`keep_going()` 是一个单行函数，定义它主要是为了提高代码可读性（参见代码清单 3-12）。

代码清单 3-12\. keep_going.c

`/* keep_going.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "count_solved.h"`

`#include "def.h"`

`int keep_going(void) {`

`return (count_solved() < 81  &&  !problem_found);`

`}`

因此，只要还有未解出的单元格、谜题保持一致，并且上一次循环执行移除了至少一个候选数，主循环就会继续执行。

`solve()` 的核心在于用粗体标出的四行代码（注意，这些花括号在语法上并非必需，仅用于提高代码可读性）。每一行都针对从 0 到 3 递增的难度级别，执行了 `execute_strategies()`（参见代码清单 3-13）。

但是，由于 `execute_strategies()` 仅当某个策略移除了至少一个候选数时才返回 `TRUE`，因此 `solve()` 只在较简单的策略完全没有效果时，才会尝试更难的策略。例如，如果 `execute_strategies(1)` 返回 `TRUE`，意味着某个级别 1 的策略成功移除了至少一个候选数。那么，第三个 `if` 的条件就不成立，`solve()` 不会继续执行 `execute_strategies(2)`，而是更新 `n_candidates` 并开始新一轮循环，从级别 0 的策略开始。如果 `execute_strategies(1)` 返回 `FALSE`，意味着没有级别 1 的策略成功移除任何候选数，那么 `solve()` 会通过在其后的 `if` 条件中调用 `execute_strategies(2)` 来尝试级别 2 的策略。

代码清单 3-13. execute_strategies.c

`/* execute_strategies.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "count_candidates.h"`

`#include "count_solved.h"`

`#include "def.h"`

`#include "display.h"`

`#include "display_string.h"`

`#include "execute_strategies.h"`

`#include "keep_going.h"`

`#include "unique_loop.h"`

`/*`

`* 当至少一个候选数被移除时返回 TRUE。`

`*`

`* 它会遍历该级别的所有策略，但前提是没有候选数被移除。`

`* 一旦有候选数被移除，它就中止循环并返回。`

`*/`

`int execute_strategies(int level) {`

`#ifdef LOG_IN_OUT`

`printf("--- execute_strategies >>>\n");`

`#endif`

`f_ptr_t *strats = strat_all[level];`

`char **strat_names = strat_all_names[level];`

`int n_strat = n_strat_all[level];`

`int n_candidates = count_candidates();`

`int n_candidates_initial = n_candidates;`

`for (  int k = 0;`

`k < n_strat && keep_going()  &&`  `n_candidates == n_candidates_initial` `;`

`k++`

`) {`

`(void)strats[k]();`

`n_candidates = count_candidates();`

`if (n_candidates < n_candidates_initial) {`

`if (!backtracking) {`

`strats_used[n_strats_used] = level * 10 + k;`

`n_strats_used++;`

`}`

`if (!silent) {`

`printf("策略: 应用 '%s' 后，网格包含 "`

`"%d 个已解单元格\n\n", strat_names[k], count_solved()`

`);`

`}`

`if (!silent) { display(); display_string(); }`

`}`

`}`

`#ifdef LOG_IN_OUT`

`printf("<<< execute_strategies ---\n");`

`#endif`

`return (n_candidates < n_candidates_initial);`

`}`

为了保证程序能用尽可能简单的策略解出谜题，`solve()` 中的 while 循环必须在任何策略移除了至少一个候选数时，从级别 0 的策略重新开始。要理解这是如何发生的，请看 `execute_strategies()` 中的 for 循环（参见代码清单 3-13），特别是用粗体标出的结束条件：一旦某个策略导致候选数数量减少，循环就会终止。候选数数量的减少也会导致该函数返回 `TRUE`，正如你已经看到的，这会强制 `solve()` 中的 while 循环从级别 0 的策略重新开始。

如果给定级别的策略都没有移除候选数，for 循环会完整执行，`execute_strategies()` 返回 `FALSE`，从而强制 `solve()` 尝试更难的策略，直到达到级别 3。

## 计数

在前面的章节中，你已经看到有两个计数函数：`count_solved()`（参见代码清单 3-14）和 `count_candidates()`（参见代码清单 3-15）。它们的名称已经说明了各自的功能。

代码清单 3-14\. count_solved.c

`/* count_solved.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "count_solved.h"`

`#include "def.h"`

`int count_solved() {`

`#ifdef LOG_IN_OUT`

  `printf("--- count_solved >>>\n");`

`#endif`

  `int result = 0;`

  `for (int k = 0; k < 9; k++) {`

    `for (int j = 0; j < 9; j++) {`

      `if (grid[k][j][0] == 1) result++;`

      `}`

    `}`

`#ifdef LOG_IN_OUT`

  `printf("<<< count_solved ---\n");`

`#endif`

  `return result;`

  `}`

代码清单 3-15. count_candidates.c

`/* count_candidates.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "def.h"`

`int count_candidates() {`

`#ifdef LOG_IN_OUT`

  `printf("--- count_candidates >>>\n");`

`#endif`

  `int result = 0;`

  `for (int k = 0; k < 9; k++) {`

    `for (int j = 0; j < 9; j++) {`

      `result += grid[k][j][0];`

      `}`

    `}`

`#ifdef LOG_IN_OUT`

  `printf("<<< count_candidates ---\n");`

`#endif`

  `return result;`

  `}`

如你所见，`count_solved()` 和 `count_candidates()` 之间唯一的区别在于：`count_solved()` 对每个只有一个候选数的单元格加 1，而 `count_candidates()` 则累加所有单元格的候选数计数器。你也可以只编写一个函数，并使用参数来在这两个语句之间进行选择，如下所示：

`int count(int what) { // what: 0 表示计数已解单元格，否则计数候选数`

  `int result = 0;`

  `for (int k = 0; k < 9; k++) {`

    `for (int j = 0; j < 9; j++) {`

      `if (what) result += grid[k][j][0];     // 计数候选数`

      `else if (grid[k][j][0] == 1) result++; // 计数已解单元格`

      `}`

    `}`

  `return result;`

  `}`

使用两个独立函数的唯一优点是，你更有可能避免混淆，并且可以更容易地插入 `printf()` 进行调试。两种方式差别不大。



## 检查一致性

你可能已经注意到在清单 3-5 中调用了 `inconsistent_grid()`。这个函数（参见清单 3-16 和 3-17）确保网格中不包含空单元格（即完全没有候选数）或包含多个由相同数字解出的单元格的单元（例如，同一行中有两个 7）。

清单 3-16. inconsistent_grid.c

`/* inconsistent_grid.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "def.h"`

`#include "inconsistent_grid.h"`

`#include "inconsistent_unit.h"`

`int inconsistent_grid() {`

  `int result = FALSE;`

  `for (int k = 0; k < 9 && !result; k++) {`

    `result |= inconsistent_unit("row", k, row[k]);`

    `if (!result) {`

      `result |= inconsistent_unit("column", k,`

                                  `col[k]`

                                  `);`

      `if (!result) {`

        `result |= inconsistent_unit("box", k, box[k]);`

        `}`

      `}`

    `} // for (int k..`

  `return result;`

  `}`

`inconsistent_grid()` 对数独的每一行、每一列和每一个宫执行 `inconsistent_unit()`，一旦发现某个单元不一致，立即中止执行。

清单 3-17. inconsistent_unit.c

`/* inconsistent_unit.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "def.h"`

`#include "inconsistent_unit.h"`

`int inconsistent_unit(char *what, int kG, char unit[9][2]) {`

  `int result = FALSE;`

  `int i_vect[10] = {0};`

  `for (int k = 0; k < 9 && !result; k++) {`

    `int kR = unit[k][ROW];`

    `int kC = unit[k][COL];`

    `char *elem = grid[kR][kC];`

    `if (elem[0] < 1) {  // 我们有一个空单元格`

      `result = TRUE;`

      `if (!silent) {`

        `printf("*** (%d,%d) has %d candidates\n", kR, kC, elem[0]);`

        `}`

      `} // if (elem[0]..`

    `else if (elem[0] == 1) {`

      `int i = 0;`

      `do { i++; } while (!elem[i]);`

      `if (i_vect[i] == FALSE) {`

        `i_vect[i] = TRUE;`

        `}`

      `else {  // 我们有一个重复的解`

        `result = TRUE;`

        `if (!silent) {`

          `printf("*** More than a single %d solution in %s %d\n", i, what, kG);`

          `}`

        `} // else..`

      `} // else if (elem[0]..`

    `} // for (int k..`

  `problem_found = result;`

  `return result;`

  `}`

## 输入/输出

你已经习惯了通过智能对话框和炫酷图形与计算机程序交互。事实上，图形用户界面（GUI）驱动着大多数应用的规格说明和大部分设计。但一个用于求解和生成数独谜题的程序是不同类型的程序，因为它不需要与用户进行太多交互。特别是，求解器程序只需要一个输入：初始数独。而作为输出，它只需要列出它消除了哪些候选数以及原因，然后显示已解出的谜题。

你感兴趣的是求解数独，而不是花哨的图形。不是吗？

因此，求解器接受一个由 81 个字符组成的字符串作为谜题，这些字符代表从左到右、从上到下扫描的单元格内容，空单元格用零表示。例如，你将使用以下字符串输入图 1-2 中部分解出的数独：

`409701003005400200060503040078614900000958400954372186013840020042100308890235014`

以字符串形式提供待解数独可能看起来有些笨拙，但实际上比拥有一个强迫你手动填写数独网格的花哨输入界面更方便。输入命令行指令通常比点击对话框按钮高效得多。

程序生成的信息也具有非常简单的格式。每当有事件发生（即，当应用某个策略导致解出一个单元格或移除候选数时），程序会向标准输出发送一行或两行文本。它还会显示正在求解的谜题的当前状态。不是用图形，而是用 ASCII 字符。例如，程序会像图 3-1 所示那样显示图 1-2 的谜题。

![A978-1-4842-0995-0_3_Fig1_HTML.gif](img/A978-1-4842-0995-0_3_Fig1_HTML.gif)

图 3-1.

数独显示

已解出的数字用圆括号突出显示，并放置在单元格的中间。执行显示功能的完整代码见清单 3-18。

清单 3-18. display.c

`/* display.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "def.h"`

`#include "display.h"`

`void display() {`

`char *h =`

`"  ++---+---+---++---+---+---++---+---+---++";`

`char *hh =`

`"  ++===+===+===++===+===+===++===+===+===++";`

`int jBase[] = {2, 6, 10, 15, 19, 23, 28, 32, 36};`

`printf(`

`"     0   1   2    3   4   5    6   7   8\n"`

`);`

`for (int k = 0; k < 9; k++) {`

`if (k%3 == 0) {`

`printf("%s\n", hh);`

`}`

`else {`

`printf("%s\n", h);`

`}`

`//       000 000 111  111 122 222  223 333 333`

`//       234 678 012  567 901 345  890 234 678`

`char top[42] =`

`"||   |   |   ||   |   |   ||   |   |   ||";`

`char mid[42] =`

`"||   |   |   ||   |   |   ||   |   |   ||";`

`char bot[42] =`

`"||   |   |   ||   |   |   ||   |   |   ||";`

`char *displ[42] = {top, mid, bot};`

`for (int j = 0; j < 9; j++) {`

`if (grid[k][j][0] == 1) {`

`int i = 0;`

`do { i++; } while (grid[k][j][i] == 0);`

`mid[jBase[j]] = '(';`

`mid[jBase[j]+1] = '0'+i;`

`mid[jBase[j]+2] = ')';`

`}`

`else {`

`for (int i = 0; i < 9; i++) {`

`if (grid[k][j][i+1] != 0) {`

`displ[i/3][jBase[j] + i%3] = '0' + (i+1);`

`}`

`} // for (int i..`

`} // else..`

`} // for (int j..`

`printf("  %s\n", displ[0]);`

`printf("%d %s\n", k, displ[1]);`

`printf("  %s\n", displ[2]);`

`}`

`printf("%s\n", hh);`

`}`

对于网格的每一行，`display()` 准备三个字符数组（`top`、`mid` 和 `bot`），然后用候选数填充它们。棘手之处在于让 `jBase` 中定义的行偏移量指向 `top`/`mid`/`bot` 中的空白序列。要理解这一点，请参考字符数组上方注释中列出的空白偏移量。

请注意，一些右花括号后面跟着一个注释，指示它们关闭的是哪个代码块。当嵌套超过两个块语句和/或开闭花括号之间有一定距离时，这种做法使源代码更易于阅读。软件开发环境已使其几乎多余，因为它们会高亮显示你点击的闭花括号对应的开花括号（反之亦然），但在阅读列表时，这些小注释仍然有用，尤其是在打印出来时。

最后，程序可以通过函数 `display_string()`（见清单 3-19）将数独谜题显示为一个 81 个字符的字符串。

清单 3-19. display_string.c

`/* display_string.c`

`*`

`* Copyright (C) 2015  Giulio Zambon  -` `http://zambon.com.au/`

`*`

`*/`

`#include <stdio.h>`

`#include <stdlib.h>`

`#include "def.h"`

`#include "display_string.h"`

`void display_string() {`

`printf("****** ");`

`for (int k = 0; k < 9; k++) {`

`for (int j = 0; j < 9; j++) {`

`char *elem = grid[k][j];`

`if (elem[0] > 1) {`

`printf("0");`

`}`

`else {`

`int i = 0;`

`do { i++; } while (!elem[i]);`

`printf("%d", i);`

`}`

`}`

`}`

`printf("\n");`

`}`



## 总结

在本章中，我解释了数独求解器的主程序，以及用于初始化数独数组、解谜和显示信息的实用函数。下一章是系列章节中的第一章，专门介绍求解策略的实现。首先登场的是：0 级唯一策略。

