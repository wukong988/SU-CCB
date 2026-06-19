---
doc_type: dev_task
task_id: subtask-f909944f99d0
title: skill 文档对齐：su-defer/su-reactivate 子任务口径 + 删重复样板（L1）
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: low
requirement_id: cmqi4j0np74f1d62fcdde18fc
section_id: pr8-defer-reactivate-doc-align
order: 8
implementation_owner: ccb_codex
dependencies: []
source_breakdown_draft: docs/.ccb/drafts/breakdown/cmqi4j0np74f1d62fcdde18fc.json
source_draft_hash: 79008aad5599c7ab9337a9ce6e5f7163400301d0fb80392b6546ae69a1a76e24
created_at: 2026-06-19T08:43:11.365Z
updated_at: 2026-06-19T11:50:51.943Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-cmqi4j0np74f1d62fcdde18fc","branch":"ccb/req-cmqi4j0np74f1d62fcdde18fc"}
---

# skill 文档对齐：su-defer/su-reactivate 子任务口径 + 删重复样板（L1）

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | skill 文档对齐（L1）：su-defer/su-reactivate 顶部去掉子任务宣称对齐正文、删 2 处残留重复样板；纯文档。 |
| 需求来源 | cmqi4j0np74f1d62fcdde18fc |
| 本期范围 | pr8-defer-reactivate-doc-align · skill 文档对齐：su-defer/su-reactivate 子任务口径 + 删重复样板（L1） |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述

修复深审 **L1**（skill 文档对齐）：su-defer / su-reactivate 顶部仍宣称支持子任务（task_id）但正文禁止 → 对齐；删 2 处残留的重复样板。**纯文档，无行为变更。** 在 ccb/req-（ffbbe08 之上）执行。

### 任务分解

1. **口径对齐**：`skills/su-defer/SKILL.md` 与 `skills/su-reactivate/SKILL.md` 的 description / 第 1 节意图 / 第 3 节触发约定（顶部）去掉"或子任务"/`task_id` 的宣称，或显式标注"子任务路径暂不支持（需补 `subtask.defer`/`subtask.reactivate` 契约后才开放）"，与正文"task_id 入口无 capability outcome、必须停止升级"一致。消除会诱导 agent 走死路的矛盾。
2. **删残留重复样板**：这两个 skill 的 §4 在"遵循 `…/plugin-independent-operation.md`"指针**之后又保留了整段被收敛的样板**（深审 finding：指针 + 全文副本并存）。删掉重复全文，对齐其它 13 个 skill 的"指针替换正文"做法。

### 验收标准

- [ ] 两 skill 顶部与正文对"子任务"的口径一致，无误导入口。
- [ ] §4 只剩指针、无重复全文（`grep "定位上下文时先读" skills/su-defer/SKILL.md skills/su-reactivate/SKILL.md` 各 0）。
- [ ] plugin lint 通过；`node --test` 两 skill 的测试绿。

### 边界 / 不做项

纯文档对齐，不改 defer/reactivate 的行为/触发/级联。owner：ccb_codex。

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
- Section: pr8-defer-reactivate-doc-align
- Owner: ccb_codex
- Priority: low
- Dependencies: none
