---
id: td-bc6f87-oriel-electron-desktop
title: oriel Electron 桌面化 技术设计
doc_type: technical_design
requirement_id: cmqnnllczcfb15e08bbbc6f87
subject: su-oriel
expression_spec: v1
updated: 2026-06-21
---

# oriel Electron 桌面化 技术设计

> 一句话：su-oriel 仓内新增 `desktop/` 包，用 Electron 把现有 web+server 装成单一桌面应用（WSL 构建经 WSLg 显示在 Windows 桌面）｜ 最后更新: 2026-06-21
>
> **无独立 status** —— 跟随 `requirement_id` 指向的需求。

## 一、设计概述

**目标对齐**：把 su-oriel 从"分别起 web+server"升级成一个 Electron 桌面应用。Electron 主进程（在 WSL 里）拉起现有 Fastify server 作为子进程、开一个窗口加载它，产出带版本号、点图标即开的产物。核心策略：**让 Fastify 自己 serve 生产前端静态**，窗口 `loadURL http://127.0.0.1:<port>`，于是 `/api`+WS 全程同源、客户端 URL 零改。server/tmux/agent 全留 WSL，桌面壳只做"窗口 + 进程编排 + 打包"。

| 项 | 说明 |
|----|------|
| 名称 | su-oriel desktop（Electron 壳） |
| 核心职责 | 进程编排（拉起/守护 server child）+ 窗口承载 + 打包分发 |
| 设计原则 | 复用不重写 / 同源承载 / 进程隔离 / 可重建投影 / 安全默认 |
| 需求来源 | `docs/02_需求设计/ui界面做桌面级应用程序-bc6f87-需求.md` |
| 覆盖范围 | desktop 包、server 加静态承载、web 加生产构建、打包配置 |
| 不覆盖 | server 业务逻辑改写、Prisma schema 变更、原生 Windows 进程、自动更新、代码签名 |

## 二、方案与架构

```
┌─ Windows 桌面（WSLg 投影）──────────────────────────────────┐
│  [su-oriel 图标]  ←—— .desktop 入口                          │
│  ┌──────────────── WSL (Linux) ──────────────────────────┐  │
│  │  Electron main (desktop/)                              │  │
│  │   1. 分配空闲随机端口 P + 生成 per-run token T          │  │
│  │   2. 设 env(PORT/HOST/DATABASE_URL=userData/...         │  │
│  │      CCB_PROJECT_ROOT/CCB_CORS_ALLOWED_ORIGINS/token)   │  │
│  │   3. 首启缺库 → prisma db push 建表                      │  │
│  │   4. ServerProcessAdapter 拉起 server child ────────┐   │  │
│  │   5. 轮询 /api/health 判 ready                       │   │  │
│  │   6. BrowserWindow loadURL http://127.0.0.1:P       │   │  │
│  │      (contextIsolation:true, nodeIntegration:false) │   │  │
│  │   7. quit → SIGTERM child（优雅杀 PTY）              │   │  │
│  │                                                     ▼   │  │
│  │  Fastify server child（逻辑不变 + 新增静态承载）          │  │
│  │   ├─ /api ...（投影/触发，原样）                         │  │
│  │   ├─ /ws/... , /api/slot-terminal/ws（同源，原样）       │  │
│  │   ├─ @fastify/static → web/dist（新增）                 │  │
│  │   ├─ SPA fallback（GET/HEAD·非 api·非 ws·Accept html）  │  │
│  │   └─ node-pty + tmux + ccbd + agent（留 WSL，不动）      │  │
│  └────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
```

| 关键原则 | 为什么 |
|---|---|
| 同源承载（server serve static） | web 全程相对 `/api` + WS 用 `window.location.host`；同源则客户端零改、无跨域面 |
| server 作子进程 | 保持现有进程模型/信号/PTY 子树；崩溃隔离；复用 `node dist/index.js` |
| DB = 可重建投影 | userData 持久但无珍贵数据；schema 变即从 docs 重建，不做数据迁移 |
| 安全默认 | 随机端口 + origin 白名单 + per-run token；server 维持 loopback |
| web 共存（桌面稳定前） | 迁移期 web-dev（`dev:web`+`dev:server`）全程可用；安全/原生强化仅经桌面 env 门控、不污染 web-dev；桌面验证稳定前不移除 web 跑法 |

**与现有系统的关系 / 边界**：

