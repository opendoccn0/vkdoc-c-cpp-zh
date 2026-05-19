# 第 7 章 函数指针

很多时候，我们会遇到这样的情况：有多个函数执行特定的任务。然后，根据特定情况，我们需要从该组中调用合适的函数。在本章中，我们将了解函数指针如何帮助我们应对这些情况。函数指针是用于指向函数地址的变量。借助函数指针，我们可以发起函数调用。有趣的是，我们可以使用函数指针来实现**迟绑定**，即我们事先不知道要调用哪个特定的函数。

定义函数指针

如第 1 章所述，编译器将代码/文本编译成存储在内存中的实际程序代码。这段代码包含函数及其逻辑。函数指针变量将指向程序在内存中存储的某个位置。

函数指针变量的定义取决于该变量需要指向的函数定义。在其最通用的形式中，定义如下：

*返回类型 (* <变量名) (参数列表);*

示例：

1.  要指向的函数：`int add( int x, int y);`
2.  指向上述函数的函数指针：`int (*addfuncptr)( int x, int y);`
3.  要指向的函数：`int* plus( int x, int y);`
4.  指向上述函数的函数指针：`int* (*plusfuncptr)(int x, int y);`

初始化函数指针

初始化函数指针变量可以通过两种方式完成。

1.  使用“取地址”运算符。
2.  通过隐式赋值。

以下源代码说明了上述两种初始化函数指针的方法。

***源代码.*** Fptr1.c

```
#include <malloc.h>
#include <stdio.h>
void mesg(int num )
{
      printf("Mesg no. %d\n", num);
}
int* add(int x, int y)
{
      int *z = (int*)malloc(sizeof(int));
      *z = 10;
      return z;
}
int main(int argc, char* argv[])
{
      int *t;
      void (*fpmsg)(int);        //函数指针变量，指向函数 "mesg"
      int* (*addfptr)(int, int); //函数指针变量，指向函数 "add"
      addfptr = &add;            //使用"取地址"运算符赋值
      fpmsg = mesg;              //使用隐式方法赋值
      return 0;
}
```

使用函数指针

函数指针用于进行函数调用。具体来说，它们有助于动态选择要调用的函数。让我们看看如何使用函数指针来实现这一点。函数指针可以通过以下方式调用函数。

***源代码***. Fptr2.c

```
#include <malloc.h>
#include <stdio.h>
void mesg(int num )
{
   printf("Mesg no. %d\n", num);
}
int main(int argc, char* argv[])
{
   int *t;
   void (*fpmsg1)(int);  //函数指针变量，指向函数 "mesg"
   void (*fpmsg2)(int);  //函数指针变量，指向函数 "mesg"
   fpmsg1 = mesg;
   fpmsg2 = mesg;
   fpmsg1( 10 );         // 调用函数的隐式方法
   (*)fpmsg2( 20 );      // 调用函数的显式方法
   return 0;
}
fpmsg1( 10 );            // 调用函数的隐式方法
(*)fpmsg2( 20 );         // 调用函数的显式方法
```

上面展示了调用函数的两种方式。

假设我们遇到这样一种情况：需要根据用户的输入在不同的搜索算法函数之间切换。并且，我们实现了以下算法：

```
bool arraysearch(int n);
bool binarysearchtree(int n);
bool Linkedlistsearch(int n);
```

我们可以借助函数指针动态调用这些函数，如下所示：

```
bool search( bool ((*funcptr)(int), int data)
{
   return (*funcptr)(data);
}
```



上面我们创建了一个函数，其中第一个参数是函数指针变量，第二个参数是需要搜索的实际值。根据用户的选择，我们可以传递上述函数对应的地址。

以下是完整的代码示例。

***源代码***。Fptr3.c

```c
bool arraysearch(int data)
{
  // 一些代码
  return true;
}

bool linkedlistsearch(int data)
{
  // 一些代码
  return true;
}

bool binarysearch(int data)
{
  // 一些代码
  return true;
}

bool search( bool (*funcptr)( int ), int data )
{
  return (*funcptr)(data);
}

int main(int argc, char* argv[])
{
  printf("输入选项\n");
  printf("1 数组搜索\n");
  printf("2 链表搜索\n");
  printf("3 二分搜索\n");
  printf("4 退出\n");
  int choice = 0;
  int data;
  while(choice != 4)
  {
    printf("输入\n");
    scanf("%d", &choice);
    printf("要搜索的数据\n");
    scanf("%d", &data);
    if(choice == 1)
    {
       search(arraysearch,data);       // 调用第一个函数
    }
    else if(choice == 2)
    {
       search(linkedlistsearch, data); // 调用第二个函数
    }else if(choice == 3)
    {
       search(binarysearch, data);     // 调用第三个函数
    }
    else if(choice == 4)
          break;
  }
  return 0;
}
```

