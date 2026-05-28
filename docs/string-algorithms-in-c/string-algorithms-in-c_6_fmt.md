# 6. 结论

至此，你已经读完了《C 语言中的字符串算法》一书。在本书中，我介绍了字符串搜索的关键算法和数据结构，并提供了教科书上常省略的实现细节。关于精确搜索，以及后缀树和后缀数组的构建、操作与搜索，还有更多算法无法在本书中一一涵盖，但我鼓励你去寻找并实现它们。读完本书后，你应该对如何高效实现此类算法，以及如何使用迭代器让用户轻松使用你的实现有了概念。你可以在 GitHub 上找到本书中的所有算法，以及测试和性能测量程序形式的示例代码：`https://github.com/mailund/stralg`。希望你喜欢这本书。

## 索引

A
`Aho-Corasick (AC)` 算法 失败链接 迭代器 匹配与不匹配 缺失匹配问题 输出列表与匹配 输出列表 预处理 字典树结构
对齐
`alloc_suffix_tree()`
`alph_size`
`append_child()`
近似搜索 比较 `Li-Durbin` 算法 参见 `Li-Durbin` 算法 局部对齐与 `CIGAR` 符号 后缀树 基于数组的算法 基于数组的子节点

B
向后边界数组 二分查找 位数组宏 `bool` 数组 边界数组 边界数组构造算法 边界数组跳转表 边界数组 字符串的边界
`Boyer-Moore (BM)` 算法 边界数组 结合跳转表 跳转规则一 向后边界数组 边界数组跳转表 计算 `Z` 数组 基于反向边界的跳转表 匹配 后缀指向边界端点 前缀与后缀 受限的反向边界数组 反向边界数组 反向计算-反向策略 端点的唯一性 `Z` 数组 基于 `Z` 的跳转表 跳转规则二 边界数组跳转范围 受限的反向边界数组 反向边界数组
`Boyer-Moore-Horspool (BMH)` 算法 暴力方法 编辑云，构建 `at_beginning` 变量 `CIGAR` 表示 删除与匹配操作 模式 `pattern_front` 与 `edits_front` 推送信息 推送操作 递归 递归版本 栈帧 桶
`Burrows-Wheeler` 变换 (`BWT`) `C` 和 `O` 表 构造 构造时间 运行时间 搜索算法 搜索 字符串变换
`C`
`CHECK_INDEX()`
`CIGAR` 格式 `CIGAR` 字符串 代码约定
`compute_failure_link_for_node()`
`compute_failure_link_node()`
`const` 字符串
构造 `SA3` 构造函数
`construct_u()`
约定 `C` 语言的 `qsort()` 函数

D
数据结构 列表 队列 向量 深度优先遍历
`dequeue_pointer()`
分治算法 分治方法

E
`edge_length()` 函数 编辑云
`edits_to_cigar()` 函数
`enqueue_pointer()`
`enqueue_siblings()`
`equal3()` 函数
精确搜索 `Aho-Corasick` 算法 边界 `Boyer-Moore` 参见 `Boyer-Moore (BM)` 算法 `BMH` 算法 扩展最右表 `KMP` 算法 朴素算法 字典树 参见 字典树

F
`fast_scan()` 函数
`find_buckets_beginnings()`
`find_buckets_ends()`
`find_outgoing_edge()` 函数
`find_rightmost()` 函数

G
全局对齐 图形化表示法 图形化字符串表示法

H
堆分配数组

I, J
输入字符串
`insert_child()` 函数 逆后缀数组 (`ISA`)
`is_trie_root()` 迭代器初始化函数 迭代器结构

K
`Knuth-Morris-Pratt (KMP)` 算法

L
`lcp_insert()`
`lcp_traverse()` 叶子迭代器 最左 `S` (`LMS`) 索引 `LEX3` 字母表 `Li-Durbin` 算法 近似匹配迭代器 `BWT` 搜索 `bwt_table` 数据结构 `CIGAR` `D` 表 `D_table` 变量 编辑操作，构建 `edits_buf` 变量 增量迭代器 `L`, `R` 和 `next_interval` 变量 `O` 表，构建 递归搜索 反向字符串 `ro_table` 后缀数组 后缀数组 线性算法 列表 `LMS` 字符串 `LMS` 子串 局部对齐 最长公共前缀 (`LCP`) 数组 数组计算 分支长度 构建遍历
`lower_bound_search()` 函数

