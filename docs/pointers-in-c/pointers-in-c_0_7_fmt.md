# 第 8 章 指向文件 I/O 的指针

我们所有人都使用计算机文件系统，无论是作为程序员还是普通系统用户，都会直接或间接地与它交互。我们所有持久化的数据和文件都保存在辅助存储器中。文件系统管理数据，并提供在辅助存储器中检索和存储数据的接口。*辅助存储器*指的是所有外部存储驱动器，例如硬盘驱动器和 USB 驱动器，但不包括 RAM。文件系统还为操作系统提供了管理辅助存储器空间的接口。

本章探讨文件指针的 I/O 方面。它详细讨论了如何借助文件指针使用 C 库 API 来操作数据。本章还提供了关于辅助存储器和文件系统的信息。

## 辅助存储器的物理布局

让我们来看看辅助存储器的结构细节。通常，辅助存储器是一叠能够在两个面上存储信息的磁盘。这些磁盘被称为*盘片*，每个面被称为*表面*。这些盘片堆叠在一个由电机旋转的主轴上。

盘片的每个表面进一步被划分为称为*磁道*的同心环。*柱面值*是盘片每一面上的磁道数量。反过来，这些磁道又被进一步分组为*扇区*。扇区是实际存储数据的架构中最小的部分。

从这些介质中读取数据是借助为每个表面提供的*磁盘磁头*来完成的。这个磁盘磁头通过一个在读取不同扇区时会移动的臂来连接。

### 表面视图

图 8-1 显示了一个表面的俯视图，数据存储在每个扇区中。每个扇区通常能够存储 512 字节。

![9781430259114_Fig08-01.jpg](img/9781430259114_Fig08-01.jpg)

图 8-1. 盘片俯视图

对于操作系统而言，I/O 数据传输的基本单位是*块*，它是一组扇区。每个块可以由 2、4、8 或更多个扇区组成。图 8-2 展示了用于从特定扇区读取所需磁道的磁头。

![9781430259114_Fig08-02.jpg](img/9781430259114_Fig08-02.jpg)

图 8-2. 磁盘的磁头

## 硬盘驱动器与 CPU 的接口

CPU 如何与磁盘驱动器交互？*磁盘控制器*是负责 CPU 和磁盘驱动器之间数据和命令通信的实体。

你听说过许多控制器的名称，例如用于 SATA 磁盘的 SATA 控制器、SCSI、IDE 等等。磁盘控制器执行以下任务：

*   接收来自 CPU 的命令（读、写等）
*   实现驱动器接口逻辑以控制臂的运动
*   使用读/写逻辑来串行化并行数据

## 磁盘寻址方案

*磁盘寻址方案*是一种根据扇区在磁道中的位置来识别磁盘上扇区的方法。有两种扇区寻址方案：CHS 寻址和 LBA 寻址。

### CHS 寻址

在早期，用于寻址的参数是 C、H 和 S（分别代表柱面总数、磁头总数和磁道内的扇区数）。这些参数的范围如下：

*   **C**：柱面编号范围从 0 到 C-1。
*   **H**：0 到 H-1。
*   **S**：1 到 S。

### LBA 寻址

LBA 寻址只使用一个参数。这些参数是扇区编号 0、1、2、3 等。此方法用于 SCSI 和 IDE 磁盘驱动器，以定位柱面、磁头和扇区。

## 文件系统架构简介

本节概述了文件系统架构。它不讨论任何特定的文件系统，但示例和解释会涉及现有文件系统的细节，这将有助于阐述概念。文件系统架构的高级示意图如图 8-3 所示。

![9781430259114_Fig08-03.jpg](img/9781430259114_Fig08-03.jpg)

图 8-3. 文件系统架构

### 逻辑文件系统

*逻辑文件系统*提供了一种查看文件的方式或抽象。它通常有两个主要的逻辑实体——文件和目录——以及一个层次结构。

逻辑文件系统管理一个 inode 结构。*Inode*是一种磁盘上的结构，用于管理磁盘上的所有文件。Inode 包含管理文件所需的所有以下信息：

*   类型（目录/文件）
*   保护级别
*   与该文件相关的块信息
*   文件创建/修改的时间戳等
*   目录结构（每个文件系统）组织文件。
*   卷控制块（每个卷）包含超级块（UFS）和主文件表（NTFS）。
*   引导控制块（每个卷），称为引导块（UFS）
*   I/O 控制：执行实际数据传输的程序是 I/O 控制的一部分。与设备通信的设备驱动程序和特殊中断服务例程就是这些程序。

