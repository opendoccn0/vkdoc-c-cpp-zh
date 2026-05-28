# 3. AVX C++ 编程：第二部分

前一章的源代码示例通过使用打包整数操作数和 C++ SIMD 内联函数，阐明了 AVX 的基础知识。在本章中，您将学习如何使用 C++ SIMD 内联函数来利用 AVX 的浮点能力。本章首先通过一系列示例来演示使用打包浮点操作数的常见算术运算。接着是一节内容，解释如何使用浮点数组执行 SIMD 计算。最后一节则演示了使用浮点矩阵的 SIMD 操作。

## 浮点运算

在本节中，您将学习三个源代码示例，这些示例演示了使用单精度和双精度值的基本 SIMD 浮点运算。第一个示例解释了基本的打包浮点算术。第二个源代码示例演示了打包浮点比较操作。本节的最后一个源代码示例描述了打包浮点转换。

### 浮点算术

清单 3-1 展示了示例 `Ch03_01` 的源代码。该示例重点演示了常见的浮点算术运算，包括使用 256 位宽打包操作数的加法、减法、乘法、除法和平方根。

```
//------------------------------------------------
//               YmmVal.h
//------------------------------------------------
#pragma once
#include 
#include 
#include 
#include 
struct alignas(32) YmmVal
{
public:
union
{
int8_t m_I8[32];
int16_t m_I16[16];
int32_t m_I32[8];
int64_t m_I64[4];
uint8_t m_U8[32];
uint16_t m_U16[16];
uint32_t m_U32[8];
uint64_t m_U64[4];
float m_F32[8];
double m_F64[4];
};
// 文件 YmmVal.h 的其余部分 ...
//------------------------------------------------
//               Ch03_01.h
//------------------------------------------------
#pragma once
#include "YmmVal.h"
// Ch03_01_fcpp.cpp
extern void PackedMathF32_Iavx(YmmVal c[8], const YmmVal* a, const YmmVal* b);
extern void PackedMathF64_Iavx(YmmVal c[8], const YmmVal* a, const YmmVal* b);
//------------------------------------------------
//               Ch03_01.cpp
//------------------------------------------------
#include 
#include 
#include 
#define _USE_MATH_DEFINES
#include 
#include "Ch03_01.h"
static void PackedMathF32();
static void PackedMathF64();
static const char* c_OprStr[8] =
{
"Add", "Sub", "Mul", "Div", "Min", "Max", "Sqrt a", "Abs b"
};
int main()
{
const char nl = '\n';
PackedMathF32();
std::cout 
#include 
#include 
#include "Ch03_01.h"
void PackedMathF32_Iavx(YmmVal c[8], const YmmVal* a, const YmmVal* b)
{
__m256 a_vals = _mm256_load_ps((float*)a);
__m256 b_vals = _mm256_load_ps((float*)b);
const uint32_t abs_mask_val = 0x7FFFFFFF;
__m256 abs_mask = _mm256_broadcast_ss((float*)&abs_mask_val);
__m256 c_vals0 = _mm256_add_ps(a_vals, b_vals);
__m256 c_vals1 = _mm256_sub_ps(a_vals, b_vals);
__m256 c_vals2 = _mm256_mul_ps(a_vals, b_vals);
__m256 c_vals3 = _mm256_div_ps(a_vals, b_vals);
__m256 c_vals4 = _mm256_min_ps(a_vals, b_vals);
__m256 c_vals5 = _mm256_max_ps(a_vals, b_vals);
__m256 c_vals6 = _mm256_sqrt_ps(a_vals);
__m256 c_vals7 = _mm256_and_ps(b_vals, abs_mask);
_mm256_store_ps((float*)&c[0], c_vals0);
_mm256_store_ps((float*)&c[1], c_vals1);
_mm256_store_ps((float*)&c[2], c_vals2);
_mm256_store_ps((float*)&c[3], c_vals3);
_mm256_store_ps((float*)&c[4], c_vals4);
_mm256_store_ps((float*)&c[5], c_vals5);
_mm256_store_ps((float*)&c[6], c_vals6);
_mm256_store_ps((float*)&c[7], c_vals7);
}
void PackedMathF64_Iavx(YmmVal c[8], const YmmVal* a, const YmmVal* b)
{
__m256d a_vals = _mm256_load_pd((double*)a);
__m256d b_vals = _mm256_load_pd((double*)b);
const uint64_t abs_mask_val = 0x7FFFFFFFFFFFFFFF;
__m256d abs_mask = _mm256_broadcast_sd((double*)&abs_mask_val);
__m256d c_vals0 = _mm256_add_pd(a_vals, b_vals);
__m256d c_vals1 = _mm256_sub_pd(a_vals, b_vals);
__m256d c_vals2 = _mm256_mul_pd(a_vals, b_vals);
__m256d c_vals3 = _mm256_div_pd(a_vals, b_vals);
__m256d c_vals4 = _mm256_min_pd(a_vals, b_vals);
__m256d c_vals5 = _mm256_max_pd(a_vals, b_vals);
__m256d c_vals6 = _mm256_sqrt_pd(a_vals);
__m256d c_vals7 = _mm256_and_pd(b_vals, abs_mask);
_mm256_store_pd((double*)&c[0], c_vals0);
_mm256_store_pd((double*)&c[1], c_vals1);
_mm256_store_pd((double*)&c[2], c_vals2);
_mm256_store_pd((double*)&c[3], c_vals3);
_mm256_store_pd((double*)&c[4], c_vals4);
_mm256_store_pd((double*)&c[5], c_vals5);
_mm256_store_pd((double*)&c[6], c_vals6);
_mm256_store_pd((double*)&c[7], c_vals7);
}
清单 3-1
示例 Ch03_01
```

清单 3-1 首先声明了一个名为 `YmmVal` 的 C++ 结构体。与你在第 2 章中看到的 `XmmVal` 结构体类似，该结构体包含一个可公开访问的匿名联合体，其成员对应于可与 256 位宽的 x86-AVX 操作数一起使用的打包数据类型。请注意，`YmmVal` 是使用 `alignas(32)` 说明符声明的，该说明符指示 C++ 编译器将每个 `YmmVal` 实例按 32 字节边界对齐。本示例中使用的一些 C++ 内联函数要求其内存操作数按 32 字节边界对齐。如第 2 章所述，这可以提高性能。结构体 `YmmVal` 还定义了几个成员函数，用于格式化并显示 `YmmVal` 变量的内容。这些成员函数的源代码未在清单 3-1 中显示，但包含在软件下载包中。

在 `YmmVal` 声明之后是头文件 `Ch03_01.h`。该文件包含了此源代码示例的 C++ 函数声明。请注意，在 `Ch03_01.h` 中声明的函数需要先前声明的 `YmmVal` 结构体。清单 3-1 中的下一个文件 `Ch03_01.cpp` 包含了函数 `PackedMathF32()` 和 `PackedMathF64()`。这些函数为 SIMD 计算函数执行 `YmmVal` 变量初始化。它们还包含将结果流式输出到 `std::cout` 的代码。请注意，函数 `YmmVal::ToStringF32()` 和 `YmmVal::ToStringF64()` 需要一个整数参数值。该值指定将哪个元素组格式化为字符串。

清单 3-1 中的最后一个文件名为 `Ch03_01_fcpp.cpp`。该文件包含 SIMD 计算函数 `PackedMathF32_Iavx()` 和 `PackedMathF64_Iavx()`。`PackedMathF32_Iavx()` 的第一个可执行语句使用 C++ SIMD 内联函数 `_mm256_load_ps()` 将八个单精度浮点值加载到 `a_vals` 中。请注意，`a_vals` 被声明为 `__m256` 类型，这是一种 256 位宽的 C++ SIMD 内联数据类型，可容纳八个单精度浮点值。接下来的语句也使用 C++ SIMD 内联函数 `_mm256_load_ps()` 来初始化 `b_vals`。请注意，函数 `_mm256_load_ps()` 要求指定的源操作数按 32 字节边界对齐。

在初始化 `a_vals` 和 `b_vals` 之后，函数 `PackedMathF32_Iavx()` 使用 C++ SIMD 内联函数 `_mm256_broadcast_ss()` 创建一个打包掩码，该掩码将用于计算打包的单精度浮点绝对值。此函数将常量 `0x7FFFFFFF` 广播到 `abs_mask` 中的每个浮点元素。单精度浮点值的绝对值可以通过将其符号位（即最高有效位）设置为零来计算，而掩码值 `0x7FFFFFFF` 则有助于使用按位逻辑 AND 运算进行绝对值计算。

`PackedMathF32_Iavx()` 中的下一个代码块使用 `a_vals` 和 `b_vals` 执行各种打包浮点算术运算。每个 C++ SIMD 内联函数执行的算术运算应根据每个函数名称的中间文本即可明确。函数名称后缀 `_ps` 表示 C++ SIMD 内联函数使用打包的单精度浮点值执行其计算。第 2 章包含有关 C++ SIMD 内联函数所用命名约定的更多信息。

清单 3-1 中的最后一个函数 `PackedMathF64_Iavx()` 是 `PackedMathF32_Iavx()` 的打包双精度浮点数对应版本。请注意，该函数使用了 `__m256d` C++ SIMD 内部数据类型，该类型可容纳四个双精度浮点数值。函数 `PackedMathF32_Iavx()` 和 `PackedMathF64_Iavx()` 之间唯一的变化在于，后者使用了 C++ SIMD 内部函数的打包双精度浮点数版本。这些函数在其名称中使用了 `_pd` 后缀，而非 `_ps` 后缀。以下是源代码示例 `Ch03_01` 的输出结果：

## `PackedMathF32_Iavx` 测试结果
```
Results for PackedMathF32_Iavx
a lo:         36.000000        0.031250   |        2.000000      42.000000
b lo:         -0.111111       64.000000   |       -0.062500       8.666667
Add           35.888889       64.031250   |        1.937500      50.666668
Sub           36.111111      -63.968750   |        2.062500      33.333332
Mul           -4.000000        2.000000   |       -0.125000     364.000000
Div         -324.000000        0.000488   |      -32.000000       4.846154
Min           -0.111111        0.031250   |       -0.062500       8.666667
Max           36.000000       64.000000   |        2.000000      42.000000
Sqrt a         6.000000        0.176777   |        1.414214       6.480741
Abs b          0.111111       64.000000   |        0.062500       8.666667
a hi:          3.141593       18.600000   |        3.000000     142.000000
b hi:         -4.000000      -64.000000   |       -5.950000       1.414214
Add           -0.858407      -45.400002   |       -2.950000     143.414215
Sub            7.141593       82.599998   |        8.950000     140.585785
Mul          -12.566371    -1190.400024   |      -17.849998     200.818329
Div           -0.785398       -0.290625   |       -0.504202     100.409164
Min           -4.000000      -64.000000   |       -5.950000       1.414214
Max            3.141593       18.600000   |        3.000000     142.000000
Sqrt a         1.772454        4.312772   |        1.732051      11.916375
Abs b          4.000000       64.000000   |        5.950000       1.414214
```

## `PackedMathF64_Iavx` 测试结果
```
Results for PackedMathF64_Iavx
a lo:                    2.000000000000   |                 4.000000000000
b lo:                    3.141592653590   |                 2.718281828459
Add                      5.141592653590   |                 6.718281828459
Sub                     -1.141592653590   |                 1.281718171541
Mul                      6.283185307180   |                10.873127313836
Div                      0.636619772368   |                 1.471517764686
Min                      2.000000000000   |                 2.718281828459
Max                      3.141592653590   |                 4.000000000000
Sqrt a                   1.414213562373   |                 2.000000000000
Abs b                    3.141592653590   |                 2.718281828459
a hi:                    7.500000000000   |                 3.000000000000
b hi:                   -9.125000000000   |                -3.141592653590
Add                     -1.625000000000   |                -0.141592653590
Sub                     16.625000000000   |                 6.141592653590
Mul                    -68.437500000000   |                -9.424777960769
Div                     -0.821917808219   |                -0.954929658551
Min                     -9.125000000000   |                -3.141592653590
Max                      7.500000000000   |                 3.000000000000
Sqrt a                   2.738612787526   |                 1.732050807569
Abs b                    9.125000000000   |                 3.141592653590
```

