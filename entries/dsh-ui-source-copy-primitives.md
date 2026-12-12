---
标题: 写界面先查槽位，按需接入 dsh-ui 2.5.0 的原语、两份样式和插件前缀
类型: 好做法
分类: 界面与体验
状态: 有效
宿主版本: 与版本无关
最近核对: 2026-12-12
来源: dsh-ui 2.5.0 的公开 npm 包和槽位模板
---

## 什么情况下会遇到

在创造模式里新做或修改带界面的 DSH 插件，想沿用宿主主题和字号。只有后台工具的插件用不到这一步。

## 该怎么做

先用当前宿主的 inspect 核对真实槽位和注册方式。主面板 main 看独立滚动，右栏 sidebar.right.pane.tab 核对分派和 300–480px，行动卡 actionCards 核对授权与回执，设置区 settings.section 核对保存失败和重开读回。遇到其他槽位，按宿主契约选原语。

- 创造会话中如果能看到 `finder_creator_ui`，已有 DSH 清单的新界面可由 Agent 调用 `{"action":"prepare","pluginDirectory":"reader","slot":"sidebar.right.pane.tab","components":["list-row","button"]}`。把 reader 换成实际工作区相对目录。已有界面先用 check，遇到不同内容保留本地修改。
- 没有这个工具时，可在已授权且本地已有 2.5.0 的开发环境用 `npx --no-install dsh-ui add list-row button --dir ./reader --prefix reader --flavor react --dry-run` 预览，核对变更后去掉末尾的 `--dry-run`。纯 DOM 用 dom。缺少依赖或权限时说明缺项。
- 按 `src-ui/index.js` 实际导出调用工厂。在 `window.__ModuleLoader__.load` 工厂内用 `require("react")` 取得共享 React，传给 React 工厂。DOM 工厂直接收参数。把前缀对应的 tokens 和 ui 两份 CSS 都接入构建，挂同前缀的 root 类，保留 MIT 许可。不要打入第二份 React 或导入私有宿主 UI 包。

## 证据

- 公开仓库：[dsh-ui v2.5.0 的源码生成逻辑](https://github.com/oxmumu3/dsh-ui/blob/v2.5.0/bin/source.mjs) 与 [组件、模板和依赖清单](https://github.com/oxmumu3/dsh-ui/blob/v2.5.0/registry.json)。
- 本人实测：2026-12-12 用公开 2.5.0 逐一对照四种槽位的 React 和 DOM 生成结果，八组共 64 个文件与相同参数下的 CLI 结果一致。

## 备注

生成文件后还要把入口和样式接进插件。自检见 [dsh-ui-check-evidence.md](dsh-ui-check-evidence.md)。
