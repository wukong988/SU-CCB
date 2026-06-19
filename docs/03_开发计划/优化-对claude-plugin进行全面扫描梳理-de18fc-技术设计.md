---
id: td-de18fc-plugin-audit-methodology
title: "优化：对claude-plugin进行全面扫描梳理 — 技术设计 + 体检报告 + 整改单"
doc_type: technical_design
requirement_id: cmqi4j0np74f1d62fcdde18fc
expression_spec: v1
updated: 2026-06-17
---

# 优化：对 claude-plugin 进行全面扫描梳理 — 技术设计 + 体检报告 + 整改单

> 一句话：本文 = 这次审计的**方案（怎么扫）+ 执行结果（体检报告 + 整改单）**，一份看全 ｜ 最后更新: 2026-06-17
>
> **无独立 status** —— 跟随 requirement `cmqi4j0np74f1d62fcdde18fc`。
> 需求决策已在分析阶段锁定并经用户拍板（B+ 形态、codex-skills 仅作证据、grace 守约、3 轴判过重）。
> **本文只诊断 + 给整改建议，不含任何已执行的删改。** 真要删改的，逐项拆成任务、经用户批准后另行执行。

## 一、设计概述

**目标对齐**：需求要给「正在运行的 plugin 框架」做体检并出整改清单。但这个框架的"活性"很特别——它大量靠**约定和协议**而非普通代码 import 维系：skill 靠目录被发现、能力靠 ID 在运行时解析、kernel 文件靠路径约定被读、Console 镜像协议概念。所以审计最大的坑是：**用"没人引用"草率判一个东西是死代码，结果误删了一条靠约定存活的安全防线**。本文用「两层覆盖 + 排除式判死 + 证据强度标注 + 人机分工」把这个坑堵死，让"全面"可核验、"可删"有据、"防线"不误伤。

**总体判断（回答原话四问）**：

| 你问的 | 结论 | 一句话 |
|---|---|---|
| 是否**过重** | **是，但重在流程、不在代码** | 真正压秤的是"一刀切的协作仪式"和"7 个节点手册逐字重复的骨架"，不是 lib 的 24.8K 行（agent 根本不全载入） |
| **旧版本无效机制/逻辑** | **有，且有 4 处自相矛盾** | 一批"v0.4 删除"标记早过期（现 v1.2.1）；Epic 协议文档写"已退役"但字段还在且零引用；su-plan 删除期限两处打架 |
| **skills/节点机制冗余** | **局部有** | 最硬的是"拍板扫描"段 4 份逐字复制 + 悬空引用；7 个节点手册整套骨架模板化逐字重复 |
| 是否**过于协作冗余** | **是，这是最大问题** | 核心四仪式（协商 / 4 段反思 / 必问扫描 / 拍板门）对任何改动一刀切，**没有"小改 = 轻流程"的路**，框架还白纸黑字反复强化"即使改个变量名也要协商" |

| 项 | 说明 |
|----|------|
| 名称 | de18fc plugin 元审计 · 方法学 + 执行结果 |
| 核心职责 | 定义审计的覆盖/判死/矩阵/分工方法学，并承载扫描结果（体检报告 + 整改单） |
| 设计原则 | 两层覆盖（可核验）· 排除式判死（不误删）· 证据强度显式（不过度解读）· Claude 兜底判断 |
| 需求来源 | `docs/02_需求设计/优化-对claude-plugin进行全面扫描梳理-de18fc-需求.md` |
| 覆盖范围 | 如何扫 + 扫出什么 + 怎么改（整改单）；清理目标范围 = `su-ccb-claude-plugin/` |
| 不覆盖 | 任何删改执行、codex-skills/Console 的清理、新依赖/新文档分类 |

---

# 第一部分 · 方法学（怎么扫的）

## 二、方案与架构

