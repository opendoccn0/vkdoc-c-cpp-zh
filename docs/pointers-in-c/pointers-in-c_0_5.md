# 第 6 章 指向结构体的指针

结构体是一个变量内包含多个变量的集合。结构体可以被视为一个聚合了不同类型或相同类型变量的变量。结构体和指针之间的关联非常紧密。结构体提供了一种非常直观的方式来建模用户定义的实体（如记录、数据包格式、图像头等）。本章将深入解释结构体的基础知识及其与指针的配合使用；同时也会说明如何利用结构体来实现诸如树、链表等数据结构。

定义结构体

在 C 语言中，用于定义结构体的关键字是 `struct`。结构体可以包含 C 语言允许的任何类型的变量。它们内部也可以包含另一个结构体变量。以下是定义结构体的一种典型方式：

```
struct variable_name
{
        variable_type1 variable_name1;
        variable_type2 variable_name2;
        variable_type3 variable_name3;
        .
        .
        //list could grow
}
```

示例：

```
struct header
{
        int  header_version;
        char tagid;
        char signature[4];
        int data_offset;
}
```

声明结构体变量

结构体变量的声明方式与 C 语言中其他变量的声明类似，但通常是一个两步过程。

1.  定义结构体。
2.  声明相应结构体类型的变量。

//下面定义一个结构体

```
struct date
{
        int day;
        int month;
        int year;
};
struct date currentdate; // 声明变量 "currentdate"，其类型为 struct date
```

访问结构体成员

结构体变量的成员字段通过点（.）运算符进行访问。访问它们的语法如下：

```
<variable_name> . <memberfieldname>
```

下面的源代码举例说明了如何使用点运算符访问结构体成员字段。

***源代码。*** Struct1.c



```
int main(int argc, char* argv[])
{
        struct date
        {
                int day;
                int month;
                int year;
        };
        struct date current;
        current.day = 1;
        current.month = 11;
        current.year = 2012;
        return 0;
}
```

初始化结构体变量

初始化结构体变量有两种方法。

方法一

声明结构体变量后，逐个初始化每个成员。使用点运算符访问成员变量。请参考上面 struct1.c 中的代码，了解变量 *struct data current* 在声明后是如何被初始化的。

方法二

结构体变量可以使用集合表示法进行初始化。在集合表示法中，值按顺序写入，并用逗号分隔开闭花括号。成员字段将按照指定的顺序用这些值进行初始化。下面的代码演示了这种初始化结构体成员字段的方法。

***源代码。*** Struct2.c

```
int main(int argc, char* argv[])
{
        struct date
        {
                int day;
                int month;
                int year;
        };
        struct date current = { 1, 11,  2012 };
        return 0;
}
```

结构体嵌套

上面的代码展示了结构体如何聚合其他数据类型。也可以在一个结构体内嵌入结构体变量。这种嵌套可以有很多层，如下面的定义所示。

```
struct header
{
        int version;
        int signature;
        struct tagname
        {
                int id;
                int offset;
        }tagid;
};
```

嵌套的结构体变量的访问方式与结构体中的其他变量相同（即使用变量名）。

***源代码。*** Struct3.c

```
int main(int argc, char * argv[])
{
        struct header
        {
                int version;
                int signature;
                //下面是结构体变量定义和声明
                struct tagname
                {
                        int id;
                        int offset;
                } tagid;
        };
        struct header hdrinfo;
        hdrinfo.version = 0;
        hdrinfo.signature = 5;
        hdrinfo.tagid.id = 1;      //通过变量名访问嵌入的变量
        hdrinfo.tagid.offset = 10; //通过变量名访问嵌入的变量
        return 0;
}
```

内存中的结构体

结构体数据类型变量在加载到内存时与数组非常相似。所有成员字段占用连续的内存位置。

![9781430259114_unFig06-01.jpg](img/9781430259114_unFig06-01.jpg)

结构体变量的大小等于其包含的所有变量大小的总和。假设一个 *char* 占用一个字节，一个整数占用四个字节，让我们分析一下结构体变量的大小。

