---
doc_type: dev_task
task_id: subtask-0bcff36c5699
title: 真浏览器+真 Claude 亲自验收滚轮滚历史 + 回归
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: high
requirement_id: cmqnu036df337eae0ab6d7289
section_id: pr2-browser-acceptance
order: 2
implementation_owner: claude
dependencies: [subtask-ab6f631fb0f5]
source_breakdown_draft: docs/.ccb/drafts/breakdown/cmqnu036df337eae0ab6d7289.json
source_draft_hash: 07e4a154b5e7756fe14a8bd2c0fc682c1671db1085775c7cf9c719bc2836d4f2
created_at: 2026-06-21T16:56:36.562Z
updated_at: 2026-06-22T03:38:14.390Z
updated_by: ai_session
code_workspace: {"path":"../SU-CCB-req-cmqnu036df337eae0ab6d7289","branch":"ccb/req-cmqnu036df337eae0ab6d7289"}
---

# 真浏览器+真 Claude 亲自验收滚轮滚历史 + 回归

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | rebuild+重启后真浏览器（非 mock）+真 Claude 亲验：滚轮滚 Claude 对话历史（看 Jump to bottom）+回归（拖动复制照旧/Codex+shell tab 不变/Shift+wheel 超高 pane 本地滚）。owner=claude（spike 替身 pane 教训）；回执记构建版本/重启/浏览器/目标 pane/mouse flags/Jump to bottom/回归。 |
| 需求来源 | cmqnu036df337eae0ab6d7289 |
| 本期范围 | pr2-browser-acceptance · 真浏览器+真 Claude 亲自验收滚轮滚历史 + 回归 |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | claude |

## 二、任务分解

### 任务概述

在**真浏览器 + 真 Claude** 上把"滚轮能滚 Claude 历史"亲自验收，并确认没碰坏拖动复制和其它 tab。spike 只在 tmux 层验过转发链；UI 层是否如预期、有没有回归，必须实机走查 —— 这一步由 **Claude 亲自把关**（上次 Codex 的 spike 测到 QZLINE 替身 pane、又非 rebuild 态导致误判，这类真机验收最易踩坑）。

### 任务分解

1. **rebuild + 重启 server**，真浏览器（非 headless / 非 mock）打开需求详情 Claude tab。
2. **主验**：滚轮上滚 → Claude 对话真往上翻历史 + 出现 Claude 自己的「Jump to bottom (ctrl+End) ↓」指示；下滚 → 回到底。
3. **回归**：① 拖动选中 / 复制照旧（不用 Shift）；② Codex tab、shell tab 滚动行为不变；③ `Shift+wheel` 在超高 pane 能本地滚、看得到当前屏上下部。
4. **回执必须记录**：构建版本 / commit、重启方式、浏览器、目标 pane id、该 pane 的 tmux mouse flags（any/sgr）、Jump to bottom 现象、Codex/shell 回归结果。

### 验收标准

1. Claude tab 滚轮滚历史生效（有 Jump to bottom 佐证）。
2. 拖动复制无回归；Codex/shell tab 无回归；`Shift+wheel` 逃生可用。
3. 真浏览器（非 mock）+ rebuild 态走查通过；回执含上述全部取证项。

### 边界 / 不做项

- 纯验收，不改实现；发现 bug 回 pr1 修。
- 不做完整鼠标（点击/选择）验收（本批 wheel-only）。

> 来源：技术设计 td-6d7289 四 / spike 教训 + Codex 协商 job_34e999c482d1（PR2 owner=Claude 合理，真机验收 Codex 易测到替身 pane / 非 rebuild 态；回执须记构建版本/重启/浏览器/目标 pane/mouse flags/Jump to bottom/回归）。

## 三、执行顺序 / 里程碑

- 前置依赖: subtask-ab6f631fb0f5
- 执行顺序: 按本任务分解完成实现、验证、回执。

## 四、进度记录

| 日期 | 完成内容 | 遇到问题 | 下一步 |
|------|----------|----------|--------|
| 2026-06-21 | 物化任务文档 | 无 | 等待 dispatch 派工 |

## 五、验收标准

- [ ] 完成 `spec_section_md` 定义的实现范围。
- [ ] 保持 dev_task frontmatter 状态机字段由流程命令维护。
- [ ] 完成必要验证，并在回执中说明测试命令与结果。

## 六、风险与注意

| 风险 / 注意 | 影响 | 处理 |
|------|------|------|
| 任务范围与需求或技术设计不一致 | 返工或越界实现 | 实施前回读需求、设计和本任务 spec_section_md |

## Materialization Context

- Requirement: cmqnu036df337eae0ab6d7289
- Section: pr2-browser-acceptance
- Owner: claude
- Priority: high
- Dependencies: subtask-ab6f631fb0f5
