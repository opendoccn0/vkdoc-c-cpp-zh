# 17. 文件系统

本章解释重要的文件系统类和函数。它还描述了可用于执行通用文件系统操作的有用编程技术。讨论的主题包括：
*   类 `std::filesystem::path`
*   类 `std::filesystem::recursive_directory_iterator`
*   类 `std::filesystem::directory_entry`
*   目录创建和删除函数
*   目录和文件复制函数
*   文件类型函数

STL 的文件系统类和函数定义在命名空间 `std::filesystem` 中。文本和源代码中对这个命名空间的引用使用 `fs::` 前缀。对于来自命名空间 `std::chrono` 的时间库类，也使用前缀 `chrono::`。本章的讨论假设您对 Windows、Linux 或 macOS 的目录、文件和路径名有基本的了解。

## 文件系统路径类

命名空间 `std::filesystem` 中最有用的类之一是 `fs::path`。`fs::path` 类的实例包含一个表示文件系统路径的字符串路径名。这种表示仅涉及词法和语法层面。关于 `fs::path` 类需要了解的主要细节包括：
*   路径的组成部分包括根名称、根目录以及使用分隔符分隔的文件名序列。`fs::path` 的根名称和根目录组件是可选的。
*   `fs::path` 类支持多种路径名表示形式，包括绝对路径、相对路径和规范路径。
*   `fs::path` 对象不一定对应于存储设备上实际存在的目录或文件。
*   `fs::path` 对象包含的路径名不能保证对特定操作系统或其支持的任何文件系统有效。
*   `fs::path` 路径名的最大长度由操作系统决定。操作系统也决定了有效的路径名字符。

示例函数 `Ch17_01_ex1()`（如清单 17-1-1 所示）介绍了 `fs::path` 类。在其开头的代码块中，`Ch17_01_ex1()` 使用 `fs::path path1 = fs::current_path()` 来获取当前工作目录。执行 `fs::current_path()` 会返回一个原生操作系统格式的绝对路径名（例如，`X:\CppSTL\SourceCode\Chapter17` 或 `/home/homer/CppSTL/Code/Chapter17`）。随后的 `std::println()` 语句使用 `path1.string()` 来打印 `path1` 的路径名。^(⁴⁵) 清单 17-1-1 中的下一条语句 `path1.append("test1.txt")` 将 `\test1.txt` 或 `/test1.txt` 附加到 `path1`。请注意，附加的文本包含一个特定于操作系统的分隔符。

```cpp
//-------------------------------------------------------------------------
// Ch17_01_ex.cpp
//-------------------------------------------------------------------------
#include <iostream>
#include <format>
#include <filesystem>
#include <fstream>
#include "Ch17_01.h"
#include "MF.h"

namespace fs = std::filesystem;

void Ch17_01_ex1()
{
    // using fs::current_path
    fs::path path1 = fs::current_path();
    std::println("\npath1: {:s}", path1.string());
    path1.append("test1.txt");
    std::println("path1: {:s}", path1.string());

    // using fs::temp_directory_path
    fs::path path2 = fs::temp_directory_path();
    std::println("\npath2: {:s}", path2.string());
    path2 /= "test2.txt";
    std::println("path2: {:s}", path2.string());

    // using fs::current_path - bad path
    fs::path path3 = fs::current_path();
    std::println("\npath3: {:s}", path3.string());
    path3 /= "Bad//Filename.txt";
    std::println("path3: {:s}", path3.string());
    std::ofstream ofs(path3);
    std::println("\nofs.good(): {:s} (expecting false)", ofs.good());
}
```

清单 17-1-1

示例 `Ch17_01` – `Ch17_01_ex1()`

清单 17-1-1 中的下一个代码块利用 `fs::path path2 = fs::temp_directory_path()` 来获取当前的临时目录。`fs::temp_directory_path()` 返回的目录路径保证存在。在同一个代码块中，执行 `path2 /= "test2.txt"` 会将特定于操作系统的目录分隔符（如果需要）附加到 `path2`，然后是文本 `test2.txt`。

`Ch17_01_ex1()` 的最后一个代码块使用 `fs::path path3 = fs::current_path()` 和 `path3 /= "Bad//Filename.txt"` 来形成一个无效的路径名，用于演示目的。回想一下，`fs::path` 对象表示的路径名不必有效。但是，如实例化 `std::ofstream ofs(path3)` 时所示，使用 `path3` 创建文件将会失败。

在清单 17-1-2 中，示例函数 `Ch17_01_ex2()` 执行 `fs::path path1 = fs::current_path() / "test1.txt"` 来为当前工作目录中的文件 `test1.txt` 创建一个绝对路径名。随后的代码块演示了各种 `fs::path` 分解函数的使用，这些函数提取 `fs::path` 的不同组成部分。

```cpp
void Ch17_01_ex2()
{
    // create test path
    fs::path path1 = fs::current_path() / "test1.txt";
    std::println("path1:               {:s}", path1.string());

    // using fs::path decomposition functions
    fs::path path1_root_name = path1.root_name();
    fs::path path1_root_dir = path1.root_directory();
    fs::path path1_root_path = path1.root_path();
    fs::path path1_relative_path = path1.relative_path();
    fs::path path1_parent_path = path1.parent_path();
    fs::path path1_filename = path1.filename();
    fs::path path1_stem = path1.stem();
    fs::path path1_extension = path1.extension();

    std::println("path1_root_name:     {:s}", path1_root_name.string());
    std::println("path1_root_dir:      {:s}", path1_root_dir.string());
    std::println("path1_root_path:     {:s}", path1_root_path.string());
    std::println("path1_relative_path: {:s}", path1_relative_path.string());
    std::println("path1_parent_path:   {:s}", path1_parent_path.string());
    std::println("path1_filename:      {:s}", path1_filename.string());
    std::println("path1_stem:          {:s}", path1_stem.string());
    std::println("path1_extension:     {:s}", path1_extension.string());
}
```

清单 17-1-2

示例 `Ch17_01` – `Ch17_01_ex2()`

`Ch17_01_ex2()` 中使用的所有 `fs::path` 成员函数都返回 `fs::path` 类型的对象。表 17-1 和 17-2 总结了使用运行 Windows 和 Linux 的测试计算机获得的结果。请注意，在这些表中，分解函数正确处理了驱动器号（即根名称）说明符的存在与否。

### 表 17-2

文件系统分解函数使用结果 `–` Linux

| 路径组件 | 结果 |
| --- | --- |
| 绝对路径 | `/home/homer/SambaWin/CppSTL/SourceCode/Chapter17/test1.txt` |
| 根名称 |   |
| 根目录 | `/` |
| 根路径 | `/` |
| 相对路径 | `home/homer/SambaWin/CppSTL/SourceCode/Chapter17/test1.txt` |
| 父路径 | `/home/homer/SambaWin/CppSTL/SourceCode/Chapter17` |
| 文件名 | `test1.txt` |
| 主文件名 | `test1` |
| 扩展名 | `.txt` |

### 表 17-1

文件系统分解函数使用结果 `–` Windows

