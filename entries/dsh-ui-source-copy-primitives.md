---
标题: 做带界面的插件时，优先从 dsh-ui 按需拷贝带插件前缀的原语和令牌映射，少从零手写样式
类型: 好做法
分类: 界面与体验
状态: 有效
宿主版本: 0.2.3-alpha.2
最近核对: 2026-12-10
来源: 「顺带私教」0.2.5 与「AI 分身工作台」0.6.7 真机迁移验证
---

## 什么情况下会遇到

准备给 DSH 插件写主面板、右侧栏检查器、settings 设置行或对话尾部动作卡片，不想踩私有宿主包崩溃、深色模式发白、右侧分屏被 `@media` 挤坏以及圆角变形等坑。

## 该怎么做

1. 进创造模式前贴这句让模型先看速查规范：先读 `https://raw.githubusercontent.com/oxmumu3/dsh-ui/main/QUICK-UI.md`（约 8 KB），只使用里面映射好的 `--dsw-alias-*` 令牌与宿主共享 `React`，不打包第二份框架。
2. 自己动手开发或用 CLI 时，只把需要的原语源码和令牌映射表拷进自己的插件目录，并改写成自己插件的类名前缀，保持零外部运行时依赖：

```bash
npx github:oxmumu3/dsh-ui init --prefix myp --flavor react
npx github:oxmumu3/dsh-ui add panel-shell topbar button list-row dialog --prefix myp
npx github:oxmumu3/dsh-ui check ./my-plugin
```

3. 打包前跑一遍 `dsh-ui check`，核对没有私包 `require`、没有规则内裸写色值、没有窗口 `@media` 宽查询、且圆形控件带 `corner-shape: round;`。

## 证据

- 公开仓库：`oxmumu3/dsh-ui` v1.0.0（MIT）提供了覆盖 20 个工作台与 AI 原语的双端（Host React `require('react')` 与零依赖 DOM）拷贝源码、4 套 DSH 槽位模板以及与宿主 `design-platform.css` 对齐的 `--dsw-alias-*` 映射表。
- 本人实测：2026-12-10 按其中检查清单整改 `@oxmumu3/dsh-incidental-learn` 0.2.5（10 项清零，16 项单测通过）与 `@oxmumu3/dsh-agent-twin` 0.6.7（补齐 `body[data-ds-dark-theme]`、清除裸色、`@container` 分屏与圆角保护，30 项清零，18 项单测通过）。

## 备注

配合 `no-host-ui-packages.md` 与 `theme-tokens-only.md` 一起看，定位边界：本库只提供可拷贝进插件源码的原生原语和自检脚手架，不作为需要外网加载的运行期依赖。
