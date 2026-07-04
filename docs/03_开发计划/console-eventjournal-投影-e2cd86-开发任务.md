---
doc_type: dev_task
task_id: subtask-1a6c62e2cd86
title: Console EventJournal 投影
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: high
requirement_id: yhbwmdxilidcvp0eh4mcwhud
section_id: pr2-console-projection
order: 2
implementation_owner: ccb_codex
dependencies: [subtask-b52c6454fa8c]
source_breakdown_draft: docs/.ccb/drafts/breakdown/yhbwmdxilidcvp0eh4mcwhud.json
source_draft_hash: ae04a4ac75cf56695bcb0f1ca89e8eaed2681d6c23136a72b1f08921fa8390f8
created_at: 2026-06-22T12:35:17.945Z
updated_at: 2026-06-28T11:13:35.573Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-yhbwmdxilidcvp0eh4mcwhud","branch":"ccb/req-yhbwmdxilidcvp0eh4mcwhud"}
---

# Console EventJournal 投影

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | Console 承接 pr1 两个新事件：event types、Zod schema、projector、event-store contract 测试。 |
| 需求来源 | yhbwmdxilidcvp0eh4mcwhud |
| 本期范围 | pr2-console-projection · Console EventJournal 投影 |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述
Console 侧承接 pr1 的两个新事件，独立的严格契约面。
### 任务分解
- EVENT_JOURNAL_EVENT_TYPES 加 collaboration_profile_decided / risk_envelope_updated。
- Zod discriminated union schema 补两事件。
- projector 投影 + event-store contract 测试。
### 验收标准
- 两事件经 watcher/scan 可投影、不被 schema 拒；contract 测试通过。
### 边界
仅后端 schema/projector；前端可视化映射不在本任务（列为后续 follow-up）。
### 依赖与 owner
依赖 pr1（事件 payload 形态须先冻结）；owner ccb_codex。

## 三、执行顺序 / 里程碑

- 前置依赖: subtask-b52c6454fa8c
- 执行顺序: 按本任务分解完成实现、验证、回执。

## 四、进度记录

| 日期 | 完成内容 | 遇到问题 | 下一步 |
|------|----------|----------|--------|
| 2026-06-22 | 物化任务文档 | 无 | 等待 dispatch 派工 |

## 五、验收标准

- [ ] 完成 `spec_section_md` 定义的实现范围。
- [ ] 保持 dev_task frontmatter 状态机字段由流程命令维护。
- [ ] 完成必要验证，并在回执中说明测试命令与结果。

## 六、风险与注意

| 风险 / 注意 | 影响 | 处理 |
|------|------|------|
| 任务范围与需求或技术设计不一致 | 返工或越界实现 | 实施前回读需求、设计和本任务 spec_section_md |

## Materialization Context

- Requirement: yhbwmdxilidcvp0eh4mcwhud
- Section: pr2-console-projection
- Owner: ccb_codex
- Priority: high
- Dependencies: subtask-b52c6454fa8c
