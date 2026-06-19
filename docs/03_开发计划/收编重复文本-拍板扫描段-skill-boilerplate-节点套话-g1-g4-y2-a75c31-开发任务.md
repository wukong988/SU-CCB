---
doc_type: dev_task
task_id: subtask-4c2885a75c31
title: 收编重复文本：拍板扫描段 + SKILL boilerplate + 节点套话（G1+G4+Y2）
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: low
requirement_id: cmqi4j0np74f1d62fcdde18fc
section_id: pr2-dedup-shared-text
order: 2
implementation_owner: ccb_codex
dependencies: []
source_breakdown_draft: docs/.ccb/drafts/breakdown/cmqi4j0np74f1d62fcdde18fc.json
source_draft_hash: 62a8ada5eb3231390b3b9f5a69d099cef73fe938b4fe7e5a13f9f5fe7ce6e1dc
created_at: 2026-06-19T05:10:05.468Z
updated_at: 2026-06-19T05:39:08.551Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-cmqi4j0np74f1d62fcdde18fc","branch":"ccb/req-cmqi4j0np74f1d62fcdde18fc"}
---

# 收编重复文本：拍板扫描段 + SKILL boilerplate + 节点套话（G1+G4+Y2）

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | 拍板扫描段 4 份→单源并修悬空引用、15 份 SKILL boilerplate 抽共享、节点手册纯套话收敛；不改规则语义、不抽核心骨架。 |
| 需求来源 | cmqi4j0np74f1d62fcdde18fc |
| 本期范围 | pr2-dedup-shared-text · 收编重复文本：拍板扫描段 + SKILL boilerplate + 节点套话（G1+G4+Y2） |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述

**收编重复文本**（去重，不改任何规则语义）：G1 拍板扫描段、G4 SKILL boilerplate、Y2 节点手册套话。

### 任务分解

1. **G1 拍板扫描段**：`references/kernel/nodes/{dispatch,review,archive}.node.md` + `skills/su-materialize-requirement/SKILL.md` 四处逐字"拍板扫描约定 v1"段 + ~250 字符 rg pattern → 收敛到**单一 canonical 源**（在 kernel 建一处定义，如 `references/kernel/registries/paiban-scan-convention.md`），四处改为指向它；同时**修"§钉死物件 2"悬空引用**（让它指向真实定义，或就地写实——现全仓无此定义源）。
2. **G4 SKILL boilerplate**：15/18 `skills/*/SKILL.md` §4「Plugin 独立运行约定」里"定位上下文…先读 docs/00…"、"不调用 Console 业务写入接口"等逐字段 → 抽到共享段/统一引用。
3. **Y2 节点手册套话**：7 个 `*.node.md` 的**纯通用套话**（自检清单通用项、sc 兜底句等展示性样板）收敛；**核心规则保留每节点自包含**，不破坏"读一个文件懂一个节点"。

### 验收标准

- [ ] 四处拍板扫描段等价收敛为单一来源；`grep -rn 钉死物件` 不再悬空（指向真实定义）。
- [ ] SKILL boilerplate 单源；各 SKILL 语义不变（diff 仅去重）。
- [ ] 节点手册核心规则仍自包含；plugin lint 通过。

### 边界 / 不做项

只去重纯样板/重复段，**不改任何规则语义**；**不抽节点核心规则骨架**（保自包含，避免 agent 载入要拼文件）。

依赖：无。owner：ccb_codex。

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
- Section: pr2-dedup-shared-text
- Owner: ccb_codex
- Priority: low
- Dependencies: none
