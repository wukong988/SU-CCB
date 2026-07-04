---
doc_type: dev_task
task_id: subtask-f3f586f86f9f
title: 全量页面桌面等价验收 + 自动化 smoke
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: medium
requirement_id: cmqnnllczcfb15e08bbbc6f87
section_id: pr5-desktop-equivalence-acceptance
order: 5
implementation_owner: ccb_codex
dependencies: [subtask-6c31d0ea51ce]
source_breakdown_draft: docs/.ccb/drafts/breakdown/cmqnnllczcfb15e08bbbc6f87.json
source_draft_hash: b9ae4b6126c05b5573277bb75db202c233835db434d1411276d73ccc66913615
created_at: 2026-06-21T14:49:58.313Z
updated_at: 2026-06-21T17:04:49.730Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-cmqnnllczcfb15e08bbbc6f87","branch":"ccb/req-cmqnnllczcfb15e08bbbc6f87"}
---

# 全量页面桌面等价验收 + 自动化 smoke

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | 逐页验收 overview/documents/tasks/requirements/sprints/runs/reconcile/settings/anchors/ai-cli 在桌面窗口与 web 态等价；终端/AI CLI/上传/扫描/节点动作可用；补可自动化 smoke + WSLg 手工清单。 |
| 需求来源 | cmqnnllczcfb15e08bbbc6f87 |
| 本期范围 | pr5-desktop-equivalence-acceptance · 全量页面桌面等价验收 + 自动化 smoke |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述

确认桌面态与现 web 态功能等价：所有页面在 Electron 窗口里都正常工作。把"页面功能验收"和"打包发布"（PR6）分开 —— 两者失败面不同（UI 行为 vs 打包/引擎/入口），混在一个 gate 里定位返工慢。

### 任务分解

1. 逐页验收：overview / documents / tasks / requirements（含详情、breakdown review）/ sprints / runs / reconcile / settings / anchors(slots) / ai-cli，在桌面窗口里功能与 web 态等价。
2. 终端 / AI CLI 的 WS 面、文件上传(multipart)、扫描触发、节点动作等交互在桌面态可用。
3. 能自动化的部分补 smoke（如经 adapter 起 server + 请求关键 `/api` + 一个 WS 握手）；不能自动化的（WSLg 真窗口观感）列**手工验收清单**。

### 验收标准

1. 上述全部页面在桌面窗口可正常加载与操作，无 web 态没有的回归。
2. 终端、AI CLI、上传、扫描、节点动作在桌面态可用。
3. 自动化 smoke 通过 + 手工 WSLg 清单走查通过。

### 边界 / 不做项

- 不做 electron-builder 产物 / .desktop / root 退役（PR6）。
- 不改页面交互（等价验收，不做 UI 增强）。
- 测试保持轻量：覆盖关键链路即可，不穷举每页每分支。

> 来源：技术设计 五（测试策略）+ Codex 协商 job_d96f50978387（PR5 拆为验收 / 打包两 PR）。

## 三、执行顺序 / 里程碑

- 前置依赖: subtask-6c31d0ea51ce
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
- Section: pr5-desktop-equivalence-acceptance
- Owner: ccb_codex
- Priority: medium
- Dependencies: subtask-6c31d0ea51ce
