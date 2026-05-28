
# 21. 并发 – 第二部分

本章是前一章的延续。它涵盖了与 C++ 并发相关的其他类和算法，包括：

*   信号量
*   闩锁
*   条件变量
*   期值

与前一章类似，本章的讨论和源代码示例重点介绍了 C++ 并发支持库中常用于创建工作线程以执行后台算法的元素。

## 信号量

信号量是一种同步原语，用于协调对共享资源的并发访问。C++ 信号量与互斥锁的主要区别在于，后者只能由锁定该互斥锁的同一线程解锁。而信号量可以由不同的线程锁定和解锁。

并发支持库提供了两种不同类型的信号量：`std::binary_semaphore` 和 `std::counting_semaphore`。`std::binary_semaphore` 是一种仅支持两种状态的信号量。`std::counting_semaphore` 包含一个内部计数器，该计数器在获取操作期间递减，在释放操作时递增。如果线程在其内部计数器为零时尝试获取 `std::counting_semaphore`，则该线程会被阻塞。

清单 21-1-1 展示了示例 `Ch21_01_ex1()` 的源代码。此示例详细说明了如何使用 `std::binary_semaphore` 作为线程启动-停止信号。在清单 21-1-1 的顶部附近是 `struct BinSemVec<T>` 的定义。请注意，此结构包含两个名为 `Sem1` 和 `Sem2` 的 `std::binary_semaphore`。另外，请注意这两个信号量都是默认初始化的，这意味着它们处于已获取状态。`BinSemVec<T>` 的实例还持有一个名为 `Vec` 的 `std::vector<T>`，该向量通过 `std::ranges::iota(Vec, 0)` 在构造函数中初始化。

```
//-------------------------------------------------------------------------
// Ch21_01_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include "Ch21_01.h"
#include "MT.h"
#include "MTH.h"
#include "THR.h"
template  struct BinSemVec
{
BinSemVec() = delete;
explicit BinSemVec(size_t vec_size)
{
Vec.resize(vec_size);
#ifdef __cpp_lib_ranges_iota        // C++23
std::ranges::iota(Vec, 0);
#else
std::iota(Vec1.begin(), Vec1.end(), 0);
#endif
}
static void thread_proc(BinSemVec& bin_sem_vec)
{
std::print("\n 等待获取 Sem1\n");
bin_sem_vec.Sem1.acquire();
// 添加睡眠周期以模拟长时间处理
THR::sleep_for_random_ms(1000, 1500);
std::ranges::transform(bin_sem_vec.Vec, bin_sem_vec.Vec.begin(),
[](T x) { return x * x; });
std::print("\n 释放 Sem2\n");
bin_sem_vec.Sem2.release();
}
std::vector Vec {};                  // 测试向量
std::binary_semaphore Sem1 {0};         // 线程启动信号
std::binary_semaphore Sem2 {0};         // 线程结束信号
};
void Ch21_01_ex1()
{
const char* fmt = "{:5d} ";
constexpr size_t epl_max {12};
// 实例化 BinSemVec
BinSemVec bin_sem_vec1(24);
MT::print_ctr("\nbin_sem_vec1.Vec (初始值):\n",
bin_sem_vec1.Vec, fmt, epl_max);
// 启动 thread_proc
std::println("\n 启动 thread_proc");
std::jthread thread1(BinSemVec::thread_proc, std::ref(bin_sem_vec1));
THR::sleep_for_random_ms(1000, 1500);
bin_sem_vec1.Sem1.release();
// 等待 Sem2
std::println("\n 等待获取 Sem2");
bin_sem_vec1.Sem2.acquire();
MT::print_ctr("\nbin_sem_vec1.Vec (处理后):\n",
bin_sem_vec1.Vec, fmt, epl_max);
}
清单 21-1-1
示例 Ch21_01 – Ch21_01_ex1()
```

`BinSemVec<T>` 的主要组成部分是其 `static` 成员函数 `thread_proc(BinSemVec<T>& bin_sem_vec)` 的定义。在初始的 `std::print()` 之后，`thread_proc()` 调用 `bin_sem_vec.Sem1.acquire()` 来获取 `Sem1`。在获取 `Sem1` 之后，使用 `THR::sleep_for_random(1000, 1500)`（参见清单 20-3-3）和 `std::ranges::transform()` 执行一个模拟算法。`thread_proc()` 的最后一条语句 `bin_sem_vec.Sem2.release()` 释放了 `Sem2`。这通知启动 `thread_proc()` 的线程其执行已完成。

清单 21-1-1 中还展示了示例函数 `Ch21_01_ex1()`，其执行始于实例化 `BinSemVec<int> bin_sem_vec1(24)`。在下一个代码块中，`Ch21_01_ex1()` 利用 `std::jthread thread1(BinSemVec<int>::thread_proc`, `std::ref(bin_sem_vec1))` 启动一个新线程。经过一段随机延迟后，`bin_sem_vec1.Sem1.release()` 释放 `Sem1`。该表达式的执行会解除 `thread_proc()` 的阻塞。随后，函数 `Ch21_01_ex1()` 执行 `bin_sem_vec1.Sem2.acquire()`，这会阻塞 `Ch21_01_ex1()` 的进一步执行，直到 `thread_proc()` 释放 `Sem2`。

下一个示例函数演示了如何使用 `std::counting_semaphore`。计数信号量的典型用例是调节有限资源的使用。例如，假设一个服务器每次收到客户端请求时都会启动一个新线程。为了防止系统过载，服务器可以使用 `std::counting_semaphore` 来限制并发执行线程的最大数量。

在清单 21-1-2 中，`count_primes_thread()` 统计 [`begin`, `end`) 区间内的质数数量。在该函数末尾，执行 `cs.release()` 会释放 `std::counting_semaphore<>& cs`。这使得 `Ch21_01_ex2()` 能够启动另一个线程。


