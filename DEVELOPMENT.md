# 开发与维护说明（维护者文档）

> 面向要修改源码、重新构建、测试或部署的人。普通用户请先看 [README.md](README.md)。
> 维护者：ThecastDY；仓库：<https://github.com/ThecastDY/obr-text-effects>；安装地址：`https://thecastdy.github.io/obr-text-effects/manifest.json`。

## 1. 环境与常用命令

环境：Node.js 20+、pnpm 11（仓库的 `packageManager` 已固定版本）。仓库内 `.npmrc` / `pnpm-workspace.yaml` 已设 `nodeLinker: hoisted` 与本地 `storeDir`，否则 pnpm 严格链接下 Vite 8 找不到 `rolldown`。

```bash
pnpm install
pnpm build            # tsc --noEmit + vite build + 复制许可文件到 dist/
pnpm test             # 控制器 + 渲染器 + 浏览器端到端
pnpm package          # 生成 release/ 下的源码包、三个部署包与 SHA256SUMS.txt
```

构建与部署命令：

| 命令 | 作用 |
| --- | --- |
| `pnpm build` | 生成 `dist/`（manifest 保持相对路径，供 `pnpm serve` 动态改写或后续 `PUBLIC_BASE` 重写） |
| `PUBLIC_BASE=https://host/path/ pnpm build:deploy` | 生成绝对 URL 的 manifest |
| `PUBLIC_BASE=/obr-text-effects/ pnpm build:deploy` | 生成根相对路径 manifest，用于 GitHub Pages 项目页（或任意域名下同路径） |
| `PUBLIC_BASE=/ pnpm build:deploy` | 生成根路径 manifest，用于任意域名 / 子域名根路径 |
| `pnpm serve` | 本地静态服务器（`http://127.0.0.1:4173`），会按请求 Host / `X-Forwarded-*` 动态改写 manifest；配合 cloudflared 验收 |
| `pnpm package` | 打源码包与三个部署包（需先 `pnpm build`） |

测试浏览器：

```bash
# 方式一：本机有 Playwright 浏览器时直接运行
pnpm test

# 方式二：连接外部启动的 headless Edge（本机或 CI 无 Playwright 浏览器时）
msedge --headless=new --remote-debugging-port=9333 --user-data-dir=.browser-profile about:blank
CDP_URL=http://127.0.0.1:9333 pnpm test

# 方式三：显式指定浏览器可执行文件
PLAYWRIGHT_EXECUTABLE_PATH="C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe" pnpm test
```

> 用 `--user-data-dir` 时建议放在临时目录或 `.gitignore` 覆盖的路径；测试产生的 Edge profile 含本机路径 / 浏览器缓存，**不要提交或上传**。

## 2. 发布与部署

### 2.1 GitHub Pages（当前正式方案）

仓库：`ThecastDY/obr-text-effects`（Public）。安装地址：`https://thecastdy.github.io/obr-text-effects/manifest.json`。

手动上传（最快）：

1. 本地运行 `pnpm package`，`release/github-upload/` 就是可直接上传的目录（已按 `/obr-text-effects/` 写好 manifest），或解压 `release/obr-text-effects-1.0.6-ghpages.zip`。
2. GitHub 仓库根目录上传 `github-upload/` 里的**全部内容**（`manifest.json` 必须在仓库根目录）。
3. Settings → Pages → Source：`Deploy from a branch`；Branch：`main` / `/ (root)`；Save。
4. 核对 `https://thecastdy.github.io/obr-text-effects/manifest.json` 返回 JSON，且 `assets/`、`fonts/` 全部 200。

自动发布（可选）：把完整源码推送到 `main`，Settings → Pages → Source 选 **GitHub Actions**；`.github/workflows/pages.yml` 会自动 `pnpm build`、`pnpm package`、解压 ghpages 包到 `dist` 并发布。workflow 里的 `PUBLIC_BASE` 是 `/obr-text-effects/`，换仓库名时需要同步修改 `tools/package.mjs` / workflow / 部署包名。

### 2.2 自建服务器（如 `obr.dnd.center`）

- 部署包：`obr-text-effects-1.0.6-site-text-effects.zip` → 上传到 `/var/www/obr-plugins/text-effects/`，nginx 映射 `/text-effects/`。
- `obr-text-effects-1.0.6-root.zip` → 上传到子域名 / 站点根目录。
- 安装地址分别为 `https://obr.dnd.center/text-effects/manifest.json` 或 `https://<子域>/manifest.json`。
- 建议加 `Access-Control-Allow-Origin: *`（`_headers` 已带，nginx 需自行配置）；不要加 `X-Frame-Options` / `frame-ancestors`；不要与 `/suite/`、`/suite-dev/` 混放。
- GitHub Pages 国内访问可能波动；正式带团前让真实玩家用蜂窝网络测试。