### 基本文件系统

*基本文件系统*与设备驱动程序交互，并向其发出通用的低级命令。这一层还处理磁盘上块的管理。

## 创建文件系统需要什么？

记录数据及其存储位置所需的最重要的事情是数据结构。数据结构在创建和维护文件系统中扮演着非常重要的角色。在文件系统的上下文中，数据结构分为两类。

*   磁盘上的数据结构
*   内存中的数据结构

### 磁盘上的数据结构

前面一节定义了数据结构 inode。我们需要使这个数据结构持久化，因为它包含了文件系统中存储数据的所有信息。Inode 存储在一个称为 inode 表的块中。块是扇区和柱面的逻辑表示。

存储在磁盘上的其他数据结构如下：

*   **引导控制块**：此处保存的信息用于从分区引导操作系统。
*   **分区控制块**：这也被称为*超级块*。此块包含关于空闲块的信息、块映射到的分区的详细信息等。

### 内存中的数据结构

一些读者可能了解围绕此过程的细节以及附加到内存中数据结构的信息。对于内存中的每个进程，操作系统都有一个与之关联的文件表数据结构。这有助于跟踪该进程打开的文件数量。以下是在与文件系统交互时加载到内存中的数据结构：

*   与每个进程关联的文件表
*   目录结构
*   分区表

## 访问文件

C 提供了多种函数来操作驻留在辅助磁盘上的文件。与文件交互时会涉及一个缓冲区，操作系统使用此缓冲区来提高 I/O 效率。C 提供了一个名为`FILE`的数据结构，用作与真实文件交互的对象，以便在内存中操作该文件及其数据。

对于大多数函数调用，如`open`、`close`、`delete`等，都会使用一个`FILE`类型的指针。`FILE`数据结构定义在 C 的头文件`stdio.h`中。

### FILE 数据结构

如前所述，`FILE`数据结构定义在 `stdio.h` 头文件中。它包含了文件流信息，也包含了文件位置和缓冲区的信息。在 `stdio.h` 文件中，定义了一些特殊的文件流，用于表示特定的设备。

*   **STDIN**：该值用于表示输入流。
*   **STDOUT**：该值用于表示输出流。
*   **STDERROR**：该流用于表示标准错误。

此操作与字符串非常相似，字符串中使用空字符 `‘\0’` 表示字符串结束。然而，在这里，我们有一个与文件关联的 `EOF` 值，用于表示数据结束。该值是一个负整数常量。

### 第一个任务

要操作文件或其内部的数据，我们必须先打开它。不打开文件，我们什么也做不了。让我们看看打开文件的第一个调用。

```c
FILE* fopen(char* filename, char* mode);
```

该函数将要操作的文件名路径作为第一个输入参数；第二个参数是打开文件所需的模式（例如 `r`、`w` 或 `a`）。以下是对三种模式选项的解释：

*   **读取模式 (r)**：以读取模式打开文件。如果文件不存在，函数调用返回 `null`。
*   **写入模式 (w)**：以写入模式打开文件。如果文件不存在，函数调用会创建一个新文件。如果文件存在，则文件中的旧内容会被覆盖。
*   **追加模式 (a)**：以追加模式打开文件。如果文件存在，新内容会写入文件末尾之后。如果文件不存在，则会创建一个新文件。

（其他模式——如 `r+`、`w+`、`a+`——此处不讨论。）

当文件成功打开时，此函数返回一个 `FILE` 结构类型的指针。以下代码说明了 `fopen()` 函数调用的用法。

***源代码。*** FileProg1.c

```c
#include <stdio.h>
int main(int argc, char* argv[])
{
   FILE* fp = NULL;
   fp = fopen("c:\\test.txt","w");
   if(fp == NULL)
   {
      printf("File opening error\n");
   }
   else
   {
      printf("File opening success\n");
   }
   return 0;
}
```

上面的程序演示了如何使用 `fopen` 调用以写入模式打开文件，然后需要检查 `FILE` 指针是否为 `NULL`，以确保在对文件及其数据进行任何操作之前，文件打开操作已成功。

### 第二个任务

