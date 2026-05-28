# 9. 线性代数算法

线性代数（LA）技术广泛应用于金融工程领域，特别是在期权及其他金融衍生品的分析中。例如，这些技术可用于计算大型投资组合的价值，或快速为衍生工具定价。本章概述了 LA 算法及其在 C++ 中的实现。

线性代数算法包括对以向量或矩阵形式排列的值集进行的简单运算。向量和矩阵的使用背后有丰富的数学理论。虽然在此解释这些数学理论超出了范围，但理解如何在 C++ 中实现此类算法仍然至关重要。

认识到传统线性代数方法如何转化为像 C++ 这样的多范式语言非常重要。作为一种高性能语言，C++ 已被软件工程师用于高效地编码数值算法，例如线性代数中使用的算法。基于这一目标，本章提供了一些示例，说明如何使用一些最常见的线性代数算法。在本章中，你还将学习如何将以下类型的 LA 算法集成到你的代码中：

*   **向量运算：** 向量运算是探索线性代数算法最常见的方式之一。

*   **实现矩阵：** 矩阵是按二维数组排列的一组数字。尽管矩阵非常常见，但 C++ 标准库中并没有对矩阵的标准支持。在本章中，你将看到如何轻松创建一个支持许多常见矩阵运算的 `Matrix` 类。

*   **使用线性代数库：** 有一组名为 BLAS（基本线性代数子程序）的 LA 函数，它们已成为数值计算领域的事实标准。在本章中，你将了解如何使用 BLAS 及类似的实现，它们提供了当今大多数 LA 软件（无论是免费还是商业软件）使用的基本模块。

## 向量运算

正如你将在以下示例中看到的，线性代数关注向量空间的数学性质。许多运算要么生成向量，要么将向量作为其参数。因此，正确使用 LA 算法的第一步是拥有一个良好的向量实现。

请注意，从好的方面来看，C++ 标准库已经包含了一个名为 `std::vector` 的优化容器，你在前几章中已大量使用过它。另一方面，`std::vector` 并未实现线性代数算法中传统上使用的一些最重要的运算。因此，实现此类算法的第一步就是提供这些缺失的运算。

使用向量时需要两种数学运算：

*   **数与向量之间的运算：** 一些数学运算涉及单个数字（也称为*标量*）和一个向量作为参数。例如，你可能需要将向量乘以标量，或者将同一个数加到向量的每个元素上。此类运算在 `std::vector` 中不可用，但它们非常常见，任何线性代数软件包都应支持它们。

*   **两个或多个向量之间的运算：** 另一类数学运算接受两个或多个向量，并根据它们的值计算结果。一个常见的例子是向量点积，其中两个向量中的所有元素成对相乘，最后相加。其他运算如向量求和也经常使用。

接下来的几个示例将展示如何使用 STL 的现有容器（例如 `std::vector`）来实现其中一些运算。

### 标量-向量运算

向量的标量运算允许通过单个标量数值来修改向量。最常见的两种标量运算是标量加法和标量乘法。你可以将这些运算作为构建更复杂操作的基础模块，后续章节将对此进行探讨。

由于 `std::vector` 类已是 STL 的一部分，此处采用的策略是创建对向量容器进行操作的独立函数（而非特定类的成员函数）。这样一来，你可以在必要时继续使用 `std::vector` 提供的广为人知的函数。如果你觉得需要扩展这些定义，还可以用其他类型重载这些函数。

向量的标量加法是指将同一个常数加到向量的每个分量上。标量加法运算在许多线性代数算法中都有应用。可以通过以下方式实现：

```cpp
#include <vector>
#include <iostream>

typedef std::vector<double> Vector;
Vector add(double num, const Vector &v)
{
    int n = (int)v.size();
    Vector result(n);
    for (int i=0; i<n; ++i)
    {
        result[i] = v[i] + num;
    }
    return result;
}
```

第一条语句是一个 `typedef`，它允许你在本章及后续示例中使用类型名 `Vector` 来代替 `std::vector<double>`。在像这样的数值算法中使用 `typedef` 的另一个好处是，必要时可以更改 `Vector` 的定义。在这种情况下，只需少量修改甚至无需修改，所有代码仍能编译通过以适配其他向量类型。

