# 文字演出（obr-text-effects）

从 **Full Suite (Dev)** 中独立提取的 Owlbear Rodeo「文字演出」插件。它只做一件事：把标题、副标题、正文和片尾名单，用漂亮的入场 / 停留 / 退场动画，直接演到枭熊画面上。

- **不用安装新版 Full Suite (Dev)**，也可与你现在使用的旧版 Full Suite 装在同一个房间。
- 使用独立的 `com.obr-text-effects/*` 命名空间：不占用、不读写旧版或新版 Full Suite 的工具、弹窗、广播频道、场景状态和本地草稿。
- 所有效果由 DOM、CSS 与时钟驱动实时渲染，**不生成 APNG / 图片**，也不访问任何外部字体或统计服务。
- 文字只通过 `textContent` 写入，不会把用户输入当 HTML 执行。

> 本项目是非官方第三方扩展，与 FullPeople、Full Suite、Owlbear Rodeo 无隶属或背书关系。上游为 [FullPeople/obr-suite](https://github.com/FullPeople/obr-suite)（GPL-3.0），详细署名与许可见 [NOTICE.md](NOTICE.md)、[LICENSE](LICENSE)、[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

---

## 1. 功能一览

| 类别 | 内容 |
| --- | --- |
| 入场效果 | 23 种：淡入、浮现、落下、上下汇合、滑入、字距收拢、中央展开、模糊变清晰、弹出、由大缩小、旋转、翻转、落下弹跳、聚合、打字机、明灭、重击砸入、逼近、深处浮现、擦入、展开、故障、闪光 |
| 退场效果 | 18 种：保持至结束、淡出、向上消失、向下沉没、上下分离、滑出、字距散开、逐渐模糊、膨胀消失、缩小消失、飞散、逐字消除、明灭、逼近消失、远去、擦出、收起、故障 |
| 停留效果 | 8 种：静止、轻轻飘浮、波浪、心跳、颤抖、忽明忽暗、闪烁、间歇故障 |
| 正文展开 | 7 种：整体显示、逐字、中央逐字、中央展开、逐行、流畅扫过、滚动；支持横排 / 竖排 |
| 画面装饰 | 10 种：无、色带、警戒胶带、方框、标题框、上下线、下划线、两侧线、强调条、角框 |
| 背景 | 7 种：透明、纯色、暗角、底部渐变、顶部渐变、横幅、暗幕 |
| 文字样式 | 纯色 / 三色渐变、内外描边、阴影、副标题字体 / 字重 / 位置 / 入场、行距、字距、9 个锚点位置、边距与偏移 |
| 预设 | 内置「默认演出」「片尾贡献名单」；本机最多保存 20 个自定义预设，删除可撤销 |
| 本地预览 | 编辑器内实时预览；「在枭熊中预览」只影响自己画面，不向房间广播 |
| 房间播放 | 仅 DM 可点「播放到房间」，当前场景所有在线玩家同步看到同一场演出 |
| 停止 | `Esc`、画面内「结束演出」按钮（仅 DM 或本地预览者可用）、编辑器「停止本次演出」；自动结束 |
| 片尾名单 | 黑底白字、固定标题、居中向上滚动、边缘渐隐；可改写名单并保存为个人预设 |
| 辅助 | 简化动态（跟随系统减少动态偏好）、分页、标点 / 换行停顿、光标、键盘方向键切换选项 |

文字上限：标题 160 字符、副标题 240 字符、正文与片尾名单 1,800 字符。单次房间请求限制为 12 KB（最大中文配置实测在该限制内）。

---

## 2. 快速安装（需要一个玩家都能访问的 HTTPS 地址）

Owlbear Rodeo 会在**每个玩家自己的浏览器**里加载扩展，所以安装地址不能是 `localhost`（除非只有你自己在本机使用），必须是公网 HTTPS 地址。

> **玩家不需要各自安装。** 你（DM）在自己的 Owlbear Rodeo 个人资料里添加一次扩展、并在房间的扩展列表里启用后，玩家打开房间链接进入时，OBR 会让他们的浏览器从同一个 manifest 地址加载扩展代码。玩家不用下载文件、不用装 Node、也不用在个人资料里添加任何东西；匿名玩家同样可以加载。**唯一的要求是这个 manifest 地址（及其页面/脚本）对玩家的浏览器可达。**

本仓库的 `release/` 里已经打好三个部署包，**不需要在本机装 Node**，按你的托管方式选一个上传即可：

> 上传时请使用 `release/` 里对应路径的部署包（manifest 已按目标路径写好）；不要直接上传开发用的 `dist/` 目录，否则 manifest 仍是相对路径。

| 部署包 | 适用位置 | 安装地址示例 |
| --- | --- | --- |
| `obr-text-effects-1.0.0-ghpages.zip` | GitHub Pages 项目页，仓库名 `obr-text-effects`，放在仓库根目录 | `https://<你的GitHub用户名>.github.io/obr-text-effects/manifest.json` |
| `obr-text-effects-1.0.0-site-text-effects.zip` | 已有站点（如 `obr.dnd.center`）的 `/text-effects/` 路径 | `https://obr.dnd.center/text-effects/manifest.json` |
| `obr-text-effects-1.0.0-root.zip` | 任何域名 / 子域名的**根路径**（如 `text-effects.obr.dnd.center`） | `https://text-effects.obr.dnd.center/manifest.json` |

每个部署包内都带有 `obr-text-effects-1.0.0-source.zip`（修改后的完整源码，GPL-3.0 要求随发布提供）和 `DEPLOY.txt`，请一起上传，不要只上传 HTML。

各压缩包的 SHA-256 见 `release/SHA256SUMS.txt`，下载后可用 `Get-FileHash` / `sha256sum` 核对。

### 方案 A：GitHub Pages（免费、无广告、无注入，推荐）

1. 登录 GitHub，新建一个 **Public** 仓库，名字填 `obr-text-effects`。
2. 把 `obr-text-effects-1.0.0-ghpages.zip` 解压后的**全部内容**上传到仓库根目录（网页拖拽上传即可，GitHub 网页端支持一次上传全部文件；`source.zip` 也一并上传）。
3. 仓库 **Settings → Pages**：Source 选 **Deploy from a branch**，Branch 选 `main` / `/ (root)`，Save。
   - 也可以把整个 `obr-text-effects/` 源码目录推到 `main`，然后在 **Settings → Pages → Source** 选 **GitHub Actions**：仓库自带的 `.github/workflows/pages.yml` 会自动安装依赖、构建、生成部署包并发布（需要仓库是公开的，或账号支持私有仓库 Pages）。
4. 等 1–2 分钟，访问 `https://<你的GitHub用户名>.github.io/obr-text-effects/manifest.json`，确认返回 JSON。
5. 打开 Owlbear Rodeo → 个人资料（右上角头像）→ **Extensions → Add Extension**，粘贴上面的 `manifest.json` 地址；然后在房间的扩展列表里启用「文字演出」。
6. （可选）在仓库 Settings → Pages → Custom domain 绑定自己的子域（如 `text-effects.obr.dnd.center`），并改用 `root` 包或重新构建，让安装地址更稳定。

> 玩家在中国大陆时，`github.io` 的可达性可能波动；正式带团前请让真实玩家用手机网络测试一次。若能控制 `obr.dnd.center` 的服务器 / DNS，优先用方案 B。

### 方案 B：自己的服务器（国内玩家最稳，例如 `obr.dnd.center`）

1. 在服务器上新建目录，例如 `/var/www/obr-plugins/text-effects/`。
2. 把 `obr-text-effects-1.0.0-site-text-effects.zip` 解压到该目录（或把 `obr-text-effects-1.0.0-root.zip` 解压到子域名根目录）。
3. 配置 nginx 让 `https://obr.dnd.center/text-effects/` 指向该目录；静态文件即可，不必额外加 `X-Frame-Options` 或 `frame-ancestors`（扩展页面要被 OBR 嵌入 iframe）。建议加 `Access-Control-Allow-Origin: *`。
4. 安装地址：`https://obr.dnd.center/text-effects/manifest.json`。
5. 不要把这个目录放进 `/suite/` 或 `/suite-dev/`，以免与 Full Suite 的文件混在一起。

### 方案 C：本机/临时验收（cloudflared 快速隧道）

适合**现在就想在真实房间里跑一遍**，但不是长期地址（隧道关闭或 URL 变化后需重新安装）：

```bash
# 需要 Node 20+ 与 pnpm；本项目目录下
pnpm install
pnpm build
pnpm serve            # 默认 http://127.0.0.1:4173 ，manifest 会按请求的 Host 自动改写成绝对 URL
# 另开一个终端：
cloudflared tunnel --url http://127.0.0.1:4173
```

把 cloudflared 输出的 `https://xxxx.trycloudflare.com/manifest.json` 粘贴到 OBR 安装。DM 电脑需保持在线；URL 每次重启都会变。只建议用于多人验收，不要作为长期安装地址。

> 只想自己在本机试用：安装 `http://localhost:4173/manifest.json` 即可，但远程玩家**无法**加载 localhost 地址。

### 方案 D：deed.page 免账号应急（注意徽标）

deed.page 允许无账号永久托管，但 **Free 档会在每个 HTML 页面右下角注入「Published with deed.page」徽标**，包括全屏演出画面和编辑器。适合临时演示，不适合正式演出：

```bash
pnpm build
PUBLIC_BASE=https://<你选的slug>.deed.page/ pnpm build:deploy
# 用 deed.page API 把 dist/ 内容发布为站点（详见 https://deed.page/skill.md）
```

要去掉徽标需付费（单站一次性 $8.99 或 Hobby 订阅），或改用 GitHub Pages / 自己的服务器。

### 不想用上述托管？

`pnpm build:deploy` 支持任意 `PUBLIC_BASE`：

```bash
PUBLIC_BASE=https://example.com/my-path/ pnpm build:deploy
# 或 PUBLIC_BASE=/my-path/ ，生成根相对路径（同域名下换域名也无需重打包）
# 或 PUBLIC_BASE=/ ，生成根路径
```

`release/` 里的三个部署包就是用 `tools/package.mjs` 以上述方式生成的。

---

## 3. 使用说明

### 打开编辑器

有两种入口：

1. **左侧工具栏**（推荐，场景内）：点「文字演出」图标，直接打开编辑器；它不会切换你当前的画布工具。
2. **左上角扩展按钮**：点「文字演出」，在弹出的小面板点「打开文字演出」。这个入口在没有打开场景时也可用，可先编辑和本地预览，进了场景再播放。

编辑器是独立的大弹窗（桌面约 1000×780，窄屏自动改为预览在上、设置在下），右上角「关闭」可关闭；关闭后当前草稿仍保留在本机。

### 编辑与预览

- 顶部点选预设（内置 2 个 + 本机保存），修改会自动保存为草稿。
- 五个设置页：**文字 / 样式 / 动画 / 装饰 / 背景**，全部是点选高亮按钮，没有下拉菜单。
- 右侧（窄屏在上方）是实时预览：先看画面，再决定。
- 「播放预览」在本机预览区完整播放；「简化动态」用淡入淡出替代复杂动画，并跟随系统 `prefers-reduced-motion`。
- 「在枭熊中预览」会以全屏浮层在你的枭熊画面上播放（只有自己看得到，不广播），适合确认实际字体、大小和在房间里的效果。
- 「播放到房间」：仅 DM 可用；向当前场景的所有玩家广播同一场演出。
- 「停止本次演出」：停止最近一次由本面板发起的演出。

### 播放时如何结束

- **自动结束**：按配置的入场、停留、退场、延迟之和结束。
- **Esc**：DM 在自己的播放画面按 `Esc`，或本地预览者按 `Esc`，可提前结束；房间播放时 DM 按 `Esc` 会同时结束所有玩家画面。
- **画面内按钮**：DM 端或本地预览端，移动鼠标 / 触摸屏幕会在右下角出现「结束演出」按钮（约 2.8 秒后自动隐藏；播放期间按 `Esc` 也可以）。**玩家端不会出现按钮，按 `Esc` 也不会打断整场演出**。
- 播放期间编辑器的「停止本次演出」也会在结束后自动禁用；如果浮层盖住了编辑器，用画面内按钮或 `Esc` 即可。

### 角色与权限

- **DM（GM）**：可编辑、本地预览、播放到房间、停止房间演出。
- **玩家**：可打开编辑器编辑与本地预览（草稿只存在自己浏览器），不能向房间播放或停止房间演出；播放房间演出时，玩家端画布仍可操作（遮罩不拦截点击），演出结束或 DM 停止后自动消失。
- 权限会在发起请求时、以及异步读取场景 / 角色之后重新检查；玩家被降权后立即失去房间播放能力。

### 与旧版 Full Suite 共存

本项目不修改、不读写旧版 Full Suite 的任何数据。使用的独立标识如下：

| 类型 | 本项目 | 旧版 / 新版 Full Suite |
| --- | --- | --- |
| 工具 | `com.obr-text-effects/tool` | `com.obr-suite/*` |
| 弹窗 / 浮层 | `com.obr-text-effects/control`、`/display/<id>` | `com.obr-suite/*` |
| 场景元数据 | `com.obr-text-effects/scene-key` | `com.obr-suite/state` 等 |
| 广播 | `com.obr-text-effects/{request,status,play,stop,open,stopped}` | `com.obr-suite/text-effects/*`（仅新版） |
| 本地存储 | `com.obr-text-effects/editor/v1`、`com.obr-text-effects/reduced-motion` | `obr-suite/*`、`com.obr-suite/*` |

因此可以和旧版 Full Suite 同时启用。注意：**旧版 Full Suite 本身没有新版“文字演出”模块**；新版 Full Suite (Dev) 与旧版共用 `com.obr-suite` 命名空间，本插件不参与它们的冲突。

---

## 4. 行为边界与已知限制

- **新加入的玩家不会补播**：演出只对播放时在线的玩家生效；后加入者看不到已经开始的那场。
- **迟到 / 旧场景消息会被拒绝**：演出带场景标识、序号和有效期校验，换场景或消息过期不会误播。
- **跨设备时钟**：播放事件有约 4 秒的有效窗口与 500ms 起始提前量；如果玩家设备时钟偏差特别大或网络特别慢，可能错过某场演出（会正常自动结束）。
- **玩家画布不拦截**：房间播放时玩家端遮罩为点击穿透，玩家可以在演出期间继续操作画布；DM 端遮罩会捕获输入，方便按 `Esc` / 点「结束演出」。
- **显示透明**：显示页强制自身背景透明（`color-scheme: normal` + 透明背景），不依赖宿主主题；真实 OBR 的透明与层级仍建议在正式带团前实机确认（见下）。
- **字素**：优先用 `Intl.Segmenter` 切分字素，旧浏览器回退为码点 + 组合记号 / ZWJ 的保守切分；复杂 Emoji 在极老浏览器上可能需要实测。
- **草稿与预设**：只保存在当前浏览器（`localStorage`），不跨设备同步；清站点数据会丢失。
- **字体**：内置 Noto Serif SC 与 Cinzel 的小子集（默认标题中文 / 西文），其他文字使用设备已有字体回退；不同系统字形可能略有差异。
- **本插件不含**旧版 Full Suite 的任何其他功能（骰子、先攻、角色卡、动态迷雾等）；请继续使用旧版 Full Suite。
- **测试范围**：自动化测试在 Chromium / Edge（Headless）中，用真实 OBR SDK + 合成宿主（两个模拟客户端）验证了编辑器、预览、房间广播、停止、权限、场景切换与全部渲染效果（详见第 6 节）。**尚未在真实 Owlbear Rodeo 多人房间、实体手机与玩家原设备上做现场验收**；正式使用前请按下面清单过一遍。

### 真实房间验收清单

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

---

## 5. 部署与构建（开发者）

环境：Node.js 20+、pnpm 10/11（仓库内 `.npmrc` 与 `pnpm-workspace.yaml` 已设 `nodeLinker: hoisted`，避免 pnpm 严格链接下 Vite 8 找不到 `rolldown`）。

```bash
pnpm install
pnpm build            # 类型检查 + Vite 构建 + 复制许可文件到 dist/
pnpm test             # 控制器 + 渲染器 + 浏览器端到端（需要 Chrome 或 Edge；Windows 自动找 Edge）
pnpm package          # 生成 release/ 下的源码包、三个部署包与 SHA256SUMS.txt
```

`pnpm test` 的浏览器部分默认启动 Playwright 的浏览器；在无 Playwright 浏览器的环境可：

```bash
# 先启动一个 headless Edge（远程调试端口），再让测试连接
msedge --headless=new --remote-debugging-port=9333 --user-data-dir=.browser-profile about:blank
CDP_URL=http://127.0.0.1:9333 pnpm test
# 或指定浏览器路径
PLAYWRIGHT_EXECUTABLE_PATH="C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe" pnpm test
```

构建命令说明：

| 命令 | 作用 |
| --- | --- |
| `pnpm build` | 生成 `dist/`（manifest 保持相对路径，供 `pnpm serve` 动态改写或后续 `PUBLIC_BASE` 重写） |
| `PUBLIC_BASE=https://host/path/ pnpm build:deploy` | 生成绝对 URL 的 manifest，可直接上传 |
| `PUBLIC_BASE=/obr-text-effects/ pnpm build:deploy` | 生成根相对路径 manifest（GitHub Pages 项目页 / 任意域名同路径） |
| `PUBLIC_BASE=/ pnpm build:deploy` | 生成根路径 manifest（任意域名根路径） |
| `pnpm serve` | 本地静态服务器（`http://127.0.0.1:4173`），自动把 manifest 改写为当前访问源，方便配合 cloudflared 验收 |
| `pnpm package` | 打源码包与部署包（需先 `pnpm build`） |

目录结构：

```text
obr-text-effects/
├─ background.html              # 后台入口（常驻 iframe）
├─ launcher.html                # 扩展按钮弹出的小面板
├─ text-effect-control.html     # 编辑器
├─ text-effect-display.html     # 全屏演出（透明画布 + 结束演出按钮）
├─ public/
│  ├─ manifest.json             # 扩展清单（发布前由脚本改写 URL）
│  ├─ icon.svg                  # 独立绘制的图标
│  ├─ fonts/text-effects/       # Noto Serif SC / Cinzel 的 OFL 文本与 sources.json
│  ├─ _headers / .nojekyll      # 可选托管配置
├─ src/
│  ├─ background.ts             # 注册工具栏入口 + 启动控制器
│  ├─ launcher.ts / launcher.css
│  ├─ asset-base.ts             # 资源 URL 解析（相对当前扩展根）
│  └─ modules/textEffects/      # 提取并独立化的核心模块
│     ├─ index.ts               # 控制器：权限、场景、序号、广播、模态
│     ├─ editor-open.ts         # 打开大编辑器的共享入口
│     ├─ protocol.ts            # 频道、事件校验、事件门
│     ├─ model.ts / catalog.ts / motion.ts / renderer.ts / renderer.css
│     ├─ control-page.ts / editor-view.ts / control.css
│     ├─ display-page.ts
│     ├─ prefersReducedMotion.ts / graphemes.ts
│     ├─ credits-preset.ts / fonts.css
├─ tests/                       # 控制器、渲染器、浏览器端到端与合成宿主
├─ tools/                       # 构建/部署/打包/本地服务脚本
└─ release/                     # pnpm package 产物
```

---

## 6. 测试与验证记录

| 测试 | 覆盖 | 最近结果 |
| --- | --- | --- |
| `tests/controller-selftest.mjs` | 3 个合成 SDK 客户端：请求幂等、GM 权限重检、场景切换、迟到 / 过期 / 伪造包拒绝、STOP 抢先、停止后关闭、12KB 上限、独立命名空间、OPEN 只处理本连接、预览 / 房间播放 payload、全部效果参数校验与旧草稿迁移、运动函数确定性 | 22 / 22 通过 |
| `tests/run-renderer.mjs` | 生产渲染器：23 入场 × 18 退场 × 8 停留全部确定性、字素、7 种正文展开 × 横竖排、10 种装饰、9 个锚点、分页与销毁、片尾滚动、`textContent` 防注入 | 8 / 8 通过 |
| `tests/run-browser.mjs` | 真实 OBR SDK + 合成宿主（GM + 玩家两个客户端、真实 postMessage 协议）：工具栏注册、两个入口、编辑器、草稿保存、本地预览、`Esc`、房间播放（GM 拦截 / 玩家穿透）、玩家不能停止、DM 停止、关闭编辑器、场景关闭、无未捕获错误 | 14 / 14 通过 |
| 真实 Owlbear 房间 | 多人、真实设备、真实透明层 / 层级、手机 | **尚未进行**（需按第 4 节清单验收） |

测试证据由本地 `pnpm test` 生成在 `.local-evidence/`（含截图与 `result.json`；已 gitignore，不随源码包或部署包分发）。合成宿主不是真实 OBR，不能替代真实房间验收。

最近一次完整 `pnpm test`（单命令）结果：控制器 22 项、渲染器 8 项、浏览器端到端 14 项全部通过并正常退出。

---

## 7. 许可与署名

本项目是 **FullPeople/obr-suite**（`dev` 分支，提交 `6293e3f52dfc576fa3c259cce1fd922dc43e9342`）中「文字演出」模块的独立提取与修改版，整体按 **GPL-3.0** 发布，上游版权声明 **Copyright (c) 2026 FullPeople** 保留。

- 完整许可：[LICENSE](LICENSE)（GPL-3.0）
- 上游署名、修改说明、字体与第三方声明：[NOTICE.md](NOTICE.md)
- 运行时依赖许可：[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
- 内嵌字体：Noto Serif SC（weight 800）与 Cinzel（weight 700）子集，SIL OFL 1.1，许可全文与来源见 `public/fonts/text-effects/`。

**分发构建产物时**（包括公开托管、把安装地址给玩家），请同时在同一发布位置提供修改后的完整源码（`release/obr-text-effects-1.0.0-source.zip` 或公开源码仓库）。本项目的部署包已内置该源码包，请勿删除。不要附加 GPL-3.0 之外的额外限制。

本项目与 FullPeople、Full Suite、Owlbear Rodeo、Google、Adobe、The Cinzel Project Authors 均无隶属、合作或背书关系；相关名称仅用于说明来源与兼容性。

---

## 8. 常见问题

**Q：我装了旧版 Full Suite，还要不要装新版 Full Suite (Dev)？**
不用。本插件就是新版的「文字演出」单独版，与旧版 Full Suite 共存。

**Q：为什么点「播放到房间」没反应 / 按钮是灰的？**
只有 DM 且在已打开场景时可以播放；玩家只能本地预览。若在编辑器打开期间切换了场景，已打开的编辑器可能会被关闭（这是上游行为），重新打开即可。另请确认扩展在房间中已启用。

**Q：玩家说看不到演出？**
确认玩家是「演出播放时已经在房间」的在线玩家；后加入者不会补播。确认玩家浏览器能加载扩展的 manifest 与页面（托管地址对玩家可达）。若使用 cloudflared 临时隧道，确认 DM 电脑上的服务和隧道仍在运行、URL 没变。

**Q：演出时玩家还能操作 token，正常吗？**
正常，这是本独立版的设定：玩家端画布不被遮盖（点击穿透），只有 DM 画面会拦截输入以便停止。若你希望所有观众都锁定画布，可告诉我，我可以加一个开关。

**Q：我想把「文字演出」加到旧版 Full Suite 的工具栏 / 按钮里，可以吗？**
可以，但需要修改旧版 Full Suite 源码并重新部署；本独立版采用独立入口，避免改动旧版。若需要，我可以再做一版集成补丁。

**Q：我能只在本地安装吗？**
可以，但 `http://localhost:4173/manifest.json` 只对你自己的浏览器有效，适合你一个人先试用编辑器和本地预览（见第 2 节方案 C）。想让房间里的玩家也看到演出，`localhost` 不行——玩家浏览器里的 `localhost` 指向的是玩家自己的电脑。此时可以让你的电脑用 cloudflared 临时隧道暴露成 HTTPS 地址（仍然是你的电脑本地托管，但玩家从公网可达；关电脑/关隧道就失效），或者把 `dist/` 上传到 GitHub Pages / 你的服务器。

**Q：能把压缩包发给每个玩家，让他们各自在本地安装吗？**
不建议，也基本不可行。Owlbear Rodeo 的扩展安装入口只接受 **manifest 的 URL**，不能上传 zip 或本地文件；即使每个玩家都在自己电脑上起了本地服务器并各自添加 `localhost` 的 manifest，房间里的扩展列表是由 DM 在创建/编辑房间时确定的，玩家进房后加载的是房间配置里的 manifest 地址，而不是玩家本地的副本，版本和地址还可能不一致。正确做法是：**DM 安装一次 + 房间启用一次；玩家什么都不用装。** 如果每个玩家都跑本地服务，反而需要每人装 Node、开终端、保持服务在线，且无法保证同步。

**Q：为什么 manifest 不是相对路径？**
Owlbear 官方文档只展示了根绝对 / 绝对 URL，相对路径解析行为没有保证。`pnpm build:deploy` 与 `release/` 里的部署包已按目标路径写好；`pnpm serve` 会在请求时自动改写。

**Q：可以自定义图标 / 名字吗？**
可以改 `public/icon.svg` 与 `public/manifest.json`；如果改名，请同步修改 `README` / `NOTICE` 中对应说明，并保持 `com.obr-text-effects/` 命名空间与版本号 ≤16 字符（OBR 对 manifest.version 有长度限制）。
