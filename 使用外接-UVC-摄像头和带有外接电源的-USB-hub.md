## 介绍

我们更改了规则手册第一部分中的规则 \<RE13> 和 \<RE14>，现在规则允许使用 USB 视频类（USB Video Class, UVC) 兼容的摄像头来完成视觉相关的任务。队伍不再被局限于安卓手机内置摄像头，而是可以选择使用外接摄像头来完成视觉任务。

使用外接摄像头的优点，是它可以被固定在一个方便于进行视觉相关的位置，而控制器手机可以被固定在其它地方以便于进行机器控制相关的任务。

USB 摄像头的缺点是它的复杂度。外接摄像头增加了机器的造价和重量，并且需要正确接线才能正常运行。

## 我可以用什么类型的摄像头？ 

FTC 系统支持 “UVC”，或者说 USB 视频类（USB Video Device Class）摄像头。虽然理论上只要摄像头可以兼容 UVC，它就可以在机器人系统中运行，但 FIRST Tech Challenge 推荐几个已经通过测试并和软件进行过校准的摄像头：
*	Logitech HD Webcam C310 
*	Logitech HD Pro Webcam C920

需要注意的是校准 UVC 摄像头有技术难度。关于如何创建校准文件的细节可以在 _teamwebcamcalibrations.xml_ 文件的注视中找到，这个文件是 ftc_app 项目文件夹的一部分 (访问这个[链接](https://github.com/ftctechnh/ftc_app/blob/master/TeamCode/src/main/res/xml/teamwebcamcalibrations.xml)可以找到一份在线副本).

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/uvc/images/uvcdiagram.png" width="400"><br/>

## USB hub（USB 集线器）

想要使用外接摄像头的队伍需要一个 USB hub 来连接控制器手机，外接摄像头和 REV 主控。
为了正常工作，USB hub 需要满足以下几个调节：

1.	兼容 USB 2.0。
2.	支持 480Mbps 数据传输速度。

需要注意的是,队伍不能使用 Modern Robotics Core Power Distribution Module (<白盒子的电源模块，旧控制器的一部分>)，因为它的传输速度不够快到支持使用 USB 连接的网络摄像头。

除此之外，规则 <RE14> 允许队伍使用 powered USB hub（外接电源的 USB hub）来完成这个连接。如果队伍使用 powered USB hub，只可以通过一下方法之一给 USB hub 供电：

1.	一个外接 USB 5V 电池组(<其实就是电池>)。
2.	REV主控 5V DC Aux 电源接口（注意，使用这个方法需要高级技巧）

FIRST 在测试了一些 USB 2.0 powered USB hub 后推荐 Anker 的一款。在写这个文档的时间点，这个hub可以在 [Amazon.com](https://www.amazon.com/Anker-Ultra-Slim-Portable-Adapter-Notebook/dp/B0192LPK5M/ref=sr_1_1?s=electronics&ie=UTF8&qid=1543857698&sr=1-1&keywords=Anker+4-Port+USB+3.0+Ultra-Slim+Portable+Data+Hub+with+12W+Power+Adapter+for+MacBook%2C+Mac+Pro%2FMini%2C+iMac%2C+XPS%2C+Surface+Pro%2C+Notebook+PCs+and+More) 买到。(<国内自己某宝啦应该有，没有的话其它也可以用的>) 

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/uvc/images/ankerhub.jpg" width="400"><br/>

Anker 4-port powered hub很方便，因为它有一个 Micro USB 接口，可以连接到一个 5V 电源（在下图中用橘色圈出）。

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/uvc/images/ankerpowerport.jpg" width="400"><br/>

这个接口允许使用者将一个标准 USB type B Micro 连接线接入集线器，并且将连接线的另一端（一个 USB Type A 接头）接入外接 5V USB 电池组。在下图中，Anker 4-port hub 用一根标准 Type A 转 Type B USB Micro 连接线从”limefuel“ 外接 5V 电池组供电。电池在下图中用黄色外框高亮出来了。

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/uvc/images/limefuel.png" width="500"><br/>

USB hub 还可以从 REV 主控的 5V Aux 接口供电。这个配置需要使用一根特殊数据线，一端能插入 5V Aux 接口，而另一端能插入 USB hub 的电源口。

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/uvc/images/5vauxcable.png" width="500"><br/>

需要注意的是，队伍可以用伺服电机延长线的一端（可以插入 5V aux 接口）和 Micro USB 数据线的一端（可以插入 Anker hub 的电源口）来自制这种特殊数据线。 _**制作这种数据线是一项有难度的任务，仅当队伍有一名对电子和布线有经验的成人导师指导时才应尝试！正确连接这根特殊数据线的正负极非常非常重要。如果正负极接反，电子设备将会损坏。**_

## 样例控制程序

Blocks 和 Java 都有展示了如何使用外接 UVC 网络摄像头来进行 Vuforia 和 Tensorflow 操作的样例控制程序。在队伍可以使用外接 UVC 摄像头之前，必须在配置文件中将外接摄像头设置为 USB 连接设备（USB-connected devices）。

一旦有效的配置文件配置完成并生效，程序员可以使用外接 UVC 摄像头来代替安卓内置摄像头来完成视觉相关的任务。

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/uvc/images/blockswebcam.png" width="500"><br/>

