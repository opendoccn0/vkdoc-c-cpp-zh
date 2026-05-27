# 2. 开发一个简化的 Python 监控与数据采集系统

监控与数据采集（SCADA）软件已应用多年，最初在大型计算机上运行，用于管理水电站、水处理设施和污水处理厂等远程设施。电子技术的进步使大型计算机系统缩小到笔记本电脑的尺寸，面向对象编程软件的进步，以及化学工程中的“单元操作”概念，现在使得单个实验人员能够创建非常小型的专用 SCADA 系统，用于与桌面或实验台上的设备进行交互，在实验室之间，甚至是在实验室与移动的、远程的“现场”实验装置之间进行交互。

本章旨在介绍使用开源系统进行实验监控与控制的通用概念。正如本书引言所述，研究人员需要充分熟悉编程和电子学的概念，以便能够将此处描述的代码序列和电路图改编成可在其研究工作中使用的软硬件组合上运行的系统。

开源且免费提供的软件，如 Python 及其内置的 Tkinter 图形用户界面（GUI），与 Arduino 和 Raspberry Pi 系统等廉价硬件相结合，使得实验人员能够以极低的成本（以美元或几十美元计，而非数千美元）为其实验装置组装定制的 GUI 控制系统。互联网功能使研究人员能够在本地和远程地点开展工作。

使用开源系统的一个显著问题是保持“最新”或“与时俱进”。众多开发者正在为硬件和软件数据采集开发更新更好的方法，其计算能力也在不断提升。选择使用开源系统的实验人员必须随时了解所使用系统的最新稳定版本。开源软件和硬件系统会随时间变化，在撰写本文时，Python 已更新至 3.6 版本，Python 的 Tkinter 为 8.5 版本，Arduino 为 1.8.13 版本，而 Raspberry Pi 主板也已从最初的版本发展到第四版。

以下六个 Python 程序示例是在两个 Raspberry Pi（RPi）版本的实现过程中开发的。这些程序是 Python–Tkinter–Arduino 系统的工作示例，能够执行数字数据显示、组件激活、组件选择、组件调整以及从 Model B Raspberry Pi 上的 GUI 进行实时模拟数据记录等所需功能。

在着手使用 Raspberry Pi 开发实验或过程控制系统之前，研究人员必须意识到，Pi 是一个运行在非常廉价的计算设备上的 Linux 系统，没有图形芯片、数学协处理器或大量内存来大幅提升系统性能。

Arduino 与 RPi 之间非常简单的 USB 电缆串行接口极大地增强了实验人员的控制能力和测量范围。脉冲宽度调制、模数转换（ADC）以及来自 Arduino 强大的基于 C 语言的集成开发环境（IDE）编程辅助工具的强大计算能力，都可以从微控制器中轻松获得。尽管 GUI 显示对可用计算资源提出了很高的要求，并且需要更简单、更实用的界面，但高速微控制器可以在将处理后的数据发送到 RPi 进行显示之前，执行诸如时间平均等大量的数字信号处理。

由于本书核心概念的提出和初步开发早于 Raspberry Pi、Arduino 和 Python，因此当实验研究人员回顾本章项目时，它们可能也会落后于当前技术。然而，后续页面中指定的初始代码和硬件是可复现的。这些代码是在不同的计算平台上开发的，但最终版本均在配备 NOOBs 2.1.0 操作系统（存储于 8 GB SD 卡上）的 RPi Model B 上进行了测试和调试。支持的微控制器是 Arduino Uno 或 Revision 3 主板。

为了给那些开发自己 SCADA 系统的人提供一些帮助，本章提供了一系列共六个程序，涵盖了调用一个可工作的实验控制系统所需的主要单元操作。RPi 程序用 Python 编写，Arduino 微控制器提供用于显示的信号。微控制器程序以尽可能简单的形式呈现，并且不包含任何显著的降噪处理，这可以通过对微控制器进行更多编程来实现。

如前所述，在使用 Python 语言、RPi 或 Arduino 组件之前，请获取 RPi 操作系统的最新更新和升级。Python 语言是开源的，并在众多在线教程和参考书籍中有详尽的文档说明。Python 程序应在用于控制手头实验的计算系统上开发。已发现一些在 Microsoft 或 Apple 系统上开发的 Python–Tkinter–Arduino 程序与 RPi 系统不兼容。RPi 操作系统旨在方便下载所需的支持软件包，例如数值计算包 Numpy、绘图库 Matplotlib、科学计算包 SciPy 以及其他专用库（如名为 serial 的串口通信库），建议实验人员使用它们。许多为 RPi 开发的 Python–Tkinter GUI 屏幕无法在基于 Microsoft 或 Apple 的操作系统上运行。

本章包含以下示例性单元操作：

*   基本的 Tkinter 显示框架
*   自动更新的数值输入屏幕显示
*   屏幕控制的开关按钮
*   用于功率控制或微调的鼠标激活屏幕滑块
*   从一组选项中进行单选按钮独占选择
*   图形数据显示：实时带状图记录器

