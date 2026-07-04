---
doc_type: dev_task
task_id: subtask-e80ed17c8b60
title: L2-A：SQL/MyBatis/schema analyzer
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: high
requirement_id: yhbwmdxilidcvp0eh4mcwhud
section_id: pr5-l2-sql-schema
order: 5
implementation_owner: ccb_codex
dependencies: [subtask-b52c6454fa8c, subtask-8574342d9c2f]
source_breakdown_draft: docs/.ccb/drafts/breakdown/yhbwmdxilidcvp0eh4mcwhud.json
source_draft_hash: ae04a4ac75cf56695bcb0f1ca89e8eaed2681d6c23136a72b1f08921fa8390f8
created_at: 2026-06-22T12:35:17.945Z
updated_at: 2026-06-28T10:16:44.166Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-yhbwmdxilidcvp0eh4mcwhud","branch":"ccb/req-yhbwmdxilidcvp0eh4mcwhud"}
---

# L2-A：SQL/MyBatis/schema analyzer

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | SQL AST 辨 ALTER ADD NOT NULL DEFAULT/新唯一索引/约束，MyBatis XML 扫描；自带红线 fixture。 |
| 需求来源 | yhbwmdxilidcvp0eh4mcwhud |
| 本期范围 | pr5-l2-sql-schema · L2-A：SQL/MyBatis/schema analyzer |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述
L2 第一类 analyzer：SQL/MyBatis/schema，是 schema laundering 洞的专属验收面。
### 任务分解
- SQL AST：ADD-NULL=加法；ADD-NOT-NULL-DEFAULT/UNIQUE/constraint=standard；大表/在线迁移/回填/无 rollback/默认值改语义=full。
- MyBatis XML 扫描接入。
- 随包红线 fixture：ALTER ADD NOT NULL DEFAULT、新唯一索引 → 断言不得 lite。
### 验收标准
- 上述危险 DDL 全部不判 lite；红线 fixture 随包通过。
### 边界
只做 SQL/MyBatis/schema 面；route/签名在 pr6，sink-graph 在 pr7。
### 依赖与 owner
依赖 pr1、pr4；owner ccb_codex。

## 三、执行顺序 / 里程碑

- 前置依赖: subtask-b52c6454fa8c, subtask-8574342d9c2f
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
- Section: pr5-l2-sql-schema
- Owner: ccb_codex
- Priority: high
- Dependencies: subtask-b52c6454fa8c, subtask-8574342d9c2f
