---
title: "STM32 嵌入式开发路线｜从 GPIO 到小车和机械臂"
date: "2026-12-30"
updatedAt: "2026-12-30T04:39:38Z"
author: "Admin"
summary: "基于 NUCLEO-F401RE 的 7 篇图文实战路线，集中列出工具、设备准备、学习顺序和安全边界。"
tags: "STM32,嵌入式开发,教程,小车,机械臂"
---

## 为软件开发者准备的一条动手路线

嵌入式与普通后端程序最大区别是：代码操作的不只是抽象的数据，还有电平、时间、功率等真实世界量。学 STM32 不必先背完所有寄存器，可以先把一个简单功能跑通，理解外设，再逐步做系统。

![STM32 学习顺序](./roadmap.svg)

以下七篇课程选用 NUCLEO-F401RE 和 STM32CubeF4 HAL，基础例程统一 HSI 16 MHz，避免不同开发板时钟参数造成困惑。每篇为独立工程，可单独生成 .ioc 和固件；后面项目占用的引脚/定时器不一定与前文兼容，不要把所有工程代码直接复制进一个 main.c。

## 阶段一：基础设备控制

| 篇目 | 实践验收 |
|---|---|
| [01 MCU 与开发环境](/blog/embedded-development/getting-started) | LED 能以设定节奏闪烁，能通过 ST-LINK 断点调试 |
| [02 GPIO、按键与防抖](/blog/embedded-development/gpio-input-interrupt) | 一次按键只触发一次 LED 翻转 |
| [03 UART 串口及命令解析](/blog/embedded-development/uart-protocol) | 电脑输入 ON / OFF / STATUS 能收到正确回应 |
| [04 TIM 定时器与 PWM](/blog/embedded-development/timers-pwm) | 示波器测得预期频率、脉宽与占空比 |
| [05 I²C 温度传感器](/blog/embedded-development/iic-temperature) | 传感器通讯正常，能正确解释正负温度 |

## 阶段二：综合控制实践

- [实战 01：低速循迹小车](/blog/embedded-development/line-following-car)。使用低压双 H 桥和三路反射传感器，把传感器状态转换成左右轮速度差。限定室内安全区域、短时测试、失去线路则停机。
- [实战 02：桌面双舵机机械臂](/blog/embedded-development/servo-arm)。通过双 PWM 通道理解舵机脉宽、软件限位、缓动和两关节正运动学。仅做无负载低力教具，先测试信号和裸舵机，再安装连杆。

## 需要准备什么？

| 设备 | 用在哪 |
|---|---|
| NUCLEO-F401RE、USB 数据线 | 全部课程 |
| 低电流 LED、1kΩ 电阻、杜邦线 | PWM |
| 3.3V TMP102 模块、适当上拉电阻 | I²C |
| 逻辑分析仪或示波器、万用表 | 观察时序与电压 |
| DRV8833 模块、两个低速微型减速电机、反射式传感器、底盘 | 小车 |
| 两个有规格说明的 5V 微型位置舵机、轻质连杆 | 机械臂 |
| 适配的独立低压限流电源、物理断电开关 | 运动实践 |

工具以独立 [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html) 生成代码，并在 [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html) 编译/调试。旧版 CubeIDE 可集成 CubeMX，新版需区分两个工具。学习者可按每篇配置步骤创建一个能烧录的工程；教程中的代码是供 CubeMX 工程增量使用的示例，不声称已经在实际硬件验证。

## 做项目时保持的三个习惯

1. 先画信号与电源关系。区分 MCU 电平、电机/舵机电源及共同地；核对电压、电流、引脚复用。接线变更前切断电源。
2. 先测试组成部分。确认 LED、串口、定时器和传感器分别正常，再接实际执行器。所有转动结构先架空或卸载。
3. 处理异常而不只处理成功。读取失败、线路丢失、非法状态时停止当前动作；真实设备必须有独立的安全措施，示例软件不能当作安全认证控制器。

## 后续学习方向（未作为本系列已完成文章）

- ADC、DMA 与环形缓冲区：持续采集模拟量、减少 CPU 搬运。
- SPI、OLED 与低功耗：根据外设时序读取数据、显示状态。
- FreeRTOS：从单循环进入任务、队列与互斥，理解为何实时不等于并行。
- 实际工程：模块化驱动、故障状态、限流供电、硬件看门狗、传感器时间戳和日志。

## 资料入口

- [NUCLEO-F401RE 开发板和文档](https://www.st.com/en/evaluation-tools/nucleo-f401re)
- [STM32CubeF4 官方固件示例](https://github.com/STMicroelectronics/STM32CubeF4)
- [RM0368 芯片参考手册](https://www.st.com/resource/en/reference_manual/DM00096844.pdf)
- [STM32 HAL 驱动库](https://github.com/STMicroelectronics/stm32f4xx-hal-driver)
