# 3. 文本处理

文本处理将是 C++ 程序员最常处理的任务之一。你可能需要读取用户输入、向用户输出消息，或编写日志功能以便其他程序员更轻松地调试运行中的程序。遗憾的是，文本处理并非易事。程序员常常仓促上手，在文本处理中犯下根本性错误，这些错误在项目后期会演变成重大问题。其中最严重的问题就是未能妥善处理文本字符串的本地化版本。处理英文字符集通常很简单，因为所有英文字符和标点符号都包含在 ASCII 字符集中。这很方便，因为表示英语所需的每个字符都可以放入一个 8 位的 `char` 变量中。一旦程序需要支持外语，问题就随之而来。你需要支持的每个字符将无法再放入单个 8 位值中。C++ 可以通过多种方式处理非英语语言，本章将对此进行介绍。

## 方法 3-1：使用字面量在代码中表示字符串

### 问题

在调试程序时，提供输出文本通常很有用。为此，C++ 允许你直接将字符串嵌入代码中。

### 解决方案

C++ 程序有一个称为字符串表的概念，程序中所有字符串字面量都包含在程序的可执行文件中。

## 工作原理

标准 C++ 字符串字面量易于使用。清单 3-1 展示了创建字符串字面量的代码。

```cpp
#include
#include
using namespace std;
namespace
{
const string STRING{ "This is a string"s };
}
int main()
{
cout << STRING << endl;
return 0;
}
清单 3-1
一个字符串字面量
```

