# 7. 脉冲宽度调制

Raspberry Pi 为最终用户提供了两个脉冲宽度调制（PWM）外设。PWM 外设异常复杂，但这种复杂性很大程度上源于其灵活性。

为了试验 PWM 外设，本书附带的软件中提供了 `pipwm` 命令。这使我们免于编写程序，并为您提供了一个通用工具。

## `pipwm` 命令

如果您安装了本书提供的软件，`pipwm` 命令应该可以立即使用，如下所示：

```
$ pipwm -h

Usage: pipwm [-options]

where:
      -A { a | p }  Use PWM algorithm or MS (MS is default)
      -i divi       Clock integer divisor (190)
      -f divf       Clock fractional divisor (0)
      -m mash       Clock mash config (0)
      -s src        Clock source (1)
      -g gpio       PWM gpio pin (12)
      -b            Serial data mode (default PWM mode)
      -c            Configure and start PWM peripheral
      -t secs       Run PWM for secs
      -M m          m value for PWM ratio (50)
      -S s          s value for PWM ratio (100)
      -I            Invert the PWM signal (not)
      -F            Use FIFO vs Data (D)
      -R            Repeat when FIFO empty (not)
      -Z { 0 | 1 }  Initial state of PWM (0)
      -D            Display PWM status
      -v            Verbose
      -z            Stop the PWM peripheral
      -h            This info.

Notes:
      * When -t omitted, PWM is left running (with -c)
      * GPIO must be 12 or 18 (PWM 0), 13 or 19 (PWM 1)
      * Only valid configurations allow the PWM to start
      * -s1 is default
      * For -s, src must be one of:
            0 - Grounded (no PWM)
            1 - Oscillator (19.2 MHz)
            4 - PLLA (audio ∼393.216 MHz)
            5 - PLLC (1000 MHz, affected by overclocking)
            6 - PLLD (500 Mhz)
            7 - HDMI Aux (216 MHz?)
      See also the piclk command.

Examples:
      pipwm -g12 -c    # Configure PWM 0 on gpio 12 with defaults using PWM
      pipwm -D         #Display PWM parameters
```

从这些信息中，您可以看到有大量的选项。许多选项都有默认值，显示在括号中。

## 显示 PWM 设置

一个有用的选项是 `-D` 选项，用于显示 PWM 外设的当前状态：

```
$ pipwm -D

CLOCK  GPIO ALTFUN ON DIVI DIVF MASH ENAB SRC            M    S  M/P E S/P R S I F
-----  ---- ------ -- ---- ---- ---- ---- ------------ ---- ---- --- - --- - - - -
PWMCLK  12  Input   -  960    0    0   Y  Oscillator      0  100 M/S Y Ser N 0 N D
PWMCLK  13  Input   -  960    0    0   Y  Oscillator      0   32 PWM N Ser N 0 N D
PWMCLK  18  Alt5    P  960    0    0   Y  Oscillator      0  100 M/S Y Ser N 0 N D
PWMCLK  19  Input   -  960    0    0   Y  Oscillator      0   32 PWM N Ser N 0 N D
```

PWM 图例：
CLOCK ..      时钟外设名称
GPIO ... [-g:] 用于 PWM 输出的 GPIO 引脚
ALTFUN .      当前 GPIO 复用功能状态
ON .....      P=PWM 时钟 (C=GP0CLK)
DIVI ... [-i:] 整数时钟分频器
DIVF ... [-f:] 小数时钟分频器
MASH ... [-m:] 时钟 MASH 值 (0,1,2 或 3)
ENAB ... [-c]  时钟已启用
SRC .... [-s:] 时钟源
M ...... [-M:] PWM M 和 S 参数的 M 值
S ...... [-S:] PWM M 和 S 参数的 S 值
M/P .... [-A:] M/S 或 PWM 模式
E ...... [-c]  PWM 已启用
S/P .... [-b]  串行或 PWM 数据
R ...... [-R]  空 FIFO 重复
S ...... [-Z:] PWM 的初始状态
I ...... [-I]  反转
F ...... [-F]  FIFO 已启用 (F) 或数据 (D)

