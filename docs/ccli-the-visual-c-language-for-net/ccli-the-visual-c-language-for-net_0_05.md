# 第 5 章 基础类型：字符串、

数组和枚举

**本**章中，你将学习 C++/CLI 类型系统中的一些特殊类型。我之前一直使用*基元*类型来指代内置的整型和浮点型。其他类型，例如本章讨论的类型，都建立在这些基元类型之上，并且是任何程序的基础。这些类型中的每一个都是经典 C++概念的.NET 版本，除了作为真正的.NET Framework 对象类型之外，每个类型都有特殊的语言支持。本章将详细介绍这些类型本身的语法和机制，以及一些与这些类型相关的常用.NET Framework 库功能。

本书的主要目标是聚焦于 C++/CLI 语言本身，而非.NET Framework。然而，输入和输出对任何语言都至关重要，值得单独讨论，而讨论它的最佳语境莫过于字符串？文本的输入和输出对于几乎所有应用程序都是必需的，不仅仅是老式的控制台应用程序。你可能需要将文本输出到字符串，以便在用户界面中显示或用于格式化文件。输出通常涉及字符串操作，因此本章首先深入探讨 String 类型。String 类型实际上提供了输出所需的大部分格式化功能，无论是输出到控制台、Web 应用程序还是图形用户界面。

**字符串**



String 类型是一种引用类型，由表示文本的 Unicode 字符序列组成。该类包含许多有用的实例方法和静态方法，用于支持字符串的复制和操作。String 类表示一个不可变的字符序列；操作字符串的方法不会就地修改它们，而是创建新的、修改后的字符串版本。即使是那些暗示会修改字符串的方法（例如 Insert、Remove、Replace 等）也会创建新字符串。如果你需要一个可以就地修改的字符串，请使用 StringBuilder 类。

让我们从一些基础知识开始。要创建一个简单的字符串，可以编写如下代码：`String^ str = gcnew String("Text");`

`String^ str1 = "Text";`

**75**

**76**



在第一个语句中，我们显式地调用了 String 构造函数，并传入一个字符串字面量作为参数。在第二个语句中，右侧是一个字符串字面量。在 Visual C++ 的历史中，如果你在字符串前使用前缀 `L`，则该字符串字面量会被解释为 Unicode。C++/CLI 会根据上下文将字符串字面量解释为窄的单字节字符或宽的双字节 Unicode 字符。如果一个字符串字面量被直接赋值给一个 String 对象，即使没有 `L` 前缀，它也会被解释为宽字符串字面量。无论如何，String 类始终引用一个 Unicode 字符串，并且在 C++/CLI 中定义了从字符串字面量到 String 的自动转换，因此当字符串字面量被赋值给一个字符串句柄时，结果是一个指向 Unicode 字符串的句柄。

由于字符串字面量的上下文相关特性，有时人们会说字符串字面量的类型在语言中是无法表达的。实际上，这仅仅意味着你可以使用字符串字面量，而无需过多纠结于所涉及的类型。

要连接两个字符串，请使用静态方法 `String::Concat`，如下所示：`String^ str = String::Concat(str1, str2);`

这样做会创建一个新的 String 对象 `str`，它是 `str1` 和 `str2` 连接的结果。`str1` 和 `str2` 对象本身保持不变。

要获取字符串中的单个字符，请使用 `Chars` 索引属性，如下所示：`char c = str1->Chars[5];`

你将在第 7 章中了解更多关于索引属性的内容；`Chars` 索引属性允许在该属性上使用类似数组索引的语法。

要复制一个字符串，你可以创建对同一字符串的另一个引用，或者复制该字符串本身。根据你的应用程序，其中一种方式可能更有意义。赋值运算符会创建对同一字符串的另一个引用。这就是所谓的*浅拷贝*。`Copy` 成员函数会创建一个新字符串，这被称为*深拷贝*。

由于 String 对象不能被修改，对字符串的多个引用将保留正确的值；因此通常不需要复制字符串。

然而，在比较字符串时，你必须注意是比较引用（测试引用相等性）还是比较字符串本身的字符。相等运算符 (`==`) 等同于 `Equals` 方法，两者都测试字符串值的相等性。

清单 5-1 中的示例演示了这一点。

**清单 5-1.** *比较字符串*

// string_equality.cpp

using namespace System;

int main()

{

String^ str1 = "1";

String^ str2 = "1";

String^ str3 = str1;



**77**

// 以下所有测试结果都为 True，因为
// == 运算符等同于 Equals 方法。

if (str1 == str2)

{

Console::WriteLine(" str1 == str2" );

}

if (str1 == str3)

{

Console::WriteLine(" str1 == str3" );

}

if (str1->Equals(str2))

{

Console::WriteLine(" str1 Equals str2" );

}

if (str1->Equals(str3))

{

Console::WriteLine(" str1 Equals str3");

}

// ReferenceEquals 比较的是句柄，而不是实际的
// 字符串。结果取决于实现，
// 因为如果编译器为两个字符串字面量创建了单个字符串表示，
// 就像这里的情况一样，那么结果将为 true。

if (String::ReferenceEquals(str1, str2))

{

Console::WriteLine(" str1 ReferenceEquals str2");

}

if (String::ReferenceEquals(str1, str3))

{

Console::WriteLine(" str1 ReferenceEquals str3");

}

}

清单 5-1 的输出如下：

str1 == str2

str1 == str3

str1 Equals str2

str1 Equals str3

str1 ReferenceEquals str2

str1 ReferenceEquals str3

要将字符串作为字符数组获取，你可以使用 `ToCharArray` 方法将其转换为字符数组，如清单 5-2 所示。与 `Chars` 属性不同，这会创建一个新的 `System::Char` 数组，其中包含字符串中每个字符的副本。`System::Char` 也称为 `wchar_t`，即 Unicode 字符类型。

**78**



**清单 5-2.** *将字符串转换为字符数组*

// string_tochararray.cpp

using namespace System;

int main()

{

String^ str = "A quick sly fox jumped over the lazy brown dog."; array<Char>^ character_array = str->ToCharArray();

// 打印原始字符串。
Console::WriteLine( str);

// 修改字符数组中的字符。
for (int i = 0; i < character_array->Length; i++)

{

if ( character_array[i] >= L'a' && character_array[i] <= 'z')

{

character_array[i] -= (L'a' - L'A');

}

}

// 使用接受 Unicode 字符数组的 String 构造函数
// 转换回 String。
str = gcnew String(character_array);

// 打印修改后的字符串：
// A QUICK SLY FOX JUMPED OVER THE LAZY BROWN DOG.
Console::WriteLine( str);

}

清单 5-2 的输出如下所示：

A quick sly fox jumped over the lazy brown dog.

A QUICK SLY FOX JUMPED OVER THE LAZY BROWN DOG.

或者，如果你需要遍历字符串中的字符，可以使用 `for each` 语句，如清单 5-3 所示。

**清单 5-3.** *循环遍历字符串*

// string_foreach.cpp

using namespace System;



**79**

int main()

{

String^ str1 = "Ode on a Grecian Urn";

for each (Char ch in str1)

{

Console::Write(ch);

}

Console::WriteLine();

}

以下是清单 5-3 的输出：

Ode on a Grecian Urn

这段代码之所以有效，首先是因为 String 类实现了 `IEnumerable` 接口，其次是因为 `GetEnumerator` 函数返回一个 `CharEnumerator`，这是一个实现了 `IEnumerator` 的类。`IEnumerator` 包含一个属性 `Current`，在 `CharEnumerator` 的情况下，它返回一个 `Char`（如前所述，等同于 `wchar_t`）。

**字符串运算符**

为了方便起见，C++/CLI 支持在字符串、字符串字面量以及其他可以转换为字符串的实体（包括任何托管类型，因为 Object 定义了其他对象继承的 `ToString` 方法）上使用 `+` 运算符。结果是字符串的连接。通过这种方式，你可以使用连接来构建输出字符串，而不是使用格式字符串。对于必须本地化为其他语言的应用程序来说，这通常不是一个好主意，因为不同语言的词序不同可能意味着连接的顺序是依赖于语言的。