void count_primes_thread(std::string name, int begin, int end, int& count,
std::counting_semaphore& cs)
{
std::print("{:s} - ENTER count_primes_thread()\n", name);
std::print("{:s} - counting primes between [{:d}, {:d})\n", name, begin, end);
// 统计质数
count = 0;
for (int i = begin; i  threads(num_total_threads);   // 线程池
std::vector names(num_total_threads);      // 线程名称
std::vector counts(num_total_threads);             // 质数计数
// 用于限制活动线程数量的计数信号量
std::counting_semaphore cs(num_active_threads_max);
// 用于计数范围的变量
constexpr int step {25000};
int begin {};
int end {step};
size_t i {};
while (i < threads.size())
{
if (!cs.try_acquire_for(std::chrono::milliseconds(5)))
std::println("cs.try_acquire_for() time out occurred");
else
{
// 启动线程统计 [begin, end) 区间内的质数
names[i] = std::format("Thread{:02d}", i);
threads[i] = std::jthread(count_primes_thread, names[i], begin, end,
std::ref(counts[i]), std::ref(cs));
begin = end;
end += step;
++i;
}
}
// 等待所有线程完成
for (auto& thread : threads)
thread.join();
// 打印结果
begin = 0;
end = step;
std::println("");
for (size_t i = 0; i < threads.size(); ++i)
{
std::println("{:10s}: [{:8d}, {:8d}) = {:5d}  ",
names[i], begin, end, counts[i]);
begin = end;
end += step;
}
}
```

清单 21-1-2
示例 Ch21_01 – `Ch21_01_ex2()`

函数 `Ch21_01_ex2()` 以定义 `num_total_threads` 和 `num_active_threads_max` 开始。前者指定要启动的线程总数，而后者表示活动线程的最大数量。在定义了各种线程池和数据向量之后，`Ch21_01_ex2()` 利用 `std::counting_semaphore<> cs(num_active_threads_max)` 实例化一个计数信号量。构造函数参数 `num_active_threads_max` 表示 `cs` 支持的最大活动获取次数。

在 `Ch21_01_ex2()` 的 `while` 循环内部，执行 `cs.try_acquire_for(std::chrono::milliseconds(5))` 尝试获取计数信号量 `cs`。如果尝试在指定时间内未能成功，则当前有 `num_active_threads_max` 个线程正在执行。如果 `cs.try_acquire_for(std::chrono::milliseconds(5))` 成功获取了 `cs`，则 `Ch21_01_ex2()` 使用 `std::jthread(count_primes_thread, names[i], begin, end, std::ref(counts[i]), std::ref(cs))` 启动另一个线程。

`Ch21_01_ex2()` 中倒数第二个代码块包含一个范围 `for` 循环，该循环执行一系列 `join()` 以确保所有已启动的线程完成。最后一个代码块打印 `std::vector<int> counts` 中的质数计数。示例 Ch21_01 的结果如下所示。请注意在执行 `cs.try_aquire_for()` 期间发生的超时次数，这在其他系统上可能有所不同。

## 锁存器

```
----- 示例 Ch21_01 的结果 -----
----- Ch21_01_ex1() -----
bin_sem_vec1.Vec (初始值):
0     1     2     3     4     5     6     7     8     9    10    11
12    13    14    15    16    17    18    19    20    21    22    23
启动 thread_proc
等待获取 Sem1
等待获取 Sem2
释放 Sem2
bin_sem_vec1.Vec (处理后):
0     1     4     9    16    25    36    49    64    81   100   121
144   169   196   225   256   289   324   361   400   441   484   529
----- Ch21_01_ex2() -----
Thread00 - ENTER count_primes_thread()
Thread00 - 统计 [0, 25000) 之间的质数
Thread01 - ENTER count_primes_thread()
Thread01 - 统计 [25000, 50000) 之间的质数
Thread02 - ENTER count_primes_thread()
Thread02 - 统计 [50000, 75000) 之间的质数
cs.try_acquire_for() 发生超时
cs.try_acquire_for() 发生超时
cs.try_acquire_for() 发生超时
Thread02 - EXIT count_primes_thread()
Thread01 - EXIT count_primes_thread()
Thread00 - EXIT count_primes_thread()
Thread03 - ENTER count_primes_thread()
Thread03 - 统计 [75000, 100000) 之间的质数
Thread05 - ENTER count_primes_thread()
Thread05 - 统计 [125000, 150000) 之间的质数
Thread04 - ENTER count_primes_thread()
Thread04 - 统计 [100000, 125000) 之间的质数
cs.try_acquire_for() 发生超时
cs.try_acquire_for() 发生超时
cs.try_acquire_for() 发生超时
Thread04 - EXIT count_primes_thread()
Thread05 - EXIT count_primes_thread()
Thread03 - EXIT count_primes_thread()
Thread06 - ENTER count_primes_thread()
Thread06 - 统计 [150000, 175000) 之间的质数
Thread07 - ENTER count_primes_thread()
Thread07 - 统计 [175000, 200000) 之间的质数
Thread08 - ENTER count_primes_thread()
Thread08 - 统计 [200000, 225000) 之间的质数
cs.try_acquire_for() 发生超时
cs.try_acquire_for() 发生超时
cs.try_acquire_for() 发生超时
Thread07 - EXIT count_primes_thread()
Thread06 - EXIT count_primes_thread()
Thread10 - ENTER count_primes_thread()
Thread10 - 统计 [250000, 275000) 之间的质数
Thread09 - ENTER count_primes_thread()
Thread09 - 统计 [225000, 250000) 之间的质数
cs.try_acquire_for() 发生超时
Thread08 - EXIT count_primes_thread()
Thread11 - ENTER count_primes_thread()
Thread11 - 统计 [275000, 300000) 之间的质数
Thread10 - EXIT count_primes_thread()
Thread09 - EXIT count_primes_thread()
Thread11 - EXIT count_primes_thread()
Thread00  : [       0,    25000) =  2762
Thread01  : [   25000,    50000) =  2371
Thread02  : [   50000,    75000) =  2260
Thread03  : [   75000,   100000) =  2199
Thread04  : [  100000,   125000) =  2142
Thread05  : [  125000,   150000) =  2114
Thread06  : [  150000,   175000) =  2068
Thread07  : [  175000,   200000) =  2068
Thread08  : [  200000,   225000) =  2036
Thread09  : [  225000,   250000) =  2024
Thread10  : [  250000,   275000) =  1994
Thread11  : [  275000,   300000) =  1959
```

从 C++20 开始，并发支持库新增了两个线程协调类：`std::latch` 和 `std::barrier`。`std::latch` 可用于阻塞一组线程，直到预期数量的线程到达该锁存器。一旦发生这种情况，所有被阻塞的线程都将解除阻塞。`std::latch` 是一种一次性使用的线程协调机制，其内部计数器在构造时设置，之后无法增加或重置。`std::barrier` 与 `std::latch` 类似，但其内部计数器可以重置，这便于对象的复用。

清单 21-2-1 展示了示例 Ch21_02 的源代码，演示了 `std::latch` 的使用。在清单 21-2-1 的顶部附近是 `struct CountPrimesThread` 的定义。该结构体包含了使用多个后台线程和两个 `std::latch` 来统计素数所需的所有计算元素。

```
//-------------------------------------------------------------------------
// Ch21_02_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include "Ch21_02.h"
#include "MTH.h"
#include "THR.h"
struct CountPrimesThread
{
CountPrimesThread() = delete;
explicit CountPrimesThread(const char* name, int begin, int end) :
Name(name), Begin(begin), End(end) {};
static void thread_proc(CountPrimesThread& cpt, std::latch& start_latch,
std::latch& finish_latch)
{
std::print("{:s} - ENTER thread_proc()\n", cpt.Name);
std::print("{:s} - waiting for start_latch\n", cpt.Name);
// 等待锁存器
start_latch.arrive_and_wait();
//
cpt.Count = 0;
std::print("{:s} - counting primes between [{:d}, {:d})\n",
cpt.Name, cpt.Begin, cpt.End);
for (int i = cpt.Begin; i  cpts
{
CountPrimesThread {"CPT0",           0,   50'000'001},
CountPrimesThread {"CPT1",  50'000'000,   75'000'001},
CountPrimesThread {"CPT2",  75'000'000,  175'000'001},
CountPrimesThread {"CPT3", 175'000'000,  250'000'001}
};
// 线程启动和完成锁存器
std::latch start_latch(cpts.size() + 1);
std::latch finish_latch(cpts.size());
// 启动线程
for (size_t i = 0; i < cpts.size(); ++i)
{
cpts[i].Thread = std::jthread(CountPrimesThread::thread_proc,
std::ref(cpts[i]), std::ref(start_latch), std::ref(finish_latch));
}
// 开始执行线程
THR::sleep_for_random_ms(50, 75);
start_latch.count_down();
// 等待完成锁存器发出所有线程完成的信号
std::println("Ch21_02_ex1() - waiting for finish_latch");
finish_latch.wait();
std::println("Ch21_02_ex1() - all threads finished\n");
for (size_t i = 0; i < cpts.size(); ++i)
{
std::println("Name: {:6s}  Begin: {:10d}  End: {:10d}  Count: {:10d}",
cpts[i].Name, cpts[i].Begin, cpts[i].End, cpts[i].Count);
}
}
清单 21-2-1
示例 Ch21_02 – Ch21_02_ex1()
```

`struct CountPrimeThread` 的主要元素是 `static` 成员函数 `thread_proc(CountPrimesThread& cpt, std::latch& start_latch, std::latch& finish_latch)`。在此函数中，执行 `start_latch.arrive_and_wait()` 会原子性地将 `start_latch` 中的内部计数器减一，并阻塞 `thread_proc()` 的进一步执行，直到 `start_latch` 的计数器等于零。在统计 `[cpt.Begin, cpt.End)` 之间素数的 `for` 循环之后，`thread_proc()` 使用 `finish_latch.count_down()` 将 `finish_latch` 的内部计数器减一，而不会阻塞。

`Ch21_02_ex1()` 的开头代码块包含语句 `std::array<CountPrimesThread, 4> cpts`，该语句实例化了四个 `CountPrimeThread` 实例。请注意，每个线程在其统计范围内使用了不同的值。随后的代码块包含了锁存器对象 `std::latch start_latch(cpts.size() + 1)` 和 `std::latch finish_latch(cpts.size()``)` 的定义。在这些表达式中，构造函数参数指定了 `std::latch` 内部计数器的初始值。`start_latch` 多一个计数的原因稍后将解释。

`Ch21_02_ex1()` 中的下一个代码块使用 `for` 循环启动了 `cpts.size()` 个线程。请注意，对 `start_latch` 和 `finish_latch` 的引用都传递给了 `CountPrimeThread::thread_proc()`。在使用 `THR::sleep_for_random_ms(50, 75)` 短暂延迟后，`Ch21_02_ex1()` 使用 `start_latch.count_down()` 来解除所有已启动线程的阻塞。回想一下，`CountPrimeThread::thread_proc()` 调用了 `start_latch.arrive_and_wait()` 来阻塞执行，直到 `start_latch` 的内部计数器达到零。在当前示例中，当 `Ch21_02_ex3()` 执行 `start_latch.count_down()` 时，这种情况就会发生。现在，`start_latch` 多一个计数的原因应该显而易见了。

`Ch21_02_ex1()` 中的最后一个代码块使用 `finish_latch.wait()` 来阻塞进一步执行，直到 `finish_latch` 的内部计数器达到零。这发生在所有 `cpts` 活动线程在 `CountPrimesThread::thread_proc()` 中执行 `finish_latch.count_down()` 之后。以下是示例 Ch21_02 的结果：

## 条件变量

条件变量是一种同步原语，它会阻塞线程的执行，直到另一个线程通知它预设条件已满足或发生超时。`std::condition_variable` 的实例需要一个 `std::mutex` 来执行其操作。条件变量通常用于表示某个事件的发生。一个典型用例是生产者-消费者模型，其中一个线程生成数据，而另一个线程处理这些数据，如源代码示例 `Ch21_03` 所示。

清单 21-3-1-1 展示了 `struct ConditionVarDemo` 的声明。该结构体中的第一组项——`Mutex`、`ConditionVar`、`DataReady` 和 `NoMoreData`——在示例 `Ch21_03` 中用于生成和检测事件。接下来的三个项 `Airports`、`Distances` 和 `Units` 表示生成和处理的数据。成员 `RngSeed` 用作随机数生成器的种子值。

```cpp
//-------------------------------------------------------------------------
// Ch21_03_ex.cpp
//-------------------------------------------------------------------------
#include
#include
#include
#include
#include
#include
#include
#include "Ch21_03.h"
#include "Airport.h"
#include "THR.h"
struct ConditionVarDemo
{
// 事件信号
std::mutex Mutex {};
std::condition_variable ConditionVar {};
bool NoMoreData {};
bool DataReady {};
// 生成的数据
std::vector Airports {};
std::vector Distances {};
Airport::GeoCoord::Units Units {};
// 其他数据
unsigned int RngSeed {};
};
```
*清单 21-3-1-1 示例 `Ch21_03` – `ConditionVarDemo`*

数据生成函数 `generate_data()` 如清单 21-3-1-2 所示，它使用一个简单的 `for` 循环生成多组数据。在这个 `for` 循环中，第一个代码块执行 `airports = get_random_airports(n, cvd.RngSeed + n)`，以获取一个包含 `n` 个随机 `Airport` 对象的 `std::vector<Airport>`。下一条语句 `auto distances = calc_distance_matrix(airports, cvd.Units)` 构建了容器 `airports` 中所有 `Airport` 对象的 `n` ⨯ `n` 距离矩阵。`get_random_airports()` 和 `calc_distance_matrix()` 的源代码未在清单中显示，但位于 `Ch21_03_misc.cpp` 中。

```cpp
static void generate_data(ConditionVarDemo& cvd)
{
std::print("\nENTER generate_data\n");
for (unsigned int n = 3; n < lock(cvd.Mutex);
cvd.Airports = std::move(airports);
cvd.Distances = std::move(distances);
cvd.DataReady = true;
}
// 发送数据就绪通知
// （添加睡眠以模拟随机处理延迟）
cvd.ConditionVar.notify_one();
THR::sleep_for_random_ms(250, 500);
}
// 发送数据结束信号
{
std::lock_guard lock(cvd.Mutex);
cvd.NoMoreData = true;
}
cvd.ConditionVar.notify_one();
THR::sleep_for_random_ms(25, 50);
std::print("\nEXIT  generate_data\n");
}
```
*清单 21-3-1-2 示例 `Ch21_03` – `generate_data()`*

`generate_data()` 中的下一个代码块具有明确的作用域，它使用 `std::lock_guard<std::mutex> lock(cvd.Mutex)` 来锁定 `ConditionVarDemo cvd` 中的事件信号互斥量。这允许安全地执行后续两条语句 `cvd.Airports = std::move(airports)` 和 `cvd.Distances = std::move(distances)`。在数据移动之后，`cvd.DataReady` 被设置为 `true`，其原因将在后面解释。`generate_data()` 的 `for` 循环中的最后一个代码块执行 `cvd.ConditionVar.notify_one()`，该函数通知执行 `process_data()` 的线程有新数据已生成。

`generate_data()` 中的最后一个代码块锁定互斥量 `cvd.Mutex` 并将 `cvd.NoMoreData` 设置为 `true`。函数 `process_data()` 利用此标志来终止其 `for` 循环。执行 `cvd.ConditionVar.notify_one()` 会通知 `process_data()` 此更改。

清单 21-3-1-3 展示了 `process_data()` 的源代码。在此函数的 `while` 循环中，有一个带作用域的代码块，其第一条语句 `std::unique_lock<std::mutex> lk(cvd.Mutex)` 获取了互斥量 `cvd.Mutex` 的控制权。

# process_data 函数

```
static void process_data(ConditionVarDemo& cvd)
{
std::print("\nENTER process_data\n");
// 其他数据项
bool done {};
std::vector airports {};
std::vector distances {};
std::string units {"Uknown"};
if (cvd.Units == Airport::GeoCoord::Units::mi)
units = "Miles";
else if (cvd.Units == Airport::GeoCoord::Units::km)
units = "Kilometers";
while (!done)
{
{
// 等待事件
std::unique_lock lk(cvd.Mutex);
cvd.ConditionVar.wait(lk,
[&cvd] { return cvd.NoMoreData || cvd.DataReady; });
if (cvd.NoMoreData)
done = true;
else
{
cvd.DataReady = false;
airports = std::move(cvd.Airports);
distances = std::move(cvd.Distances);
}
}
// 上述锁已释放，generate_data() 现在可以再次加锁
if (!done)
{
std::string title = std::format(
"---- 距离矩阵 ({:d} 个机场，单位 {:s}) -----", airports.size(),
units);
print_distance_matrix(title, airports, distances);
}
}
std::print("\nEXIT  process_data\n");
}
```

### 清单 21-3-1-3 示例 Ch21_03 – `process_data()`

在执行 `cvd.ConditionVar.wait(lk, [&cvd] { return cvd.NoMoreData || cvd.DataReady})` 期间，`process_data()` 会被阻塞，直到 `cvd.NoMoreData` 或 `cvd.DataReady` 变为 `true`。如果 `cvd.NoMoreData` 为 `true`，则 `process_data()` 的 `while` 循环终止。如果 `cvd.DataReady` 为 `true`，则执行 `airports = std::move(cvd.Airports)` 和 `distances = std::move(cvd.Distances)`，将之前生成的数据从 `cvd` 移动到本地容器中，以便稍后由 `print_distance_matrix()` 打印。请注意，此函数是在带作用域的代码块外部调用的，这意味着 `cvd.Mutex` 不再被锁定。这使得 `generate_data()` 可以恢复生成数据，同时 `print_distance_matrix()`（参见 `Ch21_03_misc.cpp`）打印机场距离矩阵。
使用布尔变量 `NoMoreData` 和 `DataReady` 的原因是，在执行 `cvd.ConditionVar.wait()` 期间，`std::mutex cvd.Mutex` 可能会虚假唤醒（即解锁）。使用谓词 `cvd.NoMoreData || cvd.DataReady` 可以确保发生了真实事件，而不是虚假唤醒。虚假唤醒的可能性虽然不大，但会因目标系统而异。对于当前示例，如果另一个线程更改了 `cvd.ConditionVar` 的状态，那么在 `generate_data()` 的内部 `for` 循环作用域结束之后（即，恰好在 `cvd.ConditionVar.notify_one()` 之前）以及 `process_data()` 使用 `std::unique_lock<std::mutex> lk(cvd.Mutex)` 时，理论上可能发生虚假唤醒。
清单 21-3-1-4 展示了示例函数 `Ch21_03_ex1()` 的源代码。执行此函数会启动 `std::jthread` 类型的 `thread1` 和 `thread2`，它们分别执行 `generate_data()` 和 `process_data()`。

```
void Ch21_03_ex1()
{
ConditionVarDemo cvd {};
cvd.RngSeed = 73;
cvd.Units = Airport::GeoCoord::Units::mi;
// 启动 process_data 和 generate_data 线程
// （睡眠为 process_data 线程启动留出时间）
std::jthread thread1(process_data, std::ref(cvd));
std::this_thread::sleep_for(std::chrono::milliseconds(25));
std::jthread thread2(generate_data, std::ref(cvd));
// 线程在此处汇合
}
```

### 清单 21-3-1-4 示例 Ch21_03 – `Ch21_03_ex1()`
以下是示例 Ch21_03 的结果：

# 期值（Futures）

C++ 并发支持库中的期值（futures）部分提供了一些组件，线程可以利用这些组件异步地检索由另一个（或同一个）线程产生的值或异常。更具体地说，`std::promise<T>` 的一个实例存储一个类型为 `T` 的对象，供 `std::future<T>` 的实例稍后检索。函数模板 `std::async()` 异步启动一个线程函数，并返回一个 `std::future<T>`，该期值最终会包含线程函数的返回结果。这三个组件，加上本书未讨论的其他几个组件，与显式使用 `std::thread` 和 `std::jthread` 相比，能够以更高层次的抽象来促进线程的执行。

示例函数 `Ch21_04_ex1()` 如代码清单 21-4-1 所示，阐明了类 `std::promise<T>` 和 `std::future<T>` 的基本用法。在该清单的顶部附近，定义了别名 `using result_t = std::pair<double, double>`。接下来的代码块定义了函数对象 `calc_sphere_area_vol()`，该函数计算球体的表面积和体积。请注意，`calc_sphere_area_vol()` 返回一个类型为 `result_t` 的对象。

```
//-------------------------------------------------------------------------
// Ch21_04_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include "Ch21_04.h"
#include "MTH.h"
#include "THR.h"
void Ch21_04_ex1()
{
// 定义结果类型
using result_t = std::pair;
// 用于计算球体表面积和体积的 lambda 表达式
auto calc_sphere_area_vol = [](double r)
{
double area = 4 * std::numbers::pi * r * r;
double volume = area * r / 3;
return result_t {area, volume};
};
// 计算球体的表面积和体积
std::vector radii { 1.0, 2.0, 3.0, 4.0, 5.0 };
for (double radius : radii)
{
// 使用 std::promise
std::promise promise1 {};
promise1.set_value(calc_sphere_area_vol(radius));
// 使用 std::future
std::future future1 { promise1.get_future() };
result_t result1 = future1.get();
// 打印结果
std::println("半径: {:6.2f}  表面积: {:6.2f}  体积: {:6.2f}",
radius, result1.first, result1.second);
}
}
```

代码清单 21-4-1
示例 Ch21_04 – `Ch21_04_ex1()`

在 `Ch21_04_ex1()` 的 `for` 循环内部，第一条语句 `std::promise<result_t> promise1 {}` 默认初始化了一个持有 `result_t` 类型对象的 `std::promise<T>` 对象。执行 `promise1.set_value(calc_sphere_area_vol(radius))` 会使用 `calc_sphere_area_vol()` 的返回值，以原子操作的方式设置 `promise1` 的 `result_t` 值。接下来的代码块以 `std::future<result_t> future1 { promise1.get_future() }` 开头。执行此语句会获取与 `promise1` 关联的 `std::future<result_t>` 对象。随后执行 `result_t result1 = future1.get()`，从 `future1` 中获取实际的 `result_t` 值。

---

```
----- 示例 Ch21_03 的结果 -----
----- Ch21_03_ex1() -----
进入 process_data
进入 generate_data
---- 距离矩阵（3 个机场，单位：英里）-----
CDG       LHR       WLG
CDG       0.00      216.20    11787.11
LHR       216.20    0.00      11701.23
WLG       11787.11  11701.23  0.00
---- 距离矩阵（4 个机场，单位：英里）-----
YYC       MEL       KIX       ZRH
YYC       0.00      8628.59   5191.03   4825.08
MEL       8628.59   0.00      5020.28   10146.40
KIX       5191.03   5020.28   0.00      5889.41
ZRH       4825.08   10146.40  5889.41   0.00
---- 距离矩阵（5 个机场，单位：英里）-----
YVR       IAH       SYD       YYZ       ZRH
YVR       0.00      1969.50   7768.23   502.72    5164.39
IAH       1969.50   0.00      8597.70   1854.57   5310.57
SYD       7768.23   8597.70   0.00      8260.13   10296.00
YYZ       502.72    1854.57   8260.13   0.00      4694.37
ZRH       5164.39   5310.57   10296.00  4694.37   0.00
---- 距离矩阵（6 个机场，单位：英里）-----
LAX       IAH       GLA       YYC       ORD       TLS
LAX       0.00      1376.47   5123.76   1207.45   1741.27   5873.40
IAH       1376.47   0.00      4563.66   1748.00   926.30    5129.72
GLA       5123.76   4563.66   0.00      4024.02   3665.78   883.54
YYC       1207.45   1748.00   4024.02   0.00      1382.08   4834.85
ORD       1741.27   926.30    3665.78   1382.08   0.00      4288.94
TLS       5873.40   5129.72   883.54    4834.85   4288.94   0.00
---- 距离矩阵（7 个机场，单位：英里）-----
PVG       DEL       MCO       CDG       BER       ORD       JFK
PVG       0.00      2666.21   8049.10   5758.48   5236.96   7043.04   7374.60
DEL       2666.21   0.00      8248.58   4080.23   3585.95   7470.10   7311.38
MCO       8049.10   8248.58   0.00      4498.05   4879.07   1006.73   937.85
CDG       5758.48   4080.23   4498.05   0.00      532.01    4141.22   3637.71
BER       5236.96   3585.95   4879.07   532.01    0.00      4415.49   3982.33
ORD       7043.04   7470.10   1006.73   4141.22   4415.49   0.00      722.74
JFK       7374.60   7311.38   937.85    3637.71   3982.33   722.74    0.00
退出 process_data
退出 generate_data
```

示例函数 `Ch21_04_ex1()` 在同一个线程上操作 `std::promise<T>` 和 `std::future<T>` 的实例。这些类更常见的用例是使用不同的线程来存储和检索值。

## 代码清单 21-4-2：示例 Ch21_04 – `Ch21_04_ex2()`

代码清单 21-4-2 展示了示例函数 `Ch21_04_ex2()` 的源代码。该函数在一个线程上设置 `std::promise<T>` 的值，然后在第二个线程上使用 `std::future<T>` 来检索该值。

```cpp
void Ch21_04_ex2()
{
    // 定义结果类型
    using result_t = std::pair;
    // 计算球体表面积和体积的 lambda
    auto calc_sphere_area_vol = [](double r, std::promise& prom)
    {
        double area = 4 * std::numbers::pi * r * r;
        double volume = area * r / 3;
        prom.set_value(result_t {area, volume});
    };
    // 计算球体表面积和体积
    std::vector radii { 1.0, 2.0, 3.0, 4.0, 5.0 };
    for (double radius : radii)
    {
        // 创建 std::promise 和 std::future 对象
        std::promise promise1 {};
        std::future future1 { promise1.get_future() };
        // 启动线程执行计算
        std::jthread thread1(calc_sphere_area_vol, radius, std::ref(promise1));
        // 获取 future 结果，当前线程阻塞直到结果就绪
        result_t result1 = future1.get();
        // 打印结果
        std::println("radius: {:6.2f}  surface area: {:6.2f}  volume: {:6.2f}",
                     radius, result1.first, result1.second);
        // thread1 在此处汇合
    }
}
```

### 代码清单 21-4-2 的详细说明

在清单 21-4-2 中，请注意函数对象 `calc_sphere_area_vol()` 的定义包含一个类型为 `std::promise<result_t>& prom` 的参数。另外，`calc_sphere_area_vol()` 的最后一行使用 `prom.set_value(result_t {area, volume})` 来设置 `prom` 的值。

与上一个示例类似，函数 `Ch21_04_ex2()` 在其 `for` 循环内部创建了 `std::promise<result_t>` `promise1 {}` 和 `std::future<result_t> future1 { promise1.get_future() }`。下一条语句 `std::jthread thread1(calc_sphere_area_vol, radius, std::ref(promise1))` 使用起始函数 `calc_sphere_area_vol()` 启动了一个线程。请注意，`promise1` 的引用被传递给了 `calc_sphere_area_vol()`。执行 `result_t result1 = future1.get()` 会阻塞当前线程的执行，直到 `future1` 的结果就绪。这发生在 `calc_sphere_area_vol()` 中执行 `prom.set_value(result_t {area, volume})` 之后。这里需要认识到的重要一点是，`calc_sphere_area_vol()` 的结果在 `thread1` 汇合之前被检索并打印出来，而汇合会在 `std::println()` 语句执行后自动发生。

## 代码清单 21-4-3：示例 Ch21_04 – `Ch21_04_ex3()`

在清单 21-4-3 中，示例函数 `Ch21_04_ex3()` 演示了从使用模板函数 `std::async()` 启动的线程中检索 `std::future<T>` 值。`Ch21_04_ex3()` 的开头部分定义了 `struct result_t { std::string ThreadId {}; ll_t Sum {}; }`。函数对象 `sum_primes(llt_n)` 对 2 到 `n` 之间的质数求和；然后返回一个 `result_t`，其中包含计算出的总和以及执行线程的 ID 号。

```cpp
void Ch21_04_ex3()
{
    // 定义类型
    using ll_t = long long;
    struct result_t { std::string ThreadId {}; ll_t Sum {}; };
    // sum_primes lambda
    auto sum_primes = [](ll_t n, const char* policy)
    {
        std::print("ENTER sum_primes() - policy: {:s}\n", policy);
        ll_t sum {0};
        for (ll_t i = 2; i < n; ++i)
        {
            if (is_prime(i))
                sum += i;
        }
        std::println("EXIT  sum_primes() - policy: {:s}", policy);
        return result_t { std::to_string(get_thread_id()), sum };
    };
    // 启动策略
    const char* ps0 { "default" };
    const char* ps1 { "async" };
    const char* ps2 { "deferred" };
    const char* ps3 { "async | deferred" };
    // 使用 std::async() 启动 sum_primes()
    auto async_result0 = std::async(sum_primes, 10000000);
    auto async_result1 = std::async(std::launch::async, sum_primes, 10000000);
    auto async_result2 = std::async(std::launch::deferred, sum_primes, 10000000);
    auto async_result3 = std::async(std::launch::async | std::launch::deferred, sum_primes, 10000000);
    // 打印结果
    auto print_result = [](std::future<result_t>& result, const char* policy)
    {
        // 打印结果，get() 阻塞直到结果就绪
        result_t r = result.get();
        std::println("result - Sum: {:12d}  ThreadId: {:6s}  policy: {:s}",
                     r.Sum, r.ThreadId, policy);
    };
    print_result(async_result0, ps0);
    print_result(async_result1, ps1);
    print_result(async_result2, ps2);
    print_result(async_result3, ps3);
}
```

### 代码清单 21-4-3 的详细说明

函数 `Ch21_04_ex3()` 使用 `std::async()` 来异步执行 `sum_primes()`，其执行发生在当前线程或一个新启动的线程上。稍后将详细介绍这一点。函数 `std::async()` 返回一个 `std::future<result_t>`，该对象最终持有 `sum_primes()` 返回的结果。

模板函数 `std::async()` 定义了一个包含启动策略参数的重载。启动策略 `std::launch::async` 指示 `std::async()` 尽快开始异步执行指定的函数对象。策略 `std::launch::deferred` 将指定函数对象的执行推迟到为 `std::async()` 返回的 `std::future<T>` 对象调用 `get()` 时。使用此启动策略时，如果未能调用 `get()`（或 `std::future<T>::wait()`），则意味着该函数对象将永远不会执行。当指定 `std::launch::async | std::launch::deferred` 时，策略选择由实现定义。此策略也是缺少显式启动策略参数的 `std::async()` 重载的默认策略。

### 示例 Ch21_04 的结果

请注意，对于函数 `Ch21_04_ex3()`，除了启动策略 `std::launch::deferred` 之外，所有 `std::async()` 启动的 `sum_primes()` 都在不同的线程上执行。这些结果可能因目标系统而异。

```
----- Results for example Ch21_04 -----
----- Ch21_04_ex1() -----
radius:   1.00  surface area:  12.57  volume:   4.19
radius:   2.00  surface area:  50.27  volume:  33.51
radius:   3.00  surface area: 113.10  volume: 113.10
radius:   4.00  surface area: 201.06  volume: 268.08
radius:   5.00  surface area: 314.16  volume: 523.60
----- Ch21_04_ex2() -----
radius:   1.00  surface area:  12.57  volume:   4.19
radius:   2.00  surface area:  50.27  volume:  33.51
radius:   3.00  surface area: 113.10  volume: 113.10
radius:   4.00  surface area: 201.06  volume: 268.08
radius:   5.00  surface area: 314.16  volume: 523.60
----- Ch21_04_ex3() -----
Ch21_04_ex2() - n: 10000000, thread_id: 10556
ENTER sum_primes() - policy: default
ENTER sum_primes() - policy: async
ENTER sum_primes() - policy: async | deferred
EXIT  sum_primes() - policy: async
EXIT  sum_primes() - policy: async | deferred
EXIT  sum_primes() - policy: default
result - Sum: 3203324994356  ThreadId: 11176   policy: default
result - Sum: 3203324994356  ThreadId: 8660    policy: async
ENTER sum_primes() - policy: deferred
EXIT  sum_primes() - policy: deferred
result - Sum: 3203324994356  ThreadId: 10556   policy: deferred
result - Sum: 3203324994356  ThreadId: 924     policy: async | deferred
```

### 示例 Ch21_05：DCT 函数

类 `std::future<T>` 也可以用于从线程函数按值返回一个容器对象。源代码示例 `Ch21_05` 使用计算离散余弦变换（DCT）的线程函数说明了这种设计模式。DCT 是许多音频和视频有损压缩算法的基础，包括最初的 JPEG 和 MPEG 算法。DCT 及其逆变换可以使用以下教科书公式计算：

![$$ {X}_k=\frac{1}{N}{\sum}_{n=0}^{N-1}{x}_n\mathit{\cos}\left(\frac{\pi k}{N}\left(n+\frac{1}{2}\right)\right)\kern1em k=0,1,2,\dots N-1 $$](img/620057_1_En_21_Chapter_TeX_Equa.png)

![$$ {x}_k={X}_0+2{\sum}_{n=1}^{N-1}{X}_n\mathit{\cos}\left(\frac{\pi n}{N}\left(k+\frac{1}{2}\right)\right)\kern1em k=0,1,2,\dots N-1 $$](img/620057_1_En_21_Chapter_TeX_Equb.png)

#### 清单 21-5-1-1：DCT 函数源代码

清单 21-5-1-1 展示了模板函数 `dct()` 和 `dct_inv()` 的源代码。请注意，这两个函数都需要一个类型为 `std::vector<T>&` 的参数，并返回一个 `std::vector<T>` 类型的结果。这些函数中使用的代码是 DCT 公式的直接实现。

```cpp
//-------------------------------------------------------------------------
// Ch21_05_ex.cpp
//-------------------------------------------------------------------------
#include <algorithm>
#include <cmath>
#include <concepts>
#include <iostream>
#include <print>
#include <ranges>
#include <vector>
#include "Ch21_05.h"
#include "RN.h"

template <typename T> requires std::floating_point<T>
std::vector<T> dct(const std::vector<T>& x)
{
    const size_t N = x.size();
    std::vector<T> X(N);

    // 计算 DCT
    for (size_t k = 0; k < N; ++k)
    {
        T sum{0.0};

        for (size_t n = 0; n < N; ++n)
        {
            T t1{M_PI * k / N};
            sum += x[n] * std::cos(t1 * (n + 0.5));
        }
        X[k] = T(1.0) / N * sum;
    }

    return X;
}

template <typename T> requires std::floating_point<T>
std::vector<T> dct_inv(const std::vector<T>& X)
{
    const size_t N = X.size();
    std::vector<T> x(N);

    // 计算逆 DCT
    for (size_t k = 0; k < N; ++k)
    {
        T sum{0.0};

        for (size_t n = 0; n < N; ++n)
        {
            T t1{M_PI * n / N};
            sum += X[n] * std::cos(t1 * (k + 0.5));
        }
        x[k] = X[0] + T(2) * sum;
    }

    return x;
}
```

#### 清单 21-5-1-2：比较向量函数

模板函数 `compare_vectors()` 如清单 21-5-1-2 所示，用于比较两个 `std::vector<T>` 对象的等价性。该函数稍后将用于验证 DCT 结果。

```cpp
template <typename T> requires std::floating_point<T>
void compare_vectors(const std::vector<T>& vec1, const std::vector<T>& vec2,
                     T epsilon = 1.0e-7)
{
    auto eq_pred = epsilon { return std::fabs(a - b) <= epsilon; };
    bool ok = std::ranges::equal(vec1, vec2, eq_pred);

    std::print("\ncompare_vectors(): ");
    std::println("{:s}", ok ? "ok" : "failed!");
}
```

#### 清单 21-5-1-3：使用示例

示例函数 `Ch21_05_ex1()` 如清单 21-5-1-3 所示，演示了如何使用 `dct()` 和 `dct_inv()` 处理一个包含随机数的 `std::vector<fp_t>` 小型向量。请注意，两个 DCT 函数均按值返回 `std::vector<fp_t>` 类型的对象。此外，还使用了 `compare_vectors()` 来验证 `x0` 和 `x1` 的等价性。

# 清单 21-5-1-3

## 示例 Ch21_05 – `Ch21_05_ex1()`

```cpp
// #define PRINT_DCT_VALUES
void Ch21_05_ex1()
{
    using fp_t = double;
    // 创建测试向量
    constexpr int rng_min {0};
    constexpr int rng_max {1000};
    constexpr unsigned int rng_seed {879};
    constexpr size_t npts {20};
    std::vector x0 = RN::get_vector(npts, rng_min, rng_max, rng_seed);
    // 执行 DCT 和逆 DCT，比较结果
    auto X0 = dct(x0);
    auto x1 = dct_inv(X0);
    compare_vectors(x0, x1);
    #ifdef PRINT_DCT_VALUES
    for (size_t i = 0; i < npts; ++i)
        std::println("{:3d}: {:12.6f}, {:12.6f}, {:12.6f}", i, x0[i], X0[i], x1[i]);
    #endif
}
```

清单 21-5-2 所示的源代码示例使用了 `std::async()` 和 `std::future<T>` 来执行异步 DCT 计算。该清单的开头函数 `wait_for_future()` 包含一个简单的 `while` 循环，用于等待 `std::future<std::vector<T>>& future` 获取结果。请注意 `auto status = future.wait_for(wait_time)` 的使用。执行此函数会返回一个状态码，指示结果是否可用或是否超时。`wait_for_future()` 的超时功能可用于在等待 future 结果的同时执行其他处理。超时功能还可用于监控目的，以确保正在执行的线程在预期的时间段内完成执行。

# 清单 21-5-2

## 示例 Ch21_05 – `Ch21_05_ex2()`

```cpp
template  requires std::floating_point
std::chrono::milliseconds wait_for_future(std::future>& future,
                                          std::chrono::milliseconds wait_time)
{
    std::chrono::milliseconds total_wait {};
    while (1)
    {
        auto status = future.wait_for(wait_time);
        if (status == std::future_status::ready)
            return total_wait;
        if (status != std::future_status::timeout)
            throw std::runtime_error("wait_for_future() - unexpected status");
        // 此处可添加其他处理
        total_wait += wait_time;
        std::println("waiting for result ({})", total_wait);
    }
}

void Ch21_05_ex2()
{
    using fp_t = double;
    constexpr auto wait_time {std::chrono::milliseconds(500) };
    // 创建测试向量
    constexpr int rng_min {0};
    constexpr int rng_max {1000};
    constexpr unsigned int rng_seed {879};
    constexpr size_t npts {25'000};
    std::vector x0 = RN::get_vector(npts, rng_min, rng_max, rng_seed);
    // 执行 DCT
    auto future_dct = std::async(std::launch::async, dct, x0);
    auto total_wait_time1 = wait_for_future(future_dct, wait_time);
    std::println("dct() complete - total_wait_time1 = {}", total_wait_time1);
    // 执行逆 DCT
    auto X0 = future_dct.get();
    auto future_dct_inv = std::async(std::launch::async, dct_inv, X0);
    auto total_wait_time2 = wait_for_future(future_dct_inv, wait_time);
    std::println("dct_inv() complete - total_wait_ms = {}", total_wait_time2);
    // 确认结果
    auto x1 = future_dct_inv.get();
    compare_vectors(x0, x1);
}
```

`Ch21_05_ex2()` 的执行始于实例化 `std::vector<fp_t> x0`。下一个代码块利用 `auto future_dct = std::async(lp, dct<fp_t>, x0)` 使用启动策略 `std::launch::async` 异步计算 DCT。然后，函数 `Ch21_05_ex2()` 利用 `wait_for_future(future_dct, wait_time)` 等待结果。

`Ch21_05_ex2()` 中的后续代码块以 `auto X0 = future_dct.get()` 开始。在执行此语句期间，`future` 中持有的 `std::vector<fp_t>` 结果会被移动到 `X0`。然后，使用 `future_dct_inv = std::async(std::launch::async, dct_inv<fp_t>, X0)` 计算 `X0` 的逆 DCT。在调用 `wait_for_future(future_dct_inv, wait_time)` 之后，`Ch21_05_ex2()` 中的最后一个代码块利用 `auto x1 = future_dct_inv.get()` 和 `compare_vectors(x0, x1)` 来确认 `x0` 与 `x1` 等价。以下是示例 Ch21_05 的结果：

```plaintext
----- Results for example Ch21_05 -----
----- Ch21_05_ex1() -----
compare_vectors(): ok
----- Ch21_05_ex2() -----
waiting for result (500ms)
waiting for result (1000ms)
waiting for result (1500ms)
waiting for result (2000ms)
waiting for result (2500ms)
waiting for result (3000ms)
dct() complete - total_wait_time1 = 3000ms
waiting for result (500ms)
waiting for result (1000ms)
waiting for result (1500ms)
waiting for result (2000ms)
waiting for result (2500ms)
waiting for result (3000ms)
waiting for result (3500ms)
waiting for result (4000ms)
dct_inv() complete - total_wait_ms = 4000ms
compare_vectors(): ok
```

## 总结

以下是本章的关键学习要点：

*   信号量有助于实现对共享资源的协调并发访问。与互斥量不同，信号量可以由不同的线程进行锁定和解锁。

*   并发支持库定义了两个信号量类：`std::binary_semaphore` 和 `std::counting_semaphore`。前者仅支持两种状态；后者维护一个内部计数器，该计数器在获取操作期间递减，在释放操作期间递增。如果线程在其内部计数器为零时尝试获取 `std::counting_semaphore`，则该线程将被阻塞。

*   `std::latch` 会阻塞一个或多个线程的执行，直到预期数量的线程到达该闩锁。此后，所有等待的线程都将被解除阻塞。`std::latch` 是一种一次性使用的线程机制；其内部计数器在构造时设置，之后无法增加。

*   条件变量是一种同步原语，它会阻塞线程的执行，直到满足预定条件或发生超时。`std::condition_variable` 需要一个 `std::mutex` 来执行其操作。条件变量通常用于发出与应用程序相关的事件信号。

*   `std::promise<T>` 的实例存储一个类型为 `T` 的对象，供 `std::future<T>` 稍后检索。这些类简化了一个线程产生的值被另一个线程异步检索的过程。
*   函数模板 `std::async()` 异步启动一个线程函数，并返回一个 `std::future<T>`，该 future 最终会包含线程函数的返回结果。

# 索引

## A
AaTuple 累加与折叠算法 `add_values()` 函数 `Airport::GeoCoord::calc_distance()` `Airport::GeoCoord::to_decimal()` 函数 `Airport::get_()` 函数 `Airport::get_vector_iata_codes()` 算法资源 AminoAcid 类 `AminoAcid::get_vector_all_code3()` `AminoAcid::get_vector_random_code3()` `AminoAcid::get_vector_tuple()` `AminoAcid::to_code3(aa)` Apple 的 Xcode IDE 算术函数 迭代器 `arr1.begin()` 和 `arr1.end()` 关联容器 对象集合 主要优势 `std::map` 参见 `std::map` `std::multimap` `std::multiset` 参见 `std::multiset` `std::set` 参见 `std::set` 原子操作 `Ch20_04_ex1()` `Ch20_04_ex2()` 现代处理器架构 运算符与成员函数 主模板 源代码
```
auto future_dct = std::async(lp, dct<fp_t>, x0)
auto now = chrono::file_clock::now()
auto status = future.wait_for(wait_time)
auto X0 = future_dct.get()
```

## B
双向迭代器 二叉堆 二元归约运算符 二分查找算法 `bin_sem_vec1.Sem1.release()` `BinSemVec<int>& bin_sem_vec1(24)` `BinSemVec<T&> bin_sem_vec.Sem2.release()` BmTimer `BmTimer<std::chrono::steady_clock>` `BmTimer::save_to_csv()` BmTimerSteadyClk 与 BmTimerHighResClk `BmTimerSteadyClk bm_timer(num_iter, num_alg)` `BmTimerSteadyClk::EtUnit::MilliSec)` BmTimerSteadyClock m_StartTimes 与 m_StopTimes start() 与 stop() `static_assert(CLK::is_steady)`

## C
C++ 并发 C++ 并发支持库 C++ 常见问题解答 C++20 格式化库 `<format>` C++23 函数 C++ 输入/输出库 C++ 数值库 C++ 资源 C++ 执行策略 C++ 标准库参考 (STL) C++ 模板 `add_values()` 函数 算法 参数值 `calc_mean()` 函数 `#include “Common.h”` 语句 `#include <string>` 语句 整型变量 参数化数据类型 `Point2D` 类 源代码示例 `std::println()` C++ 视图 `calc_area()` `calc_distance()` 函数 `calc_pi()` `calc_sphere_area_vol()` `cbegin()` 函数 `cend()` 函数 `Ch20_03_ex3()` `Ch20_04_ex2()` `Ch20_05_ex1()` `Ch20_05_ex2()` `chrono` 格式说明符 `chrono::ceil()` `chrono::days num_days {15}` `chrono::file_clock` `chrono::floor()` Chrono 格式说明符 `chrono::round()` `chrono::time_point` `chrono::utc_clock` `chrono::year_month_day ymd1 {2025y/6/21d}` `chrono::zoned_time now_sys_zt(chrono::current_zone(), now_sys)` `chrono::zoned_time now_sys_zt {zone, now_sys}` `chunk_op()` `chunk_op = [](int x, int y) { return x == y; }` `chunk_w` 宽视图 Clang 类 BmTimerSteadyClock 类 `chrono::year_month_day` 类 `fs::path` 元素 `fn1.generic_string()` `fs::create_directories(sub_tree_bot)` `fs::create_directory(sub_dir1)` `fs::current_path()` `fs::filesystem_error` `fs::path fn1` `fs::path fn1 = sub_dir1 / “TestA.txt”` `fs::path path1 = fs::current_path()` `fs::path path1 = fs::current_path()/“test1.txt”` `fs::path path2 = fs::temp_directory_path()` `fs::path path3 = fs::current_path()` `fs::temp_directory_path()` 最大长度 路径组件 路径名表示 `path1.string()` `std::ofstream ofs(path3)` `std::println()`, `std::format()` 类 Image 赋值 函数定义 Image 的拷贝构造函数 `Image() = default` 移动构造函数 `m_PixelBuff.resize(m_Height * m_Width)` new 和 delete 参数化构造函数 `pixel_t` 私有属性 公有声明 关系运算符 reset() `std::move()` `std::println()` `std::unique_ptr<>` `std::vector` 私有成员函数 to_str() 类 `Rect` 类 `std::array` 优势 算术计算表达式 `auto iter_a = areas.begin()` begin() 和 end() 函数 描述 for 循环的初始化语句 int 元素 迭代器 `MT::print_ctr()` `operator[]` *对比* `at()` `operator++` `operator=` `operator==` 参数化模板对象 主要目的 `radii.size()` 必需项 反向迭代器 `RN::fill_ctr()` `std::accumulate()` `std::print()` `std::ranges::sort()` `std::sort()` x_vals 类 `std::bitset<>` 类 `std::forward_list` 定义 `fw_list1` `insert_range_after()` 逻辑结构 迭代器 `operator++` 执行 资源视角 size() 函数 `std::distance()` `std::erase_if()` `std::forward_list<std::string>)` `std::forward_list::prepend_range()` `std::forward_list::sort()` 一元 lambda 表达式 类 `std::list` 优势 `auto iter_mid = list1.begin()` `cbegin()` 常见操作 定义 `emplace_back()` 和 `emplace_front()` 迭代器 `list1.reverse()` `list1.size()` 逻辑结构 容器中部插入与删除 `push_front()` 和 `push_back()` 随机访问操作 拼接 `std::advanced()` `std::line::remove_if()` `std::list::insert()` `std::list::merge()` `std::list::remove()` `std::list::sort()` `std::remove()` 类 `std::pair` 捆绑结构 `pair2` `std::get<0>` 和 `std::get<1>` `std::make_pair()` `std::pair<int, double> pair1 {}` `std::pair<int, float>` `std::pair<std::int, double>` `std::pair<std::string, double>` `std::println()` `std::println()` 语句 `std::print_vec()` `std::ranges::sort()` `std::vector vec1` 模板类 类 `std::deque` 定义 元素存储 `emplace_front()` 和 `emplace_back()` int 类型对象 LIFO/FIFO `line_t = Line<double>` 语句 逻辑结构 操作 `operator[]` 和 `at()` 函数 关系运算符 `std::deque::append_range()` `std::deque::insert()` `std::deque::insert_range()` `std::deque::push_back()` `std::deque::push_front()` `std::ranges::sort()` `std::remove()` 和 `std::deque::erase()` `std::sort()` *对比* `std::vector` 类 `std::ratio` 算术与比较 `Ch16_01_ex1()` `Ch16_01_ex2()` `chrono::duration<int, std::ratio<3600 * 24>> day {1}` `chrono::duration<int, std::ratio<3600, >>` `chrono::duration<int, std::ratio<86400, >>` 编译时操作 num 和 den `std::ratio<1, 1000000000>` `using ra = std::ratio<12, >` 标准库预定义 SI std::ratios `using bad = std::ratio_multiply<>` `using rb = std::nano` 类 `std::string` 类 `std::tuple` 捆绑 `print_tuple()` `std::array` `std::get<I>()` `std::get<I>(std::tuple)` `std::make_tuple()` `std::println()` `std::tie()` `std::tuple_cat()` `std::tuple_element<>` `std::tuple<int` `std::tuple<std::string, int, double>` `std::tuple_size<>` 模板类 类 `std::vector` 拷贝构造函数 定义 劣势 容器尾部插入 erase-remove 惯用法 insert() 函数 lambda 表达式 成员函数 多个元素插入 对象插入 `Point2D` 向量的打印 关系比较 size 属性封装 size 属性 `std::copy()` `std::erase()` `std::find()` `std::ranges` `std::vector::emplace_back()` `std::vector<int> vec1` `std::vector<int> vec2(vec1.size())` 用例多样性 `vec2{vec1.size()}` 类 `std::vector` 前向与反向迭代器 时钟类 `chrono::steady_clock` `chrono::system_clock` `chrono::system_clock::now()` 和 chrono::时间点 `chrono::time_point<chrono::system_clock> tp1_sys {}` `chrono::utc_clock` `CLK::period` 时钟的 now() 函数 `file_clock` `gps_clock` `high_resolution_clock` now() 函数 `print_clock_info()` `std::steady_clock` `steady_clock` `system_clock` `tai_clock` `tp2_sys = chrono::system_clock::now()` `utc_clock`

## C
CMake `cmp_op()` `cmp_protein()` `compare_vectors()` 编译器提供的默认构造函数 复数 `auto z1_abs = std::abs(z1)` 和 类 `std::complex` DFT 基本算术运算 逆 DFT `MTH::dft()` 命名空间 std::complex_literals `operator<` 或 `operator>` `print_complex_vec()` `real()` 和 `imag()` `std::complex` `std::vector<std::complex<double>> x` 三角函数、对数函数和双曲函数 `z1_conj = std::conj(z1)` 并发基础 类与算法 计算因素 数据竞争条件 设计与编码算法 执行策略 函数对象 并行架构 并行性 处理器系统 SIMD 能力 STL 算法 `std::for_each()` `std::transform()` 向量 并发支持库 `ConditionVar` `ConditionVarDemo` `cvd` 条件变量 `calc_distance_matrix()` `cvd.ConditionVar.notify_one()` `generate_data()` `get_random_airports()` `struct ConditionVarDemo` 条件变量 const const 迭代器 constexpr `const fs::path& p` 构造函数 `Image&& im` 参数 `const std::string& file_ext = p.extension().string()` 容器 容器适配器 flat `std::stack` 参见 `std::stack` `std::priority_queue` `std::priority_queue` 参见 `std::priority_queue` `std::queue` 参见 `std::queue` STL 容器与迭代器 `operator++` 前缀 `rbegin()` 和 `rend()` `std::begin()` 和 `std::end()` 函数 `std::vector` `std::vector<long long> y_vals` `std::vector::operator[]` `std::vector<std::string> typeid(y_vals.begin()).name())` 前缀 包含算法 `ConvData::SignalX` 卷积 卷积算法 执行 复制算法 拷贝赋值 `(Image& Image::operator=(const Image& im))` 拷贝函数 拷贝操作 `copy_pred()` 计数算法 `AminoAcid.cpp` `AminoAcid::get_vector_all()` `AminoAcid.h` 氨基酸 类 AminoAcid C++20 之前的对应函数 `pred_mm()` `std::count()` `std::count_if()` `std::ranges::count()` `count_primes_a()` `count_primes_b()` `count_primes_thread()` CountPrimeThread `CountPrimeThread::thread_proc()` `covariance_indx(const std::valarray<T>& var_means)` 协方差矩阵 CovData `CovData::covariance()` `crbegin()` 函数 `create_dir()` `crend()` 函数 `cs.try_aquire_for()` `ctr.bucket_count()` `ctr.erase()` 自定义数据类型 自定义哈希函数 `cvd.Airports = std::move(airports)` `cvd.ConditionVar.notify_one()` `cvd.ConditionVar.wait()` `cvd.DataReady` `cvd.Distances = std::move(distances)` `cvd.Mutex`

## D
DataReady `dct()` `dct_inv()` `dice_aa.set_side_names(i, aa_code3)` DiceSet 离散傅里叶变换 (DFT) `dodecahedron_area()` `dodecahedron_vol()` 双精度浮点算法 E Emplace 成员函数 `enum class ErrorCode` Erase-remove 惯用法 异常 优势 C++ 程序 定义 `std::domain_error` `std::stod()` try 和 catch 块 `ex.code().message()` `ex.code().value()`

## F
斐波那契数列 文件输入流 文件流 `std::ofstream` 和 `std::ifstream` 填充算法 查找算法 `find_op()` `finish_latch.count_down()` 先进先出 (FIFO) 扁平容器适配器 浮点数加法 格式说明符 (fmt) `fn1.string()` 折叠算法 For_each 算法 for 循环 `format()` 函数 格式说明符字段 格式说明符 使用 `std::format()` 的格式化输出 + 符号 对齐字符 参数 bool 格式化 定义 浮点说明符 格式说明符字段 十六进制表示法 整数值 嵌套替换字段 嵌套替换说明符 保护特性 源代码示例 `static_cast<>` 转换 `std::back_inserter()` `std::formatter<Line<>>` `std::string` `std::vformat()` to_str() 用户定义类 使用 `std::print()` 和 `std::println()` 的格式化输出 使用 `std::printf()` 的格式化输出 C 风格空终止格式字符串 转换说明符 `%d` 基本类型 长度字段 现代替代方案 修饰符字段 说明字符 使用流的格式化输出 C++ I/O 流库 浮点值 全局 I/O 流 I/O 流类层次结构 操纵器 `MF::mk_test_filename()` 命名空间 std::numbers (C++20) 语句 `ofs.close()` `ofs.good()` `operator<<` `std::basic_ios<>` 函数 `std::basic_string<>` `std::cerr` *对比* `std::clog` `std::cout` `std::cout << std::dec` `std::cout << value` `std::ios_base` `std::scientific` 操纵器 `std::setfill(‘_’)` STL 别名 格式化库 `fs::copy()` `fs::copy_file()` `fs::copy_file(test_file1, test_file2, copy_opt, ec)` `fs::copy_options::recursive` `fs::copy(source_dir, dest_dir, copy_opt, ec)` `fs::create_directories(sub_tree_bot)` `fs::create_directory()` `fs::create_directory(dir)` `fs::create_directory(dir, ec)` `fs::current_path()` `fs::current_path() / “D0/D1/D2/test2.txt”` `fs::directory_entry` `fs:exists()` `fs::filesystem_error` `fs::filesystem_error exception& ex, ex.path1()` `fs::is_directory(code_path)` `fs::is_directory(dir_entry)` `fs::is_regular_file(dir_entry)` `fs::last_write_time()` `fs::last_write_time(fn, tp_base + tp_adj_days)` `fs::path` `fs::path base_path` `fs::path canonical = fs::canonical(p)` `fs::path code_path` `fs::path relative = fs::relative(p)` `fs::path sub_dir1 = fs::current_path() / “sub1”` `fs::recursive_directory_iterator()` `fs::temp_directory_path()`

## G
`generate_data()` 生成算法 `gen_op()` GeoCoord get() 函数 `get_sequences()` 函数 `get_test_nut()` 函数 `get_test_vector()` `get_vector_()` 函数 全局函数 全局 I/O 流 GNU GCC

## H
哈希函数 哈希表 哈希值 堆算法 辅助函数 异构对象 Homebrew-<version>.pkg 文件

## I, J, K
`~Image()` `Image<uint8_t>` 函数 内积 `insert_range_after()` 函数 Intel Threading Building Blocks 库 逆 DFT `iota_vw` ISO/IEC 14882:2020 ISO/IEC PRF 14882 `is_valid_()` 函数 迭代器函数 迭代器 类别 编译器错误 iter `operator++` 指针式操作 `print_concepts()` 哨兵值 `std::distance()` 概念分类 `iter_sr` 对象

## L
Lambda 表达式 `[=]` 和 `[&]` 捕获关键字 `auto calc1` 捕获列表 `capval` 定义 定义 元素 显式模板参数列表 `func_transform()` `local_var` `operator<` `replace_if_pred` `std::vectors` STL 算法 `sum_if()` 后进先出 (LIFO) 闩锁 `cpts.size()` 线程 `finish_latch.count_down()` `start_latch` `start_latch.arrive_and_wait()` `std::array<CountPrimesThread, 4> cpts` `std::barrier` `std::latch` 最小二乘法 线性代数函数 线性回归 线性变换运算符 负载因子 M macOS 终端应用 操纵器 数学常量 `const` 或 `constexpr` 斐波那契数列 `log_b_x(3.0f, static_cast<float>(x))` 命名空间 std::numbers π std::numbers `std::numbers::log10e<T>` `std::numbers::log10e<T>)` `std::numbers::phi` `std::numbers::phi_v<double>` `std::numbers::pi_v<>` `std::numbers::pi_v<T>` 矩阵运算 矩阵-向量运算 最大堆 最大负载因子 平均执行时间 合并算法 iter_mid `RegPolygon::get_random_polygons()` 结果 `std::ranges` `std::ranges::inplace_merge()` `std::ranges::merge()` `std::ranges::move()` `std::ranges::sort()` `MF::create_test_files()` `MF::to_upper()` Microsoft Visual Studio Mineral 对象 Mineral 类 `Mineral::get_vector_all()` 最小值和最大值算法 现代替代方案 Modernes C++ 移动算法 移动赋值 `(Image& Image::operator=(Image&& im))` operator m_PixelBuffer 的数据指针 `m_PixelBuff {im.m_PixelBuff}` 初始化器 `m_RngDevice()` `m_RngDist` `m_RngDist.param(temp_dist.param())` `m_RngEngine` `m_RngSeed` `MTH::dft()` `MTH::dft(x, false)` `MTH::generate_sine_wave()` `MTH::is_prime()` `MT::print_ctr()` 函数 多线程算法 ConvData 卷积 卷积方程 离散一维卷积 性能 平滑算子 多线程卷积算法 互斥锁 执行策略 锁定与解锁 副作用

## N
nano .zprofile 嵌套替换字段 NoMoreData 非结合运算 非交换运算 非成员函数 `num_active_threads_max` `num_dice` 数值处理 内积 归约 `std::slice` `std::valarray` `num_old_files_print_max files` `num_sides`

## O
`op()` operator `operator+` `operator!=` `operator==` Monadic 成员函数 `or_else()` Count_primes_a()。

## P, Q
`param()` `parse()` 函数 分区算法 `path1.string()` 排列 排列算法 `HtmlColor::get_vector(indices1)` `np_result = std::ranges::next_permutation(colors1)` 结果 `std::ranges::is_permutation()` `std::ranges::next_permutation()` `std::ranges::prev_permutation()` `p.generic_string()` `Point2D` 类 类 Point2D PointCoord2D 模板约束 `pop_back()` 函数 实用 C++ STL 编程 素数群 主要 C++ 资源 `print_airports()` `print_chunk()` `print_concepts()` 函数 `print_ctr()` `print_elements()` `print_heap()` `print_path_info()` `print_rel_ops()` `print_sr()` `print_types()` `print_vec()` `process_data()` `process_message()` 函数 投影 成员 `Mineral::Hardness` 细节 `print_values()` 结果 `std::ranges` `std::ranges` 命名空间 `std::ranges::sort()` `std::vector<Value> values` `p.string()` `push_back()/pop_back()` 函数

## R
随机数生成 骰子游戏 游戏程序 生成器 概率密度函数 随机数分布 随机数引擎 随机数引擎适配器 随机数生成器 STL 的随机数分布类 均匀随机位生成器 使用生成器和分布 随机数向量 随机变量 范围适配器管道 范围适配器 计算 colors `HtmlColor::H()` 素数 `print_colors()` 结果 `RN::get_vector<>()` `std::vector<int>` 容器 计算 colors `HtmlColor::H()` 素数 `print_colors()` 结果 `RN::get_vector<>()` `std::vector<int>` 容器 `std::views::adjacent()` `std::views::adjacent_transform()` `std::views::drop_while()` `std::views::elements()` `std::views::elements<I>(aa_vec)` `std::views::enumerate()` `std::views::filter()` `std::views::iota()` `std::views::join()` `std::views::join_with()` `std::views::keys()` `std::views::lazy_split()` `std::views::slide()` `std::views::split()` `std::views::take_while()` `std::views::values()` `std::views::zip()` `std::views::zip_transform()` 元组类视图 view2 `view4 = std::views::reverse(view3)` 范围工厂 范围 比率库 `Ch16_01_ex1()` `Ch16_01_ex2()` `std::ratio` 比率库 定义 num 和 den 原始/原生 C++ 指针 定义 `std::println()` `test_ptr1()` `test_ptr2()` `test_ptr3()` `rbegin()` 和 `rend()` 函数 归约 移除算法 `remove_if()` 替换算法 反转算法 反向迭代器 `RN::fill_ctr()` 函数 `rng_dev()` `rng_engine.seed(rd())` `rng_engine.seed(rng_seed)` `RN::get_valarray()` `RN::get_vector()` `RN::get_vector()` (Common/RN.h) `RN::get_vector<double>()` `RN::get_vector<ll_t>` (ll_t `rng_seed` 旋转算法 `rotate_left()` `rotate_right()` `std::ranges::rotate()` `std::ranges::rotate_copy()`

## S
示例算法 for 循环 结果 `std::ranges::sample()` `save_histogram()` 搜索算法 信号量 `BinSemVec<T>` 和 mutex `num_active_threads_max` `num_total_threads` `std::binary_semaphore` `std::counting_semaphore` `std::counting_semaphore<>& cs` `std::counting_semaphore<> cs(num_active_threads_max)` `std::vector<int> counts` `struct BinSemVec<T>` 类型 序列容器类 `std::forward_list` 参见 类 `std::forward_list` 定义 对象集合 `std::array` 参见 类 `std::array` `std::deque` `std::list` `std::vector` 参见 类 `std::vector` 集合算法 容器 结果 `std::ranges::difference()` `std::ranges::intersection()` `std::ranges::set_difference(colors1, colors2, std::back_inserter(colors5))` `std::ranges::set_symmetric_difference(colors1, colors2, std::back_inserter(colors6))` `std::ranges::set_union(colors1, colors2, std::back_inserter(colors4))` `std::ranges::sort()` `std::ranges::symmetric_difference()` `std::ranges::union()` 移位算法 洗牌算法 `std::ranges::shuffle()` SIMD 代码生成 智能指针 定义 `std::shared_ptr` `std::weak_ptr` 软件基准测试 BmTimer 另请参见 BmTimer `bm_timer.start(i, 0)` `BmTimer<std::chrono::steady_clock>` 类 BmTimerSteadyClock 性能结果 时间测量 `tr_f32()` 和 `tr_f64()` 软件工具 排序算法 实用 C++ STL 编程 源代码 源代码开发工具 Linux 和 GCC build-essential 元包 构建脚本 文件权限 命令 编译与执行 macOS 和 GCC 用于实用 C++ STL 编程 Ubuntu 和 macOS Windows 和 Visual Studio `sphere_area()` `splice_after()` 操作 标准库预定义 SI std::ratios `start_latch.arrive_and_wait()` `start_latch.count_down()` `std::accumulate()` 算法 `std::advance()` 函数 `std::any` 类 `const char*` 非模板容器 `process_message()` `std::println()` 语句 `val1.emplace<Rect>(0, 0, 3, 4)` 语句 `std::array` `std::array<std::string>` 函数 `std::async()` `std:async()` `std::back_inserter()` 函数 `std::barrier` `std::binary_semaphores` `std::boyer_moore_horspool_searcher` `std::boyer_moore_search` `std::cartesian_product()` `std::chrono::duration` 类模板 `a_seconds = x_days + x_hours-x_minutes + x_seconds` `b_seconds = 17h + 47min + 18s + a_seconds` `Ch16_02_ex1()` `Ch16_02_ex2()` `Ch16_02_ex2()`, duration 变量 `chrono::days x_days` `chrono::duration` `chrono::duration_cast()` `chrono::duration<int, std::ratio<3600 * 24 * 7>> week {1}` `chrono::durations minutes15` 和 minutes90 `chrono::minutes x_minutes` `chrono::seconds x_seconds` `chrono::year_month_day` `chrono::year_month_day ymd1 {2025y/6/21d}` `namespace chrono = std::chrono` `namespace std::chrono_literals` `num_days` `num_hours = chrono::duration_cast<chrono::hours>(num_days)` `std::formatter<std::chrono::sys_time>` `std::chrono::duration` 类模板 `Ch16_02–Ch16_02_ex1()` 标准时间持续时间别名 `std::chrono::time_point` 类模板 `chrono::ceil()`, `chrono::floor()`, 和 `chrono::round()` `chrono::sys_days()` `chrono::system_clock::now()` `chrono::time_point<chrono::system_clock> tp = chrono::sys_days {2026y/7/4d}` `chrono::time_point<chrono::system_clock> tp1_sys {}` `chrono::time_point` 关系运算符 `chrono::utc_clock` EtUnit now() 函数 `tp_now = chrono::system_clock::now()` `std::chrono::time_point` 类模板 加法算术 时间 默认值 `std::complex` `std::complex<double>` `std::condition_variable` `std::copy()` `std::copy_backward()` `std::copy_if()` `std::copy_n()` `std::count()` `std::count_if()` `std::counting_semaphore` `std::counting_semaphore<>& cs` `std::default_searcher` `std::deque` `std::deque::append_range()` 函数 `std::distance()` 函数 `std::domain_error` `std::emplace()` `std::erase()` 函数 `std::erase_if()` 函数 `std::error_code` `std::exp()` `std::expected` 类 `calc_result()` 编译器支持 ErrorCode 的字符串 `file_op()` 函数 monadic 操作 `print_vec()` 返回 fn 语句 `std::println()` 语句 `std::strings` 模板类 `std::filesystem` `std::filesystem_error` `std::fill()` `std::fill_n()` `std::find()` 算法 `std::floating_point` `std::for_each()` 算法 `std::for_each_n()` `std::format()` `std::formatter<Line<>>` `std::formatter<std::chrono::sys_time>` `std::formatter<std::filesystem::path>` `std::forward_list<std::string>)` 函数 `std::forward_list::prepend_range()` 函数 `std::forward_list::sort()` 函数 `std::future<result_t>` `std::future<result_t> future1 { promise1.get_future() }` `std::future<std::vector<T>>& future` `std::future<T>` `std::future<T>.` `std::future<T>::wait()` `std::generate()` `std::get_if<>()` `std::get<I>(tuple)` `std::inner_product()` `std::input_iterator` 迭代器参数 `std::integral` `std::iota()` `std::iota(std::begin(va1)` `std::jthread thread1(BinSemVec<int>::thread_proc` `std::latch` `std::latch finish_latch(cpts.size()` `std::latch start_latch(cpts.size() + 1)` `std::launch::async` `std::launch::async | std::launch::deferred` `std::launch::deferred` `std::list::merge()` 函数 `std::list::remove()` 函数 `std::list::sort()` 函数 `std::lock_guard<std::mutex> lock(cvd.Mutex)` `std::make_format_args(elem)` `std::make_tuple()` `std::make_unique_for_overwrite()` 函数 `std::map` 关联容器 `cmap_lt_t` 或 cmap_gt_t map `map1.clear()` `MT::print_map()` `operator[]` 结果, 源代码示例 类 RGB `std::map::emplace()` `std::map::find()` `std::map<int, std::string> map1` *对比* `std::set` `std::string_view` `try_emplace()` `std::max_element()` `std::min_element()` `std::minstd_rand` `std::minstd_rand rng1(rng_seed)` `std::mt19937` `std::mt19937 rng_engine {}` `std::mt19937 rng(rng_dev())` `std::mt19937 rng(rng_seed)` `std::multimap` find() `mmap1.contains()` (C++20) `mulmap_t mmap1` `std::equal_range()` `std::maps` `std::mmap1.find(find_key)` `std::multimap::equal_range()` `std::multimap::find()` `std::multimap::try_emplace()` `std::println()` 语句 `std::string_view` 对象 `std::multiset` 关联容器 `mset1.count(count_val)` `mset1.insert_range(vals1)` (C++23) `std::greater<std::string>>` `std::multiset::emplace()` `std::multiset<int> mset1` `std::multiset<std::string` *对比* `std::set` while 循环 `std::mutex` `std::mutex cvd.Mutex` `std::normal_distribution` `std::normal_distribution<double> dist(rng_mean, rng_sd)` `std::numbers` `std::numbers` (<numbers>) `std::numbers::phi` `std::numbers::phi_v<double>` `std::numbers::pi_v<>` `std::numbers::pi_v<T>` `std::optional` 对象 binary `func_and_then()` `get_test_nut()` `has_value()=` monadic 操作 类 Nut `Nut.cpp` 对象的析构函数 `operator<=>` 和 `operator==` `opt.value()` `or_else()` `protein_per_ounce()` 关系运算符 用法 `std::bad_optional_access` `std::optional::bool()` `std::optional::operator=` monadic 成员函数 `transform()` `std::optional<T>` 对象 `std::partial_ordering` `std::path file = dir_entry.path()` `std::print()` `std::printf()` 兄弟函数 `std::println()` `std::println()` 语句 `std::priority_queue` 成员函数 `calc_values()` 容器适配器 `emplace()` `get_random_polygons()` `MT::print_priority_queue()` pop() `pq_t` push() 和 emplace() push() 和 pop() `push_range()` (C++23) 类 `RegPolygon` `RegPolygons.cpp` `std::greater<>` `std::greater<RegPolygon>` `std::less<>` `std::println()` `std::priority_queue<RegPolygon>` *对比* `std::queue` `std::vector` top() 或 pop() `std::priority_queue` 容器适配器 `std::priority_queue` *对比*. STL 堆 `std::promise<result_t>` `std::promise<result_t>& prom` `std::promise<T>` `std::queue` back() 和 front() 容器适配器 FIFO 功能 push() 和 emplace() `push_range()` (C++23) 结果 `std::deque<int>` `std::println()` `std::queue<int>` `std::queue<std::string>` `std::queue::pop()` `std::queue::push()` `std::random_device()` `std::random_device rd {}` `std::random_device rng_dev {}` `std::ranges` `std::ranges::binary_search()` `std::ranges::contains()` `std::ranges::contains_subrange()` `std::ranges::copy_backward()` `std::ranges::copy_n()` `std::ranges::count()` `std::ranges::count_if()` `std::ranges::ends_with()` `std::ranges::equal_range()` `std::ranges::fill()` `std::ranges::fill_n()` `std::ranges::find()` `std::ranges::find_if()` `std::ranges::find_if_` 算法函数 `std::ranges::find_last()` `std::ranges::fold_` 算法 `std::ranges::fold_left_first()` `std::ranges::fold_right_last()` `std::ranges::for_each()` `std::ranges_for_each_n()` `std::ranges::generate_n()` `std::ranges::greater()` `std::ranges::iota(Vec, 0)` `std::ranges::iota::view` `std::ranges::is_heap(vec1)` `std::ranges::is_sorted()` `std::ranges::is_sorted_until()` `std::ranges::less()` `std::ranges_lower_bound()` `std::ranges::make_heap()` `std::ranges::max()` `std::ranges::max_element()` `std::ranges::min()` `std::ranges::min_element()` `std::ranges::minmax()` `std::ranges::minmax_element()` `std::ranges::min_max_result` `std::ranges::mismatch()` `std::ranges` 命名空间 `std::ranges::nth_element()` `std::ranges::partial_sort()` `std::ranges::partition()` `std::ranges::pop_heap()` `std::ranges::push_heap()` `std::ranges::remove()` `std::ranges::remove_if()` `std::ranges::replace()` `std::ranges::replace()` 算法 `std::ranges_replace_if()` 算法 `std::ranges::reverse()` `std::ranges::reverse_copy()` `std::ranges::search()` 函数 `std::ranges::shuffle()` `std::ranges::sort()` 函数 `std::ranges::stable_sort()` `std::ranges::starts_with()` `std::ranges::swap_ranges()` `std::ranges::transform()` `std::ranges::upper_bound()` `std::reduce()` `std::ref(bin_sem_vec1)` `std::remove()` 函数 `std::remove_if()` `std::replace()` 算法 `std::reverse()` `std::reverse_copy()` `std::search()` `std::set` 双向迭代器 emplacements for 循环 `MT::print_ctr()` 语句 红黑树 关系运算符 序列容器 `set::merge()` `std::greater<>` `std::println()` 语句 `std::set::clear()` `std::set::contains()` (C++20) `std::set::insert()` `std::set<int> set1` `std::set<T>` `std::slice` 拷贝构造 协方差矩阵 点积 (内积) for 循环 lambda 表达式 矩阵运算 矩阵行 矩阵-向量运算与线性代数函数 `m_Data[tr_slice].sum()` 函数 `mul()` `std::valarray<int> va1(20)` `std::valarray::operator[]` 测试矩阵 用法 从零开始的下标 `std::shared_ptr` `buy_copies()` ControlBlock 对象 逻辑关系 `m_NumCopies` 共享对象所有权 `std::println()` 语句 `std::shared_ptr<Book>` `std::sort()` 函数 `std::stack` `Ch09_01_ex1()` 类 TowerOfHanoi Hanoi 算法 柱与盘排列 Hanoi 盘移动 LIFO `move_disc()` `peg_t` pop() 操作 `print_pegs()` `print_words()` push() 操作 `std::deque` `std::deque<std::string>` `std::vector` 或 `std::list` TOH 算法 TOH 盘移动算法代码 TOH_VERBOSE_TEST top() 和 pop() `top_and_pop()` 成员函数 `TowerOfHanoi::run()` uint_t `words1.emplace(“four”)` `words1.push(“score”)` `words2.push_range()` (C++ 23) `std::string` `std::string& fn` `std::string, char, double>` `std::string::contains()` 类 `std::string::find()` `std::string::operator+` `std::string::operator+=` 类 `std::string::replace()` `std::string_view` 类 `std::swap_ranges()` `std::terminate()` `std::tie()` `std::transform()` `std::transform_reduce()` `std::tuple_cat()` `std::tuple_element<>` `std::tuple<std::string` `std::tuples` `std::tuple_size<>` `std::uniform_int_distribution` `std::uniform_int_distribution<int> dist1(rng_min, rng_max)` `std::uniform_int_distribution<int> rng_dist(rng_min, rng_max)` `std::uniform_int_distribution<unsigned int> temp_dist(0, num_sides-1)` `std::uniform_real_distribution<float>` `std::unique_lock<std::mutex> lk(cvd.Mutex)` `std::unique_ptr`, 249`std::slice` `std::unordered_map` `get_airports()` `hash_func` `insert_range()` merge() pred 公有接口 `std::string` *对比* `std::unordered_set` `uno_map_hf_t` `uno_map_t` `std::unordered_multimap` `equal_range()` `get_airport()` `get_airports()` `print_buckets()` `std::string_view` `std::unordered_set` `std::unordered_multiset` `colors.emplace(HtmlColor::get(i))` `colors.find(test_color)` `colors.insert(HtmlColor::get(i))` `colors.merge(more_colors)` `extract()/insert()` 操作 `HtmlColor` `HtmlColor::hash_func_bucket_count` `print_buckets()` `std::unordered_set` `uno_mset_t` `std::unordered_set colors` 类 HtmlColor `HtmlColor::hash_func()` `HtmlColor::hash_func_bucket_count` `max_load_factor()` `print_buckets()` `print_stats()` `set2.insert(std::move(node_handle))` `std::string` `std::unordered_set::extract()` `strings.bucket_size(i)` 无序关联容器 `uno_set_hc_t` `uno_set_str_t` `uno_set_str_t set1` `std::valarray` 算术函数 赋值运算符 代码块 非成员函数 `operator[]` 运算符 随机值 统计计算 代码块 lambda 表达式 `least_squares()` 最小二乘法线 线性回归 均值与标准差 `RN::get_value()` `std::ranges::fold_left()` `std::ranges::transform()` 后续语句 验证 `std::begin()` 和 `std::end()` 三角与双曲运算 `std::valarray::apply()` `std::valarray<double> va1(n)` `std::valarray` 的 `operator[]` `std::variant` 类 类 Rect C++ 模板类 基本操作 `i = v.index()` `operator<=>` 和 `operator==` 关系运算符 `std::bad_variant_access` 异常 `std::get_if<>()` `std::get<>()` `std::variant::emplace<>()` `std::variant<double, int> var1 {}` *对比* 联合体 `valueless_by_exception()` `std::vector` `std::vector::at()` 函数 `std::vector::back()` 函数 `std::vector::begin()` `std::vector::capacity()` 函数 `std::vector` 类 `std::vector::clear()` 函数 `std::vector::emplace_back()` 函数 `std::vector::end()` `std::vector::front()` 函数 `std::vector<Airport> find_airports` `std::vector<Airports>` `std::vector<double>` 向量 `std::vector<fp_t>` `std::vector<fp_t> x0` `std::vector<int>` `std::vector<int> vec1` 函数 `std::vector<Rect1> vec1` `std::vector<std::string>` `std::vector<std::string> colors` `std::vector<std::string>` 容器 `std::vector<std::string> DiceSet::roll_names()` `std::vector<std::string> find_codes` `std::vector<std::string>` 对象 `std::vector<std::string> roll_values = dice_aa.roll_names()` `std::vector<T>` `std::vector<T>&` `std::vector<T>& vec1` `std::vector<unsigned int>` `std::vector<unsigned int> DiceSet::roll(unsigned int offset)` `std::vector::operator[]` `std::vector::operator==` 向量 `std::vector::pop_back()` `std::vector::push_back()` 函数 `std::vector::reserve()` 函数 `std::vector::resize()` `std::vector::size()` 函数 `std::vformat_to()` `std::views::adjacent()` `std::views::cartesian_product()` `std::views::chunk()` `std::views::chunk_by(chunk_op)` `std::views::chunk(chunk_w)` `std::views::elements()` `std::views::enumerate()` `std::views::iota()` `std::views::iota()` 范围工厂 `std::views::istream()` `std::views::join()` `std::views::join_width()` `std::views::join_with()` `std::views::keys()` `std::views::repeat()` `std::views::slide()` `std::views::slide(window_w)` `std::views::split()` `std::views::stride()` `std::weak_ptr` `book1_wp_locked` 构造函数 描述 表达式 `operator->/operator*()` `s1_sp` 和 s2_sp 结构 S2 `std::println()` 结构 `std::zip_transform()` STL 算法库 STL 算法 C++ C++11 C++20 全局算法 成员函数 `std::sort()` STL 算法 `std::accumulate()` STL 算法 `std::sort()` STL 容器适配器 STL 容器类 `std::map` STL 容器对象 STL 序列容器类 步进视图 字符串 别名 类 `__cpp_lib_string_contains` `std::basic_string` `std::string :operator+` `std::string::ends_with()` `std::string::find()` `std::string::replace()` `std::string::starts_with()` 字符串成员函数 `struct BinSemVec<T>` `struct ConditionVarDemo` `struct CountPrimesThread` `struct result_t { std::string ThreadId {}; ll_t Sum {}; }` sub_tree_bot 求和索引变量 `sum_primes()` `sum_primes(llt_n)` 高级字符串分割 T `template <typename T> T add_values(T a, T b, T c)` 测试计算机 测试矩阵 `thread_proc()` `thread_proc(BinSemVec<T>& bin_sem_vec)` 线程启动函数 三路比较运算符 `<=>` 比较整数类型 定义 浮点类型 `#include <compare>` 语句 长度比较 类 Line `operator==` 排序 类 关系运算符 `std::println()` 语句 `std::weak_ordering` 时间库 时钟 参见 时钟类 持续时间 参见 `std::chrono::duration` 类模板 比率 参见 比率库 软件基准测试 时区数据库 (IANA) TOH 算法 TowerOfHanoi 算法 `TowerOfHanoi::run()` 变换算法 元组类视图 AaTuple aa_zip_view `pizza_tup` tuple `std::min(radii.size(), heights.size())` 元组 `std::views::zip()` 元组类视图 U Ubuntu 无序关联容器 哈希函数 最大负载因子 对象/元素，集合 `std::unordered_map` 参见 `std::unordered_map` `std::unordered_multimap` 参见 `std::unordered_multimap` `std::unordered_multiset` 参见 `std::unordered_multiset` `std::unordered_set` 参见 `std::unordered_set` 用户定义类 类 Image (*参见* 类 Image) 编译器提供的默认 用户定义模板类 类定义 设计模式 Image 类模板 已实现 `Image<>` *对比* Image `Image<uint8_t>` requires 子句 `std::basic_string<class CharT>` 工具类 `std::optional` 参见 `std::optional` 对象 `std::variant` 工具类 `std::any`

## V
`vec1.pop_back()` `vec4.size()` 函数 视图 for 循环 `get_test_vector()` `get_test_view()` `MT::print_ctr()` 结果 语句 `std::views::filter()` `std::views::transform()` 语法替代方案 `vec2/view2` `view1 = std::views::filter(vec1, pred)` `view1.empty()` view2 view_ft Visual Studio (MSVC)

## W, X, Y
`wait_for_future()` `wait_for_future(future_dct_inv, wait_time)` while 循环

## Z
 `z1.real()` zprofile 文件 脚注 1 2 3 4 5