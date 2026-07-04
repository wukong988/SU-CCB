---
id: cmqnnllczcfb15e08bbbc6f87
title: UI界面做桌面级应用程序
doc_type: requirement
status: planning
created: 2026-06-21T10:38:31.523Z
analysis_input_hash: f721c5a375c42f1c65144737a9a7d81c8ed89e33e61c6600b15a51f1b8c1a7cd
analysis_applied_at: 2026-06-21T13:32:38.173Z
expression_spec: v1
---

> ⚠️ Requirement status canonical 在本 md，Console 仅投影展示。

## 需求描述

现在使用web端打包、版本、启动不方便。打算把oriel升级为桌面应用。
1. 先选择一个桌面级应用的 UI 框架
2. 做好相关核心逻辑、技术栈的兼容

## 原话（verbatim）

现在使用web端打包、版本、启动不方便。打算把oriel升级为桌面应用。
1. 先选择一个桌面级应用的 UI 框架
2. 做好相关核心逻辑、技术栈的兼容

## 二、背景与目标

**目标对齐**：su-oriel 是你自己的 CCB 本地控制台，现在是「web」+「server」两段分别启动（`pnpm dev:web` + `pnpm dev:server`），没有单一、带版本、能双击启动的产物 —— 打包、版本、启动都不顺手。本需求把它升级成**一个 Electron 桌面应用**：复用现有 React 前端 + Fastify/Prisma/node-pty server（不重写），由 Electron 把前端装进窗口、把 server 当子进程拉起，产出一个带版本号、点图标即开的桌面应用，替换现在的 web 跑法。

**模拟示例**：你在 Windows 桌面双击 su-oriel 图标 → WSLg（WSL 自带的 Linux 图形支持，能把 Linux 窗口显示到 Windows 桌面）弹出一个窗口（任务栏有它）→ 窗口里是现在这套控制台界面 → server 已在 WSL 里被自动拉起 → 打开某需求详情，里面的终端照常连到 WSL 的 tmux 跑。全程一次点击，不用手动起两个进程。

- **背景**：web 形态打包/版本/启动不方便；前端+后端要分别起；没有统一可分发、带版本的产物。
- **目标**：
  1. 单一 Electron 桌面应用：一次启动、一个窗口、内置 server。
  2. 整包一个版本号（不再分别对齐 web/server 版本）。
  3. Windows 桌面图标即开（经 WSLg），底层 server/tmux/agent 全在 WSL 不动。
  4. 复用现有 web+server，不重写核心逻辑。
  5. 完整迁移：全部页面可用 + 可分发安装器 + 退役旧 web 形态。

## 三、讨论与决策

本轮已拍板的关键决策（均经终端问答闭环）：

| 决策点 | 结论 | 理由（含否决） |
|---|---|---|
| UI 框架 | **Electron** | 要复用重 Node server（Fastify/Prisma/node-pty/tmux），Electron 主进程原生 Node 可直接复用；Tauri(Rust) 需把整个 Node server 当 sidecar 二进制打包，复杂得多。UI 观感由现有 React+CSS 决定、与框架无关，无审美层取舍。 |
| 交付形态 | **真桌面窗口** | 原话两次"桌面级应用程序"；否决"launcher+系统浏览器"（更省力但界面仍是浏览器、非真桌面应用）。 |
| 目标平台 | **B1：Linux/WSL 构建经 WSLg 显示在 Windows 桌面** | 用户要"先在 win 用"；但 server 深绑 Unix（tmux/unix socket/proc），原生 Windows 进程=运行时跨平台重构，故 defer。已核验本机 WSLg 启用。 |
| 交付边界 | **一步到位完整迁移** | 用户明确选；否决"先做兼容 spike"。执行顺序仍先打通 5 个未知数再铺全量（属拆分排序，不缩范围）。 |
| 承载方式 | **现有 su-oriel 仓内新增 `desktop/` 包** | 复用同仓 web+server，原地长出复用边界最简、不动 ADR-0042 四仓模型；否决新建独立仓库（无独立发布/分发诉求）。 |
| 分发范围 | **自用 / 已装 CCB+WSL 的机器** | 控制台脱离 CCB+WSL 无意义，目标机必然已装；故不做签名/公证、不打包外部依赖。 |

