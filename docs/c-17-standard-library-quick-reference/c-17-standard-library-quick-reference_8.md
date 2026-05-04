# 8. 诊断

## 断言 `<cassert>`

断言是在代码中特定点预期为 `true` 的布尔表达式。`<cassert>` 的 `assert` 宏定义类似于：

```
#ifdef NDEBUG
#define assert(_)
#else
#define assert(CONDITION) \
if (!(CONDITION)) { print_msg(__FILE__, __LINE__, ...); std::abort(); }
#endif
```

如果断言失败，诊断消息会写入标准错误输出，并调用 `std::abort()`，该函数会终止应用程序而不执行任何清理。诊断消息通常包含文件名、行号以及触发断言的表达式。在调试应用程序时，某些 IDE 允许您在断言失败时选择继续执行。通常的做法是将断言用作调试辅助工具，并在构建应用程序的发布版本时定义 `NDEBUG`，从而将 `assert` 转换为空操作。

断言通常用于检查不变量，例如循环不变量、函数的前置条件和后置条件等。一个例子是参数验证：

![../images/417649_2_En_8_Chapter/417649_2_En_8_Figa_HTML.png](img/417649_2_En_8_Figa_HTML.png)

该程序的一个可能输出是：

```
Assertion failed: msg != nullptr, file d:\Test\Test.cpp, line 13
```

### 警告

确保您提供给 `assert()` 的条件没有任何程序正确执行所需的副作用，因为如果定义了 `NDEBUG`（例如，对于发布版本），该表达式将不会被求值。



## 异常 `<exception>, <stdexcept>`

`std::exception` 定义于 `<exception>` 中，其本身并非设计用于直接抛出，而是作为标准库定义的所有异常的基类，也可作为自定义异常的基类。图 8-1 概述了所有标准异常。

`exception` 对象可被复制，并提供一个 `what()` 方法，该方法返回错误的字符串表示。此函数是虚函数，应被重写。返回类型为 `const char*`，但未指定字符编码（例如，可使用编码为 UTF-8 的 Unicode 字符串；参见第 6 章）。

定义于 `<stdexcept>` 中的异常是唯一旨在由应用程序代码抛出的标准异常。通常，`logic_error` 表示程序逻辑中可避免的错误，而 `runtime_error` 则由程序范围之外、较难预测的事件引起。`logic_error`、`runtime_error` 及其大多数子类在构造时必须传入一个 `std::string` 或 `const char*` 指针，该指针随后将由 `what()` 返回。因此，从这些类派生时，无需进一步重写 `what()`。

![../images/417649_2_En_8_Chapter/417649_2_En_8_Fig1_HTML.png](img/417649_2_En_8_Fig1_HTML.png)

图 8-1.

C++ 标准库异常层次结构

## 异常指针 `<exception>`

`<exception>` 头文件提供了 `std::exception_ptr`，这是一种未指定具体实现的、类似指针的类型，用于存储和传递捕获到的异常，即使不知道具体的异常类型也可以使用。实际上，`exception_ptr` 可以指向任何类型的值，而不仅仅是 `std::exception`。它同样可以指向自定义异常类、整数、字符串等。只要至少有一个 `exception_ptr` 仍引用该值，任何被指向的值都会保持有效（即，可能使用引用计数的智能指针来实现 `exception_ptr`）。

`<exception>` 中定义了几个用于处理异常指针的函数：

*   当在 `catch()` 块内部（直接或间接，例如 `catch()` 块可能调用辅助函数来处理异常）调用时，创建并返回一个指向当前正在处理的异常的 `exception_ptr`（请记住：这可以是任何类型）。如果在没有处理异常时调用，返回的 `exception_ptr` 指向空值。

```
exception_ptr std::current_exception() noexcept
```

```
template
exception_ptr std::make_exception_ptr(T t) noexcept
```

创建并返回一个指向 `t` 副本的 `exception_ptr`。

*   重新抛出给定 `exception_ptr` 所指向的异常。这是获取 `exception_ptr` 所指向对象的唯一方法。`exception_ptr` 不能被解引用，也没有 getter 函数。

```
[[noreturn]] void std::rethrow_exception(exception_ptr e)
```

一旦创建，`exception_ptr` 可以被复制、比较，特别是可以与 `nullptr` 进行赋值和比较。这使得它们对于存储和传递异常，以及稍后测试是否发生了异常非常有用。为此，`exception_ptr` 也可以转换为布尔值：如果指向一个异常则为 `true`，如果是空指针则为 `false`。默认构造的实例等同于 `nullptr`。

异常指针可用于，例如，将异常从工作线程传递到主线程（请注意，这本质上就是上一章讨论的 `<future>` 工具隐式为你所做的）：

![../images/417649_2_En_8_Chapter/417649_2_En_8_Figb_HTML.png](img/417649_2_En_8_Figb_HTML.png)

## 嵌套异常 `<exception>`

`<exception>` 头文件还提供了处理*嵌套异常*的工具。它们允许你将捕获到的异常包装到另一个异常中，例如，为其增加额外的上下文信息，或将其转换为更适合你应用程序的异常。`std::nested_exception` 是一个可复制的 mixin^(²⁵) 类，其默认构造函数会捕获 `current_exception()` 并存储它。这个嵌套异常可以通过 `nested_ptr()` 作为 `exception_ptr` 检索，或者通过调用 `rethrow_nested()` 重新抛出它。但请注意：如果在没有存储任何异常的情况下调用 `rethrow_nested()`，则会调用 `std::terminate()`。因此，通常建议不要直接使用 `nested_exception`，而是使用以下辅助函数：

