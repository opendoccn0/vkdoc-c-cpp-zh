# 11. 使用 `struct` 和精灵进行动画

是时候制作一些动画了。我们需要一些新特性。

## `struct`

**结构体**是一种打包信息的方式。

```
struct 
{
*
};
```

例如，这是一个我们一直需要的类型：几何点。它有两个部分，x 和 y。

```
struct Point2D
{
    int x_, y_;
};
```

（末尾的 `_` 是一种约定，表示“其他东西的成员”。我们将在第 16 章了解为什么值得这样做。）

这个版本更好：我们将默认值直接构建到 `struct` 中。0 是一个很好的默认值。

```
struct Point2D
{
    int x_=0, y_=0;
};
```

现在我们可以使用新类型声明点：

```
Point2D myCircleLoc; // 一个移动的圆的位置。它的 x_
// 和 y_ 成员都是 0，因为我们将其设为默认值
```

你可以像初始化数组一样初始化 `struct`：使用初始化列表。

```
Point2D myCircleLoc = {0, 5}; // 从位置 x_=0, y_=5 开始。
// 如果愿意，可以省略 =
Point2D otherLoc    = {3};    // 将 x_ 覆盖为 3；y_ 变为 0
```

要访问 `Point2D` 的各个部分，请使用“ . ”：

```
myCircleLoc.x_ += AMOUNT_TO_MOVE_X;
myCircleLoc.y_ += AMOUNT_TO_MOVE_Y;
SSDL_RenderDrawCircle (myCircleLocation.x_, myCircleLocation.y_,
                       RADIUS);
```

这样就完成了。

为什么要有 `struct`？

*   **清晰性**。将一个点视为一个点，比视为一个 X 和一个 Y 更容易理解。
*   **更短的参数列表**。你用于检测鼠标点击是否在矩形内的函数不再需要 6 个参数，例如：

    ```
    bool containsClick (int x, int y,
                        int xLeft, int xRight,
                        int yTop,  int yBottom);
    ```

    而是只需要 3 个，例如：

    ```
    bool containsClick (Point2D p,
                        Point2D upperLeft, Point2D lowerRight);
    ```

*   **结构体数组**。假设你想在你的世界中拥有多个对象（这似乎很有可能！）。每个对象都有一个 X, Y 位置。如何创建这些对象的数组？将 X 和 Y 打包成一个 `Point2D`，然后创建该类型的数组：

    ```
    Point2D myObjects[MAX_OBJECTS];
    ```

    要初始化它们，你可以使用 `{}` 初始化列表：

    ```
    Point2D myObjects[MAX_OBJECTS] = {};
    // 使用默认值：每个点都是 {0, 0}
    ```

    或者

    ```
    Point2D myObjects[MAX_OBJECTS] = {{1, 5}, {2, 3}};
    // 指定每个点
    ```

示例 11-1 使用了这个新类型。输出如图 11-1 所示。

![../images/477913_1_En_11_Chapter/477913_1_En_11_Fig1_HTML.jpg](img/477913_1_En_11_Fig1_HTML.jpg)

图 11-1

阶梯程序

