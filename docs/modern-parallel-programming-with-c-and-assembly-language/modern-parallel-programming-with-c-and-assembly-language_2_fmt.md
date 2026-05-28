# 2. AVX C++ 编程：第一部分

前一章解释了 SIMD 基础知识，包括打包类型、算术计算和数据操作。它还强调了关于 x86-AVX 历史及其计算能力的一些细节。本章的重点是使用 128 位宽操作数的 AVX 整数算术。第一部分包含几个简洁的源代码示例，说明如何使用 C++ SIMD 内联函数执行打包整数算术。接下来是一节，重点介绍打包整数的常见编程操作，包括按位逻辑运算和移位。第三部分也是最后一部分包含源代码示例，演示如何使用 C++ SIMD 内联函数执行基本的图像处理任务。你很快就会看到，SIMD 技术非常适合许多类型的图像处理算法。

## 整数算术

在本节中，你将学习使用 128 位宽 SIMD 操作数进行 x86-AVX 打包整数算术的基础知识。首先是一个简单的程序，演示使用环绕算术和饱和算术进行打包整数加法。接下来是一个类似的程序，专注于打包整数减法。本节的最后一个源代码示例详细介绍了打包整数乘法。

> **注意**
> 本书中的大部分源代码示例都以单个代码清单的形式展示。这样做是为了尽量减少正文中对代码清单的引用次数。实际的源代码使用第 1 章中描述的命名约定划分到不同的文件中。

### 整数加法

第一个源代码示例名为 `Ch02_01`。该示例说明了如何使用 C++ SIMD 内联函数执行打包整数加法。它还演示了常用 C++ SIMD 数据类型的正确使用方法。清单 2-1 展示了示例 `Ch02_01` 的源代码。

```
//------------------------------------------------
//               XmmVal.h
//------------------------------------------------
#pragma once
#include 
#include 
#include 
#include 
struct alignas(16) XmmVal
{
public:
union
{
int8_t m_I8[16];
int16_t m_I16[8];
int32_t m_I32[4];
int64_t m_I64[2];
uint8_t m_U8[16];
uint16_t m_U16[8];
uint32_t m_U32[4];
uint64_t m_U64[2];
float m_F32[4];
double m_F64[2];
};
// rest of file XmmVal.h ...
//------------------------------------------------
//               Ch02_01.h
//------------------------------------------------
#pragma once
#include "XmmVal.h"
// Ch02_01_fcpp.cpp
extern void AddI16_Iavx(XmmVal* c1, XmmVal* c2, const XmmVal* a, const XmmVal* b);
extern void AddU16_Iavx(XmmVal* c1, XmmVal* c2, const XmmVal* a, const XmmVal* b);
//------------------------------------------------
//               Ch02_01.cpp
//------------------------------------------------
#include 
#include "Ch02_01.h"
static void AddI16(void);
static void AddU16(void);
int main()
{
AddI16();
AddU16();
return 0;
}
static void AddI16(void)
{
const char nl = '\n';
XmmVal a, b, c1, c2;
a.m_I16[0] = 10;          b.m_I16[0] = 100;
a.m_I16[1] = 200;         b.m_I16[1] = -200;
a.m_I16[2] = 30;          b.m_I16[2] = 32760;
a.m_I16[3] = -32766;      b.m_I16[3] = -400;
a.m_I16[4] = 50;          b.m_I16[4] = 500;
a.m_I16[5] = 60;          b.m_I16[5] = -600;
a.m_I16[6] = 32000;       b.m_I16[6] = 1200;
a.m_I16[7] = -32000;      b.m_I16[7] = -950;
AddI16_Iavx(&c1, &c2, &a, &b);
std::cout 
#include "Ch02_01.h"
void AddI16_Iavx(XmmVal* c1, XmmVal* c2, const XmmVal* a, const XmmVal* b)
{
__m128i a_vals = _mm_load_si128 ((__m128i*)a);
__m128i b_vals = _mm_load_si128 ((__m128i*)b);
__m128i c1_vals = _mm_add_epi16(a_vals, b_vals);
__m128i c2_vals = _mm_adds_epi16 (a_vals, b_vals);
_mm_store_si128 ((__m128i*)c1, c1_vals);
_mm_store_si128 ((__m128i*)c2, c2_vals);
}
void AddU16_Iavx(XmmVal* c1, XmmVal* c2, const XmmVal* a, const XmmVal* b)
{
__m128i a_vals = _mm_load_si128 ((__m128i*)a);
__m128i b_vals = _mm_load_si128 ((__m128i*)b);
__m128i c1_vals = _mm_add_epi16 (a_vals, b_vals);
__m128i c2_vals = _mm_adds_epu16 (a_vals, b_vals);
_mm_store_si128 ((__m128i*)c1, c1_vals);
_mm_store_si128 ((__m128i*)c2, c2_vals);
}
清单 2-1
示例 Ch02_01
```

清单 2-1 以 C++ 结构体 `XmmVal` 的声明开始，该结构体在头文件 `XmmVal.h` 中声明。此结构体包含一个可公开访问的匿名联合体，其成员对应于可用于 128 位宽 x86-AVX 操作数的打包数据类型。请注意，`XmmVal` 是使用 `alignas(16)` 说明符声明的。此说明符指示 C++ 编译器将每个 `XmmVal` 实例对齐到 16 字节边界。当 x86 处理器执行引用内存中操作数的 x86-AVX 指令时，当操作数在其自然边界上对齐时（例如，对于 128 位、256 位或 512 位宽的数据类型，分别为 16 字节、32 字节或 64 字节边界），可实现最大性能。某些 x86-AVX 指令*要求*其操作数正确对齐，如果这些指令尝试访问内存中未对齐的操作数，则会引发异常。稍后您将了解更多相关信息。结构体 `XmmVal` 还包含几个成员函数，用于格式化 `XmmVal` 变量的内容以流式传输到 `std::cout`。清单 2-1 中未显示这些成员函数的源代码，但包含在软件下载包中。在此示例及后续源代码示例中，将使用结构体 `XmmVal` 来演示 x86-AVX SIMD 操作。

清单 2-1 中的下一个文件 `Ch02_01.h` 包含了此源代码示例所需的 C++ 函数声明。请注意，此头文件中的函数声明使用了先前定义的 `XmmVal` 结构体。还要注意，文件 `Ch02_01.h` 以一个简短的注释块开头，其中包含其名称，以便在清单中易于识别。

接下来是文件 `Ch02_01.cpp`。此文件包含函数 `main()` 和另外两个名为 `AddI16()` 和 `AddU16()` 的静态函数。函数 `AddI16()` 通过使用打包的 16 位有符号整数数据初始化两个 `XmmVal` 变量开始执行。随后调用函数 `AddI16_Iavx()`，该函数执行打包的 16 位有符号整数加法。`AddI16()` 中的其余代码显示由 `AddI16_Iavx()` 计算的结果。函数 `AddU16()` 与 `AddI16()` 几乎相同，只是它使用无符号整数而不是有符号整数。

# C++ SIMD 计算函数示例

## 整数加法

清单 2-1 中的最后一个文件是 `Ch02_01_fcpp.cpp`。此文件包含两个 SIMD 计算函数，名为 `AddI16_Iavx()` 和 `AddU16_Iavx()`。在此文件顶部附近，有一个用于头文件 `immintrin.h` 的 `#include` 语句。此文件包含 `Ch02_01_fcpp.cpp` 中使用的 C++ SIMD 内联函数的声明。函数 `AddI16_Iavx()` 通过调用 `_mm_load_si128()` 开始执行。此 C++ SIMD 内联函数将参数 `a` 的内容加载到 `a_vals` 中。请注意，`a_vals` 被声明为 `__m128i`，这是一个 128 位宽的 C++ SIMD 内联类型，用于 8 位、16 位、32 位或 64 位整数。`_mm_load_si128()` 函数要求其源操作数在 16 字节边界上正确对齐。此要求由 `XmmVal` 声明中使用的 `alignas(16)` 说明符满足。然后再次调用 `_mm_load_si128()` 来初始化 `b_vals`。

在 SIMD 变量初始化之后，`AddI16_Iavx()` 使用了 C++ SIMD 内联函数 `_mm_add_epi16()`，该函数使用操作数 `a_vals` 和 `b_vals` 执行打包的 16 位整数加法。此加法的结果保存在名为 `c1_vals` 的 `__m128i` 变量中。随后对 `_mm_adds_epi16()` 的调用也执行打包的 16 位整数加法，但其计算使用的是饱和算术而非回绕算术。`AddI16_Iavx()` 的最后两条代码语句使用了 C++ SIMD 内联函数 `_mm_store_si128()`。此函数将一个 128 位宽的打包整数值保存到指定的目标缓冲区，该缓冲区必须按 16 字节边界对齐。