函数指针调用的汇编细节

在本节中，我们将详细查看汇编代码，展示函数调用是如何进行的，并将其与借助函数指针进行的函数调用进行比较。

直接调用函数

以下是直接调用函数的汇编代码：

```c
int add( int a, int b)
{
   int z = a + b;
   return z;
}

int main(int argc, char* argv[])
{
   int z = add(10,20);
   return 0;
}
```

以下是直接进行函数调用的汇编输出：

```
        push    20                        ; 00000014H
        push    10                        ; 0000000aH
        call    ?add@@YAHHH@Z             ; add
        add     esp, 8
        mov     DWORD PTR _z$[ebp], eax
```

在将所有参数压入栈后，执行汇编指令 `call` 来进行函数调用。上面高亮显示的汇编指令就是函数如何被调用的示例。

通过函数指针间接调用函数

函数调用可以通过函数指针进行。这为你的代码带来了极大的灵活性，因为只需改变指针的值就能改变程序的行为。下面的示例说明了这一概念：

```c
int add( int a, int b)
{
   int z = a + b;
   return z;
}

int main(int argc, char* argv[])
{
   int (*funcptr)(int x, int y) = add;
   funcptr(10,20);
   return 0;
}
```

以下是展示如何通过函数指针进行函数调用的汇编输出：

```
mov     DWORD PTR _funcptr$[ebp], OFFSET ?add@@YAHHH@Z ; add
mov     esi, esp                                          push
20                        ; 00000014H
push    10                        ; 0000000aH
call    DWORD PTR _funcptr$[ebp]
add     esp, 8
cmp     esi, esp                                          call
__RTC_CheckEsp
```

在上面的汇编代码中，第一行高亮显示的汇编指令 `“mov DWORD PTR _funcptr$[ebp], OFFSET ?add@@YAHHH@Z ; add”` 将函数的地址赋值给函数指针。第二行高亮显示的汇编指令 `“ call DWORD PTR _funcptr$[ebp]”` 借助函数指针调用该函数。

函数指针数组

函数指针数组提供了一种借助数组索引在函数之间切换的方法。

定义函数指针数组

定义函数指针数组在本质上有点晦涩难懂。它采用一种通用形式，如下所述。我们可以将函数指针数组用于那些具有相同返回类型，且输入参数数量相等、类型相同的函数。

*<被指向函数的返回类型> (*函数指针变量名[])(被指向函数的输入参数)*

示例：

假设我们有四个函数。

```c
int add(int x, int y);
int sub(int x, int y);
int mul(int x, int y)
int div(int x, int y);
```

现在，我们将定义一个函数指针数组来保存上述函数的地址并进行初始化。

```c
int (* opfunctptr [ ] ) ( int x, int y) = { add, sub, mul, div };
```

现在我们可以根据数组索引来调用函数，如下所示：

```c
opfunctptr[ 0 ] ( 10 , 20 ); // 这会调用函数 add
```

程序员在使用函数指针数组时需要小心，因为在访问数组索引时没有边界检查。如果数组访问越界，控制流可能会跳转到任何地方。

从函数返回函数指针

定义一个返回函数指针的函数是一项繁琐的任务，需要付出相当大的努力。可以通过两种方式实现：一种简单，一种困难。

困难方式

为了让示例更容易理解，我们先做一些假设。

```c
int add(int , int ); // 函数指针将要指向的函数
// 函数返回两个参数值相加后的结果
int (*addfuncptr)(int, int);
 // 函数指针，能够指向上述函数 "int add(int,int)"
```

现在进入困难部分；我们打算定义一个不接受任何输入，但能够返回上述函数指针 `[int (*addfuncpt)(int, int)]` 的函数。

准备函数的框架：

*   **写出函数名**：`funcptrret`
*   **指定函数的输入参数**：`funcptrret(void)`
*   在这种情况下，它不接受任何输入参数。
*   **添加括号和取值运算符**：`(* funcptrret(void))`
*   **添加需要返回的函数指针的输入参数细节**：在这种情况下，`[int (*addfuncptr)( int, int )]` 函数指针接受两个输入参数 (int, int)。

```
    (* funcptrret(void))( int, int )
    ```

