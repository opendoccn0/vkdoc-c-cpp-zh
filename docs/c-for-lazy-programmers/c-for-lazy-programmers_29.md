# 29. 继续学习 SDL

通过使用 SSDL，你已经基本掌握了成为 SDL 程序员所需的知识。要学习用 SDL 做更多事情，你可以：

*   放弃 SSDL，找一份 SDL 教程。你会看到很多熟悉的内容。许多 SSDL 函数就是在 SDL 函数前面加了个“S”（例如，`SDL_PollEvent` 变成了 `SSDL_PollEvent`）。通常 SDL 函数需要多一个初始参数，通常是 `SDL_Window*` 或 `SDL_Renderer*` 类型，这两种类型你很快就能学会。你通常能猜到需要什么参数（提示：名称中带有“Render”的函数很可能需要 `SDL_Renderer*`）。或者……

*   继续使用 SSDL，但用更多 SDL 功能进行扩展——比如，支持摇杆。

无论哪种方式，探究 SSDL 背后隐藏的内容都会很有用。让我们从初始化和清理代码开始。

典型的 SDL 程序有一个类似示例 29-1 的 `main` 函数。

```
//一个不做任何有趣事情的 SDL 程序
//      -- 摘自《C++ 懒人编程指南》
#include 
#include "SDL.h"
#include "SDL_image.h"
#include "SDL_mixer.h"
#include "SDL_ttf.h"
int main(int argc, char** argv)
{
//初始化
enum { DEFAULT_WIDTH = 640, DEFAULT_HEIGHT = 480 };
if (SDL_Init(SDL_INIT_EVERYTHING) < 0) return -1;
SDL_Window* sdlWindow
= SDL_CreateWindow("我的 SDL 程序！",
SDL_WINDOWPOS_UNDEFINED,
SDL_WINDOWPOS_UNDEFINED,
DEFAULT_WIDTH, DEFAULT_HEIGHT,
0); //默认情况下标志位为 0
if (!sdlWindow) return -1; //不，失败了
//以下为默认值：
// rendererIndex 应为 -1（选择第一个效果最好的渲染器）
// rendererFlags 应为 0
int rendererIndex = -1;
int rendererFlags = 0;
SDL_Renderer* sdlRenderer
= SDL_CreateRenderer(sdlWindow, rendererIndex,
rendererFlags);
if (!sdlRenderer) return -1;//不，失败了
SDL_ClearError();           //初始状态下，无错误
static const int IMG_FLAGS  //所有可用类型
= IMG_INIT_PNG | IMG_INIT_JPG | IMG_INIT_TIF;
if (!(IMG_Init(IMG_FLAGS) & IMG_FLAGS))  //启动 SDL_Image
return -1;
if (TTF_Init() == -1) return -1;         //...以及 SDL_TTF
//...以及 SDL_Mixer
int soundInitialized = (Mix_OpenAudio(88020, MIX_DEFAULT_FORMAT,
MIX_DEFAULT_CHANNELS, 4096) != -1);
if (!soundInitialized) SDL_ClearError();
//如果初始化失败，程序仍可运行
//  -- 只需忽略错误
//此处放置你实际想要执行的代码
//清理
//如果声音系统已启动，则关闭它
if (soundInitialized) {Mix_AllocateChannels(0);Mix_CloseAudio();}
TTF_Quit();
IMG_Quit();
SDL_DestroyRenderer(sdlRenderer);
SDL_DestroyWindow(sdlWindow);
SDL_Quit();
return 0;
}
示例 29-1
一个简单的 SDL 程序
```



## 编写代码

在 SSDL 中，示例 29-1 中的初始化代码由 `SSDL_Display::SSDL_Display` 完成。这里有一些简化。其中一个大问题是：没有 SSDL 我们就无法抛出 `SSDL_Exception` (!)，因此我们改用 `return -1;` 来处理启动失败的情况。

看看它的作用：初始化 SDL（必须首先完成）；创建窗口（很好！）；创建一个“渲染器”，用于绘制或粘贴图像；并初始化图像和字体所需的 SDL_Image 和 SDL_TTF。如果任何环节出错，我们就放弃，因为缺少这些东西你根本无法继续。

