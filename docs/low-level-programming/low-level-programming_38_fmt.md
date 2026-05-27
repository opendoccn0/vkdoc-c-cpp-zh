# 第 15 章 ■ 共享对象与代码模型

## 与小模型不同：我们将 GOT 地址保存在本地

```
40057e: 48 8d 15 7b 0a 20 00 lea rdx,[rip+0x200a7b]
glob_small[0] = 42;
400585: 48 8d 05 b4 0a 20 00 lea rax,[rip+0x200ab4]
40058c: c6 00 2a mov BYTE PTR [rax],0x2a
glob_big[0] = 42;
40058f: 48 8b 05 62 0a 20 00 mov rax,QWORD PTR [rip+0x200a62]
400596: c6 00 2a mov BYTE PTR [rax],0x2a
loc_small[0] = 42;
400599: c6 05 20 0b 20 00 2a mov BYTE PTR [rip+0x200b20],0x2a
loc_big[0] = 42;
4005a0: 48 b8 c0 97 d8 00 00 movabs rax,0xd897c0
4005a7: 00 00 00
4005aa: c6 04 02 2a mov BYTE PTR [rdx+rax*1],0x2a
global_f();
4005ae: e8 a3 ff ff ff call 400556 <global_f>
local_f();
4005b3: e8 b0 ff ff ff call 400568 <local_f>
return 0;
4005b8: b8 00 00 00 00 mov eax,0x0
}
4005bd: 5d pop rbp
4005be: c3 ret
```

GOT 地址也在 `rip` 相对寻址的范围内，因此其地址只需一条指令即可加载。

```
40057e: 48 8d 15 7b 0a 20 00 lea rdx,[rip+0x200a7b]
```

因此，并不总是需要为其专门分配一个寄存器，因为这个地址不会在所有地方都被用到。

代码引用被认为在 32 位 `rip` 相对偏移的范围内。因此，调用任何函数都很简单。

```
global_f();
4005ae: e8 a3 ff ff ff call 400556 <global_f>
local_f();
4005b3: e8 b0 ff ff ff call 400568 <local_f>
```

至于数据访问，无论变量大小如何，对全局变量的访问都是统一进行的。

在任何情况下都会涉及 GOT，并且它包含 64 位全局变量的地址，因此我们可以免费寻址任何内容。

```
glob_small[0] = 42;
400585: 48 8d 05 b4 0a 20 00 lea rax,[rip+0x200ab4]
40058c: c6 00 2a mov BYTE PTR [rax],0x2a
glob_big[0] = 42;
40058f: 48 8b 05 62 0a 20 00 mov rax,QWORD PTR [rip+0x200a62]
400596: c6 00 2a mov BYTE PTR [rax],0x2a
```

然而，局部变量则有所不同。小型数组可以相对于 `rip` 进行访问。

```
loc_small[0] = 42;
400599: c6 05 20 0b 20 00 2a mov BYTE PTR [rip+0x200b20],0x2a
```

大型局部数组则相对于 GOT 起始地址进行查找，就像在大代码模型中一样。

```
loc_big[0] = 42;
4005a0: 48 b8 c0 97 d8 00 00 movabs rax,0xd897c0
4005a7: 00 00 00
4005aa: c6 04 02 2a mov BYTE PTR [rdx+rax*1],0x2a
```

## 15.11 总结

在本章中，我们获得了理解动态库加载和使用机制所需的知识。我们用汇编语言和 C 语言编写了一个库，并成功将其链接到一个可执行文件。

如需进一步阅读，我们首先向您推荐一篇经典文章 [[13](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par14)] 以及 ABI 描述 [[24](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par25)]。

在下一章中，我们将讨论编译器优化及其对性能的影响，以及旨在加速特定类型计算的专用指令集扩展（`SSE`/`AVX`）。

■ **问题 297** 静态链接和动态链接有什么区别？
■ **问题 298** 动态链接器的作用是什么？
■ **问题 299** 我们能在链接时解析所有依赖关系吗？为了实现这一点，我们应该使用哪种系统？
■ **问题 300** 我们是否总是需要重定位 `.data` 节？
■ **问题 301** 我们是否总是需要重定位 `.text` 节？
■ **问题 302** 什么是 `PIC`？
■ **问题 303** 当 `.text` 节被重定位时，我们能否在进程间共享它？
■ **问题 304** 当 `.data` 节被重定位时，我们能否在进程间共享它？
■ **问题 305** 当 `.data` 节被重定位时，我们能否共享它？
■ **问题 306** 为什么我们使用 `-fPIC` 标志编译动态库？
■ **问题 307** 从头开始用 C 语言编写一个简单的动态库，并演示从中调用函数。
■ **问题 308** `ldd` 是用来做什么的？
■ **问题 309** 库的搜索路径在哪里？
■ **问题 310** 环境变量 `LD_LIBRARY_PATH` 的作用是什么？
■ **问题 311** 什么是 `GOT`？为什么需要它？
■ **问题 312** 是什么让 `GOT` 的使用变得高效？
■ **问题 313** 为什么位置无关代码可以直接寻址 `GOT`，却不能直接寻址全局变量？
■ **问题 314** `GOT` 对每个进程是唯一的吗？
■ **问题 315** 什么是 `PLT`？
■ **问题 316** 为什么我们不使用 `GOT` 来调用不同对象中的函数（或者我们确实使用了）？
■ **问题 317** 函数的初始 `GOT` 条目指向什么？
■ **问题 318** 我们如何预加载一个库，以及它可以用来做什么？
■ **问题 319** 在汇编中，如果符号定义在可执行文件中并从其中访问，它是如何被寻址的？
■ **问题 320** 在汇编中，如果符号定义在库中并从其中访问，它是如何被寻址的？
■ **问题 321** 在汇编中，如果符号定义在可执行文件中并从任何地方访问，它是如何被寻址的？
■ **问题 322** 在汇编中，如果符号定义在库中并从任何地方访问，它是如何被寻址的？
■ **问题 323** 我们如何控制动态库中符号的可见性？如何使其对库私有，但库内任何地方都可访问？
■ **问题 324** 为什么人们有时会为库中使用的函数编写包装函数？
■ **问题 325** 我们如何链接存储在 `libdir` 中的库？
■ **问题 326** 什么是代码模型，为什么我们要关心代码模型？
■ **问题 327** 小代码模型施加了哪些限制？
■ **问题 328** 大代码模型带来了哪些开销？
■ **问题 329** 大代码模型和小代码模型之间的折衷方案是什么？
■ **问题 330** 中代码模型在什么时候最有用？
■ **问题 331** 对于 `PIC` 和非 `PIC` 代码，大代码模型有何不同？
■ **问题 332** 对于 `PIC` 和非 `PIC` 代码，中代码模型有何不同？

# 第 16 章 性能

在本章中，我们将学习如何编写更快的代码。为此，我们将研究 `SSE`（流式 `SIMD` 扩展）指令，学习编译器优化以及硬件缓存的工作原理。

请注意，本章仅是对该主题的简单介绍，不会让您成为优化专家。

没有银弹技术可以神奇地让一切变快。硬件已经变得如此复杂，以至于即使是关于减慢程序执行的代码的有根据的猜测也可能失败。应始终进行测试和分析，并且应以可重复的方式测量性能。这意味着环境的所有细节都应描述得足够详细，以便任何人都能重现实验条件并获得类似的结果。

## 16.1 优化

在本节中，我们想讨论翻译过程中发生的最重要的优化。它们对于理解如何编写高质量代码至关重要。为什么？编程中一种常见的决策类型是在代码可读性和性能之间取得平衡。了解优化对于做出正确决策是必要的。否则，在两个版本的代码之间进行选择时，我们可能会选择一个可读性较差的版本，因为它“看起来”执行的操作更少。然而，实际上，两个版本都会被优化成完全相同的汇编指令序列。在这种情况下，我们只是白白编写了可读性更差的代码。

■ **注意** 在本节展示的代码清单中，我们将经常使用 `GCC` 的 `__attribute__ ((noinline))` 属性。
指令。将其应用于函数定义会禁止对该函数进行内联展开。示例函数通常规模较小，这促使编译器对其进行内联，但为了更清晰地展示各种优化效果，我们并不希望如此。

或者，我们也可以使用`-fno-inline`选项来编译这些示例。

### 16.1.1 关于“快速语言”的迷思

有一种普遍的误解，认为语言决定了程序的执行速度。事实并非如此。

更好、更有用的性能测试通常具有高度的专门性。它们衡量的是非常特定情况下的性能。这使我们无法做出大胆的概括。因此，在给出关于性能的陈述时，明智的做法是尽可能详细地描述场景和测试结果。该描述应足以构建一个类似的系统并启动类似的测试，从而获得可比较的结果。

© Igor Zhirkov 2017

I. Zhirkov, *低层编程*, DOI 10.1007/978-1-4842-2403-8_16

### 16.1.2 通用建议

在某些情况下，用C语言编写的程序可能会被另一个执行类似操作但用Java编写的程序超越。这与语言本身无关。

例如，典型的`malloc`实现有一个特定属性：其执行时间难以预测。通常，它取决于当前堆的状态：存在多少个块，堆的碎片化程度如何等。无论如何，它很可能比在栈上分配内存要慢。然而，在典型的Java虚拟机实现中，分配内存是很快的。这是因为Java拥有更简单的堆结构。简化来说，它只是一个内存区域和其中的一个指针，该指针划分了已占用区域和空闲区域。分配内存意味着将这个指针进一步移入空闲部分，这很快。

然而，这也有其代价：为了清除不再需要的内存块，会执行垃圾回收，这可能会使程序暂停一段未知的时间。

我们设想一种永远不会发生垃圾回收的情况，例如，一个程序分配内存、执行计算然后退出，在不调用垃圾回收器的情况下销毁所有地址空间。在这种情况下，Java程序可能仅仅因为`malloc`带来的分配开销而运行得更快。但是，如果我们使用一个自定义的内存分配器，来满足特定任务的特定需求，我们也可以在C语言中实现同样的技巧，从而彻底改变结果。

此外，由于Java通常是解释执行并在运行时编译的，虚拟机可以访问基于程序实际执行方式的运行时优化。例如，经常连续执行的方法可以在内存中彼此靠近放置，以便它们一起被放入缓存。要做到这一点，需要收集关于程序执行轨迹的某些信息，而这只有在运行时才可能实现。

真正将C语言与其他语言区分开来的是其非常透明的成本模型。无论你在编写什么，都很容易想象出会生成哪些汇编指令。与此相反，那些主要设计在运行时内工作的语言（Java、C#），或提供多种额外抽象的语言（如带有虚继承机制的C++），其行为更难预测。C语言提供的仅有的两种真正抽象是结构体/联合体和函数。

如果被朴素地翻译成机器指令，C程序运行得非常慢。它无法与优秀优化编译器生成的代码相提并论。通常，程序员对底层架构细节的了解并不比编译器多，而这些细节对于执行底层优化至关重要，因此他无法与编译器竞争。不过，有时针对特定的平台和编译器，人们可能会修改程序（通常会降低其可读性和可维护性），但这种方式会加速代码执行。再次强调，性能测试对每个人都是强制性的。

### 16.1.3 省略栈帧指针

编程时，我们通常不应立即关注优化。过早优化是万恶之源，原因有很多。

• 大多数程序的编写方式决定了只有一小部分代码会被反复执行。这部分代码决定了程序的执行速度，并且它可能会拖慢其他所有部分。在这种情况下，加速其他部分几乎不会产生任何效果。

查找这类代码的最佳方法是使用**性能分析器**——一种用于测量代码不同部分执行频率和时长的实用程序。

• 手动优化代码几乎总是会使其可读性变差且更难维护。

• 现代编译器能够识别高级语言代码中的常见模式。这些模式会得到很好的优化，因为编译器编写者为此投入了大量工作，而这项工作也是值得的。

优化最重要的部分通常是选择正确的算法。汇编级别的底层优化很少能带来如此大的收益。例如，通过索引访问链表元素很慢，因为我们必须从头开始遍历，从一个节点跳到另一个节点。当程序逻辑需要通过索引访问元素时，数组更有利。然而，在链表中插入元素比在数组中容易，因为要向数组的第 *i* 个位置插入元素，我们必须先移动所有后续元素（甚至可能先为其重新分配内存并复制所有内容）。

简单、清晰的代码通常也是最有效的。

然后，如果性能不令人满意，我们必须使用性能分析器定位执行次数最多的代码，并尝试手动优化。检查重复计算，尝试记忆并重用计算结果。研究汇编清单，检查对某些使用的函数强制内联是否有好处。

此时应考虑与硬件相关的通用问题，如局部性和缓存使用。我们将在16.2节中讨论它们。

然后应考虑编译器优化。我们将在本节后面研究基本的优化。为特定文件或代码区域打开*或关闭*特定的优化可以对性能产生积极影响。默认情况下，使用`-O3`标志编译时，它们通常全部开启。

只有在此之后，才轮到更低层次的优化：手动加入SSE或AVX（高级向量扩展）指令、内联汇编代码、绕过硬件缓存写入数据、在使用前将数据预取到缓存中等。

编译器优化通过使用编译器标志`-O0`、`-O1`、`-O2`、`-O3`、`-Os`（优化空间使用，以生成尽可能小的可执行文件）来大胆控制。随着启用的优化集增大，`-O`旁边的索引数字也随之增加。

特定的优化可以开启和关闭。每种优化类型都有两个相关的编译器选项，例如，`-fforward-propagate`和`-fno-forward-propagate`。

### 16.1.3 省略栈帧指针

相关的GCC选项：`-fomit-frame-pointer`

有时我们并不需要存储旧的`rbp`值并用新的基址值初始化它。这发生在以下情况：

• 没有局部变量。

• 局部变量适合放入红区，并且该函数不调用任何其他函数。

然而，这有一个缺点：这意味着运行时保留的程序状态信息会更少。

在展开调用栈和获取局部变量值时，我们会遇到困难，因为我们缺乏关于栈帧起始位置的信息。

这在程序崩溃并需要分析其状态转储文件的情况下最为棘手。此类转储文件通常经过了高度优化，并且缺少调试信息。

从性能角度来看，这种优化的影响通常可以忽略不计[26](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par27)。

清单16-1中展示的代码演示了如何展开栈，并显示在调用`unwind`时启动的所有函数的帧指针地址。请使用`-O0`编译它以防止优化。

***清单 16-1.*** stack_unwind.c

```c
void unwind();

void f( int count ) {

    if ( count ) f( count-1 ); else unwind();

}

int main(void) {

    f( 10 ); return 0;

}
```

清单16-2展示了一个示例。

***清单 16-2.*** stack_unwind.asm

```asm
extern printf

global unwind

section .rodata

format : db "%x ", 10, 0

section .code

unwind:

    push rbx

    ; while (rbx != 0) {

    ;     print rbx; rbx = [rbx];

    ; }

    mov rbx, rbp

.loop:

    test rbx, rbx

    jz .end

    mov rdi, format

    mov rsi, rbx

    call printf

    mov rbx, [rbx]

    jmp .loop

.end:

    pop rbx

    ret
```

*我们如何使用它？* 将其作为最后的手段，用于优化包含大量无法内联的函数调用的代码性能。

### 16.1.4 尾递归

相关GCC选项：`-fomit-frame-pointer` `-foptimize-sibling-calls`

让我们研究一下清单16-3中展示的函数。

***清单 16-3.*** factorial_tailrec.c

```c
__attribute__ (( noinline ))

int factorial( int acc, int arg ) {

    if ( arg == 0 ) return acc;

    return factorial( acc * arg, arg-1 );

}

int main(int argc, char** argv) { return factorial(1, argc); }
```

它递归地调用自身，但这种调用很特殊。一旦调用完成，函数会立即返回。

我们说一个函数是`尾递归`的，如果该函数要么：

*   返回一个不涉及递归调用的值，例如`return 4;`。

*   使用其他参数递归地调用自身，并立即返回结果，而不对其进行进一步的计算。例如`return factorial( acc * arg, arg-1 );`。

当递归调用的结果随后被用于计算时，该函数就不是尾递归的。

清单16-4展示了一个非尾递归阶乘计算的示例。递归调用的结果在返回之前与`arg`相乘，因此不是尾递归。

***清单 16-4.*** factorial_nontailrec.c

# 16.1.4 尾递归优化

相关 GCC 选项：`-O2` 和 `-O3`（启用 `-foptimize-sibling-calls` 选项）。

```c
__attribute__ (( noinline ))

int factorial( int arg ) {

if ( arg == 0 ) return acc;

return arg * factorial( arg-1 );

}

int main(int argc, char** argv) { return factorial(argc); }
```