`CLOCK` 列仅表示涉及一个 PWM 时钟（实际上它在两个 PWM 外设之间共享）。`PWM0` 外设可通过 `GPIO` 12 或 18 访问，`PWM1` 可通过 `GPIO` 13 和 19 访问。

虽然不太明显，但目前只有 `GPIO` 18 作为 PWM 输出（来自 `PWM0`）运行。这可以通过使用 `gp` 命令来验证：

```
$ gp -C

GPIO       ALT0        ALT1       ALT2           ALT3       ALT4      ALT5
---- ---------- ----------- ---------- -------------- ---------- --------
0        SDA0         SA5 (reserved)              -          -        -
1        SCL0         SA4 (reserved)              -          -        -
...snip...
18     PCM_CLK        SD10 (reserved) BSCSL SDA/MOSI SPI1_CE0_N     PWM0
...snip...
31  (reserved)         SA2   PCM_DOUT           RTS0          -      RTS1
```

从这张显示图表中，我们得知 `GPIO` 18 需要 ALT5 才能访问 `PWM0` 外设。

`pipwm` 输出中标有 `C` 的列，其值为两个值之一，如表 7-1 所示。

**表 7-1. C 列输出的可能值**

| C 值 | 描述 |
| --- | --- |
| - | 非 PWM 外设模式 |
| C | 时钟（仅通过 `piclk` 命令显示） |
| P | `PWMx` 外设 |

`DIVI`、`DIVF` 和 `MASH` 值是 PWM 时钟的分频器值，如第 6 章所述。`ENAB` 列表示如果时钟已启用，则显示 `Y`。`SRC` 表示时钟的振荡器源。

`M` 和 `S` 列表示 PWM 外设（而非其时钟）的标记和间隔值。`M/P` 列表示 PWM 外设正在运行的模式，如表 7-2 所示。

# PWM 外设配置与模式

表 7-2. M/P 值

| M/P 值 | 描述 |
| --- | --- |
| M/S | 标记/间隔 |
| PWM | 脉宽模式 |

如果 PWM 外设已启用，E 列包含 `Y`。S/P 列表示外设所处的 PWM 模式，如表 7-3 所示。

表 7-3. S/P 值

| S/P 值 | 描述 |
| --- | --- |
| Ser | 串行数据模式 |
| PWM | 脉宽调制模式 |

R 列表示最后一个数据值是否应重复（当需要数据时）。`Y` 表示如果 FIFO 为空或所需数据尚未提供，则应再次发送最后使用的值。S 列表示 PWM 外设的起始位值（0 或 1）。I 列表示如果数据在输出时反转，则显示 `Y`，正常极性则显示 `N`。最后一列 F 表示数据源，如表 7-4 所示。

表 7-4. F 值

| F 值 | 描述 |
| --- | --- |
| F | 数据写入 FIFO |
| D | 数据直接写入 PWM 外设 |

该命令还列出了一个图例，以及可以影响外设配置的选项（当不仅仅显示信息时），如表 7-5 所示。

表 7-5. 配置参数

| 参数 | 选项 | 描述 |
| --- | --- | --- |
| `GPIO` | `-g gpio_pin` | 选择 PWM 外设 |
| `DIVI` | `-i divi` | 设置 PWM 时钟的 `DIVI` 参数 |
| `DIVF` | `-f divf` | 设置 PWM 时钟的 `DIVF` 参数 |
| `MASH` | `-m mash` | 设置 PWM 时钟的 `mash` 参数 |
| `ENAB` | `-c` | PWM 时钟已启用 |
| `SRC` | `-s src` | 选择 PWM 的振荡器源 |
| `M` | `-M mark` | 设置标记/间隔 PWM 信号的标记值 |
| `S` | `-S space` | 设置标记/间隔 PWM 信号的间隔值 |
| `M/P` | `-A arg` | 选择 M/S (m) 或 PWM 模式 (p) |
| `E` | 无 `-z` 选项 | 启用 PWM 外设 |
| `S/P` | `-b` | 使用 `-b` 时串行化，否则为 PWM 模式 |
| `R` | `-R` | 使用 `-R` 时重复 |
| `S` | `-Z n` | 信号的初始状态为 n (0 或 1) |
| `I` | `-I` | 使用 `-I` 时反转信号 |
| `F` | `-F` | 使用 `-F` 时使用 FIFO |

