### 介绍
静电放电（ESD）过程有可能会干扰机器人在比赛时的正常运行。这一章将会介绍 ESD 的起因和几个能够减少因 ESD 而使机器人控制系统中断或损坏的方法。

需要注意的是，这一页仅仅简单介绍了能引起 ESD 的物理现象。你可以通过下面的链接来阅读由 Eric Chin （曾经的FIRST参赛者，2018暑假 FIRST 工程实习生）编写的白皮书。这本白皮书介绍了许多减轻 ESD 的方法，并给每一个打了分： 

[Eric Chin的白皮书：关于 ESD 的减轻技巧与它们的功效](https://www.firstinspires.org/sites/default/files/uploads/resource_library/ftc/analysis-esd-mitigation-echin.pdf)

特别感谢Doug Chin，Eric Chin 和 Greg Szczesynski所做的工作。它们为这些由 ESD 引发的问题进行了建模，并为不同减少 ESD 风险的方案打了分。我们还要特别感谢 FTC 队伍2844，8081，10523，10523a，10984，和来自亚利桑那州的志愿者队伍（包括了 Robert Garduno, Susan Garduno, Richard Gomez, Matthew Rainey, Christine Sapio, Patricia Strones，和 David Thompson）在烈日下协助测试其中一些解决方法！

### 什么是静电放电 （ESD）过程？
静电放电（ESD）会在带有大量电荷的导体（比如说机器人的金属框架）接触不带电或带相反电荷的导体并放电时发生。因 ESD 涉及极高电压（最高会达到几万伏），当一个物体上的电荷流向另一个不带电或带相反电荷的物体时，产生的电流将极大。

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/ftc_app/images/esd/positivelyChargedRobot.png" width="500"></p>
<p align="center">带正电的机器人靠近不带电的场地边框</p>

### 机器人为什么会带电
想象一下，当你脚上穿着棉袜子摩擦地板，然后碰一下门把手时会发生什么：不出意外的话你会被电到（<这是一个有味道的例子>)。当两个表面接触时，它们将稍微相互吸附。这意味着这两个表面会共享电子。如果它们是由不同材料做成的，电子也许不会均匀分布在这两个物体之间。当这两个表面分开时，它们就带电了。这个现象叫做摩擦生电。

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/ftc_app/images/esd/triboelectric.png" width="400"></p>
<p align="center">Robots become charged due to the triboelectric effect.</p>

就像你的棉袜与地毯摩擦会使你带电一样，机器人的轮子与场地摩擦会使机器人的金属框架带电。许多其它材料，比如说塑料和橡胶，也拥有同样的特性。因为摩擦生电的原理是将一个物体上的电荷转移到另一个物体上，所以两个物体的带电量是相同的(<这里指电量相等但是符号相反，比如说+5与-5伏>)。在 FTC 机器上，正电子会聚集在轮子上，而负电子聚集在场地的海绵板上。

需要注意的是，相比于让机器人的轮子在场地上滚动，轮子滑过场地时会更快地积起电荷。

### 机器放电

电流倾向于从高电压物体流向低电压物体，直到两个物体的电压相等。如果两个物体中间有一条可供电子移动的通路（比如说一条导线），电流就会产生。在机器人比赛时，如果机器的电压高于其它金属物体（比如说场地的一部分），当带电机器人的边框接触那个金属物体时，ESD 就会发生。

如果电压差足够大的话，电流也有可能在空气中以电弧的形式流通。在两个带不同电量的导体间，当空气离子化，电流被允许从一个导体流向另一个时，电弧就会发生。根据 FIRST Tech Challenge 机器的电压，电弧长度可达 3/8” (1 cm)。因为电弧几乎与两个导体直接接触表现相同，所以它可以携带大量电流。长电弧还会产生肉眼可见的火花。

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/ftc_app/images/esd/discharging.png" width="400"></p>
<p align="center">两个带电相反的球体间的电弧</p>

### 怎么做可以减轻 ESD 的影响

#### 第1步：在场地上喷洒反静电喷雾（仅限于主办方操作)
减轻 ESD 影响最有效的方法之一就是在场地上喷洒反静电喷雾。反静电喷雾增加了场地的传导性。这能够防止机器人在场地上运动时聚集电荷。

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/ftc_app/images/esd/heavydutystaticide.jpg" width="200"></p>