对于一个进程来说，文件是一种资源。如果一个进程打开了一个文件，那么在操作/处理结束后需要释放它。为了释放这个资源，我们使用另一个函数调用，它是 `fopen()` 函数调用的对应函数。用于关闭已打开文件的函数调用是 `fclose()`。

```c
int fclose ( FILE * fptr )
```

该函数将一个文件指针作为输入参数，成功时返回 `0`，失败时返回 `EOF`。以下源代码说明了 `fclose()` 函数调用的用法。

***源代码。*** FileProg2.c

# C语言文件操作

```c
#include <stdio.h>
int main(int argc, char* argv[])
{
   FILE* fp = NULL;
   int res;
   fp = fopen("c:\\test.txt","w");
   if(fp == NULL)
   {
      printf("File opening error\n");
   }
   else
   {
      printf("File opening success\n");
   }
   res = fclose(fp);
   if(res == 0)
   {
      printf("File closed\n");
   }
   else
   {
      printf("Unable to close file\n");
   }
   return 0;
}
```

调用该函数后，在连续的 `if` 和 `else` 语句中比较结果以检查成功或失败。在关闭文件之前，该函数调用会确保刷新内存中所有已写入磁盘的数据。否则，一些数据可能会丢失。

# 从文件读取

为了从文件中读取内容/数据，C 语言提供了许多函数，程序员可以根据需要选用。以下是几种方法，后续章节将详细讨论：

*   从文件中一次读取单个字符
*   从文件中读取字符串
*   从文件中读取数据块
*   从文件中进行格式化读取

让我们详细看看这些函数。

## 读取单个字符

为了从文件中读取一个字符，C 语言提供了以下函数：

```c
int fgetc(FILE *fptr);
```

调用此函数时，文件指针返回其指向的字符，然后将文件指针前进到下一个字符。此函数调用返回从文件缓冲区读取的字符的整数值。

假设我们有一个要读取的测试文件 (`test.txt`)，文件内容为：

*   abcde
*   fghij
*   klmno
*   pqrst
*   uvwxyz

让我们看看这个函数调用如何帮助读取文件。

**源代码。** FileProg3.c

```c
#include <stdio.h>
int main(int argc, char* argv[])
{
   FILE* fp = NULL;
   int res;
   int data;
   fp = fopen("c:\\test.txt","w");
   if(fp == NULL)
   {
      printf("File opening error\n");
   }
   else
   {
      printf("File opening success\n");
   }
   while((data = fgetc(fp)) != EOF)
   {
      if ( data != 10) //checking for new line
         printf("%d %c ,", data, (char)data);
      else
      {
         printf{”\n”);
      }
   }
   res = fclose(fp);
   if(res == 0)
   {
      printf("File closed\n");
   }
   else
   {
      printf("Unable to close file\n");
   }
   return 0;
}
```

输出：

```
File opening success
1, 2, 3, 4, 5,
6, 7, 8, 9, 10,
11, 12, 13, 14, 15,
16, 17, 18, 19, 20,
21, 22, 23, 24, 25,
```

该程序说明了 `fgetc()` 函数调用的用法。每次调用该函数时，都会将返回值与 `EOF` 进行比较，以判断是否到达文件末尾。因此，在 `while` 循环中，我们可以迭代并一次读取一个字符。

## 从文件读取字符串

我们可以使用 `fgets()` 函数来读取一组字节。使用该函数调用读取字符串的详细信息如下：

```c
char * fgets ( char * str, int length, FILE * fptr )
```

该函数将一个字符指针作为输入，该指针由从缓冲区读取的字符填充；第二个输入参数是需要读取的字符长度。需要读取的字符数始终是 `length – 1`，最后一个参数是调用 `fopen()` 函数后获得的文件指针变量。

打开成功后，此函数返回指向第一个输入参数的指针，失败时返回 `NULL`。在从输入字符串读取字符时，此函数还会在字符串末尾附加一个空终止字符 `‘\0’`。

**源代码。** FileProg4.c

```c
#include <malloc.h>
#define BUFFER 4
int main(int argc, char * argv[])
{
   FILE* fp;
   int res;
   char*str = NULL;
   unsigned char chr;
   int fpos;
   fp = fopen("c:\\test.txt","r");
   if(fp == NULL)
   {
      printf("File opening error\n");
   }
   else
   {
      printf("File opening success\n");
   }
   str = (char*)malloc(sizeof(char)*BUFFER);
   fpos = ftell(fp);
   printf("File pointer pos before reading = %d\n", fpos);
   if(fgets(str, BUFFER, fp))
   {
      printf("%s \n",str);
   }
   else
   {
      printf("Line reading failure\n");
   }
   fpos = ftell(fp);
   printf("File pointer pos after reading = %d\n", fpos);
   res = fclose(fp);
   if(res == 0)
   {
      printf("File closed\n");
   }
   else
   {
      printf("Unable to close file\n");
   }
   return 0;
}
```

