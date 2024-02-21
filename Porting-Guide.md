# GR533x移植RT-Thread 说明

[TOC]

## 1. 基础信息

 1.   GR533x SDK 基础版本 : GR533x_v1.0.0_fcba7bb5
2.   RT-Thread 基础版本   : v4.0.4
3.   移植状态:
- GR533x 适配 RT-Thread OS, 支持休眠和蓝牙广播 
- GR533x 根据 RT-Thread 驱动框架要求, 适配 PIN、SPI、UART、I2C 模块, 并提供了基础的测试示例工程
- 示例工程路径:  ${RTT_SDK}\bsp\goodix\gr533x,  提供了 keil IDE 和 scons 命令行两种构建方式
- GR533x 作为引用包整体放置于  ${RTT_SDK}\sdk\GR533x



## 2. 外设移植说明

外设的移植是参考RT-Thread 移植框架要求进行, 参考: [I/O设备模型 (rt-thread.org)](https://www.rt-thread.org/document/site/#/rt-thread-version/rt-thread-standard/programming-manual/device/device)

### 2.1 PIN 模块

1. PIN 编号 （PIN_NUMBER）是用的芯片的PAD 编号, QFN32封装是 1-32; QFN48封装是1-48, (0占位用, 不计入PIN); 封装选择用宏 GR533x_PACKAGE_TYPE 控制, 默认配置为 DFN48

2. 芯片不支持 PIN_MODE_OUTPUT_OD 模式, PIN_MODE_OUTPUT_OD 实际设置为 PIN_MODE_OUTPUT 模式

3. PIN 目前支持的映射表如下， rt_pin_get 接口输入为 PIN_NAME, 返回为 PIN_NUMBER.

| **QFN32** | **IO NAME** | **PIN_NAME** | **PIN_NUMBER** |      | **QFN48** | **IO NAME** | **PIN_NAME** | **PIN_NUMBER** |
| --------- | ----------- | ------------ | -------------- | ---- | --------- | ----------- | ------------ | -------------- |
|           | GPIOA.0     | "PA.0"       | 8              |      |           | GPIOA.0     | "PA.0"       | 6              |
|           | GPIOA.1     | "PA.1"       | 9              |      |           | GPIOA.1     | "PA.1"       | 7              |
|           |             |              |                |      |           | GPIOA.2     | "PA.2"       | 8              |
|           |             |              |                |      |           | GPIOA.3     | "PA.3"       | 9              |
|           |             |              |                |      |           | GPIOA.4     | "PA.4"       | 10             |
|           |             |              |                |      |           | GPIOA.5     | "PA.5"       | 11             |
|           |             |              |                |      |           | GPIOA.6     | "PA.6"       | 12             |
|           |             |              |                |      |           | GPIOA.7     | "PA.7"       | 13             |
|           |             |              |                |      |           | GPIOA.8     | "PA.8"       | 40             |
|           |             |              |                |      |           | GPIOA.9     | "PA.9"       | 41             |
|           |             |              |                |      |           | GPIOA.10    | "PA.10"      | 42             |
|           |             |              |                |      |           | GPIOA.11    | "PA.11"      | 43             |
|           |             |              |                |      |           | GPIOA.12    | "PA.12"      | 44             |
|           |             |              |                |      |           | GPIOA.13    | "PA.13"      | 45             |
|           |             |              |                |      |           |             |              |                |
|           |             |              |                |      |           | MSIO.0      | "PM.0"       | 28             |
|           |             |              |                |      |           | MSIO.1      | "PM.1"       | 27             |
|           |             |              |                |      |           | MSIO.2      | "PM.2"       | 26             |
|           | MSIO.3      | "PM.3"       | 20             |      |           | MSIO.3      | "PM.3"       | 25             |
|           | MSIO.4      | "PM.4"       | 19             |      |           | MSIO.4      | "PM.4"       | 24             |
|           | MSIO.5      | "PM.5"       | 18             |      |           | MSIO.5      | "PM.5"       | 23             |
|           | MSIO.6      | "PM.6"       | 17             |      |           | MSIO.6      | "PM.6"       | 22             |
|           | MSIO.7      | "PM.7"       | 16             |      |           | MSIO.7      | "PM.7"       | 21             |
|           | MSIO.8      | "PM.8"       | 22             |      |           | MSIO.8      | "PM.8"       | 30             |
|           | MSIO.9      | "PM.9"       | 21             |      |           | MSIO.9      | "PM.9"       | 29             |
|           |             |              |                |      |           |             |              |                |
|           | AON_GPIO.0  | "PO.0"       | 23             |      |           | AON_GPIO.0  | "PO.0"       | 31             |
|           | AON_GPIO.1  | "PO.1"       | 24             |      |           | AON_GPIO.1  | "PO.1"       | 32             |
|           | AON_GPIO.2  | "PO.2"       | 26             |      |           | AON_GPIO.2  | "PO.2"       | 34             |
|           | AON_GPIO.3  | "PO.3"       | 27             |      |           | AON_GPIO.3  | "PO.3"       | 35             |
|           | AON_GPIO.4  | "PO.4"       | 28             |      |           | AON_GPIO.4  | "PO.4"       | 36             |
|           | AON_GPIO.5  | "PO.5"       | 29             |      |           | AON_GPIO.5  | "PO.5"       | 37             |
|           | AON_GPIO.6  | "PO.6"       | 30             |      |           | AON_GPIO.6  | "PO.6"       | 38             |
|           |             |              |                |      |           | AON_GPIO.7  | "PO.7"       | 39             |



### 2.2 I2C 模块

1. I2C 支持两个实例设备,注册名为 "i2c0", "i2c1"
2. I2C 支持三种工作模式:
   - I2C_XFER_MODE_POLL : 轮询传输模式
   - I2C_XFER_MODE_IRQ  : 中断传输模式
   - I2C_XFER_MODE_DMA  : DMA传输模式
     - TX 和 RX支持分开使能DMA 通道
     - 配置为 DMA_Channel_DISABLE 关闭对应的 DMA 功能, 则对应的 读/写不能工作

3. 注意事项
   - 目前不支持 RT_I2C_NO_START、RT_I2C_IGNORE_NACK、RT_I2C_NO_READ_ACK、RT_I2C_NO_STOP 几种操作模式
   - 由于RT-Thread 驱动框架没有提供初始化/配置入口 (control 方式实现不完善), 目前模块初始化随 bus 注册一起完成, 需要用户再头文件根据实际进行宏配置
   - i2c_bus_control 暂时空实现
   - I2C 模块建议优先用轮询或中断方式访问, 不优先推荐DMA方式
   - 如果要使用 10bit 地址模式, 请通过 rt_i2c_msg 的 flags 标记传递 RT_I2C_ADDR_10BIT



### 2.3 SPI 模块

1. SPI 支持1个实例设备, 注册名为 "spi0", 目前支持 SPI Master
2. SPI 支持三种工作模式
   - SPI_XFER_MODE_POLL : 轮询传输模式
   - SPI_XFER_MODE_IRQ  : 中断传输模式
   - SPI_XFER_MODE_DMA  : DMA传输模式
     - TX 和 RX支持分开使能DMA 通道
     - 配置为 DMA_Channel_DISABLE 关闭对应的 DMA 功能
     - 注意如果 关闭了某侧DMA 通道, DEV_UART1_FLAG 对应的能力标志也要移除

3. 使用注意:
   - 由于 RT-Thread 驱动框架的侵入性, 如果使能IRQ 和DMA 接收工作方式, 会启动一个独立的 thread 处理IRQ/DMA 接收数据的工作
   - SPI 默认推荐使用 DMA 方式



### 2.4 UART 模块

1. UART 支持两个实例设备,注册名为 "uart0", "uart1"
2. UART 支持三种工作模式
   - UART_XFER_MODE_POLL
   - UART_XFER_MODE_IRQ
   - UART_XFER_MODE_DMA
     - TX 和 RX支持分开使能DMA 通道
     - 配置为 DMA_Channel_DISABLE 关闭对应的 DMA 功能
     - 注意如果 关闭了某侧DMA 通道, DEV_UART1_FLAG 对应的能力标志也要移除
   - 注意:
     - 如果宏没有配置 DMA能力, 就不会进行dma 的初始化, 应用就不能再使用对应通道的dma 进行通讯
     - 由于 RT-T 驱动框架的侵入性, 如果使能IRQ 和DMA 接收工作方式, 会启动一个独立的 thread 处理IRQ/DMA 接收数据的工作


3. 举例配置 UART1 的能力为 TX支持DMA & IRQ, RX 仅支持 IRQ 方式

   ![](./image/uart_cfg_demo.png) 



## 3. 可能的bug

移植中存在的可能异常逻辑代码, 通过编号NO.100x搜索查看,存在Bug隐患

- NO.1001

putc 返回值-1, 会等完成, 然后continue:

如果-1表示发送没有完成,rt_completion_wait 后使用continue, 直接从循环开始,导致数据会再发一次; 如果-1表示传输错误, 那 rt_completion_wait 在等什么呢?  当putc 返回失败时可能触发bug

- NO.1002

serial->ops->control(serial, RT_DEVICE_CTRL_CONFIG, (void *)..)  在串口设备代码中RT_DEVICE_CTRL_CONFIG既搭配 传输标志使用, 又搭配config参数使用, 导致移植层存在歧义. 目前处理方法将通过RT_DEVICE_CTRL_CONFIG 配置能力标记的代码, 修改为通过 RT_DEVICE_CTRL_SET_INT 完成.  注意观察是否有没有考虑周全的bug

## 4. 默认配置

可以通过头文件drv_porting_uart.h修改 UART 的参数配置, 目前 默认将 "uart0" 配置为系统 console使用, 主要进行日志打印, 将 "uart1" 配置为通信测试串口

 