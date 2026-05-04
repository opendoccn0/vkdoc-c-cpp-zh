# 3. 使用重要工具练习 C 语言编程

在第 2 章“强大 C 语言结构快速复习”中，你通过使用 C 语言编程结构，练习了函数、数组、结构体和联合体等重要概念。在本章中，你将学习用于处理性能、可靠性、安全性和调试问题的重要编程工具。具体来说，你将使用 `gcc`、`gdb`、`gcov` 和 `valgrind` 工具来执行重要的编程活动。

你将首先理解编译和链接活动在提升程序运行时代码性能、可靠性、安全性以及处理运行时错误方面的作用。你将开始探索重要的 `gcc` 相关选项，用于执行性能、可靠性、安全性和调试活动。除了编译选项，你还将学习如何使用重要的链接选项，例如静态链接和动态链接，来处理代码大小和加快执行速度相关的任务。

接下来，你将探索重要的 `gcc` 选项和 `valgrind` 内存工具，以快速识别所有可能的运行时内存访问相关错误，例如无效的内存读写操作和动态内存分配相关的编程错误。然后，你将学习如何使用 `gcc` 和 `gcov` 工具进行应用程序代码剖析，以识别代码的热点、不可达代码、频繁使用的函数等。最后，你将重点学习如何使用 `gcc` 和 `gdb` 工具处理各种程序运行时错误。具体来说，你将学习如何检查变量、函数、运行时栈内容和汇编代码。你将学习如何使用 `gdb` 快速处理运行时错误和应用程序崩溃。

主要来说，在本章中，我们将涵盖以下主题：

1.  用于提升编程技能的编译和链接技术

2.  内存访问错误处理技术与工具

3.  用于避免性能问题的代码覆盖率分析

4.  用于处理运行时错误的快速调试技术

## 用于提升编程技能的编译和链接技术

编译是将高级程序代码（例如 C、C++）转换为机器指令以准备运行时机器可执行文件的过程。简单来说，编译后的代码与机器级指令的虚拟地址以及包含代码中使用的变量和函数的符号名称及其虚拟地址的符号表相关联。在本书中，我们使用 `gcc` 工具进行编译活动。编译器的输出通常被称为目标文件。在编译过程中，诸如 `gcc` 之类的复杂编译工具通过构建代码流图来分析机器级（汇编）代码，以优化代码中的表达式、条件语句、循环和函数。此外，`gcc` 还有助于净化变量、指针和地址，以保护运行时代码、栈、动态内存和数据。

为了支持软件开发中的模块化，可以使用静态或动态链接方法将各个编译后的目标文件链接在一起，以创建一个完全可执行的文件。静态链接在编译时解析所有符号地址；因此，代码大小会增加，但有助于缩短执行时间。动态链接仅在运行时（执行时）动态加载所需的模块，从而减小代码大小。因此，动态链接可能会降低程序执行速度。在编译期间，开发人员可以根据需求选择静态或动态链接选项。在 Unix 或 Linux 操作系统平台上，编译并链接后待执行的文件被称为可执行与可链接格式（ELF）文件。在程序执行期间，相应的 ELF 文件将被加载到物理内存中。正如我们所观察到的，动态链接允许在运行时加载少量模块并与代码链接以执行；此过程有利于在有限的内存环境中运行代码。另一方面，它需要将外部模块加载到程序运行时环境的选项。在这些特定步骤中，攻击者试图将恶意代码作为外部模块引入并利用原始代码。因此，开发人员必须负责检查运行时环境并为程序执行定义合适的配置。



### 用于性能调优的 gcc 编译选项

编译工具（`gcc`）对代码优化非常有帮助。大多数开发者在编写代码时首先关注的是解决问题，很少考虑代码优化。然而，代码优化对于减小代码体积和/或缩短执行时间是必要的，它通过减少内存访问、避免冗余代码以及优化利用计算和内存资源来提升代码性能，从而缩短执行时间。在本章中，我们将使用 `gcc` 工具及其选项来优化代码。`gcc` 工具可以配合不同的优化级别使用，以提升代码在运行时的性能。例如，我们可以使用 `--opt_level=*n*` 来编译一个程序。这里的 *n* 表示优化级别（0、1、2、3）；级别越高表示代码优化程度越高，而 0 表示不进行优化。作为开发者，我们必须理解，当你选择更高的优化级别时，意味着编译器会做大量工作来优化代码。在大多数情况下，更高级别的优化会导致编译时间和代码体积增加。因此，有必要了解 `gcc` 优化级别的一些重要细节（[`https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html`](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)）：

*   **gcc -O0：** 为了便于调试代码，建议禁用代码优化；因此，开发者会使用此选项。

*   **gcc -Os：** 开发者使用此选项来最小化运行时汇编代码的体积。如果内存利用率是首要考虑因素，开发者可能会使用此选项。

*   **gcc -O1：** 开发者使用此选项来执行基本的代码优化任务，例如：
    *   优化公共局部和全局子表达式的执行

*   变量和常量传播

*   将循环不变表达式移出循环。

*   **gcc -O2：** 开发者使用此选项来执行 `-O1` 的代码优化，并执行以下操作：
    *   基本的循环优化，例如循环展开

*   内联函数展开

*   使用受保护的库函数源代码

*   汇编级指令重排序，以提升指令级并行性。

*   此优化选项有助于减小代码体积，并在缩短执行时间方面提升性能。

*   **gcc -O3：** 开发者使用此选项来执行 `-O2` 的代码优化，并执行以下操作：
    *   激进的循环优化。

*   支持循环迭代的并行化。

*   进行激进的函数级优化。

*   激进地对汇编级指令进行重排序，以提升代码执行的并行性。

*   此优化级别主要用于在缩短执行时间方面提升代码性能；然而，它可能会增加代码体积和编译时间。

接下来，让我们在下面的动手实践中练习使用 `gcc` 选项进行代码优化。

用于代码优化的 gcc 选项

1.  在此任务中，我们在 `optimization.c` 中执行以下活动：
    1.  我们使用保存在 `optimization.c` 中的以下代码来使用和测试 `gcc` 编译优化相关的益处。

2.  我们主要测试表达式和常量优化、内联函数展开以及循环优化相关技术。

3.  我们测试 `gcc -Os, -O1, -O2, -O3` 选项，并比较为测试 C 代码生成的汇编级指令的代码体积。

4.  我们使用 `gcc -S` 选项生成汇编级代码，以便检查和比较代码体积。

```
        #include
        #include
        ```

5.  以下函数只包含一行代码，编译器可以将此函数调用优化为内联函数。

```
        void ArrayInfo()
        {
        printf("访问数组元素");
        }
        ```

6.  以下函数包含算术表达式和循环不变表达式；这些代码可以使用编译选项进行优化。

```
        int ExprsOpt()
        {
        int a=2;
        int b=3;
        int d=4;
        int e=5;
        int f = a*b;
        int g = b+a*b;
        for (int i=0;i<100;i++)
        {
        d = b*120;
        int g = d/(i+1);
        }
        return g;
        }
        ```

7.  以下函数只包含一个迭代次数很少（例如 5 次）的循环；编译器可以通过展开 `loopOpt1()` 的循环语句来优化它。

```
        int loopOpt1()
        {
        int d;
        for(int i=0;i<5;i++)
        {
        d = d+i;
        }
        return d;
        }
        ```

8.  以下函数包含两个循环，编译器可以通过将它们合并为一个循环来优化，即 `loopOpt2()`。

```
        void loopOpt2()
        {
        int a[50];
        int b[50];
        for(int i=0;i<50;i++)
        {
        a[i]=i;
        }
        for(int i=0;i<50;i++)
        {
        printf("%d",a[i]);
        b[i]=i*2;
        printf("%d",b[i]);
        }
        }
        int main()
        {
        ExprsOpt();
        loopOpt1();
        loopOpt2();
        ArrayInfo();
        }
        ```

2.  首先，为所有代码优化级别（`-Os, -O1, -O2, -O3`）以及不进行代码优化的情况生成汇编级代码。执行以下命令以生成汇编级代码文件：
    1.  首先生成不进行优化的汇编级代码，并将汇编代码存储在 `codeop` 文件中：

```
        #gcc -O0 optimization.c -o  codeop -S
        ```

2.  为所有级别生成汇编级代码，并存储相应的汇编代码文件：

```
        #gcc -Os optimization.c -o  codeops -S
        #gcc -O1 optimization.c -o  codeop1 -S
        #gcc -O2 optimization.c -o  codeop2 -S
        #gcc -O3 optimization.c -o  codeop3 -S
        ```

3.  使用以下命令测试所有优化后的汇编代码的体积：

```
        #ls -lrt codeop*
        -rw-rw-r-- 1 anil anil  3941 Feb 28 11:10 codeop3
        -rw-rw-r-- 1 anil anil  2662 Feb 28 11:13 codeop2
        -rw-rw-r-- 1 anil anil  2577 Feb 28 11:18 codeop1
        -rw-rw-r-- 1 anil anil  2298 Feb 28 11:31 codeops
        -rw-rw-r-- 1 anil anil  3451 Feb 28 12:16 codeop
        ```

从本次实践的结果中，我们可以观察到 `codeop3` 的体积（3948 字节）大于所有其他代码，而 `codeops` 的体积（2298 字节）是所有生成的汇编代码中最小的。这意味着更高的代码优化级别选项会导致代码体积增大。

接下来，让我们检查如何使用 `gcc` 选项来查看 C 程序的汇编语言代码，以检查优化后的代码。

检查编译器生成的优化代码

1.  在此任务中，我们检查以下 `gcc` 选项的优化代码（`optimization.c`）：
    1.  首先，检查由 `gcc 选项：-O0` 和 `-O1` 生成的代码。

2.  然后，检查由 `gcc 选项：-O0` 和 `-O2` 生成的代码。

3.  然后，检查由 `gcc 选项：-O0` 和 `-O3` 生成的代码。

2.  检查以下 `gcc` 生成的代码优化文件：`codeop` 和 `codeop1` 文件，使用以下命令检查汇编级代码：

3.  使用 `vimdiff` 命令检查优化代码的差异：

`#vimdiff codeop codeop1`
    1.  从命令的输出中，你可以观察到与 `ExprsOpt` 和 `loopOpt1` 相关的汇编代码存在很多差异。

2.  在 `codeop` 文件中，你可以观察到在 `ExprsOpt` 标签下有很多汇编代码；这是由于没有进行代码优化。另一方面，在 `codeop1` 文件中，`ExprsOpt` 标签下是优化后的汇编代码，由于进行了代码优化，其中包含的指令非常少。

3.  在 `codeop` 文件中，你可以观察到在 `loopOpt1` 标签下有很多汇编代码；这是由于没有进行代码优化。另一方面，在 `codeop1` 文件中，没有对 `loopOpt1` 的调用。这是由于循环优化以及在主代码中直接展开了循环迭代。



4.  然后使用 `vimdiff` 命令检查以下优化后的代码差异：

`#vimdiff codeop codeop2`
    1.  从命令输出中，观察 `codeop` 和 `codeop2` 文件中与 `ArrayInfo` 相关的汇编代码差异。

2.  在 `codeop` 文件中，你观察到存在对 `ArrayInfo` 的调用，而在 `codeop2` 中，则没有对 `ArrayInfo` 的调用。

3.  在 `codeop` 文件中，你观察到在 `loopOpt2` 标签下有很多汇编代码；这是由于没有进行代码优化。另一方面，在 `codeop2` 文件中，`loopOpt2` 中有大量代码变更，这是为了进行循环优化。

5.  然后使用 `vimdiff` 命令检查以下优化后的代码差异：

`#vimdiff codeop codeop3`
    1.  从命令输出中，观察 `codeop` 和 `codeop3` 文件中与 `ArrayInfo` 相关的汇编代码差异。

2.  在 `codeop` 文件中，你观察到存在对 `ArrayInfo` 的调用，而在 `codeop3` 中，则没有对 `ArrayInfo` 的调用。

3.  在 `codeop` 文件中，你观察到在 `loopOpt2` 标签下有很多汇编代码；这是由于没有进行代码优化。另一方面，在 `codeop2` 文件中，`loopOpt2` 中有大量代码变更，而且由于循环优化，代码体积非常大。

干得漂亮！你已经通过 gcc 生成的优化代码文件清晰地观察到了优化后的代码，并查看了用于识别差异的汇编语言代码。

接下来，让我们学习用于实现共享库并以可靠方式处理共享库可重用性的 gcc 链接选项。

### 用于链接的 gcc 编译选项

为了支持模块化、代码重用以及在多个程序间共享经过充分测试的函数，相关的 C 函数被分组到库中。例如，在我们的程序中，我们使用 `stdio.h` 库来调用 `printf` 和 `scanf` 函数。这些函数的链接在可执行文件的存储大小和运行时性能方面起着重要作用。在加载必要的目标文件以创建最终可执行文件的过程中，有以下两个重要的链接目标文件选项。

