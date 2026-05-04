# 47. 项目 2：定点数

摘要

项目 2 的任务是实现一个简单的定点数类。该类使用整数类型表示定点数。小数点后的位数是固定常量，即四位。例如，将数字 3.1415 表示为整数 31415，将 3.14 表示为 31400。你必须重载算术、比较和 I/O 运算符，以维持定点数的抽象。

项目 2 的任务是实现一个简单的定点数类。该类使用整数类型表示定点数。小数点后的位数是固定常量，即四位。例如，将数字 3.1415 表示为整数 31415，将 3.14 表示为 31400。你必须重载算术、比较和 I/O 运算符，以维持定点数的抽象。

将类命名为 `fixed`。它应包含以下公有成员：

## value_type

一个类型定义，用于表示底层整数类型，例如 `int` 或 `long`。通过在 `fixed` 类中统一使用 `value_type` 类型定义，你只需更改 `value_type` 的声明，即可轻松在 `int` 和 `long` 之间切换。

## places

一个 `static const int`，等于 4，即小数点后的位数。通过使用命名常量而非硬编码值 4，你可以在未来轻松地将该值更改为 2 或其他值。

## places10

一个 `static const int`，等于 10 ^(`places`) ，即定点数的缩放因子。将内部整数除以 `places10` 即可得到真实值。将一个数乘以 `places10` 即可将其缩放为 `fixed` 对象内部存储的整数。

## `fixed()`

默认构造函数。

## `fixed(value_type integer, value_type fraction)`

一个构造函数，用于从整数部分和小数部分创建定点值。例如，要构造定点值 10.0020，请使用 `fixed{10, 20}`。

如果 `fraction < 0`，则抛出 `std::invalid_argument`。如果 `fraction >= places10`，则构造函数应丢弃右侧的数字，并对结果进行舍入。例如，`fixed{3, 14159} == fixed{3, 1416}` 且 `fixed{31, 415926} == fixed{31, 4159}`。

## `fixed(double val)`

一个构造函数，用于从浮点数创建定点值。对小数部分进行舍入并丢弃多余的位数。因此，`fixed{12.3456789} == fixed{12, 3456789} == fixed{12, 3457}`。

实现算术运算符、算术赋值运算符、比较运算符和 I/O 运算符。无需考虑溢出问题。在读取定点数时，请尽力检查错误。务必处理没有小数点的整数（`42`）以及小数位数过多的值（`3.14159`）。

实现一个成员函数，用于将定点值转换为 `std::string`。

## `to_string()`

将值转换为字符串表示形式；例如，3.1416 变为 `"3.1416"`，-21 变为 `"-21.0000"`。

转换为整数意味着丢弃信息。为了向用户明确说明这一点，请将该函数命名为 `round()`，以强调定点值必须经过舍入才能成为整数。

## `round()`

四舍五入到最接近的整数。如果小数部分恰好为 5000，则舍入到最接近的偶数（银行家舍入法）。务必处理负数和正数。

其他有用的成员函数允许你访问原始值（便于调试、实现额外操作等）或定点值的各个部分：整数部分和小数部分。

## `integer()`

仅返回整数部分，不包含小数部分。



## `fraction()`

仅返回小数部分，不包含整数部分。小数部分始终在 [`0`, `places10`] 范围内。

请务必编写一个带有 `#include` 守卫的头文件（`fixed.hpp`）。另外编写一个独立的实现文件（`fixed.cpp`）。决定哪些成员函数应为内联函数（如果有的话），并确保所有内联函数都在 `fixed.hpp` 中定义，而不是在 `fixed.cpp` 中。完成后，仔细检查你的解决方案并运行一些测试，将你的结果与我的结果进行比较，你可以从本书的网站上下载我的结果。

如果你需要帮助测试代码，请尝试将你的 `fixed.cpp` 文件与清单 47-1 中的测试程序链接。该测试程序使用了在 `test.hpp` 中声明的 `test` 和 `test_equal` 函数。具体细节超出了本书的范围。只需使用一个布尔参数调用 `test`。如果参数为真，则测试通过。否则，测试失败，`test` 会打印一条消息。`test_equal` 函数接受两个参数，如果它们不相等，则打印一条消息。因此，如果程序没有输出，则所有测试均通过。

清单 47-1. 测试 `fixed` 类

`#include <iostream>`

`#include <sstream>`

`#include <stdexcept>`

`#include "test.hpp"`

`#include "fixed.hpp"`

`int main()`

`{`

`fixed f1{};`

`test_equal(f1.value(), 0);`

`fixed f2{1};`

`test_equal(f2.value(), 10000);`

`fixed f3{3, 14162};`

`test_equal(f3.value(), 31416);`

`fixed f4{2, 14159265};`

