# OpenAerial 360

**360mm轴距开源四旋翼感知平台**

![OpenAerial 360 标准配置的三维装配视图](media/hero.png)

MID-360 采集周围的三维点云，D435i 提供前视深度，Orin NX 在机上处理感知数据。雷达前倾 45°，底座下沉至机身前部。电池与银色 PMU 2 Lite 共用下层托盘。

[完整硬件包](https://github.com/OpenAerial/openaerial360/releases/latest)　·　[整机 STEP](mechanical/OpenAerial360.step)　·　[结构与供电图](mechanical/drawings/Layout.pdf)　·　[爆炸图](mechanical/Exploded.png)　·　[整机 BOM](bom/OpenAerial360.csv)　·　[产品页](media/OpenAerial360.pdf)

| 规格 | 参考配置 |
| --- | --- |
| 对角轴距 / 桨叶 | 360 mm / 7 英寸 |
| 结构 | 2 mm 与 3 mm 碳板、PA12 打印件、钢制紧固件、黄铜热熔螺母 |
| 静态高度 | 约 156 mm，含起落脚，未计插头与线束弯折 |
| 供电 | 6S 4000 mAh，电池与 PMU 主线按 XT60 配置，航电板输入 XT60PW-M |
| 飞控 | CUAV X25 MEGA，由 PMU 2 Lite 15 V 版供电并接收 CAN 电池数据 |
| 整机质量 | 预算约 2.47 kg，含电池、备路和 65 g 线束预留，待实称 |

## 从图纸到装配

| 目录 | 资料 |
| --- | --- |
| [机械与装配](mechanical/README.md) | [机架 STEP](mechanical/Airframe.step) · [分色结构图](mechanical/Materials.png) · [尺寸图](mechanical/drawings/) · [切割排版](mechanical/carbon/nested/) · [打印件](mechanical/print/) |
| [物料与接线](bom/README.md) | [自制件](bom/Fabrication.csv) · [紧固件](bom/Hardware.csv) · [辅件](bom/Accessories.csv) · [供电说明](bom/Power.md) · [线束表](bom/Harness.csv) |
| [电路](electronics/README.md) | [Power 原理图](electronics/Power/Drawings/Power-sch.svg) · [Sync 原理图](electronics/Sync/Drawings/Sync-sch.svg) · 两块板的可编辑工程、Gerber、钻孔、贴片表与 BOM |
| [独立选配件](accessories/prop-guard/README.md) | 打印护弓的 STEP、STL 和安装图，标准配置不含护弓 |
| [产品图片](media/) | [横版](media/Banner.png) · [竖版](media/Poster.png) · [侧视图](media/Side.png) · [机腹视图](media/Under.png) |

硬件供评估和打样。产品图为 CAD 渲染，公开总装采用部分外购件的安装参考外形。加工前请实测 PMU 耳孔和耳厚，带载前请确认接头载流能力和 6S 电池压降。尚未完成实物带载与飞行验证。未附飞控配置或采时固件。

## 许可

自有硬件采用 [CERN-OHL-S-2.0](LICENSES/CERN-OHL-S-2.0.txt)，原创文档和图示采用 [CC BY 4.0](LICENSES/CC-BY-4.0.txt)。详见[许可范围](LICENSE)。
