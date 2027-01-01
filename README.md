# 极简博客

这是一个使用 GitHub Pages 和 Jekyll 的静态博客，无需额外主题或依赖。

## 发布

1. 将仓库推送到 GitHub。
2. 在仓库的 **Settings → Pages** 中，将 **Build and deployment** 的来源设为 **Deploy from a branch**。
3. 选择 `main` 分支和 `/ (root)` 目录并保存。GitHub Pages 会自动构建并发布。

如果仓库名是 `用户名.github.io`，网站会发布在根域名；其他仓库会发布在 `用户名.github.io/仓库名`。后者需要在 `_config.yml` 中将 `baseurl` 设置为 `/仓库名`。

## 写文章

在 `_posts` 目录新建 `YYYY-MM-DD-title.md` 文件：

```markdown
---
layout: post
title: 文章标题
description: 一句话简介（可选）
---

从这里开始写正文。
```

