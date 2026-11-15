# 战役与科技树

## 七个区块

| 区块 | 名称 | 简介 |
|---|---|---|
| `DeepCanyon` | 深邃峡谷 | 生物质合成区旁边巨大乌云下面的一片地区 |
| `EndlessSnowfield` | 皑皑冰原 | 一片被冰雪覆盖的高原，盛产赤铁矿 |
| `Hotspot-Beachhead` | 热点地区·滩头 | 一片海滩，可生产钛合金 |
| `Hotspot-SaltwaterSpring` | 热点地区·盐碱喷口 | 一处喷口群，喷口附近存在硫磺 |
| `Hotspot-Pearl` | 热点地区·热点明珠 | 火山喷发所带来的沃土长成的森林，富产石油 |
| `SiliconValley` | 硅谷 | 顺着峡谷抵达的一片区域，富含高纯的石英砂 |
| `HurricaneSaddle` | 飓风山鞍 | 一片山脉的鞍部，处于风口，存在镍矿 |

```
原版 生物质合成区 (biomassFacility)
└─ 深邃峡谷 (DeepCanyon)             〔需先通关 原版 生物质合成区〕
   └─ 硅谷 (SiliconValley)           〔需先研究 钛轧制机 TiRollingMill〕

原版 绵延群山 (stainedMountains)
└─ 皑皑冰原 (EndlessSnowfield)       〔需先通关 深邃峡谷〕
   └─ 飓风山鞍 (HurricaneSaddle)

原版 风吹群岛 (windsweptIslands)
└─ 热点地区·滩头 (Hotspot-Beachhead)
   └─ 热点地区·盐碱喷口 (Hotspot-SaltwaterSpring)
      └─ 热点地区·热点明珠 (Hotspot-Pearl)   〔需先通关 硅谷〕
```

| 区块 | 内部名 | 星区编号 | 父节点 | 解锁条件 | 波次 | 难度 |
|---|---|---|---|---|----|---|
| 深邃峡谷 | `DeepCanyon` | 218 | 原版 生物质合成区 | 通关原版 生物质合成区 | 30 | 1 |
| 硅谷 | `SiliconValley` | 125 | 深邃峡谷 | **研究** 钛轧制机（`TiRollingMill`） | 20 | 4 |
| 皑皑冰原 | `EndlessSnowfield` | 227 | 原版 绵延群山 | 通关 深邃峡谷 | 46 | 2 |
| 飓风山鞍 | `HurricaneSaddle` | 24 | 皑皑冰原 | 通关 皑皑冰原 | 30 | 2 |
| 热点地区·滩头 | `Hotspot-Beachhead` | 101 | 原版 风吹群岛 | 通关原版 风吹群岛 | 50 | 3 |
| 热点地区·盐碱喷口 | `Hotspot-SaltwaterSpring` | 40 | 热点地区·滩头 | 通关 热点地区·滩头 | 50 | 2 |
| 热点地区·热点明珠 | `Hotspot-Pearl` | 100 | 热点地区·盐碱喷口 | 通关 **硅谷** | 基地 | 3 |

## 科技树：

模组方块的科技研究节点接在原版赛普罗科技树内，不是一个独立的科技树，对应关系如下图

- **JSON 方块**在 `assets/content/blocks/**.json` 里用 `research` 字段声明父节点
- **Java 方块**由 `SerTriTechTree` 在 `ContentInitEvent` 时手动 `addNode` 挂载

图中「原版 xxx」为原版方块（父节点），其余均为模组方块，括号内是内部内容名。

