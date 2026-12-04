# MyBL_1.0

基于 STM32F103ZET6 的嵌入式工程，使用 STM32CubeMX 生成，开发环境为 Keil MDK-ARM。

## 功能

- LED0（PB5）每秒翻转一次
- 通过 USART1（PA9 / PA10）重定向 printf，周期性输出 `hello`

## 目录说明

- `Core/`：用户代码与外设初始化
- `Drivers/`：STM32F1 HAL 库
- `MDK-ARM/`：Keil 工程文件
- `MyBL_1.0.ioc`：STM32CubeMX 配置
