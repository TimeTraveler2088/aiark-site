# AIArk 主站（aiark.cc）

零外部 CDN 依赖的静态主站项目，内置 `https://mail.aiark.cc/` 临时邮箱工作台、AIArk · AI 商店板块、RESTful API 示例与中英文自动切换。

## 目录结构

```text
aiark-site/
├── public/
│   ├── index.html      # 主站单页（纯白海洋蓝主题 + 帆船 A 矢量 Logo）
│   ├── 404.html        # 统一风格 404 页面
│   ├── favicon.svg     # 浏览器标签页图标
│   ├── logo.svg        # 独立高清矢量 Logo
│   ├── robots.txt      # 搜索引擎抓取配置
│   ├── sitemap.xml     # 站点地图
│   └── _headers        # 安全头与缓存策略
├── wrangler.jsonc      # Cloudflare Workers 静态资源一键部署配置
├── .gitignore
└── README.md
```

## 部署指南

### 第一步：上传到 GitHub

1. 解压本压缩包，将文件夹内的所有文件推送到你的 GitHub 仓库根目录（确保 `wrangler.jsonc` 和 `public/` 在仓库根目录）。

### 第二步：在 Cloudflare Workers & Pages 部署

#### 方式 A：通过 Cloudflare Workers 部署（推荐，零配置直接生效）

1. 登录 Cloudflare Dashboard → **Workers & Pages** → **Create** → 选择 **Workers** → **Connect to Git**。
2. 选择刚刚上传的 GitHub 仓库。
3. 保持默认部署命令 `npx wrangler deploy`（仓库内已预置 `wrangler.jsonc`，会自动将 `./public` 发布为静态资源，不会再报找不到静态目录的错误）。
4. 部署完成后，进入项目的 **Settings → Domains & Routes** 绑定自定义域名 `aiark.cc`（以及可选的 `www.aiark.cc`）。

#### 方式 B：通过 Cloudflare Pages 部署

1. 登录 Cloudflare Dashboard → **Workers & Pages** → **Create** → 切换到 **Pages** 标签页 → **Connect to Git**。
2. 选择 GitHub 仓库后配置构建项：
   - **Framework preset**：`None`
   - **Build command**：留空
   - **Build output directory**：填写 `public`
3. 点击 **Save and Deploy**，完成后在 **Custom domains** 绑定 `aiark.cc`。

## 后续自定义修改

- **修改 AI 商店链接**：打开 `public/index.html`，搜索 `SITE_CONFIG`，将 `storeUrl: "#store"` 改为你的实际商店网址（例如 `"https://shop.aiark.cc"`）即可全站同步生效。
- **修改邮箱工作台地址**：同样在 `SITE_CONFIG` 中修改 `mailUrl`。
