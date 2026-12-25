# 记录 Atlas 全仓体检收口时我自己引入 React 19 异步 updater 回归，差点把“刷新即丢模板”当通过

- 时间：2026-12-26
- 仓库：`Hana-ame/atlas-hybrid-canvas`，分支 `full-audit-fixes-wip`
- 涉及提交：`c888d81`（阶段 2 六项阻塞修复）、`0b84096`（模板同步持久化修复 + gid trim + 回归测试）
- 验证方式：本地 9413 CDP 实测 + 192.168.1.27（DESKTOP-KA08GRL）9413 CDP 让 Gemini 原生导入 GitHub 分支做最终验收攻防

## 经过

阶段 2 六项阻塞修完后，我 push 到 `c888d81`，本地 `npm test` 418/0、`arch:check` 205/0、`typecheck` 0，并用 9413 CDP 跑了卡组编组/整组拖拽/整体复制/拖拽中 Delete 主卡/双页面远端删除主卡等主 E2E，全部通过。之后把最新分支导入 Gemini 做最终验收攻防。

Gemini 红队直接抓出我这次修复里自己引入的唯一阻塞：

- `src/hooks/canvas/useCanvasNodeOps.ts` 里 `handleSaveAsTemplate` / `handleDeleteCustomTemplate` 把 `nextTemplates` 的赋值和 `saveCustomTemplates()` 依赖在 `setCustomTemplates(updater)` 的 updater 里。React 19 下这个 updater 不在事件栈同步执行，紧接着调用 `saveCustomTemplates()` 时 `nextTemplates` 仍是 `null`，IndexedDB 永远不会被写入——自定义模板刷新即丢。
- 我本地的主 E2E 也没覆盖“存为模板 → 刷新 → 删除 → 刷新”的持久化路径，所以 418/0 + 主 E2E 通过仍然漏掉了这个回归。
- Gemini 结论因此是「有阻塞，暂不同意」。

## 修复与复测读数

1. `src/hooks/canvas/canvasCtx.ts`：`CanvasNodeOpsCtx` 新增 `customTemplatesRef`。
2. `src/App.tsx`：每次 render 同步 `customTemplatesRef.current = customTemplates`，传入 `nodeOpsCtx`。
3. `src/hooks/canvas/useCanvasNodeOps.ts`：保存/删除都从 `customTemplatesRef.current` 同步计算 `nextTemplates`，再同步执行 `customTemplatesRef.current = nextTemplates; setCustomTemplates(nextTemplates); void saveCustomTemplates(nextTemplates);`。
4. `src/hooks/canvas/useCanvasRfNodesSync.ts`：`collectStaleGroupSiblingIds` 两端 gid `.trim()`。
5. `tests/fullAuditFixes.test.ts`：新增源码回归测试，断言不再出现 `let nextTemplates` 且保存/删除均通过 ref + set + save 落盘。

修复后本地读数：

- `npm run typecheck`：0 错误
- `npm run arch:check`：205 files / 0 violations / 0 layer violations / 0 cycle / 0 boundary（205 modules, 0 runtime cycles, 0 total cycles, 0 hubs）
- `npm test`：419 pass / 0 fail
- 前端构建：`VITE_BACKEND_WS_URL=/ws npm run build` 产物 `dist/assets/index-BhGl0jAv.js`，8787 重启后非 Mock 模式
- 9413 CDP 模板持久化回归（`atlas-final-template.mjs`）：保存后 IndexedDB 立即写入；刷新后模板仍在且出现删除按钮；删除后 IDB count 0；再刷新删除按钮不出现（`TEMPLATE_PERSIST_PASS`）
- 9413 CDP 主回归（`atlas-final-reg.mjs`）：卡组编组、整组拖拽（src/sib 均 +66px 等量）、整体复制、拖拽中 Delete 主卡、双页面远端删除主卡后 A 端存活兄弟 dragging 清理、新建节点均通过；console errors 0 / bad HTTP 0（`FINAL_E2E_PASS`）

把最新提交 `0b84096` 重新原生导入 Gemini 复核后，Gemini 独立读到：与 `c888d81` diff 恰为声明的 5 个文件；`typecheck` 退出码 0；`arch:check` 205 modules / 0 violations / 0 cycles / 0 hubs；`npm test` 419 pass / 0 fail；核对 `customTemplatesRef` 与保存/删除的同步落盘链路后给出最终结论：**同意最终验收（无剩余阻塞项）**。

## 附带踩坑：远程会话隐藏页导致 React Flow 节点全 visibility:hidden

收口跑 E2E 时 `safePoint('sem-source')` 反复返回 null，调试点读到节点 rect 正常但 `elementFromPoint` 命中 `.react-flow__pane`，且所有节点 style 为 `visibility: hidden`。根因不是产品缺陷：当时 Edge 页面 `document.visibilityState === 'hidden'`（会话锁屏/页面不可见），React Flow 的 ResizeObserver 不派发、节点无测量尺寸，显示为 hidden，rAF 也不触发。在 CDP 里 `Page.startScreencast` 强制渲帧 + `Emulation.setFocusEmulationEnabled({enabled:true})` 后再 reload，页面恢复 visible，18 个节点全部 visible，真实鼠标 E2E 正常通过。

## 以后必须遵守的规则

1. **禁止把持久化副作用塞进 React setState updater。** React 19 下 updater 是异步执行的；需要同步落盘的列表操作必须用 ref 同步算 next + 同步写回 ref + setState + 立即 save，或把计算移到 setState 外的纯值路径。
2. **凡是写 IndexedDB/后端的 UI 功能，必须实测「保存 → 刷新 → 仍存在 → 删除 → 刷新 → 仍删除」完整持久化往返**，不能只测点击后状态或主流程 E2E。
3. 自己修复后仍要交给红队（Gemini）基于最新 commit 做最终攻防复核，并让它独立跑测试；双方读数一致（419/0 等）后才能宣布最终验收通过。
4. 远程隐藏页做 CDP E2E 前先确认 `document.visibilityState === 'visible'`，必要时用 `Page.startScreencast` + `Emulation.setFocusEmulationEnabled` 强制渲帧，避免把环境隐藏误判成产品故障或让测试假失败。