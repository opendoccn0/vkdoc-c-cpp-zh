# 20. 并发 – 第 1 部分

本章解释与并发及 C++ 并发支持库相关的基本类和算法。涵盖的主题包括：

*   执行策略
*   互斥量
*   线程类
*   原子类与原子操作
*   多线程算法

C++ 并发支持库提供了类和算法，有助于为各种用例创建和管理多线程程序。本章的讨论和源代码示例重点介绍了库中通常用于创建工作线程以执行后台算法的元素。

## 并发入门

在探讨 C++ 并发的基础知识之前，有必要先谈谈并发与并行。并发是指算法（或程序）可执行组件的协调执行。协调执行涵盖了多种计算因素，包括将任务划分为更小的子任务、通过时间片轮转和上下文切换来交错执行任务操作，或者对不影响最终结果的控制流进行更改。并行是指算法可执行组件的同步执行。对于许多现代硬件和软件平台而言，并行利用了线程这一概念。

线程是可以在处理器上执行的独立指令序列。在单处理器系统上，并行通常通过时间共享和上下文切换来模拟。在时间共享系统中，每个线程被允许执行一段固定的时间。这段时间的长度通常基于优先级方案。操作系统的上下文切换器会保存线程的执行状态（即处理器寄存器、状态标志等），以便在执行完另一个线程后可以恢复该线程。多处理器计算机系统能够实现真正的并行，因为它能够同时执行多个线程，从而显著提升性能。

另一种（数据级）并行是现代处理器架构不可或缺的一部分，即单指令多数据流（SIMD）。SIMD 指令使用多个数据值执行单个操作。例如，假设一个程序需要使用数组 `a`、`b` 和 `c` 中的所有 `N` 个元素来计算 `c[i] = a[i] + b[i]`。该操作的非 SIMD 实现要求处理器执行 `N` 次不同的加法。然而，支持 SIMD 的处理器可以使用多个数组元素执行相同的计算。换句话说，它可以执行 `c[i:i+m] = a[i:i+m] + b[i:i+m]`，其中 `m` 对应同时处理的元素数量。C++ 编译器将标量表达式转换为 SIMD 代码所采用的优化过程称为向量化。

设计并编写能够正确利用并发和并行的算法可能颇具挑战性，即使对于经验丰富的软件开发人员也是如此。在设计此类算法时，有两个问题需要特别关注：数据竞争和死锁。当多个正在执行的线程尝试使用非原子操作（即可以在完成之前被中断的操作）修改同一数据值时，就会发生数据竞争。当两个计算实体无法继续执行，因为每个实体都在等待由另一个实体控制的资源时，就会发生死锁。

如前所述，C++ 并发支持库提供了便于创建和运行时管理线程的类和算法。它还包括可用于防止数据竞争和死锁的组件，包括原子操作、互斥量、条件变量和信号量。本章及下一章的其余部分将更详细地探讨这些主题。

## 执行策略

命名空间 `std` 中定义的大多数算法都支持接受执行策略参数的重载。执行策略对象指定了算法在执行期间允许使用的并行类型。表 20-1 总结了四种标准执行策略，它们属于命名空间 `std::execution`。C++ 兼容实现被授权定义除表 20-1 中所示之外的额外执行策略，以支持专门的并行架构（例如 GPU）。

表 20-1 标准执行策略

| 策略类型 (`std::execution`) | 策略对象 (`std::execution`) | 描述 |
| --- | --- | --- |
| `sequenced_policy` | `seq` | 仅顺序执行。算法不可并行化 |
| `unsequenced_policy` | `unseq` | 算法执行可在单线程上使用向量化进行并行化 |
| `parallel_policy` | `par` | 算法执行可使用多线程进行并行化 |
| `parallel_unsequenced_policy` | `par_unseq` | 算法执行可使用多线程和向量化进行并行化 |

务必记住，指定显式执行策略仅仅是一个建议。如果主机系统缺乏必要的硬件资源来正确执行多线程或实现向量化，C++ 实现将顺序完成算法。同样重要的是要理解，使用执行策略并不能排除数据竞争或死锁。程序员有责任避免或正确处理这些情况。

清单 20-1-1 展示了函数 `Ch20_01_ex1()` 的源代码。此示例演示了如何使用 STL 算法 `std::transform()` 指定执行策略。在清单 20-1-1 的顶部附近是语句 `namespace ex = std::execution`。如前所述，执行策略对象属于命名空间 `std::execution`，本章使用别名 `ex` 以提高可读性并节省一些按键操作。

```cpp
//-------------------------------------------------------------------------
// Ch20_01_ex.cpp
//-------------------------------------------------------------------------
#include <iostream>
#include <vector>
#include <algorithm>
#include <execution>
#include "Ch20_01.h"
#include "BmTimer.h"
#include "MT.h"
#include "RN.h"

namespace ex = std::execution;

void Ch20_01_ex1()
{
    const char* fmt = "{:9.1f} ";
    constexpr size_t epl_max {8};
    constexpr int rng_min {-200};
    constexpr int rng_max {200};
    constexpr size_t vec_size {50};

    // 创建测试向量
    std::vector<double> vec0 = RN::get_vector<double>(vec_size, rng_min, rng_max);
    MT::print_ctr("\nvec0 (初始值):\n", vec0, fmt, epl_max);

    std::vector<double> vec1(vec0.size());
    std::vector<double> vec2(vec0.size());
    std::vector<double> vec3(vec0.size());
    std::vector<double> vec4(vec0.size());

    // 转换 lambda
    auto tr_op = [](auto x) { return 3 * x * x + 2 * x + 1; };

    // 使用 transform - 顺序执行
    std::transform(ex::seq, vec0.begin(), vec0.end(), vec1.begin(), tr_op);

    // 使用 transform - 非顺序执行
    std::transform(ex::unseq, vec0.begin(), vec0.end(), vec2.begin(), tr_op);

    // 使用 transform - 并行顺序执行
    std::transform(ex::par, vec0.begin(), vec0.end(), vec3.begin(), tr_op);

    // 使用 transform - 并行非顺序执行
    std::transform(ex::par_unseq, vec0.begin(), vec0.end(), vec4.begin(), tr_op);

    // 验证结果
    std::print("\n 结果向量比较检查: ");
    if (vec1 == vec2 && vec1 == vec3 && vec1 == vec4)
        std::println("OK");
    else
        std::println("失败!");
}

清单 20-1-1
示例 Ch20_01 – Ch20_01_ex1()
```

示例函数 `Ch20_01_ex1()` 的开头代码块使用 `get_vector<double>(vec_size, rng_min, rng_max)` 初始化了 `std::vector<double> vec0`。接下来是 `std::vector<double>` 对象 `vec1` 到 `vec4` 的实例化。这些向量存储了 `std::transform()` 计算的结果。随后的语句 `auto tr_op = [](auto x) { return 3 * x * x + 2 * x + 1; }` 为 `std::transform()` 定义了一个任意的函数对象。

`Ch20_01_ex1()` 中接下来的四个可执行语句使用了表 20-1 中间列的执行策略对象来调用 STL 算法 `std::transform()`。请注意，执行策略被指定为第一个参数。这种参数排序模式是支持执行策略的 STL 算法的典型特征。在此值得指出的是，执行策略只能与命名空间 `std` 中的算法一起使用。命名空间 `std::ranges` 中的算法变体（例如 `std::ranges::transform()`）不支持执行策略。

清单 20-1-2 展示了示例 `Ch20_01_ex2()` 的源代码。此示例重点介绍了 `std::for_each()` 的使用。该算法的执行会将一个一元函数对象应用于一个迭代器，该迭代器会解引用指定范围内的每个元素。