清单 5-4 展示了字符串连接运算符的使用。

**清单 5-4.** *连接字符串*

// string_operator_plus.cpp

using namespace System;

int main()

{

String ^hrs = "Hours", ^mins = "Minutes"; wchar_t separator = ':';

int minutes = 56, hours = 1;

Console::WriteLine( hrs + separator + " " + hours + "\n" + mins +

separator + " " + minutes);

}

**80**



清单 5-4 的输出如下：

Hours: 1

Minutes: 56


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


加法运算符从左到右工作，因此只要第一个操作数是字符串，序列中的每个操作数都会被转换为字符串，即使表达式的某些部分也可以被解释为另一种类型的加法（例如整数相加）。`ToString` 函数用于将类型转换为字符串。字符串连接运算符适用于所有托管类型，因为所有托管类型都继承自 `System::Object` 的 `ToString` 运算符。

可编辑的字符串（也称为*可变*字符串）应该是 `StringBuilder` 的实例，而不是 `String`。本章稍后将详细介绍 `StringBuilder` 字符串。

**比较字符串**

字符串实现了 `IComparable` 接口，因此它们支持使用 `CompareTo` 方法来比较另一个字符串。您也可以使用静态方法 `Compare` 来比较两个字符串。仅接受两个字符串作为参数的 `Compare` 静态方法版本和 `CompareTo` 方法使用相同的比较算法，但 `Compare` 静态方法被重载，并提供了多种变体，允许自定义比较。对于任何实现了 `IComparable` 接口的对象，`CompareTo` 方法返回一个代表三种可能情况之一的值。负返回值表示第一个对象小于第二个对象。零返回值表示两个对象相等。正返回值表示第一个对象大于第二个对象。对于 `CompareTo` 方法，第一个对象是调用其实例方法的对象；对于静态方法，第一个对象是第一个参数。清单 5-5 展示了字符串比较的基本用法。

**清单 5-5.** *使用 CompareTo 比较字符串*

// string_compare.cpp

using namespace System;

int main()

{

String^ str1 = "cat";

String^ str2 = "cab";

if (str1->CompareTo( str2 ) < 0)

{

Console::WriteLine(str1 + " is less than " + str2);

}

// 为了多样化，使用静态方法。

else if ( String::Compare(str1, str2) > 0 )

{

Console::WriteLine("{0} is less than {1}", str2, str1);

}

C H A P T E R 5 ■ F U N D A M E N T A L T Y P E S : S T R I N G S , A R R A Y S , A N D E N U M S

**81**

else if ( str1->CompareTo( str2 ) == 0)

{

Console::WriteLine("The strings are both equal, with value {0}.", str1);

}

}

以下是清单 5-5 的输出：

cab is less than cat

实现 `IComparable` 接口允许字符串用于所有需要比较的容器类中。例如，在第 11 章中，您将看到如何定义一个泛型集合类，该类有一个约束，指示泛型集合中使用的任何类都必须实现 `IComparable`。这允许泛型类的作者假定某些功能，例如 `CompareTo` 方法的存在。

仅靠 `CompareTo` 方法不足以支持在实际代码中比较字符串时可能相关的所有因素。有时比较必须区分大小写，其他时候比较必须不区分大小写。此外，某些应用程序中的比较必须考虑区域性，因为字母表和字母顺序取决于区域设置。`CompareTo` 方法还包含支持子字符串比较的重载。

还有一个 `CompareOrdinal` 方法，如果字符串表示数字并且您想要比较数字，该方法会很有用。

**格式化字符串**

`Format` 方法格式化字符串以进行输出。.NET Framework 的格式化支持非常丰富，支持高度可定制的输出格式，并提供了一个可扩展的框架来定义您自己的自定义格式。`Console` 类的 `WriteLine` 方法也使用相同的格式化规则来输出到控制台。

用于指定所需格式并充当输出模板的字符串称为*格式字符串*。格式字符串包含占位符，这些占位符从零开始编号并用花括号括起来，如下面的字符串所示：`Console::WriteLine("The population of {0} is {1}.", "Pleasantville", 500);` 此代码将 `Pleasantville` 替换 `{0}`，将 `500` 替换 `{1}`。无需提供参数的类型，因为语言本身包含足够的类型信息，无需进一步指定。

花括号中的数字称为*索引*。它后面可以选择跟一个逗号和一个指定字段最小宽度的数字。数字的符号指定对齐方式（正数表示右对齐，负数表示左对齐）。还可以附加一个冒号和用于自定义输出格式的格式字符串。可用的格式字符串取决于类型。存在多种用于格式化数字输出的格式代码，以及用于日期、时间和货币输出的格式代码，这些代码取决于区域设置。以下各节提供了详细的示例。

**82**

C H A P T E R 5 ■ F U N D A M E N T A L T Y P E S : S T R I N G S , A R R A Y S , A N D E N U M S

宽度字段（或对齐说明符）

清单 5-6 提供了一些使用宽度字段进行格式化的示例，包括表示左对齐的负宽度，以及一个货币格式字符串——Price 列中冒号后面的 `c2`，当与字符串一起使用时会被忽略。

**清单 5-6.** *使用宽度字段格式化字符串*

// string_alignment_specifier.cpp

using namespace System;

int main()

{

// 格式字符串解释如下：

// { 0, -30 } 宽度为 30 个字符，左对齐。

// { 1, 10 } 宽度为 10 个字符，右对齐。

// { 2, 10:c2 } 宽度为 10 个字符，货币格式，保留 2 位小数。

String^ format = "{0,-30}{1,10}{2,10:c2}";

String^ header = String::Format(format, "Item", "Quantity", "Price"); String^ str1 = str1->Format(format, "Matches, Strike Anywhere", 10, 0.99); String^ str2 = str2->Format(format, "Gloves", 1, 12.50); String^ str3 = str3->Format(format, "Iodine", 1, 4.99); Console::WriteLine(header);

Console::WriteLine(str1 + "\n" + str2 + "\n" + str3);

}

在美国英语系统上，清单 5-6 的输出如下：

Item Quantity Price

Matches, Strike Anywhere 10 $0.99

Gloves 1 $12.50

Iodine 1 $4.99

**数字字符串格式化**

在 C 运行时函数（如 `printf`）中，格式化涉及对各种数据类型使用格式化字符，特别是某些用于十进制或十六进制输出、指数格式等的格式化字符。支持 C 中常用的数字格式化字符，以及用于货币的附加格式，还有一种特殊的往返格式，专门用于在使用 `Read` 或 `ReadLine` 方法读回数据时确保结果的准确性。

清单 5-7 中的代码展示了这些格式的典型用法。格式化说明符跟在格式字符串中索引（以及可选的指定字段宽度的对齐说明符）后面的冒号之后。在以下示例中，未使用对齐说明符，并且索引始终为零，因为我们只有一个变量需要格式化。

C H A P T E R 5 ■ F U N D A M E N T A L T Y P E S : S T R I N G S , A R R A Y S , A N D E N U M S

**83**

**清单 5-7.** *格式化数字字符串*

// string_numerical_formatting.cpp

using namespace System;

int main()

{

String^ str;

int i = -73000;

double dbl = 1005.01;

// 浮点类型的格式：

str = String::Format("Currency format: {0:c2}", dbl); Console::WriteLine(str);

str = String::Format("Scientific format: {0:e6}", dbl); Console::WriteLine(str);

str = String::Format("Fixed-point format: {0:f6}", dbl); Console::WriteLine(str);

str = String::Format("General format: {0:g6}", dbl); Console::WriteLine(str);

str = String::Format("Number format: {0:n6}", dbl); Console::WriteLine(str);



str = String::Format("百分比格式: {0:p6}", dbl); Console::WriteLine(str);

str = String::Format("往返格式: {0:r6}", dbl); Console::WriteLine(str);

// 整数类型的格式：

str = String::Format("十进制格式: {0:d6}", i); Console::WriteLine(str);

str = String::Format("常规格式: {0:g6}", i); Console::WriteLine(str);

str = String::Format("数字格式: {0:n0}", i); Console::WriteLine(str);

str = String::Format("十六进制格式: {0:x8}", i); Console::WriteLine(str);

}

