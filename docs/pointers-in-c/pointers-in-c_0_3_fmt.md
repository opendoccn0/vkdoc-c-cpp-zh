# 第 4 章 指针与字符串

作为软件开发人员，我们可能会为用户应用程序或复杂的设备驱动程序编写代码，并且我们非常频繁地使用字符串。字符串的定义是一个字符序列。它存储为一个字节数组。一个特殊的字符串终止字符用于标记字符串的结束。终止字符由转义序列 `'\0'` 表示。

本章解释了字符数组或字符串在内存中是如何表示的，以及如何分配内存来存储字符串。本章重点介绍如何使用指针作为操作字符串的工具。后面的章节将详细讨论对这些字符串执行的常见操作。

以下是可以对字符串执行的基本操作：

1.  比较两个字符串。
2.  字符串复制。
3.  查找字符串长度。
4.  在字符串中查找子字符串

让我们通过以不同方式使用初始化器定义字符串变量来开始本章。我们稍后将讨论这些定义的含义。

```c
char *strptr = "Hello";
char strarray1[] = "Hello";
char strarray2[6] = "Hello";
char strarray3[4] = { 'a', 'b', 'c', 'd'};
```

## 字符串在内存中的布局

通常，字符数组或字符串将存储在连续的内存位置中，如图 4-1 所示。

![9781430259114_Fig04-01.jpg](img/9781430259114_Fig04-01.jpg)

图 4-1. 字符串的内存布局

请注意，数组中有六个数据元素，但它需要多一个空间来存储终止字符。

```c
char arr1[7] = "STRING";
```

![9781430259114_unFig04-01.jpg](img/9781430259114_unFig04-01.jpg)

在上面的数组定义中，`arr1` 保存了七个字符。字符串的总长度为六，最后一个索引（第六个）用于存储终止字符。

```c
char arr2[9] = "STRING";
```

![9781430259114_unFig04-02.jpg](img/9781430259114_unFig04-02.jpg)

在上面的数组定义中，`arr2` 能够保存九个元素，但它被初始化为一个包含六个字符的字符串。第六个索引被终止字符占用，其余索引（第七个和第八个）未被使用。

## 访问字符串元素

字符串元素的访问方式与任何其他数组类似。可以使用数组索引和指针运算来访问数组元素。

### 源代码. String1.c

```c
#include <string.h>
int main(int argc, char* argv[])
{
        char* str = "Hello Pointer";
        int i = 0;
        for( i = 0; i< strlen(str); i++)
        {
                printf("%c",str[i]);
        }
        return 0;
}
```

在上面的代码中，使用数组索引来访问字符串中的字符。函数 `strlen(char*)` 用于返回字符串的长度。这个返回的长度不包括始终是任何字符串一部分的最后一个空字符。

下面的代码使用一个临时字符指针变量 `char* ptr` 来遍历整个字符串。这个示例展示了如何使用指针访问字符串中的每个字符。

### 源代码. String2.c

```c
#include <stdio.h>
int main(int argc, char* argv[])
{
        char* str = "Hello Pointer";
        char* ptr = str;
        while(*ptr != '\0')
        {
                printf("%c",*ptr);        //访问字符
                ptr++;                    // 移动到下一个字符位置
        }
        return 0;
}
```

## 动态内存分配

从堆区域为字符串分配动态内存的方法与任何其他数组类似。程序员在为要存储在数组中的字符序列分配内存时应小心，因为需要一个额外的空字符来在末尾终止它。

### 源代码. String3.c

```c
#include <string.h>
#include <malloc.h>
int main(int argc, char* argv[])
{
        char* src = "Hello Pointer";
        char* dst= NULL;
        dst = (char*)malloc(sizeof(char) * (strlen(src) + 1));
        memcpy(dst,src, strlen(src));
        return 0;
}
```

## 字符串字面量与常量

在定义字符串时，编译器会自动在字符串末尾拼接一个转义序列 `'\0'`。字符串常量在某些文献中也称为字符串字面量。关于字符串常量最有趣的一点是，其内存是从 RO 段分配的。RO 段是一个只读数据区域，用于存储字符串字面量和常量。存储在该段中的数据，其生命周期贯穿程序执行的整个生命周期，因此该变量的生命周期也是如此。

### 源代码。 String4.c

```c
#include <stdio.h>
int* foo(void);
int main(int argc, char* argv[])
{
        int *m = foo();
        printf("Printing local value of function foo= %d\n", *m);
        return 0;
}
int* foo(void)
{
        int i = 10;
        return&i;
}
```

输出：

`Printing local value of function foo = –858993460`

