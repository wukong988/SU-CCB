---
doc_type: dev_task
task_id: subtask-0a08827558a6
title: traceability-policy 与 artifact_minima
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: medium
requirement_id: yhbwmdxilidcvp0eh4mcwhud
section_id: pr3-traceability-policy
order: 3
implementation_owner: claude
dependencies: []
source_breakdown_draft: docs/.ccb/drafts/breakdown/yhbwmdxilidcvp0eh4mcwhud.json
source_draft_hash: ae04a4ac75cf56695bcb0f1ca89e8eaed2681d6c23136a72b1f08921fa8390f8
created_at: 2026-06-22T12:35:17.945Z
updated_at: 2026-06-28T10:36:34.484Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-yhbwmdxilidcvp0eh4mcwhud","branch":"ccb/req-yhbwmdxilidcvp0eh4mcwhud"}
---

# traceability-policy 与 artifact_minima

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | 立 kernel reference（借 R2 模式、不升格 R2），冻结各产物 artifact_minima 字段名与下限，供 pr8/pr9 引用。 |
| 需求来源 | yhbwmdxilidcvp0eh4mcwhud |
| 本期范围 | pr3-traceability-policy · traceability-policy 与 artifact_minima |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | claude |

## 二、任务分解

### 任务概述
立 references/kernel/traceability-policy.md，借 document-expression-spec R2 的"自适应+显式豁免"模式（不升格 R2），定义各产物 artifact_minima 字段名与下限。
### 任务分解
- 写 traceability-policy reference：可追溯骨架字段、各产物（requirement/technical_design/dev_task/review/archive）下限、waiver/negative_evidence 格式、skip_with_provenance。
- 冻结 artifact_minima 字段名（供 pr8 resolver、pr9 节点文案引用）。
### 验收标准
- reference 自洽；artifact_minima 字段名稳定、被 pr8/pr9 引用无歧义。
### 边界
只写策略文档，不改 R2，不写 resolver 代码。
### 依赖与 owner
无前置依赖，但 pr8/pr9 依赖其字段名（须先于二者冻结）；owner claude（kernel reference 写作 lane）。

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
- Section: pr3-traceability-policy
- Owner: claude
- Priority: medium
- Dependencies: none