为完整起见，少数额外选项如表 7-6 所示。

表 7-6. 附加选项

| 选项 | 描述 |
| --- | --- |
| `-D` | 显示 PWM 外设状态信息（不执行任何配置） |
| `-v` | 详细：显示附加消息 |
| `-z` | 停止选定的 PWM 外设（由 `-g` 选项选择的 `gpio`） |
| `-h` | 显示帮助信息 |

## PWM 模式

如果你密切关注过或对树莓派 PWM 外设有所了解，你会知道有两种不同的适用模式：M/S 和 PWM 模式（串行或 PWM 数据）。让我们仔细看看这些模式。

### M/S 和 PWM 数据模式

在 M/S 模式下，信号由标记和间隔的周期组成。标记（1）信号发送的长度为 `M`，间隔（0）信号发送的长度为 `S-M`（`S` 是整个周期的长度）。图 7-1 说明了 `M` 和 `S` 之间的关系（针对非反转信号）。

![A978-1-4842-1739-9_7_Fig1_HTML.gif](img/A978-1-4842-1739-9_7_Fig1_HTML.gif)

图 7-1. M/S 信号

值 `S` 指定了整个周期长度的计数值。值 `M` 决定了对于非反转信号，信号将为高电平（1）的时钟计数次数。一旦达到 `M` 的计数，信号变为低电平（0），直到达到 `S` 的计数。

### M/P = M/S 模式 (-Am)

从第 6 章可知，`DIVI` 值为 192 时，可从 19.2 MHz 振荡器源产生 100 kHz 时钟：

```
DIVI = clock_src / F
    = 19,200,000 / 100,000
    = 192
```

使用 `pipwm` 命令，让我们将 PWM0 设置为使用此时钟频率（`-i192`），指定使用 GPIO 12 的 PWM0（`-g12`），使用 `DIVF` = 0（`-f0`），`mash` = 0（`-m0`），源振荡器（`-s1`），M/S 模式（`-Am`），初始线路状态为零（`-Z0`），并启动 PWM 时钟（`-c`）。此外，我们将标记计数设置为 30（`-M30`），最大计数为 100（`-S100`）。使用所示的 `M` 和 `S` 值，我们期望看到一个在 30% 时间内为高电平的信号：

```
$ pipwm -g12 -i192 -f0 -m0 -s1 -Am -Z0 -c -M30 -S100
```

一旦 PWM 命令返回，PWM0 外设应已启动并运行。这可以通过以下命令验证：

```
$ ./pipwm -D

CLOCK  GPIO ALTFUN ON DIVI DIVF MASH ENAB SRC            M    S  M/P E S/P R S I F
-----  ---- ------ -- ---- ---- ---- ---- ------------ ---- ---- --- - --- - - - -
PWMCLK  12  Alt0    P  192    0    0   Y  Oscillator     30  100 M/S Y PWM N 0 N D
PWMCLK  13  Input   -  192    0    0   Y  Oscillator      0   32 PWM N PWM N 0 N D
PWMCLK  18  Input   -  192    0    0   Y  Oscillator     30  100 M/S Y PWM N 0 N D
PWMCLK  19  Input   -  192    0    0   Y  Oscillator      0   32 PWM N PWM N 0 N D
...
```

检查 `GPIO 12` 对应的行，我们看到 `DIVI` = 192，`DIVF` = 0，`MASH` = 0，`ENAB` = `Y`，`SRC` = Oscillator (19.2 MHz)，`M/P` = `M/S`，`E` = `Y`，`S/P` = `PWM`，`S` = 0。因此，这些显示的参数与我们配置的 PWM0 相符。

现在 PWM0 外设已正常工作，我们可以使用 `pispy` 进行检查：

```
$ pispy -b3
Captured: writing capture.vcd
```

> **注意**：第 9 章将详细介绍 `pispy`。捕获后，GtkWave 查看器应自动打开。在左上角标题为 SST 的窗口中，单击 Top 以将其高亮显示。这将导致可用的信号迹线出现在下方的子窗口中。单击 `ugpio 12`（针对此示例）并将其用鼠标拖到右侧的 Signals 子窗口中，以显示其迹线。最后，单击带有方框的放大镜图标（![A978-1-4842-1739-9_7_Fig7a_HTML.jpg](img/A978-1-4842-1739-9_7_Fig7a_HTML.jpg)）以缩放到信号的显示范围以便查看。

