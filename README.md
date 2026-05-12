# CWPS-9000 Main Controller Bootloader (XCP)

## 项目简介

CWPS-9000 主控板的 OpenBLT 引导加载程序，基于 XCP 协议实现固件在线升级。

## 硬件平台

- **MCU**: STM32F407VET6 (ARM Cortex-M4, 168MHz)
- **外部晶振**: 8MHz (HSE)
- **开发环境**: Keil MDK-ARM + STM32CubeMX

## 通信接口

| 接口 | 配置 | 用途 |
|------|------|------|
| CAN1 | 500kbps, BS1=7TQ, BS2=6TQ | 固件升级数据通道 |
| USART2 | UART 模式 | 固件升级数据通道 |

## 升级机制

采用 RTC 备份寄存器 (RTC_BKP_DR0) 实现无缝跳转：

- **正常上电/复位**: 检测 APP 校验和，校验通过则直接跳转（零延迟）
- **APP 请求升级**: APP 写入标志 `0xDEADBEEF` 后软复位，Bootloader 进入升级模式
- **升级中断恢复**: 掉电后标志丢失，Bootloader 校验 APP 完整性决定是否跳转

## 目录结构

```
├── Core/                    # STM32CubeMX 生成的外设初始化代码
│   ├── Inc/                 # 头文件
│   └── Src/                 # 源文件 (main.c, gpio.c, usart.c, can.c, rtc.c)
├── Drivers/                 # STM32 HAL 库及 CMSIS
│   ├── CMSIS/               # Cortex-M 及设备支持
│   └── STM32F4xx_HAL_Driver/# HAL 驱动
├── MDK-ARM/                 # Keil 工程文件
├── OpenBLT/                 # OpenBLT 引导加载程序核心
│   ├── App/                 # 应用层配置及钩子函数 (blt_conf.h, hooks.c)
│   ├── Core/                # OpenBLT 核心模块 (boot, xcp, com, backdoor, cop, nvm)
│   ├── Port/                # 移植适配层 (cpu_comp.c)
│   └── Target/              # 目标相关驱动 (flash, rs232, can, timer, nvm, cpu)
└── bootloader_xcp_cwps9000_main_ctrl.ioc  # STM32CubeMX 工程配置
```

## 编译与使用

1. 使用 Keil MDK-ARM 打开 `MDK-ARM/bootloader_xcp_cwps9000_main_ctrl.uvprojx`
2. 编译生成固件
3. 使用 OpenBLT 主机工具 (如 MicroBoot) 通过 CAN 或串口进行固件升级

## 注意事项

- 引导加载程序存储区域与 APP 区域需在链接脚本中正确划分，避免地址冲突
- APP 通过向 RTC_BKP_DR0 写入 `0xDEADBEEF` 并执行软复位来触发升级模式
- 修改外设配置时请使用 STM32CubeMX 编辑 `.ioc` 文件后重新生成代码

## 依赖

- [OpenBLT](https://www.feaser.com/openblt/) - 开源引导加载程序框架 (GPL v3)
- STM32F4xx HAL 库