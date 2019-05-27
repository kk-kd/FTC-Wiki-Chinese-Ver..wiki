程序员可以通过 REV 主控为闭环控制电机调整 PID 参数。不同信道和不同程序之间的 PID 参数是各自独立的。注意 Modern Robotics 与 Hitechnic 电机控制器**不支持** PID 调参。

下面的控制程序使用了一个更复杂的电机控制类（叫做“DcMotorEx”）来调整 PID 参数。被调参的是在 RUN_USING_ENCODER 模式下名为 "left_drive"的一个电机。程序中用了 DcMotorEx 类中的 setPIDCoefficient 方法进行调参，这个方法在普通电机类中是没有的。

需要注意的是，在重启 REV 主控后，更改过的 PID 参数不会保存下来。如果想要永久性地改变 PID 参数，你应该考虑将相关参数存储在安卓手机中。安卓开发者网站有关于如何在安卓设备中保存数据的教程可供参考。(见 https://developer.android.com/training/basics/data-storage/index.html )。（<当然嫌麻烦就每次重启以后跑一遍这个程序啦>）

```
package org.firstinspires.ftc.teamcode;

import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;
import com.qualcomm.robotcore.hardware.DcMotor;
import com.qualcomm.robotcore.hardware.DcMotorEx;
import com.qualcomm.robotcore.hardware.PIDCoefficients;

/**
 * Created by tom on 9/26/17.
 * This assumes that you are using a REV Robotics Expansion Hub
 * as your DC motor controller.  This op mode uses the extended/enhanced
 * PID-related functions of the DcMotorEx class.  The REV Robotics Expansion Hub
 * supports the extended motor functions, but other controllers (such as the 
 * Modern Robotics and Hitechnic DC Motor Controllers) do not.
 *
 * 这个程序默认你正在使用 REV 主控作为电机控制器。
 * 这个程序用了 DcMotorEx 类中与 PID 相关的函数
 * REV 主控支持这些函数，但是其它控制器（比如说 Modern Robotics
 * 和 Hitechnic DC Motor Controller 不支持。
 */

@Autonomous(name="Concept: Change PID", group = "Concept")
public class ConceptChangePID extends LinearOpMode {

    // our DC motor.
    // 电机
    DcMotorEx motorExLeft;

    public static final double NEW_P = 2.5;
    public static final double NEW_I = 0.1;
    public static final double NEW_D = 0.2;

    public void runOpMode() {
        // get reference to DC motor.
        // since we are using the Expansion Hub,
        // cast this motor to a DcMotorEx object.
        // 获取电机引用并转化为一个 DcMotorEx 类型的对象
        motorExLeft = (DcMotorEx)hardwareMap.get(DcMotor.class, "left_drive");

        // wait for start command.
        waitForStart();

        // get the PID coefficients for the RUN_USING_ENCODER  modes.
        // 在 RUN_USING_ENCODER 模式下获取 PID 参数
        PIDCoefficients pidOrig = motorExLeft.getPIDCoefficients(DcMotor.RunMode.RUN_USING_ENCODER);

        // change coefficients using methods included with DcMotorEx class.
        // 用 DcMotorEx 类中的方法改变 PID 参数
        PIDCoefficients pidNew = new PIDCoefficients(NEW_P, NEW_I, NEW_D);
        motorExLeft.setPIDCoefficients(DcMotor.RunMode.RUN_USING_ENCODER, pidNew);

        // re-read coefficients and verify change.
        // 重新读取参数并进行校验
        PIDCoefficients pidModified = motorExLeft.getPIDCoefficients(DcMotor.RunMode.RUN_USING_ENCODER);

        // display info to user.
        // 显示
        while(opModeIsActive()) {
            telemetry.addData("Runtime", "%.03f", getRuntime());
            telemetry.addData("P,I,D (orig)", "%.04f, %.04f, %.0f",
                    pidOrig.p, pidOrig.i, pidOrig.d);
            telemetry.addData("P,I,D (modified)", "%.04f, %.04f, %.04f",
                    pidModified.p, pidModified.i, pidModified.d);
            telemetry.update();
        }
    }
}
```

实际上，PID 参数的更改是发生在在电机控制器（而非电机）中。另一个更改 PID 参数的方法是使用 DcMotorControllerEx 类中有关 PID 的函数：

```
package org.firstinspires.ftc.teamcode;

import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;
import com.qualcomm.robotcore.hardware.DcMotor;
import com.qualcomm.robotcore.hardware.DcMotorControllerEx;
import com.qualcomm.robotcore.hardware.DcMotorEx;
import com.qualcomm.robotcore.hardware.PIDCoefficients;

/**
 * Created by tom on 9/26/17.
 * This assumes that you are using a REV Robotics Expansion Hub
 * as your DC motor controller. This op mode uses the extended/enhanced
 * PID-related functions of the DcMotorControllerEx class.  
 * The REV Robotics Expansion Hub supports the extended motor controller
 * functions, but other controllers (such as the Modern Robotics and 
 * Hitechnic DC Motor Controllers) do not.
 *
 * 这个程序默认你正在使用 REV 主控作为电机控制器。
 * 这个程序用了 DcMotorEx 类中与 PID 相关的函数
 * REV 主控支持这些函数，但是其它控制器（比如说 Modern Robotics
 * 和 Hitechnic DC Motor Controller 不支持。
 */

@Autonomous(name="Concept: Change PID Controller", group = "Examples")
public class ConceptChangePIDController extends LinearOpMode {

    // our DC motor.
    DcMotor motorLeft;

    public static final double NEW_P = 2.5;
    public static final double NEW_I = 0.1;
    public static final double NEW_D = 0.2;

    public void runOpMode() {
        // get reference to DC motor.
        motorLeft = hardwareMap.get(DcMotor.class, "left_drive");

        // wait for start command.
        waitForStart();

        // get a reference to the motor controller and cast it as an extended functionality controller.
        // we assume it's a REV Robotics Expansion Hub (which supports the extended controller functions).
        // 获取电机控制器引用并转化为一个更复杂的类型
        // 默认使用（支持额外控制函数的） REV 主控
        DcMotorControllerEx motorControllerEx = (DcMotorControllerEx)motorLeft.getController();

        // get the port number of our configured motor.
        // 读取电机端口号（Port Number)
        int motorIndex = ((DcMotorEx)motorLeft).getPortNumber();

        // get the PID coefficients for the RUN_USING_ENCODER  modes.
        // 在 RUN_USING_ENCODER 模式下获取 PID 参数
        PIDCoefficients pidOrig = motorControllerEx.getPIDCoefficients(motorIndex, DcMotor.RunMode.RUN_USING_ENCODER);

        // change coefficients.
        // 改变参数
        PIDCoefficients pidNew = new PIDCoefficients(NEW_P, NEW_I, NEW_D);
        motorControllerEx.setPIDCoefficients(motorIndex, DcMotor.RunMode.RUN_USING_ENCODER, pidNew);

        // re-read coefficients and verify change.
        // 重新读取参数并进行校验
        PIDCoefficients pidModified = motorControllerEx.getPIDCoefficients(motorIndex, DcMotor.RunMode.RUN_USING_ENCODER);

        // display info to user.
        // 显示
        while(opModeIsActive()) {
            telemetry.addData("Runtime", "%.03f", getRuntime());
            telemetry.addData("P,I,D (orig)", "%.04f, %.04f, %.0f",
                    pidOrig.p, pidOrig.i, pidOrig.d);
            telemetry.addData("P,I,D (modified)", "%.04f, %.04f, %.04f",
                    pidModified.p, pidModified.i, pidModified.d);
            telemetry.update();
        }
    }
}
```