**84**



以下是清单 5-7 的输出：

货币格式：$1,005.01

科学计数法格式：1.005010e+003

定点格式：1005.010000

常规格式：1005.01

数字格式：1,005.010000

百分比格式：100,501.000000 %

往返格式：1005.01

十进制格式：-073000

常规格式：-73000

数字格式：-73,000

十六进制格式：ffffee2d8

**StringBuilder**

要就地操作和编辑字符串，需要使用 StringBuilder 而非 String。StringBuilder 包含用于追加、插入、移除和替换字符串元素的方法（参见清单 5-8）。StringBuilder 维护一个具有给定容量的内部缓冲区，并随着字符串大小的增加而扩展该容量。

**清单 5-8.** *使用 StringBuilder*

// stringbuilder.cpp

using namespace System;

using namespace System::Text;

int main()

{

// 构造一个初始内容为 "C"、初始容量为 30 的 StringBuilder 字符串。

StringBuilder^ sb = gcnew StringBuilder("C", 30); sb->Append(gcnew array<Char>{'+','+'});

sb->Append("/CLI.");

sb->Insert(0, "I love ");

sb->Replace(".","!");

Console::WriteLine( sb->ToString() );

}

清单 5-8 的输出如下：



**85**

I love C++/CLI!

更多信息请参考 .NET Framework 或 CLI 基类库的文档。

**字符串与其他数据类型之间的转换**

你已经看到了许多将基本类型渲染为字符串的示例。那么如何从字符串转换为基本类型呢？System::String 实现了 IConvertible 接口，这意味着它支持使用 ToBoolean、ToInt32 等函数转换为多种类型。此外，基本类型的对象包装器也支持解析字符串。基本类型的类上存在名为 Parse 的静态方法，这些方法接受一个待解析的字符串作为参数，并返回一个数值类型的对象。清单 5-9 提供了一些示例。

**清单 5-9.** *将字符串转换为基本类型*

// convert_and_parse.cpp

using namespace System;

int main()

{

String^ str1 = "115";

String^ str2 = "1.4e-12";

// 解析字符串以获取整数值。

int i = Int32::Parse( str1 );

// 获取双精度浮点数值。

double x = Double::Parse( str2 );

// 使用 Convert 类转换值。

int j = Convert::ToInt32( str1 );

double y = Convert::ToDouble( str2 );

// 可以使用异常处理程序来捕获解析失败和溢出。

try

{

int k = Int32::Parse("bad format");

}

catch(FormatException^ e)

{

Console::WriteLine("发生异常！{0}", e->Message );

}

}

**86**



清单 5-9 的输出如下：

发生异常！输入字符串的格式不正确。

**输入/输出**

System::Console 类支持基本的控制台输入和输出。

**基本输出**

CLI 库（或 .NET Framework）提供了 System::Console 类来执行大多数简单的 I/O 功能。你已经使用 WriteLine 方法有一段时间了。WriteLine 有一个重载，它使用与 String::Format 相同的格式字符串和可变参数列表。

之前为 String::Format 描述的所有格式化规则同样适用于 Console::WriteLine，并且也适用于 Console::Write，后者与 WriteLine 类似，只是它不会自动在输出后追加换行符。

WriteLine 和 Write 的其他重载省略了格式参数，仅以默认格式输出对象的文本表示形式。Write 和 WriteLine 包含接受所有基本类型以及 Char (wchar_t) 数组的重载。

清单 5-10 使用了 Write 和 WriteLine 的各种重载。

**清单 5-10.** *使用 Write 和 WriteLine*

// writeline.cpp

using namespace System;

int main()

{

// 输出时不换行

Console::Write("a");

Console::Write("b");

Console::Write("c");

// 单独换行

Console::WriteLine();

// 使用格式字符串输出

Console::WriteLine("四十七年前，{0}。", 7);

// 直接输出类型

Console::WriteLine(7);

Console::WriteLine( 1.05);

Console::WriteLine('A');

}



**87**

清单 5-10 的输出如下：

abc

四十七年前，7。

## 1.05



### 65

**Out、Error 和 In**

Console 类将 Out、Error 和 In 属性作为标准文件流 stdout、stderr 和 stdin 的抽象公开。Out、Error 和 In 表示为 `System::IO::TextWriter` 和 `TextReader` 类的对象。

**使用 Console::ReadLine 进行基本输入**

使用 `Console::ReadLine` 从标准输入 (stdin) 读取。当到达输入末尾时，`ReadLine` 返回 `nullptr`，如清单 5-11 所示。

**清单 5-11.** *从标准输入读取*

// to_upper.cpp

// 将从 stdin 读取的文本转换为大写并写入 stdout。

using namespace System;

int main()

{

String^ str;

while ((str = Console::ReadLine()) != nullptr)

{

Console::WriteLine( str->ToUpper() );

}

}

**读写文件**

`StreamWriter` 是用于输出到文件的类。`StreamWriter` 支持 `Write` 和 `WriteLine` 方法，而 `StreamReader` 支持 `Read` 和 `ReadLine` 方法，用于以多种格式对文件进行输入和输出。这些类允许您指定输出文件的编码，因此您可以轻松地写入 ASCII 或 Unicode UTF-8、UTF-16 以及其他编码。

`StreamWriter` 可以通过文件名或 `File` 类打开，`File` 类具有用于创建或打开文件的静态方法（参见清单 5-12）。

**88**



**清单 5-12.** *使用 StreamWriter*

StreamWriter^ sw = gcnew StreamWriter("textfile.txt"); sw->WriteLine("代码可以是诗吗？");

sw->Flush();

sw->Close();

// File 类的 CreateText 静态方法用于

// 创建一个文本文件。

StreamWriter^ sw2 = File::CreateText("newtextfile.txt"); 要读取文本，请使用 `StreamReader` 类（参见清单 5-13）。

**清单 5-13.** *使用 StreamReader*

StreamReader^ sr = gcnew StreamReader("textfile.txt"); String^ line;

// 读取每一行并将其输出到控制台。

while ((line = sr->ReadLine()) != nullptr)

{

Console::WriteLine(line);

}

当然，每当处理文件时，都不能忽视适当的错误处理。.NET Framework 类会抛出类型为 `System::IO::IOException` 的异常来指示错误情况，因此您通常会在任何尝试处理文件的代码周围使用 `try/catch` 块。以下代码是一个典型示例：异常具有一个 `Message` 属性，其中包含信息性错误消息，如清单 5-14 所示。

**清单 5-14.** *使用异常的 Message 属性* String^ filename = "textfile.txt";

try

{

// 创建 StreamReader 类的另一种方法是使用

// File 类的静态方法。

StreamReader^ sr2 = File::OpenText(filename);

String^ line;

// 读取每一行并将其输出到控制台。

while ((line = sr2->ReadLine()) != nullptr)

{

Console::WriteLine(line);

}

}

catch(IOException^ e)

{

Console::WriteLine("异常！{0}", e->Message );

}



**89**

这里我只是浅尝辄止，为您提供了一些最简单的示例。请参阅 .NET Framework 文档，了解 `File`、`StreamWriter`、`StreamReader` 及相关类的所有方法，以了解更多信息。

**读写字符串**

`StringWriter` 和 `StringReader` 提供对读写字符串的支持，使用与写入流和文件相同的接口。这个类的使用很简单，如清单 5-15 所示，其中使用了我妻子的一些诗歌，这首诗的灵感来自西雅图的派克市场。

