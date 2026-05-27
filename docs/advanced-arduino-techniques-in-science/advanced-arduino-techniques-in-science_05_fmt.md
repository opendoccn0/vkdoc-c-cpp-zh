# 5. 实时数据绘图与可视化

许多实验测量技术依赖于随时间推移监测传感器响应。通常，研究人员关注的是响应的变化；达到最大或最小信号值；或者，在光谱、色谱或电化学伏安法系统中，检查记录迹线的实际形状。

尽管本章的核心是记录传感器响应随时间的变化，但许多信息性数据记录并不一定基于时间，而是可以记录为频率、波长、温度、施加压力或电压等参数的函数。

诸如 `DAQFactory` 之类的监控与数据采集（SCADA）系统已为商业应用进行了严格开发，可在 Windows 操作系统上运行，以满足工业与商业对过程控制的大量需求。诸如 Azeotech `DAQFactory` 和 `Factory Express` 等商业 SCADA 程序能够提供 `x` 对 `y` 的二维绘图功能，或基于时间戳数据采集显示连续迹线。

Arduino 和树莓派以开源形式非正式地发展，以满足教育、实验设计或科学研究中不断变化的需求，这些需求可能需要对专用或通用硬件-软件组合进行快速原型开发。虽然标准化几乎是工业与商业的必需品，但在一个不断变化的“开源”环境中，新颖的技术进步往往胜过遗留兼容性，这使得标准化难以实现或实施。

Arduino 微控制器 IDE 提供 PC 版和树莓派版两种格式。PC 版 Arduino 的串口与 Microsoft Windows 和 `DAQFactory` 程序兼容。树莓派版 Arduino 与 Linux 串口和 Python 编程语言兼容。

本章介绍的 Python 实时数据显示与记录程序收集自各种在线和教科书来源，然后经过专门修改，以显示和记录典型的 Python 派生数据，或通过基于 Linux USB 的串口数据传输协议从连接的 Arduino 微控制器获取的数据。

尽管介绍的几个绘图程序源自先前发表的作品，但本节的主要目的是让使用基于 Linux 的树莓派的研究人员能够开发一个简单的、基于 Python 的自定义绘图工具，以适应手头实验研究的数据。

回顾一下，数据的图形可视化基本上可以采取两种形式：静态显示或动态显示。我们应该能够设想，通过快速显示一系列略有不同的静态图像，可以创建动态显示。

直观上，最小化更新或更改正在显示的单个静态图形图像所需处理时间的关键是，只更改连续静态显示之间不同的数据。为了创建一个响应式的视觉显示来描绘来自传感器的数据流，可以将各个数据点存储在一个数组中，然后依次将这些数组元素定位在用于创建动态输入/传感器响应迹线的屏幕显示中。

正如本书前几章所讨论的，图形显示消耗大量计算资源。复杂的计算系统通常具有独立的图形显示硬件和非常快速的专用软件，这些并非简单的树莓派-Arduino 系统的一部分。

由于可用的计算资源有限，树莓派上的图形显示必须相对简单，并针对手头任务进行优化。基于 Python 的图形条图记录器（SCR）显示的速度实际上比 Arduino 处理数据并通过串口流式传输数据的能力慢几个数量级。

图 5-1 是当连接在 5V 和地之间的 10 kΩ 电位器的轴被转动时，其滑臂电压连接到 Arduino `A0` 模数转换器（ADC）输入所创建记录的屏幕截图。用 Python 编写的记录程序是 Matplotlib 动画示例代码：`strip_chart_demo.py`。该已发布代码旨在模拟示波器类型的响应，经过修改以接受 Arduino 的 ADC 通过串口流式传输的数据。清单 5-1（Arduino）和清单 5-2（树莓派）能够生成图 5-1 所示的记录。（所有代码清单均在本章末尾提供。）

![../images/503606_1_En_5_Chapter/503606_1_En_5_Fig1_HTML.jpg](img/503606_1_En_5_Fig1_HTML.jpg)

**图 5-1** Arduino ADC 输出的 Python 绘图