M
`malloc()`
`map_lex3()` 函数
`map_s_s12()` 函数
`map_u_s()` 匹配结构
`McCreight` 算法 构建后缀树 边分割 `fast_scan()` 后缀搜索的一般情况 头与后缀链接 跳转指针 主函数 不匹配
`naive_insert()` 后缀链接路径 前缀匹配 运行时间 慢扫描 (扫描 2) 时间使用 后缀 `i` 后缀链接
`suffix_search()` 术语与符号 后缀链接的唯一性 `McCreight` 的后缀树构建算法 内存高效算法 内存减少 分配与释放桶 位数组 位数组宏 `bool` 数组 桶的起点与终点 `find_buckets_beginnings()` 输入字符串 缩减字符串
`reduce_SA()` 函数
`sort_SA()` 后缀数组 `UNDEFINED`
`merge_suffix_arrays()` 函数 合并数组 `m12` 变量

N, O
朴素算法，精确搜索 朴素构建算法 边分割 `find_outgoing_edge()` 函数 `insert_child()` `naive_insert()` `naive_suffix_tree()` 函数 `out_letter()` 移除子节点 扫描单符号字符串 `split_edge()` 遍历树 `naive_insert()` 函数 朴素排序算法 `naive_suffix_tree()`
`new_node()` 函数
`next_ac_match()`
`next_bmh_match()`
`next_bm_match()`
`next_st_leaf()` 符号

P
父指针 模式 `pattern_front` 指针 模式匹配算法 基准元素 `pointer_queue` 数据结构 `pointer_queue_front()` `pool` 变量 前缀树 真前缀

Q
`qsort()` 函数 队列

R
`radix_sort()` 函数
`radix_sort_3()`
`range_length()`
`RAWKEY()` 缩减后缀数组
`reduce_SA()` 函数 重映射函数
`remap_lex3()` 函数
`remap_LMS()` 重映射
`REPORT()` 函数 `report_function` `report_function_data` 受限的向后边界数组 受限边界数组 受限的反向边界数组 反向边界数组 反向模式前缀 反向的受限边界数组 反向字符串搜索 反向 `Z` 数组
`reverse_push()` 函数

S
排序 `sa12`
`sa_is_construction()` 采样诱导排序 (`SA-IS`) 算法。另见 倾斜算法 桶结构 将字符串分类为 `S` 和 `L` 实现 输入字符串 最左 `S` (`LMS`) 索引 `LEX3` 字母表 线性时间构建算法 `LMS` 字符串 `LMS` 子串 `L` 后缀 内存减少 字符串 `mississippi$` 有序的 `LMS` 后缀 缩减字符串 `L` 和 `S` 字符串的结构 搜索算法 搜索 二分查找 边界数组 `BWT` 参见 `Burrows-Wheeler` 变换 (`BWT`) 后缀树 哨兵 `shared_buffers` 倾斜算法 构造 `SA3` `alph_size` 和 `shared_buffers` 参数 缓冲区 构造函数 `helper_buffer0` 和 `helper_buffer1` 合并 `SA12` 和 `SA3` 基数排序函数 `RAWKEY()` `shared_buffer` 结构体 `skew_buffers` 结构体 构造函数 合并数组 概述 递归排序 `sa12` `sa12` 和 `sa3`
`skew_rec()`
`sort_SA()`
`sprintf()` 函数
`st_compute_sa_and_lcp()` 字符串比较 `string_front`
`string_in_trie()` 函数 `string_label` 变量 `struct skew_buffers`
`st_search()`
后缀数组 (`SA`) 比较 构造 构造时间 释放 分治方法 `LCP` 数组 最长公共前缀数组 内存效率 表示 反向字符串 `SA-IS` 算法 参见 采样诱导排序 (`SA-IS`) 算法 搜索 参见 搜索 倾斜算法 更小的内存占用 结构 后缀索引 后缀树 遍历 简单构造 后缀标签 后缀链接指针 后缀链接
`suffix_search()`
`suffix_tree` 结构 后缀树 压缩字典树 概念与实际 `McCreight` 算法 参见 `McCreight` 算法 朴素构建算法 参见 朴素构建算法 表示 `SA` 和 `LCP` 数组 搜索 字典树 后缀字典树

T
字典树 `Aho-Corasick (AC)` 算法 参见 `Aho-Corasick (AC)` 算法 构造 构建 数据结构 释放 `get_trie_node()` 初始化 前缀树 表示 哨兵 字符串 `string_in_trie()` 函数 结构 子串到节点

U
`upper_bound_search()`

V
向量

W, X, Y
最坏情况比较时间 最坏情况二次时间算法

Z
`Z` 数组 `Z` 数组构造算法 基于 `Z` 的跳转表