### `浮点数比较`

下一个源代码示例 `Ch03_02` 演示了使用打包单精度和双精度值进行的打包浮点数比较。`清单 3-2` 展示了示例 `Ch03_02` 的源代码。

# 源代码示例：Ch03_02

## 头文件声明

```cpp
//------------------------------------------------
//               Ch03_02.h
//------------------------------------------------
#pragma once
#include "YmmVal.h"

// Ch03_02_fcpp.cpp
extern void PackedCompareF32_Iavx(YmmVal c[8], const YmmVal* a, const YmmVal* b);
extern void PackedCompareF64_Iavx(YmmVal c[8], const YmmVal* a, const YmmVal* b);
```

## 主程序文件

```cpp
//------------------------------------------------
//               Ch03_02.cpp
//------------------------------------------------
#include <iostream>
#include <cstring>
#include <iomanip>
#define _USE_MATH_DEFINES
#include <cmath>
#include <immintrin.h>
#include "Ch03_02.h"

static void PackedCompareF32();
static void PackedCompareF64();

static const char* c_CmpStr[8] =
{
    "EQ", "NE", "LT", "LE", "GT", "GE", "ORDERED", "UNORDERED"
};

int main()
{
    const char nl = '\n';
    PackedCompareF32();
    std::cout << nl << nl;

    PackedCompareF64();
    std::cout << nl << nl;

    return 0;
}

static void PackedCompareF32()
{
    YmmVal a, b, c[8];
    YmmVal qnan_f32 = YmmVal::quiet_NaN();

    a.m_F32[0] = 2.0f;               b.m_F32[0] = 1.0f;
    a.m_F32[1] = 7.0f;               b.m_F32[1] = 12.0f;
    a.m_F32[2] = -6.0f;              b.m_F32[2] = -6.0f;
    a.m_F32[3] = 3.0f;               b.m_F32[3] = 8.0f;
    a.m_F32[4] = -16.0f;             b.m_F32[4] = -36.0f;
    a.m_F32[5] = 3.5f;               b.m_F32[5] = 3.5f;
    a.m_F32[6] = (float)M_PI;        b.m_F32[6] = -6.0f;
    a.m_F32[7] = (float)M_SQRT2;     b.m_F32[7] = qnan_f32.m_F32[0];

    PackedCompareF32_Iavx(c, &a, &b);

    size_t w = 9;
    std::cout << "PackedCompareF32 results:\n";

    for (size_t i = 0; i < 8; i++)
    {
        std::cout << "Test " << i << " (" << c_CmpStr[i] << "): ";
        std::cout << "a[" << i << "] = " << std::setw(w) << a.m_F32[i] << "  ";
        std::cout << "b[" << i << "] = " << std::setw(w) << b.m_F32[i] << "  ";
        std::cout << "c[" << i << "] = " << std::setw(w) << c[i].m_F32[0] << std::endl;
    }
}

static void PackedCompareF64()
{
    YmmVal a, b, c[8];
    YmmVal qnan_f64 = YmmVal::quiet_NaN();

    a.m_F64[0] = 2.0;       b.m_F64[0] = M_E;
    a.m_F64[1] = M_PI;      b.m_F64[1] = -M_1_PI;
    a.m_F64[2] = 12.0;      b.m_F64[2] = 42;
    a.m_F64[3] = qnan_f64.m_F64[0];   b.m_F64[3] = M_SQRT2;

    PackedCompareF64_Iavx(c, &a, &b);

    size_t w = 9;
    std::cout << "PackedCompareF64 results:\n";

    for (size_t i = 0; i < 8; i++)
    {
        std::cout << "Test " << i << " (" << c_CmpStr[i] << "): ";
        std::cout << "a[" << i << "] = " << std::setw(w) << a.m_F64[i] << "  ";
        std::cout << "b[" << i << "] = " << std::setw(w) << b.m_F64[i] << "  ";
        std::cout << "c[" << i << "] = " << std::setw(w) << c[i].m_F64[0] << std::endl;
    }
}
```

## 浮点数比较函数实现

```cpp
#include "Ch03_02.h"

void PackedCompareF32_Iavx(YmmVal c[8], const YmmVal* a, const YmmVal* b)
{
    __m256 a_vals = _mm256_load_ps((float*)a);
    __m256 b_vals = _mm256_load_ps((float*)b);

    __m256 c_vals0 = _mm256_cmp_ps(a_vals, b_vals, _CMP_EQ_OQ);
    __m256 c_vals1 = _mm256_cmp_ps(a_vals, b_vals, _CMP_NEQ_OQ);
    __m256 c_vals2 = _mm256_cmp_ps(a_vals, b_vals, _CMP_LT_OQ);
    __m256 c_vals3 = _mm256_cmp_ps(a_vals, b_vals, _CMP_LE_OQ);
    __m256 c_vals4 = _mm256_cmp_ps(a_vals, b_vals, _CMP_GT_OQ);
    __m256 c_vals5 = _mm256_cmp_ps(a_vals, b_vals, _CMP_GE_OQ);
    __m256 c_vals6 = _mm256_cmp_ps(a_vals, b_vals, _CMP_ORD_Q);
    __m256 c_vals7 = _mm256_cmp_ps(a_vals, b_vals, _CMP_UNORD_Q);

    _mm256_store_ps((float*)&c[0], c_vals0);
    _mm256_store_ps((float*)&c[1], c_vals1);
    _mm256_store_ps((float*)&c[2], c_vals2);
    _mm256_store_ps((float*)&c[3], c_vals3);
    _mm256_store_ps((float*)&c[4], c_vals4);
    _mm256_store_ps((float*)&c[5], c_vals5);
    _mm256_store_ps((float*)&c[6], c_vals6);
    _mm256_store_ps((float*)&c[7], c_vals7);
}

void PackedCompareF64_Iavx(YmmVal c[8], const YmmVal* a, const YmmVal* b)
{
    __m256d a_vals = _mm256_load_pd((double*)a);
    __m256d b_vals = _mm256_load_pd((double*)b);

    __m256d c_vals0 = _mm256_cmp_pd(a_vals, b_vals, _CMP_EQ_OQ);
    __m256d c_vals1 = _mm256_cmp_pd(a_vals, b_vals, _CMP_NEQ_OQ);
    __m256d c_vals2 = _mm256_cmp_pd(a_vals, b_vals, _CMP_LT_OQ);
    __m256d c_vals3 = _mm256_cmp_pd(a_vals, b_vals, _CMP_LE_OQ);
    __m256d c_vals4 = _mm256_cmp_pd(a_vals, b_vals, _CMP_GT_OQ);
    __m256d c_vals5 = _mm256_cmp_pd(a_vals, b_vals, _CMP_GE_OQ);
    __m256d c_vals6 = _mm256_cmp_pd(a_vals, b_vals, _CMP_ORD_Q);
    __m256d c_vals7 = _mm256_cmp_pd(a_vals, b_vals, _CMP_UNORD_Q);

    _mm256_store_pd((double*)&c[0], c_vals0);
    _mm256_store_pd((double*)&c[1], c_vals1);
    _mm256_store_pd((double*)&c[2], c_vals2);
    _mm256_store_pd((double*)&c[3], c_vals3);
    _mm256_store_pd((double*)&c[4], c_vals4);
    _mm256_store_pd((double*)&c[5], c_vals5);
    _mm256_store_pd((double*)&c[6], c_vals6);
    _mm256_store_pd((double*)&c[7], c_vals7);
}
```

### 清单 3-2：示例 `Ch03_02`

在查看源代码之前，有必要先说明一下浮点数比较操作。与整数比较不同，浮点数比较有四种可能的结果：小于、等于、大于或无序。当其中一个操作数是 `NaN`（非数值）或非法值时，就会产生无序结果。根据 IEEE-754 浮点运算标准，当浮点运算的结果未定义时（例如，除以零或对负数开平方），x86 处理器会生成一个 `NaN`。程序员有责任防止 `NaN` 的出现，或添加额外的错误处理代码。附录 B 包含了一些参考资料，你可以查阅以获取更多关于浮点运算和 IEEE-754 标准的信息。你还会在第 10 章中了解更多关于 x86-AVX 浮点架构的知识。

清单 3-2 包含了一个名为 `PackedCompareF32()` 的函数。该函数使用单精度浮点值初始化 `YmmVal` 变量 `a` 和 `b`。请注意，值 `qnan_f32`（一个 QNaN）被赋值给了 `b.m_F32[7]`。QNaN（静默 NaN）是一种 NaN，处理器在大多数算术运算中会传播它而不引发异常。变量初始化之后，调用了函数 `PackedComareF32_Iavx()`，该函数执行了几个打包浮点比较操作。在 `PackedCompareF32_Iavx()` 执行之后，结果被流式输出到 `std::cout`。函数 `PackedCompareF64()` 与 `PackedCompareF32()` 类似，区别在于它使用的是双精度值而非单精度值。

同样在清单 3-2 中展示的函数 `PackedCompareF32_Iavx()`，其执行始于两次 `_mm256_load_ps()` 调用，用于初始化 `a_vals` 和 `b_vals`。接下来的代码块使用 C++ SIMD 内联函数 `_mm256_cmp_ps()` 执行打包的单精度浮点比较。该函数使用 `a_vals` 和 `b_vals` 的对应元素执行八个并发的浮点比较。比较的类型由 `_mm256_cmp_ps()` 的第三个参数指定，这个常量值通常被称为比较谓词。每个单精度浮点元素比较的结果是：如果比较谓词为真，则结果为全 1；如果比较谓词为假，则结果为全 0。本例中使用的比较谓词包括：等于、不等于、小于、小于或等于、大于、大于或等于、有序和无序。某些比较谓词常量中包含的字母 `O` 表示有序比较（即，两个比较值都不能是 NaN）。字母 `Q` 指示处理器，如果其中一个比较值是 QNaN，则不引发异常。AMD 和 Intel 发布的技术参考手册包含了关于其他比较谓词的更多信息。你可以在附录 B 中找到这些手册的列表。

函数 `PackedCompareF64_Iavx()` 是 `PackedCompareF32_Iavx()` 的双精度浮点对应版本。与前面的示例类似，`PackedCompareF64_Iavx()` 使用双精度 C++ SIMD 内联函数进行加载、比较和存储。这些函数使用 `_pd` 后缀命名。以下是源代码示例 `Ch03_02` 的结果：