Matplotlib 程序通过以定时宽度帧显示记录的输入迹线来运行。帧的宽度是可调的，显示的时间单位与记录实际时间之间的相关性必须由实验者确定。

如果实验需要实际的时间基准，则可以使用控制台显示器在显示手头实验的迹线时记录当前时间。如果需要，控制台显示器上的时间戳数据可以存档在 `SD` 卡上。

图 5-2 展示了来自树莓派 Sense HAT 板的温度和压力输出的双迹线显示。清单 5-3 使用 Python 3 编写，基于 P. McWhorter P. Eng.^(¹¹)的教程系列。

![../images/503606_1_En_5_Chapter/503606_1_En_5_Fig2_HTML.jpg](img/503606_1_En_5_Fig2_HTML.jpg)

**图 5-2** Sense HAT 温度和压力传感器的 Python 绘图

介绍的两个基于 Python 的图形显示程序相对易于使用和理解。这两个程序都有完善的文档记录，经过充分测试，并且适用于本书中介绍的不同类型的传感器监测应用。

```
# 实时绘制 SenseHat 板上的温度和压力数据
import numpy  # 导入 numpy 库用于数组操作函数
import matplotlib.pyplot as plt # 导入 matplotlib 库
from drawnow import * # 绘图库的动画功能
from sense_hat import SenseHat  # sense hat 库
import time   # 数据时间戳
#
#
sense = SenseHat()   # 检测板与传感器实例
sense.clear()        # 清除板子
#
#
tempF= []            # 温度数据列表数组
pressure=[]          # 压力数据列表数组
#
plt.ion()            # 调用 matplotlib 交互模式以实时绘制数据
cnt=0                # 初始化绘图窗口宽度计数器
def makeFig(): # 创建用于绘图窗口的函数。
    plt.ylim(15,35)                   # 设置 y 轴最小值和最大值
    plt.title('Sense Hat 数据流实时绘图')    # 绘图标题
    plt.grid(True)               # 打开绘图网格线
    plt.ylabel('温度 (摄氏度)')                            # 设置 y 轴标签
    plt.plot(tempF, 'ro-', label='摄氏度')   # 用红色圆点绘制温度
    plt.legend(loc='upper left')                # 绘制图例
    plt2=plt.twinx()                            # 创建第二个 y 轴
    plt.ylim(950,1050)            # 设置第二个 y 轴的范围 - 根据需要调整数值
    plt2.plot(pressure, 'b^-', label='压力 (毫巴)') # 绘制压力数据
    plt2.set_ylabel('压力 (毫巴)')      # 标记第二个 y 轴
    plt2.ticklabel_format(useOffset=False)    # 强制 matplotlib 不要自动缩放 y 轴
    plt2.legend(loc='upper right')            # 绘制图例
while True:
    localtime = time.asctime(time.localtime(time.time())) # 测量时间
    pressSH = sense.get_pressure()    # 采集压力数据
    press = round(pressSH,(2))        # 将小数四舍五入到合理值
#
    temperature = sense.get_temperature()
    temp = round(temperature,(2))
    print("时间 = ", localtime, "压力 = ", press, "温度 = ", temp) # 带时间戳的数据日志或记录
    tempF.append(temp)           # 通过追加温度读数构建 tempF 数组
    pressure.append(press)       # 通过追加压力读数构建 pressure 数组
    drawnow(makeFig)             # 调用 drawnow 更新实时图表
    plt.pause(.000001)           # 短暂暂停。对于防止 drawnow 崩溃很重要
    cnt=cnt+1                # 增加窗口宽度计数器
    if(cnt>50):              # 当点数达到 50 或更多时，从数组中删除第一个点
        tempF.pop(0)         # 这样我们只能看到最近的 50 个数据点
        pressure.pop(0)
```

**列表 5-3** 用于存档的 Sense HAT 温度和压力数据绘图与控制台显示

