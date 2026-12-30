---
title: "STM32 实战 02｜桌面双舵机机械臂：关节控制与限位"
date: "2026-12-30"
updatedAt: "2026-12-30T05:17:57Z"
author: "Admin"
summary: "从 RC 舵机周期、脉宽到缓动和两关节控制，逐步搭建低力、无负载的桌面教学机械臂。"
tags: "STM32,机械臂,舵机,PWM,关节,限位"
---

## 1. 机械臂与电机小车有何区别？

直流电机的 PWM 常用于调节平均驱动，舵机则通常内含位置传感器、控制电路、电机和减速齿轮。普通三线 RC 位置舵机根据输入脉冲宽度调整目标位置，但 MCU 不一定能读回真实角度。

本文只做两关节、轻质连杆、低力、无夹爪、无荷载的桌面教具。选用两只带明确电气规格和脉冲范围的 5V 微型位置舵机（不要用连续旋转型号），底座固定，关节区域留足间隙，设置外部电源开关及限流，先拆下舵盘空载测试。即使小舵机也可能夹伤手指、带来突然转动或发热；不要将手伸入机构中。

![双关节桌面机械臂信号与供电](./arm.svg)

## 2. PWM 为什么不能按电机百分比直接套用？

常见模拟 RC 舵机使用约 20 ms 的重复周期（50 Hz），1.5 ms 左右是中位，1.0~2.0 ms 常为控制范围。但舵机并非统一标准：实际允许脉宽、角度范围、逻辑阈值、供电都必须按型号资料，不应将 1~2 ms 宣称等价固定 0~180°。

本项目采用安全的初始窄范围：1350~1650 μs，只做小幅试验；真正安全范围仍需卸载、实测、校准。若某个舵机不兼容 3.3V 控制信号，使用合适的逻辑电平转换模块，不从舵机电源反灌 STM32 I/O。

硬件时钟参考 [TIM/PWM 文章](/blog/embedded-development/timers-pwm)：HSI 16 MHz，PSC=15，定时器每计数一次是 1 μs，ARR=19999 产生 20 ms 周期。因此将 CCR 设为 1500 即表示约 1.5 ms 高电平。

## 3. 接线与项目设置

| NUCLEO-F401RE | 连接对象 |
|---|---|
| PB4/D5 TIM3_CH1 | 关节一舵机信号 |
| PC7/D9 TIM3_CH2 | 关节二舵机信号 |
| GND | 共同参考地 |
| 外部稳压 5V + 限流 | 两个适配 5V 舵机的电源正极 |

不要用开发板的 3V3 或 USB 直接带两个舵机。选独立电源前核对舵机的启动和堵转电流；调整负载时断电。两路信号线与地线紧凑布置，电源线截面和电容依据电源/舵机规格选择。

CubeMX：TIM3 PWM Generation CH1/CH2，PB4 和 PC7；内部时钟、PSC=15、ARR=19999，PWM1，高有效，Pulse=1500（无机械负载时先验证两路中位信号）。保持上电时舵机外部供电关闭，先启动 MCU 与 PWM，再手动给舵机电源供电。

### 3.1 两种“位置”的区别

舵机通常在自身控制电路内部闭环调节：PWM 脉宽映射目标位置 → 控制器比较轴位置与目标 → 电机转向并趋于目标。然而普通三线 RC 舵机没有单独的角度输出线，STM32 只知道自己发送过的脉宽。设定 1500 μs 中位不等于已经测到轴处于几何零度。

限位也分层：软件限位约束指令；机械安装的间隙和允许角度需要单独核对。拆下连杆时可按厂商给出的中位测试脉宽，确认方向并在外壳上标记参考位置；断开驱动电源后再安装机械结构。正常小幅动作中用量角器从外侧观察实际角度，不用手阻挡舵机，也不强行运行到机械止挡来“寻找极限”。

## 4. 写一个带限位的关节控制函数

不要在程序刚启动就让舵机从任意位置突然转到极限位置。示例仅能让命令脉宽平缓改变；如果实际舵机启动姿态与初始脉宽不一致，仍可能快速移动。应先拆舵盘测试中位、断电装配短连杆，再逐个做范围检查。

在 USER CODE BEGIN 0 增加：

~~~c
typedef struct {
    uint32_t channel;
    uint16_t current_us;
    uint16_t target_us;
    uint16_t min_us;
    uint16_t max_us;
} Joint;

static Joint base = {TIM_CHANNEL_1, 1500, 1500, 1350, 1650};
static Joint elbow = {TIM_CHANNEL_2, 1500, 1500, 1400, 1600};

static void joint_target(Joint *j, int32_t us)
{
    if (us < j->min_us) us = j->min_us;
    if (us > j->max_us) us = j->max_us;
    j->target_us = (uint16_t)us;
}

static void joint_step(Joint *j)
{
    const int32_t increment = 5; // 每个 20 ms 周期最多改变 5μs
    int32_t diff = (int32_t)j->target_us - j->current_us;
    if (diff > increment) diff = increment;
    if (diff < -increment) diff = -increment;
    j->current_us = (uint16_t)((int32_t)j->current_us + diff);

    __HAL_TIM_SET_COMPARE(&htim3, j->channel, j->current_us);
}
~~~

