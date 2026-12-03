# 弹药加工与液体装罐

这一组的 4 个方块——**弹药加工厂**、**液体装罐器**、**液体排倒器**、**锅炉**——是全模组 **17 台多配方工厂（`MultiRecipeFactory`）**中的 4 台。多配方工厂本身的运作机制（切换配方、进度条、镜像、堆叠变体生成）见 [特殊机制](Special-Mechanics)；石油线的 10 台 MRF 见 [石油化工](Petrochemicals) 的工序归类。

## 总表

| 方块 | 内部名 | 尺寸 | 血量 | 物品容量 | 液体容量 | 堆叠上限 |
|---|---|---|---|---|---|---|
| [弹药加工厂](#弹药加工厂) | `BulletFactory` | 4×4 | 20 | 20 | 20 | 3 |
| [液体装罐器](#液体装罐器) | `liquidFillingMachine` | 3×3 | 50 | 40 | 120 | 5 |
| [液体排倒器](#液体排倒器) | `liquidPourer` | 3×3 | 50 | 40 | 120 | 5 |
| [锅炉](#锅炉) | `boiler` | 5×5 | 67 | 50 | 320 | — |

## 详情

### 弹药加工厂

- 内部名 `BulletFactory`
- 物性：血量 **20** · 尺寸 4×4 · 物品容量 20 · 液体容量 20 · 堆叠上限 3 · 建造类别 crafting
- 科技树父节点：`sandRefiningPool`（沙提纯池）
- description：加工各种弹药
- details：做完你的做你的
- 建造需求：Cu 10 + TiAlloy 30 + FeSteel 20 + 单晶硅 10

配方表（`craftTime` 单位是 tick，60 tick = 1 秒；`powerUse` 是每 tick 消耗，×60 即每秒电耗；产出量已换算成每秒）：

| 序号 | 弹药 | 投入 | 产出 | 时长 | 每秒电耗 |
|---|---|---|---|---|---|
| 1 | 小口径破甲弹 `LHEAT` | Cu 2 + FeSteel 1 + TNT 1 | LHEAT **4** | 15 tick（0.25 s） | 20 |
| 2 | 铝热剂 `thermite` | 铝土矿 1 + FeSteel 1 + 氧化铁 3 | thermite **6** | 10 tick（0.17 s） | 10 |
| 3 | 轨道钨芯弹 `WBullet` | 钨钢 2 + 镍 1 | WBullet **3** | 60 tick（1 s） | 60 |
| 4 | 小口径碎甲弹 `LHESH` | 聚乙烯 2 + FeSteel 4 + TNT 6 | LHESH **4** | 30 tick（0.5 s） | 30 |
| 5 | 大口径高爆弹 `BHE` | FeSteel 5 + TNT 12 | BHE **1** | 60 tick（1 s） | 120 |
| 6 | 大口径破甲弹 `BHEAT` | Cu 5 + FeSteel 4 + TNT 6 | BHEAT **1** | 90 tick（1.5 s） | 220 |
| 7 | 大口径碎甲弹 `BHESH` | 聚乙烯 4 + FeSteel 4 + TNT 6 | BHESH **1** | 90 tick（1.5 s） | 180 |

几个读表要点：

- **序号 3、5、6、7 是 `requiresResearch: true`**（第 4 条小口径碎甲弹不需要研究），会各自生成一个配方研究节点，节点名就是 `<工厂名>-<序号>`，即 `BulletFactory-3/5/6/7`，显示名为「轨道钨芯弹 / 大口径高爆弹 / 大口径破甲弹 / 大口径碎甲弹」；
- 其中 `BulletFactory-3` 额外要求**先制造钨钢**（`Recipe.tech(WSteel)`）；
- 大口径弹药们（5/6/7）电耗 120~220/秒
- 破甲/碎甲/高爆的实战差异见 [弹药与炮塔](Ammo-and-Turrets)。

**堆叠**：`stackable = true`，`stackUpgrade(3)` → 最多 3 层，升级节点花费 **Al 120 + TiAlloy 150**，节点名 `BulletFactory-stack-3`，显示为「弹药加工厂 堆叠层数升级 1」。

### 液体装罐器

- 内部名 `liquidFillingMachine`
- 物性：血量 50 · 尺寸 3×3 · 物品容量 40 · 液体容量 120 · 堆叠上限 5 · 建造类别 crafting
- 科技树父节点：`SaltMixingPool`（盐混合池）
- description：将液体装桶
- 建造需求：Cu 10 + TiAlloy 10 + FeSteel 20 + 钢化玻璃 10
- 面板：`verticalStackPanels: true`，堆叠后配方选择面板改为纵向排列

| 配方 | 投入 | 产出 | 时长 | 每秒电耗 |
|---|---|---|---|---|
| 装水 | 钢化玻璃 2 + 水 1 | 水桶 `barrel` **5** | 60 tick | 12 |
| 装盐水 | 钢化玻璃 2 + 盐水 1 | 盐水桶 `saltwaterBucket` **5** | 60 tick | 12 |

**堆叠**：`stackUpgrade(5)` → 最多 5 层，花费 **Al 90 + TiAlloy 80**（节点 `liquidFillingMachine-stack-5`）。

### 液体排倒器

- 内部名 `liquidPourer`
- 物性：血量 50 · 尺寸 3×3 · 物品容量 40 · 液体容量 120 · 堆叠上限 5 · 建造类别 crafting
- 科技树父节点：`liquidFillingMachine`（液体装罐器）
- description：将液体从桶中倒出，桶不会回收
- 建造需求：Cu 10 + TiAlloy 10 + FeSteel 15 + 钢化玻璃 15
- 面板：`verticalStackPanels: true`

| 配方 | 投入 | 产出 | 时长 | 每秒电耗 |
|---|---|---|---|---|
| 倒水 | 水桶 5 | 水 1 | 60 tick | 7 |
| 倒盐水 | 盐水桶 5 | 盐水 1 | 60 tick | 7 |

**堆叠**：`stackUpgrade(5)` → 最多 5 层，花费同样是 **Al 90 + TiAlloy 80**（节点 `liquidPourer-stack-5`）。

### 锅炉

- 内部名 `boiler`
- 物性：血量 67 · 尺寸 5×5 · 物品容量 50 · 液体容量 320 · 堆叠上限 1（无升级） · 建造类别 **power**
- 科技树父节点：`BulletFactory`（弹药加工厂）
- description：消耗热量或燃料将水加热为热蒸汽
- details：超级热水壶
- 建造需求：TiAlloy 125 + FeSteel 105 + Cu 60 + 单晶硅 30

#### 烧油配方（4 条）

| 燃料 | 燃料流量 | 进水 | 出蒸汽 | 时长 / 电耗 |
|---|---|---|---|---|
| 汽油 `oilGasoline` | 0.45 | 5.18 | 5.18 | 60 tick / 105 电每秒 |
| 煤油 `oilKerosene` | 0.36 | 4.15 | 4.15 | 60 tick / 105 电每秒 |
| 柴油 `oilDiesel` | 0.40 | 4.92 | 4.92 | 60 tick / 105 电每秒 |
| 重油 `oilHeavy` | 0.50 | 5.38 | 5.38 | 60 tick / 105 电每秒 |


#### 热量配方（1 条）

| 进水 | 出蒸汽 | 热量需求 | 效率上限 | 时长 / 电耗 |
|---|---|---|---|---|
| 水 5.0 | 蒸汽 5.0 | **50** | `recipeMaxEfficiency 2` | 60 tick / 105 电每秒 |

#### 与汽轮机的配合

汽轮机生产 **10 热蒸汽/秒**产 210/tick（即12600单位每秒） 电，而锅炉单台每秒只产 4.15~5.38 蒸汽，即**两台锅炉才能喂满一台汽轮机**。同时汽轮机输出冷蒸汽，必须注意的是**冷蒸汽装满会爆炸**，详见 [电力](Blocks-Power)。

相关页面：[化工与冶金](Chemical-and-Metallurgy) · [石油化工](Petrochemicals) · [弹药与炮塔](Ammo-and-Turrets) · [电力](Blocks-Power) · [内容索引](Content-Index)
