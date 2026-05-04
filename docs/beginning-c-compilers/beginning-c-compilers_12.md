# 12. GMP（GNU 多精度算术库）

GNU 多精度算术库（GMP）是一个免费的高精度算术库，用于处理有符号整数、有理数和浮点数。实际上，其精度仅受使用该库的计算机可用内存的限制。

它拥有丰富的功能集和直观的接口，主要用于密码学应用与研究、互联网相关应用、计算机代数系统（符号处理）以及计算代数研究。

该库经过精心设计，可为小型和大型操作数提供最佳性能。这是通过使用完整字作为基本算术类型、快速算法以及针对多种处理器最常见的内部循环类型的高度优化的汇编代码来实现的。

GMP 会持续更新和维护。大约每隔一年发布一个新版本。其官方网站是 [`​gmplib.​org`](http://gmplib.org)。详细的在线帮助可在 [31] 中找到。撰写本文时的当前版本是 6.2.1（2023 年 3 月）。

该库主要面向类 Unix 系统，例如 GNU/Linux、Solaris、HP-UX、Mac OS X/Darwin、BSD、AIX 等。它也可以在 32 位和 64 位模式的 Windows 系统上运行。

从版本 6 开始，GMP 采用双重许可证分发：GNU LGPL v3 和 GNU GPL v2。这意味着该库可以自由使用、分发和改进，也可以转让给第三方，以及链接该库的二进制代码。仅在与专有程序结合使用时才有限制。Waterloo Maple Inc. 公司出品的最佳计算机代数系统（数学软件包）之一 Maple，在其整数长算术中使用了 GMP（[www.​maplesoft.​com/​support/​help/​Maple/​view.​aspx?​path=​copyright](http://www.maplesoft.com/support/help/Maple/view.aspx%253Fpath%253Dcopyright)，[www.​maplesoft.​com/​support/​downloads/​GMP.​html](http://www.maplesoft.com/support/downloads/GMP.html)）。

该库包含以下几类函数：

1.  用于处理有符号整数的高级算术函数，前缀为 *mpz_*：大约有 150 个。对应的类型是 *mpz_t*。

2.  前缀为 *mpq_* 的高级有理数算术函数：对应的类型是 *mpq_t*。此类函数约有 35 个，但有符号整数算术函数也可以分别用于分子和分母。

3.  前缀为 *mpf_* 的高级浮点数算术函数：对应的类型是 *mpf_t*。此类包含约 70 个函数。如果标准 C/C++ *double* 类型的精度不够，则应使用 GMP 的这一类函数。强烈建议新项目使用 MPFR 库，它是 GMP 向 *mpf* 方向的重要扩展。

4.  针对上述所有函数类别的基于 C++ 类的接口：当然，C 语言中的函数和类型可以直接在 C++ 中使用。

5.  用于处理自然数的快速底层函数，前缀为 *mpn_*：对应的类型是像 *mp_limb_t* 这样的值数组。这些函数被前面类别的函数所使用，但也可以直接在时间关键的用户应用程序中使用。它们使用起来不那么容易；内存管理未实现——调用这些函数的一方必须自行负责为返回值分配足够的内存。此类函数将输入参数作为一对参数接收，该对参数由一个指向最低有效字的指针和一个指示参数由多少个字组成（其大小）的整数组成。此类约有 60 个函数。

6.  各种辅助函数：用于准备工作空间、生成随机数的函数。

GMP 库的函数（除少数例外）具有可重入属性并且是线程安全的，这使其可用于多线程（并行）应用程序。详情请参阅该库用户手册的第 3.7 节。

## 12.1 构建

由于该库在效率最关键的操作中积极使用汇编插入，因此 GMP 库应在目标机器（即计划使用它的机器）上编译以获得最佳性能，因为汇编语言高度依赖于特定平台。特别是，对于运行时间较长或使用极大数字的应用程序，从 *tune* 目录构建并运行 *tuneup* 实用程序可能非常有用。例如，命令序列

```
cd tune
make tuneup
./tuneup
```

会生成一个更特定于本地机器的参数头文件 *gmp-mparam.h*。之后，必须重新编译库代码。*tuneup* 有一个有用的选项 *’-f* *NNN’*，可以在处理极大数字时使用，在这种情况下，*tuneup* 应该使用较大的 *NNN* 值运行。

在 Windows 下，可以使用 GCC 和 GNU 构建工具的多个移植版本来构建 GMP。这些是 Cygwin、DJGPP 和 MinGW。我们不考虑 Cygwin，因为它过于庞大且多了一层；DJGPP 也过于陈旧，因为它只支持 MS-DOS 和 32 位 Windows。

使用 MinGW 构建

```
E:\Users>mingw81
```

```
E:\Users>set PATH=E:\Programs\msys\bin;%PATH%
```

或

```
E:\Users>msys[.bat]
```

```
E:\Users>bash
```

```
bash-3.1$ cd G:\Users
```

```
bash-3.1$ ls
gmp-6.2.1.tar.xz
```

解压归档文件 *gmp-6.2.1.tar.xz* 并切换到新创建的目录 *gmp-6.2.1*：

```
bash-3.1$ tar xJf gmp-6.2.1.tar.xz && cd gmp-6.2.1
```

现在运行 *configure* 脚本，并带上 *’--* *enable* *-* *cxx* *’* 选项以支持 C++ 接口：

```
bash-3.1$ ./configure --enable-cxx
. . .
configure: summary of build options:
Version:           GNU MP 6.2.1
Host type:         nehalem-pc-mingw32
ABI:               64
Install prefix:    /usr/local
Compiler:          gcc
Static libraries:  yes
Shared libraries:  no
```

现在是启动构建过程的时候了：

```
bash-3.1$ make
```

在构建过程成功完成后，GMP 开发者强烈建议您运行命令

```
bash-3.1$ make check
```

如果该命令失败，或者您关心 GMP 的性能，则需要阅读手册中“安装 GMP”一章的完整说明。

您不应跳过“make check”部分；GMP 源代码被错误编译的风险不幸地相当高。如果确实如此，“make check”很可能会触发编译器引入的错误。



```
. . .
make  check-TESTS
make[4]: 进入目录“/g/Users/gmp-6.2.1/tests”
make[5]: 进入目录“/g/Users/gmp-6.2.1/tests”
PASS: t-bswap.exe         PASS: t-modlinv.exe
PASS: t-constants.exe     PASS: t-popc.exe
PASS: t-count_zeros.exe   PASS: t-parity.exe
PASS: t-hightomask.exe    PASS: t-sub.exe
=================================================================
GNU MP 6.2.1 测试套件摘要
=================================================================
# 总计: 8
# 通过:  8
# 跳过:  0
# 预期失败: 0
# 失败:  0
# 意外通过: 0
# 错误: 0
=================================================================
. . .
make  check-TESTS
make[4]: 进入目录“/g/Users/gmp-6.2.1/tests/mpn”
make[5]: 进入目录“/g/Users/gmp-6.2.1/tests/mpn”
PASS: t-asmtype.exe      PASS: t-toom2-sqr.exe
PASS: t-aors_1.exe       PASS: t-toom3-sqr.exe
PASS: t-divrem_1.exe     PASS: t-toom4-sqr.exe
PASS: t-mod_1.exe        PASS: t-toom6-sqr.exe
PASS: t-fat.exe          PASS: t-toom8-sqr.exe
PASS: t-get_d.exe        PASS: t-div.exe
PASS: t-instrument.exe   PASS: t-mul.exe
PASS: t-iord_u.exe       PASS: t-mullo.exe
PASS: t-mp_bases.exe     PASS: t-sqrlo.exe
PASS: t-perfsqr.exe      PASS: t-mulmod_bnm1.exe
PASS: t-scan.exe         PASS: t-sqrmod_bnm1.exe
PASS: logic.exe          PASS: t-mulmid.exe
PASS: t-toom22.exe       PASS: t-hgcd.exe
PASS: t-toom32.exe       PASS: t-hgcd_appr.exe
PASS: t-toom33.exe       PASS: t-matrix22.exe
PASS: t-toom42.exe       PASS: t-invert.exe
PASS: t-toom43.exe       PASS: t-bdiv.exe
PASS: t-toom44.exe       PASS: t-fib2m.exe
PASS: t-toom52.exe       PASS: t-broot.exe
PASS: t-toom53.exe       PASS: t-brootinv.exe
PASS: t-toom54.exe       PASS: t-minvert.exe
PASS: t-toom62.exe       PASS: t-sizeinbase.exe
PASS: t-toom63.exe       PASS: t-gcd_11.exe
PASS: t-toom6h.exe       PASS: t-gcd_22.exe
PASS: t-toom8h.exe       PASS: t-gcdext_1.exe
=================================================================
GNU MP 6.2.1 测试套件摘要
=================================================================
# 总计: 50
# 通过:  50
# 跳过:  0
# 预期失败: 0
# 失败:  0
# 意外通过: 0
# 错误: 0
=================================================================
. . .
make  check-TESTS
make[4]: 进入目录“/g/Users/gmp-6.2.1/tests/mpz”
make[5]: 进入目录“/g/Users/gmp-6.2.1/tests/mpz”
PASS: reuse.exe        PASS: t-get_d_2exp.exe
PASS: t-addsub.exe     PASS: t-get_si.exe
PASS: t-cmp.exe        PASS: t-set_d.exe
PASS: t-mul.exe        PASS: t-set_si.exe
PASS: t-mul_i.exe      PASS: t-lucm.exe
PASS: t-tdiv.exe       PASS: t-fac_ui.exe
PASS: t-tdiv_ui.exe    PASS: t-mfac_uiui.exe
PASS: t-fdiv.exe       PASS: t-primorial_ui.exe
PASS: t-fdiv_ui.exe    PASS: t-fib_ui.exe
PASS: t-cdiv_ui.exe    PASS: t-lucnum_ui.exe
PASS: t-gcd.exe        PASS: t-scan.exe
PASS: t-gcd_ui.exe     PASS: t-fits.exe
PASS: t-lcm.exe        PASS: t-divis.exe
PASS: t-invert.exe     PASS: t-divis_2exp.exe
PASS: dive.exe         PASS: t-cong.exe
PASS: dive_ui.exe      PASS: t-cong_2exp.exe
PASS: t-sqrtrem.exe    PASS: t-sizeinbase.exe
PASS: convert.exe      PASS: t-set_str.exe
PASS: io.exe           PASS: t-aorsmul.exe
PASS: t-inp_str.exe    PASS: t-cmp_d.exe
PASS: logic.exe        PASS: t-cmp_si.exe
PASS: t-bit.exe        PASS: t-hamdist.exe
PASS: t-powm.exe       PASS: t-oddeven.exe
PASS: t-powm_ui.exe    PASS: t-popcount.exe
PASS: t-pow.exe        PASS: t-set_f.exe
PASS: t-div_2exp.exe   PASS: t-io_raw.exe
PASS: t-root.exe       PASS: t-import.exe
PASS: t-perfsqr.exe    PASS: t-export.exe
PASS: t-perfpow.exe    PASS: t-pprime_p.exe
PASS: t-jac.exe        PASS: t-nextprime.exe
PASS: t-bin.exe        PASS: t-remove.exe
PASS: t-get_d.exe      PASS: t-limbs.exe
=================================================================
GNU MP 6.2.1 测试套件摘要
=================================================================
# 总计: 64
# 通过:  64
# 跳过:  0
# 预期失败: 0
# 失败:  0
# 意外通过: 0
# 错误: 0
=================================================================
. . .
make  check-TESTS
make[4]: 进入目录“/g/Users/gmp-6.2.1/tests/mpq”
make[5]: 进入目录“/g/Users/gmp-6.2.1/tests/mpq”
PASS: t-aors.exe      PASS: t-inv.exe
PASS: t-cmp.exe       PASS: t-md_2exp.exe
PASS: t-cmp_ui.exe    PASS: t-set_f.exe
PASS: t-cmp_si.exe    PASS: t-set_str.exe
PASS: t-equal.exe     PASS: io.exe
PASS: t-get_d.exe     PASS: reuse.exe
PASS: t-get_str.exe   PASS: t-cmp_z.exe
PASS: t-inp_str.exe
=================================================================
GNU MP 6.2.1 测试套件摘要
=================================================================
# 总计: 15
# 通过:  15
# 跳过:  0
# 预期失败: 0
# 失败:  0
# 意外通过: 0
# 错误: 0
=================================================================
. . .
make  check-TESTS
make[4]: 进入目录“/g/Users/gmp-6.2.1/tests/mpf”
make[5]: 进入目录“/g/Users/gmp-6.2.1/tests/mpf”
PASS: t-dm2exp.exe       PASS: t-get_si.exe
PASS: t-conv.exe         PASS: t-get_ui.exe
PASS: t-add.exe          PASS: t-gsprec.exe
PASS: t-sub.exe          PASS: t-inp_str.exe
PASS: t-sqrt.exe         PASS: t-int_p.exe
PASS: t-sqrt_ui.exe      PASS: t-mul_ui.exe
PASS: t-muldiv.exe       PASS: t-set.exe
PASS: reuse.exe          PASS: t-set_q.exe
PASS: t-cmp_d.exe        PASS: t-set_si.exe
PASS: t-cmp_si.exe       PASS: t-set_ui.exe
PASS: t-div.exe          PASS: t-trunc.exe
PASS: t-fits.exe         PASS: t-ui_div.exe
PASS: t-get_d.exe        PASS: t-eq.exe
PASS: t-get_d_2exp.exe   PASS: t-pow_ui.exe
=================================================================
GNU MP 6.2.1 测试套件摘要
=================================================================
# 总计: 28
# 通过:  28
# 跳过:  0
# 预期失败: 0
# 失败:  0
# 意外通过: 0
# 错误: 0
=================================================================
. . .
make  check-TESTS
make[4]: 进入目录“/g/Users/gmp-6.2.1/tests/rand”
make[5]: 进入目录“/g/Users/gmp-6.2.1/tests/rand”
PASS: t-iset.exe     PASS: t-urbui.exe
PASS: t-lc2exp.exe   PASS: t-urmui.exe
PASS: t-mt.exe       PASS: t-urndmm.exe
PASS: t-rand.exe
=================================================================
GNU MP 6.2.1 测试套件摘要
=================================================================
# 总计: 7
# 通过:  7
# 跳过:  0
# 预期失败: 0
# 失败:  0
# 意外通过: 0
# 错误: 0
=================================================================
. . .
make  check-TESTS
make[4]: 进入目录“/g/Users/gmp-6.2.1/tests/misc”
make[5]: 进入目录“/g/Users/gmp-6.2.1/tests/misc”
PASS: t-printf.exe
PASS: t-scanf.exe
PASS: t-locale.exe
=================================================================
GNU MP 6.2.1 测试套件摘要
=================================================================
# 总计: 3
# 通过:  3
# 跳过:  0
# 预期失败: 0
# 失败:  0
# 意外通过: 0
# 错误: 0
=================================================================
. . .
make  check-TESTS
make[4]: 进入目录“/g/Users/gmp-6.2.1/tests/cxx”
make[5]: 进入目录“/g/Users/gmp-6.2.1/tests/cxx”
PASS: t-binary.exe     PASS: t-ops2f.exe
PASS: t-cast.exe       PASS: t-ops3.exe
PASS: t-cxx11.exe      PASS: t-ostream.exe
PASS: t-headers.exe    PASS: t-prec.exe
PASS: t-iostream.exe   PASS: t-ternary.exe
PASS: t-istream.exe    PASS: t-unary.exe
PASS: t-locale.exe     PASS: t-ops2z.exe
PASS: t-misc.exe       PASS: t-assign.exe
PASS: t-mix.exe        PASS: t-constr.exe
PASS: t-ops.exe        PASS: t-rand.exe
PASS: t-ops2qf.exe
PASS: t-do-exceptions-work-at-all-with-this-compiler.exe
=================================================================
GNU MP 6.2.1 测试套件摘要
=================================================================
# 总计: 22
# 通过:  22
# 跳过:  0
# 预期失败: 0
# 失败:  0
# 意外通过: 0
# 错误: 0
=================================================================
```



最后，安装构建好的库：

```
bash-3.1$ make install
```

```
. . .
make[2]: Entering directory ‘/g/Users/gmp-6.2.1’
make[3]: Entering directory ‘/g/Users/gmp-6.2.1’
/usr/bin/mkdir -p ’/usr/local/lib’
/bin/sh ./libtool   --mode=install /usr/bin/install -c   libgmp.la libgmpxx.la ’/usr/local/lib’
libtool: install: /usr/bin/install -c .libs/libgmp.lai /usr/local/lib/libgmp.la
libtool: install: /usr/bin/install -c .libs/libgmpxx.lai /usr/local/lib/libgmpxx.la
libtool: install: /usr/bin/install -c .libs/libgmp.a /usr/local/lib/libgmp.a
libtool: install: chmod 644 /usr/local/lib/libgmp.a
libtool: install: ranlib /usr/local/lib/libgmp.a
libtool: install: /usr/bin/install -c .libs/libgmpxx.a /usr/local/lib/libgmpxx.a
libtool: install: chmod 644 /usr/local/lib/libgmpxx.a
libtool: install: ranlib /usr/local/lib/libgmpxx.a
/usr/bin/mkdir -p ’/usr/local/include’
/usr/bin/install -c -m 644 gmp.h ’/usr/local/include’
/usr/bin/mkdir -p ’/usr/local/include’
/usr/bin/install -c -m 644 gmpxx.h ’/usr/local/include’
/usr/bin/mkdir -p ’/usr/local/lib/pkgconfig’
/usr/bin/install -c -m 644 gmp.pc gmpxx.pc ’/usr/local/lib/pkgconfig’
make  install-data-hook
make[4]: Entering directory ‘/g/Users/gmp-6.2.1’
+-------------------------------------------------------------+
| 注意：                                                      |
|                                                             |
| 如果您尚未运行 "make check"，我们强烈建议您运行它。         |
|                                                             |
| GMP 已由其作者仔细测试，但编译器经常发布时带有严重错误。    |
| GMP 倾向于探索编译器中有趣的角落，并且已在多次场合中发现   |
| 错误。                                                      |
|                                                             |
+-------------------------------------------------------------+
make[4]: Leaving directory ‘/g/Users/gmp-6.2.1’
make[3]: Leaving directory ‘/g/Users/gmp-6.2.1’
make[2]: Leaving directory ‘/g/Users/gmp-6.2.1’
make[1]: Leaving directory ‘/g/Users/gmp-6.2.1’
bash-3.1$
```

![](img/541640_1_En_12_Figa_HTML.png)

程序列表截图。它列出了多个文件夹和子文件夹，例如 bin、local、share、patches 和 s s l。local - include 文件夹下的文件是 g m p dot h 和 g m p x x dot h。

在 Windows 上，默认情况下 GMP 只能构建为静态库，但可以通过运行带有以下选项的 *configure* 脚本来构建 DLL：

```
./configure --disable-static --enable-shared
```

也就是说，Windows 静态库和动态链接库不能同时构建，因为 *gmp.h* 头文件中的某些导出指令必须不同。

现在让我们展示如何将 GMP 构建为动态链接库：

```
./configure --enable-cxx --disable-static --enable-shared
. . .
configure: summary of build options:
Version:           GNU MP 6.2.1
Host type:         nehalem-pc-mingw32
ABI:               64
Install prefix:    /usr/local
Compiler:          gcc
Static libraries:  no
Shared libraries:  yes
bash-3.1$
```

最后，安装构建好的 DLL 库：

```
bash-3.1$ make install
```

```
. . .
make[2]: Entering directory ‘/g/Users/gmp-6.2.1’
make[3]: Entering directory ‘/g/Users/gmp-6.2.1’
/usr/bin/mkdir -p ’/usr/local/lib’
/bin/sh ./libtool   --mode=install /usr/bin/install -c   libgmp.la libgmpxx.la ’/usr/local/lib’
libtool: install: /usr/bin/install -c .libs/libgmp.dll.a /usr/local/lib/libgmp.dll.a
libtool: install: base_file=‘basename libgmp.la‘
libtool: install:  dlpath=‘/bin/sh 2>&1 -c ’. .libs/’libgmp.la’i; echo libgmp-10.dll’‘
libtool: install:  dldir=/usr/local/lib/‘dirname ../bin/libgmp-10.dll‘
libtool: install:  test -d /usr/local/lib/../bin || mkdir -p /usr/local/lib/../bin
libtool: install:  /usr/bin/install -c .libs/libgmp-10.dll /usr/local/lib/../bin/libgmp-10.dll
libtool: install:  chmod a+x /usr/local/lib/../bin/libgmp-10.dll
libtool: install:  if test -n ’’ && test -n ’strip --strip-unneeded’; then eval ’strip --strip-unneeded /usr/local/lib/../bin/libgmp-10.dll’ || exit 0; fi
libtool: install: /usr/bin/install -c .libs/libgmp.lai /usr/local/lib/libgmp.la
libtool: install: /usr/bin/install -c .libs/libgmpxx.dll.a /usr/local/lib/libgmpxx.dll.a
libtool: install: base_file=‘basename libgmpxx.la‘
libtool: install:  dlpath=‘/bin/sh 2>&1 -c ’. .libs/’libgmpxx.la’i; echo libgmpxx-4.dll’‘
libtool: install:  dldir=/usr/local/lib/‘dirname ../bin/libgmpxx-4.dll‘
libtool: install:  test -d /usr/local/lib/../bin || mkdir -p /usr/local/lib/../bin
libtool: install:  /usr/bin/install -c .libs/libgmpxx-4.dll /usr/local/lib/../bin/libgmpxx-4.dll
libtool: install:  chmod a+x /usr/local/lib/../bin/libgmpxx-4.dll
libtool: install:  if test -n ’’ && test -n ’strip --strip-unneeded’; then eval ’strip --strip-unneeded /usr/local/lib/../bin/libgmpxx-4.dll’ || exit 0; fi
libtool: install: /usr/bin/install -c .libs/libgmpxx.lai /usr/local/lib/libgmpxx.la
/usr/bin/mkdir -p ’/usr/local/include’
/usr/bin/install -c -m 644 gmp.h ’/usr/local/include’
/usr/bin/mkdir -p ’/usr/local/include’
/usr/bin/install -c -m 644 gmpxx.h ’/usr/local/include’
/usr/bin/mkdir -p ’/usr/local/lib/pkgconfig’
/usr/bin/install -c -m 644 gmp.pc gmpxx.pc ’/usr/local/lib/pkgconfig’
make  install-data-hook
make[4]: Entering directory ‘/g/Users/gmp-6.2.1’
+-------------------------------------------------------------+
| 注意：                                                      |
|                                                             |
| 如果您尚未运行 "make check"，我们强烈建议您运行它。         |
|                                                             |
| GMP 已由其作者仔细测试，但编译器经常发布时带有严重错误。    |
| GMP 倾向于探索编译器中有趣的角落，并且已在多次场合中发现   |
| 错误。                                                      |
|                                                             |
+-------------------------------------------------------------+
make[4]: Leaving directory ‘/g/Users/gmp-6.2.1’
make[3]: Leaving directory ‘/g/Users/gmp-6.2.1’
make[2]: Leaving directory ‘/g/Users/gmp-6.2.1’
make[1]: Leaving directory ‘/g/Users/gmp-6.2.1’
bash-3.1$
```

![](img/541640_1_En_12_Figb_HTML.png)

程序列表截图。它列出了多个文件夹和子文件夹，例如 bin、local、share、patches 和 s s l。local - bin 文件夹下的文件是 bash d b、s h flags 等。

由 MinGW 编译器编译的 DLL 可以与 Microsoft C/C++ 编译器一起使用。Libtool 库工具不会创建 *.lib* 格式的库，但可以使用 Microsoft 的 *lib* 工具创建：

```
cd .libs
lib /def:libgmp-3.dll.def /out:libgmp-3.lib
```

您也可以对 *libgmpxx* 执行相同操作。

运行命令行并初始化 Microsoft C/C++ 编译器：


```
```
C:\Users\User>vc 64
*****************************************************************
** Visual Studio 2022 Developer Command Prompt v17.1.5
** Copyright (c) 2022 Microsoft Corporation
*****************************************************************
[vcvarsall.bat] Environment initialized for: ’x64’
```

切换到 *gmp-6.2.1\.libs* 子目录，该目录存放构成动态链接库的目标文件：

```
C:\Users\User>cd /d G:\Users\gmp-6.2.1\.libs
G:\Users\gmp-6.2.1\.libs>
```

查看该目录的内容：

```
G:\Users\gmp-6.2.1\.libs>dir
Volume in drive G has no label.
Volume Serial Number is FAEC-928D
Directory of G:\Users\gmp-6.2.1\.libs
04/08/2023  01:10 AM              .
04/08/2023  01:10 AM              ..
04/08/2023  01:08 AM             1,384 assert.o
04/08/2023  01:08 AM             1,100 compat.o
04/08/2023  01:08 AM             1,240 errno.o
04/08/2023  01:08 AM             1,123 extract-dbl.o
04/08/2023  01:08 AM               912 invalid.o
04/08/2023  01:10 AM           671,944 libgmp-10.dll
04/08/2023  01:10 AM            16,660 libgmp-3.dll.def
04/08/2023  01:10 AM           385,280 libgmp.dll.a
04/08/2023  01:10 AM               878 libgmp.la
04/08/2023  01:10 AM               886 libgmp.lai
04/08/2023  01:10 AM             6,538 libgmpxx-3.dll.def
04/08/2023  01:10 AM            81,492 libgmpxx-4.dll
04/08/2023  01:10 AM            71,872 libgmpxx.dll.a
04/08/2023  01:10 AM               914 libgmpxx.la
04/08/2023  01:10 AM               918 libgmpxx.lai
04/08/2023  01:08 AM             1,929 memory.o
04/08/2023  01:08 AM               815 mp_bpl.o
04/08/2023  01:08 AM               450 mp_clz_tab.o
04/08/2023  01:08 AM             1,162 mp_dv_tab.o
04/08/2023  01:09 AM             1,681 mp_get_fns.o
04/08/2023  01:08 AM               813 mp_minv_tab.o
04/08/2023  01:09 AM             2,523 mp_set_fns.o
04/08/2023  01:09 AM             1,714 nextprime.o
04/08/2023  01:09 AM             3,160 primesieve.o
04/08/2023  01:09 AM             1,591 tal-reent.o
04/08/2023  01:09 AM               692 version.o
26 File(s)      1,259,671 bytes
2 Dir(s)   3,459,497,984 bytes free
G:\Users\gmp-6.2.1\.libs>
```

现在调用 *lib* 工具来生成 *.lib* 文件：

```
G:\Users\gmp-6.2.1\.libs>lib /def:libgmp-3.dll.def /out:libgmp-3.lib
Microsoft (R) Library Manager Version 14.31.31107.0
Copyright (C) Microsoft Corporation.  All rights reserved.
LINK : warning LNK4068: /MACHINE not specified; defaulting to X64
Creating library libgmp-3.lib and object libgmp-3.exp
```

```
G:\Users\gmp-6.2.1\.libs>lib /def:libgmpxx-3.dll.def /out:libgmpxx-3.lib
Microsoft (R) Library Manager Version 14.31.31107.0
Copyright (C) Microsoft Corporation.  All rights reserved.
LINK : warning LNK4068: /MACHINE not specified; defaulting to X64
Creating library libgmpxx-3.lib and object libgmpxx-3.exp
```

再次查看目录内容，确认所需文件已出现：

```
G:\Users\gmp-6.2.1\.libs>dir
Volume in drive G has no label.
Volume Serial Number is FAEC-928D
Directory of G:\Users\gmp-6.2.1\.libs
04/08/2023  02:43 AM              .
04/08/2023  02:43 AM              ..
04/08/2023  01:08 AM             1,384 assert.o
04/08/2023  01:08 AM             1,100 compat.o
04/08/2023  01:08 AM             1,240 errno.o
04/08/2023  01:08 AM             1,123 extract-dbl.o
04/08/2023  01:08 AM               912 invalid.o
04/08/2023  01:10 AM           671,944 libgmp-10.dll
04/08/2023  01:10 AM            16,660 libgmp-3.dll.def
04/08/2023  02:41 AM            77,641 libgmp-3.exp
04/08/2023  02:41 AM           130,122 libgmp-3.lib
04/08/2023  01:10 AM           385,280 libgmp.dll.a
04/08/2023  01:10 AM               878 libgmp.la
04/08/2023  01:10 AM               886 libgmp.lai
04/08/2023  01:10 AM             6,538 libgmpxx-3.dll.def
04/08/2023  02:43 AM            23,097 libgmpxx-3.exp
04/08/2023  02:43 AM            29,040 libgmpxx-3.lib
04/08/2023  01:10 AM            81,492 libgmpxx-4.dll
04/08/2023  01:10 AM            71,872 libgmpxx.dll.a
04/08/2023  01:10 AM               914 libgmpxx.la
04/08/2023  01:10 AM               918 libgmpxx.lai
04/08/2023  01:08 AM             1,929 memory.o
04/08/2023  01:08 AM               815 mp_bpl.o
04/08/2023  01:08 AM               450 mp_clz_tab.o
04/08/2023  01:08 AM             1,162 mp_dv_tab.o
04/08/2023  01:09 AM             1,681 mp_get_fns.o
04/08/2023  01:08 AM               813 mp_minv_tab.o
04/08/2023  01:09 AM             2,523 mp_set_fns.o
04/08/2023  01:09 AM             1,714 nextprime.o
04/08/2023  01:09 AM             3,160 primesieve.o
04/08/2023  01:09 AM             1,591 tal-reent.o
04/08/2023  01:09 AM               692 version.o
30 File(s)      1,519,571 bytes
2 Dir(s)   3,459,022,848 bytes free
G:\Users\gmp-6.2.1\.libs>
```

文件 *libgmp-3.lib* 和 *libgmpxx-3.lib* 应复制到目录 *Programs\msys\local\lib* 中。

此外，还有所谓的 *mini-gmp*，它是 *mpn* 和 *mpz* GMP 接口的紧凑实现。当需要处理不适合机器字长的数字，但又无需对超大数字进行高效运算时，可以使用它。应用程序可以轻松使用具有 GMP 兼容接口的 *mini-gmp*。你也可以将应用程序有条件地链接到 GMP，并将 *mini-gmp* 作为备用选项——用于因某种原因 GMP 不可用或不希望将其作为依赖项的情况。在处理由几百位表示的数字时，*mini-gmp* 的性能至少比 GMP 慢十倍。*mini-gmp* 中没有渐近快速算法，因此在处理超大数字时，*mini-gmp* 比 GMP 慢多个数量级。

支持的 GMP 接口子集在 *mini-gmp.h* 头文件中声明。函数实现与相应的 GMP 函数完全兼容，但存在少数例外：

*mpz_set_str*、*mpz_init_set_str*、*mpz_get_str*、`mpz_out_str` 和 *mpz_sizeinbase* 仅支持基数 <= 36；*mpz_export* 和 *mpz_import* 仅支持 *NAILS* = 0。

由 *mp_set_memory_functions* 函数注册的 *REALLOC_FUNC* 和 *FREE_FUNC* 函数在相应参数中不会收到正确的已分配内存块大小。*mini-gmp* 对于这些很少使用的参数始终传递 null。

*mini-gmp* 实现由单个 *mini-gmp.c* 文件组成，无需安装。你可以使用 `#include "mini-gmp.c"` 指令（可能会遇到宏和函数定义的一些问题），或者包含 `#include "mini-gmp.h"` 头文件，并将 *mini-gmp.c* 添加到单独编译单元列表中。
```


### 12.1.1 GNU MPFR 库

GNU MPFR 库（MPFR）是一个用 C 语言编写的库，用于进行舍入正确的任意精度浮点数计算。MPFR 基于 GMP 库，并由 INRIA 资源（[www.​inria.​fr](http://www.inria.fr)）长期维护；当前的主要开发者分别来自 LORIA（法国南锡）和 LIP（法国里昂）实验室的 Caramel 和 AriC 项目。

该库的主要目标是提供一个高效且用户友好的高精度浮点数计算库。该库采用了 ANSI/IEEE-754 标准中关于 53 位有效位双精度浮点运算的有用思想。

MPFR 是一个自由库，根据 GNU 宽通用公共许可证（GNU Lesser GPL, GNU LGPL, [www.​gnu.​org/​copyleft/​lesser.​html](http://www.gnu.org/copyleft/lesser.html)）第 3 版或更高版本（对于 2.4.x 之前的 MPFR 版本，为 2.1 或更高版本）发布。该许可证保证了分发和修改 MPFR 库的自由，并且对所有人免费提供。与通用公共许可证不同，LGPL 允许商业应用程序开发者使用 MPFR 库。

该库被许多自由和商业软件广泛使用，包括 GCC（GNU 编译器集合）、FLINT（数论快速库）、MATLAB 的多精度计算工具箱，以及自版本 11 起（通过 RS 库）的领先数学软件包之一 Waterloo Maple。

有许多用于 MPFR 的 C++ 接口：MPFRCPP、MPFR C++ 封装器、*mpfr::real* 类，以及同时用于 GMP 和 MPFR 的 *gmpfrxx* C++ 接口。著名的 Boost 库在其任意精度库中包含了 MPFR 接口。另请注意 RandomLib MPFR 接口（C++ 类）。

还有用于 Eiffel、R、Perl（Math::MPFR）、Python 和 LISP 语言的接口。函数式编程语言 Ursala 和 Racket 语言也有 MPFR 接口。

此外，Python 提供了 GMP、MPFR 和 MPC 的绑定（*gmpy2*），Haskell 提供了 MPFR 的绑定（*hmpfr*），Ruby 提供了 GMP 和 MPFR 的绑定，Ada 提供了 GMP 和 MPFR 的绑定，Java 提供了 MPFR 的绑定。

这些资源的链接可以在该库的网站上找到。库文档可以在 [32] 中找到。

官方网站是 [www.​mpfr.​org](http://www.mpfr.org)。该库的构建按照标准方案进行，与 GMP 类似。

## 12.2 示例：计算 10 000 000!

作为使用 GMP 库的一个示例，我们采用一个最简单的程序，以直接（非递归）方式计算 10000000!：依次乘以直到 10000000 的下一个整数。

![$$\displaystyle \begin{aligned} 10000000! = 1\cdot2\cdot3\cdots 10000000\. \end{aligned}$$](img/541640_1_En_12_Chapter_TeX_Equa.png)

注意

再次强调，我们强烈建议您在用于计算的同一台机器上重新构建 GMP 库，以获得最佳计算性能。

通过包含 *<chrono>* 头文件，我们启用了时间操作工具。毫无疑问，10000000! 的计算时间令人关注。以下代码片段

```
steady_clock::time_point start = steady_clock::now();
for (int i=2; i<=N; ++i)
fact *= i;
steady_clock::time_point end = steady_clock::now();
```

固定了计算的起点和终点。然后，它们的差值以合适的格式给出；在本例中，结果以秒为单位。要以微秒或纳秒为单位获取结果，可以在代码中包含以下行：

```
cout (end - start).count() << "mcs\n";
```

以及

```
cout (end - start).count() << "ns\n";
```

以下是完整的程序代码：

/*

g++ ’10000000!.cpp’ -I/local/include -L/local/lib -o ’10000000!.exe’ -lgmp -lgmpxx -std=c++11

将 libgmp-10.dll 和 libgmpxx-4.dll 放在 10000000!.exe 所在的文件夹中

*/

#include <iostream>

#include <chrono>

#include <gmpxx.h>

using namespace std;

using namespace std::chrono;

const int N = 10000000;

int main(){

mpz_class fact = 1;

steady_clock::time_point start = steady_clock::now();

for (int i=2; i<=N; ++i)

fact *= i;

steady_clock::time_point end = steady_clock::now();

cout << "计算耗时：" << endl;

cout << duration_cast<seconds>(end - start).count() << "s\n";

cout << N << "! = " << fact.get_str(10) << "\n";

return 0;

} 在我们的案例中，我们使用 MinGW 编译器版本 4.8.1（以强调即使不是该编译器的最新版本也具有相关性）编译了代码，因此我们使用了 *-std=c++11* 选项。对于该编译器的更新版本，通常不需要此选项，可以省略：

```
$ g++ ’10000000!.cpp’ -I/local/include -L/local/lib -o ’10000000!.exe’ -lgmp -lgmpxx -std=c++11
```

程序运行需要动态库 *libgmp-10.dll* 和 *libgmpxx-4.dll*。要么将这些文件所在的目录添加到您的 PATH 变量中，要么将这些文件放在您的可执行文件旁边。

由于 10,000,000! 是一个非常大的数字，我们不建议以通常的方式运行程序，直接将结果显示在屏幕上。相反，最好使用以下命令将输出重定向到一个文件：

```
$ ./’10000000!.exe’ > ’10000000!.txt’
```

一段时间后（取决于您计算机的性能），当前目录中将创建一个大小约为 64 MB 的 10000000!.txt 文件。我们文件的前四行包含以秒、微秒和纳秒为单位的计算时间行（我们添加了微秒和纳秒的输出）。要仅显示这些行，您需要给出命令：

```
$ head -4 ’10000000!.txt’
计算耗时：
14990s
14990356164mcs
14990356164858ns
```

如此长的（近 4 小时）计算时间是因为我们在华硕 N56VJ 笔记本电脑（Intel64 Family 6 Model 58 Stepping 9 GenuineIntel 2401 Mhz, 16 GB RAM）上使用 64 位 Windows 8 操作系统进行的计算。在更现代的机器上，计算时间会显著降低。

## 12.3 结论

在本章中，我们展示了如何使用 MSYS 和 MinGW 构建非常流行的 GNU 多精度库（GMP）以处理非常大的数字，并给出了使用建议。我们再次强调，建议您在目标机器上构建此库，特别是当您打算在该特定机器上执行计算时。作为使用此库的示例，我们给出了一个 C++ 程序的源代码，该程序计算 10,000,000!（一千万的阶乘）。



