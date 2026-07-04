---
doc_type: dev_task
task_id: subtask-1d539603217c
title: collaboration.profile resolver
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: high
requirement_id: yhbwmdxilidcvp0eh4mcwhud
section_id: pr8-resolver
order: 8
implementation_owner: ccb_codex
dependencies: [subtask-b52c6454fa8c, subtask-0a08827558a6, subtask-8574342d9c2f, subtask-e80ed17c8b60, subtask-641cfafc7793, subtask-2271a48e287f]
source_breakdown_draft: docs/.ccb/drafts/breakdown/yhbwmdxilidcvp0eh4mcwhud.json
source_draft_hash: ae04a4ac75cf56695bcb0f1ca89e8eaed2681d6c23136a72b1f08921fa8390f8
created_at: 2026-06-22T12:35:17.945Z
updated_at: 2026-06-28T10:45:57.037Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-yhbwmdxilidcvp0eh4mcwhud","branch":"ccb/req-yhbwmdxilidcvp0eh4mcwhud"}
---

# collaboration.profile resolver

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | global.yaml 新 capability + 组装→option C 输出 + semantic_overrides 三型 + planned/actual 两次判定 + risk_envelope max/close + 写事件。 |
| 需求来源 | yhbwmdxilidcvp0eh4mcwhud |
| 本期范围 | pr8-resolver · collaboration.profile resolver |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述
组装层：把 classifier（L1+L2）与既有信号合成 collaboration_profile，是整套规则的执行中枢。
### 任务分解
- global.yaml 新 capability collaboration.profile（governance_critical）。
- resolver：既有信号 + touched_surfaces → ceremony_tier + 结构化字段（option C）。
- semantic_overrides 三型：consult_only / consult_plus_decision_record / tier_floor。
- planned + actual 两次判定；effective_tier = max(local, envelope open floor)；close 逻辑。
- 写 collaboration_profile_decided / risk_envelope_updated 事件。
### 验收标准
- 端到端：给定 diff+信号输出正确档位与策略字段；红旗/hard-list 走 tier_floor 不只 consult；两次判定背离能升档；envelope 未关闭则下游不降。
### 边界
不改节点 manifest（pr9）；不改 classifier 内部（pr4-7）。
### 依赖与 owner
依赖 pr1/pr3/pr4/pr5/pr6/pr7；owner ccb_codex，capability 决策由 claude。

## 三、执行顺序 / 里程碑

- 前置依赖: subtask-b52c6454fa8c, subtask-0a08827558a6, subtask-8574342d9c2f, subtask-e80ed17c8b60, subtask-641cfafc7793, subtask-2271a48e287f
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
- Section: pr8-resolver
- Owner: ccb_codex
- Priority: high
- Dependencies: subtask-b52c6454fa8c, subtask-0a08827558a6, subtask-8574342d9c2f, subtask-e80ed17c8b60, subtask-641cfafc7793, subtask-2271a48e287f
