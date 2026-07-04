---
doc_type: dev_task
task_id: subtask-57527f4484a9
title: electron-builder 打包 + .desktop 入口 + 退役 web 形态
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: high
requirement_id: cmqnnllczcfb15e08bbbc6f87
section_id: pr6-package-and-retire-web
order: 6
implementation_owner: ccb_codex
dependencies: [subtask-f3f586f86f9f]
source_breakdown_draft: docs/.ccb/drafts/breakdown/cmqnnllczcfb15e08bbbc6f87.json
source_draft_hash: b9ae4b6126c05b5573277bb75db202c233835db434d1411276d73ccc66913615
created_at: 2026-06-21T14:49:58.313Z
updated_at: 2026-06-21T17:29:28.979Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-cmqnnllczcfb15e08bbbc6f87","branch":"ccb/req-cmqnnllczcfb15e08bbbc6f87"}
---

# electron-builder 打包 + .desktop 入口 + 退役 web 形态

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | electron-builder linux 产物（asarUnpack node-pty/.node 与 Prisma engine）+ .desktop 入口（WSLg 开始菜单）+ 单一版本号；root 命令以桌面为主形态，退役分别起 web-serving 的交付形态（dev 路径保留）。 |
| 需求来源 | cmqnnllczcfb15e08bbbc6f87 |
| 本期范围 | pr6-package-and-retire-web · electron-builder 打包 + .desktop 入口 + 退役 web 形态 |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述

产出可分发的带版本桌面产物，并把 web 形态正式退役。打包（asarUnpack 原生/engine、.desktop 入口、WSLg）是和页面验收不同的失败面，单独成 gate。

### 任务分解

1. electron-builder 配置：target linux（AppImage 或 dir）；`files` 带上 server/dist + web/dist + Prisma schema/generated/engine；对 node-pty 的 `.node` 与 Prisma engine 做 `asarUnpack`（或不打 asar）。
2. 入口：装 `.desktop` 条目，让 WSLg 在 Windows 开始菜单出现图标；产物带统一版本号（单一 version 源）。
3. 退役 web 形态：root 命令以"起桌面应用"为主形态；分别起 `dev:web`+`dev:server` 仍保留作开发用，但不再作为交付/分发形态（README/命令对齐）。
4. 端到端：双击产物 → WSLg 出窗 → 全页面 + 终端可用 → DB 写 userData。

### 验收标准

1. 产出带版本号的 linux 桌面产物；双击/启动后窗口出现在 Windows 桌面（WSLg）。
2. 打包态下 node-pty 与 Prisma engine 路径正确、终端与 DB 正常（非 dev 态也成立）。
3. `.desktop` 入口可用；单一版本号。
4. root 命令/README 以桌面为主形态，web 分别起的交付形态退役（dev 路径仍在）。

### 边界 / 不做项

- 不做代码签名 / 公证 / 应用商店、不做自动更新（需求已排除）。
- 不打包 tmux/ccbd/ccb/claude/codex（假定宿主已装）。
- 不含 macOS（PR7，需 mac 硬件 deferred）。
- **桌面稳定前不移除 web 跑法（硬不变量）**：退役仅改"主形态/默认命令/分发口径"，`dev:web`+`dev:server`（浏览器路径）必须保持可运行，直到桌面应用验证稳定；本任务不删除/禁用 web 启动路径。

> 来源：技术设计 八/九/十 + Codex 协商 job_d96f50978387（PR5 拆出打包 PR；打包失败面独立；分发体验不等于"已完成"）。

## 三、执行顺序 / 里程碑

- 前置依赖: subtask-f3f586f86f9f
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
- Section: pr6-package-and-retire-web
- Owner: ccb_codex
- Priority: high
- Dependencies: subtask-f3f586f86f9f