`add` 函数创建一个新的 `vector`，其大小与参数向量的长度相等。然后，它用原始向量加上第一个参数中的数值来填充结果向量。接下来，你可以看到标量乘法运算：

```cpp
Vector multiply(double num, const Vector &v)
{
    int n = (int)v.size();
    Vector result(n);
    for (int i=0; i<n; ++i)
    {
        result[i] = v[i] * num;
    }
    return result;
}
```

`multiply` 函数的实现方式与 `add` 类似。它接收一个双精度浮点数和一个向量。结果向量的大小与参数 `v` 相同。结果向量按元素逐个计算，以符合标量乘积运算的定义。

这两个函数会创建并返回一个新的向量。这是一种执行运算的有效方式，但在复杂算法的内层循环中使用时，可能并非最优方案。加速这一过程的一种方法是创建这些函数的就地修改版本。也就是说，其中一个向量通过非 `const` 引用传递，并被修改以包含计算结果。

以下是标量加法函数，实现为就地修改操作：

```cpp
void in_place_add(double num, Vector &v)
{
    int n = (int)v.size();
    for (int i=0; i<n; ++i)
    {
        v[i] += num;
    }
}
```

如你所见，这相当于 `+=` 运算符，但应用于向量和标量数值参数。类似的实现也适用于标量乘积运算：

```cpp
void in_place_multiply(double num, Vector &v)
{
    int n = (int)v.size();
    for (int i=0; i<n; ++i)
    {
        v[i] *= num;
    }
}
```

最后，在定义这些函数时，你可以利用 C++ 的运算符重载。通过运算符重载，你可以更自然地编写代码，因此无需输入：

```cpp
multiply(5, add(10, a));
```

（假设 `a` 是一个向量），你可以输入：

```cpp
5 * (10 * a);
```

这更易于理解和维护。你可以使用以下定义创建前述函数的运算符版本：

```cpp
inline Vector operator +(double num, const Vector &v)
{
    return add(num, v);
}

inline Vector operator *(double num, const Vector &v)
{
    return multiply(num, v);
}

inline void operator +=(double num, Vector &v)
{
    in_place_add(num, v);
}

inline void operator *=(double num, Vector &v)
{
    in_place_multiply(num, v);
}
```

由于这些是内联函数，它们不会对已定义的函数增加任何运行时开销。事实上，你可以将这些定义视为向量运算符完整定义的快捷方式，以便于输入。

### 向量到向量运算

向量到向量运算允许你构建涉及两个或多个向量的数学表达式。最常见的此类运算是向量加法和向量乘积。它们可以采用与之前类似的策略来实现。

首先，你将看到向量加法的实现：

```cpp
Vector add(const Vector &v1, const Vector &v2)
{
    int n = (int)v1.size();
    Vector result(n);
    for (int i=0; i<n; ++i)
    {
        result[i] = v1[i] + v2[i];
    }
    return result;
}
```

这里，该函数分配了一个结果向量，并通过逐元素相加的方式填充该向量。

```cpp
void in_place_add(Vector &v1, const Vector &v2)
{
    int n = (int)v1.size();
    for (int i=0; i<n; ++i)
    {
        v1[i] += v2[i];
    }
}
```

接下来，你可以将相同的策略应用于向量乘积的实现。第一种向量乘积称为内积（inner product）或点积（dot product），其定义为两个向量对应元素乘积之和。以下是 C++ 中的一个简单实现：

```cpp
double prod(const Vector &v1, const Vector &v2)
{
    double result = 0;
    int n = (int)v1.size();
    for (int i=0; i<n; ++i)
    {
        result += v1[i] * v2[i];
    }
    return result;
}
```

两个向量之间的另一种乘积称为叉积（cross product），在物理和工程领域有多种应用。与返回单个数值的内积不同，叉积的结果是一个新向量。叉积生成一个与给定参数正交的新向量。其三维向量的定义由以下函数中的公式给出：

# 向量运算

`Vector cross_prod_3D(const Vector &a, const Vector &b)` 代码如下：

