# El-12stu's Blog

Personal technical blog built with [VuePress 2](https://vuepress.vuejs.org/) and [vuepress-theme-plume](https://theme-plume.vuejs.press/), published on GitHub Pages.

## Local development

```sh
pnpm install
pnpm docs:dev
```

## Build and preview

```sh
pnpm docs:build
pnpm docs:preview
```

## Deployment

Changes to `docs/`, dependency files, or `.github/workflows/deploy.yml` on `main` trigger the deployment workflow. It builds the site and publishes to `gh-pages`. You can also run the workflow manually from GitHub Actions.

## Documentation

- [VuePress](https://vuepress.vuejs.org/)
- [vuepress-theme-plume](https://theme-plume.vuejs.press/)
