---
id: yhbwmdxilidcvp0eh4mcwhud
title: "优化：协作流程按风险分级"
doc_type: requirement
status: delivered
created: 2026-06-19T08:30:00.000Z
analysis_input_hash: 7818974378933cdd37bb17e30a8f3a7130af372e067ca4fc18e14c2921330033
analysis_applied_at: 2026-06-21T16:24:38.065Z
expression_spec: v1
---

> ⚠️ Requirement status canonical 在本 md，Console 仅投影展示。
> ⚠️ 本版含 2026-06-21 用户对话 + Codex re-analysis round-2/3/4 的加深：三旋钮（仪式/产物/验证）+ 分级主轴=风险 + resolver 形态 option C + **架构=7 节点内横切（非第 8 节点）+ risk_envelope carry-forward + consult 语义覆盖**。round-4 经真实 yudao 项目实测（naive 100% → 重定义 35% full）+ Codex 确认可进 technical_design——详见「界定实测与分类器设计」与 Y1-D5~D10。

## 需求描述

把 CCB 当前"无视改动风险、一律走全套重协作"的流程，改成**按改动真实风险分级触发**：高风险保留全套防线，低风险走精简路径。机制本身是防线、不删，只把"何时全套激活"做成条件化——消除小改动上的协作冗余，同时不削弱高风险改动的安全。

**关键澄清（2026-06-21 用户对话 + Codex round-2/3 补入）——分级在拧三个独立旋钮，且只有一个主轴**：

| 旋钮 | 指什么 | 分级怎么动它 |
|---|---|---|
| **A 协作仪式** | 协商 / 反思 / PAIBAN / sc / review 强度 | 可随风险一路缩到最简；但 `needs_consult`/红旗/hard-list 等**语义覆盖项**能强制抬高个别动作（Y1-D10） |
| **B 产物与留痕** | 需求 / 设计 / spec / EventJournal / 状态 / 决策记录 | **不随 lite 砍**；可追溯骨架跨档恒定、详略随风险自适应（**但各产物下限不统一**）、省略必显式豁免 |
| **C 验证强度** | 测试 / CI / grep / 人工验证的证据门 | 独立旋钮（既非仪式也非纯产物）；lite=静态/grep、standard=目标测试、full=全量/集成/E2E 或显式人工；**跳过必进 waiver + 落 archive 风险** |

**主轴只有一个 = 风险（错了有多严重），不是大小（改了多少行）**。`改动小 ≠ 风险低`：一行改动若落在安全校验 / 计费开关，错了是灾难——按大小分级会把它误判走 lite，等于把 risk laundering 写进规则。大小**绝不能降档**，只作**只升不降的放大器**：大 scope 本身是**协调风险**（降低分类置信度、增加跨文件冲突与 review 难度），可**抬仪式**，也驱动**旋钮C 验证强度**（Codex round-3 Q3）。

一句话：**分级 ≠ 砍产物、≠ 砍验证**。**工程化管理的可追溯性 + 证据门是档位无关的不变量**；轻量只缩"会诊道数 + 说清楚需要的字数"。

## 原话（来源）

本需求非单一用户 verbatim，而是 **de18fc 插件审计认定的最大真问题**派生的 follow-up（审计 D1=B+，当时只诊断不实施，处置另立需求）。审计结论原话：「协作冗余真实存在：每需求强制协商 + dispatch/review/archive 各自再协商 + 4 锚点反思 + PAIBAN 扫描 + sc 推荐 + ask-routing，对低风险小改明显过仪式化」。

**2026-06-21 用户追加 framing（多问）**：① 「走轻量是否影响产物生成？」→ 产物维度 B1/B2/B3。② 「按风险还是按大小分级？」→ 主轴=风险（Y1-D7）。③ 「lite 的协商'可选'是 Claude 自己可选还是人为可选？」→ 规则/人可叫回、Claude 只能升不能降。④ 「用这套规则判 lite 还是判协商？」→ 判档位一次，协商是档位套餐项 + 语义覆盖（Y1-D10）。⑤ 「它在 7 节点内还是第 8 节点？」→ 7 节点内横切（Y1-D9）。均为对原 analysis 的加深、非推翻。

## 二、背景与目标

> 一句话：让协作**仪式**从 always-on 改成按风险触发；同时把**产物留痕**与**验证强度**澄清为档位无关的不变量（有恒定下限、可自适应详略、省略必显式豁免）。

