# 6. 通用时钟

树莓派有两个可供最终用户使用的硬件时钟（其余时钟被保留或由系统使用）。其中一个用户可访问的时钟用于脉冲宽度调制（PWM），这是第 7 章的主题。另一个在博通术语中称为 `GPCLK0`。

为了辅助我们的探索，本书附带的软件中提供了 `piclk` 命令。这使我们无需编写程序即可进行实验，并为你保留了一个可用的工具。

## piclk 命令

如果你安装了本书提供的软件，`piclk` 命令应立即可用，如下所示：

```
$ piclk -h
Usage: piclk [-g gpio] [-i divi] [-f divf] [-m mash] [-e {1:0}]
             [-s src] [-q] [-z] [-D] [-v] [-h]
where:
      -g gpio     clock chosen by gpio # (default 4)
      -i divi     idiv divisor value (5)
      -f divf     fdiv divisor value (0)
      -m mash     Mash value 0-3 (0)
      -e enable   Enable/disable on gpio (1)
      -s src      Select clock source (6)
      -q          Don't start the clock (used with -D)
      -z          Stop the clock peripheral
      -b          Blink on/off in .5 second intervals
      -D          Display clock settings
      -v          Verbose
      -h          This info.
Notes:
      * Clock drives gpio 4, when enabled (-e1).
      * Defaults to 100 MHz (-i5 -f0 -m0 -e1)
      * Enabled on gpio pin by default (-e1)
      * Most other options ignored when -z is used.
      * GPCLK0 on gpio 4 needs Alt0 (use -e1)
      * PWM0 on gpio 12 or 13 needs Alt0 (use -e1)
      * PWM1 on gpio 18 or 19 needs Alt5 (use -e1)
      * GPCLK0 output is a clock (C), vs PWM output (P)
      * Max operating frequency on gpio pin is approx 125 MHz
        at about 1.2V in amplitude, with no load.
      * For -s, src must be one of:
            0 - Grounded (no clock)
            1 - Oscillator (19.2 MHz)
            4 - PLLA (audio ∼393.216 MHz)
            5 - PLLC (1000 MHz, affected by overclocking)
            6 - PLLD (500 Mhz, default)
            7 - HDMI Aux (216 MHz?)
      See also the pipwm command.
```

从该显示信息可以看出，有许多选项可用。其中许多选项都有默认值，这些默认值已在括号中显示。

## 显示时钟设置

我最喜欢的选项之一是使用 `-D` 选项来显示这两个用户可访问时钟的当前状态：

```
$ piclk -D
CLOCK  GPIO ALTFUN ON DIVI DIVF MASH ENAB SRC
-----  ---- ------ -- ---- ---- ---- ---- ---
GPCLK0   4  Alt0    C    5    0    0   Y  PLLD
PWMCLK  12  Input   -    0    0    1   N  Gnd
PWMCLK  13  Input   -    0    0    1   N  Gnd
PWMCLK  18  Input   -    0    0    1   N  Gnd
PWMCLK  19  Input   -    0    0    1   N  Gnd
```

不过，这个显示需要稍作解释。在 `CLOCK` 列中显示了两个名称：

`GPCLK0`：通用时钟 0 `PWMCLK`：PWM 时钟

如前所述，还有其他时钟，但它们被系统保留或使用。名为 `PWMCLK` 的时钟是 PWM 外设所使用的时钟，将在第 7 章中详细探讨。它在显示中出现了四次，因为它与四个不同 `GPIO` 输出引脚上的 PWM 操作相关。但请记住，PWM 外设只使用一个时钟。

剩下的时钟 `GPCLK0` 是本章的主题。这两个时钟都可以通过指定“`GPIO`”引脚，使用 `piclk` 命令进行配置：

4：选择 `GPCLK0` 12：选择 `PWMCLK`（用于 PWM0） 14：选择 `PWMCLK`（用于 PWM1） 18：选择 `PWMCLK`（用于 PWM0） 19：选择 `PWMCLK`（用于 PWM1）

查看 `gp -C` 输出的图表，我们可以看到访问 PWM0 和 PWM1 的不同组合。我们还注意到，`GPCLK0` 仅出现在 `GPIO 4` 上（我们可以访问）：