***源代码。*** Struct4.c

```
int main(int argc, char * argv[])
{
        struct data
        {
                int i;
                int j;
                int k;
        };
        struct data v1;
        printf("Size of structure data = %d\n", sizeof(struct data));
        return 0;
}
```

输出：

```
Size of structure data = 12
```

你可以在上面的代码片段中看到，*struct data* 的输出大小是 12 字节，因为它包含了三个整型变量（*i*、*j*、*k*）。

结构体填充

结构体填充是编译器为使数据在内存偏移量上对齐而采取的步骤。首先，我们将了解对齐，然后我们将看到如何通过结构体填充来实现这一点。

数据对齐

当 CPU 读取或写入内存时，它是以小块（称为字大小或 4 字节）为单位进行的。这种安排提高了系统的性能。实际上，它将数据放置在偏移量/地址为字大小倍数的位置。想象一个以字大小为单位进行读写的处理器。

在图 6-1 中，我们假设处理器的工作是从内存中读取四个字并将它们放入寄存器。这是理想情况，因为偏移量是字大小（0、1、2）的倍数。处理器获取一个字需要一个周期。

![9781430259114_Fig06-01.jpg](img/9781430259114_Fig06-01.jpg)

图 6-1. 从 RAM/缓存读取数据

想象一种情况，数据没有存储在字大小倍数的偏移量上。在图 6-2 中，我们可以看到一种情况，即大小为字的数据存储在位置 2^(nd) – 3^(rd) – 4^(th) – 5^(th)。这里，我们假设 0^(th) 和 1^(st) 位置是空的或者已经存储了一些数据。

![9781430259114_Fig06-02.jpg](img/9781430259114_Fig06-02.jpg)

图 6-2. 对齐过程

首先，处理器将从 0^(th) 位置加载一个字，并向左移动两个字节以获取最高有效的两个字节。然后它从 1^(st) 位置获取另一个字，并向右移动两个字节以获取最低有效的两个字节。完成此操作后，它将合并两个结果以获得最终的字。

最终，当所需数据未对齐时，处理器需要两个周期来获取一个字。额外的周期会对代码的性能产生巨大影响。在某些情况下，某些处理器会产生对齐异常，这往往会进一步减慢获取过程。

实际上，不同的数据类型需要根据其大小进行自然对齐。一个字节对齐用于 *char*（在汇编语言中也是 char），两个字节对齐用于 *short int*（在汇编语言中为 word），四个字节对齐用于 *int*（在汇编语言中为 dword），八个字节对齐用于 *double*（在汇编语言中为 qword），依此类推。

结构体填充

如上所述，为了性能，编译器尝试通过一种称为结构体填充的方法来解决结构体中的数据对齐问题。

假设我们有线性内存，每个插槽能够容纳字大小的数据。让我们回顾一下不同结构体在加载到这个线性内存时的内存映射。

情况 1

![9781430259114_unFig06-02.jpg](img/9781430259114_unFig06-02.jpg)

在上述情况下，你可以看到每个成员变量（*int i*、*int c*、*int j*）都完美地适合内存的每个插槽，因为数据类型的大小相同（一个字）。这种情况在数据对齐方面完全没问题，因为所有数据成员都放置在字大小倍数的偏移量上。

情况 2

![9781430259114_unFig06-03.jpg](img/9781430259114_unFig06-03.jpg)

上面的结构体 *struct data* 有三个成员（*int i*、*char c* 和 *int j*）。当结构体加载到内存中时，*int i* 从第 0 字节的偏移量开始，*char c* 从第 5 字节的偏移量开始，*int j* 从第 6 字节的偏移量开始。通过上面的安排，你可以看到当进程试图访问变量 *j* 时，它将需要两个周期才能完成，因为 *int j* 没有对齐到字大小倍数的偏移量。

为了解决这个问题，编译器在需要时会添加所需数量的字节来对齐数据结构的成员。如前所述，这种添加字节以对齐成员字段的操作称为结构体填充。

