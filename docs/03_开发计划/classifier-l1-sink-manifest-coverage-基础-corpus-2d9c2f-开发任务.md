---
doc_type: dev_task
task_id: subtask-8574342d9c2f
title: classifier L1 + sink_manifest + coverage + 基础 corpus
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: high
requirement_id: yhbwmdxilidcvp0eh4mcwhud
section_id: pr4-classifier-l1-sink
order: 4
implementation_owner: ccb_codex
dependencies: [subtask-b52c6454fa8c]
source_breakdown_draft: docs/.ccb/drafts/breakdown/yhbwmdxilidcvp0eh4mcwhud.json
source_draft_hash: ae04a4ac75cf56695bcb0f1ca89e8eaed2681d6c23136a72b1f08921fa8390f8
created_at: 2026-06-22T12:35:17.945Z
updated_at: 2026-06-28T10:09:00.469Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-yhbwmdxilidcvp0eh4mcwhud","branch":"ccb/req-yhbwmdxilidcvp0eh4mcwhud"}
---

# classifier L1 + sink_manifest + coverage + 基础 corpus

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | L1 路径/diff 快判 + 项目级 sink_manifest schema + yudao 默认清单 + classifier_coverage 框架 + 基础 corpus fixture。 |
| 需求来源 | yhbwmdxilidcvp0eh4mcwhud |
| 本期范围 | pr4-classifier-l1-sink · classifier L1 + sink_manifest + coverage + 基础 corpus |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述
classifier 第一层（路径/diff 快判）+ 项目级 sink_manifest + coverage 框架 + 基础 corpus fixture。
### 任务分解
- L1：CREATE/ALTER-ADD-null/新 controller 文件=加法；ALTER-MODIFY/DROP、改 *-api、改现有方法签名=破旧→full-surface。
- sink_manifest schema（service/table/api/event/topic）+ yudao 默认清单。
- classifier_coverage skeleton：无法解析的面标 partial，floor=standard/full，绝不降 lite。
- 基础 corpus fixture（供 L2 analyzer 与 golden 复用）。
### 验收标准
- L1 加法/破旧分类正确；coverage=partial 时不降 lite；基础 corpus 跑通。
### 边界
只做 L1 与 manifest/coverage 框架；L2 语义分析在 pr5/pr6/pr7。
### 依赖与 owner
依赖 pr1；owner ccb_codex。

## 三、执行顺序 / 里程碑

- 前置依赖: subtask-b52c6454fa8c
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
- Section: pr4-classifier-l1-sink
- Owner: ccb_codex
- Priority: high
- Dependencies: subtask-b52c6454fa8c