**为什么现在做**：de18fc 审计确认，CCB 真实负担不在代码量，而在每个需求/节点强制叠加的协作义务，且**不分改动大小一律全套**。改一行文档和重构 schema 交同样的"协作税"——这是审计四问里"过于协作冗余"的核心，也是认定的最大真问题。

**为什么必须分三旋钮 + 单主轴**：现状把"仪式 / 产物 / 验证"绑成一个"全套"。若分级时一起缩，lite 会被误做成"砍文档 / 省留痕 / 跳验证"，直接摧毁 CCB 赖以成立的工程化管理审计链。而若用"大小"当主轴，又会放过"小而致命"的改动。所以**只松绑仪式（按风险）、给产物与验证另立恒定下限、主轴锁死风险**。

**目标**：协作强度跟随改动**风险**——

- **仪式（旋钮A）**：高风险（schema/capability/guard/多仓/安全/合规/成本/架构/不可逆）全套；中等清晰改动保留一个最高杠杆协商点、不每节点重复；低风险走精简但保留 review。
- **产物（旋钮B）**：任何档位都留**可追溯骨架**，详略随风险伸缩但**各产物类型分别设下限**，省略写明理由。
- **验证（旋钮C）**：`verification_minimum` 随 scope/风险伸缩，但**永不归零**——**代码/逻辑改动 lite 也至少 1 个目标测试（happy path）**；只有纯非逻辑改动（文档/配置/文案/i18n/纯只读展示）才可静态/grep + 显式"无需验证理由"。

## 流程总览（按风险分级如何实际运行）

> 一图看懂：每个改动进来 → **判一次档**（默认从重、自证才轻）→ 按档位**查动作套餐**（再叠加语义覆盖）→ 照套餐干活 → 中途冒风险**只升不降** → **全程留痕**。本流程不新增一层，而是套在现有 7 节点上，决定每个节点这一趟"跑多重"。

```
改动进来（7 节点任一：分析→设计→拆分→派工→实现→审查→归档）
   │  下游节点带着上游的 risk_envelope（未解除高风险面）进来
   ▼
① 判档位 ── 默认 full；自证安全（不碰 hard-list + 负证据）才降 ──▶ full / standard / lite
   │   effective tier = max(本节点判档, 上游 risk_envelope 未解除 floor)
   │   产出：档位 + risk_basis + negative_evidence（尽量由 classifier/路径白名单/grep 自动生成）
   ▼
② 查套餐 + 叠语义覆盖（不重判风险，只按既有信号抬高个别动作）
   │   档位套餐：full = 全开 · lite = review 留 / PAIBAN 快扫 / 反思一句 / 协商默认关 / 产物压各自下限 / 验证≥1 目标测试（纯非逻辑才静态）
   │   语义覆盖：needs_consult / open_red_flag / hard-list 命中 → 强制开 consult（即便 lite）
   │   能力基石（全档恒开、不分级）：sc 指令按节点推荐全做，不因 lite 跳过（BR16）
   ▼
③ 照套餐干活
   │   ┌────────────────────────────────────────────┐
   │   │ 中途冒：碰新面 / 测试挂 / 红旗 / 变多方案    │
   │   │  → 自动重判，只升不降，套餐随之升级          │
   │   └────────────────────────────────────────────┘
   ▼
④ 全程留痕（档位无关的不变量）
   │   risk_basis · 省略写豁免（"没跑 X，因为…"）· 产物再轻留骨架 · 验证再轻不归零
   ▼
⑤ review / 归档复核：当初判的档对不对、豁免站不站得住 → 判轻了打回升级
```

**三个结构要点**：

1. **风险只判一次档位**（①，不对每个动作重判风险）；但既有治理信号（`needs_consult` / 红旗 / hard-list 触面）作为**语义覆盖项**可在套餐基线上**强制抬高个别动作**（②）——这是"只升不降的覆盖"，不是给单项重判风险（Y1-D10，Codex round-3 Q2 修正）。
2. **主轴是风险**（① 只看"错了多严重"）；**大小不进 ① 判档、绝不降档**，但大 scope 是协调风险，可**抬仪式或抬验证**（②，Q3）。
3. **默认从重**（①，像门禁默认锁着、刷卡才开）**+ 只升不降**（③ 棘轮）**+ risk_envelope carry-forward**（下游不许凭空变轻）**= 三道防 risk laundering**，错只会错在"偏严"那边。