结构体填充可以通过 *sizeof()* 函数来验证。在上面的结构体 *struct data* 中，我们期望这个结构体变量的大小是其包含的所有数据成员的总和。

```
SIZEOF int j + SIZEOF char c + SIZEOF int j = 4 字节 + 1 字节 + 4 字节 = 9 字节
```

然而，下面的程序显示该变量的大小是 12 字节。此外，每个数据成员的地址显示在数据成员 *char c* 之后填充了额外的字节。

***源代码***。 Struct 5.c



```
#include <stdio.h>
int main(int argc, char* argv[])
{
        struct data
        {
                int i;
                char c;
                int j;
        };
        struct data v1;
        struct data *dsptr;
        printf("Size of structure data = %d\n", sizeof(struct data));
        dsptr = (struct data*)malloc(sizeof(struct data));
        printf("Address of member int i = %u\n",&(dsptr->i));
        printf("Address of member char c = %u\n",&(dsptr->c));
        printf("Address of member int j = %u\n",&(dsptr->j));
        return 0;
}
```

输出：

```
Size of structure data = 12
Address of member int i = 1263240
Address of member char c = 1263244
Address of member int j = 1263248
```

你可以清晰地看到，成员 *int j* 的起始偏移量位于成员 *char c* 偏移量之后的四个字节处。

![9781430259114_unFig06-04.jpg](img/9781430259114_unFig06-04.jpg)

***源代码。*** Struct 6.c

```
#include <malloc.h>
int main(int argc, char* argv[])
{
        struct data
        {
                int i;
                char c1;
                int j;
                char c2;
                int k;
        };
        struct data v1;
        struct data *dsptr;
        printf("Size of structure data = %d\n", sizeof(struct data));
        dsptr = (struct data*)malloc(sizeof(struct data));
        printf("Address of member int i = %u\n", &(dsptr->i));
        printf("Address of member char c1 = %u\n", &(dsptr->c1));
        printf("Address of member int j = %u\n", &(dsptr->j));
        printf("Address of member char c2 = %u\n", &(dsptr->c2));
        printf("Address of member int k = %u\n", &(dsptr->k));
        return 0;
}
```

输出：

```
Size of structure data = 20
Address of member int i = 2377352
Address of member char c1 = 2377356
Address of member int j = 2377360
Address of member char c2 = 2377364
Address of member int k = 2377368
```

在上面的程序中，存在两个空洞（一个在变量 *char c1* 之后，另一个在变量 *char c2* 之后）。你可以清晰地看到，编译器已经为这两个变量进行了结构体填充。

在 Mac 电脑上，Xcode 返回以下地址：

```
Size of structure data = 20
Address of member int i = 1063424
Address of member char c1 = 1063428
Address of member int j = 1063432
Address of member char c2 = 1063436
Address of member int k = 1063440
```

当结构体填充没有帮助时

数据结构在图像、数据包等场景中非常常用。基本上，文件或数据包被读入缓冲区，为了访问头部信息或字段，它们会被类型转换为合适的结构体。

让我们根据表 6-1 中的信息，编写一个基于假设的 GIF 图像的结构体。

表 6-1。GIF 头部格式

| 偏移量 | 大小 | 描述 |
| --- | --- | --- |
| **   0** | 3 字节 | 签名 |
| **   3** | 3 字节 | 版本 |
| **   6** | 4 字节 | 宽度 |
| **10** | 4 字节 | 高度 |
| **14** | 1 字节 | 颜色映射 |
| **15** | 1 字节 | 背景色 |
| **16** | 1 字节 | 比例 |

```
struct gif_hdr
{
        char signature[3];
        char version[3];
        int width;
        int height;
        char colormap;
        char bgcolor;
        char ratio;
};
```

`0  1  2  3  4  5  6          10       14     15     16`

![9781430259114_unFig06-05.jpg](img/9781430259114_unFig06-05.jpg)