它还通过初始化 SDL_Mixer 的 `Mix_OpenAudio` 来支持声音。在 SSDL 中，这由 `SSDL_SoundSystem` 的构造函数完成。

`//cleanup` 代码会关闭辅助库，销毁窗口和渲染器，最后关闭 SDL。在 SSDL 中，这由 `SSDL_SoundSystem` 和 `SSDL_Display` 的析构函数完成。

显然，我更喜欢我的方式，因为它组织有序、整洁，并且不必在每个新程序中输入所有这些代码；但既然我们正在审视这一切混乱的内部细节，我想我们还是像游戏程序员通常做的那样，把它留在 `main` 函数里吧。至少我没有使用全局变量。

那么，我们能否得到一个真正能做些事情的程序呢？当然可以，但首先让我谈谈 SSDL 还隐藏了哪些东西：

*   许多 SSDL 类型代表 SDL 类型，通常是指针。
    *   `SSDL_Color` 本质上就是一个 `SDL_Color`（显而易见）。

*   `SSDL_Display` 本质上是一个 `SDL_Renderer` `*` 和一个 `SDL_Window` `*`。（如果你关心 `SSDL_Display` 是如何传递给需要这些类型的 SDL 函数的，请参阅 SSDL 中用于处理窗口或渲染的内联函数。）

*   `SSDL_Font` 是一个 `TTF_Font` `*`。

*   `SSDL_Image` 是一个 `SDL_Texture` `*`。

*   `SSDL_Music` 是一个 `Mix_Music` `*`。

*   `SSDL_Sound` 是一个 `Mix_Chunk` `*` 和一个 `int`（用于通道）。

*   `SSDL_Sprite` 是一个 `SDL_Texture*` 加上许多字段，这些字段将通过一个复杂的调用发送给 `SDL_RenderCopyEx`（参见 `SSDL_RenderSprite`）。

这些类的存在主要是为了保护初学者免受指针的困扰，并让所有人都无需自己进行动态分配和清理。

*   除了 RGB 之外，`SDL_Color` 还有一个“alpha”成员，其范围也是 0 到 255。0 表示完全透明，255 表示完全不透明。要使用它，你需要使用名称中包含“blend”的 SDL 函数。

*   忘掉 `ssin` 和 `sout`；你将使用 `TTF_RenderText_Solid`（参见 `SSDL_Display::RenderTextLine`）。

*   SDL 总是使用动态内存，但你不能使用 new 和 delete：SDL 及其辅助库提供了它们自己的分配和释放函数，例如 `SDL_CreateTexture` 和 `SDL_DestroyTexture`；`TTF_OpenFont` 和 `TTF_CloseFont`。你必须使用它们。

好的，那么让我们来做点事情，通过查看 SSDL 是如何实现的来“作弊”。我将把一个图像放到屏幕上，然后等待有人按键。好极了！

我将使用 `SSDL_LoadImage` 和 `SSDL_RenderImage` 来处理图像（在 SSDL 代码中搜索它们——它们肯定在某个地方）。如果你正在自己搜索并跟着做——请务必这样做！——你会看到我省略了对 `SSDL_Display::Instance` 的调用（这只是为了确保初始化代码首先被调用，而我们已经做过了）。我们不会拉伸图像，所以我会省略对 `stretchWidth` 和 `stretchHeight` 的引用，并使用图像的实际尺寸。我会根据需要重命名变量。再做一些清理后，我得到了示例 29-2 中的代码，它紧跟在示例 29-1 中的 `//initialization` 代码之后。

```
//绘制一个图像，并等待响应
SDL_Surface* sdlSurface = IMG_Load("media/pupdog.png");
if (!sdlSurface) return -1;
SDL_Texture* image = SDL_CreateTextureFromSurface
(sdlRenderer, sdlSurface);
if (!image) return -1;
SDL_FreeSurface(sdlSurface);
SDL_Rect dst;                //dst 是它在屏幕上的位置
dst.x = 0; dst.y = 0;
SDL_QueryTexture(image, nullptr, nullptr, &dst.w, &dst.h);
//获取图像的宽度和高度
SDL_RenderCopy(sdlRenderer, image, nullptr, &dst);
示例 29-2
在 SDL 中显示图像
```

