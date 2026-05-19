# 第三章 **指针算术与一维数组**

算术运算可以对大多数变量（但不是所有变量）执行。幸运的是，这些运算也可以对指针变量执行。这是指针最重要的用途之一，除了对内存地址进行取地址和解引用之外。

这种导航是通过 C 语言提供的一些有限算术运算来实现的。

当将内存想象成连续排列的块时，自然的思维过程会指向数组数据类型，因为数组的索引也是连续排列的。指针算术的用法伴随着不同数据类型的数组出现。在本章中，你将学习指针算术的细节及其与数组的配合使用。

**数组内存布局**

数组是最基本的编程结构之一。我相信许多读者已经在他们的程序中使用过它。`数组` 的定义是相似数据类型的集合，当它在内存中布局时，它们占据连续的内存位置，可以通过它们的索引来访问。

下面是整型数组的内存转储，它指定了数组名称 `a` 以及索引、其内存位置和该位置的值。

数组名称 – 内存地址 – 值：

```
a[0] 4455240 0 a[1] 4455244 1 a[2] 4455248 2 a[3] 4455252 3 a[4] 4455256 4
a[5] 4455260 5 a[6] 4455264 6 a[7] 4455268 7 a[8] 4455272 8
a[9] 4455276 9 a[10] 4455280 10 a[11] 4455284 11 a[12] 4455288 12
a[13] 4455292 13 a[14] 4455296 14 a[15] 4455300 15 a[16] 4455304 16
a[17] 4455308 17 a[18] 4455312 18 a[19] 4455316 19 a[20] 4455320 20
a[21] 4455324 21 a[22] 4455328 22 a[23] 4455332 23 a[24] 4455336 24
a[25] 4455340 25 a[26] 4455344 26 a[27] 4455348 27 a[28] 4455352 28
a[29] 4455356 29 a[30] 4455360 30 a[31] 4455364 31
```

下面的代码展示了上面显示的内存转储。

***源代码*** Ptr1.c

```
#include <stdio.h>
int main()
{
        int iArray[32];
        int i;
        for(i = 0; i<32; i++)
        {
                 iArray[i] = i;
        }
        for(i = 0; i<32; i++)
        {
                 printf("a[%d] %u %d ",i, &iArray[i], iArray[i]);
                 if((i%4 == 0) && (i != 0))
                          printf("\n");
        }
        getch();
}
```

如果仔细分析上面显示的内存转储，你可以看到每个相邻的数组索引共享连续的内存位置。例如，第 0 个数组索引 a[0] 的内存位置是 4455240，第一个数组索引 a[1] 共享下一个相邻的内存位置 4455244，依此类推。

如果我们用后一个连续内存位置减去前一个（&a[1] - &a[0] = 4），我们得到结果 4。我们得到值 4 是因为一个整型在内存中占用 1 个字（32 位/4 字节）的大小。因此，变量 a[0] 被放置在从地址 4455240 到 4455243 的内存中。

类似地，下一个索引 a[1] 被放置在下一个可用内存位置 4455244 到 4455247 中。

下面显示了带有十六进制表示的等效内存转储：

![9781430259114_unFig03-01.jpg](img/9781430259114_unFig03-01.jpg)

上面高亮显示的圆圈指向数组的 a[1] 索引，位于地址 0x0043FB4C，该地址从数组索引起始位置之后的第四个字节开始，该地址处的值是 1。如果你仔细检查，可以发现值 1 (0x0001) 是如何存储在该位置的。这里使用的格式称为 `小端序`。

**字节序**

*字节序* 描述了数据在内存中存储的格式/布局。加载/存储指令从内存读取数据，并在对数据执行一些指令后，将数据从寄存器写回内存。



在存储和加载数据时，CPU 必须关注硬件所遵循的底层格式的字节序。

字节序分为两种：`big`（大端序）和 `little`（小端序）。一个字的大小为 4 字节/32 位。假设我们打算将值 0x1234 存储到一个变量中。下面你将看到这个特定值在两种情况下是如何存储的。

如下所示，对于 0x1234，我们有 4 个字节的位置（1, 2, 3, 4）。在**大端序**的情况下，最高有效字节存储在第一个可用位置，然后次高有效字节存储在下一个可用位置，依此类推。

![9781430259114_unFig03-02.jpg](img/9781430259114_unFig03-02.jpg)

