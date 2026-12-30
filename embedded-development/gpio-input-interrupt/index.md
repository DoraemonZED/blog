---
title: "STM32 入门 02｜GPIO、按键防抖和外部中断"
date: "2026-12-30"
updatedAt: "2026-12-30T05:17:57Z"
author: "Admin"
summary: "从输入与输出电路出发，实现不阻塞的按键控制，并理解 EXTI 中断的使用边界。"
tags: "STM32,GPIO,EXTI,中断,防抖"
---

## 1. GPIO 到底是什么？

GPIO 可以配置为输入、输出、复用功能或模拟模式。输出模式由 MCU 主动驱动引脚；输入模式读取外部电平。如果把两个推挽输出直接连接且电平相反，可能形成短路，因此连接设备之前总要先查两边引脚功能。

| 模式 | 常见用途 |
|---|---|
| Push-pull 推挽 | 驱动板载 LED |
| Open-drain 开漏 | I²C 数据线；外部上拉使高电平恢复 |
| Input floating | 已由外部电路确定电平的输入 |
| Input pull-up/down | 线路断开时保持一个预定逻辑电平 |
| Alternate function | 让 UART、TIM 等外设占用引脚 |

NUCLEO-F401RE 的蓝色 B1 用户键连接 PC13，板载 LD2 LED 连接 PA5。B1 默认未按高、按下低（使用板上原电路，应在调试器里实际验证状态）；因此低电平表示键按下，并不表示所有按键都采用这个逻辑。

### 1.1 从 HAL 函数看到硬件寄存器

GPIO 寄存器不是普通变量，而是映射到 MCU 外设的地址，C 中由 CMSIS 头文件提供对应结构体。先查 RM0368 的 GPIO 寄存器表：

| 寄存器 | 在本课的作用 |
|---|---|
| MODER | 每个引脚两位，GPIO 输出是 01（PA5 对应位 11:10） |
| OTYPER / PUPDR | 选择推挽或开漏，以及内部上拉、下拉方式 |
| AFRL / AFRH | 当 MODER 选择复用功能时决定 AF 编号 |
| IDR | 读取引脚实际采样逻辑状态 |
| ODR | 保存输出锁存值 |
| BSRR | 用一次寄存器写入独立置位或清除输出位，不必先读 ODR |

例如初始化 GPIOA 时 RCC 要打开 GPIOA 时钟。PA5 已设置输出后，HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET) 等价于用 BSRR 的低 16 位触发置位。下面两行仅是等价的底层观察示例，不要再加到防抖程序里：

~~~c
GPIOA->BSRR = (1UL << 5);        // 置位 PA5：LD2 亮
GPIOA->BSRR = (1UL << (5 + 16)); // 清除 PA5：LD2 灭
~~~

直接写 ODR=32 会覆盖其他输出位；ODR |= 32 需要读、改、写，若不同中断也修改同一寄存器可能丢更新。BSRR 在指定位置通过一次写操作避免此类竞争，但它并不自动解决两段业务代码争用同一个输出的问题。

![按键触点与防抖](./bounce.svg)

## 2. 为什么按一次可能收到多次变化？

机械触点闭合时会抖动。若程序检测到电平下降就直接翻转 LED，一次真实按下可能产生多个边沿。防抖的本质不是简单等一会儿，而是确认候选状态持续稳定。

## 3. 配置 GPIO 并实现非阻塞防抖

新建工程，沿用 [16 MHz HSI 的基础配置](/blog/embedded-development/getting-started)：

- PA5：GPIO_Output，初始 Low、推挽。
- PC13：GPIO_Input，保持板载电路默认上下拉，不额外接线。
- 保留 SWD 调试接口。

在 main.c 的 USER CODE BEGIN PV 中增加状态变量：

~~~c
static GPIO_PinState candidate;
static GPIO_PinState stable;
static uint32_t changed_at;
~~~

在 GPIO 初始化之后的 USER CODE BEGIN 2 初始化：

~~~c
candidate = HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13);
stable = candidate;
changed_at = HAL_GetTick();
~~~

