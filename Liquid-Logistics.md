# 液体物流

模组共 4 个液体物流方块，接在原版导管之后。

| 方块 | 内部名 | 尺寸 | 血量 | 容量 / 跨度 | 建造需求 |
|---|---|---|---|---|---|
| 强化导管 | `reinforcedCatheter` | 1×1 | 320 | 容量 1、压力 0.995 | TiAlloy 1 + FeSteel 1 |
| 强化液体路由器 | `EnhancedLiquidRouter` | 1×1 | 420 | 容量 24 | TiAlloy 1 + FeSteel 1 + 钢化玻璃 5 |
| 强化液体交叉器 | `IntensifiedLiquidCrosser` | 1×1 | 375 | 定向分流 | TiAlloy 2 + FeSteel 1 |
| 强化液体桥 | `strengthenedLiquidBridge` | 1×1 | 360 | 容量 30、跨度 7 | TiAlloy 5 + FeSteel 5 |

## 强化导管

`reinforcedCatheter`，`Conduit` 类型，血量 320。

- `liquidPressure 0.995` 意味着几乎不损失流量，长链也不会明显掉速；
- 放置时自动替换：桥接位置 → 强化液体桥，交叉位置 → 强化液体交叉器。

## 强化液体路由器

`EnhancedLiquidRouter`，血量 420、容量 **24**，把一路液体分给多个方向。造价里带 5 个钢化玻璃，是四件里唯一需要非模组物品的。

## 强化液体交叉器

`IntensifiedLiquidCrosser`，`LiquidJunction`，血量 375，让两条强化导管十字交叉而不混合。造价 TiAlloy 2 + FeSteel 1。

## 强化液体桥

`strengthenedLiquidBridge`，跨度 **7**（比原版液体桥远），容量 **30**，不耗电。

相关页面：[运输与物流](Transport-and-Logistics) · [物品物流](Item-Logistics) · [化工与冶金](Chemical-and-Metallurgy)
