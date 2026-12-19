# Ceres's Notes

基于 [Hugo extended](https://gohugo.io/) + [Stack v4](https://github.com/CaiJimmy/hugo-theme-stack) 的现代卡片流 / 杂志风格中文技术博客。

## 环境要求

- Hugo **extended** 版（本仓库验证版本：`0.172.4`）
- Dart Sass（Hugo extended **不内置**可执行文件，本地与 CI 都需安装；本仓库 CI 固定安装 `1.93.2`）
- Git（用于拉取主题 submodule）

## 本地预览

```bash
git clone --recurse-submodules https://github.com/CeresBebop/hugo-stack-blog.git
cd hugo-stack-blog
hugo server -D
```

如果克隆时没有带上 `--recurse-submodules`：

```bash
git submodule update --init --recursive
```

构建：

```bash
hugo --gc --minify
```

## 需要替换的占位内容

| 位置 | 占位 | 说明 |
| --- | --- | --- |
| `config/_default/hugo.yaml` | `baseURL`、`title` | 站点域名与名称 |
| `config/_default/params.yaml` | `sidebar.avatar`、`sidebar.subtitle` | 头像放到 `assets/img/avatar.png` 后填写路径 |
| `config/_default/params.yaml` | `comments.giscus.*` | 填好后把 `comments.enabled` 改为 `true` |
| `config/_default/menu.yaml` | 社交链接 URL | 换成自己的账号 |
| `layouts/partials/head/custom.html` | 统计脚本 ID | Cloudflare Web Analytics / Umami |
| `content/posts/hello-world/index.md` | 示例正文 | 用 `hugo new posts/<名称>/index.md` 新建文章 |

## 目录结构要点

- 配置统一在 `config/_default/*.yaml`，无 `config.toml`，无 Stack v3 废弃字段。
- 主题通过 git submodule 引入，版本锁定为 `v4.0.4`；**不要修改 `themes/` 内任何文件**。
- 所有定制位于根目录：`config/`、`assets/scss/custom.scss`、`layouts/partials/head/custom.html`。
- 文章使用 Page Bundle：`content/posts/<文章名>/index.md` + 同目录图片。
- 搜索 JSON 由 `content/page/search/index.md` 的 `outputs: [html, json]` 生成（Stack v4 原生方式）。
- 搜索页、归档页通过 frontmatter `robotsNoIndex: true` + `layouts/partials/head/custom.html` 输出 `noindex`。

## 部署（Cloudflare Pages）

`.github/workflows/deploy.yml` 会在推送到 `main` 后：拉取 submodule → 安装 Dart Sass → 安装 Hugo extended → 构建 → 部署。

需要在仓库 Settings → Secrets and variables → Actions 中配置：

- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

Cloudflare Pages 项目名默认 `hugo-stack-blog`，可在 workflow 中修改。
