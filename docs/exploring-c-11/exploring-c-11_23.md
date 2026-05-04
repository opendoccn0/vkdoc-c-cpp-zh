# 23. 匿名函数

摘要

调用算法的一个问题是，有时谓词或转换函数必须声明在远离其调用位置的地方。通过使用恰当描述性的名称，可以缓解这个问题，但通常该函数非常简单，如果您能将其功能直接放在标准算法的调用中，程序会更容易阅读。C++ 11 中的一个新特性正好实现了这一点。

调用算法的一个问题是，有时谓词或转换函数必须声明在远离其调用位置的地方。通过使用恰当描述性的名称，可以缓解这个问题，但通常该函数非常简单，如果您能将其功能直接放在标准算法的调用中，程序会更容易阅读。C++ 11 中的一个新特性正好实现了这一点。



## Lambda 表达式

C++ 11 允许你将函数定义为表达式。你可以将此函数传递给算法、将其保存在变量中或立即调用它。这种函数被称为 lambda，至于原因，只有计算机科学家才会理解甚至关心。如果你不是计算机科学家，别担心，只需知道当极客们谈论 lambda 时，他们只是在谈论未命名的函数。作为快速入门，清单 23-1 重写了清单 22-1，以使用 lambda。

**清单 23-1. 调用 `transform` 将 Lambda 应用于数组的每个元素**

`#include <algorithm>`

`#include <iostream>`

`#include <iterator>`

`#include <vector>`

`int main()`

`{`

   `std::vector<int> data{};`

   `std::copy(std::istream_iterator<int>(std::cin),`

             `std::istream_iterator<int>(),`

             `std::back_inserter(data));`

   `std::transform(data.begin(), data.end(), data.begin(), [](int x) { return x * 2; });`

   `std::copy(data.begin(), data.end(),`

             `std::ostream_iterator<int>(std::cout, "\n"));`

`}`

这个 lambda 看起来几乎像一个函数定义。lambda 以方括号开头，而不是函数名。后面跟着通常的函数参数和复合语句。缺少了什么？_______________________________________

没错，函数的返回类型。当 lambda 的函数体只包含一个 `return` 语句时，编译器会根据返回表达式的类型推导出函数的类型。在这个例子中，返回类型是 `int`。

使用 lambda，程序稍微简短了一些，并且更易于阅读。你无需寻找 `times_two()` 的定义来了解它的功能。（并非所有函数都命名得如此清晰。）但 lambda 更强大，可以做一些普通函数做不到的事情。看看清单 23-2，你就明白我的意思了。

**清单 23-2. 使用 Lambda 访问局部变量**

`#include <algorithm>`

`#include <iostream>`

`#include <iterator>`

`#include <vector>`

`int main()`

`{`

   `std::vector<int> data{};`

   `std::cout << "Multiplier: ";`

   `int multiplier{};`

   `std::cin >> multiplier;`

   `std::cout << "Data:\n";`

   `std::copy(std::istream_iterator<int>(std::cin),`

      `std::istream_iterator<int>(),`

      `std::back_inserter(data));`

   `std::transform(data.begin(), data.end(), data.begin(),`

      `multiplier{ return i * multiplier; });`

   `std::copy(data.begin(), data.end(),`

      `std::ostream_iterator<int>(std::cout, "\n"));`

`}`

如果程序的输入如下，预测输出结果：

`4 1 2 3 4 5`

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

第一个数字是乘数，其余数字与之相乘，得到：

`4`

`8`

`12`

`16`

`20`

看出诀窍了吗？lambda 能够读取局部变量 `multiplier`。而像清单 22-1 中 `times_two()` 这样的独立函数则无法做到这一点。当然，你可以向 `times_two()` 传递两个参数，但 `transform` 算法的这种用法只用一个参数调用该函数。有一些方法可以绕过这个限制，但我不打算向你展示它们，因为 lambda 简单而优雅地解决了这个问题。

## 为未命名函数命名

尽管 lambda 是一个未命名的函数，但你可以通过将 lambda 赋值给一个变量来为其命名。在这种情况下，你可能希望使用 `auto` 关键字声明该变量，这样你就不必考虑作为变量初始值的 lambda 的类型。只需记住 `auto` 与通用初始化配合不佳，因此请使用等号或圆括号，如下例所示：