```cpp
Vector cross_prod_3D(const Vector &a, const Vector &b)
{
    assert(a.size()==3); // 该定义仅适用于三维向量
    int n = (int)a.size();
    Vector v(n);  // 结果向量
    v[0] = (a[1] * b[2] - a[2] * b[1]);
    v[1] = (a[2] * b[0] - a[0] * b[2]);
    v[2] = (a[0] * b[1] - a[1] * b[0]);
    return v;
}
```

正如你可以对标量到向量函数使用原地操作一样，你也可以对向量到向量运算进行原地实现，从而节省创建临时数据结构所需的部分开销。以下是这两个函数专为原地更新设计的版本：

```cpp
void  in_place_add(Vector &v1, const Vector &v2)
{
    int n = (int)v1.size();
    for (int i=0; i<n; ++i)
    {
        v1[i] += v2[i];
    }
}
void  in_place_product(Vector &v1, const Vector &v2)
{
    int n = (int)v1.size();
    for (int i=0; i<n; ++i)
    {
        v1[i] *= v2[i];
    }
}
Vector in_place_cross_prod_3D(const Vector &a, const Vector &b, Vector &v)
{
    assert(a.size()==3); // 该定义仅适用于三维向量
    int n = (int)a.size();
    v[0] = (a[1] * b[2] - a[2] * b[1]);
    v[1] = (a[2] * b[0] - a[0] * b[2]);
    v[2] = (a[0] * b[1] - a[1] * b[0]);
    return v;
}
```

最后，你还可以借助 C++ 的运算符重载来简化这些向量运算的使用。与其输入一长串复杂的函数调用，不如尽可能优雅地应用标准的加法和乘法运算。因此，你可以使用以下内联定义来调用给定的向量运算，而不会产生任何运行时性能损失：

```cpp
inline Vector operator +(const Vector &v1, const Vector &v2)
{
    return add(v1, v2);
}
inline void  operator +=(Vector &v1, const Vector &v2)
{
    in_place_add(v1, v2);
}
inline double operator *(const Vector &v1, const Vector &v2)
{
    return prod(v1, v2);
}
inline void  operator *=(Vector &v1, const Vector &v2)
{
    in_place_add(v1, v2);
}
```

接下来我想讨论的运算是一个定义在单个向量上的非常常见的函数。向量的`范数`（norm）可以定义为向量与其自身点积的平方根。基本上，向量的`范数`是一个可用于描述整个向量的数值量。你可以非常容易地通过以下方式实现`范数`：

```cpp
double norm(const Vector &v)
{
    double result = 0;
    int n = (int)v.size();
    for (int i=0; i<n; ++i)
    {
        result += v[i] * v[i];
    }
    return std::sqrt(result);
}
```

## 矩阵实现

在上一节中，你学习了线性代数函数的最基本层次，即处理单个数字和向量。第二层次的运算定义在二维数字排列上，也称为*矩阵*。矩阵在线性代数计算中自然产生，并提供了一种便捷的数据操作方式。

矩阵是实现线性代数算法的基础，这些算法常用于期权及其他衍生品的分析。不幸的是，C++ 并不直接支持矩阵。程序员需要创建一个单独的抽象来表示矩阵，或者使用包含此类数据类型的第三方库。

为了说明线性代数及相关算法，本节将引入一个`Matrix`类。这个`Matrix`数据类型实现了金融应用中所需的一些最常见运算。然而，这里介绍的`Matrix`类并未包含健壮实现所需的所有必要检查，其中一些特性留给读者作为练习。

具体来说，本节介绍的`Matrix`类提供以下功能：

-   创建方阵和矩形矩阵，处理实数（浮点数）二维容器的内存分配

-   支持 C++ 库中基本复制操作的复制构造函数和赋值运算符

-   索引运算符，以便可以使用熟悉的方括号表示法访问值

-   常见的线性代数运算，如转置、加法和乘法，作为成员函数实现

定义 `Matrix` 类的第一步是定义存储数据的基本组织方式。在该类中，数据以行序列的形式存储，最大限度地利用现有的向量容器来帮助管理数据。

头文件如代码清单 9-1 所示，其中包含类声明和几个简化类使用的自由运算符。