假设我们有一个 jpeg 文件，其文件开头是 jpeg 头部，后面跟着图像数据。通常，我们将文件读入缓冲区，并用合适的结构体对其进行类型转换以解码头部。

请注意，jpeg 头部的大小是 3+3+4+4+1+1+1 = 17 字节

*   第 1 个成员位于第 0 个位置
*   第 2 个成员位于第 3 个位置
*   第 3 个成员位于第 6 个位置
*   第 4 个成员位于第 10 个位置
*   第 5 个成员位于第 14 个位置
*   第 6 个成员位于第 15 个位置
*   第 7 个成员位于第 16 个位置

下面的源代码说明了数据对齐的概念。借助偏移量，你可以理解数据是如何在内存中放置的。

***源代码。*** Struct 7.c

```
int main(int argc, char* argv[])
{
        struct gif_hdr
        {
                char signature[3];
                char version[3];
                int width;
                int height;
                char colormap;
                char bgcolor;
                char ratio;
        };
        struct gif_hdr v1;
        struct gif_hdr *dsptr;
        printf("Size of structure data = %d\n", sizeof(struct gif_hdr));
        dsptr = (struct gif_hdr*)malloc(sizeof(struct gif_hdr));
        printf("Offset of signature = %d\n", &(dsptr->signature[0]) - &(dsptr->signature[0]) );
        printf("Offset of version = %d\n", &(dsptr->version[0]) - &(dsptr->signature[0]) );
        printf("Offset of width = %d\n", (char*)&(dsptr->width) - &(dsptr->signature[0]));
        printf("Offset of height = %d\n", (char*)&(dsptr->height) - &(dsptr->signature[0]));
        printf("Offset of colormap = %d\n", &(dsptr->colormap) - &(dsptr->signature[0]));
        printf("Offset of bgcolor = %d\n",&(dsptr->bgcolor) - &(dsptr->signature[0]));
        printf("Offset of ratio = %d\n", &(dsptr->ratio) - &(dsptr->signature[0]));
        return 0;
}
```

输出：

```
Size of structure data = 20
Offset of signature = 0
Offset of version = 3
Offset of width = 8
Offset of height = 12
Offset of colormap = 16
Offset of bgcolor = 17
Offset of ratio = 18
```

在之前考虑头部格式后，我们计算出 gif 头部的大小为 17 字节。但是，程序显示该结构体的大小为 20 字节。这隐含着编译器在必要的位置进行了结构体填充。

根据分析，头部字段所需的偏移量应位于以下位置：

```
0 3 6 10 14 15 16
```

然而，根据程序的输出，结构体成员的偏移量位于以下位置：

```
0 3 8 12 16 17 18
```

如果我们在一个解码程序中打开一个 GIF 文件，并将我们的结构体 *struct gif_hdr* 进行类型转换，然后尝试访问成员字段，我们将会在错误的偏移量处访问值，因为由于填充的字节/位，它们已经错位了。

因此，当你处理图像头部、二进制头部和网络数据包，并尝试访问 TCP/IP 头部时，必须避免结构体填充。

结构体打包

为了避免结构体填充，你可以使用 `#pragma` 指令，或者在 GNU C 编译器的情况下使用“packed”指令。

PRAGMA 指令可以如下使用：

```
#pragma pack ( 1 ) // 1 – 字节对齐
struct data
{
        int I ;
        char c;
        int j;
};
```

packed 指令可以通过两种方式使用。

1.  直接针对结构体的成员。

```
    struct data
    {
            int i __attribute__((__packed__));
            char c __attribute__((__packed__));
            int k __attribute__((__packed__));
    };
    ```

2.  针对整个结构体。

```
    struct data
    {
            int i ;
            char c ;
            int k;
    } __attribute__((__packed__));
    ```

使用前面 gif 头部的例子，让我们修改结构体，看看打包的结构体如何帮助访问正确的偏移量。

***源代码。*** Struct 8.c



