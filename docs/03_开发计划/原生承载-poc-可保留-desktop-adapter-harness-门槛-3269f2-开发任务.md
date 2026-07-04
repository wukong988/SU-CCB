---
doc_type: dev_task
task_id: subtask-3a27533269f2
title: 原生承载 PoC + 可保留 desktop adapter/harness（门槛）
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: high
requirement_id: cmqnnllczcfb15e08bbbc6f87
section_id: pr1-native-bearer-poc
order: 1
implementation_owner: ccb_codex
dependencies: []
source_breakdown_draft: docs/.ccb/drafts/breakdown/cmqnnllczcfb15e08bbbc6f87.json
source_draft_hash: b9ae4b6126c05b5573277bb75db202c233835db434d1411276d73ccc66913615
created_at: 2026-06-21T14:49:58.313Z
updated_at: 2026-06-21T16:10:26.961Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-cmqnnllczcfb15e08bbbc6f87","branch":"ccb/req-cmqnnllczcfb15e08bbbc6f87"}
---

# 原生承载 PoC + 可保留 desktop adapter/harness（门槛）

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | 建 desktop/ 包骨架 + ServerProcessAdapter（默认 utilityProcess.fork，备选 ELECTRON_RUN_AS_NODE spawn）+ 可保留 smoke harness；验证选定机制下 node-pty 开 PTY、Prisma 查询、子进程 spawn、SIGTERM 优雅退出 四项并锁定机制。产物供后续 PR 复用，非 throwaway。 |
| 需求来源 | cmqnnllczcfb15e08bbbc6f87 |
| 本期范围 | pr1-native-bearer-poc · 原生承载 PoC + 可保留 desktop adapter/harness（门槛） |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述

为整个桌面化打地基并验证最大的不确定性：现有 server 重度依赖 node-pty（伪终端）、Prisma（原生 query engine）、tmux/ccbd（子进程），它们在 Electron 运行时下能否原样跑通是全局风险。本任务建一个**可保留的 desktop 骨架**（不是一次性 spike），用它验证选定的 server 子进程机制（默认 `utilityProcess.fork`，备选 `ELECTRON_RUN_AS_NODE` spawn）能否承载这四件事，并锁定机制供后续 PR 复用。

> 术语白话：node-pty＝Node 开真实终端(PTY)的原生库；Electron ABI＝Electron 内置 Node 的二进制接口，原生模块要按它重编；utilityProcess＝Electron 官方的 Node 子进程 API。

### 任务分解

1. 新建 `su-oriel/desktop/` 包骨架：`package.json`、最小 `main.ts`、`ServerProcessAdapter`（封装"用选定机制起 server child + 传 env + 探活 + SIGTERM 收尾"，二实现同接口）。
2. `ServerProcessAdapter` 默认 `utilityProcess.fork(server/dist/index.js)`；保留 `spawn(process.execPath, …, ELECTRON_RUN_AS_NODE=1)` 分支。
3. 写一个**可保留、可重复跑**的 smoke harness（无需加载真 UI）：在 Electron 运行时下经 adapter 起 server child，断言四项——node-pty 能开一个 PTY、Prisma 能做一次查询、能 spawn 一个 tmux/子进程、SIGTERM 后 server 优雅退出（PTY 被 killAll）。
4. 把"哪个机制通过/选定"写进 `desktop/README` 或代码注释，作为 PR2+ 既定前提。

### 验收标准

1. `desktop/` 骨架 + `ServerProcessAdapter` + smoke harness 落地，可重复运行。
2. 选定机制下四项断言全过：node-pty 开 PTY、Prisma 查询、子进程 spawn、SIGTERM 优雅退出。
3. 若默认 utilityProcess 任一项不过，切 spawn fallback 并记录原因；最终锁定一个机制。
4. 产物可被 PR2 直接复用（不丢弃重搭）。

### 边界 / 不做项

- 不加载真前端 UI、不接 DB userData、不做安全/打包（后续 PR）。
- 不追求穷举测试；四项 smoke 即门槛（测试保持轻量）。

> 来源：技术设计 td-bc6f87 五（PoC 门槛）/三（ServerProcessAdapter）+ Codex 协商 job_d96f50978387（PR1 应产可保留 harness 而非 throwaway）。

## 三、执行顺序 / 里程碑

- 前置依赖: 无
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
- Section: pr1-native-bearer-poc
- Owner: ccb_codex
- Priority: high
- Dependencies: none
