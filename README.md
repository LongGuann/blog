# LongGuann Blog

基于 Go 静态博客引擎（参考 [mizorewww/blog](https://github.com/mizorewww/blog)）搭建的个人博客系统，部署于 GitHub Pages：

- 在线地址：<https://blog.longuan.top>
- GitHub 仓库：<https://github.com/LongGuann/blog>（GitHub Pages 项目站点）
- 本地实时预览：<http://localhost:8080>（已配置 `systemd --user` 开机自启与自动热重建）

## 特性

- 带 YAML Front Matter 的 Markdown 文章，编译为纯静态 HTML、RSS 与 `sitemap.xml`
- 浅色 / 深色双主题、中英双语、页面字体按需子集化、站内全文搜索
- 构建时渲染数学公式（MathJax SVG）、代码高亮、数据表格、目录（TOC）与修改历史
- 本地监听 `content/`、`templates/`、`static/`、`site.json`，保存后自动重建

## 常用命令

```sh
# 1. 新建文章
./bin/blog new -slug hello-note -tag 技术 -description "一句话摘要。" "文章标题"

# 2. 编译博客二进制并构建静态站到 public/
go build -o bin/blog ./src
./bin/blog

# 3. 本地实时监听预览（包含草稿）
./bin/blog -drafts -watch -out .preview -url http://localhost:8080 -serve 127.0.0.1:8080

# 4. 运行测试
go test ./...

# 5. 一键校验并同步到 GitHub（自动触发 GitHub Pages 部署）
./scripts/sync.sh "发布新文章"
```

## 本地开机自启服务管理

```sh
systemctl --user status blog-preview.service
systemctl --user restart blog-preview.service
journalctl --user -u blog-preview.service -f
```