输出：

```
File opening success
File pointer pos before reading = 0
abc
File pointer pos after reading = 3
File closed
```

在这个程序中，使用函数调用 `ftell()` 来查找调用 `fgets()` 函数前后文件指针的当前位置。从输出中我们可以看到，从缓冲区读取三个字符后，文件位置指示器指向第四个字符。

## 从文件读取块

`fread()` 函数可用于从文件中按块读取数据。该函数调用的详细信息如下：

```c
size_t fread(void *ptr, size_t size, size_t n, FILE * fptr);
```

第一个参数 `void *ptr` 是 `void` 指针类型的输入参数，从缓冲区读取的数据将被复制到该指针指向的位置。第二个参数 `size_t size` 是输入参数，用于指定每个数据块的大小。第三个参数 `size_t n` 指定要读取的字节数。第四个参数是 `FILE *fptr`。该函数的返回参数在成功时返回读取的数据数量。当读取过程中出现错误或文件指针指示器已到达文件末尾（`EOF`）时，返回参数的值与第三个输入参数的值会有所不同。

以下源代码说明了 `fread()` 函数调用的用法，该调用使程序能够从文件中按块读取数据。

**源代码。** FileProg5.c

# 文件操作：读取与写入

在上一节中，我们尝试读取字符。此函数调用会读取字符块并将其存储在分配的内存区域中。请注意，此函数调用不会在末尾追加终止空字符；如果使用此函数调用来读取字符，则由程序员负责添加终止空字符。

```c
#include <stdio.h>
#include <malloc.h>
#define BUFFER 5
int main(int argc, char* argv[])
{
    FILE* fp;
    int res;
    char* str = NULL;
    fp = fopen("c:\\test.txt","r");
    if(fp == NULL)
    {
       printf("File opening error\n");
    }
    else
    {
       printf("File opening success\n");
    }
    str = (char*)malloc(sizeof(char)*BUFFER);
    res = fread(str, sizeof(char), BUFFER-1, fp);
    str[4] = '\0';
    if(res)
    {
       printf("%s \n",str);
    }
    else
    {
       printf("Line reading failure\n");
    }
    res = fclose(fp);
    if(res == 0)
    {
       printf("File closed\n");
    }
    else
    {
       printf("Unable to close file\n");
    }
    return 0;
}
```

## 从文件进行格式化读取

有些情况下，文件中的数据是以特定格式写入的。例如，在某些列中，每列之间用空格分隔，并且每列包含特定上下文的数据，例如：

```
Index First_name Country
```

要将这种格式化的数据读取到某些变量中，我们可以使用以下函数调用：

```
int fscanf ( FILE * stream, const char * format, … )
```

第一个参数是文件指针。第二个参数指定格式。返回参数是一个整数，它返回与模式匹配的数据数量，如果没有匹配项，则返回 0，并且此条件在成功时成立。如果失败，则返回 EOF。

以下源代码说明了 `fscanf()` 函数调用的用法。

**源代码：** `FileProg6.c`

```c
#include<stdio.h>
#include<malloc.h>
int main(int argc, char* argv[])
{
   FILE* fp;
   int res;
   int index;
   char* name = NULL;
   char* country = NULL;
   fp = fopen("c:\\test.txt","r");
   if(fp == NULL)
   {
      printf("File opening error\n");
   }
   else
   {
      printf("File opening success\n");
   }
   name = (char*)malloc(sizeof(char)*BUFFER);
   country = (char*)malloc(sizeof(char)*BUFFER);
   while (!feof(fp))
   {
      fscanf(fp, "%d %s %s",&index, name, country);
      printf("%d %s %s\n", index, name, country);
   }
   res = fclose(fp);
   if(res == 0)
   {
      printf("File closed\n");
   }
   else
   {
      printf("Unable to close file\n");
   }
   return 0;
}
```

## 写入文件

