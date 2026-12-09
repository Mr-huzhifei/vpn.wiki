# 发布 Wiki 页面

`push-wiki.sh` 把仓库中的 `docs/wiki/*.md` 同步到 GitHub Wiki 仓库。它只发布 Markdown 页面；图片等非 Markdown 文件不在此脚本管理范围。

## 前置条件

1. 目标仓库的 GitHub Wiki 已初始化。若还没有页面，先在浏览器打开 <https://github.com/Mr-huzhifei/vpn/wiki/_new> 并创建一页。
2. GitHub CLI 已登录（`gh auth login`），或准备一个对该仓库 Wiki 有写入权限的 token。
3. 本机安装 Git。

Token 获取顺序：`GITHUB_TOKEN` 环境变量、`GITHUB_TOKEN_FILE` 指定文件、`$HOME/.github_token`、最后尝试 `gh auth token`。脚本将 token 放在权限为 `600` 的临时文件中，通过临时 Git credential helper 提供，不把它写进远端 URL、Git 配置或命令行参数。

## 先做安全预览

在仓库根目录运行：

```sh
sh docs/wiki/push-wiki.sh --dry-run
```

预览会 clone Wiki、把源目录页面暂存到临时工作区并显示变更摘要，不会 commit 或 push。

自定义仓库或源目录：

```sh
sh docs/wiki/push-wiki.sh owner/repo --dry-run
WIKI_SOURCE_DIR=/path/to/wiki-pages sh docs/wiki/push-wiki.sh --dry-run
```

## 发布

确认 dry-run 内容后：

```sh
sh docs/wiki/push-wiki.sh
```

默认只新增和更新与源文件同名的页面，不删除 Wiki 中其他页面。只有明确希望清理源目录已删除的页面时，才使用：

```sh
sh docs/wiki/push-wiki.sh --prune
```

`--prune` 会删除 Wiki 中源目录不存在的 Markdown 页面，但会保留 `_Sidebar.md` 和 `_Footer.md`。每次发布前都建议先执行 `--dry-run`。

## 常见失败

- **Wiki repository does not exist / cannot access**：确认 Wiki 已初始化，且 token 对仓库具有 Wiki 写权限；部分仓库需要先在网页创建第一篇页面。
- **No Markdown Wiki pages found**：确认 `docs/wiki/` 下至少有一个 `.md` 文件，或正确设置 `WIKI_SOURCE_DIR`。
- **branch not found**：脚本默认推送 clone 后检出的 Wiki 分支；无法自动识别时设置 `WIKI_BRANCH`。
- **没有变化**：源页面与 Wiki 内容一致，脚本会正常退出且不产生空提交。
