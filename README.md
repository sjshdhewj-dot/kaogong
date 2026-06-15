# 燃梦考公 · Vercel 部署指南

本目录是一个**已经部署就绪**的静态网站项目，三种方式任选其一即可上线。

---

## 🚀 方式 A：网页直接拖拽部署（最简单，3 分钟搞定）

1. 打开浏览器访问 https://vercel.com/signup ，用 GitHub / Google / Email 注册一个免费账号。
2. 登录后进入 https://vercel.com/new ，在页面下方找到 "**Deploy a template**" 旁的 "**Import Third-Party Git Repository**"。
3. 或者更简单：直接打开 https://vercel.com/new/clone ，把整个 `kaogong-site` 文件夹**直接拖到页面里的上传区域**（Vercel 网页支持文件夹拖拽）。
4. 项目名称填 `kaogong-plan`（或任意名字），Framework Preset 选 **Other**，其他保持默认。
5. 点击 "**Deploy**"，等待大约 30 秒。
6. 部署完成后会得到一个域名，例如 `https://kaogong-plan.vercel.app`，打开即可访问。

> 💡 如果拖拽上传按钮没找到，可以先把 `kaogong-site` 文件夹压缩成 zip，然后在 https://vercel.com/new 页面上传。

---

## 🛠 方式 B：使用 Vercel CLI 命令行部署（推荐开发者）

适合有 Node.js 环境的同学，未来更新一行命令搞定。

```bash
# 1. 安装 Vercel CLI（仅首次需要）
npm install -g vercel

# 2. 进入项目目录
cd kaogong-site

# 3. 登录 Vercel（会打开浏览器授权）
vercel login

# 4. 部署到生产环境
vercel --prod
```

首次部署时根据提示回答几个问题：

- Set up and deploy? → **Y**
- Which scope? → 选你的账号
- Link to existing project? → **N**
- Project name? → **kaogong-plan**（或自定义）
- In which directory is your code located? → **./**
- Want to override settings? → **N**

部署完成后控制台会输出 `https://xxx.vercel.app` 的访问地址。

---

## 🔁 方式 C：通过 GitHub 持续部署（推荐长期维护）

适合后续会频繁迭代内容的场景。

1. 在 GitHub 创建一个新仓库，例如 `kaogong-plan`（公开或私有都可以）。
2. 把 `kaogong-site` 目录里的文件 push 到仓库：

```bash
cd kaogong-site
git init
git add .
git commit -m "feat: initial kaogong plan site"
git branch -M main
git remote add origin https://github.com/<你的用户名>/kaogong-plan.git
git push -u origin main
```

3. 打开 https://vercel.com/new ，选择 **Import Git Repository**，授权并选择刚才的仓库。
4. Framework Preset 选 **Other**，点击 **Deploy**。
5. 之后每次 `git push` 到 main 分支，Vercel 都会自动重新部署。

---

## 📁 项目目录结构

```
kaogong-site/
├── index.html       # 网站主页（首页路由 /）
├── vercel.json      # Vercel 部署配置（缓存 / 安全头）
└── README.md        # 本文档
```

## ❓ 常见问题

**Q: 部署后打开页面是 404 怎么办？**  
A: 确保根目录有 `index.html` 文件，Vercel 默认把根目录的 index.html 作为首页。

**Q: 国内访问慢吗？**  
A: Vercel 海外节点为主，国内访问大约 200-500ms，体验可接受。如需国内加速可考虑 **Cloudflare Pages** 或国内云服务商（阿里云 OSS / 腾讯云 COS 静态站点托管，需要备案）。

**Q: 后续如何更新内容？**  
A: 修改 `index.html`，重新执行 `vercel --prod`（CLI 方式）或 `git push`（GitHub 方式）即可，全程秒级生效。

**Q: 数据存哪里？**  
A: 当前版本使用浏览器 localStorage，数据存在用户本地浏览器中。**清除浏览器数据会丢失记录**。如需多设备同步，需要配合后端服务（可后续接入 Supabase / Firebase / 自建 API）。

**Q: 想绑定自有域名怎么办？**  
A: 在 Vercel 项目的 Settings → Domains 中添加你的域名，按提示在域名服务商处配置 CNAME / A 记录即可，免费支持自动 HTTPS。

---

愿你早日上岸！🎓