在上面的代码片段中，函数 `foo()` 的地址被存储在调用函数 `main()` 的变量 `m` 中。调用函数尝试通过解引用指针来打印该值。

打印语句的输出是一个垃圾值，因为被调用函数的指针指向了一个不再有效的内存位置。一旦函数调用结束后，对应函数的栈帧失效，变量 `i` 的内存区域便不复存在。

![image](img/sq.jpg) **注意** 在程序 String1.c 中，即使内存区域无效，`printf()` 语句也可能会打印出值 10。读者应尝试解释这一行为。

提示：观察函数调用时程序执行过程中的栈生命周期。

到目前为止，你已经看到，一旦函数被调用且控制权返回给调用函数，被调用函数的局部变量就无法从调用函数中访问。在下面的代码片段中，你将看到此规则的一个例外情况，即即使在函数调用之后，也可以从调用函数访问局部变量。

### 源代码。 String5.c

```c
#include <stdio.h>
char* foo(void);
int main(int argc, char* argv[])
{
        char *m = foo();
        printf("Printing local value of function foo = %s\n", m);
        return 0;
}
char* foo(void)
{
       char* str = "STRING";
       return str;
}
```

输出：

`Printing local value of function foo = STRING`

与程序 String4.c 不同，该程序将始终打印 `"STRING"`。尽管变量 `char* str` 是函数 `foo()` 的局部变量，但它可以在所有作用域内访问。如前所述，变量 `char* str` 是一个字符串字面量或常量，其内存从 RO 段分配，该段在程序执行的整个生命周期内持续存在。

字符串字面量的另一个重要特性是其常量的性质。一旦字符串字面量被初始化，其值在后续阶段就无法更改。

字符串字面量等价于 `const char*` 变量名，其中指针可以被修改，但它所指向的值不能被修改。

### 源代码。 String6.c

```c
#include <stdio.h>
int main()
{
        char *strliteral = "ADD";
        strliteral[0] = 'B';        //修改第 0 个索引的值，不允许，
                                    //程序将产生段错误
        strliteral++ ; //允许
        return 0;
}
```

## 字符串操作

由于字符串能够容纳字符，因此可以对它们执行多种操作。常见的操作如下：字符串复制、字符串拼接、字符串比较、求字符串长度等。为了熟悉这些字符串操作，下一小节将详细阐述这些操作的一些基本实现。

处理字符串输入

如前所述，应注意分配足够的内存区域来存储字符串中的字符。请注意，`scanf()` 函数中使用格式 `"%s"` 将输入的字符串存储到变量中。

`源代码.` `String7.c`

```c
#include <stdio.h>
#include <malloc.h>
int main()
{
        char arrstr[6];
        char* strptr;
        printf("Input hello\n");
        scanf(":%s", arrstr);
        strptr = (char*)malloc(sizeof(char)*10);
        printf("Input hello\n");
        scanf("%s", strptr);
}
```

## 字符串迭代

遍历任何字符串变量的每一个索引是读取或操作数据的最基本过程。下面的代码片段解释了如何通过逐个读取每个索引来读取字符串。

`源代码.` `String8.c`

```c
#include <stdio.h>
#include <malloc.h>
int main()
{
        char arrstr[6];
        char* strptr;
        printf("Input hello\n");
        scanf("%s", arrstr);
        printf("String received = %s\n",arrstr);
}
```

`源代码.` `String9.c`

```c
#include <stdio.h>
#include <malloc.h>
int main()
{
        char arrstr[6];
        char* strptr;
        printf("Input hello\n");
        scanf("%s", arrstr);
        strptr = arrstr;
        while(*strptr != '\0')
        {
                printf("%c",*strptr);
                strptr++;
        }
}
```

上面的代码展示了如何初始化变量 `char* strptr` 并使其指向字符数组的第一个位置。代码循环执行，直到该变量指向的值不等于终止字符 `'\0'`。此外，在每次迭代中，借助指针算术运算 `strptr++`，该变量会递增到下一个位置。

## 字符串长度

根据定义，字符串长度是字符串变量存储的字符数。由于你知道字符串变量包含一个额外的终止字符，因此字符串的净长度应仅包含字符串中所有数据的总和，而不应计入终止字符的计数。

```c
int str_length(char* str)
{
        int string_length = 0;
        char* ptr = null;
        ptr = str;
        while(*ptr != '\0')
        {
                string_length++;
        }
        return string_length;
}
```

上面的代码遍历字符串，直到遇到终止字符 `'\0'`。在遍历过程中，它会递增一个整数变量，以计算该特定字符串中存储的字符数。

## 字符串复制