### 终端形态为什么不受影响（关键澄清）

终端本就是 server 端的，前端只是渲染器（node-pty = Node 起真实伪终端 PTY 的库）：

```
[xterm.js 前端]  ──按键──►  WebSocket  ──►  [server: node-pty + tmux]  ← 真终端在 WSL
   (只画)        ◄─输出帧──             ◄──        (slot-terminal.frame-stream)
```

前端（浏览器 / Electron 窗口）从不碰真 PTY，只渲染 server 推回的画面。只要 server 留在 WSL，换成 Electron 窗口对终端零影响。

## 四、功能 / 范围

本次为完整迁移，需做到：

### 4.1 Electron 桌面壳 + server 内嵌

| 项 | 说明 |
|----|------|
| 做什么 | 新增 `su-oriel/desktop/`（Electron 应用），启动时把 Fastify server 作为子进程拉起、把生产前端装进 BrowserWindow |
| 谁用 | 你（单用户本地控制台） |
| 怎么触发 | Windows 桌面/开始菜单图标，点击启动 |
| 前置条件 | 目标机已装 WSL + CCB + tmux + agent（claude/codex） |
| 预期结果 | 一个窗口出现在 Windows 桌面，控制台全功能可用，server 自动就绪 |

### 4.2 生产前端承载

| 项 | 说明 |
|----|------|
| 做什么 | 补齐前端生产打包（现 `web build` 只是 `tsc --noEmit`、无产物），让 Electron 能加载 |
| 预期结果 | 前端有真实可加载的生产产物，不依赖 Vite dev server |

### 4.3 全部页面在桌面跑通

| 项 | 说明 |
|----|------|
| 做什么 | overview/documents/tasks/requirements/runs/settings/anchors/ai-cli 等全部现有页面在 Electron 窗口里可用，终端 / AI CLI 的 WS 面跑通 |
| 预期结果 | 与现 web 形态等价的全功能 |

### 4.4 可分发安装器 + 退役 web 形态

| 项 | 说明 |
|----|------|
| 做什么 | 产出带版本号的安装/打包产物（面向自用机）；根命令从分别起 web+server 改为"起桌面应用"，旧纯浏览器跑法退役 |
| 预期结果 | 双击安装/启动，单一版本号；web 形态不再作为维护中的交付物 |

## 五、业务规则

| 编号 | 规则 | 说明 |
|------|------|------|
| R1 | server 仍留 WSL 运行 | tmux/ccbd/unix socket/proc 等 Unix 依赖不动，Electron 只做壳+前端 |
| R2 | 终端保持 server 端、WS 流式 | 前端只渲染，不在 Electron 进程里自起 PTY |
| R3 | 复用现有 web+server，不重写 | 桌面化是承载与启动方式变化，非业务逻辑改写 |
| R4 | 单一版本号 | 整包统一版本，替代分别对齐 web/server |

## 六、边界 / 不做项

- **不做**脱离 WSL 的原生 Windows 进程（=运行时跨平台重构，另立需求）。
- **不做**代码签名 / 公证 / 应用商店上架（自用，不对外公开分发）。
- **不打包** tmux/ccbd/ccb/claude/codex 等外部依赖进安装包（假定目标机已具备）。
- **不重写** server 核心逻辑、不改 Prisma schema 的业务语义（迁移不留旧兼容逻辑：要么迁到桌面承载、要么退役 web 形态，不长期维护双形态）。
- **不在本需求**做自动更新（auto-update）—— 会引入本地代码执行信任链，若要则单独决策。
- 数据模型 / API 端点 / 页面布局均沿用现有、无新增，故本需求不含九~十二章。

