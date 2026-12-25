# doubao-stupid-things-atlas-expanded-e2e-misses.md

> 一份独立的蠢事记录。这次的问题不是“没测”，而是“测了局部就以为够了”：示例卡 `vars 驱动形态演示` 点一次按钮慢一拍、重置完全无效，`全能控件用法百科` 的滑动日志显示 `undefined%`，都是我在多轮修复后仍没逐个控件实测、只跑定向测试和看类型检查漏掉的。

## 经过

- **时间**：2026-12-25 19:36–20:05（GMT+8）
- **项目**：Atlas Hybrid Canvas（WSL `~/atlas-latest/atlas-hybrid-canvas`，本地 8787）
- **经过**：
  1. 用户要求「多测测」，我按 9413 CDP 隔离房间扩展实测了 A/B/C/D/E 五批：语义信号链、数据流、响应式示例、媒体卡、FSM 全生命周期、EFSM 边通道、all-in-one 页签、2D Pad、四态图片按钮、图片节点灯箱/裁剪、模型卡、拖拽缩放等。
  2. 扩展 B 发现 `eg-reactive-onchange` 输入滑块时一次变化会发两个 `varsChanged`：第一个用 `prev=12,cur=25` 算出 `sum=33`，紧接着 keyUp commit 又发 `prev=25,cur=25`，worker 判断无差异返回旧 `sum=20` 并把 33 覆盖掉；同时实时输入不会触发 `autoRunOnChange` 按钮；卡片高度 285 还把底部 textarea/按钮裁掉导致不可点。用户之前反复强调过「不要只写成功失败，写真实值」「修完必须测」，这些问题本该在上一轮修完后逐项复测时发现。
  3. 扩展 C 实测发现更明显的问题：
     - `vars 驱动形态演示`：点「放大宽高」后卡片实际放大到 480×270，但卡片文字仍显示上一状态 `380×205`；点「重置」后标题/颜色/位置全都不恢复，下一次点击才把上一次的值显示出来（慢一拍）。
     - 根因一：脚本沙箱事件回调改完 `vars.width/height/pos/title` 后，第二次重跑顶层代码仍读旧 `ctx.entity` 快照。
     - 根因二：`normalizeFnResponse` 把 worker 返回的完整 `vars` 与请求前 fallback 做 `{...fallback, ...updatedVars}` 合并，脚本 `delete vars.title/type/color/width/height/pos` 删掉的键又被旧值合并回来了，重置类操作彻底失效。
  4. 扩展 E2 点 `all-in-one` 滑动条时数值从 60 变 85/80，但卡片日志写 `onChange("demoSlider") -> undefined%`：因为 `cheatsheetScript.ts` 回调写成了 `(info) => info.value`，而沙箱的约定是 `(nextVal, prevVal, key)`，首参直接是变化后的值。
  5. `/fn` 自动运行其实已有真实返回值，但按钮状态栏只写 `已更新本地 vars (e.g. Fetch 执行卡 · /fn 或 HTTP（/api/health）)`，没有把真实值给用户看；直到打开检视器「高级」页签才看到 `[btn:执行 /fn] 返回：{...}`。
  6. 测试过程中还差点误判「检视器打不开」：我的测试 helper 只找 `button[title="关闭编辑面板"]`，实际关闭按钮是 `aria-label="关闭编辑面板"`；应用本身没错，是测试脚本的 DOM 选择器写错导致 false negative。类似地，`h.focus` 会点到 `Edge 状态 A...` 副本行，导致定位错节点。

- **蠢在哪**：
  - 以为 `typecheck` 过 + 定向 24 项测试过 + 构建成功就等于示例卡没问题，没有逐张卡去点每一个按钮、拖动条、重置、页签。
  - 明明上一轮刚因为「修完不测」被斥责并写了笔记，这一轮仍然让种子里的核心演示卡（`var-morph`、`all-in-one` 滑块）带着坏行为留到用户说「多测测」才暴露。
  - 没有检查 `onChange` 回调参数约定与示例代码是否一致；只看 UI 数值变了，没看日志里的真实 trace 值。
  - 状态栏用泛泛的「已更新本地 vars」掩盖了真实返回值，违背用户已记在偏好里的「不要只写成功失败，写真实值」。
  - 写测试时先按 `title` 找关闭按钮，实际 DOM 是 `aria-label`，差点把自己的测试脚本 bug 当成产品 bug 报给用户。

## 修复与实测真实读数

- **修复**：
  - `src/core/graph/varsDelta.ts`：`varsValuesEqual` / `changedPatchKeys` 过滤新旧值相同的 live/commit 补丁；`useWidgetLiveInteractions.ts` 重复补丁直接跳过、不重复 pushHistory / 发 varsChanged / 触发 autoRun；`setVarsLive` 实时输入即调用 `triggerAutoRunButtonsForNode` 与 `triggerDownstreamAutoRunButtons`；`useWidgetButtonRunner.ts` 运行中同键按钮支持 pending 重跑最新值。
  - `src/core/scriptSandbox.ts`：新增 `syncEntityFromVars()`，每次 `runUserCode` 前把 `vars.title/type/category/color/width/height/pos/x/y` 同步回 `ctx.entity`；成功响应加 `varsComplete: true`。
  - `src/core/runtime/backendScriptClient.ts`：`varsComplete === true` 时整体替换 `updatedVars`（仅保留派生 `fnResult`），不再合并旧字段。
  - `src/core/templates/seed/seedNodes.ts`：`eg-reactive-onchange` 高度 285→410；`var-morph` 的 `resetAll` 从 `delete vars.*` 改为显式写回 `type/title/color/width/height/pos` 基础值。
  - `src/core/templates/cheatsheetScript.ts`：`onChange('demoSlider', (nextVal) => ... + nextVal + '%')`。
  - `src/hooks/script/useWidgetButtonRunner.ts`：状态栏改为显示真实 `buildButtonOutcomeLog` 结果（过长截断到 180 字），检视器运行日志保留完整 `返回：{...}`。