```
原版 router
└─ 赛普罗三角发射台 (SerTriLaunchPad)
   └─ 赛普罗三角接收台 (SerTriLandingPad)

原版 mend-projector
└─ 强化修复器 (EnhancedRepairTool)
   └─ 强化建造塔 (EnhancedTowerConstruction)

原版 core-foundation
└─ 哨塔核心 (watchtowerCore)

原版 laser-drill
└─ 强化钻头 (reinforcedDrill)
   └─ 合金钻头 (alloyDrill)

原版 titanium-wall
└─ 强化钛墙 (reinforcedTitaniumWall)
   └─ 坚硬钛墙 (hardTitaniumWall)
      └─ 特种钢墙 (SSteelWall)

原版 titanium-conveyor
└─ 强化传送带 (reinforcedConveyorBelt)
   ├─ 强化连接桥 (strengthenedItemBridge)
   ├─ 强化交叉器 (EnhancementJunction)
   ├─ 强化溢流门 (reinforcedOverflowGate)
   │  └─ 强化反向溢流门 (reinforcedInvertOverflowGate)
   ├─ 强化卸载器 (ReinforcedUnloader)
   │  └─ 资源投送装置 (ResourceMassDriver)
   └─ 小型热传导器 (SmallHeatConductor)
      └─ 小型热路由器 (SmallHeatRouter)

原版 conduit
└─ 强化导管 (reinforcedCatheter)
   ├─ 强化液体路由器 (EnhancedLiquidRouter)
   ├─ 强化液体交叉器 (IntensifiedLiquidCrosser)
   └─ 强化液体桥 (strengthenedLiquidBridge)

原版 power-node-large
└─ 强化电力节点 (reinforcedPowerNode)

原版 hail
└─ 轨道v1 (railgun)
   └─ 轨道v2 (coilgun)

原版 wave
└─ 溶解 (solubilize) ✱

原版 salvo
└─ 430近防炮 (430) ✱

原版 steam-generator
└─ 柴油发电机组 (DieselGeneratorSet)
   └─ 燃气轮机 (GasTurbine)
      └─ 汽轮机 (steamTurbine)

原版 ground-factory
└─ 三角单位构筑器 (SpUnitsFactory)

原版 cultivator
└─ 电解池 (electrolyticCell)
   └─ 氧阴极还原炉 (oxygenReductionFurnace)
      └─ 碘提取器 (IExtractor)
         └─ 碘化精炼炉 (IodinationPurificationFurnace)
            ├─ 铝土电解池 (bauxiteElectrolyticCell)
            │  └─ 冶炼高炉 (VBlastFurnace)
            │     └─ 吹炼加工高炉 (VBlastFurnaceBlowing)
            │        ├─ 燃烧釜 (SCombustionVessel)
            │        │  ├─ 硫吸收塔 (SAbsorptionTower)
            │        │  │  └─ 反应釜 (AcidReactionKettle)
            │        │  │     └─ 抗酸加热器 (AcidResistantHeater)
            │        │  └─ 盐蒸发炉 (saltDistillationFurnace)
            │        │     ├─ 盐混合池 (SaltMixingPool)
            │        │     └─ 液体装罐器 (liquidFillingMachine) ✱
            │        │        └─ 液体排倒器 (liquidPourer) ✱
            │        └─ 真空铝热发生炉 (VacuumAluminothermicGenerator)
            │           └─ 钛轧制机 (TiRollingMill)
            │              ├─ 铬铝热发生室 (CrThermiteReactionChamber)
            │              │  └─ 装甲烧结炉 (armoredSinteringFurnace)
            │              ├─ 铜电解精炼池 (CuElectrolyticRefiningPool)
            │              │  └─ 铜选矿器 (CopperConcentrator)
            │              ├─ 镍隔膜电解槽 (NickelDiaphragmElectrolyzer)
            │              │  └─ 碱电解池 (alkalineElectrolyzer)
            │              │     └─ 钴硫酸化焙烧炉 (CoSulfationRoaster)
            │              │        └─ 钴电解池 (CoElectrolyticCell)
            │              │           └─ 钨碳化炉 (WCarbideFurnace) ✱
            │              │              └─ 钨钢混合炉 (WSteelMixingFurnace) ✱
            │              ├─ 电弧流化床集成装置 (electricArcFurnaceFluidizedBedReactor)
            │              │  └─ 硅还原炉 (SiReductionFurnace)
            │              ├─ 沙提纯池 (sandRefiningPool)
            │              ├─ 弹药加工厂 (BulletFactory) ✱
            │              │  ├─ 配方节点：弹药加工厂-3（轨道钨芯弹）
            │              │  ├─ 配方节点：弹药加工厂-5（大口径高爆弹 BHE）
            │              │  ├─ 配方节点：弹药加工厂-6（大口径破甲弹 BHEAT）
            │              │  ├─ 配方节点：弹药加工厂-7（大口径碎甲弹 BHESH）
            │              │  └─ 堆叠节点：弹药加工厂堆叠层数升级 3
            │              └─ 锅炉 (boiler) ✱
            │                 └─ 冷却塔 (Condenser) ✱
            ├─ 冶铁高炉 (FeBlastFurnace)
            │  └─ 铁混合池 (FeMixingPool)
            │     └─ 绿矾煅烧炉 (GreenVitriolRoastingFurnace)
            ├─ 氮收集器 (NCollector)
            │  └─ 合成氨催化室 (NCatalyticChamber)
            │     └─ 氮氧化厂组 (NOxidationPlantGroup)
            │        └─ 氮吸收塔 (NAbsorptionTower)
            │           └─ 氮氯混合池 (NClMixedPool)
            └─ 电脱盐脱水罐 (oilElectricDesaltingTank) ✱
               ├─ USY水热炉 (USYHydrothermalReactor) ✱
               │  └─ USY混合器 (USYMixer) ✱
               ├─ 一级常压蒸馏塔 (oilPrimaryAtmosphericDistillationTower) ✱
               │  ├─ 二级常压蒸馏塔 (oilSecondaryAtmosphericDistillationTower) ✱
               │  └─ 减压蒸馏塔 (oilVacuumDistillationColumn) ✱
               │     ├─ 催化裂化塔 (oilCatalyticCrackingTower) ✱
               │     ├─ 加氢裂化塔 (oilHydrocrackingTower) ✱
               │     │  └─ 催化重整塔 (oilCatalyticReformingTower) ✱
               │     │     └─ 芳烃联合装置 (oilAromaticHydrocarbonComplex) ✱
               │     │        └─ 炸药混合器 (ExplosiveMixer) ✱
               │     └─ 焦化加氢塔 (oilCokingHydrogenationTower) ✱
               │        └─ 蒸汽裂解塔 (oilSteamCrackingTower) ✱
               │           └─ 管式反应器 (oilTubularReactor) ✱
               └─（柴油发电机组另挂在原版 steam-generator 下）
```

### 带额外解锁目标的节点

| 节点 | 额外条件 |
|---|---|
| 电弧流化床集成装置 | 需先研究**抗酸加热器** |
| 沙提纯池 | 需先研究**抗酸加热器**，并通关区块**硅谷** |
| 冶铁高炉 | 需先研究**硫吸收塔** |
| 铁混合池 | 需先研究**硫吸收塔** |
| 柴油发电机组 | 需先研究**一级常压蒸馏塔** |
| 燃气轮机 | 需先研究**二级常压蒸馏塔** |
| 汽轮机 | 需先研究**锅炉** |
| 三角单位构筑器 | 通关区块**飓风山鞍** |
| 弹药加工厂-3（轨道钨芯弹） | 需先**制造钨钢** |

### 堆叠升级节点
| 工厂 | 堆叠节点 | 研究花费 |
|---|---|---|
| 弹药加工厂 | 堆叠层数升级 3 | Al 120 + TiAlloy 150 |
| 液体装罐器 | 堆叠层数升级 5 | Al 90 + TiAlloy 80 |
| 液体排倒器 | 堆叠层数升级 5 | Al 90 + TiAlloy 80 |

