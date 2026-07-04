---
doc_type: dev_task
task_id: subtask-8771cd47f424
title: 安全骨架前移：随机端口 + origin 白名单 + cookie token + renderer 隔离
status: done
current_node: archive
node_substate: archived
review_status: passed
priority: high
requirement_id: cmqnnllczcfb15e08bbbc6f87
section_id: pr3-security-skeleton
order: 3
implementation_owner: ccb_codex
dependencies: [subtask-2cb37df0860c]
source_breakdown_draft: docs/.ccb/drafts/breakdown/cmqnnllczcfb15e08bbbc6f87.json
source_draft_hash: b9ae4b6126c05b5573277bb75db202c233835db434d1411276d73ccc66913615
created_at: 2026-06-21T14:49:58.313Z
updated_at: 2026-06-21T16:28:58.470Z
updated_by: ccb_claude
code_workspace: {"path":"../SU-CCB-req-cmqnnllczcfb15e08bbbc6f87","branch":"ccb/req-cmqnnllczcfb15e08bbbc6f87"}
---

# 安全骨架前移：随机端口 + origin 白名单 + cookie token + renderer 隔离

> 本文档由 breakdown draft 物化生成；frontmatter 承载任务状态，正文按开发任务模板组织。

## 一、任务概述

| 项 | 说明 |
|----|------|
| 交付目标 | main 分配随机端口 + per-run token；桌面 origin 注入 CORS 与 slot-terminal WS Origin 白名单（否则终端被拒）；token 用 HttpOnly/SameSite cookie（非 header，客户端零改）；renderer contextIsolation/nodeIntegration:false/sandbox。 |
| 需求来源 | cmqnnllczcfb15e08bbbc6f87 |
| 本期范围 | pr3-security-skeleton · 安全骨架前移：随机端口 + origin 白名单 + cookie token + renderer 隔离 |
| 不含范围 | 未在本子任务 spec_section_md 中声明的内容 |
| 预计工期 | 未估算 |
| 分工 | ccb_codex |

## 二、任务分解

### 任务概述

把安全骨架**前移到运行时验收之前** —— 因为 slot-terminal 的 WS 有显式 Origin 白名单（`slot-terminal.ws.ts:1162`），默认只放 Vite 5173，桌面端任何 host:port 都会被拒、终端瘫痪。所以必须先让"桌面 origin 合法 + token 机制"就位，下一个 PR 才能真正验收终端。

> 术语白话：Origin 校验＝WS 握手时 server 检查请求来自哪个网页源，不在白名单就拒；HttpOnly cookie＝只能由浏览器自动随请求带、JS 读不到的 cookie。

### 任务分解

1. desktop main：分配空闲**随机端口** P；生成 **per-run 随机 token** T。
2. 桌面 origin 进白名单：main 经 env（`CCB_CORS_ALLOWED_ORIGINS=http://127.0.0.1:P`）让 CORS 与 **slot-terminal WS Origin 校验**都接受桌面 origin（先核对 WS Origin 取的是否同一 allowlist 源；不是则在桌面模式一并喂）。
3. token = **HttpOnly/SameSite cookie**（不用 header —— web 有大量裸 `fetch`/`EventSource`/WS，header 会牵连海量调用点；cookie 同源自动带、客户端零改）：server 在桌面模式校验 API/WS 携带的 token cookie；main 在 loadURL 前经 `session.cookies.set` 注入（或首响应 Set-Cookie）。
4. 渲染器加固：BrowserWindow `contextIsolation:true`、`nodeIntegration:false`、`sandbox:true`；最小 preload。
5. `/api/health` 也纳入 token 校验（main 探活带 token）。

### 验收标准

1. 桌面 origin（127.0.0.1:P）被 CORS 与 slot-terminal WS Origin 校验接受（不再拒）。
2. 无有效 token 的 API/WS 请求被拒；带 cookie 的通过；客户端代码无需逐处改。
3. 随机端口生效，main 据此配置 origin 与 loadURL。
4. 渲染器 contextIsolation/nodeIntegration:false/sandbox 生效。
5. **web-dev 模式回归不破（硬不变量）**：token/origin 强化**仅在桌面 env（如 `CCB_DESKTOP_TOKEN` 存在）下启用**；未设桌面 env 的 `pnpm dev:web`+`dev:server`（浏览器 5173）API/WS 照常可用，不被 token 拦、不被 origin 拒。须有一条针对"无桌面 env"路径的回归断言。

### 边界 / 不做项

- 不引入需改大量调用点的 header 鉴权。
- server 维持 loopback；不做对外网络暴露/账号体系。
- **桌面稳定前 web 端必须可用**：安全强化只能经桌面 env 门控启用，绝不在 web-dev（无桌面 env）路径上默认开启 token/origin 拦截。

> 来源：技术设计 三（安全）/四 + Codex 协商 job_d96f50978387（安全骨架须前移于终端验收；token 用 cookie 非 header；slot-terminal.ws.ts:1162 实证 Origin 拒绝）。

## 三、执行顺序 / 里程碑

- 前置依赖: subtask-2cb37df0860c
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

- Requirement: cmqnnllczcfb15e08bbbc6f87
- Section: pr3-security-skeleton
- Owner: ccb_codex
- Priority: high
- Dependencies: subtask-2cb37df0860c