```
$ gp -C
GPIO       ALT0        ALT1       ALT2           ALT3       ALT4      ALT5
---- ---------- ----------- ---------- -------------- ---------- --------
0        SDA0         SA5 (reserved)              -          -        -
1        SCL0         SA4 (reserved)              -          -        -
2        SDA1         SA3 (reserved)              -          -        -
3        SCL1         SA2 (reserved)              -          -        -
4      GPCLK0         SA1 (reserved)              -          -  ARM_TDI
5      GPCLK1         SA0 (reserved)              -          -  ARM_TDO
6      GPCLK2    SOE_N/SE (reserved)              -          - ARM_RTCK
7  SPI0_CE1_N SWE_N/SRW_N (reserved)              -          -        -
8  SPI0_CE0_N         SD0 (reserved)              -          -        -
9   SPI0_MISO         SD1 (reserved)              -          -        -
10   SPI0_MOSI         SD2 (reserved)              -          -        -
11   SPI0_SCLK         SD3 (reserved)              -          -        -
12        PWM0         SD4 (reserved)              -          -  ARM_TMS
13        PWM1         SD5 (reserved)              -          -  ARM_TCK
14        TXD0         SD6 (reserved)              -          -     TXD1
```


`15        RXD0          SD7 (reserved)              -          -      RXD1`

`16  (reserved)          SD8 (reserved)           CTS0 SPI1_CE2_N     CTS1`

`17  (reserved)          SD9 (reserved)           RTS0 SPI1_CE1_N     RTS1`

`18`     `PCM_CLK        SD10 (reserved) BSCSL SDA/MOSI SPI1_CE0_N`     `PWM0`

`19`      `PCM_FS        SD11 (reserved) BSCSL SCL/SCLK  SPI1_MISO`     `PWM1`

`20     PCM_DIN        SD12 (reserved)      BSCSL/MISO  SPI1_MOSI   GPCLK0`

`21    PCM_DOUT        SD13 (reserved)      BSCSL/CE_N  SPI1_SCLK   GPCLK1`

`22  (reserved)        SD14 (reserved)        SD1_CLK   ARM_TRST        -`

`23  (reserved)        SD15 (reserved)        SD1_CMD   ARM_RTCK        -`

`24  (reserved)        SD16 (reserved)       SD1_DAT0    ARM_TDO        -`

`25  (reserved)        SD17 (reserved)       SD1_DAT1    ARM_TCK        -`

`26  (reserved)  (reserved) (reserved)       SD1_DAT2    ARM_TDI        -`

`27  (reserved)  (reserved) (reserved)       SD1_DAT3    ARM_TMS        -`

`28        SDA0          SA5    PCM_CLK          <res>          -        -`

`29        SCL0          SA4     PCM_FS      (reserved)          -        -`

`30  (reserved)          SA3    PCM_DIN           CTS0          -     CTS1`

`31  (reserved)          SA2   PCM_DOUT           RTS0          -     RTS1`

在我们专注于 `GPCLK0` 之前，请注意 `PWMCLK` 在这些 `GPIO` 引脚上并不可见。`PWMCLK` 输入到 `PWM` 外设，在那里 `PWM0` 或 `PWM1` 变得可用。所有这些将在第 7 章中揭示。

然而，`GPCLK0` 可以在 `GPIO 4` 上直接可用，只要其备用功能设置为 `ALT0`。当前选择的备用功能显示在显示的 `ALTFUN` 列中。`ON` 列中的 `C` 仅表示时钟正在驱动 `GPIO`（否则会显示连字符）。如果 `PWMCLK` 正在驱动 `PWM` 外设，则会显示 `P`。

其余显示列的含义如下（将在后面解释）：

*   `DIVI`：整数时钟分频值
*   `DIVF`：小数时钟分频值
*   `MASH`：Mash 设置
*   `ENAB`：启用（`Y`）或未启用（`N`）
*   `SRC`：时钟源

## 时钟源

每个时钟都需要一个振荡源来产生其输出。树莓派中可用的源包括以下内容：

*   0：接地（无时钟）
*   1：振荡器（19.2 MHz）
*   4：PLLA（音频 ~393.216 MHz）
*   5：PLLC（1000 MHz，受超频影响）
*   6：PLLD（500 MHz，默认）
*   7：HDMI 辅助（216 MHz？）

此处未列出的其他源要么没有用处，要么没有文档记录。

第一个源被列为接地（源 0）。接地源不是振荡器，因此它会导致时钟停止，无时钟输出。列出的其他时钟以各种频率运行。对于你的实验来说，最有用的将是时钟源 1（19.2 MHz），因为它可以被分频到足够低的频率，以便被 `pispy` 捕获。最后，源 4 允许我们执行一个射频（RF）实验。