## 三、讨论与决策

analysis round-1 经 1 轮 Codex 协商（采纳 Y1-D1~D4）；2026-06-21 经用户对话 + Codex re-analysis round-2/3 补入 Y1-D5~D10。

### 关键决策

| # | 决策点 | 结论 | 理由 |
|---|---|---|---|
| Y1-D1 | 实现路径 | **做 `collaboration_profile` 解析器，不新造 risk model** | kernel 已有风险原语（scope complexity/impact/red_flags、decision_shape needs_consult、条件式 guard、dispatch risk_level）；新造会形成第二套真相。风险=输入、协作强度=输出。 |
| Y1-D2 | 档位 | **3 档 `full / standard / lite`**（仅指**仪式基线套餐**） | 2 档太粗；4+ 档自身变成新仪式。 |
| Y1-D3 | 谁来判 | 规则定 floor + AI 写 `risk_basis` + review/archive 复核 + 用户只能对非 hard-list 灰区授权降仪式；Claude 只能升不能降 | AI 自评会系统性低估，必须有对侧/规则兜底。 |
| Y1-D4 | 防滥用 | 规则只升不降 + 未知默认 full + 要求"负证据" | 见风险表「risk laundering」。 |
| **Y1-D5** | **产物语义**（用户 + Codex round-2） | 产物走 B1/B2/B3 三规则，**绝不随 lite 归零**；但**各产物类型下限不统一**（archive/review/dispatch brief 高于 requirement/design）。 | 工程化管理=可追溯、非产物多。借鉴 R2 模式，但 R2 不能当协议层 hard guard。 |
| **Y1-D6** | **第三旋钮：验证强度**（Codex round-2） | resolver 同步输出 `verification_minimum`（static/targeted/full/manual_explicit）；跳过验证必进 `waivers[]` + 落 archive 剩余风险。 | 验证既非仪式也非纯产物，是独立证据门；state-schema 已有 `verification_result`/`tests_ref` 可挂接。 |
| **Y1-D7** | **分级主轴**（用户 + Codex round-3 Q3） | **主轴=风险**，**不是大小**。大小**绝不降档**，作只升不降放大器：大 scope 是协调风险，可**抬仪式**或**抬验证**。 | "小而致命"按大小会误走 lite；大 scope 降分类置信度/增 review 难度，本身是风险。 |
| **Y1-D8** | **resolver 输出形态**（Codex round-2，选 C） | `collaboration_profile` = **仪式基线档** + 结构化字段 `trace_policy_version / artifact_minima / verification_minimum / waivers[] / negative_evidence[] / evidence_refs[]`。不做"二元组"，不输出裸 `lite` 字符串。 | 裸枚举把下限藏进散文、审计风险高；二元组诱导"产物降档"。C 机器可审计。 |
| **Y1-D9** | **架构形态**（用户 + Codex round-3 Q4） | **7 节点内横切 resolver/capability + EventJournal 留痕，不新增第 8 节点**；跨节点 carry-forward 的是 **`risk_envelope`（未解除高风险面集合），不是裸 tier**——下游 `effective tier = max(本节点判档, risk_envelope 未解除 floor)`，下游变轻须证明（不碰该面 / 上游 `decision_refs` 已关闭 / 无 open red flag）。 | 第 8 节点会改状态机枚举 + transition 面、且犯"反讽式复杂"；classification 本就以 scope_assessment/decision_shape 字段存在。裸 tier carry-forward 要么过严（B：下游全 full）要么开 laundering 洞（A：节点全独立）。 |
| **Y1-D10** | **consult 触发语义**（Codex round-3 Q2） | consult **不完全折进档位套餐**：`consult_required = tier_package.consult \|\| decision_shape.needs_consult \|\| open_red_flags.any_open \|\| hard_list_requires_consult`。即 lite 下若多方案/红旗仍强制 consult。 | 现有硬 guard `pre_write_spec_consult_required`（multi_options→必 design consult）与 `pre_freeze_spec_provenance`（红旗→必决策证据）不可被低档标签绕过。已 spot-check 证实两 guard 存在。 |

### Codex round-3 采纳（对侧校验 → 修正/补强）

> 全文证据：Codex consult job_5828bfb82db1。我方已 spot-check 证实关键引用（guard-registry `pre_write_spec_consult_required` / `pre_freeze_spec_provenance` 确存；`decision_shape.needs_consult`、`analysis.consult` 确存）。

