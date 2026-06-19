---
id: yhbwmdxilidcvp0eh4mcwhud
title: "优化：协作流程按风险分级"
doc_type: requirement
status: planning
created: 2026-06-19T08:30:00.000Z
analysis_input_hash: 7f51dfa5e3db91099fbb68df04ce54b25467012adb03c9383f460f8a5a0cf760
analysis_applied_at: 2026-06-19T14:19:53.733Z
expression_spec: v1
---

> ⚠️ Requirement status canonical 在本 md，Console 仅投影展示。

## 需求描述

把 CCB 当前"无视改动风险、一律走全套重协作"的流程，改成**按改动真实风险分级触发**：高风险保留全套防线，低风险走精简路径。机制本身是防线、不删，只把"何时全套激活"做成条件化——消除小改动上的协作冗余，同时不削弱高风险改动的安全。

## 原话（来源）

本需求非单一用户 verbatim，而是 **de18fc 插件审计认定的最大真问题**派生的 follow-up（审计 D1=B+，当时只诊断不实施，处置另立需求）。审计结论原话：「协作冗余真实存在：每需求强制协商 + dispatch/review/archive 各自再协商 + 4 锚点反思 + PAIBAN 扫描 + sc 推荐 + ask-routing，对低风险小改明显过仪式化」。

## 二、背景与目标

> 一句话：让协作仪式（协商 / 反思 / PAIBAN / sc / review 强度）从 **always-on** 改成 **按风险触发**。

**为什么现在做**：de18fc 审计确认，CCB 真实负担不在代码量，而在每个需求/节点强制叠加的协作义务，且**不分改动大小一律全套**。改一行文档和重构 schema 交同样的"协作税"——这是审计四问里"过于协作冗余"的核心，也是认定的最大真问题。

**目标**：协作强度跟随改动风险——高风险（schema/capability/guard/多仓/安全/合规/成本/架构/不可逆）保留全套；中等清晰改动保留一个最高杠杆协商点、不每节点重复；低风险（纯局部 / 可回滚 / 无公共契约 / 无用户权利 / 测试或 grep 可验）走精简路径但保留结构化留痕与 review。

## 三、讨论与决策

本需求 analysis 阶段经 1 轮 Codex 协商（Codex 是承担协作成本的另一方，视角关键，且为防"自评省成本"提供对侧校验）。

### 关键决策（Codex 协商 → 采纳）

| # | 决策点 | 结论 | 理由 |
|---|---|---|---|
| Y1-D1 | 实现路径 | **做 `collaboration_profile` 解析器，不新造 risk model** | kernel 已有风险原语（`analysis.scope` 的 complexity/impact/red_flags、`analysis.decision_shape` 的 needs_consult、条件式 guard、dispatch `risk_level`）；新造模型会形成第二套真相。风险是**输入**、协作强度是**输出**，复用既有信号。 |
| Y1-D2 | 档位 | **3 档 `full / standard / lite`** | 2 档太粗；4+ 档自身变成新仪式。 |
| Y1-D3 | 谁来判 | **规则定 floor + AI 写 `risk_basis` + review/archive 复核 + 用户只能对非 hard-list 灰区授权降仪式** | AI 自评会系统性低估（省协商=省自己成本），必须有对侧/规则兜底。 |
| Y1-D4 | 防滥用 | **规则只升不降 + 未知默认 full + 要求"负证据"** | 见风险表「risk laundering」。 |

### Codex 协商关键挑战（被采纳）

- **最大失败模式不是"分错级"，而是 risk laundering**：一开始低估风险，再用低风险标签跳过本能发现风险的检查。防法：规则先给下限，AI 只能升不能降；新增 touched surface / 测试失败 / 出现红旗时自动重算且只许升级。
- **AI 自评须交"负证据"**：声明未触及 schema/API/guard/多仓/安全/成本/隐私/不可逆，并附路径或 grep 证据，才可走低档。
- **节点层 always-on 文案必须同步改**，否则 capability 层条件化会被节点层硬约束打回。
- **不得降级 `analysis.consult` 的 `governance_critical` 语义**，只改"何时激活"。
- **PAIBAN 不完全跳过**，lite 缩为"在手文件快速扫描 + 命中即升级"。

## 四、功能 / 范围

**做什么**：
1. 定义 `collaboration_profile` 解析器：以现有风险信号（scope complexity/impact/red_flags、decision_shape、capability criticality、must-ask、F7 evidence、dispatch risk_level）为输入，输出 `full/standard/lite`。
2. 为每档绑定协作强度（哪些协商/反思/扫描/闸门必须、哪些可缩、哪些可省）。
3. 落地到节点 manifest / capability（**声明式**，不在散文里隐式约定，守 CLAUDE.md 既有约束）；同步修订节点层 always-on 文案。
4. 实现 anti-laundering：规则 floor、只升不降、未知默认 full、`risk_basis` + 负证据留痕（落 EventJournal）。

**覆盖范围**：`su-ccb-claude-plugin/`（节点 manifest / capability / guard / consult subflow）。Console（su-oriel）作为投影消费者随后跟进。

## 五、业务规则（候选）