等待按键……我找到了 `SSDL_WaitKey`，然后是它调用的东西，再然后是*它*调用的东西，最终得到了示例 29-3 中的庞然大物。它紧跟在示例 29-2 中的图像显示代码之后。

```
//等待按键
SDL_Event sdlEvent;
SDL_RenderPresent(sdlRenderer);       //显示所有内容
bool isTimeToQuit = false;
while (!isTimeToQuit)
{
if (SDL_WaitEvent(&sdlEvent) == 0) return -1;
//处理退出消息
if (sdlEvent.type == SDL_QUIT) isTimeToQuit = true;
if (sdlEvent.type == SDL_KEYDOWN
&& sdlEvent.key.keysym.scancode == SDL_SCANCODE_ESCAPE)
isTimeToQuit = true;
if (sdlEvent.type == SDL_KEYDOWN) //按到那个键了吗？跳出循环
break;                        // (跳出循环，不是返回！)
}
示例 29-3
在 SDL 中等待按键
```

![../images/477913_1_En_29_Chapter/477913_1_En_29_Fig1_HTML.jpg](img/477913_1_En_29_Fig1_HTML.jpg)

图 29-1

来自示例 29-1、29-2 和 29-3 的 SDL 程序。值得吗？

嗯，你猜怎么着，它居然能运行（图 29-1）。而且只花了我 100 行代码！

诚然，我写了一些糟糕的代码：所有东西都在 `main` 函数里。但我希望，在构建 SSDL 库时我已经完成了良好的编码。如果我要编写*良好*的代码，我只会这样写：

```
int main (int argc, char** argv)
{
const SSDL_Image PUPPY = SSDL_LoadImage("media/pupdog.png");
SSDL_RenderImage(PUPPY, 0, 0);
SSDL_WaitKey();
return 0;
}
```

游戏程序因不良实践而臭名昭著：像这样的长函数、全局变量、泛滥的指针。当你开始编写 SDL 程序时，你可以向大家展示如何正确地做。

## 编译

在 Unix 或 MinGW 中：为你的平台（MinGW 或 Unix）获取一个支持 SSDL 的 `Makefile`，并移除所有对 SSDL 的引用。

在 Microsoft Visual Studio 中：获取一个支持 SSDL 的项目（`.vcxproj`、`.vcxproj.filters` 和 `.vcxproj.user`），加载它，并移除所有对 SSDL 的引用——即在“项目”➤“属性”➤“配置属性”中：

*   C/C++ ➤ 常规 ➤ 附加包含目录：移除 SSDL 包含文件的路径。

*   链接器 ➤ 常规 ➤ 附加库目录：移除 SSDL 库的路径。

*   链接器 ➤ 输入 ➤ 附加依赖项：移除 ssdl<whatever it is>.lib。

然后像编译 SSDL 项目一样编译并运行。

## 更多资源

我认为最好的参考是 libsdl.org。那里有关于 SDL_Image 等的文档；你只需要找到它（我通过网页搜索我想要的，它就会带我到那里）。而在教程方面，很难超越 Lazy Foo' (lazyfoo.net)。

### 索引

### 符号

-- 重载 ! . 在 Unix PATH 中 " () 重载 [] 重载的金科玉律 {} / 在文件路径名中 // (注释) % + 重载 ++ 重载 += - != 重载 = 默认的 金科玉律 构造函数和 = 的金科玉律 移动 = 重载 == 错误 双等号错误 重载 -> > >= >> 位移位重载 模板错误 | 按位或 || ~ 按位非 在析构函数名称中 在文件名末尾 ∗ 解引用运算符 函数参数 在 C 中表示数组的符号 0 作为假

### A

