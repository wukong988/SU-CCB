---
doc_type: technical_design
requirement_id: yhbwmdxilidcvp0eh4mcwhud
title: "技术设计：协作流程按风险分级 · collaboration_profile resolver"
status: design
expression_spec: v1
created: 2026-06-21T16:49:44.000Z
consult_refs:
  - requirement-round-2: job_2080cac0f933
  - requirement-round-3: job_5828bfb82db1
  - requirement-round-4: job_37b7b4e7e2d9
  - design-round-1: job_c53f2160d4eb
---

# 技术设计：协作流程按风险分级

## 一、设计概述

把需求 mcwhud 的"按风险分级"落成一个**可执行、可机器审计**的解析器 `collaboration_profile`：每个改动进 7 节点任一时，它读既有风险信号 + 扫 diff，判出**仪式档（full/standard/lite）**并附结构化策略字段，决定这一趟"跑多重"——高风险全套、低风险精简，但**产物 / 验证 / 留痕 / sc 的底线在哪一档都不松**。核心不是新造风险模型，而是**把已有信号 + diff 事实接到协作强度上**，并用"加法 vs 破旧、钱看读写、按子任务判"把界定划准。真实 yudao(RuoYi 系)项目 25 个需求实测：naive"碰 schema/接口→full"=100% full → 本界定 ≈ 35% full / 30% standard / 35% lite。

| 维度 | 决定 |
|---|---|
| 形态 | 新 capability `collaboration.profile`，7 节点声明式横切，**非第 8 节点**（Y1-D9） |
| 落地 | **一次到位**（L1+L2 分类器完整后上线，用户拍板①） |
| 判定 | **两次**：计划判（planned）+ review 用实际 diff 覆核（actual，Codex design-round） |
| 输出 | option C：仪式档 + 结构化策略字段（机器可审计，Y1-D8） |
| 主轴 | 风险（错了多严重）；大小只升不降放大器（Y1-D7） |

## 二、方案与架构

### 2.1 resolver 位置与接线

- 新 capability `collaboration.profile`（`references/kernel/capabilities/global.yaml`），criticality `governance_critical`。
- 7 个 node manifest **声明式引用**它（不在散文里隐式约定）；节点进入时调用 resolver 得到本节点 profile，按 profile 调节本节点动作 + 同步修订各节点"一律全套"的 always-on 文案。
- 输入：既有信号（`scope_assessment` complexity/impact/red_flags、`decision_shape` needs_consult/multi_options、capability criticality、F7 evidence、dispatch risk_level）+ **classifier 的 touched_surfaces**。
- 立 `references/kernel/traceability-policy.md`：借 `document-expression-spec` R2 的"自适应 + 显式豁免"模式，**不升格 R2 为协议 hard guard**（Y1-D5）。

### 2.2 分类器（两层 + coverage，一次到位）

```
diff ──▶ L1 路径/diff 快判 ──▶ L2 语义信号 ──▶ touched_surfaces + classifier_coverage
```

- **L1（路径/diff）**：`CREATE TABLE` / `ALTER ADD … NULL` / 新 controller 文件 = 加法；`ALTER MODIFY|DROP|RENAME`、改 `*-api/**`、改现有方法签名 = 破旧 → full-surface。
- **L2（语义信号）**：SQL **AST**、Spring **route inventory**（shadow route）、Java **方法签名 diff**、**调用图到 money-sink**、MyBatis XML、MQ/event/listener/schedule sink、配置敏感项表、权限/认证注解、枚举/字典/状态机。
- **coverage 兜底（Codex design-round 关键）**：分类器对某 diff **无法解析的语义面** → `classifier_coverage=partial`，该面 **floor=standard/full、绝不降 lite**。即使"一次到位"，反射/MQ/XML 等残留盲区仍按此从严——把"未知"当"危险"，不当"安全"。

### 2.3 三档套餐（档位 → 固定动作，查表非判断）

| 动作 | FULL | STANDARD | LITE |
|---|---|---|---|
| 协商 | 强制、可多轮 | 一次（最高杠杆点） | 默认关（可叫回）+ 语义覆盖 |
| 反思 | 完整 4 段 | 关键点 | 一句话 |
| PAIBAN | 全量 | 在手+命中升 | 快扫+命中升 |
| review | 全维度 | 聚焦改动面 | 轻量保留 |
| must-ask | 全 12 类 | 命中类 | 一般无 |
| **sc 能力** | 恒做 | 恒做 | 恒做（节点推荐集，覆盖或 `skip_with_provenance`） |
| 产物 | 完整 | 聚焦（spec 含验收） | 极简 + 骨架必留 |
| 验证 | 全量+集成+E2E/人工 | 单测+关键集成 | ≥1 happy；sensitive 触面 +边界/负例 |
| 留痕 | 完整 | risk_basis+负证据 | 一行+自动生成 |

