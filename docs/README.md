# DBHub 文档

Aurora Bloom logo 变体、Zinc 界面配色与资源更新流程见[品牌指南](../BRANDING.md)。

安装 [Mintlify CLI](https://www.npmjs.com/package/mint) 以在本地预览文档：

```bash
npm i -g mint
```

在文档根目录（`docs.json` 所在位置）运行以下命令：

```bash
cd docs
mint dev
```

## 精选博客文章

首页的胶囊链接指向 `featured: true` 的最新文章，按 `YYYY-MM-DD` 格式的
`date` 排序。其他文章省略 `featured` 或设为 `false`。较旧的精选文章可以保留
标记；日期最新的胜出。如果没有文章被精选，胶囊链接会隐藏。

```yaml
title: "DBHub 2.0.0"
date: "2026-11-21"
featured: true
```

修改博客 frontmatter 后，在仓库根目录运行 `pnpm sync:featured-blog`，并把生成的
`docs/snippets/featured-blog.jsx` 与文章一起提交。CI 会检查该 snippet 与 frontmatter
是否一致。链接以静态 HTML 渲染，浏览器无需发请求来发现文章。
