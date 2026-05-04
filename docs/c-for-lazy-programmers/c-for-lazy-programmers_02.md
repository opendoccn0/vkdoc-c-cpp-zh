# 2. 图像与声音

受够了这些线条画：让我们来点漂亮的吧。



## 图像与窗口属性调整

首先，我们通过示例 2-1 中的代码来显示一张图像。

```
//Program to show an image on the screen
//            -- from _C++ for Lazy Programmers_
//Simple version
#include "SSDL.h"
int main (int argc, char **argv)
{
//Show image
const SSDL_Image BEACH = SSDL_LoadImage ("beach.jpg");
SSDL_RenderImage(BEACH, 0, 0);
SSDL_WaitKey();
return 0;
}
示例 2-1
显示图像
```

该程序加载名为 `beach.jpg` 的图像，并将其显示在屏幕的 (0, 0) 位置。

就这么简单。

C++ 会在 `a.out`（g++）或 `.vcxproj` 文件（Visual Studio）所在的文件夹中查找图片。如果有多张图片，文件夹可能会变得杂乱。让我们将这些图片放入名为 `media` 的子文件夹中，并按如下方式加载图像：

```
const SSDL_Image BEACH = SSDL_LoadImage ("media/beach.jpg");
```

……其中 `media/` 表示“在名为 media 的文件夹内”。^(¹⁵)

目前，你可以加载 GIF、JPG、BMP、PNG 格式的图像，以及 LBM、PCX、PNM、SVG、TGA、TIFF、WEBP、XCF、XPM 或 XV 格式的图像。

如果你有其他格式，可以尝试在 GIMP 或其他图形编辑器中加载，然后另存为或导出为 JPG 或 PNG 格式。我推荐 PNG 格式，因为它支持透明背景。

看到图 2-1 中的结果时，你可能会想：我们能缩放图像吗？可以：`SSDL_RenderImage(BEACH, 0, 0, 640, 480);` 会将其显示为 640x480 的图像。但拉伸可能会使图像变得模糊，所以我们不如调整窗口大小来适配图像。

![../images/477913_1_En_2_Chapter/477913_1_En_2_Fig1_HTML.jpg](img/477913_1_En_2_Fig1_HTML.jpg)

图 2-1

显示图像

首先，我们需要知道图像的大小。如果你在 GIMP 中加载它，顶部栏会显示尺寸信息：

![../images/477913_1_En_2_Chapter/477913_1_En_2_Figa_HTML.jpg](img/477913_1_En_2_Figa_HTML.jpg)

Unix 用户可以使用 `exiv2 beach.jpg` 命令。如果未安装 `exiv2`，请与系统管理员友好沟通。

Windows 用户可以在文件夹中右键点击文件，选择“属性”，然后点击“详细信息”选项卡。你会看到如图 2-2 所示的宽度和高度信息。

![../images/477913_1_En_2_Chapter/477913_1_En_2_Fig2_HTML.jpg](img/477913_1_En_2_Fig2_HTML.jpg)

图 2-2

Microsoft Windows 中的图像属性

无论通过何种方式获取信息，我们都会让程序将窗口设置为相同大小，并按顺序传入宽度和高度参数：

```
SSDL_SetWindowSize (400, 300);
//创建一个 400x300 的窗口
```

为了让效果更酷，我们还可以为窗口添加一个标题：

```
SSDL_SetWindowTitle ("My trip to the beach ");
```

这会将 `My trip to the beach` 显示在显示窗口的顶部栏中。代码见示例 2-2，结果如图 2-3 所示。

![../images/477913_1_En_2_Chapter/477913_1_En_2_Fig3_HTML.jpg](img/477913_1_En_2_Fig3_HTML.jpg)

图 2-3

调整大小并添加标题后的窗口，用于显示图像且无多余空间

```
//Program to show an image on the screen
//            -- from _C++ for Lazy Programmers_
#include "SSDL.h"
int main(int argc, char **argv)
{
//Set window parameters
SSDL_SetWindowSize  (400, 300); //创建一个 400x300 的窗口
SSDL_SetWindowTitle ("My trip to the beach");
//Show image
const SSDL_Image BEACH = SSDL_LoadImage("media/beach.jpg");
SSDL_RenderImage(BEACH, 0, 0);
SSDL_WaitKey();
return 0;
}
示例 2-2
显示图像，调整大小并添加标题
```

表 2-1 列出了与图像和窗口属性相关的新函数的原型。

表 2-1

部分 SSDL 图像与窗口函数

