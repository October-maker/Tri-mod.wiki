# 开发与构建

面向想改这个模组的人。前提：会一点 Java，能装 JDK 17。

## 仓库结构

```
Tri-mod/
├── mod.hjson                 模组元数据（名称、作者、入口类、版本、最低游戏版本）
├── build.gradle              构建脚本（Mindustry v160.7、jabel、TMI compileOnly）
├── gradle.properties         javac 的 --add-exports 参数（jabel 需要）
├── src/triangle/
│   ├── triangle.java         主入口（Mod 子类）
│   ├── content/              内容注册表：Items / Liquids / Factory / OilFactory / Core /
│   │                         Status / Turret / Weather / Units / ExSerBlocks / SerTriTechTree
│   ├── black/                自定义逻辑：多配方工厂、装甲反应弹药、CIWS、邮件、特殊模式、UI
│   └── tmi/                  TooManyItems 配方入口适配
├── assets/
│   ├── content/              内容 JSON（items / liquids / blocks / units / sectors / status）
│   ├── bundles/              中英文案（键名一一对应）
│   ├── sprites/              贴图（按内容类型分目录）
│   ├── maps/                 地图
│   └── scripts/              脚本目录（hasScripts: true）
└── tmail/                    Tmail 远端资讯数据（manifest.json + letters/）
```

## mod.hjson

| 字段 | 值 |
|---|---|
| `displayName` | triangle-mod |
| `name` | triangle |
| `author` | October |
| `main` | triangle.triangle |
| `version` | 0.2.2.6 |
| `minGameVersion` | 160 |
| `java` | true |
| `hasScripts` | true |
| `repo` | October-maker/Tri-mod |

## 加载顺序

`triangle.loadContent()` 的调用顺序就是内容依赖顺序：

```
1. 向 ClassMap 注册自定义类型
   （ArmorReactiveBulletType / HeshBulletType / TriArmorTurret / TriCIWS / PIBulletType）
2. TriItems.load()        物品
3. TriLiquids.load()      液体
4. TriFactory.load()      化工/冶金方块
5. TriCore.load()         核心
6. TriStatus.load()       状态效果
7. TriTurret.load()       炮塔
8. TriWeather.load()      天气
9. TriUnits.load()        单位
10. ExSerBlocks.load()    修改原版方块（必须在原版 init() 之前）
11. SerTriTechTree.load() 挂科技树（延迟到 ContentInitEvent）
12. TriInbox.registerDefaults() / TriModInfo.init()
13. 视距缩放（minZoom 0.3 / maxZoom 20）
```

构造函数 `triangle()` 只做事件监听与 UI 入口注册（欢迎页、设置页、邮件按钮、特殊模式入口），涉及游戏 UI 的操作延迟到运行期并带空保护。

### 关键时序

| 时机 | 为什么 |
|---|---|
| `loadContent()` 内改原版方块 | 此时原版已创建、尚未 `init()`，改动会被 `init()` 吸收（消耗过滤、`placeOverlapRange` 等） |
| 延迟到 `ContentInitEvent` 挂科技树 | 此时 JSON 内容、由 `research` 生成的节点与整棵科技树都已加载，父节点一定找得到 |
| 堆叠研究节点再延后一轮 | `addNodeLater` 排队，等 `ContentInitEvent` 末尾统一 flush，避免节点消失 |
| 自定义子弹手动 `load()` | 未注册进 `ContentLoader` 的子弹不会自动 load，图集建好后需在 `ContentInitEvent` 里补 |

## 内容怎么定义

### JSON 优先

- 路径：`assets/content/<类型>/<内容名>.json`；
- 文件名即内容名，不需要写模组前缀（模组内容的实际内部名是 `triangle-<name>`）；
- JSON 内可用注释与尾逗号（Mindustry 的读取器容忍），但结构仍须正确。

### 文案键名

```
<类型>.<模组名>-<内容名>.<字段>
```

例：

```
item.triangle-Ti.name
block.triangle-solubilize.description
status.triangle-AcidAttack.name
sector.triangle-SiliconValley.description
```

英文与中文各一份，`bundle.properties` / `bundle_zh_CN.properties` 的键必须完全对应。

### 贴图

- 路径：`assets/sprites/<类型>/<内容名>.png`（如 `assets/sprites/item/Ti.png`）；
- 自定义子弹贴图可用 `sprite` 字段指定（如 `triangle-205HEAT`）；
- 图集键是**文件名去掉扩展名**，`ui/` 等子目录会被拍平。

### 自定义类型

需要 Java 行为的内容，在 `ClassMap.classes.put("类型名", 类.class)` 注册后，即可在 JSON 里写 `"type": "类型名"` 由引擎按类名无参实例化。这是本模组「JSON 定义 + Java 实现」的核心桥。

## 构建

```bash
# 只编译，最快验证语法
./gradlew compileJava        # Windows: gradlew.bat compileJava

# 打桌面版 jar → build/libs/<项目名>Desktop.jar
./gradlew jar

# 打桌面 + Android 合并 jar（需要 Android SDK 与 d8 在 PATH 中）
./gradlew deploy
```

构建要点：

| 项 | 说明 |
|---|---|
| 游戏依赖 | `com.github.Anuken.Arc:arc-core:v160.7`、`com.github.Anuken.Mindustry:core:v160.7`（均为 `compileOnly`） |
| 注解处理 | `com.github.Anuken:jabel` |
| 源码/目标 | Java 17（`sourceCompatibility` 17、`--release 17`） |
| 编码 | 强制 UTF-8（源码含中文注释；中文 Windows 下不指定会退回 GBK 而报错） |
| 第三方 | TooManyItems 3.3（`compileOnly`，不随模组打包；覆盖其 JVM 版本属性以解除变体解析限制） |
| Android | `jarAndroid` 通过 `d8` 反糖化，`min-api 14`，需要 `ANDROID_HOME`/`ANDROID_SDK_ROOT` |

jar 中会一并打入 `mod.hjson`、各许可证与第三方声明、以及整个 `assets/`。

## 改代码时的几条经验

- **改了 `assets/` 不需要重编译 Java**，重新 `gradlew jar` 打包即可生效；
- **新增内容时三件套齐活**：JSON 定义 + 中英 bundle + 贴图，缺一就会出现「显示名是键名」或「方块透明」；
- **不要用 `ammo()` 往原版炮塔追加弹种**，它会替换整张表；用 `ammoTypes.put()`；
- **给原版炮塔加自定义子弹时**，若要详情页显示正确伤害，用带参构造让 `damage` 与 `baseDamage` 对齐；
- **静态表不要持有建筑实例**（堆叠工厂的快照刻意只是纯数据），否则整栋建筑与电网节点都无法回收。

## 贡献与许可

- 代码 MIT、素材 CC BY 4.0；
- 第三方素材的署名与授权见 `THIRD_PARTY_NOTICES.zh-CN.md`；
- **贴图只接受人类绘制**：素材生产链中不包含 AI 生成、AI 辅助绘制或 AI 图像处理；
- AI 辅助生成的代码需经维护者审核、修改、验证后方可纳入；
- 提交前请至少跑通 `gradlew compileJava`，进游戏验证一遍改动。