如果您使用 `ssh` 登录到您的树莓派，请添加 `-X` 选项以允许 GtkWave 查看器为您打开一个窗口。有时 Mac OSX 的 `ssh` 在一段时间后无法打开新窗口。注销并重新登录似乎可以解决此问题；例如，`ssh -X pi@...`

图 7-2 显示了此 30% PWM 信号的 `pispy` 显示。

![A978-1-4842-1739-9_7_Fig2_HTML.jpg](img/A978-1-4842-1739-9_7_Fig2_HTML.jpg)

图 7-2. 30% 占空比的 PWM 信号

此处的捕获以毫秒为单位进行标注。根据设置的 PWM 参数，我们知道输入时钟以 100 kHz（或周期为 10 μs）运行。我们的 `S` 参数设置为 100，因此 PWM 信号的周期应为 100 × 10 μs，即 1 ms。检查信号迹线，我们看到有三个高电平（1）的滴答和七个低电平（0）的滴答。每个滴答代表 10 μs。显然，这代表一个 30% 占空比的 PWM 信号。

现在，为了比较，让我们尝试一个 80% 占空比的信号：

```
$ pipwm -g12 -i192 -f0 -m0 -s1 -Am -Z0 -c -M80 -S100
```

使用 `pispy` 捕获：

```
$ pispy -b3
Captured: writing capture.vcd
```

图 7-3 显示了您应该看到的结果。

![A978-1-4842-1739-9_7_Fig3_HTML.jpg](img/A978-1-4842-1739-9_7_Fig3_HTML.jpg)

图 7-3. 80% 占空比的 PWM 信号

显然，有八个高电平滴答和两个低电平滴答，我们得到了一个 80% 占空比的 PWM 信号。对于另一个实验，让我们反转 PWM 信号（添加 `-I` 选项）：

# PWM模式与数据模式

进入 `/path.to/xxx` 目录，找到 `xxx.json`。

`$ pipwm -g12 -i192 -f0 -m0 -s1 -Am -Z0 -c -M80 -S100 -I`

使用 `pispy` 捕获：

`$ pispy -b3`

`Captured: writing capture.vcd`

图 7-4 显示了您应该看到的结果。

![A978-1-4842-1739-9_7_Fig4_HTML.jpg](img/A978-1-4842-1739-9_7_Fig4_HTML.jpg)

图 7-4. 反转的 80% 占空比 PWM 信号

反转后的信号是八个滴答为低电平，两个滴答为高电平。这清楚地说明了一个反转的 80% 占空比信号。

我们为了方便选择了 `S = 100`。如果我们选择 `S = 10` 和 `M = 4` 会怎样？这会如何影响信号（非反转）？

`$ pipwm -g12 -i192 -f0 -m0 -s1 -Am -Z0 -c -M4 -S10`

使用 `pispy` 捕获：

`$ pispy -b3`

`Captured: writing capture.vcd`

将您的结果与图 7-5 进行比较。

![A978-1-4842-1739-9_7_Fig5_HTML.jpg](img/A978-1-4842-1739-9_7_Fig5_HTML.jpg)

图 7-5. `S = 10` 时的 40% 占空比 PWM 信号

对于此显示，我必须放大，因为信号的有效频率增加了。通过使用较小的 `S` 值，我们实现了 PWM 频率的增加。这是因为现在总共需要 10 个时钟滴答来创建一个完整的 PWM 周期。您会记得，此信号的源时钟仍然是 100 kHz。然而，通过设置 `M = 4` 和 `S = 10`，我们仍然能够创建一个 40% 占空比的信号，尽管信号速率更高。然而，我们牺牲的是 PWM 信号的精确度（我们现在只能以 10% 的增量改变它）。

## M/P = PWM 模式 (-Ap)

现在让我们看看 PWM 模式是怎么回事。让我们重复之前的实验，但将 `PWM0` 外设设置为 PWM 模式。

`$ pipwm -g12 -i192 -f0 -m0 -s1 -Ap -Z0 -c -M30 -S100`