| 涉及模块 | 本设计如何动它 | 保留 / 不动什么 |
|---|---|---|
| `server/src/app.ts` | 加 @fastify/static + SPA fallback（仅 build 存在时挂载）；桌面 origin 纳入白名单；API/WS 加 token 校验 | 现有路由、投影、PTY、watcher 逻辑不动 |
| `web` | `build` 加真 `vite build`（产 dist）；保留 `tsc` 作 typecheck | 组件、API client、WS client 不动（同源） |
| `server` DB | DATABASE_URL 改由 env 指 userData 绝对路径 | `schema.prisma` 不动 |
| `desktop/`（新增） | Electron main + adapter + 打包配置 | — |

## 三、关键决策与取舍

- **前端承载**：选 **server-serve-static**（@fastify/static + 保守 SPA fallback）；否决 `file://`（破同源、需绝对 baseURL + CORS + WS host fallback，改动更大、攻击面更广）。
- **server 运行机制**：选 **ServerProcessAdapter（默认 `utilityProcess.fork`，保留 `ELECTRON_RUN_AS_NODE` spawn fallback）**；否决 main 内 `require`（现 `index.ts` 有 `process.exit`/信号/PTY 全局态，耦合过高、崩溃连带窗口）。机制最终以 PoC 实测 node-pty/Prisma/tmux/SIGTERM 四项为准。
- **DB 持久化 / 迁移**（用户已确认）：首启 `db push` 到 userData；**可重建投影**，schema 变从 docs 重建，不引入 Prisma 数据迁移、不在真实数据 `--accept-data-loss`。
- **桌面安全**（用户已确认）：**随机端口 + 桌面 origin 进白名单（强制 —— 否则 slot-terminal WS 的 Origin 校验会拒掉、终端瘫痪）+ per-run 本地 token（API/WS 校验，同源自动带）**；server 维持 loopback。
- **原生模块**：node-pty 按 **Electron ABI 用 @electron/rebuild 重编**；Prisma engine 是**另一套问题** —— 靠 `binaryTargets` + 打包 `.prisma/client`/`@prisma/engines` + `asarUnpack`/显式 engine path，不是 rebuild 能解决。
- **打包**：electron-builder，target linux（AppImage/dir），WSL 跑、WSLg 显示；单一版本号。macOS 后续同配置仅重编原生。

## 四、核心流程 / 逻辑

**启动时序（端到端走查）**：

```
点击图标 → Electron main 启动
  → 分配空闲端口 P + 生成 token T
  → 解析 CCB_PROJECT_ROOT（userData 设置 / 上次 / 启动 cwd）
  → DB = userData/oriel.db；不存在 → prisma db push 建表（先于 server）
  → ServerProcessAdapter.start(env={PORT:P, HOST:127.0.0.1,
      DATABASE_URL:file:userData/oriel.db, CCB_PROJECT_ROOT,
      CCB_CORS_ALLOWED_ORIGINS:http://127.0.0.1:P, CCB_DESKTOP_TOKEN:T})
  → 轮询 GET /api/health（带 token）直到 200 或超时
  → BrowserWindow.loadURL(http://127.0.0.1:P)（注入 token：cookie/查询参）
  → 用户操作；/api 与 /ws/slot-terminal 同源直达 server child
退出 → before-quit → SIGTERM child → server killAll PTY + 优雅关闭 → 窗口关
```

**模拟示例**：用户点图标 → main 选到端口 47913、生成 token → 发现 userData 无 DB → 跑 db push 建表 → fork server child（监听 127.0.0.1:47913）→ /api/health 返 200 → 开窗加载 `http://127.0.0.1:47913` → 进需求详情 → xterm 用 `window.location.host`(127.0.0.1:47913) 连 `ws://.../api/slot-terminal/ws`（Origin=`http://127.0.0.1:47913` 在白名单内、带 token）→ 终端连到 WSL tmux。

| 处理规则 | 怎么保证 |
|---|---|
| ready 判定 | 轮询 `/api/health`（不靠日志字符串） |
| SPA fallback 不误伤 | 仅 `GET/HEAD` + 非 `/api` + 非 `/ws` + 无 `Upgrade` + `Accept: html` → index.html |
| DB 先于 server | db push 在 `adapter.start` 之前同步完成（避免顶层 Prisma 空表查询炸） |
| 优雅退出 | SIGTERM；现有 SIGTERM handler 已 killAll PTY |
| 单实例 | `app.requestSingleInstanceLock`（防多端口/多 server 实例） |

## 五、测试策略

- [ ] 单元：端口分配、token 生成、env 组装、DB 路径解析、ready 探测、SPA-fallback 判定函数
- [ ] 集成：起 server child → /api/health 200、/api 正常、静态 index.html 命中、SPA fallback 不误伤 /api、桌面 origin 的 WS 握手通过 + token 校验
- [ ] 原生 PoC（**第一个任务·门槛**）：utilityProcess 下 node-pty 开 PTY、Prisma 查询、tmux/ccbd spawn、SIGTERM 优雅退出 全过；不过则切 spawn fallback
- [ ] 端到端（手工 / WSLg）：打包产物双击 → 窗口出 → 项目加载 → 终端连通 → DB 写 userData
- [ ] 回归：dev（`pnpm dev:web`+`dev:server`）路径不受 static 挂载影响（无 build 目录时不挂载）

