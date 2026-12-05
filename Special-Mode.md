# 特殊模式

特殊模式（`TriPresetMode` / `TriPresetDialog`）的进入界面位于主菜单「开始游戏」下。

- 面板标题：特殊模式（`tri.preset.title`）
- 起始地图：**行星发射终端-终始**（`battleplan-planetaryTerminal`）
- 词条规模：**22 组、45 个词条**
- 每个已选词条带一个「价值」数字，右侧「价值」框显示合计（`selectedValueTotal()`）

| 子页面 | 收录内容 | 主要子表 | 条目 |
|---|---|---|---|
| [词条详情](Special-Mode-Options) | 45 个词条的逐条效果、实现与前置 | 每词条的效果/数值表 | 45 |

## 本区速览

| 项目 | 内容 |
|---|---|
| 规模 | 22 组、45 个词条 |
| 主面板 | 14 列 × 3 行 |
| 右侧网格 | 4 个单选项 |
| 改名口径 | 观测阻断、三面受击、亚轨道压制 |
| 前置链 | 难度「毁灭」→ 敌方提升类第三档；「亚轨道压制」→ 我方削弱类第三档 |

## 面板布局

主区是 **14 列 × 3 行**的方阵，对应游戏内面板的位置：

| 列 | 内容 |
|---|---|
| 第 1 列 | 出怪间隔（三档） |
| 第 2 列 | 单选项合并列：精兵强将 / 特攻队配装 / 人工智能 |
| 第 3 列 | 游戏难度（正常 / 困难 / 毁灭） |
| 第 4 列 | 敌方单位生命（三档） |
| 第 5 列 | 敌方单位伤害（三档） |
| 第 6 列 | 敌方建筑生命（三档） |
| 第 7 列 | 敌方炮台伤害（三档） |
| 第 8 列 | 单选项合并列：不完整数据库 / 应急生产 / 亚轨道压制 |
| 第 9 列 | 我方单位伤害（三档） |
| 第 10 列 | 我方炮台伤害（三档） |
| 第 11 列 | 我方建筑生命（三档） |
| 第 12 列 | 我方单位生命（三档） |
| 第 13 列 | 先锋军（一半储量 / 零储量 / 上限 1/4） |
| 第 14 列 | 轻步兵（次代核心 / 初代核心；第三行为空） |

右侧是定高网格，共 4 个单选项：

