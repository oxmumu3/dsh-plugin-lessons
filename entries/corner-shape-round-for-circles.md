---
标题: 做圆形图标、状态点或胶囊开关时加上 corner-shape: round，否则 0.2.3+ 宿主会改成圆角八边形
类型: 踩过的坑
分类: 界面与体验
状态: 有效
宿主版本: 0.2.3-alpha.2
最近核对: 2026-12-10
来源: 构建 dsh-ui 开源组件库并迁移实测「顺带私教」与「AI 分身工作台」时发现
---

## 什么情况下会遇到

在界面 CSS 里写了 `border-radius: 50%` 或 `border-radius: 999px` 的圆形状态灯、圆形按钮或胶囊开关，在浏览器静态原型里是正圆或平滑胶囊，装进 DeepSeek Harness 0.2.3+ 桌面端后边缘发方、变成超椭圆圆角八边形。

## 该怎么做

在所有需要保持正圆或标准胶囊外观的规则里，显式加上一行 `corner-shape: round;`（放在 `border-radius` 后面）：

```css
.my-plugin-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  corner-shape: round;
}
```

如果使用了 `@oxmumu3/dsh-ui` 的 `dsh-ui check` 自检命令，会在打包前自动扫出所有漏写 `corner-shape: round;` 的正圆/胶囊规则。

## 证据

- 宿主代码：宿主 `@deepseek-ai/dsh-client-ui-theme` 的 `src/styles/corner-shape.css` 在 `@supports (corner-shape: superellipse(1.5))` 内对 `*, *::before, *::after` 全局应用 `corner-shape: superellipse(1.5)`，并注释说明无上限圆角（`50%`、`100%`、`999px`）必须由组件自带样式声明 `corner-shape: round` 才能不被拉成超椭圆。
- 本人实测：2026-12-10 对 `@oxmumu3/dsh-incidental-learn` 0.2.5 与 `@oxmumu3/dsh-agent-twin` 0.6.7 执行 `dsh-ui check` 时共定位到 21 处缺失该声明的圆形/胶囊样式，补齐 `corner-shape: round;` 后在 Chromium（开启 `superellipse(1.5)`）实测正圆恢复、静态扫描清零。