在 while (1) 的 USER CODE BEGIN 3 中加入：

~~~c
uint32_t now = HAL_GetTick();
GPIO_PinState raw = HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13);

if (raw != candidate) {
    candidate = raw;
    changed_at = now;
}
if (candidate != stable &&
    (uint32_t)(now - changed_at) >= 30U) {
    stable = candidate;
    if (stable == GPIO_PIN_RESET) {
        HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
    }
}
~~~

现在按下翻转一次，持续按住不会重复触发，松开不改变 LED；快速抖动先改变 candidate，而 stable 只接受持续 30 ms 的新状态。

使用无符号减法 now - changed_at 可处理计数器正常回绕，前提是检测间隔不跨越一个完整 32 位 tick 周期。

## 4. 外部中断 EXTI 是否更好？

轮询主循环必须频繁检查引脚。中断则在电平变化时由硬件触发，让程序临时进入中断处理过程。这对于低功耗或不频繁的事件很有帮助，但机械抖动仍然存在。

如果要练习 EXTI，另建一个项目配置 PC13 为 GPIO_EXTI13，下降沿触发，开启 EXTI line[15:10] interrupts。SYSCFG 把 EXTI13 选择为 GPIOC 的第 13 脚，EXTI 配置下降沿并置起挂起标志，NVIC 决定 CPU 是否进入中断；GPIOA 的 PA13 和 GPIOC 的 PC13 不可能同时独占 EXTI13。

![外部中断路径](./exti.svg)

让 CubeMX 生成中断入口，检查 stm32f4xx_it.c 调用 HAL_GPIO_EXTI_IRQHandler(GPIO_PIN_13)，HAL 检查并清除挂起位后进入用户回调。以下是 EXTI 的边沿通知观察实验，不替代上一节的完整防抖。

~~~c
/* USER CODE BEGIN 0 */
static volatile uint32_t button_edges = 0U;
static uint32_t observed_edges = 0U;

void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if (GPIO_Pin == GPIO_PIN_13) {
        ++button_edges;   // 只由这个 ISR 更新
    }
}
/* USER CODE END 0 */
~~~

在主循环 USER CODE BEGIN 3 中采样事件计数（用调试器看 observed_edges）：

~~~c
uint32_t snapshot = button_edges;
if (snapshot != observed_edges) {
    observed_edges = snapshot;
    // 收到一批边沿通知；不在这里直接翻转 LED
}
~~~

Cortex-M4 上对自然对齐的 32 位对象的一次读写是单次访问；volatile 提醒编译器该变量可能在主循环之外改变，并不让任意复杂表达式变成原子操作。这里只让一个 ISR 增加计数，主循环不写入共享计数器，因此不需要用读后清零的标志。一次机械按压仍可能制造多个边沿；如果多个边沿发生在挂起未处理时，硬件也可能合并事件。若实际目的是一次按压翻灯，继续用上一节的稳定电平逻辑。

中断中不要 HAL_Delay、访问长耗时 I²C 或大量打印日志：这些操作会推迟其他任务，还可能等待无法及时执行的 tick 中断。

## 5. 测试清单

| 操作 | 预期 |
|---|---|
| 按一下 | LED 状态仅翻转一次 |
| 保持按住 | LED 不再翻转 |
| 松开 | LED 不变 |
| 再按一次 | LED 恢复原状态 |
| 业务循环同时执行其他工作 | 不依赖 30 ms 阻塞等待 |

**常见坑：** 如果每次都读到 1，先检查 PC13 是否是输入、板上按键焊桥连接是否正常；如果读到过多边沿，先确认防抖计时。不要为了让读数变化而随意加电源线。

下一篇：[USART 串口与命令协议](/blog/embedded-development/uart-protocol)

## 官方资料

- [ST Nucleo-64 板卡手册 UM1724](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf)
- [STM32F4 HAL GPIO 驱动](https://github.com/STMicroelectronics/stm32f4xx-hal-driver/blob/master/Src/stm32f4xx_hal_gpio.c)
- [STM32F401 参考手册](https://www.st.com/resource/en/reference_manual/DM00096844.pdf)
