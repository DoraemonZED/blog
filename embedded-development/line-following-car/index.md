---
title: "STM32 实战 01｜低速双轮循迹小车：从电机驱动到状态机"
date: "2026-12-30"
updatedAt: "2026-12-30T05:17:57Z"
author: "Admin"
summary: "用 DRV8833、双轮减速电机和三路反射式传感器实现低速室内教学循迹，包含停机、接线和分步验收。"
tags: "STM32,小车,DRV8833,PWM,状态机,循迹"
---

## 项目目标和边界

做一个只能在空旷、平整的室内地面沿胶带低速行驶的教学模型。只实现直行、缓慢左右修正和停车，不做高速竞赛、室外或无人值守运行。开始阶段把车轮机械架空、断开电机电源进行信号测试；运行时远离宠物、台阶、电线和手指。

![教学小车系统结构](./car.svg)

## 1. 先了解为何 GPIO 不能直接接电机

DC 减速电机启动及堵转电流可能远大于正常空载电流，线圈还存在感性反冲。STM32 的 GPIO 不是电机供电口。H 桥驱动器承担电流开关、感性电流路径及输出状态控制，MCU 只发逻辑信号。

本项目选用两只小型 3–6V 低速减速电机、DRV8833 双 H 桥模块、3 路 3.3V 兼容数字反射传感器、轻量底盘、带保险与物理开关的低压限流电源。选电机时要看额定电压与堵转电流，不能只根据空载电流选择驱动板。具体模块的连续允许电流受芯片封装、散热和 PCB 设计影响，不等于营销峰值。

| DRV8833 输入 | 输出作用 |
|---|---|
| xIN1=0, xIN2=0 | 输出高阻，电机滑行 |
| xIN1=1, xIN2=0 | 一个方向通电 |
| xIN1=0, xIN2=1 | 反向通电 |
| xIN1=1, xIN2=1 | 两端拉低，电制动 |

本课只使用 xIN1 PWM、xIN2=0，靠左右速度差来修正路线，避免频繁正反切换。滑行不是瞬间刹停，需限制速度和测试空间。

## 2. 断电接线

以 NUCLEO-F401RE 为主控，初期 USB 给开发板供电；电机驱动的 VM 接独立电机电源，电压符合驱动与电机额定值，GND 共地。不要将电源正极与 USB 5V 或板载 3V3 并接。

| Nucleo 引脚 | 外设 |
|---|---|
| PB4/D5，TIM3_CH1 | DRV8833 AIN1 |
| PC7/D9，TIM3_CH2 | DRV8833 BIN1 |
| GND | AIN2、BIN2（只允许前进） |
| PA8/D7 | nSLEEP（睡眠低有效） |
| PB5/D4 | 左传感器 OUT |
| PA10/D2 | 中传感器 OUT |
| PA9/D8 | 右传感器 OUT |
| GND | 模块 GND、电机电源负极、传感器 GND |

驱动模块 AOUT1/AOUT2 接左电机、BOUT1/BOUT2 接右电机。选择 nSLEEP 可接出的模块，检查板上是否有硬接电源或上拉；本课要求它在 MCU 上电复位及断开时能用外部下拉（如 10kΩ，结合模块原电路核算）保持低。电机供电另设物理断电开关，不依赖软件停车。确认传感器模块输出高不超过 3.3V。若模块输出开漏，外部上拉至 3.3V；不要将 5V 数字输出直接输入 MCU。

纽扣电池、普通 USB 口、板载 3.3V 稳压电源均不作为电机驱动电源。模块旁按厂商建议配置去耦与储能电容，电源需处理电机再生/瞬态能量。接线不明或模块过热先断电。

## 3. CubeMX 配置

创建独立项目，HSI 16MHz 且 AHB/APB 不分频。

- TIM3 PWM CH1/CH2，PB4、PC7；PSC=0，ARR=799（20 kHz），PWM1，高有效，Pulse 均为 0。
- PA8 为 GPIO_Output Push-Pull，初始 Low（睡眠）。
- PB5、PA10、PA9 为 GPIO_Input，配合外部上拉（确保空闲电平确定）。
- PC13（B1）为 GPIO_Input，默认按下低。
- PA5 LED 输出可用于观察状态。

## 4. 传感器校准与控制规则

将三个传感器约等间距固定在车前方，离地高度、灵敏度按模块资料调整。先不接电机电源，手动将黑带/白底放到传感器下，读取 GPIO。以下代码假设检测到黑线为 0；如果你的模块相反，应统一在读取函数中反转，不是盲目调转车。

胶带宽度应令中央传感器正常时检测到黑线，左右为白底。下表用 1 表示检测到黑线：

| 左中右 | 判定 | 左轮/右轮 PWM 百分比 |
|---|---|---|
| 010 | 直行 | 20 / 20 |
| 100、110 | 线在左 | 10 / 20 |
| 001、011 | 线在右 | 20 / 10 |
| 000、101、111 | 丢线或歧义 | 0 / 0 并锁停 |

占空比不等于真实车速，需要用低速减速电机并在架空及安全地面实际验证。三个传感器的位组合只是离散状态，不能区分不同黑线宽度和实际位置；本方案没有轮速反馈，也不是 PID 控制。20% 若不能起转不要长时间堵转，先停机并检查驱动、电源和电机匹配。下文故意限制每次运行不超过 3 秒，异常停止后必须重新按 B1 才能开始。

## 5. 状态机实现

运行标志决定每次控制能否给出电机指令。它可视为两种软件状态，物理断电是额外保护而非软件状态。