- **Q1 default-deny 对，但需"机械自证快路径"**：默认 full 应理解为"未分类前 full"，非"每次手写长篇证明"；lite 的 `negative_evidence` 应尽量由 touched-surface classifier / 路径白名单 / grep 结果**自动生成**，否则 lite 被成本反噬（风险表新增）。
- **Q2 consult 不可完全折叠（修正我方上轮判断）**：低风险但多方案/命名影响一致性/测试策略影响维护成本的场景存在，需一次 consult 或 decision record。落为 Y1-D10 的 OR 公式，保住既有多方案 consult guard。
- **Q3 大小不只驱动验证（拓宽我方 Y1-D7）**：大 scope 是协调风险，可抬仪式（分类置信度/触面广度/合并复杂度）也可抬验证；仍**绝不降档**。
- **Q4① 不新增第 8 节点**（确认我方）：横切 resolver/capability + EventJournal 更贴合现有 7 节点模型。
- **Q4② carry-forward `risk_envelope` 而非裸 tier**（落为 Y1-D9）：`effective tier = max(本节点判档, 未解除风险 floor)`；下游变轻须证明。
- **Codex 留作设计的 open question**：① `risk_envelope` 是否作 Y1-D9 核心术语（本版已采纳）；② `needs_consult` 触发时是只开 consult 还是把整档抬到 standard（移交设计）。

### Codex round-2 采纳（保留）

- **R2 不可升格为协议真相源**：只借"自适应 + 显式豁免"模式，另立协议层 `traceability-policy`，不把 R2 当 hard guard。
- **各产物下限不统一**：dev_task/dispatch brief 必含目标/范围/禁止/验收，review 必逐项 pass/fail/unknown，archive 必含完成证据 + 未覆盖风险——archive 不可压"一行+豁免"。
- **B1 骨架太薄**：至少含 `actor/classified_by`、`subject_id`、`change_summary`、`profile`、`risk_basis`、`touched_surface[]`、`negative_evidence[]`、`waivers[]`、`evidence_refs[]`、`verification_refs[]`、`approver/authorized_by`、`timestamp/idempotency_key`。
- **B3 与 BR6 同源但不等价**：建模为 `waivers[]` + `negative_evidence[]`，关联但不合并。
- **EventJournal 事件缺口**：当前无 `collaboration_profile_decided`/`waiver_recorded`/`risk_basis_recorded`；须新增并与 Console schema 双侧对齐。
- **深度提示**：`analysis_depth_hint = sc-design`（high）。

### Codex round-1 关键挑战（保留）

- 最大失败模式 **risk laundering**：防法 = 规则 floor、只升不降、新增 touched surface/测试失败/红旗时自动重算且只升级。
- AI 自评须交**负证据**。
- **节点层 always-on 文案必须同步改**。
- 不得降级 `analysis.consult` 的 `governance_critical` 语义。
- PAIBAN 不完全跳过，lite 缩为"在手文件快扫 + 命中即升级"。

## 界定实测与分类器设计（yudao/web2 实证 · Codex round-4 确认）

> 用一个真实 Java/yudao(RuoYi 系) + web2 后台项目（25 个真实需求：市场/钱包/积分/任务/社交/夺宝等模块）实测本界定。**Codex round-4（job_37b7b4e7e2d9）确认"可进 technical_design"**，但路径判不够、需先冻结分类器。

**实测分布**：naive"碰 schema/接口 → full" → **25/25 ≈ 100% full**（减负归零，坐实风险）；改"加法 vs 破旧 + 钱看读写 + 权限点≠安全模型 + 按子任务判" → **约 8/23 ≈ 35% full · 30% standard · 35% lite**，8 个 full 全是钱/不可逆核心（积分账本/结算/发奖/数据清理）。

**5 条判级原则**：① 看 diff 不看词；② 钱看读写；③ 接口看加/破 + 是否跨模块 `*-api`；④ 权限点≠安全模型；⑤ 按子任务判。

**分类器 = Option B（路径 + 语义信号，Codex round-4 修正"路径不够"）**：路径/正则只是第一层，**假阴性即 laundering 洞**。必叠加 diff 之外信号：
- SQL **AST**：`ALTER ADD NOT NULL DEFAULT` / 新唯一索引 / 默认值变更（看似加法、实则锁表或改语义）→ 至少 standard。
- Spring **route inventory**（shadow route）、Java **方法签名 diff**（破接口）。
- **调用图到 money-sink**（间接写钱：反射 / event / MQ / listener / schedule）+ MyBatis XML 扫描。
- **配置敏感项表**（金额阈值）、**权限/认证注解变更**、**枚举/字典/状态机变更**。