## 程序 1：显示框架

清单 2-1 中的代码创建了一个非常简单的显示框架。

```
# Arduino Advanced Techniques SCADA GUI Development with Python and Tkinter
#
import tkinter
mw = tkinter.Tk()
mw.option_add("font",("Arial", 15, "normal"))
mw.title("Arduino Advanced Techniques")
mw.iconname("Advanced Arduino Techniques")
mw.geometry("320x240+325+200")
lab1 = tkinter.Label(mw, text="Data to Display!",background="white",foreground="red", font="Arial 20")
lab1.pack()
mw.mainloop()
```

清单 2-1 的输出如图 2-1 所示。在屏幕上，可以通过向外或向内拖动图像框架的角来改变显示尺寸。最小化、最大化和删除按钮均功能正常，而图像本身可以通过将光标置于“Arduino Advanced Techniques”标题右侧框架的空白区域并按下鼠标左键这一常用技术，“拖拽”到方便的屏幕位置（所有 Tkinter 练习均在 RPi Pixel OS 上开发完成）。

在图 2-1 所示的基于 Tkinter 的简单窗口中，基本的外框架和功能性的可调整显示区域均由前六行代码创建。三行代码定义了一个标签及其大小、背景颜色、文本内容和显示字体，并将其绘制到显示窗口中。

图 2-1 中显示“Data to Display!”文本的标签显示参数均由代码固定，不会随着小显示窗口外框架的变化而改变。虽然在此静态演示中未使用，但最后一行在 `mw` 窗口显示上实现了 `mainloop()` 函数，并自动扫描窗口显示区域的屏幕，以检测鼠标光标活动，或者如果已编程，则检测键盘活动。有关 `mainloop()` 函数的详细细节，请参阅 Tkinter 文档。

![../images/503606_1_En_2_Chapter/503606_1_En_2_Fig1_HTML.jpg](img/503606_1_En_2_Fig1_HTML.jpg)

图 2-1

一个静态子窗口显示

## 程序 2：实时显示变化数据

在图 2-1 的示例中，一个简单的标签显示了编码到 Tkinter `label` 方法的 `text=` 选项中的静态文本。通过用特殊的 Tkinter 变量（参见 Tkinter 文档）替换“Data to Display!”文本消息，该标签可以显示变量的实际值。通过将变量的值设置为到达串行端口的输入数据流的值，该标签可以提供传入数据的“实时”显示。然后，由 Arduino 板监控的模拟传感器输出可以流式传输到串行端口，以便在 RPi 显示器上收集和显示。借助 Python 程序，到达串行端口的数据可以被处理成与基于 Tkinter 的 GUI 中的实时显示兼容的格式。

通过 USB 串行连接监控来自远程传感器的输出信号，并连接到运行 Python、Tkinter、GUI 显示窗口的主机，需要形成一个协调的数据传输和显示过程。就相对速度而言，GUI 显示具有较大的软件开销，因此对变化的实验数据响应相对较慢。一种易于实现的单向数据流系统协调方法是调整从数据流源到 GUI 显示的传输速率，以便视觉显示以其正常速率运行，并且传输的数据能够正确显示。数据传输速率必须足够慢，以免 GUI 的大量资源消耗导致无法显示或扭曲传入数据。在图 2-2 的视觉数字显示中，显示响应速度足够快，以至于手动转动电位器轴几乎可以立即在屏幕显示中观察到的数值上体现出来。Arduino–RPi 主机显示上的时序通常最好通过实验进行调整。

在清单 2-2 和 2-3 提供的代码中，程序 1 的基本显示窗口已被修改，以包含标识数据流来源的静态标准标签，以及另一个显示跟随 Arduino ADC 值变化的 Tkinter 变量内容的标签。Tkinter 标签被设计为接受四种已定义的 Tkinter 变量类型之一，以提供跟踪原始变量值变化的标签读数。通过以几分之一秒的间隔读取端口上的数据，可以实现到达端口值的几乎连续显示。

```
/*
AnalogRead and Calculation of 100 KΩ wiper voltage output from 5 volts input.
Reads an analog input on pin 0, prints the result to the serial monitor.
Attach the center pin of a potentiometer to pin A0, and the outside pins to +5V and ground.
Pgm calcs wiperVoltage and sequentially sends int ADC (analog-to-digital converter) value and 3 decimal place value for the wiper voltage.
*/
// the setup routine runs once
void setup() {
// initialize serial communication at 9600 bits per second:
Serial.begin(9600);
}
// the loop routine:
void loop() {
// read the input on analog pin 0:
int sensorValue = analogRead(A0);
float wiperVoltage = float(sensorValue * 5) / 1023; // NB double float req'd
// print out sequentially the ADC and wiper voltage:
Serial.print(sensorValue);
Serial.println(wiperVoltage, 3); // NB 3 decimals
delay(250);        // delay in between sensor reads for stability
}
```