大端序

在**小端序**的情况下，最低有效字节存储在第一个可用位置，然后次低有效字节存储在下一个可用位置，依此类推。

![9781430259114_unFig03-03.jpg](img/9781430259114_unFig03-03.jpg)

小端序

分析以下程序的输出，以更好地理解字节序的概念。

***源代码*** Ptr2.c

```
#include <stdio.h>
#define BIG_ENDIAN 0
#define LITTLE_ENDIAN 1
int endian()
{
        short int word = 0x0001;
        char *byte = (char *) &word;
        return (byte[0] ? LITTLE_ENDIAN : BIG_ENDIAN);
}
int main(int argc, char* argv[])
{
        int value;
        value = endian();
        if (value == 1)
                printf("The machine is Little Endian\n");
        else
                printf("The machine is Big Endian\n");
        return 0;
}
```

指针算术运算

本节介绍指针算术运算的概念，这将是理解指针功能的重要基石之一。

可用于执行指针算术运算的运算符如下：

```
+ +
- -
-
+
```

请注意，除法（/）和乘法（*）运算符在此处不允许使用。

如第一节所述，数组在内存中是连续排列的。每个数组元素连续驻留在内存块中，可以通过数组索引访问。请参考下图来直观理解指针算术运算的概念。

![9781430259114_unFig03-04.jpg](img/9781430259114_unFig03-04.jpg)

由于每个索引位置都是一个内存地址，保存着某种数据类型的值，我们可以创建一个相似数据类型的指针变量来指向特定的索引。

例如，int arr[10]; // 整数类型的数组，可以容纳 10 个整数。

```
         int* ptr; // 一个指向整数的指针
         ptr = arr; // 这将指向数组元素的第一个索引。
```

指针加法

+ 运算符用于执行加法。考虑上图，指针变量 `ptr` 指向位置 0x8000 处数组的第 0 个索引。我们可以通过以下方式执行指针加法：

```
ptr = ptr + 1;
```

这行代码使变量 `ptr` 指向下一个整数位置 0x8004。这种对指针的算术运算是一种特殊类型。通常，人们会期望根据常规加法规则，加法后 `ptr` 变量的值变为 0x8001。但是，在指针算术运算的情况下，对指针变量的任何加法都会使指针变量指向表达式中数值的地址，该地址通过将数值与数据类型的大小相乘来计算。在上面的例子中，我们处理的是数组和一个整数指针。每个整数变量在内存中占用四个字节。

![9781430259114_unFig03-05.jpg](img/9781430259114_unFig03-05.jpg)

每当指针变量指向一个数据类型时，它总是指向该数据类型在内存地址中第一个字节的位置。

并且，每当指针变量增加一时，它将指向下一个整数的位置（即，它会跳转到下一个整数的起始位置，在此例中是向前四个字节，而不是下一个字节的位置）。



***源代码*** Ptr3.c

```
#include <stdio.h>
int main(int argc, char* argv[])
{
         int i = 0;
         int data = 9;
         int *iptr;
         char *cptr;
         iptr = &data;
         cptr = (char*)&data;
         printf("value of data = %d hex value = %x\n", data, data);
         printf("Address of data = %p\n", &data);
         printf("Integer pointer pointing at %p\n", iptr);
         printf("Character pointer pointing at %p\n", cptr);
         printf("Printing address of all the four bytes of variable int data\n");
         for(i = 0;i<4;i++)
         {
         printf("address = %p value = %x\n",cptr, *cptr);
         cptr++;
         }
         return 0;
         }
```

输出：

```
value of data = 9 hex value = 9
Address of data = 0039FAD8
Integer pointer pointing at 0039FAD8
Character pointer pointing at 0039FAD8
Printing address of all the four bytes of variable int data
address = 0039FAD8 value = 9
address = 0039FAD9 value = 0
address = 0039FADA value = 0
address = 0039FADB
value = 0
```

从上面的输出可以很容易地看出，值为 9 的整型变量 `data` 跨越了四个字节，起始地址为 0x0039FAD8，结束地址为 0X0039FADB。这里使用 `char` 指针来演示这一事实。

那么，是什么让指针变量从当前位置跳转到第四个字节，而不是跳转到下一个紧邻的字节位置呢？

让我们检查以下语句对应的汇编器输出：

*   a) Ptr = Ptr + 1;

汇编器输出：

