# 供电与电池遥测

6S 电池输出为 XT60。CUAV PMU 2 Lite 选用 **15 V 版**，主回路输入和输出均按装机人改为 XT60 后的状态设计。按[线束表](Harness.csv)核对实际端子方向与极性，按[附件表](Accessories.csv)备料。除随件线外，按实装路径量取长度。

| 回路 | 接法 |
| --- | --- |
| W01 主路 | 电池正负 → PMU BATT IN → PMU OUT → BUS 正负。电调、航电和选配的备路从 BUS 分支。 |
| W02 动力 | BUS 直达四合一电调。滤波电容按极性就近跨接电调输入。电容与 W19 接收机均保留，装配模型未显示。 |
| W03 航电 | BUS 经支路保护接 Power J1。线端 XT60-F 配板端 XT60PW-M，1 脚 GND、2 脚 RAW 正极。电调主电流不经过此板。[焊盘表](../electronics/Power/Drawings/Power-pads.csv) |
| W04 飞控 | 原配 300 mm 八芯线接 X25 MEGA 的 22 号 POWER C1，同线传 15 V 和 DroneCAN 电池数据。Sync J2 留空（NC）。 |
| W27、W28 选配 | C2KIT 从 BUS 单独保护取电，BEC12S-PRO 设为 12 V，经 20 号 POWER C2 供电，CAN2 两脚留空。未选装时 C2 留空。 |

**主回路须按改装后的最弱环节限流。** 以 [AMASS XT60-F/M 型录](https://www.triopak.fi/files/product/Amass/XT60%20SPEC.pdf)为例，额定 30 A、瞬时 60 A，推荐 12 AWG。CUAV 原配线标为 7 AWG，装机前需确认端子与线材的机械匹配。实装以具体料号、线规和焊接条件为准。PMU 的 130 A 持续指标有散热前提，220 A 仅限 120 秒。放行前核对整机持续与峰值电流，在额定范围内验证两对主路接头的压降、温升和焊点。超限须重新选型。[CUAV 模块规格](https://doc.cuav.net/power-module/pmu-2lite/)

**飞控供电须验证最低电压。** PMU 输入范围 20–70 V。6S 在 20 V 时平均每节约 3.33 V，低电量和负载突变时须留出压降裕量。先断开飞控核对各路极性与电压，再无桨检查上电、遥测和备路切换。C1、C2 允许 10–18 V，严禁并接两路正极。选装备路与主路共用电池和 BUS，无法覆盖上游断电。BEC 出厂 5.2 V 档不适用。[X25 MEGA 供电与遥测](https://doc.cuav.net/controller/x25-mega/px4-users-manual.html) · [BEC12S-PRO 规格](https://www.mateksys.com/?portfolio=bec12s-pro)
