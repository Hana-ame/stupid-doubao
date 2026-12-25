# Atlas 联合检验第二轮：定时器双跑、旧 runtimeVars 与启停误触发 autoRun

时间：2026-12-25 20:49 ~ 20:54（CST）
仓库：`Hana-ame/atlas-hybrid-canvas`（修复提交 `2da0cd1`，父提交 `751de32`）
测试房间：`atlas-e2e-fix-20261225`（探针 `joint-timer-probe`，验证后已删除）

## 蠢在哪

第一轮联合检验只验证了 `commitVars(propagation:'render')` 刷新自身脚本、响应式联动、var-morph、Fetch 卡等
主路径，就认为 751de32 已收口；没有构造“定时器组件 + 脚本 + autoRunOnChange 按钮”这种组合探针，
漏掉了同一条交互链上的三个边界缺陷：

1. **live + triggerClickId 脚本双跑**：`commitVars(nodeId,{tick,now},{propagation:'live',triggerClickId:block.id})`
   先派发 `executeUnifiedWidgetScript(kind:'click')`，随后 `propagation === 'live'` 又无条件调用
   `propagateLiveVars`，后者再次派发自身 `varsChanged` 并遍历下游 render。
2. **persistNodeVars 只异步 setOverlay，不更新 overlayRef.runtimeVars**：同一帧里后续的
   `triggerAutoRunButtonsForNode` / `handleRunButton` 读到旧的 runtimeVars，且 `handleRunButton` 先
   `buildPeerSnapshots` 后算 `liveVars`，导致 `/fn` 请求体里 `vars.tick` 与 `selfEntity.vars.tick` 不一致。
3. **定时器启停/改间隔误触发下游 autoRunOnChange**：`TimerControlBlock.onToggle` / `onIntervalChange`
   走 `commitVars(propagation:'render')`，changedKeys>0 就触发本节点或下游 autoRunOnChange 的 `/fn` 按钮。

## 修复前实测（9413 CDP，旧资产 `index-BlDQB5ZW.js`）

- 点“开始定时”：发出 1 次 `POST /fn/atlas-canvas/smoke`；节点文本仍是 `ops=1 tick=0 enabled=false`，
  按钮已显示“暂停定时”——autoRun 回声把自身 varsChanged 结果盖掉了。
- 点“暂停定时”：再次发出 1 次 `/fn/atlas-canvas/smoke`；节点文本 `ops=2 enabled=false`。
- 点间隔 `15s`：发出 1 次 `/fn/atlas-canvas/smoke`；节点文本 `ops=3 interval=15`。
- 点“触发一次”：`fnCount=1`，请求体读数 `varsTick=1` 但 `selfTick=0`（不同步），节点 `ops` 仅 3→4。

## 修复后实测（9413 CDP，资产 `index-BURUp111.js`，`hasMockBanner=false`，errors=[]，bad=[]）

- 点“开始定时”：`POST /fn/atlas-canvas/u_11pcgg4` ×1，`smoke` ×0；节点 `ops=2 tick=0 enabled=true interval=60`。
- 点“暂停定时”：`u_11pcgg4` ×1，`smoke` ×0；节点 `ops=3 tick=0 enabled=false interval=60`。
- 点 `15s`：`u_11pcgg4` ×1，`smoke` ×0；节点 `ops=4 tick=0 enabled=false interval=15`。
- 点“触发一次”：`u_11pcgg4` ×1、`smoke` ×1；节点 `ops=5 tick=1 interval=15`；请求体
  `varsTick=1 varsOps=4 varsInterval=15` 与 `selfTick=1 selfOps=4 selfInterval=15` 完全一致。

## 修复内容（5 个文件，commit `2da0cd1`）

- `src/core/runtime/canvasNodeActions.ts`：`CommitVarsOptions` 增加 `skipAutoRun?: boolean`。
- `src/hooks/script/useWidgetLiveInteractions.ts`：
  - `persistNodeVars` 同步写 `overlayRef.current.runtimeVars`；
  - `propagateLiveVars` 增加 `skipScriptDispatch`，当 click 已派发时跳过重复的 varsChanged/下游 render，
    仅保留语义边名与 `plan.mergedTargetVars` 写入；
  - autoRun 条件加 `!opts?.skipAutoRun`；
  - `handleScriptInputSubmit` 透传 `overlayRef.current.runtimeVars[nodeId]`。
- `src/hooks/script/useWidgetButtonRunner.ts`：先算 `liveVars`，再
  `buildPeerSnapshots(..., { [nodeId]: { vars: liveVars } })`，使 `selfEntity.vars` 与 `vars` 同帧一致。
- `src/card-engine/plugins/controls/interactiveControls.tsx`：timer 的 `onToggle` / `onIntervalChange`
  传 `{ propagation: 'render', skipAutoRun: true }`。
- `tests/hooksBehavior.test.ts`：新增 `live + triggerClickId` 单次派发、overlayRef 同步更新、
  `skipAutoRun` 跳过下游 autoRun 的回归断言。

## 回归结果

- `npm run typecheck`：通过。
- `npm test`：386 pass / 0 fail（其中 hooksBehavior 新增断言通过）。
- `npm run arch:check`：205 modules / 0 violations / 0 runtime cycles / 0 total cycles / 0 hubs。
- 部署：`VITE_BACKEND_WS_URL=/ws npm run build` 产出 `dist/assets/index-BURUp111.js`，
  `sudo -n systemctl restart atlas-latest-native`（20:50:09 启动），9413 CDP 页面无 Mock 警告。

## 教训

- 验收不能只看节点文本或“按钮能点”：要同时抓 `/fn/atlas-canvas/u_*` 与 `/fn/atlas-canvas/smoke`
  的真实请求次数，并比对请求体里 `vars` 与 `selfEntity.vars` 的对应字段。
- 带 `triggerClickId` 的控件（timer tick / image_button）与 `propagation:'live'` 组合必须单独验证“只跑一次”。
- 定时器启停/改间隔是控制态变更，和 tick 事件不是一类，必须显式跳过 autoRunOnChange 级联。
