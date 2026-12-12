# OpenAerial 360 · 电源与采时

每架各用一块。[Power](Power/README.md) 为计算舱、激光雷达和采时板供电。[Sync](Sync/README.md) 接收 D435i 帧同步信号，提供串口和 PPS 输出。飞控供电及电池遥测由 CUAV PMU 2 Lite 负责。

按[电源拓扑](../bom/Power.md)和[线束表](../bom/Harness.csv)接线。Sync J2 按 BOM 装配，整机不接线。采时固件需另配，带载与飞行性能待实测。

| 文件 | Power 航电电源 | Sync 采时 |
|---|---|---|
| 原生工程 | [Power.eprj3](Power/EDA/Power.eprj3) | [Sync.eprj3](Sync/EDA/Sync.eprj3) |
| 设计图 | [原理图](Power/Drawings/Power-sch.svg) · [焊盘与网络](Power/Drawings/Power-pads.csv) | [原理图](Sync/Drawings/Sync-sch.svg) · [焊盘与网络](Sync/Drawings/Sync-pads.csv) |
| 板面图 | [正面](Power/Drawings/Power-top.svg) · [背面](Power/Drawings/Power-bottom.svg) | [正面](Sync/Drawings/Sync-top.svg) · [背面](Sync/Drawings/Sync-bottom.svg) |
| 装配 | [STEP](Power/3D/Power.step) · [逐位号 BOM](Power/Manufacturing/Power-BOM.csv) · [用量汇总](Power/Manufacturing/Power-parts.csv) | [STEP](Sync/3D/Sync.step) · [逐位号 BOM](Sync/Manufacturing/Sync-BOM.csv) · [用量汇总](Sync/Manufacturing/Sync-parts.csv) |
| 制造 | [Gerber 与钻孔](Power/Manufacturing/Power-Gerber.zip) · [贴片坐标](Power/Manufacturing/Power-SMT.csv) | [Gerber 与钻孔](Sync/Manufacturing/Sync-Gerber.zip) · [贴片坐标](Sync/Manufacturing/Sync-SMT.csv) |

| Power · 元件面 | Sync · 元件面 |
|---|---|
| ![Power 电源板](Power/Drawings/Power-top.png) | ![Sync 采时板](Sync/Drawings/Sync-top.png) |

保留整个 EDA 文件夹，用嘉立创 EDA 专业版 4.1.78 打开工程。板面图按实际 Gerber 绘制，颜色为示意，背面按翻板后视角显示。STEP 用于核对空间与安装孔，库模型外形仅供参考。[图层模板许可](LAYER-TEMPLATE-LICENSE.txt)仅适用于工程中的图层模板。

## 装配

| 项目 | Power | Sync |
|---|---|---|
| 板框与朝向 | 84 × 84 × 1.6 mm，元件向下 | 42 × 34 × 1.2 mm，元件向下 |
| 四个非金属化安装孔 | Ø3.2 mm，间距 76 × 76 mm | Ø2.2 mm，间距 36 × 28 mm |
| 四层板自上而下 | 走线 / GND / GND / 走线 | 走线 / GND / 3V3 / 走线 |
| 单板装件 | 72 贴片、4 插件、21 个测试点 | 40 贴片、10 个测试点 |
| C17 | **不贴**，不印膏，保留焊盘 | **贴装**，按 BOM 选料 |

坐标按元件面左上角为原点，向右、向下为正，单位 mm，角度按顺时针。测试点无需采购。汇总按候选规格与封装分组，确认逐位号的耐压、介质、精度及额定功率后再锁定料号。贴片前与装配厂校正坐标原点、Y 轴和零度方向。

[Power 装配说明](Power/README.md)列出 XT60 输入座的成品槽尺寸与试装要求。[Sync 装配说明](Sync/README.md)列出相机信号方向、测试点与调试口针序。

## 接口

下表按板端针号排列。线束按端子号逐根测通断，勿按对接面的左右顺序推断。

| 板端 | 线号 | 从 1 脚起的接线 |
|---|---|---|
| Power J1 · XT60PW-M | W03 | 1 地，2 为 6S 正。仅接外部保护后的航电支路 |
| Power J3 | W10 | 15 V、GND → 计算舱 |
| Power J4 | W11 | 12 V、GND → 激光雷达 |
| Power J5 → Sync J1 | W12 | 5 V、GND，同号直连 |
| Sync J2 | 无 | 预留，装配插座并保持空置 |
| Sync J3 | W16 | TX、RX、GND → 计算舱 UART1 的 RX、TX、GND，远端 4 脚留空 |
| Sync J4 | W17 | PPS_OUT、GND → 计算舱 GPIO 转接座的 5、4 脚 |
| Sync J5 | W22 | 1.8 V 同步输入、GND，分别接 D435i 的 5、9 脚 |
| Sync J6 | W26 | VTref、SWDIO、SWCLK、GND、NRST。VTref 仅检测目标电压，禁接调试器供电输出 |

**Power J3 与 J4 插座相同，输出电压不同。** 分别给线束贴上电压标记。首次通电先断开负载，用限流电源确认极性和 5 V → 12 V → 15 V 的启动顺序，测量各座电压后再逐路接入。12 V 的电源良好信号失效会影响 15 V 启动。5 V 采时支路有限流，12 V 与内部 5 V 两路均需实测电流余量，不能据设计目标认定可持续输出 2 A。
