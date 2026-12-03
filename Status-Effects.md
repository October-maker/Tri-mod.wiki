# 状态效果

模组共 4 个状态效果：**3 个来自 JSON**（`assets/content/status/`），**1 个来自 Java**（`AcidAttack`，`GrowingDamageStatusEffect`）

| 状态 | 内部名 | 来源文件 | 关键数值 |
|---|---|---|---|
| 铝热 | `thermiteReaction` | `status/thermiteReaction.json` | 伤害 6/帧、移速 0.8×、生命上限 0.9× |
| 电磁麻痹 | `EMIncapacitation` | `status/EMIncapacitation.json` | 移速 0.1×、装填 0.25× |
| 酸蚀 | `corrosion` | `status/corrosion.json` | 伤害 4.5/帧、移速 0.95×、生命上限 0.85× |
| 强酸溶解 | `AcidAttack` | `TriStatus.java` / `GrowingDamageStatusEffect.java` | 伤害 3.2 → 24/帧（10 秒内线性涨满） |

## 铝热 `thermiteReaction`

JSON 定义，`alwaysUnlocked: false`

- `damage: 6`——每帧 6 点伤害，属于**高持续伤害**类；
- `speedMultiplier: 0.8`、`healthMultiplier: 0.9`：同时削移速与血上限；
- `effectChance: 1`：必定生效
- `effect`: 白色到橙红的短线粒子（`FFFFFF → FFAC80`）
- 施加源：**铝热剂**弹药（`thermite`，由弹药加工厂生产）。铝热剂本身也是高爆炸性物品，机制见 [弹药与炮塔](Ammo-and-Turrets)。

## 电磁麻痹 `EMIncapacitation`

JSON 定义，颜色 `00A6FF`（电蓝）。

- `speedMultiplier: 0.1`：移速只剩 10%，几乎定身；
- `reloadMultiplier: 0.25`：装填速度只剩 25%，等于把对方的炮塔按成慢动作；
- `effectChance 1` ：必定生效
- 施加源：**电磁脉冲弹**（`EMPB`）

持续时间由弹药决定，具体见 [弹药与炮塔](Ammo-and-Turrets)。

## 酸蚀 `corrosion`

JSON 定义，是一个**通用腐蚀标记**：数值固定在这里，但可以由不同弹药施加。

- `damage: 4.5`/帧、`speedMultiplier: 0.95`、`healthMultiplier: 0.85`；
- `opposites: ["wet", "freezing"]`：与「潮湿」「冻结」互斥；
- 施加源：**溶解塔**的酸液弹药，三种酸的持续时间不同：

| 液体 | 施加状态 | `statusDuration` |
|---|---|---|
| 硝酸 `HNO3` | 酸蚀 | 300 tick（5 秒） |
| 盐酸 `hydrochloricAcid` | 酸蚀 | 120 tick（2 秒） |
| 硫酸 `H2SO4` | 酸蚀 | 180 tick（3 秒） |
| 王水 `aquaRegia` | **强酸溶解**（见下） | 300 tick（5 秒） |

## 强酸溶解 `AcidAttack`

Java 定义，类为 `triangle.black.GrowingDamageStatusEffect`——**每个单位单独记录当前伤害值**，从 `baseDamage` 线性涨到 `maxDamage`

| 参数 | 值 | 含义 |
|---|---|---|
| `baseDamage` | 3.2 | 刚中毒时的每帧伤害 |
| `maxDamage` | 24 | 伤害上限（约 7.5 倍于初始） |
| `timeToMax` | 10 秒 | 涨满所需时间；每帧步长 = (24 - 3.2) / (10 × 60) |
| `transitionDamage` | 14 | 与「潮湿 / 冻结」互相顶替时的过渡伤害 |
| `speedMultiplier` | 0.5 | 移速砍半 |
| `healthMultiplier` | 0.7 | 生命上限降到 70% |

其他实现细节：

- 伤害用 `damageContinuousPierce()` 结算——**无视护甲**，每个 tick 独立扣血（引擎内部再乘 `Time.delta`）。
- 每个单位的成长进度独立保存；**首次施加**时重置为 `baseDamage`，仅延长持续时间不会打断已有的成长进度。
- 统计页把每帧伤害 ×60 显示为每秒值：`192 ----10s---> 1440`。
| `color` | `ffc455` | 酸蚀黄 |
| `opposites` | `wet`, `freezing` | 互斥状态 |

伤害走 `damageContinuousPierce`（无视护甲），机制与炮塔数值见 [弹药与炮塔](Ammo-and-Turrets)，相关液体见 [基础化工液体](Liquids-Chemical)。

## 互斥关系一览

```
酸蚀   ↔ 潮湿 / 冻结
强酸溶解 ↔ 潮湿 / 冻结
```

相关页面：[弹药与炮塔](Ammo-and-Turrets) · [特殊机制](Special-Mechanics) · [内容索引](Content-Index)
