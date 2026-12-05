# 多配方工厂机制

多配方工厂（`MultiRecipeFactory`，简称 MRF）是一台方块内置多条配方的工厂。逻辑控制指令见 [MRF 逻辑控制](Mrf-Logic)。

## 基础行为

| 行为 | 说明 |
|---|---|
| 自动匹配 | 默认开启：优先**严格匹配**现有输入；没有结果时按配方声明的「欠压 / 低温即停」开关放宽条件再匹配 |
| 手动锁定 | 手动选择某条配方后锁定编号；输入不足时**效率归零**，不会自动切到别的配方 |
| 输入输出汇总 | `init()` 时按所有配方汇总输入过滤与输出列表，统一物流输出 |
| 输出上限 | 输出物品/液体达到容量上限时停止生产（可分别关闭） |
| 研究解锁 | 配方可声明 `requiresResearch`，会在科技树上生成隐藏的研究节点 |
| 状态保存 | 当前配方编号随存档、蓝图序列化（`configured` 配置同步） |
| 逻辑控制 | 逻辑处理器可读取/写入配方；处于「超控」状态时忽略逻辑处理器的控制 |
| 热量与跳闸 | 配方可声明 `heatEnabled` / `heatRequirement` / `recipeMaxEfficiency` / `efficiencyCurvePower`；`stopUndervoltage` 欠压跳闸、`stopLowTemperature` 低温跳闸 |

配方表在内容详情页会显示热量：启用了 heat 的配方，左侧列热量消耗、右侧列热量产出。

### 配方表与热量

- 一个 `Recipe` 可同时声明物品与液体输入/输出；`craftTime` 单位是 tick（60 tick = 1 秒），`powerUse` 是**每 tick** 耗电，面板按 `powerUse × 60` 显示每秒值。
- 高热配方在 `heatEnabled = true` 时读取 `heatRequirement`：热量不足会降效或跳闸；`recipeMaxEfficiency` 是超供热的效率上限，`efficiencyCurvePower` 调整效率曲线的陡峭程度。
- `stopUndervoltage = true`：电力不足直接停机（石油线 10 台与锅炉的燃料配方均如此）。
- `stopLowTemperature = true`：低温直接停机；设为 false 时允许“低热低速”继续生产。

### 生产进度条

面板在 AUTO 按钮上方有一条生产进度条：直接读取当前配方的 `progress`（0..1），用 `LoopingBar` 关闭原版 Bar 的数值平滑，保证与生产逐帧一致；文字显示当前配方的生产时长，切换配方时自动更新。

## 全模组的 17 台 MRF

| 分组 | 工厂 | 尺寸 | 配方数 | 详情页 |
|---|---|---|---|---|
| 化工 | 碱电解池 `alkalineElectrolyzer` | 4×4 | 2 | [化工与冶金](Chemical-and-Metallurgy#碱电解池-alkalineelectrolyzer) |
| 化工 | 钨碳化炉 `WCarbideFurnace` | 3×3 | 2 | [化工与冶金](Chemical-and-Metallurgy#钨碳化炉-wcarbidefurnace) |
| 化工 | 钨钢混合炉 `WSteelMixingFurnace` | 5×5 | 2 | [化工与冶金](Chemical-and-Metallurgy#钨钢混合炉-wsteelmixingfurnace) |
| 弹药/装罐 | 弹药加工厂 `BulletFactory` | 4×4 | 7 | [弹药加工与液体装罐](Blocks-Ammo-and-Filling) |
| 弹药/装罐 | 液体装罐器 `liquidFillingMachine` | 3×3 | 2 | 同上 |
| 弹药/装罐 | 液体排倒器 `liquidPourer` | 3×3 | 2 | 同上 |
| 电力 | 锅炉 `boiler` | 5×5 | 5 | [电力生产](Power-Generation) |
| 石油 | 一级常压蒸馏塔 | 5×5 | 2 | [石油化工](Petrochemicals) |
| 石油 | 二级常压蒸馏塔 | 3×3 | 2 | 同上 |
| 石油 | 减压蒸馏塔 | 5×5 | 2 | 同上 |
| 石油 | 催化裂化塔 | 3×3 | 2 | 同上 |
| 石油 | 加氢裂化塔 | 3×3 | 2 | 同上 |
| 石油 | 催化重整塔 | 3×3 | 2 | 同上 |
| 石油 | 芳烃联合装置 | 5×5 | 2 | 同上 |
| 石油 | 焦化加氢塔 | 5×5 | 2 | 同上 |
| 石油 | 蒸汽裂解塔 | 3×3 | 2 | 同上 |
| 石油 | 管式反应器 | 3×3 | 2 | 同上 |

石油的 10 台每台都有一条常电配方与一条高热配方，且全部 `stopUndervoltage = true`。

配方研究节点的生成规则见 [科技树](Tech-Tree#配方研究节点)。

相关页面：[加工与产业](Processing-and-Industry) · [堆叠工厂](Stacked-Factories) · [MRF 逻辑控制](Mrf-Logic)