清单 2-3 用于读取数据并将值写入串行端口的 Arduino 代码

```
import serial
from tkinter import *
from time import sleep
#
ser = serial.Serial('/dev/ttyACM0')
ser.baudrate = 9600
#
def update():  # 一个普通的 Python 函数定义
    while 1:      # 主程序循环
        reading.set(ser.readline()) # 读取串口数据并设置到 "readings" 这个 tkinter 字符串变量中
        data_strng = ser.readline() # 用于检查和转换的串口数据字符串
        print(data_strng)             # 控制台显示
        print(len(data_strng))      # 确定字符串长度，用于切片操作
        if len(data_strng) == 10:   # 限制转换代码的位数
            adcVal = int(data_strng[0:3])  # 提取整数 ADC 值
            print("ADC value = ", adcVal)  # 仅显示三位数的 ADC 值
            root.update()
        sleep(0.125)  # 实时显示的时间值
#
root=Tk()                                  # tkinter 窗口
reading = StringVar()                      # 用于在标签中显示的 tkinter 字符串值
w = Label(root, text="Serial Port String") # 静态文本标签
w.pack()                                # 将标签放置在窗口中
w = Label(root, textvariable = reading)    # 将标签内容与串口数据字符串关联
w.pack()                             # 将标签放置在窗口中
root.after(1,update)                 # tkinter 定时函数
root.mainloop()                      # 窗口循环
```

代码清单 2-2 用于实时数据显示的 Python Tkinter GUI 代码

显示数据的小窗口被称为 `控件`，为了简化 GUI 创建代码的复杂度，这里使用了各个标签窗口的默认属性。实际上有大量的标签选项可用于改变控件显示的外观，并且如前所述，最小化、最大化和关闭控件功能都是激活的，同时控件的光标拖拽调整大小功能也处于激活状态。

在图 2-2 中，图 2-4 的控件显示已被放大，以便更清晰地显示静态文本标签和相应的 Tkinter 字符串变量显示。当连接到 Arduino ADC 的电位器轴旋转时，静态文本标识符下方的字符串会几乎实时地发生变化。

![../images/503606_1_En_2_Chapter/503606_1_En_2_Fig2_HTML.jpg](img/503606_1_En_2_Fig2_HTML.jpg)

图 2-2

一个实时数据显示控件

图 2-3 和图 2-4 分别展示了 Arduino 输出数据流以“原始接收”字符串格式显示的图形控件，以及 Python 控制台显示。Tkinter 是一个 GUI 创建包，虽然显示通过串口传输的字符串的能力有限，但在大多数情况下，这很可能就是使用传入数据流所需的全部功能。如果字符流仅用于视觉显示，则可以将其配置为以系统操作员所需的特定格式进行显示。然而，如果串口字符流要用于数学函数或控制操作，则必须将字符串转换为整数或浮点数。将字符串解析并转换为数值的最佳方法是使用 Python 代码。

![../images/503606_1_En_2_Chapter/503606_1_En_2_Fig4_HTML.jpg](img/503606_1_En_2_Fig4_HTML.jpg)

图 2-4

实时数据显示从低位到高位宽度的转换

![../images/503606_1_En_2_Chapter/503606_1_En_2_Fig3_HTML.jpg](img/503606_1_En_2_Fig3_HTML.jpg)

图 2-3

实时数据显示从高位到低位宽度的转换

在这两幅图中，右侧较小的 Tkinter 窗口包含一个文本标签，用于命名正在显示的数据，静态文本下方是一个数值字符串。该字符串由 Arduino 程序生成，该程序将微处理器中的整数 ADC 计数值和实际计算出的浮点滑动端电压以连续流的形式发送到串口。Python 代码接收该流作为一个字符串，当电位器旋转到任一极端位置时，该字符串的长度可在六到九个单位之间变化。图 2-3 和图 2-4 中的控制台输出记录捕捉到了电压从 1023 ADC 计数值和 5.000V 电平，过渡到最常见的中间范围三位数值，然后过渡到电位器设置低端极限处的 0 ADC 计数值和 0.000V 的过程。检查 Python 代码可以发现，在这个简单的演示中，字符串到整数的转换在代码中固定为十位数字；这远大于电位器轴旋转期间最可能出现的中间范围三位数值。在 100 到 999 ADC 计数值范围内的轴位置会触发切片逻辑代码，该代码仅提取三位数的 ADC 值，并将字符串字符转换为整数，显示在控制台上。

为了帮助程序员设置切片函数，实际要解析的字符流会与 `len()` 函数值一起显示，该值指示 Python 代码如何对字符进行计数。请注意，如图 2-2 所示，据报告到达端口的字符串是 4872.380，Python 代码将其报告为 `b'4872.380\r\n'`，而该字符串的计数字符长度为十。在创建切片函数时，程序员可以看到 Python 的 `len()` 函数将 `b'` 和 `\r\n'` 计为单个字符。