### 2.3 本地 / 临时验收（cloudflared）

```bash
pnpm build
pnpm serve            # 默认 127.0.0.1:4173
cloudflared tunnel --url http://127.0.0.1:4173
```

- 把 `https://<随机>.trycloudflare.com/manifest.json` 添加到 OBR 即可让所有玩家加载；玩家不用安装任何东西。
- 限制：DM 电脑和隧道需保持在线；重启后 URL 变化，需要重新添加扩展；只适合临时验收。
- 仅自己测试：`http://localhost:4173/manifest.json`（`pnpm serve` 会把 manifest 改成当前访问源）。玩家无法访问 localhost。

### 2.4 deed.page（应急演示，不推荐正式）

Free 档免账号、永久，但服务端会向每个 HTML 页面右下角注入「Published with deed.page」徽标（含全屏演出与编辑器）；去徽标需付费。请不要作为正式安装地址。

```bash
pnpm build
PUBLIC_BASE=https://<slug>.deed.page/ pnpm build:deploy
# 再按 https://deed.page/skill.md 上传 dist/
```

### 2.5 发布包内容（`pnpm package`）

| 文件 | 用途 |
| --- | --- |
| `obr-text-effects-<ver>-ghpages.zip` | `/obr-text-effects/` 路径（GitHub Pages 项目页） |
| `obr-text-effects-<ver>-site-text-effects.zip` | `/text-effects/` 路径（如 `obr.dnd.center`） |
| `obr-text-effects-<ver>-root.zip` | 任意站点根路径 / 子域名 |
| `obr-text-effects-<ver>-source.zip` | GPL 对应源码（也内嵌在上述三个部署包中） |
| `SHA256SUMS.txt` | 四个压缩包的 SHA-256 |

部署包内包含：`manifest.json`（已按目标路径改写）、HTML、`assets/`、`fonts/text-effects/`、`LICENSE`、`NOTICE.md`、`THIRD-PARTY-NOTICES.md`、`README.md`、`DEVELOPMENT.md`、`DEPLOY.txt`、`source.zip`。

发布前检查：

- 不要把 `node_modules/`、`.pnpm-store/`、测试证据、Edge profile、`tests/` 等开发目录上传到 Pages。
- 上传 `release/github-upload/`，不要直接上传项目根目录或 `dist/`（`dist/` 的 manifest 仍是相对路径）。
- 确认 `manifest.json` 在仓库根目录，所有引用的 HTML/JS/CSS/字体/图标可访问。
- 部署包自带源码 zip（GPL §6(d) 要求在同一发布渠道提供对应源码）；请勿删除。
- 核对 `SHA256SUMS.txt` 与上传内容一致。
- 更新后重新 `pnpm build && pnpm package` 并刷新 `release/github-upload/`；旧哈希资源可清掉。

### 2.6 发布前隐私检查（本次已做）

- 扫描源码树和四个 release 压缩包：无本机绝对路径、无额外个人账号信息（公开仓库地址与 Issues 链接除外）、无 Token/私钥/邮箱、无 `.env`/`.pem`/`.key`/credentials、无 `.map` 或 `.git` 历史；无 `node_modules` / `.pnpm-store` / 测试证据 / 日志 / Edge profile。
- 测试证据（含本机路径日志与 Edge profile）已移出项目目录；如需保留请放在仓库外，**不要提交**。
- 本文件与 README 不包含维护者本机绝对路径；上传步骤里的 `github-upload/` 为相对路径。
- `.github/workflows/pages.yml` 无自定义 secret，仅使用标准的 `pages: write`、`id-token: write`、`contents: read` 权限。
- 源码包包含 `tests/`、`tools/`、`.github/`、`.npmrc`、`pnpm-lock.yaml` 等；均无敏感信息，且为 GPL 可复现构建所需。

## 3. 测试覆盖与结果

