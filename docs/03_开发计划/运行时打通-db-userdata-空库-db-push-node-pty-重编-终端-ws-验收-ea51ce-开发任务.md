---
doc_type: dev_task
task_id: subtask-6c31d0ea51ce
title: 运行时打通：DB userData + 空库 db push + node-pty 重编 + 终端 WS 验收
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: high
requirement_id: cmqnnllczcfb15e08bbbc6f87
section_id: pr4-runtime-db-terminal
order: 4
implementation_owner: ccb_codex
dependencies: [subtask-8771cd47f424]
source_breakdown_draft: docs/.ccb/drafts/breakdown/cmqnnllczcfb15e08bbbc6f87.json
source_draft_hash: b9ae4b6126c05b5573277bb75db202c233835db434d1411276d73ccc66913615
created_at: 2026-06-21T14:49:58.313Z
updated_at: 2026-06-21T16:48:04.377Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-cmqnnllczcfb15e08bbbc6f87","branch":"ccb/req-cmqnnllczcfb15e08bbbc6f87"}
---

# 运行时打通：DB userData + 空库 db push + node-pty 重编 + 终端 WS 验收

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | DATABASE_URL 指 userData 绝对路径；首启空库 db push（先于 server，且确保打包态 Prisma engine 可用）；node-pty 按 Electron ABI 用 @electron/rebuild 重编、Prisma engine 经 binaryTargets+asarUnpack 带上；端到端验收窗口内终端连 WSL tmux。 |
| 需求来源 | cmqnnllczcfb15e08bbbc6f87 |
| 本期范围 | pr4-runtime-db-terminal · 运行时打通：DB userData + 空库 db push + node-pty 重编 + 终端 WS 验收 |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述

打通桌面态运行时三件事：DB 落到可写的 userData、原生模块按 Electron ABI 跑、终端真正连通。前置安全骨架（PR3）已就位，本 PR 才能端到端验收"窗口里开终端"。

> 术语白话：userData＝Electron 给每个应用的可写数据目录（打包后程序目录通常只读）；db push＝按 schema 在空库建表，不做数据迁移；binaryTargets＝告诉 Prisma 该带哪些平台的 query engine。

### 任务分解

1. DB→userData：desktop main 启动前 set `DATABASE_URL=file:<app.getPath('userData')>/oriel.db`（绝对路径）。
2. 首启初始化：DB 不存在时，**在 server child 启动前**跑空库 `db push` 建表（现 `index.ts` 顶层 import Prisma，空库无表会在后台查询炸）。**确保打包态有可用的 Prisma CLI/engine** —— 现 Prisma 是 server devDependency，打包需把 `schema.prisma` + generated client + query engine 一并带上，必要时用编程式 db push 而非依赖全局 CLI。
3. 原生模块：node-pty 按 **Electron ABI 用 `@electron/rebuild` 重编**；Prisma engine 走 `binaryTargets` + electron-builder `files`/`asarUnpack` 显式带上（与 node-pty 的 ABI 重编是两类问题，别混）。
4. 终端端到端验收：窗口里打开需求详情/slot 终端，确认 xterm 经同源 WS 连到 server child 的 node-pty（Origin 在白名单、带 token cookie）→ tmux 跑起来。

### 验收标准

1. DB 写入 `userData/oriel.db`；删库后重启能首启 `db push` 重建（可重建投影）。
2. node-pty 在 Electron ABI 下加载成功，能开 PTY。
3. `desktop:dev` 下窗口内终端连通、可交互（连到 WSL tmux）。
4. Prisma 查询在桌面态正常（engine 路径正确）。
5. **web-dev 模式回归不破（硬不变量）**：node-pty 的 Electron-ABI 重编**不得污染 web-dev 用的系统-Node 版** —— `pnpm dev:server`（系统 Node/tsx）下 node-pty 仍能加载、web 终端仍可用。做法择一并说明：desktop:dev 用独立 staging/拷贝重编、或 `rebuild:node`↔`rebuild:electron` 切换脚本且默认保系统 ABI、或两套 build 目录隔离；`pnpm install` 的 postinstall 默认产出系统-Node ABI（不默认 Electron 重编）。

### 边界 / 不做项

- 不做 Prisma 数据迁移/版本升级迁移（仅空库 db push；schema 变靠重建）。
- 不在真实数据上 `--accept-data-loss`。
- 不做 electron-builder 最终产物（PR6）。
- **桌面稳定前 web-dev 终端必须可用**：Electron-ABI 重编不得是把系统-Node node-pty 单向冲掉、不可逆的操作。

> 来源：技术设计 三/四/六/十 + Codex 协商 job_d96f50978387（db push 依赖打包态 Prisma CLI/engine 风险；坚持空库 db push 不混迁移）。

## 三、执行顺序 / 里程碑

- 前置依赖: subtask-8771cd47f424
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
- Section: pr4-runtime-db-terminal
- Owner: ccb_codex
- Priority: high
- Dependencies: subtask-8771cd47f424
