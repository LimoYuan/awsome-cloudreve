# wiki 目录说明

这里存放 CR4MTS 的中文产品使用文档，是仓库根目录下的 wiki 源文件。

- `Home.md` 是首页，其余 `NN-*.md` 是分章节页面；`_Sidebar.md` 是 GitHub Wiki 侧边栏。
- 前端构建脚本 `web/scripts/build-wiki.mjs` 会把这里的 Markdown 转成静态 HTML，输出到 `web/public/wiki/`，再由 Vite 复制到 `web/dist/wiki/` 并最终随前端一起嵌入 `mts` 二进制。
- 控制台左侧「使用文档」/ 命令面板会打开 `.../wiki/index.html`，无需额外 Web 服务。
- 本地预览静态页面：在 `web/` 运行 `npm run wiki:build`，或执行 `npm run build` / `npm run dev` 自动生成。

## 同步到 GitHub Wiki

GitHub Wiki 是仓库的独立仓库（`<owner>/<repo>.wiki.git`），需要先在 GitHub 仓库的 **Settings → Features** 中启用 **Wikis**，然后把本目录的 Markdown 文件推送到 wiki 仓库。主仓库的提交和推送不会自动同步到独立的 Wiki 仓库；仓库内只保存源文件和 `_Sidebar.md`，同步需要仓库管理员按下面的步骤手动执行。

手动同步示例（在拥有仓库写权限的环境中执行）：

```bash
# 1) 在 GitHub 仓库页面启用 Wikis 后，克隆 wiki 仓库
git clone https://github.com/<owner>/<repo>.wiki.git
cd <repo>.wiki

# 2) 复制 wiki 源文件（排除本说明文件）
cp ../cloudreve-mts/wiki/Home.md .
cp ../cloudreve-mts/wiki/_Sidebar.md .
cp ../cloudreve-mts/wiki/[0-9][0-9]-*.md .

# 3) 提交并推送（由仓库管理员自行执行）
git add .
git commit -m "docs: add Chinese user wiki"
git push
```

GitHub Wiki 的页面标题由文件名决定，页面之间的 `.md` 相对链接在 GitHub 仓库和 Wiki 中均可阅读。静态页面中的内部链接会在构建时自动改写为 `*.html`。
