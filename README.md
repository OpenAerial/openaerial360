# OpenAerial 360

**360mm轴距开源四旋翼感知平台**

![OpenAerial 360 标准配置，材质渲染](media/hero.png)

MID-360 采集周围的三维点云，D435i 提供前视深度，Orin NX 在机上处理感知数据。飞控采用 CUAV X25 MEGA，配有独立供电支路。

[整机 STEP](mechanical/OpenAerial360.step)　·　[爆炸图](mechanical/Exploded.png)　·　[整机 BOM](bom/OpenAerial360.csv)　·　[产品页](media/OpenAerial360.pdf)　·　[下载附件](https://github.com/OpenAerial/openaerial360/releases/tag/hardware)

| 规格 | 标准配置 |
|---|---|
| 对角轴距 / 桨叶 | 360 mm / 7 英寸 |
| 机架 | 2 mm 与 3 mm 碳纤维板、PA12 打印件、钢制螺钉和螺母、黄铜热熔嵌件 |
| 电池 / 整机估重 | 6S 4000 mAh / 约 2.27 kg，含电池与 65 g 线束增量预算，待实称 |
| 电路 | Power 电源板、Sync 采时板，各一块 |
| 选配 | [独立打印护弓](accessories/prop-guard/README.md)，标准整机和重量均不含该件 |

### 硬件资料

| 目录 | 内容 |
|---|---|
| [机械与装配](mechanical/README.md) | [机架 STEP](mechanical/Airframe.step)、[分色结构图](mechanical/Materials.png)、[尺寸图](mechanical/drawings/)、[两张排版 DXF](mechanical/carbon/nested/)和[打印 STEP](mechanical/print/) |
| [物料与线束](bom/README.md) | [自制件](bom/Fabrication.csv)、[紧固件](bom/Hardware.csv)、[辅件](bom/Accessories.csv)、[线束与端序](bom/Harness.csv) |
| [电路](electronics/README.md) | 原生 EDA、[Power 原理图](electronics/Power/Drawings/Power-sch.svg)、[Sync 原理图](electronics/Sync/Drawings/Sync-sch.svg)、板图、Gerber、贴片坐标和单板 STEP |
| [产品图片](media/) | [横版海报](media/Banner.png)、[竖版海报](media/Poster.png)、[俯视图](media/plan.png)与[前视相机安装](media/bracket.png) |

本项目供硬件评估与打样。图片均为 CAD 渲染，功能说明描述硬件用途。未随附飞控配置、采时固件或实飞数据。上电前核对供电端序和支路保护，装桨前先完成无桨台架验证。

### 许可

项目自有硬件采用 [CERN-OHL-S-2.0](LICENSES/CERN-OHL-S-2.0.txt)，文档和原创图示采用 [CC BY 4.0](LICENSES/CC-BY-4.0.txt)。详见[许可范围](LICENSE)。
