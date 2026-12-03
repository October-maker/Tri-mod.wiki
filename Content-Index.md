# 内容索引

本页是全部模组内容的分类入口。所有名称以中文 bundle 为准，括号内为内部内容名。

## 物品（46）

| 分组 | 数量 | 页面 |
|---|---|---|
| 建材 | 13 + 1  | [建材](Items-Building-Materials) |
| 矿物与原料 | 9 | [矿物与原料](Items-Raw-Minerals) |
| 中间产物 | 12 | [中间产物](Items-Intermediates) |
| 金属与合金 | 14 | [金属与合金](Items-Metals-and-Alloys) |
| 弹药与爆炸物 | 9 | [弹药与爆炸物](Items-Ammo-and-Explosives) |
| 桶装液体 | 2 | [桶装液体](Items-Barrels) |

## 液体（29）

| 分组 | 数量 | 页面 |
|---|---|---|
| 基础化工液体 | 15 | [基础化工液体](Liquids-Chemical) |
| 石油馏分 | 14 | [石油馏分](Liquids-Petroleum) |

## 方块（82 个 JSON + 若干 Java）

| 分组              | 数量 | 页面 |
|-----------------|---|---|
| 化工 / 冶金 / 硅 / 氮 | 35 个 JSON 方块 + 3 台 Java MRF | [化工与冶金](Chemical-and-Metallurgy) |
| 石油炼制与石化         | 13 个 Java 方块（10 台 MRF，按工序归类） | [石油化工](Petrochemicals) |
| 弹药加工与液体装罐（MRF们） | 4 台（全模组 17 台 MRF 中的一组） | [弹药加工与液体装罐](Blocks-Ammo-and-Filling) |
| 炮塔              | 4 种（2 JSON + 2 Java） | [弹药与炮塔](Ammo-and-Turrets) |
| 电力              | 4 | [电力](Blocks-Power) |
| 物流与热量           | 9 | [物流与热量](Blocks-Logistics-and-Heat) |
| 液体管道            | 4 | [液体管道](Blocks-Liquid-Pipes) |
| 钻头、墙体、辅助、航天     | 9 | [钻头、墙体与辅助建筑](Blocks-Mining-Walls-and-Aux) |
| 地形与矿脉           | 13 | [地形与装饰](Terrain-and-Decor) |
| 树木              | 4 | [地形与装饰](Terrain-and-Decor) |
| 核心              | 1 | [核心](Blocks-Core) |
| 单位构筑            | 1 | [单位](Units) |

## 单位

| 单位 | 说明 |
|---|---|
| 哨兵（`coreUnit`） | 哨塔核心的核心机，可建造、以修复光束维修建筑 |
| 205TGW | 炮射导弹（由「炮射导弹」弹药生成） |
| alpha / beta / gamma | 原版单位加强 |

详见 [单位](Units)。

## 状态效果（3 JSON + 1 Java）

| 状态 | 内部名 | 说明 |
|---|---|---|
| 铝热 | `thermiteReaction` | 由铝热剂弹药施加，伤害 6/帧并降低移速与血上限 |
| 电磁麻痹 | `EMIncapacitation` | 由电磁脉冲弹施加，移速 0.1×、装填 0.25× |
| 酸蚀 | `corrosion` | 伤害 4.5/帧；持续时间由施加它的液体弹药决定 |
| 强酸溶解 | `AcidAttack` | 伤害随持续时间从 3.2 涨到 24/帧，并降低移速与生命上限 |

详见 [状态效果](Status-Effects)。

## 天气（1）

| 天气 | 内部名 | 说明 |
|---|---|---|
| 粒子风暴 | `sporestorm` | 白色粒子 + 噪声、光照 -0.15、附加「冻结」、持续 10 分钟 |

详见 [天气](Weather)。

## 地形与装饰

| 类型 | 数量 | 页面 |
|---|---|---|
| 矿脉 / 地表 | 13 | [地形与装饰](Terrain-and-Decor) |
| 树木 | 4 | [地形与装饰](Terrain-and-Decor) |

## 战役区块（7）

深邃峡谷、皑皑冰原、热点地区·滩头、热点地区·盐碱喷口、热点地区·热点明珠、硅谷、飓风山鞍 —— 见 [战役与科技树](Campaign-and-Tech-Tree)。

## 界面与系统

| 系统 | 入口 | 页面 |
|---|---|---|
| Tmail 邮件 | 主菜单 / 行星界面 / 游戏内按钮 | [Tmail邮件系统](Tmail-Mail-System) |
| 特殊模式 | 主菜单「开始游戏」子菜单 | [特殊模式](Special-Mode) |
| 多配方工厂与堆叠 | 工厂方块配置面板 | [特殊机制](Special-Mechanics) |
| 启动欢迎界面、三角设置页 | 启动时 / 设置 | [特殊机制](Special-Mechanics) |