| 当前状态 | 事件 | 下一状态 |
|---|---|---|
| 已停 | B1 新的稳定按压边沿 | 短时使能，先零输出 |
| 运行 | 合法传感器组合 | 继续，按表更新指令 |
| 运行 | 丢线/歧义、3 秒到期或再次按 B1 | 停止并关闭驱动 |
| 已停 | 保持按键、意外传感器变化 | 保持停止，不自行重启 |

模块中 PWM 只表示请求，不能证明车轮实际静止。停机采用 nSLEEP 低、CCR 清零，轮子有可能因惯性继续转动；不能以低速和这段代码代替物理停机。

放在 main.c 的 USER CODE BEGIN 0。CubeMX 已初始化 htim3。

~~~c
static GPIO_PinState candidate, stable;
static uint32_t changed_at;
static uint8_t running = 0U;
static uint8_t last_button = 0U;
static uint32_t started_at;
static uint32_t last_step;

static void set_speed(uint8_t left, uint8_t right)
{
    if (left > 20U) left = 20U;
    if (right > 20U) right = 20U;
    __HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, 800U * left / 100U);
    __HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_2, 800U * right / 100U);
}

static void stop_car(void)
{
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_8, GPIO_PIN_RESET);
    set_speed(0U, 0U);
    running = 0U;
}

static uint8_t line_on(GPIO_TypeDef *port, uint16_t pin)
{
    return HAL_GPIO_ReadPin(port, pin) == GPIO_PIN_RESET;
}

static void car_step(uint32_t now)
{
    uint8_t button = stable == GPIO_PIN_RESET;
    uint8_t press = button && !last_button;
    last_button = button;

    if (press && running) {
        stop_car();
        return;
    }
    if (press && !running) {
        started_at = now;
        running = 1U;
        // 唤醒后先保持零输出，下一轮才驱动电机
        set_speed(0U, 0U);
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_8, GPIO_PIN_SET);
        return;
    }
    if (!running) return;
    if ((uint32_t)(now - started_at) >= 3000U) {
        stop_car();
        return;
    }

    unsigned pattern = (line_on(GPIOB, GPIO_PIN_5) << 2) |
                       (line_on(GPIOA, GPIO_PIN_10) << 1) |
                       line_on(GPIOA, GPIO_PIN_9);
    switch (pattern) {
        case 2U: set_speed(20U, 20U); break;
        case 4U: case 6U: set_speed(10U, 20U); break;
        case 1U: case 3U: set_speed(20U, 10U); break;
        default: stop_car(); break;
    }
}
~~~

为避免触点反弹导致停车后重启，car_step 使用 GPIO 去抖后的 stable 状态。在初始化时同步 last_button，若开机时按键已经按下，不会自动启动。在 USER CODE BEGIN 2：

~~~c
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_8, GPIO_PIN_RESET);
set_speed(0U, 0U);
if (HAL_TIM_PWM_Start(&htim3, TIM_CHANNEL_1) != HAL_OK ||
    HAL_TIM_PWM_Start(&htim3, TIM_CHANNEL_2) != HAL_OK) {
    Error_Handler();
}
candidate = stable = HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13);
changed_at = HAL_GetTick();
last_button = stable == GPIO_PIN_RESET;
last_step = changed_at;
~~~

在 USER CODE BEGIN 3 每次更新防抖并按 10 ms 间隔运行控制（不阻塞）：

~~~c
uint32_t now = HAL_GetTick();
GPIO_PinState raw = HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13);
if (raw != candidate) { candidate = raw; changed_at = now; }
if (candidate != stable && (uint32_t)(now - changed_at) >= 30U) {
    stable = candidate;
}
if ((uint32_t)(now - last_step) >= 10U) {
    last_step = now;
    car_step(now);
}
~~~

该例不含独立看门狗、故障反馈和安全认证，若程序锁死 PWM 仍可能继续输出，因此**始终**需要独立物理电源开关及真人监督。B1 只是软件控制，不代替急停。

## 6. 分步骤验收，不要一次通电就试跑

1. 不接电机电源，查看三路 GPIO 信号和 PA8 睡眠脚。确认上电不使能、错误组合停机、每次最多 3 秒。
2. 仍不接 VM，测 TIM3 PWM 的两个通道；在模拟状态下验证左、右控制规则。16 MHz / 800 = 20 kHz，理论周期 50 μs，所以 10%、20% 对应 5 μs、10 μs 脉宽；停机后 nSLEEP 应为低、PWM 指令应回到零。数值是从定时器公式算出的目标，不是实际测量报告。
3. 断电后接单个电机，车轮固定架空，设置限流。验证电机方向。如方向错，断电后对调该电机的两线。之后才接双电机。
4. 拔掉连接电脑的拖线并采用适配的独立主控低压供电（按 Nucleo 手册设置电源选择），在空旷安全的区域短时试跑。物理断电随手可及，车旁有人，并限制路线。
5. 调整传感器间距，而不是盲目提高 PWM。稳定后可以用编码器研究实际速度闭环，但这超出本入门示例。

## 故障记录

电机不转先查 nSLEEP 是否拉高与电源是否限流；板子复位先查电机电源隔离、接地和供电压降；线路识别左右颠倒查传感器位置和电机方向。速度不符合预期，不要通过增加供电电压解决，也不要绕过停车条件。

## 官方资料

- [TI DRV8833 产品页与 datasheet](https://www.ti.com/product/DRV8833)
- [ST Nucleo-64 用户手册](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf)
- [STM32 通用定时器参考](https://www.st.com/resource/en/application_note/an4776-generalpurpose-timer-cookbook-stmicroelectronics.pdf)