这里需要指出一个注意事项，并且稍后会再次提及，这涉及到 Arduino 的模数转换器 (ADC) 流出的数据的性质。在电位器旋转的任一极端位置，数据流可能从一个数字变化到四个数字，因此接收该流的 Python 代码必须能够通过多个切片函数来适应串行数据流大小的变化，以覆盖预期的宽度范围。

尽管 Python 软件产生了较大的开销，但 RPi 的速度使得图形显示能够跟上实验者转动电位器轴的速度，而没有任何明显的延迟。

## 程序 3：通过按钮显示激活实验设备

要创建一个功能性的单元操作，例如激活连接到 `Arduino` 微控制器板的 `LED`，需要遵循一个更复杂的过程。

创建一个显示屏按钮，当通过鼠标点击或键盘输入按下时，能启动所需的远程操作，这需要实现“事件驱动编程”。事件驱动系统需要两个程序：第一个程序创建一个 `RPi` 屏幕，显示一个被监控激活的按钮；第二个程序驻留在远程设备上，监控串行通信流，以获取来自按钮显示监控程序的指令。在这个简单的演示中，我们的屏幕按钮将激活已安装在远程 `Arduino` 微控制器板上的 `LED`。

`Tkinter` 事件驱动的“对象”，例如按钮和复选框，使用一个内部循环来扫描与屏幕显示中该对象相关的可能操作。用鼠标按钮“按下”按钮图像会被图像对象的扫描循环软件代码捕获，并启动一个操作，该操作可以包括向 `Arduino` 发送串行命令，进而接通 `LED` 的电源。在当前练习中，事件驱动编程由用户激活屏幕图像启动，该图像进而调用主机与 `Arduino` 微控制器板之间的 `USB` 串行通信系统。由于显示软件和 `Arduino` 微控制器都是由循环软件代码激活的，因此我们需要协调事件驱动系统。

要开始组装按钮激活的 `Arduino-LED` 系统，使用 `Python-Tkinter` 代码（清单 2-4 和 2-5）创建图 2-5 中的屏幕。

![../images/503606_1_En_2_Chapter/503606_1_En_2_Fig5_HTML.jpg](img/503606_1_En_2_Fig5_HTML.jpg)

**图 2-5** 一个简单的开/关双按钮控制面板

```
//Arduino monitors serial port for Python command code
//
char serialreader = ' '; // variable to hold data from serial port
//
void setup(){
// open serial connection
Serial.begin(9600); // bps rate
pinMode(13, OUTPUT); // on board led
Serial.write("1"); //acknowledge readiness
}
void loop() {
// assign data sent over serial port to serialreader variable
while (Serial.available() > 0){
serialreader = Serial.read();
}
// turn Led on/off if y/n transmitted
if (serialreader == 'y') {
digitalWrite(13, HIGH); //led on
Serial.print("Led on\n");//confirm activation
serialreader = ' '; // clear contents
}
else if (serialreader == 'n') {
digitalWrite(13, LOW); // led off
Serial.print("led off\n");
serialreader = ' ';
}
}
```
清单 2-5 用于响应 Python GUI 按钮激活的 Arduino 草图

```
# Event handlers join a widget to a type of event and a desired
# resulting action. Command is the method used to detect mouse ""
# events (clicks on the left mouse button) When a button is left clicked with
# mouse, the self.buttonClick() method is invoked to initiate a serial
# transmission of a signal to activate an Arduino action that controls
# an LED.
#
import tkinter      #lowercase t for current python installation
import serial
from time import *
#
#open the COM port in use
ser = serial.Serial("/dev/ttyACM0", 9600)
#
# define the myWindow class
class myWindow:
def __init__(self):
self.mw = tkinter.Tk()
self.mw.title("Arduino Advanced Techniques")
self.mw.option_add("*font",("Arial", 15, "normal"))
self.mw.geometry("+250+200")
# GUI function title
self.lab_1 = tkinter.Label(self.mw, text = "Python Tkinter Control of Arduino LED")
self.lab_1.pack()
#
# add two buttons to the ui
self.btn_on = tkinter.Button(self.mw, text = "LED On", command = self.btnOnClick)
self.btn_on.pack()
self.btn_off = tkinter.Button(self.mw, text = "LED Off", command = self.btnOffClick)
self.btn_off.pack()
#
#
self.mw.mainloop()
#
def btnOnClick(self):
ser.write('y'.encode())
sleep(1)
#
def btnOffClick(self):
ser.write('n'.encode())
sleep(1)
#
if __name__ == "__main__":
app = myWindow()
```
清单 2-4 用于远程 Arduino LED 按钮控制的 Python Tkinter GUI

