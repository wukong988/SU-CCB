---
id: td-6d7289-terminal-wheel-forward
title: 需求详情终端·滚轮转发给 Claude pane(可滚历史) 技术设计
doc_type: technical_design
requirement_id: cmqnu036df337eae0ab6d7289
subject: su-oriel
updated: 2026-06-21
expression_spec: v1
---

# 需求详情终端·滚轮转发给 Claude pane(可滚历史) 技术设计

> 一句话：后端用 `alternate_on`（tmux 报告 pane 是否全屏）标出全屏 Claude pane；前端把这些 pane 的**滚轮**合成 SGR 1006 滚动序列、经现有 input 通道转发给 Claude，让它滚自己的对话历史；**拖动/点击/选择/复制等其余一切保持现状本地行为**，非全屏 pane（Codex/shell）一律不变。难点「Claude 认不认转发的滚轮」用一个可失败的 spike 先证，不过即回退 B（对话面板）。 ｜ 最后更新：2026-06-21

> ✅ **验证结果（2026-06-21，Claude 亲测）**：T1 spike **通过**——在真 Claude pane（已确认 SGR 1006 / mode 1003 鼠标已开）上转发 SGR 滚轮，Claude **确实滚动自己的对话**（基线噪声 0 行 / 滚轮后变 10 行 + Claude 自显「Jump to bottom (ctrl+End) ↓」指示）。方向坐实，可进 task_breakdown 建 T2-T4，**B 仅留理论兜底**。（注：此前 slot2_codex 的 spike 报"不认"系测到非真-Claude 替身 pane[屏显 QZLINE]，已被本次独立验证推翻。）

## 一、设计概述

**目标对齐**：现在需求详情里的 Claude 终端 tab 是「只读镜像」——你的滚轮只滚浏览器里的本地拷贝，而 Claude 是**全屏自绘程序**（术语 **alt-screen** = 占满整屏、自己重画、不往终端留历史），本地拷贝对它只有一屏，所以翻不到历史。用户拍板：**只把「滚轮」转给 Claude**，让它滚自己的对话历史；**拖动/点击/选择/复制全部保持现状**（所以你现在的「拖动复制」习惯一点不变，不用 Shift）。难点不在"能不能转发"，而在"Claude 认不认我们转发的滚轮编码"——代码上证不了，必须真机 spike 先验。

**模拟示例（端到端）**：你打开需求详情 → 后端发现这个 Claude pane `alternate_on=1` → 通知前端 → 你在 Claude tab 滚滚轮 → 前端合成 **SGR 1006**（现代鼠标编码）`ESC[<64;col;rowM`（上滚）→ 经现有 input 通道（`sendInput`→`tmux send-keys -l`）投到 pane → Claude 滚自己的对话历史 → 新画面经实时流回来。你在 Codex/shell tab 滚轮**还是本地滚**（没变）；想本地滚 Claude tab（超高 pane 看当前屏上下部）按 **Shift+滚轮**。

**约束**：① resize 仍拒（tmux pane 尺寸主权）；② 不引依赖；③ **只动「滚轮」一条**，拖/点/选/复制全不碰；④ 非 alt pane（Codex/shell）零变化。

## 二、方案与架构

```
┌── 后端 (server) ──────────────┐        ┌── 前端 (web/xterm 镜像) ──────────────┐
│ 帧/ready 附 pane 状态:         │  WS    │ 收 alternate_on:                       │
│  alternate_on (进/出 alt 变化) │ ─────▶ │  改 06c62eb 的 onWheel:                │
│                               │        │   alt(Claude) → 合成 SGR wheel 转发     │
│ sendInput(ASCII SGR wheel)    │ ◀───── │   非 alt(Codex/shell) → 本地滚(不变)    │
│  → tmux send-keys -l → pane   │  input │   Shift+wheel → 本地 host 滚(逃生)      │
└───────────────────────────────┘        │  【不强制 xterm mouse mode】            │
                                          │  拖/点/选/复制 = xterm 本地默认(不变)   │
                                          └────────────────────────────────────────┘
```

- **事实源 = 后端 `alternate_on`**：把它放进帧/ready 协议（含 alt 进/出变化，不只读一次），让前端知道"这个 pane 是全屏的，滚轮该转发给 app"。
- **前端只改滚轮**：改 `SlotTerminalSurface` 现有 `onWheel`（06c62eb）——alt-screen pane → 合成 SGR 1006 wheel（`ESC[<64;col;rowM` 上 / `ESC[<65;col;rowM` 下）经 `sendInput` 转发，不本地滚；非 alt → 保持现状本地滚；**Shift+wheel → 本地 host 滚**（逃生，看超高 pane 当前屏上下部）。**关键：不强制 xterm 进 mouse mode** → 拖/点/选/复制全留 xterm 本地默认 → **你的拖动复制一点不变**。
- **后端投递**：复用现有 `sendInput` → `tmux send-keys -l`（literal）投 ASCII SGR wheel 字节（须补真 tmux 测试覆盖 SGR）。
- **节流**：快速滚轮合并/节流，防 `send-keys` 写风暴。

## 三、选型与被拒方案

