---
title: Hello, World
description: The blog is up and running — local live preview, Markdown writing workflow, and one-command GitHub Pages sync.
date: 2026-12-09
tag: Notes
tags:
  - Blog
  - Guide
---

Welcome to **LongGuann**'s personal blog.

This site is built with a custom static blog generator written in Go. Posts are written in Markdown with YAML Front Matter and compiled into pure static HTML, RSS feeds, and a sitemap — featuring light/dark themes, bilingual support, instant search, syntax highlighting, and build-time math rendering.

## Writing Workflow

Create a new post from the repository root:

```sh
./bin/blog new -slug my-first-note -tag Engineering -description "A short summary." "Post Title"
```

The local preview service watches `content/`, `templates/`, `static/`, and `site.json` automatically. Save your edits and refresh `http://localhost:8080` to preview changes immediately.

## Publishing

Run `./scripts/sync.sh "Your commit message"` to validate the build and push to `LongGuann/blog`, triggering automatic deployment to GitHub Pages.