此示例中的字符串字面量是引号内后跟字母 *s* 的句子。编译器会在编译期间创建一个字符串表，并将它们全部放在一起。你可以在图 3-1 中从源代码创建的 *exe* 文件内看到此字符串（使用 Visual Studio for Windows 进行编译）。从 [`https://mh-nexus.de/en/hxd/`](https://mh-nexus.de/en/hxd/) 下载并安装 HxD 十六进制编辑器以打开 exe 文件。

![../images/326982_2_En_3_Chapter/326982_2_En_3_Fig1_HTML.jpg](img/326982_2_En_3_Fig1_HTML.jpg)

**图 3-1**  
来自 HxD 的截图，显示了嵌入到可执行文件中的字符串字面量

你可以使用字符串字面量来初始化 STL 字符串对象。编译器会找到程序中的所有字符串，并使用字符串表中的地址来初始化你的字符串。你可以在清单 3-1 中看到这一点，其中指针 `STRING` 使用字符串字面量进行初始化；实际上，这段代码是在告诉编译器将字面量添加到字符串表中，并从表中获取此特定字符串的地址，将其传递给 `string` 构造函数。

清单 3-1 中的字符串字面量是 C++14 风格的字符串字面量。旧式字符串字面量必须谨慎使用，因为它们有一些注意事项。首先，你永远不应尝试更改字符串字面量的内容。考虑清单 3-2 中的代码。请注意，如果使用 VS 而不是 Clang，你将收到一个错误。

```cpp
#include
using namespace std;
namespace
{
const char* const STRING{ "This is a string" };
char* EDIT_STRING{ "Attempt to Edit" };
}
int main()
{
cout << STRING << endl;
cout << EDIT_STRING << endl;
EDIT_STRING[0] = 'a';
cout << EDIT_STRING << endl;
return 0;
}
清单 3-2
编辑字符串字面量
```

清单 3-2 添加了一个新的字符串字面量，它被赋值给一个非常量指针。`main` 函数还包含尝试将字符串中的第一个字符（位置 0）编辑为小写字母 a 的代码。此代码可以无错误地编译；但是，你应该会收到来自 C++14 或更高版本编译器的警告，因为尝试使用数组运算符更改字符串是完全有效的。然而，尝试更改字符串字面量中包含的数据是运行时异常。尝试运行此程序会导致图 3-2 中所示的错误。

![../images/326982_2_En_3_Chapter/326982_2_En_3_Fig2_HTML.jpg](img/326982_2_En_3_Fig2_HTML.jpg)

**图 3-2**  
尝试更改字符串字面量时生成的运行时错误

你可以通过遵循一个非常简单的建议在编译时而不是运行时捕获这些错误。始终将旧式字符串字面量赋值给类型为 `const char* const` 的变量。如果你想以非常直接的方式强制执行此操作，可以使用清单 3-3 中的 makefile。

```makefile
main: main.cpp
clang++ -Werror -std=c++1y main.cpp -o main
清单 3-3
将警告视为错误进行编译
```

使用清单 3-3 中的 makefile 编译程序将确保编译器在遇到非常量字符串字面量时无法构建你的应用程序。你可以预期的输出示例如图 3-3 所示。

![../images/326982_2_En_3_Chapter/326982_2_En_3_Fig3_HTML.jpg](img/326982_2_En_3_Fig3_HTML.jpg)

**图 3-3**  
使用 –Werror 和 Wwritable 字符串字面量编译时的错误输出

字符串字面量引起的第二个问题是它们会增加程序的大小。在数字世界中，减少程序的下载大小是帮助增加软件安装量的关键目标。删除不必要的字符串字面量是你可以用来减小可执行文件大小的一种方法。清单 3-4 展示了如何使用预处理器实现这一点。

```cpp
#include
#include
using namespace std;
#define DEBUG_STRING_LITERALS !NDEBUG
namespace
{
#if DEBUG_STRING_LITERALS
using StringLiteral = string;
#endif
StringLiteral STRING{ "This is a String!"s };
}
int main()
{
cout << STRING << endl;
return 0;
}
清单 3-4
从构建中移除调试字符串字面量
```

清单 3-4 使用 `NDEBUG` 符号创建了一个预处理器符号 `DEBUG_STRING_LITERALS`。`NDEBUG` 预处理器符号代表非调试，因此我们可以用它来确定是否希望在程序中包含调试字符串字面量。然后，类型别名 `StringLiteral` 的定义被包裹在 `#if…#endif` 块中，这确保了 `StringLiteral` 仅在构建调试版本时存在。在构建程序的发布版本时，`NDEBUG` 符号通常用于 IDE 中。由于本书附带的许多示例是使用 *make* 构建的，因此你需要在 makefile 中手动定义它。清单 3-5 显示了一个示例 makefile。

```makefile
main: main.cpp
clang++ -D NDEBUG -O2 -Werror -std=c++1y main.cpp -o main
清单 3-5
定义 NDEBUG 的 Makefile
```

此时，你还需要包裹任何创建或使用 `StringLiteral` 类型变量的代码。此时你应该会看到一个问题；使用此定义意味着你的程序中不能有任何字符串字面量。清单 3-6 中展示了一个更好的解决方案。

```cpp
#include
#include
using namespace std;
#define DEBUG_STRING_LITERALS !NDEBUG
namespace
{
#if DEBUG_STRING_LITERALS
using DebugStringLiteral = string;
#endif
#if DEBUG_STRING_LITERALS
DebugStringLiteral STRING{ "This is a String!"s };
#endif
}
int main()
{
#if DEBUG_STRING_LITERALS
cout << STRING << endl;
#endif
return 0;
}
清单 3-6
分离调试和非调试字符串字面量
```

如清单 3-6 所示，将调试字面量用于最终用户不应看到的诊断代码，可以让你移除字符串和代码，从而减小可执行文件的大小并提高执行速度。如果你在 Windows 或 Mac 上使用 MS Visual Studio（以及一些其他未列出的 IDE），当你最终准备好构建供用户使用的程序时，只需编译为发布版本而不是调试版本即可。这种方法简单得多，但在基于 Linux 的 IDE 上不起作用（直到 Visual Studio 在 Linux 上得到支持）。

## 方案 3-2：本地化面向用户的文本

### 问题

你永远不知道何时可能需要支持母语以外的语言。确保用户可以看到的任何字符串都来自本地化源。

### 解决方案

构建一个字符串管理器类，该类从自创建的表中返回字符串，并且仅使用 ID 引用字符串。

### 工作原理

你可以通过在源代码中定义字符串字面量，与用户进行通信来合法地编写整个项目。但这有几个主要缺点。首先，动态切换语言非常困难。如今，你的软件很可能会通过互联网分发。你的程序极不可能不被使用与你不同语言的人使用。在大型开发团队中，成员可能有不同的母语。从一开始就构建将文本本地化到程序中的能力，将在后续为你省去许多麻烦。这是通过从文件加载程序的字符串数据来实现的。然后，你可以用母语编写字符串，并让朋友或翻译服务将字符串翻译成其他语言，从而在数据中包含多种不同的语言。

你需要创建一个类来处理游戏的本地化字符串内容。清单 3-7 展示了本地化管理器的类定义。

```cpp
#pragma once
#include
#include
#include
#include
namespace Localization
{
using StringID = int32_t;
enum class Languages
{
EN_US,
EN_GB,
Number
};
const StringID STRING_COLOR{ 0 };
class Manager
{
private:
using Strings = std::unordered_map;
using StringPacks =
std::array(Languages::Number)>;
StringPacks m_StringPacks;
Strings* m_CurrentStringPack{ nullptr };
uint32_t m_LanguageIndex;
public:
Manager();
void SetLanguage(Languages language);
std::string GetString(StringID stringId) const;
};
}
清单 3-7
本地化管理器
```

清单 3-7 中做了许多事情。源代码中首先要关注的是命名空间。如果你将不同的类放在名称有意义的命名空间中，你会发现管理代码更容易。对于本地化模块，我使用了名称 `Localization`。这将有助于在你的代码中明确何时使用此模块中的类和对象。

创建了一个类型别名来作为不同字符串的标识符。同样，类型别名在这里很有用，因为你可能决定将来更改字符串 ID 的类型。有一个 `enum class` 用于确定本地化管理器支持的语言。`StringID STRING_COLOR` 被定义为 0。这是本例中唯一的 `StringID`，因为我们只需要它来说明本地化管理器的运作方式。

`Manager` 类本身定义了一些私有类型别名以使代码清晰。定义了一个别名，允许我们创建 `StringID 到 std::string` 对的 `unordered_map`，另一个别名允许创建这些字符串映射的数组。还声明了一个变量来实例化一个字符串映射数组，以及一个指向当前使用字符串映射的指针。该类有一个构造函数和另外两个方法：`SetLanguage` 和 `GetString`。清单 3-8 展示了构造函数的源代码。

```cpp
Manager::Manager()
{
static const uint32_t INDEX_EN_US{ static_cast(Languages::EN_US) };
m_StringPacks[INDEX_EN_US][STRING_COLOR] = "COLOR"s;
static const uint32_t INDEX_EN_GB{ static_cast(Languages::EN_GB) };
m_StringPacks[INDEX_EN_GB][STRING_COLOR] = "COLOUR"s;
SetLanguage(Languages::EN_US);
}
清单 3-8
Localization::Manager 构造函数
```

这个基本构造函数初始化了两个字符串映射，一个用于美式英语，一个用于英式英语。你可以看到单词 color 的不同拼写被传入每个映射。源代码的最后一行将默认语言设置为美式英语。`SetLanguage` 方法如清单 3-9 所示。

```cpp
void Manager::SetLanguage(Languages language)
{
m_CurrentStringPack = &(m_StringPacks[static_cast(language)]);
}
清单 3-9
Localization::Manager::SetLanguage
```

这个方法很简单。它只是设置 `m_CurrentStringPack` 变量来存储所选语言字符串映射的地址。你必须对枚举类型变量进行 `static_cast`，因为 C++ 的 STL 数组不允许使用非数值类型的索引。你可以看到 `static_cast` 正在将语言参数转换为 `uint32_t`。

`Manager` 类中的最后一个方法是 `GetString` 方法，你可以在清单 3-10 中看到它。

```cpp
std::string Manager::GetString(StringID stringId) const
{
stringstream resultStream;
resultStream find(stringId);
if (iter != m_CurrentStringPack->end())
{
result = iter->second;
}
return result;
}
清单 3-10
Localization::Manager::GetString
```

`GetString` 方法首先构建一个要从函数返回的默认字符串。这将允许你打印程序中任何缺失的字符串 ID，以帮助进行本地化测试工作。然后使用 `unordered_map::find` 方法在映射中搜索字符串 ID。如果 `find` 调用返回有效的 `iterator`，你就知道它成功了。如果搜索未能找到匹配项，它将返回 `end iterator`。`if` 语句检查字符串 ID 是否在映射中找到。如果找到，则将给定 ID 的字符串存储在 `result` 变量中，并返回给方法调用者。

注意：你可以让默认的缺失字符串仅在非最终版本中出现。这将节省在最终用户计算机上构建此字符串的执行成本。希望他们永远不会在程序中看到缺失的字符串。

清单 3-11 列出了一个更新的 `main` 函数，展示了如何在你的代码中使用这个 `Manager`。

```cpp
#include
#include "LocalizationManager.h"
using namespace std;
int main()
{
Localization::Manager localizationManager;
string color{ localizationManager.GetString(Localization::STRING_COLOR) };
cout << "EN_US Localized string: " << color.c_str() << endl;
localizationManager.SetLanguage(Localization::Languages::EN_GB);
color = localizationManager.GetString(Localization::STRING_COLOR);
cout << "EN_GB Localized string: " << color.c_str() << endl;
color = localizationManager.GetString(1);
cout << color.c_str() << endl;
return 0;
}
清单 3-11
使用 Localization::Manager 类
```

`main` 函数现在创建了一个 `Localization::Manager` 类的实例。你可以看到一个如何从管理器检索字符串并使用 `cout` 输出的示例。然后语言切换到英式英语，再次检索并打印字符串。为了完整性，最后一个示例展示了当你请求一个不存在的字符串 ID 时会发生什么。图 3-4 包含了程序的输出。

![../images/326982_2_En_3_Chapter/326982_2_En_3_Fig4_HTML.jpg](img/326982_2_En_3_Fig4_HTML.jpg)

**图 3-4**  
本地化管理器字符串的输出

此图显示了预期的输出。美式英语的拼写 color 首先出现，然后是英式英语的拼写 colour，最后是缺失的 ID，其开头和结尾都带有三个感叹号输出。这应该有助于让缺失的字符串标识符在你的程序中脱颖而出。

最后，在处理货币或数值数据时，区域设置可能有助于考虑国际受众。但对于字符串数据来说，它并不是很方便，尤其是考虑到 ASCII 无法表示 UTF-8 可以表示的广泛字符。使用 Visual Studio（或 Clang）尝试清单 3-12 中的代码。此解决方案以及下一个配方中的内容都应被视为你可以用来使代码更适合国际受众的各种组件。

```cpp
#include
#include
#include
#include
#include
using namespace std;
int main()
{
float dollar = 12345;
cout.precision(2);
cout.imbue(locale("en_US.UTF-8"));
cout << "American locale: " << put_money(dollar) << endl;
cout.imbue(locale("fr_FR.UTF-8"));
wcout << "French locale: " << put_money(dollar) << endl;
cout.imbue(locale("de_DE.UTF-8"));
wcout << "German locale: " << put_money(dollar) << endl;
//Not too exciting with alpha though!
cout.imbue(locale("ru_RU.UTF-8"));
cout << "Russian locale: " << endl;
string alpha = "abcdefg";
for (char letter : alpha)
wcout << letter << endl;
cout.imbue(locale(""));//Or use default system local
wcout << "Default locale: " << put_money(dollar) << endl;
return 0;
}
清单 3-12
用于数值和货币数据的区域设置
```

在前面的示例中，使用了增强型 *for* 语句来自动遍历字符串（可迭代列表），并且我们使用了 *wcout* 来支持国际（宽）字符，而不是仅支持 ASCII 和 ANSI 字符的标准（窄）*cout*。你可能需要考虑的 UTF-8 字符区域设置如下：

| `南非荷兰语` | `af_ZA.UTF-8` |
| `阿尔巴尼亚语` | `sq_AL.UTF-8` |
| `阿拉伯语` | `ar_SA.UTF-8` |
| `巴斯克语` | `eu_ES.UTF-8` |
| `白俄罗斯语` | `be_BY.UTF-8` |
| `波斯尼亚语` | `bs_BA.UTF-8` |
| `保加利亚语` | `bg_BG.UTF-8` |
| `加泰罗尼亚语` | `ca_ES.UTF-8` |
| `克罗地亚语` | `hr_HR.UTF-8` |
| `中文（简体）` | `zh_CN.UTF-8` |
| `中文（繁体）` | `zh_TW.UTF-8` |
| `捷克语` | `cs_CZ.UTF-8` |
| `丹麦语` | `da_DK.UTF-8` |
| `荷兰语` | `nl_NL.UTF-8` |
| `英语` | `en.UTF-8` |
| `英语（美国）` | `en_US.UTF-8` |
| `爱沙尼亚语` | `et_EE.UTF-8` |
| `波斯语` | `fa_IR.UTF-8` |
| `菲律宾语` | `fil_PH.UTF-8` |
| `芬兰语` | `fi_FI.UTF-8` |
| `法语` | `fr_FR.UTF-8` |
| `法语（加拿大）` | `fr_CA.UTF-8` |
| `盖尔语` | `ga.UTF-8` |
| `加利西亚语` | `gl_ES.UTF-8` |
| `格鲁吉亚语` | `ka_GE.UTF-8` |
| `德语` | `de_DE.UTF-8` |
| `希腊语` | `el_GR.UTF-8` |
| `古吉拉特语` | `gu.UTF-8` |
| `希伯来语` | `he_IL.utf8` |
| `印地语` | `hi_IN.UTF-8` |
| `匈牙利语` | `hu.UTF-8` |
| `冰岛语` | `is_IS.UTF-8` |
| `印度尼西亚语` | `id_ID.UTF-8` |
| `意大利语` | `it_IT.UTF-8` |
| `日语` | `ja_JP.UTF-8` |
| `卡纳达语` | `kn_IN.UTF-8` |
| `高棉语` | `km_KH.UTF-8` |
| `韩语` | `ko_KR.UTF-8` |
| `老挝语` | `lo_LA.UTF-8` |
| `立陶宛语` | `lt_LT.UTF-8` |
| `拉脱维亚语` | `lat.UTF-8` |
| `马拉雅拉姆语` | `ml_IN.UTF-8` |
| `马来语` | `ms_MY.UTF-8` |
| `毛利语` | `mi_NZ.UTF-8` |
| `蒙古语` | `mn.UTF-8` |
| `挪威语` | `no_NO.UTF-8` |
| `新挪威语` | `nn_NO.UTF-8` |
| `波兰语` | `pl.UTF-8` |
| `葡萄牙语` | `pt_PT.UTF-8` |
| `葡萄牙语（巴西）` | `pt_BR.UTF-8` |
| `罗马尼亚语` | `ro_RO.UTF-8` |
| `俄语` | `ru_RU.UTF-8` |
| `萨摩亚语` | `mi_NZ.UTF-8` |
| `塞尔维亚语` | `sr_CS.UTF-8` |
| `斯洛伐克语` | `sk_SK.UTF-8` |
| `斯洛文尼亚语` | `sl_SI.UTF-8` |
| `西班牙语` | `es_ES.UTF-8` |
| `瑞典语` | `sv_SE.UTF-8` |
| `泰米尔语` | `ta_IN.UTF-8` |
| `泰语` | `th_TH.UTF-8` |
| `汤加语` | `mi_NZ.UTF-8'` |
| `土耳其语` | `tr_TR.UTF-8` |
| `乌克兰语` | `uk_UA.UTF-8` |
| `越南语` | `vi_VN.UTF-8` |

## 配方 3-3：从文件读取字符串

### 问题

将面向用户的文本嵌入源代码中，会使未来的文本更新和本地化工作难以管理。

### 解决方案

你可以从数据文件中加载本地化字符串数据。

### 工作原理

我将向你展示如何从逗号分隔值（.csv）文件中将字符串数据加载到程序中。在加载此类文件之前，你需要先创建一个。图 3-5 展示了我在 Excel 中输入的数据，这些数据将导出为 .csv 文件。

![../images/326982_2_En_3_Chapter/326982_2_En_3_Fig5_HTML.jpg](img/326982_2_En_3_Fig5_HTML.jpg)

**图 3-5**  
Excel 2013 中的 strings.csv 文件

我使用 Excel 创建了一个非常基础的 .csv 文件。你可以看到上一节中使用的 Color 和 Colour 值，以及 flavor 的美式和英式拼写。图 3-6 展示了该文件在基础文本编辑器中的显示效果。

![../images/326982_2_En_3_Chapter/326982_2_En_3_Fig6_HTML.jpg](img/326982_2_En_3_Fig6_HTML.jpg)

**图 3-6**  
在 Notepad++ 中打开的 strings.csv 文件

Excel 文档中的每一行都被放置到 .csv 文件的单独一行中，每一列则由逗号分隔。这就是 .csv 名称的由来。现在我们有了 .csv 文件，就可以在 `Localization::Manager` 的构造函数中加载数据。清单 3-13 包含了用于加载和解析字符串 .csv 文件的代码。

```cpp
Manager::Manager()
{
ifstream csvStringFile{ "strings.csv"s };
assert(csvStringFile);
if (csvStringFile)
{
while (!csvStringFile.eof())
{
string line;
getline(csvStringFile, line);
if (line.size() > 0)
{
// 为这一行创建一个字符串流
stringstream lineStream{ line };
// 使用行流读取字符串 ID
string stringIdText;
getline(lineStream, stringIdText, ',');
stringstream idStream{ stringIdText };
uint32_t stringId;
idStream >> stringId;
// 遍历该行并读取每个字符串
uint32_t languageId = 0;
string stringText;
while (getline(lineStream, stringText, ','))
{
m_StringPacks[languageId++][stringId] = stringText;
}
}
}
}
SetLanguage(Languages::EN_US);
}
清单 3-13
从 .csv 文件加载字符串
```

读取 `strings.csv` 文件的代码并不复杂。第一步是打开文件进行读取，代码通过使用 `ifstream` 对象来实现这一点。C++ 提供了 `ifstream` 类来从文件读取数据，并提供了相应的方法。我们使用的第一个方法是重载的指针运算符。当使用 `assert` 或 `if` 来判断传入 `ifstream` 的文件是否有效且已打开时，会调用此方法。随后是一个 `while` 循环，该循环会一直运行直到文件末尾或 `eof` 方法返回 `true`。这非常理想，因为我们希望在加载完所有字符串之前持续读取数据。

`ifstream` 类提供了一个 `getline` 方法，可用于 C 风格字符串数组。通常，使用 `std::string` 比使用原始 C 字符串更好且更不易出错，因此在清单 3-12 中，你可以看到使用了 `std::getline` 方法，该方法接受任何类型的流引用。第一次使用 `getline` 是从 .csv 文件中获取一整行文本到 `std::string` 对象中。这一行包含单个字符串的数据，以它的 ID 开头，后跟每个本地化版本的文本。

`std::getline` 方法有一个非常有用的第三个参数。默认情况下，该方法从文件中检索文本，直到遇到换行符；但是，我们可以传入一个不同的字符作为第三个参数，当遇到该字符时，函数将停止收集文本。清单 3-11 通过传入逗号作为分隔符来利用这一特性。这使我们能够提取 Excel 文档中每个单元格的值。

`getline` 函数需要传入一个流对象，但行数据已被读取到 `std::string` 中。你可以看到，通过创建一个 `stringstream` 对象并将行变量传递给构造函数，解决了这个问题。创建 `stringstream` 后，使用 `getline` 方法通过 `stringstream` 对象检索字符串 ID。

注意：C++ 提供了几种将字符串转换为值的方法。这些方法包括用于转换为整数的 `stoi`、用于转换为浮点数的 `stof` 以及其他方法。它们都定义在 `string` 头文件中。你还会在那里找到一个名为 `to_string` 的函数，它可用于将多种不同类型转换为字符串。这些方法并非总是由你使用的 STL 实现提供。例如，当前 Cygwin 中可用的 libstdc++ 版本并未提供这些函数；因此，代码示例中没有使用它们。

在方法检索到 ID 后，它会遍历该行的其余部分并读取每种语言的字符串数据。这依赖于 `Languages enum class` 定义中语言的顺序与 .csv 文件中的列顺序一致。

## 配方 3-4：从 XML 文件读取数据

### 问题

虽然 .csv 文件是一种非常简单的格式，并且非常适合某些应用，但它们有一个主要缺陷：用逗号分隔字符串意味着你不能在字符串数据中使用逗号，因为加载代码会将逗号解释为字符串的结尾。如果发生这种情况，代码可能会在尝试读取过多字符串并超出数组范围时崩溃。

### 解决方案

将字符串文件保存为 XML 文档，并使用解析器加载数据。

### 工作原理

RapidXML 库是一个开源 XML 解决方案，可用于您的 C++ 应用程序。它以头文件形式提供，可包含到任何需要 XML 处理能力的源文件中。您可以从以下位置下载最新版本的 RapidXML：[`http://rapidxml.sourceforge.net/`](http://rapidxml.sourceforge.net/)。使用 XML Spreadsheet 2003 文件类型保存 Excel 文档。本节展示的代码能够加载此类 XML 文件。清单 3-14 显示了包含字符串数据的完整文件。

```xml
<?xml version="1.0"?>
<?mso-application progid="Excel.Sheet"?>
<Workbook xmlns="urn:schemas-microsoft-com:office:spreadsheet"
 xmlns:ss="urn:schemas-microsoft-com:office:spreadsheet">
 <DocumentProperties xmlns="urn:schemas-microsoft-com:office:office">
  <Author>Bruce Sutherland</Author>
  <LastAuthor>Bruce</LastAuthor>
  <Created>2014-06-13T06:29:44Z</Created>
  <Version>15.00</Version>
 </DocumentProperties>
 <Styles>
  <Style ss:ID="Default" ss:Name="Normal">
   <Alignment ss:Vertical="Bottom"/>
   <Borders/>
   <Font/>
   <Interior/>
   <NumberFormat/>
   <Protection/>
  </Style>
 </Styles>
 <Worksheet ss:Name="Sheet1">
  <Table ss:ExpandedColumnCount="3" ss:ExpandedRowCount="4"
   x:FullColumns="1" x:FullRows="1" ss:DefaultRowHeight="15">
   <Row ss:Index="2">
    <Cell ss:StyleID="Default"><Data ss:Type="String">0</Data></Cell>
    <Cell><Data ss:Type="String">Color</Data></Cell>
    <Cell><Data ss:Type="String">Colour</Data></Cell>
   </Row>
   <Row>
    <Cell ss:StyleID="Default"><Data ss:Type="String">1</Data></Cell>
    <Cell><Data ss:Type="String">Flavor</Data></Cell>
    <Cell><Data ss:Type="String">Flavour</Data></Cell>
   </Row>
  </Table>
 </Worksheet>
</Workbook>
清单 3-14
XML 电子表格文件
```

您可能从该文件清单中看出，我们的解析代码需要忽略大量数据。从文档根节点开始，我们将通过 Workbook 节点，然后依次通过 Worksheet、Table、Row、Cell，最后是 Data 节点来访问字符串数据。

注意：这种 XML 数据格式非常冗长，且包含大量不必要的数据。更好的做法是使用 Excel 的 Visual Basic for Applications 宏支持编写自己的轻量级导出器，但该主题超出了本书的范围。

清单 3-15 涵盖了使用 RapidXML 加载字符串数据所需的代码。

```cpp
Manager::Manager()
{
ifstream xmlStringFile{ "strings.xml"s };
xmlStringFile.seekg(0, ios::end);
uint32_t size{ static_cast(xmlStringFile.tellg()) + 1 };
char* buffer{ new char[size]{} };
xmlStringFile.seekg(0, ios::beg);
xmlStringFile.read(buffer, size);
xmlStringFile.close();
rapidxml::xml_document document;
document.parse(buffer);
rapidxml::xml_node* workbook{ document.first_node("Workbook") };
if (workbook != nullptr)
{
rapidxml::xml_node* worksheet{ workbook->first_node("Worksheet") };
if (worksheet != nullptr)
{
rapidxml::xml_node* table{ worksheet->first_node("Table") };
if (table != nullptr)
{
rapidxml::xml_node* row{ table->first_node("Row") };
while (row != nullptr)
{
uint32_t stringId{ UINT32_MAX };
rapidxml::xml_node* cell{ row->first_node("Cell") };
if (cell != nullptr)
{
rapidxml::xml_node* data{ cell->first_node("Data") };
if (data != nullptr)
{
stringId = static_cast(atoi(data->value()));
}
}
if (stringId != UINT32_MAX)
{
uint32_t languageIndex{ 0 };
cell = cell->next_sibling("Cell");
while (cell != nullptr)
{
rapidxml::xml_node* data = cell->first_node("Data");
if (data != nullptr)
{
m_StringPacks[languageIndex++][stringId] = data->value();
}
cell = cell->next_sibling("Cell");
}
}
row = row->next_sibling("Row");
}
}
}
}
清单 3-15
使用 RapidXML 加载字符串
```

此清单包含大量内容，因此我们将逐节分解。第一步涉及使用以下代码将 XML 文件的全部内容加载到内存中：

```cpp
ifstream xmlStringFile{ "strings.xml"s };
xmlStringFile.seekg(0, ios::end);
uint32_t size{ static_cast(xmlStringFile.tellg()) + 1 };
char* buffer{ new char[size]{} };
xmlStringFile.seekg(0, ios::beg);
xmlStringFile.read(buffer, size);
xmlStringFile.close();
```

您需要将整个文件存储在以空字符结尾的内存缓冲区中，这就是为什么使用 `ifstream` 打开文件，然后使用 `seekg` 移动到流末尾的原因。到达末尾后，可以使用 `tellg` 方法计算出文件的大小。在 `tellg` 返回的值上加 1，以确保分配足够的内存来容纳空终止字符，这是 RapidXML 的要求。使用动态内存分配在内存中创建缓冲区，并使用 `memset` 将整个缓冲区清零。在使用 `read` 将文件全部内容读入分配的缓冲区之前，使用 `seekg` 方法将文件流位置移动到文件开头。最后一步是在代码完成文件操作后立即关闭文件流。

以下两行负责根据文件内容初始化 XML 数据结构：

```cpp
rapidxml::xml_document document;
document.parse(buffer);
```

此代码创建一个包含 `parse` 方法的 XML 文档对象。作为模板参数传递的 0 可用于在解析器上设置不同的标志，但此示例不需要任何这些标志。现在，代码已创建 XML 文档的解析表示形式，可以开始访问其包含的节点。接下来的几行检索指向 Workbook、Worksheet、Table 和 Row 节点的指针：

```cpp
rapidxml::xml_node* workbook{ document.first_node("Workbook") };
if (workbook != nullptr)
{
rapidxml::xml_node* worksheet{ workbook->first_node("Worksheet") };
if (worksheet != nullptr)
{
rapidxml::xml_node* table{ worksheet->first_node("Table") };
if (table != nullptr)
{
rapidxml::xml_node* row{ table->first_node("Row") };
while (row != nullptr)
{
```

这些行都很直接。在简单的 Excel XML 文档中，只有一个 Workbook、Worksheet 和 Table；因此，我们可以简单地要求每个节点返回其具有该名称的第一个子节点。一旦代码到达行元素，就会有一个 `while` 循环。这将允许我们遍历电子表格中的每一行，并将字符串加载到相应的映射中。整个行 `while` 循环如下：

```cpp
rapidxml::xml_node* row{ table->first_node("Row") };
while (row != nullptr)
{
uint32_t stringId{ UINT32_MAX };
rapidxml::xml_node* cell{ row->first_node("Cell") };
if (cell != nullptr)
{
rapidxml::xml_node* data{ cell->first_node("Data") };
if (data != nullptr)
{
stringId = static_cast(atoi(data->value()));
}
}
if (stringId != UINT32_MAX)
{
uint32_t languageIndex{ 0 };
cell = cell->next_sibling("Cell");
while (cell != nullptr)
{
rapidxml::xml_node* data = cell->first_node("Data");
if (data != nullptr)
{
m_StringPacks[languageIndex++][stringId] = data->value();
}
cell = cell->next_sibling("Cell");
}
}
row = row->next_sibling("Row");
}
```

`while` 循环首先从第一个 Cell 和 Data 节点获取 `stringId`。使用 `atoi` 函数将 C 风格字符串转换为整数，该整数必须强制转换为 `unsigned int`。随后的 `if` 检查是否获得了有效的字符串 ID；如果是，则代码进入另一个 `while` 循环。此循环从后续的 Cell 和 Data 节点中获取每个字符串，并将它们放入正确的映射中。它通过将语言索引初始设置为 0，并在每个字符串输入后对索引进行后置递增来实现这一点。这再次要求本地化字符串按正确顺序输入到电子表格中。

这就是从 XML 文件加载字符串数据所需的全部内容。您应该能够想出更好的方法来生成这些文件，而不会消耗如此多的数据。您也可能会遇到所有文本加载后消耗过多系统 RAM 的情况。此时，您应该考虑将每种语言拆分为单独的文件，并且仅在需要时加载这些语言。用户不太可能需要您选择支持的每一种翻译语言。

## 配方 3-5：将运行时数据插入字符串

### 问题

有时，您需要将运行时数据（例如数字或用户名）输入到字符串中。虽然 C++ 支持用于格式化 C 风格字符串的旧式 C 函数，但这些函数不适用于 STL 的 `string` 类。

### 解决方案

Boost 库为 C++ 提供了广泛的库支持，其中包括用于格式化 STL 字符串中保存的数据的方法和函数。

### 工作原理

首先，你需要在电子表格中添加一个新行，数据如下：`2, %1% %2%, %2% %1%`。每个逗号后的元素应放入新的单元格中。清单 3-16 更新了主函数以使用这个新字符串。

```cpp
#include
#include "LocalizationManager.h"
#include "boost/format.hpp"
using namespace std;
int main()
{
Localization::Manager localizationManager;
std::string color{ localizationManager.GetString(Localization::STRING_COLOR) };
std::cout > firstName;
std::cout > surname;
localizationManager.SetLanguage(Localization::Languages::EN_US);
std::string formattedName{ localizationManager.GetString(Localization::STRING_NAME) };
formattedName = str( boost::format(formattedName) % firstName % surname );
std::cout << "You said your name is: " << formattedName << std::endl;
localizationManager.SetLanguage(Localization::Languages::EN_GB);
formattedName = localizationManager.GetString(Localization::STRING_NAME);
formattedName = str(boost::format(formattedName) % firstName % surname);
std::cout << "You said your name is: " << formattedName << std::endl;
return 0;
}
清单 3-16
使用 boost::format
```

你可以看到，清单 3-16 中对 `main` 的补充要求用户输入自己的姓名。调用 `cin` 会暂停程序执行，直到用户输入名字和姓氏。程序存储用户姓名后，会将语言切换为 EN_US，并从本地化管理器获取字符串。下一行使用 `boost::format` 函数将字符串中的符号替换为 `firstName` 和 `surname` 的值。我们的新字符串包含符号 `%1%` 和 `%2%`，用于决定哪些变量被替换到字符串中。调用 `format` 后跟一个 `%` 运算符，然后是 `firstName` 字符串。由于 `firstName` 是传递给 `%` 运算符的第一个参数，它将替换字符串中的 `%1%`。类似地，`surname` 将用于替换 `%2%`，因为它是通过 `%` 传递的第二个参数。

这一切之所以有效，是因为 `format` 函数设置了一个对象，该对象从 `format` 函数返回。然后，这个对象被传递给它的 `%` 运算符，该运算符将值存储在 `firstName` 中。第一次调用运算符 `%` 会返回一个对 Boost `format` 对象的引用，该引用被传递给第二次调用运算符 `%`。源字符串中的符号实际上直到 `format` 对象被传递给 `str` 函数时才被解析。Boost 在全局命名空间中声明了 `str` 函数；因此，它不需要命名空间作用域运算符。`str` 方法接受 `format` 对象，并构造一个新的 `string`，将参数替换到适当的位置。当你在电子表格中输入源字符串时，EN_GB 字符串中的名称顺序是交换的。你可以在图 3-7 中看到代码的结果。

![../images/326982_2_En_3_Chapter/326982_2_En_3_Fig7_HTML.jpg](img/326982_2_En_3_Fig7_HTML.jpg)

**图 3-7**  
`boost::format` 的输出

你可以使用 `boost::format` 将各种数据替换到字符串中。不幸的是，Boost 并不遵循标准 C `printf` 函数的相同约定；因此，你需要使用与标准 C 程序不同的字符串。Boost 提供的格式化选项的完整列表可以在 [`www.boost.org/doc/libs/1_55_0/libs/format/doc/format.html`](http://www.boost.org/doc/libs/1_55_0/libs/format/doc/format.html) 找到。

在你的程序中包含 `boost/format.hpp` 头文件所需的 makefile 相对简单。你可以在清单 3-17 中看到它。

```makefile
main: main.cpp LocalizationManager.cpp
clang++ -g -std=c++1y -Iboost_1_55_0 main.cpp LocalizationManager.cpp -o main
清单 3-17
包含 Boost 库
```

从这个 makefile 中可以看出，我们使用的是 Boost 库的 1.55 版本，并且该文件与 makefile 放在同一个文件夹中。包含 Boost 头文件的约定是在 include 指令中命名 boost 文件夹；因此，`clang++` 命令中的 `-I` 开关只是告诉编译器在 `boost_1_55_0` 文件夹内查找。boost 文件夹位于此文件夹内。

## 4. 处理数字

计算机的设计和制造就是为了处理数字。你编写的程序将利用计算机的计算能力为用户提供体验，这完全取决于你理解和利用 C++ 提供的工具来操作数字的能力。C++ 支持不同类型的数字。这种支持包括整数和实数，以及多种不同的存储和表示方式。

C++ 的整数类型将用于存储整数，浮点类型将用于存储带小数点的实数。在 C++ 中使用每种数字类型时，需要考虑不同的权衡和因素，本章将向你介绍每种类型适用的不同挑战和场景。你还会看到一种较旧的技术，称为定点算术，它可以使用整数类型来近似浮点类型。

## 配方 4-1：在 C++ 中使用整数类型

### 问题

你需要在程序中表示整数，但不确定不同整数类型的限制和能力。

### 解决方案

了解 C++ 支持的不同整数类型，将使你能够为手头的任务使用正确的类型。

### 工作原理

#### 使用 `int` 类型

C++ 精确地表示了现代处理器所支持的不同整数类型。所有整数类型的行为方式完全相同；然而，它们所能容纳的数据量可能不同。清单 4-1 展示了如何在 C++ 中定义一个整数变量。

```cpp
int main()
{
int wholeNumber= 64;
return 0;
}
清单 4-1
定义一个整数
```

如你所见，在 C++ 中，整数是使用 `int` 类型定义的。C++ 中的 `int` 类型可以与标准算术运算符一起使用，这些运算符允许你进行加、减、乘、除和取模（整数除法的余数）运算。清单 4-2 使用这些运算符来初始化额外的整数变量。

```cpp
#include
using namespace std;
int main()
{
int wholeNumber1 = 64;
cout << "wholeNumber1 equals " << wholeNumber1 << endl;
int wholeNumber2 = ( wholeNumber1 + 32 );
cout << "wholeNumber2 equals " << wholeNumber2 << endl;
int wholeNumber3 = ( wholeNumber2 - wholeNumber1 );
cout << "wholeNumber3 equals " << wholeNumber3 << endl;
int wholeNumber4 = ( wholeNumber2 * wholeNumber1 );
cout << "wholeNumber4 equals " << wholeNumber4 << endl;
int wholeNumber5 = ( wholeNumber4 / wholeNumber1 );
cout << "wholeNumber5 equals " << wholeNumber5 << endl;
int wholeNumber6 = ( wholeNumber4 % wholeNumber1 );
cout << "wholeNumber6 equals " << wholeNumber6 << endl;
return 0;
}
清单 4-2
使用运算符初始化整数
```

清单 4-2 中的代码包含使用运算符来初始化额外整数的行。这些运算符有多种使用方式。你可以看到，运算符两侧可以是像 32 这样的字面值，也可以是其他变量。图 4-1 显示了该程序的输出。

![../images/326982_2_En_4_Chapter/326982_2_En_4_Fig1_HTML.jpg](img/326982_2_En_4_Fig1_HTML.jpg)

**图 4-1**  
运行清单 4-2 中代码的输出

清单 4-2 的输出如图 4-1 所示。以下列表解释了输出中显示的值是如何赋给每个变量的：

* 变量 `wholeNumber1` 被初始化为值 64，因此输出为 64。
* 字面值 32 被加到 `wholeNumber1` 的值上，并存储在 `wholeNumber2` 中；因此，输出为 96。
* 下一行输出 32，因为代码从 `wholeNumber1` 中减去了 `wholeNumber2`。这样做的效果是，我们成功地将初始化 `wholeNumber2` 时的字面值存储到了变量 `wholeNumber3` 中。
* `wholeNumber4` 的值输出为 6144，这是 64∗96 的结果。
* 程序打印出 `wholeNumber5` 的值为 96，因为它是 6144 除以 64 的结果，即 `wholeNumber4` 的值除以 `wholeNumber1` 的值。
* `wholeNumber6` 的值输出为 32。取模运算符返回除法运算的余数。在此例中，96/64 的余数是 32；因此，取模运算符返回了 32。

#### 使用不同类型的整数

C++ 编程语言支持不同类型的整数。表 4-1 展示了不同的整数类型及其属性。

**表 4-1**  
C++ 整数类型

| 类型名称 | 字节数 | 最小值 | 最大值 |
| --- | --- | --- | --- |
| `char` | 1 | -128 | 127 |
| `short` | 2 | -32,768 | 32,767 |
| `int` | 4 | -2,147,483,648 | 2,147,483,647 |
| `long` | 4 | -2,147,483,648 | 2,147,483,647 |
| `long long` | 8 | -9,223,372,036,854,775,808 | 9,223,372,036,854,775,807 |

表 4-1 列出了 C++ 提供的用于处理整数的五种主要类型。C++ 存在的问题是，这些类型并不总能保证具有表 4-1 中所示的字节数。这是因为 C++ 标准将字节数的决定权留给了平台。这种情况并不完全是 C++ 的错。处理器制造商可能会选择使用不同数量的字节来表示整数，因此，根据标准，这些平台的编译器编写者可以自由地更改类型以适应其处理器。不过，你可以通过使用 `cinttypes` 头文件来编写保证整数字节数的代码。表 4-2 显示了通过 `cinttypes` 可用的不同整数类型。

**表 4-2**  
*cinttypes* 整数类型

| 类型名称 | 字节数 | 最小值 | 最大值 |
| --- | --- | --- | --- |
| `int8_t` | 1 | -128 | 127 |
| `int16_t` | 2 | -32,768 | 32,767 |
| `int32_t` | 4 | -2,147,483,648 | 2,147,483,647 |
| `int64_t` | 8 | -9,223,372,036,854,775,808 | 9,223,372,036,854,775,807 |

`cinttypes` 提供的类型包含了它们所表示的位数。鉴于一个字节有 8 位，你可以从表 4-2 中的类型和字节数看出这种关系。清单 4-3 使用了与清单 4-2 相同的运算符，但已更新为使用 `int32_t` 类型代替 `int`。

```cpp
#include
#include
using namespace std;
int main()
{
int32_t whole32BitNumber1{ 64 };
cout << "whole32BitNumber1 equals " << whole32BitNumber1 << endl;
int32_t whole32BitNumber2{ whole32BitNumber1 + 32 };
cout << "whole32BitNumber2 equals " << whole32BitNumber2 << endl;
int32_t whole32BitNumber3{ whole32BitNumber2 - whole32BitNumber1 };
cout << "whole32BitNumber3 equals " << whole32BitNumber3 << endl;
int32_t whole32BitNumber4{ whole32BitNumber2 * whole32BitNumber1 };
cout << "whole32BitNumber4 equals " << whole32BitNumber4 << endl;
int32_t whole32BitNumber5{ whole32BitNumber4 / whole32BitNumber1 };
cout << "whole32BitNumber5 equals " << whole32BitNumber5 << endl;
int whole32BitNumber6{ whole32BitNumber2 % whole32BitNumber1 };
cout << "whole32BitNumber6 equals " << whole32BitNumber6 << endl;
return 0;
}
清单 4-3
将 `int32_t` 类型与运算符一起使用
```

此代码产生的输出与图 4-1 类似，如图 4-2 所示。

![../images/326982_2_En_4_Chapter/326982_2_En_4_Fig2_HTML.jpg](img/326982_2_En_4_Fig2_HTML.jpg)

**图 4-2**  
使用 `int32_t` 和清单 4-3 中代码时的输出

### 使用无符号整数

表 4-1 和 4-2 中列出的类型都有对应的无符号版本。使用类型的无符号版本意味着你将无法再表示负数；但是，在相同的字节数下，你可以表示范围更大的正数。你可以在表 4-3 中看到 C++ 标准无符号类型。

#### C++ 内置的无符号类型

**表 4-3**

| 类型名称 | 字节数 | 最小值 | 最大值 |
| --- | --- | --- | --- |
| `unsigned char` | 1 | 0 | 255 |
| `unsigned short` | 2 | 0 | 65,535 |
| `unsigned int` | 4 | 0 | 4,294,967,295 |
| `unsigned long` | 4 | 0 | 4,294,967,295 |
| `unsigned long long` | 8 | 0 | 18,446,744,073,709,551,615 |

无符号类型存储的数值范围与其有符号对应类型相同。`signed char` 和 `unsigned char` 都能存储 256 个唯一值。`signed char` 存储 -128 到 127 的值，而 `unsigned` 版本存储 0 到 255 这 256 个值。内置的无符号类型与有符号类型存在相同的问题：它们在不同平台上可能不代表相同的字节数。C++ 的 `cinttypes` 头文件提供了能保证其大小的无符号类型。表 4-4 记录了这些类型。

#### cinttypes 头文件的无符号整数类型

**表 4-4**

| 类型名称 | 字节数 | 最小值 | 最大值 |
| --- | --- | --- | --- |
| `uint8_t` | 1 | 0 | 255 |
| `uint16_t` | 2 | 0 | 65,535 |
| `uint32_t` | 4 | 0 | 4,294,967,295 |
| `uint64_t` | 8 | 0 | 18,446,744,073,709,551,615 |

既然你已经在本章开头看到了表示整数的标准方法，以及一种通过 `cinttypes` 处理不同处理器以确保标准字节大小的方法，本章的其余部分将不再实现 `cinttypes`，而是专注于实现数据类型的标准方法。根据你的需求，这两种方法都是合适的。

### 配方 4-2. 使用关系运算符进行决策

#### 问题

你正在编写一个程序，并且必须根据两个值比较的结果做出决策。

#### 解决方案

C++ 提供了关系运算符，这些运算符根据正在计算的比较结果返回 `true` 或 `false`。

#### 工作原理

C++ 提供了四个主要的关系运算符。它们是：

*   等于运算符
*   不等于运算符
*   大于运算符
*   小于运算符

这些运算符允许你快速比较两个值，并确定结果是 `true` 还是 `false`。`true` 或 `false` 比较的结果可以存储在 C++ 提供的 `bool` 类型中。`bool` 只能表示 `true` 或 `false`。

##### 等于运算符

清单 4-4 展示了等于运算符的使用。

```
#include <iostream>
using namespace std;

int main()
{
    int equal1 = 10;
    int equal2 = 10;
    bool isEqual = equal1 == equal2;
    cout << "这些数字相等吗？ " << isEqual << endl;

    int notEqual1 = 10;
    int notEqual2 = 100;
    bool isNotEqual = notEqual1 == notEqual2;
    cout << "这些数字相等吗？ " << isNotEqual << endl;

    return 0;
}
```

**清单 4-4** C++ 等于运算符

清单 4-4 中的代码生成的输出如图 4-3 所示。

![关系等于运算符的输出](../images/326982_2_En_4_Chapter/326982_2_En_4_Fig3_HTML.jpg)

**图 4-3** 关系等于运算符的输出

当运算符两侧的值相同时，等于运算符会将 `bool` 变量的值设置为 `true`（在输出中用 1 表示）。清单 4-4 中比较 `equal1` 和 `equal2` 时就是这种情况。当两侧的值不同时，例如代码比较 `notEqual1` 和 `notEqual2` 时，运算符的结果为 `false`。就相等性而言，0 表示 `false`，任何正整数（通常为 1）表示 `true`。

##### 不等于运算符

不等于运算符用于判断数字是否不相等。清单 4-5 展示了不等于运算符的使用。

```
#include <iostream>
using namespace std;

int main()
{
    int equal1 =  10;
    int equal2 = 10;
    bool isEqual = equal1 != equal2;
    cout << "这些数字不相等吗？ " << isEqual << endl;

    int notEqual1 = 10;
    int notEqual2 = 100;
    bool isNotEqual = notEqual1 != notEqual2;
    cout << "这些数字不相等吗？ " << isNotEqual << endl;

    return 0;
}
```

**清单 4-5** 不等于运算符

清单 4-5 生成的输出如图 4-4 所示。

![清单 4-5 的输出，展示了不等于运算符的结果](../images/326982_2_En_4_Chapter/326982_2_En_4_Fig4_HTML.jpg)

**图 4-4** 清单 4-5 的输出，展示了不等于运算符的结果

从清单 4-5 和图 4-4 可以看出，当值不相等时，不等于运算符返回 `true`；当值相等时，返回 `false`。

##### 大于运算符

大于运算符可以告诉你左边的数字是否大于右边的数字。清单 4-6 展示了它的实际应用。

```
#include <iostream>
using namespace std;

int main()
{
    int greaterThan1 = 10;
    int greaterThan2 = 1;
    bool isGreaterThan = greaterThan1 > greaterThan2;
    cout << "左边的数大于右边的数吗？ " << isGreaterThan << endl;

    int notGreaterThan1 = 1;
    int notGreaterThan2 = 10;
    bool isNotGreaterThan = notGreaterThan1 > notGreaterThan2;
    cout << "左边的数大于右边的数吗？ " << isNotGreaterThan << endl;

    return 0;
}
```

**清单 4-6** 大于运算符

大于运算符将 `bool` 的值设置为 `true` 或 `false`。当左边的数字大于右边的数字时，结果为 `true`；当右边的数字大于左边的数字时，结果为 `false`。图 4-5 显示了清单 4-6 生成的输出。

![清单 4-6 生成的输出](../images/326982_2_En_4_Chapter/326982_2_En_4_Fig5_HTML.jpg)

**图 4-5** 清单 4-6 生成的输出

##### 小于运算符

小于运算符产生与大于运算符相反的结果。当左边的数字小于右边的数字时，小于运算符返回 `true`。清单 4-7 展示了该运算符的使用。

```
#include <iostream>
using namespace std;

int main()
{
    int lessThan1 = 1;
    int lessThan2 = 10;
    bool isLessThan = lessThan1 < lessThan2;
    cout << "左边的数小于右边的数吗？ " << isLessThan << endl;

    int notLessThan1 = 100;
    int notLessThan2 = 10;
    bool isNotLessThan = notLessThan1 < notLessThan2;
    cout << "左边的数小于右边的数吗？ " << isNotLessThan << endl;

    return 0;
}
```

**清单 4-7** 小于运算符

图 4-6 显示了执行清单 4-7 中代码时的结果。

![在清单 4-7 中使用小于运算符时生成的输出](../images/326982_2_En_4_Chapter/326982_2_En_4_Fig6_HTML.jpg)

**图 4-6** 在清单 4-7 中使用小于运算符时生成的输出

### 配方 4-3. 使用逻辑运算符进行链式决策

#### 问题

有时你的代码需要满足多个条件才能将布尔值设置为 `true`。

#### 解决方案

C++ 提供了允许链式关系语句的逻辑运算符。

#### 工作原理

C++ 提供了两个允许链式多个关系语句的逻辑运算符。它们是：

*   `&&`（AND）运算符
*   `||`（OR）运算符

##### && 运算符

当你需要判断两个不同的关系运算结果是否都为真时，可以使用 `&&` 运算符。清单 4-8 展示了 `&&` 运算符的用法。

```
#include <iostream>
using namespace std;

int main()
{
    bool isTrue { (10 == 10) && (12 == 12) };
    cout << "True? " << isTrue << endl;

    bool isFalse = isTrue && (1 == 2);
    cout << "True? " << isFalse << endl;

    return 0;
}
```

**清单 4-8** 逻辑 `&&` 运算符

`isTrue` 的值被设为 `true`，因为两个关系运算的结果都为真。`isFalse` 的值被设为 `false`，因为两个关系语句的结果并非都为真。这些运算的输出结果如图 4-7 所示。

![清单 4-8 生成的逻辑 && 运算符输出](../images/326982_2_En_4_Chapter/326982_2_En_4_Fig7_HTML.jpg)

**图 4-7** 清单 4-8 生成的逻辑 `&&` 运算符输出

##### 逻辑 || 运算符

逻辑 `||` 运算符（逻辑或）用于判断两个语句中是否有一个或两个都为真。清单 4-9 包含测试 `||` 运算符结果的代码。

```
#include <iostream>
using namespace std;

int main()
{
    bool isTrue { (1 == 1) || (0 == 1) };
    cout << "True? " << isTrue << endl;

    isTrue = (0 == 1) || (1 == 1);
    cout << "True? " << isTrue << endl;

    isTrue = (1 == 1) || (1 == 1);
    cout << "True? " << isTrue << endl;

    isTrue = (0 == 1) || (1 == 0);
    cout << "True? " << isTrue << endl;

    return 0;
}
```

**清单 4-9** 逻辑 `||` 运算符

这段代码生成的输出结果如图 4-8 所示。

![使用逻辑 || 运算符时生成的输出](../images/326982_2_En_4_Chapter/326982_2_En_4_Fig8_HTML.jpg)

**图 4-8** 使用逻辑 `||` 运算符时生成的输出

清单 4-9 证明，只要其中一个或两个关系运算结果为真，逻辑 `||` 运算符就会返回 `true`。当两个结果都为假时，`||` 运算符也会返回 `false`。

**注意**：使用逻辑运算符时，有一种常用的优化方法称为“短路求值”。一旦运算符的条件得到满足，执行就会终止。这意味着，对于 `||` 运算符，如果第一个条件为真，则不会计算第二个条件；对于 `&&` 运算符，如果第一个条件为假，则不会计算第二个条件。在右侧语句中调用那些除返回布尔值外还有副作用的函数时，需要警惕这一点——例如在代码片段 `if (x < 12) && (z = 13)` 中，由于短路求值，如果 `x` 不小于 12，`z` 将永远不会被设为 13。如果无论逻辑结果如何都需要计算两侧，请改用二进制逻辑运算符。

### 配方 4-4. 使用十六进制值

#### 问题

你正在处理包含十六进制值的代码，需要理解它们的工作原理。

#### 解决方案

C++ 允许在代码中使用十六进制值（基数为 16），程序员在编写数字的二进制表示形式时通常会使用十六进制值。

#### 工作原理

计算机处理器使用二进制表示法在内存中存储数字，并使用二进制指令来测试和修改这些值。由于其底层特性，C++ 提供了位运算符，可以像处理器一样直接操作变量中的位。一个信息位可以是 1 或 0。我们可以通过使用位链来构造更大的数字。单个位可以表示数字 1 或 0。然而，两个位可以表示 0、1、2 或 3。这是因为两个位可以表示四种唯一的信号：00、01、10 和 11。C++ 的 `int8_t` 数据类型由 8 个位组成。表 4-5 中的数据展示了这些不同的位是如何用数值表示的。

**表 4-5** 一个 8 位变量中各个位的数值

| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 |

一个存储了表 4-4 所示值的 `uint8_t` 变量将包含数字 137。根据上表，只需将表中“开启”或下方有“1”的数值相加，即可得到 137。实际上，一个 8 位变量可以存储 256 个独立的值。你可以通过计算 2 的位数次幂来得出一个变量可以存储的值的数量，即 2⁸ 等于 256。

**注意**：负数在带符号类型中使用与无符号类型相同数量的位来表示。在表 4-5 中，一个带符号值会失去 128 这个位置，使其成为一个符号位。你可以使用一个数的 **二进制补码** 将其从正数转换为负数。为此，你需要翻转所有位然后加 1。对于一个两位的数字 1，其二进制表示为 01。要得到其二进制补码（即负数），首先将位翻转为 10，然后加 1，得到 11。对于一个 8 位值，过程相同。00000001 变为 11111110，加 1 后得到 11111111。无论变量有多少位，-1 在二进制补码中总是表示为所有位都置 1；这是一个值得记住的有用事实。

在处理 16 位、32 位和 64 位数字时，完整地写出所有位很快就会变得难以管理。程序员倾向于使用 **十六进制** 格式来编写二进制表示。十六进制数字由值 0–9 以及 A、B、C、D、E、F 表示。值 A–F 代表数字 10–15。表示 16 个十六进制值需要 4 个位；因此，我们现在可以使用十六进制数 `0x89` 来表示表 4-5 中的位模式，其中 9 代表低 4 位（8+1 等于 9），而 8 代表高 4 位。

代码清单 4-10 展示了如何在代码中使用十六进制字面量，并使用 `cout` 将它们打印到控制台。

```
#include <iostream>
using namespace std;

int main(int argc, char* argv[])
{
    uint32_t hexValue{ 0x89 };
    cout << "Decimal: " << hexValue << endl;
    cout << hex << "Hexadecimal: " << hexValue << endl;
    cout << showbase << hex << "Hexadecimal (with base): " << hexValue << endl;
    return 0;
}
```

**代码清单 4-10** 使用十六进制字面量

C++ 中的十六进制字面量以 `0x` 开头。这告诉编译器你希望它将数字解释为十六进制而非十进制。八进制（基数为 8）的值以 `0` 开头。图 4-9 展示了在代码清单 4-10 中与 `cout` 一起使用的不同输出标志的效果。

![打印十六进制值](../images/326982_2_En_4_Chapter/326982_2_En_4_Fig9_HTML.jpg)

**图 4-9** 打印十六进制值

默认情况下，`cout` 流打印整数变量的十进制表示。你必须向 `cout` 传递标志来改变此行为。`hex` 标志通知 `cout` 它应该以十六进制打印数字；然而，这并不会自动添加 `0x` 前缀。如果你希望输出中包含十六进制数的基数（通常你会希望如此，以免其他用户将值误读为十进制数 89 而不是 137），你可以使用 `showbase` 标志，这将使 `cout` 为你的十六进制值添加 `0x`。

代码清单 4-10 将值 `0x89` 存储在一个 32 位整数类型中，但其表示仍然只包含一个 8 位值。其他 6 位隐式为 0。137 的正确 32 位表示实际上是 `0x00000089`。

**注意**：虽然省略隐含的 0 是可以接受的，但当意图表示一个 32 位数字时，打印出全部八个十六进制值也是一种常见做法。这在表示负数（如 -1）时更为重要。当使用 `int32_t` 时，`0xF` 可能代表 16 或 `0x0000000F`，而 -1 则是 `0xFFFFFFFF`。使用十六进制值时，请确保你设置的是真正想要的值。

### 配方 4-5：使用二进制运算符进行位操作

#### 问题

你正在开发一个应用程序，希望将数据打包成尽可能小的格式。

#### 解决方案

你可以使用位运算符来设置和测试变量上的单个位。

#### 工作原理

C++ 提供了以下位运算符：

*   `&`（按位与）运算符
*   `|`（按位或）运算符
*   `^`（异或）运算符
*   `<<`（左移）运算符
*   `>>`（右移）运算符
*   `~`（按位取反）运算符

## `&`（按位与）运算符

按位与运算符返回一个值，该值包含在运算符左侧和右侧都置位的所有位。代码清单 4-11 展示了其实际应用的一个示例。

```cpp
#include 
using namespace std;
int main(int argc, char* argv[])
{
uint32_t bits{ 0x00011000 };
cout << showbase << hex;
cout << "Result of 0x00011000 & 0x00011000: "  << (bits & bits) << endl;
cout << "Result of 0x00011000 & 0x11100111: "  << (bits & ~bits) << endl;
return 0;
}
// 代码清单 4-11
// `&` 运算符
```

代码清单 4-11 同时使用了 `&` 和 `~` 运算符。第一次使用 `&` 的结果是值 `0x00011000` 被输出到控制台。第二次使用 `&` 是与 `~` 结合使用的。`~` 运算符翻转所有位；因此，这次使用 `&` 的输出将是 `0`。你可以在图 4-10 中看到这一点。

![../images/326982_2_En_4_Chapter/326982_2_En_4_Fig10_HTML.jpg](img/326982_2_En_4_Fig10_HTML.jpg)

**图 4-10**

**代码清单 4-11 产生的输出**

## |（按位或）运算符

按位或运算符会返回一个值，其中包含运算符左侧和右侧所有已置位的位。无论左侧、右侧还是两侧的位被置位，结果中该位均为 1。只有当运算符左右两侧的位均未置位时，结果中该位才会为 0。清单 4-12 展示了 | 运算符的用法。

```cpp
#include 
using namespace std;
int main(int argc, char* argv[])
{
uint32_t leftBits{ 0x00011000 };
uint32_t rightBits{ 0x00010100 };
cout << showbase << hex;
cout << "Result of 0x00011000 | 0x00010100: " << (leftBits | rightBits) << endl;
cout << "Result of 0x00011000 & 0x11100111: " << (leftBits | ~leftBits) << endl;
return 0;
}
// 清单 4-12
// | 运算符
```

第一次使用 | 的结果是值 0x00011100，第二次使用的结果是 0xFFFFFFFF。你可以在图 4-11 中看到这一点。

![../images/326982_2_En_4_Chapter/326982_2_En_4_Fig11_HTML.jpg](img/326982_2_En_4_Fig11_HTML.jpg)

**图 4-11**

**清单 4-12 生成的输出**

存储在 `leftBits` 和 `rightBits` 中的值共享一个被置为 1 的位位置。还有两个位置，其中一个有置位而另一个没有。结果值中这三个位都会被置位。第二个用法表明，只要位位置在两者之一中被置位，所有位都会被置位。在查看下一个运算符的结果时，这两者之间的区别很重要。

## ^（异或）运算符

该运算符产生的输出与图 4-11 中 | 运算符的输出相比，会有一个位的差异。这是因为异或运算符仅在左侧或右侧的位被置位（但不同时置位）时，才将结果位设为 true；当两侧都置位或都不置位时，结果位为 false。与逻辑或不同，如果两侧都为 true，异或会返回 false；这种或运算只能有一侧为 true。清单 4-12 中的第一个 | 运算符的结果是存储了值 0x00011100。当使用相同的值时，^ 运算符的结果将是存储 0x00001100。清单 4-13 展示了此场景的代码。

```cpp
#include 
using namespace std;
int main(int argc, char* argv[])
{
uint32_t leftBits{ 0x00011000 };
uint32_t rightBits{ 0x00010100 };
cout << showbase << hex;
cout << "Result of 0x00011000 ^ 0x00010100: " << (leftBits ^ rightBits) << endl;
cout << "Result of 0x00011000 ^ 0x11100111: " << (leftBits ^ ~leftBits) << endl;
return 0;
}
// 清单 4-13
// ^ 运算符
```

产生不同输出的证据可以在图 4-12 中看到。

![../images/326982_2_En_4_Chapter/326982_2_En_4_Fig12_HTML.jpg](img/326982_2_En_4_Fig12_HTML.jpg)

**图 4-12**

**清单 4-13 中 ^ 运算符生成的输出**

## `<<` 与 `>>` 运算符

左移和右移运算符是便捷的工具，可让你将较小的数据集打包到更大的变量中。代码清单 4-14 展示了将 `uint32_t` 的低 16 位值移位到高 16 位的代码。

```cpp
#include 
using namespace std;
int main(int argc, char* argv[])
{
const uint32_t maskBits{ 16 };
uint32_t leftShifted{ 0x00001010 << maskBits };
cout << showbase << hex;
cout << "左移后: " << leftShifted << endl;
return 0;
}
// 代码清单 4-14
// 使用 << 运算符
```

这段代码的结果是将值 0x10100000 存储在变量 `leftShifted` 中。这释放了低 16 位，现在你可以用它们来存储另一个 16 位值。代码清单 4-15 使用了 `|=` 和 `&` 运算符来实现这一点。

> **注意**
> 每个按位运算符都有一个赋值变体，可用于如代码清单 4-15 所示的语句中。

```cpp
#include 
using namespace std;
int main(int argc, char* argv[])
{
const uint32_t maskBits{ 16 };
uint32_t leftShifted{ 0x00001010 << maskBits };
cout << showbase << hex;
cout << "左移后: " << leftShifted << endl;
uint32_t lowerMask{ 0x0000FFFF };
leftShifted |= (0x11110110 & lowerMask);
cout << "打包左移后: " << leftShifted << endl;
return 0;
}
// 代码清单 4-15
// 使用掩码将值打包到变量中
```

这段代码现在将两个独立的 16 位值打包到一个 32 位变量中。打包到低 16 位的值，其所有高 16 位都通过 `&` 运算符与掩码值（此处为 0x0000FFFF）配合使用而被屏蔽掉。这确保了 `|=` 运算符不会改变高 16 位的值，因为进行 OR 运算的值不会设置任何高位。你可以在图 4-13 中看到这一点。

![../images/326982_2_En_4_Chapter/326982_2_En_4_Fig13_HTML.jpg](img/326982_2_En_4_Fig13_HTML.jpg)

**图 4-13**

**使用按位运算符将值掩码到整数中的结果**

图 4-13 中输出的最后两行是解除变量低位和高位部分掩码的操作结果。你可以在代码清单 4-16 中看到如何实现这一点。

```cpp
#include 
using namespace std;
int main(int argc, char* argv[])
{
const uint32_t maskBits{ 16 };
uint32_t leftShifted{ 0x00001010 << maskBits };
uint32_t lowerMask{ 0x0000FFFF };
leftShifted |= (0x11110110 & lowerMask);
cout << "打包左移后: " << leftShifted << endl;
uint32_t lowerValue{ leftShifted & lowerMask };
cout << "低位值解除掩码: " << lowerValue << endl;
uint32_t upperValue{ (leftShifted & ~lowerMask) >> maskBits };
cout << "高位值解除掩码: " << upperValue << endl;
return 0;
}
// 代码清单 4-16
// 解除打包数据的掩码
```

代码清单 4-16 中使用了 `&` 运算符和 `>>` 运算符来从打包变量中检索两个不同的值。不幸的是，这段代码存在一个尚未揭示的问题。代码清单 4-17 提供了该问题的一个示例。

```cpp
#include 
using namespace std;
int main(int argc, char* argv[])
{
const uint32_t maskBits{ 16 };
uint32_t narrowingBits{ 0x00008000 << maskBits };
return 0;
}
// 代码清单 4-17
// 移位与窄化转换
```

代码清单 4-17 中的代码将无法编译。你会收到一个错误，提示将发生窄化转换，并且编译器会阻止你构建可执行文件，直到问题代码被修复。这里的问题是，值 `0x00008000` 设置了第 16 位，一旦它被左移 16 位，第 32 位将被设置。这通常会导致该值变为负数。此时，你的工具箱中有两种不同的选项来处理这种情况。

> **注意**
> 某些代码示例没有使用 `=` 运算符来初始化变量，例如 `uint32_t maskBits = 16;` 而是两种方式都在使用，例如代码清单 4-17 中的初始化使用了 C++11 引入的*统一初始化*。统一初始化是使用 `{}` 运算符的初始化形式，如某些示例所示。统一初始化主要的好处是防止前面代码中描述的窄化转换，但两种方法都是 100% 可接受的。

代码清单 4-18 展示了如何使用无符号字面量来告诉编译器该值应为无符号类型。

```cpp
#include 
using namespace std;
int main(int argc, char* argv[])
{
const uint32_t maskBits{ 16 };
uint32_t leftShifted{ 0x00008080u << maskBits };
cout << "左移后: " << leftShifted << endl;
uint32_t lowerMask{ 0x0000FFFF };
uint32_t lowerValue{ leftShifted & lowerMask };
cout << "低位值解除掩码: " << lowerValue << endl;
uint32_t upperValue{ (leftShifted & ~lowerMask) >> maskBits };
cout << "高位值解除掩码: " << upperValue << endl;
return 0;
}
// 代码清单 4-18
// 使用无符号字面量
```

在数字字面量末尾添加 `u` 会使编译器将该字面量评估为无符号值。另一种选择是使用有符号值。然而，这引入了一个新的考量。当右移有符号值时，符号位会被放入从右侧移入的新值中。可能会发生以下情况：
- `0x10100000 >> 16` 变为 `0x00001010`。
- `0x80800000 >> 16` 变为 `0xFFFF8080`。

代码清单 4-19 和图 4-14 展示了证明负号位传播的代码和输出。

```cpp
#include 
using namespace std;
int main(int argc, char* argv[])
{
const uint32_t maskBits{ 16 };
int32_t leftShifted{ 0x00008080 << maskBits };
cout << "左移后: " << leftShifted << endl;
int32_t rightShifted{ leftShifted >> maskBits };
cout << "右移后: " << rightShifted << endl;
uint32_t lowerMask{ 0x0000FFFF };
int32_t lowerValue{ rightShifted & lowerMask };
cout << "解除掩码的右移值: " << (rightShifted & lowerMask) << endl;
return 0;
}
// 代码清单 4-19
// 右移负值
```

你可以看到，在代码清单 4-19 的粗体行中，新代码需要提取高位掩码值。当使用有符号整数时，仅靠移位已不再适用。图 4-14 显示了证明这一点的输出。

![../images/326982_2_En_4_Chapter/326982_2_En_4_Fig14_HTML.jpg](img/326982_2_En_4_Fig14_HTML.jpg)

**图 4-14**

**显示右移后符号位传播的输出**

如你所见，我不得不将变量右移并屏蔽高位，以便从变量的高位部分检索原始值。移位后，该值包含十进制数 -32,640 (`0xFFFF8080`)，但我们期望的值实际上是 32,896 (`0x00008080`)。通过使用 `&` 运算符（`0xFFFF8080 | 0x0000FFFF = 0x00008080`）检索到了 `0x00008080`。

## 方案 4-6. C++20 “飞船”或三路比较运算符

### 问题

你希望在代码中利用飞船运算符，以受益于 C++20 版本的改进。

### 解决方案

你可以使用飞船运算符，让编译器自动生成比较运算符，而不是手动编写代码。

### 工作原理

截至 2019 年，C++20 实现了 Herb Sutter 关于“飞船运算符”（即三路比较运算符）的提案：
- 需要包含 `<compare>` 头文件。
- 并非所有编译器（截至 2019 年底）都支持新版 C++20 标准的所有特性。
- 你可以使用此运算符优化代码。

三路比较运算符（或称“飞船”运算符）是 C++20 的新特性，它提供了一种简化比较操作的方式。要使其正常工作，需要包含 `<compare>` 头文件，并使用支持 C++20 的编译器，例如 MS Visual Studio 19。

该运算符（`<=>`）之所以被称为飞船运算符，是因为它看起来像早期电脑游戏中的老式 ASCII 飞船。它被设计用于类、结构体或函数内部，而不是像你之前看到的其他比较运算符那样作为独立运算符使用。实际上，在幕后，编译器会自动生成你刚刚使用过的所有比较运算符，因此，只要符合你的需求，你的代码将会更加精简。

实现该运算符时，你可以选择多种比较选项：`强排序`、`弱排序`、`偏序`、`强相等`和`弱相等`。前两者都包含全部六个关系运算符（`==`、`!=`、`<`、`>`、`<=`、`>=`）：
- `强排序` – 不允许存在不可比较的值；意味着可替换性；等价的值不可区分；成员常量包括 `less`、`equivalent`、`equal` 和 `greater`。
- `弱排序` – 不允许存在不可比较的值；不意味着可替换性；等价的值可能不可区分；成员常量包括 `less`、`equivalent` 和 `greater`。
- `偏序` – 允许存在不可比较的值；不意味着可替换性；成员常量包括 `less`、`equivalent`、`greater` 和 `unordered`。
- `强相等` – 仅支持相等和不相等比较；没有 `>` 或 `<`，并且意味着可替换性；成员常量包括 `equivalent`、`equal`、`nonequivalent` 和 `nonequal`。
- `弱相等` – 仅支持相等和不相等比较；不意味着可替换性；成员常量只有 `equivalent` 和 `nonequivalent`；等价的值可能可区分。

基于对某些数值的简单评估，代码清单 4-20 将使用弱排序来演示飞船运算符的用法。请使用 Visual Studio 19 或更高版本，并确保在项目属性中将语言设置为“std latest”，而不是 C++17 或更低版本。

```cpp
#include 
#include 
using namespace std;
struct num_value {
    int num;
};
constexpr weak_ordering operator<=>(num_value lhs, num_value rhs)
{
    return lhs.num <=> rhs.num;
}
void compare_them(weak_ordering value)
{
    if (value == 0)
        cout << "两个值相等" << endl;
    if (value < 0)
        cout << "第一个值较小" << endl;
    if (value > 0)
        cout << "第一个值较大" << endl;
}
int main()
{
    num_value x{ 10 }, y{ 20 };
    weak_ordering result = x <=> y;
    compare_them(result);
    return 0;
}
// 代码清单 4-20
// “飞船”运算符的实现
```