## 六、数据设计

无 schema 变更。仅 DB 文件落点变化：

| 项 | 现状 | 桌面态 |
|---|---|---|
| DATABASE_URL | `file:./prisma/dev.db`（相对） | `file:<userData>/oriel.db`（绝对，env 注入） |

DB 为可重建投影；schema 变 → 重建（空库 db push）而非数据迁移。

## 七、接口设计

无对外公共 API 变更。新增 / 约定：

| 端点 | 方法 | 作用 | 认证 |
|---|---|---|---|
| /api/health | GET | ready 探测（main 轮询；已存在则复用，否则新增） | token |
| /（及前端路由） | GET | 静态前端 + SPA fallback | token（同源 cookie） |

slot-terminal / ai-cli 的 WS 路径不变。

## 八、文件结构 / 变更清单

```
su-oriel/
├── desktop/                       [NEW] Electron 包
│   ├── src/main.ts                主进程：端口/token/env/db-push/adapter/window/quit
│   ├── src/server-process-adapter.ts  utilityProcess.fork（+ spawn fallback）
│   ├── src/preload.ts             最小 preload（注入 token；renderer 不开 node）
│   ├── electron-builder.yml       linux target + asarUnpack(engine/.node) + files
│   └── package.json
├── server/src/app.ts              [MODIFY] @fastify/static + 保守 SPA fallback（建存在才挂）+ 桌面 origin 白名单 + token 校验
├── web/package.json               [MODIFY] build 加 vite build（保留 tsc 作 typecheck）
├── pnpm-workspace.yaml            [MODIFY] 纳入 desktop
└── package.json                   [MODIFY] desktop:dev / desktop:build 命令；桌面为主形态
```

## 九、依赖与配置

| 依赖 | 用途 | 许可 |
|---|---|---|
| electron | 桌面运行时 | MIT |
| electron-builder | 打包 | MIT |
| @electron/rebuild | node-pty 按 Electron ABI 重编 | MIT |
| @fastify/static | server 服务生产前端 | MIT |

| 配置 key | 默认 | 说明 |
|---|---|---|
| PORT | main 随机分配 | server 监听端口 |
| HOST | 127.0.0.1 | loopback |
| DATABASE_URL | `file:<userData>/oriel.db` | 桌面 DB 落点 |
| CCB_PROJECT_ROOT | userData 设置 / 上次 / cwd | 被观测项目根 |
| CCB_CORS_ALLOWED_ORIGINS | `http://127.0.0.1:<port>` | 含桌面 origin（CORS + WS Origin 校验） |
| CCB_DESKTOP_TOKEN | per-run 随机 | API/WS 本地 token |

## 十、迁移影响与风险

- **受影响**：`server/src/app.ts`（additive）、web build 脚本、新增 desktop 包、root workspace/命令。
- **打法**：全部 additive + 守卫（static 仅 build 存在挂载；token/origin 仅桌面 env 生效）；dev/test 路径不受影响。先做原生 PoC 门槛任务，过了再铺全量。
- **回滚 / 恢复**：不发 desktop 即可；server 的 static 挂载无 build 目录时自然 inert；DB 在 userData 独立，删了重建。

| 风险 | 概率 | 影响 | 缓解 |
|---|---|---|---|
| slot-terminal WS Origin 拒桌面端 | 高（不处理必现） | 终端瘫痪 | 桌面 origin 强制进白名单（已纳入设计） |
| utilityProcess 下 node-pty/Prisma 不稳 | 中 | server 起不来 / 终端废 | ServerProcessAdapter + spawn fallback + PoC 门槛 |
| Prisma engine 打包丢失 / 路径错 | 中 | DB 查询炸 | binaryTargets + asarUnpack + 显式 engine path |
| 首启 db push 时机错（顶层 Prisma 空表） | 中 | 启动失败 | db push 严格先于 server child |
| WSLg 渲染（GPU/缩放/字体） | 中 | 体验毛刺 | 早测启动 flag；必要时降级渲染 |
| 把分发体验当"已完成" | 中 | 高估完成度 | 安装器只算"带版本产物 + 入口"；WSLg UX polish 单列 |

## 变更记录

| 日期 | 版本 | 变更 |
|---|---|---|
| 2026-06-21 | v1.0 | 初版（Electron 桌面化方案；Claude/Codex 两轮协商 + 用户拍板 DB/安全方向） |