## 时钟 DIVI

`DIVI` 值是一个整数分频器，由源信号上的时钟使用。让我们在 `GPIO 4` 上生成一个 `F = 100 KHz` 的信号。我们暂时将 `DIVF` 和 `MASH` 设置为零。我们将使用源 1（19.2 MHz），因此需要计算分频器：

```
DIVI = clock_src / F

= 19,200,000 / 100,000

= 192
```

现在让我们设置时钟 `GPICLK0` 来实现这一点：

```
$ piclk -g4 -i192 -f0 -m0 -e1 -s1 -vD

Clock started..

and driving gpio 4.

CLOCK  GPIO ALTFUN ON DIVI DIVF MASH ENAB SRC

-----  ---- ------ -- ---- ---- ---- ---- ---

GPCLK0   4  Alt0    C  192    0    0   Y  Oscillator

PWMCLK  12  Input   -    0    0    1   N  Gnd

PWMCLK  13  Input   -    0    0    1   N  Gnd

PWMCLK  18  Input   -    0    0    1   N  Gnd

PWMCLK  19  Input   -    0    0    1   N  Gnd
```

`-g4` 选择 `GPIO4` 上的时钟。分频器由选项 `-i192` 设置，`-f0` 和 `-m0` 选项将小数分频器和 mash 设置为零。`-e1` 启用时钟，`-s1` 将此时钟的源设置为 1（19.2 MHz）。最后的选项是详细输出（`-v`）和显示（`-D`）。详细选项告诉我们时钟已启动，并且它将出现在“gpio 4”上。显示选项向我们显示源是“Oscillator”，整数分频器是 192。现在让我们使用 `pispy` 检查 `GPIO 4`。

一次捕获块捕获大约 1.3 毫秒的时间。100 kHz 信号的周期约为 10 μs。因此，我们可以按如下方式进行简单捕获：

```
$ pispy -b1
```

图 6-1 显示了捕获结果（为了改善打印友好性，我使用了黑白颜色）。如图 6-1 所示，在 100 μs 的时间范围内大约显示了十个周期。

![A978-1-4842-1739-9_6_Fig1_HTML.jpg](img/A978-1-4842-1739-9_6_Fig1_HTML.jpg)

图 6-1.

GPIO 4 上的 100 KHz 时钟

从这个简单的实验中，我们看到 `DIVI` 值用于将时钟源除以给定的计数值。该计数值的范围是 1 到 4,095。当计数值为零时，时钟被禁用。此外，当使用 mash 时，存在更高的最小 `DIVI` 值。

注意

第 9 章 详细介绍了 `pispy`。GtkWave 查看器应自动打开。在左上角标题为 SST 的窗口中，单击 Top 以将其高亮显示。这将导致可用的信号迹线出现在下方的子窗口中。单击 `gpio 4`（对于此示例）并用鼠标将其拖到 Signals 子窗口中以显示其迹线。最后，单击带有方框的放大镜图标（![A978-1-4842-1739-9_6_Fig6a_HTML.jpg](img/A978-1-4842-1739-9_6_Fig6a_HTML.jpg)）以缩放到信号的显示范围进行查看。

## MASH 和 DIVF

时钟的 `DIVI` 是一个整数值，用于确定输出频率（或时钟周期）。但是，当所需的 `DIVI` 值不是精确整数时，如何生成中间频率呢？博通的解决方案是应用一个 mash 值，允许时钟在两个略有不同的频率之间交替。这提供了基于平均值的中间频率的假象。

当 mash 值为零时，仅使用 `DIVI` 分频器来产生精确的输出频率。但是，当您将时钟配置为 mash 值在 1 到 3 之间时，可以获得一些平均频率，总结在表 6-1 中。

表 6-1.

平均输出频率

| MASH | 最小 DIVI | 最小频率 | 平均频率 | 最大频率 |
| --- | --- | --- | --- | --- |
| 0 | 1 | Source/DIVI | Source/DIVI | Source/DIVI |
| 1 | 2 | Source/(DIVI + 1) | Source/(DIVI + DIVF/1,024) | Source/DIVI |
| 2 | 3 | Source/(DIVI + 2) | Source/(DIVI – 1) |

| 3 | 4 | Source/(DIVI + 4) | Source/(DIVI – 3) |

