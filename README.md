# RL78/G23 玩转 24C32：用示波器追踪写进 EEPROM 的第一个字节

[English](README.en.md) · [主程序](src/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.c) · [IICA0 生成代码](src/smc_gen/Config_IICA0/Config_IICA0.c)

假设手里只有两个示波器探头，怎样证明 `0x20` 真的被写入 EEPROM 的 `0x0008` 地址？这个小工程正好适合做第一次 I²C 实验：写入连续十个字节，把 EEPROM 内部地址指针拨回原处，再把十个字节读出来比较。这里用的是 RL78/G23 的**硬件 IICA0**，不是 GPIO 软件模拟。真正有趣的地方在于，C 函数返回了，为什么线上数据还没传完？

> 仓库原描述为 “V1.0 function success”。本文以已提交的源代码、配置和历史编译产物为依据整理，并没有重新上板、编译或捕获波形。请使用可覆盖的测试 EEPROM，程序会改写 0x0008–0x0011 区域。

## 1. 先把线接对：两根线，三种不同的地址

![RL78/G23 IICA0 和 EEPROM 原理接线](docs/iica0-wiring-zh.svg)

目标型号是 R7F100GLGxFB、板型 user_board。按芯片选中的物理引脚接线，不要直接认为任何一个板上 I²C 排针都对应这里的 IICA0。

| RL78/G23 一侧 | EEPROM 一侧 | 注意 |
|---|---|---|
| SCLA0 / 物理脚17 | SCL | 接到双方兼容 I/O 电源的上拉电阻 |
| SDAA0 / 物理脚18 | SDA | 双向开漏总线，单独上拉 |
| VSS | GND | 必须共地 |
| 兼容供电、去耦 | VCC | 根据实际两器件数据手册；仓库未记录原板电压和阻值 |
| — | A2、A1、A0、WP | 对照地址选择脚；本实验需要允许写入 |

24C32 的容量是 32 Kbit = 4096 字节。对常见 24C32 寻址方案，A2:A0 = 111 对应 7 位地址 0x57，具体以手上的型号为准。总线空闲时两根线都释放，由上拉电阻拉高。SCL 为高时 SDA 从高变低就是 START；相反就是 STOP。普通数据位在 SCL 低时改变，第九个时钟由接收方决定：拉低 SDA 叫 ACK，释放 SDA 叫 NACK。

`0x57 << 1 = 0xAE`（写），`0xAE | 1 = 0xAF`（读）。这两个值不是两个 EEPROM，当协议分析仪选择 7 位格式，两者都显示 0x57。之后发出的 `00 08` 才是 EEPROM 的内部字地址。而 `SVA0 = 0x10` 是 IICA0 本机地址寄存器，与外部 EEPROM 地址无关。

## 2. 先看一遍完整的总线事务，再读代码

![根据代码画出的三笔事务及理想地址字节时序](docs/iica0-transaction-zh.svg)

每个色块代表一个字节和它的第九个时钟。第一笔写事务，主机发 AE、00、08、20…29，预期 EEPROM 逐字节应答，然后 STOP。STOP 后芯片可能还在内部写入。第二笔发送 AE、00、08 后 STOP，把内部地址指针放回起点；第三笔重新 START，发送 AF，然后从机发出十个字节，主机应答前 9 个，最后一个不应答（NACK），再 STOP。

注意这不是连续 repeated START 的组合读。工程中发送完成回调本身就请求 STOP。是否允许这种 STOP 后再读的地址设置方法，要查实际 EEPROM 数据手册。

标称 100 kHz 时，每个字节含应答占 9 个时钟，理想为 90 µs：

| 事务 | 含器件地址的字节数 | SCL 脉冲数 | 理想时钟耗时 |
|---|---:|---:|---:|
| 写10字节 | 13 | 117 | 1.17 ms |
| 设置地址指针 | 3 | 27 | 0.27 ms |
| 读10字节 | 11 | 99 | 0.99 ms |

这里有个很容易忽视的细节：主程序的 5 ms 从写函数**启动成功**后开始计时，不是从 STOP 后开始。先只按时钟计算，前面 1.17 ms 用来传总线数据，留给内部写入的时间约为 3.83 ms；实际还受 START/STOP、中断调度、拉伸、BSP 延时影响。如果器件写周期最大 5 ms，不能仅凭这一段延时认为一定写完。第二笔访问收到 NACK 也许只是 EEPROM 仍忙，并非硬件损坏。正式工程应等待事务完成，再按照器件手册做 ACK polling。

## 3. 工程是怎么配置出来的

