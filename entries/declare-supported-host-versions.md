---
标题: 写清楚支持哪些宿主版本：engines.dsh 存在时宿主仅查它（<0.3.0 会在正式版失效，需写 <0.4.0-0），peer 还要过 npm ci 元组匹配
类型: 踩过的坑
分类: 发版与兼容
状态: 有效
宿主版本: 0.3.0-rc.2
最近核对: 2026-12-14
来源: 社区插件拆解（2026-11-10）
---

## 什么情况下会遇到

插件在自己机器上好好的，换一个宿主版本就「消失」了：没有报错弹窗，列表里像是没装。或者反过来，范围写得太死，宿主一升级插件就不加载。

## 该怎么做

- 在 `package.json` 的 `engines.dsh` 里写明支持的宿主版本范围，README 里写一句在哪些版本上实际测过。
- 从 `0.3.0-rc.2` 起（`dsh-app-boot/src/plugin-compatibility.ts`）：当 `engines.dsh` 存在时，宿主**只检查 `engines.dsh`**（使用 `semver.satisfies(runtime, range, { includePrerelease: true })`）；仅当 `engines.dsh` 缺失时才回退检查 `@deepseek-ai/dsh*` 的 `peerDependencies`。但注意 `npm ci` 仍会校验 `peerDependencies`，范围不满足时在桌面宿主里该插件行会被禁用。
- **警惕 `<0.3.0` 与 `<0.4.0` 预发布陷阱**：在 `includePrerelease: true` 下，`0.3.0-rc.2 < 0.3.0` 返回 `true`，因此写 `<0.3.0` 会在 `0.3.0-rc.2` 暂时通过、但在 `0.3.0` 正式版发布当天立刻失效；区间上限应写 `<0.4.0-0`（或按每个 RC 更新显式 `||` 矩阵）。
- **警惕 `npm ci` 的预发布元组严格匹配规则**：与宿主（`includePrerelease: true`）不同，`npm` 自身校验 `peerDependencies` 时**不开启** `includePrerelease`！因此 `>=0.2.1-rc.2 <0.4.0-0` 面对锁在 `0.2.2-rc.5` 的 `package-lock.json` 会直接 `ERESOLVE` 报错。若 `peerDependencies` 需在 `npm ci` 下匹配多代预发布版本，必须按 `[major, minor, patch]` 元组拆段：`>=0.2.1-rc.2 <0.2.2-0 || >=0.2.2-alpha.0 <0.2.3-0 || >=0.2.3-alpha.0 <0.3.0-0 || >=0.3.0-alpha.0 <0.4.0-0`。
- `0.3.0` SDK 迁移注意点：① `SessionProjectionRegistry` 新增 `static inject = ['sessionData']`（无头单测需先挂载 `PersistedSessionDataService`）；② `cordis_inspect_list` / `cordis_inspect_query` 已合并为 `cordis_inspect`；③ `SystemPrompt` 的 `.volatile()` 配置字段通过 `ctx.plugin(SystemPrompt, ...)` 挂载时由 Cordis 自动包装，切勿传 `{ get: () => '' }`（仅直接 `new SystemPrompt(ctx, rawConfig)` 时才传 `.get` 对象）。
- 插件突然不加载了，先去看宿主启动日志里有没有版本不满足的那一行。

## 证据

- 宿主代码：0.2.2-rc.1 启动时用 `semver.satisfies(宿主版本, 范围, {includePrerelease: true})` 检查插件清单里的要求，`engines.dsh` 在检查之列，不是字符串还会直接报错。
- 公开仓库：DSH-better-sidebar 0.30.1 的 `tests/market-manifest.spec.ts`。测试里的注释记录了这套检查的行为：从 0.1.7-rc.1 起对每个 `@deepseek-ai/dsh*` 的 peer 做上述判断，不满足就禁用整行，只在日志里留一行，把 peer 标成 optional 也不豁免；并说明了 `^` 在 0.x 上不跨小版本。它用这个测试强制所有这类 peer 都写成 `^0.2.2-rc.1`。
- 公开仓库：dsh-media-desk 2.6.2 的 `package.json` 写的是 `"dsh": ">=0.2.1-rc.5 <0.3.0"`，README 里写明已在 0.2.2-rc.1 的桌面版和网页版上测过。
- 公开仓库：dshmarket 1.73.17 的 `src/verify.ts` 把这种情况单列为一种状态：插件的 dsh peer 范围不包含正在运行的宿主版本时，宿主自己的启动检查每次启动都会跳过它，重启也没用。

## 备注

「禁用整行、没有弹窗、optional 不豁免」来自 DSH-better-sidebar 的注释，「每次启动都被跳过」来自 dshmarket 的注释，两个仓库说法一致；宿主代码里只核对到检查本身和 `engines.dsh`。
