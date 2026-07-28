# myblog-content

这是 [myblog](https://github.com/ddy314/myblog) 的独立内容仓库。文章和原始图片在这里维护，网站代码仓库只负责渲染、构建与部署。

## 目录结构

每篇文章使用一个独立目录：

```text
posts/
└── my-post/
    ├── index.md
    └── images/
        ├── cover.jpg
        └── diagram.png
```

文章内的图片使用网站根路径：

```md
![图片说明](/posts/my-post/images/diagram.png)
```

封面也使用相同规则：

```yaml
cover: /posts/my-post/images/cover.jpg
```

## 新建文章

1. 在 `posts/` 下新建文章目录。
2. 把正文保存为 `index.md`。
3. 把原始图片直接放进同目录的 `images/`。
4. 提交并推送到 `main`。

最小 frontmatter：

```yaml
---
title: 文章标题
description: 文章描述
date: 2026-07-28
tags:
  - 标签
---
```

推送后，本仓库会通知网站仓库重新构建。网站构建时会读取这里的 Markdown，并对 JPG、PNG、WebP、AVIF 做发布用压缩；原图仍完整保留在本仓库，不需要 pre-commit 钩子。

## 本地预览

把内容仓库和网站仓库放在同一级目录：

```text
myblog/
myblog-content/
```

然后在 `myblog` 中运行：

```bash
npm install
npm run dev
```

如果内容仓库位于其他位置：

```bash
BLOG_CONTENT_DIR=/absolute/path/to/myblog-content npm run dev
```

