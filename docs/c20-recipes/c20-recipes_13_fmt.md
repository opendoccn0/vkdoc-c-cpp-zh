# 14. 3D 图形编程

C++ 是高性能应用程序开发者的首选编程语言。这通常包括需要向用户显示 3D 图形的应用程序。3D 图形在医疗应用、设计应用和视频游戏中很常见。所有这些类型的应用程序都将响应性作为关键可用性特性。这使得 C++ 语言成为此类程序的完美选择，因为程序员可以针对特定硬件平台进行优化。

微软提供了专有的 `DirectX` API，用于为 Windows 操作系统构建 3D 应用程序。然而，本章将探讨如何使用 `OpenGL` API 编写一个简单的 3D 程序。`OpenGL` 在 Windows、OS X 以及大多数 Linux 发行版上均受支持；在这种情况下，它是一个完美的选择，因为你可能正在使用这些操作系统中的任何一个。

`OpenGL` 编程中较为繁琐的一个方面是，如果你要针对多个操作系统，就需要设置和管理窗口。GLFW 包使这项工作变得容易得多，它通过一个 API 抽象了这项任务，因此你无需担心细节问题。

## 配方 14-1：GLFW 简介

### 问题

你正在编写一个包含 3D 图形的跨平台应用程序，并且希望快速启动并运行。

### 解决方案

GLFW 抽象了为许多流行操作系统创建和管理窗口的任务。

### 工作原理

GLFW API 采用 C 编程语言编写，因此可以毫无问题地在 C++ 应用程序中使用。该 API 可从 `www.glfw.org` 下载。您也可以在同一网站上阅读该 API 的文档。配置和构建 GLFW 库的说明会频繁更改，因此本章未包含这些内容。在撰写本文时，获取 GLFW 的最新说明可在 `www.glfw.org` 找到。

目前，GLFW 的安装说明涉及两种方式：要么使用 CMake 构建一个项目，然后编译生成一个库，并将其链接到您自己的项目中；要么从 `www.glfw.org/download.html` 下载适用于 Windows、Mac 或 Linux 的预编译二进制文件。安装完成后，您可以使用清单 14-1 中的代码来运行一个程序，该程序会初始化 `OpenGL` 并为您的程序创建一个窗口。

```cpp
#include "GLFW/glfw3.h"
int main(void)
{
    GLFWwindow* window;
    /* 初始化库 */
    if (!glfwInit())
        return -1;
    /* 创建一个窗口模式的窗口及其 OpenGL 上下文 */
    window = glfwCreateWindow(640, 480, "Hello World", NULL, NULL);
    if (!window)
    {
        glfwTerminate();
        return -1;
    }
    /* 将窗口的上下文设为当前上下文 */
    glfwMakeContextCurrent(window);
    /* 循环直到用户关闭窗口 */
    while (!glfwWindowShouldClose(window))
    {
        /* 在此处进行渲染 */
        /* 交换前后缓冲区 */
        glfwSwapBuffers(window);
        /* 轮询并处理事件 */
        glfwPollEvents();
    }
    glfwTerminate();
    return 0;
}
```
清单 14-1 一个简单的 GLFW 程序

清单 14-1 中的代码是 GLFW 网站上提供的示例程序，用于确保您的构建正常工作。它通过调用 `glfwInit` 来初始化 GLFW 库。使用 `glfwCreateWindow` 函数创建一个窗口。该示例创建了一个分辨率为 640 × 480、标题为“Hello World”的窗口。如果窗口创建失败，则会调用 `glfwTerminate` 函数。如果创建成功，程序会调用 `glfwMakeContextCurrent`。

`OpenGL` API 支持多个渲染上下文，您必须确保在想要渲染时，您的上下文是当前上下文。程序的 `main` 循环会一直持续，直到 `glfwWindowShouldClose` 函数返回 `true`。`glfwSwapBuffers` 函数负责交换前缓冲区和后缓冲区。双缓冲渲染有助于防止用户看到未完成的动画帧。显卡可以显示一个缓冲区，同时程序渲染到第二个缓冲区。这些缓冲区在每帧结束时进行交换。`glfwPollEvents` 函数负责与操作系统通信并接收任何消息。程序最后调用 `glfwTerminate` 来关闭所有内容。

`OpenGL` API 通过扩展提供了大量功能，这意味着您使用的函数可能无法直接得到您所用平台的支持。幸运的是，GLEW 库可用于帮助在多个平台上使用 `OpenGL` 扩展。同样，获取、构建和链接此库的说明会不时更改。最新信息可从 GLEW 网站 `http://glew.sourceforge.net` 获取。

一旦 GLEW 启动并运行，您可以使用清单 14-2 中所示的 `glewInit` 函数调用来初始化该库。

```cpp
#include <GL/glew.h>
#include "GLFW/glfw3.h"
int main(void)
{
    GLFWwindow* window;
    // 初始化库
    if (!glfwInit())
    {
        return -1;
    }
    // 创建一个窗口模式的窗口及其 OpenGL 上下文
    window = glfwCreateWindow(640, 480, "Hello World", NULL, NULL);
    if (!window)
    {
        glfwTerminate();
        return -1;
    }
    // 将窗口的上下文设为当前上下文
    glfwMakeContextCurrent(window);
    GLenum glewError{ glewInit() };
    if (glewError != GLEW_OK)
    {
        return -1;
    }
    // 循环直到用户关闭窗口
    while (!glfwWindowShouldClose(window))
    {
        // 交换前后缓冲区
        glfwSwapBuffers(window);
        // 轮询并处理事件
        glfwPollEvents();
    }
    glfwTerminate();
    return 0;
}
```
清单 14-2 初始化 GLEW

重要的是，此步骤必须在您拥有一个有效且当前的 `OpenGL` 上下文之后进行，因为 GLEW 库依赖于此来加载您可能从 `OpenGL` API 中使用的最常见扩展。

本书附带的示例应用程序中包含了 GLEW 和 GLFW，并且已配置好。如果您想查看一个已配置好可与这些库一起使用的项目，应下载这些示例。此外，这些库的网站（`http://glew.sourceforge.net/install.html` 和 `www.glfw.org/download.html`）上提供了优秀的文档。

## 配方 14-2：渲染一个三角形

### 问题

您希望在应用程序中渲染一个 3D 对象。

### 解决方案

`OpenGL` 提供了 API 来配置显卡上的渲染管线，并在屏幕上显示 3D 对象。

### 工作原理

OpenGL 是一个图形库，允许应用程序将数据发送到计算机的 GPU，以在窗口中渲染图像。本教程将向你介绍在现代计算机系统上使用 OpenGL 在窗口中渲染图形所必需的三个概念。第一个概念是几何体。

物体的几何体由一组顶点和索引组成。顶点指定了该顶点应在屏幕上渲染的空间位置。顶点会经过 GPU，并在不同阶段对其应用不同的操作。本教程跳过了大部分顶点处理过程，而是将顶点指定在所谓的`标准化设备坐标`中。GPU 使用顶点着色器变换顶点，生成位于标准化立方体内的顶点。然后，这些顶点被传递给片段着色器，片段用于确定在给定点写入帧缓冲区的输出颜色。随着你继续学习本章的教程，你将了解更多关于这些操作的内容。

#### Listing 14-3 The Geometry Class

清单 14-3 中的代码展示了 `Geometry` 类以及如何使用它为顶点和索引指定存储空间。

```cpp
using namespace std;
class Geometry
{
public:
using Vertices = vector ;
using Indices = vector ;
private:
Vertices m_Vertices;
Indices m_Indices;
public:
Geometry() = default;
~Geometry() = default;
void SetVertices(const Vertices& vertices)
{
m_Vertices = vertices;
}
Vertices::size_type GetNumVertices() const
{
return m_Vertices.size();
}
Vertices::const_pointer GetVertices() const
{
return m_Vertices.data();
}
void SetIndices(const Indices& indices)
{
m_Indices = indices;
}
Indices::size_type GetNumIndices() const
{
return m_Indices.size();
}
Indices::const_pointer GetIndices() const
{
return m_Indices.data();
}
};
```

`Geometry` 类包含两个向量别名。第一个别名用于定义一个表示 `float` 类型 `vector` 的类型。该类型用于在 `Geometry` 类中存储顶点。第二个类型别名定义了一个 `unsigned short` 类型的 `vector`。该类型别名用于创建用于存储索引的 `m_Indices` 向量。

在使用 OpenGL 时，索引是一个有用的工具，因为它们允许你减少顶点数据中的重复顶点。网格通常由一组三角形组成，每个三角形与其他三角形共享边，以形成一个没有孔洞的完整形状。这意味着不在物体边缘的单个顶点会被多个三角形共享。索引允许你为网格创建所有顶点，然后使用索引来表示 OpenGL 读取顶点以创建网格各个三角形的顺序。你将在本教程后面看到顶点和索引的定义。

一个典型的 OpenGL 程序由多个着色器程序组成。着色器允许你控制 OpenGL 渲染管线多个阶段的行为。此时，你需要能够创建一个顶点着色器和一个片段着色器，它们可以作为 GPU 的单个管线。OpenGL 通过要求你独立创建顶点着色器和片段着色器，并将它们链接成一个单一的着色器程序来强制执行这一点。通常你会有多个这样的程序，因此清单 14-4 中的 `Shader` 基类展示了如何创建一个可在多个派生着色器程序之间共享的基类。

#### Listing 14-4 The Shader Class

```cpp
class Shader
{
private:
void LoadShader(GLuint id, const std::string& shaderCode)
{
const unsigned int NUM_SHADERS{ 1 };
const char* pCode{ shaderCode.c_str() };
GLint length{ static_cast(shaderCode.length()) };
glShaderSource(id, NUM_SHADERS, &pCode, &length);
glCompileShader(id);
glAttachShader(m_ProgramId, id);
}
protected:
GLuint m_VertexShaderId{ GL_INVALID_VALUE };
GLuint m_FragmentShaderId{ GL_INVALID_VALUE };
GLint m_ProgramId{ GL_INVALID_VALUE };
std::string m_VertexShaderCode;
std::string m_FragmentShaderCode;
public:
Shader() = default;
virtual ~Shader() = default;
virtual void Link()
{
m_ProgramId = glCreateProgram();
m_VertexShaderId = glCreateShader(GL_VERTEX_SHADER);
LoadShader(m_VertexShaderId, m_VertexShaderCode);
m_FragmentShaderId = glCreateShader(GL_FRAGMENT_SHADER);
LoadShader(m_FragmentShaderId, m_FragmentShaderCode);
glLinkProgram(m_ProgramId);
}
virtual void Setup(const Geometry& geometry)
{
glUseProgram(m_ProgramId);
}
};
```

`Shader` 类是你第一次看到 OpenGL API 的使用。这个类包含用于存储 OpenGL 提供的 ID 的变量，这些 ID 充当顶点着色器、片段着色器以及着色器程序的句柄。`m_ProgramId` 字段在 `Link` 方法中被初始化，它被赋值为 `glCreateProgram` 方法的结果。`m_VertexShaderId` 被赋值为 `glCreateShader` 程序的值，该程序接收 `GL_VERTEX_SHADER` 变量。`m_FragmentShaderId` 变量使用相同的变量初始化，但它接收的是 `GL_FRAGMENT_SHADER` 变量。你可以使用 `LoadShader` 方法为顶点着色器或片段着色器加载着色器代码。当 `LoadShader` 方法在 `Link` 方法中被调用两次时，你可以看到这一点：第一次，以 `m_VertexShaderId` 和 `m_VertexShaderCode` 变量作为参数；第二次，以 `m_FragmentShaderId` 和 `m_FragmentShaderCode` 变量作为参数。`Link` 方法以调用 `glLinkProgram` 结束。

