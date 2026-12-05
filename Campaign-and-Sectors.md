# 战役与区块

模组战役挂在原版赛普罗三条战役线的延长线上，共 7 个区块。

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

## 解锁链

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

## 区块参数

| 区块 | 内部名 | 星区编号 | 父节点 | 解锁条件 | 波次 | 难度 |
|---|---|---|---|---|---|---|
| 深邃峡谷 | `DeepCanyon` | 218 | 原版 生物质合成区 | 通关原版 生物质合成区 | 30 | 1 |
| 硅谷 | `SiliconValley` | 125 | 深邃峡谷 | **研究** 钛轧制机（`TiRollingMill`） | 20 | 4 |
| 皑皑冰原 | `EndlessSnowfield` | 227 | 原版 绵延群山 | 通关 深邃峡谷 | 46 | 2 |
| 飓风山鞍 | `HurricaneSaddle` | 24 | 皑皑冰原 | 通关 皑皑冰原 | 30 | 2 |
| 热点地区·滩头 | `Hotspot-Beachhead` | 101 | 原版 风吹群岛 | 通关原版 风吹群岛 | 50 | 3 |
| 热点地区·盐碱喷口 | `Hotspot-SaltwaterSpring` | 40 | 热点地区·滩头 | 通关 热点地区·滩头 | 50 | 2 |
| 热点地区·热点明珠 | `Hotspot-Pearl` | 100 | 热点地区·盐碱喷口 | 通关 **硅谷** | 基地 | 3 |

各区块的矿物分布见 [矿物分布](Ore-Distribution)；科技节点见 [科技树](Tech-Tree)。

相关页面：[科技与剧情](Tech-and-Story) · [科技树](Tech-Tree) · [矿物分布](Ore-Distribution)