字符串复制是一种操作，其中数据从一个字符串变量指向的内存位置复制到另一个内存位置指向的内存位置。

假设 `dest_str` 变量已为需要复制的新数据分配了足够的内存，下面的代码解释了如何将字符串复制到另一个内存位置。

```c
void str_copy(char* dest_str, const char* src_str)
{
        char* stemp = src_str;
        char* dtemp = dest_str;
        while(*stemp != '\0')
        {
                *dtemp = *stemp;
                stemp++;
                dtemp++;
        }
        *dtemp = '\0';
}
```

上面的代码遍历源字符串，直到遇到终止字符 `'\0'`。在遍历过程中，它将每个字符复制到目标字符串，并同时递增两个字符串（源和目标）的指针。最后，它将终止字符 `'\0'` 复制到目标字符串。

## 字符串拼接

字符串的连接是一种操作，指将一个给定的字符串与另一个输入字符串拼接在一起。默认情况下，拼接操作是在末尾进行的。下面的代码解释了如何实现字符串拼接。

`源代码.` `void str_cat(char* deststr, const char* srcstr)`

```c
{
        char* dtemp = deststr;
        char* stemp = srcstr;
        //reach till end of the deststr
        while(*dtemp != '\0')
        {
                dtemp++;
        }
        while(*srcstr != '\0')
        {
                *dtemp = *srcstr;
                dtemp ++;
                srcstr ++;
        }
        *dtemp = '\0';
}
```

上述代码遍历目标字符串，直到遇到终止字符 `'\0'`。然后，在遍历源字符串的过程中，它将每个字符复制到目标字符串，并同时递增两个字符串（源字符串和目标字符串）的指针。最后，它将终止字符 `'\0'` 复制到目标字符串。

## 字符串数组

字符串数组包含指向字符数组或字符串的指针。数组中存储的每个字符串长度可以不同。图 4-2 展示了字符串数组的可视化方式。每个索引包含一个指向可变长度字符串的指针。

![9781430259114_Fig04-02.jpg](img/9781430259114_Fig04-02.jpg)

图 4-2. 字符串数组的内存布局

### 字符串数组的声明

字符串数组的声明可以通过三种方式完成。声明由两个重要因素决定：一是数组的大小，二是每个索引容纳数据的能力。声明字符串数组有三种方法。前两种使用数组表示法，最后一种使用完全动态内存分配。你将通过示例了解这三种方法。本节解释了当数组大小和每个索引容纳字符的能力在编译时已知时，如何使用数组表示法。为了理解内存布局和声明，下面使用一个字符串数组声明的示例。假设程序中有以下声明：

```c
char  str_arr[6][7];
```

在上述字符串数组的声明中，每一行能够存储一个长度最多为六个字符的字符串。最后一个索引用于存储终止字符。图 4-3 解释了字符串数组的内存布局。你可以看到所有索引都存储了可变长度的数据。在这种情况下，字符串的长度不能超过六，因为最后一个字符将是终止字符。

![9781430259114_Fig04-03.jpg](img/9781430259114_Fig04-03.jpg)

图 4-3. 字符串数组的内存布局

`源代码.` `String10.c`

```c
#include <stdio.h>
int  main(int argc, char* argv[])
{
        char arr[6][10] = {
                "EGRET",
                "IBIS",
                "MYNA",
                "IORA",
                "MUNIA",
                "BULBUL"
        };
        int i;
        for(i = 0; i< 6; i++)
        {
                printf(" %d - %s\n", i, arr[i]);
        }
        return 0;
}
```

0 – EGRET
1 – IBIS
2 – MYNA
3 – IORA
4 – MUNIA
5 – BULBUL

上述代码声明了一个字符串数组，该数组能够存储六个字符串，每个字符串的最大字符容量为九。代码片段中的变量已用值进行了初始化。`for` 循环遍历每个索引并打印索引及其对应的字符串。

现在让我们看看当数组大小未知，但每个索引容纳字符的能力在编译时已知时，如何使用数组表示法。假设程序中有以下声明。在下面所示的方法中，我们借助数组定义了它可以容纳的指针数量。但在运行时，每个指针指向可变长度的字符串。在迭代过程中，每个数组索引被设置为指向动态分配的可变长度内存，实际字符串将存储在其中。

`char* str_arr2[10];` //一个包含十个字符串的数组，其中每个特定索引处的字符指针能够存储不同长度的字符串。

## 源代码`String11.c`

