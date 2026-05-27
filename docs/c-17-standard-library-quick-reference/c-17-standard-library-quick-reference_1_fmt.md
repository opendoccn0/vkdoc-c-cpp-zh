# 1. 数值与数学

## 常用数学函数 `<cmath>`

`<cmath>` 头文件在 `std` 命名空间中定义了大量常用的数学函数。除非另有说明，所有函数都经过重载以接受所有标准数值类型，并遵循以下确定返回类型的规则：

*   如果所有参数都是 `float`，则返回类型也是 `float`。对于 `double` 和 `long double` 输入同理。

*   如果传递了混合类型或整数，这些数字将被转换为 `double`，并且也返回 `double`。如果其中一个输入是 `long double`，则改用 `long double`。

### 基本函数

| 函数 | 描述 |
| --- | --- |
| `abs(x)` `fabs(x)` `fabsf(x)` `fabsl(x)` | 返回 `x` 的绝对值。`abs()` 和 `fabs()` 接受所有数值类型；`fabsf()` 和 `fabsl()` 仅接受 `float` 和 `long double`。从 C++17 开始，`abs()` 不再将整数转换为 `double`（这是 `<cmath>` 的惯例：见上文）。相反，对于整数 `x`，它的行为类似于 `<cstdlib>` 中的 `abs()`（接下来解释）。![../images/417649_2_En_1_Chapter/417649_2_En_1_Figa_HTML.gif](img/417649_2_En_1_Figa_HTML.gif) |
| `abs(x)` `labs(x)` `llabs(x)` | 由 `<cstdlib>` 定义。返回整数 `x` 的绝对值。`abs()` 接受 `int`、`long` 或 `long long`（较小的整数类型会被提升为 `int`）；`labs()` 和 `llabs()` 仅接受 `long` 和 `long long`。结果与输入具有相同的（可能被提升的）类型。 |
| `fmod(x, y)` `remainder(x, y)` | 返回 ![$$ \raisebox{1ex}{$x$}\!\left/ \!\raisebox{-1ex}{$y$}\right. $$](img/417649_2_En_1_Chapter_TeX_IEq1.png) 的余数。对于 `fmod()`，结果始终与 `x` 同号；对于 `remainder()` 则不一定。例如：`mod(1,4) = rem(1,4) = 1`，但 `mod(3,4) = 3` 而 `rem(3,4) = -1`。 |
| `remquo(x, y, *q)` | 返回与 `remainder()` 相同的值。`q` 是一个指向 `int` 的指针，接收一个值，该值带有 ![$$ \raisebox{1ex}{$x$}\!\left/ \!\raisebox{-1ex}{$y$}\right. $$](img/417649_2_En_1_Chapter_TeX_IEq2.png) 的符号，并且至少包含整数商本身（四舍五入到最接近的整数）的最后三位。 |
| `div(x, y)` `ldiv(x, y)` `lldiv(x, y)` | 由 `<cstdlib>` 定义。返回一个包含两个成员 `quot` 和 `rem` 的结构体，分别包含 `x / y` 和 `x % y`（尽管通常用一条指令计算）。`div()` 接受一对 `int`、`long` 或 `long long`；`ldiv()` 接受两个 `long`，`lldiv()` 接受两个 `long long`。结果与输入具有相同的（可能被提升的）类型。 |
| `fma(x, y, z)` | 以精确（比朴素实现具有更好的精度和舍入属性）且高效（如果可能，使用单个硬件指令）的方式计算 (`x` * `y`) + `z`。 |
| `fmin(x, y)` `fmax(x, y)` | 返回 `x` 和 `y` 的最小值或最大值。`<algorithm>` 中定义的 `std::min()` 和 `max()` 通常更方便，因为它们不会将整数转换为 `double`。这些将在本章后面解释。 |
| `fdim(x, y)` | 返回正差，即 ![$$ \Big\{{\displaystyle \begin{array}{c}x-y\ if\ x>y\\ {}+0\ if\ x\le y\end{array}} $$](img/417649_2_En_1_Chapter_TeX_IEq3.png) |
| `nan(string)` `nanf(string)` `nanl(string)` | 分别返回 `double`、`float`、`long double` 类型的静默（非信号）NaN（非数字）（如果可用，否则返回 `0`）。`string` 参数是一个依赖于实现的标签，可用于区分不同的 NaN 值。`""` 和 `nullptr` 都是有效的，并会产生一个通用的静默 NaN。 |

### 指数和对数函数

| 函数 | 公式 | 函数 | 公式 | 函数 | 公式 |
| --- | --- | --- | --- | --- | --- |
| `exp(x)` | *e* ^(`x`) | `exp2(x)` | 2^(`x`) | `expm1(x)` | *e*^(`x`) − 1 |
| `log(x)` | ln`x` = log[*e*]`x` | `log10(x)` | log[10]`x` | `log2(x)` | log[2]`x` |
| `log1p(x)` | ln(1 + `x`) |  |  |  |  |

### 幂函数

| 函数 | 公式 | 函数 | 公式 |
| --- | --- | --- | --- |
| `pow(x, y)` | `x` ^(`y`) | `sqrt(x)` | ![$$ \sqrt{x} $$](img/417649_2_En_1_Chapter_TeX_IEq4.png) |
| `hypot(x, y)` | ![$$ \sqrt{x²+{y}²} $$](img/417649_2_En_1_Chapter_TeX_IEq5.png) | `cbrt(x)` | ![$$ \sqrt[3]{x} $$](images/417649_2_En_1_Chapter/417649_2_En_1_Chapter_TeX_IEq6.png) |
| `hypot(x, y, z)` | ![$$ \sqrt{x²+{y}²+{z}²} $$](img/417649_2_En_1_Chapter_TeX_IEq7.png) ![../images/417649_2_En_1_Chapter/417649_2_En_1_Figb_HTML.gif](img/417649_2_En_1_Figb_HTML.gif) |  |  |

### 三角函数与双曲函数

`<cmath>` 提供了所有基本的三角函数（`sin()`、`cos()`、`tan()`、`asin()`、`acos()`、`atan()`）和双曲函数（`sinh()`、`cosh()`、`tanh()`、`asinh()`、`acosh()`、`atanh()`）。所有角度均以弧度表示。

此外，还提供了一个不太为人所知的三角函数 `atan2()`。你可以用它来计算向量 (`x`, `y`) 与正 X 轴之间的夹角。`atan2(y, x)` 与 `atan(y / x)` 类似，不同之处在于其结果能正确反映向量所在的象限（并且当 `x` 为零时也能正常工作）。本质上，在 `atan(y / x)` 中，通过将 `y` 除以 `x`，会丢失关于 `x` 和 `y` 符号的信息。

### 浮点数的整数舍入

| 函数 | 描述 |
| --- | --- |
| `ceil(x)` `floor(x)` | 向上/向下舍入为整数。即返回不小于/不大于 `x` 的最接近整数。 |
| `trunc(x)` | 返回绝对值不大于 `x` 的最接近整数。 |
| `round(x)` `lround(x)` `llround(x)` | 返回最接近 `x` 的整数值，对半程情况执行远离零的舍入。`round()` 的返回类型通常基于 `x` 的类型，而 `lround()` 返回 `long`，`llround()` 返回 `long long`。 |
| `nearbyint(x)` | 以浮点类型返回最接近 `x` 的整数值。使用当前舍入模式：请参阅本章后面关于算术类型属性一节中的 `round_style`。 |
| `rint(x)` `lrint(x)` `llrint(x)` | 使用当前舍入模式，返回最接近 `x` 的整数值。`rint()` 的返回类型通常基于 `x` 的类型，而 `lrint()` 返回 `long`，`llrint()` 返回 `long long`。 |

### 浮点数操作函数

| 函数 | 描述 |
| --- | --- |
| `modf(x, *p)` | 将 `x` 的值分解为整数部分和小数部分。函数返回小数部分，整数部分存储在 `p` 中，两者均与 `x` 同号。返回类型通常基于 `x` 的类型，且 `p` 必须指向与该返回类型相同类型的值。 |
| `frexp(x, *exp)` | 将 `x` 的值分解为一个绝对值在 [0.5, 1) 范围内或等于零的归一化分数（返回值），以及一个 2 的整数次幂（存储在 `exp` 中），满足 `x` = `fraction` * 2^(`exp`)。 |
| `logb(x)` | 返回 `x` 的浮点指数，即 log[*radix*]&#124;`x`&#124;，其中 *radix* 是表示浮点值的基数（所有标准数值类型均为 `2`，因此得名“二进制对数”）。 |
| `ilogb(x)` | 与 `logb(x)` 相同，但结果被截断为有符号 `int`。 |
| `ldexp(x, n)` | 返回 `x` * 2^(`n`)（其中 `n` 为 `int` 类型）。 |
| `scalbn(x, n)` `scalbln(x, n)` | 返回 `x` * *radix*^(`n`)（对于 `scalbn()`，`n` 为 `int` 类型；对于 `scalbln()`，`n` 为 `long` 类型）。Radix 是表示浮点值的基数（所有标准 C++ 数值类型均为 `2`）。 |
| `nextafter(x, y)` `nexttoward(x, y)` | 返回 `x` 之后朝向 `y` 方向的下一个可表示值。如果 `x` 等于 `y`，则返回 `y`。对于 `nexttoward()`，`y` 的类型始终是 `long double`。 |
| `copysign(x, y)` | 返回一个值，其绝对值等于 `x`，符号等于 `y`。 |

### 分类与比较函数

| 函数 | 描述 |
| --- | --- |
| `fpclassify(x)` | 对浮点值 `x` 进行分类：返回一个 `int`，其值等于 `FP_INFINITE`、`FP_NAN`、`FP_NORMAL`、`FP_SUBNORMAL`、`FP_ZERO`，或一个实现特定的类别。 |
| `isfinite(x)` | 如果 `x` 是有限值（即正常、次正常（非规格化）或零，但不是无穷大或非数值），则返回 `true`。 |
| `isinf(x)` | 如果 `x` 是正无穷或负无穷，则返回 `true`。 |
| `isnan(x)` | 如果 `x` 是非数值，则返回 `true`。 |
| `isnormal(x)` | 如果 `x` 是正常值（即既不是零、次正常（非规格化）、无穷大，也不是非数值），则返回 `true`。 |
| `signbit(x)` | 如果 `x` 为负数，则返回一个非零值。 |
| `isgreater(x, y)` `isgreaterequal(x, y)` `isless(x, y)` `islessequal(x, y)` `islessgreater(x, y)` | 比较 `x` 和 `y`。这些名称不言自明，除了 `islessgreater()`，它在 *x* < *y* ∥ *x* > *y* 时返回 `true`。请注意，这与 `!=` 不同，例如，`nan("") != nan("")` 为 `true`，但 `islessgreater(nan(""), nan(""))` 并非如此。 |
| `isunordered(x, y)` | 返回 `x` 和 `y` 是否无序，即其中一个或两者是否为非数值。 |

### gcd/lcm ![../images/417649_2_En_1_Chapter/417649_2_En_1_Figc_HTML.gif](img/417649_2_En_1_Figc_HTML.gif) `<numeric>`

函数 `gcd()` 和 `lcm()` 分别计算最大公约数和最小公倍数。它们的定义如下：

```
template <typename M, typename N>
constexpr std::common_type_t<M, N> gcd(M m, N n);

template <typename M, typename N>
constexpr std::common_type_t<M, N> lcm(M m, N n);
```

`M` 和 `N` 都必须是整数类型。如第 2 章所述，`std::common_type_t<M, N>` 是一种所谓的*类型特征*，在此情况下，它会得出一个 `M` 和 `N` 都可以隐式转换到的类型。具体来说，两个整数类型 `M` 和 `N` 的公共类型由以下规则决定（按顺序应用）：

*   如果 `N` 和 `M` 相等，则它们的公共类型也是该相同类型。

*   如果 `N` 和 `M` 都小于 `int`，则它们的公共类型是 `int`。

*   如果 `N` 和 `M` 的大小不同，则它们的公共类型是较大的类型。

*   否则，公共类型是 `unsigned` 的那个。

### 错误处理

`<cmath>` 中的数学函数可以根据 `math_errhandling` 的值（定义在 `<cmath>` 中，但不在 `std` 命名空间中）以两种方式报告错误。它具有整数类型，并且可以具有以下值之一或其按位 OR 组合：

*   `MATH_ERRNO`：使用全局 `errno` 变量（参见第 8 章）。

*   `MATH_ERREXCEPT`：使用浮点环境 `<cfenv>`，本书不作进一步讨论。

## 特殊数学函数 ![../images/417649_2_En_1_Chapter/417649_2_En_1_Figd_HTML.gif](img/417649_2_En_1_Figd_HTML.gif) `<cmath>`

C++17 增加了一系列专门的数学函数。所有这些函数都有多个重载版本。在下表中，不带星号的函数始终返回 `double`。对于带星号的函数，返回类型始终是 `double`，除非其参数之一是 `long double`，此时返回类型也是 `long double`。

此外，每个函数还有两个额外的版本，带有后缀 `f` 或 `l`。这些额外的函数接受 `float` 并返回 `float`（后缀 `f`），或接受 `long double` 并返回 `long double`（后缀 `l`）。例如，`assoc_laguerre()`、`assoc_laguerref()` 和 `assoc_laguerrel()`。

解释这些数学函数的所有细节超出了本书的范围。下表仅展示每个函数的数学公式。有关更多详细信息，请查阅数学参考资料。

### 注意

在撰写本文时，随 Clang 编译器一起提供的实现 libc++ 尚未实现这些特殊数学函数。

### 贝塞尔函数

| 函数 | 描述 |
| --- | --- |
| `cyl_bessel_j(` *v* `, x)` ^(`*`) | 计算第一类柱贝塞尔函数：![$$ {J}_{\nu }(x)=\sum \limits_{k=0}^{\infty}\frac{{\left(-1\right)}^k{\left(x/2\right)}^{\nu +2k}}{k!\varGamma \left(v+k+1\right)},\kern0.5em \mathrm{for} \mid x\mid \ge 0 $$](img/417649_2_En_1_Chapter_TeX_IEq8.png) |
| `cyl_neumann(` *v* `, x)` ^(`*`) | 计算柱诺伊曼函数，也称为第二类柱贝塞尔函数：![$$ {N}_v(x)=\Big\{{\displaystyle \begin{array}{c}\frac{J_v(x)\cos v\pi -{J}_{-v}(x)}{\sin v\pi},\kern0.75em \mathrm{for}\ x\ge 0\ \mathrm{and}\ \mathrm{non}-\mathrm{integral}\ v\\ {}\underset{\mu \to \nu }{\lim}\left(\frac{J_{\mu }(x)\cos \mu \pi -{J}_{-\mu }(x)}{\sin \mu \pi}\right),\kern0.75em \mathrm{for}\ x\ge 0\ \mathrm{and}\ \mathrm{integral}\ v\end{array}} $$](img/417649_2_En_1_Chapter_TeX_IEq9.png) |
| `cyl_bessel_i(` *v* `, x)` ^(`*`) | 计算正则修正柱贝塞尔函数：![$$ {I}_v(x)={i}^{-v}{J}_v(ix)=\sum \limits_{k=0}^{\infty}\frac{{\left(x/2\right)}^{v+2k}}{k!\varGamma \left(v+k+1\right)},\kern0.75em \mathrm{for} \mid x\mid \ge 0 $$](img/417649_2_En_1_Chapter_TeX_IEq10.png) |
| `cyl_bessel_k(` *v* `, x)` ^(`*`) | 计算非正则修正柱贝塞尔函数：![$$ {\displaystyle \begin{array}{l}{K}_v(x)=\left(\pi /2\right){i}^{v+1}\left({J}_v(ix)+i{N}_v(ix)\right)\\ {}=\Big\{\begin{array}{c}\frac{\pi }{2}\frac{I_{-v}(x)-{I}_v(x)}{\sin v\pi},\kern0.75em \mathrm{for}\ x\ge 0\ \mathrm{and}\ \mathrm{non}-\mathrm{integral}\ v\\ {}\frac{\pi }{2}\underset{\mu \to \nu }{\lim}\left(\frac{I_{-\mu }(x)-{I}_{\mu }(x)}{\sin \mu \pi}\right),\kern0.75em \mathrm{for}\ x\ge 0\ \mathrm{and}\ \mathrm{integral}\ v\end{array}\end{array}} $$](img/417649_2_En_1_Chapter_TeX_IEq11.png) |
| `sph_bessel(n, x)` | 计算第一类球贝塞尔函数：![$$ {j}_n(x)={\left(\frac{\pi }{2x}\right)}^{1/2}{J}_{n+1/2}(x),\kern0.5em \mathrm{for}\ x\ge 0 $$](img/417649_2_En_1_Chapter_TeX_IEq12.png) |
| `sph_neumann(n, x)` | 计算球诺伊曼函数，也称为第二类球贝塞尔函数：![$$ {n}_x(x)={\left(\frac{\pi }{2x}\right)}^{1/2}{N}_{n+1/2}(x),\kern0.75em \mathrm{for}\ x\ge 0 $$](img/417649_2_En_1_Chapter_TeX_IEq13.png) |

### 多项式

| 函数 | 描述 |
| --- | --- |
| `legendre(l, x)` | 计算第一类勒让德多项式：![$$ {P}_l(x)=\frac{1}{2^ll!}\frac{d^l}{d{x}^l}{\left({x}²-1\right)}^l,\kern0.75em \mathrm{for} \mid x\mid \le 1 $$](img/417649_2_En_1_Chapter_TeX_IEq14.png) |
| `assoc_legendre(l, m, x)` | 计算连带勒让德函数：![$$ {P}_l^m(x)={\left(1-{x}²\right)}^{m/2}\frac{d^m}{d{x}^m}{P}_l(x),\kern0.75em \mathrm{for} \mid x\mid \le 1 $$](img/417649_2_En_1_Chapter_TeX_IEq15.png) |
| `sph_legendre(l, m,` *θ* `)` | 计算球谐连带勒让德函数![$$ {Y}_l^m\left(\theta, 0\right),\mathrm{where} $$](img/417649_2_En_1_Chapter_TeX_IEq16.png)![$$ {Y}_l^m\left(\theta, \phi \right)={\left(-1\right)}^m{\left(\frac{\left(2l+1\right)}{4\pi}\frac{\left(l-m\right)!}{\left(l+m\right)!}\right)}^{1/2}{P}_l^m\left(\cos \theta \right){e}^{im\phi}, $$](img/417649_2_En_1_Chapter_TeX_IEq17.png)![$$ \mathrm{for} \mid m\mid \le l $$](img/417649_2_En_1_Chapter_TeX_IEq18.png) |
| `laguerre(n, x)` | 计算点 *x* 处 *n* 阶拉盖尔多项式：![$$ {L}_n(x)=\frac{e^x}{n!}\frac{d^n}{d{x}^n}\left({x}^n{e}^{-x}\right),\kern0.75em \mathrm{for}\ x\ge 0 $$](img/417649_2_En_1_Chapter_TeX_IEq19.png) |
| `assoc_laguerre(n, m, x)` | 计算连带拉盖尔多项式：![$$ {L}_n^m(x)={\left(-1\right)}^m\frac{d^m}{d{x}^m}{L}_{n+m}(x),\kern0.75em \mathrm{for}\ x\ge 0 $$](img/417649_2_En_1_Chapter_TeX_IEq20.png) |
| `hermite(n, x)` | 计算点 *x* 处 *n* 阶埃尔米特多项式：![$$ {H}_n(x)={\left(-1\right)}^n{e}^{x²}\frac{d^n}{d{x}^n}{e}^{-{x}²} $$](img/417649_2_En_1_Chapter_TeX_IEq21.png) |

### 椭圆积分

| 函数 | 描述 |
| --- | --- |
| `ellint_1(k,` *ϕ* `)`^(`*`) | 计算第一类不完全椭圆积分：![$$ F\left(k,\phi \right)=\underset{0}{\overset{\phi }{\int }}\frac{d\theta}{\sqrt{1-{k}²{\sin}²\theta }},\kern0.75em \mathrm{for} \mid k\mid \le 1 $$](img/417649_2_En_1_Chapter_TeX_IEq22.png) |
| `comp_ellint_1(k)` | 计算第一类完全椭圆积分：![$$ F\left(k,\frac{\pi }{2}\right),\kern0.75em \mathrm{for} \mid k\mid \le 1 $$](img/417649_2_En_1_Chapter_TeX_IEq23.png) |
| `ellint_2(k,` *ϕ* `)` ^(`*`) | 计算第二类不完全椭圆积分：![$$ E\left(k,\phi \right)=\underset{0}{\overset{\phi }{\int }}\sqrt{1-{k}²{\sin}²\theta } d\theta, \kern0.5em \mathrm{for} \mid k\mid \le 1 $$](img/417649_2_En_1_Chapter_TeX_IEq24.png) |
| `comp_ellint_2(k)` | 计算第二类完全椭圆积分：![$$ E\left(k,\frac{\pi }{2}\right),\kern0.75em \mathrm{for} \mid k\mid \le 1 $$](img/417649_2_En_1_Chapter_TeX_IEq25.png) |
| `ellint_3(k,` *ν* `,` *ϕ* `)` ^(`*`) | 计算第三类不完全椭圆积分：![$$ \sqcap \left(\nu, k,\phi \right)=\underset{0}{\overset{\phi }{\int }}\frac{d\theta}{\left(1-\nu {\sin}²\theta \right)\sqrt{1-{k}²{\sin}²\theta }},\kern0.75em \mathrm{for} \mid k\mid \le 1 $$](img/417649_2_En_1_Chapter_TeX_IEq26.png) |
| `comp_ellint_3(k,` *ν* `)` ^(`*`) | 计算第三类完全椭圆积分：![$$ \sqcap \left(k,\nu, \frac{\pi }{2}\right),\kern0.5em \mathrm{for} \mid k\mid \le 1 $$](img/417649_2_En_1_Chapter_TeX_IEq27.png) |

### 指数积分

| 函数 | 描述 |
| --- | --- |
| `expint(x)` | 计算指数积分：![$$ Ei(x)=-\underset{-x}{\overset{\infty }{\int }}\frac{e^{-t}}{t} dt $$](img/417649_2_En_1_Chapter_TeX_IEq28.png) |

### 误差函数

| 函数 | 描述 |
| --- | --- |
| `erf(x)` | 计算给定值的误差函数：![$$ \mathit{\operatorname{erf}}(x)=\frac{2}{\sqrt{\pi }}\underset{0}{\overset{x}{\int }}{e}^{-{t}²} dt $$](img/417649_2_En_1_Chapter_TeX_IEq29.png) |
| `erfc(x)` | 计算给定值的余误差函数：![$$ \mathit{\operatorname{erfc}}(x)=1-\mathit{\operatorname{erf}}(x)=\frac{2}{\sqrt{\pi }}\underset{x}{\overset{\infty }{\int }}{e}^{-{t}²} dt $$](img/417649_2_En_1_Chapter_TeX_IEq30.png) |

### 伽马函数

| 函数 | 描述 |
| --- | --- |
| `tgamma(x)` | 计算给定值的“真伽马函数”：![$$ \varGamma (x)=\underset{0}{\overset{\infty }{\int }}{t}^{x-1}{e}^{-t} dt $$](img/417649_2_En_1_Chapter_TeX_IEq31.png) |
| `lgamma(x)` | 计算：ln(|*Γ*(*x*)|) |

### 贝塔函数

| 函数 | 描述 |
| --- | --- |
| `beta(x, y)` ^(`*`) | 计算贝塔函数：![$$ B\left(x,y\right)=\frac{\varGamma (x)\varGamma (y)}{\varGamma \left(x+y\right)},\kern0.5em \mathrm{for}\ x>0,y>0 $$](img/417649_2_En_1_Chapter_TeX_IEq32.png) |

### Zeta 函数

| 函数 | 描述 |
| --- | --- |
| `riemann_zeta(x)` | 计算黎曼 Zeta 函数：![$$ \zeta (x)=\Big\{{\displaystyle \begin{array}{cc}\sum \limits_{k=1}^{\infty }{k}^{-x},& \mathrm{for}\ x>1\\ {}\frac{1}{1-{2}^{1-x}}\sum \limits_{k=1}^{\infty }{\left(-1\right)}^{k-1}{k}^{-x},& \kern1.5em \mathrm{for}\ 0\le x\le 1\\ {}{2}^x{\pi}^{x-1}\sin \left(\frac{\pi x}{2}\right)\varGamma \left(1-x\right)\zeta \left(1-x\right),& \mathrm{for}\ x<0\end{array}} $$](img/417649_2_En_1_Chapter_TeX_IEq33.png) |

### 最小值、最大值与钳位 `<algorithm>`

标准库提供了一组用于查找两个或多个值的最小值和最大值的函数。在以下函数定义中，`T` 是元素类型，可选的 `Compare` 参数是一个用于比较元素的函数对象。`T` 可以是任何类型，而不仅仅是基本类型。如果未指定 `Compare` 函数对象，则使用 `operator<`。该函数对象接受两个参数，如果第一个参数小于第二个参数则返回 `true`，否则返回 `false`。所施加的排序必须是严格弱排序，与默认的 `operator<` 相同：

*   返回两个值中最小值或最大值的引用，如果它们相等则返回第一个值。

```cpp
constexpr const T& min(const T& x, const T& y[, Compare comp])
constexpr const T& max(const T& x, const T& y[, Compare comp])
```

*   返回给定 `initializer_list`（在第 2 章中讨论）中最小值或最大值的副本，如果存在多个等于该极值的元素，则返回最左边的最小值或最左边的最大值的副本。允许使用 `std::min({ x, y, z })` 形式的表达式来快速确定有限数量元素的极值。

```cpp
constexpr T min(initializer_list list[, Compare comp])
constexpr T max(initializer_list list[, Compare comp])
```

*   返回一个 `pair`，其中按顺序包含两个值的最小值和最大值的引用。如果 `x` 和 `y` 相等，则返回 `pair(x, y)`。

```cpp
constexpr pair
minmax(const T& x, const T& y[, Compare comp])
```

*   返回一个 `pair`，其中按顺序包含 `initializer_list` 中最小值和最大值的副本。如果有多个元素等于最小值，则返回最左边元素的副本；如果有多个元素等于最大值，则返回最右边元素的副本。

```cpp
constexpr pair minmax(initializer_list list[, Compare comp])
```

C++17 还添加了以下 `std::clamp()` 函数，可用于将给定值钳位或限定到给定范围 ![../images/417649_2_En_1_Chapter/417649_2_En_1_Fige_HTML.gif](img/417649_2_En_1_Fige_HTML.gif)：

```cpp
constexpr const T&
clamp(const T& value, const T& low, const T& high[, Compare comp])
```

此函数返回以下内容：

*   如果 `value` < `low`，则返回 `low` 的引用
*   如果 `low` ≤ `value` ≤ `high`，则返回 `value` 的引用
*   如果 `high` < `value`，则返回 `high` 的引用

# 固定宽度整数类型 `<cstdint>`

`<cstdint>` 头文件包含与基本整数类型相比具有不同且更具可移植性宽度要求的整数类型的平台相关类型别名：

*   `std::(u)intX_t`，一个恰好为 *X* 位的（无符号）整数 (`X` = 8, 16, 32, 或 64)。仅当目标平台支持时才存在。
*   `std::(u)int_leastX_t`，至少为 *X* 位的最小（无符号）整数类型 (`X` = 8, 16, 32, 或 64)。
*   `std::(u)int_fastX_t`，至少为 *X* 位的最快（无符号）整数类型 (`X` = 8, 16, 32, 或 64)。
*   `std::(u)intmax_t`，支持的最大（无符号）整数类型。
*   `std::(u)intptr_t`，足够大以容纳指针的（无符号）整数类型。这些类型别名是可选的。

该头文件还定义了这些类型（以及其他一些类型）的最小值和最大值的宏，例如，`std::int_fast8_t` 的 `INT_FAST_8_MIN` 和 `INT_FAST_8_MAX`。然而，获取这些值的标准 C++ 方式是使用接下来讨论的 `<limits>` 中的工具。

# 算术类型属性 `<limits>`

`std::numeric_limits<T>` 模板类提供了大量的静态函数和常量，用于获取数值类型 `T` 的属性。它为所有基本数值类型（包括整数和浮点数）进行了特化，因此也可用于检查它们所有别名的属性，例如 `size_t` 或上一节中的那些别名。所提供的各种成员如下所列。函数仅且总是用于获取 `T` 值，而布尔值、`int` 值和 `enum` 值则定义为常量。

| 成员 | 描述 |
| --- | --- |
| `is_specialized` | 指示模板是否针对给定类型进行了特化。如果为 `false`，则所有其他成员使用零初始化值。 |
| `min()`, `max()` | 返回可表示的最小/最大有限数。相当出乎意料的是，对于浮点数，`min()` 返回可以表示的*最小正数*（参见 `lowest()`）。 |
| `lowest()` | 返回可表示的最低有限数。除了浮点类型外，与 `min()` 相同，对于浮点类型，`lowest()` 返回*最低负数*，对于 `float` 和 `double`，它等于 `-max()`。 |
| `radix` | 用于表示值的基数（所有 C++ 数值类型均为 `2`，但特定平台可能支持，例如，原生十进制类型）。 |
| `digits` | 以基数 `radix` 表示的可表示位数（即，通常指位数），对于整数类型*不包括任何符号位*。对于浮点类型，指尾数中的位数。 |
| `digits10` | 该类型可以无损表示的有效十进制位数，例如，从文本转换*回来*时。对于整数，等于 ⌊*digits* * log10⌋：例如，对于 `char`，它等于 `2`，因为它无法用 3 位十进制数字表示所有值。对于浮点数，它等于 ⌊(*digits* − 1) * log10⌋。 |
| `is_signed` | 标识有符号类型。所有标准浮点类型都是有符号的，布尔类型不是，对于 `char` 和 `wchar_t` 则未指定。 |
| `is_integer` | 标识整数类型（包括布尔类型和字符类型）。 |
| `is_exact` | 标识具有精确表示的类型。对于所有标准类型，与 `is_integer` 相同，但存在例如第三方有理数表示，它们是精确的但不是整数。 |
| `is_bounded` | 标识具有有限表示的类型。对于所有标准类型为 `true`，但存在提供任意精度类型的库。 |
| `is_modulo` | 标识“模类型”，意味着如果 `+`、`-` 或 `*` 操作的结果落在范围 [`min()`, `max()`] 之外，则结果值与实际值相差 `max()` - `min()` + 1 的整数倍。通常对于整数为 `true`；对于浮点类型为 `false`。 |
| `traps` | 标识至少有一个值在用作算术运算的操作数时会导致陷阱（异常）的类型。例如，除以 0 总是会导致陷阱。通常对于所有标准整数类型为 `true`，`bool` 除外。通常对于所有浮点类型为 `false`。 |

以下成员仅与浮点类型相关。对于整数类型，它们始终等于或返回零：

| 成员 | 描述 |
| --- | --- |
| `max_digits10` | 表示在不丢失精度的情况下表示该类型任意值所需的十进制位数，例如在*转换*为文本再转回时。将浮点数转换为文本时，请使用（至少）`max_digits10` 精度，这样在解析回浮点数时能得到完全相同的值（对于 `float` 为 `9`，对于 `double` 为 `17`，对于 `long double` 为 `22`）。 |
| `min_exponent10`, `min_exponent`, `max_exponent10`, `max_exponent` | 最小的负整数（对于 `min_*`）或最大的正整数（对于 `max_*`）*n*，使得 10^(*n*)（对于 `*10`）或 *radix*^(*n* − 1)（其他情况）是有效的规范化浮点值。 |
| `epsilon()` | `1.0` 与下一个可表示值之间的差值。 |
| `round_error()` | 根据 ISO/IEC 10967-1 定义的最大舍入误差。 |
| `is_iec599` | 标识符合所有 IEC 599/IEEE 754 要求的类型。对于所有标准浮点类型，通常为 `true`。 |
| `has_infinity` | 标识可以表示正无穷大的类型。对于所有标准浮点类型，通常为 `true`。 |
| `infinity()` | 返回正无穷大的值。仅在 `has_infinity` 为 `true` 时有意义。 |
| `has_quiet_NaN`, `has_signaling_NaN` | 标识可以表示静默 NaN 或信号 NaN（非数字）特殊值的类型。对于所有标准浮点类型，通常为 `true`。在运算中使用信号 NaN 会引发异常；使用静默 NaN 则不会。 |
| `quiet_NaN()`, `signaling_NaN()` | 返回静默 NaN 或信号 NaN 的值。仅在 `has_quiet_NaN` 或 `has_signaling_NaN` 为 `true` 时分别有意义。 |
| `tinyness_before` | 标识在执行任何舍入之前检查下溢的类型。 |
| `round_style` | 包含舍入样式，值为 `std::float_round_style` 类型：`round_indeterminate`、`round_toward_zero`、`round_to_nearest`、`round_toward_infinity` 或 `round_toward_neg_infinity`。所有整数类型都要求向零舍入。标准浮点类型通常向最近值舍入。 |
| `has_denorm` | 标识可以表示非规格化值（小于 `min()` 的特殊值，用于处理下溢）的类型。类型为 `std::float_denorm_style`，其值包括 `denorm_absent`、`denorm_present`（最常见）和 `denorm_indeterminate`。 |
| `denorm_min()` | 如果 `has_denorm` != `std::denorm_absent`，则返回最小的正非规格化值；否则返回 `min()`。 |
| `has_denorm_loss` | 标识将精度损失检测为非规格化损失而非不精确结果的类型（高级选项，应为 `false`；在 IEEE 754-2008 中已弃用）。 |

# 复数 `<complex>`

`std::complex<T>` 类型（至少为 `T` 等于 `float`、`double` 和 `long double` 定义）用于表示复数，如下所示：

![../images/417649_2_En_1_Chapter/417649_2_En_1_Figf_HTML.png](img/417649_2_En_1_Figf_HTML.png)

所有预期的运算符都可用：`+`、`-`、`*`、`/`、`+=`、`-=`、`*=`、`/=`、`=`、`==` 和 `!=`，包括与浮点操作数（该操作数被视为虚部为零的 `complex` 数）的重载，以及与第 5 章流交互的 `>>` 和 `<<` 运算符。

`std::literals::complex_literals` 命名空间定义了用于创建 `complex<T>` 数的便捷字面量运算符：`i`、`if` 和 `il`，分别创建 `T` 等于 `double`、`float` 和 `long double` 的值。使用此功能，前面示例中的 `c` 值可以通过 '`auto c = 1.f + 2if;`' 创建。

此外，该头文件还定义了前面看到的几个基本数学函数的 `complex` 等效函数，即 `pow()`、`sqrt()`、`exp()`、`log()` 和 `log10()`，以及所有三角函数和双曲函数，即 `sin()`、`cos()`、`tan()`、`asin()`、`acos()`、`atan()`、`sinh()`、`cosh()`、`tanh()`、`asinh()`、`acosh()` 和 `atanh()`。

除此之外，还存在以下 `complex` 特定的非成员函数：

| 函数 | 描述 | 定义 |
| --- | --- | --- |
| `real()` / `imag()` | 非成员获取器 | *实部* / *虚部* |
| `abs()` | *幅值*或*模* | ![$$ \sqrt{rea{l}²+ ima{g}²} $$](img/417649_2_En_1_Chapter_TeX_IEq34.png) |
| `norm()` | *范数* | *实部*² + *虚部*² |
| `arg()` | *相位*或*辐角* | atan2(*虚部*, *实部*) |
| `conj()` | *共轭* | (*实部*, −*虚部*) |
| `polar()` | 从*极坐标* (m, ϕ)（= 幅值和相位）构造 | *m*(cos ϕ + *i* sin ϕ) |
| `proj()` | 投影到黎曼球面 | 如果 *实部* 或 *虚部* 为无穷大，则为 (∞, ±0)；否则为 (*实部*, *虚部*) |

# 编译时有理数 `<ratio>`

来自 `<ratio>` 头文件的 `std::ratio<Numerator, Denominator=1>` 类型模板表示一个有理数。其特殊之处在于它在*类型层面*而非通常的*值层面*（`std::complex` 数是后者的一个例子）进行表示。虽然 `ratio` 值可以默认构造，但这很少是意图所在。相反，`ratio` 类型通常用作其他模板的类型参数。例如，第 2 章中解释的 `std::chrono::duration<T, Period=std::ratio<1>>` 模板可以实例化为 `duration<int, ratio<1,1000>>` 来表示毫秒持续时间，或实例化为 `duration<int, ratio<60>>` 来表示分钟持续时间。

所有标准 SI `ratio` 都存在便捷类型别名：例如，`std::kilo` 定义为 `ratio<1000>`，`std::centi` 定义为 `ratio<1,100>`。完整列表为 `atto` (10^(−18))、`femto` (10^(−15))、`pico` (10^(−12))、`nano` (10^(−9))、`micro` (10^(−6))、`milli` (10^(−3))、`centi` (10^(−2))、`deci` (10^(−1))、`deca` (10¹)、`hecto` (10²)、`kilo` (10³)、`mega` (10⁶)、`giga` (10⁹)、`tera` (10¹²)、`peta` (10¹⁵) 和 `exa` (10¹⁸)，对于整数类型宽度超过 64 位的平台，还有 `yocto` (10^(−24))、`zepto` (10^(−21))、`zetta` (10²¹) 和 `yotta` (10²⁴)。

所有 `ratio` 类型都定义了两个静态成员：`num` 和 `den`，分别包含有理数的分子和分母，但*是在规范化之后*。`ratio` 的 `type` 成员等于此规范化有理数的 `ratio` 类型。

可以对 `ratio` 进行算术运算，但这同样是在类型层面：例如，`std::ratio_add` 模板接受两个 `ratio` 类型作为模板参数，并计算为对应于这些有理数之和的类型。`ratio_subtract`、`ratio_multiply` 和 `ratio_divide` 模板类似。为了比较两个 `ratio` 类型，提供了类似的 `ratio_xxx` 模板，其中 `xxx` 可以是 `equal`、`not_equal`、`less`、`less_equal`、`greater` 或 `greater_equal`。

以下示例说明了 `ratio` 算术运算（使用 `typeid` 运算符时必须包含第 2 章讨论的 `<typeinfo>`）：

![../images/417649_2_En_1_Chapter/417649_2_En_1_Figg_HTML.png](img/417649_2_En_1_Figg_HTML.png)

# 随机数 `<random>`

`<random>` 库提供了强大的随机数生成功能，取代了 `<cstdlib>` 中有缺陷的 C 风格 `rand()` 函数。其核心概念是*随机数生成器*和*分布*。*生成器*是一个函数对象，它以均匀分布的方式在预定义范围内生成随机数——也就是说，该范围内的每个值原则上被生成的概率相同。生成器通常被传递给一个*分布*函数对象，以生成符合某种选定统计分布的随机值。例如，这可以是另一个用户指定的均匀分布：

![../images/417649_2_En_1_Chapter/417649_2_En_1_Figh_HTML.png](img/417649_2_En_1_Figh_HTML.png)

当需要生成多个值时，更方便的做法是将生成器和分布绑定在一起，例如，使用 `<functional>`（第 2 章）中的工具：

```
std::function roller = std::bind(distribution, generator);
for (int i = 0; i < 100; ++i) std::cout << roller() << '\n';
```

## 随机数生成器

该库定义了两种类型的生成器：生成伪随机数的*随机数引擎*和一个*真正的非确定性随机数生成器* `std::random_device`。

### 伪随机数引擎

库以通用类模板的形式提供了三个系列的伪随机数引擎，它们具有各种数值类型参数：

*   `std::linear_congruential_engine`：使用最少量的内存（一个整数），速度相当快，但生成的随机数质量较低。

*   `std::mersenne_twister_engine`：生成最高质量的伪随机数，但代价是状态大小较大（例如，预定义的 `mt19937` 梅森旋转算法的状态由 625 个整数组成）。尽管如此，由于它们也是最快的生成器，如果对大小没有要求，这些引擎应该是你的默认选择。

*   `std::subtract_with_carry_engine`：虽然在质量上（尽管不是速度上）比线性同余引擎有所改进，但这些引擎的质量和性能远低于梅森旋转算法。不过，它们的状态大小更适中（通常为 96 字节）。

所有这些引擎都提供了一个构造函数，该构造函数接受一个可选的种子来初始化引擎。种子设定将在后面解释。它们也有一个拷贝构造函数，并支持以下操作：

| 操作 | 描述 |
| --- | --- |
| `seed(value)` | 通过给定的 `value` 种子重新初始化引擎。 |
| `operator()` | 生成并返回下一个伪随机数。 |
| `discard(n)` | 生成 `n` 个伪随机数并将其丢弃。 |
| `min()` / `max()` | 返回引擎可能生成的最小值和最大值。 |
| `==` / `!=` | 比较两个引擎的内部状态（非成员运算符）。 |
| `<<` / `>>` | 与流之间的序列化：参见第 5 章（非成员运算符）。 |

所有三个引擎模板都需要一系列数值模板参数。由于选择合适的参数最好留给专家处理，因此每个系列都有几个预定义的实例化。但在讨论这些之前，我们首先需要介绍*随机数引擎适配器*。

#### 引擎适配器

以下函数对象*适配*底层引擎的输出：

*   `std::discard_block_engine<e,p,r>`：对于底层引擎 `e` 生成的每块 `p > 0` 个数字，它只保留 `r` 个值，丢弃其余所有值（其中 `p >= r > 0`）。

*   `std::independent_bits_engine<e,w>`：生成 `w > 0` 位的随机数，即使底层引擎 `e` 生成不同位宽的数字。

*   `std::shuffle_order_engine<e,k>`：以不同的、随机化的顺序交付底层引擎 `e` 的数字。它维护一个包含 `k > 0` 个数字的表，每次返回并替换其中的一个随机数字。

所有适配器都有一组类似的构造函数：一个默认构造函数，一个带有转发给包装引擎的种子的构造函数，以及接受对现有引擎的左值或右值引用以进行拷贝或移动的构造函数。

适配器支持与包装引擎完全相同的操作，此外还有：

| 操作 | 描述 |
| --- | --- |
| `seed()` | 通过默认种子重新初始化底层引擎。 |
| `base()` | 返回对底层引擎的 `const` 引用。 |

#### 预定义引擎

基于前述引擎和适配器，该库提供了以下预定义引擎，你应该使用它们而不是直接使用引擎和/或适配器。这些引擎的数学参数已由专家定义。

*   `minstd_rand0` / `minstd_rand` 是 `linear_congruential_engines`，生成 [0, 2³¹-1) 范围内的 `std::uint_fast32_t` 数字。

*   `knuth_b` 等同于 `shuffle_order_engine<minstd_rand0,256>`。

*   `mt19937` / `mt19937_64` 是 `mersenne_twister_engine`，生成 `uint_fast32_t` / `uint_fast64_t` 数字。

*   `ranlux24_base` / `ranlux48_base` 很少单独使用（参见下一点），但它们是生成 `uint_fast32_t` / `uint_fast64_t` 数字的 `subtract_with_carry_engine`。

*   `ranlux24` / `ranlux48` 是由 `discard_block_engine` 适配的 `ranlux24_base` / `ranlux48_base` 引擎。

### 提示

由于在以上所有预定义引擎中进行选择仍然可能令人望而生畏，实现还必须提供一个 `std::default_random_engine`，它对于大多数应用来说应该足够好了（它可能是其他某个引擎的类型别名）。

### 非确定性随机数生成器

`std::random_device` 原则上不生成伪随机数，而是生成真正的*非确定性*均匀分布随机数。它如何实现这一点取决于具体实现：例如，它可以使用 CPU 上的特殊硬件，基于某些物理现象生成数字。如果 `std::random_device` 实现无法生成真正的非确定性随机数，则允许其回退到前面讨论的某个伪随机数引擎。要检测这一点，请使用其 `entropy()` 方法：它返回生成数字质量的度量，但如果使用了伪随机数引擎，则返回零。

`std::random_device` 是不可拷贝的，并且只有一个构造函数，该构造函数接受一个可选的实现特定的 `string` 来初始化它。它具有成员函数 `operator()`、`min()` 和 `max()`，与引擎提供的函数类似。然而，与之前的伪随机数引擎不同，如果它未能生成数字（例如，由于硬件故障），其 `operator()` 可能会抛出 `std::exception`。

虽然 `std::random_device` 生成真正的随机数，可能具有加密安全性（请查阅你的库文档），但它通常比任何伪随机引擎都慢。因此，常见的做法是使用 `std::random_device` 为伪随机引擎设定种子，如下一节所述。

### 种子设定

所有伪随机数引擎都必须用一个初始值设定种子。如果你用相同的种子设置一个引擎，那么你总是得到相同的生成数字序列。虽然这对于调试或某些模拟可能有用，但大多数时候你希望每次运行时生成不同的、不可预测的数字序列。这就是为什么在每次程序执行时用不同的值设定引擎种子很重要。这只需执行一次（例如，在构造时）。推荐的做法是使用 `std::random_device`，但正如我们之前所见，这也可能只是生成伪随机数。另一种流行的替代方法是使用当前时间设定种子（参见第 [2 章）。例如：

```cpp
std::random_device seeder;
const auto seed = seeder.entropy() ? seeder() : std::time(nullptr);
std::default_random_engine generator(
    static_cast<std::default_random_engine::result_type>(seed));
```

## 随机数分布

到目前为止，我们只讨论了在 32 位或 64 位无符号整数的完整范围内均匀分布的随机数生成。该库提供了大量分布，你可以根据需求调整分布、范围和/或值类型。如果你精通统计学，这些名称会听起来很熟悉。虽然描述它们背后的所有数学原理超出了本书的范围，但以下各节将简要介绍可用的分布，其中一些会比其他分布更详细。对于每种分布，我们展示了支持的构造函数。有关这些分布及其参数的详细信息，建议你查阅数学参考资料。

### 均匀分布

*   在 [`a`, `b`] 范围内（包含两端）生成均匀分布的整数/浮点数。

```cpp
uniform_int_distribution(Int a=0, Int b=numeric_limits<Int>::max())
uniform_real_distribution(Real a = 0.0, Real b = 1.0)
```

*   这是唯一一个定义为函数而非函数对象的分布。它使用给定的 `Generator` 作为随机源，在 [0.0, 1.0) 范围内生成数字。`bits` 参数决定了尾数中随机性的位数。

```cpp
Real generate_canonical(Generator& gen, size_t bits)
```

### 伯努利分布

*   生成随机布尔值，其中 `p` 等于生成 `true` 的概率。

```cpp
bernoulli_distribution(double p = 0.5)
```

*   根据特定的概率密度函数生成随机的非负整数值。

```cpp
binomial_distribution(Int t = 1, double p = 0.5)
negative_binomial_distribution(Int k = 1, double p = 0.5)
geometric_distribution(double p = 0.5)
```

### 正态分布

*   根据正态分布（也称为高斯分布）生成随机数。参数指定了期望的 `mean`（均值）和标准差 `stddev`。在图 [1-1 中，*μ* 代表均值，*σ* 代表标准差。

```cpp
normal_distribution(Real mean = 0.0, Real stddev = 1.0)
```

*   一些更高级的类正态分布。

```cpp
lognormal_distribution(Real mean = 0.0, Real stddev = 1.0)
chi_squared_distribution(Real degrees_of_freedom = 1.0)
cauchy_distribution(Real peak_location = 0., Real scale = 1.)
fisher_f_distribution(Real dof_num = 1., Real dof_denom = 1.)
student_t_distribution(Real degrees_of_freedom = 1.0)
```

![../images/417649_2_En_1_Chapter/417649_2_En_1_Fig1_HTML.jpg](img/417649_2_En_1_Fig1_HTML.jpg)

图 1-1.

一些示例正态分布和泊松分布的概率分布图，展示了生成某个值的概率（介于 0 和 1 之间）

### 泊松分布

*   与经典泊松分布相关的各种分布。后者在图 1-1 中进行了说明，其中 *λ* 是 `mean`（均值）（对于该分布，均值等于方差）。泊松分布生成整数，因此连接线仅用于说明目的。

```cpp
poisson_distribution(double mean = 1.0)
exponential_distribution(Real lambda = 1.0)
gamma_distribution(Real alpha = 1.0, Real beta = 1.0)
weibull_distribution(Real a = 1.0, Real b = 1.0)
extreme_value_distribution(Real a = 0.0, Real b = 1.0)
```

### 抽样分布

#### 离散分布

离散分布需要一组 `count` 个权重，并在 [0, `count`) 范围内生成随机数。某个值的概率取决于其权重。提供了以下构造函数：

```cpp
discrete_distribution()
discrete_distribution(InputIt first, InputIt last)
discrete_distribution(initializer_list<double> weights)
discrete_distribution(size_t count, double xmin, double xmax,
                      UnaryOperation op)
```

默认构造函数使用单个权重 1.0 初始化分布。第二个和第三个构造函数使用一组权重初始化分布，这些权重以迭代器范围（在第 [3 章中讨论）或 `initializer_list`（在第 2 章中讨论）的形式给出。最后一个构造函数使用 `count` 个权重初始化分布，这些权重通过调用给定的一元操作生成。使用以下公式：

![$$ weight_i= op\left( xmin+i\ast \delta +\frac{\delta }{2}\right) $$](img/417649_2_En_1_Chapter_TeX_IEq35.png) 其中 ![$$ \delta =\frac{xmax- xmin}{count} $$](img/417649_2_En_1_Chapter_TeX_IEq36.png)

#### 分段常数分布

分段常数分布需要一组区间和每个区间的权重。它生成在每个区间内均匀分布的随机数。提供了以下构造函数：

*   默认构造函数使用边界为 0.0 和 1.0 的单个区间以及权重 1.0 初始化分布。

```cpp
piecewise_constant_distribution()
```

*   使用区间初始化分布，区间的边界取自 `firstBound`、`lastBound` 迭代器范围，权重取自从 `firstWeight` 开始的区间。

```cpp
piecewise_constant_distribution(
    InputIt1 firstBound, InputIt1 lastBound, InputIt2 firstWeight)
```

*   使用区间初始化分布，区间的边界以 `initializer_list` 形式给出，权重由给定的一元操作生成。

```cpp
piecewise_constant_distribution(
    initializer_list<Real> bounds, UnaryOperation weightOperation)
```

*   使用在 [`xmin`, `xmax`] 范围内的 `count` 个均匀区间初始化分布，权重由给定的一元操作生成。

```cpp
piecewise_constant_distribution(size_t count,
    Real xmin, Real xmax, UnaryOperation weightOperation)
```

`piecewise_constant_distribution` 具有 `intervals()` 和 `densities()` 方法，分别返回区间边界和每个区间内值的概率密度。

#### 分段线性分布

由 `piecewise_linear_distribution` 实现的分段线性分布与分段常数分布类似，但在每个区间内具有线性概率分布而非均匀分布。它需要一组区间和每个区间边界的一组权重。它还提供了 `intervals()` 和 `densities()` 方法。构造函数集与上一节讨论的类似，但需要多一个权重，因为每个边界都需要一个权重，而不是每个区间。

#### 示例

![../images/417649_2_En_1_Chapter/417649_2_En_1_Figi_HTML.png](img/417649_2_En_1_Figi_HTML.png)

图 1-2 左侧的图表显示了使用前述代码生成一百万个值时，特定值被生成的次数。在该图表中，你可以清晰地看到区间为 (1,20)、(20,40)、(40,60) 和 (60,80)，且区间权重分别为 1、3、1 和 3 的 `piecewise_constant_distribution`。

右侧的图表展示了具有相同区间，但边界权重分别为 1、3、1、3 和 1 的 `piecewise_linear_distribution`。请注意，与 `piecewise_constant_distribution` 相比，你需要多指定一个权重，因为这里是为边界而非区间指定权重。

![../images/417649_2_En_1_Chapter/417649_2_En_1_Fig2_HTML.jpg](img/417649_2_En_1_Fig2_HTML.jpg)

图 1-2.

分段常数分布与分段线性分布的区别

如果你使用区间大小不同的 `piecewise_linear_distribution`，图表将不会连续。这是因为权重是为区间的边界指定的，因此如果起始边界权重为 3，结束边界权重为 1，则意味着区间起始处的值被生成的可能性是区间结束处值的三倍。因此，如果区间长度变为原来的两倍，那么所有概率（包括边界处的概率）也将变为原来的一半。

# 数值数组 `<valarray>`

`std::valarray` 是一种类似容器的类，用于存储和高效操作动态数值数组。`valarray` 内置了对多维数组的支持，并能高效地将 `<cmath>` 中定义的大多数数学运算应用于每个元素。存储在 `valarray` 中的类型本质上必须是算术类型或指针类型，或者是行为类似 `std::complex` 的类。得益于这些限制，某些编译器在处理 `valarray` 计算时，能够比处理其他容器实现更优的优化。

`std::valarray` 提供以下构造函数：

| 构造函数 | 描述 |
| --- | --- |
| `valarray()`, `valarray(count)` | 构造一个空的 `valarray`，或一个包含 `count` 个零初始化/默认构造元素的 `valarray`。 |
| `valarray(const T& val, n)`, `valarray(const T* vals, n)` | 构造一个包含 `n` 个 `val` 副本的 `valarray`，或从 `vals` 数组中复制 `n` 个元素。 |
| `valarray(initializer_list)` | 构造一个 `valarray`，并使用初始化列表中的值进行初始化。 |
| `valarray(const x_array<T>&)` | 在 `x_array<T>` 和 `valarray<T>` 之间进行转换的构造函数，其中 `x` 可以是 `slice`、`gslice`、`mask` 或 `indirect`。这四种类型将在后文讨论。 |
| `valarray(const valarray&)`, `valarray(valarray&&)` | 拷贝构造函数和移动构造函数。 |

以下是一个示例：

![../images/417649_2_En_1_Chapter/417649_2_En_1_Figj_HTML.png](img/417649_2_En_1_Figj_HTML.png)

`valarray` 支持以下操作：

| 操作 | 描述 |
| --- | --- |
| `operator[]` | 获取单个元素，或一部分元素，即后文讨论的 `slice_array`、`gslice_array`、`mask_array` 或 `indirect_array`。 |
| `operator=` | 拷贝、移动和初始化列表赋值运算符。你也可以赋值一个元素类型的实例：`valarray` 中的所有元素都将被替换为该实例的副本。 |
| `operator+`, `-`, `~`, `!` | 对每个元素应用一元运算符。返回一个包含结果的新 `valarray`（`operator!` 返回 `valarray<bool>`）。 |
| `operator+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=` | 对每个元素应用这些运算符。输入可以是 `const T&` 或等长的 `const valarray<T>&`。对于后者，运算符会逐元素应用。 |
| `swap()` | 交换两个 `valarray`。 |
| `size()`, `resize(n,val=T())` | 返回或更改元素数量。调整大小时，你可以指定赋给新元素的值，默认情况下它们会被零初始化。 |
| `sum()`, `min()`, `max()` | 返回所有元素的总和、最小值和最大值。 |
| `shift(int n)`, `cshift(int n)` | 返回一个大小相同的新 `valarray`，其中元素被移动了 `n` 个位置。如果 `n < 0`，元素向左移动。对于 `shift()`，移出的元素将被零初始化，而 `cshift()` 执行循环移位。 |
| `apply(func)` | 返回一个新的 `valarray`，其中每个元素都是通过将给定的单元函数应用于当前元素计算得出的。 |

还支持以下非成员函数：

| 操作 | 描述 |
| --- | --- |
| `swap()` | 交换两个 `valarray`。 |
| `begin()`, `end()` | 返回开始和结束迭代器（参见第 3 章和第 4 章）。 |
| `abs()` | 返回包含绝对值的 `valarray`。 |
| `operator+`, `-`, `*`, `/`, `%`, `&`, `|`, `^`, `<<`, `>>`, `&&`, `\|\|` | 将这些二元运算符应用于一个 `valarray` 和一个值，或应用于两个等长 `valarray` 的每个元素。 |
| `operator==`, `!=`, `<`, `<=`, `>`, `>=` | 返回一个 `valarray<bool>`，其中每个元素是比较两个 `valarray` 的元素或比较一个 `valarray` 的元素与一个值的结果。 |

还支持将指数函数（`exp()`、`log()` 和 `log10()`）、幂函数（`pow()` 和 `sqrt()`）、三角函数（`sin()`、`cos()` 等）和双曲函数（`sinh()`、`cosh()` 和 `tanh()`）一次性应用于所有元素。这些非成员函数返回一个包含结果的新 `valarray`。

## std::slice

这表示 `valarray` 的一个切片。`std::slice` 本身不包含或引用任何元素，它只是定义了一个索引序列。这些索引不一定是连续的。它有三个构造函数：`slice(start, size, stride)`、一个等同于 `slice(0,0,0)` 的默认构造函数，以及一个拷贝构造函数。提供了三个 getter 方法：`start()`、`size()` 和 `stride()`。要使用 `slice`，请创建一个切片并将其传递给 `valarray` 的 `operator[]`。这将从 `valarray` 中位置 `start()` 开始，以给定的 `stride()`（步长）选取 `size()` 个元素。如果是在 `const valarray` 上调用，结果是一个包含元素副本的 `valarray`。否则，结果是一个包含元素引用的 `slice_array`。

`slice_array` 支持的操作比 `valarray` 少，但可以使用 `valarray(const slice_array<T>&)` 构造函数将其转换为 `valarray`。`slice_array` 具有以下三个赋值运算符：

```
void operator=(const T& value) const
void operator=(const valarray& arr) const
const slice_array& operator=(const slice_array& arr) const
```

还提供了运算符 `+=`、`-=`、`*=`、`/=`、`%=`、`&=`、`|=`、`^=`、`<<=` 和 `>>=`。这些运算符需要一个与 `slice_array` 所引用的 `valarray` 类型相同的右侧操作数，并将该运算符应用于 `slice_array` 所引用的元素。例如：

![../images/417649_2_En_1_Chapter/417649_2_En_1_Figk_HTML.png](img/417649_2_En_1_Figk_HTML.png)

切片的一个用例是从表示矩阵的 `valarray` 中选择行或列。它们也可以用于实现矩阵算法，例如矩阵乘法。

## std::gslice

`gslice` 代表广义切片。与大小和步长均为单个值不同，`gslice` 的大小和步长分别由一个 `valarray<size_t>` 表示。默认构造函数等价于 `gslice(0, valarray<size_t>(), valarray<size_t>())`，并且也提供了拷贝构造函数。与 `std::slice` 类似，它提供了获取起始索引 `start()`、大小 `size()` 和步长 `stride()` 的方法。与 `slice` 类似，`gslice` 通过传递给 `valarray` 的 `operator[]` 来使用，返回一个包含副本的 `valarray` 或一个包含引用的 `gslice_array`。`gslice_array` 支持与 `slice_array` 类似的一组操作。不同大小和步长如何组合使用，最好通过一个示例来说明：

![../images/417649_2_En_1_Chapter/417649_2_En_1_Figl_HTML.png](img/417649_2_En_1_Figl_HTML.png)

在这个示例中，我们有两个大小和步长值，因此 `gslice` 将创建两个切片。第一个切片具有以下参数：
*   起始索引 = `1`（`gslice` 构造函数的第一个参数）
*   大小 = 2 且步长 = 5（`sizes` 和 `strides` 中的第一个值）
因此，该切片表示的索引为 {1, 6}。接着，会创建两个二级切片，每个索引对应一个。一级切片中的索引被用作这两个二级切片的起始索引。因此，第一个二级切片的参数为：
*   起始索引 = 1（第一个切片 {1, 6} 的第一个索引）
*   大小 = 3 且步长 = 2（`sizes` 和 `strides` 中的第二个值）
第二个二级切片（注意两者具有相同的大小和步长参数）：
*   起始索引 = 6（第一个切片 {1, 6} 的第二个索引）
*   大小 = 3 且步长 = 2（`sizes` 和 `strides` 中的第二个值）
连接起来，二级切片表示的索引为：{1,3,5, 6,8,10}。如果存在第三级（即 `sizes` 和 `strides` 中的第三个值），这些索引将作为六个三级切片的起始索引（所有切片都使用 `sizes` 和 `strides` 中的第三个值）。由于本例中没有第三级，因此直接从 `valarray` 中选择对应的值：{`11`,`33`,`55`, `66`,`88`,`111`}。

## std::mask_array

`valarray` 的 `operator[]` 也接受一个 `valarray<bool>`，类似地返回一个包含副本的 `valarray` 或一个包含引用的 `std::mask_array`。该运算符从 `valarray` 中选择所有在 `valarray<bool>` 对应位置为 `true` 的元素。`mask_array` 支持与 `slice_array` 类似的一组操作。示例如下：

![../images/417649_2_En_1_Chapter/417649_2_En_1_Figm_HTML.png](img/417649_2_En_1_Figm_HTML.png)

## std::indirect_array

最后，`valarray` 的 `operator[]` 也接受一个 `valarray<size_t>`，返回一个包含副本的 `valarray` 或一个包含引用的 `std::indirect_array`。`valarray<size_t>` 指定了应选择的索引。`indirect_array` 同样支持与 `slice_array` 类似的一组操作。示例如下：

![../images/417649_2_En_1_Chapter/417649_2_En_1_Fign_HTML.png](img/417649_2_En_1_Fign_HTML.png)