# 地形与装饰

模组共 13 种矿脉 / 地表方块 + 4 种树木

| 地形 | 内部名 | 类型 | 掉落 / 产出 | 变体数 |
|---|---|---|---|---|
| 铝土矿脉 | `bauxiteVein` | 矿石 | 铝土矿 `bauxite` | 3 |
| 铜钴矿 | `copperCoOre` | 矿石 | 铜钴矿 `copperCo` | 3 |
| 花岗岩 | `granite` | 矿石 | 高岭土 `kaolin` | 3 |
| 赤铁矿 | `hematite` | 矿石 | 氧化铁 `Fe2O3` | 2 |
| 镍矿 | `nickelOre` | 矿石 | 镍原矿 `NiOre` | 3 |
| 铂矿 | `PtOre` | 矿石 | 铂 `Pt` | 3 |
| 石英 | `quartz` | 矿石 | 石英砂 `SiSand` | 3 |
| 硫磺结晶 | `SCrystal` | 矿石 | 硫磺 `S` | 3 |
| 盐 | `saltLand` | 矿石 | 盐 `NaCl` | 3 |
| 钒矿 | `VOre` | 矿石 | 钒钛磁铁矿 `VTiFe` | 3 |
| 铬铁矿 | `CrOre` | 矿石 | 铬铁矿 `chromite` | 3 |
| 富盐滩地 | `RichSaltMarshland` | 地表（液体） | 盐水 `salineWater` | 0 |
| 白沙 | `WhiteSand` | 地表 | 原版沙 `sand` | 3 |
| 乔木 | `arbor` | 树木 | — | 3 |
| 灌木 | `shrub` | 树木 | — | 3 |
| 高大乔木 | `tallArborealTrees` | 树木 | — | 3 |
| 宽大灌木 | `broadShrub` | 树木 | — | 3 |

## 矿石类（11）

| 地形 | 掉落物 | 地图颜色 | 备注     |
|---|---|---|--------|
| 铝土矿脉 | [铝土矿](Items-Raw-Minerals) | `B23B00` | 铝 → 钛合金链相关 |
| 铜钴矿 | [铜钴矿](Items-Raw-Minerals) | `F0F0F0` | 铜、钴的共同来源 |
| 花岗岩 | [高岭土](Items-Raw-Minerals) | `DD9090` | 可开采高岭土 |
| 赤铁矿 | [氧化铁](Items-Intermediates) | `B23B00` | 开采氧化铁  |
| 镍矿 | [镍原矿](Items-Raw-Minerals) | `F0C0A0` | 镍 → 特种钢的产线 |
| 铂矿 | [铂](Items-Metals-and-Alloys) | `909090` | 催化剂原料，产量点稀少 |
| 石英 | [石英砂](Items-Raw-Minerals) | `DFDFDF` | 硅 / 单晶硅链起点 |
| 硫磺结晶 | [硫磺](Items-Raw-Minerals) | `FFFF00` | 硫酸的生产原料 |
| 盐 | [盐](Items-Raw-Minerals) | `E0E0D0` | 烧碱 / 氯碱链相关 |
| 钒矿 | [钒钛磁铁矿](Items-Raw-Minerals) | `B37556` | 钒、钛、铁三合一矿 |
| 铬铁矿 | [铬铁矿](Items-Raw-Minerals) | `707070` | 不锈钢 / 特种钢原料 |

## 地表类（2）

### 富盐滩地 `RichSaltMarshland`

`Floor` 类型，本质是一层**浅水**：

- `isLiquid: true` + `shallow: true` + `shallow` 缓存层 `water`：视觉上是水，单位能蹚；
- `liquidDrop: salineWater`、`liquidMultiplier: 0.8`：抽水泵放上去能抽**盐水**，产量是常规的 80%；
- `speedMultiplier: 0.8`：单位走上去减速 20%；
- `placeableOn: true`：可以在上面直接盖建筑。

### 白沙 `WhiteSand`

`Floor` 类型，`itemDrop: sand`——掉的是**原版沙**，不是石英砂；有 3 种变体，可放置建筑、支持覆盖层。

## 树木类（4）

`TreeBlock`，只有外观变体（各 3 种），被摧毁时不掉落模组物品，属于纯装饰

| 树木 | 内部名 | 外观定位      |
|---|---|-----------|
| 乔木 | `arbor` | 常规树，中等高度  |
| 灌木 | `shrub` | 低矮灌丛      |
| 高大乔木 | `tallArborealTrees` | 高大的热带雨林乔木 |
| 宽大灌木 | `broadShrub` | 冠幅很宽的灌木   |

## 区块中的矿物


| 区块        | 包含矿物                            |
|-----------|---------------------------------|
| 皑皑冰原      | 赤铁矿                             |
| 热点地区·盐碱喷口 | 硫磺结晶，钒钛磁铁矿，铝土矿脉，富盐滩地            |
| 硅谷        | 硫磺结晶，钒钛磁铁矿，铝土矿脉，盐，石英            |
| 飓风山鞍      | 钒钛磁铁矿，铝土矿脉，铜钴矿，镍原矿，铬铁矿          |
| 热点地区·滩头   | 钒钛磁铁矿，铝土矿脉，赤铁矿                  |
| 热点地区·热点明珠 | 硫磺结晶，钒钛磁铁矿，铝土矿脉，赤铁矿,铂矿,花岗岩,富盐滩地 |
区块清单见 [战役与科技树](Campaign-and-Tech-Tree)。

相关页面：[矿物与原料](Items-Raw-Minerals) · [内容索引](Content-Index)