```
// 绘制阶梯的程序
//              -- 摘自《C++ for Lazy Programmers》
#include "SSDL.h"
struct Point2D  // 用于保存二维点的结构体
{
    int x_, y_;
};
int main (int argc, char** argv)
{
    // 设置
    enum {WINDOW_WIDTH=400, WINDOW_HEIGHT=200};
    SSDL_SetWindowSize  (WINDOW_WIDTH, WINDOW_HEIGHT);
    SSDL_SetWindowTitle ("阶梯示例：按任意键结束");
    enum {MAX_POINTS        = 25};
    enum {STAIR_STEP_LENGTH = 15};
    Point2D myPoints [MAX_POINTS];
    int x = 0;                          // 从左下角开始
    int y = WINDOW_HEIGHT-1;            // 屏幕底部
    for (int i = 0; i < MAX_POINTS; ++i) // 用点填充数组
    {
        myPoints[i].x_ = x;
        myPoints[i].y_ = y;
        // 在迭代 0 时，向上移动（改变 Y）
        // 在迭代 1 时，向右移动
        // 然后向上，然后向右，然后向上...
        if (i%2 == 0)                  // 如果 i 是偶数...
            y -= STAIR_STEP_LENGTH;
        else
            x += STAIR_STEP_LENGTH;
    }
    for (int i = 0; i < MAX_POINTS-1; ++i) // 显示阶梯
        // 最后一次迭代绘制从点 i 到点 i+1 的线...
        // 这就是我们提前一点停止的原因。
        // 我们不想引用（不存在的）点 # MAX_POINTS。
        SSDL_RenderDrawLine (   myPoints[i  ].x_, myPoints[i  ].y_,
                                myPoints[i+1].x_, myPoints[i+1].y_);
    SSDL_WaitKey();
    return 0;
}
```

示例 11-1
阶梯程序，演示 `struct Point2D`

### 酷炫的 `struct` 技巧

初始化列表在 `struct` 中比在数组中更灵活。

```
myPoint = {5,5};      // 可以随时使用 = 和 {} 初始化器，
                       // 与数组不同
doSomethingWithPoint ({10,10}); // 或者将其作为参数传递

struct Box
{
    Point2D upperLeft_, Point2D lowerRight_;
};

bool containsClick (Point2D where, Box boundingBox);
...
containsClick(mousePoint, {{5,5},{10,10}});
// 期望第二个参数是 Box？这里有一个！
// Box 是两个 Point2D，所以这样可行。
```

### 练习

1.  编写并测试前面给出的 `containsClick` 函数（接受 `Point2D` 和 `Box` 的那个）。

2.  创建一个 `Point2D` 数组，并使用以下函数设置每个元素的值：

    ```
    Point2D pickRandomPoint (int range)
    {
        Point2D where;
        where.x_ =
            rand()%range + rand()%range + rand()%range;
        where.y_ =
            rand()%range + rand()%range + rand()%range;
        return where;
    }
    ```

    将它们绘制出来，并注意：它们分布均匀吗？这展示了当你对随机数求和时会发生什么。

## 用 `struct` 和 `while` 制作电影

想想电影是怎么制作的。你看到一帧又一帧的静止画面，但它们切换得如此之快，以至于看起来像是一幅连续、运动的图像。

我们将做同样的事情。真正的电影有特定的速度——每秒帧数——因此运动速率始终相同。我们也会告诉 C++ 保持恒定的帧率。

这是一个粗略的版本：

```cpp
SSDL_SetFramesPerSecond (70); //可以更改此值，
//  或者保持默认的 60
while (SSDL_IsNextFrame ())
{
    SSDL_DefaultEventHandler ();
    SSDL_RenderClear ();       //首先，擦除上一帧
    //显示内容（绘制形状和图像、打印文本等）
    //如果需要，更新变量
    //获取输入，如果相关的话...
}
```

`SSDL_IsNextFrame` 会等待足够的时间过去，以便进入我们电影中的下一帧。它还会刷新屏幕。除非我们使用 `SSDL_SetFramesPerSecond` 更改，否则它将每秒执行 60 帧。如果用户试图通过关闭窗口或按 Escape 键退出，`SSDL_IsNextFrame` 会返回 `false`，循环结束。

但是，必须有东西来检查这些退出消息。之前，我们使用了 `SSDL_WaitKey`、`SSDL_WaitMouse` 和 `SSDL_Delay`，它们各自检查特定事件：前两个检查按键或鼠标点击，而所有三个都检查退出消息。既然我们现在没有使用它们，就必须有其他东西来检查退出消息。

这个“其他东西”就是 `SSDL_DefaultEventHandler`。代码如下：

