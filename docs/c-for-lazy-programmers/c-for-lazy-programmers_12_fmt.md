# 12. 制作街机游戏：输入、碰撞与综合运用

在本章中，我们将制作自己的 2D 街机游戏，把我们目前所学的内容整合起来，创造一种消磨时间的体验，让别人偷懒，好让我们大放异彩。或者类似的意思。我们需要的新内容是更好的鼠标和键盘交互，以及对象的碰撞。

## 确定输入状态

### 鼠标

我们已经可以等待鼠标点击并获取其坐标……但街机游戏可不会等人。

假设我们希望当鼠标按钮按下时，我们的武器能够持续开火。我们需要一种方法来检测按钮是否被按下，而无需停下来等待。以下方法可以实现：

| `int SSDL_GetMouseClick ();` | 如果没有按钮被按下，返回 0；如果左键被按下，返回 `SDL_BUTTON_LMASK`；如果中键被按下，返回 `SDL_BUTTON_MMASK`；如果右键被按下，返回 `SDL_BUTTON_RMASK` |
| --- | --- |

就像这样：

```c
if (SSDL_GetMouseClick () != 0)//鼠标被点击了
{
    x = SSDL_GetMouseX(); y = SSDL_GetMouseY();
    //执行你希望在鼠标被点击时执行的操作
}
```

在进入示例之前，让我们先看看如何检查键盘的状态。

### 键盘

`ssin` 会等待你按下回车键。但这对于街机游戏来说行不通：我们希望一旦按下某个键，就能立即知道该键是否被按下。函数 `SSDL_IsKeyPressed` 可以告知某个给定的键是否处于按下状态——任何键都行，包括那些不与字母关联的键，比如 Shift 和 Control。

| `bool SSDL_IsKeyPressed (SDL_Keycode key);` | 返回 `key` 当前是否被按下 |
| --- | --- |

尽管此函数接受的许多键值与你预期的相符（`'0'` 代表 0 键，`'a'` 代表 A 键——但 `'A'` 不代表 A 键），但并非总是显而易见，因此最好使用它们的官方名称。在撰写本文时，完整列表位于 wiki.libsdl.org/SDL_Keycode；表 12-1 中列出了一些。示例 12-1 展示了如何使用它们。

**表 12-1**  
**SDL 的选定键码**

| `SDLK_1`、`SDLK_2`、...、`SDLK_a`、`SDLK_b`、... | `SDLK_F1`、`SDLK_F2`、... | `SDLK_ESCAPE`、`SDLK_BACKSPACE`、`SDLK_RETURN`、`SDLK_SPACE` | `SDLK_LEFT`、`SDLK_RIGHT`、`SDLK_UP`、`SDLK_DOWN` | `SDLK_LSHIFT`、`SDLK_RSHIFT`、`SDLK_LCTRL`、`SDLK_RCTRL` |
| --- | --- | --- | --- | --- |

```c
//Program to identify some keys, and mouse buttons, being pressed
//      -- from _C++ for Lazy Programmers_
#include "SSDL.h"
int main (int argc, char** argv)
{
    while (SSDL_IsNextFrame ())
    {
        SSDL_DefaultEventHandler ();
        //Display
        SSDL_RenderClear ();    //Clear the screen
        SSDL_SetCursor (0, 0);  //And start printing at the top
        sout << "What key are you pressing? ";
        sout << "Control, Shift, Caps lock, space, F1? \nIt's ";
        if (SSDL_IsKeyPressed (SDLK_LCTRL))   sout << "Left ctrl ";
        if (SSDL_IsKeyPressed (SDLK_RCTRL))   sout << "Right ctrl ";
        if (SSDL_IsKeyPressed (SDLK_LSHIFT))  sout << "Left shift ";
        if (SSDL_IsKeyPressed (SDLK_RSHIFT))  sout << "Right shift ";
        if (SSDL_IsKeyPressed (SDLK_CAPSLOCK))sout << "Caps lock ";
        if (SSDL_IsKeyPressed (SDLK_SPACE))   sout << "Space bar ";
        if (SSDL_IsKeyPressed (SDLK_F1))      sout << "F1 ";
        sout << "\n";
        if (SSDL_GetMouseClick () == SDL_BUTTON_LMASK)
            sout << "Left mouse button down\n";
        if (SSDL_GetMouseClick () == SDL_BUTTON_RMASK)
            sout << "Right mouse button down\n";
    }
    return 0;
}
// 示例 12-1
// 一个用于检测控制键、Shift、Caps Lock、空格键和 F1 的程序
```

### 防错指南

