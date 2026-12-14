# StudyNotes

个人学习笔记站 —— 用 Markdown 写笔记，推送到 GitHub 后自动生成静态页面并发布到 GitHub Pages。

- 在线阅读：<https://bh41583.github.io/studynote/>
- 本地编辑器：`python serve.py` → <http://127.0.0.1:8080/_admin/>
- 站点生成器结构参考自师兄的 [ziyi-wang2003/studynote](https://github.com/ziyi-wang2003/studynote)，感谢分享。

## 特点

- 纯 Python 静态生成（`build.py`），无需数据库和前端构建
- Markdown + YAML front matter，支持代码高亮、KaTeX 数学公式、Mermaid 流程图、表格、图片灯箱、文章目录
- 自带本地可视化编辑器（`serve.py`），可新建分类/文章、实时预览、粘贴上传图片
- 推送 `main` 分支后由 GitHub Actions 自动构建并部署到 GitHub Pages

## 目录结构

```text
.
├── content/                  # 所有笔记（你平时只需要动这里）
│   └── 分类名/
│       ├── _meta.yml         # 分类：name / description / icon / color / order
│       └── 小分区名/
│           ├── _meta.yml     # 小分区：name / order
│           └── 笔记标题.md    # 一篇笔记
├── templates/                # Jinja2 页面模板（base / home / category_detail / article_detail）
├── static/
│   ├── css/  js/ creatures/  # 样式、脚本与装饰素材
│   └── images/uploads/       # 笔记里用到的图片
├── build.py                  # 静态站点生成器：content/ + templates/ → docs/
├── serve.py                  # 本地预览服务器 + /_admin/ 编辑器
├── requirements.txt
└── .github/workflows/deploy.yml   # 推送后自动构建并发布 Pages
```

## 本地使用

需要 Python 3.9+ 以及依赖：

```bash
pip install -r requirements.txt
```

启动本地服务器（含编辑器）：

```bash
python serve.py            # 默认 8080 端口
python serve.py 3000       # 自定义端口
```

- 浏览站点：<http://127.0.0.1:8080/>
- 打开编辑器：<http://127.0.0.1:8080/_admin/>

也可以只构建静态文件：

```bash
python build.py            # 本地构建，资源路径以 / 开头
python build.py /studynote/   # 模拟 GitHub Pages 子路径（CI 中自动使用仓库名）
```

构建产物位于 `docs/`（已在 `.gitignore` 中忽略，由 CI 重新生成）。

## 写一篇笔记

在 `content/<分类>/<小分区>/` 下新建 `标题.md`：

```markdown
---
title: 笔记标题
summary: 列表页显示的一句话简介
order: 0
pinned: false
created: '2026-12-15 07:00'
updated: '2026-12-15 07:00'
---

# 笔记标题

正文……
```

- `order`：同小分区内排序，小的在前；`pinned: true` 置顶
- `updated`：首页「最近更新」按它倒序取前 8 篇
- 图片放在 `static/images/uploads/`，正文写 `![说明](/static/images/uploads/文件名.png)`；编辑器上传会自动插入
- 公式：`$...$` / `$$...$$`；流程图：```` ```mermaid ```` 代码块

更详细的图文说明见站点里的示例笔记：[使用说明 → 写作指南](content/使用说明/写作指南/开始写第一篇笔记.md)。

## 发布

```bash
git add -A
git commit -m "add: 新增 xxx 笔记"
git push
```

推送后 GitHub Actions 会自动构建并部署到 <https://bh41583.github.io/studynote/>。

首次部署需要在仓库 `Settings → Pages → Build and deployment → Source` 选择 **GitHub Actions**。
