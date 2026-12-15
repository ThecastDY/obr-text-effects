# NOTICE — 署名与许可声明

本项目 **obr-text-effects**（下称“本项目”）是独立的第三方 Owlbear Rodeo 扩展，其“文字演出”功能提取并修改自 **FullPeople/obr-suite**（Full Suite，下称“上游项目”）。本文件说明上游署名、修改情况、字体来源与相关许可。

本文件是项目署名与许可说明，不构成法律意见。核对日期：2026-12-15。

## 1. 上游项目与版权

- **上游项目**：FullPeople/obr-suite（Full Suite）
- **仓库地址**：<https://github.com/FullPeople/obr-suite>
- **使用分支与基线**：`dev` 分支，提交 `6293e3f52dfc576fa3c259cce1fd922dc43e9342`（2026-10-21）
- **文字演出模块最后修改提交**：`6c22286c69a50fa91398ff7ea90b73d4836a22a6`（2026-10-16，`fix: keep text effect status offline after delayed scene events`）
- **上游版权声明**：**Copyright (c) 2026 FullPeople**
- **上游许可证**：GNU General Public License v3.0（GPL-3.0），全文见 [LICENSE](LICENSE)
- **提取范围**：上游 `src/modules/textEffects/`、`text-effect-control.html`、`text-effect-display.html`、`public/fonts/text-effects/`，以及独立运行所需的上游辅助代码；具体以本项目源码与上游上述提交的差异为准。

上游 README 中列明的许可要点（`README.zh.md`“许可证”一节）：

- 源码以 GPL-3.0 发布，任何分发都必须附带源码；
- 衍生作品必须保持 GPL-3.0；
- 原始版权声明 `Copyright (c) 2026 FullPeople` 必须保留；
- 上游仓库中的其他独立项目/资源（如 DND-card-web、Lucide 图标等）保留各自许可，不应混为一谈。

上游 `LICENSE` 为标准 GPL-3.0 全文（35,149 字节），本身不含项目版权行；`Copyright (c) 2026 FullPeople` 来自上游 README 的许可说明。本次提取不包含 `bubbles` 模块、DND-card-web、`src/icons.ts`、上游静态页面内联 SVG 或 `extensions/` 目录中的内容；本项目新增的 `icon.svg` 为独立绘制的 SVG，未复用上游图标素材。

## 2. 本项目的许可

- 本项目对上游代码的修改、新增源码及文档整体按 **GPL-3.0** 发布，全文见 [LICENSE](LICENSE)。
- SPDX 许可标识建议使用 `GPL-3.0-only`：上游 README 与 LICENSE 均指向 GPL-3.0，本次核对未发现 “or any later version / 或任何更新版本” 的声明，因此按 GPL-3.0（仅第 3 版）保守处理。
- 本项目不附加 GPL-3.0 之外的额外使用限制（例如禁止商业使用、禁止再分发、额外付费许可、与 GPL-3.0 冲突的 EULA 等）。
- 第三方依赖（`@owlbear-rodeo/sdk` 等）与内嵌字体保留各自许可（见第 5、6 节），不因随本项目分发而改为 GPL-3.0。

## 3. 修改说明（GPL-3.0 第 5(a) 条）

本项目基于上游项目修改而来。修改日期：**2026-12-15**（后续继续修改时请更新本日期）。

主要修改（以本项目源码与上游基线的实际差异为准）：

