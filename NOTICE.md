# NOTICE — 署名与许可说明

「文字演出」是独立的第三方 Owlbear Rodeo 扩展（下称“本项目”），其“文字演出”功能提取并修改自 **FullPeople/obr-suite**（Full Suite，下称“上游项目”）。

本文件说明上游署名、本项目所作修改、字体来源与相关许可。它是项目署名与许可说明，不构成法律意见。

此外，以下介绍由AI生成。

## 第三方组件与参考

- **运行时依赖**：`@owlbear-rodeo/sdk` 3.1.0（MIT）及其传递依赖 `events` 3.3.0、`immer` 10.2.0、`uuid` 9.0.1（MIT）、`js-base64` 3.9.10（BSD-3-Clause）。这些组件保留各自许可，完整版权与许可文本见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。
- **图标**：`icon.svg` 与 `stop.svg` 为独立绘制；未使用 Lucide、Feather 或上游图标素材。
- **字体**：内嵌 Noto Serif SC（weight 800）与 Cinzel（weight 700）子集，按 **SIL OFL 1.1** 分发；许可全文与来源记录见 `fonts/text-effects/`。
- **效果分类参考**：上游说明其效果分类参考了 [文字画像 APNG メーカー v1.12](https://kumachansteps.github.io/trpg-web-tools/tools/text-apng-maker/)，但使用独立 DOM、CSS 与时钟公式重写，未复制其渲染器、编码器、字体或其他素材。本项目沿用该实现，不包含参考站点的代码或素材；此处仅作致谢。
- **不在范围内**：`bubbles` 模块（衍生自 Seamus Finlayson 的 Stat Bubbles for D&D，GPL-3.0）、DND-card-web、flaticon/Freepik 骰子图标与音效、`extensions/workbench-dice3d` 的 Cinzel-Variable.ttf 等，均不在本次提取范围内。

## 上游来源与修改

- **上游基线**：`FullPeople/obr-suite` 的 `dev` 分支，提交 `6293e3f52dfc576fa3c259cce1fd922dc43e9342`；上游版权归 **Copyright (c) 2026 FullPeople** 所有。
- **本项目修改**：把文字演出模块提取为独立扩展（独立入口、`com.obr-text-effects/*` 命名空间、构建/测试/部署脚本），并调整与修复了播放交互、编辑器窗口、快速播放、系统“减少动态”与入场延迟加载等行为；逐版本说明见 [README.md](README.md) 的更新记录。
- **源码**：修改后的完整源码公开于 <https://github.com/ThecastDY/obr-text-effects>，并随部署包提供 `obr-text-effects-1.0.4-source.zip`（GPL-3.0）。

## 非官方声明

本项目是独立的第三方扩展，与 FullPeople、Full Suite / obr-suite 上游项目、Owlbear Rodeo、Google、Adobe、The Cinzel Project Authors 均无隶属、合作、赞助或背书关系。`Full Suite`、`FullPeople`、`Owlbear Rodeo`、`Noto`、`Cinzel` 等名称仅用于说明来源、兼容性或致谢，相关商标归各自权利人所有。

## 无担保声明

本项目按 GPL-3.0 第 15、16 条以“原样”提供，不附带任何明示或默示的担保，包括但不限于适销性、特定用途适用性与不侵权担保；完整免责与责任限制条款见 [LICENSE](LICENSE)。字体按 OFL 1.1 的 “AS IS” 条款提供。使用本项目产生的风险由使用者自行承担。

## 相关文件

| 文件 | 作用 |
| --- | --- |
| [LICENSE](LICENSE) | GPL-3.0 全文 |
| [NOTICE.md](NOTICE.md) | 本文件：上游署名、修改说明、字体与第三方声明 |
| [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) | 运行时依赖的版权与许可文本 |
| [README.md](README.md) | 安装与使用说明 |
| `fonts/text-effects/*-OFL.txt` | 内嵌字体的 OFL 1.1 全文与来源记录 |
