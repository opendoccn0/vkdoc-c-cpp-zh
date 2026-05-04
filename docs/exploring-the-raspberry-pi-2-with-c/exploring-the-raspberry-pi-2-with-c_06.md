# 4. 安装内核

要安装并使用 pispy 逻辑分析仪工具，我们首先需要构建并安装一个内核可加载模块。该 rpidma 模块为 pispy 工具提供了对树莓派 DMA 外设及其中断的安全、自动访问。

理想情况下，你只需编译该模块本身并安装即可。然而，内核可加载模块依赖于整个内核源码树的各个部分。此外，可加载内核模块必须与正在运行的内核版本相匹配。过去你可以通过使用 modprobe 的 `-f` 选项来绕过此限制，但现在这已不再有效（它会静默失败）。这让我们回到了构建并安装新内核的道路上。

好消息是，树莓派 2 可以在大约 2 小时内完成内核构建，无需交叉编译。这大大简化了整个流程。本章将逐步介绍每个步骤，使其轻松无痛，并为你节省时间。

## 整体流程

构建和安装新内核所涉及的总体步骤如下所示。

下载内核源代码。  
检出分支（参见“特定内核版本”一节）。  
准备并构建配置。  
编译内核。  
编译并安装模块。  
安装新内核。  
重启。  

这个列表看起来有些令人生畏，但步骤本身简单易懂。一旦你的树莓派在你构建的新内核上成功启动并运行，还有几个剩余步骤需要完成以安装 pispy：

构建 rpidma 内核模块。  
安装 rpidma 模块。  
重启以测试 rpidma 的自动加载。  

一旦 rpidma 可加载模块安装完毕，你就可以随时使用 pispy 捕获 GPIO 信号。每次启动时，rpidma 模块都会自动加载，因此你无需再为此操心。

## 磁盘空间

对于此过程，建议你的树莓派 SD 卡容量为 8 GB 或更大。如果你使用的是容量较小的卡，则可能需要使用 USB 外接磁盘驱动器或 USB 记忆棒。本章概述的过程假设你是在根文件系统上的 pi 账户下进行操作。

## 下载源代码

就 git 下载而言，内核源代码发布的某个特定分支可能相当庞大。如果你不需要特定版本的内核，最便捷的下载方式是使用以下 git 命令（将深度设置为 1），该命令会在你的主目录下创建一个 `./linux` 子目录：

`$ cd`

`$ pwd`

`/home/pi`

`$ df .   # 检查可用磁盘空间`

`Filesystem     1K-blocks    Used Available Use% Mounted on`

`/dev/root        7319248 4134892   2836724  60% /`

`$ git clone --depth 1 git://github.com/raspberrypi/linux.git`

`Cloning into ’linux’...`

`remote: Counting objects: 51221, done.`

`remote: Compressing objects: 100% (48663/48663), done.`

`remote: Total 51221 (delta 4084), reused 15514 (delta 1930), pack-reused 0`

`Receiving objects: 100% (51221/51221), 138.53 MiB | 1.22 MiB/s, done.`

`Resolving deltas: 100% (4084/4084), done.`

`Checking out files: 100% (48467/48467), done.`

如果你省略了 `--depth 1` 选项，你将下载整个历史记录。这将花费数倍的时间，并占用更多的磁盘空间。然而，省略 `--depth` 选项确实能让你获取特定版本的内核（这有点技巧）。更多信息请参见本章末尾的“特定内核版本”一节。

现在，让我们检查一下你下载的分支：

`$ cd ∼/linux`

`$ git status`

`# On branch rpi-3.18.y`

`nothing to commit (working directory clean)`

`$`

在这个例子中，我们看到分支名称是 `rpi-3.18.y`。一个分支中通常包含多个内核版本，但你下载到的是最新的版本。如果你省略了 `--depth` 参数，请在继续之前查看本章末尾的“特定内核版本”一节。

## 树莓派工具

你还需要下载一些工具供后续使用。你可以在等待内核源代码下载的同时，在另一个终端会话中执行此操作：

