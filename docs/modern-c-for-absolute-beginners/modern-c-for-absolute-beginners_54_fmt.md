# 时间和日期

`<time.h>` 头文件声明了一些函数，使我们能够处理日期和时间。本章将解释如何获取和格式化当前时间和日期。

`time` 函数在 `<time.h>` 头文件中声明，并以 `time_t` 类型的对象形式返回当前日期时间（自纪元以来的日期时间）。该函数具有以下签名：

```c
time_t time(time_t *arg);
```

`time_t` 类型是一种能够存储时间的类型。当 `arg` 为 `NULL` 时，`time` 函数可以返回日历时间：

```c
#include <stdio.h>
#include <time.h>

int main(void)
{
    time_t mytime = time(NULL);
    printf("已将当前时间获取到 mytime 变量中。\n");
    return 0;
}
```

或者将其存储在 `arg` 指向的对象中：

```c
#include <stdio.h>
#include <time.h>

int main(void)
{
    time_t mytime;
    time(&mytime);
    printf("已将当前时间获取到 mytime 变量中。\n");
    return 0;
}
```

获取和格式化时间涉及几个步骤：
- 使用 `time` 函数获取当前日期时间。
- 使用 `localtime` 或 `gmtime` 将获取的日期时间存储/转换为 `tm` 结构体。
- 使用 `strftime` 格式化获取的时间。

以下示例使用 `localtime` 函数获取日期时间并将其存储到 `tm` 结构体中：

```c
#include <stdio.h>
#include <time.h>

int main(void)
{
    time_t mytime = time(NULL);
    struct tm *now;
    now = localtime(&mytime);
    printf("已获取并存储当前时间。\n");
    return 0;
}
```

`localtime` 函数将获取的本地时间转换为 `tm` 日历时间。`tm` 结构体保存日历日期和时间。`tm` 结构体具有以下预定义的 `int` 类型成员字段：
- `tm_sec` – 秒，范围 0 到 60
- `tm_min` – 分，范围 0 到 59
- `tm_hour` – 时，范围 0 到 23
- `tm_mday` – 日，范围 1 到 31
- `tm_mon` – 月，范围 0 到 11
- `tm_year` – 自 1900 年以来的年数
- `tm_wday` – 自星期日以来的天数，范围 0 到 6
- `tm_yday` – 自 1 月 1 日以来的天数，范围 0 到 365
- `tm_isdst` – 夏令时值，正数表示生效，零表示未生效

最后要做的是使用 `strftime` 函数和适当的格式说明符将 `tm` 时间转换为字符串：

```c
#include <stdio.h>
#include <time.h>

int main(void)
{
    time_t mytime = time(NULL);
    struct tm *nowtm;
    char str[70];
    nowtm = localtime(&mytime);
    strftime(str, sizeof str, "%T", nowtm);
    printf("当前时间为: %s\n", str);
    return 0;
}
```

输出：

```
当前时间为: 23:02:10
```

`strftime` 函数根据所使用的格式说明符，将存储在 `tm` 结构体中的日历日期/时间转换为字符串。这里我们使用了 `%T` 格式说明符，它等同于 `%H:%M:%S` 格式。

要仅将获取的日期/时间格式化为日期，我们可以使用 `%D` 格式说明符。示例：

```c
#include <stdio.h>
#include <time.h>

int main(void)
{
    time_t mytime = time(NULL);
    struct tm *nowtm;
    char str[70];
    nowtm = localtime(&mytime);
    strftime(str, sizeof str, "%D", nowtm);
    printf("当前日期为: %s\n", str);
    return 0;
}
```

输出：

```
当前日期为: 11/26/23
```

此示例在 `strftime` 函数内部使用 `%D` 格式说明符，仅输出获取的日期时间中的日期部分。`%D` 格式说明符等同于 `%m/%d/%y` 格式。

当我们填充 `tm` 结构体后，可以访问其各个字段。例如，如果我们需要访问并将分钟和秒显示为整数，我们可以这样写：

```c
#include <stdio.h>
#include <time.h>

int main(void)
{
    time_t mytime = time(NULL);
    struct tm *nowtm;
    nowtm = localtime(&mytime);
    printf("分钟和秒为: %d:%d\n", nowtm->tm_min, nowtm->tm_sec);
    return 0;
}
```

输出：

```
分钟和秒为: 42:12
```

在此示例中，我们没有使用 `strftime` 函数将获取的日期时间转换为字符串。我们直接使用了 `tm` 结构体中表示分钟和秒的字段（称为 `tm_min` 和 `tm_sec`），并使用 `printf` 函数将它们打印出来。