**防假阳性（否则退回 100% full）**：`*-api` 三分 —— `api-additive-readonly`(不升) / `api-additive-write`(standard) / `api-breaking`(full)；权限 —— 加 key=routine 不升，绑数据范围/角色默认授权/拦截器/租户隔离=full。

**进 technical_design 前必须冻结（Codex round-4）**：① 分类器输入信号集；② yudao money-sink 枚举（钱包/订单/结算/流水/冻结/退款…）；③ `risk_envelope` 数据结构（typed surface_ref + typed 关闭条件）；④ verification 矩阵（含 sensitive-domain 加码）；⑤ sc 豁免语义；⑥ `needs_consult` 触发=只开 consult vs 抬 standard（round-3 遗留）；⑦ SQL `ADD NOT NULL DEFAULT`/index/constraint 是否 standard 起步。

## 四、功能 / 范围

**做什么**：

1. 定义 `collaboration_profile` 解析器：现有风险信号为输入、**主轴=风险**，输出**仪式基线档** + 结构化 policy 字段（Y1-D8）；含 **`risk_envelope` carry-forward**（Y1-D9）与 **`consult_required` 语义覆盖公式**（Y1-D10）。
2. 为每档绑定**仪式基线套餐**（哪些协商/反思/扫描/闸门必须、可缩、可省），并接既有 guard（`pre_write_spec_consult_required` 等）作语义覆盖。
3. 定义**产物 B1/B2/B3 语义**：扩展骨架字段集、各产物 `artifact_minima`、`waivers[]`/`negative_evidence[]` 格式。
4. 定义**验证旋钮**：`verification_minimum` 矩阵 + 跳过→waiver→archive 风险链。
5. 立**协议层 `traceability-policy`**（借鉴 R2）+ 新增 EventJournal 事件类型并与 Console schema 双侧对齐。
6. 落地到节点 manifest / capability（**声明式、7 节点内横切**）；同步修订节点层 always-on 文案（仪式/产物/验证）。
7. anti-laundering：规则 floor、只升不降、未知默认 full、`risk_basis` + 负证据 + 显式豁免留痕；**`negative_evidence` 机械自证快路径**（classifier/白名单/grep 自动生成，Q1）。

**覆盖范围**：`su-ccb-claude-plugin/`（7 节点 manifest / capability / guard / consult subflow / 新 trace-policy / 事件 schema）。Console（su-oriel）需同步事件枚举投影。

## 五、业务规则（候选）