```c
int main(int argc, char* argv[])
{
        struct gif_hdr
        {
                char signature[3];
                char version[3];
                int width;
                int height;
                char colormap;
                char bgcolor;
                char ratio;
        };
        struct gif_hdr v1;
        struct gif_hdr *dsptr;
        printf("Size of structure data = %d\n", sizeof(struct gif_hdr));
        dsptr = (struct gif_hdr*)malloc(sizeof(struct gif_hdr));
        printf("Offset of signature = %d\n", &(dsptr->signature[0]) - &(dsptr->signature[0]) );
        printf("Offset of version = %d\n", &(dsptr->version[0]) - &(dsptr->signature[0]) );
        printf("Offset of width = %d\n", (char*)&(dsptr->width) - &(dsptr->signature[0]));
        printf("Offset of height = %d\n", (char*)&(dsptr->height) - &(dsptr->signature[0]));
        printf("Offset of colormap = %d\n", &(dsptr->colormap) - &(dsptr->signature[0]));
        printf("Offset of bgcolor = %d\n",&(dsptr->bgcolor) - &(dsptr->signature[0]));
        printf("Offset of ratio = %d\n", &(dsptr->ratio) - &(dsptr->signature[0]));
        return 0;
}
```

输出：

```
Size of structure data = 20
Offset of signature = 0
Offset of version = 3
Offset of width = 6
Offset of height = 10
Offset of colormap = 14
Offset of bgcolor = 15
Offset of ratio = 16
```

观察上述输出，我们可以看到，我们得到了符合 GIF 头部规定的成员字段偏移量。

结构体赋值与拷贝

将一个结构体变量赋值给另一个变量，其工作方式与普通赋值相同。成员变量的相应值会从一个结构体复制到另一个结构体。

***源代码。*** Struct 9.c

```c
#include <malloc.h>
int main(int argc, char* argv[])
{
        struct data
        {
                int i;
                char c;
                int j;
                int arr[2];
        };
        struct datawptr
        {
                int i;
                char *c;
        };
        struct datawptr dptr1;
        struct datawptr dptr2;
        struct data svar1;  // 一个 struct data 类型的普通变量
        struct data svar2;  // 一个 struct data 类型的普通变量
        svar1.c = 'a';
        svar1.i = 1;
        svar1.j = 2;
        svar1.arr[0] = 10;
        svar1.arr[1] = 20;
        svar2 = svar1;
        printf("Value of second variable \n");
        printf("Member c = %c\n", svar2.c);
        printf("Member i = %d\n", svar2.i);
        printf("Member j = %d\n", svar2.j);
        printf("Member arr0th = %d\n", svar2.arr[0]);
        printf("Member arr1st = %d\n", svar2.arr[1]);
        dptr1.i = 10;
        dptr1.c = (char*)malloc(sizeof(char));
        *(dptr1.c) = 'c';
        dptr2.c = (char*)malloc(sizeof(char));
        dptr2 = dptr1;
        printf("int member = %d\n", dptr2.i);
        printf("char ptr member = %c\n", *(dptr2.c));
        return 0;
}
```

输出：

```
Value of second variable
Member c = a
Member i = 1
Member j = 2
Member arr0th = 10
Member arr1st = 20
int member of dptr2 = 10
char ptr member of dptr2 = c
```

所有成员字段都会被复制到被赋值结构体变量的相应成员中。

库函数 `memcpy()` 也会产生与赋值运算符相同的效果。但是，使用上述方法时，如果数据结构包含指针类型的成员，则需要格外小心，因为赋值运算符只是简单地复制值；它也会复制指针变量的值，而该值不过是指向的某个变量的地址。之后，当被赋值的变量试图更改该地址的值时，它最终会更改源变量地址中的值。

***源代码***。 Struct 10.c