```cpp
//
//  Matrix.h
//
#ifndef __FinancialSamples__Matrix__
#define __FinancialSamples__Matrix__
#include <vector>
class Matrix {
public:
    typedef std::vector<double> Row;
    Matrix(int size);
    Matrix(int size1, int size2);
    Matrix(const Matrix &s);
    ~Matrix();
    Matrix &operator=(const Matrix &s);
    void transpose();
    double trace();
    void add(const Matrix &s);
    void subtract(const Matrix &s);
    void multiply(const Matrix &s);
    void multiply(double num);
    Row & operator[](int pos);
    int numRows() const;
private:
    std::vector<Row> m_rows;
};
// 自由运算符
//
Matrix operator+(const Matrix &s1, const Matrix &s2);
Matrix operator-(const Matrix &s1, const Matrix &s2);
Matrix operator*(const Matrix &s1, const Matrix &s2);
#endif /* defined(__FinancialSamples__Matrix__) */
// 代码清单 9-1
// Matrix 类的声明
```

注意，`Row` 通过 `typedef` 被定义为 `std::vector<double>` 的双精度浮点数。接下来，你会看到构造函数、析构函数和赋值运算符的常见定义。

`Matrix` 类包含一些常见的运算，作为成员函数实现。最后，你会看到一些运算符重载，以便该类可以方便地与之前讨论的其他线性代数类型一起使用。

`Matrix` 类实现的第一部分涉及构造函数。该类有两个构造函数：第一个构造函数创建一个方阵，即行数和列数相同的矩阵。这是通过实例化矩阵的每一行并将其添加到顶层的 `m_rows` 向量中来实现的，直到整个矩阵分配完毕。

```cpp
//
//  Matrix.cpp
//
#include "Matrix.h"
#include <vector>
Matrix::Matrix(int size)
{
    for (int i=0; i<size; ++i)
    {
        std::vector<double> row(size, 0);
        m_rows.push_back(row);
    }
}
```

创建矩阵的第二种方法是给定行数和列数，从而生成一个矩形矩阵。其底层算法与之前的情况类似：

```cpp
Matrix::Matrix(int size, int size2)
{
    for (int i=0; i<size; ++i)
    {
        std::vector<double> row(size2, 0);
        m_rows.push_back(row);
    }
}
```

下一个构造函数允许你复制一个已有的矩阵。它只是利用了 `std::vector` 默认复制其所有内容的特性。由于使用了 `std::vector` 来管理数据，析构函数也很简单。

```cpp
Matrix::Matrix(const Matrix &s)
: m_rows(s.m_rows)
{
}
Matrix::~Matrix()
{
}
```

赋值运算符同样利用了 `std::vector` 的特性。它唯一需要做的就是复制底层的 `m_rows` 数据成员。

```cpp
Matrix &Matrix::operator=(const Matrix &s)
{
    if (this != &s)
    {
        m_rows = s.m_rows;
    }
    return *this;
}
```

# Matrix 类的设计与实现

`Matrix` 类提供了一种使用方括号访问元素的简便方法。为此，它需要定义 `operator[]` 成员函数。由于返回的是一个 `std::vector`，因此结果也可以使用方括号进行访问。所以，如果 `a` 是 `Matrix` 类的对象，该类的用户只需输入 `a[2][3]` 即可访问第三行的第四个元素。

```cpp
Matrix::Row &Matrix::operator[](int pos)
{
    return m_rows[pos];
}
```

转置是矩阵中最常见的操作之一。转置的目标是将行转换为列，从而改变所存储数据的朝向。该类通过创建一组新的行来实现这一点，其中每个新行包含对应列的元素。最后，你只需用这组新行替换现有的行即可。这是通过底层 `std::vector` 的 `swap` 成员函数完成的。这样，你无需担心数据分配的细节，充分利用了 STL 的数据管理技术。

```cpp
void Matrix::transpose()
{
    std::vector< std::vector<double> > rows;
    for (unsigned i=0; i<m_rows[0].size(); ++i)
    {
        std::vector<double> row(m_rows.size());
        for (unsigned j=0; j<m_rows.size(); ++j)
        {
            row[j] = m_rows[j][i];
        }
        rows.push_back(row);
    }
    m_rows.swap(rows);
}
```