### 2.4 语义覆盖（三型，Codex design-round 修正"一律 consult-only"）

`semantic_overrides[]`，按触发源给不同强度（只升不降）：

| 触发 | 覆盖类型 | 效果 |
|---|---|---|
| `decision_shape.needs_consult`（低危多方案） | `consult_only` | 仅强制开协商，不抬档 |
| 需决策记录（命名/测试策略影响一致性） | `consult_plus_decision_record` | 协商 + 落 `governance.decision_record` |
| `open_red_flags` / hard-list 命中 | `tier_floor` | **抬 effective_tier 或阻断至 red flag closed**，不得只 consult-only |

→ 护住既有硬 guard `pre_write_spec_consult_required`（multi_options→必 consult）、`pre_freeze_spec_provenance`（红旗→必决策证据）。

### 2.5 risk_envelope（typed surface + 按类型关闭，Codex design-round）

跨节点传"未解除高危面集合"，非裸 tier。`effective_tier = max(本节点判档, 任一 not-closed surface 的 floor)`。

## 三、数据结构 / schema 变更（用户拍板②：做）

### 3.1 `collaboration_profile`（resolver 输出 · option C）

```yaml
collaboration_profile:
  ceremony_tier: full | standard | lite
  classifier_coverage: full | partial          # partial → 未覆盖面不得 lite
  pass: planned | actual                        # 两次判定
  consult_required: bool
  semantic_overrides: [ { trigger, type: consult_only|consult_plus_decision_record|tier_floor } ]
  artifact_minima: { requirement, technical_design, dev_task, review, archive }  # 各产物下限
  verification_minimum: static | targeted | targeted_plus_edge | integration | full
  risk_basis: string
  negative_evidence: [ string ]                 # 机器自证(classifier 生成)
  waivers: [ { action_or_artifact, reason } ]
  evidence_refs: [ string ]
```

### 3.2 `risk_envelope`（state-schema 新增）

```yaml
risk_envelope:
  - surface_ref: { type: table | api | money_sink | permission_scope, id: string }
    opened_by: <node/task ref>
    status: open | partially_closed | closed
    close_evidence:        # 按 surface 类型（Codex design-round：三件套不通用）
      # table:           migration_verified_ref + rollback_or_compat_ref
      # api:             contract_test_ref + backward_compat_ref
      # money_sink:      invariant_ref + idempotency_ref + reconciliation_ref
      # permission_scope: authz_matrix_ref + privilege_negative_test_ref
```

### 3.3 EventJournal 新事件（plugin `appendEvent` + Console `EVENT_JOURNAL_EVENT_TYPES` 双侧对齐）

- `collaboration_profile_decided`：承载 `tier / pass / risk_basis / negative_evidence / waivers / verification_minimum / classifier_coverage / semantic_overrides`（**合并 risk_basis，不搞碎事件** — Codex 提示 + 用户②）。
- `risk_envelope_updated`：surface open / partially_closed / closed 变更。

### 3.4 `sink_manifest`（项目级可配，Codex design-round）

money-sink **不在 kernel 硬枚举**；项目级 manifest 标注 service / table / api / event / topic。判定因子：
- 改 sink service/mapper/table、实现余额/结算/对账逻辑 → **full**
- 新增对 sink 接口的普通调用（consumer）→ **standard**
- 只读 sink 查询 → lite/standard
- **无法解析调用链 → standard 起步**（不过度承诺调用图）

## 四、核心流程 / 逻辑

### 4.1 端到端走查（三个真实 yudao 需求）

- 🟢 **话题管理**：扫 diff = 复用现有表、只加 controller 端点（L1 加法、L2 无命中）→ lite → 不协商 / 一句反思 / 静态+1 happy 测试 / 轻 review / 一行归档。
- 🟡 **任务模块**：新模块、新表、**调** PointApi 发积分（consumer，非写余额）→ standard → design 处一次协商 / 目标测试(完成→发积分集成) / 聚焦 review。
- 🔴 **市场结算批量操作**：diff **写** points 余额、批量改 settlement → money-sink implement → full → 强制协商 / 全量+集成测试(正确性/幂等/并发) / 全维度 review / 完整归档。

### 4.2 两次判定（planned + actual）

- **planned-pass**：design/dispatch 时按**计划改动**判档，驱动本程仪式。
- **actual-diff-pass**：review 时按**实际 diff** 重判；若实际触面 > 计划（如计划 lite 但实际写了余额）→ 只升不降、review 打回升档。堵"计划判轻、实际碰钱"的缝。

### 4.3 只升不降 + carry-forward

中途冒（碰新面/测试挂/红旗/多方案）→ 自动重判、只升不降；节点结束把更新后的 `risk_envelope` 传下游；下游变轻须按 3.2 的 typed close_evidence 证明 surface 已关闭。