`LoadShader` 方法负责将着色器源代码附加到着色器 ID，编译着色器，并将其附加到相关的 OpenGL 着色器程序。`Setup` 方法在渲染对象时使用，它告诉 OpenGL 你希望将此着色器程序设为当前使用的活动着色器。本教程需要一个单一的着色器程序来在屏幕上渲染一个三角形。这个着色器程序是通过从清单 14-4 中的 `Shader` 类派生一个名为 `BasicShader` 的类来创建的，如清单 14-5 所示。

#### Listing 14-5 The BasicShader Class

```cpp
class BasicShader
: public Shader
{
private:
GLint        m_PositionAttributeHandle;
public:
BasicShader()
{
m_VertexShaderCode =
"attribute vec4 a_vPosition;                    \n"
"void main(){                                   \n"
"     gl_Position = a_vPosition;                \n"
"}                                              \n";
m_FragmentShaderCode =
"#version 150                                   \n"
"precision mediump float;                       \n"
"void main(){                                   \n"
"    gl_FragColor = vec4(0.2, 0.2, 0.2, 1.0);   \n"
"}                                              \n";
}
~BasicShader() override = default;
void Link() override
{
Shader::Link();
GLint success;
glGetProgramiv(m_ProgramId, GL_ACTIVE_ATTRIBUTES, &success);
m_PositionAttributeHandle = glGetAttribLocation(m_ProgramId, "a_vPosition");
}
void Setup(const Geometry& geometry) override
{
Shader::Setup(geometry);
glVertexAttribPointer(
m_PositionAttributeHandle,
3,
GL_FLOAT,
GL_FALSE,
0,
geometry.GetVertices());
glEnableVertexAttribArray(m_PositionAttributeHandle);
}
};
```

`BasicShader` 类在其构造函数中首先初始化来自 `Shader` 类的受保护成员变量 `m_VertexShaderCode` 和 `m_FragmentShaderCode`。`Link` 方法负责调用基类的 `Link` 方法，然后检索着色器代码中属性的句柄。`Setup` 方法也调用了基类中的 `Setup` 方法。然后它设置着色器程序中的属性。

*属性*是一个变量，它从数据流或使用 OpenGL API 函数从应用程序代码设置的字段中接收数据。在这种情况下，属性是 GL 着色语言（GLSL）代码中的一个 `vec4` 字段。GLSL 用于编写 OpenGL 着色器代码；这种语言基于 C 语言，因此很熟悉，但它包含与应用程序端 OpenGL 调用通信所需的自身类型和关键字。顶点着色器代码中的 `a_vPosition vec4` 属性负责接收发送给 OpenGL 进行渲染的顶点流中的每个位置。使用 `glGetAttribLocation` OpenGL API 函数检索属性的句柄，该函数接收程序 ID 和要检索的属性名称。然后，可以在 `Setup` 方法中将顶点位置的属性句柄与 `glVertexAttribPointer` 函数一起使用。此方法将属性句柄作为参数，后跟每个顶点的元素数量。在这种情况下，顶点由 x、y、z 分量提供；因此，数字 3 被传递给 `size` 参数。

`GL_FLOAT` 值指定顶点是浮点型的。`GL_FALSE` 告诉 OpenGL，当 API 接收到顶点时，不应将其标准化。值 0 告诉 OpenGL 顶点数据位置之间的间隙大小；在这种情况下没有间隙，因此你可以传递 0。最后，提供一个指向顶点数据的指针。在此函数调用之后，调用 `glEnableVertexAttribArray` 函数，告诉 OpenGL 应使用前一次调用中提供给它的数据来启用该属性，以便将位置数据提供给 GPU 上的顶点着色器执行系统。

下一步是在 `main` 函数中使用这些类，在窗口中渲染一个三角形。清单 14-6 包含实现此功能的程序的完整代码。

#### Listing 14-6 A Program That Renders a Triangle

```cpp
#include "GL/glew.h"
#include "GLFW/glfw3.h"
#include 
#include 
using namespace std;
class Geometry
{
public:
using Vertices = vector ;
using Indices = vector ;
private:
Vertices m_Vertices;
Indices m_Indices;
public:
Geometry() = default;
~Geometry() = default;
void SetVertices(const Vertices& vertices)
{
m_Vertices = vertices;
}
Vertices::size_type GetNumVertices() const
{
return m_Vertices.size();
}
Vertices::const_pointer GetVertices() const
{
return m_Vertices.data();
}
void SetIndices(const Indices& indices)
{
m_Indices = indices;
}
Indices::size_type GetNumIndices() const
{
return m_Indices.size();
}
Indices::const_pointer GetIndices() const
{
return m_Indices.data();
}
};
class Shader
{
private:
void LoadShader(GLuint id, const std::string& shaderCode)
{
const unsigned int NUM_SHADERS{ 1 };
const char* pCode{ shaderCode.c_str() };
GLint length{ static_cast(shaderCode.length()) };
glShaderSource(id, NUM_SHADERS, &pCode, &length);
glCompileShader(id);
glAttachShader(m_ProgramId, id);
}
protected:
GLuint m_VertexShaderId{ GL_INVALID_VALUE };
GLuint m_FragmentShaderId{ GL_INVALID_VALUE };
GLint m_ProgramId{ GL_INVALID_VALUE };
std::string m_VertexShaderCode;
std::string m_FragmentShaderCode;
public:
Shader() = default;
virtual ~Shader() = default;
virtual void Link()
{
m_ProgramId = glCreateProgram();
m_VertexShaderId = glCreateShader(GL_VERTEX_SHADER);
LoadShader(m_VertexShaderId, m_VertexShaderCode);
m_FragmentShaderId = glCreateShader(GL_FRAGMENT_SHADER);
LoadShader(m_FragmentShaderId, m_FragmentShaderCode);
glLinkProgram(m_ProgramId);
}
virtual void Setup(const Geometry& geometry)
{
glUseProgram(m_ProgramId);
}
};
class BasicShader
: public Shader
{
private:
GLint        m_PositionAttributeHandle;
public:
BasicShader()
{
m_VertexShaderCode =
"attribute vec4 a_vPosition;                    \n"
"void main(){                                   \n"
"     gl_Position = a_vPosition;                \n"
"}                                              \n";
m_FragmentShaderCode =
"#version 150                                   \n"
"precision mediump float;                       \n"
"void main(){                                   \n"
"    gl_FragColor = vec4(0.2, 0.2, 0.2, 1.0);   \n"
"}                                              \n";
}
~BasicShader() override = default;
void Link() override
{
Shader::Link();
m_PositionAttributeHandle = glGetAttribLocation(m_ProgramId, "a_vPosition");
}
void Setup(const Geometry& geometry) override
{
Shader::Setup(geometry);
glVertexAttribPointer(
m_PositionAttributeHandle,
3,
GL_FLOAT,
GL_FALSE,
0,
geometry.GetVertices());
glEnableVertexAttribArray(m_PositionAttributeHandle);
}
};
int CALLBACK WinMain(
_In_  HINSTANCE hInstance,
_In_  HINSTANCE hPrevInstance,
_In_  LPSTR lpCmdLine,
_In_  int nCmdShow
)
{
GLFWwindow* window;
// Initialize the library
if (!glfwInit())
{
return -1;
}
// Create a windowed mode window and its OpenGL context
window = glfwCreateWindow(640, 480, "Hello World", NULL, NULL);
if (!window)
{
glfwTerminate();
return -1;
}
// Make the window's context current
glfwMakeContextCurrent(window);
GLenum glewError{ glewInit() };
if (glewError != GLEW_OK)
{
return -1;
}
BasicShader basicShader;
basicShader.Link();
Geometry triangle;
Geometry::Vertices vertices{
0.0f, 0.5f, 0.0f,
0.5f, -0.5f, 0.0f,
-0.5f, -0.5f, 0.0f
};
Geometry::Indices indices{ 0, 1, 2 };
triangle.SetVertices(vertices);
triangle.SetIndices(indices);
glClearColor(0.25f, 0.25f, 0.95f, 1.0f);
// Loop until the user closes the window
while (!glfwWindowShouldClose(window))
{
glClear(GL_COLOR_BUFFER_BIT);
basicShader.Setup(triangle);
glDrawElements(GL_TRIANGLES,
triangle.GetNumIndices(),
GL_UNSIGNED_SHORT,
triangle.GetIndices());
// Swap front and back buffers
glfwSwapBuffers(window);
// Poll for and process events
glfwPollEvents();
}
glfwTerminate();
return 0;
}
```

清单 14-6 中的 `main` 函数展示了如何以及在何处使用 `Geometry` 和 `BasicShader` 类在窗口中渲染一个三角形。在成功调用 `glewInit` 之后，OpenGL API 立即可用。`main` 函数在此调用之后，初始化一个 `BasicShader` 对象并调用 `BasicShader::Link`，然后初始化一个 `Geometry` 对象来表示三角形的顶点。顶点以变换后的状态提供，因为 `BasicShader` 中的顶点着色器不对传递的数据执行任何操作。顶点在标准化设备坐标中指定；在 OpenGL 中，这些坐标必须适合一个立方体，该立方体的 x、y、z 坐标范围从 -1, -1, -1 到 1, 1, 1。索引告诉 OpenGL 将顶点传递给顶点着色器的顺序；在这种情况下，你按照顶点定义的顺序传递它们。

`glClearColor` 函数告诉 OpenGL 当没有其他像素渲染到该位置时，用于表示背景颜色的颜色。这里颜色设置为浅蓝色，以便于判断像素何时被渲染。OpenGL 中使用四个分量表示颜色：红色、绿色、蓝色和 Alpha。红色、绿色和蓝色分量组合生成像素的颜色。当所有分量值都为 1 时，颜色为白色；当所有值都为 0 时，颜色为黑色。Alpha 分量用于确定像素的透明度。在背景颜色上设置小于 1 的透明度值几乎没有理由。

你可以在渲染循环中找到对 `glClear` 的调用。此调用使用 `glClearColor` 设置的值来填充`帧缓冲区`，并覆盖上次使用此缓冲区时渲染的任何内容。请记住，当你使用双缓冲时，你正在渲染的缓冲区是两帧之前的，而不是一帧。`BasicShader::Setup` 函数使用当前几何体设置着色器以进行渲染。在这个程序中，这可能是一次性操作，但程序更常见的是使用给定的着色器渲染多个对象。

最后，`glDrawElements` 函数负责请求 OpenGL 渲染三角形。`glDrawElements` 调用指定你要渲染三角形图元、要渲染的索引数量、索引的类型以及指向索引数据流的指针。

图 14-1 显示了此程序生成的输出。

![../images/326982_2_En_14_Chapter/326982_2_En_14_Fig1_HTML.jpg](img/326982_2_En_14_Fig1_HTML.jpg)

图 14-1

由清单 14-6 中的代码渲染的三角形

## 配方 14-3：创建纹理四边形

### 问题

GPU 的处理能力有限，而你希望让物体呈现出更精细的外观。

### 解决方案

纹理映射允许你创建二维图像，并将其映射到网格表面，从而在视觉上增加几何复杂度。

### 工作原理

GLSL 提供了对采样器（sampler）的支持，你可以使用它们从指定的纹理中读取纹素（texel）。`texel` 是纹理中的单个颜色元素；这个术语是 `texture element`（纹理元素）的缩写，就像 `pixel` 是 `picture element`（图像元素）的缩写一样。术语 `pixel` 通常用于指代构成显示器图像的单个颜色，而 `texel` 则用于指代纹理图像中的单个颜色。