**清单 5-15.** *使用 StringWriter 写诗*

// stringwriter.cpp

// Windows Forms 命名空间位于一个不同的

// 程序集中，默认情况下不像 mscorlib.dll 那样被引用，因此我们必须在此处使用 #using。

#using "System.Windows.Forms.dll"

using namespace System;

using namespace System::IO;

using namespace System::Text;

using namespace System::Windows::Forms;

int main()

{

StringWriter^ sw = gcnew StringWriter();

sw->WriteLine("派克市场");

sw->WriteLine("梦想之街");

sw->WriteLine("(C) 2006 珍妮·霍根森");

sw->WriteLine();

sw->Write("赤脚行走\n");

sw->Write("西雅图街道，福音节拍，\n"); sw->Write("她拥有魔力\n");

sw->WriteLine();

sw->WriteLine("背上背着黑色袋子\n" +

"感官的融合，那是灵魂食物；\n" +

"地方色彩。");

sw->WriteLine();

String^ jambo = "jambo";

String^ s = String::Format("打开袋子，{0}，{1}。", jambo, jambo); sw->WriteLine(s);

sw->Write("许个愿，{0}，{0}。", jambo); sw->WriteLine();

**90**



s = "感受它，抓住它，摸索它。\n";

String::Concat(s, "跟随每一条曲线。\n");

String::Concat(s, "你能等不及找到它吗？\n"); String::Concat(s, "你有勇气吗？");

sw->WriteLine(s);

sw->WriteLine("一滴油，jambo，jambo。"); sw->WriteLine("在她耳边低语，");

sw->WriteLine("问你心中那个问题"); sw->WriteLine("只有你能听到");

sw->WriteLine();

StringBuilder^ sb = gcnew StringBuilder();

sb->Append("手指现在放在你的耳朵上，\n"); sb->Append("等待空间\n");

sb->Append("如果你准备好了，现在就回答\n"); sb->Append("来自市场\n");

sw->WriteLine(sb);

sw->WriteLine("鸟儿的叫声，jambo，jambo。"); sw->WriteLine("市场花朵的芬芳，"); sw->WriteLine("向这一切敞开怀抱，"); sw->WriteLine("欢迎你的力量回归");

sw->WriteLine();

sw->WriteLine("Jambo 这个，jambo 那个，"); sw->WriteLine("赤脚行走。");

sw->WriteLine("地下禁止停车，"); sw->WriteLine("请靠街道行驶。");

sw->WriteLine();

sw->WriteLine("逝者复苏，");

sw->WriteLine("赤脚行走，");

sw->WriteLine("地下禁止停车，"); sw->WriteLine("请靠街道行驶。");

// 生成的字符串可以在 GUI 中显示给用户。

MessageBox::Show(sw->ToString(), "诗歌", MessageBoxButtons::OK);

}

**System::String 和其他 I/O 系统**

仍然更喜欢可靠的 C 运行时函数 `printf`？除非您使用安全模式（`/clr:safe` 编译器选项）进行编译，否则您仍然可以使用 C 运行时 (CRT) 库或 iostream 库（如果您更喜欢的话），尽管生成的代码在内存损坏问题上无法被验证为安全。大多数接受可变参数列表的 CRT 函数都可以与 `System::String` 一起使用，如清单 5-16 所示。请注意，从 Visual C++ 2005 开始，建议您使用标准 CRT 函数的更安全变体。虽然这些变体尚未成为 ANSI 标准的一部分，但它们已被提议作为标准的扩展。

**清单 5-16.** *使用 printf*

// cli_printf.cpp

using namespace System;

#include <stdio.h>

int main()

{

String^ str = "托管字符串";

// 字符串会自动转换为

// printf_s 的字符数组。

printf_s("%s", str );

}

清单 5-16 的输出如下所示：

managed string

`printf_s`（和 `printf`）的转换是由于 String 类能够通过可变参数列表进行转换，而不是一般地转换为 `const char *`。例如，下面这行代码：

printf_s(str);

会产生一个错误：



cli_printf.cpp(12) : error C2664: 'printf_s' : 无法将参数 1 从 'System::String ^' 转换为 'const char *'

没有可用的用户定义转换运算符，或者
无法将托管类型转换为非托管类型

使用 cout 处理 System::String 会稍微复杂一些。该字符串必须被封送为重载移位运算符 (<<) 支持的本机数据类型，并且由于我们获取的是指向托管数据的本机指针（该数据可能被垃圾回收器移动），因此在本机数据类型处于活动状态期间，必须人为地将其固定在内存中。我们通过声明一个钉住指针 (pin_ptr) 来实现这一点，如清单 5-17 所示。第一步是使用 PtrToStringChars（在 vcclr.h 中定义）获取一个指向表示该字符串的底层宽字符数组的指针，并将其赋值给一个钉住指针，只要该钉住指针在作用域内，它就会固定其所指向的数据。这个钉住指针又必须转换为移位运算符支持的类型，因此我们使用 static_cast 将其转换为 const wchar_t*，并将其传递给涉及 wcout（cout 的宽字符版本）的表达式。

**92**



**清单 5-17.** *使用钉住指针*

// string_wcout.cpp

#include <vcclr.h>

#include <iostream>

using namespace std;

using namespace System;

int main()

{

String^ s = "Testing String conversion to iostream."; pin_ptr<const wchar_t> ptr = PtrToStringChars(s);

wcout << static_cast<const wchar_t*>( ptr ) << endl;

}

清单 5-17 的输出如下：

Testing String conversion to iostream.

清单 5-17 只是混合使用本机库和托管库时需要注意的问题的一个示例。在经典 C++ 库中使用 CLR 类型是 C++ 互操作的一个例子，第 12 章将对此进行更详细的讨论。

前面的章节详细介绍了 String 类型，包括其方法、对 + 运算符的支持以及 Format 方法，包括数字输出的特定格式化规则。你还了解了用于就地操作字符串的 StringBuilder 类，以及用于控制台或命令行窗口输入输出的 Console 类，包括对 stdin、stdout 和 stderr 的 In、Out 和 Error 表示的讨论。我介绍了 Write 和 WriteLine 方法、Read 和 Readline 方法、使用 StreamWriter 和 StreamReader 类进行文件 I/O，以及 StringWriter 和 StringReader 类中用于字符串 I/O 的相应功能。现在让我们来看另一种基本类型：数组。

**数组**

C++/CLI 托管数组提供了经典数组的功能，同时也是一个包含方法的对象类型。这些方法简化了常见任务，例如获取数组长度、排序和处理线程同步。

托管数组的声明如下：

array< type, rank >^ array_name;

这可以理解为“array_name 是一个指向某种类型和维度数（秩）的托管数组的句柄”。以下是托管数组声明的一些示例：



**93**

array<int>^ array_of_ints; // 一维 int 数组

array<double, 2>^ array_2D_of_doubles; // 二维 double 数组 array<String^>^ array_of_string_handles; // 一维字符串数组 上述声明产生一个空句柄，即不指向任何内容的句柄。我们使用长格式和短格式创建数组，如下所示： array_name = gcnew array< type >( length );

array_name = gcnew array< type, rank>( length1, length2, ... ); 秩是数组的维度数（不是元素数量）；对于一维数组，它是可选的。

以下是托管数组的一些示例：

array<int>^ array_of_ints; // 一维 int 数组

array<double, 2>^ array_2D_of_doubles; // 二维 double 数组

// 声明并创建一个包含 100 个元素的新一维 int 数组。



`array<int>^ array_of_ints = gcnew array<int>(100);`

// 声明并创建一个包含 4 个元素的、引用字符串的一维数组。

`array<String^>^ array_of_strings = gcnew array<String>(4);` 此外，数组类型总是与句柄符号（`^`）一起使用。这提醒我们，数组引用的是堆上的一个对象。然而，这些句柄不能像指针那样解引用来获取对象。数组的地址就是句柄的地址；它与数组第一个元素的地址不同。