在[第 2 章](http://dx.doi.org/10.1007/978-1-4842-2403-8_2)中，我们研究了问题 20，它提出了一个符合尾递归精神的解决方案。当一个函数做的最后一件事是调用另一个函数，并且紧接着就返回时，我们可以执行一个跳转到该函数起始位置的指令。换句话说，以下指令模式可以作为优化的对象：

```asm
; 某处:
call f

...

...

f:

...

call g

ret ; 第一个
g:

...

ret ; 第二个
```

此列表中的`ret`指令被标记为第一个和第二个。

执行`call g`会将返回地址压入栈中。这个地址就是第一个`ret`指令的地址。当`g`完成执行后，它会执行第二个`ret`指令，该指令弹出返回地址，使我们停留在第一个`ret`处。因此，在控制权传递给调用`f`的函数之前，将连续执行两个`ret`指令。但是，为什么不立即返回到`f`的调用者呢？为此，我们将`call g`替换为`jmp g`。现在`g`将永远不会返回到函数`f`，也不会将无用的返回地址压入栈中。第二个`ret`将拾取来自`call f`的返回地址（该调用应该发生在某处），并直接返回到那里。

第 16 章 ■ 性能

```asm
; 某处:
call f

...

...

f:

...

jmp g

g:

...

ret ; 第二个
```

当`g`和`f`是同一个函数时，这正是尾递归的情况。如果不进行优化，`factorial(5, 1)`将调用自身五次，用五个栈帧污染栈。最后一次调用将连续执行五次`ret`以清除所有返回地址。

现代编译器通常能识别尾递归调用，并知道如何将尾递归优化成一个循环。GCC为尾递归阶乘（清单 16-3）生成的汇编代码如清单 16-5 所示。

**清单 16-5.** `factorial_tailrec.asm`

```asm
00000000004004c6 <factorial>:

4004c6: 89 f8 mov eax,edi

4004c8: 85 f6 test esi,esi

4004ca: 74 07 je 4004d3 <factorial+0xd>

4004cc: 0f af c6 imul eax,esi

4004cf: ff ce dec esi

4004d1: eb f5 jmp 4004c8 <factorial+0x2>

4004d3: c3 ret
```

正如我们所见，尾递归调用包含两个阶段：

*   用新的参数值填充寄存器。
*   跳转到函数起始位置。

循环比递归更快，因为后者需要栈中的额外空间（也可能导致栈溢出）。那么为什么不总是使用循环呢？

递归通常允许我们以更连贯和优雅的方式表达某些算法。如果我们能编写一个函数使其也成为尾递归，那么这种递归就不会影响性能。

清单 16-6 展示了一个通过索引访问链表元素的示例函数。

**清单 16-6.** `tail_rec_example_list.c`

```c
#include <stdio.h>

#include <malloc.h>

struct llist {

struct llist* next;

int value;

};

struct llist* llist_at(

struct llist* lst,

size_t idx ) {

if ( lst && idx ) return llist_at( lst->next, idx-1 );

return lst;

}

struct llist* c( int value, struct llist* next) {

struct llist* lst = malloc( sizeof(struct llist*) );

lst->next = next;

lst->value = value;

return lst;

}

int main( void ) {

struct llist* lst = c( 1, c( 2, c( 3, NULL )));

printf("%d\n", llist_at( lst, 2 )->value );

return 0;

}
```

使用`-Os`编译将生成非递归代码，如清单 16-7 所示。

**清单 16-7.** `tail_rec_example_list.asm`

```asm
0000000000400596 <llist_at>:

400596: 48 89 f8 mov rax,rdi

400599: 48 85 f6 test rsi,rsi

40059c: 74 0d je 4005ab <llist_at+0x15>

40059e: 48 85 c0 test rax,rax

4005a1: 74 08 je 4005ab <llist_at+0x15>

4005a3: 48 ff ce dec rsi

4005a6: 48 8b 00 mov rax,QWORD PTR [rax]

4005a9: eb ee jmp 400599 <llist_at+0x3>

4005ab: c3 ret
```

*我们如何使用它？* 永远不要害怕使用尾递归，如果它能使代码更易读，因为它不会带来性能损失。

## 16.1.5 公共子表达式消除

相关 GCC 选项：`-fgcse` 以及其他包含 `cse` 子串的选项。

计算两个具有公共部分的表达式不会导致这部分被计算两次。这意味着从性能角度来看，预先计算这部分、将其结果存储在变量中并在两个表达式中使用是没有意义的。

在清单 16-8 所示的示例中，子表达式 `x*x + 2*x` 只被计算一次，而朴素的方法则不然。

第 16 章 ■ 性能

**清单 16-8.** `common_subexpression.c`

```c
#include <stdio.h>

__attribute__ ((noinline))

void test(int x) {

printf("%d %d",

x*x + 2*x + 1,

x*x + 2*x - 1 );

}

int main(int argc, char** argv) {

test( argc );

return 0;

}
```

作为证明，清单 16-9 展示了编译后的代码，其中并未重复计算 *x*² + 2*x*。

**清单 16-9.** `common_subexpression.asm`

```asm
0000000000400516 <test>:

; rsi = x + 2

400516: 8d 77 02 lea esi,[rdi+0x2]

400519: 31 c0 xor eax,eax

40051b: 0f af f7 imul esi,edi

; rsi = x*(x+2)

40051e: bf b4 05 40 00 mov edi,0x4005b4

; rdx = rsi-1 = x*(x+2) - 1

400523: 8d 56 ff lea edx,[rsi-0x1]

; rsi = rsi + 1 = x*(x+2) - 1

400526: ff c6 inc esi

400528: e9 b3 fe ff ff jmp 4003e0 <printf@plt>
```

*我们该如何使用它？* 不要害怕编写包含相同公共子表达式的优美公式：它们会被高效计算。优先保证代码可读性。

## 16.1.6 常量传播

相关 GCC 选项：`-fipa-cp`、`-fgcse`、`-fipa-cp-clone` 等。

如果编译器能证明某个变量在程序的某个位置具有特定值，它就可以省略读取该值的操作，而直接将该值放入该位置。

有时，如果编译器知道某个确切的参数值，它甚至会生成部分应用于某些参数的特化函数版本（选项`-fipa-cp-clone`）。例如，清单 16-10 展示了一个典型情况：将为`sum`创建一个特化函数版本，该版本只有一个参数而非两个，另一个参数的值被固定为 42。

**清单 16-10.** `constant_propagation.c`

```c
__attribute__ ((noinline))

static int sum(int x, int y) { return x + y; }

int main( int argc, char** argv ) {

return sum( 42, argc );

}
```

第 16 章 ■ 性能

清单 16-11 展示了翻译后的汇编代码。

**清单 16-11.** `constant_propagation.asm`

```asm

```

# 第 16 章 性能

## 16.1.7 （具名）返回值优化

当编译器为你计算复杂表达式（包括函数调用）时，情况会变得更好。

清单 16-12 展示了一个示例。

### 清单 16-12. cp_fact.c

```c
#include <stdio.h>

int fact( int n ) {

if (n == 0) return 1;

else return n * fact( n-1 );

}

int main(void) {

printf("%d\n", fact( 4 ) );

return 0;

}
```

显然，阶乘函数总会计算出相同的结果，因为这个值不依赖于用户输入。GCC 足够智能，可以预计算出这个值，消除函数调用，并直接用 24 替换 `fact(4)` 的值，如清单 16-13 所示。指令 `mov edx, 0x18` 将 24（即 0x18）直接放入 `rdx`。

### 清单 16-13. cp_fact.asm

```asm
00000000004004c0 <sum.constprop.0>:

4004c0: 8d 47 2a lea eax,[rdi+0x2a]

4004c3: c3 ret

0000000000400450 <main>:

400450: 48 83 ec 08 sub rsp,0x8

400454: ba 18 00 00 00 mov edx,0x18

400459: be 44 07 40 00 mov esi,0x400744

40045e: bf 01 00 00 00 mov edi,0x1

400463: 31 c0 xor eax,eax

400465: e8 c6 ff ff ff call 400430 <__printf_chk@plt>

40046a: 31 c0 xor eax,eax

40046c: 48 83 c4 08 add rsp,0x8

400470: c3 ret
```

我们该如何使用它？命名常量无害，常量变量也无害。编译器能够并且将会尽可能多地预计算，包括对已知参数执行的无副作用的函数。

为每个不同的参数值创建多个函数副本可能会对局部性产生不利影响，并导致可执行文件体积增大。如果你遇到性能问题，请考虑到这一点。

---

复制省略和返回值优化允许我们消除不必要的复制操作。

回想一下，简单来说，局部变量是在函数栈帧内部创建的。因此，如果一个函数返回一个结构类型的实例，它应该首先在自己的栈帧中创建它，然后将其复制到外部世界（除非它适合放入两个通用寄存器 `rax` 和 `rdx`）。

清单 16-14 展示了一个示例。

### 清单 16-14. nrvo.c

```c
struct p {

long x;

long y;

long z;

};

__attribute__ ((noinline))

struct p f(void) {

struct p copy;

copy.x = 1;

copy.y = 2;

copy.z = 3;

return copy;

}

int main(int argc, char** argv) {

volatile struct p inst = f();

return 0;

}
```

一个名为 `copy` 的 `struct p` 实例在 `f` 的栈帧中被创建。其字段被赋值为 1、2 和 3，然后它被复制到外部世界，大概是通过 `f` 作为隐藏参数接受的指针进行的。

清单 16-15 展示了生成的汇编代码。

### 清单 16-15. nrvo_off.asm

```asm
00000000004004b6 <f>:

; 序言

4004b6: 55 push rbp

4004b7: 48 89 e5 mov rbp,rsp

; 隐藏参数是用于存放结果的结构体的地址。

; 它被保存到栈中。

4004ba: 48 89 7d d8 mov QWORD PTR [rbp-0x28],rdi

; 填充 `copy` 局部变量的字段

4004be: 48 c7 45 e0 01 00 00 mov QWORD PTR [rbp-0x20],0x1

4004c5: 00

4004c6: 48 c7 45 e8 02 00 00 mov QWORD PTR [rbp-0x18],0x2

4004cd: 00

4004ce: 48 c7 45 f0 03 00 00 mov QWORD PTR [rbp-0x10],0x3

4004d5: 00

; rax = 目标结构体的地址

4004d6: 48 8b 45 d8 mov rax,QWORD PTR [rbp-0x28]

; [rax] = 1 (取自 `copy.x`)

4004da: 48 8b 55 e0 mov rdx,QWORD PTR [rbp-0x20]

4004de: 48 89 10 mov QWORD PTR [rax],rdx

; [rax + 8] = 2 (取自 `copy.y`)

4004e1: 48 8b 55 e8 mov rdx,QWORD PTR [rbp-0x18]

4004e5: 48 89 50 08 mov QWORD PTR [rax+0x8],rdx

; [rax + 10] = 3 (取自 `copy.z`)

4004e9: 48 8b 55 f0 mov rdx,QWORD PTR [rbp-0x10]

4004ed: 48 89 50 10 mov QWORD PTR [rax+0x10],rdx

; rax = 我们放置结构体内容的地址

; (即隐藏参数)

4004f1: 48 8b 45 d8 mov rax,QWORD PTR [rbp-0x28]

4004f5: 5d pop rbp

4004f6: c3 ret

00000000004004f7 <main>:

4004f7: 55 push rbp

4004f8: 48 89 e5 mov rbp,rsp

4004fb: 48 83 ec 30 sub rsp,0x30

4004ff: 89 7d dc mov DWORD PTR [rbp-0x24],edi

400502: 48 89 75 d0 mov QWORD PTR [rbp-0x30],rsi

400506: 48 8d 45 e0 lea rax,[rbp-0x20]

40050a: 48 89 c7 mov rdi,rax

40050d: e8 a4 ff ff ff call 4004b6 <f>

400512: b8 00 00 00 00 mov eax,0x0

400517: c9 leave

400518: c3 ret

400519: 0f 1f 80 00 00 00 00 nop DWORD PTR [rax+0x0]
```

编译器可以生成更高效的代码，如清单 16-16 所示。

### 清单 16-16. nrvo_on.asm

```asm
00000000004004b6 <f>:

4004b6: 48 89 f8 mov rax,rdi

4004b9: 48 c7 07 01 00 00 00 mov QWORD PTR [rdi],0x1

4004c0: 48 c7 47 08 02 00 00 mov QWORD PTR [rdi+0x8],0x2

4004c7: 00

4004c8: 48 c7 47 10 03 00 00 mov QWORD PTR [rdi+0x10],0x3

4004cf: 00

4004d0: c3 ret

00000000004004d1 <main>:

4004d1: 48 83 ec 20 sub rsp,0x20

4004d5: 48 89 e7 mov rdi,rsp

4004d8: e8 d9 ff ff ff call 4004b6 <f>

4004dd: b8 00 00 00 00 mov eax,0x0

4004e2: 48 83 c4 20 add rsp,0x20

4004e6: c3 ret

4004e7: 66 0f 1f 84 00 00 00 nop WORD PTR [rax+rax*1+0x0]

4004ee: 00 00
```

我们根本没有为 `copy` 在栈帧中分配空间！相反，我们直接操作通过隐藏参数传递给我们的结构体。

我们该如何使用它？如果你想编写一个填充某个结构体的函数，通常直接向其传递一个指向预分配内存区域的指针（或通过 `malloc` 分配，这也会更慢）并无益处。

## 16.1.8 分支预测的影响

在微码层面，CPU（中央处理器）执行的操作甚至比机器指令更原始；它们还会被重新排序以更好地利用所有 CPU 资源。

分支预测是一种旨在提高程序执行速度的硬件机制。

当 CPU 遇到条件分支指令（如 `jg`）时，它可以：

• 同时开始执行两个分支；或者

• 猜测哪个分支将被执行并开始执行它。

# 第 16 章 性能

## 16.1.9 执行单元的影响

当此跳转目标所依赖的计算结果（例如，`jg [rax]` 中的 `GF` 标志值）尚未就绪时，就会发生这种情况，因此我们开始推测性地执行代码以避免浪费时间。

分支预测单元可能会因发出**错误预测**而失败。在这种情况下，一旦计算完成，CPU 将额外执行一项工作，即撤销来自错误分支的指令所做的更改。这个过程很慢，并且对程序性能有实际影响，但错误预测相对罕见。

确切的分支预测逻辑取决于 CPU 型号。通常，存在两种类型的预测：

- **静态**和**动态**。
    - 如果 CPU 没有关于跳转的信息（当它首次执行时），则使用静态算法。一种可能的简单算法如下：
        - 如果是前向跳转，我们假设它会发生。
        - 如果是后向跳转，我们假设它不会发生。
        这是有道理的，因为用于实现循环的跳转比不发生的跳转更有可能发生。
    - 如果某个跳转在过去已经发生过，CPU 可以使用更复杂的算法。例如，我们可以使用一个环形缓冲区，它存储关于该跳转是否发生的信息。换句话说，它存储了跳转的历史记录。当使用这种方法时，长度能整除缓冲区长度的小循环有利于预测。

关于确切 CPU 型号的最佳相关信息来源可以在[[6]](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par7)中找到。

不幸的是，关于 CPU 内部结构的大部分信息并未向公众公开。

**我们如何使用它？** 在使用 `if-then-else` 或 `switch` 时，从最可能的情况开始。你也可以使用特殊提示，例如 `__builtin_expect` GCC 指令，这些指令被实现为跳转指令的特殊前缀（参见 [[6]](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par7)）。

### 16.1.9.1 执行单元的影响

CPU 由许多部分组成。每条指令都在多个阶段中执行，在每个阶段，CPU 的不同部分都在处理它。例如，第一阶段通常称为指令获取，包括从内存中加载指令，而完全不考虑其语义。

1 为简洁起见，我们省略了关于指令缓存的讨论。

CPU 中执行操作和计算的部分称为`执行单元`。它实现了 CPU 需要处理的各种操作：指令获取、算术运算、地址转换、指令解码等。事实上，CPU 可以以或多或少独立的方式使用它。不同的指令在不同的阶段数中执行，并且这些阶段中的每一个都可以由不同的执行单元执行。这允许一些有趣的电路用法，例如：

- 在一条指令被获取之后（但尚未完成其执行）立即获取另一条指令。
- 同时执行多个算术操作，尽管它们在汇编代码中是顺序描述的。

Pentium IV 系列的 CPU 在适当的情况下已经能够同时执行四条算术指令。

我们如何使用关于执行单元存在的知识？让我们看看清单 `16-17` 中所示的示例。

**清单 16-17.** `cycle_nonpar_arith.asm`

```
looper:
    mov rax,[rsi]
    ; 下一条指令依赖于前一条指令。
    ; 这意味着我们不能交换它们，因为
    ; 程序行为会改变。
    xor rax, 0x1
    ; 这里还有一个依赖关系
    add [rdi],rax
    add rsi,8
    add rdi,8
    dec rcx
    jnz looper
```

我们能让它更快吗？我们看到了指令之间的依赖关系，这阻碍了 CPU 微码优化器。我们要做的是展开循环，使得旧循环的两次迭代成为新循环的一次迭代。清单 `16-18` 显示了结果。

**清单 16-18.** `cycle_par_arith.asm`

```
looper:
    mov rax, [rsi]
    mov rdx, [rsi + 8]
    xor rax, 0x1
    xor rdx, 0x1
    add [rdi], rax
    add [rdi+8], rdx
    add rsi, 16
    add rdi, 16
    sub rcx, 2
    jnz looper
```

现在依赖关系已经消除，两个迭代的指令被混合在一起。按此顺序执行速度更快，因为它增强了不同 CPU 执行单元的同时使用。相互依赖的指令应彼此远离放置，以便其他指令能在其间执行。

**问题 333** 什么是指令流水线和超标量架构？

我们无法告知你的 CPU 中包含哪些执行单元，因为这高度依赖于具体型号。我们需要阅读特定 CPU 的优化手册，例如[[16]](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par17)。其他资料通常也很有帮助；例如，Haswell 处理器在[[17]](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par18)中有详细说明。

## 16.1.10 代码中读写操作的分组

硬件在处理非交错排列的读写序列时表现更佳。因此，清单 `16-19` 中的代码通常比清单 `16-20` 中的代码执行速度慢。后者将连续的读写操作序列分组排列，而非交错排列。

**清单 16-19.** `rwgroup_bad.asm`

```
mov rax,[rsi]
mov [rdi],rax
mov rax,[rsi+8]
mov [edi+4],eax
mov rax,[rsi+16]
mov [rdi+16],rax
mov rax,[esi+24]
mov [rdi+24],eax
```

**清单 16-20.** `rwgroup_good.asm`

```
mov rax, [rsi]
mov rbx, [rsi+8]
mov rcx, [rsi+16]
mov rdx, [rsi+24]
mov [rdi], rax
mov [rdi+8], rbx
mov [rdi+16], rcx
mov [rdi+24], rdx
```

## 16.2 缓存

### 16.2.1 如何有效使用缓存？

缓存是性能提升最重要的机制之一。我们在第 [4 章](http://dx.doi.org/10.1007/978-1-4842-2403-8_4)中讨论过缓存的一般概念。本节将进一步探讨如何有效运用这些概念。

我们首先需要说明的是，与冯·诺依曼架构的精神相反，普通 CPU 至少在过去 25 年里一直使用独立的指令缓存和数据缓存。指令和代码实际上总是位于不同的内存区域，这解释了为何独立缓存更有效。

我们关注的是数据缓存。

默认情况下，所有内存操作都涉及缓存，但标记了缓存直写和缓存禁用位的页面除外（参见第 [4](http://dx.doi.org/10.1007/978-1-4842-2403-8_4)章）。

缓存包含大小为 64 字节的小内存块，称为`缓存行`，[**对齐**在 64 字节边界上](http://dx.doi.org/10.1007/978-1-4842-2403-8_12#Sec18)。

缓存内存在电路层面上与主内存不同。每个缓存行通过一个`标签`（即相应内存块的地址）来标识。利用特殊电路，可以根据地址非常快速地检索缓存行（但仅适用于小型缓存，例如每个处理器 4MB，否则成本过高）。

当尝试从内存读取值时，CPU 会首先尝试从缓存中读取。如果缓存未命中，相关内存块将被加载到缓存中。这种情况称为`缓存未命中`，通常会对程序性能产生`巨大`影响。

通常存在多个级别的缓存；每一级缓存容量更大但速度更慢。

`LL-cache`（末级缓存）是离主内存最近的缓存级别。

对于具有良好局部性的程序，缓存工作良好。然而，当某段代码的局部性被破坏时，绕过缓存是有意义的。例如，将值写入一大块近期不会被访问的内存时，最好不使用缓存。

CPU 会尝试预测未来将访问哪些内存地址，并预加载相关内存部分到缓存中。它倾向于顺序内存访问。

这为我们提供了两条有效使用缓存的重要经验法则。

- 尽量保证局部性。
- 倾向于顺序内存访问（并在设计数据结构时牢记这一点）。

### 16.2.2 预取

可以向 CPU 发出特殊提示，表明某个内存区域即将被访问。

在 Intel 64 架构中，这通过预取指令实现。该指令接受一个内存地址；CPU 会尽力在不久的将来将其预加载到缓存中。这用于防止缓存未命中。

使用预取指令可以非常有效，但必须结合测试。它应在数据访问本身之前执行，但也不能太近。缓存预加载是异步执行的，这意味着它与后续指令同时运行。如果预取指令离数据访问太近，CPU 将没有足够的时间将数据预加载到缓存中，缓存未命中仍然会发生。

此外，理解“近”和“远”相对于数据访问指的是执行轨迹中的指令位置非常重要。我们不必在程序结构上（例如在同一个函数中）将预取指令放置得很近，而是必须选择一个在数据访问之前的位置。它可以位于完全不同的模块中，例如，在日志模块中，该模块只是*碰巧通常* *在数据访问之前执行*。这当然对代码可读性非常不利，会在模块之间引入不明显的依赖关系，并且是一种“最后手段”的技术。

要在 C 语言中使用预取指令，我们可以使用 GCC 的内建函数之一：

```
void __builtin_prefetch (const void *addr, ...)
```

它将被替换为特定于架构的预取指令。

除了地址之外，它还接受两个参数，这两个参数应为整数常量。

1.  我们将从该地址读取（0，默认值）还是写入（1）？

## 16.2.3 示例：带预取的二分查找

局部性有多强？从最大局部性的 3 到最小局部性的 0。0 表示该值可以在使用后从缓存中清除，3 表示所有级别的缓存都应继续保留它。

如果 CPU 能够预测下一个内存访问可能的位置，它本身就会执行预取。

虽然这对于连续内存访问（例如遍历数组）效果很好，但一旦内存访问模式对预测器来说开始显得随机，它就会变得无效。

让我们研究一个如清单 16-21 所示的示例。

### 清单 16-21. prefetch_binsearch.c

```c
#include <time.h>
#include <stdio.h>
#include <stdlib.h>

#define SIZE 1024*512*16

int binarySearch(int *array, size_t number_of_elements, int key) {
    size_t low = 0, high = number_of_elements-1, mid;
    while(low <= high) {
        mid = (low + high)/2;
        #ifdef DO_PREFETCH
        // 低路径
        __builtin_prefetch (&array[(mid + 1 + high)/2], 0, 1);
        // 高路径
        __builtin_prefetch (&array[(low + mid - 1)/2], 0, 1);
        #endif
        if(array[mid] < key)
            low = mid + 1;
        else if(array[mid] == key)
            return mid;
        else if(array[mid] > key)
            high = mid-1;
    }
    return -1;
}

int main() {
    size_t i = 0;
    int NUM_LOOKUPS = SIZE;
    int *array;
    int *lookups;
    srand(time(NULL));
    array = malloc(SIZE*sizeof(int));
    lookups = malloc(NUM_LOOKUPS * sizeof(int));
    for (i=0;i<SIZE;i++) array[i] = i;
    for (i=0;i<NUM_LOOKUPS;i++) lookups[i] = rand() % SIZE;
    for (i=0;i<NUM_LOOKUPS;i++)
        binarySearch(array, SIZE, lookups[i]);
    free(array);
    free(lookups);
}
```

二分查找的内存访问模式难以预测。它是高度非顺序的，从开头跳到结尾，然后跳到中间，再跳到四分之一处，等等。让我们看看执行时间的差异。

清单 16-22 显示了关闭预取时的执行结果。

### 清单 16-22. `binsearch_prefetch_off`

```
> gcc -O3 prefetch.c -o prefetch_off && /usr/bin/time -v ./prefetch_off
Command being timed: "./prefetch_off"
User time (seconds): 7.56
System time (seconds): 0.02
Percent of CPU this job got: 100%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0:07.58
Average shared text size (kbytes): 0
Average unshared data size (kbytes): 0
Average stack size (kbytes): 0
Average total size (kbytes): 0
Maximum resident set size (kbytes): 66432
Average resident set size (kbytes): 0
Major (requiring I/O) page faults: 0
Minor (reclaiming a frame) page faults: 16444
Voluntary context switches: 1
Involuntary context switches: 51
Swaps: 0
File system inputs: 0
File system outputs: 0
Socket messages sent: 0
Socket messages received: 0
Signals delivered: 0
Page size (bytes): 4096
Exit status: 0
```

清单 16-23 展示了启用预取后的执行结果。

### 清单 16-23. `binsearch_prefetch_on`

```
> gcc -O3 prefetch.c -o prefetch_on && /usr/bin/time -v ./prefetch_on
Command being timed: "./prefetch_on"
User time (seconds): 6.56
System time (seconds): 0.01
Percent of CPU this job got: 100%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0:06.57
Average shared text size (kbytes): 0
Average unshared data size (kbytes): 0
Average stack size (kbytes): 0
Average total size (kbytes): 0
Maximum resident set size (kbytes): 66512
Average resident set size (kbytes): 0
Major (requiring I/O) page faults: 0
Minor (reclaiming a frame) page faults: 16443
Voluntary context switches: 1
Involuntary context switches: 42
Swaps: 0
File system inputs: 0
File system outputs: 0
Socket messages sent: 0
Socket messages received: 0
Signals delivered: 0
Page size (bytes): 4096
Exit status: 0
```

使用带有 `cachegrind` 模块的 `valgrind` 工具，我们可以检查缓存未命中的数量。清单 16-24 展示了未预取的结果，而清单 16-25 展示了启用预取的结果。

`I` 代表指令缓存，`D` 代表数据缓存，`LL` 代表最后一级缓存。数据缓存未命中率几乎达到 100%，这是非常糟糕的。

### 清单 16-24. `binsearch_prefetch_off_cachegrind`

```
==25479== Cachegrind, a cache and branch-prediction profiler
==25479== Copyright (C) 2002-2015, and GNU GPL'd, by Nicholas Nethercote et al.
==25479== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==25479== Command: ./prefetch_off
==25479==
--25479-- warning: L3 cache found, using its data for the LL simulation.
==25479==
==25479== I   refs:      2,529,064,580
==25479== I1  misses:           778
==25479== LLi misses:           774
==25479== I1  miss rate:      0.00%
==25479== LLi miss rate:      0.00%
==25479==
==25479== D   refs:        404,809,999  (335,588,367 rd + 69,221,632 wr)
==25479== D1  misses:        160,885,105  (159,835,971 rd + 1,049,134 wr)
==25479== LLd misses:        133,467,980  (132,418,879 rd + 1,049,101 wr)
==25479== D1  miss rate:      39.7% ( 47.6% + 1.5% )
==25479== LLd miss rate:      33.0% ( 39.5% + 1.5% )
==25479==
==25479== LL refs:         160,885,883  (159,836,749 rd + 1,049,134 wr)
==25479== LL misses:       133,468,754  (132,419,653 rd + 1,049,101 wr)
==25479== LL miss rate:        4.5% ( 4.6% + 1.5% )
```

### 清单 16-25. `binsearch_prefetch_on_cachegrind`

```
==26238== Cachegrind, a cache and branch-prediction profiler
==26238== Copyright (C) 2002-2015, and GNU GPL'd, by Nicholas Nethercote et al.
==26238== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==26238== Command: ./prefetch_on
==26238==
--26238-- warning: L3 cache found, using its data for the LL simulation.
==26238==
==26238== I   refs:      3,686,688,760
==26238== I1  misses:           778
==26238== LLi misses:           774
==26238== I1  miss rate:      0.00%
==26238== LLi miss rate:      0.00%
==26238==
==26238== D   refs:        404,809,999  (335,588,367 rd + 69,221,632 wr)
==26238== D1  misses:          2,098,235  (1,049,134 rd + 1,049,101 wr)
==26238== LLd misses:          1,049,101  (1,049,101 rd +       0 wr)
==26238== D1  miss rate:       0.5% ( 0.3% + 1.5% )
==26238== LLd miss rate:       0.3% ( 0.3% + 0.0% )
==26238==
==26238== LL refs:           2,099,013  (1,049,912 rd + 1,049,101 wr)
==26238== LL misses:         1,049,875  (1,049,875 rd +       0 wr)
==26238== LL miss rate:        0.2% ( 0.2% + 0.0% )
```

第 16 章 ■ 性能

==26238== I1 未命中数：777
==26238== LLi 未命中数：773
==26238== I1 未命中率：0.00%
==26238== LLi 未命中率：0.00%
==26238==
==26238== D 引用数：404,810,009 (335,588,374 次读取 + 69,221,635 次写入)
==26238== D1 未命中数：160,887,823 (159,838,690 次读取 + 1,049,133 次写入)
==26238== LLd 未命中数：133,488,742 (132,439,642 次读取 + 1,049,100 次写入)
==26238== D1 未命中率：39.7% ( 47.6% + 1.5% )
==26238== LLd 未命中率：33.0% ( 39.5% + 1.5% )
==26238==
==26238== LL 引用数：160,888,600 (159,839,467 次读取 + 1,049,133 次写入)
==26238== LL 未命中数：133,489,515 (132,440,415 次读取 + 1,049,100 次写入)
==26238== LL 未命中率：3.3% ( 3.3% + 1.5% )

正如我们所见，缓存未命中的数量已大幅减少。

## 16.2.4 绕过缓存

存在一种绕过缓存直接写入内存的方法，即使在用户模式下也能工作，因此要使用它，我们不应访问持有 `CWT` 位的页表项。在 Intel 64 架构中，指令 `movntps` 允许我们实现这一点。当发生内存映射 I/O（即虚拟内存作为外部设备的接口）时，操作系统通常会在页表中设置 `CWT`（缓存写透）位。

在这种情况下，任何内存读取或写入都会导致缓存失效，这只会降低性能而没有任何益处。

`GCC` 具有内建函数，这些函数会被转换为执行内存操作（不涉及缓存）的机器特定指令。清单 16-26 展示了它们。

**清单 16-26.** `cache_bypass_intrinsics.c`

```c
#include <emmintrin.h>
void _mm_stream_si32(int *p, int a);
void _mm_stream_si128(int *p, __m128i a);
void _mm_stream_pd(double *p, __m128d a);
#include <xmmintrin.h>
void _mm_stream_pi(__m64 *p, __m64 a);
void _mm_stream_ps(float *p, __m128 a);
#include <ammintrin.h>
void _mm_stream_sd(double *p, __m128d a);
void _mm_stream_ss(float *p, __m128 a);
```

如果我们确定在相当长的时间内不会触及相关内存区域，那么绕过缓存是很有用的。更多信息请参考 [[12](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par13)]。

## 16.2.5 示例：矩阵初始化

为了说明良好的内存访问模式，我们将使用一个巨大的矩阵，其值均为 42。该矩阵按行存储。

一个程序（如清单 16-27 所示）按行初始化；另一个程序（如清单 16-28 所示）按列初始化。哪一个会更快？

**清单 16-27.** `matrix_init_linear.c`

```c
#include <stdio.h>
#include <malloc.h>
#define DIM (16*1024)
int main( int argc, char** argv ) {
    size_t i, j;
    int* mat = (int*)malloc( DIM * DIM * sizeof( int ) );
    for( i = 0; i < DIM; ++i )
        for( j = 0; j < DIM; ++j )
            mat[i*DIM+j] = 42;
    puts("TEST DONE");
    return 0;
}
```

**清单 16-28.** `matrix_init_ra.c`

```c
#include <stdio.h>
#include <malloc.h>
#define DIM (16*1024)
int main( int argc, char** argv ) {
    size_t i, j;
    int* mat = (int*)malloc( DIM * DIM * sizeof( int ) );
    for( i = 0; i < DIM; ++i )
        for( j = 0; j < DIM; ++j )
            mat[j*DIM+i] = 42;
    puts("TEST DONE");
    return 0;
}
```

我们将再次使用 `time` 工具（非 shell 内建）来测试执行时间。

```
> /usr/bin/time -v ./matrix_init_ra
Command being timed: "./matrix_init_ra"
User time (seconds): 2.40
System time (seconds): 1.01
Percent of CPU this job got: 86%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0:03.94
Average shared text size (kbytes): 0
Average unshared data size (kbytes): 0
Average stack size (kbytes): 0
Average total size (kbytes): 0
Maximum resident set size (kbytes): 889808
Average resident set size (kbytes): 0
Major (requiring I/O) page faults: 2655
Minor (reclaiming a frame) page faults: 275963
Voluntary context switches: 2694
Involuntary context switches: 548
Swaps: 0
File system inputs: 132368
File system outputs: 0
Socket messages sent: 0
Socket messages received: 0
Signals delivered: 0
Page size (bytes): 4096
Exit status: 0
```

```
> /usr/bin/time -v ./matrix_init_linear
Command being timed: "./matrix_init_linear"
User time (seconds): 0.12
System time (seconds): 0.83
Percent of CPU this job got: 92%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0:01.04
Average shared text size (kbytes): 0
Average unshared data size (kbytes): 0
Average stack size (kbytes): 0
Average total size (kbytes): 0
Maximum resident set size (kbytes): 900280
Average resident set size (kbytes): 0
Major (requiring I/O) page faults: 4
Minor (reclaiming a frame) page faults: 262222
Voluntary context switches: 29
Involuntary context switches: 449
Swaps: 0
File system inputs: 176
File system outputs: 0
Socket messages sent: 0
Socket messages received: 0
Signals delivered: 0
Page size (bytes): 4096
Exit status: 0
```

由于缓存未命中，执行速度会慢得多，这可以通过使用带 `cachegrind` 模块的 `valgrind` 工具来检查，如代码清单 16-29 所示。

**代码清单 16-29.** `cachegrind_matrix_bad`

```
> valgrind --tool=cachegrind ./matrix_init_ra
==17022== Command: ./matrix_init_ra
==17022==
```

# 第 16 章 性能

## 16.3 SIMD 指令类

--17022-- warning: L3 cache found, using its data for the LL simulation.

==17022==

==17022== I refs: 268,623,230

==17022== I1 misses: 809

==17022== LLi misses: 804

==17022== I1 miss rate: 0.00%

==17022== Lli miss rate: 0.00%

==17022==

==17022== D refs: 67,163,682 (40,974 rd + 67,122,708 wr)

==17022== D1 misses: 67,111,793 ( 2,384 rd + 67,109,409 wr)

==17022== LLd misses: 67,111,408 ( 2,034 rd + 67,109,374 wr)

==17022== D1 miss rate: 99.9% ( 5.8% + 100.0% )

==17022== LLd miss rate: 99.9% ( 5.0% + 100.0% )

==17022==

==17022== LL refs: 67,112,602 ( 3,193 rd + 67,109,409 wr)

==17022== LL misses: 67,112,212 ( 2,838 rd + 67,109,374 wr)

==17022== LL miss rate: 20.0% ( 0.0% + 100.0% )

正如我们所看到的，顺序访问内存能显著减少缓存未命中：

==17023== Command: ./matrix_init_linear

==17023==

--17023-- warning: L3 cache found, using its data for the LL simulation.

==17023==

==17023== I refs: 336,117,093

==17023== I1 misses: 813

==17023== LLi misses: 808

==17023== I1 miss rate: 0.00%

==17023== LLi miss rate: 0.00%

==17023==

==17023== D refs: 67,163,675 (40,970 rd + 67,122,705 wr)

==17023== D1 misses: 16,780,146 ( 2,384 rd + 16,777,762 wr)

==17023== LLd misses: 16,779,760 ( 2,033 rd + 16,777,727 wr)

==17023== D1 miss rate: 25.0% ( 5.8% + 25.0% )

==17023== LLd miss rate: 25.0% ( 5.0% + 25.0% )

==17023==

==17023== LL refs: 16,780,959 ( 3,197 rd + 16,777,762 wr)

==17023== LL misses: 16,780,568 ( 2,841 rd + 16,777,727 wr)

==17023== LL miss rate: 4.2% ( 0.0% + 25.0% )

■ **问题 334** 请查阅 GCC 手册页中“优化”部分。

冯·诺依曼计算模型本质上是顺序执行的。它并不假定某些操作可以并行执行。然而，随着时间的推移，人们逐渐认识到并行执行操作对于获得更好的性能是必要的。当计算彼此独立时，这是可行的。例如，为了对 100 万个整数求和，我们可以在十个处理器上分别计算每 10 万个数的和，然后再将结果相加。这是一种典型的任务，可以通过 **map-reduce** 技术很好地解决[5](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par6)。

我们可以通过两种方式实现并行执行。

*   并行执行多条指令序列。这可以通过引入额外的处理器核心来实现。我们将在第 [17 章](http://dx.doi.org/10.1007/978-1-4842-2403-8_17)中讨论利用多核心的多线程编程。
*   并行执行完成*单条指令*所需的操作。在这种情况下，我们可以拥有一些指令，它们调用多个独立的计算，这些计算跨越处理器电路的不同部分，并且可以并行利用。为了实现此类指令，CPU 必须包含多个 ALU 以获得实际的性能提升，但它不需要真正同时执行多条指令。这些指令被称为 **SIMD**（单指令多数据）指令。

在本节中，我们将概述称为 **SSE（流式 SIMD 扩展）** 的 CPU 扩展及其更新的同类产品 **AVX（高级向量扩展）**。

与 SIMD 指令相反，我们目前学习的大多数指令都属于 SISD（单指令单数据）类型。

## 16.4 SSE 和 AVX 扩展

SIMD 指令是指令集扩展 SSE 和 AVX 的基础。它们中的大多数用于对多个数据对执行操作；例如，`mulps` 可以一次将四对 32 位浮点数相乘。

然而，它们的单操作数对版本（例如 `mulss`）现在已成为执行所有浮点运算的推荐方式。

默认情况下，GCC 会生成 SSE 指令来处理浮点数。这些指令的操作数可以位于 `xmm` 寄存器中，也可以位于内存中。

■ **一致性** 为简洁起见，我们省略了对传统浮点专用堆栈的描述。但是，我们想指出，所有程序部分都应使用同一种浮点运算方法进行翻译：要么全部使用浮点堆栈，要么全部使用 SSE 指令。

我们将从清单 16-30 所示的示例开始。

### 清单 16-30. simd_main.c

```c
#include <stdlib.h>
#include <stdio.h>

void sse( float[static 4], float[static 4] );

int main() {
    float x[4] = {1.0f, 2.0f, 3.0f, 4.0f };
    float y[4] = {5.0f, 6.0f, 7.0f, 8.0f };
    sse( x, y );
    printf( "%f %f %f %f\n", x[0], x[1], x[2], x[3] );
    return 0;
}
```

在这个示例中，有一个在其他地方定义的函数 `sse`，它接受两个浮点数数组。每个数组至少应有四个元素。该函数执行计算并修改第一个数组。

如果值填充了一个 `xmm` 寄存器，且该寄存器由大小相同的连续内存单元组成，我们称这些值为**打包**值。在清单 16-30 中，`float x[4]` 是四个打包的单精度浮点值。

我们将在清单 16-31 所示的汇编文件中定义函数 `sse`。

### 清单 16-31. simd_asm.asm

```asm
section .text

global sse
; rdi = x, rsi = y
sse:
    movdqa xmm0, [rdi]
    mulps xmm0, [rsi]
    addps xmm0, [rsi]
    movdqa [rdi], xmm0
    ret
```

该文件定义了函数 `sse`。它执行四条 SSE 指令：

*   `movdqa`（**MOV**e **D**ouble **Q**word **A**ligned，移动对齐的双四字）将 `rdi` 指向的内存中的 16 个字节复制到寄存器 `xmm0` 中。我们在 14.1.1 节中见过这条指令。
*   `mulps`（**MUL**tiply **P**acked **S**ingle precision floating point values，乘法打包单精度浮点值）将 `xmm0` 的内容与存储在内存中、地址取自 `rsi` 的四个连续浮点值相乘。
*   `addps`（**ADD P**acked **S**ingled precision floating point，加法打包单精度浮点值）再次将 `xmm0` 的内容与存储在内存中、地址取自 `rsi` 的四个连续浮点值相加。
*   `movdqa` 将 `xmm0` 复制到 `rdi` 指向的内存中。

换句话说，四对浮点数先相乘，然后每对中的第二个浮点数再加到第一个上。

命名模式很常见：动作语义（`mov`、`add`、`mul`……）加上后缀。第一个后缀要么是 **P**（packed，打包），要么是 **S**（scalar，标量，用于单个值）。第二个后缀要么是 **D**，表示双精度值（C 语言中的 `double`），要么是 **S**，表示单精度值（C 语言中的 `float`）。

我们想再次强调，大多数 SSE 指令只接受对齐的内存操作数。

为了完成作业，你需要使用《Intel 软件开发人员手册》[[15](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par16)] 研究以下指令的文档：

*   `movsd` – 移动标量双精度浮点值。
*   `movdqa` – 移动对齐的双四字。

# 第 16 章 ■ 性能

• `movdqu` – 移动未对齐的双四字。

• `mulps` – 乘法打包单精度浮点值。

• `mulpd` – 乘法打包双精度浮点值。

• `addps` – 加法打包单精度浮点值。

• `haddps` – 打包单精度浮点水平加法。

• `shufps` – 混洗打包单精度浮点值。

• `unpcklps` – 解包并交错高打包双精度浮点值。

• `packswb` – 带符号饱和的打包。

• `cvtdq2pd` – 将打包的双字整数转换为打包的双精度浮点值。

这些指令是 SSE 扩展的一部分。Intel 引入了一个名为 AVX 的新扩展，它拥有新的寄存器 `ymm0`、`ymm1`、...、`ymm15`。这些寄存器宽度为 256 位，其最低有效的 128 位（低半部分）可以作为旧的 `xmm` 寄存器访问。

新指令大多以 `v` 为前缀，例如 `vbroadcastss`。

需要理解的是，即使你的 CPU 支持 AVX 指令，也并不意味着它们比 SSE 更快！同一系列的不同处理器，其区别不在于指令集，而在于电路数量。较便宜的处理器可能拥有更少的 ALU（算术逻辑单元）。

以使用 `ymm` 寄存器的 `mulps` 指令为例。该指令用于将 8 对浮点数相乘。性能较好的 CPU 会有足够的 ALU 来同时完成所有八对浮点数的乘法运算。

而性能较差的 CPU 可能只有四个 ALU，因此需要在微码层面迭代两次，先乘前四对，再乘后四对。程序员在使用指令时不会注意到这一点，因为语义是相同的，但在性能上会有明显差异。一个使用 `ymm` 寄存器处理八对浮点数的 AVX 版本的 `mulps`，甚至可能比两个使用 `xmm` 寄存器各处理四对浮点数的 SSE 版本的 `mulps` 还要慢！

## 16.4.1 作业：棕褐色滤镜

在本作业中，我们将创建一个程序，对图像应用棕褐色滤镜。棕褐色滤镜能使色彩鲜艳的图像看起来像一张老旧的照片。大多数图形编辑器都包含棕褐色滤镜。

该滤镜本身编码并不困难。它根据每个像素的红、绿、蓝旧值重新计算其红、绿、蓝分量。从数学上讲，如果我们将一个像素视为一个三维向量，那么这种变换无非是向量与矩阵的乘法。

设新的像素值为 (*B G R*)^T（其中上标 *T* 表示转置）。`B`、`G` 和 `R` 分别代表蓝色、绿色和红色的级别。在向量形式下，该变换可以描述如下：

æ *B* ö   æ *b* ö   æ *c*₁₁ *c*₁₂ *c*₁₃ ö

ç ÷     ç ÷     ç            ÷

*G*   =   *g*   ×   *c*₂₁ *c*₂₂ *c*₂₃

ç ÷     ç ÷     ç            ÷

è *R* ø   è *r* ø   è *c*₃₁ *c*₃₂ *c*₃₃ ø

在标量形式下，我们可以将其重写为：

*B* = *bc*₁₁ + *gc*₁₂ + *rc*₁₃

*G* = *bc*₂₁ + *gc*₂₂ + *rc*₂₃

*R* = *bc*₃₁ + *gc*₃₂ + *rc*₃₃

在第 13.10 节的作业中，我们编写了一个旋转图像的程序。如果你当时设计好了它的架构，那么现在重用其大部分代码将会很容易。

*我们将不得不使用饱和运算*。这意味着所有操作（如加法和乘法）都被限制在一个介于最小值和最大值之间的固定范围内。我们典型的机器运算是模运算：如果结果大于最大值，我们会从范围的另一端开始计算。例如，对于 `unsigned char`：`200 + 100 = 300 mod 256 = 44`。而饱和运算意味着，对于同样的 0 到 255（含）的范围，`200 + 100 = 255`，因为这是该范围内的最大值。

C 语言没有实现这种运算，因此我们必须手动检查溢出。SSE 包含将浮点值转换为带饱和的单字节整数的指令。

在 C 语言中执行此变换很容易。它需要直接编码矩阵与向量的乘法，并考虑饱和。清单 16-32 展示了代码。

***清单 16-32.*** `image_sepia_c_example.c`

```c
#include <inttypes.h>

struct pixel { uint8_t b, g, r; };

struct image {
    uint32_t width, height;
    struct pixel* array;
};

static unsigned char sat( uint64_t x) {
    if (x < 256) return x; return 255;
}

static void sepia_one( struct pixel* const pixel ) {
    static const float c[3][3] = {
        { .393f, .769f, .189f },
        { .349f, .686f, .168f },
        { .272f, .543f, .131f } };
    struct pixel const old = *pixel;
    pixel->r = sat(
        old.r * c[0][0] + old.g * c[0][1] + old.b * c[0][2]
    );
    pixel->g = sat(
        old.r * c[1][0] + old.g * c[1][1] + old.b * c[1][2]
    );
    pixel->b = sat(
        old.r * c[2][0] + old.g * c[2][1] + old.b * c[2][2]
    );
}

void sepia_c_inplace( struct image* img ) {
    uint32_t x,y;
    for( y = 0; y < img->height; y++ )
        for( x = 0; x < img->width; x++ )
            sepia_one( pixel_of( *img, x, y ) );
}
```

注意，使用 `uint8_t` 或 `unsigned char` 非常重要。

在本作业中，你需要：

在一个单独的文件中实现一个例程，将滤镜应用于图像的大部分区域（可能除了最后几个像素）。它将使用 SSE 指令一次处理多个像素组成的块。最后几个未能填满最后一个块的像素，可以使用清单 16-32 中提供的 C 代码逐个处理。

- 确保 C 版本和汇编版本产生相似的结果。

- 编译两个程序；第一个应使用朴素的 C 方法，第二个应应使用 SSE 指令。

- 使用一个巨大的图像作为输入（最好是几百兆字节），比较 C 和 SSE 的执行时间。

- 多次重复比较，并计算 SSE 和 C 的平均值。

为了产生明显的差异，我们需要尽可能多地并行执行操作。每个像素由 3 个字节组成；将其分量转换为浮点数后，将占用 12 个字节。每个 `xmm` 寄存器宽 16 字节。如果我们想高效处理，就需要利用好最后 4 个字节。为此，我们使用一个 48 字节的帧，这对应于三个 `xmm` 寄存器、12 个像素分量和 4 个像素。

让下标表示像素的索引。图像看起来如下：

*b₁ g₁ r₁ b₂ g₂ r₂ b₃ g₃ r₃ b₄ g₄ r₄* …

我们希望计算前四个分量。其中三个对应于第一个像素，第四个对应于第二个像素。

为了执行必要的变换，首先将以下值放入寄存器中是有用的：

`xmm0` = *b₁ b₁ b₁ b₂*

`xmm1` = *g₁ g₁ g₁ g₂*

`xmm2` = *r₁ r₁ r₁ r₂*

我们将矩阵系数存储在 `xmm` 寄存器或内存中，但重要的是存储*列*，而不是行。

为了演示该算法，我们将使用以下初始值：

`xmm3` = *c*₁₁ *|c*₂₁ *|c*₃₁ *|c*₁₁

`xmm4` = *c*₁₂ *|c*₂₂ *|c*₃₂ *|c*₁₂

`xmm5` = *c*₁₃ *|c*₂₃ *|c*₃₃ *|c*₁₃

我们使用 `mulps` 将这些打包值与 `xmm0`…`xmm2` 相乘。

`xmm0` = *b₁c*₁₁ *|b₁c*₂₁ *|b₁c*₃₁ *|b₂c*₁₁

`xmm1` = *g₁c*₁₂ *|g₁c*₂₂ *|g₁c*₃₂ *|g₂c*₁₂

`xmm2` = *r₁c*₁₃ *|r₁c*₂₃ *|r₁c*₃₃ *|r₂c*₁₃

下一步是使用 `addps` 指令将它们相加。

类似的操作应对帧中另外两个 16 字节宽的部分执行，其中包含 *g₂ r₂ b₃ g₃* 和 *r₃ b₄ g₄ r₄*。

这种使用转置系数矩阵的技术使我们能够避免使用像 `haddps` 这样的水平加法指令。在 [[19](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par20)] 中有详细描述。

要测量时间，请使用 `getrusage(RUSAGE_SELF, &r)` （首先阅读 `man getrusage` 手册页）。它会填充一个类型为 `struct rusage` 的结构体 `r`，其字段 `r.ru_utime` 包含一个类型为 `struct timeval` 的字段。该字段又包含一对值，分别表示花费的秒数和毫秒数。通过比较变换前后的这些值，我们可以推断出变换所花费的时间。

# 第 16 章 ■ 性能

### 清单 16-33. `execution_time.c`

```c
#include <sys/time.h>
#include <sys/resource.h>
#include <stdio.h>
#include <unistd.h>
#include <stdint.h>

int main(void) {
    struct rusage r;
    struct timeval start;
    struct timeval end;

    getrusage(RUSAGE_SELF, &r );
    start = r.ru_utime;

    for( uint64_t i = 0; i < 100000000; i++ );

    getrusage(RUSAGE_SELF, &r );
    end = r.ru_utime;

    long res = ((end.tv_sec - start.tv_sec) * 1000000L) +
               end.tv_usec - start.tv_usec;
    printf( "Time elapsed in microseconds: %ld\n", res );
    return 0;
}
```

使用一个表格来快速将 `unsigned char` 转换为 `float`。

```c
float const byte_to_float[] = {
    0.0f, 1.0f, 2.0f, ..., 255.0f };
```

■ **问题 335** 阅读关于计算置信区间的方法，并为足够多的测量次数计算 95% 的置信区间。

## 16.5 总结

在本章中，我们讨论了编译器优化及其必要性。我们看到了优化后的代码与初始版本相比可能发生多大的变化。接着，我们研究了如何从缓存中获取最大收益，以及如何利用 SSE 指令在指令级别并行化浮点运算。在下一章中，我们将学习如何并行化指令序列的执行、创建多个线程，并在多线程环境下改变我们对内存的看法。

■ **问题 336** GCC 有哪些选项可以全局控制优化？

■ **问题 337** 哪些类型的优化可能带来最大的收益？

■ **问题 338** 省略帧指针会带来哪些好处和缺点？

■ **问题 339** 尾递归函数与普通递归函数有何不同？

■ **问题 340** 是否任何递归函数都可以在不使用额外数据结构的情况下重写为尾递归形式？

■ **问题 341** 什么是公共子表达式消除？它如何影响我们的代码编写？

■ **问题 342** 什么是常量传播？

■ **问题 343** 为什么我们应该尽可能将函数标记为 `static` 以帮助编译器优化？

■ **问题 344** 命名返回值优化能带来哪些好处？

■ **问题 345** 什么是分支预测？

■ **问题 346** 什么是动态分支预测、全局历史表和局部历史表？

■ **问题 347** 请查阅 [16] 中关于你的 CPU 分支预测的说明。

■ **问题 348** 什么是执行单元？为什么我们要关注它们？

■ **问题 349** AVX 指令速度与执行单元数量之间有何关系？

■ **问题 350** 哪些内存访问模式是良好的？

■ **问题 351** 为什么我们需要多级缓存？

■ **问题 352** 在哪些情况下预取能带来性能提升？为什么？

■ **问题 353** SSE 指令用于什么？

■ **问题 354** 为什么大多数 SSE 指令要求操作数对齐？

■ **问题 355** 我们如何将数据从通用寄存器复制到 `xmm` 寄存器？

■ **问题 356** 在哪些情况下使用 SIMD 指令是值得的？

# 第 17 章 ■ 多线程

在本章中，我们将探讨 C 语言提供的多线程能力。多线程本身就是一个可以写成一本专著的课题，因此我们将专注于语言特性及抽象机器的相关属性，而不是最佳实践和程序架构相关的话题。

在 C11 之前，多线程的支持是通过库和非标准技巧在语言外部实现的。其中一部分（原子操作）如今已在许多编译器中实现，并提供了一种符合标准的方式来编写多线程应用程序。不幸的是，时至今日，大多数工具链仍未实现线程支持本身，因此我们将使用 `pthreads` 库来编写代码示例。但我们仍将使用符合标准的原子操作。

本章绝非多线程编程的详尽指南——多线程本身就是一个值得专门写一本书的复杂主题——但它将介绍最重要的概念和相关的语言特性。如果你想精通多线程编程，我们建议进行大量实践，阅读专业文章、书籍（例如 [34]），并向经验更丰富的同事请教代码审查意见。

## 17.1 进程与线程

理解多线程讨论中涉及的两个关键概念——线程和进程——之间的区别非常重要。

**进程**是一个资源容器，它收集了程序执行所需的各种运行时信息和资源。一个进程包含以下内容：

• 一个地址空间，部分填充了可执行代码、数据、共享库、其他映射文件等。其部分内容可以与其他进程共享。

• 所有其他类型的关联状态，例如打开的文件描述符、寄存器等。

• 进程 ID、进程组 ID、用户 ID、组 ID 等信息……

• 用于进程间通信的其他资源：管道、信号量、消息队列……

**线程**是由操作系统调度执行的一系列指令流。操作系统不调度进程，而是调度线程。每个线程作为进程的一部分存在，并拥有自己的一部分进程状态。

• 寄存器。

• 栈（技术上，它由栈指针寄存器定义；然而，由于处理器的所有线程共享同一地址空间，其中一个线程可以访问其他线程的栈，尽管这通常不是一个好主意）。

© Igor Zhirkov 2017

I. Zhirkov, *低级编程*, DOI 10.1007/978-1-4842-2403-8_17

• 对调度器重要的属性，例如优先级。

• 待处理信号和阻塞信号。

• 信号掩码。

当进程关闭时，所有关联的资源都会被释放，包括其所有线程、打开的文件描述符等。

## 17.2 是什么让多线程变得困难？

多线程允许你利用多个处理器核心（或多个处理器）同时执行线程。例如，如果一个线程正在从磁盘读取文件（这是一个非常慢的操作），另一个线程可以利用这个暂停来执行 CPU 密集型计算，从而使 CPU（中央处理器）负载在时间上分布更均匀。因此，如果你的程序能从中受益，它可能会更快。

线程通常需要处理相同的数据。只要数据没有被任何线程修改，处理它就没有问题，因为读取数据对其他线程的执行没有影响。然而，如果共享数据正在被一个（或多个）线程修改，我们会面临几个问题，例如：

• 线程 *A* 何时能看到 *B* 所做的更改？

• 线程以什么顺序更改数据？（正如我们在第 [16 章](http://dx.doi.org/10.1007/978-1-4842-2403-8_16)中看到的，指令可能会为了优化目的而重新排序。）

• 我们如何在不被其他线程干扰的情况下对复杂数据片段执行操作？

当这些问题没有得到妥善处理时，就会出现一种非常棘手的错误，这种错误很难捕捉（因为它只是偶尔出现，当不同线程的指令以特定的、不幸的顺序执行时）。我们将尝试建立理解，并研究这些问题以及如何解决它们。

## 17.3 执行顺序

当我们开始学习 C 语言抽象机时，我们习惯于认为 C 语句的顺序对应于编译后的机器指令所执行的操作——自然，顺序相同。

现在是时候深入探讨为什么实际情况并非如此的更务实的细节了。

我们倾向于以更容易理解的方式描述算法，这几乎总是一件好事。然而，程序员给出的顺序在性能上并不总是最优的。

例如，编译器可能希望在不改变代码语义的情况下改善**局部性**。清单 17-1 展示了一个示例。

### 清单 17-1. `ex_locality_src.c`

```c
char x[1000000], y[1000000];

...

x[4] = y[4];

x[10004] = y[10004];

x[5] = y[5];

x[10005] = y[10005];
```

清单 17-2 展示了一个可能的翻译结果。

### 清单 17-2. `ex_locality_asm1.asm`

```asm
mov al,[rsi + 4]
mov [rdi+4],al
mov al,[rsi + 10004]
mov [rdi+10004],al
mov al,[rsi + 5]
mov [rdi+5],al
mov al,[rsi + 10005]
mov [rdi+10005],al
```

然而，很明显，这段代码可以重写以确保更好的局部性；也就是说，先赋值`x[4]`和`x[5]`，然后赋值`x[10004]`和`x[10005]`，如清单 17-3 所示。

### 清单 17-3. ex_locality_asm2.asm

```asm
mov al,[rsi + 4]
mov [rdi+4],al
mov al,[rsi + 5]
mov [rdi+5],al
mov al,[rsi + 10004]
mov [rdi+10004],al
mov al,[rsi + 10005]
mov [rdi+10005],al
```

这两个指令序列的效果是相似的，*如果抽象机器只考虑一个* *CPU*：给定任意初始机器状态，执行后得到的结果状态将是相同的。第二种翻译结果通常执行得更快，因此编译器可能更倾向于它。这就是**内存** **重排序**的简单情况，即内存访问顺序相对于源代码发生了重排。

对于“真正顺序执行”的单线程应用程序，只要可观察行为不变，我们通常可以认为操作的顺序无关紧要。一旦我们在线程之间开始通信，这种自由就结束了。

大多数缺乏经验的程序员对此考虑不多，因为他们局限于单线程编程。如今，由于并行性的普遍存在，并且它往往是真正提升程序性能的唯一途径，我们不能再忽视对它的思考。因此，在本章中，我们将讨论内存重排序以及如何正确设置它们。

## 17.4 强内存模型与弱内存模型

内存重排序可以由编译器（如上所示）执行，也可以由处理器本身在微码层面执行。通常，两者都会发生，我们对此都需要关注。

可以为它们建立一个统一的分类。

**内存模型**告诉我们，可以预期哪些类型的加载和存储指令重排序。

大多数时候，我们并不关心用于访问内存的具体指令（如`mov`、`movq`等），只有读取或写入内存这一事实对我们才重要。

第 17 章 ■ 多线程

存在两个极端：弱内存模型和强内存模型。就像强类型与弱类型一样，大多数现有的约定都介于两者之间，更偏向于其中一端。我们发现 Jeff Preshing 提出的分类 [[31](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par32)] 非常有用，本书将沿用这一分类。

根据该分类，内存模型可以分为四类，从更宽松到更严格依次列举如下。

1. 真正弱模型。

   在这些模型中，任何类型的内存重排序都可能发生（当然，前提是单线程程序的可观察行为不变）。

2. 具有数据依赖排序的弱模型（例如 ARM v7 的硬件内存模型）。

   这里我们讨论一种特定类型的数据依赖：加载指令之间的依赖。当我们需要从内存中获取一个地址，然后使用该地址执行另一次获取时，就会发生这种情况，例如：

   ```
   Mov rdx, [rbx]
   mov rax, [rdx]
   ```

   在 C 语言中，这对应于通过指向某个结构的指针，使用`->`运算符访问其字段的情况。

   真正弱的内存模型不保证数据依赖排序。

3. 通常强模型（例如 Intel 64 的硬件内存模型）。

   这意味着保证所有存储操作都按照给定的顺序执行。然而，某些加载操作可能会被移动。

   Intel 64 通常属于这一类。

4. 顺序一致性模型。

   这可以描述为在单处理器核心上逐步调试非优化程序时所看到的情况。不会发生任何内存重排序。

## 17.5 重排序示例

清单 17-4 展示了一个示例场景，其中内存重排序可能会给我们带来麻烦。这里两个线程分别执行函数`thread1`和`thread2`中包含的语句。

### 清单 17-4. mem_reorder_sample.c

```c
int x = 0;
int y = 0;
void thread1(void) {
    x = 1;
    print(y);
}
void thread2(void) {
    y = 1;
    print(x);
}
```

第 17 章 ■ 多线程

两个线程共享变量`x`和`y`。其中一个线程先对`x`执行存储，然后加载`y`的值；而另一个线程则对`y`和`x`执行相同的操作。

我们关注两种类型的内存访问：加载和存储。在示例中，为简单起见，我们通常会省略所有其他操作。

由于这些指令完全独立（它们操作不同的数据），因此可以在每个线程内部重新排序而不改变可观察的行为，这为我们提供了四种选项：每个线程要么是“存储+加载”要么是“加载+存储”。编译器出于自身原因可能会这样做。对于每种选项，存在*六*种可能的执行顺序。它们描述了这两个线程在时间上相对于彼此的推进方式。

我们将其表示为 1 和 2 的序列；如果第一个线程执行了一步，我们写 1；否则是第二个线程执行了一步。

1. 1-1-2-2
2. 1-2-1-2
3. 2-1-1-2
4. 2-1-2-1
5. 2-2-1-1
6. 1-2-2-1

例如，1-1-2-2 表示第一个进程执行了两步，然后第二个进程也执行了两步。每个序列对应四种不同的场景。例如，序列 1-2-1-2

编码了其中一条轨迹，如表 17-1 所示：

### 表 17-1. 若进程按 1-2-1-2 交替执行时可能的指令执行序列

| 线程 ID | 轨迹 1 | 轨迹 2 | 轨迹 3 | 轨迹 4 |
|---------|--------|--------|--------|--------|
| store x | store x | load y | load y | store y |
| load x  | store y | load x | store x | load y  |
| load y  | load y  | store x| store y| load x  |
| store y | load x  | load x | store x| store y |

如果我们观察每种执行顺序下这些可能的轨迹，我们会得到*24*种场景（其中一些是等价的）。如你所见，即使对于这样的小例子，这些数字也可能相当大。

不过我们并不需要所有这些可能的轨迹；我们关心的是每个变量的加载相对于存储的位置。即使在表 17-1 中，也存在许多可能的组合：`x`和`y`都可以先存储再加载，或者先加载再存储。显然，加载的结果取决于之前是否有存储操作。

如果不存在重排序，我们就会受到限制：两个指定的加载操作之前都应该有一个存储操作，因为源代码中就是这样写的；以不同方式调度指令无法改变这一点。然而，由于存在重排序，我们有时可以得到一个有趣的结果：如果这两个线程的指令都被重排序，我们就会遇到清单 17-5 所示的情况。

### 清单 17-5. mem_reorder_sample_happened.c

```c
int x = 0;
int y = 0;
void thread1(void) {
    print(y);
    x = 1;
}
void thread2(void) {
    print(x);
    y = 1;
}
```

如果选择了策略 1-2-*-*（其中 * 表示任意一个线程），我们会先执行`load x`和`load y`，这将使得所有使用这些加载结果的人看到它们的值都为 0。

如果*编译器*重排序了这些操作，这种情况确实可能发生。但即使编译器控制得很好或禁用了重排序，CPU 执行的内存重排序仍然可能产生这种效果。

这个例子表明，此类程序的结果是高度不可预测的。稍后我们将研究如何限制编译器和 CPU 的重排序；我们还将提供一段代码来演示硬件中的这种重排序。

## 17.6 什么是 Volatile，什么不是

我们正在使用的 C 内存模型相当弱。考虑以下代码：

```c
int x,y;
x = 1;
y = 2;
x = 3;
```

正如我们已经看到的，指令可以被编译器重排序。更进一步，编译器可以推断出第一个赋值是死代码，因为它后面紧跟着对同一变量`x`的另一个赋值。由于它毫无用处，编译器甚至可以移除这条语句。

`volatile`关键字解决了这个问题。它强制编译器永远不要优化对该变量的读写，并且抑制任何可能的指令重排序。然而，它只对单个变量施加这些限制，并不能保证对不同`volatile`变量的写入顺序。例如，在前面的代码中，即使将`x`和`y`的类型都改为`volatile int`，也只会对每个变量的赋值施加顺序，但仍然允许我们自由地交错写入，如下所示：

```c
volatile int x, y;
x = 1;
x = 3;
y = 2;
```

或者像这样：

```c
volatile int x, y;
y = 2;
x = 1;
x = 3;
```

显然，这些保证对于多线程应用程序来说是不够的。你不能使用`volatile`变量来组织对共享数据的访问，因为这些访问可以被相当自由地重排。

第 17 章 ■ 多线程

为了安全地访问共享数据，我们需要两个保证。

• 读取或写入确实发生。编译器可能只是将值缓存在寄存器中，而从未将其写回内存。

这是`volatile`提供的保证。它足以执行内存映射 I/O（输入/输出），但对于多线程应用程序则不够。

• 不应发生内存重排。假设我们使用`volatile`变量作为标志，指示某些数据已准备好被读取。代码准备数据，然后设置标志；然而，重排可能将此赋值操作置于数据准备之前。

硬件和编译器的重排在这里都很重要。`volatile`变量不提供此保证。

在本章中，我们将研究两种提供以下两种保证的机制：

• 内存屏障。

• C11 中引入的原子变量。

volatile变量极少使用。它们会抑制优化，而这通常不是我们想要做的。

## 17.7 内存屏障

**内存屏障**是一种特殊的指令或语句，它对重排的执行方式施加约束。正如我们在第16章中所见，编译器或硬件可以使用许多技巧来提升平均情况下的性能，包括重排、延迟内存操作、推测性加载或分支预测、将变量缓存在寄存器中等。控制它们对于确保某些操作已经执行至关重要，因为其他线程的逻辑依赖于这些操作。

在本节中，我们想介绍不同类型的内存屏障，并让大家大致了解它们在Intel 64上可能的实现方式。

一个由编译器防止重排的内存屏障示例是以下GCC指令：`asm volatile("" ::: "memory")`

`asm`指令用于将内联汇编代码直接包含到C程序中。`volatile`关键字与`"memory"`破坏描述参数一起，描述了这段（空的）内联汇编代码不能被优化掉或移动，并且它会执行内存读取和/或写入。因此，编译器被迫生成代码，将所有操作提交到内存（例如，存储缓存在寄存器中的局部变量的值）。它并不能阻止处理器在此语句之后执行推测性读取，因此它不是针对处理器本身的内存屏障。

显然，编译器和CPU内存屏障都是代价高昂的，因为它们会阻止优化。这就是为什么我们不想在每条指令之后都使用它们。

内存屏障有几种类型。我们将讨论Linux内核文档中定义的那些，但这种分类在大多数情况下都适用。

1. 写内存屏障。它保证在屏障之前代码中指定的所有存储操作，看起来都发生在屏障之后指定的所有存储操作之前。GCC使用`asm volatile(""::: "memory")`作为通用内存屏障。Intel 64使用`sfence`指令。

2. 读内存屏障。类似地，它保证在屏障之前代码中指定的所有加载操作，看起来都发生在屏障之后指定的所有加载操作之前。它是数据依赖屏障的一种更强形式。GCC使用`asm volatile(""::: "memory")`作为通用内存屏障。Intel 64使用`lfence`指令。

3. 数据依赖屏障。数据依赖屏障考虑了第17.4节中描述的依赖读取。因此，它可以被视为读内存屏障的一种较弱形式。它不提供关于独立加载或任何类型存储的保证。

4. 通用内存屏障。这是终极屏障，它强制代码中指定的每一次内存更改在提交之前。它还能防止所有后续操作被重排序，使其看起来像是在该屏障之前执行的。GCC使用`asm volatile(""::: "memory")`作为通用内存屏障。Intel 64架构则使用`mfence`指令。

5. 获取操作。这是一类操作，由一种称为**获取语义**的属性统一。如果一个操作执行对共享内存的读取，并且保证不会与源代码中的后续读取和写入发生重排序，则称其具有此属性。换句话说，它类似于一个通用内存屏障，但后续代码不会被重排序到该屏障之前执行。

6. 释放操作。**释放语义**是此类操作的一种属性。如果一个操作执行对共享内存的写入，并且保证不会与源代码中的先前读取和写入发生重排序，则称其具有此属性。换句话说，它类似于一个通用内存屏障，但仍然允许较新的操作被重排序到释放操作之前的位置。

因此，获取操作和释放操作在某种程度上是单向的重排序屏障。以下是由GCC内联的单个汇编指令`mfence`的示例：
```
asm ("mfence" )
```
通过将其与编译器屏障结合，我们得到了一行代码，它既能阻止编译器重排序，又能充当完整的内存屏障。
```
asm volatile("mfence" ::: "memory")
```
任何在当前翻译单元中未提供定义且不是内建函数（特定汇编指令的跨平台替代品）的函数调用，都是一个编译器内存屏障。

## 17.8 pthreads简介

POSIX线程（pthreads）是一个描述特定程序执行模型的标准。它提供了并行执行代码以及控制执行过程的方法。它作为一个名为pthreads的库来实现，我们将在本章中使用该库。

该库包含C语言类型、常量和过程（均以`pthread_`为前缀）。它们的声明位于`pthread.h`头文件中。该库提供的函数属于以下几类之一：
• 基本线程管理（创建、销毁）。
• 互斥锁管理。
• 条件变量。
• 使用锁和屏障进行同步。

在本节中，我们将学习几个示例来熟悉pthreads。

要执行多线程计算，你有以下两种选择：
• 在同一进程中生成多个线程。这些线程共享相同的地址空间，因此数据交换相对容易且快速。当进程终止时，其所有线程也随之终止。
• 生成多个进程；每个进程都有自己的默认线程。这些线程通过操作系统提供的机制（例如管道）进行通信。这种方式速度较慢；而且生成一个进程比仅生成一个线程要慢，因为它会创建更多的操作系统结构（以及一个独立的地址空间）。进程间的通信通常涉及一次或多次（有时是隐式的）复制操作。

然而，将程序逻辑分离到不同的进程中对安全性和健壮性有积极影响，因为每个线程只能看到其自身进程之外其他进程暴露的部分。

Pthreads允许你在单个进程中生成多个线程，而这通常正是你想要的。

### 17.8.1 何时使用多线程

有时多线程对于程序逻辑来说很方便。例如，你通常不应该在同一个线程中接收网络数据包并绘制图形界面。图形界面应该对用户操作（如点击按钮）做出反应，并不断重绘（例如，当相应窗口被另一个窗口覆盖然后又显露出来时）。然而，网络操作会阻塞工作线程，直到操作完成。因此，将这些操作拆分到不同的线程中，以便它们看起来是同时执行的，是很方便的。

多线程通常能提升性能，但并非在所有情况下都有效。任务可分为CPU密集型任务和I/O密集型任务。
• CPU密集型代码可以通过分配更多CPU时间来加速。这类代码将大部分CPU时间用于计算，而非从磁盘读取数据或与设备通信。
• I/O密集型代码无法通过增加CPU时间来加速，因为其性能瓶颈在于过度使用内存或外部设备。

使用多线程加速CPU密集型程序可能是有益的。一种常见模式是使用队列，将请求分发给线程池中的工作线程——线程池是一组已创建的线程，它们要么正在工作，要么等待任务，但不会在每次需要时重新创建。更多细节请参考第7章。

至于需要多少线程，并没有通用法则。创建线程、在线程间切换以及调度线程都会产生开销。如果线程没有足够的工作可做，反而可能拖慢整个程序。在计算密集型任务中，有人建议创建n-1个线程，其中n是处理器核心总数。在本质上是顺序执行的任务中（每一步都直接依赖前一步），创建多个线程并无帮助。我们建议的做法是：始终在不同工作负载下试验线程数量，以找出最适合给定任务的数值。

### 17.8.2 创建线程

创建线程很简单。清单17-6展示了一个示例。

**清单17-6.** `pthread_create_mwe.c`

```c
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

void* threadimpl( void* arg ) {
    for(int i = 0; i < 10; i++ ) {
        puts( arg );
        sleep(1);
    }
    return NULL;
}

int main( void ) {
    pthread_t t1, t2;
    pthread_create( &t1, NULL, threadimpl, "fizz" );
    pthread_create( &t2, NULL, threadimpl, "buzzzz" );
    pthread_exit( NULL );
    puts("bye");
    return 0;
}
```

请注意，使用pthreads库的代码必须用`-pthread`标志编译，例如：
> gcc -O3 -pthread main.c

仅指定`-lpthread`无法获得理想结果。仅链接`libpthread.a`是不够的：`-pthread`会启用多个预处理选项（例如`_REENTRANT`）。因此，只要`-pthread`选项可用，请使用它。

最初，只有一个线程开始执行`main`函数。`pthread_t`类型存储了其他线程的所有信息，以便我们可以通过该实例作为句柄来控制它。然后，线程通过`pthread_create`函数初始化，其签名如下：
```c
int pthread_create(
    pthread_t *thread,
    const pthread_attr_t *attr,
    void *(*start_routine) (void *),
    void *arg);
```

第一个参数是指向要初始化的 `pthread_t` 实例的指针。第二个参数是属性集合，我们稍后会涉及——目前，传递 `NULL` 是安全的。

线程启动函数应接受一个指针并返回一个指针。它接受一个 `void*` 指针作为其参数。只允许一个参数；不过，你可以轻松创建一个封装了多个参数的结构体或数组，并传递指向它的指针。`start_routine` 的返回值也是一个指针，可用于返回线程的工作结果。2 最后一个参数是实际指向参数的指针，该参数将被传递给 `start_routine` 函数。

在我们的示例中，每个线程的实现方式相同：它接受一个指针（指向字符串），然后以大约一秒的间隔重复输出该字符串。`sleep` 函数声明在 `unistd.h` 中，它会使当前线程挂起指定的秒数。

经过十次迭代后，线程返回。这相当于调用带有参数的函数 `pthread_exit`。返回值通常是线程执行计算的结果；如果不需要，则返回 `NULL`。我们稍后将介绍如何从父线程获取这个值。

## ■ 强制转换为 void

诸如 `(void)argc` 这样的结构只有一个目的：抑制关于未使用变量或参数 `argc` 的警告。你有时可以在源代码中找到它们。

然而，从 `main` 函数直接返回会导致进程终止。如果还有其他线程存在怎么办？主线程应该先等待它们终止！这就是 `pthread_exit` 在*主线程*中调用时所做的事情：它等待所有其他线程终止，然后终止程序。之后的所有代码都不会被执行，因此你不会在标准输出中看到 `bye` 消息。

该程序将随机顺序输出十对 `buzz` 和 `fizz` 行，然后退出。无法预测第一个线程还是第二个线程会先被调度，因此每次的顺序都可能不同。清单 17-7 显示了一个示例输出。

### 清单 17-7. pthread_create_mwe_out

> ./main

fizz

buzzzz

buzzzz

fizz

fizz

buzzzz

fizz

buzzzz

fizz

2 记住不要返回局部变量的地址！

第 17 章 ■ 多线程

buzzzz

buzzzz

fizz

buzzzz

fizz

buzzzz

fizz

buzzzz

fizz

buzzzz

fizz

如你所见，字符串 `bye` 没有被打印，因为对应的 `puts` 调用位于 `pthread_exit` 调用之下。

## ■ 参数位于何处？

重要的是要注意，传递给线程的参数指针应指向在所述线程关闭之前一直存活的数据。传递指向栈分配变量的指针可能存在风险，因为当函数的栈帧被销毁后，访问这些已释放的变量会导致未定义行为。

除非参数保证是常量（或者你打算将它们用于同步目的），否则不要将它们传递给不同的线程。

在清单 17-6 所示的示例中，`threadimpl` 接受的字符串分配在全局只读内存（`.rodata`）中。因此传递指向它的指针是安全的。

可生成的线程最大数量取决于实现。例如，在 Linux 中，你可以使用 `ulimit -a` 获取相关信息。

线程可以创建其他线程；对此没有限制。

`pthreads` 实现确实保证了对 `pthread_create` 的调用既充当完整的编译器内存屏障，也充当完整的硬件内存屏障。

`pthread_attr_init` 用于初始化不透明类型 `pthread_attr_t`（实现为**不完整类型**）的实例。属性为线程提供额外的参数，例如栈大小或地址。

以下函数用于设置属性：

• `pthread_attr_setaffinity_np` – 线程将优先在特定的 CPU 核心上执行。

• `pthread_attr_setdetachstate` – 我们是否能够在此线程上调用 `pthread_join`，或者它将是分离的（与可连接的相对）。`pthread_join` 的用途将在下一节中解释。

• `pthread_attr_setguardsize` – 将栈限制之前的空间设置为给定大小的禁止地址区域，以捕获栈溢出。

• `pthread_attr_setinheritsched` – 以下两个参数是从父线程（创建发生的线程）继承的，还是从属性本身获取的？

• `pthread_attr_setschedparam` – 目前只涉及调度优先级，但未来可能会添加额外的参数。

第 17 章 ■ 多线程

• `pthread_attr_setschedpolicy` – 将如何执行调度。调度策略及其各自的描述可以在 `man sched` 中查看。

• `pthread_attr_setscope` – 指竞争范围系统，该系统定义了该线程将与之竞争 CPU（或其他资源）的一组线程。

• `pthread_attr_setstackaddr` – 栈将位于何处？

• `pthread_attr_setstacksize` – 线程栈的大小是多少？

• `pthread_attr_setstack` – 同时设置栈地址和栈大小。

所有这些函数都有对应的“获取”函数（例如 `pthread_attr_getscope`）。

## ■ 问题 357

阅读前面列出的函数的 `man` 手册。

## ■ 问题 358

`sysconf(_SC_NPROCESSORS_ONLN)` 会返回什么？

## 17.8.3 管理线程

目前所学的内容已经足以并行执行任务。然而，我们还没有同步手段，因此一旦将任务分配给各个线程，就无法真正在一个线程中使用另一个线程的计算结果。

最简单的同步形式是线程连接。其思想很简单：通过对 `pthread_t` 实例调用 `thread_join`，将当前线程置于等待状态，直到另一个线程终止。清单 17-8 展示了一个示例。

### 清单 17-8. thread_join_mwe.c

```c
#include <pthread.h>
#include <unistd.h>
#include <stdio.h>

void* worker( void* param ) {
    for( int i = 0; i < 3; i++ ) {
        puts( (const char*) param );
        sleep(1);
    }
    return (void*)"done";
}

int main( void ) {
    pthread_t t;
    void* result;
    pthread_create( &t, NULL, worker, (void*) "I am a worker!" );
    pthread_join( t, &result );
    puts( (const char*) result );
    return 0;
}
```

第 17 章 ■ 多线程

`thread_join` 接受两个参数：线程本身和一个 `void*` 变量的地址，该变量将被初始化为线程执行结果。

线程连接充当一个完整的屏障，因为我们不应在连接之前放置任何计划在连接之后发生的读取或写入操作。

默认情况下，线程创建为可连接的，但也可以创建一个分离线程。这可能会带来一定好处：分离线程的资源可以在其终止时立即释放。

然而，可连接线程在资源释放之前需要等待被连接。要创建一个分离线程：

• 创建一个属性实例 `pthread_attr_t attr;`

• 使用 `pthread_attr_init( &attr );` 初始化它

• 调用 `pthread_attr_setdetachstate( &attr, PTHREAD_CREATE_DETACHED );`

• 使用 `pthread_create` 并传入 `&attr` 作为属性参数来创建线程。

当前线程可以通过调用 `pthread_detach()` 显式地从可连接状态变为分离状态。

反之则无法实现。

## 17.8.4 示例：分布式因数分解

我们选择了一个简单的 CPU 密集型程序，用于计算一个数的因数个数。首先，我们将使用最直接的暴力方法在单核上解决它。清单 17-9 展示了代码。

### 清单 17-9. dist_fact_sp.c

# 第17章 ■ 多线程

```c
#include <pthread.h>
#include <unistd.h>
#include <inttypes.h>
#include <stdio.h>
#include <malloc.h>

uint64_t factors( uint64_t num ) {
    uint64_t result = 0;
    for (uint64_t i = 1; i <= num; i++ )
        if ( num % i == 0 ) result++;
    return result;
}

int main( void ) {
    /* volatile to prevent constant propagation */
    volatile uint64_t input = 2000000000;
    printf( "Factors of %"PRIu64": %"PRIu64"\n", input, factors(input) );
    return 0;
}
```

代码相当简单：我们朴素地遍历从 1 到输入值的所有数字，检查它们是否为因数。注意，输入值被标记为 `volatile`，以防止整个结果在编译期间被计算出来。使用以下命令编译代码：

```
gcc -O3 -std=c99 -o fact_sp dist_fact_sp.c
```

我们将从一个简化版的多线程代码开始并行化，该代码将始终在两个线程中执行计算，并且在架构上并不美观。清单 17-10 展示了它。

清单 17-10. dist_fact_mp_simple.c

```c
#include <pthread.h>
#include <inttypes.h>
#include <stdio.h>

int input = 0;
int result1 = 0;

void* fact_worker1( void* arg ) {
    result1 = 0;
    for( uint64_t i = 1; i < input/2; i++ )
        if ( input % i == 0 ) result1++;
    return NULL;
}

int result2 = 0;

void* fact_worker2( void* arg ) {
    result2 = 0;
    for( uint64_t i = input/2; i <= input; i++ )
        if ( input % i == 0 ) result2++;
    return NULL;
}

uint64_t factors_mp( uint64_t num ) {
    input = num;
    pthread_t thread1, thread2;
    pthread_create( &thread1, NULL, fact_worker1, NULL );
    pthread_create( &thread2, NULL, fact_worker2, NULL );
    pthread_join( thread1, NULL );
    pthread_join( thread2, NULL );
    return result1 + result2;
}

int main( void ) {
    uint64_t input = 2000000000;
    printf( "Factors of %"PRIu64": %"PRIu64"\n",
            input, factors_mp(input ));
    return 0;
}
```

启动后，它产生了相同的结果，这是一个好迹象。

```
2000000000 的因数个数：110
```

这个程序在做什么？我们将范围 `(0, *n*]` 分成两半。两个工作线程分别计算各自半区内的因数个数。然后，当两个线程都通过 `pthread_join` 汇合后，我们可以保证它们已经完成了所有计算。只需将结果相加即可。

接着，在清单 17-11 中，我们展示了一个使用任意数量线程来计算相同结果的多线程程序。它的架构设计得更加完善。

清单 17-11. dist_fact_mp.c

```c
#include <pthread.h>
#include <unistd.h>
#include <inttypes.h>
#include <stdio.h>
#include <malloc.h>

#define THREADS 4

struct fact_task {
    uint64_t num;
    uint64_t from, to;
    uint64_t result;
};

void* fact_worker( void* arg ) {
    struct fact_task* const task = arg;
    task->result = 0;
    for( uint64_t i = task->from; i < task->to; i++ )
        if ( task->num % i == 0 ) task->result ++;
    return NULL;
}

/* 假设 threads_count < num */
uint64_t factors_mp( uint64_t num, size_t threads_count ) {
    struct fact_task* tasks = malloc( threads_count * sizeof( *tasks ) );
    pthread_t* threads = malloc( threads_count * sizeof( *threads ) );
    uint64_t start = 1;
    size_t step = num / threads_count;
    for( size_t i = 0; i < threads_count; i++ ) {
        tasks[i].num = num;
        tasks[i].from = start;
        tasks[i].to = start + step;
        start += step;
    }
    tasks[threads_count-1].to = num+1;
    for ( size_t i = 0; i < threads_count; i++ )
        pthread_create( threads + i, NULL, fact_worker, tasks + i );
    uint64_t result = 0;
    for ( size_t i = 0; i < threads_count; i++ ) {
        pthread_join( threads[i], NULL );
        result += tasks[i].result;
    }
    free( tasks );
    free( threads );
    return result;
}

int main( void ) {
    uint64_t input = 2000000000;
    printf( "Factors of %"PRIu64": %"PRIu64"\n",
            input, factors_mp(input, THREADS ) );
    return 0;
}
```

假设我们使用 `*t*` 个线程。为了计算 `*n*` 的因数个数，我们将从 1 到 `*n*` 的范围分成 `*t*` 个相等的部分。我们计算每个区间内的因数个数，然后将结果相加。

我们创建了一个名为 `struct fact_task` 的类型来保存单个任务的信息。它包含数字本身、范围边界 `from` 和 `to`，以及用于存放结果的槽位，该结果将是 `num` 在 `from` 和 `to` 之间的因数个数。

所有计算因数个数的工作线程实现方式相同，都是一个名为 `fact_worker` 的例程，它接受一个指向 `struct fact_task` 的指针，计算因数个数，并填充 `result` 字段。

执行线程启动和结果收集的代码包含在 `factors_mp` 函数中，对于给定的线程数量，该函数会：

-   分配任务描述和线程实例；
-   初始化任务描述；
-   启动所有线程；
-   通过使用 `pthread_join` 等待每个线程结束执行，并将其结果累加到公共累加器 `result` 中；
-   释放所有已分配的内存。

因此，我们将线程创建封装到一个黑盒中，这使我们能够从多线程中受益。

此代码可以使用以下命令编译：

```
gcc -O3 -std=c99 -pthread -o fact_mp dist_fact_mp.c
```

对于这个 CPU 密集型任务，多个线程在多核系统上减少了整体执行时间。

为了测试执行时间，我们将再次使用 `time` 工具（这是一个程序，而非 shell 内建命令）。为了确保使用的是该程序而非 shell 内建命令，我们在其前面加上反斜杠。

```
gcc -O3 -o sp -std=c99 dist_fact_sp.c && \time ./sp
```

```
2000000000 的因数：110
```

# 第 17 章 多线程

21.78user 0.03system 0:21.83elapsed 99%CPU (0avgtext+0avgdata 524maxresident)k
0inputs+0outputs (0major+207minor)pagefaults 0swaps

> gcc -O3 -pthread -o mp -std=c99 dist_fact_mp.c && \time ./mp

2000000000 的因数：110
25.48user 0.01system 0:06.58elapsed 387%CPU (0avgtext+0avgdata 656maxresident)k
0inputs+0outputs (0major+250minor)pagefaults 0swaps

多线程程序执行耗时 6.5 秒，而单线程版本耗时近 22 秒。这是一个巨大的改进。

为了讨论性能，我们将引入加速比的概念。**加速比**是指程序在两个资源不同的相似架构上执行速度的提升。通过引入更多线程，我们提供了更多可用资源，因此可能实现性能提升。

显然，对于第一个示例，我们选择了一个易于并行求解且效率更高的任务。

加速比并不总是如此显著（甚至可能不存在）；不过，正如我们所见，整体代码足够紧凑（如果不考虑可扩展性，代码甚至可以更短——例如，将线程数固定为参数，而非将其作为参数传递）。

■ **问题 359** 尝试不同的线程数，并在你自己的环境中找到最优值。

■ **问题 360** 阅读关于 `pthread_self` 和 `pthread_equal` 函数的资料。为什么我们不能用简单的相等运算符 `==` 来比较线程？

## 17.8.5 互斥锁

虽然线程连接是一种可行的技术，但它无法提供“运行时”控制线程执行的手段。有时，我们希望确保一个线程中执行的操作不会在其他线程中的某些操作完成之前执行。否则，系统将无法始终稳定运行：其输出将依赖于不同线程指令的实际执行顺序。这种情况发生在处理线程间共享的可变数据时。这类情况被称为**数据竞争**，因为线程会竞争资源，任何线程都可能获胜并率先访问资源。

为了防止这种情况，有多种工具可供使用，我们将从互斥锁开始介绍。

**互斥锁**（“mutual exclusion”的缩写）是一种可以处于两种状态的对象：锁定和解锁。

我们通过两个操作来使用它们。

• 锁定。将状态从解锁变为锁定。如果互斥锁已被锁定，则尝试锁定的线程会等待，直到该互斥锁被其他线程解锁。

• 解锁。如果互斥锁处于锁定状态，则将其变为解锁。

互斥锁常用于提供对共享资源（如共享数据）的独占访问。

想要使用资源的线程会锁定互斥锁，该互斥锁专门用于控制对资源的访问。资源使用完毕后，线程会解锁互斥锁。

互斥锁的锁定和解锁操作同时充当编译器和完整硬件内存屏障，因此任何读取或写入操作都不能在锁定之前或解锁之后被重排序。

清单 17-12 展示了一个需要使用互斥锁的示例程序。

### 清单 17-12. mutex_ex_counter_bad.c

```c
#include <pthread.h>
#include <inttypes.h>
#include <stdio.h>
#include <unistd.h>

pthread_t t1, t2;
uint64_t value = 0;

void* impl1( void* _ ) {
  for (int n = 0; n < 10000000; n++) {
    value += 1;
  }
  return NULL;
}

int main(void) {
  pthread_create( &t1, NULL, impl1, NULL );
  pthread_create( &t2, NULL, impl1, NULL );
  pthread_join( t1, NULL );
  pthread_join( t2, NULL );
  printf( "%"PRIu64"\n", value );
  return 0;
}
```

该程序包含两个线程，均由函数 `impl1` 实现。这两个线程会持续将共享变量 `value` 递增 10000000 次。

编译此程序时应禁用优化，以防止这个递增循环被转换为一条 `value += 10000000` 语句（或者我们可以将 `value` 声明为 `volatile`）。

```bash
gcc -O0 -pthread mutex_ex_counter_bad.c
```

然而，最终输出结果并非我们可能预想的 20000000，并且每次运行可执行文件时结果都不同：

```bash
./a.out
./a.out
./a.out
```

问题在于，从 C 语言的角度来看，递增一个变量并非原子操作。生成的汇编代码通过使用多条指令来读取值、加一、再写回，符合这一描述。这允许调度器在某个递增操作“执行中途”将 CPU 交给另一个线程。优化后的代码可能具有相同的行为，也可能没有。

为了防止这种混乱，我们将使用互斥锁（mutex）来授予某个线程独占 `value` 的特权。这样就能强制执行正确的行为。清单 17-13 展示了修改后的程序。

### 清单 17-13. mutex_ex_counter_good.c

```c
#include <pthread.h>
#include <inttypes.h>
#include <stdio.h>
#include <unistd.h>

pthread_mutex_t m; //
pthread_t t1, t2;
uint64_t value = 0;

void* impl1( void* _ ) {
  for (int n = 0; n < 10000000; n++) {
    pthread_mutex_lock( &m );//
    value += 1;
    pthread_mutex_unlock( &m );//
  }
  return NULL;
}

int main(void) {
  pthread_mutex_init( &m, NULL ); //
  pthread_create( &t1, NULL, impl1, NULL );
  pthread_create( &t2, NULL, impl1, NULL );
  pthread_join( t1, NULL );
  pthread_join( t2, NULL );
  printf( "%"PRIu64"\n", value );
  pthread_mutex_destroy( &m ); //
  return 0;
}
```

其输出结果是一致的（尽管计算耗时更长）：

```bash
./a.out
```

互斥锁 `m` 由*程序员*与共享变量 `value` 关联起来。在 `m` 加锁和解锁之间的代码段之外，不应执行任何对 `value` 的修改。如果满足这一约束，那么一旦锁被持有，其他线程就无法更改 `value`。该锁同时也充当内存屏障。因此，在锁被持有后，`value` 会被重新读取，并且可以安全地缓存在寄存器中。无需将变量 `value` 声明为 `volatile`，因为那样只会抑制优化，而程序本身已经是正确的。

在使用互斥锁之前，应像 `main` 函数中所示那样，通过 `pthread_mutex_init` 对其进行初始化。该函数接受属性参数，就像 `pthread_create` 函数一样，这些属性可用于创建递归互斥锁、创建死锁检测互斥锁、控制鲁棒性（如果互斥锁拥有者线程死亡会发生什么？）等。

要销毁互斥锁，则调用 `pthread_mutex_unlock`。

■ **问题 361** 什么是递归互斥锁？它与普通互斥锁有何不同？

## 17.8.6 死锁

单个互斥锁很少引发问题。然而，当同时锁定多个互斥锁时，可能会发生几种奇怪的情况。请看清单 17-14 所示的示例。

### 清单 17-14. deadlock_ex

```
mutex A, B;

thread1 () {
  lock(A);
  lock(B);
  unlock(B);
  unlock(A);
}

thread2() {
  lock(B);
  lock(A);
  unlock(A);
  unlock(B);
}
```

这段伪代码演示了一种两个线程都可能永远挂起的情况。想象一下，由于不巧的调度，发生了以下操作序列：

• 线程 1 锁定了 *A*；控制权转移到线程 2。

• 线程 2 锁定了 *B*；控制权转移到线程 1。

之后，线程将尝试执行以下操作：

• 线程 1 将尝试锁定 *B*，但 *B* 已被线程 2 锁定。

• 线程 2 将尝试锁定 *A*，但 *A* 已被线程 1 锁定。

两个线程将永远卡在此状态。当线程卡在锁定状态，等待对方执行解锁时，这种情况称为**死锁**。

死锁的原因是不同线程获取锁的顺序不同。这引出了一个简单的规则，在我们需要同时锁定多个互斥量时，大多数情况下都能派上用场。

■ **预防死锁** 将程序中的所有互斥量按一个假想的顺序排列。只按照该顺序锁定互斥量。

### 17.8.7 活锁

`活锁`是一种两个线程都卡住，但并非处于等待互斥量解锁状态的情况。它们的状态在变化，但并没有真正取得进展。例如，pthreads 不允许你检查互斥量是否已被锁定。提供关于互斥量状态的信息是无用的，因为一旦你获取了该信息，它可能已经被另一个线程改变了。

```
if ( 互斥量未锁定 ) {

/* 我们仍然不知道互斥量是否被锁定。

其他线程可能已经多次锁定或解锁了它。 */

}
```

然而，`pthread_mutex_trylock` 是允许的，它要么锁定一个互斥量，要么在互斥量已被其他线程锁定时返回一个错误。与 `pthread_mutex_lock` 不同，它不会阻塞当前线程等待解锁。使用 `pthread_mutex_trylock` 可能导致活锁情况。清单 17-15 展示了一个用伪代码编写的简单示例。

#### 清单 17-15. livelock_ex

```
mutex m1, m2;

thread1() {

lock( m1 );

while ( mutex_trylock m2 指示 LOCKED ) {

unlock( m1 );

等待一段时间;

lock( m1 );

}

// 现在没问题了，因为两个锁都已获取

}

thread2() {

lock( m2 );

while ( mutex_trylock m1 指示 LOCKED ) {

unlock( m2 );

等待一段时间;

lock( m2 );

}

// 现在没问题了，因为两个锁都已获取

}
```

每个线程都试图违背“锁应始终以相同顺序获取”的原则。它们都想锁定两个互斥量 `m1` 和 `m2`。

第一个线程执行如下操作：

• 锁定互斥量 `m1`。

• 尝试锁定互斥量 `m2`。如果失败，则解锁 `m1`，等待，然后再次锁定 `m1`。

这个暂停旨在给另一个线程时间锁定 `m1` 和 `m2`，并执行它想做的任何操作。然而，我们可能会陷入一个循环：

1.  线程 1 锁定 `m1`，线程 2 锁定 `m2`。
2.  线程 1 发现 `m2` 已被锁定，暂时解锁 `m1`。
3.  线程 2 发现 `m1` 已被锁定，暂时解锁 `m2`。
4.  回到步骤一。

这个循环可能永远持续下去，或者造成显著的延迟；这完全取决于操作系统调度器。因此，这段代码的问题在于存在一些执行路径，会永远阻止线程取得进展。

### 17.8.8 条件变量

条件变量与互斥量一起使用。它们就像导线一样，传输一个脉冲来唤醒一个正在等待某个条件满足的睡眠线程。

互斥量通过控制线程对资源的访问来实现同步；而条件变量则允许线程基于额外的规则进行同步。例如，在共享数据的情况下，数据的实际值可能是此类规则的一部分。

条件变量使用的核心包含三个新实体：

• 条件变量本身，类型为 `pthread_cond_t`。
• 通过条件变量发送唤醒信号的函数 `pthread_cond_signal`。
• 等待通过条件变量接收唤醒信号的函数 `pthread_cond_wait`。

这两个函数只能在同一个互斥量的锁定和解锁之间使用。

在 `pthread_cond_wait` 之前调用 `pthread_cond_signal` 是错误的，否则程序可能会卡住。

让我们研究一个最小工作示例，如清单 17-16 所示。

#### 清单 17-16. condvar_mwe.c

```c
#include <pthread.h>

#include <stdio.h>

#include <stdbool.h>

#include <unistd.h>

pthread_cond_t condvar = PTHREAD_COND_INITIALIZER;

pthread_mutex_t m;

bool sent = false;

void* t1_impl( void* _ ) {

pthread_mutex_lock( &m );

puts( "Thread2 before wait" );

while (!sent)

pthread_cond_wait( &condvar, &m );

puts( "Thread2 after wait" );

pthread_mutex_unlock( &m );

return NULL;

}

void* t2_impl( void* _ ) {

pthread_mutex_lock( &m );

puts( "Thread1 before signal" );

sent = true;

pthread_cond_signal( &condvar );

puts( "Thread1 after signal" );

pthread_mutex_unlock( &m );

return NULL;

}

int main( void ) {

pthread_t t1, t2;

pthread_mutex_init( &m, NULL );

pthread_create( &t1, NULL, t1_impl, NULL );

sleep( 2 );

pthread_create( &t2, NULL, t2_impl, NULL );

pthread_join( t1, NULL );

pthread_join( t2, NULL );

pthread_mutex_destroy( &m );

return 0;

}
```

运行这段代码将产生以下输出：

```
./a.out

Thread2 before wait

Thread1 before signal

Thread1 after signal

Thread2 after wait
```

初始化条件变量可以通过赋值一个特殊的预处理器常量 `PTHREAD_COND_INITIALIZER` 或调用 `pthread_cond_init` 来完成。后者可以接受一个指向 `pthread_condattr_t` 类型属性的指针，类似于 `pthread_create` 或 `pthread_mutex_init`。

在这个例子中，创建了两个线程：`t1` 执行 `t1_impl` 中的指令，`t2` 执行 `t2_impl` 中的指令。

第一个线程锁定互斥量 `m`。然后它等待一个可以通过条件变量 `condvar` 传输的信号。注意，`pthread_cond_wait` 也接受指向当前已锁定互斥量的指针。

现在 `t1` 正在休眠，等待信号到来。互斥量 `m` 会立即被解锁！当线程收到信号时，它会自动重新锁定互斥量，并从 `pthread_cond_wait` 调用之后的下一条语句继续执行。

另一个线程锁定同一个互斥量 `m`，并通过 `condvar` 发出信号。`pthread_cond_signal` 通过 `condvar` 发送信号，解除至少一个阻塞在条件变量 `condvar` 上的线程的阻塞状态。

`pthread_cond_broadcast` 函数将解除所有等待此条件变量的线程的阻塞状态，使它们像都调用了 `pthread_mutex_lock` 一样竞争相应的互斥量。由调度器决定它们获得 CPU 访问权的顺序。

正如我们所见，条件变量让我们可以阻塞直到收到信号。另一种方法是“忙等待”，即不断检查某个变量的值（这会严重影响性能并增加不必要的功耗），如下所示：

```
while (somecondition == false);
```

我们当然可以让线程休眠一段时间，但这样我们仍然会醒来得太少而无法及时响应事件，或者醒来得太频繁：

```
while (somecondition == false)

sleep(1); /* 或其他让我们休眠时间更短的方法 */
```

条件变量让我们能够等待恰到好处的时间，并在锁定状态下继续执行线程。

需要解释一个重要点。为什么我们引入了一个共享变量 `sent`？为什么我们要将它和条件变量一起使用？为什么我们在 `while (!sent)` 循环内等待？

最重要的原因是，实现允许*对等待线程产生虚假唤醒*。这意味着线程不仅可以在收到信号后从等待中唤醒，而且可以*在任何时候*唤醒。在这种情况下，由于 `sent` 变量只在发送信号前设置，虚假唤醒会检查它的值，如果它仍然等于 `false`，则会再次调用 `pthread_cond_wait`。

### 17.8.9 自旋锁

互斥锁是一种可靠的同步方式。尝试锁定已被另一个线程占用的互斥锁会使当前线程进入休眠状态。让线程休眠和唤醒它是有代价的，尤其是上下文切换的开销，但如果等待时间较长，这些代价是值得的。我们花费少量时间进入休眠和唤醒，但在长时间的休眠状态下，线程不会占用 CPU。

第 17 章 ■ 多线程

# 那么替代方案是什么？那就是主动空闲，其简单的伪代码如下：

```c
while ( locked == true ) {
    /* 什么也不做 */
}
locked = true;
```

变量`locked`是一个标志，表示是否有线程占用了锁。如果另一个线程占用了锁，当前线程将不断轮询其值，直到它被改回。否则，它将继续自行获取锁。这会浪费 CPU 时间（并增加功耗），这是不好的。然而，如果预计等待时间非常短，它可以提高性能。这种机制称为自旋锁。

自旋锁仅在多核和多处理器系统上有意义。在单核上使用自旋锁是无效的。想象一个线程进入自旋锁内部的循环。它一直等待其他线程改变`locked`的值，但此时没有其他线程在执行，因为只有一个核心在线程间切换。最终调度器会将当前线程休眠并允许其他线程执行，但这意味着我们白白浪费了 CPU 周期来执行一个空循环！在这种情况下，立即休眠总是更好的选择，因此自旋锁没有用处。

当然，这种情况也可能发生在多核系统上，但通常也有很好的机会，即另一个线程会在分配给当前线程的时间片到期之前解锁自旋锁。

总的来说，使用自旋锁可能有利也可能不利；这取决于系统配置、程序逻辑和工作负载。如有疑问，请进行测试并优先使用互斥锁（互斥锁的实现通常先尝试自旋一定次数，如果仍未解锁，则进入休眠状态）。

在实践中实现一个快速且正确的自旋锁并非易事。有许多问题需要解答，例如：

* 在加锁和/或解锁时是否需要内存屏障？如果需要，是哪种？例如，Intel 64 有 `lfence`、`sfence` 和 `mfence`。
* 如何确保标志修改是原子的？例如，在 Intel 64 中，指令 `xchg` 就足够了（在多处理器情况下需加上 `lock` 前缀）。

pthreads 为我们提供了一种精心设计且可移植的自旋锁机制。更多信息，请参考以下函数的 man 手册：
* `pthread_spin_lock`
* `pthread_spin_destroy`
* `pthread_spin_unlock`

## 17.9 信号量

信号量是一个共享的整型变量，可以对其执行三种操作。
* 使用参数 *N* 进行初始化。将其值设置为 *N*。
* 等待（进入）。如果值不为零，则将其递减。否则等待直到其他线程将其递增，然后继续执行递减操作。
* 释放（离开）。将其值递增。

显然，这个变量的值（不能直接访问）不能低于 0。

信号量*不是* pthreads 规范的一部分；我们使用的是 POSIX 标准中描述其接口的信号量。但是，使用信号量的代码应使用 `-pthread` 标志进行编译。

大多数类 UNIX 操作系统同时实现了标准的 pthreads 特性和信号量。使用信号量在线程之间进行同步相当常见。

### 清单 17-17. semaphore_mwe.c

```c
#include <semaphore.h>
#include <inttypes.h>
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

sem_t sem;
uint64_t counter1 = 0;
uint64_t counter2 = 0;
pthread_t t1, t2, t3;

void* t1_impl( void* _ ) {
    while( counter1 < 10000000 ) counter1++;
    sem_post( &sem );
    return NULL;
}

void* t2_impl( void* _ ) {
    while( counter2 < 20000000 ) counter2++;
    sem_post( &sem );
    return NULL;
}

void* t3_impl( void* _ ) {
    sem_wait( &sem );
    sem_wait( &sem );
    printf("End: counter1 = %" PRIu64 " counter2 = %" PRIu64 "\n", counter1, counter2 );
    return NULL;
}

int main(void) {
    sem_init( &sem, 0, 0 );
    pthread_create( &t3, NULL, t3_impl, NULL );
    sleep( 1 );
    pthread_create( &t1, NULL, t1_impl, NULL );
    pthread_create( &t2, NULL, t2_impl, NULL );
    sem_destroy( &sem );
    pthread_exit( NULL );
    return 0;
}
```

`sem_init` 函数初始化信号量。它的第二个参数是一个标志：0 对应于进程本地信号量（可由不同线程使用），非零值设置一个对多个进程可见的信号量。第三个参数设置信号量的初始值。使用 `sem_destroy` 函数删除信号量。在示例中，创建了两个计数器和三个线程。

线程 t1 和 t2 将各自的计数器递增到 10000000 和 20000000，然后通过调用 `sem_post` 递增信号量值 `sem`。t3 通过两次递减信号量值来锁定自身。然后，当信号量被其他线程递增两次后，t3 将计数器打印到标准输出。

`pthread_exit` 调用确保主线程不会在所有其他线程完成工作之前提前终止。

信号量在以下任务中非常有用：
* 禁止超过 *n* 个进程同时执行某段代码。
* 让一个线程等待另一个线程完成特定操作，从而对其操作施加顺序。
* 保持不超过固定数量的工作线程并行执行某项任务。线程过多可能会降低性能。

具有两种状态的信号量并不完全等同于互斥锁。与只能由锁定它的同一线程解锁的互斥锁不同，信号量可以由任何线程自由更改。

我们将在清单 17-18 中看到另一个信号量使用的示例，使两个线程同时开始每个循环迭代（当循环体执行时，它们等待其他循环完成一次迭代）。

对信号量的操作显然同时充当了编译器和硬件内存屏障。

有关信号量的更多信息，请参考以下函数的 man 手册：
* `sem_close`
* `sem_destroy`
* `sem_getvalue`
* `sem_init`
* `sem_open`
* `sem_post`
* `sem_unlink`
* `sem_wait`

**问题 364** 什么是命名信号量？为什么即使进程终止，也必须强制解除其链接？

在这种情况下，信号量本身将被放置在共享页面中，在执行 `fork()` 系统调用后，该页面不会被物理复制。

## 17.10 Intel 64 有多强？

具有宽松内存模型的抽象机器可能难以理解。乱序写入、来自未来的返回值以及推测性读取令人困惑。Intel 64 被认为通常很强。在大多数情况下，它保证满足相当多的约束，包括但不限于以下内容：
* 存储不会与较旧的存储重新排序。
* 存储不会与较旧的加载重新排序。
* 加载不会与其他加载重新排序。
* 在多处理器系统中，对同一位置的存储具有全局顺序。

也存在一些例外情况，例如：
* 使用诸如 `movntdq` 之类的指令绕过缓存写入内存，可能会与其他存储重新排序。
* 像 `rep movs` 这样的字符串指令可能会与其他存储重新排序。

完整的保证列表可以在文献 [15] 的第 3 卷，第 8.2.2 节中找到。

然而，根据文献[15]所述，“[对不同位置的旧写入操作，读取操作可能会被重排序，但对同一位置的旧写入操作则不会](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par16)。”因此，切勿被误导：内存重排序确实会发生。清单 17-18 中展示的一个简单程序，演示了由硬件执行的内存重排序。该程序实现了清单 17-4 中已展示的一个示例，其中包含两个线程和两个共享变量 `x` 和 `y`。第一个线程执行存储 `x` 和加载 `y` 操作，第二个线程执行存储 `y` 和加载 `x` 操作。编译器屏障确保这两个语句按相同顺序转换为汇编代码。如第 17.10 节所述，对独立位置的存储和加载操作可能会被重排序。因此，我们无法排除此处硬件内存重排序的可能性，因为 `x` 和 `y` 是独立的！

### 清单 17-18. reordering_cpu_mwe.c

```c
#include <pthread.h>
#include <semaphore.h>
#include <stdio.h>
#include <inttypes.h>
#include <stdint.h>
#include <stdlib.h>
#include <time.h>
```

# 第 17 章 ■ 多线程

```c
sem_t sem_begin0, sem_begin1, sem_end;

int x, y, read0, read1;

void *thread0_impl( void *param )

{

for (;;) {

sem_wait( &sem_begin0 );

x = 1;

// 这仅禁用编译器重排序：

asm volatile("" ::: "memory");

// 以下行同时禁用硬件重排序：

// asm volatile("mfence" ::: "memory");

read0 = y;

sem_post( &sem_end );

}

return NULL;

};

void *thread1_impl( void *param )

{

for (;;) {

sem_wait( &sem_begin1 );

y = 1;

// 这仅禁用编译器重排序：

asm volatile("" ::: "memory");

// 以下行同时禁用硬件重排序

// asm volatile("mfence" ::: "memory");

read1 = x;

sem_post( &sem_end );

}

return NULL;

};

int main( void ) {

sem_init( &sem_begin0, 0, 0);

sem_init( &sem_begin1, 0, 0);

sem_init( &sem_end, 0, 0);

pthread_t thread0, thread1;

pthread_create( &thread0, NULL, thread0_impl, NULL);

pthread_create( &thread1, NULL, thread1_impl, NULL);

for (uint64_t i = 0; i < 100000; i++)

{

x = 0;

y = 0;

sem_post( &sem_begin0 );

sem_post( &sem_begin1 );

sem_wait( &sem_end );

sem_wait( &sem_end );

if (read0 == 0 && read1 == 0 ) {

printf( "在第 %" PRIu64 " 次迭代时发生了重排序\n", i );

exit(0);

}

}

puts("在 100000 次迭代中未检测到重排序");

return 0;

}
```

为了验证这一点，我们进行了多次实验。`main` 函数的行为如下：

1.  初始化线程、两个起始信号量以及一个结束信号量。
2.  `x = 0, y = 0`。
3.  通知线程开始执行一次事务。
4.  等待两个线程完成事务。
5.  检查是否发生了内存重排序。当加载 `x` 和加载 `y` 都返回零时，即可判断发生了重排序（因为它们被重排序到了存储操作之前）。
6.  如果检测到内存重排序，程序会通知我们并退出。否则，它会从步骤 (2) 开始重试，最多尝试 100000 次。

每个线程等待主线程发出开始信号，执行事务，然后通知主线程。接着，整个过程重新开始。

运行后，你会发现 100000 次迭代足以观察到内存重排序。

```
> gcc -pthread -o ordering -O2 ordering.c
> ./ordering
在第 128 次迭代时发生了重排序
> ./ordering
在第 12 次迭代时发生了重排序
> ./ordering
在第 171 次迭代时发生了重排序
> ./ordering
在第 80 次迭代时发生了重排序
> ./ordering
在第 848 次迭代时发生了重排序
> ./ordering
在第 366 次迭代时发生了重排序
> ./ordering
在第 273 次迭代时发生了重排序
> ./ordering
在第 105 次迭代时发生了重排序
> ./ordering
在第 14 次迭代时发生了重排序
> ./ordering
在第 5 次迭代时发生了重排序
> ./ordering
在第 414 次迭代时发生了重排序
```

这看起来可能很神奇，但这里展示的甚至比汇编语言更底层，它引入了软件中很少观察到（但仍然持续存在）的 bug。多线程软件中的此类 bug *非常*难以捕捉。想象一下，一个 bug 在连续运行四个月后才出现，它破坏了堆，并在触发后又经过 42 次内存分配才导致程序崩溃！因此，以无锁方式编写高性能多线程软件需要极高的专业知识。

因此，我们需要做的是添加 `mfence` 指令。将编译器屏障替换为完整的内存屏障 `asm volatile( "mfence":::"memory");` 可以解决这个问题，并且重排序将完全消失。如果我们这样做，无论尝试多少次迭代，都不会检测到重排序。

## 17.11 什么是无锁编程？

我们已经了解了在多线程环境中工作时如何确保操作的一致性。每当我们需要对共享数据或资源执行复杂操作而不受其他线程干扰时，我们都会锁定与该资源或内存块关联的互斥锁。

如果满足以下两个约束，我们就说代码是**无锁**的：
- 不使用互斥锁。
- 系统不能被无限期地锁定。这包括活锁。

换句话说，这是一系列确保在不使用互斥锁的情况下安全操作共享数据的技术。

我们几乎总是只期望程序代码的一部分满足无锁属性。例如，一个数据结构（如队列）如果用于操作它的函数是无锁的，那么它就可以被认为是无锁的。因此，这并不能阻止我们完全死锁，但只要我们在调用诸如 `enqueue` 或 `dequeue` 之类的函数，程序就能取得进展。

从程序员的角度来看，无锁编程与传统互斥锁的使用不同，因为它引入了两个通常由互斥锁解决的问题：
1.  **重排序**。虽然互斥锁操作隐含了编译器和硬件内存屏障，但在没有它们的情况下，你必须明确指定在何处放置内存屏障。你不会想在每条语句之后都放置它们，因为这会严重影响性能。
2.  **非原子操作**。互斥锁锁定和解锁之间的操作在某种意义上是安全且原子的。没有其他线程可以修改与该互斥锁关联的数据（除非在锁定-解锁区域之外存在不安全的操作）。没有这种机制，我们只能使用非常有限的原子操作，我们将在本章后面学习这些操作。

在大多数现代处理器上，对自然对齐的原生类型进行读写操作是原子的。自然对齐意味着将变量对齐到与其大小相对应的边界上。

在 Intel 64 架构上，无法保证大于 8 字节的读写操作是原子的。其他内存交互通常是非原子的。这包括但不限于：
- 由 SSE（流式 SIMD 扩展）指令执行的 16 字节读写操作。
- 字符串操作（`movsb` 指令等）。
- 许多操作在单处理器系统上是原子的，但在多处理器系统中则不是（例如，`inc` 指令）。

要使它们成为原子操作，需要使用特殊的 `lock` 前缀，这可以防止其他处理器在上述指令的各阶段之间执行它们自己的读取-修改-写入序列。例如，`inc <addr>` 指令必须从内存中读取字节，然后写回其递增后的值。如果没有 `lock` 前缀，其他操作可能会在中间介入，从而导致值丢失。

以下是一些非原子操作的示例：

```c
char buf[1024];
uint64_t* data = (uint64_t*)(buf + 1);

/* 非原子：未自然对齐 */
*data = 0;

/* 非原子：递增可能需要一次读取和一次写入 */
++global_aligned_var;

/* 原子写入 */
global_aligned_var = 0;

void f(void) {
    /* 原子读取 */
    int64_t local_variable = global_aligned_var;
}
```

这些情况是特定于架构的。我们还希望以原子方式执行更复杂的操作（例如，递增计数器）。为了在不使用互斥锁的情况下安全地执行这些操作，工程师们发明了有趣的底层操作，例如比较并交换（CAS）。一旦此操作在特定架构上作为机器指令实现，它就可以与更简单的非原子读写操作结合使用，以实现许多无锁算法和数据结构。

`CAS` 指令作为一个原子操作序列运行，由以下等效的 C 函数描述：

```c
bool cas(int* p , int old, int new) {
    if (*p != old) return false;
    *p = new;
    return true;
}
```

当你读取并写回一个修改后的值时，共享计数器就是我们需要 `CAS` 指令来执行原子递增或递减的典型情况。清单 17-19 展示了执行此操作的函数。

***清单 17-19.*** `cas_counter.c`

```markdown
# 第 17 章 ■ 多线程

```c
int add(int* p, int add ) {
    bool done = false;
    int value;
    while (!done) {
        value = *p;
        done = cas(p, value, value + add );
    }
    return value + add;
}
```

这个例子展示了许多基于 CAS 的算法中常见的典型模式。它们读取某个内存位置，计算其修改后的值，然后反复尝试，如果当前内存值等于旧值，则交换回新值。如果该内存位置被另一个线程修改，则此操作会失败；然后整个读取-修改-写入周期会重复进行。

Intel 64 实现了 CAS 指令 `cmpxchg`、`cmpxchg8b` 和 `cmpxchg16b`。在多处理器的情况下，它们还需要使用 `lock` 前缀。

指令 `cmpxchg` 特别值得关注。它接受两个操作数：寄存器或内存，以及一个寄存器。它将 `rax`[⁴] 与第一个操作数进行比较。如果它们相等，则设置 `zf` 标志，并将第二个操作数的值加载到第一个操作数中。否则，将第一个操作数的实际值加载到 `rax` 中，并清除 `zf` 标志。

这些指令可以用作实现互斥锁和信号量的一部分。

正如我们将在 17.12.2 节中看到的，现在有一种符合标准的方式来使用比较并交换操作（以及操作原子变量）。我们建议坚持使用这种方式，以防止代码不可移植，并尽可能使用原子操作。当你需要以原子方式执行复杂操作时，请使用互斥锁，或者坚持使用由专家实现的无锁数据结构：编写无锁数据结构已被证明是一项挑战。

## ■ **问题 365** 什么是 ABA 问题？

## ■ **问题 366** 阅读 Intel 文档 [15] 中关于 `cmpxchg` 的描述。

## 17.12 C11 内存模型

### 17.12.1 概述

大多数时候，我们希望编写在每个架构上都正确的代码。为此，我们将其建立在 C11 标准中描述的内存模型之上。当实际硬件架构较弱时，编译器可能会以直接的方式实现某些操作，或发出特殊指令来强制执行某些保证。

与 Intel 64 相反，C11 内存模型相当弱。它保证了数据依赖排序，但仅此而已，因此在 17.4 节提到的分类中，它对应于第二种：具有依赖排序的弱模型。还有其他硬件架构提供类似的弱保证，例如 ARM。

由于 C 语言的弱特性，为了编写可移植代码，我们*不能假设*它会在通常较强的架构（如 Intel 64）上执行，原因有二。

*   当为其他较弱的架构重新编译时，由于硬件重排序的工作方式，观察到的程序行为会发生变化。

*   当为同一架构重新编译时，可能会发生不破坏标准所施加的弱排序规则的编译器重排序。这可能会改变观察到的程序行为，至少对于某些执行轨迹而言。

### 17.12.2 原子操作

可用于编写快速多线程程序的重要 C11 特性是原子操作（参见 [7] 的第 7.17 节）。这些是特殊的变量类型，可以原子方式修改。要使用它们，请包含头文件 `stdatomic.h`。

[⁴]: 或者 `eax`、`ax`、`al`——取决于操作数大小。

显然，需要架构支持才能高效地实现它们。在最坏的情况下，当架构不支持任何此类操作时，每个此类变量都会与一个互斥锁配对，该互斥锁将在修改变量甚至读取变量时被锁定。

原子操作允许我们在某些情况下对公共数据执行线程安全的操作。通常可以避免使用涉及互斥锁的繁重机制。然而，以无锁方式编写诸如队列之类的数据结构并非易事。为此，我们强烈建议将此类现有实现用作“黑盒”。

C11 定义了一个新的 `_Atomic()` 类型说明符。你可以按如下方式声明一个原子整数：`_Atomic(int) counter;`

`_Atomic` 将类型名称转换为原子类型的名称。或者，你可以直接使用原子类型，如下所示：

`atomic_int counter;`

`_Atomic(T)` 与直接类型 `atomic_T` 之间的完整对应关系可以在 [7] 的第 7.17.6 节中找到。

原子*局部*变量*不应*直接初始化；相反，应使用宏 `ATOMIC_VAR_INIT`。这是可以理解的，因为在某些硬件能力较弱的架构上，每个此类变量都应关联一个互斥锁，该互斥锁也需要创建和初始化。全局原子变量保证处于正确的初始状态。`ATOMIC_VAR_INIT` 应在变量声明时与初始化一起使用；但是，如果你想稍后初始化变量，请使用 `atomic_init` 宏。

```c
void f(void) {
    /* 声明时初始化 */
    atomic_int x = ATOMIC_VAR_INIT( 42 );
    atomic_int y;
    /* 稍后初始化 */
    atomic_init( &y, 42 );
}
```

你有责任确保原子变量的初始化在其任何其他操作之前完成。换句话说，对正在初始化的变量进行并发访问是一种数据竞争。

原子变量只能通过语言标准中定义的接口进行操作。它由几个操作组成，例如加载、存储、交换等。每个操作都有两个版本。

*   显式版本，它接受一个额外的参数，描述内存顺序。其名称以 `_explicit` 结尾。例如，加载操作是 `T atomic_load_explicit( _Atomic(T) *object, memory_order order );`

*   隐式版本，它意味着最强的内存顺序（顺序一致性）。没有 `_explicit` 后缀。例如，`T atomic_load( _Atomic(T) *object );`

### 17.12.3 C11 中的内存顺序

内存顺序由以下枚举常量之一描述（按严格性递增顺序）。

*   `memory_order_relaxed` 意味着最弱的模型：只要单线程程序的可观察行为保持不变，任何内存重排序都是可能的。

*   `memory_order_consume` 是 `memory_order_acquire` 的一个较弱版本。

*   `memory_order_acquire` 意味着加载操作具有获取语义。

*   `memory_order_release` 意味着存储操作具有释放语义。

*   `memory_order_acq_rel` 结合了获取和释放语义。

*   `memory_order_seq_cst` 意味着*对所有标记了它的操作*不执行任何内存重排序，无论引用的是哪个原子变量。

通过提供一个显式的内存排序常量，我们可以控制希望如何允许操作被*可观察地*重排序。这既包括编译器重排序，也包括硬件重排序，因此当编译器发现编译器重排序无法提供我们所需的所有保证时，它还会发出特定于平台的指令，例如 `sfence`。

`memory_order_consume` 选项很少使用。它依赖于“消费操作”的概念。此操作是一个事件，发生在从内存中读取一个值，然后在后续多个操作中使用该值时，从而创建数据依赖关系。

在较弱的架构（如 PowerPC 或 ARM）中，由于其利用数据依赖关系来对内存访问施加特定顺序，因此使用它可以带来更好的性能。这样一来，就省去了昂贵的硬件内存屏障指令，因为这些架构无需显式屏障就能保证数据依赖顺序。然而，由于这种顺序在编译器中难以高效且正确地实现，它通常被直接映射到 `memory_order_acquire`，后者是一个稍强一些的版本。我们不建议使用它。更多信息请参考[ [30]](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par31)。

这些内存排序选项的**获取语义**和**释放语义**直接对应于我们在第 17.7 节中研究的概念。

`memory_order_seq_cst` 对应于我们在第 17.4 节中阐述的顺序一致性概念。由于所有对原子变量的非显式操作都将其作为默认的内存排序值接受，因此 C11 原子变量默认是顺序一致的。这是最安全的路径，并且通常也比互斥锁更快。

较弱的排序更难正确使用，但它们也能带来更好的性能。

`atomic_thread_fence(memory_order order)` 允许我们插入一个内存屏障（包括编译器和硬件屏障），其强度对应于指定的内存排序。例如，此操作对 `memory_order_relaxed` 没有影响，但对于 Intel 64 上的顺序一致排序，将发出 `mfence` 指令（同时包含编译器屏障）。

### 17.12.4 操作

可以对原子变量执行以下操作（`T` 表示非原子类型，`U` 指算术运算中另一个参数的类型；对于除指针外的所有类型，它与 `T` 相同，对于指针，它是 `ptrdiff_t`）。

`void atomic_store(volatile _Atomic(T)* object, T value);`

`T atomic_load(volatile _Atomic(T)* object);`

`T atomic_exchange(volatile _Atomic(T)* object, desired);`
```

# 第 17 章 ■ 多线程

## 17.13 总结

`T atomic_fetch_add(volatile _Atomic(T)* object, U operand);`
`T atomic_fetch_sub(volatile _Atomic(T)* object, U operand);`
`T atomic_fetch_or (volatile _Atomic(T)* object, U operand);`
`T atomic_fetch_xor(volatile _Atomic(T)* object, U operand);`
`T atomic_fetch_and(volatile _Atomic(T)* object, U operand);`
`bool atomic_compare_exchange_strong(volatile _Atomic(T)* object, T * expected, T desired);`
`bool atomic_compare_exchange_weak(volatile _Atomic(T)* object, T * expected, T desired);`

所有这些操作都可以使用 `_explicit` 后缀，以提供内存排序作为附加参数。

加载和存储函数无需进一步解释；我们将简要讨论其他函数。`atomic_exchange` 是加载和存储的组合：它将原子变量的值替换为 `desired`，并返回其旧值。

`fetch_op` 系列操作用于原子地更改原子变量的值。想象一下你需要递增一个原子计数器。没有 `fetch_add` 是不可能做到的，因为要递增它，你需要在其旧值上加一，而你必须先读取旧值。此操作分三步执行：读取、加法、写入。其他线程可能会在这些步骤之间进行干扰，从而破坏原子性。

`atomic_compare_exchange_strong` 优于其弱版本，因为弱版本可能会虚假失败。后者在某些平台上性能更好。`atomic_compare_exchange_strong` 函数大致等价于以下伪代码：

```
if ( *object == *expected )
    *object = desired;
else
    *expected = *object;
```

如我们所见，这是一个典型的 CAS 指令，在第 17.11 节中讨论过。`atomic_is_lock_free` 宏用于检查特定的原子变量是否使用锁。

请记住，如果不提供显式的内存排序，`所有`这些操作都被假定为顺序一致的，这在 Intel 64 上意味着代码中到处都是 `mfence` 指令。这可能会严重损害性能。

布尔共享标志有一个名为 `atomic_flag` 的特殊类型。它有两种状态：设置和清除。保证对其的操作是原子的，无需使用锁。该标志应使用 `ATOMIC_FLAG_INIT` 宏初始化，如下所示：

```c
atomic_flag is_working = ATOMIC_FLAG_INIT;
```

相关的函数是 `atomic_flag_test_and_set` 和 `atomic_flag_clear`，两者都有接受内存排序描述的 `_explicit` 版本。

■ **问题 367** 阅读 `atomic_flag_test_and_set` 和 `atomic_flag_clear` 的手册页。

在本章中，我们学习了多线程编程的基础知识。我们了解了不同的内存模型，以及由于编译器和硬件优化打乱指令执行顺序而产生的问题。我们学习了如何通过放置不同的内存屏障来控制它们，也明白了为什么 `volatile` 不是解决多线程问题的方案。然后我们介绍了 pthreads，这是编写类 Unix 系统多线程应用程序最常用的标准。我们学习了线程管理，使用了互斥锁和条件变量，并理解了为什么自旋锁只在多核和多处理器系统上有意义。我们看到了即使在通常强有序的架构（如 Intel 64）上工作时，也需要考虑内存重排序，并了解了其严格性的局限性。最后，我们学习了原子变量——C11 的一个非常有用的特性，它允许我们摆脱显式互斥锁的使用，并在许多情况下在保持正确性的同时提升性能。当我们希望对复杂数据结构执行复杂操作时，互斥锁仍然很重要。

■ **问题 368** 使用多线程会带来哪些问题？
■ **问题 369** 是什么让多线程值得使用？
■ **问题 370** 即使程序不执行大量计算，我们也应该使用多线程吗？如果是，请给出一个用例。
■ **问题 371** 什么是编译器重排序？为什么要执行它？
■ **问题 372** 为什么单线程程序无法观察到编译器的内存重排序？
■ **问题 373** 内存模型有哪些种类？
■ **问题 374** 如何编写代码，使其在对两个共享变量进行操作时保持顺序一致性？
■ **问题 375** `volatile` 变量是顺序一致的吗？
■ **问题 376** 请给出一个例子，说明内存重排序如何导致非常意外的程序行为。
■ **问题 377** 反对使用 `volatile` 变量的论据有哪些？
■ **问题 378** 什么是内存屏障？
■ **问题 379** 你知道哪些类型的内存屏障？
■ **问题 380** 什么是获取语义？
■ **问题 381** 什么是释放语义？
■ **问题 382** 什么是数据依赖？你能写出数据依赖不强制操作顺序的代码吗？
■ **问题 383** `mfence`、`sfence` 和 `lfence` 之间有什么区别？
■ **问题 384** 为什么我们需要除 `mfence` 之外的指令？
■ **问题 385** 哪些函数调用充当编译器屏障？
■ **问题 386** 内联函数调用是编译器屏障吗？
■ **问题 387** 什么是线程？
■ **问题 388** 线程和进程之间的区别是什么？
■ **问题 389** 进程的状态由哪些部分组成？
■ **问题 390** 线程的状态由哪些部分组成？
■ **问题 391** 使用 pthreads 编译时为什么应该使用 `-pthread` 标志？
■ **问题 392** pthreads 是静态库还是动态库？
■ **问题 393** 我们如何知道调度器将以何种顺序执行线程？
■ **问题 394** 一个线程能否访问另一个线程的栈？
■ **问题 395** `pthread_join` 的作用是什么？我们如何使用它？
■ **问题 396** 什么是互斥锁？为什么需要它？
■ **问题 397** 每个共享的常量变量是否都应该与一个互斥锁关联？
■ **问题 398** 每个从未被修改的共享可变变量是否都应该与一个互斥锁关联？
■ **问题 399** 每个被修改的共享可变变量是否都应该与一个互斥锁关联？
■ **问题 400** 我们能否在不使用互斥锁的情况下操作共享变量？
■ **问题 401** 什么是死锁？
■ **问题 402** 如何防止死锁？
■ **问题 403** 什么是活锁？它与死锁有何不同？
■ **问题 404** 什么是自旋锁？它与活锁和死锁有何不同？
■ **问题 405** 在单核系统上应该使用自旋锁吗？为什么？
■ **问题 406** 什么是条件变量？
■ **问题 407** 既然有互斥锁，为什么还需要条件变量？
■ **问题 408** Intel 64 对内存重排序提供了哪些保证？
■ **问题 409** Intel 64 对内存重排序没有提供哪些重要保证？
■ **问题 410** 修正清单 17-18 中所示的程序，使其不发生内存重排序。
■ **问题 411** 通过使用原子变量，修正清单 17-18 中所示的程序，使其不发生内存重排序。
■ **问题 412** 什么是无锁编程？为什么它比传统的带锁多线程编程更困难？
■ **问题 413** 什么是 CAS 操作？如何在 Intel 64 中实现它？
■ **问题 414** C 内存模型的强度如何？
■ **问题 415** C 内存模型的强度是否可以控制？
■ **问题 416** 什么是原子变量？
■ **问题 417** 任何数据类型都可以是原子类型吗？
■ **问题 418** 哪些原子变量应该被显式初始化？
■ **问题 419** C11 认可哪些内存顺序？
■ **问题 420** 带有 `_explicit` 后缀的原子变量操作函数与普通版本有何不同？
■ **问题 421** 如何对原子变量执行原子递增操作？
■ **问题 422** 如何对原子变量执行原子异或操作？
■ **问题 423** `compare_exchange` 的弱版本和强版本之间有什么区别？

# 第四部分 附录

## 第 18 章

### 附录 A. 使用 gdb

调试器是您手中非常强大的工具。它允许逐步执行程序并监控其状态，包括寄存器值和内存内容。在本书中，我们使用的调试器名为 `gdb`。本附录旨在帮助您轻松迈出使用它的第一步。

调试是查找错误和研究程序行为的过程。为此，我们通常执行单步操作，观察我们感兴趣的程序状态部分。我们也可以运行程序，直到满足某个条件或到达代码中的某个位置。代码中的这种位置称为`断点`。

## 清单 18-1. print_rax_2.asm

```asm
section .data

codes:

db '0123456789ABCDEF'

section .text

global _start

_start:

mov rax, 0x1122334455667788

mov rdi, 1

mov rdx, 1

mov rcx, 64

.loop:

push rax

sub rcx, 4

sar rax, cl

and rax, 0xf

lea rsi, [codes + rax]

mov rax, 1

push rcx

syscall

pop rcx

pop rax

test rcx, rcx

jnz .loop

mov rax, 60 ; 调用 'close' 系统调用

xor rdi, rdi

syscall
```

我们将从中编译一个可执行文件`print_rax`，并启动`gdb`。

```
> nasm -o print_rax.o -f elf64 print_rax.asm
> ld -o print_rax print_rax.o
> gdb print_rax
...
(gdb)
```

`gdb`拥有自己的命令系统，通过命令与之交互。因此，每当`gdb`启动并显示其命令提示符 `(gdb)` 时，你就可以输入命令，它将相应地做出响应。

你可以通过发出 `file` 命令然后输入文件名，或者将其作为参数传递来加载可执行文件。

```
(gdb) file print_rax
Reading symbols from print_rax...(no debugging symbols found)...done.
```

在 `gdb` 命令提示符下，`<tab>` 键具有自动补全提示功能。许多命令也有简写形式。

两个最重要的命令是：
*   `quit` 退出 `gdb`。
*   `help cmd` 显示命令 `cmd` 的帮助信息。

`~/.gdbinit` 文件存储了 `gdb` 启动时自动执行的命令。也可以在当前目录下创建此类文件，但出于安全原因，此功能默认是禁用的。

**注意：** 要启用从任何目录加载 `.gdbinit` 文件，请在你的主目录下的 `~/.gdbinit` 文件中添加以下行：

```
set auto-load safe-path /
```

默认情况下，`gdb` 使用 AT&T 汇编语法。在我们的书中，我们坚持使用 Intel 语法；要更改 `gdb` 关于汇编语法的默认偏好，请在 `~/.gdbinit` 文件中添加以下行：

```
set disassembly-flavor intel
```

其他有用的命令包括：
*   `run` 启动程序执行。
*   `break x` 在标签 `x` 附近创建一个断点。当执行 `run` 或 `continue` 时，我们将在命中的第一个断点处停止，从而允许我们检查程序状态。
*   `break *address` 在指定地址处放置断点。
*   `continue` 继续运行程序。
*   `stepi` 或 `si` 单步执行一条指令；
*   `ni` 或 `nexti` 也会执行一条指令，但如果指令是 `call`，则不会进入函数。相反，它会等待被调用的函数终止，并在下一条指令处中断。

让我们执行以下操作：

```
(gdb) break _start
Breakpoint 1 at 0x4000b0
(gdb) start
Function "main" not defined.
Make breakpoint pending on future shared library load? (y or [n]) n
Starting program: /home/stud/test/print_rax
Breakpoint 1, 0x00000000004000b0 in _start ()
```

我们在放置在 `_start` 标签处的断点处停止了。让我们使用以下命令切换到伪图形模式：

```
layout asm
layout regs
```

结果如图 18-1 所示。该布局由三个窗口组成：
*   顶部显示寄存器及其当前值。
*   中间部分显示反汇编代码。
*   底部是一个交互式提示符。
*   其中一个窗口当前处于焦点状态。`Ctrl-X` 和 `Ctrl-O` 可以让你在它们之间切换。
*   可以使用箭头键上下滚动当前窗口。
*   `print /FMT <val>` 允许查看寄存器内容或内存值。寄存器名称以美元符号为前缀，例如：`$rax`。
*   `x /FMT <address>` 是另一个非常有用的检查内存内容的命令。与 `print` 不同，它期望一个间接级别，因此它接受一个指针。

![img/index-417_1.png](img/index-417_1.png)

### 图 18-1. gdb 用户界面：asm + regs 布局

`FMT`（由 `print` 和 `x` 命令使用）是一种编码的格式描述。它允许我们显式地选择数据类型以正确解释内存内容。

`FMT` 由一个格式字母和一个大小字母组成。最有用的格式字母是：
*   `x`（十六进制）
*   `a`（地址）
*   `i`（指令，尝试进行反汇编）
*   `c`（字符）
*   `s`（以 null 结尾的字符串）

最有用的尺寸字母是 `b`（字节）和 `g`（巨型，8 字节）。

要获取变量的地址，请使用 `&` 符号。以下示例将展示其便捷之处。

以下是基于清单 18-1 所示程序的一些示例：
*   显示 `rax` 的内容：

```
(gdb) print $rax
$1 = 1234605616436508552
```

*   显示 `codes` 的第一个字符：

```
(gdb) print /c codes
$2 = '0'
```

*   反汇编地址 `_start` 处的指令：

```
(gdb) x /i &_start
0x4000b0 <_start>: movabs rax,0x1122334455667788
```

*   反汇编当前指令：

```
(gdb) x /i $rip
=> 0x4000e9 <_start.loop+32>: jne 0x4000c9 <_start.loop>
```

*   检查 `codes` 的内容。`x` 命令的 `/FMT` 部分可以以元素数量开头。在我们的例子中，`/12cb` 表示“12 个字符，每个字符占一个字节”。

```
(gdb) x /12cb &codes
0x6000f8 <codes>: 48 '0' 49 '1' 50 '2' 51 '3' 52 '4' 53 '5' 54 '6'
                  55 '7'
0x600100: 56 '8' 57 '9' 65 'A' 66 'B'
```

*   检查栈顶的 8 个字节：

```
(gdb) x /x $rsp
0x7fffffffdf90: 0x01
```

*   检查栈中存储的第二个四字（qword）：

```
(gdb) x/x $rsp+8
0x7fffffffdf98: 0xc1
```

**问题 424：** 研究 `help x` 命令的输出。

要高效地将 GDB 与 C 程序一起使用，请记住始终使用 `-ggdb` 编译器选项。它会生成 GDB 可以使用的额外信息，例如 `.line` 节或局部变量的符号。

处理 C 代码的合适布局是 `src`；输入 `layout src` 即可切换到该布局。图 18-2 描绘了此布局。

![img/index-419_1.png](img/index-419_1.png)

### 图 18-2. GDB 用户界面：src 布局

另一个有用的选项是研究和导航调用栈。每次调用任何函数时，它都会使用栈的一部分来存储其局部变量。为了演示导航，我们将使用清单 18-2 中所示的一个简单程序。

### 清单 18-2. call_stack.c

```c
#include <stdio.h>

void g(int garg) {

    int glocal = 99;

    puts("Inside g");

}

void f(int farg) {

    int flocal = 44;

    g( flocal );

}

int main( void ) {

    f( 42 );

    return 0;

}
```

我们将编译该程序并如下启动 GDB：

```
> gcc -ggdb call_stack.c -o call_stack
```

> gdb call_stack

然后，我们在函数 `g` 处设置一个断点，并按如下方式运行程序：

```
(gdb) break g

Breakpoint 1 at 0x400531: file call_stack.c, line 5.

(gdb) run

Starting program: .../call_stack

Breakpoint 1, g (garg=0) at call_stack.c:5

5 puts("Inside g");
```

如果需要，我们可以输入 `layout src`。

程序将运行并在函数 `g` 开始的第 4 行停止。我们可以使用 `print` 命令探索局部变量或参数。大多数情况下，GDB 会为我们推断出正确的类型。

```
(gdb) print garg

$1 = 44
```

我们想查看当前启动了哪些函数。`backtrace` 命令就是实现此目的的方法。

```
(gdb) backtrace

#0 g (garg=44) at call_stack.c:4

#1 0x0000000000400561 in f (farg=42) at call_stack.c:10

#2 0x0000000000400572 in main () at call_stack.c:14
```

GDB 知道有三个栈帧，我们可以使用 `frame <idx>` 命令在它们之间切换。

我们当前的状态如图 `18-3` 所示。根据 `backtrace` 的输出，我们确信函数 `f` 调用了函数 `g`，因此 `f` 的那个实例应该有一个局部变量 `flocal`。我们想知道它的值。

如果我们立即尝试打印它，GDB 会报错说该变量不存在。但是，如果我们首先使用 `frame 1` 命令选择适当的栈帧，我们将能够访问其所有局部变量。

图 `18-4` 描绘了这一变化。

```
(gdb) print farg

No symbol "farg" in current context.
```

![](img/index-421_1.png)

第 18 章 ■ 附录 A. 使用 GDB

`图 18-3. 函数 g 内部`

```
(gdb) frame 1

#1 0x0000000000400561 in f (farg=42) at call_stack.c:10

(gdb) print farg

$3 = 42
```

**问题 425** `info locals` 的作用是什么？

除此之外，gdb 还支持通过常见算术运算求值表达式、调用函数、用 Python 编写自动化脚本等更多功能。

如需进一步阅读，请参考 [[1].](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par2)

![](img/index-422_1.png)

第 18 章 ■ 附录 A. 使用 gdb

`图 18-4. 函数 f 内部`

## 第 19 章

### 附录 B. 使用 Make

本附录将向你介绍编写 Makefile 的最基本概念。更多信息请参考 [[2](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par3)]。

要构建一个程序，你可能需要执行多个操作：使用正确的标志启动编译器（可能针对每个源文件），并使用链接器。有时你还必须运行为生成源代码文件而编写的脚本。有时程序由用不同编程语言编写的多个部分组成！

此外，如果你只修改了程序的一部分，你可能不想重新构建所有内容，而只想重新构建那些依赖于已修改源文件的部分。大型程序可能需要耗费数小时的 CPU（中央处理器）时间才能构建完成！

在本书中，我们将使用 GNU Make。它是一个常用工具，用于控制可执行文件、动态库、资源文件等产物的生成。

#### 19.1 简单的 Makefile

当你编写一个程序时，你应该为其编写一个特殊的 Makefile，以便能够使用 Make 来构建它。这个文本文件以声明式的方式描述源文件以及它们之间的依赖关系。

然后 `make` 会选择正确的文件处理顺序，以便在处理每个文件时，其依赖项已经处理完毕。

要启动构建过程，请在创建了 Makefile 的目录中执行 `make`。这通常是你项目的根目录。

你可以通过提供 `-f` 标志来显式选择另一个 Makefile，例如：`make -f Makefile_other`。

基本的 Makefile 由以下块组成，每个块被称为**规则**：

```
<目标> : <先决条件>
	[制表符] <配方>
```

一条规则描述了如何生成一个特定文件，即规则的 `<目标>`。`<先决条件>` 描述了哪些其他目标应该先生成。

一个配方由一个或多个要由 `make` 执行的操作组成。每个配方行前面都应该有一个 `[制表符]` 字符！

假设我们有一个由两个汇编文件组成的简单程序：`main.asm` 和 `lib.asm`。我们想为每个文件生成目标文件，然后将它们链接成一个可执行程序。

清单 `19-1` 展示了一个简单 Makefile 的示例。

© Igor Zhirkov 2017

I. Zhirkov, *低级编程*, DOI 10.1007/978-1-4842-2403-8_19

第 19 章 ■ 附录 B. 使用 Make

`清单 19-1. Makefile_simple`

```makefile
program: main.o lib.o
	ld -o program main.o lib.o

lib.o: lib.asm
	nasm -f elf64 -o lib.o lib.asm

main.o: main.asm
	nasm -f elf64 -o main.o main.asm

clean:
	rm main.o lib.o program
```

当创建包含这些内容的 Makefile 后，在同一目录下执行 `make` 将启动所描述的第一个目标的配方。如果存在名为 `all` 的目标，则将执行其配方。

否则，输入 `make targetname` 将执行目标 `targetname` 的配方。

目标 `program` 应生成文件 `program`。为此，我们应首先构建文件 `main.o` 和 `lib.o`。如果我们修改了文件 `main.o` 并再次启动 `make`，则只有 `main.o` 会在刷新 `program` 之前被重新构建，而 `lib.o` 不会。同样的机制也强制在 `lib.asm` 被修改时重新构建 `lib.o`。

因此，当没有与目标名称对应的文件，或者该文件应该被修改（因为其某个依赖项已更新）时，就会启动配方。

传统上，每个 Makefile 都有一个名为 `clean` 的目标，用于清除所有生成的文件，只保留源文件。像 `clean` 这样的目标被称为**伪目标**，因为它们不对应于某个特定文件。最好在一个对应于特殊 `.PHONY` 目标的单独配方中列举它们，如下所示：

```makefile
clean:
	rm -f *.o

help:
	echo 'This is the help'

.PHONY: clean help
```

#### 19.2 引入变量

在 Makefile 中重复大量文本并不合适。当存在许多编译方式相似的源文件时，我们厌倦了反复复制相同的编译选项。变量解决了这个问题。

变量的声明方式如下：

```
variable = value
```

它们*并非*与环境变量（如 `PWD`）相同。变量的值通过美元符号和一对圆括号进行替换，如下所示：

```
$(variable)
```

第 19 章 ■ 附录 B. 使用 Make

现在，我们至少会在以下情况中使用变量：

• 抽象化编译器（只要编译器支持相同的标志集，我们就能轻松地在 Clang、GCC、MSVC 或其他编译器之间切换）。

• 抽象化编译标志。

传统上，在 C 语言中，这些变量被命名为：

• `CC` 代表“C 编译器”。

• `CFLAGS` 代表“C 编译器标志”。

• `LD` 代表“链接编辑器”（链接器）。

• `AS` 代表“汇编语言编译器”。

• `ASFLAGS` 代表“汇编语言编译器标志”。

另一个好处是，每当我们需要选择编译标志时，只需在一个地方进行修改。清单 `19-2` 展示了修改后的 Makefile。

`清单 19-2. Makefile_vars`

```makefile
AS = nasm
LD = ld
ASFLAGS = -f elf64

program: main.o lib.o
	$(LD) -o program main.o lib.o

lib.o: lib.asm
	$(AS) $(ASFLAGS) -o lib.o lib.asm

main.o: main.asm
	$(AS) $(ASFLAGS) -o main.o main.asm

clean:
	rm main.o lib.o program

.PHONY: clean
```

变量可以留空，此时它会被展开为空字符串：

```
EMPTYVAR =
```

变量可以包含其他变量的值：

```
INCLUDEDIR = include
CFLAGS = -c -std=c99 -I$(INCLUDEDIR) -ggdb -Wno-attributes
```

第 19 章 ■ 附录 B. 使用 Make

目标名称支持通配符 `%`。一个目标名称中只能有一个这样的通配符。

`%` 匹配到的子字符串称为**词干**。先决条件中出现的`%`会被精确替换为词干。例如，以下规则：

```makefile
%.o : %.c
    echo "Building an object file"
```

指定了如何从名称匹配的`.c`文件构建任何`.o`文件。然而，目前我们还不知道如何使用这些规则，因为一旦我们尝试编写编译文件的命令，就会面临一个问题：我们不知道所涉及文件的确切名称，并且在配方内部无法访问词干。自动变量解决了这个问题。

## 19.3 自动变量

自动变量是`make`的一个特殊功能。它们会为每个执行的规则重新计算，其值取决于目标及其先决条件。它们只能在配方内部使用，不能用于先决条件或目标本身。

假设你想用相同的标志将每个`.c`文件编译成`.o`文件。我们真的需要重复所有规则吗？不，我们可以将通配符与自动变量结合使用。

自动变量有很多，但最常用的是：

*   `$*` 词干。
*   `$@` 规则目标的文件名。
*   `$<` 第一个先决条件的名称。
*   `$^` 所有先决条件的名称，以空格分隔。
*   `$?` 所有比目标更新的先决条件的名称。

清单 19-3 展示了一个示例 Makefile，它使用了本教程中的所有知识。

**清单 19-3.** `makefile_autovars`

```makefile
CC = gcc
CFLAGS = -std=c11 -Wall
LD = gcc

all: main

main: main.o lib.o
    $(LD) $^ -o $@

%.o: %.c %.h
    $(CC) $(CFLAGS) -c $< -o $@

clean:
    rm -f *.o main

.PHONY: clean
```

它假设了以下项目树：

```
.
├── lib.c
├── lib.h
├── main.c
├── main.h
└── Makefile
```

一次干净的`make`将执行以下命令：

```
$ make
gcc -std=c11 -Wall -c main.c -o main.o
gcc -std=c11 -Wall -c lib.c -o lib.o
gcc main.o lib.o -o main
```

更多说明请参考编写良好的 GNU Make 手册[[2]](http://dx.doi.org/10.1007/978-1-4842-2403-8_22#Par3)。

## 第 20 章 附录 C. 系统调用

在本书中，我们多次使用了几个系统调用。我们在本附录中汇总了这些信息。

**注意** 最好先阅读手册页，例如：`man -s 2 write`。

具体的标志和参数值因系统而异，绝不应直接使用。如果你用C语言编写，请使用相关的头文件（在感兴趣的系统调用的手册页中显示）。如果你用汇编语言编写，则必须使用LXR或其他带有内核代码注释的在线系统，或者自行查看这些C头文件，并创建你自己的、对应的`%define`。

提供的值适用于以下系统：

```
$ uname -a
Linux 3.16-2-amd64 #1 SMP Debian 3.16.3-2 (2014-09-20) x86_64 GNU/Linux
```

在汇编中发起系统调用很简单：只需将相关寄存器初始化为正确的参数值（顺序不限），然后执行`syscall`指令即可。如果需要标志，你应该先自行定义它们；我们为你提供了它们的精确值。

请记住，NASM也可以计算常量表达式，例如`O_TRUNC|O_RDWR`。

在C语言中发起系统调用通常就像调用一个函数一样，该函数的声明在某些包含文件中提供。

**注意** 在C语言中，切勿直接使用标志值，例如，用`0x1000`替代`O_APPEND`。请使用头文件中提供的宏定义，因为它们既更具可读性，也更便于移植。由于我们没有相应的汇编头文件，因此必须在汇编文件中手动定义它们。

### 20.1 read

```c
ssize_t read(int fd, void *buf, size_t count);
```

**描述** 从文件描述符中读取。

| 寄存器 | 参数 |
| :--- | :--- |
| `rax` | |
| `rdi` | `int fd` |
| `rsi` | `void* buf` |
| `rdx` | `size_t count` |
| `r10` | |
| `r8` | |
| `r9` | |

#### 20.1.1 参数

1.  `fd`
    我们从中读取数据的文件描述符。`0`代表[`stdin`](http://dx.doi.org/10.1007/978-1-4842-2403-8_2#Sec4)；使用`open`系统调用按名称打开文件。

2.  `buf`
    字节序列中第一个字节的地址。接收到的字节将被放置在此处。

3.  `count`
    我们将尝试读取这么多字节。

**返回值** `rax` = 成功读取的字节数，出错时返回`-1`。

**包含文件** 在C语言中使用：

```c
#include <unistd.h>
```

### 20.2 write

```c
ssize_t write(int fd, const void *buf, size_t count);
```

**描述** 写入到文件描述符。

| 寄存器 | 参数 |
| :--- | :--- |
| `rax` | |
| `rdi` | `int fd` |
| `rsi` | `const void* buf` |
| `rdx` | `size_t count` |
| `r10` | |
| `r8` | |
| `r9` | |

#### 20.2.1 参数

1.  `fd`
    我们向其写入数据的文件描述符。`1`代表[`stdout`](http://dx.doi.org/10.1007/978-1-4842-2403-8_2#Sec4)，`2`代表`stderr`；使用`open`系统调用按名称打开文件。

2.  `buf`
    要写入的字节序列中第一个字节的地址。

3.  `count`
    我们将尝试写入这么多字节。

**返回值** `rax` = 成功写入的字节数，出错时返回`-1`。

**包含文件** 在C语言中使用：

```c
#include <unistd.h>
```

### 20.3 open

```c
int open(const char *pathname, int flags, mode_t mode);
```

**描述** 打开指定名称的文件（以null结尾的字符串）。

| 寄存器 | 参数 |
| :--- | :--- |
| `rax` | |
| `rdi` | `const char* filename` |
| `rsi` | `int flags` |
| `rdx` | `int mode` |
| `r10` | |
| `r8` | |
| `r9` | |

#### 20.3.1 参数

1.  `filename`
    要打开的文件的名称（以null结尾的字符串）。

2.  `flags`
    如下所述。它们可以使用`|`组合，例如`O_CREAT | O_WRONLY | O_TRUNC`。

3.  `mode`
    是一个整数，用于编码用户、组和其他所有人的权限。它们类似于`chmod`命令使用的权限。

**返回值** `rax` = 给定文件的新文件描述符，出错时返回`-1`。

**包含文件** 在C语言中使用：

```c
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
```

#### 20.3.2 标志

*   `O_APPEND = 0x1000`
    每次写入时追加到文件末尾。
*   `O_CREAT = 0x40`
    创建一个新文件。
*   `O_TRUNC = 0x200`
    如果文件已存在且为普通文件，并且访问模式允许写入，则将其截断为长度0。
*   `O_RDWR = 2`
    可读可写。
*   `O_WRONLY = 1`
    只写。
*   `O_RDONLY = 0`
    只读。

### 20.4 close

```c
int close(int fd);
```

**描述** 关闭指定名称的文件（以null结尾的字符串）。

| 寄存器 | 参数 |
| :--- | :--- |
| `rax` | |
| `rdi` | `int fd` |
| `rsi` | |
| `rdx` | |
| `r10` | |
| `r8` | |
| `r9` | |

#### 20.4.1 参数

1.  `fd`
    一个需要关闭的有效文件描述符。

**返回值** `rax` = 成功时返回零，出错时返回`-1`。全局变量`errno`保存错误代码。

**包含头文件** 在C语言中使用：

```c
#include <unistd.h>
```

### 20.5 mmap

```c
void *mmap(void *addr, size_t length,
            int prot, int flags,
            int fd, off_t offset);
```

**描述** 将虚拟地址空间中的页面映射到某个对象。该对象可以是“文件”背后的任何内容（设备、磁盘上的文件等），也可以是物理内存。在后一种情况下，这些页面是匿名的，它们与文件系统中的任何内容都没有对应关系。此类页面用于保存进程的堆和栈。

| 寄存器 | 参数 |
| :--- | :--- |
| `rax` | |
| `rdi` | `void* addr` |
| `rsi` | `size_t len` |
| `rdx` | `int prot` |
| `r10` | `int flags` |
| `r8` | `int fd` |
| `r9` | `off_t off` |

#### 20.5.1 参数

1.  `addr`
    建议的映射地址，由内核调整为页面边界。如果为`NULL`，则由内核选择地址。

# 第 20 章 ■ 附录 C. 系统调用

## 20.5 mmap

`void* mmap(void* addr, size_t len, int prot, int flags, int fd, off_t off);`

### 参数

1.  `addr`
    对新映射区域起始虚拟地址的一个提示。我们会尝试在此地址进行映射，如果无法做到，则让操作系统（OS）来选择地址。如果为 0，则始终由操作系统选择。

2.  `len`
    映射区域的长度，以字节为单位。

3.  `prot`
    保护标志（见下文）。可以使用 `|` 组合它们。

4.  `flags`
    行为标志（见后文）。可以使用 `|` 组合它们。

5.  `fd`
    要映射文件的有效文件描述符，如果使用了 `MAP_ANONYMOUS` 行为标志，则忽略此参数。

6.  `off`
    文件 `fd` 中的起始偏移量。我们会跳过此偏移量之前的所有字节，并从该偏移量开始映射文件。如果使用了 `MAP_ANONYMOUS` 行为标志，则忽略此参数。

**返回值** `rax` = 指向映射区域的指针，出错时返回 -1。

**包含头文件** 在 C 语言中使用：
```c
#include <sys/mman.h>
```

### 20.5.2 保护标志

- `PROT_EXEC` = 0x4
  页面可执行。

- `PROT_READ` = 0x1
  页面可读取。

- `PROT_WRITE` = 0x2
  页面可写入。

- `PROT_NONE` = 0x0
  页面不可访问。

### 20.5.3 行为标志

- `MAP_SHARED` = 0x1
  页面可以在进程之间共享。

- `MAP_PRIVATE` = 0x2
  页面不与其他进程共享。

- `MAP_ANONYMOUS` = 0x20
  页面不对应于文件系统中的任何文件。

- `MAP_FIXED` = 0x10
  不要将 `addr` 解释为提示，而是解释为命令。如果无法从该地址开始映射页面，则失败。

> **注意** 为了能够使用 `MAP_ANONYMOUS` 标志，你可能需要在包含相关头文件之前立即定义 `_DEFAULT_SOURCE` 标志，如下所示：
```c
#define _DEFAULT_SOURCE
#include <sys/mman.h>
```

## 20.6 munmap

`int munmap(void *addr, size_t length);`

**描述** 取消映射给定长度的内存区域。你可以使用 `mmap` 映射一个巨大的区域，然后使用 `munmap` 取消映射其中的一部分。

### 20.6.1 参数

1.  `addr`
    要取消映射区域的起始地址。

2.  `length`
    要取消映射区域的长度。

**返回值** `rax` = 成功时返回零，出错时返回 -1。全局变量 `errno` 保存错误代码。

**包含头文件** 在 C 语言中使用：
```c
#include <sys/mman.h>
```

## 20.7 exit

`void _exit(int status);`

**描述** 退出进程。

### 20.7.1 参数

1.  `status`
    退出代码。它被存储到 `$?` 环境变量中。

**返回值** 无。

**包含头文件** 在 C 语言中使用：
```c
#include <unistd.h>
```

# 第 21 章 ■ 附录 D. 性能测试信息

所有性能测试均在以下系统上进行：

```
> uname -a
Linux perseus 3.16-2-amd64 #1 SMP Debian 3.16.3-2 (2014-09-20) x86_64 GNU/Linux
```

```
> cat /proc/cpuinfo
processor   : 0
vendor_id   : GenuineIntel
cpu family  : 6
model       : 69
model name  : Intel(R) Core(TM) i5-4210U CPU @ 1.70GHz
stepping    : 1
microcode   : 0x1d
cpu MHz     : 2394.458
cache size  : 3072 KB
physical id : 0
siblings    : 1
core id     : 0
cpu cores   : 1
apicid      : 0
initial apicid : 0
fpu         : yes
fpu_exception : yes
cpuid level : 13
wp          : yes
flags       : fpu vme de pse tsc msr pae mce cx8 apic
sep mtrr pge mca cmov pat pse36 clflush dts mmx fxsr sse
sse2 ss syscall nx pdpe1gb rdtscp lm constant_tsc arch_perfmon
pebs bts nopl xtopology tsc_reliable nonstop_tsc aperfmperf
pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 x2apic movbe
popcnt aes xsave avx f16c rdrand hypervisor lahf_lm ida arat
epb pln pts dtherm fsgsbase smep
bogomips   : 4788.91
clflush size : 64
cache_alignment : 64
address sizes : 40 bits physical, 48 bits virtual
power management:

processor   : 1
vendor_id   : GenuineIntel
cpu family  : 6
model       : 69
model name  : Intel(R) Core(TM) i5-4210U CPU @ 1.70GHz
stepping    : 1
microcode   : 0x1d
cpu MHz     : 2394.458
cache size  : 3072 KB
physical id : 2
siblings    : 1
core id     : 0
cpu cores   : 1
apicid      : 2
initial apicid : 2
fpu         : yes
fpu_exception : yes
cpuid level : 13
wp          : yes
flags       : fpu vme de pse tsc msr pae mce cx8 apic
sep mtrr pge mca cmov pat pse36 clflush dts mmx fxsr sse
sse2 ss syscall nx pdpe1gb rdtscp lm constant_tsc arch_perfmon
pebs bts nopl xtopology tsc_reliable nonstop_tsc aperfmperf
pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 x2apic movbe
popcnt aes xsave avx f16c rdrand hypervisor lahf_lm ida arat
epb pln pts dtherm fsgsbase smep
bogomips   : 4788.91
clflush size : 64
cache_alignment : 64
address sizes : 40 bits physical, 48 bits virtual
power management:
```

```
> cat /proc/meminfo
MemTotal:        1017348 kB
MemFree:          516672 kB
MemAvailable:     565600 kB
Buffers:           32756 kB
Cached:           114944 kB
SwapCached:        10044 kB
Active:           376288 kB
Inactive:          49624 kB
Active(anon):     266428 kB
Inactive(anon):    12440 kB
Active(file):     109860 kB
Inactive(file):    37184 kB
Unevictable:           0 kB
Mlocked:               0 kB
SwapTotal:        901116 kB
SwapFree:         868356 kB
Dirty:                44 kB
Writeback:             0 kB
AnonPages:        270964 kB
Mapped:            43852 kB
Shmem:               648 kB
Slab:               45980 kB
SReclaimable:       29016 kB
SUnreclaim:         16964 kB
KernelStack:         4192 kB
```

© Igor Zhirkov 2017

I. Zhirkov, *低级编程*, DOI 10.1007/978-1-4842-2403-8_21

PageTables: 6100 kB
NFS_Unstable: 0 kB
Bounce: 0 kB
WritebackTmp: 0 kB
CommitLimit: 1409788 kB
Committed_AS: 1212356 kB
VmallocTotal: 34359738367 kB
VmallocUsed: 145144 kB
VmallocChunk: 34359590172 kB
HardwareCorrupted: 0 kB
AnonHugePages: 0 kB
HugePages_Total: 0
HugePages_Free: 0
HugePages_Rsvd: 0
HugePages_Surp: 0
Hugepagesize: 2048 kB
DirectMap4k: 49024 kB
DirectMap2M: 999424 kB
DirectMap1G: 0 kB

# 第 22 章

## 参考文献

[1] 《使用 gdb 调试》。可获取于：`http://sourceware.org/gdb/current/onlinedocs/gdb/`。 2017。

[2] 《Gnu make 手册》。可获取于：`http://www.gnu.org/software/make/manual/`。 2016。

[3] 《初始化函数的处理方式》。可获取于：`https://gcc.gnu.org/onlinedocs/gccint/Initialization.html`。 2017。

[4] 《使用 ld，GNU 链接器》。可获取于：`http://www.math.utah.edu/docs/info/ld_3.html`。 1994。

[5] 《什么是 Map-Reduce?》。可获取于：`http://www-01.ibm.com/software/data/infosphere/hadoop/mapreduce/`。 2017。

[6] Jeff Andrews。《分支与循环重组以防止预测错误》。可获取于：`https://software.intel.com/en-us/articles/branch-and-loop-reorganization-to-prevent-mispredicts`。 2011 年 5 月。

[7] C11 语言标准——委员会草案。`http://www.open-std.org/jtc1/sc22/wg14/www/` 标准。 2011 年 4 月。

[8] Luca Cardelli 和 Peter Wegner。论理解类型、数据抽象与多态性。《ACM 计算概览》。 17(4):471–523。 1985 年 12 月。

[9] Ryan A. Chapman。《Linux 3.2.0-33 系统调用表，x86 64 位架构》。`http://www.cs.utexas.edu/~bismith/test/syscalls/syscalls64_orig.html`。

[10] Thomas H. Cormen, Clifford Stein, Ronald L. Rivest, 和 Charles E. Leiserson。《算法导论》。纽约：麦格劳-希尔高等教育出版社，第 2 版，2001 年。

[11] Russ Cox。《正则表达式匹配可以简单且快速。》`https://swtch.com/~rsc/regexp/regexp1.html`。 2007 年 11 月。

[12] Ulrich Drepper。《每个程序员都应该了解的内存知识。》`https://people.freebsd.org/~lstewart/articles/cpumemory.pdf`。 2007 年 11 月。

[13] Ulrich Drepper。《如何编写共享库。》`https://software.intel.com/sites/default/files/m/a/1/e/dsohowto.pdf`。 2011 年 12 月。

[14] Jens Gustedt。《关于 C99 中内联的迷思与现实。》`https://gustedt.wordpress.com/2010/11/29/myth-and-reality-about-inline-in-c99/`。 2010 年。

© Igor Zhirkov 2017

I. Zhirkov, 《底层编程》, DOI 10.1007/978-1-4842-2403-8_22

第 22 章 ■ 参考文献

[15] Intel 公司。Intel® 64 和 IA-32 架构软件开发人员手册。可查阅：`http://www.intel.com/content/dam/www/public/us/en/documents/manuals/64-ia-32-architectures-software-developer-manual-325462.pdf`。 2014 年 9 月。

[16] Intel 公司。《Intel® 64 和 IA-32 架构优化参考手册》。可查阅：`http://www.intel.com/content/www/us/en/architecture-and-technology/64-ia-32-architectures-optimization-manual.html`。

## 参考文献

[technology/64-ia-32-architectures-optimization-manual.html](http://www.intel.com/content/www/us/en/architecture-and-technology/64-ia-32-architectures-optimization-manual.html). 2016 年 6 月.

[17] David Kanter. `Intel 的 Haswell CPU 微架构`. 可查阅： [www.realworldtech.com/haswell-cpu/1](http://www.realworldtech.com/haswell-cpu/1).

[18] Brian W. Kernighan. `C 程序设计语言`. Prentice Hall Professional Technical Reference, 第 2 版, 1988 年.

[19] Petter Larsson 和 Eric Palmer. 使用 Intel 流式 SIMD 扩展和 Intel 高级矢量扩展的图像处理加速技术. 2010 年 1 月.

[20] Doug Lea. `一个内存分配器`. http://g.oswego.edu/dl/html/malloc.html. 2000 年.

[21] Michael E. Lee. `C 语言计算机程序的优化`. 可查阅： [`leto.net/docs/C-optimization.php`](http://leto.net/docs/C-optimization.php).

[22] Lomont, Chris. “快速平方根倒数.” 技术报告 (2003): 32. 2003 年 2 月.

[23] Love, Robert. Linux 内核开发 (Novell 出版社). Novell 出版社, 2005 年.

[24] Michael Matz, Jan Hubicka, Andreas Jaeger, 和 Mark Mitchell. System V 应用程序二进制接口. AMD64 架构处理器补充. 草案版本 0.99.6, 2013 年.

[25] McKenney, Paul E. “内存屏障：面向软件工程师的硬件视角.” Linux 技术中心, IBM Beaverton (2010 年).

[26] Pawell Moll. 调试器是如何（真正）工作的？ 收录于 `嵌入式 Linux 会议` `欧洲`, 2015 年 10 月. [`events.linuxfoundation.org/sites/events/files/slides/slides_16.pdf`](http://events.linuxfoundation.org/sites/events/files/slides/slides_16.pdf).

[27] `Netwide 汇编器：NASM 手册`. 可查阅： [www.nasm.us/doc/](http://www.nasm.us/doc/).

[28] N. N. Nepeyvoda 和 I. N. Skopin. `编程基础`. RHD 莫斯科-伊热夫斯克, 2003 年.

[29] Benjamin C. Pierce. `类型与编程语言`. 剑桥, 马萨诸塞州: MIT 出版社, 第 1 版. 2002 年.

[30] Jeff Preshing. `C++11 中 memory_order_consume 的目的`. [`preshing.com/20140709/the-purpose-of-memory_order_consume-in-cpp11/`](http://preshing.com/20140709/the-purpose-of-memory_order_consume-in-cpp11/). 2014.

[31] Jeff Preshing. `弱内存模型与强内存模型`. [`preshing.com/20120930/weak-vs-strong-memory-models/`](http://preshing.com/20120930/weak-vs-strong-memory-models/). 2012.

[32] Brad Rodriguez. `Moving forth: 编写 Forth 内核系列文章`. [`www.bradrodriguez.com/papers/moving1.html`](http://www.bradrodriguez.com/papers/moving1.html). 《计算机杂志》第 59 期 (1993 年 1 月/2 月)。

第 22 章 ■ 参考文献

[33] Uresh, Vahalia. “UNIX 内核：新前沿.” (2005)。Dorling Kindersley Pvt. Limited. 2008.

[34] Anthony Williams. `C++ 并发编程实战：多线程实践`. Shelter Island, NY: Manning. 2012.

[35] Glynn Winskel. `编程语言的形式语义：导论`. Cambridge, MA: MIT Press. 1993.

## 索引

### A

相对寻址, 23–24

指针, 30

抽象机, 3

字符串长度计算, 32–33

抽象语法树, 230–231

字符串, 29

访问代码

汇编预处理器, 64–73

头文件, 187–188

条件语句, 66–69

寻址, 23–24, 30–31, 36

`%define`, 64–67, 69–70

带比例因子和偏移量的基址变址寻址, 31

带参数的宏, 65–66, 68–69

直接寻址, 31

断言, 251

立即数寻址, 23, 31

间接寻址, 23

地址空间, 48

### B

地址空间布局随机化 (`ASLR`), 285

巴科斯-诺尔范式 (`BNF`), 222

对齐, 235–239

`Binutils`, 77

地址转换过程

位图 (`BMP`) 格式, 256–257

`DEP` 和 `EXB`, 55

`BNF` (巴科斯-诺尔范式), 222

页表项, 55

布尔值, 150

`PML4`, 53

分支预测, 338

段错误, 55

断点, 399

`TLB`, 55

数组, 147, 153–158, 160, 162–169, 179, 209–210

定义, 153

### C

初始化器, 154

内存分配器, 153

`C89`, 130

求和功能

编译, 130

错误, 163

控制流

`const` 限定符, 166

斐波那契数列, 138

汇编代码

`for` 循环, 135–136

字典实现, 87–89

`switch` 语句, 137–138

动态库, 307–308

`while` 循环, 135

悬垂 else, 134

数据类型, 132–133

常量预计算, 30

达夫设备, 137

字节序, 28–29

表达式, 139, 141–142

函数调用, 25–28

函数, 142–144

指令

主函数, 156–157

`mov`, 20–21

预处理器, 144–145

`syscall`, 20–21

块, 143–144

标签, 19

`#define`, 144–145

输出寄存器

`#endif`, 144

局部标签, 23

`#ifndef`, 144

`rax` 值, 22–23

`#include`, 144–145

© Igor Zhirkov 2017

I. Zhirkov, `底层编程`, DOI 10.1007/978-1-4842-2403-8

■ 索引

### C (续)

程序结构, 130–132

语句, 139–142

数据执行保护 (`DEP`), 288

块, 131, 140

数据模型, 213–214

数据流, 215–217

数据结构填充, 235–238, 244

数据类型

### D

静态弱类型, 173

强类型, 172

弱类型, 172

缓存, 47

二分查找，预取, 342–345

缓存行, 341

缓存未命中, 341

# 索引

- LL-缓存, 341
- 死锁, 377–378
- 矩阵初始化, 346–348
- 调试, 399
- 内存, 341
- 声明
- 内存旁路, 345
- 前向声明, 182
- 预取, 341
- 函数, 182–183
- 用例, 340
- 不完整类型, 183
- 调用约定, 266–268
- 结构体, 183
- 可变参数个数
- 描述符特权级, 41, 42
- 省略号, 271
- 指令, 19
- 分布式因式分解, 370, 372–374
- 调用函数, 303–305
- 乔姆斯基谱系, 229–230
- CISC, 45
- 动态数组
- C11 内存模型
- `scanf`函数, 195
- 原子操作, 391
- 动态库, 293–294
- Intel 64, 390
- 调用函数, 303–305
- 内存序, 392
- .dynstr, 83
- 操作, 392–393
- .dynsym, 83
- 代码模型
- .hash, 83
- 优化, 313–315
- 内核, 316
- 动态链接器, 305–306
- 大型
- 动态内存分配, 195
- 位置无关代码 (`PIC`), 320–322
- 无 `PIC`, 318
- **E**
- 中型, 319
- `PIC`, 322–323
- ELF (可执行与可链接格式), 74–76, 291
- 无 `PIC`, 318–319
- 文件类型, 74, 76, 89
- 小型
- 头部, 75
- `PIC`, 319
- .dynstr, 83
- 无 `PIC`，317
- .dynsym, 83–84
- 代码复用性，255
- .hash, 83–84
- 编码风格
- 执行视图，76
- 特性，241–242
- 链接视图，75–76
- 文件结构，243
- 程序头表，76
- 函数，246
- 节控制，76
- 整数类型，241
- 节，76
- 命名，242
- .bss, 76
- 类型，243–244
- .data, 76, 293, 295, 307, 313
- 变量，244–245
- .debug, 76
- 编译过程
- .dynstr, 83
- 预处理器（*参见* 预处理器）
- .dynsym, 83
- 翻译，74
- 执行视图，76
- 编译器，64
- .fini, 311
- 条件变量，379, 381
- .hash, 83
- `const`类型，158–160
- .init, 311–312
- 上下文无关文法，229
- .line, 75–76, 317, 403
- 上下文相关文法，229
- 链接视图，75–76
- ■ 索引
- .rel.data, 76
- `PC`，112, 114–115, 117
- .rel.text, 76
- `PC`寄存器，112
- .rodata, 76, 83–84, 207, 211–212, 296
- 伪代码，120
- .strtab, 76, 84
- 二次方程处理，111
- .symtab, 76, 84–85
- 静态字典，118–121
- .text, 76–79, 82, 84–86
- 单词列表，120–121
- 节表，75
- 单词实现，112
- 段，76, 86
- `W`寄存器，112
- 结构，75–76
- 前向声明，182
- 封装，248–251
- 函数，142–144, 246
- 枚举，171
- 函数式类型，160–161
- 错误处理，252–254, 256
- 函数调用序列
- 被调用者保存寄存器，26
- 调用者保存寄存器，26
- 调用约定，266–268
- 红区，271
- 返回地址，25
- 返回值，26
- 斐波那契数列，138
- 系统调用，27
- 文件，18
- 可变参数计数，271–273
- 文件描述符，215
- vprintf，273
- 文件与文档，246–247
- 文件结构，243
- 有限状态机，136–137
- 位奇偶校验，103
- **F**
- 定义，101
- 局限性，105
- `gdb`
- 自动补全，400
- 断点，405
- 调用栈，404–406
- 命令，401
- 形式文法，221–231
- `FMT`，402
- 算术，224, 227–228
- `-ggdb`，403
- 带优先级的算术，227–228
- Intel 语法，400
- 乔姆斯基谱系，229–230
- `rax`寄存器，399–400
- 命令式语言，229
- 栈，404
- 自然数，223
- 全局描述符表（`GDT`），41, 44, 94, 98
- 非终结符，222–227
- 全局偏移表，291, 294, 295
- 递归下降，224–227
- 良好代码实践，241–262
- 符号，222
- 终结符，222
- **G**
- Forth 虚拟机
- 架构，109–111
- 头文件，187–188
- 引导程序，123–124
- 堆，49
- 编译，121–122
- 高阶函数，217–219
- 编译器，117
- 条件，117
- **I, J**
- 字典，112
- 执行令牌，113–114
- 图像旋转
- 立即数标志，117
- 架构，109
- 立即数单词，117
- 位图（BMP）格式，256–257
- 间接线程代码，112–113, 115
- 不可变性，251
- 内部解释器，114, 123
- 隐式转换，150–151
- 原生单词，110, 112–114
- 包含守卫，192–193
- 外部解释器，123
- 不完整类型，183, 249
- ■ 索引
- 间接线程代码，112, 113, 115
- 分段，44
- 内联，280–281
- `longjmp`，276–277, 280。*另请参阅* `setjmp`
- 左值，140
- `tr`寄存器，92–93
- 表达式，140, 146
- 指令缓存，47
- 语句，140, 146
- 指令解码器，46
- 整数提升，150
- **M**
- Intel 64
- 架构，6
- 机器字，20
- 错误，387
- 宏展开，64
- 约束，385
- 宏实例，64
- `main`函数，387
- 宏，64–65
- 重排序，385–386
- 主函数，156–157
- 中断
- `Makefile`，246, 261, 409–410
- #BP，96
- 自动变量，412–413
- 描述符，94
- `malloc`实现，328
- 错误码，96
- Map-reduce 技术，348
- #GP，96
- 内存分配，254
- `IDTR`寄存器，94, 96
- 自动，207
- 中断描述符，94, 96
- 动态，207
- 中断描述符表（`IDT`），94
- 静态，207
- 中断处理程序，94
- 内存分配器，259–261
- 中断栈表，93
- 内存屏障，363–364
- `iretq`指令，97
- 内存泄漏，208
- #PF，96
- 内存管理单元（`MMU`），49
- 中间表示（IR），74
- 内存映射，50
- 空终止字符串，59
- **K**
- 内存模型
- 动态分配，207
- 内核代码模型，316
- 内存泄漏，208
- `void*`指针，208
- **L**
- 内存区域，206–207
- 计算模型，101–126
- 惰性内存分配，274
- 模型特定寄存器（`MSR`），97
- `LD_PRELOAD`，192, 301, 302
- 模块，74，76
- 传统处理器模式
- 长模式，44
- 执行顺序，358–359
- 保护模式，40–43
- 内存屏障，363–364
- 实模式，39–40
- POSIX 线程（*参见* `Pthreads`）
- 词法分析，231
- 进程，357
- 库，188–190
- 重排序，360–362
- 链接，199
- 强内存模型与弱内存模型，359–360
- 链表，87，183，197
- 线程，357
- 链接对象，310–313
- 用例，365
- 链接器，64
- `volatile`，362–363
- 符号，188
- 互斥量，374–376
- 链接，74–77
- 对齐，78，86
- **N**
- 活锁，378–379
- 命名空间，168
- 库（*参见* 动态库）
- 命名约定，242
- 加载器，64，85–87
- 自然数，223
- 引用局部性，8
- 非确定性有限自动机
- 无锁编程，388–390
- 逻辑地址，49
- (NFA)，107
- 长模式，44
- 数值类型，147–149
- ■ 索引
- **O**
- 替换
- 带参数，65
- 目标文件，74–82，88
- 条件，66
- 运算符 `sizeof`，157–158
- 宏，64–65
- 优化，313–315
- 符号，64
- 分支预测，338
- 质数，71–72，138，167
- 编译器标志，329
- 质数检查器，167
- 常量传播，334–335
- 过程，142–143
- 编程语言，221
- 分组读写，340
- 保护模式，42–43
- 底层，329
- 远跳转，42
- 性能测试，327
- `GDT`/`LDT`，41
- 性能分析器，328–329
- `RPL`，41
- 返回值，336–338
- 段描述符，42
- 栈帧指针省略，329–330
- 段选择子，41
- 子表达式消除，333–334
- 保护环，14，39，41，43，44，46，92，93
- 尾递归，330–333
- #BP，96
- #GP，96
- **P, Q**
- #PF，96
- #UD，96
- 解析器组合子，227
- `Pthreads`
- 解析复杂声明，211

# R
## 条件变量
379，381

## 物理地址
48，52，53，55

## 死锁
377–378

## 指针算术
202–203

## 分布式因式分解
370–374

## 指针
151–152

## 可连接线程
370

## 数组
210

## 活锁
378–379

## 函数
205

## 多线程
用例，365

## `NULL`
203–204

## 互斥量
374–376

## `ptrdiff_t`
204–205

## 信号量
382，384

## `void*`
203

## 设置属性函数
368–369

## 多态
### 自旋锁
381–382

### 强制转换
179

### 同步
369

### 定义
174

### 线程
创建，366–368

### 包含多态
177–178

### `ptrdiff_t`
204

### 重载
178–179

### 参数多态
175–177

### 位置无关代码（PIC）
82，293

# S
## `R`
语用学，235–238

## 实模式
39–40

## 对齐
235

## 段
39

## 数据结构填充
235–238

## 段寄存器
39，40

## 预加载
301–302

## 精简指令集计算机（RISC）
45–46

## 预处理器
64，144–145

## 寄存器
### 条件
优点，8

### 参数类型
68–69

### 被调用者保存
26，33，266，321

### 定义时
67

### CISC 和 RISC
45

### 文本标识
67–68

### 指令解码器
46

### %define
64

### 引用局部性
8

### #define 指令
190

### rax 分解
12，416

### 求值顺序
69–70

### rflags
12

### #ifdef
191

### rip
12

### 包含守卫
192–193

### rsi 和 rdi 分解
13

### 宏内的标签
72–73

### rsp 和 rbp 分解
13

### 陷阱
194

### 段
13

### #pragma once
192

### 正则表达式
222，229，231

### 重复
70–71

## 可重定位目标文件
74，76–80

■ 索引

## 重定位
74–76，82–83，291–293，304

## 字符串驻留
213

## 重定位表
75–76，79，81，86

## 字符串长度操作
32–33

## 可重入
245

## 字符串字面量
211–213

## restrict
281–282

## 字符串
29，160

## 右值
140。*另请参阅* 左值

### 以空字符结尾
30，32，35

## 结构体
167–169

# T
## `S`
符号解析，75

## 符号表
76–80，85

## `scanf`
195–197

## 语法
221–231

## 标量积
166

### 抽象语法
230，231

## 安全性
### 地址空间
288

### sysret
97–99

### DEP
288

### 系统调用
18，97–99

### 格式化输出函数
285–287

#### `close`
417–418

### return-to-libc
285

#### `exit`
420

#### `mmap`
56，57

### 栈缓冲区溢出
284

### 模型特定寄存器
97

### 安全 Cookie
287–288

#### `munmap`
419

### 段选择子
41

## 语义
231–234

### 实现定义行为
234

#### `open`
56，59

#### `read`
415

#### `write`
18，20

### 序列点
234

### 未定义行为
232–233

### 未指定行为
233

# U
## 信号量
382，384

## 任务状态段（TSS）
91–93

## `setjmp`
276–280。*另请参阅* `longjmp`

## 时间局部性
8

## `longjmp`
276

## 令牌
231

## `volatile`
277–279

## 翻译
74

## 影子寄存器
43，92，98

## 转换后备缓冲器
210

## 共享目标文件
75，81

## 类型别名
155–156

## 查找作用域
292

## 类型转换
149–150

## Shellcode
285

## `typedef`
211

## SIMD 指令类
348

## 类型系统
### 布尔值
150

## 信号
49

### SIGSEGV
49

### 隐式转换
150–151

## `sizeof`
150–151，157，169，179

## 数值类型
147–149

## 源文件结构
246

## 指针
151–152

## 空间局部性
8

## 类型转换
149–150

## 加速比
374

## 类型化
172

## 动态类型化
173

## SSE 和 AVX 扩展
349

## 显式类型化
172

### addps 和 movdqa
350

## 隐式类型化
172

### ALU
351

## 静态类型化
172

### AVX
351

## 弱类型化
173

### movdqa 和 mulps
350

### 打包
350

## 棕褐色滤镜
351–354

# V, W
## `U`
标准库，188–190

## 未定义行为
101

## 语句
140–141

## 联合体
169–171

## 静态
189，194，199

## static 关键字
198–199

## 静态库
81，82

## stderr
18

## 验证
106

## stdin
18

## 虚拟地址
49

## stdout
18

### 规范地址
53

## 严格别名规则
283

## 虚拟内存
■ 索引

### 地址空间
48

### 易失性内存分配
274

### 地址转换过程
55

### 易失性变量
#### PML4
53

##### 分配
50

##### GCC
275

##### 指针
274

##### 总线错误
53

##### 冯·诺依曼架构
###### 优点
4

##### 缓存
47

##### 汇编语言
4

##### 效率
52

##### 禁止地址访问
50–51

##### 扩展
7

##### 内存映射
50

##### 硬件栈
6–7

##### 页
49

##### 中断
6–7

##### 匿名页
49，50，56

##### 内存
4–5

##### 保护环
6–7

##### 页框
53

##### 寄存器
6–7

##### 大小
56

##### 虚拟内存
6，7

##### 区域
50

##### 替换策略
50

# X, Y, Z
## 交换文件
49

## 虚拟地址结构
53

## XMM 寄存器
265

## 工作集
47