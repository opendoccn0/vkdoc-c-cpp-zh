# 函数尾声

70d: 90 nop

70e: c9 leave

70f: c3 ret

请记住，源代码如列表 15-2\. W 所示。我们感兴趣的是观察全局变量是如何被访问的。

首先，请注意 `printf` 的第一个参数（即格式字符串的地址，位于 **[.rodata** 段）的访问方式并](http://dx.doi.org/10.1007/978-1-4842-2403-8_5#Par117)非典型方式。

在这种情况下，我们过去通常使用一个绝对地址值（该值会在重定位期间由链接器填充，如第 5.3.2 节所述）。然而，这里使用的是相对于 `rip` 的地址。我们知道，作为第一个参数的 `rdi` 应该保存格式字符串的地址。因此，这个地址通过地址 `[rip + 0x32]` *存储在内存中*。这个位置是 GOT 的一部分。

第 15 章 ■ 共享对象与代码模型

现在，让我们看看如何从动态库代码中访问全局变量。实际上，其机制完全相同，尽管需要多一次内存读取。首先，我们在 `mov rax,QWORD PTR [rip+0x2008e0]` 中读取 GOT 的内容，以获取 `global` 的地址，然后通过 `mov eax,DWORD PTR [rax]` 再次访问内存来读取其值。

对于全局变量来说相当简单。然而，对于函数，实现起来要稍微复杂一些。

15.4.2 调用外部函数

虽然完全相同的方法也可以用于函数，但为了实现惰性的、按需的函数查找，实现了一个额外的特性。让我们首先讨论其原因。

正如我们在本章中所见，查找符号定义并非易事。通常，导出的函数数量远多于全局变量，并且在程序执行期间实际调用的函数只占其中一小部分（例如，错误处理函数）。通常，当程序员获取一个动态库用于其程序时，他们常常会获得一个第三方库，其中包含的函数远多于他们实际需要调用的。

我们通过特殊的程序链接表（PLT）增加了另一层间接寻址。它位于 **[.text**](http://dx.doi.org/10.1007/978-1-4842-2403-8_5#Par117) 段中。共享库调用的每个函数在 PLT 中都有一个条目。每个条目是一小段可执行代码，它是静态链接的，因此可以直接调用。我们不调用其地址存储在 GOT 中的函数，而是调用它的存根条目。

为了说明这一点，我们在列表 15-4 中勾勒出一个 PLT。

***列表 15-4.*** plt_sketch.asm

; 程序中的某处

call func@plt

; PLT

PLT_0: ; 公共部分

call resolver

...

PLT_n: func@plt:

jmp [GOT_n]

PLT_n_first:

; 此处准备解析器的参数

jmp PLT_0

GOT:

...

GOT_n:

dq PLT_n_first

![](img/index-316_1.png)

第 15 章 ■ 共享对象与代码模型

那么，这里发生了什么？

*   函数调用绕过 GOT 直接引用 PLT 条目。
*   第零个 PLT 条目定义了所有条目的“公共代码”。它们最终都会跳转到这个条目。
*   第 *n* 个条目以跳转到存储在第 *n* 个 GOT 条目中的地址开始。该条目的默认值是此跳转指令之后的下一条指令的地址！在我们的示例中，它由标签 `PLT_n_first` 表示。因此，第一次调用该函数时，我们会跳转到下一条指令，实际上执行了一个 NOP 操作。
*   这段代码为动态加载器准备参数，并跳转到 `PLT_0` 中的公共代码。
*   在 `PLT_0` 中，加载器被调用。它执行查找并解析函数地址，用实际的函数地址填充 `GOT_n`。

下一次函数调用将不再涉及动态加载器：将调用 `PLT_n` 存根，它会立即跳转到已解析的函数，该函数的地址现在位于 GOT 中。

请参考图 15-2 和 15-3 以了解由于符号解析过程导致的 PLT 变化示意图。

***图 15-2.** 运行时链接函数前的 PLT*

![](img/index-317_1.png)

第 15 章 ■ 共享对象与代码模型

***图 15-3.** 运行时链接函数后的 PLT*

■ **问题 293** 在 `man ld.so` 中阅读关于环境变量（例如 `LD_BIND_NOT`）的信息，这些变量可以改变加载器的行为。

15.4.3 PLT 示例

为了完全公平起见，我们将研究为第 15.3 节中示例生成的代码。

`main` 函数调用 `libfun`，正如我们所料，这是通过 PLT 执行的。

`.text` 段的反汇编：

00000000004006a6 <main>:

push rbp

mov rbp,rsp

mov edi,0x2a

call 400580 <libfun@plt>

mov eax,0x0

pop rbp

ret

第 15 章 ■ 共享对象与代码模型

接下来，让我们看看 PLT 的样子。`libfun` 的 PLT 条目被称为 `libfun@plt`。在列表 15-5 中找到它。

***列表 15-5.*** plt_rw.asm

`.init` 段的反汇编：

0000000000400550 <_init>:

sub rsp,0x8

mov rax,QWORD PTR [rip+0x200a9d] # 600ff8 <_DYNAMIC+0x1e0>

test rax,rax

je 400565 <_init+0x15>

call 4005a0 <__libc_start_main@plt+0x10>

add rsp,0x8

ret

`.plt` 段的反汇编：

0000000000400570 <libfun@plt-0x10>:

push QWORD PTR [rip+0x200a92] # 601008 <_GLOBAL_OFFSET_TABLE_+0x8>

jmp QWORD PTR [rip+0x200a94] # 601010 <_GLOBAL_OFFSET_TABLE_+0x10>

nop DWORD PTR [rax+0x0]

0000000000400580 <libfun@plt>:

jmp QWORD PTR [rip+0x200a92] # 601018 <_GLOBAL_OFFSET_TABLE_+0x18>

push 0x0

jmp 400570 <_init+0x20>

0000000000400590 <__libc_start_main@plt>:

jmp QWORD PTR [rip+0x200a8a] # 601020 <_GLOBAL_OFFSET_TABLE_+0x20>

push 0x1

jmp 400570 <_init+0x20>

`.got` 段的反汇编：

0000000000600ff8 <.got>:

...

`.got.plt` 段的反汇编：

0000000000601000 <_GLOBAL_OFFSET_TABLE_>:

...

第一条指令是跳转到 GOT 的第三个元素（因为每个条目是 8 字节，偏移量为 0x18）。然后执行 `push` 指令，其操作数是 PLT 中的函数编号。对于 `libfun`，它是 0x0；对于 `libc_start_main`，它是 0x1。

`libfun@plt` 中的下一条指令是跳转到 `_init+0x20`，这看起来很奇怪，但如果我们检查实际的 `_init` 地址，我们会发现：

*   `_init` 位于 0x400550。
*   `_init+0x20` 位于 0x400570。
*   `libfun@plt-0x10` 也位于 0x400570，因此它们是相同的。

第 15 章 ■ 共享对象与代码模型

*   这个地址也是 `.plt` 段的起始地址，根据之前的解释，它应该对应于所有 PLT 条目共享的“公共”代码。它将另一个 GOT 值压入栈中，并从 GOT 中获取动态加载器的地址并跳转到它。

`objdump` 发出的注释显示，最后两个值引用了地址 0x601008 和 0x601010。正如我们所见，它们应该存储在 `.got.plt` 段中的某处，该段是与 PLT 条目相关的 GOT 部分。列表 16 显示了该段的内容。

***列表 15-6.*** got_plt_dump_ex.c

`.got.plt` 段的内容：

0x601000 180e6000 00000000 00000000 00000000

0x601010 00000000 00000000 86054000 00000000

0x601020 96054000 00000000

仔细观察，我们看到从地址 0x601018 开始，有以下字节：`86 05 40 00 00 00 00 00`

记住 Intel 64 使用小端序，我们得出结论，这里存储的实际四字是 0x400586，这实际上是 `libfun@plt + 6` 的地址，换句话说，就是 `push 0x0` 指令的地址。这说明了这样一个事实：GOT 中函数的初始值指向它们各自 PLT 条目的第二条指令。

15.5 预加载

设置 `LD_PRELOAD` 变量允许你在任何其他库（包括 C 标准库）之前预加载共享对象。来自此库的函数在查找时具有优先级，因此它们可以覆盖在正常加载的共享对象中定义的函数。

如果有效用户 ID 和真实用户 ID 不匹配，动态加载器会忽略 `LD_PRELOAD` 值。这是出于安全原因。

我们将编写并编译一个简单的程序，如列表 15-7 所示。

***列表 15-7.*** preload_launcher.c

#include <stdio.h>

int main(void) {

puts("Hello, world!");

return 0;

}

它没有做什么特别的事情，但重要的是它使用了 C 标准库中定义的 `puts` 函数。我们将用我们自己的 `puts` 版本来覆盖它，该版本忽略其输入并简单地输出一个固定字符串。

当这个程序启动时，会执行标准的 `puts` 函数。

第 15 章 ■ 共享对象与代码模型

现在让我们创建一个简单的动态库，其内容如列表 15-8 所示。它用另一个替代函数代理了 `puts` 函数，该替代函数忽略其参数并始终输出一个固定字符串。

***列表 15-8.*** prelib.c

#include <stdio.h>

int puts( const char* str ) {

return printf("We took control over your C library! \n");

}

我们使用以下命令编译它：

> gcc -o preload_launcher preload_launcher.c

> gcc -c -fPIC prelib.c

> gcc -o prelib.so -shared prelib.o

请注意，可执行文件*没有*链接到该动态库。列表 15-9 显示了设置 `LD_PRELOAD` 变量的效果。

***列表 15-9.*** ld_preload_effect

> export LD_PRELOAD=

> ./a.out

Hello, world!

> export LD_PRELOAD=$PWD/prelib.so

> ./a.out

We took control over your C library!

正如我们所见，如果 `LD_PRELOAD` 包含一个定义了某些函数的共享对象的路径，它们将覆盖进程地址空间中存在的其他函数。

■ **问题 294** 参考作业。使用此技术针对 coreutils 中的一些标准工具测试你的 `malloc` 实现。

■ **问题 295** 阅读关于 `dlopen`、`dlsym`、`dlclose` 函数的信息。

15.6 符号寻址总结

在我们开始汇编和 C 示例之前，让我们总结一下考虑符号寻址的可能情况。主可执行文件通常不可重定位或位置无关，并由一个固定的绝对地址加载，例如 0x40000。4 T 如今的动态库是使用位置无关代码构建的，因此其 **[.text** 段](http://dx.doi.org/10.1007/978-1-4842-2403-8_5#Par117)可以放置在任何地方；在其他段中可能需要重定位。

符号可以是：

1.  在可执行文件中定义并在本地使用。
    这很简单，因为符号将绑定到绝对地址。数据寻址将是绝对的，代码跳转和调用通常使用相对于 `rip` 的偏移量生成。

4 这并非总是如此，例如，OS X 建议所有可执行文件都做成位置无关的。

第 15 章 ■ 共享对象与代码模型

2.  在动态库中定义并仅在本地使用（对外部对象不可用）。
    在存在 PIC 的情况下，通过使用 `rip` 相对寻址（对于数据）或相对偏移量（对于函数调用）来完成。更一般的情况将在后面的 15.10 节中讨论。
    NASM 使用 `rel` 关键字来实现 `rip` 相对寻址。这不涉及 GOT 或 PLT。

3.  在可执行文件中定义并全局使用。
    如果用户是外部的，则需要使用 GOT（对于函数还需要 PLT）。对于内部使用，规则相同：我们不需要 GOT 或 PLT 来寻址同一个目标文件内的内容。

4.  在动态库中定义并全局使用。
    这应该是链表项的一部分，而不是一个独立的段落。

15.7 示例

用汇编语言编写一个动态库是完全可能的，它将是位置无关的，并使用 GOT 和 PLT 表。

■ **使用 gcc 链接** 推荐链接库的方式是使用 GCC。然而，在本章中，我们有时会使用更原始的 `ld` 来更详细地展示实际完成的工作。当涉及 C 运行时，永远不要使用 `ld`。

我们也将一如既往地局限于 Intel 64。在引入 `rip` 相对寻址之前，编写 PIC 代码要稍微困难一些。

15.7.1 调用函数

在第一个示例中，将展示以下特性：

*   在同一个库内寻址动态库数据。
*   从主可执行文件调用动态库的函数。

此示例由 `main.asm`（列表 15-10）和 `lib.asm`（列表 15-11）组成。提供了 Makefile（列表 15-12）来展示构建过程。请注意，除非你使用 GCC 链接文件（它会处理适当的动态链接器路径），否则*必须*显式提供动态链接器。更多解释请参见第 15.7.2 节。

第 15 章 ■ 共享对象与代码模型

***列表 15-10.*** ex1-main.asm

extern _GLOBAL_OFFSET_TABLE_

global _start

extern sofun

section .text

_start:

call sofun wrt ..plt

; `exit` 系统调用

mov rdi, 0

mov rax, 60

syscall

我们注意到的第一件事是，`extern _GLOBAL_OFFSET_TABLE_` 通常在每个动态链接的文件中导入。5

主文件导入名为 `sofun` 的符号。然后，`call` 不仅包含函数名，还包含 `wrt ..plt` 限定符。

使用 `wrt ..plt` 引用符号会强制链接器创建一个 PLT 条目。相应的表达式将被计算为相对于代码当前位置的 PLT 条目偏移量。在静态链接之前，这个偏移量是未知的，但将由静态链接器填充。这种重定位的类型应该是 `rip` 相对重定位（类似于 `call` 或 `jmp` 类指令中使用的类型）。ELF 结构不提供通过绝对地址寻址 PLT 条目的方法。

***列表 15-11.*** ex1-lib.asm

extern _GLOBAL_OFFSET_TABLE_

global sofun:function

section .rodata

msg: db "SO function called", 10

.end:

section .text

sofun:

mov rax, 1

mov rdi, 1

lea rsi, [rel msg]

mov rdx, msg.end - msg

syscall

ret

请注意，全局符号 `sofun` 被标记为 `:func`（冒号前不应有空格）。

如果导出的函数需要被其他对象动态访问，像这样标记它们非常重要。

`.end` 标签允许我们静态计算字符串长度，以便将其提供给 `write` 系统调用。重要的变化是使用了 `rel` 关键字。

5[此名称特定于 ELF，对于其他系统应更改。参见 [27](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par28) 的第 9.2.1 节]。

第 15 章 ■ 共享对象与代码模型

代码是位置无关的，因此 `msg` 的绝对地址可以是任意的。它相对于代码中此点的偏移量（`lea rsi, [rel msg]` 指令）是固定的。因此，我们可以使用 `lea` 将其地址计算为相对于 `rip` 的偏移量。这一行将被编译为 `lea rsi, [rip + offset]`，其中 `offset` 是一个将由静态链接器填充的常量。

后一种形式（`[rip + offset]`）在 NASM 中语法不正确。

列表 15-12 显示了用于构建此示例的 Makefile。在启动之前，请确保环境变量 `LD_LIBRARY_PATH` 包含当前目录，否则你可以简单地输入 `export LD_LIBRARY_PATH=.` 用于测试目的，然后启动可执行文件。

***列表 15-12.*** ex1-makefile

main: main.o lib.so

ld --dynamic-linker=/lib64/ld-linux-x86-64.so.2 main.o lib.so -o main

lib.so: lib.o

ld -shared lib.o -o lib.so

lib.o:

nasm -felf64 lib.asm -o lib.o

main.o: main.asm

nasm -felf64 main.asm -o main.o

■ **问题 296** 进行一个实验。省略 `call` 的 `wrt ..plt` 结构并重新编译所有内容。然后对生成的主可执行文件使用 `objdump -D -Mintel-mnemonic` 来检查 PLT 是否仍然存在。尝试启动它。

15.7.2 关于各种动态链接器

动态链接器不是一成不变的。它被编码为 ELF 文件元数据的一部分，可以通过 `ldd` 查看。

在链接期间，你可以控制选择哪个动态链接器，例如：

ld --dynamic-linker=/lib64/ld-linux-x86-64.so.2

如果你不指定它，`ld` 将选择默认路径，这可能导致在你的情况下文件不存在。

如果动态链接器不存在，尝试加载库将导致一条难以理解的、毫无意义的消息。假设你已经构建了一个可执行文件 `main`，它使用了一个库 `so_lib`，并且 `LD_LIBRARY_PATH` 设置正确。

./main

bash: no such file or directory: ./main

> ldd ./main

linux-vdso.so.1 => (0x00007ffcf7f9f000)

so_lib.so => ./so_lib.so (0x00007f0e1cc0a000)

第 15 章 ■ 共享对象与代码模型

问题在于链接是在没有提供适当的动态链接器的情况下完成的，并且 ELF 元数据没有保存指向它的正确路径。使用适当的动态链接器路径重新链接目标文件应该可以解决这个问题。例如，在随本书提供的虚拟机上安装的 Debian Linux 发行版中，动态链接器是 `/lib64/ld-linux-x86-64.so.2`。

15.7.3 访问外部变量

对于下一个示例，我们将使消息字符串驻留在主可执行文件中；除此之外，代码将保持不变。这将允许我们展示如何访问外部变量。

主文件如列表 15-13 所示，而库源代码如列表 15-14 所示。

***列表 15-13.*** ex2-main.asm

extern _GLOBAL_OFFSET_TABLE_

global _start

extern sofun

global msg:data (msg.end - msg)

section .rodata

msg: db "SO function called -- message is stored in 'main'", 10

.end:

section .text

_start:

call sofun wrt ..plt

mov rdi, 0

mov rax, 60

syscall

***列表 15-14.*** ex2-lib.asm

extern _GLOBAL_OFFSET_TABLE_

global sofun:func

extern msg

section .text

sofun:

mov rax, 1

mov rdi, 1

mov rsi, [rel msg wrt ..got]

mov rdx, 50

syscall

ret

用其大小标记动态共享数据声明非常重要。大小以表达式的形式给出，可以包含标签和对它们的操作，例如减法。如果没有大小，该符号将被静态链接器视为全局符号（在静态链接阶段对其他模块可见），但不会被动态库导出。

第 15 章 ■ 共享对象与代码模型

当变量被声明为具有大小和类型（`:data`）的全局变量时，它将存在于可执行文件的 **[.data** 段](http://dx.doi.org/10.1007/978-1-4842-2403-8_5#Par117)中，而不是库中！因此，你*将始终必须通过 GOT 访问它，即使在同一个文件中也是如此*。

正如我们所知，GOT 存储的是进程全局变量的*地址*。因此，如果我们想知道 `msg` 的地址，我们必须从 GOT 中读取一个条目。然而，由于动态库是位置无关的，我们也必须相对于 `rip` 来寻址它的 GOT。如果我们想读取它的值，在从 GOT 获取其地址后，我们需要额外的一次内存读取。

如果变量在动态库中声明并在主可执行文件中访问，则应使用完全相同的结构：可以从 `[rel varname wrt ..got]` 读取其地址。如果你需要存储 GOT 变量的地址，请使用以下限定符：

othervar: dq global_var wrt ..sym

有关更多信息，请参考 [[27](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par28)] 的第 7.9.3 节。

15.7.4 完整的汇编示例

列表 15-15 和列表 15-16 展示了一个完整的示例，其中包含了动态库所需的所有常见特性。

***列表 15-15.*** ex3-main.asm

extern _GLOBAL_OFFSET_TABLE_

extern fun1

global commonmsg:data commonmsg.end - commonmsg

global mainfun:function

global _start

section .rodata

commonmsg: db "fun2", 10, 0

.end:

mainfunmsg: db "mainfun", 10, 0

section .text

_start:

call fun1 wrt ..plt

mov rax, 60

mov rdi, 0

syscall

mainfun:

mov rax, 1

mov rdi, 1

mov rsi, mainfunmsg

mov rdx, 8

syscall

ret

第 15 章 ■ 共享对象与代码模型

***列表 15-16.*** ex3-lib.asm

extern _GLOBAL_OFFSET_TABLE_

extern commonmsg

extern mainfun

global fun1:function

section .rodata

msg: db "fun1", 10

section .text

fun1:

mov rax, 1

mov rdi, 1

lea rsi, [rel msg]

mov rdx, 6

syscall

call fun2

call mainfun wrt ..plt

ret

fun2:

mov rax, 1

mov rdi, 1

mov rsi, [rel commonmsg wrt ..got]

mov rdx, 5

syscall

ret

15.7.5 混合 C 和汇编

免责声明：我们将提供一个特定于编译器和架构的示例，因此在你的情况下，过程可能会有所不同。然而，核心思想将大致保持不变。

混合 C 和汇编代码可能复杂的地方在于，你必须考虑 C 标准库并正确链接所有内容。

最简单的方法是分别用 GCC 和 NASM 构建目标文件，然后也使用 GCC 链接它们。除此之外，没什么好担心的。列表 15-17 和列表 15-8 展示了从 C 调用汇编库的示例。

***列表 15-17.*** ex4-main.c

#include <stdio.h>

extern int sofun( void );

extern const char sostr[];

int main( void ) {

printf( "%d\n", sofun() );

puts( sostr );

return 0;

}

第 15 章 ■ 共享对象与代码模型

在主文件中，从动态库调用了一个外部函数 `sofun`。它的结果通过 `printf` 打印到标准输出。然后，从动态库获取的字符串由 `puts` 输出。请注意，全局字符串是全局字符缓冲区，而不是指针！

***列表 15-18.*** ex4-lib.asm

extern _GLOBAL_OFFSET_TABLE_

extern puts

global sostr:data (sostr.end - sostr)

global sofun:function

section .rodata

sostr: db "sostring", 10, 0

.end:

localstr: db "localstr", 10, 0

section .text

sofun:

lea rdi, [rel localstr]

call puts wrt ..plt

mov rax, 42

ret

在库中，定义了 `sofun` 以及全局字符串 `sostr`。`sofun` 调用 C 标准库函数 `puts`，并将 `localstr` 地址作为参数。由于库是以位置无关的方式编写的，地址应计算为相对于 `rip` 的偏移量；因此使用了 `lea` 命令。

此函数始终返回 42。

列表 15-19 显示了相关的 Makefile。

***列表 15-19.*** ex4-Makefile

all: main

main: main.o lib.so

gcc -o main main.o lib.so

lib.so: lib.o

gcc -shared lib.o -o lib.so

lib.o: lib.asm

nasm -felf64 lib.asm -o lib.o

main.o: main.asm

gcc -ansi -c main.c -o main.o

clean:

rm -rf *.o *.so main

第 15 章 ■ 共享对象与代码模型

15.8 哪些对象被链接了？

C 标准库通常实现为一个或多个静态库（例如，定义了 `_start`）和一个包含我们习惯调用的函数的动态库。库结构严格依赖于架构，但我们将进行几个实验来研究它。

我们具体案例的相关文档可以在 [[3]](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par4) 中找到。

我们如何找到 GCC 将可执行文件链接到哪些库？我们可以使用带有 `-v` 参数的 GCC 进行实验。

以下是 GCC 根据列表 15-19 中显示的 Makefile 在最终链接期间隐式接受的附加参数列表：

/usr/lib/gcc/x86_64-linux-gnu/4.9/collect2

-plugin

/usr/lib/gcc/x86_64-linux-gnu/4.9/liblto_plugin.so

-plugin-opt=/usr/lib/gcc/x86_64-linux-gnu/4.9/lto-wrapper

-plugin-opt=-fresolution=/tmp/ccqEOGnU.res

-plugin-opt=-pass-through=-lgcc

-plugin-opt=-pass-through=-lgcc_s

-plugin-opt=-pass-through=-lc

-plugin-opt=-pass-through=-lgcc

-plugin-opt=-pass-through=-lgcc_s

--sysroot=/

--build-id

--eh-frame-hdr

-m elf_x86_64

--hash-style=gnu

-dynamic-linker /lib64/ld-linux-x86-64.so.2

-o main

/usr/lib/gcc/x86_64-linux-gnu/4.9/../../../x86_64-linux-gnu/crt1.o

/usr/lib/gcc/x86_64-linux-gnu/4.9/../../../x86_64-linux-gnu/crti.o

/usr/lib/gcc/x86_64-linux-gnu/4.9/crtbegin.o

-L/usr/lib/gcc/x86_64-linux-gnu/4.9

-L/usr/lib/gcc/x86_64-linux-gnu/4.9/../../../x86_64-linux-gnu

-L/usr/lib/gcc/x86_64-linux-gnu/4.9/../../../../lib

-L/lib/x86_64-linux-gnu

-L/lib/../lib

-L/usr/lib/x86_64-linux-gnu

-L/usr/lib/../lib

-L/usr/lib/gcc/x86_64-linux-gnu/4.9/../../..

main.o

lib.so

-lgcc

--as-needed -lgcc_s

--no-as-needed -lc

-lgcc

--as-needed -lgcc_s

--no-as-needed /usr/lib/gcc/x86_64-linux-gnu/4.9/crtend.o

/usr/lib/gcc/x86_64-linux-gnu/4.9/../../../x86_64-linux-gnu/crtn.o

第 15 章 ■ 共享对象与代码模型

`lto` 缩写对应“链接时优化”，我们对此不感兴趣。有趣的部分包括链接的附加库。它们是：

*   crti.o
*   crtbegin.o
*   crtend.o
*   crtn.o
*   crt1.o

正如我们所知，ELF 文件支持多个段。一个单独的 **[.init** 段](http://dx.doi.org/10.1007/978-1-4842-2403-8_5#Par117)用于存储在 `main` 之前执行的代码，另一个 **[.fini** 段](http://dx.doi.org/10.1007/978-1-4842-2403-8_5#Par117)用于存储程序终止时调用的代码。

这些段的内容被分割成多个文件。`crti` 和 `crtn` 包含 `__init` 函数（以及类似的 `__fini` 函数）的序言和尾声。这两个函数分别在程序执行之前和之后调用。`crtbegin` 和 `crtend` 包含包含在 **.init** 和 **.fini** 段中的其他实用代码。它们并不总是存在。我们想重申，它们的顺序很重要。`crt1.o` 包含 `_start` 函数。

为了证明我们的说法，我们将使用老牌的 `objdump -D -Mintel-mnemonic` 来反汇编 `crti.o`、`crtn.o` 和 `crt1.o` 文件。

列表 15-20、15-22 和 15-21 显示了精炼后的反汇编。

***列表 15-20.*** da_crti

/usr/lib/x86_64-linux-gnu/crti.o: file format elf64-x86-64

Disassembly of section .init:

0000000000000000 <_init>:

0: sub rsp, 0x8

4: mov rax, QWORD PTR [rip+0x0] # b <_init+0xb>

b: test rax, rax

e: je 15 <_init+0x15>

10: call 15 <_init+0x15>

Disassembly of section .fini:

0000000000000000 <_fini>:

0: sub rsp, 0x8

***列表 15-21.*** da_crtn

/usr/lib/x86_64-linux-gnu/crtn.o: file format elf64-x86-64

Disassembly of section .init:

0000000000000000 <.init>:

0: add rsp,0x8

4: ret

Disassembly of section .fini:

第 15 章 ■ 共享对象与代码模型

0000000000000000 <.fini>:

0: add rsp,0x8

4: ret

***列表 15-22.*** da_crt1

/usr/lib/x86_64-linux-gnu/crt1.o: file format elf64-x86-64

Disassembly of section .text:

0000000000000000 <_start>:

0: xor ebp,ebp

2: mov r9,rdx

5: pop rsi

6: mov rdx,rsp

9: and rsp,0xfffffffffffffff0

d: push rax

e: push rsp

f: mov r8,0x0

16: mov rcx,0x0

1d: mov rdi,0x0

24: call 29 <_start+0x29>

29: hlt

正如我们所见，这些形成的函数最终出现在可执行文件中。要查看完整的链接和重定位代码，我们将获取结果文件的 `objdump -D -Mintel-mnemonic` 输出的一部分，如列表 15-23 所示。

***列表 15-23.*** dasm_init_fini

Disassembly of section .init:

00000000004005d8 <_init>:

4005d8: sub rsp,0x8

4005dc: mov rax,QWORD PTR [rip+0x200a15] # 600ff8 <_DYNAMIC+0x1e0>

4005e3: test rax,rax

4005e6: je 4005ed <_init+0x15>

4005e8: call 400650 <__libc_start_main@plt+0x10>

4005ed: add rsp,0x8

4005f1: ret

Disassembly of section .text:

0000000000400660 <_start>:

400660: xor ebp,ebp

400662: mov r9,rdx

400665: pop rsi

400666: mov rdx,rsp

400669: and rsp,0xfffffffffffffff0

40066d: push rax

40066e: push rsp

40066f: mov r8,0x400800

第 15 章 ■ 共享对象与代码模型

400676: mov rcx,0x400790

40067d: mov rdi,0x400756

400684: call 400640 <__libc_start_main@plt>

400689: hlt

Disassembly of section .fini:

0000000000400804 <_fini>:

400804: sub rsp,0x8

400808: add rsp,0x8

40080c: ret

15.9 优化

使用动态库时，什么会影响性能？

首先，永远不要忘记 `-fPIC` 编译器选项。6 没有它，即使是 **[.text** 段](http://dx.doi.org/10.1007/978-1-4842-2403-8_5#Par117)也会被重定位，使得动态库的使用吸引力大大降低。禁用某些可能阻止动态库正常工作的优化也至关重要。

正如我们所见，当函数在动态库中被声明为 `static` 并且因此不被导出时，可以直接调用它，而无需 PLT 开销。始终使用 `static` 来将可见性限制在单个文件中。

也可以以编译器相关的方式控制符号的可见性。例如，GCC 识别四种可见性类型（default、hidden、internal、protected），其中只有前两种对我们有意义。所有符号的可见性可以使用 `-fvisibility` 编译器开关进行控制，如下所示：

> gcc -fvisibility=hidden ... # 将从共享对象中隐藏所有符号

“default”可见性级别意味着所有非静态符号从共享对象外部可见。通过使用 `__attribute__` 指令，我们可以精细地控制每个符号的可见性。列表 15-24 显示了一个示例。

***列表 15-24.*** visibility_symbol.c

int

__attribute__ (( visibility( "default" ) ))

func(int x) { return 42; }

你可以做的一件好事是隐藏共享对象的所有符号，并显式地用默认可见性标记要导出的符号。这样你将完全描述接口。这尤其好，因为没有其他符号会被暴露，你将可以自由更改库的内部实现，而不会破坏任何形式的二进制兼容性。

数据重定位可能会稍微降低速度。每当 **[.data** 段](http://dx.doi.org/10.1007/978-1-4842-2403-8_5#Par117)中的变量存储另一个变量的地址时，一旦后者的绝对地址已知，它就应该由动态链接器初始化。尽可能避免这种情况。

由于对局部符号的访问绕过了 PLT，你可能希望在你的代码中只引用“隐藏”的函数，并为你想导出的函数制作公开可用的包装器。只有对包装器的调用才会使用 PLT。列表 15-25 显示了一个示例。

6`-fpic` 选项意味着对某些架构的 GOT 大小有限制，这通常更快。

第 15 章 ■ 共享对象与代码模型

***列表 15-25.*** so_adapter.c

static int _function( int x ) { return x + 1; }

void otherfunction( ) {

printf(" %d \n", _function( 41 ) );

}

int function( int x ) { return _function( x ); }

为了消除包装器函数可能带来的开销，存在一种编写符号别名的技术（这也是编译器特定的）。GCC 通过使用 `alias` 属性来处理它。列表 15-26 显示了一个示例。

***列表 15-26.*** gcc_alias.c

#include <stdio.h>

int global = 42;

extern int global_alias

__attribute__ ((alias ("global"), visibility ("hidden" ) ));

void fun( void ) {

puts("1337\n");

}

extern void fun_alias( void )

__attribute__ ((alias ("fun"), visibility ("hidden" ) ));

int tester(void) {

printf( "%d\n", global );

printf( "%d\n", global_alias );

fun();

fun_alias();

return 0;

}

当我们使用 `gcc -shared -O3 -fPIC` 编译它并反汇编时，我们看到列表 15-27 中显示的代码（`tester` 函数的反汇编）。

***列表 15-27.*** gcc_aliased_gain.asm

; global -> rsi

787: mov rax,QWORD PTR [rip+0x20084a] # 200fd8 <_DYNAMIC+0x1c8>

78e: mov eax,DWORD PTR [rax]

790: mov esi,eax

792: lea rdi,[rip+0x46] # 7df <_fini+0xf>

799: mov eax,0x0

79e: call 650 <printf@plt>

第 15 章 ■ 共享对象与代码模型

; global_alias -> rsi

7a3: mov eax,DWORD PTR [rip+0x20088f] # 201038 <global>

7a9: mov esi,eax

7ab: lea rdi,[rip+0x2d] # 7df <_fini+0xf>

7b2: mov eax,0x0

7b7: call 650 <printf@plt>

; 调用全局函数 `fun`

7bc: call 640 <fun@plt>

; 直接调用别名函数 `fun`

7c1: call 770 <fun>

`global` 和 `global_aliased` 的处理方式不同；后者需要少一次内存读取。对 `fun` 的函数调用也处理得更高效，绕过了 PLT，从而节省了一次额外的跳转。

最后，请记住，零初始化的全局变量初始化总是更快。然而，我们强烈反对使用全局变量。

关于共享对象优化的更多信息可以在 [[13](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par14)] 中找到。

■ **注意** 链接库的常见方式是使用 `-l` 键，例如 `gcc -lhello`。与指定完整文件路径的唯一两个区别是：

*   `-lhello` 会搜索名为 `libhello.a` 的库（即，前缀为 `lib`，扩展名为 `.a`）。
*   库在标准目录列表中搜索。它也会在可以使用 `-L` 选项提供的自定义目录中搜索。例如，要包含 `/usr/libcustom` 目录和当前目录，你可以输入：
    > gcc -lhello -L. -L/usr/libcustom main.c
    请记住，你提供库的顺序很重要。

15.10 代码模型

代码模型是一个很少讨论的话题。[[24](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par25)] 可以作为此问题的参考，我们将在本节讨论代码模型。

讨论的出发点是 `rip` 相对寻址是有限制的。[[15](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par16)] 详细说明偏移量应该是一个最大为 32 位的立即数。这给我们留下了 *±* 2 GB 的偏移量。直接使用 64 位偏移量是浪费的，因为大多数代码永远不会使用额外的位；然而，这样的偏移量被直接编码到指令本身中，使得代码占用更多空间，这对指令缓存不利。地址空间大小远大于 32 位，那么当 32 位不够用时我们该怎么办？

第 15 章 ■ 共享对象与代码模型

代码模型是程序员和编译器都遵守的一种约定；它描述了将使用当前正在编译的目标文件的程序的约束。代码生成取决于它。简而言之，当程序相对较小时，使用 32 位偏移量没有坏处。然而，当程序可能足够大时，应该使用由多条指令处理的较慢的 64 位偏移量。

32 位偏移量对应于**小代码模型**；64 位偏移量对应于**大代码模型**。还有一种折衷方案，称为**中代码模型**。所有这些模型在位置相关和位置无关代码的上下文中处理方式不同，因此我们将回顾所有六种可能的组合。

可能还有其他代码模型，例如内核代码模型，但我们将在本书中略过它们。如果你制作自己的操作系统，你可以为自己发明一个。

相关的 GCC 选项是 `-mcmodel`，例如 `-mcmodel=large`。默认模型是小模型。7

GCC 手册关于 `-mcmodel` 选项 说明如下：

-mcmodel=small

为小代码模型生成代码：程序及其符号必须链接在地址空间较低的 2 GB 内。指针是 64 位的。程序可以静态或动态链接。这是默认的代码模型。

-mcmodel=kernel

为内核代码模型生成代码。内核运行在地址空间负的 2 GB 内。此模型必须用于 Linux 内核代码。

-mcmodel=medium

为中代码模型生成代码：程序链接在地址空间较低的 2 GB 内。小符号也放在那里。大小大于 `-mlarge-data-threshold` 的符号被放入大数据或 BSS 段，并且可以位于 2GB 以上。程序可以静态或动态链接。

-mcmodel=large

为大代码模型生成代码。此模型不对地址和段的大小做任何假设。

为了说明使用不同代码模型时编译代码的差异，我们将使用列表 15-28 中显示的一个简单示例。

***列表 15-28.*** cm-example.c

char glob_small[100] = {1};

char glob_big[10000000] = {1};

static char loc_small[100] = {1};

static char loc_big[10000000] = {1};

int global_f(void) { return 42; }

static int local_f(void) { return 42; }

int main(void) {

glob_small[0] = 42;

glob_big[0] = 42;

loc_small[0] = 42;

7 并非所有编译器和 GCC 版本都支持大模型。

8 请注意，不同架构有不同的描述。

第 15 章 ■ 共享对象与代码模型

loc_big[0] = 42;

global_f();

local_f();

return 0;

}

我们将使用以下行来编译它：

gcc -O0 -g cm-example.c

`-g` 标志添加了调试信息，例如 **[.line** 段](http://dx.doi.org/10.1007/978-1-4842-2403-8_5#Par117)，它描述了汇编指令与源代码行之间的对应关系。

在这个例子中，有较大和较小的数组。这仅对中代码模型重要，因此我们将从其他反汇编列表中省略对大数组的访问。

15.10.1 小代码模型（无 PIC）

在小代码模型中，程序的大小是有限的。所有对象应该在彼此的 4GB 范围内才能被链接。链接可以静态或动态完成。由于这是默认的代码模型，我们在这里不会看到任何有趣的东西。

通过向 `objdump` 提供 `-S` 键，我们将汇编代码与 C 源代码行交错显示（如果相应的文件是用 `-g` 标志编译的）。完整的命令序列如下所示：`gcc -O0 -g cm-example.c -o example`，然后 `objdump -D -Mintel-mnemonic -S example`。

列表 15-29 显示了编译后的汇编代码。

***列表 15-29.*** mc-small

; glob_small[0] = 42;

4004f0: c6 05 49 0b 20 00 2a mov BYTE PTR [rip+0x200b49],0x2a

; loc_small[0] = 42;

4004fe: c6 05 3b a2 b8 00 2a mov BYTE PTR [rip+0xb8a23b],0x2a

; global_f();

40050c: e8 c5 ff ff ff call 4004d6 <global_f>

; local_f();

400511: e8 cb ff ff ff call 4004e1 <local_f>

第二列向我们展示了对应于每条指令的字节的十六进制代码。数组访问是显式相对于 `rip` 执行的，而调用接受偏移量（也是隐式相对于 `rip` 的）。我们可以看到数据访问指令的大小是 7 个字节，其中 1 个字节是值（0x2a），4 个字节编码相对于 `rip` 的偏移量。这说明了小代码模型的核心思想：`rip` 相对寻址。

第 15 章 ■ 共享对象与代码模型

15.10.2 大代码模型（无 PIC）

现在让我们使用大代码模型（`-mcmodel=large`）编译相同的代码。

; glob_small[0] = 42;

4004f0: 48 b8 40 10 60 00 00 mov rax,0x601040

4004f7: 00 00 00

4004fa: c6 00 2a mov BYTE PTR [rax],0x2a

; loc_small[0] = 42;

40050a: 48 b8 40 a7 f8 00 00 mov rax,0xf8a740

400511: 00 00 00

400514: c6 00 2a mov BYTE PTR [rax],0x2a

; global_f();

400524: 48 b8 d6 04 40 00 00 mov rax,0x4004d6

40052b: 00 00 00

40052e: ff d0 call rax

; local_f();

400530: 48 b8 e1 04 40 00 00 mov rax,0x4004e1

400537: 00 00 00

40053a: ff d0 call rax

数据访问和调用都是统一执行的。我们总是首先将一个立即数移入一个通用寄存器，然后使用存储在该寄存器中的地址来引用内存。9

以更占空间的汇编代码（可能也稍慢一些）为代价，我们采取了最安全的方式，允许引用 64 位虚拟地址空间任何部分中的任何内容。

15.10.3 中代码模型（无 PIC）

在中代码模型中，大小大于 `-mlarge-data-threshold` 编译器参数指定的数组被放入特殊的 **[.ldata** 和 **[.lbss** 段中。这些段可以放置在 2GB 标记之上。基本上，它是一个小代码模型，除了大的数据块被单独放置。

性能方面，由于局部性，它比通过 64 位指针访问所有内容要好。

使用 `-mcmodel=medium` 编译的源代码的反汇编如下：

glob_small[0] = 42;

400530: c6 05 09 0b 20 00 2a mov BYTE PTR [rip+0x200b09],0x2a

glob_big[0] = 42;

400537: 48 b8 40 11 a0 00 00 movabs rax,0xa01140

40053e: 00 00 00

400541: c6 00 2a mov BYTE PTR [rax],0x2a

loc_small[0] = 42;

400544: c6 05 75 0b 20 00 2a mov BYTE PTR [rip+0x200b75],0x2a

9 如果你遇到 `movabs` 指令，可以将其视为等同于 `mov` 指令。

第 15 章 ■ 共享对象与代码模型

loc_big[0] = 42;

40054b: 48 b8 c0 a7 38 01 00 movabs rax,0x138a7c0

400552: 00 00 00

400555: c6 00 2a mov BYTE PTR [rax],0x2a

global_f();

400558: e8 b9 ff ff ff call 400516 <global_f>

local_f();

40055d: e8 bf ff ff ff call 400521 <local_f>

正如我们所见，生成的代码使用大模型来访问大数组，使用小模型来访问其余部分。这相当聪明，如果你只需要处理一大块静态分配的数据，它可能会拯救你。

15.10.4 小 PIC 代码模型

现在我们将研究这三种代码模型的位置无关对应物。和之前一样，小模型不会让我们感到惊讶，因为到目前为止我们只使用过小代码模型。为方便起见，我们提供了使用 `gcc -g -O0 -mcmodel=small -fpic` 编译的示例代码。

glob_small[0] = 42;

4004f0: 48 8d 05 49 0b 20 00 lea rax,[rip+0x200b49]