# 示例 Ch20_01 的执行策略

## 清单 20-1-2 示例 Ch20_01 – Ch20_01_ex2()

```cpp
void Ch20_01_ex2()
{
    // 创建测试向量
    constexpr size_t n {1'000'000};
    std::vector vec0(n);
    std::iota(vec0.begin(), vec0.end(), 0);
    std::vector vec1 {};
    // 用于 for_each 的函数对象
    auto fe_op = [&vec1](int x)
    { vec1.push_back(3 * x * x + 2 * x + 1); };
    // 正常
    std::for_each(ex::seq, vec0.begin(), vec0.end(), fe_op);
    std::println("after std::for_each(ex::seq)\n");
    // 问题 - 数据竞争条件 - 调用 std::terminate()
    //    std::for_each(ex::par, vec0.begin(), vec0.end(), fe_op);
    //    std::println("after std::for_each(ex::par)\n");
}
```

在清单 20-1-2 中，请注意 `std::for_each()` 的第一次使用指定了执行策略 `ex::seq`。这意味着在执行 `std::for_each()` 期间，会使用一个迭代器来顺序解引用 `vec0.begin()`, `vec0.end()` 中的每个元素。然后，函数对象 `fe_op()` 被应用于通过此解引用操作获得的值。函数对象 `fe_op()` 使用 `vec1.push_back()` 将结果存储在一个单独的向量中，因为 `std::for_each()` 会忽略函数对象的返回值（如果函数对象指定了引用参数，则可以更新 `std::for_each()` 迭代器所指向的值）。

`std::for_each()` 的下一次使用被注释掉了，因为此处指定执行策略 `ex::par` 引入了数据竞争条件。回顾一下，执行策略 `ex::par` 表示 C++ 实现可以利用多个线程来执行算法。数据竞争条件的产生是因为 `fe_op()` 对 `vec1.push_back()` 的使用不支持从多个线程对 `vec1` 进行同步访问。为了解决这个问题，可以使用互斥锁。你将在本章后面了解更多关于互斥锁的内容。

C++ 执行策略的主要优势在于，它们允许程序利用现代处理器架构的硬件能力，而无需处理有时与并发和并行化相关的编码麻烦。决定何时以及使用哪种执行策略是一项设计决策，应基于实际的基准测试时间测量来驱动。下一个源代码示例，如清单 20-1-3 所示，包含使用不同执行策略测量 `std::transform()` 性能的代码。

## 清单 20-1-3 示例 Ch20_01 – Ch20_01_ex3()

```cpp
void Ch20_01_ex3()
{
    constexpr int rng_min {1};
    constexpr int rng_max {2000};
    constexpr size_t vec_size = {10'000'000};
    // 创建测试向量
    auto vec0 = RN::get_vector(vec_size, rng_min, rng_max);
    auto vec1(vec0);
    auto vec2(vec0);
    auto vec3(vec0);
    auto vec4(vec0);
    // 使用稳定时钟创建 BmTimer
    constexpr size_t num_iter {25};
    constexpr size_t num_alg {5};
    BmTimerSteadyClk bm_timer(num_iter, num_alg);
    // 转换 lambda
    auto transform_policy = [&bm_timer](auto& vec, size_t alg_id, bool use_default, auto policy)
    {
        auto tr_op = [](auto x) { return x + std::cbrt(x); };
        if (use_default)
        {
            for (size_t i = 0; i < num_iter; ++i)
            {
                bm_timer.start(i, alg_id);
                std::transform(vec.begin(), vec.end(), vec.begin(), tr_op);
                bm_timer.stop(i, alg_id);
                if (i % 4 == 0)
                    std::cout << '.' << std::flush;
            }
        }
        else
        {
            for (size_t i = 0; i < num_iter; ++i)
            {
                bm_timer.start(i, alg_id);
                std::transform(policy, vec.begin(), vec.end(), vec.begin(), tr_op);
                bm_timer.stop(i, alg_id);
                if (i % 4 == 0)
                    std::cout << '.' << std::flush;
            }
        }
    };
    // 使用执行策略对 std::transform() 进行基准测试
    std::print("示例 Ch20_01_ex3 正在运行，请稍候 ");
    transform_policy(vec0, 0, true,  ex::seq);
    transform_policy(vec1, 1, false, ex::seq);
    transform_policy(vec2, 2, false, ex::unseq);
    transform_policy(vec3, 3, false, ex::par);
    transform_policy(vec4, 4, false, ex::par_unseq);
    // 将结果保存到 CSV 文件
    std::println("");
    std::string fn = "Ch20_01_ex3_results.csv";
    bm_timer.save_to_csv(fn, "{:.2f}", BmTimerSteadyClk::EtUnit::MilliSec);
    std::println("基准测试时间已保存到文件 {:s}", fn);
}
```

在清单 20-1-3 中，首先要注意的是每个测试向量中的元素数量。执行一个使用多个线程来执行其操作的算法会涉及一定量的计算开销。这意味着，对于包含少量元素的容器，指定执行策略 `ex::par` 或 `ex::par_unseq` 通常是没有意义的。^(⁵²)

示例函数 `Ch20_01_ex3()` 使用类 `BmTimerSteadyClk`（参见清单 16-5-1-2）来测量 `std::transform()` 在使用任意函数对象和不同执行策略时的性能。此示例的核心代码位于 lambda 函数 `transform_policy()` 中。请注意，此 lambda 包含的代码也调用了缺少执行策略的 `std::transform()` 重载。

## 性能结果

表 20-2 总结了在两台不同的测试计算机上执行 `Ch20_01_ex3()` 所获得的结果。^(⁵³) 这些结果清楚地表明，并行执行策略 `std::par` 和 `std::par_unseq` 比其非并行对应物提供了更优越的性能。

**表 20-2**
使用不同执行策略的 `std::transform()`（10,000,000 个元素）的平均执行时间（毫秒）

| 执行策略 | 测试计算机 #1 | 测试计算机 #2 |
| :--- | :--- | :--- |
| 无 | 266 | 105 |
| `ex::seq` | 265 | 106 |
| `ex::unseq` | 266 | 107 |
| `ex::par` | 21 | 14 |
| `ex::par_unseq` | 21 | 14 |

源代码示例 `Ch20_01_ex4()`（源代码未显示）基本上复制了 `Ch20_01_ex3()`，只是它使用不同的执行策略对 STL 算法 `std::sort()` 进行了基准测试。表 20-3 显示了此源代码示例的结果。再次，使用并行执行策略带来了显著的性能提升。

**表 20-3**
使用不同执行策略的 `std::sort()`（5,000,000 个元素）的平均执行时间（毫秒）

| 执行策略 | 测试计算机 #1 | 测试计算机 #2 |
| :--- | :--- | :--- |
| 无 | 306 | 264 |
| `ex::seq` | 306 | 262 |
| `ex::unseq` | 306 | 261 |
| `ex::par` | 54 | 37 |
| `ex::par_unseq` | 54 | 36 |

要编译和执行利用执行策略的程序，某些 C++ 实现需要在主机系统上安装第三方线程构建块库。此外，大多数 C++ 编译器的默认代码生成选项可能无法充分利用目标处理器的 SIMD 能力。附录 A 包含了关于这些主题的更多信息。以下是示例 Ch20_01 的结果：