*   **你按了功能键，但没有任何反应。** 在某些键盘上，你还需要同时按住 `Fn` 键。
*   **你同时按下了多个键，但只有部分键有反应；** 或者 **你按下一个键，但它无法注册鼠标按钮。** 键盘“鬼键”现象是指按键丢失，因为键盘一次只能处理有限数量的按键。它也可能导致鼠标点击丢失。在撰写本文时，如果你在意，可以在 `https://keyboardtester.co/` 测试你的键盘和鼠标。

将 `Control`、`Shift` 和 `Alt` 与其他键组合使用通常是安全的——这是预期行为。

## 事件

有时我们并不关心鼠标按钮当前是按下还是松开，只关心它是否被点击了。也许每次鼠标点击，你的 BFG 只能发射一发子弹。或者你可能像图 12-1 所示的程序那样，用鼠标点击控件或打开/关闭声音：

![图 12-1：一个使用鼠标点击来切换声音的程序](img/477913_1_En_12_Fig1_HTML.jpg)

```c
while (SSDL_IsNextFrame ())
{
    myEventHandler ();                         //handle events
    if (SSDL_GetMouseClick ()) toggleSound (); //not gonna work
    ...
}
```

问题是，计算机速度很快。假设你的鼠标点击耗时十分之一秒。在每秒 60 帧的情况下，在你松开按钮之前，声音会打开和关闭*六次*，最终结果是否如你所愿只能靠运气了。

我们需要的是一个**事件**：一条来自操作系统的消息，告诉程序“发生了你可能关心的事情”。在这个例子中，就是一次鼠标点击。

我们已经在 `SSDL_DefaultEventHandler` 中处理了退出事件和按键事件：

```c
void myEventHandler ()
{
    SDL_Event event;
    while (SSDL_PollEvent (event))
        switch (event.type)
        {
        case SDL_QUIT:    SSDL_DeclareQuit();
                          break;
        case SDL_KEYDOWN: if (SSDL_IsKeyPressed (SDLK_ESCAPE))
                              SSDL_DeclareQuit();
                          break;
        }
}
```

你可以在 SDL Wiki 网站上找到关于各种支持的事件的信息，但目前我们只需要 `SDL_MOUSEBUTTONDOWN`。有了它，我们可以创建自己的事件处理器，并用它来判断是否应该切换音乐（示例 12-2）。

```c
void myEventHandler (bool& mouseClicked)
{
    SDL_Event event;
    mouseClicked = false;   //We'll soon know if mouse was clicked
    while (SSDL_PollEvent (event))
        switch (event.type)
        {
        case SDL_QUIT:            SSDL_DeclareQuit();
                                  break;
        case SDL_KEYDOWN:         if (SSDL_IsKeyPressed (SDLK_ESCAPE))
                                      SSDL_DeclareQuit();
                                  break;
        case SDL_MOUSEBUTTONDOWN: mouseClicked = true; //It was!
                                  break;
        }
}
//and the following in main:
while (SSDL_IsNextFrame ())
{
    bool mouseWasClicked;
    myEventHandler (mouseWasClicked);
    if (mouseWasClicked) toggleSound ();
    ...
}
// 示例 12-2
// 创建你自己的事件处理器
```

这种思维方式——**事件驱动**——是 Windows、iOS 和 Android 等重要操作系统编程的核心。

## 冷却时间和生命周期

假设我们希望某个效果在事件发生后持续片刻。也许在鼠标点击创建了一个视觉效果后，它应该存在一秒钟（它的“生命周期”），然后消失。或者，无论你点击得多么疯狂，BFG 在再次开火前必须等待一段时间——一个“冷却”期。

我们将使用一个整数 `framesLeftTillItsOver`，当鼠标被点击时，它会被设置为你想要延迟的帧数。

这种推理方式是行不通的：

```
while SSDL_IsNextFrame ()
    handle events
    SSDL_RenderClear ()
    draw things
    if framesLeftTillItsOver == 0 && mouseWasClicked
        draw the visual effect
```

当你绘制效果时，`SSDL_RenderClear` 会在下一次迭代中将其擦除！

我们必须区分*改变*视觉效果的状态（从开到关）和*绘制*它；它们是不同的操作。以下方法可行：

```
while SSDL_IsNextFrame ()
    handle events
    SSDL_RenderClear ()
    draw things including, if it's on, the visual effect
        (consider it to be on if framesLeftTillItsOver > 0)
    if effect is on (that is, framesLeftTillItsOver > 0)
        -- framesLeftTillItsOver; //1 frame closer to disappearance
    else if mouseWasClicked
        framesLeftTillItsOver = HOWEVER MANY FRAMES WE WANT IT TO LAST
```

### 提示

作为一条经验法则，在主动画循环中应包含三个独立的部分：处理事件、绘制画面和更新变量。它们的执行顺序并不重要，因为最终都会完成；关键在于不要在更新部分进行绘制，也不要在绘制部分检查事件，以此类推。