| `SSDL_Image` `SSDL_LoadImage` `(char* filename);` | 加载名为 `filename` 的图像，并返回一个 `SSDL_image` 对象 |
| `void SSDL_RenderImage``(SSDL_image img, int x, int y);` | 在位置 `x, y` 处显示图像 `img`，使用 `img` 的原始宽度和高度 |
| `void SSDL_RenderImage``(SSDL_image img, int x, int y,``int width, int height);` | 在位置 `x, y` 处显示图像 `img`，并指定宽度和高度 |
| `void` `SSDL_SetWindowSize``(int width, int height);` | 调整窗口大小 |
| `void` `SSDL_SetWindowTitle` `(char* title);` | 为窗口设置 `title` 标题 |
| `int` `SSDL_GetWindowHeight` `();` | 返回窗口高度 |
| `int` `SSDL_GetWindowWidth` `();` | 返回窗口宽度 |

最后两个函数返回整数，就像 `SSDL_CreateColor` 返回 `SSDL_Color` 一样，因此我们可以在任何需要整数的位置使用它们。将下面这行代码添加到程序中：

```
//在窗口中央创建一个居中的标签
SSDL_RenderTextCentered  ("BALI? BORA BORA? BEAUTIFUL, WHEREVER!",
SSDL_GetWindowWidth()  / 2,
SSDL_GetWindowHeight() / 2);
```

得到的结果如图 2-4 所示。

![../images/477913_1_En_2_Chapter/477913_1_En_2_Fig4_HTML.jpg](img/477913_1_En_2_Fig4_HTML.jpg)

图 2-4

使用 `SSDL_GetWindowWidth` 和 `SSDL_GetWindowHeight` 实现文本居中

### 防错指南

本章常见的问题，无论是程序崩溃还是某些内容不可见，通常源于：

*   图像未能加载，或
*   字体未能加载

以下是可能的原因：

![../images/477913_1_En_2_Chapter/477913_1_En_2_Fig5_HTML.jpg](img/477913_1_En_2_Fig5_HTML.jpg)

图 2-5

Microsoft Windows 中无法识别的文件类型

*   **文件夹位置。** 文件应位于 `a.out` 或 `.vcxproj` 文件所在的文件夹中，或按指定路径（如 `media/`）位于子文件夹中。

*   **拼写错误。** 如果你和我一样，*肯定会* 拼错文件名。在调试上述程序时，我曾把 `beach.jpg` 错拼成 `myImage.jpg`。真是莫名其妙。

*   **（Microsoft Windows）无法判断文件类型。** 你看不到文件扩展名，因此无法判断它是 .jpg、.png，还是 SDL 无法使用的其他格式（见图 2-5）。

    解决方法：取消隐藏已知文件类型的扩展名（参见第 1 章“你创建的文件”）。

*   **文件已损坏或包含图像加载器无法处理的特性。** 一个技巧是在图形编辑器中加载该文件。如果能加载，则将其保存为其他格式或使用不同的导出选项，然后尝试新文件。

*   **图像已加载，但被粘贴到屏幕之外。** 尝试将其放置在 (0, 0) 位置，看看是否可见。

*   **以上都不是，该怎么办？**

    如果某个新功能（例如图像）出现问题，我可以制作一个（或从源代码复制）仅实现该功能的程序，并确保其正常工作。

    当该功能正常后，我再添加其他内容，使其更接近最终版本。每添加一个功能并确认无误后，我再进行下一个更改，同时备份上一个可正常工作的程序。这样，如果新版本搞砸了，我可以回退到刚刚可用的版本。^(¹⁶)

    对我来说，这种备份链是让新功能顺利运行的关键。



## 多张图片一起粘贴

使用 SDL 库可以轻松粘贴多张图片——只需按从后到前的顺序将它们放在屏幕上即可。如果它们带有部分透明效果，那就更好了。

你可以通过互联网图片搜索找到像图 2-6 那样带有透明度的图片，要求文件类型为 PNG。将其粘贴到 `BEACH` 背景之后，它就会显示出来，透明部分会透出背景。结果如图 2-7 所示。

![../images/477913_1_En_2_Chapter/477913_1_En_2_Fig7_HTML.jpg](img/477913_1_En_2_Fig7_HTML.jpg)

图 2-7

一张部分透明的图片粘贴到背景上

![../images/477913_1_En_2_Chapter/477913_1_En_2_Fig6_HTML.jpg](img/477913_1_En_2_Fig6_HTML.jpg)

图 2-6

一张带有透明度的 PNG 图片

```
//加载图片
const SSDL_Image BEACH     = SSDL_LoadImage("media/beach.jpg");
const SSDL_Image FLAMINGO  = SSDL_LoadImage("media/flamingo.png");
//粘贴背景图片和火烈鸟
SSDL_RenderImage(BEACH,      0,   0);
SSDL_RenderImage(FLAMINGO,   0, 175);
```

