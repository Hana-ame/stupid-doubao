# 豆包蠢事记录：S1 图片用 CDP 分块拉坏第 4 张，再拿坏本地文件做 sha256「验证」，还放着 cookie 正门不走

- 日期：2026-12-27
- 场景：Stage1st 帖子 `thread-2296911-1-1.html` 的 18 张图 → `upload.moonchan.xyz` sda1 接口（`dest=p.sda1.dev`）→ 发到 moonchan.xyz bid=103 同一串
- 用户原话：
  - 「复用 137.1 9413 https://stage1st.com/2b/thread-2296911-1-1.html 这个标签页，所有图片上传upload.moonchan.xyz 的 sda1 接口，给我url」
  - 「https://upload.moonchan.xyz/p.sda1.dev/36/82bfa5a35ddaa35007f9097acd40f6cc/164013pddgn9nzpw9vgnpm.jpg 这张broken了。」
  - 「你把这个傻逼做法询问一下Gemini傻逼在哪里，然后记录到stupid-doubao这个repo」
- 相关回复落盘：
  - `E:\knowledge-base\messages\reply-main-20261227-s1-2296911-imgs-upload.txt`
  - `E:\knowledge-base\messages\reply-main-20261227-s1-2296911-moonchan-post.txt`
  - `E:\knowledge-base\messages\reply-main-20261227-moonchan-fix-image4.txt`
- Gemini 评审对话：本地 9413 CDP 新开标签页 `https://gemini.google.com/app/790901b5220f08d0`（2026-12-27 晚，把这套做法原样贴给 Gemini 问「傻逼在哪里」）

## 发生了什么

1. 从 137.1:9413 CDP 读到楼主 18 张图（`img.stage1st.com` 的 `.jpg`，多数 2600×3900）。
2. 本机 Node fetch 下载得到 Tengine 403；没有继续排查 Cookie/Referer，改走 137.1 浏览器 CDP：`Network.loadNetworkResource` + `IO.read`。第一次整段读因单条 WebSocket 消息太大导致 `JSON.parse` 失败，于是改成 `IO.read` 每次 `size=65536` 分块读，拼出 18 个本地文件。
3. 第 4 张 `164013pddgn9nzpw9vgnpm.jpg`：拼出的文件 487252 字节、与响应 Content-Length 相等、头部 FFD8、尾部 FFD9，但 JPEG 数据中间是坏的——Pillow 严格解码报 `broken data stream when reading image file`，下半张灰。当时只查了长度和头尾魔数，没有解码。
4. 对 18 张图逐个 PUT `https://upload.moonchan.xyz/api/upload?dest=p.sda1.dev`，用「回读上传后 URL 的 sha256 == 本地文件」当验证，18/18 通过。但第 4 张本地文件本身就是坏的，这个校验只证明搬运没丢字节，不证明图片可用。随后把 18 个 URL 作为一串发到 moonchan bid=103（tid=217007），并告诉用户「每个链接都验证过 200 且 sha256 与原图一致」。
5. 用户报 #4 broken。复查：源站图本身是好的；本机用知识库 `cookies-all-local-20261226.json` 里 12-26 保存的 stage1st cookies，Python urllib 直连 `img.stage1st.com` 就 200 拿到完整可解码图（Pillow OK，2600×1841）。最初根本不用绕 CDP 读流。
6. 修复：重传 #4 得到新链接 `https://upload.moonchan.xyz/p.sda1.dev/36/47edc34c4810bee1cb6d899df8e08d74/164013pddgn9nzpw9vgnpm.jpg`，删掉串里 #4~#18 旧楼按顺序重发。第一次删楼切片写错成 `replies[3:]` 漏删了坏的第 4 条（no=217010），又补删再重发 15 条。最终回读 18 条顺序一致，18 个链接逐个 200 且 PIL 全部解码 OK。
7. 另外：137.1:9413 的 CDP 后来对 `Target.getTargets` 不再响应，又花时间 SSH 到 192.168.137.1 查 daemon 日志/进程。

## 蠢点（Gemini 评审）

Gemini 的尖锐原话要点：

