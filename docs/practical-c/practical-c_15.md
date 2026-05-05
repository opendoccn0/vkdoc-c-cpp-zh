# 13. 使用 Mongoose 的 Web 服务器

在本章中，你将学习如何在 C 程序中嵌入 Web 服务器。也就是说，你编写的任何 C 应用程序都将能够提供网页服务。接下来的两节将解释一些关于 Web 的概念和事实，你需要完全理解这些内容，才能毫无问题地理解本章的其余部分。如果你熟悉 Web 的工作原理，可以跳过它们。



## 网页与协议

许多人将 Web 和 Internet 这两个术语混用，仿佛它们是同义词。但事实并非如此。Internet 是一个覆盖全球的计算机网络，而万维网（World Wide Web）是依赖 Internet 交换数据的多个应用网络之一，如图 13-1 所示。

![A372471_1_En_13_Fig1_HTML.jpg](img/A372471_1_En_13_Fig1_HTML.jpg)

图 13-1.

万维网与 HTTP

当你在浏览器中输入网址（即统一资源定位符 URI 的非正式称呼）或点击链接时，浏览器会向全球域名系统（DNS，图 13-1 中未显示）中的某台服务器查询，以确定所请求页面的位置。为此，浏览器向 DNS 发送 URI（例如 [`apress.com`](http://apress.com) ），并收到资源所在计算机的 IP 地址作为回应。如果 DNS 无法识别所请求的 URI（例如，你想查看页面 [`http://www.noserveratall.com`](http://www.noserveratall.com) ），浏览器会显示类似图 13-2 所示的消息。

![A372471_1_En_13_Fig2_HTML.jpg](img/A372471_1_En_13_Fig2_HTML.jpg)

图 13-2.

未找到服务器

顺便一提，无论你使用的是 GNU/Linux、Mac X 还是 Windows，命令 `nslookup` 后跟域名，其作用等同于浏览器向 DNS 发出的请求。例如，`nslookup apress.com` 会显示 IP 地址 `207.97.243.208`。

从 DNS 获取到存储页面的计算机 IP 地址后，浏览器会向该计算机上运行的 Web 服务器（实际上，应该说“向相应的 Web 服务器”，因为一台计算机上可能运行多个 Web 服务器）发送页面请求，然后将页面显示给你。

请注意我在写“该计算机上运行的 Web 服务器”时，对应用和计算机所做的区分。正如我在第一段所说，万维网是一个连接应用（而非计算机）的网络（顺便提一下，DNS 是另一个应用网络的例子）。

为使此机制正常工作，Web 浏览器和 Web 服务器之间交换的消息必须遵循标准协议 HTTP。

HTTP 的请求和响应消息都由一个头部（header）和可能跟随的消息体（body）组成。清单 13-1 展示了两个请求消息的示例。高亮显示的行是两个请求之间的不同之处。

```
A1\. GET / HTTP/1.1
A2\. Host: localhost:8080
A3\. User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:42.0) Gecko/20100101 Firefox/42.0
A4\. Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
A5\. Accept-Language: en-US,en;q=0.5
A6\. Accept-Encoding: gzip, deflate
A7\. Connection: keep-alive
B1\. GET /img/giulio.jpg HTTP/1.1
B2\. Host: localhost:8080
B3\. User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:42.0) Gecko/20100101 Firefox/42.0
B4\. Accept: image/png,image/*;q=0.8,*/*;q=0.5
B5\. Accept-Language: en-US,en;q=0.5
B6\. Accept-Encoding: gzip, deflate
B7\. Referer: http://localhost:8080/
B8\. Connection: keep-alive
清单 13-1.
HTTP 请求头部（Firefox）
```

这两个消息展示了我使用 Firefox 浏览器查看图 13-3 中所示页面 `localhost:8080` 时发送的最初几个请求。在不同的系统上，你会看到不同的消息。例如，如果你使用的是 Macintosh，`User-Agent` 行会包含类似 `Macintosh; Intel Mac OS X 10.6` 的内容，而不是 `X11; Ubuntu; Linux x86_64`。

![A372471_1_En_13_Fig3_HTML.jpg](img/A372471_1_En_13_Fig3_HTML.jpg)

图 13-3.

localhost:8080

你将在本章后面了解更多关于此页面的信息。现在，请注意这两个请求分别指向页面本身（由 A1 行中的 `/` 标识）和一张图片（由 B1 行中的 `/img/giulio.jpg` 标识）。在从服务器接收到页面 `/index.html`（当 URI 中没有路径时的默认页面）后，浏览器发现该页面包含一张名为 `giulio.jpg`、路径为 `/img/` 的图片，并向 Web 服务器请求了该图片。

在此示例中，Web 服务器位于与浏览器相同的计算机上（`localhost`，地址为 `127.0.0.1`），而不是需要通过 Internet 访问的远程计算机。

数字 `8080` 是我分配给 Web 服务器应用的端口号。当我启动它时，它打开了一个到该端口的连接，并等待传入请求。接收 HTTP 消息的默认端口是 `80`，当 Web 服务器使用该默认端口时，你无需输入任何端口号（尽管没人阻止你输入，例如 `wikipedia.org:80`）。但出于测试目的，建议使用替代端口 `8080`。互联网号码分配机构（IANA）在 [`www.iana.org/assignments/service-names-port-numbers`](http://www.iana.org/assignments/service-names-port-numbers) 提供了已分配端口号的官方列表。在第 107 页（这让你了解有多少协议已分配了端口），该列表将 `8080` 描述为：

```
http-alt     8080     tcp     HTTP 替代端口（参见端口 80）
```

A4 和 B4 行告诉 Web 服务器浏览器期望的内容类型。类型之间用逗号分隔，`q` 参数表示偏好顺序，其中 `q=1` 为最高优先级且可以省略。毫不奇怪，A4 行将首选响应标识为 HTML 或 XHTML 格式的网页，其次是 XML 文档，最后是其他任何格式（例如 `text/plain`）。B4 行告诉服务器首选格式是 PNG 图像，但其他任何图像格式也可以，实际上任何格式都可以。

第二个请求的头部包含字段 `referer`，该字段未出现在第一个请求中（本应为 referrer，双 r，但标准中拼写错误，现在所有 HTTP 请求头部都不得不包含这个拼写错误！）。此字段告诉 Web 服务器，`/img/giulio.jpg` 被 URI `http://localhost:8080` 引用。

页面 [`www.w3.org/Protocols/rfc2616/rfc2616-sec14.html`](http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html) 是了解 HTTP 头部的官方来源。

如果你使用的不是 Firefox 浏览器，头部信息会与清单 13-1 中显示的略有不同，但差异不大。例如，Google Chrome 生成的头部信息如清单 13-2 所示。

```
GET / HTTP/1.1
Host: localhost:8080
Connection: keep-alive
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko)
Chrome/46.0.2490.86 Safari/537.36
Accept-Encoding: gzip, deflate, sdch
Accept-Language: en-GB,en-US;q=0.8,en;q=0.6
GET /img/giulio.jpg HTTP/1.1
Host: localhost:8080
Connection: keep-alive
Accept: image/webp,image/*,*/*;q=0.8
User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko)
Chrome/46.0.2490.86 Safari/537.36
Referer: http://localhost:8080/
Accept-Encoding: gzip, deflate, sdch
Accept-Language: en-GB,en-US;q=0.8,en;q=0.6
清单 13-2.
HTTP 请求头部（Google Chrome）
```



## 动态网页

我们早已习惯了交互式网页。也就是说，页面会根据你点击的按钮或在输入框中输入的值而表现出不同的行为。

但并非所有交互都同等重要。你需要区分浏览器可以自行处理的操作，以及那些需要从远程网络服务器获取信息的操作。

例如，如果你正在编写一个要求用户输入日期的页面，那么在其中包含一个脚本（即 JavaScript）来告诉浏览器检查日期的有效性是合理的。顺便提一下，恶意用户仍然可以绕过脚本，向你的网络服务器发送一个无效日期。因此，你始终需要在服务器端重复你在客户端浏览器中执行的所有检查。但让浏览器尽可能多地进行检查仍然是有意义的。首先，因为当输入出现错误时，这能最大限度地缩短对用户的响应时间；其次，因为这可以避免在错误上浪费服务器时间。

话虽如此，如果页面的目的是提供对服务器上信息的访问，那么服务器就必须参与其中。传统上，网络服务器通过以下两种方式之一访问本地数据（即存储在服务器本地文件中的信息，包括数据库）：要么通过外部应用程序（例如，通过通用网关接口调用的 Perl 脚本），要么通过使用网络服务器自身能够解释的语言编写的脚本（通常是 PHP，在 Java 服务器中也可以是 JSP）。换句话说，网络应用程序的开发人员编写由网络服务器执行的代码。

但还有一种替代策略：不是将应用程序绑定到网络服务器（例如，绑定到 Apache HTTP Server 或 Apache Tomcat Java Server），而是将网络服务器的功能嵌入到应用程序中。也就是说，不是安装一个网络服务器然后用 PHP 或 JSP 编写应用程序，而是用 C 语言编写应用程序，并让它直接与浏览器通信。

## 最简单的带网络服务器的应用程序

微处理器的价格、尺寸和功耗越来越低，而它们的处理能力却在不断提升。这必然意味着我们日常生活中越来越多的物品将获得“智能”并连接到互联网。与这些物联网（IoT），或者更准确地说，互联网上的物品进行交互，还有什么比通过智能手机使用网页界面更好的方式呢？

一个内存需求较小的嵌入式网络服务器非常适合为嵌入在微波炉和咖啡机中的小型控制器添加网络连接功能。在不久的将来，你可能会发现需要控制嵌入在沙发、鞋子、衣物甚至其他各种物品中的电子电路。

在考察了当前可用的方案后，我选择采用由 Cesanta 公司发布的 Mongoose（[`cesanta.com/products`](http://cesanta.com/products)）作为嵌入式网络服务器。你可以下载其源代码，并根据 GNU 通用公共许可证（[`gnu.org/licenses/gpl-2.0.html`](http://gnu.org/licenses/gpl-2.0.html)）自由使用。正如 Cesanta 在其网站（[`cesanta.com/open-source-philosophy`](http://cesanta.com/open-source-philosophy)）上所解释的：

> 如果你正在开发非商业产品，或者正在开发原型，你可以继续在 GPLv2 许可下免费使用 Cesanta 的软件。一旦你的项目面向最终用户和/或商业化，你必须在以下两个选项中选择一个：
> 
> 1.  购买商业许可证  
> 2.  完全开源你的最终源代码，并继续在 GPLv2 许可下使用它

当你从 Cesanta 网站下载 Mongoose 的源代码时，你会在包中找到实现 Mongoose 的 C 文件（`mongoose.c`）、它的头文件（`mongoose.h`）以及几个示例。

你可以用 Mongoose 构建的最简单的应用程序，或许是一个将接收到的每个请求都原样回显给浏览器的程序。你可以在 [`cesanta.com/developer/mongoose`](http://cesanta.com/developer/mongoose) 找到这样一个应用程序的示例，但它无法工作。除了将 `iobuf` 误写为 `mbuf` 以及使用四个参数而不是三个参数调用 `mg_bind` 之外，它还有一个相当概念性的问题：它将其接收到的内容原封不动地发送回浏览器，而没有将其包装成 HTTP 响应消息。结果，浏览器从未收到正确的响应，并且在终止该应用程序之前不会显示任何内容。至少，在撰写本文时情况如此。但清单 13-3 中显示的修改版本可以工作。

```
1\. /* my_app.c
2\.  *
3\.  */
4\. #include "mongoose.h"
5.
6\. /******************************************************************* ev_handler
7\. */
8\. static void ev_handler(struct mg_connection *nc, int ev, void *ev_data) {
9\.   struct mbuf *io = &nc->recv_mbuf;
10.
11\.   switch (ev) {
12\.     case MG_EV_RECV: // 此事件处理程序实现简单的 TCP 回显服务器
13\.       mg_printf(nc, "%s", "HTTP/1.1 200 OK\r\nTransfer-Encoding: chunked\r\n\r\n");
14\.       char *null_c = { '\0' };
15\.       mbuf_append(io, null_c, 1);
16\.       mg_printf_http_chunk(nc, "%s", io->buf);
17\.       mg_send_http_chunk(nc, "", 0);
18\.       mbuf_remove(io, io->len);      // 从接收缓冲区丢弃数据
19\.       break;
20\.     default:
21\.       break;
22\.     }
23\.   }
24.
25\. /************************************************************************* main
26\. */
27\. int main(void) {
28\.   struct mg_mgr mgr;
29.
30\.   mg_mgr_init(&mgr, NULL);
31\.   mg_bind(&mgr, "1234", ev_handler);
32\.   for (;;) {
33\.     mg_mgr_poll(&mgr, 1000);
34\.     }
35\.   mg_mgr_free(&mgr);
36\.   return 0;
37\.   }
清单 13-3.
my_app.c
```

你可以通过以下步骤编译并测试 `my_app`：

*   将下载的文件 `mongoose.h` 和 `mongoose.c` 放置在包含 `my_app.c` 的文件夹中
*   打开一个终端窗口，并将目录切换到该文件夹
*   输入命令 `cc my_app.c mongoose.c`
*   通过输入命令 `./a.out` 启动应用程序
*   启动一个网页浏览器，并访问 URL `http://localhost:1234/whatever`

以下是你将在浏览器窗口中看到的内容：

```
GET /whatever HTTP/1.1
Host: localhost:1234
User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:42.0) Gecko/20100101 Firefox/42.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Connection: keep-alive
```

### 事件处理程序

函数 `ev_handler()` 处理 `my_app` 接收到的事件。如果你搜索 `mongoose.h` 头文件，你会发现 38 个不同事件的定义。除了六个通用事件（如 `my_app` 中使用的 `MG_EV_RECV`）之外，还有三个特定于 HTTP 的事件，一个用于 SSI（服务器端包含），四个用于维护与网络的连接，20 个支持 MQTT 协议（消息队列遥测传输，主要用于物联网），以及四个用于 CoAP（受限应用协议，用于非常简单的设备）。

当 `my_app` 的 `ev_handler()` 接收到 `MG_EV_RECV` 事件时，它会执行以下操作：

*   向浏览器发回一个 HTTP 头部，表明请求已被接受（第 13 行）。
*   通过向输入缓冲区追加一个字符串终止字符来扩展它（第 14 和 15 行）。
*   将输入缓冲区发送给发送请求的浏览器（第 16 行）。
*   向浏览器发送一个空的消息块以表示消息结束（第 17 行）。
*   清除输入缓冲区中已处理的数据（第 18 行）。你需要这样做，因为这个简单的程序直接访问连接的接收缓冲区。你会看到，如果你告诉 Mongoose 该连接是一个 HTTP 连接，你将能够处理请求消息，而无需在处理完它们后将其从输入缓冲区中移除。



### 主程序

主程序需要完成的工作如下：

*   定义并初始化连接管理器（第 28 行和第 30 行）。
*   将管理器绑定到端口号 `1234`（第 31 行）。
*   每秒轮询一次端口，检查是否收到消息（第 32 至 34 行）。
*   关闭连接并释放管理器（第 35 行）。

函数 `mg_bind()` 实际上返回一个指向 `struct mg_connection` 的指针，但这个简单的程序忽略了它。正如你将看到的，你需要记住 `mg_bind()` 返回的指针，以便正确处理 HTTP 连接。

如果你感到好奇，IANA 将端口 `1234` 分配给了 Infoseek 搜索代理。由于该服务于 2001 年停止，你可以放心地假设使用该端口号永远不会给你带来任何问题。

## 一个带有 Web 服务器的应用程序

本节旨在向你展示如何通过应用程序的内嵌 Web 服务器与之交互。这个应用程序除了提供静态网页服务外，还能执行两个简单的功能：将整数乘以 2 和乘以 3。诚然，这样的应用程序没有任何实际用途，但它将向你展示如何与 Mongoose 交互。

当你启动应用程序并查看 URI `http://localhost:8080` 时，你将看到图 13-1 所示的页面。如果你在 `Number` 输入字段中输入，例如 `23`，并点击 `Double it` 按钮，`Result` 字段将显示 `46`。然后如果你点击 `Treble it`，`Result` 将变为 `69`。`toggle dir listing` 按钮的含义将在后面变得清晰。

清单 13-4 显示了该应用程序的完整代码。

```
1\. /* WebServer.c
2\.  *
3\.  * Copyright (c) 2016 by Giulio Zambon.  All rights reserved.
4\.  */
5\. #include 
6\. #include 
7\. #include "mongoose.h"
8.
9\. #define TRUE 1
10\. #define PORT "8080"
11.
12\. static struct mg_serve_http_opts opts;
13.
14\. /**************************************************************** send_response
15\. */
16\. static void send_response(struct mg_connection *c, double what) {
17\.   mg_printf(c, "%s", "HTTP/1.1 200 OK\r\nTransfer-Encoding: chunked\r\n\r\n");
18\.   mg_printf_http_chunk(c, "{ \"result\": %lf }", what);
19\.   mg_send_http_chunk(c, "", 0);
20\.   } // send_response
21.
22\. /************************************************************************ get_x
23\. */
24\. static double get_x(struct http_message *req) {
25\.   char s[32];
26\.   mg_get_http_var(&req->body, "x", s, sizeof(s));
27\.   return strtod(s, NULL);
28\.   } // get_x
29.
30\. /******************************************************************* printf_str
31\. */
32\. static void printf_str(const struct mg_str *s) {
33\.   const char *p = s->p;
34\.   int n = s->len;
35\.   for (int k = 0; k < n; k++) putchar(p[k]);
36\.   putchar('\n');
37\.   } // printf_str
38.
39\. /********************************************************************* e_handler
40\. */
41\. static void e_handler(struct mg_connection *c, int e, void *p) {
42\.   if (e == MG_EV_HTTP_REQUEST) {
43\.     struct http_message *req = (struct http_message *)p;
44\.     static int dir_listing = 0;
45\.     static char *yes_no[] = {"no", "yes"};
46\.     printf_str(&req->message);
47\.     if (mg_vcmp(&req->uri, "/toggle") == 0) {
48\.       dir_listing = 1 - dir_listing;
49\.       opts.enable_directory_listing = yes_no[dir_listing];
50\.       mg_printf(c, "%s", "HTTP/1.1 200 OK\r\n\r\n");
51\.       }
52\.     else if (mg_vcmp(&req->uri, "/times/two") == 0) {
53\.       double x = get_x(req);
54\.       send_response(c, x*2);
55\.       }
56\.     else if (mg_vcmp(&req->uri, "/times/three") == 0) {
57\.       double x = get_x(req);
58\.       send_response(c, x*3);
59\.       }
60\.     else {
61\.       mg_serve_http(c, req, opts);
62\.       }
63\.     }
64\.   else {
65\. //    if (e > 0) printf("Received event %d\n", e);
66\.     }
67\.   } // e_handler
68.
69\. /************************************************************************* main
70\. */
71\. int main(int argc, char *argv[]) {
72.
73\.   // 初始化 Mongoose 事件管理器
74\.   struct mg_mgr server;
75\.   mg_mgr_init(&server, NULL);
76.
77\.   // 将服务器连接到端口并设置回调函数以处理传入事件
78\.   struct mg_connection *conn = mg_bind(&server, PORT, e_handler);
79\.   if (conn == NULL) {
80\.     fprintf(stderr, "Error starting server on port %s\n", PORT);
81\.     exit(EXIT_FAILURE);                                                  // ==>
82\.     }
83.
84\.   // 设置服务器协议
85\.   mg_set_protocol_http_websocket(conn);
86.
87\.   // 将文档根目录设置为子目录 ROOT。
88\.   // 如果从 Eclipse 运行，则向上到 Release/Debug 目录之上。
89\.   opts.document_root = ".";
90\.   {
91\.     char *p = strrchr(argv[0], '/');
92\.     if (p != NULL) {
93\.       char *pp = strstr(argv[0], "Release");
94\.       if (pp == NULL) pp = strstr(argv[0], "Debug");
95\.       p = (pp != NULL) ? pp : p + 1;
96\.       sprintf(p, "ROOT");
97\.       }
98\.     opts.document_root = argv[0];
99\.     }
100.
101\.   // 启动服务器
102\.   printf("Starting server on port %s\n", PORT);
103\.   while (TRUE) {
104\.     mg_mgr_poll(&server, 1000);
105\.     }
106.
107\.   // 释放为 Mongoose 分配的内存
108\.   mg_mgr_free(&server);
109\.   return EXIT_SUCCESS;
110\.   } // main
清单 13-4.
WebServer.c
```

我们将逐一检查其函数。

### 静态变量

第 12 行定义了静态变量 `opts`。你需要它来存储 Mongoose HTTP 服务器的配置参数。清单 13-5 显示了取自 `mongoose.h` 但去除了所有注释的 `struct mg_serve_http_opts` 定义。

```
1\. struct mg_serve_http_opts {
2\.   const char *document_root;
3\.   const char *index_files;
4\.   const char *per_directory_auth_file;
5\.   const char *auth_domain;
6\.   const char *global_auth_file;
7\.   const char *enable_directory_listing;
8\.   const char *ssi_pattern;
9\.   const char *ip_acl;
10\.   const char *url_rewrites;
11\.   const char *dav_document_root;
12\.   const char *hidden_file_pattern;
13\.   const char *cgi_file_pattern;
14\.   const char *cgi_interpreter;
15\.   const char *custom_mime_types;
16\.   };
清单 13-5.
struct mg_serve_http_opts
```

当你定义 `opts` 时，所有指针都被设置为 `NULL`。通过将指针设置为适当的值并将 `opts` 的地址传递给某些 Mongoose 函数，你可以控制 HTTP 服务器的行为。

例如，函数 `mg_http_serve()` 将浏览器请求的页面发送到远程浏览器。你只需使用三个参数调用 `mg_http_serve()`：HTTP 连接、HTTP 请求和 `opts`。

如果你将 `opts.index_files` 保留为 `NULL`，`mg_http_serve()` 会自动将其设置为字符串 `"index.html,index.htm,index.shtml,index.cgi,index.php"`。因此，如果请求的 URI 的路径部分以目录名结尾，Mongoose 的 HTTP 服务器会按顺序查找 `index.html`、`index.htm` 等。如果你想更改该顺序或指示服务器查找，例如 `index.xml`，你需要在调用 `mg_http_serve()` 之前将 `opts.index_files` 设置为适当的字符串。



### main()

第 74、75 和 79 行在功能上与示例 `my_app.c` 的第 28、30 和 31 行完全相同，但与 `my_app.c` 不同的是，第 79 行的语句将 `mg_bind()` 的返回值保存在变量 `conn` 中。这让你可以验证应用程序是否已成功连接到端口 `8080`（第 80 至 83 行）。它还允许你将通过端口 `8080` 进行通信的协议设置为 HTTP（第 86 行）。

第 90 至 100 行将应用程序可提供的网页位置设置为子目录 `ROOT`。当你考虑到这将是网站主页所在的目录时，这是一个合适的名称。也许我也喜欢它，因为它是我使用了多年的 Java Web 服务器 Tomcat 所使用的名称。最终，使用什么名称由你决定。无论如何，如果你在 Eclipse 中运行应用程序（像我通常做的那样），应用程序的可执行文件（即 `WebServe`r）会被放置在 `Debu`g 或 `Releas`e 子目录中，而不是直接放在项目目录中。因此，检查应用程序路径末尾是否存在 `Debu`g 和 `Releas`e 是有意义的（至少对我来说是这样！），如果发现其中之一，则将网页目录 `ROOT` 设置为上一级目录（即直接位于项目目录内，与 `Debu`g 和 `Releas`e 同级）。这将确保你在调试或发布模式下执行应用程序时，无需做任何更改即可访问同一个 `ROOT` 目录。显然，如果你不在 Eclipse 中执行程序，可以移除这个检查。

`main` 的其余部分在功能上与 `my_app.c` 相同。

关于编程风格的一点说明：请注意，第 92 至 99 行被一对花括号括起来。这确保了指针 `p` 仅在你需要它的地方被定义。这是一个细节，但保持整洁通常是有益的。变量的作用域越大，误用的风险就越大，例如忘记重新初始化它。对于那些本应在使用后“被遗忘”的单字母变量来说尤其如此。

### e_handler()、get_x() 和 send_response()

这是实现应用程序功能的地方。之所以说它是正确的位置，是因为在这里处理传入的请求。每当连接到你的端口（示例中为 `8080`）的套接字生成一个事件时，Mongoose 的事件管理器就会调用在 `main` 的第 79 行配置的回调函数 `e_handler()`。

这个简单的应用程序处理三个路径：`"/toggle"`、`"/times/two"` 和 `"/times/three"`。但请记住，URI 的 `path` 组件不一定对应文件路径。例如，在这个应用程序中，意图不是去查找 `ROOT` 目录中名为 `"toggle"` 的文件，或者 `"ROOT/times"` 目录中名为 `"two"` 和 `"three"` 的文件。事实上，根本不需要创建一个名为 `"times"` 的目录。我在 `"times"` 和 `"two"` 之间以及 `"times"` 和 `"three"` 之间包含一个斜杠，仅仅是因为我喜欢这样！你应该将这三个路径视为命令字符串，用于指示应用程序执行特定的操作。

当 `e_handler()` 无法识别这些命令路径中的任何一个时，它会通过在第 61 行调用 `mg_serve()` 来像普通 Web 服务器一样运行。

这三个路径对应于图 13-1 中显示的三个按钮。例如，当你在 `Number` 中输入 `24` 并点击 `Double it` 时，你的应用程序会收到清单 13-6 中所示的 HTTP 请求。

```
1. POST /times/two HTTP/1.1
2. Host: localhost:8080
3. User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:42.0) Gecko/20100101 Firefox/42.0
4. Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
5. Accept-Language: en-US,en;q=0.5
6. Accept-Encoding: gzip, deflate
7. Content-Type: text/plain;charset=utf-8
8. Referer: http://localhost:8080/
9. Content-Length: 4
10. Connection: keep-alive
11. Pragma: no-cache
12. Cache-Control: no-cache
13.
14. x=24
清单 13-6.
对数字进行加倍的 HTTP 请求
```

第 1 行包含请求路径（`"/times/two"`），第 9 行告诉你请求包含四个字符，第 14 行显示这四个字符是 `x=24`。空行（第 13 行）被 HTTP 用来分隔请求的头部和主体。

为了处理传入的请求，`e_handler()` 做的第一件事（在第 44 行）是将与事件关联的数据块类型转换为表示 HTTP 消息的结构体，因为这是你感兴趣的（或者更准确地说，是你设计应用程序要响应的内容）。

在第 47、52 和 56 行，你通过调用 `mg_vcmp()` 来识别这三个命令，该函数将一个 Mongoose 字符串（`struct mg_str`）与一个 C 字符串（即一个以空字符结尾的字符数组）进行比较。`mg_str` 是一个简单的结构体，它封装了 C 字符串的地址和字符串的长度：

```
struct mg_str {
const char *p;
size_t len;
};
```

在识别出请求路径是 `"/times/two"` 后，在第 53 行，你调用函数 `get_x()` 从请求中提取 `Number` 输入字段的值。之后，你需要做的就是将 `x` 乘以 2，并通过 `send_response()` 将其发送回请求的浏览器。

毫不奇怪，第 57 和 58 行中对 `"/times/three"` 的处理与对 `"/times/two"` 的处理几乎相同。

函数 `get_x()` 很直接：在第 26 行，你通过调用 Mongoose 函数 `mg_get_http_var()` 从请求主体中提取参数 `x` 的值，然后在第 27 行，你将包含该值的字符串转换为 `double`。使用 `double` 而不是 `int` 的唯一原因是它将最大位数从 10 位扩展到 15 位。



函数 `send_response()` 在概念上也很简单：第 17 行向发起请求的浏览器（由连接 `c` 标识）发送一个最小的 HTTP 响应头（协议 `HTTP/1.1`，状态码 `200 OK` 表示无错误，并指明消息为 `chunked` 分块传输），随后跟一个空行将头部与内容分隔开（双 `CR`+`LF`）；第 18 行发送一个包含字符串 `"result:48"` 的数据块，第 19 行发送一个空数据块以表示消息传输完毕。

请注意，名称 `x` 完全是任意的。你期望输入到 `Number` 中的值会以名为 `x` 的参数形式到达，仅仅是因为你在页面 `/ROOT/index.html` 中编程实现了这一点，这一点将在下一节中变得清晰。

要理解 `toggle dir listing` 按钮的功能，请查看 URI `http://localhost:8080/img`。你将看到类似图 13-4 所示的内容。

![A372471_1_En_13_Fig4_HTML.jpg](img/A372471_1_En_13_Fig4_HTML.jpg)

图 13-4.

列出目录

你可以列出目录 `/ROOT/img`，因为 Mongoose 默认允许这样做。当你查看 `http://localhost:8080` 时，你不会看到目录 `/ROOT` 的列表，因为文件 `/ROOT/index.html` 存在，Mongoose 会提供该文件。但 `/ROOT/img` 中没有索引页面。为了防止用户列出目录，你可以向 `/ROOT/img` 添加一个空的 `index.html`，或者添加一个包含错误信息的 `index.html`。但最好的解决方案是配置 Mongoose，禁止列出不包含索引页面的目录。

这正是 `toggle dir listing` 按钮的功能。如果你点击它，然后尝试查看 `/ROOT/img`，你会收到一个 HTTP 状态码为 `403` 的错误消息，这意味着“禁止访问”。如果你再次切换，就可以再次列出目录。

实际上，Mongoose“开箱即用”时并不会返回错误消息。在本章结束之前，我会告诉你如何更新 Mongoose 以显示它。

无论如何，第 48 行和第 49 行就是切换相应 Mongoose 参数所需的全部代码。第 42 行定义的静态变量 `dir_listing` 由于是静态的，会在 `e_handler()` 的多次执行之间保留其值。每当收到切换请求时，第 48 行会将其值在 `0` 和 `1` 之间交替更改。在第 49 行，当 `dir_listing` 为 `0` 时，结构体 `opts` 的组件 `enable_directory_listing` 被设置为 `"yes"`；当 `dir_listing` 为 `1` 时，则设置为 `"no"`。完成。第 50 行向浏览器发送一个最基本的确认 HTTP 响应。

此后，每当 `e_handler()` 作为默认操作执行第 61 行时，它都会将修改后的 `opts` 传递给函数 `mg_serve()`，当 `mg_serve()` 发现 `opts.enable_directory_listing` 被设置为 `"no"` 时，便会拒绝列出目录。

### index.html

现在是时候看看这个微型网站的索引页面了。请查看代码清单 13-7。

```
1\. 
2\. 
4\. 
5\. 
6\. 
7\. index.html with JS
8\. 
9\. function newAjaxReq() { //----------------------------------------- newAjaxReq
10\.   var ajaxReq;
11\.   try { // Firefox, Opera
12\.     ajaxReq = new XMLHttpRequest();
13\.     }
14\.   catch (e) { // older IEs
15\.     try{
16\.       ajaxReq = new ActiveXObject("Msxml2.XMLHTTP");
17\.       }
18\.     catch (e) {
19\.       try{ // still older IEs
20\.         ajaxReq = new ActiveXObject("Microsoft.XMLHTTP");
21\.         }
22\.       catch (e) {
23\.         alert("Your browser does not support Ajax!");
24\.         return null;
25\.         }
26\.       }
27\.     }
28\.   return ajaxReq;
29\.   }
30\. function toggleDirListing() { //----------------------------- toggleDirListing
31\.   var ajaxReq = newAjaxReq();
32\.   if (ajaxReq != null) {
33\.     ajaxReq.open("POST", "toggle", true);
34\.     ajaxReq.send();
35\.     }
36\.   return true;
37\.   }
38\. function multBy(where) { //-------------------------------------------- multBy
39\.   var ajaxReq = newAjaxReq();
40\.   if (ajaxReq != null) {
41\.     var what = "x=" + document.getElementById('x').value;
42\.     ajaxReq.open("POST", "times/" + where, true);
43\.     ajaxReq.setRequestHeader("Content-Type", "text/plain;charset=utf-8");
44\.     ajaxReq.setRequestHeader("Content-Length", what.length);
45\.     ajaxReq.send(what);
46\.     ajaxReq.onreadystatechange = function() {
47\.       if(ajaxReq.readyState == 4) {
48\.         var s = ajaxReq.responseText;
49\.         s = s.substring(0, s.indexOf('.')).substring(s.indexOf(': ') + 2);
50\.         document.getElementById('result').innerHTML = s;
51\.         }
52\.       }
53\.     }
54\.   return true;
55\.   }
56\. 
57\. 
58\. 
59\. 
60\. 
61\. 
62\. toggle dir listing
63\. Number: 
64\. Double it
65\. Treble it
66\. Result: &nbsp;
67\. 
68\. 
69\. 
代码清单 13-7.
index.html
```

页面的主体非常简单：

*   第 60 行显示作者的照片，其存在仅是为了证明 `/ROOT/img` 目录用于测试目录列表的启用/禁用。
*   第 62 行将按钮 `toggle dir listing` 链接到 JavaScript 函数 `toggleDirListing()`。
*   第 63 行显示 `Number` 输入字段，其 `id` 设置为 `"x"`。
*   第 64 行和第 65 行将按钮 `Double it` 和 `Treble it` 链接到 JavaScript 函数 `multBy()`。
*   第 66 行定义了一个 `id` 设置为 `"result"` 的 `<span>` 元素。

请注意，这里没有 HTML `<form>` 元素（通常包裹在 `<input>` 元素外部）。这是因为你不想用表单的 `action` 属性中指定的页面替换当前页面。你只想向服务器发送请求并处理其回复，以修改当前页面的内容。为此，你使用了 AJAX（异步 JavaScript 和 XML），它在后台透明地运行，对用户无感知。

让我们先看看函数 `toggleDirListing()`。

第 31 行实例化一个新的 AJAX 请求，并将其保存在变量 `ajaxRequest` 中。当该操作成功时，第 33 行将 AJAX 请求设置为一个异步发送到 URI `toggle` 的 `POST` 请求。

`POST` 意味着发送到服务器的数据位于请求体中，格式为一系列由 & 符号分隔的 `name=value` 对。另一种方式是 `GET` 请求，其中 `name=value` 对附加在 URI 之后，以问号分隔。

区别在于 `POST` 请求：

*   永远不会被缓存
*   不会保留在浏览器历史记录中
*   无法被添加书签
*   对数据长度没有限制



这意味着在处理大量数据或敏感信息时，应始终使用 `POST` 请求。显然，对于我们这个小型页面，你也可以使用 `GET` 请求。即便如此，即使是处理这样的小页面和非机密数据，你也需要记住请求的格式是不同的。因此，当你想在 `e_handler()` 函数中处理 URI 路径时，你需要决定使用哪种格式。如果你将清单 13-6 中的 HTTP 请求改为 `GET`，那么请求的第一行将变为：

```
GET /times/two?x=24 HTTP/1.1
```

并且请求将不包含任何数据。这不会造成显著差异，但正如我所说，你将不得不改变在 `e_handler()` 内分析请求的方式。

与 `toggleDirListing()` 不同，`multBy()` 函数需要向服务器发送数据并解码其响应。

`multBy()` 的第 39 和 40 行与 `toggleDirListing()` 的第 31 和 32 行完全相同。

第 41 行将变量 `what` 设置为字符串 `"x="` 后跟 `Number` 输入元素（在第 63 行定义）的值，该元素的 `id` 设置为 `"x"`。请注意，你可以将 `Number` 输入元素的 `id` 更改为任何你喜欢的值，而不会对应用程序的功能产生任何影响（只要你匹配第 41 行和第 63 行中使用的 `id`）。但是，如果你更改了 `"x="` 中的 `x`，则必须更改 C 应用程序第 30 行中 `mg_get_http_var()` 函数的第二个参数，以匹配 `index.html` 第 41 行的更改。

第 42 行像 `multBy()` 的第 33 行一样打开请求，但使用 `where` 的值来形成适当的路径（`times/two` 或 `times/three`）。

第 43 和 44 行向要发送的请求中添加内容类型及其长度（如果用户输入了像 `24` 这样的两位数，则长度为 `4`），最后，第 45 行发送请求。第 45 行与 `toggleDirListing()` 的第 34 行功能相同，区别在于它将 `"x=24"`（或用户输入的任何数字）附加到请求中。

由于你在第 33 和 42 行以异步模式打开了 AJAX 请求（通过传递 `true` 作为第三个参数），第 45 行的 `ajaxReq.send()` 在向 Web 服务器发送请求后立即返回。

每当与 Web 服务器建立的 AJAX 连接的就绪状态发生变化时，就会执行第 47 至 51 行定义的函数。[`http://w3schools.com/ajax/ajax_xmlhttprequest_onreadystatechange.asp`](http://w3schools.com/ajax/ajax_xmlhttprequest_onreadystatechange.asp) 页面列出了以下可能的状态：

*   `0`：请求未初始化
*   `1`：服务器连接已建立
*   `2`：请求已接收
*   `3`：正在处理请求
*   `4`：请求已完成且响应已就绪

这解释了为什么第 48 至 50 行对响应的处理仅在 AJAX 的就绪状态变为 `4` 时才进行。现在，严格来说，你还应该检查 `ajaxReq.status` 是否为 `200`（即服务器上的请求处理是否成功），如果不是，则报告错误。但在本例中，我允许自己偷懒了。在实际应用中，你应该尽可能小心。

你差不多完成了。

第 48 行将响应的文本保存到 JavaScript 变量 `s` 中；第 49 行从 `s` 中提取冒号字符后的文本；第 50 行将 `id` 设置为 `"result"` 的 `Result` 元素的内容设置为该文本。

`index.html` 中我们唯一没有讨论的部分是 `newAjaxRequest()` 函数，但它几乎不言自明。它唯一的复杂之处在于必须处理微软 Internet Explorer 的各种版本。一如既往，微软以非标准的方式处理事情。

#### 使用 jQuery

由于许多开发者更喜欢使用 jQuery 而不是纯 JavaScript（我承认，尽管 jQuery 很方便，但我不是其中之一），我想有些读者可能会觉得拥有一个 jQuery 版本的 `index.html` 很有用。你可以在清单 13-8 中找到它。

```

使用 jQuery 的 index.html

$(document).ready(function(){
$(document).ajaxError(function(e, xhr, opt){
alert("请求 " + opt.url + " 时出错: " + xhr.status + " " +
xhr.statusText);
});
$("#two, #three").click(function(){
var where = 'times/' + $(this).attr('id');
$.ajax({
url: where,
method: 'POST',
dataType: 'json',
data: { x: $('#x').val()},
success: function(json) {
$('#result').html(json.result);
}
});
});
});
$(function(){
$("#toggle").click(function(){
$.ajax({
url: 'toggle',
method: 'POST'
});
});
});

切换目录列表
数字: 
加倍
三倍
结果: &nbsp;

清单 13-8.
index_jquery.html
```

如你所见，HTML 代码中唯一的区别是三个 `<button>` 元素的 `onclick` 属性消失了。

`newAjaxRequest()` 中用于处理微软特殊情况的丑陋代码也消失了。另请注意，我使用了 JSON 来编码请求内容并解码响应。

要试用它，你只需访问 `http://localhost:8080/index_jquery.html` 而不是 `http://localhost:8080`。



## 定制 Mongoose

我认为有必要对 Mongoose 进行一些小的修改，以改进其向浏览器报告错误的方式。

第一个修改在 `mg_send_http_file()` 函数中，该函数由 `mg_serve_http()` 在执行一些检查后调用。顾名思义，它的作用是将文件发送回浏览器。如果文件未找到或被隐藏，Web 服务器必须向浏览器发送状态码为 `404 Not Found` 的响应。

为此，`mg_send_http_file()` 执行了以下语句：

```
mg_printf(nc, "%s", "HTTP/1.1 404 Not Found\r\nContent-Length: 0\r\n\r\n");
```

这段代码能工作，因为浏览器正确接收到了信息。但这并不令人满意，因为用户只会看到一个空白屏幕，没有任何错误信息。当 `Content-Length` 设置为 `0`，并且在关闭 HTTP 头部的 `CR`+`LF` 之后没有任何信息时，浏览器还能告诉用户什么呢？

在我修改的 `mongoose.c` 版本中，我用清单 13-9 中所示的几行代码替换了那一行。

```
1\. char *pa = strstr(path, "/ROOT");
2\. if (pa == NULL) pa = path;
3\. else pa += 5;
4\. mg_printf(nc, "%s%d%s%s%s", "HTTP/1.1 404 Not Found\r\n"
5\.     "Content-Type: text/plain;charset=utf-8\r\n"
6\.     "Content-Length: ", strlen("HTTP/1.1 404 Not Found: ") + strlen(pa),
7\.     "\r\n\r\nHTTP/1.1 404 Not Found: ", pa, "\r\n\r\n");
清单 13-9.
返回“未找到”错误消息
```

第 1 行获取了 `path` 变量中字符串 `"/ROOT"` 首次出现位置的指针。这样做是合适的，因为 `path` 包含了用户请求文件的完整路径。例如，如果用户想查看 URI 为 `http://localhost:8080/img/giulioo.jpg` 的图片（这是错误的，因为我的名字以单个“o”结尾），`path` 字符串将包含类似这样的内容：

```
/home/giulio/Desktop/Giulio/programs/eclipse_workspace/WebServer/ROOT/img/giulioo.jpg
```

你肯定不想告诉用户文件在服务器硬盘上的具体位置。执行第 1 行后，`pa` 将指向 `/ROOT/img/giulioo.jpg`。这样好多了。

对 `"/ROOT"` 的搜索应该总是成功的，但第 2 行实现了一点防御性编程，确保 `"/ROOT"` 确实存在。如果不存在，`pa` 将被设置为整个路径。

如果一切正常，`"/ROOT"` 存在，第 5 行会跳过它，因为用户不需要知道网站的根目录在哪里。

最后，在第 4 到第 7 行中，`mg_send_http_file()` 向浏览器发送了一个格式正确的错误消息，浏览器会显示如下内容：

```
HTTP/1.1 404 Not Found: /img/giulioo.jpg
```

不幸的是，`mongoose.c` 在其他地方的错误消息处理上也同样粗心。函数 `send_http_error()` 执行以下语句向浏览器发送错误响应：

```
mg_printf(nc, "HTTP/1.1 %d %s\r\nContent-Length: 0\r\n\r\n", code, reason);
```

我将其修改为：

```
mg_printf(nc, "HTTP/1.1 %d %s\r\n%s%d%s%d %s%s", code, reason,
"Content-Type: text/plain;charset=utf-8\r\n"
"Content-Length: ", 14 + strlen(reason), "\r\n\r\n"
"HTTP/1.1 ", code, reason, ".\r\n\r\n");
```

通过这个修改，当你关闭目录列表并尝试查看 `http://localhost:8080/img` 时，你会看到如下消息：

```
HTTP/1.1 403 .
```

否则，你只会看到一个空白页面。尽管如此，虽然 `send_http_error()` 有 `reason` 参数，但错误码 `403` 后面并没有跟上“Forbidden”（这是该代码的含义）。这是因为 Mongoose 的开发者在调用 `send_http_error()` 时传入了 `NULL` 作为 `reason`。这不太友好。

如果你在 `mongoose.c` 中搜索 `send_http_error`，你会发现它被调用了 20 次：

```
4263\. send_http_error(nc, 404, "Not Found");
4283\. send_http_error(nc, 500, "SSI disabled");
4319\. send_http_error(nc, 500, "Server Error"); /* LCOV_EXCL_LINE */
4323\. send_http_error(nc, 500, "Server Error");
4962\. send_http_error(nc, status_code, NULL);
4992\. send_http_error(nc, 404, NULL);
4995\. send_http_error(nc, 204, NULL);
4997\. send_http_error(nc, 204, NULL);
4999\. send_http_error(nc, 423, NULL);
5035\. send_http_error(nc, 500, NULL);
5037\. send_http_error(nc, 411, NULL);
5040\. send_http_error(nc, 500, NULL); /* LCOV_EXCL_LINE */
5042\. send_http_error(nc, 500, NULL);
5520\. send_http_error(nc, 500, "Bad headers");
5581\. send_http_error(nc, 500, "OOM"); /* LCOV_EXCL_LINE */
5596\. send_http_error(nc, 500, "CGI failure");
5619\. send_http_error(nc, 501, NULL);
5657\. send_http_error(nc, 501, NULL);
5660\. send_http_error(nc, 403, NULL);
5667\. send_http_error(nc, 501, NULL);
```

在你的 Mongoose 版本中，行号可能不同，但正如你所见，超过一半的情况下，第三个参数（对应 `reason`）被设置为 `NULL`。我不得不承认，我觉得这有点草率。还要注意，在某些情况下，他们返回了非标准的消息。例如，`500` 表示“内部服务器错误”，但在第 5520 行，`mongoose.c` 将其报告为“Bad headers”。

为了在提供清晰错误消息的同时尽可能保留现有代码，你可以用清单 13-11 中所示的扩展版本替换原始的 `send_http_error()`（见清单 13-10）。

```
static void send_http_error(struct mg_connection *nc, int code,
const char *reason) {
if (reason == NULL) {
reason = "";
}
mg_printf(nc, "HTTP/1.1 %d %s\r\nContent-Length: 0\r\n\r\n", code, reason);
}
清单 13-10.
原始的 send_http_error()
```

```
static void send_http_error(struct mg_connection *nc, int code,
const char *reason) {
if (reason == NULL) {
switch (code) {
case 204:
reason = "No Content";
break;
case 403:
reason = "Forbidden";
break;
case 404:
reason = "Not Found";
break;
case 405:
reason = "Method Not Allowed";
break;
case 409:
reason = "Conflict";
break;
case 411:
reason = "Length Required";
break;
case 415:
reason = "Unsupported Media Type";
break;
case 423:
reason = "Locked";
break;
case 500:
reason = "Internal Server Error";
break;
case 501:
reason = "Not Implemented";
break;
default:
reason = "???";
break;
}
}
mg_printf(nc, "HTTP/1.1 %d %s\r\n%s%d%s%d %s%s", code, reason,
"Content-Type: text/plain;charset=utf-8\r\n"
"Content-Length: ", 14 + strlen(reason), "\r\n\r\n"
"HTTP/1.1 ", code, reason, ".\r\n\r\n");
}
清单 13-11.
扩展后的 send_http_error()
```

注意，你需要添加状态码 `405`、`409` 和 `415`，因为它们被用于函数 `handle_mkcol()` 中，该函数在第 4962 行调用了 `send_http_error()`。

现在，如果你在禁用目录列表后尝试访问 `http://localhost:8080/img`，你会得到清晰的错误消息：

```
HTTP/1.1 403 Forbidden.
```

一般来说，不建议修改像 Mongoose 这样的软件包，因为当新版本发布时，你需要迁移你所做的定制。但你在本节中看到的修改是直接的，如果将来有新版本发布，应该很容易将它们复制到新版本的 Mongoose 中。

## 总结

在本章中，在解释了关于万维网和 Web 服务器的一些关键概念之后，我向你展示了如何将 Web 服务器嵌入到用 C 语言编写的应用程序中，以便你可以通过 Web 浏览器对其进行配置和控制。你还看到了一个嵌入式 Web 服务器（Cesanta 公司的 Mongoose）的示例。