这个相对简单的屏幕 `GUI` 没有用于确认 `LED` 照明激活的指示器，因为该练习假设 `Arduino` 板在用户的视野范围内。然而，如果被控制的设备是远程且不可见的，研究人员可能希望远程单元发回确认信息，表明 `LED` 或实验操作确实已通电，方法是让远程设备的代码向发起 `GUI` 发回一条消息，以显示某种形式的消息标签或背景颜色变化，来指示 `LED` 已通电。或者，也可以将从远程设备光输出中得出的光电信号返回给本地 `GUI`，该信号既能确认电源供电，也能确认光源功能正常。

### 程序 4：滑动条实现

清单 2-6 和 2-7 是实现程序 4 所需的一对代码，该程序演示了屏幕组件上滑动条选择功能的使用，可用于模拟模拟式控制（图 2-6）。通过沿滑块图像的“槽”拖动刻度位置指示矩形，可以实现对输出信号的粗略控制。将鼠标光标置于矩形索引位置指示器上方或下方的槽上并单击鼠标按钮，可以实现对移动的精细控制。当鼠标光标位于刻度末端与指示器之间的槽上时，每次单击鼠标按钮都会将索引指示器向该端刻度移动一个单位。

在此示例中，滑块输出会改变写入 `Arduino` 微控制器脉宽调制引脚的“模拟”值。在 `Arduino` 的 `PWM` 引脚上，安装了一个限流电阻和一个 `LED`，因此滑块的变化可以看作是 `LED` 照明强度的调暗。除了硬件与软件的交互之外，这个特定系统还展示了 `PWM` 技术的一个优势。如果我们的硬件-软件控制系统指示 `Arduino` 向输出引脚施加正常的模拟电压，从 0 伏到大约 1.5 伏，`LED` 将不亮，因为施加的电压低于器件的“开启值”。然而，`PWM` 技术会向二极管施加完整的 5 伏电压（因此需要 220 欧姆的限流电阻），并且二极管在定时周期内以全功率点亮。通过调整占空比，照明强度可以从无到全照明强度平滑变化，从而绕过了 `LED` 的二极管最小开启电压特性。

![../images/503606_1_En_2_Chapter/503606_1_En_2_Fig6_HTML.jpg](img/503606_1_En_2_Fig6_HTML.jpg)

**图 2-6** 一个功率控制滑动条（“滑块”）

```
// Tkinter Slider -- Arduino Dimmer Code
// An integer from 1 to 255 is used to control the brightness of an LED.
// the integer is created in a Tkinter GUI with a "slider scale." Python
// serial code sends an ASCII-coded value between 1 and 255 that constitutes
// the brightness value
const int ledPin = 9;  // the pin with the LED
int brightness = 0;
void setup()
{
// initialize the serial communication:
Serial.begin(9600);
// initialize the ledPin as an output:
pinMode(ledPin, OUTPUT);
}
void loop() {
//check for serial data
if (Serial.available() > 0)  // check to see if at least one character is available
{
brightness = (int) Serial.read();
analogWrite(ledPin, brightness);
}
}
```
清单 2-7 用于响应 Python Tkinter 滑块 GUI 位置控制 LED 亮度的 Arduino 草图代码

```
# A Sliding-Scale Serial Connection for Power Control.
# A tkinter sliding-scale screen widget is used to provide a continuously
# adjustable serial signal that controls pulse-width variation of a 5 volt
# power signal, applied by an Arduino board to a current-limited LED.
# Sliding the scale tab up or down increases or decreases diode luminosity.
#
import serial
import tkinter as tk
root = tk.Tk()
root.title("Arduino Advanced Techniques")
ser = serial.Serial("/dev/ttyACM0", 9600)
def send(val):
value = chr(int(val))
ser.write(value.encode())
brightness = tk.Scale(root, label="LED Brightness", from_=255, to=0,
length=400, tickinterval=32, command=send)
brightness.grid(padx=20, pady=20)
tk.mainloop()
```
清单 2-6 用于实现模拟滑块控制的 Python Tkinter GUI 代码

## 程序 5：单选按钮控件

GUI 单选按钮的功能与众多消费类娱乐电子产品和电器中使用的按钮相同。按下单个按钮可从可用选项中选择一个选项。程序 5 通过清单 2-8 和 2-9 实现。

在此创建的示例中，图 2-7 中的 Tkinter 面板已通过鼠标点击激活，以选择第三个可用选项，因此连接到 Arduino 微控制器板的五个 LED 灯排中的第三个（即中间）LED 被点亮。

![../images/503606_1_En_2_Chapter/503606_1_En_2_Fig7_HTML.jpg](img/503606_1_En_2_Fig7_HTML.jpg)

图 2-7
一个单选按钮选择面板

### 清单 2-8：用于单选按钮选择面板显示的 Python Tkinter GUI