托管数组的元素访问使用方括号，但对于多维数组，则使用逗号，如下所示：

`element2_2 = native_2D_array[2][2];` // 本机二维数组

`element2_2 = managed_2D_array[2, 2];` // 托管二维数组 在本机数组和托管数组中，索引都是从零开始的；也就是说，第一个索引是 0，最后一个索引是 *N – 1*，其中 *N* 是数组的长度。

**初始化**

本机数组和托管数组可以在创建时使用数组初始化语法进行初始化。数组初始化器由逗号分隔的值列表组成。与本机数组的初始化器不同，托管数组初始化器中不使用等号。如果数组是多维的，则使用嵌套的花括号。清单 5-18 展示了各种初始化器，并将本机数组和托管数组的等效形式并列显示。

**94**



**清单 5-18.** *初始化数组*

```cpp
// arrays_initializing.cpp

int main()
{
    // 声明、创建并初始化一个一维本机数组。
    int native_array[2] = { 10, 20 };

    // 声明、创建并初始化一个一维托管数组。
    array<int>^ managed_array = gcnew array<int>(2) { 10, 20 };

    // 声明、创建并初始化一个二维本机数组。
    int native_array_2D[2][2] = { { 1, 0 }, { 0, 1 } };

    // 声明、创建并初始化一个二维托管数组。
    array<int, 2>^ managed_array_2D = gcnew array<int, 2>(2, 2)
    { { 1, 0 }, { 0, 1 } };
}
```

如果提供了初始化器，则可以省略维度的大小。在这种情况下，初始化器中元素的数量决定了数组的大小。你也可以在赋值运算符右侧单独使用初始化器（不带 `gcnew`）来创建一个新数组。你可以在初始化器中使用变量，如清单 5-19 中的 `array_int3` 所示。

**清单 5-19.** *不使用 gcnew 初始化数组*

```cpp
// arrays_initializing2.cpp

int main()
{
    // 不使用 gcnew 进行初始化
    array<int>^ array_int1 = { 0, 1, 2 };

    // 使用 gcnew 进行初始化（不使用等号）。
    // 此处省略了大小，由初始化器列表中的三个元素决定。
    array<int>^ array_int2 = gcnew array<int> { 0, 1, 2 };

    // 可以在初始化器列表中使用变量。
    int i = 1, j = 2, k = 3;
    array<int>^ array_int3 = { i, j, k };
}
```

与 C++ 的 `new` 表达式一样，会调用默认构造函数（无参数构造函数）来初始化数组的元素。你可以在数组初始化器中使用 `gcnew` 来调用特定的构造函数，如清单 5-20 所示。



**95**

**清单 5-20.** *使用构造函数初始化数组元素*

```cpp
// arrays_nondefault_ctor.cpp

using namespace System;

ref class C
{
public:
    C(int i) { Value = i; }
    property int Value;
};

int main()
{
    array<C^>^ array_C = { gcnew C(0), gcnew C(1), gcnew C(2)};
    Console::WriteLine( " {0}, {1}, {2} ", array_C[0]->Value, array_C[1]->Value, array_C[2]->Value);
}
```

清单 5-20 的输出如下：

`0, 1, 2`

**数组长度**

数组是一个 CLI 对象，并且具有一些可通过其属性和方法访问的自身信息。例如，你可以使用 `Length` 属性获取数组的长度，如清单 5-21 所示。

**清单 5-21.** *获取数组长度*

```cpp
// arrays_length.cpp

using namespace System;

int main()
{
    array<String^>^ string_array =
```


gcnew array<String^>(2) { "first", "second" } ; for (int i = 0; i < string_array->Length; i++)

{

Console::WriteLine( string_array[i] );

}

}

**96**



以下是清单 5-21 的输出：

first

second

如果使用的大小大于提供的元素数量，未初始化的元素也会计入长度，如清单 5-22 所示。

**清单 5-22.** *仅初始化数组的一部分*

// arrays_uninitialized_elements.cpp

using namespace System;

int main()

{

array<String^>^ stringArray = gcnew array<String^>(5)

{ "one", "two" };

for (int i = 0; i < stringArray->Length; i++)

{

Console::WriteLine( stringArray[i] );

}

Console::WriteLine("End.");

}

未初始化的元素是空字符串句柄，它们会显示为额外的空行：

one

two

End.

清单 5-23 展示了托管一维数组的创建和元素访问语法，并与经典 C++的等价写法进行了对比。

**清单 5-23.** *创建一维数组*

// arrays_managed_native_comparison.cpp

#include <iostream>

using namespace std;



**97**

int main()

{

// 原生一维数组

int native_array_1D[10];

// 托管一维数组

array<int>^ managed_array_1D = gcnew array<int>(10); for (int i = 0; i < 10; i++)

{

native_array_1D[i] = i*i;

cout << native_array_1D[i] << " "; managed_array_1D[i] = native_array_1D[i];

cout << managed_array_1D[i] << " ";

}

cout << endl;

}

以下是清单 5-23 的输出：

0 0 1 1 4 4 9 9 16 16 25 25 36 36 49 49 64 64 81 81

**遍历数组**

原生数组的另一个特性是，在一定程度上，数组和指针可以互换使用。

原生数组的名称就是数组的起始地址。方括号数组索引语法始终等价于指针偏移语法。也就是说，对于原生数组，以下两种写法是等价的：

native_array[i]

*(native_array + i)

虽然托管数组不支持这种操作，但你可以使用迭代器遍历数组，也可以使用内部指针来遍历数组。迭代器是指向数组或其他集合元素的特殊类，可以通过递增操作来遍历集合。你可以将它们视为智能指针。清单 5-24 展示了如何使用迭代器遍历数组。

**清单 5-24.** *使用迭代器遍历数组*

// arrays_iterators.cpp

using namespace System;

using namespace System::Collections;

**98**



int main()

{

array<DateTime^>^ dateArray = gcnew array<DateTime^>(2); dateArray[0] = gcnew DateTime(1970, 12, 18);

dateArray[1] = gcnew DateTime(1990, 1, 5);

IEnumerator^ enumerator1 = dateArray->GetEnumerator(); while ( enumerator1->MoveNext() )

{

DateTime^ current = (DateTime^) enumerator1->Current; Console::WriteLine( current->ToString("MM/dd/yyyy") );

}

}

清单 5-24 的输出如下所示：

12/18/1970

01/05/1990

可以使用 `for each` 语句来遍历数组，如清单 5-25 所示。

**清单 5-25.** *使用 for each 遍历数组*

// arrays_foreach.cpp

using namespace System;

int main()

{

array<String^>^ stringArray = gcnew array<String^>

{ "one", "two", "three", "four", "five" }; for each (String^ str in stringArray)

{

Console::WriteLine(str);

}

}

清单 5-25 的输出如下：

one

two

three

four

five



**99**

内部指针是另一种遍历数组的方式，它允许你使用指针算术运算。内部指针是指向托管对象（此处为数组）某一部分的指针。当内部指针所指向的对象因垃圾回收过程而移动时，内部指针会像句柄一样得到更新。第 12 章将更详细地讨论它们。

清单 5-26 是一个使用内部指针遍历托管数组的初步示例。



**清单 5-26.** *使用内部指针遍历数组*

// arrays_interior_ptr.cpp

using namespace System;

ref class Buf

{

// ...

};

int main()

{

array<Buf^>^ array_of_buf = gcnew array<Buf^>(10);

// 为数组的每个位置创建一个 Buf 对象。

for each (Buf^ bref in array_of_buf)

{

bref = gcnew Buf();

}

// 创建一个指向数组元素的内部指针。

interior_ptr<Buf^> ptr_buf;

// 使用内部指针遍历数组。

// 在内部指针上使用指针算术运算

for (ptr_buf = &array_of_buf[0]; ptr_buf <= &array_of_buf[9]; ptr_buf++)

{

// 使用 * 解引用内部指针。

Buf^ buf = *ptr_buf;

// 使用 Buf 类

}

}