关节一和二分别保存 current（本轮发送的命令值）、target（请求脉宽）和独立允许范围。target 受限于区间；joint_step 以固定增量接近 target，最后一步只补剩余差值，不往复抖动。current **不是测得的关节角**。每 20 ms 最多改变 5 μs，则 150 μs 命令改变至少需要 30 步，约 600 ms。注意这不是精确机械角速度，实际响应由舵机决定。

## 5. 手动按键触发小幅序列

本节避免让机械臂自动反复摆动。先保证 LED、按键调试正常，舵机中位校准完毕，用一次 B1 按键在教具上切换中位和小偏移。沿用 [按键防抖](/blog/embedded-development/gpio-input-interrupt) 的 candidate、stable、changed_at 状态，PC13 配成 GPIO_Input。

在 USER CODE BEGIN PV 定义这些变量（candidate、stable 为 GPIO_PinState，changed_at 为 uint32_t），另加：

~~~c
static uint32_t last_update;
static uint8_t moved = 0U;
~~~

在 USER CODE BEGIN 2：

~~~c
__HAL_TIM_SET_COMPARE(&htim3, base.channel, base.current_us);
__HAL_TIM_SET_COMPARE(&htim3, elbow.channel, elbow.current_us);
if (HAL_TIM_PWM_Start(&htim3, base.channel) != HAL_OK ||
    HAL_TIM_PWM_Start(&htim3, elbow.channel) != HAL_OK) {
    Error_Handler();
}
candidate = stable = HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13);
last_update = changed_at = HAL_GetTick();
~~~

在 USER CODE BEGIN 3：

~~~c
uint32_t now = HAL_GetTick();
GPIO_PinState raw = HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13);
if (raw != candidate) { candidate = raw; changed_at = now; }
if (candidate != stable && (uint32_t)(now - changed_at) >= 30U) {
    stable = candidate;
    if (stable == GPIO_PIN_RESET) {
        moved = !moved;
        joint_target(&base, moved ? 1550 : 1500);
        joint_target(&elbow, moved ? 1450 : 1500);
    }
}
if ((uint32_t)(now - last_update) >= 20U) {
    last_update = now;
    joint_step(&base);
    joint_step(&elbow);
}
~~~

## 6. 从角度到指尖位置

当两关节均位于一个平面，连杆长度为 L₁、L₂，第一关节角为 θ₁，第二关节相对第一连杆角为 θ₂，在理想无偏置的模型下，末端坐标可以用正运动学表达：

$$
x=L_1\cos\theta_1+L_2\cos(\theta_1+\theta_2)
$$

$$
y=L_1\sin\theta_1+L_2\sin(\theta_1+\theta_2)
$$

这描述几何位置，不是舵机脉宽直接换算出来的真实位置。设理想 L₁=60 mm、L₂=40 mm，θ₁=0°、θ₂=90° 时末端为 (60,40) mm。这里是数学模型验证，并不表示示例舵机可以、安全地转到 90°；真实可用角度只来自机械和电气规格及无负载测量。

如果在安全小范围内已有两个实测点 (u_a, θ_a) 和 (u_b, θ_b)，其中 u 为命令脉宽，则可在这两点之间用局部线性插值估计角度：

$$
\theta(u)\approx\theta_a+(\theta_b-\theta_a)\frac{u-u_a}{u_b-u_a}.
$$

两关节应分别标定零位和方向；不能在区间之外外推、也不能从指令反推出可靠的真实关节角。逆运动学、工业力矩和负载控制均属于后续不同级别主题。

## 7. 验收、限位与停机

1. 断开舵机电源，示波器确认 PB4、PC7 的周期及 1500 μs 脉宽正确。
2. 舵机各自单独拆下舵盘、接通限流电源，观察初始中位与小幅动作。
3. 断电后安装轻质连杆，确认两个关节的小角度范围不存在碰撞、夹点或缠线。逐个测试，再联合测试。
4. 使用物理开关切断舵机电源停止试验；停止 PWM 信号不代表舵机必然释放，有的会继续保持最后位置。断电释放也可能造成关节下坠，因此仅用轻质结构，并让机构被动支撑或放在安全区域。
5. 如舵机异响、振动、发热，立即断电，检查供电压降、机械干涉与脉宽范围，不要靠延长脉宽强行驱动。

真实设备还需要反馈测量、限位开关或安全控制器等，本教程为无负载桌面教学，并不适用于大力机械臂或工业控制。

## 参考资料

- [舵机厂商 Pololu：RC 舵机控制接口说明](https://www.pololu.com/blog/17/servo-control-interface-in-detail)
- [ST AN4776 Timer Cookbook](https://www.st.com/resource/en/application_note/an4776-generalpurpose-timer-cookbook-stmicroelectronics.pdf)
- [STM32F401 参考手册](https://www.st.com/resource/en/reference_manual/DM00096844.pdf)
