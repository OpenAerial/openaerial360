# 单机物料

[整机 BOM](OpenAerial360.csv) 按行合计质量相加，数量只用于采购。当前估重 2,466 g，含参考电池 561 g、原厂含线 PMU 222 g、线束 160 g、增量预留 65 g 及选配 C2 备路。改装 XT60 后按实物重称并扣除已随件提供的线材。按整机行质量及参考坐标估计重心为 (+4.4, 0.0, −17.4) mm，线束和未建模件采用估计位置。

| 分表 | 使用方法 |
| --- | --- |
| [自制件](Fabrication.csv) | 5 种碳纤维板件共 11 件，13 种 PA12 打印件共 43 件。机臂和垫片各四件。 |
| [结构明细](Frame.csv) | 按计重归属核对加工件、紧固件及胶垫。减振套两端与腰部在模型中分开，每机采购四个一体胶套。 |
| [紧固件](Hardware.csv) | 包含 24 颗 M3 热熔螺母。随电机、风扇或其他组件提供的同规格件按实扣减。 |
| [安装位置](Fastener-locations.csv) | 154 个位置，单位 mm，后三列为装机轴向。桨轴四颗 M5 锁母随电机核对。 |
| [附件](Accessories.csv) | 接收机、电调输入滤波电容保留在电气配置中，三维总装省略其本体。 |
| [供电](Power.md) · [线束与端序](Harness.csv) | 使用 26 路，W13、W14 的编号保留为空。Sync J2 未接线。 |
| [Power](../electronics/Power/Manufacturing/Power-BOM.csv) · [Sync](../electronics/Sync/Manufacturing/Sync-BOM.csv) | 各一块，两板器件已计入对应总成预算。 |

按几何体积与材料密度计算结构件约 401.1 g。碳板 1.55、PA12 1.12、钢 7.85 g/cm³，热熔螺母按每颗 0.37 g。电调安装件归入 ESC-KIT，散热组件安装件归入 NX。[可选护弓](../accessories/prop-guard/README.md)的额外质量单独计算。