## 使用 GIMP 添加透明度

我的火烈鸟图片本身没有背景。你可能对照片中的某个物体情有独钟，比如图 2-8 中那只可爱的狗狗——但你只想要狗狗，不想要背景。以下是我所知道的让背景透明并保留狗狗的最简单方法。

![../images/477913_1_En_2_Chapter/477913_1_En_2_Fig8_HTML.jpg](img/477913_1_En_2_Fig8_HTML.jpg)

图 2-8

一张 JPG 图片

请注意：除非你是真正的艺术家，否则最终图片的边缘可能会显得参差不齐。

在高级图形编辑器中加载你的图片。我在示例中使用的是 GIMP，但如果你更喜欢其他程序，也可以使用。

接下来，告诉 GIMP 你要允许透明度。在“图层”菜单下，选择“透明度” ➤ “添加 Alpha 通道”。什么是 Alpha 通道？Alpha 值表示像素的透明度。添加通道意味着透明度成为可能。图 2-9 展示了可能的效果。

![../images/477913_1_En_2_Chapter/477913_1_En_2_Fig9_HTML.jpg](img/477913_1_En_2_Fig9_HTML.jpg)

图 2-9

在 GIMP 中添加透明度

现在我们将移除背景，留下透明区域。你需要使用 GIMP 中所谓的“模糊选择工具”（见图 2-10），它可以选中颜色相近的区域（本例中为地板上的颜色）。该工具看起来像仙女教母的魔杖。别问我怎么知道的。

![../images/477913_1_En_2_Chapter/477913_1_En_2_Fig10_HTML.jpg](img/477913_1_En_2_Fig10_HTML.jpg)

图 2-10

模糊选择工具

用魔杖点击背景的各个部分，然后按删除键。在 GIMP 中，你应该会看到棋盘格图案，这意味着你正在*透过*图片看到后面的内容。你还可以使用矩形选择、其他选择工具或橡皮擦进行清理，如果愿意，还可以进行裁剪选区、缩放图像等操作。图 2-11 展示了可能的效果。

![../images/477913_1_En_2_Chapter/477913_1_En_2_Fig12_HTML.jpg](img/477913_1_En_2_Fig12_HTML.jpg)

图 2-12

两张透明图片粘贴到背景上

![../images/477913_1_En_2_Chapter/477913_1_En_2_Fig11_HTML.jpg](img/477913_1_En_2_Fig11_HTML.jpg)

图 2-11

一张带有透明背景的图片。我还对其进行了裁剪

当你欣赏完自己的作品后，保存——不，是*导出*^(¹⁷)——为 PNG 格式（与 JPG 不同，PNG 支持透明度），然后在程序中使用结果，就像我在示例 2-3 中所做的那样。

```
//将两张图片粘贴到背景上的程序
//            -- 摘自《C++ 懒人编程法》
#include "SSDL.h"
int main (int argc, char **argv)
{
//设置窗口参数
SSDL_SetWindowSize(400, 300);    //创建一个 400x300 的窗口
SSDL_SetWindowTitle("海滩上的小狗和火烈鸟");
//加载图片
const SSDL_Image BEACH   =SSDL_LoadImage("media/beach.jpg");
const SSDL_Image FLAMINGO=SSDL_LoadImage("media/flamingo.png");
const SSDL_Image PUPPY   =SSDL_LoadImage("media/pupdog.png");
//粘贴背景图片和火烈鸟
SSDL_RenderImage(BEACH,      0,   0);
SSDL_RenderImage(FLAMINGO,   0, 175);
//我将增加火烈鸟的尺寸
// 从 81x100
// 到 81x120 -- 让它更高
// 并稍微移动位置 (175->155)
// 纯粹为了好玩
SSDL_RenderImage(PUPPY, 320, 225, 50, 75);
//小狗放在右下角
//它比我想要的大，所以我
// 将其设为 50x75。最好在
// 制作图片时调整大小，但
// 这样也行
SSDL_WaitKey ();
return 0;
}
示例 2-3
多张图片，带有透明度。输出结果见图 2-12
```

### 练习

1.  制作一个幻灯片，展示小狗和火烈鸟（或者你自己的狗或庭院小矮人）访问过的所有绝佳地点。如果你希望幻灯片自动播放，而不是等待用户按键，可以使用 `SSDL_Delay`。当程序遇到 `SSDL_Delay` 时，它会暂停指定的时间再继续：

```
SSDL_Delay (3000); //等待 3000 毫秒，即 3 秒
```



## 声音

在 SSDL 中处理声音也很简单。我知道你在想什么：“这得由我来判断。”但你会同意的，除非你的声音文件加载失败导致程序崩溃。

