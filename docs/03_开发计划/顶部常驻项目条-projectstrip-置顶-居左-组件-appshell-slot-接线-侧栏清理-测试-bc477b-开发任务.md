---
doc_type: dev_task
task_id: subtask-bd29acbc477b
title: 顶部常驻项目条 ProjectStrip（置顶·居左）：组件 + AppShell slot + 接线 + 侧栏清理 + 测试
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: high
requirement_id: cmqi4o7fac62964c720d4f59f
section_id: pr1-project-strip
order: 1
implementation_owner: ccb_codex
dependencies: []
source_breakdown_draft: docs/.ccb/drafts/breakdown/cmqi4o7fac62964c720d4f59f.json
source_draft_hash: 82056612230ce2ee9fe22e191aa35498fe2eea8d11ceb6934e17c71e89d70406
created_at: 2026-06-18T16:08:05.041Z
updated_at: 2026-06-19T05:22:48.918Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-cmqi4o7fac62964c720d4f59f","branch":"ccb/req-cmqi4o7fac62964c720d4f59f"}
---

# 顶部常驻项目条 ProjectStrip（置顶·居左）：组件 + AppShell slot + 接线 + 侧栏清理 + 测试

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | 实现顶部项目条整套前端交付：项目过滤纯函数 + ProjectStrip 组件（居左 chips/高亮 aria-current/点击切换/当前 pin/状态点/浅色更多搜索/＋新建/键盘 a11y/响应式）+ AppShell 置顶 slot（topbar 之上）+ ConsoleLayout 接线 + 移除侧栏 footer 新建按钮 + 测试。 |
| 需求来源 | cmqi4o7fac62964c720d4f59f |
| 本期范围 | pr1-project-strip · 顶部常驻项目条 ProjectStrip（置顶·居左）：组件 + AppShell slot + 接线 + 侧栏清理 + 测试 |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述

把 su-oriel 控制台的「项目」做成 **AppShell 最顶一条居左的常驻项目条**：项目像浏览器标签那样从左排开、当前高亮、点一下就切；条尾固定「＋新建项目」；移除侧栏底部那个埋着的旧新建按钮；现有顶栏（面包屑+搜索+设置）整体下移到项目条**之下**。纯前端，复用现有切换 handler 与建项目弹窗，不改数据 / 接口 / 依赖。依据技术设计 `docs/03_开发计划/界面交互升级优化-顶部项目条-技术设计.md`（含「十一、界面与交互设计」）。这是一个 UX 原子交付（单 PR）。

> 术语：**居左** = 项目从左侧起向右排（非居中）；**pin** = 当前项目强制显示在条上（即便排在可见数量之外）；**URL-scoped 不变式** = 当前项目由网址决定，组件不能自己 set store。

### 任务分解（建议执行顺序）

1. `[NEW] su-oriel/web/src/lib/project-filter.ts`：抽项目过滤纯函数（name/localPath 大小写不敏感 + trim keyword）；`Sidebar.tsx` 的 `filteredProjects` 改调它（零行为变化）。
2. `[NEW] su-oriel/web/src/components/layout/ProjectStrip.tsx`（受控，props：`projects, selectedProjectId, loading, onSelectProject, onCreateProject`）：
   - **居左** chips 依次排开，当前 `selectedProjectId` 高亮（`aria-current`）；
   - 点 chip → `onSelectProject(id)`（复用 `handleSelectProject` 的 URL 导航，**不** set store、**不**自拼 URL）；
   - 可见集合 = 前 N 个（常量，如 6）+ 当前项目恒 **pin**（在第 N+1 及之后也显示，**不重复**、**不挤占**「更多」计数）；
   - 状态点：前置小圆点仅在有事时出现（红=初始化/扫描失败、琥珀=扫描中、灰=未初始化；健康不显点）；
   - 条尾「⋯更多·N」→ **浅色**轻 popover（搜索复用 `project-filter` + 全部列表）；键盘：按钮打开、搜索可聚焦、↑↓ 移动、Esc 关并把焦点还给「更多」；
   - 条尾「＋新建项目」→ `onCreateProject`；平时**次要**按钮（hover 泛绿），**空态**（无项目）升为主绿色按钮；
   - loading 显示骨架块（opacity 脉动，不动布局）；空态显示「还没有项目」+ 主按钮。