1. **独立扩展与命名空间**：提取为独立的 `manifest.json` 和 `background.html`，使用全新的 `com.obr-text-effects/` 命名空间（广播频道、场景元数据键、弹窗/popover ID、工具 ID、`localStorage` 键），使本项目可与旧版或新版 Full Suite 安装在同一房间，互不读写对方状态。
2. **去除上游耦合**：移除对 Full Suite `src/asset-base`、`native-canvas`（`-native.html` 透明页改写）、`transitions/protocol`（减少动态偏好）与工作台（RPC、`workbench-connection` 事件、导航）的依赖；新增 `src/asset-base.ts`、`src/modules/textEffects/editor-open.ts`、`prefersReducedMotion.ts`、`graphemes.ts`。
3. **入口**：新增 manifest action（`launcher.html`）与左侧工具栏工具（`com.obr-text-effects/tool`）两种入口；launcher 直接打开大编辑器，不再依赖 background 中转。
4. **显示与停止**：显示页改为自带透明画布策略，不依赖上游 `-native.html`；新增画面内“结束演出”按钮与 `Esc` 停止（仅 DM 或本地预览者可用）；房间播放时玩家端遮罩不拦截画布输入（`disablePointerEvents:true`），DM 端遮罩可交互；显示页补充场景关闭兜底与关闭幂等。
5. **协议增强**：在保留原有 `request/status/play/stop/open` 协议与权限、场景、时序校验的基础上，新增 `com.obr-text-effects/stopped` 本地通知，让编辑器在画面内停止后同步按钮状态；新增 `open` 监听兜底与启动重试。
6. **渲染兼容**：新增 `Intl.Segmenter` 不可用时的字素切分回退，保留字素、分页、23 种入场、18 种退场、8 种停留、7 种正文展开、10 种装饰、7 种背景与片尾名单预设的行为。
7. **工程与文档**：新增 Vite/TypeScript 独立构建配置、部署与源码打包脚本、控制器/渲染器/浏览器回归测试、README、本文件、第三方声明与字体许可；字体来源记录沿用上游 `public/fonts/text-effects/sources.json`。

上游版权声明与许可声明均予保留；本项目整体作为衍生作品按 GPL-3.0 发布。本项目修改/新增部分由 obr-text-effects 维护者贡献。

## 4. 源代码与构建产物

本项目同时交付完整源码与可安装的构建产物。GPL-3.0 第 6 条规定：分发构建产物（目标代码）时，必须同时提供对应的完整源码（Corresponding Source），或按第 6 条规定的其他方式提供。

- 对应源码应当是**修改后的**源码（而非仅上游原版），并包含生成、安装和运行该构建产物所需的源码、构建脚本、`package.json` 与锁文件、内嵌字体源（`src/modules/textEffects/fonts.css`）以及许可与署名文件；通常无需包含 `node_modules`，但应提供锁文件使依赖可按相同版本重新安装。
- 若通过公开静态托管发布构建产物，请在发布页、README 与本文件中明确标明可公开获取对应源码的位置，并使源码获取方式与构建产物获取方式同样便捷、免费（GPL-3.0 第 6(d) 条）。仅提供上游仓库地址不能替代本项目修改后的源码。
- 本发布包同时附带对应源码：`obr-text-effects-1.0.0-source.zip`（与本项目源码树同版本）与 `dist/` 构建产物；`README.md` 的“部署”章节说明如何在同一发布位置提供源码。
- 如将 `source/` 与 `dist/` 放在同一发布包内一并交付，应确保 `dist/` 中同样带有 `LICENSE`、`NOTICE.md`、`THIRD-PARTY-NOTICES.md` 与字体 OFL 文本（本项目构建脚本会自动复制）。
- 仅私下使用、不向他人分发构建产物时，GPL-3.0 的分发义务通常不触发；但公开托管、向玩家提供安装地址或分发构建产物时，应按分发处理。
- `.map` 源码映射文件不替代 Corresponding Source；构建产物被压缩、拼接或去注释后，仍需提供完整源码。

源码获取：与本发布包同版本的 `obr-text-effects-1.0.0-source.zip` 随附；若本项目后续公开托管，请在同一发布页提供该源码包（或公开源码仓库地址），并在此处补充 URL。

## 5. 内嵌字体：Noto Serif SC 与 Cinzel（SIL OFL 1.1）

本项目内嵌两款字体子集（共 20,640 字节），以 base64 data URI 形式位于 `src/modules/textEffects/fonts.css`；运行时不会访问外部字体服务。来源记录与校验值位于 `public/fonts/text-effects/sources.json`，许可全文位于同目录。