在上一节中，我们看到了许多使我们能够读取输入流的函数调用。C 语言也提供了对应的函数来将内容/数据写入文件。以下是其中的一些方法，后续章节将详细讨论：

*   一次向文件写入单个字符
*   向文件写入字符串
*   向文件写入数据块

让我们详细了解一下这些函数。

### 向文件写入单个字符

要逐字节向文件写入数据，我们可以使用以下函数调用：

```
int fputc ( int data, FILE * fptr );
```

第一个参数是需要写入文件的输入数据。第二个参数是文件指针，即文件句柄。第三个参数是返回参数，它在成功时输出返回的字符。如果失败，则返回 EOF。

以下源代码说明了 `fputc()` 函数调用的用法，该调用有助于向文件写入单个字符。

**源代码：** `FileProg7.c`

```c
#include<stdio.h>
#include<malloc.h>
int main(int argc, char* argv[])
{
   FILE* fp;
   int res;
   int index;
   char* namefmt = "First Middle Last";
   fp = fopen("c:\\test.txt","w");
   if(fp == NULL)
   {
      printf("File opening error\n");
      return 0;
   }
   else
   {
      printf("File opening success\n");
   }
   for( index = 0; index <= strlen(namefmt); index++)
   {
      fputc(namefmt[index], fp);
   }
   res = fclose(fp);
   if(res == 0)
   {
      printf("File closed\n");
   }
   else
   {
      printf("Unable to close file\n");
   }
   return 0;
}
```

在这里，我们遍历数组的每个索引并调用 `fputc`。此外，文件已以 `w` 模式打开，这将擦除文件之前的内容（如果有的话）。

### 向文件写入字符串

让我们看看有助于一次向文件写入一组字节的函数调用。

```
int fputs ( const char * str, FILE * fptr )
```

第一个输入参数是我们要写入文件的字符串。第二个输入参数是文件指针。第三个参数是输出，它在成功时返回一个非负值，在遇到文件结束符（EOF）时返回文件结束符。

以下源代码说明了 `fputs()` 函数调用的用法。它解释了如何将字符串写入文件。

**源代码：** `FileProg8.c`

```c
#include<stdio.h>
#include<malloc.h>
int main(int argc, char* argv[])
{
   FILE* fp;
   int res;
   int index;
   char* namefmt = "First Middle Last";
   fp = fopen("c:\\test.txt","w");
   if(fp == NULL)
   {
      printf("File opening error\n");
      return 0;
   }
   else
   {
      printf("File opening success\n");
   }
   fputs(namefmt, fp);
   res = fclose(fp);
   if(res == 0)
   {
      printf("File closed\n");
   }
   else
   {
      printf("Unable to close file\n");
   }
   return 0;
}
```

同样，在上面的代码中，文件以写入模式打开，并调用了 `fputs()` 函数。

### 向文件写入数据块

`fwrite()` 函数是 `fread()` 函数的对应函数。此函数可用于向文件写入数据块。

```
size_t fwrite(const void *ptr, size_t size, size_t n, FILE *fptr);
```

第一个参数是指向需要写入文件的数据内存的指针。第二个参数是每个数据项的大小。第三个参数是要写入的数据数量。第四个参数是文件指针。第五个输出参数是成功写入的数据数量。在成功的情况下，第五个参数的值等于第三个参数的值。在失败的情况下，第五个参数的值小于第三个参数的值。

以下源代码说明了借助 `fwrite()` 函数调用向文件写入数据块的用法。

# 源代码。`FileProg9.c`

```c
#include<stdio.h>
int main(int argc, char* argv[])
{
   FILE* fp;
   int res;
   int index;
   int numofdatatowrite;
   char* namefmt = "First Middle Last";
   fp = fopen("c:\\test.txt","w");
   if(fp == NULL)
   {
      printf("File opening error\n");
      return 0;
   }
   else
   {
      printf("File opening success\n");
   }
   numofdatatowrite = 5;
   if(numofdatatowrite == fwrite(namefmt, sizeof(char), numofdatatowrite, fp))
   {
      printf("Success in writing data\n");
   }
   else
      printf("Unsuccess in writing data\n");
   res = fclose(fp);
   if(res == 0)
   {
      printf("File closed\n");
   }
   else
   {
      printf("Unable to close file\n");
   }
   return 0;
}
```

上述程序演示了如何通过`fwrite`函数调用将字符指针中的数据写入文件。

## 随机访问磁盘