| 测试 | 覆盖 | 最近结果 |
| --- | --- | --- |
| `tests/controller-selftest.mjs` | 3 个合成 SDK 客户端：请求幂等、GM 权限重检、场景切换、迟到 / 过期 / 伪造包拒绝、STOP 抢先、停止后关闭、12KB 上限、独立命名空间、OPEN 只处理本连接、预览 / 房间播放 payload、全部效果参数校验与旧草稿迁移、运动函数确定性、延迟加载窗口的入场重启与结束时间对齐、DM 房间播放点击穿透与临时停止动作（含 Esc 不可用时的降级） | 25 / 25 通过 |
| `tests/run-renderer.mjs` | 生产渲染器：23 入场 / 18 退场 / 8 停留全部确定性、字素、7 种正文展开 × 横竖排、10 种装饰、9 个锚点、分页与销毁、片尾滚动、`textContent` 防注入 | 8 / 8 通过 |
| `tests/run-browser.mjs` | 真实 OBR SDK + 合成宿主（GM + 玩家两个客户端、真实 postMessage 协议）：工具栏注册、启动器 / 快速播放 / 编辑器入口（无重复停止按钮）、OPEN→ACK→关闭 action、紧凑 / 放大与左 / 中 / 右窗口控制及标签恢复、编辑后的动画/装饰配置进入实际 overlay payload、系统减少动态提示与手动覆盖、播放窗口延迟加载后重启入场、草稿保存、最多 4 个快捷预设的设为/取消与第 5 个拒绝、快速播放面板选择快捷预设并播放、本地预览（可交互）、`Esc`、房间播放（GM 与玩家均穿透、DM 停止动作及 Esc 快捷键注册、玩家不能停止）、停止动作移除、自然结束后的状态清理与停止动作移除、关闭编辑器、场景关闭、无未捕获错误 | 23 / 23 通过 |
| 真实 Owlbear 房间 | 多人、真实设备、真实透明层 / 层级、手机 | **尚未进行**（按下面清单验收） |

测试证据由本地 `pnpm test` 生成在 `.local-evidence/`（含截图与 `result.json`；已 gitignore，不随源码包或部署包分发）。合成宿主不是真实 OBR，不能替代真实房间验收。

### 3.1 真实房间验收清单

1. 房间启用本扩展后，DM 与至少一名玩家都能看到各自浏览器成功加载（无「Unable to load extension」）。
2. DM 从左侧工具栏和左上角扩展按钮都能打开编辑器。
3. DM 点「在枭熊中预览」：只有自己看到，玩家画面不动；`Esc` 能结束。
4. DM 点「播放到房间」：所有在线玩家看到同一标题、副标题、动画与位置；文字清晰、背景透明、地图仍可见。
5. 玩家在演出期间点击画布：不会误触停止；玩家按 `Esc` 不会结束演出。
6. DM 按 `Esc` 或点「结束演出」：所有玩家同时结束，编辑器按钮恢复可用。
7. 切换场景 / 关闭场景：浮层和编辑器关闭，不残留；重新进场景后工具栏入口仍可用。
8. 长正文（多段、含标点、横竖排）分页 / 滚动正常；片尾名单能完整滚完。
9. 不同缩放、窗口大小和手机屏幕上：编辑器不溢出，预览和播放按钮始终可见。
10. 检查 `obr-text-effects` 与旧版 Full Suite 同时启用时：旧版功能（骰子、先攻、角色卡等）不受影响。
11. 左上角扩展按钮打开「快速播放」面板，点「打开编辑器」后编辑器出现且小面板自动关闭、按钮不会卡在「正在打开…」；点「播放到房间」能直接重播上次配置。
12. 编辑器右上角的「窗口：紧凑/放大」与「位置：居中/靠左/靠右」在真实 OBR 中生效，切换位置后当前标签页保留；关闭再打开沿用上次大小/位置。
13. 在 Windows“动画效果”关闭（或浏览器模拟 `prefers-reduced-motion: reduce`）时打开编辑器：应看到「简化动态」自动勾选和提示；取消勾选后实际播放能看到动画与装饰，重新打开编辑器仍保持取消。
14. 弱网 / 首次加载时播放：即使播放窗口晚于 0.5 秒准备时间才出现，也应看到入场动画（停留时间可能相应缩短），而不是直接进入静止画面。
15. 房间播放时 DM 仍能移动棋子、拖动地图和掷骰；播放期间顶部工具菜单出现「结束文字演出」，按 `Esc` 或点击它后所有客户端同时结束，该按钮随后消失。预览仍可用画面内「结束演出」。
16. 快速播放后等待演出自然结束：小面板不应再有需要手动点的「停止演出」按钮（1.0.5 已移除）；状态应变为“演出已结束”，DM 顶部停止动作同步消失。
17. 在编辑器保存 5 个自定义预设，把前 4 个点「设为快捷」：前 4 个带 ★，第 5 个提示最多 4 个；快速播放面板列出「上次配置」+ 4 个快捷预设；选择其中一个后播放，房间出现该预设的标题/内容；删除快捷预设后星标和面板按钮同步移除。