抽象类 参见 类 *,* 抽象 抽象化 访问函数 活动记录 .a 文件 算法 分析 STL 的金科玉律 包含文件 & 地址运算符 按位与 函数参数 函数参数在 C 中 引用运算符 在 Unix 命令上 && 与 (逻辑运算符) 参见&& a.out ar argc, argv 参数 数组 作为函数参数 初始化列表 多维 ∗ 符号 参见∗, 数组符号 ASCII 码 赋值运算符 结合性 auto auto [...]



### B

巴贝奇，查尔斯 备份 巴科斯-诺尔范式 基数为 2 基类 另请参阅超类 批处理文件 BCPL begin 成员函数 二进制 饼干示例 位 位运算符 空行 [] 布尔值的黄金法则 布尔，乔治 自底向上测试 边界框 带括号的初始化列表 initializer_list break 与 switch 冒泡排序

### C

C c++17 标志 C++98 等，03 请参阅 C++标准 Visual Studio 中的 C4996 警告 驼峰命名法 纸牌游戏示例 case，在 switch 中 C 语言中的强制类型转换 枚举运算符 用户自定义运算符 catch cctype char 与大小写 空字符 字符数组 初始化，静态 作为参数 子类 另请参阅子类 cin getline getline，缺失输入错误 get 成员函数 cin.ignore 类 抽象成员函数 clear istream climits 裁剪 关闭文件函数 cmath Windows 中的 cmd 代码复用 强制转换的黄金法则 碰撞（游戏中） 颜色 命令行参数 重复 命令 注释 C 语言中的注释 注释掉代码 编译时 条件编译 const 在包含文件中 成员函数 对象 const & 函数参数 返回 const & 的黄金法则 常量 请参阅 const 何时使用 常数时间 constexpr const_iterator const_reverse_iterator 构造函数 转换 拷贝 拷贝，隐式调用 默认 默认的 explicit 调用 构造函数的黄金法则 构造函数与 = 和继承的黄金法则 移动构造函数 容器 continue 类型间转换 警告 冷却时间 拷贝函数 copy_if 相关性 cout 崩溃 cstdlib ctime 构造函数 请参阅构造函数 Ctrl-C Ctrl-D Ctrl-空格 Ctrl-Z 花括号 请参阅{} 光标

### D

悬垂 else ddd 常用命令 调试器 断点 变量值 浮点数转整数时的十进制位数 iomanip declspec 递减运算符 default，在 switch 中 默认参数 请参阅函数，默认参数 delete delete [] 不带 [] 已删除函数 .dep 文件 解引用运算符 请参阅∗，作为解引用运算符 派生类 请参阅子类 析构函数 黄金法则 与继承 多重继承中的菱形问题 diff (Unix) dllexport dll 文件 dllimport double 双等号错误 do-while 何时使用 驱动程序 dtor 请参阅析构函数 动态分配 数组 单个元素 动态绑定 动态内存 黄金法则

### E

效率 emacs 注释 缩进区域 员工记录示例 封装 end 成员函数 enum 作为常量 enum class erase erase-remove 惯用法 错误，编译时 转义码 请参阅转义序列 转义序列 事件驱动编程 事件处理器 SSDL_DefaultEventHandler 事件 邪恶与粗鲁 异常 EXIT_FAILURE exiv2 explicit 指数时间 extern “C”

### F

阶乘 false fclose fgets 斐波那契数列递归示例 文件扩展名，Windows 中取消隐藏 文件 I/O 文件结束条件 使用命名文件 重定向到/从文件 标志 命令行参数 F（字面量后缀） float Fn 键 字体样式 fopen for 循环 与数组 何时使用 格式字符串 -fPIC，gcc/g++ 选项 fprintf fputs free friend fscanf fstream 函数 参数 主体 布尔值（C 语言中） 调用 默认参数 默认参数 四个简单步骤 头文件 参数 类类型参数 参数，未命名 原型 黄金法则 函数参数的黄金法则 与返回 成员函数参数的黄金法则 对象作为函数参数的黄金法则 返回 返回值，使用 virtual 请参阅虚函数 void

### G