- BR1 机制保留，仅"应用"按风险门控（不删任何防线）。
- BR2 风险判定**显式且留痕**（`risk_basis` 落 EventJournal/frontmatter），禁止静默降级。
- BR3 **保守默认**：风险不明 / 未分类 → full。
- BR4 **高风险 hard-list** 永远 full，不可降级（用户普通授权也不可降 hard-list）。
- BR5 规则定下限，**AI 只能升不能降**；新增 touched surface / 测试失败 / 红旗 → 自动重算且只许升级。
- BR6 走低档须附**负证据**（`negative_evidence[]`），且尽量**机械自证**（classifier/路径白名单/grep 自动生成，非手写长篇——Q1）。
- BR7 **（仪式）** lite 仍保留 review；PAIBAN 缩为在手文件快扫 + 命中即升级；协商缩为**可选**（默认不开、可叫回；"可"的主语是规则/人/复核，**非 Claude 自降**）——但受 BR14 语义覆盖约束；终板待用户（见七）。
- BR8 不降级 `analysis.consult` 的 `governance_critical` 语义。
- **BR9（产物·骨架恒定）** 任何档位必留可追溯骨架（扩展字段集），跨档不可降为无；`risk_basis` 不吞结构化字段。
- **BR10（产物·分类下限）** 详略随风险伸缩，但**各产物类型设各自下限**（`artifact_minima`）：requirement/design 可极简或显式豁免；dev_task/dispatch brief 必含目标/范围/禁止/验收；review 必逐项 pass/fail/unknown；archive 必含完成证据 + 未覆盖风险，**不可压一行**。
- **BR11（产物·省必显式豁免）** 任何省略写明 `waivers[]`，与 BR6 `negative_evidence[]` **关联但分离**。
- **BR12（验证门）** `verification_minimum` 随 scope/风险伸缩但永不归零：**lite 对代码/逻辑改动至少 1 个目标测试（happy path）**；**但 money/auth/permission/契约/SQL 迁移 触面的改动即便判 lite，也至少 happy + 1 边界/负例**（Codex round-4）；仅纯非逻辑改动可静态/grep + 显式豁免，且"非代码"按**内容**判（配置/i18n/字典/yaml 可能含逻辑）、不按扩展名（覆盖需求描述旋钮 C 的"lite=静态/grep"表述）；standard=单测+关键集成；full=全量+集成+E2E。跳过验证必进 `waivers[]` 且落 archive 剩余风险。
- **BR13（主轴）** 分级主轴=**风险**；大小/scope **绝不降档**，作只升不降放大器，可**抬仪式或抬验证**（Q3），不得降仪式。
- **BR14（consult 语义覆盖）** `consult_required = tier_package.consult || decision_shape.needs_consult || open_red_flags.any_open || hard_list_requires_consult`；**既有 guard（`pre_write_spec_consult_required`、`pre_freeze_spec_provenance`）不可被低档标签绕过**（Y1-D10）。
- **BR15（risk_envelope carry-forward）** 跨节点传**类型化 `surface_ref`**（table / API / money-sink / permission-scope）而非裸 tier；关闭条件**类型化**——`schema_decision_ref` + `migration_verified_ref` + `consumer_contract_ref`，**非泛 `decision_refs`**（否则"建表已批"被误读成"后续用表都低危"，成新洞，Codex round-4）；下游 `effective tier = max(本节点判档, envelope 未关闭 floor)`（Y1-D9）。
- **BR16（sc 能力基石）** sc 指令是**能力底座、不属可降仪式**：**节点推荐 sc 集必须覆盖或显式豁免**（`skip_with_provenance`："无需 X，因为无业务语义变化"）——非字面跑全部 sc，也非因 lite 静默跳过（旋钮 A 中并列的 sc 以本条为准，Codex round-4 修正）。随档位伸缩的只有 consult / 反思 / must-ask / PAIBAN / review 与产物·验证深度。〔2026-06-21 用户 + Codex round-4：sc 是本地廉价的能力增强、非跨方协调成本〕

## 六、边界 / 不做项

- 不删除任何防线机制；不降低高风险改动的安全保证；不允许静默降级。
- **不把 lite 做成"无产物 / 砍审计链 / 跳验证"**——产物可瘦身不可消失（BR9），验证可缩不可归零（BR12）。
- **不让低档标签绕过既有 consult/决策 guard**（BR14）；**不让下游节点凭空变轻**（BR15 risk_envelope）。
- **不新增第 8 节点**——7 节点内横切扩展（Y1-D9）。
- **不把 R2 当协议层 hard guard**；**不输出裸 `lite` 字符串**、**不做二元组**（Y1-D8）。
- **不以"大小"为分级主轴、不让大小降档**（Y1-D7）。
- **不让 default-deny 退化成"每次手写长证明"**——须机械自证快路径（BR6/Q1）。
- 不在本需求重写节点内核架构；不新造与 scope/decision_shape/guard 并行的第二套 risk 真相。

## 七、开放问题 / 假设

> 含需用户拍板项与移交技术设计项。

- **需用户拍板（唯一剩项·仪式维度）**：lite 档协商**基线**缩为可选 vs 完全免（即 `tier_package.consult` 的 lite 取值）——无论选哪个，BR14 语义覆盖恒生效（多方案/红旗仍强制 consult）。Claude 倾向：缩为可选。
- **已澄清（不再开放）**：① 产物随 lite 砍=否；② 主轴=风险；③ resolver 形态=option C；④ 各产物下限=不统一；⑤ 协商 vs 判档=判档一次 + 语义覆盖（Y1-D10）；⑥ 7 节点内还是第 8 节点=7 节点内横切（Y1-D9）。
- **交技术设计（sc-design 深度）**：① profile 存 state 还是只作 EventJournal；② resolver 与既有 capability/guard/consult subflow 衔接；③ hard-list 精确枚举与维护位置；④ 自动重算钩子落点；⑤ 扩展 B1 骨架终集 + 各产物 `artifact_minima` 矩阵；⑥ `verification_minimum` 矩阵；⑦ `traceability-policy` 命名落点 + 新事件类型 + Console 投影范围；⑧ **`risk_envelope` 的数据结构、关闭条件（decision_refs）、carry-forward 机制**；⑨ **`needs_consult` 触发时只开 consult 还是抬整档到 standard**（Codex round-3 open q）；⑩ **机械自证（classifier/白名单/grep）的实现与可信度**。
- **补充维度（设计需纳入）**：不确定性/上下文完整度、可回滚性、可测试性、状态/并发影响、外部消费者、数据敏感性、成本/许可证、多 worktree/merge 复杂度、是否用户可见。
- **假设**：3 档（仪式基线）足够；现有风险原语足以作 resolver 输入；Console 需展示/查询这些留痕（否则可见性缺口——设计须验证）。