纹理通过纹理坐标映射到网格上。网格中的每个顶点都有一个关联的纹理坐标，你可以用它来在片段着色器中查找要应用于该片段的颜色。来自每个顶点的纹理坐标会通过 GPU 上的插值器在多边形表面进行插值。在 OpenGL 中，从顶点着色器传递到片段着色器的插值值使用 `varying` 关键字表示。这个关键字在逻辑上很有意义，因为 `varying` 用于表示在多边形表面变化的变量。`Varying` 在顶点着色器中通过从属性赋值或由代码生成来初始化。

在考虑应用程序中的纹理之前，你需要一种表示包含纹理坐标的网格数据的方法。清单 14-7 展示了一个 `Geometry` 类的定义，该类支持顶点数据中的纹理坐标。

```
class Geometry
{
public:
using Vertices = vector ;
using Indices = vector ;
private:
Vertices m_Vertices;
Indices m_Indices;
unsigned int m_NumVertexPositionElements{};
unsigned int m_NumTextureCoordElements{};
unsigned int m_VertexStride{};
public:
Geometry() = default;
~Geometry() = default;
void SetVertices(const Vertices& vertices)
{
m_Vertices = vertices;
}
Vertices::size_type GetNumVertices() const
{
return m_Vertices.size();
}
Vertices::const_pointer GetVertices() const
{
return m_Vertices.data();
}
void SetIndices(const Indices& indices)
{
m_Indices = indices;
}
Indices::size_type GetNumIndices() const
{
return m_Indices.size();
}
Indices::const_pointer GetIndices() const
{
return m_Indices.data();
}
Vertices::const_pointer GetTexCoords() const
{
return static_cast(&m_Vertices[m_NumVertexPositionElements]);
}
void SetNumVertexPositionElements(unsigned int numVertexPositionElements)
{
m_NumVertexPositionElements = numVertexPositionElements;
}
unsigned int GetNumVertexPositionElements() const
{
return m_NumVertexPositionElements;
}
void SetNumTexCoordElements(unsigned int numTexCoordElements)
{
m_NumTextureCoordElements = numTexCoordElements;
}
unsigned int GetNumTexCoordElements() const
{
return m_NumTextureCoordElements;
}
void SetVertexStride(unsigned int vertexStride)
{
m_VertexStride = vertexStride;
}
unsigned int GetVertexStride() const
{
return m_VertexStride;
}
};
清单 14-7
一个支持纹理坐标的 Geometry 类
```

这段代码展示了一个 `Geometry` 类的定义，它将顶点和索引分别存储在独立的 `vectors` 中。还有一些字段存储了顶点位置元素的数量和纹理坐标元素的数量。单个顶点可以由可变数量的顶点元素和可变数量的纹理坐标组成。`m_VertexStride` 字段存储了从一个顶点开始到下一个顶点开始的字节数。`GetTexCoords` 方法是该类中比较重要的方法之一，因为它表明该类支持的顶点数据采用结构体数组（array-of-structures）格式。读取顶点数据主要有两种方式：你可以为顶点和纹理坐标设置独立的数组流，或者设置一个单一的流，将每个顶点的顶点位置和纹理坐标数据交错排列。该类支持后一种风格，因为这是现代 GPU 最优化数据格式。`GetTexCoords` 方法使用 `m_NumVertexPositionElements` 作为索引来查找数据，返回第一个纹理坐标的地址。这依赖于你的网格数据是紧密打包的，并且你的第一个纹理坐标紧跟在顶点位置元素之后。

使用 OpenGL 渲染纹理对象时，下一个重要的元素是一个能够从文件加载纹理数据的类。TGA 文件格式简单易用，并且可以存储图像数据。它的简单性意味着在使用 OpenGL 时，它是未压缩纹理的常见文件格式选择。清单 14-8 中的 `TGAFile` 类展示了如何加载 TGA 文件。

```
class TGAFile
{
private:
#ifdef _MSC_VER
#pragma pack(push, 1)
#endif
struct TGAHeader
{
unsigned char m_IdSize{};
unsigned char m_ColorMapType{};
unsigned char m_ImageType{};
unsigned short m_PaletteStart{};
unsigned short m_PaletteLength{};
unsigned char m_PaletteBits{};
unsigned short m_XOrigin{};
unsigned short m_YOrigin{};
unsigned short m_Width{};
unsigned short m_Height{};
unsigned char m_BytesPerPixel{};
unsigned char m_Descriptor{};
}
#ifndef _MSC_VER
__attribute__ ((packed))
#endif // _MSC_VER
;
#ifdef _MSC_VER
#pragma pack(pop)
#endif
std::vector m_FileData;
TGAHeader* m_pHeader{};
void* m_pImageData{};
public:
TGAFile(const std::string& filename)
{
std::ifstream fileStream{ filename, std::ios_base::binary };
if (fileStream.is_open())
{
fileStream.seekg(0, std::ios::end);
m_FileData.resize(static_cast(fileStream.tellg()));
fileStream.seekg(0, std::ios::beg);
fileStream.read(m_FileData.data(), m_FileData.size());
fileStream.close();
m_pHeader = reinterpret_cast(m_FileData.data());
m_pImageData = static_cast(m_FileData.data() + sizeof(TGAHeader));
}
}
unsigned short GetWidth() const
{
return m_pHeader->m_Width;
}
unsigned short GetHeight() const
{
return m_pHeader->m_Height;
}
unsigned char GetBytesPerPixel() const
{
return m_pHeader->m_BytesPerPixel;
}
unsigned int GetDataSize() const
{
return m_FileData.size() - sizeof(TGAHeader);
}
void* GetImageData() const
{
return m_pImageData;
}
};
清单 14-8
TGAFile 类
```

`TGAFile` 类包含一个头部结构，该结构表示由图像编辑程序（如 Adobe Photoshop）保存时 TGA 文件中包含的头部数据。这个结构有一些有趣的编译器元数据与之关联。现代 C++ 编译器了解应用程序中数据结构的内存布局。给定的 CPU 架构可能对位于某些内存边界上的变量操作更高效。这对于不可移植且仅在单 CPU 架构的单个程序中使用的结构来说没问题，但对于在不同计算机上由不同程序保存和加载的数据可能会引起问题。为了解决这个问题，你可以指定编译器可以添加到程序中的填充量，以优化对单个变量的访问。`TGAHeader` 结构要求不添加任何填充，因为 TGA 文件格式在保存文件时不包含任何填充。在使用 Visual Studio 时，可以通过使用 `pragma` 预处理指令以及 `pack` 命令来 `push` 和 `pop` 一个值为 1 的打包值来实现这一点。这会禁用为了速度效率而自动添加的变量间距。在大多数其他编译器上，你可以使用 `__attribute__ ((packed))` 编译器指令来达到同样的效果。

`TGAHeader` 字段存储了表示文件中存储的图像数据类型的元数据。本方案仅处理 TGA 中的 RGBA 数据，因此唯一相关的字段是宽度、高度和每像素字节数。这些字段在文件中的确切字节位置与 `TGAHeader` 结构中表示的位置一致。文件中的数据通过使用指针映射到 `TGAHeader` 对象中。文件名被传递给类的构造函数，然后使用 `ifstream` 对象打开并读取该文件。`ifstream` 对象是 STL 提供的用于从文件读取数据的类。通过将待打开的文件名和二进制数据模式传递给 `ifstream` 来构造它，因为你希望从文件中读取二进制数据。通过定位到文件末尾，读取文件末尾的位置以确定文件中的数据大小，然后定位回文件开头并使用该大小来调整 vector 的大小，从而将整个文件读入一个 `char` 类型的 vector 中。然后使用 `ifstream` 的 `read` 方法将数据读入 vector，该方法接受一个指向数据应被读入的缓冲区的指针以及要读入的缓冲区大小。然后你可以使用 `reinterpret_cast` 将从文件读取的数据映射到一个 `TGAHeader` 结构上，并使用 `static_cast` 来存储一个指向图像数据起始位置的指针。

通过使用独立的类，TGA 数据的加载与 OpenGL 纹理的设置是分离的。从 TGA 加载的数据可以传递给清单 14-9 中所示的纹理类，以创建一个 OpenGL 纹理对象。

```
class Texture
{
private:
unsigned int m_Width{};
unsigned int m_Height{};
unsigned int m_BytesPerPixel{};
unsigned int m_DataSize{};
GLuint m_Id{};
void* m_pImageData;
public:
Texture(const TGAFile& tgaFile)
: Texture(tgaFile.GetWidth(),
tgaFile.GetHeight(),
tgaFile.GetBytesPerPixel(),
tgaFile.GetDataSize(),
tgaFile.GetImageData())
{
}
Texture(unsigned int width,
unsigned int height,
unsigned int bytesPerPixel,
unsigned int dataSize,
void* pImageData)
: m_Width(width)
, m_Height(height)
, m_BytesPerPixel(bytesPerPixel)
, m_DataSize(dataSize)
, m_pImageData(pImageData)
{
}
~Texture() = default;
GLuint GetId() const
{
return m_Id;
}
void Init()
{
GLint packBits{ 4 };
GLint internalFormat{ GL_RGBA };
GLint format{ GL_BGRA };
glGenTextures(1, &m_Id);
glBindTexture(GL_TEXTURE_2D, m_Id);
glPixelStorei(GL_UNPACK_ALIGNMENT, packBits);
glTexImage2D(GL_TEXTURE_2D,
0,
internalFormat,
m_Width,
m_Height,
0,
format,
GL_UNSIGNED_BYTE,
m_pImageData);
}
};
清单 14-9
Texture 类
```

`Texture` 类初始化一个 OpenGL 纹理，用于渲染对象时使用。提供了两个类构造函数，以简化从 TGA 文件或内存数据初始化该类。接受 `TGAFile` 引用的构造函数使用 C++11 的委托构造函数概念来调用内存构造函数。`Init` 方法负责创建一个 OpenGL 纹理对象。该方法可以使用构造函数中提供的宽度和高度，从 BGRA 源创建 RGBA 纹理。你可能注意到，TGA 文件中的源像素是前后颠倒的；此方法负责将红色和绿色通道转置到 GPU 的正确位置。图像数据通过 `glTextImage2D` 函数复制到 GPU 上，以便 `draw` 调用可以在你的片段着色器中使用这些纹理数据。

能够使用纹理进行渲染的下一步是查看 `TextureShader` 类，它包含一个可以读取纹理坐标并通过 varying 对象将其传递给片段着色器的顶点着色器。你可以在清单 14-10 中看到这个类。