```c
int main(int argc, char* argv[])
{
        struct datawptr
        {
                int i;
                char *c;
        };
        struct datawptr dptr1;
        struct datawptr dptr2;
        dptr1.i = 10;
        dptr1.c = (char*)malloc(sizeof(char));
        *(dptr1.c) = 'c';
        dptr2.c = (char*)malloc(sizeof(char));
        memcpy(&dptr2, &dptr1, sizeof(struct datawptr));
        printf("Int member value of 2nd variable = %d\n", dptr2.i);
        printf("Char ptr member value of 2nd variable = %c\n", *(dptr2.c));
        printf("value of char ptr in 1st variable = %p\n", dptr1.c);
        printf("value of char ptr in 2nd variable = %p\n", dptr2.c);
        printf("Changing value of 2nd member in 2nd variable (dptr2)\n");
        *(dptr2.c) = 'a';
printf("value of char ptr of 2nd variable = %c and 1st variable = %c\n", *(dptr2.c),      *(dptr1.c));
        return 0;
}
```

输出：

```
Int member value of 2nd variable = 10
Char ptr member value of 2nd variable = c
value of char ptr in 1st variable = 000C6A18
value of char ptr in 2nd variable = 000C6A18
Changing value of 2nd member in 2nd variable (dptr2)
value of char ptr of 2nd variable = a and 1st variable = a
```

此外，在上述情况下，如果我们尝试分别为这两个变量释放内存，将会产生段错误（segmentation fault），因为第一次通过第一个变量调用 `free` 会释放一次内存，而第二次通过第二个变量调用 `free` 则会尝试第二次释放同一内存位置，从而导致段错误。

结构体指针

结构体指针变量的声明方式与任何其他指针变量类似。

```c
struct <结构体名称> *<变量名>;
```

示例：

```c
struct data
{
        int i;
        char c;
        int k;
};
struct data *var; // 声明一个 struct data 类型的指针变量 “ var”
```

访问成员变量

有两个运算符可用于借助结构体指针访问结构体数据类型的成员。这里我们假设 *variable_name* 是某个 *struct* 数据类型的指针变量。

**点运算符 (.) 方法**

在这种方法中，点运算符用于访问结构体变量的各个成员字段。

```c
 ( * variable_name ) .member_field_name ;
(* var ) . c;
```

由于我们是通过指针变量访问成员字段，首先需要解引用该变量，然后借助点运算符访问成员字段。

使用上述方法访问成员变量时请务必小心。点运算符 [.] 的优先级高于“取地址”运算符 [*]。如果我们分析不带括号的指令的优先级，它将被解释为以下方式：

```c
*var . c
```

在下面的 C 语句中，编译器会由于点运算符的更高优先级而解释代码，最终该指令将尝试将指针变量作为值来访问，这是错误的。

```c
* ( var .c  );
```

箭头运算符 (->) 方法

在这种方法中，箭头运算符用于访问结构体变量的各个成员字段。

```c
variable_name -> member_field_name
var -> c;
```

下面的源代码说明了上述两种方法的使用。

***源代码。*** Struct 11.c



```
#include <stdio.h>
int main(int argc, char* argv[])
{
        struct data
        {
                int i;
                char c;
                int j;
        };
        struct data *sptr; // 指向 struct data 类型的指针变量
        struct data svar;  // 一个 struct data 类型的普通变量
        sptr = (struct data*) malloc (sizeof(struct data)); // 以下代码通过箭头运算符 -> 访问成员字段
        sptr->c = 'c';
        sptr->i = 10;
        sptr->j = 20;    // 或者也可以通过以下方式访问同一个变量
        (*sptr).c = 'd';
        (*sptr).i = 30;
        (*sptr).j = 40;  // 以下代码通过点运算符访问成员字段
                                                                                                svar.c = 'a';
        var.i = 1;
        svar.j = 2;     // 或者也可以通过以下方式访问同一个变量，使用取地址
                        // 运算符和箭头运算符
        (&svar)->c = 'c';
        (&svar)->i = 3;
        (&svar)->j = 4;
        return 0;
}
```

传递结构体指针变量

结构体指针变量可以像其他普通参数一样传递给函数。传递结构体指针比传递值更有优势。如前所述，当传递指针变量时，如果值被修改，更新将在调用者的作用域内生效。假设我们有一个非常大的结构体变量，包含超过 15 个数据成员。如果按值传递将此变量发送给函数，与按地址传递（在这种情况下我们将使用指针变量）相比，将花费更多时间。