在示例 12-3 中，当你点击鼠标时，程序会在点击位置放置一个飞溅图像。一秒钟后，该图像消失，你可以再次点击。

```c
//Program that makes a splat wherever you click
//      -- from _C++ for Lazy Programmers_
#include "SSDL.h"
void myEventHandler (bool& mouseClicked);
int main (int argc, char** argv)
{
    SSDL_SetWindowTitle ("Click the mouse to see and hear a splat; "
                         "hit Esc to end.");
    const SSDL_Sound SPLAT_SOUND =
        SSDL_LoadWAV ("media/445117__breviceps__cartoon-splat.wav");
    //Set up sprite with image and a size, and offset its reference
    // point so it'll be centered on our mouse clicks
    SSDL_Sprite splatSprite = SSDL_LoadImage("media/splat.png");
    enum { SPLAT_WIDTH=50, SPLAT_HEIGHT=50 };
    SSDL_SetSpriteSize  (splatSprite, SPLAT_WIDTH,   SPLAT_HEIGHT);
    SSDL_SetSpriteOffset(splatSprite, SPLAT_WIDTH/2, SPLAT_HEIGHT/2);
    while (SSDL_IsNextFrame ())
    {
        static int framesLeftTillSplatDisappears = 0;
        enum { SPLAT_LIFETIME = 60 };        //It lasts one second
        //Handle events
        bool isMouseClick;
        myEventHandler (isMouseClick);
        //Display things
        SSDL_RenderClear();
        if (framesLeftTillSplatDisappears > 0)
            SSDL_RenderSprite(splatSprite);
        //Update things: process clicks and framesLeft
        if (framesLeftTillSplatDisappears > 0) //if splat is active
            --framesLeftTillSplatDisappears;   // keep counting down
        else if (isMouseClick)      //if not, and we have a click...
        {
            //Reset that waiting time
            framesLeftTillSplatDisappears = SPLAT_LIFETIME;
            //Play splat sound
            SSDL_PlaySound (SPLAT_SOUND);
            SSDL_SetSpriteLocation  //move splat sprite to
                (splatSprite,       // location of mouse click
                 SSDL_GetMouseX(), SSDL_GetMouseY());
        }
    }
    return 0;
}
void myEventHandler (bool& mouseClicked)
{
    //exactly the same as in Example 12-2
}
// 示例 12-3
// 使用指定持续时间的视觉效果：屏幕上的飞溅效果
```

### 练习

1.  改编示例 12-3 中的程序，使其允许同时存在多个飞溅效果：你可以每秒发射一次，但每个飞溅效果持续 5 秒。
2.  *粒子喷泉*是一组持续生成并向各个方向运动的粒子。这是计算机游戏中生成火焰和暴雨的方式。你也可以制作一个气泡喷泉或火花喷泉。让每个粒子从同一位置开始；使用 `SSDL_RenderDrawPoint` 绘制粒子；赋予其一个随机的初始速度；如果你希望它看起来更像火焰，可以使用反向重力：火焰粒子倾向于随时间向上而非向下飞行。最后，当一个粒子存在了若干帧后，将其重置到起始点并重新释放。

## 碰撞

在制作我们自己的游戏之前，还有一件事需要了解：碰撞。

使用 SSDL 精灵实现碰撞非常简单。

| `int SSDL_SpriteHasIntersection(const SSDL_Sprite& a, const SSDL_Sprite& b);` | 返回精灵 `a` 和 `b` 是否重叠 |
| --- | --- |

例如：

```c
if (SSDL_SpriteHasIntersection (robotSprite, playerSprite)
    playerDead = true;
```

使用精灵实现碰撞*确实*简单，但并不总是精确。由于你的精灵很可能有很大一部分是透明的，你可能会发现 SDL 认为两个精灵发生了碰撞，即使它们的可见部分并未接触。任何理性的人都不会认为图 12-2 (a) 中的糖果和万圣节篮子发生了碰撞——但 SSDL 会这么认为。

![图 12-2：精灵之间的碰撞，分别由 `SSDL_SpriteHasIntersection` (a) 和示例 12-4 中基于圆的方法 (b) 评估](img/477913_1_En_12_Fig2_HTML.png)

示例 12-4 中提供了一种廉价且简单的修复方法。我们计算两点之间的距离（通常是精灵的中心点），如果该距离小于我们赋予物体的半径 `aSize` 和 `bSize` 之和，则认为发生了碰撞——也就是说，如果边界圆相交。选择最适合你精灵的方法即可。

```c
bool inCollision (Point2D A, Point2D B, int aSize, int bSize)
{
    float aToBDistance = distance (A.x_, A.y_, B.x_, B.y_);
    return (aToBDistance < aSize + bSize);
}
// 示例 12-4
// 一个基于圆的简单碰撞函数
```