```
class Shader
{
private:
void LoadShader(GLuint id, const std::string& shaderCode)
{
const unsigned int NUM_SHADERS{ 1 };
const char* pCode{ shaderCode.c_str() };
GLint length{ static_cast(shaderCode.length()) };
glShaderSource(id, NUM_SHADERS, &pCode, &length);
glCompileShader(id);
glAttachShader(m_ProgramId, id);
}
protected:
GLuint m_VertexShaderId{ GL_INVALID_VALUE };
GLuint m_FragmentShaderId{ GL_INVALID_VALUE };
GLint m_ProgramId{ GL_INVALID_VALUE };
std::string m_VertexShaderCode;
std::string m_FragmentShaderCode;
public:
Shader() = default;
virtual ~Shader() = default;
virtual void Link()
{
m_ProgramId = glCreateProgram();
m_VertexShaderId = glCreateShader(GL_VERTEX_SHADER);
LoadShader(m_VertexShaderId, m_VertexShaderCode);
m_FragmentShaderId = glCreateShader(GL_FRAGMENT_SHADER);
LoadShader(m_FragmentShaderId, m_FragmentShaderCode);
glLinkProgram(m_ProgramId);
}
virtual void Setup(const Geometry& geometry)
{
glUseProgram(m_ProgramId);
}
};
class TextureShader
: public Shader
{
private:
const Texture& m_Texture;
GLint m_PositionAttributeHandle;
GLint m_TextureCoordinateAttributeHandle;
GLint m_SamplerHandle;
public:
TextureShader(const Texture& texture)
: m_Texture(texture)
{
m_VertexShaderCode =
"attribute  vec4 a_vPosition;                   \n"
"attribute  vec2 a_vTexCoord;                   \n"
"varying    vec2 v_vTexCoord;                   \n"
"                                               \n"
"void main() {                                  \n"
"   gl_Position = a_vPosition;                  \n"
"   v_vTexCoord = a_vTexCoord;                  \n"
"}                                              \n";
m_FragmentShaderCode =
"#version 150                                   \n"
"                                               \n"
"precision highp float;                         \n"
"varying vec2 v_vTexCoord;                      \n"
"uniform sampler2D s_2dTexture;                 \n"
"                                               \n"
"void main() {                                  \n"
"   gl_FragColor =                              \n"
"       texture2D(s_2dTexture, v_vTexCoord);    \n"
"}                                              \n";
}
~TextureShader() override = default;
void Link() override
{
Shader::Link();
m_PositionAttributeHandle = glGetAttribLocation(m_ProgramId, "a_vPosition");
m_TextureCoordinateAttributeHandle = glGetAttribLocation(m_ProgramId, "a_vTexCoord");
m_SamplerHandle = glGetUniformLocation(m_ProgramId, "s_2dTexture");
}
void Setup(const Geometry& geometry) override
{
Shader::Setup(geometry);
glActiveTexture(GL_TEXTURE0);
glBindTexture(GL_TEXTURE_2D, m_Texture.GetId());
glUniform1i(m_SamplerHandle, 0);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_CLAMP_TO_EDGE);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_CLAMP_TO_EDGE);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
glVertexAttribPointer(
m_PositionAttributeHandle,
geometry.GetNumVertexPositionElements(),
GL_FLOAT,
GL_FALSE,
geometry.GetVertexStride(),
geometry.GetVertices());
glEnableVertexAttribArray(m_PositionAttributeHandle);
glVertexAttribPointer(
m_TextureCoordinateAttributeHandle,
geometry.GetNumTexCoordElements(),
GL_FLOAT,
GL_FALSE,
geometry.GetVertexStride(),
geometry.GetTexCoords());
glEnableVertexAttribArray(m_TextureCoordinateAttributeHandle);
}
};
清单 14-10
TextureShader 类
```

`TextureShader` 类继承自 `Shader` 类。`TextureShader` 类构造函数中的顶点着色器代码包含两个属性和一个 varying。顶点的位置元素直接传递到内置的 `gl_Position` 变量，该变量接收顶点的最终变换后位置。`a_vTexCoord` 属性被传递给 `v_vTexCoord` varying。Varying 用于将插值后的数据从顶点着色器传输到片段着色器，因此顶点着色器和片段着色器都包含一个类型和名称相同的 varying 非常重要。OpenGL 在幕后处理连接工作，以确保顶点着色器的 varying 输出被传递到片段着色器中相同的 varying。

片段着色器包含一个 `uniform`。Uniform 更像是着色器常量，因为它们通过每个绘制调用的单个调用来设置，并且着色器的每个实例都接收相同的值。在这种情况下，片段着色器的每个实例都接收相同的采样器 ID，以从同一纹理中检索数据。该数据使用 `texture2D` 函数读取，该函数接受一个 `sampler2D` uniform 和 `v_vTexCoord` varying。纹理坐标 varying 已经在多边形表面进行了插值，因此多边形使用纹理数据中的不同纹素进行映射。

`TextureShader::Setup` 函数负责在每个 `draw` 调用之前初始化采样器状态。要使用的纹理单元使用 `glActiveTexture` 函数进行初始化。使用 `glBindTexture` 将一个纹理绑定到此纹理单元，该函数接收 OpenGL 纹理的 ID。Uniform 绑定有点不直观。`glActiveTexture` 接收常量值 `GL_TEXTURE0` 作为值，而不是 0。这使得 `glActiveTexture` 调用能够将纹理与纹理图像单元绑定关联起来，但片段着色器不使用相同的值；相反，它使用纹理图像单元的索引。在这种情况下，`GL_TEXTURE0` 可以在索引 0 处找到，因此值 0 被绑定到片段着色器中的 `m_SamplerHandle` uniform。

然后为绑定的纹理初始化采样器参数。它们被设置为在两个方向上钳制纹理。这对于你想要对纹理坐标使用超出正常 0-1 范围的值的情况很有用。在这些情况下，也可以将纹理设置为包裹、重复或镜像。接下来的两个选项配置了纹理在屏幕上被缩小或放大时的采样设置。当纹理被应用于一个在屏幕上占用的空间小于纹理在 1:1 映射下所占空间的对象时，就会发生缩小。例如，一个 512 × 512 的纹理在屏幕上以 256 × 256 渲染时就会发生这种情况。放大则发生在相反的情况下，即纹理被渲染到一个在屏幕上占用的空间大于纹理提供的纹素的对象上。线性映射使用最接近采样点的四个纹素来计算要应用于片段的颜色的平均值。这使纹理看起来不那么块状，代价是纹理略微模糊。根据纹理被缩小或放大的程度，效果会更加明显。

然后，`TextureShader::Setup` 函数初始化顶点着色器属性字段的数据流。顶点位置元素使用来自几何体对象的位置元素数量以及该位置的步长绑定到 `m_PositionAttributeHandle` 位置。属性初始化后，通过调用 `glEnableVertexAttribArray` 启用它。`m_TextureCoordinateAttributeHandle` 属性使用相同的函数但不同的数据进行初始化。每个顶点的纹理元素数量以及纹理坐标流都是从 `geometry` 对象中获取的。顶点数据和纹理数据的步长保持不变，因为它们以结构体数组的格式打包在同一个流中。

清单 14-11 中的代码将所有内容整合在一起，并添加了一个 `main` 函数，展示了如何初始化纹理和几何体，以渲染一个应用了纹理图像的四边形到屏幕上。

```
#include "GL/glew.h"
#include "GLFW/glfw3.h"
#include 
#include 
using namespace std;
class Geometry
{
public:
using Vertices = vector ;
using Indices = vector ;
private:
Vertices m_Vertices;
Indices m_Indices;
unsigned int m_NumVertexPositionElements{};
unsigned int m_NumTextureCoordElements{};
unsigned int m_VertexStride{};
public:
Geometry() = default;
~Geometry() = default;
void SetVertices(const Vertices& vertices)
{
m_Vertices = vertices;
}
Vertices::size_type GetNumVertices() const
{
return m_Vertices.size();
}
Vertices::const_pointer GetVertices() const
{
return m_Vertices.data();
}
void SetIndices(const Indices& indices)
{
m_Indices = indices;
}
Indices::size_type GetNumIndices() const
{
return m_Indices.size();
}
Indices::const_pointer GetIndices() const
{
return m_Indices.data();
}
Vertices::const_pointer GetTexCoords() const
{
return static_cast(&m_Vertices[m_NumVertexPositionElements]);
}
void SetNumVertexPositionElements(unsigned int numVertexPositionElements)
{
m_NumVertexPositionElements = numVertexPositionElements;
}
unsigned int GetNumVertexPositionElements() const
{
return m_NumVertexPositionElements;
}
void SetNumTexCoordElements(unsigned int numTexCoordElements)
{
m_NumTextureCoordElements = numTexCoordElements;
}
unsigned int GetNumTexCoordElements() const
{
return m_NumTextureCoordElements;
}
void SetVertexStride(unsigned int vertexStride)
{
m_VertexStride = vertexStride;
}
unsigned int GetVertexStride() const
{
return m_VertexStride;
}
};
class TGAFile
{
private:
#ifdef _MSC_VER
#pragma pack(push, 1)
#endif
struct TGAHeader
{
unsigned char m_IdSize{};
unsigned char m_ColorMapType{};
unsigned char m_ImageType{};
unsigned short m_PaletteStart{};
unsigned short m_PaletteLength{};
unsigned char m_PaletteBits{};
unsigned short m_XOrigin{};
unsigned short m_YOrigin{};
unsigned short m_Width{};
unsigned short m_Height{};
unsigned char m_BytesPerPixel{};
unsigned char m_Descriptor{};
}
#ifndef _MSC_VER
__attribute__ ((packed))
#endif // _MSC_VER
;
#ifdef _MSC_VER
#pragma pack(pop)
#endif
std::vector m_FileData;
TGAHeader* m_pHeader{};
void* m_pImageData{};
public:
TGAFile(const std::string& filename)
{
std::ifstream fileStream{ filename, std::ios_base::binary };
if (fileStream.is_open())
{
fileStream.seekg(0, std::ios::end);
m_FileData.resize(static_cast(fileStream.tellg()));
fileStream.seekg(0, std::ios::beg);
fileStream.read(m_FileData.data(), m_FileData.size());
fileStream.close();
m_pHeader = reinterpret_cast(m_FileData.data());
m_pImageData = static_cast(m_FileData.data() + sizeof(TGAHeader));
}
}
unsigned short GetWidth() const
{
return m_pHeader->m_Width;
}
unsigned short GetHeight() const
{
return m_pHeader->m_Height;
}
unsigned char GetBytesPerPixel() const
{
return m_pHeader->m_BytesPerPixel;
}
unsigned int GetDataSize() const
{
return m_FileData.size() - sizeof(TGAHeader);
}
void* GetImageData() const
{
return m_pImageData;
}
};
class Texture
{
private:
unsigned int m_Width{};
unsigned int m_Height{};
unsigned int m_BytesPerPixel{};
unsigned int m_DataSize{};
GLuint m_Id{};
void* m_pImageData;
public:
Texture(const TGAFile& tgaFile)
: Texture(tgaFile.GetWidth(),
tgaFile.GetHeight(),
tgaFile.GetBytesPerPixel(),
tgaFile.GetDataSize(),
tgaFile.GetImageData())
{
}
Texture(unsigned int width,
unsigned int height,
unsigned int bytesPerPixel,
unsigned int dataSize,
void* pImageData)
: m_Width(width)
, m_Height(height)
, m_BytesPerPixel(bytesPerPixel)
, m_DataSize(dataSize)
, m_pImageData(pImageData)
{
}
~Texture() = default;
GLuint GetId() const
{
return m_Id;
}
void Init()
{
GLint packBits{ 4 };
GLint internalFormat{ GL_RGBA };
GLint format{ GL_BGRA };
glGenTextures(1, &m_Id);
glBindTexture(GL_TEXTURE_2D, m_Id);
glPixelStorei(GL_UNPACK_ALIGNMENT, packBits);
glTexImage2D(GL_TEXTURE_2D,
0,
internalFormat,
m_Width,
m_Height,
0,
format,
GL_UNSIGNED_BYTE,
m_pImageData);
}
};
class Shader
{
private:
void LoadShader(GLuint id, const std::string& shaderCode)
{
const unsigned int NUM_SHADERS{ 1 };
const char* pCode{ shaderCode.c_str() };
GLint length{ static_cast(shaderCode.length()) };
glShaderSource(id, NUM_SHADERS, &pCode, &length);
glCompileShader(id);
glAttachShader(m_ProgramId, id);
}
protected:
GLuint m_VertexShaderId{ GL_INVALID_VALUE };
GLuint m_FragmentShaderId{ GL_INVALID_VALUE };
GLint m_ProgramId{ GL_INVALID_VALUE };
std::string m_VertexShaderCode;
std::string m_FragmentShaderCode;
public:
Shader() = default;
virtual ~Shader() = default;
virtual void Link()
{
m_ProgramId = glCreateProgram();
m_VertexShaderId = glCreateShader(GL_VERTEX_SHADER);
LoadShader(m_VertexShaderId, m_VertexShaderCode);
m_FragmentShaderId = glCreateShader(GL_FRAGMENT_SHADER);
LoadShader(m_FragmentShaderId, m_FragmentShaderCode);
glLinkProgram(m_ProgramId);
}
virtual void Setup(const Geometry& geometry)
{
glUseProgram(m_ProgramId);
}
};
class TextureShader
: public Shader
{
private:
const Texture& m_Texture;
GLint m_PositionAttributeHandle;
GLint m_TextureCoordinateAttributeHandle;
GLint m_SamplerHandle;
public:
TextureShader(const Texture& texture)
: m_Texture(texture)
{
m_VertexShaderCode =
"attribute  vec4 a_vPosition;                   \n"
"attribute  vec2 a_vTexCoord;                   \n"
"varying    vec2 v_vTexCoord;                   \n"
"                                               \n"
"void main() {                                  \n"
"   gl_Position = a_vPosition;                  \n"
"   v_vTexCoord = a_vTexCoord;                  \n"
"}                                              \n";
m_FragmentShaderCode =
"#version 150                                   \n"
"                                               \n"
"precision highp float;                         \n"
"varying vec2 v_vTexCoord;                      \n"
"uniform sampler2D s_2dTexture;                 \n"
"                                               \n"
"void main() {                                  \n"
"   gl_FragColor =                              \n"
"       texture2D(s_2dTexture, v_vTexCoord);    \n"
"}                                              \n";
}
~TextureShader() override = default;
void Link() override
{
Shader::Link();
m_PositionAttributeHandle = glGetAttribLocation(m_ProgramId, "a_vPosition");
m_TextureCoordinateAttributeHandle = glGetAttribLocation(m_ProgramId, "a_vTexCoord");
m_SamplerHandle = glGetUniformLocation(m_ProgramId, "s_2dTexture");
}
void Setup(const Geometry& geometry) override
{
Shader::Setup(geometry);
glActiveTexture(GL_TEXTURE0);
glBindTexture(GL_TEXTURE_2D, m_Texture.GetId());
glUniform1i(m_SamplerHandle, 0);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_CLAMP_TO_EDGE);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_CLAMP_TO_EDGE);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
glVertexAttribPointer(
m_PositionAttributeHandle,
geometry.GetNumVertexPositionElements(),
GL_FLOAT,
GL_FALSE,
geometry.GetVertexStride(),
geometry.GetVertices());
glEnableVertexAttribArray(m_PositionAttributeHandle);
glVertexAttribPointer(
m_TextureCoordinateAttributeHandle,
geometry.GetNumTexCoordElements(),
GL_FLOAT,
GL_FALSE,
geometry.GetVertexStride(),
geometry.GetTexCoords());
glEnableVertexAttribArray(m_TextureCoordinateAttributeHandle);
}
};
int CALLBACK WinMain(
_In_  HINSTANCE hInstance,
_In_  HINSTANCE hPrevInstance,
_In_  LPSTR lpCmdLine,
_In_  int nCmdShow
)
{
GLFWwindow* window;
// Initialize the library
if (!glfwInit())
{
return -1;
}
// Create a windowed mode window and its OpenGL context
window = glfwCreateWindow(640, 480, "Hello World", NULL, NULL);
if (!window)
{
glfwTerminate();
return -1;
}
// Make the window's context current
glfwMakeContextCurrent(window);
GLenum glewError{ glewInit() };
if (glewError != GLEW_OK)
{
return -1;
}
TGAFile myTextureFile("MyTexture.tga");
Texture myTexture(myTextureFile);
myTexture.Init();
TextureShader textureShader(myTexture);
textureShader.Link();
Geometry quad;
Geometry::Vertices vertices{
-0.5f, 0.5f, 0.0f,
0.0f, 1.0f,
0.5f, 0.5f, 0.0f,
1.0f, 1.0f,
-0.5f, -0.5f, 0.0f,
0.0f, 0.0f,
0.5f, -0.5f, 0.0f,
1.0f, 0.0f
};
Geometry::Indices indices{ 0, 2, 1, 2, 3, 1 };
quad.SetVertices(vertices);
quad.SetIndices(indices);
quad.SetNumVertexPositionElements(3);
quad.SetNumTexCoordElements(2);
quad.SetVertexStride(sizeof(float) * 5);
glClearColor(0.25f, 0.25f, 0.95f, 1.0f);
// Loop until the user closes the window
while (!glfwWindowShouldClose(window))
{
glClear(GL_COLOR_BUFFER_BIT);
textureShader.Setup(quad);
glDrawElements(GL_TRIANGLES,
quad.GetNumIndices(),
GL_UNSIGNED_SHORT,
quad.GetIndices());
// Swap front and back buffers
glfwSwapBuffers(window);
// Poll for and process events
glfwPollEvents();
}
glfwTerminate();
return 0;
}
清单 14-11
纹理四边形程序
```