当你超出数组末尾运行时会发生什么？如果你尝试访问数组中不存在的索引，将会抛出 `IndexOutOfRangeException` 异常，如清单 5-27 所示。

**100**



**清单 5-27.** *超出数组末尾*

// array_exception.cpp

using namespace System;

int main()

{

int i;

array<int>^ array1 = { 0, 1, 2};

try

{

i = array1[3];

}

catch(IndexOutOfRangeException^ e)

{

Console::WriteLine( "{0}, {1}" , e->ToString(), e->Message);

}

}

清单 5-27 的输出如下：

System.IndexOutOfRangeException: Index was outside the bounds of the array.

at main(), Index was outside the bounds of the array.

**原生数组与托管数组之间的差异**

如果你熟悉经典 C++ 中的数组，你会知道原生二维数组是数组的数组。但托管数组并非如此。

托管数组的大小不是其类型的一部分；只有其秩（rank）是。对于经典 C++ 数组，除最后一维外的每一维都是其类型的一部分。这使得定义接受未知大小但已知维数的托管数组的函数稍微容易一些。

原生数组和托管数组在运行时行为上存在一些重要差异。托管数组在托管堆上创建，因此其生命周期与其他对象类似。声明为局部变量的原生数组在栈上创建，因此在代码块结束时被销毁。使用 `new` 创建的原生数组在原生堆上创建。

对于可在托管数组中使用的原生类型存在一些限制。你可以创建托管类型（引用类型或值类型，或任何基本类型）或原生指针的托管数组。你不能创建包含原生聚合类型（如原生数组、类和结构体）的托管数组。表 5-1 概述了原生数组与托管数组之间的差异。



**101**

**表 5-1.** *原生数组与托管数组之间的差异* **差异**

**原生数组**

**托管数组**

底层表示？

原生数组是指向一块内存的指针。

托管数组是一个具有属性和方法的对象。

类型中包含什么？

秩（rank）以及除最后一维外每维的大小。

秩（rank），不包括大小。

栈还是堆？

数组在栈上创建。

数组在托管堆上创建。

允许的元素类型？

原生类型。

托管类型、基本类型或原生指针。

**数组作为参数**

在 C++ 中，将数组用作参数和返回值需要特别小心，因为数组的类型包含最后一维的长度，但不包含其他维的长度，正如你可以从清单 5-28 中的代码在 C++ 中是合法的这一点所看到的。函数 `g` 接受一个维度与函数签名中指定维度不相等的数组，事实上，除最后一维外的其他维度大小甚至不需要在函数签名中指定，如 `f` 的签名所示。

**清单 5-28.** *传递大小不一致的数组*

// array_dimension_type.cpp

void f(int a[][2]) { }

void g(int a[5][2]) { }

int main()

{

int native_2d_array[5][2];

int native_2d_array2[15][2];

f(native_2d_array);

f(native_2d_array2);

g(native_2d_array);

g(native_2d_array2);

}



对于托管数组，秩（维度数量）是类型的一部分，但维度的长度不是。

**102**



数组通过引用传递，而非按值传递。托管数组与任何引用类型一样，通过引用传递，因此行为相同。清单 5-29 展示了如何将托管数组用作函数参数。

**清单 5-29.** *使用数组作为参数*

// arrays_parameter.cpp

using namespace System;

// 将数组用作参数

void set_to_one(int i, array<int>^ array_arg)

{

// 在此函数内部修改数组。

array_arg[i] = 1;

}

int main()

{

array<int>^ array1 = { 0, 1 };

set_to_one(0, array1);

// 此处输出为 " 1 1"，表明对数组的修改

// 作用于同一个数组。

Console::WriteLine(" {0} {1}", array1[0], array1[1]);

}

数组可以像任何引用类型一样用作返回值。

**复制数组**

如果对数组使用赋值运算符，你将创建对同一数组的另一个引用。换句话说，赋值运算符执行的是浅复制，正如你在 String 中看到的那样。如果需要深复制，则必须使用静态的`Array::Copy`方法。清单 5-30 展示了具体做法。

**清单 5-30.** *复制数组*

// arrays_copy.cpp

using namespace System;

int main()

{

array<int>^ array1 = { 0, 1, 2};



**103**

// 浅复制为数组创建了另一个名称。

array<int>^ array2 = array1;

array2[0] = 100;

// 由于 array2 是 array1 的同义词，此处输出 "100"。

Console::WriteLine( "{0}", array1[0] );

array<int>^ array3 = gcnew array<int>(3);

Array::Copy(array1, array3, array1->Length);

// 修改数组新副本中的值。

array3[0] = 200;

// 由于旧数组未受影响，此处输出 "100 1 2"。

Console::WriteLine( "{0} {1} {2}", array1[0], array1[1], array1[2]);

}

以下是清单 5-30 的输出：

100 1 2

**托管数组类成员**

托管数组实际上是`System::Array`类的一个实例。`System::Array`继承自`System::Object`并实现了`IList`。所有托管数组都具有表 5-2 和表 5-3 中所示的成员。

**表 5-2.** *部分公共 System::Array 属性* **属性**

**描述**

Length

返回数组所有维度中的元素总数 LongLength

返回大于最大 32 位整数（2³¹ – 1）的长度

Rank

返回数组的维度数量

SyncRoot

返回一个可用于线程同步的对象

**104**



**表 5-3.** *部分公共 System::Array 方法*

**方法名称**

**方法类型**

**描述**

AsReadOnly

泛型，静态

为数组返回一个只读的`IList`泛型包装类`ReadOnlyCollection<T>`。

BinarySearch

静态

在已排序的一维数组中定位元素。（多种重载）

Clear

静态

将数组的元素设置为 0、NULL 或 false，具体取决于元素类型。

Clone

创建数组的浅复制。

ConstrainedCopy

静态

复制数组中的一系列元素，如果复制失败则撤销更改。

generic ConvertAll

泛型，静态

返回一个新数组，其中每个元素都已转换为新类型。

Copy

静态

创建数组的深复制。

CopyTo

将元素从一个一维数组复制到另一个一维数组或数组中的另一个位置。

CreateInstance

静态

创建具有指定秩和大小的数组。

Equals

测试相等性（继承自 Object）。测试引用相等性，而非元素是否相等。

generic Exists

泛型，静态

如果数组包含满足指定条件的元素，则返回 true。

generic Find

泛型，静态

返回数组中第一个匹配指定条件的元素。

generic FindAll

泛型，静态

返回数组中所有匹配指定条件的元素。

generic FindIndex

泛型，静态

类似于 Find，但返回元素的索引，而非元素本身。

generic FindLast



generic, static

与 Find 类似，但返回最后一个
符合条件的元素。

generic FindLastIndex

generic, static

与 FindLast 类似，但返回索引，而非
元素本身。

generic ForEach

generic, static

对数组中的每个元素执行指定的操作。

GetEnumerator

返回一个枚举器，用于遍历
数组。

GetHashCode

返回哈希码。继承自 Object。

GetLength

返回数组指定维度的
长度。

GetLongLength

与 GetLength 类似，但支持长度最大
为 2⁶³ – 1。



**105**

**表 5-3.** *部分 System::Array 公共方法*

**方法名称**

**方法类型**

**描述**

GetLowerBound

如果数组起始索引不为零，则返回起始索引。

GetType

获取此类型的 Type 对象（继承自 Object）。

GetUpperBound

获取数组的最后一个索引。

GetValue

获取元素的值。

IndexOf

static

获取一维数组中某个元素首次出现的索引，从指定索引开始搜索。

Initialize

对于值类型数组，通过调用该值类型的默认构造函数来初始化数组。

LastIndexOf

static

