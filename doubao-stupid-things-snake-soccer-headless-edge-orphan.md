# Snake Soccer 测试用 headless Edge 泄漏，在后台空转约 25 小时 CPU

> 测试脚本以 detached+unref 启动独立 profile 的 headless Edge，只关 CDP WebSocket 就 process.exit，浏览器成了孤儿并一直被后续测试复用；直到用户发现 CPU 占用 41.5% 追问，才查明并修 cdp.mjs。

## 1. 测试脚本泄漏 headless Edge，长期占用 CPU

- **时间**：2026-12-26（多次测试；约 21:57 被发现，22:00–22:02 排查修复，GMT+8）
- **经过**：
  1. 为 Snake Soccer 3D 做 headless 页面测试，写了 `E:\snake-soccer-test\cdp.mjs`：用 `spawn(EDGE, args, { detached: true, stdio: 'ignore' })` + `child.unref()` 启动 Edge，参数包含 `--headless=new`、`--use-angle=swiftshader`、`--enable-unsafe-swiftshader`、独立 `--user-data-dir=E:\snake-soccer-test\profile`、`--remote-debugging-port=9333`。
  2. 测试脚本结束时只调用 `c.close()`（只关 WebSocket），随后 `process.exit(0)`，从未关闭浏览器进程；`launch()` 只要探测到 9333 可访问就直接复用已有实例。
  3. 浏览器脱离脚本后成为孤儿，残留测试页的 requestAnimationFrame/游戏渲染循环在 SwiftShader 软件渲染下持续运行；用户采样时它（PID 19204）占全机 CPU 41.5%（12 逻辑核），累计 CPU 时间 90194 秒（约 25 小时）。
  4. 用户关闭正常 Edge 窗口后它仍活着并追问「为什么关掉edge这些还是开着？？？不可以这样，你查明原因」。正常 Edge 窗口与这个 headless 实例使用不同 user-data-dir/进程树，关窗口当然关不掉它。
  5. 排查时 PID 19204 已退出（9333 无监听，profile\Local State 最后写入 21:59:19）；随后在 cdp.mjs 补 PID 文件与退出/信号钩子，taskkill /T /F 结束进程树，并校验命令行只杀 `snake-soccer-test\profile` 的 `--headless` 进程；验证启动后退出无残留。

- **蠢在哪**：
  - 写测试基础设施时只想着「脚本跑完」，错误地把 detached+unref 当成方便，没有配套清理逻辑。
  - 把「关闭 CDP WebSocket」当成「关闭浏览器」，`c.close()` 后直接 `process.exit(0)` 留下一整棵 Edge 进程树。
  - 一整天反复测试、反复复用 9333 实例，从未检查是否有残留进程/端口和 CPU 占用，直到用户自己采样发现。
  - 让残留页面在 SwiftShader CPU 软件渲染下空转约 25 小时，把用户的机器当持续负载跑。
  - 用户关正常 Edge 没关掉它，说明它不是用户可见的 Edge；我们却让这个隐藏测试实例长期存在，污染用户环境。

## 问题根源

- 对 detached/unref 的生命周期理解不到位：detached+unref 只解决父进程不等子进程，不解决子进程退出清理。
- CDP 接口语义没弄清：`ws.close()` 只是断开调试连接，不是 `Browser.close` 也不是结束进程。
- 缺少自动化测试脚本的基础清理约定和退出钩子，测试跑通就结束，没有验收「退出后无残留」。
- 只关注页面测试结果，不检查本机资源；测试 helper 的副作用没有纳入收尾检查。

## 以后必须遵守的规则

- 测试用 detached/后台浏览器必须记录 PID（PID 文件），在 `exit`/`SIGINT`/`SIGTERM`/`SIGHUP` 里结束整棵进程树（`taskkill /PID <pid> /T /F`）；启动失败也要清理。
- 复用已有调试端口实例时也要识别并接管 PID，脚本退出时一并清理；不能直接 return 复用而不管理。
- 杀进程前校验命令行同时包含专用测试 profile 路径和 `--headless`，绝不误杀用户正常浏览器；禁止用默认 Edge profile 启动。
- 测试收尾必须检查：调试端口无监听、无对应进程、PID 文件已删除；不能只看看测试断言通过。
- 任何测试辅助脚本如果会拉起长驻进程，先写好退出清理再跑；不能把「用户没发现」当作没出问题。