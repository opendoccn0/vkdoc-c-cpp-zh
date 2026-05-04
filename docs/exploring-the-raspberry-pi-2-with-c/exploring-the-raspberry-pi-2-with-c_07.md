# 5.3 GPIO gp 命令

树莓派拥有丰富的资源可供利用。然而，GPIO 资源使其能够与各种计划外的应用进行接口连接。在本章中，我们将介绍 `gp` 命令并说明其用例。



## Unix 命令行惯例

一些初次接触树莓派的用户也是第一次接触 Linux，因此在介绍 `gp` 命令及其选项之前，有必要回顾一下 Unix（以及 Linux）的命令行惯例。了解这些规则将帮助你理解并应用更复杂的命令行选项序列。

在 Unix 开发初期（早于 Linux），程序员们很快意识到，命令行选项的处理需要由某个通用的库例程来完成。否则，每个命令不仅要有自己独特的选项解析代码，而且很可能每个命令都会采用各自不同的惯例。

`getopt(3)` 库例程就是解决这个问题的答案。感兴趣的朋友可以通过在树莓派上执行以下命令来了解它：

`$ man 3` `getopt`

这个 `getopt(3)` 例程为 Unix 命令提供了一致性，并让程序员免于自行编写选项解析代码。后来，GNU 增加了 `getopt_long(3)` 以支持长选项。不过，我们在此忽略长选项，因为已安装的实用程序中并未使用它们。

Unix 命令采用的通用惯例如下：

`$ command -options arg1 arg2 ... argn`

换句话说，选项（如果指定）总是紧跟在命令名之后、参数（如果有）之前。参数（如果给出）总是跟在选项之后。

选项与参数之间通过前导连字符分隔。例如，你可以通过以下方式获取 `gp` 命令的帮助信息：

`$ gp -h`

`h` 前面的连字符向命令表明这是一个选项字母（而不是文件名）。

有些选项可以带有参数。例如，你可以像这样使用 `gp` 命令将 GPIO 4 设置为输出：

`$ gp -g 4 -o`

选项 `-g` 后面的 `4` 是该选项的参数。随后的 `-o` 只是另一个选项，表示将选定的 GPIO 设置为输出（该选项不带参数）。

不过，参数和选项之间不需要用空格分隔。以下写法完全有效且等效：

`$ gp -g4 -o`

有时，带参数的选项可能会引发问题。如果你忘记了某个选项的参数，后面的选项可能会被解释为该选项的参数。这种错误令人烦恼，因为你会纳闷为什么后面的选项被忽略了（它被当成了参数）。如果某个命令似乎忽略了一个选项，请检查这种情况。

不带参数的选项可以组合在一起。例如，`gp` 命令的 `-o`（将 GPIO 功能设置为输出）和 `-D`（显示 GPIO 设置）都不带参数，因此以下两个命令都有效且等效：

`$ gp -g4 -o -D`

`$ gp -g4 -oD`

最后一点：如果选项以连字符开头，那么如何处理同样以连字符开头的参数呢？作为实验，创建一个名为 `-testfile` 的空测试文件，如下所示：

`$ >-testfile`

现在尝试删除它。

`$ rm -testfile`

`rm: invalid option -- ’t’`

``Try `rm ./-testfile’ to remove the file `-testfile’.``

