# RL78/G23 IICA0：24C32 EEPROM 读写与回读校验

[English documentation](README.en.md) · [IICA0 驱动](src/smc_gen/Config_IICA0/Config_IICA0.c) · [主程序](src/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.c)

## 1. 项目背景与范围

本工程是基于 RL78/G23 的 IICA0 主机读写示例，采用 e² studio / Smart Configurator 生成的驱动，面向 24C32 兼容串行 EEPROM。核心目标是以最小应用程序打通“写入指定地址 → 等待内部写周期 → 设置地址指针 → 回读 → 比较”的完整链路。适合学习 IICA 硬件外设、7 位从地址与实际总线地址字节的区别、异步中断驱动，以及超时诊断。

仓库原描述为 “V1.0 function success”。本说明依据当前已提交的源代码与配置整理，未重新连接硬件、编译或实测 SCL 波形；下列预期值不能代替实验记录。此 demo 会覆盖 EEPROM 的 0x0008–0x0011 区域，不要在存有重要数据的芯片上直接运行。

## 2. 硬件连接

![IICA0 hardware connection overview / 硬件连接示意](docs/iica0-wiring.svg)

> Conceptual wiring only / 原理连接示意（非原板原理图、非实测波形）。

| 项目 | 当前工程属性 / 接线建议 |
|---|---|
| MCU | Smart Configurator 选择 R7F100GLGxFB；项目名 100GLG，板型 user_board |
| SCL | SCLA0，配置文件分配物理引脚 17 |
| SDA | SDAA0，配置文件分配物理引脚 18 |
| EEPROM | 24C32（32 Kbit，即 4096 字节）；具体厂家、封装和工作电压未记录 |
| 地址 | 固件使用写地址字节 0xAE，7 位地址为 0x57；按所用 EEPROM 数据手册核对地址选择脚，不能把 0xAE 直接填入要求 7 位地址的解码器 |
| 供电及上拉 | MCU、EEPROM 电源和地按各器件规格连接；SCL/SDA 需要合适的外部上拉到兼容 I/O 电源，确认原板是否已有上拉、电源是否一致、写保护 WP 状态；未记录上拉阻值与板级电源 |
| 调试 | 使用支持 RL78/G23 的调试器（例如 E2 Lite）及正确的接线；实际探针型号未记录 |

接线完成后先确认 SCL、SDA 空闲为高；使用逻辑分析仪或示波器同时观察两线。如果总线为低，应先断电检查短路、从设备供电和上拉，不要用 MCU 强推高电平来清总线。

## 3. 软件与时钟配置

| 配置项 | 源文件确认值 |
|---|---|
| IDE / 工程类型 | e² studio CDT + Smart Configurator；IDE 的完整发行版本未记录 |
| 工具链 | CC-RL v1.12.01（.cproject） |
| Build configuration | HardwareDebug；.scfg 中工具链配置为 release |
| 生成组件 | Config_IICA0 / Code Generator 1.5.0；FULL_API |
| CPU / fCLK | HOCO 32 MHz，fCLK=32 MHz |
| IICA 计数时钟 | fCLK/2，16 MHz（配置） |
| IICA 速度模式 | Standard，目标 100000 Hz |
| IICWL0 / IICWH0 | 0x4C / 0x55（76 / 85） |
| IICA0 本机地址配置 | SVA0=0x10；它不是 EEPROM 对端地址 |
| INTIICA0 | Level 3，发送完成、接收完成及错误回调均生成 |

[Smart Configurator 原配置](RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.scfg) · [IDE 编译配置](.cproject) · [IICA0 寄存器宏](src/smc_gen/Config_IICA0/Config_IICA0.h)

32 MHz / 2 = 16 MHz，所以计数时钟单位 62.5 ns；100 kHz 的理想 SCL 周期为 10 µs。IICWL/IICWH 的实际计数规则、内部延迟与物理上升时间需按硬件手册和波形判断，不能简单将两个寄存器值相加当作精确实测周期。

## 4. 软件流程与总线事务

```mermaid
flowchart TD
    A["启动 / EI()"] --> B["填写 write_data: 00 08 + 20…29"]
    B --> C["Master_Send: 12 bytes"]
    C --> D["启动返回成功：延时 5 ms"]
    D --> E["Master_Send: 地址 00 08"]
    C -->|启动失败| E
    E --> F["延时 1 ms；检查返回值"]
    F -->|成功| G["Master_Receive: 10 bytes"]
    G --> H["启动成功：延时 5 ms"]
    H --> I{"逐字节比较"}
    I -->|一致| J["compare_ok=1; success=0x88"]
    I -->|不一致| K["compare_ok=0"]
    F -->|失败| L["while(1)"]
    G -->|启动失败| L
    J --> L
    K --> L
```

### 4.1 写入帧

```text
S  AE  ACK  00  ACK  08  ACK  20  ACK  ...  29  ACK  P
   ↑写地址   ↑字地址高字节 ↑低字节   ↑10 个数据字节
```

数据区地址 0x0008–0x0011，值依次为 0x20–0x29。固件向发送函数传入 12 字节，加上对端地址字节，总线有 13 个字节时钟（每字节含 ACK 共 9 个 SCL 脉冲）。以 100 kHz 理想粗估 117×10 µs=1.17 ms，不含 START、STOP、软件及拉伸；5 ms 固定延时是 demo 做法，写周期按具体 EEPROM 规格验证。