*   抛出一个未定义的类型，该类型同时继承自 `std::nested_exception` 和 `T`（去除引用限定符），可以使用常规的 `catch (const T&)` 表达式来处理，完全忽略嵌套异常。然而，由于它也是 `std::nested_exception`，它也包含了 `std::current_exception()` 的结果，可以选择性地检索和处理该结果。

```
template [[noreturn]] void std::throw_with_nested(T&& t)
```

*   如果 `t` 派生自 `nested_exception`，则在其上调用 `rethrow_nested()`，否则什么也不做。

```
template void std::rethrow_if_nested(const T& t)
```

以下示例演示了嵌套异常：

```
void execute_helper() {
throw std::range_error("execute_helper() 中的范围错误");
}
void execute() {
try { execute_helper(); }
catch (...) {
std::throw_with_nested(std::runtime_error("在 execute() 中捕获"));
}
}
void print(const std::exception& exc) {
std::cout << "异常: " << exc.what() << std::endl;
try { std::rethrow_if_nested(exc); }
catch (const std::exception& e) {
std::cout << "   嵌套 ";
print(e);
}
}
int main() {
try { execute(); }
catch (const std::exception& e) { print(e); }
}
```

这段代码的输出如下：

```
异常: 在 execute() 中捕获
嵌套 异常: execute_helper() 中的范围错误
```



## 系统错误 `<system_error>`

来自操作系统或其他底层 API 的错误称为*系统错误*。这些错误由 `<system_error>` 头文件中定义的类和函数处理：

表 8-1.

可用的错误类别函数及对应的错误条件和错误代码枚举类

| 单例函数 | 错误条件 | 错误代码 | 头文件 |
| --- | --- | --- | --- |
| `generic_category()` | `std::errc` |   | `<system_error>` |
| `system_category()` |   |   | `<system_error>` |
| `iostream_category()` |   | `std::io_errc` | `<ios>` |
| `future_category()` |   | `std::future_errc` | `<future>` |

*   `error_code`：通常封装一个平台特定的错误代码（一个 `int`），尽管对于某些类别，错误代码由标准定义（参见表 8-1）。

*   `error_condition`：封装一个可移植的、平台无关的错误条件（一个 `int`）。枚举类 `std::errc` 列出了内置的条件。它们对应于标准的 POSIX 错误代码，这些代码也在 `<cerrno>` 中定义为宏。请参见本章末尾的表 8-2。

*   `error_category`：特定错误类别的基类。错误代码和条件属于某个类别。特定的类别单例对象负责在两种编号之间进行转换。

*   `system_error`：一个异常类（参见图 8-1），带有一个额外的 `code()` 方法，该方法返回一个 `error_code`。

除了数值之外，`error_code` 和 `error_condition` 对象都持有对其 `error_category` 的引用。在一个类别内，编号是唯一的，但相同的编号可能被不同的类别使用。

虽然这一切看起来相当复杂，但它们的主要用途却相当直接。例如，要将给定的错误代码（比如从捕获的 `system_error` 异常中获取的代码）与错误条件或代码进行比较，只需使用 `==` 和 `!=` 运算符即可。例如：

```
if (systemError.code() == std::errc::argument_out_of_domain)
...
```

### 注意

使用 `std::ios_base::failure`（第 5 章）和 `future_error`（第 7 章）的方式类似。它们也有一个返回 `error_code` 的 `code()` 方法，可以使用 `==` 和 `!=` 与已知的代码值进行比较（参见表 8-1）。

### std::error_category

不同的 `std::error_category` 实例被实现为单例，也就是说，每个类别只有一个全局的、不可复制的实例。存在一些预定义的类别，可以从表 8-1 中列出的全局函数获取。

一个 `std::error_category` 具有以下方法：

| 方法 | 描述 |
| --- | --- |
| `const  char*  name()` | 返回该类别的名称。 |
| `string  message(int)` | 返回给定错误条件值的解释性 `string`。 |
| `error_condition``default_error_condition(int)` | 将给定的错误代码值转换为可移植的 `error_condition`。 |
| `bool equivalent(int,  error_condition&)``bool equivalent(error_code&,  int)` | 将错误代码（以 `int` 或 `error_code` 形式给出）与可移植条件（以 `error_condition` 或 `int` 形式给出）进行比较。不过，使用前面展示的 `==` 和 `!=` 运算符会更简单。 |

### std::error_code

`std::error_code` 封装了一个错误代码值和一个 `error_category`。它有三个构造函数：

*   默认构造函数将错误代码设置为 `0`（这通常表示“无错误”），并将其与 `system_category` 关联。
*   一个接受错误代码 `int` 和一个 `error_category` 的构造函数。
*   一个通过调用 `std::make_error_code(e)` 从*错误代码枚举值* `e` 构造 `error_code` 的构造函数。参数类型必须是*错误代码枚举类型*，即 `std::is_error_code_enum` 类型特征值为 `true` 的枚举类型（关于类型特征，请参见第 2 章）。这也会自动设置正确的类别。标准类别的枚举类如表 8-1 所示。

要抛出你自己的 `std::system_error`，你必须提供一个 `error_code`，该 `error_code` 可以使用其构造函数之一或 `make_error_code()` 创建。例如：

![../images/417649_2_En_8_Chapter/417649_2_En_8_Figc_HTML.png](img/417649_2_En_8_Figc_HTML.png)

`std::error_code` 提供以下方法：