1.  **静态链接**：开发者可以选择此选项，在编译时加载并链接所有必要的目标文件，以创建最终的可执行文件（ELF）。
    *   静态链接有助于 ELF 运行得更快，因为它避免了运行时的链接时间开销，因为所有必要函数的地址仅在编译时就被解析。

*   与可动态链接的 ELF 文件相比，静态链接会导致 ELF 文件体积更大。

*   静态链接有助于避免链接库函数时的兼容性问题。开发者在创建 ELF 之前决定并使用合适版本的库。

*   静态链接避免了安全问题，因为所有相关的目标文件都是在编译时从可靠的库文件中仔细链接而来的。

*   开发者可以使用 gcc 选项 `Static` 编译所有必要的目标文件，并在编译时将它们链接起来。

*   开发者可以使用 `ar` 和 `rcs` 命令轻松创建和使用静态库。

2.  **动态链接**：开发者使用此选项来减小 ELF 存储大小，并支持以灵活的方式链接来自库的最新版本或更新后的函数。
    *   与静态创建的 ELF 文件相比，动态链接产生的 ELF 文件体积更小。

*   动态链接支持在多个程序间共享库；这有助于优化利用系统内存。

*   由于在运行时链接必要的库函数存在延迟，动态链接会导致执行时间增加。

*   动态链接支持以灵活的方式更新和修改 ELF。由于函数的动态链接，开发者可以在运行时环境中加载包含最新版本函数的库，并让 ELF 无缝地链接到这些最新版本的函数。
        *   在 Linux 平台上，可以通过设置一个名为 `LD_LIBRARY_PATH` 的环境变量来简化动态链接库路径的配置。

*   **注意**：攻击者可以通过注入恶意动态库路径来利用此环境变量进行投毒。

*   开发者可以使用带有编译和链接选项的 gcc 工具轻松创建和使用动态库。

让我们进行以下活动来练习静态链接和动态链接的概念：

*   快速测试静态链接与动态链接

*   快速创建并测试静态库和动态库

*   攻击动态库

静态链接与动态链接的快速测试

1.  我们进行以下活动来理解静态链接与动态链接之间的区别：
    1.  编写一个使用各种库函数的 C 程序。

2.  使用静态链接的 gcc 选项编译该程序，并创建一个可执行文件来测试其大小和运行时性能。

3.  使用动态链接的 gcc 选项编译该程序，并创建一个可执行文件来测试其大小和运行时性能。

2.  让我们编写一个示例 C 程序，它使用来自 `stdio.h`、`stdlib.h`、`math.h`、`time.h` 和 `string.h` 的各种函数，如下所示，并将其保存为 `comlink.c`：

```
    #include
    #include
    #include
    #include
    #include
    int main()
    {
    double time1, timedif;
    time1 = (double) clock();
    time1 = time1 / CLOCKS_PER_SEC;
    char buf[10];
    printf("Hello library\n");
    strcpy(buf,"hello");
    memcpy(buf,"hello",5);
    double d;
    d=sqrt(10);
    printf("SQRT:%lf",d);
    timedif = ( ((double) clock()) / CLOCKS_PER_SEC) - time1;
    printf("The execution time is %lf seconds\n", timedif);
    }
    ```



3.  使用静态链接选项（`-static`）编译 `comlink.c`，生成名为 `static` 的可执行文件，并通过以下命令执行：
    1.  从结果中观察 `static` 的执行时间：0.000050 秒

2.  然后，使用动态链接选项（gcc 默认使用动态链接选项）编译 `comlink.c`，生成名为 `dynamic` 的可执行文件，并通过以下命令执行：

```
        #gcc comlink.c -o dynamic
        #./dynamic
        Hello library
        SQRT:3.162278Second The elapsed time is 0.000227 seconds
        ```

3.  从结果中观察到 `dynamic` 的执行时间为 0.000227 秒。与静态执行时间 0.000050 秒相比，这个时间非常长。

4.  最后，使用以下命令检查并比较 `static` 和 `dynamic` 可执行文件的存储大小，并观察到 `static` 文件占用的存储空间远大于 `dynamic` 文件：

```
        ls -lrt
        -rwxrwxr-x 1 iiitdmk iiitdmk 871984 Feb 25 18:34 static
        -rwxrwxr-x 1 iiitdmk iiitdmk  16880 Feb 25 18:34 dynamic
        ```

```
    #gcc comlink.c -static -o static
    #./static
    Hello library
    SQRT:3.162278
    The execution time is 0.000050 seconds
    ```

做得好！通过本次动手实践，我们观察到静态和动态链接选项如何有助于减小代码大小或缩短执行时间。具体来说，静态链接有助于缩短应用程序执行时间，而动态链接选项有助于减小应用程序代码大小。

接下来，让我们学习如何使用 `gcc` 创建静态库和动态库。

快速创建并测试静态库和动态库

1.  我们执行以下活动：
    1.  我们创建一个名为 `tools.c` 的示例文件，其中包含以下两个函数，用于创建静态库和动态库。

```
        int max(int a,int b)
        {
        if (a>b)
        {
        return a;
        }
        else
        return b;
        }
        int min(int a, int b)
        {
        if (a<b)
        {
        return a;
        }
        else
        return b;
        }
        ```

2.  我们创建一个名为 `testtools.c` 的示例文件，使用以下代码来测试这些库：

```
        #include
        int main()
        {
        printf("Min: %d",min(10,20));
        printf("Max: %d",max(10,20));
        }
        ```

2.  通过执行以下步骤，使用包含函数的 `tools.c` 文件创建一个静态库：
    1.  使用以下命令编译 `tools.c` 以创建目标文件 `tools.o`：

```
        #gcc -c tools.c
        ```

2.  将 `tools.o` 目标文件包含到您新创建的静态库文件 `libstools.a` 中：在工作目录中执行以下命令以创建静态库：

```
        #ar rcs libstools.a tools.o
        ```

3.  使用以下命令确认名为 `libstools.a` 的库文件已成功创建：

```
        rw-rw-r-- 1 iiitdmk iiitdmk   1652 Feb 25 18:22 libstools.a
        ```

3.  使用以下命令，通过 `testtools.c` 文件测试您的静态库：
    1.  `-L.`：这是一个链接选项。我们将 `stools` 的路径指定为当前工作目录（`.`）。

2.  `-lstools` 是您的静态库名称：它是库名称 `libstools.a` 中 `lib` 之后的部分。

```
        #gcc -o staticlink1 testtools.c  -L. -lstools
        ```

3.  执行 `staticlink1` 以测试库的工作情况：

```
        #./staticlink1
        Min: 10Max: 20
        ```

4.  从结果中我们可以观察到 `testtools` 正确调用了 max 和 min 函数。

4.  接下来，通过执行以下步骤，使用包含函数的 `tools.c` 文件创建一个动态库：
    1.  使用以下命令编译 `tools.c` 以创建目标文件 `tools.o`。我们使用了位置无关代码标志来将 `tools` 创建为共享库。

```
        #gcc -c -fPIC tools.c
        ```



2.  将 `tools.o` 目标文件包含到您新创建的动态共享库文件 `libdtools.so` 中：在工作目录中执行以下命令来创建动态库：

```
        #gcc -shared -o libdtools.so tools.o
        ```

3.  使用以下命令确认名为 `libdtools.so` 的库文件已成功创建：

```
        #ls -lrt
        -rwxrwxr-x 1 iiitdmk iiitdmk  15664 Feb 25 18:43 libdtools.so
        ```

5.  使用以下命令通过 `testtools.c` 文件测试您的动态库：
    1.  `-L.`：这是一个链接选项。我们将 `tools` 的路径指定为当前工作目录（.）

2.  `-ldtools` 是您的动态库名称：它是库名 `libdtools.so` 中 `lib` 之后的部分。

```
        #gcc -o dlink1 testtools.c -L. -ldtools
        ```

3.  执行 `dlink1` 以测试库的工作情况：

```
        #./dlink1: error while loading shared libraries: libdtools.so: cannot open shared object file: No such file or directory
        ```

4.  从结果中，我们可以观察到 `testtools` 无法链接到 `libdtools.so`，要解决此错误，请按如下方式设置并导出环境变量 `LD_LIBRARY_PATH`。设置此标志可以从给定路径找到您的动态库。

```
        #export LD_LIBRARY_PATH=.:$LD_LIBRARY_PATH
        ```

5.  再次执行 `dlink1` 以测试库的工作情况：

```
        #./dlink1
        Min: 10Max:
        ```

6.  从结果中，我们可以观察到 `testtools` 正在使用动态库正确调用 `max` 和 `min` 函数。您还可以使用以下命令确认您的 `dlink1` 是否与 `tools` 链接：

```
        #ldd dlink1
        linux-vdso.so.1 (0x00007ffe34da0000)
        libdtools.so => ./libdtools.so (0x00007fea795bf000)
        libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007fea79399000)
        /lib64/ld-linux-x86-64.so.2 (0x00007fea795cb000)
        ```

做得好！通过本次动手实践，我们学习了如何使用 gcc 编译和链接选项创建静态库和动态库，以及如何通过配置必要的 Linux PATH 变量将它们正确地与应用程序链接。

接下来，让我们通过以下动手实践来学习使用动态库时的安全问题。

攻击动态库

1.  作为实现此任务的一部分，我们执行以下活动：
    1.  我们在用户目录 `MDLIB` 下的 `mdtools.c` 中创建恶意的 `min` 和 `max` 函数。首先创建 `MDLIB`，然后使用以下代码创建 `mdtools.c`：

```
        int min(int a,int b)
        {
        if (a>b)
        {
        return a;
        }
        else
        return b;
        }
        int max(int a, int b)
        {
        if (a<b)
        {
        return a;
        }
        else
        return b;
        }
        ```

2.  使用名为 `MDLIB` 的用户目录中的 `mdtools.c` 文件创建一个同名的恶意动态库（`libdtools.so`）。

```
    #gcc -c -fPIC mdtools.c
    #gcc -shared -o libdtools.so mdtools.o
    ```

3.  然后移动到包含 `dlink1` 可执行文件的路径进行测试。

```
    #./dlink1
    Min: 10Max: 20
    ```

4.  从结果中，我们可以观察到它正确地链接到了真正的 `libdtools.so`。接下来，要进行攻击，只需将 `LD_LIBRARY_PATH` 设置为 `MDLIB` 路径，如下所示：

```
    #export LD_LIBRARY_PATH=./MDLIB:$LD_LIBRARY_PATH
    ```

5.  然后再次测试 `dlink1`：

```
    #./dlink1
    Min: 20Max: 10
    ```

6.  从结果中，我们可以观察到它正在链接恶意代码（`max` 和 `min`）。因此，我们得到了错误的结果。要找出原因，我们可以打印 `$LD_LIBRARY_PATH` 并确认原因。

```
    #echo $LD_LIBRARY_PATH
    #./MDLIB:.:
    ```

做得好！通过本次动手实践，我们学习了使用动态库时的安全问题。具体来说，我们理解了在使用动态库之前检查 `LD_LIBRARY_PATH` 的必要性。

在本节中，我们学习了用于创建静态库和动态库的各种 gcc 链接选项，以及如何在 C 应用程序中可靠地使用它们。接下来，让我们学习如何使用 gcc 选项来处理应用程序运行时环境安全检查。

### 用于安全代码的 gcc 编译选项

在上一节中，我们使用重要的 gcc 选项和链接选项检查了代码的优化，并确保配置了正确的动态库路径，以避免恶意代码链接和安全漏洞。在本节中，我们将学习如何通过关闭 Linux 平台上的常见安全漏洞来保护您的代码免受恶意代码的攻击。具体来说，我们将讨论在部署代码之前需要检查的重要 gcc 编译和链接选项以及内核参数。在代码的开发和测试过程中，gcc 和链接选项将帮助您克服严重的安全问题。例如，在检查代码时，我们可以观察到运行时堆栈崩溃。对于攻击者来说，他们也可以通过使用与堆栈保护相关的 gcc 选项来抑制这些运行时错误消息，从而实施众所周知的称为缓冲区溢出攻击的安全攻击。然后，攻击者可以引入他们的恶意代码在目标系统上运行。在本节中，我们将列出一些流行且重要的方法，用于使用 gcc、链接和内核选项来保护您的代码。

*   **进程内存布局**：要在 Linux 平台上执行的进程以 ELF 形式存在，其中包含代码、数据、堆栈和堆段，并带有虚拟地址。当 CPU 执行进程文件（ELF）时，为了加载必要的代码和其他段，操作系统通过内存管理单元将进程虚拟地址转换为主内存的物理地址。攻击者可以利用此过程来观察共享库代码和其他段的地址，以便链接他们的恶意代码。因此，有必要随机化进程的虚拟地址。
    *   gcc 选项 `-fPIC` 有助于生成位置无关代码以创建共享库（正如我们在动态库创建步骤中看到的那样）。

