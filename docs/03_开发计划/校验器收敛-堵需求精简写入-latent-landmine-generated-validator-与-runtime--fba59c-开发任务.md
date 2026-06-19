---
doc_type: dev_task
task_id: subtask-db7c57fba59c
title: 校验器收敛：堵需求精简写入 latent landmine + generated-validator 与 runtime 对齐（M3）
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: medium
requirement_id: cmqi4j0np74f1d62fcdde18fc
section_id: pr7-validator-convergence
order: 7
implementation_owner: ccb_codex
dependencies: []
source_breakdown_draft: docs/.ccb/drafts/breakdown/cmqi4j0np74f1d62fcdde18fc.json
source_draft_hash: 79008aad5599c7ab9337a9ce6e5f7163400301d0fb80392b6546ae69a1a76e24
created_at: 2026-06-19T08:43:11.365Z
updated_at: 2026-06-19T11:50:51.552Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-cmqi4j0np74f1d62fcdde18fc","branch":"ccb/req-cmqi4j0np74f1d62fcdde18fc"}
---

# 校验器收敛：堵需求精简写入 latent landmine + generated-validator 与 runtime 对齐（M3）

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | 校验器收敛（M3，即 Y6 全收敛）：堵 requirement 精简写入的 latent landmine、让 generated-validator 与 runtime 对齐、修空对象合法的测试；保守优先。 |
| 需求来源 | cmqi4j0np74f1d62fcdde18fc |
| 本期范围 | pr7-validator-convergence · 校验器收敛：堵需求精简写入 latent landmine + generated-validator 与 runtime 对齐（M3） |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述

修复深审 **M3**（校验器收敛 —— 即 Y6 当时选"最小安全版"未做的全收敛）：消除 generated-validator 与 runtime 的潜在分歧，重点堵住"需求精简写入"这个最高风险 latent landmine。**保守优先：不确定就只加防护 + 文档化，不激进重写运行校验。** 在 ccb/req-（ffbbe08 之上）执行。

### 任务分解

1. **最高风险 latent（requirement-md-frontmatter）**：runtime `validateRequirementFrontmatter`（`lib/runtime/schema-validate.mjs:97-102`）无条件要 `analysis_input_hash` + `analysis_applied_at`，而 cancel/defer/reactivate 写的是 status-only 文档（`lib/capability-outcome/.../state-effects.mjs:99-103`，无 schemaName 故现在不触发）。给"需求生命周期精简写入"加防护：让该校验对 status-only / pre-analysis 文档不硬性要这两字段（区分 analysis-applied vs status-only 模式），**确保未来即便有人把 `schema_valid{requirement-md-frontmatter}` 接进需求 lifecycle policy 也不会把"分析前创建的需求"在取消/暂缓/重新激活时炸掉**。
2. **generated-validator 收敛**：让 `lib/anchor-dispatch/generated-validator.mjs` 真正消费 `max_bytes/max_depth` + `*_b64` ban；`lib/docs-structure-contract/generated-validator.mjs` 真正校验 `human_docs` 嵌套必填——与 runtime/schema 对齐。**不改其 ADR-0026 跨运行时基线用途**（Console 仍从 kernel schema 生成）。
3. **修测试**：`lib/generated/__tests__/generated-validators.test.mjs` 把"空对象 = 合法 docs-structure-contract"的断言改为反映 schema 必填（不再掩盖契约破损）。

### 验收标准

- [ ] 无 live 回归：分析已应用的需求 / 正常 draft 仍通过；status-only 写入正确放行。
- [ ] generated-validator 与 runtime 对同一输入判定一致（或差异有据且不在 live gate）。
- [ ] `node --test` 相关 plugin lib 测试全绿——**不要跑 su-oriel server test（清 dev.db）**；plugin lint 通过。

### 边界 / 不做项

不改 ADR-0026 跨运行时契约用途；保守优先，不激进重写运行时校验栈。owner：ccb_codex。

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
- Section: pr7-validator-convergence
- Owner: ccb_codex
- Priority: medium
- Dependencies: none