如果我们选择最低频率的时钟源（19.2 MHz），那么表 6-2 显示了当 `DIVI` = 42 时 `MASH` 值的关系。

表 6-2.

当 `DIVI` = 42 时的 Mash 值

| MASH | DIVI | 最小频率 | 平均频率 | 最大频率 |
| --- | --- | --- | --- | --- |
| 0 | 42 | 457.143 kHz | 457.143 kHz | 457.143 kHz |
| 1 | 446.512 kHz | 417.482 至 457.143 kHz (`DIVF` = 4,095 至 0) | 457.143 kHz |
| 2 | 436.364 kHz | 468.293 kHz |
| 3 | 417.391 kHz | 492.308 kHz |

## 确定 DIVI 和 DIVF

知道必须为给定的目标频率选择 `DIVI` 和 `DIVF` 的值后，计算它们的步骤是什么？为了说明这一点，让我们以生成一个 455 kHz 测试信号注入到古董 AM 收音机中频（IF）级为例。[1] 我们如何选择 `DIVI` 和 `DIVF` 以获得最佳频率匹配？

步骤总结如下：
1.  通过将源频率除以所需频率来计算 `DIVI`。
2.  如果步骤 1 中的数字是精确整数，则使用 `Mash` = 0（不适用 `DIVF`）并停止。
3.  否则，继续将 `DIVI` 向下舍入到最接近的整数；即，将 `DIVI` 设置为 `floor(DIVI)`。
4.  基于源、频率和 `DIVI` 计算 `DIVF`（如下）。

我们的源将使用 19.200 MHz 的时钟频率。通过将源频率（19.2 MHz）除以目标频率来计算试验 `DIVI`：

`DIVI` = 19,200,000 / 455,000
`= 42.198` (步骤 1)
`= 42` (步骤 2)

因为步骤 1 中的 `DIVI` 值是分数值，我们将不得不通过使用 `MASH` 和 `DIVF` 值来近似目标频率。从之前的图表中，我们知道平均频率由下式给出：

频率 = `Source`/(`DIVI` + `DIVF`/1,024)

使用代数求解 `DIVF`，我们得到公式：

`DIVF` = 1024 × (`Source`/Frequency – `DIVI`)

现在我们可以计算 `DIVF`：

`DIVF` = 1,024 × (`Source`/Frequency – `DIVI`)
`1024 × (19,200,000/455,000 – 42)`
`= 202.5`
`= 202` (作为整数)

将此 `DIVF` 代入平均频率方程，我们可以检查我们的计算：

频率 = `Source` / (`DIVI` + `DIVF`/1,024)
`= 19,200,000 / (42 + 202/1,024)`
`= 455.006 kHz`

因为 455 kHz 的目标频率在 `MASH` = 1 的频率范围（446.512 kHz–457.143 kHz）内，这将是最佳近似值。当 `MASH` 为零（无 `MASH`）时，您会得到精确频率。否则，较低的 `MASH` 值提供最佳近似值。

## 拍频振荡器

如果你有一台便携式短波收音机，你可能知道它无法接收等幅波（CW，也称为摩尔斯电码）或单边带信号。你或许能在刻度盘上感知到它们的存在，但接收效果很差（单边带信号听起来像鸭叫）。这是因为大多数消费级收音机缺少必要的拍频振荡器（BFO）或单边带解调功能。

所有现代收音机都会将接收到的频率下变频至中频（IF），以便对信号进行更具选择性的放大。一种常见的中频是 455 kHz（就像我们之前的实验那样）。根据收音机的设计，它也可能使用不同的中频，例如 10.7 MHz。还有其他一些频率也在使用，但 455 kHz 和 10.7 MHz 可能是最常见的。

等幅波传输是最简单的通信形式。它只需要发射机提供一个单一频率的正弦波。这使得它非常节省频谱。信息通过用点（短时发射）和划（长时发射）来控制发射机的开启和关闭来进行编码。

在接收端，你可以使用调幅（AM）接收机，但有一个问题。接收等幅波信号就像接收调幅载波一样。当接收等幅波且发射机关闭时（在点和划之间），接收机会注意到信号缺失并提高增益。接收机试图补偿可能衰减或增强的无线电接收。这就是为什么你在点和划之间会听到更多噪音。但为什么没有“音调”呢？