```
    mov     eax, DWORD PTR _Ptr$[ebp]
    add     eax, 4
    mov     DWORD PTR _Ptr$[ebp], eax
    ```

由于该语句试图递增指针变量的值，使其指向相邻的整型变量，汇编器输出的第二行 `add eax, 4` 表明指针被加上了值 4，这就是它指向下一个第四个字节的原因。

*   b) Ptr = Ptr + 2;

汇编器输出：

```
    mov     eax, DWORD PTR _Ptr$[ebp]
    add     eax, 8
    mov     DWORD PTR _Ptr$[ebp], eax
    ```

同样，`add eax, 8` 表明指针被加上了值 8，而不是 2。编译器在指针算术运算期间执行以下转换：

```
<指针变量> = <指针变量> + <增量值>
```

转换为

```
<指针变量> = <指针变量> + <指针变量数据类型的大小> * <增量值>
```

![image](img/sq.jpg) **注意**  向指针变量添加偏移量是完全合法的操作，但将一个指针变量添加到另一个指针变量是不允许的。

```
Ptr1 = Ptr1 + Ptr2; // 非法
```

指针减法

- 运算符用于执行减法。考虑下图，其中指针变量 `ptr` 指向数组的第一个索引，位置为 0x8004；我们可以如图所示执行指针减法。

![9781430259114_unFig03-06.jpg](img/9781430259114_unFig03-06.jpg)

`ptr = ptr -1` 这行代码使变量 `ptr` 指向前一个整型位置 0x8000。

汇编器输出：

```
        mov     eax, DWORD PTR _iptr$[ebp]
        sub     eax, 4
        mov     DWORD PTR _iptr$[ebp], eax
```

由于该语句试图将其递减到相邻的整型变量，汇编器输出的第二行 `sub eax, 4` 表明指针被减去了值 4，这就是它指向前一个第 4 个字节（0x8000）的原因。

编译器在指针算术运算期间执行以下转换。

```
<指针变量> = <指针变量> - <递减值>
```

转换为

```
<指针变量> = <指针变量> - <指针变量数据类型的大小> * <递减值>
```

两个指针变量相减

考虑以下代码片段：

***源代码*** Ptr4.c

```
int main(int argc, char* argv[])
{
        int data[4] = {1,2,3,4};
        int *iptr1;
        int *iptr2;
        int val;
        iptr1 = &data[0];
        iptr2 = &data[1];
        val = iptr2 - iptr1;
        printf("Distance between the two addresses = %d\n", val);
        return 0;
}
```

输出：



两个地址之间的距离 = 1

当两个指针变量指向数组中连续内存地址的不同位置，然后它们相减时，差值表示这两个指针变量之间的元素个数。

在上面的代码片段中，`int* ptr1` 指向第 0 个索引，`int* ptr2` 指向第一个索引。当这两个变量相减时，结果为 1，因为这两个连续位置之间只有一个元素。

比较两个指针变量

考虑以下代码片段：

***源代码*** Ptr5.c

```
#include <stdio.h>
int main(int argc, char* argv[])
{
        int data[4] = {1,2,3,4};
        int *iptr1;
        int *iptr2;
        iptr1 = &data[0];
        iptr2 = &data[1];
        if(iptr1 == iptr2)
                  printf("Address of iptr1 is equal to address of iptr2\n);
        if(iptr1 > iptr2)
                  printf("Address of iptr1 is greater than address of iptr2\n”);
        else
                  printf("Address of iptr1 is smaller than address of iptr2\n");
        return 0;
}
```

如上所示，指针变量可以进行相等性和不等性测试。

探索数组

为了理解指针和数组之间的用法和关联，我们需要探索一些与数组变量相关的典型语法含义。

重申一下，数组是一组连续的内存位置，用于存储其定义中指定的数据类型值。

```
int arr_var[100];
```

要访问数组中的单个数据元素，我们使用下标表示法，如下所示：

```
数组名 [下标] / arr_var [ i ]。
```

数组的变量名等同于该数组第 0 个位置的地址。因此我们可以说下面的表达式是等价的，并且产生相同的结果：数组第 0 个索引的地址。

```
arr_var ≈ &arr_var [ 0 ]
```

如果我们用偏移量递增它，就可以遍历该数组中数据元素的连续地址，如下所示：