| 配置项 | 仓库确认值 |
|---|---|
| IDE | e² studio CDT + Smart Configurator；完整发行版本无记录 |
| MCU / 板型 | R7F100GLGxFB / user_board |
| 编译器 | CC-RL v1.12.01；HardwareDebug 工程配置，.scfg 中工具链配置 release |
| IICA 组件 | Code Generator 1.5.0 / FULL_API / 主机模式 channel 0 |
| 系统时钟 | HOCO、fCLK 均为32 MHz |
| IICA 计数时钟 | fCLK/2 = 16 MHz，62.5 ns/计数 |
| SCL | Standard 模式，目标100000 Hz；IICWL0=0x4C，IICWH0=0x55（76、85） |
| INTIICA0 | 优先级 Level 3，发送完成、接收完成、错误回调均启用 |

`PMCE6`、`CCDE`、`P6`、`PM6` 完成引脚选择和设置；`IICA0EN` 与 `IICE0` 开外设时钟和模块。可核对 [Create函数](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/src/smc_gen/Config_IICA0/Config_IICA0.c#L59-L89)、[引脚分配](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.scfg#L231-L235)、[外设配置](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.scfg#L269-L325)、[寄存器宏](src/smc_gen/Config_IICA0/Config_IICA0.h) 及 [.cproject](.cproject)。16 MHz 计数一次是 62.5 ns，但高、低电平时间还要根据硬件实际计数规则和上升时间判断，不能简单把两寄存器相加当作实测周期。

1. 安装兼容 e² studio、CC-RL 和 Smart Configurator。使用 Existing Projects into Workspace 导入仓库根目录，选择 HardwareDebug 并确认 MCU。
2. 先编译现有源码并记录实际版本及 Console 信息；生成代码前保存原工程，避免覆盖生成文件中的既有修改。
3. 确认 EEPROM 可覆盖、电源和电平兼容、空闲总线为高。再使用支持目标 MCU 的调试器（比如 E2 Lite；原调试器未知）下载。
4. 两探头参考同一个电路地。第一次先不断点运行，独立抓完整波形；之后在比较结束或最终 while(1) 中看变量。中断中的断点会改变传输时序。

## 4. 从应用走进驱动：函数里的 wait 到底在等什么？

[主程序45–77行](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/src/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.c#L45-L77) 准备真实数据和前两笔事务，[81–115行](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/src/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.c#L81-L115) 完成回读校验。只摘出启动成功的路径：

```c
write_data[0] = 0x00; write_data[1] = 0x08;
// write_data[2..11] = 0x20..0x29
status = R_Config_IICA0_Master_Send(sladr8, write_data, 12, 100);
// 启动成功：R_BSP_SoftwareDelay(5, BSP_DELAY_MILLISECS)
// addr_buf = {0x00, 0x08}; 然后：
status = R_Config_IICA0_Master_Send(sladr8, addr_buf, 2, 100);
// 延时 1 ms，启动成功进入：
status = R_Config_IICA0_Master_Receive(sladr8, g_Rx_buff, 10, 100);
```

启动时 [R_Systeminit](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/src/smc_gen/general/r_cg_systeminit.c#L53-L60) 完成外设初始化，main 中执行 `EI()` 使能中断。进入 [Master_Send](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/src/smc_gen/Config_IICA0/Config_IICA0.c#L128-L166) 或 [Master_Receive](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/src/smc_gen/Config_IICA0/Config_IICA0.c#L183-L223) 后：

- 屏蔽 INTIICA0 中断，判断 IICBSY0==1 同时 MSTS0==0（总线忙且本机不是主机），满足条件则返回 MD_ERROR1。
- 否则置 STT0 请求生成 START，重新使能中断，再轮询硬件的 STD0（START 检测标志，不是中断本身）。计数耗尽仍未检测到 START 则 MD_ERROR2。
- 这里传入 100 只是判断 `wait--` 的循环计数，**不是100 ms**。实际时间取决于编译指令、时钟和中断，需看汇编或测时间。
- 检测到 START 后初始化收发缓冲区指针和计数器，再将器件地址写入 IICA0（发送清 bit0，接收置 bit0）。函数此时返回 MD_OK，尚未等待对端 ACK，更没有等待整笔数据完成。

后面的字节由 INTIICA0 接管。[中断处理完整代码](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/src/smc_gen/Config_IICA0/Config_IICA0_user.c#L109-L220) 顺着写入过程看：

| 总线上发生了什么 | 中断做了什么 | 观察位置 |
|---|---|---|
| 发完地址字节 | IICS0 主机状态、ACKD0=1 后标记地址完成 | AE 第9时钟 SDA 低 |
| 发地址和数据 | TRC0=1；IICA0=*gp_iica0_tx_address；指针++；tx_cnt-- | 00、08、20…29依次出现在总线 |
| 最后数据装入寄存器 | tx_cnt已减到0，但数据不一定已经传完 | 不要用计数为0直接等同 STOP |
| 下一个相应中断 | 发送完成回调置 SPT0=1 | 实际 SDA 在 SCL 高时从低变高 |

转入接收模式（TRC0=0）后，地址获 ACK 时设置 `ACKE0=1`、`WTIM0=0`、`WREL0=1`，以第8时钟等待事件处理数据；ISR 将 IICA0 的内容通过指针存入 g_Rx_buff。累计10字节时改为 `ACKE0=0`、`WTIM0=1` 并释放等待，预期第9个时钟发 NACK。下一次接收结束回调再请求 STOP。[两个结束回调](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/src/smc_gen/Config_IICA0/Config_IICA0_user.c#L72-L102) 均含 SPT0=1U；错误回调目前为空。

## 5. 如何确认程序真的跑对了

| 在比较结束后观察 | 正常预期（不是本次测量） |
|---|---|
| write_data[0..1] | 00 08 |
| write_data[2..11] | 20 21 22 23 24 25 26 27 28 29 |
| g_Rx_buff[0..9] | 20 21 22 23 24 25 26 27 28 29 |
| g_iica0_rx_cnt / g_iica0_tx_cnt | 正常完成时分别为10 / 0 |
| compare_ok / success | 1 / 0x88 |
| SDA / SCL | STOP 后均为高；最后一个读字节 NACK |

成功进入比较分支时才设 compare_ok=1；发现任何一字节不匹配即清零；十个均一致才设 success=0x88。无论失败成功最后均进入循环延时，没有 LED/UART 输出。固定测试数据还有一个小陷阱：如果之前 EEPROM 已经存着这十个值，读对不一定证明这次又写成功了。建议用已知不同数据的测试区，或者做一个双测试模式的实验变体，使用不同序列和两次完整抓波形逐一验证。记录固件版本、EEPROM 厂商型号、板级电压、上拉、冷暖启动条件，才有闭环证据。

## 6. 如果不工作，先定位哪一阶段失败

| 现象 | 最先验证什么 |
|---|---|
| 总线空闲高但 MD_ERROR1 | IICBSY0、MSTS0 与物理总线状态是否相符 |
| SDA/SCL 卡低 | 供电、短路、上拉、地址脚设置及从设备是否保持低；不能强推挽输出高 |
| MD_ERROR2 | STT0、STD0 是否变化、线上有没有 START；未发生与标志迟到不是一回事 |
| AE 有波形但 NACK | 7位地址0x57、地址脚；若紧跟写事务，还要看内部写周期 |
| 地址 ACK 但读错位 | 00 08 顺序、STOP、目标器件地址指针规则 |
| 写最后一个数据字节 NACK | 当前 ISR 的 NACK 错误分支要求 tx_cnt 非0；归零时可能直接进入发送结束 |
| 函数返回成功却校验失败 | 看 ISR 和真实完成状态，不要重复看旧的局部 status；错误回调没有把错误传到应用层 |

这个 demo 的目标是打通链路，不等于量产驱动：首笔启动失败仍可能尝试第二笔；固定 1/5 ms 延时不能代替真正的完成同步；比较前 status 只是原来的返回值；错误回调没有上报，也未自行请求 STOP。量产应按器件要求加完成/异常事件、可计算真实时间的超时、ACK polling、页边界拆包、缓冲区生命周期管理、保护数据区域、有界的总线恢复/重试。当前地址0x0008–0x0011落在常见32字节页内，不表示其他器件和地址也一定安全。

## 7. 仓库里每部分是干什么的？

- [主程序](src/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.c) 是一次性读写实验。[Config_IICA0.c](src/smc_gen/Config_IICA0/Config_IICA0.c) 提供初始化和 API；[Config_IICA0_user.c](src/smc_gen/Config_IICA0/Config_IICA0_user.c) 是 ISR 与回调。[公共 IICA helper](src/smc_gen/general/r_cg_iica_common.c) 提供外设时钟和复位 API，并不是另一套 EEPROM 驱动。
- [Smart Configurator配置](RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.scfg) 给出了真实选定 MCU、引脚、时钟和外设参数。[HardwareDebug](HardwareDebug/) 有历史 obj、依赖、链接产物和 abs/map；它们不证明本轮新编译成功。[2396bcc](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/commit/2396bcccdf91524b0026228b118869c9eddcaad4) 纳入构建产物；[3749f0d](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/commit/3749f0d68f70dae54d16f64e6654b71058e43d4d) 启用 stack 用量输出、调整调试配置和注释。[trash](trash/) 是旧生成代码快照，其中 IICA0 两个 C 文件的 blob SHA 与当前源码完全相同，不是当前应用入口。
- 仓库没有原板原理图、板级 BOM、实测时序/波形日志或上位机。本文两张图分别是原理接线、根据代码推导的总线及理想时序，不是抓出来的示波器波形。
- 硬件寄存器与电气时序请查 [Renesas RL78/G23 产品页](https://www.renesas.com/en/products/rl78-g23) 对应硬件手册；EEPROM 以所用型号资料为准。现有 Renesas 版权与使用限制不变，本 README 不额外授予软件许可。源码复核基线：`8e15ba3069057a7d4efd188d72be21e1c3e6a9c7`，本轮只调整文档、增加原创讲解图。
