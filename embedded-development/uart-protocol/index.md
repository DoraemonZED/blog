---
title: "STM32 入门 03｜USART 串口通信与设备控制协议"
date: "2026-12-30"
updatedAt: "2026-12-30T05:17:57Z"
author: "Admin"
summary: "从串口帧到有限长度命令解析，使用板载虚拟串口控制 LED 并打印状态。"
tags: "STM32,UART,USART,串口协议,C语言"
---

## 1. 串口为什么只需要两根信号线？

异步 UART 在发送线 TX 与接收线 RX 上传输数据，两端约定相同的波特率、数据位、校验、停止位，不需要独立的时钟线。实际设备还需要共同的参考地。115200 8N1 表示每秒约 115200 位，8 个数据位、不校验、1 个停止位；每字节还有 1 个起始位，有效吞吐理论上约为 11520 字节/秒。

![虚拟串口路径](./uart.svg)

### 一帧如何表示一个字符？

UART 空闲状态为高，发送端拉低开始位，随后依次发送低位到高位的 8 个数据位，最后回到高的停止位。例如 ASCII 字母 A = 0x41 = 01000001（从最高位写起），实际发送的数据位顺序为 1、0、0、0、0、0、1、0。

![8N1 发出 A 的实际位顺序](./frame.svg)

若双方约定 115200 波特，1 位时间为 1/115200 秒，约 8.68 μs，8N1 一帧用 10 位约 86.8 μs。UART 的一帧只承载一个字节，不是应用层的一条命令；ON 加 LF 实际发送三个字节的三个帧。UART 与 USART 的区别在于部分 USART 还能使用同步时钟，本例将 USART2 配置在异步模式。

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

不能假定一次接收就收到一条完整的命令，也不能往固定数组里无限写入。

本协议规定最多 15 个可打印 ASCII 字符，使用 LF 或 CRLF 分隔命令，空行忽略，只有尾部的 CR 才合法。超长行、非法字节和通信错误整行丢弃，直到下一个 LF 才恢复接收。电脑等待设备回复再发送下一条命令；否则阻塞发送回复期间可能接收溢出。

在 main.c USER CODE BEGIN Includes 加入 string.h；把下列函数放进 USER CODE BEGIN 0。CubeMX 已声明 UART_HandleTypeDef huart2。

~~~c
#include <string.h>  /* 放在 USER CODE Includes */
~~~

~~~c
static char line[16];
static uint8_t used = 0;
static uint8_t trailing_cr = 0U;
static const char *line_error = NULL;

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
    if (b == '\n') {
        if (line_error != NULL) {
            reply(line_error);
        } else if (used > 0U) {
            line[used] = '\0';
            execute_line();
        }
        used = trailing_cr = 0U;
        line_error = NULL;
        return;
    }
    if (line_error != NULL) return;
    if (b == '\r' && !trailing_cr) {
        trailing_cr = 1U;
        return;
    }
    if (trailing_cr || b < 32U || b > 126U) {
        line_error = "ERR FORMAT\r\n";
        return;
    }
    if (used >= sizeof(line) - 1U) {
        line_error = "ERR LENGTH\r\n";
        return;
    }
    line[used++] = (char)b;
}
~~~

在 USER CODE BEGIN 2 可以打印一次 ready。这里选择直接轮询 F401 USART2 的 SR/DR 接收寄存器（USART 初始化与发送仍由 HAL 负责），目的是同时观察接收数据和错误状态。不要再用 HAL_UART_Receive 或接收中断同时消费 DR。

F401 的 RXNE 表示接收寄存器有未读数据；ORE 表示下一帧到达时前一帧仍未读取，数据已丢；FE（帧错误）可能是停止位不正确，NE（噪声错误）表示采样异常。这些错误可通过读取 SR 后读取 DR 清除，依据 RM0368 的 USART 章节；其他系列可能使用 ISR/RDR/ICR，不能照抄 F4 寄存器。while (1) 的 USER CODE BEGIN 3 中：

~~~c
uint32_t sr = USART2->SR;
if (sr & (USART_SR_ORE | USART_SR_FE | USART_SR_NE | USART_SR_PE)) {
    (void)USART2->DR; // SR 已读，接着读 DR 清除错误
    used = trailing_cr = 0U;
    line_error = "ERR RX\r\n";
} else if (sr & USART_SR_RXNE) {
    accept_byte((uint8_t)USART2->DR);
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

以下边界也应测试（在串口终端开启 LF 或 CRLF，电脑等待回复）：

| 测试输入 | 预期 |
|---|---|
| STATUS + LF 或 CRLF | 得到实际 LED 电平 |
| O、N 分两次发送，最后 LF | ON 被合并为一条命令，只执行一次 |
| O + CR + N + LF | ERR FORMAT，不执行 ON |
| 空行 | 不执行任何动作 |
| 16 个字符 + LF，再发送 STATUS + LF | ERR LENGTH，下一条恢复正常 |
| 非 ASCII 控制字节 + LF | ERR FORMAT |

终端如果不发送换行，设备不会执行命令；以后补一个换行仍可能执行累积的命令，本简化协议没有帧超时。若上位机重连，先发送单个明确非法的 0x00 字节再发送 LF（需要串口工具的十六进制发送），使旧的未完成行被丢弃；然后使用 STATUS 查询。115200 下 16 字节约 1.4 ms，连续高速发送的情况应改用中断或 DMA，不宜通过放大缓冲区就宣称可靠。对可靠控制还需命令校验、序号、超时及错误恢复等。本例只操作 LED，不适用于安全相关执行器。

中断版使用 HAL_UART_Receive_IT 并在 HAL_UART_RxCpltCallback 将字节写入有边界的环形缓冲区，再重新挂接接收。主循环负责协议解析。DMA 适合成批数据流，但仍需处理缓冲区边界、丢包与重同步。

## 5. 常见故障

- 完全没有回复：确认端口是板载虚拟串口；TX/RX 引脚是否被配置为 USART2。
- 乱码：先核对波特率、时钟源及 8N1；用逻辑分析仪查看信号。
- 多一行或少一行：CR、LF 与 CRLF 不是同一种发送方式。
- 偶尔丢字节：观察 overrun 错误，降低输入速率，升级到中断/DMA。

下一篇：[定时器与 PWM](/blog/embedded-development/timers-pwm)

## 官方资料

- [ST STM32CubeF4 HAL UART 源码](https://github.com/STMicroelectronics/stm32f4xx-hal-driver/blob/master/Src/stm32f4xx_hal_uart.c)
- [RM0368 F401 USART 寄存器参考](https://www.st.com/resource/en/reference_manual/DM00096844.pdf)
- [Nucleo-64 板卡手册 UM1724](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf)
