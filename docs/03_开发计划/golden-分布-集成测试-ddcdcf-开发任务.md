---
doc_type: dev_task
task_id: subtask-31047addcdcf
title: golden 分布 + 集成测试
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: medium
requirement_id: yhbwmdxilidcvp0eh4mcwhud
section_id: pr10-golden-integration
order: 10
implementation_owner: ccb_codex
dependencies: [subtask-e80ed17c8b60, subtask-641cfafc7793, subtask-2271a48e287f, subtask-1d539603217c]
source_breakdown_draft: docs/.ccb/drafts/breakdown/yhbwmdxilidcvp0eh4mcwhud.json
source_draft_hash: ae04a4ac75cf56695bcb0f1ca89e8eaed2681d6c23136a72b1f08921fa8390f8
created_at: 2026-06-22T12:35:17.945Z
updated_at: 2026-06-28T10:54:46.751Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-yhbwmdxilidcvp0eh4mcwhud","branch":"ccb/req-yhbwmdxilidcvp0eh4mcwhud"}
---

# golden 分布 + 集成测试

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | 真实 25-需求 corpus golden 分布回归（约 35% full）+ 两次判定背离 + risk_envelope 关闭集成用例。 |
| 需求来源 | yhbwmdxilidcvp0eh4mcwhud |
| 本期范围 | pr10-golden-integration · golden 分布 + 集成测试 |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述
集成与回归：把单 analyzer 红线之上的"整体分布"与"跨节点行为"锁死。
### 任务分解
- golden 分布断言（约 35% full / 30% standard / 35% lite），偏离报警。
- 两次判定：planned lite / actual 碰 money-sink → review 升档。
- envelope：建表 surface full → 用表仅在 close_evidence 齐时可 lite。
### 验收标准
- golden 分布在阈值内；两次判定与 envelope 用例全过。
### 边界
只做集成/golden；单 analyzer 红线已随 pr5/pr6/pr7。
### 依赖与 owner
依赖 pr5/pr6/pr7/pr8；owner ccb_codex。

## 三、执行顺序 / 里程碑

- 前置依赖: subtask-e80ed17c8b60, subtask-641cfafc7793, subtask-2271a48e287f, subtask-1d539603217c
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
- Section: pr10-golden-integration
- Owner: ccb_codex
- Priority: medium
- Dependencies: subtask-e80ed17c8b60, subtask-641cfafc7793, subtask-2271a48e287f, subtask-1d539603217c