```
┌──────────────────────────────────────────────────────────────┐
│  Layer 1: INVENTORY（证明"全量扫过"）                          │
│  固定粒度枚举全部审计单元 → 100% 覆盖率可核验                    │
│  skill=目录 · node=文件 · template=文件 · kernel=文件(标类型)    │
│  · lib=顶层模块；仅对 public export/入口/generated对/死候选下钻符号 │
└────────────────────────────┬─────────────────────────────────┘
                             │ 每单元过"4 维度探针 + 排除式判死"
                             ▼
┌──────────────────────────────────────────────────────────────┐
│  Layer 2: 处置矩阵（承载"真问题"）                              │
│  finding|单元|维度|分类(5)|证据|消费者|                          │
│       consumer_strength|breakage|验证命令|confidence            │
│  无问题单元记 finding=none_observed（不硬造问题）               │
└──────────────────────────────────────────────────────────────┘
```

| 关键原则 | 说明 |
|----------|------|
| 两层覆盖 | inventory 表证明"全量扫过"，矩阵只记真问题 + none_observed；"全面"= inventory 覆盖率 100%，不靠"每单元凑一条 finding" |
| 排除式判死 | 默认不可删；只有逐条排除 7 类约定存活后才可标 `remove`（见 §2.2） |
| 证据强度显式 | 每条带 consumer_strength + confidence，防 grep 结果被过度解读 |
| Claude 兜底 | 机械测量给 Codex，留/删/合并判断与误删复核归 Claude |

**与现有系统的关系 / 边界**：

| 涉及对象 | 本设计如何动它 | 保留 / 不动什么 |
|----------|----------------|------------------|
| `su-ccb-claude-plugin/` | 只读扫描 + 出处置建议 | 不删不改任何文件（本需求内） |
| `su-ccb-codex-skills/` | 只读，作协作消费者证据 | 不审计其内部、不出清理项 |
| `su-oriel/`(Console) | 只读，作产物消费者证据 | 不碰 |

### 2.1 Inventory 固定粒度（避免验收数字漂移）

| 单元类型 | 粒度 | 基数 | 备注 |
|---|---|---|---|
| skill | 目录级 | 18 | 目录即发现入口，见判死特例 |
| node | 文件级 | 7 | `.node.md` |
| template | 文件级 | 14 | |
| kernel | 文件级 + 标 active/tool/example/compat | 62 | 类型标注影响判死 |
| lib | 顶层模块级 | 21 目录 / 64 mjs | 仅下钻 public export/generated对/死候选 |

### 2.2 排除式判死（核心防误删）

一个单元只能先叫 **`dead-candidate`**（grep 无活入边），要升级为 **`remove`** 必须逐条排除以下 7 类"约定存活"：

1. **目录发现入口** —— `.claude-plugin/plugin.json: "skills":"./skills/"`，skill 无文本入边也可能是活入口；**skill 永不靠 grep 单独判死**。
2. **动态命令** —— `/ccb:*` slash 命令、Console enqueue、dispatch parser 运行时拼接。
3. **能力 / 节点 ID 间接消费** —— capability ID、node ID 经 YAML / Markdown / generated policy / Console UI mirror 消费，无直接文本入边。
4. **路径约定读取 / 拷贝** —— `references/kernel/*`、templates、su-init scaffold 按路径读或复制。
5. **generated ↔ source 反向依赖** —— generated-validator 与 schema/source 互为依赖。
6. **Console / Codex 消费** —— Console mirror transition/capability 概念；Codex skill 读 `agent-routing-contract.md` 等契约。
7. **外部 / 历史快照兼容** —— 已安装 plugin snapshot、旧项目副本不在本仓 grep 范围；tests/examples/CHANGELOG 有时是兼容契约证据，不一概排除。

### 2.3 4 维度探针

| 维度 | 探针 | 默认倾向 |
|---|---|---|
| ①过重 | 3 轴量化：每节点实际载入(SKILL+manifest+kernel)体量 / 重复过渡代码 / 每节点强制仪式步数×风险档 | 中性 |
| ②旧机制 | deprecated 标记清单(62 处起点) + dead-candidate + 迁移残留 | 经排除式判死 |
| ③skills/节点冗余 | 18 skills 职责重叠矩阵 + 入口重复(su-plan/su-flow) + 节点机制重叠 | 防线清单默认 keep |
| ④协作冗余 | 枚举每协作触点(各节点 consult 触发/ask-routing/4 锚点/PAIBAN/sc/各门)，按风险档评估"全套仪式"是否必要 | **倒置默认：仪式步骤记 needs-justification，要保留"低风险也全套"须给理由** |

