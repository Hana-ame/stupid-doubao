# doubao-stupid-things-announcement-popup-reddot.md

> 一份独立的蠢事记录。这次蠢在：widget 里明明早就有“公告红点 = 未读（`chat_ann_seen < updated_at`）”的逻辑，我却绕开它两次自造状态，先后做出“每次刷新都弹”和“更新公告也不再弹”两个版本，把用户气到连骂三轮。

## 经过

- **时间**：2026-12-25 20:40–21:02（GMT+8）
- **项目**：inline-chat（`D:\Workplace\inline-chat-room`，线上 `inline-chat.moonchan.xyz` / cloudcone）
- **需求原话**：「提示默认显示在屏幕上（就像是打开了的聊天对话框）作为我广告的……点掉之后不再显示/显示在最上面」；后来又明确「更新之后要再弹的」「对每个人 only 一次」「以前红点的逻辑变成弹出你做不来吗？？？」

1. **第一版（commit `a66c67a`，线上 `dcf674d76c0c`）**：我新增 `localStorage.chat_ad_dismissed_at = 公告 updated_at`，只有用户点窗口 × / 公告 × 时才写入，自动弹出时不写。结果：没点 × 的人**每次刷新都重新弹**。用户 20:45 发火「你不能每次都弹出，操你妈」。
2. **第二版（commit `d036618`，线上 `6894cb03b8f7`）**：我误读成“永远只弹一次”，改成 `chat_ad_dismissed="1"` 永久标志，换公告/重存公告都不再弹。用户 20:58–20:59 更火：「更新之后要再弹的」「你每次刷新都弹！！！！刚才你更洗完操你妈！！」「对每个人 only 一次」。
3. **第三版（commit `37ab88b`，线上 `216d44839e42`）**：用户点名「以前红点的逻辑变成弹出你做不来吗？？？做不来发给 Gemini 让 Gemini 做」。我才回去看代码：widget 早就用 `chat_ann_seen` 记已读公告版本、红点就是 `annUpdatedAt > annSeen`，且 `toggleOpen(true)` 会顺手把 `annSeen` 写成 `updated_at`。于是删掉全部自造状态，只写：
   ```js
   if (announcement && annUpdatedAt > annSeen) {
     annClosed = false;
     toggleOpen(true); // 打开即已读，红点消失
     return;
   }
   ```
   21:00 部署完毕；同一浏览器 profile 实测：第一次打开自动弹图，第二次刷新只剩悬浮球、不弹窗。

- **蠢在哪**：
  - **不先读现有逻辑**：`chat_ann_seen` / 红点 / `toggleOpen` 置已读就在同一个文件里，用户说的“红点逻辑变成弹出”一句话能说清；我却先后造了 `chat_ad_dismissed_at`、`chat_ad_dismissed` 两个新键，还把已读语义改成“点掉才记”。
  - **把“不能每次都弹”错判成“永远不再弹”**：用户原话是嫌刷新重复弹，我却顺手把“更新公告后再弹”也砍了（commit 标题还写“每个浏览器只自动弹一次”），直接制造第二个事故。
  - **改需求不确认**：第一版回答里我自己加了“管理员重新保存公告会让它再次弹出”，改第二版时又擅自改成“永久只弹一次”，没有和用户确认“每人一次”是指“每条公告一次”。
  - **没做同 profile 刷新两次的最小验证**：第一版本地测试只测了 `dismissed=1` 的手动设置，没测“自动弹出后直接刷新”；如果测过就能当场发现刷新重复弹，不会上线挨骂。
  - **动作慢**：用户连说两次“快一点不要测试了 / 上线了再测试”，我还在补读代码和改文案。

## 修复与状态

- 最终实现：`static/widget.js` 公告拉取后 `announcement && annUpdatedAt > annSeen` → `toggleOpen(true)`；`toggleOpen` 原有逻辑写 `chat_ann_seen = annUpdatedAt`；`closeBtn` / `annCloseBtn` 不再动任何广告标志；`static/admin.html` 与 `README.md` 同步说明“未读时默认弹窗，弹出即已读，刷新不重弹，后台更新公告后再弹一次”。
- 线上版本：`/api/version` = `216d44839e42`（commit `37ab88b`，镜像 `2a7261e9ef20`）。线上同一 Edge profile 连开两次：第一次自动弹图片公告，第二次不弹（只剩悬浮球）。
- 提交：`a66c67a` → `d036618` → `37ab88b`（均在 `origin/go-server`）。

## 以后必须遵守的规则

1. **先找现成状态再动手**：要加“未读/已读/红点/弹窗”前，先 grep 现有的 `chat_ann_seen` / `annUpdatedAt` / `toggleOpen` 等逻辑，能复用就不新增 localStorage 键。
2. **“不能每次都弹”≠“永远不弹”**：弹窗类需求默认是“每条内容每人一次”，处理成“展示即已读”；只有用户明确说“以后都别弹”才做永久关闭。
3. **自动展示必须同时落已读**：不能只依赖用户点 × 才写状态；否则不点 × 的人每次刷新都中招。
4. **上线前必测“同一 profile 刷新两次”**：第一次应弹，第二次不应弹；不是只看首次截图。
5. **用户连续纠正时别自己改需求语义**：先复述确认“你要的是每条公告一次、更新后再弹，对吧”，再动手。