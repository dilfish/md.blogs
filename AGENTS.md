# AGENTS.md

本仓库是博客的 markdown 源（只放文章）。站点构建和发布都在 deb 机器上，路径 `/root/blog.871116.xyz`。

## 硬性要求

- 新增文章、修改文章标题或删除文章后，**必须同步更新** deb 上的 `static/llms.txt`（即线上 `https://blog.871116.xyz/llms.txt`）
  - `## Posts` 列表按日期倒序，格式固定：`- [标题](https://blog.871116.xyz/posts/<slug>/): YYYY-MM-DD`
  - 新文章插到列表最上面；改标题要改对应行的文字；删文章要删掉对应行
  - slug 就是文件名去掉 `.md`（例如 `hello-2027.md` → `/posts/hello-2027/`）
- 不要删除站点 `config.toml` 顶部的 `ignoreFiles` 行，它把 `README.md` / `AGENTS.md` 排除在 Hugo 内容之外
- 顶层配置（如 `ignoreFiles`）必须写在所有 `[...]` 表头之前，写在 `[params]` 后面会失效
- 文章 front matter 固定 `title` / `date` / `draft` 三项
- 文章的 `date` 必须使用创建或发布时的当前正常时间，不得为了排序、测试或其他原因填写未来时间。Hugo 默认不会生成日期晚于当前时间的文章；新增文章后应先检查日期，再执行构建。

## 发布流程

```sh
# 本地
git add ... && git commit -m "..." && git push origin main

# deb
cd /root/blog.871116.xyz/content/posts && git pull --ff-only
cd /root/blog.871116.xyz && hugo -D
cd public && git add -A && git commit -m "..." && git push origin main
```

`-D` 会连 draft 一起构建，机器上现有的 `public/posts/curl-x-head-issue` 就是 draft 构建出来的，保持这个习惯。

## 目录说明

- 本仓库：文章源，clone 在 deb 的 `content/posts`
- `/root/blog.871116.xyz/public`：构建产物，自身也是 git 仓库（remote 是 `dilfish/blogs`），nginx 直接以它为 root