函数 `AddU16_Iavx()` 使用打包的 16 位无符号整数执行计算。此函数与 `AddI16_Iavx()` 相同，只是使用了 `_mm_adds_epu16()`，该函数使用饱和算术执行 16 位无符号整数加法。以下是源代码示例 Ch02_01 的结果：

```text
Results for AddI16_Iavx - Wraparound Addition
a:        10     200      30  -32766   |      50      60   32000  -32000
b:       100    -200   32760    -400   |     500    -600    1200    -950
c1:      110       0  -32746   32370   |     550    -540  -32336   32586
Results for AddI16_Iavx - Saturated Addition
a:        10     200      30  -32766   |      50      60   32000  -32000
b:       100    -200   32760    -400   |     500    -600    1200    -950
c2:      110       0   32767  -32768   |     550    -540   32767  -32768
Results for AddU16_Iavx - Wraparound Addition
a:        10     200     300   32766   |      50   20000   32000   32000
b:       100     200   65530   40000   |     500   25000    1200   50000
c1:      110     400     294    7230   |     550   45000   33200   16464
Results for AddU16_Iavx - Saturated Addition
a:        10     200     300   32766   |      50   20000   32000   32000
b:       100     200   65530   40000   |     500   25000    1200   50000
c2:      110     400   65535   65535   |     550   45000   33200   65535
```

还有其他 C++ SIMD 内联函数可用于打包整数加法。你可以使用 C++ 内联函数 `_mm_add_epi8()`、`_mm_add_epi32()` 或 `_mm_add_epi64()` 来执行使用 8、32 或 64 位宽有符号或无符号整数的打包加法。你也可以使用函数 `_mm_adds_epi8()` 或 `_mm_adds_epu8()` 来执行使用 8 位有符号或无符号整数的打包饱和加法。请注意，回绕整数加法和饱和整数加法使用了不同的 C++ SIMD 内联函数，因为这些操作可能产生不同的结果，如第 1 章所述。

## 整数减法

下一个源代码示例名为 Ch02_02，演示了使用 32 位和 64 位有符号整数的打包 SIMD 减法。清单 2-2 显示了示例 Ch02_02 的源代码。

```cpp
//------------------------------------------------
//               Ch02_02.h
//------------------------------------------------
#pragma once
#include "XmmVal.h"
// Ch02_02_fcpp.cpp
extern void SubI32_Iavx(XmmVal* c, const XmmVal* a, const XmmVal* b);
extern void SubI64_Iavx(XmmVal* c, const XmmVal* a, const XmmVal* b);
//------------------------------------------------
//               Ch02_02.cpp
//------------------------------------------------
#include 
#include "Ch02_02.h"
static void SubI32(void);
static void SubI64(void);
int main()
{
SubI32();
SubI64();
return 0;
}
static void SubI32(void)
{
XmmVal a, b, c;
const char nl = '\n';
a.m_I32[0] = 1000000;     b.m_I32[0] = 100;
a.m_I32[1] = 200;         b.m_I32[1] = -200;
a.m_I32[2] = -30;         b.m_I32[2] = 30000;
a.m_I32[3] = 40000000;    b.m_I32[3] = 5000;
SubI32_Iavx(&c, &a, &b);
std::cout 
#include "Ch02_02.h"
extern void SubI32_Iavx(XmmVal* c, const XmmVal* a, const XmmVal* b)
{
__m128i a_vals = _mm_load_si128 ((__m128i*)a);
__m128i b_vals = _mm_load_si128 ((__m128i*)b);
__m128i c_vals = _mm_sub_epi32 (a_vals, b_vals);
_mm_store_si128 ((__m128i*)c, c_vals);
}
extern void SubI64_Iavx(XmmVal* c, const XmmVal* a, const XmmVal* b)
{
__m128i a_vals = _mm_load_si128 ((__m128i*)a);
__m128i b_vals = _mm_load_si128 ((__m128i*)b);
__m128i c_vals = _mm_sub_epi64 (a_vals, b_vals);
_mm_store_si128 ((__m128i*)c, c_vals);
}
清单 2-2
示例 Ch02_02
```

示例 Ch02_02 中源代码的组织结构与前面的示例类似。在文件 `Ch02_02.cpp` 中，函数 `SubI32()` 使用 32 位有符号整数初始化 `XmmVal` 变量 `a` 和 `b`。然后它调用 `SubI32_Iavx()`，后者执行打包减法。函数 `SubI64()` 与 `SubI32()` 类似，但使用 64 位有符号整数。

函数`SubI32_Iavx()`以两次`_mm_load_si128()`调用开始执行，这些调用初始化`XmmVal`变量`a`和`b`。然后它使用C++ SIMD内联函数`_mm_sub_epi32()`执行打包的32位整数减法。然后使用`_mm_store_si128()`保存结果。函数`SubI64_Iavx()`与`SubI32_Iavx()`几乎相同，只是它使用`_mm_sub_epi64()`来执行打包的64位整数减法。以下是源代码示例Ch02_02的结果：

```
Results for SubI32_Iavx
a:           1000000             200   |             -30        40000000
b:               100            -200   |           30000            5000
c:            999900             400   |          -30030        39995000
Results for SubI64_Iavx
a:                      100000000000   |                             200
b:                                99   |                    300000000000
c:                       99999999901   |                   -299999999800
```

你可以使用C++ SIMD内联函数`_mm_sub_epi8()`或`_mm_sub_epi16()`分别执行使用8位或16位宽有符号或无符号整数的打包减法。要执行饱和打包减法，你可以使用C++ SIMD内联函数`_mm_subs_epi8()`、`_mm_subs_epi16()`、`_mm_subs_epu8()`或`_mm_subs_epu16()`。

### 整数乘法

C++中也有执行打包整数乘法的SIMD内联函数。这些函数的使用方式与你之前两个示例中看到的打包整数加法和减法函数略有不同。清单2-3展示了示例Ch02_03的源代码。该示例演示了使用16位和32位有符号整数进行打包乘法。

```
//------------------------------------------------
//               Ch02_03.h
//------------------------------------------------
#pragma once
#include "XmmVal.h"
// Ch02_03_fcpp.cpp
extern void MulI16_Iavx(XmmVal c[2], const XmmVal* a, const XmmVal* b);
extern void MulI32a_Iavx(XmmVal* c, const XmmVal* a, const XmmVal* b);
extern void MulI32b_Iavx(XmmVal c[2], const XmmVal* a, const XmmVal* b);
//------------------------------------------------
//               Ch02_03.cpp
//------------------------------------------------
#include 
#include 
#include 
#include "Ch02_03.h"
static void MulI16(void);
static void MulI32a(void);
static void MulI32b(void);
int main()
{
const char nl = '\n';
std::string sep(75, '-');
MulI16();
std::cout 
#include "Ch02_03.h"
void MulI16_Iavx(XmmVal c[2], const XmmVal* a, const XmmVal* b)
{
__m128i a_vals = _mm_load_si128 ((__m128i*)a);
__m128i b_vals = _mm_load_si128 ((__m128i*)b);
__m128i temp_lo = _mm_mullo_epi16 (a_vals, b_vals);
__m128i temp_hi = _mm_mulhi_epi16 (a_vals, b_vals);
__m128i result_lo = _mm_unpacklo_epi16 (temp_lo, temp_hi);
__m128i result_hi = _mm_unpackhi_epi16 (temp_lo, temp_hi);
_mm_store_si128 ((__m128i*)&c[0], result_lo);
_mm_store_si128 ((__m128i*)&c[1], result_hi);
}
void MulI32a_Iavx(XmmVal* c, const XmmVal* a, const XmmVal* b)
{
__m128i a_vals = _mm_load_si128 ((__m128i*)a);
__m128i b_vals = _mm_load_si128 ((__m128i*)b);
__m128i c_vals = _mm_mullo_epi32 (a_vals, b_vals);
_mm_store_si128 ((__m128i*)c, c_vals);
}
void MulI32b_Iavx(XmmVal c[2], const XmmVal* a, const XmmVal* b)
{
__m128i a_vals = _mm_load_si128 ((__m128i*)a);
__m128i b_vals = _mm_load_si128 ((__m128i*)b);
__m128i temp1 = _mm_mul_epi32 (a_vals, b_vals);      // q2 | q0
__m128i temp2 = _mm_srli_si128 (a_vals, 4);
__m128i temp3 = _mm_srli_si128 (b_vals, 4);
__m128i temp4 = _mm_mul_epi32 (temp2, temp3);        // q3 | q1
*(&c[0].m_I64[0]) = _mm_extract_epi64 (temp1, 0);    // q0
*(&c[0].m_I64[1]) = _mm_extract_epi64 (temp4, 0);    // q1
*(&c[1].m_I64[0]) = _mm_extract_epi64 (temp1, 1);    // q2
*(&c[1].m_I64[1]) = _mm_extract_epi64 (temp4, 1);    // q3
}
清单 2-3
示例 Ch02_03
```

