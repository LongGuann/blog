---
title: 你好，世界
description: 博客系统已就绪：记录写作流程、本地实时预览与 GitHub Pages 一键同步方式。
date: 2026-12-09
tag: 随笔
tags:
  - Blog
  - Guide
---

欢迎来到 **LongGuann** 的个人博客。

这个站点基于 Go 编写的静态博客引擎构建：正文使用带 YAML Front Matter 的 Markdown，构建时生成纯静态 HTML、RSS 订阅与站点地图，默认不依赖 JavaScript 即可完整阅读，同时支持浅色/深色主题切换、中英双语、站内搜索、代码高亮与数学公式渲染。

## 日常写作流程

在项目根目录使用 CLI 新建文章：

```sh
./bin/blog new -slug my-first-note -tag 技术 -description "一句话摘要。" "文章标题"
```

新建后的文件位于 `content/posts/` 目录。本地开机自启预览服务会实时监听文件变动，保存后刷新 `http://localhost:8080` 即可看到最新渲染效果。

## 排版与公式示例

行内公式如欧拉恒等式 $e^{i\pi} + 1 = 0$，以及块级公式：

$$
H(X) = -\sum_{i=1}^{n} P(x_i) \log_2 P(x_i)
$$

| 命令 | 说明 |
| --- | --- |
| `./bin/blog new "标题"` | 在 `content/posts/` 创建新文章 |
| `./scripts/sync.sh "更新说明"` | 运行校验、提交改动并同步到 GitHub Pages |
| `systemctl --user status blog-preview` | 查看本地开机自启预览服务状态 |

## 同步与发布

编辑完成后，执行一键同步脚本即可完成测试、构建校验并推送到 `LongGuann/blog`，GitHub Actions 会自动构建并部署到线上站点。