`test_equal(f4.value(), 21416);`

`test_equal(f2 + f4, f1 + f3);`

`test(f2 + f4 <= f1 + f3);`

`test(f2 + f4 >= f1 + f3);`

`test(f1 < f2);`

`test(f1 <= f2);`

`test(f1 != f2);`

`test(f2 > f1);`

`test(f2 >= f1);`

`test(f2 != f1);`

`test_equal(f2 + f4, f3 - f1);`

`test_equal(f2 * f3, f3);`

`test_equal(f3 / f2, f3);`

`f4 += f2;`

`test_equal(f3, f4);`

`f4 -= f1;`

`test_equal(f3, f4);`

`f4 *= f2;`

`test_equal(f3, f4);`

`f4 /= f2;`

`test_equal(f3, f4);`

`test_equal(-f4, f1 - f4);`

`test_equal(-(-f4), f4);`

`--f4;`

`test_equal(f4 + 1, f3);`

`f4--;`

`test_equal(f4 + 2, f3);`

`++f4;`

`test_equal(f4 + 1, f3);`

`f4++;`

`test_equal(f4, f3);`

`++f3;`

`test_equal(++f4, f3);`

`test_equal(f4--, f3);`

`test_equal(f4++, --f3);`

`test_equal(--f4, f3);`

`test_equal(f4 / f3, f2);`

`test_equal(f4 - f3, f1);`

`test_equal(f4.to_string(), "3.1416");`

`test_equal(f4.integer(), 3);`

`f4 += fixed{0,4584};`

`test_equal(f4, 3.6);`

`test_equal(f4.integer(), 3);`

`test_equal(f4.round(), 4);`

`test_equal(f3.integer(), 3);`

`test_equal((-f3).integer(), -3);`

`test_equal(f3.fraction(), 1416);`

`test_equal((-f3).fraction(), 1416);`

`test_equal(fixed{7,4999}.round(), 7);`

`test_equal(fixed{7,5000}.round(), 8);`

`test_equal(fixed{7,5001}.round(), 8);`

`test_equal(fixed{7,4999}.round(), 7);`

`test_equal(fixed{8,5000}.round(), 8);`

`test_equal(fixed{8,5001}.round(), 9);`

`test_equal(fixed{123,2345500}, fixed(123,2346));`

`test_equal(fixed{123,2345501}, fixed(123,2346));`

`test_equal(fixed{123,2345499}, fixed(123,2345));`

`test_equal(fixed{123,2346500}, fixed(123,2346));`

`test_equal(fixed{123,2346501}, fixed(123,2347));`

`test_equal(fixed{123,2346499}, fixed(123,2346));`

`test_equal(fixed{123,2346400}, fixed(123,2346));`

`test_equal(fixed{123,2346600}, fixed(123,2347));`

`test_equal(fixed{-7,4999}.round(), -7);`

`test_equal(fixed{-7,5000}.round(), -8);`

`test_equal(fixed{-7,5001}.round(), -8);`

`test_equal(fixed{-7,4999}.round(), -7);`

`test_equal(fixed{-8,5000}.round(), -8);`

`test_equal(fixed{-8,5001}.round(), -9);`

`test_equal(fixed{-3.14159265}.value(), -31416);`

`test_equal(fixed{123,456789}.value(), 1234568);`

`test_equal(fixed{123,4}.value(), 1230004);`

`test_equal(fixed{-10,1111}.value(), -101111);`

`std::ostringstream out{};`

`out << f3 << " 3.14159265 " << fixed(-10,12) << " 3 421.4 end";`

`fixed f5{};`

`std::istringstream in{out.str()};`

`test(in >> f5);`

`test_equal(f5, f3);`

`test(in >> f5);`

`test_equal(f5, f3);`

`test(in >> f5);`

`test_equal(f5.value(), -100012);`

`test(in >> f5);`

`test_equal(f5.value(), 30000);`

`test(in >> f5);`

`test_equal(f5.value(), 4214000);`

`test(not (in >> f5));`

`test_equal(fixed{31.4159265}, fixed{31, 4159});`

`test_equal(fixed{31.41595}, fixed{31, 4160});`

`bool okay{false};`

`try {`

`fixed f6{1, -1};`

`} catch (std::invalid_argument const& ex) {`

`okay = true;`

`} catch (...) {`

`}`

`test(okay);`

`}`

如果你需要提示，我实现 `fixed` 的方式是存储一个整数，并在从右数 `places10` 的位置隐式放置一个小数点。因此，我将值 1 存储为 10000。加法和减法很简单。进行乘法或除法时，你需要对结果进行缩放。（更好的做法是在乘法之前对操作数进行缩放，这可以避免一些溢出情况，但需要注意不要丢失精度）。

