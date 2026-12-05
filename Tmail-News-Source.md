# Tmail 资讯远端来源

资讯是**从 GitHub 仓库读取的纯数据**，不走游戏内更新：

```
https://raw.githubusercontent.com/October-maker/Tri-mod/main/tmail/manifest.json
```

## 目录格式

```
tmail/
  manifest.json
  letters/
    <letter-id>/
      zh_CN.json
      en.json
```

`manifest.json`：

```json
{
  "schema": 1,
  "version": "1.0.0",
  "letters": [
    { "id": "info_about", "path": "letters/info_about" }
  ]
}
```

- `id`：邮件稳定标识，最终邮件键为 `modinfo-<id>`；**改 id 等于新邮件**，旧已读状态不继承；
- `path`：相对 `tmail/` 的路径；
- `letters` 的数组顺序就是资讯页的显示顺序。

## 语言文件

按 locale 依次查找：`<完整 locale>.json`（如 `zh_CN.json`）→ 短码（如 `zh.json`）→ `en.json`。三个都不存在则跳过该封，不影响其它资讯。

字段：

| 字段 | 说明 |
|---|---|
| `sender` | 发件人 |
| `subject` | 主题 |
| `body` | 正文，`\n` 换行 |

文件须为合法 UTF-8。

## 刷新行为

| 场景 | 行为 |
|---|---|
| 打开资讯页且距上次刷新 > 5 分钟 | 自动请求最新 |
| 点击「获取最新资讯」 | 强制刷新 |
| 部分信件加载失败 | **整体放弃本次刷新**，保留旧内容 |
| 请求失败 | 保留现有资讯并提示失败，不清空 |

## 本地缓存

成功的资讯按语言缓存在：

```
<Mindustry 数据目录>/tmail/tmail-modinfo-cache-<locale>.json
```

例如 `tmail-modinfo-cache-zh_CN.json`。切换语言后，下次打开资讯页会重新请求对应语言。

## 内置兜底

远端文件未生效或网络不可用时，游戏仍显示内置的「关于 TMail」资讯（发件人 October-maker），避免资讯页空着。

相关页面：[Tmail](Tmail) · [邮件系统](Tmail-Mail-System) · [安装与常见问题](Installation-and-FAQ)