### 2.4 执行分工

| 角色 | 做什么 | 不做什么 |
|---|---|---|
| Codex / 机械扫描子进程 | inventory、raw refs、deprecated 清单、体量/仪式步数测量、candidate rows、验证命令、consumer_strength/confidence 标注 | 不单独拍板：防线项能否合并、deprecated 能否提前移除、tests/examples 是否算活消费者、流程开销是否值得牺牲安全门 |
| Claude(判断/质量门) | 最终分类、误删复核、防线裁决、follow-up 草案、用户可读取舍说明 | —— |
| 交叉 | 抽样反审分类 | —— |

> 实际执行时由 Claude 自有扫描子进程并行铺开 4 路证据（旧机制/冗余/协作/跨仓消费者），Claude 做判断，避免额外绕一轮 Codex 协作。

### 2.5 处置矩阵 schema

字段：`finding`（无问题填 `none_observed`）· `unit` · `dimension` · `classification` · `evidence` · `consumers` · `consumer_strength` · `breakage` · `verify_cmd` · `confidence`。

| 枚举 | 值 |
|------|----|
| classification | `keep` / `consolidate` / `deprecate` / `remove` / `needs-user-decision` / `none_observed` |
| consumer_strength | `runtime` / `generated` / `console-mirror` / `codex-contract` / `docs-compat` / `tests-only` / `unknown` |

### 2.6 核心流程 + 模拟示例

```
枚举 inventory(固定粒度) → 每单元: 3 轴测量 + grep raw refs
  → 过排除式判死(7 类) → 定 consumer_strength + confidence
  → 分类(keep/consolidate/deprecate/remove/needs-decision 或 none_observed)
  → 出 candidate rows + 验证命令 ──► Claude 拍板分类 + 误删复核
  → 体检报告 + 整改单 → 高置信项拆 follow-up 清理任务
```

**模拟示例**（排除式判死如何防误删）：`su-plan` grep 仅自身 + CHANGELOG → dead-candidate；过排除命中第 2 类（`/ccb:su-plan` 动态命令）+ 第 7 类（v1.5 grace）→ **不可 remove**，分类 `deprecate`。某 kernel ref 无 import 入边 → dead-candidate；过排除命中第 4 类（Console 按路径读/镜像）→ **不可 remove**，分类 `keep`。只有逐条排除 7 类后仍无活消费者才标 `remove`，且必带可复跑验证命令。

### 2.7 测试 / 验收策略

> 审计类的"测试"= 方法学健全性的验收门。

- [ ] 覆盖核验：inventory 单元数（固定粒度）== 矩阵覆盖单元数，无单元未处置
- [ ] 判死可复现：每条 `remove`/`consolidate` 的验证命令可复跑且复现"无活引用"
- [ ] 防线护栏：防线清单单元全 `keep`，除非给出强反证
- [ ] 假阳抽样：抽 N 个 dead-candidate 人工核对约定存活
- [ ] 自审对冲：④协作维度每条保留项有正面理由
- [ ] 越界检查：无针对 codex-skills/Console 的清理项；无 grace 项被提前标 remove

## 三、关键决策与取舍（含 Codex 协商 + 4 锚点反思）

- **覆盖模型**：选「两层覆盖」，**否决「每单元强制一条 finding」**——后者把"全面"做成行数游戏、逼出虚假问题。
- **判死模型**：选「排除式（默认不可删，逐条排除 7 类）」，**否决「包含式（无入边即 dead）」**——本框架活性大量来自约定/协议而非 import 图，包含式会系统性误判约定入口为死代码。
- **证据表达**：新增 `consumer_strength` + `confidence`，**否决「只给 keep/remove 结论」**。
- **工具**：选「grep/ripgrep」，**否决「madge/ts-morph 依赖图」**（新依赖且过度）。
- **落档**：方案 + 体检报告 + 整改单**合并进本技术设计文档**（用户拍板：审计的方法与结果是一条连续的事，一份看全），**否决「报告单独放 docs/05 经验沉淀」**（一次性审计报告不属可复用经验，且拆两处要开两文件）。

