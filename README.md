# bianjiang.page

个人网站：一页 CV、项目展示和博客。

## 技术栈

- **Hugo**（静态站点生成器）
- **PaperMod**（Hugo 主题，以 git submodule 引入，不复制主题代码）
- **GitHub Actions + GitHub Pages**（自动构建与部署）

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

### 绑定自定义域名

1. 在仓库 **Settings → Pages → Custom domain** 填写域名并保存。
2. 按 GitHub Pages 的提示配置 DNS。
3. 部署工作流会通过 `actions/configure-pages` 自动使用自定义域名，无需改代码。
