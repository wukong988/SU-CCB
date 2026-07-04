---
doc_type: dev_task
task_id: subtask-2cb37df0860c
title: 生产前端承载 + desktop 开窗骨架
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: high
requirement_id: cmqnnllczcfb15e08bbbc6f87
section_id: pr2-prod-frontend-hosting
order: 2
implementation_owner: ccb_codex
dependencies: [subtask-3a27533269f2]
source_breakdown_draft: docs/.ccb/drafts/breakdown/cmqnnllczcfb15e08bbbc6f87.json
source_draft_hash: b9ae4b6126c05b5573277bb75db202c233835db434d1411276d73ccc66913615
created_at: 2026-06-21T14:49:58.313Z
updated_at: 2026-06-21T16:18:40.890Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-cmqnnllczcfb15e08bbbc6f87","branch":"ccb/req-cmqnnllczcfb15e08bbbc6f87"}
---

# 生产前端承载 + desktop 开窗骨架

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | web 补真 vite build（保留 tsc 作 typecheck）；server app.ts 加 @fastify/static + 保守 SPA fallback（仅 build 存在挂载、API/WS 先注册）；desktop main 用 adapter 起 server child 并开窗 loadURL 同源；root workspace + desktop:dev。验收限静态承载+开窗+/api，不下探 DB/native。 |
| 需求来源 | cmqnnllczcfb15e08bbbc6f87 |
| 本期范围 | pr2-prod-frontend-hosting · 生产前端承载 + desktop 开窗骨架 |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述

让桌面壳能显示真实界面：现在 web 没有生产产物（`build` 只是 `tsc --noEmit`），server 也不 serve 静态。本任务补齐"生产前端 + server 静态承载 + 开窗加载"，跑通"打开桌面应用 → 看到真 UI → /api 通"。客户端因全程同源 `/api` 而零改。

> 术语白话：SPA fallback＝单页应用刷新某前端路由(如 /requirements/x)时，server 把非 /api 的页面请求都回 index.html，交给前端路由处理。

### 任务分解

1. web：`build` 加真 `vite build`（产 dist），`tsc --noEmit` 保留作 typecheck（拆成 typecheck + build 两步）；确认 web 根有 index.html 入口。
2. server `app.ts`：注册 `@fastify/static` 指向 web 构建产物；加**保守 SPA fallback** —— 仅 `GET/HEAD`、非 `/api`、非 `/ws`、无 `Upgrade` 头、`Accept` 含 html 才回 index.html；**API/WS 路由先于 static 注册**。该挂载**仅当构建产物目录存在时生效**（dev/test 无产物时不挂载，不影响现有路径）。
3. desktop `main.ts`：用 PR1 的 adapter 起 server child（暂用默认端口，安全在 PR3），探活后 `BrowserWindow.loadURL` 同源地址。
4. root：`pnpm-workspace` 纳入 desktop；加 `desktop:dev` 命令（构建 web+server → 起 Electron）。

### 验收标准

1. `pnpm desktop:dev` 打开一个窗口，显示真实控制台 UI（非空白、非 dev server）。
2. overview/项目列表经 `/api` 正常加载；前端路由刷新不 404（SPA fallback 生效）。
3. `/api` 与 `/ws` 请求不被 static/fallback 误吞。
4. 无构建产物时（纯 dev）现有 `pnpm dev:web`/`dev:server` 路径不受影响。

### 边界 / 不做项

- 不碰 DB userData / 原生模块重编 / 终端 WS 验收（PR4）。
- 不做随机端口 / origin 白名单 / token（PR3）。
- 不改任何前端组件/交互（UI 原样复用）。

> 来源：技术设计 二/三/八 + Codex 协商 job_d96f50978387（PR2 限定为静态承载+开窗+/api，不下探 DB/native）。

## 三、执行顺序 / 里程碑

- 前置依赖: subtask-3a27533269f2
- 执行顺序: 按本任务分解完成实现、验证、回执。

## 四、进度记录

| 日期 | 完成内容 | 遇到问题 | 下一步 |
|------|----------|----------|--------|
| 2026-06-21 | 物化任务文档 | 无 | 等待 dispatch 派工 |

## 五、验收标准

- [ ] 完成 `spec_section_md` 定义的实现范围。
- [ ] 保持 dev_task frontmatter 状态机字段由流程命令维护。
- [ ] 完成必要验证，并在回执中说明测试命令与结果。

## 六、风险与注意

| 风险 / 注意 | 影响 | 处理 |
|------|------|------|
| 任务范围与需求或技术设计不一致 | 返工或越界实现 | 实施前回读需求、设计和本任务 spec_section_md |

## Materialization Context

- Requirement: cmqnnllczcfb15e08bbbc6f87
- Section: pr2-prod-frontend-hosting
- Owner: ccb_codex
- Priority: high
- Dependencies: subtask-3a27533269f2