``Try `rm --help’ for more information.``

这个命令的问题在于，`rm` 命令认为你将选项组合在了一起，以 `-t` 开头。然后命令会报错，表示不支持这样的选项。

为了消除选项与参数之间的这种歧义，`getopt(3)` 库例程会识别字符序列 `--`（两个连字符），表示这是选项的结束。其后所有的命令行参数都将被解释为参数。利用这一规则，我们现在可以轻松删除那个讨厌的文件：

`$ rm -- -testfile`

这些惯例适用于大多数 Linux 命令（忽略 GNU 长选项扩展）。本书软件提供的命令都遵循这些惯例。Unix（以及 Linux）确实有一些打破常规的命令，例如 `dd` 命令，但这些属于例外情况。

最后需要注意的一点是，有些命令会在处理所有选项之后再执行操作。如果这些命令中给出了相互冲突的选项，最右边的选项将决定实际使用哪个（选项从左到右处理）。其他一些命令，比如我们的 `gp` 命令，会在从左到右扫描选项的同时执行操作。这样，在遇到选项时就可以执行多个不同的操作。

## gp 命令

之前安装的实用程序之一是 `gp` 命令。该命令用于显示和控制你的 GPIO 引脚。要获取其用法的帮助信息，请使用 `-h` 选项（帮助）：

`$ gp -h`

`Usage: gp [-g gpio] [-options] [-h]`

`where:`

      `-g gpio     Selects the gpio to operate upon`

      `-i          Configure gpio as Input`

      `-o          Configure gpio as Output`

      `-a {0-5}    Change to Alternate function n`

      `-p {n|u|d}  Change pullup to None, Up or Down`

      `-s n        Set gpio value to 1 or 0 (non-zero=1)`

      `-r          Read gpio bit`

      `-x          Read (like -r) but return value as exit status`

      `-w          Read all 32 gpio bits (-g ignored)`

      `-A          Read alternate function setting for gpio`

      `-b n        Blink gpio value for n times (0=forever)`

      `-m n        Monitor gpio for changes (n seconds)`

      `-D          Display all gpio configuration`

      `-C          Display a chart of GPIO vs Alt functions`

      `-R n        Set gpio pad slew rate limit on (1) or off (0)`

      `-H n        Set gpio hysteresis enabled (1) or disabled (0)`

      `-S n        Set gpio drive strength (0=2 mA .. 7=16 mA)`

      `-h          This info.`

      `All options are executed in sequence.`

`Example:`

      `$ gp -g12 -o -s1 -g13 -ir`

      `Sets gpio 12 (-g12) to Output (-o), level to 1 (-s1),`

      `gpio 13 (-g13) as Input (-i) and reads it’s value (-r).`

`Note: -R/-H/-S affect groups of gpio: 0-27, 28-45, and 46-53.`

不要被选项的数量吓到。许多选项只在特定情况下使用。本文将通过一些短小的示例来介绍这些选项的用法。



## 显示 GPIO 设置

一个非常实用的功能是盘点当前的 GPIO 设置。为此，请使用 `-D`（显示）选项：

`$ gp -D`

`GPIO ALTFUN LEV SLEW HYST DRIVE DESCRIPTION`

`---- ------ --- ---- ---- ----- -----------`

  `0  Input   1    Y    Y   8 mA Input`

  `1  Input   1    Y    Y   8 mA Input`

  `2  Alt0    1    Y    Y   8 mA SDA1`

  `3  Alt0    1    Y    Y   8 mA SCL1`

  `4  Output  0    Y    Y   8 mA Output`

  `5  Input   1    Y    Y   8 mA Input`

  `6  Input   1    Y    Y   8 mA Input`

  `7  Alt0    1    Y    Y   8 mA SPI0_CE1_N`

  `8  Alt0    1    Y    Y   8 mA SPI0_CE0_N`

  `9  Alt0    0    Y    Y   8 mA SPI0_MISO`

`10  Alt0    0    Y    Y   8 mA SPI0_MOSI`

`11  Alt0    0    Y    Y   8 mA SPI0_SCLK`

`12  Input   0    Y    Y   8 mA Input`

`13  Input   0    Y    Y   8 mA Input`

`14  Alt0    1    Y    Y   8 mA TXD0`

`15  Alt0    1    Y    Y   8 mA RXD0`

`16  Input   1    Y    Y   8 mA Input`

`17  Input   0    Y    Y   8 mA Input`

`18  Input   0    Y    Y   8 mA Input`

`19  Input   0    Y    Y   8 mA Input`

`20  Input   0    Y    Y   8 mA Input`

`21  Input   1    Y    Y   8 mA Input`

`22  Input   0    Y    Y   8 mA Input`

`23  Input   0    Y    Y   8 mA Input`

`24  Input   0    Y    Y   8 mA Input`

`25  Input   0    Y    Y   8 mA Input`

`26  Input   1    Y    Y   8 mA Input`

`27  Input   0    Y    Y   8 mA Input`

`28  Alt0    1    Y    Y  16 mA SDA0`

`29  Alt0    1    Y    Y  16 mA SCL0`

`30  Input   0    Y    Y  16 mA Input`

`31  Output  1    Y    Y  16 mA Output`

各列标题含义如下：

GPIO：GPIO 引脚   ALTFUN：输入、输出或备用功能（Alt0–Alt5）   LEV：GPIO 引脚当前电平   SLEW：Y=GPIO 受转换速率限制（否则为 N）   HYST：Y=输入具有迟滞功能（否则为 N）   DRIVE：输出驱动电平（单位 mA，仅输出时有效）   DESCRIPTION：已配置功能的描述

未报告的一项设置是当前的上拉/下拉设置。原因是树莓派硬件不允许读取当前设置（你可以更改它，但无法回读该设置是什么）。如果引脚上未连接任何东西，有时可以推断出该引脚的设置。我们稍后会看到一个示例。

### 将 GPIO 配置为输入

要将 GPIO 引脚更改为输入，请使用 `-g` 选项指定 GPIO 引脚，并提供 `-i` 选项。以下示例将 GPIO 4 引脚设置为输入：

`$ gp -g4 -i`

你可以通过 `-D` 选项显示来验证它是否生效。

### 将 GPIO 配置为输出

类似地，你可以将 GPIO 引脚配置为输出。以下示例将 GPIO 4 更改为输出引脚：

`$ gp -g4 -o`

可以通过一系列选项来更改多个 GPIO 引脚。以下操作将 GPIO 4 设为输出，并将 GPIO 26 设为输出。

`$ gp -g4 -o -g26 -o`

### 将 GPIO 配置为备用功能

`-a` 选项接受 0 到 5 的参数，对应备用功能 0 到 5。例如，要将 GPIO 16 配置为备用功能 5，请使用：

`$ gp -g16 -a5`

请小心操作，因为某些配置可能会引发问题。请参阅下一节。

### 备用功能图表

要记住所有可用的不同备用配置是很困难的。为此，gp 命令支持 `-C`（图表）选项：

`$ gp -C`

`GPIO       ALT0        ALT1       ALT2           ALT3       ALT4     ALT5`

`---- ---------- ----------- ---------- -------------- ---------- --------`

  `0        SDA0         SA5 (reserved)              -          -        -`

  `1        SCL0         SA4 (reserved)              -          -        -`

  `2        SDA1         SA3 (reserved)              -          -        -`

  `3        SCL1         SA2 (reserved)              -          -        -`

  `4      GPCLK0         SA1 (reserved)              -          -  ARM_TDI`

  `5      GPCLK1         SA0 (reserved)              -          -  ARM_TDO`

  `6      GPCLK2    SOE_N/SE (reserved)              -          - ARM_RTCK`

  `7  SPI0_CE1_N SWE_N/SRW_N (reserved)              -          -        -`

  `8  SPI0_CE0_N         SD0 (reserved)              -          -        -`

  `9   SPI0_MISO         SD1 (reserved)              -          -        -`

`10   SPI0_MOSI         SD2 (reserved)              -          -        -`

`11   SPI0_SCLK         SD3 (reserved)              -          -        -`

`12        PWM0         SD4 (reserved)              -          -  ARM_TMS`

`13        PWM1         SD5 (reserved)              -          -  ARM_TCK`

`14        TXD0         SD6 (reserved)              -          -     TXD1`

`15        RXD0         SD7 (reserved)              -          -     RXD1`

`16  (reserved)         SD8 (reserved)           CTS0 SPI1_CE2_N     CTS1`

`17  (reserved)         SD9 (reserved)           RTS0 SPI1_CE1_N     RTS1`

`18     PCM_CLK        SD10 (reserved) BSCSL SDA/MOSI SPI1_CE0_N     PWM0`

`19      PCM_FS        SD11 (reserved) BSCSL SCL/SCLK  SPI1_MISO     PWM1`

`20     PCM_DIN        SD12 (reserved)     BSCSL/MISO  SPI1_MOSI   GPCLK0`

`21    PCM_DOUT        SD13 (reserved)     BSCSL/CE_N  SPI1_SCLK   GPCLK1`

`22  (reserved)        SD14 (reserved)        SD1_CLK   ARM_TRST        -`

`23  (reserved)        SD15 (reserved)        SD1_CMD   ARM_RTCK        -`

`24  (reserved)        SD16 (reserved)       SD1_DAT0    ARM_TDO        -`

`25  (reserved)        SD17 (reserved)       SD1_DAT1    ARM_TCK        -`

`26  (reserved)  (reserved) (reserved)       SD1_DAT2    ARM_TDI        -`

`27  (reserved)  (reserved) (reserved)       SD1_DAT3    ARM_TMS        -`

`28        SDA0         SA5    PCM_CLK          <res>          -        -`

`29        SCL0         SA4     PCM_FS     (reserved)          -        -`

`30  (reserved)         SA3    PCM_DIN           CTS0          -     CTS1`

`31  (reserved)         SA2   PCM_DOUT           RTS0          -     RTS1`

此图表将帮助你选择备用功能和 GPIO 引脚。

### 配置 GPIO 上拉/下拉

输入引脚通常应启用上拉或下拉电阻。否则，未连接的 GPIO 引脚上的电压可能会在高电平和低电平之间“浮动”。这可能会导致不必要的（甚至过大的）电流流动。

`-p`（上拉）选项允许你进行此配置。`-p` 选项接受三个可能的参数之一：

*   `n`（无上拉）
*   `u`（上拉）
*   `d`（下拉）

以下示例将 GPIO 4 配置为输入，并应用了下拉电阻：

`$ gp -g4 -i -pd`

尽管内部 SoC 上拉/下拉电阻在许多情况下都足够，但它可能不适用于所有应用。它是一个弱电阻（大约 50K 欧姆）。

### 设置 GPIO 输出

可以使用 gp 命令设置 GPIO 的输出电平。以下将 GPIO 4 设置为低电平（0）：

`$ gp -g4 -s0`

在此示例中，假定 GPIO 4 先前已配置为输出。

请注意，如果 GPIO 未配置为输出，该值仍然可以设置。只是它不会出现在 GPIO 引脚上。

### 读取 GPIO 输入

gp 命令可以读取 GPIO 输入。以下示例将 GPIO 4 配置为输入，配置下拉电阻，并读取出现在引脚上的输入：

`$ gp -g4 -pd -ir`

`GPIO 4 = 0 (-r)`

在此示例中（在我的树莓派上），GPIO 4 未连接。因为它被配置为输入并带有下拉电阻，所以读取到的输入为低电平（0）。如果我们对这个未连接的 GPIO 使用上拉电阻，我们应该能够读取到引脚上的高电平（1）：

`$ gp -g4 -pu -ir`

`GPIO 4 = 1 (-r)`

这在输出中得到了确认。但是，如果 GPIO 引脚连接到了某个设备，那么该设备将决定引脚的读取结果。



### 将 GPIO 值返回给 Shell

如果你正在编写一个 shell 脚本来读取 GPIO 值并根据结果执行操作，`-r` 选项的输出并不方便，因为它需要解析输出文本。`-x` 选项与 `-r` 选项相同，区别在于它还会将结果以 0 或 1 的形式返回到 gp 命令的退出码中。请注意此处 shell 变量 `$?` 的结果：

`$ gp -g4 -pu -ix`

`GPIO 4 = 1 (-r)`

`$ echo $?`

`1`

`$ gp -g4 -pd -ix`

`GPIO 4 = 0 (-r)`

`$ echo $?`

`0`

`$`

为了区分成功读取 GPIO 和命令失败，当命令失败时，会返回 2 或更高的退出码，如下所示：

`$ gp -badddd`

`No gpio specified with -g (-b adddd)`

`$ echo $?`

`2`

`$`

### 读取 32 个 GPIO

如果你需要一次性读取所有 32 个 GPIO 引脚，请使用 `-w` 选项（无需 `-g` 选项）：

`$ gp -w`

`GPIO: 0xB421C1EF (-w)`

`$`

所有 GPIO 引脚 0 到 31 的结果以十六进制数返回。GPIO 0 是该值的最低有效位，GPIO 31 是最高有效位。

### 读取 GPIO 复用功能

虽然你可以使用 `-D` 选项显示所有 GPIO 引脚，但你可能只想查看一个引脚的复用功能（例如在 shell 脚本中）：

`$ gp -g16 -A`

`GPIO 16 : Alt5 (2)`

`$`

此输出告诉我们 GPIO 16 被配置为复用功能 5。括号中的值是用于配置 GPIO 的实际值（复用功能 5 的整数值为 2）。

### 闪烁输出 GPIO

有时在接线时，我们不确定连接是否正确。`-b` 选项允许我们“闪烁”一个 GPIO 引脚（高低电平）。当 GPIO 引脚上连接了 LED 时，这非常有用，如图 5-1 所示。电阻值经过计算，允许最大 10 mA 电流，适用于近似电压 V[F] = 2V 的 LED。

![A978-1-4842-1739-9_5_Fig1_HTML.gif](img/A978-1-4842-1739-9_5_Fig1_HTML.gif)

图 5-1.

GPIO 驱动的 LED

`-b` 选项假定 GPIO 已被配置为输出。该选项接受一个参数，表示闪烁的秒数。指定零将使其永远闪烁，直到你按 Control-C 退出。以下示例将 GPIO 4 配置为输出并使其永远闪烁：

`$ gp -g4 -o -b0`

`GPIO 4 = 1 (-b)`

`GPIO 4 = 0 (-b)`

`...`

按 Control-C 退出 gp 命令。

### 监控 GPIO 输入

使用带有 `-m` 选项的 gp 命令，可以在一段时间内监控输入。`-m` 选项接受一个参数，表示秒数。指定零表示“永远”。

图 5-2 展示了一个连接到 GPIO 输入引脚的按钮示例。

![A978-1-4842-1739-9_5_Fig2_HTML.gif](img/A978-1-4842-1739-9_5_Fig2_HTML.gif)

图 5-2.

连接到 GPIO 输入的按钮

此示例将 GPIO 4 配置为输入，配置上拉电阻，并永远监控输入：

`$ gp -g4 -i -pu -m0`

`Monitoring..`

`000000 GPIO 4 = 1`

`000001 GPIO 4 = 0`

`000002 GPIO 4 = 1`

`000003 GPIO 4 = 0`

`000004 GPIO 4 = 1`

`000005 GPIO 4 = 0`

`...`

`000026 GPIO 4 = 1`

`000027 GPIO 4 = 0`

`000028 GPIO 4 = 1`

`000029 GPIO 4 = 0`

`000030 GPIO 4 = 1`

`^C`

`$`

这里我们看到了按钮的结果，它将由配置的上拉电阻拉高的 GPIO 4 输入接地。由于触点抖动，GPIO 输入读取到了多个 1 和 0。

### 配置 GPIO 压摆率

SoC 提供的 GPIO 引脚可以配置为限制压摆率（作为输出）。此功能默认启用。此配置会影响以下 GPIO 引脚组：

*   GPIO 0 到 27
*   GPIO 28 到 45
*   GPIO 46 到 53

gp 命令不支持 31 以上的 GPIO，因为这些引脚由系统使用，不应更改。请谨慎使用此选项。

限制压摆率是什么意思？一个简单的解释是，限制压摆率的输出在从低电平过渡到高电平（或反之）时会变慢。其好处之一是减少无线电干扰。

使用 `-g` 选项选择所需组内的任意 GPIO 编号。以下示例禁用了第一组的压摆率限制（可使用 `-D` 选项验证）：

`$ gp -g2 -R0`

`$ gp -D`

`GPIO ALTFUN LEV SLEW HYST DRIVE DESCRIPTION`

`---- ------ --- ---- ---- ----- -----------`

  `0  Input   1    N    Y   8 mA Input`

  `1  Input   1    N    Y   8 mA Input`

  `2  Alt0    1    N    Y   8 mA SDA1`

  `3  Alt0    1    N    Y   8 mA SCL1`

  `4  Input   1    N    Y   8 mA Input`

  `5  Input   1    N    Y   8 mA Input`

  `6  Input   1    N    Y   8 mA Input`

`...`

请注意 SLEW 列中，GPIO 编号 0 到 27 的所有 Y 都变为了 N。要再次启用压摆率限制，请使用 `-R1`：

`$ gp -g2 -R1`

### 配置 GPIO 迟滞

与压摆控制类似，GPIO 引脚的迟滞可以分组更改。迟滞配置影响输入 GPIO 引脚（默认启用）。以下禁用了第一组 GPIO 的迟滞：

`$ gp -g2 -H0 -D`

`GPIO ALTFUN LEV SLEW HYST DRIVE DESCRIPTION`

`---- ------ --- ---- ---- ----- -----------`

  `0  Input   1    Y    N   8 mA Input`

  `1  Input   1    Y    N   8 mA Input`

  `2  Alt0    1    Y    N   8 mA SDA1`

  `3  Alt0    1    Y    N   8 mA SCL1`

  `4  Input   1    Y    N   8 mA Input`

  `5  Input   1    Y    N   8 mA Input`

  `6  Input   1    Y    N   8 mA Input`

`...`

`24  Input   0    Y    N   8 mA Input`

`25  Input   0    Y    N   8 mA Input`

`26  Input   1    Y    N   8 mA Input`

`27  Input   0    Y    N   8 mA Input`

`28  Alt0    1    Y    Y  16 mA SDA0`

`29  Alt0    1    Y    Y  16 mA SCL0`

`30  Input   0    Y    Y  16 mA Input`

`31  Output  1    Y    Y  16 mA Output`

要再次启用迟滞，请使用 `-H1`：

`$ gp -g2 -H1`

什么是迟滞？没有迟滞时，当输入信号电压超过某个阈值（例如 3.3V 的 50%，即 1.65V）时，它会被视为 1 或 0。当信号从 0V 明确地移动到 3.3V 时，如果移动迅速，则过渡是干净的。但如果信号从 0V 缓慢上升并在一段时间内保持在 1.65V 附近，数字系统可能会将瞬时值解释为一串 0 或 1，直到信号显著上升到 1.65V 以上。这是因为在此电平下电压水平是模糊的。这对于试图理解输入的软件来说是一场噩梦。

添加迟滞有助于解决这个问题，它允许缓慢上升的信号被读取为 0，直到它超过一个高阈值，例如 70%（2.31V）。当信号最终超过该点时，数字输入系统将跳变到 1 状态并保持在那里。即使信号稍微回退到 2.0V 一段时间，系统也会坚持将其读取为 1。在跳变到 1 状态后，信号必须下降到 30% 电平（例如）以下才能被读取为 0。下降到该较低阈值以下会导致数字输入电路跳变到 0 状态。有关此主题的更多信息，请查阅施密特触发器 [1]。



### 配置 GPIO 驱动级别

默认情况下，树莓派 GPIO 引脚配置为 8 mA 驱动输出（与压摆率和迟滞属于同一组）。最小驱动由 `-S0`（2 mA）指定，最大驱动为 `-S7`（16 mA）。以下示例将第一组的驱动降低至 4 mA：

`$ gp -g0 -S1 -D`

`GPIO ALTFUN LEV SLEW HYST DRIVE DESCRIPTION`

`---- ------ --- ---- ---- ----- -----------`

  `0  Input   1    Y    Y   4 mA Input`

  `1  Input   1    Y    Y   4 mA Input`

  `2  Alt0    1    Y    Y   4 mA SDA1`

  `3  Alt0    1    Y    Y   4 mA SCL1`

  `4  Input   1    Y    Y   4 mA Input`

  `5  Input   1    Y    Y   4 mA Input`

  `6  Input   1    Y    Y   4 mA Input`

`...`

`25  Input   0    Y    Y   4 mA Input`

`26  Input   1    Y    Y   4 mA Input`

`27  Input   0    Y    Y   4 mA Input`

`28  Alt0    1    Y    Y  16 mA SDA0`

`29  Alt0    1    Y    Y  16 mA SCL0`

`30  Input   0    Y    Y  16 mA Input`

`31  Output  1    Y    Y  16 mA Output`

要将第一组恢复为 8 mA 默认值，请使用：

`$ gp -g0 -S3`

这是另一个需要谨慎使用的选项。树莓派提供的 3.3V 电源剩余容量有限。在树莓派 B+ 和 Pi 2 之前的型号中，该容量约为 50 mA。目前尚不确定 B+ 或 Pi 2 是否比其前代产品拥有更大的电流预算。

## 总结

在本章中，你已看到 gp 命令在其所有用例中的应用。该命令在尝试各种操作时能为你节省宝贵时间。闪烁和监视功能在故障排除中非常有用。此外，gp 命令还提供了一种从 shell 脚本管理 GPIO 的便捷方式。

如果你阅读了关于命令行选项约定的章节，你还学会了如何缩写选项序列以及（在必要时）指示选项的结束位置。这不仅有助于你使用新安装的命令，也能普遍适用于 Linux（Unix）命令。