接下来，`Matrix` 类包含了另一个非常常见的操作，称为迹。矩阵的迹定义为矩阵对角线位置上元素的总和。也就是说，对于给定的矩阵 `a`，你需要对所有元素 `a[i][i]` 求和，用数学符号表示如下：

![ Trace(A)=\sum \limits_{i=1}^n{A}_{i,i} ](img/371837_3_En_9_Chapter_TeX_Equa.png)

此函数对于非方阵是未定义的。

```cpp
double Matrix::trace()
{
    if (m_rows.size() != m_rows[0].size())
    {
        throw new std::runtime_error("invalid matrix dimensions");
    }
    double total = 0;
    for (unsigned i=0; i<m_rows.size(); ++i)
    {
        total += m_rows[i][i];
    }
    return total;
}
```

`add` 成员函数实现了矩阵加法。与向量加法类似，矩阵加法对矩阵中的元素进行逐元素求和。此操作仅在两个矩阵具有相同维度时才有定义；否则，会抛出一个运行时异常。

```cpp
void Matrix::add(const Matrix &s)
{
    if (m_rows.size() != s.m_rows.size() ||
        m_rows[0].size() != s.m_rows[0].size())
    {
        throw new std::runtime_error("invalid matrix dimensions");
    }
    for (unsigned i=0; i<m_rows.size(); ++i)
    {
        for (unsigned j=0; j<m_rows[0].size(); ++j)
        {
            m_rows[i][j] += s.m_rows[i][j];
        }
    }
}
```

`subtract` 操作与加法类似。它的存在只是为了在进行简单的减法时，无需将整个矩阵乘以 `-1`。

```cpp
void Matrix::subtract(const Matrix &s)
{
    if (m_rows.size() != s.m_rows.size() ||
        m_rows[0].size() != s.m_rows[0].size())
    {
        throw new std::runtime_error("invalid matrix dimensions");
    }
    for (unsigned i=0; i<m_rows.size(); ++i)
    {
        for (unsigned j=0; j<m_rows[0].size(); ++j)
        {
            m_rows[i][j] -= s.m_rows[i][j];
        }
    }
}
```

乘积运算由成员函数 `multiply` 实现。当两个矩阵相乘时，结果矩阵中的元素对应于第 i 行与第 j 列的向量积。用数学符号表示如下：

![ {\left(A\times B\right)}_{i,j}=\sum \limits_{k=1}^n{A}_{ik}{B}_{kj} ](img/371837_3_En_9_Chapter_TeX_Equb.png)

`multiply` 成员函数会就地更新矩阵；因此，它只需要创建一组新的行，并在函数末尾 `swap` 结果即可。

```cpp
void Matrix::multiply(const Matrix &s)
{
    if (m_rows[0].size() != s.m_rows.size())
    {
        throw new std::runtime_error("invalid matrix dimensions");
    }
    std::vector< std::vector<double> > rows;
    for (unsigned i=0; i<m_rows.size(); ++i)
    {
        std::vector<double> row;
        for (unsigned j=0; j<s.m_rows.size(); ++j)
        {
            double Mij = 0;
            for (unsigned k=0; k<m_rows[0].size(); ++k)
            {
                Mij += m_rows[i][k] * s.m_rows[k][j];
            }
            row.push_back(Mij);
        }
        rows.push_back(row);
    }
    m_rows.swap(rows);
}
```

`Matrix` 类还定义了一个执行标量乘法的 `multiply` 成员函数。这类似于向量的标量乘法，将矩阵的每个元素都乘以同一个数。

```cpp
void Matrix::multiply(double num)
{
    for (unsigned i=0; i<m_rows.size(); ++i)
    {
        for (unsigned j=0; j<m_rows[0].size(); ++j)
        {
            m_rows[i][j] *= num;
        }
    }
}
```

`numRows` 成员函数仅返回矩阵的行数。

```cpp
int Matrix::numRows() const
{
    return (int)m_rows.size();
}
```