```cpp
void SSDL_DefaultEventHandler ()
{
    SDL_Event event;
    while (SSDL_PollEvent (event))
        switch (event.type)
        {
            case SDL_QUIT:    //点击了窗口上的 X？让我们退出
                SSDL_DeclareQuit(); break;
            case SDL_KEYDOWN: //用户按了 Escape？让我们退出
                if (SSDL_IsKeyPressed (SDLK_ESCAPE)) SSDL_DeclareQuit();
        }
}
```

`SDL_Event` 是一个 `struct`，用于存储 SDL 能识别的任何类型事件的信息。`SSDL_PollEvent` 获取下一个可用事件（如果有的话），如果没有则返回失败；但如果找到了一个事件，它会将信息存储在 `event` 中，然后 `switch` 语句决定如何处理它。

让我们在一个程序（示例 11-2）中使用它，让一个球在屏幕上左右移动——呜呼！输出如图 11-2 所示。

![../images/477913_1_En_11_Chapter/477913_1_En_11_Fig2_HTML.jpg](img/477913_1_En_11_Fig2_HTML.jpg)

图 11-2

一个在屏幕上左右移动的球

```cpp
//程序：让一个圆在屏幕上左右移动
//              -- 为《懒人学 C++》编写
#include "SSDL.h"
enum {RADIUS = 20};     //球的半径和速度
enum {SPEED  =  5};     // ...每帧移动 5 个像素
enum class Direction { LEFT=-1, RIGHT=1 };
//为什么左是 -1？因为向左意味着向负方向移动。
//请参见主循环中更新 ball.x_ 的位置，了解这是如何工作的
struct Point2D
{
    int x_=0, y_=0;
};
struct Ball             //一个球包含 X、Y 坐标位置，
{                       //以及一个方向：左或右
    Point2D   location_;
    Direction direction_;
};
int main (int argc, char** argv)
{
    SSDL_SetWindowTitle ("左右移动的球示例。"
                         "按 Esc 退出。");
    //初始化球的位置、大小、移动速率和方向
    Ball ball;
    ball.location_.x_ = SSDL_GetWindowWidth ()/2;
    ball.location_.y_ = SSDL_GetWindowHeight()/2;
    ball.direction_   = Direction::RIGHT;
    enum { FRAMES_PER_SECOND = 70 };
    SSDL_SetFramesPerSecond(FRAMES_PER_SECOND);
    while (SSDL_IsNextFrame ())
    {
        SSDL_DefaultEventHandler ();
        //*** 显示内容 ***
        SSDL_RenderClear ();    //首先，擦除上一帧
        //然后绘制球
        SSDL_RenderDrawCircle (ball.location_.x_, ball.location_.y_,
                               RADIUS);
        //更新变量
        //根据速度和当前方向更新球的 x 坐标
        ball.location_.x_ += int(ball.direction_)*SPEED;
        //如果球移出屏幕，反转其方向
        if      (ball.location_.x_ >= SSDL_GetWindowWidth())
            ball.direction_ = Direction::LEFT;
        else if (ball.location_.x_ <                      0)
            ball.direction_ = Direction::RIGHT;
    }
    return 0;
}
```

示例 11-2
一个在屏幕上左右移动的球

如果我们想要多个物体移动呢？我们可以有一个 `Ball` 数组，并使用 `for` 循环来初始化它们、显示它们等等。

`main` 函数变得有点长了，所以为了遵循“每个函数不超过一屏代码”的原则，我将把几个任务放到它们自己的函数中。示例 11-3 的输出如图 11-3 所示。

![../images/477913_1_En_11_Chapter/477913_1_En_11_Fig3_HTML.jpg](img/477913_1_En_11_Fig3_HTML.jpg)

图 11-3

一个包含多个移动球的示例

# 示例 11-3：多个移动球