```
arr_var + 1 // 第 1 个索引的地址
arr_var + 2 // 第 2 个索引位置的地址
```

概括来说，我们可以说

```
arr_var + 偏移量 ≈ &arr_var [ 偏移量 ]   表达式表示地址
```

并且

```
*( arr_var + 偏移量 ) ≈ arr_var[ 偏移量 ]   表达式表示值
```

***源代码*** Ptr6.c

```
#include <stdio.h>
int main(int argc, char* argv[])
{
        int arr[4] = {1,2,3,4};
        printf("Address of 0th index = %p\n", arr);
        printf("Address of 0th index = %p\n", &arr[0]);
        return 0;
}
```

输出：

```
Address of 0th index = 003AFAAC
Address of 0th index = 003AFAAC
```

如你所见，数组变量的名称就像一个指向数组第 0 个索引的指针。如果我们添加偏移量，它的行为就像一个指针变量。

***源代码*** Ptr7.c

```
#include <stdio.h>
int main(int argc, char* argv[])
{
        int arr[4] = {1,2,3,4};
        int *iptr;
        iptr = &arr[0] + 2; //指向第 2 个元素
        printf("Address of 2nd index = %p\n", iptr);
        iptr = &arr[2]; //指向第 2 个元素
        printf("Address of 2nd index = %p\n", iptr);
        return 0;
}
```

输出：

```
Address of second index = 003CF83C
Address of second index = 003CF83C
```

请注意，`arr_var[ i ]` 是数组变量第 i 个位置的元素。因此 `*( arr_var + i )` 将为我们提供与前一个表达式相同的元素，即第 i 个索引处的元素。

***源代码*** Ptr8.c

```
#include <stdio.h>
int main(int argc, char* argv[])
{
        int arr[4] = {1,2,3,4};
        printf("Address of 0th index = %p\n", arr);
        printf("Address of 0th index = %p\n", &arr[0]);
        return 0;
}
```

输出：

```
Address of 0th index = 003AFAAC
Address of 0th index = 003AFAAC
Value at 0th index = 1
Value at 0th index = 1
```

![image](img/sq.jpg) **注意**  尽管数组变量的名称代表该数组第 0 个索引的地址，但禁止更改其值（换句话说，使其指向其他位置）。

```
int arr_var[ 5];
arr_var = arr_var + 1; // 不允许，因为此表达式试图通过数组名将指针位置移动到下一个整数变量的地址。
arr_var ++; // 非法语句，因为它试图更改数组变量的起始地址
```

动态数组

在某些情况下，我们在定义数组时不知道需要存储的元素数量。在运行时，这些元素的数量可能会增加或减少。因此，如果程序员打算将这些元素存储在数组中，那么数组需要是动态的，以便其大小可以在运行时更改。

你已经了解了如何声明数组：

```
int arr_stat[10];
```

这种声明确保数组的大小在编译时已知，这本质上可以称为静态的。这种数组的大小不能在运行时更改。

指针可以帮助我们操作内存区域并实现所需的行为，以便根据需要增加或减少内存。为了实现这一点，我们使用指针和堆。`malloc()` 函数调用帮助我们在堆中分配内存。让我们通过一个小代码片段来可视化按需内存需求的场景。

需求：当用户插入数据时，内存大小会相应调整，数据元素应正确存储。当用户删除数据时，内存应被释放。

初始假设：没有数据需要存储。

***源代码*** Ptr9.c

```
#include <stdio.h>
#include <malloc.h>
int *ptr = NULL;
static int count = 0;
void insert(int data)
{
#1      if(ptr == NULL)
#2      {
#3              ptr = (int*)malloc(sizeof(int)); //从堆中为第一个数据分配空间
#4              ptr[0] = data; //使用数组表示法访问内存地址以存储数据
#5      }
#6      else
#7      {
#8              ptr = (int*)realloc(ptr, sizeof(int)*(count+1)); //增加内存大小以容纳新的整数
#9              
#10             ptr[count] = data; //使用数组表示法访问内存地址以存储数据
#11      }
#12      count++;
}
void show()
{
          int i = 0;
          for(i = 0; i< count; i++)
          {
                     printf("%d\n", ptr[i]);
          }
}
int main(int argc, char* argv[])
{
          int c = 0;
          int data;
          while( c != 3 )
          {
                   printf("Insert choice\n");
                   printf("1 to insert data\n");
                   printf("2 to Show data\n");
                   printf("3 to quit data\n");
                   scanf("%d",&c);
                   if( c == 3)
                            break;
                   switch(c)
                   {
                            case 1:
                                        printf("Data = \n");
                                        scanf("%d",&data);
                                        insert(data);
                                                break;
                        case 2:
                                        printf("Data in array\n");
                                        show();
                                                break;
          }
        }
        return 0;
}
```

