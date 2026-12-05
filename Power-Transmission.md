# 电力传输

本页记录电力在区块内的传输节点与连接规则。发电设备见 [电力生产](Power-Generation)。

## 强化电力节点

`reinforcedPowerNode`，1×1、血量 350。

| 项 | 数值 |
|---|---|
| 尺寸 / 生命 | 1×1 / 350 |
| 最大连接线数 | **35** |
| 单条线最大长度 | **50** |
| 建造需求 | Cu 20 |
| 科技树父节点 | 原版 `power-node-large` |

## 电网连接

- 节点把发电机、电池与耗电方块连成同一张电网；
- 每条连接线有长度上限，超过 50 格需要增加中继节点；
- 一个节点最多拉 35 条线，适合在密集厂区做主干；
- 电力不足时，多配方工厂会按 `stopUndervoltage` 规则停机或降效，具体见 [多配方工厂机制](Factory-Mechanics)。

相关页面：[运输与物流](Transport-and-Logistics) · [电力生产](Power-Generation) · [多配方工厂机制](Factory-Mechanics)
