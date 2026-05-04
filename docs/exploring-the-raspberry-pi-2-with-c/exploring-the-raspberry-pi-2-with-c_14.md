# 12. 多核 Web 服务器

鉴于树莓派 2 拥有四个计算能力强劲的 CPU 核心，本章将提供一个能够充分利用所有核心的 Web 服务器项目示例。尽管该项目在底层使用了 C 语言的 libevent 库，但一个优秀的 C++ 类将 C API 封装成了一个便捷的 C++ 包。在本章中，我们将研究一个从头开始构建（除了 libevent 之外）的 Web 服务器，它快速且精简。最重要的是，它可以轻松扩展，以完成树莓派能够实现的几乎任何任务。



## libevent

C 语言库 libevent 是一款久经考验的流行库，用于实现可移植的 Web 服务器和 Web 客户端。其官方网站位于 [`http://libevent.org/`](http://libevent.org/)。

libevent 的一个常用文档站点是 `http://www.wangafu.net/∼nickm/libevent-2.0/doxygen/html/`。

在页面底部的 API 参考中，我们将主要使用 `event/event.h` 和 `event2/http.h`。

如果你访问 `event2/http.h` 链接，你会看到大量可用的 C API 函数和宏。即使有可用的库资源，从头构建一个 Web 服务器也可能需要相当长的时间。

在本章中，我们将研究一个非常易于使用的 `WebMain` C++ 类，旨在尽可能简化构建自定义 Web 服务器的过程。你将获得完全按照自己意愿构建服务器的满足感，而无需承受某些流行方案带来的臃肿。

## 类 WebMain

在你下载的源代码中，切换到 `piweb` 子目录。在那里，你将找到 piweb C++ 服务器的源代码和 make 文件。本章的重点是文件 `webmain.hpp` 中的类定义。

在该源文件中，你将看到 `WebMain` 的完整类定义：

`class WebMain {`

    `int                     backlog;        // 监听队列长度`

    `std::string             address;        // 监听 IPv4 地址`

    `int                     port;           // 监听端口`

    `int                     lsock;          // 监听套接字 / -1`

    `int                     threads;        // 工作线程数量`

    `std::vector<Worker*>    workers;        // 指向工作线程的指针`

    `Worker::http_callback_t callback;       // HTTP 回调函数`

`protected:`

    `int listen_socket(const char *addr,int port,int backlog);`

`public:`

    `WebMain();`

    `∼WebMain();`

    `void set_address(const char *address);`

    `void set_port(int port);`

    `void set_backlog(int backlog);`

    `void set_threads(int threads);`

    `void set_callback(Worker::http_callback_t cb);`

    `int start();`

    `void join();`

    `void shutdown();`

`};`

在类定义中，你可以看到定义了一些数据成员，这些成员由类方法内部维护：

*   `backlog` 保存可以排队等待的最大连接请求数。
*   `address` 是 Web 服务器地址的字符串形式。
*   `port` 是服务器将监听的端口号（默认是 80）。
*   `lsock` 是监听套接字，用于接收传入请求。
*   `threads` 保存用于接受 Web 请求的并行线程数。
*   `workers` 是一个指向 `Worker` 类对象的指针向量，用于处理请求。
*   `callback` 将用于处理请求。

这些成员是 `WebMain` 类的私有成员，因此你无需管理它们。受保护的方法 `listen_socket()` 也在内部使用。如果需要，从 `WebMain` 派生的类可以使用该方法。

我们主要关注的是公有方法调用。其中大部分都很直观。

*   `set_address()` 设置 Web 服务器地址（默认是 “0.0.0.0”，适用于所有网络接口）。
*   `set_port()` 配置 Web 服务器监听端口号（默认是 80）。
*   `set_backlog()` 重新配置所需的网络连接队列长度（默认是 500）。
*   `set_threads()` 配置你想要激活的并行 Web 服务器线程数（默认是 4）。
*   `set_callback()` 注册一个函数，该函数将在每个新的 HTTP 请求时被调用（无默认值：稍后会详细介绍）。

这些方法必须在通过类方法 `start()` 启动服务器之前调用。一旦服务器启动，更改这些值将不会生效。除 `set_callback()` 外，所有方法都有默认值，因此如果默认值可以接受，则无需调用这些配置方法。

要请求 Web 服务器关闭，可以调用 `shutdown()` 方法（由任何线程调用）。

服务器关闭后，你应该调用 `join()` 方法来等待线程完成，并释放工作线程使用的资源。

## WebMain::start()

在主程序调用 `start()` 方法之前，它通过 `set_callback()` 注册一个回调函数。这样，源模块 `piweb.cpp` 中的 `http_callback()` 函数将由处理请求的线程代为调用。我们稍后会详细介绍这一点。

一旦配置方法被调用，`start()` 方法就会启动并运行服务器。应用的基本步骤如下：

根据配置的地址、端口和连接队列长度值创建监听套接字 (`lsock`)。  
忽略网络 I/O 中可能出现的 Unix 信号 SIGPIPE。  
创建并启动每个配置好的工作线程来处理请求。这将启动服务器，并使其迅速准备好提供服务。

整个主程序主要由处理选项和启动服务器组成。

`int`

`main(int argc, char **argv) {`

    `bool opt_errs = false;`

    `int optch, rc;`

    `while ( (optch = getopt(argc,argv,"a:p:b:t:h")) != -1) {`

        `switch ( optch ) {`

        `case ’a’:`

            `webmain.set_address(optarg);`

            `break;`

        `case ’p’:`            `webmain.set_port(atoi(optarg));`

            `break;`

        `case ’b’:`

            `webmain.set_backlog(atoi(optarg));`

            `break;`

        `case ’t’:`

            `webmain.set_threads(atoi(optarg));`

            `break;`

        `case ’h’:`

            `usage(argv[0]);`

            `exit(0);`

        `case ’?’:`

            `printf("不支持的选项 -%c\n",optopt); opt_errs = true;`

            `break;`

        `case ’:’:`

            `printf("选项 -%c 需要一个参数。\n",optopt);`

            `opt_errs = true;`

            `break;`

        `default:`

            `fprintf(stderr,"不支持的选项: -%c\n",optch);`

            `opt_errs = true;`

        `}`

    `}`

    `if ( opt_errs ) {`

        `usage(argv[0]);`

        `exit(1);`

    `}`

    `webmain.set_callback(http_callback);`

    `rc = webmain.start();`

    `if ( rc != 0 ) {`

        `fprintf(stderr,"%s: 启动 webmain\n",strerror(-rc));`

        `exit(2);`

    `}`

    `webmain.join();`

    `return 0;`

`}`

`// End piweb.` `cpp`

`WebMain` 类处理了所有与套接字和 libevent 调用相关的繁琐事务。

## Worker 设计

剩余的 libevent 相关操作发生在 `Worker` 类中。好奇的读者可以查看 `worker.hpp` 中的类定义和 `worker.cpp` 中的类实现。本章仅讨论其中的一些要点。

默认情况下，libevent 结构不是线程安全的。有一些方法可以配置 libevent 以启用线程安全，但这最好留给程序员来控制。这使我们能够精确控制实际需要的线程安全程度，并使服务器更高效。

为了避免线程竞争条件，每个 `Worker` 线程都创建自己的“事件基础”（`struct event_base`）。libevent 的许多处理都依赖于这个结构（参见 `Worker::Worker()`）。每个 `Worker` 都在同一个监听套接字上监听连接。这允许任何线程接受下一个连接，并将其添加到自己的 `event_base` 中进行处理。那些已经在处理请求的线程无论如何都无法接受新连接，因此这自然起到了负载均衡的作用。

然后，`Worker` 线程基本上在 `dispatch()` 方法内紧密循环：

`void`

`Worker::dispatch() {`

    `while ( !shutdownf )`

        `event_base_loop(thread_base,EVLOOP_ONCE);`

`}`

基本上，一旦事件在线程自己的 `event_base`（名为 `thread_base`）上触发，就会触发一个调用，并将其传递给我们之前看到的回调函数。不过，在查看回调函数之前，让我们先研究一下这个 Web 服务器是如何被触发关闭的。



## 服务器关闭

工作线程面临的问题是如何使其能够响应关闭请求。当服务器繁忙时，这不成问题，因为 `Worker::dispatch` 中的循环可以检测关闭标志 (`shutdownf`)。但是，当没有传入请求时，这个标志不会被检测！需要有一个 Web 事件才能导致 `event_base_loop()` 退出。

解决这个问题的方法是创建一个匿名管道（参见 Linux 的 pipe(2) API）。然后，我们可以将管道的读取端添加到 `event_base` 中。当我们希望工作线程退出（关闭）时，我们只需向管道写入一个字节（从 `Worker::request_shutdown()` 中）。这会唤醒 `event_base_loop()`。为管道读取事件注册的 libevent 回调会调用工作线程的 `notify_cb()` 回调，该回调随后将 `shutdownf` 成员设置为 `true`。从这个回调返回时，`event_base_loop()` 返回，并在 `while` 循环的顶部检测关闭标志。

这个过程关闭一个工作线程。要关闭整个服务器，关闭请求必须源自 `WebMain` 类。然后，这个类可以在所有工作线程上调用线程安全的关闭（任何线程向关闭管道写入数据都是安全的）。

## HTTP 处理

当每个工作线程收到一个 HTTP 请求时，它会执行一些开销处理，然后调用为 `WebMain` 注册的回调。通过这种方式，在你看到请求之前，大部分繁重的工作已经处理完毕。

基本的请求处理如下所示（为清晰起见略有删减）：

`static void`

`http_callback(evhttp_request *req,const char *uri,const char *path,Worker& worker) {`

    `if ( !strcmp(path,"/cpuinfo") ) {`

        `worker.add("<html>\r\n<head>\r\n<title>cpuinfo</title></head>\r\n");`

        `worker.add("<body><pre>\r\n");`

        `FILE *f = fopen("/proc/cpuinfo","r");`

        `if ( f ) {`

            `char inbuf[1024];`

            `while ( fgets(inbuf,sizeof inbuf,f) != nullptr ) {`

                `char *cp = strrchr(inbuf,’\n’);`

                `if ( cp != 0 && size_t(cp - inbuf) < sizeof inbuf - 3 )`

                    `strcpy(cp,"\r\n");`

                `worker.add(inbuf,strlen(inbuf));`

            `}`

            `fclose(f);`

        `}`

        `worker.add("</pre></body>\r\n");`

    `} else {`

      `...`

    `worker.send_reply(200,"OK");`

这里我们检测请求中给出的路径，看它是否匹配 `"/cpuinfo"`。如果匹配，我们就将 Linux 的 `/proc/cpuinfo` 文件内容复制到返回的 Web 响应中。`worker.add()` 方法类似于 `printf`，不同之处在于格式化后的内容被发送到响应中。

请求通过调用 `worker.send_reply()` 并传入响应码 (200) 和消息文本 (`"OK"`) 来结束。

piweb 支持的请求包括这些基本类型：

*   `/cpuinfo:` 显示 `/proc/cpuinfo`
*   `/gpio:` 显示 GPIO 状态
*   `/shutdown:` 关闭 Web 服务器（在生产服务器上应禁用此功能以防止滥用）

任何其他请求只会得到以下响应：

*   路径: `/some/wild_request`
*   URI: `/some/wild_request`
*   线程: `2`

`/gpio` 请求会产生如下结果：

| GPIO | ALTFUN | LEV | SLEW | HYST | DRIVE | 描述 |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 输入 | 1 | Y | Y | 8 mA | 输入 |
| 1 | 输入 | 1 | Y | Y | 8 mA | 输入 |
| 2 | Alt0 | 1 | Y | Y | 8 mA | SDA1 |
| 3 | Alt0 | 1 | Y | Y | 8 mA | SCL1 |
| 4 | 输入 | 1 | Y | Y | 8 mA | 输入 |
| ... |
| 26 | 输出 | 0 | Y | Y | 8 mA | 输出 |
| 27 | 输入 | 0 | Y | Y | 8 mA | 输入 |
| 28 | 输入 | 1 | Y | Y | 16 mA | 输入 |
| 29 | 输入 | 1 | Y | Y | 16 mA | 输入 |
| 30 | 输入 | 0 | Y | Y | 16 mA | 输入 |
| 31 | 输出 | 1 | Y | Y | 16 mA | 输出 |

## 权限

小于 1024 的网络端口需要 root 权限才能创建和监听。因此，piweb 服务器被构建为 setuid root。在 1024 或更高端口上运行 Web 服务器不需要 root 权限，其中 8080 是一个流行的选择。但是，要列出 GPIO 设置（使用路径 `/gpio`），你将需要 root 访问权限，因为 GPIO 类需要访问内核内存。

## 多少个线程？

默认情况下，此项目创建四个线程，假设你在具有四个内核的 Raspberry Pi 2 上运行它。然而，通常多分配一两个线程会有一些优势，以便利用 I/O 等导致的剩余空闲时间。如果你有四个 CPU，那么可以尝试使用五个或六个工作线程，看看是否能提高整体事务吞吐量。

## 待办事项

不，我没有忘记完成这一部分。这是你可以介入并对 piweb 服务器进行修改以使其为你服务的地方。一个好的起点是查看 `Worker` 类，并添加 libevent 或你自己的代码提供的其他功能（参见文件 `worker.hpp` 和 `worker.cpp`）。例如，你可能希望将请求解析为控制结果的变量。通过增强 `Worker` 类，你可以保持必要的接口干净且易于维护。

## 总结

本章展示了 C++ 程序可以很好地利用 C 库，同时提供干净简单的接口。piweb 服务器还演示了如何让四个 CPU 内核在独立的竞争线程中为 Web 内容提供服务。最后，提供的源代码可以根据你的需要进行扩展和修改。这让你能够掌握 Pi 的力量！