在文件`Ch02_03.cpp`中，C++函数`MulI16()`包含使用16位有符号整数初始化`XmmVal`变量`a`和`b`的代码。然后它调用`MulI16_Iavx()`，该函数执行打包整数乘法。结果随后被流式输出到`std::cout`。`Ch02_03.cpp`中的另外两个静态函数`MulI32a()`和`Mul32b()`为32位打包整数乘法执行类似的初始化任务，然后分别调用`MulI32a_Iavx()`和`MulI32b_Iavx()`。

回想一下，在执行整数乘法时，两个 *n 位* 宽整数的乘积总是 *2n* 位。在执行打包整数乘法时，有时需要额外的处理来形成最终乘积，你很快就会看到这一点。函数`MulI16_Iavx()`以两次`_mm_load_si128()`调用开始，这些调用初始化了`XmmVal`变量`a`和`b`。然后它使用C++ SIMD内联函数`_mm_mullo_epi16()`来执行打包的16位整数乘法。此函数返回一个`__m128i`值，该值仅包含每个32位乘积的低16位。接着，函数`MulI16_Iavx()`使用C++ SIMD内联函数`_mm_mulhi_epi16()`来计算每个32位乘积的高16位。接下来的函数调用`_mm_unpacklo_epi16()`交错排列源操作数`temp_lo`和`temp_hi`的四个低16位整数元素，以形成32位整数乘积。随后对`_mm_unpackhi_epi16()`的调用使用相同源操作数的四个高16位整数元素执行类似操作。图2-1说明了`MulI16_Iavx()`采用的乘积计算方法。
![img/519226_1_En_2_Fig1_HTML.png](img/519226_1_En_2_Fig1_HTML.png)
图2-1 打包的16位有符号整数乘法

函数`MulI32a_Iavx()`重点介绍了一种执行打包的32位有符号整数乘法的方法。此函数使用C++ SIMD内联函数`_mm_mullo_epi32()`来计算每个乘积的低32位。然后使用`_mm_store_si128()`保存打包的32位整数乘积。当计算的乘法乘积不会超过32位有符号整数的值范围时，此技术是合适的。

函数`Mul32b_Iavx()`演示了另一种使用打包的32位有符号整数计算乘积的技术。在初始化`a_vals`和`b_vals`之后，`Mul32b_Iavx()`使用C++ SIMD内联函数`_mm_mul_epi32()`来计算`a.m_I32[0] * b.m_I32[0]`和`a.m_I32[2] * b.m_I32[2]`。请注意，`_mm_mul_epi32()`计算完整的64位乘积。随后的`_mm_srli_si128()`和`_mm_srli_si128()`调用将`a_vals`和`b_vals`右移4个字节（移入零）。进行这些移位的原因是`_mm_mul_epi32()`仅使用其两个操作数的偶数编号元素来执行计算。右移操作有助于通过后续对`_mm_mul_epi32()`的调用来计算乘积`a.m_I32[1] * b.m_I32[1]`和`a.m_I32[3] * b.m_I32[3]`，如图2-2所示。然后通过一系列对`_mm_extract_epi64()`的调用，从`temp1`和`temp4`中提取最终的64位乘积。每个`_mm_extract_epi64()`调用中指定的常量指示要从128位宽的源操作数中提取哪个64位整数。
![img/519226_1_En_2_Fig2_HTML.png](img/519226_1_En_2_Fig2_HTML.png)
图2-2 打包的32位有符号整数乘法

以下是源代码示例Ch02_03的结果：
```
Results for MulI16_Iavx
a[0]:       10  b[0]:       -5  c[0][0]:          -50
a[1]:     3000  b[1]:      100  c[0][1]:       300000
a[2]:    -2000  b[2]:    -9000  c[0][2]:     18000000
a[3]:       42  b[3]:     1000  c[0][3]:        42000
a[4]:    -5000  b[4]:    25000  c[1][0]:   -125000000
a[5]:        8  b[5]:    16384  c[1][1]:       131072
a[6]:    10000  b[6]:     3500  c[1][2]:     35000000
a[7]:      -60  b[7]:     6000  c[1][3]:      -360000

Results for MulI32a_Iavx
a[0]:         10  b[0]:       -500  c[0]:      -5000
a[1]:       3000  b[1]:        100  c[1]:     300000
a[2]:      -2000  b[2]:     -12000  c[2]:   24000000
a[3]:       4200  b[3]:       1000  c[3]:    4200000

Results for MulI32b_Iavx
a[0]:         10  b[0]:       -500  c[0][0]:          -5000
a[1]:       3000  b[1]:        100  c[0][1]:         300000
a[2]:     -40000  b[2]:    -120000  c[1][0]:     4800000000
a[3]:       4200  b[3]:       1000  c[1][1]:        4200000
```

## 整数按位逻辑运算与移位运算

除了标准算术运算外，x86-AVX还支持使用128位宽的打包整数操作数进行其他常见运算。在本节中，你将学习如何执行按位逻辑运算和移位运算。

### 按位逻辑运算

清单2-4展示了示例Ch02_04的源代码。该示例演示了如何使用打包整数操作数执行按位逻辑运算（例如，AND、OR和异或）。

# 清单 2-4 示例 Ch02_04

以下是头文件 `Ch02_04.h` 的内容，其中声明了示例中使用的 SIMD 按位逻辑运算函数：

```cpp
//------------------------------------------------
//               Ch02_04.h
//------------------------------------------------
#pragma once
#include "XmmVal.h"
// Ch02_04_fcpp.cpp
extern void AndU16_Iavx(XmmVal* c, const XmmVal* a, const XmmVal* b);
extern void OrU16_Iavx(XmmVal* c, const XmmVal* a, const XmmVal* b);
extern void XorU16_Iavx(XmmVal* c, const XmmVal* a, const XmmVal* b);
```

接下来是主程序 `Ch02_04.cpp` 和函数实现：

```cpp
//------------------------------------------------
//               Ch02_04.cpp
//------------------------------------------------
#include <iostream>
#include "Ch02_04.h"

static void BitwiseLogical(void);

int main()
{
    BitwiseLogical();
    return 0;
}

static void BitwiseLogical(void)
{
    XmmVal a, b, c;
    const char nl = '\n';

    a.m_U16[0] = 0x1234;      b.m_U16[0] = 0xFF00;
    a.m_U16[1] = 0xABDC;      b.m_U16[1] = 0x00FF;
    a.m_U16[2] = 0xAA55;      b.m_U16[2] = 0xAAAA;
    a.m_U16[3] = 0x1111;      b.m_U16[3] = 0x5555;
    a.m_U16[4] = 0xFFFF;      b.m_U16[4] = 0x8000;
    a.m_U16[5] = 0x7F7F;      b.m_U16[5] = 0x7FFF;
    a.m_U16[6] = 0x9876;      b.m_U16[6] = 0xF0F0;
    a.m_U16[7] = 0x7F00;      b.m_U16[7] = 0x0880;

    AndU16_Iavx(&c, &a, &b);
    std::cout << "Results for AndU16_Iavx" << nl;
    std::cout << "a:  " << a.ToStringU16() << nl;
    std::cout << "b:  " << b.ToStringU16() << nl;
    std::cout << "c:  " << c.ToStringU16() << nl << nl;

    OrU16_Iavx(&c, &a, &b);
    std::cout << "Results for OrU16_Iavx" << nl;
    std::cout << "a:  " << a.ToStringU16() << nl;
    std::cout << "b:  " << b.ToStringU16() << nl;
    std::cout << "c:  " << c.ToStringU16() << nl << nl;

    XorU16_Iavx(&c, &a, &b);
    std::cout << "Results for XorU16_Iavx" << nl;
    std::cout << "a:  " << a.ToStringU16() << nl;
    std::cout << "b:  " << b.ToStringU16() << nl;
    std::cout << "c:  " << c.ToStringU16() << nl;
}
```