| 方法 | 描述 |
| --- | --- |
| `assign(int,  error_category&)` | 将给定的错误代码和类别赋值给此 `error_code` |
| `operator=()` | 使用 `std::make_error_code()` 将给定的错误代码枚举值赋值给此 `error_code` |
| `clear()` | 将错误代码设置为 0，并将类别设置为 `system_category`，以表示无错误 |
| `int value()``error_category& category()` | 返回错误值/关联的类别 |
| `error_condition``default_error_condition()` | 调用 `category().default_error_condition(value())`，返回相应的可移植错误条件 |
| `string message()` | 调用 `category().message(value())` |
| `operator bool()` | 如果错误代码不为 0，则返回 `true` |

### std::error_condition

`std::error_condition` 类封装了一个可移植的条件代码和关联的错误类别。该类具有与 `error_code` 类似的一组构造函数和方法，但有以下区别：

*   它没有 `default_error_condition()` 方法。
*   使用错误*条件*枚举而不是错误*代码*枚举，即那些 `is_error_condition_enum` 类型特征值为 `true` 的枚举类型。
*   使用 `std::make_error_code()` 的成员改为使用 `std::make_error_condition()`。

## C 错误编号 `<cerrno>`

`<cerrno>` 头文件定义了 `errno`，这是一个展开为等同于 `int&` 值的宏。函数可以设置 `errno` 的值为特定的错误值以指示错误。每个执行线程都提供独立的 `errno`。对于 C 头文件中的函数，设置 `errno` 非常常见。C++ 库在失败时大多会抛出异常，尽管有些也会设置 `errno`（例如，`std::string` 到数值的转换）。表 8-2 列出了 `<cerrno>` 定义的带有默认 POSIX 错误编号的宏。

如果你想使用 `errno` 来检测那些使用 `errno` 报告错误的函数中的错误，那么你必须确保在调用函数之前将 `errno` 设置为 `0`，如下例所示（需要 `<cmath>`）^(²⁶)：

![../images/417649_2_En_8_Chapter/417649_2_En_8_Figd_HTML.png](img/417649_2_En_8_Figd_HTML.png)

输出取决于你的平台，但可能类似于以下内容：

```
Error: result out of range
```

为完整起见，我们展示了将当前 `errno` 值转换为错误字符串的两种替代方法。它们分别使用 `<cstring>` 中的 `strerror()`（注意：此函数不是线程安全的！）和 `<cstdio>` 中的 `std::perror()`。以下两行打印的消息与前面的代码类似：

![../images/417649_2_En_8_Chapter/417649_2_En_8_Fige_HTML.png](img/417649_2_En_8_Fige_HTML.png)

## 失败处理 `<exception>`



### std::uncaught_exceptions() ![../images/417649_2_En_8_Chapter/417649_2_En_8_Figf_HTML.gif](img/417649_2_En_8_Figf_HTML.gif)

你可以使用 `uncaught_exceptions()` 来判断当前是否有一个或多个异常正在传播且尚未被捕获——换句话说，就是检测栈展开是否正在进行。它返回尚未被捕获的已抛出异常的数量。

此函数的主要用途是判断一个栈上分配对象的析构函数是否因栈展开而被执行。为此，你应在初始化期间将 `uncaught_exceptions()` 的结果存储到其成员变量中。然后在析构函数中再次调用 `uncaught_exceptions()`，并将结果与该成员进行比较。示例如下：

```
class Guard {
const int exception_count = std::uncaught_exceptions();
public:
~Guard() {
std::cout << (exception_count == std::uncaught_exceptions()
? "~Guard() invoked normally\n"
: "~Guard() invoked during stack unwinding\n");
}
};
```

这种模式可用于所谓的*作用域守卫*，它们会在析构函数中有条件地执行某段代码。例如，当同一作用域中抛出异常时，回滚一个失败（且可能未完成）的操作。或者类似地，仅在未发生异常时提交一个操作。

### 注意

`uncaught_exception()` 函数（注意是单数而非复数）返回一个布尔值：如果已抛出但尚未捕获的异常存在，则返回 `true`，否则返回 `false`。该函数在 C++17 中已被弃用，转而推荐使用 `uncaught_exceptions()`，因为通常没有理由或安全的方式使用前者。

### std::terminate()

如果异常处理因任何原因失败，例如抛出了异常但从未被捕获，那么运行时会调用 `std::terminate()`，该函数会调用所谓的*终止处理函数*。默认的终止处理函数会调用 `std::abort()`，后者会直接中止应用程序而不执行任何进一步的清理。当前的终止处理函数通过 `<exception>` 中的以下函数进行管理，其中 `std::terminate_handler` 是一个函数指针类型，必须指向一个无参数且返回 `void` 的函数：

```
std::terminate_handler std::set_terminate(std::terminate_handler) noexcept
std::terminate_handler std::get_terminate() noexcept
```

自定义终止处理函数的一个用例是在调用 `std::terminate()` 时自动生成进程转储文件。拥有可供分析的转储文件，对于追踪导致进程调用 `terminate()` 的 bug 大有裨益。任何专业应用程序都应考虑设置此功能。

表 8-2.

`std::errc` 错误条件值及对应的 `<cerrno>` 宏

