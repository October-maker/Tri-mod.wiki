# 热量传输

模组共 2 个热量方块，都是 `HeatConductor`，2×2、可旋转。

| 方块 | 内部名 | 尺寸 | 血量 | 特点 | 建造需求 |
|---|---|---|---|---|---|
| 小型热传导器 | `SmallHeatConductor` | 2×2 | 430 | 直线导热 | TiAlloy 20 + 石墨 40 |
| 小型热路由器 | `SmallHeatRouter` | 2×2 | 350 | `splitHeat: true`，把一路热量分叉给多个方向 | TiAlloy 10 + 石墨 50 |

## 小型热传导器

血量 430，负责把热量从热源沿直线送到用热方块；自身不消耗热量。

## 小型热路由器

血量 350，`splitHeat: true`，把一路热量**分叉**给多个方向；造价更低（TiAlloy 10 + 石墨 50）。

热量在多配方工厂里是生产条件之一：高热配方需要 `heatRequirement`，不足会降效或跳闸，见 [多配方工厂机制](Factory-Mechanics)。

相关页面：[运输与物流](Transport-and-Logistics) · [电力生产](Power-Generation) · [多配方工厂机制](Factory-Mechanics)