## 大型游戏

本章的其余部分将介绍如何创建街机游戏：首先是我的游戏，然后是你的游戏。

在示例 12-5 到 12-9 中，我制作了一个用篮子接住万圣节糖果的游戏。如果你接住足够多的糖果，你就赢了；错过太多糖果，你就会失败。游戏包含音效、背景、有趣的图形、键盘交互（使用方向键），并且为了展示鼠标的用法，我允许用户切换一个显示错过和接住统计数据的抬头显示器。为了说明如何指定效果的持续时间，当你接住糖果时，会短暂出现一个漂浮的“Yum!”消息。输出结果如图 12-3 所示。

```cpp
//程序：接住万圣节掉落的糖果
//      -- 摘自《懒人学 C++》
#include  //用于 sqrt
#include "SSDL.h"
//屏幕尺寸和屏幕位置
enum {SCREEN_WIDTH=675, SCREEN_HEIGHT=522}; //背景尺寸
enum {CANDY_START_HEIGHT = 15};  //糖果开始掉落的高度
enum {MARGIN             = 25};  //移动物体距离屏幕左右边缘
// 的最小距离
enum {BOTTOM_LINE        = 480}; //在说明和启动画面中
// 最后一行文字打印的位置
//重要物体的尺寸
enum { CANDY_WIDTH  = 60, CANDY_HEIGHT  = 20 };
enum { BASKET_WIDTH = 70, BASKET_HEIGHT = 90 };
//在获胜或失败前可以接到或错过的糖果数量
enum {MAX_CAUGHT         = 10,  MAX_MISSED= 10};
//如果修改此值，请同时修改
// printInstructions 函数
// 因为其中指定了该值
//启动画面和接/漏统计的字体
enum {SMALL_FONT_SIZE  = 12,
MEDIUM_FONT_SIZE = 24,
LARGE_FONT_SIZE  = 36};
const SSDL_Font SMALL_FONT
= SSDL_OpenFont ("media/Sinister-Fonts_Werewolf-Moon/Werewolf Moon.ttf",
SMALL_FONT_SIZE);
const SSDL_Font MEDIUM_FONT
= SSDL_OpenFont ("media/Sinister-Fonts_Werewolf-Moon/Werewolf Moon.ttf",
MEDIUM_FONT_SIZE);
const SSDL_Font LARGE_FONT
= SSDL_OpenFont ("media/Sinister-Fonts_Werewolf-Moon/Werewolf Moon.ttf",
LARGE_FONT_SIZE);
//胜利/失败信息距离屏幕左侧的距离
enum { FINAL_SCREEN_MESSAGE_OFFSET_X = 40 };
//背景
const SSDL_Image BKGD_IMAGE
= SSDL_LoadImage("media/haunted-house.jpg");
//音效和音乐
const SSDL_Music BKGD_MUSIC
= SSDL_LoadMUS("media/159509__mistersherlock__halloween-graveyd-short.mp3");
const SSDL_Sound THUNK_SOUND
= SSDL_LoadWAV("media/457741__osiruswaltz__wall-bump-1.wav");
const SSDL_Sound DROP_SOUND
= SSDL_LoadWAV("media/388284__matypresidente__water-drop-short.wav");
//结构体
struct Point2D { int x_=0, y_=0; };
using Vector2D = Point2D;
struct Object
{
Point2D     loc_;
int         rotation_      = 0;
Vector2D    velocity_;
int         rotationSpeed_ = 0;
SSDL_Sprite sprite_;
};
//主程序调用的主要函数
bool playGame            ();
//与用户交互的启动/结束画面
void printInstructions   ();
void displayVictoryScreen();
void displayDefeatScreen ();
int main (int argc, char** argv)
{
//设置窗口和字体
SSDL_SetWindowTitle ("接住掉落的糖果");
SSDL_SetWindowSize  (SCREEN_WIDTH, SCREEN_HEIGHT);
//准备音乐
SSDL_VolumeMusic (int (MIX_MAX_VOLUME * 0.1));
SSDL_PlayMusic   (BKGD_MUSIC);
//初始启动画面
printInstructions ();
//游戏本体
bool isVictory = playGame ();
//结束画面：胜利或失败
SSDL_RenderClear (BLACK);
SSDL_HaltMusic   ();
if (isVictory) displayVictoryScreen ();
else           displayDefeatScreen  ();
SSDL_RenderTextCentered("点击鼠标结束",
SCREEN_WIDTH/2, BOTTOM_LINE, SMALL_FONT);
SSDL_WaitMouse();              //因为如果等待按键，很可能
// 在到达此行时左右方向键仍被按下
// 导致永远无法读取最终信息
return 0;
}
//// 与用户交互的启动/结束画面 ////
void printInstructions ()
{
enum { LINE_HEIGHT = 40 };
SSDL_SetRenderDrawColor (WHITE);
SSDL_RenderTextCentered ("用篮子接住 10 个糖果",
SCREEN_WIDTH/2,              0, MEDIUM_FONT);
SSDL_RenderTextCentered("即可获胜",
SCREEN_WIDTH/2, LINE_HEIGHT   , MEDIUM_FONT);
SSDL_RenderTextCentered ("错过 10 个糖果",
SCREEN_WIDTH/2, LINE_HEIGHT*3 , MEDIUM_FONT);
SSDL_RenderTextCentered("下一个就是你",
SCREEN_WIDTH/2, LINE_HEIGHT*4 , MEDIUM_FONT);
SSDL_RenderTextCentered ("使用方向键移动",
SCREEN_WIDTH/2, LINE_HEIGHT*6 , MEDIUM_FONT);
SSDL_RenderTextCentered("左右移动",
SCREEN_WIDTH/2, LINE_HEIGHT*7 , MEDIUM_FONT);
SSDL_RenderTextCentered ("点击鼠标",
SCREEN_WIDTH/2, LINE_HEIGHT*9 , MEDIUM_FONT);
SSDL_RenderTextCentered("切换统计显示",
SCREEN_WIDTH/2, LINE_HEIGHT*10, MEDIUM_FONT);
SSDL_RenderTextCentered ("按任意键继续",
SCREEN_WIDTH/2, BOTTOM_LINE,    SMALL_FONT);
SSDL_WaitKey      ();
}
void displayVictoryScreen ()
{
//音效和图片
static const SSDL_Sound VICTORY_SOUND
= SSDL_LoadWAV("media/342153__robcro6010__circus-theme-short.wav");
SSDL_PlaySound(VICTORY_SOUND);
static const SSDL_Image GOOD_PUMPKIN
= SSDL_LoadImage("media/goodPumpkin.png");
SSDL_RenderImage(GOOD_PUMPKIN, SCREEN_WIDTH / 4, 0);
//胜利信息
SSDL_SetRenderDrawColor(WHITE);
SSDL_RenderText ("好耶！"  ,
FINAL_SCREEN_MESSAGE_OFFSET_X, SCREEN_HEIGHT/4,
LARGE_FONT);
enum { LINE_DISTANCE_Y = 96 }; //任意选择的数值...
SSDL_RenderText ("你赢了！",
FINAL_SCREEN_MESSAGE_OFFSET_X,
SCREEN_HEIGHT/4+LINE_DISTANCE_Y,
LARGE_FONT);
}
void displayDefeatScreen ()
{
//音效和图片
static const SSDL_Sound DEFEAT_SOUND
= SSDL_LoadWAV("media/326813__mrose6__echoed-screams-short.wav");
SSDL_PlaySound(DEFEAT_SOUND);
static const SSDL_Image SAD_PUMPKIN
= SSDL_LoadImage("media/sadPumpkin.png");
SSDL_RenderImage(SAD_PUMPKIN, SCREEN_WIDTH / 4, 0);
//失败信息
SSDL_SetRenderDrawColor (WHITE);
SSDL_RenderText ("哦，不！", FINAL_SCREEN_MESSAGE_OFFSET_X,
SCREEN_HEIGHT/4, LARGE_FONT);
}
示例 12-5
接糖果程序，第 1 部分（共 5 部分）
```