| **std::errc** 枚举值 | **<cerrno>** 宏 |
| --- | --- |
| `address_family_not_supported` | `EAFNOSUPPORT` |
| `address_in_use` | `EADDRINUSE` |
| `address_not_available` | `EADDRNOTAVAIL` |
| `already_connected` | `EISCONN` |
| `argument_list_too_long` | `E2BIG` |
| `argument_out_of_domain` | `EDOM` |
| `bad_address` | `EFAULT` |
| `bad_file_descriptor` | `EBADF` |
| `bad_message` | `EBADMSG` |
| `broken_pipe` | `EPIPE` |
| `connection_aborted` | `ECONNABORTED` |
| `connection_already_in_progress` | `EALREADY` |
| `connection_refused` | `ECONNREFUSED` |
| `connection_reset` | `ECONNRESET` |
| `cross_device_link` | `EXDEV` |
| `destination_address_required` | `EDESTADDRREQ` |
| `device_or_resource_busy` | `EBUSY` |
| `directory_not_empty` | `ENOTEMPTY` |
| `executable_format_error` | `ENOEXEC` |
| `file_exists` | `EEXIST` |
| `file_too_large` | `EFBIG` |
| `filename_too_long` | `ENAMETOOLONG` |
| `function_not_supported` | `ENOSYS` |
| `host_unreachable` | `EHOSTUNREACH` |
| `identifier_removed` | `EIDRM` |
| `illegal_byte_sequence` | `EILSEQ` |
| `inappropriate_io_control_operation` | `ENOTTY` |
| `interrupted` | `EINTR` |
| `invalid_argument` | `EINVAL` |
| `invalid_seek` | `ESPIPE` |
| `io_error` | `EIO` |
| `is_a_directory` | `EISDIR` |
| `message_size` | `EMSGSIZE` |
| `network_down` | `ENETDOWN` |
| `network_reset` | `ENETRESET` |
| `network_unreachable` | `ENETUNREACH` |
| `no_buffer_space` | `ENOBUFS` |
| `no_child_process` | `ECHILD` |
| `no_link` | `ENOLINK` |
| `no_lock_available` | `ENOLOCK` |
| `no_message` | `ENOMSG` |
| `no_message_available` | `ENODATA` |
| `no_protocol_option` | `ENOPROTOOPT` |
| `no_space_on_device` | `ENOSPC` |
| `no_stream_resources` | `ENOSR` |
| `no_such_device` | `ENODEV` |
| `no_such_device_or_address` | `ENXIO` |
| `no_such_file_or_directory` | `ENOENT` |
| `no_such_process` | `ESRCH` |
| `not_a_directory` | `ENOTDIR` |
| `not_a_socket` | `ENOTSOCK` |
| `not_a_stream` | `ENOSTR` |
| `not_connected` | `ENOTCONN` |
| `not_enough_memory` | `ENOMEM` |
| `not_supported` | `ENOTSUP` |
| `operation_canceled` | `ECANCELED` |
| `operation_in_progress` | `EINPROGRESS` |
| `operation_not_permitted` | `EPERM` |
| `operation_not_supported` | `EOPNOTSUPP` |
| `operation_would_block` | `EWOULDBLOCK` |
| `owner_dead` | `EOWNERDEAD` |
| `permission_denied` | `EACCES` |
| `protocol_error` | `EPROTO` |
| `protocol_not_supported` | `EPROTONOSUPPORT` |
| `read_only_file_system` | `EROFS` |
| `resource_deadlock_would_occur` | `EDEADLK` |
| `resource_unavailable_try_again` | `EAGAIN` |
| `result_out_of_range` | `ERANGE` |
| `state_not_recoverable` | `ENOTRECOVERABLE` |
| `stream_timeout` | `ETIME` |
| `text_file_busy` | `ETXTBSY` |
| `timed_out` | `ETIMEDOUT` |
| `too_many_files_open` | `EMFILE` |
| `too_many_files_open_in_system` | `ENFILE` |
| `too_many_links` | `EMLINK` |
| `too_many_symbolic_link_levels` | `ELOOP` |
| `value_too_large` | `EOVERFLOW` |
| `wrong_protocol_type` | `EPROTOTYPE` |

脚注 1   2

### 索引

### 索引

`_1` , `_2` 等 `"C"` 语言环境 `<<` `>>`

### A

`abs()` `absolute()` 绝对路径 `accumulate()` `acos()` `acosh()` 活跃线程 `add_const` `add_cv` `add_lvalue_reference` `add_pointer` `addressof` `add_rvalue_reference` `add_volatile` `adjacent_difference()` `adjacent_find()` `adjustfield` `adopt_lock` `advance()` 聚合体 `<algorithm>` 别名（`shared_ptr`） `alignment_of` `allocate_shared` 分配器 `all_of()` `any` `any_cast()` `any_of()` `app` 追加 `apply()` 实参依赖查找（ADL） 算术类型属性 `array` ASCII `as_const` `asctime()` 如同规则 `asin()` `asinh()` 断言 关联容器 有序 无序 `assoc_laguerre()` `assoc_legendre()` `async()` 异步编程，另请参见另请参见期物 `atan()` `atan2()` `atanh()` `ate` `<atomic>` `atomic_flag` `atomic_signal_fence()` `atomic_thread_fence()` 原子变量 `compare_exchange()` 构造 `exchange()` 整型和指针类型 `lock_free()` 非成员函数 特化 `store()` 和 `load()` 同步 `auto_format` `auto_ptr` `available` 可用磁盘空间

### B

`back_inserter()` `back_insert_iterator` `bad_alloc` `bad_any_cast` `bad_array_new_length` `badbit` `bad_cast` `bad_exception` `bad_function_call` `bad_optional_access` `bad_typeid` `bad_variant_access` `bad_weak_ptr` `basefield` `basic_string` `basic_string_view` `begin()` `bernoulli_distribution` 贝塞尔函数 `beta()` 双向迭代器 `bidirectional_iterator_tag` `binary` `binary_function` `binary_search()` `bind()` `bind1st()` `bind2nd()` 绑定函数参数 `binomial_distribution` `bit_and` `bit_not` `bit_or` `bitset` `bit_xor` `boolalpha` `bool_constant` `boyer_moore_horspool_searcher` `boyer_moore_searcher` `byte`



