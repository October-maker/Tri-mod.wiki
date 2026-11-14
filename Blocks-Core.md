# 核心
## 总表

| 方块 | 内部名 | 尺寸 | 血量 | 护甲 | 物品容量 | 单位上限 | 建造需求 |
|---|---|---|---|---|---|---|---|
| [哨塔核心](#哨塔核心) | `watchtowerCore` | 3×3 | 700 | 15 | 2000 | +10 | TiAlloy 300 + Al 100 + 单晶硅 100 |

## 详情

### 哨塔核心

- 内部名 `watchtowerCore`
- 主色：无（核心的 `color` 由队伍决定，JSON 未声明颜色字段）
- 物性：血量 700 · 尺寸 3×3 · 护甲 15 · 物品容量 2000 · 单位上限 +10 · 建造类别 effect
- 科技树父节点：位于 `原版 core-foundation` 之后
- description：新一代地区核心，平衡了造价与配置的产物
- 建造需求：TiAlloy 300 + Al 100 + 单晶硅 100
- 物品容量：2000，**所有物品共用这一个池子**（不是每种物品各 2000）
- 核心单位：`unitType: coreUnit`，即玩家出生与操纵的「哨兵」
- JSON：`assets/content/blocks/core/watchtowerCore.json`；行为类：`src/triangle/black/TriMoreCore.java`

护甲 15 对小口径弹药有可观减伤，但血量只有 700——它更依赖护甲而不是血条。

## 建造机制（`TriMoreCore`）
这些机制是为了扩展核心摆放的自由度，详细机制如下表

| 规则 | 实现 | 实际效果                      |
|---|---|---------------------------|
| 每队核心上限 **8 个** | `canPlaceOn()` 返回 `Vars.state.teams.cores(team).size < 8` | 最多只能放8个核心                 |
| 最后一个核心**不可拆除** | `canBreak()` 返回队伍核心数 `> 1` | 不能拆除最后一个核心                |
| 只能替换 `alwaysReplace` 方块 | `canReplace()` 返回 `other.alwaysReplace` | 与原版核心的放置规则一致 |

其余行为完全沿用原版 `CoreBlock`

## 研究

| 项 | 值 |
|---|---|
| 前置节点 | 位于 `原版 core-foundation` 之后 |
| 研究花费 | TiAlloy 500 + Al 500 + 单晶硅 500 |
| 研究花费倍率 | `researchCostMultiplier: 0.95` |
| 建造花费倍率 | `buildCostMultiplier: 0.5` |

## 与其它页面的关系

- 核心机「哨兵」的全部数值与两个武器见 [单位](Units)；
- 核心在科技树中的位置与它下面挂的方块见 [战役与科技树](Campaign-and-Tech-Tree)；
- 放置/拆除这类核心独有规则也记在 [特殊机制](Special-Mechanics) 的规则表里。

相关页面：[单位](Units) · [战役与科技树](Campaign-and-Tech-Tree) · [特殊机制](Special-Mechanics) · [内容索引](Content-Index)