与 IndexOf 类似，但从数组末尾或指定索引开始搜索。

generic Resize

generic, static

更改数组的大小。

Reverse

static

反转一维数组（或数组的一部分）的顺序。

SetValue

将元素设置为指定值。

Sort

static

对一维数组进行排序。

ToString

返回表示该类型的字符串。继承自 Object。

TrueForAll

generic, static

确定数组中的所有元素是否都满足某个条件。

System::Array 类实现的方法涵盖了最常见的数组操作。例如，你可以通过调用其 Sort 方法对数组进行排序。这对于任何基本类型或任何定义了 IComparable 接口的元素类型都是可行的。数组排序后，你可以使用一些搜索函数，例如 BinarySearch。清单 5-31 演示了如何使用 Array 方法进行排序和搜索。

**清单 5-31.** *排序和搜索数组*

// arrays_sort_search.cpp

using namespace System;

int main()

{

array<int>^ array1 = gcnew array<int>(10)

{ 122, 87, 99, 6, 45, 12, 987, 115, 0, 10 };

**106**



Array::Sort(array1);

for each (int i in array1)

{

// 输出已排序。

Console::Write("{0} ", i);

}

Console::WriteLine();

// 搜索其中一个值

int index = Array::BinarySearch( array1, 115);

if (index >= 0 )

Console::WriteLine( "Found {0} at position {1}.", array1[index], index ); else

Console::WriteLine(" Not Found. ");

}

清单 5-31 的输出如下：

0 6 10 12 45 87 99 115 122 987

Found 115 at position 7.

**数组相等性**

Equals 方法或 == 运算符仅测试引用相等性。清单 5-32 是一个示例，演示了通过多种方法逐元素测试两个数组的元素相等性。

**清单 5-32.** *测试数组相等性*

// array_equality_test.cpp

using namespace System;

// 此函数测试两个一维 int 数组的相等性。

bool ReallyEquals(array<int>^ a, array<int>^ b)

{

if (a->Length != b->Length)

return false;

// 逐元素比较

for (int i = 0; i < a->Length; i++)

{

if (a[i] != b[i]) return false;

}



**107**

return true;

}

int main()

{

array<int>^ ai1 = gcnew array<int> { 1, 2 }; array<int>^ ai2 = gcnew array<int> { 1, 2 };

// 这些数组相等吗？

if ( ai1 == ai2 )

{

Console::WriteLine("The arrays are equal using the == operator.");

}

if (ai1->Equals(ai2) )

{

Console::WriteLine("The arrays are equal using the Equals method.");

}

if (ReallyEquals(ai1, ai2))

{

Console::WriteLine(

"The arrays are equal using element-by-element comparison.");

}

}

以下是清单 5-32 的输出：

The arrays are equal using element-by-element comparison.

**参数数组**



当函数需要处理数量未知的可选参数时，可变参数列表是必不可少的，例如一个需要接收未知数量变量的 I/O 函数。

这些参数使用数组，并且此类函数使用一种特殊的语法，如清单 5-33 所示。

**清单 5-33.** *使用参数数组*

// param_array.cpp

using namespace System;

// Total 至少接受一个 int 和一个可变数量的后续整数，
// 这些整数会被封装到一个托管数组中。

**108**



int Total( int a, ... array<int>^ varargs)

{

int tot = a;

for each ( int i in varargs)

{

tot += i;

}

return tot;

}

int main()

{

int sum1 = Total(100, 200, 350);

Console::WriteLine("第一个总数: {0}", sum1);

int sum2 = Total(1, 2, 3, 4, 5, 6, 7, 8);

Console::WriteLine("第二个总数: {0}", sum2);

}

清单 5-33 的输出如下所示：

第一个总数: 650

第二个总数: 36

**类中的数组**

数组经常被用作类中的私有数据。通常，你需要控制对内部数组的访问，以确保其中包含的数据保持完整性。返回数组的内部实例是一个坏主意。如果这样做，你将失去对数组中数据的控制。

你可能还想创建一个可以像数组一样使用的类。在经典 C++ 中，你可以定义间接运算符（`operator[]`）。在 C++/CLI 中，你仍然可以这样做，并且还可以使用所谓的默认索引属性，你将在第 7 章中了解更多相关信息。

**超越数组：ArrayList**

有时，固定大小的数组无法满足你的需求。同样，有时你需要一种可以插入或删除项的数据结构。在不移动所有后续元素的情况下，在数组中间插入和删除项是不可能的。为了高效地删除和插入，请使用 `ArrayList`（参见清单 5-34）。`ArrayList` 就像一个支持类似列表功能的数组。`ArrayList` 可以根据需要增长到不确定的长度。



**109**

**清单 5-34.** *使用 ArrayList*

// arraylist.cpp

using namespace System;

using namespace System::Collections;

int main()

{

ArrayList^ array_list = gcnew ArrayList();

array_list->Add("apple");

array_list->Add("banana");

// 使用 for each 运算符进行迭代。

for each (String^ s in array_list)

{

Console::WriteLine( s );

}

// 使用索引进行迭代。

for (int i = 0; i < array_list->Count; i++)

{

Console::WriteLine("{0} {1}", i, array_list[i]);

}

}

清单 5-34 的输出如下：

apple

banana

0 apple

1 banana

`ArrayList` 类的问题在于它代表一个无类型集合。与强制其元素为指定类型的数组不同，前面示例中使用的 `ArrayList` 没有这种强制机制。幸运的是，有一种解决方案，即泛型 `ArrayList` 类。正如你在第 2 章中简要看到的那样，在 C++/CLI 中可以使用包含未知类型参数的泛型类。在 .NET Framework 泛型 `List` 类（位于 `System::Collections::Generic` 命名空间中）中，元素类型就是泛型类型参数。

使用这个泛型 `List` 类，你可以获得一个强类型的 `ArrayList` 版本（参见清单 5-35）。有关泛型的更多信息，请参见第 11 章。

**110**



**清单 5-35.** *使用泛型 List*

// list_generic.cpp

using namespace System;

using namespace System::Collections::Generic;

int main()

{

List<String^>^ list = gcnew List<String^>(); list->Add("apple");

list->Add("banana");

// 使用 for each 运算符进行迭代。

for each (String^ s in list)

{

Console::WriteLine( s );

}

// 使用索引进行迭代。

for (int i = 0; i < list->Count; i++)

{

Console::WriteLine("{0} {1}", i, list[i]);

}

}

清单 5-35 的输出同样是：

apple

banana

0 apple

1 banana



前几节回顾了经典的 C++ 数组，并将其与新的 C++/CLI 数组构造进行了比较。您了解了创建和初始化数组的语法，学习了数组的复制、将数组用作参数和返回值，以及 C++/CLI 数组从 `System::Array` 继承的部分功能（包括排序和搜索）的实用性。

接下来，您将了解 C++/CLI 中使用的另一种基本 .NET 类型——枚举类型（由 `System::Enum` 表示）。

**枚举类型**

C++/CLI 支持枚举类型。当然，经典的 C++ 也支持枚举类型。

托管枚举类类型与 C++ 枚举之间存在一些有趣的差异。



**111**

在经典 C++ 中，枚举是一种整数类型。在 C++/CLI 中，枚举类也被视为一种整型，但与 `int` 可以装箱为对象类型类似，数组类型隐式继承 `System::Array`，枚举对象隐式继承 `System::Enum`，并且可以调用 `System::Enum` 上的方法。然而，这种继承关系并不妨碍它们被当作整数以提高效率，因为与任何其他值类型一样，它们仅在需要时（例如，调用方法时）才会被装箱为相关的对象类型。

**枚举类**

C++/CLI 使用 `enum class`（或 `enum struct`）来支持枚举类型。枚举类具有一系列具有固定整数值的静态命名字段。`enum struct` 和 `enum class` 之间没有操作上的区别。