`$ cd`

`$ git clone` [`https://github.com/raspberrypi/tools.git`](https://github.com/raspberrypi/tools.git)

完成后，你可以选择删除不需要的内容。以下是我保留的子目录和文件。我删除了其他内容以节省空间：

`$ cd ∼/tools`

`$ ls -F`

`configs/  mkimage/  sysidk  usbboot/`

## 准备配置

现在需要准备内核源代码并导入配置（当前目录为 `∼/linux`）：

`$ make mrproper`

`$ zcat /proc/config >.config`

第二步涉及 zcat，它将你当前使用的内核选项复制并解压缩到 `∼/linux/.config` 文件中。这为你省去了尝试复制已有配置的许多麻烦。如果你下载的内核源代码支持新的选项，稍后会询问你如何处理它们。

## 构建配置

此时，我们需要构建一个配置。最方便的方法是使用 make 目标 “oldconfig”。这可以避免回答关于你已在使用的选项（来自 `/proc/config`）的问题。但是，它会询问任何新的选项。如果你愿意，可以按回车键接受默认值，这是最安全的选择。

`$ make oldconfig`

  `HOSTCC  scripts/basic/fixdep`

  `HOSTCC  scripts/kconfig/conf.o`

  `SHIPPED scripts/kconfig/zconf.tab.c`

  `SHIPPED scripts/kconfig/zconf.lex.c`

  `SHIPPED scripts/kconfig/zconf.hash.c`

  `HOSTCC  scripts/kconfig/zconf.tab.o`

  `HOSTLD  scripts/kconfig/conf`

`scripts/kconfig/conf --oldconfig Kconfig`

`#`

`# configuration written to .config`

`#`

如果你想在开始编译过程之前再次确认内核版本，可以执行：

`$ make kernelversion`

`3.18.13`

内核版本记录在顶层 Makefile 的前几行中：

`$ head -5 Makefile`

`VERSION = 3`

`PATCHLEVEL = 18`

`SUBLEVEL = 13`

`EXTRAVERSION =`

`NAME = Diseased Newt`

现在是确保你更新的文件被物理写入 SD 卡的好时机：

`$ sync`



## 内核编译

最初的树莓派 Model B 编译内核需要非常长的时间（据报道需要 22 小时[1]）。然而，如果你使用正确的 make 命令选项，拥有更大内存和四个 CPU 核心的 Model B 2 大约可以在 2 小时内完成内核构建。

如果你已经安装并运行了 `mtop` 命令，现在正是观察树莓派运行状态的好时机。你可以使用其默认的 GPIO 分配来启动它，或者添加命令行参数来指定你的 GPIO 布局：

`$ mtop &`

这个 & 符号允许 `mtop` 命令在当前终端会话中后台运行。图 4-1 显示了在内核编译期间由 `mtop` 驱动的矩阵。四个 CPU 中有三个处于 100% 利用率（左侧四列），内存被充分利用（主要由磁盘缓存占用），右侧列显示了 SD 卡的 I/O 活动。倒数第二和第三列配对显示总的 CPU 利用率。

![A978-1-4842-1739-9_4_Fig1_HTML.jpg](img/A978-1-4842-1739-9_4_Fig1_HTML.jpg)

图 4-1.

内核编译期间 `mtop` 驱动矩阵

如果你还没有准备好运行矩阵硬件，你可以安装 `htop` 并运行它（在另一个会话中）：

`$ sudo apt-get install htop`

`...`

`$ htop`

因为你拥有四个 CPU 核心，Linux 内核构建过程可以利用这一点来加速。在构建过程中，有时进程会因 I/O 或其他原因而停滞。我建议你使用 make 选项 `-j6` 来构建内核。这告诉 make 同时运行六个“make 作业”而不是一个。这样，当进程等待 I/O 时，核心可以处理其他已就绪的进程。

如果你忘记了 `-j6` 选项，构建将多花费数小时。因此，如果你忘记了，请按 ^C 并添加该选项重新启动。构建过程应该会从它中断的地方继续：

`$ make -j6`

`scripts/kconfig/conf --silentoldconfig Kconfig`

  `CHK     include/config/kernel.release`

  `UPD     include/config/kernel.release`

  `WRAP    arch/arm/include/generated/asm/auxvec.h`

  `WRAP    arch/arm/include/generated/asm/bitsperlong.h`

  `WRAP    arch/arm/include/generated/asm/cputime.h`

  `WRAP    arch/arm/include/generated/asm/current.h.`

`...`

## 模块构建

现在内核已经编译完成，是时候构建和安装内核模块了。模块的编译如下所示（这大约需要 5 分钟）：

`$ make -j6 modules`

  `CHK     include/config/kernel.release`

  `CHK     include/generated/uapi/linux/version.h`

  `CHK     include/generated/utsrelease.h`

`make[1]: ’include/generated/mach-types.h’ is up to date.`

  `CALL    scripts/checksyscalls.sh`

  `Building modules, stage 2.`

  `MODPOST 1328 modules`

`$`

因为我们不是交叉编译，所以我们可以简单地通过以下方式安装模块：

`$ sudo make modules_install`

  `INSTALL arch/arm/crypto/aes-arm-bs.ko`

  `INSTALL arch/arm/crypto/aes-arm.ko`

  `INSTALL arch/arm/crypto/sha1-arm-neon.ko`

  `INSTALL arch/arm/crypto/sha1-arm.ko`

  `INSTALL arch/arm/crypto/sha512-arm-neon.ko`

  `INSTALL arch/arm/lib/xor-neon.ko`

  `INSTALL arch/arm/oprofile/oprofile.ko`

  `INSTALL crypto/ablk_helper.ko`

  `INSTALL crypto/arc4.ko`

`...`

  `INSTALL /lib/firmware/keyspan_pda/keyspan_pda.fw`

  `INSTALL /lib/firmware/keyspan_pda/xircom_pgs.fw`

  `INSTALL /lib/firmware/cpia2/stv0672_vp4.bin`

  `INSTALL /lib/firmware/yam/1200.bin`

  `INSTALL /lib/firmware/yam/9600.bin`

  `DEPMOD  3.18.13-v7+`

`$`

会话输出的最后一行确认了我们正在安装的版本。当我们检查 `/lib/modules` 目录时，我们看到为 3.18.13-v7+ 创建并填充了一个新的子目录（带下划线）：

`$ ls /lib/modules`

`3.18.11-v7+`  `3.18.13-v7+`  `3.18.7+  3.18.7-v7+`

`$`

## 安装内核

树莓派 2 内核的准备工作与早期型号不同。现在使用一个名为 `mkknlimg` 的新工具。内核可以在没有这种“调整”的情况下使用，但它将缺乏设备树（DT）支持。将 `mkknlimg` 应用于你的内核会附加一条记录，表明提供了 DT 支持。但是，如果你在内核 `.config` 中禁用了 DT 支持，则跳过此步骤并使用 `zImage`。

让我们首先找到构建好的内核镜像。感兴趣的内核镜像文件带有下划线：

`$ cd ∼/linux/arch/arm/boot`

`$ ls -ltr`

`total 12332`

`-rw-r--r-- 1 pi pi    3148 May 14 20:29 Makefile`

`drwxr-xr-x 2 pi pi    4096 May 14 20:29 bootp`

`-rw-r--r-- 1 pi pi    1648 May 14 20:29 install.sh`

`drwxr-xr-x 3 pi pi   53248 May 14 21:41 dts`

`-rwxr-xr-x 1 pi pi 8566356 May 14 23:25 Image`

`drwxr-xr-x 2 pi pi    4096 May 14 23:25 compressed`

`-rwxr-xr-x 1 pi pi 3986304 May 14 23:25` `zImage`

现在，我们假设你的工具已下载并安装在家目录下，名称为“tools”。调整后的内核镜像文件带有下划线（`kernel.img`）：

`$ ∼/tools/mkimage/mkknlimg zImage kernel.img`

`Version: Linux version 3.18.13-v7+ (pi@raspy) (gcc version 4.6.3 (Debian  4.6.3-14+rpi1) ) #1 SMP PREEMPT Thu May 14 23:24:15 EDT 2015`

`DT: y`

`$ ls -ltr`

`total 16228`

`-rw-r--r-- 1 pi pi    3148 May 14 20:29 Makefile`

`drwxr-xr-x 2 pi pi    4096 May 14 20:29 bootp`

`-rw-r--r-- 1 pi pi    1648 May 14 20:29 install.sh`

`drwxr-xr-x 3 pi pi   53248 May 14 21:41 dts`

`-rwxr-xr-x 1 pi pi 8566356 May 14 23:25 Image`

`drwxr-xr-x 2 pi pi    4096 May 14 23:25 compressed`

`-rwxr-xr-x 1 pi pi 3986304 May 14 23:25 zImage`

`-rw-r--r-- 1 pi pi 3986468 May 15 22:15` `kernel.img`

`$`

新的内核镜像文件 `kernel.img` 现在已准备好安装。

这是整个过程中最棘手的部分，所以请仔细注意这里的每一个细节。树莓派 2 的内核名为 `/boot/kernel7.img`（带有一个 7），而不是像以前那样的 `/boot/kernel.img`。如果存在 `kernel.img`，请忽略它（它用于早期的树莓派型号）。

以下是通用步骤：

切换到 root（使用 sudo）以获得权限。   检查确保 `/boot` 有足够的磁盘空间用于新内核。   将 `kernel7.img` 重命名为 `kernel7.was`（以备你想恢复它）。   将新内核复制到 `/boot/kernel7.img`。   同步！确保磁盘更改已写入 SD 卡。

完成这些操作后，你可以重启你的新内核。

以 root 身份使用 sudo 并切换到 `/boot` 目录（它自己的挂载文件系统）：

`$ sudo -i`

`root@raspy:∼# cd /boot`

检查 `/boot` 中的磁盘空间。它是一个小的分区，所以明智地管理空间是明智的。在所示的会话中，我们看到大约有 38.6 MB 的可用空间（我们的新内核镜像需要大约 4 MB）。

`root@raspy:/boot# df .`

`Filesystem     1K-blocks  Used Available Use% Mounted on`

`/dev/mmcblk0p1     57288 18688     38600  33% /boot`

接下来，我们将 `kernel7.img` 重命名为 `kernel7.was`（或你选择的其他名称）。这保留了当前内核，以防出现问题。

`root@raspy:/boot# mv kernel7.img kernel7.was`

现在通过复制调整后的镜像来安装新内核（当前目录是 `/boot`）：

`root@raspy:/boot# cp ∼pi/linux/arch/arm/boot/kernel.img kernel7.img`

重要

执行 `sync` 命令，强制将缓存中的所有磁盘写入物理写入到 SD 卡。这里关键的刷新是已挂载的 /boot 文件系统。不要跳过此步骤，即使正常的系统关闭会自动执行此操作。如果这些更改没有正确写入，下一次重启将会失败。

`root@raspy:/boot# sync`

在重启之前，做最后一次检查。我们的新内核命名正确吗？旧内核是否仍然可用，以防我们必须回退新内核？

`root@raspy:/boot# ls -ltr`

`total 22432`

`...`

`-rwxr-xr-x 1 root root    1390 Apr 10 18:50 config.txt`

`-rwxr-xr-x 1 root root 4024660 Apr 11 14:38 kernel7.was`



`-rwxr-xr-x 1 root root 3986468 May 15 22:27 kernel7.img`

`root@raspy:/boot# sync`

`root@raspy:/boot#` `logout`

`$`

## 重启

新的内核镜像和新的模块已安装完毕。除非你的内核版本有重大跳跃，否则通常不需要升级固件，因此我们跳过了这一步。现在重启并加载新内核：

`$ sudo reboot`

`Broadcast message from root@raspy (pts/0) (Fri May 15 22:47:56 2015):`

`The system is going down for reboot NOW!`

内核再次启动后，登录并检查内核版本：

`$ uname -r`

`3.18.13-v7+`

成功！你也可以检查 `dmesg` 输出，看看是否有新的驱动问题出现。

## 从启动失败中恢复

如果你的新内核因某种原因无法启动，请不要惊慌。我们预留了恢复方法，可以轻松恢复。`/boot` 分区是一个 VFAT 分区，Windows 和 Mac OS X 都可以挂载。将 SD 卡插入桌面电脑，然后只需将内核文件重命名回原来的名称即可。在 Mac OS X 上，操作过程可能如下所示：

`$ cd /Volumes/untitled`

`$ mv kernel7.img kernel7.bad`

`$ mv kernel7.was kernel7.img`

重要

请确保从桌面或笔记本电脑上安全弹出 SD 卡。如果操作不当，SD 卡上 `/boot` 分区中未保存的更改将会丢失。

## 安装 rpidma 内核模块

现在我们终于可以完成最初需要做的事情：安装可加载内核模块 rpidma。可以使用提供的 Makefile 进行编译和安装。

切换到存放本书软件源码的目录。假设它在你的 pi 账户的 `pi2` 子目录下。请根据实际情况替换以下路径：

`$ cd ∼/pi2`

现在编译 pispy 软件。这将检查 librpi2 库是否已预先构建（如有必要则编译它），然后构建内核模块 rpidma。创建 `rpidma.ko` 后，pispy 工具本身也会被编译：

`$ make pispy`

`make - -C ./librpi2`

`make[1]: Entering directory ’/home/pi/pi2/librpi2’`

`...`

`make[1]: Leaving directory ’/home/pi/pi2/pispy’`

`LINUX=/home/pi/linux make - -C ./kmodules`

`make[1]: Entering directory ’/home/pi/pi2/kmodules’`

`make[2]: Entering directory ’/home/pi/linux’`

`LD      /home/pi/pi2/kmodules/rpidma/built-in.o`

`CC [M]  /home/pi/pi2/kmodules/rpidma/rpidma.o`

`Building modules, stage 2.`

`MODPOST 1 modules`

`CC      /home/pi/pi2/kmodules/rpidma/rpidma.mod.o`

`LD [M]  /home/pi/pi2/kmodules/rpidma/rpidma.ko`

`make[2]: Leaving directory ’/home/pi/linux’`

`make[2]: Entering directory ’/home/pi/pi2/kmodules/test’`

`g++ -c -std=c++0x -Wall -Wno-deprecated -I. -I/home/pi/pi2/kmodules/test/../..//include -g -O0 trpidma.cpp -o trpidma.o`

`g++ trpidma.o -o trpidma -L/home/pi/pi2/kmodules/test/../..//lib -lrpi2 -lrt -lm`

`sudo chown root trpidma`

`sudo chmod u+s trpidma`

`make[2]: Leaving directory ’/home/pi/pi2/kmodules/test’`

`make[1]: Leaving directory ’/home/pi/pi2/kmodules’`

`$`

如果你的 Linux 内核源码安装在 `∼pi/linux` 以外的位置，请在 make 命令中指定它，如下所示：

`$ LINUX=/someotherplace/linux make` `pispy`

这将告知 make 过程如何找到你的 Linux 源码。

要安装内核模块和 pispy 命令，请执行以下操作（当前目录为 `∼pi/pi2`）：

`$ sudo make pispy_install`

`...`

`make -C ./kmodules` `install`

`make[1]: Entering directory ’/home/pi/pi2/kmodules’`

`make: Entering directory ’/home/pi/linux’`

`INSTALL /home/pi/pi2/kmodules/rpidma/rpidma.ko`

`DEPMOD  3.18.13-v7+`

`make: Leaving directory ’/home/pi/linux’`

`------------------------------------------------------------`

`To automatically have rpidma.ko load at boot time, you`

`must edit /etc/modules and add the line:`

`rpidma`

`To the list (and save the file).  This will have Linux`

`load it each time the kernel boots.`

`Alternatively, you can manually load it as follows:`

`# cd /home/pi/pi2/kmodules/rpidma`

`# sudo insmod ./rpidma.ko`

`------------------------------------------------------------`

`make[1]: Leaving directory ’/home/pi/pi2/kmodules’`

`install -p -oroot -groot -m111 /home/pi/pi2//pispy/pispy /usr/local/bin/.`

`chmod u+s /usr/local/bin/pispy`

`sync`

`$`

现在让我们检查一下该模块是否可以被你刚刚安装的当前内核“加载”（记得在需要时使用 sudo）：

`$ cd ∼/pi2/kmodules/rpidma`

`$ ls -l rpidma.ko`

`-rw-r--r-- 1 pi pi 8055 May 15 23:05 rpidma.ko`

`$ sudo insmod ./rpidma.` `ko`

没有错误消息表示加载成功。让我们列出已加载的模块，并在列表中查看 rpidma（下划线标出）：

`$ lsmod`

`Module                  Size  Used by`

`rpidma`                  `2113  0`

`snd_bcm2835            18376  0`

`...`

它出现在列表中，因此我们知道它已准备好供 pispy 使用。我们将在后续章节中解释和探讨 pispy 的用法，但现在，让我们先进行一个非常快速的测试。

`$ pispy -b1 -x -v`

`1 x 64k blocks allocated.`

`GPLEV0 = 0x7E200034`

`DUMP of 1 DMA CBs:`

`CB #  0 @ phy addr 0x3DB4F000`

`TI.INTEN :          1`

`TI.TDMODE :         0`

`TI.WAIT_RESP :      1`

`TI.DEST_INC :`       `1`

`TI.DEST_WIDTH :     0`

`TI.DEST_DREQ :      0`

`TI.DEST_IGNORE :    0`

`TI.SRC_INC :        0`

`TI.SRC_WIDTH :      0`

`TI.SRC_DREQ :       0`

`TI.SRC_IGNORE :     0`

`TI.BURST_LENGTH :   0`

`TI.PERMAP :         0`

`TI.WAITS :          0`

`TI.NO_WIDE_BURSTS : 1`

`SOURCE_AD :         0x7E200034`

`DEST_AD :           0x3DB4F020`

`TXFR_LEN :          65504`

`STRIDE :            0x00000000`

`NEXTCONBK :         0x00000000`

`END DMA CB DUMP.`

`No triggers..`

`Interrupts: 1 (1 blocks)`

`Captured: writing capture.vcd`

`$`

通过 pispy 的详细命令行选项（`-v`），我们得到了这些额外的输出。特别值得注意的是，一个捕获块捕获到了一个中断。这证实了 pispy 命令和 rpidma 驱动程序工作正常。

## 自动加载 rpidma

安装并运行 pispy 后，你可能希望 rpidma 模块在启动时自动加载（推荐）。这将省去你在使用 pispy 时手动执行 insmod 的麻烦。现在让我们进行配置。

使用 sudo 编辑 `/etc/modules` 文件，并将 rpidma（下划线标出）添加到列表末尾（你可能已经有一些模块名称列在那里，也可能没有）：

`# sudo nano /etc/modules`

`# /etc/modules: kernel modules to load at boot time.`

`#`

`# This file contains the names of kernel modules that should be loaded`

`# at boot time, one per line. Lines beginning with "#" are ignored.`

`# Parameters can be specified after the module name.`

`snd-bcm2835`

`rpidma`

保存更改并重启。再次登录后，执行 `lsmod` 命令，验证模块 rpidma 是否已列出。



## 特定内核版本

如果出于某种原因，你需要构建一个特定版本的内核，那么你需要匹配的源代码。不幸的是，树莓派基金会并未以方便此操作的方式使用 git 仓库。不过，只要稍加耐心，还是可以做到的。

第一步是克隆该软件的主要发布分支。假设我们想要内核版本 3.18.11（末尾的 `-r7+` 可以忽略）。这个内核版本将包含在 git 分支 `rpi-3.18.y` 中。因此，克隆整个分支（先检查磁盘空间）：

`$ cd       # 切换到主目录`

`$ df -k .  # 检查磁盘空间`

`$ git clone git://github.com/raspberrypi/linux.git`

`Cloning into ’linux’...`

根据你的网络吞吐量和 SD 卡速度，此操作可能需要一段时间（或许一个小时或更久）。启动它，然后出去走走，或者给自己冲杯咖啡。

下载完 git 仓库后，我们可以搜索感兴趣的具体内核版本。内核版本编码在顶层 `Makefile` 中。使用 git，我们可以按如下方式查看 `Makefile` 的变更日志（此处不要省略文件名 `Makefile`）。感兴趣的点已在以下会话输出中加了下划线：

`$ cd ./linux`

`$ git log Makefile`

`commit 72d391fefcd4729206d2e17f557e7a918de9b6d8`

`Author: Sasha Levin <sasha.levin@oracle.com>`

`Date:   Tue May 5 12:39:05 2015 -0400`

`Linux 3.18.13`

`Signed-off-by: Sasha Levin <sasha.levin@oracle.com>`

`commit 43f497a2035f3d4a2f766d20827c68e0437cdd58`

`Author: Sasha Levin <sasha.levin@oracle.com>`

`Date:   Mon Apr 20 15:48:02 2015 -0400`

`Linux 3.18.12`

`Signed-off-by: Sasha Levin <sasha.levin@oracle.com>`

`commit f154a14e3efa547025d014d0a3f29396f03b1f74`

`Author: Sasha Levin <sasha.levin@oracle.com>`

`Date:   Fri Apr 3 22:46:37 2015 -0400`

`Linux 3.18.11`

`Signed-off-by: Sasha Levin <sasha.levin@oracle.com>`

`commit 96e199f1751e707a7a8c04d9b079f84df2e0d4ff`

`Author: Sasha Levin <sasha.levin@oracle.com>`

`Date:   Mon Mar 23 21:05:12 2015 -0400`

`Linux 3.18.10`

`Signed-off-by: Sasha Levin <sasha.levin@oracle.com>`

`...`

检查日志，找到你感兴趣的内核版本。寻找一个将 `Makefile` 中的版本设置为你所寻找版本的变更。使用复制粘贴记下此提交指示的哈希编号（对应的哈希位于内核版本行上方，而非下方）。将该哈希编号保存在某个文本文件中，因为我们还没完成。这标识了你内核版本变更的开始。示例版本 3.18.11 的提交哈希编号是：

`commit f154a14e3efa547025d014d0a3f29396f03b1f74`

再次检查 `Makefile` 的 git 日志，但找到下一个更高版本的 `Makefile` 变更。如果我们寻找的是 3.18.11，那么就寻找一个将版本设置为 3.18.12 的 `Makefile` 提交。使用复制粘贴将该提交哈希编号保存为哈希编号 2。在前面的示例中，它是这个哈希编号：

`commit 43f497a2035f3d4a2f766d20827c68e0437cdd58`

这第二个哈希实际上是我们想要的那个提交之后的一个提交。在这两个提交之间，很可能有其他源文件发生了变更。所以现在，我们必须检查这两个特定提交之间的所有变更。在这里，你必须替换粘贴进来的提交哈希一和哈希二，用两个点分隔它们。为了简化接下来的示例，我假设哈希编号是 00000000a 和 00000000b：

`$ git log 00000000a..00000000b | less`

这将为你提供这两个提交之间的变更提交历史。你想要的是紧接在提交哈希编号 2 之前的那个提交的哈希。这将为你提供你所寻找的内核版本所做的最后一个提交。以下是一个示例，感兴趣的哈希已加下划线：

`commit 43f497a2035f3d4a2f766d20827c68e0437cdd58`

`Author: Sasha Levin <sasha.levin@oracle.com>`

`Date:   Mon Apr 20 15:48:02 2015 -0400`

`Linux 3.18.12`

`Signed-off-by: Sasha Levin <sasha.levin@oracle.com>`

`commit bc9432581714eba5708f5187fb7fdd05a82adf09`

`Author: Ameya Palande <2ameya@gmail.com>`

`Date:   Thu Feb 26 12:05:51 2015 -0800`

`mfd: kempld-core: Fix callback return value check`

`[ Upstream commit c8648508ebfc597058d2cd00b6c539110264a167 ]`

`On success, callback function returns 0\. So invert the if condition`

`check so that we can break out of loop.`

`Cc: stable@vger.kernel.org`

`Signed-off-by: Ameya Palande <2ameya@gmail.com>`

`Signed-off-by: Lee Jones <lee.jones@linaro.org>`

`Signed-off-by: Sasha Levin <sasha.levin@oracle.com>`

`commit 5f40212836297e746896c107accdcd31d14f3165`

`Author: Markos Chandras <markos.chandras@imgtec.com>`

`Date:   Thu Mar 19 10:28:14 2015 +0000`

`net: ethernet: pcnet32: Setup the SRAM and NOUFLO on Am79C97{3, 5}`

`[ Upstream commit 87f966d97b89774162df04d2106c6350c8fe4cb3 ]`

`On a MIPS Malta board, tons of fifo underflow errors have been observed`

`when using u-boot as bootloader instead of YAMON. The reason for that`

`...`

此示例中加下划线的哈希行代表在切换到内核版本 3.18.12 之前提交的最后一个变更。这使其成为我们目标版本 3.18.11 中包含的最后一个变更。复制该哈希编号并将其粘贴到 `git checkout` 命令中，如下所示：

`$ git checkout bc9432581714eba5708f5187fb7fdd05a82adf09`

`M     include/uapi/linux/netfilter/xt_CONNMARK.h`

`M     include/uapi/linux/netfilter/xt_DSCP.h`

`M     include/uapi/linux/netfilter/xt_MARK.h`

`M     include/uapi/linux/netfilter/xt_RATEEST.h`

`M     include/uapi/linux/netfilter/xt_TCPMSS.h`

`M     include/uapi/linux/netfilter_ipv4/ipt_ECN.h`

`M     include/uapi/linux/netfilter_ipv4/ipt_TTL.h`

`M     include/uapi/linux/netfilter_ipv6/ip6t_HL.h`

`M     net/netfilter/xt_DSCP.c`

`M     net/netfilter/xt_HL.c`

`M     net/netfilter/xt_RATEEST.c`

`M     net/netfilter/xt_TCPMSS.c`

`M     tools/testing/selftests/rcutorture/configs/rcu/v3.12/P7-4-T-NH-SD-SMP-HP`

注意

正在检出 'bc9432581714eba5708f5187fb7fdd05a82adf09'。

你可以四处查看、进行实验性更改并提交它们，并且你可以通过执行另一次检出，在此状态下丢弃你创建的任何提交，而不会影响任何分支。

如果你想创建一个新分支来保留你创建的提交，你可以（现在或以后）通过再次使用带有 `-b` 参数的 `checkout` 命令来这样做。以下是一个示例：

`git checkout -b new_branch_name`

`HEAD is now at bc94325... mfd: kempld-core: Fix callback return value check`

`$`

现在是检查检出的好时机，通过查看 `Makefile` 来确认版本号是否匹配。你也可以使用 `make` 命令进行检查：

`$ make kernelversion`

`3.18.11`

如果你犯了错误需要重复此过程，你需要先重置 git。通过先检出分支名称来做到这一点，然后再重新开始：

`$ git checkout rpi-3.18.y`

## 总结

本章详细介绍了在树莓派 2 上安装新内核的步骤。虽然这对于安装 pispy 是必要的，但它也为编译其他内核模块（甚至可能包括你自己创建的一些模块）打开了大门。

以下是你在本章中学到的一些内容：

如何检出内核源代码，甚至是特定内核版本。  
如何准备和构建内核。  
如何构建和安装模块。  
如何用新内核替换旧内核。  
如何配置 Linux 使其在启动时自动加载内核模块。

因为你耐心地完成了这个过程，我们将在下一章将注意力转向 pispy。