在某些情况下，程序员需要从随机位置（文件开头、文件末尾、中间某处）读取数据。C语言提供了几个函数，可用于随机访问文件位置。

### 定位文件指示器

`fseek()`函数调用用于将文件指针移动到不同位置。

```c
int fseek(FILE *fptr, long off, int whence);
```

第一个参数是我们要操作的文件指针。第二个参数是文件指示器接下来需要定位到的偏移量，该位置相对于第三个参数。第三个参数根据其值决定了第二个参数的含义：

- `SEEK_SET`：文件开头；偏移量相对于文件开头。

- `SEEK_CUR`：当前位置指示器；偏移量相对于文件指示器的当前位置。

- `SEEK_END`：文件末尾；偏移量相对于文件末尾。

第四个输出返回参数在`fseek()`成功时返回零，失败时返回非零值。

以下源代码说明了`fseek()`函数调用的用法。

# 源代码。`FileProg10.c`

```c
#include<stdio.h>
#include<malloc.h>
int main(int argc, char* argv[])
{
   FILE* fp;
   int res;
   int index;
   char* datafromfile = (char*)malloc(sizeof(char)*6);
   fp = fopen("c:\\test.txt","w");
   if(fp == NULL)
   {
      printf("File opening error\n");
      return 0;
   }
   else
   {
      printf("File opening success\n");
   }
   fputs("HELLO NAV", fp);
   fclose(fp);
   fp = fopen("c:\\test.txt","r");
   //读取当前内容
   fgets(datafromfile, 10, fp);
   printf("Current content of file %s\n", datafromfile);
   rewind(fp);     //重置文件指针
   fseek(fp, 6, SEEK_SET);//将文件指针定位到距文件开头偏移量为 6 的位置
   memset(datafromfile, 0, sizeof(char));
   fgets(datafromfile, 6, fp);
   printf("Content of data %s\n", datafromfile);
   fseek(fp, 0L, SEEK_SET);//将文件指针定位到距文件开头偏移量为 0 的位置
   memset(datafromfile, 0, sizeof(char));
   fgets(datafromfile, 6, fp);
   printf("Content of data %s\n", datafromfile);
   fclose(fp);
   return 0;
}
```

输出：

```
File opening success
Current content of file HELLO NAV
Content of data NAV
Content of data HELLO
```

`fseek()`函数将文件指针设置到偏移量6处，并从该位置读取数据。然后`fseek()`将文件指针设置到偏移量0处，并从该位置读取数据。

## 其他函数

到目前为止，你已经了解了如何使用函数对文件进行读写。你还了解了这些函数如何操作文件指针。现在，你将看到一些同样有助于操作函数指针的其他函数。

### 获取文件大小

首先，让我们看一个名为`ftell()`的函数：

```c
long int ftell ( FILE * fptr );
```

该函数将文件指针作为输入参数，成功时返回文件指针位置的当前位置，失败时返回-1。以下源代码说明了`ftell()`函数调用的用法。第一个`ftell()`函数调用返回文件指针的位置。接下来，调用`fseek()`函数，将文件指针向前移动。然后再次调用`ftell()`函数。这第二次`ftell()`函数调用返回文件指针的当前位置。

# 源代码。`FileProg11.c`

```c
int main(int argc, char* argv[])
{
        FILE* fp;
        int fileoffset = 0;
        fp = fopen("c:\\test.txt","w");
        if(fp == NULL)
        {
                printf("File opening error\n");
                return 0;
        }
        else
        {
                printf("File opening success\n");
        }
        fputs("HELLO NAV", fp);
        fclose(fp);
        fp = fopen("c:\\test.txt","r");
        fileoffset = ftell(fp);
        printf("File offset at default position %d\n", fileoffset);
        fseek(fp, 6, SEEK_SET);
        fileoffset = ftell(fp);
        printf("File offset after seeking %d\n", fileoffset);

fclose(fp);
        return 0;
}
```

输出：

```
File opening success
File offset at default position 0
File offset after seeking 6
```

此代码说明了使用`ftell()`函数获取文件偏移量的当前位置。

要确定文件的大小，我们将在以下源代码中使用`fseek()`和`ftell()`函数。

# 源代码。`FileProg12.c`

