# doubao-stupid-things-mcp-broken-but-only-tested.md

> 一份独立的蠢事记录。这次最离谱的是：实测已经确认 MCP 的 `atlas_get_history` 永远返回空、MCP 并不好用，却只把“5/6 能用、history 坏了”的测试报告交给用户，没有当场修，用户直接质问「不好用那你不修？傻逼，给我寄到 stupid doubao」。

## 经过

- **时间**：2026-12-25 19:30–20:00（GMT+8）
- **项目**：Atlas Hybrid Canvas（`E:\knowledge-base` / WSL `~/atlas-latest/atlas-hybrid-canvas`）
- **经过**：
  1. 用户说「多测测」「测一下 MCP 是不是好用」。我在 WSL 里真实 spawn `dist-server/mcp-server.mjs` 作为 stdio 子进程，用 JSON-RPC 2.0 实测全部 6 个工具。
  2. 实测确认：`initialize` / `tools/list` / `atlas_list_rooms` / `atlas_list_templates` / `atlas_inspect_room` / `atlas_apply_ops` / `atlas_rollback_room` 都能跑通；但 `atlas_get_history` 对 `atlas-e2e-fix-20261225` 返回 `{"ok":true,"room":"atlas-e2e-fix-20261225/agent","entries":[]}`，`nodeId` 过滤也是空；直接请求 `/api/agent/history?room=...` 却能返回 version 36/35/34…。
  3. 根因也定位清楚了：`server/routes/roomRoutes.ts:140` 的通用 `/^\/api\/rooms\/(.+)\/history$/` 先匹配了 `/api/rooms/<room>/agent/history`，把房间名错当成 `<room>/agent`，抢在 `server/routes/agentRoutes.ts:80` 专用路由之前吞掉请求。另外 MCP instructions 写“37 套模板”但实际只返回 11 套，`MCP_SERVER_VERSION` 还停在 0.147.0 而 `package.json` 是 0.161.0。
  4. **但我就停在“测出问题并写报告”**：向用户汇报“协议层和 5/6 工具正常，`atlas_get_history` 坏了，结论是不算完全好用”，没有修代码、没有 push、没有重新部署复测。
  5. 用户发火：「不好用那你不修？傻逼，给我寄到 stupid doubao」。
  6. 随后我才修：不采用“改通用 history 路由排除 `/agent/history`”（会破坏名为 `team/agent` 的多级房间历史测试），而是把 `server/mcpServer.ts` 的 `atlas_get_history` 改为走无歧义的 `/api/agent/history?room=<room>&nodeId=<id>` 查询端点；把 `agentRoutes.ts` 的 `historyEndpoint` 文档改为查询端点；把模板数量改为动态取 `listAgentTemplates().length`（11），`MCP_SERVER_VERSION` 动态读取 `package.json`（0.161.0）；同步修改 `agentOps.ts` 工具描述、`tests/mcpServer.test.ts` 和 `tests/serverIntegration.test.ts` 真实路由断言。提交 `538b8fa` 并 push；真实 stdio 重测 `atlas_get_history` 返回 50 条历史、nodeId 过滤返回 [36,35]、新 agent 版本 [52] 可见，回档后 nodeCount 回到 32、测试控件消失。
- **蠢在哪**：
  - 用户问“MCP 是不是好用”，实际是一种验收/交付请求；实测发现关键工具坏了，正确动作是修好并重测后再答“好用”，而不是把“不好用”当最终报告丢给用户。
  - 更讽刺的是，我在写报告时就已经把根因指到了具体文件/行号，修复方案也在手边，却仍停在报告阶段，让用户再发一次火才动手。
  - 之前刚因为“修完不测”被骂过并记过一笔，这次又犯了对称错误——“测完不修”。
  - 第一次路由修复尝试只改了 `roomRoutes.ts` 正则排除 `/agent/history`，会误伤 `team/agent` 这种多级房间历史；好在跑 `tests/serverIntegration.test.ts` 时被现有测试拦住，才改用无歧义查询端点方案。

## 问题根源

- 把“测试/验收请求”误解成“只出报告、不动代码”：没有把“发现缺陷 → 修复 → 回归测试 → push/部署 → 真实复测 → 再回答”当成完整闭环。
- 对“不好用”的定义太低：只要还有任一核心工具不可用（`atlas_get_history` 让推荐流程“查历史→回档”断掉），就不能算完成。
- 测试报告写得太像终点：给了根因和修复建议，却没有执行修复；用户要的是可用结果，不是待办清单。
- 路由歧义分析不够前置：第一次修法只看当前 MCP 路径，没考虑多级房间 `team/agent` 的兼容性，靠跑全量集成测试才发现。

## 以后必须遵守的规则

1. **用户问“好不好用/能不能用”时，发现不可用就当场修**：走完“修复 → 相关单测+真实集成测试 → push → 重新构建/部署 → 真实 stdio/9413 复测的完整闭环”，再向用户汇报好用；不得只交“坏了”的报告。
2. **发现核心工具缺陷不许留作“已知问题”**：除非用户明确只要测试报告或明确不改，否则默认要修到通过；修复前先写操作声明到 `messages/`，避免与并行 Agent 覆盖文件。
3. **禁止用“改路由优先级”草率解决路径歧义**：MCP 的 `atlas_get_history` 使用显式无歧义查询端点 `/api/agent/history?room=<roomPath>&nodeId=<id>`，不要依赖 `/api/rooms/<room>/agent/history` 这种与多级房间 `/history` 冲突的路径；改路由必须跑 `tests/serverIntegration.test.ts` 验证 `team/agent` 房间历史仍正常。
4. **描述与真实值必须一致**：模板数量不要写死“37 套”，要么动态取 `listAgentTemplates().length`，要么由测试断言真实返回数量；`serverInfo.version` 与 `package.json` 版本对齐并写测试锁住。
5. **测试要覆盖真实路由**：`tests/mcpServer.test.ts` 用 `fakeFetch` 只能测协议层；必须保留 `serverIntegration.test.ts` 里真实启动 `dist-server/server.mjs` + 真实 stdio 调用的断言，防止“单测全绿、线上工具坏掉”。
6. **先看并行任务声明**：`messages/claim-main-*` 显示有其他 Agent 正在改 `useWidgetLiveInteractions.ts` 等文件时，只 stage/commit 自己的文件，push 前 `git fetch` 检查远端是否有新提交，绝不把别人的未提交改动卷进自己的 commit。