# MEMO

技术细节与维护说明。

## 技术栈

- **Hugo 0.171.0**（CI 固定版本，extended）
- **PaperMod v8.0-152**（git submodule，主题代码不复制进仓库）
- **GitHub Actions + GitHub Pages**（自动构建与部署）
- 内容使用 Markdown；无 Node/npm、无数据库、无自定义 CSS

## 本地预览

需要 Hugo extended（>= 0.158）和 Git：

```bash
git clone --recurse-submodules git@github.com:54m43lJ/bianjiang.page.git
cd bianjiang.page
hugo server
```

打开 <http://localhost:1313/bianjiang.page/>。

## 修改内容

| 内容 | 位置 |
| --- | --- |
| 站点名称、菜单、首页介绍、社交链接 | `hugo.yaml` |
| CV | `content/cv.md` |
| 项目 | `content/projects/` |
| 博客文章 | `content/posts/` |

新建文章时，在 `content/posts/` 下添加 Markdown 文件，例如：

```markdown
---
title: "文章标题"
date: 2026-12-02
summary: "文章摘要"
tags: ["标签"]
---

正文。
```

## 部署

推送到 `main` 分支后，GitHub Actions 会自动构建并部署。

首次使用时，在仓库 **Settings → Pages → Build and deployment → Source** 中选择 **GitHub Actions**。

当前站点地址：<https://54m43lj.github.io/bianjiang.page/>

目前 Pages 尚未启用，因此首次工作流会在 **Setup Pages** 步骤失败。启用 Pages 后，在 Actions 中重新运行失败的 workflow 即可。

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