-g g++ 选项 g++ -c 命令（用于多文件） -g -I -l -L -MM 和 -MT gdb 常用命令 与 MinGW 和 Unix up, down where 泛型编程 get 请参阅 cin，get 成员函数 get（用于元组） GIMP 裁剪 模糊选择工具 全局变量 请参阅变量，全局 GNU 好东西 grep 勇气

### H

hack 拥有 头文件 请参阅包含文件 预编译 Hello, world! 其他语言 .h 文件 人机交互

### I, J

if #ifndef ifstream -I，gcc/g++ 选项 图像 阿尔法通道 文件格式（SDL 中） JPG PNG 透明度 隐式转换 构造函数 拷贝构造函数 #include C 语言中 C++ 包含 包含文件 循环包含 递增运算符 后置递增 前置递增 缩进 索引变量（for 循环中） 继承 作为概念 隐藏继承成员 多重 私有 受保护 公有 initializer_list 内联 黄金法则 整数除法 iomanip 操纵符列表 I/O，标准 iostream 是 islower isupper 迭代 迭代器

### K

键盘按键冲突 kill -9

### L

[] (lambda 函数) 请参阅 lambda 函数 lambda 函数 lambda 捕获 Lazy Foo’ LD_LIBRARY_PATH left -l，gcc/g++ 选项 库 生命周期 线性时间 链接时间 列表，链表 字面量 局部变量 请参阅变量，局部 long double 循环 与 SSDL 循环 黄金法则 洛夫莱斯，艾达女士 ls (Unix 命令) < <= << 位左移 重载 左值

### M

make 请参阅 Makefiles Makefiles make clean MinGW，用于 SSDL Unix，用于 SSDL make_tuple malloc 操纵符 memory（包含文件） 内存泄漏 Mix_Chunk Mix_Music 模块化 蒙大拿纸牌示例 蒙提霍尔问题 move 函数（std 中） 鼠标函数 移动语义 ∗（乘法） 音乐

### N

namespace new 带 [] 不带 [] not（逻辑运算符） 请参阅! NULL nullptr

### O

.o 国际 C 语言混乱代码大赛 对象隐喻 面向对象 对象 ofstream O 表示法 打开文件函数 " " 运算符 请参阅用户自定义字面量 运算符 算术 赋值 二元 黄金法则 赋值运算符的黄金法则 重载 重载，可用运算符 一元 or（逻辑运算符） 请参阅 *||* ostream_iterator 鸵鸟算法 溢出 override

### P

pair 父类 请参阅超类 粒子喷泉 PATH pch.h 像素 指针 作为条件 一行声明多个指针 指针的黄金法则 指针算术 原始指针 智能指针 多态性 可移植性 精度（iomanip） 预编译头文件 打印 STL 容器，使用 copy printf % 序列 私有继承 程序开发 受保护 原型 请参阅函数，原型 ps (Unix 命令) 公有继承

### Q

二次时间 队列 优先队列 快速而粗糙

### R

弧度 rand 与 % 随机数生成 基于范围的 for 循环 rbegin 递归 意外 黄金法则 引用计数 引用运算符 请参阅 *&,* 引用运算符 remove_if rend 需求 reverse_iterator right rm (Unix 命令) 橡皮鸭调试法 右值



### S

