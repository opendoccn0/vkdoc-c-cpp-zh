<!--
![](img/978-1-4842-5187-4_CoverFigure.jpg)
ISBN 978-1-4842-5186-7 e-ISBN 978-1-4842-5187-4 [`doi.org/10.1007/978-1-4842-5187-4`](https://doi.org/10.1007/978-1-4842-5187-4) © Will Briggs 2019 本作品受版权保护。出版商保留所有权利，涉及全部或部分材料，特别是翻译权、重印权、插图再利用权、朗诵权、广播权、微缩胶片或其他任何物理形式的复制权，以及信息存储与检索、电子改编、计算机软件或目前已知或未来开发的类似或不同方法的传输权。本书中可能出现商标名称、标识和图像。我们不会在每次出现商标名称、标识或图像时都使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的利益，无意侵犯商标权。本出版物中使用的商品名称、商标、服务标记及类似术语，即使未明确标识，也不应被视为对其是否受专有权利保护的立场表达。尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能存在的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的担保。本书由 `Springer Science+Business Media New York` 在全球图书贸易中发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问 `www.springeronline.com`。`Apress Media, LLC` 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 `Springer Science + Business Media Finance Inc` (`SSBM Finance Inc`)。`SSBM Finance Inc` 是一家特拉华州公司。
*献给我最爱的 C++ 程序员和我的挚爱；*
*献给那个最初激励她在家学习、以免因带娃而抓狂的小家伙；*
*以及那个已经开始编程的男孩。*
-->

# 引言

市面上关于 `C++` 的入门书籍肯定不少。为什么还要再写一本呢？

很高兴你问这个问题。

自从我从 `Pascal` 转向 `C++`（那还是在恐龙漫游地球的年代），我就一直对现有的资源感到失望。我想要一本既古怪又有趣、内容覆盖全面且例子好玩的读物，就像 `Cooper` 和 `Clancy` 合著的经典《哦！`Pascal`！》那样。

是时候再有一本这样的书了。一本即使内容极其准确、覆盖广泛，但读起来让你昏昏欲睡的书，除了让你脖子酸痛之外，什么也给不了你。

当然，另一个原因是为了提倡“懒惰”。

我们都希望自己的项目能更快完成，少一些哀嚎和咬牙切齿。有时人们会说，你必须埋头苦干。也许吧，但我太爱惜自己的鼻子了，舍不得那样做。我宁愿用更省力的方式做事。

但省力的方式不是拖延和磨蹭：而是找到我热爱的事情，并把它做得如此之好，以至于感觉相对毫不费力。是产出足够健壮的代码，以至于当它真的出问题时，能准确地告诉我问题所在，这样我就不必花上一周时间恳求它解释清楚。是编写可以反复使用的代码，只需几小时而不是几天就能适应新的用途。

如果你是初学者，或者尚未学习 `C++` 或其衍生语言（如 `Java` 或 `C#`），那么你将受益于本书；如果你已经熟悉类似 `C++` 的语言，你可以读得快一些。

以下是你可以期待的：
*   愉快的阅读体验。
*   充分的覆盖范围。
*   游戏，即使用 `SDL` 图形库，它能让你快速轻松地让图形程序运行起来。`Python` 和 `Visual Basic` 不应该独占所有视觉享受。^(¹) `SDL` 库将一直使用到第 12 章。之后我们将使用更标准（但视觉上不那么有趣）的 `I/O`，以便我们也能练习更常见的控制台程序。
*   ……以及通过 `SSDL` 库（见下文）轻松入门 `SDL` 的图形魔法。
*   充足的示例，而且它们不会全是关于精算表或如何整理通讯录的。（参见前面的“愉快的阅读体验”。）
*   贯穿全文的防错章节，指出常见或难以追踪的错误——以及如何预防它们。
*   兼容 `g++` 和 `Microsoft Visual Studio`。
*   符合最新标准 `C++17` 及其提供的优秀特性。
*   为 `g++` 程序员提供使用 `g++`、`ddd/gdb` 调试器系统和 `Makefile` 的说明；为 `Visual Studio` 提供使用调试器和项目文件的说明。
*   对“懒惰”的欣赏。
*   一个酷炫的书名。也许我本可以尝试写一本“傻瓜”系列的书，但在看到《生物信息学傻瓜书》之后，我不确定自己是否有那个本事。

## 为什么选择 `SDL`？

制作带有图形和 `WIMP` ^(²) 风格交互的程序，肯定比仅仅输入文本并打印出来要愉快得多。市面上有各种各样的图形库。`SDL`，即 `Simple DirectMedia Layer`，很流行，相对容易学习，可跨平台移植，并且速度足以胜任实际工作，这一点从它在实际发布的游戏中的使用就可见一斑（图 1）。

![../images/477913_1_En_BookFrontmatter_Fig1_HTML.jpg](img/477913_1_En_BookFrontmatter_Fig1_HTML.jpg)

图 1

一个使用 `SDL` 库的 `Freeciv` 游戏。

## 为什么选择 `SSDL`？

……但是，尽管 `SDL` *相对*简单，但它还没有简单到可以在学习 `C++` 的第一天就上手。`SSDL`（*Simple* `SDL`）让你无需了解那些要到第 14 章 ^(³) 才会讲到的知识，就能完成诸如显示图像（第 2 章）甚至打印问候语（第 1 章）等基本操作。它还隐藏了每次编写程序时几乎相同的初始化和清理代码，并使错误处理不那么繁琐。

在读完本书后，你可能希望继续按原样使用 `SSDL`，但如果你决定继续使用 `SDL`，你会发现你已经掌握了其中的大部分内容，几乎不需要重新学习：大多数 `SSDL` 函数名就是在 `SDL` 函数名前面加了一个“`S`”。我们将在第 29 章更深入地探讨如何继续使用 `SDL`。

## 你需要准备的软件

你的编译器，加上各种免费的 `SDL` 库（`SDL2`、`SDL2_Image`、`SDL2_TTF` 和 `SDL2_Mixer`），我的免费 `SSDL` 库，以及（用于第 2 章及任何需要的时候）一个高级图形编辑软件包。我使用的是免费的 `GIMP`，在撰写本文时，可以从 [`www.gimp.org`](http://www.gimp.org) 获取。

`SSDL` 可在 [`www.apress.com/9781484251867`](http://www.apress.com/9781484251867) 获取，我的示例代码也在那里。

在 `Unix` 系统中，你可以选择安装 `GNU Free Fonts` 库，或 `msttcorefonts`（`Microsoft Core Fonts for the Web`）。请查找 `ttf-mscore-fonts` 和 `fonts-freefont-ttf`（`Debian` 和 `Ubuntu` 系统）以及 `gnu-free-fonts-common` 和 `msttcore-fonts-<某物>`（`Red Hat` 和 `Fedora` 系统），请记住系统各有不同，标准会变化，而且 `Unix` 很难搞。但如果你正在使用 `Unix`，你早就知道这一点了。我在示例程序中使用的是 `Microsoft Core Fonts for the Web`。

由于流式音频的困难，通过远程连接进行声音编程可能不太实用。如果使用 `Unix` 模拟器，你可以检查模拟器的音频能力——例如，通过播放视频来测试。

## 如果这是为课程准备的……

《`C++` 程序员轻松学》涵盖了指针、运算符重载、虚函数、模板、异常、`STL`——你在两个学期的 `C++` 课程中可能合理期望的所有内容。

`SSDL` 库确实会占用少量时间，但重点始终是编写优秀的 `C++` 程序，`SSDL` 的存在只是为了增加编程的乐趣。有多少实验或项目能让你因为太有趣而舍不得停下来？虽然并非*所有*问题都能如此，但我确实看到过这种情况发生。

`SDL` 还提供了对事件驱动编程的温和入门介绍。

在前 12 章中，重点强调了算法开发和编程风格，包括早期引入常量。

从第 12 章之后，示例均使用标准 `I/O`，不过 `SDL` 仍然是少数练习的可选项，并在第 21 章以及（简要地）第 26 章中使用。

一个正常的两个学期课程顺序大致应涵盖：
*   第一学期：前 12 章，使用 `SDL`；第 13 章，介绍标准 `I/O`。除了一些例外（`&` 参数、流 `I/O`），这部分看起来很像 `C` 语言，包括变量、表达式、函数、控制结构、数组和流 `I/O`。
*   第二学期：第 14 章至第 22 章，使用标准 `I/O`，涵盖指针、字符数组、类、运算符重载、模板、异常、虚函数、多重继承（简要介绍），以及使用向量和链表对标准模板库的初步体验。

后续章节涵盖了两个学期内容中不易容纳的材料，包括更多标准模板库内容、`C++` 历史、`C` 语言编程，以及一些更冷门的话题。

## 在线帮助

以下是一些可获取更多信息的网站，`URL` 在撰写时有效。

`SDL`：[`www.libsdl.org`](http://www.libsdl.org)；点击“`Wiki`”。你将找到 `SDL` 函数的参考文档。

`SDL` 的辅助库 `SDL_Image`、`SDL_Mixer` 和 `SDL_TTF`：[`www.libsdl.org/projects/SDL_image` /](http://www.libsdl.org/projects/SDL_image/)、[`www.libsdl.org/projects/SDL_mixer/`](http://www.libsdl.org/projects/SDL_mixer/) 和 [`www.libsdl.org/projects/SDL_ttf/`](http://www.libsdl.org/projects/SDL_ttf/)。在每个页面中，点击 `Documentation`。你将找到它们函数的参考文档。如果网站已更改，通过网络搜索库的名称（例如 `SDL_image`）应该能找到。

## 法律声明

`Visual Basic`、`Visual Studio`、`Windows`、`Windows Vista`、`Excel` 和 `Microsoft` 是 `Microsoft Corporation` 的商标。本文中提及的所有其他商标均为其各自所有者的财产。

本书及其作者与 `Microsoft Corporation` 既无关联，也未获得其授权、赞助或批准。

`Microsoft` 产品的截图已获得 `Microsoft` 许可使用。

## 致谢

### 特别感谢

*   `Kim McCabe` 博士，感谢出版建议
*   `Zakaria Kurdi` 博士，感谢出版建议
*   `Apress`
*   `Microsoft`
*   `GIMP`（`GNU` 图像处理程序）的开发者
*   `Pixabay.com` 及其贡献者，尤其是 `David Mark/12019`（第 2 章，海滩）、`Free-Photos`（第 2 章，哈巴狗）、`Andi Caswell/andicaz`（第 6 章，烤饼）、`joakant`（第 11 章，热带鱼）、`Gerhard Janson/Janson_G`（第 12 章，`UFO`）、`13smok`（第 12 章，外星人标志）、`Prawny`（第 12 章，啪嗒声）、`Elliekha`（第 12 章，鬼屋）、`pencil parker`（第 12 章，糖果）和 `Robert Davis/rescueram3`（第 12 章，南瓜照片）
*   `Wikimedia Commons`
*   `OpenClipArt.org` 及其贡献者，尤其是 `Firkin`（第 2 章，火烈鸟）
*   `Flickr`，尤其是 `Speedy McZoom`（第 12 章，杰克灯艺术）
*   `FreeSounds.org` 及其贡献者，尤其是 `Razor5`（第 2 章，电子音乐）、`robbo799`（第 2 章，教堂钟声）、`alqutis`（第 12 章，悬浮车）、`Berviceps`（第 12 章，啪嗒声）、`mistersherlock`（第 12 章，万圣节墓地）、`matypresidente`（第 12 章，水滴）、`Osiruswaltz`（第 12 章，碰撞声）、`mrose6`（第 12 章，回声尖叫）和 `robcro6010`（第 12 章，马戏团主题曲）
*   `Sinister Fonts` 的 `Chad Savage`，感谢狼人月亮字体（第 12 章）
*   `Lazy Foo’ Productions`
*   `StackOverflow.com`
*   `cardgames.io` 的 `Einar Egilsson`，感谢纸牌游戏图片；`Nicu Buculei`（[`http://nicubunu.ro/cards`](http://nicubunu.ro/cards)），感谢纸牌图片；以及“`Nanami Kamimura`”，感谢蒙大拿州图片

### 关于作者与技术审校者

### 关于作者

### 关于技术审校者

脚注 1  2  3