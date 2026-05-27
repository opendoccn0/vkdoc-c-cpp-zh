# 12. 网络编程

通过互联网进行通信正成为许多现代计算机程序中越来越不可或缺的一部分。很难找到不连接到同一程序的另一个实例，或不连接到为程序或应用的某些部分提供基本功能的 Web 服务器的程序。这为开发者创造了专攻网络编程领域的机会。在编写联网程序时，你可以采用几种不同的方法，使用高级库是一种有效的技术；然而，本章将介绍可在 macOS、Linux 和 Windows 上使用的 `Berkeley Sockets` 库。

`Berkeley Sockets` 最早于 1983 年出现在 Unix 操作系统中。该操作系统在 20 世纪 80 年代末摆脱了版权问题的束缚，使得 `Berkeley Sockets` API 成为当今大多数操作系统上使用的标准实现。即使 Windows 不直接支持 `Berkeley`，其网络 API 也几乎与 `Berkeley` 标准 API 完全相同。再加上 Linux 作为操作系统的使用日益增多，你很快就会看到本章的价值。

我们将介绍如何创建和使用套接字来生成能够通过网络（如互联网）相互通信的程序。配方 12-1、12-2 和 12-3 涵盖了当今主要操作系统的相同内容。你应该阅读与你正在使用的开发系统相关的配方，然后再继续。

## 配方 12-1. 在 macOS 上设置 Berkeley Sockets 应用程序

### 问题

你想创建一个可以在 macOS 上使用的网络套接字程序。

### 解决方案

macOS 将 `Berkeley Sockets` API 作为操作系统的一部分提供，无需借助外部库即可使用。

### 工作原理

苹果提供了 Xcode IDE，你可以用它从苹果电脑上构建 macOS 应用程序。Xcode 可从 App Store 免费获取。安装后，你可以使用 Xcode 创建程序，并在你选择的计算机上运行。本教程将创建一个命令行程序，用于连接互联网并打开一个到服务器的套接字。

首先，你需要为你的应用程序创建一个有效的项目。打开 Xcode，选择图 12-1 中所示的“创建新 Xcode 项目”选项。

![../images/326982_2_En_12_Chapter/326982_2_En_12_Fig1_HTML.jpg](img/326982_2_En_12_Fig1_HTML.jpg)

图 12-1

Xcode 欢迎界面，其中包含“创建新 Xcode 项目”选项

系统会要求你选择要创建的应用程序类型。在 macOS 应用程序类别下选择“命令行工具”选项；图 12-2 显示了此窗口。

![../images/326982_2_En_12_Chapter/326982_2_En_12_Fig2_HTML.jpg](img/326982_2_En_12_Fig2_HTML.jpg)

图 12-2

macOS 应用程序命令行工具选项

接下来，系统会要求你指定一个文件夹来存储项目文件。完成此操作后，主 Xcode 窗口将打开，你可以从左侧的项目视图中选择源文件。将新 CPP 文件中的代码替换为清单 12-1 中的代码，以创建一个打开到 Google HTTP Web 服务器套接字的应用程序。

```cpp
#include 
#include 
#include 
#include 
using SOCKET = int;
using namespace std;
int main(int argc, const char * argv[])
{
addrinfo hints{};
hints.ai_family = AF_UNSPEC;
hints.ai_socktype = SOCK_STREAM;
addrinfo *servinfo{};
getaddrinfo("www.google.com", "80", &hints, &servinfo);
SOCKET sockfd{
socket(servinfo->ai_family, servinfo->ai_socktype, servinfo->ai_protocol)
};
int connectionResult{ connect(sockfd, servinfo->ai_addr, servinfo->ai_addrlen) };
if (connectionResult == -1)
{
cout << "Connection failed!" << endl;
}
else
{
cout << "Connection successful!" << endl;
}
freeaddrinfo(servinfo);
return 0;
}
// 清单 12-1
// 打开一个伯克利套接字
```

为了让你完全理解清单 12-1 中的代码，需要先简要介绍互联网的工作原理。在连接到服务器之前，你需要知道它的地址。最好通过域名系统（DNS）来查找。DNS 的工作原理是缓存给定主机名的服务器地址。在此示例中，你向 DNS 请求与 `www.google.com` 关联的地址。如果你要创建的程序运行在自己的网络上，可以手动指定服务器的 IP 地址，但对于使用互联网访问信息的程序，这通常不可行。服务器可能会迁移，IP 地址也可能在不同时间因不同系统而更改或重用。`getaddrinfo` 函数向 DNS 请求与 `www.google.com` 在端口 80 上关联的地址。

特定服务的服务器地址通常由两部分组成：要连接的计算机的 IP 地址，以及该服务器上你想要通信的特定服务的端口。万维网使用 HTTP 协议进行通信，该协议通常配置为使用端口 80 提供数据。你可以在清单 12-1 中看到，这正是你尝试在远程计算机上建立连接所使用的端口。

`getaddrinfo` 函数将网址、端口和两个 `addrinfo struct` 作为参数。第一个 `struct` 向 DNS 服务提供一些提示，说明你想要与远程计算机建立何种类型的连接。目前最重要的两个字段是 `ai_family` 和 `ai_socktype`。

`ai_family` 字段指定你希望为程序检索的地址类型。这允许你指定是否需要 IPv4、IPv6、NetBIOS、红外或蓝牙地址。清单 12-1 中提供的选项是未指定的，这允许 `getaddrinfo` 函数返回所请求网址的所有有效 IP 地址。这些有效的 IP 地址由相同的 `addrinfo struct` 表示，并通过提供给 `getaddrinfo` 第四个参数的指针传回程序。

`ai_socktype` 字段允许你指定要与相关套接字一起使用的传输机制类型。清单 12-1 中的 `SOCK_STREAM` 选项创建了一个使用 TCP/IP 作为传输机制的套接字。这种类型的套接字允许你发送保证按顺序到达目的地的信息包。本章中使用的另一种传输机制类型是 `SOCK_DGRAM`。这种传输机制不保证数据包会到达，也不保证它们会按预期顺序到达；然而，它没有 TCP/IP 机制带来的开销，因此可以在计算机之间以更低的延迟发送数据包。

`getaddrinfo` 函数返回的 `servinfo` 可用于创建套接字。套接字文件描述符通过 `socket` 函数获得，该函数接收来自 `servinfo` 结构的信息。在这种情况下，`servinfo` 结构可能是一个链表，因为 Google 同时支持 IPv4 和 IPv6 地址格式。你可以在此处编写代码来选择要使用的地址并采取相应操作。只要链表还有更多元素，`ai_next` 字段就存储指向链表中下一个元素的指针。`ai_family`、`ai_socktype` 和 `ai_protocol` 变量都被传递给 `socket` 函数，以创建一个有效的套接字供使用。一旦你有了一个有效的套接字，就可以调用 `connect` 函数。`connect` 函数接收套接字 ID、来自包含地址的 `servinfo` 对象的 `ai_addr` 字段，以及用于确定地址长度的 `ai_addrlen`。如果连接未成功建立，你会从 `connect` 收到返回值 -1。清单 12-1 通过打印连接是否成功来演示这一点。

## 教程 12-2. 在 Ubuntu 上的 Eclipse 中设置 Berkeley Sockets 应用程序

### 问题

你希望创建一个可以在 Ubuntu 上使用 Eclipse 的网络套接字程序。

### 解决方案

Ubuntu 将 `Berkeley Sockets` API 作为操作系统的一部分提供，无需借助外部库即可使用。

### 工作原理

Eclipse IDE 可用于在运行 Linux 的计算机上构建应用程序。Eclipse 可从 Ubuntu 软件中心免费获取。安装后，您可以使用 Eclipse 创建程序，并在您选择的计算机上运行。本教程将创建一个命令行程序，该程序可连接互联网并与服务器建立套接字连接。