3. `[NEW] su-oriel/web/src/components/layout/ProjectStrip.module.css`：浅色 band、居左 chips、绿色当前态（green-50/green-700）、hover（gray-100）、蓝色聚焦环、骨架、浅色 popover、窄屏收起；全用现有 `tokens.css`，chip 高 32px、内边距 12/8、间距 8。
4. `[MODIFY] su-oriel/web/src/components/layout/AppShell.tsx`：新增 `projectStrip?: ReactNode` slot，渲染为 `.workspace` **第一个子元素（topbar 之上）**；`[MODIFY] AppShell.module.css` band 行高 / 分隔线 / 窄屏（保持现有 topbar 与 `topbarTools{display:none}` 规则）。
5. `[MODIFY] su-oriel/web/src/App.tsx`（ConsoleLayout）：渲染 `<ProjectStrip ...>`，传 `projects / selectedProjectId / loadingProjects / handleSelectProject / openModal("create-project")`。
6. `[MODIFY] su-oriel/web/src/components/layout/Sidebar.tsx`：移除 footer ghost 新建按钮（保留版本号与 `projectTrigger` 下拉切换）。
7. 响应式：窄屏（≤760）整条**收成单个「▸当前项目 ▾」下拉**（点开 = 同一浅色弹层：搜索 + 全部项目 + 新建）。
8. 键盘 / 动效：项目条 `<nav aria-label="项目切换">`；←/→ 在 chip 间移动焦点（roving tabindex）、Enter/Space 切换；动效统一 ease-out 120–160ms，只动 opacity/transform，不动布局。
9. 测试（见验收标准）。

### 验收标准

功能：
- [ ] 顶部条**在 topbar 之上**、**居左**渲染 chips、当前项目高亮（`aria-current`）；点击 chip 切换。
- [ ] 切换走 `handleSelectProject`：`/projects/A/requirements/req-1` 点 B → `/projects/B/requirements`（详情折叠回列表），不直接 set store。
- [ ] 当前项目即使落在前 N 之外也被 pin、可见、不重复、不挤占「更多」计数。
- [ ] 「⋯更多」打开**浅色**搜索 + 全部列表，可搜可切；键盘可打开、搜索聚焦、↑↓ 移动、Esc 关并还焦点。
- [ ] 条尾「＋新建项目」打开现有建项目弹窗；空项目态下它是主绿色按钮。
- [ ] 侧栏 footer 旧新建按钮已移除；侧栏下拉切换与首页 `/` 项目网格及其新建按钮仍在。
- [ ] 窄屏（≤760）整条收成单个「当前项目 ▾」下拉，不与现有 `topbarTools{display:none}` 冲突。

测试（`pnpm --filter su-oriel-web test`）：
- [ ] `project-filter` 单测：空 keyword 返回全部；name/localPath 大小写匹配；trim keyword。
- [ ] 可见集合单测：不足 N、超过 N、当前在溢出外 pin、无重复、「更多」计数正确。
- [ ] ProjectStrip 交互单测：点击触发 `onSelectProject(id)`；＋新建触发 `onCreateProject`；loading 骨架 / 空态主按钮。
- [ ] a11y / 键盘：chips / 更多 / 新建均为 button；当前 chip `aria-current`；←/→ roving 焦点；popover Esc 关并还焦点。
- [ ] AppShell slot 顺序测试：`projectStrip` 渲染在 **topbar 之上**（`.workspace` 第一个子元素）（改 / 补 `AppShell.spec.tsx`）。
- [ ] App 集成测试：`/projects/A/requirements/req-1` 点 B → `/projects/B/requirements`。
- [ ] 回归：现有 `Sidebar.spec.tsx`、`AppShell.spec.tsx` 全绿。
- [ ] `pnpm --filter su-oriel-web test` 全绿；`pnpm build` 通过。

### 边界 / 不做项

- 不改数据模型 / 后端接口 / 不引入新依赖。
- 不动 `handleSelectProject` / `projectSwitchTargetPath` 逻辑（只复用）。
- 不删侧栏 `projectTrigger` 下拉切换，不删首页 `/` 项目网格及其新建按钮。
- v1 不做 localStorage「最近用过」排序；不做「按宽度自动塞满」（用固定 N + pin）。
- v1 不动顶栏内容（搜索/最近活动/设置仍留在下移后的 topbar，不并入项目条）。
- 不抽完整共享 `ProjectPickerPopover`（仅抽 `project-filter` 纯函数）；侧栏深色 popover 与顶部浅色 popover 各自实现。

### 依赖

无（先读技术设计与本需求）。owner：ccb_codex（纯前端实现 + 测试）。

## 三、执行顺序 / 里程碑

- 前置依赖: 无
- 执行顺序: 按本任务分解完成实现、验证、回执。

## 四、进度记录

| 日期 | 完成内容 | 遇到问题 | 下一步 |
|------|----------|----------|--------|
| 2026-06-18 | 物化任务文档 | 无 | 等待 dispatch 派工 |

## 五、验收标准

- [ ] 完成 `spec_section_md` 定义的实现范围。
- [ ] 保持 dev_task frontmatter 状态机字段由流程命令维护。
- [ ] 完成必要验证，并在回执中说明测试命令与结果。

## 六、风险与注意

| 风险 / 注意 | 影响 | 处理 |
|------|------|------|
| 任务范围与需求或技术设计不一致 | 返工或越界实现 | 实施前回读需求、设计和本任务 spec_section_md |

## Materialization Context

- Requirement: cmqi4o7fac62964c720d4f59f
- Section: pr1-project-strip
- Owner: ccb_codex
- Priority: high
- Dependencies: none