### C

`call_once()` `canonical()` 容量 CAS 操作 `<cassert>` `cauchy_distribution` `cbegin()` `cbrt()` `<cctype>` `ceil()` `cend()` `cerr` `<cerrno>` C 错误编号 字符类 字符分类 字符编码转换 字符编码 `<charconv>` `chars_format` `char16_t` `char32_t` `chi_squared_distribution` `<chrono>` `chrono_literals` `cin` `clamp()` `classic()` `<clocale>` C 语言环境 `clock()` 时钟 `CLOCKS_PER_SEC` `clock_t` `clog` `cmatch` `<cmath>` `codecvt` `codecvt_byname` `codecvt_utf8` `codecvt_utf16` `codecvt_utf8_utf16` `collate` `common_type` 比较并交换 `comp_ellint_1()` `comp_ellint_2()` `<complex>` `complex_literals` 复数 拼接 `conditional` `condition_variable` `condition_variable_any` 条件变量 异常 通知 同步 超时 等待 `conjunction` `constexpr if` 容器适配器 容器 `copy()` `copy_backward()` `copyfmt_event` `copy_if()` `copy_n()` `copy_options` `copysign()` `copy_symlink()` `copy_symlinks` `cos()` `cosh()` `count()` `count_if()` `cout` `crbegin()` `create_directories()` `create_directory()` `create_directory_symlink()` `create_hard_link()` `create_hard_links` `create_symlink()` `create_symlinks` `cref()` `crend()` 临界区，另请参见另请参见 互斥锁 `<cstdint>` `<cstdio>` C 风格日期和时间工具 `csub_match` `ctime()` `ctype` 累积和 货币符号 `current_exception()` `current_path()` 当前线程 `<cwctype>` `cyl_bessel_i()` `cyl_bessel_j()` `cyl_bessel_k()` `cyl_neuman()`

### D

`data()`（非成员函数）数据竞争 日期格式化 日期工具 死锁 `dec` `decay` 十进制分隔符 `declval()` `defaultfloat` `default_random_engine` `default_searcher` `defer_lock` `deque` `destroy()` `destroy_at()` `destroy_n()` 差值 `difftime()` 数字分组 目录 `directories_only` `directory_entry` `directory_iterator` 目录列表 `directory_options` 目录分隔符 `discard_block_engine` `discrete_distribution` `disjunction` 磁盘空间 `distance()` 分布 另请参见随机数分布 `div()` `divides` `domain_error` 点积 双重检查锁定 双端队列 双向链表 `duration` `duration_cast()`

### E

ECMAScript 语法 另请参见正则表达式 `ellint_1()` `ellint_2()` 安放 `empty()`（非成员函数）`enable_if` `enable_shared_from_this` `end()` `endl` `ends` `eofbit` 纪元 极小量 `equal()` `equal_range()` `equal_to` `equivalent()` `erase_event` `erf()` , `erfc()` `errc` `errno` `error_category` `error_code` `error_condition` 误差函数 异常指针 `exception_ptr` 异常 异常类层次结构 `exchange()` `exclusive_scan()` `execution` 命名空间 `exists()` `exp()` `exp2()` `expint()` `expm1()` `exponential_distribution` 扩展名 另请参见文件扩展名 `extent` `extreme_value_distribution`

### F

`fabs()` , `fabsf()` , `fabsl()` 面，另请参见另请参见本地化 `failbit` `failure` 伪共享 `false_type` `fdim()` 栅栏 文件扩展名 文件链接 文件权限 文件 `file_size()` `file_status` 文件流 `<filesystem>` `filesystem_error` 文件类型 `fill()` 填充字符 `fill_n()` `find()` `find_end()` `find_first_of()` `find_if()` `find_if_not()` 即发即弃 先进先出 `fisher_f_distribution` `fixed` 定宽整数类型 `floatfield` 浮点数 极小量 无穷大 非数 `floor()` `flush` `fma()` `fmax()` `fmin()` `fmod()` `fmtflags` 折叠 `follow_directory_symlink` `for_each()` `for_each_n()` 格式化 另请参见 `to_string()` , `to_chars()` , `printf()` , 正则表达式, 和流 I/O 日期 货币 数值 时间 `forward()` `forward_as_tuple()` 转发引用 前向迭代器 `forward_iterator_tag` `forward_list` `fpclassify()` `FP_INFINITE` `FP_NAN` `FP_NORMAL` `fpos` `fprintf()` `FP_SUBNORMAL` `FP_ZERO` `free` 空闲空间 `frexp()` `from_chars()` `front_inserter()` `front_insert_iterator` `fscanf()` `<fstream>` `function` `<functional>` 类成员函数对象 函数对象 `<future>` `future_errc` `future_error` 期物 异常 提供者 `async()` 打包任务 承诺 共享状态 同步

### G

`gamma_distribution` Gamma 函数 `gcd()` `generate()` `generate_canonical` `generate_n()` 通用函数包装器 `generic_format` `geometric_distribution` `get_default_resource()` `get_if() (variant)` `getline()` `get_money()` `get_terminate()` `get_time()` `get() (tuple)` `get() (variant)` `global()` `gmtime()` `goodbit` 语法 `printf()` 正则表达式 `scanf()` 时间和日期格式化 `greater` `greater_equal` `gslice`

### H

