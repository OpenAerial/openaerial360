# Sync · 采时板

Sync 从 Power J5 获取 5 V。D435i 的帧同步信号由 J5 输入，经 U4 转换为 3.3 V 逻辑，供 STM32G431CBT6 采集。串口与 PPS 接计算舱。采时固件需另配。

[原生工程](EDA/Sync.eprj3) · [原理图](Drawings/Sync-sch.svg) · [器件面](Drawings/Sync-top.svg) · [背面](Drawings/Sync-bottom.svg) · [STEP](3D/Sync.step) · [逐脚网络](Drawings/Sync-pads.csv)

![Sync 器件面](Drawings/Sync-top.png)

## 接线

针号按板端标识排列。按[线束表](../../bom/Harness.csv)核对两端端子，尤其注意不同系列插壳之间的转接。

| 板端 | 线号 | 从 1 脚起的信号 | 对端 |
|---|---|---|---|
| J1 · GH 2P | W12 | 5 V、GND | Power J5，同号直连 |
| J2 · SH 4P | 无 | GND、SCL、SDA、ALERT_N | 预留，装配插座但不接线 |
| J3 · SH 3P | W16 | TX、RX、GND | 计算舱 UART1 的 1 RX、2 TX、3 GND，4 留空 |
| J4 · ZH 2P | W17 | PPS_OUT、GND | 计算舱 GPIO 转接座 5、4 脚 |
| J5 · SH 2P | W22 | Z_VSYNC、GND | D435i 同步座 5、9 脚，1.8 V 单向输入 |
| J6 · SH 5P | W26 | VTref、SWDIO、SWCLK、GND、NRST | 台架 SWD 调试器 |

**J6.1 与板上 3.3 V 直连，仅供调试器检测目标电压。** 请勿从调试器向该脚供电。

J2 的器件备注为 `I2C / UNUSED`。SCL、SDA 和 ALERT_N 由 R8、R9 和 R10 上拉到 3.3 V。固件应关闭外部电流监测器轮询和相应缺件报警。[电池遥测](../../bom/Power.md)由 PMU 通过 CAN 直接送入飞控。

## 装配与检查

板框 42 × 34 mm，厚 1.2 mm，四个 Ø2.2 mm 非金属化安装孔，孔距 36 × 28 mm。四层自器件面起为走线、GND、3V3、走线。板图坐标从器件面左上角起算，向右、向下为正，角度按顺时针。

- [逐位号 BOM](Manufacturing/Sync-BOM.csv)包括 40 个装配件和 10 个测试点。**Sync C17 须装配**，规格为 100 nF、0402。另见[物料汇总](Manufacturing/Sync-parts.csv)、[贴片坐标](Manufacturing/Sync-SMT.csv)和[制造包](Manufacturing/Sync-Gerber.zip)。
- 首次上电前断开相机与计算舱，核对 J1 的极性和对地阻抗。以 TP4 为地，依次检查 TP1 的 5 V、TP2 的 3.3 V、TP3 的 1.8 V。
- 采集信号可对照 TP10 的相机输入与 TP6 的电平转换输出。TP5 用于观察 PPS，TP8 与 TP9 分别对应 BOOT0 和 NRST。Y1 为 16 MHz 有源时钟，固件按 HSE 旁路配置。