以下是 `Ch02_04_fcpp.cpp` 中的函数实现：

```cpp
//------------------------------------------------
//               Ch02_04_fcpp.cpp
//------------------------------------------------
#include "Ch02_04.h"

void AndU16_Iavx(XmmVal* c, const XmmVal* a, const XmmVal* b)
{
    __m128i a_vals = _mm_load_si128 ((__m128i*)a);
    __m128i b_vals = _mm_load_si128 ((__m128i*)b);
    __m128i c_vals = _mm_and_si128(a_vals, b_vals);
    _mm_store_si128 ((__m128i*)c, c_vals);
}

void OrU16_Iavx(XmmVal* c, const XmmVal* a, const XmmVal* b)
{
    __m128i a_vals = _mm_load_si128 ((__m128i*)a);
    __m128i b_vals = _mm_load_si128 ((__m128i*)b);
    __m128i c_vals = _mm_or_si128 (a_vals, b_vals);
    _mm_store_si128 ((__m128i*)c, c_vals);
}

void XorU16_Iavx(XmmVal* c, const XmmVal* a, const XmmVal* b)
{
    __m128i a_vals = _mm_load_si128 ((__m128i*)a);
    __m128i b_vals = _mm_load_si128 ((__m128i*)b);
    __m128i c_vals = _mm_xor_si128 (a_vals, b_vals);
    _mm_store_si128 ((__m128i*)c, c_vals);
}
```

在清单 2-4 中，函数 `BitwiseLogical()` 将 `XmmVal` 变量 `a` 和 `b` 初始化为测试值。然后它调用计算函数 `AndU16_Iavx()`、`OrU16_Iavx()` 和 `XorU16_Iavx()`。这些函数调用相应的 C++ SIMD 内联函数 `_mm_and_si128()`、`_mm_or_si128()` 和 `_mm_xor_si128()`。与打包整数算术运算不同，在打包按位逻辑运算中没有不同的整数元素。处理器只是使用每个 SIMD 操作数的相应位位置来执行指定的布尔运算。以下是源代码示例 Ch02_04 的结果：

```
Results for AndU16_Iavx
a:     1234    ABDC    AA55    1111   |    FFFF    7F7F    9876    7F00
b:     FF00    00FF    AAAA    5555   |    8000    7FFF    F0F0    0880
c:     1200    00DC    AA00    1111   |    8000    7F7F    9070    0800
Results for OrU16_Iavx
a:     1234    ABDC    AA55    1111   |    FFFF    7F7F    9876    7F00
b:     FF00    00FF    AAAA    5555   |    8000    7FFF    F0F0    0880
c:     FF34    ABFF    AAFF    5555   |    FFFF    7FFF    F8F6    7F80
Results for XorU16_Iavx
a:     1234    ABDC    AA55    1111   |    FFFF    7F7F    9876    7F00
b:     FF00    00FF    AAAA    5555   |    8000    7FFF    F0F0    0880
c:     ED34    AB23    00FF    4444   |    7FFF    0080    6886    7780
```

### 移位运算

清单 2-5 展示了示例 Ch02_05 的源代码。该示例说明了几个执行逻辑和算术移位运算的 C++ SIMD 内联函数的用法。

## 源代码示例 Ch02_05

源代码示例 `Ch02_05` 首先使用 16 位宽的整数元素初始化 `XmmVal` 变量 `a`。然后它执行几个执行各种移位运算的计算函数。函数 `SllU16_Iavx()` 使用 C++ SIMD 内联函数 `_mm_slli_epi16()` 将每个 16 位整数元素左移 `count` 位。类似地，函数 `SrlU16_Iavx()` 使用 C++ SIMD 内联函数 `_mm_srli_epi16()` 将每个 16 位整数元素逻辑右移 `count` 位。请注意，`_mm_slli_epi16()` 和 `_mm_srli_epi16()` 分别从左侧或右侧为每个元素移入零。最后的计算由 `SraU16_Iavx()` 执行，它使用 C++ SIMD 内联函数 `_mm_srai_epi16()` 对每个 16 位整数元素执行算术右移。回想一下，整数算术右移使用符号位的值填充空出的位位置。以下是源代码示例 `Ch02_05` 的结果：

```cpp
// Ch02_05.h
#pragma once
#include "XmmVal.h"

// Ch02_05_fcpp.cpp
extern void SllU16_Iavx(XmmVal* c, const XmmVal* a, int count);
extern void SrlU16_Iavx(XmmVal* c, const XmmVal* a, int count);
extern void SraU16_Iavx(XmmVal* c, const XmmVal* a, int count);

// Ch02_05.cpp
#include <iostream>
#include "Ch02_05.h"

static void ShiftU16(void);

int main()
{
    ShiftU16();
    return 0;
}

static void ShiftU16(void)
{
    XmmVal a, c;
    const int count_l = 8;
    const int count_r = 4;
    const char nl = '\n';

    a.m_U16[0] = 0x1234;
    a.m_U16[1] = 0xFFB0;
    a.m_U16[2] = 0x00CC;
    a.m_U16[3] = 0x8080;
    a.m_U16[4] = 0x00FF;
    a.m_U16[5] = 0xAAAA;
    a.m_U16[6] = 0x0F0F;
    a.m_U16[7] = 0x0101;

    SllU16_Iavx(&c, &a, count_l);
    std::cout << "Results for SllU16_Aavx - count = " << count_l << nl;
    std::cout << "a:     " << a.ToString_U16() << nl;
    std::cout << "c:     " << c.ToString_U16() << nl << nl;

    SrlU16_Iavx(&c, &a, count_r);
    std::cout << "Results for SrlU16_Aavx - count = " << count_r << nl;
    std::cout << "a:     " << a.ToString_U16() << nl;
    std::cout << "c:     " << c.ToString_U16() << nl << nl;

    SraU16_Iavx(&c, &a, count_r);
    std::cout << "Results for SraU16_Aavx - count = " << count_r << nl;
    std::cout << "a:     " << a.ToString_U16() << nl;
    std::cout << "c:     " << c.ToString_U16() << nl;
}

// Ch02_05_fcpp.cpp
#include "Ch02_05.h"

void SllU16_Iavx(XmmVal* c, const XmmVal* a, int count)
{
    __m128i a_vals = _mm_load_si128 ((__m128i*)a);
    __m128i b_vals = _mm_slli_epi16 (a_vals, count);
    _mm_store_si128 ((__m128i*)c, b_vals);
}

void SrlU16_Iavx(XmmVal* c, const XmmVal* a, int count)
{
    __m128i a_vals = _mm_load_si128 ((__m128i*)a);
    __m128i b_vals = _mm_srli_epi16 (a_vals, count);
    _mm_store_si128 ((__m128i*)c, b_vals);
}

void SraU16_Iavx(XmmVal* c, const XmmVal* a, int count)
{
    __m128i a_vals = _mm_load_si128 ((__m128i*)a);
    __m128i b_vals = _mm_srai_epi16 (a_vals, count);
    _mm_store_si128 ((__m128i*)c, b_vals);
}
```

```text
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

## C++ SIMD 内联函数命名约定

如果你还没有这样做，现在不妨快速浏览一下 Intel Intrinsics 指南网站（[`https://software.intel.com/sites/landingpage/IntrinsicsGuide/`](https://software.intel.com/sites/landingpage/IntrinsicsGuide/)）。该网站包含描述所有 C++ SIMD 指令函数操作的全面信息。在浏览 Intel Intrinsics 指南网站时，很容易被大量可用的 C++ SIMD（和非 SIMD）内联函数所淹没。幸运的是，大多数 C++ SIMD 内联函数和数据类型都遵循一个简单的命名约定。函数采用 `<前缀>_<内联操作>_<后缀>` 模式命名。`<内联操作>` 组件是一个简短的描述性文本字符串，用于描述操作（例如，`add`、`sub`、`and`、`xor` 等）。

### 表 2-1：C++ SIMD 内联函数名称前缀和后缀