*   **添加需要返回的函数指针的返回参数细节**：在这种情况下，`[int (*addfuncptr)(int, int)]` 函数指针返回一个 `int`。

```
    int (* funcptrret(void))(int, int)
    ```

因此，返回函数指针的目标函数声明为 `int (* funcptrret(void))(int, int).`

简单方式

为了让示例更容易理解，我们做类似的假设。

```c
int add(int , int );  // 函数指针将要指向的函数
// 函数返回两个参数值相加后的结果
int (*addfuncptr)(int, int);
 // 函数指针，能够指向上述函数 int add(int,int)
```

准备函数的框架：

*   **需要返回的函数指针的 typedef**：
*   *typedef int (* addfuncptr)(int p1, int p2);*
*   **写出函数名和输入参数**：*funcptrret(void)*
*   在这种情况下，函数不接受任何输入。
*   **为函数添加返回参数**：*addfuncptr* funcptrret(void)
*   我们可以使用上面的 *typedef* 作为返回参数。

因此，返回函数指针的目标函数声明为 ***addfuncptr funcptrret(void)***。

下面的源代码说明了如何从函数中返回一个函数指针。

***源代码。*** Fptr4.c



```
int myadd( int a, int b)
{
    int z = a + b;
    return z;
}
int mysub(int a, int b)
{
    int z = a - b;
    return z;
}
int mymul(int a, int b)
{
    int z = a*b;
    return z;
}
int mydiv(int a, int b)
{
    int z = a/b;
    return z;
}
//函数指针数组，
int (* opfunctptr [ ] ) ( int x, int y) = { myadd, mysub, mymul, mydiv };
typedef int (*calc)(int x, int y );
//返回类型为 int (*calc)(int x, int y ) 的函数指针的函数
calc retmathfunc(int index)
{
    return opfunctptr[index];
}
int main(int argc, char* argv[])
{
    int choice, p1, p2, res;
    int (*calculator)(int x, int y);
    printf("输入 -1 退出\n");
    printf("输入 0 - 加, 1 - 减, 2 - 乘, 3 - 除\n");
    scanf("%d", &choice);
    while( choice != -1)
    {
      calculator = retmathfunc(choice); //返回函数指针
      printf("参数 1\n");
      scanf("%d", &p1);
      printf("参数 2\n");
      scanf("%d", &p2);
      res = calculator(p1, p2);         //调用函数指针
      printf("结果 = %d\n", res);
      printf("输入 0 - 加, 1 - 减, 2 - 乘, 3 - 除\n");
      scanf("%d", &choice);
    }
    return 0;
}
```

Linux 内核中的函数指针用法

在 Linux 中，函数指针最常见的用法出现在设备驱动实现过程中。Linux 为不同类型的硬件维护了标准的数据结构。针对特定的硬件类型，需要调用一些标准函数（如 open、close、read、write 等）。这些函数指针是数据结构的一部分。每个设备驱动程序员在为特定设备编写驱动时，都会实现这些函数。然后，程序员会填充标准数据结构中的函数指针字段，并将这个标准数据结构传递给初始化例程。这些步骤类似于注册函数调用。当数据结构的实例被加载到内存中，并且需要为某个特定设备调用函数时，就可以使用数据结构中的函数指针来为该设备调用这些函数。

下面是一个取自 Linux 内核源码的 `netdevice.h` 头文件示例。该文件位于 `Linux/include/linux/netdevice.h`。它包含了 TCP/IP 层代码所使用的所有重要数据结构和函数。

`netdevice.h` 示例：

```
struct net_device_ops {
int        (*ndo_init)(struct net_device *dev);
void       (*ndo_uninit)(struct net_device *dev);
int        (*ndo_open)(struct net_device *dev);
int        (*ndo_stop)(struct net_device *dev);
netdev_tx_t       (*ndo_start_xmit) (struct sk_buff *skb, struct net_device *dev);
u16        (*ndo_select_queue)(struct net_device *dev, struct sk_buff *skb);
void       (*ndo_change_rx_flags)(struct net_device *dev,  int flags);
void       (*ndo_set_rx_mode)(struct net_device *dev);
int        (*ndo_set_mac_address)(struct net_device *dev,    void *addr);
int        (*ndo_validate_addr)(struct net_device *dev);
int        (*ndo_do_ioctl)(struct net_device *dev,   struct ifreq *ifr, int cmd);
int        (*ndo_set_config)(net_device *dev, struct ifmap *map);
int        (*ndo_change_mtu)(struct net_device *dev,   int new_mtu);
int        (*ndo_neigh_setup)(struct net_device *dev,  struct neigh_parms *);
void       (*ndo_tx_timeout) (struct net_device *dev);
```

