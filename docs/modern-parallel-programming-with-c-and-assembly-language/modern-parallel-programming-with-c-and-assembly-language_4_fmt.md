# 4. AVX2 C++ 编程：第一部分

在第 2 章中，你学习了如何使用 AVX C++ SIMD 内联函数，使用 128 位宽的操作数执行打包整数算术和其他数据操作。在本章中，你将学习如何利用 AVX2 使用 256 位宽的打包整数操作数执行类似的操作。第 4 章分为两个部分。第一部分重点介绍 SIMD 整数算术、解包和打包以及大小提升。第二部分包含源代码示例，说明了额外的图像处理技术，包括像素裁剪、RGB 到灰度转换和阈值处理。

本章及接下来两章中的源代码示例需要支持 AVX2 的处理器和操作系统。你可以使用附录 B 中列出的一个免费实用程序来确保你的计算机满足此要求。

## 整数算术

在本节中，你将学习如何使用 256 位宽的 SIMD 操作数执行基本的打包整数算术和其他数据操作。第一个源代码示例详细说明了打包整数加法和减法。接下来是一个说明整数解包和打包的源代码示例。最后一个源代码示例解释了打包整数大小提升。

### 加法和减法

清单 4-1 显示了示例 Ch04_01 的源代码。此示例演示了使用 256 位宽的 SIMD 操作数进行打包整数加法和减法。

```
//------------------------------------------------
//               Ch04_01.h
//------------------------------------------------
#pragma once
#include "YmmVal.h"
// Ch04_01_fcpp.cpp
extern void MathI16_Iavx2(YmmVal c[6], const YmmVal* a, const YmmVal* b);
extern void MathI32_Iavx2(YmmVal c[6], const YmmVal* a, const YmmVal* b);
//------------------------------------------------
//               Ch04_01.cpp
//------------------------------------------------
#include <iostream>
#include <iomanip>
#include "Ch04_01.h"
static void MathI16(void);
static void MathI32(void);
static const std::string c_ Line(75, '-');
int main()
{
    MathI16();
    MathI32();
    return 0;
}
static void MathI16(void)
{
    YmmVal a, b, c[6];
    const size_t w = 8;
    const char nl = '\n', sp = ' ';
    a.m_I16[0] = 10;       b.m_I16[0] = 1000;
    a.m_I16[1] = 20;       b.m_I16[1] = 2000;
    a.m_I16[2] = 3000;     b.m_I16[2] = 30;
    a.m_I16[3] = 4000;     b.m_I16[3] = 40;
    a.m_I16[4] = 30000;    b.m_I16[4] = 3000;       // 加法溢出
    a.m_I16[5] = 6000;     b.m_I16[5] = 32000;      // 加法溢出
    a.m_I16[6] = 2000;     b.m_I16[6] = -31000;     // 减法溢出
    a.m_I16[7] = 4000;     b.m_I16[7] = -30000;     // 减法溢出
    a.m_I16[8] = 4000;     b.m_I16[8] = -2500;
    a.m_I16[9] = 3600;     b.m_I16[9] = -1200;
    a.m_I16[10] = 6000;    b.m_I16[10] = 9000;
    a.m_I16[11] = -20000;  b.m_I16[11] = -20000;
    a.m_I16[12] = -25000;  b.m_I16[12] = -27000;    // 加法溢出
    a.m_I16[13] = 8000;    b.m_I16[13] = 28700;     // 加法溢出
    a.m_I16[14] = 3;       b.m_I16[14] = -32766;    // 减法溢出
    a.m_I16[15] = -15000;  b.m_I16[15] = 24000;     // 减法溢出
    MathI16_Iavx2(c, &a, &b);
    std::cout << c_ Line << "\n";
    std::cout << "Ch04_01 results (MathI16)\n";
    std::cout << c_ Line << "\n";
    for (size_t i = 0; i < 6; i++)
    {
        std::cout << "c[" << i << "]:\n";
        std::cout << "    a: " << a.toString_I16(w) << "\n";
        std::cout << "    b: " << b.toString_I16(w) << "\n";
        std::cout << "    c: " << c[i].toString_I16(w) << "\n\n";
    }
}
static void MathI32(void)
{
    YmmVal a, b, c[6];
    const size_t w = 10;
    const char nl = '\n', sp = ' ';
    a.m_I32[0] = 100;      b.m_I32[0] = 1000;
    a.m_I32[1] = 200;      b.m_I32[1] = 2000;
    a.m_I32[2] = 300000;   b.m_I32[2] = 300;
    a.m_I32[3] = 400000;   b.m_I32[3] = 400;
    a.m_I32[4] = 30000000; b.m_I32[4] = 3000000;    // 乘法溢出
    a.m_I32[5] = 20000;    b.m_I32[5] = 30;
    a.m_I32[6] = 20000;    b.m_I32[6] = -10000;
    a.m_I32[7] = -2000000; b.m_I32[7] = -3000000;
    MathI32_Iavx2(c, &a, &b);
    std::cout << c_ Line << "\n";
    std::cout << "Ch04_01 results (MathI32)\n";
    std::cout << c_ Line << "\n";
    for (size_t i = 0; i < 6; i++)
    {
        std::cout << "c[" << i << "]:\n";
        std::cout << "    a: " << a.toString_I32(w) << "\n";
        std::cout << "    b: " << b.toString_I32(w) << "\n";
        std::cout << "    c: " << c[i].toString_I32(w) << "\n\n";
    }
}
清单 4-1
示例 Ch04_01
```

清单 4-1 以 C++头文件`Ch04_01.h`开头。该文件包含了本例所需的函数声明。请注意，`Ch04_01.h`中声明的函数使用了`YmmVal`结构体。如第 3 章所述，`YmmVal`结构体包含一个简单的 C++联合体，其成员对应于 256 位宽的 x86-AVX 操作数的打包数据类型。清单 4-1 中的下一个文件是`Ch04_01.cpp`。该文件包含两个函数，分别名为`MathI16()`和`MathI32()`。这些函数为 SIMD 计算函数`MathI16_Iavx2()`和`Math32_Iavx2()`初始化测试用例。它们还格式化结果并将其输出到`std::cout`。

清单 4-1 中的最后一个文件`Ch04_02_fcpp.cpp`，以函数`MathI16_Iavx2()`的定义开始。该函数通过调用`_mm256_load_si256()`来初始化`a_vals`，从而开始执行。请注意，`a_vals`被声明为`__m256i`类型，这是一种 256 位宽的 C++ SIMD 打包整数内部数据类型。函数`MathI16_Iavx2()`随后使用另一个`_mm256_load_si256()`调用来初始化`b_vals`。请注意，函数`_mm256_load_si256()`要求其源操作数在 32 字节边界上正确对齐。

`MathI16_Iavx2()`中的下一个代码块包含 C++ SIMD 内部函数调用，这些调用使用 16 位有符号整数元素执行打包算术计算。函数`_mm256_add_epi16()`和`_mm256_adds_epi16()`分别使用回绕算术和饱和算术执行打包整数加法。接下来的两个函数调用`_mm256_sub_epi16()`和`_mm256_subs_epi16()`执行打包整数减法。最后两个函数调用`_mm256_min_epi16()`和`_mm256_max_epi16()`执行打包的最小值和最大值比较。在算术计算之后，`MathI16_Iavx2()`使用一系列`_mm256_store_si256()`调用来保存结果。与函数`_mm256_load_si256()`一样，函数`_mm256_store_si256()`要求指定的目标操作数在 32 字节边界上对齐。

函数`MathI32_Iavx2()`演示了如何使用 C++ SIMD 内部函数对打包的 32 位有符号整数执行算术运算。C++ SIMD 内部函数`_mm256_add_epi32()`、`_mm256_sub_epi32()`和`_mm256_mullo_epi32()`是您在源代码示例 Ch02_01、Ch02_02 和 Ch02_03 中看到的内部函数的 256 位对应版本。C++ SIMD 内部函数`_mm256_sllv_epi32()`使用`b_vals`中对应元素位置指定的位数，对`a_vals`中的每个 32 位元素进行左移，如图 4-1 所示。图 4-1 还展示了随后函数调用`_mm256_srav_epi32()`的执行，该函数使用`b_vals`中指定的位数对`a_vals`中的元素执行算术右移。`MathI32_Iavx2()`中的最后一个算术计算是由 C++ SIMD 内部函数`_mm256_abs_epi32()`执行的打包绝对值运算。

![图 4-1：使用`_mm256_sllv_epi32()`和`_mm256_srav_epi32()`进行打包 32 位整数移位](img/519226_1_En_4_Fig1_HTML.png)

在算术计算之后，`MathI32_Iavx2()`使用一系列`_mm256_store_si256()`调用来保存结果。以下是源代码示例 Ch04_01 的结果：

```
Results for MathI16_Iavx2
i        a        b      add     adds      sub     subs      min      max

0       10     1000     1010     1010     -990     -990       10     1000
1       20     2000     2020     2020    -1980    -1980       20     2000
2     3000       30     3030     3030     2970     2970       30     3000
3     4000       40     4040     4040     3960     3960       40     4000
4    30000     3000   -32536    32767    27000    27000     3000    30000
5     6000    32000   -27536    32767   -26000   -26000     6000    32000
6     2000   -31000   -29000   -29000   -32536    32767   -31000     2000
7     4000   -30000   -26000   -26000   -31536    32767   -30000     4000
8     4000    -2500     1500     1500     6500     6500    -2500     4000
9     3600    -1200     2400     2400     4800     4800    -1200     3600
10     6000     9000    15000    15000    -3000    -3000     6000     9000
11   -20000   -20000    25536   -32768        0        0   -20000   -20000
12   -25000   -27000    13536   -32768     2000     2000   -27000   -25000
13     8000    28700   -28836    32767   -20700   -20700     8000    28700
14        3   -32766   -32763   -32763   -32767    32767   -32766        3
15   -15000    24000     9000     9000    26536   -32768   -15000    24000
Results for MathI32_Iavx2
i        a        b      add      sub     mull      sll      sra      abs

0       64        4       68       60      256     1024        4       64
1     1024        5     1029     1019     5120    32768       32     1024
2    -2048        2    -2046    -2050    -4096    -8192     -512     2048
3     8192        5     8197     8187    40960   262144      256     8192
4     -256        8     -248     -264    -2048   -65536       -1      256
5    12288        7    12295    12281    86016  1572864       96    12288
6       16        3       19       13       48      128        2       16
7     -512        6     -506     -518    -3072   -32768       -8      512
```

示例 Ch04_01 中演示的大多数 C++ SIMD 内部函数都有变体形式，可用于不同的整数元素大小。这些函数列在本章末尾的总结部分。

### 解包与打包

下一个源代码示例名为 Ch04_02。该示例演示了使用 256 位宽 SIMD 整数操作数进行解包和打包操作。解包和打包操作通常用于对 SIMD 整数操作数的元素进行尺寸提升或尺寸缩减。

# 示例 Ch04_02

## 列表 4-2

```cpp
//------------------------------------------------
//               Ch04_02.h
//------------------------------------------------
#pragma once
#include "YmmVal.h"
// Ch04_02_fcpp.cpp
extern void UnpackU32_U64_Iavx2(YmmVal c[2], const YmmVal* a, const YmmVal* b);
extern void PackI32_I16_Iavx2(YmmVal* c, const YmmVal* a, const YmmVal* b);
//------------------------------------------------
//               Ch04_02.cpp
//------------------------------------------------
#include <iostream>
#include <string>
#include "Ch04_02.h"

static void UnpackU32_U64(void);
static void PackI32_I16(void);

static const std::string c_Line(82, '-');

int main()
{
    UnpackU32_U64();
    PackI32_I16();
    return 0;
}

static void UnpackU32_U64(void)
{
    YmmVal a, b, c[2];
    const char nl = '\n';

    a.m_U32[0] = 0x00000000;  b.m_U32[0] = 0x88888888;
    a.m_U32[1] = 0x11111111;  b.m_U32[1] = 0x99999999;
    a.m_U32[2] = 0x22222222;  b.m_U32[2] = 0xaaaaaaaa;
    a.m_U32[3] = 0x33333333;  b.m_U32[3] = 0xbbbbbbbb;
    a.m_U32[4] = 0x44444444;  b.m_U32[4] = 0xcccccccc;
    a.m_U32[5] = 0x55555555;  b.m_U32[5] = 0xdddddddd;
    a.m_U32[6] = 0x66666666;  b.m_U32[6] = 0xeeeeeeee;
    a.m_U32[7] = 0x77777777;  b.m_U32[7] = 0xffffffff;

    UnpackU32_U64_Iavx2(c, &a, &b);

    std::cout << c_Line << nl;
    std::cout << "Results for UnpackU32_U64()" << nl;

    for (int i = 0; i < 2; i++)
    {
        std::cout << "  c[" << i << "]";
        for (int j = 0; j < 8; j++)
            std::cout << " " << c[i].m_U64[j];
        std::cout << nl;
    }

    std::cout << nl;
}

static void PackI32_I16(void)
{
    YmmVal a, b, c;
    const char nl = '\n';

    a.m_I32[0] = 100;     b.m_I32[0] =  32000;
    a.m_I32[1] = 200;     b.m_I32[1] =  32000;
    a.m_I32[2] = 300;     b.m_I32[2] = -32000;
    a.m_I32[3] = 400;     b.m_I32[3] = -32000;
    a.m_I32[4] = 10000;   b.m_I32[4] =  32000;
    a.m_I32[5] = 20000;   b.m_I32[5] =  32000;
    a.m_I32[6] = -30000;  b.m_I32[6] = -32000;
    a.m_I32[7] = -40000;  b.m_I32[7] = -32000;

    PackI32_I16_Iavx2(&c, &a, &b);

    std::cout << c_Line << nl;
    std::cout << "Results for PackI32_I16()" << nl;

    std::cout << "  c.m_I16[0..7]:  ";
    for (int j = 0; j < 8; j++)
        std::cout << c.m_I16[j] << " ";
    std::cout << nl;

    std::cout << "  c.m_I16[8..15]: ";
    for (int j = 8; j < 16; j++)
        std::cout << c.m_I16[j] << " ";
    std::cout << nl << nl;
}
```

## 列表 4-2 的实现

```cpp
#include "Ch04_02.h"

void UnpackU32_U64_Iavx2(YmmVal c[2], const YmmVal* a, const YmmVal* b)
{
    __m256i a_vals = _mm256_load_si256((__m256i*)a);
    __m256i b_vals = _mm256_load_si256((__m256i*)b);

    __m256i c_vals0 = _mm256_unpacklo_epi32(a_vals, b_vals);
    __m256i c_vals1 = _mm256_unpackhi_epi32(a_vals, b_vals);

    _mm256_store_si256((__m256i*)&c[0], c_vals0);
    _mm256_store_si256((__m256i*)&c[1], c_vals1);
}

void PackI32_I16_Iavx2(YmmVal* c, const YmmVal* a, const YmmVal* b)
{
    __m256i a_vals = _mm256_load_si256((__m256i*)a);
    __m256i b_vals = _mm256_load_si256((__m256i*)b);

    __m256i c_vals = _mm256_packs_epi32(a_vals, b_vals);

    _mm256_store_si256((__m256i*)c, c_vals);
}
```

在列表 4-2 中，函数 `UnpackU32_U64()` 首先初始化 `YmmVal` 变量 `a` 和 `b`。然后它调用 SIMD 计算函数 `UnpackU32_U64_Iavx2()`，该函数使用 `a` 和 `b` 的 32 位整数元素执行 SIMD 解包操作。随后的函数 `PackI32_I16()` 初始化两个 `YmmVal` 变量，然后调用 `PackI32_I64_Iavx2()` 来执行 32 位到 16 位整数的打包操作。

列表 4-2 中还展示了函数 `UnpackU32_U64_Iavx2()`。该函数首先执行两次 `_mm256_load_si256()` 调用来初始化 `__m256i` 对象 `a_vals` 和 `b_vals`。然后它使用 C++ SIMD 内联函数 `_mm256_unpacklo_epi32()` 和 `_mm256_unpackhi_epi32()` 来交错排列 `a_vals` 和 `b_vals` 的 32 位宽元素，如图 4-2 所示。请注意，在该图中，C++ SIMD 内联函数 `_mm256_unpacklo_epi32()` 和 `_mm256_unpackhi_epi32()` 使用指定 256 位宽操作数的低 128 位和高 128 位分别执行独立的交错操作。256 位宽 x86-AVX 操作数的低 128 位或高 128 位称为一个通道（lane）。

![](img/519226_1_En_4_Fig2_HTML.png)

图 4-2

使用 `_mm256_unpacklo_epi32()` 和 `_mm256_unpackhi_epi32()` 进行 32 位到 64 位元素解包

列表 4-2 中的最后一个函数 `PackI32_I16_Iavx()` 演示了 C++ 内联函数 `_mm256_packs_epi32()` 的使用。函数 `_mm256_packs_epi32()` 使用有符号饱和将两个 `__m256i` 源操作数的 32 位有符号整数元素打包成一个由 16 位有符号整数组成的 `__m256i` 对象。回顾第 1 章的讨论，饱和运算常用于图像处理算法，因为它无需显式检查每个像素值是否上溢或下溢。图 4-3 更详细地说明了此操作。请注意，`_mm256_packs_epi32()` 也使用两个源操作数的低通道和高通道执行独立的打包操作。

![](img/519226_1_En_4_Fig3_HTML.png)

图 4-3

使用 `_mm256_packs_epi32()` 进行 32 位到 16 位元素打包

以下是源代码示例 Ch04_02 的结果：

## 测试结果

```
Results for UnpackU32_U64_Iavx2

a lo           00000000        11111111   |        22222222        33333333
b lo           88888888        99999999   |        AAAAAAAA        BBBBBBBB
a hi           44444444        55555555   |        66666666        77777777
b hi           CCCCCCCC        DDDDDDDD   |        EEEEEEEE        FFFFFFFF
c[0] lo qword          8888888800000000   |                9999999911111111
c[0] hi qword          CCCCCCCC44444444   |                DDDDDDDD55555555
c[1] lo qword          AAAAAAAA22222222   |                BBBBBBBB33333333
c[1] hi qword          EEEEEEEE66666666   |                FFFFFFFF77777777
Results for PackI32_I16_Iavx2

a lo               10         -200000   |          300000           -4000
a hi             9000           80000   |             200          -32769
b lo            32768            6500   |           42000          -68000
b hi            25000          500000   |           -7000           12500
c lo       10  -32768   32767   -4000   |   32767    6500   32767  -32768
c hi     9000   32767     200  -32768   |   25000   32767   -7000   12500
```

## 尺寸提升

在第 2 章中，你学习了如何使用 C++ SIMD 内联函数`_mm_unpacklo_epi8()`和`_mm_unpackhi_epi8()`对压缩整数进行尺寸提升（参见示例`Ch02_07`）。本节中的源代码示例（如代码清单 4-3 所示）重点介绍了另外几个也能对压缩整数操作数进行尺寸提升的 AVX2 C++ SIMD 内联函数。

## 代码清单 4-3
### 示例 Ch04_03

```cpp
//------------------------------------------------
//               Ch04_03.h
//------------------------------------------------
#pragma once
#include "YmmVal.h"
// Ch04_03_fcpp.cpp
extern void ZeroExtU8_U16_Iavx2(YmmVal c[2], YmmVal* a);
extern void ZeroExtU8_U32_Iavx2(YmmVal c[4], YmmVal* a);
extern void SignExtI16_I32_Iavx2(YmmVal c[2], YmmVal* a);
extern void SignExtI16_I64_Iavx2(YmmVal c[4], YmmVal* a);
//------------------------------------------------
//               Ch04_03.cpp
//------------------------------------------------
#include 
#include 
#include 
#include "Ch04_03.h"
static void ZeroExtU8_U16(void);
static void ZeroExtU8_U32(void);
static void SignExtI16_I32(void);
static void SignExtI16_I64(void);
static const std::string c_Line(80, '-');
int main()
{
ZeroExtU8_U16();
ZeroExtU8_U32();
SignExtI16_I32();
SignExtI16_I64();
}
static void ZeroExtU8_U16(void)
{
YmmVal a, c[2];
const char nl = '\n';
for (size_t i = 0; i 
#include "Ch04_03.h"
void ZeroExtU8_U16_Iavx2(YmmVal c[2], YmmVal* a)
{
__m128i a_vals_u8_lo = _mm_load_si128((__m128i*)&a->m_U8[0]);
__m128i a_vals_u8_hi = _mm_load_si128((__m128i*)&a->m_U8[16]);
__m256i c_vals_u16_lo = _mm256_cvtepu8_epi16(a_vals_u8_lo);
__m256i c_vals_u16_hi = _mm256_cvtepu8_epi16(a_vals_u8_hi);
_mm256_store_si256((__m256i*)&c[0], c_vals_u16_lo);
_mm256_store_si256((__m256i*)&c[1], c_vals_u16_hi);
}
void ZeroExtU8_U32_Iavx2(YmmVal c[4], YmmVal* a)
{
__m128i a_vals_u8_0 = _mm_loadl_epi64((__m128i*)&a->m_U8[0]);
__m128i a_vals_u8_1 = _mm_loadl_epi64((__m128i*)&a->m_U8[8]);
__m128i a_vals_u8_2 = _mm_loadl_epi64((__m128i*)&a->m_U8[16]);
__m128i a_vals_u8_3 = _mm_loadl_epi64((__m128i*)&a->m_U8[24]);
__m256i c_vals_u32_0 = _mm256_cvtepu8_epi32(a_vals_u8_0);
__m256i c_vals_u32_1 = _mm256_cvtepu8_epi32(a_vals_u8_1);
__m256i c_vals_u32_2 = _mm256_cvtepu8_epi32(a_vals_u8_2);
__m256i c_vals_u32_3 = _mm256_cvtepu8_epi32(a_vals_u8_3);
_mm256_store_si256((__m256i*)&c[0], c_vals_u32_0);
_mm256_store_si256((__m256i*)&c[1], c_vals_u32_1);
_mm256_store_si256((__m256i*)&c[2], c_vals_u32_2);
_mm256_store_si256((__m256i*)&c[3], c_vals_u32_3);
}
void SignExtI16_I32_Iavx2(YmmVal c[2], YmmVal* a)
{
__m128i a_vals_i16_lo = _mm_load_si128((__m128i*)&a->m_I16[0]);
__m128i a_vals_i16_hi = _mm_load_si128((__m128i*)&a->m_I16[8]);
__m256i c_vals_i32_lo = _mm256_cvtepi16_epi32(a_vals_i16_lo);
__m256i c_vals_i32_hi = _mm256_cvtepi16_epi32(a_vals_i16_hi);
_mm256_store_si256((__m256i*)&c[0], c_vals_i32_lo);
_mm256_store_si256((__m256i*)&c[1], c_vals_i32_hi);
}
void SignExtI16_I64_Iavx2(YmmVal c[4], YmmVal* a)
{
__m128i a_vals_i16_0 = _mm_loadl_epi64((__m128i*)&a->m_I16[0]);
__m128i a_vals_i16_1 = _mm_loadl_epi64((__m128i*)&a->m_I16[4]);
__m128i a_vals_i16_2 = _mm_loadl_epi64((__m128i*)&a->m_I16[8]);
__m128i a_vals_i16_3 = _mm_loadl_epi64((__m128i*)&a->m_I16[12]);
__m256i c_vals_i64_0 = _mm256_cvtepi16_epi64(a_vals_i16_0);
__m256i c_vals_i64_1 = _mm256_cvtepi16_epi64(a_vals_i16_1);
__m256i c_vals_i64_2 = _mm256_cvtepi16_epi64(a_vals_i16_2);
__m256i c_vals_i64_3 = _mm256_cvtepi16_epi64(a_vals_i16_3);
_mm256_store_si256((__m256i*)&c[0], c_vals_i64_0);
_mm256_store_si256((__m256i*)&c[1], c_vals_i64_1);
_mm256_store_si256((__m256i*)&c[2], c_vals_i64_2);
_mm256_store_si256((__m256i*)&c[3], c_vals_i64_3);
}
```

位于代码清单 4-3 顶部的文件 `Ch04_03.cpp` 包含了四个数据设置函数，分别名为 `ZeroExtU8_U16()`、`ZeroExtU8_U32()`、`SignExtI16_I32()` 和 `SignExtI16_I64()`。这些函数执行 `uint8_t` 到 `uint16_t`、`uint8_t` 到 `uint32_t`、`int16_t` 到 `int32_t` 以及 `int16_t` 到 `int64_t` 尺寸提升的数据初始化任务。它们还将 C++ SIMD 计算函数的结果格式化并输出到 `std::cout`。

文件`Ch04_03_fcpp.cpp`以函数`ZeroExtU8_U16_Iavx2()`的定义开始，该函数将一个256位宽的压缩8位无符号整数操作数尺寸提升为压缩16位无符号整数。该函数首先调用`_mm_load_si128()`，从`YmmVal`参数`a`中加载16个低阶8位整数到`a_vals_u8_lo`。函数`ZeroExtU8_U16_Iavx2()`使用另一个`_mm_load_si128()`调用，从`a`中加载16个高阶8位整数到`a_vals_u8_hi`。然后，它使用C++ SIMD内联函数`_mm256_cvtepu8_epi16()`将`a_vals_u8_lo`和`a_vals_u8_hi`中的8位无符号整数尺寸提升为16位。这些值随后分别保存到`c_vals_u16_lo`和`c_vals_u16_hi`中。请注意，`a_vals_u8_lo`和`a_vals_u8_hi`均声明为`__m128i`类型，而`c_vals_u16_lo`和`c_vals_u16_hi`声明为`__m256i`类型。

接下来的函数`ZeroExtU8_U32_Iavx2()`将一个256位宽的压缩8位无符号整数操作数尺寸提升为压缩32位无符号整数。该函数首先执行一系列四个`_mm_loadl_epi64()`调用，从`YmmVal a`中加载八个8位元素到变量`a_vals_u8_0`、`a_vals_u8_1`、`a_vals_u8_2`和`a_vals_u8_3`中。请注意，这些变量声明为`__m128i`类型，但每个`_mm_loadl_epi64()`调用将其结果存储在低64位中。函数`_mm_loadl_epi64()`还会将目标操作数的高64位设置为零；在本示例中这些值被忽略。下一个代码块使用一系列四个`_mm256_cvtepu8_epi32()`调用来执行从压缩8位到32位的尺寸提升，如图4-4所示。

![](img/519226_1_En_4_Fig4_HTML.png)

图 4-4
使用`_mm256_cvtepu8_epi32()`进行压缩8位到32位无符号整数尺寸提升

文件`Ch04_03_fcpp.cpp`中还包含函数`SignExtI16_I32_Iavx2()`和`SignExtI16_I64_Iavx2()`。函数`SignExtI16_I32_Iavx2()`使用C++内联函数`_mm256_cvtepi16_epi32()`将一个256位宽的压缩16位有符号整数操作数尺寸提升为32位。函数`SignExtI16_I64_Iavx2()`通过一系列对C++ SIMD内联函数`_mm_loadl_epi64()`和`_mm256_cvtepi16_epi16()`的调用，将一个256位宽的压缩16位有符号整数操作数尺寸提升为64位。以下是源代码示例`Ch04_03`的结果：

```
Results for `ZeroExtU8_U16_Iavx2`

```
a (0:15):    0   8  16  24  32  40  48  56 |  64  72  80  88  96 104 112 120
a (16:31): 128 136 144 152 160 168 176 184 | 192 200 208 216 224 232 240 248
c (0:7):         0       8      16      24 |     32      40      48      56
c (8:15):       64      72      80      88 |     96     104     112     120
c (16:23):     128     136     144     152 |    160     168     176     184
c (24:31):     192     200     208     216 |    224     232     240     248
```

Results for `ZeroExtU8_U32_Iavx2`

```
a (0:15):  255 247 239 231 223 215 207 199 | 191 183 175 167 159 151 143 135
a (16:31): 127 119 111 103  95  87  79  71 |  63  55  47  39  31  23  15   7
c (0:3):            255             247    |            239             231
c (4:7):            223             215    |            207             199
c (8:11):           191             183    |            175             167
c (12:15):          159             151    |            143             135
c (16:19):          127             119    |            111             103
c (20:23):           95              87    |             79              71
c (24:27):           63              55    |             47              39
c (28:31):           31              23    |             15               7
```

`SignExtI16_I32_Iavx2` 的结果

```
a (0:7):  -32768  -28768  -24768  -20768   | -16768  -12768   -8768   -4768
a (8:15):   -768    3232    7232   11232   |  15232   19232   23232   27232
c (0:3):          -32768          -28768   |         -24768          -20768
c (4:7):          -16768          -12768   |          -8768           -4768
c (8:11):           -768            3232   |           7232           11232
c (12:15):         15232           19232   |          23232           27232
```

`SignExtI16_I64_Iavx2` 的结果

```
a (0:7):  32767   28767   24767   20767   |   16767   12767    8767    4767
a (8:15):   767   -3233   -7233  -11233   |  -15233  -19233  -23233  -27233
c (0:1):                          32767   |                           28767
c (2:3):                          24767   |                           20767
c (4:5):                          16767   |                           12767
c (6:7):                           8767   |                            4767
c (8:9):                            767   |                           -3233
c (10:11):                        -7233   |                          -11233
c (12:13):                       -15233   |                          -19233
c (14:15):                       -23233   |                          -27233
```

示例 `Ch04_03` 中的 SIMD 源代码展示了一种基本的设计模式，用于对 8 位、16 位和 32 位整数（包括有符号和无符号整数）进行尺寸提升。你将在本书后面看到其他整数尺寸提升的示例。

## 图像处理

在第 2 章中，你学习了如何使用 C++ SIMD 内联函数执行一些基本的图像处理操作。本节中的源代码示例演示了使用 256 位宽 SIMD 操作数的其他图像处理技术。第一个示例说明了如何裁剪灰度图像的强度值。第二个示例解释了如何将 RGB 图像转换为灰度图像。接下来是一个执行图像阈值处理的源代码示例。最后一个示例重点介绍了无符号 8 位整数到浮点像素的转换。

如第 2 章所述，SIMD 技术非常适合多种类型的图像处理算法。此外，本节源代码示例中使用的 C++ SIMD 内联函数既适用于图像处理应用，也适用于处理大型整数数据数组或矩阵的各种算法。

### 像素裁剪

像素裁剪是一种图像处理技术，它将图像中每个像素的强度值限制在两个阈值之间。这种方法通常用于通过消除图像中极暗和极亮的像素来降低图像的动态范围。清单 4-4 中显示的源代码示例 `Ch04_04` 说明了如何使用 C++ SIMD 内联函数来裁剪 8 位灰度图像的像素。

```cpp
//------------------------------------------------
//               Ch04_04.h
//------------------------------------------------
#pragma once

#include <cstdint>
#include <cstddef>

// 像素裁剪算法的数据结构
struct ClipData
{
    uint8_t* m_PbSrc;               // 源缓冲区指针
    uint8_t* m_PbDes;               // 目标缓冲区指针
    size_t m_NumPixels;             // 像素数量
    size_t m_NumClippedPixels;      // 被裁剪的像素数量
    uint8_t m_ThreshLo;             // 低阈值
    uint8_t m_ThreshHi;             // 高阈值
};

// Ch04_04_fcpp.cpp
extern void ClipPixels_Cpp(ClipData* clip_data);
extern void ClipPixels_Iavx2(ClipData* clip_data);

// Ch04_04_misc.cpp
extern bool CheckArgs(const ClipData* clip_data);

// Ch04_04_bm.cpp
extern void ClipPixels_bm(void);

// 其他常量
const size_t c_Alignment = 32;
const int c_RngMinVal = 0;
const int c_RngMaxVal = 255;
const unsigned int c_RngSeed = 157;
const uint8_t c_ThreshLo = 10;
```

## Ch04_04_misc.cpp

const `uint8_t` c_ThreshHi = 245;
const `size_t` c_NumPixels = 8 * 1024 * 1024 + 31;
const `size_t` c_NumPixelsBM = 10000000;

#include `"Ch04_04.h"`
#include `"AlignedMem.h"`

`bool` CheckArgs(`const` `ClipData`* clip_data)
{
    if (clip_data->m_NumPixels == 0)
        return `false`;
    if (!AlignedMem::IsAligned(clip_data->m_PbSrc, c_Alignment))
        return `false`;
    if (!AlignedMem::IsAligned(clip_data->m_PbDes, c_Alignment))
        return `false`;
    return `true`;
}

## Ch04_04.cpp

#include
#include
#include
#include
#include `"Ch04_04.h"`
#include `"AlignedMem.h"`
#include `"MT.h"`

static void ClipPixels(void);

int main()
{
    try
    {
        ClipPixels();
        ClipPixels_bm();
    }
    catch (`std::exception`& ex)
    {
        std::cout << "异常发生在 Ch04_04::main() - " << ex.what() << std::endl;
    }
    return 0;
}

static void ClipPixels(void)
{
    `const` `size_t` num_pixels = c_NumPixels;
    `const` `uint8_t` thresh_lo = c_ThreshLo;
    `const` `uint8_t` thresh_hi = c_ThreshHi;
    `AlignedArray`<`uint8_t`> pb_src(num_pixels, c_Alignment);
    `AlignedArray`<`uint8_t`> pb_des0(num_pixels, c_Alignment);
    `AlignedArray`<`uint8_t`> pb_des1(num_pixels, c_Alignment);
    MT::FillArray(pb_src.Data(), num_pixels, c_RngMinVal, c_RngMaxVal, c_RngSeed);
    `ClipData` cd0, cd1;
    cd0.m_PbSrc = pb_src.Data();
    cd0.m_PbDes = pb_des0.Data();
    cd0.m_NumPixels = num_pixels;
    cd0.m_NumClippedPixels = (std::numeric_limits<`size_t`>::max)();
    cd0.m_ThreshLo = thresh_lo;
    cd0.m_ThreshHi = thresh_hi;
    cd1.m_PbSrc = pb_src.Data();
    cd1.m_PbDes = pb_des1.Data();
    cd1.m_NumPixels = num_pixels;
    cd1.m_NumClippedPixels = (std::numeric_limits<`size_t`>::max)();
    cd1.m_ThreshLo = thresh_lo;
    cd1.m_ThreshHi = thresh_hi;
    ClipPixels_Cpp(&cd0);
    ClipPixels_Iavx2(&cd1);
    std::cout << "\n 结果 ClipPixels_Cpp" << std::endl;
    std::cout << "  m_NumClippedPixels = " << cd0.m_NumClippedPixels << std::endl;
    std::cout << "\n 结果 ClipPixels_Iavx2" << std::endl;
    std::cout << "  m_NumClippedPixels = " << cd1.m_NumClippedPixels << std::endl;
}

## Ch04_04_fcpp.cpp

#include `"Ch04_04.h"`
#include `"AlignedMem.h"`

void ClipPixels_Cpp(`ClipData`* clip_data)
{
    if (!CheckArgs(clip_data))
        throw `std::runtime_error`("ClipPixels_Cpp() - CheckArgs 失败");
    `uint8_t`* pb_src = clip_data->m_PbSrc;
    `uint8_t`* pb_des = clip_data->m_PbDes;
    `size_t` num_pixels = clip_data->m_NumPixels;
    `size_t` num_clipped_pixels = 0;
    `uint8_t` thresh_lo = clip_data->m_ThreshLo;
    `uint8_t` thresh_hi = clip_data->m_ThreshHi;
    for (`size_t` i = 0; i < num_pixels; i++)
    {
        if (pb_src[i] < thresh_lo)
        {
            pb_des[i] = thresh_lo;
            num_clipped_pixels++;
        }
        else if (pb_src[i] > thresh_hi)
        {
            pb_des[i] = thresh_hi;
            num_clipped_pixels++;
        }
        else
            pb_des[i] = pb_src[i];
    }
    clip_data->m_NumClippedPixels = num_clipped_pixels;
}

void ClipPixels_Iavx2(`ClipData`* clip_data)
{
    if (!CheckArgs(clip_data))
        throw `std::runtime_error`("ClipPixels_Iavx2() - CheckArgs 失败");
    `uint8_t`* pb_src = clip_data->m_PbSrc;
    `uint8_t`* pb_des = clip_data->m_PbDes;
    `size_t` num_pixels = clip_data->m_NumPixels;
    `size_t` num_clipped_pixels = 0;
    `uint8_t` thresh_lo = clip_data->m_ThreshLo;
    `uint8_t` thresh_hi = clip_data->m_ThreshHi;
    `size_t` i = 0;
    `const` `size_t` num_simd_elements = 32;
    // 创建 thresh_lo 和 thresh_hi 的打包版本
    `__m256i` packed_thresh_lo = _mm256_set1_epi8(thresh_lo);
    `__m256i` packed_thresh_hi = _mm256_set1_epi8(thresh_hi);
    for (; num_pixels - i >= num_simd_elements; i += num_simd_elements)
    {
        `__m256i` pb_src_vals = _mm256_load_si256((__m256i*)&pb_src[i]);
        `__m256i` temp1 = _mm256_max_epu8(pb_src_vals, packed_thresh_lo);
        `__m256i` pb_des_vals = _mm256_min_epu8(temp1, packed_thresh_hi);
        _mm256_store_si256((__m256i*)&pb_des[i], pb_des_vals);

```markdown
```cpp
__m256i temp2 = _mm256_cmpeq_epi8(pb_des_vals, pb_src_vals);

unsigned int count_mask_eq = _mm256_movemask_epi8(temp2);

num_clipped_pixels += _mm_popcnt_u32(~count_mask_eq);

}

for (; i < num_pixels; i++)

{

if (pb_src[i] < thresh_lo)

{

pb_des[i] = thresh_lo;

num_clipped_pixels++;

}

else if (pb_src[i] > thresh_hi)

{

pb_des[i] = thresh_hi;

num_clipped_pixels++;

}

else

pb_des[i] = pb_src[i];

}

clip_data->m_NumClippedPixels = num_clipped_pixels;

}
```

### 清单 4-4

#### 示例 Ch04_04

清单 4-4 首先声明了一个名为 `ClipData` 的结构体。该结构体包含像素裁剪算法所使用的数据。清单 4-4 中的下一个条目是函数 `CheckArgs()`，它负责执行参数检查。文件 `Ch04_04.cpp` 包含了函数 `ClipPixels()`。该函数执行 `ClipData` 结构体的初始化。请注意，结构体成员 `m_NumClippedPixels` 被设置为 `std::numeric_limits<size_t>::max()`，以便区分错误状态和零裁剪像素的情况。该函数还会调用 SIMD 计算函数并显示结果。

源代码示例 Ch04_04 的主要计算函数位于文件 `Ch04_04_fcpp.cpp` 中。该文件中的第一个函数 `ClipPixels_Cpp()` 使用标准 C++ 语句实现了像素裁剪算法。在 for 循环执行期间，`ClipPixels_Cpp()` 会检查每个像素，看其强度值是否低于 `thresh_lo` 或高于 `thresh_hi`。如果像素强度值超出这些限制之一，则会被裁剪。请注意，`ClipPixels_Cpp()` 在每次裁剪一个像素时都会更新 `num_clipped_pixels`。此计数将用于验证两个裁剪函数的结果。

`Ch04_04_fcpp.cpp` 中的下一个函数 `ClipPixels_Iavx2()` 使用 C++ SIMD 内联函数实现了与 `ClipPixels_Cpp()` 相同的算法。在参数验证之后，函数 `ClipPixels_Iavx2()` 将 `num_simd_elements` 初始化为 32。然后，它两次调用 `_mm256_set1_epi8()` 来初始化 `thresh_lo` 和 `thresh_hi` 的打包版本。C++ SIMD 内联函数 `_mm256_set1_epi8()` 将一个 8 位整数值广播到 256 位宽 SIMD 值的每个元素位置。

`ClipPixels_Iavx2()` 中的第一个 for 循环每次迭代开始时都会调用 `_mm256_load_si256()`，从源像素缓冲区加载 32 个像素到 `pb_src_vals` 中。然后，接下来的两个调用 `_mm256_max_epu8()` 和 `_mm256_min_epu8()` 将刚加载的像素值裁剪到 `thresh_lo` 和 `thresh_hi` 范围内。随后调用 `_mm256_store_si256()` 将裁剪后的结果保存到目标像素缓冲区。

在像素存储操作之后，`ClipPixels_Iavx2()` 使用 C++ SIMD 内联函数 `_mm256_cmpeq_epi8()` 来比较裁剪前后的像素值。如果 `pb_src_vals` 和 `pb_des_vals` 中对应的元素相同（即像素未被裁剪），则该函数将 `temp2` 中的每个 8 位元素设置为 `0xFF`；否则，该元素被设置为 `0x00`。然后，下一个调用 `_mm256_movemask_epi8()` 使用 `temp2` 中每个 8 位元素的最高有效位，创建一个名为 `count_mask_eq` 的 32 位宽标量整数掩码。`temp2` 中的每个“1”位表示一个未裁剪的像素。因此，每次 for 循环迭代期间裁剪的像素数量对应于 `~count_mask_eq` 中“1”位的数量。这些位是使用 C++ 非 SIMD 内联函数 `_mm_popcnt_u32()` 计数的。

如果像素数量不是 32 的整数倍，则第二个 for 循环使用标准 C++ 语句处理任何剩余像素。以下是源代码示例 Ch04_04 的结果：

```
Results for ClipPixels_Cpp

cd1.m_NumClippedPixels: 654950

Results for ClipPixels_Iavx2

cd2.m_NumClippedPixels: 654950

Result compare checks passed

Running benchmark function ClipPixels_bm - please wait

Benchmark times save to file Ch04_04_ClipPixels_bm_OXYGEN4.csv
```

### 表 4-1

表 4-1 显示了源代码示例 Ch04_04 的一些基准测试时间测量结果。

#### 像素裁剪算法执行时间（微秒），10,000,000 像素

| CPU | `ClipPixels_Cpp()` | `ClipPixels_Iavx2()` |
| --- | --- | --- |
| Intel Core i7-8700K | 12109 | 810 |
| Intel Core i5-11600K | 9695 | 665 |

### RGB 转灰度

清单 4-5 显示了示例 Ch04_05 的源代码。此示例说明了如何使用 C++ SIMD 内联函数将 RGB 彩色图像转换为 8 位灰度图像。它还演示了在同一计算函数中混合使用打包整数和打包浮点操作数。与之前的图像处理示例不同，Ch04_05 使用的是 PNG 图像文件，而不是随机生成的像素值数组。

```cpp
//------------------------------------------------

//               Ch04_05.h

//------------------------------------------------

#pragma once

#include <cstdint>

#include <cstddef>

#include "ImageMisc.h"

// Ch04_05.cpp

extern const float c_Coef[4];

extern const char* c_TestImageFileName;

// Ch04_05_fcpp.cpp

extern void ConvertRgbToGs_Cpp(uint8_t* pb_gs, const RGB32* pb_rgb, size_t num_pixels, const float coef[4]);

extern void ConvertRgbToGs_Iavx2(uint8_t* pb_gs, const RGB32* pb_rgb, size_t num_pixels, const float coef[4]);

// Ch04_05_misc.cpp

extern bool CheckArgs(const uint8_t* pb_gs, const RGB32* pb_rgb, size_t num_pixels, const float coef[4]);

// Ch04_05_bm.cpp

extern void ConvertRgbToGs_bm(void);

extern bool CompareGsPixelBuffers(const uint8_t* pb_gs1, const uint8_t* pb_gs2, size_t num_pixels);

// 杂项常量

const size_t c_Alignment = 32;

const size_t c_NumPixelsMax = 256 * 1024 * 1024;

//------------------------------------------------

//               Ch04_05_misc.cpp

//------------------------------------------------

#include "Ch04_05.h"

#include "AlignedMem.h"

bool CheckArgs(const uint8_t* pb_gs, const RGB32* pb_rgb, size_t num_pixels, const float coef[4])

{

if (num_pixels > c_NumPixelsMax)

return false;
```

if (`num_pixels` % 8 != 0)

return `false`;

if (!`AlignedMem::IsAligned`(`pb_gs`, `c_Alignment`))

return `false`;

if (!`AlignedMem::IsAligned`(`pb_rgb`, `c_Alignment`))

return `false`;

if (`coef[0]` < 1)

return `false`;

}

return `true`;

}

//------------------------------------------------

//               Ch04_05.cpp

//------------------------------------------------

#include <iostream>

#include <stdexcept>

#include `"Ch04_05.h"`

#include `"ImageMatrix.h"`

// 测试图像文件

`const char* c_TestImageFileName = "../../Data/ImageC.png";`

// RGB 转灰度转换系数，值必须 >= 0

`const float c_Coef[4] {0.2126f, 0.7152f, 0.0722f, 0.0f};`

static void `ConvertRgbToGs`();

int `main`()

{

try

{

`ConvertRgbToGs`();

`ConvertRgbToGs_bm`();

}

catch (`std::exception&` `ex`)

{

`std::cout` << `ex.what()` << `std::endl`;

}

}

`ImageMatrix im_gs0`;`

`uint8_t* pb_gs0 = im_gs0.GetPixelBuffer();`

`uint8_t* pb_gs1 = im_gs1.GetPixelBuffer();`

`std::cout` << `std::endl`;`

#include <iostream>

#include <stdexcept>

#include `"Ch04_05.h"`

#include `"ImageMisc.h"`

void `ConvertRgbToGs_Cpp`(`uint8_t* pb_gs`, `const RGB32* pb_rgb`, `size_t num_pixels`, `const float coef[4]`)

{

if (!`CheckArgs`(`pb_gs`, `pb_rgb`, `num_pixels`, `coef`))

throw `std::runtime_error`("`ConvertRgbToGs_Cpp()` - `CheckArgs` failed");

for (`size_t i = 0;` i < `num_pixels`; i++)

{

`float gs_temp` = `pb_rgb[i].r` * `coef[0]` + `pb_rgb[i].g` * `coef[1]` + `pb_rgb[i].b` * `coef[2]`;

if (`gs_temp` > 255.0f)

`gs_temp` = 255.0f;

`pb_gs[i]` = (`uint8_t`)`gs_temp`;

}

}

void `ConvertRgbToGs_Iavx2`(`uint8_t* pb_gs`, `const RGB32* pb_rgb`, `size_t num_pixels`, `const float coef[4]`)

{

if (!`CheckArgs`(`pb_gs`, `pb_rgb`, `num_pixels`, `coef`))

throw `std::runtime_error`("`ConvertRgbToGs_Iavx2()` - `CheckArgs` failed");

`__m256 packed_0p5_f32` = `_mm256_set1_ps`(0.5f);

`__m256 packed_255p0_f32` = `_mm256_set1_ps`(255.0f);

`__m256i packed_zero` = `_mm256_setzero_si256`();

`__m256i u32_byte0_mask` = `_mm256_set1_epi32`(0x000000ff);

`__m256 packed_coef_r` = `_mm256_set1_ps`(`coef[0]`);

`__m256 packed_coef_g` = `_mm256_set1_ps`(`coef[1]`);

`__m256 packed_coef_b` = `_mm256_set1_ps`(`coef[2]`);

`const size_t num_simd_elements = 8;`

for (`size_t i = 0;` i < `num_pixels`; i += `num_simd_elements`)

{

// 加载下一块八个 RGB32 像素

`__m256i pixel_vals` = `_mm256_load_si256`((`__m256i*`)&`pb_rgb[i]`);

// 解交织颜色分量并提升为 U32

`__m256i pixel_vals_r` = `pixel_vals`;

`__m256i pixel_vals_g` = `_mm256_srli_epi32`(`pixel_vals`, 8);

`__m256i pixel_vals_b` = `_mm256_srli_epi32`(`pixel_vals`, 16);

`__m256i pixel_vals_r_u32` = `_mm256_and_si256`(`pixel_vals_r`, `u32_byte0_mask`);

`__m256i pixel_vals_g_u32` = `_mm256_and_si256`(`pixel_vals_g`, `u32_byte0_mask`);

`__m256i pixel_vals_b_u32` = `_mm256_and_si256`(`pixel_vals_b`, `u32_byte0_mask`);

// 将颜色分量从 U32 转换为 F32

`__m256 pixel_vals_r_f32` = `_mm256_cvtepi32_ps`(`pixel_vals_r_u32`);

`__m256 pixel_vals_g_f32` = `_mm256_cvtepi32_ps`(`pixel_vals_g_u32`);

`__m256 pixel_vals_b_f32` = `_mm256_cvtepi32_ps`(`pixel_vals_b_u32`);

// 将颜色分量乘以转换系数

`pixel_vals_r_f32` = `_mm256_mul_ps`(`pixel_vals_r_f32`, `packed_coef_r`);

`pixel_vals_g_f32` = `_mm256_mul_ps`(`pixel_vals_g_f32`, `packed_coef_g`);

`pixel_vals_b_f32` = `_mm256_mul_ps`(`pixel_vals_b_f32`, `packed_coef_b`);

// 求和颜色分量

`__m256 temp1_f32` = `_mm256_add_ps`(`pixel_vals_r_f32`, `pixel_vals_g_f32`);

`__m256 pixel_vals_gs_f32` = `_mm256_add_ps`(`pixel_vals_b_f32`, `temp1_f32`);

// 裁剪灰度像素值

`pixel_vals_gs_f32` = `_mm256_add_ps`(`pixel_vals_gs_f32`, `packed_0p5_f32`);

`pixel_vals_gs_f32` = `_mm256_min_ps`(`pixel_vals_gs_f32`, `packed_255p0_f32`);

// 将灰度值从 F32 转换为 U8

`__m256i pixel_vals_gs_u32` = `_mm256_cvtps_epi32`(`pixel_vals_gs_f32`);

`__m256i pixel_vals_gs_u16` = `_mm256_packus_epi32`(`pixel_vals_gs_u32`, `packed_zero`);

`__m256i temp2_u16` = `_mm256_permute4x64_epi64`(`pixel_vals_gs_u16`, 0b01011000);

`__m256i pixel_vals_gs_u8` = `_mm256_packus_epi16`(`temp2_u16`, `packed_zero`);

// 将结果保存到灰度像素缓冲区

`uint64_t gs_vals` = `_mm256_extract_epi64`(`pixel_vals_gs_u8`, 0);

*(`uint64_t*`)&`pb_gs[i]` = `gs_vals`;

}

}

## 清单 4-5

### 示例 Ch04_05

# RGB 到灰度图像转换与阈值化

有多种算法可将 RGB 图像转换为灰度图像。一种常用技术是使用 RGB 颜色分量的加权和来计算灰度像素值。在本源代码示例中，RGB 像素值通过以下公式转换为灰度值：

![$$ GS\left(x,y\right)=R\left(x,y\right){W}_r+G\left(x,y\right){W}_g+B\left(x,y\right){W}_b $$](img/519226_1_En_4_Chapter_TeX_Equa.png)

在转换公式中，每个 RGB 颜色转换系数都是介于 0.0 和 1.0 之间的浮点数。这些系数的总和通常等于 1.0。系数使用的具体值基于已发布的标准，这些标准反映了多种视觉因素，包括目标色彩空间的属性、显示设备特性以及感知图像质量。附录 B 列出了一些参考资料，如果您有兴趣进一步了解 RGB 到灰度图像的转换，可以查阅这些资料。

清单 4-5 首先声明了一个名为 `RGB32` 的结构体。该结构体在头文件 `ImageMisc.h` 中声明，并指定了每个 RGB 像素的颜色分量排序方案。请注意，在此示例中，`RGB32` 结构体成员 `m_A` 未被使用。接下来是头文件 `Ch04_05.h`。该文件包含函数声明和一些杂项常量。清单 4-5 中，在头文件 `Ch04_05.h` 之后是文件 `Ch04_05_misc.cpp`，其中包含参数验证函数 `CheckArgs()` 和像素缓冲区比较函数 `CompareGsPixelBuffers()`。接下来是文件 `Ch04_05.cpp`。在此文件中，函数 `ConvertRgbToGs()` 包含加载 PNG 图像文件、执行转换函数以及保存结果的代码。请注意，图像文件的加载和保存由一个名为 `ImageMatrix` 的 C++ 类处理。`ImageMatrix` 的源代码未在清单 4-5 中显示，但包含在下载的源代码包中。

清单 4-5 中的最后一个文件 `Ch04_05_fcpp.cpp` 包含 RGB 到灰度转换函数。函数 `ConvertRgbToGs_Cpp()` 使用标准 C++ 语句，通过上述转换公式将 RGB 图像转换为灰度图像，而函数 `ConvertRgbToGs_Iavx2()` 则使用 C++ SIMD 内联函数。函数 `ConvertRgbToGs_Iavx2()` 的执行始于一对 `_mm256_set1_ps()` 调用，用于准备浮点常量 `0.0` 和 `255.0` 的打包版本。接下来是常量 `packed_zero` 和 `u32_byte0_mask` 的初始化。前者用于无符号整数的大小缩减，后者是一个颜色分量掩码。最后的三个初始化语句使用 C++ SIMD 内联函数 `_mm256_set1_ps()` 创建颜色转换系数的打包版本。

`ConvertRgbToGs_Iavx2()` 中 for 循环的每次迭代都以一个 `_mm256_load_si256()` 调用开始，该调用将八个 `RGB32` 像素值加载到变量 `pixel_vals` 中。然后，下一个代码块使用 C++ SIMD 内联函数 `_mm256_srli_epi32()` 和 `_mm256_and_si256()` 对 RGB 颜色分量值进行解交织和大小提升，从 8 位提升到 32 位，如图 4-5 所示。随后是一个代码块，使用 C++ SIMD 内联函数 `_mm256_cvtepi32_ps()` 将打包的 32 位整数值转换为打包的单精度浮点数。

![](img/519226_1_En_4_Fig5_HTML.png)
图 4-5 RGB 像素解交织与整数大小提升

将颜色分量像素值转换为浮点数后，`ConvertRgbToGs_Iavx2()` 使用 C++ SIMD 内联函数 `_mm256_mul_ps()` 将红色、绿色和蓝色像素值乘以指定的颜色转换系数。接下来的两次 `_mm256_add_ps()` 调用对颜色分量值求和，从而得到浮点灰度像素值。图 4-6 更详细地说明了这些步骤。求和操作之后，函数 `_mm256_add_ps(pixel_vals_gs_f32, packed_0p5_f32)` 将 0.5 加到每个浮点灰度像素值上。这与 C++ 中常用于将标量浮点值四舍五入为整数的技术相同。随后调用的 `_mm256_min_ps(pixel_vals_gs_f32, packed_255p0_f32)` 防止出现大于 255.0 的浮点像素值。经过这两步操作后，浮点灰度像素值被裁剪到 [0.0, 255.0] 范围内。

![](img/519226_1_En_4_Fig6_HTML.png)
图 4-6 SIMD RGB 到灰度计算

`ConvertRgbToGs_Iavx2()` 中的最后一组语句将 `pixel_vals_gs_f32` 中的打包浮点灰度值转换为打包的 8 位无符号整数。此过程始于调用 `_mm256_cvtps_epi32()`，该函数将打包的单精度值转换为打包的 32 位整数。随后调用的 `_mm256_packus_epi32()` 使用无符号饱和将 `pixel_vals_gs_u32` 中的 32 位无符号整数值大小缩减为 16 个无符号整数，如图 4-7 所示。请注意，`_mm256_packus_epi32()` 使用其操作数的低位和高位通道执行独立的打包操作。下一个 C++ SIMD 内联函数 `_mm256_permute4x64_epi64()` 对 `pixel_vals_gs_u16` 中的值进行排列，将灰度值重新定位到 `temp2_u16` 的低位通道中。请注意，函数 `_mm256_permute4x64_epi64()` 使用 64 位宽的整数元素执行其排列操作。立即常量 `0b01011000` 的每两位对指定从源操作数 `pixel_vals_gs_u16` 复制哪个 64 位宽的元素。在当前示例中，立即常量的四个最高有效位是无关位。

![](img/519226_1_En_4_Fig7_HTML.png)
图 4-7 灰度浮点数到 8 位无符号整数的转换

排列之后，`ConvertRgbToGs_Iavx2()` 使用 C++ 内联函数 `_mm256_extract_epi64()` 从 `pixel_vals_gs_u8` 中提取八个灰度像素值。以下是源代码示例 Ch04_05 的结果：

```
Results for ConvertRgbToGs
Converting RGB image ../../Data/ImageC.png
im_h = 960 pixels
im_w = 640 pixels
Saving grayscale image #0 - Ch04_05_GsImage0.png
Saving grayscale image #1 - Ch04_05_GsImage1.png
Grayscale pixel buffer compare OK
Running benchmark function ConvertRgbToGs_bm - please wait
Benchmark times save to file Ch04_05_ConvertRgbToGs_bm_OXYGEN4.csv
```

表 4-2 显示了源代码示例 Ch04_05 的一些基准测试时间测量结果。

表 4-2 使用 *ImageC.png* 的 RGB 到灰度算法执行时间（微秒）

| CPU | `ConvertRgbToGs_Cpp()` | `ConvertRgbToGs_Iavx2()` |
| --- | --- | --- |
| Intel Core i7-8700K | 875 | 162 |
| Intel Core i5-11600K | 773 | 132 |

### 阈值化

图像阈值化是一种图像处理技术，它从灰度图像中创建二值图像（即仅包含两种颜色的图像）。此二值图像或掩码图像表示原始图像中哪些像素大于预先确定或通过算法推导出的强度阈值。也可以使用其他关系运算符来生成掩码图像。图 4-8 演示了使用 8 位灰度图像进行阈值化操作的过程。

![](img/519226_1_En_4_Fig8_HTML.jpg)
图 4-8 图像阈值化 – 原始灰度图像（左）和掩码图像（右）

执行阈值化操作后，掩码图像通常用于利用原始图像的灰度像素执行额外的计算。例如，图 4-8 中所示掩码图像的一个典型用途是计算原始灰度图像中所有高于阈值的像素的平均强度。应用掩码图像简化了平均值的计算，因为它便于使用简单的布尔表达式将不需要的像素排除在计算之外。源代码示例 Ch04_06 演示了如何计算大于预定阈值的图像像素的平均强度。清单 4-6 显示了示例 Ch04_06 的源代码。

```cpp
//------------------------------------------------
//               Ch04_06.h
//------------------------------------------------
#pragma once
#include <cstdint>
#include <cstddef>
struct ITD
{
```

# 图像处理程序文档

## 结构体成员与外部声明

### `ITD` 结构体成员

`uint8_t* m_PbSrc;               // 源图像像素缓冲区`
`uint8_t* m_PbMask;              // 掩码图像像素缓冲区`
`size_t m_NumPixels;             // 源图像像素数量`
`uint64_t m_NumMaskedPixels;     // 被掩码的像素数量`
`uint64_t m_SumMaskedPixels;     // 被掩码像素的总和`
`double m_MeanMaskedPixels;      // 被掩码像素的平均值`
`uint8_t m_Threshold;            // 图像阈值`

### 外部函数声明 (`Ch04_06_fcpp.cpp`)

`extern void ThresholdImage_Cpp(ITD* itd);`
`extern void ThresholdImage_Iavx2(ITD* itd);`
`extern void CalcImageMean_Cpp(ITD* itd);`
`extern void CalcImageMean_Iavx2(ITD* itd);`

### 外部函数声明 (`Ch04_06_misc.cpp`)

`extern bool CheckArgs(size_t num_pixels, const uint8_t* pb_src, const uint8_t* pb_mask);`

### 外部函数声明 (`Ch04_06_bm.cpp`)

`extern void ProcessImage_bm(void);`

### 常量定义

`const size_t c_Alignment = 32;`
`const size_t c_NumSimdElements = 32;`
`const size_t c_NumPixelsMax = 16 * 1024 * 1024;`
`const uint8_t c_TestThreshold = 224;`
`extern const char* c_TestImageFileName;`

---

## `Ch04_06_misc.cpp` 实现

```cpp
#include "Ch04_06.h"
#include "AlignedMem.h"

bool CheckArgs(size_t num_pixels, const uint8_t* pb_src, const uint8_t* pb_mask)
{
    if ((num_pixels == 0) || (num_pixels > c_NumPixelsMax))
        return false;
    if ((num_pixels % c_NumSimdElements) != 0)
        return false;
    if (!AlignedMem::IsAligned(pb_src, c_Alignment))
        return false;
    if (!AlignedMem::IsAligned(pb_mask, c_Alignment))
        return false;
    return true;
}
```

---

## `Ch04_06.cpp` 实现

```cpp
#include <iostream>
#include <exception>
#include <string>

#include "Ch04_06.h"
#include "ImageMatrix.h"

const char* c_TestImageFileName = "../../Data/ImageA.png";

static void ProcessImage(void);

int main()
{
    try
    {
        ProcessImage();
        ProcessImage_bm();
    }
    catch (std::exception& ex)
    {
        std::cout << "Error: " << ex.what() << std::endl;
    }
}

static void ProcessImage(void)
{
    const std::string fn_src0 = "../../Data/ImageA.png";
    const std::string fn_mask0 = "../../Data/ResultCpp.png";
    const std::string fn_mask1 = "../../Data/ResultIavx2.png";

    ImageMatrix im_src(fn_src0);
    ImageMatrix im_mask0(im_src.GetNumPixels());
    ImageMatrix im_mask1(im_src.GetNumPixels());

    ITD itd0;
    itd0.m_PbSrc = im_src.GetPixelBuffer();
    itd0.m_PbMask = im_mask0.GetPixelBuffer();
    itd0.m_NumPixels = im_src.GetNumPixels();
    itd0.m_Threshold = c_TestThreshold;

    ITD itd1;
    itd1.m_PbSrc = im_src.GetPixelBuffer();
    itd1.m_PbMask = im_mask1.GetPixelBuffer();
    itd1.m_NumPixels = im_src.GetNumPixels();
    itd1.m_Threshold = c_TestThreshold;

    // 对图像进行阈值化
    ThresholdImage_Cpp(&itd0);
    ThresholdImage_Iavx2(&itd1);

    im_mask0.SaveImage(fn_mask0, ImageFileType::PNG);
    im_mask1.SaveImage(fn_mask1, ImageFileType::PNG);

    // 计算被掩码像素的平均值
    CalcImageMean_Cpp(&itd0);
    CalcImageMean_Iavx2(&itd1);

    const unsigned int w = 12;
    std::cout << "MeanMaskedPixels_Cpp   = " << std::fixed;
    std::cout << itd0.m_MeanMaskedPixels << std::endl;

    std::cout << "MeanMaskedPixels_Iavx2 = " << std::fixed;
    std::cout << itd1.m_MeanMaskedPixels << std::endl;
}
```

---

## `Ch04_06_fcpp.cpp` 实现 (示例节选)

```cpp
#include <immintrin.h>
#include "Ch04_06.h"

inline uint64_t Sum_u32x8(__m256i x)
{
    uint64_t sum = _mm256_extract_epi32(x, 0);
    sum += _mm256_extract_epi32(x, 1);
    sum += _mm256_extract_epi32(x, 2);
    sum += _mm256_extract_epi32(x, 3);
    sum += _mm256_extract_epi32(x, 4);
    sum += _mm256_extract_epi32(x, 5);
    sum += _mm256_extract_epi32(x, 6);
    sum += _mm256_extract_epi32(x, 7);
    return sum;
}

inline __m256i SumMasked_u8x32(__m256i a_u8x32, __m256i mask_u8x32)
{
    // ... (函数实现)
}

void ThresholdImage_Cpp(ITD* itd)
{
    uint8_t* pb_src = itd->m_PbSrc;
    uint8_t* pb_mask = itd->m_PbMask;
    uint8_t threshold = itd->m_Threshold;
    size_t num_pixels = itd->m_NumPixels;

    if (!CheckArgs(num_pixels, pb_src, pb_mask))
        throw std::runtime_error("ThreshholdImage_Cpp() - CheckArgs failed");

    // 对图像进行阈值化
    for (size_t i = 0; i < num_pixels; i++)
    {
        if (pb_src[i] > threshold)
            pb_mask[i] = 0xff;
        else
            pb_mask[i] = 0x00;
    }
}
```

## 示例 Ch04_06

清单 4-6

以下是 `ThresholdImage_Iavx2` 函数的实现，它使用 AVX2 指令集对图像像素进行阈值化处理。

```cpp
void ThresholdImage_Iavx2(ITD* itd)
{
    uint8_t* pb_src = itd->m_PbSrc;
    uint8_t* pb_mask = itd->m_PbMask;
    size_t num_pixels = itd->m_NumPixels;
    uint8_t threshold = itd->m_Threshold;
    const size_t num_simd_elements = c_NumSimdElements;

    if (!CheckArgs(num_pixels, pb_src, pb_mask))
        throw std::runtime_error("ThreshholdImage_Iavx2() - CheckArgs() failed");

    __m256i pixel_sf = _mm256_set1_epi8((char)0x80);
    __m256i pixel_threshold = _mm256_set1_epi8(threshold);
    __m256i pixel_threshold2 = _mm256_sub_epi8(pixel_threshold, pixel_sf);

    for (size_t i = 0; i < num_pixels; i += num_simd_elements)
    {
        __m256i src = _mm256_loadu_si256((__m256i*)(pb_src + i));
        __m256i src_sf = _mm256_add_epi8(src, pixel_sf);
        __m256i mask = _mm256_cmpgt_epi8(src_sf, pixel_threshold2);

        __m256i new_mask = _mm256_or_si256(_mm256_loadu_si256((__m256i*)(pb_mask + i)), mask);
        _mm256_storeu_si256((__m256i*)(pb_mask + i), new_mask);
    }
}
```

之后的 `CalcMaskMean` 函数执行类似操作，但用于计算掩码区域的统计信息。

接下来是 `CalcMaskMean` 函数。它统计掩码为真（非零）的像素数量及其像素值总和，并计算平均值。

```cpp
void CalcMaskMean(ITD* itd)
{
    uint8_t* pb_src = itd->m_PbSrc;
    uint8_t* pb_mask = itd->m_PbMask;
    size_t num_pixels = itd->m_NumPixels;

    uint64_t sum_masked_pixels = 0;
    uint64_t num_masked_pixels = 0;

    for (size_t i = 0; i < num_pixels; i++)
    {
        if (pb_mask[i] != 0)
        {
            sum_masked_pixels += pb_src[i];
            num_masked_pixels++;
        }
    }

    itd->m_NumMaskedPixels = num_masked_pixels;
    itd->m_SumMaskedPixels = sum_masked_pixels;

    if (num_masked_pixels > 0)
        itd->m_MeanMaskedPixels = (double)sum_masked_pixels / num_masked_pixels;
    else
        itd->m_MeanMaskedPixels = -1.0;
}
```

`CalcImageMean_Iavx2` 是使用 AVX2 优化的版本。

```cpp
void CalcImageMean_Iavx2(ITD* itd)
{
    uint8_t* pb_src = itd->m_PbSrc;
    uint8_t* pb_mask = itd->m_PbMask;
    size_t num_pixels = itd->m_NumPixels;
    const size_t num_simd_elements = c_NumSimdElements;

    __m256i count_mask_u8x32 = _mm256_set1_epi8(0x01);
    __m256i num_masked_pixels_u32x8 = _mm256_setzero_si256();
    __m256i sum_masked_pixels_u32x8 = _mm256_setzero_si256();

    for (size_t i = 0; i < num_pixels; i += num_simd_elements)
    {
        __m256i mask = _mm256_loadu_si256((__m256i*)(pb_mask + i));
        __m256i src = _mm256_loadu_si256((__m256i*)(pb_src + i));
        __m256i mask_count = _mm256_and_si256(mask, count_mask_u8x32);

        __m256i count_u16x16 = _mm256_sad_epu8(mask_count, _mm256_setzero_si256());
        num_masked_pixels_u32x8 = _mm256_add_epi32(num_masked_pixels_u32x8, count_u16x16);

        __m256i masked_src = _mm256_and_si256(src, mask);
        __m256i sum_u16x16 = _mm256_sad_epu8(masked_src, _mm256_setzero_si256());
        sum_masked_pixels_u32x8 = _mm256_add_epi32(sum_masked_pixels_u32x8, sum_u16x16);
    }

    uint32_t temp[8] = { 0 };
    _mm256_storeu_si256((__m256i*)temp, num_masked_pixels_u32x8);
    uint64_t num_masked_pixels = temp[0] + temp[1] + temp[2] + temp[3] + temp[4] + temp[5] + temp[6] + temp[7];

    _mm256_storeu_si256((__m256i*)temp, sum_masked_pixels_u32x8);
    uint64_t sum_masked_pixels = temp[0] + temp[1] + temp[2] + temp[3] + temp[4] + temp[5] + temp[6] + temp[7];

    itd->m_NumMaskedPixels = num_masked_pixels;
    itd->m_SumMaskedPixels = sum_masked_pixels;

    if (num_masked_pixels > 0)
        itd->m_MeanMaskedPixels = (double)sum_masked_pixels / num_masked_pixels;
    else
        itd->m_MeanMaskedPixels = -1;
}
```

### 像素阈值算法示例

示例 `Ch04_06` 中使用的算法包含两个阶段。第一阶段构建如图 4-8 所示的掩码图像。第二阶段计算原始灰度图像中所有对应掩码像素为白色（即高于指定阈值）的像素的平均强度。

代码清单 4-6 首先定义了一个名为 `ITD` 的结构体，其中包含阈值算法的数据。请注意，该结构体包含两个不同的像素计数成员：`m_NumPixels` 和 `m_NumMaskedPixels`。前者是图像像素的总数，而后者表示灰度图像中大于 `m_Threshold` 的像素数量。代码清单 4-6 中的下一个文件 `Ch04_06_misc.cpp` 包含了本例的 `CheckArgs()` 函数。紧随其后的是文件 `Ch04_06.cpp`。在此文件中，函数 `ProcessImage()` 包含初始化两个 `IDT` 实例的代码。它还调用了计算函数并保存了结果。与之前的示例类似，`ProcessImage()` 使用 C++ 类 `ImageMatrix` 来处理 PNG 图像文件加载和保存的细节。

代码清单 4-6 中的最后一个文件是 `Ch04_06_fcpp.cpp`。该文件顶部附近定义了一个名为 `Sum_u32x8()` 的内联函数。此函数对 SIMD 参数 `x` 的八个 32 位整数元素求和。请注意，`Sum_u32x8()` 使用 C++ SIMD 内联函数 `_mm256_extract_epi32()` 从参数 `x` 中提取每个 32 位值。在此处使用提取操作可以直接计算返回值，该返回值是 `uint64_t` 类型的标量整数。紧随 `Sum_u32x8()` 之后的是另一个名为 `SumMasked_u8x32()` 的内联函数。此函数仅使用参数 `mask_u8x32` 中对应元素设置为 `0xFF` 的像素，对参数 `a_u8x32` 中的 32 个 8 位整数值进行大小提升和部分求和。图 4-9 更详细地说明了此操作。函数 `SumMasked_u8x32()` 返回一个包含八个 32 位整数的 `__m256i` 类型，这些值将被本节后面描述的 SIMD 计算函数使用。

![](img/519226_1_En_4_Fig9_HTML.png)
图 4-9 函数 `SumMasked_u8x32()` 中执行的 SIMD 操作

文件 `Ch04_06_fcpp.cpp` 中的下一个函数名为 `ThresholdImage_Cpp()`。此函数使用标准 C++ 语句实现图像阈值算法。`ThresholdImage_Cpp()` 的 SIMD 对应函数名为 `ThresholdImage_Iavx2()`。在参数验证之后，`ThresholdImage_Iavx2()` 将 `pixel_sf` 的每个 8 位整数元素设置为 `0x80`。变量 `pixel_sf` 用于重新缩放图像的像素值，原因稍后解释。然后，接下来的两个 C++ SIMD 内联函数调用 `_mm256_set1_epi8()` 和 `_mm256_sub_epi8()` 创建了 `m_Threshold` 的打包版本。

`ThresholdImage_Iavx2()` 中的第一个 `for` 循环语句使用 C++ SIMD 内联函数 `_mm256_load_si256()` 从源像素缓冲区加载 32 个像素的块。随后调用 `_mm256_sub_epi8()`，从 `pixel_vals_u8x32` 中的每个像素元素中减去 `0x80`。此减法操作将每个像素从 [0, 255] 重新缩放到 [-128, 127]。这样做的原因是下一个 C++ SIMD 内联函数调用 `_mm256_cmpgt_epi8()` 执行有符号整数比较（没有 AVX2 的 `_mm256_cmpgt_epu8()` 函数）。执行 `_mm256_cmpgt_epi8()` 会产生 256 位宽的值 `mask_vals_u8x32`。此掩码的每个 8 位元素要么是 `0x00`（像素值小于或等于阈值），要么是 `0xFF`（像素值大于阈值）。`for` 循环的最后一条语句 `_mm256_store_si256()` 将计算出的掩码保存到掩码像素缓冲区。

文件中的最后两个函数 `CalcImageMean_Cpp()` 和 `CalcImageMean_Iavx2()` 计算灰度图像中所有对应掩码图像像素为 `0xFF` 的像素的平均强度。函数 `CalcImageMean_Cpp()` 使用标准 C++ 语句实现此算法。请注意，此函数中的 `for` 循环使用简单的布尔表达式执行其计算。

函数 `CalcImageMean_Iavx2()` 以初始化 `num_masked_pixels_u32x8` 和 `sum_masked_pixels_u32x8` 开始执行。`CalcImageMean_Iavx2()` 中的 `for` 循环以两个 `_mm256_load_si256()` 调用开始，从灰度图像和掩码图像中加载 32 个像素。接下来的两条语句使用前面描述的 `SumMasked_u8x32()` 函数和 C++ SIMD 内联函数 `_mm256_add_epi32()` 来更新 `num_masked_pixels_u32x8`。然后使用类似的函数调用序列来更新 `sum_masked_pixels_u32x8`。`for` 循环完成后，`num_masked_pixels_u32x8` 和 `sum_masked_pixels_u32x8` 都使用函数 `Sum_u32x8()` 缩减为标量值。然后，函数 `CalcImageMean_Iavx2()` 使用标量浮点运算计算所需的平均强度值。

以下是源代码示例 `Ch04_06` 的结果：
```
Results for ProcessImage() using file ../../Data/ImageA.png

Cpp         Iavx2

SumPixelsMasked:        6555340       6555340

NumPixelsMasked:          27318         27318

MeanMaskedPixels:      239.9641      239.9641

Running benchmark function ProcessImage_Bm - please wait

Benchmark times save to file Ch04_06_ProcessImage_bm_OXYGEN4.csv
```

表 4-3 显示了源代码示例 `Ch04_06` 的一些基准测试时间测量结果。
表 4-3 使用 *ImageA.png* 的像素阈值算法执行时间（微秒）

| CPU | **ThresholdImage_Cpp() +CalcImageMean_Cpp()** | **ThresholdImage_Iavx2() +CalcImageMean_Iavx2()** |
| --- | --- | --- |
| Intel Core i7-8700K | 2341 | 278 |
| Intel Core i5-11600K | 1654 | 204 |

您可能已经注意到图 4-8 的掩码图像中存在间隙。这是由左侧象牙投射到右侧象牙上的阴影造成的。为了解决此类伪影，现实世界的图像处理通常需要在阈值操作之后进行像素清理或边界细化步骤。附录 B 包含一些有用的参考资料，您可以查阅以获取有关阈值和图像处理算法的更多信息。

### 像素转换

为了实现某些图像处理算法，通常需要将灰度图像的像素值从 8 位 [0, 255] 转换为归一化的浮点数 [0.0, 1.0]。本章的最后一个源代码示例 `Ch04_07` 演示了如何使用简单的查找表（LUT）和收集操作来执行此类转换。代码清单 4-7 显示了示例 `Ch04_07` 的源代码。

```cpp
//------------------------------------------------
//               Ch04_07.h
//------------------------------------------------

#pragma once

#include <cstdint>
#include <cstddef>

// Ch04_07_fcpp.cpp
extern void ConvertU8ToF32_Cpp(float* pb_des, const uint8_t* pb_src, size_t num_pixels);
extern void ConvertU8ToF32_Iavx2(float* pb_des, const uint8_t* pb_src, size_t num_pixels);

// Ch04_07_misc.cpp
extern void BuildLUT_U8ToF32(void);
extern bool CheckArgs(const void* pb1, const void* pb2, size_t num_pixels);
extern size_t CompareArraysF32(const float* pb_src1, const float* pb_src2, size_t num_pixels);
```

# Ch04_07_bm.cpp

```cpp
extern void ConvertU8ToF32_bm(void);
```

## 杂项常量

```cpp
const size_t c_Alignment = 32;
const size_t c_NumPixels = 1024 * 1024 + 19;
const size_t c_NumPixelsBM = 10000000;
const size_t c_NumPixelsMax = 16 * 1024 * 1024;
const int c_FillMinVal = 0;
const int c_FillMaxVal = 255;
const unsigned int c_RngSeed = 71;
extern float g_LUT_U8ToF32[];
```

# Ch04_07_misc.cpp

```cpp
#include
#include "Ch04_07.h"
#include "AlignedMem.h"

float g_LUT_U8ToF32[256];

void BuildLUT_U8ToF32(void)
{
    size_t n = sizeof(g_LUT_U8ToF32) / sizeof(float);
    for (size_t i = 0; i < n; i++)
        g_LUT_U8ToF32[i] = (float)i / (float)(n - 1);
}

bool CheckArgs(const void* pb1, const void* pb2, size_t num_pixels)
{
    if ((num_pixels == 0) || (num_pixels > c_NumPixelsMax))
        return false;
    if (!AlignedMem::IsAligned(pb1, c_Alignment))
        return false;
    if (!AlignedMem::IsAligned(pb2, c_Alignment))
        return false;
    return true;
}

size_t CompareArraysF32(const float* pb_src1, const float* pb_src2, size_t num_pixels)
{
    size_t num_diff = 0;
    for (size_t i = 0; i < num_pixels; i++)
    {
        if (pb_src1[i] != pb_src2[i])
            num_diff++;
    }
    return num_diff;
}
```

# Ch04_07.cpp

```cpp
#include
#include
#include
#include "Ch04_07.h"
#include "AlignedMem.h"
#include "MT.h"

static void ConvertU8ToF32();

int main()
{
    try
    {
        BuildLUT_U8ToF32();
        ConvertU8ToF32();
        ConvertU8ToF32_bm();
    }
    catch (std::exception& ex)
    {
        std::cout << "Ch04_07 exception: " << ex.what() << std::endl;
    }
    return 0;
}

static void ConvertU8ToF32()
{
    const size_t num_pixels = c_NumPixels;
    AlignedArray<uint8_t> pb_src_aa(num_pixels, c_Alignment);
    AlignedArray<float> pb_des0_aa(num_pixels, c_Alignment);
    AlignedArray<float> pb_des1_aa(num_pixels, c_Alignment);
    uint8_t* pb_src = pb_src_aa.Data();
    float* pb_des0 = pb_des0_aa.Data();
    float* pb_des1 = pb_des1_aa.Data();
    MT::FillArray(pb_src, num_pixels, c_FillMinVal, c_FillMaxVal, c_RngSeed);
    ConvertU8ToF32_Cpp(pb_des0, pb_src, num_pixels);
    ConvertU8ToF32_Iavx2(pb_des1, pb_src, num_pixels);
    std::cout << "\nResults for ConvertU8ToF32\n";
    std::cout << "num_pixels: " << num_pixels << std::endl;
    size_t num_diff = CompareArraysF32(pb_des0, pb_des1, num_pixels);
    std::cout << "num_diff: " << num_diff << std::endl;
}
```

# Ch04_07_fcpp.cpp

```cpp
#include
#include "Ch04_07.h"

void ConvertU8ToF32_Cpp(float* pb_des, const uint8_t* pb_src, size_t num_pixels)
{
    if (!CheckArgs(pb_des, pb_src, num_pixels))
        throw std::runtime_error("ConvertU8ToF32_Cpp() CheckArgs failed");

    const float* lut = g_LUT_U8ToF32;
    for (size_t i = 0; i < num_pixels; i++)
        pb_des[i] = lut[pb_src[i]];
}
```

# Ch04_07_fcpp_intrin.cpp

```cpp
#include
#include "Ch04_07.h"

void ConvertU8ToF32_Iavx2(float* pb_des, const uint8_t* pb_src, size_t num_pixels)
{
    if (!CheckArgs(pb_des, pb_src, num_pixels))
        throw std::runtime_error("ConvertU8ToF32_Iavx2() CheckArgs failed");

    const float* lut = g_LUT_U8ToF32;
    const size_t num_simd_elements = 32;
    size_t i = 0;
    for (; i >= num_simd_elements; i += num_simd_elements)
    {
        // 加载下一个 32 像素块
        __m256i pixel_vals_u8x32 = _mm256_load_si256((__m256i*)&pb_src[i]);
        __m128i pixel_vals_u8x16_0 = _mm256_extracti128_si256(pixel_vals_u8x32, 0);
        __m128i pixel_vals_u8x16_1 = _mm256_extracti128_si256(pixel_vals_u8x32, 1);

        // 将像素 pb_src[0:15] 从 U8 转换为 F32
        __m256i pixel_vals_u32x8_0 = _mm256_cvtepu8_epi32(pixel_vals_u8x16_0);
        __m256 pixel_vals_f32x8_0 = _mm256_i32gather_ps(lut, pixel_vals_u32x8_0, 4);

        __m128i temp0 = _mm_srli_si128(pixel_vals_u8x16_0, 8);
```

```cpp
__m256i pixel_vals_u32x8_1 = _mm256_cvtepu8_epi32(temp0);

__m256 pixel_vals_f32x8_1 = _mm256_i32gather_ps(lut, pixel_vals_u32x8_1, 4);

// 将像素 pb_src[16:31] 从 U8 转换为 F32

__m256i pixel_vals_u32x8_2 = _mm256_cvtepu8_epi32(pixel_vals_u8x16_1);

__m256 pixel_vals_f32x8_2 = _mm256_i32gather_ps(lut, pixel_vals_u32x8_2, 4);

__m128i temp1 = _mm_srli_si128(pixel_vals_u8x16_1, 8);

__m256i pixel_vals_u32x8_3 = _mm256_cvtepu8_epi32(temp1);

__m256 pixel_vals_f32x8_3 = _mm256_i32gather_ps(lut, pixel_vals_u32x8_3, 4);

// 保存结果

_mm256_store_ps(&pb_des[i], pixel_vals_f32x8_0);

_mm256_store_ps(&pb_des[i + 8], pixel_vals_f32x8_1);

_mm256_store_ps(&pb_des[i + 16], pixel_vals_f32x8_2);

_mm256_store_ps(&pb_des[i + 24], pixel_vals_f32x8_3);

}

// 处理最后的像素块

for (; i < num_pixels; i++)

pb_des[i] = lut[pb_src[i]];

}
```

## 清单 4-7 示例 Ch04_07

清单 4-7 以文件 `Ch04_07.h` 开头，其中包含了本例的函数声明。下一个文件 `Ch04_07_misc.cpp` 以名为 `BuildLUT_U8ToF32()` 的函数定义开始。此函数构建一个包含 256 个元素的查找表（LUT），其值为范围从 0.0 到 1.0 的单精度浮点数。LUT 中的每个条目将用于将 8 位灰度像素值映射到其归一化的单精度浮点数对应值（例如，0 = 0.0，1 = 0.0039215，2 = 0.0078431，… 255 = 1.0）。`Ch04_07_misc.cpp` 中的其余函数 `CheckArgs()` 和 `CompareArraysF32()` 被计算函数用于验证参数和比较结果。

清单 4-7 中的下一个文件名为 `Ch04_07.cpp`。此文件包含 `main()` 函数。请注意，`main()` 调用了 `BuildLUT_U8ToF32()` 来构建像素转换 LUT。`Ch04_07.cpp` 中还包含函数 `ConvertU8ToF32()`。此函数初始化测试数组，调用转换函数 `ConvertU8ToF32_Cpp()` 和 `ConvertU8ToF32_Iavx2()`，并显示结果。

文件 `Ch04_07_fcpp.cpp` 以转换函数 `ConvertU8ToF32_Cpp()` 开头。此函数将 `uint8_t` 值数组转换为归一化的单精度浮点数值。在参数验证之后，函数 `ConvertU8ToF32_Cpp()` 调用 `GetLUT_U8ToF32()` 来获取指向转换 LUT 的指针。接下来的代码块包含一个简单的两条语句的 for 循环，该循环将每个像素从 `uint8_t` 转换为单精度浮点数。

`ConvertU8ToF32_Cpp()` 的 SIMD 对应函数名为 `ConvertU8ToF32_Iavx2()`。此函数采用 SIMD 技术来执行打包的 `uint8_t` 到单精度浮点数的转换。`ConvertU8ToF32_Iavx2()` 中的第一个 for 循环每次迭代开始时调用 C++ SIMD 函数 `_mm256_load_si256()`，该函数从 `pb_src` 加载 32 个 `uint8_t` 值到 `pixel_vals_u8x32` 中。随后的两个 `_mm256_extracti128_si256()` 调用从 `pixel_vals_u8x32` 中提取 `pb_src[0:15]` 和 `pb_src[16:31]`。

下一个代码块将像素 `pb_src[0:15]` 从 `uint8_t` 转换为单精度浮点数。它首先调用 C++ SIMD 内联函数 `_mm256_cvtepu8_epi32`，该函数将 `pixel_vals_u8x16_0` 中的八个低位像素值从 8 位整数提升为 32 位整数。这些整数值随后被用作对 `_mm256_i32gather_ps()` 调用的 LUT 索引。函数 `_mm256_i32gather_ps()` 从数组中加载八个元素，并将这些元素打包到一个 `__mm256` 对象中。从数组中加载的具体元素由 `_mm256_i32gather_ps()` 的第二个参数指定，该参数包含数组索引。图 4-10 更详细地说明了此过程。接下来的三个函数调用 `_mm_srli_si128()`、`_mm256_cvtepu8_epi32()` 和 `_mm256_i32gather_ps()` 转换 `pixel_vals_u8x16_0` 中的八个高位像素值。

![图 4-10](img/519226_1_En_4_Fig10_HTML.png)

### 图 4-10

**使用 `_mm256_i32gather_ps()` 将打包的 32 位整数转换为打包的单精度浮点数**

for 循环中的其余代码使用相同技术转换像素 `pb_src[16:31]`。随后是一系列对 `_mm256_store_ps()` 的调用，用于保存转换后的浮点数值。如果 `num_pixels` 不是 32 的整数倍，`ConvertU8ToF32_Iavx2()` 中的第二个 for 循环将处理任何剩余的像素。以下是源代码示例 Ch04_07 的结果：

```
Results for ConvertU8ToF32

num_pixels: 1048595

num_diff:    0

Running benchmark function ConvertU8ToF32_bm - please wait

Benchmark times save to file Ch04_07_ConvertU8ToF32_bm_OXYGEN4.csv
```

表 4-4 显示了源代码示例 `Ch04_07` 的一些基准测试时间测量结果。

**表 4-4**

使用 10,000,000 像素的像素转换算法执行时间（微秒）

| `CPU` | `ConvertU8ToF32_Cpp()` | `ConvertU8ToF32_Iavx2()` |
| --- | --- | --- |
| `Intel Core i7-8700K` | 3397 | 2893 |
| `Intel Core i5-11600K` | 2788 | 2456 |

## 总结

表 4-5 总结了本章介绍的 `C++` `SIMD` 内联函数以及其他常用的类型变体。在进入下一章之前，你应该理解表 4-5 中每个函数所执行的 `SIMD` 算术计算或数据操作。

**表 4-5**

第 4 章的 `C++` `SIMD` 内联函数总结

| `C++` `SIMD` 函数名 | 描述 |
| --- | --- |
| `_mm_loadl_epi64` | 将 64 位整数加载到低位元素 |
| `_mm_popcnt_u32, _u64` | 计算置位为 1 的位数 |
| `_mm256_abs_epi8, _epi16, _epi32` | 打包整数绝对值 |
| `_mm256_add_epi8, _epi16, _epi32, _epi64` | 打包整数加法 |
| `_mm256_adds_epi8, _epi16` | 打包有符号整数加法（饱和） |
| `_mm256_and_si256` | 按位逻辑与 |
| `_mm256_cmpeq_epi8, _epi16, _epi32, _epi64` | 打包整数有符号比较（相等） |
| `_mm256_cmpgt_epi8, _epi16, _epi32, _epi64` | 打包整数有符号比较（大于） |
| `_mm256_cvtepi16_epi32` | 打包整数符号扩展（16 位到 32 位） |
| `_mm256_cvtepi32_ps` | 打包有符号整数到打包单精度浮点数 |
| `_mm256_cvtepu8_epi16, _epi32, _epi64` | 打包整数零扩展 |
| `_mm256_cvtps_epi32` | 打包单精度浮点数到打包有符号整数 |
| `_mm256_extract_epi32, _epi64` | 提取整数 |
| `_mm256_extracti128_si256` | 提取 128 位宽的打包整数数据 |
| `_mm256_i32gather_ps` | 使用 32 位索引收集单精度元素 |
| `_mm256_load_si256` | 加载（对齐的）256 位宽打包整数 |
| `_mm256_max_epi8, _epi16, _epi32` | 打包整数有符号最大值 |
| `_mm256_max_epu8, _epu16, _epu32` | 打包整数无符号最大值 |
| `_mm256_min_epi8, _epi16, _epi32` | 打包整数有符号最小值 |
| `_mm256_min_epu8, _epu16, _epu32` | 打包整数无符号最小值 |
| `_mm256_movemask_epi8` | 使用最高有效位构建掩码 |
| `_mm256_mullo_epi32` | 打包有符号整数乘法（低位结果） |
| `_mm256_packs_epi16, _epi32` | 使用有符号饱和转换打包整数 |
| `_mm256_packus_epi16, _epi32` | 使用无符号饱和转换打包整数 |
| `_mm256_permute4x64_epi64` | 置换 64 位整数 |
| `_mm256_set1_epi8, _epi16, _epi32, _epi64x` | 将整数值广播到所有元素 |
| `_mm256_set1_pd, _ps` | 将浮点值广播到所有元素 |
| `_mm256_setzero_si256` | 将打包整数全部设置为零 |
| `_mm256_sllv_epi32, _epi64` | 打包整数逻辑左移 |
| `_mm256_srav_epi32` | 打包整数算术右移 |
| `_mm256_srli_epi32` | 打包整数逻辑右移 |
| `_mm256_store_si256` | 存储（对齐的）256 位宽打包整数 |
| `_mm256_sub_epi8, _epi16, _epi32, _epi64` | 打包整数减法 |
| `_mm256_subs_epi8, _epi16` | 打包有符号整数减法（饱和） |
| `_mm256_subs_epu8, _epu16` | 打包无符号整数减法（饱和） |
| `_mm256_unpackhi_epi8, _epi16, _epi32, _epi64` | 解包并交错整数（每个通道的高位） |
| `_mm256_unpacklo_epi8, _epi16, _epi32, _epi64` | 解包并交错整数（每个通道的低位） |

# 5. AVX2 C++ 编程：第二部分

在第 3 章中，你学习了如何使用打包浮点操作数和 `AVX` `C++` `SIMD` 内联函数执行基本算术运算。你还学习了如何编写简单的 `SIMD` 函数，这些函数使用浮点数组或矩阵的元素进行计算。在本章中，你将研究使用 `AVX2` 和 `C++` `SIMD` 内联函数执行浮点计算的源代码示例。第一部分重点介绍一个基于数组的算法，该算法演示了使用双精度 `SIMD` 算术的最小二乘法计算。第二部分包含几个示例，说明如何使用打包的单精度或双精度浮点操作数执行常见的矩阵算术。你很快就会看到，`SIMD` 技术非常适合矩阵算术。

提醒一下，本章（以及下一章）中的源代码示例需要支持 `AVX2` 的处理器和操作系统。你可以使用附录 `B` 中列出的一个免费工具来验证你的计算机是否满足此要求。

## 浮点数组

源代码示例 `Ch03_04` 到 `Ch03_07` 重点介绍了使用单精度和双精度浮点数组的 `SIMD` 计算。在本节后面，你将研究另一个使用浮点数组的 `SIMD` 处理算法。这个算法与你之前在第 3 章中看到的示例不同之处在于，它使用了融合乘加（`FMA`）算术。在查看下一个示例的源代码之前，有必要先介绍一下 `FMA` 操作。

在执行基本浮点算术（例如加法、减法、乘法等）时，处理器会执行一个独立的舍入步骤作为计算的一部分。舍入操作在 `IEEE-754` 浮点算术标准中定义。`x86-64` 处理器支持几种不同的浮点舍入模式，你将在第 10 章和第 12 章中了解更多相关信息。`FMA` 计算将乘法和加法（或减法）合并为单个操作。更具体地说，融合乘加（或融合乘减）计算仅使用一次舍入操作（而不是两次）来执行乘法后跟加法（或减法）。

例如，考虑表达式 `a = b * c + d`。使用标准浮点算术，处理器首先计算乘积 `b * c`，此计算包含一个舍入步骤。然后执行浮点加法，这也包含一个舍入步骤。如果使用 `FMA` 算术计算表达式 `a = b * c + d`，处理器不会对中间乘积 `b * c` 进行舍入。仅使用计算出的乘积和 `b * c + d` 执行一次舍入。`FMA` 操作通常用于提高乘累加计算（如点积、矩阵向量乘法和卷积）的性能和精度。在 `x86` 处理器上，`FMA` 指令集是一个独立的扩展，就像 `AVX` 或 `AVX2` 一样。这意味着你绝不能仅仅因为处理器支持 `AVX` 或 `AVX2` 就假定它也支持 `FMA`。你应该始终测试 `FMA` 指令集扩展是否存在。你将在第 9 章中学习如何做到这一点。

### 最小二乘法

简单线性回归是一种对两个变量之间的线性关系进行建模的统计技术。其中一种常用的简单线性回归方法称为最小二乘拟合。该方法利用一组样本数据点来确定两个变量之间的最佳拟合曲线。当用于简单线性回归模型时，该曲线是一条直线，其方程为 `y = mx + b`。在此方程中，`x` 表示自变量，`y` 表示因变量（或测量变量），`m` 是直线的斜率，`b` 是直线在 `y` 轴上的截距点。最小二乘直线的斜率和截距点是通过一系列计算确定的，这些计算旨在最小化直线与样本数据点之间偏差的平方和。在计算出斜率和截距后，最小二乘直线通常用于根据已知的 `x` 值来预测未知的 `y` 值。附录 `B` 包含一些参考资料，如果您有兴趣进一步了解线性回归和最小二乘拟合，可以查阅。

以下方程用于计算最小二乘直线的斜率和截距点：

![$$ m=\frac{n\sum \limits_i{x}_i{y}_i-\sum \limits_i{x}_i\sum \limits_i{y}_i}{n\sum \limits_i{x}_i²-{\left(\sum \limits_i{x}_i\right)}²} $$](img/519226_1_En_5_Chapter_TeX_Equa.png)

![$$ b=\frac{\sum \limits_i{x}_i²\sum \limits_i{y}_i-\sum \limits_i{x}_i\sum \limits_i{x}_i{y}_i}{n\sum \limits_i{x}_i²-{\left(\sum \limits_i{x}_i\right)}²} $$](img/519226_1_En_5_Chapter_TeX_Equb.png)

乍一看，斜率和截距方程可能有点令人生畏。然而，仔细审视后，会发现一些简化之处。首先，斜率和截距的分母相同，这意味着该值只需计算一次。其次，只需要计算四个简单的求和值（或求和变量），如下列方程所示：

![$$ su{m}_x=\sum \limits_i{x}_i $$](img/519226_1_En_5_Chapter_TeX_Equc.png)

![$$ su{m}_y=\sum \limits_i{y}_i $$](img/519226_1_En_5_Chapter_TeX_Equd.png)

![$$ su{m}_{xy}=\sum \limits_i{x}_i{y}_i $$](img/519226_1_En_5_Chapter_TeX_Eque.png)

![$$ su{m}_{xx}=\sum \limits_i{x}_i² $$](img/519226_1_En_5_Chapter_TeX_Equf.png)

计算出这些求和变量后，使用简单的标量浮点运算即可轻松推导出最小二乘斜率和截距点。源代码示例 `Ch05_01`，如代码清单 5-1 所示，详细说明了使用打包双精度浮点运算计算最小二乘回归直线的过程。

```
```

# 代码清单 5-1 示例 Ch05_01

## Ch05_01.h
```cpp
//------------------------------------------------

//               Ch05_01.h

//------------------------------------------------

#pragma once

// Ch05_01_fcpp.cpp

extern void CalcLeastSquares_Cpp(double* m, double* b, const double* x,

const double* y, size_t n);

extern void CalcLeastSquares_Iavx2(double* m, double* b, const double* x,

const double* y, size_t n);

// Ch05_01_misc.cpp

extern bool CheckArgs(const double* x, const double* y, size_t n);

extern void FillArrays(double* x, double* y, size_t n);

// Miscellaneous constants

const size_t c_Alignment = 32;

const double c_LsEpsilon = 1.0e-12;
```

## Ch05_01_misc.cpp
```cpp
//------------------------------------------------

//               Ch05_01_misc.cpp

//------------------------------------------------

#include 

#include `Ch05_01.h`

#include `AlignedMem.h`

#include `MT.h`

bool `CheckArgs`(const double* `x`, const double* `y`, size_t `n`)

{

if (`n` 

## Ch05_01_main.cpp
```cpp
#include 

#include `Ch05_01.h`

#include `AlignedMem.h`

static void `CalcLS`(void);

int main()

{

try

{

`CalcLS`();

}

catch (std::exception& `ex`)

{

std::cout  `x_aa`(`n`, `c_Alignment`);

AlignedArray `y_aa`(`n`, `c_Alignment`);

double* `x` = `x_aa`.Data();

double* `y` = `y_aa`.Data();

`FillArrays`(`x`, `y`, `n`);

double `m1`, `m2`;

double `b1`, `b2`;

`CalcLeastSquares_Cpp`(&`m1`, &`b1`, `x`, `y`, `n`);

`CalcLeastSquares_Iavx2`(&`m2`, &`b2`, `x`, `y`, `n`);

size_t `w` = 12;

const char `nl` = '\n';

std::cout 
```

## Ch05_01_fcpp.cpp
```cpp
#include 

#include 

#include `Ch05_01.h`

void `CalcLeastSquares_Cpp`(double* `m`, double* `b`, const double* `x`, const double* `y`, size_t `n`)

{

*`m` = 0.0;

*`b` = 0.0;

if (!`CheckArgs`(`x`, `y`, `n`))

throw std::runtime_error("`CalcLeastSquares_cpp()` `CheckArgs` failed");

double `sum_x` = 0.0, `sum_y` = 0.0, `sum_xx` = 0.0, `sum_xy` = 0.0;

for (size_t `i` = 0; `i` = `c_LsEpsilon`)

{

*`m` = (`n` * `sum_xy` - `sum_x` * `sum_y`) / `denom`;

*`b` = (`sum_xx` * `sum_y` - `sum_x` * `sum_xy`) / `denom`;

}

}

inline double `SumF64x4`(__m256d `x`)

{

double `sum`;

__m128d `temp0` = _mm256_extractf128_pd(`x`, 0);

__m128d `temp1` = _mm256_extractf128_pd(`x`, 1);

__m128d `temp2` = _mm_add_pd(`temp0`, `temp1`);

__m128d `temp3` = _mm_hadd_pd(`temp2`, `temp2`);

_mm_store_sd(&`sum`, `temp3`);

return `sum`;

}

void `CalcLeastSquares_Iavx2`(double* `m`, double* `b`, const double* `x`, const double* `y`, size_t `n`)

{

*`m` = 0.0;

*`b` = 0.0;

if (!`CheckArgs`(`x`, `y`, `n`))

throw std::runtime_error("`CalcLeastSquares_Iavx2()` `CheckArgs` failed");

__m256d `packed_sum_x` = _mm256_setzero_pd();

__m256d `packed_sum_y` = _mm256_setzero_pd();

__m256d `packed_sum_xx` = _mm256_setzero_pd();

__m256d `packed_sum_xy` = _mm256_setzero_pd();

size_t `i` = 0;

const size_t `num_simd_elements` = 4;

for (; `n` - `i` >= `num_simd_elements`; `i` += `num_simd_elements`)

{

__m256d `x_vals` = _mm256_load_pd(&`x`[`i`]);

__m256d `y_vals` = _mm256_load_pd(&`y`[`i`]);

`packed_sum_x` = _mm256_add_pd(`packed_sum_x`, `x_vals`);

`packed_sum_y` = _mm256_add_pd(`packed_sum_y`, `y_vals`);

`packed_sum_xx` = _mm256_fmadd_pd(`x_vals`, `x_vals`, `packed_sum_xx`);

`packed_sum_xy` = _mm256_fmadd_pd(`x_vals`, `y_vals`, `packed_sum_xy`);

}

// Reduce packed sum values to scalars

double `sum_x` = `SumF64x4`(`packed_sum_x`);

double `sum_y` = `SumF64x4`(`packed_sum_y`);

double `sum_xx` = `SumF64x4`(`packed_sum_xx`);

double `sum_xy` = `SumF64x4`(`packed_sum_xy`);

// Process final values

for (; `i` = `c_LsEpsilon`)

{

*`m` = (`n` * `sum_xy` - `sum_x` * `sum_y`) / `denom`;

*`b` = (`sum_xx` * `sum_y` - `sum_x` * `sum_xy`) / `denom`;

}

}
```

# 第五章 SIMD 编程技术

代码清单 5-1 中的第一个文件是头文件 `Ch05_01.h`，该文件包含此示例的函数声明。代码清单 5-1 中的下一个文件是 `Ch05_01_misc.cpp`，其中包含 `CheckArgs()` 和 `FillArrays()` 的函数定义。前者函数被最小二乘计算函数用于验证参数。后者函数包含用随机值填充两个双精度浮点测试数组的代码。文件 `Ch05_01.cpp` 包含函数 `CalcLS()`。该函数负责测试数组的分配和初始化、调用计算函数以及将结果流式输出到 `std::cout`。

`Ch05_01_fcpp.cpp` 中的第一个函数名为 `CalcLeastSquares_Cpp()`。该函数使用标准 C++ 语句计算最小二乘法的斜率和截距点，并作为对比参考。请注意，`CalcLeastSquares_Cpp()` 中的 for 循环仅包含四条可执行代码语句，这些语句对应之前定义的求和变量的计算公式。在执行 for 循环之后，`CalcLeastSquares_Cpp()` 会在计算最终斜率和截距点之前，验证 `fabs(denom) >= c_LsEpsilon` 是否为真。如果该表达式为假，则变量 `denom` 被认为过于接近零而无效。

紧随 `CalcLeastSquares_Cpp()` 之后的是一个名为 `SumF64x4()` 的简短内联辅助函数。该函数对 `__m256d` 数据类型中的四个双精度元素进行求和。

`CalcLeastSquares_Cpp()` 的 SIMD 对应版本名为 `CalcLeastSquares_Iavx2()`。在参数验证之后，`CalcLeastSquares_Iaxv2()` 使用四次连续的 `_mm256_setzero_pd()` 调用来初始化 `packed_sum_x`、`packed_sum_y`、`packed_sum_xx` 和 `packed_sum_xy`。`CalcLeastSquares_Iaxv2()` 中的第一个 for 循环每次迭代开始时，会调用两次 `_mm256_load_pd()`，分别将 `x[i:i+3]` 和 `y[i:i+3]` 加载到 `x_vals` 和 `y_vals` 中。然后，它使用 C++ SIMD 内联函数 `_mm256_add_pd()` 来更新 `packed_sum_x` 和 `packed_sum_y`。

接下来调用 `_mm256_fmadd_pd()`，该函数更新变量 `packed_sum_xx`。`CalcLeastSquares_Iavx2()` 使用此 C++ SIMD 内联函数，通过 FMA 运算计算 `packed_sum_xx[0:3] += x_vals[i:i+3] * x_vals[i:i+3]`。另一次对 `_mm256_fmadd_pd()` 的调用则更新变量 `packed_sum_xy`，并计算 `packed_sum_xy[0:3] += x_vals[i:i+3] * y_vals[i:i+3]`。在求和 for 循环之后，使用 `SumF64x4()` 将四个打包变量求和结果缩减为标量值。然后，函数 `CalcLeastSquares_Iaxv2()` 执行第二个 for 循环来处理任何剩余元素。斜率和均值的计算使用标量浮点运算完成。以下是源代码示例 Ch05_01 的结果：

```
CalcLeastSquares_Cpp 结果

斜率:       -1.00874909

截距:  196.22610714

CalcLeastSquares_Iavx2 结果

斜率:       -1.00874909

截距:  196.22610714
```

## 浮点矩阵

许多软件应用程序都广泛使用矩阵。例如，3D 计算机图形软件通常使用矩阵来执行常见的变换，如平移、缩放和旋转。当使用齐次坐标时，这些操作中的每一个都可以使用单个 4 × 4 矩阵高效地表示。通过矩阵乘法将一系列不同的变换矩阵合并成一个矩阵，也可以应用多个变换。这个组合矩阵通常应用于对象顶点数组。对于 3D 计算机图形（或类似）软件来说，尽快执行诸如矩阵-矩阵或矩阵-向量乘法之类的操作非常重要，因为 3D 模型通常包含数千或数百万个对象顶点。

在本节中，您将研究几个使用 C++ SIMD 内联函数执行常见矩阵操作的源代码示例。第一部分解释如何执行矩阵-矩阵乘法。第二和第三部分包含使用 4 × 4 矩阵和 4 × 1 向量演示矩阵-矩阵和矩阵-向量乘法的代码。最后一部分阐述矩阵求逆。

### 矩阵乘法

两个矩阵的乘积定义如下。设 **A** 是一个 *m × p* 矩阵，其中 *m* 和 *p* 分别表示行数和列数。设 **B** 是一个 *p × n* 矩阵。矩阵乘积 **C** = **AB** 是一个 *m × n* 矩阵，其中 **C** 中每个 *c(i, j)* 的值使用以下公式计算：

![矩阵乘法公式](img/519226_1_En_5_Chapter_TeX_Equg.png)

请注意，矩阵乘法公式使用从零开始的下标，因为这简化了将公式转换为 C++ 源代码的过程；大多数数学教科书使用从一开始的下标。

根据矩阵乘法的定义，**A** 的列数必须等于 **B** 的行数。例如，如果 **A** 是一个 3 × 4 矩阵，**B** 是一个 4 × 2 矩阵，则乘积 **AB** 是一个 3 × 2 矩阵，但乘积 **BA** 未定义。请注意，**C** 中的每个元素 *c(i, j)* 就是矩阵 **A** 的第 *i* 行与矩阵 **B** 的第 *j* 列的点积（或内积）。使用 FMA C++ SIMD 内联函数实现点积计算相对容易。

使用标量运算计算两个矩阵乘积的典型方法使用三个嵌套的 for 循环来实现先前定义的矩阵方程。使用 SIMD 技术时可以采用相同的方法，但需要进行一些小的修改。原因是，根据矩阵的大小，可能需要使用部分填充的 SIMD 数据类型来执行一部分计算。图 5-1 显示了矩阵 **C** (*m × n*) 的框图，它是矩阵 **A** (*m × p*) 和矩阵 **B** (*p × n*) 的乘积。请注意，**C** 每一行中的 SIMD 元素组（最右边的一个除外）包含八个元素。如果矩阵 **C** 的列数不是八的整数倍，则矩阵 **C** 中的每一行也将包含一个包含一到七个元素的剩余 SIMD 元素组。

![图 5-1](img/519226_1_En_5_Fig1_HTML.png)

图 5-1 矩阵 **C** (m × n) 的 SIMD 元素组

图 5-2 强调了在使用 SIMD 运算计算矩阵乘积时对剩余元素的处理。在此图中，假设矩阵 **A** 是 5 × 6，矩阵 **B** 是 6 × 10。**C** = **AB** 的第一行，其中矩阵 **C** 是 5 × 10，可以使用图 5-2 中所示的公式进行计算。请注意，矩阵元素 *c(0, 0)* 到 *c(0, 7)* 的计算可以使用八元素 SIMD 数据类型（如 `__m256`）来执行。第一行中的两个剩余元素 *c(0, 8)* 和 *c(0, 9)* 必须区别处理，因为元素少于八个。正如您将很快看到的，这些元素可以使用掩码加载和存储操作来计算。

![图 5-2](img/519226_1_En_5_Fig2_HTML.jpg)

图 5-2 矩阵乘积的 SIMD 公式（一行）

清单 5-2 显示了示例 Ch05_02 的源代码。此示例演示了如何使用两个矩阵和 FMA C++ SIMD 内联函数执行矩阵乘法。

```
//------------------------------------------------
//               Ch05_02.h
//------------------------------------------------
#pragma once
#include "MatrixF32.h"

// Ch05_02_fcpp.cpp
void MatrixMulF32_Cpp(MatrixF32& c, const MatrixF32& a, const MatrixF32& b);
void MatrixMulF32_Iavx2(MatrixF32& c, const MatrixF32& a, const MatrixF32& b);

// Ch05_02_misc.cpp
bool CheckArgs(const MatrixF32& c, const MatrixF32& a, const MatrixF32& b);
void InitMat(MatrixF32& c1, MatrixF32& c2, MatrixF32& a, MatrixF32& b);
void SaveResults(const MatrixF32& c1, const MatrixF32& c2, const MatrixF32& a, const MatrixF32& b);
```

# 清单 5-2 示例 Ch05_02

## Ch05_02_bm.cpp

```cpp
// Ch05_02_bm.cpp
void MatrixMulF32_bm(void);
```

## Ch05_02_misc.cpp

```cpp
// Ch05_02_misc.cpp
#include <fstream>
#include <iostream>
#include <string>

#include "Ch05_02.h"
#include "MT.h"

bool CheckArgs(const MatrixF32& c, const MatrixF32& a, const MatrixF32& b)
{
    size_t a_nrows = a.GetNumRows();
    size_t a_ncols = a.GetNumCols();
    size_t b_nrows = b.GetNumRows();
    size_t b_ncols = b.GetNumCols();
    size_t c_nrows = c.GetNumRows();
    size_t c_ncols = c.GetNumCols();

    if (a_ncols != b_nrows)
        return false;
    if (c_nrows != a_nrows)
        return false;
    if (c_ncols != b_ncols)
        return false;

    return true;
}

void InitMat(MatrixF32& c1, MatrixF32& c2, MatrixF32& a, MatrixF32& b)
{
    int rng_min = 2;
    int rng_max = 50;
    unsigned int rng_seed_a = 42;
    unsigned int rng_seed_b = 43;

    MT::FillMatrix(a.Data(), a.GetNumRows(), a.GetNumCols(), rng_min, rng_max, rng_seed_a, true);
    MT::FillMatrix(b.Data(), b.GetNumRows(), b.GetNumCols(), rng_min, rng_max, rng_seed_b, true);

    const int w = 8;
    c1.SetOstreamW(w);
    c2.SetOstreamW(w);
    a.SetOstreamW(w);
    b.SetOstreamW(w);
}

void SaveResults(const MatrixF32& c1, const MatrixF32& c2, const MatrixF32& a, const MatrixF32& b)
{
    const char nl = '\n';
    std::string fn("Ch05_02_MatrixMulF32_");
    fn += OS::GetComputerName();
    fn += std::string(".txt");
    std::ofstream ofs(fn);

    ofs << "a = " << nl << a << nl;
    ofs << "b = " << nl << b << nl;
    ofs << "c1 = " << nl << c1 << nl;
    ofs << "c2 = " << nl << c2 << nl;
}
```

## Ch05_02_main.cpp

```cpp
// Ch05_02_main.cpp
#include <iostream>
#include <exception>

#include "Ch05_02.h"

static void MatrixMulF32(void);

int main()
{
    try
    {
        MatrixMulF32();
        MatrixMulF32_bm();
    }
    catch (std::exception& ex)
    {
        std::cout << "main() exception: " << ex.what() << std::endl;
    }

    return 0;
}
```

## Ch05_02_Iavx2.cpp

```cpp
// Ch05_02_Iavx2.cpp
#include <cstdint>
#include <immintrin.h>
#include <stdexcept>

#include "Ch05_02.h"

const uint32_t ZR = 0;
const uint32_t MV = 0x80000000;

alignas(32) const uint32_t c_Mask0[8] {ZR, ZR, ZR, ZR, ZR, ZR, ZR, ZR};
alignas(32) const uint32_t c_Mask1[8] {MV, ZR, ZR, ZR, ZR, ZR, ZR, ZR};
alignas(32) const uint32_t c_Mask2[8] {MV, MV, ZR, ZR, ZR, ZR, ZR, ZR};
alignas(32) const uint32_t c_Mask3[8] {MV, MV, MV, ZR, ZR, ZR, ZR, ZR};
alignas(32) const uint32_t c_Mask4[8] {MV, MV, MV, MV, ZR, ZR, ZR, ZR};
alignas(32) const uint32_t c_Mask5[8] {MV, MV, MV, MV, MV, ZR, ZR, ZR};
alignas(32) const uint32_t c_Mask6[8] {MV, MV, MV, MV, MV, MV, ZR, ZR};
alignas(32) const uint32_t c_Mask7[8] {MV, MV, MV, MV, MV, MV, MV, ZR};

const uint32_t* c_MaskMovLUT[8]
{
    c_Mask0, c_Mask1, c_Mask2, c_Mask3, c_Mask4, c_Mask5, c_Mask6, c_Mask7
};

void MatrixMulF32_Cpp(MatrixF32& c, const MatrixF32& a, const MatrixF32& b)
{
    MatrixF32::Mul(c, a, b);
}

void MatrixMulF32_Iavx2(MatrixF32& c, const MatrixF32& a, const MatrixF32& b)
{
    if (!CheckArgs(c, a, b))
        throw std::runtime_error("MatrixMulF32_Iavx2() CheckArgs failed");

    const float* aa = a.Data();
    const float* bb = b.Data();
    float* cc = c.Data();
    size_t c_nrows = c.GetNumRows();
    size_t c_ncols = c.GetNumCols();
    size_t a_ncols = a.GetNumCols();
    size_t b_ncols = b.GetNumCols();
    const size_t num_simd_elements = 8;
    size_t num_residual_cols = c_ncols % num_simd_elements;
    __m256i res_mask = _mm256_load_si256((__m256i*)c_MaskMovLUT[num_residual_cols]);

    // 对 c 中的每一行重复执行
    for (size_t i = 0; i < c_nrows; i++)
    {
        size_t j = 0;
        // 当剩余列数大于等于 8 时重复执行
        while (j + num_simd_elements <= c_ncols)
        {
            __m256 c_vals = _mm256_setzero_ps();
            // 计算 c[i][j:j+7] 的乘积
            for (size_t k = 0; k < a_ncols; k++)
            {
                __m256 a_vals = _mm256_broadcast_ss(&aa[i * a_ncols + k]);
                __m256 b_vals = _mm256_loadu_ps(&bb[k * b_ncols + j]);
                c_vals = _mm256_fmadd_ps(a_vals, b_vals, c_vals);
            }
            _mm256_storeu_ps(&cc[i * c_ncols + j], c_vals);
            j += num_simd_elements;
        }

        if (num_residual_cols)
        {
            __m256 c_vals = _mm256_setzero_ps();
            for (size_t k = 0; k < a_ncols; k++)
            {
                __m256 a_vals = _mm256_broadcast_ss(&aa[i * a_ncols + k]);
                __m256 b_vals = _mm256_maskload_ps(&bb[k * b_ncols + j], res_mask);
                c_vals = _mm256_fmadd_ps(a_vals, b_vals, c_vals);
            }
            _mm256_maskstore_ps(&cc[i * c_ncols + j], res_mask, c_vals);
        }
    }
}
```

好的，作为一名高级文档工程师，我将严格遵循您提供的注意事项和示例格式，对给定文本进行排版。


### 源代码示例 Ch05_02 的结构与结果

从清单 5-2 中的文件 `Ch05_02.h` 开始，请注意函数声明使用了第 3 章（参见示例 Ch03_08）中介绍的 `MatrixF32` 类。接下来在清单 5-3 中是文件 `Ch05_02_misc.cpp`。该文件中的第一个函数名为 `CheckArgs()`。此函数用于验证 SIMD 计算代码所使用的矩阵的大小。该文件中的另外两个函数 `InitMat()` 和 `SaveResults()` 执行矩阵初始化和文件保存操作。在此示例中，计算出的矩阵乘积被写入一个文本文件，这避免了在使用大型矩阵时任何控制台屏幕大小的限制。文件 `Ch05_02.cpp` 包含函数 `MatrixMulF32()`，它为此示例执行测试用例初始化。此函数还调用了矩阵乘法计算和结果保存函数。

文件 `Ch05_02_fcpp.cpp` 以一系列名为 `c_Mask0` 到 `c_Mask7` 的八个数组开始。SIMD 矩阵乘法函数 `MatrixMulF32_Iavx2()` 使用这些数组对任何剩余列执行掩码加载和存储操作。稍后会详细介绍。`Ch05_02_fcpp.cpp` 中的第一个函数 `MatrixMulF32_Cpp()` 使用成员函数 `MatrixF32::Mul()` 来执行矩阵乘法，而不使用任何 SIMD 代码。`MatrixF32::Mul()` 中的代码使用传统的三层 for 循环结构来执行矩阵乘法方程中定义的计算。此函数的源代码未在清单 5-2 中显示，但包含在软件下载包中。

`MatrixMulF32_Iavx2()` 的 SIMD 对应函数名为 `MatrixMulF32_Iavx2()`。在参数验证之后，`MatrixMulF32_Iavx2()` 获取矩阵参数 `a`、`b` 和 `c` 的大小和缓冲区数据。然后它将 `num_simd_elements` 初始化为 8，将 `num_res_cols` 初始化为 `c_ncols % num_simd_elements`。随后对 `_mm256_load_si256()` 的调用使用 `num_res_cols` 来初始化 `res_mask`，该掩码在 for 循环中用于执行剩余列的掩码加载和存储。

`MatrixMulF32_Iavx2()` 中的矩阵乘积计算代码使用了三个 for 循环。最外层的 for 循环选择矩阵 `c` 中的目标行。以 `while` 语句开始的代码块计算元素 `c[i][j:j+7]`。请注意，只要 `j + num_simd_elements <= c_ncols` 为真，`while` 块就会重复执行。`while` 块的内部 for 循环使用 SIMD C++ 内联函数来执行 SIMD 点积计算。函数 `_mm256_broadcast_ss()` 从矩阵 `a` 加载所需的元素；函数 `_mm256_loadu_ps()` 从矩阵 `b` 加载一行；函数 `_mm256_fmadd_ps()` 计算乘积之和。请注意，这三个操作与图 5-2 中所示的操作相同。

以测试 `num_residual_cols` 开始的代码块计算矩阵 `c` 中任何剩余列的乘积。此块与前一个块的不同之处在于，它使用 C++ SIMD 内联函数 `_mm256_maskload_ps()` 和 `_mm256_maskstore_ps()` 来执行掩码加载和存储操作。函数 `_mm256_maskload_ps()` 仅当 `res_mask` 中相应元素的最高有效位设置为 1 时，才从指定的源缓冲区加载一个元素；否则，目标元素被设置为零。图 5-3 更详细地说明了 `_mm256_maskload_ps()` 的执行过程。函数 `_mm256_maskstore_ps()` 执行掩码存储操作，也在图 5-3 中进行了描绘。在 `MatrixMulF32_Iavx2()` 中，`res_mask` 的低阶 `num_residual_cols` 个元素被设置为 `0x80000000`，这确保了函数 `_mm256_maskload_ps()` 和 `_mm256_maskstore_ps()` 仅访问矩阵 `b` 和 `c` 的剩余列。

![图 5-3：`_mm256_maskload_ps()` 和 `_mm256_maskstore_ps()` 的执行](img/519226_1_En_5_Fig3_HTML.png)

#### Ch05_02 的输出结果

以下是源代码示例 Ch05_02 的结果：

```
Results for MatrixMulF32

Matrix compare passed

Results saved to file Ch05_02_MatrixMulF32_OXYGEN4.txt

Running benchmark function MatrixMulF32_bm - please wait

Benchmark times save to file Ch05_02_MatrixMulF32_bm_OXYGEN4.csv
```

表 5-1 显示了源代码示例 Ch05_02 的一些基准测试时间测量结果。这些测量是使用 250 × 250 的矩阵进行的。

##### 表 5-1：矩阵乘法（单精度）执行时间（微秒）

| CPU | `MatrixMulF32_Cpp()` | `MatrixMulF32_Iavx2()` |
| --- | --- | --- |
| Intel Core i7-8700K | 12339 | 1606 |
| Intel Core i5-11600K | 10411 | 1380 |

### 清单 5-3：双精度浮点矩阵乘法（Ch05_03）

清单 5-3 显示了源代码示例 Ch05_03 的 SIMD 计算代码，该示例执行双精度浮点矩阵乘法。

```cpp
//------------------------------------------------

//               Ch05_03_fcpp.cpp

//------------------------------------------------

#include 

#include 

#include "Ch05_03.h"

const uint64_t ZR = 0;

const uint64_t MV = 0x8000000000000000;

alignas(32) const uint64_t c_Mask0[4] {ZR, ZR, ZR, ZR};

alignas(32) const uint64_t c_Mask1[4] {MV, ZR, ZR, ZR};

alignas(32) const uint64_t c_Mask2[4] {MV, MV, ZR, ZR};

alignas(32) const uint64_t c_Mask3[4] {MV, MV, MV, ZR};

const uint64_t* c_MaskMovLUT[8]

{

c_Mask0, c_Mask1, c_Mask2, c_Mask3,

};

void MatrixMulF64_Cpp(MatrixF64& c, const MatrixF64& a, const MatrixF64& b)

{

MatrixF64::Mul(c, a, b);

}

void MatrixMulF64_Iavx2(MatrixF64& c, const MatrixF64& a, const MatrixF64& b)

{

if (!CheckArgs(c, a, b))

throw std::runtime_error("MatrixMulF64_Iavx2() CheckArgs failed");

const double* aa = a.Data();

const double* bb = b.Data();

double* cc = c.Data();

size_t c_nrows = c.GetNumRows();

size_t c_ncols = c.GetNumCols();

size_t a_ncols = a.GetNumCols();

size_t b_ncols = b.GetNumCols();

const size_t num_simd_elements = 4;

size_t num_residual_cols = c_ncols % num_simd_elements;

__m256i res_mask = _mm256_load_si256((__m256i*)c_MaskMovLUT[num_residual_cols]);

// Repeat for each row in c

for (size_t i = 0; i < c_nrows; i++)

{

size_t j = 0;

// Repeat while 4 or more columns remain

while (j + num_simd_elements <= c_ncols)

{

__m256d c_vals = _mm256_setzero_pd();
```


`MatrixMulF64_Iavx2()` 的布局与其单精度对应函数 `MatrixMulF32_Iavx2()` 大致相似。不同之处包括将 `num_simd_elements` 设置为 4 而不是 8，以及使用了 C++ SIMD 内联函数的双精度变体。还要注意，`res_mask` 使用了 64 位宽的整数。源代码示例 Ch05_03 的输出与 Ch05_02 相同。

清单 5-3

示例 Ch05_03

```
// Calculate products for c[i][j:j+3]
for (size_t k = 0; k < a_ncols; k++)
{
    __m256d a_vals = _mm256_broadcast_sd(&aa[i * a_ncols + k]);
    __m256d b_vals = _mm256_loadu_pd(&bb[k * b_ncols + j]);
    c_vals = _mm256_fmadd_pd(a_vals, b_vals, c_vals);
}
_mm256_storeu_pd(&cc[i * c_ncols + j], c_vals);
j += num_simd_elements;
}
if (num_residual_cols)
{
    __m256d c_vals = _mm256_setzero_pd();
    for (size_t k = 0; k < a_ncols; k++)
    {
        __m256d a_vals = _mm256_broadcast_sd(&aa[i * a_ncols + k]);
        __m256d b_vals = _mm256_maskload_pd(&bb[k * b_ncols + j], res_mask);
        c_vals = _mm256_fmadd_pd(a_vals, b_vals, c_vals);
    }
    _mm256_maskstore_pd(&cc[i * c_ncols + j], res_mask, c_vals);
}
}
}
```

### 矩阵（4 × 4）乘法

使用 4 × 4 矩阵进行矩阵乘法是许多程序中的另一项常见操作。对于此类小型矩阵，一些程序员更倾向于编写尺寸优化的矩阵乘法函数以提升性能。在本节中，你将学习如何编写针对 4 × 4 矩阵优化过的 SIMD 矩阵乘法函数。

如果将矩阵乘法方程显式展开为 4 × 4 矩阵乘法，则会得到图 5-4 所示的方程。与前两个示例一样，这些方程易于使用 FMA SIMD C++ 内联函数实现。请注意，这些方程可以在不使用任何 `for` 循环的情况下编写，这通常能带来性能提升。

![](img/519226_1_En_5_Fig4_HTML.jpg)

图 5-4

使用 4 × 4 矩阵的矩阵乘法方程

代码清单 5-4 展示了示例 Ch05_04 的源代码。该示例演示了使用单精度浮点值进行 4 × 4 矩阵乘法。

```cpp
//------------------------------------------------
//               Ch05_04.h
//------------------------------------------------
#pragma once
#include "MatrixF32.h"

// Ch05_04_fcpp.cpp
extern void MatrixMul4x4F32_Cpp(MatrixF32& c, const MatrixF32& a,
    const MatrixF32& b);
extern void MatrixMul4x4F32_Iavx2(MatrixF32& c, const MatrixF32& a,
    const MatrixF32& b);

// Ch05_04_misc.cpp
extern void InitMat(MatrixF32& c1, MatrixF32& c2, MatrixF32& a, MatrixF32& b);

// Ch05_04_bm.cpp
extern void MatrixMul4x4F32_bm(void);

//------------------------------------------------
//               Ch05_04_misc.cpp
//------------------------------------------------
#include "Ch05_04.h"

void InitMat(MatrixF32& c1, MatrixF32& c2, MatrixF32& a, MatrixF32& b)
{
    const float a_row0[] = { 10, 11, 12, 13 };
    const float a_row1[] = { 20, 21, 22, 23 };
    const float a_row2[] = { 30, 31, 32, 33 };
    const float a_row3[] = { 40, 41, 42, 43 };

    const float b_row0[] = { 100, 101, 102, 103 };
    const float b_row1[] = { 200, 201, 202, 203 };
    const float b_row2[] = { 300, 301, 302, 303 };
    const float b_row3[] = { 400, 401, 402, 403 };

    a.SetRow(0, a_row0);
    a.SetRow(1, a_row1);
    a.SetRow(2, a_row2);
    a.SetRow(3, a_row3);

    b.SetRow(0, b_row0);
    b.SetRow(1, b_row1);
    b.SetRow(2, b_row2);
    b.SetRow(3, b_row3);

    const int w = 12;
    const char* delim = "  ";

    c1.SetOstream(w, delim);
    c2.SetOstream(w, delim);
    a.SetOstream(w, delim);
    b.SetOstream(w, delim);
}

//------------------------------------------------
//               Ch05_04.cpp
//------------------------------------------------
#include 
#include 
#include "Ch05_04.h"

static void MatrixMul4x4F32(void);

int main()
{
    try
    {
        MatrixMul4x4F32();
        MatrixMul4x4F32_bm();
    }
    catch (std::exception& ex)
    {
        std::cout 
        return 1;
    }

    return 0;
}

//------------------------------------------------
//               Ch05_04_fcpp.cpp
//------------------------------------------------
#include "Ch05_04.h"

void MatrixMul4x4F32_Cpp(MatrixF32& c, const MatrixF32& a, const MatrixF32& b)
{
    MatrixF32::Mul4x4(c, a, b);
}

void MatrixMul4x4F32_Iavx2(MatrixF32& c, const MatrixF32& a, const MatrixF32& b)
{
    const float* aa = a.Data();
    const float* bb = b.Data();
    float* cc = c.Data();

    // 加载矩阵 b 的行
    __m128 b_row0 = _mm_load_ps(&bb[0]);
    __m128 b_row1 = _mm_load_ps(&bb[4]);
    __m128 b_row2 = _mm_load_ps(&bb[8]);
    __m128 b_row3 = _mm_load_ps(&bb[12]);

    // 计算 c_row0
    __m128 a_00 = _mm_broadcast_ss(&aa[0]);         // a[0][0]
    __m128 a_01 = _mm_broadcast_ss(&aa[1]);         // a[0][1]
    __m128 a_02 = _mm_broadcast_ss(&aa[2]);         // a[0][2]
    __m128 a_03 = _mm_broadcast_ss(&aa[3]);         // a[0][3]

    __m128 c_row0 = _mm_mul_ps(a_00, b_row0);
    c_row0 = _mm_fmadd_ps(a_01, b_row1, c_row0);
    c_row0 = _mm_fmadd_ps(a_02, b_row2, c_row0);
    c_row0 = _mm_fmadd_ps(a_03, b_row3, c_row0);
}
```

# 代码清单 5-4 示例 Ch05_04

```cpp
_mm_store_ps(&cc[0], c_row0);

// 计算 c_row1
__m128 a_10 = _mm_broadcast_ss(&aa[4]);         // a[1][0]
__m128 a_11 = _mm_broadcast_ss(&aa[5]);         // a[1][1]
__m128 a_12 = _mm_broadcast_ss(&aa[6]);         // a[1][2]
__m128 a_13 = _mm_broadcast_ss(&aa[7]);         // a[1][3]
__m128 c_row1 = _mm_mul_ps(a_10, b_row0);
c_row1 = _mm_fmadd_ps(a_11, b_row1, c_row1);
c_row1 = _mm_fmadd_ps(a_12, b_row2, c_row1);
c_row1 = _mm_fmadd_ps(a_13, b_row3, c_row1);
_mm_store_ps(&cc[4], c_row1);

// 计算 c_row2
__m128 a_20 = _mm_broadcast_ss(&aa[8]);         // a[2][0]
__m128 a_21 = _mm_broadcast_ss(&aa[9]);         // a[2][1]
__m128 a_22 = _mm_broadcast_ss(&aa[10]);        // a[2][2]
__m128 a_23 = _mm_broadcast_ss(&aa[11]);        // a[2][3]
__m128 c_row2 = _mm_mul_ps(a_20, b_row0);
c_row2 = _mm_fmadd_ps(a_21, b_row1, c_row2);
c_row2 = _mm_fmadd_ps(a_22, b_row2, c_row2);
c_row2 = _mm_fmadd_ps(a_23, b_row3, c_row2);
_mm_store_ps(&cc[8], c_row2);

// 计算 c_row3
__m128 a_30 = _mm_broadcast_ss(&aa[12]);        // a[3][0]
__m128 a_31 = _mm_broadcast_ss(&aa[13]);        // a[3][1]
__m128 a_32 = _mm_broadcast_ss(&aa[14]);        // a[3][2]
__m128 a_33 = _mm_broadcast_ss(&aa[15]);        // a[3][3]
__m128 c_row3 = _mm_mul_ps(a_30, b_row0);
c_row3 = _mm_fmadd_ps(a_31, b_row1, c_row3);
c_row3 = _mm_fmadd_ps(a_32, b_row2, c_row3);
c_row3 = _mm_fmadd_ps(a_33, b_row3, c_row3);
_mm_store_ps(&cc[12], c_row3);
}
```

在清单 5-4 中，文件 `Ch05_04.h` 和 `Ch05_04_misc.cpp` 包含了函数声明和矩阵初始化函数 `InitMat()`。位于文件 `Ch05_04.cpp` 中的函数 `MatrixMul4x4F32()` 执行了现在熟悉的测试用例设置并将结果流式输出到 `std::cout`。该函数还比较了由矩阵乘法计算函数生成的乘积。

文件 `Ch05_04_fcpp.cpp` 包含了矩阵乘法函数 `MatrixMul4x4F32_Cpp()` 和 `MatrixMul4x4F32_Iavx2()`。函数 `MatrixMul4x4F32_Cpp()` 使用函数 `MatrixF32::Mul4x4()` 来执行矩阵乘法。该函数采用了标准 C++ 语句，但已针对 4 × 4 矩阵进行了优化。函数 `MatrixMul4x4F32_Iavx2()` 使用 C++ SIMD 内联函数实现了先前定义的 4 × 4 矩阵乘法方程。请注意，该函数在执行计算时没有任何 for 循环，这提高了性能。消除 for 循环，特别是那些迭代次数是编译时常量的循环，被称为循环展开（或循环松解）。循环展开经常用于 SIMD 计算函数中以加速性能。同样的技术也可以应用于标准 C++ 代码。循环展开的缺点是代码体积更大。

以下是源代码示例 `Ch05_04` 的结果：

```
Results for MatrixMul4x4F32

Matrix a
10.0          11.0          12.0          13.0
20.0          21.0          22.0          23.0
30.0          31.0          32.0          33.0
40.0          41.0          42.0          43.0

Matrix b
100.0         101.0         102.0         103.0
200.0         201.0         202.0         203.0
300.0         301.0         302.0         303.0
400.0         401.0         402.0         403.0

Matrix c1
12000.0       12046.0       12092.0       12138.0
22000.0       22086.0       22172.0       22258.0
32000.0       32126.0       32252.0       32378.0
42000.0       42166.0       42332.0       42498.0

Matrix c2
12000.0       12046.0       12092.0       12138.0
22000.0       22086.0       22172.0       22258.0
32000.0       32126.0       32252.0       32378.0
42000.0       42166.0       42332.0       42498.0

Matrix compare passed

Running benchmark function MatrixMul4x4F32_bm - please wait
Benchmark times save to file Ch05_04_MatrixMul4x4F32_bm_OXYGEN4.csv
```

## 表 5-2 矩阵乘法（4 × 4，单精度）执行时间（微秒），1,000,000 次乘法

| CPU | `MatrixMul4x4F32_Cpp()` | `MatrixMul4x4F32_Iavx2()` |
| --- | --- | --- |
| Intel Core i7-8700K | 15101 | 3227 |
| Intel Core i5-11600K | 14273 | 2734 |

清单 5-5 展示了源代码示例 `Ch05_05` 的 SIMD 计算代码，该示例演示了使用双精度浮点元素进行 4 × 4 矩阵乘法。

```cpp
//------------------------------------------------
//               Ch05_05_fcpp.cpp
//------------------------------------------------

#include <immintrin.h>
#include "Ch05_05.h"

void MatrixMul4x4F64_Cpp(MatrixF64& c, const MatrixF64& a, const MatrixF64& b)
{
    MatrixF64::Mul4x4(c, a, b);
}

void MatrixMul4x4F64_Iavx2(MatrixF64& c, const MatrixF64& a, const MatrixF64& b)
{
    const double* aa = a.Data();
    const double* bb = b.Data();
    double* cc = c.Data();

    // Load rows of matrix b
    __m256d b_row0 = _mm256_load_pd(&bb[0]);
    __m256d b_row1 = _mm256_load_pd(&bb[4]);
```

### 清单 5-5 示例 Ch05_05

函数 `MatrixMul4x4F32_Iavx2()` 和 `MatrixMul4x4F64_Iavx2()` 之间的主要区别在于，后者使用了 `__m256d` 数据类型和 C++ SIMD 计算函数的 `_pd` 变体。源代码示例 Ch05_05 的输出与 Ch05_04 相同。

#### 矩阵（4 × 4）向量乘法

另一种常见的矩阵运算是计算 4 × 4 矩阵与 4 × 1 向量的乘积。在 3D 计算机图形学中，这类计算被普遍用于使用齐次坐标执行仿射变换（例如，平移、旋转和缩放）。图 5-5 展示了计算 4 × 4 矩阵与 4 × 1 向量乘积所需的方程。请注意，这些方程使用了指定矩阵的列。

![](img/519226_1_En_5_Fig5_HTML.jpg)

**图 5-5** 计算矩阵（4 × 4）与向量（4 × 1）乘积所需的方程

清单 5-6 展示了示例 Ch05_06 的源代码。该示例演示了使用单精度浮点值的矩阵-向量（4 × 4 和 4 × 1）乘法。

```cpp
//------------------------------------------------
//               Ch05_06.h
//------------------------------------------------
#pragma once
#include
#include "MatrixF32.h"

struct Vec4x1_F32
{
    float W, X, Y, Z;
};

// Ch05_06_fcpp.cpp
extern void MatVecMulF32_Cpp(Vec4x1_F32* vec_b, const MatrixF32& m,
    const Vec4x1_F32* vec_a, size_t num_vec);
extern void MatVecMulF32_Iavx2(Vec4x1_F32* vec_b, const MatrixF32& m,
    const Vec4x1_F32* vec_a, size_t num_vec);

// Ch05_06_misc.cpp
extern bool CheckArgs(const Vec4x1_F32* vec_b, const MatrixF32& m,
    const Vec4x1_F32* vec_a, size_t num_vec);
extern void Init(MatrixF32& m, Vec4x1_F32* va, size_t num_vec);
extern bool VecCompare(const Vec4x1_F32* v1, const Vec4x1_F32* v2);

// Ch05_06_bm.cpp
extern void MatrixVecMulF32_bm(void);

// 其他常量
const size_t c_Alignment = 32;
const int c_RngMinVal = 1;
const int c_RngMaxVal = 500;
const unsigned int c_RngSeedVal = 187;

//------------------------------------------------
//               Ch05_06_misc.cpp
//------------------------------------------------
#include
#include
#include "Ch05_06.h"
#include "MatrixF32.h"
#include "AlignedMem.h"

bool CheckArgs(const Vec4x1_F32* vec_b, const MatrixF32& m,
    const Vec4x1_F32* vec_a, size_t num_vec)
{
    if (num_vec == 0)
        return false;
    if (m.GetNumRows() != 4 || m.GetNumCols() != 4)
        return false;
```

`__m256d b_row2 = _mm256_load_pd(&bb[8]);`

`__m256d b_row3 = _mm256_load_pd(&bb[12]);`

```cpp
// Calculate c_row0
__m256d a_00 = _mm256_broadcast_sd(&aa[0]);         // a[0][0]
__m256d a_01 = _mm256_broadcast_sd(&aa[1]);         // a[0][1]
__m256d a_02 = _mm256_broadcast_sd(&aa[2]);         // a[0][2]
__m256d a_03 = _mm256_broadcast_sd(&aa[3]);         // a[0][3]
__m256d c_row0 = _mm256_mul_pd(a_00, b_row0);
c_row0 = _mm256_fmadd_pd(a_01, b_row1, c_row0);
c_row0 = _mm256_fmadd_pd(a_02, b_row2, c_row0);
c_row0 = _mm256_fmadd_pd(a_03, b_row3, c_row0);
_mm256_store_pd(&cc[0], c_row0);

// Calculate c_row1
__m256d a_10 = _mm256_broadcast_sd(&aa[4]);         // a[1][0]
__m256d a_11 = _mm256_broadcast_sd(&aa[5]);         // a[1][1]
__m256d a_12 = _mm256_broadcast_sd(&aa[6]);         // a[1][2]
__m256d a_13 = _mm256_broadcast_sd(&aa[7]);         // a[1][3]
__m256d c_row1 = _mm256_mul_pd(a_10, b_row0);
c_row1 = _mm256_fmadd_pd(a_11, b_row1, c_row1);
c_row1 = _mm256_fmadd_pd(a_12, b_row2, c_row1);
c_row1 = _mm256_fmadd_pd(a_13, b_row3, c_row1);
_mm256_store_pd(&cc[4], c_row1);

// Calculate c_row2
__m256d a_20 = _mm256_broadcast_sd(&aa[8]);         // a[2][0]
__m256d a_21 = _mm256_broadcast_sd(&aa[9]);         // a[2][1]
__m256d a_22 = _mm256_broadcast_sd(&aa[10]);        // a[2][2]
__m256d a_23 = _mm256_broadcast_sd(&aa[11]);        // a[2][3]
__m256d c_row2 = _mm256_mul_pd(a_20, b_row0);
c_row2 = _mm256_fmadd_pd(a_21, b_row1, c_row2);
c_row2 = _mm256_fmadd_pd(a_22, b_row2, c_row2);
c_row2 = _mm256_fmadd_pd(a_23, b_row3, c_row2);
_mm256_store_pd(&cc[8], c_row2);

// Calculate c_row3
__m256d a_30 = _mm256_broadcast_sd(&aa[12]);        // a[3][0]
__m256d a_31 = _mm256_broadcast_sd(&aa[13]);        // a[3][1]
__m256d a_32 = _mm256_broadcast_sd(&aa[14]);        // a[3][2]
__m256d a_33 = _mm256_broadcast_sd(&aa[15]);        // a[3][3]
__m256d c_row3 = _mm256_mul_pd(a_30, b_row0);
c_row3 = _mm256_fmadd_pd(a_31, b_row1, c_row3);
c_row3 = _mm256_fmadd_pd(a_32, b_row2, c_row3);
c_row3 = _mm256_fmadd_pd(a_33, b_row3, c_row3);
_mm256_store_pd(&cc[12], c_row3);
}
```

## 代码
```cpp
if (!AlignedMem::IsAligned(m.Data(), c_Alignment))
    return false;

if (!AlignedMem::IsAligned(vec_a, c_Alignment))
    return false;

if (!AlignedMem::IsAligned(vec_b, c_Alignment))
    return false;

return true;
}

void Init(MatrixF32& m, Vec4x1_F32* va, size_t num_vec)
{
const float a_row0[] = { 2.0,  7.0,  8.0,  3.0 };
const float a_row1[] = { 11.0, 14.0, 16.0, 10.0 };
const float a_row2[] = { 24.0, 21.0, 27.0, 29.0 };
const float a_row3[] = { 31.0, 34.0, 38.0, 33.0 };

m.SetRow(0, a_row0);
m.SetRow(1, a_row1);
m.SetRow(2, a_row2);
m.SetRow(3, a_row3);

std::mt19937 rng {c_RngSeedVal};
std::uniform_int_distribution dist {c_RngMinVal, c_RngMaxVal};

for (size_t i = 0; i < num_vec; i++)
{
    va[i].W = (float) dist(rng);
    va[i].X = (float) dist(rng);
    va[i].Y = (float) dist(rng);
    va[i].Z = (float) dist(rng);
}

if (num_vec >= 4)
{
    // 使用已知值进行测试和调试
    va[0].W =  5; va[0].X =  6; va[0].Y =  7; va[0].Z =  8;
    va[1].W = 15; va[1].X = 16; va[1].Y = 17; va[1].Z = 18;
    va[2].W = 25; va[2].X = 26; va[2].Y = 27; va[2].Z = 28;
    va[3].W = 35; va[3].X = 36; va[3].Y = 37; va[3].Z = 38;
}
}

bool VecCompare(const Vec4x1_F32* v1, const Vec4x1_F32* v2)
{
static const float epsilon = 1.0e-12f;

bool b0 = (fabs(v1->W - v2->W) < epsilon);
bool b1 = (fabs(v1->X - v2->X) < epsilon);
bool b2 = (fabs(v1->Y - v2->Y) < epsilon);
bool b3 = (fabs(v1->Z - v2->Z) < epsilon);

return b0 && b1 && b2 && b3;
}
```

## Ch05_06.cpp
```cpp
//------------------------------------------------
//               Ch05_06.cpp
//------------------------------------------------
#include <iostream>
#include <iomanip>
#include <stdexcept>
#include "Ch05_06.h"
#include "MatrixF32.h"
#include "AlignedMem.h"

static void MatrixVecMulF32(void);

int main()
{
try
{
    MatrixVecMulF32();
    MatrixVecMulF32_bm();
}
catch (std::exception& ex)
{
    std::cout << "异常错误: " << ex.what() << '\n';
}

return 0;
}

static void MatrixVecMulF32(void)
{
const size_t num_vec = 4;
MatrixF32 m(4, 4);

AlignedArray<Vec4x1_F32> vec_a_aa(num_vec, c_Alignment);
AlignedArray<Vec4x1_F32> vec_b1_aa(num_vec, c_Alignment);
AlignedArray<Vec4x1_F32> vec_b2_aa(num_vec, c_Alignment);

Vec4x1_F32* vec_a = vec_a_aa.Data();
Vec4x1_F32* vec_b1 = vec_b1_aa.Data();
Vec4x1_F32* vec_b2 = vec_b2_aa.Data();

Init(m, vec_a, num_vec);
MatVecMulF32_Cpp(vec_b1, m, vec_a, num_vec);
MatVecMulF32_Iavx2(vec_b2, m, vec_a, num_vec);

const unsigned int w = 8;
std::cout << "\n---------- 结果 MatVecMulF32 ----------\n";
for (size_t i = 0; i < num_vec; i++)
{
    std::cout << "向量 " << i << ": ";
    std::cout << std::setw(w) << vec_b1[i].W << " ";
    std::cout << std::setw(w) << vec_b1[i].X << " ";
    std::cout << std::setw(w) << vec_b1[i].Y << " ";
    std::cout << std::setw(w) << vec_b1[i].Z << " ";
    std::cout << "  (Cpp)";

    std::cout << std::setw(w) << vec_b2[i].W << " ";
    std::cout << std::setw(w) << vec_b2[i].X << " ";
    std::cout << std::setw(w) << vec_b2[i].Y << " ";
    std::cout << std::setw(w) << vec_b2[i].Z << " ";
    std::cout << "  (Iavx2)";

    if (VecCompare(&vec_b1[i], &vec_b2[i]))
        std::cout << "  通过";
    else
        std::cout << "  失败";

    std::cout << '\n';
}
}
```

## Ch05_06_fcpp.cpp
```cpp
//------------------------------------------------
//               Ch05_06_fcpp.cpp
//------------------------------------------------
#include <iostream>
#include <iomanip>
#include <stdexcept>
#include "Ch05_06.h"
#include "MatrixF32.h"
#include "AlignedMem.h"

void MatVecMulF32_Cpp(Vec4x1_F32* vec_b, const MatrixF32& m,
                       const Vec4x1_F32* vec_a, size_t num_vec)
{
if (!CheckArgs(vec_b, m, vec_a, num_vec))
    throw std::runtime_error("MatVecMulF32_Cpp() - CheckArgs 失败");

const float* mm = m.Data();

// 计算矩阵-向量乘积
for (size_t i = 0; i < num_vec; i++)
{
    vec_b[i].W =  mm[0] * vec_a[i].W + mm[1] * vec_a[i].X;
    vec_b[i].W += mm[2] * vec_a[i].Y + mm[3] * vec_a[i].Z;

    vec_b[i].X =  mm[4] * vec_a[i].W + mm[5] * vec_a[i].X;
    vec_b[i].X += mm[6] * vec_a[i].Y + mm[7] * vec_a[i].Z;

    vec_b[i].Y =  mm[8] * vec_a[i].W + mm[9] * vec_a[i].X;
    vec_b[i].Y += mm[10] * vec_a[i].Y + mm[11] * vec_a[i].Z;

    vec_b[i].Z =  mm[12] * vec_a[i].W + mm[13] * vec_a[i].X;
```

```markdown
# 清单 5-6 示例 Ch05_06

在清单 5-6 的开头部分，声明了一个名为 `Vec4x1_F32` 的结构体。该结构体包含了一个 4×1 列向量的分量。文件 `Ch05_06_misc.cpp` 包含了辅助函数 `CheckArgs()`、`Init()` 和 `VecCompare()`。文件 `Ch05_06.cpp` 中的 `MatrixVecMulF32()` 函数包含了分配所需数据结构的代码，并将结果输出到 `std::cout`。

`Ch05_06_fcpp.cpp` 中的第一个函数 `MatVecMulF32_Cpp()` 使用标准 C++ 语句执行矩阵-向量乘法运算。`for` 循环内的语句实现了图 5-5 所示的方程。

函数 `MatVecMulF32_Iavx2()` 的执行始于四次 `_mm_load_ps()` 调用，用于加载矩阵 `m`。随后是一系列对 `_mm_unpacklo_ps()`、`_mm_unpackhi_ps()`、`_mm_movelh_ps()` 和 `_mm_movelh_ps()` 的调用。这些 C++ SIMD 内联函数对矩阵 `m` 进行转置，以获取如图 5-6 所示的列。在该图中，请注意函数 `_mm_unpacklo_ps()` 交错排列 `m_row0` 和 `m_row1`（或 `m_row2` 和 `m_row3`）的低阶元素。函数 `_mm_unpackhi_ps()` 类似，但交错排列的是高阶元素。C++ SIMD 内联函数 `_mm_movelh_ps()` 将第二个参数的两个低阶元素复制到第一个参数的两个高阶元素位置。函数 `_mm_movehl_ps()` 将第二个参数的两个高阶元素复制到第一个参数的两个低阶元素位置。

![图 5-6：4×4 矩阵的转置（单精度浮点数）](img/519226_1_En_5_Fig6_HTML.png)

`MatVecMulF32_Iavx2()` 中的 `for` 循环使用 C++ SIMD 内联函数 `_mm_broadcast_ss()` 来加载当前向量的分量。下一个代码块使用 C++ SIMD 内联函数 `_mm_mul_ps()` 和 `_mm_fmadd_ps()` 计算矩阵-向量乘积。`for` 循环中的最后一个函数调用 `_mm_store_ps()` 用于保存结果向量。以下是源代码示例 Ch05_06 的结果：

```
Results for MatrixVecMulF32

Test case #0
vec_b1:      132.0      331.0      667.0      889.0
vec_b2:      132.0      331.0      667.0      889.0
Test case #1
vec_b1:      332.0      841.0     1677.0     2249.0
vec_b2:      332.0      841.0     1677.0     2249.0
Test case #2
vec_b1:      532.0     1351.0     2687.0     3609.0
vec_b2:      532.0     1351.0     2687.0     3609.0
Test case #3
vec_b1:      732.0     1861.0     3697.0     4969.0
vec_b2:      732.0     1861.0     3697.0     4969.0
Test case #4
vec_b1:     5950.0    14244.0    26196.0    36423.0
vec_b2:     5950.0    14244.0    26196.0    36423.0
Test case #5
vec_b1:     8287.0    19345.0    37201.0    50650.0
vec_b2:     8287.0    19345.0    37201.0    50650.0
Test case #6
vec_b1:     4595.0    13620.0    29061.0    37446.0
vec_b2:     4595.0    13620.0    29061.0    37446.0
Test case #7
vec_b1:     6669.0    16201.0    32808.0    43721.0
vec_b2:     6669.0    16201.0    32808.0    43721.0
Test case #8
vec_b1:     6027.0    15470.0    29761.0    41049.0
vec_b2:     6027.0    15470.0    29761.0    41049.0
Test case #9
vec_b1:     3161.0     9451.0    21536.0    27204.0
vec_b2:     3161.0     9451.0    21536.0    27204.0

Running benchmark function MatrixVecMulF32_bm - please wait
Benchmark times save to file Ch05_06_MatrixVecMulF32_bm_OXYGEN4.csv
```

## 示例代码 Ch05_06

```cpp
vec_b[i].Z += mm[14] * vec_a[i].Y + mm[15] * vec_a[i].Z;
}

void MatVecMulF32_Iavx2(Vec4x1_F32* vec_b, const MatrixF32& m,
                        const Vec4x1_F32* vec_a, size_t num_vec)
{
    if (!CheckArgs(vec_b, m, vec_a, num_vec))
        throw std::runtime_error("MatVecMulF32_Iavx2() - CheckArgs 失败");

    // 加载矩阵 m
    const float* mm = m.Data();
    __m128 m_row0 = _mm_load_ps(&mm[0]);
    __m128 m_row1 = _mm_load_ps(&mm[4]);
    __m128 m_row2 = _mm_load_ps(&mm[8]);
    __m128 m_row3 = _mm_load_ps(&mm[12]);

    // 转置 m 以获取列
    __m128 temp0 = _mm_unpacklo_ps(m_row0, m_row1);
    __m128 temp1 = _mm_unpackhi_ps(m_row0, m_row1);
    __m128 temp2 = _mm_unpacklo_ps(m_row2, m_row3);
    __m128 temp3 = _mm_unpackhi_ps(m_row2, m_row3);

    __m128 m_col0 = _mm_movelh_ps(temp0, temp2);
    __m128 m_col1 = _mm_movehl_ps(temp2, temp0);
    __m128 m_col2 = _mm_movelh_ps(temp1, temp3);
    __m128 m_col3 = _mm_movehl_ps(temp3, temp1);

    for (size_t i = 0; i < num_vec; i += 1)
    {
        // 广播下一个 vec_a 的分量
        __m128 w_vals = _mm_broadcast_ss((float*)&vec_a[i].W);
        __m128 x_vals = _mm_broadcast_ss((float*)&vec_a[i].X);
        __m128 y_vals = _mm_broadcast_ss((float*)&vec_a[i].Y);
        __m128 z_vals = _mm_broadcast_ss((float*)&vec_a[i].Z);

        // 计算并保存矩阵-向量乘积
        __m128 vec_b_vals = _mm_mul_ps(m_col0, w_vals);
        vec_b_vals = _mm_fmadd_ps(m_col1, x_vals, vec_b_vals);
        vec_b_vals = _mm_fmadd_ps(m_col2, y_vals, vec_b_vals);
        vec_b_vals = _mm_fmadd_ps(m_col3, z_vals, vec_b_vals);

        _mm_store_ps((float*)&vec_b[i], vec_b_vals);
    }
}
```

表 5-3 显示了源代码示例 Ch05_06 的基准测试时间测量结果。

**表 5-3**

矩阵-向量（4×4，4×1）乘法执行时间（微秒），1,000,000 个向量

| CPU | `MatVecMulF32_Cpp()` | `MatVecMulF32_Iavx2()` |
| --- | --- | --- |
| Intel Core i7-8700K | 5344 | 1588 |
| Intel Core i5-11600K | 5103 | 1155 |

清单 5-7 展示了源代码示例 Ch05_07 的计算代码，该示例是示例 Ch05_06 的双精度浮点数版本。

## 清单 5-7

### 示例 Ch05_07

```cpp
//------------------------------------------------
//               Ch05_07_fcpp.cpp
//------------------------------------------------

#include 
#include 
#include 
#include "Ch05_07.h"
#include "MatrixF64.h"
#include "AlignedMem.h"

void MatVecMulF64_Cpp(Vec4x1_F64* vec_b, MatrixF64& m,
    Vec4x1_F64* vec_a, size_t num_vec)
{
    if (!CheckArgs(vec_b, m, vec_a, num_vec))
        throw std::runtime_error("MatVecMulF64_Cpp() - CheckArgs failed");

    const double* mm = m.Data();

    // Calculate matrix-vector products
    for (size_t i = 0; i < num_vec; i++)
    {
        vec_b[i].W =  mm[0] * vec_a[i].W + mm[1] * vec_a[i].X;
        vec_b[i].W += mm[2] * vec_a[i].Y + mm[3] * vec_a[i].Z;

        vec_b[i].X =  mm[4] * vec_a[i].W + mm[5] * vec_a[i].X;
        vec_b[i].X += mm[6] * vec_a[i].Y + mm[7] * vec_a[i].Z;

        vec_b[i].Y =  mm[8] * vec_a[i].W + mm[9] * vec_a[i].X;
        vec_b[i].Y += mm[10] * vec_a[i].Y + mm[11] * vec_a[i].Z;

        vec_b[i].Z =  mm[12] * vec_a[i].W + mm[13] * vec_a[i].X;
        vec_b[i].Z += mm[14] * vec_a[i].Y + mm[15] * vec_a[i].Z;
    }
}

void MatVecMulF64_Iavx2(Vec4x1_F64* vec_b, MatrixF64& m,
    Vec4x1_F64* vec_a, size_t num_vec)
{
    if (!CheckArgs(vec_b, m, vec_a, num_vec))
        throw std::runtime_error("MatVecMulF64_Iavx2() - CheckArgs failed");

    // Load matrix m
    const double* mm = m.Data();
    __m256d m_row0 = _mm256_load_pd(&mm[0]);
    __m256d m_row1 = _mm256_load_pd(&mm[4]);
    __m256d m_row2 = _mm256_load_pd(&mm[8]);
    __m256d m_row3 = _mm256_load_pd(&mm[12]);

    // Transpose m to get columns
    __m256d temp0 = _mm256_unpacklo_pd(m_row0, m_row1);
    __m256d temp1 = _mm256_unpackhi_pd(m_row0, m_row1);
    __m256d temp2 = _mm256_unpacklo_pd(m_row2, m_row3);
    __m256d temp3 = _mm256_unpackhi_pd(m_row2, m_row3);

    __m256d m_col0 = _mm256_permute2f128_pd(temp0, temp2, 0x20);
    __m256d m_col1 = _mm256_permute2f128_pd(temp1, temp3, 0x20);
    __m256d m_col2 = _mm256_permute2f128_pd(temp0, temp2, 0x31);
    __m256d m_col3 = _mm256_permute2f128_pd(temp1, temp3, 0x31);

    for (size_t i = 0; i < num_vec; i += 1)
    {
        // Broadcast components of next vec_a
        __m256d w_vals = _mm256_broadcast_sd((double*)&vec_a[i].W);
        __m256d x_vals = _mm256_broadcast_sd((double*)&vec_a[i].X);
        __m256d y_vals = _mm256_broadcast_sd((double*)&vec_a[i].Y);
        __m256d z_vals = _mm256_broadcast_sd((double*)&vec_a[i].Z);

        // Calculate and save 2 matrix-vector products
        __m256d vec_b_vals = _mm256_mul_pd(m_col0, w_vals);
        vec_b_vals = _mm256_fmadd_pd(m_col1, x_vals, vec_b_vals);
        vec_b_vals = _mm256_fmadd_pd(m_col2, y_vals, vec_b_vals);
        vec_b_vals = _mm256_fmadd_pd(m_col3, z_vals, vec_b_vals);
        _mm256_store_pd((double*)&vec_b[i], vec_b_vals);
    }
}
```

## 比较

`MatVecMulF32_Iavx2()` 和 `MatVecMulF64_Iavx2()` 之间一个值得注意的区别在于转置矩阵 `m` 的代码。由于 C++ SIMD 内联函数 `_mm_movelh_ps()` 和 `_mm_movelh_ps()` 没有双精度变体，函数 `MatVecMulF64_Iavx2()` 改用 C++ SIMD 内联函数 `_mm256_permute2f128_pd()`。该函数根据指定的控制掩码对指定的 `__m256d` 对象的双精度元素进行排列。控制掩码的低半字节指定将哪个 128 位宽的数据块（即两个双精度元素）复制到目标 `__m256d` 对象的低阶 128 位。同样，控制掩码的高半字节选择用于目标对象高阶 128 位的 128 位宽数据块。图 5-7 更详细地说明了这些排列。源代码示例 `Ch05_07` 的结果与 `Ch05_06` 相同。

![](img/519226_1_En_5_Fig7_HTML.png)
图 5-7：使用 `_mm256_permute2f128_pd()` 进行打包双精度浮点数排列

表 5-4 显示了源代码示例 `Ch05_07` 的基准测试时间测量结果。

表 5-4：矩阵-向量（4×4，4×1）乘法执行时间（微秒），1,000,000 个向量

| CPU | `MatVecMulF64_Cpp()` | `MatVecMulF64_Iavx2()` |
| --- | --- | --- |
| Intel Core i7-8700K | 6025 | 3010 |
| Intel Core i5-11600K | 5277 | 2375 |

## 矩阵求逆

另一种常见的矩阵运算是计算逆矩阵。矩阵的逆定义如下：设 **A** 和 **X** 表示 *n × n* 矩阵。如果 **AX** = **XA** = **I**，则矩阵 **X** 是 **A** 的逆矩阵，其中 **I** 表示 *n × n* 单位矩阵（即除主对角线元素为 1 外，其余元素全为 0 的矩阵）。图 5-8 展示了一个逆矩阵的示例。需要注意的是，并非所有 *n × n* 矩阵都有逆矩阵。没有逆矩阵的矩阵称为奇异矩阵。逆矩阵有时用于求解线性方程组。许多计算机图形学应用也使用逆矩阵来执行变换操作。

![](img/519226_1_En_5_Fig8_HTML.jpg)
图 5-8：矩阵 **A** 及其逆矩阵 **X**

矩阵的逆可以通过多种数学技术计算。本节稍后将看到的源代码使用了一种基于凯莱-哈密顿定理的计算方法。该定理使用了常见的矩阵算术运算，这些运算很容易使用 SIMD 算术实现。以下是所需的公式：

![$$ {\mathbf{A}}¹=\mathbf{A};{\mathbf{A}}²=\mathbf{A}\mathbf{A};{\mathbf{A}}³=\mathbf{A}\mathbf{A}\mathbf{A};\cdots $$](img/519226_1_En_5_Chapter_TeX_Equh.png)

![$$ trace\left(\mathbf{A}\right)=\sum \limits_i{a}_{ii} $$](img/519226_1_En_5_Chapter_TeX_Equi.png)

![$$ {t}_n= trace\left({\mathbf{A}}^n\right) $$](img/519226_1_En_5_Chapter_TeX_Equj.png)

![$$ {c}_0=1 $$](img/519226_1_En_5_Chapter_TeX_Equk.png)

![$$ {c}_1=-{t}_1 $$](img/519226_1_En_5_Chapter_TeX_Equl.png)

![$$ {c}_2=-\frac{1}{2}\left({c}_1{t}_1+{t}_2\right) $$](img/519226_1_En_5_Chapter_TeX_Equm.png)

![$$ {c}_3=-\frac{1}{3}\left({c}_2{t}_1+{c}_1{t}_2+{t}_3\right) $$](img/519226_1_En_5_Chapter_TeX_Equn.png)

![$$ {c}_n=-\frac{1}{n}\left({c}_{n-1}{t}_1+{c}_{n-2}{t}_2+\cdots +{c}_1{t}_{n-1}+{t}_n\right) $$](img/519226_1_En_5_Chapter_TeX_Equo.png)

![$$ {\mathbf{A}}^{-1}=-\frac{1}{c_n}\left({c}_0{\mathbf{A}}^{n-1}+{c}_1{\mathbf{A}}^{n-2}+\cdots +{c}_{n-1}\mathbf{I}\right) $$](img/519226_1_En_5_Chapter_TeX_Equp.png)

清单 5-8 展示了示例 `Ch05_08` 的源代码，该示例演示了如何使用 SIMD 算术计算 *n × n* 单精度浮点值矩阵的逆。请注意，此清单仅包含矩阵逆计算函数 `MatrixInvF32_Cpp()` 和 `MatrixInvF32_Iavx2()`，因为大多数其他代码（测试用例初始化、结果显示等）与本章前面的源代码示例类似。清单 5-8 中未显示的文件包含在源代码下载包中。

```
//------------------------------------------------
//               Ch05_08_fcpp.cpp
//------------------------------------------------

#include <iostream>
#include <vector>
#include <cmath>
#include "Ch05_08.h"
#include "MatrixF32.h"

bool MatrixInvF32_Cpp(MatrixF32& a_inv, const MatrixF32& a, float epsilon)
{
    size_t n = a.GetNumRows();
    if (n != a.GetNumCols())
        throw std::runtime_error("MatrixInvF32_Cpp() - non-square matrix");
    if (n != a_inv.GetNumRows() || n != a_inv.GetNumCols())
        throw std::runtime_error("MatrixInvF32_Cpp() - non-conforming matrices");

    // Calculate matrix products and trace values
    std::vector<float> t(n + 1);
    std::vector<MatrixF32> mats(n + 1);
    mats[0] = MatrixF32::I(n);
    mats[1] = a;
    t[1] = mats[1].Trace();
    for (size_t i = 2; i <= n; i++)
    {
        mats[i] = mats[i - 1] * a;
        t[i] = mats[i].Trace();
    }

    // Calculate coefficients for characteristic polynomial
    std::vector<float> c(n + 1);
    c[0] = 1;
    c[1] = -t[1];
    for (size_t i = 2; i <= n; i++)
    {
        size_t j = 1;
        size_t k = i - 1;
        float sum = 0.0f;
        for (; j < i; j++)
        {
            sum += c[k] * t[j];
            k -= 1;
        }
        sum += t[j];
        c[i] = (-1.0f / i) * sum;
    }

    // Check if matrix is singular
    bool is_singular = (fabs(c[n]) < epsilon) ? true : false;
    if (!is_singular)
    {
        // Matrix a is non-singular, calculate the inverse
        a_inv = mats[n - 1] * c[0];
        size_t i = 1;
        size_t k = n - 2;
        for (; i <= n - 1; i++)
        {
            //@@        a_inv = a_inv + mats[k] * c[i];
            MatrixF32 temp1;
            MatrixMulScalarF32_Iavx2(temp1, mats[k], c[i]);
            a_inv = MatrixAddF32_Iavx2(a_inv, temp1);
            k -= 1;
        }
        //@@    MatrixF32::MulScalar(a_inv, a_inv, -1.0f / c[i]);
        MatrixMulScalarF32_Iavx2(a_inv, a_inv, -1.0f / c[i]);
    }

    return is_singular;
}

// ... 其他函数代码 ...
```

# 清单 5-8

## 示例 Ch05_08

函数 `MatrixInvF32_Cpp()` 使用标准 C++ 语句计算矩阵的逆。此函数中的代码直接执行先前定义的矩阵逆方程。在对矩阵参数 `a` 和 `a_inv` 进行大小验证后，`MatrixInvF32_Cpp()` 使用一个简单的 for 循环来计算所需的矩阵乘积（`std::vector<MatrixF32> mats`）和相应的矩阵迹值（`std::vector<float> t`）。此 for 循环中使用的矩阵乘法和迹函数在 C++ 类 `MatrixF32` 中定义。函数 `MatrixInvF32_Cpp()` 使用第二个 for 循环来计算各种 `c`（或特征方程）系数。计算完 `c` 系数后，`MatrixInvF32_Cpp()` 测试 `fabs(c[n]) < epsilon` 以查看源矩阵 `a` 是否为奇异矩阵。如果源矩阵 `a` 非奇异，则执行第三个 for 循环，从而完成 `a_inv` 的计算。

## 函数 MatrixInvF32_Iavx2() 与 SIMD

函数 `MatrixInvF32_Iavx2()` 使用 SIMD 算术计算矩阵的逆。此函数中代码的布局与 `MatrixInvF32_Cpp()` 中的代码几乎相同。在函数 `MatrixInvF32_Iavx2()` 中，以 `//@@` 符号开头的行已被替换为调用等效 SIMD 计算函数的语句。如果你仔细查看 `MatrixInvF32_Iavx2()` 的代码，你会注意到只有三个 `//@@` 符号的实例。`MatrixInvF32_Iavx2()` 中使用的一些 SIMD 计算函数定义在文件 `Ch05_08_fcpp2.cpp` 中，该文件未在清单 5-8 中显示，因为该文件中的大部分代码都借用了之前的源代码示例。

## 结论与测试结果

源代码示例 Ch05_08 表明，对于许多算法，将非 SIMD 计算函数转换为 SIMD 计算函数通常是一项直接的任务。以下是源代码示例 Ch05_08 的结果：

```
Test Matrix #0

2.000    7.000    3.000    4.000

5.000    9.000    6.000    4.750

6.500    3.000    4.000   10.000

7.000    5.250    8.125    6.000

Matrix a_inv1

-0.944    0.917    0.198   -0.426

-0.057    0.251    0.003   -0.166

0.545   -0.648   -0.214    0.505

0.412   -0.412    0.056    0.124

Matrix a_I1

1.000    0.000    0.000    0.000

0.000    1.000    0.000    0.000

0.000    0.000    1.000    0.000

0.000    0.000    0.000    1.000
```

# 测试矩阵 #1
`2.000    0.000    0.000    1.000`
`0.000    4.000    5.000    0.000`
`0.000    0.000    0.000    7.000`
`0.000    0.000    0.000    6.000`
矩阵为奇异矩阵

# 测试矩阵 #2
`-15.000   -4.000  -16.000  -23.000   19.000`
`4.000  -14.000   18.000    2.000    3.000`
`16.000   12.000  -12.000  -15.000    8.000`
`-22.000    8.000  -21.000  -18.000  -19.000`
`1.000  -16.000  -13.000   24.000  -16.000`
矩阵 `a_inv1`
`-0.012    0.026    0.043   -0.001    0.012`
`-0.017   -0.052   -0.013   -0.009   -0.026`
`-0.014    0.019   -0.014    0.002   -0.023`
`-0.002   -0.046   -0.027   -0.026    0.007`
`0.025   -0.030   -0.014   -0.033   -0.007`
矩阵 `a_I1`
`1.000    0.000    0.000    0.000    0.000`
`0.000    1.000    0.000    0.000    0.000`
`0.000    0.000    1.000    0.000    0.000`
`0.000    0.000    0.000    1.000    0.000`
`0.000    0.000    0.000    0.000    1.000`

# 测试矩阵 #3
`2.000    0.000    0.000    1.000    0.000    3.000`
`0.000    4.000    5.000    0.000    9.000   -2.000`
`0.000    0.000    0.000    7.000    6.000   -7.000`
`0.000    0.000    0.000    6.000   -9.000    0.000`
`-6.000    0.000    0.000    0.000    0.000    0.000`
`-3.000    0.000    0.000    0.000    0.000    0.000`
矩阵为奇异矩阵

# 测试矩阵 #4
`-9.000 -22.000 -25.000  -8.000  -4.000  -15.000  11.000 -18.000   3.000 -17.000`
`12.000  13.000   9.000 -12.000  15.000   12.000  22.000  11.000 -22.000  17.000`
`-22.000   5.000   8.000  25.000 -25.000  -23.000  -1.000  -3.000 -21.000  -7.000`
`5.000 -11.000  -4.000   1.000  -6.000   -8.000 -13.000 -12.000  -9.000   3.000`
`-6.000  17.000  -2.000   6.000  -6.000   11.000   8.000 -15.000  19.000   3.000`
`-20.000 -21.000 -22.000 -18.000   4.000    9.000  16.000  -3.000   8.000   3.000`
`1.000  -2.000  18.000  25.000  -8.000  -25.000   9.000   6.000 -25.000  15.000`
`6.000  -6.000   8.000  -6.000 -15.000    5.000  -8.000  -4.000 -17.000   8.000`
`1.000 -23.000  16.000  14.000  -6.000  -15.000  18.000   1.000  -9.000  -8.000`
`-4.000  -4.000  15.000  10.000  -9.000   -7.000 -24.000 -18.000 -25.000 -24.000`
矩阵 `a_inv1`
`-0.045  0.062   0.079  0.177  -0.007 -0.041 -0.134  -0.060  0.081  -0.062`
`0.041 -0.016  -0.031 -0.092   0.009 -0.014  0.057   0.033 -0.052   0.020`
`0.113 -0.121  -0.191 -0.362   0.020  0.022  0.263   0.157 -0.134   0.112`
`-0.168  0.135   0.216  0.433  -0.004 -0.015 -0.300  -0.203  0.186  -0.114`
`0.005 -0.008  -0.044 -0.032   0.001  0.020  0.053  -0.023 -0.026   0.036`
`-0.146  0.120   0.179  0.348  -0.001 -0.002 -0.270  -0.144  0.158  -0.090`
`0.004  0.024   0.018  0.016   0.010 -0.006 -0.024  -0.009  0.026  -0.015`
`-0.052  0.035   0.079  0.102  -0.035 -0.012 -0.104  -0.047  0.054  -0.053`
`0.054 -0.071  -0.090 -0.163   0.013  0.004  0.116   0.068 -0.061   0.034`
`0.021 -0.035  -0.057 -0.072   0.013  0.022  0.093   0.043 -0.051   0.020`
矩阵 `a_I1`
`1.000  0.000  0.000   0.000   0.000  0.000  0.000   0.000   0.000   0.000`
`0.000  1.000  0.000   0.000   0.000  0.000  0.000   0.000   0.000   0.000`
`0.000  0.000  1.000   0.000   0.000  0.000  0.000   0.000   0.000   0.000`
`0.000  0.000  0.000   1.000   0.000  0.000  0.000   0.000   0.000   0.000`
`0.000  0.000  0.000   0.000   1.000  0.000  0.000   0.000   0.000   0.000`
`0.000  0.000  0.000   0.000   0.000  1.000  0.000   0.000   0.000   0.000`
`0.000  0.000  0.000   0.000   0.000  0.000  1.000   0.000   0.000   0.000`
`0.000  0.000  0.000   0.000   0.000  0.000  0.000   1.000   0.000   0.000`
`0.000  0.000  0.000   0.000   0.000  0.000  0.000   0.000   1.000   0.000`
`0.000  0.000  0.000   0.000   0.000  0.000  0.000   0.000   0.000   1.000`

正在运行基准测试函数 `CalcMatrixInvF32_bm` - 请稍候
`..................................................`
基准测试时间已保存至文件 `Ch05_08_CalcMatrixInvF32_bm_CHROMIUM2.csv`

表 5-5 展示了源代码示例 `Ch05_08` 的一些基准测试计时结果。这些测量使用了一个 10 × 10 的矩阵。

**表 5-5**

矩阵（10 × 10）求逆执行时间（微秒），5000 次计算

| CPU | `MatrixInvF32_Cpp()` | `MatrixInvF32_Iavx2()` |
| --- | --- | --- |
| Intel Core i7-8700K | 39684 | 15746 |
| Intel Core i5-11600K | 30336 | 11121 |

源代码示例 `Ch05_09`（此处未展示，但包含在软件下载包中）包含了示例 `Ch05_08` 的双精度版本。与本章前面的双精度示例类似，函数 `MatrixInvF32_Iavx2()` 和函数 `MatrixInvF64_Iavx2()` 的主要区别在于后者使用了 `__m256d` 数据类型和 C++ SIMD 内联函数的 `_pd` 变体。源代码示例 `Ch05_09` 的输出与 `Ch05_08` 相同。表 5-6 展示了源代码示例 `Ch05_09` 的基准测试计时结果。这些测量使用了一个 10 × 10 的矩阵。

**表 5-6**

矩阵（10 × 10）求逆执行时间（微秒），5000 次计算

| CPU | `MatrixInvF64_Cpp()` | `MatrixInvF64_Iavx2()` |
| --- | --- | --- |
| Intel Core i7-8700K | 42050 | 19009 |
| Intel Core i5-11600K | 30644 | 14523 |

## 总结

表 5-7 总结了本章介绍的 C++ SIMD 内联函数以及其他常用的类型变体。在进入下一章之前，你应该理解表 5-7 中每个函数所执行的 SIMD 算术计算或数据操作。

**表 5-7**

第 5 章的 C++ SIMD 内联函数总结

| C++ SIMD 函数名称 | 描述 |
| --- | --- |
| `_mm256_fmadd_pd`, `_ps` | 打包融合乘加 |
| `_mm256_loadu_pd`, `_ps` | 加载（非对齐）浮点元素 |
| `_mm256_loadu_si256` | 加载（非对齐）整数元素 |
| `_mm256_maskload_pd`, `_ps` | 加载（掩码）浮点元素 |
| `_mm256_maskstore_pd`, `_ps` | 存储（掩码）浮点元素 |
| `_mm256_permute2f128_pd` | 置换浮点元素 |
| `_mm256_storeu_pd`, `_ps` | 存储（非对齐）浮点元素 |
| `_mm256_unpackhi_pd`, `_ps` | 解包并交错高阶元素 |
| `_mm256_unpacklo_pd`, `_ps` | 解包并交错低阶元素 |
| `_mm_broadcast_ss` | 将常量值广播到所有元素 |
| `_mm_fmadd_pd`, `_ps` | 打包融合乘加 |
| `_mm_movehl_ps` | 移动高阶单精度元素 |
| `_mm_movelh_ps` | 移动低阶单精度元素 |
| `_mm_mul_pd`, `_ps` | 打包浮点乘法 |
| `_mm_unpackhi_pd`, `_ps` | 解包并交错高阶元素 |
| `_mm_unpacklo_pd`, `_ps` | 解包并交错低阶元素 |

# 6. AVX2 C++ 编程：第三部分

上一章演示了如何使用各种 C++ SIMD 内联函数来实现使用浮点数组和矩阵进行计算的算法。在本章中，你将学习如何使用 SIMD 算术来实现一些常见的信号处理和图像处理方法。本章首先以一个简短的入门部分开始，讨论信号处理基础知识和卷积的数学原理。接着是一个部分，解释如何使用 C++ SIMD 内联函数实现一维离散卷积。第 6 章最后探讨了利用二维离散卷积和 SIMD 技术的图像处理算法。

第 6 章重点介绍了一个特定的应用领域，在该领域中，适当使用 AVX2 和 SIMD 编程技术可以显著加速算法性能。本章介绍的主题和源代码示例比前几章讨论的稍微专业一些，也可能稍微复杂一些。如果你的 SIMD 编程兴趣在其他领域，你可以略读本章或直接跳到下一章。

## 卷积入门

卷积是一种数学运算，它将输入信号与响应信号混合以产生输出信号。卷积广泛应用于各种科学和工程应用中。许多信号处理和图像处理方法都建立在卷积理论之上。在本节中，您将学习卷积数学的基本知识。本节旨在提供足够的背景数学知识，以帮助理解本章的源代码示例。已有大量书籍更详细地解释了卷积、信号处理和图像处理理论。附录 B 包含一份参考文献列表，您可以查阅以获取有关这些主题的更多信息。

### 一维卷积数学

输入信号 *x* 与响应信号 *g* 的一维卷积定义如下：

![$$ y(t)=\underset{-\infty }{\overset{\infty }{\int }}x\left(t-\tau \right)g\left(\tau \right)\ d\tau $$](img/519226_1_En_6_Chapter_TeX_Equa.png)

其中 *y* 代表输出信号。符号 *x* ∗ *g* 通常用于表示信号（或函数）*x* 和 *g* 的卷积。

在计算机软件中，通常使用采样数据点数组来表示输入、响应和输出信号。一维离散卷积可以使用以下公式计算：

![$$ y\left[i\right]=\sum \limits_{k=-M}^Mx\left[i-k\right]g\left[k\right] $$](images/519226_1_En_6_Chapter/519226_1_En_6_Chapter_TeX_Equb.png)

其中 *i* = 0, 1, ⋯, *N* − 1，且 *M* = *floor*(*N*[*g*]/2)。在前面的公式中，*N* 表示输入和输出信号中的元素数量，*N*[*g*] 表示响应数组中的元素数量。本章后续的讨论和源代码示例假设 *N*[*g*] 是大于或等于 3 的奇数。如果您仔细检查一维离散卷积公式，您会注意到输出信号数组 *y* 的每个元素都是通过一个简单的乘积求和计算得出的，该计算涵盖了输入信号 *x* 和响应信号 *g*。正如您已经看到的，这类计算很容易使用 FMA 算术实现。

在数字信号处理中，许多应用使用平滑算子来减少原始数据信号中的噪声量。例如，图 6-1 的顶部图显示了一个包含相当多噪声的原始数据信号。图 6-1 的底部图显示了应用平滑算子后的相同信号。在此示例中，平滑算子将原始信号与一组近似于低通（或高斯）滤波器的离散系数进行卷积。这些系数对应于包含在离散一维卷积公式中的响应信号数组 *g*。响应信号数组通常被称为卷积核或卷积掩码。本书使用术语卷积核，以避免与 SIMD 掩码产生任何潜在的混淆。

![](img/519226_1_En_6_Fig1_HTML.jpg)

图 6-1 原始数据信号（顶部图）及其平滑后的信号（底部图）

一维离散卷积公式可以使用几个嵌套的 for 循环在源代码中实现。在每个外层循环迭代期间，卷积核中心点 `g[0]` 被叠加到当前输入信号数组元素 `x[i]` 上。内层 for 循环计算中间乘积，如图 6-2 所示。然后将这些中间乘积求和并保存到输出信号数组元素 `y[i]` 中。

![](img/519226_1_En_6_Fig2_HTML.png)

图 6-2 一维离散卷积输出信号元素的计算

### 二维卷积数学

输入信号 *x*、响应信号 *g* 和输出信号 *y* 的二维卷积定义如下：

![$$ y\left(u,v\right)=\underset{-\infty }{\overset{\infty }{\int }}\underset{-\infty }{\overset{\infty }{\int }}x\left(u-{\tau}_1,v-{\tau}_2\right)\ g\left({\tau}_1,{\tau}_2\right)d{\tau}_1d{\tau}_2 $$](img/519226_1_En_6_Chapter_TeX_Equc.png)

具有方形维度响应信号的二维离散卷积可以使用以下公式计算：

![$$ y\left[i,j\right]=\sum \limits_{k_1=-M}^M\sum \limits_{k_2=-M}^Mx\left[i-{k}_1,j-{k}_2\right]\ g\left[{k}_1,{k}_2\right] $$](images/519226_1_En_6_Chapter/519226_1_En_6_Chapter_TeX_Equd.png)

其中 *i* = 0, 1, ⋯, *N*[*rows*] − 1, *j* = 0, 1, ⋯, *N*[*cols*] − 1，且 *M* = *floor*(*N*[*g*]/2)。在前面的公式中，*N*[*g*] 表示响应信号（或卷积核）的高度和宽度，并假定为大于或等于 3 的奇数。通常使用采样数据点矩阵来表示二维离散卷积的输入、响应和输出信号。图 6-3 显示了两幅图像：左侧图像是原始灰度图像，而右侧图像是使用执行低通滤波的二维离散卷积核生成的。

![](img/519226_1_En_6_Fig3_HTML.jpg)

图 6-3 使用二维离散卷积应用低通滤波器

二维离散卷积公式可以使用四个嵌套的 for 循环在源代码中实现。在最内层 for 循环的每次迭代期间，卷积核中心点 `g[0][0]` 被叠加到当前输入信号数组元素 `x[i][j]` 上，如图 6-4 所示。该图还显示了计算 `y[i][j]` 所需的公式。

![](img/519226_1_En_6_Fig4_HTML.png)

图 6-4 二维离散卷积输出信号元素的计算

直接实现二维离散卷积公式的计算成本很高，即使使用 SIMD 算术也是如此。原因之一是所需的算术运算数量随着输入信号尺寸的增大而呈指数级增长。如果二维卷积核是可分离的，如图 6-5 所示，则可以显著降低二维离散卷积的计算成本。在这种情况下，可以使用两个独立的一维离散卷积来执行二维离散卷积。

![](img/519226_1_En_6_Fig5_HTML.png)

图 6-5 可分离的二维卷积核及其对应的一维卷积核示例

当使用可分离的二维卷积核时，原始的二维离散卷积公式转换为以下形式：

![$$ y\left[i,j\right]=\sum \limits_{k_1=-M}^M\sum \limits_{k_2=-M}^Mx\left[i-{k}_1,j-{k}_2\right]\ {g}_1\left[{k}_1\right]\ {g}_2\left[{k}_2\right] $$](images/519226_1_En_6_Chapter/519226_1_En_6_Chapter_TeX_Eque.png)

重新排列这些项得到以下公式：

![$$ y\left[i,j\right]=\sum \limits_{k_1=-M}^M{g}_1\left[{k}_1\right]\left[\sum \limits_{k_2=-M}^Mx\left[i-{k}_1,j-{k}_2\right]\ {g}_2\left[{k}_2\right]\right] $$](images/519226_1_En_6_Chapter/519226_1_En_6_Chapter_TeX_Equf.png)

## 一维卷积

清单 6-1 显示了示例 `Ch06_01` 的源代码。此示例说明了如何使用 C++ SIMD 内联函数来使用单精度浮点值执行一维离散卷积。

```cpp
```

# Ch06_01.h 头文件

```cpp
#pragma once

#include

// Ch06_01_fcpp.cpp
extern void Convolve1D_F32_Cpp(std::vector& y,
    const std::vector& x, const std::vector& kernel);

extern void Convolve1D_F32_Iavx2(std::vector& y,
    const std::vector& x, const std::vector& kernel);

extern void Convolve1DKs5_F32_Iavx2(std::vector& y,
    const std::vector& x, const std::vector& kernel);

// Ch06_01_misc.cpp
extern bool CheckArgs(std::vector& y,
    const std::vector& x, const std::vector& kernel);

// Ch06_01_bm.cpp
extern void Convolve1D_F32_bm(void);

// 其他常量
const unsigned int c_RngSeed = 97;
```

# Ch06_01_misc.cpp

```cpp
#include "Ch06_01.h"

bool CheckArgs(std::vector& y, const std::vector& x,
    const std::vector& kernel)
{
    if ((kernel.size() & 1) == 0)
        return false;

    if (y.size() != x.size())
        return false;

    if (y.size()
#include

#include

#include "Ch06_01.h"
#include "MT_Convolve.h"

static void Convolve1D_F32(void);

int main()
{
    try
    {
        Convolve1D_F32();
        Convolve1D_F32_bm();
    }
    catch (std::exception& ex)
    {
        std::cout  kernel { 0.0625f, 0.25f, 0.375f, 0.25f, 0.0625f };

    // 创建输入和输出信号数组
    std::cout  x(num_pts);
    GenSignal1D(x, c_RngSeed);

    std::vector y1(num_pts);
    std::vector y2(num_pts);
    std::vector y3(num_pts);

    // 执行一维卷积
    Convolve1D_F32_Cpp(y1, x, kernel);
    Convolve1D_F32_Iavx2(y2, x, kernel);
    Convolve1DKs5_F32_Iavx2(y3, x, kernel);

    // 保存结果
    std::vector*> signal_vectors { &x, &y1, &y2, &y3 };
    std::vector titles { "x", "y1", "y2", "y3"};
    std::string results_fn = SaveResults1D(bn_results, signal_vectors, titles);
    std::cout
```

# Convolve1D 函数实现

## Convolve1D_F32_Cpp

```cpp
#include

#include "Ch06_01.h"
#include "MiscTypes.h"

void Convolve1D_F32_Cpp(std::vector& y, const std::vector& x, const std::vector& kernel)
{
    if (!CheckArgs(y, x, kernel))
        throw std::runtime_error("Convolve1D_F32_Cpp() - CheckArgs failed");

    indx_t num_pts = (indx_t)y.size();
    indx_t ks2 = kernel.size() / 2;

    for (indx_t i = ks2; i & y, const std::vector& x, const std::vector& kernel)
{
    if (!CheckArgs(y, x, kernel))
        throw std::runtime_error("Convolve1D_F32_Iavx2() - CheckArgs failed");

    indx_t ks2 = (indx_t)kernel.size() / 2;
    indx_t num_pts = (indx_t)y.size();

    const indx_t num_simd_elements = 8;
    const indx_t num_simd_elements2 = 4;

    indx_t i = ks2;

    while (i & y, const std::vector& x, const std::vector& kernel)
{
    if (!CheckArgs(y, x, kernel))
        throw std::runtime_error("Convolve1DKs5_F32_Iavx2() - CheckArgs failed");

    if (kernel.size() != 5)
        throw std::runtime_error("Convolve1DKs5_F32_Iavx2() - invalid kernel size");

    const indx_t ks2 = 2;
    indx_t num_pts = (indx_t)y.size();

    const indx_t num_simd_elements = 8;
    const indx_t num_simd_elements2 = 4;

    __m256 kernel256_0 = _mm256_set1_ps(kernel[0]);
    __m256 kernel256_1 = _mm256_set1_ps(kernel[1]);
    __m256 kernel256_2 = _mm256_set1_ps(kernel[2]);
    __m256 kernel256_3 = _mm256_set1_ps(kernel[3]);
    __m256 kernel256_4 = _mm256_set1_ps(kernel[4]);

    __m128 kernel128_0 = _mm_set1_ps(kernel[0]);
    __m128 kernel128_1 = _mm_set1_ps(kernel[1]);
    __m128 kernel128_2 = _mm_set1_ps(kernel[2]);
    __m128 kernel128_3 = _mm_set1_ps(kernel[3]);
    __m128 kernel128_4 = _mm_set1_ps(kernel[4]);

    indx_t i = ks2;

    while (i < num_pts - ks2)
    {
        indx_t j = i + ks2;

        if ((i + num_simd_elements) <= num_pts - ks2)
        {
            // 计算 y[i:i+7]
            __m256 x_vals = _mm256_loadu_ps(&x[j]);
            __m256 y_vals = _mm256_mul_ps(x_vals, kernel256_0);

            x_vals = _mm256_loadu_ps(&x[j - 1]);
            y_vals = _mm256_fmadd_ps(x_vals, kernel256_1, y_vals);

            x_vals = _mm256_loadu_ps(&x[j - 2]);
            y_vals = _mm256_fmadd_ps(x_vals, kernel256_2, y_vals);

            x_vals = _mm256_loadu_ps(&x[j - 3]);
            y_vals = _mm256_fmadd_ps(x_vals, kernel256_3, y_vals);

            x_vals = _mm256_loadu_ps(&x[j - 4]);
            y_vals = _mm256_fmadd_ps(x_vals, kernel256_4, y_vals);

            _mm256_storeu_ps(&y[i], y_vals);

            i += num_simd_elements;
```

}
else if ((i + num_simd_elements2) <= num_pts - ks2)
{
// 计算 y[i:i+3]
__m128 x_vals = _mm_loadu_ps(&x[j]);
__m128 y_vals = _mm_mul_ps(x_vals, kernel128_0);
x_vals = _mm_loadu_ps(&x[j - 1]);
y_vals = _mm_fmadd_ps(x_vals, kernel128_1, y_vals);
x_vals = _mm_loadu_ps(&x[j - 2]);
y_vals = _mm_fmadd_ps(x_vals, kernel128_2, y_vals);
x_vals = _mm_loadu_ps(&x[j - 3]);
y_vals = _mm_fmadd_ps(x_vals, kernel128_3, y_vals);
x_vals = _mm_loadu_ps(&x[j - 4]);
y_vals = _mm_fmadd_ps(x_vals, kernel128_4, y_vals);
_mm_storeu_ps(&y[i], y_vals);
i += num_simd_elements2;
}
else
{
// 计算 y[i]
__m128 x_val = _mm_load_ss(&x[j]);
__m128 y_val = _mm_mul_ss(x_val, kernel128_0);
x_val = _mm_load_ss(&x[j - 1]);
y_val = _mm_fmadd_ss(x_val, kernel128_1, y_val);
x_val = _mm_load_ss(&x[j - 2]);
y_val = _mm_fmadd_ss(x_val, kernel128_2, y_val);
x_val = _mm_load_ss(&x[j - 3]);
y_val = _mm_fmadd_ss(x_val, kernel128_3, y_val);
x_val = _mm_load_ss(&x[j - 4]);
y_val = _mm_fmadd_ss(x_val, kernel128_4, y_val);
_mm_store_ss(&y[i], y_val);
i += 1;
}
}
}
}
```

### 清单 6-1
**示例 Ch06_01**

清单 6-1 以文件`Ch06_01.h`开头，其中包含本示例的函数声明。请注意，函数声明对各种信号数组使用了`std::vector<float>`类型。清单 6-1 中的下一个文件是`Ch06_01.cpp`，其中包含函数`Convolve1D_F32()`。该函数使用名为`GenSignal1D()`的函数模板来生成合成输入信号。`GenSignal1D()`的源代码未在清单 6-1 中显示，但包含在下载的软件包中。变量`std::vector<float> kernel`包含实现简单低通滤波器的响应信号系数。函数`Convolve1D_F32()`还调用了 1D 离散卷积函数`Convolve1D_F32_Cpp()`、`Convolve1D_F32_Iavx2()`和`Convolve1DKs5_F32_Iavx2()`。执行这些函数后，`Convolve1D_F32()`将信号数组数据保存到指定文件中。

文件`Ch06_01_fcpp.cpp`中的第一个函数名为`Convolve1D_F32_Cpp()`。该函数使用标准 C++语句直接实现了 1D 离散卷积方程。请注意，`Convolve1D_F32_Cpp()`中的 `for` 循环索引变量使用数据类型`indx_t`声明，该类型在`MiscTypes.h`中定义。`indx_t`类型是一个有符号整数，其大小（32 位或 64 位）取决于平台。本章的卷积计算函数采用有符号整数索引变量，因为这对应于离散卷积方程中使用的求和索引。

函数`Convolve1D_F32_Iavx2()`使用 C++ SIMD 内联函数执行 1D 离散卷积。回顾一下，C++ SIMD 数据类型`__m256`可以容纳八个单精度浮点值。该类型有助于实现卷积算法的 SIMD 实现，可以同时处理八个输入信号点。图 6-6 包含两个图形，分别展示了一个五元素卷积核以及输入信号的任意一段。图形下方是计算输出信号元素`y[i:i+7]`的方程。这些方程是本章前面看到的 1D 离散卷积方程的简单展开。请注意，SIMD 卷积方程组中的每一列都包含一个核值和来自输入信号数组的八个连续元素。这些方程可以使用简单的 SIMD FMA 算术在代码中实现。

![img/519226_1_En_6_Fig6_HTML.png](img/519226_1_En_6_Fig6_HTML.png)
*图 6-6：五元素卷积核的 SIMD 1D 离散卷积方程*

使用 SIMD 算术执行 1D 离散卷积时，函数`Convolve1D_F32_Iavx2()`必须确保不会尝试访问输入和输出信号数组边界之外的任何元素。`while` 循环中的第一个 `if` 代码块验证是否有足够数量的输入信号元素可用于计算输出信号元素`y[i:i+7]`。如果有足够的元素，`for` 循环将使用图 6-6 中所示的方程执行计算。第二个 `if` 代码块处理有足够输入信号元素来计算`x[i:i+3]`的情况。最后的 `else` 代码块使用标量算术处理任何剩余的信号元素。请注意，`while` 循环中的所有三个代码块都执行未对齐的加载和存储操作，因为无法保证任何一组连续的输入或输出信号数组元素会在特定边界上对齐。

函数`Convolve1D_F32_Iavx2()`使用大小可变的卷积核执行计算。许多现实世界的信号处理库通常包含针对特定核大小优化的卷积函数。您很快就会看到，针对特定大小优化的卷积函数通常比可变宽度的对应函数更快。清单 6-1 中的最后一个函数`Convolve1DKs5_F32_Iavx2()`针对包含五个元素的卷积核进行了优化。该函数的`while`和`if`代码块布局与函数`Convolve1D_F32_Iavx2()`非常相似。请注意，在函数`Convolve1DKs5_F32_Iavx2()`中，内部的 `for` 循环已被替换为对相应 C++ SIMD 内联函数的离散调用。在此示例中，消除内部 `for` 循环可以生成更快的代码，因为没有了 `for` 循环的开销代码。

以下是源代码示例 Ch06_01 的结果：
```
Executing Convolve1D_F32()
Results saved to file Ch06_01_Convolve1D_F32_Results_OXYGEN4.csv
Running benchmark function Convolve1D_F32_bm - please wait
Benchmark times saved to file Ch06_01_Convolve1D_F32_bm_OXYGEN4.csv
```

表 6-1 显示了源代码示例 Ch06_01 的一些基准测试时间测量结果。这些测量使用了包含 1,000,000 个元素的输入信号数组和一个五元素卷积核。

**表 6-1：1D 离散卷积（单精度）执行时间（微秒）**

| CPU | `Convolve1D_F32_Cpp()` | `Convolve1D_F32_Iavx2()` | `Convolve1DKs5_F32_Iavx2()` |
| :--- | :--- | :--- | :--- |
| Intel Core i7-8700K | 3240 | 411 | 278 |
| Intel Core i5-11600K | 2267 | 325 | 221 |

### 清单 6-2
清单 6-2 显示了源代码示例 Ch06_02 的 C++计算代码。此示例是示例 Ch06_01 的双精度版本。

```cpp
//------------------------------------------------
//               Ch06_02_fcpp.cpp
//------------------------------------------------
#include
#include
#include "Ch06_02.h"
#include "MiscTypes.h"

void Convolve1D_F64_Cpp(std::vector<double>& y, const std::vector<double>& x,
const std::vector<double>& kernel)
{
if (!CheckArgs(y, x, kernel))
throw std::runtime_error("Convolve1D_F64_Cpp() - CheckArgs failed");

indx_t num_pts = (indx_t)y.size();
indx_t ks2 = kernel.size() / 2;

for (indx_t i = ks2; i & y, const std::vector<double>& x,     const std::vector<double>& kernel)
{
if (!CheckArgs(y, x, kernel))
```

## 二维卷积

### 不可分离卷积核

在本节中，你将学习执行二维离散卷积的源代码示例。第一个源代码示例演示了二维离散卷积。该示例中的代码适用于使用不可分离卷积核执行二维离散卷积的情况。第二个示例演示了使用两个一维离散卷积进行的二维离散卷积。该示例中的代码突出了当二维卷积核可分离时，使用双一维卷积核而非单个二维卷积核的性能优势。

清单 6-3 展示了示例 Ch06_03 的源代码。该示例演示了使用不可分离的二维卷积核进行的二维离散卷积。

```cpp
//------------------------------------------------
//               Ch06_03.h
//------------------------------------------------
#pragma once

#include <vector>

struct CD_2D
{
    size_t m_ImH = 0;
    size_t m_ImW = 0;
    size_t m_KernelSize = 0;
    std::vector<double> m_ImSrc;
    std::vector<double> m_ImDes;
```

与前面章节中展示的许多源代码示例一样，将单精度 SIMD 卷积函数转换为双精度变体所需的修改相对直接。在示例 Ch06_02 中，函数 `Convolve1D_F64_Iavx2()` 和 `Convolve1DKs5_F64_Iavx2()` 使用了 C++ SIMD 内联函数的双精度版本。另请注意，`num_simd_elements` 和 `num_simd_elements2` 的值已减半，以适应使用双精度浮点元素的 SIMD 算术运算。

源代码示例 Ch06_02 的结果与源代码示例 Ch06_01 获得的结果等效。表 6-2 展示了源代码示例 Ch06_02 的一些基准计时测量结果。这些测量使用了一个包含 1,000,000 个元素的输入信号数组和一个 5 元素的卷积核。

**表 6-2 一维离散卷积（双精度）执行时间（微秒）**

| CPU | `Convolve1D_F64_Cpp()` | `Convolve1D_F64_Iavx2()` | `Convolve1DKs5_F64_Iavx2()` |
| --- | --- | --- | --- |
| Intel Core i7-8700K | 3383 | 956 | 660 |
| Intel Core i5-11600K | 2280 | 703 | 503 |

清单 6-2 示例 Ch06_02

```cpp
void Convolve1D_F64_Iavx2(const std::vector<double>& y, const std::vector<double>& x, const std::vector<double>& kernel)
{
    if (!CheckArgs(y, x, kernel))
        throw std::runtime_error("Convolve1D_F64_Iavx2() - CheckArgs failed");

    indx_t ks2 = (indx_t)kernel.size() / 2;
    indx_t num_pts = (indx_t)y.size();
    const indx_t num_simd_elements = 4;
    const indx_t num_simd_elements2 = 2;
    indx_t i = ks2;

    while (i < num_pts - ks2)
    {
        indx_t j = i + ks2;
        if ((i + num_simd_elements) <= num_pts - ks2)
        {
            __m256d x_vals = _mm256_loadu_pd(&x[j]);
            __m256d y_vals = _mm256_mul_pd(x_vals, kernel256_0);
            x_vals = _mm256_loadu_pd(&x[j - 1]);
            y_vals = _mm256_fmadd_pd(x_vals, kernel256_1, y_vals);
            x_vals = _mm256_loadu_pd(&x[j - 2]);
            y_vals = _mm256_fmadd_pd(x_vals, kernel256_2, y_vals);
            x_vals = _mm256_loadu_pd(&x[j - 3]);
            y_vals = _mm256_fmadd_pd(x_vals, kernel256_3, y_vals);
            x_vals = _mm256_loadu_pd(&x[j - 4]);
            y_vals = _mm256_fmadd_pd(x_vals, kernel256_4, y_vals);
            _mm256_storeu_pd(&y[i], y_vals);
            i += num_simd_elements;
        }
        else if ((i + num_simd_elements2) <= num_pts - ks2)
        {
            __m128d x_vals = _mm_loadu_pd(&x[j]);
            __m128d y_vals = _mm_mul_pd(x_vals, kernel128_0);
            x_vals = _mm_loadu_pd(&x[j - 1]);
            y_vals = _mm_fmadd_pd(x_vals, kernel128_1, y_vals);
            x_vals = _mm_loadu_pd(&x[j - 2]);
            y_vals = _mm_fmadd_pd(x_vals, kernel128_2, y_vals);
            x_vals = _mm_loadu_pd(&x[j - 3]);
            y_vals = _mm_fmadd_pd(x_vals, kernel128_3, y_vals);
            x_vals = _mm_loadu_pd(&x[j - 4]);
            y_vals = _mm_fmadd_pd(x_vals, kernel128_4, y_vals);
            _mm_storeu_pd(&y[i], y_vals);
            i += num_simd_elements2;
        }
        else
        {
            __m128d x_val = _mm_load_sd(&x[j]);
            __m128d y_val = _mm_mul_sd(x_val, kernel128_0);
            x_val = _mm_load_sd(&x[j - 1]);
            y_val = _mm_fmadd_sd(x_val, kernel128_1, y_val);
            x_val = _mm_load_sd(&x[j - 2]);
            y_val = _mm_fmadd_sd(x_val, kernel128_2, y_val);
            x_val = _mm_load_sd(&x[j - 3]);
            y_val = _mm_fmadd_sd(x_val, kernel128_3, y_val);
            x_val = _mm_load_sd(&x[j - 4]);
            y_val = _mm_fmadd_sd(x_val, kernel128_4, y_val);
            _mm_store_sd(&y[i], y_val);
            i += 1;
        }
    }
}

void Convolve1DKs5_F64_Iavx2(const std::vector<double>& y, const std::vector<double>& x, const std::vector<double>& kernel)
{
    if (!CheckArgs(y, x, kernel))
        throw std::runtime_error("Convolve1DKs5_F64_Iavx2() - CheckArgs failed");

    if (kernel.size() != 5)
        throw std::runtime_error("Convolve1DKs5_F64_Iavx2() - invalid kernel size");

    const indx_t ks2 = 2;
    indx_t num_pts = (indx_t)y.size();
    const indx_t num_simd_elements = 4;
    const indx_t num_simd_elements2 = 2;

    __m256d kernel256_0 = _mm256_set1_pd(kernel[0]);
    __m256d kernel256_1 = _mm256_set1_pd(kernel[1]);
    __m256d kernel256_2 = _mm256_set1_pd(kernel[2]);
    __m256d kernel256_3 = _mm256_set1_pd(kernel[3]);
    __m256d kernel256_4 = _mm256_set1_pd(kernel[4]);
    __m128d kernel128_0 = _mm_set1_pd(kernel[0]);
    __m128d kernel128_1 = _mm_set1_pd(kernel[1]);
    __m128d kernel128_2 = _mm_set1_pd(kernel[2]);
    __m128d kernel128_3 = _mm_set1_pd(kernel[3]);
    __m128d kernel128_4 = _mm_set1_pd(kernel[4]);

    indx_t i = ks2;
    while (i < num_pts - ks2)
    {
        indx_t j = i + ks2;
        if ((i + num_simd_elements) <= num_pts - ks2)
        {
            // 计算 y[i:i+3]
            __m256d x_vals = _mm256_loadu_pd(&x[j]);
            __m256d y_vals = _mm256_mul_pd(x_vals, kernel256_0);
            x_vals = _mm256_loadu_pd(&x[j - 1]);
            y_vals = _mm256_fmadd_pd(x_vals, kernel256_1, y_vals);
            x_vals = _mm256_loadu_pd(&x[j - 2]);
            y_vals = _mm256_fmadd_pd(x_vals, kernel256_2, y_vals);
            x_vals = _mm256_loadu_pd(&x[j - 3]);
            y_vals = _mm256_fmadd_pd(x_vals, kernel256_3, y_vals);
            x_vals = _mm256_loadu_pd(&x[j - 4]);
            y_vals = _mm256_fmadd_pd(x_vals, kernel256_4, y_vals);
            _mm256_storeu_pd(&y[i], y_vals);
            i += num_simd_elements;
        }
        else if ((i + num_simd_elements2) <= num_pts - ks2)
        {
            // 计算 y[i:i+1]
            __m128d x_vals = _mm_loadu_pd(&x[j]);
            __m128d y_vals = _mm_mul_pd(x_vals, kernel128_0);
            x_vals = _mm_loadu_pd(&x[j - 1]);
            y_vals = _mm_fmadd_pd(x_vals, kernel128_1, y_vals);
            x_vals = _mm_loadu_pd(&x[j - 2]);
            y_vals = _mm_fmadd_pd(x_vals, kernel128_2, y_vals);
            x_vals = _mm_loadu_pd(&x[j - 3]);
            y_vals = _mm_fmadd_pd(x_vals, kernel128_3, y_vals);
            x_vals = _mm_loadu_pd(&x[j - 4]);
            y_vals = _mm_fmadd_pd(x_vals, kernel128_4, y_vals);
            _mm_storeu_pd(&y[i], y_vals);
            i += num_simd_elements2;
        }
        else
        {
            // 计算 y[i]
            __m128d x_val = _mm_load_sd(&x[j]);
            __m128d y_val = _mm_mul_sd(x_val, kernel128_0);
            x_val = _mm_load_sd(&x[j - 1]);
            y_val = _mm_fmadd_sd(x_val, kernel128_1, y_val);
            x_val = _mm_load_sd(&x[j - 2]);
            y_val = _mm_fmadd_sd(x_val, kernel128_2, y_val);
            x_val = _mm_load_sd(&x[j - 3]);
            y_val = _mm_fmadd_sd(x_val, kernel128_3, y_val);
            x_val = _mm_load_sd(&x[j - 4]);
            y_val = _mm_fmadd_sd(x_val, kernel128_4, y_val);
            _mm_store_sd(&y[i], y_val);
            i += 1;
        }
    }
}
```

# Ch06_03_misc.cpp

```cpp
std::vector m_Kernel2D;

};

enum class KERNEL_ID : unsigned int
{
    LowPass2D_3x3, LowPass2D_5x5, LowPass2D_7x7, LowPass2D_9x9, LowPass2D_15x15
};
```

## 函数声明与常量定义

```cpp
// Ch06_03_fcpp.cpp
extern void Convolve2D_F32_Cpp(CD_2D& cd);
extern void Convolve2D_F32_Iavx2(CD_2D& cd);

// Ch06_03_misc.cpp
extern bool CheckArgs2D(const CD_2D& cd);
extern void Init2D(std::array& cd, const char* fn, KERNEL_ID id);

// Ch06_03_misc2.cpp
extern void DisplayKernel2D(float sigma, size_t ks);
extern void GetKernel2D(CD_2D& cd, KERNEL_ID id);

// Ch06_03_bm.cpp
extern void Convolve2D_F32_bm(void);

// 其他常量
const KERNEL_ID c_KernelID = KERNEL_ID::LowPass2D_15x15;
const KERNEL_ID c_KernelID_BM = KERNEL_ID::LowPass2D_9x9;
```

## 函数实现

```cpp
#include
#include
#include
#include
#include
#include "Ch06_03.h"
#include "MT_Convolve.h"
#include "ImageMatrix.h"

bool CheckArgs2D(const CD_2D& cd)
{
    size_t im_src_size = cd.m_ImSrc.size();
    if (im_src_size != cd.m_ImDes.size())
        return false;
    if (im_src_size != cd.m_ImH * cd.m_ImW)
        return false;
    size_t ks = cd.m_KernelSize;
    if ((ks & cd, const char* fn, KERNEL_ID id)
{
    GetKernel2D(cd[0], id);
    GetKernel2D(cd[1], id);

    ImageMatrix im_src0;
    if (fn != nullptr)
    {
        ImageMatrix im_tmp(fn, PixelType::Gray8);
        im_src0 = im_tmp;
    }
    else
    {
        ImageMatrix im_tmp(101, 103, PixelType::Gray8); // 测试图像
        im_tmp.FillRandom(0, 255, 1003);
        im_src0 = im_tmp;
    }

    ImageMatrix im_src1(im_src0);

    im_src0.FillBorder(cd[0].m_KernelSize / 2, (uint8_t)0);
    cd[0].m_ImH = im_src0.GetHeight();
    cd[0].m_ImW = im_src0.GetWidth();
    cd[0].m_ImSrc = im_src0.ToVector();
    cd[0].m_ImDes.resize(cd[0].m_ImSrc.size());
    std::fill(cd[0].m_ImDes.begin(), cd[0].m_ImDes.end(), 0.0f);

    im_src1.FillBorder(cd[1].m_KernelSize / 2, (uint8_t)0);
    cd[1].m_ImH = im_src1.GetHeight();
    cd[1].m_ImW = im_src1.GetWidth();
    cd[1].m_ImSrc = im_src1.ToVector();
    cd[1].m_ImDes.resize(cd[1].m_ImSrc.size());
    std::fill(cd[1].m_ImDes.begin(), cd[1].m_ImDes.end(), 0.0f);
}
```

# Ch06_03.cpp

```cpp
#include
#include
#include
#include "Ch06_03.h"
#include "ImageMatrix.h"

static void Convolve2D_F32(void);

int main()
{
    try
    {
        Convolve2D_F32();
        Convolve2D_F32_bm();
    }
    catch (std::exception& ex)
    {
        std::cout  cd;
    Init2D(cd, fn_src, c_KernelID);

    // 执行卷积
    std::cout
#include
#include "Ch06_03.h"
#include "MiscTypes.h"

void Convolve2D_F32_Cpp(CD_2D& cd)
{
    if (!CheckArgs2D(cd))
        throw std::runtime_error("Convolve2D_F32_Cpp() - CheckArgs failed");

    indx_t ks = (indx_t)cd.m_KernelSize;
    indx_t ks2 = ks / 2;
    indx_t im_h = (indx_t)cd.m_ImH;
    indx_t im_w = (indx_t)cd.m_ImW;

    const std::vector& im_src = cd.m_ImSrc;
    std::vector& im_des = cd.m_ImDes;
    std::vector& im_ker = cd.m_Kernel2D;

    for (indx_t i = ks2; i & im_src = cd.m_ImSrc;
    std::vector& im_des = cd.m_ImDes;
    std::vector& im_ker = cd.m_Kernel2D;

    const indx_t num_simd_elements = 8;
    const indx_t num_simd_elements2 = 4;

    for (indx_t i = ks2; i < im_h - ks2; i++)
    {
        indx_t j = ks2;
        while (j < im_w - ks2)
        {
            if (j + num_simd_elements <= im_w - ks2)
            {
                __m256 im_des_vals = _mm256_setzero_ps();
                for (indx_t k1 = -ks2; k1 <= ks2; k1++)
                {
                    for (indx_t k2 = -ks2; k2 <= ks2; k2++)
                    {
                        indx_t i_src = (i - k1) * im_w + j - k2;
                        indx_t i_ker = (k1 + ks2) * ks + k2 + ks2;
                        __m256 im_src_vals = _mm256_loadu_ps(&im_src[i_src]);
                        __m256 im_ker_vals = _mm256_set1_ps(im_ker[i_ker]);
                        im_des_vals = _mm256_fmadd_ps(im_src_vals, im_ker_vals, im_des_vals);
                    }
                }
                _mm256_storeu_ps(&im_des[i * im_w + j], im_des_vals);
                j += num_simd_elements;
            }
            else if (j + num_simd_elements2 <= im_w - ks2)
            {
                __m128 im_des_vals = _mm_setzero_ps();
                for (indx_t k1 = -ks2; k1 <= ks2; k1++)
                {
                    for (indx_t k2 = -ks2; k2 <= ks2; k2++)
                    {
                        indx_t i_src = (i - k1) * im_w + j - k2;
```

indx_t i_ker = (k1 + ks2) * ks + k2 + ks2;

__m128 im_src_vals = _mm_loadu_ps(&im_src[i_src]);

__m128 im_ker_vals = _mm_set1_ps(im_ker[i_ker]);

im_des_vals = _mm_fmadd_ps(im_src_vals, im_ker_vals, im_des_vals);

}

}

_mm_storeu_ps(&im_des[i * im_w + j], im_des_vals);

j += num_simd_elements2;

}

else

{

float im_des_val = 0;

for (indx_t k1 = -ks2; k1 <= ks2; k1++)

{

for (indx_t k2 = -ks2; k2 <= ks2; k2++)

{

indx_t i_src = (i - k1) * im_w + j - k2;

indx_t i_ker = (k1 + ks2) * ks + k2 + ks2;

float im_src_val = im_src[i_src];

float im_ker_val = im_ker[i_ker];

im_des_val += im_src_val * im_ker_val;

}

}

im_des[i * im_w + j] = im_des_val;

j += 1;

}

}

}

}

## 清单 6-3
示例 Ch06_03

```
代码清单 6-3 以文件`Ch06_03.h`开头。该文件顶部附近定义了一个名为`CD_2D`的结构体。该结构体包含输入图像、输出图像和卷积核矩阵，这些矩阵均使用 C++ STL 类`std::vector<float>`实现。结构体`CD_2D`还包含图像和卷积核的尺寸信息。在结构体`CD_2D`的定义之后，是一个名为`KERNEL_ID`的`enum`枚举类型。`Ch06_03_misc.cpp`中的函数`Init2D()`使用`KERNEL_ID`参数为卷积函数选择一个低通滤波器卷积核。在文件`Ch06_03.cpp`中，有一个名为`Convolve2D_F32()`的函数。该函数初始化`CD_2D`结构体，调用卷积计算函数，并保存最终图像。

文件`Ch06_03_fcpp.cpp`以函数`Convolve2D_F32_Cpp()`的定义开头。这个非 SIMD 函数使用标准 C++语句，利用指定的源图像和卷积核执行二维离散卷积。请注意，函数`Convolve2D_F32_Cpp()`使用了四个嵌套的 for 循环来实现本章前面定义的二维离散卷积方程。

函数`Convolve2D_F32_Cpp()`的 SIMD 对应版本名为`Convolve2D_F32_Iavx2()`。该函数的代码布局与本章前面看到的一维离散卷积函数有些类似。在函数`Convolve2D_F32_Iavx2()`中，最外层 for 循环中的索引变量`i`指定当前图像行，第二层 while 循环中的索引变量`j`指定当前图像列。while 循环中的第一个`if`语句验证当前行是否剩余`num_simd_elements`列或更多列。如果为真，则两个内部 for 循环使用源图像`im_src`和卷积核`im_ker`中的相应元素计算`im_des[i][j:j+7]`。请注意，这些 C++代码变量对应于二维离散卷积方程中的符号*y*、*x*和*g*。

计算每个`im_des[i][j]`所需的显式方程写起来很繁琐，尤其是对于大型卷积核。作为替代方案，图 6-7 展示了一个表格，其中列出了在使用`__m256` C++ SIMD 类型和 SIMD 算术时，计算每个输出信号元素所需的输入信号和卷积核（大小为 3×3）元素。该图使用了二维离散卷积方程的变量名。例如，要计算`y[i][j]`，其行中的每个输入信号元素都必须乘以每个表格列顶部所示的卷积核元素。然后将这些乘积求和，以生成最终的`y[i][j]`。请注意，表格中的每一列都包含连续的输入信号元素。这使得可以使用 C++ SIMD 内联函数`_mm256_loadu_ps()`加载输入信号元素。函数`_mm256_set1_ps()`广播卷积核中的单个元素，而`_mm256_fmadd_ps()`则执行所需的 FMA SIMD 算术。

![](img/519226_1_En_6_Fig7_HTML.png)

计算二维离散卷积中一个输出元素所需的输入信号和卷积核元素

回到代码清单 6-3，`Convolve2D_F32_Iavx2()`中的第二个`else if`代码块，在当前行剩余列数小于`num_simd_elements`但大于或等于`num_simd_elements2`时，计算`im_des[i][j:j+3]`。这有助于使用 128 位宽的 SIMD 操作数处理信号元素。最后的`else`代码块使用标量单精度浮点算术处理当前行中任何剩余的列。需要注意的是，卷积计算函数`Convolve2D_F32_Cpp()`和`Convolve2D_F32_Iavx2()`在执行计算时会忽略输入图像的边界元素。这就是图 6-3 输出图像中出现黑色边框的原因。在实际图像处理中，应用程序的功能需求通常决定是否需要额外处理来处理任何边界元素，或者是否可以忽略它们。附录 B 中列出的图像处理参考资料包含有关此主题的更多信息。以下是源代码示例 Ch06_03 的结果：
```

```
Performing convolutions

Saving destination image files

rc:       true

num_diff: 0

Running benchmark function Convolve2D_F32_bm - please wait

..................................................

Benchmark times saved to file Ch06_03_Convolve2D_F32_bm_OXYGEN4.csv
```

## 表 6-3
二维离散卷积（单精度）执行时间（微秒）

| CPU | Convolve2D_F32_Cpp() | Convolve2D_F32_Iavx2() |
| --- | --- | --- |
| Intel Core i7-8700K | 89569 | 11241 |
| Intel Core i5-11600K | 75609 | 9266 |

### 可分离卷积核
在本章前面，您了解到如果二维卷积核是可分离的，则可以使用两个独立的一维离散卷积来执行二维离散卷积。使用两个独立的一维离散卷积比单个二维离散卷积快得多，因为前者的算术运算总数要少得多。下一个源代码示例 Ch06_04 演示了如何使用两个独立的一维离散卷积来执行二维离散卷积。代码清单 6-4 显示了示例 Ch06_04 的源代码。

```cpp
//------------------------------------------------
//               Ch06_04.h
//------------------------------------------------
#pragma once
#include 
#include 
struct CD_1Dx2
{
    size_t m_ImH;
    size_t m_ImW;
    size_t m_KernelSize;
    std::vector m_ImSrc;
    std::vector m_ImDes;
    std::vector m_ImTmp;
    std::vector m_Kernel1Dx;
    std::vector m_Kernel1Dy;
};
enum class KERNEL_ID : unsigned int
{
    LowPass1Dx2_3x3, LowPass1Dx2_5x5, LowPass1Dx2_7x7,
    LowPass1Dx2_9x9, LowPass1Dx2_15x15
};
// Ch06_04_fcpp.cpp
extern void Convolve1Dx2_F32_Cpp(CD_1Dx2& cd);
extern void Convolve1Dx2_F32_Iavx2(CD_1Dx2& cd);
// Ch06_04_misc.cpp
extern bool CheckArgs1Dx2(const CD_1Dx2& cd);
extern void Init1Dx2(std::array& cd, const char* fn, KERNEL_ID id);
// Ch06_04_misc2.cpp
extern void DisplayKernel1Dx2(float sigma, size_t ks);
extern void GetKernel1Dx2(CD_1Dx2& cd, KERNEL_ID id);
```


// Ch06_04_bm.cpp

extern void `Convolve1Dx2_F32_bm`(void);

// 其他常量

const `KERNEL_ID` `c_KernelID` = `KERNEL_ID::LowPass1Dx2_15x15`;

const `KERNEL_ID` `c_KernelID_BM` = `KERNEL_ID::LowPass1Dx2_9x9`;

//------------------------------------------------

//               Ch06_04_fcpp.cpp

//------------------------------------------------

#include

#include

#include `"Ch06_04.h"`

#include `"MiscTypes.h"`

void `Convolve1Dx2_F32_Cpp`(`CD_1Dx2`& `cd`)

{

if (!`CheckArgs1Dx2`(`cd`))

throw `std::runtime_error`("`Convolve1Dx2_F32_Cpp() - CheckArgs failed`");

`indx_t` `ks` = (`indx_t`)`cd`.`m_KernelSize`;

`indx_t` `ks2` = `ks` / 2;

`indx_t` `im_h` = `cd`.`m_ImH`;

`indx_t` `im_w` = `cd`.`m_ImW`;

const `std::vector`& `im_src` = `cd`.`m_ImSrc`;

`std::vector`& `im_des` = `cd`.`m_ImDes`;

`std::vector`& `im_tmp` = `cd`.`m_ImTmp`;

const `std::vector`& `im_ker_x` = `cd`.`m_Kernel1Dx`;

const `std::vector`& `im_ker_y` = `cd`.`m_Kernel1Dy`;

// 执行一维卷积（X 方向）

for (`indx_t` `i` = `ks2`; `i` < `im_h` - `ks2`; `i`++)

{

`indx_t` `j` = `ks2`;

while (`j` < `im_w` - `ks2`)

{

if (`j` + `num_simd_elements` <= `im_w` - `ks2`)

{

`__m256` `im_tmp_vals` = `_mm256_setzero_ps`();

for (`indx_t` `k` = -`ks2`; `k` <= `ks2`; `k`++)

{

`__m256` `im_src_vals` = `_mm256_loadu_ps`(&`im_src`[`i` * `im_w` + `j` - `k`]);

`__m256` `im_ker_vals` = `_mm256_set1_ps`(`im_ker_x`[`k` + `ks2`]);

`im_tmp_vals` = `_mm256_fmadd_ps`(`im_src_vals`, `im_ker_vals`, `im_tmp_vals`);

}

`_mm256_storeu_ps`(&`im_tmp`[`i` * `im_w` + `j`], `im_tmp_vals`);

`j` += `num_simd_elements`;

}

else if (`j` + `num_simd_elements2` <= `im_w` - `ks2`)

{

`__m128` `im_tmp_vals` = `_mm_setzero_ps`();

for (`indx_t` `k` = -`ks2`; `k` <= `ks2`; `k`++)

{

`__m128` `im_src_vals` = `_mm_loadu_ps`(&`im_src`[`i` * `im_w` + `j` - `k`]);

`__m128` `im_ker_vals` = `_mm_set1_ps`(`im_ker_x`[`k` + `ks2`]);

`im_tmp_vals` = `_mm_fmadd_ps`(`im_src_vals`, `im_ker_vals`, `im_tmp_vals`);

}

`_mm_storeu_ps`(&`im_tmp`[`i` * `im_w` + `j`], `im_tmp_vals`);

`j` += `num_simd_elements2`;

}

else

{

`__m128` `im_tmp_vals` = `_mm_setzero_ps`();

for (`indx_t` `k` = -`ks2`; `k` <= `ks2`; `k`++)

{

`__m128` `im_src_vals` = `_mm_load_ss`(&`im_src`[`i` * `im_w` + `j` - `k`]);

`__m128` `im_ker_vals` = `_mm_load_ss`(&`im_ker_x`[`k` + `ks2`]);

`im_tmp_vals` = `_mm_fmadd_ss`(`im_src_vals`, `im_ker_vals`, `im_tmp_vals`);

}

`_mm_store_ss`(&`im_tmp`[`i` * `im_w` + `j`], `im_tmp_vals`);

`j` += 1;

}

}

}

// 执行一维卷积（Y 方向）

`indx_t` `j` = `ks2`;

while (`j` < `im_w` - `ks2`)

{

if (`j` + `num_simd_elements` <= `im_w` - `ks2`)

{

for (`indx_t` `i` = `ks2`; `i` < `im_h` - `ks2`; `i`++)

{

`__m256` `im_des_vals` = `_mm256_setzero_ps`();

for (`indx_t` `k` = -`ks2`; `k` <= `ks2`; `k`++)

{

`__m256` `im_tmp_vals` = `_mm256_loadu_ps`(&`im_tmp`[(`i` - `k`) * `im_w` + `j`]);

`__m256` `im_ker_vals` = `_mm256_set1_ps`(`im_ker_y`[`k` + `ks2`]);

`im_des_vals` = `_mm256_fmadd_ps`(`im_tmp_vals`, `im_ker_vals`, `im_des_vals`);

}

`_mm256_storeu_ps`(&`im_des`[`i` * `im_w` + `j`], `im_des_vals`);

}

`j` += `num_simd_elements`;

}

else if (`j` + `num_simd_elements2` <= `im_w` - `ks2`)

{

for (`indx_t` `i` = `ks2`; `i` < `im_h` - `ks2`; `i`++)

{

`__m128` `im_des_vals` = `_mm_setzero_ps`();

for (`indx_t` `k` = -`ks2`; `k` <= `ks2`; `k`++)

{

`__m128` `im_tmp_vals` = `_mm_loadu_ps`(&`im_tmp`[(`i` - `k`) * `im_w` + `j`]);

`__m128` `im_ker_vals` = `_mm_set1_ps`(`im_ker_y`[`k` + `ks2`]);

`im_des_vals` = `_mm_fmadd_ps`(`im_tmp_vals`, `im_ker_vals`, `im_des_vals`);

}

`_mm_storeu_ps`(&`im_des`[`i` * `im_w` + `j`], `im_des_vals`);

}

`j` += `num_simd_elements2`;

}

else

{

for (`indx_t` `i` = `ks2`; `i` < `im_h` - `ks2`; `i`++)

{

`__m128` `im_des_vals` = `_mm_setzero_ps`();

for (`indx_t` `k` = -`ks2`; `k` <= `ks2`; `k`++)

{

`__m128` `im_tmp_vals` = `_mm_load_ss`(&`im_tmp`[(`i` - `k`) * `im_w` + `j`]);

`__m128` `im_ker_vals` = `_mm_load_ss`(&`im_ker_y`[`k` + `ks2`]);

`im_des_vals` = `_mm_fmadd_ss`(`im_tmp_vals`, `im_ker_vals`, `im_des_vals`);

}

`_mm_store_ss`(&`im_des`[`i` * `im_w` + `j`], `im_des_vals`);

}

`j` += 1;

}

}

}

清单 6-4

示例 Ch06_04


在清单 6-4 中，头文件 `Ch06_04.h` 以定义名为 `CD_1Dx2` 的结构体开始。该结构体保存了卷积计算函数所使用的数据。结构体 `CD_1Dx2` 与上一个示例中使用的结构体 `CD_2D` 有两个显著区别。首先，结构体 `CD_1Dx2` 包含第三个名为 `m_ImTmp` 的图像缓冲区。这个临时缓冲区保存了第一次一维离散卷积的结果。第二个显著变化是，结构体 `CD_1Dx2` 包含两个一维卷积核 `m_Kernel1Dx` 和 `m_Kernel1Dy`，而不是单个二维离散卷积核。清单 6-4 中未显示文件 `Ch06_04_misc.cpp` 和 `Ch06_04.cpp`。这些文件包含执行数据结构初始化、图像加载和保存等功能的函数，并且与示例 `Ch06_03` 中使用的函数非常相似。当然，它们都包含在软件下载包中。

文件 `Ch06_04_fcpp.cpp` 中的第一个函数 `Convolve1Dx2_F32_Cpp()` 使用标准 C++ 语句实现了双一维离散卷积。请注意，`Convolve1Dx2_F32_Cpp()` 使用两个独立的代码块执行其卷积操作。第一个代码块包含三个嵌套的 for 循环，这些循环使用源图像缓冲区 `im_src` 的 x 轴执行一维卷积。此卷积的结果保存到临时图像缓冲区 `im_tmp` 中。函数 `Convolve1Dx2_F32_Cpp()` 中的第二个代码块使用 `im_tmp` 的 y 轴执行一维卷积。此一维卷积的结果保存到输出图像缓冲区 `im_des` 中。

`Convolve1Dx2_F32_Cpp()` 的 SIMD 对应函数名为 `Convolve1Dx2_F32_Iavx2()`。该函数也分为两个明确的部分，分别执行独立的一维离散卷积。第一部分使用 C++ SIMD 内联函数和输入图像 `im_src` 的 x 轴执行一维离散卷积。此部分使用的逻辑与上一个示例类似，即测试 `num_simd_elements` 和 `num_simd_elements2` 以确定应使用 256 位宽、128 位宽还是标量操作数。`Convolve1Dx2_F32_Cpp()` 中的第二部分使用 `im_tmp` 的 y 轴执行一维离散卷积，并将结果保存到输出图像 `im_des`。以下是源代码示例 `Ch06_04` 的结果：

```
Performing convolutions

Saving destination image files

rc:       true

num_diff: 0

Running benchmark function Convolve1Dx2_F32_bm - please wait

..................................................

Benchmark times saved to file Ch06_04_Convolve1Dx2_F32_bm_OXYGEN4.csv
```

表 6-4 显示了源代码示例 `Ch06_04` 的一些基准测试时间测量结果。这些测量是使用测试图像 `ImageE.png` 和一个执行低通滤波的 9 × 9 卷积核进行的。如果比较表 6-3 和表 6-4 中的执行时间，很明显，编写使用两个独立一维离散卷积来实现二维离散卷积的函数是值得的。这对于标准 C++ 和 SIMD 算法都是如此。

表 6-4

二维离散卷积（单精度）执行时间（微秒）

| CPU | `Convolve1Dx2_F32_Cpp()` | `Convolve1Dx2_F32_Iavx2()` |
| --- | --- | --- |
| Intel Core i7-8700K | 21568 | 3623 |
| Intel Core i5-11600K | 14395 | 2467 |

源代码示例 `Ch06_05` 包含一个简单的函数，用于比较示例 `Ch06_03` 和 `Ch06_04` 中卷积函数生成的输出图像。理论上，这些图像应该是相同的。然而，在比较图像时，允许像素值有 ±1 的差异，以考虑浮点运算的非结合性。以下是结果：

```
Comparing convolution result images

../Ch06_03/Ch06_03_ImageE_Conv2D_0.png

../Ch06_03/Ch06_03_ImageE_Conv2D_1.png

../Ch06_04/Ch06_04_ImageE_Conv2D_0.png

../Ch06_04/Ch06_04_ImageE_Conv2D_1.png

All images are alike
```

在源代码文件`Ch06_05.cpp`中，将`max_d = 1`改为`max_d = 0`只会产生少量像素值差异。

## 总结

本章演示的大多数C++ SIMD内联函数在前面的章节中也使用过。然而，也引入了一些新函数，这些函数连同常用的尺寸变体总结在表6-5中。在进入下一章之前，您应该理解表6-5中每个函数所执行的SIMD算术计算或数据操作。

表6-5 第6章的C++ SIMD内联函数总结

| C++ SIMD 函数名 | 描述 |
| --- | --- |
| `_mm_fmadd_sd, _ss` | 标量融合乘加 |
| `_mm_load_sd, _ss` | 加载标量浮点元素 |
| `_mm_mul_pd, _ps` | 打包浮点乘法 |
| `_mm_mul_sd, _ss` | 标量浮点乘法 |
| `_mm_set1_pd, _ps` | 广播浮点值 |
| `_mm_setzero_pd, _ps` | 将打包浮点元素设置为零 |
| `_mm_store_sd, _ss` | 存储标量浮点元素 |

# 7. AVX-512 C++ 编程：第一部分

在前五章中，您学习了如何使用C++ SIMD内联函数编写利用AVX和AVX2计算能力的函数。您即将阅读的本章将介绍AVX-512 SIMD编程。本章首先简要概述AVX-512及其各种指令集扩展。接着是一节解释如何使用512位宽操作数进行基本打包整数算术运算。本章最后通过一节演示了使用AVX-512 C++ SIMD内联函数的一些基于整数的图像处理技术。

## AVX-512 概述

AVX-512是一组相互关联但又各不相同的指令集扩展。符合AVX-512规范的处理器必须至少支持`AVX-512`基础（`AVX512F`）指令集扩展。该扩展包含使用512位宽SIMD操作数执行基本算术运算的指令，这些操作数可以是打包的浮点（单精度或双精度）元素或打包的整数（32位或64位）元素。`AVX512F`扩展还包含执行排列、数据转换和分散操作（分散操作是收集操作的逆操作）的指令。其他指令也可用，这些指令记录在附录B列出的编程参考手册中。

表7-1列出了已集成到英特尔主流服务器和高端桌面处理器中的`AVX-512`指令集扩展。该表还包括已宣布将包含在未来英特尔处理器中的`AVX-512`指令集扩展。表7-1中未列出的是仅在专用处理器（如英特尔至强融核）上可用的`AVX-512`指令集扩展。与其他x86指令集扩展（如`AVX`、`AVX2`、`FMA`等）一样，程序绝不能仅根据处理器名称、型号或底层微架构，就假定其宿主机处理器支持表7-1中所示的任何`AVX-512`指令集扩展。为了确保与未来处理器的软件兼容性，程序应始终在运行时验证所需的`AVX-512`指令集扩展是否可用。您将在第9章中学习如何做到这一点。

表7-1 AVX-512 指令集扩展概述

| 扩展名称（CPUID 标志） | 描述 |
| --- | --- |
| `AVX512F` | 基础指令 |
| `AVX512CD` | 冲突检测指令 |
| `AVX512DQ` | 双字和四字指令 |
| `AVX512BW` | 字节和字指令 |
| `AVX512VL` | 128位和256位向量长度指令 |
| `AVX512_IFMA` | 整数融合乘加 |
| `AVX512_VBMI` | 向量字节操作指令 |
| `AVX512_VNNI` | 向量神经网络指令 |
| `AVX512_VPOPCNTDQ` | 向量位计数指令 |
| `AVX512_VBMI2` | 向量字节操作指令 |
| `AVX512_BITALG` | 向量位操作指令 |
| `AVX512_BF16` | 向量神经网络指令（BFLOAT16格式） |
| `AVX512_VP2INTERSECT` | 向量对交集指令 |
| `AVX512_FP16` | 向量半精度浮点 |

表7-1的“扩展名称”列中显示的文本字符串与x86 `cpuid`（CPU识别）指令使用的标志名称相匹配。程序可以使用此指令来确定其宿主机处理器的功能信息，包括`AVX`、`AVX2`和`AVX-512`的可用性。您将在第9章中了解更多关于`cpuid`指令的信息。本书中发布的`AVX-512`源代码示例需要支持以下`AVX-512`指令集扩展的处理器：`AVX512F`、`AVX512BW`、`AVX512DQ`和`AVX512VL`。宿主机操作系统也必须支持`AVX-512`。支持`AVX-512`的主流操作系统包括Windows 10或更高版本，以及基于3.15或更高版本内核的Linux发行版。

## 整数算术

在本节中，您将学习如何使用`AVX-512` C++ SIMD内联函数执行基本的整数算术运算。您还将学习如何应用合并掩码和归零掩码。除了更宽的SIMD操作数之外，这些指令级操作可能是将`AVX-512`与其前身指令集扩展`AVX`和`AVX2`区分开来的最重要特性。

### 基本算术

清单7-1显示了示例`Ch07_01`的源代码。此示例演示了使用512位宽操作数和打包整数元素的基本算术运算。源代码示例`Ch07_01`还突出了`AVX/AVX2`与`AVX-512` C++ SIMD内联函数之间的一些相似之处。

```cpp
//------------------------------------------------
//               ZmmVal.h
//------------------------------------------------

#pragma once
#include <cstdint>
#include <cstring>
#include <iomanip>
#include <iostream>

struct alignas(64) ZmmVal
{
public:
    union
    {
        int8_t m_I8[64];
        int16_t m_I16[32];
        int32_t m_I32[16];
        int64_t m_I64[8];
        uint8_t m_U8[64];
        uint16_t m_U16[32];
        uint32_t m_U32[16];
        uint64_t m_U64[8];
        float m_F32[16];
        double m_F64[8];
    };
};

//------------------------------------------------
//               Ch07_01.h
//------------------------------------------------

#pragma once
#include <cstdint>
#include "ZmmVal.h"

// Ch07_01_fcpp.cpp
extern void MathI16_Iavx512(ZmmVal c[6], const ZmmVal* a, const ZmmVal* b);
extern void MathI64_Iavx512(ZmmVal c[6], const ZmmVal* a, const ZmmVal* b);

//------------------------------------------------
//               Ch07_01.cpp
//------------------------------------------------

#include <cstdint>
#include <iostream>
#include <string>
#include "Ch07_01.h"

static void MathI16(void);
static void MathI64(void);

int main()
{
    MathI16();
    MathI64();

    return 0;
}

static void MathI16(void)
{
    ZmmVal a, b, c[6];

    a.m_I16[0] = 10;       b.m_I16[0] = 100;
    a.m_I16[1] = 20;       b.m_I16[1] = 200;
    a.m_I16[2] = 30;       b.m_I16[2] = 300;
    a.m_I16[3] = 40;       b.m_I16[3] = 400;
    a.m_I16[4] = 50;       b.m_I16[4] = 500;
    a.m_I16[5] = 60;       b.m_I16[5] = 600;
    a.m_I16[6] = 70;       b.m_I16[6] = 700;
    a.m_I16[7] = 80;       b.m_I16[7] = 800;
    a.m_I16[8] = 1000;     b.m_I16[8] = -100;
    a.m_I16[9] = 2000;     b.m_I16[9] = 200;
    a.m_I16[10] = 3000;    b.m_I16[10] = -300;
    a.m_I16[11] = 4000;    b.m_I16[11] = 400;
```

# 清单 7-1

## 示例 Ch07_01

`a.m_I16[12] = 5000;    b.m_I16[12] = -500;`
`a.m_I16[13] = 6000;    b.m_I16[13] = 600;`
`a.m_I16[14] = 7000;    b.m_I16[14] = -700;`
`a.m_I16[15] = 8000;    b.m_I16[15] = 800;`
`a.m_I16[16] = -1000;   b.m_I16[16] = 100;`
`a.m_I16[17] = -2000;   b.m_I16[17] = -200;`
`a.m_I16[18] = 3000;    b.m_I16[18] = 303;`
`a.m_I16[19] = 4000;    b.m_I16[19] = -400;`
`a.m_I16[20] = -5000;   b.m_I16[20] = 500;`
`a.m_I16[21] = -6000;   b.m_I16[21] = -600;`
`a.m_I16[22] = -7000;   b.m_I16[22] = 700;`
`a.m_I16[23] = -8000;   b.m_I16[23] = 800;`
`a.m_I16[24] = 30000;   b.m_I16[24] = 3000;      // 加法溢出`
`a.m_I16[25] = 6000;    b.m_I16[25] = 32000;     // 加法溢出`
`a.m_I16[26] = -25000;  b.m_I16[26] = -27000;    // 加法溢出`
`a.m_I16[27] = 8000;    b.m_I16[27] = 28700;     // 加法溢出`
`a.m_I16[28] = 2000;    b.m_I16[28] = -31000;    // 减法溢出`
`a.m_I16[29] = 4000;    b.m_I16[29] = -30000;    // 减法溢出`
`a.m_I16[30] = -3000;   b.m_I16[30] = 32000;     // 减法溢出`
`a.m_I16[31] = -15000;  b.m_I16[31] = 24000;     // 减法溢出`
`MathI16_Iavx512(c, &a, &b);`

`std::cout`

```
#include "Ch07_01.h"

void MathI16_Iavx512(ZmmVal c[6], const ZmmVal* a, const ZmmVal* b)
{
    __m512i a_vals = _mm512_load_si512((__m512i*)a);
    __m512i b_vals = _mm512_load_si512((__m512i*)b);

    __m512i c_vals0 = _mm512_add_epi16(a_vals, b_vals);
    __m512i c_vals1 = _mm512_adds_epi16(a_vals, b_vals);
    __m512i c_vals2 = _mm512_sub_epi16(a_vals, b_vals);
    __m512i c_vals3 = _mm512_subs_epi16(a_vals, b_vals);
    __m512i c_vals4 = _mm512_min_epi16(a_vals, b_vals);
    __m512i c_vals5 = _mm512_max_epi16(a_vals, b_vals);

    _mm512_store_si512((__m512i*)&c[0], c_vals0);
    _mm512_store_si512((__m512i*)&c[1], c_vals1);
    _mm512_store_si512((__m512i*)&c[2], c_vals2);
    _mm512_store_si512((__m512i*)&c[3], c_vals3);
    _mm512_store_si512((__m512i*)&c[4], c_vals4);
    _mm512_store_si512((__m512i*)&c[5], c_vals5);
}

void MathI64_Iavx512(ZmmVal c[6], const ZmmVal* a, const ZmmVal* b)
{
    __m512i a_vals = _mm512_load_si512((__m512i*)a);
    __m512i b_vals = _mm512_load_si512((__m512i*)b);

    __m512i c_vals0 = _mm512_add_epi64(a_vals, b_vals);
    __m512i c_vals1 = _mm512_sub_epi64(a_vals, b_vals);
    __m512i c_vals2 = _mm512_mullo_epi64(a_vals, b_vals);
    __m512i c_vals3 = _mm512_sllv_epi64(a_vals, b_vals);
    __m512i c_vals4 = _mm512_srav_epi64(a_vals, b_vals);
    __m512i c_vals5 = _mm512_abs_epi64(a_vals);

    _mm512_store_si512((__m512i*)&c[0], c_vals0);
    _mm512_store_si512((__m512i*)&c[1], c_vals1);
    _mm512_store_si512((__m512i*)&c[2], c_vals2);
    _mm512_store_si512((__m512i*)&c[3], c_vals3);
    _mm512_store_si512((__m512i*)&c[4], c_vals4);
    _mm512_store_si512((__m512i*)&c[5], c_vals5);
}
```

清单 7-1 以 C++ 结构体 `ZmmVal` 的定义开始，该结构体定义在头文件 `ZmmVal.h` 中。这个结构体是你在前面章节中看到的 `XmmVal` 和 `YmmVal` 结构体的 512 位宽对应版本。与 `XmmVal` 和 `YmmVal` 类似，`ZmmVal` 结构体包含一个匿名的公有联合体，用于促进函数之间的 SIMD 数据交换。它还包含几个字符串格式化成员函数。这些函数未在清单 7-1 中显示，但包含在下载的软件包中。`ZmmVal` 定义中使用的 `alignas(64)` 说明符指示 C++ 编译器将每个 `ZmmVal` 实例对齐到 64 字节边界。

在清单 7-1 中 `ZmmVal` 定义之后是文件 `Ch07_01.h`。该文件包含了此源代码示例所需的函数声明。请注意，函数声明使用了 `ZmmVal` 结构体。文件 `Ch07_01.cpp` 包含函数 `MathI16()` 和 `MathI64()`。函数 `MathI16()` 为 C++ SIMD 计算函数 `MathI16_Iavx512()` 执行测试用例初始化，该函数使用 16 位宽的整数元素实现 SIMD 算术运算。函数 `MathI64()` 与 `MathI16()` 类似，只是它使用 64 位宽的整数元素。

函数 `MathI16_Iavx512()` 的执行以调用 `_mm512_load_si512()` 开始。该函数将参数值 `a` 的整数元素加载到 `__m512i` 对象 `a_vals` 中。`__m512i` 对象是一种 C++ SIMD 内部数据类型，用于保存 512 位（64 字节）的打包整数数据。随后的 `_mm512_load_si512()` 调用将参数值 `b` 的整数元素加载到 `b_vals` 中。请注意，函数 `_mm512_load_si512()` 要求其内存参数在 64 字节边界上对齐。这就是为什么结构体 `ZmmVal` 使用 `alignas(64)` 说明符定义的原因。

在两次加载操作之后，`MathI16_Iavx512()` 使用 C++ SIMD 内部函数 `_mm512_add_epi16()` 和 `_mm512_adds_epi16()` 来执行使用 16 位宽整数元素的打包整数加法。请注意，函数 `_mm512_adds_epi16()` 执行饱和加法。接下来的两个调用 `_mm512_sub_epi16()` 和 `_mm512_subs_epi16()` 执行打包整数减法。随后对 `_mm512_min_epi16()` 和 `_mm512_max_epi16()` 的调用执行有符号打包整数比较。`MathI16_Iavx512()` 中的最后一个代码块包含一系列 `_mm512_store_si512()` 调用，用于保存计算结果。与其加载对应函数类似，函数 `_mm512_store_si512()` 要求目标内存缓冲区在 64 字节边界上对齐。

函数 `MathI64_Iavx512()` 与 `MathI16_Iavx512()` 类似，但使用 64 位而不是 16 位宽的整数元素。C++ SIMD 内部函数 `_mm512_add_epi64()` 和 `_mm512_sub_epi64()` 分别执行打包整数加法和减法。C++ SIMD 内部函数 `_mm512_mullo_epi64()` 执行打包的 64 位整数乘法，并保存每个 128 位乘积的低 64 位。函数 `_mm512_sllv_epi64()` 和 `_mm512_srav_epi64()` 分别执行逻辑左移和算术右移。`a_vals` 中的每个元素根据 `b_vals` 对应元素位置中的位数进行左移或右移。`MathI64_Iavx512()` 中最后一个 C++ SIMD 内部函数调用 `_mm512_abs_epi64()` 计算打包的绝对值。以下是源代码示例 `Ch07_01` 的结果：

```
Results for MathI16

i        a        b      add     adds      sub     subs       min     max
```

```
0       10      100      110      110      -90      -90       10      100
1       20      200      220      220     -180     -180       20      200
2       30      300      330      330     -270     -270       30      300
3       40      400      440      440     -360     -360       40      400
4       50      500      550      550     -450     -450       50      500
5       60      600      660      660     -540     -540       60      600
6       70      700      770      770     -630     -630       70      700
7       80      800      880      880     -720     -720       80      800
8     1000     -100      900      900     1100     1100     -100     1000
9     2000      200     2200     2200     1800     1800      200     2000
10     3000     -300     2700     2700     3300     3300     -300     3000
11     4000      400     4400     4400     3600     3600      400     4000
12     5000     -500     4500     4500     5500     5500     -500     5000
13     6000      600     6600     6600     5400     5400      600     6000
14     7000     -700     6300     6300     7700     7700     -700     7000
15     8000      800     8800     8800     7200     7200      800     8000
16    -1000      100     -900     -900    -1100    -1100    -1000      100
17    -2000     -200    -2200    -2200    -1800    -1800    -2000     -200
18     3000      303     3303     3303     2697     2697      303     3000
19     4000     -400     3600     3600     4400     4400     -400     4000
20    -5000      500    -4500    -4500    -5500    -5500    -5000      500
21    -6000     -600    -6600    -6600    -5400    -5400    -6000     -600
22    -7000      700    -6300    -6300    -7700    -7700    -7000      700
23    -8000      800    -7200    -7200    -8800    -8800    -8000      800
24    30000     3000   -32536    32767    27000    27000     3000    30000
25     6000    32000   -27536    32767   -26000   -26000     6000    32000
26   -25000   -27000    13536   -32768     2000     2000   -27000   -25000
27     8000    28700   -28836    32767   -20700   -20700     8000    28700
28     2000   -31000   -29000   -29000   -32536    32767   -31000     2000
29     4000   -30000   -26000   -26000   -31536    32767   -30000     4000
30    -3000    32000    29000    29000    30536   -32768    -3000    32000
31   -15000    24000     9000     9000    26536   -32768   -15000    24000

MathI64 的结果
i      a      b      add      sub      mul      sll      sra      abs

0     64      4       68       60      256     1024        4       64
1   1024      5     1029     1019     5120    32768       32     1024
2  -2048      2    -2046    -2050    -4096    -8192     -512     2048
3   8192      5     8197     8187    40960   262144      256     8192
4   -256      8     -248     -264    -2048   -65536       -1      256
5   4096      7     4103     4089    28672   524288       32     4096
6     16      3       19       13       48      128        2       16
7    512      6      518      506     3072    32768        8      512

对 AVX-512 的一个批评是，表 7-1 中列出的众多指令扩展容易引发混淆。在源代码示例 `Ch07_01` 中，C++ SIMD 内联函数 `_mm512_add_epi64()` 要求处理器支持 `AVX512F`。然而，函数 `_mm512_add_epi16()` 和 `_mm512_mullo_epi64()` 则分别要求处理器支持 `AVX512BW` 和 `AVX512DQ`。自从 AVX-512 推出以来，英特尔销售的主流服务器和高端桌面处理器都已支持这三种 AVX-512 指令集扩展，并且这种情况在未来的处理器中也不太可能改变。尽管如此，正如本章前面所述，程序应在运行时始终验证主机处理器是否具备所需的任何 AVX-512 指令集扩展。英特尔内联函数指南网站（[`https://software.intel.com/sites/landingpage/IntrinsicsGuide/`](https://software.intel.com/sites/landingpage/IntrinsicsGuide/)）包含了关于各种 AVX-512 C++ SIMD 内联函数及其相关 CPUID 标志的更多信息。

### 合并掩码与归零掩码

与 AVX 和 AVX2 不同，大多数 AVX-512 指令支持一个掩码参数。此掩码参数有助于按元素条件性地合并或清零 SIMD 操作的结果。

图 7-1 更详细地说明了掩码参数的用法。在该图中，第一个示例展示了 AVX-512 C++ SIMD 内联函数 `_mm512_add_epi32()` 的执行。此函数计算的结果类似于你在前几章学到的 `_mm_add_epi32()` 和 `_mm256_add_epi32()` 函数。第二个示例展示了 `_mm512_mask_add_epi32()` 的执行，它包含掩码参数 `m`。在此示例中，处理器仅对 `m` 中对应位设置为 1 的那些 SIMD 元素执行加法；否则，处理器将参数 `c` 中的对应 SIMD 元素复制到 `d` 中。这称为合并掩码。最后一个示例 `_mm512_maskz_add_epi32()` 与第二个示例类似，但改用归零掩码。使用归零掩码时，处理器也仅对 `m` 中对应位设置为 1 的那些 SIMD 元素执行加法；否则，处理器将该 SIMD 元素设置为零。

![](img/519226_1_En_7_Fig1_HTML.png)

图 7-1

`_mm512_add_epi32()`、`_mm512_mask_add_epi32()` 和 `_mm512_maskz_add_epi32()` 的执行示例

清单 7-2 展示了示例 `Ch07_02` 的源代码。此示例演示了使用合并掩码或归零掩码的各种 C++ SIMD 内联函数的用法。

```

# 示例 Ch07_02

列表 7-2

## `Ch07_02.h`

```cpp
//------------------------------------------------

//               Ch07_02.h

//------------------------------------------------

#pragma once

#include 

#include "ZmmVal.h"

// Ch07_02_fcpp.cpp

extern void MaskOpI64a_Iavx512(ZmmVal c[5], uint8_t mask, const ZmmVal* a,

const ZmmVal* b);

extern void MaskOpI64b_Iavx512(ZmmVal c[5], uint8_t mask, const ZmmVal* a,

const ZmmVal* b1, const ZmmVal* b2);

extern void MaskOpI64c_Iavx512(ZmmVal* c, const ZmmVal* a, int64_t x1, int64_t x2);
```

## `Ch07_02.cpp`

```cpp
//------------------------------------------------

//               Ch07_02.cpp

//------------------------------------------------

#include 

#include 

#include 

#include "Ch07_02.h"

static void MaskOpI64a(void);

static void MaskOpI64b(void);

static void MaskOpI64c(void);

int main()

{

MaskOpI64a();

MaskOpI64b();

MaskOpI64c();

return 0;

}

static void MaskOpI64a(void)

{

ZmmVal a, b, c[5];

uint8_t mask = 0x7b;

const char nl = '\n', sp = ' ';

a.m_I64[0] = 64;        b.m_I64[0] = 4;

a.m_I64[1] = 1024;      b.m_I64[1] = 5;

a.m_I64[2] = -2048;     b.m_I64[2] = 2;

a.m_I64[3] = 8192;      b.m_I64[3] = 5;

a.m_I64[4] = -256;      b.m_I64[4] = 8;

a.m_I64[5] = 4096;      b.m_I64[5] = 7;

a.m_I64[6] = 16;        b.m_I64[6] = 3;

a.m_I64[7] = 512;       b.m_I64[7] = 6;

MaskOpI64a_Iavx512(c, mask, &a, &b);

std::cout 

## `Ch07_02_fcpp.cpp`

```cpp
//------------------------------------------------

//               Ch07_02_fcpp.cpp

//------------------------------------------------

#include 

#include "Ch07_02.h"

void MaskOpI64a_Iavx512(ZmmVal c[5], uint8_t mask, const ZmmVal* a, const ZmmVal* b)

{

__m512i a_vals = _mm512_load_si512((__m512i*)a);

__m512i b_vals = _mm512_load_si512((__m512i*)b);

__m512i c_vals0 = _mm512_maskz_add_epi64(mask, a_vals, b_vals);

__m512i c_vals1 = _mm512_maskz_sub_epi64 (mask, a_vals, b_vals);

__m512i c_vals2 = _mm512_maskz_mullo_epi64(mask, a_vals, b_vals);

__m512i c_vals3 = _mm512_maskz_sllv_epi64(mask, a_vals, b_vals) ;

__m512i c_vals4 = _mm512_maskz_srav_epi64(mask, a_vals, b_vals) ;

_mm512_store_si512((__m512i*)&c[0], c_vals0);

_mm512_store_si512((__m512i*)&c[1], c_vals1);

_mm512_store_si512((__m512i*)&c[2], c_vals2);

_mm512_store_si512((__m512i*)&c[3], c_vals3);

_mm512_store_si512((__m512i*)&c[4], c_vals4);

}

void MaskOpI64b_Iavx512(ZmmVal c[5], uint8_t mask, const ZmmVal* a, const ZmmVal* b1, const ZmmVal* b2)

{

__m512i a_vals = _mm512_load_si512((__m512i*)a);

__m512i b1_vals = _mm512_load_si512((__m512i*)b1);

__m512i b2_vals = _mm512_load_si512((__m512i*)b2);

__m512i c_vals0 = _mm512_mask_add_epi64(a_vals, mask, b1_vals, b2_vals);

__m512i c_vals1 = _mm512_mask_sub_epi64(a_vals, mask, b1_vals, b2_vals) ;

__m512i c_vals2 = _mm512_mask_mullo_epi64(a_vals, mask, b1_vals, b2_vals);

__m512i c_vals3 = _mm512_mask_sllv_epi64(a_vals, mask, b1_vals, b2_vals) ;

__m512i c_vals4 = _mm512_mask_srav_epi64(a_vals, mask, b1_vals, b2_vals) ;

_mm512_store_si512((__m512i*)&c[0], c_vals0);

_mm512_store_si512((__m512i*)&c[1], c_vals1);

_mm512_store_si512((__m512i*)&c[2], c_vals2);

_mm512_store_si512((__m512i*)&c[3], c_vals3);

_mm512_store_si512((__m512i*)&c[4], c_vals4);

}

void MaskOpI64c_Iavx512(ZmmVal* c, const ZmmVal* a, int64_t x1, int64_t x2)

{

__m512i a_vals = _mm512_load_si512((__m512i*)a);

__m512i x1_vals = _mm512_set1_epi64(x1);

__m512i x2_vals = _mm512_set1_epi64(x2);

// c_vals[i] = (a_vals[i] >= x1) ? a_vals[i] + x2 : a_vals[i]

__mmask8 mask_ge = _mm512_cmpge_epi64_mask(a_vals, x1_vals);

__m512i c_vals = _mm512_mask_add_epi64(a_vals, mask_ge, a_vals, x2_vals);

_mm512_store_si512((__m512i*)c, c_vals);

}
```

# AVX-512 内联函数

在列表 7-2 中，文件`Ch07_02.h`包含了本例的函数声明。下一个文件`Ch07_02.cpp`定义了函数`MaskOpI64a()`、`MaskOpI64b()`和`MaskOpI64c()`。这些函数为 SIMD 计算函数执行测试用例设置。它们还将结果输出到`std::cout`。

文件`Ch07_02_fcpp.cpp`中的第一个函数名为`MaskOpI64a_Iavx512()`。该函数演示了几个执行零掩码操作的 C++ SIMD 内联函数的用法。请注意，参数值`mask`被声明为`uint8_t`类型。此处使用此类型是因为每个位位置对应于一个 512 位宽的打包 64 位整数 SIMD 操作数的一个元素（回想一下，一个 512 位宽的 SIMD 操作数可以容纳八个 64 位整数）。下一个函数`MaskOpI64b_Iavx512()`执行与`MaskOpI64a_Iavx512()`相同的算术运算，但使用合并掩码代替零掩码。

文件`Ch07_02_fcpp.cpp`中的最后一个函数`MaskOpI64c_Iavx512()`演示了如何使用合并掩码实现 SIMD 三元运算符。该函数首先调用`_mm512_load_si512()`将参数值`a`加载到`a_vals`中。随后两次调用`_mm512_set1_epi64()`初始化参数值`x1`和`x2`的打包版本。

接下来的两个 C++ SIMD 内联函数`_mm512_cmpge_epi64_mask()`和`_mm512_mask_add_epi64()`执行以下三元运算：`c_vals[i] = (a_vals[i] >= x1) ? a_vals[i] + x2 : a_vals[i]`。更具体地说，函数`_mm512_cmpge_epi64_mask()`将`a_vals`中的每个元素与`x1`进行比较，如果比较结果为真，则将`mask_ge`中的相应位位置设置为 1；否则，该位设置为 0。随后对`_mm512_mask_add_epi64()`的调用使用`mask_ge`来完成三元运算。此函数仅对`mask_ge`中相应位位置设置为 1 的那些元素执行加法；否则，将`a_vals`中的相应元素复制到`c_vals`。以下是源代码示例 Ch07_02 的结果：

```
Results for MaskOpI64a - mask = 0x7b

i      a      b      add      sub      mul      sll      sra

0     64      4       68       60      256     1024        4

1   1024      5     1029     1019     5120    32768       32

2  -2048      2        0        0        0        0        0

3   8192      5     8197     8187    40960   262144      256

4   -256      8     -248     -264    -2048   -65536       -1

5   4096      7     4103     4089    28672   524288       32

6     16      3       19       13       48      128        2

7    512      6        0        0        0        0        0

Results for MaskOpI64b - mask = 0xb6

i      a     b1     b2      add      sub      mul      sll      sra

0 111111     64      4   111111   111111   111111   111111   111111

1 222222   1024      5     1029     1019     5120    32768       32

2 333333  -2048      2    -2046    -2050    -4096    -8192     -512

3 444444   8192      5   444444   444444   444444   444444   444444

4 555555   -256      8     -248     -264    -2048   -65536       -1

5 666666   4096      7     4103     4089    28672   524288       32

6 777777     16      3   777777   777777   777777   777777   777777

7 888888    512      6      518      506     3072    32768        8

Results for MaskOpI64c -  x1 = 0, x2 = 42

i        a        c

0     -100     -100

1      200      242

2      300      342

3     -400     -400

4     -500     -500

5      600      642

6      700      742

7     -800     -800
```

## 图像处理

在第 2 章和第 4 章中，你学习了如何使用 AVX、AVX2 和 C++ SIMD 内联函数编写一些简单的图像处理方法。在本节中，你将学习如何使用 AVX-512 执行类似的操作。第一个示例演示了 RGB 到灰度图像的转换。第二个示例使用 AVX-512 C++ SIMD 函数实现了一个通用的阈值函数，这些函数在 AVX 或 AVX2 中没有对应的版本。本节的最后一个示例解释了如何计算灰度图像的均值和标准差。

### RGB 转灰度

清单 7-3 展示了示例 Ch07_03 的源代码。该示例是源代码示例 Ch04_05 的 AVX-512 实现，用于将 RGB 图像转换为灰度图像。在查看源代码之前，您可能需要回顾一下为源代码示例 Ch04_05 定义的 RGB 转灰度转换公式。

```cpp
//------------------------------------------------

//               Ch07_03_fcpp.cpp

//------------------------------------------------

#include 

#include 

#include 

#include "Ch07_03.h"

#include "ImageMisc.h"

void ConvertRgbToGs_Cpp(uint8_t* pb_gs, const RGB32* pb_rgb, size_t num_pixels, const float coef[4])

{

if (!CheckArgs(pb_gs, pb_rgb, num_pixels, coef))

throw std::runtime_error("ConvertRgbToGs_Cpp() - CheckArgs failed");

for (size_t i = 0; i < num_pixels; i++)

{

float r = (float)pb_rgb[i].r;

float g = (float)pb_rgb[i].g;

float b = (float)pb_rgb[i].b;

float gs_temp = coef[0] * r + coef[1] * g + coef[2] * b + coef[3];

if (gs_temp < 0.0f)

gs_temp = 0.0f;

else if (gs_temp > 255.0f)

gs_temp = 255.0f;

pb_gs[i] = (uint8_t)gs_temp;

}

}

void ConvertRgbToGs_Iavx512(uint8_t* pb_gs, const RGB32* pb_rgb, size_t num_pixels, const float coef[4])

{

if (!CheckArgs(pb_gs, pb_rgb, num_pixels, coef))

throw std::runtime_error("ConvertRgbToGs_Iavx512() - CheckArgs failed");

__m512 packed_0p5_f32 = _mm512_set1_ps(0.5f);

__m512 packed_255p0_f32 = _mm512_set1_ps(255.0f);

__m512i u32_byte0_mask = _mm512_set1_epi32(0x000000ff);

__m512 packed_coef_r = _mm512_set1_ps(coef[0]);

__m512 packed_coef_g = _mm512_set1_ps(coef[1]);

__m512 packed_coef_b = _mm512_set1_ps(coef[2]);

const size_t num_simd_elements = 16;
```

清单 7-3

示例 Ch07_03

```
for (size_t i = 0; i < num_pixels; i += num_simd_elements)

{

// Load next block of sixteen RGB32 pixels

__m512i pixel_vals = _mm512_load_si512((__m512i*)&pb_rgb[i]);

// De-interleave color components and size promote to U32

__m512i pixel_vals_r = pixel_vals;

__m512i pixel_vals_g = _mm512_srli_epi32(pixel_vals, 8);

__m512i pixel_vals_b = _mm512_srli_epi32(pixel_vals, 16);

__m512i pixel_vals_r_u32 = _mm512_and_si512(pixel_vals_r, u32_byte0_mask);

__m512i pixel_vals_g_u32 = _mm512_and_si512(pixel_vals_g, u32_byte0_mask);

__m512i pixel_vals_b_u32 = _mm512_and_si512(pixel_vals_b, u32_byte0_mask);

// Convert color components from U32 to F32

__m512 pixel_vals_r_f32 = _mm512_cvtepi32_ps(pixel_vals_r_u32);

__m512 pixel_vals_g_f32 = _mm512_cvtepi32_ps(pixel_vals_g_u32);

__m512 pixel_vals_b_f32 = _mm512_cvtepi32_ps(pixel_vals_b_u32);

// Multiply color components by conversion coefficients

pixel_vals_r_f32 = _mm512_mul_ps(pixel_vals_r_f32, packed_coef_r);

pixel_vals_g_f32 = _mm512_mul_ps(pixel_vals_g_f32, packed_coef_g);

pixel_vals_b_f32 = _mm512_mul_ps(pixel_vals_b_f32, packed_coef_b);

// Sum color components

__m512 temp1_f32 = _mm512_add_ps(pixel_vals_r_f32, pixel_vals_g_f32);

__m512 pixel_vals_gs_f32 = _mm512_add_ps(pixel_vals_b_f32, temp1_f32);

// Round and clip grayscale pixel values

pixel_vals_gs_f32 = _mm512_add_ps(pixel_vals_gs_f32, packed_0p5_f32);

pixel_vals_gs_f32 = _mm512_min_ps(pixel_vals_gs_f32, packed_255p0_f32);

// Convert from F32 to U8

__m512i pixel_vals_gs_u32 = _mm512_cvtps_epi32(pixel_vals_gs_f32);

__m128i pixel_vals_gs_u8 = _mm512_cvtusepi32_epi8(pixel_vals_gs_u32);

// Save sixteen gray scale pixels

_mm_store_si128((__m128i*)&pb_gs[i], pixel_vals_gs_u8);

}

}
```

清单 7-3 仅展示了文件 `Ch07_03_fcpp.cpp` 的源代码，因为该示例的其他文件（`Ch07_03.h`、`Ch07_03_misc.cpp` 和 `Ch07_03.cpp`）与示例 Ch04_05 中使用的文件基本相同。`Ch07_03_fcpp.cpp` 中的第一个函数 `ConvertRgbToGs_Cpp()` 使用标准 C++ 语句将 RGB 图像转换为灰度图像。该函数与源代码示例 Ch04_05 中使用的函数相同，此处再次包含用于基准测试。函数 `ConvertRgbToGs_Iavx512()` 是您在第 4 章中看到的函数 `ConvertRgbToGs_Iavx2()` 的 AVX-512 对应版本。这两个函数最显著的区别在于，前者使用了 C++ SIMD 内联函数的 AVX-512 变体。另请注意，`num_simd_elements` 被初始化为 16 而不是 8，以考虑 SIMD 操作数大小的差异（512 位 vs. 256 位）。

`ConvertRgbToGs_Iavx512()` 中的最后一个改动是将浮点灰度值转换为无符号 8 位整数的代码。这段代码位于 for 循环的末尾附近。函数 `ConvertRgbToGs_Iavx512()` 使用 C++ SIMD 内联函数 `_mm512_cvtps_epi32()` 将计算出的灰度值从单精度浮点数转换为 32 位整数。随后调用 `_mm512_cvtusepi32_epi8()`，使用无符号饱和将这些 32 位整数值转换为无符号 8 位整数。请注意，函数 `_mm512_cvtusepi32_epi8()` 返回一个 `__m128i` 类型的 C++ SIMD 数据类型。最后的 for 循环函数调用 `_mm_store_si128()` 将 16 个灰度像素保存到目标像素缓冲区。

以下是源代码示例 Ch07_03 的结果：

```
Results for ConvertRgbToGs

Converting RGB image ../../Data/ImageC.png

im_h = 960 pixels

im_w = 640 pixels

Saving grayscale image #0 - Ch07_03_GsImage0.png

Saving grayscale image #1 - Ch07_03_GsImage1.png

Grayscale pixel buffer compare OK

Running benchmark function ConvertRgbToGs_bm - please wait

Benchmark times save to file Ch07_03_ConvertRgbToGs_bm_LITHIUM.csv
```

源代码示例 Ch07_03 表明，只要在算法上稍加前瞻，将 AVX 或 AVX2 函数转换为利用 AVX-512 额外计算资源的函数通常是一项直接的任务。表 7-2 显示了源代码示例 Ch07_03 的一些基准测试时间测量结果。在此示例中，与第 4 章的 AVX2 函数 `ConvertRgbToGs_Iavx2()` 相比（参见表 4-2），使用 AVX-512 带来了适度的性能提升。由于 Intel Core i7-8700K 处理器不支持 AVX-512，因此没有其基准测试时间测量结果。

表 7-2 使用 `ImageC.png` 的像素裁剪算法执行时间（微秒）

| CPU | `ConvertRgbToGs_Cpp()` | `ConvertRgbToGs_Iavx2()` | `ConvertRgbToGs_Iavx512()` |
| --- | --- | --- | --- |
| Intel Core i5-11600K | 770 | 132 | 112 |

### 图像阈值化

源代码示例 Ch04_06 解释了如何使用 AVX2 C++ SIMD 内联函数执行图像阈值化。在该示例中，阈值化函数生成一个掩码图像，以指示原始灰度图像中哪些像素大于预定的阈值。接下来的源代码示例名为 Ch07_04，使用 AVX-512 C++ SIMD 内联函数实现了一个通用的图像阈值化函数。清单 7-4 展示了示例 Ch07_04 的源代码。

```
//------------------------------------------------
//               Ch07_04.h
//------------------------------------------------

#pragma once

#include <cstdint>
#include <cstddef>

// 比较运算符
enum class CmpOp { EQ, NE, LT, LE, GT, GE };

// Ch07_04_fcpp.cpp
extern void ComparePixels_Cpp(uint8_t* pb_des, const uint8_t* pb_src,
    size_t num_pixels, CmpOp cmp_op, uint8_t cmp_val);
```

# 像素比较功能实现文档

## 文件概述

本文档包含像素比较功能的C++实现代码，包括基于AVX-512指令集的优化版本和C++参考实现。

## 函数声明

```cpp
extern void ComparePixels_Iavx512(uint8_t* pb_des, const uint8_t* pb_src, size_t num_pixels, CmpOp cmp_op, uint8_t cmp_val);
extern bool CheckArgs(const uint8_t* pb_des, const uint8_t* pb_src, size_t num_pixels);
extern void DisplayResults(const uint8_t* pb_des1, const uint8_t* pb_des2, size_t num_pixels, CmpOp cmp_op, uint8_t cmp_val, size_t test_id);
extern void InitArray(uint8_t* x, size_t n, unsigned int seed);
```

## Ch07_04_misc.cpp

### 常量定义

```cpp
const size_t c_Alignment = 64;
const size_t c_NumPixelsMax = 16 * 1024 * 1024;
```

### 头文件包含

```cpp
#include <iostream>
#include <cstring>
#include <string>
#include <cassert>
#include <stdexcept>
#include "Ch07_04.h"
#include "MT.h"
#include "AlignedMem.h"
```

### 函数实现

```cpp
bool CheckArgs(const uint8_t* pb_des, const uint8_t* pb_src, size_t num_pixels)
{
    if ((num_pixels == 0) || (num_pixels > c_NumPixelsMax))
        return false;

    if ((num_pixels & 0x3f) != 0)
        return false;

    if (!AlignedMem::IsAligned(pb_src, c_Alignment))
        return false;

    if (!AlignedMem::IsAligned(pb_des, c_Alignment))
        return false;

    return true;
}

void InitArray(uint8_t* x, size_t n, unsigned int rng_seed)
{
    MT::FillArray(x, n, 0, 255, rng_seed);
}

void DisplayResults(const uint8_t* pb_des1, const uint8_t* pb_des2,
                    size_t num_pixels, CmpOp cmp_op, uint8_t cmp_val, size_t test_id)
{
    size_t num_non_zero = 0;
    bool are_same = memcmp(pb_des1, pb_des2, num_pixels * sizeof(uint8_t)) == 0;
    const std::string cmp_op_strings[] {"EQ", "NE", "LT", "LE", "GT", "GE"};

    if (are_same)
    {
        // 循环统计非零像素
        for (size_t i = 0; i < num_pixels; i++)
        {
            if (pb_des1[i] != 0)
                num_non_zero++;
        }

        std::cout << "Test " << test_id << " - Results are the same, ";
        std::cout << "num_non_zero = " << num_non_zero << "\n";
    }
    else
    {
        std::cout << "Test " << test_id << " - Results are different\n";
    }
}
```

## Ch07_04_main.cpp

### 头文件包含

```cpp
#include <iostream>
#include <exception>
#include <new>
#include "Ch07_04.h"
#include "AlignedMem.h"
```

### 主函数

```cpp
static void ComparePixels(void);

int main()
{
    try
    {
        ComparePixels();
    }
    catch (std::exception& ex)
    {
        std::cout << "Caught std::exception - " << ex.what() << "\n";
        return 1;
    }
    catch (...)
    {
        std::cout << "Caught unknown exception\n";
        return 2;
    }

    return 0;
}
```

### ComparePixels函数实现

```cpp
#include "AlignedArray.h"

static void ComparePixels(void)
{
    const size_t num_pixels = 1024 * 1024;

    AlignedArray src_aa(num_pixels, c_Alignment);
    AlignedArray des1_aa(num_pixels, c_Alignment);
    AlignedArray des2_aa(num_pixels, c_Alignment);

    uint8_t* pb_src = src_aa.Data();
    uint8_t* pb_des1 = des1_aa.Data();
    uint8_t* pb_des2 = des2_aa.Data();

    const uint8_t cmp_vals[] {197, 222, 43, 43, 129, 222};
    const CmpOp cmp_ops[] {CmpOp::EQ, CmpOp::NE, CmpOp::LT,
                           CmpOp::LE, CmpOp::GT, CmpOp::GE};
    const size_t num_cmp_vals = sizeof(cmp_vals) / sizeof(uint8_t);
    const size_t num_cmp_ops = sizeof(cmp_ops) / sizeof(CmpOp);

    assert(num_cmp_vals == num_cmp_ops);

    InitArray(pb_src, num_pixels, 511);

    for (size_t i = 0; i < num_cmp_vals; i++)
    {
        CmpOp cmp_op = cmp_ops[i];
        uint8_t cmp_val = cmp_vals[i];

        ComparePixels_Cpp(pb_des1, pb_src, num_pixels, cmp_op, cmp_val);
        ComparePixels_Iavx512(pb_des2, pb_src, num_pixels, cmp_op, cmp_val);

        DisplayResults(pb_des1, pb_des2, num_pixels, cmp_op, cmp_val, i);
    }
}
```

## Ch07_04_Cpp.cpp

### 头文件包含

```cpp
#include <cstddef>
#include <cstdint>
#include <stdexcept>
#include "Ch07_04.h"
```

### ComparePixels_Cpp函数实现

```cpp
void ComparePixels_Cpp(uint8_t* pb_des, const uint8_t* pb_src,
                       size_t num_pixels, CmpOp cmp_op, uint8_t cmp_val)
{
    if (!CheckArgs(pb_des, pb_src, num_pixels))
        throw std::runtime_error("ComparePixels_Cpp() - CheckArgs failed");

    const uint8_t cmp_false = 0x00;
    const uint8_t cmp_true = 0xff;

    switch (cmp_op)
    {
        case CmpOp::EQ:
            for (size_t i = 0; i < num_pixels; i++)
                pb_des[i] = (pb_src[i] == cmp_val) ? cmp_true : cmp_false;
            break;

        case CmpOp::NE:
            for (size_t i = 0; i < num_pixels; i++)
                pb_des[i] = (pb_src[i] != cmp_val) ? cmp_true : cmp_false;
            break;

        case CmpOp::LT:
            for (size_t i = 0; i < num_pixels; i++)
                pb_des[i] = (pb_src[i] < cmp_val) ? cmp_true : cmp_false;
            break;

        case CmpOp::LE:
            for (size_t i = 0; i < num_pixels; i++)
                pb_des[i] = (pb_src[i] <= cmp_val) ? cmp_true : cmp_false;
            break;

        case CmpOp::GT:
            for (size_t i = 0; i < num_pixels; i++)
                pb_des[i] = (pb_src[i] > cmp_val) ? cmp_true : cmp_false;
            break;

        case CmpOp::GE:
            for (size_t i = 0; i < num_pixels; i++)
                pb_des[i] = (pb_src[i] >= cmp_val) ? cmp_true : cmp_false;
            break;

        default:
            throw std::runtime_error("ComparePixels_Cpp() - invalid cmp_op");
    }
}
```

## Ch07_04_Iavx512.cpp

### ComparePixels_Iavx512函数实现

```cpp
void ComparePixels_Iavx512(uint8_t* pb_des, const uint8_t* pb_src, size_t num_pixels, CmpOp cmp_op, uint8_t cmp_val)
{
    if (!CheckArgs(pb_des, pb_src, num_pixels))
        throw std::runtime_error("ComparePixels_Iavx512() - CheckArgs failed");

    __m512i packed_255 = _mm512_set1_epi8((uint8_t)0xff);
    __m512i packed_cmp_val = _mm512_set1_epi8(cmp_val);
    __mmask64 cmp_mask;
    __m512i pixel_vals, mask_vals;

    const size_t num_simd_elements = 64;

    switch (cmp_op)
    {
        case CmpOp::EQ:
            for (size_t i = 0; i < num_pixels; i += num_simd_elements)
            {
                pixel_vals = _mm512_load_si512(&pb_src[i]);
                cmp_mask = _mm512_cmpeq_epu8_mask(pixel_vals, packed_cmp_val);
                mask_vals = _mm512_maskz_mov_epi8(cmp_mask, packed_255);
                _mm512_store_si512(&pb_des[i], mask_vals);
            }
            break;

        case CmpOp::NE:
            for (size_t i = 0; i < num_pixels; i += num_simd_elements)
            {
                pixel_vals = _mm512_load_si512(&pb_src[i]);
                cmp_mask = _mm512_cmpneq_epu8_mask(pixel_vals, packed_cmp_val);
                mask_vals = _mm512_maskz_mov_epi8(cmp_mask, packed_255);
                _mm512_store_si512(&pb_des[i], mask_vals);
            }
            break;

        case CmpOp::LT:
            for (size_t i = 0; i < num_pixels; i += num_simd_elements)
            {
                pixel_vals = _mm512_load_si512(&pb_src[i]);
                cmp_mask = _mm512_cmplt_epu8_mask(pixel_vals, packed_cmp_val);
                mask_vals = _mm512_maskz_mov_epi8(cmp_mask, packed_255);
                _mm512_store_si512(&pb_des[i], mask_vals);
            }
            break;

        case CmpOp::LE:
            for (size_t i = 0; i < num_pixels; i += num_simd_elements)
            {
                pixel_vals = _mm512_load_si512(&pb_src[i]);
                cmp_mask = _mm512_cmple_epu8_mask(pixel_vals, packed_cmp_val);
                mask_vals = _mm512_maskz_mov_epi8(cmp_mask, packed_255);
                _mm512_store_si512(&pb_des[i], mask_vals);
            }
            break;

        case CmpOp::GT:
            for (size_t i = 0; i < num_pixels; i += num_simd_elements)
            {
                pixel_vals = _mm512_load_si512(&pb_src[i]);
                cmp_mask = _mm512_cmpgt_epu8_mask(pixel_vals, packed_cmp_val);
                mask_vals = _mm512_maskz_mov_epi8(cmp_mask, packed_255);
                _mm512_store_si512(&pb_des[i], mask_vals);
            }
            break;

        case CmpOp::GE:
            for (size_t i = 0; i < num_pixels; i += num_simd_elements)
            {
                pixel_vals = _mm512_load_si512(&pb_src[i]);
                cmp_mask = _mm512_cmpge_epu8_mask(pixel_vals, packed_cmp_val);
                mask_vals = _mm512_maskz_mov_epi8(cmp_mask, packed_255);
                _mm512_store_si512(&pb_des[i], mask_vals);
            }
            break;

        default:
            throw std::runtime_error("ComparePixels_Iavx512() - invalid cmp_op");
    }
}
```

在清单 7-4 中，头文件 `Ch07_04.h` 以声明一个名为 `CmpOp` 的 `enum` 开始。与你之前在第 4 章看到的示例不同，本例中的阈值函数支持一整套比较运算符。清单 7-4 中的下一个文件是 `Ch07_04_misc.cpp`，它包含了本例的杂项函数。位于文件 `Ch07_04.cpp` 中的 `ComparePixels()` 函数，使用 C++ 模板类 `AlignedArray` 来实例化模拟像素缓冲区，这些缓冲区已针对 AVX-512 进行了适当对齐。该函数还执行图像阈值函数并显示结果。

文件 `Ch07_04` 中的第一个函数 `ComparePixels_Cpp()`，使用标准 C++ 语句实现了通用阈值算法。请注意，在 `switch` 语句内部，每个阈值比较运算符都使用一个简单的 `for` 循环和三元表达式进行编码。

函数 `ComparePixels_Cpp()` 的 SIMD 对应版本名为 `ComparePixels_Iavx512()`。该函数也采用 `switch` 结构和简单的 `for` 循环来执行图像阈值处理。每个 `case` 语句代码块中的 `for` 循环都以调用 `_mm512_load_si512()` 开始，该函数从源图像缓冲区 `pb_src` 加载 64 个灰度像素到 `pixel_vals` 中。每个 `for` 循环中的下一个 C++ SIMD 内联函数调用根据具体的比较运算符而有所不同。

例如，在 `CmpOp::EQ` 代码块中，函数 `ComparePixels_Iavx512()` 使用 C++ SIMD 内联函数 `_mm512_cmpeq_epu8_mask()` 来比较 `pixel_vals` 和 `packed_cmp_vals` 中的灰度像素是否相等。此函数返回一个名为 `cmp_mask` 的 64 位宽整数掩码（类型为 `__mmask64`），表示每个像素元素比较的结果（1 = 真，0 = 假）。然后，变量 `cmp_mask` 被函数 `_mm512_maskz_mov_epi8()` 用于生成一个双色（`0x00` 或 `0xff`）像素掩码。`for` 循环中最后一个 C++ SIMD 内联函数调用 `_mm512_store_si512()` 将计算出的像素掩码保存到目标图像缓冲区 `pb_des` 中。其他 `case` 语句代码块与 `CmpOp::EQ` 代码块相同，只是执行实际比较的函数不同。以下是源代码示例 `Ch07_04` 的结果：

```
Results for ComparePixels

Test #1
num_pixels: 4194304
cmp_op:     EQ
cmp_val:    197
Pixel masks are identical
Number of non-zero mask pixels = 16424

Test #2
num_pixels: 4194304
cmp_op:     NE
cmp_val:    222
Pixel masks are identical
Number of non-zero mask pixels = 4177927

Test #3
num_pixels: 4194304
cmp_op:     LT
cmp_val:    43
Pixel masks are identical
Number of non-zero mask pixels = 703652

Test #4
num_pixels: 4194304
cmp_op:     LE
cmp_val:    43
Pixel masks are identical
Number of non-zero mask pixels = 719787

Test #5
num_pixels: 4194304
cmp_op:     GT
cmp_val:    129
Pixel masks are identical
Number of non-zero mask pixels = 2065724

Test #6
num_pixels: 4194304
cmp_op:     GE
cmp_val:    222
Pixel masks are identical
Number of non-zero mask pixels = 556908
```

### 图像统计

本章的最后一个源代码示例 `Ch07_05` 说明了如何计算灰度图像的均值和标准差。灰度图像中像素的均值和标准差可以使用以下公式计算：

![$$ \overline{x}=\frac{1}{n}\sum \limits_i{x}_i $$](img/519226_1_En_7_Chapter_TeX_Equa.png)

![$$ s=\sqrt{\frac{n\sum \limits_i{x}_i²-{\left(\sum \limits_i{x}_i\right)}²}{n\left(n-1\right)}} $$](img/519226_1_En_7_Chapter_TeX_Equb.png)

在这个公式中，符号 `x[i]` 代表一个图像像素，`n` 表示像素总数。如果你仔细研究这些公式，你会注意到需要计算两个求和量：所有像素的总和以及像素值的平方和。一旦计算出这些总和，就可以使用标量浮点运算来计算均值和标准差。需要注意的是，此处定义的标准差公式适用于此源代码示例，因为使用了整数运算来计算所需的求和。然而，同样的公式通常不适用于其他标准差计算，尤其是那些涉及浮点值的计算（如果分子中的求和值大致相等，则可能会发生精度损失）。在你自己的程序中使用此公式之前，你可能需要查阅附录 B 中列出的统计方差参考资料之一。

为了使示例 `Ch07_05` 中的源代码更有趣一些，计算均值和标准差的函数仅使用位于两个阈值限制之间的像素值。清单 7-5 显示了示例 `Ch07_05` 的源代码。

```cpp
_mm512_store_si512(&pb_des[i], mask_vals);
}
break;

case CmpOp::LT:
for (size_t i = 0; i < num_pixels; i += num_simd_elements) {
    pixel_vals = _mm512_load_si512(&pb_src[i]);
    cmp_mask = _mm512_cmplt_epu8_mask(pixel_vals, packed_cmp_val);
    mask_vals = _mm512_maskz_mov_epi8(cmp_mask, packed_255);
    _mm512_store_si512(&pb_des[i], mask_vals);
}
break;

case CmpOp::LE:
for (size_t i = 0; i < num_pixels; i += num_simd_elements) {
    pixel_vals = _mm512_load_si512(&pb_src[i]);
    cmp_mask = _mm512_cmple_epu8_mask(pixel_vals, packed_cmp_val);
    mask_vals = _mm512_maskz_mov_epi8(cmp_mask, packed_255);
    _mm512_store_si512(&pb_des[i], mask_vals);
}
break;

case CmpOp::GT:
for (size_t i = 0; i < num_pixels; i += num_simd_elements) {
    pixel_vals = _mm512_load_si512(&pb_src[i]);
    cmp_mask = _mm512_cmpgt_epu8_mask(pixel_vals, packed_cmp_val);
    mask_vals = _mm512_maskz_mov_epi8(cmp_mask, packed_255);
    _mm512_store_si512(&pb_des[i], mask_vals);
}
break;

case CmpOp::GE:
for (size_t i = 0; i < num_pixels; i += num_simd_elements) {
    pixel_vals = _mm512_load_si512(&pb_src[i]);
    cmp_mask = _mm512_cmpge_epu8_mask(pixel_vals, packed_cmp_val);
    mask_vals = _mm512_maskz_mov_epi8(cmp_mask, packed_255);
    _mm512_store_si512(&pb_des[i], mask_vals);
}
break;

default:
    throw std::runtime_error("ComparePixels_Iavx512() - invalid cmp_op");
}
}
```

# 示例程序 Ch07_05

## 头文件 Ch07_05.h

```cpp
#pragma once

#include <cstdint>
#include <cstddef>

struct ImageStats
{
    uint8_t* m_PixelBuffer;
    uint32_t m_PixelMinVal;
    uint32_t m_PixelMaxVal;
    size_t m_NumPixels;
    size_t m_NumPixelsInRange;
    uint64_t m_PixelSum;
    uint64_t m_PixelSumSquares;
    double m_PixelMean;
    double m_PixelStDev;
};

// Ch07_05.cpp
extern const char* c_ImageFileName;

// Ch07_05_fcpp.cpp
extern void CalcImageStats_Cpp(ImageStats& im_stats);
extern void CalcImageStats_Iavx512(ImageStats& im_stats);

// Ch07_05_misc.cpp
extern bool CheckArgs(const ImageStats& im_stats);

// Ch07_05_bm.cpp
extern void CalcImageStats_bm(void);

// 其他常量
const size_t c_Alignment = 64;
const size_t c_NumPixelsMax = 64 * 1024 * 1024;
const uint32_t c_PixelMinVal = 40;
const uint32_t c_PixelMaxVal = 230;
```

## 辅助函数 Ch07_05_misc.cpp

```cpp
#include "Ch07_05.h"
#include "AlignedMem.h"

bool CheckArgs(const ImageStats& im_stats)
{
    if (im_stats.m_NumPixels == 0)
        return false;
    if (im_stats.m_NumPixels % 64 != 0)
        return false;
    if (im_stats.m_NumPixels > c_NumPixelsMax)
        return false;
    if (!AlignedMem::IsAligned(im_stats.m_PixelBuffer, c_Alignment))
        return false;
    return true;
}
```

## 主程序与C++实现 Ch07_05.cpp

```cpp
#include <iostream>
#include <iomanip>
#include <stdexcept>
#include "Ch07_05.h"
#include "ImageMatrix.h"

const char* c_ImageFileName = "../../Data/ImageB.png";

static void CalcImageStats(void);

int main()
{
    try
    {
        CalcImageStats();
        CalcImageStats_bm();
    }
    catch (std::exception& ex)
    {
        std::cout << "Caught std::exception: " << ex.what() << std::endl;
    }
    return 0;
}

static void CalcImageStats(void)
{
    ImageStats is1{}, is2{};
    ImageMatrix im(c_ImageFileName);
    uint8_t* pb = im.GetPixelBuffer();
    size_t num_pixels = im.GetNumPixels();
    is1.m_PixelBuffer = pb;
    is1.m_NumPixels = num_pixels;
    is1.m_PixelMinVal = c_PixelMinVal;
    is1.m_PixelMaxVal = c_PixelMaxVal;
    is2.m_PixelBuffer = pb;
    is2.m_NumPixels = num_pixels;
    is2.m_PixelMinVal = c_PixelMinVal;
    is2.m_PixelMaxVal = c_PixelMaxVal;

    const char nl = '\n';
    const char* s = " | ";
    const unsigned int w1 = 22;
    const unsigned int w2 = 12;
    std::cout << std::fixed << std::setprecision(4);
    CalcImageStats_Cpp(is1);
    CalcImageStats_Iavx512(is2);
    std::cout << std::left << std::setw(w1) << "CalcImageStats_Cpp" << s;
    std::cout << std::right << std::setw(w2) << is1.m_PixelSum << nl;
    std::cout << std::left << std::setw(w1) << "CalcImageStats_Iavx512" << s;
    std::cout << std::right << std::setw(w2) << is2.m_PixelSum << nl;
    std::cout << nl;
}

// CalcImageStats_Cpp 的C++实现
#include <cinttypes>
#include <cmath>
#include <stdexcept>
#include "Ch07_05.h"

inline void CalcMeanStDev(ImageStats& im_stats)
{
    // 计算均值和标准差
    double temp0 = (double)im_stats.m_NumPixelsInRange * im_stats.m_PixelSumSquares;
    double temp1 = (double)im_stats.m_PixelSum * im_stats.m_PixelSum;
    double var_num = temp0 - temp1;
    double var_den = (double)im_stats.m_NumPixelsInRange * (im_stats.m_NumPixelsInRange - 1);
    double var = var_num / var_den;
    im_stats.m_PixelMean = (double)im_stats.m_PixelSum / im_stats.m_NumPixelsInRange;
    im_stats.m_PixelStDev = sqrt(var);
}

void CalcImageStats_Cpp(ImageStats& im_stats)
{
    if (!CheckArgs(im_stats))
        throw std::runtime_error("CalcImageStats_Cpp() - CheckArgs failed");
    im_stats.m_PixelSum = 0;
    im_stats.m_PixelSumSquares = 0;
    im_stats.m_NumPixelsInRange = 0;
    size_t num_pixels = im_stats.m_NumPixels;
    const uint8_t* pb = im_stats.m_PixelBuffer;
    // 计算中间和
    for (size_t i = 0; i < num_pixels; i++)
    {
        uint32_t pval = pb[i];
        if (pval >= im_stats.m_PixelMinVal && pval <= im_stats.m_PixelMaxVal)
        {
            im_stats.m_PixelSum += pval;
            im_stats.m_PixelSumSquares += (uint64_t)pval * pval;
            im_stats.m_NumPixelsInRange++;
        }
    }
    CalcMeanStDev(im_stats);
}

// CalcImageStats_Iavx512 的C++实现 (包含AVX-512)
#include <immintrin.h>
#include <cinttypes>
#include <cmath>
#include <stdexcept>
#include "Ch07_05.h"

inline uint64_t Sum_u64x8(__m512i x)
{
    return _mm512_reduce_add_epi64(x);
}

inline __m512i Add_u64x8_u32x16(__m512i x_u64x8, __m512i y_u32x16)
{
    // 将 y 中的 32 位整数加到 x 中的 64 位整数上
    __m256i temp0 = _mm512_extracti32x8_epi32(y_u32x16, 0);
    __m256i temp1 = _mm512_extracti32x8_epi32(y_u32x16, 1);
    __m256i temp2 = _mm256_add_epi32(temp0, temp1);
    __m512i temp3 = _mm512_cvtepu32_epi64(temp2);
    __m512i temp4 = _mm512_add_epi64(x_u64x8, temp3);
    return temp4;
}

void CalcImageStats_Iavx512(ImageStats& im_stats)
{
    if (!CheckArgs(im_stats))
        throw std::runtime_error("CalcImageStats_Iavx512() - CheckArgs failed");
    size_t num_pixels = im_stats.m_NumPixels;
    const uint8_t* pb = im_stats.m_PixelBuffer;
    // (此处后续AVX-512计算代码因文本截断未提供，但结构与CalcImageStats_Cpp类似)
}
```

```
清单 7-5
示例 Ch07_05

```c++
__m512i pixel_min_vals = _mm512_set1_epi8((uint8_t)im_stats.m_PixelMinVal);

__m512i pixel_max_vals = _mm512_set1_epi8((uint8_t)im_stats.m_PixelMaxVal);

__m512i pixel_sums_u64x8 = _mm512_setzero_si512();

__m512i pixel_sum_squares_u64x8 = _mm512_setzero_si512();

uint64_t num_pixels_in_range = 0;

const size_t num_simd_elements = 64;

for (size_t i = 0; i < num_pixels; i += num_simd_elements)
{
    // 加载下一个 64 像素块
    __m512i pixel_vals = _mm512_load_si512(&pb[i]);

    // 计算范围内的像素
    __mmask64 mask_ge_min = _mm512_cmpge_epu8_mask(pixel_vals, pixel_min_vals);
    __mmask64 mask_le_max = _mm512_cmple_epu8_mask(pixel_vals, pixel_max_vals);
    __mmask64 mask_in_range = _kand_mask64(mask_ge_min, mask_le_max);
    __m512i pixel_vals_in_range = _mm512_maskz_mov_epi8(mask_in_range, pixel_vals);

    num_pixels_in_range += _mm_popcnt_u64(mask_in_range);

    // 计算当前块的像素和与像素平方和
    __m128i pixel_vals_u8x16;
    __m512i pixel_vals_u32x16;
    __m512i pixel_sums_u32x16 = _mm512_setzero_si512();
    __m512i pixel_sum_squares_u32x16 = _mm512_setzero_si512();

    pixel_vals_u8x16 = _mm512_extracti64x2_epi64(pixel_vals_in_range, 0);
    pixel_vals_u32x16 = _mm512_cvtepu8_epi32(pixel_vals_u8x16);
    pixel_sums_u32x16 = _mm512_add_epi32(pixel_sums_u32x16, pixel_vals_u32x16);
    pixel_vals_u32x16 = _mm512_mullo_epi32(pixel_vals_u32x16, pixel_vals_u32x16);
    pixel_sum_squares_u32x16 = _mm512_add_epi32(pixel_sum_squares_u32x16, pixel_vals_u32x16);

    pixel_vals_u8x16 = _mm512_extracti64x2_epi64(pixel_vals_in_range, 1);
    pixel_vals_u32x16 = _mm512_cvtepu8_epi32(pixel_vals_u8x16);
    pixel_sums_u32x16 = _mm512_add_epi32(pixel_sums_u32x16, pixel_vals_u32x16);
    pixel_vals_u32x16 = _mm512_mullo_epi32(pixel_vals_u32x16, pixel_vals_u32x16);
    pixel_sum_squares_u32x16 = _mm512_add_epi32(pixel_sum_squares_u32x16, pixel_vals_u32x16);

    pixel_vals_u8x16 = _mm512_extracti64x2_epi64(pixel_vals_in_range, 2);
    pixel_vals_u32x16 = _mm512_cvtepu8_epi32(pixel_vals_u8x16);
    pixel_sums_u32x16 = _mm512_add_epi32(pixel_sums_u32x16, pixel_vals_u32x16);
    pixel_vals_u32x16 = _mm512_mullo_epi32(pixel_vals_u32x16, pixel_vals_u32x16);
    pixel_sum_squares_u32x16 = _mm512_add_epi32(pixel_sum_squares_u32x16, pixel_vals_u32x16);

    pixel_vals_u8x16 = _mm512_extracti64x2_epi64(pixel_vals_in_range, 3);
    pixel_vals_u32x16 = _mm512_cvtepu8_epi32(pixel_vals_u8x16);
    pixel_sums_u32x16 = _mm512_add_epi32(pixel_sums_u32x16, pixel_vals_u32x16);
    pixel_vals_u32x16 = _mm512_mullo_epi32(pixel_vals_u32x16, pixel_vals_u32x16);
    pixel_sum_squares_u32x16 = _mm512_add_epi32(pixel_sum_squares_u32x16, pixel_vals_u32x16);

    // 更新 uint64_t 的和与平方和
    pixel_sums_u64x8 = Add_u64x8_u32x16(pixel_sums_u64x8, pixel_sums_u32x16);
    pixel_sum_squares_u64x8 = Add_u64x8_u32x16(pixel_sum_squares_u64x8, pixel_sum_squares_u32x16);
}

// 执行归约操作
im_stats.m_PixelSum = Sum_u64x8(pixel_sums_u64x8);
im_stats.m_PixelSumSquares = Sum_u64x8(pixel_sum_squares_u64x8);
im_stats.m_NumPixelsInRange = num_pixels_in_range;

// 计算均值和标准差
CalcMeanStDev(im_stats);
}
```

清单 7-5 首先声明了一个名为 `ImageStats` 的结构体，该结构体位于头文件 `Ch07_05.h` 中。此结构体包含计算均值和标准差所需的数据。在文件 `Ch07_05.cpp` 中，函数 `CalcImageStats()` 使用 C++ 类 `ImageMatrix` 加载一个测试 PNG 图像文件。该函数还调用了统计计算函数 `CalcImageStats_Cpp()` 和 `CalcImageStats_Iavx512()`。请注意，这两个函数都需要一个 `ImageStats` 类型的参数。

清单 7-5 接下来是文件 `Ch07_05_fcpp.cpp`。该文件以一个名为 `CalcMeanStDev()` 的内联函数定义开始。函数 `CalcMeanStDev()` 使用 `ImageStats` 结构体中的求和值计算最终的均值和标准差。下一个函数 `CalcImageStats_Cpp()` 使用标准 C++ 语句计算所需的求和值。请注意，for 循环中包含一段代码，该代码在更新 `m_PixelSum`、`m_PixelSumSquares` 和 `m_NumPixelsInRange` 之前，会测试每个像素值以确保其在范围内。在计算出所需的求和值之后，`CalcImageStats_Cpp()` 调用 `CalcMeanStDev()` 来计算最终的均值和标准差。

紧随 `CalcImageStats_Cpp()` 之后的是一个名为 `Sum_u64x8()` 的内联函数定义，该函数对 `__m512i` 数据类型的 64 位整数元素进行求和。函数 `Sum_u64x8()` 使用 AVX-512 C++ SIMD 内联函数 `_mm512_reduce_add_epi64()` 对参数值 `x` 的八个 64 位整数元素进行求和。需要注意的是，AVX-512 C++ 内联库包含数十个其他执行归约操作的函数。使用这些函数通常比编写一系列内联函数来执行归约要容易得多，而在缺乏 AVX-512 的系统上通常需要后者。紧接在 `Sum_u64x8()` 之后的是另一个名为 `Add_u64x8_u32x16()` 的内联函数。该函数对参数值 `y_u32x16` 的 32 位整数元素进行求和。然后，它将中间求和结果的大小提升至 64 位，并将其加到参数值 `x_u64x8` 中的 64 位整数值上。请注意，`Add_u64x8_u32x16()` 两次使用 C++ SIMD 内联函数 `_mm512_extracti32x8_epi32()` 从 `y_u32x16` 中提取八个低位和高位 32 位整数。

文件 `Ch07_05_fcpp.cpp` 中的最后一个函数名为 `CalcImageStats_Iavx512()`。该函数使用 C++ SIMD 内联函数来计算像素均值和标准差所需的求和值。在该函数的开头附近，有两次对 `_mm512_set1_epi8()` 的调用，用于创建 `m_PixelMinVal` 和 `m_PixelMaxVal` 的打包版本。然后，函数 `CalcImageStats_Iavx512()` 使用两次对 `_mm512_setzero_si512()` 的调用，将 `pixel_sums_u64x8` 和 `pixel_sum_squares_u64x8` 初始化为零。

`CalcImageStats_Iavx512()` 中 for 循环的每次迭代都以调用 `_mm512_load_si512()` 开始，该函数从像素缓冲区 `pb` 加载一个包含 64 个像素的块。下一个代码块使用 C++ SIMD 内联函数 `_mm512_cmpge_epu8_mask()`、`_mm512_cmple_epu8_mask()`、`_kand_mask64()` 和 `_mm512_maskz_mov_epi8()` 来移除任何小于 `m_PixelMinVal` 或大于 `m_PixelMaxVal` 的像素值。图 7-2 更详细地说明了此函数调用序列的执行过程。请注意，C++ SIMD 内联函数 `_kand_mask64()` 使用指定的 `_mask64` 操作数执行按位逻辑与运算。在移除所有超出范围的像素后，`CalcImageStats_Iavx512()` 使用非 SIMD 的 C++ 内联函数 `_mm_popcnt_u64()` 来统计当前像素块中在范围内像素的数量。此函数统计 `mask_in_range` 中设置为 1 的位数。

![img/519226_1_En_7_Fig2_HTML.png](img/519226_1_En_7_Fig2_HTML.png)

图 7-2

使用 `_mm512_cmpge_epu8_mask()`、`_mm512_cmple_epu8_mask()`、`_kand_mask64()` 和 `_mm512_maskz_mov_epi8()` 移除超出范围的像素

在移除超出范围的像素之后，`CalcImageStats_Iavx512()` 使用 C++ SIMD 内联函数 `_mm512_setzero_si512()` 将 `pixel_sums_u32x16` 和 `pixel_sum_squares_u32x16` 初始化为全零。for 循环中的后续代码使用这些变量来维护中间结果。然后，函数 `CalcImageStats_Iavx512()` 使用 C++ SIMD 内联函数 `_mm512_extracti64x2_epi64()` 从 `pixel_vals_in_range` 中提取低位的 16 个 8 位整数。接着，使用函数 `_mm512_cvtepu8_epi32()` 将这些整数值的大小提升至 32 位。随后对 `_mm512_add_epi32()`、`_mm512_mullo_epi32()` 和 `_mm512_add_epi32()` 的调用，更新了 `pixel_sums_u32x16` 和 `pixel_sum_squares_u32x16` 中维护的中间求和结果。`pixel_vals_in_range` 中剩余的像素值使用类似的 C++ SIMD 内联函数序列进行处理。

for 循环的最后两条语句使用先前定义的内联函数 `Add_u64x8_u32x16` 来更新 `pixel_sums_u64x8` 和 `pixel_sum_squares_u64x8`。for 循环完成后，`CalcImageStats_Iavx512()` 使用内联函数 `Sum_u64x8()` 将 `pixel_sums_u64x8` 和 `pixel_sum_squares_u64x8` 归约为 64 位整数。然后，它调用 `CalcMeanStDev()` 来计算最终的均值和标准差。以下是源代码示例 Ch07_05 的结果：

```
Results for CalcImageStats

image_fn:             ../../Data/ImageB.png

num_pixels:           2457600

c_PixelMinVal:        40

c_PixelMaxVal:        230

m_NumPixelsInRange:   2039471      | 2039471

m_PixelSum:           252932299    | 252932299

m_PixelSumSquares:    37534652095  | 37534652095

m_PixelMean:          124.018581   | 124.018581

m_PixelStDev:         54.986406    | 54.986406

Running benchmark function CalcImageStats_bm - please wait

Benchmark times save to file Ch07_05_CalcImageStats_bm_LITHIUM.csv
```

表 7-3 显示了源代码示例 `Ch07_05` 的一些基准测试时间测量结果。

**表 7-3**

使用 `ImageB.png` 的图像统计执行时间（微秒）

| CPU | `CalcImageStats_Cpp()` | `CalcImageStats_Iavx512()` |
| --- | --- | --- |
| Intel Core i5-11600K | 3201 | 201 |

## 总结

表 7-4 总结了本章介绍的 C++ SIMD 内联函数以及其他常用的尺寸变体。对于表 7-4 中列出的大多数函数，也提供了执行合并（`_mask_`）掩码和零（`_maskz_`）掩码的 AVX-512 C++ SIMD 内联函数，但此处未显示。在进入下一章之前，您应该理解表 7-4 中每个函数所执行的 SIMD 算术计算或数据操作。

**表 7-4**

第 7 章的 C++ SIMD 内联函数总结

| C++ SIMD 函数名 | 描述 |
| --- | --- |
| `_kand_mask8, _mask16, _mask32, _mask64` | 对 `__mmask8`、`__mask16`、`__mmask32` 和 `__mmask64` 执行按位逻辑与运算 |
| `_kor_mask8, _mask16, _mask32, _mask64` | 对 `__mmask8`、`__mask16`、`__mmask32` 和 `__mmask64` 执行按位逻辑或运算 |
| `_kxor_mask8, _mask16, _mask32, _mask64` | 对 `__mmask8`、`__mask16`、`__mmask32` 和 `__mmask64` 执行按位逻辑异或运算 |
| `_mm512_abs_epi8, _epi16, _epi32, _epi64` | 打包整数的绝对值 |
| `_mm512_add_epi8, _epi16, _epi32, _epi64` | 打包整数加法 |
| `_mm512_adds_epi8, _epi16` | 打包有符号整数加法（饱和） |
| `_mm512_adds_epu8, _epu16` | 打包无符号整数加法（饱和） |
| `_mm512_add_pd, _ps` | 打包浮点数加法 |
| `_mm512_and_si512` | 按位逻辑与运算 |
| `_mm512_cmpeq_epi8_mask, _epi16_, _epi32_, _epi64_` | 打包有符号整数比较（等于） |
| `_mm512_cmpge_epi8_mask, _epi16_, _epi32_, _epi64_` | 打包有符号整数比较（大于或等于） |
| `_mm512_cmpgt_epi8_mask, _epi16_, _epi32_, _epi64_` | 打包有符号整数比较（大于） |
| `_mm512_cmple_epi8_mask, _epi16_, _epi32_, _epi64_` | 打包有符号整数比较（小于或等于） |
| `_mm512_cmplt_epi8_mask, _epi16_, _epi32_, _epi64_` | 打包有符号整数比较（小于） |
| `_mm512_cmpneq_epi8_mask, _epi16_, _epi32_, _epi64_` | 打包有符号整数比较（不等于） |
| `_mm512_cmpeq_epu8_mask, _epu16_, _epu32_, _epu64_` | 打包无符号整数比较（等于） |
| `_mm512_cmpge_epu8_mask, _epu16_, _epu32_, _epu64_` | 打包无符号整数比较（大于或等于） |
| `_mm512_cmpgt_epu8_mask, _epu16_, _epu32_, _epu64_` | 打包无符号整数比较（大于） |
| `_mm512_cmple_epu8_mask, _epu16_, _epu32_, _epu64_` | 打包无符号整数比较（小于或等于） |
| `_mm512_cmplt_epu8_mask, _epu16_, _epu32_, _epu64_` | 打包无符号整数比较（小于） |
| `_mm512_cmpneq_epu8_mask, _epu16_, _epu32_, _epu64_` | 打包无符号整数比较（不等于） |
| `_mm512_cvtepi32_pd, _ps` | 将打包有符号整数转换为浮点数 |
| `_mm512_cvtepu32_epi64` | 将打包的无符号 32 位整数转换为 64 位整数 |
| `_mm512_cvtepu8_epi16, _epi32, _epi64` | 将打包的无符号 8 位整数转换为 16 位、32 位或 64 位整数 |
| `_mm512_cvtps_epi32, _epi64` | 将打包浮点数转换为打包有符号整数 |
| `_mm512_cvtps_epu32, _epu64` | 将打包浮点数转换为打包无符号整数 |
| `_mm512_cvtusepi32_epi8, _epi16` | 使用无符号饱和转换打包无符号整数 |
| `_mm512_extracti32x4_epi32, 32x8_epi32` | 提取打包的 32 位整数 |
| `_mm512_extracti64x2_epi64, 64x4_epi64` | 提取打包的 64 位整数 |
| `_mm512_load_si512` | 加载（对齐的）512 位宽打包整数 |
| `_mm512_maskz_mov_epi8, _epi16, _epi32, _epi64` | 打包整数移动（零掩码） |
| `_mm512_mask_mov_epi8, _epi16, _epi32, _epi64` | 打包整数移动（合并掩码） |
| `_mm512_max_epi8, _epi16, _epi32, _epi64` | 打包有符号整数最大值 |
| `_mm512_max_epu8, _epu16, _epu32, _epu64` | 打包无符号整数最大值 |
| `_mm512_min_epi8, _epi16, _epi32, _epi64` | 打包有符号整数最小值 |
| `_mm512_min_epu8, _epu16, _epu32, _epu64` | 打包无符号整数最小值 |
| `_mm512_min_pd, _ps` | 打包浮点数最小值 |
| `_mm512_mul_pd, _ps` | 打包浮点数乘法 |
| `_mm512_mullo_epi16, _epi32, _epi64` | 打包有符号整数乘法（低结果） |
| `_mm512_reduce_add_epi64` | 对 64 位整数元素求和 |
| `_mm512_set1_epi8, _epi16, _epi32, _epi64` | 将整数值广播到所有元素 |
| `_mm512_set1_pd, _ps` | 将浮点数值广播到所有元素 |
| `_mm512_setzero_si512` | 将打包整数设置为零 |
| `_mm512_sllv_epi16, _epi32, _epi64` | 打包整数逻辑左移 |
| `_mm512_srav_epi16, _epi32, _epi64` | 打包整数算术右移 |
| `_mm512_srli_epi16, _epi32, _epi64` | 打包整数逻辑右移 |
| `_mm512_store_si512` | 存储（对齐的）512 位宽打包整数 |
| `_mm512_sub_epi8, _epi16, _epi32, _epi64` | 打包整数减法 |
| `_mm512_subs_epi8, _epi16` | 打包有符号整数减法（饱和） |
| `_mm512_subs_epu8, _epu16` | 打包无符号整数减法（饱和） |
| `_mm_popcnt_u32, _u64` | 计算设置为 1 的位数 |

# 8. AVX-512 C++ 编程：第二部分

在前面的章节中，你学习了多种源代码示例，这些示例演示了使用 AVX 和 AVX2 C++ SIMD 内联函数进行的浮点计算和算法。在本章中，你将研究类似的源代码示例，这些示例重点展示了使用 AVX-512 C++ SIMD 内联函数执行浮点运算。第一部分包含两个源代码示例，演示了使用 512 位宽操作数进行简单浮点算术运算。接下来的两部分重点介绍如何使用 AVX-512 对浮点数组和矩阵执行计算。最后一部分解释了如何使用 AVX-512 执行离散卷积。

## 浮点算术运算

在本节中，你将学习如何使用 AVX-512 C++ SIMD 内联函数执行基本的浮点算术运算。你还将学习如何使用浮点操作数执行合并掩码和零掩码操作。

### 基本算术运算

清单 8-1 包含了示例 `Ch08_01` 的源代码。该示例演示了使用 512 位宽打包浮点操作数进行的基本算术运算。

```cpp
//------------------------------------------------
```

# Ch08_01：打包数学运算示例

## 文件结构与说明

### Ch08_01.h

```cpp
//               Ch08_01.h
//------------------------------------------------
#pragma once
#include "ZmmVal.h"
// Ch08_01_fcpp.cpp
extern void PackedMathF32_Iavx512(ZmmVal c[8], const ZmmVal* a, const ZmmVal* b);
extern void PackedMathF64_Iavx512(ZmmVal c[8], const ZmmVal* a, const ZmmVal* b);
//------------------------------------------------
```

### Ch08_01.cpp

```cpp
//               Ch08_01.cpp
//------------------------------------------------
#include <iostream>
#define _USE_MATH_DEFINES
#include <cmath>
#include <cstring>
#include "Ch08_01.h"

static void PackedMathF32(void);
static void PackedMathF64(void);

int main()
{
    PackedMathF32();
    PackedMathF64();
}

static void PackedMathF32(void)
{
    ZmmVal a, b, c[8];
    const char nl = '\n';

    a.m_F32[0] = 36.0f;                 b.m_F32[0] = -0.1111111f;
    a.m_F32[1] = 0.03125f;              b.m_F32[1] = 64.0f;
    a.m_F32[2] = 2.0f;                  b.m_F32[2] = -0.0625f;
    a.m_F32[3] = 42.0f;                 b.m_F32[3] = 8.666667f;
    a.m_F32[4] = 7.0f;                  b.m_F32[4] = -18.125f;
    a.m_F32[5] = 20.5f;                 b.m_F32[5] = 56.0f;
    a.m_F32[6] = 36.125f;               b.m_F32[6] = 24.0f;
    a.m_F32[7] = 0.5f;                  b.m_F32[7] = -158.6f;
    a.m_F32[8] = 136.0f;                b.m_F32[8] = -9.1111111f;
    a.m_F32[9] = 2.03125f;              b.m_F32[9] = 864.0f;
    a.m_F32[10] = 32.0f;                b.m_F32[10] = -70.0625f;
    a.m_F32[11] = 442.0f;               b.m_F32[11] = 98.666667f;
    a.m_F32[12] = 57.0f;                b.m_F32[12] = -518.125f;
    a.m_F32[13] = 620.5f;               b.m_F32[13] = 456.0f;
    a.m_F32[14] = 736.125f;             b.m_F32[14] = 324.0f;
    a.m_F32[15] = 80.5f;                b.m_F32[15] = -298.6f;

    PackedMathF32_Iavx512(c, &a, &b);

    std::cout << "Ch08_01_fcpp.cpp (AVX512): PackedMathF32 results" << nl;
    // [输出代码省略，保持原样]
}
```

### Ch08_01_fcpp.cpp

```cpp
// Ch08_01_fcpp.cpp
#include <immintrin.h>
#include "Ch08_01.h"

void PackedMathF32_Iavx512(ZmmVal c[8], const ZmmVal* a, const ZmmVal* b)
{
    __m512 a_vals = _mm512_load_ps(a);
    __m512 b_vals = _mm512_load_ps(b);

    __m512 c_vals0 = _mm512_add_ps(a_vals, b_vals);
    __m512 c_vals1 = _mm512_sub_ps(a_vals, b_vals);
    __m512 c_vals2 = _mm512_mul_ps(a_vals, b_vals);
    __m512 c_vals3 = _mm512_div_ps(a_vals, b_vals);
    __m512 c_vals4 = _mm512_min_ps(a_vals, b_vals);
    __m512 c_vals5 = _mm512_max_ps(a_vals, b_vals);
    __m512 c_vals6 = _mm512_sqrt_ps(a_vals);
    __m512 c_vals7 = _mm512_abs_ps(b_vals);

    _mm512_store_ps(&c[0], c_vals0);
    _mm512_store_ps(&c[1], c_vals1);
    _mm512_store_ps(&c[2], c_vals2);
    _mm512_store_ps(&c[3], c_vals3);
    _mm512_store_ps(&c[4], c_vals4);
    _mm512_store_ps(&c[5], c_vals5);
    _mm512_store_ps(&c[6], c_vals6);
    _mm512_store_ps(&c[7], c_vals7);
}

void PackedMathF64_Iavx512(ZmmVal c[8], const ZmmVal* a, const ZmmVal* b)
{
    __m512d a_vals = _mm512_load_pd(a);
    __m512d b_vals = _mm512_load_pd(b);

    __m512d c_vals0 = _mm512_add_pd(a_vals, b_vals);
    __m512d c_vals1 = _mm512_sub_pd(a_vals, b_vals);
    __m512d c_vals2 = _mm512_mul_pd(a_vals, b_vals);
    __m512d c_vals3 = _mm512_div_pd(a_vals, b_vals);
    __m512d c_vals4 = _mm512_min_pd(a_vals, b_vals);
    __m512d c_vals5 = _mm512_max_pd(a_vals, b_vals);
    __m512d c_vals6 = _mm512_sqrt_pd(a_vals);
    __m512d c_vals7 = _mm512_abs_pd(b_vals);

    _mm512_store_pd(&c[0], c_vals0);
    _mm512_store_pd(&c[1], c_vals1);
    _mm512_store_pd(&c[2], c_vals2);
    _mm512_store_pd(&c[3], c_vals3);
    _mm512_store_pd(&c[4], c_vals4);
    _mm512_store_pd(&c[5], c_vals5);
    _mm512_store_pd(&c[6], c_vals6);
    _mm512_store_pd(&c[7], c_vals7);
}
```

清单 8-1 示例 `Ch08_01`

## 示例 Ch08_01 的说明

在清单 8-1 的顶部是示例 Ch08_01 的函数声明。请注意，这些声明使用了你在第 7 章中了解到的 `ZmmVal` 结构。文件 `Ch08_01.cpp` 包含两个函数，分别名为 `PackedMathF32()` 和 `PackedMathF64()`。这些函数为 SIMD 计算函数 `PackedMathF32_Iavx512()` 和 `PackedMathF64_Iavx512()` 执行测试用例初始化，并将结果输出到 `std::cout`。

文件 `Ch08_01_fcpp.cpp` 以函数 `PackedMathF32_Iavx512()` 的定义开始。该函数使用 C++ SIMD 内联函数 `_mm512_load_ps()` 来初始化 `a_vals` 和 `b_vals`。接下来的代码块包含了一系列 C++ SIMD 内联函数调用，这些调用使用打包的单精度浮点操作数执行各种 AVX-512 算术运算。随后是一系列 `_mm512_store_ps()` 调用，用于保存计算结果。请注意，`_mm512_load_ps()` 和 `_mm512_store_ps()` 都要求其内存操作数按 64 字节边界对齐。

函数 `PackedMathF64_Iavx512()` 是 `PackedMathF32_Iavx512()` 的双精度浮点对应版本。请注意，该函数使用了相同 C++ SIMD 内联函数的双精度（`_pd`）变体。以下是源代码示例 Ch08_01 的结果：

```
PackedMathF32 的结果

第 #0 组

a:        36.000000        0.031250   |        2.000000       42.000000

b:        -0.111111       64.000000   |       -0.062500        8.666667

addps:    35.888889       64.031250   |        1.937500       50.666668

subps:    36.111111      -63.968750   |        2.062500       33.333332

mulps:    -4.000000        2.000000   |       -0.125000      364.000000

divps:  -324.000031        0.000488   |      -32.000000        4.846154

minps:    -0.111111        0.031250   |       -0.062500        8.666667

maxps:    36.000000       64.000000   |        2.000000       42.000000

sqrtps:   6.000000         0.176777   |        1.414214        6.480741

absps:    0.111111        64.000000   |        0.062500        8.666667

第 #1 组

a:           7.000000       20.500000   |       36.125000        0.500000

b:         -18.125000       56.000000   |       24.000000     -158.600006

addps:     -11.125000       76.500000   |       60.125000     -158.100006

subps:      25.125000      -35.500000   |       12.125000      159.100006

mulps:    -126.875000     1148.000000   |      867.000000      -79.300003

divps:      -0.386207        0.366071   |        1.505208       -0.003153

minps:     -18.125000       20.500000   |       24.000000     -158.600006

maxps:       7.000000       56.000000   |       36.125000        0.500000

sqrtps:      2.645751        4.527693   |        6.010407        0.707107

absps:      18.125000       56.000000   |       24.000000      158.600006

第 #2 组

a:         136.000000        2.031250   |       32.000000      442.000000

b:          -9.111111      864.000000   |      -70.062500       98.666664

addps:     126.888885      866.031250   |      -38.062500      540.666687

subps:     145.111115     -861.968750   |      102.062500      343.333344

mulps:   -1239.111084     1755.000000   |    -2242.000000    43610.664062

divps:     -14.926830        0.002351   |       -0.456735        4.479730

minps:      -9.111111        2.031250   |      -70.062500       98.666664

maxps:     136.000000      864.000000   |       32.000000      442.000000

sqrtps:     11.661903        1.425219   |        5.656854       21.023796

absps:       9.111111      864.000000   |       70.062500       98.666664

第 #3 组

a:          57.000000      620.500000   |      736.125000       80.500000

b:        -518.125000      456.000000   |      324.000000     -298.600006

addps:    -461.125000     1076.500000   |     1060.125000     -218.100006

subps:     575.125000      164.500000   |      412.125000      379.100006

mulps:  -29533.125000   282948.000000   |   238504.500000   -24037.300781

divps:      -0.110012        1.360746   |        2.271991       -0.269591

minps:    -518.125000      456.000000   |      324.000000     -298.600006

maxps:      57.000000      620.500000   |      736.125000       80.500000

sqrtps:      7.549834       24.909838   |       27.131624        8.972179

absps:     518.125000      456.000000   |      324.000000      298.600006

PackedMathF64 的结果

第 #0 组

a:                     2.000000000000   |                  4.875000000000

b:                     3.141592653590   |                  2.718281828459

addpd:                 5.141592653590   |                  7.593281828459
```

### 比较操作

下一个源代码示例名为 `Ch08_02`。该示例演示了使用 512 位宽 SIMD 操作数的打包浮点比较操作。它还重点展示了使用浮点元素的掩码合并操作。清单 8-2 展示了示例 `Ch08_02` 的源代码。

```
//------------------------------------------------
//               Ch08_02.h
//------------------------------------------------
#pragma once
#include <cstdint>
#include "ZmmVal.h"

// Ch08_02_fcpp.cpp
extern void PackedCompareF32_Iavx512(uint16_t c[8], const ZmmVal* a, const ZmmVal* b);
extern void PackedCompareF64_Iavx512(ZmmVal* c, const ZmmVal* a, const ZmmVal* b,
                                      double x1, double x2, double x3);

//------------------------------------------------
//               Ch08_02.cpp
//------------------------------------------------
#include <cmath>
#include <cstdint>
#include <cstring>
#define _USE_MATH_DEFINES
#include <limits>
#include <iostream>
#include "Ch08_02.h"

static void PackedCompareF32(void);
static void PackedCompareF64(void);

static const char* c_CmpStr[8] = { "EQ", "NE", "LT", "LE", "GT", "GE", "OD", "UO" };

int main()
{
    PackedCompareF32();
    PackedCompareF64();
    return 0;
}

static void PackedCompareF32(void)
{
    ZmmVal a, b;
    uint16_t c[8];
    const char nl = '\n';
    constexpr float qnan_f32 = std::numeric_limits<float>::quiet_NaN();

    a.m_F32[0] = 2.0f;                  b.m_F32[0] = 1.0f;
```

subpd:                -1.141592653590   |                  2.156718171541
mulpd:                 6.283185307180   |                 13.251623913738
divpd:                 0.636619772368   |                  1.793412275711
minpd:                 2.000000000000   |                  2.718281828459
maxpd:                 3.141592653590   |                  4.875000000000
sqrtpd:                1.414213562373   |                  2.207940216582
abspd:                 3.141592653590   |                  2.718281828459

#### 第 #1 组

a:                     7.500000000000   |                  3.000000000000
b:                    -9.125000000000   |                 -3.141592653590
`addpd`:                -1.625000000000   |                 -0.141592653590
`subpd`:                16.625000000000   |                  6.141592653590
`mulpd`:               -68.437500000000   |                 -9.424777960769
`divpd`:                -0.821917808219   |                 -0.954929658551
`minpd`:                -9.125000000000   |                 -3.141592653590
`maxpd`:                 7.500000000000   |                  3.000000000000
`sqrtpd`:                2.738612787526   |                  1.732050807569
`abspd`:                 9.125000000000   |                  3.141592653590

#### 第 #2 组

a:                    12.333300000000   |                 24.000000000000
b:                     1.570796326795   |                  1.359140914230
`addpd`:                13.904096326795   |                 25.359140914230
`subpd`:                10.762503673205   |                 22.640859085770
`mulpd`:                19.373102337259   |                 32.619381941509
`divpd`:                 7.851622638541   |                 17.658213176229
`minpd`:                 1.570796326795   |                  1.359140914230
`maxpd`:                12.333300000000   |                 24.000000000000
`sqrtpd`:                3.511879838491   |                  4.898979485566
`abspd`:                 1.570796326795   |                  1.359140914230

#### 第 #3 组

a:                    37.500000000000   |                 43.000000000000
b:                    -4.562500000000   |                 -1.570796326795
`addpd`:                32.937500000000   |                 41.429203673205
`subpd`:                42.062500000000   |                 44.570796326795
`mulpd`:              -171.093750000000   |                -67.544242052181
`divpd`:                -8.219178082192   |                -27.374650211806
`minpd`:                -4.562500000000   |                 -1.570796326795
`maxpd`:                37.500000000000   |                 43.000000000000
`sqrtpd`:                6.123724356958   |                  6.557438524302
`abspd`:                 4.562500000000   |                  1.570796326795

# 清单 8-2

## 示例 Ch08_02

```cpp
a.m_F32[1] = 7.0f;                  b.m_F32[1] = 12.0f;
a.m_F32[2] = -6.0f;                 b.m_F32[2] = -6.0f;
a.m_F32[3] = 3.0f;                  b.m_F32[3] = 8.0f;
a.m_F32[4] = -16.0f;                b.m_F32[4] = -36.0f;
a.m_F32[5] = 3.5f;                  b.m_F32[5] = 3.5f;
a.m_F32[6] = (float)M_PI;           b.m_F32[6] = -6.0f;
a.m_F32[7] = (float)M_SQRT2;        b.m_F32[7] = qnan_f32;
a.m_F32[8] = 102.0f;                b.m_F32[8] = (float)M_SQRT1_2;
a.m_F32[9] = 77.0f;                 b.m_F32[9] = 77.0f;
a.m_F32[10] = 187.0f;               b.m_F32[10] = 33.0f;
a.m_F32[11] = -5.1f;                b.m_F32[11] = -87.0f;
a.m_F32[12] = 16.0f;                b.m_F32[12] = 936.0f;
a.m_F32[13] = 0.5f;                 b.m_F32[13] = 0.5f;
a.m_F32[14] = (float)(M_PI * 2);    b.m_F32[14] = 66.6667f;
a.m_F32[15] = (float)(1.0/M_SQRT2); b.m_F32[15] = 100.7f;

PackedCompareF32_Iavx512(c, &a, &b);
const size_t w1 = 10;
const size_t w2 = 6;
std::cout

#include "Ch08_02.h"

void PackedCompareF32_Iavx512(uint16_t c[8], const ZmmVal* a, const ZmmVal* b)
{
    __m512 a_vals = _mm512_load_ps(a);
    __m512 b_vals = _mm512_load_ps(b);

    // 执行打包的 F32 比较
    c[0] = _mm512_cmp_ps_mask(a_vals, b_vals, _CMP_EQ_OQ);
    c[1] = _mm512_cmp_ps_mask(a_vals, b_vals, _CMP_NEQ_OQ);
    c[2] = _mm512_cmp_ps_mask(a_vals, b_vals, _CMP_LT_OQ);
    c[3] = _mm512_cmp_ps_mask(a_vals, b_vals, _CMP_LE_OQ);
    c[4] = _mm512_cmp_ps_mask(a_vals, b_vals, _CMP_GT_OQ);
    c[5] = _mm512_cmp_ps_mask(a_vals, b_vals, _CMP_GE_OQ);
    c[6] = _mm512_cmp_ps_mask(a_vals, b_vals, _CMP_ORD_Q);
    c[7] = _mm512_cmp_ps_mask(a_vals, b_vals, _CMP_UNORD_Q);
}

void PackedCompareF64_Iavx512(ZmmVal* c, const ZmmVal* a, const ZmmVal* b,
                               double x1, double x2, double x3)
{
    __m512d a_vals = _mm512_load_pd(a);
    __m512d b_vals = _mm512_load_pd(b);
    __m512d x1_vals = _mm512_set1_pd(x1);
    __m512d x2_vals = _mm512_set1_pd(x2);
    __m512d x3_vals = _mm512_set1_pd(x3);
    __mmask8 m;

    m  = _mm512_cmp_pd_mask(a_vals, x1_vals, _CMP_GE_OQ);
    m &= _mm512_cmp_pd_mask(a_vals, x2_vals, _CMP_LE_OQ);
    m &= _mm512_cmp_pd_mask(b_vals, x1_vals, _CMP_GE_OQ);
    m &= _mm512_cmp_pd_mask(b_vals, x2_vals, _CMP_LE_OQ);

    __m512d temp0 = _mm512_mask_mul_pd(x3_vals, m, a_vals, b_vals);
    _mm512_store_pd(c, temp0);
}
```

在清单 8-2 中，文件 `Ch08_02.h` 和 `Ch08_02.cpp` 包含了此源代码示例的函数声明和测试用例初始化代码。文件 `Ch08_02_fcpp.cpp` 中的第一个函数 `PackedCompareF32_Iavx512()` 使用打包的单精度浮点操作数执行 SIMD 比较操作。与 AVX 和 AVX2 不同，AVX-512 SIMD 浮点比较操作返回表示结果的标量整数。在当前示例中，C++ SIMD 内联函数 `_mm512_cmp_ps_mask()` 返回一个 `__mmask16` 类型的整数值。这个 16 位掩码值的每个位位置报告对应 SIMD 操作数元素位置的比较结果（1 = 比较谓词为真，0 = 比较谓词为假）。函数 `_mm512_cmp_ps_mask()` 使用与 `_mm256_cmp_ps()` 相同的比较谓词（参见示例 Ch03_02）。

文件 `Ch08_02_fcpp.cpp` 中的下一个函数名为 `PackedCompareF64_Iavx512()`。该函数演示了 C++ SIMD 内联函数 `_mm512_cmp_pd_mask()` 的执行。请注意，由四次 `_mm512_cmp_pd_mask()` 调用计算出的掩码值，将用于后续对 `_mm512_mask_mul_pd()` 的调用中，该调用仅对那些值大于等于 `x1` 且小于等于 `x2` 的元素对执行乘法运算。值不满足这些条件的元素对被设置为 `x3`。这个（有些人为设计的）计算说明了如何使用打包的双精度浮点操作数执行合并掩码操作。大多数 AVX-512 浮点 C++ SIMD 内联函数都支持合并掩码和归零掩码两种变体。

以下是源代码示例 Ch08_02 的结果：

```
Results for PackedCompareF32

a          b       EQ    NE    LT    LE    GT    GE    OD    UO
2.0000    1.0000     0     1     0     0     1     1     1     0
7.0000   12.0000     0     1     1     1     0     0     1     0
-6.0000   -6.0000     1     0     0     1     0     1     1     0
3.0000    8.0000     0     1     1     1     0     0     1     0
-16.0000  -36.0000     0     1     0     0     1     1     1     0
3.5000    3.5000     1     0     0     1     0     1     1     0
3.1416   -6.0000     0     1     0     0     1     1     1     0
1.4142       nan     0     0     0     0     0     0     0     1
102.0000    0.7071     0     1     0     0     1     1     1     0
77.0000   77.0000     1     0     0     1     0     1     1     0
187.0000   33.0000     0     1     0     0     1     1     1     0
-5.1000  -87.0000     0     1     0     0     1     1     1     0
```

16.0000  936.0000     0     1     1     1     0     0     1     0

0.5000    0.5000     1     0     0     1     0     1     1     0

6.2832   66.6667     0     1     1     1     0     0     1     0

0.7071  100.7000     0     1     1     1     0     0     1     0

Results for PackedCompareF64 (x1 = -20.0000 x2 =  20.0000)

5.0000     -1.0000     -5.0000

21.0000      2.0000    999.0000

3.0000     14.0000     42.0000

4.0000     -9.0000    -36.0000

52.0000     -5.0000    999.0000

6.0000      6.0000     36.0000

7.0000    -37.0000    999.0000

8.0000     -9.0000    -72.0000

## 浮点数组

在第 3 章中，你学习了如何使用 AVX 计算单精度浮点数组的均值和标准差（参见示例 `Ch03_04`）。接下来的源代码示例 `Ch08_03` 将解释如何使用 AVX-512 执行相同的计算。代码清单 8-3 展示了示例 `Ch08_03` 中唯一的均值和标准差计算代码。由于测试用例初始化和错误检查代码与你在示例 `Ch03_04` 中看到的几乎相同，因此此处未予展示。

```
//------------------------------------------------
//               Ch08_03_fcpp.cpp
//------------------------------------------------
#include <iostream>
#include <cstdint>
#include <cmath>
#include <stdexcept>
#include "Ch08_03.h"
#include "AlignedMem.h"

void CalcMeanF32_Cpp(float* mean, const float* x, size_t n)
{
    if (!CheckArgs(x, n))
        throw std::runtime_error("CalcMeanF32_Cpp() - CheckArgs failed");

    float sum = 0.0f;

    for (size_t i = 0; i < n; i++)
        sum += x[i];

    *mean = sum / n;
}

void CalcStDevF32_Cpp(float* st_dev, const float* x, size_t n, float mean)
{
    if (!CheckArgs(x, n))
        throw std::runtime_error("CalcStDevF32_Cpp() - CheckArgs failed");

    float sum_squares = 0.0f;

    for (size_t i = 0; i < n; i++)
    {
        float temp1 = x[i] - mean;
        sum_squares += temp1 * temp1;
    }

    *st_dev = sqrt(sum_squares / (n - 1));
}

void CalcMeanF32_Iavx512(float* mean, const float* x, size_t n)
{
    if (!CheckArgs(x, n))
        throw std::runtime_error("CalcMeanF32_Iavx512() - CheckArgs failed");

    size_t num_simd_elements = 16;
    __m512 sums = _mm512_setzero_ps();
    size_t i = 0;

    for (; i + num_simd_elements <= n; i += num_simd_elements)
    {
        __m512 x_vals = _mm512_load_ps(&x[i]);
        sums = _mm512_add_ps(x_vals, sums);
    }

    // 将打包的和缩减为标量值，然后处理剩余元素
    float sum = _mm512_reduce_add_ps(sums);

    for (; i < n; i++)
        sum += x[i];

    *mean = sum / n;
}

void CalcStDevF32_Iavx512(float* st_dev, const float* x, size_t n, float mean)
{
    if (!CheckArgs(x, n))
        throw std::runtime_error("CalcStDevF32_Iavx512() - CheckArgs failed");

    size_t num_simd_elements = 16;
    __m512 packed_mean = _mm512_set1_ps(mean);
    __m512 packed_sum_squares = _mm512_setzero_ps();
    size_t i = 0;

    for (; i + num_simd_elements <= n; i += num_simd_elements)
    {
        __m512 x_vals = _mm512_load_ps(&x[i]);
        __m512 temp1 = _mm512_sub_ps(x_vals, packed_mean);
        packed_sum_squares = _mm512_fmadd_ps(temp1, temp1, packed_sum_squares);
    }

    // 将 packed_sum_squares 缩减为标量值，然后处理剩余元素
    float sum_squares =_mm512_reduce_add_ps(packed_sum_squares);

    for (; i < n; i++)
    {
        float temp1 = x[i] - mean;
        sum_squares += temp1 * temp1;
    }

    *st_dev = sqrt(sum_squares / (n - 1));
}
```

代码清单 8-3 示例 `Ch08_03`

文件`Ch08_03_fcpp.cpp`中的前两个函数`CalcMeanF32_Cpp()`和`CalcStDevF32_Cpp()`使用标准 C++语句计算均值和标准差。包含这些函数是为了便于比较。接下来的函数`CalcMeanF32_Iavx512()`使用 AVX-512 C++ SIMD 内联函数计算数组均值。在参数验证之后，函数`CalcMeanF32_Iavx512()`使用`_mm512_setzero_ps()`将`sums`初始化为零。变量`sums`包含 16 个中间单精度浮点累加值。这些值在随后的 for 循环的每次迭代中更新。for 循环执行完毕后，`CalcMeanF32_Iavx512()`使用 C++ SIMD 内联函数`_mm512_reduce_add_ps()`将`sums`中的 16 个单精度浮点值缩减为单个标量值。回想一下，示例 `Ch03_04` 中的 AVX 代码使用了一系列 C++ SIMD 内联函数调用来执行相同的缩减操作。在`sums`缩减之后，`CalcMeanF32_Iavx512()`中的第二个 for 循环使用标量算术处理任何剩余元素。

函数`CalcStDevF32_Iavx512()`中的标准差计算代码使用 C++ SIMD 内联函数`_mm512_set1_ps()`来初始化`packed_means`。随后调用`_mm512_setzero_ps()`，将`packed_sum_squares`初始化为零。在每次迭代中，`CalcStDevF32_Iavx512()`中的第一个 for 循环使用数组`x`中的 16 个元素更新此值。for 循环执行完毕后，使用 C++ SIMD 内联函数`_mm512_reduce_add_ps()`将`packed_sum_squares`缩减为标量值。`CalcStDevF32_Iavx512()`中的第二个 for 循环使用标量算术处理任何剩余元素。以下是源代码示例 `Ch08_03` 的结果：

```
Results for CalcMeanF32_Cpp and CalcStDevF32_Cpp
mean1:    49.602146  st_dev1:  27.758242
Results for CalcMeanF32_Iavx512 and CalcStDevF32_Iavx512
mean2:    49.602158  st_dev2:  27.758244
```

# 与示例 Ch03_04 类似，由于浮点运算的非结合性，源代码示例 Ch08_03 的结果存在一些细微差异。这些差异是否会产生影响取决于具体的应用程序。

## 浮点矩阵

在第 5 章中，你学习了一些源代码示例，这些示例解释了如何使用 AVX2 C++ SIMD 内联函数执行常见的矩阵运算。在本节中，你将学习如何使用 AVX-512 C++ SIMD 内联函数执行一些相同的矩阵运算。第一个源代码示例重点介绍如何使用 AVX-512 计算协方差矩阵。接下来是两个聚焦于矩阵乘法的源代码示例。本节的最后一个源代码示例将解释矩阵-向量乘法。你很快就会发现，将一个最初使用 AVX2 C++ SIMD 内联函数编写的算法改编为利用 AVX-512 计算资源的算法，通常是一项直接的编程任务。

### 协方差矩阵

数学家们经常使用一种称为协方差的统计度量来量化两个随机变量共同变化的程度。当分析多个随机变量时，通常需要计算所有可能协方差构成的矩阵。这个矩阵毫不意外地被称为协方差矩阵。一旦计算出来，协方差矩阵就可以用于执行各种高级统计分析。如果你有兴趣了解更多关于协方差和协方差矩阵的信息，附录 B 中包含了一些可供参考的资料。

协方差矩阵的计算始于一个样本数据矩阵，如图 8-1 所示。在该图中，矩阵 **X** 的每一行代表一个随机变量（或特征）。**X** 中的每一列是一个多元观测值。协方差矩阵 **C** 中的元素 `c[ij]` 使用以下公式计算：

![$$ {c}_{ij}=\frac{\sum \limits_{k=0}^{n_{obv}-1}\left({x}_{ik}-{\overline{x}}_i\right)\left({x}_{jk}-{\overline{x}}_j\right)}{n_{obv}-1} $$](img/519226_1_En_8_Chapter_TeX_Equa.png)

其中 `i` = 0, 1, ⋯, `n[var]` − 1 且 `j` = 0, 1, ⋯, `n[var]` − 1。在这些公式中，符号 `n[obv]` 和 `n[var]` 分别表示观测值和变量的数量。协方差矩阵始终是一个方阵（`n[var]` × `n[var]`）且对称（`c[ij]` = `c[ji]`）的矩阵，如图 8-1 所示。每个协方差矩阵元素 `c[ij]` 表示随机变量 `x[i]` 和 `x[j]` 之间的协方差，每个主对角线元素 `c[ii]` 是变量 `x[i]` 的方差。

![](img/519226_1_En_8_Fig1_HTML.png)

图 8-1

示例数据矩阵和协方差矩阵

代码清单 8-4 展示了示例 `Ch08_04` 的源代码。此示例演示了如何使用 AVX-512 SIMD 算术计算协方差矩阵。

```cpp
//------------------------------------------------
//               Ch08_04.h
//------------------------------------------------
#pragma once
#include <vector>
#include "MatrixF64.h"

// 注意：在本示例中，CMD 代表协方差矩阵数据
struct CMD
{
    MatrixF64 m_X;                      // 数据矩阵
    MatrixF64 m_CovMat;                 // 协方差矩阵
    std::vector<double> m_VarMeans;     // 变量（行）均值

    CMD(size_t n_vars, size_t n_obvs) :
        m_X(n_vars, n_obvs), m_CovMat(n_vars, n_vars), m_VarMeans(n_vars) { }
};

// Ch08_04_fcpp.cpp
extern void CalcCovMatF64_Cpp(CMD& cmd);
extern void CalcCovMatF64_Iavx512(CMD& cmd);

// Ch08_04_misc.cpp
extern bool CheckArgs(const CMD& cmd);
extern bool CompareResults(CMD& cmd1, CMD& cmd2);
extern void InitCMD(CMD& cmd1, CMD& cmd2);

// Ch08_04_misc2.cpp
extern void DisplayData(const CMD& cmd);

//------------------------------------------------
//               Ch08_04_fcpp.cpp
//------------------------------------------------
#include <stdexcept>
#include "Ch08_04.h"

void CalcCovMatF64_Cpp(CMD& cmd)
{
    if (!CheckArgs(cmd))
        throw std::runtime_error("CalcCovMatrixF64_Cpp() - CheckArgs failed");

    size_t n_vars = cmd.m_X.GetNumRows();
    size_t n_obvs = cmd.m_X.GetNumCols();
    double* cov_mat = cmd.m_CovMat.Data();
    double* x = cmd.m_X.Data();
    double* var_means = cmd.m_VarMeans.data();

    // 计算变量均值（cmd.m_X 的行）
    for (size_t i = 0; i < n_vars; i++)
    {
        double sum = 0;
        for (size_t j = 0; j < n_obvs; j++)
            sum += x[i * n_obvs + j];
        var_means[i] = sum / n_obvs;
    }

    // 计算协方差矩阵
    for (size_t i = 0; i < n_vars; i++)
    {
        for (size_t j = i; j < n_vars; j++)
        {
            double sum = 0;
            for (size_t k = 0; k < n_obvs; k++)
            {
                double diff1 = x[i * n_obvs + k] - var_means[i];
                double diff2 = x[j * n_obvs + k] - var_means[j];
                sum += diff1 * diff2;
            }
            cov_mat[i * n_vars + j] = sum / (n_obvs - 1);
            cov_mat[j * n_vars + i] = cov_mat[i * n_vars + j];
        }
    }
}
```

```cpp
//------------------------------------------------
//               Ch08_04_iavx512.cpp
//------------------------------------------------
#include <immintrin.h>
#include "Ch08_04.h"
#include "MiscX86.h"

void CalcCovMatF64_Iavx512(CMD& cmd)
{
    if (!CheckArgs(cmd))
        throw std::runtime_error("CalcCovMatrixF64_Iavx512() - CheckArgs failed");

    size_t n_vars = cmd.m_X.GetNumRows();
    size_t n_obvs = cmd.m_X.GetNumCols();
    double* cov_mat = cmd.m_CovMat.Data();
    double* x = cmd.m_X.Data();
    double* var_means = cmd.m_VarMeans.data();

    constexpr size_t num_simd_elements8 = 8;
    constexpr size_t num_simd_elements4 = 4;
    constexpr size_t num_simd_elements2 = 2;

    // 计算变量均值（cmd.m_X 的行）
    for (size_t i = 0; i < n_vars; i++)
    {
        __m512d sums_512 = _mm512_setzero_pd();
        __m256d sums_256 = _mm256_setzero_pd();
        __m128d sums_128 = _mm_setzero_pd();

        size_t j = 0;
        for (; j < n_obvs; )
        {
            if (n_obvs - j >= num_simd_elements8)
            {
                __m512d x_vals = _mm512_loadu_pd(&x[i * n_obvs + j]);
                sums_512 = _mm512_add_pd(x_vals, sums_512);
                j += num_simd_elements8;
            }
            else if (n_obvs - j >= num_simd_elements4)
            {
                __m256d x_vals = _mm256_loadu_pd(&x[i * n_obvs + j]);
                sums_256 = _mm256_add_pd(x_vals, sums_256);
                j += num_simd_elements4;
            }
            else if (n_obvs - j >= num_simd_elements2)
            {
                __m128d x_vals = _mm_loadu_pd(&x[i * n_obvs + j]);
                sums_128 = _mm_add_pd(x_vals, sums_128);
                j += num_simd_elements2;
            }
            else
            {
                __m128d x_val = _mm_load_sd(&x[i * n_obvs + j]);
                sums_128 = _mm_add_pd(x_val, sums_128);
                j += 1;
            }
        }

        double sum = ReduceAddF64(sums_512, sums_256, sums_128);
        var_means[i] = sum / n_obvs;
    }

    // 计算协方差矩阵
    for (size_t i = 0; i < n_vars; i++)
    {
        for (size_t j = i; j < n_vars; j++)
        {
            __m512d sums_512 = _mm512_setzero_pd();
            __m256d sums_256 = _mm256_setzero_pd();
            __m128d sums_128 = _mm_setzero_pd();

            size_t k = 0;
            for (; k < n_obvs; )
            {
                if (n_obvs - k >= num_simd_elements8)
                {
                    __m512d var_means1_512 = _mm512_set1_pd(var_means[i]);
                    __m512d var_means2_512 = _mm512_set1_pd(var_means[j]);
                    __m512d x_vals1 = _mm512_loadu_pd(&x[i * n_obvs + k]);
                    __m512d x_vals2 = _mm512_loadu_pd(&x[j * n_obvs + k]);
                    __m512d temp1 = _mm512_sub_pd(x_vals1, var_means1_512);
                    __m512d temp2 = _mm512_sub_pd(x_vals2, var_means2_512);
                    sums_512 = _mm512_fmadd_pd(temp1, temp2, sums_512);
                    k += num_simd_elements8;
                }
                else if (n_obvs - k >= num_simd_elements4)
                {
                    __m256d var_means1_256 = _mm256_set1_pd(var_means[i]);
                    __m256d var_means2_256 = _mm256_set1_pd(var_means[j]);
                    __m256d x_vals1 = _mm256_loadu_pd(&x[i * n_obvs + k]);
                    __m256d x_vals2 = _mm256_loadu_pd(&x[j * n_obvs + k]);
                    __m256d temp1 = _mm256_sub_pd(x_vals1, var_means1_256);
                    __m256d temp2 = _mm256_sub_pd(x_vals2, var_means2_256);
                    sums_256 = _mm256_fmadd_pd(temp1, temp2, sums_256);
                    k += num_simd_elements4;
                }
                else if (n_obvs - k >= num_simd_elements2)
                {
                    __m128d var_means1_128 = _mm_set1_pd(var_means[i]);
                    __m128d var_means2_128 = _mm_set1_pd(var_means[j]);
                    __m128d x_vals1 = _mm_loadu_pd(&x[i * n_obvs + k]);
                    __m128d x_vals2 = _mm_loadu_pd(&x[j * n_obvs + k]);
                    __m128d temp1 = _mm_sub_pd(x_vals1, var_means1_128);
                    __m128d temp2 = _mm_sub_pd(x_vals2, var_means2_128);
                    sums_128 = _mm_fmadd_pd(temp1, temp2, sums_128);
                    k += num_simd_elements2;
                }
                else
                {
                    __m128d var_means1_128 = _mm_set1_pd(var_means[i]);
                    __m128d var_means2_128 = _mm_set1_pd(var_means[j]);
                    __m128d x_val1 = _mm_load_sd(&x[i * n_obvs + k]);
                    __m128d x_val2 = _mm_load_sd(&x[j * n_obvs + k]);
                    __m128d temp1 = _mm_sub_pd(x_val1, var_means1_128);
                    __m128d temp2 = _mm_sub_pd(x_val2, var_means2_128);
                    sums_128 = _mm_fmadd_pd(temp1, temp2, sums_128);
                    k += 1;
                }
            }

            double sum = ReduceAddF64(sums_512, sums_256, sums_128);
            cov_mat[i * n_vars + j] = sum / (n_obvs - 1);
            cov_mat[j * n_vars + i] = cov_mat[i * n_vars + j];
        }
    }
}
```

# 清单 8-4
## 示例 Ch08_04

```cpp
__m256d x_vals2 = _mm256_loadu_pd(&x[j * n_obvs + k]);

__m256d temp1 = _mm256_sub_pd(x_vals1, var_means1_256);

__m256d temp2 = _mm256_sub_pd(x_vals2, var_means2_256);

sums_256 = _mm256_fmadd_pd(temp1, temp2, sums_256);

k += num_simd_elements4;

}

else if (n_obvs - k >= num_simd_elements2)

{

__m128d var_means1_128 = _mm_set1_pd(var_means[i]);

__m128d var_means2_128 = _mm_set1_pd(var_means[j]);

__m128d x_vals1 = _mm_loadu_pd(&x[i * n_obvs + k]);

__m128d x_vals2 = _mm_loadu_pd(&x[j * n_obvs + k]);

__m128d temp1 = _mm_sub_pd(x_vals1, var_means1_128);

__m128d temp2 = _mm_sub_pd(x_vals2, var_means2_128);

sums_128 = _mm_fmadd_pd(temp1, temp2, sums_128);

k += num_simd_elements2;

}

else

{

__m128d var_means1_64 = _mm_load_sd(&var_means[i]);

__m128d var_means2_64 = _mm_load_sd(&var_means[j]);

__m128d x_vals1 = _mm_load_sd(&x[i * n_obvs + k]);

__m128d x_vals2 = _mm_load_sd(&x[j * n_obvs + k]);

__m128d temp1 = _mm_sub_pd(x_vals1, var_means1_64);

__m128d temp2 = _mm_sub_pd(x_vals2, var_means2_64);

sums_128 = _mm_fmadd_pd(temp1, temp2, sums_128);

k += 1;

}

}

double sum = ReduceAddF64(sums_512, sums_256, sums_128);

cov_mat[i * n_vars + j] = sum / (n_obvs - 1);

}

else

cov_mat[i * n_vars + j] = cov_mat[j * n_vars + i];

}

}

}
```

在清单 8-4 的顶部附近是文件 `Ch08_04.h`，它以结构体 `CMD`（`CMD` = 协方差矩阵数据）的定义开始。该结构体包含数据矩阵、变量均值向量和协方差矩阵。请注意，`CMD` 还包含一个简单的构造函数，该函数使用指定的 `n_vars` 和 `n_obvs` 为三个容器对象分配空间。执行参数验证、测试数据初始化和结果比较的源代码未在清单 8-4 中显示，但包含在下载的软件包中。

源代码示例的核心计算函数位于 `Ch08_08_fcpp.cpp` 中，该文件以函数 `CalcCovMatF64_Cpp()` 的定义开始。此函数使用标准 C++ 语句计算协方差矩阵，并包含在内用于比较目的。`CalcCovMatF64_Cpp()` 中的代码分为两个主要部分。第一部分计算数据矩阵 `x` 中每个变量（或行）的均值。第二部分计算协方差。请注意，函数 `CalcCovMatF64_Cpp()` 利用了协方差矩阵是对称矩阵这一事实，并且仅在 `i <= j` 为真时才执行完整计算。如果 `i <= j` 为假，则 `CalcCovMatF64_Cpp()` 执行 `cov_mat[i][j] = cov_mat[j][j]`。

`Ch08_04_fcpp.cpp` 中的下一个函数是一个名为 `ReduceAddF64()` 的 SIMD 内联函数。此函数将参数 `a (__m512d)`、`b (__m256d)` 和 `c (__m128d)` 的双精度浮点元素归约为一个标量双精度值。请注意，`ReduceAddF64()` 使用多个 C++ SIMD 内联函数将参数值 `b` 和 `c` 的尺寸扩展为打包的 512 位宽 SIMD 值。这样做有助于使用 AVX-512 C++ SIMD 内联函数 `_mm512_reduce_add_pd()` 来执行归约。

清单 8-4 中的最后一个函数名为 `CalcCovMatF64_Iavx512()`。与其标准 C++ 对应函数一样，函数 `CalcCovMatF64_Iavx512()` 使用不同的代码部分来计算变量均值和协方差矩阵。计算均值的 while 循环使用 `__m512d`、`__m256d`、`__m128d` 或标量对象来执行其计算。请注意，每个 `if` 部分在执行任何 SIMD 计算之前都会验证当前行中是否有足够的元素可用。在 while 循环之后，`CalcCovMatF64_Iavx512()` 调用 `ReduceAddF64()` 将 `sums_512`、`sums_256` 和 `sums_128` 归约为一个标量值。然后它计算 `var_means[i]`。

函数 `CalcCovMatF64_Iavx512()` 使用类似的 while 循环结构来计算协方差矩阵的元素。与函数 `CalcCovMatF64_Cpp()` 一样，函数 `CalcCovMatF64_Iavx512()` 仅在 `i <= j` 为真时才计算协方差矩阵元素；否则，执行协方差矩阵元素的复制。请注意，`CalcCovMatF64_Iavx512()` 中的四个协方差矩阵元素计算代码块使用 FMA 算术来执行其计算。以下是源代码示例 Ch08_04 的结果：

```
Results for CalcCovMatF64

n_vars = 12, n_obvs = 111

Variable means

0:     13.37     13.37

1:     12.34     12.34

2:     12.62     12.62

3:     13.25     13.25

4:     11.89     11.89

5:     12.10     12.10

6:     11.65     11.65

7:     12.13     12.13

8:     12.49     12.49

9:     12.53     12.53

10:     12.08     12.08

11:     12.33     12.33

cmd1.m_CovMat

50.61   2.00   0.60   1.41 -1.57   3.15   -2.68   4.36  -0.70   3.04   5.16  -4.16

2.00  48.45  -6.96   2.20  5.23   1.45    0.62  -4.88  -0.52   9.59   1.86  -1.76

0.60  -6.96  48.26 -13.01  1.15  -2.10    5.47  -5.81   3.22   0.46  -0.75   7.50

1.41   2.20 -13.01  51.71  2.05   1.76   -5.01   7.45  -2.03   4.34  -5.41   7.26

-1.57   5.23   1.15   2.05 55.88  -6.90   -7.11   0.17   4.78   4.57  -0.03  -3.01

3.15   1.45  -2.10   1.76 -6.90  54.28   10.10   4.07   0.17  -0.99   1.24   3.15

-2.68   0.62   5.47  -5.01 -7.11  10.10   56.98  -4.95  -2.19  -2.47 -10.59   1.63

4.36  -4.88  -5.81   7.45  0.17   4.07   -4.95  52.51   3.89   1.76   4.04   1.80

-0.70  -0.52   3.22  -2.03  4.78   0.17   -2.19   3.89  52.56   3.16  -2.82   5.82

3.04   9.59   0.46   4.34  4.57  -0.99   -2.47   1.76   3.16  42.41   8.35   1.28

5.16   1.86  -0.75  -5.41 -0.03   1.24  -10.59   4.04  -2.82   8.35  58.25 -11.63
```

```
-4.16  -1.76   7.50   7.26 -3.01   3.15    1.63   1.80   5.82   1.28 -11.63  49.79

cmd2.m_CovMat

50.61   2.00   0.60   1.41  -1.57   3.15   -2.68   4.36  -0.70   3.04   5.16  -4.16

2.00  48.45  -6.96   2.20   5.23   1.45    0.62  -4.88  -0.52   9.59   1.86  -1.76

0.60  -6.96  48.26 -13.01   1.15  -2.10    5.47  -5.81   3.22   0.46  -0.75   7.50

1.41   2.20 -13.01  51.71   2.05   1.76   -5.01   7.45  -2.03   4.34  -5.41   7.26

-1.57   5.23   1.15   2.05  55.88  -6.90   -7.11   0.17   4.78   4.57  -0.03  -3.01

3.15   1.45  -2.10   1.76  -6.90  54.28   10.10   4.07   0.17  -0.99   1.24   3.15

-2.68   0.62   5.47  -5.01  -7.11  10.10   56.98  -4.95  -2.19  -2.47 -10.59   1.63

4.36  -4.88  -5.81   7.45   0.17   4.07   -4.95  52.51   3.89   1.76   4.04   1.80

-0.70  -0.52   3.22  -2.03   4.78   0.17   -2.19   3.89  52.56   3.16  -2.82   5.82

3.04   9.59   0.46   4.34   4.57  -0.99   -2.47   1.76   3.16  42.41   8.35   1.28

5.16   1.86  -0.75  -5.41  -0.03   1.24  -10.59   4.04  -2.82   8.35  58.25 -11.63

-4.16  -1.76   7.50   7.26  -3.01   3.15    1.63   1.80   5.82   1.28 -11.63  49.79

CompareResults - passed
```

### 矩阵乘法

在第 5 章中，你学习了如何使用 C++ SIMD 内建函数和 AVX2 执行单精度浮点矩阵乘法（参见示例 Ch05_02）。下一个源代码示例 Ch08_05 演示了如何使用 C++ SIMD 内建函数和 AVX-512 执行单精度浮点矩阵乘法。清单 8-5 展示了源代码示例 Ch08_05 的矩阵乘法计算代码。在查看此源代码之前，你可能需要回顾一下第 5 章中讨论的矩阵乘法公式。

```
//------------------------------------------------

//               Ch08_05_fcpp.cpp

//------------------------------------------------

#include 

#include 

#include "Ch08_05.h"

void MatrixMulF32_Cpp(MatrixF32& c, const MatrixF32& a, const MatrixF32& b)

{

MatrixF32::Mul(c, a, b);

}

void MatrixMulF32_Iavx512(MatrixF32& c, const MatrixF32& a, const MatrixF32& b)

{

if (!CheckArgs(c, a, b))

throw std::runtime_error("MatrixMulF32_Iavx512() CheckArgs failed");

const float* aa = a.Data();

const float* bb = b.Data();

float* cc = c.Data();

size_t c_nrows = c.GetNumRows();

size_t c_ncols = c.GetNumCols();

size_t a_ncols = a.GetNumCols();

size_t b_ncols = b.GetNumCols();

size_t m = a_ncols;

const size_t num_simd_elements = 16;

size_t num_residual_cols = c_ncols % num_simd_elements;

// res_mask = 2 ** num_residual_cols - 1

__mmask16 res_mask = (__mmask16)((1 << num_residual_cols) - 1);

for (size_t i = 0; i < c_nrows; i++)

{

size_t j = 0;

while (j + num_simd_elements <= c_ncols)

{

__m512 c_vals = _mm512_setzero_ps();

for (size_t k = 0; k < m; k++)

{

__m512 a_vals = _mm512_set1_ps(aa[i * a_ncols + k]);

__m512 b_vals = _mm512_loadu_ps(&bb[k * b_ncols + j]);

c_vals = _mm512_fmadd_ps(a_vals, b_vals, c_vals);

}

_mm512_storeu_ps(&cc[i * c_ncols + j], c_vals);

j += num_simd_elements;

}

if (num_residual_cols != 0)

{

__m512 c_vals = _mm512_setzero_ps();

for (size_t k = 0; k < m; k++)

{

__m512 a_vals = _mm512_set1_ps(aa[i * a_ncols + k]);

__m512 b_vals = _mm512_maskz_loadu_ps(res_mask, &bb[k * b_ncols + j]);

c_vals = _mm512_fmadd_ps(a_vals, b_vals, c_vals);

}

_mm512_mask_storeu_ps(&cc[i * c_ncols + j], res_mask, c_vals);

}

}

}

Listing 8-5

Example Ch08_05
```

在清单 8-5 的顶部附近是函数`MatrixMulF32_Iavx512()`的源代码，该函数执行单精度浮点矩阵乘法。此函数与你在示例 Ch05_02 中学习的函数`MatrixMulF32_Iavx2()`的主要区别在于计算当前行剩余列掩码的代码。在示例 Ch05_02 中，函数`MatrixMulF32_Iavx2()`使用了 SIMD 整数（`__m256i`）掩码。在本示例中，函数`MatrixMulF32_Iavx512()`使用了标量整数（`__mmask16`）掩码，因为这些掩码直接受 AVX-512 支持。

在完成初始化任务后，函数`MatrixMulF32_Iavx512()`计算`num_residual_cols`。然后使用该值计算处理当前行中任何剩余列所需的掩码。`MatrixMulF32_Iavx512()`的布局类似于 Ch05_02 中`MatrixMulF32_Iavx2()`的布局。对于非剩余列，函数`MatrixMulF32_Iavx512()`使用 C++ SIMD 内建函数`_mm512_set1_ps()`、`_mm512_loadu_ps()`、`_mm512_fmadd_ps()`和`_mm512_storeu_ps()`来计算乘积`c[i][j:j+15]`。剩余列乘积的计算类似，只是该代码块使用了 C++ SIMD 内建函数`_mm512_maskz_loadu_ps()`和`_mm512_mask_storeu_ps()`来执行掩码加载和存储操作。以下是源代码示例 Ch08_05 的结果：

```
Results for MatrixMulF32

Matrix compare passed

Results saved to file Ch08_05_MatrixMulF32_LITHIUM.txt

Running benchmark function MatrixMulF32_bm - please wait

Benchmark times save to file Ch08_05_MatrixMulF32_bm_LITHIUM.csv
```

表 8-1 展示了源代码示例 `Ch08_05` 的一些基准计时测量结果。这些测量使用的是 250 × 250 的矩阵。

## 表 8-1

矩阵乘法（单精度）执行时间（微秒）

| CPU | `MatrixMulF32_Cpp()` | `MatrixMulF32_Iavx512()` |
| --- | --- | --- |
| Intel Core i5-11600K | 11432 | 713 |

清单 8-6 展示了源代码示例 `Ch08_06` 的计算代码，该示例执行双精度浮点矩阵乘法。

```cpp
//------------------------------------------------
//               Ch08_06_fcpp.cpp
//------------------------------------------------
#include <cstdint>
#include <cstddef>
#include "Ch08_06.h"

void MatrixMulF64_Cpp(MatrixF64& c, const MatrixF64& a, const MatrixF64& b)
{
    MatrixF64::Mul(c, a, b);
}

void MatrixMulF64_Iavx512(MatrixF64& c, const MatrixF64& a, const MatrixF64& b)
{
    if (!CheckArgs(c, a, b))
        throw std::runtime_error("MatrixMulF64_Iavx512() CheckArgs failed");

    const double* aa = a.Data();
    const double* bb = b.Data();
    double* cc = c.Data();

    size_t m = a.GetNumCols();
    size_t c_nrows = c.GetNumRows();
    size_t c_ncols = c.GetNumCols();
    size_t a_ncols = a.GetNumCols();
    size_t b_ncols = b.GetNumCols();

    const size_t num_simd_elements = 8;
    size_t num_residual_cols = c_ncols % num_simd_elements;

    // res_mask = 2 ** num_residual_cols - 1
    __mmask8 res_mask = (__mmask8)((1 << num_residual_cols) - 1);

    for (size_t i = 0; i < c_nrows; i++)
    {
        size_t j = 0;
        while (j + num_simd_elements <= c_ncols)
        {
            __m512d c_vals = _mm512_setzero_pd();
            for (size_t k = 0; k < m; k++)
            {
                __m512d a_vals = _mm512_set1_pd(aa[i * a_ncols + k]);
                __m512d b_vals = _mm512_loadu_pd(&bb[k * b_ncols + j]);
                c_vals = _mm512_fmadd_pd(a_vals, b_vals, c_vals);
            }
            _mm512_storeu_pd(&cc[i * c_ncols + j], c_vals);
            j += num_simd_elements;
        }

        if (num_residual_cols != 0)
        {
            __m512d c_vals = _mm512_setzero_pd();
            for (size_t k = 0; k < m; k++)
            {
                __m512d a_vals = _mm512_set1_pd(aa[i * a_ncols + k]);
                __m512d b_vals = _mm512_maskz_loadu_pd(res_mask, &bb[k * b_ncols + j]);
                c_vals = _mm512_fmadd_pd(a_vals, b_vals, c_vals);
            }
            _mm512_mask_storeu_pd(&cc[i * c_ncols + j], res_mask, c_vals);
        }
    }
}
```

清单 8-6

示例 `Ch08_06`

函数 `MatrixMulF32_Iavx512()` 和 `MatrixMulF64_Iavx512()` 的主要区别在于，后者使用了 `__m512d` 数据类型和 C++ SIMD 计算函数的 `_pd` 变体。它还使用了 `__mmask8` 类型的掩码，而不是 `__mmask16`。`Ch08_06` 的结果与 `Ch08_05` 相同。表 8-2 展示了源代码示例 `Ch08_06` 的基准计时测量结果。这些测量使用的是 250 × 250 的矩阵。

## 表 8-2

矩阵乘法（双精度）执行时间（微秒）

| CPU | `MatrixMulF64_Cpp()` | `MatrixMulF64_Iavx512()` |
| --- | --- | --- |
| Intel Core i5-11600K | 11972 | 1518 |

### 矩阵（4 x 4）向量乘法

清单 8-7 展示了源代码示例 `Ch08_07` 的计算代码。该示例是源代码示例 `Ch05_06` 的 AVX-512 实现，演示了使用单精度浮点值的矩阵-向量（4 × 4, 4 × 1）乘法。在查看清单 8-7 中的源代码之前，您可能需要回顾图 5-5 中所示的矩阵-向量乘法公式。

```cpp
//------------------------------------------------
//               Ch08_07_fcpp.cpp
//------------------------------------------------
#include <cstdint>
#include <cstddef>
#include <cmath>
#include "Ch08_07.h"
#include "MatrixF32.h"
#include "AlignedMem.h"

// 矩阵列的排列索引
alignas(64) const uint32_t c_MatIndCol0[] { 0, 4, 8, 12, 0, 4, 8, 12,
    0, 4, 8, 12, 0, 4, 8, 12 };
alignas(64) const uint32_t c_MatIndCol1[] { 1, 5, 9, 13, 1, 5, 9, 13,
    1, 5, 9, 13, 1, 5, 9, 13 };
alignas(64) const uint32_t c_MatIndCol2[] { 2, 6, 10, 14, 2, 6, 10, 14,
    2, 6, 10, 14, 2, 6, 10, 14 };
alignas(64) const uint32_t c_MatIndCol3[] { 3, 7, 11, 15, 3, 7, 11, 15,
    3, 7, 11, 15, 3, 7, 11, 15 };

// 向量分量的排列索引
alignas(64) const uint32_t c_VecIndW[] { 0, 0, 0, 0, 4, 4, 4, 4,
    8, 8, 8, 8, 12, 12, 12, 12 };
alignas(64) const uint32_t c_VecIndX[] { 1, 1, 1, 1, 5, 5, 5, 5,
    9, 9, 9, 9, 13, 13, 13, 13 };
alignas(64) const uint32_t c_VecIndY[] { 2, 2, 2, 2, 6, 6, 6, 6,
    10, 10, 10, 10, 14, 14, 14, 14 };
alignas(64) const uint32_t c_VecIndZ[] { 3, 3, 3, 3, 7, 7, 7, 7,
    11, 11, 11, 11, 15, 15, 15, 15 };

void MatVecMulF32_Cpp(Vec4x1_F32* vec_b, MatrixF32& m, Vec4x1_F32* vec_a,
    size_t num_vec)
{
    if (!CheckArgs(vec_b, m, vec_a, num_vec))
        throw std::runtime_error("MatVecMulF32_Cpp() - CheckArgs failed");

    const float* mm = m.Data();

    // 计算矩阵-向量乘积
    for (size_t i = 0; i = num_vec_per_iteration; i += num_vec_per_iteration)
    {
        // 加载下一块 4 个向量
        __m512 va_vals = _mm512_load_ps(&vec_a[i]);
    }
}
```

// 将向量排列成 W, X, Y, Z 分量

```cpp
__m512 va_w_vals = _mm512_permutexvar_ps(v_ind_w, va_vals);
__m512 va_x_vals = _mm512_permutexvar_ps(v_ind_x, va_vals);
__m512 va_y_vals = _mm512_permutexvar_ps(v_ind_y, va_vals);
__m512 va_z_vals = _mm512_permutexvar_ps(v_ind_z, va_vals);

// 计算并保存矩阵-向量乘积
__m512 vb_vals = _mm512_mul_ps(m_col0_vals, va_w_vals);
vb_vals = _mm512_fmadd_ps(m_col1_vals, va_x_vals, vb_vals);
vb_vals = _mm512_fmadd_ps(m_col2_vals, va_y_vals, vb_vals);
vb_vals = _mm512_fmadd_ps(m_col3_vals, va_z_vals, vb_vals);
_mm512_store_ps(&vec_b[i], vb_vals);
}

if (i < num_vec)
{
    __m128 m_col0_vals2 = _mm512_extractf32x4_ps(m_col0_vals, 0);
    __m128 m_col1_vals2 = _mm512_extractf32x4_ps(m_col1_vals, 1);
    __m128 m_col2_vals2 = _mm512_extractf32x4_ps(m_col2_vals, 2);
    __m128 m_col3_vals2 = _mm512_extractf32x4_ps(m_col3_vals, 3);

    for (; i < num_vec; i++)
    {
        __m128 va_w_vals = _mm_broadcast_ss(&vec_a[i].W);
        __m128 va_x_vals = _mm_broadcast_ss(&vec_a[i].X);
        __m128 va_y_vals = _mm_broadcast_ss(&vec_a[i].Y);
        __m128 va_z_vals = _mm_broadcast_ss(&vec_a[i].Z);

        __m128 vb_vals = _mm_mul_ps(m_col0_vals2, va_w_vals);
        vb_vals = _mm_fmadd_ps(m_col1_vals2, va_x_vals, vb_vals);
        vb_vals = _mm_fmadd_ps(m_col2_vals2, va_y_vals, vb_vals);
        vb_vals = _mm_fmadd_ps(m_col3_vals2, va_z_vals, vb_vals);
        _mm_store_ps((float*)&vec_b[i], vb_vals);
    }
}
}
```

清单 8-7 示例 `Ch08_07`

文件 `Ch08_07_fcpp.cpp` 中的源代码以一系列包含排列索引的数组开始。矩阵-向量乘法算法的 AVX-512 实现使用这些索引来重新排列源矩阵和向量的元素。这样重新排序的目的是为了在 `for` 循环的每次迭代中方便计算四个矩阵-向量乘积。函数 `MatVecMulF32_Cpp()` 的定义紧随排列索引之后。该函数使用标准 C++ 语句计算矩阵-向量（4 × 4, 4 × 1）乘积。

在参数验证之后，函数 `MatVecMulF32a_Iavx512()` 通过一系列 `_mm512_load_epi32()` 调用加载排列索引。随后调用 `_mm512_load_ps()` 将矩阵 `m` 加载到 `m_vals` 中。接着是一系列四次对 `_mm512_permutexvar_ps()` 的调用，这些调用对 `m_vals` 中的元素进行排列，以生成矩阵 `m` 中每一列的四个副本，如图 8-2 所示。

![](img/519226_1_En_8_Fig2_HTML.png)

图 8-2 使用 `_mm512_permutexvar_ps()` 对矩阵列进行排列

`MatVecMulF32a_Iavx512()` 中第一个 `for` 循环的每次迭代都以调用 `_mm512_load_ps()` 开始，该调用将四个向量的一个块加载到 `va_vals` 中。下一个代码块使用 C++ SIMD 内联函数 `_mm512_permutexvar_ps()` 来重新排列向量分量 `W`、`X`、`Y` 和 `Z`。图 8-3 更详细地说明了此操作。排列之后，`MatVecMulF32a_Iavx512()` 调用 `_mm512_mul_ps()` 和 `_mm512_fmadd_ps()` 来计算四个矩阵-向量乘积。`for` 循环的最后一次调用 `_mm512_store_ps()` 保存刚刚计算出的矩阵-向量乘积。如果 `num_vec` 不是 `num_vec_per_iteration` 的整数倍，`MatVecMulF32a_Iavx512()` 中的第二个 `for` 循环会计算任何剩余的矩阵-向量乘积。

![](img/519226_1_En_8_Fig3_HTML.png)

图 8-3 使用 `_mm512_permutexvar_ps()` 对向量分量进行排列

清单 8-7 中未显示函数 `MatVecMulF32b_Iavx512()`。此函数与 `MatVecMulF32a_Iavx512()` 略有不同，它使用 C++ SIMD 内联函数 `_mm512_stream_ps()` 来保存计算出的矩阵-向量乘积。与函数 `_mm512_store_ps()` 不同，函数 `_mm512_stream_ps()` 使用非临时内存提示保存指定的数据 SIMD 值。非临时内存提示通知处理器，正在保存的数据不会立即被再次引用。这允许处理器（可选地）绕过其正常的内存缓存层次结构，从而最大限度地减少缓存污染，并且正如您很快将看到的，这通常会带来更好的性能。然而，重要的是要注意，不当使用 `_mm512_stream_ps()` 可能会导致性能下降。附录 B 包含一份 AMD 和 Intel 编程参考手册列表，您可以查阅这些手册以获取有关非临时内存提示的更多信息。以下是源代码示例 `Ch08_07` 的结果：

```
Results for MatrixVecMulF32

Test case #0
vec_b1:      304.0      564.0      824.0     1084.0
vec_b2:      304.0      564.0      824.0     1084.0
vec_b3:      304.0      564.0      824.0     1084.0

Test case #1
vec_b1:      764.0     1424.0     2084.0     2744.0
vec_b2:      764.0     1424.0     2084.0     2744.0
vec_b3:      764.0     1424.0     2084.0     2744.0

Test case #2
vec_b1:     1224.0     2284.0     3344.0     4404.0
vec_b2:     1224.0     2284.0     3344.0     4404.0
vec_b3:     1224.0     2284.0     3344.0     4404.0

Test case #3
vec_b1:     1684.0     3144.0     4604.0     6064.0
vec_b2:     1684.0     3144.0     4604.0     6064.0
vec_b3:     1684.0     3144.0     4604.0     6064.0

Test case #4
vec_b1:    11932.0    22452.0    32972.0    43492.0
vec_b2:    11932.0    22452.0    32972.0    43492.0
vec_b3:    11932.0    22452.0    32972.0    43492.0

Test case #5
vec_b1:    17125.0    31705.0    46285.0    60865.0
vec_b2:    17125.0    31705.0    46285.0    60865.0
vec_b3:    17125.0    31705.0    46285.0    60865.0

Test case #6
vec_b1:    12723.0    23873.0    35023.0    46173.0
```

vec_b1:    15121.0    27871.0    40621.0    53371.0

vec_b2:    15121.0    27871.0    40621.0    53371.0

vec_b3:    15121.0    27871.0    40621.0    53371.0

`Test case #8`

`vec_b1`:    13789.0    26039.0    38289.0    50539.0

`vec_b2`:    13789.0    26039.0    38289.0    50539.0

`vec_b3`:    13789.0    26039.0    38289.0    50539.0

`Test case #9`

`vec_b1`:     9663.0    17873.0    26083.0    34293.0

`vec_b2`:     9663.0    17873.0    26083.0    34293.0

`vec_b3`:     9663.0    17873.0    26083.0    34293.0

Running benchmark function `MatrixVecMulF32_bm` - please wait

Benchmark times save to file `Ch08_07_MatrixVecMulF32_bm_LITHIUM.csv`

```

表 8-3 显示了源代码示例 `Ch08_07` 的基准测试时间测量结果。请注意，在 `MatVecMulF32b_Iavx512()` 中使用 C++ 内联函数 `_mm512_stream_ps()` 带来了显著的性能提升。

表 8-3

矩阵-向量（4 × 4, 4 × 1）乘法执行时间（微秒），1,000,000 个向量

| CPU | `MatVecMulF32_Cpp()` | `MatVecMulF32a_Iavx512()` | `MatVecMulF32b_Iavx512()` |
| --- | --- | --- | --- |
| Intel Core i5-11600K | 5069 | 1111 | 708 |

## 卷积

在第 6 章中，您学习了如何使用 C++ 内联函数和 AVX2 计算一维和二维离散卷积。在本节中，您将研究两个源代码示例，这些示例演示了如何使用 AVX-512 进行卷积。与第 6 章一样，本节讨论的源代码示例比前几节介绍的更为专门化。如果您的 SIMD 编程兴趣在其他地方，您可以浏览本节或跳到下一章。如果您决定继续，在检查源代码之前，您可能需要回顾第 6 章中解释离散卷积数学原理的部分。

### 一维卷积

下一个源代码示例 `Ch08_08` 使用 C++ SIMD 内联函数和 AVX-512 实现了一维离散卷积。清单 8-8 显示了此源代码示例的计算代码，它是源代码示例 `Ch06_01` 的修改版本。

```

//------------------------------------------------

//               Ch08_08_fcpp.cpp

//------------------------------------------------

#include 

#include 

#include "Ch08_08.h"

#include "MiscTypes.h"

void Convolve1D_F32_Cpp(std::vector& y, const std::vector& x, const std::vector& kernel)

{

if (!CheckArgs(y, x, kernel))

throw std::runtime_error("Convolve1D_F32_Cpp() - CheckArgs failed");

indx_t num_pts = (indx_t)y.size();

indx_t ks2 = kernel.size() / 2;

for (indx_t i = ks2; i & y, const std::vector& x, const std::vector& kernel)

{

if (!CheckArgs(y, x, kernel))

throw std::runtime_error("Convolve1D_F32_Iavx512() - CheckArgs failed");

indx_t ks2 = (indx_t)kernel.size() / 2;

indx_t num_pts = (indx_t)y.size();

const indx_t num_simd_elements = 16;

const indx_t num_simd_elements2 = 8;

const indx_t num_simd_elements3 = 4;

indx_t i = ks2;

while (i & y, const std::vector& x, const std::vector& kernel)

{

if (!CheckArgs(y, x, kernel))

throw std::runtime_error("Convolve1DKs5_F32_Iavx2() - CheckArgs failed");

if (kernel.size() != 5)

throw std::runtime_error("Convolve1DKs5_F32_Iavx2() - invalid kernel size");

indx_t ks2 = (indx_t)kernel.size() / 2;

indx_t num_pts = (indx_t)y.size();

const indx_t num_simd_elements = 16; // number of F32 elements (__m512)

const indx_t num_simd_elements2 = 8; // number of F32 elements (__m256)

const indx_t num_simd_elements3 = 4; // number of F32 elements (__m128)

__m512 kernel512_0 = _mm512_set1_ps(kernel[0]);

__m512 kernel512_1 = _mm512_set1_ps(kernel[1]);

__m512 kernel512_2 = _mm512_set1_ps(kernel[2]);

__m512 kernel512_3 = _mm512_set1_ps(kernel[3]);

__m512 kernel512_4 = _mm512_set1_ps(kernel[4]);

__m256 kernel256_0 = _mm256_set1_ps(kernel[0]);

__m256 kernel256_1 = _mm256_set1_ps(kernel[1]);

__m256 kernel256_2 = _mm256_set1_ps(kernel[2]);

__m256 kernel256_3 = _mm256_set1_ps(kernel[3]);

__m256 kernel256_4 = _mm256_set1_ps(kernel[4]);

__m128 kernel128_0 = _mm_set1_ps(kernel[0]);

__m128 kernel128_1 = _mm_set1_ps(kernel[1]);

__m128 kernel128_2 = _mm_set1_ps(kernel[2]);

__m128 kernel128_3 = _mm_set1_ps(kernel[3]);

__m128 kernel128_4 = _mm_set1_ps(kernel[4]);

indx_t i = ks2;

while (i < num_pts - ks2)

{

indx_t j = i + ks2;

if ((i + num_simd_elements) <= num_pts - ks2)

{

__m512 x_vals = _mm512_loadu_ps(&x[j]);

__m512 y_vals = _mm512_mul_ps(x_vals, kernel512_0);

x_vals = _mm512_loadu_ps(&x[j - 1]);

y_vals = _mm512_fmadd_ps(x_vals, kernel512_1, y_vals);

x_vals = _mm512_loadu_ps(&x[j - 2]);

y_vals = _mm512_fmadd_ps(x_vals, kernel512_2, y_vals);

x_vals = _mm512_loadu_ps(&x[j - 3]);

```markdown
y_vals = `_mm512_fmadd_ps(x_vals, kernel512_3, y_vals)`;

x_vals = `_mm512_loadu_ps(&x[j - 4])`;

y_vals = `_mm512_fmadd_ps(x_vals, kernel512_4, y_vals)`;

`_mm512_storeu_ps(&y[i], y_vals)`;

i += `num_simd_elements`;

}

else if ((i + `num_simd_elements2`) <= `num_pts` - `ks2`)

{

`__m256` x_vals = `_mm256_loadu_ps(&x[j])`;

`__m256` y_vals = `_mm256_mul_ps(x_vals, kernel256_0)`;

x_vals = `_mm256_loadu_ps(&x[j - 1])`;

y_vals = `_mm256_fmadd_ps(x_vals, kernel256_1, y_vals)`;

x_vals = `_mm256_loadu_ps(&x[j - 2])`;

y_vals = `_mm256_fmadd_ps(x_vals, kernel256_2, y_vals)`;

x_vals = `_mm256_loadu_ps(&x[j - 3])`;

y_vals = `_mm256_fmadd_ps(x_vals, kernel256_3, y_vals)`;

x_vals = `_mm256_loadu_ps(&x[j - 4])`;

y_vals = `_mm256_fmadd_ps(x_vals, kernel256_4, y_vals)`;

`_mm256_storeu_ps(&y[i], y_vals)`;

i += `num_simd_elements2`;

}

else if ((i + `num_simd_elements3`) <= `num_pts` - `ks2`)

{

`__m128` x_vals = `_mm_loadu_ps(&x[j])`;

`__m128` y_vals = `_mm_mul_ps(x_vals, kernel128_0)`;

x_vals = `_mm_loadu_ps(&x[j - 1])`;

y_vals = `_mm_fmadd_ps(x_vals, kernel128_1, y_vals)`;

x_vals = `_mm_loadu_ps(&x[j - 2])`;

y_vals = `_mm_fmadd_ps(x_vals, kernel128_2, y_vals)`;

x_vals = `_mm_loadu_ps(&x[j - 3])`;

y_vals = `_mm_fmadd_ps(x_vals, kernel128_3, y_vals)`;

x_vals = `_mm_loadu_ps(&x[j - 4])`;

y_vals = `_mm_fmadd_ps(x_vals, kernel128_4, y_vals)`;

`_mm_storeu_ps(&y[i], y_vals)`;

i += `num_simd_elements3`;

}

else

{

`__m128` x_val = `_mm_load_ss(&x[j])`;

`__m128` y_val = `_mm_mul_ss(x_val, kernel128_0)`;

x_val = `_mm_load_ss(&x[j - 1])`;

y_val = `_mm_fmadd_ss(x_val, kernel128_1, y_val)`;

x_val = `_mm_load_ss(&x[j - 2])`;

y_val = `_mm_fmadd_ss(x_val, kernel128_2, y_val)`;

x_val = `_mm_load_ss(&x[j - 3])`;

y_val = `_mm_fmadd_ss(x_val, kernel128_3, y_val)`;

x_val = `_mm_load_ss(&x[j - 4])`;

y_val = `_mm_fmadd_ss(x_val, kernel128_4, y_val)`;

`_mm_store_ss(&y[i], y_val)`;

i += 1;

}

}

}

清单 8-8

示例 Ch08_08

清单 8-8 中的第一个函数 `Convolve1D_F32_Cpp()` 使用标准 C++ 语句实现了一维离散卷积。该函数与你在源代码示例 Ch06_01 中看到的函数完全相同，此处再次包含它用于基准测试目的。清单 8-8 中的下一个函数名为 `Convolve1D_F32_Iavx512()`，它使用 AVX-512 C++ SIMD 内联函数实现了一维离散卷积。该函数类似于源代码示例 Ch06_01 中介绍的 `Convolve1D_F32_Iavx2()` 函数。主要区别在于 `Convolve1D_F32_Iavx512()` 在 while 循环顶部附近包含一个额外的代码块，该代码块使用 `__m512` 数据类型和以下 C++ SIMD 内联函数处理信号元素 `y[i:i+15]`：`_mm512_loadu_ps()`、`_mm512_set1_ps()`、`_mm512_fmadd_ps()` 和 `_mm512_storeu_ps()`。while 循环中的其他代码块使用 C++ SIMD 内联函数和数据类型处理信号元素 `y[i:i+7]`、`y[i:i+3]` 或 `y[i]`，就像示例 Ch06_01 中的函数 `Convolve1D_F32_Iavx2()` 所做的那样。

在清单 8-8 中，`Convolve1D_F32_Iavx512()` 之后是函数 `Convolve1DKs5_F32_Iavx512()`。该函数使用 AVX-512 实现一维离散卷积，并针对五元素卷积核进行了优化。回顾第 6 章的讨论，许多现实世界的信号处理应用经常使用尺寸优化的卷积函数，因为它们通常比可变宽度的对应函数更快。请注意，`Convolve1DKs5_F32_Iavx512()` 中的代码与 Ch06_01 中的函数 `Convolve1DKs5_F32_Iavx2()` 之间的主要修改在于，前者在 while 循环顶部附近包含一个代码块，该代码块使用 `_m512` 数据类型和 AVX-512 C++ SIMD 内联函数处理信号元素 `y[i:i+15]`。

源代码示例 Ch08_08 表明，将一个 AVX2 计算函数移植到能够利用 AVX-512 额外计算资源的函数通常是一项直接的编程练习。以下是源代码示例 Ch08_08 的结果：

`Executing Convolve1D_F32()`

`Results saved to file Ch08_08_Convolve1D_F32_Results_LITHIUM.csv`

`Running benchmark function Convolve1D_F32_bm - please wait`

`Benchmark times saved to file Ch08_08_Convolve1D_F32_bm_LITHIUM.csv`

表 8-4 显示了源代码示例 Ch08_08 的一些基准测试时间测量结果。这些测量使用了包含 1,000,000 个元素的输入信号数组和一个五元素卷积核。

表 8-4 一维离散卷积（单精度）执行时间（微秒）

| CPU | `Convolve1D_F32_Cpp()` | `Convolve1D_F32_Iavx512()` | `Convolve1DKs5_F32_Iavx512` |
| --- | --- | --- | --- |
| Intel Core i5-11600K | 2268 | 242 | 200 |

### 二维卷积

本章的最后一个源代码示例 Ch08_09 演示了如何使用 AVX-512 C++ SIMD 内联函数计算二维离散卷积。此示例是源代码示例 Ch06_04 的修改版本，后者使用两个一维离散卷积执行二维离散卷积。清单 8-9 显示了示例 Ch08_09 的计算代码。在检查清单 8-9 中的代码之前，你可能希望回顾一下清单 6-4 中显示的结构体 `CD_1Dx2` 的定义，因为示例 Ch08_09 中使用了相同的结构体。

```cpp
//------------------------------------------------
//               Ch08_09_fcpp.cpp
//------------------------------------------------
#include <cstdio>
#include <cstring>
#include "Ch08_09.h"
#include "MiscTypes.h"

void Convolve1Dx2_F32_Cpp(CD_1Dx2& cd)
{
    if (!CheckArgs1Dx2(cd))
        throw std::runtime_error("Convolve1Dx2_F32_Cpp() - CheckArgs failed");

    indx_t ks = (indx_t)cd.m_KernelSize;
    indx_t ks2 = ks / 2;
```

[indx_t im_h = cd.m_ImH; indx_t im_w = cd.m_ImW; const std::vector& im_src = cd.m_ImSrc; std::vector& im_des = cd.m_ImDes; std::vector& im_tmp = cd.m_ImTmp; const std::vector& im_ker_x = cd.m_Kernel1Dx; const std::vector& im_ker_y = cd.m_Kernel1Dy; // Perform 1D convolution (X) for (indx_t i = ks2; i & im_src = cd.m_ImSrc; std::vector& im_des = cd.m_ImDes; std::vector& im_tmp = cd.m_ImTmp; const std::vector& im_ker_x = cd.m_Kernel1Dx; const std::vector& im_ker_y = cd.m_Kernel1Dy; const indx_t num_simd_elements = 16; const indx_t num_simd_elements2 = 8; const indx_t num_simd_elements3 = 4; // Perform 1D convolution (X) for (indx_t i = ks2; i < im_h - ks2; i++) { indx_t j = ks2; while (j < im_w - ks2) { if (j + num_simd_elements <= im_w - ks2) { __m512 im_tmp_vals = _mm512_setzero_ps(); for (indx_t k = -ks2; k <= ks2; k++) { __m512 im_src_vals = _mm512_loadu_ps(&im_src[i * im_w + j - k]); __m512 im_ker_vals = _mm512_set1_ps(im_ker_x[k + ks2]); im_tmp_vals = _mm512_fmadd_ps(im_src_vals, im_ker_vals, im_tmp_vals); } _mm512_storeu_ps(&im_tmp[i * im_w + j], im_tmp_vals); j += num_simd_elements; } else if (j + num_simd_elements2 <= im_w - ks2) { __m256 im_tmp_vals = _mm256_setzero_ps(); for (indx_t k = -ks2; k <= ks2; k++) { __m256 im_src_vals = _mm256_loadu_ps(&im_src[i * im_w + j - k]); __m256 im_ker_vals = _mm256_set1_ps(im_ker_x[k + ks2]); im_tmp_vals = _mm256_fmadd_ps(im_src_vals, im_ker_vals, im_tmp_vals); } _mm256_storeu_ps(&im_tmp[i * im_w + j], im_tmp_vals); j += num_simd_elements2; } else if (j + num_simd_elements3 <= im_w - ks2) { __m128 im_tmp_vals = _mm_setzero_ps(); for (indx_t k = -ks2; k <= ks2; k++) { __m128 im_src_vals = _mm_loadu_ps(&im_src[i * im_w + j - k]); __m128 im_ker_vals = _mm_set1_ps(im_ker_x[k + ks2]); im_tmp_vals = _mm_fmadd_ps(im_src_vals, im_ker_vals, im_tmp_vals); } _mm_storeu_ps(&im_tmp[i * im_w + j], im_tmp_vals); j += num_simd_elements3; } else { __m128 im_tmp_vals = _mm_setzero_ps(); for (indx_t k = -ks2; k <= ks2; k++) { __m128 im_src_vals = _mm_load_ss(&im_src[i * im_w + j - k]); __m128 im_ker_vals = _mm_load_ss(&im_ker_x[k + ks2]); im_tmp_vals = _mm_fmadd_ss(im_src_vals, im_ker_vals, im_tmp_vals); } _mm_store_ss(&im_tmp[i * im_w + j], im_tmp_vals); j += 1; } } } // Perform 1D convolution (Y) indx_t j = ks2; while (j < im_w - ks2) { if (j + num_simd_elements <= im_w - ks2) { for (indx_t i = ks2; i < im_h - ks2; i++) { __m512 im_des_vals = _mm512_setzero_ps(); for (indx_t k = -ks2; k <= ks2; k++) { __m512 im_tmp_vals = _mm512_loadu_ps(&im_tmp[(i - k) * im_w + j]); __m512 im_ker_vals = _mm512_set1_ps(im_ker_y[k + ks2]); im_des_vals = _mm512_fmadd_ps(im_tmp_vals, im_ker_vals, im_des_vals); } _mm512_storeu_ps(&im_des[i * im_w + j], im_des_vals); } j += num_simd_elements; } else if (j + num_simd_elements2 <= im_w - ks2) { for (indx_t i = ks2; i < im_h - ks2; i++) { __m256 im_des_vals = _mm256_setzero_ps(); for (indx_t k = -ks2; k <= ks2; k++) { __m256 im_tmp_vals = _mm256_loadu_ps(&im_tmp[(i - k) * im_w + j]); __m256 im_ker_vals = _mm256_set1_ps(im_ker_y[k + ks2]); im_des_vals = _mm256_fmadd_ps(im_tmp_vals, im_ker_vals, im_des_vals); } _mm256_storeu_ps(&im_des[i * im_w + j], im_des_vals); } j += num_simd_elements2; } else if (j + num_simd_elements3 <= im_w - ks2) { for (indx_t i = ks2; i < im_h - ks2; i++) { __m128 im_des_vals = _mm_setzero_ps(); for (indx_t k = -ks2; k <= ks2; k++) { __m128 im_tmp_vals = _mm_loadu_ps(&im_tmp[(i - k) * im_w + j]); __m128 im_ker_vals = _mm_set1_ps(im_ker_y[k + ks2]); im_des_vals = _mm_fmadd_ps(im_tmp_vals, im_ker_vals, im_des_vals); } _mm_storeu_ps(&im_des[i * im_w + j], im_des_vals); } j += num_simd_elements3; } else { for (indx_t i = ks2; i < im_h - ks2; i++) { __m128 im_des_vals = _mm_setzero_ps(); for (indx_t k = -ks2; k <= ks2; k++) { __m128 im_tmp_vals = _mm_load_ss(&im_tmp[(i - k) * im_w + j]);]

# 8.9 示例 Ch08_09

```c
__m128 im_ker_vals = _mm_load_ss(&im_ker_y[k + ks2]);

im_des_vals = _mm_fmadd_ss(im_tmp_vals, im_ker_vals,

im_des_vals);

}

_mm_store_ss(&im_des[i * im_w + j], im_des_vals);

}

j += 1;

}

}

}
```

文件`Ch08_09_fcpp.cpp`的源代码如清单8-9所示，虽然篇幅较长，但（希望）相对容易理解。代码以函数`Convolve1Dx2_F32_Cpp()`开头，该函数使用标准C++语句实现了二维离散卷积。此函数与你在源代码示例Ch06_04中研究过的函数完全相同，此处再次包含它用于基准测试。

清单8-9中还展示了SIMD计算函数`Convolve1Dx2_F32_Iavx512()`。该函数是`Convolve1Dx2_F32_Iavx2()`函数（参见清单6-4）的修改版本，它使用AVX-512 C++ SIMD内联函数执行二维离散卷积。在函数`Convolve1Dx2_F32_Iavx512()`中，请注意在x轴部分增加了一个额外的`if`块，该块使用`__m512`数据类型以及以下C++ SIMD内联函数处理图像像素：`_mm512_loadu_ps()`、`_mm512_set1_ps()`、`_mm512_fmadd_ps()`和`_mm512_storeu_ps()`。在`Convolve1Dx2_F32_Iavx512()`的y轴部分也添加了类似的`if`块。

源代码示例Ch08_09再次证明，稍加思考，通常可以相对容易地将使用AVX2的计算函数转换为利用AVX-512的函数。在开发使用AVX或AVX2执行计算的SIMD计算函数时，应始终牢记未来可能需要创建AVX-512变体。以下是源代码示例Ch08_09的结果：

```
Performing convolutions

Saving destination image files

rc:       true

num_diff: 0

Running benchmark function Convolve1Dx2_F32_bm - please wait

..................................................

Benchmark times saved to file Ch08_09_Convolve1Dx2_F32_bm_LITHIUM.csv
```

表8-5显示了源代码示例Ch08_09的一些基准测试时间测量结果。这些测量使用测试图像`ImageE.png`和一个执行低通滤波的9 × 9卷积核进行。

表8-5 二维离散卷积（单精度）执行时间（微秒）

| CPU | `Convolve1Dx2_F32_Cpp()` | `Convolve1Dx2_F32_Iavx512()` |
| --- | --- | --- |
| Intel Core i5-11600K | 14373 | 2065 |

## 总结

表8-6总结了本章介绍的C++ SIMD内联函数。该表还包含了常用的尺寸变体。对于表8-6中列出的大多数函数，也提供了执行合并（`_mask_`）掩码和归零（`_maskz_`）掩码的AVX-512 C++ SIMD内联函数，但表中未予显示。在进入下一章之前，你应该理解表8-6中每个函数所执行的SIMD算术计算或数据操作。

表8-6 第8章的C++ SIMD内联函数总结

| C++ SIMD函数名 | 描述 |
| --- | --- |
| `_mm256_insertf64x2` | 插入双精度元素 |
| `_mm512_abs_pd, _ps` | 打包浮点绝对值 |
| `_mm512_add_pd, _ps` | 打包浮点加法 |
| `_mm512_cmp_pd_mask, _ps_mask` | 打包浮点比较 |
| `_mm512_div_pd, _ps` | 打包浮点除法 |
| `_mm512_extractf32x4_ps, f32x8_ps` | 提取浮点元素 |
| `_mm512_fmadd_pd, ps` | 打包浮点融合乘加 |
| `_mm512_insertf64x2, f64x4` | 插入双精度元素 |
| `_mm512_load_epi8, _epi16, _epi32, _epi64` | 加载打包整数元素 |
| `_mm512_load_pd, _ps` | 加载（对齐）浮点元素 |
| `_mm512_loadu_pd, _ps` | 加载（未对齐）浮点元素 |
| `_mm512_max_pd, _ps` | 打包浮点最大值 |
| `_mm512_min_pd, _ps` | 打包浮点最小值 |
| `_mm512_permutexvar_pd, _ps` | 置换浮点元素 |
| `_mm512_reduce_add_pd, _ps` | 归约（求和）浮点元素 |
| `_mm512_set1_pd, _ps` | 将浮点值广播到所有元素 |
| `_mm512_setzero_pd, _ps` | 将浮点元素设置为零 |
| `_mm512_sqrt_pd, _ps` | 打包浮点平方根 |
| `_mm512_store_pd, _ps` | 存储（对齐）浮点元素 |
| `_mm512_storeu_pd, _ps` | 存储（未对齐）浮点元素 |
| `_mm512_stream_pd, _ps` | 存储（非临时）浮点元素 |
| `_mm512_sub_pd, _ps` | 打包浮点减法 |
| `_mm_stream_pd, _ps` | 存储（非临时）浮点元素 |

# 9. 补充C++ SIMD编程

在前八章中，你学习了关于AVX、AVX2和AVX-512的关键编程细节。你还了解了如何创建利用这些x86指令集扩展计算资源的SIMD计算函数。本章重点介绍补充性的x86 C++ SIMD编程主题。首先是一个源代码示例，演示了`cpuid`指令的使用，以及如何运用该指令来检测x86指令集扩展，例如AVX、AVX2和AVX-512。接着是一节内容，解释如何使用常见C++数学库例程的SIMD版本。

## 使用CPUID

本书中已多次提及，但值得再次强调：程序*绝不应*假设其宿主机处理器上存在特定的指令集扩展，如FMA、AVX、AVX2或AVX-512。为了确保软件与当前及未来的x86处理器兼容，程序应*始终*使用x86 `cpuid`指令（或等效的C++内联函数）来验证所需的x86指令集扩展是否可用。如果应用程序尝试执行不支持的x86-AVX指令，它将崩溃或被宿主机操作系统终止。除了x86指令集扩展，`cpuid`指令还可用于获取处理器的补充特性信息。本节的重点是使用`cpuid`来检测x86指令集扩展的存在以及一些基本的处理器特性。如果你有兴趣了解如何使用`cpuid`检测其他处理器特性，应查阅附录B中列出的AMD和Intel编程参考手册。

源代码示例Ch09_01演示了如何使用`cpuid`指令检测x86处理器指令集扩展。它还说明了如何使用`cpuid`获取有用的处理器特性信息，包括供应商名称、供应商品牌和缓存大小。清单9-1包含了示例Ch09_01源代码的主要C++数据结构和软件函数。该示例的完整源代码包含在软件下载包中。

```c
//------------------------------------------------
//               Cpuid__.h
//------------------------------------------------
#pragma once
#include <cstdint>

struct CpuidRegs
{
    uint32_t EAX;
    uint32_t EBX;
    uint32_t ECX;
    uint32_t EDX;
};

// Cpuid__.cpp
extern uint32_t Cpuid__(uint32_t r_eax, uint32_t r_ecx, CpuidRegs* r_out);
extern void Xgetbv__(uint32_t r_ecx, uint32_t* r_eax, uint32_t* r_edx);

//------------------------------------------------
//               Cpuid__.cpp
//------------------------------------------------
#include <cstdint>
#include <cstring>
#include <iostream>
#include "Cpuid__.h"

#if defined(_MSC_VER)
#include <intrin.h>
```

#elif defined (__GNUG__)

#include 

#include 

#else

#error 在 `Cpuid__.cpp` 中遇到未知目标平台

#endif

```cpp
uint32_t Cpuid__(uint32_t r_eax, uint32_t r_ecx, CpuidRegs* r_out)
{
#if defined(_MSC_VER)
    int cpuid_info[4];
    cpuid_info[0] = cpuid_info[1] = cpuid_info[2] = cpuid_info[3] = 0;
    __cpuidex(cpuid_info, r_eax, r_ecx);
#endif

#if defined (__GNUG__)
    uint32_t cpuid_info[4];
    cpuid_info[0] = cpuid_info[1] = cpuid_info[2] = cpuid_info[3] = 0;
    __get_cpuid_count(r_eax, r_ecx, &cpuid_info[0], &cpuid_info[1],
                      &cpuid_info[2], &cpuid_info[3]);
#endif

    r_out->EAX = cpuid_info[0];
    r_out->EBX = cpuid_info[1];
    r_out->ECX = cpuid_info[2];
    r_out->EDX = cpuid_info[3];

    uint32_t rc = cpuid_info[0] | cpuid_info[1] | cpuid_info[2] | cpuid_info[3];
    return rc;
}

void Xgetbv__(uint32_t r_ecx, uint32_t* r_eax, uint32_t* r_edx)
{
    uint64_t x = _xgetbv(r_ecx);
    *r_eax = (uint32_t)(x & 0xFFFFFFFF);
    *r_edx = (uint32_t)((x & 0xFFFFFFFF00000000) >> 32);
}
```

## CpuidInfo.h

#pragma once

#include 

#include 

#include 

#include `Cpuid__.h`

```cpp
class CpuidInfo
{
public:
    class CacheInfo
    {
    public:
        enum class Type
        {
            Unknown, Data, Instruction, Unified
        };

    private:
        uint32_t m_Level = 0;
        Type m_Type = Type::Unknown;
        uint32_t m_Size = 0;

    public:
        uint32_t GetLevel(void) const             { return m_Level; }
        uint32_t GetSize(void) const              { return m_Size; }
        Type GetType(void) const                  { return m_Type; }
        // 以下函数定义在 CacheInfo.cpp 中
        CacheInfo(uint32_t level, uint32_t type, uint32_t size);
        std::string GetTypeString(void) const;
    };

private:
    uint32_t m_MaxEax;                              // 基本 CPUID 的最大 EAX 值
    uint32_t m_MaxEaxExt;                           // 扩展 CPUID 的最大 EAX 值
    uint64_t m_FeatureFlags;                        // 处理器特性标志
    std::vector<CacheInfo> m_CacheInfo;  // 处理器缓存信息
    char m_VendorId[13];                            // 处理器厂商 ID 字符串
    char m_ProcessorBrand[49];                      // 处理器品牌字符串
    bool m_OsXsave;                                 // 操作系统是否允许应用程序使用 XSAVE
    bool m_OsAvxState;                              // 操作系统是否启用 AVX 状态
    bool m_OsAvx512State;                           // 操作系统是否启用 AVX-512 状态

    void Init(void);
    void InitProcessorBrand(void);
    void LoadInfo0(void);
    void LoadInfo1(void);
    void LoadInfo2(void);
    void LoadInfo3(void);
    void LoadInfo4(void);
    void LoadInfo5(void);

public:
    enum class FF : uint64_t
    {
        FXSR                = (uint64_t)1 << GetCacheInfo(void) const
    {
        return m_CacheInfo;
    }

    bool GetFF(FF flag) const
    {
        return (m_FeatureFlags & (uint64_t)flag) != 0;
    }

    std::string GetProcessorBrand(void) const   { return std::string(m_ProcessorBrand); }
    std::string GetProcessorVendor(void) const  { return std::string(m_VendorId); }

    void LoadInfo(void);
};
```

## Ch09_01.cpp

#include 

#include 

#include `CpuidInfo.h`

```cpp
static void DisplayProcessorInfo(const CpuidInfo& ci);
static void DisplayCacheInfo(const CpuidInfo& ci);
static void DisplayFeatureFlags(const CpuidInfo& ci);

int main()
{
    CpuidInfo ci;
    ci.LoadInfo();

    DisplayProcessorInfo(ci);
    DisplayCacheInfo(ci);
    DisplayFeatureFlags(ci);

    return 0;
}

static void DisplayProcessorInfo(const CpuidInfo& ci)
{
    const char nl = '\n';
    std::cout & cache_info = ci.GetCacheInfo();
    std::cout 

#include 

#include 

#include `CpuidInfo.h`
```

## CpuidInfo.cpp

```cpp
void CpuidInfo::LoadInfo(void)
{
    // 注意：必须先调用 LoadInfo0
    LoadInfo0();
    LoadInfo1();
    LoadInfo2();
    LoadInfo3();
    LoadInfo4();
    LoadInfo5();
}

void CpuidInfo::LoadInfo4(void)
{
    CpuidRegs r_eax01h;
    CpuidRegs r_eax07h;
    CpuidRegs r_eax07h_ecx01h;

    if (m_MaxEax > 1) & 0x03) == 0x03) ? true : false;

    if (m_OsAvxState)
    {
        // CPUID.(EAX=01H, ECX=00H):ECX.AVX[bit 28]
        if (r_eax01h.ECX & (0x1 > 5) & 0x07) == 0x07) ? true : false;

    if (m_OsAvx512State)
    {
```

// `CPUID.(EAX=07H, ECX=00H):EBX.AVX512F[bit 16]`

```
if (r_eax07h.EBX & (0x1 << 16))
{
    m_FeatureFlags |= (uint64_t)FF::AVX512F;
}
```

//

// 解码 `EBX` 标志

//

// `CPUID.(EAX=07H, ECX=00H):EBX.AVX512DQ[bit 17]`

```
if (r_eax07h.EBX & (0x1 << 17))
    m_FeatureFlags |= (uint64_t)FF::AVX512DQ;
```

// `CPUID.(EAX=07H, ECX=00H):EBX.AVX512_IFMA[bit 21]`

```
if (r_eax07h.EBX & (0x1 << 21))
    m_FeatureFlags |= (uint64_t)FF::AVX512_IFMA;
```

// `CPUID.(EAX=07H, ECX=00H):EBX.AVX512PF[bit 26]`

```
if (r_eax07h.EBX & (0x1 << 26))
    m_FeatureFlags |= (uint64_t)FF::AVX512PF;
```

// `CPUID.(EAX=07H, ECX=00H):EBX.AVX512ER[bit 27]`

```
if (r_eax07h.EBX & (0x1 << 27))
    m_FeatureFlags |= (uint64_t)FF::AVX512ER;
```

// `CPUID.(EAX=07H, ECX=00H):EBX.AVX512CD[bit 28]`

```
if (r_eax07h.EBX & (0x1 << 28))
    m_FeatureFlags |= (uint64_t)FF::AVX512CD;
```

// `CPUID.(EAX=07H, ECX=00H):EBX.AVX512BW[bit 30]`

```
if (r_eax07h.EBX & (0x1 << 30))
    m_FeatureFlags |= (uint64_t)FF::AVX512BW;
```

// `CPUID.(EAX=07H, ECX=00H):EBX.AVX512VL[bit 31]`

```
if (r_eax07h.EBX & (0x1 << 31))
    m_FeatureFlags |= (uint64_t)FF::AVX512VL;
```

//

// 解码 `ECX` 标志

//

// `CPUID.(EAX=07H, ECX=00H):ECX.AVX512_VBMI[bit 1]`

```
if (r_eax07h.ECX & (0x1 << 1))
    m_FeatureFlags |= (uint64_t)FF::AVX512_VBMI;
```

// `CPUID.(EAX=07H, ECX=00H):ECX.AVX512_VBMI2[bit 6]`

```
if (r_eax07h.ECX & (0x1 << 6))
    m_FeatureFlags |= (uint64_t)FF::AVX512_VBMI2;
```

// `CPUID.(EAX=07H, ECX=00H):ECX.AVX512_VNNI[bit 11]`

```
if (r_eax07h.ECX & (0x1 << 11))
    m_FeatureFlags |= (uint64_t)FF::AVX512_VNNI;
```

// `CPUID.(EAX=07H, ECX=00H):ECX.AVX512_BITALG[bit 12]`

```
if (r_eax07h.ECX & (0x1 << 12))
    m_FeatureFlags |= (uint64_t)FF::AVX512_BITALG;
```

// `CPUID.(EAX=07H, ECX=00H):ECX.AVX512_VPOPCNTDQ[bit 14]`

```
if (r_eax07h.ECX & (0x1 << 14))
    m_FeatureFlags |= (uint64_t)FF::AVX512_VPOPCNTDQ;
```

//

// 解码 `EDX` 标志

//

// `CPUID.(EAX=07H, ECX=00H):EDX.AVX512_4FMAPS[bit 2]`

```
if (r_eax07h.EDX & (0x1 << 2))
    m_FeatureFlags |= (uint64_t)FF::AVX512_4FMAPS;
```

// `CPUID.(EAX=07H, ECX=00H):EDX.AVX512_4VNNIW[bit 3]`

```
if (r_eax07h.EDX & (0x1 << 3))
    m_FeatureFlags |= (uint64_t)FF::AVX512_4VNNIW;
```

// `CPUID.(EAX=07H, ECX=00H):EDX.AVX512_VP2INTERSECT[bit 8]`

```
if (r_eax07h.EDX & (0x1 << 8))
    m_FeatureFlags |= (uint64_t)FF::AVX512_VP2INTERSECT;
```

// `CPUID.(EAX=07H, ECX=00H):EDX.AVX512_FP16[bit 23]`

```
if (r_eax07h.EDX & (0x1 << 23))
    m_FeatureFlags |= (uint64_t)FF::AVX512_FP16;
```

//

// 解码 `EAX` 标志（子叶 1）

//

// `CPUID.(EAX=07H, ECX=01H):EAX.AVX512_BF16[bit 5]`

```
if (r_eax07h_ecx01h.EAX & (0x1 << 5))
    m_FeatureFlags |= (uint64_t)FF::AVX512_BF16;
```

清单 9-1

示例 Ch09_01

# x86 `cpuid` 指令与源代码清单 9-1 解析

## 1. `cpuid` 指令基础说明
在查看清单 9-1 中的源代码之前，有必要先了解一些关于 x86 寄存器和 `cpuid` 指令用法的说明。寄存器是处理器内部用于存储数据的存储区域。大多数 x86 处理器指令在执行操作时，会使用一个或多个寄存器作为操作数。寄存器也可用于临时存储中间结果，而无需将其保存到内存中。

`cpuid` 指令使用四个名为 `EAX`、`EBX`、`ECX` 和 `EDX` 的 32 位宽 x86 寄存器来查询并返回处理器特性信息。你将在第 10 章中了解更多关于 x86 处理器寄存器的内容。

在使用 `cpuid` 指令之前，调用函数必须将一个“主叶”值加载到处理器的 `EAX` 寄存器中。该主叶值指定了 `cpuid` 指令应返回何种信息。该函数可能还需要在使用 `cpuid` 之前将一个“子叶”值加载到寄存器 `ECX` 中。`cpuid` 指令将其结果返回到 `EAX`、`EBX`、`ECX` 和 `EDX` 寄存器中。然后，调用函数必须解读这些寄存器中的值，以确定处理器特性或指令集的可用性。程序通常需要多次使用 `cpuid`。大多数程序通常在初始化期间执行 `cpuid` 指令，并将结果保存起来供后续使用。这样做的原因是 `cpuid` 是一条序列化指令。序列化指令会强制处理器在获取下一条指令之前，完成所有先前已获取指令的执行，并执行任何待处理的内存写入操作。换句话说，处理器执行一条 `cpuid` 指令需要花费较长时间。

## 2. 清单 9-1 文件结构解析

### 2.1 结构体 `CpuidRegs` 与文件 `Cpuid__.h`
清单 9-1 以一个名为 `CpuidRegs` 的简单 C++ 结构体的定义开始，该结构体位于文件 `Cpuid__.h` 中。此结构体包含四个名为 `EAX`、`EBX`、`ECX` 和 `EDX` 的 `uint32_t` 成员。源代码示例 `Ch09_01` 使用 `CpuidRegs` 结构体来保存 `cpuid` 指令的主叶和子叶值。它还使用 `CpuidRegs` 来获取并处理从 `cpuid` 返回的信息。

### 2.2 包装函数 `Cpuid__()` 与 `Xgetbv__()`
清单 9-1 中的下一个文件名为 `Cpuid__.cpp`。该文件中的第一个函数 `Cpuid__()` 是一个包装函数，它隐藏了 Windows 和 Linux 之间的实现差异。此函数使用 C++ 编译器预处理定义来选择使用哪个 `cpuid` 内联函数：`__cpuidex`（Windows）或 `__get_cpuid_count`（Linux）。

`Cpuid__.cpp` 中的另一个函数名为 `Xgetbv__()`。这是 x86 `xgetbv`（获取扩展控制寄存器值）指令的一个包装函数。函数 `Xgetbv__()` 从处理器获取状态信息，该信息指示主机操作系统是否已启用对 AVX、AVX2 或 AVX-512 的支持。

### 2.3 类 `CpuidInfo` 与文件 `CpuidInfo.h`
在清单 9-1 中，`Cpuid__.cpp` 之后是一个名为 `CpuidInfo.h` 的文件。该文件包含了类 `CpuidInfo` 的声明。类 `CpuidInfo` 以一个名为 `CacheInfo` 的子类的声明开始。顾名思义，`CpuidInfo::CacheInfo` 包含一个提供处理器片上内存缓存信息的公共接口。在 `CpuidInfo::CacheInfo` 声明之后是类 `CpuidInfo` 的私有数据成员。这些成员维护着由 `cpuid` 指令的多次执行所返回的数据。

类 `CpuidInfo` 还包含一个公共接口，程序可以使用该接口来获取由 `cpuid` 指令返回的信息。类型 `CpuidInfo::FF` 定义了应用程序中常用的 x86 指令集扩展的符号名称。请注意，公共函数 `CpuidInfo::GetFF()` 需要一个类型为 `CpuidInfo::FF` 的单个参数值。此函数返回一个 `bool` 值，表示主机处理器（和主机操作系统）是否支持指定的指令集扩展。类 `CpuidInfo` 还包含其他有用的公共成员函数。函数 `CpuidInfo::GetProcessorBrand()` 和 `CpuidInfo::GetProcessorVendor()` 返回报告处理器品牌和供应商信息的文本字符串。成员函数 `CpuidInfo::GetCacheInfo()` 获取有关处理器内存缓存的信息。最后，成员函数 `CpuidInfo::LoadInfo()` 执行一次性数据初始化任务。调用此函数会触发 `cpuid` 指令的多次执行。

### 2.4 主程序 `Ch09_01.cpp`
清单 9-1 中的下一个文件是 `Ch09_01.cpp`。该文件中的代码演示了如何正确使用类 `CpuidInfo`。函数 `main()` 首先实例化一个名为 `ci` 的 `CpuidInfo` 对象。随后调用的 `ci.LoadInfo()` 初始化了 `ci` 的私有数据成员。请注意，在调用类 `CpuidInfo` 的任何其他公共成员函数之前，必须先调用 `CpuidInfo::LoadInfo()`。一个程序通常只需要一个 `CpuidInfo` 实例，但也可以创建多个实例。在调用 `ci.LoadInfo()` 之后，函数 `main()` 调用了 `DisplayProcessorInfo()`、`DisplayCacheInfo()` 和 `DisplayFeatureFlags()`。这些函数将在执行 `CpuidInfo::LoadInfo()` 期间获取的处理器特性信息流式输出到 `std::cout`。

### 2.5 实现文件 `CpuidInfo.cpp` 与核心函数 `LoadInfo4()`
清单 9-1 中的最后一个文件是 `CpuidInfo.cpp`。该文件顶部附近是成员函数 `CpuidInfo::LoadInfo()` 的定义。回想一下，函数 `main()` 调用 `CpuidInfo::LoadInfo()` 来初始化 `CpuidInfo` 实例 `ci` 的私有成员。在其执行过程中，`CpuidInfo::LoadInfo()` 调用了六个私有成员函数，分别名为 `CpuidInfo::LoadInfo0()` 到 `CpuidInfo::LoadInfo5()`。这些函数执行前面描述的 `Cpuid__()` 和 `Xgetbv__()` 函数，以确定处理器对 `CpuidInfo::FF` 枚举的各种 x86 指令集扩展的支持情况。清单 9-1 仅展示了 `CpuidInfo::LoadInfo4()` 的源代码，该函数用于确定处理器对 FMA、AVX、AVX2、AVX-512 以及其他几个较新的 x86 指令集扩展的支持情况。由于篇幅较长，其他五个 `CpuidInfo::LoadInfoX()` 函数的源代码未在清单 9-1 中显示，但这些代码包含在下载的软件包中。

函数 `CpuidInfo::LoadInfo4()` 在执行开始时调用了三次 `Cpuid__()`。请注意，`Cpuid__()` 需要三个参数：一个主叶值、一个子叶值以及一个指向 `CpuidRegs` 结构体的指针。此处使用的特定主叶和子叶值指示 `Cpuid__()` 获取有助于检测 x86-AVX 指令集扩展的状态标志。AMD 和 Intel 编程参考手册包含了关于允许的 `cpuid` 指令主叶和子叶值的更多详细信息。

在执行三次 `Cpuid__()` 调用后，`CpuidInfo::LoadInfo4()` 会判断宿主操作系统是否允许应用程序使用 `xgetbv` 指令（或 `_xgetbv()` 内联函数），该指令在 `Xgetbv__()` 中使用。函数 `Xgetbv__()` 会在 `xgetbv_eax` 中设置状态标志，这些标志指示宿主操作系统是否已启用 AVX 和 AVX2 所需的内部处理器状态。如果 `m_OsAvxState` 为 `true`，函数 `CpuidInfo::LoadInfo4()` 会启动一系列暴力标志检查，以测试 AVX、AVX2、FMA 以及其他几种 x86 指令集扩展。请注意，每次成功的测试都会在 `CpuidInfo::m_FeatureFlags` 中设置一个状态标志，以指示特定 x86 指令集扩展的可用性。这些标志与 `CpuidInfo::GetFF()` 返回的标志相同。

如果 `m_OsAvxState` 为 `true`，`CpuidInfo::LoadInfo4()` 还会检查 `xgetbv_eax` 中的其他状态位，以确定宿主操作系统对 AVX-512 的支持。如果 `m_OsAvx512State` 为 `true`，`CpuidInfo::LoadInfo4()` 会启动另一系列暴力标志测试，以确定哪些 AVX-512 指令集扩展（见表 7-1）可用。这些测试也会更新 `CpuidInfo::m_FeatureFlags`，以指示处理器对特定 AVX-512 指令集扩展的支持。

## 3. 示例输出结果
以下是使用 Intel Core i7-8700K 和 Intel Core i5-11600K 获得的源代码示例 `Ch09_01` 的结果：
```
----- Processor Info  -----

Processor vendor: GenuineIntel

Processor brand:  Intel(R) Core(TM) i7-8700K CPU @ 3.70GHz

----- Cache Info  -----

Cache L1: 32 KB - Data

Cache L1: 32 KB - Instruction

Cache L2: 256 KB - Unified

Cache L3: 12288 KB - Unified
```

## Processor CPUID Feature Flags

```
FMA:                 1
AVX:                 1
AVX2:                1
AVX512F:             0
AVX512CD:            0
AVX512DQ:            0
AVX512BW:            0
AVX512VL:            0
AVX512_IFMA:         0
AVX512_VBMI:         0
AVX512_VNNI:         0
AVX512_VPOPCNTDQ:    0
AVX512_VBMI2:        0
AVX512_BITALG:       0
AVX512_BF16:         0
AVX512_VP2INTERSECT: 0
AVX512_FP16:         0
```

## Processor Info

```
Processor vendor: GenuineIntel
Processor brand:  11th Gen Intel(R) Core(TM) i5-11600K @ 3.90GHz
```

## Cache Info

```
Cache L1: 48 KB - Data
Cache L1: 32 KB - Instruction
Cache L2: 512 KB - Unified
Cache L3: 12288 KB - Unified
```

## Processor CPUID Feature Flags

```
FMA:                 1
AVX:                 1
AVX2:                1
AVX512F:             1
AVX512CD:            1
AVX512DQ:            1
AVX512BW:            1
AVX512VL:            1
AVX512_IFMA:         1
AVX512_VBMI:         1
AVX512_VNNI:         1
AVX512_VPOPCNTDQ:    1
AVX512_VBMI2:        1
AVX512_BITALG:       1
AVX512_BF16:         0
AVX512_VP2INTERSECT: 0
AVX512_FP16:         0
```

源代码示例 `Ch09_01` 演示了如何编写一个全面的 x86 指令集扩展检测类。可以提取此示例中的代码片段，以创建一个功能精简的 x86 指令集检测类（例如，仅检测 `AVX`、`AVX2` 和 `FMA`）。最后，还应注意，许多 `AVX-512` 指令（及其对应的 C++ SIMD 内联函数）仅在宿主处理器支持多个 `AVX-512` 指令集扩展时才能使用。例如，`AVX-512` C++ SIMD 内联函数 `_mm256_mask_sub_epi16()` 仅能在支持 `AVX512F`、`AVX512BW` 和 `AVX512VL` 的处理器上执行。为克服必须测试多个 `AVX-512` 指令集扩展的不便，一种编程策略是创建一个单一的应用程序级状态标志，将任何所需的 `AVX-512` 指令集扩展状态标志逻辑与（AND）成一个布尔变量。附录 B 中列出的 Intel 编程参考手册包含有关此主题的更多信息。附录 B 还包含一个开源库列表，您可以使用这些库来确定 x86 处理器指令集的可用性。

## 短向量数学库

许多面向数值计算的算法使用标准的 C++ 数学库例程，例如 `exp()`、`log()`、`log10()`、`pow()`、`sin()`、`cos()` 和 `tan()`。这些函数使用标量单精度或双精度浮点值执行计算。短向量数学库（`SVML`）最初由 Intel 为其 C/C++ 编译器开发，包含了大多数标准 C++ 数学库例程的 SIMD 版本。`SVML` 函数也可用于使用 Visual Studio 2019 或更高版本开发的应用程序中。在本节中，您将学习如何编写一些利用 `SVML` 的 SIMD 计算函数。第一个示例演示如何将矩形坐标数组转换为极坐标。接下来是一个示例，该示例使用患者身高和体重数组计算体表面积。

### 矩形坐标到极坐标

二维平面上的一个点可以使用有序的 `(x, y)` 对唯一指定。`x` 和 `y` 值表示到原点的有符号距离，原点位于两条垂直轴的交点。有序的 `(x, y)` 对称为矩形（或笛卡尔）坐标。二维平面上的一个点也可以使用半径向量 `r` 和角度 `θ` 唯一指定，如图 9-1 所示。有序的 `(r, θ)` 对称为极坐标。

![](img/519226_1_En_9_Fig1_HTML.png)

图 9-1

使用矩形坐标和极坐标指定点

可以使用以下公式将矩形坐标转换为极坐标：

![$$ r=\sqrt{x²+{y}²} $$](img/519226_1_En_9_Chapter_TeX_Equa.png)

![$$ \theta = atan2\left(\frac{y}{x}\right)\ \mathrm{where}\ \theta =\left[-\pi, \pi \right] $$](images/519226_1_En_9_Chapter/519226_1_En_9_Chapter_TeX_Equb.png)

可以使用以下公式将极坐标转换为矩形坐标：

![$$ x=r\cos \theta $$](img/519226_1_En_9_Chapter_TeX_Equc.png)

![$$ y=r\sin \theta $$](img/519226_1_En_9_Chapter_TeX_Equd.png)

清单 `9-2` 显示了示例 `Ch09_02` 的源代码。此示例演示了如何使用多个 `SVML` 函数将矩形坐标数组转换为极坐标数组，反之亦然。

```cpp
//------------------------------------------------
//               Ch09_02.h
//------------------------------------------------
#pragma once
#include 

// Ch09_02_fcpp.cpp
extern void ConvertRectToPolarF32_Cpp(std::vector& r, std::vector& a,
const std::vector& x, const std::vector& y);
extern void ConvertRectToPolarF32_Iavx(std::vector& r, std::vector& a,
const std::vector& x, const std::vector& y);
extern void ConvertPolarToRectF32_Cpp(std::vector& x, std::vector& y,
const std::vector& r, const std::vector& a);
extern void ConvertPolarToRectF32_Iavx(std::vector& x, std::vector& y, const std::vector& r, const std::vector& a);

// Ch09_02_misc.cpp
extern bool CheckArgs(const std::vector& v1, const std::vector& v2,
const std::vector& v3, const std::vector& v4);
extern bool CompareResults(const std::vector& v1,
const std::vector& v2);
extern void FillVectorsRect(std::vector& x, std::vector& y);
extern void FillVectorsPolar(std::vector& r, std::vector& a);

//------------------------------------------------
//               Ch09_02_misc.cpp
//------------------------------------------------
#include 
#include 
#include 
#include "Ch09_02.h"
#include "MT.h"

bool CheckArgs(const std::vector& v1, const std::vector& v2,
const std::vector& v3, const std::vector& v4)
{
    size_t n = v1.size();
```

# Ch09_02 代码文档

```cpp
return (n == v2.size() && n == v3.size() && n == v4.size());

}

bool CompareResults(const std::vector& v1, const std::vector& v2)
{
    float epsilon = 1.0e-4f;

    if (v1.size() != v2.size())
        return false;

    size_t n = v1.size();

    for (size_t i = 0; i < n; i++)
    {
        if (fabs(v1[i] - v2[i]) > epsilon)
            return false;
    }

    return true;
}

void FillVectorsRect(std::vector& x, std::vector& y)
{
    if (x.size() != y.size())
        throw std::runtime_error("FillVectorsRect() - 向量尺寸不匹配");

    const int rng_min = -25;
    const int rng_max =  25;
    const unsigned int rng_seed_x = 699;
    const unsigned int rng_seed_y = 701;

    MT::FillArray(x.data(), x.size(), rng_min, rng_max, rng_seed_x, true);
    MT::FillArray(y.data(), y.size(), rng_min, rng_max, rng_seed_y, true);
}

void FillVectorsPolar(std::vector& r, std::vector& a)
{
    if (r.size() != a.size())
        throw std::runtime_error("FillVectorsPolar() - 向量尺寸不匹配");

    const int rng_min_r = 1;
    const int rng_max_r =  50;
    const int rng_min_a = -359;
    const int rng_max_a =  359;
    const unsigned int rng_seed_r = 703;
    const unsigned int rng_seed_a = 707;

    MT::FillArray(r.data(), r.size(), rng_min_r, rng_max_r, rng_seed_r, true);
    MT::FillArray(a.data(), a.size(), rng_min_a, rng_max_a, rng_seed_a, true);
}
```

## Ch09_02.cpp

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <stdexcept>
#include <iomanip>

#include "Ch09_02.h"

static void ConvertRectToPolar(void);
static void ConvertPolarToRect(void);

int main()
{
    try
    {
        ConvertRectToPolar();
        ConvertPolarToRect();
    }
    catch (std::exception& ex)
    {
        std::cout << ex.what() << '\n';
    }

    return 0;
}

static void ConvertRectToPolar(void)
{
    std::cout << "\n--- ConvertRectToPolar ---\n";

    size_t n = 10;
    std::vector<float> x(n), y(n);
    std::vector<float> r1(n), a1(n);
    std::vector<float> r2(n), a2(n);

    FillVectorsRect(x, y);

    ConvertRectToPolarF32_Cpp(r1, a1, x, y);
    ConvertRectToPolarF32_Iavx(r2, a2, x, y);

    size_t w = 10;
    std::cout << std::fixed << std::setprecision(4);

    std::cout << "    x: ";
    for (size_t i = 0; i < n; i++)
        std::cout << std::setw(w) << x[i];
    std::cout << '\n';

    std::cout << "    y: ";
    for (size_t i = 0; i < n; i++)
        std::cout << std::setw(w) << y[i];
    std::cout << '\n';

    std::cout << "   r1: ";
    for (size_t i = 0; i < n; i++)
        std::cout << std::setw(w) << r1[i];
    std::cout << '\n';

    std::cout << "   a1: ";
    for (size_t i = 0; i < n; i++)
        std::cout << std::setw(w) << a1[i];
    std::cout << '\n';

    std::cout << "   r2: ";
    for (size_t i = 0; i < n; i++)
        std::cout << std::setw(w) << r2[i];
    std::cout << '\n';

    std::cout << "   a2: ";
    for (size_t i = 0; i < n; i++)
        std::cout << std::setw(w) << a2[i];
    std::cout << '\n';

    bool b1 = CompareResults(r1, r2);
    bool b2 = CompareResults(a1, a2);

    std::cout << "Compare r1 == r2: " << std::boolalpha << b1 << '\n';
    std::cout << "Compare a1 == a2: " << std::boolalpha << b2 << '\n';
}

static void ConvertPolarToRect(void)
{
    std::cout << "\n--- ConvertPolarToRect ---\n";

    size_t n = 10;
    std::vector<float> r(n), a(n);
    std::vector<float> x1(n), y1(n);
    std::vector<float> x2(n), y2(n);

    FillVectorsPolar(r, a);

    ConvertPolarToRectF32_Cpp(x1, y1, r, a);
    ConvertPolarToRectF32_Iavx(x2, y2, r, a);

    size_t w = 10;
    std::cout << std::fixed << std::setprecision(4);

    std::cout << "    r: ";
    for (size_t i = 0; i < n; i++)
        std::cout << std::setw(w) << r[i];
    std::cout << '\n';

    std::cout << "    a: ";
    for (size_t i = 0; i < n; i++)
        std::cout << std::setw(w) << a[i];
    std::cout << '\n';

    std::cout << "   x1: ";
    for (size_t i = 0; i < n; i++)
        std::cout << std::setw(w) << x1[i];
    std::cout << '\n';

    std::cout << "   y1: ";
    for (size_t i = 0; i < n; i++)
        std::cout << std::setw(w) << y1[i];
    std::cout << '\n';

    std::cout << "   x2: ";
    for (size_t i = 0; i < n; i++)
        std::cout << std::setw(w) << x2[i];
    std::cout << '\n';

    std::cout << "   y2: ";
    for (size_t i = 0; i < n; i++)
        std::cout << std::setw(w) << y2[i];
    std::cout << '\n';

    bool b1 = CompareResults(x1, x2);
    bool b2 = CompareResults(y1, y2);

    std::cout << "Compare x1 == x2: " << std::boolalpha << b1 << '\n';
    std::cout << "Compare y1 == y2: " << std::boolalpha << b2 << '\n';
}
```

## Ch09_02.h

```cpp
// Ch09_02.h
#pragma once

#include <vector>

bool CheckArgs(const std::vector<float>& v1, const std::vector<float>& v2,
               const std::vector<float>& v3, const std::vector<float>& v4);

bool CompareResults(const std::vector<float>& v1, const std::vector<float>& v2);

void FillVectorsRect(std::vector<float>& x, std::vector<float>& y);
void FillVectorsPolar(std::vector<float>& r, std::vector<float>& a);

void ConvertRectToPolarF32_Cpp(std::vector<float>& r, std::vector<float>& a,
                               const std::vector<float>& x, const std::vector<float>& y);

void ConvertPolarToRectF32_Cpp(std::vector<float>& x, std::vector<float>& y,
                               const std::vector<float>& r, const std::vector<float>& a);

void ConvertRectToPolarF32_Iavx(std::vector<float>& r, std::vector<float>& a,
                                const std::vector<float>& x, const std::vector<float>& y);

void ConvertPolarToRectF32_Iavx(std::vector<float>& x, std::vector<float>& y,
                                const std::vector<float>& r, const std::vector<float>& a);
```

## SimdMath.h

```cpp
// SimdMath.h
#pragma once

#include <immintrin.h>
#include <cmath>

#if defined(_MSC_VER) && _MSC_VER >= 1921        // VS 2019 或更高版本
#include <cmath>
#include <svml.h>
#elif defined(__GNUG__)
#include <x86intrin.h>
#include <math.h>
#else
#error SimdMath.h 中未知的目标平台
#endif

inline __m256 atan2_f32x8(__m256 y, __m256 x)
{
#if _MSC_VER >= 1921
    return _mm256_atan2_ps(y, x);
#endif

#if defined(__GNUG__)
    __m256 atan2_vals;

    for (size_t i = 0; i < 8; i++)
    {
        float yf = y[i];
        float xf = x[i];
        atan2_vals[i] = std::atan2(yf, xf);
    }

    return atan2_vals;
#endif
}

inline __m256 cos_f32x8(__m256 x)
{
#if _MSC_VER >= 1921
    return _mm256_cos_ps(x);
#endif

#if defined(__GNUG__)
    __m256 cos_vals;

    for (size_t i = 0; i < 8; i++)
    {
        cos_vals[i] = std::cos(x[i]);
    }

    return cos_vals;
#endif
}

inline __m256d pow_f64x4(__m256d x, __m256d y)
{
#if _MSC_VER >= 1921
    return _mm256_pow_pd(x, y);
#endif

#if defined(__GNUG__)
    __m256d pow_vals;

    for (size_t i = 0; i < 4; i++)
    {
        pow_vals[i] = std::pow(x[i], y[i]);
    }

    return pow_vals;
#endif
}

inline __m256 sin_f32x8(__m256 x)
{
#if _MSC_VER >= 1921
    return _mm256_sin_ps(x);
#endif

#if defined(__GNUG__)
    __m256 sin_vals;

    for (size_t i = 0; i < 8; i++)
    {
        sin_vals[i] = std::sin(x[i]);
    }

    return sin_vals;
#endif
}
```

## Ch09_02.cpp (实现部分)

```cpp
// Ch09_02.cpp

#include <iostream>
#include <vector>
#include <cmath>
#include <stdexcept>
#include <iomanip>

#define _USE_MATH_DEFINES
#include <cmath>

#include "Ch09_02.h"
#include "SimdMath.h"

const float c_DegToRad = (float)(M_PI / 180.0);
const float c_RadToDeg = (float)(180.0 / M_PI);

void ConvertRectToPolarF32_Cpp(std::vector<float>& r, std::vector<float>& a,
                               const std::vector<float>& x, const std::vector<float>& y)
{
    if (!CheckArgs(r, a, x, y))
        throw std::runtime_error("ConvertRectToPolarF32_Cpp() - CheckArgs 失败");

    size_t n = r.size();

    for (size_t i = 0; i < n; i++)
    {
        float x1 = x[i];
        float y1 = y[i];
        r[i] = std::sqrt(x1 * x1 + y1 * y1);
        a[i] = std::atan2(y1, x1) * c_RadToDeg;
    }
}

void ConvertPolarToRectF32_Cpp(std::vector<float>& x, std::vector<float>& y,
                               const std::vector<float>& r, const std::vector<float>& a)
{
    if (!CheckArgs(x, y, r, a))
        throw std::runtime_error("ConvertPolarToRectF32_Cpp() - CheckArgs 失败");

    size_t n = x.size();

    for (size_t i = 0; i < n; i++)
    {
        float r1 = r[i];
        float a1 = a[i] * c_DegToRad;
        x[i] = r1 * std::cos(a1);
        y[i] = r1 * std::sin(a1);
    }
}

void ConvertRectToPolarF32_Iavx(std::vector<float>& r, std::vector<float>& a,
                                const std::vector<float>& x, const std::vector<float>& y)
{
    if (!CheckArgs(r, a, x, y))
        throw std::runtime_error("ConvertRectToPolarF32_Iavx() - CheckArgs 失败");

    size_t n = r.size();
    __m256 rad_to_deg = _mm256_set1_ps(c_RadToDeg);

    size_t i = 0;
    const size_t num_simd_elements = 8;

    for (; n - i >= num_simd_elements; i += num_simd_elements)
    {
        __m256 x_vals = _mm256_loadu_ps(&x[i]);
        __m256 y_vals = _mm256_loadu_ps(&y[i]);

        __m256 x_vals2 = _mm256_mul_ps(x_vals, x_vals);
        __m256 y_vals2 = _mm256_mul_ps(y_vals, y_vals);
        __m256 temp = _mm256_add_ps(x_vals2, y_vals2);
        __m256 r_vals = _mm256_sqrt_ps(temp);
        _mm256_storeu_ps(&r[i], r_vals);

        __m256 a_vals = atan2_f32x8(y_vals, x_vals);
        a_vals = _mm256_mul_ps(a_vals, rad_to_deg);
        _mm256_storeu_ps(&a[i], a_vals);
    }

    for (; i < n; i++)
    {
        r[i] = std::sqrt(x[i] * x[i] + y[i] * y[i]);
        a[i] = std::atan2(y[i], x[i]) * c_RadToDeg;
    }
}

void ConvertPolarToRectF32_Iavx(std::vector<float>& x, std::vector<float>& y,
                                const std::vector<float>& r, const std::vector<float>& a)
{
    if (!CheckArgs(x, y, r, a))
        throw std::runtime_error("ConvertPolarToRectF32_Iavx() - CheckArgs 失败");

    size_t n = x.size();
    __m256 deg_to_rad = _mm256_set1_ps(c_DegToRad);

    size_t i = 0;
    const size_t num_simd_elements = 8;

    for (; n - i >= num_simd_elements; i += num_simd_elements)
    {
        __m256 r_vals = _mm256_loadu_ps(&r[i]);
        __m256 a_vals = _mm256_loadu_ps(&a[i]);

        a_vals = _mm256_mul_ps(a_vals, deg_to_rad);
        __m256 cos_vals = cos_f32x8(a_vals);
        __m256 sin_vals = sin_f32x8(a_vals);

        __m256 x_vals = _mm256_mul_ps(r_vals, cos_vals);
        __m256 y_vals = _mm256_mul_ps(r_vals, sin_vals);

        _mm256_storeu_ps(&x[i], x_vals);
        _mm256_storeu_ps(&y[i], y_vals);
    }

    for (; i < n; i++)
    {
        float a1 = a[i] * c_DegToRad;
        x[i] = r[i] * std::cos(a1);
        y[i] = r[i] * std::sin(a1);
    }
}

bool CheckArgs(const std::vector<float>& v1, const std::vector<float>& v2,
               const std::vector<float>& v3, const std::vector<float>& v4)
{
    size_t n = v1.size();
    return (n == v2.size() && n == v3.size() && n == v4.size());
}

bool CompareResults(const std::vector<float>& v1, const std::vector<float>& v2)
{
    float epsilon = 1.0e-4f;

    if (v1.size() != v2.size())
        return false;

    size_t n = v1.size();

    for (size_t i = 0; i < n; i++)
    {
        if (fabs(v1[i] - v2[i]) > epsilon)
            return false;
    }

    return true;
}

void FillVectorsRect(std::vector<float>& x, std::vector<float>& y)
{
    if (x.size() != y.size())
        throw std::runtime_error("FillVectorsRect() - 向量尺寸不匹配");

    const int rng_min = -25;
    const int rng_max =  25;
    const unsigned int rng_seed_x = 699;
    const unsigned int rng_seed_y = 701;

    MT::FillArray(x.data(), x.size(), rng_min, rng_max, rng_seed_x, true);
    MT::FillArray(y.data(), y.size(), rng_min, rng_max, rng_seed_y, true);
}

void FillVectorsPolar(std::vector<float>& r, std::vector<float>& a)
{
    if (r.size() != a.size())
        throw std::runtime_error("FillVectorsPolar() - 向量尺寸不匹配");

    const int rng_min_r = 1;
    const int rng_max_r =  50;
    const int rng_min_a = -359;
    const int rng_max_a =  359;
    const unsigned int rng_seed_r = 703;
    const unsigned int rng_seed_a = 707;

    MT::FillArray(r.data(), r.size(), rng_min_r, rng_max_r, rng_seed_r, true);
    MT::FillArray(a.data(), a.size(), rng_min_a, rng_max_a, rng_seed_a, true);
}
```

# 清单 9-2

## 示例 Ch09_02

```cpp
__m256 a_vals_rad = atan2_f32x8(y_vals, x_vals);

__m256 a_vals_deg = _mm256_mul_ps(a_vals_rad, rad_to_deg);

_mm256_storeu_ps(&a[i], a_vals_deg);

}

for (; i & x, std::vector& y,

const std::vector& r, const std::vector& a)

{

if (!CheckArgs(x, y, r, a))

throw std::runtime_error("ConvertPolarToRectF32_Iavx() - CheckArgs 失败");

size_t n = x.size();

__m256 deg_to_rad = _mm256_set1_ps(c_DegToRad);

size_t i = 0;

const size_t num_simd_elements = 8;

for (; n - i >= num_simd_elements; i += num_simd_elements)

{

__m256 r_vals = _mm256_loadu_ps(&r[i]);

__m256 a_vals_deg = _mm256_loadu_ps(&a[i]);

__m256 a_vals_rad = _mm256_mul_ps(a_vals_deg, deg_to_rad);

__m256 x_vals_temp = cos_f32x8(a_vals_rad);

__m256 x_vals = _mm256_mul_ps(r_vals, x_vals_temp);

_mm256_storeu_ps(&x[i], x_vals);

__m256 y_vals_temp = sin_f32x8(a_vals_rad);

__m256 y_vals = _mm256_mul_ps(r_vals, y_vals_temp);

_mm256_storeu_ps(&y[i], y_vals);

}

for (; i < n; i++)

{

x[i] = r[i] * cos(a[i] * c_DegToRad);

y[i] = r[i] * sin(a[i] * c_DegToRad);

}

}
```

## 文件说明

清单 9-2 以文件`Ch09_02.h`开头。请注意，该文件中的函数声明使用了`std::vector<float>`类型的参数来处理各个坐标数组。清单 9-2 中的下一个文件`Ch09_02_misc.cpp`包含了一些执行参数检查和向量初始化的辅助函数。清单 9-2 中还展示了文件`Ch09_02.cpp`。该文件包含一个名为`ConvertRectToPolar()`的函数，用于执行测试用例的初始化。函数`ConvertRectToPolar()`还调用了 SIMD 直角坐标转极坐标的转换函数，并将结果输出到`std::cout`。与`ConvertRectToPolar()`对应的极坐标转直角坐标函数名为`ConvertPolarToRect()`，同样位于文件`Ch09_02.cpp`中。

清单 9-2 中的下一个文件`SimdMath.h`定义了几个内联函数，这些函数使用`__m256`或`__m256d`类型的 SIMD 参数执行常见的数学运算。请注意，该文件包含了一些预处理器定义，用于为 Visual C++和 GNU C++启用不同的代码块。Visual C++部分会调用 SVML 库函数，因为 Visual Studio 2019 及更高版本直接支持这些函数。GNU C++部分则用简单的 for 循环替代了 SVML 函数，因为 SVML 并未得到直接支持。如果你有兴趣在 GNU C++和 Linux 环境下使用 SVML，请参考附录 B 中列出的 Intel C++编译器和 GNU C++编译器参考资料。

清单 9-2 中的最后一个文件`Ch09_02_fcpp.cpp`以函数`ConvertRectToPolarF32_Cpp()`和`ConvertPolarToRectF32_Cpp()`的定义开头。这些函数使用标准 C++语句和数学库函数执行直角坐标与极坐标之间的转换。接下来的函数`ConvertRectToPolarF32_Iavx()`使用 AVX 和 C++ SIMD 内联函数执行直角坐标到极坐标的转换。在参数验证之后，`ConvertRectToPolarF32_Iavx()`使用`_mm256_set1_ps()`创建一个打包的常量`180.0 / M_PI`，用于弧度到角度的转换。`ConvertRectToPolarF32_Iavx()`中的第一个 for 循环使用了你已经见过的 C++ SIMD 内联函数。请注意其中使用了定义在`SimdMath.h`中的`atan2_f32x8()`函数。该函数计算八个极坐标角度分量。`ConvertRectToPolarF32_Iavx()`中的第二个 for 循环则使用标准 C++数学库函数处理任何剩余的坐标。

文件`Ch09_02_fcpp.cpp`中还包含了极坐标转直角坐标的转换函数`ConvertPolarToRectF32_Iavx()`。该函数的布局与`ConvertRectToPolarF32_Iavx()`类似。请注意，`ConvertPolarToRectF32_Iavx()`中的第一个 for 循环使用了同样定义在`SimdMath.h`中的 SIMD 数学函数`cos_f32x8()`和`sin_f32x8()`。务必记住，标准 C++数学库函数与其对应的 SVML 函数之间可能存在微小的数值差异。

## 运行结果

以下是源代码示例 Ch09_02 的运行结果：

```
----- Results for ConvertRectToPolar -----

0:   -1.0000,   13.0000 |   13.0384,    94.3987 |    13.0384,    94.3987

1:    5.0000,   -6.0000 |    7.8102,   -50.1944 |     7.8102,   -50.1944

2:   21.0000,   -6.0000 |   21.8403,   -15.9454 |    21.8403,   -15.9454

3:  -16.0000,   -4.0000 |   16.4924,  -165.9638 |    16.4924,  -165.9638

4:   11.0000,   20.0000 |   22.8254,    61.1892 |    22.8254,    61.1892

5:   22.0000,  -14.0000 |   26.0768,   -32.4712 |    26.0768,   -32.4712

6:   24.0000,   -2.0000 |   24.0832,    -4.7636 |    24.0832,    -4.7636

7:   -9.0000,   -5.0000 |   10.2956,  -150.9454 |    10.2956,  -150.9454

8:  -23.0000,    3.0000 |   23.1948,   172.5686 |    23.1948,   172.5686

9:   23.0000,   17.0000 |   28.6007,    36.4692 |    28.6007,    36.4692

10:   -2.0000,   -4.0000 |    4.4721,  -116.5650 |     4.4721,  -116.5650

11:   23.0000,   21.0000 |   31.1448,    42.3974 |    31.1448,    42.3974

12:   25.0000,  -17.0000 |   30.2324,   -34.2157 |    30.2324,   -34.2157

13:   -4.0000,  -12.0000 |   12.6491,  -108.4350 |    12.6491,  -108.4350

14:   21.0000,   -2.0000 |   21.0950,    -5.4403 |    21.0950,    -5.4403

15:   17.0000,   -7.0000 |   18.3848,   -22.3801 |    18.3848,   -22.3801

16:   -3.0000,  -19.0000 |   19.2354,   -98.9726 |    19.2354,   -98.9726

17:  -25.0000,   21.0000 |   32.6497,   139.9697 |    32.6497,   139.9697

18:    5.0000,   16.0000 |   16.7631,    72.6460 |    16.7631,    72.6460
```

# Results for `ConvertPolarToRect`

0: 43.0000, -64.0000 | 18.8500, -38.6481 | 18.8500, -38.6481

1: 22.0000, 194.0000 | -21.3465, -5.3223 | -21.3465, -5.3223

2: 11.0000, -81.0000 | 1.7208, -10.8646 | 1.7208, -10.8646

3: 47.0000, 149.0000 | -40.2869, 24.2068 | -40.2869, 24.2068

4: 34.0000, -217.0000 | -27.1536, 20.4617 | -27.1536, 20.4617

5: 8.0000, 194.0000 | -7.7624, -1.9354 | -7.7624, -1.9354

6: 12.0000, 158.0000 | -11.1262, 4.4953 | -11.1262, 4.4953

7: 11.0000, 90.0000 | -0.0000, 11.0000 | -0.0000, 11.0000

8: 46.0000, 111.0000 | -16.4849, 42.9447 | -16.4849, 42.9447

9: 34.0000, 92.0000 | -1.1866, 33.9793 | -1.1866, 33.9793

10: 14.0000, 84.0000 | 1.4634, 13.9233 | 1.4634, 13.9233

11: 17.0000, -37.0000 | 13.5768, -10.2309 | 13.5768, -10.2309

12: 26.0000, -61.0000 | 12.6050, -22.7401 | 12.6050, -22.7401

13: 14.0000, -76.0000 | 3.3869, -13.5841 | 3.3869, -13.5841

14: 27.0000, 197.0000 | -25.8202, -7.8940 | -25.8202, -7.8940

15: 3.0000, -36.0000 | 2.4271, -1.7634 | 2.4271, -1.7634

16: 5.0000, 196.0000 | -4.8063, -1.3782 | -4.8063, -1.3782

17: 40.0000, -149.0000 | -34.2867, -20.6015 | -34.2867, -20.6015

18: 27.0000, 354.0000 | 26.8521, -2.8223 | 26.8521, -2.8223

## 体表面积

医疗专业人员通常使用体表面积（`BSA`）来确定癌症患者的化疗剂量。

### 表 9-1 体表面积计算公式

| 方法 | 公式 |
| --- | --- |
| DuBois 和 DuBois | `BSA` = 0.007184 × `H`^(0.725) × `W`^(0.425) |
| Gehan 和 George | `BSA` = 0.0235 × `H`^(0.42246) × `W`^(0.51456) |
| Mosteller | ![$$ BSA=\sqrt{H\times W/3600} $$](img/519226_1_En_9_Chapter_TeX_IEq1.png) |

### 清单 9-3 示例 `Ch09_03` 的源代码

该示例使用 SIMD 算术运算以及双精度浮点型的身高和体重数组，实现了表 9-1 中列出的三个 `BSA` 公式。

```cpp
//------------------------------------------------
//               Ch09_03.h
//------------------------------------------------

#pragma once
#include <vector>

// Ch09_03_fcpp.cpp
extern void CalcBSA_F64_Cpp(std::vector<double>& bsa, const std::vector<double>& ht,
    const std::vector<double>& wt);
extern void CalcBSA_F64_Iavx(std::vector<double>& bsa, const std::vector<double>& ht,
    const std::vector<double>& wt);

// Ch09_03_misc.cpp
extern bool CheckArgs(const std::vector<double>& bsa,
    const std::vector<double>& ht, const std::vector<double>& wt);
extern bool CompareResults(const std::vector<double>& bsa1,
    const std::vector<double>& bsa2);
extern void FillHeightWeightVectors(std::vector<double>& ht,
    std::vector<double>& wt);

// Ch09_03_bm.cpp
void CalcBSA_bm(void);

//------------------------------------------------
//               Ch09_03_misc.cpp
//------------------------------------------------
#include <cmath>
#include <cstdio>
#include <cstdlib>
#include <vector>
#include "Ch09_03.h"
#include "MT.h"

bool CheckArgs(const std::vector<double>& bsa, const std::vector<double>& ht,
    const std::vector<double>& wt)
{
    if (ht.size() != wt.size())
        return false;
    if (bsa.size() != ht.size() * 3)
        return false;
    return true;
}

bool CompareResults(const std::vector<double>& bsa1,
    const std::vector<double>& bsa2)
{
    double epsilon = 1.0e-9;
    if (bsa1.size() != bsa2.size())
        return false;
    size_t n = bsa1.size();
    for (size_t i = 0; i < n; i++)
    {
        if (std::abs(bsa1[i] - bsa2[i]) > epsilon)
            return false;
    }
    return true;
}

void FillHeightWeightVectors(std::vector<double>& ht, std::vector<double>& wt)
{
    const int rng_min_ht = 140;             // cm
    const int rng_max_ht =  204;            // cm
    const int rng_min_wt = 40;              // kg
    const int rng_max_wt = 140;             // kg
    const unsigned int rng_seed_ht = 803;
    const unsigned int rng_seed_wt = 807;

    MT::FillArray(ht.data(), ht.size(), rng_min_ht, rng_max_ht, rng_seed_ht);
    MT::FillArray(wt.data(), wt.size(), rng_min_wt, rng_max_wt, rng_seed_wt);
}

//------------------------------------------------
//               Ch09_03.cpp
//------------------------------------------------
#include <cmath>
#include <cstdio>
#include <cstdlib>
#include <vector>
#include "Ch09_03.h"
```

# 示例 Ch09_03

## 代码清单 9-3

```cpp
static void CalcBSA(void);

int main()
{
    try
    {
        CalcBSA();
        CalcBSA_bm();
    }
    catch (std::exception& ex)
    {
        std::cout << ex.what() << std::endl;
        return 1;
    }

    size_t n = 11;
    std::vector<double> heights(n);
    std::vector<double> weights(n);
    std::vector<double> bsa1(n * 3);
    std::vector<double> bsa2(n * 3);

    FillHeightWeightVectors(heights, weights);
    CalcBSA_F64_Cpp(bsa1, heights, weights);
    CalcBSA_F64_Iavx(bsa2, heights, weights);

    size_t w = 8;
    std::cout << "\n----- Results for CalcBSA -----\n";
    std::cout << std::fixed << std::setprecision(4);
    std::cout << "ht(cm)  wt(kg)   CppAlg0  CppAlg1  CppAlg2   AvxAlg0  AvxAlg1  AvxAlg2\n";
    for (size_t i = 0; i < n; i++)
    {
        std::cout << i << ": " << std::setw(w) << heights[i]
                  << "  " << std::setw(w) << weights[i]
                  << " | " << std::setw(w) << bsa1[(n * 0) + i]
                  << "  " << std::setw(w) << bsa1[(n * 1) + i]
                  << "  " << std::setw(w) << bsa1[(n * 2) + i]
                  << " | " << std::setw(w) << bsa2[(n * 0) + i]
                  << "  " << std::setw(w) << bsa2[(n * 1) + i]
                  << "  " << std::setw(w) << bsa2[(n * 2) + i]
                  << "\n";
    }

    return 0;
}
```

## 实现文件

```cpp
#include <iostream>
#include <vector>
#include <stdexcept>
#include "Ch09_03.h"
#include "SimdMath.h"

void CalcBSA_F64_Cpp(std::vector<double>& bsa, const std::vector<double>& ht,
                      const std::vector<double>& wt)
{
    if (!CheckArgs(bsa, ht, wt))
        throw std::runtime_error("CalcBSA_F64_Cpp() - CheckArgs failed");

    size_t n = ht.size();

    for (size_t i = 0; i < n; i++)
    {
        bsa[(n * 0) + i] = 0.007184 * pow(ht[i], 0.725) * pow(wt[i], 0.425);
        bsa[(n * 1) + i] = 0.0235 * pow(ht[i], 0.42246) * pow(wt[i], 0.51456);
        bsa[(n * 2) + i] = sqrt(ht[i] * wt[i] / 3600.0);
    }
}

void CalcBSA_F64_Iavx(std::vector<double>& bsa, const std::vector<double>& ht,
                      const std::vector<double>& wt)
{
    if (!CheckArgs(bsa, ht, wt))
        throw std::runtime_error("CalcBSA_F64_Iavx() - CheckArgs failed");

    __m256d f64_0p007184 = _mm256_set1_pd(0.007184);
    __m256d f64_0p725 = _mm256_set1_pd(0.725);
    __m256d f64_0p425 = _mm256_set1_pd(0.425);
    __m256d f64_0p0235 = _mm256_set1_pd(0.0235);
    __m256d f64_0p42246 = _mm256_set1_pd(0.42246);
    __m256d f64_0p51456 = _mm256_set1_pd(0.51456);
    __m256d f64_3600p0 = _mm256_set1_pd(3600.0);

    size_t i = 0;
    size_t n = ht.size();
    const size_t num_simd_elements = 4;

    for (; n - i >= num_simd_elements; i += num_simd_elements)
    {
        __m256d ht_vals = _mm256_loadu_pd(&ht[i]);
        __m256d wt_vals = _mm256_loadu_pd(&wt[i]);

        __m256d temp1 = pow_f64x4(ht_vals, f64_0p725);
        __m256d temp2 = pow_f64x4(wt_vals, f64_0p425);
        __m256d temp3 = _mm256_mul_pd(temp1, temp2);
        __m256d bsa_vals = _mm256_mul_pd(f64_0p007184, temp3);
        _mm256_storeu_pd(&bsa[(n * 0) + i], bsa_vals);

        temp1 = pow_f64x4(ht_vals, f64_0p42246);
        temp2 = pow_f64x4(wt_vals, f64_0p51456);
        temp3 = _mm256_mul_pd(temp1, temp2);
        bsa_vals = _mm256_mul_pd(f64_0p0235, temp3);
        _mm256_storeu_pd(&bsa[(n * 1) + i], bsa_vals);

        temp1 = _mm256_mul_pd(ht_vals, wt_vals);
        temp2 = _mm256_div_pd(temp1, f64_3600p0);
        bsa_vals = _mm256_sqrt_pd(temp2);
        _mm256_storeu_pd(&bsa[(n * 2) + i], bsa_vals);
    }

    for (; i < n; i++)
    {
        bsa[(n * 0) + i] = 0.007184 * pow(ht[i], 0.725) * pow(wt[i], 0.425);
        bsa[(n * 1) + i] = 0.0235 * pow(ht[i], 0.42246) * pow(wt[i], 0.51456);
        bsa[(n * 2) + i] = sqrt(ht[i] * wt[i] / 3600.0);
    }
}
```

## 说明

代码清单 9-1 中的第一个文件 `Ch09_03.h` 包含了本例所需的函数声明。请注意，BSA 计算函数需要类型为 `std::vector<double>` 的数组来存储身高、体重和 BSA 值。文件 `Ch09_03_misc.cpp` 包含验证参数和初始化测试数据向量的函数。在函数 `CheckArgs()` 中，请注意数组 `bsa` 的大小必须是数组 `ht` 大小的三倍，因为所有三个 BSA 方程的结果都保存在 `bsa` 中。位于文件 `Ch09_03.cpp` 中的函数 `CalcBSA()` 负责分配测试数据向量、调用 BSA 计算函数并显示结果。

文件 `Ch09_03_fcpp.cpp` 中的第一个函数 `CalcBSA_F64_Cpp()` 使用标准 C++ 语句计算 BSA 值，此处包含它用于比较。函数 `CalcBSA_F64_Cpp()` 的 SIMD 对应版本名为 `CalcBSA_F64_Iavx()`。该函数在执行开始时，通过一系列 `_mm256_set1_pd()` 调用来初始化 BSA 方程中使用的常量的打包版本。在第一个 `for` 循环中，每次迭代都以两次调用 `_mm256_loadu_pd()` 开始，分别从数组 `ht` 和 `wt` 加载四对身高和体重值。接下来的三个代码块使用您已经见过的 C++ SIMD 内联函数计算表 9-1 中所示的方程。请注意，函数 `pow_f64x4()` 定义在头文件 `SimdMath.h` 中。在计算每个 BSA 方程之后，`CalcBSA_F64_Iavx()` 使用 C++ SIMD 内联函数 `_mm256_storeu_pd()` 将计算出的 BSA 值保存到数组 `bsa` 中。

## 输出

以下是源代码示例 `Ch09_03` 的输出：

```
----- Results for CalcBSA -----

ht(cm)  wt(kg)   CppAlg0  CppAlg1  CppAlg2   AvxAlg0  AvxAlg1  AvxAlg2

0: 151.00  116.00 |  2.0584   2.2588   2.2058 |  2.0584   2.2588   2.2058

1: 192.00  136.00 |  2.6213   2.7133   2.6932 |  2.6213   2.7133   2.6932

2: 175.00   84.00 |  1.9970   2.0362   2.0207 |  1.9970   2.0362   2.0207

3: 187.00   52.00 |  1.7090   1.6361   1.6435 |  1.7090   1.6361   1.6435

4: 165.00   51.00 |  1.5480   1.5364   1.5289 |  1.5480   1.5364   1.5289

5: 184.00   44.00 |  1.5734   1.4911   1.4996 |  1.5734   1.4911   1.4996

6: 145.00   59.00 |  1.4996   1.5681   1.5416 |  1.4996   1.5681   1.5416

7: 154.00   56.00 |  1.5321   1.5659   1.5478 |  1.5321   1.5659   1.5478

8: 154.00   59.00 |  1.5665   1.6085   1.5887 |  1.5665   1.6085   1.5887

9: 167.00  127.00 |  2.3012   2.4695   2.4272 |  2.3012   2.4695   2.4272

10: 142.00  119.00 |  1.9901   2.2301   2.1665 |  1.9901   2.2301   2.1665
```

```
11: 183.00   65.00 |  1.8498   1.8185   1.8177 |  1.8498   1.8185   1.8177
12: 186.00  132.00 |  2.5293   2.6364   2.6115 |  2.5293   2.6364   2.6115
13: 154.00  117.00 |  2.0955   2.2878   2.2372 |  2.0955   2.2878   2.2372
14: 185.00   85.00 |  2.0896   2.0973   2.0900 |  2.0896   2.0973   2.0900
15: 191.00  103.00 |  2.3204   2.3466   2.3377 |  2.3204   2.3466   2.3377
16: 148.00   97.00 |  1.8801   2.0428   1.9969 |  1.8801   2.0428   1.9969
17: 192.00   62.00 |  1.8773   1.8112   1.8184 |  1.8773   1.8112   1.8184
18: 198.00   93.00 |  2.2806   2.2606   2.2616 |  2.2806   2.2606   2.2616

Running benchmark function `CalcBSA_bm` - please wait

Benchmark times save to file `Ch09_03_CalcBSA_bm_OXYGEN4.csv`
```

表 9-2 展示了源代码示例 `Ch09_03` 的一些基准测试时间测量结果。

**表 9-2**

`CalcBSA` 执行时间（微秒），200,000 个身高和体重数据

| CPU | `CalcBSA_F64_Cpp()` | `CalcBSA_F64_Iavx()` |
| --- | --- | --- |
| Intel Core i7-8700K | 19628 | 3173 |
| Intel Core i5-11600K | 13347 | 2409 |

## 总结

在本章中，你学习了如何使用 `cpuid` 指令来确认 x86 处理器扩展（如 `AVX`、`AVX2` 和 `AVX-512`）的可用性。附录 B 中列出的 AMD 和 Intel 编程参考手册包含了关于正确使用 `cpuid` 指令的更多信息。强烈建议你在自己的程序中使用 `cpuid` 指令（或等效的 C++ 内联函数）之前，先查阅这些指南。

`SVML` 包含数百个函数，这些函数实现了常见 C++ 数学库例程的 `SIMD` 版本。它还包含许多其他有用的 `SIMD` 函数。你可以在 [`https://software.intel.com/sites/landingpage/IntrinsicsGuide/#!=undefined&techs=SVML`](https://software.intel.com/sites/landingpage/IntrinsicsGuide/%2523%2521%253Dundefined%2526techs%253DSVML) 获取有关 `SVML` 的更多信息。

# 10. x86-64 处理器架构

在前九章中，你学习了 `AVX`、`AVX2` 和 `AVX-512`。你还掌握了必要的编程技能，能够编写利用这些 x86 指令集扩展来显著加速各种算法性能的 C++ `SIMD` 函数。你即将阅读的本章开启了本书的下半部分，内容涵盖使用 x86-64 汇编语言进行 x86-`AVX` `SIMD` 编程。

与 C 和 C++ 等高级语言不同，软件开发人员在尝试编写任何汇编语言代码之前，必须了解目标处理器的关键架构细节。本章的目标是提供足够的架构信息，使你能够编写利用 `AVX`、`AVX2` 和 `AVX-512` 计算能力的 x86-64 汇编语言函数。本章首先用一节内容解释 x86 数据类型。接着用一节内容简要描述 x86-64 处理器的内部架构。最后三节涵盖 x86-64 指令操作数、内存寻址模式和条件码。

接下来九章的目标是教你如何使用 x86-64 汇编语言编写 x86-`AVX` `SIMD` 函数。鉴于 x86 平台的广度和历史传承，这是一个雄心勃勃的目标。为了使后续的解释和源代码示例专注于既定目标，我有意省略了一些通常在 x86 汇编语言编程书籍中会探讨的次要主题（例如，高级字符串处理、位操作指令和 x86 微架构）。你可以在我的早期著作《现代 x86 汇编语言编程，第二版》中阅读这些主题。你也可以查阅附录 B 中列出的 AMD 和 Intel 编程参考手册，以获取有关 x86 处理器架构和汇编语言编程细节的更多信息。

与前几章类似，本书的其余部分在解释这些技术独有的特性或指令时，会使用缩写 `AVX`、`AVX2` 和 `AVX-512`。术语 x86-`AVX` 用作所有三种指令集扩展共有的 `SIMD` 能力或资源的统称。表达式 x86-32 和 x86-64 表示 32 位和 64 位处理器或执行环境，而术语 x86 则同时适用于两者。本章及后续所有章节的其余讨论均假定你对 `SIMD` 原理有基本了解，并熟悉使用 C++ `SIMD` 内联函数进行 `AVX`、`AVX2` 和 `AVX-512` 编程。如果你觉得对这些主题的理解有所欠缺，建议在继续之前回顾本书前半部分的相关章节。

## 数据类型

使用 x86-64 汇编语言编写的函数可以使用多种数据类型。这些类型大多源自 x86 平台固有的一小组基本数据类型。程序员可以利用这些基本数据类型，使用有符号和无符号整数、单精度和双精度浮点值、文本字符串或 `SIMD` 操作数来执行算术和数据处理操作。本节其余部分将描述 x86-64 汇编语言函数中使用的 x86 数据类型。

### 基本数据类型

基本数据类型是处理器在程序执行期间操作的基本数据单元。x86-64 平台支持从 8 位（1 字节）到 128 位（16 字节）的基本数据类型。表 10-1 显示了这些类型及其典型用途。

**表 10-1**

基本数据类型

| 数据类型 | 大小（位） | 典型用途 |
| --- | --- | --- |
| 字节 | 8 | 字符、小整数 |
| 字 | 16 | 字符、整数 |
| 双字 | 32 | 整数、单精度浮点数 |
| 四字 | 64 | 整数、双精度浮点数、内存地址 |
| 双四字 | 128 | 整数、打包整数、打包浮点数 |

表 10-1 中所示的基本数据类型，其大小不出意外地使用了 2 的整数次幂。基本数据类型的位从右到左编号，使用 *0* 和 *size - 1* 分别标识最低有效位和最高有效位。大于单个字节的基本数据类型在内存中使用小端字节序存储。回顾第 1 章的讨论，小端字节序将多字节值的最低有效字节存储在最低的内存地址。图 10-1 说明了表 10-1 中所示基本数据类型使用的位编号和字节序方案。

![img/519226_1_En_10_Fig1_HTML.png](img/519226_1_En_10_Fig1_HTML.png)

**图 10-1**

x86-64 基本数据类型的位编号和字节序方案

当一个基本数据类型在内存中的地址是其字节大小的整数倍时，该数据类型在内存中正确对齐。例如，当一个双字存储在内存地址是 4 的整数倍的位置时，它就是正确对齐的。类似地，当一个四字存储在能被 8 整除的内存地址时，它就是正确对齐的。除非主机操作系统启用，否则 x86-64 处理器不要求基本数据类型在内存中正确对齐。然而，标准编程实践是尽可能正确对齐所有值，以避免处理器访问内存中未对齐的数据值时可能产生的性能损失。

### 数值数据类型

数值数据类型是一种基本的标量值，例如整数或浮点数。所有 x86 数值数据类型都使用上一节讨论的基本数据类型之一来表示。表 10-2 列出了有效的 x86-64 数值数据类型及其对应的 C++ 数据类型。x86-64 指令集支持使用 8 位、16 位、32 位和 64 位整数（包括有符号和无符号）进行算术和逻辑运算。它还支持使用标量单精度和双精度浮点值进行算术计算和数据操作。

**表 10-2**

X86-64 数值数据类型

| 类型 | 大小（位） | C++ 类型 | `<cstdint>` |
| --- | --- | --- | --- |
| 有符号整数 | 8 | `char` | `int8_t` |
| | 16 | `short` | `int16_t` |
| | 32 | `int, long` | `int32_t` |
| | 64 | `long, long long` | `int64_t` |
| 无符号整数 | 8 | `unsigned char` | `uint8_t` |
| | 16 | `unsigned short` | `uint16_t` |
| | 32 | `unsigned int, unsigned long` | `uint32_t` |
| | 64 | `unsigned long, unsigned long long` | `uint64_t` |
| 浮点数 | 32 | `float` | `n/a` |
| | 64 | `double` | `n/a` |

在表 10-2 中，请注意 C++ 的 `long` 和 `unsigned long` 的大小是可变的。64 位版本的 Linux 对 `long` 和 `unsigned long` 都使用 64 位宽的整数，而 64 位版本的 Windows 对这些类型则使用 32 位宽的整数。

### SIMD 数据类型

X86 `SIMD` 数据类型在第 1 章中进行了描述。如果你需要重新理解这些类型，可以参考该章节。

### 字符串

x86 字符串是一个连续的字节、字、双字或四字块。x86-64 指令集包含执行字符串比较、加载、移动、扫描和存储操作的指令。X86-64 字符串指令也可用于使用数组、位图或类似的连续块数据结构执行处理操作。例如，指令 `movsb`（从字符串移动数据到字符串）常用于将数据字节从一个缓冲区复制到另一个缓冲区，而指令 `stosb`（存储字符串）可用于将数组中的每个元素设置为零或其他常量值。

## 内部架构

从正在执行的应用程序的角度来看，x86-64 处理器的内部架构可以分为以下几个部分：

*   通用寄存器

*   指令指针

*   `RFLAGS` 寄存器

*   浮点与 `SIMD` 寄存器

*   `MXCSR` 寄存器

图 10-2 从应用程序（即最低特权级别）程序的角度说明了 x86-64 处理器的逻辑架构。本节剩余部分将更详细地描述此图中的组件。

![img/519226_1_En_10_Fig2_HTML.png](img/519226_1_En_10_Fig2_HTML.png)

**图 10-2**

X86-64 处理器内部架构

### 通用寄存器

所有 x86-64 处理器都包含 16 个 64 位宽的通用寄存器。函数使用这些寄存器来执行整数算术、按位逻辑运算、比较、地址计算和数据传输。函数也可以将临时结果存储在通用寄存器中，而不是保存到内存中。图 10-3 显示了完整的 x86-64 通用寄存器集及其操作数名称。

![img/519226_1_En_10_Fig3_HTML.png](img/519226_1_En_10_Fig3_HTML.png)

**图 10-3**

X86-64 通用寄存器

每个 64 位通用寄存器的低位双字、字和字节都是独立可访问的，可用于使用 32 位、16 位或 8 位宽的操作数执行操作。例如，函数可以分别使用寄存器 `EAX`、`EBX`、`ECX` 和 `EDX` 在 `RAX`、`RBX`、`RCX` 和 `RDX` 的低位双字中执行 32 位整数算术。类似地，寄存器 `AL`、`BL`、`CL` 和 `DL` 可用于在低位字节中执行 8 位计算。需要注意的是，Intel 编程参考手册对某些字节寄存器使用了不同的名称。本书使用与 Microsoft 64 位宏汇编器 (`MASM`) 相同的寄存器名称，以保持文本和源代码之间的一致性。图 10-3 中未显示传统的字节寄存器 `AH`、`BH`、`CH` 和 `DH`。这些寄存器分别别名为寄存器 `AX`、`BX`、`CX` 和 `DX` 的高位字节。

尽管它们被指定为通用寄存器，但 x86-64 指令集对其使用施加了一些显著的限制。一些指令要么要求使用特定寄存器作为操作数，要么隐式地使用它们。这是从 8086 继承而来的传统方案，表面上是为了提高代码密度。例如，`imul`（有符号整数乘法）指令的某些变体将计算出的乘积保存在 `RDX:RAX`、`EDX:EAX`、`DX:AX` 或 `AX` 中。这里使用的冒号表示法表示最终乘积存储在两个寄存器中，第一个寄存器保存最高有效位。`idiv`（有符号整数除法）要求将被除数加载到 `RDX:RAX`、`EDX:EAX`、`DX:AX` 或 `AX` 中。x86-64 字符串指令分别使用寄存器 `RSI` 和 `RDI` 作为源缓冲区和目标缓冲区；使用重复（或长度）计数的字符串指令必须将此值加载到寄存器 `RCX` 中。

处理器使用寄存器 `RSP` 来支持基于栈的操作，例如函数调用和返回。栈本身只是一个连续的内存块，由操作系统分配给进程或线程。程序可以使用栈来保存寄存器、传递函数参数和存储临时结果。寄存器 `RSP` 始终指向栈顶元素。栈的压入和弹出操作使用 64 位宽的操作数执行。这意味着栈的位置应始终在四字（8 字节）边界上对齐。一些 64 位运行时环境（例如，在 Windows 上运行的 Visual C++ 程序）将栈内存和 `RSP` 对齐到双四字（16 字节）边界，以提高加载或存储基于栈的 `SIMD` 值时的性能。

寄存器 `RBP` 经常用作帧指针，可以引用栈上的数据项或局部存储。如果函数不需要帧指针，则 `RBP` 可以用作通用寄存器。你将在第 11 章和第 12 章中了解更多关于栈和帧指针的信息。

### 指令指针

指令指针寄存器 `RIP` 包含下一条将要执行指令的逻辑地址。处理器在执行每条指令期间自动更新 `RIP` 中的值。在执行控制转移指令期间，`RIP` 也会被更新。例如，`call`（调用过程）指令在将程序控制权转移到指定地址之前，将 `RIP` 的内容压入栈中。`ret`（从过程返回）指令通过从栈中弹出最顶部的八个字节并将其加载到 `RIP` 寄存器中来转移程序控制权。

`jmp`（跳转）和 `jcc`（条件满足时跳转）指令也通过修改 `RIP` 的内容来转移程序控制权。与 `call` 和 `ret` 指令不同，x86-64 跳转指令的执行独立于栈。寄存器 `RIP` 也用于基于偏移量的操作数内存寻址，本章后面将对此进行说明。正在执行的函数无法直接访问寄存器 `RIP` 的内容。

### RFLAGS 寄存器

`RFLAGS` 是一个 64 位宽的寄存器，包含各种处理器控制和状态位。`RFLAGS` 中的大多数控制位由操作系统用于管理中断、限制 I/O 操作、支持程序调试以及处理虚拟操作。应用程序绝不应修改这些位。`RFLAGS` 中的状态位（或标志）报告算术、按位逻辑和比较操作的结果。表 10-3 总结了 `RFLAGS` 寄存器中每个控制和状态位的用途。

**表 10-3**

`RFLAGS` 寄存器

| 位位置 | 名称 | `RFLAGS` 符号 | 用途 |
| --- | --- | --- | --- |
| 0 | 进位标志 | `CF` | 状态 |
| 1 | 保留 | | 1 |
| 2 | 奇偶标志 | `PF` | 状态 |
| 3 | 保留 | | 0 |
| 4 | 辅助进位标志 | `AF` | 状态 |
| 5 | 保留 | | 0 |
| 6 | 零标志 | `ZF` | 状态 |
| 7 | 符号标志 | `SF` | 状态 |
| 8 | 陷阱标志 | `TF` | 系统 |
| 9 | 中断启用标志 | `IF` | 系统 |
| 10 | 方向标志 | `DF` | 控制 |
| 11 | 溢出标志 | `OF` | 状态 |
| 12 | I/O 特权级位 0 | `IOPL` | 系统 |
| 13 | I/O 特权级位 1 | `IOPL` | 系统 |
| 14 | 嵌套任务 | `NT` | 系统 |
| 15 | 保留 | | 0 |
| 16 | 恢复标志 | `RF` | 系统 |
| 17 | 虚拟 8086 模式 | `VM` | 系统 |
| 18 | 对齐检查 | `AC` | 系统 |
| 19 | 虚拟中断标志 | `VIF` | 系统 |
| 20 | 虚拟中断挂起 | `VIP` | 系统 |
| 21 | ID 标志 | `ID` | 系统 |
| 22–63 | 保留 | | 0 |

对于应用程序而言，`RFLAGS` 中最重要的状态位是以下标志：进位标志 (`RFLAGS.CF`)、溢出标志 (`RFLAGS.OF`)、奇偶标志 (`RFLAGS.PF`)、符号标志 (`RFLAGS.SF`) 和零标志 (`RFLAGS.ZF`)。某些算术指令在执行无符号整数算术时使用进位标志来表示溢出条件。一些循环和移位指令也使用它。溢出标志表示有符号整数运算的结果过小或过大。处理器设置奇偶标志以指示算术、比较或逻辑运算的最低有效字节是否包含偶数个“1”位（某些通信协议使用奇偶位来检测传输错误）。符号标志和零标志由算术和逻辑指令设置，以表示结果为负、零或正。

`RFLAGS` 包含一个称为方向标志 (`RFLAGS.DF`) 的控制位，x86 字符串指令会使用它。应用程序可以设置或清除方向标志，该标志定义了在执行字符串指令期间 `RDI` 和 `RSI` 寄存器的自动递增方向（0 = 从低地址到高地址，1 = 从高地址到低地址）。不应修改 `RFLAGS` 中的保留位，也不应对任何保留位的状态做出任何假设。

### 浮点和 SIMD 寄存器

支持 `AVX` 和 `AVX2` 的 X86-64 处理器包含 16 个 256 位宽的寄存器，命名为 `YMM0`–`YMM15`。每个 `YMM` 寄存器的低 128 位别名为 128 位宽的 `XMM` 寄存器，如图 10-4 所示。`YMM` 和 `XMM` 寄存器可用作大多数 `AVX` 和 `AVX2` 指令的操作数，以执行打包整数或打包浮点运算。

![img/519226_1_En_10_Fig4_HTML.png](img/519226_1_En_10_Fig4_HTML.png)

**图 10-4**

`AVX`/`AVX2` 寄存器组

`XMM` 寄存器组还支持标量浮点运算，包括基本算术、比较和类型转换。处理器使用 `XMM` 寄存器的低 32 位来执行标量单精度浮点运算，如图 10-5 所示。类似地，处理器使用 `XMM` 寄存器的低 64 位来执行标量双精度浮点运算。在执行标量浮点运算时，处理器不会直接操作 `XMM` 寄存器的高 96 位（单精度）或 64 位（双精度）。但是，某些 x86-`AVX` 标量浮点指令会修改目标操作数中的这些位。您将在第 12 章中了解更多相关信息。

![img/519226_1_En_10_Fig5_HTML.png](img/519226_1_En_10_Fig5_HTML.png)

**图 10-5**

`XMM` 寄存器中的标量浮点值

图 10-2 中未显示传统的 x87 浮点单元 (`FPU`)。x86-64 程序仍然可以使用 x87 `FPU` 来执行标量浮点算术。但是，在 x86-64 程序中通常不使用 x87 `FPU`，因为从代码效率的角度来看，使用 `XMM` 寄存器组执行标量浮点算术更高效。

`AVX-512` 将每个 `YMM` 寄存器的宽度从 256 位扩展到 512 位。这些 512 位宽的寄存器命名为 `ZMM0`–`ZMM15`。`AVX-512` 还增加了 16 个新的 `SIMD` 寄存器，命名为 `ZMM16`–`ZMM31`。这些新寄存器包括别名的 256 位宽 `YMM` 和 128 位宽 `XMM` 寄存器，如图 10-6 所示。图 10-6 中还显示了八个操作掩码寄存器。`AVX-512` 指令使用这些寄存器来执行合并掩码和零掩码。操作掩码寄存器也用于存储 `AVX-512` `SIMD` 比较操作的结果。您将在第 17 章和第 18 章中了解更多关于操作掩码寄存器的信息。

![img/519226_1_En_10_Fig6_HTML.png](img/519226_1_En_10_Fig6_HTML.png)

**图 10-6**

`AVX-512` 寄存器组

### MXCSR 寄存器

x86 处理器包含一个名为 `MXCSR` 的 32 位控制状态寄存器。该寄存器包含一系列控制标志，使程序能够配置浮点运算和异常的选项。它还包括一组状态标志，程序可以测试这些标志以检测浮点错误条件。表 10-4 描述了每个 `MXCSR` 位字段的用途。

**表 10-4**

`MXCSR` 寄存器位字段

| 位 | 符号 | 名称 | 描述 |
| --- | --- | --- | --- |
| 0 | `IE` | 无效操作标志 | 浮点无效操作错误标志 |
| 1 | `DE` | 非规格化标志 | 浮点非规格化错误标志 |
| 2 | `ZE` | 除零标志 | 浮点除零错误标志 |
| 3 | `OE` | 溢出标志 | 浮点溢出错误标志 |
| 4 | `UE` | 下溢标志 | 浮点下溢错误标志 |
| 5 | `PE` | 精度标志 | 浮点精度错误标志 |
| 6 | `DAZ` | 非规格化视为零 | 启用将非规格化数自动转换为零 |
| 7 | `IM` | 无效操作掩码 | 浮点无效操作错误异常掩码 |
| 8 | `DM` | 非规格化掩码 | 浮点非规格化错误异常掩码 |
| 9 | `ZM` | 除零掩码 | 浮点除零错误异常掩码 |
| 10 | `OM` | 溢出掩码 | 浮点溢出错误异常掩码 |
| 11 | `UM` | 下溢掩码 | 浮点下溢错误异常掩码 |
| 12 | `PM` | 精度掩码 | 浮点精度错误异常掩码 |
| 13–14 | `RC` | 舍入控制 | 指定浮点结果的舍入方法；有效选项包括：舍入到最近值 (`00b`)、向下舍入到 -∞ (`01b`)、向上舍入到 +∞ (`10b`) 和向零舍入 (`11b`) |
| 15 | `FZ` | 刷新为零 | 如果下溢异常被屏蔽且发生浮点下溢错误，则强制结果为零 |
| 16–31 | --- | 保留 | 保留供将来使用 |

应用程序通常不会直接修改 `MXCSR` 中的浮点异常掩码位。但是，大多数 C++ 运行时环境都提供一个库函数，允许应用程序指定一个回调函数，该函数在发生浮点异常时被调用。应用程序可以修改 `MXCSR` 的舍入控制位，您将在第 12 章中学习如何执行此操作。

## 指令操作数

几乎所有 x86-64 指令都使用操作数，这些操作数指定了指令将要操作的具体值。大多数指令需要一个或多个源操作数以及一个目标操作数。大多数指令还要求程序员显式指定源操作数和目标操作数。然而，正如本章前面所讨论的，有若干指令的寄存器操作数是隐式指定的，或者是指令所必需的。

操作数有三种基本类型：立即数、寄存器和内存。立即数操作数是显式编码的常量值。寄存器操作数是通用寄存器或 `SIMD` 寄存器中的值。内存操作数指定内存中的一个位置，该位置可以包含任何先前描述的数据类型。指令可以为源操作数或目标操作数指定内存位置，但不能同时指定两者。表 10-5 包含几个使用各种 x86-64 操作数类型的指令示例。

**表 10-5**

X86-64 指令与操作数示例

| 类型 | 示例 | 等效的 C++ 语句 |
| --- | --- | --- |
| 立即数 | `mov rax,42` | `rax = 42` |
| | `imul r12,-47` | `r12 *= -47` |
| | `shl r15,8` | `r15 <<= 8` |
| | `xor ecx,80000000h` | `ecx ^= 0x80000000` |
| | `sub r9b,14` | `r9b -= 14` |
| 寄存器 | `mov rax,rbx` | `rax = rbx` |
| | `add rbx,r10` | `rbx += r10` |
| | `mul rbx` | `rdx:rax = rax * rbx` |
| | `and r8w,0ff00h` | `r8w &= 0xff00` |
| 内存 | `mov rax,[r13]` | `rax = *r13` |
| | `or rcx,[rbx+rsi*8]` | `rcx &#124;= *(rbx+rsi*8)` |
| | `mov qword ptr [r8],17` | `*(long long*)r8 = 17` |
| | `shl word ptr [r12],2` | `*(short*)r12 <<= 2` |

表 10-5 中显示的 `mul rbx`（无符号整数乘法）指令是使用隐式操作数的指令示例。在此示例中，隐式寄存器 `RAX` 和显式寄存器 `RBX` 用作源操作数，隐式寄存器对 `RDX:RAX` 是目标操作数。乘积的高阶和低阶四字分别存储在 `RDX` 和 `RAX` 中。

表 10-5 的倒数第二个示例中使用的 `qword ptr` 文本是一个汇编器运算符，其作用类似于 C++ 的强制类型转换运算符。在此指令中，从 64 位值中减去 17，该 64 位值的内存位置由寄存器 `R8` 的内容指定。如果没有 `qword ptr` 运算符，汇编语言语句将是模糊的，因为汇编器无法确定 `R8` 所指向的操作数的大小；内存中的目标操作数也可能是一个 8 位、16 位或 32 位的值。表 10-5 中的最后一个示例以类似方式使用了 `word ptr` 运算符。你将在后续章节中了解更多关于汇编器运算符和伪指令的内容。

## 内存寻址

一条 x86 指令最多需要四个独立组件来指定操作数在内存中的位置。这四个组件包括一个常量偏移量值、一个基址寄存器、一个索引寄存器和一个比例因子。使用这些组件，处理器按如下方式计算内存操作数的有效地址：

```
effective address = [constant offset] + [base register] + [index register] * [scale factor]
```

`有效地址 = 基址寄存器 + 索引寄存器 * 比例因子 + 偏移量`

# 第 10 章 小结

基址寄存器（`BaseReg`）可以是任何通用寄存器。索引寄存器（`IndexReg`）可以是除 RSP 之外的任何通用寄存器。有效的比例因子（`ScaleFactor`）值包括 2、4 和 8。最后，偏移量（`Disp`）是一个编码在指令中的 8 位、16 位或 32 位有符号偏移量。表 10-6 使用不同形式的 `mov`（移动）指令说明了 x86-64 内存寻址。在这些示例中，寄存器 `RAX`（目标操作数）被加载为由源操作数指定的四字值。请注意，指令不必显式指定一组完整的有效地址组件。例如，如果未指定显式值，则偏移量使用默认值零。有效地址计算的最终大小始终为 64 位。

**表 10-6 内存操作数寻址**

| 寻址形式 | 示例 |
| --- | --- |
| `RIP + 偏移量` | `mov rax,[Val]` |
| `基址寄存器` | `mov rax,[rbx]` |
| `基址寄存器 + 偏移量` | `mov rax,[rbx+16]` |
| `索引寄存器 * 比例因子 + 偏移量` | `mov rax,[r15*8+48]` |
| `基址寄存器 + 索引寄存器` | `mov rax,[rbx+r15]` |
| `基址寄存器 + 索引寄存器 + 偏移量` | `mov rax,[rbx+r15+32]` |
| `基址寄存器 + 索引寄存器 * 比例因子` | `mov rax,[rbx+r15*8]` |
| `基址寄存器 + 索引寄存器 * 比例因子 + 偏移量` | `mov rax,[rbx+r15*8+64]` |

表 10-6 中显示的内存寻址形式便于引用简单变量、数组元素或数据结构中的成员。例如，简单的偏移量形式通常用于访问单个全局或静态值。基址寄存器形式类似于 C++ 指针，用于间接引用单个值。可以使用基址寄存器和偏移量来检索数据结构中的各个字段。索引寄存器形式对于访问数组或矩阵中的特定元素非常有用。比例因子可以减少访问数组或矩阵中元素所需的代码量。更复杂数据结构中的元素可以使用基址寄存器以及索引寄存器、比例因子和偏移量来引用。

表 10-6 第一行中显示的 `mov rax,[Val]` 指令是 RIP 相对（或指令指针相对）寻址的示例。使用 RIP 相对寻址，处理器使用 `RIP` 寄存器的内容和一个编码在指令中的 32 位有符号偏移量值来计算有效地址。图 10-7 更详细地说明了此计算过程。请注意嵌入在 `mov rax,[Val]` 指令中的偏移量值的小端序排列。RIP 相对寻址允许处理器使用 32 位偏移量（而不是 64 位偏移量）来引用全局或静态操作数，从而减少了代码空间。它还有助于实现位置无关代码。

![](img/519226_1_En_10_Fig7_HTML.png)

**图 10-7 RIP 相对有效地址计算**

RIP 相对寻址的一个小限制是目标操作数必须位于 `RIP` 值 ± 2GB 的地址窗口内。对于大多数程序来说，此限制很少成为问题。RIP 相对偏移量值的计算通常由汇编器或链接器自动确定。这意味着你可以使用 `mov rax,[Val]` 或类似的指令，而无需担心偏移量值计算的细节。

## 条件码

大多数算术和逻辑指令都会更新 `RFLAGS` 寄存器中的一个或多个状态标志。如本章前面所述，状态标志提供了关于操作结果的附加信息。`jcc`、`cmovcc`（条件传送）和 `setcc`（按条件设置字节）指令使用所谓的条件码来单独或逻辑组合地测试状态标志。表 10-7 列出了条件码、助记符后缀以及这些指令所测试的相应 `RFLAGS` 标志。

**表 10-7 条件码、助记符后缀和测试条件**

| 条件码 | 助记符后缀 | `RFLAGS` 测试条件 |
| --- | --- | --- |
| 高于（既不低于也不等于） | `ANBE` | `CF == 0 && ZF == 0` |
| 高于或等于（不低于） | `AENB` | `CF == 0` |
| 低于（既不高于也不等于） | `BNAE` | `CF == 1` |
| 低于或等于（不高于） | `BENA` | `CF == 1 &#124;&#124; ZF == 1` |
| 等于（零） | `EZ` | `ZF == 1` |
| 不等于（非零） | `NENZ` | `ZF == 0` |
| 大于（既不小于也不等于） | `GNLE` | `ZF == 0 && SF == OF` |
| 大于或等于（不小于） | `GENL` | `SF == OF` |
| 小于（既不大于也不等于） | `LNGE` | `SF != OF` |
| 小于或等于（不大于） | `LENG` | `ZF == 1 &#124;&#124; SF != OF` |
| 符号 | `S` | `SF == 1` |
| 无符号 | `NS` | `SF == 0` |
| 进位 | `C` | `CF == 1` |
| 无进位 | `NC` | `CF == 0` |
| 溢出 | `O` | `OF == 1` |
| 无溢出 | `NO` | `OF == 0` |
| 奇偶校验（偶校验） | `PPE` | `PF == 1` |
| 无奇偶校验（奇校验） | `NPPO` | `PF == 0` |

请注意，表 10-7 显示了大多数助记符后缀的替代形式。定义这些形式是为了提供算法灵活性或提高程序可读性。在源代码中使用诸如 `jcc` 之类的条件指令时，包含“高于”和“低于”字样的条件码用于无符号整数操作数，而“大于”和“小于”字样则用于有符号整数操作数。如果表 10-7 看起来有点令人困惑或抽象，请不要担心。你将在本书的汇编语言编程章节中看到大量的条件码示例。

## 总结

以下是第 10 章的关键学习要点：

*   x86-64 平台的基本数据类型包括字节、字、双字、四字和双四字。编程语言的基本数据类型（如字符、文本字符串、整数和浮点值）都源自这些基本数据类型。
*   x86-64 处理器包含 16 个 64 位通用寄存器，用于使用 8 位、16 位、32 位和 64 位操作数执行算术、逻辑和数据传输操作。
*   x86-64 处理器还包含一个指令指针（`RIP`）寄存器和一个控制与状态（`RFLAGS`）寄存器。前者指向下一条可执行指令；后者包含处理器控制位和状态标志。大多数算术和逻辑指令都会更新 `RFLAGS` 中的一个或多个状态标志。可以测试这些标志以改变程序流程或条件性地为变量赋值。
*   支持 AVX/AVX2 的 x86-64 处理器包含 16 个 256 位宽的寄存器，命名为 `YMM0`–`YMM15`。每个 `YMM` 寄存器的低 128 位可以作为 `XMM0`–`XMM15` 引用。
*   支持 AVX-512 的 x86-64 处理器包含 32 个 512 位宽的寄存器，命名为 `ZMM0`–`ZMM31`。每个 `ZMM` 寄存器的低 256 位/128 位别名为相应的 `YMM`/`XMM` 寄存器。符合 AVX-512 的处理器还包含八个操作掩码寄存器，用于实现合并掩码和归零掩码。
*   函数可以使用 `ZMM`、`YMM` 和 `XMM` 寄存器，利用打包整数或打包浮点值执行 SIMD 操作。`XMM` 寄存器也可用于使用单精度或双精度值执行标量浮点运算。
*   `MXCSR` 寄存器包含用于选择浮点运算和异常选项的控制位。该寄存器还包含报告浮点错误条件的状态位。
*   内存中的操作数可以使用多种寻址模式进行引用，这些寻址模式包含以下一个或多个组成部分：固定位移、基址寄存器、变址寄存器和/或比例因子。
*   大多数 x86-64 汇编语言指令可以与以下显式操作数类型一起使用：立即数、寄存器和内存。某些指令使用隐式寄存器作为其操作数。

# 11. 核心汇编语言编程：第 1 部分

第 11 章介绍核心的 x86-64 汇编语言编程和基本指令的使用。在本章中，你将学习如何编写可从 C++ 调用的简单 x86-64 汇编语言函数。你还将了解 x86-64 汇编语言源代码文件的语义和语法。本章和下一章的目的是提供必要的基础，使你能够使用 x86-64 汇编语言编写 x86-AVX 函数。

第 11 章的内容组织如下：第一部分包含解释如何执行简单整数运算的源代码示例。这些源代码示例还说明了如何向汇编语言函数传递参数值以及从函数返回值。第二部分重点介绍重要的 x86-64 汇编语言编程概念，包括内存寻址模式、`for` 循环和条件码。最后一部分描述了几个 x86-64 字符串指令的使用。

本章讨论的源代码示例旨在阐明 x86-64 指令集的正确使用和基本的汇编语言编程技术。汇编语言代码是直接的，但不一定是最优的，因为理解优化的汇编语言代码可能具有挑战性，尤其是对于初学者。后续章节中提供的源代码将更加强调高效的 x86-64 汇编语言编码技术。

本书中发布的一些 x86-64 汇编语言源代码示例改编自先前在《现代 x86 汇编语言编程，第二版》中发布的示例。重新编写的源代码示例和随附的解释旨在强调在尝试编写 x86-AVX 汇编语言函数之前必须理解的基本 x86-64 汇编语言编程主题。

x86 指令集冗长而复杂，考虑到其悠久的历史，这并不奇怪。这意味着在开发 x86 汇编语言代码时，你应该始终使用 AMD 或 Intel 发布的编程参考手册来验证指令的正确使用。这些手册包含每个 x86 处理器指令的全面信息，包括详细的操作描述、有效操作数列表、受影响的状态标志以及可能的异常。这些手册的列表可以在附录 B 中找到。

## 整数算术

在本节中，你将学习 x86-64 汇编语言编程的基础知识。首先从一个演示整数加法和减法的简单程序开始，接着是一个说明整数乘法的源代码示例，本节最后一个源代码示例将解释如何执行整数除法。

如引言所述，本书中发布的 x86-64 汇编语言源代码示例均使用微软 Visual C++ 编译器和宏汇编器（MASM）创建，这些工具包含在 Visual Studio 中。附录 A 包含了关于这些开发工具使用的更多信息，该附录还提供了下载示例源代码的说明。根据个人偏好，你可以先下载并设置好源代码，再继续阅读本章剩余内容。

> **注意**：本章及后续章节中的每个源代码示例都采用单一列表形式，整合了所有相关文件。这样做是为了尽量减少正文中的列表引用次数。实际源代码使用独立的文件分别存放 C++（`.h`、`.cpp`）和汇编语言（`.asm`）代码。汇编语言源代码示例还使用了第 1 章中描述的文件和函数命名约定。

### 加法和减法

第一个源代码示例名为 `Ch11_01`。该示例演示了如何使用 x86-64 汇编语言指令 `add`（整数加法）和 `sub`（整数减法），同时还说明了一些基本的汇编语言编程概念，包括参数传递、返回值以及如何使用一些 MASM 汇编器指令。列表 11-1 展示了示例 `Ch11_01` 的源代码。

```
[Listing 11-1 (asm/Ch11_01.asm)]
```

# 示例 Ch11_01

## Ch11_01.h

```cpp
//------------------------------------------------
//               Ch11_01.h
//------------------------------------------------
#pragma once

// Ch11_01_misc.cpp
extern void DisplayResultsAddI32(int a, int b, int c, int d);
extern void DisplayResultsSubI64(long long a, long long b, long long c, long long d);

// Ch11_01_fasm.asm
extern "C" int AddI32_A(int a, int b, int c);
extern "C" long long SubI64_A(long long a, long long b, long long c);
```

## Ch11_01_misc.cpp

```cpp
//------------------------------------------------
//               Ch11_01_misc.cpp
//------------------------------------------------
#include <iostream>
#include "Ch11_01.h"

void DisplayResultsAddI32(int a, int b, int c, int d)
{
    const char nl = '\n';
    std::cout << "Results for DisplayResultsAddI32:\n";
    std::cout << "a = " << a << ", b = " << b << ", c = " << c << nl;
    std::cout << "a + b + c = " << d << nl << nl;
}

void DisplayResultsSubI64(long long a, long long b, long long c, long long d)
{
    const char nl = '\n';
    std::cout << "Results for DisplayResultsSubI64:\n";
    std::cout << "a = " << a << ", b = " << b << ", c = " << c << nl;
    std::cout << "a - b - c = " << d << nl << nl;
}
```

## Ch11_01_main.cpp

```cpp
//------------------------------------------------
//               Ch11_01_main.cpp
//------------------------------------------------
#include "Ch11_01.h"

static void AddI32(void);
static void SubI64(void);

int main()
{
    AddI32();
    SubI64();
    return 0;
}

static void AddI32(void)
{
    int a = 10;
    int b = 20;
    int c = 30;
    int d = AddI32_A(a, b, c);
    DisplayResultsAddI32(a, b, c, d);
}

static void SubI64(void)
{
    long long a = 10;
    long long b = 20;
    long long c = 30;
    long long d = SubI64_A(a, b, c);
    DisplayResultsSubI64(a, b, c, d);
}
```

## Ch11_01_fasm.asm

```asm
;-------------------------------------------------
;               Ch11_01_fasm.asm
;-------------------------------------------------

;--------------------------------------------------------------------------
; extern "C" int AddI32_A(int a, int b, int c);
;--------------------------------------------------------------------------
.code
AddI32_A proc
    ; Calculate a + b + c
    add ecx,edx                         ; ecx = a + b
    add ecx,r8d                         ; ecx = a + b + c
    mov eax,ecx                         ; eax = final result
    ret                                 ; return to caller
AddI32_A endp

;--------------------------------------------------------------------------
; extern "C" long long SubI64_A(long long a, long long b, long long c);
;--------------------------------------------------------------------------
SubI64_A proc
    ; Calculate a - b - c
    sub rcx,rdx                         ; rcx = a - b
    sub rcx,r8                          ; rcx = a - b - c
    mov rax,rcx                         ; rax = final result
    ret                                 ; return to caller
SubI64_A endp

end
```

列表 11-1

# 列表 11-1 以文件 `Ch11_01.h` 开头

列表 11-1 以文件 `Ch11_01.h` 开头，其中包含了该示例所需的函数声明。请注意，x86-64 汇编语言函数 `AddI32_A()` 和 `SubI64_A()` 的声明语句包含了一个 `"C"` 修饰符。该修饰符指示 C++ 编译器对这些函数使用 C 风格的命名，而不是 C++ 的修饰名称（C++ 修饰名称包含额外字符，用于支持函数重载）。需要注意的是，调用使用 C++ 修饰名称的汇编语言函数是可能的，但由于需要额外努力来确定修饰名称，通常不会这样做。列表 11-1 中的下一个文件 `Ch11_01_misc.cpp` 包含了将本示例结果输出到 `std::cout` 的函数。随后是文件 `Ch11_01.cpp`，其中包含函数 `main()`。文件 `Ch11_01.cpp` 还包含了两个函数定义，分别名为 `AddI32()` 和 `SubI64()`。

C++ 函数 `AddI32()` 为汇编语言函数 `AddI32_A()` 执行测试用例初始化。该函数需要三个 `int` 类型的参数值。函数 `AddI32_A()` 计算 `a + b + c` 并将结果作为 `int` 值返回。与许多编程语言一样，Visual C++ 结合使用处理器寄存器和栈来向函数传递参数值。在当前示例中，C++ 编译器生成的代码会在调用函数 `AddI32_A()` 之前，将 `a`、`b` 和 `c` 分别加载到寄存器 `ECX`、`EDX` 和 `R8D` 中。C++ 函数 `SubI64()` 为汇编语言函数 `SubI64_A()` 执行测试用例初始化，该函数计算 `a - b - c`。请注意，此函数使用的是 `long long` 类型的参数值，而非 `int`。参数值 `a`、`b` 和 `c` 分别通过寄存器 `RCX`、`RDX` 和 `R8` 传递给 `SubI64_A()`。C++ 编译器使用寄存器 `RCX`、`RDX` 和 `R8`（或 `ECX`、`EDX` 和 `R8D`）的行为是在一种称为调用约定的二进制协议中定义的。稍后你将了解更多相关内容。

清单 11-1 中的最后一个文件是 `Ch11_01_fasm.asm`。在此文件中，首先要注意的是以分号开头的顶部几行。这些是注释行。MASM 将分号后的任何文本都视为注释文本。紧随其后的 `.code` 语句是一条 MASM 指令，用于定义汇编语言代码段的开始。MASM 指令是一条指示汇编器在源代码汇编期间如何执行操作的语句。你将在本书中学习如何使用其他指令。

语句 `AddI32_A proc` 定义了函数 `AddI32_A()` 的开始。如果向前扫描几行，你会看到语句 `AddI32_A endp`。此行表示函数 `AddI32_A()` 的结束。`AddI32_A()` 的第一条可执行指令 `add ecx,edx` 计算 `ecx += edx`（即 `a + b`）。回想一下，参数值 `a` 和 `b` 分别通过寄存器 `ECX` 和 `EDX` 传递给了 `AddI32_A()`。执行此指令后，寄存器 `ECX` 包含值 `a + b`，寄存器 `EDX` 包含 `b`。下一条指令 `add ecx,r8d` 将参数值 `c` 加到寄存器 `ECX` 的内容中，得到总和 `a + b + c`。x86-64 汇编语言函数必须将单个 32 位整数（或 C++ `int`）值通过寄存器 `EAX` 返回给其调用函数。在函数 `AddI32_A()` 中，`mov eax,ecx`（移动）指令将 `ECX` 中的值（`a + b + c`）复制到 `EAX`。`mov` 指令不会修改源操作数 `ECX` 的内容。最后的 `ret`（从过程返回）指令将程序控制权交还给调用函数，在当前示例中为 `main()`。

汇编语言函数 `SubI64_A()` 的布局与 `AddI32_A()` 类似，但使用了 `long long` 整数来说明 64 位参数值的传递。它还执行减法而非加法。此函数的第一条指令 `sub rcx,rdx` 计算 `a - b` 并将结果保存在寄存器 `RCX` 中。回想一下，`long long` 类型的参数值 `a` 和 `b` 分别通过寄存器 `RCX` 和 `RDX` 传递给了 `SubI64_A()`。下一条指令 `sub rcx,r8` 计算 `a - b - c`。随后是一条 `mov rax,rcx` 指令，将 `RCX` 的内容复制到 `RAX`。x86-64 汇编语言函数必须使用寄存器 `RAX` 来返回单个 64 位整数（或 C++ `long long`）值。`ret` 指令将控制权交还给调用函数。最后的语句 `end` 是一条必需的汇编器指令，表示汇编语言文件 `Ch11_01_fasm.asm` 的语句已完成。汇编器会忽略 `end` 指令之后出现的任何文本。

以下是源代码示例 `Ch11_01` 的结果：

```
Results for AddI32_A()

a = 10

b = 20

c = 30

d = 60

Results for SubI64_A()

a = 10

b = 20

c = 30

d = -40
```

## 乘法

清单 11-2 展示了示例 `Ch11_02` 的源代码。此示例说明了如何在 x86-64 汇编语言函数中执行整数乘法。

```cpp
//------------------------------------------------
//               Ch11_02.h
//------------------------------------------------
#pragma once

#include <cstdint>

// Ch11_02_misc.cpp
extern void DisplayResultsMulI32(int32_t a, int32_t b, int32_t c, int32_t d);
extern void DisplayResultsMulU64(uint64_t a, uint64_t b, uint64_t c, uint64_t d);

// Ch11_02_fasm.asm
extern "C" int32_t MulI32_A(int32_t a, int32_t b, int32_t c);
extern "C" uint64_t MulU64_A(uint64_t a, uint64_t b, uint64_t c);
```

```cpp
//------------------------------------------------
//               Ch11_02_misc.cpp
//------------------------------------------------
#include <iostream>
#include "Ch11_02.h"

void DisplayResultsMulI32(int32_t a, int32_t b, int32_t c, int32_t d)
{
    const char nl = '\n';
    std::cout << "Results for MulI32_A()" << nl;
    std::cout << "a = " << a << nl;
    std::cout << "b = " << b << nl;
    std::cout << "c = " << c << nl;
    std::cout << "d = " << d << nl << nl;
}

void DisplayResultsMulU64(uint64_t a, uint64_t b, uint64_t c, uint64_t d)
{
    const char nl = '\n';
    std::cout << "Results for MulU64_A()" << nl;
    std::cout << "a = " << a << nl;
    std::cout << "b = " << b << nl;
    std::cout << "c = " << c << nl;
    std::cout << "d = " << d << nl << nl;
}
```

```cpp
//------------------------------------------------
//               Ch11_02.cpp
//------------------------------------------------
#include <iostream>
#include "Ch11_02.h"

static void MulI32(void);
static void MulU64(void);

int main()
{
    MulI32();
    MulU64();
    return 0;
}

static void MulI32(void)
{
    int32_t a = 10;
    int32_t b = -20;
    int32_t c = 30;
    int32_t d = MulI32_A(a, b, c);
    DisplayResultsMulI32(a, b, c, d);
}

static void MulU64(void)
{
    uint64_t a = 10;
    uint64_t b = 20;
    uint64_t c = 1000000000;
    uint64_t d = MulU64_A(a, b, c);
    DisplayResultsMulU64(a, b, c, d);
}
```

```asm
;-------------------------------------------------
;               Ch11_02_fasm.asm
;-------------------------------------------------

;-------------------------------------------------------------------------
; extern "C" int32_t MulI32_A(int32_t a, int32_t b, int32_t c);
;--------------------------------------------------------------------------

.code
MulI32_A proc

; Calculate a * b * c * 42
imul ecx,edx                        ;ecx = a * b
imul eax,r8d,42                     ;eax = c * 42
```

# 清单 11-2 示例 Ch11_02

```asm
imul eax,ecx                        ;eax = a * b * c * 42

ret                                 ;return to caller

MulI32_A endp

;--------------------------------------------------------------------------

; extern "C" uint64_t MulU64_A(uint64_t a, uint64_t b, uint64_t c);

;--------------------------------------------------------------------------

MulU64_A proc

; Calculate a * b * c * 42

mov rax,rcx                         ;rax = a

mul rdx                             ;rdx:rax = a * b

mov r10,rax                         ;r10 = a * b (low-order 64-bits)

mov rax,42                          ;rax = 42

mul r8                              ;rdx:rax = c * 42

mul r10                             ;rdx:rax = a * b * c * 42

ret                                 ;return to caller

MulU64_A endp

end
```

清单 11-2 中的第一个文件 `Ch11_02.h` 包含此示例的函数声明。与之前的示例不同，这些声明使用了 C++ 头文件 `<cstdint>` 中声明的标准整数类型，而不是 `int` 和 `unsigned long long`。一些汇编语言程序员更喜欢为汇编语言函数声明使用固定大小的整数类型，因为这能突出参数的确切大小和类型。清单 11-2 中的下一个文件 `Ch11_02_misc.cpp` 包含两个函数，用于将结果流式输出到 `std::cout`。文件 `Ch11_02.cpp` 包含两个名为 `MulI32()` 和 `MulU64()` 的函数。这些函数为 32 位有符号整数乘法和 64 位无符号整数乘法执行测试用例初始化。

文件 `Ch11_02_fasm.asm` 以函数 `MulI32_A()` 的定义开头，该函数计算 `a * b * c * 42`。与之前的示例类似，参数值 `a`、`b` 和 `c` 通过寄存器 `ECX`、`EDX` 和 `R8D` 传递给 `MulI32_A()`。该函数的第一条指令 `imul ecx,edx`（有符号整数乘法）计算 `a * b`，并将乘积的低 32 位保存在寄存器 `ECX` 中。下一条指令 `imul eax,r8d,42` 计算 `c * 42`，并将乘积的低 32 位保存在寄存器 `EAX` 中。随后的 `imul eax,ecx` 指令完成了 `a * b * c * 42` 的计算。由于寄存器 `EAX` 已经包含了最终的返回值，因此无需其他指令。`MulI32_A()` 的最后一条指令 `ret` 将程序控制权返回给调用函数。

`Ch11_02_fasm.asm` 中的下一个函数名为 `MulU64_A()`。该函数使用无符号 64 位整数计算 `a * b * c * 42`。`MulU64_A()` 的第一条指令 `mov rax,rcx` 将参数值 `a` 复制到寄存器 `RAX` 中。执行此复制操作是为了准备接下来的 `mul` 指令。下一条指令 `mul rdx`（无符号整数乘法）计算 `a * b`。更具体地说，该指令使用寄存器 `RAX` 和 `RDX` 中的值执行 64 位无符号整数乘法；然后将完整的 128 位乘积保存在寄存器对 `RDX:RAX` 中。需要注意的是，`mul` 指令只能指定一个源操作数，可以是寄存器或内存位置。在执行 64、32、16 或 8 位无符号整数乘法时，第二个（隐式）源操作数始终是寄存器 `RAX`、`EAX`、`AX` 或 `AL`（汇编器会根据 `mul` 指令操作数的大小自动确定乘法的宽度）。

下一条指令 `mov r10,rax` 将 128 位乘积 `a * b` 的低 64 位复制到寄存器 `R10` 中。接着是 `mov rax,42`，将 `42` 加载到寄存器 `RAX` 中。随后的指令 `mul r8` 计算 `c * 42`，而指令 `mul r10` 则完成了 `a * b * c * 42` 的计算。再次注意，所需的返回值已经在寄存器 `RAX` 中。函数 `Mul64U_A()` 以一条 `ret` 指令结束。以下是源代码示例 `Ch11_02` 的结果：

```
Results for MulI32_A()

a = 10

b = -20

c = 30

d = -252000

Results for MulU64_A()

a = 10

b = 20

c = 1000000000

d = 8400000000000
```

### 除法

下一个示例名为 `Ch11_03`，解释了如何执行整数除法。该示例还演示了如何在汇编语言函数中引用内存位置以及使用若干按位逻辑指令。清单 11-3 展示了示例 `Ch11_03` 的源代码。

```cpp
//------------------------------------------------
//               Ch11_03.h
//------------------------------------------------
#pragma once

#include <cstdint>

// Ch11_03_misc.cpp
extern void DisplayResultsDivI32(size_t test_id, int32_t rc, int32_t a,
    int32_t b, int32_t quo, int32_t rem);
extern void DisplayResultsDivU64(size_t test_id , int32_t rc, uint64_t a,
    uint64_t b, uint64_t quo, uint64_t rem);

// Ch11_03_fasm.asm
extern "C" int32_t DivI32_A(int32_t a, int32_t b, int32_t* quo, int32_t* rem);
extern "C" int32_t DivU64_A(uint64_t a, uint64_t b, uint64_t* quo, uint64_t* rem);

//------------------------------------------------
//               Ch11_03_misc.cpp
//------------------------------------------------
#include <iostream>
#include <iomanip>
#include "Ch11_03.h"

void DisplayResultsDivI32(size_t test_id, int rc, int32_t a,
    int32_t b, int32_t quo, int32_t rem)
{
    const char nl = '\n';
    std::cout << "Test #" << test_id << "  ";
    std::cout << "rc = " << rc << "  ";
    std::cout << "a = " << a << "  ";
    std::cout << "b = " << b << nl;
    std::cout << "    " << "quo = " << quo << "  ";
    std::cout << "rem = " << rem << nl;
}

void DisplayResultsDivU64(size_t test_id, int rc, uint64_t a,
    uint64_t b, uint64_t quo, uint64_t rem)
{
    const char nl = '\n';
    std::cout << "Test #" << test_id << "  ";
    std::cout << "rc = " << rc << "  ";
    std::cout << "a = " << a << "  ";
    std::cout << "b = " << b << nl;
    std::cout << "    " << "quo = " << quo << "  ";
    std::cout << "rem = " << rem << nl;
}

//------------------------------------------------
//               Ch11_03.cpp
//------------------------------------------------
#include <iostream>
#include "Ch11_03.h"

static void DivI32(void);
static void DivU64(void);

int main()
{
    DivI32();
    DivU64();
    return 0;
}

static void DivI32(void)
{
    const size_t n = 4;
    const int32_t a[n] = { 47, -291, 19, 247 };
    const int32_t b[n] = { 13, 7, 0, 85 };

    std::cout << "----- Results for DivI32() -----\n";

    for (size_t i = 0; i < n; i++)
    {
        int32_t quo = 0, rem = 0;
        int32_t rc = DivI32_A(a[i], b[i], &quo, &rem);
        DisplayResultsDivI32(i, rc, a[i], b[i], quo, rem);
    }
}

static void DivU64(void)
{
    const size_t n = 4;
    const uint64_t a[4] = { 147, 300, 2000, 9876543210 };
    const uint64_t b[4] = { 17, 15, 0, 1011 };
    ...
}
```

在代码清单 11-3 的开头附近，是`DivI32_A()`和`DivU64()`的函数声明，它们分别执行 32 位有符号整数除法和 64 位无符号整数除法。请注意，这两个函数都包含两个名为`quo`和`rem`的指针参数。函数`DivI32_A()`和`DivU64_A()`使用这些指针来返回计算得到的商和余数。与前两个示例类似，文件`Ch11_03_misc.cpp`包含用于显示结果的函数。文件`Ch11_03.cpp`包含两个名为`DivI32()`和`DivI64()`的函数。这些函数为汇编语言函数`DivI32_A()`和`DivU64_A()`执行测试用例初始化。

```asm
std::cout << "----- Results for Div64U() -----\n";

for (size_t i = 0; i < n; i++)
{
    uint64_t quo = 0, rem = 0;
    int32_t rc = DivU64_A(a[i], b[i], &quo, &rem);
    DisplayResultsDivU64(i, rc, a[i], b[i], quo, rem);
}
}

;-------------------------------------------------
;               Ch11_03_fasm.asm
;-------------------------------------------------

;--------------------------------------------------------------------------
; extern int32_t DivI32_A(int32_t a, int32_t b, int32_t* quo, int32_t* rem);
;-------------------------------------------------------------------------

.code
DivI32_A proc
    ; Make sure divisor b is not zero
    or edx,edx                          ;bitwise OR (sets status flags)
    jz InvalidDivisor                   ;jump if b is zero

    ; Calculate quotient and remainder of a / b
    mov eax,ecx                         ;eax = a
    mov r10d,edx                        ;r10d = b
    cdq                                 ;edx:eax = 64-bit signed dividend
    idiv r10d                           ;eax = quotient, edx = remainder

    ; Save results
    mov [r8],eax                        ;save quotient
    mov [r9],edx                        ;save remainder
    mov eax,1                           ;set success return code
    ret
InvalidDivisor:
    xor eax,eax                         ;set error return code (eax = 0)
    ret
DivI32_A endp

;--------------------------------------------------------------------------
; extern int32_t DivU64_A(uint64_t a, uint64_t b, uint64_t* quo, uint64_t* rem);
;--------------------------------------------------------------------------

DivU64_A proc
    ; Make sure divisor b is not zero
    or rdx,rdx                          ;bitwise OR (sets status flags)
    jz InvalidDivisor                   ;jump if b is zero

    ; Calculate quotient and remainder of a / b
    mov r10,rdx                        ;r10 = b
    mov rax,rcx                        ;rax = a
    xor rdx,rdx                        ;rdx:rax = 128-bit unsigned dividend
    div r10                            ;rax = quotient, rdx = remainder

    ; Save results
    mov [r8],rax                       ;save quotient
    mov [r9],rdx                       ;save remainder
    mov eax,1                          ;set success return code
    ret
InvalidDivisor:
    xor eax,eax                        ;set error return code (eax = 0)
    ret
DivU64_A endp

end

清单 11-3 示例 Ch11_03
```

文件`Ch11_03_fasm.asm`以函数`DivI32_A()`开头。该函数的第一条指令`or edx,edx`（按位逻辑或）对寄存器`EDX`（其中包含参数值`b`）自身执行按位逻辑或运算。执行此指令后，如果参数值`b`为零，则将`RFLAGS.ZF`（零标志）设置为 1；否则，`RFLAGS.ZF`设置为 0。下一条指令`jz InvalidDivisor`是一条条件跳转指令，如果`RFLAGS.ZF`设置为 1，则将程序控制权转移到标签`InvalidDivisor`之后的第一条汇编语言指令。如果向前看几行，你会注意到一条包含文本`InvalidDivisior:`的语句。此文本称为标签。标签既可以作为独立语句使用，也可以与汇编语言指令放在同一行。在这两种情况下，冒号都是必需的。总而言之，指令对`or edx,edx`和`jz InvalidDivisor`用于验证参数值`b`不等于零，并在`b == 0`为真时跳过`idiv`（有符号整数除法）指令。

在`jz InvalidDivisor`指令之后，`DivI32_A()`使用两条`mov`指令，分别将参数值`a`和`b`加载到寄存器`EAX`和`R10D`中。然后，下一条指令`cdq`（将双字符号扩展为四字）将`EAX`中的 32 位整数符号扩展为 64 位。执行`cdq`后，寄存器对`EDX:EAX`包含 64 位被除数，寄存器`R10D`包含 32 位除数。`idiv r10d`指令将寄存器对`EDX:EAX`的内容除以`R10D`中的值。执行`idiv`指令会产生一个 32 位的商和一个 32 位的余数，它们分别存放在寄存器`EAX`和`EDX`中。

下一条指令`mov [r8],eax`将计算出的商保存到寄存器`R8`指向的内存位置，寄存器`R8`包含参数值`quo`。随后是一条`mov [r9],edx`指令，将计算出的余数保存到`rem`指定的内存位置。接下来的指令对`mov eax,1`和`ret`将`1`加载到`EAX`中，并将程序控制权返回给调用函数。标签`InvalidDivisor`之后的代码块使用`xor eax,eax`（按位逻辑异或）将零加载到`EAX`中，这表示出现错误情况。

执行 64 位无符号整数除法的函数`DivU64_A()`的布局与`DivI32_A()`类似。这两个函数最明显的区别在于`DivU64_A()`使用 64 位寄存器进行计算。另一个值得注意的地方是使用了`xor rdx,rdx`指令。该指令将`RAX`中的 64 位参数值`a`零扩展为`RDX:RAX`中的 128 位，以便与随后的`div r10`（无符号整数除法）指令一起使用。在执行`div r10`期间，处理器将`RDX:RAX`除以`R10`；然后分别将计算出的商和余数保存在寄存器`RAX`和`RDX`中。以下是源代码示例 Ch11_03 的结果：

```
（结果输出部分）
```

# DivI32() 的结果

测试 #0 | a: 47  b: 13
商: 3  余数: 8

测试 #1 | a: -291  b: 7
商: -41  余数: -4

测试 #2 | a: 19  b: 0
商: 未定义  余数: 未定义

测试 #3 | a: 247  b: 85
商: 2  余数: 77

# Div64U() 的结果

测试 #0 | a: 147  b: 17
商: 8  余数: 11

测试 #1 | a: 300  b: 15
商: 20  余数: 0

测试 #2 | a: 2000  b: 0
商: 未定义  余数: 未定义

测试 #3 | a: 9876543210  b: 1011
商: 9769083  余数: 297

需要注意的是，`idiv` 和 `div` 都要求将被除数加载到寄存器对 `RDX:RAX`、`EDX:EAX`、`DX:AX` 或 `AX` 中；不能指定显式的被除数操作数。除数操作数可以是另一个寄存器（例如 `RCX`、`ECX`、`CX` 或 `CL`），也可以是内存中的一个值。

## 调用约定：第一部分

调用约定是一种二进制协议，描述了被调用函数与其调用者之间如何交换参数和返回值。正如你已经看到的，Windows 上 x86-64 程序的 Visual C++ 调用约定要求调用函数使用寄存器 `RCX`、`RDX`、`R8` 和 `R9` 传递其前四个整数（或指针）参数。这些寄存器的低位部分用于小于 64 位的参数值（例如，对于 32 位、16 位或 8 位整数，分别使用 `ECX`、`CX` 或 `CL`）。任何额外的参数都使用栈来传递。调用约定还定义了其他要求，包括易失性和非易失性寄存器、浮点值和栈帧的规则。你将在本章后面以及第 12 章中了解更多关于这些要求的信息。

**警告**：本章及后续章节中描述的 Visual C++ 调用约定要求可能与其他高级编程语言和操作系统不同。如果你计划将 x86-64 汇编语言与不同的高级编程语言或操作系统一起使用，则应查阅相应的文档，以获取有关目标平台调用约定要求的更多信息。

代码清单 11-4 展示了示例 `Ch11_04` 的源代码。此示例说明了如何使用通过栈传递的整数参数。它还演示了其他 x86-64 移动指令的使用。

## 清单 11-4 示例 Ch11_04
```cpp
//------------------------------------------------
//               Ch11_04.h
//------------------------------------------------
#pragma once
#include 
// Ch11_04_fasm.asm
extern "C" int64_t CalcResultI64_A(int8_t a, int16_t b, int32_t c, int64_t d,
int8_t e, int16_t f, int32_t g, int64_t h);
extern "C" int32_t CalcResultU64_A(uint8_t a, uint16_t b, uint32_t c, uint64_t d,
uint8_t e, uint16_t f, uint32_t g, uint64_t h, uint64_t* quo, uint64_t rem);
//------------------------------------------------
//               Ch11_04.cpp
//------------------------------------------------
#include 
#include 
#include "Ch11_04.h"
static void CalcResultI64(void);
static void CalcResultU64(void);
int main()
{
CalcResultI64();
CalcResultU64();
return 0;
}
static void CalcResultI64(void)
{
int8_t a = 2;
int16_t b = -3;
int32_t c = 8;
int64_t d = 4;
int8_t e = 3;
int16_t f = -7;
int32_t g = -5;
int64_t h = 10;
// 计算 (a * b * c * d) + (e * f * g * h)
int64_t result1 = ((int64_t)a * b * c * d) + ((int64_t)e * f * g * h);
int64_t result2 = CalcResultI64_A(a, b, c, d, e, f, g, h);
std::cout << "\n----- CalcResultI64 的计算结果 -----\n";
std::cout << "a = " << (int)a << ", b = " << b << ", c = " << c << ' ';
std::cout << "d = " << d << ", e = " << (int)e << ", f = " << f << ' ';
std::cout << "g = " << g << ", h = " << h << '\n';
std::cout << "result1 = " << result1 << '\n';
std::cout << "result2 = " << result2 << '\n';
}
static void CalcResultU64(void)
{
uint8_t a = 12;
uint16_t b = 17;
uint32_t c = 71000000;
uint64_t d = 90000000000;
uint8_t e = 101;
uint16_t f = 37;
uint32_t g = 25;
uint64_t h = 5;
uint64_t quo1, rem1;
uint64_t quo2, rem2;
quo1 = ((uint64_t)a + b + c + d) / ((uint64_t)e + f + g + h);
rem1 = ((uint64_t)a + b + c + d) % ((uint64_t)e + f + g + h);
CalcResultU64_A(a, b, c, d, e, f, g, h, &quo2, &rem2);
std::cout << "\n----- CalcResultU64 的计算结果 -----\n";
std::cout << "a = " << (unsigned)a << ", b = " << b << ", c = " << c << ' ';
std::cout << "d = " << d << ", e = " << (unsigned)e << ", f = " << f << ' ';
std::cout << "g = " << g << ", h = " << h << '\n';
std::cout << "quo1 = " << quo1 << ", rem1 = " << rem1 << '\n';
std::cout << "quo2 = " << quo2 << ", rem2 = " << rem2 << '\n';
}
;-------------------------------------------------
;               Ch11_04_fasm.asm
;-------------------------------------------------
;--------------------------------------------------------------------------
; extern "C" int64_t CalcResultI64_A(int8_t a, int16_t b, int32_t c, int64_t d,
;   int8_t e, int16_t f, int32_t g, int64_t h);
;-------------------------------------------------------------------------
.code
CalcResultI64_A proc
; 计算 a * b * c * d
movsx rax,cl                        ;rax = a
movsx rdx,dx                        ;rdx = b
imul rax,rdx                        ;rax = a * b
movsxd rcx,r8d                      ;rcx = c
imul rcx,r9                         ;rcx = c * d
imul rax,rcx                        ;rax = a * b * c * d
; 计算 e * f * g * h
movsx rcx,byte ptr [rsp+40]         ;rcx = e
movsx rdx,word ptr [rsp+48]         ;rdx = f
imul rcx,rdx                        ;rcx = e * f
movsxd rdx,dword ptr [rsp+56]       ;rdx = g
imul rdx,qword ptr [rsp+64]         ;rdx = g * h
imul rcx,rdx                        ;rcx = e * f * g * h
; 计算最终结果
add rax,rcx                         ;rax = 结果
ret
CalcResultI64_A endp
;------------------------------------------------------------------------
; extern "C" int32_t CalcResultU64_A(uint8_t a, uint16_t b, uint32_t c, uint64_t d,
;   uint8_t e, uint16_t f, uint32_t g, uint64_t h, uint64_t* quo, uint64_t rem);
;--------------------------------------------------------------------------
CalcResultU64_A proc
; 计算 a + b + c + d
movzx rax,cl                        ;rax = a
movzx rdx,dx                        ;rdx = b
add rax,rdx                         ;rax = a + b
mov r8d,r8d                         ;r8 = c
add r8,r9                           ;r8 = c + d
add rax,r8                          ;rax = a + b + c + d
xor rdx,rdx                         ;rdx:rax = a + b + c + d
; 计算 e + f + g + h
movzx r8,byte ptr [rsp+40]          ;r8 = e
movzx r9,word ptr [rsp+48]          ;r9 = f
add r8,r9                           ;r8 = e + f
mov r10d,[rsp+56]                   ;r10 = g
add r10,[rsp+64]                    ;r10 = g + h;
add r8,r10                          ;r8 = e + f + g + h
jnz DivOK                           ;如果除数不为零则跳转
xor eax,eax                         ;设置错误返回码
ret
; 计算 (a + b + c + d) / (e + f + g + h)
DivOK:  div r8                              ;无符号除法 rdx:rax / r8
mov rcx,[rsp+72]
mov [rcx],rax                       ;保存商
mov rcx,[rsp+80]
mov [rcx],rdx                       ;保存余数
mov eax,1                           ;设置成功返回码
ret
CalcResultU64_A endp
end
```

## 代码清单 11-4 分析

在代码清单 11-4 的开头部分，是 `CalcResultI64_A()` 和 `CalcResultU64_A()` 的函数声明。请注意，这些函数需要八个不同大小的整数参数。函数 `CalcResultU64_A()` 的声明还额外包含了两个指针参数。文件 `Ch11_04.cpp` 中包含一个名为 `CalcResultI64()` 的函数。该函数为汇编语言函数 `CalcResultI64_A()` 执行测试用例初始化，并包含将结果输出到 `std::cout` 的代码。`Ch11_04.cpp` 中的另一个函数 `CalcResultU64()` 则为汇编语言函数 `CalcResultU64_A()` 包含类似的代码。

图 11-1 展示了进入函数 `CalcResultI64_A()` 时，但在其第一条指令执行之前，堆栈和参数值寄存器的状态。与你目前看到的示例类似，前四个整数参数（`a`、`b`、`c` 和 `d`）通过寄存器 `RCX`、`RDX`、`R8` 和 `R9` 传递给 `CalcResultsI64_A()`。请注意，由于参数值 `a`、`b` 和 `c` 小于 64 位，因此寄存器 `RCX`、`RDX` 和 `R8` 的高位部分未定义。其余四个整数参数（`e`、`f`、`g` 和 `h`）通过堆栈传递。堆栈中还包含一些未定义的区域，因为通过堆栈传递的每个参数值都必须按四字（8 字节）边界对齐。

![](img/519226_1_En_11_Fig1_HTML.png)

图 11-1 进入 `CalcResultI64_A()` 时的参数寄存器和堆栈

请注意，在图 11-1 中，寄存器 `RSP` 指向堆栈上的调用者返回地址。在执行 `ret` 指令期间，处理器会从堆栈中复制此值并将其存储到寄存器 `RIP` 中。`ret` 指令还会通过将 `RSP` 的值加 8，从堆栈中移除调用者的返回地址。标记为“RCX 主场”、“RDX 主场”、“R8 主场”和“R9 主场”的堆栈位置是存储区域，可用于临时保存相应的参数寄存器。被调用函数也可以使用这些区域来存储其他临时数据。你将在第 12 章中了解更多关于主场区域的信息。

函数 `CalcResultI64_A()` 计算 `(a * b * c * d) + (e * f * g * h)`。该函数的第一条指令 `movsx rax,cl`（带符号扩展移动）复制寄存器 `CL` 中的值，将其符号扩展为 64 位，并将结果保存到寄存器 `RAX` 中。执行此指令后，寄存器 `RAX` 包含符号扩展为 64 位的参数值 `a`。接下来的 `movsx rdx,dx` 指令将寄存器 `DX`（参数值 `b`）中的 16 位整数副本符号扩展为 64 位，并将此值保存到寄存器 `RDX` 中。随后是一条 `imul rax,rdx` 指令，用于计算 `a * b`。计算完 `a * b` 后，`CalcResultI64_A()` 使用 `movsxd rcx,r8d` 指令将参数值 `c` 从 32 位符号扩展为 64 位。接下来的指令 `imul rcx,r9` 和 `imul rax,rcx` 完成了 `a * b * c * d` 的计算。

`CalcResultI64_A()` 中的第二个代码块计算 `e * f * g * h`。该块的第一条指令 `movsx rcx,byte ptr [rsp+40]` 从堆栈上的位置复制参数值 `e`，将其符号扩展为 64 位，并将结果保存到寄存器 `RCX` 中。文本 `byte ptr` 是一个 MASM 运算符，其作用类似于 C++ 的强制类型转换运算符，向汇编器传达源操作数的大小。如果没有 `byte ptr` 运算符，`movsx` 指令会产生歧义，因为源操作数可能有几种不同的大小。

接下来使用 `movsx rdx,word ptr [rsp+48]` 指令加载参数值 `f`。在使用 `imul rcx,rdx` 指令计算中间乘积 `e * f` 之后，`movsxd rdx,dword ptr [rsp+56]` 指令将 `g` 的符号扩展副本加载到 `RDX` 中。随后是一条 `imul rdx,qword ptr [rsp+64]` 指令，用于计算中间乘积 `g * h`。请注意，此处 `qword ptr` 运算符的使用是可选的，但通常以这种方式使用大小运算符来提高代码的可读性。最后两条 `imul` 指令完成了中间乘积 `e * f * g * h` 的计算。出现在 `ret` 指令之前的 `add rax,rcx` 指令完成了 `(a * b * c * d) + (e * f * g * h)` 的计算。

图 11-2 展示了进入函数 `CalcResultU64_A()` 时堆栈的内容。该函数计算表达式 `(a + b + c + d) / (e + f + g + h)` 的商和余数。函数 `CalcResultU64_A()` 使用不同大小的无符号整数参数，并执行无符号整数除法。为了计算正确的结果，所有小于 64 位的整数参数在进行任何算术计算之前都必须进行零扩展。`movzx rax,cl`（带零扩展移动）和 `movzx rdx,dx` 指令将参数值 `a` 和 `b` 的零扩展副本加载到各自的目标寄存器中。紧随其后的 `add rax,rdx` 指令计算中间和 `a + b`。乍一看，接下来的 `mov r8d,r8d` 指令似乎多余，但实际上它正在执行一项必要的操作。当 x86 处理器执行 64 位代码时，使用 32 位操作数的指令会产生 32 位结果。如果目标操作数是 32 位寄存器，则相应 64 位寄存器的高 32 位（即位 63–32）会被设置为零。此处使用的 `mov r8d,r8d` 指令将参数值 `c` 从 32 位零扩展为 64 位，并将此值保存到 `R8` 中。接下来的两条 `add` 指令计算中间和 `a + b + c + d`，并将结果保存到 `RAX` 中。随后的 `xor rdx,rdx` 指令在寄存器对 `RDX:RAX` 中产生一个 128 位宽的零扩展被除数。

![](img/519226_1_En_11_Fig2_HTML.png)

图 11-2 进入 `CalcResultU64_A()` 时的参数寄存器和堆栈

使用类似的指令序列来计算中间和 `e + f + g + h`，主要区别在于这些参数是从堆栈加载的。请注意，完成 `e + f + g + h` 计算的 `add r8,r10` 指令会更新 `RFLAGS.ZF`。如果 `R8` 中的除数不为零，则 `div r8` 指令使用寄存器对 `RDX:RAX` 作为被除数，寄存器 `R8` 作为除数，执行无符号整数除法。然后将得到的商（`RAX`）和余数（`RDX`）保存到由指针 `quo` 和 `rem` 指定的内存位置，这些指针通过堆栈传递给 `CalcResultU64_A()`，如图 11-2 所示。

以下是源示例 `Ch11_04` 的结果：
```
----- CalcResultI64 的结果 -----

a = 2, b = -3, c = 8 d = 4, e = 3, f = -7 g = -5, h = 10

result1 = 858

result2 = 858

----- CalcResultU64 的结果 -----

a = 12, b = 17, c = 71000000 d = 90000000000, e = 101, f = 37 g = 25, h = 5

quo1 = 536136904, rem1 = 157

quo2 = 536136904, rem2 = 157
```

## 内存寻址模式

你在第 1 章已经了解到，x86-64 指令集支持多种可用于引用内存中操作数的寻址模式。在本节中，你将研究一个汇编语言函数，该函数演示了如何使用其中一些模式。你还将学习如何在 C++ 函数中初始化汇编语言查找表（LUT）并引用汇编语言全局变量。清单 11-5 展示了示例 `Ch11_05` 的源代码。

```
//------------------------------------------------
//               Ch11_05.h
//------------------------------------------------
#pragma once

// Ch11_05_fasm.asm
extern "C" int MemAddressing_A(int i, int* v1, int* v2, int* v3, int* v4);
extern "C" int g_NumPrimes_A;
extern "C" int g_SumPrimes_A;

//------------------------------------------------
//               Ch11_05.cpp
//------------------------------------------------
#include <stdio.h>
#include <iostream>
#include <cmath>
#include "Ch11_05.h"

static void MemAddressing(void);

int main()
{
    MemAddressing();
```

return 0;

}

static void `MemAddressing`()
{
    const int `w` = 5;
    const char `nl` = '\n';
    const char* `delim` = ", ";

    int `n` = `g_NumPrimes_A`;
    `g_SumPrimes_A` = 0;

    for (int `i` = -1; `i` = `g_NumPrimes_A`; `i`++) {
        // ...
    }
}

```asm
; 将 i 符号扩展，用于地址计算
    movsxd rcx, ecx                      ;符号扩展 i
    mov [rsp+8], rcx                     ;保存 i 的副本（在 rcx 的 home 区域）

; 内存寻址 - 基址寄存器
    mov r11, offset PrimeNums            ;r11 = PrimeNums
    shl rcx, 2                           ;rcx = i * 4
    add r11, rcx                         ;r11 = PrimeNums + i * 4
    mov eax, [r11]                       ;eax = PrimeNums[i]
    mov [rdx], eax                       ;保存到 v1

; 内存寻址 - 基址寄存器 + 变址寄存器
    mov r11, offset PrimeNums            ;r11 = PrimeNums
    mov rcx, [rsp+8]                     ;rcx = i
    shl rcx, 2                           ;rcx = i * 4
    mov eax, [r11+rcx]                   ;eax = PrimeNums[i]
    mov [r8], eax                        ;保存到 v2

; 内存寻址 - 基址寄存器 + 变址寄存器 * 比例因子
    mov r11, offset PrimeNums            ;r11 = PrimeNums
    mov rcx, [rsp+8]                     ;rcx = i
    mov eax, [r11+rcx*4]                 ;eax = PrimeNums[i]
    mov [r9], eax                        ;保存到 v3

; 内存寻址 - 基址寄存器 + 变址寄存器 * 比例因子 + 偏移量
    mov r11, offset PrimeNums-42         ;r11 = PrimeNums - 42
    mov rcx, [rsp+8]                     ;rcx = i
    mov eax, [r11+rcx*4+42]              ;eax = PrimeNums[i]
    mov r10, [rsp+40]                    ;r10 = 指向 v4 的指针
    mov [r10], eax                       ;保存到 v4

; 内存寻址 - RIP 相对寻址
    add [g_SumPrimes_A], eax             ;更新总和

    mov eax, 1                           ;设置成功返回码
    ret

InvalidIndex:
    xor eax, eax                         ;设置错误返回码
    ret
MemAddressing_A endp
end
```

清单 11-5

示例 `Ch11_05`

```
清单 11-5 以文件 `Ch11_05.h` 开头。在 `Ch11_05.h` 的顶部附近，声明了汇编语言函数 `MemAddressing_A()`。紧随其后的是两个全局变量 `g_NumPrimes_A` 和 `g_SumPrimes_A` 的声明。请注意，这两个声明语句都包含了 `"C"` 修饰符，它指示 C++ 编译器使用 C 风格的变量名，而不是 C++ 的修饰名。使用 `"C"` 修饰符的原因是 `g_NumPrimes_A` 和 `g_SumPrimes_A` 都是在汇编语言文件 `Ch11_05_fasm.asm` 中定义的。稍后会详细介绍这一点。

文件 `Ch11_05.cpp` 包含一个名为 `MemAddressing()` 的函数。该函数包含一个简单的 for 循环，用于执行汇编语言函数 `MemAddressing_A()`。请注意，for 循环的索引变量 `i` 被初始化为 -1。这样做是为了测试 `MemAddressing_A()` 中的错误检查代码。出于同样的原因，for 循环的索引变量 `i` 也被允许超过 `g_NumPrimes_A` 的值。

汇编语言函数 `MemAddressing_A()` 使用参数值 `i` 作为索引，访问一个由常量整数组成的简单 LUT，而四个指针参数则用于保存使用不同寻址模式从 LUT 加载的值。

在清单 11-5 的顶部附近，有一条 `.const` 指令。该指令表示一个包含只读数据的内存块的开始。紧跟在 `.const` 指令之后，定义了一个名为 `PrimeNums` 的 LUT。LUT `PrimeNums` 包含 25 个双字整数值。文本 `dword` 是一个汇编器指令，用于分配存储空间并可选择初始化一个双字值。其他汇编器空间存储指令包括 `byte`、`word` 和 `qword`。你也可以使用空间存储的同义词 `dd`、`db`、`dw` 和 `dq`。

语句 `g_NumPrimes_A dword ($ - PrimeNums) / sizeof dword` 为一个双字值分配存储空间，并用 `PrimeNums` 中双字元素的数量对其进行初始化。`$` 字符是一个汇编器符号，等于位置计数器（或从当前内存块起始位置的偏移量）的当前值。从 `$` 中减去 `PrimeNums` 的偏移量，得到 LUT 的字节大小。将此结果除以双字值的字节大小，即可得到正确的元素数量。这些语句模拟了 C++ 中一种常用的技术，用于定义变量并用数组中的元素数量对其进行初始化：

```
const int Values[] = {10, 20, 30, 40, 50};
const int NumValues = sizeof(Values) / sizeof(int);
```

`.const`部分的最后一条语句`public g_NumPrimes_A`将`g_NumPrimes_A`声明为公共符号，以便在其他函数中引用。在当前示例中，`g_NumPrimes`在C++函数`MemAddressing()`中使用。`.data`指令表示一个包含可修改数据的内存块的开始。`g_SumPrimes_A dword ?`语句定义了一个未初始化的（由`?`符号表示）双字变量；随后的语句`public g_SumPrimes_A`使其在其他函数中可访问。

进入函数`MemAddressing_A()`后，首先检查参数值`i`的有效性，因为它将用作LUT`PrimeNums`的索引。`cmp ecx,-1`（比较）指令将包含`i`的ECX的内容与立即数`-1`进行比较。当处理器执行`cmp`指令时，它会从第一个操作数中减去第二个操作数，根据此操作的结果设置状态标志，然后丢弃结果。如果`i <= -1`为真，则随后的`jle InvalidIndex`（如果小于或等于则跳转）指令将程序控制权转移到标签`InvalidIndex`之后的第一条指令。使用类似的指令序列来判断`i`是否过大。`cmp ecx,[g_NumPrimes_A]`指令将ECX与查找表中的元素数量进行比较。如果`i >= g_NumPrimes_A`为真，则程序控制权转移到由`jge`（如果大于或等于则跳转）指令指定的目标位置。

紧跟在`i`的验证之后，`movsxd rcx,ecx`将表索引值符号扩展为64位。正如你很快会看到的，当使用涉及变址寄存器的寻址模式时，通常需要将32位整数符号扩展或零扩展为64位整数。随后的`mov [rsp+8],rcx`将符号扩展后的表索引值的副本保存到栈上的RCX home区域，这样做主要是为了演示栈home区域的使用。

`MemAddressing_A()`中剩余的代码块演示了如何使用各种内存寻址模式访问LUT中的元素。第一个示例使用单个基址寄存器从表中读取一个元素。要使用单个基址寄存器，`MemAddressing_A()`必须显式计算第*i*个表元素的地址，这是通过将`PrimeNums`的起始地址与值`i * 4`相加来实现的。`mov r11,offset PrimeNums`指令将`PrimeNums`的地址加载到R11中。请注意，必须使用`offset`指令；如果没有它，`mov`指令将加载`PrimeNums`的值，而不是其地址。接下来是一条`shl rcx,2`（左移）指令，用于确定第*i*个元素相对于LUT起始位置的偏移量。这里使用了两位移位，因为`PrimeNums`包含双字元素。`add r11,rcx`指令计算最终地址。完成后，使用`mov eax,[r11]`指令读取指定的LUT值。然后将其保存到由参数值`v1`指定的内存位置。

在第二个示例中，使用`BaseReg+IndexReg`内存寻址读取LUT值。此示例与第一个示例类似，不同之处在于处理器在执行`mov eax,[r11+rcx]`指令期间计算最终有效地址。请注意，使用`mov rcx,[rsp+8]`和`shl rcx,2`指令重新计算LUT元素偏移量是多余的，但包含在此处是为了说明栈主存区域的使用。

第三个示例演示了`BaseReg+IndexReg*ScaleFactor`内存寻址的使用。在此示例中，`PrimeNums`的地址和值`i`分别加载到寄存器R11和RCX中。使用`mov eax,[r11+rcx*4]`指令将正确的LUT值加载到EAX中。在第四个（有点牵强的）示例中，演示了`BaseReg+IndexReg*ScaleFactor+Disp`内存寻址。第五个也是最后一个内存寻址模式示例使用`add [g_SumPrimes_A],eax`指令来演示RIP相对寻址。此指令使用内存位置作为目标操作数，更新一个运行总和，该总和最终由C++代码显示。以下是源代码示例`Ch11_05`的结果：

```
i =   -1, rc =    0, v1 =    -1, v2 =    -1, v3 =    -1, v4 =    -1,

i =    0, rc =    1, v1 =     2, v2 =     2, v3 =     2, v4 =     2,

i =    1, rc =    1, v1 =     3, v2 =     3, v3 =     3, v4 =     3,

i =    2, rc =    1, v1 =     5, v2 =     5, v3 =     5, v4 =     5,

i =    3, rc =    1, v1 =     7, v2 =     7, v3 =     7, v4 =     7,

i =    4, rc =    1, v1 =    11, v2 =    11, v3 =    11, v4 =    11,

i =    5, rc =    1, v1 =    13, v2 =    13, v3 =    13, v4 =    13,

i =    6, rc =    1, v1 =    17, v2 =    17, v3 =    17, v4 =    17,

i =    7, rc =    1, v1 =    19, v2 =    19, v3 =    19, v4 =    19,

i =    8, rc =    1, v1 =    23, v2 =    23, v3 =    23, v4 =    23,

i =    9, rc =    1, v1 =    29, v2 =    29, v3 =    29, v4 =    29,

i =   10, rc =    1, v1 =    31, v2 =    31, v3 =    31, v4 =    31,

i =   11, rc =    1, v1 =    37, v2 =    37, v3 =    37, v4 =    37,

i =   12, rc =    1, v1 =    41, v2 =    41, v3 =    41, v4 =    41,

i =   13, rc =    1, v1 =    43, v2 =    43, v3 =    43, v4 =    43,

i =   14, rc =    1, v1 =    47, v2 =    47, v3 =    47, v4 =    47,

i =   15, rc =    1, v1 =    53, v2 =    53, v3 =    53, v4 =    53,

i =   16, rc =    1, v1 =    59, v2 =    59, v3 =    59, v4 =    59,

i =   17, rc =    1, v1 =    61, v2 =    61, v3 =    61, v4 =    61,

i =   18, rc =    1, v1 =    67, v2 =    67, v3 =    67, v4 =    67,

i =   19, rc =    1, v1 =    71, v2 =    71, v3 =    71, v4 =    71,

i =   20, rc =    1, v1 =    73, v2 =    73, v3 =    73, v4 =    73,

i =   21, rc =    1, v1 =    79, v2 =    79, v3 =    79, v4 =    79,

i =   22, rc =    1, v1 =    83, v2 =    83, v3 =    83, v4 =    83,

i =   23, rc =    1, v1 =    89, v2 =    89, v3 =    89, v4 =    89,

i =   24, rc =    1, v1 =    97, v2 =    97, v3 =    97, v4 =    97,

i =   25, rc =    0, v1 =    -1, v2 =    -1, v3 =    -1, v4 =    -1,

g_SumPrimes_A = 1060
```

选择内存寻址模式时应考虑的因素包括：空闲寄存器的数量、数据结构类型（例如，数组、矩阵、C++`struct`等）、内存访问模式以及函数的算法细节。在此应用`KISS`（保持简单，傻瓜）原则并非不合理，因为简单通常能带来更好的性能。

## For 循环

在许多编程语言中，无处不在的for循环可能是最重要的编程结构。下一个源代码示例`Ch11_06`说明了如何使用x86-64指令编写汇编语言for循环。清单11-6显示了此示例的源代码。

```

# 清单 11-6

示例 `Ch11_06` 以文件 `Ch11_06.h` 和 `Ch11_06_misc.cpp` 开头。与前面的示例一样，这些文件包含函数声明和杂项函数。文件 `Ch11_06.cpp` 包含一个名为 `SumElementsI32()` 的函数。此函数执行两个函数 `SumElementsI32_Cpp()` 和 `SumElementsI32_A()`，它们对整数数组的元素求和。函数 `SumElementsI32_Cpp()` 位于文件 `Ch11_06_fcpp.cpp` 中，包含在此示例中用于比较。

清单 11-6 中的最后一个文件 `Ch11_06_fasm.asm` 包含函数 `SumElementsI32_A()`。请注意，此函数需要两个参数值：一个指向 `int` 值数组的指针和一个 `size_t` 类型的元素计数。类型 `size_t` 是 ISO C++ 定义的类型，在 64 位 Visual C++ 程序中对应于 64 位无符号整数。`SumElementsI32_A()` 的第一条指令 `xor eax,eax` 设置 `sum = 0`。接下来是一条 `mov r10,-1` 指令，设置 `i = -1`。

下一个代码块使用汇编语言的 for 循环对数组 `x` 的元素求和。for 循环的第一条指令 `inc r10`（加 1）将 R10（或变量 `i`）的值加 1。需要注意的是，与大多数 x86 算术指令不同，执行 `inc` 指令不会更新 RFLAGS.CF（进位标志）。接下来的指令对 `cmp r10,rdx` 和 `jae Done` 检查 `i >= n` 是否为真。如果 `i >= n` 为真，程序控制权将转移到 `ret` 指令。随后的 `add eax,[rcx+r10*4]` 指令计算 `sum += x[i]`。在此指令中，RCX 指向数组 `x`，R10 包含索引 `i`。由于数组 `x` 中每个元素的大小为四个字节，因此使用了比例因子 `4`。for 循环的最后一条指令 `jmp Loop1` 执行无条件跳转到 `Loop1`。以下是源代码示例 `Ch11_06` 的结果：

```
----- Results for SumElementsI32() -----
x[0] =  139
x[1] = 1244
x[2] = -1851
x[3] = -1207
x[4] = -266
x[5] =  771
x[6] =  -49
x[7] = -457
x[8] =  249
x[9] =  407
x[10] = 1732
x[11] =  503
x[12] = 1109
x[13] = -356
x[14] =  589
x[15] = -1417
x[16] = 1895
x[17] = -178
x[18] = 1266
x[19] = -1407
sum1 = 2716
sum2 = 2716
```

## Ch11_06.h

```cpp
//------------------------------------------------
//               Ch11_06.h
//------------------------------------------------
#pragma once

// Ch11_06_fcpp.cpp
extern int SumElementsI32_Cpp(const int* x, size_t n);

// Ch11_06_fasm.asm
extern "C" int SumElementsI32_A(const int* x, size_t n);

// Ch11_06_misc.cpp
extern void FillArray(int* x, size_t n);
extern void DisplayResults(const int* x, size_t n, int sum1, int sum2);
```

## Ch11_06_misc.cpp

```cpp
//------------------------------------------------
//               Ch11_06_misc.cpp
//------------------------------------------------
#include <iostream>
#include <iomanip>
#include "Ch11_06.h"
#include "MT.h"

void FillArray(int* x, size_t n)
{
    const int min_val = -2000;
    const int max_val = 2000;
    const unsigned int rng_seed = 1337;
    MT::FillArray(x, n, min_val, max_val, rng_seed, true);
}

void DisplayResults(const int* x, size_t n, int sum1, int sum2)
{
    const char nl = '\n';
    std::cout << std::setw(5) << std::setfill(' ');
    for (size_t i = 0; i < n; i++)
        std::cout << "x[" << std::setw(2) << i << "] = " << std::setw(5) << x[i] << nl;
    std::cout << nl;
    std::cout << "sum1 = " << sum1 << nl;
    std::cout << "sum2 = " << sum2 << nl;
}
```

## Ch11_06.cpp

```cpp
//------------------------------------------------
//               Ch11_06.cpp
//------------------------------------------------
#include <iostream>
#include "Ch11_06.h"

static void SumElementsI32(void);

int main()
{
    SumElementsI32();
    return 0;
}

static void SumElementsI32(void)
{
    const size_t n = 20;
    int x[n];
    FillArray(x, n);
    int sum1 = SumElementsI32_Cpp(x, n);
    int sum2 = SumElementsI32_A(x, n);
    DisplayResults(x, n, sum1, sum2);
}
```

## Ch11_06_fcpp.cpp

```cpp
//------------------------------------------------
//               Ch11_06_fcpp.cpp
//------------------------------------------------
#include "Ch11_06.h"

int SumElementsI32_Cpp(const int* x, size_t n)
{
    int sum = 0;
    for (size_t i = 0; i < n; i++)
        sum += x[i];
    return sum;
}
```

## Ch11_06_fasm.asm

```asm
;-------------------------------------------------
;               Ch11_06_fasm.asm
;-------------------------------------------------
    .code

; extern "C" int SumElementsI32_A(const int* x, size_t n);
;
; Description:  The following function calculates the sum of the
;               elements in an integer array using 64-bit x86
;               assembly language.
;
; Receives:     RCX - pointer to integer array
;               RDX - number of elements in the array
; Returns:      EAX - sum of the integer elements

SumElementsI32_A proc
    push rbx

    xor eax,eax                         ;sum = 0
    mov r10,-1                           ;i = -1

Loop1:
    inc r10                              ;i++
    cmp r10,rdx                          ;compare i to n
    jae Done                             ;if i >= n, jump

    add eax,[rcx+r10*4]                  ;sum += x[i]
    jmp Loop1

Done:
    pop rbx
    ret

SumElementsI32_A endp

    end
```

# 条件码

在编写代码实现特定算法时，通常需要确定两个数的最小值或最大值。标准 C++ 库定义了名为 `std::min()` 和 `std::max()` 的两个模板函数来执行这些操作。清单 11-7 中显示的汇编语言代码包含了几个带符号整数最小值和最大值函数的三参数版本。这些函数的目的是说明 `jcc`（条件跳转）和 `cmovcc`（条件移动）指令的用法。

## Ch11_07.h

```cpp
//------------------------------------------------
//               Ch11_07.h
//------------------------------------------------
#pragma once

// Ch11_07_fasm.asm
extern "C" int SignedMin1_A(int a, int b, int c);
extern "C" int SignedMin2_A(int a, int b, int c);
extern "C" int SignedMax1_A(int a, int b, int c);
extern "C" int SignedMax2_A(int a, int b, int c);

// Ch11_07_misc.cpp
void DisplayResult(const char* s1, int a, int b, int c, int result);
```

## Ch11_07_misc.cpp

```cpp
//------------------------------------------------
//               Ch11_07_misc.cpp
//------------------------------------------------
#include <iostream>
#include <iomanip>
#include "Ch11_07.h"

void DisplayResult(const char* s1, int a, int b, int c, int result)
{
    const size_t w = 4;
    std::cout << std::setw(4) << a;
    std::cout << ", " << std::setw(4) << b;
    std::cout << ", " << std::setw(4) << c << " => ";
    std::cout << std::setw(4) << result << '\n';
}
```

## Ch11_07.cpp

```cpp
//------------------------------------------------
//               Ch11_07.cpp
//------------------------------------------------
#include <iostream>
#include "Ch11_07.h"

int main()
{
    // SignedMin1_A, SignedMin2_A, etc. will be tested here.
    return 0;
}
```

# 清单 11-7 示例 Ch11_07

清单 11-7 展示了示例 `Ch11_07` 的源代码。文件 `Ch11_07.h`、`Ch11_07_misc.cpp` 和 `Ch11_07.cpp` 包含了函数声明、测试用例初始化代码以及杂项函数。文件 `Ch11_07_fasm.asm` 中的第一个函数 `SignedMin1_A()` 用于查找三个带符号整数的最小值。初始代码块使用两条指令 `cmp eax,ecx` 和 `jle @F` 来确定 `min(a, b)`。回想一下，你在本章前面见过的 `cmp` 指令，它从目标操作数中减去源操作数，并根据结果设置状态标志；结果不会被保存。`jle`（小于或等于时跳转）指令的操作数 `@F` 是一个汇编器符号，它将最近的向前 `@@` 标签指定为条件跳转的目标（符号 `@B` 可用于向后跳转）。在计算出 `min(a, b)` 之后，下一个代码块使用相同的技术确定 `min(min(a, b), c)`。请注意，在执行 `ret` 指令之前，寄存器 `EAX` 包含最终的最小值。

清单 11-7 中的下一个函数 `SignedMin2_A()` 使用条件移动指令确定三个带符号整数的最小值。`cmovcc` 指令测试指定的条件，如果为真，则将源操作数复制到目标操作数。如果指定的条件为假，则目标操作数不会被改变。如果你仔细检查 `SignedMin2_A()`，你会注意到在 `cmp ecx,edx` 指令之后是一条 `cmovg ecx,edx` 指令。`cmovg`（大于时移动）指令在 `ECX` 大于 `EDX` 时将 `EDX` 的内容复制到 `ECX`。在此示例中，寄存器 `ECX` 和 `EDX` 分别包含参数值 `a` 和 `b`。执行 `cmovg` 指令后，寄存器 `ECX` 包含 `min(a, b)`。随后是另一条 `cmp` 和 `cmovg` 指令序列，该序列产生 `min(min(a, b), c)`。

函数 `SignedMax1_A()` 和 `SignedMax2_A()` 计算带符号最大值。这些函数与 `SignedMin1_A()` 和 `SignedMin2_A()` 之间的唯一区别是所使用的条件码。函数 `SignedMax1_A()` 使用 `jge`（大于或等于时跳转）而不是 `jle`，而 `SignedMax2_A()` 使用 `cmovl`（小于时移动）而不是 `cmovg`。

可以使用以下指令替换轻松创建此示例的最小值和最大值函数的无符号版本：用 `jbe`（低于或等于时跳转）替换 `jle`，用 `jae`（高于或等于时跳转）替换 `jge`，用 `cmova`（高于时移动）替换 `cmovg`，用 `cmovb`（低于时移动）替换 `cmovl`。

## 代码示例

```cpp
#include "Ch11_07.h"

static void SignedMinI32(void);
static void SignedMaxI32(void);

int main()
{
    SignedMinI32();
    SignedMaxI32();
    return 0;
}

static void SignedMinI32()
{
    const char nl = '\n';
    int a, b, c, smin1, smin2;

    // SignedMin examples
    a = 2; b = 15; c = 8;
    smin1 = SignedMin1_A(a, b, c);
    smin2 = SignedMin2_A(a, b, c);
    DisplayResult("SignedMin1_A", a, b, c, smin1);
    DisplayResult("SignedMin2_A", a, b, c, smin2);
```

```assembly
    mov eax,edx                         ;eax = b
@@: cmp eax,r8d                         ;compare max(a, b) and c
    jge @F
    mov eax,r8d                         ;eax = max(a, b, c)
@@: ret
SignedMax1_A endp

;--------------------------------------------------------------------------
; extern "C" int SignedMax2_A(int a, int b, int c);
;--------------------------------------------------------------------------
SignedMax2_A proc
    cmp ecx,edx
    cmovl ecx,edx                       ;ecx = max(a, b)
    cmp ecx,r8d
    cmovl ecx,r8d                       ;ecx = max(a, b, c)
    mov eax,ecx
    ret
SignedMax2_A endp

end
```

## 输出结果

```
SignedMin1_A(   2,   15,    8) =    2
SignedMin2_A(   2,   15,    8) =    2
SignedMin1_A(  -3,  -22,   28) =  -22
SignedMin2_A(  -3,  -22,   28) =  -22
SignedMin1_A(  17,   37,  -11) =  -11
SignedMin2_A(  17,   37,  -11) =  -11
SignedMax1_A(  10,    5,    3) =   10
SignedMax2_A(  10,    5,    3) =   10
SignedMax1_A(  -3,   28,   15) =   28
SignedMax2_A(  -3,   28,   15) =   28
SignedMax1_A( -25,  -37,  -17) =  -17
SignedMax2_A( -25,  -37,  -17) =  -17
```

# 字符串

x86-64 指令集包含若干用于处理和操作字符串的有用指令。在 x86 术语中，字符串是指字节、字、双字或四字组成的连续序列。程序可以使用 x86 字符串指令来处理常规文本字符串，例如“Hello, World”。它们也可以用于对数组元素或内存中类似有序数据结构的元素执行操作。

清单 11-8 展示了示例 `Ch11_08` 的源代码。该示例演示了 `movsd`（从字符串到字符串移动数据，双字）和 `stosd`（存储字符串，双字）指令的使用。源代码示例 `Ch11_08` 还引入了一些新的汇编器指令。

```cpp
//------------------------------------------------
//               Ch11_08.h
//------------------------------------------------
#pragma once

// Ch11_08_fasm.asm
extern "C" void CopyArrayI32_A(int32_t* b, const int32_t* a, size_t n);
extern "C" void FillArrayI32_A(const int32_t* a, int32_t val, size_t n);
```

```cpp
//------------------------------------------------
//               Ch11_08.cpp
//------------------------------------------------
#include <iostream>
#include <iomanip>
#include <cstdint>
#include "Ch11_08.h"

static void CopyArray(void);
static void FillArray(void);

int main()
{
    CopyArray();
    FillArray();
    return 0;
}

static void CopyArray(void)
{
    const size_t n = 10;
    const int32_t a[n] = {100, -200, 300, 400, -500, 600, 700, -800, 900, 1000};
    int32_t b[n] = {0, 0, 0, 0, 0, 0, 0, 0, 0, 0};

    CopyArrayI32_A(b, a, n);

    std::cout << "\n----- Results for CopyArrayI32_A -----\n";
    for (size_t i = 0; i < n; i++)
    {
        std::cout << std::setw(5) << i << ": ";
```

## 清单 11-8

```cpp
std::cout << std::setw(5) << a[i] << " ";
std::cout << std::setw(5) << b[i] << '\n';
}
}

static void FillArray(void)
{
    const int32_t val = -7;
    const size_t n = 10;
    const int32_t a[n] = {0, 0, 0, 0, 0, 0, 0, 0, 0, 0};
    FillArrayI32_A(a, val, n);
    std::cout << "\n----- Results for FillArrayI32_A -----\n";
    for (size_t i = 0; i < n; i++)
    {
        std::cout << std::setw(5) << i << ": ";
        std::cout << std::setw(5) << a[i] << '\n';
    }
}
```

### 示例 Ch11_08

```asm
;-------------------------------------------------
;               Ch11_08_fasm.asm
;-------------------------------------------------
;--------------------------------------------------------------------------
;extern "C" void CopyArrayI32_A(int32_t* b, const int32_t* a, size_t n);
;--------------------------------------------------------------------------
.code
CopyArrayI32_A proc frame
    ; Save non-volatile registers on stack
    push rsi                            ;save rsi
    .pushreg rsi
    push rdi                            ;save rdi
    .pushreg rdi
    .endprolog

    ; Copy the array
    mov rsi,rdx                         ;rsi = source array
    mov rdi,rcx                         ;rdi = destination array
    mov rcx,r8                          ;rcx = element count
    rep movsd                           ;copy the array

    ; Restore non-volatile registers and return
    pop rdi                             ;restore rdi
    pop rsi                             ;restore rsi
    ret
CopyArrayI32_A endp

;-------------------------------------------------------------------------
; extern "C" void FillArrayI32_A(const int32_t* a, int32_t val, size_t n);
;--------------------------------------------------------------------------
FillArrayI32_A proc frame
    ; Save non-volatile registers on stack
    push rdi                            ;save rdi
    .pushreg rdi
    .endprolog

    ; Fill the array
    mov rdi,rcx                         ;rdi = destination array
    mov eax,edx                         ;eax = fill value
    mov rcx,r8                          ;rcx = element count
    rep stosd                           ;fill the array

    ; Restore non-volatile registers and return
    pop rdi                             ;restore rdi
    ret
FillArrayI32_A endp
    end
```

在检查清单 11-8 中的源代码之前，有必要再补充几句关于 Visual C++ 调用约定的说明。你可能已经注意到，本章前面的源代码示例仅使用了完整通用寄存器集的一个子集。原因是 Visual C++ 调用约定将每个通用寄存器指定为易失性或非易失性。函数可以修改任何易失性寄存器的内容，但除非它保存了调用方的原始值，否则不得修改非易失性寄存器中的值。Visual C++ 调用约定将寄存器 RAX、RCX、RDX、R8、R9、R10 和 R11 指定为易失性；其余通用寄存器归类为非易失性。

## 函数序言与结语

x86-64 字符串指令使用非易失性寄存器 RSI 和 RDI，这意味着必须保留它们的值。函数通常会在称为函数序言的代码段中，将其修改的任何非易失性寄存器的值保存在堆栈上。函数结语包含恢复所有已保存的非易失性寄存器值的代码。函数序言和结语也用于执行其他调用约定初始化任务，你将在第 12 章中了解这些内容。

## 源代码示例分析

在清单 11-8 中，文件 `Ch11_08.cpp` 包含一个名为 `CopyArray()` 的函数。该函数为汇编语言函数 `CopyArrayI32_A()` 执行测试用例初始化，该函数用于复制整数数组的元素。类似地，C++ 函数 `FillArray()` 为汇编语言函数 `FillArrayI64_A()` 执行测试用例初始化。该函数将 64 位整数数组中的每个元素设置为相同的值。

文件 `Ch11_08_fasm.asm` 中的第一个函数名为 `CopyArrayI32_A()`。请注意，该函数在其 `proc` 指令中包含一个 `frame` 属性。`frame` 属性表明 `CopyArrayI32_A()` 使用了正式的函数序言。它还启用了额外的指令，这些指令在将通用寄存器保存到堆栈上或函数使用堆栈帧指针时必须使用。第 12 章将更详细地讨论 `frame` 属性和堆栈帧指针。

函数 `CopyArrayI32_A()` 开始执行时，使用 `push rsi`（将值压入堆栈）指令将寄存器 RSI 中的当前值保存到堆栈上。紧跟在 `push rsi` 指令之后的是汇编器指令 `.pushreg rsi`。该指令指示汇编器将关于 `push rsi` 指令的信息保存到一个由汇编器维护的表中，该表用于在异常处理期间展开堆栈。本书不讨论在汇编语言代码中使用异常，但仍需遵守在堆栈上保存寄存器的调用约定要求。寄存器 RDI 也使用 `push rdi` 指令保存到堆栈上。接下来是必需的 `.pushreg rdi` 指令，随后的 `.endprolog` 指令表示 `CopyArrayI32_A()` 函数序言的结束。图 11-3 展示了执行 `push rdi` 指令后堆栈的内容。

![](img/519226_1_En_11_Fig3_HTML.png)

图 11-3

执行 `push rdi` 后 `CopyArrayI32_A()` 中的参数寄存器和堆栈

在其序言之后，`CopyArrayI32_A()` 使用一条 `mov rsi,rdx` 指令，将源数组指针 `a` 加载到寄存器 RSI 中。接下来的 `mov rdi,rcx` 指令将目标数组指针 `b` 加载到寄存器 RDI 中。随后是一条 `mov rcx,r8` 指令，将元素计数 `n` 复制到 RCX。在寄存器 RSI、RDI 和 RCX 初始化之后，`CopyArrayI32_A()` 使用 x86 指令 `rep` `movsd` 将数组 `a` 中的双字元素复制到数组 `b`。这是一条由两部分组成的指令。`movsd` 指令将由寄存器 RSI 指向的双字值复制到由寄存器 RDI 指向的缓冲区。如果 RFLAGS.DF 为零（Visual C++ 程序的默认值），则 `movsd` 会将 RSI 和 RDI 都加 4，从而为下一次双字元素移动更新两个指针。如果 RFLAGS.DF 为 1，则 `movsd` 会将 RSI 和 RDI 都减 4。`rep`（重复字符串操作）是一个指令重复前缀，它从寄存器 RCX 中减 1；然后重复执行 `movsd` 指令，直到 `RCX == 0` 为真。

回想一下，在其序言中，`CopyArrayI32_A()` 使用两条 `push` 指令将调用者的 RSI 和 RDI 寄存器保存在堆栈上。`CopyArrayI32_A()` 的结语使用指令 `pop rdi`（从堆栈弹出值）和 `pop rsi` 来恢复调用者的 RDI 和 RSI 寄存器。在结语中从堆栈弹出非易失性寄存器的顺序*必须与*它们在序言中被保存的顺序相反。在恢复非易失性寄存器之后，是一条 `ret` 指令，它将程序控制权交还给调用函数。

**注意**

考虑到函数序言和结语中发生的堆栈操作，显而易见，如果未能正确保存或恢复非易失性寄存器，很可能会导致程序崩溃（如果返回地址不正确），或者导致难以定位的隐蔽软件错误。

`Ch11_08_fasm.asm` 中的另一个函数名为 `FillArrayI32_A()`。此函数使用 `rep stosd` 指令将双字数组的每个元素设置为一个常量值。函数 `FillArrayI32_A()` 开始执行时，使用一条 `push rdi` 指令将调用者的 RDX 寄存器保存在堆栈上。在必要的汇编器指令之后，`FillArrayI32_A()` 使用一条 `mov rdi,rcx` 指令将数组 `a` 的地址加载到寄存器 RDI 中。下一条指令 `mov eax,edx` 将填充值 `val` 加载到寄存器 EAX 中。随后是一条 `mov rcx,r8` 指令，将元素计数加载到寄存器 RCX 中。`stosd` 指令将寄存器 EAX 的内容复制到由寄存器 RDI 指向的内存位置。然后它将 RDI 加 4（RFLAGS.DF = 0）或减 4（RFLAGS.DF = 1）。`rep` 前缀从 RCX 中减 1，并重复执行 `stosd` 指令，直到 `RCX == 0` 为真。以下是源代码示例 Ch11_08 的结果：

```
----- Results for CopyArrayI32_A -----

0:   100   100
1:  -200  -200
2:   300   300
3:   400   400
4:  -500  -500
5:   600   600
6:   700   700
7:  -800  -800
8:   900   900
9:  1000  1000

----- Results for FillArrayI32_A -----

0:    -7
1:    -7
2:    -7
3:    -7
4:    -7
5:    -7
6:    -7
7:    -7
8:    -7
9:    -7
```

源代码示例 `Ch11_08` 演示了使用 `movsd` 和 `stosd` 指令进行双字元素的移动和存储。你也可以使用字节（`movsb` 和 `stosb`）、字（`movsw` 和 `stosw`）或四字（`movsq` 和 `stosq`）元素来执行 x86 字符串移动和存储。x86 指令集还包括执行字符串比较（`cmpsX`）、加载（`lodsX`）和扫描（`scasX`）的指令。前面助记符中使用的 `X` 是 `b`（字节）、`w`（字）、`d`（双字）或 `q`（四字）的占位符。`cmpsX` 和 `scasX` 指令可以与 `repe`（重复直到 `RCX == 0 || RFLAGS.ZF == 0`）前缀或 `repne`（重复直到 `RCX == 0 || RFLAGS.ZF == 1`）前缀一起使用。你可以查阅附录 B 中列出的 AMD 和 Intel 编程参考手册，以获取有关 x86 字符串指令的更多信息。

## 总结

表 11-1 总结了本章介绍的 x86 汇编语言指令。该表还包括密切相关的指令。在继续下一章之前，请确保你理解表 11-1 中所示每条指令执行的操作。你可能还想查阅附录 B 中列出的 AMD 和 Intel 编程参考手册，以获取有关这些指令的更多信息。这些文档包含了关于每条 x86 汇编语言指令的有效操作数、内存寻址模式和状态标志的重要细节。

### 表 11-1 第 11 章的 X86 汇编语言指令总结

| 指令助记符 | 描述 |
| --- | --- |
| `add` | 整数加法 |
| `and` | 按位逻辑与 |
| `call` | 调用过程/函数 |
| `cbw` | 将字节符号扩展为字 |
| `cdq` | 将双字符号扩展为四字 |
| `cwd` | 将字符号扩展为双字 |
| `cqo` | 将四字符号扩展为双四字 |
| `cmovcc` | 条件移动 |
| `cmps[b\|w\|d\|q]` | 比较字符串 |
| `cmp` | 比较整数 |
| `dec` | 整数减 1 |
| `div` | 整数除法（无符号） |
| `inc` | 整数加 1 |
| `idiv` | 整数除法（有符号） |
| `imul` | 整数乘法（有符号） |
| `lods[b\|w\|d\|q]` | 加载字符串 |
| `jcc` | 跳转（条件） |
| `jmp` | 跳转（无条件） |
| `mov` | 移动数据 |
| `movs[b\|w\|d\|q]` | 移动字符串 |
| `movsx[d]` | 带符号扩展的移动 |
| `movzx` | 带零扩展的移动 |
| `mul` | 整数乘法（无符号） |
| `neg` | 整数取反（2 的补码） |
| `not` | 整数取反（1 的补码） |
| `or` | 按位逻辑包含性或 |
| `pop` | 从堆栈弹出值 |
| `push` | 将值压入堆栈 |
| `rep`, `rep[e\|z\|ne\|nz]` | 字符串重复前缀 |
| `ret` | 从过程/函数返回 |
| `sar` | 算术右移 |
| `scas[b\|w\|d\|q]` | 扫描字符串 |
| `shl` | 逻辑左移 |
| `shr` | 逻辑右移 |
| `stos[b\|w\|d\|q]` | 存储字符串 |
| `sub` | 整数减法 |
| `xor` | 按位逻辑异或 |

# 12. 核心汇编语言编程：第 2 部分

在上一章中，你了解了 x86-64 汇编语言编程的基础知识。你学习了如何使用执行整数加法、减法、乘法和除法的基础指令。你还获得了关于内存寻址模式、条件码和汇编语言编程语法的宝贵知识。你即将阅读的本章是上一章的延续。讨论的主题包括标量浮点运算、比较和转换。本章还提供了关于 Visual C++ 调用约定的更多细节，包括易失性和非易失性寄存器、栈帧以及函数序言和结语。

## 标量浮点运算

除了 SIMD 功能外，AVX 还包含执行标量浮点运算的指令，包括基本算术、比较和转换。许多现代程序使用 AVX 标量浮点指令，而非传统的 SSE2 或 x87 FPU 指令。其主要原因是大多数 AVX 指令采用三个操作数：两个非破坏性源操作数和一个目标操作数。使用非破坏性源操作数通常能减少函数必须执行的寄存器间传输次数，从而生成更高效的代码。在本节中，你将学习如何使用 AVX 编写执行标量浮点运算的函数，以及如何在 C++ 和汇编语言函数之间传递浮点参数和返回值。

### 单精度运算

清单 12-1 展示了示例 `Ch12_01` 的源代码。该示例演示了如何使用 AVX 和单精度浮点值在华氏度和摄氏度之间进行温度转换，并说明了如何在汇编语言函数中定义和使用浮点常量。

```cpp
//               Ch12_01.h
//------------------------------------------------
#pragma once

// Ch12_01_fasm.asm
extern "C" float ConvertFtoC_Aavx(float deg_f);
extern "C" float ConvertCtoF_Aavx(float deg_c);
```

```cpp
//               Ch12_01.cpp
//------------------------------------------------
#include <iostream>
#include <iomanip>
#include "Ch12_01.h"

static void ConvertFtoC(void);
static void ConvertCtoF(void);

int main()
{
    ConvertFtoC();
    ConvertCtoF();
    return 0;
}

static void ConvertFtoC(void)
{
    const size_t w = 10;
    float deg_fvals[] = {-459.67f, -40.0f, 0.0f, 32.0f, 72.0f, 98.6f, 212.0f};
    size_t n = sizeof(deg_fvals) / sizeof(float);

    std::cout << "\n-------- ConvertFtoC Results --------\n";
    std::cout << std::fixed << std::setprecision(4);
    for (size_t i = 0; i < n; i++)
    {
        float deg_c = ConvertFtoC_Aavx(deg_fvals[i]);
        std::cout << "  i: " << i << "  ";
        std::cout << "f: " << std::setw(w) << deg_fvals[i] << "  ";
        std::cout << "c: " << std::setw(w) << deg_c << '\n';
    }
}

static void ConvertCtoF(void)
{
    const size_t w = 10;
    float deg_cvals[] = {-273.15f, -40.0f, -17.777778f, 0.0f, 25.0f, 37.0f, 100.0f};
    size_t n = sizeof(deg_cvals) / sizeof(float);

    std::cout << "\n-------- ConvertCtoF Results --------\n";
    std::cout << std::fixed << std::setprecision(4);
    for (size_t i = 0; i < n; i++)
    {
        float deg_f = ConvertCtoF_Aavx(deg_cvals[i]);
        std::cout << "  i: " << i << "  ";
        std::cout << "c: " << std::setw(w) << deg_cvals[i] << "  ";
        std::cout << "f: " << std::setw(w) << deg_f << '\n';
    }
}
```

```assembly
;               Ch12_01_fasm.asm
;-------------------------------------------------
.const
r4_ScaleFtoC   real4 0.55555556                ; 5 / 9
```

# AVX浮点运算示例解析

## 清单 12-1：示例 Ch12_01

```asm
r4_ScaleCtoF   real4 1.8                       ; 9 / 5

r4_32p0        real4 32.0

;--------------------------------------------------------------------------

; extern "C" float ConvertFtoC_Aavx(float deg_f);

;--------------------------------------------------------------------------

.code

ConvertFtoC_Aavx proc

vmovss xmm1,[r4_32p0]               ;xmm1 = 32

vsubss xmm2,xmm0,xmm1               ;xmm2 = f - 32

vmovss xmm1,[r4_ScaleFtoC]          ;xmm1 = 5 / 9

vmulss xmm0,xmm2,xmm1               ;xmm0 = (f - 32) * 5 / 9

ret

ConvertFtoC_Aavx endp

;--------------------------------------------------------------------------

; extern "C" float ConvertCtoF_Aavx(float deg_c);

;--------------------------------------------------------------------------

ConvertCtoF_Aavx proc

vmulss xmm0,xmm0,[r4_ScaleCtoF]     ;xmm0 = c * 9 / 5

vaddss xmm0,xmm0,[r4_32p0]          ;xmm0 = c * 9 / 5 + 32

ret

ConvertCtoF_Aavx endp

end
```

在清单 12-1 中，头文件 `Ch12_01.h` 包含了函数 `ConvertFtoC_Aavx()` 和 `ConvertCtoF_Aavx()` 的声明语句。请注意，这些函数需要一个 `float` 类型的参数，并且两个函数都返回一个 `float` 类型的值。文件 `Ch12_02.cpp` 包含一个名为 `ConvertFtoC()` 的函数，该函数为 `ConvertFtoC_Aavx()` 进行测试用例初始化，并显示计算结果。文件 `Ch12_02.cpp` 还包含函数 `ConvertCtoF()`，它是 `ConvertFtoC()` 的摄氏度转华氏度对应函数。

`Ch12_01_fasm.asm` 中的汇编语言代码以一个 `.const` 节开始，该节定义了将温度值从华氏度转换为摄氏度以及反向转换所需的常量。文本 `real4` 是一个 MASM 指令，用于为单精度浮点值分配存储空间（指令 `real8` 可用于双精度浮点值）。`.const` 节之后是函数 `ConvertFtoC_Aavx()` 的代码。该函数的第一条指令 `vmovss xmm1,[r4_32p0]`（移动或合并标量单精度浮点值^(¹)）将单精度浮点值 `32.0` 从内存加载到寄存器 `xmm1` 中（更精确地说，是加载到 `xmm1[31:0]`）。这里使用了内存操作数，因为 AVX 不支持对标量浮点常量使用立即操作数。

根据 Visual C++ 调用约定，前四个浮点参数值使用寄存器 `xmm0`、`xmm1`、`xmm2` 和 `xmm3` 传递给函数。这意味着在进入函数 `ConvertFtoC_Aavx()` 时，寄存器 `xmm0` 包含参数值 `deg_f`。执行 `vmovss` 指令后，`vsubss xmm2,xmm0,xmm1`（减去标量单精度浮点值）指令计算 `deg_f - 32.0` 并将结果保存在 `xmm2[31:0]` 中。执行 `vsubss` 不会修改源操作数 `xmm0` 和 `xmm1` 的内容。但是，该指令会将 `xmm0[127:32]` 的位复制到 `xmm2[127:32]`（其他 AVX 标量算术指令也会执行此复制操作）。接下来的 `vmovss xmm1,[r4_ScaleFtoC]` 将常量值 `0.55555556`（或 5 / 9）加载到寄存器 `xmm1` 中。随后是一条 `vmulss xmm0,xmm2,xmm1`（乘以标量单精度浮点值）指令，该指令计算 `(deg_f - 32.0) * 0.55555556` 并将结果（即转换后的摄氏温度）保存在 `xmm0` 中。Visual C++ 调用约定指定寄存器 `xmm0` 用于浮点返回值。由于返回值已在 `xmm0` 中，因此无需额外的 `vmovss` 指令。

接下来是汇编语言函数 `ConvertCtoF_Aavx()`。该函数的代码与 `ConvertFtoC_Aavx()` 略有不同，区别在于 AVX 标量浮点算术指令使用内存操作数来引用所需的转换常量。在进入 `ConvertCtoF_Aavx()` 时，寄存器 `xmm0` 包含参数值 `deg_c`。指令 `vmulss xmm0,xmm0,[r4_ScaleCtoF]` 计算 `deg_c * 1.8`。随后是一条 `vaddss xmm0,xmm0,[r4_32p0]`（加上标量单精度浮点值）指令，该指令计算 `deg_c * 1.8 + 32.0`。此时应注意，`ConvertFtoC_Aavx()` 和 `ConvertCtoF_Aavx()` 都不会对物理上不可能的参数值（例如，-1000 华氏度的温度）执行任何有效性检查。此类检查需要浮点比较指令，你将在本章后面学习这些指令。

## 示例 Ch12_01 运行结果

以下是源代码示例 `Ch12_01` 的结果：

```
-------- ConvertFtoC 结果 --------

i: 0  f:  -459.6700  c:  -273.1500

i: 1  f:   -40.0000  c:   -40.0000

i: 2  f:     0.0000  c:   -17.7778

i: 3  f:    32.0000  c:     0.0000

i: 4  f:    72.0000  c:    22.2222

i: 5  f:    98.6000  c:    37.0000

i: 6  f:   212.0000  c:   100.0000

-------- ConvertCtoF 结果 --------

i: 0  c:  -273.1500  f:  -459.6700

i: 1  c:   -40.0000  f:   -40.0000

i: 2  c:   -17.7778  f:     0.0000

i: 3  c:     0.0000  f:    32.0000

i: 4  c:    25.0000  f:    77.0000

i: 5  c:    37.0000  f:    98.6000

i: 6  c:   100.0000  f:   212.0000
```

### 双精度算术

清单 12-2 展示了示例 `Ch12_02` 的源代码。此示例使用 AVX 标量算术和双精度浮点值计算 3D 距离。

```cpp
//------------------------------------------------
//               Ch12_02.h
//------------------------------------------------
#pragma once

// Ch12_02_fcpp.cpp
extern double CalcDistance_Cpp(double x1, double y1, double z1, double x2,
                               double y2, double z2);

// Ch12_02_fasm.asm
extern "C" double CalcDistance_Aavx(double x1, double y1, double z1, double x2,
                                    double y2, double z2);

// Ch12_02_misc.cpp
extern void InitArrays(double* x, double* y, double* z, size_t n,
                       unsigned int rng_seed);

//------------------------------------------------
//               Ch12_02.cpp
//------------------------------------------------
#include <cstdio>
#include <cstdlib>
#include "Ch12_02.h"

static void CalcDistance(void);

int main()
{
    CalcDistance();
    return 0;
}
```

## 代码实现

### C++ 端代码

```cpp
static void CalcDistance(void)
{
    const size_t n = 20;

    double x1[n], y1[n], z1[n], dist1[n];
    double x2[n], y2[n], z2[n], dist2[n];

    InitArrays(x1, y1, z1, n, 29);
    InitArrays(x2, y2, z2, n, 37);

    for (size_t i = 0; i < n; i++)
    {
        dist1[i] = CalcDistance_Cpp(x1[i], y1[i], z1[i], x2[i], y2[i], z2[i]);
        dist2[i] = CalcDistance_Aavx(x1[i], y1[i], z1[i], x2[i], y2[i], z2[i]);
    }

    size_t w1 = 3, w2 = 8;
    std::cout << std::fixed;

    for (size_t i = 0; i < n; i++)
    {
        std::cout << "i: " << std::setw(w1) << i << "  ";
        std::cout << std::setprecision(0);
        std::cout << "p1(";
        std::cout << std::setw(w1) << x1[i] << ",";
        std::cout << std::setw(w1) << y1[i] << ",";
        std::cout << std::setw(w1) << z1[i] << ") | ";
        std::cout << "p2(";
        std::cout << std::setw(w1) << x2[i] << ",";
        std::cout << std::setw(w1) << y2[i] << ",";
        std::cout << std::setw(w1) << z2[i] << ") | ";
        std::cout << std::setprecision(4);
        std::cout << "dist1: " << std::setw(w2) << dist1[i] << " | ";
        std::cout << "dist2: " << std::setw(w2) << dist2[i] << '\n';
    }
}
```

### 汇编端实现

`;-------------------------------------------------`
`;               Ch12_02_fasm.asm`
`;-------------------------------------------------`

`;--------------------------------------------------------------------------`
`; extern "C" double CalcDistance_Aavx(double x1, double y1, double z1, double x2,`
`;   double y2, double z2);`
`;--------------------------------------------------------------------------`

```asm
.code
CalcDistance_Aavx proc
    ; 从栈中加载参数
    vmovsd xmm4,real8 ptr [rsp+40]      ;xmm4 = y2
    vmovsd xmm5,real8 ptr [rsp+48]      ;xmm5 = z2

    ; 计算坐标距离的平方
    vsubsd xmm0,xmm3,xmm0               ;xmm0 = x2 - x1
    vmulsd xmm0,xmm0,xmm0               ;xmm0 = (x2 - x1) * (x2 - x1)
    vsubsd xmm1,xmm4,xmm1               ;xmm1 = y2 - y1
    vmulsd xmm1,xmm1,xmm1               ;xmm1 = (y2 - y1) * (y2 - y1)
    vsubsd xmm2,xmm5,xmm2               ;xmm2 = z2 - z1
    vmulsd xmm2,xmm2,xmm2               ;xmm2 = (z2 - z1) * (z2 - z1)

    ; 计算最终距离
    vaddsd xmm3,xmm0,xmm1
    vaddsd xmm4,xmm2,xmm3               ;xmm4 = 平方和
    vsqrtsd xmm0,xmm0,xmm4              ;xmm0 = 最终距离值
    ret
CalcDistance_Aavx endp
end
```

## 示例与结果

清单 12-2 示例 Ch12_02

两个 3D 点之间的欧几里得距离可以使用以下公式计算：

![$$ dist=\sqrt{{\left({x}_2-{x}_1\right)}²+{\left({y}_2-{y}_1\right)}²+{\left({z}_2-{z}_1\right)}²} $$](img/519226_1_En_12_Chapter_TeX_Equa.png)

如果你检查函数`CalcDistance_Aavx()`的声明，你会注意到它指定了六个`double`类型的参数值。参数值`x1`、`y1`、`z1`和`x2`分别通过寄存器`XMM0`、`XMM1`、`XMM2`和`XMM3`传递。最后两个参数值`y2`和`z2`则通过栈传递，如图 12-1 所示。请注意，该图仅显示了每个`XMM`寄存器的低四字（bits 63:0）；每个`XMM`寄存器的高四字（bits 127:64）是未定义的。寄存器`RCX`、`RDX`、`R8`和`R9`也是未定义的，因为`CalcDistance_Aavx()`没有使用任何整数或指针参数。

![](img/519226_1_En_12_Fig1_HTML.png)

图 12-1 进入`CalcDistance_Aavx()`时的栈布局和参数寄存器

函数`CalcDistance_Aavx()`以一条`vmovsd xmm4,real8 ptr [rsp+40]`（移动或合并标量双精度浮点值^(²)）指令开始，该指令从栈中将参数值`y2`加载到寄存器`XMM4`（更精确地说是加载到`XMM4[63:0]`）。接下来是一条`vmovsd xmm5,real8 ptr [rsp+48]`指令，将参数值`z2`加载到寄存器`XMM5`。接下来的两条指令`vsubsd xmm0,xmm3,xmm0`（标量双精度浮点值减法）和`vmulsd xmm0,xmm0,xmm0`（标量双精度浮点值乘法）计算`(x2 – x1) * (x2 – x1)`。然后使用类似的指令序列来计算`(y2 – y1) * (y2 – y1)`和`(z2 – z1) * (z2 – z1)`。接着是两条`vaddsd`（标量双精度浮点值加法）指令，用于对三个坐标的平方求和。一条`vsqrtsd xmm0,xmm0,xmm4`（计算标量双精度浮点值的平方根）指令计算最终的距离。需要注意的是，`vsqrtsd`计算的是其*第二个*源操作数的平方根。与其他标量双精度浮点算术指令一样，`vsqrtsd`也会将其第一个源操作数的 bits 127:64 复制到目标操作数的相同位位置。以下是示例 Ch12_02 的结果：

```
i:   0  p1( 24,  4, 45) | p2(  8, 45, 20) | dist1:  50.6162 | dist2:  50.6162
i:   1  p1( 54, 59, 33) | p2( 22, 20, 81) | dist1:  69.6348 | dist2:  69.6348
i:   2  p1( 25, 23, 61) | p2( 83, 20, 44) | dist1:  60.5145 | dist2:  60.5145
i:   3  p1( 83,  4, 22) | p2( 98, 20, 62) | dist1:  45.6180 | dist2:  45.6180
i:   4  p1( 81, 21, 12) | p2( 73, 49, 64) | dist1:  59.5987 | dist2:  59.5987
i:   5  p1( 81, 97, 22) | p2( 70, 48, 45) | dist1:  55.2359 | dist2:  55.2359
i:   6  p1( 24, 62, 77) | p2( 20, 32, 15) | dist1:  68.9928 | dist2:  68.9928
i:   7  p1( 97, 81, 45) | p2( 20, 79, 18) | dist1:  81.6211 | dist2:  81.6211
```

## x86-AVX 指令说明

许多 x86-AVX 算术指令助记符的最后两个字母表示操作数类型。你已经见过执行标量单精度和双精度浮点数加法的指令 `vaddss` 和 `vaddsd`。在这些指令中，后缀 `ss` 和 `sd` 分别表示标量单精度和双精度值。X86-AVX 指令也使用助记符后缀 `ps` 和 `pd` 来表示打包的单精度和双精度值。处理多种数据类型的 x86-AVX 指令通常会在其助记符中包含多个数据类型字符。

### 比较

清单 12-3 展示了示例 `Ch12_03` 的源代码，该示例演示了浮点比较指令 `vcomiss`（比较标量单精度浮点值）的使用。`vcomiss` 指令比较两个单精度浮点值，并在 `RFLAGS` 中设置状态标志，以指示小于、等于、大于或无序的结果。`vcomisd`（比较标量双精度浮点值）指令是 `vcomiss` 的双精度对应指令。

#### 清单 12-3 示例 `Ch12_03`

```cpp
//------------------------------------------------
//               Ch12_03.h
//------------------------------------------------
#pragma once

#include <cstddef>
#include <cstdint>

// Ch12_03_fasm.asm
extern "C" void CompareF32_Aavx(float a, float b, uint8_t* results);

// Ch12_03_misc.cpp
extern void DisplayResults(float a, float b, const uint8_t* cmp_results);

// 其他常量
const size_t c_NumCmpOps = 7;

//------------------------------------------------
//               Ch12_03.cpp
//------------------------------------------------
#include <iostream>
#include <limits>
#include <iomanip>
#include <cstring>
#include "Ch12_03.h"

static void CompareF32(void);

int main()
{
    CompareF32();
    return 0;
}

static void CompareF32(void)
{
    const size_t n = 6;
    float a[n] {120.0, 250.0, 300.0, -18.0, -81.0, 42.0};
    float b[n] {130.0, 240.0, 300.0, 32.0, -100.0, 42.0};

    // 设置 NAN 测试值
    b[n - 1] = std::numeric_limits<float>::quiet_NaN();

    std::cout << std::fixed << std::setprecision(1);
    std::cout << "----- Results for CompareF32 -----\n\n";

    for (size_t i = 0; i < n; i++)
    {
        uint8_t results[c_NumCmpOps];
        memset(results, 0, sizeof(results));

        CompareF32_Aavx(a[i], b[i], results);

        std::cout << "a = " << a[i] << ", b = " << b[i] << "\n";
        DisplayResults(a[i], b[i], results);
        std::cout << "\n";
    }
}

// Ch12_03_misc.cpp
#include <iostream>
#include <iomanip>
#include <cstring>
#include "Ch12_03.h"

void DisplayResults(float a, float b, const uint8_t* cmp_results)
{
    const char* cmp_str[7] = {"UO", "LT", "LE", "EQ", "NE", "GT", "GE"};

    for (size_t i = 0; i < c_NumCmpOps; i++)
    {
        std::cout << cmp_str[i] << "=" << (int)cmp_results[i] << "    ";
    }
}

; Ch12_03_fasm.asm

.code

CompareF32_Aavx proc public

; CompareF32_Aavx 演示了如何使用 vcomiss 指令
; 对两个单精度浮点数进行比较。
;
; 输入参数：
;   xmm0 - 单精度浮点值 a
;   xmm1 - 单精度浮点值 b
;   r8   - 指向 uint8_t 数组的指针，用于存储结果
;
; 输出参数：
;   结果数组被填充以下关系标志：
;   byte ptr [r8+0] : 如果 a 无序则设置 (UO)
;   byte ptr [r8+1] : 如果 a < b 则设置 (LT)
;   byte ptr [r8+2] : 如果 a <= b 则设置 (LE)
;   byte ptr [r8+3] : 如果 a == b 则设置 (EQ)
;   byte ptr [r8+4] : 如果 a != b 则设置 (NE)
;   byte ptr [r8+5] : 如果 a > b 则设置 (GT)
;   byte ptr [r8+6] : 如果 a >= b 则设置 (GE)

vcomiss xmm0,xmm1           ;比较 a 和 b
setp byte ptr [r8]           ;如果无序则设置字节 (NaN)
setb byte ptr [r8+1]         ;如果 a < b 则设置字节
setbe byte ptr [r8+2]        ;如果 a <= b 则设置字节
setz byte ptr [r8+3]         ;如果 a == b 则设置字节
setnz byte ptr [r8+4]        ;如果 a != b 则设置字节
seta byte ptr [r8+5]         ;如果 a > b 则设置字节
setae byte ptr [r8+6]        ;如果 a >= b 则设置字节

ret

CompareF32_Aavx endp

end
```

函数 `CompareF32_Aavx()` 接受三个参数值：两个 `float` 类型值和一个指向 `uint8_t` 值数组（用于存储结果）的指针。`CompareF32_Aavx()` 的第一条指令 `vcomiss xmm0,xmm1` 执行参数值 `a` 和 `b` 的单精度浮点比较。请注意，这些值分别通过寄存器 `XMM0` 和 `XMM1` 传递给 `CompareF32_Aavx()`。执行 `vcomiss` 会根据表 12-1 设置 `RFLAGS.ZF`、`RFLAGS.PF` 和 `RFLAGS.CF`。这些状态标志的设置便于使用条件指令 `cmovcc`、`jcc` 和 `setcc`（按条件设置字节），如表 12-2 所示。

#### 表 12-1 `vcomis[d|s]` 设置的状态标志

| 条件 | `RFLAGS.ZF` | `RFLAGS.PF` | `RFLAGS.CF` |
| --- | --- | --- | --- |
| `XMM0 > XMM1` | 0 | 0 | 0 |
| `XMM0 == XMM1` | 1 | 0 | 0 |
| `XMM0 < XMM1` | 0 | 0 | 1 |
| `无序` | 1 | 1 | 1 |

#### 表 12-2 执行 `vcomis[d|s]` 后的条件码

| 关系运算符 | 条件码 | `RFLAGS` 测试条件 |
| --- | --- | --- |
| `XMM0 < XMM1` | 低于 (`b`) | `CF == 1` |
| `XMM0 <= XMM1` | 低于或等于 (`be`) | `CF == 1 \|\| ZF == 1` |
| `XMM0 == XMM1` | 等于 (`e` 或 `z`) | `ZF == 1` |
| `XMM0 != XMM1` | 不等于 (`ne` 或 `nz`) | `ZF == 0` |
| `XMM0 > XMM1` | 高于 (`a`) | `CF == 0 && ZF == 0` |
| `XMM0 >= XMM1` | 高于或等于 (`ae`) | `CF == 0` |
| `无序` | 奇偶校验 (`p`) | `PF == 1` |

需要注意的是，表 12-1 中显示的状态标志仅在浮点异常被屏蔽时（Visual C++ 和大多数其他 C++ 编译器的默认状态）才会被设置。如果浮点无效操作或非规格化异常未被屏蔽（`MXCSR.IM = 0` 或 `MXCSR.DM = 0`），并且其中一个比较操作数是 QNaN、SNaN 或非规格化数，处理器将生成异常，而不会更新 `RFLAGS` 中的状态标志。

执行 `vcomiss xmm0,xmm1` 指令后，`CompareF32_Aavx()` 使用一系列 `setcc` 指令来突出显示表 12-2 中所示的关系运算符。`setp byte ptr [r8]` 指令在 `RFLAGS.PF` 被置位（即其中一个操作数为 QNaN 或 SNaN）时，将 `R8` 指向的目标操作数字节设置为 1；否则，目标操作数字节设置为 0。如果比较是有序的，`CompareF32_Aavx()` 中其余的 `setcc` 指令会通过将数组 `results` 中的每个条目设置为 0 或 1 来保存所有可能的比较结果。如前所述，函数也可以在执行 `vcomis[d|s]` 指令后使用 `jcc` 或 `cmovcc` 指令，根据浮点比较的结果执行条件跳转或移动。

以下是源代码示例 `Ch12_03` 的输出：

```
----- Results for CompareF32 -----

a = 120, b = 130
UO=0    LT=1    LE=1    EQ=0    NE=1    GT=0    GE=0

a = 250, b = 240
UO=0    LT=0    LE=0    EQ=0    NE=1    GT=1    GE=1

a = 300, b = 300
UO=0    LT=0    LE=1    EQ=1    NE=0    GT=0    GE=1

a = -18, b = 32
UO=0    LT=1    LE=1    EQ=0    NE=1    GT=0    GE=0

a = -81, b = -100
UO=0    LT=0    LE=0    EQ=0    NE=1    GT=1    GE=1

a = 42, b = nan
UO=1    LT=0    LE=0    EQ=0    NE=1    GT=0    GE=0
```

### 测试结果
UO=0 LT=0 LE=0 EQ=0 NE=1 GT=1 GE=1

a = 300, b = 300

UO=0 LT=0 LE=1 EQ=1 NE=0 GT=0 GE=1

a = -18, b = 32

UO=0 LT=1 LE=1 EQ=0 NE=1 GT=0 GE=0

a = -81, b = -100

UO=0 LT=0 LE=0 EQ=0 NE=1 GT=1 GE=1

a = 42, b = nan

UO=1 LT=0 LE=0 EQ=0 NE=0 GT=0 GE=0

## 转换

大多数 C++ 程序都会执行类型转换。例如，通常需要将单精度或双精度浮点值强制转换为整数，反之亦然。函数也可能需要将单精度浮点值提升为双精度，或将双精度浮点值缩小为单精度。AVX 包含几条使用标量或打包操作数执行转换的指令。清单 12-4 显示了示例 `Ch12_04` 的源代码。此示例说明了 AVX 标量转换指令的使用。源代码示例 `Ch12_04` 还介绍了宏，并解释了如何更改 `MXCSR` 寄存器中的舍入控制位。

```cpp
//               Ch12_04.h

#pragma once

// 用于数据交换的简单联合体
union Uval
{
    int32_t m_I32;
    int64_t m_I64;
    float m_F32;
    double m_F64;
};

// 枚举 CvtOp 中值的顺序必须与 .asm 文件中定义的跳转表匹配
enum class CvtOp : unsigned int
{
    I32_F32,       // int32_t 到 float
    F32_I32,       // float 到 int32_t
    I32_F64,       // int32_t 到 double
    F64_I32,       // double 到 int32_t
    I64_F32,       // int64_t 到 float
    F32_I64,       // float 到 int64_t
    I64_F64,       // int64_t 到 double
    F64_I64,       // double 到 int64_t
    F32_F64,       // float 到 double
    F64_F32,       // double 到 float
};

// 舍入控制的枚举类型
enum class RC : unsigned int
{
    Nearest, Down, Up, Zero     // 不要更改顺序
};

// Ch12_04_fasm.asm
extern "C" bool ConvertScalar_Aavx(Uval* a, Uval* b, CvtOp cvt_op, RC rc);
```

```cpp
//               Ch12_04.cpp

#include <iostream>
#include <iomanip>
#include <limits>
#include <cmath>
#include <string>
#define _USE_MATH_DEFINES
#include <math.h>
#include "Ch12_04.h"

const std::string c_RcStrings[] = {"Nearest", "Down", "Up", "Zero"};
const RC c_RcVals[] = {RC::Nearest, RC::Down, RC::Up, RC::Zero};
const size_t c_NumRC = sizeof(c_RcVals) / sizeof (RC);

static void ConvertScalars(void);

int main()
{
    ConvertScalars();
    return 0;
}

static void ConvertScalars(void)
{
    const char nl = '\n';
    Uval src1, src2, src3, src4, src5, src6, src7;
    src1.m_F32 = (float)M_PI;
    src2.m_F32 = (float)-M_E;
    src3.m_F64 = M_SQRT2;
    src4.m_F64 = M_SQRT1_2;
    src5.m_F64 = 1.0 + DBL_EPSILON;
    src6.m_I32 = std::numeric_limits<int32_t>::max();
    src7.m_I64 = std::numeric_limits<int64_t>::max();

    std::cout << std::fixed << std::setprecision(8);

    for (size_t rc_idx = 0; rc_idx < c_NumRC; ++rc_idx)
    {
        RC rc = c_RcVals[rc_idx];
        std::cout << "RC mode: " << c_RcStrings[rc_idx] << nl;

        for (unsigned int cvt_op = 0; cvt_op < 10; ++cvt_op)
        {
            Uval dest;
            bool ok = ConvertScalar_Aavx(&src1, &dest, static_cast<CvtOp>(cvt_op), rc);
            // ... (后续代码省略)
        }
    }
}
```

```assembly
; Ch12_04_fasm.asm

.code
ConvertScalar_Aavx PROC
; RCX = dest 指针
; RDX = src 指针
; R8D = cvt_op
; R9D = rc
push rax
push r10

; 检查 cvt_op 是否在有效范围内
cmp r8d, CvtOpTableCount
jae BadCvtOp                        ;如果 cvt_op 无效则跳转

; 保存当前 MSCSR.RC
GetRC_M                             ;r10d = 当前 RC

; 设置新的舍入模式
SetRC_M r9d                         ;设置新的 MXCSR.RC

; 跳转到目标转换代码块
mov eax,r8d                         ;rax = cvt_op
jmp [CvtOpTable+rax*8]

; int32_t 与 float/double 之间的转换
I32_F32:
    mov eax,[rdx]                       ;加载整数值
    vcvtsi2ss xmm0,xmm0,eax             ;转换为 float
    vmovss real4 ptr [rcx],xmm0         ;保存结果
    jmp Done

F32_I32:
    vmovss xmm0,real4 ptr [rdx]         ;加载 float 值
    vcvtss2si eax,xmm0                  ;转换为整数
    mov [rcx],eax                       ;保存结果
    jmp Done

I32_F64:
    mov eax,[rdx]                       ;加载整数值
    vcvtsi2sd xmm0,xmm0,eax             ;转换为 double
    vmovsd real8 ptr [rcx],xmm0         ;保存结果
    jmp Done

F64_I32:
    vmovsd xmm0,real8 ptr [rdx]         ;加载 double 值
    vcvtsd2si eax,xmm0                  ;转换为整数
    mov [rcx],eax                       ;保存结果
    jmp Done

; int64_t 与 float/double 之间的转换
I64_F32:
    mov rax,[rdx]                       ;加载整数值
    vcvtsi2ss xmm0,xmm0,rax             ;转换为 float
    vmovss real4 ptr [rcx],xmm0         ;保存结果
    jmp Done

F32_I64:
    vmovss xmm0,real4 ptr [rdx]         ;加载 float 值
    vcvtss2si rax,xmm0                  ;转换为整数
    mov [rcx],rax                       ;保存结果
    jmp Done

I64_F64:
    mov rax,[rdx]                       ;加载整数值
    vcvtsi2sd xmm0,xmm0,rax             ;转换为 double
    vmovsd real8 ptr [rcx],xmm0         ;保存结果
    jmp Done

F64_I64:
    vmovsd xmm0,real8 ptr [rdx]         ;加载 double 值
    vcvtsd2si rax,xmm0                  ;转换为整数
    mov [rcx],rax                       ;保存结果
    jmp Done
```

```
; float 与 double 之间的转换

F32_F64:
vmovss xmm0,real4 ptr [rdx]         ;加载 float 值
vcvtss2sd xmm1,xmm1,xmm0            ;转换为 double
vmovsd real8 ptr [rcx],xmm1         ;保存结果
jmp Done

F64_F32:
vmovsd xmm0,real8 ptr [rdx]         ;加载 double 值
vcvtsd2ss xmm1,xmm1,xmm0            ;转换为 float
vmovss real4 ptr [rcx],xmm1         ;保存结果
jmp Done

BadCvtOp:
xor eax,eax                         ;设置错误返回码
ret

Done:   SetRC_M r10d                        ;恢复原始 MXCSR.RC
mov eax,1                           ;设置成功返回码
ret

; 下表中值的顺序必须与 .h 文件中定义的枚举 CvtOp 匹配
align 8
CvtOpTable equ $
qword I32_F32, F32_I32
qword I32_F64, F64_I32
qword I64_F32, F32_I64
qword I64_F64, F64_I64
qword F32_F64, F64_F32
CvtOpTableCount equ ($ - CvtOpTable) / size qword
ConvertScalar_Aavx endp
end
```

清单 12-4

示例 Ch12_04

# 代码清单 12-4 分析

在代码清单 12-4 的开头部分，定义了一个名为 `Uval` 的联合体。源代码示例 `Ch12_04` 使用该联合体来简化 C++ 与汇编语言代码之间的数据交换。紧随 `Uval` 之后的是一个名为 `CvtOp` 的 `enum`，它为各种转换操作定义了符号名称。文件 `Ch12_04.h` 中还包含一个 `enum RC`，该类型为浮点舍入模式定义了符号名称。回顾第 10 章的讨论，`MXCSR` 寄存器包含一个两位的字段，用于指定浮点运算的舍入方法（见表 10-4）。

代码清单 12-4 中还展示了文件 `Ch12_04.cpp`。该文件包含驱动函数 `ConvertScalars()`，它负责执行测试用例的初始化并将结果输出到 `std::cout`。请注意，每次调用汇编语言函数 `ConvertScalar_Aavx()` 都需要两个 `Uval` 类型的参数值、一个 `CvtOp` 类型的参数以及一个 `RC` 类型的参数。

汇编语言源代码文件通常使用 `equ`（等值）指令来为数值表达式定义符号名称。`equ` 指令在某种程度上类似于 C++ 中的 `const` 定义（例如 `const int x = 100;`）。`Ch12_04_fasm.asm` 中的第一条非注释语句 `MxcsrRcMask equ 9fffh` 为一个掩码定义了符号名称，该掩码将用于修改 `MXCSR.RC` 位。紧接着是另一条 `equ` 指令 `MxcsrRcShift equ 13`，它为 `MXCSR.RC` 位定义了一个移位计数。

紧随这两条等值语句之后的是一个名为 `GetRC_M` 的宏定义。宏是一种文本替换机制，它允许程序员使用单个文本字符串来表示一系列汇编语言指令、数据或其他语句。汇编语言宏通常用于生成会被多次使用的指令序列。宏也经常被用来提取和重用代码，而无需承担函数调用的性能开销。

## 宏定义：GetRC_M 和 SetRC_M

宏 `GetRC_M` 生成一系列汇编语言指令，用于获取 `MXCSR.RC` 的当前值。该宏的第一条指令 `vstmxcsr dword ptr [rsp+8]`（存储 `MXCSR` 寄存器状态）将 `MXCSR` 寄存器的内容保存到栈上。将 `MXCSR` 保存到栈上的原因是 `vstmxcsr` 只支持内存操作数。下一条指令 `mov r10d,[rsp+8]` 将该值从栈中复制并加载到寄存器 `R10D` 中。随后的指令对 `shr r10d,MxcsrRcShift` 和 `and r10d,3` 将舍入控制位重新定位到寄存器 `R10D` 的位 1:0；`R10D` 中的所有其他位均被置零。文本 `endm` 是一个汇编器指令，表示宏 `GetRC_M` 的结束。

在宏 `GetRC_M` 的定义之后是另一个名为 `SetRC_M` 的宏。该宏生成修改 `MXCSR.RC` 的指令。请注意，宏 `SetRC_M` 包含一个名为 `RcReg` 的参数。这是存放 `MXCSR.RC` 新值的通用寄存器的符号名称。稍后将详细介绍。宏 `SetRC_M` 也以指令序列 `vstmxcsr dword ptr [rsp+8]` 和 `mov eax,[rsp+8]` 开始，以获取 `MXCSR` 的当前内容。然后它使用指令对 `and RcReg,3` 和 `shl RcReg,MxcsrRcShift`。这些指令将 `MXCSR.RC` 的新位移动到正确的位置。在宏展开期间，汇编器会将宏参数 `RcReg` 替换为实际的寄存器名称，您很快就会看到。随后的 `and eax,MxcsrRcMask` 和 `or eax,RcReg` 指令使用新的舍入模式更新 `MXCSR.RC`。接下来的指令对 `mov [rsp+8],eax` 和 `vldmxcsr dword ptr [rsp+8]`（加载 `MXCSR` 寄存器状态）将新的 `RC` 控制位加载到 `MXCSR.RC` 中。请注意，`SetRC_M` 中使用的指令序列保留了 `MXCSR` 寄存器中的所有其他位。

函数 `ConvertScalar_Aavx()` 以指令对 `cmp r8d,CvtOpTableCount` 和 `jae BadCvtOp` 开始执行，该指令对用于验证参数值 `cvt_op`。如果 `cvt_op` 有效，`ConvertScalar_Aavx()` 会使用 `GetRC_M` 和 `SetRC_M r9d` 来修改 `MXCSR.RC`。请注意，寄存器 `R9D` 包含新的舍入模式。图 12-2 展示了 MASM 列表文件的一部分（为提升可读性做了少量编辑），其中显示了宏 `GetRC_M` 和 `SetRC_M` 的展开。MASM 列表文件在每条宏展开指令的助记符左侧的一列中用 '1' 进行标记。请注意，在宏 `SetRC_M` 的展开中，寄存器 `r9d` 被替换为宏参数 `RcReg`。

![图 12-2：宏 GetRC_M 和 SetRC_M 的展开](img/519226_1_En_12_Fig2_HTML.png)

函数 `ConvertScalar_Aavx()` 使用参数值 `cvt_op` 和一个跳转表来选择转换代码块。这种结构与 C++ 的 `switch` 语句类似。紧接在 `ret` 指令之后的是一个名为 `CvtOpTable` 的跳转表。出现在 `CvtOpTable` 开始之前的 `align 8` 语句是一条汇编器指令，它指示汇编器将 `CvtOpTable` 的起始地址按四字边界对齐。此处使用 `align 8` 指令是因为 `CvtOpTable` 包含在 `ConvertScalar_Aavx()` 中定义的标签的四字元素。这些标签对应于执行特定数值转换的代码块。指令 `jmp [CvtOpTable+rax*8]` 将程序控制权转移到由 `cvt_op` 指定的代码块，该值已被复制到 `RAX` 中。更具体地说，执行 `jmp [CvtOpTable+rax*8]` 指令会将 `RIP` 加载为存储在内存地址 `CvtOpTable + rax * 8` 处的四字值。

`ConvertScalar_Aavx()` 中的每个转换代码块都使用不同的 AVX 指令来执行特定的转换操作。例如，标签 `I32_F32` 之后的代码块使用指令 `vcvtsi2ss`（将双字整数转换为单精度浮点值）将 32 位有符号整数转换为单精度浮点数。表 12-3 总结了示例 `Ch12_04` 中使用的标量浮点转换指令。

### 表 12-3：AVX 标量浮点转换指令

| 指令助记符 | 描述 |
| --- | --- |
| `vcvtsi2ss` | 将 32 位或 64 位有符号整数转换为单精度浮点数 |
| `vcvtsi2sd` | 将 32 位或 64 位有符号整数转换为双精度浮点数 |
| `vcvtss2si` | 将单精度浮点数转换为 32 位或 64 位有符号整数 |
| `vcvtsd2si` | 将双精度浮点数转换为 32 位或 64 位有符号整数 |
| `vcvtss2sd` | 将单精度浮点数转换为双精度浮点数 |
| `vcvtsd2ss` | 将双精度浮点数转换为单精度浮点数 |

每个转换代码块的最后一条指令都是 `jmp Done` 指令。标签 `Done` 位于函数 `ConvertScalar_Aavx()` 的末尾附近。在标签 `Done` 处，函数 `ConvertScalar_Aavx()` 使用 `SetRC_M r10d` 来恢复 `MXCSR.RC` 的原始值。Visual C++ 调用约定要求跨函数边界保留 `MXCSR.RC`。您将在本章后面部分了解更多相关信息。以下是源代码示例 `Ch12_04` 的结果：

## 结果输出

```
----- ConvertScalars() 的结果 -----

舍入控制 = 最近值
F32_I32: 3.14159274 &#xF0E0; 3
F32_I64: -2.71828175 --> -3
F64_I32: 1.41421356 --> 1
F64_I64: 0.70710678 --> 1
F64_F32: 1.0000000000000002 --> 1.00000000
I32_F32: 2147483647 --> 2147483648.00000000
I64_F64: 9223372036854775807 --> 9223372036854775808.00000000

舍入控制 = 向下
F32_I32: 3.14159274 --> 3
F32_I64: -2.71828175 --> -3
F64_I32: 1.41421356 --> 1
F64_I64: 0.70710678 --> 0
F64_F32: 1.0000000000000002 --> 1.00000000
I32_F32: 2147483647 --> 2147483520.00000000
I64_F64: 9223372036854775807 --> 9223372036854774784.00000000

舍入控制 = 向上
F32_I32: 3.14159274 --> 4
F32_I64: -2.71828175 --> -2
F64_I32: 1.41421356 --> 2
F64_I64: 0.70710678 --> 1
```

# 标量浮点数组

清单 12-5 展示了示例 Ch12_05 的源代码。该示例演示了如何计算单精度浮点值数组的均值和标准差。清单 12-5 仅展示了示例 Ch12_05 的汇编语言代码，因为其他大部分代码与你在示例 Ch03_04 中看到的相同。用于计算均值和标准差的公式也相同。

```
;-------------------------------------------------

;               Ch12_05_fasm.asm

;-------------------------------------------------

;--------------------------------------------------------------------------

; extern "C" bool CalcMeanF32_Aavx(float* mean, const float* x, size_t n);

;--------------------------------------------------------------------------

.code

CalcMeanF32_Aavx proc

; 确保 n 有效

cmp r8,2                            ;n >= 2?

jae @F                              ;如果是则跳转

xor eax,eax                         ;设置错误返回码

ret

; 初始化

@@:     vxorps xmm0,xmm0,xmm0               ;sum = 0.0f

mov rax,-1                          ;i = -1

; 对 x 的元素求和

Loop1:  inc rax                             ;i += 1

cmp rax,r8                          ;i >= n?

jae CalcM                           ;如果是则跳转

vaddss xmm0,xmm0,real4 ptr [rdx+rax*4]  ;sum += x[i]

jmp Loop1

; 计算并保存均值

CalcM:  vcvtsi2ss xmm1,xmm1,r8              ;将 n 转换为 SPFP

vdivss xmm1,xmm0,xmm1               ;xmm2 = mean = sum / n

vmovss real4 ptr [rcx],xmm1         ;保存 mean

mov eax,1                           ;设置成功返回码

ret

CalcMeanF32_Aavx endp

;--------------------------------------------------------------------------

; extern "C" bool CalcStDevF32_Aavx(float* st_dev, const float* x, size_t n, float mean);

;--------------------------------------------------------------------------

CalcStDevF32_Aavx proc

; 确保 n 有效

cmp r8,2                            ;n >= 2?

jae @F                              ;如果是则跳转

xor eax,eax                         ;设置错误返回码

ret

; 初始化

@@:     vxorps xmm0,xmm0,xmm0               ;sum_squares = 0.0f

mov rax,-1                          ;i = -1

; 对 x 的元素求和

Loop1:  inc rax                             ;i += 1

cmp rax,r8                          ;i >= n?

jae CalcSD                          ;如果是则跳转

vmovss xmm1,real4 ptr [rdx+rax*4]   ;xmm1 = x[i]

vsubss xmm2,xmm1,xmm3               ;xmm2 = x[–] - mean

vmulss xmm2,xmm2,xmm2               ;xmm2 = (x[–] - mean) ** 2

vaddss xmm0,xmm0,xmm2               ;更新 sum_squares

jmp Loop1

; 计算并保存标准差

CalcSD: dec r8                              ;r8 =–n - 1

vcvtsi2ss xmm1,xmm1,r8              ;将–n - 1 转换为 SPFP

vdivss xmm0,xmm0,xmm1               ;xmm0 = sum_squares / –n - 1)

vsqrtss xmm0,xmm0,xmm0              ;xmm0 = st_dev

vmovss real4 ptr [rcx],xmm0         ;保存 st_dev

mov eax,1                           ;设置成功返回码

ret

CalcStDevF32_Aavx endp

end
```

### 清单 12-5

### 示例 Ch12_05

`F64_F32`: 1.0000000000000002 --> 1.00000012

`I32_F32`: 2147483647 --> 2147483648.00000000

`I64_F64`: 9223372036854775807 --> 9223372036854775808.00000000

舍入控制 = 归零

`F32_I32`: 3.14159274 --> 3

`F32_I64`: -2.71828175 --> -2

`F64_I32`: 1.41421356 --> 1

`F64_I64`: 0.70710678 --> 0

`F64_F32`: 1.0000000000000002 --> 1.00000000

`I32_F32`: 2147483647 --> 2147483520.00000000

`I64_F64`: 9223372036854775807 --> 9223372036854774784.00000000

清单 12-5 以汇编语言函数 `CalcMeanF32_Aavx()` 的定义开始。该函数的第一个代码块验证 `n >= 2` 是否为真。在验证 `n` 之后，`CalcMeanF32_Aavx()` 使用 `vxorps xmm0,xmm0,xmm0`（打包 SPFP 值的按位逻辑异或）指令将 `sum` 设置为 `0.0`。下一条指令 `mov rax,-1` 将循环索引变量 `i` 初始化为 `-1`。`Loop1` 的每次迭代都以 `inc rax` 指令开始，该指令计算 `i += 1`。随后的指令对 `cmp rax,r8` 和 `jae CalcM` 在 `i >= n` 为真时终止 `Loop1`。`vaddss xmm0,xmm0,real4 ptr [rdx+rax*4]` 指令计算 `sum += x[i]`。在计算完 `sum` 之后，`CalcMeanF32_Aavx()` 使用 AVX 指令 `vcvtsi2ss xmm1,xmm1,r8` 将 `n` 转换为单精度浮点值。接下来的两条指令 `vdivss xmm1,xmm0,xmm1` 和 `vmovss real4 ptr [rcx],xmm1` 计算并保存 `mean`。

函数 `CalcStDev_Aavx()` 使用类似的 for 循环结构来计算标准差。在 `Loop1` 内部，`CalcStDev_Aavx()` 使用 AVX 指令 `vsubss`、`vmulss` 和 `vaddss` 计算 `sum_squares`。请注意，参数值 `mean` 是通过寄存器 XMM3 传递的。在 `Loop1` 执行完毕后，`CalcStDev_Aavx()` 使用指令 `dec r8`（用于计算 `n - 1`）、`vcvtsi2ss`、`vdivss` 和 `vsqrtss` 计算标准差。

清单 12-5 中的汇编语言代码可以轻松修改，以创建对应的双精度函数 `CalcMeanF64_Aavx()` 和 `CalcStDevF64_Aavx()`。只需将单精度（`ss` 后缀）指令切换为对应的双精度（`sd` 后缀）指令即可。引用内存中操作数的指令还需要使用 `real8 ptr` 和缩放因子 `8`，而不是 `real4 ptr` 和 `4`。以下是源代码示例 `Ch12_05` 的结果：

```
Results for CalcMeanF32_Cpp and CalcStDevF32_Cpp

mean1:    49.602146  st_dev1:  27.758242

Results for CalcMeanF32_Aavx and CalcStDevF32_Aavx

mean2:    49.602146  st_dev2:  27.758242
```

## 调用约定：第二部分

到目前为止，所展示的源代码已非正式地讨论了 Visual C++ 调用约定的各个方面。在本节中，将正式解释该调用约定。它会重申之前的一些阐述，并引入一些尚未讨论过的新要求。理解调用约定是必要的，因为在后续解释如何使用 x86-64 汇编语言进行 x86-AVX SIMD 编程的章节中，会广泛用到它。

注意

提醒一下，如果你阅读本书是为了学习 x86-64 汇编语言编程，并计划将其用于不同的操作系统或高级语言，则应查阅相应的文档，以获取有关该调用约定具体细节的更多信息。

Visual C++ 调用约定将每个 x86-64 处理器通用寄存器指定为易失性或非易失性。它还将每个 XMM 寄存器划分为易失性或非易失性。x86-64 汇编语言函数可以修改任何易失性寄存器的内容，但*必须*保留其使用的任何非易失性寄存器的内容。表 12-4 列出了易失性和非易失性的通用寄存器及 XMM 寄存器。

### 表 12-4
Visual C++ 64 位易失性与非易失性寄存器

| 寄存器组 | 易失性寄存器 | 非易失性寄存器 |
| --- | --- | --- |
| 通用寄存器 | RAX, RCX, RDX, R8, R9, R10, R11 | RBX, RSI, RDI, RBP, RSP, R12, R13, R14, R15 |
| 浮点与 SIMD | XMM0–XMM5 | XMM6–XMM15 |

在支持 AVX 或 AVX2 的系统上，寄存器 `YMM0–YMM15` 的高 128 位被归类为易失性。类似地，在支持 AVX-512 的系统上，寄存器 `ZMM0–ZMM15` 的高 384 位被归类为易失性。寄存器 `ZMM16–ZMM31` 及其对应的 `YMM` 和 `XMM` 寄存器也被指定为易失性，无需保留。传统的 x87 FPU 寄存器栈被归类为易失性。`RFLAGS` 和 `MXCSR` 中的所有控制位必须在函数边界处保留。例如，假设函数 `Foo()` 在执行浮点计算之前更改了 `MXCSR.RC`。然后它需要调用 C++ 库函数 `cos()` 来执行另一项计算。函数 `Foo()` 必须在调用 `cos()` 之前恢复 `MXCSR.RC` 的原始内容。

Visual C++ 调用约定对 x86-64 汇编语言函数施加的编程要求，取决于该函数是叶函数还是非叶函数。叶函数是指满足以下条件的函数：

*   不调用任何其他函数
*   不修改寄存器 `RSP` 的内容
*   不分配任何局部栈空间
*   不修改任何非易失性通用寄存器或 XMM 寄存器
*   不使用异常处理

x86-64 位汇编语言叶函数更容易编写，但它们仅适用于相对简单的计算。非叶函数可以使用整个 x86-64 寄存器集、创建栈帧或分配局部栈空间。非易失性寄存器的保存和局部栈空间的分配通常是在函数开头的一个称为序言的代码块中执行的。使用序言的函数还必须包含相应的尾声。函数尾声会释放任何局部分配的栈空间，并恢复序言中保存的任何非易失性寄存器。

在本节的剩余部分，你将研究四个源代码示例。前三个示例说明了如何使用显式的 x86-64 汇编语言指令和汇编器指令来编写非叶函数。这些示例还传达了关于非叶函数栈帧组织方式的关键编程信息。第四个示例演示了如何使用几个序言和尾声宏。这些宏有助于自动化与非叶函数相关的大部分编程工作。本节中的源代码列表仅包含 C++ 头文件和 x86-64 汇编语言代码。为了简化阐述，未显示执行测试用例初始化、参数检查、结果显示等操作的 C++ 代码。软件下载包中包含了每个示例的完整源代码。

### 栈帧

清单 12-6 展示了示例 `Ch12_06` 的源代码。该示例演示了如何在汇编语言函数中创建和使用栈帧指针。源代码示例 `Ch12_06` 还说明了汇编语言函数序言和尾声必须遵守的一些编程协议。

```assembly
// Ch12_06.h
#pragma once
#include <cstdint>

// Ch12_06_fasm.asm
extern "C" int64_t SumIntegers_A(int8_t a, int16_t b, int32_t c, int64_t d,
    int8_t e, int16_t f, int32_t g, int64_t h);

; Ch12_06_fasm.asm
;
; extern "C" int64_t SumIntegers_A(int8_t a, int16_t b, int32_t c, int64_t d,
;   int8_t e, int16_t f, int32_t g, int64_t h);
;
; 常量值的命名表达式：
;
; RBP_RA        = RBP 与栈上返回地址之间的字节数
; STK_LOCAL     = 局部栈空间的大小

RBP_RA = 24
STK_LOCAL = 16

.code

SumIntegers_A proc frame

; 函数序言
push rbp                            ;保存调用者的 rbp 寄存器
.pushreg rbp
sub rsp,STK_LOCAL                   ;分配局部栈空间
.allocstack STK_LOCAL
mov rbp,rsp                         ;设置帧指针
.setframe rbp,0
.endprolog                          ;标记序言结束

; 将参数寄存器保存到主场区域（可选）
```

# 示例 Ch12_06：使用栈帧与主场区域的函数

```
mov [rbp+RBP_RA+8],rcx
mov [rbp+RBP_RA+16],rdx
mov [rbp+RBP_RA+24],r8
mov [rbp+RBP_RA+32],r9

; 计算 a + b + c + d
movsx rcx,cl                        ;rcx = a
movsx rdx,dx                        ;rdx = b
movsxd r8,r8d                       ;r8 = c;
add rcx,rdx                         ;rcx = a + b
add r8,r9                           ;r8 = c + d
add r8,rcx                          ;r8 = a + b + c + d
mov [rbp],r8                        ;将 a + b + c + d 保存到栈上

; 计算 e + f + g + h
movsx rcx,byte ptr [rbp+RBP_RA+40]  ;rcx = e
movsx rdx,word ptr [rbp+RBP_RA+48]  ;rdx = f
movsxd r8,dword ptr [rbp+RBP_RA+56] ;r8 = g
add rcx,rdx                         ;rcx = e + f
add r8,qword ptr [rbp+RBP_RA+64]    ;r8 = g + h
add r8,rcx                          ;r8 = e + f + g + h

; 计算最终和
mov rax,[rbp]                       ;rax = a + b + c + d
add rax,r8                          ;rax = 最终和

; 函数尾声
add rsp,16                          ;释放局部栈空间
pop rbp                             ;恢复调用者的 rbp 寄存器
ret
SumIntegers_A endp
end
```

需要同时引用栈上参数值和局部变量的函数，通常会在执行其序言期间创建一个栈帧。在创建栈帧期间，寄存器 `RBP` 通常被初始化为栈帧指针。在栈帧初始化之后，函数中的其余代码可以使用 `RBP` 作为基址寄存器来访问栈上的项目。

在文件 `Ch12_06_fasm.asm` 的顶部附近，有语句 `RBP_RA = 24` 和 `STK_LOCAL = 16`。`=` 符号是一个汇编器指令，用于为数值定义一个符号名称。与 `equ` 指令不同，使用 `=` 指令定义的符号名称可以被重新定义。`RBP_RA` 表示 `RBP` 与栈上返回地址之间的字节数（它也等于引用栈主场区域所需的额外字节数）。`STK_LOCAL` 表示在栈上为局部存储分配的字节数。稍后将详细介绍这些值。

在定义了 `RBP_RA` 和 `STK_LOCAL` 之后，是语句 `SumIntegers_A proc frame`，它定义了函数 `SumIntegers_A()` 的开始。`frame` 属性通知汇编器函数 `SumIntegers_A` 使用了栈帧指针。它还指示汇编器生成 Visual C++ 运行时环境用于处理异常的静态表数据。随后的 `push rbp` 指令将调用者的 `RBP` 寄存器保存到栈上，因为函数 `SumIntegers_A()` 使用该寄存器作为其栈帧指针。紧随其后的 `.pushreg rbp` 语句是一个汇编器指令，它将关于 `push rbp` 指令的偏移信息保存到汇编器维护的异常处理表中（有关为何需要这样做的更多信息，请参见示例 Ch11_08）。重要的是要记住，汇编器指令不是可执行指令；它们是向汇编器发出的关于如何在源代码汇编期间执行特定操作的指示。

`sub rsp,STK_LOCAL` 指令在栈上为局部变量分配 `STK_LOCAL` 字节的空间。函数 `SumIntegers_A()` 只使用了该空间的八个字节，但 64 位程序的 Visual C++ 调用约定要求非叶函数在序言之外保持栈指针的双四字（16 字节）对齐。您将在本节后面了解更多关于栈指针对齐要求的信息。下一条语句 `.allocstack STK_LOCAL` 是一个汇编器指令，它将局部栈大小分配信息保存在 Visual C++ 运行时异常处理表中。

`mov rbp,rsp` 指令将寄存器 `RBP` 初始化为栈帧指针，而 `.setframe rbp,0` 指令将此操作通知给汇编器。`.setframe` 指令中包含的偏移值 `0` 是 `RSP` 和 `RBP` 之间的字节差。在函数 `SumIntegers_A()` 中，寄存器 `RSP` 和 `RBP` 相同，因此偏移值为零。在本节后面，您将了解更多关于 `.setframe` 指令的信息。需要注意的是，x86-64 汇编语言函数可以使用任何非易失性寄存器作为栈帧指针。使用 `RBP` 可以在 x86-64 和 x86-32 汇编语言代码之间保持一致性，后者使用寄存器 `EBP`。最后一个汇编器指令 `.endprolog` 标志着函数 `SumIntegers_A()` 序言的结束。图 12-3 显示了执行序言后的栈布局和参数寄存器。

![](img/519226_1_En_12_Fig3_HTML.png)

图 12-3

执行序言后函数 `SumIntegers_A()` 的栈布局和寄存器

下一个代码块包含一系列 `mov` 指令，这些指令将寄存器 `RCX`、`RDX`、`R8` 和 `R9` 保存到栈上各自的“主场”区域。此步骤是可选的，在 `SumIntegers_A()` 中包含它仅用于演示目的。请注意，每个 `mov` 指令的偏移量都包含了符号常量 `RBP_RA`。Visual C++ 调用约定允许的另一个选项是，在 `push rbp` 指令*之前*，使用 `RSP` 作为基址寄存器，将参数寄存器保存到其对应的主场区域（例如，`mov [rsp+8],rcx`、`mov [rsp+16],rdx` 等）。还要记住，函数可以使用其主场区域来存储其他临时值。当用于其他存储目的时，根据 Visual C++ 调用约定，在 `.endprolog` 指令之后，汇编语言指令才能引用该主场区域。

执行完主场保存操作后，函数 `SumIntegers_A()` 对参数值 `a`、`b`、`c` 和 `d` 进行求和。然后，它使用 `mov [rbp],r8` 指令将这个中间和保存到栈上的 `LocalVar1` 中。请注意，求和计算使用 `movsx` 或 `movsxd` 指令对参数值 `a`、`b` 和 `c` 进行了符号扩展。使用类似的指令序列对参数值 `e`、`f`、`g` 和 `h` 进行求和，这些参数值位于栈上，并通过栈帧指针 `RBP` 和一个常量偏移量进行引用。此处还使用了符号名称 `RBP_RA` 来考虑引用栈上参数值所需的额外栈空间。然后将这两个中间和相加，以在寄存器 `RAX` 中生成最终和。

函数尾声必须释放序言中分配的任何局部栈存储空间，恢复保存在栈上的任何非易失性寄存器，并执行函数返回。`add rsp,16` 指令释放了 `SumIntegers_A()` 在其序言中分配的 16 字节栈空间。随后是一条 `pop rbp` 指令，用于恢复调用方的 `RBP` 寄存器。接下来是必需的 `ret` 指令。以下是源代码示例 Ch12_06 的结果：

```
----- Results for SumIntegers_A -----
a:        10
b:      -200
c:      -300
d:      4000
e:       -20
f:       400
g:      -600
h:     -8000
sum:   -4710
```

### 使用非易失性通用寄存器

下一个源代码示例 Ch12_07 演示了如何在 x86-64 位汇编语言函数中使用非易失性通用寄存器。它还提供了关于栈帧和局部变量使用的额外编程细节。清单 12-7 显示了源代码示例 Ch12_07 的头文件和汇编语言源代码。

```
//------------------------------------------------
//               Ch12_07.h
//------------------------------------------------
#pragma once
#include 

// Ch12_07_fasm.asm
extern "C" void CalcSumProd_A(const int64_t* a, const int64_t* b, int32_t n,
    int64_t* sum_a, int64_t* sum_b, int64_t* prod_a, int64_t* prod_b);
```

# Ch12_07_fasm.asm

## extern "C" void CalcSumProd_A(const int64_t* a, const int64_t* b, int32_t n,
##    int64_t* sum_a, int64_t* sum_b, int64_t* prod_a, int64_t* prod_b);

### 常量值的命名表达式：
- `NUM_PUSHREG` = 序言中非易失性寄存器压栈的数量
- `STK_LOCAL1` = `STK_LOCAL1` 区域的大小（字节）（参见正文中的图示）
- `STK_LOCAL2` = `STK_LOCAL2` 区域的大小（字节）（参见正文中的图示）
- `STK_PAD` = 将 `RSP` 16 字节对齐所需的额外字节数（0 或 8）
- `STK_TOTAL` = 局部栈的总大小（字节）
- `RBP_RA` = `RBP` 与栈上返回地址之间的字节数

```nasm
NUM_PUSHREG     = 4
STK_LOCAL1      = 32
STK_LOCAL2      = 16
STK_PAD         = ((NUM_PUSHREG AND 1) XOR 1) * 8
STK_TOTAL       = STK_LOCAL1 + STK_LOCAL2 + STK_PAD
RBP_RA          = NUM_PUSHREG * 8 + STK_LOCAL1 + STK_PAD

.const
TestVal db 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15

.code
CalcSumProd_A proc frame
; 函数序言
push rbp                            ;保存非易失性寄存器 RBP
.pushreg rbp
push rbx                            ;保存非易失性寄存器 RBX
.pushreg rbx
push r12                            ;保存非易失性寄存器 R12
.pushreg r12
push r13                            ;保存非易失性寄存器 R13
.pushreg r13
sub rsp,STK_TOTAL                   ;分配局部栈空间
.allocstack STK_TOTAL
lea rbp,[rsp+STK_LOCAL2]            ;设置帧指针
.setframe rbp,STK_LOCAL2
.endprolog                          ;序言结束

; 在栈上初始化局部变量（仅用于演示）
vmovdqu xmm5, xmmword ptr [TestVal]
vmovdqa xmmword ptr [rbp-16],xmm5   ;将 xmm5 保存到 LocalVar2A/2B
mov qword ptr [rbp],0aah            ;将 0xaa 保存到 LocalVar1A
mov qword ptr [rbp+8],0bbh          ;将 0xbb 保存到 LocalVar1B
mov qword ptr [rbp+16],0cch         ;将 0xcc 保存到 LocalVar1C
mov qword ptr [rbp+24],0ddh         ;将 0xdd 保存到 LocalVar1D

; 将参数值保存到主场区域（可选）
mov qword ptr [rbp+RBP_RA+8],rcx
mov qword ptr [rbp+RBP_RA+16],rdx
mov qword ptr [rbp+RBP_RA+24],r8
mov qword ptr [rbp+RBP_RA+32],r9

; 执行处理循环所需的初始化
test r8d,r8d                        ;n <= 0?
jle Done                            ;如果 n <= 0 则跳转
mov rbx,-8                          ;rbx = 数组元素的偏移量
xor r10,r10                         ;r10 = sum_a
xor r11,r11                         ;r11 = sum_b
mov r12,1                           ;r12 = prod_a
mov r13,1                           ;r13 = prod_b

; 计算数组的和与积
@@:     add rbx,8                           ;rbx = 下一个元素的偏移量
mov rax,[rcx+rbx]                   ;rax = a[i]
add r10,rax                         ;更新 sum_a
imul r12,rax                        ;更新 prod_a
mov rax,[rdx+rbx]                   ;rax = b[i]
add r11,rax                         ;更新 sum_b
imul r13,rax                        ;更新 prod_b
dec r8d                             ;调整计数
jnz @B                              ;重复直到完成

; 保存最终结果
mov [r9],r10                        ;保存 sum_a
mov rax,[rbp+RBP_RA+40]             ;rax = 指向 sum_b 的指针
mov [rax],r11                       ;保存 sum_b
mov rax,[rbp+RBP_RA+48]             ;rax = 指向 prod_a 的指针
mov [rax],r12                       ;保存 prod_a
mov rax,[rbp+RBP_RA+56]             ;rax = 指向 prod_b 的指针
mov [rax],r13                       ;保存 prod_b

; 函数尾声
Done:   lea rsp,[rbp+STK_LOCAL1+STK_PAD]    ;恢复 rsp
pop r13                             ;恢复非易失性通用寄存器
pop r12
pop rbx
pop rbp
ret
CalcSumProd_A endp
end
```

清单 12-7 示例 `Ch12_07`

在汇编语言代码的顶部，是一系列命名常量，用于控制在函数`CalcSumProd_A()`的前言中分配多少栈空间。与之前的示例类似，函数`CalcSumProd_A()`在其`proc`语句中包含了`frame`属性，以表明它使用栈帧指针。一系列`push`指令将非易失性寄存器`RBP`、`RBX`、`R12`和`R13`保存到栈上。请注意，每条x86-64`push`指令之后都跟有一条`.pushreg`指令，该指令指示汇编器将每条`push`指令的相关信息添加到Visual C++运行时异常处理表中。

`sub rsp,STK_TOTAL`指令为局部变量在栈上分配空间，其后必须跟有`.allocstack STK_TOTAL`指令。然后，使用`lea rbp,[rsp+STK_LOCAL2]`（加载有效地址）指令将寄存器`RBP`初始化为函数的栈帧指针，该指令将`rsp + STK_LOCAL2`加载到寄存器`RBP`中。图 12-4展示了执行`lea`指令后的栈布局。将`RBP`定位为“分割”局部栈区域为两部分，可以使汇编器生成效率稍高的机器码，因为局部栈区域的较大部分可以使用8位有符号位移而非32位有符号位移来引用。这也简化了非易失性XMM寄存器的保存和恢复，本章稍后将对此进行讨论。`lea`指令之后是`.setframe rbp,STK_LOCAL2`指令，该指令使汇编器能够正确配置运行时异常处理表。`.setframe`指令的大小参数必须是16的偶数倍且小于等于240。`.endprolog`指令标志着函数`CalcSumProd_A()`前言的结束。

![](img/519226_1_En_12_Fig4_HTML.png)

图 12-4：在函数`CalcSumProd_A()`中执行`lea rbp,[rsp+STK_LOCAL2]`后的栈布局和参数寄存器

下一个代码块包含初始化栈上几个局部变量的指令。这些指令仅用于演示目的。请注意，`vmovdqa [rbp-16],xmm5`（移动对齐打包整数值）指令要求其目标操作数按16字节边界对齐。在初始化局部变量之后，参数寄存器被保存到其主场位置，这也仅用于演示目的。

函数`CalcSumProd_A()`使用两个整数数组的元素计算和与积。在for循环开始之前，指令`test r8d,r8d`（逻辑比较）和`jle Done`在`n <= 0`为真时跳过for循环。`test`指令对其两个操作数执行按位逻辑与运算，并更新`RFLAGS`中的状态标志；按位与运算的结果被丢弃。在验证参数值`n`之后，函数`CalcSumProd_A()`将中间值`sum_a` (`R10`) 和`sum_b` (`R11`) 初始化为零，并将`prod_a` (`R12`) 和`prod_b` (`R13`) 初始化为1。然后，它计算输入数组`a`和`b`的和与积。结果被保存到调用者指定的内存位置。请注意，`sum_b`、`prod_a`和`prod_b`的指针是通过栈传递给`CalcSumProd_A()`的，如图 12-4所示。

函数`CalcSumProd_A()`的尾声以`lea rsp,[rbp+STK_LOCAL1+STK_PAD]`指令开始，该指令将寄存器`RSP`恢复到在前言中执行`push r13`指令后立即具有的值。在尾声恢复`RSP`时，Visual C++调用约定规定必须使用`lea rsp,[RFP+X]`或`add rsp,X`指令，其中`RFP`表示帧指针寄存器，`X`是一个常量值。这限制了运行时异常处理程序必须识别的指令模式数量。随后的`pop`指令在执行`ret`指令之前恢复非易失性通用寄存器。根据Visual C++调用约定，函数尾声*必须*不包含任何处理逻辑，包括设置返回值。以下是源代码示例Ch12_07的结果：

```
----- Results for CalcSumProd_A -----

i:      0   a:      2   b:      3
i:      1   a:     -2   b:      5
i:      2   a:     -6   b:     -7
i:      3   a:      7   b:      8
i:      4   a:     12   b:      4
i:      5   a:      5   b:      9

sum_a =      18   sum_b =      22
prod_a =  10080   prod_b = -30240
```

### 使用非易失性 SIMD 寄存器

在本章前面，你学习了如何使用XMM寄存器执行标量浮点运算。下一个源代码示例名为Ch12_08，说明了在函数可以使用任何非易失性XMM寄存器之前必须遵守的前言和尾声约定。清单 12-8展示了示例Ch12_08的源代码。

```c
//------------------------------------------------
//               Ch12_08.h
//------------------------------------------------
#pragma once

// Ch12_08_fcpp.cpp
extern bool CalcConeAreaVol_Cpp(const double* r, const double* h, int n,
    double* sa_cone, double* vol_cone);

// Ch12_08_fasm.asm
extern "C" bool CalcConeAreaVol_A(const double* r, const double* h, int n,
    double* sa_cone, double* vol_cone);
```

```assembly
;-------------------------------------------------
;               Ch12_08_fasm.asm
;-------------------------------------------------
;--------------------------------------------------------------------------
; extern "C" bool CalcConeAreaVol_A(const double* r, const double* h, int n,
;                                  double* sa_cone, double* vol_cone);
;--------------------------------------------------------------------------
; 常量值的命名表达式
;
; NUM_PUSHREG   = 序言中非易失性寄存器压栈的数量
; STK_LOCAL1    = STK_LOCAL1 区域的字节大小（参见正文中的图示）
; STK_LOCAL2    = STK_LOCAL2 区域的字节大小（参见正文中的图示）
; STK_PAD       = 为 16 字节对齐 RSP 所需的额外字节数（0 或 8）
; STK_TOTAL     = 局部栈的总字节大小
; RBP_RA        = 栈上 RBP 与返回地址之间的字节数

NUM_PUSHREG     = 7
STK_LOCAL1      = 16
STK_LOCAL2      = 64
STK_PAD         = ((NUM_PUSHREG AND 1) XOR 1) * 8
STK_TOTAL       = STK_LOCAL1 + STK_LOCAL2 + STK_PAD
RBP_RA          = NUM_PUSHREG * 8 + STK_LOCAL1 + STK_PAD

.const
r8_3p0      real8 3.0
r8_pi       real8 3.14159265358979323846

.code
CalcConeAreaVol_A proc frame
; 保存非易失性通用寄存器
push rbp
.pushreg rbp
push rbx
.pushreg rbx
push rsi
.pushreg rsi
push r12
.pushreg r12
push r13
.pushreg r13
push r14
.pushreg r14
push r15
.pushreg r15

; 分配局部栈空间并初始化帧指针
sub rsp,STK_TOTAL                   ;分配局部栈空间
.allocstack STK_TOTAL
lea rbp,[rsp+STK_LOCAL2]            ;rbp = 栈帧指针
.setframe rbp,STK_LOCAL2
```

# 列表 12-8
## 示例 Ch12_08

```asm
; 保存非易失性寄存器 XMM12 - XMM15。注意 STK_LOCAL2 必须
; 大于或等于 XMM 寄存器保存数量乘以 16。
vmovdqa xmmword ptr [rbp-STK_LOCAL2+48],xmm12
.savexmm128 xmm12,48
vmovdqa xmmword ptr [rbp-STK_LOCAL2+32],xmm13
.savexmm128 xmm13,32
vmovdqa xmmword ptr [rbp-STK_LOCAL2+16],xmm14
.savexmm128 xmm14,16
vmovdqa xmmword ptr [rbp-STK_LOCAL2],xmm15
.savexmm128 xmm15,0
.endprolog

; 访问栈上的局部变量（仅用于演示）
mov qword ptr [rbp],-1              ;LocalVar1A = -1
mov qword ptr [rbp+8],-2            ;LocalVar1B = -2

; 初始化处理循环变量。注意，以下许多
; 寄存器初始化仅用于演示非易失性通用寄存器和 XMM 寄存器的使用。
mov esi,r8d                         ;esi = n
test esi,esi                        ;n > 0?
jg @F                               ;如果 n > 0 则跳转
xor eax,eax                         ;设置错误返回码
jmp Done
@@:     mov rbx,-8                          ;rbx = 数组元素的偏移量
mov r12,rcx                         ;r12 = 指向 r 的指针
mov r13,rdx                         ;r13 = 指向 h 的指针
mov r14,r9                          ;r14 = 指向 sa_cone 的指针
mov r15,[rbp+RBP_RA+40]             ;r15 = 指向 vol_cone 的指针
vmovsd xmm14,real8 ptr [r8_pi]      ;xmm14 = pi
vmovsd xmm15,real8 ptr [r8_3p0]     ;xmm15 = 3.0

; 计算圆锥表面积和体积
; sa = pi * r * (r + sqrt(r * r + h * h))
; vol = pi * r * r * h / 3
@@:     add rbx,8                           ;rbx = 下一个元素的偏移量
vmovsd xmm0,real8 ptr [r12+rbx]     ;xmm0 = r
vmovsd xmm1,real8 ptr [r13+rbx]     ;xmm1 = h
vmovsd xmm12,xmm12,xmm0             ;xmm12 = r
vmovsd xmm13,xmm13,xmm1             ;xmm13 = h
vmulsd xmm0,xmm0,xmm0         ;xmm0 = r * r
vmulsd xmm1,xmm1,xmm1         ;xmm1 = h * h
vaddsd xmm0,xmm0,xmm1         ;xmm0 = r * r + h * h
vsqrtsd xmm0,xmm0,xmm0        ;xmm0 = sqrt(r * r + h * h)
vaddsd xmm0,xmm0,xmm12        ;xmm0 = r + sqrt(r * r + h * h)
vmulsd xmm0,xmm0,xmm12        ;xmm0 = r * (r + sqrt(r * r + h * h))
vmulsd xmm0,xmm0,xmm14        ;xmm0 = pi * r * (r + sqrt(r * r + h * h))
vmulsd xmm12,xmm12,xmm12       ;xmm12 = r * r
vmulsd xmm13,xmm13,xmm14       ;xmm13 = h * pi
vmulsd xmm13,xmm13,xmm12       ;xmm13 = pi * r * r * h
vdivsd xmm13,xmm13,xmm15       ;xmm13 = pi * r * r * h / 3
vmovsd real8 ptr [r14+rbx],xmm0     ;保存表面积
vmovsd real8 ptr [r15+rbx],xmm13    ;保存体积
dec esi                             ;更新计数器
jnz @B                              ;重复直到完成
mov eax,1                           ;设置成功返回码

; 恢复非易失性 XMM 寄存器
Done:   vmovdqa xmm12,xmmword ptr [rbp-STK_LOCAL2+48]
vmovdqa xmm13,xmmword ptr [rbp-STK_LOCAL2+32]
vmovdqa xmm14,xmmword ptr [rbp-STK_LOCAL2+16]
vmovdqa xmm15,xmmword ptr [rbp-STK_LOCAL2]

; 恢复非易失性通用寄存器
lea rsp,[rbp+STK_LOCAL1+STK_PAD]    ;恢复 rsp
pop r15
pop r14
pop r13
pop r12
pop rsi
pop rbx
pop rbp
ret
CalcConeAreaVol_A endp
end
```

汇编语言函数 `CalcConeAreaVol_A()` 用于计算直圆锥的表面积和体积。计算这些值所使用的公式如下：

![$$ sa=\pi\ r\left(r+\sqrt{r²+{h}²}\right) $$](img/519226_1_En_12_Chapter_TeX_Equb.png)

![$$ vol=\pi\ {r}²h/3 $$](img/519226_1_En_12_Chapter_TeX_Equc.png)

函数 `CalcConeAreaVol_A()` 首先将其使用的非易失性通用寄存器保存到栈上。然后，它分配指定数量的局部栈空间，并将 `RBP` 初始化为栈帧指针。接下来的代码块使用一系列 `vmovdqa` 指令将非易失性寄存器 `XMM12`-`XMM15` 保存到栈上。每条 `vmovdqa` 指令之后必须使用 `.savexmm128` 指令。与其他序言指令类似，`.savexmm128` 指令指示汇编器将有关非易失性 `XMM` 寄存器保存的信息存储到其异常处理表中。`.savexmm128` 指令的偏移量参数表示被保存的 `XMM` 寄存器在栈上相对于寄存器 `RSP` 的位移。请注意，`STK_LOCAL2` 的大小必须大于或等于保存的 `XMM` 寄存器数量乘以 16。图 12-5 展示了执行 `vmovdqa xmmword ptr [rbp-STK_LOCAL2],xmm15` 指令后的栈布局。

![](img/519226_1_En_12_Fig5_HTML.png)

图 12-5 在函数 `CalcConeAreaVol_A()` 中执行 `vmovdqa xmmword ptr [rbp-STK_LOCAL2],xmm15` 后的栈布局和参数寄存器

序言之后，为了演示目的，访问了局部变量 `LocalVar1A` 和 `LocalVar1B`。接下来是对主处理循环所用寄存器的初始化。请注意，这些初始化中有许多要么不是最优的，要么是多余的；执行它们仅仅是为了突出非易失性寄存器（包括通用寄存器和 `XMM` 寄存器）的使用。然后，使用 `AVX` 双精度浮点运算计算圆锥的表面积和体积。

处理循环完成后，使用一系列 `vmovdqa` 指令恢复非易失性 `XMM` 寄存器。然后，函数 `CalcConeAreaVol_A()` 释放其局部栈空间，并恢复之前保存的、它所使用的非易失性通用寄存器。以下是源代码示例 Ch12_08 的结果：

```
----- Results for CalcConeAreaVol -----
r/h:           1.00           1.00
sa:        7.584476       7.584476
vol:       1.047198       1.047198
r/h:           1.00           2.00
sa:       10.166407      10.166407
```

vol:       2.094395       2.094395

r/h:           2.00           3.00

sa:       35.220717      35.220717

vol:      12.566371      12.566371

r/h:           2.00           4.00

sa:       40.665630      40.665630

vol:      16.755161      16.755161

r/h:           3.00           5.00

sa:       83.229761      83.229761

vol:      47.123890      47.123890

r/h:           3.00          10.00

sa:      126.671905     126.671905

vol:      94.247780      94.247780

r/h:           4.25          12.50

sa:      233.025028     233.025028

vol:     236.437572     236.437572

### 用于函数序言和尾声的宏

前面三个源代码示例的目的是解释 64 位非叶函数的 Visual C++ 调用约定的要求。该调用约定对函数序言和尾声的严格规定有些冗长，并且是编程错误的潜在来源。重要的是要认识到，非叶函数的栈布局主要由必须保存的非易失性（包括通用和 XMM）寄存器的数量以及所需的局部栈空间大小决定。需要一种方法来自动化与调用约定相关的大部分繁琐编码工作。

清单 12-9 展示了示例 `Ch12_09` 的汇编语言源代码。该源代码示例演示了如何使用我编写的几个宏来简化非叶函数中的序言和尾声编码。此示例还说明了如何从 `x86-64` 汇编语言函数中调用 `C++` 库函数。

```markdown
```

# 示例 Ch12_09

## 列表 12-9

```cpp
//------------------------------------------------
//               Ch12_09.h
//------------------------------------------------
#pragma once
// Ch12_09_fcpp.cpp
extern bool CalcBSA_Cpp(const double* ht, const double* wt, int n,
double* bsa1, double* bsa2, double* bsa3);
// Ch12_09_fasm.asm
extern "C" bool CalcBSA_Aavx(const double* ht, const double* wt, int n,
double* bsa1, double* bsa2, double* bsa3);
```

```asm
;-------------------------------------------------
;               Ch12_09_fasm.asm
;-------------------------------------------------
include 
;--------------------------------------------------------------------------
; extern "C" bool CalcBSA_Aavx(const double* ht, const double* wt, int n,
;   double* bsa1, double* bsa2, double* bsa3);
;--------------------------------------------------------------------------
.const
r8_0p007184     real8 0.007184
r8_0p725        real8 0.725
r8_0p425        real8 0.425
r8_0p0235       real8 0.0235
r8_0p42246      real8 0.42246
r8_0p51456      real8 0.51456
r8_3600p0       real8 3600.0
.code
extern pow:proc
CalcBSA_Aavx proc frame
CreateFrame_M BSA_,16,64,rbx,rsi,r12,r13,r14,r15
SaveXmmRegs_M xmm6,xmm7,xmm8,xmm9
EndProlog_M
; 将参数寄存器保存到主场区域（可选）。注意，主场区域也可用于存储其他临时数据值。
mov qword ptr [rbp+BSA_OffsetHomeRCX],rcx
mov qword ptr [rbp+BSA_OffsetHomeRDX],rdx
mov qword ptr [rbp+BSA_OffsetHomeR8],r8
mov qword ptr [rbp+BSA_OffsetHomeR9],r9
; 初始化处理循环指针。注意，指针保存在非易失性寄存器中，这样在调用 `pow()` 后无需重新加载。
test r8d,r8d                            ;n > 0?
jg @F                                   ;如果 n > 0 则跳转
xor eax,eax                             ;设置错误返回码
jmp Done
@@:     mov [rbp],r8d                           ;将 n 保存到局部变量
mov r12,rcx                             ;r12 = 指向 `ht` 的指针
mov r13,rdx                             ;r13 = 指向 `wt` 的指针
mov r14,r9                              ;r14 = 指向 `bsa1` 的指针
mov r15,[rbp+BSA_OffsetStackArgs]       ;r15 = 指向 `bsa2` 的指针
mov rbx,[rbp+BSA_OffsetStackArgs+8]     ;rbx = 指向 `bsa3` 的指针
mov rsi,-8                              ;rsi = 数组元素偏移量
; 在栈上为 `pow()` 分配主场空间
sub rsp,32
; 计算 `bsa1` = `0.007184 * pow(ht, 0.725) * pow(wt, 0.425)`;
@@:     add rsi,8                                   ;rsi = 下一个偏移量
vmovsd xmm0,real8 ptr [r12+rsi]             ;xmm0 = `ht`
vmovsd xmm8,xmm8,xmm0
vmovsd xmm1,real8 ptr [r8_0p725]
call pow                                    ;xmm0 = `pow(ht, 0.725)`
vmovsd xmm6,xmm6,xmm0
vmovsd xmm0,real8 ptr [r13+rsi]             ;xmm0 = `wt`
vmovsd xmm9,xmm9,xmm0
vmovsd xmm1,real8 ptr [r8_0p425]
call pow                                    ;xmm0 = `pow(wt, 0.425)`
vmulsd xmm6,xmm6,real8 ptr [r8_0p007184]
vmulsd xmm6,xmm6,xmm0                       ;xmm6 = `bsa1`
; 计算 `bsa2` = `0.0235 * pow(ht, 0.42246) * pow(wt, 0.51456)`;
vmovsd xmm0,xmm0,xmm8                       ;xmm0 = `ht`
vmovsd xmm1,real8 ptr [r8_0p42246]
call pow                                    ;xmm0 = `pow(ht, 0.42246)`
vmovsd xmm7,xmm7,xmm0
vmovsd xmm0,xmm0,xmm9                       ;xmm0 = `wt`
vmovsd xmm1,real8 ptr [r8_0p51456]
call pow                                    ;xmm0 = `pow(wt, 0.51456)`
vmulsd xmm7,xmm7,real8 ptr [r8_0p0235]
vmulsd xmm7,xmm7,xmm0                       ;xmm7 = `bsa2`
; 计算 `bsa3` = `sqrt(ht * wt / 3600.0)`;
vmulsd xmm8,xmm8,xmm9                   ;xmm8 = `ht * wt`
vdivsd xmm8,xmm8,real8 ptr [r8_3600p0]  ;xmm8 = `ht * wt / 3600`
vsqrtsd xmm8,xmm8,xmm8                  ;xmm8 = `bsa3`
; 保存 BSA 结果
vmovsd real8 ptr [r14+rsi],xmm6         ;保存 `bsa1` 结果
vmovsd real8 ptr [r15+rsi],xmm7         ;保存 `bsa2` 结果
vmovsd real8 ptr [rbx+rsi],xmm8         ;保存 `bsa3` 结果
dec dword ptr [rbp]                     ;n -= 1
jnz @B
mov eax,1                               ;设置成功返回码
Done:   RestoreXmmRegs_M xmm6,xmm7,xmm8,xmm9
DeleteFrame_M rbx,rsi,r12,r13,r14,r15
ret
CalcBSA_Aavx endp
end
```

在清单 12-9 中，汇编语言代码以语句 `include <MacrosX86-64-AVX.asmh>` 开头，该语句在汇编过程中将文件 `MacrosX86-64-AVX.asmh` 的内容合并到 `Ch12_09_fasm.asm` 中。此文件（源代码未显示，但包含在软件下载包中）包含多个宏，这些宏有助于自动完成与 Visual C++ 调用约定相关的大量编码繁琐工作。使用汇编语言包含文件类似于使用 C++ 包含文件。在某些情况下，可以省略文件名周围的尖括号，但通常始终使用它们更简单且更一致。请注意，x86 汇编语言头文件没有标准的文件扩展名；我使用 `.asmh`，但也使用 `.inc`。

图 12-6 展示了一个非叶子函数的通用堆栈布局图。请注意此图与更详细的堆栈布局图 12-4 和 12-5 之间的相似之处。在 `MacrosX86-64-AVX.asmh` 中定义的宏假定函数的堆栈布局将符合图 12-6 所示。它们使函数能够通过指定所需的局部堆栈空间大小以及需要保留哪些非易失性寄存器来定制自定义堆栈帧。这些宏还执行大部分关键的堆栈偏移量计算，从而降低了函数序言或尾声中出现编程错误的风险。

![](img/519226_1_En_12_Fig6_HTML.png)

图 12-6

非叶子函数的通用堆栈布局

函数 `CalcBSA_A()` 使用与示例 Ch09_03 中相同的公式计算体表面积（BSA）（见表 9-1）。在清单 12-9 中的 `include` 语句之后是 `.const` 段，其中包含 BSA 公式中使用的各种浮点常数值的定义。行 `extern pow:proc` 允许使用外部 C++ 库函数 `pow()`。在 `CalcBSA_A proc frame` 语句之后，宏 `CreateFrame_M` 发出初始化堆栈帧的汇编语言代码。它还将指定的非易失性通用寄存器保存到堆栈上。宏 `CreateFrame_M` 需要多个参数，包括一个前缀字符串以及 `StkSizeLocal1` 和 `StkSizeLocal2` 的字节大小（见图 12-6）。宏 `CreateFrame_M` 使用指定的前缀字符串生成可用于引用堆栈上项目的符号名称。使用函数名称的缩写版本作为前缀字符串有点方便，但任何文件唯一的文本字符串都可以使用。`StkSizeLocal1` 和 `StkSizeLocal2` 都必须能被 16 整除。`StkSizeLocal2` 还必须小于或等于 240，并且大于或等于保存的 XMM 寄存器数量乘以 16。

下一条语句使用 `SaveXmmRegs_M` 宏将指定的非易失性 XMM 寄存器保存到堆栈上的 XMM 保存区域。接下来是 `EndProlog_M` 宏，它标志着函数序言的结束。此时，寄存器 RBP 被配置为函数的堆栈帧指针。此时使用任何已保存的非易失性通用寄存器或 XMM 寄存器也是安全的。

`EndProlog_M` 之后的代码块将参数寄存器 RCX、RDX、R8 和 R9 保存到它们在堆栈上的主场位置。请注意，每条 `mov` 指令都包含一个符号名称，该名称等于寄存器主场区域相对于 RBP 寄存器在堆栈上的偏移量。符号名称和相应的偏移量值由 `CreateFrame_M` 宏自动生成。如本章前面所述，主场区域也可用于存储临时数据，而不是参数寄存器。

接下来是处理 for 循环变量的初始化。检查寄存器 R8D 中的参数值 `n` 的有效性，然后将其作为局部变量保存到堆栈上。然后，将几个非易失性寄存器初始化为指针寄存器。使用非易失性寄存器是为了避免在每次调用 C++ 库函数 `pow()` 后重新加载寄存器。请注意，指向数组 `bsa2` 的指针是使用 `mov r15,[rbp+BSA_OffsetStackArgs]` 指令从堆栈加载的。符号常量 `BSA_OffsetStackArgs` 也是由宏 `CreateFrame_M` 自动生成的，它等于第一个堆栈参数相对于 RBP 寄存器的偏移量。`mov rbx,[rbp+BSA_OffsetStackArgs+8]` 指令将参数 `bsa3` 加载到寄存器 RBX 中；常量 8 作为源操作数位移的一部分包含在内，因为 `bsa3` 是通过堆栈传递的第二个参数。

Visual C++ 调用约定要求函数的调用者在堆栈上分配该函数的“主场”区域。`sub rsp,32` 指令为函数 `pow()` 执行此操作。随后的代码块使用表 9-1 中所示的公式计算 BSA 值。请注意，在每次调用 `pow()` 之前，寄存器 XMM0 和 XMM1 会加载必要的参数值。还要注意，`pow()` 的一些返回值在实际使用之前会保存在非易失性 XMM 寄存器中。

BSA 处理 for 循环完成后，进入 `CalcBSA_A()` 的尾声。在执行 `ret` 指令之前，函数 `CalcBSA_A()` 必须恢复它在序言中保存的所有非易失性 XMM 和通用寄存器。还必须正确删除堆栈帧。`RestoreXmmRegs_M` 宏恢复非易失性 XMM 寄存器。请注意，此宏要求其参数列表中的寄存器顺序与 `SaveXmmRegs_M` 宏中使用的寄存器列表匹配。堆栈帧清理和通用寄存器恢复由 `DeleteFrame_M` 宏处理。此宏参数列表中指定的寄存器顺序必须与序言的 `CreateFrame_M` 宏完全相同。`DeleteFrame_M` 宏还会从 RBP 恢复 RSP，这意味着无需编写显式的 `add rsp,32` 指令来释放为 `pow()` 在堆栈上分配的“主场”区域。您将在后续章节中看到更多函数序言和尾声宏用法的示例。以下是源代码示例 Ch12_09 的结果：

```
----- Results for CalcBSA -----

height:  150.0 (cm)

weight:   50.0 (kg)

BSA (C++):  1.432500  1.460836  1.443376 (sq. m)

BSA (AVX):  1.432500  1.460836  1.443376 (sq. m)

height:  160.0 (cm)

weight:   60.0 (kg)

BSA (C++):  1.622063  1.648868  1.632993 (sq. m)

BSA (AVX):  1.622063  1.648868  1.632993 (sq. m)

height:  170.0 (cm)

weight:   70.0 (kg)

BSA (C++):  1.809708  1.831289  1.818119 (sq. m)

BSA (AVX):  1.809708  1.831289  1.818119 (sq. m)

height:  180.0 (cm)

weight:   80.0 (kg)

BSA (C++):  1.996421  2.009483  2.000000 (sq. m)

BSA (AVX):  1.996421  2.009483  2.000000 (sq. m)

height:  190.0 (cm)

weight:   90.0 (kg)

BSA (C++):  2.182809  2.184365  2.179449 (sq. m)

BSA (AVX):  2.182809  2.184365  2.179449 (sq. m)

height:  200.0 (cm)

weight:  100.0 (kg)

BSA (C++):  2.369262  2.356574  2.357023 (sq. m)

BSA (AVX):  2.369262  2.356574  2.357023 (sq. m)
```

如果本节讨论的内容让您感到有些困惑，请不要担心。在本书的其余章节中，您将看到大量 x86-64 汇编语言源代码，这些代码演示了如何正确使用 `Visual C++` 调用约定及其编程要求。

## 摘要

表 12-5 总结了本章介绍的 x86 汇编语言指令。该表还包含了密切相关的指令。在继续学习下一章之前，请确保你理解了表 12-5 中每条指令所执行的操作。

**表 12-5 第 12 章的 x86 汇编语言指令汇总**

| 指令助记符 | 描述 |
| --- | --- |
| `call` | 调用过程/函数 |
| `lea` | 加载有效地址 |
| `setcc` | 若条件为真则设置字节；否则清除 |
| `test` | 逻辑比较（按位逻辑与以设置 `RFLAGS`） |
| `vadds[d&#124;s]` | 标量浮点加法 |
| `vcvtsd2ss` | 将标量双精度浮点值转换为单精度浮点值 |
| `vcomis[d&#124;s]` | 标量浮点比较 |
| `vcvts[d&#124;s]2si` | 将标量浮点值转换为有符号整数 |
| `vcvtsi2s[d&#124;s]` | 将有符号整数转换为标量浮点值 |
| `vcvtss2sd` | 将标量单精度浮点值转换为标量双精度浮点值 |
| `vdivs[d&#124;s]` | 标量浮点除法 |
| `vldmxcsr` | 加载 `MXCSR` 寄存器 |
| `vmovdqa` | 移动双四字（对齐） |
| `vmovdqu` | 移动双四字（未对齐） |
| `vmovs[d&#124;s]` | 移动标量浮点值 |
| `vmuls[d&#124;s]` | 标量浮点乘法 |
| `vsqrts[d&#124;s]` | 标量浮点平方根 |
| `vstmxcsr` | 存储 `MXCSR` 寄存器 |
| `vsubs[d&#124;s]` | 标量浮点减法 |
| `vxorp[d&#124;s]` | 打包浮点按位逻辑异或 |

脚注 1   2

# 13. AVX 汇编语言程序设计：第 1 部分

前两章探讨了 x86-64 汇编语言编程的基础知识。在这些章节中，你学习了如何使用 x86-64 指令执行简单的整数算术运算。你还学习了如何使用 `AVX` 指令进行标量浮点计算。最后，你研究了重要的 x86-64 汇编语言编程结构和概念，包括 `for` 循环编码、内存寻址模式、条件码的使用以及函数调用约定要求。

在本章中，你将学习如何编写使用 `AVX` 指令和 `128` 位宽操作数执行打包整数运算的 x86-64 汇编语言函数。第一部分介绍基本的打包整数算术运算。第二部分详细介绍了一些图像处理算法。本章提供的源代码示例改编自你在第 `2` 章中看到的示例。这样做是为了特意突出 `C++ SIMD` 内联函数与 `AVX` 指令之间存在的编程相似性。

## 整数算术运算

在本节中，你将学习如何使用 x86-64 汇编语言和 `AVX` 指令执行基本的打包整数算术运算。第一个示例解释了使用 `128` 位宽 `SIMD` 操作数进行打包整数加法和减法。接下来是一个演示打包整数乘法的示例。最后两个示例说明了打包整数的按位逻辑运算和移位运算。

### 加法和减法

清单 `13-1` 显示了示例 `Ch13_01` 的源代码。此示例说明了使用 `AVX` 指令和 `128` 位宽操作数进行打包整数加法和减法。

```cpp
//------------------------------------------------
//               Ch13_01.h
//------------------------------------------------

#pragma once

#include "XmmVal.h"

// Ch13_01_fasm.asm
extern "C" void AddI16_Aavx(XmmVal* c1, XmmVal* c2, const XmmVal* a, const XmmVal* b);
extern "C" void SubI16_Aavx(XmmVal* c1, XmmVal* c2, const XmmVal* a, const XmmVal* b);

//------------------------------------------------
//               Ch13_01.cpp
//------------------------------------------------

#include <iostream>
#include <iomanip>
#include "Ch13_01.h"

static void AddI16(void);
static void SubI16(void);

int main()
{
    AddI16();
    SubI16();

    return 0;
}

static void AddI16(void)
{
    const char nl = '\n';
    XmmVal a, b, c1, c2;

    // Packed int16_t addition
    a.m_I16[0] = 10;          b.m_I16[0] = 100;
    a.m_I16[1] = 200;         b.m_I16[1] = -200;
    a.m_I16[2] = 30;          b.m_I16[2] = 32760;
    a.m_I16[3] = -32766;      b.m_I16[3] = -400;

    a.m_I16[4] = 50;          b.m_I16[4] = 500;
    a.m_I16[5] = 60;          b.m_I16[5] = -600;
    a.m_I16[6] = 32000;       b.m_I16[6] = 1200;
    a.m_I16[7] = -32000;      b.m_I16[7] = -950;

    AddI16_Aavx(&c1, &c2, &a, &b);
    std::cout << "\nResults for AddI16_Aavx - Wraparound Addition\n";
    std::cout << "a:  " << a.ToStringI16() << nl;
    std::cout << "b:  " << b.ToStringI16() << nl;
    std::cout << "c1: " << c1.ToStringI16() << nl;

    std::cout << "\nResults for AddI16_Aavx - Saturated Addition\n";
    std::cout << "a:  " << a.ToStringI16() << nl;
    std::cout << "b:  " << b.ToStringI16() << nl;
    std::cout << "c2: " << c2.ToStringI16() << nl;
}

static void SubI16(void)
{
    const char nl = '\n';
    XmmVal a, b, c1, c2;

    a.m_I16[0] = 10;          b.m_I16[0] = 100;
    a.m_I16[1] = 200;         b.m_I16[1] = -200;
    a.m_I16[2] = -30;         b.m_I16[2] = 32760;
    a.m_I16[3] = -32766;      b.m_I16[3] = 400;

    a.m_I16[4] = 50;          b.m_I16[4] = 500;
    a.m_I16[5] = 60;          b.m_I16[5] = -600;
    a.m_I16[6] = 32000;       b.m_I16[6] = 1200;
    a.m_I16[7] = -32000;      b.m_I16[7] = 950;

    SubI16_Aavx(&c1, &c2, &a, &b);
    std::cout << "\nResults for SubI16_Aavx - Wraparound Subtraction\n";
    std::cout << "a:  " << a.ToStringI16() << nl;
    std::cout << "b:  " << b.ToStringI16() << nl;
    std::cout << "c1: " << c1.ToStringI16() << nl;

    std::cout << "\nResults for SubI16_Aavx - Saturated Subtraction\n";
    std::cout << "a:  " << a.ToStringI16() << nl;
    std::cout << "b:  " << b.ToStringI16() << nl;
    std::cout << "c2: " << c2.ToStringI16() << nl;
}
```

```asm
;-------------------------------------------------
```

# 清单 13-1

## 示例 Ch13_01

```
;               Ch13_01_fasm.asm

;-------------------------------------------------

;--------------------------------------------------------------------------

; extern "C" void AddI16_Aavx(XmmVal* c1, XmmVal* c2, const XmmVal* a, const XmmVal* b);

;--------------------------------------------------------------------------

.code

AddI16_Aavx proc

vmovdqa xmm0,xmmword ptr [r8]       ;xmm0 = a

vmovdqa xmm1,xmmword ptr [r9]       ;xmm1 = b

vpaddw xmm2,xmm0,xmm1               ;packed add - wraparound

vpaddsw xmm3,xmm0,xmm1              ;packed add - saturated

vmovdqa xmmword ptr [rcx],xmm2      ;save c1

vmovdqa xmmword ptr [rdx],xmm3      ;save c2

ret

AddI16_Aavx endp

;--------------------------------------------------------------------------

; extern "C" void SubI16_Aavx(XmmVal* c1, XmmVal* c2, const XmmVal* a, const XmmVal* b);

;--------------------------------------------------------------------------

SubI16_Aavx proc

vmovdqa xmm0,xmmword ptr [r8]       ;xmm0 = a

vmovdqa xmm1,xmmword ptr [r9]       ;xmm1 = b

vpsubw xmm2,xmm0,xmm1               ;packed sub - wraparound

vpsubsw xmm3,xmm0,xmm1              ;packed sub - saturated

vmovdqa xmmword ptr [rcx],xmm2      ;save c1

vmovdqa xmmword ptr [rdx],xmm3      ;save c2

ret

SubI16_Aavx endp

end
```

清单 13-1 中的第一个文件 `Ch13_01.h` 包含了此示例的函数声明。请注意，函数 `AddI16_Aavx()` 和 `SubI16_Aavx()` 都需要 `XmmVal` 类型的指针参数。这与第 2 章中介绍的 C++ SIMD 数据结构相同。文件 `Ch13_01.cpp` 包含执行测试用例初始化并将结果流式输出到 `std::cout` 的代码。

文件 `Ch13_01_fasm.asm` 中的第一个函数 `AddI16_Aavx()` 演示了使用 16 位宽元素进行打包整数加法。函数 `AddI16_Aavx()` 以 `vmovdqa xmm0,xmmword ptr [r8]` 指令开始，该指令将参数值 `a` 加载到寄存器 `XMM0` 中。文本 `xmmword ptr` 是一个汇编器运算符，用于传达 `R8` 所指向的源操作数的大小（128 位）。下一条指令 `vmovdqa xmm1,xmmword ptr [r9]` 将参数值 `b` 加载到寄存器 `XMM1` 中。随后的指令对 `vpaddw xmm2,xmm0,xmm1`（打包整数加法）和 `vpaddsw xmm3,xmm0,xmm1`（带符号饱和的打包整数加法）分别使用回绕算术和饱和算术执行字元素的打包整数加法。`AddI16_Aavx()` 的最后两条 AVX 指令 `vmovdqa xmmword ptr [rcx],xmm2` 和 `vmovdqa xmmword ptr [rdx],xmm3` 将计算结果保存到由 `c1` 和 `c2` 指向的 `XmmVal` 缓冲区中。

回顾一下，源代码示例 `Ch02_01` 包含一个名为 `AddI16_Iavx()` 的 C++ 函数。该函数使用了 `_mm_load_si128()` 和 `_mm_store_si128()` 来执行 SIMD 加载和存储操作。在当前示例中，汇编语言函数 `AddI16_Aavx()`（执行与 `AddI16_Iavx()` 相同的操作）使用 `vmovdqa` 指令来执行 SIMD 加载和存储。函数 `AddI16_Iavx()` 还使用了 `_mm_add_epi16()` 和 `_mm_adds_epi16()` 来执行使用 16 位宽整数元素的打包整数加法。这些 C++ SIMD 内联函数是 AVX 指令 `vpaddw` 和 `vpaddsw` 的对应物。你在本书前半部分学到的大多数 C++ SIMD 内联函数本质上都是 x86-AVX 指令的包装函数。

文件 `Ch13_01_fasm.asm` 中的第二个函数名为 `SubI16_Aavx()`，它使用 16 位宽整数元素执行打包减法。该函数的代码布局与 `AddI16_Aavx()` 相同，只是使用了 `vpsubw`（打包整数减法）和 `vpsubsw`（带符号饱和的打包整数减法）来执行打包整数减法。x86-AVX 还包含本示例中演示的加法和减法指令的其他大小变体。这些变体列在本章末尾的汇总表（表 13-3）中。

以下是源代码示例 Ch13_01 的结果：

```
Results for AddI16_Aavx - Wraparound Addition

a:        10     200      30  -32766   |      50      60   32000  -32000

b:       100    -200   32760    -400   |     500    -600    1200    -950

c1:      110       0  -32746   32370   |     550    -540  -32336   32586

Results for AddI16_Aavx - Saturated Addition

a:        10     200      30  -32766   |      50      60   32000  -32000

b:       100    -200   32760    -400   |     500    -600    1200    -950

c2:      110       0   32767  -32768   |     550    -540   32767  -32768

Results for SubI16_Aavx - Wraparound Subtraction

a:        10     200     -30  -32766   |      50      60   32000  -32000

b:       100    -200   32760     400   |     500    -600    1200     950

c1:      -90     400   32746   32370   |    -450     660   30800   32586

Results for SubI16_Aavx - Saturated Subtraction

a:        10     200     -30  -32766   |      50      60   32000  -32000

b:       100    -200   32760     400   |     500    -600    1200     950

c2:      -90     400  -32768  -32768   |    -450     660   30800  -32768
```

## 乘法

下一个源代码示例名为 `Ch13_02`，演示了如何执行打包整数乘法。此示例是源代码示例 `Ch02_03` 的汇编语言对应版本。清单 13-2 显示了示例 `Ch13_02` 的汇编语言代码。此示例的 C++ 测试用例初始化代码未在清单 13-2 中显示，因为它与示例 `Ch02_03` 中使用的代码相同。

```
;-------------------------------------------------
;               Ch13_02_fasm.asm
```

# 清单 13-2

## 示例 Ch13_02

```asm
.code

MulI16_Aavx proc
vmovdqa xmm0,xmmword ptr [rdx]      ;xmm0 = a
vmovdqa xmm1,xmmword ptr [r8]       ;xmm1 = b
vpmullw xmm2,xmm0,xmm1              ;packed mul - low result
vpmulhw xmm3,xmm0,xmm1              ;packed mul - high result
vpunpcklwd xmm4,xmm2,xmm3           ;packed low-order dwords
vpunpckhwd xmm5,xmm2,xmm3           ;packed high-order dwords
vmovdqa xmmword ptr [rcx],xmm4      ;save c[0]
vmovdqa xmmword ptr [rcx+16],xmm5   ;save c[1]
ret
MulI16_Aavx endp

MulI32a_Aavx proc
vmovdqa xmm0,xmmword ptr [rdx]      ;xmm0 = a
vmovdqa xmm1,xmmword ptr [r8]       ;xmm1 = b
vpmulld xmm2,xmm0,xmm1              ;packed mul - low result
vmovdqa xmmword ptr [rcx],xmm2      ;save c
ret
MulI32a_Aavx endp

MulI32b_Aavx proc
vmovdqa xmm0,xmmword ptr [rdx]      ;xmm0 = a
vmovdqa xmm1,xmmword ptr [r8]       ;xmm1 = b
vpmuldq xmm2,xmm0,xmm1              ;packed mul - a & b even dwords
vpsrldq xmm3,xmm0,4                 ;shift a_vals right 4 bytes
vpsrldq xmm4,xmm1,4                 ;shift b_vals right 4 bytes
vpmuldq xmm5,xmm3,xmm4              ;packed mul - a & b odd dwords
vpextrq qword ptr [rcx],xmm2,0      ;save qword product 0
vpextrq qword ptr [rcx+8],xmm5,0    ;save qword product 1
vpextrq qword ptr [rcx+16],xmm2,1   ;save qword product 2
vpextrq qword ptr [rcx+24],xmm5,1   ;save qword product 3
ret
MulI32b_Aavx endp

end
```

文件 `Ch13_02_fasm.asm` 包含三个执行打包整数乘法的函数。第一个函数 `MulI16_Aavx()` 以两条 `vmovdqa` 指令开始执行，这两条指令分别将参数值 `a` 和 `b` 加载到寄存器 `XMM0` 和 `XMM1` 中。随后是一条 `vpmullw xmm2,xmm0,xmm1`（打包有符号整数相乘并存储低位结果）指令，该指令使用 `XMM0` 和 `XMM1` 的 16 位宽元素执行打包有符号整数乘法。`vpmullw` 指令将每个 32 位乘积的低 16 位保存在寄存器 `XMM2` 中。接下来的 `vpmulhw xmm3,xmm0,xmm1`（打包有符号整数相乘并存储高位结果）指令计算并将每个 32 位乘积的高 16 位保存在寄存器 `XMM3` 中。随后的一对指令 `vpunpcklwd xmm4,xmm2,xmm3`（解包低位数据）和 `vpunpckhwd xmm5,xmm2,xmm3`（解包高位数据）交错排列各自源操作数的低位和高位字元素，以形成最终的双字乘积，如图 13-1 所示。`MulI16_Aavx()` 的最后两条 AVX 指令 `vmovdqa xmmword ptr [rcx],xmm4` 和 `vmovdqa xmmword ptr [rcx+16],xmm5` 将计算出的乘积保存到 `c[0]` 和 `c[1]`。请注意，第二条 `vmovdqa` 指令使用了偏移量 16，因为数组 `c` 中每个 `XmmVal` 结构体实例的宽度为 16 字节。

![图 13-1](img/519226_1_En_13_Fig1_HTML.png)

**图 13-1 使用 `vpmullw`、`vpmulhw`、`vpunpcklwd` 和 `vpunpckhwd` 进行打包 16 位有符号整数乘法**

`Ch13_02_fasm.asm` 中的下一个函数 `MulI32a_Aavx()` 使用 32 位宽元素执行打包有符号整数乘法。请注意，此函数仅保存每个 64 位乘积的低 32 位。清单 13-2 中的最后一个函数 `MulI32b_Aavx()` 使用 32 位宽元素执行打包有符号整数乘法，并保存完整的 64 位乘积。函数 `MulI32b_Aavx()` 以两条 `vmovdqa` 指令开始执行，这两条指令将参数值 `a` 和 `b` 加载到寄存器 `XMM0` 和 `XMM1` 中。下一条指令 `vpmuldq xmm2,xmm0,xmm1`（打包双字整数相乘）使用 `XMM0` 和 `XMM1` 的偶数编号元素执行打包 32 位有符号整数乘法，并将生成的 64 位乘积保存在寄存器 `XMM2` 中。随后的 `vpsrldq xmm3,xmm0,4`（双四字右移）和 `vpsrldq xmm4,xmm1,4` 指令将寄存器 `XMM0` (`a`) 和 `XMM1` (`b`) 右移 4 个字节。这便于使用下一条指令 `vpmuldq xmm5,xmm3,xmm4`，该指令使用 `a` 和 `b` 的奇数编号元素计算乘积，如图 13-2 所示。

![图 13-2](img/519226_1_En_13_Fig2_HTML.png)

**图 13-2 使用 `vpmuldq` 和 `vpsrldq` 进行打包 32 位有符号整数乘法**

计算完四字乘积后，`MulI32b_Aavx()` 使用四条 `vpextrq`（提取四字）指令来保存结果。请注意，每条 `vpextrq` 指令使用的立即数常量用于选择从第一个源操作数中提取哪个四字元素。同时还要注意，每条 `vpextrq` 指令指定了一个内存中的目标操作数。这与大多数 x86-AVX 指令不同，后者要求目标操作数必须是 XMM、YMM 或 ZMM 寄存器。以下是源代码示例 `Ch13_02` 的结果：

```
Results for MulI16_Aavx

a[0]:       10  b[0]:       -5  c[0][0]:          -50
a[1]:     3000  b[1]:      100  c[0][1]:       300000
a[2]:    -2000  b[2]:    -9000  c[0][2]:     18000000
```

进入`/path.to/xxx`目录，找到`xxx.json`。

在表达式`cvar = avar + bvar`中，加法运算符（`+`）将`avar`与`bvar`相加，得到它们的和`cvar`

在`List.of(arg0, arg1, arg2)`中，`List`接口的工厂方法`of()`接受一系列的元素，返回包含它们的只读列表。

之后我们这样调用`cmd`命令：`cmd arg0 arg1 arg2`。

```
if (condVar > someVal) {console.log("xxx")}
```

注意：用户消息中包含两部分文本，我需要分别处理。第一部分是数据表，第二部分是带有标题和代码的文本。根据用户指令，我只返回处理后的内容，不重复输出原文。因此，我将处理整个给定文本。

给定文本如下：


a[3]:       42  b[3]:     1000  c[0][3]:        42000

a[4]:    -5000  b[4]:    25000  c[1][0]:   -125000000

a[5]:        8  b[5]:    16384  c[1][1]:       131072

a[6]:    10000  b[6]:     3500  c[1][2]:     35000000

a[7]:      -60  b[7]:     6000  c[1][3]:      -360000

Results for MulI32a_Aavx

a[0]:         10  b[0]:       -500  c[0]:      -5000

a[1]:       3000  b[1]:        100  c[1]:     300000

a[2]:      -2000  b[2]:     -12000  c[2]:   24000000

a[3]:       4200  b[3]:       1000  c[3]:    4200000

Results for MulI32b_Aavx

a[0]:         10  b[0]:       -500  c[0][0]:          -5000

a[1]:       3000  b[1]:        100  c[0][1]:         300000

a[2]:     -40000  b[2]:    -120000  c[1][0]:     4800000000

a[3]:       4200  b[3]:       1000  c[1][1]:        4200000

```

### 按位逻辑运算

清单 13-3 展示了源代码示例 Ch13_03 的汇编语言代码。此示例重点展示了 AVX 按位逻辑指令 `vpand`（按位逻辑与）、`vpor`（按位逻辑或）和 `vpxor`（按位逻辑异或）的使用。

```

;-------------------------------------------------

;               Ch13_03_fasm.asm

;-------------------------------------------------

;--------------------------------------------------------------------------

; extern "C" void AndU16_Aavx(XmmVal* c, const XmmVal* a, const XmmVal* b);

;--------------------------------------------------------------------------

.code

AndU16_Aavx proc

vmovdqa xmm0,xmmword ptr [rdx]      ;xmm0 = a

vmovdqa xmm1,xmmword ptr [r8]       ;xmm1 = b

vpand xmm2,xmm0,xmm1                ;按位与

vmovdqa xmmword ptr [rcx],xmm2      ;保存结果

ret

AndU16_Aavx endp

;--------------------------------------------------------------------------

; extern "C" void OrU16_Aavx(XmmVal* c, const XmmVal* a, const XmmVal* b);

;--------------------------------------------------------------------------

OrU16_Aavx proc

vmovdqa xmm0,xmmword ptr [rdx]      ;xmm0 = a

vmovdqa xmm1,xmmword ptr [r8]       ;xmm1 = b

vpor xmm2,xmm0,xmm1                 ;按位或

vmovdqa xmmword ptr [rcx],xmm2      ;保存结果

ret

OrU16_Aavx endp

;--------------------------------------------------------------------------

; extern "C" void XorU16_Aavx(XmmVal* c, const XmmVal* a, const XmmVal* b);

;--------------------------------------------------------------------------

XorU16_Aavx proc

vmovdqa xmm0,xmmword ptr [rdx]      ;xmm0 = a

vmovdqa xmm1,xmmword ptr [r8]       ;xmm1 = b

vpxor xmm2,xmm0,xmm1                ;按位异或

vmovdqa xmmword ptr [rcx],xmm2      ;保存结果

ret

XorU16_Aavx endp

end

清单 13-3

示例 Ch13_03

```

清单 13-3 中所示的函数是源代码示例 Ch02_04 中使用的 C++ SIMD 计算函数的汇编语言对应版本。函数 `AndU16_Aavx()` 使用 `vpand xmm2,xmm0,xmm1` 指令对寄存器 XMM0 和 XMM1 中的值执行按位逻辑与运算。函数 `OrU16_Aavx()` 和 `XorU16_Aavx()` 与 `AndU16_Aavx()` 类似，但分别执行按位逻辑或和按位逻辑异或运算。回想一下，在执行 AVX（或 AVX2）打包整数按位逻辑运算时，不同元素（例如字节、字、双字或四字）的概念并不适用。这解释了为什么指令助记符 `vpand`、`vpor` 和 `vpxor` 缺少大小后缀字母。以下是源代码示例 Ch13_03 的结果：

```

Results for AndU16_Aavx

a:     1234    ABDC    AA55    1111   |    FFFF    7F7F    9876    7F00

b:     FF00    00FF    AAAA    5555   |    8000    7FFF    F0F0    0880

c:     1200    00DC    AA00    1111   |    8000    7F7F    9070    0800

Results for OrU16_Aavx

a:     1234    ABDC    AA55    1111   |    FFFF    7F7F    9876    7F00

b:     FF00    00FF    AAAA    5555   |    8000    7FFF    F0F0    0880

c:     FF34    ABFF    AAFF    5555   |    FFFF    7FFF    F8F6    7F80

Results for XorU16_Aavx

a:     1234    ABDC    AA55    1111   |    FFFF    7F7F    9876    7F00

b:     FF00    00FF    AAAA    5555   |    8000    7FFF    F0F0    0880

c:     ED34    AB23    00FF    4444   |    7FFF    0080    6886    7780

```



### 算术移位与逻辑移位

本节最后的源代码示例 Ch13_04 重点演示了 AVX 指令 `vpsllw`（对压缩数据进行左逻辑移位）、`vpsrlw`（对压缩数据进行右逻辑移位）和 `vpsraw`（对压缩数据进行右算术移位）的使用。清单 13-4 展示了示例 Ch13_04 的汇编语言源代码。

```

;-------------------------------------------------

;               Ch13_04_fasm.asm

;-------------------------------------------------

;--------------------------------------------------------------------------

; extern void SllU16_Aavx(XmmVal* c, const XmmVal* a, int count);


现在，我将根据指令处理这个文本。

首先，标题层级：文本中有“### 按位逻辑运算”和“### 算术移位与逻辑移位”，它们已经是###级别，看起来合理，所以保留。

段落格式：删除多余空行。数据表部分有空行，但每个数据组之间有空行分隔，我可以保留一个空行作为段落分隔。

添加反引号：对于所有变量名、函数名等。在数据表中，`a[3]`、`b[3]`、`c[0][3]`等需要加反引号。“Results for MulI32a_Aavx”中的`MulI32a_Aavx`也应该加反引号。

在描述文本中，`AndU16_Aavx()`、`vpand xmm2,xmm0,xmm1`等已经用反引号包围，但根据规则，如果被粗体或斜体包围，去掉星号再加反引号。这里没有星号，所以保持原样。

代码块：确保前后有```。数据表部分不是代码块，所以保持为普通文本，但为了可读性，我可以考虑用代码块，但用户没有指定，所以保持原样。

处理后内容：</think>`a[3]`:       42  `b[3]`:     1000  `c[0][3]`:        42000

`a[4]`:    -5000  `b[4]`:    25000  `c[1][0]`:   -125000000

`a[5]`:        8  `b[5]`:    16384  `c[1][1]`:       131072

`a[6]`:    10000  `b[6]`:     3500  `c[1][2]`:     35000000

`a[7]`:      -60  `b[7]`:     6000  `c[1][3]`:      -360000

Results for `MulI32a_Aavx`

`a[0]`:         10  `b[0]`:       -500  `c[0]`:      -5000

`a[1]`:       3000  `b[1]`:        100  `c[1]`:     300000

`a[2]`:      -2000  `b[2]`:     -12000  `c[2]`:   24000000

`a[3]`:       4200  `b[3]`:       1000  `c[3]`:    4200000

Results for `MulI32b_Aavx`

`a[0]`:         10  `b[0]`:       -500  `c[0][0]`:          -5000

`a[1]`:       3000  `b[1]`:        100  `c[0][1]`:         300000

`a[2]`:     -40000  `b[2]`:    -120000  `c[1][0]`:     4800000000

`a[3]`:       4200  `b[3]`:       1000  `c[1][1]`:        4200000

### 按位逻辑运算

清单 13-3 展示了源代码示例 Ch13_03 的汇编语言代码。此示例重点展示了 AVX 按位逻辑指令 `vpand`（按位逻辑与）、`vpor`（按位逻辑或）和 `vpxor`（按位逻辑异或）的使用。

```
;-------------------------------------------------
;               Ch13_03_fasm.asm
;-------------------------------------------------
;--------------------------------------------------------------------------
; extern "C" void AndU16_Aavx(XmmVal* c, const XmmVal* a, const XmmVal* b);
;--------------------------------------------------------------------------
.code
AndU16_Aavx proc
vmovdqa xmm0,xmmword ptr [rdx]      ;xmm0 = a
vmovdqa xmm1,xmmword ptr [r8]       ;xmm1 = b
vpand xmm2,xmm0,xmm1                ;按位与
vmovdqa xmmword ptr [rcx],xmm2      ;保存结果
ret
AndU16_Aavx endp
;--------------------------------------------------------------------------
; extern "C" void OrU16_Aavx(XmmVal* c, const XmmVal* a, const XmmVal* b);
;--------------------------------------------------------------------------
OrU16_Aavx proc
vmovdqa xmm0,xmmword ptr [rdx]      ;xmm0 = a
vmovdqa xmm1,xmmword ptr [r8]       ;xmm1 = b
vpor xmm2,xmm0,xmm1                 ;按位或
vmovdqa xmmword ptr [rcx],xmm2      ;保存结果
ret
OrU16_Aavx endp
;--------------------------------------------------------------------------
; extern "C" void XorU16_Aavx(XmmVal* c, const XmmVal* a, const XmmVal* b);
;--------------------------------------------------------------------------
XorU16_Aavx proc
vmovdqa xmm0,xmmword ptr [rdx]      ;xmm0 = a
vmovdqa xmm1,xmmword ptr [r8]       ;xmm1 = b
vpxor xmm2,xmm0,xmm1                ;按位异或
vmovdqa xmmword ptr [rcx],xmm2      ;保存结果
ret
XorU16_Aavx endp
end
清单 13-3
示例 Ch13_03
```

清单 13-3 中所示的函数是源代码示例 Ch02_04 中使用的 C++ SIMD 计算函数的汇编语言对应版本。函数 `AndU16_Aavx()` 使用 `vpand xmm2,xmm0,xmm1` 指令对寄存器 XMM0 和 XMM1 中的值执行按位逻辑与运算。函数 `OrU16_Aavx()` 和 `XorU16_Aavx()` 与 `AndU16_Aavx()` 类似，但分别执行按位逻辑或和按位逻辑异或运算。回想一下，在执行 AVX（或 AVX2）打包整数按位逻辑运算时，不同元素（例如字节、字、双字或四字）的概念并不适用。这解释了为什么指令助记符 `vpand`、`vpor` 和 `vpxor` 缺少大小后缀字母。以下是源代码示例 Ch13_03 的结果：

```
Results for AndU16_Aavx
a:     1234    ABDC    AA55    1111   |    FFFF    7F7F    9876    7F00
b:     FF00    00FF    AAAA    5555   |    8000    7FFF    F0F0    0880
c:     1200    00DC    AA00    1111   |    8000    7F7F    9070    0800

Results for OrU16_Aavx
a:     1234    ABDC    AA55    1111   |    FFFF    7F7F    9876    7F00
b:     FF00    00FF    AAAA    5555   |    8000    7FFF    F0F0    0880
c:     FF34    ABFF    AAFF    5555   |    FFFF    7FFF    F8F6    7F80

Results for XorU16_Aavx
a:     1234    ABDC    AA55    1111   |    FFFF    7F7F    9876    7F00
b:     FF00    00FF    AAAA    5555   |    8000    7FFF    F0F0    0880
c:     ED34    AB23    00FF    4444   |    7FFF    0080    6886    7780
```

### 算术移位与逻辑移位

本节最后的源代码示例 Ch13_04 重点演示了 AVX 指令 `vpsllw`（对压缩数据进行左逻辑移位）、`vpsrlw`（对压缩数据进行右逻辑移位）和 `vpsraw`（对压缩数据进行右算术移位）的使用。清单 13-4 展示了示例 Ch13_04 的汇编语言源代码。

```
;-------------------------------------------------
;               Ch13_04_fasm.asm
;-------------------------------------------------
;--------------------------------------------------------------------------
; extern void SllU16_Aavx(XmmVal* c, const XmmVal* a, int count);
```

# 图像处理算法

## 像素最小值与最大值

清单 13-5 展示了示例 `Ch13_05` 的 x86-64 汇编语言源代码。此示例是示例 `Ch02_06` 的修改版本，用于在 8 位无符号整数的像素缓冲区中查找最小值和最大值。清单 13-5 中未显示示例 `Ch13_05` 的非汇编语言源代码，因为它与你之前在示例 `Ch02_06` 中看到的代码几乎相同。不过，示例 `Ch13_05` 的完整代码包含在下载的软件包中。

```
;-------------------------------------------------
;               Ch13_05_fasm.asm
;-------------------------------------------------
;--------------------------------------------------------------------------
; extern "C" bool CalcMinMaxU8_Aavx(uint8_t* x_min, uint8_t* x_max,
;   const uint8_t* x, size_t n);
;--------------------------------------------------------------------------
NSE     equ 16                              ;num_simd_elements

.code
CalcMinMaxU8_Aavx proc
    ; Make sure n and x are valid
    test r9,r9                          ;is n == 0?
    jz BadArg                           ;jump if yes
    test r9,0fh                         ;is n even multiple of 16?
    jnz BadArg                          ;jump if no
    test r8,0fh                         ;is x aligned to 16b boundary?
    jnz BadArg                          ;jump if no

    ; Initialize packed min and max values
    vpcmpeqb xmm4,xmm4,xmm4             ;packed minimums (all 0xff)
    vpxor xmm5,xmm5,xmm5                ;packed maximums (all 0x00)
    mov rax,-NSE                        ;initialize i
```

---

## 示例 Ch13_04 代码与说明

清单 13-4 展示了示例 `Ch13_04` 的汇编语言源代码。

```
;--------------------------------------------------------------------------
.code

SllU16_Aavx proc
    vmovdqa xmm0,xmmword ptr [rdx]      ;xmm0 = a
    vmovd xmm1,r8d                      ;xmm1[31:0] = count
    vpsllw xmm2,xmm0,xmm1               ;left shift word elements of a
    vmovdqa xmmword ptr [rcx],xmm2      ;save result
    ret
SllU16_Aavx endp

;--------------------------------------------------------------------------
; extern void SrlU16_Aavx(XmmVal* c, const XmmVal* a, int count);
;--------------------------------------------------------------------------
SrlU16_Aavx proc
    vmovdqa xmm0,xmmword ptr [rdx]      ;xmm0 = a
    vmovd xmm1,r8d                      ;xmm1[31:0] = count
    vpsrlw xmm2,xmm0,xmm1               ;right shift word elements of a
    vmovdqa xmmword ptr [rcx],xmm2      ;save result
    ret
SrlU16_Aavx endp

;--------------------------------------------------------------------------
; extern void SraU16_Aavx(XmmVal* c, const XmmVal* a, int count);
;--------------------------------------------------------------------------
SraU16_Aavx proc
    vmovdqa xmm0,xmmword ptr [rdx]      ;xmm0 = a
    vmovd xmm1,r8d                      ;xmm1[31:0] = count
    vpsraw xmm2,xmm0,xmm1               ;right shift word elements of a
    vmovdqa xmmword ptr [rcx],xmm2      ;save result
    ret
SraU16_Aavx endp

end
```

函数 `SllU16_Aavx()` 以 `vmovdqa xmm0,xmmword ptr [rdx]` 指令开始执行，该指令将参数值 `a` 加载到寄存器 `xmm0` 中。下一条指令 `vmovd xmm1,r8d`（移动双字）将寄存器 `r8d` 中的双字值（参数值 `count`）复制到 `xmm1[31:0]`。执行此指令还会将 `ymm1[255:32]` 的位清零；如果处理器支持 AVX-512，`zmm1[511:256]` 的位同样会被清零。随后的 `vpsllw xmm2,xmm0,xmm1` 指令使用 `xmm1[31:0]` 中的移位计数，对 `xmm0` 中的每个字元素进行左移。

函数 `SrlU16_Aavx()` 和 `SraU16_Aavx()` 使用了与 `SllU16_Aavx()` 相似的代码结构。函数 `SrlU16_Aavx()` 演示了 `vpsrlw` 指令的使用，而 `SraU16_Aavx()` 则重点展示了 `vpsraw` 指令的使用。AVX 指令 `vpsllw`、`vpsrlw` 和 `vpsraw` 也可以与指定移位计数的立即操作数一起使用。x86-AVX 还包含使用双字和四字元素执行移位的指令。这些指令列在章节末尾的汇总表（表 13-3）中。

以下是源代码示例 `Ch13_04` 的结果：

```
Results for SllU16_Aavx - count = 8

a:     1234    FFB0    00CC    8080   |    00FF    AAAA    0F0F    0101
c:     3400    B000    CC00    8000   |    FF00    AA00    0F00    0100

Results for SrlU16_Aavx - count = 4

a:     1234    FFB0    00CC    8080   |    00FF    AAAA    0F0F    0101
c:     0123    0FFB    000C    0808   |    000F    0AAA    00F0    0010

Results for SraU16_Aavx - count = 4

a:     1234    FFB0    00CC    8080   |    00FF    AAAA    0F0F    0101
c:     0123    FFFB    000C    F808   |    000F    FAAA    00F0    0010
```

Loop1:  add `rax`,`NSE`                         ;i += `NSE`

cmp `rax`,`r9`                          ;is i >= n?

jae `@@`                              ;jump if yes

vmovdqa `xmm0`,`xmmword ptr [r8+rax]`   ;xmm0 = block of 16 pixels

vpminub `xmm4`,`xmm4`,`xmm0`              ;update packed min values

vpmaxub `xmm5`,`xmm5`,`xmm0`              ;update packed max values

jmp `Loop1`                           ;repeat until done

; Reduce packed min values

`@@`:     vpsrldq `xmm0`,`xmm4`,8

vpminub `xmm0`,`xmm0`,`xmm4`              ;xmm0[63:0] = final 8 min vals

vpsrldq `xmm1`,`xmm0`,4

vpminub `xmm1`,`xmm0`,`xmm1`              ;xmm1[31:0] = final 4 min vals

vpsrldq `xmm2`,`xmm1`,2

vpminub `xmm2`,`xmm2`,`xmm1`              ;xmm2[15:0] = final 2 min vals

vpsrldq `xmm3`,`xmm2`,1

vpminub `xmm3`,`xmm3`,`xmm2`              ;xmm3[7:0] = final min val

vpextrb `byte ptr [rcx]`,`xmm3`,0       ;save final min val

; Reduce packed max values

vpsrldq `xmm0`,`xmm5`,8

vpmaxub `xmm0`,`xmm0`,`xmm5`              ;xmm0[63:0] = final 8 max vals

vpsrldq `xmm1`,`xmm0`,4

vpmaxub `xmm1`,`xmm0`,`xmm1`              ;xmm1[31:0] = final 4 max vals

vpsrldq `xmm2`,`xmm1`,2

vpmaxub `xmm2`,`xmm2`,`xmm1`              ;xmm2[15:0] = final 2 max vals

vpsrldq `xmm3`,`xmm2`,1

vpmaxub `xmm3`,`xmm3`,`xmm2`              ;xmm3[7:0] = final max val

vpextrb `byte ptr [rdx]`,`xmm3`,0       ;save final max val

mov `eax`,1                           ;set success return code

ret

`BadArg`: xor `eax`,`eax`                         ;set error return code

ret

`CalcMinMaxU8_Aavx endp`

end

清单 13-5

示例 Ch13_05

```
```

在清单 13-5 顶部附近，函数 `CalcMinMaxU8_Aavx()` 使用了两条 `test` 指令来确认参数值 `n` 不等于零且是 16 的整数倍。第三条 `test` 指令验证像素缓冲区 `x` 是否按 16 字节边界对齐。参数验证之后，`CalcMinMaxU8_Aavx()` 使用一条 `vpcmpeqb xmm4,xmm4,xmm4`（比较打包数据是否相等）指令将 `0xFF` 加载到寄存器 XMM4 的每个字节元素中。更具体地说，`vpcmpeqb` 使用其两个源操作数执行字节元素比较，如果源操作数元素相等，则将目标操作数中的相应字节元素设置为 `0xFF`。函数 `CalcMinMaxU8_Aavx()` 使用 `vpcmpeqb xmm4,xmm4,xmm4` 将 XMM4 的每个字节元素设置为 `0xFF`，因为这比使用 `vmovdqa` 指令从内存加载一个全 1 的 128 位常量更快。紧接着的 `vpxor xmm5,xmm5,xmm5` 指令将寄存器 XMM5 中的每个字节元素设置为 `0x00`。

下一条指令 `mov rax,-NSE` 初始化循环索引变量 `i`。寄存器 RAX 被加载为 `-NSE`，因为 `Loop1` 的每次迭代都以一条 `add RAX,NSE` 指令开始，该指令计算 `i += NSE`。随后是指令对 `cmp rax,r9` 和 `jae @F`，当 `i >= n` 为真时终止 `Loop1`。请注意，在 `Loop1` 中用于初始化和更新 `i` 的指令顺序排除了循环携带依赖条件的发生。当 for 循环中的计算依赖于前一次迭代中计算出的值时，就会产生循环携带依赖条件。在 for 循环中存在循环携带依赖有时会导致性能下降。没有任何循环携带依赖的 for 循环能为处理器同时执行连续迭代的计算提供更好的机会。

在 `Loop1` 执行期间，函数 `CalcMinMaxU8_Aavx()` 分别在寄存器 XMM4 和 XMM5 中维护打包的最小值和最大值。`Loop1` 的第一条 AVX 指令 `vmovdqa xmm0,xmmword ptr [r8+rax]` 将一个包含 16 个像素的块（`x[i:i+15]`）加载到寄存器 XMM0 中。随后是一条 `vpminub xmm4,xmm4,xmm0`（打包无符号整数最小值）指令，用于更新 XMM4 中的打包最小像素值。紧接着的 `vpmaxub xmm5,xmm5,xmm0`（打包无符号整数最大值）指令更新 XMM5 中的打包最大值。

执行 `Loop1` 之后，`CalcMinMaxU8_Aavx()` 将 XMM4 中的 16 个最小值缩减为单个标量值。执行此操作的代码块使用了一系列 `vpsrldq` 和 `vpminub` 指令，如图 13-3 所示。

![](img/519226_1_En_13_Fig3_HTML.png)

图 13-3

使用 `vpsrldq` 和 `vpminub` 缩减打包的 8 位无符号整数

像素最小值缩减代码块中的最后一条指令 `vpextrb byte ptr [rcx],xmm3,0`（提取字节）将 XMM3[7:0] 中的像素最小值复制到由 `x_min` 指向的缓冲区。函数 `CalcMinMaxU8_Aavx()` 中接下来的代码块使用相同的缩减技术来计算最终的像素最大值。请注意，此代码块使用的是 `vpmaxub` 而不是 `vpminub`。以下是源代码示例 Ch13_05 的结果：

```
Results for CalcMinMaxU8_Cpp

rc0: 1  x_min0: 2  x_max0: 254

Results for CalcMinMaxU8_Aavx

rc1: 1  x_min1: 2  x_max1: 254

Running benchmark function CalcMinMaxU8_bm - please wait

Benchmark times save to file Ch13_05_CalcMinMaxU8_bm_OXYGEN4.csv
```

表 13-1 显示了源代码示例 `Ch13_05` 的基准测试计时测量结果。与你在第 2 章中看到的示例一样，像素最小-最大算法的汇编语言实现明显优于 C++ 编码的算法。表 13-1 中最右侧一列包含来自表 2-3 中函数 `CalcMinMaxU8_Iavx()` 的基准测试计时测量结果，该函数使用 C++ SIMD 内联函数来计算像素最小值和最大值。如你所见，这些数字与汇编语言函数 `CalcMinMaxU8_Aavx()` 相似。

**表 13-1 像素最小值和最大值执行时间（微秒），10,000,000 像素**

| CPU | `CalcMinMaxU8_Cpp()` | `CalcMinMaxU8_Aavx()` | `CalcMinMaxU8_Iavx()` |
| :--- | :--- | :--- | :--- |
| Intel Core i7-8700K | 6760 | 388 | 406 |
| Intel Core i5-11600K | 7045 | 314 | 304 |

需要提醒的是，务必牢记本章及后续章节中报告的基准测试计时测量结果旨在提供一些有用的见解，帮助了解使用 x86-AVX 汇编语言编码的函数与使用标准 C++ 语句编码的函数相比可能带来的性能提升。同样重要的是要重申，本书是关于 x86 SIMD 编程的入门指南，而非基准测试专著。许多 x86 SIMD 计算函数（无论是 C++ 还是汇编语言）的编码都是为了加速学习并产生显著但不一定是最佳的性能。第 2 章包含了关于本书中发布的基准测试计时测量结果的更多信息。

### 像素平均强度

在源代码示例 `Ch02_07` 中，您学习了如何使用 C++ SIMD 内联函数计算 8 位无符号整数数组的算术平均值。本章的最后一个源代码示例名为 `Ch13_06`，演示了如何使用 x86-64 汇编语言和 AVX 指令执行相同的计算。清单 13-6 展示了示例 `Ch13_06` 的汇编语言源代码。

```assembly
;-------------------------------------------------
;               Ch13_06_fasm.asm
;-------------------------------------------------
;--------------------------------------------------------------------------
; extern “C” bool CalcMeanU8_Aavx(double* mean_x, uint64_t* sum_x, const uint8_t* x,
;   size_t n);
;--------------------------------------------------------------------------
NSE     equ 64                              ;num_simd_elements

.code
extern g_NumElementsMax:qword

CalcMeanU8_Aavx proc
    ; Make sure n and x are valid
    test r9,r9                          ;is n == 0?
    jz BadArg                           ;jump if yes
    cmp r9,[g_NumElementsMax]           ;is n > g_NumElementsMax?
    ja BadArg                           ;jump if yes
    test r9,3fh                         ;is n even multiple of 64?
    jnz BadArg                          ;jump if no
    test r8,0fh                         ;is x aligned to 16b boundary?
    jnz BadArg                          ;jump if no

    ; Initialize
    vpxor xmm4,xmm4,xmm4                ;packed zero
    vpxor xmm5,xmm5,xmm5                ;packed sums (4 dwords)
    mov rax,-NSE                        ;initialize i

    ; Calculate sum of all pixels
Loop1:  add rax,NSE                         ;i += NSE
    cmp rax,r9                          ;is i >= n?
    jae @F                              ;jump if yes
    vpxor xmm3,xmm3,xmm3                ;loop packed sums (8 words)
    vmovdqa xmm0,xmmword ptr [r8+rax]   ;load block of 16 pixels
    vpunpcklbw xmm1,xmm0,xmm4           ;promote bytes to words
    vpunpckhbw xmm2,xmm0,xmm4
    vpaddw xmm3,xmm3,xmm1               ;update loop packed sums
    vpaddw xmm3,xmm3,xmm2
    vmovdqa xmm0,xmmword ptr [r8+rax+16]    ;load block of 16 pixels
    vpunpcklbw xmm1,xmm0,xmm4               ;promote bytes to words
    vpunpckhbw xmm2,xmm0,xmm4
    vpaddw xmm3,xmm3,xmm1                   ;update loop packed sums
    vpaddw xmm3,xmm3,xmm2
    vmovdqa xmm0,xmmword ptr [r8+rax+32]    ;load block of 16 pixels
    vpunpcklbw xmm1,xmm0,xmm4               ;promote bytes to words
    vpunpckhbw xmm2,xmm0,xmm4
    vpaddw xmm3,xmm3,xmm1                   ;update loop packed sums
    vpaddw xmm3,xmm3,xmm2
    vmovdqa xmm0,xmmword ptr [r8+rax+48]    ;load block of 16 pixels
    vpunpcklbw xmm1,xmm0,xmm4               ;promote bytes to words
    vpunpckhbw xmm2,xmm0,xmm4
    vpaddw xmm3,xmm3,xmm1                   ;update loop packed sums
    vpaddw xmm3,xmm3,xmm2
    vpunpcklwd xmm0,xmm3,xmm4               ;promote loop packed sums
    vpunpckhwd xmm1,xmm3,xmm4
    vpaddd xmm5,xmm5,xmm0                   ;update packed dword sums
    vpaddd xmm5,xmm5,xmm1
    jmp Loop1                               ;repeat until done

    ; Reduce packed sums (4 dwords) to single qword
@@:     vpextrd eax,xmm5,0                  ;rax = xmm5[31:0]
    vpextrd r10d,xmm5,1                 ;r10 = xmm5[63:32]
    add rax,r10                         ;update qword sum
    vpextrd r10d,xmm5,2                 ;r10 = xmm5[95:64]
    add rax,r10                         ;update qword sum
    vpextrd r10d,xmm5,3                 ;r10 = xmm5[127:96]
    add rax,r10                         ;update qword sum
```

## 清单 13-6

### 示例 Ch13_06

```asm
mov qword ptr [rdx],rax             ;save final qword sum

; Calculate mean

vcvtsi2sd xmm0,xmm0,rax             ;convert sum to DPFP

vcvtsi2sd xmm1,xmm1,r9              ;convert n to DPFP

vdivsd xmm2,xmm0,xmm1               ;mean = sum / n

vmovsd real8 ptr [rcx],xmm2         ;save mean

mov eax,1                           ;set success return code

ret

BadArg: xor eax,eax                         ;set error return code

ret

CalcMeanU8_Aavx endp

end
```

在文件 `Ch13_06_fasm.asm` 的顶部附近，有语句 `extern g_NumElementsMax:qword`，它将 `g_NumElementsMax` 声明为一个外部四字变量（`g_NumElementsMax` 的定义位于文件 `Ch13_06_Misc.cpp` 中）。`CalcMeanU8_Aavx()` 的第一个代码块使用 `test r9,r9` 和 `jz BadArg` 来确保参数值 `n` 不等于零。接下来的指令对 `cmp r9,[g_NumElementsMax]` 和 `ja BadArg`，在 `n > g_NumElementsMax` 为真时跳过计算代码。随后是指令对 `test r9,3fh` 和 `jnz BadArg`，用于确认 `n` 是 64 的偶数倍（在后面的示例中，您将学习如何处理剩余像素）。第一个代码块的最后检查是 `test r8,0fh` 和 `jnz BadArg`，用于确认像素缓冲区 `x` 在 16 字节边界上对齐。

在参数验证之后，`CalcMeanU8_Aavx()` 使用 SIMD 算术对像素缓冲区 `x` 的元素求和。`Loop1` 循环中使用的技术与源代码示例 `Ch02_07` 中使用的技术相同，首先是一条 `vpxor xmm3,xmm3,xmm3` 指令，将八个字求和初始化为零。接下来的 `vmovdqa xmm0,xmmword ptr [r8+rax]` 指令将像素值 `x[i:i+15]` 加载到寄存器 `XMM0` 中。随后的指令对 `vpunpcklbw xmm1,xmm0,xmm4` 和 `vpunpckhbw xmm2,xmm0,xmm4` 将像素值大小提升到 16 位。然后，使用指令 `vpaddw xmm3,xmm3,xmm1` 和 `vpaddw xmm3,xmm3,xmm2` 将这些值加到寄存器 `XMM3` 中的中间字和中，如图 13-4 所示。`Loop1` 中的接下来三个代码块将像素值 `x[i+16:i+31]`、`x[i+32:i+47]` 和 `x[i+48:i+63]` 加到寄存器 `XMM3` 中的中间和中。`Loop1` 中的最后一个代码块使用指令对 `vpunpcklwd xmm0,xmm3,xmm4` 和 `vpunpckhwd xmm1,xmm3,xmm4` 将 `XMM3` 中的打包字和大小提升为双字。然后，它执行两条 `vpaddd` 指令，将当前迭代的和加到寄存器 `XMM5` 中维护的中间打包双字和中。

![图 13-4：在 `CalcMeanU8_Aavx()` 的 `Loop1` 中使用 `vpunpcklbw`、`vpunpckhbw` 和 `vpaddw` 对像素值求和](img/519226_1_En_13_Fig4_HTML.png)

执行 `Loop1` 之后，`CalcMeanU8_Aavx()` 使用一系列 `vpextrd` 和 `add` 指令将打包的双字和缩减为单个四字值。然后，函数 `CalcMeanU8_Aavx()` 使用指令 `vcvtsi2sd xmm0,xmm0,rax` 将 `sum` 转换为双精度浮点值。下一条指令 `vcvtsi2sd xmm1,xmm1,r9` 将 `n` 转换为双精度浮点数。随后是一条 `vdivsd xmm2,xmm0,xmm1` 指令，用于计算平均值。接下来的 `vmovsd real8 ptr [rcx],xmm2` 指令保存计算出的平均值。以下是源代码示例 `Ch13_06` 的结果：

```
Results for CalcMeanU8_Cpp

rc0: 1  sum_x0: 1275046509  mean_x0: 127.504651

Results for CalcMeanU8_Aavx

rc1: 1  sum_x1: 1275046509  mean_x1: 127.504651

Running benchmark function CalcMeanU8_bm - please wait

Benchmark times save to file Ch13_06_CalcMeanU8_bm_OXYGEN4.csv
```

表 13-2 显示了源代码示例 Ch13_05 的一些基准测试时间测量结果。该表还显示了表 2-4 中 `CalcMeanU8_Iavx()` 的时间测量结果，后者使用了 C++ SIMD 内联函数。与前面的示例一样，汇编语言和 C++ SIMD 内联函数实现的基准测试时间测量结果相似。

表 13-2 像素数组算术平均执行时间（微秒），10,000,000 像素

| CPU | `CalcMeanU8_Cpp()` | `CalcMeanU8_Aavx()` | `CalcMeanU8_Iavx()` |
| --- | --- | --- | --- |
| Intel Core i7-8700K | 2289 | 461 | 462 |
| Intel Core i5-11600K | 1856 | 301 | 288 |

## 摘要

表 13-3 总结了本章介绍的 x86 汇编语言指令。该表还包含了紧密相关的指令。在继续学习下一章之前，请确保你理解了表 13-3 中每条指令所执行的操作。

表 13-3 第 13 章的 x86 汇编语言指令总结

| 指令助记符 | 描述 |
| --- | --- |
| `vmov[d&#124;q]` | 将双字或四字移入 XMM 寄存器 |
| `vpadd[b&#124;w&#124;d&#124;q]` | 打包整数加法 |
| `vpadds[b&#124;w]` | 打包有符号整数加法（饱和） |
| `vpaddus[b&#124;w]` | 打包无符号整数加法（饱和） |
| `vpand` | 按位逻辑与 |
| `vpcmpeq[b&#124;w&#124;d&#124;q]` | 打包整数相等比较 |
| `vpextr[b&#124;w&#124;d&#124;q]` | 提取整数 |
| `vpmaxs[b&#124;w&#124;d&#124;q]` | 打包有符号整数最大值 |
| `vpmaxu[b&#124;w&#124;d&#124;q]` | 打包无符号整数最大值 |
| `vpmins[b&#124;w&#124;d&#124;q]` | 打包有符号整数最小值 |
| `vpminu[b&#124;w&#124;d&#124;q]` | 打包无符号整数最小值 |
| `vpmuldq` | 打包有符号整数乘法（四字结果） |
| `vpmulhw` | 打包有符号整数乘法（高位结果） |
| `vpmull[w&#124;d&#124;q]` | 打包有符号整数乘法（低位结果） |
| `vpor` | 按位逻辑或 |
| `vpsll[w&#124;d&#124;q]` | 打包整数逻辑左移 |
| `vpsra[w&#124;d&#124;q]` | 打包整数算术右移 |
| `vpsrl[w&#124;d&#124;q]` | 打包整数逻辑右移 |
| `vpslldq` | 双四字逻辑左移 |
| `vpsrldq` | 双四字逻辑右移 |
| `vpsub[b&#124;w&#124;d&#124;q]` | 打包整数减法 |
| `vpsubs[b&#124;w]` | 打包有符号整数减法（饱和） |
| `vpsubus[b&#124;w]` | 打包无符号整数减法（饱和） |
| `vpunpckh[bw&#124;wd&#124;dq&#124;qdq]` | 解包并交错高阶整数 |
| `vpunpckl[bw&#124;wd&#124;dq&#124;qdq]` | 解包并交错低阶整数 |
| `vpxor` | 按位逻辑异或 |

# 14. AVX 汇编语言编程：第 2 部分

在上一章中，你学习了如何使用 AVX 指令对打包整数操作数进行计算。你即将阅读的本章与上一章类似，但使用的是打包浮点数而非打包整数操作数。本章首先通过一个章节演示使用 AVX 指令进行标准浮点算术运算。接着，用一个章节解释如何使用 AVX 指令对浮点数组执行 SIMD 计算。最后一节阐述如何使用 AVX 指令对浮点矩阵进行计算。

与上一章类似，本章展示的部分代码示例改编自你在第 3 章中看到的示例。这样做能让你更好地理解 AVX 汇编语言指令与其对应的 C++ SIMD 内联函数之间存在的编程相似性。

## 浮点运算

在本节中，你将研究两个源代码示例，这些示例解释了使用 AVX 指令以及打包单精度和双精度浮点操作数进行的浮点运算。第一个示例涵盖了基本算术运算，包括加法、减法、乘法和除法。第二个示例描述了执行打包浮点数比较的 AVX 指令的使用。

### 浮点算术

清单 14-1 展示了示例 Ch14_01 的源代码。该示例演示了使用包含单精度或双精度浮点元素的 256 位宽 SIMD 操作数进行的常见算术运算。源代码示例 Ch14_01 还解释了如何正确使用 `vzeroupper`（将 YMM 和 ZMM 寄存器的高位置零）指令。

```cpp
//------------------------------------------------
//               Ch14_01.h
//------------------------------------------------
#pragma once

#include "YmmVal.h"

// Ch14_01_fcpp.cpp
extern "C" void PackedMathF32_Aavx(YmmVal c[8], const YmmVal* a, const YmmVal* b);
extern "C" void PackedMathF64_Aavx(YmmVal c[8], const YmmVal* a, const YmmVal* b);

//------------------------------------------------
//               Ch14_01.cpp
//------------------------------------------------
#include <iostream>
#include <iomanip>
#include <string>

#define _USE_MATH_DEFINES
#include <cmath>
#include "Ch14_01.h"

static void PackedMathF32();
static void PackedMathF64();

static const char* c_OprStr[8] =
{
    "加", "减", "乘", "除", "最小值", "最大值", "a 的平方根", "b 的绝对值"
};

int main()
{
    const char nl = '\n';

    PackedMathF32();
    std::cout << nl << std::string(78, '-') << nl;
    PackedMathF64();
}

static void PackedMathF32(void)
{
    YmmVal a, b, c[8];
    const char nl = '\n';

    a.m_F32[0] = 36.0f;                 b.m_F32[0] = -(float)(1.0 / 9.0);
    a.m_F32[1] = (float)(1.0 / 32.0);   b.m_F32[1] = 64.0f;
    a.m_F32[2] = 2.0f;                  b.m_F32[2] = -0.0625f;
    a.m_F32[3] = 42.0f;                 b.m_F32[3] = 8.666667f;
    a.m_F32[4] = (float)M_PI;           b.m_F32[4] = -4.0;
    a.m_F32[5] = 18.6f;                 b.m_F32[5] = -64.0f;
    a.m_F32[6] = 3.0f;                  b.m_F32[6] = -5.95f;
    a.m_F32[7] = 142.0f;                b.m_F32[7] = (float)M_SQRT2;

    PackedMathF32_Aavx(c, &a, &b);

    size_t w = 9;
    std::cout << ("\nPackedMathF32_Aavx 的结果\n");
    for (unsigned int i = 0; i < 2; i++)
    {
        std::string s0 = (i == 0) ? "a 低半部分:    " : "a 高半部分:    ";
        std::string s1 = (i == 0) ? "b 低半部分:    " : "b 高半部分:    ";

        std::cout << s0 << a.ToStringF32(i) << nl;
        std::cout << s1 << b.ToStringF32(i) << nl;

        for (unsigned int j = 0; j < 8; j++)
        {
            std::cout << std::setw(w) << std::left << c_OprStr[j];
            // ... 后续代码 ...
```

# 示例 Ch14_01

## 清单 14-1

`std::cout << c[j].ToStringF32(i) << nl;`

}

if (i == 0)

`std::cout << nl;`

}

}

```cpp
static void PackedMathF64(void)
{
    YmmVal a, b, c[8];
    const char nl = '\n';

    a.m_F64[0] = 2.0;           b.m_F64[0] = M_PI;
    a.m_F64[1] = 4.0 ;          b.m_F64[1] = M_E;
    a.m_F64[2] = 7.5;           b.m_F64[2] = -9.125;
    a.m_F64[3] = 3.0;           b.m_F64[3] = -M_PI;

    PackedMathF64_Aavx(c, &a, &b);

    size_t w = 9;
    std::cout << ("\nPackedMathF64_Aavx 的结果\n");

    for (unsigned int i = 0; i < 2; i++)
    {
        std::string s0 = (i == 0) ? "a 低半部分:    " : "a 高半部分:    ";
        std::string s1 = (i == 0) ? "b 低半部分:    " : "b 高半部分:    ";

        std::cout << s0 << a.ToStringF64(i) << nl;
        std::cout << s1 << b.ToStringF64(i) << nl;

        for (unsigned int j = 0; j < 8; j++)
        {
            std::cout << std::setw(w) << std::left << c_OprStr[j];
            std::cout << c[j].ToStringF64(i) << nl;
        }

        if (i == 0)
            std::cout << nl;
    }
}
```

;-------------------------------------------------
;               Ch14_01_fasm.asm
;-------------------------------------------------

```asm
.const
r8_AbsMask  qword 07fffffffffffffffh
r4_AbsMask  dword 07fffffffh

;--------------------------------------------------------------------------
; extern void PackedMathF32_Aavx(YmmVal c[8], const YmmVal* a, const YmmVal* b);
;--------------------------------------------------------------------------
.code
PackedMathF32_Aavx proc

vmovaps ymm0,ymmword ptr [rdx]      ;ymm0 = a
vmovaps ymm1,ymmword ptr [r8]       ;ymm1 = b

vaddps ymm2,ymm0,ymm1               ;SPFP 加法
vmovaps ymmword ptr[rcx],ymm2

vsubps ymm2,ymm0,ymm1               ;SPFP 减法
vmovaps ymmword ptr[rcx+32],ymm2

vmulps ymm2,ymm0,ymm1               ;SPFP 乘法
vmovaps ymmword ptr[rcx+64],ymm2

vdivps ymm2,ymm0,ymm1               ;SPFP 除法
vmovaps ymmword ptr[rcx+96],ymm2

vminps ymm2,ymm0,ymm1               ;SPFP 最小值
vmovaps ymmword ptr[rcx+128],ymm2

vmaxps ymm2,ymm0,ymm1               ;SPFP 最大值
vmovaps ymmword ptr[rcx+160],ymm2

vsqrtps ymm2,ymm0                   ;SPFP sqrt(a)
vmovaps ymmword ptr[rcx+192],ymm2

vbroadcastss ymm3,real4 ptr [r4_AbsMask] ;加载绝对值掩码
vandps ymm2,ymm3,ymm1                    ;SPFP abs(b)
vmovaps ymmword ptr[rcx+224],ymm2

vzeroupper                          ;清除高位 YMM/ZMM 位
ret

PackedMathF32_Aavx endp

;--------------------------------------------------------------------------
; extern void PackedMathF64_Aavx(YmmVal c[8], const YmmVal* a, const YmmVal* b);
;--------------------------------------------------------------------------
PackedMathF64_Aavx proc

vmovapd ymm0,ymmword ptr [rdx]      ;ymm0 = a
vmovapd ymm1,ymmword ptr [r8]       ;ymm1 = b

vaddpd ymm2,ymm0,ymm1               ;DPFP 加法
vmovapd ymmword ptr[rcx],ymm2

vsubpd ymm2,ymm0,ymm1               ;DPFP 减法
vmovapd ymmword ptr[rcx+32],ymm2

vmulpd ymm2,ymm0,ymm1               ;DPFP 乘法
vmovapd ymmword ptr[rcx+64],ymm2

vdivpd ymm2,ymm0,ymm1               ;DPFP 除法
vmovapd ymmword ptr[rcx+96],ymm2

vminpd ymm2,ymm0,ymm1               ;DPFP 最小值
vmovapd ymmword ptr[rcx+128],ymm2

vmaxpd ymm2,ymm0,ymm1               ;DPFP 最大值
vmovapd ymmword ptr[rcx+160],ymm2

vsqrtpd ymm2,ymm0                   ;DPFP sqrt(a)
vmovapd ymmword ptr[rcx+192],ymm2

vbroadcastsd ymm3,real8 ptr [r8_AbsMask] ;加载绝对值掩码
vandpd ymm2,ymm3,ymm1                    ;DPFP abs(b)
vmovapd ymmword ptr[rcx+224],ymm2

vzeroupper                          ;清除高位 YMM/ZMM 位
ret

PackedMathF64_Aavx endp

end
```

清单 14-1 中的第一个文件 `Ch14_01.h` 包含了本例的函数声明。请注意，`PackedMathF32_Aavx()` 和 `PackedMathF64_Aavx()` 都需要 `YmmVal` 类型的参数。回顾第 3 章的讨论，`YmmVal` 对象包含一个简单的 C++ 联合体，其成员对应于 256 位宽的 x86-AVX 操作数的打包数据类型（参见清单 3-1）。清单 14-1 中的下一个文件是 `Ch14_01.cpp`。该文件包含两个函数，分别名为 `PackedMathF32()` 和 `PackedMathF64()`。这两个函数分别负责为汇编语言函数 `PackedMathF32_Aavx()` 和 `PackedMathF64_Aavx()` 初始化测试用例。它们还负责格式化结果并将其流式输出到 `std::cout`。

文件 `Ch14_01_fasm.asm` 以一个 `.const` 节开始，该节定义了用于计算浮点数绝对值的掩码。请注意，`r8_AbsMask` 和 `r4_AbsMask` 的最高有效位都设置为零，而所有其他位都设置为 1。每个掩码中的最高有效位对应浮点数的符号位。同时还要注意，`r8_AbsMask` 和 `r4_AbsMask` 都正确对齐了，因为汇编器会自动将每个 `.const` 节的起始位置对齐到双四字（16 字节）边界。

函数 `PackedMathF32_Aavx()` 以一条 `vmovaps ymm0, ymmword ptr [rdx]`（移动对齐打包单精度浮点值）指令开始，该指令将参数值 `a` 加载到寄存器 `YMM0` 中。紧接着是一条 `vmovaps ymm1, ymmword ptr [r8]` 指令，它将参数值 `b` 加载到 `YMM1` 中。在加载 `YMM` 寄存器时，`vmovaps` 指令要求其内存中的源操作数在 32 字节边界上对齐（回想一下，`YmmVal` 的声明中包含一个 `alignas(32)` 说明符）。然后，下一条指令 `vaddps ymm2, ymm0, ymm1`（打包单精度浮点值加法）将寄存器 `YMM0`（`a`）和 `YMM1`（`b`）中的浮点元素相加，并将结果保存在寄存器 `YMM2` 中。随后的 `vmovaps ymmword ptr [rcx], ymm2` 指令将 `YMM2` 中得到的打包和结果保存到 `c[0]`。

接下来的代码块演示了使用 256 位宽操作数和单精度浮点元素的其他打包算术运算。`vsubps`（打包单精度浮点值减法）、`vmulps`（打包单精度浮点值乘法）和 `vdivps`（打包单精度浮点值除法）分别执行打包的减法、乘法和除法运算。指令 `vminps`（单精度浮点值最小值）、`vmaxps`（单精度浮点值最大值）和 `vsqrtps`（单精度浮点值平方根）分别计算打包的最小值、最大值和平方根。

在计算平方根之后，`PackedMathF32_Aavx()` 使用了一条 `vbroadcastss ymm3, real4 ptr [r4_AbsMask]`（加载并广播浮点数据）指令，该指令将 `r4_AbsMask`（`0x7FFFFFFF`）加载到 `YMM3` 的每个双字元素中。下一条指令 `vandps ymm2, ymm3, ymm1`（打包单精度浮点值按位逻辑与）对寄存器 `YMM3` 和 `YMM1` 执行按位逻辑与运算，并将结果保存在 `YMM2` 中。此与运算将 `YMM1` 中每个单精度浮点元素的符号位清零，从而得到绝对值。

在其 `ret` 指令之前，函数 `PackedMathF32_Aavx()` 使用了一条 `vzeroupper` 指令。在操作上，该指令将寄存器 `YMM0`–`YMM15`（`ZMM0`–`ZMM15`）的高 128（384）位清零；`vzeroupper` 不会修改寄存器 `XMM0`–`XMM15`。使用 `vzeroupper` 指令的真正原因是为了避免处理器从执行 x86-AVX 指令过渡到执行传统的 x86-SSE 指令时可能发生的潜在延迟。任何使用 `YMM` 或 `ZMM` 寄存器操作数的函数，在执行 `ret` 指令或调用任何可能使用 x86-SSE 传统指令（包括 C++ 库函数）的函数之前，都应始终包含一条 `vzeroupper` 指令。函数也可以使用 `vzeroall`（清零 `XMM`、`YMM` 和 `ZMM` 寄存器）指令作为 `vzeroupper` 的替代方案。`vzeroall` 指令会清零寄存器 `XMM0`–`XMM15`、`YMM0`–`YMM15` 和 `ZMM0`–`ZMM15` 中的所有位；它不会修改寄存器 `ZMM16`–`ZMM31` 中的任何位。

在清单 14-1 中，紧接 `PackedMathF32_Aavx()` 之后的是函数 `PackedMathF64_Aavx`。该函数演示了使用 256 位宽操作数和双精度浮点元素的常见算术运算。请注意，双精度变体的指令助记符使用“`pd`”后缀而不是“`ps`”。以下是源代码示例 `Ch14_01` 的结果：

```
Results for PackedMathF32_Aavx

a lo:          36.000000       0.031250   |        2.000000       42.000000

b lo:          -0.111111      64.000000   |       -0.062500        8.666667

Add            35.888889      64.031250   |        1.937500       50.666668

Sub            36.111111     -63.968750   |        2.062500       33.333332

Mul            -4.000000       2.000000   |       -0.125000      364.000000

Div          -324.000000       0.000488   |      -32.000000        4.846154

Min            -0.111111       0.031250   |       -0.062500        8.666667

Max            36.000000      64.000000   |        2.000000       42.000000

Sqrt a          6.000000       0.176777   |        1.414214        6.480741

Abs b           0.111111      64.000000   |        0.062500        8.666667

a hi:           3.141593      18.600000   |        3.000000      142.000000

b hi:          -4.000000     -64.000000   |       -5.950000        1.414214

Add            -0.858407     -45.400002   |       -2.950000      143.414215

Sub             7.141593      82.599998   |        8.950000      140.585785

Mul           -12.566371   -1190.400024   |      -17.849998      200.818329

Div            -0.785398      -0.290625   |       -0.504202      100.409164

Min            -4.000000     -64.000000   |       -5.950000        1.414214

Max             3.141593      18.600000   |        3.000000      142.000000

Sqrt a          1.772454       4.312772   |        1.732051       11.916375

Abs b           4.000000      64.000000   |        5.950000        1.414214

Results for PackedMathF64_Aavx

a lo:                     2.000000000000   |                 4.000000000000

b lo:                     3.141592653590   |                 2.718281828459

Add                       5.141592653590   |                 6.718281828459
```

Sub                      -1.141592653590   |                 1.281718171541

Mul                       6.283185307180   |                10.873127313836

Div                       0.636619772368   |                 1.471517764686

Min                       2.000000000000   |                 2.718281828459

Max                       3.141592653590   |                 4.000000000000

Sqrt a                    1.414213562373   |                 2.000000000000

Abs b                     3.141592653590   |                 2.718281828459

a hi:                     7.500000000000   |                 3.000000000000

b hi:                    -9.125000000000   |                -3.141592653590

Add                      -1.625000000000   |                -0.141592653590

Sub                      16.625000000000   |                 6.141592653590

Mul                     -68.437500000000   |                -9.424777960769

Div                      -0.821917808219   |                -0.954929658551

Min                      -9.125000000000   |                -3.141592653590

Max                       7.500000000000   |                 3.000000000000

Sqrt a                    2.738612787526   |                 1.732050807569

Abs b                     9.125000000000   |                 3.141592653590

## 浮点数比较

在第 3 章中，你学习了如何使用打包单精度和双精度浮点操作数执行比较操作（参见示例 `Ch03_02`）。接下来的源代码示例 `Ch14_02` 演示了如何使用 AVX 指令 `vcmpps`（比较打包单精度浮点值）和 `vcmppd`（比较打包双精度浮点值）进行打包浮点数比较操作。代码清单 14-2 展示了示例 `Ch14_02` 的汇编语言代码。代码清单 14-2 中未显示执行测试用例初始化的 C++ 代码，因为该代码与示例 `Ch03_02` 中使用的代码相同。

```
;-------------------------------------------------
;               cmpequ.asmh
;-------------------------------------------------
; 浮点数基本比较谓词
CMP_EQ_OQ       equ 00h
CMP_LT_OS       equ 01h
CMP_LE_OS       equ 02h
CMP_UNORD_Q     equ 03h
CMP_NEQ_UQ      equ 04h
CMP_NLT_US      equ 05h
CMP_GE_US       equ 05h
CMP_NLE_US      equ 06h
CMP_GT_US       equ 06h
CMP_ORD_Q       equ 07h

; 浮点数扩展比较谓词
CMP_EQ_UQ       equ 08h
CMP_NGE_US      equ 09h
CMP_NGT_US      equ 0ah
CMP_FALSE_OQ    equ 0bh
CMP_NEQ_OQ      equ 0ch
CMP_GE_OS       equ 0dh
CMP_GT_OS       equ 0eh
CMP_TRUE_UQ     equ 0fh
CMP_EQ_OS       equ 10h
CMP_LT_OQ       equ 11h
CMP_LE_OQ       equ 12h
CMP_UNORD_S     equ 13h
CMP_NEQ_US      equ 14h
CMP_NLT_UQ      equ 15h
CMP_NLE_UQ      equ 16h
CMP_ORD_S       equ 17h
CMP_EQ_US       equ 18h
CMP_NGE_UQ      equ 19h
CMP_NGT_UQ      equ 1ah
CMP_FALSE_OS    equ 1bh
CMP_NEQ_OS      equ 1ch
CMP_GE_OQ       equ 1dh
CMP_GT_OQ       equ 1eh
CMP_TRUE_US     equ 1fh

; 打包整数比较谓词
CMP_EQ          equ 00h
CMP_LT          equ 01h
CMP_LE          equ 02h
CMP_FALSE       equ 03h
CMP_NEQ         equ 04h
CMP_NLT         equ 05h
CMP_GE          equ 05h
CMP_NLE         equ 06h
CMP_GT          equ 06h
CMP_TRUE        equ 07h

;-------------------------------------------------
;               Ch14_02_fasm.asm
;-------------------------------------------------
include macros.inc

;--------------------------------------------------------------------------
; extern "C" void PackedCompareF32_Aavx(YmmVal c[8], const YmmVal* a, const YmmVal* b);
;--------------------------------------------------------------------------
.code
PackedCompareF32_Aavx proc
vmovaps ymm0,ymmword ptr [rdx]      ;ymm0 = a
vmovaps ymm1,ymmword ptr [r8]       ;ymm1 = b

vcmpps ymm2,ymm0,ymm1,CMP_EQ_OQ     ;打包比较 EQ
vmovaps ymmword ptr[rcx],ymm2

vcmpps ymm2,ymm0,ymm1,CMP_NEQ_OQ    ;打包比较 NEQ
vmovaps ymmword ptr[rcx+32],ymm2

vcmpps ymm2,ymm0,ymm1,CMP_LT_OQ     ;打包比较 LT
vmovaps ymmword ptr[rcx+64],ymm2

vcmpps ymm2,ymm0,ymm1,CMP_LE_OQ     ;打包比较 LE
vmovaps ymmword ptr[rcx+96],ymm2

vcmpps ymm2,ymm0,ymm1,CMP_GT_OQ     ;打包比较 GT
vmovaps ymmword ptr[rcx+128],ymm2

vcmpps ymm2,ymm0,ymm1,CMP_GE_OQ     ;打包比较 GE
vmovaps ymmword ptr[rcx+160],ymm2

vcmpps ymm2,ymm0,ymm1,CMP_ORD_Q     ;打包比较 ORD
vmovaps ymmword ptr[rcx+192],ymm2

vcmpps ymm2,ymm0,ymm1,CMP_UNORD_Q   ;打包比较 UNORD
vmovaps ymmword ptr[rcx+224],ymm2
ret
PackedCompareF32_Aavx endp
end
```

# 代码清单 14-2 与函数说明

## 代码清单

```assembly
vzeroupper

ret

PackedCompareF32_Aavx endp

;--------------------------------------------------------------------------

; extern "C" void PackedCompareF64_Aavx(YmmVal c[8], const YmmVal* a, const YmmVal* b);

;--------------------------------------------------------------------------

PackedCompareF64_Aavx proc

vmovapd ymm0,ymmword ptr [rdx]      ;ymm0 = a

vmovapd ymm1,ymmword ptr [r8]       ;ymm1 = b

vcmppd ymm2,ymm0,ymm1,CMP_EQ_OQ     ;打包比较 EQ

vmovapd ymmword ptr[rcx],ymm2

vcmppd ymm2,ymm0,ymm1,CMP_NEQ_OQ    ;打包比较 NEQ

vmovapd ymmword ptr[rcx+32],ymm2

vcmppd ymm2,ymm0,ymm1,CMP_LT_OQ     ;打包比较 LT

vmovapd ymmword ptr[rcx+64],ymm2

vcmppd ymm2,ymm0,ymm1,CMP_LE_OQ     ;打包比较 LE

vmovapd ymmword ptr[rcx+96],ymm2

vcmppd ymm2,ymm0,ymm1,CMP_GT_OQ     ;打包比较 GT

vmovapd ymmword ptr[rcx+128],ymm2

vcmppd ymm2,ymm0,ymm1,CMP_GE_OQ     ;打包比较 GE

vmovapd ymmword ptr[rcx+160],ymm2

vcmppd ymm2,ymm0,ymm1,CMP_ORD_Q     ;打包比较 ORD

vmovapd ymmword ptr[rcx+192],ymm2

vcmppd ymm2,ymm0,ymm1,CMP_UNORD_Q   ;打包比较 UNORD

vmovapd ymmword ptr[rcx+224],ymm2

vzeroupper

ret

PackedCompareF64_Aavx endp

end

示例 Ch14_02
```

代码清单 14-2 以汇编语言头文件 `cmpequ.asmh` 开头。该文件包含一系列汇编器 equate 指令，这些指令为指令 `vcmpps` 和 `vcmppd` 使用的比较谓词定义了符号名称。相同的 equate 也可用于 AVX 指令 `vcmpss`（比较标量单精度浮点值）和 `vcmpsd`（比较标量双精度浮点值）。第 3 章包含关于这些 equate 中使用的后缀含义的更多信息。

函数 `PackedCompareF32_Aavx()` 以两条 `vmovaps` 指令开始执行，这两条指令分别将参数值 `a` 和 `b` 加载到寄存器 `YMM0` 和 `YMM1` 中。下一条指令 `vcmpps ymm2,ymm0,ymm1,CMP_EQ_OQ` 比较 `YMM0` 和 `YMM1` 中对应的单精度浮点元素是否相等。如果元素相等，则 `YMM2` 中对应的元素位置被设置为 `0xFFFFFFFF`；否则，被设置为 `0x00000000`。随后的 `vmovaps ymmword ptr[rcx],ymm2` 指令将 `vcmpps` 的结果保存到 `c[0]`。

`PackedCompareF32_Aavx()` 中的其余指令执行其他常见的比较操作。请注意，每条 `vcmpps` 指令都使用不同的比较谓词。与前面的示例一样，`PackedCompareF32_Aavx()` 在其 `ret` 指令之前使用了一条 `vzeroupper` 指令。代码清单 14-2 中还展示了函数 `PackedCompareF64_Aavx()`，该函数演示了打包双精度浮点数比较。

## 运行结果

以下是源代码示例 Ch14_02 的结果：

```
Results for PackedCompareF32_Aavx

a lo:           2.000000       7.000000   |       -6.000000        3.000000

b lo:           1.000000      12.000000   |       -6.000000        8.000000

EQ              00000000       00000000   |        FFFFFFFF        00000000

NE              FFFFFFFF       FFFFFFFF   |        00000000        FFFFFFFF

LT              00000000       FFFFFFFF   |        00000000        FFFFFFFF

LE              00000000       FFFFFFFF   |        FFFFFFFF        FFFFFFFF

GT              FFFFFFFF       00000000   |        00000000        00000000

GE              FFFFFFFF       00000000   |        FFFFFFFF        00000000

ORDERED         FFFFFFFF       FFFFFFFF   |        FFFFFFFF        FFFFFFFF

UNORDERED       00000000       00000000   |        00000000        00000000

a hi:         -16.000000       3.500000   |        3.141593        1.414214

b hi:         -36.000000       3.500000   |       -6.000000             nan

EQ              00000000       FFFFFFFF   |        00000000        00000000

NE              FFFFFFFF       00000000   |        FFFFFFFF        00000000

LT              00000000       00000000   |        00000000        00000000

LE              00000000       FFFFFFFF   |        00000000        00000000

GT              FFFFFFFF       00000000   |        FFFFFFFF        00000000

GE              FFFFFFFF       FFFFFFFF   |        FFFFFFFF        00000000

ORDERED         FFFFFFFF       FFFFFFFF   |        FFFFFFFF        00000000

UNORDERED       00000000       00000000   |        00000000        FFFFFFFF
```

# 浮点数组操作示例

## `PackedCompareF64_Aavx` 的结果

```
a lo:                    2.000000000000   |                  3.141592653590
b lo:                    2.718281828459   |                 -0.318309886184
EQ                     0000000000000000   |                0000000000000000
NE                     FFFFFFFFFFFFFFFF   |                FFFFFFFFFFFFFFFF
LT                     FFFFFFFFFFFFFFFF   |                0000000000000000
LE                     FFFFFFFFFFFFFFFF   |                0000000000000000
GT                     0000000000000000   |                FFFFFFFFFFFFFFFF
GE                     0000000000000000   |                FFFFFFFFFFFFFFFF
ORDERED                FFFFFFFFFFFFFFFF   |                FFFFFFFFFFFFFFFF
UNORDERED              0000000000000000   |                0000000000000000
a hi:                   12.000000000000   |                             nan
b hi:                   42.000000000000   |                  1.414213562373
EQ                     0000000000000000   |                0000000000000000
NE                     FFFFFFFFFFFFFFFF   |                0000000000000000
LT                     FFFFFFFFFFFFFFFF   |                0000000000000000
LE                     FFFFFFFFFFFFFFFF   |                0000000000000000
GT                     0000000000000000   |                0000000000000000
GE                     0000000000000000   |                0000000000000000
ORDERED                FFFFFFFFFFFFFFFF   |                0000000000000000
UNORDERED              0000000000000000   |                FFFFFFFFFFFFFFFF
```

一些 x86 汇编器（包括 MASM）支持 `vcmpps` 和 `vcmppd` 指令的伪操作形式。伪操作形式是模拟的指令助记符，其中包含一个内嵌的比较谓词。例如，在 `PackedCompareF32_Aavx()` 中，本可以使用 `vcmpeqps ymm2,ymm0,ymm1` 来代替 `vcmpps ymm2,ymm0,ymm1,CMP_EQ_OQ`。我个人更喜欢后一种风格，因为它更容易辨别比较谓词。

## 浮点数组

在本节中，你将学习如何使用 AVX 指令，利用浮点数组的元素执行 SIMD 计算。第一个源示例解释了如何计算浮点数组的样本均值和样本标准差。接下来是一个源代码示例，演示了如何使用浮点数组的元素执行打包的平方根和比较操作。

### 均值和标准差

在第 3 章中，你学习了如何使用 C++ SIMD 内联函数计算单精度浮点值数组的均值和标准差（参见示例 `Ch03_04`）。接下来的源代码示例名为 `Ch14_03`，演示了如何使用 x86-64 汇编语言和 AVX SIMD 指令执行相同的计算。清单 14-3 展示了示例 `Ch14_03` 的汇编语言源代码。

```assembly
;-------------------------------------------------
;               Ch14_03_fasm.asm
;-------------------------------------------------
;--------------------------------------------------------------------------
; extern "C" bool CalcMeanF32_Aavx(float* mean, const float* x, size_t n);
;--------------------------------------------------------------------------
NSE     equ 8                               ;num_simd_elements

.code
CalcMeanF32_Aavx proc
; 验证参数
cmp r8,2                            ;n >= 2?
jb BadArg                           ;若不满足则跳转
test rdx,01fh                       ;x 是否 32 字节对齐?
jnz BadArg                          ;若不满足则跳转

; 初始化
mov rax,-NSE                        ;初始化 i
vxorps ymm5,ymm5,ymm5               ;打包的和 = 0.0;

Loop1:  add rax,NSE                         ;i += NSE
        mov r10,r8                          ;r10 = n
        sub r10,rax                         ;r10 = n - i
        cmp r10,NSE                         ;n - i >= NSE?
        jb @F                               ;若不满足则跳转
        vaddps ymm5,ymm5,ymmword ptr [rdx+rax*4]    ;添加元素 x[i:i+7]
        jmp Loop1                                   ;重复循环直到完成

; 将打包的和缩减为单个值
@@:     vextractf128 xmm1,ymm5,1                ;提取高 4 个打包的和
        vaddps xmm2,xmm1,xmm5                   ;xmm2 = 4 个打包的和
        vhaddps xmm3,xmm2,xmm2                  ;xmm3[63:0] = 2 个打包的和
        vhaddps xmm5,xmm3,xmm3                  ;xmm5[31:0] = 总和

Loop2:  cmp rax,r8                              ;i >= n?
        jae @F                                  ;若是则跳转
        vaddss xmm5,xmm5,real4 ptr[rdx+rax*4]   ;sum += x[i]
        inc rax                                 ;i += 1
        jmp Loop2                               ;重复循环直到完成

; 计算均值
@@:     vcvtsi2ss xmm0,xmm0,r8              ;将 n 转换为 SPFP
        vdivss xmm1,xmm5,xmm0               ;mean = sum / n
        vmovss real4 ptr [rcx],xmm1         ;保存均值
        mov eax,1                           ;设置成功代码
        vzeroupper                          ;清除高位的 YMM/ZMM 位
        ret
```

清单 14-3 `CalcStDevF32_Aavx`

```asm
; extern "C" bool CalcMeanF32_Aavx(float* mean, const float* x, size_t n);

;--------------------------------------------------------------------------
CalcMeanF32_Aavx proc
    cmp r8,0                            ;n == 0?
    je BadArg                           ;若不满足则跳转

    test rdx,01fh                       ;x 是否 32 字节对齐?
    jnz BadArg                          ;若不满足则跳转

    ; 初始化
    vxorps ymm5,ymm5,ymm5               ;打包的和 = 0.0;
    mov rax,-NSE                        ;初始化 i
    vmovss real4 ptr [rsp+8],xmm3       ;保存均值 (未使用)

Loop1:  add rax,NSE                         ;i += NSE
    mov r10,r8                          ;r10 = n
    sub r10,rax                         ;r10 = n - i
    cmp r10,NSE                         ;n - i >= NSE?
    jb @F                               ;若不满足则跳转

    vmovaps ymm0,ymmword ptr [rdx+rax*4]    ;加载元素 x[i:i+7]
    vaddps ymm5,ymm5,ymm0                   ;更新打包的和
    jmp Loop1                               ;重复循环直到完成

; 将打包的和缩减为单个值
@@:     vextractf128 xmm1,ymm5,1                ;提取高 4 个打包的和
    vaddps xmm2,xmm1,xmm5                   ;xmm2 = 4 个打包的和
    vhaddps xmm3,xmm2,xmm2                  ;xmm3[63:0] = 2 个和
    vhaddps xmm5,xmm3,xmm3                  ;xmm5[31:0] = 和

Loop2:  cmp rax,r8                              ;i >= n?
    jae @F                                  ;若是则跳转

    vmovss xmm0,real4 ptr [rdx+rax*4]       ;加载 x[i]
    vaddss xmm5,xmm5,xmm0                   ;更新和
    inc rax                                 ;i += 1
    jmp Loop2                               ;重复循环直到完成

; 计算平均值
@@:     vcvtsi2ss xmm0,xmm0,r8              ;将 n 转换为 SPFP
    vdivss xmm1,xmm5,xmm0               ;mean = sum / n
    vmovss real4 ptr [rcx],xmm1          ;保存平均值

    mov eax,1                           ;设置成功代码
    vzeroupper                          ;清除高位的 YMM/ZMM 位
    ret

BadArg: xor eax,eax                         ;设置错误返回代码
    ret
CalcMeanF32_Aavx endp

;--------------------------------------------------------------------------

; extern "C" bool CalcStDevF32_Aavx(float* st_dev, const float* x, size_t n,
;   float mean);

;--------------------------------------------------------------------------
CalcStDevF32_Aavx proc
    cmp r8,2                            ;n >= 2?
    jb BadArg                           ;若不满足则跳转

    test rdx,01fh                       ;x 是否 32 字节对齐?
    jnz BadArg                          ;若不满足则跳转

    ; 初始化
    mov rax,-NSE                        ;初始化 i
    vxorps ymm5,ymm5,ymm5               ;打包的平方和 = 0.0;
    vmovss real4 ptr [rsp+8],xmm3       ;保存均值
    vbroadcastss ymm4,real4 ptr [rsp+8] ;ymm4 = 打包的均值

Loop1:  add rax,NSE                         ;i += NSE
    mov r10,r8                          ;r10 = n
    sub r10,rax                         ;r10 = n - i
    cmp r10,NSE                         ;n - i >= NSE?
    jb @F                               ;若不满足则跳转

    vmovaps ymm0,ymmword ptr [rdx+rax*4]    ;加载元素 x[i:i+7]
    vsubps ymm1,ymm0,ymm4                   ;ymm1 = 打包的 x[i] - mean
    vmulps ymm2,ymm1,ymm1                   ;ymm2 = 打包的 (x[i] - mean) ** 2
    vaddps ymm5,ymm5,ymm2                   ;更新打包的平方和
    jmp Loop1                               ;重复循环直到完成

; 将打包的平方和缩减为单个值
@@:     vextractf128 xmm1,ymm5,1                ;提取高 4 个打包的平方和
    vaddps xmm2,xmm1,xmm5                   ;xmm2 = 4 个打包的平方和
    vhaddps xmm3,xmm2,xmm2                  ;xmm3[63:0] = 2 个平方和
    vhaddps xmm5,xmm3,xmm3                  ;xmm5[31:0] = 平方和

Loop2:  cmp rax,r8                              ;i >= n?
    jae @F                                  ;若是则跳转

    vmovss xmm0,real4 ptr [rdx+rax*4]       ;加载 x[i]
    vsubss xmm1,xmm0,xmm4                   ;xmm1 = x[i] - mean
    vmulss xmm2,xmm1,xmm1                   ;xmm2 = (x[i] - mean) ** 2
    vaddss xmm5,xmm5,xmm2                   ;更新平方和
    inc rax                                 ;i += 1
    jmp Loop2                               ;重复循环直到完成

; 计算标准差
@@:     dec r8                              ;r8 = n - 1
    vcvtsi2ss xmm0,xmm0,r8              ;将 n - 1 转换为 SPFP
    vdivss xmm1,xmm5,xmm0               ;var = sum_sqs / (n - 1)
    vsqrtss xmm2,xmm2,xmm1              ;sd = sqrt(var)
    vmovss real4 ptr [rcx],xmm2         ;保存标准差

    mov eax,1                           ;设置成功代码
    vzeroupper                          ;清除高位的 YMM/ZMM 位
    ret

BadArg: xor eax,eax                         ;设置错误返回代码
    ret
CalcStDevF32_Aavx endp

end
```

示例 `Ch14_03`

清单 14-3 中的第一个函数 `CalcMeanF32_Aavx()` 使用 AVX SIMD 指令计算单精度浮点值数组的均值。该函数以一个代码块开始执行，该代码块确保 `n >= 2` 为真，且数组指针 `x` 按 32 字节边界对齐。下一个代码块使用 `mov rax,-NSE` 指令初始化循环索引变量 `i`，并使用 `vxorps ymm5,ymm5,ymm5` 指令将 YMM5 中的八个中间单精度浮点数和初始化为零。

`Loop1` 的每次迭代都以 `add rax,NSE` 指令开始，该指令计算 `i += NSE`。接下来的两条指令 `mov r10,r8` 和 `sub r10,rax` 计算 `n - i`。随后是一条 `cmp r10,NSE` 指令，用于比较 `n - i` 与 `NSE`。如果 `n - i < NSE` 为真，则随后的 `jb @F` 指令终止 `Loop1`，因为剩余元素少于 `NSE` 个。接下来的指令 `vaddps ymm5,ymm5,ymmword ptr [rdx+rax*4]` 将元素 `x[i:i+7]` 加到寄存器 YMM5 中维护的中间和上。

`Loop1` 之后的代码块将寄存器 YMM5 中的八个中间和缩减为一个标量值。该块的第一个指令 `vextractf128 xmm1,ymm5,1`（提取浮点值）将 YMM5 中的高四个单精度浮点元素复制到寄存器 XMM1。下一条指令 `vaddps xmm2,xmm1,xmm5` 将中间和的数量从八个减少到四个。接下来的两条指令 `vhaddps xmm3,xmm2,xmm2` 和 `vhaddps xmm5,xmm3,xmm3`（打包单精度浮点水平加法）将四个中间和缩减为一个标量值，如图 14-1 所示。

![图 14-1](img/519226_1_En_14_Fig1_HTML.png)

图 14-1

`CalcMeanF32a_Aavx()` 中八个单精度浮点值的缩减

缩减操作之后，`CalcMeanF32_Aavx()` 使用另一个 for 循环（`Loop2`），通过 `vaddss xmm5,xmm5,real4 ptr[rdx+rax*4]` 指令将数组 `x` 中的任何剩余元素加到 `sum` 上。最终均值使用指令 `vcvtsi2ss xmm0,xmm0,r8`（将 `n` 转换为单精度浮点值）和 `vdivss xmm1,xmm5,xmm0` 计算得出。

清单 14-3 中还显示了函数 `CalcStDevF32_Aavx()`，该函数计算标准差。此函数的布局与 `CalcMeanF32_Aavx()` 类似，但有一些细微变化。在初始化代码块中，`CalcStDevF32_Aavx()` 使用指令对 `vmovss real4 ptr [rsp+8],xmm3` 和 `vbroadcastss ymm4,real4 ptr [rsp+8]` 将参数值 `mean`（XMM3）复制到 YMM4 的每个元素位置。在广播操作之前临时将 `mean` 复制到栈上的原因是，AVX `vbroadcastss` 指令需要一个内存中的源操作数（在支持 AVX2 的系统上，`vbroadcastss` 也可以与 XMM 寄存器源操作数一起使用）。

`CalcStDevF32_Aavx()` 中 `Loop1` 的每次迭代都使用元素 `x[i:i+7]` 计算打包的平方和。更新 `i` 并终止 `Loop1` 的代码与 `CalcMeanF32_Aavx()` 中使用的代码相同。`vmovaps ymm0,ymmword ptr [rdx+rax*4]` 指令将元素 `x[i:i+7]` 加载到寄存器 YMM0 中。随后是指令三元组 `vsubps ymm1,ymm0,ymm4`、`vmulps ymm2,ymm1,ymm1` 和 `vaddps ymm5,ymm5,ymm2`，用于更新 YMM5 中维护的平方和。

打包平方和的缩减也使用了相同的 `vextractf128`、`vaddps` 和 `vhaddps` 指令序列。缩减之后，`Loop2` 处理数组 `x` 中的任何剩余元素。`CalcStDevF32_Aavx()` 中的最后一个代码块使用 AVX 标量算术计算标准差。以下是源代码示例 Ch14_03 的结果：

```
Results for CalcMeanF32_Cpp and CalcStDevF32_Cpp

mean1:    49.602146  st_dev1:  27.758242

Results for CalcMeanF32_Aavx and CalcStDevF32_Aavx

mean2:    49.602154  st_dev2:  27.758245
```

C++ 和汇编语言函数之间的微小值差异是由于浮点指令序列不同造成的。请记住，浮点运算是不可结合的。如果你正在开发一个包含相同计算函数的标准 C++ 和 x86-AVX 汇编语言版本的应用程序，这一点需要牢记，因为结果可能会略有不同。

### 距离计算

清单 14-4 显示了示例 Ch14_04 的源代码。此示例使用双精度浮点 AVX 指令计算二维网格上两点之间的欧几里得距离。源代码示例 Ch14_04 是源代码示例 Ch03_07 的重复，主要区别在于使用汇编语言执行 SIMD 距离和三元运算符计算，而不是 C++ SIMD 内联函数。

```c
//------------------------------------------------
//               Ch14_04.h
//------------------------------------------------
#pragma once

// 下面的 PA 结构体成员必须与 Ch14_04_fasm.asm 中声明的 PA 结构体一致
struct PA
{
    double* X1;
    double* Y1;
    double* X2;
    double* Y2;
    double* Dist1;
    double* Dist2;
    double* DistCmp1;
    double* DistCmp2;
    size_t NumPoints;
};

// Ch14_04_fcpp.cpp
extern bool CalcDistancesF64(PA& pa);
extern void CompareDistancesF64(PA& pa, double cmp_val);

// Ch14_04_fasm.asm
extern "C" bool CalcDistancesF64_Aavx(PA& pa);
extern "C" void CompareDistancesF64_Aavx(PA& pa, const double* cmp_val);

// Ch14_04_misc.cpp
extern "C" bool CheckArgs(PA& pa);
extern void FillPAF64(PA& pa, double min_val, double max_val, unsigned int rng_seed);

// 杂项常量
const size_t c_NumPoints = 21;
const unsigned int c_RngSeed = 39;
const double c_ArrayFillMin = 1.0;
const double c_ArrayFillMax = 75.0;
const double c_CmpVal = 50.0;
const size_t c_Alignment = 32;
```

```asm
;-------------------------------------------------
;               Ch14_04_fasm.asm
;-------------------------------------------------

include macro64.inc

include win64.inc

; 下面的 PA 结构体成员必须与 Ch14_04.h 中声明的 PA 结构体一致
PA          struct
X1          qword ?
Y1          qword ?
X2          qword ?
Y2          qword ?
Dist1       qword ?
Dist2       qword ?
DistCmp1    qword ?
DistCmp2    qword ?
NumPoints   qword ?
PA          ends

NSE         equ 4                           ;num_simd_elements

.const
r8_minus2   real8 -2.0

;--------------------------------------------------------------------------
; extern "C" bool CalcDistancesF64_Aavx(PA& pa);
```

# 汇编代码文档

## CalcDistancesF64_Aavx 过程

```assembly
;--------------------------------------------------------------------------

extrn `CheckArgs`:proc

`.code`

`CalcDistancesF64_Aavx` `proc` `frame`

CreateFrame_M `CDIS_`,0,0,`r12`,`r13`

EndProlog_M

; 确保所有 `PA` 指针已正确对齐

mov `r12`,`rcx`                             ;保存 `pa`

sub `rsp`,32                              ;为 `CheckArgs` 分配主调函数区域

call `CheckArgs`                          ;验证 `pa` 中的指针

or `eax`,`eax`

jz `Error`                                ;如果 `CheckArgs` 失败则跳转

; 初始化

mov `rdx`,`qword ptr` [`r12`+`PA.NumPoints`]    ;`rdx` = `NumPoints`

mov `r8`,`qword ptr`  [`r12`+`PA.X1`]           ;`r8` = `X1` 数组指针

mov `r9`,`qword ptr`  [`r12`+`PA.X2`]           ;`r9` = `X2` 数组指针

mov `r10`,`qword ptr` [`r12`+`PA.Y1`]           ;`r10` = `Y1` 数组指针

mov `r11`,`qword ptr` [`r12`+`PA.Y2`]           ;`r11` = `Y2` 数组指针

mov `r12`,`qword ptr` [`r12`+`PA.Dist2`]        ;`r12` = `Dist2` 数组指针

mov `rax`,-`NSE`                            ;初始化 `i`

; 使用打包算术计算距离

`Loop1`:  add `rax`,`NSE`                             ;`i` += `NSE`

mov `r13`,`rdx`                             ;`r13` = `NumPoints`

sub `r13`,`rax`                             ;`r13` = `NumPoints` - `i`

cmp `r13`,`NSE`                             ;`NumPoints` - `i` >= `NSE`?

jb `Loop2`                                ;如果不满足则跳转

vmovdqa `ymm0`,`ymmword ptr` [`r8`+`rax`*8]      ;`X1` 值

vsubpd `ymm0`,`ymm0`,`ymmword ptr` [`r9`+`rax`*8]  ;`X1[i:i+3]` - `X2[i:i+3]`

vmulpd `ymm0`,`ymm0`,`ymm0`                    ;计算平方

vmovdqa `ymm1`,`ymmword ptr` [`r10`+`rax`*8]     ;`Y1` 值

vsubpd `ymm1`,`ymm1`,`ymmword ptr` [`r11`+`rax`*8] ;`Y1[i:i+3]` - `Y2[i:i+3]`

vmulpd `ymm1`,`ymm1`,`ymm1`                    ;计算平方

vaddpd `ymm2`,`ymm0`,`ymm1`                    ;打包的平方和

vsqrtpd `ymm3`,`ymm2`                        ;打包的距离

vmovdqa `ymmword ptr` [`r12`+`rax`*8],`ymm3`     ;保存到 `Dist2[i:i+3]`

jmp `Loop1`

; 为最后几个点计算距离

`Loop2`:  cmp `rax`,`rdx`                             ;`i` >= `n`?

jae `Done`                                ;如果满足则跳转

vmovsd `xmm0`,`real8 ptr` [`r8`+`rax`*8]        ;`xmm0` = `X1[i]`

vsubsd `xmm0`,`xmm0`,`real8 ptr` [`r9`+`rax`*8]   ;`xmm0` = `X1[i]` - `X2[i]`

vmulsd `xmm0`,`xmm0`,`xmm0`                   ;`xmm0` = (`X1[i]` - `X2[i]`) ** 2

vmovsd `xmm1`,`real8 ptr` [`r10`+`rax`*8]       ;`xmm1` = `Y1[i]`

vsubsd `xmm1`,`xmm1`,`real8 ptr` [`r11`+`rax`*8]  ;`xmm1` = `Y1[i]` - `Y2[i]`

vmulsd `xmm1`,`xmm1`,`xmm1`                   ;`xmm1` = (`Y1[i]` - `Y2[i]`) ** 2

vaddsd `xmm2`,`xmm0`,`xmm1`                   ;平方和

vsqrtsd `xmm3`,`xmm3`,`xmm2`                  ;距离

vmovsd `real8 ptr`[`r12`+`rax`*8],`xmm3`        ;保存到 `Dist2[i]`

inc `rax`                                 ;`i` += 1

jmp `Loop2`

`Done`:   mov `eax`,1                               ;设置成功返回码

vzeroupper

@@::    DeleteFrame_M `r12`,`r13`

ret

`Error`:  xor `eax`,`eax`                             ;设置错误返回码

jmp @B

`CalcDistancesF64_Aavx` endp

;--------------------------------------------------------------------------

; extern "C" void `CompareDistancesF64_Aavx`(PA& pa, const double* cmp_val);

;--------------------------------------------------------------------------

`CompareDistancesF64_Aavx` proc frame

CreateFrame_M `CD_`,0,32

SaveXmmRegs_M `xmm6`,`xmm7`

EndProlog_M

; 初始化

vbroadcastsd `ymm6`,`real8 ptr` [`rdx`]       ;打包的 `cmp_val`

vbroadcastsd `ymm7`,`real8 ptr` [`r8_minus2`] ;打包的 -2.0

mov `r8`,`qword ptr` [`rcx`+`PA.Dist2`]         ;`r8` = `Dist2` 数组指针

mov `r9`,`qword ptr` [`rcx`+`PA.DistCmp2`]      ;`r9` = `DistCmp2` 数组指针

mov `r10`,`qword ptr` [`rcx`+`PA.NumPoints`]    ;`r10` = `NumPoints`

mov `rax`,-`NSE`                            ;初始化 `i`

; 计算 `DistCmp2` 值

`Loop1`:  add `rax`,`NSE`                             ;`i` += `NSE`

mov `r11`,`r10`                             ;`r11` = `NumPoints`

sub `r11`,`rax`                             ;`r11` = `NumPoints` - `i`

cmp `r11`,`NSE`                             ;`NumPoints` - `i` >= `NSE`?

jb `Loop2`                                ;如果不满足则跳转

vmovdqa `ymm0`,`ymmword ptr` [`r8`+`rax`*8]     ;`ymm0` = `Dist2[i:i+3]`

vcmppd `ymm1`,`ymm0`,`ymm6`,`CMP_GE_OQ`         ;比较 `Dist2[i:i+3]` 与 `cmp_val`

vandpd `ymm2`,`ymm1`,`ymm7`                   ;`ymm2` = -2.0 或 0.0

vmulpd `ymm3`,`ymm2`,`ymm0`                   ;`ymm3` = -2.0 * `Dist2[i]` 或 0.0

vandnpd `ymm4`,`ymm1`,`ymm0`                  ;`ymm4` = 0.0 或 `Dist2[i]`

vorpd `ymm5`,`ymm3`,`ymm4`                    ;`ymm5` = 最终结果

vmovdqa `ymmword ptr`[`r9`+`rax`*8],`ymm5`      ;保存 `DistCmp2[i:i+3]`

jmp `Loop1`

; 为剩余元素计算 `DistCmp2` 值
```

```asm
Loop2:  cmp rax,r10                             ;i >= n?

jae Done                                ;如果满足则跳转

vmovsd xmm0,real8 ptr [r8+rax*8]        ;xmm0 = Dist2[i]

vcmpsd xmm1,xmm0,xmm6,CMP_GE_OQ         ;比较 Dist2[i] 与 cmp_val

vandpd xmm2,xmm1,xmm7                   ;xmm2 = -2.0 或 0.0

vmulsd xmm3,xmm2,xmm0                   ;xmm3 = -2.0 * Dist2[i] 或 0.0

vandnpd xmm4,xmm1,xmm0                  ;xmm4  = 0.0 或 Dist2[i]

vorpd xmm5,xmm3,xmm4                    ;xmm5 = 最终结果

vmovsd real8 ptr[r9+rax*8],xmm5         ;保存 DistCmp2[i]

inc rax                                 ;i += 1

jmp Loop2

Done:   vzeroupper

RestoreXmmRegs_M xmm6,xmm7

DeleteFrame_M

ret

`CompareDistancesF64_Aavx` endp

end

列表 Ch14-4.

示例 Ch14_04

清单 14-4 首先声明了一个名为 `PA` 的结构体，该结构体包含指向 SIMD 距离计算函数所用数组的指针。请注意，文件 `Ch14_04.h` 中的函数声明对参数 `pa` 使用了 C++ 引用。从汇编语言函数的角度来看，C++ 引用和指针参数之间没有区别。这两种类型都对应一个地址。清单 14-4 中未显示执行测试用例初始化、结果格式化等操作的代码，因为这些代码与你在第 3 章中看到的代码几乎相同。

在文件 `Ch14_04_fasm.asm` 的顶部附近，是结构体 `PA` 的汇编语言声明。该声明包含与相应 C++ 结构体 `PA` 相同的成员。请注意，结构体名称 `PA` 同时用于 `struct` 和 `ends` 汇编器指令。每个 `qword` 指令后面的 `?` 符号通知汇编器执行*未初始化*的存储分配。虽然本示例中未使用，但你也可以在 `.const` 或 `.data` 段中定义汇编语言结构体的实例。在这些情况下，可以使用初始化常量来代替 `?` 运算符。

使用汇编语言结构体类似于使用 C++ 结构体，你很快就会看到。然而，有几点需要进一步解释。首先，无法在公共头文件中定义一个可以同时包含在 C++ 和汇编语言代码中的单一结构体。如果你想在 C++ 和汇编语言代码中使用相同的数据结构，必须像本示例所示那样声明两次该结构体，并且这两个声明必须在语义上等价。其次，本示例对 C++ 和汇编语言结构体定义都使用了名称 `PA`，但只要两个结构体声明在语义上等价，使用不同的名称也是可以接受的。最后也是最重要的一点涉及结构体成员的填充。大多数 C++ 编译器的默认操作是将每个结构体成员对齐到其自然边界。然而，大多数汇编器*不会*自动将结构体成员对齐到其自然边界。这意味着汇编语言结构体声明有时必须包含额外的填充字节，以确保与对应的 C++ 结构体等价。在文件 `Ch14_04_fasm.asm` 中，结构体 `PA` 不需要任何填充字节，因为每个成员的大小都是八个字节，这与 C++ `PA` 结构体中相应成员的大小相匹配。

源代码示例 Ch14_04 模仿了之前的 Ch03_07 示例，因为它包含两个汇编语言函数。第一个函数 `CalcDistancesF64_Aavx()` 使用打包的双精度浮点运算来计算二维欧几里得距离。第二个函数 `CompareDistancesF64_Aavx()` 执行打包的比较操作，并演示如何使用 AVX 指令实现 SIMD 三元运算符。

在其序言之后，`CalcDistancesF64_Aavx()` 调用 C++ 函数 `CheckArgs()` 来验证 `PA` 结构体中的指针是否对齐正确。请注意，`CalcDistancesF64_Aavx()` 在调用 `CheckArgs()` 之前使用了一条 `mov r12,rcx` 指令，该指令将参数值 `pa` 保存在一个非易失性寄存器中（回想一下，函数 `CheckArgs()` 可以修改 `RCX`，但必须保留 `R12`）。还要注意，在 `call CheckArgs` 指令之前紧跟着一条 `sub rsp,32` 指令。执行这条指令会根据 Visual C++ 调用约定为 `CheckArgs()` 分配主场区域。

在调用 `CheckArgs()` 之后，函数 `CalcDistancesF64_Aavx()` 使用一系列 `mov` 指令将所需的数组指针加载到寄存器 `R8`–`R12` 中。还使用了一条 `mov` 指令将 `pa.NumPoints` 加载到寄存器 `RDX` 中。请注意，每条 `mov` 指令都使用了一个符号位移标识符，该标识符同时包含了结构体名称和成员名称。这说明了引用汇编语言结构体中成员时必须使用的语法。

`CalcDistancesF64_Aavx()` 中的第一个 for 循环（`Loop1`）使用打包的双精度 AVX 指令来计算二维距离。请注意，`CalcDistancesF64_Aavx()` 使用了与源代码示例 Ch14_03 中相同的逻辑，如果剩余点数少于 `NSE`，则终止 `Loop1`。如果 `pa.NumPoints` 不是 `NSE` 的整数倍，第二个 for 循环 `Loop2` 使用标量 AVX 双精度算术来计算最后的几个距离。请注意，两个 for 循环都将计算出的距离保存到数组 `pa.Dist2` 中。

函数 `CompareDistancesF64_Aavx()` 将 `pa.Dist2[i]` 中的每个距离值与 `cmp_val` 进行比较。如果 `pa.Dist2[i] >= cmp_val` 为真，则将 `pa.Dist2[i]` 乘以 `-2.0`，这是一个用于演示目的的任意常量。`CompareDistancesF64_Aavx()` 中的初始化代码块以两条 `vbroadcastsd` 指令开始，这两条指令分别用 `cmp_val` 和 `-2.0` 的打包版本初始化 `YMM6` 和 `YMM7`。接下来的两条 `mov` 指令将数组指针 `pa.Dist2` 和 `pa.Dist2Cmp` 加载到寄存器 `R8` 和 `R9` 中。最后两条 `mov` 指令将 `pa.NumPoints` 加载到 `R10` 中，并将 `-NSE` 加载到 `RAX` 中。

图 14-2 说明了在 `Loop1` 中执行执行 SIMD 三元运算的 AVX 指令。第一条指令 `vmovdqa ymm0,ymmword ptr [r8+rax*8]` 将元素 `pa.Dist2[i:i+3]` 加载到寄存器 `YMM0` 中。随后的 `vcmppd ymm1,ymm0,ymm6,CMP_GE_OQ` 指令将 `YMM0` 中的每个元素与 `cmp_val` 进行比较，如果 `pa.Dist2[i] >= cmp_val` 为真，则将 `YMM1` 中的相应元素设置为 `0xFFFFFFFFFFFFFFFF`；否则，将该元素设置为 `0x0000000000000000`。`vandpd ymm2,ymm1,ymm7` 指令将 `-2.0` 或 `0.0` 加载到 `YMM2` 的每个元素中，随后的 `vmulpd ymm3,ymm2,ymm0` 指令将 `-2.0 * pa.Dist2[i]` 或 `0.0` 加载到 `YMM3` 的每个元素中。执行 `vandnpd ymm4,ymm1,ymm0`（打包双精度浮点值的按位逻辑与非）指令将 `0.0` 或 `pa.Dist2[i]` 加载到 `YMM4` 的每个元素中（`vandnpd` 指令计算 `~ymm1 & ymm0`）。随后是一条 `vorpd ymm5,ymm3,ymm4` 指令，该指令完成了 SIMD 三元运算符。

![](img/519226_1_En_14_Fig2_HTML.png)

图 14-2：由 `CompareDistancesF64_Aavx()` 执行的 SIMD 三元计算

如果 `pa.NumPoints` 不是 `NSE` 的整数倍，`CompareDistancesF64_Aavx()` 中的第二个 for 循环会处理任何剩余元素。请注意，`Loop2` 使用 AVX 标量指令 `vcmpsd xmm1,xmm0,xmm6,CMP_GE_OQ` 来执行比较。如果 `XMM0[63:0]` 中的双精度值大于或等于 `XMM6[63:0]` 中的值，该指令将 `XMM1[63:0]` 的位全部设置为 1；否则，`XMM1[63:0]` 被设置为全零。`vcmps[d|s]` 指令有时被用作你在第 12 章中学到的标量浮点比较指令 `vcomis[d|s]` 的替代方案，因为使用前者便于后续的布尔运算，如本示例所示。请注意，与 `vcomis[d|s]` 不同，执行 `vcmps[d|s]` 指令*不会*更新 `RFLAGS` 中的任何状态标志。

在 `vcmpsd` 指令之后，`Loop2` 还使用了 `vandpd`、`vmulsd`、`vandnpd` 和 `vorpd` 指令来执行所需的标量浮点三元运算。此处使用打包浮点布尔指令的原因是 AVX 不包含这些指令的标量版本。在当前示例中，每个 `XMM` 寄存器操作数中的高阶双精度元素被直接忽略。以下是源代码示例 Ch14_04 的结果：

```
X1       Y1       X2       Y2 |    Dist1    Dist2 | DistCmp1  DistCmp2

41.470   60.045    1.419   60.938 |   40.060   40.060 |   40.060    40.060

61.710   10.032   28.150   62.320 |   62.132   62.132 | -124.264  -124.264

45.548   39.888   45.621   31.345 |    8.544    8.544 |    8.544     8.544

35.329   35.887   17.867   52.203 |   23.898   23.898 |   23.898    23.898

47.821   69.499   19.309   69.724 |   28.513   28.513 |   28.513    28.513
```

## 浮点矩阵

本章的最后一个示例名为 `Ch14_05`，解释了如何使用 `AVX` 指令计算包含双精度浮点元素的矩阵的列均值。此示例是示例 `Ch03_09` 的重做版本，它使用汇编语言而非 C++ SIMD 内联函数来计算列均值。清单 14-5 展示了示例 `Ch14_05` 的汇编语言源代码。

```assembly
;-------------------------------------------------
;               Ch14_05_fasm.asm
;-------------------------------------------------
;--------------------------------------------------------------------------
; extern "C" void CalcColumnMeansF64_Aavx(double* col_means, const double* x,
;   size_t nrows, size_t ncols);
;--------------------------------------------------------------------------
NSE     equ 4                               ;num_simd_elements
NSE2    equ 2                               ;num_simd_elements2

.code
CalcColumnMeansF64_Aavx proc frame
; Function prologue
push rbx
.pushreg rbx
push rdi
.pushreg rdi
.endprolog

; Validate nrows and ncols
test r8,r8
jz Done                             ;jump if nrows == 0
test r9,r9
jz Done                             ;jump if ncols == 0

; Initialize all elements in col_means to 0.0
mov r10,rcx                         ;save col_means for later
mov rdi,rcx                         ;rdi = col_means
mov rcx,r9                          ;number of elements in ncol_means
xor eax,eax                         ;rax = fill value
rep stosq                           ;fill col_means with 0

;   Register use in code below
;
;   rbx = &x[i][j]            r8  = nrows       rax = scratch register
;   rcx = &x[0][0]            r9  = ncols
;   rdx = &col_means[j]       r10 = i
;   rdi = &col_means[0]       r11 = j

; Initialize
mov rcx,rdx                         ;rcx = &x[0][0]
mov rdi,r10                         ;rdi = &col_means[0]
xor r10d,r10d                       ;i = 0

; Repeat Loop1 while i = nrows
xor r11d,r11d                       ;j = 0
; Repeat Loop2 while j  ncols

; Update sums (4 columns)
vmovupd ymm0,ymmword ptr [rdx]      ;ymm0 = col_means[j:j+3]
vaddpd ymm1,ymm0,ymmword ptr [rbx]  ;col_means[j:j+3] += x[i][j:j+3]
vmovupd ymmword ptr [rdx],ymm1      ;save result
add r11,NSE                         ;j += NSE
jmp Loop2

@@:     mov rax,r11                         ;rax = j
add rax,NSE2                        ;rax = j + NSE2
cmp rax,r9
ja @F                               ;jump if j + NSE2 > ncols

; Update sums (2 columns)
vmovupd xmm0,xmmword ptr [rdx]      ;xmm0 = col_means[j:j+1]
vaddpd xmm1,xmm0,xmmword ptr [rbx]  ;col_means[j:j+1] += x[i][j:j+1]
vmovupd xmmword ptr [rdx],xmm1      ;save result
add r11,NSE2                        ;j += NSE2
jmp Loop2

; Update sums (1 column)
@@:     vmovsd xmm0,real8 ptr [rdx]         ;xmm0 = col_means[j]
vaddsd xmm1,xmm0,real8 ptr [rbx]    ;col_means[j] += x[i][j]
vmovsd real8 ptr [rdx],xmm1         ;save result
```

# 清单 14-5

## 示例 Ch14_05

```
inc r11                             ;j += 1

jmp Loop2

; Calculate column means

CalcCM: xor eax,eax                         ;j = 0;

vcvtsi2sd xmm2,xmm2,r8              ;xmm2 = nrows (DPFP)

Loop3:  vmovsd xmm0,real8 ptr [rdi+rax*8]   ;col_means[j]

vdivsd xmm1,xmm0,xmm2               ;mean = col_means[j] / nrows

vmovsd real8 ptr [rdi+rax*8],xmm1   ;save result

inc rax                             ;j += 1

cmp rax,r9

jb Loop3                            ;jump if j < ncols

Done:   vzeroupper

pop rdi

pop rbx

ret

CalcColumnMeansF64_Aavx endp

end
```

在其序言之后，函数`CalcColumnMeansF64_Aavx()`测试参数值`nrows`和`ncols`，以确保这两个值都不等于零。下一个代码块使用x86-64字符串指令`stosq`将数组`col_means`中的每个元素初始化为`0.0`。请注意，在执行`stosq`指令之前，寄存器`RDI`、`RCX`和`RAX`分别被加载了`col_means`、`ncols`和零（也对应于`0.0`）。为了计算列均值，`CalcColumnMeansF64_Aavx()`必须对每列的元素求和，然后将每列的和除以行数。求和计算在嵌套的for循环`Loop1`和`Loop2`中执行。外层for循环`Loop1`简单地遍历矩阵的每一行。请注意，在`Loop2`开始之前，`CalcColumnMeansF64_Aavx()`使用`xor r11d,r11d`指令将`j`初始化为0。

for循环`Loop2`中的求和代码被划分为三个代码块。如果有四列或更多列可用，`CalcColumnMeansF64_Aavx()`使用指令三元组`vmovupd ymm0,ymmword ptr [rdx]`、`vaddpd` `ymm1,ymm0,ymmword ptr [rbx]`和`vmovupd ymmword ptr [rdx],ymm1`来计算`col_means[j:j+3] += x[i][j:j+3]`。此处使用`vmovupd`（移动非对齐打包双精度浮点值）指令，因为对于大多数矩阵，元素`x[i][j:j+3]`不会在32字节边界上正确对齐。如果有两列或更多列可用，则使用带有`XMM`寄存器操作数的相同指令三元组来计算`col_means[j:j+1] += x[i][j:j+1]`。最后一个代码块使用标量双精度算术来计算`col_means[j] += x[i][j]`。

在计算列总和之后，`CalcColumnMeansF64_Aavx()`使用一个简单的for循环（`Loop3`），该循环利用浮点标量算术来计算列均值。也可以使用打包算术来计算最终的列均值，但这是一次性计算，因此使用了更简单的标量算术。请注意使用了`vcvtsi2sd xmm2,xmm2,r8`指令，该指令将`nrows`从64位整数转换为双精度浮点值。以下是源代码示例`Ch14_05`的结果：

```
Results for CalcColumnMeansF64

54.8 26.4  13.3  48.4  74.0  63.2  61.3 56.5  66.9  64.4  15.1  37.4  56.1  70.0  41.5

19.9  3.9  11.5  32.3  58.2  41.0  55.0 45.9  34.4  20.4  56.1   9.7  56.3  75.9  50.2

26.7  7.1  44.2  37.9  61.3  16.3  38.2 62.0  47.7  61.7  72.9  70.0   8.9  55.7  44.4

30.3  5.3  64.4   7.8  33.8  51.6  20.4 30.3  61.3  14.1  50.0  37.8  14.4  43.0  63.0

20.8 51.8   7.2  12.1  38.8  38.4  27.7 46.5  66.0  61.9  11.2  11.4  41.1  59.7  77.5

54.6 62.5  59.7  61.8  18.3  34.0  60.6 68.8  78.4  33.1  74.9  50.0   7.8  29.4  35.2

11.9 41.3   7.7  19.9  31.5  37.8  35.8 19.4  32.6  56.4  27.3   5.3  27.5  10.5  53.1

32.5 23.3  14.7  19.1  69.2   8.2  65.0 42.6  27.8  30.8  36.1  29.9  37.5  78.0  10.8

75.7 43.1  16.5  77.1  17.6  72.3  35.1 17.6  27.9  46.7  72.3  68.0  72.3  44.4  38.3

68.8 46.8  32.0  36.8  43.7  66.8  45.7 77.1  15.9  33.5  59.2  76.0  15.4  32.4  56.1

64.0 56.1  39.8  74.0  31.6  43.6   4.1 29.1  42.8  27.7  41.7   6.2  43.5  29.0  61.5

31.0 33.6  62.9  58.9  30.4  66.2  63.6 27.1  64.7  11.6   3.5  77.1  75.3  25.5  53.2

22.9 48.4  35.7   6.8   7.3  33.5  40.8 20.5  61.5   3.4  76.4   9.3  69.9  62.4  78.8

71.5 13.6  55.1  15.7  79.7  63.9  40.0 66.5  39.0  75.3  63.1  51.8  10.1  25.5   4.1

68.3 34.4  44.7  69.5  39.4  13.9   6.0 78.6  52.4  20.3  62.1  22.4  44.9  48.1  14.2

75.6 77.4  24.9  16.7  12.5  61.4  59.2 65.7  34.4  21.9  77.8  45.6  13.3  57.7  56.8

66.1 48.6  57.7  77.4  11.9  53.2  50.6 24.4  58.1  58.9  29.7  19.1  57.0   9.5  42.4

61.7 68.2  21.5  52.3  43.1  25.3  37.3 77.9  67.1  11.6  30.9  21.8  74.5  34.9  76.0

55.0 42.5   8.8   3.6  72.3  48.6  26.8 62.8  24.7  42.6  22.9  19.7   7.0  45.5  11.6

23.1 37.2  21.6  77.1  16.4  59.3  60.4 46.7  43.5  61.2  10.6  68.9  23.7  41.6  24.2

22.3 20.9  36.8  17.4  30.8  24.8   4.3 21.2  55.6  20.2  40.1  51.5  78.4  13.1  26.0

45.6 37.7  32.4  39.2  39.1  44.0  39.9 47.0  47.8  37.0  44.5  37.6  39.8  42.5  43.8

45.6 37.7  32.4  39.2  39.1  44.0  39.9 47.0  47.8  37.0  44.5  37.6  39.8  42.5  43.8
```

## 总结

表 `14-1` 总结了本章介绍的 x86 汇编语言指令。该表还包含了密切相关的指令。在进入下一章之前，请确保你理解了表 `14-1` 中每条指令所执行的操作。

表 `14-1`

第 `14` 章的 x86 汇编语言指令总结

| 指令助记符 | 描述 |
| --- | --- |
| `vaddp[d&#124;s]` | 打包浮点加法 |
| `vandnp[d&#124;s]` | 打包浮点位逻辑与非 |
| `vandp[d&#124;s]` | 打包浮点位逻辑与 |
| `vbroadcasts[d&#124;s]` | 广播浮点数据 |
| `vcmpp[d&#124;s]` | 打包浮点比较 |
| `vdivp[d&#124;s]` | 打包浮点除法 |
| `vextractf128` | 提取打包浮点值 |
| `vhaddp[d&#124;s]` | 打包浮点水平加法 |
| `vmaxp[d&#124;s]` | 打包浮点最大值 |
| `vminp[d&#124;s]` | 打包浮点最小值 |
| `vmovap[d&#124;s]` | 移动打包浮点值（对齐） |
| `vmovup[d&#124;s]` | 移动打包浮点值（未对齐） |
| `vmulp[d&#124;s]` | 打包浮点乘法 |
| `vorp[d&#124;s]` | 打包浮点位逻辑或 |
| `vsqrtp[d&#124;s]` | 打包浮点平方根 |
| `vsubp[d&#124;s]` | 打包浮点减法 |
| `vxorp[d&#124;s]` | 打包浮点位逻辑异或 |
| `vzeroall` | 将寄存器 `XMM0–XMM15`、`YMM0–YMM15`、`ZMM0–ZMM15` 的所有位清零 |
| `vzeroupper` | 将寄存器 `YMM0–YMM15`（`ZMM0–ZMM15`）的高 `128`（`384`）位清零 |

# 15. AVX2 汇编语言编程：第 1 部分

在第 `13` 章中，你学习了如何编写使用 `128` 位宽操作数执行打包整数运算的 `x86-64` 汇编语言函数。在本章中，你将学习如何使用 `AVX2` 指令和 `256` 位宽操作数执行类似的操作。第一部分介绍基本的整数算术运算。第二部分重点介绍熟悉的图像处理技术。

使用 `AVX2` 指令和 `256` 位宽整数操作数与使用 `AVX` 指令和 `128` 位宽整数操作数并没有太大区别。主要原因是这两种操作数类型使用相同的汇编语言助记符。`AVX2` 包含一些仅在支持 `AVX` 的处理器上不可用的新打包整数指令。然而，在支持 `AVX2` 的处理器上，大多数打包整数指令既可以与 `XMM` 寄存器操作数一起使用，也可以与 `YMM` 寄存器操作数一起使用，你很快就会看到这一点。

## 整数算术运算

在本节中，你将学习如何使用 `AVX2` 指令和 `256` 位宽整数操作数执行基本的整数算术运算。第一个源代码示例重点介绍使用打包操作数的基本运算。接下来是一个演示打包整数大小提升的示例。本节中检查的源代码示例旨在为你提供必要的基础，以便理解本章及后续章节中后面介绍的更复杂的 `x86-64` 汇编语言源代码。

### 基本操作

清单 `15-1` 展示了示例 `Ch15_01` 的汇编语言源代码。该示例是示例 `Ch04_01` 的汇编语言对应版本，演示了如何使用 `AVX2` 指令和 `256` 位宽打包整数操作数执行基本算术运算。

```
;-------------------------------------------------
;               Ch15_01_fasm.asm
;-------------------------------------------------
;--------------------------------------------------------------------------
; extern "C" void MathI16_Aavx2(YmmVal c[6], const YmmVal* a, const YmmVal* b);
;--------------------------------------------------------------------------
.code
MathI16_Aavx2 proc
vmovdqa ymm0,ymmword ptr [rdx]      ;ymm0 = a
vmovdqa ymm1,ymmword ptr [r8]       ;ymm1 = b
vpaddw ymm2,ymm0,ymm1               ;packed addition - wraparound
vmovdqa ymmword ptr [rcx],ymm2
vpaddsw ymm2,ymm0,ymm1              ;packed addition - saturated
vmovdqa ymmword ptr [rcx+32],ymm2
vpsubw ymm2,ymm0,ymm1               ;packed subtraction - wraparound
vmovdqa ymmword ptr [rcx+64],ymm2
vpsubsw ymm2,ymm0,ymm1              ;packed subtraction - saturated
vmovdqa ymmword ptr [rcx+96],ymm2
vpminsw ymm2,ymm0,ymm1              ;packed minimum
vmovdqa ymmword ptr [rcx+128],ymm2
vpmaxsw ymm2,ymm0,ymm1              ;packed maximum
vmovdqa ymmword ptr [rcx+160],ymm2
vzeroupper
ret
MathI16_Aavx2 endp
;--------------------------------------------------------------------------
; extern "C" void MathI32_Aavx2(YmmVal c[6], const YmmVal* a, const YmmVal* b);
;--------------------------------------------------------------------------
MathI32_Aavx2 proc
vmovdqa ymm0,ymmword ptr [rdx]      ;ymm0 = a
vmovdqa ymm1,ymmword ptr [r8]       ;ymm1 = b
vpaddd ymm2,ymm0,ymm1               ;packed addition
vmovdqa ymmword ptr [rcx],ymm2
vpsubd ymm2,ymm0,ymm1               ;packed subtraction
vmovdqa ymmword ptr [rcx+32],ymm2
vpmulld ymm2,ymm0,ymm1              ;packed multiplication (low result)
vmovdqa ymmword ptr [rcx+64],ymm2
vpsllvd ymm2,ymm0,ymm1              ;packed shift left logical
vmovdqa ymmword ptr [rcx+96],ymm2
vpsravd ymm2,ymm0,ymm1              ;packed shift right arithmetic
vmovdqa ymmword ptr [rcx+128],ymm2
vpabsd ymm2,ymm0                    ;packed absolute value
vmovdqa ymmword ptr [rcx+160],ymm2
vzeroupper
ret
MathI32_Aavx2 endp
end
```

清单 `15-1`

示例 `Ch15_01`

# 清单 15-1

## 函数 `MathI16_Aavx2()`

清单 15-1 中的第一个函数 `MathI16_Aavx2()` 以 `vmovdqa ymm0,ymmword ptr [rdx]` 指令开始执行，该指令将参数值 `a` 加载到寄存器 `YMM0` 中。下一条指令 `vmovdqa ymm1,ymmword ptr [r8]` 将参数值 `b` 加载到寄存器 `YMM1` 中。请注意，寄存器 `RDX` 和 `R8` 都指向类型为 `YmmVal` 的缓冲区，这意味着它们按 32 字节边界对齐。随后的指令对 `vpaddw ymm2,ymm0,ymm1` 和 `vmovdqa ymmword ptr [rcx],ymm2` 使用 16 位整数元素执行打包整数加法，并将计算出的和保存到 `c[0]`。接下来是指令对 `vpaddsw ymm2,ymm0,ymm1` 和 `vmovdqa ymmword ptr [rcx+32],ymm2`，它使用 16 位有符号整数元素执行打包饱和加法。得到的和保存到 `c[1]`。`MathI16_Aavx2()` 中剩余的代码块演示了如何使用 256 位宽 SIMD 操作数和 16 位整数元素来使用 `vpsubw`、`vpsubsw`、`vpminsw` 和 `vpmaxsw` 指令。请注意，用于将结果保存到数组 `c` 的 `vmovdqa` 指令中使用的偏移量是 32 的整数倍，因为 `YmmVal` 的大小是 32 字节。

## 函数 `MathI32_Aavx2()`

清单 15-1 中的第二个函数 `MathI32_Aavx2()` 重点介绍了使用 256 位宽操作数和 32 位整数元素的常见打包操作。在此函数中，`vpsllvd ymm2,ymm0,ymm1`（可变位左移逻辑）指令使用 `YMM1` 中对应元素的位数对 `YMM0` 的每个 32 位元素进行左移。`vpsravd ymm2,ymm0,ymm1`（可变位右移算术）指令使用 `YMM0` 中的 32 位整数元素和 `YMM1` 中对应的元素位数执行算术右移。`vpabsd ymm2,ymm0`（打包绝对值）指令计算 `YMM0` 中 32 位有符号整数元素的绝对值。请注意，`MathI16_Aavx2()` 和 `MathI32_Aavx2()` 都在各自的 `ret` 指令之前包含了一条 `vzeroupper` 指令。回顾第 14 章的讨论，当处理器从执行 x86-AVX 指令转换到 x86-SSE 指令时，应使用 `vzeroupper` 指令来避免可能出现的性能损失。以下是源代码示例 `Ch15_01` 的结果：

```
Results for MathI16_Aavx2

i        a        b      add     adds      sub     subs      min      max

0       10     1000     1010     1010     -990     -990       10     1000

1       20     2000     2020     2020    -1980    -1980       20     2000

2     3000       30     3030     3030     2970     2970       30     3000

3     4000       40     4040     4040     3960     3960       40     4000

4    30000     3000   -32536    32767    27000    27000     3000    30000

5     6000    32000   -27536    32767   -26000   -26000     6000    32000

6     2000   -31000   -29000   -29000   -32536    32767   -31000     2000

7     4000   -30000   -26000   -26000   -31536    32767   -30000     4000

8     4000    -2500     1500     1500     6500     6500    -2500     4000

9     3600    -1200     2400     2400     4800     4800    -1200     3600

10     6000     9000    15000    15000    -3000    -3000     6000     9000

11   -20000   -20000    25536   -32768        0        0   -20000   -20000

12   -25000   -27000    13536   -32768     2000     2000   -27000   -25000

13     8000    28700   -28836    32767   -20700   -20700     8000    28700

14        3   -32766   -32763   -32763   -32767    32767   -32766        3

15   -15000    24000     9000     9000    26536   -32768   -15000    24000

Results for MathI32_Aavx2

i      a      b      add      sub     mull      sll      sra      abs

0     64      4       68       60      256     1024        4       64

1   1024      5     1029     1019     5120    32768       32     1024

2  -2048      2    -2046    -2050    -4096    -8192     -512     2048

3   8192      5     8197     8187    40960   262144      256     8192

4   -256      8     -248     -264    -2048   -65536       -1      256

5   4096      7     4103     4089    28672   524288       32     4096

6     16      3       19       13       48      128        2       16

7    512      6      518      506     3072    32768        8      512
```

# 清单 15-2

下一个源代码示例 `Ch15_02` 解释了如何使用 AVX2 指令对打包整数进行尺寸提升。此示例是源代码示例 `Ch04_03` 的汇编语言对应版本。清单 15-2 展示了示例 `Ch15_02` 的汇编语言源代码。

```asm
;-------------------------------------------------
;               Ch15_02_fasm.asm
;-------------------------------------------------
;--------------------------------------------------------------------------
; extern "C" void ZeroExtU8_U16_Aavx2(YmmVal c[2], YmmVal* a);
;--------------------------------------------------------------------------
.code
ZeroExtU8_U16_Aavx2 proc
vmovdqa ymm0,ymmword ptr [rdx]      ;ymm0 = a (32 byte values)
vextracti128 xmm1,ymm0,1            ;xmm1 = high-order byte values
vpmovzxbw ymm2,xmm0                 ;zero extend a[0:15] to word
vpmovzxbw ymm3,xmm1                 ;zero extend a[16:31] to words
vmovdqa ymmword ptr [rcx],ymm2      ;save words c[0:15]
vmovdqa ymmword ptr [rcx+32],ymm3   ;save words c[16:31]
vzeroupper
ret
ZeroExtU8_U16_Aavx2 endp
```

# 示例 Ch15_02

```asm
;--------------------------------------------------------------------------
; extern "C" void ZeroExtU8_U32_Aavx2(YmmVal c[4], YmmVal* a);
;--------------------------------------------------------------------------

ZeroExtU8_U32_Aavx2 proc

vmovdqa ymm0,ymmword ptr [rdx]      ;ymm0 = a (32 bytes values)

vextracti128 xmm1,ymm0,1            ;xmm1 = high-order byte values

vpmovzxbd ymm2,xmm0                 ;zero extend a[0:7] to dword

vpsrldq xmm0,xmm0,8                 ;xmm0[63:0] = a[8:15]

vpmovzxbd ymm3,xmm0                 ;zero extend a[8:15] to dword

vpmovzxbd ymm4,xmm1                 ;zero extend a[16:23] to dword

vpsrldq xmm1,xmm1,8                 ;xmm1[63:0] = a[24:31]

vpmovzxbd ymm5,xmm1                 ;zero extend a[24:31] to dword

vmovdqa ymmword ptr [rcx],ymm2      ;save dwords c[0:7]

vmovdqa ymmword ptr [rcx+32],ymm3   ;save dwords c[8:15]

vmovdqa ymmword ptr [rcx+64],ymm4   ;save dwords c[16:23]

vmovdqa ymmword ptr [rcx+96],ymm5   ;save dwords c[24:31]

vzeroupper

ret

ZeroExtU8_U32_Aavx2 endp

;--------------------------------------------------------------------------
; extern "C" void SignExtI16_I32_Aavx2(YmmVal c[2], YmmVal* a);
;--------------------------------------------------------------------------

SignExtI16_I32_Aavx2 proc

vmovdqa ymm0,ymmword ptr [rdx]      ;ymm0 = a (16 word values)

vextracti128 xmm1,ymm0,1            ;xmm1 = high-order word values

vpmovsxwd ymm2,xmm0                 ;sign extend a[0:7] to dword

vpmovsxwd ymm3,xmm1                 ;sign extend a[8:15] to dwords

vmovdqa ymmword ptr [rcx],ymm2      ;save dwords c[0:7]

vmovdqa ymmword ptr [rcx+32],ymm3   ;save dwords c[8:15]

vzeroupper

ret

SignExtI16_I32_Aavx2 endp

;--------------------------------------------------------------------------
; extern "C" void SignExtI16_I64_Aavx2(YmmVal c[4], YmmVal* a);
;--------------------------------------------------------------------------

SignExtI16_I64_Aavx2 proc

vmovdqa ymm0,ymmword ptr [rdx]      ;ymm0 = a (16 word values)

vextracti128 xmm1,ymm0,1            ;xmm1 = high-order word values

vpmovsxwq ymm2,xmm0                 ;sign extend a[0:3] to qword

vpsrldq xmm0,xmm0,8                 ;xmm0[63:0] = a[4:7]

vpmovsxwq ymm3,xmm0                 ;sign extend a[4:7] to qword

vpmovsxwq ymm4,xmm1                 ;sign extend a[8:11] to qword

vpsrldq xmm1,xmm1,8                 ;xmm1[63:0] = a[12:15]

vpmovsxwq ymm5,xmm1                 ;sign extend a[12:15] to qword

vmovdqa ymmword ptr [rcx],ymm2      ;save qwords c[0:3]

vmovdqa ymmword ptr [rcx+32],ymm3   ;save qwords c[4:7]

vmovdqa ymmword ptr [rcx+64],ymm4   ;save qwords c[8:11]

vmovdqa ymmword ptr [rcx+96],ymm5   ;save qwords c[12:16]

vzeroupper

ret

SignExtI16_I64_Aavx2 endp

end
```

文件 `Ch15_02_fasm.asm` 中的第一个函数 `ZeroExtU8_U16_Aavx2()` 将 8 位整数元素零扩展为 16 位。该函数以 `vmovdqa ymm0,ymmword ptr [rdx]` 指令开始，将参数值 `a` 加载到寄存器 `YMM0` 中。下一条指令 `vextracti128 xmm1,ymm0,1`（提取打包整数值）将寄存器 `YMM0` 的高 128 位复制到寄存器 `XMM0` 中。请注意，`vextracti128` 指令的立即数操作数指定要复制哪个 128 位通道（0 = 低位，1 = 高位）。随后的指令对 `vpmovzxbw ymm2,xmm0`（带零扩展的打包移动）和 `vpmovzxbw ymm3,xmm1` 将寄存器 `XMM0` 和 `XMM1`（`a[0:15]` 和 `a[16:31]`）的 8 位元素零扩展，并将生成的 16 位值分别保存在寄存器 `YMM2` 和 `YMM3` 中。

函数 `ZeroExtU8_U32_Aavx2()` 演示了将 8 位整数元素零扩展为 32 位。该函数使用 `vpmovzxbd` 和 `vpsrldq` 指令序列来执行其操作，如图 15-1 所示。请注意，每条 `vpmovzxbd` 指令都会零扩展指定 `XMM` 寄存器操作数的低八位元素。

![](img/519226_1_En_15_Fig1_HTML.png)

图 15-1

使用 `vpmovzxbd` 和 `vpsrldq` 将 8 位整数元素零扩展为 32 位整数元素

清单 15-2 中的最后两个函数 `SignExtI16_I32_Aavx2()` 和 `SignExtI16_I64_Aavx2()` 演示了如何将 16 位整数元素分别符号扩展为 32 位和 64 位元素。请注意，这些函数使用指令 `vpmovsxwd`（带符号扩展的打包移动）和 `vpmovsxwq` 来执行有符号字到双字以及字到四字的扩展。以下是源代码示例 Ch15_02 的结果：

```text
Results for ZeroExtU8_U16_Aavx2

a (0:15):      0   8  16  24  32  40  48  56   |  64  72  80  88  96 104 112 120

a (16:31):   128 136 144 152 160 168 176 184   | 192 200 208 216 224 232 240 248

c (0:7):          0      8     16     24   |     32    40     48      56

c (8:15):        64     72     80     88   |     96    104    112     120
```

## 图像处理

本节提供的源代码示例演示了使用 AVX2 指令和 256 位宽 SIMD 操作数进行的一些常见图像处理技术。第一个示例解释了如何裁剪灰度图像的像素值。第二个示例演示了将 RGB 图像转换为灰度图像。接下来是一个源代码示例，执行无符号 8 位整数到单精度浮点像素的转换。

如第 2 章所述，SIMD 技术适用于多种类型的图像处理算法。虽然本节的重点是图像处理算法，但您应牢记，同样的技术也可用于执行任何使用大型整数数据数组或矩阵的算法中的类似操作。

### 像素裁剪

在第 4 章中，您学习了如何使用 C++ SIMD 内联函数来裁剪灰度图像的像素（参见示例 `Ch04_04`）。本章的下一个示例名为 `Ch15_03`，演示了如何使用 AVX2 指令执行像素裁剪。清单 15-3 显示了示例 `Ch15_03` 的源代码。

```
//------------------------------------------------
//               Ch15_03.h
//------------------------------------------------

#pragma once
#include <cstdint>
#include <cstddef>

// The members of ClipData must match the corresponding structure
// that's declared in Ch15_03_fasm.asm
struct ClipData
{
    uint8_t* m_PbSrc;               // source buffer pointer
    uint8_t* m_PbDes;               // destination buffer pointer
    size_t m_NumPixels;             // number of pixels
    size_t m_NumClippedPixels;      // number of clipped pixels
    uint8_t m_ThreshLo;             // low threshold
    uint8_t m_ThreshHi;             // high threshold
};

// Ch15_03_fcpp.cpp
extern void ClipPixels_Cpp(ClipData* clip_data);

// Ch15_03_fasm.asm
extern "C" void ClipPixels_Aavx2(ClipData* clip_data);

// Ch15_03_misc.cpp
extern bool CheckArgs(const ClipData* clip_data);

// Ch15_03_bm.cpp
extern void ClipPixels_bm(void);

// Miscellaneous constants
const size_t c_Alignment = 32;
const int c_RngMinVal = 0;
const int c_RngMaxVal = 255;
const unsigned int c_RngSeed = 157;
const uint8_t c_ThreshLo = 10;
const uint8_t c_ThreshHi = 245;
const size_t c_NumPixels = 8 * 1024 * 1024 + 31;
const size_t c_NumPixelsBM = 10000000;
```

```
;-------------------------------------------------
;               Ch15_03_fasm.asm
;-------------------------------------------------
```

```
c (16:23):      128    136    144    152   |    160    168    176     184

c (24:31):      192    200    208    216   |    224    232    240     248

Results for `ZeroExtU8_U32_Aavx2`

a (0:15):   255 247 239 231 223 215 207 199   | 191 183 175 167 159 151 143 135

a (16:31):  127 119 111 103  95  87  79  71   |  63  55  47  39  31  23  15   7

c (0:3):                255             247   |             239             231

c (4:7):                223             215   |             207             199

c (8:11):               191             183   |             175             167

c (12:15):              159             151   |             143             135

c (16:19):              127             119   |             111             103

c (20:23):               95              87   |              79              71

c (24:27):               63              55   |              47              39

c (28:31):               31              23   |              15               7

Results for `SignExtI16_I32_Aavx2`

a (0:7):  -32768  -28768  -24768  -20768   |  -16768  -12768   -8768   -4768

a (8:15):   -768    3232    7232   11232   |   15232   19232   23232   27232

c (0:3):          -32768          -28768   |          -24768          -20768

c (4:7):          -16768          -12768   |           -8768           -4768

c (8:11):           -768            3232   |            7232           11232

c (12:15):         15232           19232   |           23232           27232

Results for `SignExtI16_I64_Aavx2`

```

# 清单 15-3 示例 Ch15_03

```
;-------------------------------------------------
; The members of CD must match the corresponding structure
; that's declared in Ch15_03.h
CD               struct
PbSrc            qword ?
PbDes            qword ?
NumPixels        qword ?
NumClippedPixels qword ?
ThreshLo         byte ?
ThreshHi         byte ?
CD               ends

;--------------------------------------------------------------------------
; extern "C" void ClipPixels_Aavx2(ClipData* clip_data);
;--------------------------------------------------------------------------
NSE     equ 32                              ;num_simd_elements

.code
ClipPixels_Aavx2 proc frame
    push rsi
    .pushreg rsi
    push rdi
    .pushreg rsi
    .endprolog

    ; Initialize
    xor `r11`,`r11`                             ;`r11` = `NumClippedPixels`
    mov `r8`,qword ptr [`rcx`+`CD`.`PbSrc`]         ;`r8` = `PbSrc`
    test `r8`,1fh
    jnz `Done`                                ;jump if `PbSrc` not 32b aligned
    mov `r9`,qword ptr [`rcx`+`CD`.`PbDes`]         ;`r9` = `PbDes`
    test `r9`,1fh
    jnz `Done`                                ;jump if `PbDes` not 32b aligned
    mov `r10`,qword ptr [`rcx`+`CD`.`NumPixels`]    ;`r10` = `NumPixels`
    test `r10`,`r10`
    jz `Done`                                 ;jump if `NumPixels` is zero

    mov `rax`,-`NSE`                                    ;initialize `i`
    vpbroadcastb `ymm4`,byte ptr [`rcx`+`CD`.`ThreshLo`]    ;packed `ThreshLo`
    vpbroadcastb `ymm5`,byte ptr [`rcx`+`CD`.`ThreshHi`]    ;packed `ThreshHi`

; Main for-loop
`Loop1`:  add `rax`,`NSE`                         ;`i` += `NSE`
    mov `rdx`,`r10`                         ;`rdx` = `NumPixels`
    sub `rdx`,`rax`                         ;`rdx` = `NumPixels` - `i`
    cmp `rdx`,`NSE`                         ;`NumPixels` - `i` = `NumPixels`?
    jae `Done`                            ;jump if yes
    dec `rax`                                 ;adjust for `Loop2`
    mov `sil`,byte ptr [`rcx`+`CD`.`ThreshLo`]      ;`sil` = `ThreshLo`
    mov `dil`,byte ptr [`rcx`+`CD`.`ThreshHi`]      ;`dil` = `ThreshHi`

; Second for-loop for residual pixels (if any)
`Loop2`:  inc `rax`                             ;`i` += 1
    cmp `rax`,`r10`                         ;is `i` >= `NumPixels`
    jae `Done`                            ;jump if yes
    mov `dl`,byte ptr [`r8`+`rax`]            ;load next `PbSrc`[`i`]
    cmp `dl`,`sil`                          ;`PbSrc`[`i`] < `ThreshLo`?
    jl `TH_LT`                             ;jump if yes
    cmp `dl`,`dil`                          ;`PbSrc`[`i`] > `ThreshHi`?
    ja `TH_GT`                            ;jump if yes
    mov byte ptr [`r9`+`rax`],`dl`            ;save non-clipped pixel to `PbDes`[`i`]
    jmp `Loop2`

`TH_LT`:  inc `r11`                             ;`NumClippedPixels` += 1
    mov byte ptr [`r9`+`rax`],`sil`           ;save clipped pixel to `PbDes`[`i`]
    jmp `Loop2`

`TH_GT`:  inc `r11`                             ;`NumClippedPixels` += 1
    mov byte ptr [`r9`+`rax`],`dil`           ;save clipped pixel to `PbDes`[`i`]
    jmp `Loop2`

`Done`:   mov qword ptr [`rcx`+`CD`.`NumClippedPixels`],`r11` ;save `NumClippedPixels`
    vzeroupper
    pop `rdi`
    pop `rsi`
    ret
ClipPixels_Aavx2 endp
end
```

## 清单 15-3 首先声明了一个名为`ClipData`的 C++ 结构体。该结构体与示例 `Ch04_04` 中使用的结构体相同。清单 15-3 中展示的汇编语言文件`Ch15_03_fasm.asm`首先声明了一个名为`CD`的结构体，它是`ClipData`在汇编语言中的对应结构。在其序言之后，函数`ClipPixels_Aavx2()`执行所需的初始化操作。请注意，指针`PbSrc`（`R8`）和`PbDes`（`R9`）经过测试，以确保它们正确对齐到 32 字节边界。同时，注意使用了`vpbroadcastb`（加载整数并广播）指令来初始化`ThreshLo`（`YMM4`）和`ThreshHi`（`YMM5`）的打包版本。

`Loop1`的每次迭代开始时都会进行检查，以确保至少有 32（`NSE`）个像素可供处理。检查之后，`vmovdqa ymm0,ymmword ptr [r8+rax]`指令将像素`PbSrc[i:i+31]`加载到寄存器`YMM0`中。接下来的指令`vpmaxub ymm1,ymm0,ymm4`和`vpminub ymm2,ymm1,ymm5`，用于裁剪任何小于`ThreshLo`或大于`ThreshHi`的像素值。下一条指令`vmovdqa ymmword ptr [r9+rax],ymm2`将裁剪后的像素保存到`PbDes[i:i+31]`。

`ClipPixels_Aavx2()`中的后续代码块用于统计当前迭代中被裁剪的像素数量。该代码块以`vpcmpeqb ymm3,ymm2,ymm0`指令开始，该指令比较`YMM0`中的原始像素值与`YMM2`中的裁剪后像素值是否相等。如果`PbSrc[i] == PbDes[i]`为真（即该像素未被裁剪），`vpcmpeqb`指令会将`YMM3`中对应的每个字节元素设置为`0xFF`；否则，`YMM3`中的字节元素被设置为`0x00`。然后，下一条指令`vpmovmskb edx,ymm3`（移动字节掩码）将`YMM3`中每个字节元素的最高有效位复制到寄存器`EDX`中对应的位位置。接着执行`not edx`指令，该指令的执行结果会生成一个被裁剪像素的掩码。下一条指令`popcnt esi,edx`（返回设置为 1 的位数）统计`EDX`中设置为 1 的位数，该数值等于当前迭代中被裁剪的像素数量。随后的`add r11,rsi`指令将此值加到寄存器`R11`中的`NumClippedPixels`上。

执行`Loop1`之后，`ClipPixels_Aavx2()`使用一个简单的 for 循环来处理任何剩余的像素。请注意，`Loop2`使用 x86 字节寄存器来执行其比较操作。`mov qword ptr [rcx+CD.NumClippedPixels],r11`指令保存被裁剪像素的总数。以下是源代码示例 `Ch15_03` 的结果：
```
Results for ClipPixels_Cpp

cd0.m_NumClippedPixels: 654950

Results for ClipPixels_Aavx2

cd1.m_NumClippedPixels: 654950

Result compare checks passed

Running benchmark function ClipPixels_bm - please wait

Benchmark times save to file Ch15_03_ClipPixels_bm_OXYGEN4.csv
```

表 15-1 显示了源代码示例 `Ch15_03` 的基准测试时间测量结果。该表最右侧一列显示了来自源代码示例 `Ch04_04` 的函数`ClipPixels_Iavx2()`的基准测试时间测量结果（参见表 4-1）。如您所见，像素裁剪算法的汇编语言实现和 C++ SIMD 内联函数实现的测量结果基本相同。

表 15-1 像素裁剪算法执行时间（微秒），10,000,000 像素

| CPU | `ClipPixels_Cpp()` | `ClipPixels_Aavx2()` | `ClipPixels_Iavx2()` |
| --- | --- | --- | --- |
| Intel Core i7-8700K | 12212 | 806 | 810 |
| Intel Core i5-11600K | 9656 | 649 | 665 |

## RGB 转灰度

清单 15-4 展示了示例 `Ch15_04` 的汇编语言源代码，该示例说明了如何使用 AVX2 指令将 RGB 彩色图像转换为灰度图像。此示例使用了与源代码示例 `Ch04_05` 相同的 RGB 到灰度像素转换技术。它还使用了相同的`RGB32`数据结构（参见清单 4-5）。
```asm
;-------------------------------------------------
;               Ch15_04_fasm.asm
;-------------------------------------------------
include 
;--------------------------------------------------------------------------
; extern "C" void ConvertRgbToGs_Aavx2(uint8_t* pb_gs, const RGB32* pb_rgb,
;   size_t num_pixels, const float coef[4]);
;--------------------------------------------------------------------------
.const
r4_0p5      real4 0.5
r4_255p0    real4 255.0
i4_0xff     dword 0ffh
NSE         equ 8                           ;num_simd_elements
extern g_NumPixelsMax:qword
.code
ConvertRgbToGs_Aavx2 proc frame
CreateFrame_M CD_,0,64
SaveXmmRegs_M xmm12,xmm13,xmm14,xmm15
EndProlog_M

; Validate argument values
test rcx,1fh
jnz Done                            ;如果 pb_gs 未 32 字节对齐则跳转
test rdx,1fh
jnz Done                            ;如果 pb_rgb 未 32 字节对齐则跳转
cmp r8,[g_NumPixelsMax]
ja Done                             ;如果 num_pixels > g_NumPixelsMax 则跳转
test r8,07h
jnz Done                            ;如果 num_pixels 不是 8 的倍数则跳转
vxorps xmm0,xmm0,xmm0               ;xmm0 = 0.0
vmovss xmm13,real4 ptr [r9]         ;xmm13 = coef[0]
vcomiss xmm13,xmm0
jb Done                             ;如果 coef[0] < 0.0 则跳转
vmovdqa ymm0,ymmword ptr [rdx+rax*4]  ;加载下一块 8 个 RGB32 像素
vpand ymm1,ymm0,ymm12               ;ymm1 = r 值 (双字)
vpsrld ymm0,ymm0,8
vpand ymm2,ymm0,ymm12               ;ymm2 = g 值 (双字)
vpsrld ymm0,ymm0,8
vpand ymm3,ymm0,ymm12               ;ymm3 = b 值 (双字)
vcvtdq2ps ymm1,ymm1                 ;ymm1 = r 值 (F32)
vcvtdq2ps ymm2,ymm2                 ;ymm2 = g 值 (F32)
vcvtdq2ps ymm3,ymm3                 ;ymm3 = b 值 (F32)
vmulps ymm1,ymm1,ymm13              ;ymm1 = r 值 * coef[0]
vmulps ymm2,ymm2,ymm14              ;ymm2 = g 值 * coef[1]
vmulps ymm3,ymm3,ymm15              ;ymm3 = b 值 * coef[2]
vaddps ymm0,ymm1,ymm2               ;ymm0 = r 值和 g 值的和
```

清单 15-4 示例 Ch15_04

```asm
vaddps ymm1,ymm3,ymm4               ;ymm1 = b 值和 0.5 的和
vaddps ymm0,ymm0,ymm1               ;ymm0 = r, g, b 和 0.5 的总和
vminps ymm1,ymm0,ymm5               ;将灰度值裁剪到 255.0
vcvtps2dq ymm0,ymm1                 ;将 F32 值转换为双字
vpackusdw ymm1,ymm0,ymm0            ;将双字转换为字
vpermq ymm2,ymm1,10001000b          ;ymm2[127:0] = 8 个灰度字
vpackuswb ymm3,ymm2,ymm2            ;ymm3[63:0] = 8 个灰度字节
vmovq qword ptr [rcx+rax],xmm3      ;保存 pb_gs[i:i+7]
jmp Loop1
Done:   vzeroupper
RestoreXmmRegs_M xmm12,xmm13,xmm14,xmm15
DeleteFrame_M
ret
ConvertRgbToGs_Aavx2 endp
end
```

在清单 15-4 中，文件`Ch15_04_fasm.asm`以一个`.const`节开始，该节定义了此示例所需的常量。函数`ConvertRgbToGs_Aavx2()`以其序言开始执行，该序言使用宏`SaveXmmRegs_M`将非易失性 SIMD 寄存器 XMM12–XMM15 保存在堆栈上。在其序言之后，`ConvertRgbToGs_Aavx2()`验证`pb_gs`（`RCX`）和`pb_rgb`（`RDX`）是否正确对齐到 32 字节边界。它还检查`num_pixels`（`R8`）和颜色转换系数的有效性。

在参数验证之后，`ConvertRgbToGs_Aavx2()` 使用指令对 `vbroadcastss ymm4,real4 ptr [r4_0p5]` 和 `vbroadcastss ymm5,real4 ptr [r4_255p0]` 分别创建浮点常量 `0.5` 和 `255.0` 的打包版本。下一条指令 `vpbroadcastd ymm12,[i4_0xff]` 将 `YMM12` 中的每个双字元素设置为 `0x000000FF`。这个打包掩码将用于 RGB 解交织，你很快就会看到。接下来的三条指令 `vbroadcastss ymm13,xmm13`、`vbroadcastss ymm14,xmm14` 和 `vbroadcastss ymm15,xmm15` 创建了颜色转换系数的打包版本。请注意，这些 `vbroadcastss` 指令的源操作数是一个 XMM 寄存器。与 AVX 不同，AVX2 的 `vbroadcasts[d|s]` 指令可以使用内存或寄存器源操作数。

`Loop1` 的每次迭代都以一条 `add rax,NSE` 指令开始，该指令更新 `i`。如果 `i >= num_pixels` 为假，则接下来的 `vmovdqa ymm0,ymmword ptr [rdx+rax*4]` 指令将八个 `RGB32` 像素的数据块加载到寄存器 YMM0 中。下一个代码块使用一系列 `vpand` 和 `vpsrld` 指令对每个 `RGB32` 像素的 8 位颜色分量进行解交织，如图 15-2 所示。然后，使用 `vcvtdq2ps` 指令将这些值转换为单精度浮点数，如图 15-2 所示。

![img/519226_1_En_15_Fig2_HTML.png](img/519226_1_En_15_Fig2_HTML.png)
图 15-2 `RGB32` 像素解交织并转换为浮点数

在转换操作之后，`ConvertRgbToGs_Aavx2()` 使用一系列 `vmulps` 指令将每个颜色分量乘以其对应的颜色转换系数。随后是一系列 `vaddps` 指令，用于对颜色分量值求和，如图 15-3 所示。`vminps ymm1,ymm0,ymm5` 指令确保每个灰度像素值不大于 `255.0`。

![img/519226_1_En_15_Fig3_HTML.png](img/519226_1_En_15_Fig3_HTML.png)
图 15-3 RGB 到灰度计算

图 15-4 展示了 `ConvertRgbToGs_Aavx2()` 在 `Loop1` 中使用的最终指令序列。`vcvtps2dq ymm0,ymm1`（将打包单精度浮点值转换为打包有符号双字值）指令将 `YMM1` 中的每个单精度浮点元素转换为双字整数。请注意，`vcvtps2dq` 使用 `MXCSR` 舍入模式执行转换（Visual C++ 程序的默认 `MXCSR` 舍入模式是四舍五入到最近值）。接下来的 `vpackusdw ymm1,ymm0,ymm0`（带无符号饱和的打包）指令将 `YMM0` 中的双字值尺寸缩减为字。请注意，`vpackusdw` 使用 `YMM0` 的上半部分和下半部分执行两个独立操作。下一条指令 `vpermq ymm2,ymm1,10001000b`（四字元素排列）重新排列 `YMM1` 中的字元素，如图 15-4 所示。在此指令中，立即数操作数 `10001000b` 的位 0 和 1 选择要复制到 `YMM2[63:0]` 的四字（`00` = `YMM1[63:0]`；函数也可以使用 `01` = `YMM1[127:64]`，`10` = `YMM1[191:128]`，以及 `11` = `YMM1[255:192]`）。类似地，立即数操作数的位 2 和 3 选择要复制到 `YMM2[127:64]` 的四字。执行 `vpermq` 指令后，`ConvertRgbToGs_Aavx2()` 使用 `vpackuswb ymm3,ymm2,ymm2` 指令将 `YMM2` 中的字元素尺寸缩减为字节。

![img/519226_1_En_15_Fig4_HTML.png](img/519226_1_En_15_Fig4_HTML.png)
图 15-4 灰度浮点数到 8 位无符号整数的转换

`Loop1` 的倒数第二条指令 `vmovq qword ptr [rcx+rax],xmm3`（移动四字）指令将转换后的像素值保存到 `pb_des[i:i+7]`。更具体地说，`vmovq` 指令将 `XMM3[63:0]` 复制到其目标操作数指定的内存位置。以下是源代码示例 `Ch15_04` 的结果：

```
Results for ConvertRgbToGs
Converting RGB image ../../Data/ImageC.png
im_h = 960 pixels
im_w = 640 pixels
Saving grayscale image #0 - Ch15_04_GsImage0.png
Saving grayscale image #1 - Ch15_04_GsImage1.png
Grayscale pixel buffer compare OK
Running benchmark function ConvertRgbToGs_bm - please wait
Benchmark times save to file Ch15_04_ConvertRgbToGs_bm_OXYGEN4.csv
```

表 15-2 显示了源代码示例 `Ch15_04` 的一些基准测试时间测量值。在此表中，函数 `ConvertRgbToGs_Iavx2()` 的测量值是从表 4-2 中复制的。如你所见，汇编语言和 C++ SIMD 实现的基准测试时间测量值大致相同。

表 15-2 使用 `ImageC.png` 的 RGB 到灰度算法执行时间（微秒）

| CPU | `ConvertRgbToGs_Cpp()` | `ConvertRgbToGs_Aavx2()` | `ConvertRgbToGs_Iavx2()` |
| --- | --- | --- | --- |
| Intel Core i7-8700K | 884 | 167 | 162 |
| Intel Core i5-11600K | 773 | 137 | 132 |

### 像素转换

本章的最后一个示例 `Ch15_05` 演示了如何使用 LUT 和 `vgatherdps`（收集打包单精度浮点数）指令，将灰度图像的像素从 8 位无符号整数 `[0, 255]` 转换为单精度浮点数 `[0.0, 1.0]`。此示例是源示例 `Ch04_07` 的汇编语言对应版本。清单 15-5 展示了示例 `Ch15_05` 的汇编语言源代码。

```asm
;-------------------------------------------------
;               Ch15_05_fasm.asm
;-------------------------------------------------
.const
r4_1p0      real4 1.0
r4_255p0    real4 255.0
;--------------------------------------------------------------------------
```

# 清单 15-5

## 示例 Ch15_05

```assembly
; extern "C" void ConvertU8ToF32_Aavx2(float* pb_des, const uint8_t* pb_src,
;   size_t num_pixels);

;--------------------------------------------------------------------------
extern g_NumPixelsMax:qword
extern g_LUT_U8ToF32:qword
NSE     equ 32                              ;num_simd_elements
.code
ConvertU8ToF32_Aavx2 proc
    ; 验证参数
    test r8,r8
    jz Done                             ;如果 num_pixels == 0 则跳转
    cmp r8,[g_NumPixelsMax]
    ja Done                             ;如果 num_pixels > g_NumPixelsMax 则跳转
    test rcx,1fh
    jnz Done                            ;如果 pb_des 未按 32 字节对齐则跳转
    test rdx,1fh
    jnz Done                            ;如果 pb_src 未按 32 字节对齐则跳转

    ; 初始化
    mov rax,-NSE                        ;初始化 i
    lea r9,[g_LUT_U8ToF32]              ;r9 = 指向 LUT 的指针
    vpcmpeqb ymm5,ymm5,ymm5             ;ymm5 = 全 1

    ; 主处理循环
Loop1:  add rax,NSE                         ;i += NSE
        mov r10,r8                          ;r10 = num_pixels
        sub r10,rax                         ;r10 = num_pixels - i
        cmp r10,NSE                         ;num_pixels - i = num_pixels

Loop2:  movzx r10d,byte ptr [rdx+rax]       ;加载 pb_src[i]
        vmovss xmm0,real4 ptr [r9+r10*4]    ;使用 LUT 转换为 F32
        vmovss real4 ptr [rcx+rax*4],xmm0   ;保存 pb_des[i]
        inc rax                             ;i += 1
        cmp rax,r8
        jb Loop2                            ;如果 i < num_pixels 则跳转

Done:   vzeroupper
        ret
ConvertU8ToF32_Aavx2 endp
    end
```

函数 `ConvertU8ToF32_Aavx2()` 以一个验证参数 `num_pixels` (`R8`) 大小的代码块开始执行。然后检查数组指针 `pb_des` (`RCX`) 和 `pb_src` (`RDX`) 的对齐情况。参数验证之后，`ConvertU8ToF32_Aavx2()` 执行其所需的初始化操作。请注意，`lea r9,[g_LUT_U8ToF32]` 指令将像素转换 LUT `g_LUT_U8ToF32` 的地址加载到 `R9` 中。

`Loop1` 的每次迭代都从一个现在很熟悉的代码块开始，该代码块验证至少有 `NSE` 个像素可用。如果 `NSE` 个像素可用，`ConvertU8ToF32_Aavx2()` 会使用一条 `vpmovzxbd ymm0,qword ptr [rdx+rax]` 指令将像素值 `pb_src[i:i+7]` 加载到寄存器 `YMM0` 中。请注意，`vpmovzxbd` 指令将每个字节像素值零扩展为双字。随后的 `vmovdqa ymm1,ymm5` 指令将一个掩码加载到寄存器 `YMM1` 中。后续的 `vgatherdps` 指令使用 `YMM1` 中每个双字元素的最高有效位来执行条件加载。稍后会详细介绍。`vgatherdps ymm2,[r9+ymm0*4],ymm1` 指令从 `R9` (`g_LUT_U8ToF32`) 指向的数组中加载单精度浮点元素到寄存器 `YMM1` 中。加载到 `YMM2` 中的元素由寄存器 `YMM0` 中的双字索引指定，如图 15-5 所示。

![img/519226_1_En_15_Fig5_HTML.png](img/519226_1_En_15_Fig5_HTML.png)
图 15-5 `vgatherdps` 指令的执行

`vgatherdps ymm2,[r9+ymm0*4],ymm1` 指令仅当 `YMM1`（掩码操作数）中对应双字元素的最高有效位设置为 1 时，才会从指定数组加载一个元素到 `YMM2` 中。如果该位设置为 0，则目标操作数 `YMM2` 中的双字元素不会被修改。每次成功收集元素后，`vgatherdps` 指令会将掩码操作数 (`YMM1`) 中对应的双字元素清零；否则，双字掩码元素保持不变。这种掩码操作数清零机制允许主机操作系统在从指定数组收集元素时发生页面错误时，恢复 `vgatherdps` 指令的执行。需要注意的是，这一系列事件是自动发生的；使用 `vgatherdps` 指令的函数无需执行任何操作。

接下来的三个代码块使用相同的指令序列来转换像素 `pb_src[i+8:i+15]`、`pb_src[i+16:i+23]` 和 `pb_src[i+24:i+31]`。请注意，`ConvertU8ToF32_Aavx2()` 在每次 `vgatherdps` 之前使用一条 `vmovdqa ymm1,ymm5` 指令，这会重新加载掩码操作数，因为前一条 `vgatherdps` 指令的执行已将 `YMM1` 中的所有双字元素清零。执行 `Loop1` 之后，for 循环 `Loop2` 使用标量 AVX 指令处理任何剩余像素。以下是源示例 Ch15_05 的结果：

```
Results for ConvertU8ToF32
num_pixels:  1048595
num_diff:    0
Running benchmark function ConvertU8ToF32_bm - please wait
Benchmark times save to file Ch15_05_ConvertU8ToF32_bm_OXYGEN4.csv
```

需要重点注意的是，`vgatherdps`指令不执行任何无效索引检查。使用无效索引将导致处理器加载错误的数据值，或者如果`vgatherdps`引用了非法内存地址，则会产生异常。AVX2指令集扩展还包含其他收集指令，这些指令可与双精度浮点元素和/或四字索引一起使用。本章末尾的汇总表中列出了这些指令。

表 15-3 显示了源示例 `Ch15_05` 的一些基准测试时间测量值。请注意，汇编语言函数 `ConvertU8ToF32_Aavx2()` 的基准测试测量值与源示例 `Ch04_07` 中的 C++ 函数 `ConvertU8ToF32_Iavx2()` 的测量值大致相同（参见表 4-3）。

表 15-3

像素转换算法执行时间（微秒），10,000,000 像素

| CPU | `ConvertU8ToF32_Cpp()` | `ConvertU8ToF32_Aavx2()` | `ConvertU8ToF32_Iavx2()` |
| --- | --- | --- | --- |
| Intel Core i7-8700K | 3302 | 2820 | 2893 |
| Intel Core i5-11600K | 2741 | 2374 | 2456 |

## 摘要

表 15-4 总结了本章介绍的 x86 汇编语言指令。该表还包含一些密切相关的指令。在继续学习下一章之前，请确保你理解了表 15-4 中每条指令所执行的计算或操作。

表 15-4

第 15 章的 x86 汇编语言指令汇总

| 指令助记符 | 描述 |
| --- | --- |
| `popcnt` | 计算设置为 1 的位数 |
| `vcvtdq2p[d&#124;s]` | 将打包的双字整数转换为打包的浮点数 |
| `vcvtp[d&#124;s]2dq` | 将打包的浮点数转换为打包的双字整数 |
| `vextracti128` | 提取打包的整数值 |
| `vgatherdp[d&#124;s]` | 使用双字索引收集打包的浮点值 |
| `vgatherqp[d&#124;s]` | 使用四字索引收集打包的浮点值 |
| `vpackss[wb&#124;dw&#124;` | 使用有符号饱和进行有符号整数打包 |
| `vpackus[wb&#124;dw&#124;` | 使用无符号饱和进行无符号整数打包 |
| `vpbroadcast[b&#124;w&#124;d&#124;q]` | 将整数值广播到所有元素 |
| `vpmovmskb` | 使用每个字节元素的最高有效位构建掩码 |
| `vpmovsx[bw&#124;bd&#124;bq]` | 带符号扩展的打包字节移动 |
| `vpmovsx[wd&#124;wq]` | 带符号扩展的打包字移动 |
| `vpmovsxdq` | 带符号扩展的打包双字移动 |
| `vpmovzx[bw&#124;bd&#124;bq]` | 带零扩展的打包字节移动 |
| `vpmovzx[wd&#124;wq]` | 带零扩展的打包字移动 |
| `vpmovzxdq` | 带零扩展的打包双字移动 |

# 16. AVX2 汇编语言编程：第 2 部分

在第 5 章和第 6 章中，你学习了如何编写使用浮点数组和矩阵执行计算的各类面向数值的函数。在本章中，你将学习如何使用汇编语言和 AVX2 指令编写类似的函数。你还将学习如何使用多个 FMA 指令。第一个源代码示例演示了使用双精度浮点数组进行的最小二乘法计算。接下来的三个源代码示例涵盖了矩阵-矩阵和矩阵-向量乘法。本章的最后一个源代码示例演示了一维离散卷积。除了这些主题之外，本章的源代码示例还演示了其他 MASM 运算符和指令的使用。

## 浮点数组

清单 16-1 展示了示例 `Ch16_01` 的汇编语言源代码。此示例演示了如何使用双精度浮点数组、AVX2 指令和 FMA 算术执行最小二乘法计算。在检查源代码之前，你可能需要回顾一下第 5 章中为源代码示例 `Ch05_01` 定义的最小二乘方程，因为本示例使用了相同的方程。

```assembly
;-------------------------------------------------
;               Ch16_01_fasm.asm
;-------------------------------------------------
include pmacros.mac

;--------------------------------------------------------------------------
; ReducePD_M 宏
;
; 描述：  此宏对寄存器 YmmSrc 中的双精度元素求和。
;               结果保存在寄存器 XmmDes 中。
;
; 注意：       寄存器编号 XmmTemp 必须与 XmmDes 和 YmmSrc 不同。
;               寄存器编号 XmmDes 和 YmmSrc 可以相同。
;--------------------------------------------------------------------------
ReducePD_M macro XmmDes,YmmSrc,XmmTemp
TempSS SUBSTR <YmmSrc>,2        ; = <X...> 去掉首字符
XmmSrc CATSTR <X>,TempSS        ; = "x" + <...>
vextractf128 XmmTemp,YmmSrc,1   ;提取两个高阶 F64 值
vaddpd XmmDes,XmmTemp,XmmSrc    ;归约为两个 F64 值
vhaddpd XmmDes,XmmDes,XmmDes    ;归约为一个 F64 值
endm

;--------------------------------------------------------------------------
; extern "C" void CalcLeastSquares_Aavx2(double* m, double* b, const double* x,
;   const double* y, size_t n);
;--------------------------------------------------------------------------
NSE     equ 4                               ;num_simd_elements
extern g_LsEpsilon:real8

.code
CalcLeastSquares_Aavx2 proc frame
CreateFrame_M LS_,0,64
SaveXmmRegs_M xmm12,xmm13,xmm14,xmm15
EndProlog_M

; 将 m 和 b 设置为零（错误值）
xor eax,eax
mov qword ptr [rcx],rax             ;m = 0
mov qword ptr [rdx],rax             ;b = 0

; 验证参数
mov r10,qword ptr [rbp+LS_OffsetStackArgs]  ;r10 = n
cmp r10,2
jl Done                             ;如果 n < 2 则跳转

; 计算 sum_x, sum_y, sum_xx, sum_xy
xor eax,eax                         ;i = 0
Loop1: cmp rax,r10
jge Loop2                           ;如果 i >= n 则跳转
vmovsd xmm0,real8 ptr [r8+rax*8]    ;加载 x[i]
vmovsd xmm1,real8 ptr [r9+rax*8]    ;加载 y[i]
vaddsd xmm12,xmm12,xmm0             ;更新 sum_x
vaddsd xmm13,xmm13,xmm1             ;更新 sum_y
vfmadd231sd xmm14,xmm0,xmm0         ;更新 sum_xx
vfmadd231sd xmm15,xmm0,xmm1         ;更新 sum_xy
inc rax                             ;i += 1
jmp Loop1

Loop2: cmp rax,r10
jge CalcLS                           ;如果 i >= n 则跳转
vmovsd xmm0,real8 ptr [r8+rax*8]    ;加载 x[i]
vmovsd xmm1,real8 ptr [r9+rax*8]    ;加载 y[i]
vaddsd xmm12,xmm12,xmm0             ;更新 sum_x
vaddsd xmm13,xmm13,xmm1             ;更新 sum_y
```

# CalcLS 汇编函数分析

## 函数概述
此段代码实现最小二乘法计算，使用 AVX2 指令集进行浮点运算。

## 核心计算流程
```asm
vfmadd231sd xmm14,xmm0,xmm0         ;更新 sum_xx

vfmadd231sd xmm15,xmm0,xmm1         ;更新 sum_xy

inc rax                             ;i += 1

jmp Loop2

CalcLS: vcvtsi2sd xmm5,xmm5,r10             ;xmm5 = n

vmulsd xmm0,xmm5,xmm14              ;xmm0 = n * sum_xx

vmulsd xmm1,xmm12,xmm12             ;xmm1 = sum_x * sum_x

vsubsd xmm0,xmm0,xmm1               ;xmm0 = denom

mov rax,7fffffffffffffffh           ;绝对值掩码

vmovq xmm1,rax

vandpd xmm4,xmm0,xmm1               ;xmm4 = fabs(denom)

vcomisd xmm4,[g_LsEpsilon]

jb Done                             ;如果 denom < fabs(`g_LsEpsilon`) 则跳转

; 计算并保存斜率

vmulsd xmm0,xmm5,xmm15              ;n * sum_xy

vmulsd xmm1,xmm12,xmm13             ;sum_x * sum_y

vsubsd xmm2,xmm0,xmm1               ;n * sum_xy - sum_x * sum_y

vdivsd xmm3,xmm2,xmm4               ;xmm3 = slope

vmovsd real8 ptr [rcx],xmm3         ;保存斜率

; 计算并保存截距

vmulsd xmm0,xmm14,xmm13             ;sum_xx * sum_y

vmulsd xmm1,xmm12,xmm15             ;sum_x * sum_xy

vsubsd xmm2,xmm0,xmm1               ;sum_xx * sum_y - sum_x _ sum_xy

vdivsd xmm3,xmm2,xmm4               ;xmm3 = intercept

vmovsd real8 ptr [rdx],xmm3         ;保存截距

Done:   vzeroupper

RestoreXmmRegs_M xmm12,xmm13,xmm14,xmm15

DeleteFrame_M

ret

CalcLeastSquares_Aavx2 endp

end
```

## 清单信息
清单 16-1
示例 Ch16_01

清单 16-1 以定义名为 `ReducePD_M` 的宏开头。该宏生成的代码用于对参数 `YmmSrc` 的四个双精度浮点元素求和。此求和结果随后保存到宏参数 `XmmDes` 指定的 XMM 寄存器中。宏参数 `XmmTemp` 是一个用于保存中间结果的 XMM 寄存器。

宏 `ReducePD_M` 以语句 `TempSS SUBSTR <YmmSrc>,2` 开始。该语句使用 MASM 运算符 `SUBSTR` 来构造一个宏文本字符串，其值等于参数 `YmmSrc` 去掉首字符后的内容。例如，如果 `YmmSrc` 等于 `YMM12`，那么 `TempSS` 就等于 `MM12`。常量 2 指示 `SUBSTR` 运算符从 `YmmSrc` 中提取一个子字符串，起始位置为字符位置 2（宏文本字符串中的第一个字符是字符编号 1）。请注意，`YmmSrc` 周围的尖括号是必需的，因为它们指示 MASM 将 `YmmSrc` 视为字符串字面量，而不是执行常规的宏文本替换。接下来的 `XmmSrc CATSTR <x>,TempSS` 语句构建了一个名为 `XmmSrc` 的新宏文本字符串，其值是字母 `x` 与 `TempSS` 文本值的拼接。因此，当 `YmmSrc` 等于 `YMM12` 时，使用宏 `ReducePD_M` 会生成一个名为 `XmmSrc` 的新宏文本字符串，其值为 `XMM12`。务必记住，`SUBSTR` 和 `CATSTR` 都不是可执行的 x86-64 指令；它们是用于操作宏文本字符串的 MASM 运算符。

宏 `ReducePD_M` 的第一条可执行指令 `vextractf128 XmmTemp,YmmSrc,1` 将寄存器 `YmmSrc` 的两个高阶双精度浮点元素复制到寄存器 `XmmTemp`。下一条指令 `vaddpd XmmDes,XmmTemp,XmmSrc` 对寄存器 `XmmTemp` 和 `XmmSrc` 中的双精度浮点元素求和。随后是一条 `vhaddpd XmmDes,XmmDes,XmmDes` 指令，该指令在 `XmmDes` 的低阶元素中产生最终的和。

在其序言之后，函数 `CalcLeastSquares_Aavx2()` 将斜率 `m`（RCX）和截距 `b`（RDX）设置为 0.0。将这些值设置为 0.0 允许调用者判断在执行 `CalcLeastSquares_Aavx2()` 期间是否发生了错误（或者数组 `y` 中的所有值是否都相同）。下一个代码块验证参数值 `n` 的大小以及数组指针 `x` 和 `y` 的对齐情况。随后是一个代码块，它将打包的求和变量 `sum_x`（YMM12）、`sum_y`（YMM13）、`sum_xx`（YMM14）和 `sum_xy`（YMM15）初始化为全零。

`Loop1` 中的第一个代码块验证是否至少还有四个（`NSE`）元素需要处理。在此检查之后，`CalcLeastSquares_Aavx2()` 使用指令对 `vmovapd ymm0,ymmword ptr [r8+rax*8]` 和 `vmovapd ymm1,ymmword ptr [r9+rax*8]` 分别将 `x[i:i+3]` 和 `y[i:i+3]` 加载到寄存器 YMM0 和 YMM1 中。接下来的两条指令 `vaddpd ymm12,ymm12,ymm0` 和 `vaddpd ymm13,ymm13,ymm1` 更新 `sum_x` 和 `sum_y`。随后是一条 `vfmadd231pd ymm14,ymm0,ymm0`（双精度浮点值的融合乘加）指令，用于更新 `sum_xx`。更具体地说，该指令将第二个操作数（YMM0）中的双精度浮点元素与第三个操作数（YMM0）相乘；然后将这些乘积加到第一个操作数（YMM14）中的元素上，并将结果保存到目标操作数（YMM14）中。接下来的 `vfmadd231pd ymm15,ymm0,ymm1` 指令更新 `sum_xy`。

在继续讲解清单 16-1 中的源代码之前，有必要对 x86 FMA 指令助记符说几句。每个标准的 x86 FMA 指令助记符都采用三位操作数排序方案，该方案指定了用于乘法和加法（或减法）的操作数。第一位数字指定用作被乘数的操作数；第二位数字指定用作乘数的操作数；第三位数字指定乘积被加到（或从中减去）的操作数。与其他 x86 汇编语言指令一样，FMA 指令的执行结果始终保存在最左侧（或目标）操作数中。例如，考虑指令 `vfmadd132sd xmm10,xmm11,xmm12`（标量双精度浮点值的融合乘加）。在此示例中，操作数 1 是 XMM10，操作数 2 是 XMM11，操作数 3 是 XMM12。在执行此指令期间，处理器计算 `xmm10[63:0] * xmm12[63:0] + xmm11[63:0]`；然后将此结果保存到 `xmm10[63:0]` 中。所有 FMA 指令都支持多种操作数排序。例如，函数也可以使用 `vfmadd213sd` 和 `vfmadd231sd` 来使用双精度浮点值执行标量 FMA 算术运算。对于某些算法，为同一个 FMA 操作提供多个指令助记符是有利的，因为它减少了寄存器到寄存器的传输次数。附录 B 包含 AMD 和 Intel 发布的参考手册列表，您可以查阅这些手册以获取有关其他 x86 FMA 指令的更多信息。

回到清单 16-1 中的代码。执行 `Loop1` 之后，`CalcLeastSquares_Aavx2()` 使用宏 `ReducePD_M` 将 `sum_x`、`sum_y`、`sum_xx` 和 `sum_xy` 缩减为标量值。For 循环 `Loop2` 使用与 `Loop1` 相同的指令的标量版本来处理任何剩余元素。标签 `CalcLS` 之后的第一个代码块计算最小二乘斜率和截距的公分母。随后的代码块包含验证分母（`denom`）值的汇编语言指令。该块以一条 `mov rax,7fffffffffffffffh` 指令开始，该指令将计算双精度浮点绝对值所需的掩码值加载到寄存器 RAX 中。需要注意的是，`mov` 指令是唯一可以与 64 位宽立即操作数一起使用的 x86-64 汇编语言指令。所有其他指令仅支持 8 位、16 位或 32 位宽的立即操作数，并且这些值在必要时会进行零扩展或符号扩展。接下来的两条指令 `vmovq xmm1,rax` 和 `vandpd xmm4,xmm0,xmm1` 计算 `fabs(denom)`。随后的指令对 `vcomisd xmm4,[g_LsEpsilon]` 和 `jb Done` 在 `denom < fabs(g_LsEpsilon)` 为真时跳过剩余的最小二乘计算代码。

`CalcLeastSquares_Aavx2()` 中的其余代码是直接的标量双精度浮点算术运算，用于计算最终的最小二乘斜率和截距点。然后将这些值保存到由 RCX 和 RDX 指向的缓冲区中。以下是源代码示例 Ch16_01 的结果：

```
Results from AvxCalcLeastSquares_Cpp

slope:       -1.00874909

intercept:  196.22610714

Results from AvxCalcLeastSquares_Aavx2

slope:       -1.00874909

intercept:  196.22610714
```

## 浮点矩阵

在第 5 章中，您学习了如何使用 C++ SIMD 内联函数实现几种常见的矩阵计算函数。在本节中，您将学习如何使用 x86-64 汇编语言和 AVX2 指令编写其中一些操作。第一个源代码示例涵盖矩阵乘法，而第二个示例重点介绍使用 4 × 4 矩阵的矩阵乘法。本节的最后一个示例演示了矩阵-向量乘法。

### 矩阵乘法

下一个源代码示例名为 Ch16_02，演示了如何使用 AVX2 指令执行单精度浮点矩阵乘法。清单 16-2 展示了示例 Ch16_02 的汇编语言源代码，该示例是示例 Ch05_02 的重制版。在查看清单 16-2 中的源代码之前，您可能需要快速回顾一下第 5 章中为源代码示例 Ch05_02 展示的矩阵乘法方程和图表（图 5-1、5-2 和 5-3）。

```assembly
;-------------------------------------------------
;               Ch16_02_fasm.asm
;-------------------------------------------------
; Data for vmaskmovps masks
.const
mask0       dword 8 dup(0)
mask1       dword 1 dup(80000000h), 7 dup(0)
mask2       dword 2 dup(80000000h), 6 dup(0)
mask3       dword 3 dup(80000000h), 5 dup(0)
mask4       dword 4 dup(80000000h), 4 dup(0)
mask5       dword 5 dup(80000000h), 3 dup(0)
```

```
mask6       dword 6 dup(80000000h), 2 dup(0)
mask7       dword 7 dup(80000000h), 1 dup(0)

;--------------------------------------------------------------------------

; extern "C" void MatrixMulF32_Aavx2(float* c, const float* a, const float* b,

;   const size_t* sizes);

;--------------------------------------------------------------------------

`NSE`     equ 8                                   ;num_simd_elements

`NSE_MOD` equ 07h                                 ;mask to calculate num_residual_cols

.code

`MatrixMulF32_Aavx2` proc frame

`push` `rbx`

`.pushreg` `rbx`

`push` `rsi`

`.pushreg` `rsi`

`push` `rdi`

`.pushreg` `rdi`

`push` `r12`

`.pushreg` `r12`

`push` `r13`

`.pushreg` `r13`

`push` `r14`

`.pushreg` `r14`

`push` `r15`

`.pushreg` `r15`

`.endprolog`

; Load matrix sizes

`mov` `r13`,`qword ptr` [`r9`]                  ;`r13` = `c_nrows`

`mov` `r14`,`qword ptr` [`r9`+8]                ;`r14` = `c_ncols` (also `b_ncols`)

`mov` `r15`,`qword ptr` [`r9`+16]               ;`r15` = `a_ncols`

; Load mask for `vmaskmovps` instruction

`mov` `r12`,`r14`                             ;`r12` = `c_ncols`

`and` `r12`,`NSE_MOD`                         ;`num_residual_cols` = `c_ncols` % `NSE`

`mov` `rax`,`r12`                             ;`rax` = `num_residual_cols`

`shl` `rax`,5                               ;`rax` = `num_residual_cols` * 32

`mov` `r11`,`offset mask0`                    ;`r11` = address of `mask0`

`add` `rax`,`r11`                             ;`rax` = address of `maskX`

`vmovdqu` `ymm5`,`ymmword ptr` [`rax`]          ;`ymm5` = `maskX` for `vmaskmovps`

`mov` `rax`,-1                              ;`rax` = i

; General-purpose registers used in code below

;   `rax`     i                                       `r9`      j

;   `rbx`     matrix a element pointer (`p_aa`)         `r10`     k

;   `rcx`     matrix c                                `r11`     scratch

;   `rdx`     matrix a                                `r12`     `num_residual_cols`

;   `rsi`     matrix b element pointer (`p_bb`)         `r13`     `c_nrows`

;   `rdi`     `&a[i][0]`                                `r15`     `a_ncols`

;   `r8`      matrix b

; Repeat for each row in `c`

`align` 16

`Loop1`:  `inc` `rax`                                 ;i += 1

`cmp` `rax`,`r13`

`jae` `Done`                                ;jump if i >= `c_nrows`

`mov` `rdi`,`rdx`                             ;`rdi` = `&a[i][0]`

`lea` `rdx`,`[` `rdx`+`r15`*4`]`                     ;`rdx` = `&a[i+1][0]`

`xor` `r9`,`r9`                               ;`r9` = j

; Repeat while there are at least `NSE` columns in current row of `c`

`align` 16

`Loop2`:  `lea` `r11`,`[` `r9`+`NSE`]`                        ;`r11` = j + `NSE`

`cmp` `r11`,`r14`

`ja` `ChkRes`                               ;jump if j + `NSE` > `c_ncols`

`mov` `rbx`,`rdi`                             ;`rbx` = `&a[i][0]`

`lea` `rsi`,`[` `r8`+`r9`*4`]`                       ;`rsi` = `&b[0][j]`

`vxorps` `ymm2`,`ymm2`,`ymm2`                   ;initialize packed `c_vals`

`mov` `r10`,`r15`                             ;`r10` = `a_ncols`

; Calculate `c[i][j:j+7]`

`align` 16

`Loop3a`: `vbroadcastss` `ymm0`,`real4 ptr` [`rbx`]       ;broadcast `a[i][k]`

`vfmadd231ps` `ymm2`,`ymm0`,`ymmword ptr` [`rsi`] ;`ymm2` += `a[i][k]` * `b[k][j:j+7]`

`add` `rbx`,4                               ;`rbx` = `&a[i][k+1]`

`lea` `rsi`,`[` `rsi`+`r14`*4`]`                     ;`rsi` = `&b[k+1][j]`

`dec` `r10`                                 ;k -= 1

`jnz` `Loop3a`                              ;repeat until done

; Save `c[i][j:j+7]`

`vmovups` `ymmword ptr[` `rcx`],`ymm2`           ;save `c[i][j:j+7]`

`add` `r9`,`NSE`                              ;j += `num_simd_elements`

`add` `rcx`,`NSE`*4                           ;`rcx` = `&c[i][j+8]` (next SIMD group)

`jmp` `Loop2`

`ChkRes`: `test` `r12`,`r12`                            ;`num_residual_cols` == 0?

`jz` `Loop1`                                ;jump if yes

`mov` `rbx`,`rdi`                             ;`rbx` = `&a[i][0]`

`lea` `rsi`,`[` `r8`+`r9`*4`]`                       ;`rsi` = `&b[0][j]`

`vxorps` `ymm2`,`ymm2`,`ymm2`                   ;initialize packed `c_vals`

`mov` `r10`,`r15`                             ;`r10` = `a_ncols`

; Calculate `c[i][j:j+NRC]` (`NRC` is `num_residual_cols`)

`align` 16

`Loop3b`: `vbroadcastss` `ymm0`,`real4 ptr` [`rbx`]       ;broadcast `a[i][k]`

`vmaskmovps` `ymm1`,`ymm5`,`ymmword ptr` [`rsi`]  ;load `b[k][j:j+NRC]`
```

清单 16-2 示例 Ch16_02

```assembly
vfmadd231ps ymm2,ymm1,ymm0              ;update product sums
add rbx,4                               ;rbx = &a[i][k+1]
lea rsi,[rsi+r14*4]                     ;rsi = &b[k+1][j]
dec r10                                 ;k -= 1
jnz Loop3b                              ;repeat until done
; Save c[i][j:j+NRC]
vmaskmovps ymmword ptr[rcx],ymm5,ymm2   ;save c[i][j:j+NRC]
lea rcx,[rcx+r12*4]                     ;rcx = &c[i+1][0] (next SIMD group)
jmp Loop1
Done:   vzeroupper
pop r15
pop r14
pop r13
pop r12
pop rdi
pop rsi
pop rbx
ret
MatrixMulF32_Aavx2 endp
end
```

回顾之前的源代码示例，在 C++ 矩阵中，元素的地址可以通过整数乘法和加法来计算。例如，要计算矩阵元素 `a[i][j]` 的地址，可以使用表达式 `&a[i * a_ncols + k]`。在源代码示例 Ch05_02 中，C++ SIMD 函数 `MatrixMulF32_Iavx2()` 的 for 循环就采用了这种技术，因为它编码简单且易于理解。

另一种替代方法是在 for 循环中使用指针和指针算术来获取矩阵元素地址。这种方法的优势在于可以利用这样一个事实：不同行但同一列的矩阵元素之间存在恒定的偏移量（同一行中连续元素之间也存在恒定偏移量）。例如，矩阵元素 `a[i+1][j]` 的地址是 `&a[(i +1) * a_ncols + k]`，该元素与元素 `a[i][k]` 之间的索引偏移差值为 `a_ncols`。当为使用索引引用矩阵元素的 for 循环生成代码时，C++ 编译器通常会使用指针加法，而不是整数乘法和加法，因为消除乘法运算可以生成更快的代码。清单 16-2 中的汇编语言源代码也采用了同样的技术，您很快就会看到。

清单 16-2 中的汇编语言源代码以一个 `.const` 节开始，该节包含 `vmaskmovps`（条件 SIMD 打包加载与存储）指令的掩码值。该指令执行的操作将在本节后面解释。`.const` 节中的每个 `maskX` 定义都包含八个双字值。文本 `dup` 是一个 MASM 运算符，它同时执行存储分配和数据初始化。例如，语句 `mask0 dword 8 dup(0)` 定义了一个名为 `mask0` 的存储位置，并为八个双字值分配空间；它还将每个双字值初始化为 `0x00000000`。然后，下一条语句 `mask1 dword 1 dup(80000000h), 7 dup(0)` 为一个双字分配存储空间并将其初始化为 `0x80000000`；该语句还为七个双字值分配存储空间，并将这些值初始化为 `0x00000000`。

函数 `MatrixMulF32_Aavx2()` 的执行以一系列 `push` 指令开始，这些指令将所有使用的非易失性寄存器保存到堆栈上。函数 `MatrixMulF32_Aavx2()` 使用显式的 `push` 指令和汇编器指令，而不是宏 `CreateFrame_M`、`SaveXmmRegs_M` 等，因为它不使用任何非易失性 SIMD 寄存器，也不需要任何局部堆栈空间。

在其序言之后，矩阵大小值 `c_nrows`、`c_ncols`（也是 `b_ncols`）和 `a_ncols` 通过一系列 `mov` 指令加载到寄存器 R13、R14 和 R15 中。下一个代码块以指令对 `mov r12,r14` 和 `and r12,NSE_MOD` 开始，该指令对计算 `num_residual_cols = c_ncols % NSE`。下一个代码块包含一系列指令，这些指令将 `vmaskmovps` 的掩码加载到寄存器 YMM5 中。请注意，这与函数 `MatrixMulF32_Iavx2()` 在源代码示例 Ch05_02 的初始化代码中使用的操作相同。

紧接在标签 `Loop1` 之前的是语句 `align 16`。这个汇编器指令将随后的 `inc rax` 指令定位在 16 字节边界上。这样做的原因是，当跳转指令的目标位于 16 字节边界上时，for 循环的执行通常更快。以这种方式使用 `align` 指令的缺点是代码大小会略有增加，因为汇编器必须插入一条或多条“空操作”指令来执行对齐。

紧接在 `inc rax` 指令之后的是指令对 `cmp rax,r13` 和 `jae Done`，当 `i >= c_nrows` 为真时，该指令对终止 `Loop1`。随后的代码块以一条 `mov rdi,rdx` 指令开始，该指令将 `&a[i][0]` 加载到寄存器 RDI 中。接着是一条 `lea rdx,[rdx+r15*4]` 指令，该指令将 `&a[i+1][0]` 加载到寄存器 RDX 中，用于 `Loop1` 的下一次迭代。请注意，R15 包含 `a_ncols`；将该值乘以 4 并加到 RDX 上，即可得到 `&a[i+1][0]` 的地址。在 `lea` 指令之后是一条 `xor r9,r9` 指令，该指令将 `Loop2` 的索引变量 `j` 初始化为零。

For 循环 `Loop2` 的每次迭代都以一条 `lea r11,[r9+NSE]` 指令开始，该指令将 `j + NSE` 加载到寄存器 R11 中。在 x86 处理器上，`lea` 指令通常用于执行此类加法运算，因为它通常比使用两条不同的指令（例如 `mov r11,r9` 和 `add r11,NSE`）更快。如果 `j + NSE > c_ncols` 为假，则随后的代码块会为 `Loop3a` 执行几个必要的初始化。请注意，寄存器 RBX 和 RSI 分别用矩阵元素 `a[i][0]` 和 `b[0][j]` 的地址进行初始化。

For 循环 `Loop3a` 重复 `c_ncols` 次，计算矩阵元素 `c[i][j:j+7]` 的乘积。该 for 循环的每次迭代都以一条 `vbroadcastss ymm0,real4 ptr [rbx]` 指令开始，该指令将 `a[i][k]` 广播到 YMM0 中的每个元素位置。下一条指令 `vfmadd231ps ymm2,ymm0,ymmword ptr [rsi]` 计算 `c[i][j:j+7] += a[i][k] * b[k][j:j+7]`。在 FMA 操作之后，`add rbx,4` 指令更新 RBX，使其指向元素 `&a[i][k+1]`。执行随后的 `lea rsi,[rsi+r14*4]` 指令将 RSI 设置为 `&b[k+1][j]`。`Loop3a` 之后的 `vmovups ymmword ptr[rcx],ymm2` 指令保存元素 `c[i][j:j+7]`。

在 `Loop2` 完成后，`MatrixMulF32_Aavx2()` 使用指令对 `test r12,r12` 和 `jz Loop1`，如果 `num_residual_cols == 0` 为真，则跳过 `Loop3b`。For 循环 `Loop3b` 使用与 `Loop3a` 相同的基本技术计算矩阵元素 `c[i][j:j+NRC]`（`NRC` 是 `num_residual_columns`）的乘积。请注意，该 for 循环使用一条 `vmaskmovps ymm1,ymm5,ymmword ptr [rsi]` 指令来加载矩阵元素 `b[k][j:j+NRC]`。只有当 YMM5 中对应元素的最高有效位设置为 1 时，此 `vmaskmovps` 指令才会将一个元素加载到寄存器 YMM1 中；否则，加载零。

For 循环 `Loop3a` 还使用一条 `vmaskmovps ymmword ptr[rcx],ymm5,ymm2` 指令来保存矩阵元素 `c[i][j:j+NRC]`。请注意，当使用 `vmaskmovps` 执行存储时，如果对应的元素掩码位设置为零，则目标内存缓冲区中的元素位置不会被修改。

以下是源代码示例 Ch16_02 的结果：

```
Results for MatrixMulF32
Matrix compare passed
Results saved to file Ch16_02_MatrixMulF32_OXYGEN4.txt
Running benchmark function MatrixMulF32_bm - please wait
Benchmark times save to file Ch16_02_MatrixMulF32_bm_OXYGEN4.csv
```

# 第16章 矩阵乘法性能与实现

`表16-1` 显示了源代码示例 `Ch16_02` 的一些基准测试时间测量结果。这些测量是使用 250 × 250 矩阵进行的。该表最右列显示了 `表5-1` 中函数 `MatrixMulF32_Iavx2()` 的测量结果。对于矩阵乘法算法，函数 `MatrixMulF32_Aavx2()` 和 `MatrixMulF32_Iavx2()` 的时间测量结果基本相同。

**表 16-1 矩阵乘法（单精度）执行时间（微秒）**

| CPU | `MatrixMulF32_Cpp()` | `MatrixMulF32_Aavx2()` | `MatrixMulF32_Iavx2()` |
| --- | --- | --- | --- |
| Intel Core i7-8700K | 12346 | 1596 | 1606 |
| Intel Core i5-11600K | 10379 | 1376 | 1380 |

### 矩阵（4 × 4）乘法

下一个源代码示例名为 `Ch16_03`，演示了如何使用汇编语言执行 4 × 4 矩阵乘法。它还展示了使用 FMA 算术的一些性能优势。清单 16-3 显示了示例 `Ch16_03` 的源代码。该清单中的汇编语言源代码计算了 `图5-4` 中定义的相同方程式。在检查清单 16-3 中的源代码之前，您可能需要回顾这些方程式。

```
;-------------------------------------------------
;               Ch16_03_fasm.asm
;-------------------------------------------------
;--------------------------------------------------------------------------
; Mat4x4MulCalcRowF32a_M 宏
;
; 描述：此宏用于使用 FMA 指令计算 4x4 矩阵乘法的一行。
;
; 寄存器：    xmm0 = 行 b[0][]
;               xmm1 = 行 b[1][]
;               xmm2 = 行 b[2][]
;               xmm3 = 行 b[3][]
;               rcx = 矩阵 c 指针
;               rdx = 矩阵 a 指针
;               xmm4, xmm5 = 暂存寄存器
;--------------------------------------------------------------------------
Mat4x4MulCalcRowF32a_M macro disp
vbroadcastss xmm5,real4 ptr [rdx+disp]      ;广播 a[i][0]
vmulps xmm4,xmm5,xmm0                       ;xmm4  = a[i][0] * b[0][]
vbroadcastss xmm5,real4 ptr [rdx+disp+4]    ;广播 a[i][1]
vfmadd231ps xmm4,xmm5,xmm1                  ;xmm4 += a[i][1] * b[1][]
vbroadcastss xmm5,real4 ptr [rdx+disp+8]    ;广播 a[i][2]
vfmadd231ps xmm4,xmm5,xmm2                  ;xmm4 += a[i][2] * b[2][]
vbroadcastss xmm5,real4 ptr [rdx+disp+12]   ;广播 a[i][3]
vfmadd231ps xmm4,xmm5,xmm3                  ;xmm4 += a[i][3] * b[3][]
vmovaps xmmword ptr [rcx+disp],xmm4         ;保存行 c[i]
endm

;--------------------------------------------------------------------------
; Mat4x4MulCalcRowF32b_M 宏
;
; 描述：此宏用于计算 4x4 矩阵乘法的一行，不使用 FMA 指令。
;
; 寄存器：    xmm0 = 行 b[0][]
;               xmm1 = 行 b[1][]
;               xmm2 = 行 b[2][]
;               xmm3 = 行 b[3][]
;               rcx = 矩阵 c 指针
;               rdx = 矩阵 a 指针
;               xmm4, xmm5 = 暂存寄存器
;--------------------------------------------------------------------------
Mat4x4MulCalcRowF32b_M macro disp
vbroadcastss xmm5,real4 ptr [rdx+disp]      ;广播 a[i][0]
vmulps xmm4,xmm5,xmm0                       ;xmm5  = a[i][0] * b[0][]
vbroadcastss xmm5,real4 ptr [rdx+disp+4]    ;广播 a[i][1]
vmulps xmm5,xmm5,xmm1                       ;xmm5  = a[i][1] * b[1][]
vaddps xmm4,xmm5,xmm4                       ;xmm4 += a[i][1] * b[1][]
vbroadcastss xmm5,real4 ptr [rdx+disp+8]    ;广播 a[i][2]
vmulps xmm5,xmm5,xmm2                       ;xmm5  = a[i][2] * b[2][]
vaddps xmm4,xmm5,xmm4                       ;xmm4 += a[i][2] * b[2][]
vbroadcastss xmm5,real4 ptr [rdx+disp+12]   ;广播 a[i][3]
vmulps xmm5,xmm5,xmm3                       ;xmm5  = a[i][3] * b[3][]
vaddps xmm4,xmm5,xmm4                       ;xmm4 += a[i][3] * b[3][]
vmovaps xmmword ptr [rcx+disp],xmm4         ;保存行 c[i]
endm

;--------------------------------------------------------------------------
; extern "C" void MatrixMul4x4F32a_Aavx2(float* c, const float* a, const float* b);
;--------------------------------------------------------------------------
.code
MatrixMul4x4F32a_Aavx2 proc
; 将矩阵 b 加载到 xmm0 - xmm3
vmovaps ymm0,ymmword ptr [r8]       ;xmm0 = 行 b[0][]
vextractf128 xmm1,ymm0,1            ;xmm1 = 行 b[1][]
vmovaps ymm2,ymmword ptr [r8+32]    ;xmm2 = 行 b[2][]
vextractf128 xmm3,ymm2,1            ;xmm3 = 行 b[3][]
; 计算矩阵乘积 c = a * b
Mat4x4MulCalcRowF32a_M 0            ;计算行 c[0][]
Mat4x4MulCalcRowF32a_M 16           ;计算行 c[1][]
Mat4x4MulCalcRowF32a_M 32           ;计算行 c[2][]
Mat4x4MulCalcRowF32a_M 48           ;计算行 c[3][]
vzeroupper
ret
MatrixMul4x4F32a_Aavx2 endp

;--------------------------------------------------------------------------
; extern "C" void MatrixMul4x4F32b_Aavx2(float* c, const float* a, const float* b);
```

# 第16章 4x4矩阵乘法

## 清单 16-3 示例 Ch16_03

```assembly
;--------------------------------------------------------------------------

MatrixMul4x4F32b_Aavx2 proc

; 将矩阵 b 加载到 xmm0 - xmm3

vmovaps ymm0,ymmword ptr [r8]       ;xmm0 = 行 b[0][]

vextractf128 xmm1,ymm0,1            ;xmm1 = 行 b[1][]

vmovaps ymm2,ymmword ptr [r8+32]    ;xmm2 = 行 b[2][]

vextractf128 xmm3,ymm2,1            ;xmm3 = 行 b[3][]

; 计算矩阵乘积 c = a * b

Mat4x4MulCalcRowF32b_M 0             ;计算行 c[0][]

Mat4x4MulCalcRowF32b_M 16            ;计算行 c[1][]

Mat4x4MulCalcRowF32b_M 32            ;计算行 c[2][]

Mat4x4MulCalcRowF32b_M 48            ;计算行 c[3][]

vzeroupper

ret

MatrixMul4x4F32b_Aavx2 endp

end
```

清单 16-3 以名为 `Mat4x4MulCalcRowF32a_M` 的宏定义开头。该宏使用 FMA 指令计算 4×4 矩阵乘法中的一行。请注意，宏 `Mat4x4MulCalcRowF32a_M` 需要一个名为 `disp` 的参数。该参数对应矩阵 `a` 第 `i` 行的偏移量。宏 `Mat4x4MulCalcRowF32a_M` 生成的代码使用一系列 `vbroadcastss` 和 `vfmadd231ps` 指令来计算矩阵元素 `c[i][j:j+3]`。请注意，使用 `vmovaps xmmword ptr [rcx+disp],xmm4` 将每一行保存到矩阵 `c` 中。与源代码示例 Ch16_02 中的矩阵乘法函数不同，本示例中 4×4 矩阵的每一行都正确对齐到双四字边界。

在宏 `Mat4x4MulCalcRowF32a_M` 定义之后，是另一个名为 `Mat4x4MulCalcRowF32b_M` 的宏定义。该宏生成的代码与 `Mat4x4MulCalcRowF32a_M` 的不同之处在于，它使用不同的 `vmulps` 和 `vaddps` 指令，而不是单一的 `vfmadd231ps` 指令。此宏的目的是执行一个简单的性能实验，您很快就会看到。

清单 16-3 中宏定义之后是函数 `MatrixMul4x4F32a_Aavx2()` 的汇编语言代码，该函数计算两个 4×4 矩阵的乘积。该函数以 `vmovaps ymm0,ymmword ptr [r8]` 指令开头，该指令将矩阵 `b` 的第 0 行和第 1 行加载到寄存器 `YMM0` 中。随后的 `vextractf128 xmm1,ymm0,1` 指令将 `YMM0` 中的四个高阶单精度元素（矩阵 `b` 第 1 行）复制到寄存器 `XMM1`。执行此指令不会改变 `YMM0` 中的四个低阶单精度元素（即寄存器 `XMM0`），其中保存着矩阵 `b` 的第 0 行。然后使用类似的指令序列将矩阵 `b` 的第 2 行和第 3 行加载到寄存器 `XMM2` 和 `XMM3` 中。加载矩阵 `b` 后，函数 `MatrixMul4x4F32a_Aavx2()` 四次使用宏 `Mat4x4MulCalcRowF32a_M` 来计算矩阵乘积 `c = a * b`。请注意，每次使用宏 `Mat4x4MulCalcRowF32a_M` 时都使用不同的位移值，该值对应于矩阵 `a` 的行偏移量。

清单 16-3 中的最后一个函数名为 `MatrixMul4x4F32b_Aavx2()`。该函数与前一个函数几乎相同，但使用宏 `Mat4x4MulCalcRowF32b_M` 来执行 4×4 矩阵乘法。以下是源代码示例 Ch16_03 的结果：

```
Results for MatrixMul4x4F32

Matrix a

10.0          11.0          12.0          13.0

20.0          21.0          22.0          23.0

30.0          31.0          32.0          33.0

40.0          41.0          42.0          43.0

Matrix b

100.0         101.0         102.0         103.0

200.0         201.0         202.0         203.0

300.0         301.0         302.0         303.0

400.0         401.0         402.0         403.0

Matrix c1

12000.0       12046.0       12092.0       12138.0

22000.0       22086.0       22172.0       22258.0

32000.0       32126.0       32252.0       32378.0

42000.0       42166.0       42332.0       42498.0

Matrix c2

12000.0       12046.0       12092.0       12138.0

22000.0       22086.0       22172.0       22258.0

32000.0       32126.0       32252.0       32378.0

42000.0       42166.0       42332.0       42498.0

Matrix c3

12000.0       12046.0       12092.0       12138.0

22000.0       22086.0       22172.0       22258.0

32000.0       32126.0       32252.0       32378.0

42000.0       42166.0       42332.0       42498.0

Matrix compare passed

Running benchmark function MatrixMul4x4F32_bm - please wait

..................................................

Benchmark times save to file Ch16_03_MatrixMul4x4F32_bm_OXYGEN4.csv
```

### 表 16-2 矩阵乘法（4×4，单精度）执行时间（微秒），1,000,000 次乘法

| 函数名 | Intel Core i7-8700K | Intel Core i5-11600K |
| --- | --- | --- |
| `MatrixMul4x4F32_Cpp()` | 15344 | 14256 |
| `MatrixMul4x4F32a_Aavx2()` (FMA) | 3080 | 2468 |
| `MatrixMul4x4F32b_Aavx2()` (无 FMA) | 3468 | 2878 |
| `MatrixMul4x4F32_Iavx2()` | 3227 | 2734 |

表 16-2 显示了源代码示例 Ch16_03 的基准测试时间测量结果。该表的排列方式与之前的基准测试测量表不同，因为每个处理器有四个函数测量值。在表 16-2 中，函数 `MatrixMulF32_Iavx2()` 的测量值是从表 5-2 中复制的。请注意，函数 `MatrixMul4x4F32a_Aavx2()`（使用了 FMA 指令）和 `MatrixMul4x4F32b_Aavx2()`（使用了不同的乘法和加法指令）之间存在显著的性能提升。

### 矩阵（4 × 4）与向量乘法

源代码示例 Ch05_06 解释了如何使用 4 × 4 矩阵和 4 × 1 向量数组执行矩阵-向量乘法。清单 16-4 展示了示例 Ch16_04 的汇编语言源代码，该示例执行相同的矩阵-向量乘法。在查看清单 16-4 中的源代码之前，您可能需要再次查看图 5-5 中所示的公式以及清单 5-6 中 `Vec4x1_F32` 结构的定义，因为两者在本示例中都会再次用到。

```assembly
;-------------------------------------------------

;               Ch16_04_fasm.asm

;-------------------------------------------------
```

# `Mat4x4TransposeF32_M` 宏

## 描述

该宏用于转置一个由单精度浮点值组成的 4x4 矩阵。

### 输入/输出矩阵

```
;  输入矩阵                    输出矩阵
;  ---------------------------------------------------
;  xmm0    a3 a2 a1 a0             xmm0    d0 c0 b0 a0
;  xmm1    b3 b2 b1 b0             xmm1    d1 c1 b1 a1
;  xmm2    c3 c2 c1 c0             xmm2    d2 c2 b2 a2
;  xmm3    d3 d2 d1 d0             xmm3    d3 c3 b3 a3
```

- 临时寄存器：`xmm4`, `xmm5`

## 宏定义

```asm
Mat4x4TransposeF32_M macro
vunpcklps xmm4,xmm0,xmm1            ;xmm4 = b1 a1 b0 a0
vunpckhps xmm0,xmm0,xmm1            ;xmm0 = b3 a3 b2 a2
vunpcklps xmm5,xmm2,xmm3            ;xmm5 = d1 c1 d0 c0
vunpckhps xmm1,xmm2,xmm3            ;xmm1 = d3 c3 d2 c2
vmovlhps xmm2,xmm0,xmm1             ;xmm2 = d2 c2 b2 a2
vmovhlps xmm3,xmm1,xmm0             ;xmm3 = d3 c3 b3 a3
vmovlhps xmm0,xmm4,xmm5             ;xmm0 = d0 c0 b0 a0
vmovhlps xmm1,xmm5,xmm4             ;xmm1 = d1 c1 b1 a1
endm
```

---

# `MatVecMulF32_Aavx2` 过程

## 声明

```asm
extern "C" void MatVecMulF32_Aavx2(Vec4x1_F32* vec_b, const float* m,
  const Vec4x1_F32* vec_a, size_t num_vec);
```

## 实现

```asm
.code
MatVecMulF32_Aavx2 proc
; 验证参数
test r9,r9
jz Done                             ;如果 num_vec == 0 则跳转
test rcx,1fh
jnz Done                            ;如果 vec_b 未 32 字节对齐则跳转
test rdx,1fh
jnz Done                            ;如果 m 未 32 字节对齐则跳转
test r8,1fh
jnz Done                            ;如果 vec_a 未 32 字节对齐则跳转
; 初始化
mov rax,-16                         ;数组偏移量
vmovaps ymm0,ymmword ptr [rdx]      ;xmm0 = m 行 0
vextractf128 xmm1,ymm0,1            ;xmm1 = m 行 1
vmovaps ymm2,ymmword ptr [rdx+32]   ;xmm2 = m 行 2
vextractf128 xmm3,ymm2,1            ;xmm3 = m 行 3
; 转置 m
Mat4x4TransposeF32_M
; 计算矩阵-向量乘积
align 16
Loop1:  add rax,16
vbroadcastss xmm5,real4 ptr [r8+rax]    ;xmm5 = vec_a[i].W
vmulps xmm4,xmm0,xmm5                   ;xmm4  = m_T 行 0 * W 值
vbroadcastss xmm5,real4 ptr [r8+rax+4]  ;xmm5 = vec_a[i].X
vfmadd231ps xmm4,xmm1,xmm5              ;xmm4 += m_T 行 1 * X 值
vbroadcastss xmm5,real4 ptr [r8+rax+8]  ;xmm5 = vec_a[i].Y
vfmadd231ps xmm4,xmm2,xmm5              ;xmm4 += m_T 行 2 * Y 值
vbroadcastss xmm5,real4 ptr [r8+rax+12] ;xmm5 = vec_a[i].Z
vfmadd231ps xmm4,xmm3,xmm5              ;xmm4 += m_T 行 3 * Z 值
vmovaps xmmword ptr [rcx+rax],xmm4      ;保存 vec_b[i]
dec r9                                  ;num_vec -= 1
jnz Loop1                               ;重复直到完成
Done:   vzeroupper
ret
MatVecMulF32_Aavx2 endp
end
```

清单 16-4  
示例 Ch16_04

清单 16-4 以一个名为 `Mat4x4TransposeF32_M` 的宏的定义开始。该宏生成的代码用于计算 4 × 4 矩阵的转置。宏 `Mat4x4TransposeF32_M` 要求在使用前，将原始矩阵的第 0 行到第 3 行分别加载到寄存器 `XMM0` 到 `XMM3` 中。转置操作完成后，寄存器 `XMM0` 到 `XMM3` 将包含转置后的矩阵。请注意，宏 `Mat4x4TransposeF32_M` 包含使用寄存器 `XMM4` 和 `XMM5` 来保存中间结果的指令。

图 16-1 展示了用于计算矩阵转置的指令序列。这里使用的技术与示例 `Ch05_06` 中使用的技术一致。第一条指令 `vunpcklps xmm4,xmm0,xmm1`（解包并交错低打包单精度浮点值）将源操作数 `XMM0` 和 `XMM1` 的低阶单精度浮点元素交错排列，并将结果保存在寄存器 `XMM4` 中。接下来的指令 `vunpckhps xmm0,xmm0,xmm1`（解包并交错高打包单精度浮点值）将寄存器 `XMM0` 和 `XMM1` 的高阶元素交错排列。随后的指令对 `vunpcklps xmm5,xmm2,xmm3` 和 `vunpckhps xmm1,xmm2,xmm3` 使用第 2 行和第 3 行的元素执行相同的交错操作。

![图 16-1：使用 `vunpcklps`、`vunpckhps`、`vmovlhps` 和 `vmovhlps` 对 4 × 4 矩阵（单精度浮点）进行转置](img/519226_1_En_16_Fig1_HTML.png)

在交错指令之后是一系列 `vmovlhps`（将打包单精度浮点值从低位移动到高位）和 `vmovhlps`（将打包单精度浮点值从高位移动到低位）指令。执行 `vmovlhps xmm2,xmm0,xmm1` 指令会将 `XMM0` 的两个低阶单精度浮点元素（位 63:0）复制到寄存器 `XMM2` 的相同元素位置（位 63:0），如图 16-1 所示。该指令还会将 `XMM1` 的两个低阶元素（位 63:0）复制到 `XMM2` 的两个高阶元素位置（位 127:64）。执行 `vmovlhps xmm2,xmm0,xmm1` 指令后，寄存器 `XMM2` 包含转置矩阵的第 2 行。

下一条指令 `vmovhlps xmm3,xmm1,xmm0` 将 `XMM0` 的两个高阶元素（位 127:64）复制到寄存器 `XMM3` 的两个低阶元素位置（位 63:0）。执行此指令还会将寄存器 `XMM1` 的两个高阶元素（位 127:64）复制到寄存器 `XMM3` 的两个高阶元素位置（位 127:64），从而得到转置矩阵的第 3 行。随后的指令对 `vmovlhps xmm0,xmm4,xmm5` 和 `vmovhlps xmm1,xmm5,xmm4` 计算转置矩阵的第 0 行和第 1 行。

函数 `MatVecMulF32_Aavx2()` 以一系列指令开始，这些指令验证 `num_vec` 的大小以及各个参数指针的对齐情况。参数验证之后，使用指令 `vmovaps` 和 `vextractf128` 将矩阵 `m` 的行加载到寄存器 `XMM0` 到 `XMM3` 中。然后使用先前定义的宏 `Mat4x4TransposeF32_M` 计算矩阵 `m` 的转置。

`Loop1` 的每次迭代都以 `add rax,16` 指令开始，该指令更新寄存器 `RAX`，其中包含向量数组 `vec_a` 和 `vec_b` 的偏移量。下一条指令 `vbroadcastss xmm5,real4 ptr [r8+rax]` 将向量分量 `vec_a[i].W` 广播到寄存器 `XMM5` 的每个元素位置。随后是一条 `vmulps xmm4,xmm0,xmm5` 指令，该指令将转置矩阵的第 0 行（或原始矩阵的第 0 列）乘以 `vec_a[i].W`，如图 16-2 所示。

![图 16-2：使用 `vbroadcastss`、`vmulps` 和 `vfmadd231ps` 计算矩阵（4 × 4）与向量（4 × 1）的乘积](img/519226_1_En_16_Fig2_HTML.png)

`For` 循环 `Loop1` 以一系列 `vbroadcastss` 和 `vfmadd231ps` 指令结束，这些指令完成了矩阵-向量乘积的计算，如图 16-2 所示。`vmovaps xmmword ptr [rcx+rax],xmm4` 指令将计算出的向量保存到 `vec_b[i]` 中。请注意，数组 `vec_b` 中的每个 `Vec4x1_f32` 对象都按双四字边界对齐。以下是源代码示例 `Ch16_04` 的结果：

```
Results for MatrixVecMulF32

Test case #0

vec_b1:      304.0      564.0      824.0     1084.0

vec_b2:      304.0      564.0      824.0     1084.0

Test case #1

vec_b1:      764.0     1424.0     2084.0     2744.0

vec_b2:      764.0     1424.0     2084.0     2744.0

Test case #2

vec_b1:     1224.0     2284.0     3344.0     4404.0

vec_b2:     1224.0     2284.0     3344.0     4404.0

Test case #3

vec_b1:     1684.0     3144.0     4604.0     6064.0

vec_b2:     1684.0     3144.0     4604.0     6064.0

Test case #4

vec_b1:    11932.0    22452.0    32972.0    43492.0

vec_b2:    11932.0    22452.0    32972.0    43492.0

Test case #5

vec_b1:    17125.0    31705.0    46285.0    60865.0

vec_b2:    17125.0    31705.0    46285.0    60865.0

Test case #6

vec_b1:    12723.0    23873.0    35023.0    46173.0

vec_b2:    12723.0    23873.0    35023.0    46173.0

Test case #7

vec_b1:    15121.0    27871.0    40621.0    53371.0

vec_b2:    15121.0    27871.0    40621.0    53371.0

Test case #8

vec_b1:    13789.0    26039.0    38289.0    50539.0

vec_b2:    13789.0    26039.0    38289.0    50539.0

Test case #9

vec_b1:     9663.0    17873.0    26083.0    34293.0

vec_b2:     9663.0    17873.0    26083.0    34293.0

Running benchmark function MatrixVecMulF32_bm - please wait

Benchmark times save to file Ch16_04_MatrixVecMulF32_bm_OXYGEN4.csv
```

表 16-3 展示了源代码示例 `Ch16_04` 的一些基准测试时间测量结果。该表最右侧一列中函数 `MatVecMulF32_Iavx2()` 的测量数据来自表 5-3。这是另一个例子，说明同一算法的汇编语言实现和 C++ SIMD 实现的性能大致相同。

表 16-3：矩阵-向量（4 × 4，4 × 1）乘法执行时间（微秒），1,000,000 个向量

| CPU | `MatVecMulF32_Cpp()` | `MatVecMulF32_Aavx2()` | `MatVecMulF32_Iavx2()` |
| :--- | :--- | :--- | :--- |
| Intel Core i7-8700K | 5343 | 1555 | 1588 |
| Intel Core i5-11600K | 5084 | 1154 | 1155 |

## 信号处理

本章最后一个源代码示例名为 `Ch16_05`，演示了如何使用汇编语言实现一维离散卷积函数。清单 16-5 展示了示例 `Ch16_05` 的汇编语言源代码。在查看源代码之前，您可能需要回顾第 6 章中解释一维离散卷积数学原理的部分，以及清单 6-1 中的 C++ SIMD 源代码。在回顾这些解释时，请记住，一维离散卷积通常用于执行更高维度的离散卷积。

```assembly
;-------------------------------------------------
```

# Ch16_05_fasm.asm

---

## `Convolve1D_F32_Aavx2` 函数

```assembly
include

; extern "C" void Convolve1D_F32_Aavx2(float* y, const float* x, const float* kernel,
;   size_t num_pts, size_t kernel_size);
```

### 宏定义与常量

```assembly
NSE     equ     8                                   ;num_simd_elements
NSE2    equ     4                                   ;num_simd_elements2
```

### 函数入口与参数验证

```assembly
.code
Convolve1D_F32_Aavx2 proc frame
CreateFrame_M CV_,0,0,rbx,rsi,r12,r13,r14
EndProlog_M

; Validate arguments
mov r10,qword ptr [rbp+CV_OffsetStackArgs]  ;r10 = kernel_size (ks)
test r10,1
jz Done                                 ;jump if ks is even
cmp r10,3
jb Done                                 ;jump if ks = num_pts - ks2
```

### 主计算循环

```assembly
lea r12,[rax+NSE]                       ;r12 = i + NSE
cmp r12,rsi
jg @F                                   ;jump if i + NSE > num_pts - ks2
vxorps ymm0,ymm0,ymm0                   ;y[i:i+7] = 0
mov rbx,r14                             ;k = -ks2

; Calculate y[i:i+7]
align 16
Loop2a: mov r12,rax                             ;r12 = i
sub r12,rbx                             ;r12 = i - k
lea r13,[rbx+r11]                       ;r13 = k + ks2
vbroadcastss ymm2,real4 ptr [r8+r13*4]          ;ymm2 = kernel[k+ks2]
vfmadd231ps ymm0,ymm2,ymmword ptr [rdx+r12*4]   ;update y[i:i+7]
inc rbx                                 ;k += 1
cmp rbx,r11
jle Loop2a                              ;jump if k  num_pts - ks2

vxorps xmm0,xmm0,xmm0                   ;y[i:i+3] = 0
mov rbx,r14                             ;k = -ks2

; Calculate y[i:i+3]
align 16
Loop2b: mov r12,rax                             ;r12 = i
sub r12,rbx                             ;r12 = i - k
lea r13,[rbx+r11]                       ;r13 = k + ks2
vbroadcastss xmm2,real4 ptr [r8+r13*4]          ;xmm2 = kernel[k+ks2]
vfmadd231ps xmm0,xmm2,xmmword ptr [rdx+r12*4]   ;update y[i:i+3]
inc rbx                                 ;k += 1
cmp rbx,r11
jle Loop2b                              ;jump if k = num_pts - ks2

lea r11,[rax+KS2]                       ;j = i + KS2
lea r12,[rax+NSE]                       ;r12 = i + NSE
cmp r12,r10
jg @F                                   ;jump if i + NSE > num_pts - ks2

; Calculate y[i:i+7]
vmulps ymm6,ymm0,ymmword ptr [rdx+r11*4]            ;kernel[0] * x[j]
vfmadd231ps ymm6,ymm1,ymmword ptr [rdx+r11*4-4]     ;kernel[1] * x[j-1]
vfmadd231ps ymm6,ymm2,ymmword ptr [rdx+r11*4-8]     ;kernel[2] * x[j-2]
vfmadd231ps ymm6,ymm3,ymmword ptr [rdx+r11*4-12]    ;kernel[3] * x[j-3]
vfmadd231ps ymm6,ymm4,ymmword ptr [rdx+r11*4-16]    ;kernel[4] * x[j-4]
vmovups ymmword ptr [rcx+rax*4],ymm6                ;save y[i:i+7]
add rax,NSE                                         ;i += NSE
jmp Loop1

; Calculate y[i:i+3]
@@:     lea r12,[rax+NSE2]                      ;r12 = i + NSE2
cmp r12,r10
jg @F                                   ;jump if i + NSE2 > num_pts - ks2
vmulps xmm6,xmm0,xmmword ptr [rdx+r11*4]            ;kernel[0] * x[j]
vfmadd231ps xmm6,xmm1,xmmword ptr [rdx+r11*4-4]     ;kernel[1] * x[j-1]
vfmadd231ps xmm6,xmm2,xmmword ptr [rdx+r11*4-8]     ;kernel[2] * x[j-2]
vfmadd231ps xmm6,xmm3,xmmword ptr [rdx+r11*4-12]    ;kernel[3] * x[j-3]
vfmadd231ps xmm6,xmm4,xmmword ptr [rdx+r11*4-16]    ;kernel[4] * x[j-4]
vmovups xmmword ptr [rcx+rax*4],xmm6                ;save y[i:i+3]
add rax,NSE2                                        ;i += NSE2
jmp Loop1

; Calculate y[i]
@@:     vmulss xmm6,xmm0,real4 ptr [rdx+r11*4]              ;kernel[0] * x[j]
vfmadd231ss xmm6,xmm1,real4 ptr [rdx+r11*4-4]       ;kernel[1] * x[j-1]
vfmadd231ss xmm6,xmm2,real4 ptr [rdx+r11*4-8]       ;kernel[2] * x[j-2]
vfmadd231ss xmm6,xmm3,real4 ptr [rdx+r11*4-12]      ;kernel[3] * x[j-3]
vfmadd231ss xmm6,xmm4,real4 ptr [rdx+r11*4-16]      ;kernel[4] * x[j-4]
```

## 清单 16-5

示例 Ch16_05

```assembly
vmovss real4 ptr [rcx+rax*4],xmm6                   ;save y[i]

inc rax                                             ;i += 1

jmp Loop1

Done:   vzeroupper

RestoreXmmRegs_M xmm6

DeleteFrame_M r12

ret

Convolve1DKs5_F32_Aavx2 endp

end
```

与源代码示例 Ch06_01 类似，清单 16-5 中的代码包含两个一维离散卷积函数。第一个函数 `Convolve1D_F32_Aavx2()` 实现了一维离散卷积，其卷积核大小是大于或等于 3 的奇数整数。第二个函数 `Convolve1DKs5_F32_Aavx2` 也实现了一维离散卷积，但针对大小为 5 个元素的卷积核进行了优化。如第 6 章所述，现实世界的信号处理算法经常利用针对特定卷积核大小优化的卷积函数，因为这些函数通常比其可变大小的对应函数更快。在重复使用固定卷积核一维离散卷积的应用中，性能提升将迅速累积。

在其序言之后，函数 `Convolve1D_F32_Aavx2()` 验证参数 `kernel_size` 的值，以确保它是一个大于或等于 3 的奇数整数。下一个代码块包含函数初始化指令，这些指令将 `ks2` (`kernel_size / 2`) 加载到 `R11`，将 `num_pts – ks2` 加载到 `RSI`，并将 `-ks2` 加载到 `R14`。寄存器 `RAX` 也被加载了 `ks2`，并将用作 for 循环 `Loop1` 中的循环索引变量 `i`。

For 循环 `Loop1` 每次迭代开始时，都会有一个代码块，如果 `i >= num_pts - ks2` 为真，则终止该 for 循环。然后下一个代码块验证是否至少有八个 (`NSE`) 元素可用。在此检查之后，`Convolve1D_F32_Aavx2()` 使用 `vxorps ymm0,ymm0,ymm0` 将 `y_vals[i:i+7]` 初始化为零。随后的 `mov rbx,r14` 指令将 `-ks2` 加载到 `RBX` 中，该寄存器将用作 for 循环 `Loop2a` 中的索引变量 `k`。

For 循环 `Loop2a` 计算输出信号元素 `y[i:i+7]`。在每次迭代期间，`vbroadcastss ymm2,real4 ptr [r8+r13*4]` 指令将 `kernel[k+ks2]` 加载到 `YMM2` 的每个单精度浮点元素中。随后的 `vfmadd231ps ymm0,ymm2,ymmword ptr [rdx+r12*4]` 指令计算 `y_vals[i:i+7] += x[i-k:i-k+7] * kernel[k+ks2]`。这与源代码示例 Ch06_01 中使用的计算相同（参见图 6-6）。在计算 `y[i:i+7]` 之后，`vmovups ymmword ptr [rcx+rax*4],ymm0` 指令保存结果。此处不能使用 `vmovaps` 指令，因为输出信号元素 `y[i:i+7]` 可能未在 32 字节边界上对齐。

For 循环 `Loop2a` 继续执行，直到剩余待处理的元素少于 `NSE` 个。For 循环 `Loop2b` 计算输出信号元素 `y[i:i+3]`。请注意，此 for 循环中的代码与 `Loop2a` 中的代码几乎相同，主要区别在于使用 `XMM` 寄存器（保存 `NSE2` 或四个元素）而不是 `YMM` 寄存器来执行 FMA 运算。最后一个计算 for 循环 `Loop2c` 使用标量 FMA 运算处理任何剩余元素。仅当 `(num_pts – (ks2 * 2)) % NSE2` 不等于零时，此循环才会执行。

清单 16-5 中的第二个汇编语言函数名为 `Convolve1DKs5_F32_Aavx2()`。此函数实现了一个针对五个元素卷积核的一维离散卷积。在序言和参数验证代码块之后，`Convolve1DKs5_F32_Aavx2()` 使用五条 `vbroadcastss` 指令将 `kernel[0]`–`kernel[4]` 的打包版本分别加载到寄存器 `YMM0`–`YMM4` 中。For 循环 `Loop1` 中执行的计算与之前的函数相同。然而，重要的是要注意没有内部 for 循环。函数 `Convolve1DKs5_F32_Aavx2()` 可以使用显式的 `vmulps` 和 `vfmadd231ps` 指令序列，因为卷积核的大小固定为 5。

以下是源代码示例 Ch16_05 的结果：

```
Executing Convolve1D_F32()

Results saved to file Ch16_05_Convolve1D_F32_Results_OXYGEN4.csv

Running benchmark function Convolve1D_F32_bm - please wait

Benchmark times saved to file Ch16_05_Convolve1D_F32_bm_OXYGEN4.csv
```

表 16-4 显示了源代码示例 `Ch16_05` 的基准测试时间测量结果。这些测量使用了 1,000,000 个元素的输入信号和一个五个元素的卷积核。表 16-5 还显示了来自源代码示例 `Ch06_01` 的函数 `Convolve1D_F32_Iavx2()` 和 `Convolve1DKs5_F32_Iavx2()` 的基准测试时间测量结果（参见表 6-1）以作比较。请注意，在两个处理器上，五个元素卷积核一维离散卷积函数 `Convolve1DKs5_F32_Aavx2()` 的汇编语言实现都比其对应的 C++ SIMD 函数 `Convolve1DKs5_F32_Iavx2()` 稍快。

## 表 16-5 第 16 章的 X86 汇编语言指令总结

| 指令助记符 | 描述 |
| --- | --- |
| `vfmadd132p[d|s]` `vfmadd213p[d|s]` `vfmadd231p[d|s]` | 打包浮点融合乘加 |
| `vfmadd132s[d|s]` `vfmadd213s[d|s]` `vfmadd231s[d|s]` | 标量浮点融合乘加 |
| `vfmsub132p[d|s]` `vfmsub213p[d|s]` `vfmsub231p[d|s]` | 打包浮点融合乘减 |
| `vfmsub132s[d|s]` `vfmsub213s[d|s]` `vfmasub231s[d|s]` | 标量浮点融合乘减 |
| `vmaskmovp[d|s]` | 条件打包浮点加载/存储 |
| `vmovhlps` | 移动打包单精度浮点值（高到低） |
| `vmovlhps` | 移动打包单精度浮点值（低到高） |
| `vunpckhp[d|s]` | 解包并交错打包浮点值（高阶元素） |
| `vunpcklp[d|s]` | 解包并交错打包浮点值（低阶元素） |

## 表 16-4 一维离散卷积（单精度）执行时间（微秒）

| 函数名称 | Intel Core i7-8700K | Intel Core i5-11600K |
| --- | --- | --- |
| `Convolve1D_F32_Cpp()` | 3262 | 2259 |
| `Convolve1D_F32_Aavx2()` | 398 | 342 |
| `Convolve1D_F32_Iavx2()` | 411 | 325 |
| `Convolve1DKs5_F32_Aavx2()` | 229 | 199 |
| `Convolve1DKs5_F32_Iavx2()` | 278 | 221 |

## 总结

表 16-5 总结了本章介绍的 x86 汇编语言指令。该表还包含几个密切相关的指令。在继续下一章之前，请确保您理解表 16-5 中所示每条指令执行的计算或操作。

脚注 1

# 17. AVX-512 汇编语言编程：第一部分

在第 7 章和第 8 章中，你学习了如何使用 C++ SIMD 内联函数来利用 AVX-512 的计算资源。接下来的两章将解释如何使用 AVX-512 汇编语言指令来执行类似的操作。本章的重点是使用 512 位宽的打包整数操作数进行 AVX-512 SIMD 计算和操作。使用打包浮点操作数的 AVX-512 SIMD 计算和操作将在下一章中介绍。

如第 7 章所述，AVX-512 与其前身 AVX/AVX2 指令集扩展有些不同。从编程角度来看，许多 AVX-512 指令可以像使用对应的 AVX 或 AVX2 指令一样使用。然而，要充分发挥 AVX-512 的计算潜力，函数必须显式地利用其新颖的特性，你很快就会看到这一点。同样重要的是要记住，AVX-512 是一组相互关联但又不同的指令集扩展的集合。本章和下一章中的讨论及源代码示例均假设主机处理器支持以下 AVX-512 指令集扩展：`AVX512F`、`AVX512BW`、`AVX512DQ` 和 `AVX512VL`。主机操作系统也必须支持 AVX-512。有关本书未讨论的 AVX-512 指令集扩展的信息，你可以查阅附录 B 中列出的编程参考手册。

## 整数算术

在本节中，你将学习如何使用 AVX-512 指令，利用 512 位宽的 SIMD 操作数执行基本的整数算术运算。第一个源代码示例涵盖了简单的整数算术。第二个源代码示例说明了使用零掩码和合并掩码的简单整数算术。该示例还演示了如何使用 AVX-512 操作掩码寄存器。

### 基本操作

清单 17-1 展示了示例 `Ch17_01` 的汇编语言源代码。此示例是示例 `Ch15_01` 的修改版本，它解释了如何使用 AVX-512 指令和 512 位宽操作数执行基本的打包整数算术。源代码示例 `Ch17_01` 还重点介绍了 AVX/AVX2 与 AVX-512 之间存在的一些细微的汇编语言编程差异。

```
;-------------------------------------------------
;               Ch17_01_fasm.asm
;-------------------------------------------------
;--------------------------------------------------------------------------
; extern void MathI16_Aavx512(ZmmVal c[6], const ZmmVal* a, const ZmmVal* b);
;--------------------------------------------------------------------------
.code
MathI16_Aavx512 proc
    vmovdqa64 `zmm0`,zmmword ptr [rdx]        ;加载 a 值
    vmovdqa64 `zmm1`,zmmword ptr [r8]         ;加载 b 值
    vpaddw `zmm2`,`zmm0`,`zmm1`                   ;打包加法 - 环绕
    vmovdqa64 zmmword ptr [rcx],`zmm2`        ;保存结果
    vpaddsw `zmm2`,`zmm0`,`zmm1`                  ;打包加法 - 饱和
    vmovdqa64 zmmword ptr [rcx+64],`zmm2`     ;保存结果
    vpsubw `zmm2`,`zmm0`,`zmm1`                   ;打包减法 - 环绕
    vmovdqa64 zmmword ptr [rcx+128],`zmm2`    ;保存结果
    vpsubsw `zmm2`,`zmm0`,`zmm1`                  ;打包减法 - 饱和
    vmovdqa64 zmmword ptr [rcx+192],`zmm2`    ;保存结果
    vpminsw `zmm2`,`zmm0`,`zmm1`                  ;打包最小值
    vmovdqa64 zmmword ptr [rcx+256],`zmm2`    ;保存结果
    vpmaxsw `zmm2`,`zmm0`,`zmm1`                  ;打包最大值
    vmovdqa64 zmmword ptr [rcx+320],`zmm2`    ;保存结果
    vzeroupper                              ;清除高位 YMM/ZMM 位
    ret
MathI16_Aavx512 endp
;--------------------------------------------------------------------------
; extern void MathI64_Aavx512(ZmmVal c[6], const ZmmVal* a, const ZmmVal* b);
;--------------------------------------------------------------------------
MathI64_Aavx512 proc
    vmovdqa64 `zmm16`,zmmword ptr [rdx]       ;加载 a 值
    vmovdqa64 `zmm17`,zmmword ptr [r8]        ;加载 b 值
    vpaddq `zmm18`,`zmm16`,`zmm17`                ;打包四字加法
    vmovdqa64 zmmword ptr [rcx],`zmm18`       ;保存结果
    vpsubq `zmm18`,`zmm16`,`zmm17`                ;打包四字减法
    vmovdqa64 zmmword ptr [rcx+64],`zmm18`    ;保存结果
    vpmullq `zmm18`,`zmm16`,`zmm17`               ;打包四字乘法
    vmovdqa64 zmmword ptr [rcx+128],`zmm18`   ;保存乘积（低 64 位）
    vpsllvq `zmm18`,`zmm16`,`zmm17`               ;打包四字左移
```

# 清单 17-1

## 示例 Ch17_01

```
vmovdqa64 zmmword ptr [rcx+192],zmm18   ;保存结果

vpsravq zmm18,zmm16,zmm17               ;打包四字算术右移

vmovdqa64 zmmword ptr [rcx+256],zmm18   ;保存结果

vpabsq zmm18,zmm16                      ;打包四字绝对值（a 值）

vmovdqa64 zmmword ptr [rcx+320],zmm18   ;保存结果

ret                                     ;不需要 vzeroupper

MathI64_Aavx512 endp

end
```

清单 17-1 以名为 `MathI16_Aavx512()` 的函数的定义开始。该函数演示了如何使用多个 AVX-512 打包整数指令，这些指令使用 512 位宽的操作数和 16 位宽的元素。请注意，函数 `MathI16_Aavx512()` 需要三个 `ZmmVal` 类型的参数。这与第 7 章中介绍的 C++ 结构体相同（参见清单 7-1）。回想一下，结构体 `ZmmVal` 的声明使用了 C++ 的 `alignas(64)` 说明符，这意味着每个 `ZmmVal` 实例都正确地对齐在 64 字节边界上。

函数 `MathI16_Aavx512()` 的第一条指令 `vmovdqa64` `zmm0,zmmword ptr [rdx]` 从寄存器 RDX（参数值 `a`）指向的内存位置加载 512 位（64 字节）的打包整数数据到寄存器 ZMM0 中。与 AVX/AVX2 的打包整数移动指令 `vmovdqa` 和 `vmovdqu` 不同，AVX-512 的打包整数移动指令 `vmovdqa[32|64]`（移动对齐的打包整数值）和 `vmovdqu[8|16|32|64]`（移动未对齐的打包整数值）使用了大小后缀。这个后缀对于支持零掩码和合并掩码是必要的。你将在本章后面学习更多关于掩码操作的知识。当不使用零掩码和合并掩码时（如本例所示），函数可以使用 `vmovdqa[32|64]` 或 `vmovdqu[8|16|32|64]` 指令来执行 512 位宽操作数的打包整数加载或存储。这些指令也可以用于使用 128 位或 256 位宽的 SIMD 操作数执行打包整数加载或存储。

清单 17-1 中的下一条指令 `vmovdqa64` `zmm1,zmmword ptr [r8]` 将参数值 `b` 加载到寄存器 ZMM1 中。紧接着是一条 `vpaddw zmm2,zmm0,zmm1` 指令，该指令使用 16 位宽的整数元素执行打包整数加法。随后的 `vmovdqa64` `zmmword ptr [rcx],zmm2` 指令将计算出的和保存到 `c[0]`。下一条指令 `vpaddsw zmm2,zmm0,zmm1` 使用 16 位宽的元素和饱和算法执行打包整数加法。随后的 `vmovdqa64 zmmword ptr [rcx+64],zmm2` 指令将此结果保存到 `c[1]`。请注意，除了 ZMM 寄存器操作数之外，`MathI16_Aavx512()` 使用的指令 `vpaddw` 和 `vpaddsw` 与 AVX2 源代码示例 Ch15_01 中的用法完全相同。

`MathI16_Aavx512()` 中接下来的代码块演示了如何使用 `vpsubw`、`vpsubsw`、`vpminsw` 和 `vpmaxsw` 指令，这些指令使用 512 位宽的操作数和 16 位宽的整数元素。请注意，`vmovdqa64` 保存指令上的偏移量是 64 的整数倍，因为每个 ZMM 寄存器（以及 `ZmmVal` 实例）都是 64 字节宽。`MathI16_Aavx512()` 的倒数第二条指令是 `vzeroupper`。在修改 ZMM 寄存器的函数中正确使用此指令将在稍后解释。

### MathI64_Aavx512()

清单 17-1 中的下一个函数 `MathI64_Aavx512()` 演示了如何使用 AVX-512 指令执行使用打包四字元素的 SIMD 算术运算。请注意，在此示例中，寄存器 ZMM16、ZMM17 和 ZMM18 用于执行计算。根据 Visual C++ 调用约定，寄存器 ZMM16–ZMM31（及其对应的 XMM 和 YMM 寄存器）是易失性的，这意味着它们不需要由被调用函数保留。AVX-512 提供的额外 16 个 SIMD 寄存器使许多函数能够实现 SIMD 计算，而无需保留任何非易失性 SIMD 寄存器 XMM6–XMM15，从而实现了更快的执行时间。

函数 `MathI64_Aavx512()` 以指令对 `vmovdqa64` `zmm16,zmmword ptr [rdx]` 和 `vmovdqa64 zmm17,zmmword ptr [r8]` 开始执行，该指令对分别用参数值 `a` 和 `b` 加载寄存器 ZMM16 和 ZMM17。随后的 `vpaddq zmm18,zmm16,zmm17` 使用四字元素执行打包整数加法。下一条指令 `vmovdqa64 zmmword ptr [rcx],zmm18` 将计算出的四字和保存到 `c[0]`。`MathI64_Aavx512()` 中的其余指令使用四字元素执行其他打包整数运算，包括减法（`vpsubq`）、乘法（`vpmullq`）、逻辑左移（`vpsllvq`）、算术右移（`vpsravq`）和绝对值（`vpabsq`）。

你可能已经注意到，函数 `MathI64_Aavx512()` 在其 `ret` 指令之前没有使用 `vzeroupper` 指令。回顾第 14 章的讨论，每当处理器从执行 x86-AVX 指令过渡到执行 x86-SSE 指令时，执行 `vzeroupper`（或 `vzeroall`）指令可以防止潜在的性能延迟。在从任何修改了 YMM0–YMM15 寄存器高 128 位的函数返回之前，应始终使用 `vzeroupper` 指令。如果某个函数调用了另一个可能使用 x86-SSE 指令（例如 C++ 数学库函数）的函数，此规则同样适用。在支持 AVX-512 的处理器上，`vzeroupper` 的使用规则扩展到包括寄存器 ZMM0–ZMM15 的高 384 位。如果函数仅修改寄存器 YMM16–YMM31 或 ZMM16–ZMM31，则无需使用 `vzeroupper`。以下是源代码示例 Ch17_01 的结果：

```
Results for MathI16

i        a        b      add     adds      sub     subs       min     max

0       10      100      110      110      -90      -90       10      100

1       20      200      220      220     -180     -180       20      200

2       30      300      330      330     -270     -270       30      300

3       40      400      440      440     -360     -360       40      400

4       50      500      550      550     -450     -450       50      500

5       60      600      660      660     -540     -540       60      600

6       70      700      770      770     -630     -630       70      700

7       80      800      880      880     -720     -720       80      800

8     1000     -100      900      900     1100     1100     -100     1000

9     2000      200     2200     2200     1800     1800      200     2000

10     3000     -300     2700     2700     3300     3300     -300     3000

11     4000      400     4400     4400     3600     3600      400     4000

12     5000     -500     4500     4500     5500     5500     -500     5000

13     6000      600     6600     6600     5400     5400      600     6000
```

### 掩码操作

下一个源代码示例名为 `Ch17_02`，解释了如何使用 AVX-512 操作掩码寄存器执行零掩码和合并掩码。它还演示了如何使用打包四字整数和 512 位宽操作数实现 SIMD 三元运算。清单 17-2 展示了示例 `Ch17_02` 的汇编语言源代码。

**MathI64 测试结果**

| i    | a     | b    | add    | sub     | mul      | sll      | sra   | abs   |
| ---- | ----- | ---- | ------ | ------- | -------- | -------- | ----- | ----- |
| 0    | 64    | 4    | 68     | 60      | 256      | 1024     | 4     | 64    |
| 1    | 1024  | 5    | 1029   | 1019    | 5120     | 32768    | 32    | 1024  |
| 2    | -2048 | 2    | -2046  | -2050   | -4096    | -8192    | -512  | 2048  |
| 3    | 8192  | 5    | 8197   | 8187    | 40960    | 262144   | 256   | 8192  |
| 4    | -256  | 8    | -248   | -264    | -2048    | -65536   | -1    | 256   |
| 5    | 4096  | 7    | 4103   | 4089    | 28672    | 524288   | 32    | 4096  |
| 6    | 16    | 3    | 19     | 13      | 48       | 128      | 2     | 16    |
| 7    | 512   | 6    | 518    | 506     | 3072     | 32768    | 8     | 512   |

**掩码操作结果**

| i    | a     | b     | add    | sub     | mul      | sll      | sra   | abs   |
| ---- | ----- | ----- | ------ | ------- | -------- | -------- | ----- | ----- |
| 14   | 7000  | -700  | 6300   | 6300    | 7700     | 7700     | -700  | 7000  |
| 15   | 8000  | 800   | 8800   | 8800    | 7200     | 7200     | 800   | 8000  |
| 16   | -1000 | 100   | -900   | -900    | -1100    | -1100    | -1000 | 100   |
| 17   | -2000 | -200  | -2200  | -2200   | -1800    | -1800    | -2000 | -200  |
| 18   | 3000  | 303   | 3303   | 3303    | 2697     | 2697     | 303   | 3000  |
| 19   | 4000  | -400  | 3600   | 3600    | 4400     | 4400     | -400  | 4000  |
| 20   | -5000 | 500   | -4500  | -4500   | -5500    | -5500    | -5000 | 500   |
| 21   | -6000 | -600  | -6600  | -6600   | -5400    | -5400    | -6000 | -600  |
| 22   | -7000 | 700   | -6300  | -6300   | -7700    | -7700    | -7000 | 700   |
| 23   | -8000 | 800   | -7200  | -7200   | -8800    | -8800    | -8000 | 800   |
| 24   | 30000 | 3000  | -32536 | 32767   | 27000    | 27000    | 3000  | 30000 |
| 25   | 6000  | 32000 | -27536 | 32767   | -26000   | -26000   | 6000  | 32000 |
| 26   | -25000| -27000| 13536  | -32768  | 2000     | 2000     | -27000| -25000|
| 27   | 8000  | 28700 | -28836 | 32767   | -20700   | -20700   | 8000  | 28700 |
| 28   | 2000  | -31000| -29000 | -29000  | -32536   | 32767    | -31000| 2000  |
| 29   | 4000  | -30000| -26000 | -26000  | -31536   | 32767    | -30000| 4000  |
| 30   | -3000 | 32000 | 29000  | 29000   | 30536    | -32768   | -3000 | 32000 |
| 31   | -15000| 24000 | 9000   | 9000    | 26536    | -32768   | -15000| 24000 |

**Ch17_02_fasm.asm**
```asm
;-------------------------------------------------
;               Ch17_02_fasm.asm
;-------------------------------------------------
include include\asm_macros_x64.inc

;--------------------------------------------------------------------------
; void MaskOpI64a_Aavx512(ZmmVal c[5], uint8_t mask, const ZmmVal* a,
;   const ZmmVal* b);
;--------------------------------------------------------------------------
.code
MaskOpI64a_Aavx512 proc
    vmovdqa64 zmm0,zmmword ptr [r8]         ;加载 a 值
    vmovdqa64 zmm1,zmmword ptr [r9]         ;加载 b 值
    kmovb k1,edx                            ;k1 = 操作掩码

    vpaddq zmm2{k1}{z},zmm0,zmm1            ;掩码四字加法
    vmovdqa64 zmmword ptr [rcx],zmm2        ;保存结果

    vpsubq zmm2{k1}{z},zmm0,zmm1            ;掩码四字减法
    vmovdqa64 zmmword ptr [rcx+64],zmm2     ;保存结果

    vpmullq zmm2{k1}{z},zmm0,zmm1           ;掩码四字乘法
    vmovdqa64 zmmword ptr [rcx+128],zmm2    ;保存乘积（低 64 位）

    vpsllvq zmm2{k1}{z},zmm0,zmm1           ;掩码四字左移
    vmovdqa64 zmmword ptr [rcx+192],zmm2    ;保存结果

    vpsravq zmm2{k1}{z},zmm0,zmm1           ;掩码四字右移
    vmovdqa64 zmmword ptr [rcx+256],zmm2    ;保存结果

    vzeroupper
    ret
MaskOpI64a_Aavx512 endp

;--------------------------------------------------------------------------
; void MaskOpI64b_Aavx512(ZmmVal c[5], uint8_t mask, const ZmmVal* a,
;   const ZmmVal* b1, const ZmmVal* b2);
;--------------------------------------------------------------------------
MaskOpI64b_Aavx512 proc
    vmovdqa64 zmm0,zmmword ptr [r8]         ;加载 a 值
    vmovdqa64 zmm1,zmmword ptr [r9]         ;加载 b1 值
    mov rax,[rsp+40]                        ;rax = b2
    vmovdqa64 zmm2,zmmword ptr [rax]        ;加载 b2 值
    kmovb k1,edx                            ;k1 = 操作掩码

    vpaddq zmm0{k1},zmm1,zmm2               ;掩码四字加法
    vmovdqa64 zmmword ptr [rcx],zmm0        ;保存结果

    vpsubq zmm0{k1},zmm1,zmm2               ;掩码四字减法
    vmovdqa64 zmmword ptr [rcx+64],zmm0     ;保存结果

    vpmullq zmm0{k1},zmm1,zmm2              ;掩码四字乘法
    vmovdqa64 zmmword ptr [rcx+128],zmm0    ;保存乘积（低 64 位）

    vpsllvq zmm0{k1},zmm1,zmm2              ;掩码四字左移
    vmovdqa64 zmmword ptr [rcx+192],zmm0    ;保存结果

    vpsravq zmm0{k1},zmm1,zmm2              ;掩码四字右移
    vmovdqa64 zmmword ptr [rcx+256],zmm0    ;保存结果

    vzeroupper
    ret
MaskOpI64b_Aavx512 endp
```

```
vmovdqa64 zmmword ptr [rcx+64],zmm0     ;保存结果

vpmullq zmm0{k1},zmm1,zmm2              ;掩码四字乘法

vmovdqa64 zmmword ptr [rcx+128],zmm0    ;保存乘积（低 64 位）

vpsllvq zmm0{k1},zmm1,zmm2              ;掩码四字左移

vmovdqa64 zmmword ptr [rcx+192],zmm0    ;保存结果

vpsravq zmm0{k1},zmm1,zmm2              ;掩码四字右移

vmovdqa64 zmmword ptr [rcx+256],zmm0    ;保存结果

vzeroupper

ret

MaskOpI64b_Aavx512 endp

;--------------------------------------------------------------------------

; void MaskOpI64c_Aavx512(ZmmVal* c, const ZmmVal* a, int64_t x1, int64_t x2);

;--------------------------------------------------------------------------

MaskOpI64c_Aavx512 proc

vmovdqa64 zmm0,zmmword ptr [rdx]        ;加载 a 值

vpbroadcastq zmm1,r8                    ;将 x1 广播到 zmm1

vpbroadcastq zmm2,r9                    ;将 x2 广播到 zmm2

; c[i] = (a[i] >= x1) ? a[i] + x2 : a[i]

vpcmpq k1,zmm0,zmm1,CMP_GE              ;k1 = a >= b 掩码

vpaddq zmm0{k1},zmm0,zmm2               ;掩码四字加法

vmovdqa64 zmmword ptr [rcx],zmm0        ;保存结果

vzeroupper

ret

MaskOpI64c_Aavx512 endp

end
```

清单 17-2

示例 Ch17_02

## AVX-512 掩码操作详解

清单 17-2 中的第一个函数 `MaskOpI64a_Aavx512()` 以两条 `vmovdqa64` 指令开始执行，这两条指令分别将 `ZmmVal` 参数 `a` 和 `b` 加载到寄存器 `ZMM0` 和 `ZMM1` 中。下一条指令 `kmovb k1,edx`（从掩码寄存器移动和移动到掩码寄存器）将寄存器 `EDX`（参数值 `mask`）的低八位复制到操作掩码寄存器 `K1` 的低八位；寄存器 `K1` 的高位被设置为零。回顾第 10 章的讨论，AVX-512 包含八个名为 `K0`–`K7` 的操作掩码寄存器（见图 10-2）。大多数 AVX-512 指令可以与操作掩码寄存器一起使用，以执行零掩码或合并掩码。除了 `kmovb` 指令外，AVX-512 还包含其他指令，函数可以使用这些指令来执行操作掩码寄存器加法、按位逻辑运算和移位。这些指令列在章末的指令汇总表（表 17-2）中。

在继续讲解示例 `Ch17_02` 的代码之前，有必要再补充一些关于操作掩码寄存器及其指令助记符的内容。AVX-512 操作掩码寄存器的宽度是 64 位；然而，AVX-512 指令只会使用或修改执行操作所需的确切低位数量。高位要么被清零，要么被忽略。大多数操作掩码寄存器指令助记符的最后一个字母表示掩码值的大小（`b` = 字节，`w` = 字，`d` = 双字，`q` = 四字）。在当前示例中，函数 `MaskOpI64a_Aavx512()` 使用了 `kmovb` 指令，因为后续指令操作的是四字元素，并且每个 `ZMM` 寄存器可以容纳八个四字值，这意味着只需要八个操作掩码寄存器位。AVX-512 指令可以使用寄存器 `K1`–`K7` 来执行零掩码或合并掩码。不能为这些操作指定操作掩码寄存器 `K0`，因为 AVX-512 指令编码使用寄存器 `K0` 的编码模式来实现无条件处理。（`K0` 的一个省时用途是将全 1 加载到操作掩码寄存器中。指令 `kxnorw k1,k0,k0` 通常比 `kxnorw k1,k1,k1` 更快，尤其是在后续的收集或分散指令中使用 `K1` 时。）回到清单 17-2 中的代码，`kmovb k1,edx` 指令之后的第一条指令是 `vpaddq zmm2{k1}{z},zmm0,zmm1`。该指令对寄存器 `ZMM0` 和 `ZMM1` 中的四字元素执行条件加法。仅当操作掩码寄存器 `K1` 中对应的位位置被设置为 1 时，这些源操作数寄存器中的元素才会被求和。如果 `K1` 中对应的位位置被设置为 0，则目标寄存器 `ZMM2` 中的元素被设置为 0，如图 17-1 所示。请注意，`vpaddq` 指令中的操作掩码寄存器 `K1` 被花括号包围；这是必需的。`{z}` 操作数启用零掩码。使用带有操作掩码寄存器但不带 `{z}` 操作数的 AVX-512 指令会选择合并掩码，您很快就会看到。大多数 AVX-512 指令同时支持零掩码和合并掩码。

![img/519226_1_En_17_Fig1_HTML.png](img/519226_1_En_17_Fig1_HTML.png)

图 17-1

指令 `vpaddq zmm2{k1}{z},zmm0,zmm1` 的执行（零掩码）

在 `vpaddq` 指令之后是一条 `vmovdqa64 zmmword ptr [rcx],zmm0` 指令，它将 512 位宽的结果保存到 `c[0]`。需要注意的是，像 `vmovdqa64` 这样的 AVX-512 加载/存储指令也支持零掩码和合并掩码。函数 `MaskOpI64a_Aavx512()` 中的其余代码演示了如何使用打包四字元素和零掩码的其他 AVX-512 指令。

清单 17-2 中的下一个函数 `MaskOpI64b_Aavx512()` 演示了如何执行合并掩码操作。该函数中的第一个代码块包含一系列 `vmovdqa64` 指令，用于将参数值 `a`、`b1` 和 `b2` 分别加载到寄存器 `ZMM0`、`ZMM1` 和 `ZMM2` 中。随后是一条 `kmovb k1,edx` 指令，将参数值 `mask` 加载到操作掩码寄存器 `K1` 中。下一条指令 `vpaddq zmm0{k1},zmm1,zmm2` 对寄存器 `ZMM1` 和 `ZMM2` 中的四字元素执行条件加法。只有当操作掩码寄存器 `K1` 中对应的位被置为 1 时，`ZMM1` 和 `ZMM2` 的四字元素才会相加。如果该位被置为 0，则目标操作数 `ZMM0` 中的四字元素保持不变，如图 17-2 所示。与上一个函数类似，`MaskOpI64b_Aavx512()` 中的后续代码重点展示了使用打包四字元素和合并掩码的其他 AVX-512 指令。

![img/519226_1_En_17_Fig2_HTML.png](img/519226_1_En_17_Fig2_HTML.png)

图 17-2

指令 `vpaddq zmm0{k1},zmm1,zmm2` 的执行过程（合并掩码）

清单 17-2 中的最后一个函数名为 `MaskOpI64c_Aavx512()`。该函数说明了如何使用操作掩码寄存器实现 SIMD 三元运算符。该函数的第一条指令 `vmovdqa64 zmm0,zmmword ptr [rdx]` 将参数值 `a` 加载到寄存器 `ZMM0` 中。随后是一条 `vpbroadcastq zmm1,r8` 指令，将寄存器 `R8`（参数值 `x1`）中的四字值广播到 `ZMM1` 中的每个四字元素位置。与 AVX2 不同，AVX-512 的 `vpbroadcast[b|w|d|q]` 指令可以使用通用寄存器作为源操作数。接下来的 `vpbroadcastq zmm2,r9` 将 `ZMM2` 中的每个四字元素设置为寄存器 `R9`（参数值 `x2`）中的值。

下一个代码块包含实现 SIMD 三元表达式 `c[i] = (a[i] >= x1) ? a[i] + x2 : a[i]` 的指令。请注意，在此表达式中，括号内的索引表示 SIMD 四字元素位置。该代码块的第一条指令 `vpcmpq k1,zmm0,zmm1,CMP_GE`（将打包整数值比较为掩码）将寄存器 `ZMM0` 中的每个四字元素与寄存器 `ZMM1` 中的对应元素进行比较。如果指定的比较谓词 `CMP_GE` 为真，则操作掩码寄存器 `K1` 中对应的位被置为 1；否则，被置为 0。下一条指令 `vpaddq zmm0{k1},zmm0,zmm2` 对 `ZMM0` 和 `ZMM2` 中操作掩码寄存器 `K1` 对应位为 1 的对应四字元素求和。然后，该四字元素和结果被保存到 `ZMM0` 中，如图 17-3 所示。如果操作掩码寄存器 `K1` 中对应的位被置为 0，则 `ZMM0` 中的四字元素保持不变。

![img/519226_1_En_17_Fig3_HTML.png](img/519226_1_En_17_Fig3_HTML.png)

图 17-3

使用合并掩码执行 SIMD 三元操作

与 AVX 和 AVX2 相比，AVX-512 集成了独特的操作掩码寄存器，并支持零掩码和合并掩码，这为软件开发人员提供了极大的算法灵活性。本章后续部分以及第 18 章中，您将看到更多 AVX-512 掩码的示例。以下是源代码示例 `Ch17_02` 的结果：

```
Results for MaskOpI64a (mask = 0x7b)

i      a      b      add      sub      mul      sll      sra

0     64      4       68       60      256     1024        4

1   1024      5     1029     1019     5120    32768       32

2  -2048      2        0        0        0        0        0

3   8192      5     8197     8187    40960   262144      256

4   -256      8     -248     -264    -2048   -65536       -1

5   4096      7     4103     4089    28672   524288       32

6     16      3       19       13       48      128        2

7    512      6        0        0        0        0        0

Results for MaskOpI64b (mask = 0xb6)

i      a     b1     b2      add      sub      mul      sll      sra

0 111111     64      4   111111   111111   111111   111111   111111

1 222222   1024      5     1029     1019     5120    32768       32

2 333333  -2048      2    -2046    -2050    -4096    -8192     -512

3 444444   8192      5   444444   444444   444444   444444   444444
```

4 555555   -256      8     -248     -264    -2048   -65536       -1

5 666666   4096      7     4103     4089    28672   524288       32

6 777777     16      3   777777   777777   777777   777777   777777

7 888888    512      6      518      506     3072    32768        8

### Results for `MaskOpI64c` (`x1 = 0`, `x2 = 42`)

i        a        c

0     -100     -100

1      200      242

2      300      342

3     -400     -400

4     -500     -500

5      600      642

6      700      742

7     -800     -800

## 图像处理

在第 7 章中，您学习了如何使用 `AVX2` 和 `C++` SIMD 内联函数实现几种常见的图像处理技术。在本节中，您将学习如何使用 `AVX-512` 汇编语言指令编写其中一些相同的算法。第一个源代码示例重点介绍了一个通用的图像阈值处理函数，而第二个源代码示例则解释了如何计算灰度图像的基本统计信息。

### 图像阈值处理

回顾第 4 章的讨论，图像阈值处理是一种图像处理技术，它从灰度图像中创建一张掩码图像。该掩码图像标示出原始图像中哪些像素大于预设的或通过算法得出的强度阈值。其他关系运算符，如小于、等于和不等于，也可用于创建掩码图像。代码清单 17-3 展示了示例 `Ch17_03` 的汇编语言源代码。该示例是源代码示例 `Ch07_04` 的汇编语言对应版本，它使用 `AVX-512` 打包整数指令来实现一个通用的图像阈值处理函数。

```
;-------------------------------------------------
;               Ch17_03_fasm.asm
;-------------------------------------------------
include <Windows.h>
NSE     equ     64                              ;num_simd_elements
;--------------------------------------------------------------------------
; 宏 PixelCmp_M
;--------------------------------------------------------------------------
PixelCmp_M macro CmpOp
align 16
@@:     add rax,NSE                             ;i += NSE
        vmovdqa64 zmm2,zmmword ptr [rdx+rax]    ;加载 src[i:i+63]
        vpcmpub k1,zmm2,zmm1,CmpOp              ;使用 CmpOp 进行打包比较
        vmovdqu8 zmm3{k1}{z},zmm0               ;创建像素掩码
        vmovdqa64 zmmword ptr [rcx+rax],zmm3    ;保存 des[i:i+63]
        sub r8,NSE                              ;r8 -= NSE
        jnz @B                                  ;重复直到完成
        jmp Done
endm
;--------------------------------------------------------------------------
; extern void ComparePixels_Aavx512(uint8_t* des, const uint8_t* src, size_t num_pixels,
;   CmpOp cmp_op, uint8_t cmp_val);
;--------------------------------------------------------------------------
.code
ComparePixels_Aavx512 proc
; 验证参数
    mov eax,1                           ;加载错误返回码
    test r8,r8
    jz Done                             ;如果 num_pixels == 0 则跳转
    test r8,3fh
    jnz Done                            ;如果 num_pixels % 64 != 0 则跳转
    test rcx,3fh
    jnz Done                            ;如果 des 未 64 字节对齐则跳转
    test rdx,3fh
    jnz Done                            ;如果 src 未 64 字节对齐则跳转
    cmp r9,CmpOpTableCount
    jae Done                            ;如果 cmp_op 无效则跳转
; 初始化
    mov eax,0ffh
    vpbroadcastb zmm0,eax               ;zmm0 = 打包的 0xff
    vpbroadcastb zmm1,byte ptr [rsp+40] ;zmm1 = 打包的 cmp_val
    mov rax,-NSE                        ;i = -NSE
; 跳转到目标比较代码
    jmp [CmpOpTable+r9*8]               ;跳转到指定的比较代码块
; 使用宏 PixelCmp_M 的比较代码块
CmpEQ:  PixelCmp_M CMP_EQ
CmpNE:  PixelCmp_M CMP_NEQ
CmpLT:  PixelCmp_M CMP_LT
CmpLE:  PixelCmp_M CMP_LE
CmpGT:  PixelCmp_M CMP_GT
CmpGE:  PixelCmp_M CMP_GE
Done:   vzeroupper
        ret
; 下表中值的顺序必须与 Ch17_03.h 中定义的枚举 CmpOp 一致。
align 8
CmpOpTable equ $
        qword CmpEQ
        qword CmpNE
        qword CmpLT
        qword CmpLE
        qword CmpGT
        qword CmpGE
CmpOpTableCount equ ($ - CmpOpTable) / size qword
ComparePixels_Aavx512 endp
end
```

代码清单 17-3

示例 `Ch17_03`

在代码清单 17-3 的顶部附近，定义了一个名为 `PixelCmp_M` 的宏。该宏发出的指令实现了针对宏参数 `CmpOp` 所指定的比较谓词的一个阈值处理循环。支持的比较谓词定义在汇编语言头文件 `cmpequ.asmh` 中，包括 `CMP_EQ`、`CMP_NEQ`、`CMP_LT`、`CMP_LE`、`CMP_GT` 和 `CMP_GE`。宏 `PixelCmp_M` 的第一条指令 `add rax,NSE` 更新循环索引变量 `i`，使其指向源图像和掩码（目标）图像中的下一个 64 像素块。在此示例中，所有源图像和掩码图像的像素值都是 8 位无符号整数。下一条指令 `vmovdqa64 zmm2,zmmword ptr [rdx+rax]` 将像素值 `src[i:i+63]` 加载到寄存器 ZMM2 中。请注意，使用 `vmovdqa64` 指令意味着源图像 `src` 中的每个像素块必须在 64 字节边界上正确对齐。还应注意，使用 `vmovdqa64` 指令加载 8 位宽的元素是可以接受的，因为这里既没有使用零掩码也没有使用合并掩码（AVX-512 不包含 `vmovdqa8` 指令）。这对性能没有负面影响，因为 `vmovdqa64` 只是执行一次无条件的 512 位宽复制。

在 `vmovdqa64` 指令之后是 AVX-512 指令 `vpcmpub k1,zmm2,zmm1,CmpOp`（比较打包字节值到掩码）。该指令使用比较谓词 `CmpOp`，将 ZMM2 中的每个无符号字节元素与 ZMM1 中对应的元素位置进行比较。在使用宏 `PixelCmp_M` 之前，函数必须将所需的比较值广播到寄存器 ZMM1 的每个字节元素中，您很快就会看到这一点。执行 `vpcmpub` 会将操作掩码寄存器 K1 中的每个位设置为 1（比较谓词为真）或 0（比较谓词为假）。下一条指令 `vmovdqu8 zmm3{k1}{z},zmm0` 使用零掩码来创建所需的像素掩码，如图 17-4 所示。请注意，该图对宏参数 `CmpOp` 使用了比较谓词 `CMP_GE`。随后的 `vmovdqa64 zmmword ptr [rcx+rax],zmm3` 指令将计算出的像素掩码保存到 `des[i:i+63]`。宏 `PixelCmp_M` 中的其余指令用于完成 for 循环。

![](img/519226_1_En_17_Fig4_HTML.png)

图 17-4

使用 AVX-512 指令 `vpcmpub` 和 `vmovdqu8` 生成像素掩码

代码清单 17-3 中的下一个代码项是汇编语言函数 `ComparePixels_Aavx512()`。该函数使用宏 `PixelCmp_M` 和一个汇编语言跳转表来实现一个通用的图像阈值处理函数。函数 `ComparePixels_Aavx512()` 的执行始于一个验证 `num_pixels` 大小的代码块。请注意，在此示例中，`num_pixels` 必须是 64 的整数倍。下一个代码块包含验证像素缓冲区 `src` 和 `des` 是否在 64 字节边界上正确对齐的指令。最后的参数检查验证了 `cmp_op`。此检查很重要，因为 `ComparePixels_Aavx512()` 使用 `cmp_op` 作为跳转表的索引。为 `cmp_op` 使用无效值可能导致程序崩溃。在参数验证之后，`ComparePixels_Aavx512()` 使用指令对 `mov eax,0ffh` 和 `vpbroadcastb zmm0,eax` 将寄存器 ZMM0 中的每个字节元素设置为 `0xFF`。下一条指令 `vpbroadcastb zmm1,byte ptr [rsp+40]` 将 `cmp_val` 加载到 ZMM1 的每个字节元素中。

初始化完成后，`ComparePixels_Aavx512()` 会使用指令 `jmp [CmpOpTable+r9*8]`。执行该指令会将程序控制权转移到由 R9（`cmp_op`）中的值所指定的代码块。在清单 17-3 的末尾，有一个名为 `CmpOpTable` 的汇编语言跳转表。该表包含了 `ComparePixels_Aavx512()` 中使用宏 `PixelCmp_M` 来实现特定比较谓词循环的语句标签。需要注意的是，`CmpOpTable` 中四字值的顺序与 C++ 头文件 `Ch17_03.h` 中定义的枚举类型 `CmpOp` 相匹配。以下是源代码示例 Ch17_03 的结果：

```
Results for ComparePixels

Test #1

num_pixels: 4194304

cmp_op:     EQ

cmp_val:    197

Pixel masks are identical

Number of non-zero mask pixels = 16424

Test #2

num_pixels: 4194304

cmp_op:     NE

cmp_val:    222

Pixel masks are identical

Number of non-zero mask pixels = 4177927

Test #3

num_pixels: 4194304

cmp_op:     LT

cmp_val:    43

Pixel masks are identical

Number of non-zero mask pixels = 703652

Test #4

num_pixels: 4194304

cmp_op:     LE

cmp_val:    43

Pixel masks are identical

Number of non-zero mask pixels = 719787

Test #5

num_pixels: 4194304

cmp_op:     GT

cmp_val:    129

Pixel masks are identical

Number of non-zero mask pixels = 2065724

Test #6

num_pixels: 4194304

cmp_op:     GE

cmp_val:    222

Pixel masks are identical

Number of non-zero mask pixels = 556908
```

### 图像统计

清单 17-4 展示了示例 Ch17_04 的汇编语言源代码。该示例是示例 Ch07_05 的汇编语言对应版本，说明了如何计算灰度图像中像素的均值和标准差。为了让这个示例更有趣一些，统计计算函数仅使用位于两个阈值之间的像素值。在查看清单 17-4 中的源代码之前，你可能需要回顾一下第 7 章中为源代码示例 Ch07_05 定义的均值和标准差方程，因为本示例使用了相同的方程。

```assembly
;-------------------------------------------------
;               Ch17_04_fasm.asm
;-------------------------------------------------
include 
include 

; 图像统计结构体。必须与 Ch17_04.h 中定义的结构体匹配。
IS                  struct
PixelBuffer         qword ?
PixelMinVal         dword ?
PixelMaxVal         dword ?
NumPixels           qword ?
NumPixelsInRange    qword ?
PixelSum            qword ?
PixelSumSquares     qword ?
PixelMean           real8 ?
PixelStDev          real8 ?
IS                  ends

NSE     equ     64                              ;num_simd_elements

;--------------------------------------------------------------------------
; UpdateSumVars_M - 更新 pixel_sums (zmm16) 和 pixel_sum_sqs (zmm17)
;
; 注意：寄存器 zmm5 包含像素值 pb[i:i+63]。
;       寄存器 zmm18 用作临时寄存器。
;--------------------------------------------------------------------------
UpdateSumVars_M macro EI
vextracti64x2 xmm18,zmm5,EI         ;提取像素 pb[i+EI*16:i+EI*16+15]
vpmovzxbd zmm18,xmm18               ;提升为双字
```

```assembly
vpaddd zmm16,zmm16,zmm18            ;更新循环 pixel_sums
vpmulld zmm18,zmm18,zmm18
vpaddd zmm17,zmm17,zmm18            ;更新循环 pixel_sum_sqs
endm

;--------------------------------------------------------------------------

; UpdateQwords_M - 将 `ZmmSrc` 中的双字元素加到 `ZmmDes` 的四字元素中
;--------------------------------------------------------------------------

UpdateQwords_M macro ZmmDes,ZmmSrc,ZmmTmp
YmmSrcSuffix SUBSTR ,2
YmmSrc CATSTR ,YmmSrcSuffix
YmmTmpSuffix SUBSTR ,2
YmmTmp CATSTR ,YmmTmpSuffix
vextracti32x8 YmmTmp,ZmmSrc,1       ;提取 `ZmmSrc` 双字 8:15
vpaddd YmmTmp,YmmTmp,YmmSrc         ;将 `ZmmSrc` 双字 8:15 与 0:7 相加
vpmovzxdq ZmmTmp,YmmTmp             ;提升为四字
vpaddq ZmmDes,ZmmDes,ZmmTmp         ;更新 `ZmmDes` 四字 0:7
endm

;--------------------------------------------------------------------------

; SumQwords_M  - 对 `ZmmSrc` 中的四字元素求和
;
; 注意：下面的宏代码使用 `ymm29` 和 `xmm30` 作为临时寄存器。
;--------------------------------------------------------------------------

SumQwords_M macro GprDes,GprTmp,ZmmSrc
YmmSrcSuffix SUBSTR ,2
YmmSrc CATSTR ,YmmSrcSuffix
vextracti64x4 ymm29,ZmmSrc,1        ;`ymm29` = `ZmmSrc` 四字元素 4:7
vpaddq ymm29,ymm29,YmmSrc           ;对 `ZmmSrc` 四字 4:7 和 0:3 求和
vextracti64x2 xmm30,ymm29,1         ;`xmm30` = `ymm29` 四字 2:3
vpaddq xmm30,xmm30,xmm32            ;对 `ymm29` 四字 2:3 和 0:1 求和
vpextrq GprTmp,xmm30,0              ;提取 `xmm30` 四字 0
vpextrq GprDes,xmm30,1              ;提取 `xmm30` 四字 1
add GprDes,GprTmp                   ;`GprDes` = 标量四字和
endm

;--------------------------------------------------------------------------

; `extern "C" void CalcImageStats_Aavx512(ImageStats& im_stats);`
;--------------------------------------------------------------------------

extern CheckArgs:proc
.code
CalcImageStats_Aavx512 proc frame
CreateFrame_M CIS_,0,0
EndProlog_M
; 验证 `im_stats` 中的值
mov qword ptr [rbp+CIS_OffsetHomeRCX],rcx   ;保存 `im_stats` 指针
sub rsp,32                          ;为 `CheckArgs` 分配主场区域
call CheckArgs                      ;验证 `im_stats` 中的值
or eax,eax
jz Done                             ;如果 `CheckArgs` 失败则跳转
mov rcx,qword ptr [rbp+CIS_OffsetHomeRCX]   ;`rcx` = `im_stats`
; 初始化
mov rdx,qword ptr [rcx+IS.PixelBuffer]  ;`rdx` = pb
mov r8,qword ptr [rcx+IS.NumPixels]     ;`r8` = num_pixels
vpbroadcastb zmm0,byte ptr [rcx+IS.PixelMinVal]   ;pixel_min_vals
vpbroadcastb zmm1,byte ptr [rcx+IS.PixelMaxVal]   ;pixel_max_vals
vpxorq zmm2,zmm2,zmm2               ;`zmm2` = pixel_sums (8 个四字)
vpxorq zmm3,zmm3,zmm3               ;`zmm3` = pixel_sum_sqs (8 个四字)
xor r9,r9                           ;`r9` = num_pixels_in_range
mov rax,rdx                         ;`rax` = pixel_buffer
add rax,r8                          ;`rax` = pixel_buffer + num_pixels
; 下面代码中使用的寄存器
;   `rax`     pixel_buffer+num_pixels     `zmm0`    pixel_min_vals
;   `rcx`     im_stats                    `zmm1`    pixel_max_vals
;   `rdx`     pixel_buffer                `zmm2`    pixel_sums (8 个四字)
;   `r8`      num_pixels                  `zmm3`    pixel_sum_sqs (8 个四字)
;   `r9`      num_pixels_in_range         `zmm4`    像素值
;   `r10`     临时寄存器                  `zmm5`    范围内的像素值（或零）
;   `r11`     临时寄存器                  `zmm16` - `zmm18` 临时寄存器
; 加载下一个 64 像素块，计算范围内的像素
align 16
Loop1:  vmovdqa64 zmm4,zmmword ptr [rdx]    ;加载 pb[i:i+63]
vpcmpub k1,zmm4,zmm0,CMP_GE         ;`k1` = 大于等于 PixelMinVal 的像素掩码
vpcmpub k2,zmm4,zmm1,CMP_LE         ;`k2` = 小于等于 PixelMaxVal 的像素掩码
kandq k3,k1,k2                      ;`k3` = 范围内像素的掩码
vmovdqu8 zmm5{k3}{z},zmm4           ;`zmm5` = 范围内的像素（或零）
kmovq r10,k3                        ;`r10` = 范围内掩码
popcnt r10,r10                      ;`r10` = 范围内像素数量
add r9,r10                          ;更新 num_pixels_in_range
; 更新 pixel_sums 和 pixel_sums_sqs
vpxord zmm16,zmm16,zmm16            ;循环 pixel_sums (16 个双字)
vpxord zmm17,zmm17,zmm17            ;循环 pixel_sum_sqs (16 个双字)
UpdateSumVars_M 0                   ;处理 pb[i:i+15]
UpdateSumVars_M 1                   ;处理 pb[i+16:i+31]
UpdateSumVars_M 2                   ;处理 pb[i+32:i+47]
UpdateSumVars_M 3                   ;处理 pb[i+48:i+63]
```

## 清单 17-4

```
UpdateQwords_M `zmm2`,`zmm16`,`zmm30`     ;更新 `pixel_sums`

UpdateQwords_M `zmm3`,`zmm17`,`zmm31`     ;更新 `pixel_sum_sqs`

add `rdx`,`NSE`                         ;`pb += NSE`

cmp `rdx`,`rax`                         ;还有更多像素吗？

jb `Loop1`                            ;如果是则跳转

; 计算最终图像统计量

SumQwords_M `r10`,`rax`,`zmm2`            ;`r10 = pixel_sum`

SumQwords_M `r11`,`rax`,`zmm3`            ;`r11 = pixel_sum_sqs`

mov qword ptr [`rcx+IS.NumPixelsInRange`],`r9`  ;保存 `num_pixels_in_range`

mov qword ptr [`rcx+IS.PixelSum`],`r10`         ;保存 `pixel_sum`

mov qword ptr [`rcx+IS.PixelSumSquares`],`r11`  ;保存 `pixel_sum_sqs`

vcvtusi2sd `xmm16`,`xmm16`,`r9`           ;`num_pixels_in_range` 作为 F64

dec `r9`                              ;`r9 = num_pixels_in_range - 1`

vcvtusi2sd `xmm17`,`xmm16`,`r9`           ;`num_pixels_in_range - 1` 作为 F64

vcvtusi2sd `xmm18`,`xmm18`,`r10`          ;`pixel_sum` 作为 F64

vcvtusi2sd `xmm19`,`xmm19`,`r11`          ;`pixel_sum_sqs` 作为 F64

vmulsd `xmm0`,`xmm16`,`xmm19`             ;`num_pixels_in_range * pixel_sum_sqs`

vmulsd `xmm1`,`xmm18`,`xmm18`             ;`pixel_sum * pixel_sum`

vsubsd `xmm2`,`xmm0`,`xmm1`               ;方差分子

vmulsd `xmm3`,`xmm16`,`xmm17`             ;方差分母

vdivsd `xmm4`,`xmm2`,`xmm3`               ;方差

vdivsd `xmm0`,`xmm18`,`xmm16`                     ;计算均值

vmovsd real8 ptr [`rcx+IS.PixelMean`],`xmm0`    ;保存均值

vsqrtsd `xmm1`,`xmm1`,`xmm4`                      ;计算标准差

vmovsd real8 ptr [`rcx+IS.PixelStDev`],`xmm1`   ;保存标准差

`Done`:   `vzeroupper`

DeleteFrame_M

ret

CalcImageStats_Aavx512 endp

end
```

示例 `Ch17_04`

# 清单 17-4 汇编语言结构体与宏定义

清单 17-4 以定义名为 `IS` 的汇编语言结构体开头。该结构体包含了汇编语言函数 `CalcImageStats_Aavx512()` 与其调用者之间交换的数据。

在结构体 `IS` 的声明之后是三个宏定义。

## 宏 UpdateSumVars_M

第一个宏 `UpdateSumVars_M` 会生成代码，用于在 `CalcImageStats_Aavx512()` 的 `Loop1` 执行期间更新 `pixel_sums` 和 `pixel_sum_sqs`。请注意，宏 `UpdateSumVars_M` 需要一个名为 `EI` 的参数。该参数指定了 `UpdateSumVars_M` 应处理的 16 像素块。

`UpdateSumVars_M` 的第一条指令 `vextracti64x2 xmm18,zmm5,EI`（提取打包整数值）将 128 位整数数据从 ZMM5 复制到寄存器 XMM18。更具体地说，该指令的执行从寄存器 ZMM5 中提取像素值 `pb[i+EI*16:i+EI*16+15]`，并将其保存到 XMM18 中。

下一条指令 `vpmovzxbd zmm18,xmm18` 将像素值从字节零扩展为双字，这有助于在更新 `pixel_sums` 和 `pixel_sum_sqs` 时进行双字算术运算。随后的三条指令 `vpaddd zmm16,zmm16,zmm18`、`vpmulld zmm18,zmm18,zmm18` 和 `vpaddd zmm17,zmm17,zmm18` 更新了 `pixel_sums`（ZMM16）和 `pixel_sum_sqs`（ZMM17）。

## 宏 UpdateQwords_M

下一个宏 `UpdateQwords_M` 将 `ZmmSrc` 中的双字值加到 `ZmmDes` 中的四字值上。

该宏以 `vextracti32x8 YmmTmp,ZmmSrc,1` 指令开始，该指令从 `ZmmSrc` 中提取八个高阶双字，并将其保存到寄存器 `YmmTmp` 中。下一条宏指令 `vpaddd YmmTmp,YmmTmp,YmmSrc` 将 `YmmTmp`（`ZmmSrc` 的双字 8:15）和 `YmmSrc`（`ZmmSrc` 的双字 0:7）的双字元素相加。

随后的一对指令 `vpmovzxdq ZmmTmp,YmmTmp` 和 `vpaddq ZmmDes,ZmmDes,ZmmTmp` 将 `YmmTmp` 的双字元素大小提升为四字，然后将这些值加到 `ZmmDes` 的四字元素上。

## 宏 SumQwords_M

清单 17-4 中的最后一个宏 `SumQwords_M` 将参数 `ZmmSrc` 的四字元素归约为一个标量值，并将此结果保存到通用寄存器 `Gpr` 中。

该宏以 `vextracti64x4 ymm29,ZmmSrc,1` 指令开始，该指令从 `ZmmSrc` 中提取四个高阶四字，并将这些值保存到 YMM29 中（宏 `SumQwords_M` 使用 YMM29 作为临时寄存器）。下一条指令 `vpaddq ymm29,ymm29,YmmSrc` 将刚提取的四字元素与 `YmmSrc` 中的四个四字（即 `ZmmSrc` 的四个低阶四字）相加。

随后的一对指令 `vextracti64x2 xmm30,ymm29,1` 和 `vpaddq xmm30,xmm30,xmm29` 将四字数量减少到两个。`SumQwords_M` 的最后三条指令 `vpextrq GprTmp,xmm30,0`、`vpextrq GprDes,xmm30,1` 和 `add GprDes,GprTmp` 计算出最终的标量四字和。

## 函数 CalcImageStats_Aavx512 执行流程

函数 `CalcImageStats_Aavx512()` 以一个验证 `im_stats` 中值的代码块开始执行。

在此函数中，参数验证是使用 C++ 函数 `CheckArgs()` 执行的，这主要是为了演示目的。在包含同一计算函数的 C++ 和 x86-AVX 汇编语言实现的程序中，使用 C++ 函数执行运行时参数验证通常很方便。

请注意，在调用 `CheckArgs()` 之前，`CalcImageStats_Aavx512()` 将寄存器 RCX（`im_stats`）保存到其在栈上的 home 区域。保存该寄存器的原因是 RCX 是一个易失性寄存器，`CheckArgs()` 可能会修改它。在调用 `CheckArgs()` 之后出现的 `mov rcx,qword ptr [rbp+CIS_OffsetHomeRCX]` 指令将参数值 `im_stats` 重新加载到 RCX 中。

参数验证之后是一个执行 `Loop1` 所需初始化的代码块。

请注意，字节元素寄存器 ZMM0 和 ZMM1 分别被加载了 `IS.PixelMinVal` 和 `IS.PixelMaxVal`。随后的 `vpxorq zmm2,zmm2,zmm2` 指令将 ZMM2（`pixel_sums`）的每个四字元素初始化为零。与 AVX 和 AVX2 不同，AVX-512 的按位逻辑指令在助记符中包含一个大小后缀字母。随后的 `vpxorq zmm3,zmm3,zmm3` 指令将 `pixel_sum_sqs` 中的每个四字元素初始化为零。

`Loop1` 的每次迭代都以 `vmovdqa64 zmm4,zmmword ptr [rdx]` 开始，该指令将像素值 `pb[i:i+63]` 加载到寄存器 ZMM4 中。

下一条指令 `vpcmpub k1,zmm4,zmm0,CMP_GE` 将操作掩码寄存器加载为一个掩码，该掩码对应 ZMM4 中所有值大于或等于 `PixelMinVal` 的像素。接着是 `vpcmpub k2,zmm4,zmm1,CMP_LE`，它将 K2 加载为一个掩码，该掩码对应 ZMM4 中所有值小于或等于 `PixelMaxVal` 的像素。

下一条指令 `kandq k3,k1,k2`（按位逻辑与掩码）对操作掩码寄存器 K1 和 K2 执行按位逻辑与运算。此操作的结果是一个四字掩码，对应所有值介于 `PixelMinVal` 和 `PixelMaxVal` 之间的像素。

随后的 `vmovdqu8 zmm5{k3}{z},zmm4` 指令将 ZMM5 的每个字节元素加载为原始像素值（像素在范围内）或零（像素超出范围）。在 `vmovdqu8` 指令之后是指令三元组 `kmovq r10,k3`、`popcnt r10,r10`、`add r9,r10`，该三元组更新 `num_pixels_in_range`（R9）。

在确定范围内像素之后，`CalcImageStats_Aavx512()` 更新 `pixel_sums` 和 `pixel_sum_sqs`。

执行此操作的代码块以指令对 `vpxord zmm16,zmm16,zmm16` 和 `vpxord zmm17,zmm17,zmm17` 开始。这些指令将寄存器 ZMM16 和 ZMM17 初始化为保存中间双字结果。

接下来是一系列 `UpdateSumVars_M` 的使用，它们使用当前 `Loop1` 迭代的范围内像素值更新 ZMM16（`pixel_sums`）和 ZMM17（`pixel_sum_sqs`）。然后，下一个操作 `UpdateQwords_M zmm2,zmm16,zmm30` 和 `UpdateQwords_M zmm3,zmm17,zmm31` 使用刚计算出的中间结果来更新 ZMM2（`pixel_sums`）和 ZMM3（`pixel_sum_sqs`）中的四字值。

在 for 循环 `Loop1` 完成后，`CalcImageStats_Aavx512()` 两次使用宏 `SumQwords_M` 将打包的四字变量 `pixel_sum` 和 `pixel_sum_sqs` 归约为标量值。

在此归约之后，使用标量双精度浮点运算来计算最终的像素均值和标准差。请注意，标量代码使用了 AVX-512 指令 `vcvtusi2sd`（将无符号整数转换为标量双精度浮点值）。

以下是源代码示例 Ch17_04 的结果：

```
Results for CalcImageStats

image_fn:             ../../Data/ImageB.png

num_pixels:           2457600

c_PixelMinVal:        40

c_PixelMaxVal:        230

m_NumPixelsInRange:   2039471      | 2039471

m_PixelSum:           252932299    | 252932299

m_PixelSumSquares:    37534652095  | 37534652095

m_PixelMean:          124.018581   | 124.018581

m_PixelStDev:         54.986406    | 54.986406

Running benchmark function CalcImageStats_bm - please wait

Benchmark times save to file Ch17_04_CalcImageStats_bm_LITHIUM.csv
```

表 17-1 显示了源代码示例 `Ch17_04` 的一些基准测试时间测量结果。该表最右侧一列显示了来自表 7-3 的函数 `CalcImageStats_Iavx512()` 的测量结果。请注意，汇编语言函数 `CalcImageStats_Aavx512()` 比其 C++ SIMD 对应函数 `CalcImageStats_Iavx512()` 稍快一些。

表 17-1

使用 `ImageB.png` 的图像统计执行时间（微秒）

| CPU | `CalcImageStats_Cpp()` | `CalcImageStats_Aavx512()` | `CalcImageStats_Iavx512()` |
| --- | --- | --- | --- |
| Intel Core i5-11600K | 3188 | 187 | 201 |

## 摘要

表 17-2 总结了本章介绍的 x86 汇编语言指令。该表还包含了密切相关的指令。在继续学习下一章之前，请确保你理解了表 17-2 中每条指令所执行的计算或操作。

表 17-2

第 17 章的 x86 汇编语言指令汇总

| 指令助记符 | 描述 |
| --- | --- |
| `kadd[b\|w\|d\|q]` | Opmask 寄存器加法 |
| `kand[b\|w\|d\|q]` | Opmask 寄存器按位逻辑与 |
| `kandn[b\|w\|d\|q]` | Opmask 寄存器按位逻辑与非 |
| `kmov[b\|w\|d\|q]` | Opmask 寄存器移动 |
| `knot[b\|w\|d\|q]` | Opmask 寄存器按位逻辑非 |
| `kor[b\|w\|d\|q]` | Opmask 寄存器按位逻辑或 |
| `kortest[b\|w\|d\|q]` | Opmask 寄存器按位逻辑或测试（设置 `RFLAGS.ZF` 和 `RFLAGS.CF`） |
| `kshiftl[b\|w\|d\|q]` | Opmask 寄存器逻辑左移 |
| `kshiftr[b\|w\|d\|q]` | Opmask 寄存器逻辑右移 |
| `ktest[b\|w\|d\|q]` | Opmask 寄存器按位逻辑与/与非测试（设置 `RFLAGS.ZF` 和 `RFLAGS.CF`） |
| `kunpck[bw\|wd\|dq]` | Opmask 寄存器解包 |
| `kxnor[b\|w\|d\|q]` | Opmask 寄存器按位逻辑同或 |
| `kxor[b\|w\|d\|q]` | Opmask 寄存器按位逻辑异或 |
| `vcvtusi2s[d\|s]` | 将无符号整数转换为浮点数 |
| `vextracti[32x4\|32x8]` | 提取打包的双字元素 |
| `vextracti[64x2\|64x4]` | 提取打包的四字元素 |
| `vmovdqa[32\|64]` | 移动打包的整数数据（对齐） |
| `vmovdqu[8\|16\|32\|64]` | 移动打包的整数数据（未对齐） |
| `vpand[d\|q]` | 打包整数按位逻辑与 |
| `vpandn[d\|q]` | 打包整数按位逻辑与非 |
| `vpcmp[b\|w\|d\|q]` | 打包有符号整数比较 |
| `vpcmpu[b\|w\|d\|q]` | 打包无符号整数比较 |
| `vpor[d\|q]` | 打包整数按位逻辑或 |
| `vpxor[d\|q]` | 打包整数按位逻辑异或 |

# 18. AVX-512 汇编语言编程：第 2 部分

在第 5、6 和 8 章中，你学习了如何使用 C++ SIMD 内联函数编写各种浮点数组和矩阵计算函数。在本章中，你将学习如何使用 x86 汇编语言和 AVX-512 指令编写类似的函数。第一部分包含源代码示例，演示了使用 512 位宽操作数的打包浮点运算。第二部分重点介绍如何使用 AVX-512 指令编写执行浮点矩阵计算的函数。本章最后以一个源代码示例结束，该示例重点介绍了在一维离散卷积函数中使用 AVX-512 指令。

## 浮点运算

在本节中，你将学习如何使用 AVX-512 指令和 512 位宽的 SIMD 操作数执行基本的打包浮点运算。第一个源代码示例涵盖了基本的单精度和双精度浮点运算。第二个源代码示例说明了如何执行打包浮点比较操作。

### 基本运算

本章的第一个源代码示例名为 `Ch18_01`，演示了使用 AVX-512 的打包浮点运算。它还解释了 AVX-512 独有的其他特性，包括指令级舍入控制和广播操作。清单 18-1 显示了示例 `Ch18_01` 的源代码。

```asm
;-------------------------------------------------

;               Ch18_01_fasm.asm

;-------------------------------------------------

.const

r8_AbsMask  qword 07fffffffffffffffh

r4_AbsMask  dword 07fffffffh

;--------------------------------------------------------------------------

; extern "C" void PackedMathF32_Aavx512(ZmmVal c[9], const ZmmVal* a,

;   const ZmmVal* b);

;--------------------------------------------------------------------------

.code

PackedMathF32_Aavx512 proc

vmovaps zmm0,zmmword ptr [rdx]      ;zmm0 = a

vmovaps zmm1,zmmword ptr [r8]       ;zmm1 = b

vaddps zmm2,zmm0,zmm1               ;SPFP 加法

vmovaps zmmword ptr[rcx],zmm2

vaddps zmm2,zmm0,zmm1{rd-sae}       ;SPFP 加法（向下舍入到负无穷）

vmovaps zmmword ptr[rcx+64],zmm2

vsubps zmm2,zmm0,zmm1               ;SPFP 减法

vmovaps zmmword ptr[rcx+128],zmm2

vmulps zmm2,zmm0,zmm1               ;SPFP 乘法

vmovaps zmmword ptr[rcx+192],zmm2

vdivps zmm2,zmm0,zmm1               ;SPFP 除法

vmovaps zmmword ptr[rcx+256],zmm2

vminps zmm2,zmm0,zmm1               ;SPFP 最小值

vmovaps zmmword ptr[rcx+320],zmm2

vmaxps zmm2,zmm0,zmm1               ;SPFP 最大值

vmovaps zmmword ptr[rcx+384],zmm2

vsqrtps zmm2,zmm0                   ;SPFP 平方根(a)

vmovaps zmmword ptr[rcx+448],zmm2

vandps zmm2,zmm1,real4 bcst [r4_AbsMask]    ;SPFP 绝对值(b)

vmovaps zmmword ptr[rcx+512],zmm2

vzeroupper

ret

PackedMathF32_Aavx512 endp

;--------------------------------------------------------------------------

; extern "C" void PackedMathF64_Aavx512(ZmmVal c[9], const ZmmVal* a,

;   const ZmmVal* b);

;--------------------------------------------------------------------------

PackedMathF64_Aavx512 proc

vmovapd zmm0,zmmword ptr [rdx]      ;zmm0 = a

vmovapd zmm1,zmmword ptr [r8]       ;zmm1 = b
```

清单 18-1

示例 Ch18_01

```
vaddpd zmm2,zmm0,zmm1               ;DPFP 加法
vmovapd zmmword ptr[rcx],zmm2
vsubpd zmm2,zmm0,zmm1               ;DPFP 减法
vmovapd zmmword ptr[rcx+64],zmm2
vmulpd zmm2,zmm0,zmm1               ;DPFP 乘法
vmovapd zmmword ptr[rcx+128],zmm2
vdivpd zmm2,zmm0,zmm1               ;DPFP 除法
vmovapd zmmword ptr[rcx+192],zmm2
vdivpd zmm2,zmm0,zmm1{ru-sae}       ;DPFP 除法（向上舍入到正无穷）
vmovapd zmmword ptr[rcx+256],zmm2
vminpd zmm2,zmm0,zmm1               ;DPFP 最小值
vmovapd zmmword ptr[rcx+320],zmm2
vmaxpd zmm2,zmm0,zmm1               ;DPFP 最大值
vmovapd zmmword ptr[rcx+384],zmm2
vsqrtpd zmm2,zmm0                   ;DPFP 平方根(a)
vmovapd zmmword ptr[rcx+448],zmm2
vandpd zmm2,zmm1,real8 bcst [r8_AbsMask]    ;DPFP 绝对值(b)
vmovapd zmmword ptr[rcx+512],zmm2
vzeroupper
ret
PackedMathF64_Aavx512 endp
end
```

清单 18-1 以一个 `.const` 节开始，该节定义了用于单精度和双精度绝对值的掩码。回想一下，浮点数的绝对值可以通过将其符号位设置为零来计算。`.const` 节之后是函数 `PackedMathF32_Aavx512()` 的定义。该函数演示了如何使用打包的单精度操作数执行普通的 AVX-512 浮点运算指令。该函数的第一条指令 `vmovaps zmm0,zmmword ptr [rdx]` 将 `ZmmVal` 参数值 `a` 加载到寄存器 `ZMM0` 中。接下来是一条 `vmovaps zmm1,zmmword ptr [r8]` 指令，它将参数值 `b` 加载到寄存器 `ZMM1` 中。在 `vmovaps` 指令之后是一条 `vaddps zmm2,zmm0,zmm1` 指令，该指令执行打包的单精度浮点加法。下一条指令 `vmovaps zmmword ptr[rcx],zmm2` 将结果和保存到 `c[0]`。

接下来的 `vaddps zmm2,zmm0,zmm1{rd-sae}` 指令同样执行打包单精度浮点数加法。该指令中包含的 `{rd-sae}` 操作数指定了处理器在执行 `vaddps` 时应使用的舍入方法。回顾第 10 章的讨论，控制位 `MXCSR.RC` 为大多数 x86-AVX 浮点算术指令（少数 x86-AVX 指令可指定立即舍入模式）指定了舍入模式。在支持 AVX-512 的处理器上，额外的浮点算术和转换指令可以指定一种静态（或逐指令）舍入模式，该模式会覆盖 `MXCSR.RC` 中的当前舍入模式。

在当前示例中，`rd-sae` 指示处理器使用向负无穷大舍入。其他静态舍入模式选项包括向正无穷大舍入（`ru-sae`）、向最近值舍入（`rn-sae`）和向零舍入（`rz-sae`）。文本 `sae` 表示“抑制所有异常”，并且在使用静态舍入模式时必须包含。这意味着处理器在执行指定了静态舍入模式的 AVX-512 指令期间，不会生成任何浮点异常，也不会在 `MXCSR` 中设置任何状态标志。需要注意的是，静态舍入模式仅限于使用 512 位宽寄存器操作数的 AVX-512 指令形式（例如，`vaddps zmm2,zmm0,zmmword ptr [rax]{rd-sae}` 是无效的）；仅使用寄存器操作数的标量浮点算术指令也可以指定静态舍入模式。

`PackedMathF32_Aavx512()` 中的其余代码演示了其他 AVX-512 打包单精度浮点指令的使用，包括 `vsubps`、`vmulps`、`vdivps`、`vminps`、`vmaxps` 和 `vsqrtps`。请注意，除了 512 位宽的操作数外，这些指令的使用方式与 AVX 基本相同。

在函数 `PackedMathF32_Aavx512()` 的末尾是 AVX-512 指令 `vandps zmm2,zmm1,real4 bcst [r4_AbsMask]`。这是一个利用 AVX-512 嵌入式广播功能的指令示例。在执行 `vandps zmm2,zmm1,real4 bcst [r4_AbsMask]` 指令期间，处理器使用寄存器 `ZMM1` 中的每个单精度浮点元素与内存操作数 `r4_AbsMask`（`0x7FFFFFFF`）执行按位逻辑与运算。使用嵌入式广播简化了需要常量值的 SIMD 操作的编码，因为它消除了显式广播指令的需求；同时还能保留 SIMD 寄存器用于其他用途。嵌入式广播可以与部分（而非全部）支持内存操作数的 AVX-512 指令一起使用。嵌入式广播值的元素大小必须为 32 或 64 位；不支持 8 位和 16 位宽的元素。

清单 18-1 中的下一个函数是 `PackedMathF64_Aavx512()`，它是 `PackedMathF32_Aavx512()` 的双精度对应版本。请注意，`PackedMathF64_Aavx512()` 使用 `vaddpd`、`vsubpd`、`vmulpd` 等指令，通过 512 位宽的操作数执行打包双精度浮点算术。同时注意，在该函数中，第二条 `vdivpd` 指令指定了静态舍入模式 `ru-sae`。源代码示例 `Ch18_01` 的结果紧随本段之后。使用静态舍入模式时获得的值差异以粗体显示（Visual C++ 程序的默认舍入模式为向最近值舍入）。

```
PackedMathF32 的结果
组 #0
a:               36.333332      0.031250   |      2.000000     42.000000
b:               -0.111111     64.000000   |     -0.062500      8.666667
addps:           36.222221     64.031250   |      1.937500     50.666668
addps {rd-sae}:  36.222218     64.031250   |      1.937500     50.666664
subps:           36.444443    -63.968750   |      2.062500     33.333332
mulps:           -4.037036      2.000000   |     -0.125000    364.000000
divps:         -327.000031      0.000488   |    -32.000000      4.846154
minps:           -0.111111      0.031250   |     -0.062500      8.666667
maxps:           36.333332     64.000000   |      2.000000     42.000000
sqrtps:           6.027714      0.176777   |      1.414214      6.480741
absps:            0.111111     64.000000   |      0.062500      8.666667
组 #1
a:                 7.000000     20.500000   |    36.125000      0.500000
b:               -18.125000     56.000000   |    24.000000   -158.444443
addps:           -11.125000     76.500000   |    60.125000   -157.944443
addps {rd-sae}:  -11.125000     76.500000   |    60.125000   -157.944443
subps:            25.125000    -35.500000   |    12.125000    158.944443
mulps:          -126.875000   1148.000000   |   867.000000    -79.222221
```

# PackedMathF32 的结果

## 组 #0

`divps`:            `-0.386207`      `0.366071`   |     `1.505208`     `-0.003156`

`minps`:           `-18.125000`     `20.500000`   |    `24.000000`   `-158.444443`

`maxps`:             `7.000000`     `56.000000`   |    `36.125000`      `0.500000`

`sqrtps`:            `2.645751`      `4.527693`   |     `6.010407`      `0.707107`

`absps`:            `18.125000`     `56.000000`   |    `24.000000`    `158.444443`

## 组 #1

`a`:               `136.777771`     `2.031250`   |     `32.000000`    `442.000000`

`b`:                `-9.111111`   `864.000000`   |    `-70.062500`     `98.666664`

`addps`:           `127.666656`   `866.031250`   |    `-38.062500`    `540.666687`

`addps {rd-sae}`:  `127.666656`   `866.031250`   |    `-38.062500`    `540.666626`

`subps`:           `145.888885`  `-861.968750`   |   `102.062500`     `343.333344`

`mulps`:         `-1246.197388`  `1755.000000`   |  `-2242.000000`  `43610.664062`

`divps`:           `-15.012195`     `0.002351`   |     `-0.456735`      `4.479730`

`minps`:            `-9.111111`     `2.031250`   |    `-70.062500`     `98.666664`

`maxps`:           `136.777771`   `864.000000`   |     `32.000000`    `442.000000`

`sqrtps`:           `11.695203`     `1.425219`   |      `5.656854`     `21.023796`

`absps`:             `9.111111`   `864.000000`   |     `70.062500`     `98.666664`

## 组 #2

`a`:                `57.000000`     `620.500000`   |  `736.125000`      `2.718282`

`b`:              `-518.125000`     `456.000000`   |    `3.141593`   `-298.600006`

`addps`:          `-461.125000`    `1076.500000`   |  `739.266602`   `-295.881714`

`addps {rd-sae}`: `-461.125000`    `1076.500000`   |  `739.266541`   `-295.881744`

`subps`:           `575.125000`     `164.500000`   |  `732.983398`    `301.318298`

`mulps`:        `-29533.125000`  `282948.000000`   | `2312.604980`   `-811.678955`

`divps`:            `-0.110012`       `1.360746`   |  `234.315857`     `-0.009103`

`minps`:          `-518.125000`     `456.000000`   |    `3.141593`   `-298.600006`

`maxps`:            `57.000000`     `620.500000`   |  `736.125000`      `2.718282`

`sqrtps`:            `7.549834`      `24.909838`   |   `27.131624`      `1.648721`

`absps`:           `518.125000`     `456.000000`   |    `3.141593`    `298.600006`

# PackedMathF64 的结果

## 组 #0

`a`:                     `2.7182818284590451`   |         `0.4342944819032518`

`b`:                     `3.1415926535897931`   |         `2.7182818284590451`

`addpd`:                 `5.8598744820488378`   |         `3.1525763103622970`

`subpd`:                `-0.4233108251307480`   |        `-2.2839873465557932`

`mulpd`:                 `8.5397342226735660`   |         `1.1805347983576451`

`divpd`:                 `0.8652559794322651`   |         `0.1597680113064094`

`divpd {ru-sae}`:        `0.8652559794322652`   |         `0.1597680113064094`

`minpd`:                 `2.7182818284590451`   |         `0.4342944819032518`

`maxpd`:                 `3.1415926535897931`   |         `2.7182818284590451`

`sqrtpd`:                `1.6487212707001282`   |         `0.6590102289822608`

`abspd`:                 `3.1415926535897931`   |         `2.7182818284590451`

## 组 #1

`a`:                     `0.2828427124746190`   |         `7.0000000000000000`

`b`:                     `0.6931471805599453`   |        `-3.1415926535897931`

`addpd`:                 `0.9759898930345643`   |         `3.8584073464102069`

`subpd`:                `-0.4103044680853263`   |        `10.1415926535897931`

`mulpd`:                 `0.1960516286937094`   |       `-21.9911485751285518`

`divpd`:                 `0.4080557786387158`   |        `-2.2281692032865350`

`divpd {ru-sae}`:        `0.4080557786387158`   |        `-2.2281692032865346`

`minpd`:                 `0.2828427124746190`   |        `-3.1415926535897931`

`maxpd`:                 `0.6931471805599453`   |         `7.0000000000000000`

`sqrtpd`:                `0.5318295896944989`   |         `2.6457513110645907`

`abspd`:                 `0.6931471805599453`   |         `3.1415926535897931`

## 组 #2

`a`:                     `2.3025850929940459`   |         `0.3183098861837907`

`b`:                     `1.0471975511965976`   |         `2.7182818284590451`

`addpd`:                 `3.3497826441906433`   |         `3.0365917146428356`

`subpd`:                 `1.2553875417974483`   |        `-2.3999719422752546`

### 组 #3

| 指令 | 输出 1 | 输出 2 |
| :--- | :--- | :--- |
| `mulpd` | 2.4112614708051550 | 0.8652559794322651 |
| `divpd` | 2.1988067966382836 | 0.1170996630486383 |
| `divpd` `{ru-sae}` | 2.1988067966382840 | 0.1170996630486383 |
| `minpd` | 1.0471975511965976 | 0.3183098861837907 |
| `maxpd` | 2.3025850929940459 | 2.7182818284590451 |
| `sqrtpd` | 1.5174271293851465 | 0.5641895835477563 |
| `abspd` | 1.0471975511965976 | 2.7182818284590451 |
| `a` | 1.1283791670955126 | 1.4142135623730951 |
| `b` | 3.1415926535897931 | -1.5707963267948966 |
| `addpd` | 4.2699718206853055 | -0.1565827644218014 |
| `subpd` | -2.0132134864942808 | 2.9850098891679915 |
| `mulpd` | 3.5449077018110318 | -2.2214414690791831 |
| `divpd` | 0.3591742442503331 | -0.9003163161571062 |
| `divpd` `{ru-sae}` | 0.3591742442503332 | -0.9003163161571061 |
| `minpd` | 1.1283791670955126 | -1.5707963267948966 |
| `maxpd` | 3.1415926535897931 | 1.4142135623730951 |
| `sqrtpd` | 1.0622519320271968 | 1.1892071150027210 |
| `abspd` | 3.1415926535897931 | 1.5707963267948966 |

### 比较操作

清单 18-2 展示了示例 `Ch18_02` 的汇编语言源代码。该示例演示了如何使用 AVX-512 指令和 512 位宽操作数执行打包浮点比较操作。

```asm
;-------------------------------------------------
;               Ch18_02_fasm.asm
;-------------------------------------------------
include 
;--------------------------------------------------------------------------
; extern "C" void PackedCompareF32_Aavx512(uint16_t c[8], const ZmmVal* a,
;   const ZmmVal* b);
;--------------------------------------------------------------------------
.code
PackedCompareF32_Aavx512 proc
vmovaps zmm0,zmmword ptr [rdx]      ;zmm0 = a
vmovaps zmm1,zmmword ptr [r8]       ;zmm1 = b
vcmpps k1,zmm0,zmm1,CMP_EQ_OQ       ;打包比较 EQ
kmovw word ptr[rcx],k1              ;保存掩码
vcmpps k1,zmm0,zmm1,CMP_NEQ_OQ      ;打包比较 NEQ
kmovw word ptr[rcx+2],k1            ;保存掩码
vcmpps k1,zmm0,zmm1,CMP_LT_OQ       ;打包比较 LT
kmovw word ptr[rcx+4],k1            ;保存掩码
vcmpps k1,zmm0,zmm1,CMP_LE_OQ       ;打包比较 LE
kmovw word ptr[rcx+6],k1            ;保存掩码
vcmpps k1,zmm0,zmm1,CMP_GT_OQ       ;打包比较 GT
kmovw word ptr[rcx+8],k1            ;保存掩码
vcmpps k1,zmm0,zmm1,CMP_GE_OQ       ;打包比较 GE
kmovw word ptr[rcx+10],k1           ;保存掩码
vcmpps k1,zmm0,zmm1,CMP_ORD_Q       ;打包比较 ORD
kmovw word ptr[rcx+12],k1           ;保存掩码
vcmpps k1,zmm0,zmm1,CMP_UNORD_Q     ;打包比较 UNORD
kmovw word ptr[rcx+14],k1           ;保存掩码
vzeroupper
ret
PackedCompareF32_Aavx512 endp
;--------------------------------------------------------------------------
; extern "C" void PackedCompareF64_Aavx512(uint8_t c[8], const ZmmVal* a,
;   const ZmmVal* b);
;--------------------------------------------------------------------------
PackedCompareF64_Aavx512 proc
vmovapd zmm0,zmmword ptr [rdx]      ;zmm0 = a
vmovapd zmm1,zmmword ptr [r8]       ;zmm1 = b
vcmppd k1,zmm0,zmm1,CMP_EQ_OQ       ;打包比较 EQ
kmovb byte ptr[rcx],k1              ;保存掩码
vcmppd k1,zmm0,zmm1,CMP_NEQ_OQ      ;打包比较 NEQ
kmovb byte ptr[rcx+1],k1            ;保存掩码
vcmppd k1,zmm0,zmm1,CMP_LT_OQ       ;打包比较 LT
kmovb byte ptr[rcx+2],k1            ;保存掩码
vcmppd k1,zmm0,zmm1,CMP_LE_OQ       ;打包比较 LE
kmovb byte ptr[rcx+3],k1            ;保存掩码
vcmppd k1,zmm0,zmm1,CMP_GT_OQ       ;打包比较 GT
kmovb byte ptr[rcx+4],k1            ;保存掩码
vcmppd k1,zmm0,zmm1,CMP_GE_OQ       ;打包比较 GE
kmovb byte ptr[rcx+5],k1            ;保存掩码
vcmppd k1,zmm0,zmm1,CMP_ORD_Q       ;打包比较 ORD
kmovb byte ptr[rcx+6],k1            ;保存掩码
vcmppd k1,zmm0,zmm1,CMP_UNORD_Q     ;打包比较 UNORD
kmovb byte ptr[rcx+7],k1            ;保存掩码
vzeroupper
ret
PackedCompareF64_Aavx512 endp
end
```

**清单 18-2**  
示例 `Ch18_02`

# 第18章：AVX-512 浮点操作

在第 17 章中，你学习了如何使用打包整数操作数执行 AVX-512 比较操作（参见示例 `Ch17_02`–`Ch17_04`）。回想一下，在这些示例中，AVX-512 指令 `vpcmp[b|w|d|q]` 和 `vpcmpu[b|w|d|q]` 将其结果保存在操作掩码寄存器中。AVX-512 浮点对应比较指令 `vcmpp[d|s]`（比较打包双精度/单精度浮点值）也将其结果保存在操作掩码寄存器中，你很快就会看到这一点。

清单 18-2 以名为 `PackedCompareF32_Aavx512()` 的函数定义开始，该函数演示了如何使用单精度元素执行打包浮点比较操作。该函数的前两条指令 `vmovaps zmm0,zmmword ptr [rdx]` 和 `vmovaps zmm1,zmmword ptr [r8]` 分别将 `ZmmVal` 参数 `a` 和 `b` 加载到寄存器 `ZMM0` 和 `ZMM1` 中。下一条指令 `vcmpps k1,zmm0,zmm1,CMP_EQ_OQ` 比较 `ZMM0` 和 `ZMM1` 中对应的单精度浮点元素是否相等。如果元素相等，则操作掩码寄存器 `K1` 中的相应位位置设置为 1；否则，设置为 0。`vcmpps` 指令中使用的比较谓词 `CMP_EQ_OQ` 在汇编语言头文件 `cmpequ.asmh` 中定义（参见清单 14-2）。`vcmpps` 指令之后是一条 `kmovw word ptr[rcx],k1` 指令，它将生成的比较掩码保存到 `c[0]`。这里使用了 `kmov[b|w|d|q]` 指令的字变体，因为每个 `ZMM` 寄存器操作数包含 16 个单精度浮点元素。`PackedCompareF32_Aavx512()` 中的其余指令演示了其他常见浮点比较谓词的使用。

清单 18-2 中的下一个函数名为 `PackedCompareF64_Aavx512()`。该函数是 `PackedCompareF32_Aavx512()` 的双精度对应函数。请注意，`PackedCompareF64_Aavx512()` 使用指令 `vmovapd` 和 `vcmppd` 来执行打包双精度浮点加载和比较。还要注意，`PackedCompareF64_Aavx512()` 使用 `kmovb` 指令来保存每个比较结果，因为每个 `ZMM` 寄存器包含八个双精度浮点值。以下是源代码示例 `Ch18_02` 的结果：

```
Results for PackedCompareF32

a          b        EQ    NE    LT    LE    GT    GE    OD    UO

2.0000     1.0000     0     1     0     0     1     1     1     0

7.0000    12.0000     0     1     1     1     0     0     1     0

-6.0000    -6.0000     1     0     0     1     0     1     1     0

3.0000     8.0000     0     1     1     1     0     0     1     0

-16.0000   -36.0000     0     1     0     0     1     1     1     0

3.5000     3.5000     1     0     0     1     0     1     1     0

3.1416    -6.0000     0     1     0     0     1     1     1     0

1.4142        nan     0     0     0     0     0     0     0     1

102.0000     0.7071     0     1     0     0     1     1     1     0

77.0000    77.0000     1     0     0     1     0     1     1     0

187.0000    33.0000     0     1     0     0     1     1     1     0

-5.1000   -87.0000     0     1     0     0     1     1     1     0

16.0000   936.0000     0     1     1     1     0     0     1     0

0.5000     0.5000     1     0     0     1     0     1     1     0

6.2832    66.6667     0     1     1     1     0     0     1     0

0.7071   100.7000     0     1     1     1     0     0     1     0

Results for PackedCompareF64

a          b        EQ    NE    LT    LE    GT    GE    OD    UO

2.0000     2.7183     0     1     1     1     0     0     1     0

1.5708    -0.3183     0     1     0     0     1     1     1     0

12.0000    42.0000     0     1     1     1     0     0     1     0

33.3333     1.4142     0     1     0     0     1     1     1     0

0.5000     5.4366     0     1     1     1     0     0     1     0

-3.1416    -6.2832     0     1     0     0     1     1     1     0

-24.0000   -24.0000     1     0     0     1     0     1     1     0

nan   100.0000     0     0     0     0     0     0     0     1
```

## 浮点矩阵

在第 8 章中，你学习了如何使用 AVX-512 C++ SIMD 内联函数来实现利用浮点矩阵的各种函数。在本节中，你将学习如何使用 AVX-512 汇编语言指令编写其中一些相同的函数。第一个源代码示例演示了协方差矩阵的计算。接下来是一个实现矩阵乘法的源代码示例。本节的最后一个源代码示例重点介绍矩阵-向量乘法。

### 协方差矩阵

源代码示例 `Ch08_04` 解释了如何使用 AVX-512 C++ SIMD 内联函数计算协方差矩阵。本章的下一个示例 `Ch18_03` 演示了如何使用汇编语言和 AVX-512 指令计算协方差矩阵。清单 18-3 展示了示例 `Ch18_03` 的汇编语言源代码。在查看此源代码之前，您可能需要回顾第 8 章中定义的协方差矩阵公式，因为示例 `Ch18_03` 使用了相同的公式。

```assembly
;-------------------------------------------------
;               Ch18_03_fasm.asm
;-------------------------------------------------
include ch18_03_fasm.inc

;--------------------------------------------------------------------------
; extern "C" void CalcCovMatF64_Aavx512(double* cov_mat, double* var_means,
;   const double* x, size_t n_vars, size_t n_obvs);
;--------------------------------------------------------------------------
NSE     equ     8                           ;num_simd_elements

.code
CalcCovMatF64_Aavx512 proc frame
CreateFrame_M COV_,0,0,rbx,r12,r13,r14,r15
EndProlog_M

; 初始化
mov r10,qword ptr [rbp+COV_OffsetStackArgs] ;r10 = n_obvs
vcvtusi2sd xmm16,xmm16,r10                  ;将 n_obvs 转换为 F64
mov rax,r10
```


# 计算均值与协方差

```asm
dec rax                                     ;rax = n_obvs - 1

vcvtusi2sd xmm17,xmm17,rax                  ;将 n_obvs - 1 转换为 F64

mov rax,-1                                  ;rax = i

;----------------------------------------------------------------------

; 计算 var_means[i]（矩阵 x 中第 i 行的均值）

;

; 计算 var_means[i] 的代码中通用寄存器的使用

;

;   rax     i                       r10     n_obvs

;   rbx     j                       r11     暂存寄存器

;   rcx     cov_mat                 r12     -----

;   rdx     var_means               r13     -----

;   r8      x                       r14     i * n_obvs

;   r9      n_vars                  r15     -----

;----------------------------------------------------------------------

align 16

Loop1:  inc rax                             ;i += 1

cmp rax,r9

jae CalcCV                          ;如果 i >= n_vars 则跳转

mov r14,rax                         ;r14 = i

imul r14,r10                        ;r14 = i * n_obvs

mov rbx,-NSE                        ;rbx = j

vxorpd zmm0,zmm0,zmm0               ;sums[0:7] = 0

; 对行 x[i] 中的元素求和

align 16

Loop2:  add rbx,NSE                         ;j += NSE

mov r11,r10                         ;r11 = n_obvs

sub r11,rbx                         ;r11 = n_obvs - j

cmp r11,NSE

jb @F                               ;如果 n_objs - j = n_obvs

lea r11,[r14+rbx]                       ;r11 = i * n_obvs + j

vaddsd xmm0,xmm0,real8 ptr [r8+r11*8]   ;sum += x[i][j]

; 计算 var_means[i]

CalcM:  vdivsd xmm1,xmm0,xmm16              ;var_means[i] = sum / n_obvs

vmovsd real8 ptr [rdx+rax*8],xmm1   ;保存 var_means[i]

jmp Loop1

;----------------------------------------------------------------------

; 计算协方差矩阵

;

; 计算 cov_mat[i][j] 的代码中通用寄存器的使用

;

;   rax     i                       r10     n_obvs

;   rbx     j                       r11     暂存寄存器

;   rcx     cov_mat                 r12     i * n_vars

;   rdx     var_means               r13     k

;   r8      x                       r14     i * n_obvs

;   r9      n_vars                  r15     j * n_obvs

;----------------------------------------------------------------------

CalcCV: mov rax,-1                          ;rax = i

align 16

Loop3:  inc rax                             ;i += 1

cmp rax,r9

jae Done                            ;如果 i >= n_vars 则跳转

vbroadcastsd zmm18,real8 ptr [rdx+rax*8]    ;zmm18 = var_means[i]

mov r12,rax                         ;r12 = i

imul r12,r9                         ;r12 = i * n_vars

mov r14,rax                         ;r14 = i

imul r14,r10                        ;r14 = i * n_obvs

mov rbx,-1                          ;rbx = j

align 16

Loop4:  inc rbx                             ;j += 1

cmp rbx,r9

jae Loop3                           ;如果 j >= n_vars 则跳转

cmp rax,rbx                         ;i > j?

ja NoCalc                           ;如果 i > j 则跳转（无需计算）

vxorpd zmm0,zmm0,zmm0                       ;sums = 0;

vbroadcastsd zmm19,real8 ptr [rdx+rbx*8]    ;zmm19 = var_means[j]

mov r15,rbx                                 ;r15 = j

imul r15,r10                                ;r15 = j * n_obvs

mov r13,-NSE                                ;r13 = k

; 计算 cov_mat[i][j] 的乘积和

align 16

Loop5:  add r13,NSE                         ;k += NSE

mov r11,r10                         ;r11 = n_obvs

sub r11,r13                         ;r11 = n_obvs - k

cmp r11,NSE

jb @F                               ;如果 n_objs - k = n_obvs

lea r11,[r14+r13]                   ;r11 = i * n_obvs + k

vmovsd xmm1,real8 ptr [r8+r11*8]    ;加载 x[i][k]

lea r11,[r15+r13]                   ;r11 = j * n_obvs + k

vmovsd xmm2,real8 ptr [r8+r11*8]    ;加载 x[j][k]

vsubsd xmm3,xmm1,xmm18              ;x[i][j] - var_means[i]

vsubsd xmm4,xmm2,xmm19              ;x[j][i] - var_means[j]

vfmadd231sd xmm0,xmm3,xmm4          ;更新 cov_mat[i][j] 乘积和

; 完成 cov_mat[i][j] 的计算

@@:     vdivsd xmm1,xmm0,xmm17              ;计算 cov_mat[i][j]

lea r11,[r12+rbx]                   ;r11 = i * n_vars + j

vmovsd real8 ptr [rcx+r11*8],xmm1   ;保存 cov_mat[i][j]
```


# 清单 18-3

## 示例 Ch18_03

```asm
jmp Loop4

; 无需计算 - 设置 cov_mat[i][j] = cov_mat[j][i]

NoCalc: mov r11,rbx                         ;r11 = j

imul r11,r9                         ;r11 = j * n_vars

add r11,rax                         ;r11 = j * n_vars + i

vmovsd xmm0,real8 ptr [rcx+r11*8]   ;加载 cov_mat[j][i]

lea r11,[r12+rbx]                   ;r11 = i * n_vars + j

vmovsd real8 ptr [rcx+r11*8],xmm0   ;保存 cov_mat[i][j]

jmp Loop4

Done:   vzeroupper

DeleteFrame_M rbx,r12,r13,r14,r15

ret

CalcCovMatF64_Aavx512 endp

end
```

清单 18-3 中唯一的函数名为`CalcCovMatF64_Aavx512()`。在其序言之后，是一个为协方差矩阵计算代码执行必要初始化的代码块。请注意，参数`n_obvs`是通过栈传递给`CalcCovMatF64_Aavx512()`的（回想一下，只有前四个整数类型的参数是通过寄存器传递的）。与示例 Ch08_04 中的 C++代码类似，清单 18-3 中的汇编语言代码由两个主要部分组成。第一部分计算数据矩阵`x`中每个变量（或行）的均值（`var_means`）。第二部分计算协方差矩阵`cov_mat`。回顾第 8 章的讨论，协方差矩阵总是对称的。`CalcCovMatF64_Aavx512()`中的计算代码利用了这一点来减少必须执行的计算次数，您很快就会看到。

数据矩阵`x`（`R8`）的每一行包含单个变量的值（或观测值）（见图 8-1）。函数`CalcCovMatF64_Aavx512()`使用两个嵌套的 for 循环来计算矩阵`x`中每一行的均值。For 循环`Loop1`是最外层的 for 循环。在每次迭代中，`Loop1`中最顶部的代码块会在`i >= n_vars`为真时终止该 for 循环。如果`i >= n_vars`为假，`CalcCovMatF64_Aavx512()`会计算并将`R14`设置为等于`i * n_obvs`，这表示矩阵元素`x[i][0]`的索引。它还使用`vxorpd zmm0,zmm0,zmm0`指令将`sums[0:7]`初始化为零。

行`x[i]`的元素求和代码被分成四个代码块。第一个求和代码块从标签`Loop2`开始，使用 SIMD 算术计算`sums[0:7] += x[i][j:j+7]`。此块重复执行，直到剩余元素少于八个（`NSE`）。请注意，执行`Loop2`后，行`x[i]`中剩余元素的数量为`n_obvs % 8`。行`x[i]`的第二个求和代码块以指令对`vextractf64x4 ymm1,zmm0,1`（提取浮点值）和`vaddpd ymm0,ymm0,ymm1`开始。这将中间和值的数量从八个减少到四个。如果行`x[i]`中剩余四个（`NSE / 2`）或更多元素，`CalcCovMatF64_Aavx512()`会使用指令`vaddpd ymm0,ymm0,ymmword ptr [r8+r11*8]`计算`sums[0:3] += x[i][j:j+3]`。

行`x[i]`的第三个求和代码块以指令对`vextractf64x2 xmm1,ymm0,1`和`vaddpd xmm0,xmm0,xmm1`开始，将中间和的数量从四个减少到两个。如果当前行中剩余两个或更多元素，函数`CalcCovMatF64_Aavx512()`会计算`sums[0:1] += x[i][j:j+1]`。行`x[i]`的最后一个求和代码块以指令`vhaddpd xmm0,xmm0,xmm0`开始，将 XMM0 中的中间和数量从两个减少到一个。如果行`x[i]`中剩余一个元素，指令`vaddsd xmm0,xmm0,real8 ptr [r8+r11*8]`会将该值加到 XMM0 的和中。然后使用标量双精度算术来计算`var_means[i]`。

`CalcCovMatF64_Aavx512()`中的协方差计算代码使用三个嵌套的 for 循环来计算每个`cov_mat[i][j]`值。外层的两个 for 循环`Loop3`和`Loop4`包含更新和维护 for 循环索引变量`i`和`j`的指令。出现在`Loop3`顶部附近的指令`vbroadcastsd zmm18,real8 ptr [rdx+rax*8]`将`var_means[i]`广播到`ZMM18`的每个元素中。在随后的代码块中，使用整数乘法来计算`i * n_vars`和`i * n_obvs`。这些值在后面的代码块中用于从矩阵`x`和`cov_mat`加载元素。在此处执行这些计算的原因是，它们只需要在索引变量`i`每次递增时计算一次，这发生在标签`Loop3`旁边的代码块中。

For 循环`Loop4`以一个计算`j += 1`的代码块开始。该代码块还包含在`j >= n_vars`为真时终止`Loop4`的指令。在更新`j`之后，`CalcCovMatF64_Aavx512()`使用指令对`cmp rax,rbx`和`ja NoCalc`，在`i > j`为真时跳过`cov_mat[i][j]`的计算代码。当`i > j`为真时，`CalcCovMatF64_Aavx512()`可以执行矩阵元素复制，因为`cov_mat`是一个对称矩阵。稍后会详细介绍。下一个代码块执行计算`cov_mat[i][j]`所需的初始化。请注意，寄存器`ZMM19`使用指令`vbroadcastsd zmm19,real8 ptr [rdx+rbx*8]`加载了`var_means[j]`。还要注意使用指令对`mov r15,rbx`和`imul r15,r10`来计算`j * n_obvs`。

与均值计算代码类似，计算所需协方差矩阵乘积和的汇编语言代码也被分成四个代码块。第一个代码块位于标签`Loop5`，使用八个（`NSE`）元素计算协方差矩阵乘积和。在第一个乘积和计算代码块中，`CalcCovMatF64_Aavx512()`使用指令对`lea r11,[r14+r13]`和`vmovupd zmm1,zmmword ptr [r8+r11*8]`将元素`x[i][k:k+NSE-1]`加载到寄存器`ZMM1`中。请注意，这里可以使用计算`i * n_obvs + k`的`lea`指令，因为`i * n_obvs`是在`Loop5`开始之前计算的。下一个指令对`lea r11,[r15+r13]`和`vmovupd zmm2,zmmword ptr [r8+r11*8]`将元素`x[j][k:k+NSE-1]`加载到寄存器`ZMM2`中。随后是指令三元组`vsubpd zmm3,zmm1,zmm18`、`vsubpd zmm4,zmm2,zmm19`和`vfmadd231pd zmm0,zmm3,zmm4`，更新计算`cov_mat[i][j]`所需的乘积和。请注意，for 循环`Loop5`重复执行，直到剩余元素少于八个。

第二个乘积和计算代码块以指令对`vextractf64x4 ymm1,zmm0,1`和`vaddpd ymm0,ymm0,ymm1`开始，将乘积和的数量从八个减少到四个。如果可用元素有四个或更多，`CalcCovMatF64_Aavx512()`会使用矩阵元素`x[i][k:k+NSE/2-1]`和`x[j][k:k+NSE/2-1]`更新乘积和。请注意，此代码块中的`vsubpd`和`vfmadd231pd`指令使用 YMM 而不是 ZMM 寄存器操作数。

第三个乘积和计算代码块的执行以指令对`vextractf64x2 xmm1,ymm0,1`和`vaddpd xmm0,xmm0,xmm1`开始，将乘积和从四个减少到两个。此块使用矩阵元素`x[i][k:k+NSE/4-1]`和`x[j][k:k+NSE/4-1]`更新乘积和。最后一个乘积和计算代码块以`vhaddpd xmm0,xmm0,xmm0`开始，将乘积和减少为一个标量值。然后使用标量算术在必要时用最后一个元素更新乘积和。在计算完`cov_mat[i][j]`的乘积和后，`CalcCovMatF64_Aavx512()`使用标量算术计算最终的协方差。请注意，在指令`vdivsd xmm1,xmm0,xmm17`中，寄存器`XMM17`包含`n_obvs - 1`，这是在`CalcCovMatF64_Aavx512()`的初始化代码块中计算出来的。

标签`NoCalc`后面的代码块包含在不需要进行完整协方差矩阵元素计算时设置`cov_mat[i][j] = cov_mat[j][i]`的指令。以下是源代码示例 Ch18_03 的结果：

```
Results for CalcCovMatF64

n_vars = 12, n_obvs = 103

Variable means
```


0:     13.29     13.29
1:     12.19     12.19
2:     13.23     13.23
3:     12.81     12.81
4:     12.21     12.21
5:     11.94     11.94
6:     11.61     11.61
7:     12.14     12.14
8:     12.17     12.17
9:     12.75     12.75
10:     11.57     11.57
11:     13.48     13.48

`cmd1.m_CovMat`

```
51.47  -5.44   -4.02  -7.40   9.38   9.54   3.78   -4.88  -0.13  -5.57  -3.05 -0.13
-5.44  46.43    0.65   3.14   6.77   5.55   7.53  -10.10   3.28  -9.78   2.20 -2.67
-4.02   0.65   47.41  -3.05   8.95   0.26  -3.35    1.96   7.56   1.05   5.73 14.40
-7.40   3.14   -3.05  49.82  -1.64   4.03  -0.29    6.52  -3.84  -0.89  -0.43  0.61
9.38   6.77    8.95  -1.64  58.12   4.29   5.73  -15.49 -10.73   0.43  -1.55  3.88
9.54   5.55    0.26   4.03   4.29  54.11   4.26   -2.84  -5.88  -1.29  -2.37 -4.08
3.78   7.53   -3.35  -0.29   5.73   4.26  57.93   -2.79  -4.37   8.29  -0.89  0.75
-4.88 -10.10    1.96   6.52 -15.49  -2.84  -2.79   52.06   4.30  -3.24  -0.22 -0.53
-0.13   3.28    7.56  -3.84 -10.73  -5.88  -4.37    4.30  54.63  -7.42  -0.98  2.74
-5.57  -9.78    1.05  -0.89   0.43  -1.29   8.29   -3.24  -7.42  50.77  -9.46  0.80
-3.05   2.20    5.73  -0.43  -1.55  -2.37  -0.89   -0.22  -0.98  -9.46  44.26  1.52
-0.13  -2.67   14.40   0.61   3.88  -4.08   0.75   -0.53   2.74   0.80   1.52 55.52
```

`cmd2.m_CovMat`

```
51.47  -5.44   -4.02  -7.40   9.38   9.54   3.78   -4.88  -0.13  -5.57  -3.05 -0.13
-5.44  46.43    0.65   3.14   6.77   5.55   7.53  -10.10   3.28  -9.78   2.20 -2.67
-4.02   0.65   47.41  -3.05   8.95   0.26  -3.35    1.96   7.56   1.05   5.73 14.40
-7.40   3.14   -3.05  49.82  -1.64   4.03  -0.29    6.52  -3.84  -0.89  -0.43  0.61
9.38   6.77    8.95  -1.64  58.12   4.29   5.73  -15.49 -10.73   0.43  -1.55  3.88
9.54   5.55    0.26   4.03   4.29  54.11   4.26   -2.84  -5.88  -1.29  -2.37 -4.08
3.78   7.53   -3.35  -0.29   5.73   4.26  57.93   -2.79  -4.37   8.29  -0.89  0.75
-4.88 -10.10    1.96   6.52 -15.49  -2.84  -2.79   52.06   4.30  -3.24  -0.22 -0.53
-0.13   3.28    7.56  -3.84 -10.73  -5.88  -4.37    4.30  54.63  -7.42  -0.98  2.74
-5.57  -9.78    1.05  -0.89   0.43  -1.29   8.29   -3.24  -7.42  50.77  -9.46  0.80
-3.05   2.20    5.73  -0.43  -1.55  -2.37  -0.89   -0.22  -0.98  -9.46  44.26  1.52
-0.13  -2.67   14.40   0.61   3.88  -4.08   0.75   -0.53   2.74   0.80   1.52 55.52
```

CompareResults - passed

### 矩阵乘法

清单 18-4 展示了示例 `Ch18_04` 的汇编语言源代码。该示例演示了使用 AVX-512 指令进行矩阵乘法。在查看清单 18-4 中的源代码之前，您可能需要回顾第 5 章中针对源代码示例 `Ch05_02` 介绍的矩阵乘法公式和图表（图 5-1、5-2 和 5-3）。您可能还需要回顾示例 `Ch08_05` 的源代码，该示例使用 AVX-512 C++ SIMD 内联函数实现了矩阵乘法。

```
;-------------------------------------------------
;               Ch18_04_fasm.asm
;-------------------------------------------------
include 
;--------------------------------------------------------------------------
; extern "C" void MatrixMulF32_Aavx512_TEST(float* c, const float* a, const float* b,
;   const size_t* sizes);
;--------------------------------------------------------------------------
NSE     equ 16                                  ;num_simd_elements
NSE_MOD equ 0fh                                 ;计算剩余列数的掩码
.code
MatrixMulF32_Aavx512 proc frame
CreateFrame_M MM_,0,0,rbx,rsi,rdi,r12,r13,r14,r15
EndProlog_M

; 加载矩阵尺寸
mov r13,qword ptr [r9]                  ;r13 = c_nrows
mov r14,qword ptr [r9+8]                  ;r14 = c_ncols (同时也是 b_ncols)
mov r15,qword ptr [r9+16]               ;r15 = a_ncols

; 计算剩余列加载和存储的掩码
mov r12,r14                             ;r12 = c_ncols
and r12,NSE_MOD                         ;num_residual_cols = c_ncols % NSE
mov r9,rcx                              ;保存 rcx
mov rcx,r12                             ;rcx = num_residual_cols
mov eax,1
shl eax,cl                              ;eax = 2 ** num_residual_cols
dec eax                                 ;eax = 2 ** num_residual_cols - 1
kmovw k1,eax                            ;k1 = 剩余列加载/存储的掩码
mov rcx,r9                              ;恢复 rcx
```


# 寄存器用途说明

; 下方代码中使用的通用寄存器

;   `rax`     i                                       `r9`      j

;   `rbx`     矩阵 a 元素指针 (`p_aa`)                  `r10`     k

;   `rcx`     矩阵 c                                  `r11`     临时变量

;   `rdx`     矩阵 a                                  `r12`     `num_residual_cols`

;   `rsi`     矩阵 b 元素指针 (`p_bb`)                  `r13`     `c_nrows`

;   `rdi`     &a[i][0]                                `r14`     `c_ncols` (`b_ncols`)

;   `r8`      矩阵 b                                  `r15`     `a_ncols`

# 汇编主循环与子例程

```assembly
mov rax,-1                              ;rax = i

;--------------------------------------------------------------------------

; 对 c 的每一行重复处理
align 16

Loop1:  inc rax                                 ;i += 1
cmp rax,r13
jae Done                                ;如果 i >= c_nrows 则跳转
mov rdi,rdx                             ;rdi = &a[i][0]
lea rdx,[rdx+r15*4]                     ;rdx = &a[i+1][0]
xor r9,r9                               ;j = 0

; 计算 c[i][j:j+NSE*2-1]
align 16

Loop2:  lea r11,[r9+NSE*2]                      ;r11 = j + NSE*2
cmp r11,r14
ja @F                                   ;如果 j + NSE*2 > c_ncols 则跳转
mov rbx,rdi                             ;rbx = &a[i][0]
lea rsi,[r8+r9*4]                       ;rsi = &b[0][j]
vxorps zmm2,zmm2,zmm2                   ;c_vals[i][j:j+NSE-1] = 0
vxorps zmm3,zmm3,zmm3                   ;c_vals[i][j+NSE:j+NSE*2-1] = 0
mov r10,r15                             ;k = a_ncols
align 16

Loop3:  vbroadcastss zmm0,real4 ptr [rbx]          ;广播 a[i][k]
vfmadd231ps zmm2,zmm0,zmmword ptr [rsi]    ;zmm2 += a[i][k] * b[k][j:j+NSE-1]
vfmadd231ps zmm3,zmm0,zmmword ptr [rsi+64] ;zmm3 += a[i][k] * b[k][j+NSE:j+NSE*2-1]
add rbx,4                               ;rbx = &a[i][k+1]
lea rsi,[rsi+r14*4]                     ;rsi = &b[k+1][j]
dec r10                                 ;k -= 1
jnz Loop3                               ;重复直到完成
vmovups zmmword ptr[rcx],zmm2           ;保存 c[i][j:j+NSE-1]
vmovups zmmword ptr[rcx+64],zmm3        ;保存 c[i][j+NSE:j+NSE*2-1]
add r9,NSE*2                            ;j += NSE * 2
add rcx,NSE*2*4                         ;rcx = &c[i][j+NSE*2]
jmp Loop2

; 计算 c[i][j:j+NSE-1]
@@:     lea r11,[r9+NSE]                        ;r11 = j + NSE
cmp r11,r14
ja @F                                   ;如果 j + NSE > c_ncols 则跳转
mov rbx,rdi                             ;rbx = &a[i][0]
lea rsi,[r8+r9*4]                       ;rsi = &b[0][j]
vxorps zmm2,zmm2,zmm2                   ;c_vals[i][j:j+NSE-1] = 0
mov r10,r15                             ;k = a_ncols
align 16

Loop4:  vbroadcastss zmm0,real4 ptr [rbx]       ;广播 a[i][k]
vfmadd231ps zmm2,zmm0,zmmword ptr [rsi] ;zmm2 += a[i][k] * b[k][j:j+NSE-1]
add rbx,4                               ;rbx = &a[i][k+1]
lea rsi,[rsi+r14*4]                     ;rsi = &b[k+1][j]
dec r10                                 ;k -= 1
jnz Loop4                               ;重复直到完成
vmovups zmmword ptr[rcx],zmm2           ;保存 c[i][j:j+NSE-1]
add r9,NSE                              ;j += NSE
add rcx,NSE*4                           ;rcx = &c[i][j+NSE]
jmp Loop2

; 计算 c[i][j:j+NRC] (NRC 为剩余列数)
@@:     test r12,r12                            ;num_residual_cols == 0?
jz Loop1                                ;如果是则跳转
mov rbx,rdi                             ;rbx = &a[i][0]
lea rsi,[r8+r9*4]                       ;rsi = &b[0][j]
vxorps zmm2,zmm2,zmm2                   ;c_vals[i][j:j+NRC] = 0
mov r10,r15                             ;k = a_ncols
align 16

Loop5:  vbroadcastss zmm0,real4 ptr [rbx]       ;广播 a[i][k]
vmovups zmm1{k1},zmmword ptr [rsi]      ;加载 b[k][j:j+NRC]
vfmadd231ps zmm2,zmm0,zmm1              ;zmm2 += a[i][k] * b[k][j:j+NRC]
add rbx,4                               ;rbx = &a[i][k+1]
lea rsi,[rsi+r14*4]                     ;rsi = &b[k+1][j]
dec r10                                 ;k -= 1
jnz Loop5                               ;重复直到完成
```

# 示例 Ch18_04

清单 18-4 中展示的源代码是示例 Ch16_02 中 AVX2 矩阵乘法源代码的修改版本。在其序言之后，函数 `MatrixMulF32_Aavx512()` 使用三条 `mov` 指令，分别将 `c_nrows`、`c_ncols`（`b_ncols`）和 `a_ncols` 加载到寄存器 `R13`、`R14` 和 `R15` 中。下一个代码块包含用于计算处理剩余列时矩阵元素加载和存储所需掩码的指令。该块以指令对 `mov r12,r14` 和 `and r12,NSE_MOD` 开始，用于计算 `num_residual_cols`。随后的 `mov r9,rcx` 指令将寄存器 `RCX`（参数值 `c`）保存到 `R9` 中，以备后用。接下来的四条指令计算 `2 ** num_residual_cols - 1`。该值对应于剩余列加载和存储所需的掩码。请注意，变量左移指令 `shl eax,cl` 需要将位数加载到寄存器 `CL` 中。这就是之前保存寄存器 `RCX` 的原因。在计算出 `2 ** num_residual_cols - 1` 之后，`MatrixMulF32_Aavx512()` 使用 `kmovw k1,eax` 将掩码保存到操作掩码寄存器 `K1` 中。随后的 `mov rcx,r9` 指令将寄存器 `RCX` 恢复为其原始值。然后 `RAX` 被初始化为索引变量 `i`。

`MatrixMulF32_Aavx512()` 中的矩阵乘法计算代码使用了多个 for 循环。最外层的 for 循环 `Loop1` 对矩阵 `c` 中的每一行进行索引。此循环的执行始于一个测试 `i >= c_nrows` 的代码块。如果此表达式为真，则矩阵乘法完成。随后的指令对 `mov rdi,rdx` 和 `lea rdx,[rdx+r15*4]`，将 `RDI` 加载为 `&a[i][0]`，并将 `RDX` 加载为 `&a[i+1][0]`。寄存器 `RDI` 和 `RDX` 包含当前和下一次 `Loop1` 迭代所需的矩阵 `a` 中行的地址（寄存器 `RDX` 本可以稍后更新，但在此处更新是为了靠近 `mov rdi,rdx` 指令，因为这些指令是相关的）。`xor r9,r9` 指令将 `R9` 初始化为零，并用作索引变量 `j`。

下一级 for 循环 `Loop2` 遍历矩阵 `c` 当前行的列。`Loop2` 的每次迭代都以一个指令序列开始，该序列检查 `j + NSE * 2 > c_ncols` 是否为真。使用 `NSE * 2` 而不是 `NSE`（16）的原因是 `MatrixMulF32_Aavx512()` 中的第一个计算 for 循环（`Loop3`）使用 `NSE * 2` 个元素计算行-列内积。稍后将详细介绍这一点。如果 `j + NSE * 2 > c_ncols` 为假，则随后的代码块将 `&a[i][0]` 加载到 `RBX` 中，并将 `&b[0][j]` 加载到 `RSI` 中。接下来的两条指令 `vxorps zmm2,zmm2,zmm2` 和 `vxorps zmm3,zmm3,zmm3` 将元素 `c_vals[i][j:j+NSE-1]` 和 `c_vals[i][j+NSE:j+NSE*2-1]` 初始化为零。

`Loop3` 的每次迭代都以一条 `vbroadcastss zmm0,real4 ptr [rbx]` 指令开始，该指令将 `a[i][k]` 广播到寄存器 `ZMM0` 中的每个元素。随后的指令对 `vfmadd231ps zmm2,zmm0,zmmword ptr [rsi]` 和 `vfmadd231ps zmm3,zmm0,zmmword ptr [rsi+64]`，分别计算 `c_vals[i][j:j+NSE-1] += a[i][k] * b[k][j:j+NSE-1]` 和 `c_vals[i][j+NSE:j+NSE*2-1] += a[i][k] * b[k][j+NSE:j+NSE*2-1]`。请注意，这两条 `vfmadd231ps` 指令共同计算了 32 个行-列内积之和，而单条 `vfmadd231ps` 指令仅能计算 16 个行-列乘积之和。这样做将 `Loop3` 的执行次数从 `a_ncols` 减少到 `a_ncols / 2`，从而提高了性能，因为执行的 for 循环跳转次数更少。它还有助于在包含两个 AVX-512 FMA 执行单元的处理器上并行执行 `vfmadd231ps` 指令。如 `Loop3` 所示，增加 for 循环每次迭代期间执行的计算数量是一种称为部分循环展开的优化技术。

For 循环 `Loop3` 重复执行，直到矩阵 `c` 的第 `i` 行中剩余少于 32 列。`Loop3` 之后的代码块测试 `j + NSE > c_ncols`。如果为真，则第 `i` 行中至少剩余 16 列。然后，for 循环 `Loop4` 中的代码使用单条 `vfmadd231ps` 指令计算 `c[i][j:j+NSE-1]`。执行 `Loop4` 之后，`MatrixMulF32_Aavx512()` 使用 `test r12,r12` 指令测试 `num_residual_cols == 0`。如果为假，`Loop5` 计算矩阵元素 `c[i][j:j+NRC]`（`NRC = num_residual_cols`）的行-列乘积之和。请注意，`Loop5` 中的 `vmovups` 指令使用先前在操作掩码寄存器 `K1` 中计算的掩码，有选择地加载元素 `b[k][j:j+NRC]` 并保存元素 `c[i][j:j+NRC]`。以下是源代码示例 Ch18_04 的结果：

```
Results for MatrixMulF32

Matrix compare passed

Results saved to file Ch18_04_MatrixMulF32_LITHIUM.txt

Running benchmark function MatrixMulF32_bm - please wait

Benchmark times save to file Ch18_04_MatrixMulF32_bm_LITHIUM.csv
```

### 表 18-1

表 18-1 显示了示例 Ch18_04 的基准测试时间测量结果。该表还包含了函数 `MatrixMulF32_Iavx2()`、`MatrixMulF32_Aavx2()` 和 `MatrixMulF32_Iavx512()` 的基准测试时间测量结果，以供比较。所有测量均使用 250 × 250 的矩阵进行。从表 18-1 中的数据可以看出，矩阵乘法算法的 AVX-512 实现明显快于其 AVX2 对应实现。需要注意的是，当目标矩阵至少包含 32 列时，函数 `MatrixMulF32_Aavx512()` 中的源代码能提供更好的性能。当然，它也可以用于计算较小矩阵的乘积。

矩阵乘法（单精度）执行时间（微秒）

| 源代码示例 | 函数名称 | Intel i5-11600K |
| --- | --- | --- |
| Ch05_02 | `MatrixMulF32_Iavx2()` | 1380 |
| Ch16_02 | `MatrixMulF32_Aavx2()` | 1376 |
| Ch08_05 | `MatrixMulF32_Iavx512()` | 713 |
| Ch18_04 | `MatrixMulF32_Aavx512()` | 653 |

# 矩阵（4 x 4）向量乘法

在第 8 章中，您学习了如何使用 4 × 4 矩阵、4 × 1 向量数组以及 AVX-512 SIMD C++ 内联函数执行矩阵-向量乘法（参见示例 Ch08_07）。本章的下一个源代码示例名为 Ch18_05，演示了如何使用 AVX-512 汇编语言指令执行相同的计算。清单 18-5 显示了示例 Ch18_05 的汇编语言源代码。在检查此代码之前，您可能需要回顾图 5-5 中显示的公式以及清单 5-6 中结构体 `Vec4x1_F32` 的定义，因为本示例中再次使用了这两者。

```assembly
;-------------------------------------------------
;               Ch18_05_fasm.asm
;-------------------------------------------------
ConstVals   segment readonly align(64) 'const'

; 矩阵置换索引
MatIndCol0  dword 0, 4, 8, 12, 0, 4, 8, 12, 0, 4, 8, 12, 0, 4, 8, 12
MatIndCol1  dword 1, 5, 9, 13, 1, 5, 9, 13, 1, 5, 9, 13, 1, 5, 9, 13
```

# AVX-512 矩阵-向量乘法示例

## 数据定义

```assembly
MatIndCol2  dword 2, 6, 10, 14, 2, 6, 10, 14, 2, 6, 10, 14, 2, 6, 10, 14
MatIndCol3  dword 3, 7, 11, 15, 3, 7, 11, 15, 3, 7, 11, 15, 3, 7, 11, 15

; 向量置换索引
VecIndW     dword 0, 0, 0, 0, 4, 4, 4, 4, 8, 8, 8, 8, 12, 12, 12, 12
VecIndX     dword 1, 1, 1, 1, 5, 5, 5, 5, 9, 9, 9, 9, 13, 13, 13, 13
VecIndY     dword 2, 2, 2, 2, 6, 6, 6, 6, 10, 10, 10, 10, 14, 14, 14, 14
VecIndZ     dword 3, 3, 3, 3, 7, 7, 7, 7, 11, 11, 11, 11, 15, 15, 15, 15

ConstVals   ends
```

## 代码实现

函数原型声明如下：
`extern "C" void MatVecMulF32a_Aavx512(Vec4x1_F32* vec_b, const float* m, const Vec4x1_F32* vec_a, size_t num_vec);`

```assembly
;--------------------------------------------------------------------------
NVPI    equ     4                           ;每次迭代处理的向量数

.code

MatVecMulF32a_Aavx512 proc

test r9,r9
jz Done                             ;如果 `num_vec` 为零则跳转

test rcx,3fh
jnz Done                            ;如果 `vec_b` 未 64 字节对齐则跳转

test rdx,3fh
jnz Done                            ;如果 `m` 未 64 字节对齐则跳转

test r8,3fh
jnz Done                            ;如果 `vec_a` 未 64 字节对齐则跳转

; 加载矩阵和向量置换索引
vmovdqa32 zmm16,zmmword ptr [MatIndCol0]    ;m 列 0 索引
vmovdqa32 zmm17,zmmword ptr [MatIndCol1]    ;m 列 1 索引
vmovdqa32 zmm18,zmmword ptr [MatIndCol2]    ;m 列 2 索引
vmovdqa32 zmm19,zmmword ptr [MatIndCol3]    ;m 列 3 索引
vmovdqa32 zmm24,zmmword ptr [VecIndW]       ;W 分量索引
vmovdqa32 zmm25,zmmword ptr [VecIndX]       ;X 分量索引
vmovdqa32 zmm26,zmmword ptr [VecIndY]       ;Y 分量索引
vmovdqa32 zmm27,zmmword ptr [VecIndZ]       ;Z 分量索引

; 加载源矩阵 m 并置换每列的 4 个副本
vmovaps zmm0,zmmword ptr [rdx]      ;zmm0  = 矩阵 m
vpermps zmm20,zmm16,zmm0            ;zmm20 = m 列 0 (4x)
vpermps zmm21,zmm17,zmm0            ;zmm21 = m 列 1 (4x)
vpermps zmm22,zmm18,zmm0            ;zmm22 = m 列 2 (4x)
vpermps zmm23,zmm19,zmm0            ;zmm23 = m 列 3 (4x)

mov rax,-NVPI                       ;rax = i
mov r10,-64                         ;r10 = vec_a 和 vec_b 的偏移量

align 16
Loop1:  add rax,NVPI                        ;i += NVPI
add r10,64                          ;更新向量数组偏移量
mov r11,r9                          ;r11 = num_vec
sub r11,rax                         ;r11 = num_vec - i
cmp r11,NVPI
jb @F                               ;如果 `num_vec - i` < `NVPI` 则跳转

align 16
Loop2:  vbroadcastss xmm0,real4 ptr [r8+r10]        ;xmm0 = vec_a[i] W 分量
vbroadcastss xmm1,real4 ptr [r8+r10+4]      ;xmm1 = vec_a[i] X 分量
vbroadcastss xmm2,real4 ptr [r8+r10+8]      ;xmm2 = vec_a[i] Y 分量
vbroadcastss xmm3,real4 ptr [r8+r10+12]     ;xmm3 = vec_a[i] Z 分量
vmulps xmm4,xmm20,xmm0                      ;xmm4  = m 列 0 * W
vfmadd231ps xmm4,xmm21,xmm1                 ;xmm4 += m 列 1 * X
vfmadd231ps xmm4,xmm22,xmm2                 ;xmm4 += m 列 2 * Y
vfmadd231ps xmm4,xmm23,xmm3                 ;xmm4 += m 列 3 * Z
vmovaps xmmword ptr [rcx+r10],xmm4          ;保存 vec_b[i]
add r10,16                                  ;偏移量 += 16
inc rax                                     ;i += 1
cmp rax,r9
jb Loop2                                    ;如果 i < num_vec 则跳转

Done:   vzeroupper
ret

MatVecMulF32a_Aavx512 endp
end
```

列表 18-5 示例 Ch18_05

列表 18-5 以定义包含常量值的自定义内存段（或节）开始。创建自定义段的原因是，普通的 MASM `.const` 段按 16 字节边界对齐，而本例中的代码使用 `vmovdqa32` 指令加载 512 位宽的 SIMD 常量。语句 `ConstVals segment readonly align(64) 'const'` 定义了一个名为 `ConstVals` 的内存段，其中包含只读数据。`align(64)` 参数指示 MASM 将该内存段按 64 字节边界对齐。`'const'` 参数指定 MASM 应将 `ConstVals` 中定义的数据与其他 `'const'` 段合并（在本例中，此处可使用任何名称，但 `'const'` 是 MASM 的默认值）。

内存段 `ConstVals` 包含一系列 512 位宽的值，这些值包含双字置换索引。第一组值 `MatIndCol0` 到 `MatIndCol3` 包含转置 4 × 4 单精度浮点值矩阵所需的索引。第二组值 `VecIndW` 到 `VecIndZ` 包含重新排列四个 4 × 1 向量分量的索引。向量置换索引之后是语句 `ConstVals ends`，表示段 `ConstVals` 的结束。

### 函数执行与索引加载
函数 `MatVecMulF32a_Aavx512()` 开始执行时，会进行一系列检查，以验证 `num_vec` 的大小以及参数 `vec_a`、`vec_b` 和 `m` 的 64 字节对齐情况。下一个代码块使用四条 `vmovdqa32` 指令分别将 `MatIndCol0` 到 `MatIndCol3` 加载到寄存器 ZMM16–ZMM19 中。随后是一个代码块，也使用四条 `vmovdqa32` 指令将 `VecIndW` 到 `VecIndZ` 加载到寄存器 ZMM24–ZMM27 中。

加载置换索引后，`MatVecMulF32a_Aavx512()` 使用 `vmovaps zmm0,zmmword ptr [rdx]` 将矩阵 `m` 加载到寄存器 ZMM0 中。接下来的 `vpermps zmm20,zmm16,zmm0` 指令将矩阵 `m` 列 0 的四个副本加载到寄存器 ZMM20 中。随后是一组三条 `vpermps` 指令，分别将列 1、2 和 3 的四个副本加载到寄存器 ZMM21、ZMM22 和 ZMM23 中，如图 18-1 所示。

![](img/519226_1_En_18_Fig1_HTML.png)

图 18-1：使用 `vpermps` 进行矩阵列置换

### 主循环 `Loop1`
`Loop1` 的每次迭代都以 `add rax,NVPI` 指令开始，该指令计算 `i += NVPI`（`NVPI` = 每次迭代处理的向量数）。下一条指令 `add r10,64` 更新 R10，使其包含数组 `vec_a` 和 `vec_b` 中接下来四个向量的正确偏移量。随后是一个代码块，如果 `num_vec - i < NVPI` 为真（即剩余向量少于 `NVPI` 个），则终止 `Loop1`。

接下来的 `vmovaps zmm4,zmmword ptr [r8+r10]` 指令将向量 `vec_a[i:i+3]` 加载到寄存器 ZMM4 中。然后使用一系列 `vpermps` 指令重新排列这些向量的 X、Y、W 和 Z 分量。图 18-2 更详细地说明了此操作。

![](img/519226_1_En_18_Fig2_HTML.png)

图 18-2：使用 `vpermps` 进行向量分量置换

向量分量置换之后，`MatVecMulF32a_Aavx512()` 使用一条 `vmulps` 和三条 `vfmadd231ps` 指令计算四个矩阵-向量乘积（即 `m * vec_a[i:i+3]`）。随后的 `vmovaps zmmword ptr [rcx+r10],zmm4` 将计算出的矩阵-向量乘积保存到 `vec_b[i:i+3]`。

### 后续处理与测试结果
执行完 for 循环 `Loop1` 后，是另一个名为 `Loop2` 的 for 循环。该 for 循环使用 FMA 算术处理任何剩余向量。请注意，for 循环 `Loop2` 使用一系列 `vbroadcastss` 指令创建 `vec_a[i].W`、`vec_a[i].X`、`vec_a[i].Y` 和 `vec_a[i].Z` 的打包版本。该循环还使用 `vmulps` 和 `vfmadd231ps` 计算 `m * vec_a[i]`。

以下是源代码示例 `Ch18_05` 的结果：

```
Results for MatrixVecMulF32

Test case #0
vec_b1:      304.0      564.0      824.0     1084.0
vec_b2:      304.0      564.0      824.0     1084.0

Test case #1
vec_b1:      764.0     1424.0     2084.0     2744.0
vec_b2:      764.0     1424.0     2084.0     2744.0

Test case #2
vec_b1:     1224.0     2284.0     3344.0     4404.0
vec_b2:     1224.0     2284.0     3344.0     4404.0

Test case #3
vec_b1:     1684.0     3144.0     4604.0     6064.0
vec_b2:     1684.0     3144.0     4604.0     6064.0

Test case #4
vec_b1:    11932.0    22452.0    32972.0    43492.0
vec_b2:    11932.0    22452.0    32972.0    43492.0

Test case #5
vec_b1:    17125.0    31705.0    46285.0    60865.0
vec_b2:    17125.0    31705.0    46285.0    60865.0

Test case #6
vec_b1:    12723.0    23873.0    35023.0    46173.0
vec_b2:    12723.0    23873.0    35023.0    46173.0

Test case #7
vec_b1:    15121.0    27871.0    40621.0    53371.0
vec_b2:    15121.0    27871.0    40621.0    53371.0

Test case #8
vec_b1:    13789.0    26039.0    38289.0    50539.0
vec_b2:    13789.0    26039.0    38289.0    50539.0

Test case #9
vec_b1:     9663.0    17873.0    26083.0    34293.0
vec_b2:     9663.0    17873.0    26083.0    34293.0

Running benchmark function MatrixVecMulF32_bm - please wait
Benchmark times save to file Ch18_05_MatrixVecMulF32_bm_LITHIUM.csv
```

# AVX-512 指令集优化示例

清单 18-5 中未显示函数 `MatVecMulF32b_Aavx512()`。函数 `MatVecMulF32a_Aavx512()` 和 `MatVecMulF32b_Aavx512()` 的唯一区别在于，后者使用指令 `vmovntps`（使用非临时提示存储打包的单精度浮点值）代替 `vmovaps` 来保存计算出的矩阵-向量乘积。回顾第 8 章的讨论，非临时内存提示会通知处理器，正在保存的数据不会立即被再次引用。这使得处理器可以（选择性地）绕过其常规的内存缓存层次结构，从而最大限度地减少缓存污染。

表 18-2 显示了源示例 Ch18_05 的基准测试时间测量结果。该表还显示了源代码示例 Ch08_07 的基准测试时间测量结果，以供比较。请注意，在示例 Ch08_07 和 Ch18_05 中，使用非临时 C++ SIMD 内联函数或汇编语言存储指令，由于最大限度地减少了缓存污染，性能均得到了显著提升（在当前示例中，处理器不会用计算出的向量更新其缓存层次结构，因为它已被告知这些数据不会立即被再次引用）。

表 18-2

矩阵-向量（4 × 4，4 × 1）乘法执行时间（微秒），1,000,000 个向量

| 源代码示例 | 函数名称 | 存储内联函数/指令 | Intel i5-11600K |
| --- | --- | --- | --- |
| Ch08_07 | `MatVecMulF32a_Iavx512()` | `_mm512_store_ps()` | 1111 |
| Ch08_07 | `MatVecMulF32b_Iavx512()` | `_mm512_stream_ps()` | 708 |
| Ch18_05 | `MatVecMulF32a_Aavx512()` | `vmovaps` | 1093 |
| Ch18_05 | `MatVecMulF32b_Aavx512()` | `vmovntps` | 694 |

### 信号处理

本章的最后一个源代码示例 Ch18_06 演示了使用 AVX-512 指令进行一维离散卷积。该示例如清单 18-6 所示，是源代码示例 Ch08_08 的汇编语言对应版本。在查看清单 18-6 中的源代码之前，您可能需要回顾一下示例 Ch08_08 的源代码以及第 6 章中解释一维离散卷积数学原理的相关章节。与之前的离散卷积源代码示例一样，示例 Ch18_06 中呈现的代码和计算具有一定的特殊性。如果您的编程兴趣不在此处，您可以浏览本节或直接跳到下一节。

```assembly
;-------------------------------------------------
;               Ch18_06_fasm.asm
;-------------------------------------------------
include 
;--------------------------------------------------------------------------
; extern "C" void Convolve1D_F32_Aavx512(float* y, const float* x,
;   const float* kernel, size_t num_pts, size_t kernel_size);
;--------------------------------------------------------------------------
NSE     equ     16                              ;ZMM 寄存器中 F32 元素的数量

.code
Convolve1D_F32_Aavx512 proc frame
CreateFrame_M CV_,0,0,rbx,rsi,r12,r13,r14
EndProlog_M

; 验证参数
    mov r10,qword ptr [rbp+CV_OffsetStackArgs]  ;r10 = kernel_size (ks)
    test r10,1
    jz Done                                 ;若 ks 为偶数则跳转
    cmp r10,3
    jb Done                                 ;若 ks < 3 则跳转

    mov r9,rcx                              ;r9 = y
    mov rdx,rdx                             ;r10 = x
    mov r8,r8                               ;r11 = kernel
    mov rsi,qword ptr [rbp+CV_OffsetStackArgs+8] ;rsi = num_pts

; 初始化常量
    mov r11,r10                             ;r11 = ks
    shr r11,1                               ;r11 = ks2 = ks / 2
    mov r14,r11                             ;r14 = ks2
    neg r14                                 ;r14 = -ks2
    mov r10,rsi                             ;r10 = num_pts
    sub r10,r11                             ;r10 = num_pts - ks2
    xor rax,rax                             ;i = 0

; 外层循环
Loop1:  cmp rax,r10
        jae Done                                ;若 i >= num_pts - ks2 则跳转

; 计算 y[i:i+NSE*2-1]
        lea r12,[rax+NSE*2]                     ;r12 = i + NSE * 2
        cmp r12,rsi
        jg @F                                   ;若 i + NSE * 2 > num_pts - ks2 则跳转

        vxorps zmm0,zmm0,zmm0                   ;y[i:i+NSE-1] = 0
        vxorps zmm1,zmm1,zmm1                   ;y[i+NSE:i+NSE*2-1] = 0
        mov rbx,r14                             ;k = -ks2
        align 16
Loop2a: mov r12,rax                             ;r12 = i
        sub r12,rbx                             ;r12 = i - k
        lea r13,[rbx+r11]                       ;r13 = k + ks2
        vbroadcastss zmm5,real4 ptr [r8+r13*4]              ;zmm2 = kernel[k+ks2]
        vfmadd231ps zmm0,zmm5,zmmword ptr [rdx+r12*4]       ;更新 y[i:i+NSE-1]
        vfmadd231ps zmm1,zmm5,zmmword ptr [rdx+r12*4+64]    ;更新 y[i+NSE:i+NSE*2-1]
        inc rbx                                 ;k += 1
        cmp rbx,r11
        jle Loop2a                              ;若 k <= ks2 则跳转

        vmovups zmmword ptr [rcx+rax*4],zmm0             ;保存 y[i:i+NSE-1]
        vmovups zmmword ptr [rcx+rax*4+64],zmm1         ;保存 y[i+NSE:i+NSE*2-1]
        add rax,NSE*2                                    ;i += NSE * 2
        jmp Loop1

; 计算 y[i:i+NSE-1]
@@:     lea r12,[rax+NSE]                       ;r12 = i + NSE
        cmp r12,r10
        jg @F                                   ;若 i + NSE > num_pts - ks2 则跳转

        vxorps zmm0,zmm0,zmm0                   ;y[i:i+NSE-1] = 0
        mov rbx,r14                             ;k = -ks2
        align 16
```

```
Loop2b: mov r12,rax                             ;r12 = i

sub r12,rbx                             ;r12 = i - k

lea r13,[rbx+r11]                       ;r13 = k + ks2

vbroadcastss zmm5,real4 ptr [r8+r13*4]          ;zmm2 = kernel[k+ks2]

vfmadd231ps zmm0,zmm5,zmmword ptr [rdx+r12*4]   ;更新 y[i:i+NSE-1]

inc rbx                                 ;k += 1

cmp rbx,r11

jle Loop2b                              ;若 k <= ks2 则跳转

vmovups zmmword ptr [rcx+rax*4],zmm0            ;保存 y[i:i+NSE-1]

add rax,NSE                                         ;i += NSE

jmp Loop1

; 计算 y[i:i+NSE/2-1]

@@:     lea r12,[rax+NSE/2]                     ;r12 = i + NSE / 2

cmp r12,r10

jg @F                                   ;若 i + NSE / 2 > num_pts - ks2 则跳转

vxorps ymm0,ymm0,ymm0                   ;y[i:i+NSE/2-1] = 0

mov rbx,r14                             ;k = -ks2

align 16

Loop2c: mov r12,rax                             ;r12 = i

sub r12,rbx                             ;r12 = i - k

lea r13,[rbx+r11]                       ;r13 = k + ks2

vbroadcastss ymm5,real4 ptr [r8+r13*4]          ;ymm2 = kernel[k+ks2]

vfmadd231ps ymm0,ymm5,ymmword ptr [rdx+r12*4]   ;更新 y[i:i+NSE/2-1]

inc rbx                                 ;k += 1

cmp rbx,r11

jle Loop2c                              ;若 k <= ks2 则跳转

vmovups ymmword ptr [rcx+rax*4],ymm0            ;保存 y[i:i+NSE/2-1]

add rax,NSE/2                                       ;i += NSE/2

jmp Loop1

; 计算 y[i:i+NSE/4-1]

@@:     lea r12,[rax+NSE/4]                     ;r12 = i + NSE / 4

cmp r12,r10

jg @F                                   ;若 i + NSE / 4 > num_pts - ks2 则跳转

vxorps xmm0,xmm0,xmm0                   ;y[i:i+NSE/4-1] = 0

mov rbx,r14                             ;k = -ks2

align 16

Loop2d: mov r12,rax                             ;r12 = i

sub r12,rbx                             ;r12 = i - k

lea r13,[rbx+r11]                       ;r13 = k + ks2

vbroadcastss xmm5,real4 ptr [r8+r13*4]          ;xmm2 = kernel[k+ks2]

vfmadd231ps xmm0,xmm5,xmmword ptr [rdx+r12*4]   ;更新 y[i:i+NSE/4-1]

inc rbx                                 ;k += 1

cmp rbx,r11

jle Loop2d                              ;若 k <= ks2 则跳转

vmovups xmmword ptr [rcx+rax*4],xmm0            ;保存 y[i:i+NSE/4-1]

add rax,NSE/4                                       ;i += NSE / 4

jmp Loop1

; 计算 y[i]

@@:     vxorps xmm0,xmm0,xmm0                   ;y[i] = 0

mov rbx,r14                             ;k = -ks2

align 16

Loop2e: mov r12,rax                             ;r12 = i

sub r12,rbx                             ;r12 = i - k

lea r13,[rbx+r11]                       ;r13 = k + ks2

vbroadcastss xmm5,real4 ptr [r8+r13*4]          ;xmm2 = kernel[k+ks2]

vfmadd231ss xmm0,xmm5,real4 ptr [rdx+r12*4]     ;更新 y[i]

inc rbx                                 ;k += 1

cmp rbx,r11

jle Loop2e                              ;若 k <= ks2 则跳转

vmovss real4 ptr [rcx+rax*4],xmm0               ;保存 y[i]

inc rax                                             ;i += 1

jmp Loop1

Done:   vzeroupper

DeleteFrame_M r12

ret

Convolve1D_F32_Aavx512 endp

;--------------------------------------------------------------------------

; extern "C" void Convolve1DKs5_F32_Aavx512(float* y, const float* x,

;   const float* kernel, size_t num_pts);

;--------------------------------------------------------------------------

;

; 注意：此函数要求 kernel_size = 5

;

;--------------------------------------------------------------------------

NSE     equ     16                              ;ZMM 寄存器中 F32 元素的数量

KS2     equ     2                               ;ks2 = ks / 2

.code

Convolve1DKs5_F32_Aavx512 proc frame

CreateFrame_M CV_,0,0,rbx,rsi,r12,r13,r14

EndProlog_M

; 验证参数

mov r10,qword ptr [rbp+CV_OffsetStackArgs]  ;r10 = num_pts

cmp r10,5

jb Done                                 ;若 num_pts < 5 则跳转

mov r9,rcx                              ;r9 = y

mov rdx,rdx                             ;r10 = x

mov r8,r8                               ;r11 = kernel

; 加载卷积核系数
```

# vbroadcastss x86-64 AVX-512 卷积循环优化示例

## 初始化

```asm
vbroadcastss zmm0,real4 ptr [r8]        ;zmm0 = kernel[0]

vbroadcastss zmm1,real4 ptr [r8+4]      ;zmm1 = kernel[1]

vbroadcastss zmm2,real4 ptr [r8+8]      ;zmm2 = kernel[2]

vbroadcastss zmm3,real4 ptr [r8+12]     ;zmm3 = kernel[3]

vbroadcastss zmm4,real4 ptr [r8+16]     ;zmm4 = kernel[4]

mov r10,rsi                             ;r10 = num_pts

sub r10,KS2                             ;r10 = num_pts - ks2

xor rax,rax                             ;i = 0
```

## 主循环

```asm
; 外层循环
Loop1:  cmp rax,r10
jae Done                                ;若 i >= num_pts - ks2 则跳转
```

### 计算 y[i:i+NSE*2-1]

```asm
; 计算 y[i:i+NSE*2-1]
lea r11,[rax+KS2]                       ;j = i + KS2
lea r12,[rax+NSE*2]                     ;r12 = i + NSE * 2
cmp r12,r10
jg @F                                   ;若 i + NSE * 2 > num_pts - ks2 则跳转

vmulps zmm5,zmm0,zmmword ptr [rdx+r11*4]         ;kernel[0] * x[j]
vfmadd231ps zmm5,zmm1,zmmword ptr [rdx+r11*4-4]         ;kernel[1] * x[j-1]
vfmadd231ps zmm5,zmm2,zmmword ptr [rdx+r11*4-8]         ;kernel[2] * x[j-2]
vfmadd231ps zmm5,zmm3,zmmword ptr [rdx+r11*4-12]        ;kernel[3] * x[j-3]
vfmadd231ps zmm5,zmm4,zmmword ptr [rdx+r11*4-16]        ;kernel[4] * x[j-4]

vmulps zmm16,zmm0,zmmword ptr [rdx+r11*4+64]            ;kernel[0] * x[j]
vfmadd231ps zmm16,zmm1,zmmword ptr [rdx+r11*4-4+64]     ;kernel[1] * x[j-1]
vfmadd231ps zmm16,zmm2,zmmword ptr [rdx+r11*4-8+64]     ;kernel[2] * x[j-2]
vfmadd231ps zmm16,zmm3,zmmword ptr [rdx+r11*4-12+64]    ;kernel[3] * x[j-3]
vfmadd231ps zmm16,zmm4,zmmword ptr [rdx+r11*4-16+64]    ;kernel[4] * x[j-4]

vmovups zmmword ptr [rcx+rax*4],zmm5             ;保存 y[i:i+NSE-1]
vmovups zmmword ptr [rcx+rax*4+64],zmm16         ;保存 y[i+NSE:i+NSE*2-1]
add rax,NSE*2                                    ;i += NSE * 2
jmp Loop1
```

### 计算 y[i:i+NSE-1]

```asm
; 计算 y[i:i+NSE-1]
@@:     lea r11,[rax+KS2]                       ;j = i + KS2
lea r12,[rax+NSE]                       ;r12 = i + NSE
cmp r12,r10
jg @F                                   ;若 i + NSE > num_pts - ks2 则跳转

vmulps zmm5,zmm0,zmmword ptr [rdx+r11*4]            ;kernel[0] * x[j]
vfmadd231ps zmm5,zmm1,zmmword ptr [rdx+r11*4-4]     ;kernel[1] * x[j-1]
vfmadd231ps zmm5,zmm2,zmmword ptr [rdx+r11*4-8]     ;kernel[2] * x[j-2]
vfmadd231ps zmm5,zmm3,zmmword ptr [rdx+r11*4-12]    ;kernel[3] * x[j-3]
vfmadd231ps zmm5,zmm4,zmmword ptr [rdx+r11*4-16]    ;kernel[4] * x[j-4]

vmovups zmmword ptr [rcx+rax*4],zmm5            ;保存 y[i:i+NSE-1]
add rax,NSE                                         ;i += NSE
jmp Loop1
```

### 计算 y[i:i+NSE/2-1]

```asm
; 计算 y[i:i+NSE/2-1]
@@:     lea r12,[rax+NSE/2]                     ;r12 = i + NSE / 2
cmp r12,r10
jg @F                                   ;若 i + NSE / 2 > num_pts - ks2 则跳转

vmulps ymm5,ymm0,ymmword ptr [rdx+r11*4]            ;kernel[0] * x[j]
vfmadd231ps ymm5,ymm1,ymmword ptr [rdx+r11*4-4]     ;kernel[1] * x[j-1]
vfmadd231ps ymm5,ymm2,ymmword ptr [rdx+r11*4-8]     ;kernel[2] * x[j-2]
vfmadd231ps ymm5,ymm3,ymmword ptr [rdx+r11*4-12]    ;kernel[3] * x[j-3]
vfmadd231ps ymm5,ymm4,ymmword ptr [rdx+r11*4-16]    ;kernel[4] * x[j-4]

vmovups ymmword ptr [rcx+rax*4],ymm5                ;保存 y[i:i+NSE/2-1]
add rax,NSE/2                                       ;i += NSE/2
jmp Loop1
```

### 计算 y[i:i+NSE/4-1]

```asm
; 计算 y[i:i+NSE/4-1]
@@:     lea r12,[rax+NSE/4]                     ;r12 = i + NSE / 4
cmp r12,r10
jg @F                                   ;若 i + NSE / 4 > num_pts - ks2 则跳转

vmulps xmm5,xmm0,xmmword ptr [rdx+r11*4]            ;kernel[0] * x[j]
vfmadd231ps xmm5,xmm1,xmmword ptr [rdx+r11*4-4]     ;kernel[1] * x[j-1]
vfmadd231ps xmm5,xmm2,xmmword ptr [rdx+r11*4-8]     ;kernel[2] * x[j-2]
vfmadd231ps xmm5,xmm3,xmmword ptr [rdx+r11*4-12]    ;kernel[3] * x[j-3]
vfmadd231ps xmm5,xmm4,xmmword ptr [rdx+r11*4-16]    ;kernel[4] * x[j-4]

vmovups xmmword ptr [rcx+rax*4],xmm5                ;保存 y[i:i+NSE/4-1]
add rax,NSE/4                                       ;i += NSE / 4
jmp Loop1
```

### 计算 y[i]

```asm
; 计算 y[i]
@@:     vmulss xmm5,xmm0,real4 ptr [rdx+r11*4]              ;kernel[0] * x[j]
```

# 第18章 程序清单与分析

## 程序清单 18-6

**示例 Ch18_06**

```assembly
vfmadd231ss xmm5,xmm1,real4 ptr [rdx+r11*4-4]       ;kernel[1] * x[j-1]

vfmadd231ss xmm5,xmm2,real4 ptr [rdx+r11*4-8]       ;kernel[2] * x[j-2]

vfmadd231ss xmm5,xmm3,real4 ptr [rdx+r11*4-12]      ;kernel[3] * x[j-3]

vfmadd231ss xmm5,xmm4,real4 ptr [rdx+r11*4-16]      ;kernel[4] * x[j-4]

vmovss real4 ptr [rcx+rax*4],xmm5                   ;保存 y[i]

inc rax                                             ;i += 1

jmp Loop1

Done:   vzeroupper

DeleteFrame_M r12

ret

Convolve1DKs5_F32_Aavx512 endp

end
```

## 函数分析

清单 18-6 包含两个函数定义。第一个函数`Convolve1D_F32_Aavx512()`使用可变宽度内核实现了一维离散卷积。第二个函数`Convolve1DKs5_F32_Aavx512()`同样实现了一维离散卷积，但针对五元素内核进行了优化。在其序言之后，函数`Convolve1D_F32_Aavx512()`验证了参数`num_pts`和`kernel_size`。参数验证之后的代码块包含以下指令：将`R11`初始化为`ks2 = kernel_size / 2`，将`RSI`初始化为`num_pts - ks2`，将`R14`初始化为`-ks2`，并将`RAX`（索引变量`i`）初始化为`ks2`。`Convolve1D_F32_Aavx512()`中最外层的 for 循环名为`Loop1`，它会重复执行，直到输入信号数组 x 中的所有数据点都被处理完毕。

在函数`Convolve1D_F32_Aavx512()`中，一维离散卷积的计算代码部分被划分为五个部分。在`Loop1`的一次迭代中执行的代码部分取决于剩余输入信号点的数量。如果剩余 32 个或更多输入信号点（即`i + NSE * 2 > num_pts - ks2`为假），则第一个代码部分`Loop2a`计算`y[i:i+NSE*2-1]`（`NSE` = 16）。与你本章前面看到的矩阵乘法示例类似，for 循环`Loop2a`使用 512 位宽的操作数和双`vfmadd231ps`指令来执行所需的 FMA 计算。`Loop2a`完成后，函数`Convolve1D_F32_Aavx512()`使用两条`vmovups`指令来保存`y[i:i+NSE*2-1]`。`add rax,NSE*2`指令计算`i += NSE * 2`，用于`Loop1`的下一次迭代。

下一个代码部分`Loop2b`同样利用 512 位宽的 SIMD 操作数，但使用单条`vfmadd231ps`指令来计算`y[i:i+NSE-1]`。此代码部分仅在剩余信号点数量介于 16 到 31 之间时执行。执行`Loop2b`之后，`Convolve1D_F32_Aavx512()`使用单条`vmovups`指令来保存`y[i:i+NSE-1]`。随后的`add rax,NSE`指令计算`i += NSE`，用于`Loop1`的下一次迭代。其余三个代码部分`Loop2c`、`Loop2d`和`Loop2e`的逻辑和结构模仿了`Loop2a`和`Loop2b`。这些代码部分分别使用 256 位宽、128 位宽和标量操作数来计算信号点`y[i:i+NSE/2-1]`、`y[i:i+NSE/4-1]`和`y[i]`。

函数`Convolve1DKs5_F32_Aavx512()`也计算一维离散卷积，并针对五元素卷积核进行了优化。函数`Convolve1DKs5_F32_Aavx512()`与函数`Convolve1D_F32_Aavx512()`的主要区别在于，前者使用`vmulps`和`vfmadd231ps`指令序列而非 for 循环来执行所需计算。函数`Convolve1DKs5_F32_Aavx512()`可以使用指令序列而非 for 循环，因为卷积核的大小始终是五个元素。请注意，如果使用包含非五个元素的卷积核调用函数`Convolve1DKs5_F32_Aavx512()`，它将计算出无效的输出信号。

以下是源代码示例 Ch18_06 的结果：

```
Executing Convolve1D_F32()

Results saved to file Ch18_06_Convolve1D_F32_Results_LITHIUM.csv

Running benchmark function Convolve1D_F32_bm - please wait

Benchmark times saved to file Ch18_06_Convolve1D_F32_bm_LITHIUM.csv
```

# 19. SIMD 使用与优化指南

表 18-3 显示了源代码示例 `Ch18_06` 的基准测试计时测量结果。该表还显示了源代码示例 `Ch08_08` 的基准测试计时测量结果，以供比较。这些测量使用了一个包含 1,000,000 个元素的输入信号数组和一个五元素卷积核。与你本章前面看到的矩阵乘法示例类似，当信号数组包含至少 32 个可用元素时，函数 `Convolve1D_F32_Aavx512()` 和 `Convolve1DKs5_F32_Aavx512()` 能实现更好的性能，因为可以利用 AVX-512 指令。

**表 18-3**
一维离散卷积（单精度）执行时间（微秒）

| 源代码示例 | 函数名称 | Intel i5-11600K |
| --- | --- | --- |
| `Ch08_08` | `Convolve1D_F32_Iavx512()` | 242 |
| `Ch08_08` | `Convolve1DKs5_F32_Iavx512()` | 200 |
| `Ch18_06` | `Convolve1D_F32_Aavx512()` | 213 |
| `Ch18_06` | `Convolve1DKs5_F32_Aavx512()` | 177 |

## 总结

表 18-4 总结了本章介绍的 x86 汇编语言指令。该表还包含了密切相关的指令。在继续下一章之前，请确保你理解了表 18-4 中所示每条指令执行的计算或操作。

**表 18-4**
第 18 章 x86 汇编语言指令总结

| 指令助记符 | 描述 |
| --- | --- |
| `vextractf[32x4&#124;32x8]` | 提取打包的单精度浮点元素 |
| `vextractf[64x2&#124;64x4]` | 提取打包的双精度浮点元素 |
| `vmovntp[d&#124;s]` | 使用非临时提示存储打包的浮点值 |
| `vpermp[d&#124;s]` | 排列打包的浮点元素 |
| `vpermilp[d&#124;s]` | 在通道内排列打包的浮点元素 |

如果你已经读到这里，恭喜你。我希望你的 x86-AVX SIMD 之旅既富有启发性又值得。我想用一章来简要讨论一些关于 x86-AVX SIMD 使用和代码优化的指南与技术，以此作为本书的结尾。第一部分介绍了一些 x86-AVX SIMD 软件开发的指南。本节还概述了你在使用 C++ SIMD 内联函数与汇编语言时应该考虑的几个因素。本章的第二部分阐明了一些关于 SIMD 代码开发和工作流程的通用指南。最后一部分列出了几种 x86-AVX SIMD 代码优化的技术。

在本章中，我将使用术语`显式 SIMD`来表示直接使用 C++ SIMD 内联函数执行计算的函数或算法。该术语也涵盖了开发者编写的、使用 x86-AVX 指令的 x86-64 汇编语言函数。非显式 SIMD 函数是指那些在编码时不使用任何 C++ SIMD 内联函数的函数。请注意，后一组中的函数可能包含由 C++ 编译器自动生成的 x86-AVX（或 x86-SSE）SIMD 指令。

## SIMD 使用指南

本书中提供的讨论和源代码示例旨在帮助您理解 SIMD 技术以及 x86-AVX 的计算能力。此时，您可能会问自己，在开发使用数组或矩阵的新算法时，是否应该始终使用显式 SIMD 代码。或者您可能想知道是否应该重构现有代码库，使其充分利用显式 SIMD 代码。对于这两个问题，答案都是响亮的“不”。

正如引言中所述，使用显式 SIMD 代码来加速计算密集型算法或函数性能的软件开发，应被视为一种必须审慎应用的专门化编程工具。即使对于精通 SIMD 技术和 x86-AVX 的软件开发人员来说，开发显式 SIMD 代码通常也需要额外的努力。SIMD 代码也可能更难调试和维护。使用显式 SIMD 代码通常需要在开发工作量、可维护性和性能提升之间进行权衡。

在许多项目中，仅在性能关键函数中使用显式 SIMD 代码是有意义的，在这些函数中，最终用户能直接受益于显式 SIMD 代码相比 C++ 编译器生成代码所带来的性能提升。例如，如果应用程序将结果保存到文件或数据库服务器上，最终用户可能不会注意到显式编码的 SIMD 函数带来的性能提升。另一方面，如果一个应用程序集成了显式编码的 SIMD 函数，显著减少了提供关键结果所需的时间或增强了实时响应能力，那么这就是 SIMD 开发的额外努力能为最终用户带来切实好处的例子。

本书中发布的源代码示例重点介绍了统计学、矩阵运算、图像处理和信号处理领域的知名算法。选择特定函数是为了说明各种 SIMD 指令和编码技术。尽管应用领域各不相同，但本书中发布的 SIMD 计算函数共享一个共同属性：它们都使用整数或浮点元素的数组或矩阵来执行计算。使用这些类型的数据结构和类型执行计算的函数通常适用于 SIMD 处理技术。

### C++ SIMD 内联函数或 x86 汇编语言

在阅读前面章节时，您可能曾问过自己，使用 C++ SIMD 内联函数还是 x86 汇编语言来编写显式 SIMD 算法更好。我认为两种选择都是可以接受的。两种语言都提供了加速算法性能的必要手段。此外，无论使用哪种语言，通常都会采用相似的 SIMD 编码模式。正如本书前面所述，大多数 x86-AVX C++ SIMD 内联函数都是底层 x86-AVX 汇编语言指令的简单封装。在少数并非如此的情况下，C++ SIMD 内联函数通常也会转换为一个简单的 x86-AVX 指令序列。

大多数软件开发人员认为汇编语言编程是一项艰巨的任务。然而，困难与不熟悉是不同的，我并非第一个阐述这一点的人。像任何编程语言一样，随着经验的积累，汇编语言编码会变得更容易。汇编语言还提供了更多提升性能的机会，这对于解决某些 SIMD 编程问题可能是必要的。对于非 SIMD 函数，汇编语言编码很少具有优势。然而，具备阅读和理解 x86-64 汇编语言代码的能力，对于 x86 SIMD 开发人员来说是一项宝贵且通常是必需的技能，尤其是在查阅描述每个 C++ SIMD 内联函数操作的文档时。如果您想检查并学习 C++ 编译器生成的汇编语言代码，这项技能也是必不可少的。

本书中发布的许多基准测试时间测量结果显示，使用 C++ SIMD 内联函数和 x86-64 汇编语言编写的相同算法，其结果相似。性能相似的主要原因是，在大多数情况下，采用了相同的编码安排来强调 C++ SIMD 内联函数使用与 x86-64 汇编语言之间的编程相似性。在少数源代码示例中，当使用 x86-64 汇编语言编写特定函数时，获得了适度的性能提升。根据我的经验，对于许多（但肯定不是全部）SIMD 函数，使用汇编语言可以带来性能提升。然而，试图榨取每纳秒性能的缺点是，这通常需要额外的开发工作。您为实现特定性能水平所付出的努力，应与下一节讨论的特定基准测试时间测量目标挂钩。

有一种开发场景，我会劝阻在项目中使用显式 SIMD 汇编语言代码，那就是当同一代码需要在多个平台（例如 Windows 和 Linux）上运行时。原因是，鉴于不同的开发工具和运行时调用约定，开发能在 Windows 和 Linux 上运行的汇编语言代码可能是一项挑战。有时，仅仅让符合 ISO 标准的 C++ 代码在这两个平台上工作就已经是挑战了。如果项目需要跨平台汇编语言开发，请仔细选择您的开发工具，以最大限度地减少编码工作和未来的维护成本。

无论您决定使用哪种语言，都应始终努力将任何显式编码的 SIMD 函数局部化，以最大限度地减少未来的维护工作。对于显式编码的 SIMD 计算函数，无论是公共类成员还是非类全局函数，都应使用标准数据类型（例如 `int`、`int32_t`、`int64_t`、`float`、`double` 等）或指向简单结构的指针作为参数和返回值。避免使用 C++ SIMD 内联数据类型（如 `__m128`、`__m256` 和 `__m512`）作为参数和返回值。正如本书前面所述，C++ SIMD 内联函数及其相关数据类型并未在任何 ISO C++11 或更高版本标准中定义（平台无关的 SIMD 数据类型可能会包含在未来的 ISO C++XX 标准中）。将显式 SIMD 函数局部化也将简化将来将代码移植到非 x86 平台的过程。

## SIMD 软件开发指南

在很大程度上，显式 SIMD 代码的开发与非 SIMD 代码并无不同。在开发 SIMD 算法时，您仍然需要执行常规的软件设计、编码和测试活动。然而，SIMD 开发通常需要额外的测试和基准测试来证实任何预期的性能提升。

本节的重点是 SIMD 软件开发的简单工作流程。该工作流程包含一些在执行非 SIMD 软件开发时有时不会执行的步骤。我并非声称所描述的工作流程是执行 SIMD 软件开发的唯一方法。相反，我建议您仔细阅读该工作流程，并期望您能针对特定项目或开发环境对其进行调整。以下是工作流程步骤：

*   识别适用于 SIMD 技术的函数

*   选择默认和显式 SIMD 指令集

*   建立基准测试时间目标

*   编写显式 SIMD 函数

*   对代码进行基准测试以衡量性能

*   优化显式 SIMD 代码

*   重复基准测试和优化步骤

本节的其余部分将更详细地讨论这些工作流程步骤。

### 识别适用于 SIMD 技术的函数

SIMD 软件开发的第一步是识别可能受益于 SIMD 实现的现有算法或函数。如前所述，最有可能从 SIMD 技术中获益的函数是那些使用数组或矩阵进行计算的函数。受 I/O 限制的函数（例如，由读写文件服务器、数据库服务器等引起的延迟）不太可能获得任何性能提升。在评估代码是否可能采用 SIMD 实现时，应重点关注那些预期 SIMD 实现能为最终用户（或整体应用性能）带来切实益处的算法或函数。例如，实现一种显式 SIMD 图像处理技术，使最终用户能够明显更快地看到结果图像，这是值得考虑的。无论是 IDE 集成的还是外部的性能分析工具，都可能有助于评估函数是否适合进行 SIMD 转换。

如果你正在开发一个新的算法或函数，请从创建非显式 SIMD 代码开始。这有两个原因。首先，调试非显式 SIMD 函数通常比调试显式 SIMD 函数更容易。其次，一旦非显式函数正常工作，它可以作为结果正确性和基准测试的基线。当特定的 x86-AVX 指令集扩展不受支持时，此函数也可以用作默认函数。稍后会详细介绍这一点。

### 选择默认和显式 SIMD 指令集

下一步是确定你的代码将使用的默认和 SIMD 指令集扩展。默认指令集扩展就是 C++ 编译器用于代码生成的 x86 指令集。这里的选择主要取决于你的目标用户。如果你正在为 Windows 或 Linux 开发主流应用程序，你可能希望或需要为 C++ 编译器选择一个非 x86-AVX 的指令集扩展。采用这种方法的一个令人信服的原因是，已安装的 PC 设备中仍有许多处理器的设备不支持 AVX、AVX2 或 AVX-512。如果你正在开发一个针对近期上市的工作站或服务器的专用应用程序，你可以选择 AVX 或 AVX2 作为默认的 SIMD 指令集扩展。为 Visual C++ 和 GNU C++ 选择特定指令集扩展所需的编译器开关在附录 A 中进行了回顾。

一旦你选择了默认的 SIMD 指令集扩展，你需要决定在你的代码中使用哪个（些）SIMD 指令集扩展。对于一个主流的 Windows 或 Linux 应用程序，将 SSE2 指定为默认的 SIMD 指令集扩展，并在你自己的显式 SIMD 代码中使用 AVX2 C++ SIMD 内联函数或 AVX2 汇编语言指令，这并非不合理。对于专用的工作站或服务器应用程序，你可以选择 AVX2 作为编译器的默认指令集，并显式编写 AVX-512 函数。

本书中已经多次提到这一点，但值得再次重申：你的应用程序必须验证主机处理器是否支持任何必需的 x86 指令集扩展。例如，如果你已将 C++ 编译器配置为使用 AVX2 指令，你应该在应用程序启动时（可能在 `main()` 函数内部）测试是否存在此指令集扩展。在程序安装期间包含对 AVX2 或任何其他必需的 x86 指令集扩展的测试也可能是个好主意。这样做允许安装程序在程序安装到具有不兼容处理器的计算机上时显示用户友好的错误消息。

你的应用程序还应该执行运行时检查，以确保根据主机处理器的能力执行适当的函数。例如，假设你正在开发一个执行图像处理操作的应用程序。你决定将 C++ 编译器配置为生成 SSE2 指令，但希望最终用户能在支持 AVX2 的处理器上获得性能提升。在这种情况下，你的应用程序应包含两个执行相同图像处理操作的函数。第一个（或基线）函数应使用标准 C++ 语句（即非显式 SIMD 代码）编写。第二个函数可以包含显式 SIMD 代码，可以是 AVX2 C++ SIMD 内联函数或 AVX2 汇编语言指令。当需要执行图像处理操作时，你的程序可以测试一个简单的布尔标志，该标志可以在应用程序启动时初始化。然后，你的应用程序将根据此标志的状态调用基线函数或显式编码的 AVX2 函数。

### 建立基准测试时间目标

在选择默认和显式 SIMD 指令集之后，为你的显式 SIMD 函数建立一些基准测试时间目标。尽量使用明确且可量化的目标。例如，函数 `Foo_Iavx2()` 必须在 `x` 毫秒内完成其计算，或者比基线函数 `Foo_Cpp()` 快 `x` 个百分点。

### 编写显式 SIMD 函数

一旦你建立了基准测试时间目标，就可以编写你的显式 SIMD 函数了。正如本节前面提到的，将显式 SIMD 代码局部化以避免未来的维护挑战通常是一个良好的编程实践。

### 对代码进行基准测试以衡量性能

下一个工作流步骤是对你的显式 SIMD 函数和对应的基线函数进行基准测试时间测量。有几种方法可以做到这一点。一种方法是使用简单的软件秒表，例如本书许多源代码示例中使用的 `BmThreadTimer` 类。这种方法的优点是它不需要任何特殊的驱动程序、编译器设置或第三方工具来执行必要的时间测量。为了获得更精确的时间测量和/或深入了解潜在的 SIMD 软件瓶颈，附录 B 中列出的某个性能分析工具可能会有所帮助。

### 优化显式 SIMD 代码

在此工作流阶段，尝试不同的 C++ SIMD 内联函数或 x86-AVX 汇编语言指令以及不同的序列。这样做的原因是不同的 x86-AVX 指令或 x86-AVX 指令序列有时会产生不同的性能结果。你还应该尝试本章后面讨论的优化技术。在执行显式 SIMD 函数优化时，重点关注性能关键型 for 循环内的代码块。优化执行一次性数据初始化或转换操作的代码块不太可能导致性能显著提升。

### 重复基准测试和优化步骤

工作流的最后一个阶段是重复基准测试和优化步骤，直到你达到基准测试时间目标，或者持续的优化尝试未能产生任何有意义的性能提升。如果显式编码的 SIMD 函数未能产生足够的性能提升，请考虑不使用它，以避免未来的维护任务。

## 优化指南与技巧

本节介绍了一些可用于提升显式 SIMD 代码性能的优化指南与技巧。这些指南与技巧同样适用于显式 SIMD 函数的初始编码阶段。

在介绍具体指南与技巧之前，有必要先说明几点。首先，本节讨论的指南与技巧适用于在支持 x86-AVX 的 x86 处理器上执行的 SIMD 代码。然而，不同的 x86 微架构有时会表现出不同的 x86-AVX 性能特征。这意味着，某项推荐的优化技术可能在某款特定处理器微架构上提升性能，但在另一款处理器上却无法带来任何性能提升（甚至可能降低性能）。请务必通过基准测试计时测量来确认任何性能提升。如果资源允许，建议使用 AMD 和 Intel 的多款处理器进行基准测试计时测量。

其次，本节讨论的任何建议都无法改善设计不当或低劣的 SIMD 算法的性能。算法的设计往往是决定其最终性能的最关键因素。最后，我将本节内容限定在基本的优化指南与技巧范围内。本文无意对 x86-AVX SIMD 优化进行全面探讨。要完成这样的探讨，至少需要几个冗长的章节，甚至可能需要一整本书。根据您的具体目标，您可能需要查阅附录 B 中列出的 AMD 和 Intel 优化参考手册，以获取更多关于 x86-AVX SIMD 代码优化的信息。

### 通用技巧

以下通用技巧可用于提升 x86 SIMD 代码的性能：

*   使用 C++ `alignas(n)` 说明符，确保 SIMD 常量、小型数组、简单结构等按自然边界对齐。
*   使用 `_aligned_malloc()` 和 `_aligned_free()`（Windows）或 `aligned_alloc()` 和 `free()`（Linux）来动态分配和释放正确对齐的数组和矩阵的存储空间（参见源代码文件 `OS.h` 和 `AlignedMem.h`）。
*   当已知 SIMD 数据已正确对齐时，使用对齐的加载和存储指令。
*   优先使用单精度浮点值而非双精度浮点值。与使用单精度浮点值的算法相比，使用双精度浮点值的算法会消耗更多的缓存空间和内存带宽。
*   使用非临时存储（例如 `_mm256_stream_ps()` 或 `vmovntps`）来最小化缓存污染（参见示例 `Ch08_07` 和 `Ch18_05`）。回顾一下，非临时存储向处理器提示：保存的数据不会立即再次被访问，这有助于最小化缓存污染。请务必对任何非临时存储的使用进行基准测试并验证其性能提升，因为错误使用非临时存储可能会降低性能。
*   按如下方式进行循环展开：
    *   考虑通过增加每次迭代中执行的 SIMD 操作数量来部分展开 for 循环（参见示例 `Ch18_04`）。例如，使用两个 `vfmadd231ps` 实例（或两次调用 `_mm256_fmadd_ps()`）每次迭代处理 16 个单精度元素，而不是使用单个 `_mm256_fmadd_ps()` 调用每次迭代处理 8 个元素。这样做可以使代码更好地利用大多数现代 x86 处理器上可用的多个 SIMD 执行单元。
    *   考虑完全展开迭代次数在编译时已知的小型 for 循环（参见示例 `Ch05_04` 和 `Ch16_03`）。这样做可以消除 for 循环控制指令，并便于直接编码常量，这通常能带来额外的性能提升。

需要注意的是，使用 C++ 时，编译器可能会自动部分或完全展开 for 循环。在手动展开 C++ SIMD 代码中的任何 for 循环之前，您可能需要检查编译器生成的汇编语言代码。同样重要的是要记住，循环展开会增加代码体积，过度展开可能会对性能产生不利影响。请务必测量您手动展开的 for 循环，以确认任何性能提升。

### 汇编语言优化技巧

以下部分包含可用于提升使用 x86-AVX 指令的 x86 汇编语言函数性能的技巧。有关这些技巧的更多信息，请参阅附录 B 中列出的 AMD 和 Intel 参考手册。

*   将多字节数据值（包括标量和 SIMD）对齐到其自然边界。
*   将频繁使用的数据值和常量（包括标量和 SIMD）保存在寄存器中。
*   优先使用易失性寄存器，然后使用非易失性寄存器。这同样适用于通用寄存器和 x86-AVX 寄存器。消除非易失性寄存器的保存和恢复操作可提升性能。
*   当不需要全宽乘积时，使用 `imul` 指令的两操作数或三操作数形式来相乘两个有符号整数。例如，当 64 位截断乘积足够时，使用 `imul rax,rcx`，而不是 `imul rcx`（后者在 RDX:RAX 中返回 128 位乘积）。此准则也适用于 32 位有符号整数乘法（即，使用 `imul eax,ecx` 而不是 `imul ecx`）。
*   在性能关键的 for 循环中，避免使用带有三个有效地址分量（即基址寄存器、索引寄存器和位移量）的 `lea` 指令。在某些处理器 x86 微架构上，三分量形式的 `lea` 指令速度较慢，因为它只能被分派到一个执行端口；而两分量形式可以被分派到多个执行端口。
*   安排 x86-AVX 指令以最小化或消除数据依赖性。也可以交错排列指令以隐藏任何数据依赖性（尽管这样做会使代码更难阅读和维护）。
*   在支持 AVX-512 的系统上，利用额外的 SIMD 寄存器来避免寄存器溢出。当函数必须临时将寄存器内容保存到内存中以释放寄存器用于其他计算时，就会发生寄存器溢出。
*   对 SIMD 加载和存储使用适当的移动指令。例如，对打包整数使用 `vmovdq[a|u]`，对打包浮点值使用 `vmovap[d|s]` 或 `vmovup[d|s]`。
*   使用 x86-AVX 指令的寄存器-内存形式（例如，`vaddps ymm0,ymm1,ymmword ptr [rax]`）来对内存中的一次性数据值进行计算。如果该数据值需要用于多次计算，则将其加载到寄存器中。
*   不要使用传统的 x87-FPU 浮点指令。
*   不要编写混合使用 x86-AVX 和 x86-SSE 指令的函数。这样做可能会导致性能下降。同时，维护不混合使用 x86-AVX 和 x86-SSE 指令的函数也更容易。
*   根据需要，使用 `vzeroupper` 指令以避免 x86-AVX 到 x86-SSE 状态转换的性能损失。
*   将性能关键的代码安排在 for 循环内部，以最小化循环携带的数据依赖性。
*   在性能关键的 for 循环中，将条件跳转指令（例如，`jz`、`jnz`、`jb`、`jbe` 等）的目标对齐到 16 字节边界。为防止代码体积大幅增加，请将此技术限制用于控制 for 循环执行次数的条件跳转指令。

现代 x86 处理器采用静态和动态技术来预测跳转指令的目标。如果包含条件跳转指令的代码块按如下方式排列，则可以最大限度地减少错误的分支预测（有时会对性能产生不利影响）：

*   当 fall-through 代码更可能执行时，使用前向条件跳转指令。
*   当 fall-through 代码不太可能执行时，使用后向条件跳转指令。

前向条件跳转方法常用于函数开头的代码块，以执行参数验证。此方法也适用于在 for 循环顶部执行终止检查的代码块。后向条件跳转通常用于在 for 循环底部执行终止检查的代码块。正确使用条件跳转指令非常重要。您可能需要查阅附录 B 中列出的 AMD 或 Intel 优化指南之一，以获取有关这些优化技巧的更多信息。

## SIMD 代码复杂度与性能

在本节中，将提供两个源代码示例，以说明 SIMD 代码复杂度与性能之间的一些权衡。清单 19-1 展示了第一个名为 `Ch19_01` 的示例的 C++ SIMD 源代码。此示例包含两个函数，用于计算矩阵中每一行的均值和标准差。

```


```
//------------------------------------------------
//               Ch19_01_fcpp.cpp
//------------------------------------------------

#include 

#include 

#include "Ch19_01.h"

#include "MatrixF32.h"

void CalcRowStatsF32a_Iavx512(MatrixF32& x, std::vector& row_means,
std::vector& row_sds)
{
if (!CheckArgs(x, row_means, row_sds))
throw std::runtime_error("CalcRowStatsF32a_Iavx512() - CheckArgs failed");

size_t nrows = x.GetNumRows();
size_t ncols = x.GetNumCols();
const float* xx = x.Data();
const size_t num_simd_elements = 16;

for (size_t i = 0; i < nrows; i++)
{
__m512 row_means_f32x16 = _mm512_set1_ps(row_means[i]);
__m512 sums_f32x16 = _mm512_setzero_ps();
size_t j = 0;

// 16 or more elements?
while (j + num_simd_elements <= ncols)
{
__m512 x_f32x16 = _mm512_loadu_ps(&xx[i * ncols + j]);
sums_f32x16 = _mm512_add_ps(x_f32x16, sums_f32x16);
j += num_simd_elements;
}

// 8 or more elements?
if (ncols - j >= num_simd_elements / 2)
{
__m256 x_f32x8 = _mm256_loadu_ps(&xx[i * ncols + j]);
__m512 x_f32x16 = _mm512_insertf32x8(_mm512_setzero_ps(), x_f32x8, 0);
sums_f32x16 = _mm512_add_ps(x_f32x16, sums_f32x16);
j += num_simd_elements / 2;
}

// 4 or more elements?
if (ncols - j >= num_simd_elements / 4)
{
__m128 x_f32x4 = _mm_loadu_ps(&xx[i * ncols + j]);
__m512 x_f32x16 = _mm512_insertf32x4(_mm512_setzero_ps(), x_f32x4, 0);
sums_f32x16 = _mm512_add_ps(x_f32x16, sums_f32x16);
j += num_simd_elements / 4;
}

// Reduce packed sums to scalar, then add any residual elements
float sum = _mm512_reduce_add_ps(sums_f32x16);
while (j < ncols)
{
sum += xx[i * ncols + j];
j += 1;
}

row_means[i] = sum / ncols;
}

for (size_t i = 0; i < nrows; i++)
{
__m512 row_means_f32x16 = _mm512_set1_ps(row_means[i]);
__m512 sum_sqs_f32x16 = _mm512_setzero_ps();
size_t j = 0;

// 16 or more elements?
while (j + num_simd_elements <= ncols)
{
__m512 x_f32x16 = _mm512_loadu_ps(&xx[i * ncols + j]);
__m512 t1_f32x16 = _mm512_sub_ps(x_f32x16, row_means_f32x16);
__m512 t2_f32x16 = _mm512_mul_ps(t1_f32x16, t1_f32x16);
sum_sqs_f32x16 = _mm512_add_ps(t2_f32x16, sum_sqs_f32x16);
j += num_simd_elements;
}

// 8 or more elements?
if (ncols - j >= num_simd_elements / 2)
{
__m256 x_f32x8 = _mm256_loadu_ps(&xx[i * ncols + j]);
__m256 row_means_f32x8 = _mm256_set1_ps(row_means[i]);
__m256 t1_f32x8 = _mm256_sub_ps(x_f32x8, row_means_f32x8);
__m256 t2_f32x8 = _mm256_mul_ps(t1_f32x8, t1_f32x8);
__m512 x_f32x16 = _mm512_insertf32x8(_mm512_setzero_ps(), t2_f32x8, 0);
sum_sqs_f32x16 = _mm512_add_ps(x_f32x16, sum_sqs_f32x16);
j += num_simd_elements / 2;
}

// 4 or more elements?
if (ncols - j >= num_simd_elements / 4)
{
__m128 x_f32x4 = _mm_loadu_ps(&xx[i * ncols + j]);
__m128 row_means_f32x4 = _mm_set1_ps(row_means[i]);
__m128 t1_f32x4 = _mm_sub_ps(x_f32x4, row_means_f32x4);
__m128 t2_f32x4 = _mm_mul_ps(t1_f32x4, t1_f32x4);
__m512 x_f32x16 = _mm512_insertf32x4(_mm512_setzero_ps(), t2_f32x4, 0);
sum_sqs_f32x16 = _mm512_add_ps(x_f32x16, sum_sqs_f32x16);
j += num_simd_elements / 4;
}

// Reduce packed sum-of-squares to scalar, then add any residual elements
float sum_sqs = _mm512_reduce_add_ps(sum_sqs_f32x16);
while (j < ncols)
{
float temp1 = xx[i * ncols + j] - row_means[i];
sum_sqs += temp1 * temp1;
j += 1;
}

row_sds[i] = sqrt(sum_sqs / (ncols - 1));
}
}

void CalcRowStatsF32b_Iavx512(MatrixF32& x, std::vector& row_means,
std::vector& row_sds)
{
if (!CheckArgs(x, row_means, row_sds))
throw std::runtime_error("CalcRowStatsF32b_Iavx512() - CheckArgs failed");

size_t nrows = x.GetNumRows();
size_t ncols = x.GetNumCols();
const float* xx = x.Data();
const size_t num_simd_elements = 16;

for (size_t i = 0; i < nrows; i++)
{
__m512 row_means_f32x16 = _mm512_set1_ps(row_means[i]);
__m512 sums_f32x16 = _mm512_setzero_ps();
size_t j = 0;

// 16 or more elements?
while (j + num_simd_elements <= ncols)
{
__m512 x_f32x16 = _mm512_loadu_ps(&xx[i * ncols + j]);
sums_f32x16 = _mm512_add_ps(x_f32x16, sums_f32x16);
j += num_simd_elements;
}

// Reduce packed sums to scalar, then add any residual elements
float sum = _mm512_reduce_add_ps(sums_f32x16);
while (j < ncols)
{
sum += xx[i * ncols + j];
j += 1;
}

row_means[i] = sum / ncols;
}

for (size_t i = 0; i < nrows; i++)
{
__m512 row_means_f32x16 = _mm512_set1_ps(row_means[i]);
__m512 sum_sqs_f32x16 = _mm512_setzero_ps();
size_t j = 0;

// 16 or more elements?
while (j + num_simd_elements <= ncols)
{
__m512 x_f32x16 = _mm512_loadu_ps(&xx[i * ncols + j]);
__m512 t1_f32x16 = _mm512_sub_ps(x_f32x16, row_means_f32x16);
__m512 t2_f32x16 = _mm512_mul_ps(t1_f32x16, t1_f32x16);
sum_sqs_f32x16 = _mm512_add_ps(t2_f32x16, sum_sqs_f32x16);
j += num_simd_elements;
}

// Reduce packed sum-of-squares to scalar, then process residual elements
float sum_sqs = _mm512_reduce_add_ps(sum_sqs_f32x16);
while (j < ncols)
{
float temp1 = xx[i * ncols + j] - row_means[i];
sum_sqs += temp1 * temp1;
j += 1;
}

row_sds[i] = sqrt(sum_sqs / (ncols - 1));
}
}
```

Listing 19-1

Example Ch19_01

列表 19-1 以名为 `CalcRowStatsF32a_Iavx512()` 的函数定义开始。该函数使用 AVX-512 C++ SIMD 内联函数计算行均值和标准差。在 `CalcRowStatsF32a_Iavx512()` 的最外层 `for` 循环的每次迭代中，首先调用 `_mm512_setzero_ps()`，将 `sums_f32x16` 的每个单精度浮点元素设置为零。下一个代码块包含一个简单的 `while` 循环，该循环使用 512 位宽的 SIMD 操作数对矩阵 `x` 的第 `i` 行元素求和。请注意，仅当第 `i` 行有 16 个或更多元素可用时，此 `while` 循环才会执行。

在执行 `while` 循环之后，第 `i` 行中剩余的元素数量可以在 0 到 15 之间变化。如果当前行剩余八个或更多元素，下一个代码块会更新 `sums_f32x16`。请注意，此代码块使用 `_mm256_loadu_ps()` 加载八个元素。随后调用 `_mm512_insertf32x8()` 创建一个 512 位宽的 SIMD 操作数，其八个最低有效单精度浮点元素包含由 `_mm256_loadu_ps()` 加载的元素；八个最高有效元素通过调用 `_mm512_setzero_ps()` 设置为零。这样做便于使用 `_mm512_add_ps()` 更新 `sums_f32x16`。

接下来的代码块使用相同的基本技术，但仅当当前行剩余四个或更多元素时才执行。`CalcRowStatsF32a_Iavx512()` 中均值计算代码的最后部分以调用 `_mm512_reduce_add_ps()` 开始，该函数对 `sums_f32x16` 的单精度浮点元素求和。随后是一个简单的 `while` 循环，将任何剩余元素添加到 `sum` 中。接着计算第 `i` 行的均值。计算行标准差的代码布局模仿了均值计算代码。请注意，这些代码块计算的是平方和，而不是普通和。

列表 19-1 中的下一个函数 `CalcRowStatsF32b_Iavx512()` 也计算行均值和标准差。该函数也从一个 `while` 循环开始，该循环使用 512 位宽的 SIMD 操作数来计算第 `i` 行均值所需的中间和。与函数 `CalcRowStatsF32a_Iavx512()` 不同，函数 `CalcRowStatsF32b_Iavx512()` 省略了使用八元素和四元素 SIMD 算术来更新 `sums_f32x16` 的代码块。请注意，在归约操作之后，处理剩余元素的 `while` 循环将处理 1-15 个元素，而不是 1-3 个元素。函数 `CalcRowStatsF32b_Iavx512()` 还从标准差计算代码中省略了八元素和四元素 SIMD 算术代码块。

表 19-1 显示了源代码示例 `Ch19_01` 的基准测试计时测量结果。请注意，对于每个测试用例，矩阵 `x` 的列数比行数多 15。这确保了函数 `CalcRowStatsF32a_Iavx512()` 中的所有代码路径都能被执行。该表最右侧一列表示函数 `CalcRowStatsF32a_Iavx512()` 相对于函数 `CalcRowStatsF32b_Iavx512()` 的性能提升百分比。

表 19-1 源代码示例 `Ch19_01` 的基准测试计时测量结果（微秒）

| 矩阵大小 | `CalcRowStatsF32a_Iavx512()` | `CalcRowStatsF32b_Iavx512()` | 性能提升百分比 |
| --- | --- | --- | --- |
| 1024 × 1039 | 117 | 131 | 10.7 |
| 1536 × 1551 | 286 | 309 | 7.4 |
| 2048 × 2063 | 628 | 652 | 3.7 |
| 2560 × 2575 | 1084 | 1117 | 3.0 |
| 3072 × 3087 | 1616 | 1651 | 2.1 |
| 3584 × 3599 | 2225 | 2268 | 1.9 |
| 4096 × 4111 | 2928 | 2974 | 1.5 |

从表 19-1 的测量结果可以看出，函数 `CalcRowStatsF32a_Iavx512()` 中的 SIMD 代码相比函数 `CalcRowStatsF32b_Iavx512()` 在性能上取得了显著的提升。请注意，随着矩阵尺寸的增加，性能提升的百分比会下降。考虑到剩余列数固定为 15 列而总列数在增加，这一趋势并不令人意外。

在就 SIMD 算法复杂度与性能的关系得出任何结论之前，让我们再看一个例子。源代码示例 `Ch19_02` 包含两个函数：`Convolve1Dx2_F32a_Iavx512()` 和 `Convolve1Dx2_F32b_Iavx512()`，它们实现了二维离散卷积。代码清单 19-2 展示了函数 `Convolve1Dx2_F32b_Iavx512()` 的源代码。函数 `Convolve1Dx2_F32a_Iavx512()` 的代码与你在源代码示例 `Ch08_09` 中看到的代码相同（参见代码清单 8-9 中的函数 `Convolve1Dx2_F32_Iavx512()`）。

```cpp
//------------------------------------------------
//               Ch19_02_fcpp2.cpp
//------------------------------------------------
#include <cmath>
#include <stdexcept>
#include "Ch19_02.h"
#include "MiscTypes.h"

void Convolve1Dx2_F32b_Iavx512(CD_1Dx2& cd)
{
    if (!CheckArgs1Dx2(cd))
        throw std::runtime_error("Convolve1Dx2_F32b_Iavx512() - CheckArgs failed");

    indx_t ks = (indx_t)cd.m_KernelSize;
    indx_t ks2 = ks / 2;
    indx_t im_h = cd.m_ImH;
    indx_t im_w = cd.m_ImW;
    const std::vector<float>& im_src = cd.m_ImSrc;
    std::vector<float>& im_des = cd.m_ImDes;
    std::vector<float>& im_tmp = cd.m_ImTmp;
    const std::vector<float>& im_ker_x = cd.m_Kernel1Dx;
    const std::vector<float>& im_ker_y = cd.m_Kernel1Dy;

    const indx_t num_simd_elements = 16;
    const indx_t num_simd_elements2 = 8;
    const indx_t num_simd_elements3 = 4;

    // 执行一维卷积 (X)
    for (indx_t i = ks2; i < im_h - ks2; i++)
    {
        indx_t j = ks2;
        while (j < im_w - ks2)
        {
            if (j + num_simd_elements <= im_w - ks2)
            {
                // 使用 512 位 SIMD 算术运算
                __m512 im_tmp_vals = _mm512_setzero_ps();
                for (indx_t k = -ks2; k <= ks2; k++)
                {
                    __m512 im_src_vals = _mm512_loadu_ps(&im_src[i * im_w + j - k]);
                    __m512 im_ker_vals = _mm512_set1_ps(im_ker_x[k + ks2]);
                    im_tmp_vals = _mm512_fmadd_ps(im_src_vals, im_ker_vals,
                                                  im_tmp_vals);
                }
                _mm512_storeu_ps(&im_tmp[i * im_w + j], im_tmp_vals);
                j += num_simd_elements;
            }
            else
            {
                // 使用标量算术运算
                __m128 im_tmp_vals = _mm_setzero_ps();
                for (indx_t k = -ks2; k <= ks2; k++)
                {
                    __m128 im_src_vals = _mm_load_ss(&im_src[i * im_w + j - k]);
                    __m128 im_ker_vals = _mm_load_ss(&im_ker_x[k + ks2]);
                    im_tmp_vals = _mm_fmadd_ss(im_src_vals, im_ker_vals,
                                               im_tmp_vals);
                }
                _mm_store_ss(&im_tmp[i * im_w + j], im_tmp_vals);
                j += 1;
            }
        }
    }

    // 执行一维卷积 (Y)
    indx_t j = ks2;
```

# 示例 Ch19_02

## 代码清单 19-2

```
while (j < im_w - ks2)
{
    if (j + num_simd_elements <= im_w - ks2)
    {
        // 使用 512 位 SIMD 算术运算
        for (indx_t i = ks2; i < im_h - ks2; i++)
        {
            __m512 im_des_vals = _mm512_setzero_ps();
            for (indx_t k = -ks2; k <= ks2; k++)
            {
                __m512 im_tmp_vals = _mm512_loadu_ps(&im_tmp[(i - k) * im_w + j]);
                __m512 im_ker_vals = _mm512_set1_ps(im_ker_y[k + ks2]);
                im_des_vals = _mm512_fmadd_ps(im_tmp_vals, im_ker_vals, im_des_vals);
            }
            _mm512_storeu_ps(&im_des[i * im_w + j], im_des_vals);
        }
        j += num_simd_elements;
    }
    else
    {
        // 使用标量算术运算
        for (indx_t i = ks2; i < im_h - ks2; i++)
        {
            __m128 im_des_vals = _mm_setzero_ps();
            for (indx_t k = -ks2; k <= ks2; k++)
            {
                __m128 im_tmp_vals = _mm_load_ss(&im_tmp[(i - k) * im_w + j]);
                __m128 im_ker_vals = _mm_load_ss(&im_ker_y[k + ks2]);
                im_des_vals = _mm_fmadd_ss(im_tmp_vals, im_ker_vals, im_des_vals);
            }
            _mm_store_ss(&im_des[i * im_w + j], im_des_vals);
        }
        j += 1;
    }
}
```

与上一个示例类似，本例中的两个离散卷积计算函数在 SIMD 复杂度上有所不同。函数`Convolve1Dx2_F32a_Iavx512()`使用 512 位、256 位和 128 位宽的 SIMD 操作数，分别对 16、8 和 4 个像素执行 FMA 计算。在代码清单 19-2 中，函数`Convolve1Dx2_F32b_Iavx512()`的卷积代码更简单，因为它仅使用 512 位宽的 SIMD 操作数。这两个二维离散卷积函数都使用标量 FMA 算术来处理任何剩余的行或列像素。

表 19-2 显示了示例 Ch19_02 的基准测试计时测量结果。这些测量使用 9 × 9 卷积核和包含随机像素值的测试图像进行。每个测试图像的大小都经过调整，在每行和每列中额外包含 15 个像素。这确保了卷积函数中所有代码路径都能被执行。从表 19-2 的测量结果可以看出，函数`Convolve1Dx2_F32a_Iavx512()`的性能明显快于`Convolve1Dx2_F32b_Iavx512()`。与上一个示例类似，由于剩余像素数量是恒定的，因此随着图像尺寸增大，性能提升百分比会下降。

表 19-2 源代码示例 Ch19_02 的基准测试计时测量结果（微秒）

| 标称图像尺寸 | `Convolve1Dx2_F32a_Iavx512()` | `Convolve1Dx2_F32b_Iavx512()` | 性能提升百分比 |
| --- | --- | --- | --- |
| 1024 × 1024 | 1256 | 1444 | 13.0 |
| 2048 × 2048 | 5266 | 5514 | 4.5 |
| 3072 × 3072 | 12288 | 12729 | 3.5 |
| 4096 × 4096 | 22643 | 23203 | 2.4 |

如果你仔细审视函数`CalcRowStatsF32a_Iavx512()` (Ch19_01) 和`Convolve1Dx2_F32a_Iavx512()` (Ch19_02) 中的 SIMD 代码，你会注意到 256 位和 128 位的 SIMD 代码块使用了与 512 位 SIMD 代码块中相同的 C++ SIMD 内联函数的不同尺寸变体。这些函数还包含一些额外的控制逻辑，以确保 256 位和 128 位 SIMD 代码块的正确执行。

本节中的源代码示例表明，对于许多（但当然不是全部）SIMD 算法，开发能够充分利用宿主处理器 SIMD 资源的代码通常是有意义的。然而，如果你倾向于算法简单性而愿意接受稍慢的性能，那么编写像`CalcRowStatsF32b_Iavx512()` (Ch19_01) 和`Convolve1Dx2_F32b_Iavx512()` (Ch19_02) 这样精简的 SIMD 函数可能也很有吸引力。如果你正在为某个算法开发 SIMD 代码，而该算法中剩余元素的处理要么无关紧要，要么不相关，那么这种方法也可能是有意义的。

# 总结

以下是第 19 章的关键学习要点：

*   显式 SIMD 代码开发是一种专门的编程工具，应深思熟虑地加以利用。

*   显式 SIMD 技术适用于使用数组或矩阵执行计算的函数。

*   显式编码的 SIMD 函数应为最终用户提供切实的益处。

*   始终对显式编码的 SIMD 函数进行测量，以确认任何预期的性能提升。

*   显式 SIMD 函数的编码和优化通常是在开发工作量、性能提升和未来维护活动之间进行权衡。

## 索引

A
仿射变换
算法
体表面积 (BSA)
列均值
卷积
一维离散
二维离散
协方差矩阵
距离计算
图像处理
图像统计
图像阈值化
像素裁剪
像素转换
像素平均强度
像素最小值和最大值
RGB 转灰度
图像统计
图像阈值化
最小二乘法
均值和标准差
矩阵求逆
矩阵乘法
矩阵行均值和标准差
矩阵向量乘法
像素裁剪
像素转换
RGB 转灰度
直角坐标转极坐标
统计
列均值
协方差矩阵
最小二乘法
均值和标准差
汇编语言
编程结构
`for` 循环
跳转表
查找表
汇编语言结构
IS
CD
AVX-512
嵌入式广播
合并掩码
操作掩码寄存器
概述
静态舍入模式
零掩码
B
基准测试，时间测量
64 位立即操作数
C
C++
`alignas` 说明符
矩阵
一维数组
`size_t`
二维数组
`uint8_t`
C++ 类和结构
`AlignedArray`
`BmThreadTimer`
`CD_1Dx2`
`CD_2D`
`ClipData`
`CMD`
`CpuidInfo`
`CpuidRegs`
`<cstdint>`
`ImageMatrix`
`MatrixF32`
`MatrixF64`
`PA`
`RGB32`
`Uval`
`Vec4x1_f32`
`XmmVal`
`YmmVal`
`ZmmVal`
C++ 编译器
GNU C++
Visual Studio C++
C++ SIMD 内联数据类型
浮点型
`__m256`
`__m256d`
`__m512`
`__m512d`
整型
`_m128i`
`__m256i`
`__m512`
掩码类型
`_mmask8`
`_mmask16`
`_mmask64`
命名约定
C++ SIMD 内联函数 – 打包浮点
绝对值
`_mm512_abs_pd`
`_mm512_abs_ps`
加法
`_mm256_add_pd`
`_mm256_add_ps`
`_mm512_add_ps`
`_mm_add_pd`
`_mm_add_ps`
`_mm_hadd_pd`
`_mm_hadd_ps`
按位逻辑
`_mm256_andnot_pd`
`_mm256_andnot_ps`
`_mm256_and_pd`
`_mm256_and_ps`
`_mm256_or_pd`
`_mm256_or_ps`
广播
`_mm_broadcast_ss`
`_mm256_broadcast_sd`
`_mm256_broadcast_ss`
`_mm512_broadcast_ss`
比较
`_mm256_cmp_pd`
`_mm256_cmp_ps`
`_mm512_cmp_pd_mask`
转换
`_mm_cvtepi32_pd`
`_mm_cvtepi32_ps`
`_mm_cvtpd_epi32`
`_mm_cvtpd_ps`
`_mm_cvtps_epi32`
`_mm_cvtps_pd`
`_mm512_cvtepi32_ps`
`_mm512_cvtps_epi32`
除法
`_mm256_div_pd`
`_mm256_div_ps`
`_mm512_div_pd`
`_mm512_div_ps`
提取
`_mm256_extractf128_pd`
`_mm256_extractf128_ps`
`_mm512_extractf32x4_ps`
FMA
`_mm256_fmadd_pd`
`_mm256_fmadd_ps`
`_mm512_fmadd_pd`
`_mm512_fmadd_ps`
`_mm_fmadd_pd`
`_mm_fmadd_ps`
收集
`_mm256_i32gather_ps`
插入
`_mm256_insertf64x2`
`mm512_insertf64x4`
加载
`_mm256_load_pd`
`_mm256_load_ps`
`_mm256_loadu_pd`
`_mm256_loadu_ps`
`_mm256_maskload_pd`
`_mm256_maskload_ps`
`_mm512_load_pd`
`_mm512_load_ps`
`_mm512_loadu_pd`
最大值
`_mm512_max_pd`
`_mm512_max_ps`
最小值
`_mm256_min_pd`
`_mm256_min_ps`
`_mm512_min_pd`
`_mm512_min_ps`
`_mm512_mul_pd`
`_mm512_mul_ps`
`_mm512_maskz_loadu_ps`
乘法
`_mm256_mul_pd`
`_mm256_mul_ps`
`_mm512_mask_mul_pd`
`_mm_mul_pd`
`_mm_mul_ps`
置换
`_mm256_permute2f128_pd`
`_mm512_permutexvar_ps`
归约
`_mm512_reduce_add_pd`
`_mm512_reduce_add_ps`
设置
`_mm256_set1_ps`
`_mm256_setzero_pd`
`_mm256_setzero_ps`
`_mm512_set1_pd`
`_mm512_set1_ps`
`_mm512_setzero_pd`
`_mm512_setzero_ps`
`_mm_set1_pd`
`_mm_set1_ps`
`_mm_setzero_pd`
`_mm_setzero_ps`
平方根
`_mm256_sqrt_pd`
`_mm256_sqrt_ps`
`_mm512_sqrt_pd`
`_mm512_sqrt_ps`
存储
`_mm_store_sd`
`_mm_store_ss`
`_mm256_maskstore_pd`
`_mm256_maskstore_ps`
`_mm256_store_pd`
`_mm256_store_ps`
`_mm256_storeu_pd`
`_mm256_storeu_ps`
`_mm512_store_pd`
`_mm512_store_ps`
`_mm512_storeu_pd`
`storeu`
`_mm512_store_pd`
`_mm512_store_ps`
流
`mm_stream_ps`
减法
`_mm256_sub_pd`
`_mm256_sub_ps`
`_mm512_sub_pd`
`_mm512_sub_ps`
`mm_sub_pd`
解包
`_mm256_unpackhi_pd`
`_mm256_unpackhi_ps`
`_mm256_unpacklo_pd`
`_mm256_unpacklo_ps`
C++ SIMD 内联函数 – 打包整数
绝对值
`_mm256_abs_epi32`
绝对值
`_mm512_abs_epi6`
加法
`_mm256_add_epi16`
`_mm256_add_epi32`
`_mm256_adds_epi16`
`_mm512_add_epi32`
`_mm512_add_epi64`
`_mm512_adds_epi16`
`_mm512_mask_add_epi64`
`_mm512_maskz_add_epi64`
`_mm_add_epi16`
`_mm_adds_epi16`
`_mm_adds_epu16`
按位逻辑
`_mm512_and_si512`
`_mm_and_si128`
`_mm_or_si128`
`_mm_xor_si128`
比较
`_mm256_cmpeq_epi8`
`_mm256_cmpgt_epi8`
`_mm512_cmpeq_epu8_mask`
`_mm512_cmpge_epu8_mask`
`_mm512_cmpgt_epu8_mask`
`_mm512_cmple_epu8_mask`
`_mm512_cmplt_epu8_mask`
`_mm512_cmpneq_epu8_mask`
转换
`_mm256_cvtepi16_epi32`
`_mm256_cvtepi16_epi64`
`_mm256_cvtepi32_ps`
`_mm256_cvtepu8_epi16`
`_mm256_cvtepu8_epi32`
`_mm512_cvtepu8_epi32`
`_mm512_cvtepu32_epi64`
`_mm512_cvtusepi32_epi8`
提取
`_mm256_extract_epi32`
`_mm256_extract_epi64`
`_mm256_extracti128_si256`
`_mm512_extracti32x8_epi32`
`_mm512_extracti64x2_epi64`
`_mm512_extracti64x4_epi64`
`_mm_extract_epi8`
`_mm_extract_epi32`
`_mm_extract_epi64`
加载
`_mm256_load_si256`
`_mm256_loadu_si256`
`_mm512_load_epi32`
`_mm512_load_si512`
`_mm_loadl_epi64`
`_mm_load_si128`
最大值
`_mm256_max_epi16`
`_mm256_max_epu8`
`_mm_max_epu8`
最小值和最大值
`_mm512_max_epi16`
`_mm512_min_epi16`
最小值
`_mm256_min_epi16`
`_mm256_min_epu8`
`_mm_min_epu8`
移动
`_mm256_movemask_epi8`
`_mm512_maskz_mov_epi8`
乘法
`_mm256_mullo_epi32`
`_mm512_maskz_mullo_epi64`
`_mm512_mullo_epi32`
`_mm512_mullo_epi64`
`_mm_mul_epi32`
`_mm_mulhi_epi16`
`_mm_mullo_epi16`
`_mm_mullo_epi32`
打包
`_mm256_packs_epi32`
`_mm256_packus_epi16`
`_mm256_packus_epi32`
置换
`_mm256_permute4x64_epi64`
人口计数
`_mm_popcnt_u32`
`_mm_popcnt_u64`
设置
`_mm256_set1_epi8`
`_mm512_set1_epi8`
`_mm512_set1_epi32`
`_mm512_set1_epi64`
`_mm512_setzero_si512`
`_mm_set1_epi8`
`_mm_setzero_si128`
移位
`_mm256_sllv_epi32`
`_mm256_srav_epi32`
`_mm256_srli_epi32`
`_mm512_mask_sllv_epi64`
`_mm512_mask_srav_epi64`
`_mm512_maskz_sllv_epi64`
`_mm512_maskz_srav_epi64`
`_mm512_sllv_epi64`
`_mm512_srav_epi64`
`_mm512_srli_epi32`
`_mm_slli_epi16`
`_mm_srai_epi16`
`_mm_srli_epi16`
`_mm_srli_si128`
存储
`_mm256_store_si256`
`_mm512_store_si512`
`_mm_store_si128`
减法
`_mm256_sub_epi16`
`_mm256_sub_epi32`
`_mm256_subs_epi16`
`_mm512_mask_sub_epi64`
`_mm512_mask_sub_epi64`
`_mm512_sub_epi64`
`_mm512_subs_epi16`
`_mm_sub_epi32`
`_mm_sub_epi64`
解包
`_mm256_unpackhi_epi32`
`_mm256_unpacklo_epi32`
`_mm_unpackhi_epi8`
`_mm_unpackhi_epi16`
`_mm_unpacklo_epi8`
`_mm_unpacklo_epi16`
C++ SIMD 内联函数 – 标量浮点
FMA
`_mm_fmadd_sd`
`_mm_fmadd_ss`
加载
`_mm_load_sd`
`_mm_load_ss`
乘法
`_mm_mul_sd`
`_mm_mul_ss`
存储
`_mm_store_sd`
`_mm_store_ss`
凯莱-哈密顿定理
比较谓词
条件码
卷积
输入信号
核
不可分离
可分离
输出信号
响应信号
CPUID
`Cpuid__`
`cpuid` 指令
特性标志
主机操作系统
叶子值
内存缓存
返回结果
子叶子值
`Xgetbv__`
D
开发工具
GCC 和 Linux
额外配置
构建和运行
`make` 工具
Visual Studio
解决方案配置
解决方案平台
Visual Studio 和 Windows
添加汇编语言文件
构建并运行项目
创建 C++ 项目
编辑源代码
启用 MASM 支持
设置项目属性
E
尾声
另请参阅
Visual C++ 显式 SIMD
F
浮点
NaN
QNaN
FMA (融合乘加)
IEEE-754
舍入
阶跃函数
函数尾声
函数序言
基本数据类型
字节
双四字
双字
正确对齐
四字
字
G, H
GNU C++
I, J, K
IEEE-754
`indx_t`
指令操作数
立即数
内存
寄存器
L
`libpng`
小端字节序
循环携带依赖
循环展开
部分展开
低通滤波器
M
宏
`Make`
`Makefile`
矩阵
奇异
转置
内存寻址模式
基址寄存器
基址寄存器 + 偏移量
基址寄存器 + 索引寄存器
基址寄存器 + 索引寄存器 + 偏移量
基址寄存器 + 索引寄存器 * 比例因子
基址寄存器 + 索引寄存器 * 比例因子 + 偏移量
有效地址计算
索引 * 比例因子 + 偏移量
RIP + 偏移量 (RIP 相对)
合并掩码
参见 AVX-512
微软宏汇编器 (MASM)
`@@`
`@B`
注释行
自定义段指令
`=`
`align`
`allocstack`
`byte`
`byte ptr`
`.code`
`.const`
`.data`
`dword`
`dword ptr`
`endm`
`endp`
`.endprolog`
`.equ`
`include`
`macro`
`proc`
`.pushreg`
`qword`
`qword ptr`
`real4`
`real8`
`savexmm128`
`.setframe`
`word`
`word ptr`
`ends`
`@F`
帧属性
标签
位置计数器
`struct`
MXCSR 寄存器
N
非临时提示
非临时内存提示
数值数据类型
浮点
有符号整数
无符号整数
O
优化指南与技巧
对齐加载与存储
汇编语言
分支预测
条件跳转指令
`imul` 指令
`lea` 指令
循环携带依赖
寄存器-内存形式
寄存器溢出
SIMD 加载与存储
`vzeroupper` 指令
循环展开
非临时存储
P, Q
极坐标转直角坐标
序言
另请参阅
Visual C++
伪操作形式
R
寄存器
浮点和 SIMD 操作掩码寄存器
XMM
YMM
ZMM
通用
8 位
16 位
32 位
64 位
RFLAGS
进位标志 (RFLAGS.CF)
溢出标志 (RFLAGS.OF)
奇偶标志 (RFLAGS.PF)
符号标志 (RFLAGS.SF)
零标志 (RFLAGS.ZF)
寄存器
通用
残余元素
RFLAGS
参见寄存器
RIP (指令指针)
RSP (栈指针)
S
短向量数学库
GNU C++
SVML
Visual C++
SIMD 代码复杂度
*对比* 性能
SIMD 浮点收集
`vgatherdps`
SIMD 软件开发指南
基准代码
基准计时目标
代码
显式 SIMD 函数
默认和显式 SIMD 指令集
识别函数
优化显式 SIMD 代码
SIMD 使用指南
C++ SIMD 内联函数或 x86 汇编语言
局部化函数
单指令多数据 (SIMD)
数据操作操作
混合
广播
比较
掩码移动
置换
混洗
数据类型
`xmmword`
`ymmword`
`zmmword`
水平算术
整数算术
饱和
环绕
命名约定
文件名后缀
函数名后缀
操作数
打包浮点
打包整数
垂直算术
源代码下载与设置，主文件夹
结构，汇编语言
T, U
术语
x86-AVX
x86-32
x86-64
时间测量
V, W
Visual C++
调用约定
异常
函数尾声
函数序言
主场区域
非易失性寄存器
栈参数
栈帧
栈帧指针
易失性寄存器
x87 FPU
修饰名
叶子函数
`vzeroupper`
传统 x86-SSE 指令
X, Y
x86-AVX，通道
X86 寄存器
X86 SIMD 指令集扩展
AVX
AVX2
AVX-512
FMA
MMX
SSE
SSE2
SSE4.1
SSE4.2
3DNow
x86 字符串
X86-64 汇编语言指令
AVX-512
合并掩码
操作掩码寄存器
零掩码
按位逻辑
`and`
`not`
`or`
`test`
`xor`
控制
`call`
`jcc`
`jmp`
`ret`
FMA (融合乘加)
指令助记符
整数算术
`add`
`dec`
`div`
`idiv`
`imul`
`inc`
`mul`
`neg`
`sub`
加载
`lea`
MASM (微软宏汇编器)
运算符指令
运算符
`mov`
`cmovcc`
`mov`
`movsx`
`movzx`
MXCSR
`vldmxcsr`
`vstmxcsr`
操作掩码寄存器
`kandq`
`kmovw`
`popcnt`
标量浮点算术
`vaddsd`
`vaddss`
`vmovsd`
`vmovss`
`vmulsd`
`vmulss`
`vsqrtsd`
`vsubsd`
`vsubss`
标量浮点比较
`vcomiss`
标量浮点转换
`vcvtsd2si`
`vcvtsi2sd`
`vcvtsi2ss`
`vcvtss2sd`
`vcvtss2si`
`vcvtusi2sd`
标量浮点移动
`vmovss`
设置
`set`
`setcc`
移位
`sar`
`shl`
`shr`
符号扩展
`cdq`
SIMD 浮点算术
`vaddpd`
`vaddps`
`vdivpd`
`vdivps`
`vhaddps`
`vmaxps`
`vminpd`
`vminps`
`vmulpd`
`vmulps`
`vsqrtpd`
`vsqrtps`
`vsubpd`
`vsubps`
SIMD 浮点按位逻辑
`vandnpd`
`vandpd`
`vandps`
`vorpd`
`vxorpd`
`vxorps`
SIMD 浮点广播
`vbroadcastsd`
`vbroadcastss`
SIMD 浮点比较
`vcmppd`
`vcmpps`
SIMD 浮点转换
`vcvtdq2pd`
`vcvtps2dq`
SIMD 浮点提取
`vextractf64x2`
`vextractf64x4`
`vextractf128`
`vfmadd231pd`
`vfmadd231ps`
SIMD 浮点 FMA
`vfmadd231pd`
`vpermps`
SIMD 浮点移动
`vmaskmovps`
`vmovaps`
`vmovaps`
`vmovhlps`
`vmovlhps`
`vmovntps`
`vmovups`
SIMD 浮点打包与解包
`vunpckhps`
SIMD 整数算术
`vpabsd`
`vpaddd`
`vpaddsw`
`vpaddw`
`vpmaxub`
`vpminub`
`vpmuldq`
`vpmulhw`
`vpmulld`
`vpmullw`
`vpsubd`
`vpsubsw`
`vpsubw`
SIMD 整数按位逻辑
`vpand`
`vpor`
`vpxor`
`vpxord`
`vpxorq`
SIMD 整数广播
`vpbroadcastb`
`vpbroadcastd`
SIMD 整数比较
`vpcmpeqb`
`vpcmpq`
`vpcmpub`
SIMD 整数提取
`vextracti32x8`
`vextracti64x2`
`vextracti64x4`
`vextracti128`
`vpextrb`
`vpextrd`
`vpextrq`
SIMD 整数移动
`vmovd`
`vmovdqa`
`vmovdqa`
`vmovdqa64`
`vmovdqu8`
`vmovdqu`
`vpmovmskb`
SIMD 整数打包与解包
`vpackusdw`
`vpackuswb`
`vpunpckhbw`
`vpunpckhwd`
`vpunpcklbw`
`vpunpcklwd`
SIMD 整数置换
`vpermq`
SIMD 整数移位
`vpsllvd`
`vpsllw`
`vpsravd`
`vpsraw`
`vpsrldq`
`vpsrlw`
SIMD 整数大小提升
`vpmovsxwd`
`vpmovsxwq`
`vpmovzxbd`
`vpmovzxbw`
栈
`pop`
`push`
字符串
`cmps`
`lods`
`movs`
`rep`
`scas`
`stos`
`vmaxpd`
`vzeroupper`，使用规则
Z
零掩码
参见 AVX-512