```
# 二级存储结构与文件系统

本章涵盖了二级存储结构和文件系统架构。还介绍了用于向文件读写数据的各种调用。

在更新文件中的数据时，最重要的一点是使用`fclose()`函数调用。这样做的第一个原因是通过此调用释放资源（文件）。第二个原因是，由于文件被缓冲到内存中，操作系统在内存缓冲区填满或调用`fclose()`函数之前不会写入数据。

本章未涵盖其他各种与文件管理相关的函数调用，例如`freopen()`、`tmpfile()`、`fflush()`和`ungetc()`，这些函数与本书范围并非严格相关，但我鼓励读者自行探索。

以下代码演示了打开文件、写入、读取并获取文件大小的过程。

```c
int main(int argc, char* argv[])
{
        FILE* fp;
            int fileoffset=0;
        fp = fopen("c:\\test.txt","w");
        if(fp == NULL)
        {
                printf("File opening error\n");
                return 0;
        }
        else
        {
                printf("File opening success\n");
        }
        fputs("HELLO NAV", fp);
        fclose(fp);
        fp = fopen("c:\\test.txt","r");
        fseek(fp, 0, SEEK_END);
        fileoffset = ftell(fp);
        printf("Size of file in bytes %d\n", fileoffset);
        fclose(fp);
        return 0;
}
```

输出：
```
File opening success
Size of file in bytes 9
```

在此代码中，使用`SEEK_END`参数调用`fseek()`，该参数将文件偏移量定位到文件缓冲区的末尾。由于本例中字符总数为 9，因此文件偏移量指向最后一个字符。然后，借助`ftell()`函数，我们获取了文件偏移量的位置。

## 重置文件位置的另一种方法

`fseek()`函数调用可用于将文件偏移量的位置移回文件缓冲区的开头，但还有另一个函数调用可以实现相同的功能。

```c
void rewind ( FILE * fptr );
```

此函数调用将文件指针作为输入参数，成功时将文件偏移量的位置设置为文件缓冲区的开头。以下源代码说明了`rewind`函数调用的用法。在其中，调用`fgets()`函数后，文件指针会递增。此时，`rewind()`调用会重置文件句柄，使程序能够从文件缓冲区的开头读取文件数据。

**源代码。** FileProg13.c

```c
int main(int argc, char* argv[])
{
        FILE* fp;
        int fileoffset = 0;
        char* data = (char*)malloc(sizeof(char)*11);
        int val;
        fp = fopen("c:\\test.txt","r");
        if(fp == NULL)
        {
                printf("文件打开错误\n");
                return 0;
        }
        else
        {
                printf("文件打开成功\n");
        }
        if(fgets(data, 10, fp))
        {
                printf("%s \n",data);
        }
        else
        {
                printf("行读取失败\n");
        }
        rewind(fp);//将文件偏移量重置到文件开头
        while((val = fgetc(fp)) != EOF)
        {
                if(val != 10) //检查是否为换行符
                {
                        printf("%c",(char)val);
                }
                else
                {
                        printf("\n");
                }
        }
        fclose(fp);
        return 0;
}
```

# 索引

![images](img/sq.jpg)  A

算术运算. *另请参阅* 一维数组

加法

汇编器输出

编译器执行

整型变量

+ 运算符

指针变量

连续（内存块）

运算符

特定索引

减法 (-)

比较两个指针变量

转换

整数位置

指针变量

相减两个指针变量

数组. *请参阅* 一维数组

指针数组

字符串数组

声明

数组表示法

因素

释放内存（步骤）

`freestring()` 方法

内存布局

指针到指针

存储数据

内存布局

![images](img/sq.jpg)  B

二叉搜索树 (BST)

创建

遍历节点

存储值的节点

引导控制块

![images](img/sq.jpg)  C

缓存内存

连续内存位置

常量

常量指针变量

指针常量变量

指针变量

晦涩的函数指针声明

![images](img/sq.jpg)  D

二维数组

一维上下文

访问值（位置/索引）

数组算术

变量名

二维上下文

访问二维索引

算术运算

位置值

变量名

三维数组布局

基础

表达式

算术运算

单个元素

变量名

栈元素

数据结构与算法

`addatend()` 函数

二叉搜索树

创建

存储值的节点

遍历节点

链表

动态数组

![images](img/sq.jpg)  E

字节序

![images](img/sq.jpg)  F, G, H

`fclose()` 函数

`fgetc()` 函数

`fgets()` 函数

`FILE` 指针

缓冲区

`fclose()` 函数

`FILE` 数据结构

文件系统架构

基本文件系统

逻辑文件系统

`fopen()` 函数

`fseek()` 函数

内存数据结构

杂项函数

`fseek()` 函数

`ftell()` 函数

`rewind()` 函数

磁盘数据结构

读取数据

`fgetc()` 函数

`fgets()` 函数

`fread()` 函数

`fscanf()` 函数

辅助存储器，物理布局

CHS 寻址方案

CPU 与磁盘驱动器

LBA 寻址方案

SATA 控制器

扇区

盘面定义

盘面视图

磁道

从文件写入

`fputc()` 函数

`fputs()` 函数

`fread()` 函数

平坦内存模型

`fopen()` 函数

`fputc()` 函数

`fputs()` 函数

`fread()` 函数

`fscanf()` 函数

`fseek()` 函数

`ftell()` 函数

函数指针

数组定义

汇编细节

直接调用

函数调用

晦涩的函数指针声明

定义

初始化

Linux 内核

返回函数

困难方式

简单方式

使用

![images](img/sq.jpg)  I, J, K

内存数据结构

![images](img/sq.jpg)  L

Linux 内核

![images](img/sq.jpg)  M

内存

分类

地址总线

层次结构

编译过程链

汇编器

编译

链接

加载器

预处理

逐步过程

数据与指令

缓存视角下的内存

进程

处理器访问主存

使用段的布局

BSS 段

代码

堆区

分段

栈段

位置

模型

地址转换

平坦模型

实地址模式

节

分段

段

杂项函数

`fseek()` 函数

`ftell()` 函数

`rewind()` 函数

多维数组。*另请参阅* 二维数组

二维数组

三维数组布局

基础

表达式

单个数组元素

栈元素

![images](img/sq.jpg)  N

嵌套结构体变量

![images](img/sq.jpg)  O

磁盘数据结构

![images](img/sq.jpg)  P, Q

分区控制块

指针。*另请参阅* 常量

取地址运算符

获取

一元运算符

赋值

晦涩的指针表达式

解引用

引用

声明

解引用

运算符 (`*`)

有效内存地址

多级间接寻址

地址

指针-指针

按引用传递

按值传递

大小

变量地址

指针，结构体

访问成员变量

箭头运算符 (`->`) 方法

点运算符 (`.`) 方法

传递变量

指针变量
```