`hard_link_count()` `hardware_concurrency()` `hardware_constructive_interference_size` `hardware_destructive_interference_size` `has_facet()` `hash` 哈希函数 哈希映射 `has_unique_object_respresentations` 头文件 `<algorithm>` `<any>` `<array>` `<atomic>` `<bitset>` `<cassert>` `<cctype>` `<cerrno>` `<charconv>` `<chrono>` `<clocale>` `<cmath>` `<codecvt>` `<complex>` `<condition_variable>` `<cstdint>` `<cstdio>` `<ctime>` `<cwctype>` `<deque>` `<exception>` `<filesystem>` `<forward_list>` `<fstream>` `<functional>` `<future>` `<initializer_list>` `<iomanip>` `<ios>` `<iosfwd>` `<iostream>` `<istream>` `<iterator>` `<limits>` `<list>` `<locale>` `<map>` `<memory>` `<memory_resource>` `<mutex>` `<numeric>` `<optional>` `<ostream>` `<queue>` `<random>` `<ratio>` `<regex>` `<scoped_allocator>` `<set>` `<shared_mutex>` `<sstream>` `<stack>` `<stdexcept>` `<streambuf>` `<string>` `<string_view>` `<system_error>` `<thread>` `<tuple>` `<typeindex>` `<typeinfo>` `<type_traits>` `<unordered_map>` `<unordered_set>` `<utility>` `<valarray>` `variant` `<vector>` 堆 `hermite()` `hex` `hexfloat` `high_resolution_clock` 提示 `holds_alternative()` `hypot()`



### I, J

`ifstream` `ilogb()` `imbue_event` `in` `includes()` `inclusive_scan()` `independent_bits_engine` `indirect_array` 无穷大 `<initializer_list>` 初始化列表构造函数 `inner_product()` `in_place_index` , `in_place_index_t` `inplace_merge()` `in_place_type` , `in_place_type_t` 输入迭代器 `input_iterator_tag` 输入流 参见流 I/O `inserter()` `insert_iterator` `integral_constant` 整数类型 `int_fastX_t` `int_leastX_t` `internal` 国际化 参见本地化 交集 `intmax_t` `intptr_t` `intX_t` `invalid_argument` `invoke` `invoke_result` I/O 参见流 I/O `<iomanip>` I/O 操纵器 参见流 I/O I18n 参见本地化 `<ios>` `ios_base` `<iosfwd>` `iostate` `iostream` `iota()` `is_abstract` `is_aggregate` `is_alnum()` `is_alpha()` `is_arithmetic` `is_array` `is_assignable` `is_base_of` `is_blank()` `is_block_file()` `is_character_file()` `is_class` `is_cntrl()` `is_const` `is_constructible` `is_convertible` `is_copy_assignable` `is_copy_constructible` `is_default_constructible` `is_destructible` `is_digit()` `is_directory()` `is_empty` `is_enum` `is_error_code_enum` `is_error_condition_enum` `is_execution_policy_v` `is_fifo()` `is_final` `isfinite()` `is_floating_point` `is_function` `is_fundamental` `is_graph()` `isgreater()` `isgreaterequal()` `is_heap()` `is_heap_until()` `isinf()` `is_integral` `is_invocable` `is_invocable_r` `isless()` `islessequal()` `islessgreater()` `is_literal_type` `is_lower()` `is_lvalue_reference` `is_member_function_pointer` `is_member_object_pointer` `is_member_pointer` `is_move_assignable` `is_move_constructible` `isnan()` `isnormal()` `is_null_pointer` `is_object` `is_other()` `is_partitioned()` `is_permutation()` `is_pod` `is_pointer` `is_polymorphic` `is_print()` `is_punct()` `is_reference` `is_regular_file()` `is_rvalue_reference` `is_same` `is_scalar` `is_signed` `is_socket()` `is_sorted()` `is_sorted_until()` `is_space()` `is_standard_layout` `is_swappable` , `is_swappable_with` `is_symlink()` `<istream>` `istream_iterator` `istringstream` `is_trivial` `is_trivially_copyable` `is_union` `isunordered()` `is_unsigned` `is_upper()` `is_void` `is_volatile` `is_walnum()` `is_walpha()` `is_wblank()` `is_wcntrl()` `is_wdigit()` `is_wgraph()` `is_wlower()` `is_wprint()` `is_wpunct()` `is_wspace()` `is_wupper()` `is_wxdigit()` `is_xdigit()` `iterator` 迭代器适配器 迭代器 双向 类别 前向 输入 输出 随机访问 反向 流迭代器 迭代器标签 `iterator_traits` `iter_swap()`

### K

`knuth_b`

### L

`labs()` `laguerre()` 后进先出 (LIFO) 启动策略 延迟初始化 `LC_ALL` `LC_COLLATE` `lcm()` `LC_MONETARY` `LC_NUMERIC` `lconv` `LC_TIME` `LC_CTYPE` L1 数据缓存行大小 `ldexp()` `ldiv()` `left` 左折叠 `legendre()` `length_error` `less` `less_equal` `lexicographical_compare()` `lgamma()` `<limits>` `linear_congruential_engine` 逐行输入 `list` 列表特有算法 `llabs()` `lldiv()` `llrint()` `llround()` `localeconv()` 本地化名称 本地化 C 本地化 组合 facet 自定义 facet 全局本地化 本地化 facet 类别 本地化 facet 本地化名称 标准 facet 字符分类与转换 字符编码转换 格式化与解析 货币值 数值 时间与日期 消息检索 货币标点 数值标点 字符串排序与哈希 `std::locale` `localtime()` `lock()` `lock_guard` 无锁数据结构 锁 参见互斥量 `log()` `log2()` `log10()` `logb()` `log1p()` `logical_and` `logical_not` `logical_or` `logic_error` `lognormal_distribution` `lower_bound()` `lrint()` `lround()`

### M