有两种类型的声音：一种是在后台持续播放、能把用户烦死的声音，称为“音乐”；另一种是与特定事件（如碰撞）相关的声音，称为“音效”。总结一下：背景声音就是音乐；音效就是声音。

我们一次只能播放一首音乐，但可以同时播放多个音效。对这两种类型，你能做的主要操作包括：加载、播放、暂停或恢复，以及停止。我们通常使用的格式是 WAV，但音乐也可以是 MP3 格式。（如果你的声音文件是其他格式，而 SSDL 无法处理，可以找一个在线转换器。）

最常用的函数如下所示；更完整的列表请参见附录 H。当你看到带有默认值的参数时，比如 `SSDL_PlaySound` `(SSDL_Sound` `s, int repeats=0)` 中的 `repeats`，这意味着如果你省略该参数，它将使用默认值：

| `SSDL_Music` `SSDL_LoadMUS`        `(char* filename) ;` | 从 `filename` 加载音乐 |
| `void` `SSDL_PlayMusic`        `(SSDL_Music m,`         `int numTimesToPlay=-1);` | 播放指定次数的音乐；-1 表示无限循环 |
| `void` `SSDL_PauseMusic` `() ;` | 暂停音乐 |
| `void` `SSDL_ResumeMusic` `() ;` | 恢复音乐 |
| `int` `SSDL_VolumeMusic`        `(int volume=-1);` | 设置音量，范围应为 0 到 `MIX_MAX_VOLUME`（值为 128），并返回新音量。如果 volume 为 -1，则仅返回当前音量 |
| `void` `SSDL_HaltMusic` `() ;` | 停止音乐 |
| `SSDL_Sound` `SSDL_LoadWAV`       `(char* file);` | 从文件加载音效。尽管函数名如此，但它可以加载 `WAV` 格式或其他支持的格式。详情请参见 SDL2_mixer 的在线文档 |
| `void` `SSDL_PlaySound`      `(SSDL_Sound sound,`       `int repeats=0);` | 播放此音效，并加上指定的重复次数。如果 repeat 为 -1，则无限循环 |
| `void` `SSDL_PauseSound`      `(SSDL_Sound snd);` | 暂停音效 |
| `void` `SSDL_ResumeSound`      `(SSDL_Sound snd);` | 恢复音效 |
| `int` `SSDL_VolumeSound`     `(SSDL_Sound snd,`     `int volume=MIX_MAX_VOLUME);` | 设置音效的音量，范围从 0 到 `MIX_MAX_VOLUME`（值为 128）；返回音量。如果 volume 参数为 -1，则仅返回当前音量 |
| `void` `SSDL_HaltSound`       `(SSDL_Sound snd);` | 停止音效 |

```
SSDL_PlaySound (mySound, 2);     //播放音效后重复两次
SSDL_PlaySound (mySound);        //播放音效后重复 0 次 --
// 这是默认行为
```

你通常可以在网上找到音效：搜索“免费 WAV”或类似关键词。将你需要的文件复制到 `media` 文件夹中。

示例 2-4 展示了一个简单的程序，它播放音乐，并在你按下按键时敲响锣声。

```
//播放音效的程序
//            -- 摘自《C++ 懒人编程》
#include "SSDL.h"
int main(int argc, char** argv)
{
//初始窗口设置
SSDL_SetWindowTitle("简单声音示例");
//加载媒体文件
SSDL_Music music=SSDL_LoadMUS("Media/457729__razor5__boss-battle-2-0.wav");
SSDL_Sound bell = SSDL_LoadWAV("Media/321530__robbo799__church-bell.wav");
//开始播放音乐
SSDL_VolumeMusic(int(MIX_MAX_VOLUME*0.50));
//以 50% 音量播放音乐，
//  因为……那声音太响了。
SSDL_PlayMusic      (music, SSDL_FOREVER);
//...循环播放
//SSDL_FOREVER 表示 -1
sout << "按任意键听钟声。\n";
SSDL_WaitKey();
SSDL_PlaySound(bell);
sout << "再按任意键结束。\n";
SSDL_WaitKey();
return 0;
}
示例 2-4
一个简单的音乐和音效程序
```

### 防错指南

几乎所有与声音相关的问题都会导致程序崩溃。主要嫌疑是：文件名错误、文件放错了文件夹，或者使用了不支持的格式。

### 练习

1.  制作你自己的音乐视频；包含歌词、图像和声音，并播放它。你需要计算幻灯片之间的延迟时间；请参考上一节的练习 1。

2.  播放一首歌曲，每隔（比如）四拍加入一个锣声或其他烦人的音效。

脚注 1   2   3