最后，定义了三个运算符来简化该类的使用。这些运算符使用了你之前看到的就地实现，并且允许使用涉及矩阵的便捷表达式。这些运算符只是让你了解其实际工作原理；你可以扩展这些定义以包含其他常见运算符，例如 `/`、`+=` 和 `*=`。

```cpp
Matrix operator+(const Matrix &s1, const Matrix &s2)
{
    Matrix s(s1);
    s.add(s2);
    return s;
}
Matrix operator-(const Matrix &s1, const Matrix &s2)
{
    Matrix s(s1);
    s.subtract(s2);
    return s;
}
Matrix operator*(const Matrix &s1, const Matrix &s2)
{
    Matrix s(s1);
    s.multiply(s2);
    return s;
}
```

## 使用 uBLAS 库

在前面的章节中，你看到了用 C++ 实现的线性代数概念的简单示例。虽然这些示例对于本书提供的例子很有用，但有时你需要创建涉及向量和矩阵的复杂数值算法的高性能实现。在这种情况下，使用经过充分测试和优化的、提供线性代数相关代码的库会很有帮助。

最常用的线性代数算法库是 LAPACK。LAPACK（线性代数包）最初是用 Fortran 编写的，旨在为涉及向量和矩阵的基本运算提供高性能且经过充分测试的算法。

LAPACK 的一个有趣之处在于，它依赖另一个名为 BLAS（基本线性代数子程序）的库来实现基本的向量和矩阵例程。这使得 BLAS 成为了实现向量和矩阵例程的标准。BLAS 已经发布了多个版本，为特定架构提供了优化性能。BLAS 也有针对 C 和 C++ 的版本，这些版本被用于许多商业产品和其他需要广泛支持数值算法的应用程序中。

BLAS 定义了三个级别的例程来支持线性代数算法：

* BLAS 第一级仅支持向量到标量和向量到向量的运算。这是最基本的支持级别，其他级别可以在此基础上构建。
* BLAS 第二级为向量到矩阵的计算提供了优化的例程。
* BLAS 第三级扩展了前两个级别，以支持矩阵到矩阵的计算，包括矩阵乘法等运算。

# Boost uBLAS 向量矩阵乘法实现

## 使用 uBLAS 进行向量矩阵乘法

BLAS 有多种实现，既有 Fortran 版本，也有 C++ 版本。`Boost.uBLAS` 是一个免费且与原始 `BLAS` 库基本兼容的实现。它包含了前面列出的相同的三个支持级别。

关于如何使用 `uBLAS` 的示例，假设你想访问一个快速实现的左乘运算。也就是说，给定一个向量和一个矩阵，你想编写一个算法，将向量乘以矩阵，并得到一个向量作为结果。

为了解决这个问题，你可以导入 `uBLAS` 库并创建一个接收两个参数的函数：一个向量对象和一个矩阵对象。以下是该函数的一个可能实现：

```cpp
#include "Matrix.h"
#include <boost/numeric/ublas/vector.hpp>
#include <boost/numeric/ublas/matrix.hpp>
#include <boost/numeric/ublas/io.hpp>
namespace ublas = boost::numeric::ublas;
std::vector<double> preMultiply(const std::vector<double> &v, Matrix &m)
{
    using namespace ublas;
    ublas::vector<double> vec(v.size());
    std::copy(v.begin(), v.end(), vec.begin());
    int d1 = m.numRows();
    int d2 = (int)m[0].size();
    ublas::matrix<double> M(d1, d2);
    for (int i = 0; i < d1; ++i)
        for (int j = 0; j < d2; ++j)
            M(i,j) = m[i][j];
    ublas::vector<double> pv = prod(vec, M);
    std::vector<double> result;
    std::copy(pv.begin(), pv.end(), std::back_inserter(result));
    return result;
}
```

第一步是包含 `boost` 数值库的头文件。（你还需要确保程序会链接到必要的库；请查阅你的 `boost` 文档以了解详情。）然后，定义了一个名为 `preMultiply` 的函数，它接收一个向量和一个矩阵作为参数。

## 注意

关于如何安装和使用 `boost` 库的更多信息，请查阅本书的第 14 章。