_FIRST_ 建议主办方使用 [ACL Heavy Duty Staticide](https://www.aclstaticide.com/heavy_duty_staticide.html) 喷雾来喷洒场地。这个喷雾对防止电荷聚集十分有效，且每次赛事只需要喷洒一次。（喷洒后它的效果会持续几天）。

需要注意的是**只有主办方才被允许**喷洒场地。队伍**不可以**自行喷洒场地。

#### 第2步：在信号线上安装磁珠/磁环

(<以下全部用磁珠代替，但磁环和磁珠原理相似>)
磁珠会防止电流突变的产生，而 ESD 发生时通常伴随电流突变。当大量电流因电流突变流入传感器或者其它元件时，安装磁珠减少了电子元件受到损伤或运行被打断的危险。

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/ftc_app/images/esd/ferritechoke.jpg" width="200"></p>

<p align="center">卡扣式磁环</p>

使用磁珠对减轻 ESD 影响非常有效：

1. 使用自带或附加磁珠的 USB 线。
2. 在你的其它信号线上安装磁珠：
    * 传感器线
    * 编码器线
    * 伺服电机线

#### 第3步：隔离电子元件和机器人的金属框架

当比赛中机器在场地上前后移动时，由于摩擦生电现象，电荷会聚集在机器的金属框架上。如果金属框架上电荷持续累积，并且与组成主控的电子元件电压不同的话，在主控没有完全绝缘的部分与框架靠近时（小于 3/8" 或 10mm），就会产生电流。

隔离电子元件和机器人的金属框架能够帮助避免这种异常电流。

##### 小步骤A：将电子元件安装在绝缘材料上
将电子元件安装在绝缘材料上，比如说一张薄胶合板或 PVC type A，能够帮助减少因金属框架与电子元件带来的 ESD 风险。使用绝缘坚硬的板状材料对布线和应力释放（strain relieving）(<指的是防止导线和接头/插头分离>)会有帮助。

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/ftc_app/images/esd/mountonplywood.jpg" width="500"></p>

##### 小步骤B：隔离电子元件露出或绝缘不好的部分
主控的一部分绝缘性不好或有露出的金属。如果这些部分和金属框架靠得太近，当框架聚集电荷时就会产生异常电流。

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/ftc_app/images/esd/poorlyinsulated.jpg" width="700"></p>
   
<p align="center">异常电流在主控的一部分绝缘性不好或有金属露出时发生</p>

比如，在 REV 主控上使用的4针传感器就有绝缘性不好的塑料接头。如果电荷聚集在金属框架上，当传感器线的末端碰到框架时，异常电流就会产生并打断主控运行，甚至有可能损坏主控的 I2C 接口。

一些伺服电机的连接线也会有类似露出的金属。除非正确进行隔离或使它们绝缘，否则机器人很有可能发生 ESD。
 
<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/ftc_app/images/esd/keepawayfromframe.jpg" width="300"></p>

<p align="center">将电子元件露出部分与框架的距离保持超过 3/8" (10mm)</p>

让电子元件绝缘性不好的部分远离框架（使两者间有3/8” 或 10mm空气）可以减少 ESD 干扰的风险。用电工胶布使这些区域绝缘同样有效，并也许更容易实现。

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/ftc_app/images/esd/tapepoorlyinsulated.jpg" width="500"></p>

<p align="center">电工胶布可以使露出或绝缘性不好的金属绝缘</p>

#### 第3步：用绝缘材料覆盖露出的金属部分

另一个减轻 ESD 的方法就是用绝缘材料盖住露出的金属，这会减少机器的金属部分接触到有着不同电压的导体，从而减少 ESD 发生的可能性。木质的缓冲器，电工胶布，和其它绝缘材料都是有效的。

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/ftc_app/images/esd/coverwithtape.jpg" width="500"></p>
<p align="center">包裹机器接触场地上金属物体的部分会有帮助</p>

在以往的赛季中，这样做的队伍有效减少了 ESD 发生的频率和程度。

#### 第4步：用赛事批准的导线将金属框架接地

由于完全隔离电控部分非常困难，通过将电控在机器金属框架上接地来防止这两者之间产生电压差会是一个有力的方案。这可以减少在机器框架和电控部分之间产生电流的可能。

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/ftc_app/images/esd/REV-31-1269-ResistiveGroundingStrap.jpg" width="300"></p>
<p align="center">REV Resistive Grounding Strap (REV-31-1269) 是赛事批准的地线。</p>

非常重要的一点是地线**只能是 FIRST 批准的商用导线**（比如说，REV-31-1269 Resistive Grounding Strap）。FIRST 批准的导线内有一个大小合适的电阻。这个电阻非常关键，因为它能防止当机器电子元件的火线意外使机器人框架短路时，过量电流流入框架。并且商用地线使用了键联结，这个设计可以避免使用者意外将火线与框架相连。

需要注意的是如果队伍正在使用安德森接头，需要用 REV 安德森转 XT30连接线（REV Robotics Anderson Powerpole to XT30 Adapter cable）来连接 REV 地线（REV Robotics' Resistive Grounding Strap）：

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/ftc_app/images/esd/REV-31-1385-AndersonPowerPoleToXT30.png" width="300"></p>
<p align="center">REV-31-1385 转换线被批准可以和 REV's Resistive Grounding Strap 一起使用</p>

将 FIRST 批准的地线一端接入主控上的 XT30 口可以将电子元件接地，再将另一端用导电的（比如，金属）螺丝固定在机器人框架上。

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/ftc_app/images/esd/groundtheelectronics.png" width="500"></p>
<p align="center">用 FIRST 批准的地线将电子元件接地</p>

虽然既将电子元件绝缘，又接地看起来自相矛盾，但是如果电子元件不接地，当电荷在机器框架上累积，且框架与绝缘性不好的电子元件（比如说 REV 颜色传感器的底部）靠近时，电流仍会产生在两者之间。如果电子元件接地，地线会保证它与框架有相同电压，防止电弧产生。
