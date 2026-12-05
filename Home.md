# 三角模组 Wiki

![三角模组 Logo](TriLogo.png)

欢迎来到 **Triangle-mod** 的 Wiki。

三角模组是一个《Mindustry》的**原版拓展类模组**，基于赛普罗（Serpulo）主线创作：在原有战役的基础上加入了一整套化工、冶金、石油炼制产线，以及弹药、炮塔、单位、物流与 UI 系统。

| 项目 | 信息 |
|---|---|
| 模组名称 | triangle-mod（内部名「triangle」） |
| 当前版本 | v0.2.2.7 |
| 最低游戏版本 | 160 |
| 作者 | October |
| 源码 | [October-maker/Tri-mod](https://github.com/October-maker/Tri-mod) |
| 发布页 | [Releases](https://github.com/October-maker/Tri-mod/releases) |
| 交流群 | QQ 469358412 |

> 本 Wiki 内容整理基于模组版本 v0.2.2.7。若与游戏内表现不一致，以实际版本与源码为准。

## 内容分区

|  |  |  |  |
|:---:|:---:|:---:|:---:|
| [🛡️ **炮台与墙体**](Turrets-and-Walls)<br>炮塔、墙体与原版炮塔改动 | [⛏️ **钻头与矿物**](Drills-and-Ores)<br>钻头、矿脉与区块分布 | [🚚 **运输与物流**](Transport-and-Logistics)<br>物品、液体、电力与热量 | [🪖 **兵种与指挥**](Units-and-Command)<br>单位、构筑与指挥 |
| [🏭 **加工与产业**](Processing-and-Industry)<br>化工、石油、电力与蓝图 | [🔧 **补给与支持**](Supply-and-Support)<br>核心、修复与建造 | [🧠 **逻辑与控制**](Logic-and-Control)<br>MRF 逻辑指令与超控 | [📦 **物品与液体**](Items-and-Liquids)<br>46 种物品、29 种液体 |
| [🔬 **科技与剧情**](Tech-and-Story)<br>科技树、区块、剧情与天气 | [✉️ **Tmail**](Tmail)<br>邮件、资讯源与剧情信件 | [🎲 **特殊模式**](Special-Mode)<br>22 组、45 个词条 | [📖 **全站索引**](Content-Index)<br>全部页面清单 |

## 快速入口

[安装与常见问题](Installation-and-FAQ) · [全站索引](Content-Index) · [源码](https://github.com/October-maker/Tri-mod) · [Releases](https://github.com/October-maker/Tri-mod/releases) · [Issues](https://github.com/October-maker/Tri-mod/issues)

## 模组概述

### 世界观背景

在 readme 中：

> 在本模组中，Sharded（此后称 PL）在攻城略地时接收到了未知签名与证书的公开信号：其声称是对 PL 所释放信号的回应，期望与 PL 所在势力建交并附上一份数据库链接用以表达诚意。玩家将继续作为 PL 清剿敌对势力，并借助数据库内容进入太空。

简单来说，玩家将于一个太空势力交涉，并借此进入太空。完整叙事信息见 [剧情](Story)。

### 内容构成

| 类别 | 说明 |
|---|---|
| 物品 | 矿物、中间产物、金属与合金、弹药、桶装液体，共 46 种 |
| 液体 | 基础化工液体 15 种 + 石油馏分 14 种 |
| 方块 | 化工车间、石油装置（10 台多配方工厂）、物流、电力、防御、炮塔、核心 |
| 单位 | 核心单位「哨兵」、导弹单位 205TGW、原版单位加强 |
| 战役区块 | 从「深邃峡谷」到「飓风山鞍」，共 7 个 |
| 天气 | 粒子风暴 `sporestorm` |
| 状态效果 | 铝热、电磁麻痹、酸蚀、强酸溶解 |

各分类的完整清单见 [全站索引](Content-Index)。

## 技术特征

- **JSON + Java**。部分方块、物品、液体、单位和区块由 `assets/content/**/*.json` 定义；同时包含自定义逻辑（如多配方工厂、核心、近防炮、装甲反应弹药、邮件 UI、特殊模式等）由 `src/triangle/**` 下的 Java 类实现。
- **模组修改了原版内容**。例如给原版炮塔「幽灵」扩射程并追加碎甲弹/破甲弹，给「噩兆」扩射程并追加三种大口径弹药，加强原版 alpha/beta/gamma（见 [原版炮塔改动](Vanilla-Turret-Changes) 与 [单位](Units)）。
- **可选的第三方集成**。模组为 [TooManyItems](https://github.com/EB-wilson/TooManyItems) 提供 MRF 的配方展示适配；如果实在不知道一个物品该如何生产，可以试试装载 TMI 辅助游玩。当然，不装载 TMI 模组也不会无法运行。

## 关于内容更新

- **Erekir（埃里克尔）战役**：暂无相关更新内容。
- **新星球**：仍在规划中。

## 许可证与声明

| 对象 | 许可 |
|---|---|
| 代码 | MIT（`LICENSE`） |
| 贴图素材 | CC BY 4.0（`LICENSE-ASSETS`） |
| 仓库内另附 | GPL-3.0 全文（`LICENSE-GPL-3.0`），第三方向内容的使用与署名见第三方声明 |

- 第三方素材（含第三方作者绘制的贴图）的署名与授权见 [THIRD_PARTY_NOTICES.zh-CN.md](https://github.com/October-maker/Tri-mod/blob/main/THIRD_PARTY_NOTICES.zh-CN.md)。
- **代码**：部分源代码由 AI 编程助手辅助生成、重构或调试，均经维护者审核、修改并验证后纳入项目，由维护者对最终代码负责。
- **贴图**：全部贴图素材均由人类创作者绘制，生产链中不含 AI 生成、AI 辅助绘制或 AI 图像处理。

## 反馈渠道

- 提交 issue：<https://github.com/October-maker/Tri-mod/issues>
- 交流群：QQ **469358412**（开发、讨论与反馈集中于此）
- 反馈前请先核对模组版本与游戏版本，如游戏崩溃记得附上报错文本与 `crashes` 目录下的日志。