让我们验证 `PWM0` 外设是否处于 PWM 模式：

`$ pipwm -D`

```
CLOCK  GPIO ALTFUN ON DIVI DIVF MASH ENAB SRC            M    S  M/P E S/P R S I F
-----  ---- ------ -- ---- ---- ---- ---- ------------ ---- ---- --- - --- - - - -
PWMCLK  12  Alt0    P  192    0    0   Y  Oscillator     30  100 PWM Y PWM N 0 N D
PWMCLK  13  Input   -  192    0    0   Y  Oscillator      0   32 PWM N PWM N 0 N D
PWMCLK  18  Input   -  192    0    0   Y  Oscillator     30  100 PWM Y PWM N 0 N D
PWMCLK  19  Input   -  192    0    0   Y  Oscillator      0   32 PWM N PWM N 0 N D
```

查看 `GPIO 12` 对应的行，我们看到 `M/P` 列现在显示为 PWM 模式。让我们捕获信号并检查它：

`$ pispy -b3`

`Captured: writing capture.vcd`

将您的结果与图 7-6 进行比较。

![A978-1-4842-1739-9_7_Fig6_HTML.jpg](img/A978-1-4842-1739-9_7_Fig6_HTML.jpg)

图 7-6. PWM 模式下的 30% 占空比 PWM 信号

在此显示中，很难分辨信号的起始和结束位置。我们所知道的是，使用所选的参数，一个完整周期持续 1 毫秒。如果我们将脉冲处于高电平状态的所有时间相加，并与低电平状态时间进行比较，我们会发现平均值大约为 30%。

现在让我们尝试使用相同参数（注意 `-Ap` 选项）生成一个 80% 占空比的信号：

`$ pipwm -g12 -i192 -f0 -m0 -s1 -Ap -Z0 -c -M80 -S100`

捕获输出：

`$ pispy -b3`

`Captured: writing capture.vcd`

将您的结果与图 7-7 进行比较。

![A978-1-4842-1739-9_7_Fig7_HTML.jpg](img/A978-1-4842-1739-9_7_Fig7_HTML.jpg)

图 7-7. PWM 模式下的 80% 占空比 PWM 信号

再次，我们大致可以理解，如果对此进行平均，我们会看到此信号产生的 80% 电平。在 1 毫秒周期内，总高电平时间似乎为 80%，总低电平时间似乎为 20%。

Broadcom 文档提供了更多关于 `M/S` 和 `PWM` 模式之间差异的信息。[1] 在 PWM 模式下，“期望的序列应尽可能均匀地分布 1 和 0，以便在任何任意时间段内，占空比都能最接近地逼近该值。” 这种模式可能最适合生成模拟信号，例如音频。

## 数据模式

在我们查看的示例中，我们根据 `M` 和 `S` 的值生成了稳定的 PWM 信号。也可以发送数据而非固定值。这正是外设的串行化（Serialize）功能所涉及的。数据可以直接写入，也可以排队进入 `FIFO`。但需要注意的是，`FIFO` 在一对 `PWM` 外设之间是共享的。这使得通过交错左右声道的数据来生成立体声音频成为可能。

尽管音频是一个显而易见的应用，但其他信号应用也是可行的。例如，如果你想向一个像 `AVR` 设备这样的小型微控制器（`MCU`）发送一个简单的类似曼彻斯特编码的信号，你可以设计一个用于数据的 PWM 信号。这在单向（半双工）通信中可能很有用，因为你希望将 `MCU` 的串行通用异步收发器（`UART`）外设节省下来用于其他目的。

如果你对此感兴趣，建议你阅读 Broadcom 文档中关于 `PWM` 外设功能的更多介绍。[1] 此外，本书软件中提供的 `GPIO` 类使这一过程更加容易。附录 B 重点介绍了 `GPIO` 类的 PWM 功能。

## 总结

本章详细描述了 `pipwm` 工具，为你的工具箱增添了另一个 Raspberry Pi 2 工具。如果你使用了 `PiSpy` 工具，你还获得了 PWM 外设的实践经验。最后，我们探讨了外设配置中的一些不同选项。Raspberry Pi 上的 `PWM` 外设是一个非常强大的资源。