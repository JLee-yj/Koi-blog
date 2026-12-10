# 个人技术博客 (Hugo + Stack)

## 常用命令

### 1. 本地预览（含草稿）
```powershell
hugo server -D
```
启动后访问 `http://localhost:1313/`。

### 2. 新建学习笔记（默认模板）
```powershell
hugo new content posts/my-new-note/index.md
```

### 3. 新建排错复盘（使用 troubleshooting 模板）
```powershell
hugo new content --kind troubleshooting posts/fix-some-bug/index.md
```
> 写完准备发布时，记得把文章顶部 Front Matter 里的 `draft: true` 改为 `draft: false`。

### 4. 生成静态文件
```powershell
hugo --gc --minify
```

## 自定义样式与头像

- **更换头像**：替换 `assets/img/avatar.png`（或在 `hugo.yaml` 修改 `params.sidebar.avatar`）。
- **自定义样式**：在 `assets/scss/custom.scss` 中添加 SCSS/CSS 覆盖默认样式，无需修改 `themes/hugo-theme-stack` 源码。

## 部署建议

- **Cloudflare Pages / Vercel**：连接 GitHub 仓库后，构建命令填 `hugo --gc --minify`，输出目录填 `public`。
- **注意**：克隆或构建时需要带上主题子模块（`--recurse-submodules`）。
- 上线前记得在 `hugo.yaml` 中将 `baseURL` 改为你的实际域名。