```python
# Radio button Exclusive Selection of One Option from a Group
# A GUI is created with the Python Tkinter module that contains five labeled
# radio buttons and a display label. Clicking on an empty button ring causes
# the solid center of the button to appear, the display label to indicate the
# identity or number of the button depressed, and serially transmits the number
# of the keyed button to, in this example, an Arduino board with 5 LEDs.
# The logic creating the selection exclusivity is easily implemented with the
# Arduino code.
#
from tkinter import *
import serial
ser = serial.Serial("/dev/ttyACM0", 9600)
def sel():
    selection = "You selected the option " + str(var.get())
    label.config(text = selection)
    #print(str(var.get())) # code for pgm dvlpmnt
    ser.write((str(var.get())).encode('ascii')) # object to string conversion
root = Tk()
root.title("Advanced Arduino Techniques")
var = IntVar() # a Tkinter integer variable object
R1 = Radiobutton(root, text="Option 1", variable=var, value=1,command=sel)
R1.pack(anchor = W)
R2 = Radiobutton(root, text="Option 2", variable=var, value=2,command=sel)
R2.pack(anchor = W)
R3 = Radiobutton(root, text="Option 3", variable=var, value=3,command=sel)
R3.pack(anchor = W)
R4 = Radiobutton(root, text="Option 4", variable=var, value=4,command=sel)
R4.pack(anchor = W)
R5 = Radiobutton(root, text="Option 5", variable=var, value=5,command=sel)
R5.pack(anchor = W)
label = Label(root)
label.pack()
root.mainloop()
```

我们的单选按钮示例使用了 `Tkinter` 变量对象，这些对象不能作为普通整数值在串行总线上传递。（请参阅 `Tkinter` 文档。）需要将对象转换为与串行总线传输和 Arduino C 代码都兼容的字符串，以实现两个系统组件的接口连接。作者保留了代码初始开发阶段使用的一个“被注释掉的”打印语句。打印变量是一种可用于查看代码在实验过程中实际产生结果的技术。保留或“注释掉”该不可见语句有助于未来的维护或代码修改操作。

为了便于代码开发并最大限度地减少 USB 流量，单选按钮选择的排他性逻辑应在 Arduino 代码中实现。当在 `Tkinter` GUI 中选择一个按钮时，按钮标识可以传输到 Arduino 以点亮二极管，然后 Arduino 代码可以关闭上次点亮的 LED。

### 清单 2-9：用于实现 Python Tkinter GUI 面板中单选按钮选择的 Arduino 草图

```c
/*
带串行输入的 switch 语句
本程序使用 switch 语句选择要点亮的 LED，并关闭其他 LED。
在通过串行监视器配置整个系统之前，应使用 Arduino 上的串行监视器确认微控制器的运行情况，然后从串行监视器发送 1 到 5 之间的任意数字以点亮相应的 LED。任何其他字符将关闭所有 LED。
电路：
* 5 个 LED 连接到数字引脚 2 至 6，每个 LED 需配一个 220 欧姆电阻
*/
void setup() {
    // 初始化串行通信：
    Serial.begin(9600);
    // 初始化 LED 引脚：
    for (int thisPin = 2; thisPin  0) {
        int inByte = Serial.read();
        {
            switch (inByte) {
                case '1':
                    digitalWrite(2, HIGH);
                    digitalWrite(3, LOW);
                    digitalWrite(4, LOW);
                    digitalWrite(5, LOW);
                    digitalWrite(6, LOW);
                    break;
                case '2':
                    digitalWrite(3, HIGH);
                    digitalWrite(2, LOW);
                    digitalWrite(4, LOW);
                    digitalWrite(5, LOW);
                    digitalWrite(6, LOW);
                    break;
                case '3':
                    digitalWrite(4, HIGH);
                    digitalWrite(3, LOW);
                    digitalWrite(2, LOW);
                    digitalWrite(5, LOW);
                    digitalWrite(6, LOW);
                    break;
                case '4':
                    digitalWrite(5, HIGH);
                    digitalWrite(3, LOW);
                    digitalWrite(4, LOW);
                    digitalWrite(2, LOW);
                    digitalWrite(6, LOW);
                    break;
                case '5':
                    digitalWrite(6, HIGH);
                    digitalWrite(3, LOW);
                    digitalWrite(4, LOW);
                    digitalWrite(5, LOW);
                    digitalWrite(2, LOW);
                    break;
                default:
                    // 关闭所有 LED：
                    for (int thisPin = 2; thisPin < 7; thisPin++) {
                        digitalWrite(thisPin, LOW);
                    }
            }
        }
    }
}
```

## 程序 6：图形化数据显示——实时带状图记录

许多实验研究使用图形化数据显示，这些显示可分为两种基本类型：一种利用先前记录或理论生成的数据来创建显示，另一种则监控并显示数据流的当前值和近期历史值。通过 Python 的 `Matplotlib` 工具提供的二维或三维绘图软件，可以将在数年或微秒内收集并以存储格式保存的静态数据文件，用于创建静态或动画图像以进行视觉分析。`Matplotlib` 还能够生成流式变化数据的连续图形显示，数据流值变化与视觉显示更新之间的时间延迟极小。跟踪变化值数据流的视觉显示通常被称为“实时”显示。在搭建实验设备或跟踪缓慢变化的信号测量值（如天气状况、动物运动或化学分析滴定）时，通常需要实时显示。

