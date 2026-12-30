---
title: "STM32 入门 05｜I²C 总线与 TMP102 温度传感器"
date: "2026-12-30"
updatedAt: "2026-12-30T05:17:57Z"
author: "Admin"
summary: "完成 3.3V I²C 传感器接线、地址确认、寄存器读取和有符号数据转换，学会辨别通信错误。"
tags: "STM32,I2C,TMP102,传感器,寄存器"
---

## 1. 为什么 I²C 可以让很多设备共享两根线？

UART 一般是点对点、双方约定传输速率的异步通信。I²C 通过 SCL 时钟线和 SDA 数据线同步传输，设备有地址，共享总线。两根线通常采用开漏驱动：器件拉低线路表示低电平，释放线路后由上拉电阻拉高。

![开发板与温度传感器接线](./wiring.svg)

本课选用 TI TMP102 的 3.3V 模块（购买模块前核对是否真的是 TMP102，供电及上拉电路依据模块资料）。裸芯片工作电压范围 1.4~3.6V；不要把它直接接到 5V。

| Nucleo-F401RE | TMP102 模块 |
|---|---|
| 3V3 | VCC |
| GND | GND |
| D15 / PB8 | SCL |
| D14 / PB9 | SDA |
| GND | ADD0（模块地址脚若可配置） |

SCL、SDA 都需上拉到 3.3V，若模块已包含上拉则无需重复添加。短线、100 kHz 的实验可从 4.7kΩ 每线作为参考；实际阻值需适配总线电容、器件允许电流及上升时间。断电后接线，避免 SDA/SCL 接错。

## 2. CubeMX 设置

在新 NUCLEO-F401RE 工程中沿用 HSI 16 MHz 基础时钟：

- I2C1 选择 I2C：PB8 → I2C1_SCL，PB9 → I2C1_SDA；Standard Mode 100 kHz、7 位地址。
- USART2 115200 8N1，用于输出温度。参考 [UART 课程](/blog/embedded-development/uart-protocol)。
- 检查 I2C1 引脚为复用开漏，外部上拉至 3.3V。代码生成出 hi2c1 和 huart2 句柄。

将 ADD0 接地时，TMP102 的 7 位地址是 0x48。STM32F4 HAL 的 DevAddress 参数要求将该地址左移 1 位：传入 0x90，不要手工把读位或写位加进去，HAL 会按操作处理。连接 ADD0 到 VCC、SDA、SCL 时分别选择 0x49、0x4A、0x4B；以实际模块焊桥为准。

### 2.1 总线帧和地址到底怎么组成？

总线空闲时 SCL 与 SDA 均为高。SCL 高期间 SDA 从高变低叫 START，从低变高叫 STOP；正常数据位只在 SCL 低期间改变，在高期间稳定。每 8 位数据后还有第 9 个时钟：接收者拉低 SDA 为 ACK（应答），释放为 NACK（无应答）。

![TMP102 读温度寄存器的总线帧](./read-frame.svg)

读取温度寄存器时，先用地址加写位选择器件，发送寄存器指针 0x00；不释放总线，发送重复 START，再用相同地址加读位取得两个字节。

| 总线上传送 | 谁负责应答 |
|---|---|
| START → 0x90（地址 0x48 + 写） | TMP102 ACK |
| 0x00（温度寄存器指针） | TMP102 ACK |
| repeated START → 0x91（地址 0x48 + 读） | TMP102 ACK |
| 高字节 → 低字节 | MCU 对高字节 ACK，对最后一字节 NACK，再 STOP |

最后的 NACK 是 MCU 主动结束读取的正常标记；设备地址阶段的 NACK 则说明未找到应答器件或设备暂时不可用。HAL_I2C_Mem_Read 将上述组合事务封装成一次 API，不需要应用手工拉动 SCL/SDA。这里的“Mem”是支持寄存器指针的外设读写方式，并不意味着将传感器变成了 MCU 的内存地址。

## 3. 从寄存器读取数据

TMP102 通过一个寄存器指针选择内部数据：0x00 是温度，0x01 是配置，0x02/0x03 是温度比较下/上限配置；本课只读取温度，不写入告警设置。新上电默认正常 12 位模式（EM=0），连续转换。若该模块之前被其他固件配置到 extended/shutdown 模式，应先重新上电或按数据手册核对恢复设置。

以正常模式读取两字节温度。有效位左对齐，最低 4 位不作为温度。分辨率每格 0.0625°C。12 位二进制补码的最高位代表符号。

在 USER CODE BEGIN 0 增加函数：

