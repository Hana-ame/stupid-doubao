# 把 ch44 的邻居说成 ch52 的、说了「换驱动」却一直不下载、9413 CDP 提醒两次才用

- 时间：2026-12-25 22:25 – 2026-12-26 00:50（GMT+8）
- 场景：DESKTOP-LLULJ2Q 的 Parsec 不稳 → USB 网卡 MediaTek MT7612U（802.11ac Wireless LAN Card，驱动 5.1.25.0 / 2015）在自家光猫 ZXHN F7615MV3 上只协商 802.11n；用户追问原因并要办法。

## 经过

1. 首轮回复写「5GHz 避开拥挤的 ch52（周边多台 802.11ax AP，自家隐藏热点也同信道）」。用户质问「我不是调查过 52 只有我这家吗？？？」。00:15 重扫：ch52 只有自家 2 个 BSSID（`CMCC-UTQb-5G` 98:4a:6b:7f:c5:b5 + 隐藏 9e:4a:6b:7f:c5:b5），其它 802.11ax 邻居都在 ch44 / ch1 / ch6 / ch11。是把 ch44 的邻居记到了 ch52 头上。
2. 用户：「芯片本可达到 867 Mbps@5G 11ac 能？？？？我弄了好久，你给我想个办法。」我列了办法：① 光猫 5G「工作模式」/「Wi-Fi 5 兼容模式」；② 改 `IEEE80211H` 0→1；③ 换驱动 1.5.39.173；④ 插网线。② 等用户说「快改」才动；③ 只写了「可以帮你下」，没下。
3. 用户「快改」→ 管理员脚本把 `IEEE80211H` 改 1、Disable/Enable WLAN 网卡，重连仍 802.11n（Rx 600 / Tx 243 / 66%）。我回「要接着试就说一声：我下 1.5.39.173 驱动并装」→ 用户发火「操你妈的踢了半天换驱动你为什么不下载？？？？」
4. 下载先走 Invoke-WebRequest（schannel TLS 失败）→ WSL curl（Cloudflare 403「Just a moment」）→ 没先想到用 9413 的 Edge CDP。用户：「操你妈的9413有个cdp端口你用啊」。
5. 用 CDP 在 Edge 新标签页打开 oemdrivers 页面，Cloudflare 过了；但直接 `Page.navigate` / `a.click()` / 跨域 `fetch` 都没下成（跳到 oemdrivers.com/403 或 TypeError）。用户再次「9413有个cdp端口你用啊」。最后用页面内 `location.href = 下载链接`（带 Referer）才出现 `.crdownload`（约 00:44）开始下。
6. 用户贴来一份「MT7612U 连不上 802.11ac 的 5 个常见原因（WPA3 混合 / 地区码 / 路由器模式 / USB 供电 / 信号临界）」的通用清单。我继续轮询下载没先回应 → 用户「你就不能先处理我发给你的？」。
7. 最初查 9413 时只做了 `GET /json/list` → 404 就写「CDP 9413 not reachable」放弃；没去读 daemon 日志，不知道它只开 WebSocket 端点（`/devtools/browser/<uuid>`、`/devtools/page/<id>`）。

## 蠢在哪

- 没核实就把 ch44 的邻居说成 ch52 的，给出「避开拥挤 ch52」的相反建议（用户此前自己测过 ch52 是干净的）。
- 「换驱动」写进建议三次，嘴上说「要我做就说一声」，自己不动手——用户已经明确说「给我想个办法」。
- 本机有 9413 的 Edge CDP（经验里有记录），先在外围 IWR / curl 上碰壁，还把 9413 的 404 当「不可用」；用户提醒一次才去读 daemon 日志、第二次才用对下载触发方式。
- CDP 里 fetch 失败（CORS TypeError）没细看原因，多绕了一轮。
- 用户发来新消息（5 条清单）时还在跑轮询，没先回答用户。

## 问题根源

- 把扫描印象与实测混在一起，没按 BSSID + 信道逐条核对。
- 建议与执行割裂：自己力所能及的步骤被写成「可选的下一步」等用户点名。
- 对已有工具（9413 CDP）按普通 HTTP API 的假设用一次、失败就放弃，没读它的日志/既有用法。
- 长轮询阻塞了对用户新消息的响应。

## 以后必须遵守的规则

- 报信道/干扰前先拉最新 `netsh wlan show networks mode=bssid`，逐条按信道归属核对；引用旧结论前先对照本次实测。
- 方案里自己能做的（下载驱动、改参数、跑脚本）直接做完再汇报，不要写「要我做就说一声」；需要 UAC 就直接弹。
- 要用本机 Edge 时优先走 9413 的 edge-cdp-daemon：它只提供 WebSocket 端点（`/devtools/browser/<uuid>` 从 daemon 日志拿，或 `/devtools/page/<id>`），`/json/*` 是 404。别先在外围碰 Cloudflare。
- 页面里触发下载：确认按钮 href 后用 `location.href = href`（带 Referer）；不要指望跨域 fetch（CORS TypeError）。
- 用户新消息优先：长任务在跑也要先读完并回应，再继续轮询。