## 4. 架构与实现说明

### 4.1 入口与流程

```
左上角 action ─▶ launcher.html（快速播放 / 打开编辑器）
                  │
                  ├─ 打开编辑器：LOCAL OPEN ─▶ background ─▶ popover.open(control) + OPEN_ACK + action.close()
└─ 快速播放：LOCAL REQUEST ─▶ background controller

左侧工具栏 tool（background）──▶ openTextEffectControl()（一步打开编辑器）

control-page ──(LOCAL request)──▶ background controller
                                     │
                     ┌───────────────┴────────────────┐
                     ▼                                ▼
        preview: 仅本机 modal              room play: REMOTE PLAY 广播
                     │                                │
                     └─────────── text-effect-display.html（全屏透明 modal）
```

- `launcher.ts` 不再直接打开编辑器，而是发送带 `requestId` 的 LOCAL `open` 请求并等待 `open-ack`；`background` 打开编辑器后回执、调用 `OBR.action.close()`（真实 OBR 中只有常驻 background 调用 action.close() 才可靠关闭左上角弹窗）。launcher 超时/失败会恢复按钮并提示，绝不长期停在「正在打开…」。
- 快速播放由 launcher 读取本机草稿（`com.obr-text-effects/editor/v1`）后发送 `request`，background 校验权限/场景并走与编辑器相同的房间广播路径；播放状态统一由 DM 的顶部停止动作（Esc/点击）或自然结束处理，launcher 不再放重复的「停止演出」按钮，只监听 `stopped` 更新状态文本。
- 快捷预设同样存在 `com.obr-text-effects/editor/v1` 的 `quick` 字段（最多 4 个预设名称，只引用 `presets` 中存在的自定义预设）。编辑器在「我的预设」选中后通过「设为快捷 / 取消快捷」维护；launcher 读取 `draft` + `presets` + `quick`，渲染「上次配置」与快捷预设按钮，选择后把对应 config 发给现有 `request` 路径（后台协议不变）。launcher 用 `OBR.action.setHeight()` 按内容高度自适应，manifest 的 380px 作为 API 不可用时的兜底。
- 演出自然结束时，background 在“动画结束 + 500ms 宽限”的定时器里关闭当前 modal 并向 LOCAL 发送 `stopped`；launcher 与编辑器据此清除停止状态，避免界面残留。
- 编辑器窗口布局由 `editor-open.ts` 统一计算并保存在 `com.obr-text-effects/editor/window/v1`：默认 `compact`（800×600 或按视口收缩），可切 `wide`；位置 `center/left/right` 用 CENTER/TOP 锚点计算。大小切换调用 `popover.setWidth/setHeight`；位置切换会保存标签/滚动状态到 `sessionStorage`，由 background 的 `LAYOUT` 消息关闭并重新打开弹窗。
- `control-page.ts` 通过 `com.obr-text-effects/request`（LOCAL）向 background 发起 play/stop，background 校验后广播或开 modal，并用 `status` 回执。
- 房间播放时所有客户端各自开一个 `com.obr-text-effects/display/<id>` modal；`text-effect-display.html` 通过 `com.obr-text-effects/stop` 收到停止。

### 4.2 安全与权限