# 掉落糖果游戏程序文档

到目前为止，我们已经有了程序的大致框架。我在 `Object` 结构体中放入了大量信息：位置、速度、精灵信息和旋转角度。有些信息并非总是必需的——例如，只有糖果会旋转——但只使用一种 `Object` 类型能让事情更简单。

## 对象初始化

### 示例 12-6：掉落糖果程序，第 2 部分，共 5 部分

```cpp
///////////////////// 初始化 /////////////////////////
void resetCandyPosition(Object& candy);
void initializeObjects (Object& basket, Object& candy, Object& yumMessage)
{
    //加载那些图片
    SSDL_SetSpriteImage(candy.sprite_,
                        SSDL_LoadImage("media/candy.png"));
    SSDL_SetSpriteImage(basket.sprite_,
                        SSDL_LoadImage("media/jack-o-lantern.png"));
    SSDL_SetSpriteImage(yumMessage.sprite_,
                        SSDL_LoadImage("media/yum.png"));
    //两个图片尺寸不对；我们调整它们的大小。
    SSDL_SetSpriteSize (candy.sprite_,   CANDY_WIDTH,  CANDY_HEIGHT);
    SSDL_SetSpriteSize (basket.sprite_, BASKET_WIDTH, BASKET_HEIGHT);
    //移动它们，使其居中于我们设定的坐标
    SSDL_SetSpriteOffset(candy.sprite_,
                         CANDY_WIDTH/2,  CANDY_HEIGHT/2);
    SSDL_SetSpriteOffset(basket.sprite_,
                         BASKET_WIDTH/2, BASKET_HEIGHT/2);
    //将对象放在它们的起始位置
    basket.loc_.x_ = SCREEN_WIDTH / 2;
    basket.loc_.y_ = SCREEN_HEIGHT - BASKET_HEIGHT/2;
    SSDL_SetSpriteLocation(basket.sprite_,
                           basket.loc_.x_, basket.loc_.y_);
    resetCandyPosition(candy);
    //在我们创建 yumMessage 之前，不关心它的位置
    //然后设置速度
    //篮子的速度要等到我们检查输入后才能确定
    enum { CANDY_SPEED = 11 };            //每帧 11 像素，垂直向下
    candy.velocity_.y_ = CANDY_SPEED;     //每帧 11 像素垂直向下
    //提高速度以加快游戏节奏
    yumMessage.velocity_ = { 1, -1 };     //向右上方移动
    //以及旋转速度
    candy.rotationSpeed_ = 1;             //糖果轻微旋转
}
```

