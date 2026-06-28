---
doc_type: dev_task
task_id: subtask-ab6f631fb0f5
title: 后端报 pane mouse-state + 前端 onWheel 滚轮合成 SGR1006 转发（含单测）
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: high
requirement_id: cmqnu036df337eae0ab6d7289
section_id: pr1-wheel-forward
order: 1
implementation_owner: ccb_codex
dependencies: []
source_breakdown_draft: docs/.ccb/drafts/breakdown/cmqnu036df337eae0ab6d7289.json
source_draft_hash: 07e4a154b5e7756fe14a8bd2c0fc682c1671db1085775c7cf9c719bc2836d4f2
created_at: 2026-06-21T16:56:36.562Z
updated_at: 2026-06-22T02:34:24.000Z
updated_by: ai_session
code_workspace: {"path":"../SU-CCB-req-cmqnu036df337eae0ab6d7289","branch":"ccb/req-cmqnu036df337eae0ab6d7289"}
---

# 后端报 pane mouse-state + 前端 onWheel 滚轮合成 SGR1006 转发（含单测）

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | 后端在 ready+各帧报 pane mouseAny/mouseSgr（读 tmux mouse flags，含进出变化）；前端改 SlotTerminalSurface onWheel——mouseAny&&mouseSgr 的 pane 把滚轮合成 SGR1006（ESC[<64/65;col;rowM）经 sendInput 转发，非 mouse-on 本地滚不变，Shift+wheel 本地逃生；deltaMode 归一+触控板累积+方向切换清 accumulator+合并节流防 audit 风暴；坐标 1-based/clamp/host 外滚校正；后端真 tmux SGR 字节测+前端 onWheel 仲裁测。不强制 xterm mouse mode 故拖动复制全不变。 |
| 需求来源 | cmqnu036df337eae0ab6d7289 |
| 本期范围 | pr1-wheel-forward · 后端报 pane mouse-state + 前端 onWheel 滚轮合成 SGR1006 转发（含单测） |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述

让全屏 Claude tab 的滚轮真正滚动 Claude 自己的对话历史（spike 已亲测：真 Claude 收转发的 SGR 1006 滚轮即滚 + 自显「Jump to bottom」）。后端在 WS 协议里如实报告"这个 pane 里的程序要不要鼠标、用哪种编码"（读 tmux mouse flags），前端据此把滚轮事件合成标准鼠标序列、经现有 input 通道发回 pane。**只动滚轮**：不强制 xterm 进鼠标模式，所以拖动选中/复制/点击等本地行为全不变；不要鼠标的 pane（Codex CLI、shell 命令行）滚轮一律保持现状本地滚。

> 术语白话：SGR 1006＝现代终端的鼠标事件编码；mouse flags＝tmux 直接报告的"pane 内程序有没有开启鼠标跟踪 + 哪种编码"；deltaMode＝浏览器 wheel 事件的滚动量单位（像素/行/页）；accumulator＝把多个小滚动量攒够一格再发的累加器。

### 任务分解

1. **后端协议加 pane mouse-state**：在 ready + snapshot/stream/reset 各帧带上 pane 的 `mouseAny`（读 tmux `#{mouse_any_flag}`）+ `mouseSgr`（`#{mouse_sgr_flag}`）（可选 `mouseMode`），覆盖鼠标模式**进/出变化**（只挂 ready 会漏变化）。先用"挂每帧"方案；若实测无输出时状态滞后明显，再评估加 state-only frame。前端 type/parser（`web/src/types/slot-terminal.ts`）须保留这些字段。
2. **前端 onWheel 仲裁**（改 `SlotTerminalSurface.tsx` 06c62eb 的 onWheel）：转发判据 = `mouseAny && mouseSgr`。命中→把 wheel 合成 SGR 1006（`ESC[<64;col;rowM` 上 / `ESC[<65;col;rowM` 下）经 `sendInput` 转发、不本地滚；不命中（mouseSgr=false / 普通 pane）→保持现有本地滚；`Shift+wheel`→完整走旧本地 host 滚逻辑（逃生）。
3. **delta 归一 + 节流防风暴**：按 `deltaMode`（像素/行/页）归一成"滚动 tick"；累积触控板小 delta / 惯性滚动，方向切换清 accumulator；限单帧最大 tick；把一段连续 wheel **合并成少量 `sendInput`**（不是每个 wheel 事件一次），控制 input action / audit 行数。
4. **坐标**：SGR 取事件落点的 **1-based** cell 坐标并 clamp 到 pane 范围；考虑 host 纵向外滚 / padding / 横向滚动造成的坐标偏移，转发前校正。
5. **单测**：后端——SGR wheel 经 `sendInput`→`send-keys -l` 的真 tmux 字节一致测试（现仅覆盖中文/方向/Ctrl-C，见 `slot-terminal.input.ts`）；前端——onWheel 仲裁（`mouseAny&&mouseSgr` 转发 / `mouseSgr=false` 本地 / Shift 本地）+ 合并节流（断言 commandCount/bytes 受控）。

### 验收标准

1. 后端 ready + 各帧如实带 `mouseAny`/`mouseSgr`，鼠标模式进/出变化能反映；前端 parser 保留字段。
2. 前端：`mouseAny&&mouseSgr` 的 pane 滚轮 → 正确 SGR 1006 序列经 input 通道下达；`mouseSgr=false` / 普通 pane 滚轮 → 本地滚（不变）；`Shift+wheel` → 本地 host 滚。
3. delta 三种单位归一正确；连续滚动合并为少量 sendInput（commandCount/bytes 测试通过）；方向切换清 accumulator。
4. 坐标 1-based、clamp、host 外滚偏移校正。
5. 全部单测绿；不新增 WS 消息类型。

### 边界 / 不做项

- 只做滚轮；不转发点击/拖拽/移动；**不强制 xterm mouse mode**（拖动复制/点击/选择本地行为全不变）。
- 不改 resize 拒绝（tmux pane 主权）。
- 不要鼠标的 pane（Codex CLI any=0 / shell prompt）零改；真浏览器验收留 pr2。
- 转发判据用 `mouseAny && mouseSgr`（按 app 实际要不要鼠标），**不加 pane 角色硬门** —— 故 Codex CLI / shell-prompt 自然不受影响；仅当某 pane 内跑 mouse-TUI（如 vim/less）时才转发（属正确终端行为）。**若用户审查时要求"只限 Claude tab、绝对零碰其它 pane"，改为加 role 门即可（一行）。**

> 来源：技术设计 td-6d7289 二/四 + Codex 协商 job_34e999c482d1（PR1 保持 vertical slice 不拆纯 backend；契约用 mouseAny+mouseSgr；state 挂 ready+各帧；补 deltaMode/触控板/accumulator/节流/坐标 验收点；sendInput 复用但测 audit/风暴）。

## 三、执行顺序 / 里程碑

- 前置依赖: 无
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
- Section: pr1-wheel-forward
- Owner: ccb_codex
- Priority: high
- Dependencies: none