- BR1 机制保留，仅"应用"按风险门控（不删任何防线）。
- BR2 风险判定**显式且留痕**（`risk_basis` 落 EventJournal/frontmatter），禁止静默降级。
- BR3 **保守默认**：风险不明 → full（fail-safe 到重）。
- BR4 **高风险 hard-list**（schema/API/capability/guard/多仓/安全/合规/成本/架构/不可逆/multi-option/open red flag）**永远 full**，不可降级。
- BR5 规则定下限，**AI 只能升不能降**；新增 touched surface / 测试失败 / 红旗 → 自动重算且只许升级。
- BR6 走低档须附**负证据**（未触及高风险面 + 路径/grep 证据）。
- BR7 lite 仍保留**结构化留痕 + review**；PAIBAN 缩为在手文件快扫 + 命中即升级，不完全跳过。
- BR8 不降级 `analysis.consult` 的 `governance_critical` 语义。

## 六、边界 / 不做项

- 不删除任何防线机制（高风险仍全量保留）。
- 不降低高风险改动的安全保证。
- 不允许静默降级。
- 不在本需求重写节点内核架构（按既有 `.node.md` + capability 体系扩展）。
- 不新造与 scope/decision_shape/guard 并行的第二套 risk 真相（Y1-D1）。

## 七、开放问题 / 假设

> 含需用户拍板项与移交技术设计项。

- **需用户拍板**：lite 档到底允许**省掉**哪些动作，哪些只能**缩短不能省**（如 Codex 协商：缩为可选 vs 完全免）。
- **交技术设计**：① `collaboration_profile` 存 state 里还是只作 EventJournal 决策记录；② 解析器与现有 capability/guard/consult subflow 的衔接点与冲突消解；③ hard-list 的精确枚举与维护位置；④ 自动重算（升级）的触发钩子落点。
- **补充维度（设计需纳入）**：不确定性/上下文完整度、可回滚性、可测试性、状态/并发影响、外部消费者、数据敏感性、成本/许可证、多 worktree/merge 复杂度、是否用户可见。
- **假设**：3 档足够；现有风险原语足以作解析器输入，无需先扩 scope schema。

## 八、拆分预览

> 起点，非最终拆分。

1. 设计 `collaboration_profile` 解析器（输入信号 → 档位映射）+ hard-list + anti-laundering 规则。
2. 落地到节点 manifest / capability（声明式）+ 同步改 always-on 文案。
3. 实现 `risk_basis` + 负证据留痕 + 自动升级钩子。
4. 迁移现有流程 + 测试 + 灰度（先 lite 覆盖明显低风险类，full 行为不变兜底）。

## 十三、风险

| 风险 | 说明 | 处理 |
|---|---|---|
| **risk laundering（最大）** | 低估风险 → 用低标签跳过本能发现风险的检查 | 规则 floor + 只升不降(BR5) + 未知默认 full(BR3) + 负证据(BR6) + 自动重算升级 |
| 滥用降级 | 为省事都标低危 | 留痕可审计(BR2) + review/archive 复核 + hard-list 兜底(BR4) |
| 第二套真相 | 新模型与 scope/decision_shape/guard 冲突 | 做 resolver 复用既有信号，不新造(Y1-D1) |
| 节点层打回 | always-on 文案未改，硬约束盖过条件化 | 同步修订节点 manifest 文案（Codex 指出的冲突点） |
| 反讽式复杂 | 分级层自身变新"过重" | 限 3 档；本身按"机制是防线"原则审视 |
| 弱化治理 | 误降 governance_critical 协商 | BR8 不降级该语义，只改激活时机 |

## Claude 解读

Y1 是对 CCB 协作框架的**校准型**改动（非删除）：把 consult/反思/PAIBAN/sc/review 的强度从 always-on 改成按风险触发。核心设计（经 Codex 协商修正我的初稿）= 不新造 risk model，而做 `collaboration_profile` 解析器——风险信号为输入、协作强度(full/standard/lite)为输出，复用 kernel 已有的 scope / decision_shape / red_flags / capability criticality / must-ask / F7 evidence，避免第二套真相。最关键的设计约束是 anti-risk-laundering：规则定 floor、AI 只能升不能降、未知默认 full、走低档须交负证据。这是 kernel 协作协议级改动，技术设计建议走 sc-design 深度。

## 歧义点

主要待定项：① lite 档到底允许省掉哪些动作、哪些只能缩短不能省（需用户拍板，尤其 Codex 协商是缩为可选还是完全免）；② collaboration_profile 存 state 还是只作 EventJournal 决策记录（交设计）；③ 风险判定的职责划分（规则/AI/review/用户各管哪段）；④ hard-list 精确枚举与维护位置。均不阻塞立项，移交技术设计 / 用户拍板。

## 保真差异

本需求是 de18fc 审计 Y1 finding 的派生 follow-up，非单一用户 verbatim——'原话'取审计结论。关键保真差异：我的初稿提'新造风险分级模型'，Codex 协商指出会与 kernel 既有 scope/decision_shape/guard 形成第二套真相，**修正为 resolver-over-existing-signals**（已采纳为 Y1-D1）。Codex 另补了 risk laundering 作为最大失败模式 + 多个被遗漏维度（可回滚性/可测试性/数据敏感性/并发/外部消费者等），均已并入。
