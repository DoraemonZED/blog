---
title: "STM32 入门 04｜定时器、PWM 与占空比计算"
date: "2026-12-30"
updatedAt: "2026-12-30T05:17:57Z"
author: "Admin"
summary: "用 16 MHz 定时器实现可测量的 PWM 波形，推导 PSC、ARR 和 CCR，区分硬件定时与软件延时。"
tags: "STM32,TIM,PWM,时钟树,定时器"
---

## 1. 不使用 HAL_Delay 能产生稳定输出吗？

可以。硬件定时器拥有自己的计数器 CNT，不依赖 CPU 在 while 循环中反复翻转 GPIO。PWM（Pulse Width Modulation）通过比较 CNT 与 CCR，在固定周期内产生不同高电平宽度。

![PWM 波形与占空比](./wave.svg)

对于本课向上计数、边沿对齐、PWM Mode 1、高电平有效的场景，公式是：

$$
f_{cnt}=\frac{f_{tim}}{PSC+1},\quad
f_{pwm}=\frac{f_{cnt}}{ARR+1}
$$

$$
D=\frac{CCR}{ARR+1}
$$

ARR 是周期寄存器（自动重装值），计数器走 0 到 ARR 共 ARR+1 个计数。PSC 也是从 0 开始表示除数。

例如把数值缩小方便观察：PSC=0、ARR=4、CCR=2，计数顺序 0、1、2、3、4；在 CNT < CCR 时为高，两个计数是高电平，其余三个计数为低，因此 D=2/5=40%。CCR=0 时全低；CCR=ARR+1 时全高（前提是 CCR 能表示该值）。设置 CCR 大于周期没有获得更大“百分比”的意义，应进行边界限制。

在同一个定时器中，改变 PSC/ARR 会影响所有通道；单独修改 CCR1 或 CCR2 则只改变相应通道高电平宽度。PWM 的输出比较逻辑与 CPU 上的 if 判断不同，计数到相应值时由硬件产生转换。

## 2. 时钟树：CPU 是 84 MHz，定时器就一定是 84 MHz 吗？

不一定。定时器的时钟来源取决于 RCC 时钟树及其所属 APB 总线。STM32F401 典型默认定时器规则：APB 分频为 1 时定时器时钟等于 PCLK；否则通常为 2×PCLK（还需核对定时器时钟选择配置）。请以 CubeMX Clock Configuration 的 APB timer clocks 为准。

这组教程统一使用 HSI 16 MHz 作为 SYSCLK，AHB/APB1/APB2 不分频，TIM3 时钟就是 16 MHz。

| 目标 | 预分频 PSC | ARR | 计数频率 | 周期 |
|---|---:|---:|---:|---:|
| 1 kHz LED PWM | 15 | 999 | 1 MHz | 1 ms |
| 20 kHz 小电机驱动 | 0 | 799 | 16 MHz | 50 μs |
| 50 Hz 舵机信号 | 15 | 19999 | 1 MHz | 20 ms |

因此要同时用 20 kHz 电机 PWM 和 50 Hz 舵机脉宽，应选用不同定时器；上表的三种用途在本系列中采用独立工程。

## 3. 配置 TIM3 实验

选 [基础工程](/blog/embedded-development/getting-started)，在 CubeMX 选择 TIM3 Clock Source 为 Internal Clock、CH1 为 PWM Generation CH1。确认 PB4/D5 对应 TIM3_CH1；Prescaler 15、Counter Period 999、Counter Mode Up；Mode PWM1、Pulse 0、High Polarity，启用预装载（生成代码依据 CubeMX 版本）。不要使用 PB4 的 JTAG 功能；SYS 只使用 Serial Wire 调试。

外接一个普通低电流 LED：PB4/D5 → 1kΩ 电阻 → LED 正极，LED 负极 → GND。不要把 LED 不经限流直接接引脚。该实验使用 3.3V GPIO，LED 是低电流信号负载，不是电机。

在 USER CODE BEGIN 2 启动 PWM：

~~~c
if (HAL_TIM_PWM_Start(&htim3, TIM_CHANNEL_1) != HAL_OK) {
    Error_Handler();
}
~~~

