# my-docs

本项目是《开源软件开发》课程实验项目，使用 MkDocs 和 Material 主题构建静态技术文档网站，并通过 GitHub Actions 自动构建、部署到 GitHub Pages。

- 网站地址：https://yuwangxihuan.github.io/my-docs/
- 仓库地址：https://github.com/yuwangxihuan/my-docs

## 项目结构

```
my-docs/
├── docs/
│   ├── index.md
│   ├── about.md
│   ├── guide.md
│   └── api.md
├── .github/
│   └── workflows/
│       └── deploy.yml
├── mkdocs.yml
└── README.md
```

## 本地预览

```bash
python -m pip install mkdocs-material
mkdocs serve
```

构建静态文件：

```bash
mkdocs build
```
