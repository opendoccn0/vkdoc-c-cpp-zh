# 接收响应
print ('waiting to receive')
data, server = sock.recvfrom(4096)
print ('received "%s"' % data)
finally:
print('closing socket')
sock.close()
```

IP 地址和端口号可以像此处所示硬编码到代码中，也可以通过修改脚本，经由命令行参数传入。

## 目标板上的 TCP 服务器任务

`TCP_Server.c` 文件包含用于创建和启动 TCP 服务器线程的函数 `Task_TCP_Server_Init()`，以及用于初始化并启动 TCP 服务器本身的函数 `TCP_Server()`。`Task_TCP_Server_Init()` 函数遵循与 UDP 服务器相同的模式。以下代码片段展示了 `TCP_Server()` 函数的实现：

```
void TCP_Server( void ){
int tcpServerSocket;
int tcpClientSocket;
struct sockaddr_in bindAddress;
int connectionsNumber = 0;
int bindingResult;
struct sockaddr_in clientAddress;
socklen_t clientAddressLength = sizeof( clientAddress );
uint8_t addressString[32];
int receivedBytes;
uint8_t *pTransmitterBuffer;
int sentBytes;
// 持续周期性检查，直到 DHCP 为板子分配 IP 地址
while ( !context.connected ) {
k_msleep( TCP_SERVER_SLEEP_TIME_MS );
}
// 创建一个服务器套接字实例
tcpServerSocket = socket( AF_INET, SOCK_STREAM, IPPROTO_TCP );
if ( tcpServerSocket < 0 )      {
LOG_ERR( "TCP Server error: socket: %d\n", errno );
k_sleep( K_FOREVER );
}
// 绑定套接字
bindAddress.sin_family = AF_INET;
bindAddress.sin_addr.s_addr = htonl(INADDR_ANY);
//bindAddress.sin_port = htons(TCP_SERVER_PORT);
bindAddress.sin_port = htons(31337);
bindingResult = bind(                                         \
tcpServerSocket,                      \
( struct sockaddr * )&bindAddress,     \
sizeof( bindAddress ));
if ( bindingResult < 0 )      {
LOG_ERR( "TCP Server error: bind: %d\n", errno );
k_sleep( K_FOREVER );
}
/* 监听连接请求*/
if ( listen ( tcpServerSocket, 5 ) < 0 )      {
LOG_ERR( "TCP Server error: listen: %d\n", errno );
k_sleep( K_FOREVER );
}
LOG_INF( "TCP server waits for a connection on port %d...",     \
TCP_SERVER_PORT );
while ( 1 ) {
// 接受连接
tcpClientSocket = accept( tcpServerSocket,  ( struct sockaddr * )&clientAddress,
&clientAddressLength );
if ( tcpClientSocket < 0 ) {
LOG_ERR( "TCP Server error: accept: %d\n", errno );
continue;
}
// 将网络地址从内部格式转换为数字 ASCII 形式
inet_ntop( clientAddress.sin_family,
&clientAddress.sin_addr, addressString,
sizeof( addressString ));
LOG_INF( "TCP Server: Connection #%d from %s",    \
connectionsNumber++, addressString );
// 接收数据循环
while ( 1 ) {
// 接收
receivedBytes = recv( tcpClientSocket,  ( char *) receiverBuffer,
sizeof( receiverBuffer ), 0 ) ;
if ( receivedBytes <= 0 ) {
if ( receivedBytes < 0 ) {
LOG_ERR( "TCP Server error: recv: %d\n", errno );
}
break;
}
// 发送
pTransmitterBuffer = receiverBuffer;
do {
// 将接收到的消息字节回显
sentBytes = send ( tcpClientSocket,
pTransmitterBuffer, receivedBytes, 0 ) ;
if ( sentBytes < 0 ) {
LOG_ERR( "TCP Server error: send: %d\n", errno );
close( tcpClientSocket );
LOG_ERR( "TCP server: Connection from %s closed\n",
addressString );
}
pTransmitterBuffer += sentBytes;
receivedBytes -= sentBytes;
LOG_INF( "TCP Server mode. "
"Received and replied with %d bytes", sentBytes );
} while ( receivedBytes );
}
}
}
```

在此实现中，数据接收过程在一个无限的 `while(1)` 循环中处理，该循环内部包含一个用于回显接收字节的 `do … while()` 循环。对于接收或发送的数据量相对较小，且不太可能出现多个并发客户端请求的小型嵌入式应用而言，前面展示的方法可能已经足够。对于要求更高的应用，则需要更严谨的设计、测试和调优方法。其中部分工作可能还需要精心的网络设计，例如包含安全设备、防火墙和代理服务器。

在 PC 上运行的、可用于测试上述 TCP 服务器的 Python 客户端代码相对简单，以下代码片段展示了一个示例实现：

```
import socket
HOST = "192.168.1.87"  # 服务器的主机名或 IP 地址
PORT = 31337  # 服务器使用的端口
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
s.connect((HOST, PORT))
print("Sending data ",b"Hello, world - test message")
s.sendall(b"Hello, world - test message")
data = s.recv(1024)
print(f"Received {data!r}")
```

## 目标板上的 UDP 回显客户端任务

客户端任务线程的创建方式与其他应用程序工作线程相同。执行客户端代码的线程函数如下所示：

```
void UDP_Client() {
struct sockaddr_in serverAddress;
int connectionResult;
int sentBytes = 0;
int errorCode = 0;
// 使线程等待，直到 DHCP 为板子分配 IP 地址
while( !context.connected ) {
k_msleep( UDP_CLIENT_SLEEP_TIME_MS );
}
// 服务器 IPv4 地址配置
serverAddress.sin_family = AF_INET;
//serverAddress.sin_port = htons( UDP_CLIENT_PORT );
// 端口号和 IP 地址应根据需要修改
serverAddress.sin_port = htons( 31337 );
errorCode = inet_pton( AF_INET,  "192.168.1.86",        \
&serverAddress.sin_addr );
// 创建客户端套接字
udpClientSocket = socket( serverAddress.sin_family, SOCK_DGRAM,                                        IPPROTO_UDP );
if ( udpClientSocket < 0 ) {
LOG_ERR( "UDP Client error: socket: %d\n", errno );
k_sleep( K_FOREVER );
}
// 尝试与服务器建立连接。
connectionResult = connect( udpClientSocket,
( struct sockaddr * )&serverAddress,  \
sizeof( serverAddress ));
if ( connectionResult < 0 ) {
LOG_ERR( "UDP Client error: connect: %d\n", errno );
k_sleep( K_FOREVER );
}
LOG_INF( "UDP Client connected correctly" );
// 发送一条 UDP 消息
k_msleep( UDP_CLIENT_WAIT_TO_SEND_MS );
sentBytes = send(    udpClientSocket, udpClientMessage,         sizeof( udpClientMessage ), 0 );
LOG_INF( "UDP Client mode. Sent: %d", sentBytes );
if ( sentBytes < 0 ) {
LOG_ERR( "UDP Client error: send: %d\n", errno );
close( udpClientSocket );
LOG_ERR( "UDP Client error Connection from closed\n" );
}
}
```

以下代码片段展示了一个在 PC 上运行的、实现简单回显回复 UDP 服务器的示例 Python 脚本：

```
import socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
server_address = '192.168.1.86'
server_port = 31337
server = (server_address, server_port)
sock.bind(server)
print("Listening on " + server_address + ":" + str(server_port))
while True:
payload, client_address = sock.recvfrom(1000)
print("data received: ", payload)
print("Echoing data back to " + str(client_address))
sent = sock.sendto(payload, client_address)
```



## 目标板上的 TCP 回显客户端任务

该任务的实现策略与其他任务类似。`TCP_Client()` 函数的详细内容如下所示：

```
void TCP_Client( void ) {
int tcpClientSocket;
struct sockaddr_in serverAddress;
int connectionResult;
uint8_t *pTransmitterBuffer;
int sentBytes;
int missingBytesToSend = sizeof( TCPClientMessage );
// 持续检查，直到 DHCP 为目标板分配 IP 地址
while( !context.connected ){
k_msleep( TCP_CLIENT_SLEEP_TIME_MS );
}
// 服务器 IPv4 地址配置
serverAddress.sin_family = AF_INET;
//serverAddress.sin_port = htons( TCP_CLIENT_PORT );
serverAddress.sin_port = htons( 31337 );
/*      inet_pton( AF_INET, CONFIG_NET_CONFIG_PEER_IPV4_ADDR,
&serverAddress.sin_addr ); */
INET, "192.168.1.86", &serverAddress.sin_addr );
// 创建客户端套接字
tcpClientSocket = socket( serverAddress.sin_family, SOCK_STREAM, IPPROTO_TCP );
if ( tcpClientSocket < 0 )      {
LOG_ERR( "TCP Client error: socket: %d\n", errno );
k_sleep( K_FOREVER );
}
// 连接到 TCP 回显服务器
k_msleep( TCP_CLIENT_WAIT_TO_SEND_MS );
connectionResult = connect ( tcpClientSocket,
( struct sockaddr * )&serverAddress,       sizeof( serverAddress ));
if ( connectionResult < 0 )      {
LOG_ERR( "TCP Client error: connect: %d\n", errno );
k_sleep( K_FOREVER );
}
LOG_INF( "TCP Client connected correctly" );
pTransmitterBuffer = TCPClientMessage;
do {
sentBytes = send(       tcpClientSocket,TCPClientMessage,
sizeof( TCPClientMessage ), 0 );
if ( sentBytes < 0 ) {
LOG_ERR( "TCP Client error: send: %d\n", errno );
close( tcpClientSocket );
LOG_ERR( "TCP Client error Connection closed\n" );
}
LOG_INF( "TCP Client mode. Sent: %d", sentBytes);
pTransmitterBuffer += sentBytes;
missingBytesToSend -= sentBytes;
} while ( missingBytesToSend );
}
```

以下代码片段给出了一个用 Python 编写的 PC 端 TCP 回显服务器示例：

```
import socket
import sys
import string
import random
server_ip_address = '192.168.1.86'
size = 1024
server_port = 31337
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_address = (server_ip_address, server_port)
sock.bind(server_address)