首先，您需要为应用程序创建一个有效的项目。打开 Eclipse，从菜单栏中选择 `Project ➤ New` 选项。此时将打开新建项目向导，如图 12-3 所示。

![../images/326982_2_En_12_Chapter/326982_2_En_12_Fig3_HTML.jpg](img/326982_2_En_12_Fig3_HTML.jpg)

图 12-3

Eclipse 新建项目向导

新建项目向导允许您选择 `C++ Project` 选项。然后，点击 `Next`，您将看到如图 12-4 所示的 C++ 项目设置窗口。

![../images/326982_2_En_12_Chapter/326982_2_En_12_Fig4_HTML.jpg](img/326982_2_En_12_Fig4_HTML.jpg)

图 12-4

Eclipse C++ 项目设置窗口

在此窗口中，您可以命名项目并决定其创建位置。在 `Project type` 下，选择 `Executable ➤ Hello World C++ Project`。这样做将创建一个配置为可执行文件的项目，并包含一个用于添加您自己代码的源文件。

将新 CPP 文件中的代码替换为清单 12-2 中的代码，以创建一个与 Google HTTP Web 服务器建立套接字连接的应用程序。

> **注意**
>
> 以下代码和描述与教程 12-1 完全相同。如果您已阅读过此内容，可以跳到教程 12-4。如果您因为 macOS 与您无关而跳过了教程 12-1，请继续阅读。

```cpp
#include 
#include 
#include 
#include 
using SOCKET = int;
using namespace std;
int main(int argc, const char * argv[])
{
addrinfo hints{};
hints.ai_family = AF_UNSPEC;
hints.ai_socktype = SOCK_STREAM;
addrinfo *servinfo{};
getaddrinfo("www.google.com", "80", &hints, &servinfo);
SOCKET sockfd{
socket(servinfo->ai_family, servinfo->ai_socktype, servinfo->ai_protocol)
};
int connectionResult{ connect(sockfd, servinfo->ai_addr, servinfo->ai_addrlen) };
if (connectionResult == -1)
{
cout << "Connection failed!" << endl;
}
else
{
cout << "Connection successful!" << endl;
}
freeaddrinfo(servinfo);
return 0;
}
// 清单 12-2
// 打开一个伯克利套接字
```

清单 12-2 中的代码需要先简要了解互联网的工作原理，才能完全理解其过程。在连接到服务器之前，您需要知道其所在地址。最好通过域名系统 (DNS) 来查找。DNS 的工作原理是缓存给定主机名的服务器地址。

在此示例中，您向 DNS 请求与 `www.google.com` 关联的地址。如果您正在创建的程序要在自己的网络上运行，您可以手动指定服务器的 IP 地址，但对于使用互联网访问信息的程序来说，这通常是不可能的。服务器可能会被移动，IP 地址也可能会在不同时间因不同系统而更改或重用。`getaddrinfo` 函数向 DNS 请求与 `www.google.com` 在端口 80 上关联的地址。

特定服务的服务器地址通常由两部分组成：要连接的计算机的 IP 地址，以及您希望与之通信的该服务器上特定服务的端口。万维网使用 HTTP 协议进行通信，该协议通常配置为使用端口 80 提供数据。您可以在清单 12-2 中看到，这正是您尝试在远程计算机上建立连接的端口。

`getaddrinfo` 函数将网址、端口和两个 `addrinfo struct` 作为参数。第一个 `struct` 向 DNS 服务提供一些提示，说明您希望与远程计算机建立何种类型的连接。此时最重要的两个字段是 `ai_family` 和 `ai_socktype`。

`ai_family` 字段指定您希望为程序检索的地址类型。这允许您指定是否需要 IPv4、IPv6、NetBIOS、红外或蓝牙地址。清单 12-2 中提供的选项是未指定的，这允许 `getaddrinfo` 函数返回所请求网址的所有有效 IP 地址。这些有效的 IP 地址由相同的 `addrinfo struct` 表示，并通过提供给 `getaddrinfo` 第四个参数的指针传回程序。

`ai_socktype` 字段允许您指定要与相关套接字一起使用的传输机制类型。清单 12-2 中的 `SOCK_STREAM` 选项创建了一个使用 TCP/IP 作为传输机制的套接字。这种类型的套接字允许您发送保证按顺序到达目的地的信息包。本章中使用的唯一另一种传输机制类型是 `SOCK_DGRAM` 类型。这种传输机制不保证数据包能够到达或按预期顺序到达；但是，它没有 TCP/IP 机制带来的相同开销，因此可以以更低的延迟在计算机之间发送数据包。

`getaddrinfo` 函数返回的 `servinfo` 可用于创建套接字。套接字文件描述符通过 `socket` 函数获得，该函数接收来自 `servinfo` 结构的信息。在这种情况下，`servinfo` 结构可能是一个链表，因为 Google 同时支持 IPv4 和 IPv6 地址格式。

您可以在此处编写代码来选择要使用的地址并采取相应操作。只要列表还有更多元素，`ai_next` 字段就会存储指向列表中下一个元素的指针。`ai_family`、`ai_socktype` 和 `ai_protocol` 变量都被传递给 `socket` 函数，以创建一个有效的套接字供使用。一旦拥有有效的套接字，您就可以调用 `connect` 函数。`connect` 函数接收套接字 ID、来自包含地址的 `servinfo` 对象的 `ai_addr` 字段，以及用于确定地址长度的 `ai_addrlen`。如果连接未成功建立，您将从 `connect` 收到返回值 -1。清单 12-2 通过打印连接是否成功来演示这一点。

## 教程 12-3. 在 Windows 上的 Visual Studio 中设置 Winsock 2 应用程序

### 问题

您希望创建一个可在 Windows 机器上使用的网络套接字程序。

### 解决方案

微软提供了 `Winsock` 库，该库支持计算机之间基于套接字的通信。

### 工作原理

Windows 操作系统不像 macOS 或 Ubuntu 那样自带原生 Berkeley Sockets 实现。相反，微软提供了 Winsock 库。幸运的是，这个库与 Berkeley Sockets 库非常相似，以至于大部分代码在这三个平台之间可以互换。你可以通过打开 Visual Studio 并选择“创建新项目”选项，来创建一个使用 Winsock 的新 C++ 应用程序。这样做会打开如图 12-5 所示的“新建项目”向导。

![../images/326982_2_En_12_Chapter/326982_2_En_12_Fig5_HTML.jpg](img/326982_2_En_12_Fig5_HTML.jpg)

图 12-5 Visual Studio 新建项目向导

你需要创建一个空项目来运行本章的示例代码。选中它，点击“下一步”，然后输入名称，并选择一个文件夹来存储数据；接着点击“创建”。右键单击“源文件”以添加一个新项，即一个 C++ 源文件。此界面如图 12-6 所示。

![../images/326982_2_En_12_Chapter/326982_2_En_12_Fig6_HTML.jpg](img/326982_2_En_12_Fig6_HTML.jpg)

图 12-6 Win32 应用程序向导

完成上述操作后，你会看到一个可用的项目。不过，该项目并不支持套接字，因为 Windows 要求你链接一个库来提供套接字支持。你可以通过右键单击“解决方案资源管理器”窗口中的项目，并选择“属性”来完成此操作。指定要链接的库。右键单击项目 ➤ 链接器 ➤ 输入。图 12-7 显示了选中特定选项后的窗口。

![../images/326982_2_En_12_Chapter/326982_2_En_12_Fig7_HTML.jpg](img/326982_2_En_12_Fig7_HTML.jpg)

图 12-7 Visual Studio 链接器输入选项

你需要在“附加依赖项”部分添加一个新库。选择此选项，并点击向下箭头以打开如图 12-8 所示的编辑对话框。

![../images/326982_2_En_12_Chapter/326982_2_En_12_Fig8_HTML.jpg](img/326982_2_En_12_Fig8_HTML.jpg)

