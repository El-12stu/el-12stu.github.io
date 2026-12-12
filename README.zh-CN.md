# El-12stu's Blog

个人技术博客，使用 [VuePress 2](https://vuepress.vuejs.org/) 和 [vuepress-theme-plume](https://theme-plume.vuejs.press/) 构建，发布到 GitHub Pages。

## 本地开发

```sh
pnpm i
```

## 常用命令

```sh
# 启动本地开发服务器
pnpm docs:dev
# 构建网站
pnpm docs:build
# 预览构建结果
pnpm docs:preview
```

## 发布

推送 `main` 分支的 `docs/`、依赖文件或部署工作流更改后，`.github/workflows/deploy.yml` 会自动构建网站并发布至 `gh-pages`。也可以在 GitHub Actions 页面手动运行该工作流。

## 技术文档

- [vuepress](https://vuepress.vuejs.org/)
- [vuepress-theme-plume](https://theme-plume.vuejs.press/)