这个函数需要做的首要事情之一是将参数转换为 `uBLAS` 库所需的类型。具体来说，`uBLAS` 提供了 `vector<double>` 和 `matrix<double>` 类型。在调用任何 `uBLAS` 函数之前，你需要将数据转换为这些类型。

数据准备好后，你可以调用 `uBLAS` 的 `prod` 函数，该函数知道如何计算向量和矩阵的乘积。然后将结果保存到 `std::vector` 容器中并返回给调用者。

## 完整代码

本节包含向量运算的完整代码。这些函数可以用作一个完整的线性代数包的基础，这在期权和衍生品分析中是一个常见需求。

代码分布在两个源文件中——`LAVectors.hpp` 是头文件，`LAVectors.cpp` 是实现文件——你可以在代码清单 9-2 和 9-3 中找到它们。

```cpp
//
//  LAVectors.cpp
#include "LAVectors.hpp"
#include <cassert>
//
// 将标量数字加到向量 "v" 上
//
Vector add(double num, const Vector &v)
{
    int n = (int)v.size();
    Vector result(n);
    for (int i=0; i<n; ++i)
    {
        result[i] = v[i] + num;
    }
    return result;
}
//
// 将数字 "num" 左乘给定的向量 "v"
//
Vector multiply(double num, const Vector &v)
{
    int n = (int)v.size();
    Vector result(n);
    for (int i=0; i<n; ++i)
    {
        result[i] = v[i] * num;
    }
    return result;
}
//
// 就地执行向量加法（修改给定的向量）
//
void in_place_add(double num, Vector &v)
{
    int n = (int)v.size();
    for (int i=0; i<n; ++i)
    {
        v[i] += num;
    }
}
//
// 就地执行向量乘法
// （修改给定的向量）
//
void in_place_multiply(double num, Vector &v)
{
    int n = (int)v.size();
    for (int i=0; i<n; ++i)
    {
        v[i] *= num;
    }
}
//
// 执行两个向量（v1 和 v2）的加法
//
Vector add(const Vector &v1, const Vector &v2)
{
    int n = (int)v1.size();
    Vector result(n);
    for (int i=0; i<n; ++i)
    {
        result[i] = v1[i] + v2[i];
    }
    return result;
}
//
// 计算向量 v1 和 v2 的向量积
//
double product(const Vector &v1, const Vector &v2)
{
    double result = 0;
    int n = (int)v1.size();
    for (int i=0; i<n; ++i)
    {
        result += v1[i] * v2[i];
    }
    return result;
}
//
// 向量 v1 和 v2 的就地加法
//
void  in_place_add(Vector &v1, const Vector &v2)
{
    int n = (int)v1.size();
    for (int i=0; i<n; ++i)
    {
        v1[i] += v2[i];
    }
}
//
// 向量 v1 和 v2 的就地乘积
//
void  in_place_product(Vector &v1, const Vector &v2)
{
    int n = (int)v1.size();
    for (int i=0; i<n; ++i)
    {
        v1[i] *= v2[i];
    }
}
//
// 计算两个三维向量的叉积
//
Vector cross_prod_3D(const Vector &a, const Vector &b)
{
    assert(a.size()==3); // 定义仅适用于三维向量
    int n = (int)a.size();
    Vector v(n);  // 结果向量
    v[0] = (a[1] * b[2] - a[2] * b[1]);
    v[1] = (a[2] * b[0] - a[0] * b[2]);
    v[2] = (a[0] * b[1] - a[1] * b[0]);
    return v;
}
//
// 三维向量叉积的就地版本
//
Vector in_place_cross_prod_3D(const Vector &a, const Vector &b, Vector &v)
{
    assert(a.size()==3); // 定义仅适用于三维向量
    int n = (int)a.size();
    v[0] = (a[1] * b[2] - a[2] * b[1]);
    v[1] = (a[2] * b[0] - a[0] * b[2]);
    v[2] = (a[0] * b[1] - a[1] * b[0]);
    return v;
}
//
// 计算向量的范数
//
double norm(const Vector &v)
{
    double result = 0;
    int n = (int)v.size();
    for (int i=0; i<n; ++i)
    {
        result += v[i] * v[i];
    }
    return std::sqrt(result);
}
```