魔法静态变量 `main()` `make_error_code()` `make_error_condition()` `make_exception_ptr()` `make_from_tuple` `make_heap()` `make_move_iterator()` `make_optional()` `make_pair()` `make_ready_at_thread_exit()` `make_reverse_iterator()` `make_shared()` `make_signed` `make_tuple()` `make_unique()` `make_unsigned` 操纵器 参见流 I/O `map` `mask_array` `match_flag_type` `match_results` 数学函数 分类 通用函数 比较 错误处理 指数函数 浮点数操作 Gamma 函数 双曲函数 对数函数 幂函数 舍入 特殊函数 三角函数 `MATH_ERREXCEPT` `math_errhandling` `MATH_ERRNO` `max()` `max_element()` 最大可表示数 `mbstate_t` 成员函数对象 `memcpy()` `mem_fn()` `mem_fun()` `mem_fun_ref()` `<memory>` 内存模型 内存池 `memory_order` `memory_resource` `merge()` 合并 参见追加, 连接 合并 (关联容器) `mersenne_twister_engine` `messages` `min()` `min_element()` 最小可表示数 `minmax()` `minmax_element()` `minstd_rand` `minstd_rand0` `minus` `mismatch()` `mktime()` `modf()` `modulus` 货币格式化 `money_get` `moneypunct` `moneypunct_byname` `money_put` `monostate` `monotonic_buffer_resource` `move()` `move_backward()` `move_if_noexcept()` `move_iterator` 移动语义 `mt19937` `mt19937_64` `multimap` `multiplies` `multiset` `mutex` 互斥量 临界区 异常 锁类型 `lock_guard` `scoped_lock` `shared_lock` `unique_lock` 锁定 锁定多个互斥量 `native_handle()` RAII 读写锁 递归 重入 共享所有权 同步 超时

### N

NaN `nan()` , `nanf()` , `nanl()` `native_format` `NDEBUG` `nearbyint()` `negate` `negation` `negative_binomial_distribution` `nested_exception` 中性本地化 `new_delete_resource()` `next()` `nextafter()` `next_permutation()` `nexttoward()` 节点 (关联容器) `none_of()` `normal_distribution` `not1()` `not2()` `not_equal_to` `not_fn()` `notify_all_at_thread_exit()` `npos` `nth_element()` `null_memory_resource()` `nullopt` , `nullopt_t` `<numeric>` 数值转换 `numeric_limits` 数值格式化 `num_get` `numpunct` `numpunct_byname` `num_put`

### O

`oct` `ofstream` `once_flag` `openmode` `optional` 有序关联容器 `<ostream>` `ostream_iterator` `ostringstream` `out` `out_of_range` 输出迭代器 `output_iterator_tag` 输出流 参见流 I/O `overflow_error` `overwrite_existing` `owner_less`

### P

`packaged_task` `pair` `par` 并行算法 `parallel_policy` `parallel_unsequenced_policy` 解析 参见 `stoi()` , `stof()` , `from_chars()` , `scanf()` , 正则表达式, 和流 I/O 解析浮点数 解析整数 `partial_sort()` `partial_sort_copy()` `partial_sum()` `partition()` `partition_copy()` `partition_point()` `par_unseq` `path` 路径名 完美转发 权限 `permissions()` `perms` 排列 `perror()` `Person` 类 分段构造 `piecewise_constant_distribution` `piecewise_linear_distribution` 占位符 `plus` `pmr (命名空间)` `poisson_distribution` `polymorphic_allocator` 多项式 `pool_options` `pop_heap()` POSIX 错误码 `pow()` 预定义函数对象 `preferred_separator` 前缀和 `prev()` `prev_permutation()` `printf()` 转换说明符 标志 格式化语法 长度修饰符 `priority_queue` `promise` `proximate()` `ptr_fun()` `push_heap()` `put_money()` `put_time()`

### Q

`queue` `quoted()`



### R

RAII `rand()` `<random>` 随机访问迭代器 随机数分布 伯努利分布 正态分布 泊松分布 抽样分布 离散分布 分段常数分布 分段线性分布 均匀分布 随机数生成器 非确定性随机数 伪随机数引擎 引擎适配器 预定义引擎 随机数 种子 `random_access_iterator_tag` `random_device` `range_error` `rank` `ranlux24` `ranlux24_base` `ranlux48` `ranlux48_base` `<ratio>` `ratio_add` `ratio_divide` `ratio_equal` `ratio_multiply` 有理数 `ratio_subtract` `rbegin()` 读写锁 参见互斥量 `read_symlink()` `recursive` `recursive_directory_entry` `recursive_mutex` `recursive_timed_mutex` `reduce()` `ref()` 引用包装器 `reference_wrapper` `regex` `regex_error` `regex_iterator` `regex_match()` `regex_replace()` `regex_search()` `regex_token_iterator` 正则表达式 语法 断言 原子 反向引用 字符类 析取 贪婪性 前瞻 量词 语法选项 匹配与搜索 模式 匹配迭代器 匹配结果 原始字符串字面量 替换模式 `std::regex` 关系运算符 `relative()` 相对路径 `release() (unique_ptr)` `rel_ops` `remainder()` `remove()` `remove()` (算法) `remove()` (文件) `remove_all()` `remove_const` `remove_copy()` `remove_copy_if()` `remove_cv` 移除-擦除惯用法 `remove_if()` `remove_lvalue_reference` `remove_pointer` `remove_rvalue_reference` `remove_volatile` `remquo()` `rename()` `rend()` `replace()` `replace_copy()` `replace_copy_if()` `replace_if()` `reset() (shared_ptr)` `reset() (unique_ptr)` `resetiosflags()` `resize_file()` 资源获取即初始化 参见 RAII `result_of` `rethrow_exception()` `rethrow_if_nested()` `reverse()` `reverse_copy()` 反向迭代器 `reverse_iterator` `riemann_zeta()` 右折叠 `right` `rint()` `rotate()` `rotate_copy()` `round()` `runtime_error` 运行时类型识别