*   为了启用虚拟地址空间随机化，我们还需要启用以下内核参数：`kernel.randomize_va_space`

*   这些选项默认未启用，或者可能被更改；因此，开发人员有必要在创建动态库和生成 ELF 之前设置这些选项。

*   **堆栈保护**：在 C 应用程序的进程内存布局中，运行时堆栈是攻击者将探索以发起攻击和注入恶意代码的关键段。由于堆栈大小在应用程序执行期间动态增长，默认情况下 gcc 提供堆栈崩溃检测。但是，攻击者可以通过使用以下选项编译代码来禁用堆栈保护：`-fno-stack-protector`。然后，攻击者可以创建缓冲区溢出攻击并注入他们的恶意代码来攻击目标系统。因此，作为开发人员，我们必须执行以下检查和编译选项，以检测安全漏洞并保护您的代码：
    *   `gcc –fstack-protector-strong`：此选项使编译代码的所有函数都包含堆栈崩溃检测检查。
        *   您可以通过使用 `-S` 选项编译代码并检查程序的汇编语言代码来观察这一点。

*   默认情况下，gcc 会启用此选项。但是，攻击者可以使用 `-fno-stack-protector` 来绕过这些安全检查。

*   我们可以使用 Linux 命令 `readelf` 来检查可执行文件是否启用了堆栈检查检测，使用以下 Linux 命令：
        *   `readelf -W -s --dyn-syms dlink1 | grep -i _stack_chk_fail`



*   **栈执行**：这是 gcc 链接功能默认启用的另一个重要特性。并非所有代码都需要栈执行。通常，栈只存储应用程序的局部变量和不可执行的数据。因此，应用程序的运行时栈段应仅具有读取和写入权限。但为了支持 C 语言中的嵌套函数定义，引入了栈执行特性。嵌套函数定义有助于在 C 应用程序中轻松实现封装和数据隐藏功能。然而，并非所有 C 代码都需要嵌套函数定义。为了引入恶意代码和发起安全攻击，攻击者会利用此栈执行特性，同时还会禁用虚拟地址随机化和栈崩溃检查。我们可以使用以下链接选项禁用栈执行特性，并进行如下检查：
    *   `gcc -z noexecstack -o <program> <source_code>`：此命令禁用栈执行特性。因此，在栈内部无法动态构造任何代码。但是，我们可以执行编译时生成的内部函数。

*   `readelf -W -l <program> | grep GNU_STACK`：使用此命令，我们可以查看可执行文件是否具有读取、写入和执行权限。

*   **在 C 应用程序中使用库函数的受保护源代码**：默认情况下，gcc 不会启用对库函数受保护源代码的使用。因此，当应用程序使用字符串库函数（如 `strcpy, memcpy`）以及标准的 `printf, vprintf, scanf` 时，可能会导致因缓冲区溢出而导致的栈崩溃。要在代码中启用对库函数受保护源代码的使用，请使用以下 gcc 选项：
    *   `gcc -O -D_FORTIFY_SOURCE=2:`：此选项启用对标准库函数受保护源代码的使用。

*   `gcc -O2:`：此代码优化选项也会启用对标准库函数受保护源代码的使用。如果第一个选项不起作用，我们可以在 Linux 平台上使用此选项。您还可以使用以下 readelf 命令确认 ELF 是否使用了受保护的源代码：
        *   `readelf -W -s — dyn-syms <program> | grep chk@`

接下来，让我们进行以下动手实践活动，使用 gcc 选项检查应用程序代码的安全漏洞。

检查 C 应用程序的安全漏洞

1.  我们使用一个示例 C 代码 `security.c` 进行以下活动，该代码包含以下函数。
    1.  为了验证地址空间随机化，使用了以下 `asr()` 函数。我们主要测试局部变量和堆内存的地址。

```
        #include
        #include
        #include
        void asr()
        {
        //sudo sysctl -w kernel.randomize_va_space=2
        int *p;
        p=(int*)malloc(sizeof(int)*100);
        printf("Address:%p\n",p);
        int a;
        int b;
        printf("Address:%p\n",&a);
        printf("Address:%p\n",&b);
        }
        ```

2.  为了验证运行时栈是否受到保护，使用了以下 `stackguard` 函数。我们主要通过传递大尺寸字符串来测试缓冲区溢出检查。

```
        void stackguard(char *buffer1)
        {
        //    readelf -W -s ./a.out | grep -i _stack_chk_fail
        char buffer2[4];
        strcpy(buffer2,buffer1);
        sprintf(buffer2,"%s",buffer1);
        memcpy(buffer2,buffer1,5);
        }
        ```

3.  为了验证代码是否使用了受保护的库函数，使用以下函数测试 `stdlib.h, string.h` 和 `stdio.h`。我们主要通过传递大尺寸字符串来测试缓冲区溢出检查。

```
        void strfortify(char *buffer1)
        {
        //    gcc security.c -O2
        char buffer2[4];
        strcpy(buffer2,buffer1);
        }
        void printfortify(char *buffer1)
        {
        char buffer2[4];
        sprintf(buffer2,"%s",buffer1);
        }
        void memfortify(char *buffer1)
        {
        char buffer2[4];
        memcpy(buffer2,buffer1,5);
        }
        ```

4.  为了验证代码是否允许栈执行，我们使用以下 `stackexec` 函数。我们主要测试在运行时，是否可以使用函数指针构造和调用函数。
        1.  与变量指针类似，函数指针有助于存储与函数指针声明匹配的函数的地址。

```
            void stackexec(int i,int j)
            {
            int g(int a,int b)
            {
            return a+b;
            }
            int h(int a,int b)
            {
            return a-b;
            }
            int (*p)(int,int);
            p=&g;
            printf("%d",p(i,j));
            p=&h;
            printf("%d",p(i,j));
            }
            ```

5.  验证代码是否允许执行编译时生成的内部函数，无论 `gcc` 链接选项 `execstack` 如何设置。

```
        void nostackexec(int i,int j)
        {
        int g(int a,int b)
        {
        return a+b;
        }
        int h(int a,int b)
        {
        return a-b;
        }
        printf("%d",g(i,j));
        printf("%d",h(i,j));
        }
        ```

6.  为了测试所有上述与安全漏洞相关的函数，我们在 `main()` 函数中调用它们。

```
        int main()
        {
        //    asr();
        //    stackguard("abcdef");
        //    strfortify("abcdef");
        //    printfortify("abcdef");
        //    memfortify("abcdef");
        //    stackexec(40,30);
        //    nostackexec(40,30);
        }
        ```

2.  首先，通过仅在 `main()` 中调用 `asr()` 来测试地址空间内存布局，并按如下方式执行代码：
    1.  从上述执行中，观察地址：

```
        #./a.out
        Address:0x55e94ac992a0
        Address:0x7ffeabae2ea8
        Address:0x7ffeabae2eac
        ```

2.  重复执行代码，检查应用程序进程地址是否随机化。我们观察到，在每次代码执行中，都会为进程生成随机的虚拟地址。

3.  使用以下 Linux 命令禁用虚拟地址随机化：

```
        #sudo sysctl -w kernel.randomize_va_space=0
        ```

4.  重复执行代码，检查进程地址是否随机化。

```
        #gcc security.c
        #./a.out
        Address:0x5555555592a0
        Address:0x7fffffffde48
        Address:0x7fffffffde4c
        ```

5.  重复执行代码，检查进程地址是否随机化。我们观察到，在两次代码运行中，由于内核虚拟地址空间生成参数重置，为进程生成了相同的虚拟地址。

```
        #./a.out
        Address:0x5555555592a0
        Address:0x7fffffffde48
        Address:0x7fffffffde4c
        ```

```
    #gcc security.c
    #./a.out
    Address:0x55770c2bb2a0
    Address:0x7ffca15c73f8
    Address:0x7ffca15c73fc
    ```

3.  接下来，通过仅在 `main()` 中调用 `stackguard` 函数来测试您的代码是否受到栈保护：
    1.  从结果中，我们可以观察到可以检测到栈崩溃。

2.  接下来，使用以下带有 gcc 栈无保护选项的代码禁用栈保护并执行代码：

```
        #gcc -fno-stack-protector security.c
        #./a.out
        ```

3.  从结果中，我们可以观察到无法检测到栈崩溃。这意味着在将可执行文件部署到运行时环境之前，有必要检查它是否受到栈保护。您可以通过使用以下 readelf 命令来执行此操作：



```
        #readelf -W -s ./a.out | grep -i _stack_chk_fail
        ```

4.  从结果中，我们可以观察到是否包含了栈检查。

5.  通过启用栈保护编译代码并生成可执行文件，重复执行：

```
        #gcc -fstack-protector-strong security.c
        #./a.out
        *** stack smashing detected ***: terminated
        Aborted (core dumped)
        ```

6.  从结果中，我们可以观察到栈检查已恢复。

```
    #gcc security.c
    #./a.out
    *** stack smashing detected ***: terminated
    Aborted (core dumped)
    ```

4.  接下来，测试你的代码，通过仅在 `main()` 中调用 `strfortify, printfortify, 和 memfortify` 来使用标准库函数的受保护源代码：
    1.  首先使用默认的 gcc 选项编译代码：

```
        #gcc security.c
        ```

2.  从结果中，你可以观察到没有编译警告。然后，运行可执行文件：

```
        #./a.out
        *** stack smashing detected ***: terminated
        Aborted (core dumped)
        ```

3.  从执行结果中，你可以观察到系统崩溃。如果在编译期间显示了相应的警告信息，你本可以修正它。接下来，使用代码优化选项（O2）编译代码，如下所示：

```
        #gcc -O2 security.c
        In file included from /usr/include/string.h:495,
        from security.c:3:
        In function ‘memcpy’,
        warning: ‘__builtin___memcpy_chk’ writing 5 bytes into a region of size 4 overflows the destination [-Wstringop-overflow=]
        34 |   return __builtin___memcpy_chk (__dest, __src, __len, __bos0 (__dest));
        security.c: In function ‘main’:
        security.c:37:26: warning: ‘%s’ directive writing 6 bytes into a region of size 4 [-Wformat-overflow=]
        37 |         sprintf(buffer2,"%s",buffer1);
        36 |   return __builtin___sprintf_chk (__s, __USE_FORTIFY_LEVEL - 1,
        ..
        In function ‘strcpy’,
        [-Wstringop-overflow=]
        90 |   return __builtin___strcpy_chk (__dest, __src, __bos (__dest));
        In function ‘memcpy’,
        [-Wstringop-overflow=]
        34 |   return __builtin___memcpy_chk (__dest, __src, __len, __bos0 (__dest));
        |
        ```

4.  从执行结果（我们包含了必要的警告内容）中，你可以观察到使用代码优化选项（O2）时，在编译期间会显示警告信息。

5.  接下来，测试你的代码，通过仅在 `main` 中调用 `stackexec` 函数来启用栈执行权限：
    1.  首先使用默认的 gcc 选项编译代码：

```
        #gcc security.c
        #./a.out

```

2.  从执行结果中，你可以观察到代码栈是可执行的；因此，在运行时，内联函数 `g()` 和 `h()` 通过 `printf()` 使用函数指针特性被构造并执行。接下来，使用带有链接选项 `z noexecstack` 的命令禁用栈执行权限来执行代码：

```
        #gcc -z noexecstack security.c
        #./a.out
        Segmentation fault (core dumped)
        ```

3.  从执行结果中，你可以观察到发生了崩溃。这意味着你的代码运行时栈是不可执行的。你可以通过以下 `readelf` 命令确认这一点，并观察到 `./a.out` 仅启用了读写权限（RW）：

```
        #readelf -W -l ./a.out | grep GNU_STACK
        GNU_STACK    0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000 RW  0x10
        ```

4.  使用带有链接选项（`-z execstack`）的 gcc 命令启用栈执行权限，重复执行代码：

```
        #gcc -z execstack security.c
        #./a.out

```

5.  从执行结果中，你可以观察到 `./a.out` 的运行时栈是可执行的。

6.  你可以通过以下 `readelf` 命令确认这一点，并观察到 `./a.out` 启用了读写执行权限（RWX）：

```
        #readelf -W -l ./a.out | grep GNU_STACK
        GNU_STACK    0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000 RWE 0x10
        ```

6.  测试编译时生成的内函数是否无论栈执行权限如何都能执行，通过按顺序使用以下命令仅在 `main` 中调用 `nostackexec`：
    1.  从执行结果中，你可以观察到执行编译时生成的内函数不需要栈执行权限。

