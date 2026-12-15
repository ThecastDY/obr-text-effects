# NOTICE — 署名与许可说明

「文字演出」是独立的第三方 Owlbear Rodeo 扩展（下称“本项目”），其“文字演出”功能提取并修改自 **FullPeople/obr-suite**（Full Suite，下称“上游项目”）。

本文件说明上游署名、本项目所作修改、字体来源与相关许可。它是项目署名与许可说明，不构成法律意见。核对日期：2026-12-15。

## 1. 上游项目与版权

- **上游项目**：FullPeople/obr-suite（Full Suite）
- **仓库地址**：<https://github.com/FullPeople/obr-suite>
- **使用的分支与基线**：`dev` 分支，提交 `6293e3f52dfc576fa3c259cce1fd922dc43e9342`（2026-10-21）
- **文字演出模块最后修改提交**：`6c22286c69a50fa91398ff7ea90b73d4836a22a6`（2026-10-16）
- **上游版权声明**：**Copyright (c) 2026 FullPeople**
- **上游许可证**：GNU General Public License v3.0（GPL-3.0）
- **提取范围**：上游 `src/modules/textEffects/`、`text-effect-control.html`、`text-effect-display.html`、`public/fonts/text-effects/`，以及独立运行所需的辅助代码；具体差异以本项目源码与上游上述提交为准。

上游 README 的许可要求（原文要点）：

- 源码以 GPL-3.0 发布，分发时须附带源码；
- 衍生作品须保持 GPL-3.0；
- 原始版权声明 `Copyright (c) 2026 FullPeople` 须保留；
- 上游仓库中其他独立项目/资源（如 DND-card-web、Lucide 图标等）保留各自许可，不混为一谈。

本次提取**不包含**上游的 `bubbles` 模块、DND-card-web、`src/icons.ts` 或 `extensions/` 目录中的内容；本扩展的 `icon.svg` 为独立绘制，未复用上游图标素材。

## 2. 本项目许可

- 本项目对上游代码的修改、新增源码及文档整体按 **GPL-3.0** 发布，全文见 [LICENSE](LICENSE)。按上游声明保守处理为仅 GPL-3.0（`GPL-3.0-only`）。
- 在遵守 GPL-3.0 的前提下，你可以自由使用、修改、再分发本项目，包括商业用途；**不需要**向本项目维护者申请额外授权。
- 再分发本项目（包括修改版或构建产物）时，请保留版权与许可声明、附上完整许可文本，并按 GPL-3.0 提供修改后的对应源码；衍生作品须以相同许可发布。
- 不得附加 GPL-3.0 之外的额外使用限制（例如禁止商业使用、禁止再分发、额外付费许可等）。
- 上游版权声明与许可声明均予保留；本项目修改/新增部分由本项目的维护者贡献。

## 3. 本项目做了哪些修改

修改日期：**2026-12-15**。主要修改如下（以本项目源码与上游基线的实际差异为准）：

1. 把上游的“文字演出”模块提取为独立的 Owlbear Rodeo 扩展，拥有自己的名称、图标、扩展入口和 `manifest.json`。
2. 使用独立的 `com.obr-text-effects/*` 命名空间（工具、弹窗、广播、场景元数据、本地存储），可与旧版或新版 Full Suite 安装在同一房间而互不读写对方数据。
3. 移除对 Full Suite 工作台、`asset-base`、`native-canvas`、`transitions` 等模块的依赖，改为独立运行所需的实现。
4. 新增两个入口：左侧工具栏「文字演出」图标与左上角扩展按钮；编辑器可从两者打开。
5. 调整播放与停止体验：显示页自带透明画布策略；DM / 本地预览者可点画面内「结束演出」或按 `Esc` 提前结束；房间播放时玩家端不拦截画布，且玩家不能打断整场演出。
6. 新增字素切分回退、启动重试、场景关闭兜底与关闭幂等，以及编辑器在画面内停止后的按钮状态同步。
7. 新增独立的构建、测试、打包与部署脚本，以及面向用户的 README、本文件、第三方声明与字体许可记录。
8. 优化入口与窗口体验：新增「快速播放」小面板；编辑器默认紧凑尺寸，可切换紧凑/放大与居中/靠左/靠右位置；修复打开编辑器时左上角按钮可能卡在「正在打开…」的问题。
9. 统一了若干文案与界面细节（如关闭按钮、提示语），并补齐了自动化回归测试。

未修改上游的渲染效果集合与内容：仍提供 23 种入场、18 种退场、8 种停留、7 种正文展开、10 种装饰、7 种背景，以及「默认演出」「片尾贡献名单」两个内置预设。

## 4. 源代码

本项目的修改后完整源码可在以下位置获取：

- 本项目的公开仓库：<https://github.com/ThecastDY/obr-text-effects>
- 发布物中随附的源码归档：`obr-text-effects-1.0.1-source.zip`