示波器以电子方式记录并显示相对高速的电信号，时间尺度极短；而带状图记录仪则监控更长的时间基准，用于显示变化信号。带状图记录仪是一种机电设备，其中一支笔在匀速移动的纸带图上绘制轨迹，纸带在电位计平衡的笔驱动机构下方移动。

通过使用商业或互联网下载的软件程序，可以利用显示器和 PC 声卡创建音频频率范围的示波器显示。通过这些各种免费和中等成本的选项，可以进行更高级的 X-Y 记录和音频频率测量研究。

Python 的绘图库 `Matplotlib` 在其动画程序示例列表中包含一个通用的带状图记录仪程序。互联网上还有商业、免费和开源格式的其他绘图工具可用。（参见 `DAQFactory Express`、`PL Plot` 等。）

Python 的带状图记录仪基于 `Matplotlib` 模块中的动画功能，该示例程序提供了其内部的一系列“随机尖峰”事件，用于演示记录。

程序 6 通过 Arduino 和 Python–`Matplotlib` 组合实现，对应清单 2-10 和 2-11。

一个易于搭建的实验装置，能够提供连续变化的模拟信号，该信号可被数字化、通过串行连接传输并以模拟形式回显，可以通过将 `TMP36` 集成电路温度传感器连接到 Arduino 微控制器板上的模拟输入来创建，该板随后将温度读数输出到 RPi GUI 进行显示。接线电路如图 2-8 所示。

![../images/503606_1_En_2_Chapter/503606_1_En_2_Fig8_HTML.jpg](img/503606_1_En_2_Fig8_HTML.jpg)

图 2-8
用于 TMP36 IC 实时温度记录的电路配置

### 清单 2-10：用于 TMP36 温度数据数字化和串行传输流的 Arduino 草图

```c
// TMP-36 温度传感器监控器
//
// TMP36 采用 +5 伏偏置，IC 信号通过串口输出。
// IC 分辨率为 10mv/摄氏度，并采用 500 mv 偏移量以允许低于零度的温度读数。
//
// TMP36 引脚分配
int temperaturePin = 0;
//
void setup()
{
    Serial.begin(9600);
}
//void loop()
{
    float temperature = getVoltage(temperaturePin);
    temperature = (temperature - .5) * 100; // 转换代码
    // 10 mv/摄氏度，带 500mv 偏移量，乘以 100 得到摄氏度
    Serial.println(temperature); // 输出值
    delay(1000);  // 每秒一次
}
//
//
float getVoltage(int pin)
{
    return (analogRead(pin)*0.004882814); // 从 0 -1023 ADC 输出转换为 0 - 5 伏。
}
```

### 清单 2-11：用于流式传输 TMP36 数据的 Python Matplotlib 带状图记录代码

```python
# Arduino 温度监控器
import serial
import numpy as np
from matplotlib import pyplot as plt
ser = serial.Serial('/dev/ttyACM0', 9600)
#
plt.ion() # 设置绘图为动画模式
#
ydata = [0] * 50
ax1 = plt.axes()
#
# 创建绘图
line, = plt.plot(ydata)
plt.ylim([10,40])
#
#
# 开始数据采集
s = [0]
while True:
    read_serial = ser.readline() # 从串口读取 Arduino 输出字符串
    s[0] = str(ser.readline())
    # 使用切片提取 TMP 数据
    if len(s[0]) == 12:
        data = float((s[0][2:7]))
        ymin = float(min(ydata))-10
        ymax = float(max(ydata))+10
        plt.ylim([ymin,ymax])
        ydata.append(data)
        del ydata[0]
        line.set_xdata(np.arange(len(ydata)))
        line.set_ydata(ydata)  # 更新数据
        plt.draw() # 更新绘图
    else:
        print("数据错误")
```

该绘图代码最初由 B. Welt 于 2013 年发布，经作者修改后仅接受两位数的温度值，但作为实时记录的演示效果良好。

在图 2-9 中，RPi 屏幕左侧显示 Python 控制台，右侧显示 `Matplotlib` 带状图记录器输出。

![../images/503606_1_En_2_Chapter/503606_1_En_2_Fig9_HTML.jpg](img/503606_1_En_2_Fig9_HTML.jpg)

图 2-9
RPi 控制台与 TMP 输出的 SCR 显示

在 `Matplotlib` 文档的示例部分，展示了一个实际的带状图记录器（SCR）程序，该程序使用随机数生成器为程序显示提供数据。此处展示了对该 SCR 程序的一个修改版本，用于记录 Arduino 微控制器在阴天监控窗户附近环境光线的流式输出。图 2-12 和代码清单 2-12 中的 Arduino 和 RPi–Python 代码对，与图 2-10 中 RPi 的屏幕显示以及图 2-11 中实际绘图仪输出的细节一同呈现。

