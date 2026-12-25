# Atlas 联合检验：Pi Agent 真实运行暴露 SSE 重放风暴与输出重复

时间：2026-12-25 22:16 ~ 22:30（CST）
仓库：`Hana-ame/atlas-hybrid-canvas`
修复提交：`ec1857d`（父提交 `690c5b8`，已 push origin/main）
测试房间：`atlas-e2e-fix-20261225`（真实 Pi 会话 `eg-pi-agent`，验证后可清理）

## 蠢在哪

- 用户问“所有功能都测过了？？？”、随后要求“阶段报告，然后继续”。补测到 Pi Agent 真实启动这一步时，只发了一句“请只回复两个字母 OK，不要调用工具，不要解释。”：
  - pi-runner 原始会话 JSONL（`runtime/data/pi-runner/sessions/atlas-e2e-fix-20261225/eg-pi-agent/2026-12-25T14-18-34-924Z_*.jsonl`）里 assistant 内容只有 1 个 `text: "OK"`；
  - 但画布卡片在约 4 秒后显示 54 个 `OK` 连在一起；重新打开该房间页面后，卡片直接展示 64KB 尾部全 `OKOK…`，并在 3 秒内发出 **128 次** `/pi/admin/events/stream` 请求。
- 根因一：`src/card-engine/plugins/controls/integrationControls.tsx` 每次父渲染都传入新的 `onRunResult` 内联闭包；`PiAgentBlock.tsx` 把它放进
  `commitResult → applyPiEvent → ensureAdminStream → useEffect` 依赖链。`agent_settled` 回调用 `commitResult → onRunResult → commitVars` 触发父渲染后，effect 清理并重新订阅。
- 根因二：`src/core/net/piMuxStream.ts` 在最后一个订阅退订时删除 channel，`lastSeq` 随 channel 丢弃；重新订阅时 `lastSeq: 0`，请求 `/pi/admin/events/stream?afterSeq=0`。pi-runner 的 `globalMuxEvents` 会重放历史事件（含 `text_delta: "OK"` 与 `agent_settled`），前端 `applyPiEvent` 又把 delta 追加到持久化的 `lastOutput` 后面，再次触发 `agent_settled` → 父渲染 → 重订 → 再重放，形成死循环（SSE 建连风暴 + 输出重复）。

## 修复内容（commit `ec1857d`）

1. `src/card-engine/blocks/integrations/PiAgentBlock.tsx`
   - `onRunResult` 改存 `onRunResultRef`，`commitResult` 只依赖 `[nodeId]`，不再随父组件渲染变化；
   - `applyPiEvent` / `ensureAdminStream` / 订阅 `useEffect` 依赖随之稳定，不再循环退订重订。
2. `src/core/net/piMuxStream.ts`
   - 首次连接使用跳过历史重放哨兵 `PI_MUX_SKIP_HISTORY_SEQ = 2_147_483_647`（`afterSeq` 与 `Last-Event-ID` 均传该值）；
   - 收到实时 `mux_event` 后按 SSE `id` 更新 `lastSeq` 并写入模块级 `lastSeqByChannelKey`；退订/重订保留游标，重连时从最后实时游标续传，而不是归零重放；
   - 首次连接仍正常加入 `globalMuxSubscribers`，后续实时广播事件不依赖 afterSeq 过滤，因此不会漏实时事件。
3. `tests/piMuxStream.test.ts`
   - 更新空 adminKey/noAuth 用例断言首次 `Last-Event-ID` 为跳历史哨兵；
   - 新增“首次连接跳过历史重放，收到实时事件后记录游标并在退订重订时从该游标续传”用例：首连 `afterSeq=2147483647` 收到 `id:42` 后，退订重订请求 `afterSeq=42`。

## 修复前 / 修复后实测

- 修复前（资产 `index-DCE5AMOp.js`）：真实 Pi 运行 UI 输出 54 个 `OK`（原始会话仅 1 个）；重新打开页面后 3 秒内 `/pi/admin/events/stream` 响应计数 **128**，卡片输出为 64KB 尾部重复 `OKOK…`，errors=[]。
- 修复后（资产 `index-CHvuozkb.js`，服务 active）：
  - 真实 Pi 运行输入同一提示词，`POST /pi/admin/atlas-e2e-fix-20261225/eg-pi-agent/prompt` 200，4 秒后卡片 `idle · 22:24:12`，输出文本恰为 **`OK`**（单次）；
  - SSE 首次连接仅 1 个 `/pi/admin/events/stream?afterSeq=2147483647`，不再出现 afterSeq=0 重放风暴；
  - 重新打开页面检查 3 秒，新 SSE 连接数 0（页面加载时仅 1 条已建立的复用连接），输出未再追加重复 `OK`，errors=[]。