要在调幅接收机中实际听到音调，你需要另一个信号与之混合。这就是拍频振荡器的用武之地。当两个信号在非线性电路中混合时，会产生额外的信号。如果最低频率是 `F1`，较高频率是 `F2`，那么从原始的两个输入中会得到额外的副产品。最强的四个信号如下：
*   `F2` – `F1` 频率
*   `F1` 频率
*   `F2` 频率
*   `F1` + `F2` 频率

其他强度递减的产物也存在，但最有趣的副产品是 L–R 信号。让我们代入一些数字。

假设你的拍频振荡器（树莓派）精确产生 455 kHz 的频率，并且该信号以某种方式泄漏到你的调幅解调级。再假设你已经调谐了等幅波信号，使其在你的接收机中被下变频到大约 452 kHz。用 `F2` 减去 `F1` 得到 3,000 Hz（3 kHz）的差值。这是一个音频频率，你的音频放大器可以放大它并通过扬声器输出。其他分量，如 `F1`、`F2` 和 `F1+F2`，则被丢弃（这些频率太高，音频放大器无法放大）。

图 6-2 是一台老式 AIMOR TR-105 野战收音机的照片，是我多年前从一个业余无线电跳蚤市场买来的。你甚至可以看到顶部积攒的灰尘（真是惭愧）。我在这里做的是调谐到一个有等幅波活动的短波波段。听一听点和划的脉冲声。

![A978-1-4842-1739-9_6_Fig2_HTML.jpg](img/A978-1-4842-1739-9_6_Fig2_HTML.jpg)

图 6-2.

使用树莓派作为拍频振荡器的便携式野战收音机

使用树莓派，我用了以下 `piclk` 命令来启动 455 kHz 的拍频振荡器频率：

```
$ piclk -g4 -i42 -m0 -e1 -s1
```

你可能想先添加 `-b` 选项（闪烁），直到你在收音机上找到它。如果你没有听到以半秒为间隔开启和关闭的信号，那么你的收音机可能使用了不同的中频（可以尝试 10.7 MHz 作为第二个猜测）。在这个实验中你会遇到的一个问题是，你的收音机也会接收到来自树莓派运行的干扰，所以请通过实验找到最佳接收效果。

在图 6-2 中，在我的接收机扬声器端上方，你可以看到我在天线周围加了一些松散的电线。这样做是为了改善拍频振荡器信号向接收机的“注入”。电线的另一端插入了 `GPIO` 4。然而，电线保持较短，以避免损坏 `GPIO` 端口。如果可能的话，尽量避免这样做（它可能会在你附近造成更大的干扰）。

一旦你证明能在接收机的音频中听到拍频振荡器的效果，你就可以调谐接收一些等幅波信号了（或许可以练习你的摩尔斯电码接收技能）。要接收单边带信号，你需要做更多的调整。有上边带和下边带，要求你的拍频振荡器频率要么高于载波，要么低于载波。稍加练习，你就能把鸭叫变成人声。

## 音频覆盖范围

尽管时钟具有很大的工作频率范围，但它并未覆盖音频频谱的低端。使用最低频率时钟 19.200 MHz 和最大 `DIVI` = 4,095，你得到的最低频率是 4,689 Hz（当 `MASH` = 0 时）。考虑到吉他上低音 E[2] 弦的频率是 82.41 Hz，你可以看到大部分音频频谱是无法达到的。[2]

4.689 kHz 的频率可以通过小型耳机或放大器听到。可以通过将一个 4.7 k 到 5.6 k 欧姆的电阻与 `GPIO` 4 和一个耳机串联来进行快速测试（使用鳄鱼夹连接到一副耳机中的其中一个耳机；见图 6-3）。不要使用阻值更低的电阻，这可能会损坏你的 `GPIO` 端口（由于电流和反向电磁频率）。使用 `piclk` 命令，你将能够听到 4.689 kHz 信号的开和关：

![A978-1-4842-1739-9_6_Fig3_HTML.jpg](img/A978-1-4842-1739-9_6_Fig3_HTML.jpg)

图 6-3.

立体声耳机插孔上的鳄鱼夹

```
$ piclk -g4 -i4095 -m0 -s1 -b
```

这个命令（带有 `-b` 选项）将使 `GPIO` 4 的时钟输出以半秒为间隔“闪烁”开启和关闭。声音会很微弱，除非使用放大器。使用放大器时，请务必在开始前将音量调低。

如果你需要覆盖完整的音频频谱，你可以添加由 `GPIO` 4 驱动的 `CMOS` 分频器进行 256 分频。这将使你的最低频率降至 18.3 Hz。