## 八、拆分预览

> 起点，非最终拆分。

1. 设计 `collaboration_profile` 解析器（风险信号 → 仪式基线档 + option C 字段 + `consult_required` 公式 + `risk_envelope`）+ hard-list + anti-laundering + 机械自证快路径。
2. 定义产物 B1/B2/B3：扩展骨架 + 各产物 `artifact_minima` + waivers/negative_evidence 格式。
3. 定义验证旋钮：`verification_minimum` 矩阵 + 跳过→waiver→archive 风险链。
4. 立 `traceability-policy` + 新增 EventJournal 事件类型 + Console schema 双侧对齐。
5. 落地 7 节点 manifest / capability（声明式横切）+ 接既有 guard 作语义覆盖 + 同步改 always-on 文案。
6. 迁移现有流程 + 测试 + 灰度（先 lite 覆盖明显低风险类，full 行为不变兜底）。

## 十三、风险

| 风险 | 说明 | 处理 |
|---|---|---|
| **risk laundering（最大）** | 低档标签同时降协商/产物/验证，或下游凭空变轻 | 规则 floor + 只升不降(BR5) + 未知默认 full(BR3) + 负证据(BR6) + 主轴=风险(BR13) + **risk_envelope carry-forward(BR15)** + 自动重算 |
| **consult 被低档绕过（Codex round-3 Q2）** | consult 完全折进套餐 → 弱化既有多方案/红旗 consult guard | **consult_required OR 公式(BR14)**，既有 guard 不可绕过 |
| **下游节点 laundering 洞（Codex round-3 Q4②）** | 节点完全独立判档 → 上游未解除风险被下游 lite 绕过 | **carry-forward risk_envelope 而非裸 tier(BR15)**；下游变轻须证明 |
| **default-deny 成本反噬（Codex round-3 Q1）** | 每次手写长证明 → lite 失去减负意义 | **机械自证快路径**(BR6/Q1)：classifier/路径白名单/grep 自动生成负证据 |
| **轻量误伤产物/验证** | lite 误做成"砍文档/省留痕/跳验证" | B1 骨架恒定 + 各产物下限(BR10) + 验证永不归零(BR12) + 省必豁免(BR11) |
| **EventJournal 事件缺口** | 新留痕塞泛事件→Console 不可见或 schema 拒 | 新增事件类型，plugin↔Console schema 双侧对齐 |
| R2 抽象越权 | 软表达规范被误当硬治理规则 | 另立 `traceability-policy`，借模式不升格 |
| 反讽式复杂 | 三旋钮/横切层自身变新"过重" | 仅仪式分 3 档；产物/验证走"恒定下限+自适应"；不新增节点(Y1-D9)；policy 字段机器可审计 |
| 弱化治理 | 误降 governance_critical 协商 | BR8 + BR14 不降该语义，只改激活时机 |

## Claude 解读

Y1 是 CCB 协作框架的**校准型**改动：把仪式从 always-on 改成按风险触发，核心 = `collaboration_profile` 解析器（复用既有风险原语）。经用户对话 + Codex round-2/3/4 + **真实 yudao 项目实测**，定型为：三旋钮（仪式/产物/验证）+ 单主轴（风险）+ 7 节点内横切（非第 8 节点）+ `risk_envelope` carry-forward + consult 语义覆盖 + **分类器 Option B（路径 + 语义信号）** + sc 能力基线 + 验证底线。实测：naive 100% full → 重定义 **35% full**。Codex round-4 确认**可进 technical_design**（走 sc-design 深度）。

**4 锚点反思（round-4 对 Codex job_37b7b4e7e2d9 + 用户两处修正）**：