图形显示左下角按钮的功能在 `Matplotlib` 交互式导航文档中有详细说明。通过将鼠标指针置于所需位置，可以显示记录图形线上任意点的坐标，该坐标会显示在显示器的右下角。

![../images/503606_1_En_2_Chapter/503606_1_En_2_Fig11_HTML.jpg](img/503606_1_En_2_Fig11_HTML.jpg)

图 2-11
来自图 2-10 的照度记录

![../images/503606_1_En_2_Chapter/503606_1_En_2_Fig10_HTML.jpg](img/503606_1_En_2_Fig10_HTML.jpg)

图 2-10
阴天时光敏电阻的照度记录

用于监控、数字化和串行流式传输 LDR 数据的 Arduino 草图，以在 Python–`Matplotlib` SCR 演示中呈现，如图 2-12 所示。

![../images/503606_1_En_2_Chapter/503606_1_En_2_Fig12_HTML.jpg](img/503606_1_En_2_Fig12_HTML.jpg)

图 2-12
用于 LDR 响应的 Arduino IDE 代码清单

```markdown
"""
用于树莓派的带状图记录器图形显示
"""
# RPi 显示由 Arduino 串口输出驱动
#
import matplotlib
import numpy as np
from matplotlib.lines import Line2D
import matplotlib.pyplot as plt
import matplotlib.animation as animation
import serial
class Scope:
def __init__(self, ax, maxt=40, dt=0.02):
"""maxt 显示的时间宽度，以分钟为单位"""
self.ax = ax
self.dt = dt
self.maxt = maxt
self.tdata = [0]
self.ydata = [0]
self.line = Line2D(self.tdata, self.ydata)
self.ax.add_line(self.line)
self.ax.set_ylim(0.0,1000.0)  # y 轴刻度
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
ser = serial.Serial("/dev/ttyACM0", 9600)
#
def rd_data():
while True:
inPutln = ser.readline()
#print("inPutln = ", inPutln)
line = int(str(inPutln)[slice(2,-3)]) # 将 Arduino 串行输出流转换为 Python 字符串，解析出数字符号，并转换为数值。
#print(line)
yield (line)
fig = plt.figure()
fig.suptitle("科学家的助手", fontsize = 12)
ax = fig.add_subplot(111)
ax.set_xlabel("时间")
ax.set_ylabel("Arduino LDR ADC 单位")
scope = Scope(ax)
# 使用 rd_data() 作为生成器，为更新函数提供数据，Arduino 代码中的 delay(n)
# 决定了数据馈送到动画屏幕显示的速度。软件开销限制了显示的响应速度。
ani = animation.FuncAnimation(fig, scope.update, rd_data, interval=50,
blit=True)
plt.show()
```

代码清单 2-12 Python Matplotlib SCR 显示代码

当在 RPi 上运行代码清单 2-12 时，它会生成图 2-10 中的双屏显示，左侧为 Python，右侧为图形显示轨迹，其特写如图 2-11 所示。SCR 显示以四十分钟为增量进行划分，数据显示从加载并运行 Python 代码时开始计时。在累积并显示四十分钟数据后，程序会前进到下一个四十分钟窗口，如图 2-10 和 2-11 的时间轴所示。SCR 程序代码没有提供存储上一个窗口时间增量数据的任何功能，只能通过左下方面板右侧的“保存”按钮保存当前的图形显示。绘图窗口区域可以通过常规的鼠标窗口边缘操作技术拖拽到任意合适的大小。

本章介绍的所有程序和代码都非常简单，没有信噪比降低代码，也未经过校准。大部分代码都添加了注释，有些包含用于诊断故障代码的打印语句，这些语句在实际使用中已被“注释掉”。在适用的情况下，已针对处理可能出现的传入数据流变化添加了注意事项。Arduino 上的模数转换器可以输出 0 到 1023 之间的值。换句话说，传入的数据流可以从个位数值变化到四位数值，同时包含唯一定义数据流传输所需的控制字符。各种传感器中使用了许多串行数据传输协议，实验者在修改此处提供的用于数据显示的 Python 代码时，必须适应这些协议。

这些程序可以运行，并可作为已知的起点，用于开发更复杂、成本极低、小规模的基于 Linux–Python 的 SCADA 系统。

## 摘要

*   开发了一系列六种基本的“单元操作”，可用于组装 SCADA 系统。
*   在基于 Python–Tkinter 的 GUI 屏幕显示中开发了数据显示和模数控制功能，这些显示驻留在 RPi 上，并且串行数据或操作命令与充当智能外设或接口的 Arduino 微控制器之间来回传输。
*   通过连续记录跟随环境温度和光照条件的 Arduino 数据流，演示了基于 Python–Matplotlib 的连续带状图表记录器数据显示。

在第 3 章中，探讨了在实验研究中产生和处理高热与高温时需要注意的事项。
```