图 12-8 附加依赖项对话框

Winsock API 由 `Ws2_32.lib` 静态库提供。在文本框中输入此值，然后点击“确定”。这允许你在程序中毫无问题地使用 Winsock 2 API。

将新 CPP 文件中的代码替换为代码清单 12-3 中的代码，以创建一个打开套接字连接到 Google HTTP Web 服务器的应用程序。不过，请确保你的机器上有 `ws2_32.lip` 文件，可以通过搜索来检查。如果没有，请从 [`www.dlldownloader.com/ws2_32-dll/`](http://www.dlldownloader.com/ws2_32-dll/) 等网站免费下载，并将该文件同时放置在 Visual Studio 的 `lib` 目录和你的项目目录中。

**注意**：以下代码和描述与技巧 12-1 基本相同。然而，某些部分是 Windows 特有的。如果你已经阅读过这些内容，可以只关注 Windows 特有的部分，然后跳到技巧 12-4。如果你跳过了技巧 12-1 和技巧 12-2，请继续阅读。

```cpp
#include 
#include 
#include 
using namespace std;
int main(int argc, char* argv[])
{
WSADATA wsaData;
if (WSAStartup(MAKEWORD(2, 2), &wsaData) != 0)
{
return 1;
}
addrinfo hints{};
hints.ai_family = AF_UNSPEC;     // 不关心 IPv4 还是 IPv6
hints.ai_socktype = SOCK_STREAM; // TCP 流套接字
// 准备连接
addrinfo* servinfo{};  // 将指向结果
getaddrinfo("www.google.com", "80", &hints, &servinfo);
SOCKET sockfd{ socket(servinfo->ai_family, servinfo->ai_socktype, servinfo->ai_protocol) };
int connectionResult{ connect(sockfd, servinfo->ai_addr, servinfo->ai_addrlen) };
if (connectionResult == -1)
{
cout << "连接失败！" << endl;
}
else
{
cout << "连接成功！" << endl;
}
freeaddrinfo(servinfo);
WSACleanup();
return 0;
}
```

代码清单 12-3 打开一个 Winsock 套接字

![../images/326982_2_En_12_Chapter/326982_2_En_12_Fig9_HTML.jpg](img/326982_2_En_12_Fig9_HTML.jpg)

图 12-9 成功运行代码清单 12-3 的输出

代码清单 12-3 中加粗的代码部分是 Windows 套接字库所特有的，不能移植到 Unix 和 macOS 的 Berkeley Sockets 实现中。Windows 要求你的程序启动和关闭 Winsock 库。这是通过使用 `WSAStartup` 和 `WSACleanup` 函数实现的。另一个细微的区别是，Winsock API 将 `SOCKET` 类型指定为 `unsigned int`。macOS 和 Ubuntu 中的 Berkeley 实现都从 `socket` 函数返回一个标准的 `int`。代码清单 12-1 和代码清单 12-2 使用类型别名来指定 `SOCKET` 类型，以使代码看起来更具可移植性；然而，这些类型在不同平台之间仍然不同。

为了让你完全理解正在发生的事情，这段代码需要简要介绍一下互联网的工作原理。在连接到服务器之前，你需要知道它所在的地址。最好通过域名服务（DNS）来查找。DNS 的工作原理是缓存给定主机名的服务器地址。在这个例子中，你向 DNS 请求与 [`www.google.com`](http://www.google.com) 关联的地址。如果你正在创建一个在你自己的网络上运行的程序，你可以手动指定服务器的 IP 地址，但对于使用互联网访问信息的程序来说，这通常是不可能的。服务器可能会被移动，IP 地址可能会被更改，或者在不同时间被不同的系统重用。`getaddrinfo` 函数向 DNS 请求与 [`www.google.com`](http://www.google.com) 在端口 80 上关联的地址。

特定服务的服务器地址通常由两部分组成：要连接到的计算机的 IP 地址，以及该服务器上你想要与之通信的特定服务的端口。万维网使用 HTTP 协议进行通信，该协议通常配置为使用端口 80 提供数据。你可以在代码清单 12-3 中看到，这就是你尝试在远程计算机上建立连接的端口。

`getaddrinfo` 函数将网址、端口和两个 `addrinfo struct` 作为参数。第一个 `struct` 向 DNS 服务提供一些关于你想要与远程计算机建立的连接类型的提示。目前最重要的两个字段是 `ai_family` 和 `ai_socktype`。

`ai_family` 字段指定了你希望为程序检索的地址类型。这允许你指定是想要 IPv4、IPv6、NetBIOS、红外还是蓝牙地址。代码清单 12-3 中提供的选项是未指定的，这允许 `getaddrinfo` 函数返回所请求网址的所有有效 IP 地址。这些有效的 IP 地址由相同的 `addrinfo struct` 表示，并通过提供给 `getaddrinfo` 第四个参数的指针传回给程序。

`ai_socktype` 字段允许你指定要与相关套接字一起使用的传输机制类型。代码清单 12-3 中的 `SOCK_STREAM` 选项创建了一个使用 TCP/IP 作为传输机制的套接字。这种类型的套接字允许你发送保证按顺序到达目的地的信息包。本章中使用的唯一另一种传输机制类型是 `SOCK_DGRAM` 类型。这种传输机制不保证数据包会到达，也不保证它们会按预期顺序到达；然而，它没有 TCP/IP 机制带来的那些开销，因此可以在计算机之间以更低的延迟发送数据包。

由 `getaddrinfo` 函数返回的 `servinfo` 可用于创建套接字。套接字文件描述符是从 `socket` 函数获得的，该函数接收来自 `servinfo` 结构的信息。`servinfo` 结构在这种情况下可能是一个链表，因为 Google 同时支持 IPv4 和 IPv6 地址格式。你可以在这里编写代码来选择要使用的地址并采取相应的操作。只要列表还有更多元素，`ai_next` 字段就存储一个指向列表中下一个元素的指针。`ai_family`、`ai_socktype` 和 `ai_protocol` 变量都被传递给 `socket` 函数，以创建一个有效的套接字供使用。一旦你有了一个有效的套接字，就可以调用 `connect` 函数。`connect` 函数接收套接字 ID、来自包含地址的 `servinfo` 对象的 `ai_addr` 字段，以及用于确定地址长度的 `ai_addrlen`。如果连接未成功建立，你会从 `connect` 收到返回值 -1。代码清单 12-3 通过打印连接是否成功来演示这一点。

## 方案 12-4：在两个程序之间创建套接字连接

### 问题

你需要编写一个网络客户端程序和一个服务器程序，使它们能够通过网络进行通信。

### 解决方案

你可以使用伯克利套接字 API 通过套接字发送和接收数据。

### 工作原理

Berkeley Sockets 被设计用于通过网络发送和接收信息。该 API 提供了 `send` 和 `recv` 函数来实现这一目标。使其正常工作的难点在于，你必须确保套接字已正确配置以进行数据传输。在设置套接字时，接收数据所需的操作与发送数据所需的操作截然不同。本方案还创建了可在多个平台上运行的代码，并使用 Microsoft Visual Studio、Xcode 或在 Linux 机器上使用 Clang 作为编译器进行编译。

注意：使用 GCC 时，`Socket` 类将无法编译，因为该编译器尚不支持 `stringstream` 类的 `move` 构造函数。如果你使用的是 GCC，可以修改示例代码以避免需要调用 `move` 和 `stringstream`。

第一个要查看的类是在程序为在 Windows 机器上运行而构建时启动和停止 Winsock。在 macOS 或 Linux 计算机上构建和运行时，此类不应产生任何影响。清单 12-4 展示了如何实现这一点。

```cpp
#include 
using namespace std;
#ifdef _MSC_VER
#pragma comment(lib, "Ws2_32.lib")
#include 
#include 
#define UsingWinsock 1
using ssize_t = SSIZE_T;
#else
#define UsingWinsock 0
#endif
class WinsockWrapper
{
public:
WinsockWrapper()
{
#if UsingWinsock
WSADATA wsaData;
if (WSAStartup(MAKEWORD(2, 2), &wsaData) != 0)
{
exit(1);
}
#ifndef NDEBUG
cout << "Winsock started!" << endl;
#endif
#endif
}
~WinsockWrapper()
{
#if UsingWinsock
WSACleanup();
#ifndef NDEBUG
cout << "Winsock shut down!" << endl;
#endif
#endif
}
};
int main()
{
WinsockWrapper myWinsockWrapper;
return 0;
}
```

清单 12-4 封装 Winsock。

清单 12-4 中的代码使用预处理器检测 Microsoft Visual Studio 的存在。Visual Studio 在构建时会定义符号 `_MSC_VER`。你可以像这里所做的那样，在使用 Visual Studio 构建 Windows 程序时利用这一点来包含特定于 Windows 的文件。仅当使用 Visual Studio 构建时，才会在此程序中使用 `pragma` 包含 Winsock 2 库；同时也会包含必要的 Winsock 头文件。设置了一个专门用于此程序的 `define`。当代码在 Visual Studio 中构建时，`UsingWinsock` 宏被定义为 1；当代码不是使用 Visual Studio 构建时，它被设置为 0。Windows 构建还需要你创建一个类型别名，将 `SSIZE_T` 映射到 `ssize_t`，因为在非 Windows 计算机上构建时，此类型使用小写拼写。

`WinsockWrapper` 类在其构造函数和析构函数中检测 `UsingWinsock` 的值。如果此值为 1，则编译启动和停止 Winsock API 的函数。当不使用 Visual Studio 构建时，此代码不会被编译；因此，以这种方式包含是安全的。

`main` 函数在其第一行创建了一个 `WinsockWrapper` 对象。这会导致调用构造函数，并在 Windows 机器上初始化 Winsock；它对非 Windows 构建没有影响。当此对象超出作用域时，Winsock API 也会被关闭，因为析构函数被调用了。现在，你拥有了一种便捷的方法，可以以跨多个平台可移植的方式启动和停止 Winsock。成功运行将显示“Winsock started! Winsock shut down!”作为输出。

`Socket` 类是实现程序间通信的核心。它负责为基于 C 的 Berkeley Sockets API 提供一个面向对象的封装。`socket` 本身由一个本质上为 `int` 的描述符表示。一个方法创建了一个类，该类将创建 Berkeley Sockets 所需的数据与处理套接字所需的代码关联起来。`Socket` 类的完整源代码如清单 12-5 所示。请注意，这是一个完整程序的一部分，不能独立运行。清单 12-6 将类和驱动程序作为一个完整的应用程序展示。

```cpp
class Socket
{
private:
#if !UsingWinsock
using SOCKET = int;
#endif
addrinfo* m_ServerInfo{ nullptr };
SOCKET m_Socket{ static_cast(0xFFFFFFFF) };
sockaddr_storage m_AcceptedSocketStorage{};
socklen_t m_AcceptedSocketSize{ sizeof(m_AcceptedSocketStorage) };
void CreateSocket(string& webAddress, string& port, addrinfo& hints)
{
getaddrinfo(webAddress.c_str(), port.c_str(), &hints, &m_ServerInfo);
m_Socket = socket(
m_ServerInfo->ai_family,
m_ServerInfo->ai_socktype,
m_ServerInfo->ai_protocol);
}
Socket(int newSocket, sockaddr_storage&& socketStorage)
: m_Socket{ newSocket }
, m_AcceptedSocketStorage(move(socketStorage))
{
}
public:
Socket(string& port)
{
#ifndef NDEBUG
stringstream portStream{ port };
int portValue{};
portStream >> portValue;
assert(portValue > 1024); // 低于 1024 的端口为某些应用程序和协议保留！
#endif
addrinfo hints{};
hints.ai_family = AF_UNSPEC;
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE;
string address{ "" };
CreateSocket(address, port, hints);
}
Socket(string& webAddress, string& port)
{
addrinfo hints{};
hints.ai_family = AF_UNSPEC;
hints.ai_socktype = SOCK_STREAM;
CreateSocket(webAddress, port, hints);
}
Socket(string& webAddress, string& port, addrinfo& hints)
{
CreateSocket(webAddress, port, hints);
}
~Socket()
{
Close();
}
bool IsValid()
{
return m_Socket != -1;
}
int Connect()
{
int connectionResult{
connect(m_Socket, m_ServerInfo->ai_addr, m_ServerInfo->ai_addrlen)
};
#ifndef NDEBUG
if (connectionResult == -1)
{
cout << "Connect Failed" << endl;
}
else
{
cout << "Connect Succeeded" << endl;
}
#endif
return connectionResult;
}
int Bind()
{
int bindResult{
bind(
m_Socket,
m_ServerInfo->ai_addr, m_ServerInfo->ai_addrlen) };
#ifndef NDEBUG
if (bindResult == -1)
{
cout << "Bind Failed" << endl;
}
else
{
cout << "Bind successful" << endl;
}
#endif
return bindResult;
}
int Listen(int queueSize)
{
int listenResult{ listen(m_Socket, queueSize) };
#ifndef NDEBUG
if (listenResult == -1)
{
cout << "Listen Failed" << endl;
}
else
{
cout << "Listen succeeded" << endl;
}
#endif
return listenResult;
}
Socket Accept()
{
int newSocket{
accept(
m_Socket,
reinterpret_cast<sockaddr*>(&m_AcceptedSocketStorage),
&m_AcceptedSocketSize)
};
#ifndef NDEBUG
if (newSocket == -1)
{
cout << "Accept Failed" << endl;
}
else
{
cout << "Accept Succeeded" << endl;
}
#endif
m_AcceptedSocketSize = sizeof(m_AcceptedSocketStorage);
return Socket(newSocket, move(m_AcceptedSocketStorage));
}
void Close()
{
#ifdef _MSC_VER
closesocket(m_Socket);
#else
close(m_Socket);
#endif
m_Socket = -1;
freeaddrinfo(m_ServerInfo);
}
ssize_t Send(stringstream data)
{
string packetData{ data.str() };
ssize_t sendResult{ send(m_Socket, packetData.c_str(), packetData.length(), 0) };
#ifndef NDEBUG
if (sendResult == -1)
{
cout << "Send Failed" << endl;
}
else
{
cout << "Send Succeeded" << endl;
}
#endif
return sendResult;
}
stringstream Receive()
{
const int size{ 1024 };
char dataReceived[size];
ssize_t receiveResult{ recv(m_Socket, dataReceived, size, 0) };
#ifndef NDEBUG
if (receiveResult == -1)
{
cout << "Receive Failed" << endl;
}
else if (receiveResult == 0)
{
cout << "Receive Detected Closed Connection!" << endl;
Close();
}
else
{
dataReceived[receiveResult] = '\0';
cout << "Receive Succeeded" << endl;
}
#endif
stringstream data{ dataReceived };
return move(data);
}
};
```

清单 12-5 创建一个面向对象的 `Socket` 类。

`Socket` 类带有三个不同的构造函数，允许你为不同目的创建套接字。第一个公有构造函数仅将 `port` 作为参数。这种构造方法适用于用于监听传入连接的 `Socket` 对象。构造函数中的 `hints addrinfo struct` 将 `ai_flags` 参数设置为 `AI_PASSIVE` 值，并为 `address` 传递一个空 `string`。这告诉 `getaddrinfo` 函数将本地计算机的 IP 地址填充为套接字要使用的地址。以这种方式使用本地地址，你可以打开套接字以在计算机上进行监听——当你想在程序中从外部源接收数据时，这是一项基本任务。

第二个公有构造函数接受一个地址和一个端口。这允许你创建一个 `Socket`，它会自动使用 IPv6 或 IPv4 以及 TCP/IP 来创建一个可用于发送数据的套接字。第一个和第二个构造函数都是为了方便——两者都可以被删除，转而使用第三个公有构造函数，该构造函数接受一个地址、一个端口和一个 `addrinfo struct`，并允许用户按需配置 `Socket`。

最后一个构造函数是私有构造函数。当外部程序连接到正在监听连接的套接字时，会使用这种类型的构造函数。你可以在 `Accept` 方法中看到它的用法。

`IsValid` 方法确定 `Socket` 是否已使用正确的描述符初始化。`CreateSocket` 中的 `socket` 函数在失败时返回 -1；`m_Socket` 的默认值也是 -1。

当你希望与远程计算机建立连接，并且不关心接收来自其他程序的连接时，使用 `Connect` 方法。它主要用于客户端-服务器关系中的客户端；但是，你编写使用不同套接字来监听和连接其他对等点的对等程序也并非不可想象。`Connect` 调用 Berkeley 的 `connect` 函数，但能够使用对象中的 `m_Socket` 和 `m_ServerInfo` 对象，而不必从外部位置手动传递它们。

当你希望接收传入连接时，使用 `bind` 方法。Berkeley 的 `bind` 函数负责与操作系统协商访问你想要使用的端口。操作系统负责发送和接收网络流量，而端口用于让计算机知道哪个程序正在哪个端口上等待数据。当存在 `using namespace std;` 语句时，此代码中的 `bind` 函数上的 `scope` 运算符是必需的。这告诉编译器使用全局命名空间中的 `bind` 方法，而不是 `std` 命名空间中的。`std` 命名空间中的 `bind` 方法用于创建函数对象，与套接字无关。

`Listen` 方法在调用 `Bind` 之后使用，它告诉套接字开始对来自远程机器的连接进行排队。`queueSize` 参数指定队列的大小；一旦队列满了，操作系统将丢弃连接。你的操作系统可以支持的连接数会有所不同。桌面操作系统通常支持的排队连接数远少于服务器专用操作系统。对于大多数用途，像 5 这样的数字就足够了。

`Accept` 方法从调用 `Listen` 时创建的队列中取出连接。`Accept` 调用 Berkeley 的 `accept` 函数，该函数将 `m_Socket` 变量作为其第一个参数。第二个和第三个参数是 `m_AcceptedSocketStorage` 和 `m_AcceptedSocketSize` 变量。`m_AcceptedSocketStorage` 成员变量的类型是 `sockaddr_storage`，而不是 `accept` 方法期望的 `sockaddr` 类型。`sockaddr_storage` 类型足够大，可以处理 IPv4 和 IPv6 地址，但 `accept` 方法仍然期望一个指向 `sockaddr` 类型的指针。这并不理想；但是，可以使用 `reinterpret_cast` 来解决，因为 accept 也会考虑所传递对象的大小。如果返回的对象小于传入的大小，则大小会被改变；因此，在函数返回之前会重置大小。`m_AcceptedSocketStorage` 对象被移动（move）到从函数返回的新 `Socket` 对象中，以确保初始 `Socket` 中的副本失效。

`Close` 方法负责在不再需要时关闭 `Socket`。在 Windows 上调用 `closesocket` 函数，在非 Windows 平台上使用 `close` 函数。`freeaddrinfo` 对象也会在类的析构函数中被释放。

下一个方法是 `Send`。毫不奇怪，此方法将数据发送到连接另一端的机器。`Send` 目前设置为发送一个 `stringstream` 对象，因为正确序列化二进制数据稍微超出了本书的范围。你可以看到，调用了 Berkeley 的 `send` 函数，传入了 `m_Socket` 描述符以及从传入的 `stringstream` 对象中提取的字符串数据和大小。

`Receive` 方法负责从远程连接接收数据。此调用会阻塞，直到有数据可以从套接字连接读取。`Receive` 函数可以返回三种类型的值：-1 表示遇到错误，0 表示连接已被远程计算机关闭，或者一个正值表示接收到的字节数。接收到的数据被读入一个 `char` 数组，然后该数组被传递到一个 `stringstream` 对象中，以便使用 `move` 构造函数从函数返回。

现在你已经有了一个功能齐全的 `Socket` 类，你可以创建程序来发送和接收数据。清单 12-6 中的代码可用于创建一个等待远程连接和单条接收消息的程序。使用 Visual Studio 2019 创建此项目，并将项目、属性、配置属性、常规和 C++ 语言标准设置为默认。

```cpp
#include 
#include 
#include 
#include 
#ifndef NDEBUG
#include 
#endif
using namespace std;
#ifdef _MSC_VER
#pragma comment(lib, "Ws2_32.lib")
#include 
#include 
#define UsingWinsock 1
using ssize_t = SSIZE_T;
#else
#include 
#include 
#include 
#include 
#define UsingWinsock 0
#endif
class WinsockWrapper
{
public:
WinsockWrapper()
{
#if UsingWinsock
WSADATA wsaData;
if (WSAStartup(MAKEWORD(2, 2), &wsaData) != 0)
{
exit(1);
}
cout << "Winsock started!" << endl;
#endif
}
~WinsockWrapper()
{
#if UsingWinsock
WSACleanup();
cout << "Winsock shut down!" << endl;
#endif
}
};
class Socket
{
private:
#if !UsingWinsock
using SOCKET = int;
#endif
addrinfo* m_ServerInfo{ nullptr };
SOCKET m_Socket{ static_cast<SOCKET>(0xFFFFFFFF) };
sockaddr_storage m_AcceptedSocketStorage{};
socklen_t m_AcceptedSocketSize{ sizeof(m_AcceptedSocketStorage) };
void CreateSocket(string& webAddress, string& port, addrinfo& hints)
{
getaddrinfo(webAddress.c_str(), port.c_str(), &hints, &m_ServerInfo);
m_Socket = socket(
m_ServerInfo->ai_family,
m_ServerInfo->ai_socktype,
m_ServerInfo->ai_protocol);
}
Socket(unsigned int newSocket, sockaddr_storage&& socketStorage)
: m_Socket{ newSocket }
, m_AcceptedSocketStorage(move(socketStorage))
{
}
public:
Socket(string& port)
{
#ifndef NDEBUG
stringstream portStream{ port };
int portValue{};
portStream >> portValue;
assert(portValue > 1024);
// 低于 1024 的端口为某些应用程序和协议保留！
#endif
addrinfo hints{};
hints.ai_family = AF_UNSPEC;
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE;
string address{ "" };
CreateSocket(address, port, hints);
}
Socket(string& webAddress, string& port)
{
addrinfo hints{};
hints.ai_family = AF_UNSPEC;
hints.ai_socktype = SOCK_STREAM;
CreateSocket(webAddress, port, hints);
}
Socket(string& webAddress, string& port, addrinfo& hints)
{
CreateSocket(webAddress, port, hints);
}
~Socket()
{
Close();
}
bool IsValid()
{
return m_Socket != -1;
}
int Connect()
{
int connectionResult{
connect(m_Socket, m_ServerInfo->ai_addr, m_ServerInfo->ai_addrlen)
};
#ifndef NDEBUG
if (connectionResult == -1)
{
cout << "Connect Failed" << endl;
}
else
{
cout << "Connect Succeeded" << endl;
}
#endif
return connectionResult;
}
int Bind()
{
int bindResult{
bind(
m_Socket,
m_ServerInfo->ai_addr, m_ServerInfo->ai_addrlen) };
#ifndef NDEBUG
if (bindResult == -1)
{
cout << "Bind Failed" << endl;
}
else
{
cout << "Bind successful" << endl;
}
#endif
return bindResult;
}
int Listen(int queueSize)
{
int listenResult{ listen(m_Socket, queueSize) };
#ifndef NDEBUG
if (listenResult == -1)
{
cout << "Listen Failed" << endl;
}
else
{
cout << "Listen succeeded" << endl;
}
#endif
return listenResult;
}
Socket Accept()
{
int newSocket{
accept(
m_Socket,
reinterpret_cast<sockaddr*>(&m_AcceptedSocketStorage),
&m_AcceptedSocketSize)
};
#ifndef NDEBUG
if (newSocket == -1)
{
cout << "Accept Failed" << endl;
}
else
{
cout << "Accept Succeeded" << endl;
}
#endif
m_AcceptedSocketSize = sizeof(m_AcceptedSocketStorage);
return Socket(newSocket, move(m_AcceptedSocketStorage));
}
void Close()
{
#ifdef _MSC_VER
closesocket(m_Socket);
#else
close(m_Socket);
#endif
m_Socket = -1;
freeaddrinfo(m_ServerInfo);
}
ssize_t Send(stringstream data)
{
string packetData{ data.str() };
ssize_t sendResult{ send(m_Socket, packetData.c_str(), packetData.length(), 0) };
#ifndef NDEBUG
if (sendResult == -1)
{
cout << "Send Failed" << endl;
}
else
{
cout << "Send Succeeded" << endl;
}
#endif
return sendResult;
}
stringstream Receive()
{
const int size{ 1024 };
char dataReceived[size];
ssize_t receiveResult{ recv(m_Socket, dataReceived, size, 0) };
#ifndef NDEBUG
if (receiveResult == -1)
{
cout << "Receive Failed" << endl;
}
else if (receiveResult == 0)
{
cout << "Receive Detected Closed Connection!" << endl;
Close();
}
else
{
dataReceived[receiveResult] = '\0';
cout << "Receive Succeeded" << endl;
}
#endif
stringstream data{ dataReceived };
return move(data);
}
};
int main(int argc, char* argv[])
{
WinsockWrapper myWinsockWrapper;
string port{ "3000" };
Socket myBindingSocket(port);
myBindingSocket.Bind();
int listenResult{ myBindingSocket.Listen(5) };
assert(listenResult != -1);
Socket acceptResult{ myBindingSocket.Accept() };
assert(acceptResult.IsValid());
stringstream data{ acceptResult.Receive() };
string message;
getline(data, message, '\0');
cout << "Received Message: " << message << endl;
return 0;
}
```

清单 12-6 创建一个可以接收数据的程序。

一切编译正确后，你将看到一个命令提示符，显示“Winsock started! Bind successful, Listen succeeded.”请注意，根据你安装的防病毒产品，你可能需要允许防火墙访问。清单 12-6 中的代码创建了一个程序，该程序有一个套接字，等待从远程连接接收单条消息。`main` 函数最终只由几行代码组成，这要归功于封装在 `WinsockWrapper` 和 `Socket` 类中的复杂工作。

`main` 函数首先创建一个 `WinsockWrapper`，以便在运行于由 Visual Studio 为 Windows 计算机构建的服务器上时初始化 Winsock。然后，使用空地址将 `Socket` 初始化为端口 3000。此端口将用于监听本地计算机上的连接。你可以看到情况确实如此，因为 `main` 函数接着调用了 `Bind`，然后以队列大小为 5 调用了 `Listen`，最后调用了 `Accept`。`Accept` 调用会阻塞，直到队列中存在远程连接。`Accept` 返回一个单独的 `Socket` 对象，该对象应用于接收数据。对该 `Socket` 的 `Receive` 调用也是一个阻塞调用，程序在那里等待，直到有数据可用。程序在返回之前打印出接收到的消息。

一旦你构建并运行了上述*服务器程序*，你就需要一个*客户端程序*来连接它并发送消息。如清单 12-7 所示。

```cpp
#include 
#include 
#include 
#ifndef NDEBUG
#include 
#endif
using namespace std;
#ifdef _MSC_VER
#pragma comment(lib, "Ws2_32.lib")
#include 
#include 
#define UsingWinsock 1
using ssize_t = SSIZE_T;
#else
#include 
#include 
#include 
#define UsingWinsock 0
#endif
class WinsockWrapper
{
public:
WinsockWrapper()
{
#if UsingWinsock
WSADATA wsaData;
if (WSAStartup(MAKEWORD(2, 2), &wsaData) != 0)
{
exit(1);
}
#ifndef NDEBUG
cout << "Winsock started!" << endl;
#endif
#endif
}
~WinsockWrapper()
{
#if UsingWinsock
WSACleanup();
#ifndef NDEBUG
cout << "Winsock shut down!" << endl;
#endif
#endif
}
};
class Socket
{
private:
#if !UsingWinsock
using SOCKET = int;
#endif
addrinfo* m_ServerInfo{ nullptr };
SOCKET m_Socket{ static_cast<SOCKET>(0xFFFFFFFF) };
sockaddr_storage m_AcceptedSocketStorage{};
socklen_t m_AcceptedSocketSize{ sizeof(m_AcceptedSocketStorage) };
void CreateSocket(string& webAddress, string& port, addrinfo& hints)
{
getaddrinfo(webAddress.c_str(), port.c_str(), &hints, &m_ServerInfo);
m_Socket = socket(m_ServerInfo->ai_family,
m_ServerInfo->ai_socktype,
m_ServerInfo->ai_protocol);
}
Socket(unsigned int newSocket, sockaddr_storage&& socketStorage)
: m_Socket{ newSocket }
, m_AcceptedSocketStorage(move(socketStorage))
{
}
public:
Socket(string& port)
{
#ifndef NDEBUG
stringstream portStream{ port };
int portValue{};
portStream >> portValue;
assert(portValue > 1024);
// 低于 1024 的端口为某些应用程序和协议保留！
#endif
addrinfo hints{};
hints.ai_family = AF_UNSPEC;
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE;
string address{ "" };
CreateSocket(address, port, hints);
}
Socket(string& webAddress, string& port)
{
addrinfo hints{};
hints.ai_family = AF_UNSPEC;
hints.ai_socktype = SOCK_STREAM;
CreateSocket(webAddress, port, hints);
}
Socket(string& webAddress, string& port, addrinfo& hints)
{
CreateSocket(webAddress, port, hints);
}
~Socket()
{
Close();
}
bool IsValid()
{
return m_Socket != -1;
}
int Connect()
{
int connectionResult{ connect(
m_Socket,
m_ServerInfo->ai_addr,
m_ServerInfo->ai_addrlen)
};
#ifndef NDEBUG
if (connectionResult == -1)
{
cout << "Connect Failed" << endl;
}
else
{
cout << "Connect Succeeded" << endl;
}
#endif
return connectionResult;
}
int Bind()
{
int bindResult{
bind(
m_Socket,
m_ServerInfo->ai_addr, m_ServerInfo->ai_addrlen) };
#ifndef NDEBUG
if (bindResult == -1)
{
cout << "Bind Failed" << endl;
}
else
{
cout << "Bind successful" << endl;
}
#endif
return bindResult;
}
int Listen(int queueSize)
{
int listenResult{ listen(m_Socket, queueSize) };
#ifndef NDEBUG
if (listenResult == -1)
{
cout << "Listen Failed" << endl;
}
else
{
cout << "Listen succeeded" << endl;
}
#endif
return listenResult;
}
Socket Accept()
{
int newSocket{
accept(
m_Socket,
reinterpret_cast<sockaddr*>(&m_AcceptedSocketStorage),
&m_AcceptedSocketSize) };
#ifndef NDEBUG
if (newSocket == -1)
{
cout << "Accept Failed" << endl;
}
else
{
cout << "Accept Succeeded" << endl;
}
#endif
m_AcceptedSocketSize = sizeof(m_AcceptedSocketStorage);
return Socket(newSocket, move(m_AcceptedSocketStorage));
}
void Close()
{
#ifdef _MSC_VER
closesocket(m_Socket);
#else
close(m_Socket);
#endif
m_Socket = -1;
freeaddrinfo(m_ServerInfo);
}
ssize_t Send(stringstream data)
{
string packetData{ data.str() };
ssize_t sendResult{ send(m_Socket, packetData.c_str(), packetData.length(), 0) };
#ifndef NDEBUG
if (sendResult == -1)
{
cout << "Send Failed" << endl;
}
else
{
cout << "Send Succeeded" << endl;
}
#endif
return sendResult;
}
stringstream Receive()
{
const int size{ 1024 };
char dataReceived[size];
ssize_t receiveResult{ recv(m_Socket, dataReceived, size, 0) };
#ifndef NDEBUG
if (receiveResult == -1)
{
cout << "Receive Failed" << endl;
}
else if (receiveResult == 0)
{
cout << "Receive Detected Closed Connection!" << endl;
Close();
}
else
{
dataReceived[receiveResult] = '\0';
cout << "Receive Succeeded" << endl;
}
#endif
stringstream data{ dataReceived };
return move(data);
}
};
int main(int argc, char* argv[])
{
WinsockWrapper myWinsockWrapper;
string address("192.168.178.44");
string port("3000");
Socket myConnectingSocket(address, port);
myConnectingSocket.Connect();
string message("Sending Data Over a Network!");
stringstream data;
data << message;
myConnectingSocket.Send(move(data));
return 0;
}
```

清单 12-7 客户端程序。

清单 12-7 显示，相同的 `Socket` 类可以用于服务器和客户端。客户端的 `main` 函数也使用 `WinsockWrapper` 对象来处理启动和关闭 Winsock 库。然后创建一个 `Socket`，连接到 IP 地址 192.168.178.44。（这是我用来托管服务器程序的计算机的地址。）创建 `Socket` 后调用 `Connect` 方法，以建立运行在不同计算机上的两个程序之间的连接。`Send` 方法是最后一个函数调用，它发送字符串“Sending Data Over a Network!”。图 12-10 显示了在 MacBook Pro 上运行服务器并在 Windows 8.1 台式 PC 上运行客户端所获得的输出。

![图 12-10](../images/326982_2_En_12_Chapter/326982_2_En_12_Fig10_HTML.jpg)

图 12-10 在 macOS 上运行服务器生成的输出。

## 方案 12-5：在两个程序之间创建网络协议

### 问题

您希望创建两个能够按照标准模式相互通信的程序。

### 解决方案

您可以创建一个双方都认可的协议，这样每个程序都知道如何响应给定的请求。

### 工作原理

在两个程序之间建立的套接字连接可用于双向发送数据：从发起连接的程序发送到接收方，也可以从接收方发送回发起方。此功能允许您编写能够响应请求的网络应用程序，甚至可以构建更复杂的协议，这些协议需要在单个应用程序中来回发送多条消息。

当今最常用的协议示例可能是 HTTP。HTTP 是支撑万维网的网络协议。它是一种请求-响应协议，允许客户端程序从服务器请求数据。常见的应用场景是浏览器向服务器请求网页，但移动应用程序使用 HTTP 在其应用和后端服务器之间传输数据的情况也并不少见。其他常见协议包括用于在计算机之间传输文件的 FTP，以及 POP 和 SMTP 电子邮件协议。

本方案展示了一个非常简单的网络协议：向服务器请求一个问题，客户端给出答案，然后服务器告知客户端答案是否正确。与 HTTP 等复杂示例相比，此协议非常简单，但它是绝佳的入门起点。

该协议包含四条消息：`QUESTION`、`ANSWER`、`QUIT` 和 `FINISHED`。当用户需要被提问时，客户端会向服务器发送 `QUESTION` 消息。服务器通过向客户端发送一个问题来响应此消息。客户端通过发送 `ANSWER` 后跟用户的答案来响应问题。客户端也可以随时向服务器发送 `QUIT` 来终止套接字连接。一旦服务器向客户端发送了所有问题，客户端后续的 `QUESTION` 请求将导致服务器向客户端发送 `FINISHED`，然后连接将被终止。

本方案中的服务器程序可以同时处理多个客户端连接。它通过使用 `Socket::Accept` 方法接受单个连接，然后使用 `async` 函数通过 `thread` 将连接到客户端的 `Socket` 传递出去来实现这一点。您可以在清单 12-8 中查看服务器程序的源代码。

```cpp
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#ifndef NDEBUG
#include 
#endif
using namespace std;
#ifdef _MSC_VER
#pragma comment(lib, "Ws2_32.lib")
#include 
#include 
#define UsingWinsock 1
using ssize_t = SSIZE_T;
#else
#include 
#include 
#include 
#include 
#define UsingWinsock 0
#endif
class WinsockWrapper
{
public:
WinsockWrapper()
{
#if UsingWinsock
WSADATA wsaData;
if (WSAStartup(MAKEWORD(2, 2), &wsaData) != 0)
{
exit(1);
}
cout (0xFFFFFFFF) };
sockaddr_storage m_AcceptedSocketStorage{};
socklen_t m_AcceptedSocketSize{ sizeof(m_AcceptedSocketStorage) };
void CreateSocket(string& webAddress, string& port, addrinfo& hints)
{
getaddrinfo(webAddress.c_str(), port.c_str(), &hints, &m_ServerInfo);
m_Socket = socket(m_ServerInfo->ai_family,
m_ServerInfo->ai_socktype,
m_ServerInfo->ai_protocol);
}
Socket(unsigned int newSocket, sockaddr_storage&& socketStorage)
: m_Socket{ newSocket }
, m_AcceptedSocketStorage(move(socketStorage))
{
}
public:
Socket(string& port)
{
#ifndef NDEBUG
stringstream portStream{ port };
int portValue{};
portStream >> portValue;
assert(portValue > 1024);
// Ports under 1024 are reserved for certain applications and protocols!
#endif
addrinfo hints{};
hints.ai_family = AF_UNSPEC;
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE;
string address{ "" };
CreateSocket(address, port, hints);
}
Socket(string& webAddress, string& port)
{
addrinfo hints{};
hints.ai_family = AF_UNSPEC;
hints.ai_socktype = SOCK_STREAM;
CreateSocket(webAddress, port, hints);
}
Socket(string& webAddress, string& port, addrinfo& hints)
{
CreateSocket(webAddress, port, hints);
}
~Socket()
{
Close();
}
Socket(const Socket& other) = delete;
Socket(Socket&& other)
: m_ServerInfo( other.m_ServerInfo )
, m_Socket( other.m_Socket )
, m_AcceptedSocketStorage( other.m_AcceptedSocketStorage )
, m_AcceptedSocketSize( other.m_AcceptedSocketSize )
{
if (this != &other)
{
other.m_ServerInfo = nullptr;
other.m_Socket = -1;
other.m_AcceptedSocketStorage = sockaddr_storage{};
other.m_AcceptedSocketSize = sizeof(other.m_AcceptedSocketStorage);
}
}
bool IsValid()
{
return m_Socket != -1;
}
int Connect()
{
int connectionResult{
connect(m_Socket,
m_ServerInfo->ai_addr,
m_ServerInfo->ai_addrlen)
};
#ifndef NDEBUG
if (connectionResult == -1)
{
cout ai_addr, m_ServerInfo->ai_addrlen) };
#ifndef NDEBUG
if (bindResult == -1)
{
cout (&m_AcceptedSocketStorage),
&m_AcceptedSocketSize)
};
#ifndef NDEBUG
if (newSocket == -1)
{
cout  QUESTIONS
{
"What is the capital of Australia?",
"What is the capital of the USA?"
};
const array ANSWERS{ "Canberra", "Washington DC" };
}
bool ProtocolThread(reference_wrapper connectionSocketRef)
{
Socket socket{ move(connectionSocketRef.get()) };
int currentQuestion{ 0 };
string message;
while (message != "QUIT")
{
stringstream sstream{ socket.Receive() };
if (sstream.rdbuf()->in_avail() == 0)
{
break;
}
sstream >> message;
stringstream output;
if (message == "QUESTION")
{
if (currentQuestion >= NUM_QUESTIONS)
{
output > answer;
if (answer == ANSWERS[currentQuestion])
{
output << "You are correct!";
}
else
{
output << "Sorry the correct answer is " << ANSWERS[currentQuestion];
}
++currentQuestion;
}
socket.Send(move(output));
}
return true;
}
int main(int argc, char* argv[])
{
WinsockWrapper myWinsockWrapper;
string port("3000");
Socket myListeningSocket(port);
int bindResult{ myListeningSocket.Bind() };
assert(bindResult != -1);
if (bindResult != -1)
{
int listenResult{ myListeningSocket.Listen(5) };
assert(listenResult != -1);
if (listenResult != -1)
{
while (true)
{
Socket acceptedSocket{ myListeningSocket.Accept() };
async(launch::async, ProtocolThread, ref(acceptedSocket));
}
}
}
return 0;
}
清单 12-8
协议服务器程序
```

构建成功后，您应该会看到“Winsock started! Bind successful, Listen succeeded.”。清单 12-8 中的服务器程序使用了与配方 12-4 中详细描述的相同的 `Socket` 类。`main` 函数负责同时处理多个客户端。它通过创建一个 `Socket` 并将其绑定到端口 3000 来实现这一点。然后，绑定的 `Socket` 被要求监听传入的连接；它使用长度为 5 的队列来执行此操作。`main` 的最后部分使用一个 `while` 循环来接受任何传入的连接，并将它们交给 `async` 函数。`async` 函数创建一个 `thread` 来处理从 `Socket::Accept` 获取的每个 `Socket`；第一个参数是 `launch::async`。

`ProtocolThread` 函数响应已连接客户端的请求，并维护简单问答网络协议的服务器端。客户端和服务器之间通过将字符串打包到每个数据包中来传输数据。`message` 变量保存来自 `stringstream` 的单个消息。

该协议可以使用基本的 `if...else if` 块来处理。当收到 `QUESTION` 消息时，服务器将当前问题打包到输出 `stringstream` 中。如果消息是 `ANSWER`，则服务器检查用户是否正确，并将相应的响应打包到输出中。输出 `stringstream` 使用最初接收数据的同一个 `Socket` 发送给客户端，这表明 `Socket` 连接不一定是单向通信通道。如果收到 `QUESTION` 消息并且服务器所有可用的问题都已发送完毕，则服务器向客户端发送 `FINISHED` 消息并跳出循环；这会导致 `Socket` 超出作用域，进而关闭连接。

所有这些活动都需要连接一个客户端来与服务器程序通信。您可以在清单 12-9 中看到一个基本的客户端实现。

```
#include 
#include 
#include 
#ifndef NDEBUG
#include 
#endif
using namespace std;
#ifdef _MSC_VER
#pragma comment(lib, "Ws2_32.lib")
#include 
#include 
#define UsingWinsock 1
using ssize_t = SSIZE_T;
#else
#include 
#include 
#include 
#include 
#define UsingWinsock 0
#endif
class WinsockWrapper
{
public:
WinsockWrapper()
{
#if UsingWinsock
WSADATA wsaData;
if (WSAStartup(MAKEWORD(2, 2), &wsaData) != 0)
{
exit(1);
}
cout (0xFFFFFFFF) };
sockaddr_storage m_AcceptedSocketStorage{};
socklen_t m_AcceptedSocketSize{ sizeof(m_AcceptedSocketStorage) };
void CreateSocket(string& webAddress, string& port, addrinfo& hints)
{
getaddrinfo(webAddress.c_str(), port.c_str(), &hints, &m_ServerInfo);
m_Socket = socket(
m_ServerInfo->ai_family,
m_ServerInfo->ai_socktype,
m_ServerInfo->ai_protocol);
}
Socket(unsigned int newSocket, sockaddr_storage&& socketStorage)code change
: m_Socket{ newSocket }
, m_AcceptedSocketStorage(move(socketStorage))
{
}
public:
Socket(string& port)
{
#ifndef NDEBUG
stringstream portStream{ port };
int portValue{};
portStream >> portValue;
assert(portValue > 1024);
// Ports under 1024 are reserved for certain applications and
//protocols!
//http://www.networksorcery.com/enp/protocol/ip/ports00000.htm
// for more port details
#endif
addrinfo hints{};
hints.ai_family = AF_UNSPEC;
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE;
string address{ "" };
CreateSocket(address, port, hints);
}
Socket(string& webAddress, string& port)
{
addrinfo hints{};
hints.ai_family = AF_UNSPEC;
hints.ai_socktype = SOCK_STREAM;
CreateSocket(webAddress, port, hints);
}
Socket(string& webAddress, string& port, addrinfo& hints)
{
CreateSocket(webAddress, port, hints);
}
~Socket()
{
Close();
}
Socket(const Socket& other) = delete;
Socket(Socket&& other)
: m_ServerInfo(other.m_ServerInfo)
, m_Socket(other.m_Socket)
, m_AcceptedSocketStorage(other.m_AcceptedSocketStorage)
, m_AcceptedSocketSize(other.m_AcceptedSocketSize)
{
if (this != &other)
{
other.m_ServerInfo = nullptr;
other.m_Socket = -1;
other.m_AcceptedSocketStorage = sockaddr_storage{};
other.m_AcceptedSocketSize = sizeof(other.m_AcceptedSocketStorage);
}
}
bool IsValid()
{
return m_Socket != -1;
}
int Connect()
{
int connectionResult{ connect(
m_Socket,
m_ServerInfo->ai_addr,
m_ServerInfo->ai_addrlen)
};
#ifndef NDEBUG
if (connectionResult == -1)
{
cout ai_addr, m_ServerInfo->ai_addrlen) };
#ifndef NDEBUG
if (bindResult == -1)
{
cout (&m_AcceptedSocketStorage),
&m_AcceptedSocketSize)
};
#ifndef NDEBUG
if (newSocket == -1)
{
cout in_avail() > 0)
{
string question;
getline(input, question, '\0');
input.clear();
while (question != "FINISHED")
{
cout > answer;
output in_avail() == 0)
{
break;
}
string result;
getline(input, result, '\0');
cout << result << endl;
output << "QUESTION";
mySocket.Send(move(output));
input = mySocket.Receive();
getline(input, question, '\0');
input.clear();
}
}
}
return 0;
}
```

清单 12-9 中的客户端程序可以连接到清单 12-8 中正在运行的服务器，并向玩家展示服务器问答。客户端代码比服务器简单，因为它只需要考虑单个连接，因此不需要线程或处理多个套接字。客户端需要知道要连接的服务器的地址；IP 地址是您要连接的计算机的 IP。客户端向服务器发送 `QUESTION`，然后在 `Receive` 调用中等待响应。`Receive` 是一个阻塞调用；因此，客户端会一直等待直到数据可用。然后它从玩家那里获取输入以发送回服务器，并等待关于用户是否正确的响应。此过程在循环中重复，直到服务器通知客户端问答已结束。

以这种方式实现的网络协议的妙处在于它们可以在不同的程序中重用。如果您想扩展此示例，您可以轻松地使用 Qt 等框架创建 GUI 版本，让所有对 `Receive` 的调用发生在一个线程中，并让 UI 显示旋转徽标动画，以向用户指示程序正在等待数据通过远程连接传输。您还可以扩展服务器应用程序以存储结果，并添加到协议中，让用户可以重新启动进行中的问答。最终，协议只是指定了两个程序应如何相互通信，以促进从一台计算机向另一台计算机提供服务。