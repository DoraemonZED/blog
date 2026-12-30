---
title: "STM32 入门 04｜定时器、PWM 与占空比计算"
date: "2026-12-30"
updatedAt: "2026-12-30T04:39:38Z"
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

## 2. 时钟树：CPU 是 84 MHz，定时器就一定是 84 MHz 吗？

不一定。定时器的时钟来源取决于 RCC 时钟树及其所属 APB 总线。STM32F401 典型默认定时器规则：APB 分频为 1 时定时器时钟等于 PCLK；否则通常为 2×PCLK（还需核对定时器时钟选择配置）。请以 CubeMX Clock Configuration 的 APB timer clocks 为准。

这组教程统一使用 HSI 16 MHz 作为 SYSCLK，AHB/APB1/APB2 不分频，TIM3 时钟就是 16 MHz。

| 目标 | 预分频 PSC | ARR | 计数频率 | 周期 |
|---|---:|---:|---:|---:|
| 1 kHz LED PWM | 15 | 999 | 1 MHz | 1 ms |
| 20 kHz 小电机驱动 | 0 | 799 | 16 MHz | 50 μs |
| 50 Hz 舵机信号 | 15 | 19999 | 1 MHz | 20 ms |

三种用途用不同实验工程，不是在一个 TIM3 的三个通道上分别设置三个频率。同一定时器的所有通道共享 CNT、PSC 和 ARR，不同 CCR 值可以形成不同占空比。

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

## 4. 通过定时器中断做周期性任务

另一种用法是在计数结束时触发 Update 中断。配置一个独立 TIM 作为定时基，比如 TIM2 16 MHz、PSC=15999、ARR=9，则计数频率为 1 kHz，每 10 ms 溢出一次。启用 TIM2 global interrupt，并在初始化后调用 HAL_TIM_Base_Start_IT(&htim2)。回调判断 htim->Instance == TIM2，再记录 tick/通知主循环，不要在回调做阻塞读写。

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