```
# RPi Python 对 Arduino 输出的条带图记录器
# 通过串口对 Arduino 输出的串行数据进行 SCR 绘图
# Arduino 串行输出必须仅为数值，并以足够慢的速率传输
# 以便 SCR 程序进行绘图。即，延迟 > 250 毫秒
import matplotlib
import numpy as np
from matplotlib.lines import Line2D
import matplotlib.pyplot as plt
import matplotlib.animation as animation
import time
import serial
#
#
#
class Scope:
    def __init__(self, ax, maxt=40, dt=0.02):
        """maxt 显示的时间宽度"""
        self.ax = ax
        self.dt = dt
        self.maxt = maxt
        self.tdata = [0]
        self.ydata = [0]
        self.line = Line2D(self.tdata, self.ydata)
        self.ax.add_line(self.line)
        self.ax.set_ylim(0, 1023)  # y 轴刻度
        self.ax.set_xlim(0, self.maxt)
    def update(self, y):
        lastt = self.tdata[-1]
        if lastt > self.tdata[0] + self.maxt: # 重置数组
            self.tdata = [self.tdata[-1]]
            self.ydata = [self.ydata[-1]]
            self.ax.set_xlim(self.tdata[0], self.tdata[0] + self.maxt)
            self.ax.figure.canvas.draw()
        t = self.tdata[-1] + self.dt
        self.tdata.append(t)
        self.ydata.append(y)
        self.line.set_data(self.tdata, self.ydata)
        return self.line,
#
ser = serial.Serial("/dev/ttyACM0", 9600)
#
def rd_data():
    while True:
        inPutln = ser.readline()
        print("inPutln = ", inPutln)
        nbr_dgts = len(inPutln)
        if (nbr_dgts > 6 or nbr_dgts < 3): # 跳过噪声或损坏的数据
            continue
        if (nbr_dgts == 3):     # 只有 1 位数字
            line = int(str(inPutln)[slice(2,3)])
        if (nbr_dgts == 4):     # 有 2 位数字
            line = int(str(inPutln)[slice(2,4)])
        if (nbr_dgts == 5):     # 有 3 位数字
            line = int(str(inPutln)[slice(2,5)])
        if (nbr_dgts == 6):     # 有 4 位数字
            line = int(str(inPutln)[slice(2,6)]) # 将 Arduino 串行输出流
            # 转换为 Python 字符串，解析出数字符号并转换为数值
        print(line)
        yield (line)
fig = plt.figure()
fig.suptitle("科学家的助手", fontsize = 12)
ax = fig.add_subplot(111)
ax.set_xlabel("时间")
ax.set_ylabel("模数转换器输出计数值")
scope = Scope(ax)
# 使用 rd_data() 作为生成器，为更新函数提供数据，Arduino ADC
# 值由绘图代码在大约 20 分钟的时间窗口内读取，用于
# 动画屏幕显示。软件开销限制了显示的响应速度。
ani = animation.FuncAnimation(fig, scope.update, rd_data, interval=50,
                              blit=False)
plt.show()
```

**列表 5-2** 用于串口数据绘图的、具有可变宽度数字逻辑的 Python 窗口化条带图记录器

```
/*
AnalogReadSerial
读取引脚 0 上的模拟输入，并将结果打印到串行监视器。
将电位器的中心引脚连接到 A0 引脚，外部引脚连接到 +5V 和 GND。
*/
// 按下复位时，设置程序运行一次：
void setup() {
  // 以 9600 比特每秒的速率初始化串行通信：
  Serial.begin(9600);
}
// 循环程序会反复运行，永不停歇：
void loop() {
  // 读取模拟引脚 0 上的输入：
  int sensorValue = analogRead(A0);
  // 打印读取到的值：
  Serial.println(sensorValue);
  delay(500);      // 读取之间延迟以保持稳定性
}
```

**列表 5-1** 用于将 0–1023 ADC 值传输到串口的 Arduino 代码

## 总结

- 实验数据中的信息可以包含在实验产生的实际数值中、包含在将数值作为时间函数绘制的轨迹中，或者包含在数据的二维 `x`–`y` 图的形状中。
- 本文介绍了一个或两个传感器数据流作为时间函数绘图的程序，并描述了它们的局限性。
- 第 6 章描述了频率的概念，并介绍了测量决定频率的周期的方法和简单设备。

脚注 1