```
    #gcc -z noexecstack security.c
    #./a.out

#gcc -z execstack security.c
    #./a.out

```

做得好！通过这次动手实践，我们学会了如何在 Linux 操作系统上检查 C 应用程序的常见安全漏洞。具体来说，我们学会了如何保护应用程序的运行时栈环境、随机化虚拟地址空间，以及使用库函数中的受保护代码。

在本节中，我们学习了用于处理应用程序安全检查的各种 gcc 选项。这些任务有助于你在开发阶段识别并关闭安全漏洞。

接下来，我们将探讨如何使用重要的 gcc 选项和 `valgrind` 工具来处理最常见的应用程序错误和内存访问错误。

## 内存访问错误处理技巧与工具

系统开发者必须知道如何以无错误的方式访问程序内存。`gcc` 提供了多个编译选项来检查并报告重要的运行时错误，例如检查数组边界、地址消毒以及静态代码分析以确保数组、指针和动态内存访问的正确使用。此外，以下常见错误也可以在编译期间被识别，例如数据类型范围溢出以及无效的整数或浮点运算（如除零）。在大型 C 编程项目开发中，手动检查整个代码以识别上述错误是困难的。`gcc` 工具提供了多种选项来自动检查代码并报告这些错误。我们进行了大量的 C 编程实验，并从众多选项中识别出以下重要选项。这些 `gcc` 选项用于在开发阶段本身以可靠的方式识别大多数关键编程错误。因此，我们可以使用这些选项来提高代码的可靠性。最后，我们简要介绍一个专门的内存访问相关错误识别工具，称为 Valgrind。在指针章节中，将详细讨论 `valgrind` 工具的使用。



### 内存及其他重要错误处理：确保代码可靠的 gcc 选项

具体来说，在本节中，我们将首先讨论常见的应用程序错误，例如算术表达式错误、数据类型范围溢出错误，以及与重要操作（分配、读取、写入、权限和释放）相关的内存访问错误。对于大型应用程序代码而言，检查这些常见错误以及与内存访问相关的运行时错误极具挑战性。此外，内存访问相关错误可能导致系统崩溃和安全攻击。为了简化常见错误和内存访问相关错误的识别，我们通过大量实验确定了以下重要的 `gcc` 选项：

*   `-fsanitize = undefined`：启用此选项允许开发者在将 C 应用程序代码部署到运行时环境之前，识别以下关键错误。
    *   此特定选项有助于检查算术和移位操作相关错误、数据类型范围检查，并报告范围溢出相关错误。

*   指针访问检查、指针有效算术运算以及数组边界检查。

*   此选项默认不会随 gcc 启用。因此，如果你在编译 C 应用程序代码时未使用此选项，可能会导致数据类型范围溢出、因无效算术或移位操作导致系统崩溃、访问超出其大小的数组，以及无效指针访问（例如解引用空指针）。

*   仅使用此特定选项编译你的 C 应用程序代码，可以让你在开发和测试阶段识别并纠正关键错误。

*   `-fsanitize = address`：这是另一个重要的 gcc 选项，用于检查有效的动态内存分配使用情况和运行时栈访问。启用此选项允许开发者在开发和测试阶段识别以下关键错误：
    *   因跨越数组访问边界（下限和上限）导致的运行时 C 应用程序栈崩溃检测检查。

*   在应用程序代码中访问无效指针。

*   避免 C 应用程序中与无效动态内存访问相关的操作，例如越界访问、释放后使用和双重释放。

*   此选项默认不会随 gcc 启用。因此，如果你在编译代码时未使用此选项，可能会导致应用程序在部署环境中崩溃。

*   `-fanalyzer`：此选项从 gcc-10 版本开始可用。与上述选项不同，此选项仅允许你在编译阶段检查潜在错误。它有助于对代码进行静态分析。它仅能在编译阶段帮助识别以下错误：
    *   帮助检测 C 应用程序的文件和内存泄漏。

*   帮助检测 C 应用程序的释放后使用错误。

*   帮助检测 C 应用程序中可能的空指针参数和解引用。

*   帮助检测 C 应用程序中可能的无效数组索引。

*   帮助检测 C 应用程序中的双重文件关闭和双重内存释放操作。

检查 C 应用程序代码的可靠性

1.  在本节中，我们将使用一个名为 `reliability3.c` 的有缺陷程序，并执行以下特定活动来识别所有错误：
    1.  首先，我们使用 `undefined` 选项编译该程序，并识别代码中的常见错误。在执行过程中，如果错误信息显示了代码的特定行，我们将注释掉该特定行代码，并使用 `undefined` 选项重新编译。如果在代码执行过程中没有显示错误信息，则停止此活动。

2.  如果错误信息未显示代码的任何特定行，则我们使用 `-fsanitize=address` 选项进行编译。然后在程序执行过程中，它会显示代码的特定行或详细的错误信息。接着我们注释掉该特定行代码，并返回步骤 a。



2.  我们在 `reliability3.c` 中使用了以下代码：
    1.  `ArrayAccess()`：这是一个无错误的函数。

2.  `StringChecks(char*)`：该函数可能根据输入参数导致栈溢出、崩溃和缓冲区溢出等错误。

3.  `DataRangesOperations(int)`：该函数可能根据输入参数导致与算术表达式相关的错误，例如除零、范围溢出等。

4.  `ArrayBoundsCheck(int)`：该函数可能根据输入参数导致内存访问错误，例如无效的读取和写入错误。

5.  `main()`：我们检查了上述所有函数。

```
        #include
        #include
        #include
        int g=100;
        void ArrayAccess()
        {
        static int variable=0;
        float p=0.1;
        int a[8][8];
        for (int i=0;i<8;i++)
        {
        for (int j=0;j<8;j++)
        {
        a[i][j]=i*j;
        p = p*i*j;
        }
        }
        for (int i=0;i<8;i++)
        {
        for (int j=0;j<8;j++)
        {
        printf("%d",a[i][j]);
        }
        }
        for (int i=0;i<8;i++)
        {
        for (int j=0;j<8;j++)
        {
        printf("%d",a[i][j]);
        }
        }
        }
        void StringChecks(char *buff)
        {
        char ibuff[10];
        strcpy(ibuff,buff);
        printf("Accessing elements of the array %s",ibuff);
        }
        void DataRangesOperations(int N)
        {
        int d;
        d = 100;
        int res;
        for (int i=0;i<N;i++)
        {
        d = d*1000+d*100+d*10;
        }
        if (d!=0)
        {
        N = N%d;
        res = d/N;
        }
        }
        void ArrayBoundsCheck(int N)
        {
        int a[10]={1,2,3,4,5,6,7,8,9,10};
        for (int i=0;i<N;i++)
        {
        printf("%d ",a[i]);
        }
        }
        int main()
        {
        char *p1 = "abcdefghi";
        ArrayAccess();
        StringChecks(p1);
        DataRangesOperations(1024);
        ArrayBoundsCheck(12);
        char *p2 = (char*)malloc(sizeof(char)*11);
        for (int i=0;i<10;i++)
        {
        p2[i]=i+37;
        }
        p2[10]='\0';
        if (p2!=NULL)
        {
        StringChecks(p2);
        free(p2);
        }
        p2[0]='a';
        free(p2);
        }
        ```

3.  使用 `undefined` 选项编译代码，并通过以下命令运行可执行文件（`a.out`）以查找可能的错误：
    1.  根据错误信息，我们可以识别导致运行时错误的代码行：数据类型范围溢出和除零。（以粗体显示第 49 行和第 53 行。）

2.  您可以更正或注释这些代码行，然后进入下一步以识别更多运行时错误。

```
    #gcc -fsanitize=undefined reliability3.c
    #./a.out
    reliability3.c:49:5: runtime error: signed integer overflow: 123210000 * 1110 cannot be represented in type 'int'
    reliability3.c:53:8: runtime error: division by zero
    Floating point exception (core dumped)
    ```

4.  使用 `undefined` 选项编译代码，并通过以下命令运行可执行文件 `(a.out)` 以查找可能的错误：
    1.  根据错误信息，我们可以识别导致运行时错误的代码行：越界。（以粗体显示第 63 行。）

2.  您可以更正或注释这些代码行，然后进入下一步以识别更多运行时错误。

```
    #gcc -fsanitize=undefined reliability3.c
    #./a.out
    reliability3.c:49:5: runtime error: signed integer overflow: 123210000 * 1110 cannot be represented in type 'int'
    reliability3.c:63:17: runtime error: index 10 out of bounds for type 'int [10]'
    reliability3.c:63:3: runtime error: load of address 0x7fff0e6206f8 with insufficient space for an object of type 'int'
    ```

5.  使用 `-fsanitize=undefined` 选项编译代码，并通过以下命令运行可执行文件 `(a.out)` 以查找可能的错误：
    1.  根据错误信息，我们无法识别导致运行时错误的代码行：`Aborted (core dumped)`

2.  使用 `-fsanitize=address` 选项编译代码，并通过以下命令运行可执行文件 `(a.out)` 以查找可能的错误：

```
        #gcc -fsanitize=address reliability3.c
        #./a.out
        ===========================================================
        ==5566==ERROR: AddressSanitizer: stack-buffer-overflow on address
        ..
        This frame has 1 object(s):
        [32, 42) 'ibuff' (line 37) <== Memory access at offset 42 overflows this variable
        ```

3.  根据错误信息，我们可以识别导致运行时错误的代码行：溢出。（以粗体显示第 37 行。）

4.  您可以更正或注释这些代码行，然后进入下一步以识别更多运行时错误。

```
    #gcc -fsanitize=undefined reliability3.c
    #./a.out
    Aborted (core dumped)
    ```

6.  使用 `-fsanitize=undefined` 选项编译代码，并通过以下命令运行可执行文件 `(a.out)` 以查找可能的错误：
    1.  根据错误信息，我们无法识别导致运行时错误的代码行：`Aborted (core dumped)`

2.  使用 `-fsanitize=address` 选项编译代码，并通过以下命令运行可执行文件 `(a.out)` 以查找可能的错误：

```
        #gcc -fsanitize=address reliability3.c
        #./a.out
        =====================================================
        ==47606==ERROR: AddressSanitizer: heap-use-after-free on address
        ```

3.  根据错误信息，我们可以识别导致运行时错误的代码行：**释放后堆使用（heap-use-after-free）**。（以粗体显示。）

4.  您可以更正或注释这行代码（`p2[0]=’a’`），然后进入下一步以识别更多运行时错误。

```
    #gcc -fsanitize=undefined reliability3.c
    #./a.out
    Aborted (core dumped)
    ```

7.  使用 `-fsanitize=undefined` 选项编译代码，并通过以下命令运行可执行文件（`a.out)` 以查找可能的错误：
    1.  根据错误信息，我们无法识别导致运行时错误的代码行：`Aborted (core dumped)`

2.  使用 `-fsanitize=address` 选项编译代码，并通过以下命令运行可执行文件 (a.out) 以查找可能的错误：

```
        #gcc -fsanitize=address reliability3.c
        #./a.out
        =========================================================
        ==47658==ERROR: AddressSanitizer: attempting double-free on 0x602000000010 in thread T0:
        #0 0x7f6df386e40f in __interceptor_free
        ```

3.  根据错误信息，我们可以识别详细的运行时错误信息：**双重释放（double-free）**。（以粗体显示。）

4.  您可以更正或注释这行代码（`free(p2)`），然后进入下一步以识别更多运行时错误。

```
    #gcc -fsanitize=undefined reliability3.c
    #./a.out
    Aborted (core dumped)
    ```

8.  使用 undefined 选项编译代码，并通过以下命令运行可执行文件 (a.out) 以查找可能的错误：
    1.  没有更多错误。很好，我们在该代码的开发和测试阶段识别了所有可能的错误。

2.  如果您不使用这些编译选项来识别和更正错误，那么您的程序将在部署期间崩溃。

```
    #gcc -fsanitize=undefined reliability3.c
    #./a.out
    ```

做得好！通过这次动手实践，我们了解了在应用程序开发阶段如何使用 gcc `-fsanitize=undefined and address` 选项来检测运行时错误，例如范围溢出、除零和无效内存访问。这有助于提高应用程序代码在部署时的可靠性。

接下来，让我们检查如何使用 `valgrind` 来处理内存访问错误。



### 使用 Valgrind 处理内存错误

Valgrind 工具专为动态代码分析而开发，用于自动检测常见的内存、缓存和线程相关错误。它也可用作代码性能分析工具。在 Linux 平台上，你需要先安装它才能使用。它帮助开发者在开发阶段轻松识别常见的运行时错误。因此，它激励开发者广泛使用 Valgrind 工具，在将大型代码部署到运行时环境之前对其进行测试。在本节中，我们将快速介绍如何使用 Valgrind 内存工具来识别与内存访问相关的错误，例如无效读取、无效写入、释放后使用、双重释放、未初始化内存块以及访问权限违规。

