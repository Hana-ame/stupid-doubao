# Atlas 联合检验第三、四轮：autoRun 双跑未收口、探针撞保留变量名、Gemini 导入 GitHub 只发了 commit 链接

时间：2026-12-25 20:55 ~ 21:12（CST）
仓库：`Hana-ame/atlas-hybrid-canvas`（`319018a` 父 `2da0cd1`；`aac1a6b` 父 `319018a`）
测试房间：`atlas-e2e-fix-20261225`（主 Agent 探针 `joint-submit-src/dst`，复测后已删除，room rev 100）

## 蠢在哪

1. **只修了表面双跑，没修同帧旧值**：`319018a` 修掉“无脚本输入框回车重复 autoRun”和“自身 autoRun
   与下游级联重复”后，主 Agent 就发 Gemini 复核；但没有验证“有脚本节点 A 的 `onSubmit` 写出口语义变量
   → 连到带 `autoRunOnChange` 的下游 B → 回车 submit 后 B 立即读值”这条同步链路。Gemini 指出
   `executeUnifiedWidgetScript` 与 `handleRunButton` 只调异步 `setOverlay`、不刷新
   `overlayRef.current.runtimeVars`，导致同一帧下游 autoRun 读到旧值；修复前实测下游请求体
   `payload=""`，节点文本却已显示 `SUBMITTED payload=S:hello`。
2. **自己的探针把输入变量绑成保留名 `input`/`out`**：脚本沙箱把 `vars.input` / `vars.output` 当作
   边通道数组（`src/core/scriptSandbox.ts` 收集边通道写入的循环）。探针用
   `onSubmit('inp1', ... vars['out'] = vars['input'])` 后回车，`trigger.value=""`，下游读到
   `out: [] / out__fanin: [[]]`，一度怀疑修复没生效。改成 `bind: 'draft'` +
   `vars['resultText'] = String(val ?? '')` 后，同一部署上立刻读到
   `vars.resultText="hello"`、`selfEntity.vars.resultText="hello"`，下游 autoRun 恰好 1 次。
3. **用户明确要「导入 GitHub」给 Gemini 新代码，却一直在聊天里发 commit SHA / diff**：之前几轮只把
   `2da0cd1`、`319018a`、`aac1a6b` 的 SHA 和读数通过聊天 prompt 发给 d27 Gemini，没有点页面上的
   「导入 GitHub」。用户发火后才补导入；第一次还把 commit 链接
   `https://github.com/Hana-ame/atlas-hybrid-canvas/commit/aac1a6bf...` 填进导入框，被校验直接报
   “不是有效的 GitHub 代码库网址”。正确填法是仓库/分支 URL
   `https://github.com/Hana-ame/atlas-hybrid-canvas`（默认分支 main）。

## 修复与实测读数

- `319018a fix: dedupe autoRun on input submit and downstream cascade`：
  - 无脚本输入框输入 `alpha` → `/fn/atlas-canvas/smoke` ×1；紧接着按 Enter → 新增 ×0。
  - 自身 autoRun 按钮 → 下游 autoRun 节点：输入 `gamma` → smoke ×2（自身 1 + 下游 1），不是 3。
- `aac1a6b fix: sync overlayRef runtime vars before downstream cascade`（3 处同步写入）：
  - `src/hooks/script/useWidgetScriptExecution.ts`：同步写自身 `overlayRef.current.runtimeVars[nodeId]`
    与语义下游 `changedTargetVars`，均在 `setOverlay` 前。
  - `src/hooks/script/useWidgetButtonRunner.ts`：按钮成功 `res.updatedVars` 写回同样先同步
    `overlayRef.current.runtimeVars[nodeId]`。
  - 主 Agent 修正探针后实测（资产 `index-BBH5Y2dX.js`，`hasMockBanner=false`，errors=[]，bad=[]）：
    输入 `hello` 回车，submit 触发的下游 `smoke` 请求 ×1，请求体
    `vars.resultText="hello"`、`selfEntity.vars.resultText="hello"`。
  - joint3 探针读数（同一提交）：修复前 `payload=""` → 修复后 `payload="S:hello"`。
- 回归：`npm run typecheck` 通过；`npm test` 387 pass / 0 fail；`npm run arch:check`
  205 modules / 0 violations / 0 runtime cycles / 0 hubs。
- 部署：必须 `VITE_BACKEND_WS_URL=/ws npm run build`，产出 `dist/assets/index-BBH5Y2dX.js`，
  `sudo -n systemctl restart atlas-latest-native`，9413 CDP 无 Mock 横幅。

## Gemini 导入 GitHub 复核

- 在 d27 的 Gemini 会话 `https://gemini.google.com/app/a946cb2ed4d11231` 中打开「导入 GitHub」，
  填 `https://github.com/Hana-ame/atlas-hybrid-canvas`（不是 commit URL），导入后输入区出现仓库卡片
  `hana-ame/atlas-hybrid-canvas`，消息发出后可见该仓库卡。
- Gemini 解压核验导入包：根目录 `atlas-hybrid-canvas-aac1a6bf274f6f24723dac19f9c0a5902ed2d213`，
  共 636 条目，确认包含 `319018a` 与 `aac1a6b`；逐行指出
  `useWidgetScriptExecution.ts` 163–167 / 501–505、`useWidgetButtonRunner.ts` 150–154、
  `useWidgetLiveInteractions.ts` 176/180、235/239、251 与 `tests/hooksBehavior.test.ts:266`，
  回复：“导入代码复核通过。”

## 教训

- 说“修复通过”之前，把用户点名的链路（submit → 语义输出 → 下游 autoRun 同帧读取）用真实探针跑一遍；
  Gemini 指出的旧值边界必须当成阻塞级回归补测，而不是只测次数去重。
- 写脚本探针避开沙箱保留名 `input` / `output`（它们是边通道寄存器数组）；用 `draft` / `resultText`
  这类普通变量名，先打印完整请求体再判断。
- 用户要求用产品/页面自带功能（如 Gemini「导入 GitHub」）交付新代码时，必须真的走该入口并留下
  页面可见结果（仓库卡片、导入包名、复核回复）；入口只接受仓库/分支 URL，commit 链接无效。