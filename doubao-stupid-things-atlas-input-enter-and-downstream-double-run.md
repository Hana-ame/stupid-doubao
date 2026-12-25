# 联合检验漏掉的两个 autoRun 双跑：输入回车重复触发 / 下游被显式直刷两遍

时间：2026-12-25（Atlas Hybrid Canvas 联合检验，HEAD 751de32 → 2da0cd1 → 319018a）

## 发生了什么

Gemini 基于 751de32 修了三处边界缺陷（2da0cd1），其中一项宣称验收点是“输入后立刻回车不双跑且用最新值”。本地 9413 CDP 实测发现这项并没有真的闭上：

1. **无脚本输入框：输入变动 + 回车各触发一次 autoRunOnChange `/fn`，同值发两次**
   - 测试房间：`atlas-e2e-joint3-20261225`，探针 `probe-input-fn`（input + autoRunOnChange button，无 script）。
   - 实测（修复前）：
     - 输入 `alpha` 后立刻按 Enter：`POST /fn/atlas-canvas/smoke` 2 次，相隔 48ms，两次 `vars.input="alpha"`。
     - 输入 `beta` 后等 700ms 再按 Enter：输入变动先发 1 次，Enter 后又发 1 次，共 2 次同值请求。
   - 根因：`basicControls` 的 input `onChange` 走 `setVarsLive` 已触发 autoRun 按钮；Enter 又走 `submitInput → handleScriptInputSubmit`，该函数无条件 `executeUnifiedWidgetScript` + `triggerAutoRunButtonsForNode` + `triggerDownstreamAutoRunButtons`，无脚本节点也照跑一遍按钮。

2. **节点自身有 autoRun 按钮且连到下游 autoRun 节点时，下游被发两次相同 `/fn`**
   - 探针：`probe-input-own`（自身 autoRun）→ `probe-downstream-auto`（下游 autoRun），边 `edge-probe-input-cascade`。
   - 实测（修复前）输入 `gamma` 一次，捕获 `/fn` 3 条：
     - `probe-input-own` ×1
     - `probe-downstream-auto` ×2（相隔 50ms，同值 `gamma`）
   - 根因：`setVarsLive`/`commitVars` 先调 `triggerAutoRunButtonsForNode`，其 `handleRunButton` 成功后会沿出站连线级联下游 autoRun；随后代码又无条件调 `triggerDownstreamAutoRunButtons` 再刷一遍。下游正在途时 `runningButtonKeysRef` 还会把第二次排成 pending 重跑。

## 修复（commit `319018a`）

文件：`src/hooks/script/useWidgetLiveInteractions.ts`、`tests/hooksBehavior.test.ts`

- `setVarsLive` / `commitVars`：用 `findAutoRunButtonsForNode(node)` 判断本节点是否已有 autoRun 按钮；有则只走 `triggerAutoRunButtonsForNode`，由 `handleRunButton` 级联下游，不再重复调 `triggerDownstreamAutoRunButtons`；无自身 autoRun 按钮时仍直刷下游。
- `handleScriptInputSubmit`：无 script 节点直接返回（没有 submit 回调；输入变动时 `setVarsLive` 已触发 autoRun）；有 script 节点只透传最新 `runtimeVars` 执行 submit 脚本并补下游级联，不再重复触发自身 autoRun 按钮。
- 新增单测断言覆盖：无脚本 submit 不重复触发；有脚本 submit 透传最新 vars 且只补下游；自身有 autoRun 时不再显式直刷下游。

## 修复后真实读数

- `npm run typecheck`：通过
- `npm run arch:check`：205 modules, 0 violations, 0 runtime cycles, 0 total cycles, 0 hubs
- `npm test`：387 pass / 0 fail（suites 2, cancelled 0, skipped 0）
- `VITE_BACKEND_WS_URL=/ws npm run build`：`dist/assets/index-DKnMYdyq.js` 434.15 kB；服务重启 active
- 9413 CDP 复测（同探针房间，`errors=[] bad=[]`）：
  - 输入 `alpha` 立刻 Enter：`/fn` 1 次，`vars.input="alpha"`；输入 `beta` 等 700ms 再 Enter：合计仍 1 次，`vars.input="beta"`。
  - 输入 `gamma` 一次：`probe-input-own` 1 次 + `probe-downstream-auto` 1 次（修复前下游 2 次），共 2 条 `/fn`。
  - Timer 下游级联回归：改间隔/暂停 `/fn` 0 次；tick=1、tick=2 各 1 次且 `vars.tick` = `selfEntity.vars.tick` = 1/2；触发一次 1 次且 tick=3；`eg-fetch-card` 三连击 3 次 `/fn` 均 200，无 Payload too large。
  - joint2 综合回归：任务清单 2/4、数值源 40→60 推送后汇总 65、滑块 60%→100% 输出 150、2D Pad (25,-15)→(-60,60)、四态图片按钮 ON、语义链 2/4/20→均值 8.67/拼接 2,4,20，全部与预期一致且 `errors=[] bad=[]`。

## 教训

- 联合检验不能只信对方自报的“验收清单”，必须按清单逐条用 9413 CDP 抓真实 `/fn` 请求次数与请求体。来源：`useWidgetLiveInteractions.ts` 里“按钮自身也触发 autoRun + 下游又被显式触发”是两条独立路径，只看界面文本看不出发了两次同值请求。
- 同一工作区有并行会话时，先 `git status/log` 确认别人是否已提交同批改动，再只 `git add` 自己的文件，避免重复提交或把别人的改动卷进来。