# stupid-doubao

> 记录 Doubao（豆包）做过的蠢事，留作反面教材。

## 附：不 clone 直接用 GitHub Contents API 上传新文件（不替换）

端点：`PUT /repos/{owner}/{repo}/contents/{path}`（对应 `gh api -X PUT`）。

**「不替换」的原理**：创建文件时请求体只带 `message`、`content`（base64 编码）、可选 `branch`，**不带 `sha`**。GitHub 规定修改已有文件必须提供当前 blob 的 `sha`；若目标文件已存在而请求未带 `sha`，接口直接返回 `422 Invalid request. "sha" wasn't supplied.`，因此天然不会覆盖。只有更新已有文件时才先 `GET` 取 `sha`，再带 `sha` PUT。

最小流程：

1. 可选预检（给人看，防覆盖仍以 PUT 不带 `sha` 为准，避免 TOCTOU）：
   `gh api repos/OWNER/REPO/contents/PATH >/dev/null 2>&1 && echo EXISTS || echo OK_TO_CREATE`（404 即不存在）。
2. 直接上传（推荐用 `--input -` 传 JSON，避开命令行长度、转义和 base64 换行问题）：

```bash
python -c "import base64,json;print(json.dumps({'message':'add <desc>','content':base64.b64encode(open(r'<local-file>','rb').read()).decode(),'branch':'main'}))" \
  | gh api -X PUT repos/OWNER/REPO/contents/PATH --input -
```

3. 核验：`gh api repos/OWNER/REPO/contents/PATH --jq '.sha, .size'` 与 `gh api repos/OWNER/REPO/commits/main --jq '.sha, .commit.message'`。

要点与坑：

- `path` 不带前导 `/`；省略 `branch` 时写入默认分支。
- base64 必须单行无换行（GNU `base64 -w0`，或 Python `base64.b64encode` 天然无换行）。
- 成功时新建返回 `201 Created`、更新返回 `200 OK`；已存在且未带 `sha` 返回 `422`。
- token 需 `contents:write`（`repo` scope）；OAuth token 缺少 `workflow` scope 时无法写 `.github/workflows/*`，需改用 SSH push。
- 一次 PUT 产生一个 commit；多文件要合为一个 commit 需走 Git Data API（create blob → create tree → create commit → update ref），仍须先检查目标是否已存在以保证不替换。
- Contents API 单文件上限 100 MB（大文件走 Git Data API / LFS）；受保护分支会拒绝直推。
- 全程不 clone、不占工作区、不留本地副本。