![images](img/sq.jpg) R

# R

## 实地址模式内存模型
## `rewind()` 函数
## 运行时内存组织。另请参阅 `内存`
## 函数调用的复杂性
## 进程
## 步骤

![images](img/sq.jpg) S

# S

## `SEEK_END` 参数
## 分段内存模型
## 自引用结构体
## 一维数组
## 数组内存布局
## 字节序
## 内存转储
## 数组探索
## 指针数组
## 数组变量
## 连续地址
## 连续内存位置
## 动态数组
## 等价
## `malloc()` 函数
## 指向数组的指针
## `realloc()` 函数
## 字符串。另请参阅 `字符串数组`
## 基本操作
## 动态内存分配
## 字面量和常量
## 空字符
## 初始化器
## 内存布局
## 访问字符串元素
## 数据元素
## 内存位置
## 操作
## 连接
## 复制
## 处理字符串输入
## 迭代
## 长度
## `scanf()` 函数
## 结构体。另请参阅 `指针`，`结构体`
## 赋值和复制
## 成员变量
## `memcpy()` 函数
## 源变量地址
## 常见错误
## 连续内存位置
## 数据结构和算法
## `addatend()` 函数
## 二叉搜索树
## 二叉搜索树的创建
## 遍历节点
## 链表
## 声明
## 定义
## 初始化变量
## 方法 1 (`struct data current`)
## 方法 2
## 成员字段
## 嵌套结构体变量
## 压缩
## 填充
## 数据对齐
## GIF 头部格式
## jpeg 头部
## 线性内存 (情况 1)
## 数据结构成员 (情况 2)
## 偏移量
## 自引用结构体
## 类型转换

![images](img/sq.jpg) T

# T

## 类型转换结构体指针

![images](img/sq.jpg) U, V

# U, V

## 虚拟内存组织。另请参阅 `内存`
## 特性
## 概览
## 地址空间
## 物理地址空间
## 虚拟地址空间
## 页表
## 分页

![images](img/sq.jpg) W, X, Y, Z

# W, X, Y, Z

## `while` 循环