## 七、开放问题 / 假设

> 均为移交技术设计的技术项 / 已确认假设，无遗留待用户拍板项。

| 项 | 当前结论 / 倾向 |
|------|----------|
| 生产前端如何被 Electron 加载（file:// vs 内置静态 server） | 移交技术设计 |
| server 生命周期（fork 子进程 vs main 内 require；端口/就绪探测/退出清理） | 移交技术设计 |
| node-pty 等原生模块按 Electron ABI 重编 | 移交技术设计（现有 rebuild-node-pty-linux 为起点） |
| SQLite/Prisma 数据落点改到 Electron userData 可写路径 | 移交技术设计 |
| Electron 加载本地 server 的安全收口（nodeIntegration/contextIsolation、WS Origin/token、dev-token/固定端口收敛） | 移交技术设计（绑定约束） |
| WSLg 下 Electron 的 GPU/缩放/字体/剪贴板与启动入口（.desktop / Windows 快捷方式） | 移交技术设计 |
| 假定：目标机已装 WSL+CCB+tmux+agent | 已确认 |
| 假定：浏览器 dev 路径或许仍能跑，但不再作为维护交付物 | 已确认 |

## 八、拆分预览

粗切（顺序先 de-risk，再铺全量）：

1. **承载骨架**：`desktop/` 包脚手架 + 生产前端打包 + Electron 加载前端 + 把 server 当子进程拉起跑通（health / 项目列表）。
2. **运行时打通**：终端 WS 在窗口内跑通 + SQLite 落 userData + node-pty 按 Electron ABI 重编。
3. **安全收口**：nodeIntegration/contextIsolation + WS Origin/token + 去掉固定端口 / dev-token 裸奔。
4. **全量页面验收**：全部页面在桌面等价可用。
5. **打包分发**：带版本安装/打包产物 + Windows 桌面图标入口（WSLg）+ 退役 web 形态根命令。
6. **（顺带）macOS 构建**：同栈，仅原生模块按平台重编。

## 十三、风险

| 风险 | 概率 | 影响 | 缓解 |
|------|------|------|------|
| 生产前端缺打包产物（现 web build 只 tsc） | 高 | 桌面壳无内容可加载 | 拆分第 1 步先补前端生产打包 |
| node-pty 等原生模块 Electron ABI 不匹配 | 中 | 终端 / PTY 起不来 | 沿用 rebuild 脚本，接入 electron-rebuild |
| SQLite 仍写仓内只读路径 | 中 | 打包后无法写 DB | 改 userData 可写路径 |
| Electron 裸加载本地 server 扩大攻击面（dev-token/固定端口/开放 Origin） | 中 | 本地安全风险 | 安全收口列为绑定约束（拆分第 3 步） |
| WSLg 下 Electron 表现（GPU/缩放/字体） | 中 | 体验毛刺 | 早期在本机验证启动标志，必要时降级渲染 |
| "一步到位"范围大、易铺开失控 | 中 | 交付拖长 | 执行顺序强制先打通 5 个未知数再铺全量 |

## Claude 解读

把 su-oriel（CCB 本地控制台，现为 web + server 两段分别启动）升级为单一 Electron 桌面应用：复用现有 React 前端与 Fastify/Prisma/node-pty server（不重写），由 Electron 把前端装进窗口、把 server 当子进程拉起，产出一个带版本号、可双击启动的产物，替换现在分别起 `dev:web` + `dev:server` 的 web 形态。痛点是 web 形态的打包/版本/启动不方便。

框架选 Electron（非 Tauri，因要复用重 Node server；UI 观感由现有 React+CSS 决定、与框架无关）。平台走 B1：Linux/WSL 构建经 WSLg 显示在 Windows 桌面（满足"先在 Windows 用"的体感），server/tmux/ccbd/agent 全部留在 WSL 不动；macOS 顺带，脱离 WSL 的原生 Windows 进程不在本次。承载在现有 su-oriel 仓内新增 `desktop/` 包（不新建仓库）。本次为一步到位完整迁移（全部页面 + 可分发安装器 + 退役 web 形态），分发面向自用 / 已装 CCB+WSL 的机器。
## 歧义点