```
Results for PackedCompareF32_Iavx
a lo:         2.000000        7.000000   |       -6.000000        3.000000
b lo:         1.000000       12.000000   |       -6.000000        8.000000
EQ            00000000        00000000   |        FFFFFFFF        00000000
NE            FFFFFFFF        FFFFFFFF   |        00000000        FFFFFFFF
LT            00000000        FFFFFFFF   |        00000000        FFFFFFFF
LE            00000000        FFFFFFFF   |        FFFFFFFF        FFFFFFFF
GT            FFFFFFFF        00000000   |        00000000        00000000
GE            FFFFFFFF        00000000   |        FFFFFFFF        00000000
ORDERED       FFFFFFFF        FFFFFFFF   |        FFFFFFFF        FFFFFFFF
UNORDERED     00000000        00000000   |        00000000        00000000
a hi:       -16.000000        3.500000   |        3.141593        1.414214
b hi:       -36.000000        3.500000   |       -6.000000             nan
EQ            00000000        FFFFFFFF   |        00000000        00000000
NE            FFFFFFFF        00000000   |        FFFFFFFF        00000000
LT            00000000        00000000   |        00000000        00000000
LE            00000000        FFFFFFFF   |        00000000        00000000
GT            FFFFFFFF        00000000   |        FFFFFFFF        00000000
GE            FFFFFFFF        FFFFFFFF   |        FFFFFFFF        00000000
ORDERED       FFFFFFFF        FFFFFFFF   |        FFFFFFFF        00000000
UNORDERED     00000000        00000000   |        00000000        FFFFFFFF

Results for PackedCompareF64_Iavx
a lo:                   2.000000000000   |                  3.141592653590
b lo:                   2.718281828459   |                 -0.318309886184
EQ                    0000000000000000   |                0000000000000000
NE                    FFFFFFFFFFFFFFFF   |                FFFFFFFFFFFFFFFF
LT                    FFFFFFFFFFFFFFFF   |                0000000000000000
LE                    FFFFFFFFFFFFFFFF   |                0000000000000000
GT                    0000000000000000   |                FFFFFFFFFFFFFFFF
GE                    0000000000000000   |                FFFFFFFFFFFFFFFF
ORDERED               FFFFFFFFFFFFFFFF   |                FFFFFFFFFFFFFFFF
UNORDERED             0000000000000000   |                0000000000000000
a hi:                  12.000000000000   |                             nan
b hi:                  42.000000000000   |                  1.414213562373
EQ                    0000000000000000   |                0000000000000000
NE                    FFFFFFFFFFFFFFFF   |                0000000000000000
LT                    FFFFFFFFFFFFFFFF   |                0000000000000000
LE                    FFFFFFFFFFFFFFFF   |                0000000000000000
GT                    0000000000000000   |                0000000000000000
GE                    0000000000000000   |                0000000000000000
ORDERED               FFFFFFFFFFFFFFFF   |                0000000000000000
UNORDERED             0000000000000000   |                FFFFFFFFFFFFFFFF
```

## 浮点数转换

在许多 C++ 函数中，一个常见操作是将单精度或双精度浮点值转换为整数，反之亦然。同样常见的是，函数会将单精度浮点值提升为双精度，或将双精度浮点值缩小为单精度。源代码示例 `Ch03_03`（如清单 `3-3` 所示）演示了如何使用 C++ SIMD 内联函数执行这些类型的转换。

```
```cpp
//------------------------------------------------
//               Ch03_03.h
//------------------------------------------------
#pragma once
#include "XmmVal.h"
enum class CvtOp : unsigned int
{
I32_TO_F32, F32_TO_I32, I32_TO_F64, F64_TO_I32, F32_TO_F64, F64_TO_F32,
};
// Ch03_03_fcpp.cpp
extern void PackedConvertFP_Iavx(XmmVal* c, const XmmVal* a, CvtOp cvt_op);
```

```cpp
//------------------------------------------------
//               Ch03_03.cpp
//------------------------------------------------
#include <iostream>
#include <string>
#define _USE_MATH_DEFINES
#include <cmath>
#include "Ch03_03.h"

static void  PackedConvertF32(void);
static void  PackedConvertF64(void);

int main()
{
    std::string sep(80, '-');

    PackedConvertF32();
    std::cout << sep << "\n";

    PackedConvertF64();
    return 0;
}

static void PackedConvertF32(void)
{
    XmmVal a;
    XmmVal c;
    CvtOp cvt_op;

    a.i32[0] = 10;  a.i32[1] = -500;  a.i32[2] = 600;  a.i32[3] = -1024;

    cvt_op = CvtOp::I32_TO_F32;
    PackedConvertFP_Iavx(&c, &a, cvt_op);
    std::cout << "Results for CvtOp::I32_TO_F32\n";
    std::cout << "a: " << a.ToStringi32() << "\n";
    std::cout << "c: " << c.ToStringf32() << "\n";

    a.f32[0] = 0.333333f; a.f32[1] = 0.666667f;
    a.f32[2] = -0.666667f; a.f32[3] = -1.333333f;

    cvt_op = CvtOp::F32_TO_I32;
    PackedConvertFP_Iavx(&c, &a, cvt_op);
    std::cout << "Results for CvtOp::F32_TO_I32\n";
    std::cout << "a: " << a.ToStringf32() << "\n";
    std::cout << "c: " << c.ToStringi32() << "\n";

    a.f32[0] = 0.142857f; a.f32[1] = 0.222222f;
    a.f32[2] = 0.0f; a.f32[3] = 0.0f;

    cvt_op = CvtOp::F32_TO_F64;
    PackedConvertFP_Iavx(&c, &a, cvt_op);
    std::cout << "Results for CvtOp::F32_TO_F64\n";
    std::cout << "a: " << a.ToStringf32() << "\n";
    std::cout << "c: " << c.ToStringf64() << "\n";
}

static void PackedConvertF64(void)
{
    XmmVal a;
    XmmVal c;
    CvtOp cvt_op;

    a.i32[0] = 10; a.i32[1] = -20; a.i32[2] = 0; a.i32[3] = 0;

    cvt_op = CvtOp::I32_TO_F64;
    PackedConvertFP_Iavx(&c, &a, cvt_op);
    std::cout << "Results for CvtOp::I32_TO_F64\n";
    std::cout << "a: " << a.ToStringi32() << "\n";
    std::cout << "c: " << c.ToStringf64() << "\n";

    a.f64[0] = 3.141592653590; a.f64[1] = 2.718281828459;

    cvt_op = CvtOp::F64_TO_I32;
    PackedConvertFP_Iavx(&c, &a, cvt_op);
    std::cout << "Results for CvtOp::F64_TO_I32\n";
    std::cout << "a: " << a.ToStringf64() << "\n";
    std::cout << "c: " << c.ToStringi32() << "\n";

    a.f64[0] = 1.414213562373; a.f64[1] = 0.707106781187;

    cvt_op = CvtOp::F64_TO_F32;
    PackedConvertFP_Iavx(&c, &a, cvt_op);
    std::cout << "Results for CvtOp::F64_TO_F32\n";
    std::cout << "a: " << a.ToStringf64() << "\n";
    std::cout << "c: " << c.ToStringf32() << "\n";
}
```

```cpp
#include <iostream>
#include "Ch03_03.h"

void PackedConvertFP_Iavx(XmmVal* c, const XmmVal* a, CvtOp cvt_op)
{
    __m128 temp_ps;
    __m128i temp_si;
    __m128d temp_pd;

    switch (cvt_op)
    {
    case CvtOp::I32_TO_F32:
        temp_si = _mm_load_si128((__m128i*)a);
        temp_ps = _mm_cvtepi32_ps(temp_si);
        _mm_store_ps((float*)c, temp_ps);
        break;

    case CvtOp::F32_TO_I32:
        temp_ps = _mm_load_ps((float*)a);
        temp_si = _mm_cvtps_epi32(temp_ps);
        _mm_store_si128((__m128i*)c, temp_si);
        break;

    case CvtOp::I32_TO_F64:
        temp_si = _mm_load_si128((__m128i*)a);
        temp_pd = _mm_cvtepi32_pd(temp_si);
        _mm_store_pd((double*)c, temp_pd);
        break;

    case CvtOp::F64_TO_I32:
        temp_pd = _mm_load_pd((double*)a);
        temp_si = _mm_cvtpd_epi32(temp_pd);
        _mm_store_si128((__m128i*)c, temp_si);
        break;

    case CvtOp::F32_TO_F64:
        temp_ps = _mm_load_ps((float*)a);
        temp_pd = _mm_cvtps_pd(temp_ps);
        _mm_store_pd((double*)c, temp_pd);
        break;

    case CvtOp::F64_TO_F32:
        temp_pd = _mm_load_pd((double*)a);
        temp_ps = _mm_cvtpd_ps(temp_pd);
        _mm_store_ps((float*)c, temp_ps);
        break;

    default:
        throw std::runtime_error("Invalid value for cvt_op");
    }
}
```

## 清单 3-3 示例 `Ch03_03`

清单 3-3 以一个名为 `CvtOp` 的枚举类开头，该类定义了本示例中演示的转换操作的符号名称。清单 3-3 接下来是文件 `Ch03_03.cpp`。该文件包含两个静态函数。第一个函数 `PackedConvertF32()` 执行单精度浮点转换的数据初始化。第二个函数 `PackedConvertF64()` 对双精度浮点转换执行相同操作。请注意，这两个函数都初始化了 `XmmVal` 类型的测试对象。

清单 3-3 中的最后一个函数名为 `PackedConvertFP_Iavx()`。该函数使用参数 `cvt_op` 和一个简单的 `switch` 结构来执行转换操作。每个 `case` 语句之后紧跟着一个 C++ SIMD 内联函数调用，该调用将源操作数 `a` 加载到一个临时变量中。接下来是一个 C++ SIMD 内联函数调用，执行实际的打包转换。随后是一个存储调用，用于保存结果。每个 `case` 语句代码块中使用的具体加载、转换和保存函数因 `cvt_op` 而异。请注意，当执行涉及 `sizeof()` 大小不同的元素（即 I32 到 F64、F64 到 I32、F32 到 F64 和 F64 到 F32）的转换时，仅转换 SIMD 源操作数中的两个低位元素。本示例使用 128 位宽的 SIMD 操作数，但也可以使用 256 位宽的 SIMD 操作数执行转换的 C++ SIMD 内联函数，以及用于 64 位整数的转换函数。以下是源代码示例 `Ch03_03` 的结果：

```
Results for CvtOp::I32_TO_F32
a:               10            -500   |             600           -1024
c:        10.000000     -500.000000   |      600.000000    -1024.000000
Results for CvtOp::F32_TO_I32
a:         0.333333        0.666667   |       -0.666667       -1.333333
c:                0               1   |              -1              -1
Results for CvtOp::F32_TO_F64
a:         0.142857        0.222222   |        0.000000        0.000000
c:                   0.142857149243   |                  0.222222223878

Results for CvtOp::I32_TO_F64
a:               10             -20   |               0               0
c:                  10.000000000000   |                -20.000000000000
Results for CvtOp::F64_TO_I32
a:                   3.141592653590   |                  2.718281828459
c:                3               3   |               0               0
Results for CvtOp::F64_TO_F32
a:                   1.414213562373   |                  0.707106781187
c:         1.414214        0.707107   |        0.000000        0.000000
```

## 浮点数数组

在 C++ 中，一维数组的元素存储在一块连续的内存块中，该内存块可以在编译时静态分配，也可以在程序执行期间动态分配。C++ 数组的元素使用从零开始的索引进行访问，这意味着大小为 *N* 的数组的有效索引范围是从 *0* 到 *N - 1*。在本节中，您将学习如何使用浮点数数组执行 SIMD 计算。前两个源代码示例解释了如何计算浮点数数组的样本均值和标准差。接下来的两个源代码示例演示了使用浮点数数组元素进行的平方根和比较操作。

### 均值与标准差

清单 3-4 展示了示例 `Ch03_04` 的源代码。该示例说明了如何计算单精度浮点元素数组的样本均值和标准差。它还演示了若干 SIMD 数据操作指令的执行，包括元素提取和水平加法。

# 清单 3-4

以下是源代码示例 `Ch03_04` 用于计算样本均值和标准差的公式：

$$ \overline{x}=\frac{1}{n}\sum \limits_i{x}_i $$

$$ s=\sqrt{\frac{1}{n-1}\sum \limits_i{\left({x}_i-\overline{x}\right)}²} $$

清单 3-4 以头文件 `Ch03_04.h` 开始。该文件包含了必要的函数声明和一些杂项常量。

## Ch03_04.h

```cpp
//------------------------------------------------
//               Ch03_04.h
//------------------------------------------------
#pragma once
#include 