~~~c
static int16_t decode12(uint8_t high, uint8_t low)
{
    uint16_t word = ((uint16_t)high << 8) | low;
    int16_t raw = (int16_t)(word >> 4);
    if ((raw & 0x0800) != 0) {
        raw -= 4096;  // 12 位符号扩展
    }
    return raw;
}

static HAL_StatusTypeDef read_temperature_milli(int32_t *milli)
{
    uint8_t buf[2];
    HAL_StatusTypeDef status = HAL_I2C_Mem_Read(
        &hi2c1, (uint16_t)(0x48U << 1), 0x00U,
        I2C_MEMADD_SIZE_8BIT, buf, sizeof(buf), 100U);
    if (status != HAL_OK) return status;
    if ((buf[1] & 1U) != 0U) return HAL_ERROR; // extended 模式
    // raw /16 摄氏度；转成千分之一度，截断至整数
    *milli = (int32_t)decode12(buf[0], buf[1]) * 1000 / 16;
    return HAL_OK;
}
~~~

验证数据转换的独立样例：

| 收到的两个字节 | 有效 12 位 | 温度 |
|---|---|---:|
| 0x19, 0x00 | 0x190 = 400 | 25°C |
| 0x00, 0x40 | 0x004 = 4 | 0.25°C |
| 0xFF, 0xC0 | 0xFFC = -4 | -0.25°C |
| 0xE7, 0x00 | 0xE70 = -400 | -25°C |

## 4. 打印温度并处理错误

在 USER CODE BEGIN Includes 加入 stdio.h 和 string.h。在 USER CODE BEGIN 2 检查从设备是否回应，并等待初次温度转换（默认连续转换速率 4 Hz，等待 500 ms）：

~~~c
if (HAL_I2C_IsDeviceReady(&hi2c1, 0x48U << 1, 3U, 100U) != HAL_OK) {
    const char msg[] = "TMP102 not ready\r\n";
    (void)HAL_UART_Transmit(&huart2, (uint8_t *)msg, sizeof(msg) - 1U, 100U);
}
HAL_Delay(500);
~~~

在循环中，每秒打印温度（用整数 m°C 输出，避免直接依赖浮点 printf 的链接设置）：

~~~c
int32_t milli;
char msg[64];
HAL_StatusTypeDef status = read_temperature_milli(&milli);
if (status == HAL_OK) {
    snprintf(msg, sizeof(msg), "temperature=%ld mC\r\n", (long)milli);
} else {
    snprintf(msg, sizeof(msg), "READ ERROR, status=%u\r\n", (unsigned)status);
}
(void)HAL_UART_Transmit(&huart2, (uint8_t *)msg, (uint16_t)strlen(msg), 100U);
HAL_Delay(1000);
~~~

正常时串口类似 temperature=25125 mC，即 25.125°C。不要误把读取失败的值当作 0°C。若 HAL 返回 HAL_ERROR，可读 HAL_I2C_GetError(&hi2c1) 看 HAL_I2C_ERROR_AF（没有收到期望的 ACK）、HAL_I2C_ERROR_BERR（总线错误）、HAL_I2C_ERROR_ARLO（仲裁丢失）等位标记；本例检测到 extended 模式时自行返回 HAL_ERROR，并非一定是 HAL 通信错误。若返回 HAL_TIMEOUT 或 HAL_BUSY，先检查时钟和引脚电平，必要时断电后重连，再由上层重试，而不是写死无限等待。

## 5. 调试步骤

1. 确认 3.3V 供电与共地；空闲时 SCL、SDA 应为高。
2. 确认地址脚；若无法回应，检查是否被配置到 0x49、0x4A、0x4B。
3. 示波器/逻辑分析仪确认起始、地址及 ACK，区别 NACK 与总线被持续拉低。
4. 温度缓慢变化是正常的热响应。不要用火烤器件，手靠近模块即可观察变化。
5. 若通信成功但温度不合理，先查看原始两个字节、数据模式、符号扩展和量纲。

下一篇：[低速循迹小车](/blog/embedded-development/line-following-car)。

## 官方资料

- [TI TMP102 数据手册](https://www.ti.com/lit/ds/symlink/tmp102.pdf)
- [STM32F4 HAL I2C 源码（地址及寄存器 API）](https://github.com/STMicroelectronics/stm32f4xx-hal-driver/blob/master/Src/stm32f4xx_hal_i2c.c)
- [ST 官方扩展示例中的 F401RE 引脚分配](https://www.st.com/resource/en/user_manual/um2665-getting-started-with-the-xnucleoeeprma2-standard-ic-and-spi-eeprom-memory-expansion-board-based-on-m24xx-and-m95xx-series-for-stm32-nucleo-stmicroelectronics.pdf)