**Codex 协商关键挑战（被采纳）**：① `skills:"./skills/"` 目录发现 → skill 不能靠 grep 判死（改写判死模型）；② inventory 粒度不固定 → 验收数字会漂（采纳固定粒度表）；③ 约定式引用是最大盲区（产出 7 类排除清单）；④ Codex 不应单独决定防线合并/提前移除/测试算不算消费者（锐化分工边界）。

**4 锚点反思**：
- **同意**：排除式判死替代包含式是最关键修正——"无入边=dead"对靠约定存活的框架会系统性误判；两层覆盖比"每单元一条 finding"更诚实。
- **不同意/补充**：据 Codex 自己点出的"自审可能把真实开销包装成防线"风险，**对 ④协作冗余维度倒置默认**为 `needs-justification`——防线清单保护门的"存在"，但不保护门"无视风险一律全套仪式"的校准。
- **盲点**：曾把"无引用"当近乎充分判死信号；inventory 粒度没钉死；缺证据强度字段。三处全采纳修正。
- **接下来**：报告 + 整改单已出（见下）；🟢 批可先拆清理任务，Y1（仪式分级）够大可独立立项。

---

# 第二部分 · 体检报告（扫出了什么）

## 四、扫描覆盖（证明全量扫过 · Layer 1）

| 类别 | 粒度 | 数量 | 覆盖 |
|---|---|---|---|
| skills | 目录 | 18 | ✅ |
| nodes | 文件 | 7 | ✅ |
| lib 模块 | 顶层 | 21（64 个 .mjs） | ✅ |
| templates | 文件 | 14 | ✅ |
| kernel | 文件 | 62 | ✅ |
| 跨仓消费者 | — | Console(su-oriel) + Codex(codex-skills) | ✅ 已确认外部依赖边界 |

> 绝大多数单元 = `none_observed`（没问题，保留）。下面只列**真问题**。

## 五、处置矩阵（真问题 · Layer 2）

### 🟢 可清理 — 高置信、低风险（建议直接进 follow-up 清理任务）