清单 14-11 中程序的完整源代码展示了如何将本方案中介绍的所有类整合在一起，以渲染一个单一的纹理四边形。`TGAFile` 类被初始化以加载 `MyTexture.tga` 文件。这被传递给 `myTexture` 对象，该对象的类型是 `Texture`。调用 `Texture::Init` 函数来初始化 OpenGL `texture` 对象。初始化后的纹理又被传递给 `TextureShader` 类的一个实例，该类创建、初始化并链接一个 OpenGL 着色器程序，该程序可用于渲染 2D 纹理几何体。然后创建几何体；指定的顶点包括每个顶点的三个位置元素和两个纹理坐标元素。OpenGL 使用四个顶点和六个索引来渲染由两个三角形组成的四边形。索引 1 和 2 处的顶点被两个三角形共享；你可以看到如何使用索引来减少网格所需的几何体定义。这里还有另一个优化优势：许多现代 CPU 会缓存已处理顶点的结果，因此你可以从缓存中读取重复使用的顶点数据，而不是让 GPU 重新处理它们。

在完成所有设置工作之后，实际的渲染就很简单了。需要调用函数来清除帧缓冲区、设置着色器、绘制元素、交换缓冲区以及轮询操作系统事件。图 14-2 显示了当一切完成并正常工作后，该程序的输出结果。

![../images/326982_2_En_14_Chapter/326982_2_En_14_Fig2_HTML.jpg](img/326982_2_En_14_Fig2_HTML.jpg)

图 14-2

显示使用 OpenGL 渲染的纹理四边形的输出

## 配方 14-4. 从文件加载几何体
### 问题
你希望能够加载由团队中的美术师创建的文件中的网格数据。
### 解决方案
C++ 允许你编写能够加载多种不同文件格式的代码。本配方将展示如何加载 Wavefront `.obj` 文件。

### 工作原理

`.obj` 文件格式最初由 Wavefront Technologies 开发。它可以从许多 3D 建模程序中导出，是一种简单的基于文本的格式，因此成为学习如何导入 3D 数据的理想中间格式。清单 14-12 中的 `OBJFile` 类展示了如何从源文件加载 `.obj` 文件。

```
class OBJFile
{
public:
using Vertices = vector  ;
using TextureCoordinates = vector  ;
using Normals = vector  ;
using Indices = vector  ;
private:
Vertices m_VertexPositions;
TextureCoordinates m_TextureCoordinates;
Normals m_Normals;
Indices m_Indices;
public:
OBJFile(const std::string& filename)
{
std::ifstream fileStream{ filename, std::ios_base::in };
if (fileStream.is_open())
{
while (!fileStream.eof())
{
std::string line;
getline(fileStream, line);
stringstream lineStream{ line };
std::string firstSymbol;
lineStream >> firstSymbol;
if (firstSymbol == "v")
{
float vertexPosition{};
for (unsigned int i = 0; i > vertexPosition;
m_VertexPositions.emplace_back(vertexPosition);
}
}
else if (firstSymbol == "vt")
{
float textureCoordinate{};
for (unsigned int i = 0; i > textureCoordinate;
m_TextureCoordinates.emplace_back(textureCoordinate);
}
}
else if (firstSymbol == "vn")
{
float normal{};
for (unsigned int i = 0; i > normal;
m_Normals.emplace_back(normal);
}
}
else if (firstSymbol == "f")
{
char separator;
unsigned short index{};
for (unsigned int i = 0; i > index;
m_Indices.emplace_back(index);
if (j > separator;
}
}
}
}
}
}
}
const Vertices& GetVertices() const
{
return m_VertexPositions;
}
const TextureCoordinates& GetTextureCoordinates() const
{
return m_TextureCoordinates;
}
const Normals& GetNormals() const
{
return m_Normals;
}
const Indices& GetIndices() const
{
return m_Indices;
}
};
```

清单 14-12：加载一个 `.obj` 文件。

这段代码展示了如何从 `.obj` 文件中读取数据。`.obj` 数据按行存储。表示顶点位置的行以字母 `v` 开头，包含三个浮点数，分别代表顶点的 x、y 和 z 位移。以 `vt` 开头的行包含纹理坐标，其中的两个浮点数代表纹理坐标的 `u` 和 `v` 分量。`vn` 行代表顶点法线，包含顶点法线的 x、y 和 z 分量。你感兴趣的最后一类行以 `f` 开头，代表一个三角形的索引。面中的每个顶点由三个数字表示：顶点位置列表的索引、纹理坐标的索引以及顶点法线的索引。所有这些数据都被加载到类中的四个向量中；并且提供了访问器来从类中检索数据。清单 14-13 中的 `Geometry` 类有一个构造函数，它可以接受一个 `OBJFile` 对象的引用，并创建一个 OpenGL 可以渲染的网格。

```
class Geometry
{
public:
using Vertices = vector ;
using Indices = vector ;
private:
Vertices m_Vertices;
Indices m_Indices;
unsigned int m_NumVertexPositionElements{};
unsigned int m_NumTextureCoordElements{};
unsigned int m_VertexStride{};
public:
Geometry() = default;
Geometry(const OBJFile& objFile)
{
const OBJFile::Indices& objIndices{ objFile.GetIndices() };
const OBJFile::Vertices& objVertexPositions{ objFile.GetVertices() };
const OBJFile::TextureCoordinates& objTextureCoordinates{
objFile.GetTextureCoordinates() };
for (unsigned int i = 0; i (&m_Vertices[m_NumVertexPositionElements]);
}
void SetNumVertexPositionElements(unsigned int numVertexPositionElements)
{
m_NumVertexPositionElements = numVertexPositionElements;
}
unsigned int GetNumVertexPositionElements() const
{
return m_NumVertexPositionElements;
}
void SetNumTexCoordElements(unsigned int numTexCoordElements)
{
m_NumTextureCoordElements = numTexCoordElements;
}
unsigned int GetNumTexCoordElements() const
{
return m_NumTextureCoordElements;
}
void SetVertexStride(unsigned int vertexStride)
{
m_VertexStride = vertexStride;
}
unsigned int GetVertexStride() const
{
return m_VertexStride;
}
};
```

清单 14-13：`Geometry` 类。

清单 14-13 包含 `Geometry` 类的一个构造函数，它可以从一个 `OBJFile` 实例构建用于 OpenGL 的几何体。`OBJFile::m_Indices` 向量为每个 OpenGL 顶点包含三个索引。本节的 `Geometry` 类只关心顶点位置索引和纹理坐标索引，但 `for` 循环仍然配置为每次迭代跳过三个索引。`Geometry` 对象的顶点索引是 `obj` 索引除以 3；当前顶点由在 `for` 循环的每次迭代中通过查找给定 `obj` 索引获得的 `obj` 顶点位置和纹理坐标数据构建而成。`.obj` 文件中的顶点索引和纹理坐标索引从 1 开始，而不是 0，因此从每个索引中减去 1 以获得正确的向量索引。然后，对于顶点位置索引，该索引乘以 3；对于纹理坐标索引，乘以 2，因为从原始 `.obj` 文件中读取的每个顶点位置包含三个元素，每个纹理坐标包含两个元素。循环结束时，你将得到一个 `Geometry` 对象，其中包含了从文件加载的顶点和纹理坐标数据。清单 14-14 中的代码展示了如何在程序中使用这些类来渲染一个使用 Blender 3D 建模包创建并导出的带纹理的球体。

