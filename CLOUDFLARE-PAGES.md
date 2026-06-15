# Cloudflare Pages 部署指南（建议使用 — 国内手机访问更顺畅）

## 为什么换 Pages
- `*.workers.dev` 在国内移动网络常被劫持/拦截
- `*.pages.dev` 走 Cloudflare CDN 的另一套域名，国内可用率显著更高
- Pages 自动从 GitHub 拉取 + CI/CD，完全免费

## 步骤（5 分钟搞定）

1. 浏览器打开 https://dash.cloudflare.com/?to=/:account/pages/new
2. 选 **Connect to Git** → 授权并选择仓库 `sjshdhewj-dot/kaogong`
3. **构建设置**（重要，按下表填）：

| 项 | 值 |
|---|---|
| Project name | `kaogong`（或自定义，会成为 `xxx.pages.dev`） |
| Production branch | `main` |
| Framework preset | `None` |
| Build command | （留空） |
| Build output directory | `public` |
| Root directory | `/`（默认） |

4. 点 **Save and Deploy**，等 30-60 秒
5. 完成后会显示访问地址：`https://kaogong.pages.dev`

## 注意事项
- `public/` 目录里就是真正的网站文件（index.html / questions.json / robots.txt / _headers）
- 以后只要 `git push`，Pages 会自动重新部署
- Workers 那套 (`kaogong.sjshdhewj.workers.dev`) 可以保留作备用，也可以在 Workers 控制台里删掉
- 如果想绑自有域名：项目 → Custom domains → Set up a custom domain

## 已经在 public/ 中放好：
- `_headers` — 静态资源缓存策略，questions.json 设了 CORS
- `index.html` — 主站
- `questions.json` — 200 题外置题库
- `robots.txt`