## 同轮其他补测真实读数（用于说明不是只测 Pi 一处）

- 本地真实 PDF：WSL LibreOffice 生成 13,616 字节 PDF → 通过 `DOM.setFileInputFiles` 选择后，PDF 控件显示“共 1 页”，`img[alt="PDF 第 1 页"]` `naturalWidth=1100`、`src=data:image/png;base64,...`，无错误。
- 本地真实视频：ffmpeg 生成 9,355 字节 320×180 / 2s MP4 → 选择“直接上传 (S3)”并上传，`POST /api/storage/upload` 200，视频 `src` 为 `/api/storage/files/uploads/video/37af4999d12e26e55ef27bee.mp4`，`readyState=4`、`videoWidth=320`、`videoHeight=180`、`duration=2`；`video.play()` 后 `currentTime=0.9124`、`paused=false`。
- HTTP 按钮：临时探针同源 GET `/api/health` 200，状态栏显示 `直连请求成功 (HTTP 200)，返回：{"ok":true,"status":"up",...}`；显式 `useProxy:true` 时 `/api/proxy` 返回 403（后端 `ATLAS_ENABLE_PROXY` 默认关闭），属配置策略不是前端故障。
- 结构 CRDT：双客户端同房间拖动 `demo-image-node`，两端 transform 均从 `translate(560px,1335px)` 变 `translate(618px,1364px)`；已还原坐标。

## 测试流程上的蠢事

- 为了隔离测试，`openPage(..., {isolated:true})` 每次都 `Target.createBrowserContext` 新建隔离浏览器上下文 → 在用户 Edge 里弹新窗口。用户明确发火：“能不能不要打开窗口，切 tab 足够满足你了吧？” 之后禁止再新建窗口/隔离上下文：复用已有标签页，用 CDP 切 tab/刷新，不再用 `createBrowserContext` 反复弹窗。

## 回归

- `npm run typecheck`：通过
- `npm test`：**390 pass / 0 fail**（原 389 + 新增 1）
- `npm run arch:check`：205 modules / 0 violations / 0 runtime cycles / 0 total cycles / 0 hubs
- 构建：`VITE_BACKEND_WS_URL=/ws npm run build` → `dist/assets/index-CHvuozkb.js`（`PiAgentBlock-Dp3fJsde.js`），`atlas-latest-native` active。
- 测试房间清理：`probe-http-btn` 等探针已删，32 节点 / 30 边，rev 136。

## Gemini 导入 GitHub 复核

- 在 d27 远程 Edge 的目标 Gemini 会话（`https://gemini.google.com/app/a946cb2ed4d11231`）用右键“一键导入 GitHub 链接”+ 原生弹框“导入”重新导入仓库最新 main。
- Gemini 回复：导入包根目录 `atlas-hybrid-canvas-ec1857d00daf1a2a71469016538bda3021542716`（共 636 条目），确认包含 ec1857d（及此前 690c5b8）对 `src/core/net/piMuxStream.ts`、`src/card-engine/blocks/integrations/PiAgentBlock.tsx`、`tests/piMuxStream.test.ts` 全部改动；未发现竞态或重放回归，明确结论“通过，无新增阻塞缺陷”。
- Gemini 基于导入包实测：`npm run typecheck` 通过；`npm run arch:check` 205 modules / 0 violations / 0 runtime cycles / 0 total cycles / 0 hubs；`npx tsx --test tests/piMuxStream.test.ts tests/hooksBehavior.test.ts` 11 / 11 通过。

## 教训

- 真实集成不能只看“调用成功/有返回”；要核对原始会话输出与 UI 显示是否一致，并做刷新/重开页面检查 SSE 重放与重连风暴。
- React effect 依赖里绝不能放父组件内联回调派生出的 unstable callback；订阅类 effect 必须核对稳定性和清理后的游标保持。
- 浏览器验收一律复用已有标签页，不新建窗口/上下文。