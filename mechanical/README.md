# 机架与装配

[整机 STEP](OpenAerial360.step)　·　[机架 STEP](Airframe.step)　·　[爆炸图](drawings/Exploded.pdf)　·　[单机取件表](../bom/Fabrication.csv)

![深蓝碳板、青绿色打印件、金色紧固件](Materials.png)

深蓝表示碳纤维，青绿色表示 PA12，金色表示紧固件和热熔嵌件。颜色用于识别材质。整机坐标为 X 向前、Y 向左、Z 向上，尺寸单位 mm。整机 STEP 保留装配接口，雷达、相机、载板与两块电路板使用安装参考体，省略线束及部分外购件细节。实际接口和元件高度另查[单板资料](../electronics/README.md)。

## 机加工与打印

| 1 台标准机 | 排版 DXF | 料板尺寸 | 内容 |
|---|---|---|---|
| 2 mm | [Carbon-2mm](carbon/nested/Carbon-2mm.dxf) | 260 × 400 | 上夹板、下夹板、托盘各 1，臂根垫片 4 |
| 3 mm | [Carbon-3mm](carbon/nested/Carbon-3mm.dxf) | 240 × 160 | 机臂 4，雷达台 1 |

[排版预览](carbon/nested/Core.png)与[六张单件图](carbon/parts/)对应同一套用量。整套下料只用两张排版图，单件图用于备件。按 1:1 mm 导入，OUTLINE 为外轮廓，CUT 为内轮廓，DRILL 为孔。图中未加刀补，先核对板厚、铺层方向、可用板幅和装夹范围。四臂长轴平行，机臂总长 155.5 mm 可用于校核导入比例。

[12 款打印 STEP](print/)共 44 件，按取件表的数量列排单。建议 PA12 粉床打印，导入后按成形方向重新摆放。孔位、平面度、螺母窝和热熔预孔先做首件确认。通用小隔柱也可按[同尺寸规格](drawings/Mounts.pdf)采购绝缘件。标准版不需要额外金属加工件。

## 装配顺序

拆下电池和桨叶后进行台面装配。参照[紧固件坐标](../bom/Fastener-locations.csv)和[分层图](Exploded.png)核对方向。

1. **夹板和机臂**　按[机架尺寸图](drawings/Frame.pdf)自上而下叠放 2 mm 上夹板、3 mm 机臂、2 mm 臂根垫片和 2 mm 下夹板。每臂两颗 M3×12 向上穿入并配螺母。每个电机用四颗 M3×6，名义伸入 3 mm，核对实际螺孔和绕组净空。
2. **机身隔柱和起落脚**　按[嵌件图](drawings/Mounts.pdf)安装 24 颗 M3 黄铜嵌件。8 根 Post50 每端 1 颗，4 个 Foot_1 每件 2 颗。脚架换侧时绕 Z 轴旋转 180°。脚架螺钉距盲孔底名义余量为 0.45 mm，确认不顶底。装配模型中的嵌件为简化芯体，采购按外径 5、长 4 的规格与供方试孔建议。
3. **板件**　上舱固定电调、飞控及朝上的 Sync。下舱固定计算载板、朝下的 Power 及光流模块。电源板四颗螺钉头下各加一片绝缘垫片。光流模块 M2×35 穿过 1.25 mm 模块、30 mm 隔柱和 2 mm 夹板，名义露出螺母 0.15 mm，复核实际啮合。计算舱风扇位按带四个 M2 固定柱的配套散热器预留，装配前核对 32 × 32 孔距和锁入深度。
4. **前视和下视**　托盘上先装 B0332，再装[一体斜撑支架](drawings/D435i.pdf)。底脚四颗 M3×8 由下向上穿入，配防转窝内的金属螺母。相机背面两颗 M3×5 名义伸入 2 mm，须遵守[相机安装图](https://www.realsenseai.com/wp-content/uploads/2025/09/Intel-RealSense-D400-Series-Datasheet-October-2025.pdf#page=140)的最大伸入量。最后接 USB 和同步线，检查下视窗口和线缆弯头。
5. **雷达与合装**　雷达台用四柱支撑。四颗 M3×6 穿过 3 mm 安装板固定雷达。雷达台使用开窗碳板，[Livox 安装说明](https://robu-prod-media.s3.ap-south-1.amazonaws.com/uploads/2025/02/Livox_Mid-360_User_Manual_EN.pdf#page=11)建议平整金属散热面。碳板方案需单独验证实际温升。按[线表](../bom/Harness.csv)固定线缆并核对电压，确认电机相线远离转动件。断电检查桨盘净空，尤其是 3 mm 机臂受载时的挠曲。

[可选护弓](../accessories/prop-guard/README.md)随电机座安装。电机螺钉按选配图替换，不和标准版叠加使用。