| # | 问题 | 分类 | 证据(文件:行) | 消费强度 | 破坏面 | 验证命令 | 信心 |
|---|---|---|---|---|---|---|---|
| G1 | "拍板扫描约定 v1"整段 + ~250 字符 rg pattern **4 份逐字复制**，且都引用并不存在的"§钉死物件 2"作 canonical 源 | consolidate（收一处 + 修引用） | dispatch.node.md:56-66 / review.node.md:53-63 / archive.node.md:80-90 / su-materialize-requirement/SKILL.md:37-45 | docs-compat | 改措辞要 4 处同步；悬空引用易误导 | `grep -rn 钉死物件`（仅 4 处、无定义源） | high |
| G2 | **6 个 sc-integration.md 弃用孤儿**：自标 `[v0.3.2-deprecated-reference]`，无任何 SKILL.md 引用 | remove | skills/{su-archive,su-dispatch,su-init,su-plan,su-resume,su-review}/references/sc-integration.md | docs-compat（孤儿） | 几乎无（active sc 要求在 node manifest ⑤） | `grep -rn sc-integration skills/*/SKILL.md`（空） | high |
| G3 | **Epic v0.5.0 历史文档自陈"已退役"**，仅 CHANGELOG/彼此交叉引用 | deprecate→移 99_归档 | references/kernel-upgrade-guide-v0.5.0.md:3 / plugin-version-matrix.md:3 / task-hierarchy-model.md:3 | docs-compat | 历史快照，移位置不删内容 | grep 三文件被代码引用=无 | high |
| G4 | 跨 SKILL 正文 boilerplate（"定位上下文…"/"不调用 Console…"）**15/18 份逐字重复** | consolidate（抽共享段/模板） | 15 个 skills/*/SKILL.md 的 §4 | docs-compat | 措辞更新要多处同步 | grep 该句命中 15 文件 | medium |

### 🟡 需用户拍板 — 影响产品方向/公共契约/有取舍

| # | 问题 | 倾向 | 证据 | 取舍/风险 | 信心 |
|---|---|---|---|---|---|
| Y1 ⭐ | **协作仪式一刀切、无风险分级**：每节点强制协商+4 段反思+必问扫描+拍板门，明文"即使变量改名也要协商" | 是否引入"低风险→轻流程"分级路径 | README 不变量 L64；implementation L37/L51；su-quick-archive 也不豁免协商 | 这是本需求核心。放宽要小心别拆安全门——**门是防线、一刀切的校准才是过重**。建议按风险/影响分级，低风险减协商轮次与反思，不动必问与不可逆门 | high |
| Y2 | **7 个节点手册整套 6 章骨架 + 子标题 + 完成条件/反思/sc 兜底 逐字重复** | 是否抽公共骨架为模板，节点只留差异 | grep `^## ` 全 7 文件同位；多段子标题逐字 | 节点 manifest 是真相源，抽取要保证 thin-facade 不破；收益是改一处不用同步 7 处 | medium |
| Y3 | **过期 sunset + 版本倒挂**：`legacy_phase`/`phase_projection`/`waiting_state` 标"v0.4 删除"（现 v1.2.1）；部分字段 `v050_new` 却写 v0.4 删 | 删字段还是更正 sunset 标记 | state-schema.yaml:80,326,338,846；node-manifest-schema.yaml:54-60 | 改 schema 属公共契约，需确认 Console 投影不读这些字段 | medium |
| Y4 | **Epic 协议"已退役"但 schema 字段仍 live 且零代码引用**：`legacy_kind`/`legacy_parent_hint`/`migration_*`(7)/`migration_apply` capability | 删退役字段/capability | state-schema.yaml:277-324,987；global.yaml migration_apply；3 份文档声明已退役 | lib/skills/scripts 零引用；删前确认 Console capability policy 未含 | medium |
| Y5 | **治理不对称**：`su-cancel` 走受治理 lib 改状态，同类 `su-defer`/`su-reactivate` 直接写 frontmatter/state、无 lib 契约 | defer/reactivate 是否也收口到受治理 lib | su-cancel/SKILL.md:12,55 vs su-defer:37 / su-reactivate:36 | **隐患非冗余**：绕治理的状态写入可能漏审计/校验。收口更稳但要新增 lib 路径 | high |
| Y6 | **校验栈双实现 + "已委托"口径不实**：运行时 `runtime/schema-validate.mjs` 自带手写校验、不调 generated 层；4 个 generated-validator 插件内零运行时消费 | 消除双实现/澄清口径 | A 路 §2B；CHANGELOG:58 称"委托"与实际不符 | generated-validator 是 ADR-0026 跨运行时基线（Console 生成+lint 用），**不是死代码**；但 anchor-dispatch/docs-structure-contract 两个与运行时手写版构成同 schema 双实现 | medium |
| Y7 | `archiveRequirementWorktree` legacy wrapper 插件内无调用方 | 删 or 保留为外部 API | lib/worktree/index.mjs:2335-2346 | merge/cleanup 已被 skill 分别直调；删前确认无 Console/外部 API 入口 | medium |

### ⚪ 看着像问题、其实别动（防线 / 外部在用 —— 排除式判死拦下的误删）

| 单元 | 为什么别动 | 谁在用 |
|---|---|---|
| kernel/schemas/*（6 个） | Console 构建期跑插件脚本**生成**自己的 validator | Console（server/package.json:8） |
| capability-outcome-policy.yaml / global.yaml | Console 生成 capability policy + 运行态 resolver 镜像 | Console |
| transition-table.md | Console 复刻全部 18 条 transition 做投影 | Console（直接读 + 镜像） |
| state-schema.yaml（文件/活字段） | 被声明为需求/任务实体状态真相源 | Console + lint |
| agent-routing-contract.md | Codex 直接读 + 校验内容 marker（缺即抛错） | Codex（内容契约） |
| scripts/generate-*.mjs | Console 构建期直接跑 | Console |
| 7 个 node id / 18 个 skill 名 | Console UI/路由/校验全程用 | Console |
| ask-routing / 必问清单机制 / 拍板门**机制本身** | 安全防线；要打的是"一刀切校准"(Y1)、不是拆门 | 框架运行时 |
| hotfixes/*.md 的**规则概念** | 概念活在 lint_*.py + `hotfixes_adopted` 约定（文件孤立但规则在用） | lint 工具 |
| decision-card-schema / agent-reply-reviewed-schema | **前向占位**（planned_for v1.5+），不是废弃 | 待 v1.5+ |

## 六、4 处自相矛盾（需用户拍板怎么收口）

1. **su-plan 删除期限打架**：SKILL.md 说"留到 **v1.5**"，同簇示例 `02-su-plan-deprecation.md` 写 `removed_in: 0.4-v2`（早过期）→ 统一到一个 sunset。
2. **Epic 协议"已退役"vs 字段仍 live**（=Y4）：文档说退役、schema 字段还在且零引用。
3. **"v0.4 删除" sunset 全过期 + 版本倒挂**（=Y3）：现 v1.2.1；且 v0.5.0 才加的字段写 v0.4 删。
4. **generated-validator "已委托"口径不实**（=Y6）：CHANGELOG 称手写层委托生成层，实际运行时另有手写栈、不调生成层。

## 七、整改单（已拍板 · 拆任务清单）

> 全部 11 项已定（用户拍板 2026-06-17）。Y1 独立立项；其余并为「plugin 清理」批。

**🔵 独立立项（大、单独做）**
- **Y1** 协作流程**按风险分级**——给低风险改动开轻通道（减协商 + 反思），安全门（必问 + 不可逆）照旧。→ **另立需求**。

**🟢 清理批 A（低风险，可直接拆任务做）**
- **G1** PAIBAN 扫描段收编成一处 + 修"§钉死物件 2"悬空引用
- **G2** 删 6 个 sc-integration.md 弃用孤儿
- **G3** 退役 Epic 历史文档（upgrade-guide-v0.5.0 / plugin-version-matrix / task-hierarchy-model）移 `99_归档`
- **G4** 抽取 15/18 SKILL 重复的 boilerplate 段
- **Y2** 收敛节点手册通用套话（核心规则保留自包含）
- **Y3** 清掉/更正过期且版本倒挂的 "v0.4 删除" sunset 标记
- **Y6** 合并校验双实现 + 改正 CHANGELOG "已委托" 不实说明

**🟡 清理批 B（需先核验再删）**
- **Y4** 删退役 Epic 字段/`migration_apply` capability —— 先确认 Console capability policy 未含
- **Y5** ⚠️ `defer`/`reactivate` 收口到受治理 lib 路径（**隐患修复**，非纯清理）
- **Y7** 删 `archiveRequirementWorktree` legacy wrapper —— 先确认无 Console/外部 API 调用

---

## 八、边界 / 不做项 + 必问触发线

**不做项**：本需求内不删改任何 plugin 文件；不清理 codex-skills/Console；不提前移除带 grace window 的旧入口；不动 `docs/99_归档/`；不引入新依赖/不改 schema/不调外部服务；不新建文档分类。

**必问触发线**（后续越线必须先问用户）：① 引入新依赖（如 madge/ts-morph）② 新建文档分类/目录契约 ③ 扩大到清理 codex-skills/Console ④ 提前移除 su-plan 或任何 grace/公共契约项 ⑤ 改 schema/公共 API。本设计节点本身**无阻断型用户必问**（大决策已在 analysis 闭环；本需求不改 plugin 任何东西），Codex 同此判断。

## 九、风险

| 风险 | 概率 | 影响 | 缓解 |
|------|------|------|------|
| grep 误判约定入口为死 | 高 | 误删安全防线 | 排除式判死 7 类 + skill 永不 grep 判死 + 验证命令（⚪ 区即拦下的误删） |
| inventory 粒度漂移 | 中 | 验收数字不可复现 | 固定粒度表（§2.1） |
| 自审保守把开销包装成防线 | 中 | 审不出真冗余 | ④维度倒置默认 + 抽样反审 |
| 滑向双仓治理 | 低 | 范围膨胀 | 边界表钉死 codex-skills/Console 只读 |

## 变更记录

| 日期 | 版本 | 变更 |
|------|------|------|
| 2026-06-17 | v1.0 | 初版方法学（analysis 锁定 B+ 后；Codex 协商修正：排除式判死 + 两层覆盖 + 固定粒度 + 证据强度字段） |
| 2026-06-17 | v1.1 | 4 路并行扫描完成，体检报告 + 整改单**合并进本文**（原 docs/05 单独报告按用户决定撤销） |
