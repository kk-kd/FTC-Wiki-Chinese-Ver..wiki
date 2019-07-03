### 什么是 TensorFlow Lite?
[TensorFlow Lite](https://www.tensorflow.org/lite/) 是 Google [TensorFlow](https://www.tensorflow.org/) 机器学习库的一个轻量级版本，它被设计在移动设备，比如安卓手机，上运行。在 2018-2019 FIRST Tech Challenge 赛季，我们开发了一个 _训练好的 TensorFlow 模型_ 来识别比赛元素（金矿和银矿）。这个 TensorFlow 模型被整合入了 FIRST Tech Challenge 控制系统软件，并可以被用来在比赛时识别与追踪这些比赛元素。 
 
### 关于手机兼容性的重要注意事项
(<国内队伍一般用小米的话都不会有这个问题啦>)  
不幸的是，尽管较老的 ZTE Speed 手机被批准在 FIRST Tech Challenge 比赛时使用，TensorFlow Lite 技术不能在其上运行。想要使用 Tensorflow Lite 技术进行图像识别的队伍需要使用其它被批准的手机（比如说 Motorola Moto G4 Play）。这是因为TensorFlow Lite 技术要求安卓6.0（Marshmallow 棉花糖）或以上版本。

需要注意的是，如果你使用 Blocks 编程，并且正在使用没有运行 Marshmallow 或更高版本的老式安卓设备，Blocks 的 TensorFlow 图像识别目录会直接在 Blocks 设计面板（Blocks design palette)上消失。

### 样例控制程序
FIRST Tech Challenge 软件包含了 Blocks 和 Java 的样例控制程序。控制程序展示了如何使用 TensorFlow 技术检测金矿（i.e.，黄色方块）和两个银矿（i.e.，白色镂空威浮球）间的相对位置。

点击下面链接来了解这些样例控制程序。

* [Blocks TensorFlow 物体识别样例](https://github.com/ftctechnh/ftc_app/wiki/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode)
* [Java TensorFlow 物体识别样例](https://github.com/ftctechnh/ftc_app/wiki/Java-Sample-TensorFlow-Object-Detection-Op-Mode)

 