### S

`sample()` 标量积 `scalbln()` , `scalbn()` 扫描 `scanf()` 转换说明符 格式化语法 长度修饰符 `scientific` `<scoped_allocator>` `scoped_allocator_adaptor` `scoped_lock` `search()` `search_n()` `seekdir` 选择算法 `seq` 序列比较 `sequenced_policy` 顺序容器 `set` `setbase()` `set_default_resource()` `set_difference()` `set_exception_at_thread_exit()` `setfill()` `set_intersection()` `setiosflags()` `setlocale()` `setprecision()` `set_symmetric_difference()` `set_terminate()` `set_union()` `set_value_at_thread_exit()` `setw()` SFINAE `shared_from_this()` `shared_future` `shared_lock` `shared_mutex` `shared_ptr` `shared_timed_mutex` `showbase` `showpoint` `showpos` `shuffle()` `shuffle_order_engine` `signbit()` `sin()` 单例 `sinh()` SI 比率 `size() (非成员函数)` `skip_existing` `skip_permission_denied` `skip_symlinks` `skipws` `sleep_for()` 休眠 `sleep_until()` `slice` 智能指针，另请参见另请参见 RAII。 `smatch` `sort()` `sort_heap()` `space()` `space_info` `sph_bessel()` `sph_legendre()` `sph_neuman()` 拼接 分割字符串 参见 `regex_token_iterator` `sprintf()` 虚假唤醒 `sqrt()` `sscanf()` `<sstream>` `ssub_match` `stable_partition()` `stable_sort()` `stack` 标准模板库 `status()` `status_known()` `std` `stderr` `<stdexcept>` `stdin` `stdout` `steady_clock` STL `stod()` `stof()` `stoi()` `stol()` `stold()` `stoll()` `stoul()` `stoull()` `<streambuf>` 流缓冲区 流 I/O 类层次结构 默认初始化 错误处理 文件流 格式化标志 辅助类型 输入流 I/O 操纵器 打开模式 输出流 标准输入流 标准输出流 重定向 状态位 流迭代器 字符串流 线程安全 `streamoff` `streamsize` `strerror()` `strftime()` `<string>` `string_literals` 字符串 比较 构造 格式化 参见格式化 长度 修改 `npos` 解析 参见解析 搜索 字符串字面量运算符 子串 类型 字符串流 `string_view` `string_view_literals` `student_t_distribution` `sub_match` 子序列搜索 子串 `subtract_with_carry_engine` 求和 `sv (""sv)` `swap()` `swap_ranges()` 符号链接 `symlink_status()` 对称差 同步，另请参见另请参见内存模型 `synchronized_pool_resource` `sync_with_stdio()` `system_clock` `system_error`

### T

`tan()` `tanh()` `terminate()` `tgamma()` 千位分隔符 `<thread>` 线程 异常 即发即弃 标识符 连接 启动 休眠 同步 让出 `throw_with_nested()` `tie()` `time()` `timed_mutex` 时间格式化 `time_get` `time_point` `time_point_cast()` `time_put` `time_t` 时间工具 `tm` `tmpfile()` `tmpnam()` `to_chars()` 分词 参见 `regex_token_iterator` `tolower()` `to_string()` `toupper()` 撕裂读取与写入，另请参见另请参见原子变量 `towlower()` `to_wstring()` `towupper()` `transform()` `transform_exclusive_scan()` `transform_inclusive_scan()` `transform_reduce()` 透明运算符函数对象 真共享 `true_type` `trunc` `trunc()` `try_lock()` `try_to_lock` `<tuple>` `tuple_element` `tuple_size` 类型分类 `typeid()` `<typeindex>` `<typeinfo>` 类型属性 类型属性查询 类型关系 类型特征 `<type_traits>` 类型转换

### U

`u16string` `u16string_view` `u32string` `u32string_view` `u8path()` `(u)int_fastX_t` `(u)int_leastX_t` `(u)intmax_t` `uintptr_t` `(u)intX_t` `unary_function` `uncaught_exceptions()` `underflow_error` `underlying_type` Unicode `uniform_int_distribution` `uniform_real_distribution` `uninitialized_copy()` `uninitialized_copy_n()` `uninitialized_default_construct()` `uninitialized_fill()` `uninitialized_fill_n()` `uninitialized_move()` `uninitialized_move_n()` `uninitialized_value_construct()` 联合 `unique()` `unique_copy()` `unique_lock` `unique_ptr` `unitbuf` 万能引用 无序关联容器 `unordered_map` `unordered_multimap` `unordered_multiset` `unordered_set` `unsynchronized_pool_resource` `update_existing` `upper_bound()` `uppercase` 上游内存资源 `use_facet()` UTF-8, UTF-16, UTF-32 `<utility>`

### V

`<valarray>` `variant` `variant_alternative` , `variant_alternative_t` `variant_size` , `variant_size_v` `vector` `vector<bool>` `visit()` `void_t`

### W, X

`wbuffer_convert` `wcerr` `wchar_t` `wcin` `wclog` `wcmatch` `wcout` `wcsub_match` `weak_from_this()` `weakly_canonical()` `weak_ptr` 弱引用 `weibull_distribution` 工作目录 `ws` `wsmatch` `wssub_match` `wstring` `wstring_convert` `wstring_view`

### Y

`yield()`

### Z

Zeta 函数
