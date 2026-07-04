---
doc_type: dev_task
task_id: subtask-b52c6454fa8c
title: kernel/plugin 数据契约
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: high
requirement_id: yhbwmdxilidcvp0eh4mcwhud
section_id: pr1-kernel-contract
order: 1
implementation_owner: ccb_codex
dependencies: []
source_breakdown_draft: docs/.ccb/drafts/breakdown/yhbwmdxilidcvp0eh4mcwhud.json
source_draft_hash: ae04a4ac75cf56695bcb0f1ca89e8eaed2681d6c23136a72b1f08921fa8390f8
created_at: 2026-06-22T12:35:17.945Z
updated_at: 2026-06-28T09:59:57.881Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-yhbwmdxilidcvp0eh4mcwhud","branch":"ccb/req-yhbwmdxilidcvp0eh4mcwhud"}
---

# kernel/plugin 数据契约

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | state-schema 加 risk_envelope 与 collaboration_profile 输出结构；plugin 新增 2 个 EventJournal 事件 payload 与 emit helper。 |
| 需求来源 | yhbwmdxilidcvp0eh4mcwhud |
| 本期范围 | pr1-kernel-contract · kernel/plugin 数据契约 |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述
定义本需求 kernel/plugin 侧的数据契约：state-schema 新增 risk_envelope 与 collaboration_profile 输出，plugin 新增两个事件的 payload 与 emit helper。
### 任务分解
- state-schema 加 risk_envelope：typed surface_ref（table/api/money_sink/permission_scope）+ 按面类型 close_evidence + status（open/partially_closed/closed）。
- state-schema 加 collaboration_profile 输出（ceremony_tier/classifier_coverage/pass/consult_required/semantic_overrides/artifact_minima/verification_minimum/risk_basis/negative_evidence/waivers）。
- plugin appendEvent 支持 collaboration_profile_decided（合并 risk_basis）与 risk_envelope_updated。
- 更新 state lint（lint_state.py）。
### 验收标准
- state-schema 校验通过；两个新事件经 appendEvent 可写、idempotency 正常；lint_state 对新字段不误报。
### 边界
仅 kernel/plugin 侧；Console 投影在 pr2；不实现 classifier/resolver 逻辑。
### 依赖与 owner
无依赖；owner ccb_codex，契约决策由 claude review。

## 三、执行顺序 / 里程碑

- 前置依赖: 无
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
- Section: pr1-kernel-contract
- Owner: ccb_codex
- Priority: high
- Dependencies: none
