---
标题: dsh-ui 静态检查按问题行修复再复跑，交互和宿主验收分开记录
类型: 好做法
分类: 看效果与排错
状态: 有效
宿主版本: 与版本无关
最近核对: 2026-12-12
来源: dsh-ui 2.5.0 检查报告与接入示例
---

## 什么情况下会遇到

创造模式刚写完界面或修完一个问题，想知道它是否真的能用。只看模型说完成，无法判断检查跑过哪些文件、有没有点过按钮。

## 该怎么做

1. 在可用时由 Agent 调用 `finder_creator_ui`，如 `{"action":"check","pluginDirectory":"reader"}`。目录相对工作区，根目录用 `.`。绑定后，记录 skeleton、feature、verify 阶段会复查该目录。未提供工具时可在已有 2.5.0 的环境运行 `npx --no-install dsh-ui check ./reader`。
2. 看实际扫描文件数、问题总数、规则、相对文件和行号。按提示修复，保持原目录复跑。没有界面源码、环境不可用或未运行，都记为未验证。单文件提示不能当工程通过。静态报告里的 `interaction: not-tested` 表示还没有操作界面。
3. 操作验收另记。试一次窄分屏、明暗切换、键盘和失败恢复。有已审阅可信的本地 HTML 用例和浏览器环境时，可单独运行 `npx --no-install dsh-ui audit case.json --trust`。保留失败步骤、预期和观察，修复后复跑相同断言。不自动信任外来代码。
4. 最后用目标宿主安装实际包，打开真实入口、完成主要操作并重启核对。只报告亲自验证到的部分。

## 证据

- 公开仓库：[dsh-ui v2.5.0 检查实现](https://github.com/oxmumu3/dsh-ui/blob/v2.5.0/bin/dsh-ui.mjs) 与 [静态和行为报告约定](https://github.com/oxmumu3/dsh-ui/blob/v2.5.0/docs/ECOSYSTEM-INTEGRATION.md)。
- 本人实测：2026-12-12 四个槽位各用 React 和 DOM 构造示例，给样式加入直接色值和缺少圆角保护的圆点，八组均命中两项。改用语义变量并补 corner-shape 后，同目录复跑清零，静态报告仍标明交互未测。