| 项目 | Noto Serif SC 子集 | Cinzel 子集 |
| --- | --- | --- |
| CSS 字体族 | `Full Text Serif`（weight 800） | `Full Text Roman`（weight 700） |
| 字体内部名称 | Noto Serif SC ExtraBold（Version 2.003-H1） | Cinzel Bold（Version 2.000） |
| 子集字节数 | 2,784 字节 | 17,856 字节 |
| SHA-256 | `778eae5dc398ac73f22ebb8935a5c8dc13338d6db5c547e7bdfcf11b3110fbca` | `1285e8f7680522e3f30c36c567e262a99b1bacb3da71e2084aba70d1a3abe505` |
| 来源 | Google Fonts CSS API 子集（示例文字“战斗开始”），见 `sources.json` | Google Fonts CSS API 子集（ASCII 字母、数字与部分标点），见 `sources.json` |
| 字体内部版权字段 | `(c) 2017-2024 Adobe (http://www.adobe.com/).` | `Copyright 2020 The Cinzel Project Authors (https://github.com/NDISCOVER/Cinzel)` |
| OFL 文件版权行 | `Copyright 2012 Google Inc. All Rights Reserved.` | `Copyright 2020 The Cinzel Project Authors (https://github.com/NDISCOVER/Cinzel)` |
| 许可 | SIL Open Font License 1.1；`public/fonts/text-effects/noto-serif-sc-OFL.txt` | SIL Open Font License 1.1；`public/fonts/text-effects/cinzel-OFL.txt` |

说明：