让我们快速了解如何使用 Valgrind 内存工具：

Valgrind 工具使用快速入门

1.  Valgrind 工具执行动态代码分析；因此，在使用 Valgrind 测试代码之前，有必要使用调试信息编译代码。
    1.  首先，使用调试选项编译你的程序（例如 `sample_prog.c`）。

```
        gcc -g sample_prog.c
        ```

2.  然后，你可以使用 `valgrind` 工具并配合以下重要选项来运行你的可执行代码。

3.  使用以下命令检查你的 `valgrind` 工具版本：

```
        valgrind --version
        valgrind-3.15.0
        ```

4.  使用以下命令检查可用的各种 `valgrind` 选项：

```
        valgrind --help |grep 'mem'
        --tool=                 使用名为 [memcheck] 的 Valgrind 工具
        This allows saved stack traces (e.g. memory leaks)
        --xtree-memory=none|allocs|full   在 xtree 中分析堆内存 [none]
        --xtree-memory-file=   xtree 内存报告文件 [xtmemory.kcg.%p]
        --run-libc-freeres=no|yes 在 Linux 上退出时释放 glibc 内存？[yes]
        --run-cxx-freeres=no|yes  在 Linux 上退出时释放 libstdc++ 内存
        more sectors may increase performance, but use more memory.
        --aspace-minaddr=0xPP         避免映射低于 0xPP 的内存 [guessed]
        --leak-check=no|summary|full  在退出时搜索内存泄漏？[summary]
        ```

2.  在示例程序（`memoryleaks.c`）上使用 `valgrind` 工具的步骤：
    1.  `gcc -g sample_prg.c`

2.  `valgrind --tool=memcheck --leak-check=full ./a.out`

3.  从输出中观察 Valgrind 的重要信息：
    1.  通常，当你使用 Valgrind 运行可执行文件时，会遇到以下错误消息。这些消息帮助开发者轻松识别内存访问错误的类型以及导致这些错误的代码行。这些错误消息块有助于快速纠正内存访问错误：

```
        Invalid read of size
        Invalid write of size
        Invalid free
        Conditional jump or move depends on uninitialised
        Access not within mapped region
        ```

2.  **堆摘要**`：`此摘要部分帮助开发者了解动态分配并成功释放的内存量。

```
        示例：退出时正在使用：0 字节，位于 0 个块中
        总堆使用量：2 次分配，3 次释放，1035 字节
        ```

3.  **泄漏摘要**`：`此摘要部分帮助开发者了解所有动态分配的内存块是否都已释放。它有助于了解有多少字节因未释放而丢失。

```
        示例：确定丢失：40 字节，位于 1 个块中
        间接丢失：0 字节，位于 0 个块中
        ```

4.  **错误摘要**`：`此摘要部分帮助开发者了解内存访问错误的总数。

```
        示例：来自 2 个上下文的 2 个错误
        ```

通过以上步骤，我们总结了如何在 C 应用程序上使用 Valgrind 工具。我们将在指针和动态内存访问章节中详细讨论 Valgrind 工具的使用。

在本节中，我们介绍了 Valgrind 工具以及如何使用它来检查与内存访问相关的错误。在后续章节中，我们将再次详细探讨 Valgrind 工具，以处理与内存访问相关的缺陷。接下来，让我们学习如何使用 `gcc` 和 `gcov` 工具执行 C 应用程序代码性能分析任务。



## 避免性能问题的代码覆盖率分析

在部署任何系统软件时，都需要在多个层面检查源代码，例如单行、代码块、分支和函数，以便从代码大小和执行时间方面识别性能问题。具体来说，开发人员会进行代码剖析活动，以实现完整的代码覆盖率和静态代码分析，从而识别代码的热点（大部分时间都在执行的代码）、未使用的代码和死代码（不可达的代码）。此外，这些统计数据有助于开发人员重写特定的代码块，通过消除冗余代码执行、重新排序代码块以及并行化特定代码块来减少执行时间。在计算和内存资源受限的情况下，为了满足代码的性能要求，开发人员通常使用诸如 `gcc` 和 `gcov` 之类的自动化工具来执行代码覆盖率活动。在本节中，我们将讨论如何使用 `gcc` 和 `gcov` 工具来执行代码覆盖率活动。具体来说，我们将执行以下活动：

*   **函数级统计检查**：它帮助开发人员快速识别耗时较长的函数。虽然它提供的是代码的高级统计信息，但有助于快速识别与关键和频繁使用的函数相关的代码热点。此外，开发人员可以快速处理执行时间成本较高的函数，以减少执行时间并识别并行化特定代码的可能性。总之，函数级统计有助于识别以下内容：
    *   大型代码中频繁使用的高成本函数

    *   移除未使用的函数

    *   降低关键且频繁使用的函数的执行成本

    *   并行化特定函数的执行

    *   在主代码中展开小型函数调用以避免函数调用开销的可能性

*   **条件分支执行统计检查**：接下来，为了检查函数级统计信息，识别函数的哪些代码块执行频繁非常重要。这有助于识别条件块在多次运行中的成本。在我们观察到的大多数软件开发中，条件分支是必要的。收集各种分支语句的统计信息可以深入了解如何重新排列条件语句和循环，将冗余代码移出分支和循环以减少执行时间，以及重新排列代码分支以实现代码并行化。对于高性能计算来说，这项特定活动对于最小化代码的时间复杂度至关重要。总之，它有助于识别：
    *   代码热点（条件、循环、表达式）

    *   移动或重新排列各种分支语句的代码

    *   并行化各种代码块的代码

*   **单行代码执行统计**：在分支级语句统计之后，有必要识别不可达的代码行，以及单行代码中算术、逻辑、条件、移位和赋值操作的成本。由于这是一项繁琐的工作，使用诸如 `gcov` 之类的自动化工具可以帮助开发人员轻松获取单行统计信息，并快速处理性能指标。总之，它有助于识别以下内容：
    *   帮助移除不必要的代码行和不可达代码

    *   用低成本表达式替换高成本表达式
        *   乘法或除法运算可以用移位运算替换

        *   比较和测试运算

    *   重写表达式以避免冗余计算

接下来，让我们通过重要活动来练习传递参数的各种方法。

### 代码覆盖率工具（gcc 和 gcov）使用步骤

在本节中，您将学习如何一起使用 `gcc` 和 `gcov` 来执行代码覆盖率和静态代码分析任务。我们需要执行以下编译和执行任务来准备一个用于执行代码覆盖率活动的程序：

gcc 和 gcov 的使用

1.  首先，使用 gcc 代码覆盖率选项处理您的程序：
    1.  使用 gcc 编译（示例文件：`important.c`）并启用代码覆盖率选项：

```
        #gcc --coverage important.c
        ```

2.  使用 `gcc` 生成带有代码覆盖率选项的可执行文件：

```
        #gcc --coverage important.c -c
        #gcc --coverage important.o
        ```

3.  必须至少执行一次您经过代码覆盖率处理的可执行文件：

```
        #./a.out
        Trail Runs:83
        ```

2.  在至少执行一次您的可执行文件后，该可执行文件的源文件才能与 `gcov` 工具一起使用。
    1.  首先，检查可供您使用的各种 `gcov` 选项：（这些是自解释选项。）

```
        #gcov
        Usage: gcov [OPTION...] SOURCE|OBJ...
        Print code coverage information.
        -a, --all-blocks              Show information for every basic block
        -b, --branch-probabilities    Include branch probabilities in output
        -c, --branch-counts           Output counts of branches taken
        rather than percentages
        -d, --display-progress        Display progress information
        -f, --function-summaries      Output summaries for each function
        -h, --help                    Print this help, then exit
        -i, --json-format             Output JSON intermediate format into .gcov.json.gz file
        -j, --human-readable          Output human readable numbers
        -k, --use-colors              Emit colored output
        -l, --long-file-names         Use long output file names for included source files
        -m, --demangled-names         Output demangled function names
        -n, --no-output               Do not create an output file
        -o, --object-directory DIR|FILE Search for object files in DIR or called FILE
        -p, --preserve-paths          Preserve all pathname components
        -q, --use-hotness-colors      Emit perf-like colored output for hot lines
        -r, --relative-only           Only show data for relative sources
        -s, --source-prefix DIR       Source prefix to elide
        -t, --stdout                  Output to stdout instead of a file
        -u, --unconditional-branches  Show unconditional branch counts too
        -v, --version                 Print version number, then exit
        -w, --verbose                 Print verbose informations
        -x, --hash-filenames          Hash long pathnames
        ```

2.  要收集函数级代码覆盖率统计信息，请使用以下命令，并指定您的示例源代码文件：

```
        #gcov -f important
        ```

3.  要收集分支级代码覆盖率统计信息，请使用以下命令，并指定您的示例源代码文件：

```
        #gcov -b important
        ```

4.  要收集所有块级代码覆盖率统计信息，请使用以下命令，并指定您的示例源代码文件：

```
        #gcov -a important
        ```

5.  要收集单行级代码覆盖率统计信息，请使用以下命令，并指定您的示例源代码文件：

```
        #gcov -l important
        File 'important.c'
        ```

6.  我们还可以组合多个选项并收集统计信息，如下所示：

```
        #gcov -abclf important
        ```

做得好！通过本次活动，我们学习了如何使用 `gcov` 工具及其选项来检查行级、分支级和函数级统计信息。

接下来，您将在以下动手活动中学习如何一起使用 `gcc` 和 `gcov` 来执行代码覆盖率和静态代码分析任务。



### 动手实践

在本节中，你将学习以下与代码覆盖率相关的活动：

1.  编写两个示例函数，分别命名为 `search` 和 `min`，并在 `main` 函数中通过随机次数调用这些函数来进行测试。

2.  检查单个函数级别的代码覆盖率统计信息。

3.  检查单个分支级别的代码覆盖率统计信息。

4.  检查单个行级别的代码覆盖率统计信息。

使用 gcov 进行 C 应用程序代码覆盖率和性能分析

1.  要进行代码覆盖率分析，请在 `important.c` 文件中编写以下示例函数：`search`、`min`、`main`：
    1.  一个示例线性 `search` 函数，用于搜索给定列表中是否存在某个元素。

```
        #include
        #include
        #include
        int search(int *p, int N, int ele)
        {
        if (p==NULL)
        return -1;
        else
        {
        int i;
        int index=-1;
        for (i=0;i<N;i++)
        {
        if (p[i]==ele)
        {
        index = i;
        return index;
        }
        }
        return index;
        }
        }
        ```

2.  示例 `min` 函数，用于从数字列表中查找最小元素：

```
        int min(int *p, int N)
        {
        if (p==NULL)
        return -1;
        else
        {
        int i;
        int min = p[0];
        int index=-1;
        for (i=0;i<N;i++)
        {
        if (p[i]<=min)
        {
        min = p[i];
        #index = i;
        }
        }
        return index;
        }
        }
        ```

3.  在 `main` 函数中通过随机次数调用你的示例函数进行测试，如下所示：

```
        int main()
        {
        int a[10]={10,2,3,4,5,6,1,8,7,6};
        int r = rand()%100;
        printf("Trail Runs:%d\n",r);
        for (int i=0;i<r;i++)
        {      int x = rand()%10;
        search(a,10,x);
        }
        r = rand()%100;
        printf("Trail Runs:%d\n",r);
        for (int i=0;i<r;i++)
        {
        min(a,10);
        }
        return 0;
        }
        ```

2.  使用 gcc 代码覆盖率选项编译 `important.c` 文件，并使用以下命令生成带有 gcc 代码覆盖率选项的可执行文件：

```
    #gcc --coverage important.c
    #gcc --coverage important.c -c
    #gcc --coverage important.o
    ```

3.  至少执行一次你的可执行文件（a.out）：

```
    #./a.out
    Trail Runs:83
    Trail Runs:88
    ```

4.  然后，首先收集单个函数级别的代码覆盖率统计信息：
    1.  从 `gcov` 结果中观察到，在 `main()` 函数中，所有行都 100% 被执行，而在 `min()` 中，90% 的代码行被执行，在 `search()` 中，88% 的代码行被执行。

2.  这有助于快速识别函数级别的个体统计信息，以找出使用频率最高和最低的函数。

```
    #gcov -f important
    Function 'main'
    Lines executed:100.00% of 12
    Function 'min'
    Lines executed:90.00% of 10
    Function 'search'
    Lines executed:88.89% of 9
    File 'important.c'
    Lines executed:93.55% of 31
    Creating 'important.c.gcov'
    ```

5.  然后，收集单个分支级别的代码覆盖率统计信息：
    1.  从 `gcov` 结果中观察到，在你的代码中，总共有 16 个分支、7 个函数调用和 31 行代码。

