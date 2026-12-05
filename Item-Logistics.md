# 物品物流

模组共 7 个物品物流方块：6 个区块内物流 + 1 个远距离投送。

| 方块 | 内部名 | 尺寸 | 血量 | 关键数值 | 建造需求 |
|---|---|---|---|---|---|
| 强化传送带 | `reinforcedConveyorBelt` | 1×1 | 400 | 速度 40/秒 | FeSteel 1 + TiAlloy 1 |
| 强化交叉器 | `EnhancementJunction` | 1×1 | 400 | 速度 40/秒 | FeSteel 1 + TiAlloy 1 |
| 强化溢流门 | `reinforcedOverflowGate` | 1×1 | 320 | 速度 1、瞬移搬运、容量 0 | FeSteel 1 + TiAlloy 1 |
| 强化反向溢流门 | `reinforcedInvertOverflowGate` | 1×1 | 320 | 同溢流门，方向相反 | FeSteel 1 + TiAlloy 1 |
| 强化卸载器 | `ReinforcedUnloader` | 1×1 | 450 | 速度 20/秒 | FeSteel 8 + TiAlloy 5 |
| 强化连接桥 | `strengthenedItemBridge` | 1×1 | 350 | 跨度 6、传输 3 tick、不耗电 | FeSteel 1 + TiAlloy 1 |
| 资源投送装置 | `ResourceMassDriver` | 5×5 | 1000 | 射程 880、容量 200、装填 60 tick | FeSteel 80 + TiAlloy 120 + 单晶硅 30 |

## 强化传送带

`reinforcedConveyorBelt`，速度 **40 物品/秒**，血量 400。

- 放置时**自动替换**：交叉位置替换成强化交叉器（`junctionReplacement`），桥接位置替换成强化连接桥（`bridgeReplacement`）；
- `placeableLiquid: true`，传送带本身可以穿过液体。

## 强化交叉器

`EnhancementJunction`，与传送带同速度（40）、同血量（400）。

## 强化溢流门 / 强化反向溢流门

都是 `OverflowGate`，血量 320、速度 **1**、`instantTransfer` 瞬间搬运、`itemCapacity 0`（不缓存，来了就走）。

- 溢流门：主线满了才往侧边输出；
- 反向溢流门：`invert: true`，主线一有空就往侧边**反向抽取**，用来给缺料的分支补货。

两者都在子弹下方（`underBullets`），被弹幕覆盖也能正常工作。

## 强化卸载器

`ReinforcedUnloader`，1×1、血量 450、速度 **20 物品/秒**。

## 强化连接桥

`strengthenedItemBridge`，跨度 **6**、`transportTime 3`、**不耗电**（`hasPower: false`）。

## 资源投送装置

`ResourceMassDriver`，5×5 的投送炮。

- 射程 **880**、容量 **200**、装填 **60 tick**（1 秒）、弹速 10；
- 消耗电力 **192/秒**；
- 科技树父节点：强化卸载器。

相关页面：[运输与物流](Transport-and-Logistics) · [液体物流](Liquid-Logistics) · [热量传输](Heat-Logistics) · [电力传输](Power-Transmission)
