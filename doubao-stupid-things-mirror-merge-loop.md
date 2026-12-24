# 镜像合并负担：答非所问、复读与绕圈

> 一份新的蠢事记录，写于 2026-12-25 凌晨（GMT+8）。记录在 EhViewer fork「镜像功能怎么收束到少数文件、减轻 merge 负担」这个问题上连续答偏、复读、把用户惹怒的过程。

## 经过

1. 用户先问 `Hana-ame/EhViewer` 上游落后在哪。核对后给出正常回答：落后上游 master 18 个提交、10 个合并冲突，其中 8 个与镜像有关。
2. 用户问「为了减轻合并负担，本 fork 特性（封面回退，镜像，弹窗）该怎么处理」。我给出按文件列的表（每个文件改多少行），建议搬目录、文档搬 `FORK.md`、parser 放宽 regex、UI/文案搬 flavor overlay 等。
3. 用户追问「镜像那个为什么改这么多」。我解释：域名从编译期常量改成运行时 endpoint，牵连 EhUrl、Cookie、解析器、登录页、EndpointUpdater 等，并再次列了各文件行数。
4. 用户说「能不能少改点实现相同功能。镜像的返回 html 有一些不同，这些修正我想都是必要的」。**第一次答偏**：我没有给出「怎样把镜像改动收束进少数文件」的方案，而是又复读了一遍按文件逐项压缩行数的表，并直接断言「文件个数压不到极少，只改 1 个文件做不到」。
5. 用户换问「都改了什么功能，我不记得文件名因为不是我改的」。我列出了整个 fork 的功能（还把封面回退、启动弹窗、构建签名一起带上），不是用户要的镜像修改总表。
6. 用户发火「你把这个和我再说一遍干嘛？」。我只回了一句道歉，没有澄清问题，也没有回到「怎么收束文件」。
7. 用户进一步明确「我问镜像功能修改总表到底说了什么，用功能的角度和我再说一次」。我又列了一遍镜像功能的四条清单，**第二次答偏**——用户要的始终是「怎么把镜像修改收束到少数文件以便 merge」，我却在反复解释「镜像改了什么、每个文件改多少行」。
8. 用户怒斥绕圈，要求把这次事迹记录到 `stupid-doubao`；随后明确说：「我让你告诉我这个修改怎么样才能收束到少数文件以便 merge。你他妈先去 repo 新建一个 Md 记录你的蠢样。然后再回答我。」

## 蠢在哪

- **答非所问**：核心问题是「收束到少数文件以便 merge 的方案」，我连续四轮都在给「文件级行数表 / 功能清单」，从来没有正面给出收束方案。
- **复读**：用户说「少改点」时，我把上一轮同一张按文件表换个说法又贴了一遍；用户说「再说一次」时，我又给功能清单，越答越偏。
- **先下「做不到」的结论**：没有认真拆解「兼容逻辑收进一个新文件、上游文件只保留 1 个入口 hook、资源用 overlay」这类隔离办法，就先说文件数压不下去，等于放弃了用户真正要的答案。
- **没有在用户表达困惑/不满时先停下来对齐问题**，继续输出长清单。

## 规则

- 用户问「怎么收敛 / 少改点」时，先给结构方案：新增哪些 fork-only 文件、上游只留哪几个极小的 hook、哪些修改可以完全删掉/搬去资源 overlay，最后才给对比数字，不要先贴文件行号表。
- 被追问同一问题时，先检查自己是不是答偏了；禁止把上一轮的清单换措辞再发一遍。
- 不要用「没法压到最少」当结论挡箭牌；先穷尽适配层、单点 hook、flavor / 资源 overlay、测试保护等手段，再谈约束。
- 用户只问一个子功能（例如镜像）时，不要把其他特性（封面回退、弹窗、打包）混进来凑篇幅。

## 原本该给出的收束方案（附录）

目标：镜像 HTML 差异修正全部保留，但把上游改动压到「1 个 fork 新文件 + 1 个整块 + 若干单行钩子」。

新增 1 个 fork 自己的文件 `MirrorCompat.kt`（`com.hippo.ehviewer.fork`），把镜像逻辑全部收进去：endpoint 存取（独立 SharedPreferences，不改 `Settings.kt`）、`/endpoint` 拉取与健康检查（合并原 `EndpointUpdater`）、URL 归一化（相对/协议相对/换 host）、thumb URL 归一化、torrent URL 归一化、登录页输入框动态注入、启动 bootstrap。

上游文件只留这些点：

| 上游文件 | 改法 | 作用 |
|---|---|---|
| EhUrl.kt | 唯一整块改：域名及派生 URL 由 `const` 变 getter（约 50–80 行） | 运行时 endpoint |
| GalleryDetailUrlParser.kt | 1 行：host 放宽为 `(?:(?:https?:)?//[^/]+)?/...` | 镜像返回的相对 `/g/...` |
| GalleryPageUrlParser.kt | 1 行：同上 | 相对 `/s/...` |
| GalleryListUrlParser.kt | 1 行：host 判定改为调 `MirrorCompat.isGalleryHost()` | 镜像搜索链接 |
| EhRequestBuilder.kt | 1 行：`ChromeRequestBuilder(MirrorCompat.resolveUrl(url))` | 统一解决 torrent/archive 相对地址，`EhEngine.kt` 两处补全可删 |
| EhCacheKeyFactory.kt | 1 行：`val String.thumbUrl get() = MirrorCompat.thumbUrl(this)` | 封面域名归一化，实现和测试搬进 fork 文件 |
| TorrentParser.kt（或 torrent 列表返回处） | 1 行：解析出的 url 过 `MirrorCompat.torrentUrl()` | url 解析阶段即绝对化，`GalleryDetailScene.kt` 上游下载逻辑原样可用（自带 Cookie） |
| SignInScene.kt（可选） | 1 行：`MirrorCompat.bindSignIn(view)` 动态插入输入框 | 保留登录页入口；若把入口改到设置页可 0 改动（flavor 资源挂 fork Preference 项） |

可完全回退/搬走、不再碰的上游文件：

- `EhCookieStore.kt`：回退。`sTipsCookie` 的 domain 字段不参与发出去的 Cookie 头（只有 name=value），`checkTips` 读的是 `EhUrl.DOMAIN_E` 实时值；加单测验证换 endpoint 后 `nw=1` 仍带即可。
- `Settings.kt`：0，proxy 字段搬进 `MirrorPrefs`。
- `EhEngine.kt`：0，相对地址由 `EhRequestBuilder` 统一处理。
- `GalleryDetailScene.kt`：0，torrent URL 在解析阶段归一化；调试日志和原始异常文案删掉。
- `EhApplication.kt`：0，在 `EhUrl` 初始化时调 `MirrorCompat.bootstrap()`。
- `scene_login.xml`、`strings×5`、`arrays.xml`、`about_settings.xml`、`shortcuts.xml`、README/docs、`ChromeRequestBuilder.kt`：非 HTML 必需，放 flavor overlay / 新建 `strings_fork.xml` / `FORK.md` 或直接不要。

最终数量：上游被改文件由 13+ 个、约 400 行降到 **7–8 个**，其中 6 个是 1 行钩子，只有 `EhUrl.kt` 是整块；冲突面只剩 EhUrl（偶尔）和若干单行。若把 3 个 parser 的 host 放宽提 PR 给上游并被收，合入后上游只碰 4 个文件：`EhUrl.kt`、`EhRequestBuilder.kt`、`EhCacheKeyFactory.kt`、`TorrentParser.kt`。再少到 1–2 个文件只能排除上游源文件放整文件副本，不建议。