```cpp
//程序：让多个圆在屏幕上左右移动
//              -- 为《懒人学 C++》编写
#include "SSDL.h"
enum {RADIUS = 20};     //球的半径和速度
enum {SPEED  =  5};     // ...每帧移动 5 个像素
enum class Direction { LEFT=-1, RIGHT=1 };
//为什么左是 -1？因为向左意味着向负方向移动。
//请参见主循环中更新 ball.x_ 的位置，了解这是如何工作的
struct Point2D
{
    int x_=0, y_=0;
};
struct Ball             //一个球包含 X、Y 坐标位置，
{                       //以及一个方向：左或右
    Point2D   location_;
    Direction direction_;
};
//Ball 函数
void initializeBalls (      Ball balls[], int howMany);
void drawBalls       (const Ball balls[], int howMany);
void moveBalls       (      Ball balls[], int howMany);
void bounceBalls     (      Ball balls[], int howMany);
int main (int argc, char** argv)
{
    SSDL_SetWindowTitle ("左右移动的球示例。"
                         "按 Esc 退出。");
    //初始化球的位置、大小、移动速率和方向
    enum {MAX_BALLS = 3};
    Ball balls [MAX_BALLS];
    initializeBalls (balls, MAX_BALLS);
    enum {FRAMES_PER_SECOND = 70};
    SSDL_SetFramesPerSecond(FRAMES_PER_SECOND);
    while (SSDL_IsNextFrame ())
    {
        SSDL_DefaultEventHandler ();
        //*** 显示内容 ***
        SSDL_RenderClear ();    //首先，擦除上一帧
        drawBalls (balls, MAX_BALLS);
        //*** 更新内容 ***
        moveBalls (balls, MAX_BALLS);
        bounceBalls(balls, MAX_BALLS); //如果球移出屏幕，
        // 反转其方向
    }
    return 0;
}
//Ball 函数
void initializeBalls (Ball balls[], int howMany)
{
    for (int i = 0; i < howMany; ++i)
    {
        balls[i].location_.x_ = SSDL_GetWindowWidth ()/2;
        balls[i].location_.y_ = SSDL_GetWindowHeight()/2;
        balls[i].direction_   = Direction::RIGHT;
    }
}
void drawBalls (const Ball balls[], int howMany)
{
    for (int i = 0; i < howMany; ++i)
        SSDL_RenderDrawCircle (balls[i].location_.x_,
                               balls[i].location_.y_, RADIUS);
}
void moveBalls (Ball balls[], int howMany)
{
    for (int i = 0; i < howMany; ++i)
        balls[i].location_.x_ += int(balls[i].direction_)*SPEED;
}
void bounceBalls (Ball balls[], int howMany)
{
    for (int i = 0; i < howMany; ++i)
    {
        if (balls[i].location_.x_ >= SSDL_GetWindowWidth())
            balls[i].direction_ = Direction::LEFT;
        else if (balls[i].location_.x_ <  0)
            balls[i].direction_ = Direction::RIGHT;
    }
}
```

## 练习

1.  让球能够向其他方向移动。一个球不再仅仅是一个 `X`、`Y` 坐标位置和一个方向；它现在是一个 `X`、`Y` 坐标位置和一个 `X`、`Y` 方向的速度。每次你通过主循环时，你将根据速度更新位置：

    ```cpp
    for (int i = 0; i < MAX_BALLS; ++i)
    {
        balls[i].location_.x_ +=
            balls[i].velocity_.x_;
        balls[i].location_.y_ +=
            balls[i].velocity_.y_;
    }
    ```

    当碰到左墙或右墙时，速度的 `X` 分量总是反转——如果碰到地板或天花板，速度的 `Y` 分量也是如此。你可以使用 `Point2D` 作为 `velocity_` 的类型，或者为它创建一个新的 `struct`。

    每当球撞到墙壁时，添加音效。

2.  现在让我们添加重力。速度不仅仅在每次撞墙时改变；它在循环的每次迭代中都会改变，如下所示：

    ```cpp
    for (int i = 0; i < MAX_BALLS; ++i)
        balls[i].velocity_.y_-= GRAVITY;
        //根据重力调整速度
    ```

    现在球的运动应该更逼真了。

