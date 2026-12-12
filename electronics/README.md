# OpenAerial 360 · 电源与采时

每套各用一块。Power（工程内简写 PWR）为计算舱、激光雷达和采时板供电。Sync 接收相机帧同步信号，提供串口、PPS 和电量采样接口。硬件供开源复现与工程打样，尚无带载和飞行实测数据。采时板固件需另配。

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
| 板框与朝向 | 84 × 84 × 1.6 mm，元件向下 | 42 × 34 × 1.2 mm，元件向上 |
| 四个非金属化安装孔 | Ø3.2 mm，间距 76 × 76 mm | Ø2.2 mm，间距 36 × 28 mm |
| 四层板自上而下 | 走线 / GND / GND / 走线 | 走线 / GND / 3V3 / 走线 |
| 单板装件 | 82 贴片、6 插件、21 个测试点 | 40 贴片、10 个测试点 |
| C17 | **不贴**，不印膏，保留焊盘 | **贴装**，按 BOM 选料 |

坐标按元件面左上角为原点，向右、向下为正，单位 mm，角度按顺时针。测试点无需采购。汇总按候选规格与封装分组，确认逐位号的耐压、介质、精度及额定功率后再锁定料号。贴片前与装配厂校正坐标原点、Y 轴和零度方向。

Power 外铜目标 2 oz，内铜 1 oz。J2 焊盘 Ø1.25 mm、孔 Ø0.70 mm，J7 焊盘 1.35 × 1.75 mm、孔 Ø0.75 mm，最窄名义环宽分别为 0.275 和 0.300 mm。下单前确认工厂成品孔公差、蚀刻补偿、剩余环宽和 0.12 mm 最窄阻焊桥。U1、U2、U3 散热焊盘分别有 8、4、4 个 Ø0.30 mm 过孔，要求树脂塞孔并盖镀，避免回流吸锡。

## 接口

下表按板端针号排列。线束按端子号逐根测通断，勿按对接面的左右顺序推断。

| 板端 | 线号 | 从 1 脚起的接线 |
|---|---|---|
| Power J1 | W03 | GND、6S 正。仅接外部保护后的航电支路 |
| Power J2 | W04 | 分流器电源侧 K+、负载侧 K−、空腔。**K− 带电，严禁接地** |
| Power J3 | W10 | 15 V、GND → 计算舱 |
| Power J4 | W11 | 12 V、GND → 激光雷达 |
| Power J5 → Sync J1 | W12 | 5 V、GND，同号直连 |
| Power J7 → Sync J2 | W14 | GND、SCL、SDA、ALERT_N，同号直连 |
| Sync J3 | W16 | TX、RX、GND → 计算舱 UART1 的 RX、TX、GND |
| Sync J4 | W17 | PPS 输出、GND |
| Sync J5 | W22 | 1.8 V 同步输入、GND，分别接 D435i 的 5、9 脚 |
| Sync J6 | W26 | VTref、SWDIO、SWCLK、GND、NRST。VTref 仅检测目标电压，禁接调试器供电输出 |

**Power J3 与 J4 插座相同，输出电压不同。** 分别给线束贴上电压标记。首次通电先断开负载，用限流电源确认极性和 5 V → 12 V → 15 V 的启动顺序，测量各座电压后再逐路接入。12 V 的电源良好信号失效会影响 15 V 启动。5 V 采时支路有限流，12 V 与内部 5 V 两路均需实测电流余量，不能据设计目标认定可持续输出 2 A。