***源代码。*** Struct 12.c

```
struct node
{
        int data;
        char c;
};
int main()
{
        struct node v1;
        struct node* p1 = &v1;
        foo_passbyvalue( v1);
        foo_passbyaddr( p1 );
}
void foo_passbyvalue(struct node v)
{
        //执行某些操作
}
void foo_passbyaddr(struct node* p)
{
        //执行某些操作
}
```

上面的代码说明了两个函数：

*   a.   foo_passbyvalue(struct node)

此函数用于通过“按值传递”技术传递结构体变量。

*   b.   foo_passbyaddr(struct node *)

此函数用于通过“按地址传递”技术传递结构体变量。

常见错误

许多程序员尝试像下面程序中所示的那样分配指针，认为通过将指针变量传递给函数并修改它，将在调用函数中生效。但是，在上述场景中，我们传递的是指针变量的值。因此，实际上在函数调用 *addnode()* 之后，变量 *n1* 仍然指向 NULL。

***源代码。*** Struct 13.c

```
struct node{
        int data;
};
void addnode(struct node* n1)
{
        n1 = (struct node*)malloc(sizeof(struct node));
        n1->data = 9;                                                                                                         }
int main(int argc, char* argv[])
{
        struct node* n1 = NULL;
        addnode(n1);
        return 0;
}
```

要纠正这个问题，我们需要传递指针变量的地址，如下面的程序所示。

***源代码。*** Struct 14.c

```
struct node
{
        int data;
};
void addnode(struct node** n1)
{
        *n1 = (struct node*)malloc(sizeof(struct node));
        (*n1)->data = 9;
}
int main(int argc, char* argv[])
{
        struct node* n1 = NULL;
        addnode(&n1);
        return 0;
}
```

结构体指针的类型转换

类型转换是编程中另一个常与结构体指针一起使用的方面。类型转换是一种将一种数据类型的变量转换为另一种数据类型变量的方法。下面的源代码说明了一个对不同结构体变量进行类型转换的示例。

***源代码。*** Struct 15.c

```
int main()
{
        struct signature
        {
                char sign;
                char version;
        };
        struct id
        {
                char id;
                char platform;
        };
        struct data
        {
                struct signature sig;
                struct id idv;
                char data[100];
        };
        struct data* img;
        receivedata(img);
        struct signature* sign = extractsignature( &img);
        struct id* idval = extractid( &img);
}
struct signature* extractsignature(struct data* d)
{
        struct signature* sig = (struct signature*)d;
        return sig;
}
struct id* extracted( struct data* d)
{
        struct id* idv = (struct id*)d;
        return idv;
}
```

自引用结构体

结构体可以拥有指针变量作为其成员字段。具体来说，我们可以声明一个成员字段，该字段是一个指针变量，其类型与包含它的结构体相同。

示例：

```
struct node
{
        int data;
        struct node* self;
}
```

自引用结构体构成了许多复杂数据结构（链表、树、图等）的构建块。

数据结构和算法

结构体数据类型是计算机科学中各种非常基础的数据类型的构建块。本节概述了此类数据结构（链表、树等）。

链表

你可以将链表想象成一个对象链，其中每个对象都指向下一个对象，第一个和最后一个对象有特殊规则。第一个对象始终由根对象指向，最后一个对象始终指向某个特殊值（NULL）以标记列表/链的结束。这种列表始终通过特殊对象 root 进行访问。

![9781430259114_unFig06-06.jpg](img/9781430259114_unFig06-06.jpg)

链表的创建可以按如下方式执行：

1.  在开头添加一个节点。
2.  在末尾添加一个节点。
3.  排序插入。

对链表执行的其他操作如下：

1.  搜索链表。
2.  从链表中删除一个节点。
3.  计算链表中的节点数。

