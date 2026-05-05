# 11. 命令行参数

还有另一种 `main` 函数签名，允许我们处理命令行参数。这些参数是我们可以在命令行中传递给可执行文件的参数。例如：

```
myexe param1 param2
```

这里，`myexe` 是我们的可执行文件名，而 `param1` 和 `param2` 是我们传入的任意参数。允许我们解析这些参数的 `main` 函数具有以下签名：

```
int main(int argc, char *argv[])
```

`argc` 是我们传递给可执行文件的命令行参数数量。`argv` 是指向表示这些参数的字符串数组的指针。如果我们没有向可执行文件传递任何参数，`argc` 为 `1`。字符串数组的第一个元素 `argv[0]` 是我们的可执行文件名。假设我们像前面的例子那样向可执行文件传递了两个参数。在这种情况下，`argc` 等于 `3`，因为总共有三个参数：一个表示可执行文件名，另外两个是我们显式传入的 `param1` 和 `param2`。此时，`argv[1]` 等于 `param1`，`argv[2]` 等于 `param2`。例如：

```
#include 
int main(int argc, char *argv[])
{
printf("命令行参数是：\n");
for (int i = 0; i < argc; i++)
{
printf("%s\n", argv[i]);
}
}
```

如果我们用 `./a.out param1 param2` 调用可执行文件，输出将是：

```
命令行参数是：
./a.out
param1
param2
```