1. **校验结果**：本次核对（2026-12-15）解码 `fonts.css` 中的两段 base64，字节数与 SHA-256 均与 `sources.json` 完全一致；`public/fonts/text-effects/` 中的两份 OFL 文本与 Google Fonts 仓库 `ofl/notoserifsc/OFL.txt`、`ofl/cinzel/OFL.txt` 当前内容一致。`sources.json` 中的 `fontSource` 是 Google Fonts 动态子集链接，不保证长期有效，仅作来源记录。
2. **Noto Serif SC 的两条版权信息**：随附 OFL 文本写的是 “Copyright 2012 Google Inc. All Rights Reserved.”，而嵌入字体内部 name 表写的是 “(c) 2017-2024 Adobe (http://www.adobe.com/).”；Google Fonts 的 `METADATA.pb` 也记录 Adobe 版权。为稳妥起见，本文件同时保留两条版权信息，并原样保留随附 OFL 文本；请勿删除其中任一条。
3. **子集与字体名**：两款字体均为子集，属于 OFL 定义下的 Modified Version。随附 OFL 文本未声明 Reserved Font Name，因此按 OFL 第 3 条，子集保留原有内部字体名在 OFL 层面不被禁止；但 OFL 不授予商标权，且第 4 条禁止用版权人/作者名义为修改版宣传或背书。本项目以 `Full Text Serif` / `Full Text Roman` 作为 CSS 字体族别名，仅用于说明来源，不代表 Noto、Cinzel 或 Google 的官方版本或背书。
4. **随分发附带 OFL 文本**：依照 OFL 第 2 条，字体（含内嵌副本）的每一份分发副本都应附带上文版权声明和 OFL 全文。因此构建产物中必须包含 `fonts/text-effects/noto-serif-sc-OFL.txt` 与 `fonts/text-effects/cinzel-OFL.txt`（`public/fonts/text-effects/` 在 Vite 默认 `publicDir` 下会复制到 `dist/fonts/text-effects/`）。只发布打包后的 JS/CSS 而丢弃这些文件，不能满足 OFL 的附带要求。
5. **OFL 对字体本身的限制**：OFL 第 1 条禁止单独出售字体本身（随插件一同分发不受影响）；第 5 条要求字体（含修改版）整体继续按 OFL 分发，不得改为其他许可。因此字体不随本项目改为 GPL-3.0，请勿将字体字节单独标注为 GPL-3.0。字体嵌入 GPL-3.0 程序后的整体许可定性，本文件不作法律结论；本项目沿用上游“字体保留独立 OFL 文本”的做法。
6. **如改动字体字节**：重新子集化、转换为 woff2 或替换字体时，应同步更新 `sources.json` 中的 `bytes` / `sha256`、保留对应 OFL 文本，并在本文件中更新记录；不得沿用旧校验值。

字体族命名：可以保留 `Full Text Serif` / `Full Text Roman`。它们是 CSS 的 `font-family` 别名，不改变字体内部名称，也未使用受限制的 Reserved Font Name；保留它们可减少对上游代码的改动。请注意不要将本项目包装为 “Noto Serif SC 官方版” 或 “Cinzel 官方版”。

## 6. 其他第三方内容与参考

- **运行时依赖**：本项目使用 `@owlbear-rodeo/sdk`（3.1.0，MIT）及其传递依赖（`events` 3.3.0、`immer` 10.2.0、`uuid` 9.0.1 为 MIT；`js-base64` 3.9.10 为 BSD-3-Clause）。这些依赖会被 Vite 打包进构建产物；按其许可，分发时需附版权与许可声明。详见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)（版本取自本项目 `pnpm-lock.yaml`）。
- **图标**：本项目 `public/icon.svg` 为独立绘制的 SVG，`launcher.html` 直接引用它；未使用 Lucide、Feather 或上游图标素材。
- **效果分类参考**：上游文档说明，文字演出的效果分类参考了 [文字画像 APNG メーカー v1.12](https://kumachansteps.github.io/trpg-web-tools/tools/text-apng-maker/)，但使用独立 DOM、CSS 与时钟公式重写，未复制其渲染器、编码器、字体或其他素材。本项目沿用该实现，不包含参考站点的代码或素材；此处仅作致谢。若后续引入参考站点的任何代码或素材，请另行核查并补充许可。
- **不在提取范围内的内容**：`bubbles` 模块（衍生自 Seamus Finlayson 的 Stat Bubbles for D&D，GPL-3.0）、DND-card-web、flaticon/Freepik 骰子图标与音效、`extensions/workbench-dice3d` 的 Cinzel-Variable.ttf 等均不在本次文字演出提取范围内；如本项目复用了相关代码、图标、字体或音频，请按上游 README / `THIRD-PARTY-NOTICES.md` / 原权利人要求补充署名与许可。
- **测试工具**：`@playwright/test`、`typescript`、`vite` 仅用于开发/测试/构建，不随构建产物分发，其许可不在此列明。

## 7. 非官方声明

本项目是独立的第三方扩展，与 FullPeople、Full Suite / obr-suite 上游项目、Owlbear Rodeo、Google、Adobe、The Cinzel Project Authors 均无隶属、合作、赞助或背书关系。`Full Suite`、`FullPeople`、`Owlbear Rodeo`、`Noto`、`Cinzel` 等名称仅用于说明来源、兼容性或致谢，相关商标归各自权利人所有。

## 8. 无担保声明

本项目按 GPL-3.0 第 15、16 条以“原样”提供，不附带任何明示或默示的担保，包括但不限于适销性、特定用途适用性与不侵权担保；完整免责与责任限制条款见 [LICENSE](LICENSE)。字体按 OFL 1.1 的 “AS IS” 条款提供。使用本项目产生的风险由使用者自行承担。

## 9. 相关文件与构建产物中的位置

| 文件 | 源码位置 | 构建产物位置 | 作用 |
| --- | --- | --- | --- |
| GPL-3.0 全文 | `LICENSE` | `dist/LICENSE` | 本项目及衍生源码的许可 |
| 本文件 | `NOTICE.md` | `dist/NOTICE.md` | 上游署名、修改说明、字体与第三方声明 |
| 第三方依赖许可 | `THIRD-PARTY-NOTICES.md` | `dist/THIRD-PARTY-NOTICES.md` | SDK 及其依赖的版权与许可 |
| 字体 OFL 全文 | `public/fonts/text-effects/noto-serif-sc-OFL.txt`、`cinzel-OFL.txt` | `dist/fonts/text-effects/` | OFL 第 2 条要求的版权声明与许可 |
| 字体来源与校验 | `public/fonts/text-effects/sources.json` | `dist/fonts/text-effects/sources.json` | 来源、字节数、SHA-256 记录 |

构建提示：`pnpm build` / `pnpm build:deploy` 会调用 `tools/copy-docs.mjs`，把根目录的 `LICENSE`、`NOTICE.md`、`THIRD-PARTY-NOTICES.md`、`README.md` 复制进 `dist/`；字体来源与 OFL 文本由 Vite 从 `public/` 复制。