`auto times_three = [](int i) { return i * 3; };`

一旦你将 lambda 赋值给一个变量，你就可以像调用普通函数一样调用该变量：

`int forty_two{ times_three(14) };`

命名 lambda 的好处是，你可以在同一个函数中多次调用它。这样，你既能通过精心选择的名称获得自文档化代码的好处，又能享受局部定义的优势。

如果你不想使用 `auto`，标准库可以帮忙。在 `<functional>` 头文件中，有类型 `std::function`，你可以通过将函数的返回类型和参数类型放在尖括号中来使用它，例如 `std::function<int(int)>`。例如，下面定义了一个变量 `times_two`，并用一个接受一个 `int` 类型参数并返回 `int` 的 lambda 对其进行初始化：

`std::function<int(int)> times_two{ [](int i) { return i * 2; } };`

lambda 的实际类型更复杂，但编译器知道如何将该类型转换为匹配的 `std::function<>` 类型。



## 捕获局部变量

在 lambda 表达式的方括号中命名一个局部变量称为捕获该变量。如果不捕获变量，就无法在 lambda 中使用它，因此 lambda 只能使用其函数参数。

阅读清单 23-3 中的程序。思考它如何捕获局部变量 `multiplier`。

**清单 23-3. 使用 Lambda 访问局部变量**

`#include <algorithm>`

`#include <iostream>`

`#include <iterator>`

`#include <vector>`

`int main()`

`{`

   `std::vector<int> data{ 1, 2, 3 };`

   `int multiplier{3};`

   `auto times = multiplier { return i * multiplier; };`

   `std::transform(data.begin(), data.end(), data.begin(), times);`

   `multiplier = 20;`

   `std::transform(data.begin(), data.end(), data.begin(), times);`

   `std::copy(data.begin(), data.end(),`

             `std::ostream_iterator<int>(std::cout, "\n"));`

`}`

预测清单 23-3 的输出。

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

现在运行程序。你的预测正确吗？________________ 为什么正确或为什么不正确？

*   _____________________________________________________________
*   _____________________________________________________________

`multiplier` 的值在 lambda 定义时是按值捕获的。因此，之后更改 `multiplier` 的值并不会改变 lambda，它仍然乘以 3。`transform()` 算法被调用了两次，所以效果是乘以 9，而不是 60。

如果你需要 lambda 跟踪局部变量并始终使用其最新值，可以通过在变量名前加上 & 符号（类似于引用函数参数）来按引用捕获变量，如下例所示：

`&multiplier { return i * multiplier; };`

修改清单 23-3，使其按引用捕获 `multiplier`。运行程序以观察其新行为。

你可以选择省略捕获名称来捕获所有局部变量。使用等号按值捕获所有内容，或仅使用 & 符号按引用捕获所有内容。

`int x{0}, y{1}, z{2};`

`auto capture_all_by_value = [=]() { return x + y + z; };`

`auto capture_all_by_reference = [&]() { x = y = z = 0; };`

我建议不要默认捕获所有内容，因为这会导致代码草率。要明确 lambda 捕获的变量。捕获列表应该简短，否则你可能做错了什么。尽管如此，你可能会看到其他程序员捕获所有内容，哪怕只是出于懒惰，所以我不得不向你展示这种语法。

如果你遵循最佳实践并列出单个捕获名称，默认是按值捕获，因此你必须为每个想要按引用捕获的名称提供 & 符号。可以自由混合按值捕获和按引用捕获。

`auto lambda =`

   `[by_value, &by_reference, another_by_value, &another_by_reference]() {`

      `by_reference = by_value;`

      `another_by_reference = another_by_value;`

   `};`

## const 捕获

按值捕获有一个可能让你措手不及的技巧。考虑清单 23-4 中的简单程序。

**清单 23-4. 使用 Lambda 访问局部变量**

`#include <iostream>`

`int main()`

`{`

   `int x{0};`

   `auto lambda = x {`

      `x = 1;`

      `y = 2;`

      `return x + y;`

   `};`

   `int local{0};`

   `std::cout << lambda(local) << ", " << x << ", " << local << '\n';`

`}`

你期望运行这个程序时会发生什么？