scanf 科学记数法 作用域 标识符作用域黄金法则 sdl2_config SDL_Color SDL_Event SDL_GetTicks() SDL_Keycode SDL_Mixer SDL_MOUSEBUTTONDOWN 事件 不使用 SSDL 的 SDL 编程 SDL_Renderer SDL_Texture SDL_Window 段错误 分离编译 setprecision setw 形状示例 -shared, gcc/g++ 选项 shared_ptr short signed Simula 67 sizeof Smalltalk 智能指针 参见指针 *.* so 文件 sort 函数 声音 sout 间距 sprintf 精灵 srand 黄金法则 与 time sscanf SSDL 函数 屏幕尺寸 SSDL_Color 类型 SSDL_DefaultEventHandler SSDL_GetMouseX SSDL_GetMouseY SSDL_GetRenderDrawColor SSDL_GetRenderEraseColor SSDL_GetSpriteClipHeight SSDL_GetSpriteClipWidth SSDL_GetSpriteClipX SSDL_GetSpriteClipY SSDL_GetSpriteFlipHorizontal SSDL_GetSpriteFlipVertical SSDL_GetSpriteHeight SSDL_GetSpriteOffsetX SSDL_GetSpriteOffsetY SSDL_GetSpriteRotation SSDL_GetSpriteWidth SSDL_GetSpriteX SSDL_GetSpriteY SSDL_GetWindowHeight SSDL_GetWindowWidth SSDL_HaltMusic SSDL_HaltSound SSDL_Image SSDL_IsKeyPressed SSDL_IsNextFrame SSDL_IsQuitMessage SSDL_LoadImage SSDL_LoadMUS SSDL_LoadWAV SSDL_MakeColor SSDL_Music 类型 SSDL_OpenFont SSDL_OpenSystemFont SSDL_PauseMusic SSDL_PauseSound SSDL_PlayMusic SSDL_PlaySound SSDL_RenderClear SSDL_RenderDrawCircle SSDL_RenderDrawLine SSDL_RenderDrawPoint SSDL_RenderDrawRect SSDL_RenderFillCircle SSDL_RenderFillRect SSDL_RenderImage SSDL_RenderSprite SSDL_RenderText SSDL_RenderTextCentered SSDL_ResumeMusic SSDL_ResumeSound SSDL_SetCursor SSDL_SetFont SSDL_SetFramesPerSecond SSDL_SetRenderDrawColor SSDL_SetRenderEraseColor SSDL_SetSpriteClipLocation SSDL_SetSpriteClipSize SSDL_SetSpriteLocation SSDL_SetSpriteOffset SSDL_SetSpriteRotation SSDL_SetSpriteSize SSDL_SetWindowSize SSDL_SetWindowTitle SSDL_Sound 类型 SSDL_Sprite SSDL_SpriteFlipHorizontal SSDL_SpriteFlipVertical SSDL_SpriteHasIntersection SSDL_VolumeMusic SSDL_VolumeSound SSDL_WaitKey () SSDL_WaitMouse ssin sstream 栈 栈溢出 C++ 标准 标准模板库 静态类成员 局部变量 静态分配 static_assert 静态内存 stdafx.h stdafx.h stdlib.h std 命名空间 逐步求精 STL 参见标准模板库 strcat 在 Visual Studio 下已弃用 strcat_s strcmp strcpy 在 Visual Studio 下已弃用 strcpy_s string stringstream 清空内容 清除错误标志 strlen Stroustrup, Bjarne strtok C 语言中的结构体 结构体/类 初始化列表 另请参见 initializer_list 成员默认值 结构化绑定 桩代码 swap 交换 switch 语法糖 system ("pause")

### T

\t tar 文件 模板 类 函数 与 分离编译 特化 文本文件 Unix *对比* Windows this throw time 函数 tolower 自顶向下设计 toupper true try TTF_Font TTF_SetFontStyle 元组 typedef typename

### U

Uint32 U（字面量后缀）下溢 unique_ptr Unix 编辑器 unsigned 用户自定义转换 用户自定义字面量 .user 文件 用户友好 using namespace using namespace std; 在包含文件中 实用函数

### V

变量 全局 全局变量黄金法则 初始化 局部 命名约定 向量 迭代器 O 表示法 多重继承中的虚基类 虚函数 析构函数 黄金法则 与 指针 纯虚 Visual Studio 自动关闭控制台 无法打开包含/库文件 注释 调试器 调试器命令 Debug 文件夹 空项目 错误高亮 错误 Microsoft 账户 .ncb, .sdf 文件 参数帮助 Release 模式 重新定位项目 .sln（解决方案）文件 语句完成 SubSystem .vs 文件夹 .vcxproj（项目）文件 Windows SDK 错误 x64 文件夹

### W, X, Y

演练 警告 编译时 *对比* 错误 wchar_t weak_ptr 你在幼儿园学到的计算机知识 while 何时使用 WinDiff WinMain@16 未找到

### Z

zip 文件 脚注 1   2