闭环拍板记录（均经终端问答确认）：

1. 交付形态 → 真 Electron 桌面窗口（非 launcher+浏览器）。理由：原话两次"桌面级应用程序"，要真窗口。
2. UI 框架 Electron vs Tauri → Electron。理由：要复用现有重 Node server（Fastify/Prisma/node-pty/tmux），Electron 主进程原生 Node 可直接复用；Tauri(Rust) 需把整个 Node server 当 sidecar 二进制按平台打包，复杂得多。UI 观感由现有 React+CSS 决定、与框架无关，无审美层取舍。
3. 目标平台 → B1：Linux/WSL 构建经 WSLg 显示在 Windows 桌面；server/tmux/agent 留 WSL 不动；macOS 顺带。理由：用户要"先在 win 用"，但 server 深绑 Unix（已核验 tmux×465、unix socket×276、/proc×9），原生 Windows 进程=运行时跨平台重构，故 defer。已核验本机 WSLg 启用（/mnt/wslg、DISPLAY=:0、WAYLAND_DISPLAY=wayland-0）。
4. 交付边界 → 一步到位完整迁移（全部页面 + 安装器 + 替换 web 形态），非先做 spike。理由：用户明确选一步到位。备注：执行顺序仍先打通 5 个未知数（生产前端承载 / server 生命周期 / 终端 WS / SQLite 可写路径 / node-pty ABI 重编）再铺全量，属任务拆分排序，不缩小交付范围。
5. 承载方式 → 现有 su-oriel 仓内新增 `desktop/` 包，不新建仓库/目录；旧 web 形态退役。理由：桌面应用复用同仓 web+server，原地长出复用边界最简、不动 ADR-0042 四仓模型；否决新建独立仓库（用户无独立发布/分发诉求）。
6. 分发范围 → 自用 / 已装 CCB+WSL 的机器；不做代码签名/公证/应用商店；安装包不打包 tmux/ccbd/ccb/claude/codex 等外部依赖（假定目标机已具备）。理由：CCB 控制台脱离 CCB+WSL 无意义，目标机必然已装。

移交技术设计的技术项（requirement 阶段不拍，technical_design 决策）：
- 生产前端承载方案：现 `web build` 仅 `tsc --noEmit`、无 vite 生产产物；需补真实前端打包并由 Electron 加载（file:// 还是内置静态 server）。
- server 生命周期：Electron main 以 fork 子进程 / main 内 require 方式拉起 Fastify，端口与就绪探测、退出清理。
- node-pty 等原生模块按 Electron ABI 重编（现有 postinstall 为 rebuild-node-pty-linux，起点）。
- SQLite/Prisma 数据落点：从仓内 prisma/dev.db 改到 Electron userData 可写路径。
- 安全收口：Electron 加载本地 server 的 nodeIntegration/contextIsolation、WS 的 Origin/token（现 dev-token/固定端口需收敛）。
- WSLg 运行细节：Electron 在 WSLg 下的 GPU/缩放/字体/剪贴板表现与启动入口（.desktop / Windows 快捷方式）。

无遗留待用户拍板项。
## 保真差异

与原话一致，无收窄。原话仅给方向（web 不便 → 升级桌面应用；step1 选框架、step2 做兼容），未定平台 / 边界 / 承载方式；以上均为本轮终端问答闭环补充，未改变原意。

一处澄清而非偏离：原话把"选 UI 框架"列为 step1，分析中确认框架选择（Electron）接近既定，真实工作量与风险落在本地运行时与分发编排（生产前端承载、原生模块重编、server 生命周期、SQLite 路径、安全收口），故文档据此组织重心，但未否定用户"选框架"诉求 —— 框架照样明确给出（Electron）。