| 方案 | 取舍 |
|---|---|
| **wheel proxy（只转发滚轮，不强制 mouse mode）·采纳** | 治痛点（滚历史）、**零碰拖动复制**、改动最小、Codex 同推 |
| 完整鼠标（强制 xterm mouse mode，转发全部鼠标）·拒 | 能点 Claude 界面，但拖动复制要改 Shift+拖；用户权衡后不要（点击键盘已覆盖） |
| 纯 xterm passthrough（等 DECSET 到达）·拒 | initial/fallback 不重放 DECSET，镜像永不知 mouse-mode → 脆 |
| 真 PTY / control-mode 客户端·拒 | 生命周期/协议复杂度远超现架构 |
| `alternate-screen off`·拒 | Claude 重绘逼进 scrollback = 重绘汤，且改全局 tmux 行为 |
| **B：读 .jsonl 做对话历史面板·回退案** | 若 spike 证 Claude 不吃转发滚轮，则掉头做 B（已评估可行/中等成本） |

## 四、测试策略

- **spike（T1·gate，最大不确定性压这）**：① 临时 tmux socket + raw input reader 验字节一致（SGR 滚轮 `ESC[<64;x;yM` / `ESC[<65;x;yM`）；② 用**一次性 Claude pane**（**不碰 `%7` 等活跃会话**）发 wheel，对比 `capture-pane` 前后是否真滚动。**过 → 继续；不过 → 回退 B。**
- **单测**：`sendInput` 对 SGR wheel 的真 tmux 测试（现仅覆盖中文/方向/Ctrl-C）；前端 `onWheel` 仲裁（alt 转发 / 非 alt 本地 / Shift 本地）；节流/合并。
- **浏览器验收**：Claude tab 滚轮能往上滚 Claude 历史；**拖动选中/复制照旧**；Codex/shell tab 零回归；超高 pane Shift+wheel 本地滚可达当前屏上下部。

## 五、边界 / 不做项

- **只做滚轮**；不转发点击/拖拽/移动 → 拖动复制保现状。
- **不强制 xterm mouse mode**（这也是拖动复制不变的根本原因）。
- 不改 resize 拒绝（tmux pane 主权）。
- 非 alt（Codex/shell）pane 零改。
- 回退：spike 失败 → B 对话历史面板。

> 注：因不强制 mouse mode，完整鼠标方案的几个坑（`terminal.reset()` 擦掉强制 mode、`onBinary` 二进制帧、点击坐标偏移、拖动复制冲突）在本方案**均不适用**，范围更窄、更稳。

## 六、风险

| 风险 | 概率 | 影响 | 缓解 |
|---|---|---|---|
| ~~Claude 不吃转发的 SGR 滚轮~~ **✅ 已验证通过(retired)** | — | — | 亲测：真 Claude（SGR1006/1003）收 SGR 滚轮即滚自己对话 |
| 强制 SGR 与 Claude 实际编码错配（若它用 legacy 1000） | 低-中 | 滚轮无反应 | 默认 SGR 1006；spike 实测；必要时探测/双发 |
| 高频滚轮写风暴 | 中 | 卡顿/审计膨胀 | 节流/合并 |
| 超高 pane 想本地滚却被转发吃掉 | 中 | 看不到当前屏上下 | Shift+wheel 本地 + 保留滚动条 |
| 回归 Codex/shell tab 或 06c62eb 本地滚 | 低-中 | 其它 tab 滚动坏 | 严格按 `alternate_on` 分流，非 alt 零改 + 回归测试 |

## 七、必问扫描

- **依赖 / DB migration / 许可 / 合规 / 隐私**：无新增 → 不命中。
- **公共 API / schema**：仅 su-oriel **内部 WS 协议**加 `alternate_on` pane 状态，无外部消费者、非公共 API → 不命中用户拍板，记为 AI 自决实现细节。
- **成本**：仅开发成本（比完整鼠标更小）；用户已授权 scope。
- **安全**：只转发滚轮、不转点击/拖拽 → 基本不动"只读防误触"面（拖/点仍本地），无新增误触风险。
- **scope（用户 informed 拍板）**：wheel-only——用户在了解"完整鼠标会把拖动复制改成 Shift+拖、且点击键盘已覆盖"后，从完整鼠标**收回**到只做滚动。无遗留用户拍板项。
- **4 锚点反思**：见 EventJournal `reflection_recorded`（td round 含 wheel-only 收窄）。

## 八、拆分预览（spike-first）

1. ~~T1（gate）真机 spike~~ **✅ 已通过（2026-06-21 Claude 亲测）**：真 Claude 收转发 SGR 滚轮即滚自己对话。
2. **T2 后端**：pane-state（`alternate_on` + alt 进/出）进 WS 协议。
3. **T3 前端**：`onWheel` 仲裁——alt → 合成 SGR wheel 转发；非 alt → 本地（不变）；Shift → 本地 host 滚；+ 节流。
4. **T4 测试**：真 tmux SGR wheel 字节测试 + 前端仲裁测试 + 浏览器验收。

> 建议进 task_breakdown 前**先跑 T1 spike**：它是整条路的生死 gate，过了再投 T2-T4，否则掉头 B。