2.  这有助于快速识别调用级别和分支级别的统计信息。

```
    #gcov -b important
    File 'important.c'
    Lines executed:93.55% of 31
    Branches executed:100.00% of 16
    Taken at least once:87.50% of 16
    Calls executed:100.00% of 7
    Creating 'important.c.gcov'
    ```

6.  然后，收集单个行级别的代码覆盖率统计信息：

```
    #gcov -l important
    File 'important.c'
    Lines executed:93.55% of 31
    Creating 'important##important.c.gcov'
    ```

7.  最后，使用以下命令组合行、分支、函数、块级别的选项，将所有统计信息收集到一个代码覆盖率文件中：
    1.  从 `gcov` 结果中，你可以观察到它同时打印了所有级别的统计信息。

2.  然而，我们仍然没有观察到带有统计信息的单个分支级别和行级别的实际源代码。要检查源代码级别，你可以从以下文件中观察：`'important##important.c.gcov'`。我们将在下一个任务中检查它。

```
    #gcov -fabcl important
    Function 'main'
    Lines executed:100.00% of 12
    Function 'min'
    Lines executed:90.00% of 10
    Function 'search'
    Lines executed:88.89% of 9
    File 'important.c'
    Lines executed:93.55% of 31
    Branches executed:100.00% of 16
    Taken at least once:87.50% of 16
    Calls executed:100.00% of 7
    Creating 'important##important.c.gcov'
    ```

做得好！通过本次活动，我们练习了 `gcov` 工具及其选项，并使用一个示例 C 应用程序性能分析来检查行级别、分支级别和函数级别的统计信息。

接下来，让我们学习如何检查 `gcov` 生成的输出文件，以获取有关源代码及其代码覆盖率注释细节的更多信息。

检查 gcov 生成的输出文件

1.  打开 `important##important.c.gcov`
    1.  首先检查 `gcov` 生成文件的起始行：

```
        -:      0:Source:important.c
        -:      0:Graph:important.gcno
        -:      0:Data:important.gcda
        -:      0:Runs:1
        -:      1:#include
        -:      2:#include
        -:      3:#include
        ```

2.  让我们检查 `search` 函数的 gcov 统计信息：
        1.  检查 `search` 函数被执行了多少次。

2.  然后，检查单个计数并理解如下：
            1.  第一列的结果表示特定代码行被执行了多少次。

2.  第二列表示实际的源代码行号。

3.  第三列表示实际的代码行。

```
            83:      6:      if (p==NULL),
            ```

3.  检查 `search` 函数中存在的总块数及其统计信息。在这种情况下，总共存在三个块。

4.  类似地，检查分支级别的统计信息。

```
        function search called 83 returned 100% blocks executed 89%
        83:        4:int search(int *p, int N, int ele)
        -:        5:{
        83:        6:            if (p==NULL)
        83:        6-block  0
        branch  0 taken   0 (fallthrough)
        branch  1 taken  83
        #####:        7:                  return -1;
        %%%%%:        7-block  0
        -:        8:            else
        -:        9:            {
        -:       10:                  int i;
        83:       11:                  int index=-1;
        529:       12:                  for (i=0;i<N;i++)
        83:       12-block  0
        446:       12-block  1
        529:       12-block  2
        branch  0 taken 514
        branch  1 taken  15 (fallthrough)
        -:       13:                  {
        514:       14:                        if (p[i]==ele)
        514:       14-block  0
        branch  0 taken  68 (fallthrough)
        branch  1 taken 446
        -:       15:                        {
        68:       16:                              index = i;
        68:       17:                              return index;
        68:       17-block  0
        -:       18:                         }
        -:       19:                  }
        15:       20:                  return index;
        15:       20-block  0
        -:       21:            }
        -:       22:
        -:       23:}
        ```

2.  类似地，检查 `min` 和 `main()` 函数作为练习任务。

做得好！通过本次活动，我们学习了如何检查 `gcov` 生成的输出文件，以获取有关源代码及其代码覆盖率注释细节的更多信息。

接下来，你将学习如何使用 `gdb` 执行重要的 C 应用程序调试活动，涉及错误处理、运行时错误和崩溃。



## GDB：GNU 项目调试器

gdb 工具是开发者进行程序调试活动的便捷工具。在实时环境中，要确认代码能通过所有可能的测试用例，并且在部署的运行时环境中执行时不会出现任何运行时错误，是极具挑战性的。具体来说，要处理 C 应用程序代码的运行时错误，需要逐行、逐函数地检查代码执行过程，以仔细审查数据和代码。有时还需要使用核心转储文件来检查 C 应用程序的崩溃情况。为了系统性地处理和执行这些任务，学习 gdb 工具至关重要。在本节中，你将学习如何使用 gdb 工具执行以下活动。

*   遍历代码执行过程，检查 C 代码和数据

*   使用 gdb 轻松处理 C 应用程序崩溃

*   使用核心转储文件检查 C 应用程序运行时堆栈并处理运行时错误

### 遍历代码执行过程并检查代码与数据

要学习调试代码，有必要探索用于处理运行时错误活动的重要 gdb 命令：

*   在执行过程中检查源代码，以便在特定的代码行和函数处识别并设置调试点。
    *   你将使用以下 gdb 命令：`set listsize, list` 来显示一组代码行以检查源代码，或显示单行代码或函数以设置断点。

*   使用 `break` 和 `delete` 命令永久设置和移除断点。断点会被分配编号；断点编号有助于处理断点的移除、启用和禁用操作。
        *   使用 gdb 的 `enable` 和 `disable` 命令动态启用或禁用断点。

*   **条件断点**：也可以基于代码行上的特定条件来设置断点。

*   开始调试并逐行执行：
    *   `run`：此命令以调试模式开始执行源代码，并在断点处停止，以便检查相应的代码和数据。`run` 命令的快捷键是 `r`。

*   `next`：此命令有助于从断点处开始逐行执行。`next` 命令的快捷键是 `n`。

*   `continue`：此命令有助于连续执行一段代码，直到遇到下一个断点。`continue` 命令的快捷键是 `c`。

*   **step**：此命令有助于进入函数内部执行，然后使用 `n` 来检查函数内部的单行代码。`step` 命令的快捷键是 `s`。

*   在调试过程中，需要设置特定变量来检查代码执行情况，并打印结果变量、数据类型变量和指针变量，以及监视特定变量在表达式中的值变化。
    *   **设置变量值**：`set var variablename=value`。此命令有助于在运行时更改代码行为。它还有助于在运行时创建临时变量。

*   **打印变量值**：`print variablename`。此命令有助于在运行时观察数据、指针和寄存器的值。

*   **监视变量值**：`watch variablename`。此命令有助于在特定表达式改变变量时，自动观察该变量在该表达式处的动态变化。

*   **检查断点**：`info break`。此命令有助于显示所有可用的断点及其状态。在长时间调试包含多个断点的代码时，这对于跟踪断点信息非常有用。

*   检查运行时堆栈、寄存器、库和汇编代码：
    *   `info`：`info` 是一个非常重要的命令，用于检查运行时堆栈帧信息、寄存器以及与运行时代码链接的动态库。它还有助于显示函数的局部变量和参数。
        *   在调试代码时，我们可以使用以下 info 命令：`info locals, info args, info registers, info stack, info sharedlibrary`

*   `disassemble`：这是一个重要的命令，用于在运行时检查函数的汇编级代码。它有助于检查寄存器在汇编指令中的使用方式、是否启用了任何与堆栈保护检查相关的代码，以及任何高级代码是否被优化。
        *   与表达式优化相关的代码也可以在汇编语言代码中轻松检查。

*   例如，当你使用 gcc 代码优化运行代码时，除以 2 或乘以 2 的表达式可能会被转换为移位操作。这可以被清晰地检查到。

*   **另一个示例**：内联函数展开可以轻松检查。

*   堆栈局部变量和参数可以轻松检查。

*   循环优化相关的代码也可以轻松地在函数中检查。

让我们快速学习如何使用 gdb 命令进行常见的调试活动。

使用 gdb 演练一个 C 应用程序



1.  我们通过使用 `reliability3.c` 来执行以下活动。我们假设在之前的动手活动中，错误尚未被修复：
    1.  浏览 `ArrayAccess` 函数，并探索所有 gdb 代码遍历命令。
        1.  在行号、函数处设置断点，以及设置条件断点。

2.  使用 `continue` 和 `ignore` 命令，在调试步骤中跳过不必要的断点检查和代码行。

3.  结束执行。

2.  首先，使用以下命令编译代码以进行调试：

```
    #gcc -g reliability3.c
    ```

3.  使用 gdb 运行 `./a.out` 来调试 `ArrayAccess` 函数，操作如下：

```
    gdb ./a.out
    (gdb)
    ```

4.  从上述命令的结果中，你会看到 gdb 提示符。由于我们不知道 `ArrayAccess` 的行号，让我们按顺序使用以下 gdb 命令来检查它在哪里：
    1.  这些步骤并非必需，但为了检查如何使用 `listsize` 和 `list` 命令，我们执行这些步骤。

2.  接下来，我们直接使用以下命令在 `ArrayAccess` 函数处设置一个断点，并在第 14 行设置另一个示例断点。

3.  我们使用 `if i==7 && j==7` 设置一个条件断点。

```
        (gdb) b ArrayAccess
        Breakpoint 1 at 0x1189: file reliability3.c, line 6.
        (gdb) b 14
        Breakpoint 2 at 0x11cf: file reliability3.c, line 14.
        (gdb) b 22 if i==7 && j==7
        Breakpoint 3 at 0x125b: file reliability3.c, line 22.
        ```

4.  我们可以使用以下命令显示所有断点信息，并观察诸如 **Enb**、**type** 和 **line numbers** 等详细信息，然后通过按顺序执行以下命令来设置两个随机断点：

```
        gdb) info b
        Num       Type                 Disp Enb Address               What
        1         breakpoint           keep y   0x0000000000001189 in ArrayAccess at reliability3.c:6
        2         breakpoint           keep y   0x00000000000011cf in ArrayAccess at reliability3.c:14
        3         breakpoint           keep y   0x000000000000125b in ArrayAccess at reliability3.c:22
        stop only if i==7 && j==7
        (gdb) b 29
        Breakpoint 4 at 0x12c5: file reliability3.c, line 29.
        (gdb) b 30
        Breakpoint 5 at 0x1317: file reliability3.c, line 34.
        ```

5.  然后，删除这些随机断点，并使用 `info` 命令进行检查：

```
        (gdb) delete 4
        (gdb) disable 5
        (gdb) info b
        Num       Type                Disp Enb Address               What
        1         breakpoint          keep y   0x0000000000001189 in ArrayAccess at reliability3.c:6
        2         breakpoint          keep y   0x00000000000011cf in ArrayAccess at reliability3.c:14
        3         breakpoint          keep y   0x000000000000125b in ArrayAccess at reliability3.c:22
        stop only if i==7 && j==7
        5         breakpoint          keep n   0x0000000000001317 in ArrayAccess at reliability3.c:34
        ```

6.  设置完所有断点后，让我们使用 `run` 命令（`r` 快捷键）开始运行时执行：

```
        (gdb) r
        Starting program: a.out
        Breakpoint 1, ArrayAccess () at reliability3.c:6
        6       {
        ```

7.  从结果中，你可以观察到执行在断点 1 处停止，以便检查代码和数据。然后，使用 `next` 命令（`n` 快捷键）逐行执行，如下所示：

```
        (gdb) n
        8     float p=0.1;
        (gdb) n
        10          for (int i=0;i<8;i++)
        (gdb) n
        12          for (int j=0;j<8;j++)
        (gdb) n
        Breakpoint 2, ArrayAccess () at reliability3.c:14
        14                a[i][j]=i*j;
        ```

8.  你可以观察到，每次程序执行到第 14 行时都会停止，以便检查代码和数据。你可以使用 `ignore` 命令，在特定次数内跳过这个特定的断点 2：

```
        (gdb) ignore 2 64
        Will ignore next 64 crossings of breakpoint 2.
        ```

9.  现在你可以观察到，断点 2 在循环迭代中被跳过了。

10.  接下来，你可以使用 `until` 命令跳过特定数量的代码行，以加快调试过程：

```
        (gdb) n
        12          for (int j=0;j<8;j++)
        (gdb) n
        14                a[i][j]=i*j;
        (gdb) n
        15                p = p*i*j;
        (gdb) until 18
        ArrayAccess () at reliability3.c:18
        ```

11.  接下来，你可以使用 `continue` 命令（`c` 快捷键）跳过代码执行检查，直到下一个断点：

```
        (gdb) c
        Continuing.
        Breakpoint 3, ArrayAccess () at reliability3.c:22
        22                           printf("%d",a[i][j]);
        (gdb)
        ```

