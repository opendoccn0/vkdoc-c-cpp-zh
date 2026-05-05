# 9. 线性代数算法

线性代数（LA）技术广泛应用于金融工程领域，尤其是在期权和其他金融衍生品的分析中。例如，这些技术用于计算大型投资组合的价值，或快速为衍生工具定价。本章概述了 LA 算法及其在 C++ 中的实现。

线性代数算法包括对以向量或矩阵形式排列的值集进行的简单运算。向量和矩阵的使用背后有丰富的数学理论。虽然在此解释这些数学理论超出了范围，但理解如何在 C++ 中实现此类算法仍然至关重要。

认识到传统线性代数方法如何转化为像 C++ 这样的多范式语言非常重要。作为一种高性能语言，C++ 已被软件工程师用于高效地编码数值算法，例如线性代数中使用的算法。基于此目标，本章提供了一些示例，说明如何使用一些最常见的线性代数算法。在本章中，你还将学习如何将以下类型的 LA 算法集成到你的代码中：

*   **向量运算：** 向量运算是探索线性代数算法最常见的方式之一。
*   **实现矩阵：** 矩阵是按二维数组排列的一组数字。尽管矩阵非常常见，但 C++ 库中没有对矩阵的标准支持。在本章中，你将看到如何轻松创建一个支持许多最常见矩阵运算的矩阵类。
*   **使用线性代数库：** 有一组名为 BLAS（基本线性代数子程序）的 LA 函数，它们已成为数值计算领域事实上的标准。在本章中，你将了解如何使用 BLAS 和类似的实现，它们提供了当今大多数 LA 软件（无论是免费还是商业软件）使用的基本模块。



## 向量运算

正如你将在以下示例中看到的，线性代数关注的是向量空间的数学性质。许多运算要么生成向量，要么将向量作为参数。因此，正确使用线性代数算法的第一步是拥有一个良好的向量实现。

请注意，从积极的一面来看，C++ 标准库已经包含了一个名为 `std::vector` 的优化容器，你在前几章中已经大量使用过它。另一方面，`std::vector` 并未实现线性代数算法中常规使用的一些最重要的运算。因此，实现此类算法的第一步就是提供这些缺失的运算。

使用向量时，需要两种数学运算：

*   **数与向量之间的运算：** 某些数学运算涉及一个单独的数（也称为*标量*）和一个向量作为参数。例如，你可能需要将向量乘以一个标量，或者将同一个数加到向量的每个元素上。`std::vector` 不提供此类运算，但它们非常常见，任何线性代数软件包都应支持它们。

*   **两个或多个向量之间的运算：** 另一类数学运算接收两个或多个向量，并根据它们的值计算结果。一个常见的例子是向量点积，其中两个向量中的所有元素成对相乘，最后相加。其他运算如向量求和也经常使用。

接下来的几个示例将展示如何使用 STL 的现有容器（如 `std::vector`）来实现其中一些运算。

### 标量-向量运算

向量的标量运算允许通过一个单独的标量数来修改向量。两种最常见的标量运算是标量加法和标量乘法。你可以将这些运算作为构建块，用于更复杂的运算，这将在后续章节中探讨。

由于 `std::vector` 类已经是 STL 的一部分，这里采用的策略是创建对向量容器进行操作的**自由函数**（不属于特定类的成员）。这样，你就可以在必要时自由地继续使用 `std::vector` 提供的众所周知的功能。如果你觉得需要扩展这些定义，还可以用其他类型重载这些函数。

向量的标量加法包括将同一个常数加到向量的每个分量上。可以通过以下方式实现：

```
#include 
#include 
typedef std::vector Vector;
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

第一条语句是一个 `typedef`，它允许你在本章的这个示例和其他示例中使用类型名 `Vector` 来代替 `std::vector`。在像这样的数值算法中使用此类 `typedef` 的另一个好处是，如果需要，可以更改 `Vector` 的定义。在这种情况下，所有代码仍然可以编译，只需很少或无需更改即可适应另一种向量类型。

`add` 函数创建一个新的 `Vector`，其大小等于参数向量的长度。然后，它用原始向量加上第一个参数中的数来填充结果向量。接下来，你可以看到标量乘法运算：

```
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

`multiply` 函数的实现与 `add` 类似。它接收一个双精度浮点数和一个向量。结果向量被创建为与参数 `v` 相同的大小。结果向量逐元素计算，以符合标量乘积运算的定义。

这两个函数创建并返回一个新的向量。这是一种执行运算的有效方式，但在复杂算法的内层循环中使用时，可能不是最优的。加速此过程的一种方法是创建这些函数的**原地修改**版本。也就是说，其中一个向量通过非 `const` 引用传递，并被修改以包含计算结果。

以下是标量加法函数，实现为原地修改操作：

