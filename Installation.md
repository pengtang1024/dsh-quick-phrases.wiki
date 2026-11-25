# 安装

## 前置条件

- DSH 桌面端或 Web 端 **0.2.2 及以上**（`engines.dsh` 声明 `^0.2.2-rc.3`，市场与 `plugin_manager` 据此判断兼容性）。
- 插件没有运行时依赖，也没有构建步骤。

## 方式 A — npm（推荐）

```bash
dsh plugin --profile <你的 profile> add dsh-quick-phrases
```

装完重启 DSH（或在会话页按 `Ctrl+R`）。包已发布到 npm：[dsh-quick-phrases](https://www.npmjs.com/package/dsh-quick-phrases)。

升级：把 `add` 换成 `update dsh-quick-phrases` 即可。

## 方式 B — 插件市场

在 DSH 里打开 **Plugins → Discover → Index sources**，添加本仓库的索引地址：

```
https://cdn.jsdelivr.net/gh/pengtang1024/dsh-quick-phrases@main/index.json
```

之后在 Discover 里搜索「快捷短语」即可看到本插件与版本，点安装走的就是 `plugin_manager`。

## 方式 C — 本地目录

Plugins → Add plugin → 选择本仓库目录；或让 DSH 里的 agent 执行：

```
plugin_manager install_bundle target=/path/to/dsh-quick-phrases
```

本地目录安装是 `link:` 方式，改完 `client.js` 只需重载页面、不必重装。

> 三种方式装的是同一个 bundle，不要同时装两份：用 npm 或市场装过之后，先把本地 `link:` 那份卸掉再换。

## 装完怎么确认

1. 会话输入框附近应出现一排短语按钮（默认在输入框下方，四条：继续 / 提交 / 推送 / 发版）。
2. 打开 **设置 → 快捷短语**，能看到五项行为设置和短语卡片列表。

若没出现，先重启 DSH 或按 `Ctrl+R` 重载，再检查安装的是否为同一份 bundle。更多排障见 [FAQ](FAQ)。