在 USER CODE BEGIN 3 中每 1 秒改变亮度：

~~~c
__HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, 100U); // 10%
HAL_Delay(1000);
__HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, 500U); // 50%
HAL_Delay(1000);
__HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, 900U); // 90%
HAL_Delay(1000);
~~~

用示波器或逻辑分析仪测 PB4 对地信号，高电平宽度应该约 100、500、900 μs，周期稳定在 1 ms。这里 HAL_Delay 只改变演示亮度的节奏，不影响硬件生成 PWM 的基本周期。LED 人眼感知亮度不与数字占空比严格线性。

### 3.1 为什么需要预装载？

假设 CNT 已数到 600、旧 CCR 为 900，程序此时把 CCR 改为 100。如果直接修改用于比较的活动值，本周期可能因修改发生额外边沿或被截短。可利用预装载（ARR 的 ARPE，通道 CCR 的 OCxPE）：CPU 写入待更新值，下一次更新事件再装入活动寄存器，从而保持一整个 PWM 周期的参数一致。这也是舵机项目优先保持周期稳定的原因。PWM 通道初始化通常由 HAL 打开 CCR 预装载，具体查看生成配置和运行寄存器。PSC 也在更新事件时装载。

## 4. 通过定时器中断做周期性任务

另一种用法是在计数结束时触发 Update 中断。另建基础工程，选择 TIM2 Internal Clock（16 MHz）、Prescaler=15999、ARR=9，启用 TIM2 global interrupt，PA5 设为 GPIO 输出。计数频率为 1 kHz，10 个计数回绕一次，所以每 10 ms 触发。使用默认 SysTick 作为 HAL tick，不把 TIM2 同时配置成 HAL 时基。

在 USER CODE BEGIN 0 中放入以下回调：

~~~c
static volatile uint32_t ticks_10ms;
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    if (htim->Instance == TIM2) {
        ++ticks_10ms;
    }
}
~~~

在 USER CODE BEGIN 2 启动定时中断，并记下基准（先清除初始化可能置起的更新标志）：

~~~c
uint32_t last = ticks_10ms;
__HAL_TIM_CLEAR_FLAG(&htim2, TIM_FLAG_UPDATE);
if (HAL_TIM_Base_Start_IT(&htim2) != HAL_OK) {
    Error_Handler();
}
~~~

在 USER CODE BEGIN 3 中读取计数，积满 50 个 tick 后翻转 LED：

~~~c
uint32_t now = ticks_10ms;
if ((uint32_t)(now - last) >= 50U) {
    last = now;
    HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5); // 每 500ms
}
~~~

硬件计数不中断其他程序，CPU 只在 ISR 增加计数。若主循环自身卡住超过 500ms，则 LED 翻转也会延迟；这里跳过错过的动作，不追补历史翻转。

定时中断发生，并不保证任务能在准确期限内完成：需要考虑执行时间、优先级和其他中断负载。

## 5. 常见问题

| 问题 | 原因/检查 |
|---|---|
| 没有 PWM 输出 | 忘记 HAL_TIM_PWM_Start 或引脚复用错误 |
| 频率差 2 倍 | APB timer clock 被误当成 APB bus clock |
| 占空比不对 | 忽略 PSC+1、ARR+1；PWM mode、极性或计数方向不一致 |
| 舵机不受控 | 舵机需要特定脉宽和周期，不等于随便设置电机占空比 |

下一步：[I²C 温度传感器](/blog/embedded-development/iic-temperature)。PWM 与电机驱动的组合请看 [低速循迹小车](/blog/embedded-development/line-following-car)，舵机的位置控制见 [桌面机械臂](/blog/embedded-development/servo-arm)。

## 官方资料

- [ST AN4776 通用定时器应用手册](https://www.st.com/resource/en/application_note/an4776-generalpurpose-timer-cookbook-stmicroelectronics.pdf)
- [RM0368 参考手册](https://www.st.com/resource/en/reference_manual/DM00096844.pdf)
- [STM32F4 HAL TIM 源码](https://github.com/STMicroelectronics/stm32f4xx-hal-driver/blob/master/Src/stm32f4xx_hal_tim.c)