## 对象渲染与统计

### 对象渲染与统计函数说明

`resetCandyPosition` 将糖果置于屏幕顶部，并随机设置 `X` 坐标。它在 `initializeObjects` 中被调用，并在 `handleCatchingCandy` 和 `handleMissingCandy` 中再次被调用。

`renderStats` 在两个黑色框上打印你接住或错过的糖果数量，这些框使统计数据更易于阅读。

### 示例 12-7：掉落糖果程序，第 3 部分，共 5 部分

```cpp
//////////////// 移动世界中的对象 ///////////////////
void resetCandyPosition (Object& candy)  //当需要掉落
//另一颗糖果时...
{
    //将其放在一个随机的 `X` 位置
    candy.loc_.x_ = MARGIN + rand() % (SCREEN_WIDTH - MARGIN);
    candy.loc_.y_ = CANDY_START_HEIGHT;    //在屏幕顶部
    SSDL_SetSpriteLocation(candy.sprite_, candy.loc_.x_, candy.loc_.y_);
}

void moveObject(Object& object)
{
    object.loc_.x_ += object.velocity_.x_; //每帧，按指定方式
    object.loc_.y_ += object.velocity_.y_; //  移动对象
    SSDL_SetSpriteLocation(object.sprite_, object.loc_.x_, object.loc_.y_);
    //...并按指定方式旋转
    object.rotation_ += object.rotationSpeed_;
    object.rotation_ %= 360;               //角度不应超过 360
    SSDL_SetSpriteRotation(object.sprite_, object.rotation_);
}

void moveBasket(Object& basket, int basketSpeed)
{
    //让用户使用左右箭头键移动篮子
    if (SSDL_IsKeyPressed (SDLK_LEFT )) basket.loc_.x_ -= basketSpeed;
    if (SSDL_IsKeyPressed (SDLK_RIGHT)) basket.loc_.x_ += basketSpeed;
    //..但不要让用户碰到屏幕边缘
    if (basket.loc_.x_ < MARGIN)
        basket.loc_.x_ = MARGIN;
    else if (basket.loc_.x_ > SCREEN_WIDTH - MARGIN)
        basket.loc_.x_ = SCREEN_WIDTH - MARGIN;
    //将我们在 `X` 轴上的更改告知精灵
    SSDL_SetSpriteLocation(basket.sprite_,
                           basket.loc_.x_, basket.loc_.y_);
}
```

### 移动函数说明

`moveObject` 在糖果和“Yum!”消息上都会被调用，因为它们都会自行移动。玩家控制篮子，因此需要单独的 `moveBasket` 函数。`moveBasket` 使用 `SSDL_IsKeyPressed` 检查左右箭头键的状态，并相应地移动篮子，同时通过 `MARGIN` 确保它不会移出屏幕。

## 碰撞与事件处理

### 示例 12-8：掉落糖果程序，第 4 部分，共 5 部分

