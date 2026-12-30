---
title: "STM32 入门 03｜USART 串口通信与设备控制协议"
date: "2026-12-30"
updatedAt: "2026-12-30T04:39:38Z"
author: "Admin"
summary: "从串口帧到有限长度命令解析，使用板载虚拟串口控制 LED 并打印状态。"
tags: "STM32,UART,USART,串口协议,C语言"
---

## 1. 串口为什么只需要两根信号线？

异步 UART 在发送线 TX 与接收线 RX 上传输数据，两端约定相同的波特率、数据位、校验、停止位，不需要独立的时钟线。实际设备还需要共同的参考地。115200 8N1 表示每秒约 115200 位，8 个数据位、不校验、1 个停止位；每字节还有 1 个起始位，有效吞吐理论上约为 11520 字节/秒。

![虚拟串口路径](./uart.svg)

NUCLEO-F401RE 默认通过 ST-LINK 虚拟串口连接目标 MCU 的 USART2（PA2 TX、PA3 RX）。用 USB 数据线即可练习，不要同时给这两根引脚接另一个主动输出的串口模块。如果需要外接普通 3.3V TTL 串口，必须核对电平并交叉 TX/RX、共地；传统 RS-232 电平不可以直接接 MCU。

## 2. 配置项目

按 [入门工程](/blog/embedded-development/getting-started) 创建独立项目，设置 16 MHz HSI：

- USART2 → Asynchronous，PA2/PA3；
- Baud Rate 115200，Word Length 8 Bits，Parity None，Stop Bits 1；
- Hardware Flow Control None；本节轮询接收，不启用 USART2 中断；
- PA5 LED 输出，初始 Low。

电脑端用任意串口终端选 ST-LINK Virtual COM Port 对应端口（macOS 可用 ls /dev/cu.usbmodem* 查找），设 115200 8N1。确认终端发送行结束符 LF 或 CRLF。

## 3. 实现简单的按行协议

我们用短字符命令，便于终端手工测试。

| 命令 | 行为 |
|---|---|
| ON | 点亮 LED |
| OFF | 熄灭 LED |
| STATUS | 回复 ON 或 OFF |
| 其他内容 | 回复 ERR |

不能假定一次接收就收到一条完整的命令，也不能往固定数组里无限写入。示例将超长行整行丢弃，直到下一个换行重新同步。

在 main.c USER CODE BEGIN Includes 加入 string.h；把下列函数放进 USER CODE BEGIN 0。CubeMX 已声明 UART_HandleTypeDef huart2。

~~~c
#include <string.h>  /* 放在 USER CODE Includes */
~~~

~~~c
static char line[16];
static uint8_t used = 0;
static uint8_t overflow = 0;

static void reply(const char *s)
{
    (void)HAL_UART_Transmit(&huart2, (uint8_t *)s,
                            (uint16_t)strlen(s), 30U);
}

static void execute_line(void)
{
    if (strcmp(line, "ON") == 0) {
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);
        reply("OK\r\n");
    } else if (strcmp(line, "OFF") == 0) {
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);
        reply("OK\r\n");
    } else if (strcmp(line, "STATUS") == 0) {
        reply(HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_5) == GPIO_PIN_SET
              ? "ON\r\n" : "OFF\r\n");
    } else {
        reply("ERR\r\n");
    }
}

static void accept_byte(uint8_t b)
{
    if (b == '\r') return;
    if (b == '\n') {
        if (overflow) {
            reply("ERR LENGTH\r\n");
        } else if (used > 0U) {
            line[used] = '\0';
            execute_line();
        }
        used = 0U;
        overflow = 0U;
        return;
    }
    if (overflow) return;
    if (b < 32U || b > 126U ||
        used >= sizeof(line) - 1U) {
        overflow = 1U;
        return;
    }
    line[used++] = (char)b;
}
~~~

在 USER CODE BEGIN 2 可以打印一次 ready；在 while (1) 的 USER CODE BEGIN 3 接收一个字节：

~~~c
uint8_t b;
HAL_StatusTypeDef status = HAL_UART_Receive(&huart2, &b, 1U, 2U);
if (status == HAL_OK) {
    accept_byte(b);
} else if (status != HAL_TIMEOUT) {
    /* 丢掉可能损坏的行，等待下一个 LF 重新同步 */
    used = 0U;
    overflow = 1U;
}
~~~

## 4. 验证并了解限制

~~~text
电脑 → ON
设备 ← OK
电脑 → STATUS
设备 ← ON
电脑 → OFF
设备 ← OK
电脑 → this line is too long!
设备 ← ERR LENGTH
~~~

终端如果不发送换行，设备不会执行命令。115200 下 16 字节约 1.4 ms，示例能处理人手输入的低速交互，但不是可靠的高速数据通道。发送回复时使用阻塞 HAL_UART_Transmit，持续高速发送的主机可能让接收出现溢出，需要改成中断或 DMA。

中断版使用 HAL_UART_Receive_IT 并在 HAL_UART_RxCpltCallback 将字节写入有边界的环形缓冲区，再重新挂接接收。主循环负责协议解析。DMA 适合成批数据流，但仍需处理缓冲区边界、丢包与重同步。

## 5. 常见故障

- 完全没有回复：确认端口是板载虚拟串口；TX/RX 引脚是否被配置为 USART2。
- 乱码：先核对波特率、时钟源及 8N1；用逻辑分析仪查看信号。
- 多一行或少一行：CR、LF 与 CRLF 不是同一种发送方式。
- 偶尔丢字节：观察 overrun 错误，降低输入速率，升级到中断/DMA。

下一篇：[定时器与 PWM](/blog/embedded-development/timers-pwm)

## 官方资料

- [ST STM32CubeF4 HAL UART 源码](https://github.com/STMicroelectronics/stm32f4xx-hal-driver/blob/master/Src/stm32f4xx_hal_uart.c)
- [Nucleo-64 板卡手册 UM1724](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf)
