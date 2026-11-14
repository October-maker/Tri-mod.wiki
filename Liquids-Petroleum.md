# 石油馏分

**14 种石油馏分**，是原油经电脱盐 → 常压蒸馏 → 减压蒸馏 → 二次加工这条线的产物。它们的物性写在同一套 liquids 内容的 **`Oil/` 子目录**下（`assets/content/liquids/Oil/<内部名>.json`），`TriLiquids.java` 里只负责注册颜色。

## 速查表

| 液体 | 内部名 | 温度 | 粘度 | 热容 | 易燃性 | 爆炸性 | 气体 |
|---|---|---|---|---|---|---|---|
| [原油](#原油) | `oilCrude` | 0.5 | 0.8 | 0.1 | 1.7 | 1.7 | 否 |
| [重油](#重油) | `oilHeavy` | 0.5 | 0.8 | 0.1 | 1 | 1.5 | 否 |
| [柴油](#柴油) | `oilDiesel` | 0.5 | 0.8 | 0.1 | 1.5 | 1.8 | 否 |
| [汽油](#汽油) | `oilGasoline` | 0.5 | 0.8 | 0.1 | 3.5 | 2.5 | 否 |
| [煤油](#煤油) | `oilKerosene` | 0.5 | 0.8 | 0.1 | 2.5 | 3.7 | 否 |
| [常压混合气](#常压混合气) | `oilMixedGas` | 0.8 | 0.1 | 0.1 | 5.2 | 7.8 | 是 |
| [石油气](#石油气) | `oilPetroleumGas` | 0.6 | 0.1 | 0.1 | 5 | 2.5 | 是 |
| [减压瓦斯油](#减压瓦斯油) | `oilVGO` | 0.5 | 0.8 | 0.1 | 3.2 | 1.2 | 否 |
| [减压渣油](#减压渣油) | `oilVacuumResidue` | 0.5 | 0.8 | 0.1 | 2.1 | 1.2 | 否 |
| [石脑油](#石脑油) | `oilNaphtha` | 0.5 | 0.8 | 0.1 | 2.2 | 3.5 | 否 |
| [重整生成油](#重整生成油) | `oilReformate` | 0.7 | 0.7 | 0.1 | 4.5 | 5.2 | 否 |
| [芳香烃](#芳香烃) | `oilArene` | 0.5 | 0.75 | 0.1 | 2.5 | 3.3 | 否 |
| [蜡油](#蜡油) | `oilWax` | 0.5 | 0.9 | 0.1 | 3.2 | 1.2 | 否 |
| [乙烯](#乙烯) | `oilEthylene` | 0.5 | 0.8 | 0.1 | 4 | 6 | 是 |

## 详情

### 原油

- 内部名 `oilCrude`
- 物性：温度 0.5 · 粘度 0.8 · 热容 0.1 · 易燃性 1.7 · 爆炸性 1.7 · 气体 否
- JSON：`assets/content/liquids/Oil/oilCrude.json`
- description：去除了石油中盐分和水的液体
- details：where?
- 产出：电脱盐脱水罐
- 消耗：一级常压蒸馏塔

返回 [石油馏分表格](#石油馏分)

### 重油

- 内部名 `oilHeavy`
- 物性：温度 0.5 · 粘度 0.8 · 热容 0.1 · 易燃性 1 · 爆炸性 1.5 · 气体 否
- JSON：`assets/content/liquids/Oil/oilHeavy.json`
- description：石油加工过程中取得的直馏残渣和裂化残渣的混合物，其分子量大、黏度高
- details：C22＋
- 产出：一级常压蒸馏塔
- 消耗：减压蒸馏塔、锅炉

返回 [石油馏分表格](#石油馏分)

### 柴油

- 内部名 `oilDiesel`
- 物性：温度 0.5 · 粘度 0.8 · 热容 0.1 · 易燃性 1.5 · 爆炸性 1.8 · 气体 否
- JSON：`assets/content/liquids/Oil/oilDiesel.json`
- description：轻质石油产品，复杂烃类混合物
- details：C10～C22
- 产出：一级常压蒸馏塔、催化裂化塔、加氢裂化塔、焦化加氢塔
- 消耗：柴油发电机组、锅炉

返回 [石油馏分表格](#石油馏分)

### 汽油

- 内部名 `oilGasoline`
- 物性：温度 0.5 · 粘度 0.8 · 热容 0.1 · 易燃性 3.5 · 爆炸性 2.5 · 气体 否
- JSON：`assets/content/liquids/Oil/oilGasoline.json`
- description：是轻质石油馏分经过精制处理后得到的半透明、易挥发、可燃的烃类混合物
- details：高司令
- 产出：二级常压蒸馏塔、催化裂化塔、焦化加氢塔、蒸汽裂解塔
- 消耗：锅炉

返回 [石油馏分表格](#石油馏分)

### 煤油

- 内部名 `oilKerosene`
- 物性：温度 0.5 · 粘度 0.8 · 热容 0.1 · 易燃性 2.5 · 爆炸性 3.7 · 气体 否
- JSON：`assets/content/liquids/Oil/oilKerosene.json`
- description：原油产品的一类，其主要构成是一个范围内的碳氢化合物，平均组成为C12H23.5，摩尔质量为167.5
- details：这里特指航空煤油
- 产出：二级常压蒸馏塔、加氢裂化塔
- 消耗：燃气轮机、赛普罗三角发射台、锅炉

返回 [石油馏分表格](#石油馏分)

### 常压混合气

- 内部名 `oilMixedGas`
- 物性：温度 0.8 · 粘度 0.1 · 热容 0.1 · 易燃性 5.2 · 爆炸性 7.8 · 气体 是
- JSON：`assets/content/liquids/Oil/oilMixedGas.json`
- description：经过一级常压分馏后的气体
- details：易燃易爆
- 产出：一级常压蒸馏塔
- 消耗：二级常压蒸馏塔

返回 [石油馏分表格](#石油馏分)

### 石油气

- 内部名 `oilPetroleumGas`
- 物性：温度 0.6 · 粘度 0.1 · 热容 0.1 · 易燃性 5 · 爆炸性 2.5 · 气体 是
- JSON：`assets/content/liquids/Oil/oilPetroleumGas.json`
- description：来自石油系统的碳一到碳四烃类的混合气
- details：注意用火安全
- 产出：二级常压蒸馏塔、催化裂化塔
- 消耗：—

返回 [石油馏分表格](#石油馏分)

### 减压瓦斯油

- 内部名 `oilVGO`
- 物性：温度 0.5 · 粘度 0.8 · 热容 0.1 · 易燃性 3.2 · 爆炸性 1.2 · 气体 否
- JSON：`assets/content/liquids/Oil/oilVGO.json`
- description：是催化裂化、加氢裂化生产轻质燃料油和轻烯烃的主要原料
- details：轻的
- 产出：减压蒸馏塔
- 消耗：催化裂化塔、加氢裂化塔

返回 [石油馏分表格](#石油馏分)

### 减压渣油

- 内部名 `oilVacuumResidue`
- 物性：温度 0.5 · 粘度 0.8 · 热容 0.1 · 易燃性 2.1 · 爆炸性 1.2 · 气体 否
- JSON：`assets/content/liquids/Oil/oilVacuumResidue.json`
- description：用于生产沥青、焦炭、船用燃料油，或作为加氢裂化的原料进一步转化
- details：重的
- 产出：减压蒸馏塔
- 消耗：焦化加氢塔

返回 [石油馏分表格](#石油馏分)

### 石脑油

- 内部名 `oilNaphtha`
- 物性：温度 0.5 · 粘度 0.8 · 热容 0.1 · 易燃性 2.2 · 爆炸性 3.5 · 气体 否
- JSON：`assets/content/liquids/Oil/oilNaphtha.json`
- description：减压瓦斯油经加氢裂化后的产物，可用于生产芳香烃
- details：大脑榨油
- 产出：加氢裂化塔
- 消耗：催化重整塔

返回 [石油馏分表格](#石油馏分)

### 重整生成油

- 内部名 `oilReformate`
- 物性：温度 0.7 · 粘度 0.7 · 热容 0.1 · 易燃性 4.5 · 爆炸性 5.2 · 气体 否
- JSON：`assets/content/liquids/Oil/oilReformate.json`
- description：石脑油经催化重整后的产物，可用于生产芳香烃
- details：注意防火
- 产出：催化重整塔
- 消耗：芳烃联合装置

返回 [石油馏分表格](#石油馏分)

### 芳香烃

- 内部名 `oilArene`
- 物性：温度 0.5 · 粘度 0.75 · 热容 0.1 · 易燃性 2.5 · 爆炸性 3.3 · 气体 否
- JSON：`assets/content/liquids/Oil/oilArene.json`
- description：重整生成油经过芳烃联合装置合成的一类无色液体，多用于制作塑料，橡胶和炸药
- details：加了色素
- 产出：芳烃联合装置
- 消耗：炸药混合器

返回 [石油馏分表格](#石油馏分)

### 蜡油

- 内部名 `oilWax`
- 物性：温度 0.5 · 粘度 0.9 · 热容 0.1 · 易燃性 3.2 · 爆炸性 1.2 · 气体 否
- JSON：`assets/content/liquids/Oil/oilWax.json`
- description：由减压渣油处理而来，多用于生产乙烯
- details：禁止烟火
- 产出：焦化加氢塔
- 消耗：蒸汽裂解塔

返回 [石油馏分表格](#石油馏分)

### 乙烯

- 内部名 `oilEthylene`
- 物性：温度 0.5 · 粘度 0.8 · 热容 0.1 · 易燃性 4 · 爆炸性 6 · 气体 是
- JSON：`assets/content/liquids/Oil/oilEthylene.json`
- description：无色气体，多用于制作塑料
- details：谨防静电
- 产出：蒸汽裂解塔
- 消耗：管式反应器

返回 [石油馏分表格](#石油馏分)

---

返回 [内容索引](Content-Index)