```cpp
//////// 当糖果被接住或错过时发生的情况 ////////
//一些我们经常需要的数学函数...
int sqr(int num) { return num * num; }
double distance(Point2D a, Point2D b)
{
    return sqrt(sqr(b.x_ - a.x_) + sqr(b.y_ - a.y_));
}

//圆形碰撞检测，更适合近似圆形的对象
bool inCollision(Point2D a, Point2D b, int aSize, int bSize)
{
    return (distance(a, b) < (aSize + bSize) / 2.0);
}

bool handleCatchingCandy (Object basket, Object& candy, Object& yumMessage,
                          int& numberCaught)
{
    bool caught = inCollision (basket.loc_, candy.loc_,
                               BASKET_WIDTH, CANDY_WIDTH);
    if (caught)
    {
        ++numberCaught;
        SSDL_PlaySound (CATCH_SOUND);
        resetCandyPosition (candy);
        yumMessage.loc_ = basket.loc_;
        SSDL_SetSpriteLocation(yumMessage.sprite_,
                               yumMessage.loc_.x_, yumMessage.loc_.y_);
    }
    return caught;
}

void handleMissingCandy (Object& candy, int& numberMissed)
{
    if (candy.loc_.y_ > SCREEN_HEIGHT)
    {
        SSDL_PlaySound (DROP_SOUND);
        ++numberMissed;
        resetCandyPosition (candy);
    }
}
```

### 碰撞处理说明

如果篮子和糖果发生碰撞，`handleCatchingCandy` 会将糖果重置到屏幕顶部；将“Yum!”消息定位在篮子所在的位置；并返回 `true`，以便 `main` 函数知道要启动倒计时 `framesLeftTillYumDisappears`，使“Yum!”消息保持可见一秒钟。

如果糖果掉到屏幕底部——即被错过——`handleMissingCandy` 会将糖果重置到屏幕顶部。无论哪种情况，统计数据都会相应更新。

## 游戏主循环

### 示例 12-9：接糖果程序，第 5 部分，共 5 部分

```cpp
///////////////////// 事件处理 /////////////////////
void myEventHandler(bool& mouseClicked)
{
    SSDL_Event event;
    while (SSDL_PollEvent(event))
        switch (event.type)
        {
        case SDL_QUIT:            SSDL_DeclareQuit(); break;
        case SDL_KEYDOWN:         if (SSDL_IsKeyPressed(SDLK_ESCAPE))
                                      SSDL_DeclareQuit();
                                  break;
        case SDL_MOUSEBUTTONDOWN: mouseClicked = true;
        }
}

///// ** 游戏本体 ** ////
bool playGame ()
{
    bool isVictory          = false;      // 赢了吗？还没有
    bool isDefeat           = false;      // 输了吗？还没有
    bool letsDisplayStats   = true;       // 是否在屏幕上显示统计信息？
    //  目前是
    int numberCaught = 0,                 // 目前没有糖果被接住
        numberMissed = 0;                 //  或错过

    // 初始化精灵
    Object basket, candy, yumMessage;
    initializeObjects (basket, candy, yumMessage);

    // 主游戏循环
    while (SSDL_IsNextFrame () && ! isVictory && ! isDefeat)
    {
        enum {FRAMES_FOR_YUM_MESSAGE = 60};
        static int framesLeftTillYumDisappears = 0;

        // 处理输入事件
        bool mouseClick = false; myEventHandler (mouseClick);
        if (mouseClick) letsDisplayStats = !letsDisplayStats;

        // 显示场景
        SSDL_RenderImage(BKGD_IMAGE, 0, 0);
        renderObjects (basket, candy, yumMessage,
                       framesLeftTillYumDisappears>0);
        if (letsDisplayStats) renderStats (numberCaught, numberMissed);

        // 更新：
        // 移动场景中的对象
        enum { BASKET_SPEED = 7 };    // 每帧移动 7 像素，向左或向右
        moveBasket(basket, BASKET_SPEED);
        moveObject(candy); moveObject(yumMessage);

        // 接住糖果了吗？
        if (handleCatchingCandy(basket, candy, yumMessage, numberCaught))
            framesLeftTillYumDisappears = FRAMES_FOR_YUM_MESSAGE;
        if (numberCaught >= MAX_CAUGHT)
            isVictory = true;
        else                                  //...或者它移出屏幕了？
        {
            handleMissingCandy (candy, numberMissed);
            if (numberMissed >= MAX_MISSED)
                isDefeat = true; // 你输了！
        }

        // 更新“好吃！”消息
        if (framesLeftTillYumDisappears > 0)  // 如果 `yumMessage` 处于激活状态
            --framesLeftTillYumDisappears;    //  持续倒计时
    }
    return isVictory;
}
```

### 游戏循环说明

当游戏胜利或失败时，主循环停止。它分为事件处理部分、显示部分和更新部分。在事件处理部分，以下语句

```cpp
if (mouseClick) letsDisplayStats = ! letsDisplayStats;
```

会在你点击鼠标时，切换是否在屏幕上显示统计信息。“好吃！”消息的处理被合理地分散了：它像其他对象一样被显示，但其生命周期在更新部分持续倒计时。

![万圣节糖果游戏运行中](../images/477913_1_En_12_Chapter/477913_1_En_12_Fig3_HTML.jpg)

图 12-3 万圣节糖果游戏运行中

### 防虫指南