### 4.2 地址设置及回读

```text
S AE ACK 00 ACK 08 ACK P   (软件延时 1 ms)
S AF ACK 20 ACK 21 ACK ... 28 ACK 29 NACK P
```

这是当前代码期望的总线流程，不是仪器捕获。发送完成回调及接收完成回调各通过 SPT0 请求 STOP，故地址设置与读事务分开，不能描述成无 STOP 的 repeated START 方案。最后一字节接收逻辑设置 ACKE0=0，期望主机 NACK 再结束读操作；具体器件是否接受 STOP 后保留地址指针应核对 EEPROM 手册。

## 5. 驱动与应用层关系

| 源文件 | 职责 |
|---|---|
| [主程序](src/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.c) | 数据准备、三笔事务、回读比较 |
| [Config_IICA0.c](src/smc_gen/Config_IICA0/Config_IICA0.c) | 外设初始化、START 检测、发送／接收入口 |
| [Config_IICA0_user.c](src/smc_gen/Config_IICA0/Config_IICA0_user.c) | INTIICA0 ISR、对端 ACK 检测、收发计数和最终 STOP |
| [Config_IICA0.h](src/smc_gen/Config_IICA0/Config_IICA0.h) | API 和寄存器配置宏 |
| [项目配置](RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.scfg) | MCU、引脚、时钟和驱动版本 |
| [HardwareDebug](HardwareDebug/) | 已存在的构建输出，不视为本轮重新编译成功 |
| [trash](trash/) | 历史生成代码快照，不是当前应用入口 |

Master_Send / Master_Receive 首先检查总线忙条件，再置 STT0 请求 START，轮询 STD0 以确认发生 START，装载地址及缓冲区信息后返回。后续字节由中断处理。参数 wait=100 是检测 START 的循环计数，不是 100 ms；实际时间受编译结果、时钟和中断影响。MD_OK 表示启动阶段未报错，不等于所有数据已经传完。

## 6. 构建、烧录及验收

1. 安装与工程相容的 e² studio、RL78 CC-RL v1.12.01 及 Smart Configurator；有差异时先保留原工程镜像。
2. 在 e² studio 使用 Existing Projects into Workspace 导入仓库根目录的 .project；确认目标 MCU 为 R7F100GLGxFB、编译环境选择 HardwareDebug。
3. 先用现有源编译，不要直接重生成 .scfg 以免覆盖用户驱动改动。从 Problems/Console 记录实际编译结果与版本。
4. 确认 EEPROM 为可覆盖的测试件、供电与总线正确后，用支持目标 MCU 的调试工具下载。在主程序比较之后或 while(1) 处设断点。调试状态与总线时序可能相互影响，捕获应独立进行。
5. 在 Expressions / Memory 查看下列变量；抓连续两线波形确认 ACK、STOP 和时序。

| 观测项 | 预期 | 如何解释 |
|---|---|---|
| write_data[0:1] | 00 08 | 16 位字地址，高位在前 |
| write_data[2:11] | 20 21 22 23 24 25 26 27 28 29 | 测试数据 |
| g_Rx_buff[0:9] | 同上十个数据字节 | EEPROM 回读正确 |
| compare_ok | 1 | 比较分支执行且所有字节匹配 |
| success | 0x88 | 当前 demo 写回读比较成功标志 |
| SCL/SDA | 两条线空闲高；事务中从设备 ACK，最后读 NACK | 在实际波形中验证 |

## 7. 常见问题与下一步

| 现象 | 建议检查 |
|---|---|
| MD_ERROR1 | IICBSY0/MSTS0，总线是否真正空闲、两线空闲电平 |
| MD_ERROR2 | STT0 后 STD0 是否发生变化，查看 SCL/SDA 的实际 START |
| 地址 NACK | 7 位/8 位地址换算、EEPROM 地址脚、电源、接线及写忙状态 |
| 回读错位 | 16 位字地址顺序、设备指针规则、发送完成是否真正发生 |
| 偶发校验失败 | 先保存原始波形，核对固定延时、实际传输完毕与 EEPROM 内部写周期，不凭一次读回判断根因 |

本工程不是量产 EEPROM 驱动。错误回调未反馈到应用；固定延时不是发送完成同步机制；没有完整 ACK polling、页边界拆包、数据区保护、总线恢复及回归测试。若推广到量产，建议使用发送/接收完成及错误事件，独立设置可换算为时间的超时，按 EEPROM 数据手册实现 ACK polling、页边界拆分与安全重试。上位机、板级 BOM 及实测日志尚未提供。

## 8. 资料说明

- MCU 硬件手册请在 [Renesas RL78/G23 产品页](https://www.renesas.com/en/products/rl78-g23) 获取对应版本；外部 EEPROM 以实际厂商和型号数据手册为准。
- 现有代码中的 Renesas 版权与使用限制保持不变，本 README 不额外赋予第三方软件许可。
- 代码配置审阅基线：`3749f0d68f70dae54d16f64e6654b71058e43d4d`。本次只更新文档与原创示意图。