源码包含构建和运行本项目所需的源码、构建脚本、`package.json`、锁文件与许可文件；无需包含 `node_modules` 即可按 `pnpm install && pnpm build` 重新构建。仅提供上游仓库地址不能替代本项目修改后的源码。

## 5. 内嵌字体：Noto Serif SC 与 Cinzel（SIL OFL 1.1）

本扩展内嵌两款字体子集（共 20,640 字节），以 base64 data URI 形式位于 `src/modules/textEffects/fonts.css`；运行时不访问外部字体服务。来源记录与校验值位于 `public/fonts/text-effects/sources.json`（发布物中为 `fonts/text-effects/`），许可全文位于同目录。

| 项目 | Noto Serif SC 子集 | Cinzel 子集 |
| --- | --- | --- |
| CSS 字体族 | `Full Text Serif`（weight 800） | `Full Text Roman`（weight 700） |
| 字体内部名称 | Noto Serif SC ExtraBold | Cinzel Bold |
| 子集字节数 | 2,784 字节 | 17,856 字节 |
| SHA-256 | `778eae5dc398ac73f22ebb8935a5c8dc13338d6db5c547e7bdfcf11b3110fbca` | `1285e8f7680522e3f30c36c567e262a99b1bacb3da71e2084aba70d1a3abe505` |
| 来源 | Google Fonts 子集（示例文字“战斗开始”） | Google Fonts 子集（ASCII 字母、数字与部分标点） |
| 版权信息 | OFL 文本：`Copyright 2012 Google Inc. All Rights Reserved.`；字体内部版权字段：`(c) 2017-2024 Adobe` | `Copyright 2020 The Cinzel Project Authors` |
| 许可 | SIL Open Font License 1.1；`noto-serif-sc-OFL.txt` | SIL Open Font License 1.1；`cinzel-OFL.txt` |

说明：

- 两款字体均为子集，按 **SIL OFL 1.1** 分发；字体本身不随本项目改为 GPL-3.0。OFL 全文与 copyright 行随发布物保留在 `fonts/text-effects/`。
- 随附的 Noto Serif SC OFL 文本与字体内部版权字段存在两条版权信息（Google / Adobe），本项目均予保留，未作删改。
- CSS 名称 `Full Text Serif` / `Full Text Roman` 仅为本项目对子集字体的别名，**不代表** Noto、Cinzel、Google 或 Adobe 的官方版本、赞助或背书。
- 若你重新子集化、转换或替换这些字体，请同步更新 `sources.json` 中的字节数与 SHA-256，并保留对应的 OFL 文本与版权声明。

## 6. 第三方组件与参考

- **运行时依赖**：`@owlbear-rodeo/sdk` 3.1.0（MIT）及其传递依赖 `events` 3.3.0、`immer` 10.2.0、`uuid` 9.0.1（MIT）、`js-base64` 3.9.10（BSD-3-Clause）。这些组件保留各自许可，完整版权与许可文本见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。
- **图标**：`icon.svg` 为独立绘制；未使用 Lucide、Feather 或上游图标素材。
- **效果分类参考**：上游说明其效果分类参考了 [文字画像 APNG メーカー v1.12](https://kumachansteps.github.io/trpg-web-tools/tools/text-apng-maker/)，但使用独立 DOM、CSS 与时钟公式重写，未复制其渲染器、编码器、字体或其他素材。本项目沿用该实现，不包含参考站点的代码或素材；此处仅作致谢。
- **不在范围内**：`bubbles` 模块（衍生自 Seamus Finlayson 的 Stat Bubbles for D&D，GPL-3.0）、DND-card-web、flaticon/Freepik 骰子图标与音效、`extensions/workbench-dice3d` 的 Cinzel-Variable.ttf 等，均不在本次提取范围内。

## 7. 非官方声明

本项目是独立的第三方扩展，与 FullPeople、Full Suite / obr-suite 上游项目、Owlbear Rodeo、Google、Adobe、The Cinzel Project Authors 均无隶属、合作、赞助或背书关系。`Full Suite`、`FullPeople`、`Owlbear Rodeo`、`Noto`、`Cinzel` 等名称仅用于说明来源、兼容性或致谢，相关商标归各自权利人所有。

## 8. 无担保声明

本项目按 GPL-3.0 第 15、16 条以“原样”提供，不附带任何明示或默示的担保，包括但不限于适销性、特定用途适用性与不侵权担保；完整免责与责任限制条款见 [LICENSE](LICENSE)。字体按 OFL 1.1 的 “AS IS” 条款提供。使用本项目产生的风险由使用者自行承担。

## 9. 相关文件

| 文件 | 作用 |
| --- | --- |
| [LICENSE](LICENSE) | GPL-3.0 全文 |
| [NOTICE.md](NOTICE.md) | 本文件：上游署名、修改说明、字体与第三方声明 |
| [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) | 运行时依赖的版权与许可文本 |
| [README.md](README.md) | 安装与使用说明 |
| `fonts/text-effects/*-OFL.txt` | 内嵌字体的 OFL 1.1 全文与来源记录 |
