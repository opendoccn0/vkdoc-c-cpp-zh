# 接收数据片段并在到达时重新发送
while True:
data = connection.recv(size)
if data:
print("data received: ", data)
connection.send(data)
finally:
connection.close()
```

## 测试 BSD 套接字示例

“大爆炸”方法是先启动 PC 端的 UDP 和 TCP 服务器，将应用程序烧录到目标板，然后运行 PC 端的 UDP 和 TCP 客户端，收集从目标板发送到 PC 终端模拟器的日志消息，并记录 PC 端 Python 服务器和客户端输出的消息。

另一种方法是仅启动目标板应用程序中的部分线程（通过修改 `main()` 函数），从而可以逐个测试各个组件。