| 字符串 | 类型 | 描述 |
| --- | --- | --- |
| `_mm` | 前缀 | 使用 128 位宽操作数的 X86-AVX 函数 |
| `_mm256` | 前缀 | 使用 256 位宽操作数的 X86-AVX 函数 |
| `_mm512` | 前缀 | 使用 512 位宽操作数的 X86-AVX 函数 |
| `_epi8` | 后缀 | 打包的 8 位有符号整数 |
| `_epi16` | 后缀 | 打包的 16 位有符号整数 |
| `_epi32` | 后缀 | 打包的 32 位有符号整数 |
| `_epi64` | 后缀 | 打包的 64 位有符号整数 |
| `_epu8` | 后缀 | 打包的 8 位无符号整数 |
| `_epu16` | 后缀 | 打包的 16 位无符号整数 |
| `_epu32` | 后缀 | 打包的 32 位无符号整数 |
| `_epu64` | 后缀 | 打包的 64 位有符号整数 |
| `_ss` | 后缀 | 标量单精度浮点数 |
| `_sd` | 后缀 | 标量双精度浮点数 |
| `_ps` | 后缀 | 打包的单精度浮点数 |
| `_pd` | 后缀 | 打包的双精度浮点数 |

需要注意的是，许多使用 128 位宽 SIMD 操作数执行操作的 C++ SIMD 内联函数也将在支持 SSE、SSE2、SSE3、SSSE3、SSE4.1 或 SSE4.2 的处理器上执行。有关更多信息，你可以查阅前面提到的 Intel Intrinsics 指南网站。

### 表 2-2：C++ SIMD 内联数据类型

| 类型 | 描述 |
| --- | --- |
| `__m128` | 128 位宽打包单精度浮点数 |
| `__m128d` | 128 位宽打包双精度浮点数 |
| `__m128i` | 128 位宽打包整数 |

| `__m256` | 256 位宽打包单精度浮点数 |
| `__m256d` | 256 位宽打包双精度浮点数 |
| `__m256i` | 256 位宽打包整数 |
| `__m512` | 512 位宽打包单精度浮点数 |
| `__m512d` | 512 位宽打包单精度浮点数 |
| `__m512i` | 512 位宽打包整数 |

务必记住，任何 C++ SIMD 内联函数和数据类型都未在任何 ISO C++ 标准中定义。主流编译器（如 `Visual C++` 和 `GNU C++`）之间存在细微差异。此外，这些编译器采用不同的技术来实现各种 SIMD 函数和数据类型。如果你正在开发需要在多个平台上运行的代码，则应避免直接引用表 2-2 中所示数据类型的任何内部成员。你可以使用本书中使用的可移植 SIMD 数据类型（例如 `XmmVal`），或者定义自己的可移植 SIMD 数据类型。

## 图像处理算法

到目前为止提供的源代码示例旨在让你熟悉基本的 C++ SIMD 内联函数和常见的打包整数操作。为了充分利用 x86-AVX 的性能优势，你必须开发完整的 SIMD 函数。本节中的源代码示例解释了如何编写几个简单的图像处理函数。

在第一个示例中，你将学习如何利用 x86-AVX 和 C++ SIMD 内联函数来查找 8 位无符号整数数组中的最小值和最大值。此示例具有实际用途，因为数字图像在内存中通常使用 8 位无符号整数的数组或矩阵来排列。此外，许多图像处理算法（例如对比度增强）通常需要确定图像中的最小（最暗）和最大（最亮）像素值。第二个源代码示例说明了如何使用 SIMD 算术计算 8 位无符号整数数组的平均值。这是另一个与图像处理领域直接相关的实际算法示例。最后，你将学习一些用于基准测试 SIMD 函数性能的简单技术。

### 像素最小值与最大值

源代码示例 `Ch02_06` 演示了如何在 8 位无符号整数数组中查找最小值和最大值。该示例还说明了如何在 x86-AVX 计算函数中使用正确对齐的动态分配数组，以及一些性能基准测试技术。清单 2-6 展示了示例 `Ch02_06` 的源代码。

# 清单 2-6

## 示例 Ch02_06

```cpp
//------------------------------------------------
//               Ch02_06.h
//------------------------------------------------
#pragma once
#include <cstdint>
#include <cstddef>

// Ch02_06_fcpp.cpp
extern bool CalcMinMaxU8_Cpp(uint8_t* x_min, uint8_t* x_max, const uint8_t* x, size_t n);
extern bool CalcMinMaxU8_Iavx(uint8_t* x_min, uint8_t* x_max, const uint8_t* x, size_t n);

// Ch02_06_misc.cpp
extern void InitArray(uint8_t* x, size_t n, unsigned int rng_seed);

// Ch02_06_BM.cpp
extern void CalcMinMaxU8_bm();

// c_NumElements 必须大于 0 且为 16 的偶数倍
const size_t c_NumElements = 10000000;
const unsigned int c_RngSeedVal = 23;

//------------------------------------------------
//               Ch02_06_misc.cpp
//------------------------------------------------
#include "Ch02_06.h"
#include "MT.h"

void InitArray(uint8_t* x, size_t n, unsigned int rng_seed)
{
    int rng_min_val = 5;
    int rng_max_val = 250;

    MT::FillArray(x, n, rng_min_val, rng_max_val, rng_seed);

    // 使用已知值作为最小值和最大值（用于测试目的）
    x[(n / 4) * 3 + 1] = 2;
    x[n / 4 + 11] = 3;
    x[n / 2] = 252;
    x[n / 2 + 13] = 253;
    x[n / 8 + 5] = 4;
    x[n / 8 + 7] = 254;
}

//------------------------------------------------
//               Ch02_06.cpp
//------------------------------------------------
#include <iostream>
#include "Ch02_06.h"
#include "AlignedMem.h"

static void CalcMinMaxU8();

int main()
{
    CalcMinMaxU8();
    CalcMinMaxU8_bm();
}

static void CalcMinMaxU8()
{
    size_t n = c_NumElements;

    AlignedArray<uint8_t> x_aa(n, 16);
    uint8_t* x = x_aa.Data();

    InitArray(x, n, c_RngSeedVal);

    uint8_t x_min1 = 0, x_max1 = 0;
    uint8_t x_min2 = 0, x_max2 = 0;

    bool rc1 = CalcMinMaxU8_Cpp(&x_min1, &x_max1, x, n);
    bool rc2 = CalcMinMaxU8_Iavx(&x_min2, &x_max2, x, n);

    std::cout << "x_min1 = " << (int)x_min1 << ", x_max1 = " << (int)x_max1 << '\n';
    std::cout << "x_min2 = " << (int)x_min2 << ", x_max2 = " << (int)x_max2 << '\n';
    std::cout << "rc1 = " << std::boolalpha << rc1 << '\n';
    std::cout << "rc2 = " << rc2 << '\n';
}

//------------------------------------------------
//               Ch02_06_fcpp.cpp
//------------------------------------------------
#include <cstdint>
#include "Ch02_06.h"
#include "AlignedMem.h"

bool CalcMinMaxU8_Cpp(uint8_t* x_min, uint8_t* x_max, const uint8_t* x, size_t n)
{
    if (n == 0 || ((n % 16) != 0))
        return false;

    if (!AlignedMem::IsAligned(x, 16))
        return false;

    uint8_t min_val = 0xff;
    uint8_t max_val = 0;

    for (size_t i = 0; i < n; i++)
    {
        uint8_t x_val = x[i];

        if (x_val < min_val)
            min_val = x_val;

        if (x_val > max_val)
            max_val = x_val;
    }

    *x_min = min_val;
    *x_max = max_val;

    return true;
}

bool CalcMinMaxU8_Iavx(uint8_t* x_min, uint8_t* x_max, const uint8_t* x, size_t n)
{
    if (n == 0 || ((n % 16) != 0))
        return false;

    if (!AlignedMem::IsAligned(x, 16))
        return false;

    __m128i min_vals = _mm_set1_epi8((char)0xff);
    __m128i max_vals = _mm_setzero_si128();

    const size_t num_simd_elements = 16;

    for (size_t i = 0; i < n; i += num_simd_elements)
    {
        __m128i data = _mm_load_si128((const __m128i*)&x[i]);

        min_vals = _mm_min_epu8(min_vals, data);
        max_vals = _mm_max_epu8(max_vals, data);
    }

    // 水平比较以找到 128 位向量中的最小值和最大值
    alignas(16) uint8_t min_array[num_simd_elements];
    alignas(16) uint8_t max_array[num_simd_elements];

    _mm_store_si128((__m128i*)min_array, min_vals);
    _mm_store_si128((__m128i*)max_array, max_vals);

    uint8_t min_val = 0xff;
    uint8_t max_val = 0;

    for (size_t i = 0; i < num_simd_elements; i++)
    {
        if (min_array[i] < min_val)
            min_val = min_array[i];

        if (max_array[i] > max_val)
            max_val = max_array[i];
    }

    *x_min = min_val;
    *x_max = max_val;

    return true;
}

//------------------------------------------------
//               Ch02_06_BM.cpp
//------------------------------------------------
#include <iostream>
#include <string>
#include "Ch02_06.h"
#include "AlignedMem.h"
#include "BmThreadTimer.h"

void CalcMinMaxU8_bm(void)
{
    std::cout << "Running CalcMinMaxU8 benchmark test\n";

    size_t n = c_NumElements;

    AlignedArray<uint8_t> x_aa(n, 16);
    uint8_t* x = x_aa.Data();

    InitArray(x, n, c_RngSeedVal);

    uint8_t x_min0 = 0, x_max0 = 0;
    uint8_t x_min1 = 0, x_max1 = 0;

    const size_t num_it = 500;
    const size_t num_alg = 2;

    BmThreadTimer bmtt(num_it, num_alg);

    for (size_t i = 0; i < num_it; i++)
    {
        bmtt.Start(i, 0);
        CalcMinMaxU8_Cpp(&x_min0, &x_max0, x, n);
        bmtt.Stop(i, 0);

        bmtt.Start(i, 1);
        CalcMinMaxU8_Iavx(&x_min1, &x_max1, x, n);
        bmtt.Stop(i, 1);
    }

    std::string fn = bmtt.BuildCsvFilenameString("Ch02_06_CalcMinMaxU8_bm");

    bmtt.SaveElapsedTimes(fn, BmThreadTimer::EtUnit::MicroSec, 2);

    std::cout << "基准测试时间已保存至文件 " << fn << '\n';
}
```

