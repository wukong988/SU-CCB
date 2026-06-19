---
doc_type: dev_task
task_id: subtask-1b050d090bab
title: 清旧 schema 标记/字段（Y3+Y4，先核验 Console）
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: medium
requirement_id: cmqi4j0np74f1d62fcdde18fc
section_id: pr3-purge-stale-schema
order: 3
implementation_owner: ccb_codex
dependencies: []
source_breakdown_draft: docs/.ccb/drafts/breakdown/cmqi4j0np74f1d62fcdde18fc.json
source_draft_hash: 62a8ada5eb3231390b3b9f5a69d099cef73fe938b4fe7e5a13f9f5fe7ce6e1dc
created_at: 2026-06-19T05:10:05.468Z
updated_at: 2026-06-19T05:46:42.361Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-cmqi4j0np74f1d62fcdde18fc","branch":"ccb/req-cmqi4j0np74f1d62fcdde18fc"}
---

# 清旧 schema 标记/字段（Y3+Y4，先核验 Console）

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | 清过期+倒挂的 v0.4 sunset 标记；删退役 Epic 字段 + migration_apply capability——先核验 Console 不在用再删，不过即停。 |
| 需求来源 | cmqi4j0np74f1d62fcdde18fc |
| 本期范围 | pr3-purge-stale-schema · 清旧 schema 标记/字段（Y3+Y4，先核验 Console） |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述

**清理旧 schema 标记与退役字段**（动公共 schema，**先核验 Console 再删**）。对应 Y3 + Y4。

### 任务分解

1. **Y3 过期/倒挂 sunset 标记**：`references/kernel/state-schema.yaml`（:80,326,338,846）、`references/kernel/registries/node-manifest-schema.yaml`（:54-60）里"v0.4 删除"标记 → 清除或更正（现 v1.2.1，且部分字段 `v050_new` 却写 v0.4 删，版本倒挂）。
2. **Y4 删退役 Epic 字段/capability**：`state-schema.yaml`（:277-324,987）的 `legacy_kind`/`legacy_parent_hint`/`migration_*`（7 字段）+ `global.yaml` 的 `migration_apply` capability。
   - **先核验门（三项，留 grep 证据）**：① Console `su-oriel/server/src/generated/capability-outcome-policy.ts` 不含 `migration_apply`；② Console indexer/投影不读这些字段；③ 跨三仓 grep 零代码引用（lib/skills/scripts + su-oriel + codex-skills）。
   - **任一核验发现外部在用 → 停、回报、不删。**

### 验收标准

- [ ] 三项核验通过并留证（grep 输出贴回执）。
- [ ] 清理后：plugin lint 通过；Console `cd su-oriel/server && pnpm generate:all` 重新生成无破坏；Console 投影回归正常。
- [ ] 3 份 Epic"已退役"文档（pr1 处理）与 schema 字段清理后口径一致。

### 边界 / 不做项

只清本任务列出的标记/字段；**不动 active schema 字段**；核验不过即停，不强删。⚠️ 本任务动公共 schema（必问 #4），由本草案用户审批授权 + 核验门双重保护。

依赖：无（但建议在 pr1 之后做，口径一致）。owner：ccb_codex。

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
- Section: pr3-purge-stale-schema
- Owner: ccb_codex
- Priority: medium
- Dependencies: none