*   **你有一个本应显示一段时间的功能，但从未出现。** 类似于本章前面提到的“啪叽”效果。也许你的代码看起来像这样：

```c
    while (SSDL_IsNextFrame ())
    {
    ...
    if (mouseClick)
    {
    framesLeftTillSplatDisappears = SPLAT_LIFETIME;
    while (framesLeftTillSplatDisappears > 0)
    {
    //显示啪叽效果
    --framesLeftTillSplatDisappears;
    }
    }
    ...
    }
```

它确实显示了——一遍又一遍，直到`framesLeftTillSplatDisappears`变为 0——但这一切都发生在 1/60 秒内！它显示得太快，你根本来不及看到。

问题在于适应这种新的事件驱动思维方式。我们不希望程序一次性完成啪叽效果的所有显示，然后进入下一个 1/60 秒；我们希望它设置好显示，然后让帧在发生其他事情（包括用户看到啪叽效果）的过程中流逝。

一个好的经验法则是**避免在主动画循环内部循环执行一个需要耗时的动作**。只需设置好它，然后让主循环通过后续帧来更新它。

另一个好规则来自设计啪叽程序时的提示：**保持主循环各部分的独立性**：先处理事件，然后显示，最后进行更新。

所以修复这个程序的一种方法是：

```c
    while (SSDL_IsNextFrame ())
    {
    //事件处理部分
    ...
    if (mouseClick)
    framesLeftTillSplatDisappears = SPLAT_LIFETIME;
    ...
    //显示部分
    //  显示啪叽效果
    ...
    //更新部分
    --framesLeftTillSplatDisappears;
    ...
    }
```

*   **你无法让一个新功能正常工作。** 尝试一个确实能工作的程序（来自教材或网络的示例程序，或者你之前做过的程序，甚至是一个只有空`main`的程序），然后逐步修改，直到它变成你的新程序。

*   **你刚添加了一个新功能，现在什么都不工作了。** 这里有一些建议：
    *   如第 1 章所述：**保留备份轨迹**，在进行更改时，复制整个文件夹作为备份。这样，如果出现问题，精灵无法显示，你可以回退到早期版本。这比抓耳挠腮有趣多了。
    *   **从行为异常的函数中删除所有代码。** 然后恢复一半代码。如果异常行为再次出现，只恢复四分之一；如果没有，则添加更多代码。持续进行，直到你找出问题所在的行。
    *   **测试到毁灭。** 如果我完全无法找出问题所在，我会复制一份文件夹（可能命名为“ttd”），再备份一份副本，然后删除代码，特别是那些我认为与错误无关的代码。错误还在吗？如果是，重复此过程，仍然保留备份，直到程序变得非常简短，只剩下错误本身。如果不是，我们可能已经找到了问题！还是太复杂？回到上一个有错误的备份，只移除部分之前导致错误消失的代码。无论你做什么，你都在逐步逼近有问题的代码。
    *   有时我会将代码缩减到两到三行，并确定问题是编译器错误。这种情况确实会发生。（然后我会换一种方式编写程序。）如果结果证明是个愚蠢的错误，我很高兴解决了问题，而不是因为犯了个低级错误而自责。

*   **识别版本之间的差异。** 也许一个版本有你想要的功能，但也有你不想要的错误。一份精确的差异报告可以帮助你缩小关注范围。在 Unix 中，`diff file1 file2`会列出不同的行。在 Windows 中，**WinDiff**是微软提供的一个出色程序（你可能已经有了），功能相同。两者都适用于单个文件或整个文件夹。

*   **向一个能真正倾听的人——一只鸭子——讲述问题。** 也许如果你向专家解释你的问题，问题就会变得清晰。当然，但如果身边没有专家呢？那就对着一只橡皮鸭说话——认真的。详细解释问题。在解释的过程中，你可能会找到解决方案。**橡皮鸭调试法**是真实存在的，目前甚至有自己的网站（[https://rubberduckdebugging.com/](https://rubberduckdebugging.com/)）。

更多提示，请回顾第 9 章末尾的“防虫指南”部分。

### 练习

在以下及后续练习中，请提前规划，如果出现问题，请使用调试器。

1.  让那些球弹跳起来，就像第 11 章那样……并用鼠标控制屏幕上的一个小玩家。躲避弹跳的球。
2.  制作一个太空游戏：一架 UFO 从头顶飞过，投下导弹，而你则进行反击。你需要一个导弹数组。
3.  制作一个游乐场打鸭子游戏的版本。为了增加趣味性，你可以让导弹速度变慢（从准星直线飞向鸭子，但需要一秒钟才能到达）。
4.  制作一把可以旋转的枪，将其放在屏幕中央，射击从随机方向出现的坏人。
5.  制作你自己的游戏，可以是现有街机游戏的复制品，也可以是你自己的想法。

脚注 1