- **自动化验证**：`npm run typecheck` 通过；`npm test` 383 pass / 0 fail（含新增 `tests/varsDelta.test.ts`、`tests/fnPayloadEcho.test.ts` 的 varsComplete 回归、`tests/scriptSandbox.test.ts` 的 ctx.entity 同步与 onChange 真值断言）；`npm run arch:check` 205 modules / 0 violations / 0 cycles / 0 hubs。
- **9413 CDP 扩展实测（隔离房间 + 新构建 `index-Du_aNjCE.js`，serverRevision 66）**：
  - 响应式卡：滑块 A 到 50 → 显示 `自动派生结果：A + B = 58`、状态行 `onChange(["valA","valB"]) 自动算出 sum=58`；滑块 B 回 0 → `A + B = 50`。
  - 多行 textarea 未消失，输入后可广播 `已广播：第一行第二行`；切拒绝连线后显示 `A + B = 50 · 拒绝新入线`、按钮变 `恢复允许连线`。
  - Fetch 卡输入后自动 `/fn/atlas-canvas/smoke` HTTP 200 / `hasResult:true`；检视器「高级 (1)」→「运行日志 (1)」显示 `[btn:执行 /fn] 返回：{"nodeId":"eg-fetch-card","vars":{"input":"真值测试",...}}`；状态栏同步显示真实 `返回：{...}`。
  - `var-morph`：初始 `当前：380×205 · 坐标 (960, 1005)`；`放大宽高` 立刻 `当前：480×270` 且卡片实际宽 456px（0.95 缩放）；`切 type/色` 立刻 `ALERT 告警模式（vars.color 变色）`；`pos.x +80` 立刻 `当前：380×205 · 坐标 (1040, 1005)` 且节点屏幕 x 位移 +72px（0.9/0.95 缩放）；每次 `重置` 立刻回到 `形态 / 380×205 / (960, 1005)` 与原始屏幕位置。
  - `all-in-one`：四个页签 `UI 块 / 脚本 API / 联动/边 / 正文/MCP` 逐一点击均切换内容；`测试 +1` 0→1→2；滑动条 60→85（点击 85% 位置）→80（ArrowLeft），日志分别显示 `onChange("demoSlider") -> 85%` 与 `-> 80%`。
  - 2D Pad：初始 `向量：(25, -15)`；真实拖拽后输入变 `-60,60`；点底部变 `0,-80`。
  - 四态图片按钮：OFF→点击 `已开启 / 状态：ON · 点击 1 次`→再点 `未开启 / OFF · 点击 2 次`，悬停显示 HOVER 图。
  - 图片节点：`object-fit` contain→cover 切换成功；大图预览灯箱打开且图片 naturalWidth=245/naturalHeight=150；Escape 后灯箱 fixed 层数量归 0。
  - FSM 全生命周期：IDLE→RUNNING→PAUSED→RUNNING→DONE→IDLE，监视器累计转移 1→2→3→4→5；IDLE 最终显示 `进入次数：2 · 来源：DONE (restart)`；清空日志后状态回到 `IDLE · 累计转移 0 次 · 日志已清空`。
  - EFSM 边通道：IDLE 写入 start 后变 `IDLE · 待机`；RUNNING 签收后变 `RUNNING · 激活 · 进入次数：1 · 来源：IDLE (start)`。
  - 画布：节点拖拽屏幕位移 +84.5px / +38px；滚轮缩放 viewport scale 0.95→1.32501；空白拖拽后 translate 从 `(-777.757px, -1052.94px)` 变到 `(1702.39px, 184.037px)`（真实 pan 生效）。
  - 媒体卡：视频卡有外链输入 + 第三方外链/直接上传/加载按钮；PDF 卡有链接输入/加载/本地 PDF 解包按钮；Pi Agent 卡有 prompt 输入、角色切换、启动按钮，均正常渲染无控制台错误。
- **提交与部署**：commit `610d099`（live vars / auto-run / varsComplete / var-morph 修复）与 `94a0df7`（onChange 真值、状态栏真实值、测试），均已 push 到 `main`；已重新构建并 `systemctl restart atlas-latest-native`（active），种子发布 `serverRevision 66`。

## 以后必须遵守的规则

1. **说「多测测」就逐控件实测**：至少覆盖示例卡上的每个按钮、拖动条、页签、重置、灯箱、键盘、拖拽，不把「卡片渲染出来」当成功能通过。
2. **涉及 vars 驱动的属性（width/height/pos/title/color/type）必须检查即时性**：点一次立刻读 DOM 文本和真实几何，不能允许「慢一拍」；重置必须显式验证恢复到基础值。
3. **响应式/日志必须核对真实值**：`onChange` 日志、按钮状态栏、检视器运行日志都要看到真实数字/返回 JSON（如 `85%`、`"input":"真值测试"`），不允许 `undefined` 或泛泛的「已更新」。
4. **测试 helper 的 DOM 选择器也要核对**：按钮可能用 `aria-label` 而非 `title`，节点标题可能带编号或 `Edge ` 副本；选择器写错导致 false negative 时先查真实 DOM，不要误报产品缺陷。
5. **测完先记笔记再汇报**：按用户要求把本轮踩坑与修复真实读数写入独立 md 并 push；最终回复同步写入 `E:\knowledge-base\messages\reply-main-<时间戳>.txt`。