// Ch03_04_fcpp.cpp
extern bool CalcMeanF32_Cpp(float* mean, const float* x, size_t n);
extern bool CalcStDevF32_Cpp(float* st_dev, const float* x, size_t n, float mean);
extern bool CalcMeanF32_Iavx(float* mean, const float* x, size_t n);
extern bool CalcStDevF32_Iavx(float* st_dev, const float* x, size_t n, float mean);

// Ch03_04_misc.cpp
extern bool CheckArgs(const float* x, size_t n);
extern void InitArray(float* x, size_t n);

// Miscellaneous constants
const size_t c_NumElements = 91;
const unsigned int c_RngSeed = 13;
const float c_ArrayFillMin = 1.0f;
const float c_ArrayFillMax = 100.0f;
const size_t c_Alignment = 32;
```

清单 3-4 中的下一个文件是 `Ch03_04_misc.cpp`。该文件包含两个函数定义：`CheckArgs()` 和 `InitArray()`。计算函数使用 `CheckArgs()` 进行参数验证。

## Ch03_04_misc.cpp

```cpp
//------------------------------------------------
//               Ch03_04_misc.cpp
//------------------------------------------------
#include "Ch03_04.h"
#include "AlignedMem.h"
#include "MT.h"

bool CheckArgs(const float* x, size_t n)
{
return ((n >= 2) && AlignedMem::IsAligned(x, c_Alignment));
}

void InitArray(float* x, size_t n)
{
MT::FillArrayFP(x, n, c_ArrayFillMin, c_ArrayFillMax, c_RngSeed);
}
```

位于 `Ch03_04.cpp` 中的函数 `CalcMeanStDevF32()` 使用 `InitArray()` 用随机值初始化一个测试数组。请注意，测试数组的类型是 `AlignedArray<float>`。如第 2 章所述，模板类 `AlignedArray<T>` 分配一个在特定边界上对齐的数组，用于 x86-AVX 计算函数。

## Ch03_04.cpp

```cpp
//------------------------------------------------
//               Ch03_04.cpp
//------------------------------------------------
#include 
#include 
#include "Ch03_04.h"
#include "AlignedMem.h"

static void CalcMeanStDevF32(void);

int main()
{
CalcMeanStDevF32();
return 0;
}