```c
#include <stdio.h>
#include <string.h>
#include <malloc.h>
int main(int argc, char* argv[])
{
        char* arr[6];
        char tempstring[30];
        int i;
        for(i = 0 ; i< 6;i++)
        {
                printf("Insert data\n");
                scanf("%s",tempstring);
                arr[i] = (char*)malloc(sizeof(char)*(strlen(tempstring) + 1));
                strcpy(arr[i], tempstring);
        }
        printf("Data in array");
        for(i = 0; i< 6; i++)
        {
                printf(" %d - %s\n", i, arr[i]);
        }
        freestring(arr, 5);
                return 0;
}
freestring(char arr[], int length)
{
        int i;
        for( i = 0; i <= length; i++)
        {
                free(arr[i]);
        }
}
Insert data
EGRET
Insert data
IBIS
Insert data
MYNA
Insert data
IORA
Insert data
MUNIA
Insert data
BULBUL
```

### 数组中的数据

```
0 – EGRET
1 – IBIS
2 – MYNA
3 – IORA
4 – MUNIA
5 – BULBUL
```

`freestring(char arr[], int length)` 方法接收一个字符数组的地址及其长度。上面显示的代码仅在每次迭代期间为字符串分配了（动态分配）空间，并由存储在数组每个索引处的字符指针指向。因此，在 `freestring()` 方法中，每次迭代期间都会释放/解除分配每个动态分配的内存。

现在让我们看看当数组大小和每个数组索引容纳数据的能力在编译时都未知时，声明字符串数组的第三种方法。这种声明方法也称为指针到指针声明。假设程序中有以下声明：

```c
char** dynamic_str;
```

图 4-4 展示了使用指针到指针声明时字符串数组的内存布局。读者可以看到，内存中相对于每个索引存储的数据长度是可变的。

![9781430259114_Fig04-04.jpg](img/9781430259114_Fig04-04.jpg)

图 4-4. 指针到指针声明的内存布局

在下面的代码中，我们使用了一种不同的技术来存储字符串数组。借助指向字符的指针的指针，我们首先创建了存储指针的空间，然后为该指针从堆中分配了空间来存储字符串。从第二次迭代开始，我们重新分配了内存来存储指针，然后从堆中分配空间来存储新的字符串。

与前面两种方法相比，这种方法给我们带来的优势在于，它不仅可以存储可变长度的字符串，而且指针的数量也可以动态增加。

## 源代码`String12.c`

```c
#include <stdio.h>
#include <string.h>
#include <malloc.h>
int main(int argc, char* argv[])
{
        char** arr = NULL;
        char tempstring[30];
        int i;
        for(i = 0 ; i< 6;i++)
        {
                printf("Insert data\n");
                scanf("%s",tempstring);
                if(arr == NULL)
                {
                        arr = (char**)malloc(sizeof(char*));
                }
                else
                {
                        arr = (char**)realloc(arr, sizeof(char*)*(i+1));
                }
                        arr[i] = (char*)malloc(sizeof(char)*(strlen(tempstring) + 1));
                        strcpy(arr[i], tempstring);
        }
        for(i = 0; i< 6; i++)
        {
                printf(" %d - %s\n", i, arr[i]);
        }
        freestrmemory(arr, 5);
        return 0;
}
void freestrmemory(char** arr, int length)
{
        int i;
        for( i = 0; i<=length; i++)
        {
                free(arr[i]);
        }
        free(arr);
}
Insert data
EGRET
Insert data
IBIS
Insert data
MYNA
Insert data
IORA
Insert data
MUNIA
Insert data
BULBUL
0 – EGRET
1 – IBIS
2 – MYNA
3 – IORA
4 – MUNIA
5 – BULBUL
```

在上述情况下释放内存有点棘手。以下是释放内存时需要遵循的一些基本步骤。

1.  遍历数组的每一行。
    1.  在访问每一行时，释放存储该字符串的相应内存。
2.  遍历完数组后，释放存储所有字符串指针的已分配内存。

图 4-5 展示了释放步骤是如何进行的。如上所述，首先对索引进行遍历，在遍历每个索引时，我们需要释放相应的数组。在图中，此步骤用虚线表示。此步骤完成后，需要释放所有索引的内存区域。在图中，此步骤用粗体椭圆形状表示。

![9781430259114_Fig04-05.jpg](img/9781430259114_Fig04-05.jpg)

图 4-5. 在字符串数组使用指针到指针情况下的释放步骤

### 总结

在本章中，我们介绍了指针最重要的方面之一。还有许多其他的字符串函数，例如查找子串、字符串反转、去除开头空格、去除结尾空格等，本章未涉及。读者可以尝试使用其他库函数来掌握字符串操作。

第 3 章和第 4 章重点介绍了一维数组和字符串。在下一章中，你将了解多维数组，并学习指针如何帮助操作它们。