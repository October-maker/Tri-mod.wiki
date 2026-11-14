# 物流与热量

9 个方块：6 个物品物流、2 个热量传导、1 个远距离投送

| 方块 | 尺寸 | 血量   | 关键数值 | 建造需求 |
|---|---|------|---|---|
| 强化传送带 | 1×1 | 400  | 速度 0.4（显示 40/秒） | FeSteel 1 + TiAlloy 1 |
| 强化交叉器 | 1×1 | 400  | 速度 0.4 | FeSteel 1 + TiAlloy 1 |
| 强化溢流门 | 1×1 | 320  | 速度 1、瞬移搬运、容量 0 | FeSteel 1 + TiAlloy 1 |
| 强化反向溢流门 | 1×1 | 320  | 同溢流门，但方向反过来 | FeSteel 1 + TiAlloy 1 |
| 强化卸载器 | 1×1 | 450  | 速度 3 | FeSteel 8 + TiAlloy 5 |
| 强化连接桥 | 1×1 | 350  | 跨度 6、传输 3 tick、不耗电 | FeSteel 1 + TiAlloy 1 |
| 资源投送装置 | 5×5 | 1000 | 射程 880、容量 200、装填 60 tick | FeSteel 80 + TiAlloy 120 + 单晶硅 30 |
| 小型热传导器 | 2×2 | 430  | 导热，可旋转 | TiAlloy 20 + 石墨 40 |
| 小型热路由器 | 2×2 | 350  | 导热并可分流 | TiAlloy 10 + 石墨 50 |

## 强化传送带

`reinforcedConveyorBelt`，速度 **40 物品/秒**，血量 400

- 放置时**自动替换**：交叉位置替换成强化交叉器（`junctionReplacement`），桥接位置替换成强化连接桥（`bridgeReplacement`）；
- `placeableLiquid: true`，传送带本身可以穿过液体

## 强化交叉器

`EnhancementJunction`，与传送带同速度（40）、同血量（400）

## 强化溢流门 / 强化反向溢流门

都是 `OverflowGate`，血量 320、速度 **1**、`instantTransfer` 瞬间搬运、`itemCapacity 0`（不缓存，来了就走）。

- 溢流门：主线满了才往侧边输出；
- 反向溢流门：`invert: true`，主线一有空就往侧边**反向抽取**，用来给缺料的分支补货。

两者都在子弹下方（`underBullets`），被弹幕覆盖也能正常工作。

## 强化卸载器

`ReinforcedUnloader`，1×1、血量 450、速度 **20 物品/秒**

## 强化连接桥

`strengthenedItemBridge`，跨度 **6**、`transportTime 3`、**不耗电**（`hasPower: false`）

## 资源投送装置

`ResourceMassDriver`，5×5 的投送炮。

- 射程 **880**、容量 **200**、装填 **60 tick**（1 秒）、弹速 10；
- 消耗电力 **192/秒**
- 科技树父节点：强化卸载器

## 小型热传导器 / 小型热路由器

都是 `HeatConductor`，2×2、可旋转。

- 传导器：血量 430、造价 TiAlloy 20 + 石墨 40
- 路由器：血量 350、`splitHeat: true`，把一路热量**分叉**给多个方向；造价更低（TiAlloy 10 + 石墨 50）

相关页面：[液体管道](Blocks-Liquid-Pipes) · [电力](Blocks-Power) · [内容索引](Content-Index)