上述数据结构是为处理网络设备而定义的。其成员字段是函数指针，需要由为特定设备编写设备驱动程序的程序员来实现。

下面的示例展示了如何用函数指针填充上述结构。此示例来自 Linux 源码中 r8169 驱动：

```
static const struct net_device_ops rtl_netdev_ops = {
        .ndo_open               = rtl_open,
        .ndo_stop               = rtl8169_close,
        .ndo_get_stats64        = rtl8169_get_stats64,
        .ndo_start_xmit         = rtl8169_start_xmit,
        .ndo_tx_timeout         = rtl8169_tx_timeout,
        .ndo_validate_addr      = eth_validate_addr,
        .ndo_change_mtu         = rtl8169_change_mtu,
        .ndo_fix_features       = rtl8169_fix_features,
        .ndo_set_features       = rtl8169_set_features,
        .ndo_set_mac_address    = rtl_set_mac_address,
        .ndo_do_ioctl           = rtl8169_ioctl,
        .ndo_set_rx_mode        = rtl_set_rx_mode,
#ifdef CONFIG_NET_POLL_CONTROLLER
        .ndo_poll_controller    = rtl8169_netpoll,
#endif
};
```

在下面的函数中，`devinitrtl_init_one()` 是设备驱动代码的一部分，它是一个初始化例程。在这个函数中，完成了对结构体 `net_device_ops` 的注册。

```
static int __devinitrtl_init_one(struct pci_dev *pdev, const struct pci_device_id *ent)
{
const struct rtl_cfg_info *cfg = rtl_cfg_infos + ent->driver_data;
const unsigned int region = cfg->region;
struct rtl8169_private *tp;
struct mii_if_info *mii;
struct net_device *dev;
void __iomem *ioaddr;
int chipset, i;
int rc;
if (netif_msg_drv(&debug)) {
printk(KERN_INFO "%s 千兆以太网驱动 %s 已加载\n",
MODULENAME, RTL8169_VERSION);
}
dev = alloc_etherdev(sizeof (*tp));
if (!dev) {
rc = -ENOMEM;
goto out;
}
SET_NETDEV_DEV(dev, &pdev->dev);
dev->netdev_ops =&rtl_netdev_ops;
tp = netdev_priv(dev);
tp->dev = dev;
tp->pci_dev = pdev;
tp->msg_enable = netif_msg_init(debug.msg_enable, R8169_MSG_DEFAULT);
```

上面斜体部分展示了数据结构和函数指针被注册的代码段，这些函数指针之后可以作为回调函数使用。

晦涩函数指针声明的总结

下面展示了许多晦涩的函数指针声明。一个函数可以返回不同的数据类型，也可以返回不同数据类型的指针。对于不同类型的函数，会有相应的函数指针可以用来指向它们。对于下面的每一点，首先给出一个函数示例，然后声明其对应的函数指针。在某些点中，声明会变得更加复杂。

*   函数：`int add(int x, int y);`
*   函数指针：`int (*addfptr)(int x, int y);`
*   函数：`int* add(int x, int y);`
*   函数指针：`int* (*addfptr)(int x, int y);`
*   函数：`int add(int x, int y);`
*   函数指针：`int (*addfptr)(int x, int y);`
*   输入参数为上述函数指针且返回类型为 void 的函数：`void callfunc(int (*addfptr)(int x, int y));`
*   函数：`int add(int x, int y);`
*   函数指针：`int (*addfptr)(int x, int y);`
*   指向返回 int 的函数指针的指针：`int (*(*addfptr))(int x, int y);`
*   函数：`int add(int x, int y);`
*   函数指针：`int (*addfptr)(int x, int y);`
*   输入参数为 void 且返回类型为函数指针的函数：
*   `int (*retfuncptr(void)(int x, int y );`
*   函数：`int* add(int x, int y);`
*   函数指针：`int* (*addfptr)(int x, int y);`
*   输入参数为 void 且返回类型为函数指针的函数：
*   `int* (*retfuncptr(void)(int x, int y);`

总结

在本章中，我们涵盖了编程中最有趣的方面之一。当我们需要在运行时决定调用哪个函数时，函数的动态调用会很有帮助。换句话说，可以将函数指针视为有助于进行所需函数调用的钩子。