| 路径组件 | 结果 |
| --- | --- |
| 绝对路径 | `X:\CppSTL\SourceCode\Chapter17\test1.txt` |
| 根名称 | `X:` |
| 根目录 | `\` |
| 根路径 | `X:\` |
| 相对路径 | `CppSTL\SourceCode\Chapter17\test1.txt` |
| 父路径 | `X:\CppSTL\SourceCode\Chapter17` |
| 文件名 | `test1.txt` |
| 主文件名 | `test1` |
| 扩展名 | `.txt` |

下一个示例阐明了常用 `fs` 目录创建、存在性和删除函数的使用。在清单 17-1-3 中，执行 `Ch17_01_ex3()` 首先初始化 `fs::path sub_dir1 = fs::current_path() / "sub1"`。随后的代码块使用 `rc = fs::exists(sub_dir1)` 来确定 `sub_dir1` 是否存在。

```cpp
void Ch17_01_ex3()
{
// 初始化测试子目录路径
fs::path sub_dir1 = fs::current_path() / "sub1";
// 使用 fs::exists
bool rc = fs::exists(sub_dir1);
std::println("\nfs::exists({:s})\nrc = {:s}", sub_dir1.string(), rc);
if (!rc)
{
// 使用 fs::create_directory
rc = fs::create_directory(sub_dir1);
std::println("\nfs::create_directory({:s})\nrc = {:s}",
sub_dir1.string(), rc);
if (!rc)
return;
}
// 向 sub_dir1 写入一个测试文件
fs::path fn1 = sub_dir1 / "TestA.txt";
rc = MF::create_test_file(fn1);
std::println("\nwrite_test_file({:s})\nrc = {:s}", fn1.string(), rc);
// 使用 fs::exists
rc = fs::exists(fn1);
std::println("\nfs::exists({:s})\nrc = {:s}", fn1.string(), rc);
// 使用 fs::remove 删除测试文件
rc = fs::remove(fn1);
std::println("\nfs::remove({:s})\nrc = {:s}", fn1.string(), rc);
// 使用 fs::remove 删除测试子目录（必须为空）
rc = fs::remove(sub_dir1);
std::println("\nfs::remove({:s})\nrc = {:s}", sub_dir1.string(), rc);
}
```

清单 17-1-3

示例 Ch17_01 – Ch17_01_ex3()

如果 `sub_dir1` 不存在，`Ch17_01_ex3()` 会执行 `rc = fs::create_directory(sub_dir1)` 来创建它。文件系统函数 `fs::create_directory(sub_dir1)` 在成功创建指定目录时返回 `true`，否则返回 `false`。如果指定目录已存在，也会返回 `false`。这种情况将在后续章节中详细讨论。

`Ch17_01_ex3()` 中的下一个代码块使用 `fs::path fn1 = sub_dir1 / "TestA.txt"` 和 `MF::create_test_file(fn1)`（参见清单 17-2-2-2）来创建测试文件 `fn1`。随后是 `fs:exists()` 的另一个用法示例。`Ch17_01_ex3()` 的倒数第二个代码块执行 `rc = fs::remove(fn1)` 来删除测试文件 `fn1`。如果指定文件被成功删除，该函数返回 `true`。`Ch17_01_ex3()` 的最后一个代码块利用 `rc = fs::remove(sub_dir1)` 来删除 `sub_dir1`。当使用 `fs::remove()` 删除目录时，该目录*必须*为空。否则，可能会抛出 `fs::filesystem_error` 异常。文件系统异常将在本章后续部分介绍。

清单 17-1-4 展示了示例 `Ch17_01_ex4()` 的源代码，该示例说明了如何创建和删除多级目录。开头的代码块 `Ch17_01_ex4()` 使用 `fs::temp_directory_path()` 和多个 `fs::path` 追加操作来初始化 `fs::path sub_tree_top` 和 `fs::path sub_tree_bot`。在随后的代码块中，执行 `fs::create_directories(sub_tree_bot)` 会创建目录 `sub_tree_bot`，包括所有必需的中间目录。对于当前示例，这将在 `fs::temp_directory_path()` 中创建目录子树 `d1/d2/d3/d4`。

## 清单 17-1-4：示例 `Ch17_01_ex4()`

```cpp
void Ch17_01_ex4()
{
    // 创建 fs::paths
    fs::path base_dir = fs::temp_directory_path();
    fs::path sub_tree_top = base_dir / "d1";
    fs::path sub_tree_bot = sub_tree_top / "d2/d3/d4";
    // sub_tree_bot 路径是否存在？
    bool rc = fs::exists(sub_tree_bot);
    std::println("\nfs::exists({:s})\nrc = {:s}", sub_tree_bot.string(), rc);
    if (!rc)
    {
        // 使用 fs::create_directories 创建 sub_tree_bot
        rc = fs::create_directories(sub_tree_bot);
        std::println("\nfs::create_directories({:s})\nrc = {:s}",
                     sub_tree_bot.string(), rc);
        if (!rc)
            return;
    }
    // 向 sub_tree_top 写入测试文件
    fs::path fn1 = sub_tree_top / "TestA.txt";
    rc = MF::create_test_file(fn1);
    std::println("\nfn1.generic_string(): {:s}", fn1.generic_string());
    std::println("fn1.string():         {:s}", fn1.string());
    std::println("rc:                   {:s}", rc);
    // 向 sub_tree_bot 写入测试文件
    fs::path fn2 = sub_tree_bot / "TestB.txt";
    rc = MF::create_test_file(fn2);
    std::println("\nfn2.generic_string(): {:s}", fn2.generic_string());
    std::println("fn2.string():         {:s}", fn2.string());
    std::println("rc:                   {:s}", rc);
    // 使用 fs::remove_all 删除 sub_tree_top
    auto num_deletes = fs::remove_all(sub_tree_top);
    std::println("\nfs::remove_all({:s})\nnum_deletes = {:d}",
                 sub_tree_top.generic_string(), num_deletes);
}
```

`Ch17_01_ex4()` 中的下一个代码块使用 `MF::create_test_file(fn1)` 来创建文件 `fs::path fn1`，其值等于 `sub_tree_top / "TestA.txt"`。随后的 `std::println()` 语句执行 `fn1.generic_string()` 来打印 `fn1` 的值。该函数返回一个 `std::string`，表示 `fn1` 所包含的路径名，格式为 `fs` 通用格式。这与 `fn1.string()` 不同，后者返回的是原生操作系统格式的 `std::string`。在调用特定操作系统的 API 函数时，有时需要使用原生路径名。

`Ch17_01_ex4()` 继续执行，使用 `MF::create_test_file(fn2)` 创建测试文件 `fs::path fn2 = sub_tree_bot / "TestB.txt"`。`Ch17_01_ex4()` 的最后一个代码块利用 `num_deletes = fs::remove_all(sub_tree_top)` 来完全删除目录 `sub_tree_top`，包括其中的所有文件和下级子目录。执行 `fs::remove_all()` 后，`num_deletes` 包含已删除的目录和文件的总数。示例 `Ch17_01` 的结果如下所示。对于函数 `Ch17_01_ex4()`，请注意 Windows 系统上通用路径名格式和原生路径名格式之间的区别。

```
----- 示例 Ch17_01 的结果 -----
----- Ch17_01_ex1() -----
path1: X:\CppSTL\SourceCode\Chapter17
path1: X:\CppSTL\SourceCode\Chapter17\test1.txt
path2: C:\Users\dan\AppData\Local\Temp\
path2: C:\Users\dan\AppData\Local\Temp\test2.txt
path3: X:\CppSTL\SourceCode\Chapter17
path3: X:\CppSTL\SourceCode\Chapter17\Bad//Filename.txt
ofs.good(): false (期望 false)
----- Ch17_01_ex2() -----
path1:               X:\CppSTL\SourceCode\Chapter17\test1.txt
path1_root_name:     X:
path1_root_dir:      \
path1_root_path:     X:\
path1_relative_path: CppSTL\SourceCode\Chapter17\test1.txt
path1_parent_path:   X:\CppSTL\SourceCode\Chapter17
path1_filename:      test1.txt
path1_stem:          test1
path1_extension:     .txt
----- Ch17_01_ex3() -----
fs::exists(X:\CppSTL\SourceCode\Chapter17\sub1)
rc = false
fs::create_directory(X:\CppSTL\SourceCode\Chapter17\sub1)
rc = true
write_test_file(X:\CppSTL\SourceCode\Chapter17\sub1\TestA.txt)
rc = true
fs::exists(X:\CppSTL\SourceCode\Chapter17\sub1\TestA.txt)
rc = true
fs::remove(X:\CppSTL\SourceCode\Chapter17\sub1\TestA.txt)
rc = true
fs::remove(X:\CppSTL\SourceCode\Chapter17\sub1)
rc = true
----- Ch17_01_ex4() -----
fs::exists(C:\Users\dan\AppData\Local\Temp\d1\d2/d3/d4)
rc = false
fs::create_directories(C:\Users\dan\AppData\Local\Temp\d1\d2/d3/d4)
rc = true
fn1.generic_string(): C:/Users/dan/AppData/Local/Temp/d1/TestA.txt
fn1.string():         C:\Users\dan\AppData\Local\Temp\d1\TestA.txt
rc:                   true
fn2.generic_string(): C:/Users/dan/AppData/Local/Temp/d1/d2/d3/d4/TestB.txt
fn2.string():         C:\Users\dan\AppData\Local\Temp\d1\d2\d3\d4\TestB.txt
rc:                   true
fs::remove_all(C:/Users/dan/AppData/Local/Temp/d1)
num_deletes = 6
```

## 文件系统目录迭代器类

对于许多应用程序而言，在目录中搜索文件是一项常见的编程需求。为满足这一需求，文件系统库提供了一组类，可用于迭代目录中的元素、其文件以及任何子目录。清单 17-2-1 展示了示例 `Ch17_02_ex1()` 的源代码。该示例描述了如何使用 `fs::recursive_directory_iterator` 和 `fs::directory_entry` 类，还涵盖了一些与这些类相关的辅助函数。

```
void Ch17_02_ex1()
{
    // 注意 - 请将 code_path 更改为您系统上本书的源代码目录
#if defined(_WIN32) || defined(_WIN64)
    fs::path code_path = "x:\\CppSTL\\SourceCode";
#else
    fs::path code_path = "/home/homer/SambaWin/CppSTL/SourceCode";
#endif
    std::println("code_path: {:s}", code_path.string());
    // 使用 fs::is_directory
    bool is_dir = fs::is_directory(code_path);
    std::println("fs::is_directory({:s}): {:s}", code_path.string(), is_dir);
    if (!is_dir)
        return;
    // 初始化 recursive_directory_iterator
    fs::directory_options options = fs::directory_options::skip_permission_denied;
    fs::recursive_directory_iterator rdi =
        fs::recursive_directory_iterator(code_path, options);
    // 搜索 .cpp 和 .h 文件
    size_t num_files {0};
    size_t num_files_h {0};
    size_t num_files_cpp {0};
    for (const fs::directory_entry& dir_entry : rdi)
    {
        // 使用 is_regular_file
        if (fs::is_regular_file(dir_entry))
        {
            // 提取扩展名
            fs::path file = dir_entry.path();
            const std::string& file_ext = file.extension().string();
            // 更新文件计数
            ++num_files;
            if (file_ext == ".cpp")
                ++num_files_cpp;
            else if (file_ext == ".h")
                ++num_files_h;
        }
    }
    std::println("\nnum_files:     {:d}", num_files);
    std::println("num_files_cpp: {:d}", num_files_cpp);
    std::println("num_files_h:   {:d}", num_files_h);
}
```

清单 17-2-1

### 示例 Ch17_01 – `Ch17_02_ex1()`

`Ch17_02_ex1()` 的开头代码块将 `fs::path code_path` 初始化为本书的根源代码目录。在执行此示例之前，您必须将 `code_path` 的值更改为您系统上的正确目录。^(⁴⁶) 在下一个代码块中，调用了文件系统函数 `fs::is_directory(code_path)` 以确认 `code_path` 是一个目录。

后续代码块中的第一条语句 `fs::directory_options options = fs::directory_options::skip_permission_denied` 为 `fs::recursive_directory_iterator` 设置了遍历选项。选项 `fs::directory_options::skip_permission_denied` 指示 `fs::recursive_directory_iterator` 跳过任何会产生权限拒绝错误的目录。您还可以指定 `fs::follow_directory_symlink`，以允许遍历任何符号链接。执行 `rdi = fs::recursive_directory_iterator(code_path, options)` 会初始化一个 `fs::recursive_directory_iterator`，用于迭代 `code_path` 及其子目录中的 `fs::directory_entry` 元素。在继续之前，有必要指出，当前示例使用了显式的类名，以帮助您加速理解这些可能不熟悉的类。对于生产代码，使用关键字 `auto` 可能是更好的选择。

`for (const fs::directory_entry& dir_entry : rdi)` 的每次迭代都会更新 `dir_entry`，使其引用 `rdi.begin()`, `rdi.end()`) 范围内的下一个元素。第一个范围 `for` 循环语句 `if (fs::is_regular_file(dir_entry))` 测试 `dir_entry` 是否引用了一个普通文件。表 17-3 列出了其他支持的文件类型检查，这些检查可以使用 `fs::directory_entry` 或 `fs::path` 对象执行。您将在本章中学习这些函数的其他示例。

**表 17-3** `fs::directory_entry` 和 `fs::path` 对象支持的文件类型检查

| 名称 | `fs::directory_entry` | `fs::path` |
| :--- | :---: | :---: |
| `is_block_file` | Y | Y |
| `is_character_file` | Y | Y |
| `is_directory` | Y | Y |
| `is_empty` | N | Y |
| `is_fifo` | Y | Y |
| `is_other` | Y | Y |
| `is_regular_file` | Y | Y |
| `is_socket` | Y | Y |
| `is_symlink` | Y | Y |
| `status_known` | N | Y |

如果 `fs::is_regular_file(dir_entry)` 为 `true`，`Ch17_02_ex1()` 会使用 `fs::path file = dir_entry.path()` 和 `const std::string& file_ext = file.extension().string()` 来获取对 `file` 扩展名的引用。随后的代码块会更新计数器 `num_files`、`num_files_cpp` 和 `num_files_h`。

许多应用程序使用临时文件来维护中间结果或其他数据。随着时间的推移，旧临时文件的数量可能会变得足够大，从而对整体系统性能产生不利影响。定期清理临时文件有助于缓解这种情况。清单 17-2-2-1 展示了示例 `Ch17_02_ex2()` 的源代码。该示例演示了如何遍历临时文件目录，并根据以天为单位的阈值识别旧文件。

## `Ch17_02_ex2()` 函数解析

```cpp
void Ch17_02_ex2()
{
// 设置旧文件阈值（以天为单位）
constexpr chrono::days num_days {15};
// 旧文件搜索的基路径
fs::path base_path = fs::temp_directory_path();
// 获取当前时间
auto now = chrono::file_clock::now();
// 创建旧测试文件（确保能找到一些文件）
constexpr size_t num_levels {4};
constexpr size_t num_files {3};
fs::path test_path = base_path / "Ch17_02_ex3";
std::println("test_path: {:s}", test_path.string());
MF::create_test_files(test_path, "Ch17_02_ex3", num_levels, num_files,
now, -num_days, false);
// 设置递归目录迭代器选项
auto options = fs::directory_options::skip_permission_denied;
auto rdi = fs::recursive_directory_iterator(base_path, options);
size_t num_directories {};
size_t num_old_files {};
constexpr size_t num_old_files_print_max {25};
// 在 base_path 中搜索旧文件
for (auto const& dir_entry : rdi)
{
// 使用 is_directory
if (fs::is_directory(dir_entry))
++num_directories;
// 使用 is_regular_file
if (fs::is_regular_file(dir_entry))
{
auto lwt = dir_entry.last_write_time();
// 找到旧文件？
if (now - lwt >= num_days)
{
if (++num_old_files <= num_old_files_print_max)
{
auto s = MF::to_string(lwt);
std::println("old {:2d}: {:s} {:s}", num_old_files, s,
dir_entry.path().string());
}
}
}
}
// 打印计数并移除 test_path
std::println("\nnum_directories: {:d}", num_directories);
std::println("num_old_files:   {:d}", num_old_files);
fs::remove_all(test_path);
}
```

`Ch17_02_ex2()` 中的开头代码块将 `chrono::days num_days {15}` 初始化为旧文件阈值。然后使用 `fs::temp_directory_path()` 初始化对象 `fs::path base_path`，即顶层遍历路径。下一个代码块使用 `auto now = chrono::file_clock::now()` 获取当前时间。示例 `Ch17_02_ex2()` 使用了 `chrono::file_clock`，因为其他 `fs` 类也使用相同的时钟。

为确保遍历代码能找到一些文件，`Ch17_02_ex2()` 利用 `MF::create_test_files()` 在 `base_path` 下创建一个小的测试目录和文件子树。清单 17-2-2-2 展示了此函数的源代码，稍后将讨论。在调用 `MF::create_test_files()` 之后，`Ch17_02_ex2()` 使用 `auto options = fs::directory_options::skip_permission_denied` 和 `auto rdi = fs::recursive_directory_iterator(base_path, options)` 来初始化一个递归目录迭代器，与之前的示例类似，只是使用了关键字 `auto`。

`Ch17_02_ex2()` 中的递归目录迭代器遍历代码遵循与前一示例相同的模式。范围 `for` 循环内的第一个代码块执行 `fs::is_directory(dir_entry)` 以统计 `base_path` 中的目录数量。如果 `fs::is_regular_file(dir_entry)` 为 `true`，则执行 `lwt = dir_entry.last_write_time()` 获取 `dir_entry` 的最后数据修改时间。如果 `(now - lwt >= num_days)` 为 `true`，则 `dir_entry` 至少已有 `num_days` 天之久。执行 `MF::to_string(lwt)`（参见 `Common/MF.cpp`）将 `lwt` 转换为 `std::string` 以便显示。请注意，范围 `for` 循环中的显示代码最多打印 `num_old_files_print_max` 个文件。可在此处插入对 `fs::remove(dir_entry.path())` 的调用，以删除旧文件 `dir_entry`。

清单 17-2-2-2 展示了 `MF::create_test_files()` 的源代码。如前所述，此函数在目录 `base_dir` 下创建一个小的目录和文件子树。参数 `num_levels` 指定目录层级数，而 `num_files` 表示要在每个子目录中创建的测试文件数量。参数 `tp_base` 和 `tp_adj_days` 用于设置每个创建的测试文件的最后数据修改时间，您很快就会看到。

`MF::create_test_files()` 的开头代码块执行了 `fs::exists(base_dir)`、`fs::is_directory(base_dir)` 和 `fs::create_directory(base_dir)` 以确保 `base_dir` 存在。

`MF::create_test_files()` 外层 `for` 循环中的第一个代码块创建了子目录 `sub_dir /= std::format("D{:02d}", i)`。内层 `for` 循环创建了名为 `fs::path fn = sub_dir / std::format("{:s}-{:02d}-{:02d}.txt", base_name, i, j)` 的测试文件。

对于函数 `Ch17_02_ex2()`，这些 `for` 循环创建的目录-文件结构如下所示：

```
Ch17_02_ex3\D00\Ch17_02_ex3-00-00.txt
Ch17_02_ex3\D00\Ch17_02_ex3-00-01.txt
Ch17_02_ex3\D00\Ch17_02_ex3-00-02.txt
Ch17_02_ex3\D00\D01\Ch17_02_ex3-01-00.txt
Ch17_02_ex3\D00\D01\Ch17_02_ex3-01-01.txt
Ch17_02_ex3\D00\D01\Ch17_02_ex3-01-02.txt
Ch17_02_ex3\D00\D01\D02\Ch17_02_ex3-02-00.txt
Ch17_02_ex3\D00\D01\D02\Ch17_02_ex3-02-01.txt
Ch17_02_ex3\D00\D01\D02\Ch17_02_ex3-02-02.txt
Ch17_02_ex3\D00\D01\D02\D03\Ch17_02_ex3-03-00.txt
Ch17_02_ex3\D00\D01\D02\D03\Ch17_02_ex3-03-01.txt
Ch17_02_ex3\D00\D01\D02\D03\Ch17_02_ex3-03-02.txt
```

在清单 17-2-2-2 底部附近需要注意的另一项是 `fs::last_write_time(fn, tp_base + tp_adj_days)` 的使用。执行此重载会将文件 `fn` 的最后数据修改时间更改为 `tp_base + tp_adj_days`。

回想一下，示例函数 `Ch17_02_ex2()` 使用值 `now`（`chrono::file_clock::now()`）和 `-num_days`（`chrono::days num_days {15}`）调用了 `MF::create_test_files()`。这意味着文件 `fn` 的新最后数据修改时间比 `now` 早 15 天。^(⁴⁷) 示例 Ch17_02 的结果紧随本段之后。这些结果将根据目标系统而有所不同。

---
**清单 17-2-2-2：示例 Ch17_02 – `MF::create_test_files()`**
```cpp
void MF::create_test_files(const fs::path& base_dir, const std::string& base_name, size_t num_levels, size_t num_files,
const chrono::time_point& tp_base, chrono::days tp_adj_days, bool verbose)
{
    // 创建 base_dir
    if (fs::exists(base_dir))
    {
        if (!fs::is_directory(base_dir))
            throw std::runtime_error("fs::is_directory() 失败");
    }
    else
    {
        if (!fs::create_directory(base_dir))
            throw std::runtime_error("fs::create_directory() 失败");
    }

    fs::path sub_dir = base_dir;

    // 创建子目录和文件
    for (size_t i = 0; i < num_levels; ++i)
    {
        sub_dir /= std::format("D{:02d}", i);
        if (!fs::exists(sub_dir))
        {
            if (!fs::create_directory(sub_dir))
                throw std::runtime_error("fs::create_directory() 失败");
        }

        for (size_t j =  0; j < num_files; ++j)
        {
            fs::path fn = sub_dir /
                std::format("{:s}-{:02d}-{:02d}.txt", base_name, i, j);
            if (!MF::create_test_file(fn.string()))
                throw std::runtime_error("MF::create_test_file() 失败");

            if (verbose)
                std::println("已创建 {:s}", fn.string());

            // 设置最后写入时间
            if (tp_adj_days != chrono::days{0})
                fs::last_write_time(fn, tp_base + tp_adj_days);
        }
    }
}

