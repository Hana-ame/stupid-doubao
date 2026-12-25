# 有现成 knowledge-base 仓库，却把工具推到多出来的 knowledge-base-tools

- 时间：2026-12-26 00:20–00:25（CST）
- 场景：用户先给 Git 口径“知识 branch 不要提交到 gh。http 和索引工具相关可以提交到 gh。”；我需把 v4 的 HTTP/索引工具发布到 GitHub。
- 错误经过：
  1. 我用 `gh repo list Hana-ame` 查仓库，列表里同时有 `Hana-ame/knowledge-base`（2026-09-27 已有的老 repo）和 `Hana-ame/knowledge-base-tools`。
  2. 我没有确认用户指的是哪个 repo，只看 `knowledge-base-tools` 的 description 是“本地知识库的校验工具链与维护规则（不含知识内容）”，就自行认定它是工具仓库。
  3. 我把 v4 工具提交并 push 到了 `Hana-ame/knowledge-base-tools` 的 `main`：commit `0642f47`（9 files, 2,232 insertions）。用户随即怒斥：“有 knowledge-base 这个 repo 为什么还上另一个”。
- 多出来的 `knowledge-base-tools` 是什么时候、谁弄的（用户要求核对）：
  - `gh api repos/Hana-ame/knowledge-base-tools`：`created_at = 2026-12-16T06:43:10Z`，即 **2026-12-16 14:43:10 CST**；owner=`Hana-ame`，public，default_branch=`main`。
  - 它的 3 个历史 commit 都是 2026-12-16 14:45–14:52 CST，author=`Hana-ame <luminovoez@gmail.com>`：`3d31931`（知识库校验工具链与维护规则（不含知识内容））、`95961a5`（移除 `__pycache__` 加 `.gitignore`）、`7a18858`（新增 ARCHITECTURE.md）。
  - 结论：这个 repo 是 2026-12-16 由 `Hana-ame` 账号创建的，早于本次会话约 10 天；不是 2026-12-26 这轮创建的。GitHub API 只能给出账号/邮箱与时间，无法判断当时是网页手动还是某个 agent 建的。
  - 我这轮只对它做了：push `0642f47`，随后用 `git reset --hard 7a18858` + `git push --force-with-lease origin main` 撤回，`pushed_at` 因此变成 `2026-12-25T16:23:50Z`（= 2026-12-26 00:23:50 CST）。
- 蠢在哪：
  1. `gh repo list` 结果里明明有 `Hana-ame/knowledge-base`，却因为另一个 repo 的描述更像“工具仓”就擅自选了它，没有先问一句目标 repo。
  2. 直接往既有公共仓库的 `main` 推，没有先开分支，也没有先核对远端文件树。
  3. 旧 `.gitignore` 含 `tools/` 与 `*.md`，第一次提交只进了 3 个文件；为补 5 个 Python 工具还得 `--amend` + 强制更新分支，说明没做提交后核对。
  4. 对“多出来的 repo”的来历没有先查清楚，误以为是当前该用的目标。
- 已做的纠正：
  - `knowledge-base-tools`：`main` 强制回退到 `7a18858`，核对远端 `v4/` 不存在（404）。
  - 正确目标 `Hana-ame/knowledge-base`：新建分支 `v4-tools`，commit `8221d80`（9 files, 2,230 insertions；`v4/tools/{kb.py,kb_http.py,build_packs.py,distill_core.py,redteam_audit.py}`、`v4/schema/kb.yaml`、`v4/kb_http.example.json`、`v4/README.md`、`.gitignore` 例外）；`main` 保持 `21fcc31`（旧 v1 Go server）不动。
  - 核对远端 `v4-tools` 树只有 `v4/...` 工具文件，无 `kb/` 或 `journal/` 知识正文。
  - staging 知识分支 `knowledge-local` 仍本地、无 remote、`.git/hooks/pre-push` 拦截；staging 的 `AGENTS.md`/`README.md` 与 journal `k_95ddcae2e6` 已更正并记录回退。
- 以后必须遵守的规则：
  1. 推 GitHub 前先看 `gh repo list Hana-ame` 全量匹配结果；用户已有同名/明显对应的 repo（如 `knowledge-base`）时，优先确认并使用它，**不得按 description 自行挑另一个 repo**；若真要新建/另推，先问用户。
  2. 不改既有 repo 的 `main`：先建独立分支（工具分支如 `v4-tools`）推送，保住旧 `main`。
  3. push 后必须核对远端 commit 与文件树：所有预期文件在、且 `kb/`、`journal/` 知识正文和语料 SQLite 不在。
  4. 注意目标仓库 `.gitignore`：旧规则可能把 `tools/`、`*.md` 忽略，需要写显式例外并核对 `git show --stat`。
  5. 知识分支只留本地（`knowledge-local`，pre-push 拦截）；工具推送工作副本放 `.kb-rewrite-workspace/knowledge-base-publish`。
  6. 发现自己推错仓库：立即把自己的 commit 从错误远端回退/撤回，并核对远端恢复原 SHA，再向用户如实报告。