## 最大 GPIO 输出频率

博通公司的文档指出：“通用时钟在 1.2 V 下的最大工作频率约为 125 MHz，但如果 `GPIO` 引脚负载过重或存在容性负载，该频率将会降低。”树莓派的 `GPIO` 驱动器根本无法胜任驱动更高频率信号的任务，即使内部时钟源能够做到。

## RF 生成

`pifm`[3] 项目利用了 `GPCLK0` 能够在 FM 广播频段内生成射频信号这一特性。不过，在尝试此实验之前，您应该意识到，未经许可发射任何无线电信号都是非法的。


虽然市面上有许多可以购买到的设备，它们能向 FM 收音机发射低功率信号，但这些设备都经过了测试和许可程序。全球各地对无线电发射的法规执行情况各不相同，但后果可能包括没收计算机和无线电设备，以及终身禁止获得无线电执照。请记住，遵守法律是您的责任。

言归正传，如果您选择接受风险，以下是您应该了解的其他事项。

*   从`GPIO 4`输出的信号是方波。这意味着也会辐射出许多射频谐波。如果`GPIO 4`上有 100 MHz 的信号，那么也会存在 200 MHz 以及更高倍频的信号，只是幅度会有所降低。这些信号可能会对关键的无线电服务造成严重干扰。

*   切勿将导线连接到您的`GPIO`引脚上作为天线。在非法发射信号时，增加传输范围是一个坏主意。

*   不连接天线导线的其他原因包括：它可能会损坏您的`GPIO`输出驱动器（由于驻波等原因）。

*   最重要的是，不要将`GPIO`导线连接到室外！天线容易受到雷暴和其他来源的静电影响。如果您这样做，您的 Pi 肯定会遭受损坏。如果没有充分的规划，您也更容易遭受雷击。

如果您遵循一些常识并采取预防措施，您可以相对安全地进行此实验。

如果您有立体声音响或 FM 接收器，您可以做的是改善其接收天线。我从我的 FM 接收器引出一根导线，靠近 Pi。这样，从`GPIO 4`出来的信号不会比 Pi 本身可能辐射的任何其他信号更强，但接收器会看到增强的信号电平。

使用时钟源 6（500 Mhz），我们可以生成一个可以在 FM 收音机上听到的 100 MHz 信号。使用`piclk`命令，我们选择`GPIO 4`（`-g4`），`DIVI` = 5（`-i5`），`mash` = 0（`-m0`）；在`GPIO`输出上启用时钟（`-e1`）；选择时钟源 6（`-s6`），并闪烁开关（`-b`）。为了能够看到和听到时钟信号的开关状态，我在以下会话中还添加了详细输出选项（`-v`）：

```
$ piclk -g4 -i5 -m0 -e1 -s6 -b -v
Clock started..
and driving gpio 4.
Press ^C to quit..
Clock off (stopped: -g 4)
Clock on (running: -g 4)
Clock off (stopped: -g 4)
Clock on (running: -g 4)
Clock off (stopped: -g 4)
Clock on (running: -g 4)
Clock off (stopped: -g 4)
^C
Quitting..
Clock on (running: -g 4)
Clock off (stopped: -g 4)
```

当此命令运行时，打开您的立体声音响或收音机，并将频率调谐到刻度盘上的 100 MHz 点。根据您接收器的精度，您可能需要向上或向下调谐以“找到信号”。您应该会听到它以半秒为间隔从安静变为嘈杂。按 Control-C 终止命令。

FM 接收器在接收到信号时应会变得安静。接收器的噪音是由于没有信号。如果您在 100 Mhz 上有一个强电台，那么请尝试不同的频率。使用本章中的步骤计算新的`DIVI`（以及可选的`DIVF`）值。为了好玩，可以尝试不同的`mash`和`DIVF`值。某些组合可以在接收器上产生有趣的声音。

## 总结

在本章中，我们探讨了 Raspberry Pi 提供的通用时钟（`GP0CLK`）。我们探索并使用了本书的`piclk`命令来试验时钟。最重要的是，您学习了选择`DIVI`和`DIVF`参数的步骤，以便您可以计算自己的目标频率。我们还探讨了将时钟用作 BFO，让您初步了解了一些无线电理论。最后，您看到了可以在您的 FM 立体声接收器上生成和接收射频频率。所有这些都展示了 Raspberry Pi 的灵活性。