> **注意**
>
> 本书中的大多数示例都是独立的，但 OpenGL API 涵盖了执行看似简单的任务所需的大量代码。清单 14-14 包含了示例 14-3 中介绍的 `Texture`、`Shader` 和 `TextureShader` 类。

```
#include 
#include 
#include "GL/glew.h"
#include "GLFW/glfw3.h"
#include 
#include 
#include 
#include 
using namespace std;
class OBJFile
{
public:
using Vertices = vector  ;
using TextureCoordinates = vector  ;
using Normals = vector  ;
using Indices = vector  ;
private:
Vertices m_VertexPositions;
TextureCoordinates m_TextureCoordinates;
Normals m_Normals;
Indices m_Indices;
public:
OBJFile(const std::string& filename)
{
std::ifstream fileStream{ filename, std::ios_base::in };
if (fileStream.is_open())
{
while (!fileStream.eof())
{
std::string line;
getline(fileStream, line);
stringstream lineStream{ line };
std::string firstSymbol;
lineStream >> firstSymbol;
if (firstSymbol == "v")
{
float vertexPosition{};
for (unsigned int i = 0; i > vertexPosition;
m_VertexPositions.emplace_back(vertexPosition);
}
}
else if (firstSymbol == "vt")
{
float textureCoordinate{};
for (unsigned int i = 0; i > textureCoordinate;
m_TextureCoordinates.emplace_back(textureCoordinate);
}
}
else if (firstSymbol == "vn")
{
float normal{};
for (unsigned int i = 0; i > normal;
m_Normals.emplace_back(normal);
}
}
else if (firstSymbol == "f")
{
char separator;
unsigned short index{};
for (unsigned int i = 0; i > index;
m_Indices.emplace_back(index);
if (j > separator;
}
}
}
}
}
}
}
const Vertices& GetVertices() const
{
return m_VertexPositions;
}
const TextureCoordinates& GetTextureCoordinates() const
{
return m_TextureCoordinates;
}
const Normals& GetNormals() const
{
return m_Normals;
}
const Indices& GetIndices() const
{
return m_Indices;
}
};
class Geometry
{
public:
using Vertices = vector ;
using Indices = vector ;
private:
Vertices m_Vertices;
Indices m_Indices;
unsigned int m_NumVertexPositionElements{};
unsigned int m_NumTextureCoordElements{};
unsigned int m_VertexStride{};
public:
Geometry() = default;
Geometry(const OBJFile& objFile)
{
const OBJFile::Indices& objIndices{ objFile.GetIndices() };
const OBJFile::Vertices& objVertexPositions{ objFile.GetVertices() };
const OBJFile::TextureCoordinates& objTextureCoordinates{
objFile.GetTextureCoordinates() };
for (unsigned int i = 0; i (&m_Vertices[m_NumVertexPositionElements]);
}
void SetNumVertexPositionElements(unsigned int numVertexPositionElements)
{
m_NumVertexPositionElements = numVertexPositionElements;
}
unsigned int GetNumVertexPositionElements() const
{
return m_NumVertexPositionElements;
}
void SetNumTexCoordElements(unsigned int numTexCoordElements)
{
m_NumTextureCoordElements = numTexCoordElements;
}
unsigned int GetNumTexCoordElements() const
{
return m_NumTextureCoordElements;
}
void SetVertexStride(unsigned int vertexStride)
{
m_VertexStride = vertexStride;
}
unsigned int GetVertexStride() const
{
return m_VertexStride;
}
};
class TGAFile
{
private:
#ifdef _MSC_VER
#pragma pack(push, 1)
#endif
struct TGAHeader
{
unsigned char m_IdSize{};
unsigned char m_ColorMapType{};
unsigned char m_ImageType{};
unsigned short m_PaletteStart{};
unsigned short m_PaletteLength{};
unsigned char m_PaletteBits{};
unsigned short m_XOrigin{};
unsigned short m_YOrigin{};
unsigned short m_Width{};
unsigned short m_Height{};
unsigned char m_BytesPerPixel{};
unsigned char m_Descriptor{};
}
#ifndef _MSC_VER
__attribute__ ((packed))
#endif // _MSC_VER
;
#ifdef _MSC_VER
#pragma pack(pop)
#endif
std::vector m_FileData;
TGAHeader* m_pHeader{};
void* m_pImageData{};
public:
TGAFile(const std::string& filename)
{
std::ifstream fileStream{ filename, std::ios_base::binary };
if (fileStream.is_open())
{
fileStream.seekg(0, std::ios::end);
m_FileData.resize(static_cast(fileStream.tellg()));
fileStream.seekg(0, std::ios::beg);
fileStream.read(m_FileData.data(), m_FileData.size());
fileStream.close();
m_pHeader = reinterpret_cast(m_FileData.data());
m_pImageData = static_cast(m_FileData.data() + sizeof(TGAHeader));
}
}
unsigned short GetWidth() const
{
return m_pHeader->m_Width;
}
unsigned short GetHeight() const
{
return m_pHeader->m_Height;
}
unsigned char GetBytesPerPixel() const
{
return m_pHeader->m_BytesPerPixel;
}
unsigned int GetDataSize() const
{
return m_FileData.size() - sizeof(TGAHeader);
}
void* GetImageData() const
{
return m_pImageData;
}
};
class Texture
{
private:
unsigned int m_Width{};
unsigned int m_Height{};
unsigned int m_BytesPerPixel{};
unsigned int m_DataSize{};
GLuint m_Id{};
void* m_pImageData;
public:
Texture(const TGAFile& tgaFile)
: Texture(tgaFile.GetWidth(),
tgaFile.GetHeight(),
tgaFile.GetBytesPerPixel(),
tgaFile.GetDataSize(),
tgaFile.GetImageData())
{
}
Texture(unsigned int width,
unsigned int height,
unsigned int bytesPerPixel,
unsigned int dataSize,
void* pImageData)
: m_Width(width)
, m_Height(height)
, m_BytesPerPixel(bytesPerPixel)
, m_DataSize(dataSize)
, m_pImageData(pImageData)
{
}
~Texture() = default;
GLuint GetId() const
{
return m_Id;
}
void Init()
{
GLint packBits{ 4 };
GLint internalFormat{ GL_RGBA };
GLint format{ GL_BGRA };
glGenTextures(1, &m_Id);
glBindTexture(GL_TEXTURE_2D, m_Id);
glPixelStorei(GL_UNPACK_ALIGNMENT, packBits);
glTexImage2D(GL_TEXTURE_2D,
0,
internalFormat,
m_Width,
m_Height,
0,
format,
GL_UNSIGNED_BYTE,
m_pImageData);
}
};
class Shader
{
private:
void LoadShader(GLuint id, const std::string& shaderCode)
{
const unsigned int NUM_SHADERS{ 1 };
const char* pCode{ shaderCode.c_str() };
GLint length{ static_cast(shaderCode.length()) };
glShaderSource(id, NUM_SHADERS, &pCode, &length);
glCompileShader(id);
glAttachShader(m_ProgramId, id);
}
protected:
GLuint m_VertexShaderId{ GL_INVALID_VALUE };
GLuint m_FragmentShaderId{ GL_INVALID_VALUE };
GLint m_ProgramId{ GL_INVALID_VALUE };
std::string m_VertexShaderCode;
std::string m_FragmentShaderCode;
public:
Shader() = default;
virtual ~Shader() = default;
virtual void Link()
{
m_ProgramId = glCreateProgram();
m_VertexShaderId = glCreateShader(GL_VERTEX_SHADER);
LoadShader(m_VertexShaderId, m_VertexShaderCode);
m_FragmentShaderId = glCreateShader(GL_FRAGMENT_SHADER);
LoadShader(m_FragmentShaderId, m_FragmentShaderCode);
glLinkProgram(m_ProgramId);
}
virtual void Setup(const Geometry& geometry)
{
glUseProgram(m_ProgramId);
}
};
class TextureShader
: public Shader
{
private:
const Texture& m_Texture;
GLint m_PositionAttributeHandle;
GLint m_TextureCoordinateAttributeHandle;
GLint m_SamplerHandle;
public:
TextureShader(const Texture& texture)
: m_Texture(texture)
{
m_VertexShaderCode =
"attribute  vec4 a_vPosition;                   \n"
"attribute  vec2 a_vTexCoord;                   \n"
"varying    vec2 v_vTexCoord;                   \n"
"                                               \n"
"void main() {                                  \n"
"   gl_Position = a_vPosition;                  \n"
"   v_vTexCoord = a_vTexCoord;                  \n"
"}                                              \n";
m_FragmentShaderCode =
"#version 150                                   \n"
"                                               \n"
"varying vec2 v_vTexCoord;                      \n"
"uniform sampler2D s_2dTexture;                 \n"
"                                               \n"
"void main() {                                  \n"
"   gl_FragColor =                              \n"
"       texture2D(s_2dTexture, v_vTexCoord);    \n"
"}                                              \n";
}
~TextureShader() override = default;
void Link() override
{
Shader::Link();
m_PositionAttributeHandle = glGetAttribLocation(m_ProgramId, "a_vPosition");
m_TextureCoordinateAttributeHandle = glGetAttribLocation(m_ProgramId, "a_vTexCoord");
m_SamplerHandle = glGetUniformLocation(m_ProgramId, "s_2dTexture");
}
void Setup(const Geometry& geometry) override
{
Shader::Setup(geometry);
glActiveTexture(GL_TEXTURE0);
glBindTexture(GL_TEXTURE_2D, m_Texture.GetId());
glUniform1i(m_SamplerHandle, 0);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
glVertexAttribPointer(
m_PositionAttributeHandle,
geometry.GetNumVertexPositionElements(),
GL_FLOAT,
GL_FALSE,
geometry.GetVertexStride(),
geometry.GetVertices());
glEnableVertexAttribArray(m_PositionAttributeHandle);
glVertexAttribPointer(
m_TextureCoordinateAttributeHandle,
geometry.GetNumTexCoordElements(),
GL_FLOAT,
GL_FALSE,
geometry.GetVertexStride(),
geometry.GetTexCoords());
glEnableVertexAttribArray(m_TextureCoordinateAttributeHandle);
}
};
int main(void)
{
GLFWwindow* window;
// Initialize the library
if (!glfwInit())
{
return -1;
}
glfwWindowHint(GLFW_RED_BITS, 8);
glfwWindowHint(GLFW_GREEN_BITS, 8);
glfwWindowHint(GLFW_BLUE_BITS, 8);
glfwWindowHint(GLFW_DEPTH_BITS, 8);
glfwWindowHint(GLFW_DOUBLEBUFFER, true);
// Create a windowed mode window and its OpenGL context
window = glfwCreateWindow(480, 480, "Hello World", NULL, NULL);
if (!window)
{
glfwTerminate();
return -1;
}
// Make the window's context current
glfwMakeContextCurrent(window);
GLenum glewError{ glewInit() };
if (glewError != GLEW_OK)
{
return -1;
}
TGAFile myTextureFile("earthmap.tga");
Texture myTexture(myTextureFile);
myTexture.Init();
TextureShader textureShader(myTexture);
textureShader.Link();
OBJFile objSphere("sphere.obj");
Geometry sphere(objSphere);
sphere.SetNumVertexPositionElements(3);
sphere.SetNumTexCoordElements(2);
sphere.SetVertexStride(sizeof(float) * 5);
glClearColor(0.0f, 0.0f, 0.0f, 1.0f);
glEnable(GL_CULL_FACE);
glCullFace(GL_BACK);
glEnable(GL_DEPTH_TEST);
// Loop until the user closes the window
while (!glfwWindowShouldClose(window))
{
glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
textureShader.Setup(sphere);
glDrawElements(GL_TRIANGLES,
sphere.GetNumIndices(),
GL_UNSIGNED_SHORT,
sphere.GetIndices());
// Swap front and back buffers
glfwSwapBuffers(window);
// Poll for and process events
glfwPollEvents();
}
glfwTerminate();
return 0;
}
```