3.  现在添加摩擦力。每当球撞到墙壁时，它的速度不会完全反转；相反，它会被反转，但会比之前稍微小一点。这将使球在每次碰撞后速度变慢。

# 精灵

圆形已经讲得够多了——让我们来移动图像吧。

我们已经有了图像，但它们只是静止不动。精灵是可移动的图像：它们可以移动、旋转、翻转，以及执行其他操作。以下是基础知识。

创建精灵的方式与创建图像非常相似：

```
SSDL_Sprite mySprite = SSDL_LoadImage ("filename.png");
```

现在，你可以使用 `SSDL_SetSpriteLocation` 设置其位置，并使用 `SSDL_SetSpriteSize` 设置其大小。

这里，我使用精灵将一条鱼放在屏幕中央——也许我打算制作一个视频水族箱——并使用其他精灵函数打印一些关于它的信息。与精灵相关的代码已高亮显示。输出结果见图 11-4。

![../images/477913_1_En_11_Chapter/477913_1_En_11_Fig4_HTML.jpg](img/477913_1_En_11_Fig4_HTML.jpg)

*图 11-4：一个精灵及其当前的一些规格参数*

```cpp
//Program to place a fish sprite on the screen
//              -- from _C++ for Lazy Programmers_
#include "SSDL.h"
int main (int argc, char** argv)
{
    //Set up window characteristics
    enum { WINDOW_WIDTH = 600, WINDOW_HEIGHT = 300 };
    SSDL_SetWindowSize(WINDOW_WIDTH, WINDOW_HEIGHT);
    SSDL_SetWindowTitle ("Sprite example 1\.  Hit Esc to exit.");
    //initialize colors
    const SSDL_Color AQUAMARINE(100, 255, 150); //the water
    //initialize the sprite's image and location
    SSDL_Sprite fishSprite = SSDL_LoadImage("media/zitronen.png");
    SSDL_SetSpriteLocation (fishSprite, WINDOW_WIDTH/2, WINDOW_HEIGHT/2);
    //*** Main loop ***
    while (SSDL_IsNextFrame ())
    {
        //Look for quit messages
        SSDL_DefaultEventHandler ();
        //Clear the screen for a new frame in our "movie"
        SSDL_RenderClear (AQUAMARINE);
        //Draw crosshairs in the center
        SSDL_SetRenderDrawColor (BLACK);
        SSDL_RenderDrawLine (0,              WINDOW_HEIGHT/2,
                            WINDOW_WIDTH,   WINDOW_HEIGHT/2);
        SSDL_RenderDrawLine (WINDOW_WIDTH/2, 0,
                            WINDOW_WIDTH/2, WINDOW_HEIGHT);
        //and print the statistics on the fish
        SSDL_SetCursor (0, 0);  //reset cursor each time or
        // the messages will run off the screen!
        sout << "Sprite info\n";
        sout << "X:\t"
             << SSDL_GetSpriteX     (fishSprite) << '\n';
        sout << "Y:\t"
             << SSDL_GetSpriteY     (fishSprite) << '\n';
        sout << "Width:\t"
             << SSDL_GetSpriteWidth (fishSprite) << '\n';
        sout << "Height:\t"
             << SSDL_GetSpriteHeight(fishSprite) << '\n'\b;
        //Show that fish
        SSDL_RenderSprite (fishSprite);
    }
    return 0;
}
```

*示例 11-4：使用精灵绘制一条鱼的程序*

这条鱼对于屏幕来说太大了。根据程序，它的宽度是 225，高度是 197。我们可以使用 `SSDL_SetSpriteSize` 来调整大小，^(⁴⁰) 得到如图 11-5 所示的结果：

```cpp
enum {FISH_WIDTH = 170, FISH_HEIGHT = 150};
SSDL_SetSpriteSize     (fishSprite, FISH_WIDTH, FISH_HEIGHT);
```

