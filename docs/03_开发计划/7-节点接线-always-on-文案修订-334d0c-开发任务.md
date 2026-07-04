---
doc_type: dev_task
task_id: subtask-fd8bf8334d0c
title: 7 节点接线 + always-on 文案修订
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: high
requirement_id: yhbwmdxilidcvp0eh4mcwhud
section_id: pr9-node-wiring
order: 9
implementation_owner: claude
dependencies: [subtask-1d539603217c]
source_breakdown_draft: docs/.ccb/drafts/breakdown/yhbwmdxilidcvp0eh4mcwhud.json
source_draft_hash: ae04a4ac75cf56695bcb0f1ca89e8eaed2681d6c23136a72b1f08921fa8390f8
created_at: 2026-06-22T12:35:17.945Z
updated_at: 2026-06-28T10:56:58.982Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-yhbwmdxilidcvp0eh4mcwhud","branch":"ccb/req-yhbwmdxilidcvp0eh4mcwhud"}
---

# 7 节点接线 + always-on 文案修订

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | 7 个 .node.md 声明式引用 collaboration.profile + 改'一律全套'旧文案，使各节点按 profile 调强度。 |
| 需求来源 | yhbwmdxilidcvp0eh4mcwhud |
| 本期范围 | pr9-node-wiring · 7 节点接线 + always-on 文案修订 |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | claude |

## 二、任务分解

### 任务概述
把 resolver 接到 7 个节点：声明式引用 + 修订 always-on 旧文案，让分级真正生效。
### 任务分解
- 7 节点 manifest 引用 collaboration.profile capability。
- 改 always-on 文案（仪式/产物/验证三类约束按档位条件化）；sc 保持全档恒做。
- 不降 governance_critical 语义。
### 验收标准
- Codex 跑 manifest lint（lint_state）+ simulate_node 通过；人读无"一律全套"残留；sc 仍恒做。
### 边界
只改 7 个 node manifest 文案/引用；不改 capability 定义（pr8）、不改 classifier。
### 依赖与 owner
依赖 pr8；owner claude（节点 manifest 写作 lane）；验收由 Codex 跑 lint/simulate 兜底。

## 三、执行顺序 / 里程碑

- 前置依赖: subtask-1d539603217c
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
- Section: pr9-node-wiring
- Owner: claude
- Priority: high
- Dependencies: subtask-1d539603217c
