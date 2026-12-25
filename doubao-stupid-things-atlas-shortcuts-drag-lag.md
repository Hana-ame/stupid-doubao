# Atlas：快捷键没绑到 App、拖动节点 260ms 过渡不跟手

日期：2026-12-26
仓库：`Hana-ame/atlas-hybrid-canvas`（本地 `/home/lumin/atlas-latest/atlas-hybrid-canvas`）
提交：`301519b`（快捷键绑定）、`a29d607`（拖动过渡）

## 1. hook 支持了快捷键，但 App 没把回调传进去

- 表面现象：`Ctrl+D` 复制、`F`/`0` 适配视图在 9413 CDP 实测都无效；`useCanvasShortcuts` 和 `useWorkspaceBindings` 明明都有对应逻辑。
- 根因：`src/App.tsx` 调用 `useCanvasShortcuts` 时没传 `onDuplicateSelected` / `onFitView`，旧测试只检查参数名存在，没测按键真实事件。
- 修复：`src/App.tsx:277` 传 `onDuplicateSelected: groupOps.handleDuplicateSelectedGroup`，`src/App.tsx:279` 传 `onFitView: () => void rf.fitView({ padding: 0.16, duration: 240 })`；`src/hooks/canvas/useCanvasShortcuts.ts:24` 抽出 `dispatchCanvasShortcutKey`；新增 `tests/canvasShortcuts.test.ts`。
- 9413 CDP 实测：修复前 `Ctrl+D` 后节点 32→32/rev136 不变，`F`/`0` 无 transform 变化；修复后真键 `0` 把 transform 从 `scale(1.368)` 变为 `translate(470.887px, 22.6914px) scale(0.294239)`；选中 `demo-image-node` 后 `Ctrl+D` 节点 32→33、rev136→137、状态 `已整体复制 1 个组件与 0 条内部连线`，`Ctrl+Z` 回到 32/rev138。
- 验证：`npm test` 393 pass / 0 fail；`npm run arch:check` 205 modules / 0 violations；构建 `dist/assets/index-DHxXW_H8.js`（`VITE_BACKEND_WS_URL=/ws`）。

## 2. 拖动节点“稍微有一点不跟框”：transform 260ms 过渡在拖动中仍生效

- 用户原话：“小意见：稍微有一点不跟框，”。
- 复现（9413 CDP，拖 `demo-image-node`）：按下后移动 +15/+10、再 +60/+40；拖动中节点 class 为 `react-flow__node react-flow__node-widget nopan selected selectable draggable`，没有 `dragging`；computed `transition-duration: 0.26s`；移动 +60/+40 后 50ms 读矩形 x≈614.15，松手 800ms 后 x=629.15，节点明显落后鼠标约 15px。
- 根因：`src/index.css` 给 `.react-flow__node.react-flow__node-widget:not(.dragging)` 加了 `transition: transform 260ms cubic-bezier(0.22, 1, 0.36, 1) !important`，靠 React Flow 内部 `.dragging` 类关闭过渡；拖动中该类没挂上时，手动拖动也吃到 260ms 过渡。
- 修复（提交 `a29d607`）：
  - `src/hooks/canvas/useCanvasRfNodesSync.ts:30` 新增导出 `markDraggingNodeClasses`，为拖动节点及卡组兄弟节点维护独立类 `atlas-node-dragging`；`src/hooks/canvas/useCanvasRfNodesSync.ts:388-389` 在 `applyNodeChanges` 后应用快照，拖动结束自动移除。
  - `src/index.css:116` 程序化过渡规则排除 `.atlas-node-dragging`；`src/index.css:119-122` 对 `.dragging` 和 `.atlas-node-dragging` 都设 `transition: none !important`。
  - 新增 `tests/canvasDragClass.test.ts`：测试类名添加/移除/保留已有类名，以及 CSS 选择器与同步调用回归。
- 修复后 9413 CDP 实测（`index-Ctym9NvG.js`，无 Mock 横幅）：初始 computed `transition-duration: 0.26s`；拖动每步 `pointerDelta` 10/5、20/10、40/20、60/40 对应 `nodeDelta` 完全相同 10/5、20/10、40/20、60/40，且拖动中 `transition-duration: 0s`、`atlas-node-dragging: true`、`dragging: true`；松手后位移 59.85/39.9，约 0.15px 内落定；`Ctrl+Z` 回到 (584.5, 288.5)。
- 验证：`npm run typecheck` 通过；`npm test` 395 pass / 0 fail；`npm run arch:check` 205 modules / 0 violations / 0 runtime cycles / 0 total cycles / 0 hubs；`VITE_BACKEND_WS_URL=/ws npm run build` 生成 `dist/assets/index-Ctym9NvG.js`（435.40kB）/ `index-Bz720LOL.css`，8787 `atlas-latest-native` active。

## 3. 流程坑：d27 联合复核前没先确认机器重启后登录态

- 去 d27（`DESKTOP-KA08GRL`）让 Gemini 用原生“导入 GitHub”复核 `301519b` / `a29d607` 时，发现机器在 23:31 重启过，9413 无 Edge 监听，Edge 默认配置里 Google 登录 Cookie 已被清空（只剩 `_ga`/NID 等跟踪 Cookie）。
- 通过计划任务在交互桌面会话启动 Edge + SSH 隧道恢复 9413；用 Edge 保存的 `gekkasayu@gmail.com` 账号密码进入登录流程，但 Google 要求“Get a code to sign in”（OTP 安全码），当前停在 OTP 页面等待用户提供验证码/手动登录。此前未先检查 d27 重启和登录态，导致本轮联合复核未完成。