bool MF::create_test_file(const std::string& name, bool empty)
{
    // 创建测试文件
    std::ofstream ofs(name, std::ios_base::out | std::ios_base::trunc);
    if (!ofs.good())
        return false;

    if (!empty)
    {
        // 向测试文件写入示例数据
        auto tp_now = chrono::system_clock::now();
        chrono::zoned_time tp_now_zt {chrono::current_zone(), tp_now};
        std::println(ofs, "测试文件:  {:s}", name);
        std::println(ofs, "创建于: {0:%F} {0:%T} {0:%Z}", tp_now);
        std::println(ofs, "创建于: {0:%F} {0:%T} {0:%Z}", tp_now_zt);
    }
    ofs.close();
    return !ofs.fail();
}

bool MF::create_test_file(const fs::path& name, bool empty)
{
    return MF::create_test_file(name.string(), empty);
}
```

## 示例 Ch17_02 的结果

```
----- 示例 Ch17_02 的结果 -----
----- Ch17_02_ex1() -----
code_path: x:\CppSTL\SourceCode
fs::is_directory(x:\CppSTL\SourceCode): true
num_files:     10219
num_files_cpp: 318
num_files_h:   175
----- Ch17_02_ex2() -----
test_path: C:\Users\dan\AppData\Local\Temp\Ch17_02_ex3
old  1: [2024-05-24 13:49:27]
C:\Users\dan\AppData\Local\Temp\Ch17_02_ex3\D00\Ch17_02_ex3-00-00.txt
old  2: [2024-05-24 13:49:27]
C:\Users\dan\AppData\Local\Temp\Ch17_02_ex3\D00\Ch17_02_ex3-00-01.txt
old  3: [2024-05-24 13:49:27]
C:\Users\dan\AppData\Local\Temp\Ch17_02_ex3\D00\Ch17_02_ex3-00-02.txt
old  4: [2024-05-24 13:49:27]
C:\Users\dan\AppData\Local\Temp\Ch17_02_ex3\D00\D01\Ch17_02_ex3-01-00.txt
old  5: [2024-05-24 13:49:27]
C:\Users\dan\AppData\Local\Temp\Ch17_02_ex3\D00\D01\Ch17_02_ex3-01-01.txt
old  6: [2024-05-24 13:49:27]
C:\Users\dan\AppData\Local\Temp\Ch17_02_ex3\D00\D01\Ch17_02_ex3-01-02.txt
old  7: [2024-05-24 13:49:27]
C:\Users\dan\AppData\Local\Temp\Ch17_02_ex3\D00\D01\D02\Ch17_02_ex3-02-00.txt
old  8: [2024-05-24 13:49:27]
C:\Users\dan\AppData\Local\Temp\Ch17_02_ex3\D00\D01\D02\Ch17_02_ex3-02-01.txt
old  9: [2024-05-24 13:49:27]
C:\Users\dan\AppData\Local\Temp\Ch17_02_ex3\D00\D01\D02\Ch17_02_ex3-02-02.txt
old 10: [2024-05-24 13:49:27]
C:\Users\dan\AppData\Local\Temp\Ch17_02_ex3\D00\D01\D02\D03\Ch17_02_ex3-03-00.txt
old 11: [2024-05-24 13:49:27]
C:\Users\dan\AppData\Local\Temp\Ch17_02_ex3\D00\D01\D02\D03\Ch17_02_ex3-03-01.txt
old 12: [2024-05-24 13:49:27]
C:\Users\dan\AppData\Local\Temp\Ch17_02_ex3\D00\D01\D02\D03\Ch17_02_ex3-03-02.txt
num_directories: 25
num_old_files:   12
```

## 文件系统辅助函数

命名空间 `std::filesystem` 包含许多辅助函数，这些函数利用 `fs::path` 执行有用的操作。本节将介绍其中一些函数，并讨论异常类 `fs::filesystem_error`。

清单 17-3-1 展示了 `Ch17_03_ex1()` 的源代码，该函数重点演示了用于生成 `fs::path` 对象各种形式的函数。

```
//-------------------------------------------------------------------------
// Ch17_03_ex.cpp
//-------------------------------------------------------------------------
#include 
#include "Ch17_03.h"
#include "MF.h"
namespace fs = std::filesystem;
void Ch17_03_ex1()
{
auto print_path_info = []
(const char* msg, const fs::path& p)
{
// 打印路径
std::println("\n{:s}", msg);
std::println("原始字符串:     {:s}", p.string());
std::println("通用字符串: {:s}", p.generic_string());
// 组合路径形式
fs::path absolute = fs::absolute(p);
fs::path canonical = fs::canonical(p);
fs::path relative = fs::relative(p);
std::println("绝对路径:       {:s}", absolute.string());
std::println("规范路径:      {:s}", canonical.string());
std::println("相对路径:       {:s}", relative.string());
};
// print_path_info 示例 #1
fs::path path1 = "../../test1.txt";
MF::create_test_file(path1);
print_path_info("path1 信息:", path1);
fs::remove(path1);
// print_path_info 示例 #2
fs::path path2_base = fs::current_path() / "D0";
fs::path path2 = path2_base / "D1/D2";
fs::create_directories(path2);
path2 /= "test2.txt";
MF::create_test_file(path2);
print_path_info("path2 信息:", path2);
fs::remove_all(path2_base);
}
清单 17-3-1
示例 Ch17_03 – Ch17_03_ex1()
```

函数 `Ch17_03_ex1()` 首先定义了 lambda 表达式 `print_path_info()`，该表达式打印与参数 `const fs::path& p` 相关的路径信息。该 lambda 中的前两个 `std::println()` 语句利用 `p.string()` 和 `p.generic_string()` 来打印 `p` 中包含的路径名。回想一下，前者以原生操作系统格式返回 `std::string` 路径名，而后者以 `fs`（即 `std::filesystem`）通用格式返回路径名。

接下来的三个语句生成各种 `fs::path` 格式。例如，`fs::path absolute = fs::absolute(p)` 组合出一个指向 `p` 所表示文件系统对象的明确路径。根据 ISO C++23 规范，强烈建议实现避免在 `fs::absolute()` 中进行文件系统查询和不存在文件错误（即 `fs::exists(p)` 为 `false`），但这并非强制保证。

接下来是 `fs::path canonical = fs::canonical(p)`，它组合出一个 `fs` 通用格式的绝对路径，该路径不包含符号链接、点或点点元素。如果 `p` 指定的文件不存在，执行 `fs::canonical(p)` 将抛出异常。

最后一个路径组合示例 `fs::path relative = fs::relative(p)` 组合出一个相对于 `fs::current_path()` 的 `fs::path` 相对（非绝对）路径。在此使用示例中，如果操作系统 API 错误阻止了相对路径的成功组合，执行 `fs::relative(p)` 将抛出异常。稍后将详细介绍这一点。

`Ch17_03_ex1()` 中的其余代码执行 `print_path_info()`。第一个示例使用 `fs::path path1 = "../../test1.txt"` 作为测试路径，而第二个示例使用 `fs::current_path() / "D0/D1/D2/test2.txt"`。以下是 `print_path_info()` 在 Windows 系统上产生的输出示例：

# 路径信息示例

**Windows 系统输出示例：**
```
path1 信息:
原始字符串:     ../../test1.txt
通用字符串: ../../test1.txt
绝对路径:       X:\CppSTL\test1.txt
规范路径:      \\carbon2\SambaShare\CppSTL\test1.txt
相对路径:       ..\..\test1.txt
path2 信息:
原始字符串:     X:\CppSTL\SourceCode\Chapter17\D0\D1/D2\test2.txt
通用字符串: X:/CppSTL/SourceCode/Chapter17/D0/D1/D2/test2.txt
绝对路径:       X:\CppSTL\SourceCode\Chapter17\D0\D1\D2\test2.txt
规范路径:      \\carbon2\SambaShare\CppSTL\SourceCode\Chapter17\D0\D1\D2\test2.txt
相对路径:       D0\D1\D2\test2.txt
```

**Linux 系统输出示例：**
```
path1 信息:
原始字符串:     ../../test1.txt
通用字符串: ../../test1.txt
绝对路径:       /home/homer/SambaWin/CppSTL/SourceCode/Chapter17/../../test1.txt
规范路径:      /home/homer/SambaWin/CppSTL/test1.txt
相对路径:       ../../test1.txt
path2 信息:
原始字符串:     /home/homer/SambaWin/CppSTL/SourceCode/Chapter17/D0/D1/D2/test2.txt
通用字符串: /home/homer/SambaWin/CppSTL/SourceCode/Chapter17/D0/D1/D2/test2.txt
绝对路径:       /home/homer/SambaWin/CppSTL/SourceCode/Chapter17/D0/D1/D2/test2.txt
规范路径:      /home/homer/SambaWin/CppSTL/SourceCode/Chapter17/D0/D1/D2/test2.txt
相对路径:       D0/D1/D2/test2.txt
```

# 错误报告方法

本章迄今为止介绍的 `std::filesystem` 示例都使用了函数重载，这些重载在底层操作系统 API 错误发生时抛出 `fs::filesystem_error` 异常。大多数 `fs` 函数还定义了一个 `noexcept` 重载，通过 `std::error_code` 返回错误信息。清单 17-3-2 展示了示例 `Ch17_03_ex2()` 的源代码，该示例更详细地演示了两种错误报告方法。

```cpp
void create_dir(const char* msg, const fs::path& dir)
{
std::println("\n{:s} - 目录: {:s}", msg, dir.string());
// 使用 fs::create_directory (noexcept) 和 std::error_code
std::error_code ec {};
if (fs::create_directory(dir, ec))
std::println("#1 - 已创建目录 {:s}", dir.string());
else
{
if (!ec)
std::println("#1 - 目录 {:s} 已存在", dir.string());
else
{
std::println("ec.value:   {:d}", ec.value());
std::println("ec.message: {:s}", ec.message());
}
}
// 使用 fs::create_directory 和 fs::filesystem_error
try
{
if (fs::create_directory(dir))
std::println("#2 - 已创建目录 {:s}", dir.string());
else
std::println("#2 - 目录 {:s} 已存在", dir.string());
}
catch (const fs::filesystem_error& ex)
{
// std::exception 信息
std::println("\n 捕获到 fs::filesystem_error 异常");
std::println("what():           {:s}", ex.what());
// fs::filesystem_error 信息
std::println("path1():          {:s}", ex.path1().string());
std::println("path2():          {:s}", ex.path2().string());
std::println("code().value():   {:d}", ex.code().value());
std::println("code().message(): {:s}", ex.code().message());
}
}

