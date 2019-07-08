Motorola E4 手机已经被批准在 _FIRST_  TECH Challenge 使用了。在2018秋天，有队伍反应当使用 E4 手机时，在控制器（RC）手机和操作站（DS）手机之间似乎有不规律的断连发生。虽然第一次上报这个问题的队伍使用的是 Motorola E4 手机，但这个问题同时也发生在 G5 和 G5 Plus 手机上。

这里是 FTC Technology 论坛上描述这个问题的一个帖子：

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://ftcforum.usfirst.org/forum/ftc-technology/67146-moto-e4-phones-disconnecting

这个帖子说当 Motorola E4 手机被用作操作站（DS）时，手机似乎会短暂断连再迅速重新连接。当队伍在比赛时经历这种断连时可能会造成问题。

仔细检查操作站的log文件（在操作站（DS）手机中名为“driverStationLog.txt“）的话，会有一条类似于下面的log:

```
11-21 12:18:08.541  5238  5714 V DriverStation: { -144  8.396} ui:uiWaitingForStartEvent 
11-21 12:19:19.212  5238  5717 V Robocol : { -144 19.068} issuing peerDisconnected(): lastRecvPacket=2.036 s 
11-21 12:19:19.214  5238  5717 E RobotCore: { -144 19.070} java.lang.Throwable: Peer disconnected 
11-21 12:19:19.219  5238  5717 E RobotCore: { -144 19.075}     at com.qualcomm.ftcdriverstation.FtcDriverStationActivity.peerDisconnected(FtcDriverStationActivity.java:1187) 
11-21 12:19:19.221  5238  5717 E RobotCore: { -144 19.076}     at org.firstinspires.ftc.robotcore.internal.network.SendOnceRunnable.run(SendOnceRunnable.java:132) 
11-21 12:19:19.222  5238  5717 E RobotCore: { -144 19.077}     at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:428) 
11-21 12:19:19.223  5238  5717 E RobotCore: { -144 19.079}     at java.util.concurrent.FutureTask.runAndReset(FutureTask.java:278) 
11-21 12:19:19.224  5238  5717 E RobotCore: { -144 19.080}     at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:273) 
11-21 12:19:19.225  5238  5717 E RobotCore: { -144 19.081}     at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1133) 
11-21 12:19:19.228  5238  5717 E RobotCore: { -144 19.084}     at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:607) 
11-21 12:19:19.229  5238  5717 E RobotCore: { -144 19.084}     at java.lang.Thread.run(Thread.java:761) 
11-21 12:19:19.229  5238  5717 V DriverStation: { -144 19.085} robot controller disconnected 
11-21 12:19:19.229  5238  5717 V DriverStation: { -144 19.085} Assuming client disconnected 
```

在上面一小段log中，你可以看到在12:18:08.541时，一个控制程序调用了 waitForStart() 方法来等待操作站（DS）的开始（start）指令。然后在12:19:19.212时，操作站（DS）因为它超过2秒没有和控制器（RC）通讯，认为它断连了。

似乎因为一些无法确定的原因，当一个 Motorola E4 被用作操作站（DS），同时控制器（RC）正在运行的控制程序暂停在 waitForStart() 方法时，操作站（DS）就会与控制器（RC）失去通信超过2秒（即使它应该约每十分之一秒给控制器（RC）发送心跳包（Heartbeat packets）。当这发生时，控制器（RC）会因为安全原因停止运行控制程序。在控制器（RC）的 log 文件中（在控制器（RC）手机中名为“robotControllerLog.txt“），你可以看到接下来的log:

```
11-22 01:19:19.064  5935  6013 V Robocol : issuing peerDisconnected(): lastRecvPacket=2.035 s
11-22 01:19:19.066  5935  6013 V UpdateUI: Network: active, disconnected
11-22 01:19:19.068  5935  6013 I RobotCore: ******************** STOP - OPMODE /storage/emulated/0/FIRST/matchlogs/Match-0-Concept:_Vuforia_Rover_Nav.txt ********************
11-22 01:19:19.073  5935  6163 I RobotCore: saving match logcat to /storage/emulated/0/FIRST/matchlogs/Match-0-Concept:_Vuforia_Rover_Nav.txt
11-22 01:19:19.073  5935  6163 I RobotCore: logging command line: exec logcat -d -T '11-22 1:18:8.000' -f /storage/emulated/0/FIRST/matchlogs/Match-0-Concept:_Vuforia_Rover_Nav.txt -n4 -v threadtime UsbRequestJNI:S UsbRequest:S art:W ThreadPool:W System:W ExtendedExtractor:W OMXClient:W MediaPlayer:W dalvikvm:W  *:V
11-22 01:19:19.073  5935  6013 I RobotCore: Lost connection while running op mode: Concept: Vuforia Rover Nav
11-22 01:19:19.093  6164  6164 W sh      : type=1400 audit(0.0:223): avc: denied { read } for uid=10135 name="/" dev="rootfs" ino=2 scontext=u:r:untrusted_app:s0:c512,c768 tcontext=u:object_r:rootfs:s0 tclass=dir permissive=0
11-22 01:19:19.124  5935  6002 V SoundInfo: construct(0x0e74e3bd)
11-22 01:19:19.168  5935  6163 I RobotCore: Done running exec logcat -d -T '11-22 1:18:8.000' -f /storage/emulated/0/FIRST/matchlogs/Match-0-Concept:_Vuforia_Rover_Nav.txt -n4 -v threadtime UsbRequestJNI:S UsbRequest:S art:W ThreadPool:W System:W ExtendedExtractor:W OMXClient:W MediaPlayer:W dalvikvm:W  *:V
11-22 01:19:19.169  5935  6163 I RobotCore: exiting match logcat for /storage/emulated/0/FIRST/matchlogs/Match-0-Concept:_Vuforia_Rover_Nav.txt
```

一些 _FIRST_ 社区成员发现了一个变通方法。如果控制器（RC）在等待开始（start）命令时一直给操作站（DS）发送信息，手机就不会断连。

#### Blocks 的变通方法

如果你使用 Blocks 编程，你应该使用 "opModeIsActive" 和 "isStopRequested" 来代替 "waitForStart"（在下面的截图中被禁用了）程序块来创建循环。这样在等待开始（start）命令时程序会持续给操作站（DS）发送信息。

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/troubleshooting/blocksE4Fix.png" width="900"><p>

如果你用了这个方法，控制器（RC）会在等待时一直给操作站（DS）发送消息。这应该可以防止 E4 手机的断连。

#### Java Linear Op Mode 的变通方法

如果你使用 Java 编程并且你正在用 LinearOpMode，你应该使用 opModeIsActive() 和 isStopRequested() 替代 waitForStart()（在下面的截图中被禁用了）方法来创建循环。这样在等待开始（start）命令时程序会持续给操作站（DS）发送信息。

```
        // Do not use waitForStart() if you have Motorola E4 phones.
        //waitForStart();
        while (!opModeIsActive() && !isStopRequested()) {
            telemetry.addData("status", "waiting for start command...");
            telemetry.update();
        }
```

如果你用了这个方法，控制器（RC）会在等待时一直给操作站（DS）发送消息。这应该可以防止 E4 手机的断连。

#### Java Iterative Op Mode 的变通方法

如果你使用 Java 编程并且你正在用 iterative OpMode，你应该在等待开始（start）命令时定义一个 init_loop() 方法，并在其中写一个 telemetry 语句给操控站（DS）发送数据。

```
    @Override
    public void init_loop() {
        // If you are using Motorola E4 phones, 
        // you should send telemetry data while waiting for start.
        telemetry.addData("status", "loop test... waiting for start");
    }
```

如果你加了这个 init_loop() 方法，控制器（RC）会在等待时一直给操作站（DS）发送消息。这应该可以防止 E4 手机的断连。