在上面的代码片段中，`insert(int data)` 函数（第 #1 行到第 #5 行）插入第一个元素。使用 `malloc()` 函数调用分配内存，并使指针变量 `ptr` 指向从堆返回的内存位置。在此代码中，一次只添加一个数据元素，因此特定数据只需要一个内存空间。



第 6 行到第 12 行增加了分配给新数据元素的空间。在第 8 行，调用了`realloc()`函数，该函数实际上为数据创建了新空间，该空间将由变量`ptr`指向。`realloc()`函数调用有一个额外的参数，用于增加大小。

变量`count`用于跟踪当前插入的元素数量。请注意，要分配的大小应比当前插入的元素多一个。

指针数组

指针数组的定义是，在其连续位置存储指针变量。该数组中的每个位置都将包含内存中某些数据的内存地址。

**指针数组的声明——<数据类型*> <变量名> [元素数量]**

例如：`int * arr_ptr[10] // 指向 10 个整型变量的指针`

***源代码*** Ptr10.c

```
#include <stdio.h>
int main(int argc, char* argv[])
{
        int arr[4] = {1,2,3,4};
        int* arr_ptr[4];
        int i;
        for(i = 0; i<4; i++)
        {
                    arr_ptr[i] = arr + i;
        }
        printf("Address of (arr) array element\n");
        for(i = 0; i<4; i++)
        {
                    printf("Address of %d index = %p\n",i, arr + i);
        }
        printf("Value of (arr_ptr) array of pointer element \n");
        for(i = 0; i<4; i++)
        {
                    printf("Value of %d index = %p\n",i, arr_ptr[i]);
        }
        return 0;
}
```

输出：

```
Address of (arr) array element
Address of 0 index = 003CFD64
Address of 1 index = 003CFD68
Address of 2 index = 003CFD6C
Address of 3 index = 003CFD70
Value of (arr_ptr) array of pointer element
Value of 0 index = 003CFD64
Value of 1 index = 003CFD68
Value of 2 index = 003CFD6C
Value of 3 index = 003CFD70
```

如果我们分析上面的输出，指针数组`arr_ptr`包含了数组`arr`每个元素的地址。

![9781430259114_unFig03-07.jpg](img/9781430259114_unFig03-07.jpg)

指向数组的指针

根据定义，它是一个指向数组的指针变量。

**指向数组的指针的声明——<数据类型> ( * <变量名> ) [元素数量]**

`int ( * ptr2arr ) [ 4]; // 它是一个指向包含 4 个整数的数组的指针`

像任何其他指针变量一样，它一次只能指向一个位置。

***源代码*** Ptr11.c

```
#include <stdio.h>
int main(int argc, char* argv[])
{
        int arr[4] = {1,2,3,4};
        int (* ptr2arr)[4];
        int i;
        int *ptr = arr;
        ptr2arr = &arr;
        for(i = 0; i<4; i++)
        {
        printf("address of array = %p\n", arr + i);
        }
        printf("Value at = %d\n",*(ptr2arr[0] + 1));
        for(i = 0; i<4; i++)
        {
        printf("Value at %p = %d\n",(ptr2arr[0] + i),*(ptr2arr[0] + i));
        }
        return 0;
}
```

输出：

```
address of array = 001BFB90
address of array = 001BFB94
address of array = 001BFB98
address of array = 001BFB9C
Value at 001BFB90 = 1
Value at 001BFB94 = 2
Value at 001BFB98 = 3
Value at 001BFB9C = 4
```

在上面的代码片段中，`ptr2arr`是一个指向数组的指针，它所指向的数组能够存储四个整型数据元素。

总结

本章探讨了指针运算的细节。你学习了指针运算如何帮助遍历数组索引。后续章节将展示你可以借助指针执行的不同类型的迭代，使你能够迭代和遍历动态数据结构，例如链表。

下一章将介绍指针在字符串上的使用。你将看到如何使用指针来操作字符串值。

