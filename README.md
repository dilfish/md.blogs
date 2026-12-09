# md.blogs

博客文章的 markdown 源仓库，只放文章，构建和发布不在这里。

- 每篇文章是仓库根目录下的一个 `.md` 文件，front matter 包含 `title`、`date`、`draft`
- Hugo 站点在 deb 机器上：`/root/blog.871116.xyz`
- 部署流程：本地 push 本仓库 → deb 上 `git pull` → `hugo -D` → `public/` 仓库 commit 并 push

注意：站点把这个仓库 clone 到 `content/posts`，所以根目录的 `README.md` 也会被 Hugo 当成一篇文章。站点 `config.toml` 里用 `ignoreFiles` 把它排除了，不要删掉那一行。
