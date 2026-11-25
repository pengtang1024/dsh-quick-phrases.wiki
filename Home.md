# dsh-quick-phrases

给 [DeepSeek Harness（DSH）](https://github.com/pengtang1024/deepseek-harness) 的输入框加一排快捷短语按钮：`继续`、`提交`、`推送`、`发版` 这类天天要打的字，点一下就送进输入框或直接发出。按钮上显示的**名称**和真正发出的**内容**分开编辑，所以按钮可以很短，话可以很长。

> Composer decoration for DeepSeek Harness: a row of quick-phrase chips whose captions and sent text are edited separately, plus a management page in Settings.

![短语行](https://raw.githubusercontent.com/pengtang1024/dsh-quick-phrases/main/docs/images/row-dark.png)

> 文档里的截图都是**界面示意图**：由 `test/preview.mjs` 把真实组件套上宿主主题 token 渲染出来，不是真机截屏。实际观感以运行中的界面为准。

## 功能一览

- **一排短语按钮**：显示名称与发送内容分离，默认四条：继续 / 提交 / 推送 / 发版。
- **点按行为可选**：默认「直接发送」——输入框为空时一次点按就发出；输入框里已有文字或附件时，任何模式都改为插到光标处，不覆盖正在写的内容。
- **显示位置可选**：输入框下方（默认）、输入框上方、工具行右侧，切换即时生效。
- **整排三态**：显示整排 / 收成胶囊 / 彻底隐藏。
- **管理入口可换**：文字按钮 / 齿轮图标 / 隐藏入口。
- **单条短语可隐藏**：管理页每张卡片的眼睛开关控制。
- **零依赖**：纯前端一个 `client.js`，不联网、不读写文件、不引入 npm 包，数据只存在本机 `localStorage`。

## 快速开始

前置：DSH 桌面端或 Web 端 **0.2.2 及以上**。

```bash
dsh plugin --profile <你的 profile> add dsh-quick-phrases
```

装完重启 DSH（或会话页按 `Ctrl+R`）。另有插件市场、本地目录两种安装方式，见 [Installation](Installation)。

## 使用入口

- 短语行出现在会话输入框附近（默认在输入框下方）。
- 管理页：**设置 → 快捷短语**。五项行为设置选中即生效，无需重启。
- 行尾「管理」可直接跳到管理页；也可换成齿轮图标或隐藏。

完整用法见 [Usage](Usage)，五项配置见 [Configuration](Configuration)。

## 五项配置速查

| 配置项 | 可选值 | 默认值 |
| --- | --- | --- |
| 显示位置 | 输入框下方 / 输入框上方 / 工具行右侧 | 输入框下方 |
| 点按短语时 | 直接发送 / 填入输入框 | 直接发送 |
| 短语行显示 | 显示整排 / 收成胶囊 / 彻底隐藏 | 显示整排 |
| 管理入口 | 文字按钮 / 齿轮图标 / 隐藏入口 | 文字按钮 |
| 输入框有内容时 | 自动收起 / 保持显示 | 自动收起 |

## 文档导航

- [Installation](Installation) — 三种安装方式与升级、卸载
- [Configuration](Configuration) — 五项配置逐项说明 + localStorage 键
- [Usage](Usage) — 位置、管理页、收起与隐藏、数据与隐私、开发命令
- [FAQ](FAQ) — 常见问题
- [Changelog](Changelog) — 版本变更记录

项目仓库：<https://github.com/pengtang1024/dsh-quick-phrases> · npm：<https://www.npmjs.com/package/dsh-quick-phrases> · 许可证：MIT © 2026 pengtang1024
