# MEMO

技术细节与维护说明。

## 技术栈

- **Hugo 0.171.0**（CI 固定版本，extended）
- **PaperMod v8.0-152**（git submodule，主题代码不复制进仓库）
- **GitHub Actions + GitHub Pages**（自动构建与部署）
- **Hugo 原生多语言**（中文 / 英文，无第三方 i18n 依赖）
- 内容使用 Markdown；无 Node/npm、无数据库；自定义 CSS 约 135 行（头部、背景与图片）

## 本地预览

需要 Hugo extended（>= 0.158）和 Git：

```bash
git clone --recurse-submodules git@github.com:54m43lJ/bianjiang.page.git
cd bianjiang.page
hugo server
```

打开 <http://localhost:1313/bianjiang.page/>。

## 调试模式

`hugo server` 默认使用 development 环境并加载 `config/development/hugo.yaml`，其中把 `baseURL` 设为 `http://localhost:1313/bianjiang.page/`，并把输出目录设为 `public-dev/`。因此调试时导航、语言切换、canonical 等链接都指向本机，而且不会被生产构建的 `public/` 覆盖。

生产构建 `hugo` 使用 `config/_default/hugo.yaml` 中的线上地址和 `public/`。如果本地端口不是 1313，修改 `config/development/hugo.yaml` 即可。

## 修改内容

| 内容 | 位置 |
| --- | --- |
| 站点名称、菜单、社交链接、语言 | `config/_default/hugo.yaml` |
| 顶部导航布局 | `layouts/_partials/header.html` |
| CV（首页） | `content/_index.zh.md` / `content/_index.en.md` |
| 项目 | `content/projects/*.zh.md` / `*.en.md` |
| 博客文章 | `content/posts/<slug>/index.zh.md` / `index.en.md` |

## 项目页

- 项目页是平铺列表，不生成项目详情页。
- 每个项目用一对 `content/projects/<name>.zh.md` / `.en.md` 维护，front matter 填写 `title`、`summary`、`link` 和 `weight`。
- 列表由 `layouts/projects/section.html` 渲染，样式在 `assets/css/extended/projects.css`。
- `content/projects/_index.*.md` 的 `cascade` 将子页面设为只进入本地列表（`list: local`、`render: never`），因此没有可点开的详情页。

## 多语言

- 默认中文在 `/`，英文在 `/en/`。
- 首页就是 CV；旧的 `/cv/` 会重定向到首页。
- 每个页面用同名文件成对维护，例如 `_index.zh.md` 与 `_index.en.md`；Hugo 会自动把它们识别为同一页面的翻译。
- 博客文章使用 page bundle：一篇文章一个目录，正文为 `index.zh.md` / `index.en.md`，图片放在同目录。
- 新增文章时同时创建 `.zh.md` 和 `.en.md`；如果暂时没有译文，语言按钮会回退到对方语言首页。
- 顶部语言按钮由 PaperMod 生成；`layouts/_partials/extend_footer.html` 会让它跳到当前页面的对应译文。
- 菜单和站点标题在 `config/_default/hugo.yaml` 的 `languages` 下配置；界面文案使用主题自带的 `zh.yaml` / `en.yaml`。

新建文章时，建议使用 page bundle：

```text
content/posts/my-post/
  index.zh.md
  index.en.md
  image.webp
```

正文示例：

```markdown
---
title: "文章标题"
date: 2026-12-02
summary: "文章摘要"
---

正文。

{{< figure src="image.webp" alt="图片说明" title="图片小标题" caption="图注" >}}
```

正文图片默认最大宽度 560px，不会铺满整页。

## 部署

推送到 `main` 分支后，GitHub Actions 会自动构建并部署。

首次使用时，在仓库 **Settings → Pages → Build and deployment → Source** 中选择 **GitHub Actions**。

当前站点地址：<https://54m43lj.github.io/bianjiang.page/>

目前 Pages 已启用，推送到 `main` 后会自动构建并部署。如果工作流在 **Setup Pages** 步骤失败，在仓库 **Settings → Pages → Build and deployment → Source** 中选择 **GitHub Actions**，然后重新运行工作流。

### 绑定自定义域名

1. 在仓库 **Settings → Pages → Custom domain** 填写域名并保存。
2. 按 GitHub Pages 的提示配置 DNS。
3. 部署工作流会通过 `actions/configure-pages` 自动使用自定义域名，无需改代码。

`bianjiang.page` 目前未检测到注册记录；注册并配置 DNS 后再绑定。

## 主题更新

主题以 submodule 固定在 `themes/PaperMod`。需要更新时：

```bash
git submodule update --remote themes/PaperMod
```