清单 2-6 中的第一个文件是 `Ch02_06.h`。该文件包含必要的函数声明和一些杂项常量。请注意，函数声明使用了固定宽度整数类型 `uint8_t`，该类型在头文件 `<cstdint>` 中定义。一些程序员（包括我）更喜欢在 SIMD 计算函数中使用固定宽度整数类型，因为它避免了标准 C++ 整数类型 `char`、`short`、`int`、`long` 和 `long long` 的大小歧义。

清单 2-6 中的下一个文件 `Ch02_06_misc.cpp` 包含一个名为 `InitArray()` 的简单函数。该函数使用随机值填充一个 8 位无符号整数数组。实际填充数组的工作由名为 `MT::FillArray()` 的模板函数执行，该函数在头文件 `MT.h` 中定义。此示例的驱动函数名为 `CalcMinMaxU8()`，定义在 `Ch02_06.cpp` 中。在 `CalcMinMaxU8()` 的顶部附近，有语句 `AlignedArray<uint8_t> x_aa(n, 16)`。该语句动态分配一个包含 `n` 个 `uint8_t` 整数的数组，该数组在 16 字节边界上对齐。`MT.h` 和 `AlignedMem.h`（其中包含模板类 `AlignedMem<T>`）的源代码未在清单 2-6 中显示，但包含在软件下载包中。

# 示例 Ch02_06 的 SIMD 优化与基准测试

示例 Ch02_06 的主要计算函数定义在文件 `Ch02_06_fcpp.cpp` 中。该模块中的第一个函数 `CalcMinMaxU8_Cpp()` 用于查找 `uint8_t` 整数数组中的最小值和最大值。该函数使用典型的 C++ 语句编写，不包含任何 C++ SIMD 内联函数，稍后将用于比较和基准测试目的。请注意，在 for 循环开始之前，执行了两次错误检查。第一次错误检查确保 `n` 不等于零且是 16 的整数倍。要求 `n` 是 16 的整数倍并不像看起来那么严格，因为由于 JPEG 算法的处理要求，数码相机图像中的像素数通常是 64 的整数倍。后面的示例将包含可以处理任意大小数组的附加代码。第二次错误检查确保源像素缓冲区 `x` 在 16 字节边界上正确对齐。

与 `CalcMinMaxU8_Cpp()` 对应的 SIMD 函数名为 `CalcMinMaxU8_Iavx()`。该函数首先验证 `n` 的大小和 `x` 的对齐是否正确。下一条语句使用 C++ SIMD 内联函数 `_mm_set1_epi8()` 将 `min_vals` 中的每个 8 位元素设置为 `0xFF`。这也称为广播操作。与非 SIMD 的最小-最大函数不同，`CalcMinMaxU8_Iavx()` 中的 for 循环在扫描像素缓冲区 `x` 时维护 16 个中间像素最小值，变量 `min_val` 保存这些值。下一条语句使用 `_mm_setzero_si128()` 将 `max_vals` 中的每个 8 位元素初始化为 `0x00`。该变量在 for 循环执行期间保存中间像素最大值。

在 for 循环开始之前，常量变量 `num_simd_elements` 被设置为 16，它表示 for 循环每次迭代处理的像素数量。这就是要求 `n` 必须是 16 的整数倍的原因。for 循环本身以调用 `_mm_load_si128()` 开始，该函数从像素缓冲区 `x` 中加载 16 个 8 位无符号整数元素到 `x_vals` 中。下一条语句使用 C++ SIMD 函数 `_mm_min_epu8()` 来更新 `min_vals` 中维护的中间最小值。该函数比较两个 128 位宽的 8 位无符号整数操作数，并返回一个 `__m128i` 值，其中包含每个元素比较后的最小值，如图 2-3 所示。C++ SIMD 内联函数 `_mm_max_epu8()` 执行相应的 8 位无符号整数打包最大值比较，同样如图 2-3 所示。

![](img/519226_1_En_2_Fig3_HTML.png)

图 2-3：使用 `_mm_min_epu8()` 和 `_mm_max_epu8()` 进行像素最小值和最大值比较

for 循环执行完毕后，打包变量 `min_vals` 和 `max_vals` 分别包含了最终的 16 个最小值和最大值。真正的像素最小值和最大值是这些变量中的某一个元素。为了找到真正的最小值和最大值，必须将 `min_vals` 和 `max_vals` 都缩减为单个标量值。对于 `min_vals`，这是通过一系列 `_mm_srli_si128()` 和 `_mm_min_epu8()` 调用来完成的，如图 2-4 所示。将 `max_vals` 缩减为标量值的代码几乎相同，只是它使用了 C++ SIMD 内联函数 `_mm_max_epu8()` 代替。每次缩减操作之后，`CalcMinMaxU8_Iavx()` 使用 `_mm_extract_epi8()` 来提取最终的 8 位无符号整数值。

![](img/519226_1_En_2_Fig4_HTML.png)

图 2-4：使用 `_mm_srli_si128()` 和 `_mm_min_epu8()` 对 `min_vals` 进行缩减

以下是源代码示例 Ch02_06 的结果：

```
Results for CalcMinMaxU8_Cpp
rc1: 1  x_min1: 2  x_max1: 254
Results for CalcMinMaxU8_Iavx
rc2: 1  x_min2: 2  x_max2: 254
Running benchmark function CalcMinMaxU8_bm - please wait
Benchmark times save to file Ch02_06_CalcMinMaxU8_bm_LITHIUM.csv
```

清单 2-6 中的最后一个函数名为 `CalcMinMaxU8_bm()`。该函数包含测量函数 `CalcMinMaxU8_Cpp()` 和 `CalcMinMaxU8_Iavx()` 执行时间的代码。大部分计时测量代码封装在一个名为 `BmThreadTimer` 的 C++ 类中。该类包含两个成员函数 `BmThreadTimer::Start()` 和 `BmThreadTimer::Stop()`，它们实现了一个简单的软件秒表。类 `BmThreadTimer` 还包含一个名为 `BmThreadTimer::SaveElapsedTimes()` 的成员函数，该函数将计时测量结果保存到一个逗号分隔的文本文件中。类 `BmThreadTimer` 的源代码未在清单 2-6 中显示，但包含在源代码下载包中。