| 网格位置 | 词条 | 价值 |
|---|---|---|
| 第 1 列第 1 行 | [观测阻断](Special-Mode-Options#观测阻断) | 1 |
| 第 1 列第 2 行 | [三面受击](Special-Mode-Options#三面受击) | 1 |
| 第 1 列第 3 行 | [砂石地貌](Special-Mode-Options#砂石地貌) | 1 |
| 第 2 列第 1 行 | [不稳定地质](Special-Mode-Options#不稳定地质) | 1 |
| 第 2 列第 2、3 行 | — | — |

> 第 2、8 列是**单选项合并列**：同一列的三行是三个彼此独立的单选项，不属于同一组；表头只标该列首项。

## 词条总表

| 档位 | [出怪间隔](Special-Mode-Options#出怪间隔-第一档) | [精兵强将](Special-Mode-Options#精兵强将) | [游戏难度](Special-Mode-Options#游戏难度-正常) | [敌方单位生命](Special-Mode-Options#敌方单位生命-第一档) | [敌方单位伤害](Special-Mode-Options#敌方单位伤害-第一档) | [敌方建筑生命](Special-Mode-Options#敌方建筑生命-第一档) | [敌方炮台伤害](Special-Mode-Options#敌方炮台伤害-第一档) | [不完整数据库](Special-Mode-Options#不完整数据库) | [我方单位伤害](Special-Mode-Options#我方单位伤害-第一档) | [我方炮台伤害](Special-Mode-Options#我方炮台伤害-第一档) | [我方建筑生命](Special-Mode-Options#我方建筑生命-第一档) | [我方单位生命](Special-Mode-Options#我方单位生命-第一档) | [先锋军](Special-Mode-Options#先锋军-一半储量) | [轻步兵](Special-Mode-Options#轻步兵-次代核心) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 第 1 档 | [0.8x](Special-Mode-Options#出怪间隔-第一档) | [精兵强将](Special-Mode-Options#精兵强将) | [正常](Special-Mode-Options#游戏难度-正常) | [+100%](Special-Mode-Options#敌方单位生命-第一档) | [+100%](Special-Mode-Options#敌方单位伤害-第一档) | [+100%](Special-Mode-Options#敌方建筑生命-第一档) | [+100%](Special-Mode-Options#敌方炮台伤害-第一档) | [不完整数据库](Special-Mode-Options#不完整数据库) | [-25%](Special-Mode-Options#我方单位伤害-第一档) | [-25%](Special-Mode-Options#我方炮台伤害-第一档) | [-25%](Special-Mode-Options#我方建筑生命-第一档) | [-25%](Special-Mode-Options#我方单位生命-第一档) | [一半储量](Special-Mode-Options#先锋军-一半储量) | [次代核心](Special-Mode-Options#轻步兵-次代核心) |
| 第 2 档 | [0.66x](Special-Mode-Options#出怪间隔-第二档) | [特攻队配装](Special-Mode-Options#特攻队配装) | [困难](Special-Mode-Options#游戏难度-困难) | [+200%](Special-Mode-Options#敌方单位生命-第二档) | [+200%](Special-Mode-Options#敌方单位伤害-第二档) | [+200%](Special-Mode-Options#敌方建筑生命-第二档) | [+200%](Special-Mode-Options#敌方炮台伤害-第二档) | [应急生产](Special-Mode-Options#应急生产) | [-50%](Special-Mode-Options#我方单位伤害-第二档) | [-50%](Special-Mode-Options#我方炮台伤害-第二档) | [-50%](Special-Mode-Options#我方建筑生命-第二档) | [-50%](Special-Mode-Options#我方单位生命-第二档) | [零储量](Special-Mode-Options#先锋军-零储量) | [初代核心](Special-Mode-Options#轻步兵-初代核心) |
| 第 3 档 | [0.5x](Special-Mode-Options#出怪间隔-第三档) | [人工智能](Special-Mode-Options#人工智能) | [毁灭](Special-Mode-Options#游戏难度-毁灭) | [+400%](Special-Mode-Options#敌方单位生命-第三档) | [+400%](Special-Mode-Options#敌方单位伤害-第三档) | [+400%](Special-Mode-Options#敌方建筑生命-第三档) | [+400%](Special-Mode-Options#敌方炮台伤害-第三档) | [亚轨道压制](Special-Mode-Options#亚轨道压制) | [-75%](Special-Mode-Options#我方单位伤害-第三档) | [-75%](Special-Mode-Options#我方炮台伤害-第三档) | [-75%](Special-Mode-Options#我方建筑生命-第三档) | [-75%](Special-Mode-Options#我方单位生命-第三档) | [上限 1/4](Special-Mode-Options#先锋军-上限-14) | — |

第三档的灰色前置见 [互锁规则](#互锁规则)。

## 互锁规则

| 词条 | 前置 |
|---|---|
| 敌方单位生命 / 敌方单位伤害 / 敌方建筑生命 / 敌方炮台伤害 的**第三档** | 游戏难度「毁灭」 |
| 我方单位伤害 / 我方炮台伤害 / 我方建筑生命 / 我方单位生命 的**第三档** | 亚轨道压制 |
| 先锋军「上限 1/4」 | 轻步兵「初代核心」 |
| 轻步兵「次代核心」/「初代核心」 | 先锋军「零储量」 |

- 取消前置选择时，依赖它的选项会被自动清除（`pruneLocks()`）；
- 「零储量 → 初代核心 → 上限 1/4」是一个有意的白名单循环：轻步兵允许「零储量」或「上限 1/4」，而「上限 1/4」又只允许初代核心，因此两条路径都能走通，不会把整组锁死。

## 默认态与结算

| 项 | 默认行为 |
|---|---|
| 游戏难度 | 一个都不选时按原版「休闲」：敌方单位生命与每波数量 ×0.5、波次间隔 ×2 |
| 初始核心资源 | 未选「先锋军」时，按地图 `rules.loadout` 每种资源铺到 **13000**（受核心容量截断） |
| 配方研究 | 默认 `ignoreRecipeResearch = true`，所有 MRF 配方可用；选「不完整数据库」才恢复研究限制 |
| 堆叠研究 | 默认 `ignoreStackResearch = true`，可叠到工厂 `stackLimit`；选「砂石地貌」才完全禁止 |
| 状态类词条 | 在 `UnitCreateEvent` 时补一次，之后不足 90 tick 就补满，保证出场第一帧即带状态 |
| 核心替换 | 第一帧把初始核心换成目标方块，再按先锋军档位重写资源 |

词条的数值改动落在 `Rules`（难度、波次、发射台）与 `TriPresetMode` 的静态倍率上；单位/建筑的实例数值在创建或放置时改写。开局资源在 `Logic.play()` 之后的第一个 `Trigger.update` 结算，避免被地图自带 loadout 覆盖。

相关分区：[科技与剧情](Tech-and-Story) · [补给与支持](Supply-and-Support)

相关页面：[特殊模式词条详情](Special-Mode-Options) · [战役与区块](Campaign-and-Sectors) · [核心](Blocks-Core)
