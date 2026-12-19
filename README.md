# YourMutualFriend 博客

站点地址：[https://itisbean.github.io](https://itisbean.github.io)

本仓库是个人博客 [YourMutualFriend](https://itisbean.github.io) 的源码与发布仓库。

**先记住两个分支：**

- **`hexo`：源码分支。** Markdown 文章、`_config.yml`、主题和依赖都在这里。写博客、本地预览、提交源码，都在 `hexo` 上完成。
- **`master`：发布分支，也是仓库默认分支。** 这里只有 Hexo 生成后的静态 HTML/CSS/JS。GitHub Pages 从 `master` 对外发布。执行 `hexo deploy` 时，`hexo-deployer-git` 会清空部署目录、拷贝 `public/`，再 **force push** 到 `master`，因此 `master` 上的手工改动会在下次部署时被覆盖。

本 README 放在 `hexo` 分支，这样下次部署不会把它冲掉。

---

## 1. 项目结构与技术栈

### 技术栈

| 项目 | 说明 |
| --- | --- |
| 博客框架 | [Hexo](https://hexo.io/) **5.4.0** |
| 主题 | [NexT](https://theme-next.js.org/) **7.7.1**，配色方案 `Mist` |
| 文章格式 | Markdown，存放在 `source/_posts/` |
| 运行环境 | Node.js + npm + Git |
| 托管 | GitHub Pages（用户站点 `itisbean.github.io`） |
| 发布方式 | 本地执行 `hexo deploy`，把生成结果推到 `master` |
| 自定义域名 | 无 `CNAME`，使用默认地址 `https://itisbean.github.io` |
| CI / GitHub Actions | 无。推送到 `hexo` **不会**自动上线 |

站点语言配置为 `zh-HK`，永久链接格式为 `:year/:month/:day/:title/`。

### 分支分工：`hexo` 与 `master`

这两个分支职责完全分开：

| | `hexo`（源码） | `master`（发布） |
| --- | --- | --- |
| 里面有什么 | `_config.yml`、`package.json`、`source/_posts/*.md`、`themes/` | `index.html`、按日期排列的文章 HTML、`css/`、`js/` |
| 日常做什么 | 写文章、改配置、`hexo server` 预览、`git push origin hexo` | 一般只读。由 `hexo deploy` 自动更新 |
| 谁写入 | 你自己 `git commit` / `git push` | `hexo deploy` 强制推送生成结果 |
| 最近更新 | 2025-02-04（源码提交） | 2025-01-27（`Site updated: ...`） |

`_config.yml` 中的部署配置是：

```yaml
deploy:
  type: git
  repo: git@github.com:itisbean/itisbean.github.io.git
  branch: master
```

因此发布链路是：

```text
hexo 分支的 Markdown
        │  hexo generate
        ▼
本地 public/ 静态文件
        │  hexo deploy  （force push）
        ▼
master 分支的 HTML
        │  GitHub Pages
        ▼
https://itisbean.github.io
```

其他分支：

| 分支 | 角色 | 现状 |
| --- | --- | --- |
| `gh-pages` | 早期 Jekyll 站点（`beautiful-jekyll-theme`） | 2020-08 之后未再更新，可忽略 |
| `hexo-html-bk` | 早期静态页备份 | 停在 2020-04，可忽略 |

默认 `git clone` 会检出 `master`。这个分支没有 `_config.yml`、没有 Markdown 源文件，也没有 `package.json`，不能直接用来写博客。本地请始终切到 `hexo`。

### `hexo` 分支目录

```text
.
├── _config.yml          # 站点配置、主题、部署目标
├── package.json         # Hexo 5.4.0 及插件依赖
├── package-lock.json
├── deploy.sh            # hexo clean && hexo generate && hexo deploy
├── scaffolds/           # hexo new 使用的文章模板
│   ├── post.md
│   ├── page.md
│   └── draft.md
├── source/
│   ├── _posts/          # 博客文章（Markdown）
│   ├── categories/      # 分类页
│   └── tags/            # 标签页
└── themes/
    ├── next/            # 当前使用的 NexT 主题（已放入仓库）
    ├── landscape/       # Hexo 默认主题，当前未启用
    └── hugo-theme-stack # 残留的 gitlink，当前未启用
```

### Submodule

仓库**没有** `.gitmodules` 文件。`themes/next` 和 `themes/landscape` 是直接提交进仓库的普通目录，克隆后即可使用。

`themes/hugo-theme-stack` 是一个未完成的 gitlink（记录了外部提交，但没有 submodule 配置）。当前 `_config.yml` 里 `theme: next`，写作和发布都不需要初始化它。

### 当前文章

源码在 `source/_posts/`：

- 已上线：`Swap.md`、`Mysql_buffer_size.md`、`Goquery_521.md`、`Mysql_shutdown.md`、`Mysql_working-problem.md`、`Git_hook.md`、`Gcp_proxy.md`、`Life-in-uk.md`、`Life-in-uk-2.md`
- 已写在源码分支、尚未部署到 `master`：`Life-in-uk-2024.md`（标题为空，正文几乎为空）

---

## 2. 本地拉取与环境准备

### 需要安装

- Git
- Node.js 与 npm

Hexo 5.4 官方文档建议 Node.js 10.13 至 12 以下。实际在 Node.js 22 上，`npm ci`、`npx hexo generate`、`npx hexo server` 已能完成本地生成和预览。若安装或生成报错，可改用 Node.js 16 / 18 LTS 再试。

可选：全局安装命令行工具 `npm install -g hexo-cli`。不装也可以，进入项目后用 `npx hexo <命令>` 或 `npm run <script>`。

### 克隆并切换到源码分支

如果本地已经有仓库（例如 `~/Project/itisbean.github.io`），直接进入目录并切到源码分支：

```bash
cd ~/Project/itisbean.github.io
git fetch origin
git checkout hexo
git pull origin hexo
```

如果还没有克隆，推荐直接克隆 `hexo` 分支：

```bash
git clone -b hexo https://github.com/itisbean/itisbean.github.io.git
cd itisbean.github.io
```

如果已经按默认方式克隆了仓库，再切换分支：

```bash
git clone https://github.com/itisbean/itisbean.github.io.git
cd itisbean.github.io
git checkout hexo
```

确认当前分支和关键文件：

```bash
git branch --show-current    # 应输出 hexo
ls _config.yml package.json source/_posts
```

### 安装依赖

在仓库根目录（`hexo` 分支）执行：

```bash
npm ci
```

没有 lock 文件或 `npm ci` 失败时，改用：

```bash
npm install
```

安装完成后可检查版本：

```bash
npx hexo version
```

应看到 `hexo: 5.4.0`。

---

## 3. 新建文章与本地预览

### 新建文章

仍在 `hexo` 分支、仓库根目录执行：

```bash
npx hexo new post "文章标题"
```

也可以：

```bash
npm run clean    # 可选，清理缓存
npx hexo new "文章标题"
```

Hexo 会按 `_config.yml` 中的 `new_post_name: :title.md`，在 **`source/_posts/`** 下创建 `文章标题.md`。

也可以直接新建 Markdown 文件，例如 `source/_posts/my-new-post.md`。

### Front-matter 示例

现有文章使用如下头部。`<!-- more -->` 之前的内容会作为首页摘要：

```markdown
---
title: 文章标题
date: 2026-12-19 15:00:00
tags:
  - Linux
  - 笔记
categories:
  - Coding
---

这里写首页摘要。

<!-- more -->

这里写正文。支持 Markdown、代码块，以及 NexT 主题标签。
```

说明：

- `title`：页面标题
- `date`：发布时间，格式 `YYYY-MM-DD HH:mm:ss`
- `tags` / `categories`：可留空；现有分类主要是 `Coding` 和 `Journal`
- 文件名会进入网址。例如 `Life-in-uk.md` 对应 `/2025/01/21/Life-in-uk/`
- 当前 `post_asset_folder: false`，文章图片需要自行放到可访问的路径，或使用图床链接。主题自带的头像、图标在 `themes/next/source/images/`

草稿可以用：

```bash
npx hexo new draft "草稿标题"
```

草稿在 `source/_drafts/`。默认 `render_drafts: false`，预览草稿需要：

```bash
npx hexo server --draft
```

或：

```bash
npx hexo publish draft "草稿标题"
```

### 本地预览

```bash
npx hexo server
```

或：

```bash
npm run server
```

浏览器打开 [http://localhost:4000](http://localhost:4000)。修改 Markdown 后刷新即可看到更新。停止服务：终端里按 `Ctrl+C`。

只生成静态文件、不启动服务器：

```bash
npx hexo clean
npx hexo generate
# 或 npm run build
```

生成结果在本地 `public/` 目录，该目录已被 `.gitignore` 忽略。

---

## 4. 发布上线流程

本仓库**没有** GitHub Actions。把文章 `git push` 到 `hexo` 只会保存源码，**不会**更新 [https://itisbean.github.io](https://itisbean.github.io)。上线需要在本地生成静态文件，并部署到 `master`。

GitHub Pages 当前设置：

- 来源分支：`master`
- 目录：`/`（仓库根目录）
- 构建方式：直接发布已生成的静态文件（legacy）
- 地址：`https://itisbean.github.io`

### 推荐步骤

1. 在 `hexo` 分支写完文章，本地预览确认无误。
2. 先把源码提交并推送到 `hexo`，避免只更新了网站、丢了 Markdown：

```bash
git checkout hexo
git add source/_posts
git status
git commit -m "Add new post"
git push origin hexo
```

3. 确认本机可以推送到 GitHub。`_config.yml` 里当前部署地址是 SSH：

```yaml
deploy:
  type: git
  repo: git@github.com:itisbean/itisbean.github.io.git
  branch: master
```

需要本机已配置 GitHub SSH key。若更习惯 HTTPS，把 `repo` 改成：

```yaml
repo: https://github.com/itisbean/itisbean.github.io.git
```

4. 生成并部署：

```bash
npx hexo clean
npx hexo generate
npx hexo deploy
```

也可以直接运行仓库里的脚本：

```bash
./deploy.sh
```

或：

```bash
npm run deploy
```

`hexo deploy` 依赖已安装的 `hexo-deployer-git`。它会清空本地 `.deploy_git/`，拷贝 `public/`，再 **force push** 到远程 `master` 分支。`master` 上原有的静态文件会被这次生成结果整体替换。

5. 等待一两分钟，打开 [https://itisbean.github.io](https://itisbean.github.io) 确认新文章已出现。GitHub 仓库 Settings → Pages 里也能看到最近一次 Pages 构建状态。

### 注意事项

- **先推 `hexo`，再 `hexo deploy`。** `master` 只有生成后的网页，Markdown 源文件只存在于 `hexo`。
- **`master` 会被 `hexo deploy` 强制覆盖。** 不要在 `master` 上直接改 HTML，也不要把需要长期保存的说明文件只放在 `master`。本 README 保存在 `hexo` 分支。
- 推送源码用 `git push origin hexo`；上线网站用 `hexo deploy`。这两步都要做，网站才会更新。
- 部署账号需要对 `itisbean/itisbean.github.io` 有写权限。
- `_config.yml` 里 `url` 目前是 `http://itisbean.github.io`。站点已开启 HTTPS，浏览器访问 `https://itisbean.github.io` 即可。
- 若 `hexo deploy` 提示找不到 git 或权限失败，先确认 `git remote -v`、SSH key / HTTPS 凭据，以及当前目录是 `hexo` 分支的仓库根目录。
- 生成时可能看到 `use_date_for_updated` 已弃用的警告，不影响当前发布。
- `gh-pages` 与 `hexo-html-bk` 是历史分支，发布流程不要往这两个分支推送。

### 常用命令速查

```bash
# 进入源码分支
git checkout hexo
git pull origin hexo

# 安装依赖
npm ci

# 新建文章
npx hexo new post "文章标题"

# 本地预览
npx hexo server

# 保存源码
git add source/_posts
git commit -m "Update posts"
git push origin hexo

# 发布到 GitHub Pages
npx hexo clean
npx hexo generate
npx hexo deploy
```