表 2-3 包含了使用两款不同 Intel 处理器对函数 `CalcMinMaxU8_Cpp()` 和 `CalcMinMaxU8_Iavx()` 进行基准测试的计时测量结果。这些测量结果是通过一个使用 Visual C++ Release 配置构建的 EXE 文件获得的，代码优化采用默认设置（包括用于最大优化、偏向速度的 `/O2` 开关），但以下选项除外：选择了 AVX 代码生成（`/arch:AVX`）以方便标准 C++ 和 C++ SIMD 内联函数代码之间的“同类”比较（64 位 Visual C++ EXE 文件的默认代码生成选项是 SSE2）；禁用了全程序优化以确保准确的 C++ 函数计时测量。所有计时测量均在运行 Windows 10 的普通台式 PC 上进行。在运行基准测试可执行文件之前，未尝试考虑 PC 之间的任何硬件、软件、操作系统或其他配置差异。两款 CPU 均未超频。本节描述的基准测试条件也将在后续章节中使用。

表 2-3：像素最小值和最大值执行时间（微秒），10,000,000 像素

| CPU | `CalcMinMaxU8_Cpp()` | `CalcMinMaxU8_Iavx()` |
| --- | --- | --- |
| Intel Core i7-8700K | 6549 | 406 |
| Intel Core i5-11600K | 6783 | 304 |

表 2-3 中显示的值是使用 CSV 文件执行时间（每种算法运行 500 次）和 Excel 电子表格函数 `TRIMMEAN(array, 0.10)` 计算得出的。在示例 Ch02_06 中，像素最小-最大值算法的 C++ SIMD 内联函数实现明显优于标准 C++ 版本，且优势巨大。使用 C++ 内联函数实现显著的性能提升并不罕见，尤其是那些能够充分利用 x86 处理器 SIMD 并行性的算法。在本书的其余部分，您将看到更多算法性能加速的示例。

本书引用的基准测试计时测量结果提供了函数执行时间的合理近似值。它们旨在提供一些关于使用标准 C++ 语句编码的函数与使用 C++ SIMD 内联函数编码的函数性能的见解。就像汽车燃油经济性和移动设备电池续航时间估算一样，软件性能基准测试并非一门精确的科学，并且受到各种不可控因素的影响。同样重要的是要记住，本书是关于 x86 SIMD 编程的入门指南，而非基准测试。源代码示例的结构旨在加速对 x86 SIMD 编程技术的学习。此外，前面描述的 Visual C++ 选项主要是出于实际原因选择的，可能并非在所有情况下都能产生最佳性能。Visual C++ 和 GNU C++ 都包含大量可能影响性能的代码生成选项。基准测试计时测量结果应始终在与软件目的相关的上下文中进行解读。本节描述的方法通常是有价值的，但测量结果偶尔会有所不同。附录 A 包含了关于用于开发本书源代码示例的软件工具的更多信息。

## 像素平均强度

本章的最后一个源代码示例 Ch02_07 演示了如何使用打包整数运算计算 8 位无符号整数数组的算术平均值。清单 2-7 显示了示例 Ch02_07 的源代码。