- 请求体限制 12KB；`config` 经过严格白名单校验（字段、范围、枚举、颜色格式、长度）；未知字段丢弃。
- 用户文字只用 `textContent` 写入；图标为自带 SVG。
- `preview=false` 的 play/stop 要求实时 `getRole() === 'GM'`，并在异步等待后再次校验。
- 每次 play 生成 UUID、场景 key、序号、`startsAt`/`expiresAt`；`PLAY` gate 校验发送者是 GM、场景 key、时间窗、序号去重、事件过期；`STOP` 校验 GM 与时间窗；`stopped` 集合阻止先 STOP 后到 PLAY。
- 场景切换（`scene.onReadyChange`）关闭 modal 与编辑器，清空 gate/stopped/requests。
- 显示页不再仅按系统 `prefers-reduced-motion` 静默降级：`prefersReducedMotion()` 优先读取编辑器写入的 `com.obr-text-effects/reduced-motion`（`1`/`0`），未设置时才回退系统偏好；编辑器复选框初始化与该值一致，取消勾选会写入 `0`，使预览与实际播放保持一致。该设置是本机偏好，各客户端各自决定是否简化。
- 显示页在首个 `requestAnimationFrame` 才决定时间线：若当时已晚于 `event.startsAt + startDelay`（播放窗口加载慢），把入场重新从 0 开始，并从 `hold` 中扣除被跳过的时间；局部 `startsAt` 设为 `now - startDelay`，使入场立即播放、结束时间仍对齐原计划（`hold` 不够时归零，由后台关闭定时器兜底）。逻辑在 `display-timing.ts`，有单元测试和“人为延迟 1600ms 打开播放窗口”的浏览器回归。
- 房间播放：所有客户端（含 DM）的显示 modal 均 `disablePointerEvents:true`，画布保持可操作；DM 的停止入口是播放期间临时创建的 tool action `com.obr-text-effects/stop-action`（`shortcut: 'Escape'`、图标 `stop.svg`，点击/快捷键都走同一个 LOCAL `request` stop 校验路径），停止或场景关闭后移除。若 OBR 保留 Escape 或拒绝该快捷键，动作降级为无快捷键的纯点击按钮，保证 DM 仍能结束演出。预览仍为可交互 modal，保留画面内按钮与 Esc。
- 显示页在场景关闭时自行兜底关闭；`close()` 幂等；`pagehide` 清理。
- profile 与场景数据只保存最小状态：`com.obr-text-effects/scene-key` 场景标识；草稿/预设在 `localStorage`；无服务端上报。

### 4.3 命名空间（与 Full Suite 隔离）

| 类型 | 本项目 |
| --- | --- |
| 工具 / 动作 | `com.obr-text-effects/tool`、播放期间临时创建的 `com.obr-text-effects/stop-action`（`shortcut: Escape`） |
| 弹窗 / 浮层 | `com.obr-text-effects/control`、`com.obr-text-effects/display/<id>` |
| 场景元数据 | `com.obr-text-effects/scene-key` |
| 广播 | `com.obr-text-effects/{request,status,play,stop,open,open-ack,stopped,layout}` |
| 本地存储 | `com.obr-text-effects/editor/v1`（`{draft, presets, quick}`）、`com.obr-text-effects/editor/window/v1`、`com.obr-text-effects/reduced-motion`；标签恢复用 `sessionStorage` 的 `com.obr-text-effects/editor/ui/v1` |

### 4.4 与上游 Full Suite (Dev) 的差异

- 独立入口/命名空间；无工作台依赖；`assetUrl` 改为相对扩展根解析（`src/asset-base.ts`）。
- 移除 `native-canvas` 的 `-native.html` 机制，显示页自带透明画布 CSS。
- 画面内停止 / Esc、玩家端点击穿透、GM 端可停止、`stopped` 本地通知、场景关闭兜底、字素回退、启动重试。
- 新增 launcher 快速播放、编辑器紧凑/放大与左/中/右位置、OPEN/ACK 启动链路；修复 action 弹窗残留导致「正在打开…」卡住的问题。
- 修复系统减少动态时预览与实际播放不一致（动画/装饰失效）：简化动态改为可显式控制并同时作用于预览和实际播放，检测到系统偏好时给出提示。
- 新增延迟加载兜底：播放窗口晚于预备时间时重启入场并缩短停留，避免开场动画被跳过；编辑器简化动态与实际播放联动。
- 房间播放改为全员点击穿透；DM 通过临时 tool action（Esc 快捷键 + 可点击图标）停止，预览保持交互。
- 移除快速播放面板的冗余「停止演出」按钮；自然结束由 background 发送 `stopped`，面板更新为“演出已结束”。
- 新增最多 4 个快捷预设：编辑器「我的预设」支持「设为快捷 / 取消快捷」与 ★ 标记，快速播放面板可点选「上次配置」或快捷预设后播放；删除/撤销、旧存储迁移均兼容。
- 保留 23/18/8/7/10/7 效果与两个内置预设、片尾贡献名单、草稿与预设持久化、12KB 限制与权限/场景/时间校验。
- 上游代码基线：`dev` @ `6293e3f52dfc576fa3c259cce1fd922dc43e9342`；文字演出模块最后修改 `6c22286c69a50fa91398ff7ea90b73d4836a22a6`。

### 4.5 目录结构

