# Shawni's Blog

从 Hexo（Butterfly 主题）迁移到 **Hugo + Stack 主题** 的个人博客，只保留了原来「写作分享」分类下的 3 篇文章。

- 站点地址：<https://shawnicsc.github.io/>
- 主题：[Hugo Theme Stack](https://github.com/CaiJimmy/hugo-theme-stack) `v4.0.4`（以 git submodule 形式放在 `themes/stack`）
- 本地环境：Hugo `v0.173.2` extended + Dart Sass `1.108.2`

## 目录结构

```
.
├── .github/workflows/deploy.yml   # push 后自动构建并部署到 GitHub Pages
├── archetypes/default.md          # 新建文章模板
├── assets/
│   ├── img/avatar.jpg             # 侧栏头像
│   ├── img/favicon.png            # 站点图标
│   └── scss/custom.scss           # 自定义样式入口
├── config/_default/
│   ├── config.toml                # 站点地址、标题、语言
│   ├── params.toml                # 主题配置（侧栏、小部件、配色、评论等）
│   ├── menu.toml                  # 社交链接
│   ├── permalinks.toml            # URL 规则（保留旧 Hexo 链接格式）
│   ├── markup.toml                # Markdown 渲染
│   └── related.toml               # 相关文章
├── content/
│   ├── _index.md                  # 主页菜单项
│   ├── page/archives/             # 归档页
│   ├── page/search/               # 搜索页
│   ├── categories/写作分享/        # 分类页信息
│   └── post/
│       ├── 2025-zong-jie/         # 2025年度总结
│       ├── 2024-nian-du-zong-jie/ # 2024年度总结
│       └── sui-bi-ji-shi-mian-de-yi-wan/  # 随笔 —— 记失眠的一晚
├── i18n/zh-cn.toml                # 中文界面文案（来自主题 zh.toml）
└── themes/stack/                  # 主题（submodule）
```

## 保留的文章

| 标题 | 日期 | 标签 | 链接 |
| --- | --- | --- | --- |
| 2025年度总结 | 2025-12-31 | 2025年度总结 | `/2025/12/31/2025-zong-jie/` |
| 2024年度总结 | 2025-01-04 | 2024年度总结 | `/2025/01/04/2024-nian-du-zong-jie/` |
| 随笔 —— 记失眠的一晚 | 2023-12-16 | emo | `/2023/12/16/sui-bi-ji-shi-mian-de-yi-wan/` |

三篇文章的正文与旧站完全一致；URL 沿用 Hexo 的 `/:year/:month/:day/:slug/` 规则。旧站其他文章和页面（关于、留言板、友链、音乐、影视、书籍等）均未迁移。

## 本地运行

需要 `hugo`（extended，>= 0.157）和 `sass`（Dart Sass）在 `PATH` 中：

```bash
hugo server -D          # 本地预览 http://localhost:1313/
hugo --gc               # 生成静态文件到 public/
```

## 写新文章

```bash
hugo new content post/my-new-post/index.md
```

文章是 page bundle：在 `content/post/<目录>/` 下放 `index.md` 和封面图 `cover.jpg`。front matter 里改好 `title`、`slug`、`date`、`description`，发布前把 `draft: true` 改为 `false`。

## 主题配置速查

主要配置都在 `config/_default/params.toml`：

- 头像 / 图标：`assets/img/avatar.jpg`、`assets/img/favicon.png`
- 侧栏签名：`sidebar.subtitle`、`sidebar.emoji`
- 首页右侧小部件：`widgets.homepage`（当前为搜索、归档、分类、标签云）
- 文章页小部件：`widgets.page`（当前为目录）
- 深色模式：`colorScheme.toggle = true`、`default = "auto"`
- 评论：`comments.enabled = false`（当前未接入；主题支持 Giscus、Waline、Twikoo、Utterances 等，填入对应配置后改为 `true` 即可）
- 自定义样式：写到 `assets/scss/custom.scss`

## 部署到 GitHub Pages

1. 把本仓库推送到 `Shawnicsc/Shawnicsc.github.io`（会替换掉原来的 Hexo 产物，旧仓库如有需要请先备份）。
2. 在 GitHub 仓库 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**。
3. 之后每次 push 到 `main`，`.github/workflows/deploy.yml` 会自动构建并发布。

> 注意：本仓库的 `themes/stack` 是 git submodule，克隆时用 `git clone --recurse-submodules`，或执行 `git submodule update --init --recursive`。

## 更新主题

```bash
cd themes/stack
git fetch --tags
git checkout v4.x.x   # 选择要升级到的版本
cd ../..
git add themes/stack
git commit -m "chore: bump theme stack"
```

## 本地安装 Hugo / Dart Sass（参考）

本机已安装到 `~/.local/bin`：

- Hugo extended `0.173.2`：<https://github.com/gohugoio/hugo/releases/tag/v0.173.2>
- Dart Sass `1.108.2`：<https://github.com/sass/dart-sass/releases/tag/1.108.2>