```markdown
# Ch02_07 示例代码分析

## Ch02_07.h 文件
```cpp
#pragma once
#include 
#include 
// Ch02_07_fcpp.cpp
extern bool CalcMeanU8_Cpp(double* mean_x, uint64_t* sum_x, const uint8_t* x, size_t n);
extern bool CalcMeanU8_Iavx(double* mean_x, uint64_t* sum_x, const uint8_t* x, size_t n);
// Ch02_07_misc.cpp
extern void InitArray(uint8_t* x, size_t n, unsigned int seed);
extern bool CheckArgs(const uint8_t* x, size_t n);
// Ch02_07_bm.cpp
extern void CalcMeanU8_bm(void);
// 杂项常量
const size_t `c_NumElements` = 10000000;
const size_t `c_Alignment` = 16;
const unsigned int `c_RngSeedVal` = 29;
extern "C" size_t `g_NumElementsMax`;
```

## Ch02_07_misc.cpp 文件
```cpp
#include "Ch02_07.h"
#include "MT.h"
#include "AlignedMem.h"
size_t `g_NumElementsMax` = 64 * 1024 * 1024;
bool `CheckArgs`(const uint8_t* x, size_t n)
{
if (`n` == 0 || `n` > `g_NumElementsMax`)
return false;
if ((`n` % 64) != 0)
return false;
if (!`AlignedMem::IsAligned`(x, `c_Alignment`))
return false;
return true;
}
void `InitArray`(uint8_t* x, size_t n, unsigned int rng_seed)
{
int rng_min_val = 0;
int rng_max_val = 255;
`MT::FillArray`(x, n, rng_min_val, rng_max_val, rng_seed);
}
```

## Ch02_07.cpp 文件
```cpp
#include 
#include 
#include "Ch02_07.h"
#include "AlignedMem.h"
static void `CalcMeanU8`(void);
int main()
{
`CalcMeanU8`();
`CalcMeanU8_bm`();
}
static void `CalcMeanU8`(void)
{
const char nl = '\n';
const size_t n = `c_NumElements`;
`AlignedArray` x_aa(n, 16);
uint8_t* x = x_aa.`Data`();
`InitArray`(x, n, `c_RngSeedVal`);
bool rc0, rc1;
uint64_t sum_x0, sum_x1;
double mean_x0, mean_x1;
rc0 = `CalcMeanU8_Cpp`(&mean_x0, &sum_x0, x, n);
rc1 = `CalcMeanU8_Iavx`(&mean_x1, &sum_x1, x, n);
std::cout 
## Ch02_07_fcpp.cpp 文件
```cpp
#include "Ch02_07.h"
bool `CalcMeanU8_Cpp`(double* mean_x, uint64_t* sum_x, const uint8_t* x, size_t n)
{
if (!`CheckArgs`(x, n))
return false;
uint64_t sum_x_temp = 0;
for (size_t i = 0; i < n; i++)
sum_x_temp += x[i];
*sum_x = sum_x_temp;
*mean_x = (double)sum_x_temp / n;
return true;
}
bool `CalcMeanU8_Iavx`(double* mean_x, uint64_t* sum_x, const uint8_t* x, size_t n)
{
if (!`CheckArgs`(x, n))
return false;
const size_t num_simd_elements = 16;
__m128i packed_zero = `_mm_setzero_si128`();
__m128i pixel_sums_u32 = `_mm_setzero_si128`();
for (size_t i = 0; i < n; i += num_simd_elements * 4)
{
__m128i pixel_vals_u8, pixel_vals_lo_u16, pixel_vals_hi_u16;
__m128i pixel_sums_u16 = `_mm_setzero_si128`();
// 处理像素 `x[i:i+15]`
pixel_vals_u8 = `_mm_load_si128`((__m128i*)&x[i]);
pixel_vals_lo_u16 = `_mm_unpacklo_epi8`(pixel_vals_u8, packed_zero);
pixel_vals_hi_u16 = `_mm_unpackhi_epi8`(pixel_vals_u8, packed_zero);
pixel_sums_u16 = `_mm_add_epi16`(pixel_sums_u16, pixel_vals_lo_u16);
pixel_sums_u16 = `_mm_add_epi16`(pixel_sums_u16, pixel_vals_hi_u16);
// 处理像素 `x[i+16:i+31]`
pixel_vals_u8 = `_mm_load_si128`((__m128i*)&x[i + 16]);
pixel_vals_lo_u16 = `_mm_unpacklo_epi8`(pixel_vals_u8, packed_zero);
pixel_vals_hi_u16 = `_mm_unpackhi_epi8`(pixel_vals_u8, packed_zero);
pixel_sums_u16 = `_mm_add_epi16`(pixel_sums_u16, pixel_vals_lo_u16);
pixel_sums_u16 = `_mm_add_epi16`(pixel_sums_u16, pixel_vals_hi_u16);
// 处理像素 `x[i+32:i+47]`
pixel_vals_u8 = `_mm_load_si128`((__m128i*)&x[i + 32]);
pixel_vals_lo_u16 = `_mm_unpacklo_epi8`(pixel_vals_u8, packed_zero);
pixel_vals_hi_u16 = `_mm_unpackhi_epi8`(pixel_vals_u8, packed_zero);
pixel_sums_u16 = `_mm_add_epi16`(pixel_sums_u16, pixel_vals_lo_u16);
pixel_sums_u16 = `_mm_add_epi16`(pixel_sums_u16, pixel_vals_hi_u16);
// 处理像素 `x[i+48:i+63]`
pixel_vals_u8 = `_mm_load_si128`((__m128i*)&x[i + 48]);
pixel_vals_lo_u16 = `_mm_unpacklo_epi8`(pixel_vals_u8, packed_zero);
pixel_vals_hi_u16 = `_mm_unpackhi_epi8`(pixel_vals_u8, packed_zero);
pixel_sums_u16 = `_mm_add_epi16`(pixel_sums_u16, pixel_vals_lo_u16);
pixel_sums_u16 = `_mm_add_epi16`(pixel_sums_u16, pixel_vals_hi_u16);
// 将 `pixel_sums_u16` 转换为 u32，然后更新 `pixel_sums_u32`
__m128i pixel_sums_lo_u32 = `_mm_unpacklo_epi16`(pixel_sums_u16, packed_zero);
__m128i pixel_sums_hi_u32 = `_mm_unpackhi_epi16`(pixel_sums_u16, packed_zero);
pixel_sums_u32 = `_mm_add_epi32`(pixel_sums_u32, pixel_sums_lo_u32);
pixel_sums_u32 = `_mm_add_epi32`(pixel_sums_u32, pixel_sums_hi_u32);
}
// 将 `pixel_sums_u32` 归约为单个总和值
uint64_t pixel_sum = `_mm_extract_epi32`(pixel_sums_u32, 0);
pixel_sum += `_mm_extract_epi32`(pixel_sums_u32, 1);
pixel_sum += `_mm_extract_epi32`(pixel_sums_u32, 2);
pixel_sum += `_mm_extract_epi32`(pixel_sums_u32, 3);
// 计算均值
*sum_x = pixel_sum;
*mean_x = (double)pixel_sum / n;
return true;
}
```

## 附录
清单 2-7
示例 `Ch02_07`
```

本例中的代码组织方式与 `Ch02_06` 类似。文件 `Ch02_07_misc.cpp` 包含两个函数：`CheckArgs()` 和 `InitArray()`，分别用于执行参数检查和数组初始化。请注意，源数组的大小必须是 64 的整数倍，并且按 16 字节边界对齐。函数 `CheckArgs()` 还会验证数组元素个数 `n` 是否小于 `g_NumElementsMax`。此大小限制使得 C++ SIMD 代码能够使用打包的 32 位无符号整数执行中间计算，而无需为算术溢出设置任何保护措施。

计算数组均值的过程很直接：函数需要对数组元素求和，然后将该总和除以元素总数。函数 `CalcMeanU8_Cpp()` 通过一个简单的 `for` 循环和标量浮点除法来实现这一点。

对应的 C++ SIMD 函数名为 `CalcMeanU8_Iavx()`。在使用 `CheckArgs()` 进行参数验证后，`CalcMeanU8_Iavx()` 将变量 `packed_zero` 和 `pixel_sums_u32` 初始化为全零。前者在 `for` 循环中用于执行无符号整数的大小提升，后者则维护四个 32 位无符号整数中间和值。接下来是主 `for` 循环。请注意，每个 `for` 循环迭代处理 64 个数组元素，因为索引变量 `i` 的增量是 `num_simd_elements * 4`。这样做的原因是，它减少了计算最终像素和所需的从 8 位到 32 位无符号整数的大小提升次数。

`for` 循环的第一个可执行语句将 `pixel_sums_u16` 置零。该变量保存八个 16 位无符号整数和。随后调用的 `_mm_load_si128()` 将 16 个像素加载到变量 `pixel_vals_u8` 中。接下来的两条语句使用 C++ SIMD 内联函数 `_mm_unpacklo_epi8()` 和 `_mm_unpackhi_epi8()` 将像素值从 8 位大小提升到 16 位。完成此大小提升任务后，`for` 循环执行两次 `_mm_add_epi16()` 调用来更新中间打包和值 `pixel_sums_u16`，如图 2-5 所示。`for` 循环将此像素加载和大小提升求和序列再重复三次。`for` 循环中的最后一个代码块将 `pixel_sums_u16` 中的 16 位无符号整数值提升到 32 位，并将这些值加到 `pixel_sums_u32` 中。`for` 循环使用 C++ SIMD 内联函数 `_mm_unpacklo_epi16()` 和 `_mm_unpackhi_epi16()` 来执行大小提升，并使用 `_mm_add_epi32()` 来执行打包的 32 位加法。

![](img/519226_1_En_2_Fig5_HTML.png)

图 2-5

`CalcMeanU8_Iavx()` 中使用的像素大小提升与求和序列

`for` 循环执行完毕后，使用四次 `_mm_extract_epi32()` 调用来从 `pixel_sums_u32` 中提取每个 32 位无符号整数中间和值。将这些值求和后，使用标量浮点除法计算最终的像素均值。以下是源代码示例 `Ch02_07` 的结果：

```
Results for CalcMeanU8_Cpp
rc0: 1  sum_x0: 1275046509  mean_x0: 127.504651
Results for CalcMeanU8_Iavx
rc1: 1  sum_x1: 1275046509  mean_x1: 127.504651
Running benchmark function CalcMeanU8_bm - please wait
Benchmark times save to file Ch02_07_CalcMeanU8_bm_LITHIUM.csv
```

表 2-4 显示了源代码示例 `Ch02_07` 的一些基准测试计时测量结果。虽然性能提升不如前一个示例显著，但使用 C++ SIMD 内联函数计算像素数组的算术平均值，与标准 C++ 方法相比，仍然带来了相当大的性能提升。

表 2-4

像素数组算术平均执行时间（微秒），10,000,000 像素

| CPU | `CalcMeanU8_Cpp()` | `CalcMeanU8_Iavx()` |
| --- | --- | --- |
| Intel Core i7-8700K | 2234 | 462 |
| Intel Core i5-11600K | 1856 | 288 |

## 总结

表 2-5 总结了本章源代码示例中使用的 C++ SIMD 内联函数。它还列出了各种大小变体的后缀。在继续下一章之前，您应该理解表 2-5 中每个函数所执行的 SIMD 算术计算或数据操作。

表 2-5

第 2 章 C++ SIMD 内联函数总结

| C++ SIMD 函数名 | 描述 |
| --- | --- |
| `_mm_add_epi8, _epi16, _epi32, _epi64` | 打包整数加法 |
| `_mm_adds_epi8, _epi16` | 打包有符号整数加法（饱和） |
| `_mm_adds_epu8, _epu16` | 打包无符号整数加法（饱和） |
| `_mm_and_si128` | 按位逻辑与 |
| `_mm_extract_epi8, _epi16, _epi32, _epi64` | 提取整数 |
| `_mm_load_si128` | 加载（对齐的）128 位宽打包整数 |
| `_mm_max_epi8, _epi16, _epi32, _epi64` | 打包有符号整数最大值 |
| `_mm_max_epu8, _epu16, _epu32, _epu64` | 打包无符号整数最大值 |
| `_mm_min_epi8, _epi16, _epi32, _epi64` | 打包有符号整数最小值 |
| `_mm_min_epu8, _epu16, _epu32, _epu64` | 打包无符号整数最小值 |
| `_mm_mul_epi32` | 打包 32 位有符号整数乘法 |
| `_mm_mul_epu32` | 打包 32 位无符号整数乘法 |
| `_mm_mulhi_epi16` | 打包 16 位有符号整数乘法（取高位结果） |
| `_mm_mulhi_epu16` | 打包 16 位无符号整数乘法（取高位结果） |
| `_mm_mullo_epi16, _epi32, _epi64` | 打包有符号整数乘法（取低位结果） |
| `_mm_or_si128` | 按位逻辑或 |
| `_mm_set1_epi8, _epi16, _epi32, _epi64` | 将整数常量广播到所有元素 |
| `_mm_setzero_si128` | 将 128 位宽 SIMD 操作数设置为全零 |
| `_mm_slli_epi16, _epi32, _epi64` | 打包整数逻辑左移 |
| `_mm_slli_si128` | 128 位宽逻辑左移 |
| `_mm_srai_epi16, _epi32, _epi64` | 打包整数算术右移 |
| `_mm_srli_epi16, _epi32, _epi64` | 打包整数逻辑右移 |
| `_mm_srli_si128` | 128 位宽逻辑右移 |
| `_mm_store_si128` | 存储（对齐的）128 位宽打包整数 |
| `_mm_sub_epi8, _epi16, _epi32, _epi64` | 打包整数减法 |
| `_mm_subs_epi8, _epi16` | 打包有符号整数减法（饱和） |
| `_mm_subs_epu8, _epu16` | 打包无符号整数减法（饱和） |
| `_mm_unpackhi_epi8, _epi16, _epi32, _epi64` | 解包并交错高阶整数 |
| `_mm_unpacklo_epi8, _epi16, _epi32, _epi64` | 解包并交错低阶整数 |
| `_mm_xor_si128` | 按位逻辑异或 |