# 蓝图库

本页收录可导入 Mindustry 的工厂蓝图。蓝图是一段可复制的字符串，不是图片；在游戏内通过蓝图面板导入后即可落地。

## 收录规范

| 字段 | 说明 |
|---|---|
| 名称 | 蓝图文件名或产线名 |
| 适用阶段 | 需要的区块 / 科技节点 |
| 输入 | 主要原料 |
| 输出 | 主要产物 |
| 占地 | 宽 × 高（能从蓝图读出时填写） |
| 耗电 / 热量 | 稳态功耗或热量需求 |
| 说明 | 布局要点、启动顺序、注意事项 |
| 代码 | 可导入的蓝图串，放在折叠块里 |

## 蓝图索引

| 名称 | 适用阶段 | 输入 | 输出 | 占地 | 耗电 / 热量 | 说明 | 代码 |
|---|---|---|---|---|---|---|---|
| [小破甲产线](#小破甲产线) | 弹药加工厂解锁后 | 铜、碳素钢、水、硫磺 | 小口径破甲弹 | — | — | 含电解池、石油预处理与弹药加工厂 | [跳转](#小破甲产线) |

## 小破甲产线

| 项 | 内容 |
|---|---|
| 名称 | 小破甲产线 |
| 适用阶段 | 弹药加工厂解锁后 |
| 输入 | 铜、碳素钢、水、硫磺（按蓝图内标注） |
| 输出 | 小口径破甲弹 |
| 占地 | —（文件未标注宽高） |
| 耗电 / 热量 | —（以落地后面板为准） |
| 说明 | 蓝图内标注“先输入油，后输入水”；含电解池、石油预处理与弹药加工厂，启动时先补油路再通水 |

<details>
<summary>蓝图代码</summary>

```
bXNjaAF4nG1TS28cRRCu2dn3w7O7Dg55AIpA3Cw4otzsjYFIxFgO5II4jGc7dpOe6aVnJrEV5YQic8KBcOQQEkUcEFIUfMEH+DOYxT8AgmyToaprMztEsTX7dXdV11f1VTX0YbYMzUBHiYiSS/4IOjffPn8zDow/Ov/OrVtQVf6aUDGUPvkUypEfCvD2H+2M7+2Ov338+94P473foDUU6C9HidQRwFloBXo0Emb+hq8UnEqM9KN1JeaFEkFitNpKZDAQaKqFIo79dQGdUapiMY9JDFOZwBv5FS3VFT9I0/CCjBOplE8UA63SMILTudflgQ7X0phsVzCiUPBabjNCRle1CcRwoKPrYkubRaESeL1IMfAT32a1KtA1lNH6R/qGMPBq0en9raHRqEpwLbe3ZBTISBg/0aZQ5+WFtVgbqwb7vVmMs2B0iGUEHM83a1RQOFJiE84V/ZasWjK4IGJfJcTpR9fgraLLipGhb7YWklDHow1BzgWZmHuqRJwYEa0nGyISw4uJCBeNHKL2517o8IH8PJXDicsructStOFHwTPzqk4TpJhqOUiXCj1GNWWEia9orQo0F2nSYnlVPgszMBqbZuDklGZzpHQsr4tLchMNZ3LDat7NjyOl/SEap2OwnPdxsOGHa2g7+4IxWCFZlvVQwFxuXUyVEsm7foCN3AJP2bTmP0ujwI70tLXLz7d2Ks3yh5tyaIVfUX6UvGd0OoLZQnJakTY4KQAxTP8chhKDy1BmqJDZgRqUyNwoO9D489e7+7cf/vFo1zo02a/F0GboMMwweAxdhh5DP2d2EcoMFXDLuPAoF4dcSrRC0jaTjr//cfxgj9zonH4a4BA0uQC8UbUFODUMWQe3jtAiGpcJbVVVhAo4DYQqH/YnpTJY3qrlncuLbdJqe2/8xU8H2zvIh4qA20KOGlVdJQE6uPOIvkohXLKAM4PQrE3lxa1lq7MydTRmWbaN3w4qVKc4dNqm038nV+p8pcGaNjieMxG8wdo3OO2mTXvSo4O736HcLaLuo6VMt5tM+BC/O7Z9VjMK4fQR0GfW1gMncFevEDmZG6RXi8K7CBjSw59Cki/hpS4PQj8fhC4CBpxDqNdPZBlJhnm72dPs2N6k1lWglB3i7jA7RMsR4j9cdHYMNVy7+F/PnuD5X+j1hM6yp9DN/kadsHpK4QF+X9utre14MsdtypNyaIM1dmr5yNN2xm7R/8jm288H9yTKVGJ5X8aTBmk9g4sS2a1cNNjOKYyCOp1GQJczCF1ukG2EZxvhTeb2/s/j3XsH39y3w92iGfGYsMvZdDG5PHM67ReeSo96XUUo8c5lKDNUqNQe2vGF9qD2/Avt8aT1KEcPwSp0BPxecDjoce3f/nJy5fEv1rfNMTscc8b63Pnq/2E9Dttl6DFg2v8BojP4HA==
```

</details>

其余蓝图待后续提供 `.msch` 或蓝图串后补充。

相关页面：[加工与产业](Processing-and-Industry) · [弹药加工与液体装罐](Blocks-Ammo-and-Filling)