```
void in_place_add(double num, Vector &v)
{
int n = (int)v.size();
for (int i=0; i<n; ++i)
{
v[i] += num;
}
}
```

如你所见，这相当于 `+=` 运算符，但应用于向量和标量数参数。类似的实现也适用于标量乘积运算：

```
void in_place_multiply(double num, Vector &v)
{
int n = (int)v.size();
for (int i=0; i<n; ++i)
{
v[i] *= num;
}
}
```

最后，在定义这些函数时，你可以利用 C++ 的运算符重载。通过运算符重载，你可以更自然地编写代码，因此不必输入：

```
multiply(5, add(10, a));
```

（假设 `a` 是一个向量），你可以输入：

```
5 * (10 * a);
```

这更容易理解和维护。你可以使用以下定义创建先前函数的运算符版本：

```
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

因为这些是内联函数，它们不会给已经定义的函数增加任何运行时开销。实际上，你可以将这些定义视为向量运算符完整定义的快捷方式，以便于输入。



### 向量到向量的运算

向量到向量的运算允许你构建涉及两个或多个向量的数学表达式。最常见的此类运算是向量加法和向量乘积。它们可以使用与之前类似的策略来实现。

首先，你将看到向量加法的实现：

```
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

这里，函数分配了一个结果向量，该向量通过向量元素的逐项相加来填充。

```
void  in_place_add(Vector &v1, const Vector &v2)
{
int n = (int)v1.size();
for (int i=0; i<n; ++i)
{
v1[i] += v2[i];
}
}
```

接下来，你可以将相同的策略应用于向量乘积的实现。第一种向量乘积称为内积或点积，其定义为每个向量对应元素乘积之和。以下是 C++ 中的一个简单实现：