void Ch17_03_ex2()
{
// 使用有效路径调用 create_dir
fs::path dir1 = fs::temp_directory_path() / "good_dir_name";
create_dir("测试用例 #1", dir1);
create_dir("测试用例 #2", dir1);
fs::remove(dir1);

// 使用无效路径调用 create_dir
fs::path dir2 = fs::temp_directory_path() / "bad//_dir_name";
create_dir("测试用例 #3", dir2);
}
```

**清单 17-3-2** 示例 `Ch17_03` – `Ch17_03_ex2()`

## 代码解析

清单 17-3-2 首先定义了一个名为 `create_dir()` 的函数。执行此函数会使用 `fs::create_directory()` 的两种不同重载。

在 `create_dir()` 函数开头附近，使用 `fs::create_directory(dir, ec)` 来创建目录 `dir`。如果 `dir` 是新创建的，此函数返回 `true`；否则返回 `false`。请注意，返回 `false` 的情况包括存在一个与 `dir` 同名的目录。如果在执行 `fs::create_directory(dir, ec)` 期间发生操作系统 API 错误，则通过参数 `std::error_code ec` 返回一个特定于操作系统的错误码。如果 `fs::create_directory(dir, ec)` 返回 `false`，`create_dir()` 会检查 `ec` 以确定 `dir` 是已存在还是发生了操作系统 API 错误。如果是后者，`create_dir()` 会打印 `ec.value()` 和 `ec.message()`，其中包含特定于操作系统的错误码和消息。

`create_dir()` 的第二部分使用 `fs::create_directory(dir)` 和 `try`-`catch` 结构来创建目录 `dir`。与其 `std::error_code` 重载版本类似，如果 `dir` 是新创建的，执行 `fs::create_directory(dir)` 返回 `true`；否则返回 `false`（`dir` 已存在）。如果发生阻止成功创建 `dir` 的操作系统 API 错误，`fs::create_directory()` 会抛出一个 `fs::filesystem_error` 异常。

在 `create_dir()` 的 `catch` 块中，`ex.path1()` 返回一个对应于 `dir` 的 `fs::path`，而 `ex.code().value()` 和 `ex.code().message()` 包含特定于操作系统的错误信息。更一般地说，当一个 `fs` 函数抛出 `fs::filesystem_error` 异常（`ex`）时，`ex.path1()` 对应于抛出异常函数的第一个 `fs::path` 参数，而 `ex.path2()` 对应于第二个 `fs::path` 参数（如果有的话）。执行 `ex.code()` 返回一个包含关于该异常的特定于操作系统信息的 `const std::error_code&` 引用。

函数 `Ch17_03_ex2()` 中的 C++ 代码使用有效和无效的目录名来练习 `create_dir()`。

示例`Ch17_03_ex3()`，如清单17-3-3所示，重点展示了表17-3中额外文件类型检查函数的使用。在清单17-3-3的开头附近定义了lambda表达式`print_types()`，如果参数`const fs::path& p`存在，它会打印与其相关的类型信息。请注意，此函数使用`std::error_code`重载来避免抛出`std::filesystem_error`异常。这样做的原因是，在Linux系统上使用特定于Windows的路径（例如`C:\Windows\notepad.exe`）调用`fs::is_`函数会生成一个`fs::filesystem_error`异常。

```
void Ch17_03_ex3()
{
auto print_types = [](const fs::path& p)
{
std::println("\npath: {:s}", p.string());
// 下面的代码使用 fs std::error_code 重载，这些重载是 noexcept 的
std::string s {"| "};
std::error_code ec {};
if (fs::exists(p, ec))
{
if (fs::is_block_file(p, ec))
s += "is_block_file | ";
if (fs::is_character_file(p, ec))
s += "is_character_file | ";
if (fs::is_directory(p, ec))
s += "is_directory | ";
if (fs::is_fifo(p, ec))
s += "is_fifo | ";
if (fs::is_other(p, ec))
s += "is_other | ";
if (fs::is_regular_file(p, ec))
s += "is_regular_file | ";
if (fs::is_socket(p, ec))
s += "is_socket | ";
if (fs::is_symlink(p, ec))
s += "is_symlink | ";
if (fs::is_empty(p, ec))
s += "is_empty |";
}
else
s += "does not exist |";
if (s == "")
s += "unknown or implementation specific |";
std::println("{:s}", s);
};
// 使用 create_directory
fs::path test_path1 = fs::temp_directory_path() / "Ch17_03_ex2";
fs::create_directory(test_path1);
fs::path test_path2 = test_path1 / "EmptyDir";
fs::create_directory(test_path2);
// 创建测试文件
fs::path test_file1 = test_path1 / "test1-data-file.txt";
MF::create_test_file(test_file1);
fs::path test_file2 = test_path1 / "test2-empty-file.txt";
MF::create_test_file(test_file2, true);
// 打印类型
print_types(test_path1);
print_types(test_path2);
print_types(test_file1);
print_types(test_file2);
// 测试 Windows 路径
print_types("C:\\");
print_types("C:\\Windows\\notepad.exe");
print_types("\\\\carbon2\\projects");
// 测试 Linux 及类似操作系统的路径
print_types("/etc");
print_types("/etc/fstab");
print_types("/dev/sda");
print_types("/dev/tty0");
fs::remove_all(test_path1);
}
清单 17-3-3
示例 Ch17_03 – Ch17_03_ex3()
```

在`print_types()`定义之后，`Ch17_03_ex3()`使用`fs::create_directory()`和`MF::create_test_file()`创建了几个测试目录和文件。随后的代码块利用`print_types()`来显示这些文件的类型信息。`Ch17_03_ex3()`的最后两个代码块使用特定于Windows和Linux的`fs::path`来练习`print_types()`。以下是示例Ch17_03的结果：

### 代码运行示例

```
----- Results for example Ch17_03 -----
----- Ch17_03_ex1() -----
path1 information:
raw string:     ../../test1.txt
generic string: ../../test1.txt
absolute:       X:\CppSTL\test1.txt
canonical:      \\carbon2\SambaShare\CppSTL\test1.txt
relative:       ..\..\test1.txt
path2 information:
raw string:     X:\CppSTL\SourceCode\Chapter17\D0\D1/D2\test2.txt
generic string: X:/CppSTL/SourceCode/Chapter17/D0/D1/D2/test2.txt
absolute:       X:\CppSTL\SourceCode\Chapter17\D0\D1\D2\test2.txt
canonical:      \\carbon2\SambaShare\CppSTL\SourceCode\Chapter17\D0\D1\D2\test2.txt
relative:       D0\D1\D2\test2.txt
----- Ch17_03_ex2() -----
test case #1 - dir: C:\Users\dan\AppData\Local\Temp\good_dir_name
#1 - created directory C:\Users\dan\AppData\Local\Temp\good_dir_name
#2 - directory C:\Users\dan\AppData\Local\Temp\good_dir_name already exists
test case #2 - dir: C:\Users\dan\AppData\Local\Temp\good_dir_name
#1 - directory C:\Users\dan\AppData\Local\Temp\good_dir_name already exists
#2 - directory C:\Users\dan\AppData\Local\Temp\good_dir_name already exists
test case #3 - dir: C:\Users\dan\AppData\Local\Temp\bad//_dir_name
ec.value:   3
ec.message: The system cannot find the path specified.
caught fs::filesystem_error exception
what():           create_directory: The system cannot find the path specified.:
"C:\Users\dan\AppData\Local\Temp\bad//_dir_name"
path1():          C:\Users\dan\AppData\Local\Temp\bad//_dir_name
path2():
code().value():   3
code().message(): The system cannot find the path specified.
----- Ch17_03_ex3() -----
path: C:\Users\dan\AppData\Local\Temp\Ch17_03_ex2
| is_directory |
path: C:\Users\dan\AppData\Local\Temp\Ch17_03_ex2\EmptyDir
| is_directory | is_empty |
path: C:\Users\dan\AppData\Local\Temp\Ch17_03_ex2\test1-data-file.txt
| is_regular_file |
path: C:\Users\dan\AppData\Local\Temp\Ch17_03_ex2\test2-empty-file.txt
| is_regular_file | is_empty |
path: C:\
| is_directory |
path: C:\Windows\notepad.exe
| is_regular_file |
path: \\carbon2\projects
| is_directory |
path: /etc
| does not exist |
path: /etc/fstab
| does not exist |
path: /dev/sda
| does not exist |
path: /dev/tty0
| does not exist |
```

## 文件系统复制函数

本章的最后一个示例将讲解如何使用复制函数 `fs::copy_file()` 和 `fs::copy()`。在代码清单 17-4-1 中，`Ch17_04_ex1()` 的执行首先会创建一个名为 `fs::temp_directory_path() / "Ch17_04_ex1"` 的测试目录。在接下来的代码块中，`Ch17_04_ex1()` 利用 `fs::path test_file1 = test_path / "TestFile1.txt"` 和 `MF::create_test_file(test_file1)` 创建了一个源测试文件。随后的语句 `fs::path test_file2 = test_path / "TestFile2.txt"` 则建立了一个目标测试文件。

```cpp
//-------------------------------------------------------------------------
// Ch17_04_ex.cpp
//-------------------------------------------------------------------------
#include 
#include "Ch17_04.h"
#include "MF.h"
namespace fs = std::filesystem;
void Ch17_04_ex1()
{
// 创建测试目录
std::error_code ec {};
fs::path test_path = fs::temp_directory_path() / "Ch17_04_ex1";
if (fs::exists(test_path))
remove_all(test_path);      // 用于调试/测试
if (!fs::create_directory(test_path, ec))
{
std::println("ec: {:s}", ec.message());
return;
}
// 创建测试文件
fs::path test_file1 = test_path / "TestFile1.txt";  // 源文件
MF::create_test_file(test_file1);
fs::path test_file2 = test_path / "TestFile2.txt";  // 目标文件
for (int i = 0; i < 3; ++i)
{
// 设置 `copy_options`（默认为 `fs::copy_options::none`）
fs::copy_options copy_opt {};
if (i == 2)
copy_opt = fs::copy_options::overwrite_existing;
std::println("\n 使用 `fs::copy_file()` - 测试 #{:d}", i);
std::println("源文件:      {:s}", test_file1.string());
std::println("目标文件: {:s}", test_file2.string());
// 使用 `copy_file`（当 `i == 1` 时失败）
bool status = fs::copy_file(test_file1, test_file2, copy_opt, ec);
std::println("状态:           {:s}", status);
std::println("`ec.message()`:     {:s}", ec.message());
}
fs::remove_all(test_path);
}
```
代码清单 17-4-1
示例 `Ch17_04` – `Ch17_04_ex1()`

在 `Ch17_04_ex1()` 的 `for` 循环中，语句 `fs::copy_options copy_opt {}` 将 `copy_opt` 默认初始化为 `fs::copy_options::none` 以供后续使用。类 `fs::copy_options` 是一个位掩码常量的 `enum`，用于指定 `fs::copy_file()` 和 `fs::copy()` 的复制行为偏好。表 17-4 列出了可用的选项。

### 表 17-4

类 `copy_options` 的位掩码常量

| 分组（复制类型） | 位掩码常量 (`fs::copy_options::`) | 描述 |
| --- | --- | --- |
| 已存在的目标文件 (`fs::copy_file()`) | `none` | 如果文件已存在则报错 |
| | `skip_existing` | 跳过对已存在文件的覆盖 |
| | `overwrite_existing` | 覆盖已存在的文件 |
| | `update_existing` | 如果已存在文件比替换文件旧，则覆盖它 |
| 子目录 (`fs::copy()`) | `none` | 不复制子目录 |
| | `recursive` | 递归复制子目录及其文件 |
| 符号链接 (`fs::copy()`) | `none` | 跟随符号链接 |
| | `copy_symlinks` | 将符号链接复制为符号链接 |
| | `skip_symlinks` | 忽略符号链接 |
| 复制形式 (`fs::copy()`) | `none` | 复制内容 |
| | `directories_only` | 仅复制目录；跳过非目录文件 |
| | `create_symlinks` | 创建符号链接而非复制文件；除非目标路径位于当前目录，否则源路径必须是绝对路径 |
| | `create_hard_links` | 创建硬链接而非复制文件 |

`Ch17_04_ex1()` 中的 `for` 循环会执行三次。在第一次迭代中，执行 `fs::copy_file(test_file1, test_file2, copy_opt, ec)` 将 `test_file1` 复制到 `test_file2`。在第二次迭代中，由于 `test_file2` 已存在，`fs::copy_file()` 的执行会失败。为了修改此默认行为，`Ch17_04_ex1()` 在 `for` 循环的第三次迭代中，于调用 `fs::copy_file()` 之前将 `copy_opt` 设置为 `fs::copy_options::overwrite_existing`。

### 代码清单 17-4-2

示例 `Ch17_04_ex2()` 的源代码。此示例利用 `fs::copy()` 将一个目录中的文件递归复制到一个新目录。

```cpp
void Ch17_04_ex2()
{
    std::error_code ec {};
    // 创建路径名
    fs::path source_dir = fs::temp_directory_path() / "Ch17_04_ex2_S";
    fs::path dest_dir = fs::temp_directory_path() / "Ch17_04_ex2_D";
    fs::remove_all(source_dir, ec);     // 移除旧目录
    fs::remove_all(dest_dir, ec);       // （用于调试/测试）
    // 在 source_dir 中创建测试文件（remove_all 已删除）
    if (!fs::create_directory(source_dir))
        throw std::runtime_error("create_directory() 失败");
    MF::create_test_files(source_dir, "Ch17_04_ex2", 4, 3);
    // 将 source_dir 复制到 dest_dir（fs::copy() 返回 void）
    fs::copy_options copy_opt = fs::copy_options::recursive;
    fs::copy(source_dir, dest_dir, copy_opt, ec);
    if (ec)
    {
        std::println("错误: {:s}", ec.message());
        return;
    }
    // 显示 source_dir 和 dest_dir 中的文件
    for (int i = 0; i < 2; ++i)
    {
        fs::path display_path = (i == 0) ? source_dir : dest_dir;
        std::println("\ndisplay_path: {:s}", display_path.string());
        for (auto const& de : fs::recursive_directory_iterator(display_path))
        {
            if (fs::is_directory(de) || fs::is_regular_file(de))
                std::println("{:s}", de.path().string());
        }
    }
    fs::remove_all(source_dir);
    fs::remove_all(dest_dir);
}
```

函数 `Ch17_04_ex2()` 利用 `MF::create_test_files(source_dir, "Ch17_04_ex2", 4, 3)` 在 `source_dir` 下创建了一个目录树（关于 `MF::create_test_files()` 请参见代码清单 17-2-2-2）。在接下来的代码块中，执行 `fs::copy(source_dir, dest_dir, copy_opt, ec)` 会递归地将 `source_dir` 中的所有子目录和文件复制到 `dest_dir`。请注意，此处 `copy_opt` 被设置为 `fs::copy_options::recursive`，从而启用了递归复制。在执行 `fs::copy()` 之后，会检查 `std::error_code ec` 以确定是否发生了任何错误。

`Ch17_04_ex2()` 的最后一个代码块包含一个 `for` 循环，该循环利用 `fs::recursive_directory_iterator()` 来打印 `source_dir` 和 `dest_dir` 中的文件。以下是示例 Ch17_04 的结果：

## 示例 Ch17_04 的结果

```
----- 示例 Ch17_04 的结果 -----
----- Ch17_04_ex1() -----
使用 fs::copy_file() - 测试 #0
源文件:      C:\Users\dan\AppData\Local\Temp\Ch17_04_ex1\TestFile1.txt
目标文件:    C:\Users\dan\AppData\Local\Temp\Ch17_04_ex1\TestFile2.txt
状态:           true
ec.message():     操作成功完成。
使用 fs::copy_file() - 测试 #1
源文件:      C:\Users\dan\AppData\Local\Temp\Ch17_04_ex1\TestFile1.txt
目标文件:    C:\Users\dan\AppData\Local\Temp\Ch17_04_ex1\TestFile2.txt
状态:           false
ec.message():     文件已存在。
使用 fs::copy_file() - 测试 #2
源文件:      C:\Users\dan\AppData\Local\Temp\Ch17_04_ex1\TestFile1.txt
目标文件:    C:\Users\dan\AppData\Local\Temp\Ch17_04_ex1\TestFile2.txt
状态:           true
ec.message():     操作成功完成。
----- Ch17_04_ex2() -----
显示路径: C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S\D00
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S\D00\Ch17_04_ex2-00-00.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S\D00\Ch17_04_ex2-00-01.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S\D00\Ch17_04_ex2-00-02.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S\D00\D01
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S\D00\D01\Ch17_04_ex2-01-00.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S\D00\D01\Ch17_04_ex2-01-01.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S\D00\D01\Ch17_04_ex2-01-02.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S\D00\D01\D02
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S\D00\D01\D02\Ch17_04_ex2-02-00.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S\D00\D01\D02\Ch17_04_ex2-02-01.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S\D00\D01\D02\Ch17_04_ex2-02-02.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S\D00\D01\D02\D03
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S\D00\D01\D02\D03\Ch17_04_ex2-03-00.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S\D00\D01\D02\D03\Ch17_04_ex2-03-01.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_S\D00\D01\D02\D03\Ch17_04_ex2-03-02.txt
显示路径: C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D\D00
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D\D00\Ch17_04_ex2-00-00.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D\D00\Ch17_04_ex2-00-01.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D\D00\Ch17_04_ex2-00-02.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D\D00\D01
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D\D00\D01\Ch17_04_ex2-01-00.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D\D00\D01\Ch17_04_ex2-01-01.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D\D00\D01\Ch17_04_ex2-01-02.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D\D00\D01\D02
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D\D00\D01\D02\Ch17_04_ex2-02-00.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D\D00\D01\D02\Ch17_04_ex2-02-01.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D\D00\D01\D02\Ch17_04_ex2-02-02.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D\D00\D01\D02\D03
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D\D00\D01\D02\D03\Ch17_04_ex2-03-00.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D\D00\D01\D02\D03\Ch17_04_ex2-03-01.txt
C:\Users\dan\AppData\Local\Temp\Ch17_04_ex2_D\D00\D01\D02\D03\Ch17_04_ex2-03-02.txt
```

## 本章小结

以下是本章的关键学习要点：

*   `fs::path` 类的实例包含一个表示文件系统路径的字符串路径名。

*   `fs::path` 类支持多种路径名表示形式，包括绝对路径、相对路径和规范路径。

*   `fs::path` 对象不一定对应存储设备上实际文件的存在。

*   `fs::current_path()` 和 `fs::temp_directory_path()` 函数返回包含当前工作目录和临时目录的 `fs::path` 对象。

*   `fs::recursive_directory_iterator` 和 `fs::directory_entry` 类用于迭代目录、其文件以及任何子目录中的元素。

*   文件系统函数 `fs::create_directory()` 和 `fs::remove()` 用于创建和删除单个目录。文件系统函数 `fs::create_directories()` 和 `fs::remove_all()` 用于创建和删除目录及其所有文件和子目录。

*   文件系统函数 `fs::copy_file()` 和 `fs::copy()` 用于复制文件和目录。复制操作的行为偏好通过 `enum class fs:copy_options` 的位掩码值来指定。

*   大多数 `fs` 函数定义了两个重载。第一种类型包括需要显式 `std::error_code` 参数来处理错误结果的函数。这些函数被声明为 `noexcept`。非 `std::error_code` 的重载会抛出 `fs::filesystem_error` 异常来报告严重错误，包括来自底层操作系统的 API 错误。

脚注 1   2   3