```markdown
```text
----- Results for example Ch20_01 -----
----- Ch20_01_ex1() -----
vec0 (initial values):
-50.0     119.0     181.0    -127.0      93.0     112.0      40.0      39.0
-138.0     -22.0    -138.0    -160.0    -177.0     -16.0     147.0     -67.0
41.0    -143.0      83.0      61.0    -192.0    -178.0     188.0      89.0
133.0     176.0    -115.0    -200.0    -128.0     197.0    -127.0      47.0
-78.0      45.0      10.0    -198.0     -27.0    -191.0     -84.0      10.0
45.0     -40.0    -145.0    -182.0     -83.0     190.0     -54.0    -107.0
-18.0    -164.0
result vector compare check: OK
----- Ch20_01_ex2() -----
after std::for_each(ex::seq)
----- Ch20_01_ex3() -----
example Ch20_01_ex3 is running, please wait ...................................
Benchmark times save to file Ch20_01_ex3_results.csv
----- Ch20_01_ex4() -----
example Ch20_01_ex4 is running, please wait ...................................
Benchmark times save to file Ch20_01_ex4_results.csv
```

## 互斥量

互斥量是一种同步机制，它只允许一个线程访问临界区。临界区包含通常操作共享资源（例如数据结构、硬件设备等）的代码。互斥量被广泛用于防止竞态条件，并确保在给定时刻只有一个线程能够访问共享资源。

源代码示例 `Ch20_02_ex1()`，如清单 20-2-1 所示，演示了类 `std::mutex` 的基本用法。在实例化测试向量 `vec0` 到 `vec3` 之后，`Ch20_02_ex1()` 使用 `std::for_each(ex::seq, vec0.begin(), vec0.end(), fe_op1)` 将 `fe_op1()` 应用于 `vec0.begin()`, `vec0.end()` 中的每个元素。请注意，`fe_op1()` 使用了 `vec1.push_back()`，它将计算结果保存在 `vec1` 中。

```cpp
//-------------------------------------------------------------------------
// Ch20_02_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include "Ch20_02.h"
namespace ex = std::execution;
void Ch20_02_ex1()
{
// create test vectors
constexpr size_t n {10'000'000};
std::vector vec0(n);
std::iota(vec0.begin(), vec0.end(), 0);
std::vector vec1 {};
std::vector vec2 {};
std::vector vec3 {};
// using std::for_each with ex::seq
auto fe_op1 = [&vec1 { vec1.push_back(x + x); };
std::for_each(ex::seq, vec0.begin(), vec0.end(), fe_op1);
auto sum1 = std::accumulate(vec1.begin(), vec1.end(), 0LL);
std::println("after std::for_each(ex::seq) - sum1: {:d}", sum1);
// using std::for_each with ex::par and std::mutex
std::mutex mtx2 {};
auto fe_op2 = &vec2, &mtx2
{
mtx2.lock();
vec2.push_back(x + x);
mtx2.unlock();
};
std::for_each(ex::par, vec0.begin(), vec0.end(), fe_op2);
auto sum2 = std::accumulate(vec2.begin(), vec2.end(), 0LL);
std::println("after std::for_each(ex::par) - sum2: {:d}", sum2);
// using std::for_each with ex::par, std::lock_guard, and std::mutex
std::mutex mtx3 {};
auto fe_op3 = &vec3, &mtx3
{
std::lock_guard lg3(mtx3);
vec3.push_back(x + x);
};
std::for_each(ex::par, vec0.begin(), vec0.end(), fe_op3);
auto sum3 = std::accumulate(vec3.begin(), vec3.end(), 0LL);
std::println("after std::for_each(ex::par) - sum3: {:d}", sum3);
// verify sums
std::println("\nsum1 == sum2: {:s} (expect true)", sum1 == sum2);
std::println("sum2 == sum3: {:s} (expect true)", sum2 == sum3);
// print location of first vec1/vec2 element mismatch (if any)
auto mm_pair = std::mismatch(vec1.begin(), vec1.end(), vec2.begin());
auto mm_pos = std::distance(vec1.begin(), mm_pair.first);
if (mm_pos == n)
std::println("\nvec1 and vec2 are identical");
else
{
std::println("\nvec1 and vec2 are different");
std::println("  vec1[{:d}]: {:d}", mm_pos, vec1[mm_pos]);
std::println("  vec2[{:d}]: {:d}", mm_pos, vec2[mm_pos]);
}
}
```

清单 20-2-1

示例 `Ch20_02` – `Ch20_02_ex1()`

`Ch20_02_ex1()` 中的后续代码块以 `std::mutex mtx2` 的定义开始。接下来是函数对象 `fe_op2()` 的定义。该函数对象的第一个可执行语句 `mtx2.lock()` 锁定了 `std::mutex mtx2`。锁定 `mtx2` 可以防止任何其他线程访问 `vec2`，直到锁被解除。如果在 `mtx2` 被锁定时另一个线程使用了 `fe_op2()`，则该线程的执行将被阻塞（即挂起），直到锁被解除。在执行 `vec2.push_back(x + x)` 之后，`fe_op2()` 使用 `mtx2.unlock()` 来解锁 `mtx2`。这允许另一个线程安全地向 `vec2` 添加另一个元素。总而言之，`fe_op2()` 对互斥量 `mtx2` 的使用避免了在执行 `std::for_each(ex::par, vec0.begin(), vec0.end(), fe_op2)` 期间发生数据竞争，该调用会从多个线程调用 `fe_op2()`。
```

显式地锁定和解锁互斥量在某种程度上类似于使用运算符`new`和`delete`进行内存分配。一个被锁定的互斥量必须始终由锁定它的同一个线程来解锁。未能做到这一点可能会导致难以追踪的问题。如果线程试图锁定它已经拥有的互斥量，则程序行为是未定义的。如果C++实现能够检测到这种状态，它可能会抛出一个`std::system_error`异常；否则，可能会发生死锁。

为了避免未能解锁`std::mutex`的一些不良副作用，STL提供了一个名为`std::lock_guard`的辅助类，它可以自动解锁互斥量。在`Ch20_02_ex1()`中，函数对象`fe_op3()`使用`std::lock_guard<std::mutex> lg3(mtx3)`来锁定`mtx3`。在`fe_op3()`完成后，`mtx3`会在执行`lg3`的析构函数期间自动解锁。对于大多数用例，应优先选择结合使用`std::lock_guard`和`std::mutex`，而不是显式地解锁互斥量。

如果你提前浏览结果部分，你会注意到`sum1`、`sum2`和`sum3`的值如预期相同。然而，向量`vec1`和`vec2`是不同的（`vec1`和`vec3`也可能不同）。这可能令人惊讶，但这是预期的，因为使用执行策略`ex::par`（或`ex::par_unseq`）并不能保证特定的执行顺序。换句话说，在执行`std::for_each(ex::par, vec0.begin(), vec0.end(), fe_op2)`期间产生的线程会以非确定性的方式向`vec2`添加新元素。以下是示例Ch20_02的结果：

```
----- Results for example Ch20_02 -----
----- Ch20_02_ex1() -----
after std::for_each(ex::seq) - sum1: 99999990000000
after std::for_each(ex::par) - sum2: 99999990000000
after std::for_each(ex::par) - sum3: 99999990000000
sum1 == sum2: true (expect true)
sum2 == sum3: true (expect true)
vec1 and vec2 are different
vec1[3273]: 6546
vec2[3273]: 39064
```

C++并发支持库还定义了其他几种互斥量类，包括`std::timed_mutex`，它在尝试锁定操作时实现了超时机制。你将在本书后面看到其他使用`std::mutex`的示例。

## 线程

C++并发支持库提供了两个基本的线程类：`std::thread`和`std::jthread`。`std::thread`类自C++11起便成为库的一部分，而`std::jthread`类首次随C++20引入。这两个类均可用于创建线程对象，但较新的`std::jthread`类整合了一些新功能，使其在新代码中更具优势。

清单20-3-1展示了示例`Ch20_03_ex1()`的源代码。在该清单的顶部附近，定义了一个名为`get_test_vector()`的函数，该函数返回一个用于测试目的的随机数`std::vector<int>`。

```
//-------------------------------------------------------------------------
// Ch20_03_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include 
#include "Ch20_03.h"
#include "MTH.h"
#include "RN.h"
#include "THR.h"
std::vector get_test_vector(unsigned int rng_seed = 1000)
{
constexpr size_t n {50'000'000};
constexpr int rng_min {1};
constexpr int rng_max {100'000'000};
std::vector vec1 = RN::get_vector(n, rng_min, rng_max, rng_seed);
return vec1;
}
void count_primes_a(const char* name, const std::vector& vec,
size_t ib, size_t ie, size_t& num_primes)
{
std::string id = THR::get_this_thread_id();
std::println("\nENTER count_primes_a() | name: {:s}, id: {:s}", name, id);
num_primes = 0;
for (size_t i = ib; i  vec1 = get_test_vector();
size_t num_primes1 {};
size_t num_primes2 {};
// count primes using multiple threads
std::println("\nlaunching thread1 and thread2");
std::thread thread1(count_primes_a, "thread1", std::cref(vec1),
0, vec1.size() / 2, std::ref(num_primes1));
std::thread thread2(count_primes_a, "thread2", std::cref(vec1),
vec1.size() / 2, vec1.size(), std::ref(num_primes2));
// count primes from current thread (for comparison purposes)
// executes in parallel with other threads
size_t num_primes3 {};
count_primes_a("Ch20_03_ex1", vec1, 0, vec1.size(), num_primes3);
// wait for threads to complete
thread1.join();
thread2.join();
std::println("\nthread1 and thread2 joined");
// check prime number counts
bool count_check = num_primes1 + num_primes2 == num_primes3;
std::println("\ncount_check: {:s} (expect true)", count_check);
}
```

清单20-3-1
示例Ch20_03 – `Ch20_03_ex1()`

清单20-3-1中的下一个函数`count_primes_a()`，用于统计`std::vector<int>& vec`中位于区间`[ib, ie)`内的质数数量。该函数的首行`std::string id = THR::get_this_thread_id()`为当前执行的线程获取一个`std::string id`。该函数的源代码位于`Common/THR.h`中，内容如下：

```
std::string get_this_thread_id()
{
auto thread_id {std::this_thread::get_id()};
#if __cpp_lib_formatters >= 202302L
return std::format("{}", thread_id);
#else
std::ostringstream oss {};
oss << thread_id;
return oss.str();
#endif
}
```

执行函数`std::this_thread::get_id()`会为当前执行的线程返回一个`std::thread::id`对象。然后，函数`THR::get_this_thread_id()`会使用`std::format()`（如果编译器支持）或`operator<<`为`thread_id`构建一个`std::string`。

`count_primes_a()`中的其余代码使用一个`for`循环和`MTH::is_prime()`（参见清单10-6-2）来统计区间`[ib, ie)`内的质数数量。

## 清单 20-3-1

在清单 20-3-1 中，`Ch20_03_ex1()` 的初始语句 `auto num_concurrent_threads = std::thread::hardware_concurrency()` 获取了可用的硬件线程上下文数量。请注意，该值仅是一个提示，可能不等于系统物理处理器所支持的并发线程实际数量。如果无法确定硬件线程上下文的数量，函数 `std::thread::hardware_concurrency()` 将返回零。在实现多线程算法时，可以利用 `hardware_concurrency()` 返回的值作为指导，来确定实际要使用的 `std::thread` 或 `std::jthread` 对象的数量。

### 示例 Ch20_03 – Ch20_03_ex1()

`Ch20_03_ex1()` 中的下一个代码块使用前面描述的 `get_test_vector()` 来获取一个随机整数的 `std::vector<int>`。在 `Ch20_03_ex1()` 中，执行以下语句：

```
std::thread thread1(count_primes_a, "thread1", std::cref(vec1),
0, vec1.size() / 2, std::ref(num_primes1));
```

会创建一个名为 `thread1` 的 `std::thread` 对象。`thread1` 构造函数的第一个参数 `count_primes_a` 指定了新线程的启动函数。其余构造函数参数按值传递给 `count_primes_a()`。请注意，这些参数的数据类型与为 `count_primes_a()` 定义的数据类型相匹配。稍后会对此进行更多说明。

`Ch20_03_ex1()` 中的下一条语句：

```
std::thread thread2(count_primes_a, "thread2", std::cref(vec1),
vec1.size() / 2, vec1.size(), std::ref(num_primes2));
```

启动了第二个线程，该线程也使用 `count_primes_a()` 作为其启动函数。请注意，这第二个线程启动使用了不同的索引值。总结一下，`thread1` 利用 `count_primes_a()` 统计 `vec1` 中位于 [`0`, `vec1.size() / 2`) 区间内的质数数量，而 `thread2` 则使用相同的线程函数统计位于 [`vec1.size() / 2`, `vec1.size()`) 区间内的质数数量。

当使用 `std::thread`（或 `std::jthread`）启动新线程时，所有参数都按值传递给指定的启动函数；参数也可以被移动。按值传递参数涉及复制，但复制包含大量元素的容器会不必要地消耗额外资源。这就是 `thread1` 和 `thread2` 的构造函数使用 `std::cref(vec1)` 的原因，它向 `count_primes_a()` 传递一个常量引用。与普通函数调用不同，向线程的启动函数传递引用需要使用 `std::cref()` 或 `std::ref()`。指针也可以传递给线程。

线程启动函数的执行可以在其实例化之后的任何时间开始。如当前示例所示，当启动多个线程时，无法保证哪个线程会首先开始执行。这是在使用流水线方法处理数据的多个线程启动时需要考虑的问题。

在启动线程 `thread1` 和 `thread2` 之后，`Ch20_03_ex1()` 调用了 `count_primes_a("Ch20_03_ex1", vec1, 0, vec1.size(), num_primes3)`，该调用与 `thread1` 和 `thread2` 并行执行。下一个代码块使用了 `thread2.join()`，它会等待 `thread2` 完成。类似地，执行 `thread1.join()` 会阻塞 `Ch20_03_ex1()` 的进一步执行，直到 `thread1` 完成。`std::thread` 对象应始终在其析构函数执行之前被 join。未能这样做被视为错误，并可能导致抛出异常。另一种选择是使用 `std::thread::detach()`，它允许线程独立地继续执行。当使用 `std::thread::detach()` 时，确保线程中通过引用或指针访问的任何对象不会被过早销毁是极其重要的。

如果你提前浏览到结果部分，请注意三次执行 `count_primes_a()` 时不同的线程 ID。同时，注意 `count_primes_a()` 执行的顺序，该顺序可能因目标系统而异。

## 清单 20-3-2

在清单 20-3-2 中，示例函数 `Ch20_03_ex2()` 演示了如何使用 `std::jthread`。`std::thread` 对象与 `std::jthread` 对象之间最重要的区别在于，后者会在其析构函数中先调用 `request_stop()`（本节后续会讨论），再调用 `join()`。这确保了在销毁线程对象之前，指定的线程函数能够执行完毕。请注意，在清单 20-3-2 中，`Ch20_03_ex2()` 并未显式调用 `join()`。

```
void Ch20_03_ex2()
{
    size_t num_primes1 {};
    size_t num_primes2 {};
    std::vector vec1 = get_test_vector();
    std::println("launching thread1 and thread2");
    std::jthread thread1(count_primes_a, "thread1", std::cref(vec1),
        0, vec1.size() / 2, std::ref(num_primes1));
    std::jthread thread2(count_primes_a, "thread2", std::cref(vec1),
        vec1.size() / 2, vec1.size(), std::ref(num_primes2));
    // thread1.join() 和 thread2.join() 在析构函数中被调用
}
```

## 清单 20-3-3

清单 20-3-3 以函数 `count_primes_b()` 的定义开头。该函数与 `count_primes_a()` 函数的主要区别在于，前者会定期检查该线程是否已收到停止请求。请注意，`count_primes_b()` 的第一个参数是 `std::stop_token`。如果 `stop_tkn.stop_requested()` 为 `true`，`count_primes_b()` 会打印一条简单的停止消息并立即返回。与 `std::jthread` 类不同，`std::thread` 类不支持使用 `std::stop_token` 和停止请求。

### 示例 Ch20_03 – Ch20_03_ex3()

```
void count_primes_b(std::stop_token stop_tkn, const char* name,
    const std::vector& vec, size_t ib, size_t ie, size_t& num_primes)
{
    std::string id = THR::get_this_thread_id();
    std::println("ENTER count_primes_b() | name: {:s}, id: {:s}, ", name, id);
    num_primes = 0;
    for (size_t i = ib; i < ie; ++i)
    {
        if (stop_tkn.stop_requested())
        {
            std::println("STOP requested for {:s} | id: {:s}, stopping", name, id);
            return;
        }
        if (is_prime(vec[i]))
        {
            ++num_primes;
        }
    }
    std::println("LEAVE count_primes_b() | name: {:s}, id: {:s}, primes: {:d}", name, id, num_primes);
}
```

示例 `Ch20_03_ex3()` 创建了一个 `std::jthread` 对象来运行 `count_primes_b()`。在短暂的延迟后，它向线程发送停止请求，并在 `count_primes_b()` 有机会响应后，显式地与线程 join。

```
void Ch20_03_ex3()
{
    std::vector vec1 = get_test_vector();
    size_t num_primes1 {};
    std::jthread thread1(count_primes_b, "thread1", vec1, 0, vec1.size(),
        std::ref(num_primes1));
    // 等待片刻，然后向 thread1 发送停止请求
    THR::sleep_for_random_ms(1500, 2000);
    thread1.request_stop();
    // 使用显式 join() 以确保 num_primes1 的值是最终值
    thread1.join();
    std::println("\nnum_primes1: {:d}", num_primes1);
    // 运行 count_primes_b() 直至完成
    std::println("launching thread2");
    size_t num_primes2 {};
    std::jthread thread2(count_primes_b, "thread2", vec1, 0, vec1.size(),
        std::ref(num_primes2));
    // 使用显式 join()，因为 jthread 析构函数会调用 request_stop()
    thread2.join();
    std::println("\nnum_primes2: {:d}", num_primes2);
}
```

# 清单 20-3-3 示例函数 `Ch20_03_ex3()`：线程停止请求

清单 20-3-3 中还展示了示例函数 `Ch20_03_ex3()`。此示例的目的是演示如何发出线程停止请求。在初始化 `std::jthread thread1` 之后，`Ch20_03_ex3()` 调用了 `THR::sleep_for_random(1500, 2000)`，该函数会将当前线程的执行挂起一段随机时间，时长在 `[1500, 2000)` 毫秒之间（源代码请参见 `Common/THR.h`）。睡眠结束后，`Ch20_03_ex3()` 使用 `thread1.request_stop()`。执行此语句会向 `thread1` 发送一个停止请求。下一条语句 `thread1.join()` 会阻塞当前线程的执行，直到 `count_primes_b()` 返回。这样做是为了确保 `num_primes1` 的值是最终值。

`Ch20_03_ex3()` 的第二部分启动了 `std::jthread thread2`。这里显式调用了 `thread2.join()`，因为 `thread2` 的析构函数会调用 `request_stop()`。如果没有 `join()`，`thread2` 将收到一个非预期的停止请求并提前终止。要观察此现象，请注释掉 `thread2.join()` 语句并执行代码。以下是示例 `Ch20_03_ex3()` 的结果：

```
----- Results for example Ch20_03 -----
----- Ch20_03_ex1() -----
number of supported concurrent threads: 16
launching thread1 and thread2
ENTER count_primes_a() | name: Ch20_03_ex1, id: 13432
ENTER count_primes_a() | name: thread1, id: 2428
ENTER count_primes_a() | name: thread2, id: 9280
EXIT  count_primes_a() | name: thread2, id: 9280, num_primes 1439615
EXIT  count_primes_a() | name: thread1, id: 2428, num_primes 1439675
EXIT  count_primes_a() | name: Ch20_03_ex1, id: 13432, num_primes 2879290
thread1 and thread2 joined
count_check: true (expect true)
----- Ch20_03_ex2() -----
launching thread1 and thread2
ENTER count_primes_a() | name: thread1, id: 13620
ENTER count_primes_a() | name: thread2, id: 10080
EXIT  count_primes_a() | name: thread2, id: 10080, num_primes 1439615
EXIT  count_primes_a() | name: thread1, id: 13620, num_primes 1439675
----- Ch20_03_ex3() -----
launching thread1
ENTER count_primes_b() | name: thread1, id: 4124,
count_primes_b() - stop request received
EXIT  count_primes_b() | name: thread1, id: 4124, num_primes: 496308
num_primes1: 496308
launching thread2
ENTER count_primes_b() | name: thread2, id: 13264,
count_primes_b() - normal termination
EXIT  count_primes_b() | name: thread2, id: 13264, num_primes: 2879290
num_primes2: 2879290
```

# 原子操作简介

原子操作是对原子对象执行的操作，其执行过程允许不被中断地完成。原子操作促进了无锁并发编程，使程序能够避免数据竞争条件，而无需显式使用互斥锁或其他同步对象。原子对象的主要模板是 `std::atomic<T>`。类型 `T` 通常是基本类型，例如 `bool`、`char`、`int`、`long`、`double` 等^(⁵⁴)。类型 `T` 也可以是用户定义的类型，前提是它满足某些条件^(⁵⁵)。

清单 20-4-1 展示了示例函数 `Ch20_04_ex1()` 的源代码。该清单以 `struct Values` 的定义开头。请注意，该结构体包含两个基本类型和两个原子类型。接下来是 `thread1_func()` 的定义，其中包含一个简单的 `for` 循环，该循环反复将 `Values& v` 中的每个元素加一。

```cpp
//-------------------------------------------------------------------------
// Ch20_04_ex.cpp
//-------------------------------------------------------------------------
#include <iostream>
#include <thread>
#include <format>
#include <atomic>
#include <vector>
#include <array>
#include <functional>
#include "Ch20_04.h"
#include "THR.h"
struct Values
{
  int Ival {};
  double Dval {};
  std::atomic<int> IvalAtomic {};
  std::atomic<double> DvalAtomic {};
};
void thread1_func(Values& v, int n)
{
  for (int i = 0; i < n; ++i)
  {
    v.Ival += 1;
    v.Dval += 1.0;
    v.IvalAtomic += 1;
    v.DvalAtomic += 1.0;
  }
}
void Ch20_04_ex1()
{
  Values v {};
  std::println("std::atomic<int>::is_always_lock_free:    {:s}",
    std::atomic<int>::is_always_lock_free);
  std::println("std::atomic<double>::is_always_lock_free: {:s}",
    std::atomic<double>::is_always_lock_free);
  constexpr int n {100000};
  constexpr int n_threads {5};
  auto run_threads = [&v, n]()
  {
    {
      // elements of thread_pool default initialized, not actual threads
      std::array<std::jthread, n_threads> thread_pool {};
      // std::jthread::operator= performs move
      for (size_t i = 0; i < thread_pool.size(); ++i)
        thread_pool[i] = std::jthread(thread1_func, std::ref(v), n);
    }
    // all threads joined here
  };
  // run threads, print results
  run_threads();
  std::println("\nv.Ival:       {:7d}  v.Dval:       {:9.1f}", v.Ival, v.Dval);
  std::println("v.IvalAtomic: {:7d}  v.DvalAtomic: {:9.1f}",
    int(v.IvalAtomic), double(v.DvalAtomic));
  std::println("\nexpected result for all values: {:d}", n * n_threads);
}
```

清单 20-4-1 示例 `Ch20_04` – `Ch20_04_ex1()`

`Ch20_04_ex1()` 中的第一个代码块利用 `v.IvalAtomic.is_lock_free()` 和 `v.DvalAtomic.is_lock_free()` 来确定 `v.IvalAtomic` 和 `v.DvalAtomic` 的无锁状态。返回值为 `true` 表示指定的原子对象可以在不使用互斥锁或其他锁定机制的情况下进行锁定。无锁访问通常比替代方案更快。接下来的两个 `std::println()` 语句利用 `std::atomic<int>::is_always_lock_free` 和 `std::atomic<double>::is_always_lock_free` 来打印特定原子类的无锁状态。

## Ch20_04 示例解析

`Ch20_04_ex1()` 的中间部分包含启动 `n_thread` 个线程的代码。在 `run_threads()` 的顶部附近，语句 `std::array<std::jthread, n_threads> thread_pool {}` 实例化了一个容器，该容器可以容纳 `n_thread` 个 `std::jthread` 类型的对象。执行此语句后，`thread_pool` 的成员被默认初始化，但并非实际线程。随后的 `for` 循环创建了实际线程。执行语句 `thread_pool[i] = std::jthread(thread1_func, std::ref(v), n)` 首先创建一个新的 `std::jthread` 对象，然后将此对象移动到 `thread_pool[i]`。请注意，`run_threads` 中的线程创建代码位于一个独立的作用域中，这意味着它直到 `thread_pool` 中的所有线程都被 join 后才返回。

`Ch20_04_ex1()` 的最后一个代码块包含几个 `std::println()` 语句，这些语句在执行 `run_threads()` 后打印 `Values v` 的值。请注意，在结果部分中，原子值 `v.IvalAtomic` 和 `v.DvalAtomic` 是正确的，而非原子元素 `v.Ival` 和 `v.Dval` 是无效的。另外，请注意，最后的 `std::println()` 语句分别使用 `operator int()` 和 `operator double()` 来获取 `v.IvalAtomic` 和 `v.DvalAtomic` 的当前值。

您可能想知道，当执行相同的算术运算时，原子值和非原子值之间为何存在差异。原因如下。执行诸如 `x += 1` 这样的简单表达式需要处理器执行三个不同的操作：从内存中读取 `x` 的当前值，将该值加一，然后将结果写回内存。如果 `x` 是一个非原子值，一个线程可能正在执行加法，而另一个线程正在向 `x` 保存一个新值。为了解决这个问题，现代处理器架构（如 Arm 和 X86）包含了执行 `x += 1` 所涉及的三个步骤的指令，且没有任何中间操作。与非原子值相比，这样做需要稍长的时间才能完成，这就是为什么原子变量只应在存在数据竞争可能性时使用的原因。在处理器不支持原子内存操作的系统上，必须使用互斥锁或其他同步机制。

清单 20-4-2 展示了下一个 `std::atomic<T>` 示例的源代码。该清单以名为 `thread2_func()` 的函数定义开头。在使用 `std::this_thread::sleep_for()` 进行初始延迟后，`thread2_func()` 利用 `x += 1` 来更新 `std::atomic<int>& x`。下一条语句 `x.notify_one()` 发送一个通知，解除至少一个当前正在等待 `x` 值变化的线程的阻塞。

```cpp
void thread2_func(std::atomic& x, size_t delay_ms)
{
std::println("\nENTER thread2_func() | x: {:d}, delay_ms = {:d}", int(x), delay_ms);
std::this_thread::sleep_for(std::chrono::milliseconds(delay_ms));
// change value and send notification
x += 1;
x.notify_one();
std::this_thread::sleep_for(std::chrono::milliseconds(delay_ms));
std::println("EXIT thread2_func()  | x: {:d}, delay_ms = {:d}", int(x), delay_ms);
}
void Ch20_04_ex2()
{
constexpr size_t delay_ms {1000};
// launch test thread
constexpr int test_val1 {100};
std::atomic at_int1 {test_val1};
std::jthread thread2(thread2_func, std::ref(at_int1), delay_ms);
// wait for change notification
at_int1.wait(test_val1);
std::println("at_int1.wait() complete | at_int1: {:d}", int(at_int1));
}
// 清单 20-4-2
// 示例 Ch20_04 – Ch20_04_ex2()
```

在 `Ch20_04_ex2()` 中，当 `at_int1` 等于 `test_val1` 时，语句 `at_int1.wait(test_val1)` 会阻塞 `Ch20_04_ex2()` 的执行。在 `thread2_func()` 使用 `x.notify_one()` 之后，`Ch20_04_ex2()` 的执行恢复。需要注意的是，如果从未调用 `x.notify_one()`（或 `x.notify_all()`），`Ch20_04_ex2()` 将无限期地继续等待。

最后一个 `std::atomic<T>` 示例重点介绍了使用 `atomic<T>::notify_all()` 解锁多个线程。在清单 20-4-3 中，当 `std::atomic<bool>& x` 为 `false` 时，`thread3_func()` 使用 `x.wait(false)` 来阻塞进一步执行。

```cpp
void thread3_func(std::string name, std::atomic& x)
{
std::print("ENTER thread3_func() | name: {:s}, x: {:s}\n", name, bool(x));
x.wait(false);
std::print("recevied notification | name: {:s}\n", name);
// sleep_for_random_ms() 用于模拟 wait() 之后的工作
THR::sleep_for_random_ms(500, 1000);
std::print("EXIT thread3_func() | name: {:s}, x: {:s}\n", name, bool(x));
}
void Ch20_04_ex3()
{
// 使用 thread3_func 启动测试线程
std::atomic at_bool1 {};
std::array thread_pool {};
for (size_t i = 0; i < thread_pool.size(); ++i)
{
std::string name = std::format("thread{:02d}", i);
thread_pool[i] = std::jthread(thread3_func, name, std::ref(at_bool1));
}
// 留出时间让所有线程开始等待
std::this_thread::sleep_for(std::chrono::milliseconds(2000));
// 更改值并通知所有等待线程
at_bool1 = true;
at_bool1.notify_all();
std::println("Ch20_04_ex3() - after at_bool1.notify_all()");
// 所有线程在此处汇合
}
// Listing 20-4-3
// Example Ch20_04 – Ch20_04_ex3()
```

示例函数 `Ch20_04_ex3()` 通过使用 `thread3_func()` 启动十个线程来开始执行。请注意，`std::atomic<bool> at_bool1` 是通过引用传递给每个线程的。在使用 `std::this_thread::sleep_for(std::chrono::milliseconds(2000))` 短暂延迟后（该延迟为所有已启动线程开始执行留出时间），`Ch20_04_ex3()` 将 `at_bool1` 的值更改为 `true`。然后它调用 `at_bool1.notify_all()` 来通知所有十个等待线程。请注意，在结果部分中，线程恢复的顺序与启动顺序不同，这并不奇怪，因为 `notify_all()` 并未对等待线程规定任何恢复保证。以下是示例 Ch20_04 的结果：

```
----- Results for example Ch20_04 -----
----- Ch20_04_ex1() -----
v.IvalAtomic.is_lock_free(): true
v.DvalAtomic.is_lock_free(): true
std::atomic::is_always_lock_free:    true
std::atomic::is_always_lock_free: true
v.Ival:        277576  v.Dval:        273984.0
v.IvalAtomic:  500000  v.DvalAtomic:  500000.0
expected result for all values: 500000
----- Ch20_04_ex2() -----
ENTER thread2_func() | x: 100, delay_ms = 1000
at_int1.wait() complete | at_int1: 101
EXIT thread2_func()  | x: 101, delay_ms = 1000
----- Ch20_04_ex3() -----
ENTER thread3_func() | name: thread00, x: false
ENTER thread3_func() | name: thread05, x: false
ENTER thread3_func() | name: thread02, x: false
ENTER thread3_func() | name: thread03, x: false
ENTER thread3_func() | name: thread04, x: false
ENTER thread3_func() | name: thread06, x: false
ENTER thread3_func() | name: thread07, x: false
ENTER thread3_func() | name: thread09, x: false
ENTER thread3_func() | name: thread01, x: false
ENTER thread3_func() | name: thread08, x: false
recevied notification | name: thread08
Ch20_04_ex3() - after at_bool1.notify_all()
recevied notification | name: thread01
recevied notification | name: thread00
recevied notification | name: thread07
recevied notification | name: thread06
recevied notification | name: thread04
recevied notification | name: thread03
recevied notification | name: thread05
recevied notification | name: thread09
recevied notification | name: thread02
EXIT thread3_func() | name: thread00, x: true
EXIT thread3_func() | name: thread08, x: true
EXIT thread3_func() | name: thread02, x: true
EXIT thread3_func() | name: thread01, x: true
EXIT thread3_func() | name: thread05, x: true
EXIT thread3_func() | name: thread06, x: true
EXIT thread3_func() | name: thread03, x: true
EXIT thread3_func() | name: thread09, x: true
EXIT thread3_func() | name: thread04, x: true
EXIT thread3_func() | name: thread07, x: true
```

本节中的示例使用 `std::atomic<T>` 变量执行了简单的加法和赋值操作。`std::atomic<T>` 的实例还支持其他一些基本操作，包括 `operator-=`、`operator++`、`operator--`、`operator&=`、`operator|=` 和 `operator^=`。浮点原子类型可以使用 `operator=+` 和 `operator-=`，而其他运算符仅对整数类型有效。附录 B 列出了一些参考资料，您可以查阅这些资料以获取有关这些及其他 `std::atomic<T>` 运算符和成员函数的更多信息。

## 多线程算法

多线程经常用于加速计算密集型算法的性能。信号处理领域中的一种此类算法称为卷积。一维离散卷积可以使用以下公式计算：

![$$ y\left[i\right]={\sum}_{k=-M}^Mx\left[i-k\right]g\left[k\right]\kern1em i=0,1,\dots N-1 $$](images/620057_1_En_20_Chapter/620057_1_En_20_Chapter_TeX_Equa.png)

在此公式中，*x* 是输入信号，*y* 是输出信号，*g* 是响应信号或卷积核。求和索引变量 *M* = ⌊*N*[*g*]/2⌋，其中 *N*[*g*] 是卷积核的大小。本书中的源代码示例假设 *N*[*g*] 是大于或等于 3 的奇数。图 20-1 说明了使用输入信号点 *x*[*i*] 和五元素卷积核 *g* 计算 *y*[*i*] 的过程。请注意，在此图中，卷积核 *g* 是反转的，而卷积方程反转的是输入信号 *x*；由于卷积在代数上是可交换的，因此两种形式都是正确的。

![](img/620057_1_En_20_Fig1_HTML.jpg)

图 20-1 一维离散卷积信号点 *y*[*i*] 的计算

对采样的数字信号进行平滑处理以降低噪声是卷积在信号处理中的一个常见用例。图 20-2 中的上图显示了一个包含明显噪声的原始数据信号。同一图中的下图显示了使用近似低通（或高斯）滤波器的卷积核应用平滑算子后的信号。离散一维卷积的计算是计算密集型的，尤其是对于大型信号数组。使用多个线程执行此计算通常会显著提高性能，您很快就会看到。

![](img/620057_1_En_20_Fig2_HTML.jpg)

图 20-2 原始输入数据信号（上图）及其平滑版本（下图）

本节中的源代码示例名为 Ch20_05，说明了如何编写多线程卷积算法。此示例中演示的并发类和算法也可用于编写其他类型的多线程算法。示例 Ch20_05 使用了一个名为 `ConvData` 的数据结构，该结构保存输入和输出信号数组。它还定义了一些您很快就会看到的成员函数。`ConvData` 中的大部分代码与生成合成测试信号以及将结果写入输出文件有关。为了节省篇幅，本节中的列表仅显示 `ConvData` 中与并发和卷积算法直接相关的代码。`ConvData` 的完整源代码位于 `Common/ConvData.h` 中。

列表 20-5-1-1 显示了一个名为 `init_conv_data()` 的通用初始化函数的源代码。此函数的执行从实例化 `ConvData<fp_t> cd(num_rs)` 开始。变量 `num_rs` 表示用于生成测试输入信号的原始信号数量。

### 清单 20-5-1-1 示例 Ch20_05 – `init_conv_data()`

```cpp
//-------------------------------------------------------------------------
// Ch20_05_ex.cpp
//-------------------------------------------------------------------------
#include <iostream>
#include <vector>
#include <valarray>
#include "Ch20_05.h"
#include "BmTimer.h"
#include "ConvData.h"

using fp_t = float;

ConvData init_conv_data(fp_t end_time, std::valarray<fp_t>& kernel)
{
    constexpr size_t num_rs {3};
    ConvData cd(num_rs);

    // 生成测试信号
    cd.StartTime = fp_t {0.0};
    cd.EndTime = end_time;
    cd.StepTime = fp_t {1.0 / 256.0};
    cd.Amplitudes  = std::valarray<fp_t> {fp_t{1.0}, fp_t{0.8},  fp_t{1.20}};
    cd.Frequencies = std::valarray<fp_t> {fp_t{5.0}, fp_t{9.0},  fp_t{14.0}};
    cd.PhaseAngles = std::valarray<fp_t> {fp_t{0.0}, fp_t{60.0}, fp_t{90.0}};
    cd.generate_signal_x(true);
    std::println("SignalX.size(): {:d}", cd.SignalX.size());

    // 生成卷积核
    kernel = std::valarray<double>
    { 1.0 / 64.0, 6.0 / 64.0, 15.0 / 64.0,
      20.0 / 64.0,
      15.0 / 64.0, 6.0 / 64.0, 1.0 / 64.0 };

    return cd;
}
```

结构体 `ConvData` 包含以下数据属性：

```cpp
// 信号数组
std::valarray<T> SignalX {};                 // 输入信号数组
std::valarray<T> SignalY {};                 // 输出信号数组
// 原始信号数据（用于初始化 SignalX）
size_t NumRs {};                             // 原始信号数量
T StartTime {};                              // 原始信号起始时间
T EndTime {};                                // 原始信号结束时间
T StepTime {};                               // 原始信号时间步长
std::valarray<T> Amplitudes {};              // 原始信号振幅
std::valarray<T> Frequencies {};             // 原始信号频率
std::valarray<T> PhaseAngles {};             // 原始信号相位角
std::vector<std::valarray<T>> RawSignals {}; // 用于构建 SignalX 的原始信号
```

在 `init_conv_data()` 中，执行 `cd.generate_signal_x(true)` 会生成输入信号 `cd.SignalX`。该信号通过将三个离散正弦波形（使用不同的振幅、频率和相位角）相加而成。参数值 `true` 表示生成的信号中应包含随机加性噪声。调用 `cd.generate_signal_x()` 之前的语句定义了波形的参数。由 `cd.generate_signal_x()` 生成的 `cd.SignalX` 与图 20-2 的顶部图非常相似。`init_conv_data()` 的最后一个代码块实例化了一个七元素离散卷积核，该核近似于一个低通滤波器。

### 清单 20-5-1-2 示例 Ch20_05 – `Ch20_05_ex1()`

清单 20-5-1-2 展示了示例函数 `Ch20_05_ex1()` 的源代码。该函数的开头代码块使用 `init_conv_data()` 来初始化 `ConvData<fp_t> cd` 和 `std::valarray<fp_t> kernel`。接下来的三个代码块利用 `ConvData<fp_t>::convolve()` 分别使用一个、三个和七个线程执行卷积。每次卷积的结果都会保存到一个 CSV 文件中，以验证每次执行是否都得到相同的 `cd.SignalY` 结果。

```cpp
void Ch20_05_ex1()
{
    // 初始化卷积数据结构
    std::valarray<double> kernel {};
    ConvData cd = init_conv_data(1.0, kernel);

    // 使用 1 个线程执行卷积
    ConvData::convolve(cd, kernel, 1);
    cd.save_data("ch20_05_ex1_cd_data-a.csv");

    // 使用 3 个线程执行卷积
    ConvData::convolve(cd, kernel, 3);
    cd.save_data("ch20_05_ex1_cd_data-b.csv");

    // 使用 7 个线程执行卷积
    ConvData::convolve(cd, kernel, 7);
    cd.save_data("ch20_05_ex1_cd_data-c.csv");
}
```

### 清单 20-5-1-3 示例 Ch20_05 – 卷积计算代码

清单 20-5-1-3 展示了来自 `ConvData` 的卷积计算代码。`Convolve<T>::convolve()` 的开头语句验证了关键的卷积大小参数。如果 `num_threads == 1`，`convolve()` 会直接执行 `ConvData::convole_thread()`，因为无需显式启动任何额外的线程。

```cpp
static void convolve(
    ConvData& cd, const std::valarray<double>& kernel, size_t num_threads = 1)
{
    size_t ss = cd.SignalX.size();
    size_t ks = kernel.size();
    size_t ks2 = ks / 2;
    if (ks  thread_pool(num_threads);
    for (size_t i = 0; i < num_threads; ++i)
    {
        size_t npts = ss / num_threads;
        size_t ib = i * npts + ks2;
        size_t ie = (i + 1) * npts + ks2;
        if (i == (num_threads - 1))
            ie = ss - ks2;
        pool.submit_task([=, &cd]() {
            ConvData::convolve_thread(cd, kernel, ib, ie);
        });
    }
    pool.wait_for_completion();
}

template <typename T>
void convolve_thread(
    ConvData& cd, const std::valarray<T>& kernel, size_t ib, size_t ie)
{
    try
    {
        size_t ks = kernel.size();
        size_t ks2 = ks / 2;

        // 创建 kernel 的反向副本
        std::valarray<T> kernel_rev(ks);
        std::ranges::reverse_copy(kernel, std::begin(kernel_rev));

        // 使用 SignalX [ib, ie) 执行卷积
        for (size_t i = ib; i < ie; ++i)
        {
            T y_val {};
            for (size_t k = 0; k < ks; ++k)
                y_val += cd.SignalX[i - ks2 + k] * kernel_rev[k];
            cd.SignalY[i] = y_val;
        }
    }
    catch (const std::exception& ex)
    {
        std::println("Exception occured in convolve_thread");
        std::println("{:s}", ex.what());
    }
}
```

接下来的代码块计算每个线程将处理的信号点数。请注意，如果 `npts` 不是 `num_threads` 的整数倍，则第一个线程的点数会进行调整以包含任何剩余的点。`ConvData::convolve()` 的最后一个代码块包含一个 `for` 循环，该循环启动 `num_threads` 个线程来执行 `ConvData::convole_thread()`。请注意，每个执行线程都使用区间 `[ib, ie)` 指定的 `ConvData::SignalX` 中的点进行计算。

同样在清单 20-5-1-3 中展示的函数 `ConvData::convolve_thread()`，在指定区间上实现了先前定义的一维离散卷积方程。请注意，在计算 `for` 循环之前，`ConvData::convolve_thread()` 创建了 `kernel` 的反向副本。这样做简化了 `for` 循环中的索引。

# 多线程与并发编程

之前未讨论的一个主题是，如果正在执行的线程抛出异常会发生什么。如果正在执行的线程抛出一个未被捕获的异常，则会调用`std::terminate()`。如何处理抛出的异常通常是特定于应用程序的问题。函数`ConvData::convolve_thread()`仅打印一条错误消息，但对于生产代码，应采用更健壮的解决方案。

清单 20-5-2 展示了示例`Ch20_05_ex2()`的源代码。该函数利用类`BmTimer`（参见清单 16-5-1-2）来测量基于线程数的卷积性能。

```
void Ch20_05_ex2()
{
std::println("example Ch20_05_ex2() is running, please wait ");
// 初始化卷积数据结构
std::valarray kernel {};
ConvData cd = init_conv_data(250'000.0, kernel);
// 使用稳定时钟初始化 BmTimer
constexpr size_t num_iter {40};
constexpr size_t num_threads_max {8};
BmTimerSteadyClk bm_timer(num_iter, num_threads_max);
// 运行测试卷积
for (size_t i = 0; i ::convolve(cd, kernel, j + 1);
bm_timer.stop(i, j);
}
std::cout << '.' << std::flush;
}
// 将测量结果保存到 CSV 文件
std::println("");
std::string fn {"Ch20_05_ex2-results.csv"};
bm_timer.save_to_csv(fn, "{:.2f}", BmTimerSteadyClk::EtUnit::MilliSec);
std::println("Benchmark times save to file {:s}", fn);
}
```
清单 20-5-2
示例 `Ch20_05` – `Ch20_05_ex2()`

图 20-3 汇总了在两台不同测试计算机上执行`Ch20_05_ex2()`的数据。测试计算机 #1 的处理器包含 8 个核心/16 个线程，而测试计算机 #3 的处理器支持 4 个核心/4 个线程。对于测试计算机 #1，当线程数增加到四个时，性能显著提升，此后提升速度放缓。对于测试计算机 #3，在一到四个线程时观察到类似的趋势。然而，由于处理器仅支持四个并发线程，此后性能开始下降。本示例的主要启示是，算法设计决策应再次基于在代表性硬件平台上进行的真实基准测试时间测量，而非毫无根据的推测。

![图 20-3 使用多线程的卷积算法执行时间](img/620057_1_En_20_Fig3_HTML.jpg)

## 总结

以下是本章的关键学习要点：

*   命名空间`std`中定义的大多数算法都支持执行策略。执行策略规定了算法在执行过程中允许使用的并行类型。

*   使用执行策略时，程序员负责处理任何潜在的数据竞争条件或死锁场景。

*   `std::mutex`限制对通常操作共享资源的临界区代码的访问。互斥锁被广泛用于防止竞争条件，并确保在给定时刻只有一个线程可以访问共享资源。

*   线程是可以在处理器上执行的独立指令序列。并发支持库包含线程类`std::thread`和`std::jthread`。后者支持自动汇合和停止请求。

*   原子操作是对原子对象执行的操作，其执行允许在不被中断的情况下完成。原子操作促进了无需互斥锁或其他同步对象的无锁并发编程。原子对象的主模板是`std::atomic<T>`。

*   通过将工作负载分配到多个线程上，可以显著提高计算密集型算法的性能。生产代码中使用的算法线程数应通过具有代表性的基准测试时间测量来确定。

脚注 1   2   3   4