```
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

两个向量之间的另一种乘积称为叉积，在物理和工程领域有多种应用。与返回单个数值的内积不同，叉积的结果是一个新向量。叉积生成一个与给定参数正交的新向量。其三维向量的定义使用以下函数中的公式给出：

```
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
```

正如你可以对标量到向量函数使用原地操作一样，你也可以实现向量到向量的原地运算，从而节省创建临时数据结构所需的部分工作。以下是这两个函数专为原地更新设计的版本：

```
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
Vector in_place_cross_prod_3D(const Vector &a, const Vector &b,
Vector &v)
{
```

`assert(a.size()==3); // 定义仅适用于三维向量`

```
int n = (int)a.size();
v[0] = (a[1] * b[2] - a[2] * b[1]);
v[1] = (a[2] * b[0] - a[0] * b[2]);
v[2] = (a[0] * b[1] - a[1] * b[0]);
return v;
}
```

最后，你还可以借助 C++ 的运算符重载来简化这些向量运算的使用。与其输入一组复杂的函数调用，不如在可能的情况下使用标准的加法和乘法运算，这样更加优雅。因此，你可以使用以下内联定义来调用给定的向量运算，而不会产生任何运行时性能损失：

```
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

接下来我想讨论的运算是一个定义在单个向量上的非常常见的函数。向量的`norm`（范数）可以定义为向量与其自身向量乘积的平方根。基本上，向量的`norm`是一个可用于描述整个向量的数值量。你可以通过以下方式非常简单地实现`norm`：

```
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

在上一节中，你学习了线性代数函数的最基本层次，即处理单个数字和向量。第二层次的运算定义在二维数字排列上，也称为*矩阵*。矩阵作为线性代数计算的结果自然产生，并提供了一种便捷的数据操作方式。

矩阵对于实现线性代数算法至关重要，这些算法常用于期权及其他衍生品的分析。不幸的是，C++ 并不直接支持矩阵。程序员需要创建一个单独的抽象来表示矩阵，或者使用包含此类数据类型的第三方库。

为了说明线性代数及相关算法，本节将引入一个`Matrix`类。这个`Matrix`数据类型实现了金融应用中最常用的一些运算。然而，这里介绍的`Matrix`类并未包含健壮实现所需的所有必要检查，其中一些特性留作读者练习。

具体来说，本节介绍的`Matrix`类提供以下功能：

*   创建方阵和矩形矩阵，处理实数（浮点数）二维容器的内存分配
*   支持 C++ 库中基本复制操作的复制构造函数和赋值运算符
*   索引运算符，以便可以使用熟悉的方括号表示法访问值
*   常见的线性代数运算，如转置、加法和乘法，作为成员函数实现

定义矩阵类的第一步是定义存储数据的基本组织方式。在这个类中，数据以行序列的形式存储，最大限度地利用现有的向量容器来帮助管理数据。

头文件如代码清单 9-1 所示，其中包含类声明和几个简化类使用的自由运算符。

```
//
//  Matrix.h
//
#ifndef __FinancialSamples__Matrix__
#define __FinancialSamples__Matrix__
#include 
class Matrix {
public:
typedef std::vector Row;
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
std::vector m_rows;
};
// 自由运算符
//
Matrix operator+(const Matrix &s1, const Matrix &s2);
Matrix operator-(const Matrix &s1, const Matrix &s2);
Matrix operator*(const Matrix &s1, const Matrix &s2);
#endif /* defined(__FinancialSamples__Matrix__) */
代码清单 9-1
Matrix 类的声明
```

注意，`Row` 通过 `typedef` 被定义为 `std::vector` 的双精度数。接下来，你会看到构造函数、析构函数和赋值运算符的常见定义。

`Matrix` 类包含一些常见的运算，作为成员函数实现。最后，你会看到一些运算符重载，以便该类可以与之前讨论的其他线性代数类型一起方便地使用。

`Matrix` 类实现的第一部分涉及构造函数。该类有两个构造函数：第一个构造函数创建一个方阵，即行数和列数相同的矩阵。这是通过实例化矩阵的每一行并将其添加到顶层的 `m_rows` 向量中来实现的，直到整个矩阵被分配完毕。

```
//
//  Matrix.cpp
//
#include "Matrix.h"
#include 
Matrix::Matrix(int size)
{
for (int i=0; i row(size, 0);
m_rows.push_back(row);
}
}
```



创建矩阵的第二种方法是给定行数和列数，从而生成一个矩形矩阵。其底层算法与之前的情况类似：

```
Matrix::Matrix(int size, int size2)
{
for (int i=0; i<size; ++i)
{
std::vector<double> row(size2, 0);
m_rows.push_back(row);
}
}
```

下一个构造函数允许你复制一个已有的矩阵。它只是利用了向量默认复制其所有内容的特点。由于使用了 `std::vector` 来管理数据，析构函数也很简单。

```
Matrix::Matrix(const Matrix &s)
: m_rows(s.m_rows)
{
}
Matrix::~Matrix()
{
}
```

赋值运算符同样利用了 `std::vector` 的特性。它唯一需要做的就是复制底层的 `m_rows` 数据成员。

```
Matrix &Matrix::operator=(const Matrix &s)
{
if (this != &s)
{
m_rows = s.m_rows;
}
return *this;
}
```

`Matrix` 类提供了一种使用方括号访问元素的简便方法。为此，它需要定义 `operator[]` 成员函数。由于返回的是一个 `std::vector`，因此结果也可以使用方括号访问。所以，如果 `a` 是 `Matrix` 类的对象，该类的用户只需输入 `a[2][3]` 即可访问第三行的第四个元素。

```
Matrix::Row &Matrix::operator[](int pos)
{
return m_rows[pos];
}
```

*转置*是矩阵中最常见的操作之一。转置的目标是将行转换为列，从而改变所存储数据的朝向。该类通过创建一组新的行来实现这一点，其中每一新行都包含对应列的元素。最后，你只需用这组新行替换现有的行即可。这是通过底层 `std::vector` 的 `swap` 成员函数完成的。这样，你无需担心数据分配的细节，充分利用了 STL 的数据管理技术。

```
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

接下来，`Matrix` 类包含了另一个非常常见的操作，称为*迹*。矩阵的迹定义为矩阵对角线位置上元素的总和。也就是说，对于给定的矩阵 `a`，你需要对所有元素 `a[i][i]` 求和，用数学符号表示为：

![$$ Trace(A)=\sum \limits_{i=1}^n{A}_{i,i} $$](img/371837_2_En_9_Chapter_TeX_Equa.png)

该函数对于非方阵未定义。

```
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

`add` 成员函数实现了矩阵加法。与向量加法一样，矩阵加法对矩阵中的元素进行逐元素求和。此操作仅在两个矩阵具有相同维度时定义；否则，会抛出一个运行时异常。

```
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

`subtract` 操作与加法类似。它存在的目的是为了避免为了进行简单的减法而需要将整个矩阵乘以 `-1`。

```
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

乘积运算由成员函数 `multiply` 实现。当两个矩阵相乘时，结果矩阵中的条目对应于第 *i* 行与第 *j* 列的向量乘积。用数学符号表示为：

![$$ {\left(A\times B\right)}_{i,j}=\sum \limits_{k=1}^n{A}_{ik}{B}_{kj} $$](img/371837_2_En_9_Chapter_TeX_Equb.png)

`multiply` 成员函数就地更新矩阵；因此，它只需要创建一组新的行，并在函数末尾 `swap` 结果。

```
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

`Matrix` 类还定义了一个执行标量乘法的 `multiply` 成员函数。这类似于向量的标量乘法，将矩阵的每个元素乘以同一个数。

```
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

```
int Matrix::numRows() const
{
return (int)m_rows.size();
}
```

最后，定义了三个简化该类使用的运算符。这些运算符使用了你之前看到的就地实现，并允许使用涉及矩阵的便捷表达式。这些运算符只是让你了解其实际工作原理；你可以扩展这些定义以包含其他常见运算符，例如 `/`、`+=` 和 `*=`。

```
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

*   BLAS 第一级仅支持向量到标量和向量到向量的运算。这是最基本的支持级别，其他级别可以在此基础上构建。

*   BLAS 第二级为向量到矩阵的计算提供了优化的例程。

*   BLAS 第三级扩展了前两个级别，以支持矩阵到矩阵的计算，包括矩阵乘法等运算。

BLAS 有多种实现，既有 Fortran 版本，也有 C++ 版本。Boost uBLAS 是一个免费且与原始 BLAS 库基本兼容的实现。它包含了前面列出的相同的三个支持级别。

关于如何使用 uBLAS 的示例，假设你想访问一个快速实现的左乘运算。也就是说，给定一个向量和一个矩阵，你想编写一个算法，将向量乘以矩阵，并得到一个向量作为结果。

为了解决这个问题，你可以导入 uBLAS 库并创建一个接收两个参数的函数：一个向量对象和一个矩阵对象。以下是该函数的一个可能实现：

```
#include "Matrix.h"
#include 
#include 
#include 
namespace ublas = boost::numeric::ublas;
std::vector preMultiply(const std::vector &v,
Matrix &m)
{
using namespace ublas;
ublas::vector vec;
std::copy(v.begin(), v.end(), vec.end());
int d1 = m.numRows();
int d2 = (int)m[0].size();
ublas::matrix M(d1, d2);
for (int i = 0; i  pv = prod(vec, M);
std::vector result;
std::copy(pv.begin(), pv.end(), result.end());
return result;
}
```

第一步是包含 boost 数值库的头文件。（你还需要确保程序会链接到必要的库；详情请查阅你的 boost 文档。）然后，定义了一个名为 `preMultiply` 的函数，它接收一个向量和一个矩阵作为参数。

注意

关于如何安装和使用 boost 库的更多信息，请查阅本书的第 14 章。

这个函数需要做的首要事情之一是将参数转换为 uBLAS 库所需的类型。具体来说，uBLAS 提供了 `vector<double>` 和 `matrix<double>` 类型。在调用任何 uBLAS 函数之前，你需要将数据转换为这些类型。

数据准备好后，你可以调用 uBLAS 的 `prod` 函数，该函数知道如何计算向量和矩阵的乘积。结果随后被保存到一个 `std::vector` 容器中，并返回给调用者。

## 完整代码

本节包含向量运算的完整代码。这些函数可以用作一个完整的 LA 包的基础，这在期权和衍生品分析中是一个常见需求。

代码分布在两个源文件中——`LAVectors.hpp` 是头文件，`LAVectors.cpp` 是实现文件——你可以在代码清单 9-2 和 9-3 中找到它们。

```
//
//  LAVectors.cpp
#include "LAVectors.hpp"
#include 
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
// 执行两个向量（v1 和 v2）的向量加法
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
// 执行向量 v1 和 v2 的向量积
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
Vector in_place_cross_prod_3D(const Vector &a, const Vector &b,
Vector &v)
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
代码清单 9-3
实现文件 LAVectors.cpp
```



```
//
//  LAVectors.hpp
#ifndef LAVectors_hpp
#define LAVectors_hpp
#include 
typedef std::vector Vector;
// 标量-向量运算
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
// 向量-向量运算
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
清单 9-2
头文件 LAVectors.hpp
```

## 结论

在本章中，你学习了在期权及其他衍生品分析软件开发中常用的线性代数算法。线性代数提供了许多应用于重要问题的技术，例如期权定价以及金融领域中某些衍生品的数值逼近。

首先，你学习了涉及向量和标量的基本算法。这些操作可以在 C++ 中通过应用于标准向量的函数来实现，正如你在给出的示例中所见。

接下来，你学习了如何实现一个实用的矩阵数据类型。STL 并未直接提供矩阵，但你可以利用现有的向量支持作为矩阵表示的构建块。你还学习了可以对矩阵对象执行的基本操作。

最后，我讨论了为前面章节中讨论的某些功能提供高效实现的线性代数库。特别是，BLAS 由一些最优秀的数值算法实现专家创建并不断改进。BLAS 库被组织成不同级别的线性代数算法支持。你看到了一个示例，说明如何利用这个高度优化的库来提升你自己线性代数代码的性能。

在下一章中，你将学习金融衍生品的另一个构建块：用于求解数学方程的数值算法。正如你将在接下来的几章中看到的，这类算法是期权及更奇异衍生品定价中使用的许多技术的核心。