您在第二章中看到，`enum class` 用于定义枚举类型。枚举类型是值类型。枚举变量可以是一个句柄（此时它是装箱的值类型），也可以在栈上创建。它也可以是类的成员，并成为封闭类布局的一部分。清单 5-36 中的示例展示了声明和使用 `enum class` 的基本语法。

**清单 5-36.** *使用枚举*

```cpp
// enum.cpp

enum class Flavor

{

Vanilla,

Chocolate,

Strawberry

};

int main()

{

// 枚举变量可以是一个句柄

// 或一个栈变量。如果用作句柄，

// 它就是一个装箱的值类型。

// 枚举值 Vanilla 由

// 枚举类名限定作用域。

Flavor^ flavor_handle = Flavor::Vanilla;

Flavor flavor_stack = Flavor::Vanilla;

}
```

请注意 `enum class` 值的使用方式与经典 C++ 枚举值之间的差异。

`Enum class` 值由枚举类的名称限定作用域；经典 C++ 枚举值不由枚举的名称限定作用域。

**112**



**枚举类型与转换**

C++/CLI `enum class` 类型与经典 C++ 枚举之间的另一个区别在于它们在转换中的处理方式。经典 C++ 枚举可以轻松转换为 `int`。事实上，它本质上就是一个 `int`。这可能非常有用，许多编程惯用法都大量使用这种转换。C++/CLI 枚举本质上也是一种整型，但相比之下，`enum class` 对象必须显式转换为整数类型。

```cpp
// 尝试将 enum class 值转换为 int。
int i = Flavor::Vanilla; // 错误！
```

必须使用强制转换来显式进行转换，如下所示：`int i = (int) Flavor::Vanilla;`

从风格上讲，更推荐使用 `safe_cast`：

```cpp
int i = safe_cast<int>(Flavor::Vanilla);
```

**枚举的底层类型**

`enum class` 有一个底层的整型类型。C++/CLI 提供了一种指定此底层类型的方法。其语法类似于继承的语法，即底层类型在冒号后指定，类似于指定基类型（参见清单 5-37）。

**清单 5-37.** *指定枚举的底层类型*

```cpp
// enum_type_specified.cpp

using namespace System;

enum class Ordinal : char

{

zero, one, two, three, four, five, six, seven, eight, nine, ten, eleven, twelve, thirteen, fourteen, fifteen, sixteen, seventeen, eighteen, nineteen, twenty

};

int main()

{
```


char c1 = 13;

char c2 = 156;

Ordinal ord1 = safe_cast<Ordinal>(c1);

Console::WriteLine(ord1.ToString());

}

以下是清单 5-37 的输出结果：

thirteen



**113**

**Flags 特性**

枚举的一个典型用途是定义一组独立的二进制值，称为*标志*，这些值可以通过按位或运算符 (|) 进行组合。Flags 特性旨在用于可被视为一系列标志的枚举类，如清单 5-38 所示。

**清单 5-38.** *使用 Flags 特性*

// enum_flags.cpp

using namespace System;

[ Flags ]

enum class FontFormat

{

None = 0, // 未设置任何标志。
BOLD = 1, // 这些值被设置为 2 的幂
ITALIC = 2, // 以便在二进制中，每个值代表一个位位置。
UNDERLINE = 4,

STRIKETHROUGH = 8,

RED = 16,

FLASHING = 32,

BOLD_ITALIC = BOLD | ITALIC // 两个值的组合

};

ref class Font

{

public:

property String^ Name;

Font(String^ s) { Name = s; }

};

ref class Display

{

public:

static void SetFont(Font^ font, FontFormat format)

{

// 使用按位与运算符 (&) 测试 Flags 枚举的位
// 需要转换为 int。
if (safe_cast<int>(format) & safe_cast<int>(FontFormat::BOLD))

{

// 使用粗体字体。
}

**114**



if (safe_cast<int>(format) & safe_cast<int>(FontFormat::ITALIC))

{

// 使用斜体。
}

// 等等。
};

};

int main()

{

// 按位或运算符 (|) 组合标志值。
Display::SetFont(gcnew Font("Times New Roman"), FontFormat::BOLD | FontFormat::RED );

Display::SetFont(gcnew Font("Helvetica"),

FontFormat::ITALIC | FontFormat::FLASHING );

}

**枚举值作为字符串**

枚举值可以轻松地作为字符串获取。枚举值可以传递给任何字符串格式化函数，例如 String 类中的 Format 方法，或 Write 或 WriteLine 方法。冒号后使用的格式字符决定了它是显示为名称、十进制数还是十六进制数。可能的格式字符包括 D 或 d、G 或 g、F 或 f、X 或 x。G 或 g 格式表示“常规”，并导致格式化解析为枚举值的名称。如果在枚举上使用了 FlagsAttribute，则格式化后的值是一个由分隔符分隔的标志名称列表。F 或 f 格式类似，不同之处在于无论枚举声明中是否使用了 FlagsAttribute，该枚举都被解释为标志。其他格式字符指定十进制 (D 或 d) 或十六进制 (X 或 x) 的数字输出。对于所有这些格式，格式字符的大小写将被忽略。您还可以在枚举对象上使用 ToString 方法。ToString 方法接受相同的格式字符串作为参数。清单 5-39 提供了一些示例。

**清单 5-39.** *格式化枚举值*

// enum_format.cpp

using namespace System;

enum class Color

{

Red = 1,

Blue = 2,

Green = 3

};



**115**

int main()

{

Console::WriteLine("Colors: {0}, {1}, {2}", Color::Red, Color::Blue, Color::Green);

Console::WriteLine("Colors: {0:d}, {1:d}, {2:d}", Color::Red, Color::Blue, Color::Green);

Color c = Color::Red;

String^ s1 = c.ToString("X"); // 指定十六进制表示。
Console::WriteLine( s1 );

// 使用 Enum 类的 Format 方法。
String^ s2 = Enum::Format( Color::typeid, c , "G"); Console::WriteLine(s2 );

}

清单 5-39 的输出如下所示：

Colors: Red, Blue, Green

Colors: 1, 2, 3

Red

此示例还说明了 System::Enum 类的 Format 方法的使用，C++ 中的每个枚举都隐式继承自该类。Format 方法的第一个参数是所需枚举类型的 Type 对象。第二个参数是枚举值，第三个是格式说明符，其解释方式与 String::Format 系列方法所述相同。



关于如何将格式与指定了 Flags 特性的枚举结合使用，请参考清单 5-40，它是清单 5-39 的修改版本。

**清单 5-40.** *使用 Flags 特性的枚举格式设置*

// enum_format2.cpp

using namespace System;

// 使用 FlagsAttribute。

[ Flags ]

enum class Color

{

Red = 1,

Blue = 2,

Green = 4 // 使用 2 的幂。

};

**116**



int main()

{

Console::WriteLine("Colors: {0}, {1}, {2}", Color::Red, Color::Blue, Color::Green);

Console::WriteLine("Colors: {0:d}, {1:d}, {2:d}", Color::Red, Color::Blue, Color::Green);

// 使用按位或运算符组合标志。

Color c = Color::Red | Color::Blue;

String^ s1 = c.ToString("X"); // 指定十六进制表示形式。

Console::WriteLine( s1 );

// 使用 Enum 类的 Format 方法。

String^ s2 = Enum::Format( Color::typeid, c , "G"); Console::WriteLine(s2 );

}

输出变为以下内容：

Colors: Red, Blue, Green

Colors: 1, 2, 4

Red, Blue

**总结**

在本章中，你了解了 .NET Framework 中的特殊类型，这些类型在 C++/CLI 中也获得了语言支持，并且是经典 C++ 类型的现代版本：用于字符串的 String、.NET 数组和 .NET 枚举类型。你还学习了 .NET Framework 和 C++/CLI 语言中与每种类型相关的功能，例如流 I/O、使用参数数组实现可变参数列表，以及将枚举用作标志。

在下一章中，你将学习其他类型、类和结构体。

