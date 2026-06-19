---
doc_type: dev_task
task_id: subtask-bd0960f96ed2
title: 登记一致性：reactivate 补进 lifecycle/transition-table + 删 Epic 残留 + no-op 测试（M1+M2+L2）
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: medium
requirement_id: cmqi4j0np74f1d62fcdde18fc
section_id: pr6-reactivate-registry-epic-cleanup
order: 6
implementation_owner: ccb_codex
dependencies: []
source_breakdown_draft: docs/.ccb/drafts/breakdown/cmqi4j0np74f1d62fcdde18fc.json
source_draft_hash: 79008aad5599c7ab9337a9ce6e5f7163400301d0fb80392b6546ae69a1a76e24
created_at: 2026-06-19T08:43:11.365Z
updated_at: 2026-06-19T11:50:51.161Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-cmqi4j0np74f1d62fcdde18fc","branch":"ccb/req-cmqi4j0np74f1d62fcdde18fc"}
---

# 登记一致性：reactivate 补进 lifecycle/transition-table + 删 Epic 残留 + no-op 测试（M1+M2+L2）

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | 登记一致性修复：reactivate 补进 requirement_lifecycle.yaml + transition-table、删 transition-table 的 Epic 旧协议残留、补 reactivate no-op 测试；纯登记/文档 + 1 测试，无运行时行为变更。 |
| 需求来源 | cmqi4j0np74f1d62fcdde18fc |
| 本期范围 | pr6-reactivate-registry-epic-cleanup · 登记一致性：reactivate 补进 lifecycle/transition-table + 删 Epic 残留 + no-op 测试（M1+M2+L2） |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述

修复深审 **M1 + M2 + L2**（登记一致性）：把 `requirement.reactivate` 补进 canonical 生命周期登记，清掉 transition-table 的 Epic 旧协议残留，补 reactivate no-op 专测。**纯 kernel 登记/文档 + 1 测试，无运行时行为变更**（reactivate 的 guard 逻辑深审已确认正确）。在专用插件空间 `su-ccb-claude-plugin-req-cmqi4j0np74f1d62fcdde18fc`（branch ccb/req-，ffbbe08 之上）执行。

### 任务分解

1. **M1-lifecycle**：`references/kernel/lifecycles/requirement_lifecycle.yaml` 加一条 transition（与 defer/cancel 同构），表达 `cancelled/deferred → planning`，trigger `user_reactivate`，引用 guard `requirement_reactivate_status_protection`。
2. **M1-table**：`references/kernel/registries/transition-table.md` 的 requirement 生命周期段加对应 reactivate 条目（对齐 §里 defer/cancel 的写法），标 guard。
3. **M2-epic**：删 `transition-table.md` §2.10「Epic lifecycle Transitions（v0.5.0）」整段（退役协议残留；Console 镜像此表）。删后跨仓 grep `epic__`/`epic_status`/`task.kind.*epic` 在 transition-table 应为 0、无其它处引用这些 epic transition id。
4. **L2-test**：`lib/requirement-cancel/__tests__/requirement-cancel.test.mjs` 补一条 reactivate-from-`planning` no-op 专测（对称已有的 defer-deferred no-op）。

### 验收标准

- [ ] `requirement_lifecycle.yaml` 与 `transition-table.md` 均含 reactivate transition；transition-table 无 Epic 段；`grep -nE "epic__|epic_status" transition-table.md` = 0。
- [ ] `python3 references/kernel/tools/lint_all.py` 通过；`node --test lib/requirement-cancel/__tests__/requirement-cancel.test.mjs` 全绿（含新 no-op）。
- [ ] reactivate 的 guard/policy/runtime 逻辑**未改动**（只补登记+测试）。

### 边界 / 不做项

不改 reactivate 的 guard/运行时行为（已正确）；不动其它 transition。owner：ccb_codex。

## 三、执行顺序 / 里程碑

- 前置依赖: 无
- 执行顺序: 按本任务分解完成实现、验证、回执。

## 四、进度记录

| 日期 | 完成内容 | 遇到问题 | 下一步 |
|------|----------|----------|--------|
| 2026-06-19 | 物化任务文档 | 无 | 等待 dispatch 派工 |

## 五、验收标准

- [ ] 完成 `spec_section_md` 定义的实现范围。
- [ ] 保持 dev_task frontmatter 状态机字段由流程命令维护。
- [ ] 完成必要验证，并在回执中说明测试命令与结果。

## 六、风险与注意

| 风险 / 注意 | 影响 | 处理 |
|------|------|------|
| 任务范围与需求或技术设计不一致 | 返工或越界实现 | 实施前回读需求、设计和本任务 spec_section_md |

## Materialization Context

- Requirement: cmqi4j0np74f1d62fcdde18fc
- Section: pr6-reactivate-registry-epic-cleanup
- Owner: ccb_codex
- Priority: medium
- Dependencies: none
