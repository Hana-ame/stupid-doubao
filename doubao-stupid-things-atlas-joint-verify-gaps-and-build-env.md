# 记录 Atlas 联合检验漏掉三处、以及部署时漏 VITE_BACKEND_WS_URL 把线上打成 Mock 模式的蠢事

- 时间：2026-12-25
- 仓库：`Hana-ame/atlas-hybrid-canvas`（主分支）
- 涉及修复：`751de32 fix: close joint-verify gaps in render propagation, seed defaults and room toolbar`
- 验证方式：d27（192.168.1.27）9413 CDP 让 Gemini 复核 + 本地 9413 CDP 实测

## 经过

用户要求“让 Gemini 检验一下，联合检验，9413 cdp”。通过 `DESKTOP-KA08GRL`（192.168.1.27）的 9413 CDP 打开 Gemini 会话 `a946cb2ed4d11231`，让它复核最新 main `94a0df7` 与 atlas-main 迁移。Gemini 回了 3 处真实遗漏，并附了修复 zip。

同时我在本地用 9413 CDP 在隔离房间 `atlas-e2e-fix-20261225` 独立实测了 `94a0df7` 的关键交互，全部通过：

- 响应式 `textarea + onChange`：滑块 A 按 End → 50，B=8，页面显示 `A + B = 58`；B 按 Home → 0，显示 `A + B = 50`。
- `vars` 驱动形态演示 `demo-var-morph`：初始 380×205；点“放大宽高” → 480×270；点“重置” → 380×205。
- 全能控件用法百科：滑块点到 85% → `onChange("demoSlider") -> 85%`（不再 undefined）。
- Fetch 执行卡：输入“联合检验真值”自动触发 `/fn/atlas-canvas/smoke` 200，状态栏显示真实返回 `返回：{"nodeId":"eg-fetch-card",...}`。
- 页面 errors=[]、bad=[]。

## Gemini 发现、本地复现并修掉的三处

1. `src/hooks/script/useWidgetLiveInteractions.ts`：`commitVars` 在 `propagation === 'render'` 分支只刷新下游脚本节点，漏了有 `script` 的自身节点派发 `varsChanged`。
   - 本地 9413 CDP 复现：在测试房间通过 op 建探针节点 `joint-render-probe`（带 timer 控件 + 顶层脚本输出 `timerEnabled=...`）。修复前点击“开始定时”后，按钮变成“暂停定时”（变量已变 true），但脚本渲染的文本仍停在 `timerEnabled=false`。说明自脚本确实没重跑。
   - 修复：有 `script` 且无 `triggerClickId` 时调用 `executeUnifiedWidgetScript(nodeId, { kind:'varsChanged', prevVars, changedKeys }, nextVars)`；有 `triggerClickId` 时已走 click 派发不再重复；无 `script` 时才走原来的下游脚本循环。
   - 修复后用同一探针、同一 9413 CDP 步骤：点击“开始定时”后文本变成 `timerEnabled=true`。
2. `src/core/templates/seed/seedNodes.ts`：`eg-fetch-card` / `eg-git-gateway` 已迁成 `tpl-js-node`，但 `defaultVarsPatch` 仍残留旧的 `fetchMethod / fetchUrl / fetchBody`，漏了 `input`。
   - 修复：改为 `{ input: '/api/health' }` 与 `{ input: '/owner/repo/pulls' }`。
   - 现网 `atlas-main` 持久化蓝图里这两个节点也仍带着旧字段（现有数据没被清）；本轮只改源码种子，没动 atlas-main 数据。
3. `src/components/CanvasFloatingToolbar.tsx`：按钮 title 仍写 `房间目录 (/room/rooms)`，实际点击打开的是房间目录弹窗。
   - 修复：`title="房间目录（房间列表 & 切换）"`；9413 CDP 读取 `button[aria-label="房间目录"]` 的 title 已是新文案。

## 又犯的新蠢事：部署时漏 `VITE_BACKEND_WS_URL=/ws`

修完三处后我跑了普通 `npm run build` + 重启服务。用户立刻发截图：页面顶部橙色警告「检测不到后端，已使用前端 Mock 代替（静态演示模式）· 未配置后端地址 (VITE_BACKEND_WS_URL)」。

原因：这个项目的前端必须在同源后端模式下用 `VITE_BACKEND_WS_URL=/ws npm run build` 构建；直接 `npm run build` 得到的是静态演示包，页面走浏览器内 mock，连不上 8787 后端。

修复：重新执行 `VITE_BACKEND_WS_URL=/ws npm run build`，产物 `assets/index-BlDQB5ZW.js`。之后用 9413 CDP 打开 `http://127.0.0.1:8787/` 验证：

- `hasMockBanner: false`
- 工具栏 title：`房间目录（房间列表 & 切换）`
- 页面渲染 18 个可见节点（viewport culling），errors=[]

## 修复后测试读数

- `npm run typecheck`：通过。
- `npm test`：385/385 pass（新增 `commitVars(propagation: render)` 自身 `varsChanged` 断言、种子 `eg-fetch-card`/`eg-git-gateway` 不带旧 fetch* 字段断言）。
- `npm run arch:check`：205 modules / 0 violations / 0 runtime cycles / 0 total cycles / 0 hubs。
- 本地 9413 CDP 回归：资产 `index-BlDQB5ZW.js`，上面 4 项关键交互仍全部通过（58/50、480×270→380×205、85%、/fn 200 真值返回），errors=[]、bad=[]。
- 探针节点已在测完后从测试房间删除（revision 80）。

## 以后必须遵守的规则

1. 让 Gemini 复核出的“真实遗漏”要在本地用 9413 CDP 做出独立证据，再修、再复测、再 push，不能只看它的文字结论。
2. Atlas 前端部署构建必须写全环境变量：`VITE_BACKEND_WS_URL=/ws npm run build`；构建后立刻打开 9413 CDP 检查是否出现“检测不到后端 / 静态演示模式”警告，确认无警告再交付。
3. 种子迁成 `tpl-js-node` 时，`defaultVarsPatch` 只保留模板需要的 `input`，别混入旧 api_poller 的 `fetchMethod / fetchUrl / fetchBody`。
4. `propagation === 'render'` 的有脚本节点必须自己重跑 self `varsChanged`，不能只刷下游。