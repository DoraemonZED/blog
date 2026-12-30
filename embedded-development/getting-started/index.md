---
title: "STM32 入门 01｜从 MCU 到第一个能闪烁的 LED"
date: "2026-12-30"
updatedAt: "2026-12-30T04:39:38Z"
author: "Admin"
summary: "从 MCU、时钟与固件的关系出发，用 NUCLEO-F401RE、CubeMX、CubeIDE 和 HAL 完成第一份程序。"
tags: "STM32,CubeMX,CubeIDE,C语言,入门"
---

## 为什么单片机没有 main 方法之外的框架？

Java 程序依赖 JVM、操作系统和应用框架。STM32 是带有 CPU、Flash、SRAM、定时器、GPIO、通信接口等资源的微控制器（MCU），可以没有操作系统。把固件写到 Flash 并复位后，处理器即按启动代码安排进入 main。

![固件从复位到业务循环](./startup.svg)

选用 NUCLEO-F401RE：板上 STM32F401RE 是 Cortex-M4 MCU，主频最高 84 MHz、512 KB Flash、96 KB SRAM；板载 ST-LINK 支持烧录、调试和虚拟串口。不必为第一个项目购买独立下载器。其他型号的引脚、外设及频率可能不同，不要盲目复制。

| 名称 | 作用 | 类似的软件概念 |
|---|---|---|
| Flash | 断电保留机器指令及常量 | 持久化代码 |
| SRAM | stack、变量与运行时缓冲区 | 运行内存 |
| GPIO | 读写物理引脚电平 | 对设备状态的读写 |
| RCC | 选择时钟源并控制外设时钟 | 时钟与资源开关 |
| NVIC | 管理中断优先级 | 事件调度（硬件实现） |
| HAL | ST 提供的硬件抽象函数 | 驱动层 API |

## 1. 准备软件和硬件

- 连接 Nucleo 板上标为 ST-LINK 的 USB 接口到电脑，使用支持数据传输的 USB 线。
- 安装 [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html)、[STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html) 与 CubeMX 提示的 STM32CubeF4 固件包。
- 注意新工作流：CubeIDE 2.x 将 CubeMX 独立出来，配置和代码生成在独立 CubeMX 内完成，再将项目导入 IDE；早期版本则可在 IDE 内编辑 .ioc。以下统一采用独立 CubeMX。

## 2. CubeMX 生成工程

1. Board Selector 搜索 NUCLEO-F401RE，选择该开发板，使用板上默认初始化选项。
2. Pinout & Configuration 中检查 PA5 设为 GPIO_Output，输出推挽，初始值 Low。PC13 是蓝色用户按键。本课不必启用该按键中断。
3. System Core → SYS 的 Debug 选 Serial Wire（保留 PA13、PA14 的 SWD 功能）。
4. 在 Clock Configuration 中选择 HSI 时钟（内部 16 MHz RC），AHB、APB1、APB2 分频均为 1，确认 SYSCLK、HCLK、PCLK1、PCLK2 均 16 MHz。板上更高频默认配置并不是错误，但后续课程的定时器数字以本文 16 MHz 为准。
5. Project Manager 设置项目名 Blink、保存目录，Toolchain/IDE 选择 STM32CubeIDE，再点击 Generate Code。
6. 启动 CubeIDE，File → Import → STM32 Project（不同版本可选 STM32CubeMX/STM32CubeIDE Project 或已有工程）选择生成目录，将其导入工作区。

## 3. 哪些文件该改？

~~~text
Blink/
├── Blink.ioc             # 硬件配置的源文件
├── Core/
│   ├── Inc/main.h        # 引脚定义、函数声明
│   └── Src/
│       ├── main.c        # 初始化与主循环
│       ├── stm32f4xx_hal_msp.c  # 底层资源绑定
│       └── stm32f4xx_it.c       # 中断入口
├── Drivers/              # ST HAL 与 CMSIS
└── STM32F401RETX_FLASH.ld # 链接布局，文件名可能因生成配置变化
~~~

CubeMX 再生代码时会重写生成区域。修改放进 USER CODE BEGIN/END 标记之间，或者新建自己的 .c/.h 文件，务必用 Git 留下 .ioc 和源码。

## 4. 编写闪灯程序

打开 main.c。找到 CubeMX 已经生成的 HAL_Init、SystemClock_Config、MX_GPIO_Init。这些函数负责初始化，无需重复创建 main。将以下两行放到 while (1) 的 USER CODE BEGIN 3 区域。

~~~c
HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
HAL_Delay(500);
~~~

PA5 是板上的 LD2 绿色 LED，HAL_GPIO_TogglePin 每次翻转电平，HAL_Delay 等待约 500 ms，所以一轮亮灭周期约 1 秒。

构建工程（Project → Build），确认编译没有 error。Debug/Run 通过 ST-LINK 下载固件；如果进入调试后停在 main 初始断点，点击 Resume。此时无需外接 LED 或电阻，因开发板已包含该电路。

## 5. 用调试器理解程序

在 HAL_GPIO_TogglePin 一行打断点，按 Resume，观察执行停下，再用 Step Over 连续两次查看行为。切换 Registers 或 SFR 窗口看 GPIOA 的输出寄存器 ODR：位 5 对应 PA5。GPIO 调用不是向网络 API 请求服务，而是最终访问硬件映射寄存器。

| 故障现象 | 优先检查 |
|---|---|
| 找不到 ST-LINK | 数据线、USB 接口、驱动、ST-LINK 固件 |
| 下载成功却不闪 | 是否在断点暂停？PA5 是否确实为输出模式？ |
| 闪灯速度错误 | HAL tick 时基、时钟配置、延时参数 |
| CubeMX 再生后代码消失 | 是否写入 USER CODE 区域？ |

## 练习

将 500 ms 改为 100 ms，烧录比较变化；尝试只修改 LED 调用次序，把闪灯改成短亮长灭。不要通过改时钟频率来控制闪烁；业务间隔与硬件频率是不同层次。

下一篇：[GPIO、按键、防抖和中断](/blog/embedded-development/gpio-input-interrupt)

## 官方资料

- [ST NUCLEO-F401RE 产品及板卡手册 UM1724](https://www.st.com/en/evaluation-tools/nucleo-f401re)
- [ST CubeIDE 2.0 工作流](https://community.st.com/stm32-mcus-60/stm32cubeide-2-0-0-workflow-tutorial-160701)
- [STM32F401 参考手册 RM0368](https://www.st.com/resource/en/reference_manual/DM00096844.pdf)