```text
obr-text-effects/
├─ background.html              # 后台入口（常驻 iframe）
├─ launcher.html                # 扩展按钮弹出的小面板
├─ text-effect-control.html     # 编辑器
├─ text-effect-display.html     # 全屏演出（透明画布 + 结束演出按钮）
├─ public/
│  ├─ manifest.json             # 扩展清单（部署前由脚本改写 URL）
│  ├─ icon.svg
│  ├─ fonts/text-effects/       # OFL 文本与 sources.json
│  ├─ _headers / .nojekyll
├─ src/
│  ├─ background.ts             # 注册工具栏入口 + 启动控制器
│  ├─ launcher.ts / launcher.css
│  ├─ asset-base.ts
│  └─ modules/textEffects/      # 核心模块
│     ├─ index.ts               # 控制器
│     ├─ editor-open.ts         # 打开编辑器
│     ├─ protocol.ts            # 频道 / 事件校验 / gate
│     ├─ model.ts / catalog.ts / motion.ts / renderer.ts / renderer.css
│     ├─ control-page.ts / editor-view.ts / control.css
│     ├─ display-page.ts
│     ├─ prefersReducedMotion.ts / graphemes.ts
│     ├─ credits-preset.ts / fonts.css
├─ tests/                       # 控制器、渲染器、浏览器端到端与合成宿主
├─ tools/                       # 构建 / 部署 / 打包 / 本地服务
├─ .github/workflows/pages.yml  # GitHub Pages 自动发布
├─ DEVELOPMENT.md               # 本文件
└─ release/                     # pnpm package 产物（gitignore）
```

## 5. 常见维护事项

- **改版本号**：`package.json` version 同时更新 `release/` 文件名与源码包；OBR 对 manifest.version 有 16 字符限制。变更后重新 `pnpm build && pnpm package`。
- **改仓库名 / 换账号**：`tools/package.mjs` 的 `ghpages` 变体 base 为 `/obr-text-effects/`；`pages.yml` 的 `PUBLIC_BASE` 与部署包名同样依赖该路径。改仓库名时要一起改，或者直接用 `PUBLIC_BASE=/` 的 root 包 + 自定义域名。
- **改实现后**：至少跑 `pnpm test`；涉及 OBR API / modal / 入口时再按第 3.1 节做真实房间验收。合成宿主不等于真实 OBR。
- **更新依赖**：`pnpm update` 后复核 `THIRD-PARTY-NOTICES.md` 的版本与许可；重新 `pnpm test`。
- **源码与许可**：任何分发（包括 Pages、网盘、群文件）都要保证源码（仓库或 `source.zip`）与 `LICENSE` / `NOTICE.md` / `THIRD-PARTY-NOTICES.md` / 字体 OFL 一同可得；不要加 GPL 之外的额外限制。
- **清理本机产物**：`dist/`、`release/`、`.local-evidence/`、`.pnpm-store/`、`node_modules/`、`.browser-profile*/` 均已在 `.gitignore` 覆盖；用 GitHub 网页上传时只传 `release/github-upload/`，不要传整个项目目录。

## 6. 尚未完成 / 下一步

- **真实 Owlbear Rodeo 房间验收**（第 3.1 节清单）：透明层、modal 层级、Esc 焦点、玩家点击穿透、手机布局需实机确认。
- 重点复验 1.0.6：保存 5 个预设、设 4 个快捷、第 5 个被拒；快速播放面板选择快捷预设能否正确播放；删除/撤销后 ★ 与面板是否同步；面板高度是否自适应。并继续复验 1.0.5 的自然结束状态、1.0.4 的 DM 播放中操作与 Esc/顶部停止、1.0.3 的延迟加载入场、1.0.2 的减少动态提示、1.0.1 的 action.close / 窗口重建 / 快速播放。
- 若用户希望左上角按钮**一步直达编辑器**，可以改为 launcher 自动发 OPEN（无快速面板）或提供偏好开关；这需要在真实 OBR 验证 action.close 可靠之后再做，否则关闭失败会留下小面板遮挡。
- 若真实房间中 `Esc` 在 modal 未获焦点时不触发，可引导用户移动鼠标后点「结束演出」按钮；或考虑在 modal 打开后更积极地对 iframe 调用 `focus()` / 由 OBR 提供键盘事件。
- 接受用户反馈决定是否增加「全观众锁定画布」开关或播放进度/倒计时提示。
- 如需要，可做一版集成到旧版 Full Suite 工具栏的补丁（当前独立入口已可共存）。
