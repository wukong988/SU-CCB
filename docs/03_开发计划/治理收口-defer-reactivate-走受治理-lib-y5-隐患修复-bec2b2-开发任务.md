---
doc_type: dev_task
task_id: subtask-e6a3febec2b2
title: ⚠️ 治理收口：defer/reactivate 走受治理 lib（Y5 隐患修复）
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: high
requirement_id: cmqi4j0np74f1d62fcdde18fc
section_id: pr5-governance-defer-reactivate
order: 5
implementation_owner: ccb_codex
dependencies: []
source_breakdown_draft: docs/.ccb/drafts/breakdown/cmqi4j0np74f1d62fcdde18fc.json
source_draft_hash: 62a8ada5eb3231390b3b9f5a69d099cef73fe938b4fe7e5a13f9f5fe7ce6e1dc
created_at: 2026-06-19T05:10:05.468Z
updated_at: 2026-06-19T06:20:42.068Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-cmqi4j0np74f1d62fcdde18fc","branch":"ccb/req-cmqi4j0np74f1d62fcdde18fc"}
---

# ⚠️ 治理收口：defer/reactivate 走受治理 lib（Y5 隐患修复）

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | 隐患修复：su-defer/su-reactivate 状态写入收口到受治理 lib（对齐 su-cancel），不再直接改 frontmatter/state。 |
| 需求来源 | cmqi4j0np74f1d62fcdde18fc |
| 本期范围 | pr5-governance-defer-reactivate · ⚠️ 治理收口：defer/reactivate 走受治理 lib（Y5 隐患修复） |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述

⚠️ **治理收口（隐患修复）**：让 `su-defer` / `su-reactivate` 的状态写入走**受治理 lib 路径**，对齐 `su-cancel`，不再直接改 frontmatter/state。对应 Y5。这是**安全隐患修复**（绕治理的状态写入可能漏审计/校验），不是纯清理。

### 任务分解

1. **现状**：`su-cancel` 经 `lib/requirement-cancel` → `applyCapabilityOutcome`（受治理 + CAS + EventJournal）；而 `su-defer`（SKILL.md:37）/ `su-reactivate`（SKILL.md:36）**直接写** frontmatter/state，绕过治理。
2. **收口**：复用已存在的受治理 capability 路径处理 defer/reactivate——`global.yaml` 已有 `requirement.defer` capability，Console `capability-outcome-policy.ts:144` 已含 `requirement.defer`，说明受治理路径已就位，缺的是 skill 改为调 lib。新增/接线 reactivate 对应 capability outcome（若缺则按 cancel/defer 模式补）。
3. skill 改为调 lib 受治理写入，**移除直接 fs.writeFile frontmatter/state**；保留审计（EventJournal）+ schema 校验 + CAS。

### 验收标准

- [ ] `defer`/`reactivate` 状态写入经受治理 lib + EventJournal；代码中无对 requirement md frontmatter / state 文件的直接 fs 写。
- [ ] 与 `su-cancel` 治理模式对齐；测试覆盖 defer/reactivate 受治理路径（含 CAS 冲突/guard）。
- [ ] Console 投影对 deferred/reactivated 正常；lib 测试全绿。

### 边界 / 不做项

只收口**状态写入路径**，不改 defer/reactivate 的业务语义、触发条件或级联行为。

依赖：无。owner：ccb_codex。priority：high（隐患）。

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
- Section: pr5-governance-defer-reactivate
- Owner: ccb_codex
- Priority: high
- Dependencies: none
