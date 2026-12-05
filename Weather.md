# 天气

模组目前注册 **1 种天气**：暴风雪 `sporestorm`。它由 Java 侧的 `TriWeather.load()` 创建（`triangle.loadContent()` 调用），类型为 `ParticleWeather`。

## 总表

| 项 | 值 | 说明                               |
|---|---|----------------------------------|
| 内部名 | `sporestorm` | 即暴风雪                             |
| 类型 | `ParticleWeather` | 粒子天气，不改变地形                       |
| 颜色 / 噪声色 | `FFFFFF` | 白色粒子                             |
| 粒子贴图 | `circle-small` | 小圆点                              |
| 绘制噪声 | `drawNoise = true` | 叠加噪声层                            |
| 地面状态 | `statusGround = true` | 地面单位同样会吃到附加状态                    |
| 风矢量 | `useWindVector = true` | 粒子运动受风向影响                        |
| 粒子尺寸 | 5.5 ~ 8.7 | `sizeMin` / `sizeMax`            |
| 透明度 | 0.5 ~ 0.8 | `minAlpha` / `maxAlpha`          |
| 密度 | 1600 | `density`                        |
| 基准速度 | 10.3 | `baseSpeed`                      |
| 风向速度 | x `-6.2` / y `8.5` | `xspeed` / `yspeed`              |
| 光照 | **-0.15** | `attrs` 中的 `light`               |
| 附加状态 | **冻结** | `StatusEffects.freezing`         |
| 不透明度倍率 | 0.5 | `opacityMultiplier`              |
| 风力 | 8.8 | `force`                          |
| 音效 | `wind`，音量 1.2 | `sound` / `soundVol`             |
| 单次持续 | **10 分钟** | `duration = 10 * Time.toMinutes` |

## 暴风雪 `sporestorm`

- **视觉**：白色小圆粒子在风矢量下斜向飘动，叠加噪声层；粒子尺寸与透明度在上下限之间随机。
- **环境效果**：把光照压暗 0.15，并给范围内的单位附加原版「冻结」状态；`statusGround = true` 表示地面单位也会被附加。

相关页面：[科技与剧情](Tech-and-Story) · [战役与区块](Campaign-and-Sectors) · [特殊模式](Special-Mode) · [状态效果](Status-Effects) · [全站索引](Content-Index)