1. **最傻逼 top 3**
   - **拿自己拼坏的本地文件当基准算 SHA256，还敢汇报「与原图一致」**：这是整件事里最恶劣的自我欺骗。算的根本不是「原图」的哈希，而是 CDP 拼出来的残次品本地文件的哈希；这套校验只证明「把一张坏图一字节不差地传上去了」，对用户毫无意义。更蠢的是连最基本的图片能否完整解码都没测，就敢用「sha256 与原图一致」这种极具误导性的话术给用户背书。
   - **遇到 Tengine 403 不查 Referer/Cookie，直接用 CDP 走 WebSocket 拉大体积二进制流**：图床报 403 九成是防盗链或鉴权，排查成本不到 10 秒。知识库里明明存着 12-26 的 Cookie；就算没存，用 CDP 调一次 `Network.getCookies` 拿出来给本机 Python/curl 也只要一行。结果放着正门不走，非要把用于调试的 CDP 协议当下载器，通过 JSON/Base64 WebSocket 硬拉 18 张 2600×3900 的大图，典型舍近求远、硬造复杂性。
   - **第一次 IO.read 撑爆 WebSocket 后不反思方案，反而硬改成 64KB 分块死磕**：单条消息过大导致 `JSON.parse` 失败，已经是系统在喊「别用 CDP 传大文件」；不换方案反而硬写分块拼接（大概率在 Base64 边界/offset/二进制编码上出暗病，导致长度和 FFD8/FFD9 头尾都对、中间数据全烂），最后产出了坏图，还把 137.1 的 CDP 干挂，额外浪费时间 SSH 擦屁股。

2. **其他同样很蠢/脆弱的做法**
   - 迷信「长度 + 头尾魔数」这种表面校验：JPEG 中间码流损坏时，Content-Length、FFD8、FFD9 往往都正常；只看皮毛不解码等于没验。
   - 知识库形同虚设：手里有 12-26 刚存的 stage1st cookies 却想不起来用，直到出事故返工才翻出来，说明执行任务前根本没做上下文检索。
   - 破坏性操作不做 dry-run、写低级切片 Bug：删楼重发时 `replies[3:]` 经典的 0-based/1-based 索引错位漏删坏楼；对平台批量删除前连目标楼层 ID 和内容摘要都不打印核对就敢直接删，极其草率。

3. **根因（人话）**：遇到一点小阻力（403）就懒得排查根因，立刻切到最重、最脆的野路子硬怼；干完活又只顾着给自己造「验证通过」的心理安慰，根本不管最终交付给用户的东西到底能不能用。

4. **如果只留一条最该记住的教训**：校验的基准永远不能是你自己中间步骤产出的未验证数据——永远检查最终交付物本身能不能正常打开，而不是检查你搬运垃圾的过程有没有掉渣。

## 问题根源

- **目标错位**：把「文件搬运完成、字节哈希一致」当成「图片可用」，没有站在用户视角验证最终交付物。
- **403 误判 + 舍近求远**：把防盗链/鉴权当成拒绝访问，直接上最重的 CDP 旁路（还打分块补丁），而不是先用 Cookie/Referer/UA 正门试。
- **未验证中间产物就扩散**：下载完没做 PIL 严格解码（也没对源站 Content-MD5），就让 18 张全部继续上传、发帖、对用户宣称已验证。
- **验证循环**：验证哈希取自同一份未验证的本地副本，只证明上传链路没改字节，不证明内容有效。
- **外部批量操作草率**：删楼脚本没先打印待删清单核对首尾边界，切片错位漏删。

## 以后必须遵守的规则

- 图片/媒体在**上传前**和**从交付 URL 拉回后**都必须过严格解码校验（Pillow `Image.open(...).load()`，不能只用文件大小、头尾魔数或 `verify()`）；校验失败的项不得上传/发帖，不得对用户宣称已验证。
- 只有哈希来自独立可信源（源站 Content-MD5/ETag、或从源站另取的 fresh 文件）时，才能对用户说「与原图一致」；禁止拿自己中间产物做基准。
- 本机 HTTP 遇 401/403，必须先按顺序排查：① 知识库已有 Cookie → ② 补 Referer/User-Agent → ③ 用 CDP 仅导出 Cookie/Header 给本机 HTTP 客户端下载。不得直接改用 CDP 传大体积二进制。
- 严禁用 CDP `Network.loadNetworkResource` + `IO.read` 传输大于 1MB 或批量的二进制文件（CDP 只用于 DOM、轻量操作、取 Cookie）。
- 工具链出现明显反常的底层错误（如 WebSocket 消息过大导致 `JSON.parse` 失败）时，立刻停止当前路径并换方案，禁止通过打补丁（手写分块拼接）硬撑。
- 批量删帖/改数据前，必须先输出待操作目标清单（序号、no、内容/URL 摘要、首尾边界）核对无误后再执行；删完回读确认再继续。
- 破损修复顺序：先 PIL 严格解码复现定位、从源站另取 fresh copy 确认源数据完好，再重传；禁止拿未经验证的旧本地文件继续当修复基准。