## 五、测试策略

- **classifier 单测**：每条 L1 路径规则 + L2 信号（SQL AST / route / 方法签名 / 调用图 / 注解枚举）各配 fixture。
- **anti-laundering 用例（必过）**：`ALTER ADD NOT NULL DEFAULT`、新唯一索引、shadow route、经 MQ/反射间接写钱、配置改金额阈值 → **断言不得判 lite**。
- **两次判定用例**：planned 与 actual 背离（计划 lite / 实际碰 money-sink）→ 断言 review 升档。
- **risk_envelope 用例**：建表子任务 full → 用表子任务仅在 close_evidence 齐时可 lite。
- **golden 分布回归（防退回 100%）**：以真实项目 25 需求为 corpus，断言分布 ≈ 35% full / 30% standard / 35% lite，偏离即报警。

## 六、边界 / 不做项

- 本设计**不实现 classifier 代码**（这是 design；实现在后续 task_breakdown→实施）。
- **不改 yudao 项目本身**（classifier 只分析其 diff）。
- 不删任何现有防线 / guard；不降 `governance_critical` 语义。
- **不在 kernel 硬枚举 money-sink**（项目级 `sink_manifest`，实施时填）。
- 不重写节点内核架构（按既有 `.node.md` + capability 扩展）。

## 七、风险

| 风险 | 处理 |
|---|---|
| L2 仍有解析盲区（反射/MQ/XML） | `sink_manifest` + 无法解析→standard 起步 + `classifier_coverage=partial` 从严 |
| 一次到位 → 落地周期长 | 用户已接受①；lite 的**采用**可分阶段灰度（先覆盖明显低危类，full 兜底），但 classifier 完整后才开 |
| EventJournal schema 漂移（plugin↔Console） | 双侧对齐新事件枚举，合并事件减碎 |
| semantic_overrides 误用 | 三型明确；red flag/hard-list 必 `tier_floor`，不可被 consult_only 替代 |
| money-sink/敏感配置漏列 | 项目级可配 + review/archive 复核 + 未知从严 |

## 八、用户拍板闭环记录

| # | 拍板项 | 用户决定 | 理由 |
|---|---|---|---|
| ① | classifier 落地策略 | **一次到位**（L1+L2 完整后上线） | 杜绝分期窗口的假阴性 laundering；接受落地周期更长、新增解析依赖 + CI 成本 |
| ② | 新增 EventJournal 事件 + `risk_envelope` state 字段（schema 变更） | **做**（Console 投影同步，合并事件不搞碎） | 留痕是档位无关不变量，需结构化承载 |
| ③ | lite 协商基线 | **可选**（默认关、可叫回，语义覆盖恒生效） | 最便宜的 anti-laundering 保险；多方案/红旗仍强制协商 |

## 九、替代方案（已拒）

- 纯 AI 判级 → 不可审计，违 anti-laundering。
- 纯路径 L1 → 假阴性洞（Codex round-4 实证）。
- 分期上线 → 分期窗口 laundering 风险（用户选一次到位）。
- 第 8 节点 → 改状态机 + transition 面、犯反讽式复杂（Y1-D9）。
- 二元组（仪式档+产物档）→ 诱导产物降档（Y1-D8）。
- 语义覆盖一律 consult-only → red flag/hard-list 需 tier_floor（Codex design-round）。

## 十、Codex 协商摘要 + 4 锚点反思

**协商**：需求阶段 round-2/3/4 + 技术设计 design-round（job_c53f2160d4eb）共识：方案可落地，但 classifier "覆盖度" + envelope "类型化关闭" 必为设计核心。

**4 锚点反思（design-round）**：
- 我同意：semantic_overrides 三型、SQL-ADD 阶梯+full 升级条件、`classifier_coverage` 保守兜底、`sink_manifest`+解析不了 standard 起步、typed close_evidence + `partially_closed`。
- 我修正：原 ⑥"语义覆盖一律 consult-only"过统一（红旗/hard-list 须 tier_floor）；原 ⑦"SQL-ADD 一律 standard"漏 full 升级条件。
- 我盲点：**两次判定**（planned + actual，review 用实际 diff 覆核）——我只设计判一次；漏 2 个用户拍板（分期偏重、解析依赖成本，已并入①）。
- 接下来：进 task_breakdown 拆分实现（classifier L1/L2、sink_manifest、risk_envelope state、新事件、节点接线、traceability-policy、测试 corpus）。

## 十一、下一步

需求侧目标含交付实施 → 建议进入 **task_breakdown**：按"classifier(L1/L2) / sink_manifest / risk_envelope state + 新事件 / 7 节点接线 + always-on 文案 / traceability-policy / 测试 corpus / Console schema 同步"切子任务，钱/契约/迁移类子任务 full、纯加法 manifest 文案类 lite——即本设计自身按本规则分级实施。