现在我希望它居中。我给定的 `x`、`y` 位置*确实*在中心……但那是图像的左上角。

![../images/477913_1_En_11_Chapter/477913_1_En_11_Fig5_HTML.jpg](img/477913_1_En_11_Fig5_HTML.jpg)

*图 11-5：调整大小后的精灵*

以下是偏移精灵的调用，使其以我们给定的位置点为中心。

```cpp
SSDL_SetSpriteOffset (FISH_SPRITE, FISH_WIDTH/2, FISH_HEIGHT/2);
```

如果它看起来仍然偏离中心，我可以调整数字以获得不同的偏移量。

我不会重复整个程序，但示例 11-5 展示了为调整大小和居中精灵而更改的行。结果如图 11-6 所示。

![../images/477913_1_En_11_Chapter/477913_1_En_11_Fig6_HTML.jpg](img/477913_1_En_11_Fig6_HTML.jpg)

*图 11-6：调整大小并居中后的精灵*

```cpp
int main (int argc, char** argv)
{
    ...
    //Init size and offset. Image is offset so fish looks centered.
    enum {FISH_WIDTH = 170, FISH_HEIGHT = 150};
    SSDL_SetSpriteSize     (fishSprite, FISH_WIDTH, FISH_HEIGHT);
    //This offset looks right on the screen, so I'll use it:
    SSDL_SetSpriteOffset   (fishSprite,
                            FISH_WIDTH/2, int(FISH_HEIGHT*0.45));
    ...
    return 0;
}
```

*示例 11-5：调整大小并居中精灵的代码*

你还可以对精灵执行其他操作：旋转、水平或垂直翻转，或者仅使用原始图像的一部分。（更多内容见表 11-1。）你也可以对它们执行任何可以对图像执行的操作——例如，`SSDL_RenderImage (mySprite)`。这将忽略精灵的其他特性（位置、大小等），仅使用其图像方面。

现在，有了这些知识，你（几乎）可以制作自己的街机游戏了。

### 常用精灵命令

表 11-1 列出了常用精灵命令。完整列表请参见附录 H。

| 函数 | 说明 |
| :--- | :--- |
| `SSDL_Sprite mySprite = SSDL_LoadImage ("image.png");` | 创建精灵 |
| `void SSDL_SetSpriteLocation(SSDL_Sprite& s, int x, int y);` | 设置精灵在屏幕上的位置 |
| `void SSDL_SetSpriteSize(SSDL_Sprite& s, int w, int h);` | 设置精灵大小 |
| `void SSDL_SetSpriteOffset(SSDL_Sprite& s, int x, int y);` | 设置精灵偏移量 |
| `void SSDL_SetSpriteRotation(SSDL_Sprite& s, double angle);` | 设置精灵旋转角度 |
| `void SSDL_RenderSprite(SSDL_Sprite s);` | 在当前位置绘制精灵 |
| `int SSDL_GetSpriteX(SSDL_Sprite s);` | 返回精灵在屏幕上的 `x` 位置 |
| `int SSDL_GetSpriteY(SSDL_Sprite s);` | 返回精灵在屏幕上的 `y` 位置 |

### 防错指南

*   **精灵没有显示出来。** 可能的原因如下：
    *   图像未加载：你找错了文件夹，文件名输入有误，或者使用了损坏或不兼容的图像。
    *   它显示出来了，但位于屏幕之外。从 `SSDL_GetSpriteX` 和 `SSDL_GetSpriteY` 得到的数字是多少？确保它们在有效范围内。

## 练习

1.  制作一个视频水族箱：一个背景，以及来回游动的鱼（鱼要面向它们游动的方向，因此你需要使用 `SSDL_SpriteFlipHorizontal`）。

2.  完成上一节（弹跳球）中的练习 2 或 3，但不要绘制圆形，而是使用篮球的图像。让篮球在运动时旋转。

脚注 1