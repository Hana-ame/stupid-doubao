# Atlas 联合检验第五轮：单卡多个 autoRunOnChange 按钮向下游重复扇出

时间：2026-12-25 21:26 ~ 21:34（CST）
仓库：`Hana-ame/atlas-hybrid-canvas`（修复提交 `690c5b8`，父提交 `aac1a6b`）
测试房间：`atlas-e2e-fix-20261225`（探针 `multi-auto-src/dst`，验证后已删除，room rev 106）

## 蠢在哪

- Gemini 上一轮已经把“单卡多 autoRunOnChange 按钮扇出边界”明确写进反馈（建议暂时不改，等真的出现再统一收口）。主 Agent 当时只把 `aac1a6b` 的 overlayRef 同帧旧值补完就宣布闭环，没有把这条反馈当成可复现缺陷继续验证；用户追问“继续做啊，检查反馈修成push再检查”后才发现这是实打实的重复触发。
- 根因：`useWidgetButtonRunner.ts` 里 `handleRunButton` 每个成功按钮都各自沿出站连线遍历目标卡的 autoRun 按钮并调用 `handleRunButton`。当源卡有 2 个 autoRun 按钮时，同一下游卡被每个源按钮各触发一遍；而 `triggerAutoRunButtonsForNode` 只是并发执行按钮，没有把下游扇出聚合。
- 另外，如果直接把下游级联从 `handleRunButton` 抽到 `triggerAutoRunButtonsForNode` 里并用 `skipCascade` 跳过单按钮级联，同按钮在途 pending 重跑会因立即返回 false 而丢失下游级联，必须让 pending 调用等待最终重跑结果（waiters）才能不引入快速输入丢级联的新 bug。

## 修复前实测（9413 CDP，资产 `index-BBH5Y2dX.js`）

隔离房间加探针：
- `multi-auto-src`：`input(bind:draft)` + 两个 `autoRunOnChange` 按钮（`fnPath: /fn/atlas-canvas/smoke`）→ 出站边连到 `multi-auto-dst`；
- `multi-auto-dst`：一个 `autoRunOnChange` 按钮（同一 smoke）。
- 在源输入框输入 `x` 后抓 `POST /fn/atlas-canvas/smoke`：共 **4 次**，
  `multi-auto-src` ×2（源卡两个自动按钮，符合预期），`multi-auto-dst` ×2（被两个源按钮各扇出一次，重复）。

## 修复内容（commit `690c5b8`）

`src/hooks/script/useWidgetButtonRunner.ts`：
- `handleRunButton` 返回 `Promise<boolean>` 并增加 `skipCascade` 参数；成功/失败路径明确返回布尔值。
- `triggerAutoRunButtonsForNode` 以 `skipCascade=true` 并发跑完本卡全部 autoRun 按钮；至少一个成功时，再调用一次
  `triggerDownstreamAutoRunButtons(nodeId, cascadeDepth+1)`。
- `triggerDownstreamAutoRunButtons` 按目标卡聚合，对每张目标卡调用一次 `triggerAutoRunButtonsForNode`，不再按按钮数扇出。
- 同一按钮在途时 `pendingButtonRunsRef` 记录 `waiters`：重复调用返回等待 pending 重跑完成的 Promise；在 finally
  启动 pending 重跑并在 `.then/.catch` 唤醒 waiter，保证快速输入时下游级联不会丢，也不会按按钮数翻倍。
- 增设 `triggerAutoRunButtonsForNodeRef` / `triggerDownstreamAutoRunButtonsRef` 打破两个 useCallback 的循环引用；
  `cascadeDepth` 仍单调递增，在 `>=4` 处终止。

`tests/hooksBehavior.test.ts` 新增两条回归用例：
1. 单卡两个 autoRun 按钮：源卡两个按钮各执行一次，下游卡 autoRun 只级联 1 次；
2. 单卡多 autoRun 按钮连续两次触发：等待在途重跑，源卡按钮 4 次，下游仍按批次 2 次而不是按按钮数 4 次。

## 修复后实测（9413 CDP，资产 `index-DCE5AMOp.js`，`hasMockBanner=false`，errors=[]，bad=[]）

- 输入 `x`：`POST /fn/atlas-canvas/smoke` 共 **3 次**，
  `multi-auto-src` ×2、`multi-auto-dst` ×1；请求体 `draft="x"`。
- submit 语义回归：输入 `hello` 回车，下游 smoke 恰好 1 次，请求体
  `vars.resultText="hello"`、`selfEntity.vars.resultText="hello"`。
- 探针已删除，room rev 106。

## 回归结果

- `npm run typecheck`：通过。
- `npm test`：389 pass / 0 fail（新增 2 条全过）。
- `npm run arch:check`：205 modules / 0 violations / 0 runtime cycles / 0 hubs。
- 部署：`VITE_BACKEND_WS_URL=/ws npm run build` → `dist/assets/index-DCE5AMOp.js`，
  `sudo -n systemctl restart atlas-latest-native` active。

## Gemini 导入 GitHub 复核（d27，会话 a946cb2ed4d11231）

- 通过 Gemini 页面「导入 GitHub」重新导入仓库默认分支 main（先点左键导入入口/再点一键导入弹框“立即导入”，
  页面 toast “GitHub 仓库已导入”），输入区出现 `gem-attachment-content` 仓库附件卡；
- 发送 690c5b8 修复说明与 9413 CDP 读数；Gemini 解压本次导入包
  `atlas-hybrid-canvas-690c5b83d49e94e4b21dc07d69e357b2d5aa4246`（636 条目），确认包含
  `useWidgetButtonRunner.ts` 与 `tests/hooksBehavior.test.ts` 改动，并实跑：
  typecheck 通过、arch:check 205/0、`tests/hooksBehavior.test.ts` 8/8 通过，回复：“**通过，无新增阻塞缺陷。**”

## 教训

- 联合检验里对方给出的“非阻塞/以后再说”的反馈也要实际造探针验证一次；单卡多自动按钮、快速输入触发 pending
  这类并发边界不能只靠读代码假设安全。
- 抽出级联聚合逻辑时必须同时检查失败分支、pending 重跑与深度上限，不能只改正常路径，否则容易引入“快速输入
  丢下游级联”的回归。
- 走 Gemini「导入 GitHub」时，直接往输入框放仓库链接再点「导入 GitHub」容易触发用户脚本等待原生弹框超时；
  本次成功路径是在弹框/一键导入面板里点“立即导入”，确认页面出现“GitHub 仓库已导入”和 `gem-attachment-content`
  卡片后再发送复核请求。