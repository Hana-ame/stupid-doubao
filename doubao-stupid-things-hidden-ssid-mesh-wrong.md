# 把隐藏 SSID 直接归因于 Mesh，关闭 Mesh 后仍在

- 时间：2026-12-25
- 场景：本机 Wi-Fi 扫描发现两条空 SSID：`9e:4a:6b:7f:c5:b5`（5GHz CH52 80MHz -58dBm）和 `fe:7a:58:fc:16:10`（CH44 80MHz -78dBm）。
- 错误：只看到路由器 `mesh/GetMesh` 当时返回 `mode=controller`，加上本机隐藏 BSSID 和 `CMCC-UTQb-5G` 的 BSSID 后缀相近，就直接说它是“Mesh 主节点回程用隐藏 BSS”。用户关闭 Mesh 后再扫，两条隐藏 BSS 仍然都在。
- 实证：2026-12-25 21:43 通过远端 CDP 重新查路由器接口：
  - `mesh/GetMesh` 返回 `status=no, mode=unknown, success=0`
  - `mesh/getEasyMesh` 返回 `data=0`
  - `mesh/GetMeshDesire` 返回 `status=false`
  - `mesh/GetMeshNetworking` 返回 `data=false`
  - `mesh/getMeshRoamingCfg` 返回 `roamingSwitch=disable`
  说明 Mesh 和 EasyMesh 都关掉后，隐藏 BSS 还在——它不是 Mesh 回程。
- 真实来源线索：同型号 RG-MA3063 中国移动定制版的原生 OpenWrt 无线配置里，除用户可见 SSID 外还默认启用隐藏的运营商专用热点（如 `CMCC-GUIDE-LINK`、`CMCC-QLINK`，以及 `CMCC-SSID_6` / `CMCC-SSID_8` 等）；WEB 的 Wi-Fi 设置页不显示这些，前端源码的 `RadioMap` 里也有 `专用 Wi-Fi 1/2/3` 占位。`9e:4a:6b:7f:c5:b5` 大概率是移动定制固件的专用隐藏热点（和家亲/无感配网/专用 Wi-Fi），不是 Mesh；具体对应哪一个无法从空 SSID beacon 直接读出。
- 教训：不能因为 Mesh 主节点开着、BSSID 后缀接近，就把隐藏 VAP 当成 Mesh 回程；结论前必须做“关闭候选功能后复扫”或核对后端状态；未验证时只能说“疑似”，不能把猜测讲成定论。
- 正确做法：查 `mesh/GetMesh` 与 EasyMesh 状态，关闭 Mesh 后复扫；隐藏 BSS 仍存在则改查运营商专用热点/原生后台配置，不能继续在普通 Wi-Fi 设置页找开关。