下面的代码说明了如何使用函数 *addatend(struct node** root, struct node* n)* 形成链表。使用了一个辅助函数 *createnode(int data)*。它接收数据并返回一个新节点，该节点复制了数据部分，并将下一个链接设置为 NULL。这个新节点被传递给 *addatend()* 函数。在 *adddatend()* 函数中，检查第一个节点（即 root）是否为 NULL。如果为 NULL，则将新节点附加到 root，否则代码通过搜索 NULL 节点迭代到最后一个节点，并在那里添加新节点。

***源代码。*** Struct 16.c

```
#include <malloc.h>
#include <stdio.h>
struct node
{
        int data;
        struct node* next;
};
struct node* createnode(int data)
{
        struct node* n1 = (struct node*)malloc(sizeof(struct node));
        n1->data = data;
        n1->next = NULL;
        return n1;
}
void addatend(struct node** root, struct node* n)
{
        struct node* temp = *root;
        if(temp == NULL)
        {
                *root = n;
        }
        else
        {
                while(temp->next != NULL)
                        temp = temp->next;
                temp->next = n;
        }
}
int main(int argc, char* argv[])
{
        struct node* root = NULL;
        for(int i = 0; i< 10;i++)
        {
                addatend(&root, createnode(i));
        }
        return 0;
}
```

二叉搜索树



二叉搜索树的结构如图 Figure 6-3 所示，其构造方式使得在任何层级上，任意节点的直接左子节点存储的值总是小于或等于该节点自身存储的值。因此，节点的左子树始终包含存储值小于或等于该节点值的节点。类似地，节点的右子树始终包含存储值大于或等于该节点值的节点。

![9781430259114_Fig06-03.jpg](img/9781430259114_Fig06-03.jpg)

Figure 6-3. 二叉搜索树

二叉搜索树（BST）的数据结构：

```
struct node
{
        int data;
        struct node* left;
        struct node* right;
};
```

通常，我们会有数据字段，用于存储每个节点的任意信息。另外两个最重要的字段是左子节点指针和右子节点指针。这两个变量有助于构建实际的树。

创建 BST

下面的代码展示了如何创建一个 BST。

***源代码.*** Struct 17.c

```
#include <string.h>
#include <malloc.h>
#include <stdio.h>
struct node
{
        int data;
        struct node* left;
        struct node* right;
};
struct node* createnode(int data)
{
        struct node* n1 = (struct node*)malloc(sizeof(struct node));
                n1->data = data;
        n1->left = NULL;
        n1->right = NULL;
        return n1;
}
void insertnode(struct node** root, struct node* n)
{
        struct node* temp = *root;
        if(temp == NULL)
        {
                *root = n;
        }
        else
        {
                if(n->data < temp->data)
                {
                        insertnode(&(temp->left), n);
                }
                else if( n->data > temp->data)
                        {
                                insertnode(&(temp->right), n);
                        }
        }
}
int main(int argc, char* argv[])
{
        struct node* root = NULL;
        for(int i = 0; i< 10;i++)
        {
                insertnode(&root, createnode(i));
        }
        return 0;
}
```

上述代码从根节点开始，将当前访问节点的数据部分与待插入的新节点进行比较。如果新节点数据的值小于当前节点的数据，则通过传递左子节点的指针递归调用同一函数；否则，通过传递右子节点的指针递归调用同一函数。

遍历节点

以下是用于遍历 BST 中节点的算法：

1.  中序遍历
2.  前序遍历
3.  后序遍历

可以为 BST 编写的其他辅助函数如下：

*   计算树的高度。
*   比较两个 BST。
*   查找叶子节点的数量，等等。

总结

本章重点介绍了结构体变量的内存布局以及许多其他细节，例如对齐问题、填充概念等。在此背景下，本章引入了指向结构体的指针的概念。它还阐述了链表、BST 等基本数据结构以及操作它们的算法。文本中未提及许多其他数据结构和算法。我们建议读者通过实践这些概念来清晰理解指向结构体的指针。

在下一章中，我们将探讨函数指针的概念，它有助于实现动态函数调用。