static void CalcMeanStDevF32(void)
{
size_t n = c_NumElements;
AlignedArray x_aa(n, c_Alignment);
float* x = x_aa.Data();
InitArray(x, n);

float mean1, mean2, st_dev1, st_dev2;

bool rc1 = CalcMeanF32_Cpp(&mean1, x, n);
bool rc2 = CalcStDevF32_Cpp(&st_dev1, x, n, mean1);
bool rc3 = CalcMeanF32_Iavx(&mean2, x, n);
bool rc4 = CalcStDevF32_Iavx(&st_dev2, x, n, mean2);

if (!rc1 || !rc2 || !rc3 || !rc4)
{
std::cout 
#include 
#include "Ch03_04.h"

bool CalcMeanF32_Cpp(float* mean, const float* x, size_t n)
{
if (!CheckArgs(x, n))
return false;

float sum = 0.0f;

for (size_t i = 0; i = num_simd_elements; i += num_simd_elements)
{
__m256 x_vals = _mm256_load_ps(&x[i]);
sums = _mm256_add_ps(x_vals, sums);
}

// Perform reduction, final sum in low-order element of temp4
__m128 temp0 = _mm256_extractf128_ps(sums, 0);
__m128 temp1 = _mm256_extractf128_ps(sums, 1);
__m128 temp2 = _mm_add_ps(temp0, temp1);
__m128 temp3 = _mm_hadd_ps(temp2, temp2);
__m128 temp4 = _mm_hadd_ps(temp3, temp3);

// Process remaining elements
float sum;
_mm_store_ss(&sum, temp4);

for (; i = num_simd_elements; i += num_simd_elements)
{
__m256 x_vals = _mm256_load_ps(&x[i]);
__m256 temp1 = _mm256_sub_ps(x_vals, packed_mean);
__m256 temp2 = _mm256_mul_ps(temp1, temp1);
packed_sum_squares = _mm256_add_ps(packed_sum_squares, temp2);
}

// Peform reduction, final sum_squares in low-order element of temp4
__m128 temp0 = _mm256_extractf128_ps(packed_sum_squares, 0);
__m128 temp1 = _mm256_extractf128_ps(packed_sum_squares, 1);
__m128 temp2 = _mm_add_ps(temp0, temp1);
__m128 temp3 = _mm_hadd_ps(temp2, temp2);
__m128 temp4 = _mm_hadd_ps(temp3, temp3);

// Process remaining elements
float sum_squares;
_mm_store_ss(&sum_squares, temp4);

for (; i < n; i++)
{
float temp1 = x[i] - mean;
sum_squares += temp1 * temp1;
}

*st_dev = sqrt(sum_squares / (n - 1));
return true;
}
```

# C++ SIMD 计算函数示例

在测试数组初始化之后，`CalcMeanStDevF32()` 调用 `CalcMeanF32_Cpp()` 和 `CalcMeanF32_Iavx()` 来计算样本均值。然后，它使用计算函数 `CalcStDevF32_Cpp()` 和 `CalcStDevF32_Iavx()` 计算样本标准差。如第 1 章所述，本书使用后缀 `_Cpp` 表示使用标准 `C++` 代码执行计算的函数。名称中包含 `_Iavx` 的函数则使用 `AVX` `C++` `SIMD` 内联函数来执行计算。本示例中使用了两个不同的均值和标准差计算函数，既是为了教学（非 `SIMD` 函数通常更容易理解），也是为了性能基准测试。本章及后续章节中的其他源代码示例也遵循此模式。

## C++ 实现函数

`Ch03_04_fcpp.cpp` 中的第一个函数是 `CalcMeanF32_Cpp()`。该函数计算单精度浮点值数组的均值。`CalcMeanF32_Cpp()` 中的代码使用一个 `for` 循环来累加数组中的元素。然后，它使用标量浮点除法来计算均值。在清单 3-1 中，紧随 `CalcMeanF32_Cpp()` 之后的是函数 `CalcStDevF32_Cpp()`。该函数也使用一个 `for` 循环和一些直接的 `C++` 代码来计算标准差。

## AVX SIMD 实现函数

函数 `CalcMeanF32_Iavx()` 的执行始于调用 `CheckArgs()`，该函数验证参数 `n` 的大小以及数组指针 `x` 是否正确对齐。然后，它使用 `C++` `SIMD` 内联函数 `_mm256_setzero_ps()` 将 `sums` 初始化为零。该变量保存八个中间和值。`CalcMeanF32_Iavx()` 中的第一个 `for` 循环在每次迭代中更新 `sums`。`CalcMeanF32_Iavx()` 使用 `_mm256_load_ps()` 从数组 `x` 中加载八个元素到 `x_vals`。然后，它使用函数 `_mm256_add_ps()` 更新 `sums` 中的中间值。

在第一个 `for` 循环执行之后，`sums` 中打包的中间值被归约为一个标量值。这是通过使用 `C++` `SIMD` 内联函数 `_mm256_extractf128_ps()`、`_mm_add_ps`、`_mm_hadd_ps()` 和 `_mm_store_ss()` 完成的，如图 3-1 所示。请注意，`_mm_store_ss()` 函数将当前和保存到一个局部变量中，以便在第二个 `for` 循环中使用。在归约操作之后，`CalcMeanF32_Iavx()` 使用第二个 `for` 循环来计算最终的和。只有当数组元素数量 `n` 不是 `num_simd_elements` 的整数倍时，才会执行这第二个 `for` 循环。（在本章及后续章节中，我将把 `SIMD` `for` 循环中剩余的任何元素称为**残余元素**、**残余值**或**残余像素**。）计算均值的 `C++` 语句位于第二个 `for` 循环之后。

![图 3-1](img/519226_1_En_3_Fig1_HTML.png)

图 3-1 在 256 位宽的 `SIMD` 操作数中归约八个单精度浮点值

函数 `CalcStdDevF32_Iavx()` 采用类似的设计模式来计算标准差。在参数验证之后，`CalcStDevF32()` 调用 `C++` `SIMD` 内联函数 `_mm256_broadcast_ss()` 和 `_mm256_setzero_ps()` 分别初始化 `packed_mean` 和 `packed_sum_squares`。第一个 `for` 循环计算 `packed_sum_squares`。该循环使用 `_mm256_sub_ps()` 计算 `x[i:i+7] - packed_mean[i:i+7]`，并使用 `_mm256_mul_ps()` 更新 `packed_sum_squares[i:i+7]`。第一个 `for` 循环完成后，使用图 3-1 中所示的相同 `C++` `SIMD` 内联函数序列将 `packed_sum_squares` 归约为一个标量值。`CalcStDevF32_Iavx()` 中的最后一块代码处理任何剩余元素并计算最终的标准差。

## 计算结果

以下是源代码示例 `Ch03_04` 的结果：

```
Results for CalcMeanF32_Cpp and CalcStDevF32_Cpp
mean1:    49.602146  st_dev1:  27.758242
Results for CalcMeanF32_Iavx and CalcStDevF32_Iavx
mean2:    49.602154  st_dev2:  27.758245
```

您可能已经注意到，这两个计算函数的标准 `C++` 和 `SIMD` `C++` 实现之间存在细微的数值差异。由于浮点运算的非结合性，在使用不同的代码序列实现相同算法时，出现此类数值差异并不罕见。如果您正在开发一个包含同一计算函数的非 `SIMD` 和 `SIMD` 版本的应用程序，则应该牢记出现此类数值差异的可能性。

## 后续示例

下一个源代码示例 `Ch03_05` 与前一个源代码示例类似，不同之处在于它使用双精度浮点 `SIMD` 运算而不是单精度浮点运算。清单 3-5 显示了示例 `Ch03_05` 的源代码。请注意，清单 3-5 仅显示了 `Ch03_05_fcpp.cpp` 中计算函数的代码，因为非计算代码（测试数组初始化、错误检查等）与您在清单 3-4 中看到的代码非常相似。源代码下载包包含了本书中发布的本示例及所有其他源代码示例的完整代码。

# 清单 3-5

## 示例 Ch03_05

```cpp
//------------------------------------------------
//               Ch03_05_fcpp.cpp
//------------------------------------------------
#include 
#include 
#include 
#include "Ch03_05.h"
#include "AlignedMem.h"
bool CalcMeanF64_Cpp(double* mean, const double* x, size_t n)
{
if (!CheckArgs(x, n))
return false;
double sum = 0.0;
for (size_t i = 0; i < n; i++)
sum += x[i];
*mean = sum / n;
return true;
}
bool CalcMeanF64_Iavx(double* mean, const double* x, size_t n)
{
if (!CheckArgs(x, n))
return false;
const size_t num_simd_elements = 4;
__m256d sums = _mm256_setzero_pd();
size_t i;
// Main loop
for (i = 0; i < n - (n % num_simd_elements); i += num_simd_elements)
{
__m256d x_vals = _mm256_load_pd(&x[i]);
sums = _mm256_add_pd(x_vals, sums);
}
// Peform reduction, final sum in low-order element of temp3
__m128d temp0 = _mm256_extractf128_pd(sums, 0);
__m128d temp1 = _mm256_extractf128_pd(sums, 1);
__m128d temp2 = _mm_add_pd(temp0, temp1);
__m128d temp3 = _mm_hadd_pd(temp2, temp2);
// Process remaining elements
double sum;
_mm_store_sd(&sum, temp3);
for (; i < n; i++)
sum += x[i];
*mean = sum / n;
return true;
}
bool CalcStDevF64_Cpp(double* st_dev, const double* x, size_t n)
{
if (!CheckArgs(x, n))
return false;
double mean = 0.0;
if (!CalcMeanF64_Cpp(&mean, x, n))
return false;
double sum_squares = 0.0;
for (size_t i = 0; i < n; i++)
{
double temp = x[i] - mean;
sum_squares += temp * temp;
}
*st_dev = sqrt(sum_squares / (n - 1));
return true;
}
bool CalcStDevF64_Iavx(double* st_dev, const double* x, size_t n)
{
if (!CheckArgs(x, n))
return false;
double mean;
if (!CalcMeanF64_Iavx(&mean, x, n))
return false;
const size_t num_simd_elements = 4;
__m256d packed_mean = _mm256_broadcast_sd(&mean);
__m256d packed_sum_squares = _mm256_setzero_pd();
size_t i;
// Main loop
for (i = 0; i < n - (n % num_simd_elements); i += num_simd_elements)
{
__m256d x_vals = _mm256_load_pd(&x[i]);
__m256d temp1 = _mm256_sub_pd(x_vals, packed_mean);
__m256d temp2 = _mm256_mul_pd(temp1, temp1);
packed_sum_squares = _mm256_add_pd(packed_sum_squares, temp2);
}
// Peform reduction, final sum_squares in low-order element of temp3
__m128d temp0 = _mm256_extractf128_pd(packed_sum_squares, 0);
__m128d temp1 = _mm256_extractf128_pd(packed_sum_squares, 1);
__m128d temp2 = _mm_add_pd(temp0, temp1);
__m128d temp3 = _mm_hadd_pd(temp2, temp2);
// Process remaining elements
double sum_squares;
_mm_store_sd(&sum_squares, temp3);
for (; i < n; i++)
{
double temp1 = x[i] - mean;
sum_squares += temp1 * temp1;
}
*st_dev = sqrt(sum_squares / (n - 1));
return true;
}
```

如果您仔细查看清单 3-5 中的函数 `CalcMeanF64_Iavx()`，您会发现与清单 3-4 中所示的函数 `CalcMeanF32_Iavx()` 相比，只有少数细微差别。函数 `CalcMeanF64_Iavx()` 使用了与示例 Ch03_04 中相同的 C++ SIMD 内联函数的双精度版本。`CalcMeanF64_Iavx()` 中的另一个关键变化是 `num_simd_elements` 被初始化为 4 而不是 8，这意味着第一个 for 循环在每次迭代中处理数组 `x` 中的 4 个元素。`sums` 的归约也类似，只是它只需要一次水平加法操作。

函数 `CalcStDevF64_Iavx()` 也与其单精度浮点对应函数 `CalcStDevF32_Iavx()` 类似。本示例的一个关键要点是，稍加预先考虑，通常就相对容易开发出一种 SIMD 计算算法，该算法可以轻松适应单精度和双精度浮点运算。您将在本章及后续章节中看到其他示例。以下是源代码示例 Ch03_05 的结果：

```
Results for CalcMeanF64_Cpp and CalcStDevF64_Cpp
mean1:   49.60215657  st_dev1: 27.75824464
Results for CalcMeanF64_Iavx and CalcStDevF64_Iavx
mean2:   49.60215657  st_dev2: 27.75824464
```

### 距离计算

清单 3-6 显示了示例 Ch03_06 的源代码。此示例使用单精度浮点运算来计算二维网格上两点之间的欧几里得距离。它还解释了如何使用 AVX 比较操作来有条件地更新数组的元素。

# 示例 Ch03_06

调用示例程序 `Ch03_06` 的命令如下：

```
Ch03_06.exe
```

预期输出如下：

```
CalcDistancesF32_Cpp, CalcDistancesF32_Iavx results match
CompareDistancesF32_Cpp, CompareDistancesF32_Iavx results match
```

编译示例的命令（使用 `ML.exe` 和 `ML64.exe` 汇编器）如下：

```
ML /c /Cx /Co /Zi Ch03_06_fasm.asm
ML64 /c /Cx /Co /Zi Ch03_06_fasm.asm
```

---

## 头文件 `Ch03_06.h`

```cpp
//------------------------------------------------
//               Ch03_06.h
//------------------------------------------------
#pragma once
#include <cstddef>

struct PointArrays
{
    float* X1;
    float* Y1;
    float* X2;
    float* Y2;
    float* Dist1;
    float* Dist2;
    float* DistCmp1;
    float* DistCmp2;
    size_t NumPoints;
};

// Ch03_06_fcpp.cpp
extern bool CalcDistancesF32_Cpp(PointArrays& pa);
extern bool CalcDistancesF32_Iavx(PointArrays& pa);
extern void CompareDistancesF32_Cpp(PointArrays& pa, float cmp_val);
extern void CompareDistancesF32_Iavx(PointArrays& pa, float cmp_val);

// Ch03_06_misc.cpp
extern bool CheckArgs(PointArrays& pa);
extern void FillPointArraysF32(PointArrays& pa, float min_val, float max_val, unsigned int rng_seed);

// 杂项常量
const size_t c_NumPoints = 21;
const unsigned int c_RngSeed = 39;
const float c_ArrayFillMin = 1.0f;
const float c_ArrayFillMax = 75.0f;
const float c_CmpVal = 50.0f;
const size_t c_Alignment = 32;
```

## 源文件 `Ch03_06_misc.cpp`

```cpp
//------------------------------------------------
//               Ch03_06_misc.cpp
//------------------------------------------------
#include <iostream>
#include <random>
#include "Ch03_06.h"
#include "AlignedMem.h"

bool CheckArgs(PointArrays& pa)
{
    if (!AlignedMem::IsAligned(pa.X1, c_Alignment))
        return false;
    if (!AlignedMem::IsAligned(pa.X2, c_Alignment))
        return false;
    if (!AlignedMem::IsAligned(pa.Y1, c_Alignment))
        return false;
    if (!AlignedMem::IsAligned(pa.Y2, c_Alignment))
        return false;
    if (!AlignedMem::IsAligned(pa.Dist1, c_Alignment))
        return false;
    if (!AlignedMem::IsAligned(pa.Dist2, c_Alignment))
        return false;
    if (!AlignedMem::IsAligned(pa.DistCmp1, c_Alignment))
        return false;
    if (!AlignedMem::IsAligned(pa.DistCmp2, c_Alignment))
        return false;
    return true;
}

void FillPointArraysF32(PointArrays& pa, float min_val, float max_val, unsigned int rng_seed)
{
    std::mt19937 rng {rng_seed};
    std::uniform_real_distribution<float> dist {min_val, max_val};
    size_t num_points = pa.NumPoints;

    for (size_t i = 0; i < num_points; i++)
    {
        pa.X1[i] = dist(rng);
        pa.Y1[i] = dist(rng);
        pa.X2[i] = dist(rng);
        pa.Y2[i] = dist(rng);
    }
}
```

## 源文件 `Ch03_06.cpp`

```cpp
//------------------------------------------------
//               Ch03_06.cpp
//------------------------------------------------
#include <iostream>
#include <iomanip>
#include <cstring>
#include "Ch03_06.h"
#include "AlignedMem.h"

static void CalcDistanceF32(void);

int main()
{
    CalcDistanceF32();
    return 0;
}

static void CalcDistanceF32(void)
{
    AlignedArray<float> x1(c_NumPoints, c_Alignment);
    AlignedArray<float> y1(c_NumPoints, c_Alignment);
    AlignedArray<float> x2(c_NumPoints, c_Alignment);
    AlignedArray<float> y2(c_NumPoints, c_Alignment);
    AlignedArray<float> dist1(c_NumPoints, c_Alignment);
    AlignedArray<float> dist2(c_NumPoints, c_Alignment);
    AlignedArray<float> dist_cmp1(c_NumPoints, c_Alignment);
    AlignedArray<float> dist_cmp2(c_NumPoints, c_Alignment);

    PointArrays pa;
    pa.X1 = x1.Data();
    pa.Y1 = y1.Data();
    pa.X2 = x2.Data();
    pa.Y2 = y2.Data();
    pa.Dist1 = dist1.Data();
    pa.Dist2 = dist2.Data();
    pa.DistCmp1 = dist_cmp1.Data();
    pa.DistCmp2 = dist_cmp2.Data();
    pa.NumPoints = c_NumPoints;

    FillPointArraysF32(pa, c_ArrayFillMin, c_ArrayFillMax, c_RngSeed);

    CalcDistancesF32_Cpp(pa);
    CompareDistancesF32_Cpp(pa, c_CmpVal);

    CalcDistancesF32_Iavx(pa);
    CompareDistancesF32_Iavx(pa, c_CmpVal);

    const size_t w = 9;
    const char nl = '\n';

    std::cout << std::fixed << std::setprecision(4);
    for (size_t i = 0; i < c_NumPoints; i++)
    {
        std::cout << "i: " << i;
        std::cout << std::setw(w) << pa.X1[i];
        std::cout << std::setw(w) << pa.Y1[i];
        std::cout << std::setw(w) << pa.X2[i];
        std::cout << std::setw(w) << pa.Y2[i];
        std::cout << nl;

        std::cout << "     Dist1: " << std::setw(w) << pa.Dist1[i];
        std::cout << " Dist2: " << std::setw(w) << pa.Dist2[i];
        std::cout << nl;

        std::cout << "  DistCmp1: " << std::setw(w) << pa.DistCmp1[i];
        std::cout << " DistCmp2: " << std::setw(w) << pa.DistCmp2[i];
        std::cout << nl << nl;
    }
}
```

## 源文件 `Ch03_06_fcpp.cpp`

```cpp
//------------------------------------------------
//               Ch03_06_fcpp.cpp
//------------------------------------------------
#include <cmath>
#include <cstring>
#include "Ch03_06.h"
#include "AlignedMem.h"

bool CalcDistancesF32_Cpp(PointArrays& pa)
{
    if (!CheckArgs(pa))
        return false;

    size_t num_points = pa.NumPoints;
    for (size_t i = 0; i < num_points; i++)
    {
        float x_diff = pa.X1[i] - pa.X2[i];
        float y_diff = pa.Y1[i] - pa.Y2[i];
        pa.Dist1[i] = sqrtf(x_diff * x_diff + y_diff * y_diff);
    }

    memcpy(pa.Dist2, pa.Dist1, num_points * sizeof(float));
    return true;
}

void CompareDistancesF32_Cpp(PointArrays& pa, float cmp_val)
{
    size_t num_points = pa.NumPoints;

    for (size_t i = 0; i < num_points; i++)
    {
        float temp1 = pa.Dist1[i];
        float temp2 = (temp1 >= cmp_val) ? temp1 * -2.0f : temp1;
        pa.DistCmp1[i] = temp2;
    }
}

bool CalcDistancesF32_Iavx(PointArrays& pa)
{
    if (!CheckArgs(pa))
        return false;

    size_t i = 0;
    size_t num_points = pa.NumPoints;
    const size_t num_simd_elements = 8;

    for (; num_points - i >= num_simd_elements; i += num_simd_elements)
    {
        __m256 x1_vals = _mm256_load_ps(&pa.X1[i]);
        __m256 y1_vals = _mm256_load_ps(&pa.Y1[i]);
        __m256 x2_vals = _mm256_load_ps(&pa.X2[i]);
        __m256 y2_vals = _mm256_load_ps(&pa.Y2[i]);

        __m256 temp_x = _mm256_sub_ps(x1_vals, x2_vals);
        __m256 temp_y = _mm256_sub_ps(y1_vals, y2_vals);
        __m256 temp_xx = _mm256_mul_ps(temp_x, temp_x);
        __m256 temp_yy = _mm256_mul_ps(temp_y, temp_y);
        __m256 temp_sum = _mm256_add_ps(temp_xx, temp_yy);
        __m256 temp_dist = _mm256_sqrt_ps(temp_sum);

        _mm256_store_ps(&pa.Dist2[i], temp_dist);
    }

    for (; i < num_points; i++)
    {
        float x_diff = pa.X1[i] - pa.X2[i];
        float y_diff = pa.Y1[i] - pa.Y2[i];
        pa.Dist2[i] = sqrtf(x_diff * x_diff + y_diff * y_diff);
    }

    return true;
}

void CompareDistancesF32_Iavx(PointArrays& pa, float cmp_val)
{
    size_t num_points = pa.NumPoints;
    const size_t num_simd_elements = 8;
    const __m256 cmp_vals = _mm256_set1_ps(cmp_val);
    const __m256 packed_minus2 = _mm256_set1_ps(-2.0f);

    size_t i = 0;
    for (; num_points - i >= num_simd_elements; i += num_simd_elements)
    {
        __m256 dist2_vals = _mm256_load_ps(&pa.Dist2[i]);

        // cmp_mask 中的元素包含 0xFFFFFFFF 或 0x00000000
        __m256 cmp_mask = _mm256_cmp_ps(dist2_vals, cmp_vals, _CMP_GE_OQ);

        // temp1 中的元素包含 -2.0 或 0.0
        __m256 temp1 = _mm256_and_ps(cmp_mask, packed_minus2);

        // temp2 中的元素包含 -2.0 * dist2_vals 或 0.0
        __m256 temp2 = _mm256_mul_ps(temp1, dist2_vals);

        // temp3 中的元素包含 0.0 或 dist2_vals
        __m256 temp3 = _mm256_andnot_ps(cmp_mask, dist2_vals);

        // temp4 中的元素包含 -2.0 * dist2_vals 或 dist2_vals
        __m256 temp4 = _mm256_or_ps(temp2, temp3);

        _mm256_store_ps(&pa.DistCmp2[i], temp4);
    }

    for (; i < num_points; i++)
    {
        float temp1 = pa.Dist2[i];
        float temp2 = (temp1 >= cmp_val) ? temp1 * -2.0f : temp1;
        pa.DistCmp2[i] = temp2;
    }
}
```

## 清单 3-6 代码结构与分析

二维网格上两点之间的距离可使用以下公式计算：

![$$ dist=\sqrt{{\left({x}_1-{x}_2\right)}²+{\left({y}_1-{y}_2\right)}²} $$](img/519226_1_En_3_Chapter_TeX_Equc.png)

清单 3-6 中的第一个文件 `Ch03_06.h` 以定义名为 `PointArrays` 的结构体开始。该结构体包含指向计算函数所用数组的指针，同时还包括必要的函数声明。文件 `Ch03_06_misc.cpp` 包含了函数 `CheckArgs()` 和 `FillPointArraysF32()`。这两个函数分别执行参数验证和测试数组初始化。文件 `Ch03_06.cpp` 包含函数 `CalcDistance()`，该函数初始化 `PointArrays` 对象 `pa`。此函数还调用了 SIMD 计算函数 `CalcDistancesF32_Cpp()`、`CompareDistancesF32_Cpp()`、`CalcDistancesF32_Iavx()` 和 `CompareDistancesF32_Iavx()`。

文件 `Ch03_06.cpp` 以函数 `CalcDistancesF32_Cpp()` 的定义开始。该函数使用标准 C++ 代码和先前定义的公式执行距离计算。接下来是函数 `CompareDistancesF32_Cpp()`。函数 `CompareDistancesF32_Cpp()` 将 `CalcDistancesF32_Cpp()` 中计算的每个距离值 `pa.Dist1[i]` 与 `cmp_val` 进行比较。如果 `pa.Dist1[i] >= cmp_val` 为真，则将 `pa.Dist1[i]` 乘以 `-2.0`（`-2.0` 仅是为演示三元运算符而使用的任意值）。请注意，`CompareDistancesF32_Cpp()` 使用 C++ 三元运算符来执行比较和乘法运算。

函数 `CalcDistancesF32_Iavx()` 是 `CalcDistancesF32_Cpp()` 的 SIMD 对应版本。在参数验证之后，`CalcDistancesF32_Iavx()` 将 for 循环索引变量 `i` 初始化为零，并将 `num_simd_elements` 初始化为八。`CalcDistancesF32_Iavx()` 中的第一个 for 循环使用 C++ SIMD 内联函数执行距离计算。它从一系列 `_mm256_load_ps()` 调用开始，这些调用加载数组元素 `x1[i:i+7]`、`y1[i:i+7]`、`x2[i:i+7]` 和 `y2[i:i+7]`。随后的代码块使用 C++ SIMD 内联函数 `_mm256_sub_ps()`、`_mm256_mul_ps()`、`_mm256_add_ps()` 和 `_mm256_sqrt_ps()` 执行距离计算。第一个 for 循环中的最后一条语句是对 `_mm256_store_ps()` 的调用，它将计算出的距离值保存到 `pa.Dist2[i:i+7]`。当 `num_points` 不是 `num_simd_elements` 的整数倍时，`CalcDistancesF32_Iavx()` 中的第二个 for 循环使用标量算术来计算距离。

`Ch03_06_fcpp.cpp` 中的最后一个函数使用 C++ SIMD 内联函数实现了与 `CompareDistancesF32_Cpp()` 相同的比较和乘法操作。它从两个 `_mm256_broadcast_ss()` 调用开始，这些调用初始化 `cmp_vals` 和 `packed_minus2`。第一个 for 循环以 `_mm256_load_ps()` 调用开始执行，该调用加载元素 `pa.Dist2[i:i+7]`。

`CompareDistancesF32_Iavx()` 中的下一组可执行语句实现了一个 SIMD 三元运算符，如图 3-2 所示。在该图中，函数 `_m256_cmp_ps()` 使用操作数 `dist2_vals` 和 `cmp_vals` 以及比较谓词 `_CMP_GE_OQ` 执行打包比较操作。回顾本章前面的讨论，对于 SIMD 操作数中的每一对对应元素，如果比较谓词为真，则打包比较的结果为全一（`0xFFFFFFFF`）；否则，结果为全零（`0x00000000`）。根据比较操作的结果，`_mm256_and_ps()` 将 `temp1` 中的每个元素设置为 `-2.0` 或 `0.0`。随后的 `_mm256_mul_ps()` 调用将 `temp1` 中的值与原始距离值相乘，从而为 `temp2` 中的每个单精度浮点元素生成 `-2.0 * distance` 或 `0.0`。

![](img/519226_1_En_3_Fig2_HTML.png)

图 3-2 `CompareDistancesF32_Iavx()` 执行的 SIMD 三元计算

C++ SIMD 内联函数调用 `_mm256_andnot_ps()` 将 `temp3` 中的每个元素设置为 `0.0` 或原始距离值。该函数使用 SIMD 操作数 `~cmp_mask` 和 `dist2_vals` 执行按位逻辑与运算。最终的 SIMD 三元操作调用 `_mm256_or_ps()` 使得 `temp4` 的每个元素要么是其原始距离值，要么是该值乘以 `-2.0`。第一个 for 循环的下一个 C++ SIMD 内联函数调用 `_mm256_store_ps()` 将 `temp4` 保存到 `pa.CmpDist2[i:i+7]`。`CompareDistancesF32_Iavx()` 中的第二个 for 循环使用标量算术处理任何剩余元素。以下是源代码示例 Ch03_06 的结果：

---

# 示例 Ch03_07

## 数据表格

以下是示例运行后的输出数据表格：

```
X1      Y1      X2       Y2 |    Dist1     Dist2 | DistCmp1  DistCmp2

41.470  60.045   1.419   60.938 |   40.060    40.060 |   40.060    40.060
61.710  10.032  28.150   62.320 |   62.132    62.132 | -124.264  -124.264
45.548  39.888  45.621   31.345 |    8.544     8.544 |    8.544     8.544
35.329  35.887  17.867   52.203 |   23.898    23.898 |   23.898    23.898
47.821  69.499  19.309   69.724 |   28.513    28.513 |   28.513    28.513
61.347  70.889  40.176   18.259 |   56.728    56.728 | -113.457  -113.457
69.049  31.697  35.764   74.309 |   54.071    54.071 | -108.141  -108.141
62.110  71.023  25.831   19.325 |   63.158    63.158 | -126.315  -126.315
47.475  19.668  26.502   28.675 |   22.826    22.826 |   22.826    22.826
44.834  64.670  27.339   51.671 |   21.796    21.796 |   21.796    21.796
4.585  64.255  22.440   68.924 |   18.455    18.455 |   18.455    18.455
54.296  22.902   8.905   19.004 |   45.558    45.558 |   45.558    45.558
36.920  63.476  64.079   12.002 |   58.200    58.200 | -116.400  -116.400
45.584  12.629  37.245   66.029 |   54.048    54.048 | -108.096  -108.096
39.932  14.882  25.214   24.382 |   17.518    17.518 |   17.518    17.518
50.613  41.607  53.261   18.449 |   23.309    23.309 |   23.309    23.309
12.576  70.005  33.699   39.280 |   37.286    37.286 |   37.286    37.286
41.179  49.289  15.620   56.153 |   26.464    26.464 |   26.464    26.464
50.680  61.602  51.222   26.242 |   35.364    35.364 |   35.364    35.364
2.003  63.741  21.990   17.102 |   50.740    50.740 | -101.481  -101.481
33.195  36.332  49.349   62.033 |   30.357    30.357 |   30.357    30.357
```

## 源代码说明

源代码示例 `Ch03_07` 与示例 `Ch03_06` 类似，但使用双精度浮点运算代替单精度浮点运算。清单 3-7 展示了文件 `Ch03_07_fcpp.cpp` 的源代码，其中包含计算函数 `CalcDistancesF64_Cpp()`、`CompareDistancesF64_Cpp()`、`CalcDistancesF64_Iavx()` 和 `CompareDistancesF64_Iavx()` 的代码。

### 清单 3-7: 示例 `Ch03_07`

```cpp
//------------------------------------------------
//               Ch03_07_fcpp.cpp
//------------------------------------------------
#include <cmath>
#include <cstdint>
#include <immintrin.h>
#include "Ch03_07.h"

bool CalcDistancesF64_Cpp(PointArrays& pa)
{
    if (!CheckArgs(pa))
        return false;

    size_t num_points = pa.NumPoints;

    for (size_t i = 0; i < num_points; i++)
    {
        double x1 = pa.X1[i];
        double y1 = pa.Y1[i];
        double x2 = pa.X2[i];
        double y2 = pa.Y2[i];
        double dx = x1 - x2;
        double dy = y1 - y2;
        double dist = sqrt(dx * dx + dy * dy);
        pa.Dist1[i] = dist;
    }

    return true;
}

bool CompareDistancesF64_Cpp(PointArrays& pa, double cmp_val)
{
    if (!CheckArgs(pa))
        return false;

    size_t num_points = pa.NumPoints;

    for (size_t i = 0; i < num_points; i++)
    {
        double temp1 = pa.Dist2[i];
        double temp2 = (temp1 >= cmp_val) ? temp1 * -2.0 : temp1;
        pa.DistCmp1[i] = temp2;
    }

    return true;
}

bool CalcDistancesF64_Iavx(PointArrays& pa)
{
    if (!CheckArgs(pa))
        return false;

    size_t i = 0;
    size_t num_points = pa.NumPoints;
    const size_t num_simd_elements = 4;

    for (; num_points - i >= num_simd_elements; i += num_simd_elements)
    {
        __m256d x1_vals = _mm256_load_pd(&pa.X1[i]);
        __m256d y1_vals = _mm256_load_pd(&pa.Y1[i]);
        __m256d x2_vals = _mm256_load_pd(&pa.X2[i]);
        __m256d y2_vals = _mm256_load_pd(&pa.Y2[i]);

        __m256d temp_x = _mm256_sub_pd(x1_vals, x2_vals);
        __m256d temp_y = _mm256_sub_pd(y1_vals, y2_vals);

        __m256d temp_xx = _mm256_mul_pd(temp_x, temp_x);
        __m256d temp_yy = _mm256_mul_pd(temp_y, temp_y);

        __m256d temp_sum = _mm256_add_pd(temp_xx, temp_yy);
        __m256d temp_dist = _mm256_sqrt_pd(temp_sum);

        _mm256_store_pd(&pa.Dist2[i], temp_dist);
    }

    for (; i < num_points; i++)
    {
        double x1 = pa.X1[i];
        double y1 = pa.Y1[i];
        double x2 = pa.X2[i];
        double y2 = pa.Y2[i];
        double dx = x1 - x2;
        double dy = y1 - y2;
        double dist = sqrt(dx * dx + dy * dy);
        pa.Dist2[i] = dist;
    }

    return true;
}

bool CompareDistancesF64_Iavx(PointArrays& pa, double cmp_val)
{
    if (!CheckArgs(pa))
        return false;

    size_t i = 0;
    size_t num_points = pa.NumPoints;
    const size_t num_simd_elements = 4;

    __m256d cmp_vals = _mm256_set1_pd(cmp_val);
    __m256d packed_minus2 = _mm256_set1_pd(-2.0);

    for (; num_points - i >= num_simd_elements; i += num_simd_elements)
    {
        __m256d dist2_vals = _mm256_load_pd(&pa.Dist2[i]);

        // Elements in cmp_mask contain 0xFFFFFFFFFFFFFFFF or 0x0000000000000000
        __m256d cmp_mask = _mm256_cmp_pd(dist2_vals, cmp_vals, _CMP_GE_OQ);

        // Elements in temp1 contain -2.0 or 0.0
        __m256d temp1 = _mm256_and_pd(cmp_mask, packed_minus2);

        // Elements in temp2 contain -2.0 * dist2_vals or 0.0
        __m256d temp2 = _mm256_mul_pd(temp1, dist2_vals);

        // Elements in temp3 contain 0.0 or dist2_vals
        __m256d temp3 = _mm256_andnot_pd(cmp_mask, dist2_vals);

        // Elements in temp4 contain -2.0 * dist2_vals or dist2_vals
        __m256d temp4 = _mm256_or_pd(temp2, temp3);

        _mm256_store_pd(&pa.DistCmp2[i], temp4);
    }

    for (; i < num_points; i++)
    {
        double temp1 = pa.Dist2[i];
        double temp2 = (temp1 >= cmp_val) ? temp1 * -2.0 : temp1;
        pa.DistCmp2[i] = temp2;
    }

    return true;
}
```
---

清单 3-7 中所示计算函数的双精度浮点版本是清单 3-6 中单精度版本的直接移植。双精度函数使用 C++ SIMD 数据类型 `__m256d` 代替 `__m256`。它们还使用了 C++ SIMD 内联函数的 `_pd` 版本。另请注意，在 `CalcDistancesF64_Iavx()` 和 `CompareDistancesF64_Iavx()` 中，`num_simd_elements` 被初始化为 4 而不是 8。源代码示例 Ch03_07 的结果与 Ch03_06 相同。

## 浮点矩阵

C++ 也使用连续的内存块来存储二维数组或矩阵的元素。内存中 C++ 矩阵的元素采用行主序组织。行主序首先按行，然后按列排列矩阵的元素。例如，矩阵 `int x[3][2]` 的元素在内存中存储如下：`x[0][0]`、`x[0][1]`、`x[1][0]`、`x[1][1]`、`x[2][0]` 和 `x[2][1]`。为了访问矩阵元素 `x[i][j]`，函数（或编译器）必须知道矩阵的起始地址（即元素 `x[0][0]` 的地址）、行和列索引、矩阵的列数以及每个元素的字节大小。利用这些信息，函数可以使用简单的乘法和加法来访问特定的矩阵元素。

### 列均值

清单 3-8 显示了示例 Ch03_08 的源代码。此示例说明了如何使用 C++ SIMD 内联函数计算单精度浮点元素矩阵中每一列的算术平均值。

```cpp
//------------------------------------------------
//               Ch03_08.h
//------------------------------------------------
#pragma once
#include <vector>
#include "MatrixF32.h"

// Ch03_08_fcpp.cpp
extern std::vector<float> CalcColumnMeansF32_Cpp(const MatrixF32& x);
extern std::vector<float> CalcColumnMeansF32_Iavx(const MatrixF32& x);

// Miscellaneous constants
const unsigned int c_RngSeed = 41;
const float c_MatrixFillMin = 1.0f;
const float c_MatrixFillMax = 80.0f;

//------------------------------------------------
//               Ch03_08.cpp
//------------------------------------------------
#include <iostream>
#include <vector>
#include "Ch03_08.h"
#include "MT.h"

static void CalcColumnMeansF32(void);

int main()
{
    CalcColumnMeansF32();
    return 0;
}

static void CalcColumnMeansF32(void)
{
    const char nl = '\n';
    const size_t nrows = 21;
    const size_t ncols = 15;

    MatrixF32 x(nrows, ncols);
    float* x_data = x.Data();
    MT::FillMatrixFP(x_data, nrows, ncols, c_MatrixFillMin, c_MatrixFillMax, c_RngSeed);

    std::vector<float> col_means1 = CalcColumnMeansF32_Cpp(x);
    std::vector<float> col_means2 = CalcColumnMeansF32_Iavx(x);

    size_t w = 5;
    std::cout << std::fixed;
    std::cout << "Ch03_08 (CalcColumnMeansF32)\n";

    for (size_t j = 0; j < ncols; j++)
    {
        std::cout << std::setw(w) << std::setprecision(2) << col_means1[j];
        std::cout << "  ";
        std::cout << std::setw(w) << std::setprecision(2) << col_means2[j];
        std::cout << nl;
    }

    std::cout << nl;
}

//------------------------------------------------
// Ch03_08_fcpp.cpp
//------------------------------------------------
#include <vector>
#include <iomanip>
#include "Ch03_08.h"

std::vector<float> CalcColumnMeansF32_Cpp(const MatrixF32& x)
{
    size_t nrows = x.GetNumRows();
    size_t ncols = x.GetNumCols();
    const float* x_data = x.Data();

    std::vector<float> col_means(ncols, 0.0f);

    for (size_t i = 0; i < nrows; i++)
    {
        for (size_t j = 0; j < ncols; j++)
            col_means[j] += x_data[i * ncols + j];
    }

    for (size_t j = 0; j < ncols; j++)
        col_means[j] /= (float)nrows;

    return col_means;
}

//------------------------------------------------
// Ch03_08_iavx.cpp
//------------------------------------------------
#include <immintrin.h>
#include <vector>
#include "Ch03_08.h"

std::vector<float> CalcColumnMeansF32_Iavx(const MatrixF32& x)
{
    size_t nrows = x.GetNumRows();
    size_t ncols = x.GetNumCols();
    const float* x_data = x.Data();

    std::vector<float> col_means(ncols, 0.0f);
    float* cm = col_means.data();

    const size_t num_simd_elements = 8;
    const size_t num_simd_elements2 = 4;

    for (size_t i = 0; i < nrows; i++)
    {
        size_t j = 0;
        while (j < ncols)
        {
            if (j + num_simd_elements <= ncols)
            {
                __m256 x_vals = _mm256_loadu_ps(&x_data[i * ncols + j]);
                __m256 cm_vals = _mm256_loadu_ps(&cm[j]);
                cm_vals = _mm256_add_ps(cm_vals, x_vals);
                _mm256_storeu_ps(&cm[j], cm_vals);
                j += num_simd_elements;
            }
            else if (j + num_simd_elements2 <= ncols)
            {
                __m128 x_vals = _mm_loadu_ps(&x_data[i * ncols + j]);
                __m128 cm_vals = _mm_loadu_ps(&cm[j]);
                cm_vals = _mm_add_ps(cm_vals, x_vals);
                _mm_storeu_ps(&cm[j], cm_vals);
                j += num_simd_elements2;
            }
            else
            {
                for (; j < ncols; j++)
                    cm[j] += x_data[i * ncols + j];
            }
        }
    }

    for (size_t j = 0; j < ncols; j++)
        col_means[j] /= (float)nrows;

    return col_means;
}
```

清单 3-8 以头文件 `Ch03_08.h` 开始。请注意，计算函数 `CalcColumnMeansF32_Cpp()` 和 `CalcColumnMeansF32_Iavx()` 的声明语句需要一个 `MatrixF32` 类型的参数。`MatrixF32` 类是单精度浮点值矩阵的一个简单包装类。`MatrixF32` 分配的内部缓冲区在 64 字节边界上对齐，这意味着它与 AVX、AVX2 和 AVX-512 C++ SIMD 内联函数的使用正确对齐。`MatrixF32` 类在此示例以及后续章节中的其他几个源代码示例中用于矩阵缓冲区管理和基准测试目的。`MatrixF32` 的源代码未在清单 3-8 中显示，但包含在源代码下载包中。

`Ch03_08.cpp` 中的函数 `CalcColumnMeansF32()` 首先使用随机值初始化矩阵 `x`。然后它调用 `CalcColumnMeansF32_Cpp()` 和 `CalcColumnMeansF32_Iavx()` 来计算列均值。请注意，这两个函数都返回一个包含计算出的列均值的 `std::vector<float>` 对象。`CalcColumnMeansF32()` 中的其余代码将结果流式传输到 `std::cout`，并确认两个计算出的列均值向量之间不存在值差异。

函数 `CalcColumnMeansF32_Cpp()` 使用简洁的 C++ 代码来计算矩阵 `x` 的列均值。请注意，在变量初始化代码块中，`CalcColumnMeansF32_Cpp()` 使用了类 `MatrixF32` 的几个成员函数来获取行数和列数。它还获取了一个名为 `x_data` 的指针，该指针指向矩阵 `x` 的第一个元素（即 `x[0][0]`）。变量初始化之后，一对嵌套的 for 循环对每个矩阵列中的元素进行求和。用于计算矩阵元素 `x[i][j]` 偏移量的算术运算是普通的 C++ 代码；然而，充分理解这一点非常重要，因为这种类型的计算将在后续章节中广泛使用。`CalcColumnMeansF32_Cpp()` 中的第二个 for 循环计算最终的均值。

函数 `CalcColumnMeansF32_Iavx()` 使用 C++ SIMD 内联函数来计算列均值。该函数也使用一对嵌套的 for 循环来计算列和，但其方式与 `CalcColumnMeansF32_Cpp()` 略有不同。在遍历矩阵行的元素时，`CalcColumnMeansF32_Iavx()` 必须确定在行结束前还有多少列可用。如果还有八列或更多列可用，内层 for 循环可以使用 `__m256` 操作数和内联函数，将矩阵元素 `x[i][j:j+7]` 加到 `cm` 中的八个中间和值上。如果剩余四列或更多列，则使用 `__m128` 操作数和内联函数，利用矩阵元素 `x[i][j:j+3]` 更新 `cm` 中的中间和。如果剩余列少于四列，则使用普通的标量算术。先使用 `__m256` 元素组处理矩阵（或数组），接着使用 `__m128` 组，最后使用标量元素，这样可以最大化使用 SIMD 算术执行的操作数量，这通常能带来更快的性能。

此前的所有源代码示例都使用了 C++ SIMD 内联函数 `_mm256_load_ps()`、`_mm256_store_ps()`、`_mm_load_ps()` 和 `_mm_store_ps()` 来执行 SIMD 数据加载和存储操作。这些函数要求指定的内存操作数正确对齐。在访问标准 C++ 矩阵（或数组）中的元素时，无法保证内存中任何连续元素组都能在特定边界上对齐。这就是为什么 `CalcColumnMeansF32_Iavx()` 中的内层 for 循环使用 C++ SIMD 内联函数 `_mm256_loadu_ps()`、`_mm256_storeu_ps()`、`_mm_loadu_ps()` 和 `_mm_storeu_ps()` 进行数据加载和存储操作的原因。这些函数不要求其操作数在内存中正确对齐。使用这些未对齐的加载和存储函数的缺点是性能可能较慢，因为处理器可能需要进行多次内存读取或写入操作。

求和操作完成后，`CalcColumnMeansF32_Iavx()` 使用一个简单的 for 循环，通过标量算术计算最终的列均值。也可以使用 C++ SIMD 内联函数来计算列均值，但由于这是一次性操作，因此采用了简单的标量算术。以下是源代码示例 Ch03_08 的结果：

```
----- 测试矩阵 -----
54.8  26.4 13.3  48.4  74.0  63.2  61.3  56.5 66.9  64.4  15.1  37.4  56.1 70.0  41.5
19.9   3.9 11.5  32.3  58.2  41.0  55.0  45.9 34.4  20.4  56.1   9.7  56.3 75.9  50.2
26.7   7.1 44.2  37.9  61.3  16.3  38.2  62.0 47.7  61.7  72.9  70.0   8.9 55.7  44.4
30.3   5.3 64.4   7.8  33.8  51.6  20.4  30.3 61.3  14.1  50.0  37.8  14.4 43.0  63.0
20.8  51.8  7.2  12.1  38.8  38.4  27.7  46.5 66.0  61.9  11.2  11.4  41.1 59.7  77.5
54.6  62.5 59.7  61.8  18.3  34.0  60.6  68.8 78.4  33.1  74.9  50.0   7.8 29.4  35.2
11.9  41.3  7.7  19.9  31.5  37.8  35.8  19.4 32.6  56.4  27.3   5.3  27.5 10.5  53.1
32.5  23.3 14.7  19.1  69.2   8.2  65.0  42.6 27.8  30.8  36.1  29.9  37.5 78.0  10.8
75.7  43.1 16.5  77.1  17.6  72.3  35.1  17.6 27.9  46.7  72.3  68.0  72.3 44.4  38.3
68.8  46.8 32.0  36.8  43.7  66.8  45.7  77.1 15.9  33.5  59.2  76.0  15.4 32.4  56.1
64.0  56.1 39.8  74.0  31.6  43.6   4.1  29.1 42.8  27.7  41.7   6.2  43.5 29.0  61.5
31.0  33.6 62.9  58.9  30.4  66.2  63.6  27.1 64.7  11.6   3.5  77.1  75.3 25.5  53.2
22.9  48.4 35.7   6.8   7.3  33.5  40.8  20.5 61.5   3.4  76.4   9.3  69.9 62.4  78.8
71.5  13.6 55.1  15.7  79.7  63.9  40.0  66.5 39.0  75.3  63.1  51.8  10.1 25.5   4.1
68.3  34.4 44.7  69.5  39.4  13.9   6.0  78.6 52.4  20.3  62.1  22.4  44.9 48.1  14.2
75.6  77.4 24.9  16.7  12.5  61.4  59.2  65.7 34.4  21.9  77.8  45.6  13.3 57.7  56.8
66.1  48.6 57.7  77.4  11.9  53.2  50.6  24.4 58.1  58.9  29.7  19.1  57.0  9.5  42.4
61.7  68.2 21.5  52.3  43.1  25.3  37.3  77.9 67.1  11.6  30.9  21.8  74.5 34.9  76.0
55.0  42.5  8.8   3.6  72.3  48.6  26.8  62.8 24.7  42.6  22.9  19.7   7.0 45.5  11.6
23.1  37.2 21.6  77.1  16.4  59.3  60.4  46.7 43.5  61.2  10.6  68.9  23.7 41.6  24.2
22.3  20.9 36.8  17.4  30.8  24.8   4.3  21.2 55.6  20.2  40.1  51.5  78.4 13.1  26.0
----- 列均值 -----
45.6  37.7 32.4  39.2  39.1  44.0  39.9 47.0  47.8  37.0  44.5  37.6 39.8  42.5  43.8
45.6  37.7 32.4  39.2  39.1  44.0  39.9 47.0  47.8  37.0  44.5  37.6 39.8  42.5  43.8
```

清单 3-9 展示了源代码示例 `Ch03_09` 的计算函数。这些函数计算包含双精度浮点值的矩阵的列均值。

# C++ 代码示例 Ch03_09 与本章摘要

## 代码示例

```cpp
//------------------------------------------------
//               Ch03_09_fcpp.cpp
//------------------------------------------------
#include 
#include "Ch03_09.h"
std::vector CalcColumnMeansF64_Cpp(const MatrixF64& x)
{
size_t nrows = x.GetNumRows();
size_t ncols = x.GetNumCols();
const double* x_data = x.Data();
std::vector col_means(ncols, 0.0);
for (size_t i = 0; i < nrows; i++)
{
for (size_t j = 0; j < ncols; j++)
col_means[j] += x_data[i * ncols + j];
}
for (size_t j = 0; j < ncols; j++)
col_means[j] /= (float)nrows;
return col_means;
}
std::vector CalcColumnMeansF64_Iavx(const MatrixF64& x)
{
size_t nrows = x.GetNumRows();
size_t ncols = x.GetNumCols();
const double* x_data = x.Data();
std::vector col_means(ncols, 0.0);
double* cm = col_means.data();
const size_t num_simd_elements = 4;
const size_t num_simd_elements2 = 2;
for (size_t i = 0; i < nrows; i++)
{
size_t j = 0;
while (j < ncols)
{
if (j + num_simd_elements <= ncols)
{
__m256d x_vals = _mm256_loadu_pd(&x_data[i * ncols + j]);
__m256d cm_vals = _mm256_loadu_pd(&cm[j]);
cm_vals = _mm256_add_pd(cm_vals, x_vals);
_mm256_storeu_pd(&cm[j], cm_vals);
j += num_simd_elements;
}
else if (j + num_simd_elements2 <= ncols)
{
__m128d x_vals = _mm_loadu_pd(&x_data[i * ncols + j]);
__m128d cm_vals = _mm_loadu_pd(&cm[j]);
cm_vals = _mm_add_pd(cm_vals, x_vals);
_mm_storeu_pd(&cm[j], cm_vals);
j += num_simd_elements2;
}
else
{
cm[j] += x_data[i * ncols + j];
j += 1;
}
}
}
for (size_t j = 0; j < ncols; j++)
col_means[j] /= (float)nrows;
return col_means;
}
```

清单 3-9 示例 `Ch03_09`

## 代码说明

与前两个双精度示例类似，只需进行少量更改即可将示例 `Ch03_08` 的单精度代码转换为此示例中使用的双精度代码。其中一个更改是，源代码示例 `Ch03_09` 使用了 C++ 类 `MatrixF64`，它是类 `MatrixF32` 的双精度对应版本。另一个值得注意的更改是，函数 `CalcColumnMeansF64_Iavx()` 内层循环每次迭代处理的行元素数量减半。源代码示例 `Ch03_09` 的结果与 `Ch03_08` 相同。

## 摘要

表 3-1 总结了本章介绍的 C++ SIMD 内联函数以及其他常用的类型变体。在进入下一章之前，你应该理解表 3-1 中每个函数所执行的 SIMD 算术计算或数据操作。

### 表 3-1 第 3 章的 C++ SIMD 内联函数总结

| C++ SIMD 函数名 | 描述 |
| --- | --- |
| `_mm256_add_pd`, `_mm256_add_ps` | 打包浮点数加法 |
| `_mm256_and_pd`, `_mm256_and_ps` | 打包浮点数按位逻辑与 |
| `_mm256_andnot_pd`, `_mm256_andnot_ps` | 打包浮点数按位逻辑与非 |
| `_mm256_broadcast_sd`, `_mm256_broadcast_ss` | 将浮点常量广播到所有元素 |
| `_mm256_cmp_pd`, `_mm256_cmp_ps` | 打包浮点数比较 |
| `_mm256_div_pd`, `_mm256_div_ps` | 打包浮点数除法 |
| `_mm256_extractf128_pd`, `_mm256_extractf128_ps` | 128 位打包浮点数提取 |
| `_mm256_load_pd`, `_mm256_load_ps` | 打包浮点数加载（对齐） |
| `_mm256_loadu_pd`, `_mm256_loadu_ps` | 打包浮点数加载（未对齐） |
| `_mm256_max_pd`, `_mm256_max_ps` | 打包浮点数最大值 |
| `_mm256_min_pd`, `_mm256_min_ps` | 打包浮点数最小值 |
| `_mm256_mul_pd`, `_mm256_mul_ps` | 打包浮点数乘法 |
| `_mm256_or_pd`, `_mm256_or_ps` | 打包浮点数按位逻辑或 |
| `_mm256_setzero_pd`, `_mm256_setzero_ps` | 将 256 位宽的 SIMD 操作数设置为全零 |
| `_mm256_sqrt_pd`, `_mm256_sqrt_ps` | 打包浮点数平方根 |
| `_mm256_store_pd`, `_mm256_store_ps` | 打包浮点数存储（对齐） |
| `_mm256_storeu_pd`, `_mm256_storeu_ps` | 打包浮点数存储（未对齐） |
| `_mm256_sub_pd`, `_mm256_sub_ps` | 打包浮点数减法 |
| `_mm_add_pd`, `_mm_add_ps` | 打包浮点数加法 |
| `_mm_cvtepi32_pd`, `_mm_cvtepi32_ps` | 打包 32 位整数到浮点数转换 |
| `_mm_cvtpd_epi32` | 打包浮点数到整数转换 |
| `_mm_cvtpd_ps` | 打包双精度到单精度转换 |
| `_mm_cvtps_epi32` | 打包单精度浮点数到 32 位整数 |
| `_mm_cvtps_pd` | 打包单精度到双精度转换 |
| `_mm_div_pd`, `_mm_div_ps` | 打包浮点数除法 |
| `_mm_hadd_pd`, `_mm_hadd_ps` | 打包浮点数水平加法 |
| `_mm_hsub_pd`, `_mm_hsub_ps` | 打包浮点数水平减法 |
| `_mm_load_pd`, `_mm_load_ps` | 打包浮点数加载（对齐） |
| `_mm_loadu_pd`, `_mm_loadu_ps` | 打包浮点数加载（未对齐） |
| `_mm_mul_pd`, `_mm_mul_ps` | 打包浮点数乘法 |
| `_mm_sqrt_pd`, `_mm_sqrt_ps` | 打包浮点数平方根 |
| `_mm_store_pd`, `_mm_store_ps` | 打包浮点数存储（对齐） |
| `_mm_store_sd`, `_mm_store_ss` | 标量浮点数存储 |
| `_mm_storeu_pd`, `_mm_storeu_ps` | 打包浮点数存储（未对齐） |
| `_mm_sub_pd`, `_mm_sub_ps` | 打包浮点数减法 |