_____________________________________________________________ 令人惊讶的是什么？

*   _____________________________________________________________

你已经知道函数参数是按值传递的，因此 `y = 1` 的赋值在 lambda 外部没有影响，`local` 保持为 0。按值捕获类似，你不能更改被捕获的局部变量（清单 23-4 中的 `x`）。但编译器甚至更挑剔。它不允许你编写赋值语句 `x = 1`。就好像每个按值捕获都被声明为 `const` 一样。

Lambda 与普通函数的不同之处在于，按值捕获的默认行为是 `const`，要获得非 `const` 的捕获，你必须明确告诉编译器。要使用的关键字是 `mutable`，将其放在函数参数之后，如清单 23-5 所示。

**清单 23-5. 在 Lambda 中使用 mutable 关键字**

`#include <iostream>`

`int main()`

`{`

   `int x{0};`

   `auto lambda = x` `mutable` `{`

      `x = 1;`

      `y = 2;`

      `return x + y;`

   `};`

   `int local{0};`

   `std::cout << lambda(local) << ", " << x << ", " << local << '\n';`

`}`

现在编译器允许你对捕获的 `x` 进行赋值。捕获仍然是按值的，因此 `main()` 中的 `x` 不会改变。程序的输出是

`3, 0, 0`

到目前为止，我从未遇到过需要使用 `mutable` 的情况。如果你需要它，它就在那里，但你很可能永远不需要它。



## 返回类型

如果 lambda 体仅包含一条 return 语句，那么 lambda 的返回类型就是该返回表达式的类型。但如果 lambda 更复杂呢？尽管有人认为编译器应该能够从更复杂的 lambda（限制条件是每条 return 语句的类型相同）中推导出类型，但标准并非如此规定。标准的未来更新将放宽这一限制，但在我撰写本文时，该限制仍然有效。

然而，lambda 的语法并不适合以通常的方式声明函数返回类型。相反，返回类型位于函数参数列表之后，在右括号和返回类型之间有一个箭头（->）：

`[](int i) -> int { return i * 2; }`

通常，不显式指定返回类型的 lambda 更易读。返回类型通常显而易见，但如果不是，请显式指定。清晰性胜过简洁性。

重写清单 22-5 以利用 lambda。在你认为适合使用函数的地方编写函数，在你认为适合使用 lambda 的地方编写 lambda。将你的解决方案与清单 23-6 中的我的解决方案进行比较。

**清单 23-6. 测试回文**

`#include <algorithm>`

`#include <iostream>`

`#include <iterator>`

`#include <locale>`

`#include <string>`

`/** 判断 @p str 是否为回文。`

 `* 仅测试字母字符。空格和标点符号不计入。`

 `* 空字符串不是回文，因为那太简单了。`

 `* @param str 要测试的字符串`

 `* @return 如果 @p str 正向和反向相同则返回 true`

 `*/`

`bool is_palindrome(std::string str)`

`{`

  `// 过滤字符串，只保留字母`

  `std::string::iterator end{std::remove_if(str.begin(), str.end(),`

    `[](char ch)`

    `{`

      `return not std::isalpha(ch, std::locale());`

    `})`

  `};`

  `// 反转过滤后的字符串。`

  `std::string rev{str.begin(), end};`

  `std::reverse(rev.begin(), rev.end());`

  `// 比较过滤后的字符串与其反转结果，忽略大小写。`

  `return not rev.empty() and std::equal(str.begin(), end, rev.begin(),`

    `[](char a, char b)`

    `{`

        `auto lowercase = [](char ch)`

        `{`

           `return std::tolower(ch, std::locale());`

        `};`

        `return lowercase(a) == lowercase(b);`

    `}`

  `);`

`}`

`int main()`

`{`

  `std::locale::global(std::locale{""});`

  `std::cin.imbue(std::locale{});`

  `std::cout.imbue(std::locale{});`

  `std::string line{};`

  `while (std::getline(std::cin, line))`

    `if (is_palindrome(line))`

      `std::cout << line << '\n';`

`}`

你可能已经注意到，有些算法有不止一种形式。例如，`sort` 函数可以接受两个迭代器作为参数，也可以接受两个迭代器和一个谓词。对多个函数使用同一个名称称为重载。这是下一个探索的主题。