12.  从 `continue` 命令的结果中，你可以观察到下一个断点 3 位于 `i==7` 且 `j==7` 处；因此，代码执行在特定的循环迭代处停止了。你可以通过打印变量 `i` 和 `j` 的值来确认这一点，如下所示：

```
        (gdb) p i
        $1 = 7
        (gdb) p j
        $2 = 7
        (gdb)
        ```

13.  最后，你可以通过发出 `continue` 命令来停止调试，使执行到达代码末尾。

```
        (gdb) c
        Continuing.
        00000000012345670246810121403691215182104812162024280510152025303506121824303642071421283542490000000001234567024681012140369121518210481216202428051015202530350612182430364207142128354249[Inferior 1 (process 40845) exited normally]
        (gdb) Quit
        ```

```
    (gdb) set listsize 10
    (gdb) list 1
    1     #include
    2     #include
    ..
    5     void ArrayAccess()
    ```

做得好！通过这次动手活动，我们掌握了执行应用程序调试活动所需的所有基本 gdb 命令。

接下来，让我们学习如何使用 gdb 来检查应用程序的代码和数据。



### 使用 gdb 命令检查代码和数据

在本节中，我们将使用 gdb 彻底检查一个示例 C 应用程序的代码和数据，以便快速执行调试活动。具体来说，我们将执行以下两项活动：

1.  使用 gdb 命令检查 C 应用程序的代码和数据。

2.  使用 gdb 命令检查 C 应用程序的堆栈、寄存器及其汇编代码。

首先，我们来检查一个 C 应用程序的代码和数据。

使用 gdb 检查 C 应用程序的代码和数据

1.  我们通过使用 `reliability3.c` 来执行以下活动。我们假设之前的动手活动中存在的错误尚未修复：
    1.  浏览 `ArrayAccess` 函数并探索代码和数据：
        1.  显示该函数的局部变量。

2.  设置特定的变量值以控制运行时执行。

3.  打印变量和指针变量以检查它们的值。

4.  监视任何循环索引变量。

5.  结束执行。

2.  首先，使用以下命令编译代码以便进行调试：

```
    #gcc -g reliability3.c
    ```

3.  使用 `gdb` 运行 `./a.out` 来调试 `ArrayAccess` 函数，如下所示：

```
    #gdb ./a.out
    (gdb)b ArrayAccess
    Breakpoint 1 at 0x1189: file reliability3.c, line 6.
    ```

4.  设置所有断点后，让我们使用 `run` 命令（r 快捷键）开始运行时执行：
    1.  使用 `info` 检查 `ArrayAccess` 函数的所有局部变量，并打印数组变量的地址：

```
        6     {
        (gdb) info locals
        j = 0
        i = 0
        p = 0.100000001
        a = {{896, 896, 896, 896, 896, 896, 896, 896}, {896, 896, 896, 896, 896, 896, 896, 896}, {896, 896, 896, 896, 896, 896, 896, 896}, {896, 896, 896, 896, 0, 0, 256, 64}, {0, 0, 0, 0, 0, 0, 0, 0}, {0, 0,
        0, 0, 0, 0, 0, 0}, {0, 0, 0, 0, 1431650368, 21845, 15775231, 0}, {194, 0, -8761, 32767, -8762, 32767, 1431655677, 21845}}
        (gdb) p &a
        $3 = (int (*)[8][8]) 0x7fffffffdcb0
        ```

2.  然后按如下方式逐行执行：

```
        (gdb) n
        8     float p=0.1;
        (gdb) n
        10          for (int i=0;i<8;i++)
        (gdb) n
        12          for (int j=0;j<8;j++)
        (gdb) n
        14                a[i][j]=i*j;
        ```

3.  然后，在经历几次迭代后，手动设置循环索引变量的值以控制执行，如下所示：

```
        (gdb) set var i=10
        (gdb) set var j=20
        ```

4.  由于我们设置了较高的索引值，循环将在本次特定迭代后终止：

```
        (gdb) n
        15            p = p*i*j;
        (gdb) n
        12            for (int j=0;j<8;j++)
        ```

5.  如下所示观察变量 p 的值：

```
        (gdb) print p
        $1 = 20
        ```

6.  到达当前循环末尾后，在下一个循环中，让我们使用 `watch` 命令监视循环索引 j 的值，如下所示：

```
        18                      for (int i=0;i<8;i++)
        ..
        (gdb) n
        20                      for (int j=0;j<8;j++)
        (gdb) watch j
        Hardware watchpoint 2: j
        (gdb) n
        Hardware watchpoint 2: j
        Old value = 0
        New value = 1
        0x0000555555555294 in ArrayAccess () at reliability3.c:20
        20                      for (int j=0;j<8;j++)
        (gdb) n
        22                            printf("%d",a[i][j]);
        (gdb) n
        20                      for (int j=0;j<8;j++)
        (gdb) n
        Hardware watchpoint 2: j
        Old value = 1
        New value = 2
        0x0000555555555294 in ArrayAccess () at reliability3.c:20
        20                      for (int j=0;j<8;j++)
        ```

```
    (gdb) r
    Starting program: a.out
    Breakpoint 1, ArrayAccess () at reliability3.c:6
    ```

5.  从结果中你可以观察到，随着循环迭代的进行，j 的值会发生变化，然后 j 的旧值和新值会被打印出来。你可以使用 Ctrl-C 和 quit 命令中断调试。

干得好！通过本次动手活动，我们学会了如何通过检查应用程序的必要代码和数据来快速执行调试步骤。

接下来，让我们学习用于检查 C 应用程序运行时堆栈、寄存器和汇编代码的 gdb 选项。

使用 gdb 检查 C 应用程序的堆栈、寄存器和汇编代码

1.  我们通过使用 `reliability3.c` 来执行以下活动。我们假设之前的动手活动中存在的错误尚未修复：
    1.  浏览 `ArrayAccess` 函数并探索用于执行以下任务的 gdb 命令：
        1.  在 ArrayAccess 函数执行期间检查运行时堆栈帧

2.  列出寄存器并检查寄存器的内容

3.  检查是否有任何共享库正在使用

4.  检查 ArrayAccess 的起始和结束地址

5.  检查 ArrayAccess 对应的汇编语言代码

2.  首先使用以下命令编译代码以便进行调试：

```
    #gcc -g reliability3.c
    ```

3.  使用 gdb 运行 `./a.out` 来调试 `ArrayAccess` 函数，如下所示：

```
    #gdb ./a.out
    (gdb)b ArrayAccess
    Breakpoint 1 at 0x1189: file reliability3.c, line 6.
    ```

4.  设置所有断点后，让我们使用 `run` 命令（r 快捷键）开始运行时执行：
    1.  首先，使用 `info` 命令检查运行时堆栈帧：

```
        (gdb) info stack
        #0  ArrayAccess () at reliability3.c:14
        #1  0x00005555555554a6 in main () at reliability3.c:68
        ```

2.  从堆栈命令的结果中，你可以观察到由于 ArrayAccess 是从 main 函数调用的，因此首先将 main 堆栈帧压入运行时堆栈，然后压入 ArrayAccess 帧。

3.  接下来，使用以下命令检查寄存器的使用情况及其内容，并观察函数和运行时堆栈的地址：

```
        (gdb) info registers
        rax            0x0                     0
        rbx            0x5555555554b0          93824992236720
        rcx            0x5555555554b0          93824992236720
        rdx            0x7fffffffdee8          140737488346856
        rsi            0x7fffffffded8          140737488346840
        rdi            0x1                     1
        rbp            0x7fffffffddc0          0x7fffffffddc0
        rsp            0x7fffffffdc90          0x7fffffffdc90
        ..
        eflags         0x297                   [ CF PF AF SF IF ]
        cs             0x33                    51
        ss             0x2b                    43
        ds             0x0                     0
        es             0x0                     0
        fs             0x0                     0
        gs             0x0                     0
        ```

4.  使用以下命令打印堆栈指针、基址指针和指令指针的内容。

```
        (gdb) p $rsp
        $1 = (void *) 0x7fffffffdc90
        (gdb) p $rbp
        $2 = (void *) 0x7fffffffddc0
        (gdb) p $rip
        $3 = (void (*)()) 0x5555555551cf 
        ```

5.  使用以下命令检查是否有任何共享库已加载用于你的代码执行，并观察加载了几个重要的共享库（`libc`）：

```
        (gdb) info sharedlibrary
        From                To                  Syms Read   Shared Object Library
        0x00007ffff7fd0100  0x00007ffff7ff2684  Yes         /lib64/ld-linux-x86-64.so.2
        0x00007ffff7dc3630  0x00007ffff7f3827d  Yes         /lib/x86_64-linux-gnu/libc.so.6
        ```

6.  然后，打印 `ArrayAccess` 函数的起始和结束地址：

```
        (gdb) info line
        Line 14 of "reliability3.c" starts at address 0x555555555189  and ends at 0x5555555551XX .
        ```

7.  然后，使用 `disassemble` 命令显示与 ArrayAccess 等效的汇编代码：



```
        (gdb)disassemble ArrayAccess
        Dump of assembler code for function ArrayAccess:
        0x0000555555555189 :  endbr64
        0x000055555555518d :  push   %rbp
        0x000055555555518e :  mov    %rsp,%rbp
        0x0000555555555191 :  sub    $0x130,%rsp
        0x0000555555555198 : mov    %fs:0x28,%rax
        0x00005555555551a1 : mov    %rax,-0x8(%rbp)
        0x00005555555551a5 : xor    %eax,%eax
        ```

```
    (gdb) r
    Starting program: a.out
    Breakpoint 1, ArrayAccess () at reliability3.c:6
    ```

5.  观察显示出的汇编代码行。为简便起见，我们只展示了 ArrayAccess 汇编代码的起始行。然后，你可以使用 Ctrl-C 和 quit 命令终止调试步骤。

干得好！通过本次动手实践，我们学习了重要的 gdb 命令，用于检查应用程序运行时栈大小、寄存器以及汇编代码，从而更深入地检查应用程序代码以进行调试活动。

接下来，让我们学习用于处理应用程序崩溃的 gdb 选项。

### 处理应用程序运行时错误

在本节中，我们使用 gdb 处理 C 应用程序的运行时错误。具体来说，我们将执行以下三项活动：

1.  检查 C 应用程序的运行时栈大小

2.  处理 C 应用程序的运行时崩溃

3.  从核心转储文件处理 C 应用程序崩溃

首先，让我们学习如何使用 gdb 检查应用程序运行时栈并确定栈使用情况。

检查运行时栈并确定栈大小使用情况

1.  我们将执行以下活动：
    1.  编写一个递归函数，用于计算给定数字的阶乘。

2.  在递归函数 factorial 内部，我们有意包含一个大型局部数组，以展示不必要的变量对运行时栈使用的影响。

3.  使用 gdb 命令查找运行时栈大小。

2.  首先，编写以下 C 代码并保存为 `recfunc.c`：

```
    #include
    long unsigned int fact(long unsigned int n)
    {
    int a[256];
    if (n==0 || n==1)
    return 1;
    else
    return n*fact(n-1);
    }
    int main()
    {
    fact(7);
    }
    ```

3.  首先，使用以下命令编译代码以便进行调试：

```
    #gcc -g recfunc.c
    ```

4.  使用 gdb 运行 `./a.out`，以调试 factorial 函数的栈大小，操作如下：

```
    #gdb ./a.out
    ```

5.  要查找最大运行时栈大小使用情况，我们可以直接在代码第 8 行设置一个断点，当 n==2 时停止执行：

```
    (gdb) list
    1     #include
    2     long unsigned int fact(long unsigned int n)
    3     {
    4         int a[256];
    5         if (n==0 || n==1)
    6             return 1;
    7         else
    8             return n*fact(n-1);
    9     }

(gdb) b 8 if n==2
    Breakpoint 1 at 0x114e: file recfunc.c, line 8.
    ```

6.  设置断点后运行代码：

```
    (gdb) r
    Starting program: a.out
    Breakpoint 1, fact (n=2) at recfunc.c:8
    8           return n*fact(n-1);
    (gdb) info stack
    #0  fact (n=2) at recfunc.c:8
    #1  0x000055555555519c in fact (n=3) at recfunc.c:8
    #2  0x000055555555519c in fact (n=4) at recfunc.c:8
    #3  0x000055555555519c in fact (n=5) at recfunc.c:8
    #4  0x000055555555519c in fact (n=6) at recfunc.c:8
    #5  0x000055555555519c in fact (n=7) at recfunc.c:8
    #6  0x00005555555551cc in main () at recfunc.c:13
    ```

7.  要确定从帧 6 到帧 0 消耗的栈大小，可以按顺序执行以下命令：
    1.  首先，收集帧 6 正在使用的栈底地址，操作如下：

```
        (gdb) fr 6
        #6  0x00005555555551cc in main () at recfunc.c:13
        13          fact(7);
        ```