清单 14-14：渲染一个带纹理的球体。

清单 14-14 展示了如何使用本节和示例 14-3 中介绍的类来加载和渲染一个 `.obj` 文件。本示例中窗口的创建方式有一些不同。`glfwWindowHint` 函数指定了你希望应用程序的帧缓冲区拥有的一些参数。这里最重要的是深度缓冲区。在现代 GPU 上，深度缓冲区的工作原理是在渲染期间，在每个片段位置存储来自多边形的 z 分量的标准化设备坐标。然后，你可以使用深度测试来允许或禁止在渲染期间向帧缓冲区写入新的颜色。这在渲染球体时非常有用，可以确保球体背面渲染的像素不会覆盖球体正面片段的颜色。

还启用了面剔除，以确保你只看到每个多边形的正面。多边形有两个面：正面和背面。OpenGL 根据顶点的环绕顺序来确定多边形是正面还是背面。默认情况下，OpenGL 确定顶点按逆时针顺序指定的多边形为正面，顶点按顺时针顺序指定的多边形为背面。当对象旋转时，这种情况可能会改变，因此 OpenGL 可以在多边形不朝向相机时尽早丢弃它们。如果你愿意，可以使用 `glFrontFace` 函数更改正面多边形的环绕顺序。

从 [`http://planetpixelemporium.com/earth.html`](http://planetpixelemporium.com/earth.html) 获取的 `earthmap.tga` 纹理被加载，以使球体呈现地球的外观；球体本身是从名为 `sphere.obj` 的文件加载的。通过调用 `glEnable` 并传递 `GL_CULL_FACE` 常量来启用正面剔除；通过调用 `glCullFace` 指定要剔除的面。通过调用 `glEnable` 并传递 `GL_DEPTH_TEST` 来启用深度测试；`glClear` 调用传递了 `GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT`，以确保在每个渲染帧开始时颜色缓冲区和深度缓冲区都被清除。

编译并运行随本书配套网站提供的代码和数据，将生成一个程序，该程序渲染出如图 14-3 所示的地球。

![图 14-3：由清单 14-14 中的代码生成的渲染后的地球](../images/326982_2_En_14_Chapter/326982_2_En_14_Fig3_HTML.jpg)

## 方案 14-5：使用 C++20 模块

### 问题
C++20 提供了模块这一新特性，可与头文件一起使用。你希望尝试使用它们。

### 解决方案
C++20 版本新增了模块特性。虽然并非所有 C++ 编译器都支持该特性，但 `Visual Studio 19` 支持。模块为 C++ 程序和库的组件化提供了另一种解决方案。

### 工作原理
模块是一组独立编译的源代码文件，它能消除或大幅减少与头文件相关的某些问题，并提升编译速度。模块可以按任意顺序导入，无需担心宏重定义问题。为了了解模块的工作原理，我们将先尝试传统的多部分头文件、定义文件和驱动程序应用。然后，我们将用模块实现同样的功能以作对比。

*   多部分文件——通过独立的头文件原型和函数定义文件将类与实现分离

你可以想象，即使只有少数几个类或结构体，你的程序也可能很快变得冗长而混乱。如果你将类所执行的“工作”实现到独立的文件中，即“头文件函数原型”文件和“函数定义”文件，就能使代码更易于阅读和调试。阅读你代码的其他开发者会感谢你这种更清晰的设计。

对于下一个简单示例，你将在空的 C++ 项目中创建三个文件。第一个文件是头文件，其名称（不包括扩展名，因为它将是 `*.h` 文件）与其中一个 `CPP` 文件相同。这些文件将是函数原型文件和函数定义文件。

第一个文件是函数的总体概要，仅说明它们从调用函数接收什么或返回什么。第二个文件精确定义了函数的工作方式。文件名必须相同，因为头文件是作为手动本地库包含的（注意使用双引号 `""` 而非尖括号 `<>`）。当然，所有文件都应位于同一文件夹中。最后一个（即第三个）文件可以使用任何有效名称，但它是实际的驱动程序代码，包含 `int main()`，并执行实际工作。下一个示例只有一个简单函数。当然，你可以有超过三个文件，但驱动程序只有一个。尝试使用三个文件来了解其工作原理。

```
//头文件函数原型文件 simple.h   第 1 部分，共 3 部分
#include 
using namespace std;
class simple
{
public:
void show_stats();
private:
string name = "理发师弗雷德";
};
//函数定义文件
//simple.cpp 第 2 部分，共 3 部分
#include 
#include 
#include "simple.h"
using namespace std;
void simple::show_stats()
{
cout 
#include "simple.h"
using namespace std;
int main()
{
simple Fred;
Fred.show_stats();
system("pause");
return 0;
}
清单 14-15
使用函数原型头文件、函数定义和驱动程序的传统三部分文件
```

现在，让我们看看如何将其转换为模块，并且别忘了在 `Visual Studio 19` 中将项目属性中的 C++ 版本更改为工作草案最新版！将主驱动程序文件添加为标准 C++ 文件，并将模块添加为 `*.ixx` 文件（添加为常规 `CPP` 文件，但将其重命名为 `*.ixx` 扩展名——尽管 ISO 约定未来可能采用 `*.ccpm` 命名）。**需要注意的是，你还需要在 `Visual Studio 16.4.5` 版本中启用模块支持。** 为此，请转到“项目” ➤ “属性” ➤ “配置属性” ➤ “C/C++” ➤ “所有选项” ➤ “启用 C++ 模块(实验性)”，然后从下拉菜单中选择“是”。接下来，我们将编译模块，然后编译最终程序。你将得到一个解决方案、一个项目以及项目中的两个文件。要在 `16.4.5` 版本中使其正常工作，命令提示符将是我们的好帮手。

1.  在 `Visual Studio` 中启动一个 `C++` 空项目，然后添加两个 `C++` 源文件。

2.  对于模块文件，为其命名并添加以下代码：

1.  通过命令行编译模块，选择“工具” ➤ “命令行” ➤ “开发者命令提示符”。

然后输入：`cl -experimental:module -c speech.ixx`

系统应会显示一条消息，大意是这是实验性功能，不提供担保，效果可能因环境而异，等等。无论如何，现在已有一个编译好的 `*.obj` 文件可供使用。在提示符下运行 `dir`（按 Enter）即可查看新创建的文件。

2.  对于主驱动程序文件，为其命名并添加以下代码：

```
//模块 speech.ixx
export module speech;
export const char* show_stats()
{
return "理发师名叫弗雷德！\n\n";
}
清单 14-16
清单 14-15 的模块版本
```

1.  现在，再次在命令行中输入以下内容，以使用 `*.obj` 模块文件编译主应用程序：

`cl -experimental:module main_app.cpp speech.obj`

```
// 驱动程序文件 main_app.cpp
#include 
import speech;
using namespace std;
int main()
{
cout << show_stats() << '\n';
return 0;
}
```

系统会给出正常的实验性警告，但如果一切顺利，并且你的病毒检查程序没有自动删除该文件（某些防病毒程序可能会发生这种情况），请快速执行 `dir` 命令，你应该会看到一个可执行文件。通过输入 `main_app`（按 Enter）运行它，它会告诉你理发师是谁。

# 技术术语与索引

A
- `Accept` 方法
- `Add` 函数
- `ai_family` 字段
- `ai_flags` 参数
- `ai_socktype` 字段
- `apt-get` 命令

B
- `begin`/`end` 方法
- `BeginConsumption` 方法
- Berkeley 套接字
- OS X 应用程序
  - `ai_family` 字段
  - `ai_socktype` 字段
  - 代码实现
  - 命令行工具
  - DNS
  - `getaddrinfo` 函数
  - `socket` 函数
  - Xcode IDE
  - `send`/`receive` 函数
- `Accept` 方法
- `Bind` 方法
  - 客户端代码实现
- `Close` 方法
- 代码实现
- `Connect` 方法
- `IsValid` 方法
- `Listen` 方法
- `Receive` 方法
- `Socket` 类
- `WinsockWrapper` 类
  - 封装 Winsock
  - Ubuntu, Eclipse
  - `ai_socktype` 字段
  - 代码实现
- C++项目设置窗口
- `getaddrinfo` 函数
- Google HTTP 网络服务器
- IP 地址
- `socket` 函数
- `Bind` 方法
- 位运算符
  - `&` (`AND`)运算符
  - `<<` 和 `>>` 运算符
  - `^` (`异或`)运算符
  - `|` (`OR`)运算符
- `boost::format` 函数
- `break` 命令
- `breakpoint` 命令

C
- 缓存行
- `ChangeName` 函数
- `chrono::duration_cast` 模板
- `clang` 命令
- Clang 编译器
- 类
  - 访问修饰符
  - 拷贝构造函数/赋值运算符
  - 深拷贝
  - `delete` 关键字
  - 禁止
  - 显式
  - 隐式
  - 浅拷贝
  - 定义
  - 析构函数
  - 初始化
  - 构造函数
  - 成员变量
  - 成员方法
  - 成员变量
  - 移动构造函数/赋值运算符
  - 虚函数
- 时钟频率
- `Close` 方法
- 逗号分隔值(`.csv`)文件
- 公共语言运行时(`CLR`)
- 比较函数
- 编译时常量, `constexpr`
- 并发编程
  - `condition_variable` 类
  - `notify_all` 方法
  - `reference_wrapper` 模板
  - 线程通信
  - `ThreadTask` 函数
  - `try_lock` 方法
  - `wait` 方法
  - 双缓冲消息队列
  - `BeginConsumption` 方法
  - 类定义
  - `Consume` 方法
  - `currentSwapCount` 变量
  - `main` 函数
  - 消息队列, 动作
  - `∗` 运算符
  - `RunningTotal` 类
  - `Swap` 方法
  - `Task` 函数
  - `mutex`
  - 数据竞争
  - `lock_guard` 类
  - `MyManagedObject` 类
  - `promise`/`future` 对象
  - `async` 函数
  - 数据存储
  - `get_future` 方法
  - HTTP 请求
  - `packaged_task`
  - `promise` 模板
  - `set_value` 方法
  - 线程创建
  - 数据竞争
  - `detach` 方法
  - `join` 方法
- 内存池函数
- `MyManagedObject` 实例
- 静态向量
- Surface Pro 2
- 线程
  - `ThreadTask` 函数
  - `condition_variable` 类
  - `condition_variable::wait` 方法
- `constexpr` 关键字
- `Consume` 方法
- `continue` 命令
- `count` 函数
- `count_if` 函数
- C++11 标准
- C++编程语言
- boost 库
  - 代码实现
  - 编译模式
  - 调试
  - Cygwin/Linux
  - OS X 操作系统
  - GDB
  - HelloWorld.cpp 文件
  - ISO 标准
  - LLDB 调试器
  - 底层语言
  - OS X
  - 文本编辑器
  - Ubuntu 操作系统
  - Windows 操作系统
- `crbegin` 和 `crend` 方法
- C++20
- 当前日期和时间
- 比较时间
- `count` 方法
- `system_clock::now` 方法
- `time_point` 结构

D
- 析构函数
- `detach` 方法
- 域名服务(`DNS`)
- 点(`.`)运算符

E
- `emplace` 方法

F
- 面剔除
- `final` 关键字
- `find` 函数
- `finish` 命令
- `for_each` 函数
- `frame variable` 命令

G
- `get_future` 方法
- `GetNumberOfWheels` 方法
- `GetString` 方法
- `GetTexCoords` 方法
- `GetValue` 方法
- `glClearColor` 函数
- `glDrawElements` 函数
- `glewInit` 函数
- GLEW 库
- `glFrontFace` 函数
- `glfwPollEvents` 函数
- `glfwSwapBuffers` 函数
- `glfwTerminate` 函数
- `glfwWindowHint` 函数
- GL 着色语言(`GLSL`)

H
- 哈希数据
- `help` 命令
- `shrink_to_fit` 方法

I
- `info` 命令
- 继承
  - 基类
  - 接口创建
  - 成员变量/方法, 访问说明符
  - `private` `protected` `public`
  - 方法隐藏
  - 方法重写
  - 多重
  - `virtual` 关键字
- 初始化列表, 对象
  - 构造对象
  - 构造向量, 统一初始化
  - 显式用法
  - 输出向量
- 构造函数
- `initializer_list` 变量
- `IsGreater` 函数
- `IsValid` 方法

J, K
- Java 虚拟机(`JVM`)

L
- Lambda 表达式
  - 数组转向量
  - 数组值
  - 捕获块
  - 闭包存储于变量
  - Cygwin
  - 函数模板
  - `mutable` 闭包
  - `myCopy`
  - 按值传递
  - `typeid`
- `Listen` 方法
- LLDB 调试器
- 逻辑运算符
  - `&&`运算符
  - `||`运算符
- Lua
  - C++函数
  - 代码实现
  - 构造函数类
  - 析构函数类
  - Lua
  - LuaCode1.lua 文件
  - LuaFunction
  - LuaTable 类
  - C 函数
  - 协程
  - 代码实现
  - Lua
  - LuaCode4.lua 文件
  - `lua_newthread` 函数
  - LuaThread 类
  - `m_IsThread` 布尔值
- `CreateCFunction`
- 流程控制
  - `break` 语句
  - `elseif` 语句
  - `for` 循环语句
  - `if` 语句
  - `ipairs`/`pairs` 函数
  - `while` 语句
- 函数
  - `ChangeName` 函数
  - 定义
  - `GetValue` 函数
  - `return`
- 函数库项目
  - Eclipse
  - Visual studio
- 表
  - 关联数组
  - 创建 C 风格数组
  - `insert` 函数
  - `#`运算符
  - `remove` 函数
  - 移除对象
  - 变量
  - 算术运算符
  - 动态类型语言
  - 浮点数
  - 数字, 非数字
  - 字符串
  - 数字, 转字符串
- Xcode 项目
- `LuaFunction::Call` 方法
- 左值和右值引用
  - 拷贝构造函数
  - `default` 关键字
  - 移动构造函数
  - 移动语义
  - 性能优势
  - 静态计数器

M
- `Manager::GetSingleton` 函数
- 内存
  - 数组
  - `new`/`delete` 函数
  - 定义
  - `delete` 函数
  - 碎片化问题
  - `GetCount` 方法
  - 堆内存
  - 数组
  - `new`/`delete` 运算符
  - `delete` 运算符
  - 解引用运算符
  - `new`/`delete` 运算符
  - 指针
  - 高精度计时器
  - `chrono`
  - `duration_cast`
  - `RunTest` 函数
  - 内存访问模式, 性能
- `new`/`delete` 运算符
- 添加头文件到内存
- 宏 `malloc`
- `MemoryHeader` 结构
- `MyClass` 定义
- `SmallBlockAllocator` 类
- `ReferenceCount` 类
- `SharedMyClass`
- `shared_ptr` 模板
  - 创建
  - 动态内存, 转移
  - `MyClass` 析构函数
  - `SharedMyClass` 实例
  - 小块分配器类
- `SmartPointer` 类
  - 代码实现
  - 构造函数
  - 拷贝构造函数
  - 析构函数
  - 移动构造函数
- `MyStruct` 实例
- `ReferenceCount` 对象
- 栈内存
- 类变量
- 反汇编视图
  - `ebp` 寄存器
  - `esp` 寄存器
  - 多个作用域
  - 栈帧创建
  - x86 汇编语言
- 静态内存
- 全局变量, 掩码
- 无符号整数
- 全局变量
- `unique_ptr` 模板
  - 创建
  - 动态内存, 转移
- `swap` 函数
- 方法重写
- `min_element` 函数
- `move` 函数
- 多重继承
- 多线程编程
- `myClosure` 变量
- `myThread` 变量

N
- 网络协议
  - `ANSWER` 消息
  - 客户端代码实现
  - `FINISHED` 消息
  - HTTP
  - `ProtocolThread` 函数
  - `QUESTION` 消息
  - `QUIT` 消息
  - 服务器代码实现
  - `Socket` 类
  - `socket` 连接
- `stringstream`
- `next` 命令
- 数字
  - 位运算符
    - `&`
    - `<<`
    - `>>`
    - `^`
    - `|`
  - 十六进制值
  - 整数
  - `cinttypes` 定义
  - `int32_t` 类型
  - 运算符
  - 类型
  - 无符号类型
  - 变量
  - 逻辑运算符
    - `&&`
    - `||`
  - 飞船运算符

O
- `override` 关键字

P, Q
- `Page` 类
  - `Alloc` 方法
  - 数组
  - 构造函数/析构函数
  - 定义
  - `Free` 方法
  - `IsEmpty` 方法
  - `SmallBlockAllocator` 类
- `pairs` 函数
- 参数变量
- Pixel 指针
- `make_unique` 模板
- `shared_ptr` 实例
- `unique_ptr` 实例
- `weak_ptr` 实例
- `print` 函数
- `print` 命令
- `Private` 访问说明符
- `Protected` 访问说明符
- `public` 访问说明符

R
- `rbegin` 方法
- `Receive` 方法
- `reference_wrapper` 模板
- 关系运算符
  - 相等
  - 大于
  - 不等
  - 小于
- `rend` 方法
- 资源获取即初始化(`RAII`)模式
- `RunningTotal::operator∗`方法

S
- SDBM 哈希算法
- `seekg` 方法
- `set_value` 方法
- `showbase` 标志
- `Singleton` 基类
- `SmallBlockAllocator` 类
- `SOCK_DGRAM` 类型
- `Socket` 类
- 排序算法
- 飞船运算符/三路比较运算符
- 标准模板库(`STL`)
  - `std::for_each` 算法
  - `step` 命令
- STL 算法
  - `count` 函数
  - `count_if` 函数
  - `find` 函数
  - `for_each` 函数
  - 迭代器
    - `const_iterator`
    - `const_reverse_iterator`
    - `int` 类型
    - `for` 循环
    - `myVector` 集合
    - 非常量访问
    - `reverse_iterator`
  - 向量
    - `min_element` 函数
    - 比较函数
    - `GetValue` 方法
    - `<`运算符
    - 数据集
    - 排序算法
- STL 容器
  - C 风格数组
  - 迭代器和算法
  - `for` 循环, 基于范围的
  - 指定初始化
  - `forward_list` 容器
  - `list`
  - `map`
  - `set`
  - `emplace` 方法
  - 从高到低
  - `SetObject` 类
  - `unordered_map` 容器
  - `unordered_set` 容器
  - 向量模板
    - `capacity` 方法
    - `emplace` 方法
    - 减少容量
    - 移除元素
    - 调整大小
    - `shrink_to_fit`
- `Swap` 函数

T
- `tellg` 方法
- `template` 关键字
- 模板
  - `Add` 函数
  - 类创建
  - 显式/隐式特化
  - 非模板函数
  - 部分特化
  - `Add` 函数
  - `+` 和 `<<` 运算符, `MYClass` 类
  - 代码实现
  - 隐式属性
  - `Print` 函数
  - SDBM 哈希函数
  - Bruce Sutherland
  - 代码实现
  - 调试构建
  - 哈希值
  - 元编程
  - 递归
  - `Singleton` 基类
- `Texel`
- 文本
  - `boost:: :format` 函数
  - boost 库
  - Localization Manager
  - 构造函数方法
  - `enum` 类
  - `GetString` 方法
  - `manager` 类
  - 数字/货币数据
  - `SetLanguage` 方法
  - 截图, HxD
  - `string.csv` 文件
  - 代码实现
  - `getline` 方法
  - `ifstream` 类
  - `std` `stringstream` 对象
  - 文本编辑器
  - 字符串字面量
  - C++14 风格
  - 编译器
  - 调试/非调试字面量
  - 编辑 `exe` 文件
  - `NDEBUG` 预处理器
  - 非常量指针
  - 移除调试
  - 运行时错误
  - XML 文档
  - `atoi` 函数
  - 数据结构
  - 加载字符串数据
  - `parse` 方法
  - `seekg` 方法
  - 电子表格文件
  - `tellg` 方法
  - `unsigned int`
  - `while` 循环
- `Texture::Init` 函数
- `TextureShader::Setup` 函数
- `thread::hardware_concurrency` 方法
- `thread_local` 关键字
- `ThreadTask` 函数
- 3D 图形
  - GLFW
  - 代码实现
  - `glewInit` 函数
  - `glfwCreateWindow` 函数
  - `glfwPollEvents` 函数
  - `glfwSwapBuffers` 函数
  - `glfwTerminate` 函数
  - OpenGL API
  - `OBJFile` 类
  - `earthmap.tga` 纹理
  - 面剔除
  - `Geometry` 类
  - `glfwWindowHint` 函数
  - 加载数据
  - 渲染纹理球体
  - 渲染三角形属性
  - `BasicShader` 类
  - 代码实现
  - `Geometry` 类
  - `glClearColor` 函数
  - `glDrawElements` 函数
  - `glewInit` 函数
  - `LoadShader` 方法
  - `Shader` 类
  - 纹理四边形
  - 代码实现
  - `Geometry` 类
  - `GetTexCoords` 方法
  - `ifstream` 对象
  - `Init` 方法
  - 映射
  - `Texture` 类
  - `TextureShader` 类
- TGA 文件类
  - `TGAHeader` 字段
- `time_t` 类型
- `try_lock` 方法
- 类型推导
  - `auto` 关键字
  - `auto` 关键字, 统一初始化
  - `auto` 推导返回类型
  - `decltype` 关键字
  - 返回类型推导
  - 返回类型
  - 函数模板
  - 函数
  - `typeid` 方法

U
- Ubuntu 操作系统
- `unique_lock`
- `unordered_map::find` 方法
- `until` 命令

V
- 变量初始化
- 编译时窄化转换
  - `MyClass`
  - 防止窄化转换
  - 统一初始化
  - 最令人头疼的解析问题
- `vector::end` 方法
- `vector::cend` 方法
- 虚函数
- `virtual` 关键字

W, X, Y, Z
- Windows 操作系统
  - `clang` 命令
  - Cygwin
  - 安装程序
- Winsock 套接字
  - 附加依赖项对话框
  - `ai_family` 字段
  - `ai_socktype` 字段
  - 代码实现
  - DNS
  - `getaddrinfo` 函数
  - 库
  - 链接器输入选项
  - SDL
  - `servinfo`
  - `socket` 函数
  - Visual Studio 向导
  - Win32 应用程序向导