- **我同意的**：Codex 确认设计成立、可进设计；risk_envelope / 三旋钮 / 语义覆盖方向都对。用户两处修正也认同——sc 是**能力基线非仪式**（本地廉价、非跨方协调）、lite 代码改动**至少一个目标测试**（省协调不省"证明能跑"）。
- **我修正的**：① 原以为"路径机器判"够——Codex 证明**假阴性是 laundering 洞**（间接钱流 / shadow route / `ALTER NOT NULL DEFAULT` / 配置阈值），必须升级 **Option B** 加语义信号；② `*-api` 一刀切 full 会退回 100%，改**三分**；③ sc"全做"应是"**节点推荐集覆盖或显式豁免**"，非字面全部；④ risk_envelope 不能用泛 `decision_refs`，要 **typed surface_ref + typed 关闭条件**，否则"建表已批 → 后续低危"是洞。
- **我的盲点**：money/auth/契约/迁移触面**即便 lite 也需 happy + 边界**；"非代码"要看**内容**非扩展名。
- **接下来**：7 个 must-freeze 项进 technical_design 先冻结（分类器信号集 / money-sink 枚举 / risk_envelope 结构 / 验证矩阵 / sc 豁免 / needs_consult 抬档语义 / SQL-ADD 默认档）。

**must-ask 扫描**：内部协作协议改动，不触及最终用户权利/隐私/对外成本/合规；唯一用户拍板项 = lite 协商基线"可选 vs 全免"（非阻塞，因 BR14 语义覆盖影响面已收窄）。
## 歧义点

**仅剩 1 项需用户拍板（非阻塞）**：lite 协商**基线**（`tier_package.consult` lite 取值）可选 vs 完全免；BR14 语义覆盖恒生效（多方案/红旗强制 consult），故只决定"**纯低危、无任何信号**"的改动跑不跑基线协商。Claude 倾向可选。

**进 technical_design 前必须冻结（Codex round-4，见「界定实测与分类器设计」节）**：① 分类器输入信号集（路径 + SQL AST + route inventory + 方法签名 diff + money-sink 调用图 + MyBatis/MQ/event sink + 配置敏感表 + 注解/枚举/状态机）；② yudao money-sink 枚举（钱包/订单/结算/流水/冻结/退款…）；③ `risk_envelope` 数据结构（typed surface_ref + typed 关闭条件）；④ verification 矩阵（含 sensitive-domain 加码）；⑤ sc 豁免语义；⑥ `needs_consult` 触发=只开 consult vs 抬 standard（round-3 遗留）；⑦ SQL `ADD NOT NULL DEFAULT`/index/constraint 是否 standard 起步。均交设计、不阻塞立项。
## 保真差异

派生自 de18fc 审计 Y1 finding + 2026-06-21 用户多问，非单一 verbatim。保真差异链：

- **round-1**：初稿"新造 risk model" → 改 resolver-over-existing-signals（Y1-D1）+ 补 risk laundering。
- **用户对话**：产物维度（Y1-D5）、主轴=风险（Y1-D7）、"可选"主语=规则/人非 Claude、判档 vs 协商（Y1-D10）、7 节点内非第 8 节点（Y1-D9）；后续 sc 重归类为能力基线（BR16）、lite 验证底线收紧（BR12）。
- **round-2（job_2080cac0f933）**：R2 不升格、各产物下限不一、扩展 B1、拆 B3/BR6、验证旋钮（Y1-D6）、option C（Y1-D8）、事件缺口。
- **round-3（job_5828bfb82db1）**：否决"consult 完全折叠" → OR 公式（Y1-D10）、risk_envelope（Y1-D9）、不加第 8 节点、Q3 大小可抬仪式。
- **round-4（job_37b7b4e7e2d9）**：真实 yudao 项目实测 100%→35% full；确认可进 technical_design；修正路径判 → **Option B 加语义信号**、`*-api` 三分、sc"覆盖或豁免"、验证 sensitive 加码、risk_envelope **typed surface_ref + typed 关闭条件**；列 7 项 must-freeze。

**采信纪律**：各轮关键引用均经 spot-check（state-schema / guard-registry `pre_write_spec_consult_required`·`pre_freeze_spec_provenance` / global.yaml 字段与 guard 确存）；round-4 Codex 自述未见 25-需求实测原表（该表在对话中），本版已补「界定实测与分类器设计」节。frontmatter `analysis_input_hash` 经本次 `applyRequirementAnalysis` 依当前 title+需求描述重算。