代码清单 9-3
实现文件 `LAVectors.cpp`

```markdown
# LAVectors.hpp 与 C++23 多维下标

## 头文件代码清单

以下是头文件 `LAVectors.hpp` 的完整代码：

```cpp
//
//  LAVectors.hpp
#ifndef LAVectors_hpp
#define LAVectors_hpp
#include 
typedef std::vector Vector;
// 标量到向量的运算
Vector add(double num, const Vector &v);
Vector multiply(double num, const Vector &v);
void in_place_add(double num, Vector &v);
void in_place_multiply(double num, Vector &v);
inline Vector operator +(double num, const Vector &v)
{
    return add(num, v);
}
inline Vector operator *(double num, const Vector &v)
{
    return multiply(num, v);
}
inline void operator +=(double num, Vector &v)
{
    in_place_add(num, v);
}
inline void operator *=(double num, Vector &v)
{
    in_place_multiply(num, v);
}
// 向量到向量的运算
Vector add(const Vector &v1, const Vector &v2);
void  in_place_add(Vector &v1, const Vector &v2);
double product(const Vector &v1, const Vector &v2);
void  in_place_product(Vector &v1, const Vector &v2);
inline Vector operator +(const Vector &v1, const Vector &v2)
{
    return add(v1, v2);
}
inline void  operator +=(Vector &v1, const Vector &v2)
{
    in_place_add(v1, v2);
}
inline double operator *(const Vector &v1, const Vector &v2)
{
    return product(v1, v2);
}
inline void  operator *=(Vector &v1, const Vector &v2)
{
    in_place_add(v1, v2);
}
double norm(const Vector &v);
#include 
#endif /* LAVectors_hpp */
```

清单 9-2 头文件 `LAVectors.hpp`

## C++23 中的语法变更：多维下标

正如你在本章示例中所见，访问数组的语法使用 `[]` 运算符，该运算符接收单个索引作为参数。这是直到 C++20 为止唯一有效的语法。然而，新的 C++23 标准提供了另一种处理矩阵的方式：使用带多个索引的下标运算符。

以下是现在可以实现的一个简单示例：

```cpp
#include 
template 
struct M_Matrix
{
    T& operator[](size_t const a, size_t const b) noexcept
    {
        return data_[a * Cols + b];
    }
    T const & operator[](size_t const a, size_t const b) const noexcept
    {
        return data_[a * Cols + b];
    }
    static constexpr size_t Rows = R;
    static constexpr size_t Columns = Cols;
private:
    std::array data_;
};
int call_m_matrix()
{
    M_Matrix my_matrix;
    // ...
    my_matrix[3,5] = 1.0;
}
```

在这个示例中，类型 `M_Matrix`（多维矩阵）有一个带两个参数（`a` 和 `b`）的下标运算符。这意味着我们现在可以传递两个索引（用逗号分隔）来确定底层数据中元素的精确位置，正如你在函数 `call_m_matrix` 中所见。

## 结论

在本章中，你学习了在期权及其他衍生品分析软件开发中常用的线性代数算法。线性代数提供了许多应用于重要问题的技术，例如期权定价以及金融领域中某些衍生品的数值逼近。

首先，你学习了涉及向量和标量数字的基本算法。这些操作可以在 C++ 中使用应用于标准向量的函数来实现，正如你在给出的示例中所见。

接下来，你学习了如何实现一个有用的矩阵数据类型。STL 并未直接提供矩阵，但你可以利用现有的向量支持作为构建矩阵表示的基础。你还学习了可以对矩阵对象执行的基本操作。

最后，我讨论了线性代数库，这些库为前面章节讨论的某些功能提供了高效的实现。特别是，`BLAS` 由一些最伟大的数值算法实现专家创建并不断改进。`BLAS` 库按不同级别组织，以支持线性代数算法。你看到了一个示例，说明如何利用这个高度优化的库来提高你自己线性代数代码的性能。

在下一章中，你将学习金融衍生品的另一个构建模块：用于求解数学方程的数值算法。正如你将在接下来的几章中看到的，这类算法是期权及更奇异衍生品定价中使用的许多技术的核心。
```