2.  使用以下命令将帧 6 的栈指针地址收集到 gdb 变量 $1 中：

```
        (gdb) p $sp
        $1 = (void *) 0x7fffffffde10
        ```

3.  然后，收集帧 0 正在使用的栈顶地址，操作如下：

```
        (gdb) fr 0
        #0  fact (n=2) at recfunc.c:8
        8           return n*fact(n-1);
        ```

4.  使用以下命令将帧 0 的栈指针地址收集到 gdb 变量 $2 中：

```
        (gdb) p $sp
        $2 = (void *) 0x7fffffffc4f0
        ```

5.  可以使用以下命令计算以字节为单位的总栈空间消耗：

```
        (gdb) p $1-$2
        $3 = 6432
        (gdb)
        ```

干得好！通过本次动手实践，我们学习了如何使用 gdb 命令查找应用程序运行时栈使用情况的详细信息。

接下来，让我们学习如何使用 gdb 处理 C 应用程序的运行时错误。

使用 gdb 快速处理运行时 C 应用程序崩溃

1.  使用 gdb 运行 ./a.out，操作如下：
    1.  要检测导致崩溃的代码行，只需执行以下名为 backtrace（简写为 bt）的 gdb 命令：



```
        (gdb) bt
        #0  __GI_raise (sig=sig@entry=6) at ../sysdeps/unix/sysv/linux/raise.c:50
        #1  0x00007ffff7dc3859 in __GI_abort () at abort.c:79
        #2  0x00007ffff7e2e26e in __libc_message (action=action@entry=do_abort, fmt=fmt@entry=0x7ffff7f5808f "*** %s ***: terminated\n") at ..
        #3  0x00007ffff7ed0aba in __GI___fortify_fail (msg=msg@entry=0x7ffff7f58077 "stack smashing detected") at fortify_fail.c:26
        #4  0x00007ffff7ed0a86 in __stack_chk_fail () at stack_chk_fail.c:24
        #5  0x000055555555538d in StringChecks (buff=0x555555556037 "abcdefghijk") at reliability3.c:40
        #6  0x00005555555554a8 in main () at reliability3.c:69
        ```

2.  首先观察`main()`中哪个函数导致了崩溃。它在第 69 行；函数名是`StringChecks`。

3.  然后，你可以检查`StringChecks`中导致程序崩溃的具体行。由于运行时堆栈崩溃，无法直接定位，但你可以检查函数内部`ibuff`的大小为 10 字节，而我们传递的字符串长度为 12 字节。

4.  你可以将`main()`中的`p1`参数修改为如下新字符串来纠正错误。

```
        char *p1 = "abcdefghij";
        ```

```
    #gdb ./a.out
    (gdb) r
    *** stack smashing detected ***: terminated
    Aborted (core dumped)
    ```

2.  在`reliability3.c`中保存更改后，使用以下命令编译代码以进行调试：

```
    #gcc -g reliability3.c
    ```

3.  使用`gdb`运行`./a.out`，操作如下：
    1.  这次崩溃检测到了导致崩溃的行号和函数：`DataRangesOperations (N=1024) at reliability3.c:51`

2.  现在我们可以通过检查`N`和`d`的值轻松纠正错误，操作如下：

```
        (gdb) print d
        $1 = 0
        (gdb) print N
        $2 = 1024
        ```

3.  从`N`和`d`的值中，我们可以确认`d`不应为零。我们可以在`reliability3.c`的`DataRangesOpearions`函数中进行相应修改，并保存如下：

```
        if (d!=0)
        {
        N = N%d;
        res = d/N;
        }
        ```

```
    #gdb ./a.out
    (gdb) r
    Starting program: a.out
    Program received signal SIGFPE, Arithmetic exception.
    0x00005555555553c6 in DataRangesOperations (N=1024) at reliability3.c:51
    51          N = N%d;
    ```

4.  在`reliability3.c`中保存更改后，使用以下命令编译代码以进行调试：

```
    #gcc -g reliability3.c
    ```

5.  使用`gdb`运行`./a.out`，操作如下：
    1.  这次崩溃没有检测到导致崩溃的行号和函数。使用`backtrace`（`bt`）命令获取函数调用栈的详细信息：

```
        (gdb) bt
        #0  __GI_raise (sig=sig@entry=6) at ../sysdeps/unix/sysv/linux/raise.c:50
        #1  0x00007ffff7dc3859 in __GI_abort () at abort.c:79
        #2  0x00007ffff7e2e26e in __libc_message (action=action@entry=do_abort, ..
        #3  0x00007ffff7e362fc in malloc_printerr (str=str@entry=0x7ffff7f5a5d0 "free(): double free detected in tcache 2") at malloc.c:5347
        #4  0x00007ffff7e37f6d in _int_free (av=0x7ffff7f8db80 , ..
        #5  0x0000555555555554 in main () at reliability3.c:81
        ```

2.  从`bt`的详细信息中，我们可以识别出错误的代码行在`main()`的第 81 行。跟踪消息中也有线索提到“double free”。因此，我们可以删除那个重复释放的语句并运行代码。

```
        //free(p2);
        ```

```
    #gdb ./a.out
    (gdb) r
    (gdb) r
    Program received signal SIGABRT, Aborted.
    __GI_raise (sig=sig@entry=6) at ../sysdeps/unix/sysv/linux/raise.c:50
    50    ../sysdeps/unix/sysv/linux/raise.c: No such file or directory.
    ```

6.  在`reliability3.c`中保存更改后，使用以下命令编译代码以进行调试：

```
    #gcc -g reliability3.c
    ```

7.  使用 gdb 运行`./a.out`，操作如下：
    1.  从结果中，我们可以观察到不再有崩溃。至此，我们完成了导致崩溃的代码行的识别和纠正。但你可能已经注意到数组大小为 10，但它却显示了 10 个元素。

2.  因此，我们首先讨论了使用 gcc 选项（如`sanitize=undefined`和 address）来检查所有可靠性问题，以便在开发期间纠正这些错误。

```
    #gdb ./a.out
    (gdb) r
    1 2 3 4 5 6 7 8 9 10 504834048 1585547054 Accessing elements of the array %&'()*+,-.
    ```

8.  我们还可以运行`-analyzer`在编译时检测一些可能的运行时错误，操作如下：

```
    gcc-10 -fanalyzer reliability3.c
    reliability3.c: In function ‘StringChecks’:
    reliability3.c:38:2: warning: use of possibly-NULL ‘buff’ where non-null expected [CWE-690] [-Wanalyzer-possible-null-argument]
    38 |  strcpy(ibuff,buff);
    reliability3.c: In function ‘main’:
    reliability3.c:83:7: warning: use after ‘free’ of ‘p2’ [CWE-416] [-Wanalyzer-use-after-free]
    83 |  p2[0]='a';
    ```

9.  如下方代码所示纠正这些错误，并保存文件以获得无错误的程序：

```
    if (p2!=NULL)
    {
    StringChecks(p2);
    free(p2);
    }
    //      p2[0]='a';
    ```

1.  我们将执行以下活动：
    1.  识别可能导致程序崩溃的代码行。

2.  处理特定的代码行以纠正错误。

3.  重复步骤 a 和 b，直到所有运行时错误都被纠正。

2.  首先使用以下命令编译代码（不带调试选项）：

```
    #gcc reliability3.c
    ```

3.  运行`./a.out`，观察程序在没有任何线索的情况下崩溃。

```
    #./a.out
    *** stack smashing detected ***: terminated
    Aborted (core dumped)
    ```

4.  为了快速识别导致崩溃的代码行，首先使用以下命令编译代码以进行调试：

```
    #gcc -g reliability3.c
    ```

干得好！通过这次动手实践，我们学会了如何使用 gdb 快速处理应用程序崩溃。

接下来，让我们学习如何从核心转储文件中处理 C 应用程序崩溃。

使用核心转储文件处理 C 应用程序的运行时崩溃

1.  我们将执行以下活动：
    1.  在 segfaults.c 中编写示例代码以生成核心转储文件，并用于调试。

```
        #include
        #include
        #include
        void StrProcess1(char *p)
        {
        int i;
        char a[10];
        strcpy(a,p);
        for (i=0;i<strlen(p);i++)
        {
        printf("String Access %c",a[i]);
        }
        printf("\n");
        }
        int main()
        {
        char *p1; char *p2;
        p1=(char*)malloc(sizeof(char)*10);
        memset(p1,'a',10);
        StrProcess1(p1);
        StrProcess1(p2);
        StrProcess1("abcdefghijk");
        }
        ```

2.  要生成核心转储文件，需要使用`ulimit`命令设置以下堆栈限制：

```
    #ulimit -c unlimited
    ```

3.  然后启用调试编译代码，并运行可执行文件`./a.out`：

```
    #gcc -g segfaults.c
    #./a.out
    Core was generated by `./a.out'.
    ```

4.  从结果中，你可以观察到生成了一个核心转储文件；让我们使用以下命令检查这些详细信息：

```
    #ls
    -rw------- 1 iiitdmk iiitdmk 389120 Feb 25 16:04 core
    ```

5.  接下来，直接使用核心转储文件检测导致崩溃的代码行，操作如下：

```
    #gdb ./a.out core
    #0  __strcpy_avx2 () at ../sysdeps/x86_64/multiarch/strcpy-avx2.S:301
    301  ../sysdeps/x86_64/multiarch/strcpy-avx2.S: No such file or directory.
    ```

6.  你可以使用`backtrace`命令检测导致崩溃的代码行，操作如下：



```
    (gdb) bt
    #0  __strcpy_avx2 () at ../sysdeps/x86_64/multiarch/strcpy-avx2.S:301
    #1  0x0000564e8cc1923c in StrProcess1 (p=0x0) at segfaults.c:8
    #2  0x0000564e8cc192ee in main () at segfaults.c:22
    ```

7.  你甚至可以检查栈帧，查看局部变量和参数的详细信息，以获取更多关于 bug 的细节：

```
    (gdb) fr 1
    #1  0x0000564e8cc1923c in StrProcess1 (p=0x0) at segfaults.c:8
    8           strcpy(a,p);
    (gdb) info locals
    i = 10
    a = "aaaaaaaaaa"
    (gdb) info args
    p = 0x0
    ```

8.  从参数细节中，我们可以轻松地识别出崩溃是由于传递了一个 NULL 指针变量导致的。

做得好！通过这次动手实践，我们学会了如何使用 gdb 从核心转储文件中处理 C 应用程序的崩溃。

在本节中，我们学习了各种 `gdb` 命令，用于处理调试应用程序的活动，例如在运行时检查代码和数据、快速遍历代码以及识别与崩溃相关的代码行。具体来说，我们学习了如何确定应用程序的运行时栈大小，以及如何使用核心转储文件查找崩溃原因。这些动手任务有助于提高你的应用程序调试技能。

## 总结

在本章中，我们使用重要工具 `gcc`、`gdb`、`gcov` 和 `valgrind` 练习了 C 编程，以处理 C 应用程序的代码优化、可靠性、运行时错误和安全相关任务。具体来说，我们针对这些开源工具的使用，练习了精心设计的动手活动，以处理 C 应用程序的复杂任务，例如性能调优、检查可靠性和安全性以及处理运行时崩溃。本章的活动帮助 C 开发者轻松处理大型 C 应用程序的开发和部署活动。

在下一章中，我们将介绍一个强大的 C 工具：指针，用于实现各种示例系统开发活动，例如内存管理、数据访问、处理复杂数据结构以及在 C 编程中函数间高效交换大量数据。

## 实践任务

1.  使用 gcc 代码优化选项，检查以下函数的执行时间：
    *   阶乘、斐波那契、最大公约数、字符串反转和汉诺塔

    *   确定是否可以减少栈大小来执行递归函数

2.  使用 gcc 代码优化，检查以下活动中的循环顺序，并比较它们的执行时间：
    *   使用 C 函数实现三个不同列表的叉积，并检查为了获得更好的性能，循环应以何种顺序编写。

    *   使用 C 函数实现三个不同列表的叉积，并从所有三个列表中找出公共元素，并检查为了获得更好的性能，循环应以何种顺序编写。

3.  创建一个包含示例字符串函数（如字符串反转、isPalindrome、字符串复制等）的静态和动态共享库。
    *   从代码和执行时间方面测试库

4.  使用 gcc 编译器安全选项和其他选项，对问题 1、问题 2 和问题 3 进行可靠性检查。

5.  代码覆盖率分析以避免性能问题
    *   实现冒泡排序函数，并通过进行代码覆盖率分析来测试它，以改进性能。

    *   实现二分查找函数，并通过进行代码覆盖率分析来测试它，以改进性能。

    *   实现矩阵乘法，并通过进行代码覆盖率分析来测试它，以改进性能。

