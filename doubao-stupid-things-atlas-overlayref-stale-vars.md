# Atlas 第三轮遗漏：submit 脚本更新下游变量后，下游 autoRun 仍读到旧值

时间：2026-12-25（Atlas Hybrid Canvas 联合检验，HEAD 319018a → aac1a6b）

## 发生了什么

`319018a` 修完输入回车与下游双跑后，我把结果发给 d27 上的 Gemini 复核。Gemini 读代码指出残留缺陷：`executeUnifiedWidgetScript` / `handleRunButton` 写 `runtimeVars` 只调了异步 `setOverlay`，没有同步更新 `overlayRef.current.runtimeVars`；紧接着触发的下游 autoRun 仍从 `overlayRef.current` 读旧值。

本地 9413 CDP 复现（隔离房间 `atlas-e2e-joint3-20261225`）：

- 探针链：`probe-submit-script`（input + `onSubmit('inputBox')` 写 `vars.payload = 'S:' + val`，输出端口 `label=payload`）→ `edge-probe-submit-cascade` → `probe-submit-downstream`（inputPort `label=payload` + autoRunOnChange `/fn/atlas-canvas/smoke`）。
- 修复前：输入 `hello` 回车后，节点文本已是 `SUBMITTED payload=S:hello`，但 submit 触发的下游请求 `payload=""`、`selfEntity.vars.payload=""`。

## 修复（commit `aac1a6b`）

文件：

- `src/hooks/script/useWidgetScriptExecution.ts`：自身 `res.updatedVars` 与语义下游 `changedTargetVars` 在 `setOverlay` 前同步写入 `overlayRef.current.runtimeVars`。
- `src/hooks/script/useWidgetButtonRunner.ts`：`handleRunButton` 的 `res.updatedVars` 在 `setOverlay` 及下游级联前同步写入 `overlayRef.current.runtimeVars`。

## 修复后真实读数

- 9413 CDP 同探针：输入 `hello` 回车后下游请求 `payload="S:hello"`、`selfEntity.vars.payload="S:hello"`，节点文本 `STATE input= payload=S:hello`，`errors=[] bad=[]`。
- `npm run typecheck` 通过；`npm run arch:check`：205 modules / 0 violations / 0 runtime cycles / 0 total cycles / 0 hubs；`npm test`：387 pass / 0 fail；`VITE_BACKEND_WS_URL=/ws npm run build`：`dist/assets/index-BBH5Y2dX.js` 434.39 kB；服务 `atlas-latest-native` active。
- 回归：`probe-input-fn` 输入 alpha 立刻 Enter 共 1 条 `/fn`；`probe-input-own` 输入 gamma 共 2 条（自身 1 + 下游 1）；timer 级联与 `eg-fetch-card` 三连击（3 次 200，无 Payload too large）、joint2 综合回归均仍通过。
- Gemini 通过 Gemini 页面原生“导入 GitHub”导入仓库 `Hana-ame/atlas-hybrid-canvas`（main，`aac1a6b`），实际解压核验导入包根目录 `atlas-hybrid-canvas-aac1a6bf274f6f24723dac19f9c0a5902ed2d213`（636 条目），确认包含 `319018a` 与 `aac1a6b` 全部改动并回复“导入代码复核通过”，逐处核对 `useWidgetScriptExecution.ts:163-167`、`:501-505`、`useWidgetButtonRunner.ts:150-154`、`useWidgetLiveInteractions.ts:176/180/235/239/251`、`tests/hooksBehavior.test.ts:266`。

## 教训

- 异步 React `setState` 不能当作同步写入：同一事件帧内后续逻辑若读 `ref.current`，必须在 `setState` 前同步刷新 `ref.current`，否则界面文本已更新、下游却拿到旧值。
- “界面/节点文本正确”不等于下游收到正确值；要同时抓下游 `/fn` 请求体与 `selfEntity.vars` 核对。