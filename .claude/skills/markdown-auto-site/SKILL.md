# Markdown 自动化建站

从 Markdown 文档到上线网站的零成本全自动流水线：Obsidian + Claude Code + VitePress + GitHub + Cloudflare Pages (+ 可选域名)。

## 触发方式

当用户提到以下关键词时触发：
- "搭建个人网站"、"建站"、"个人博客"、"markdown建站"、"vitepress"
- "cloudflare pages"、"自动化部署"、"零成本建站"、"obsidian建站"
- "markdown to site"、"personal website"、"static site"、"auto deploy"
- "从markdown到网站"、"文档网站"、"知识库网站"

## 整体架构

```
Obsidian (本地写作)
  → Markdown 文件 (按 VitePress 目录规范)
    → Claude Code (内容整理加工 / Skills / SubAgent)
      → Git Push → GitHub
        → Cloudflare Pages (自动构建部署)
          → 自定义域名 (可选, ~¥10/年)
```

## 前置条件检查

**第一步**：检查用户本地是否安装了必要工具。运行：

```powershell
node --version; git --version
```

如果缺失，引导用户安装：
- **Node.js**: https://nodejs.org (推荐 LTS 最新版)
- **Git**: https://git-scm.com
- **Obsidian** (可选, Markdown 编辑器): https://obsidian.md
- **Claude Code** (可选但推荐): `npm install -g @anthropic-ai/claude-code`

如果用户本地没有 AI 工具，建议先安装 Codex 或 OpenCode（零依赖），再用它们辅助安装其他工具。

## 工作流程

### Phase 1: 创建 VitePress 项目

1. 在用户指定目录（或当前目录）创建 VitePress 项目：

```bash
npx vitepress init
```

交互式选项建议：
- 配置目录: `./docs` (默认)
- 标题: 让用户自定义
- 其他选项: 全部默认即可

2. 目录结构说明：

```
project/
├── docs/
│   ├── .vitepress/
│   │   └── config.js     # VitePress 配置
│   ├── index.md           # 首页
│   ├── public/            # 静态资源 (robots.txt, llms.txt)
│   └── **/*.md            # 文章内容 — 用户只需关注这里
├── package.json
└── node_modules/
```

3. 本地启动验证：

```bash
npm run docs:dev
```

浏览器打开 `http://localhost:5173` 确认能看到网站。

4. 可选增强 — 建议帮用户配置：
   - `docs/public/robots.txt` — 允许 AI 爬虫抓取
   - `docs/public/llms.txt` — 告诉 AI 网站内容索引（参考 [llmstxt.org](https://llmstxt.org)）

### Phase 2: GitHub 仓库

1. **创建 GitHub 仓库**：
   - 浏览器打开 https://github.com/new
   - Repository name: 英文小写 + 连字符 (如 `my-notes`)
   - 设为 **Public** (Cloudflare Pages 免费)
   - 不要勾选 "Add a README file"（已有本地代码）
   - 点击 Create repository

2. **推送本地代码**：

```bash
git init
git add .
git commit -m "init: VitePress site"
git branch -M main
git remote add origin git@github.com:<user>/<repo>.git
git push -u origin main
```

如果没有配置 SSH key，引导用户：
```bash
# 检查是否有现有 SSH key
ls ~/.ssh/id_*.pub
# 如果没有，生成新 key
ssh-keygen -t ed25519 -C "user@email.com"
# 复制公钥添加到 GitHub
cat ~/.ssh/id_ed25519.pub
```
然后浏览器打开 https://github.com/settings/ssh/new 添加。

### Phase 3: Cloudflare Pages 部署

这是最关键的一步，之后每次 `git push` 都会自动部署。

1. 打开 https://cloudflare.com → 注册/登录 → 右上角切换中文

2. 首页点击 **"开始构建"** → 找到 **Pages** → 点击 **"开始使用"**

3. 点击 **"导入现有 Git 存储库"** → 授权 GitHub（首次需要）

4. 授权仓库范围：
   - 选择 `Only select repositories`
   - 搜索并选中刚才创建的仓库
   - 点击 Save

5. 回到 Cloudflare，选择仓库，点击 **"开始设置"**

6. **构建配置**（关键参数）：
   - **框架预设**: `VitePress`
   - **构建命令**: `npm run docs:build`
   - **构建输出目录**: `docs/.vitepress/dist`

7. 点击 **"保存并部署"** → 等待 1-2 分钟 → 获得 `*.pages.dev` 免费域名

8. 验证：浏览器打开 `https://<project>.pages.dev`

### Phase 4: 日常使用流程

部署完成后，用户的工作流程极简：

```bash
# 1. 在 Obsidian 中写/改 Markdown
# 2. 用 Claude Code 加工整理（可选）
# 3. 提交推送
git add .
git commit -m "更新文章"
git push
# 4. Cloudflare 自动构建部署，无需任何操作
```

### Phase 5: 自定义域名（可选）

#### 购买域名
- 推荐 https://www.spaceship.com（支持支付宝，约 ¥10/年）
- 搜索并购买心仪域名

#### Cloudflare 托管 DNS
1. Cloudflare 首页 → **"添加域"** → 输入购买的域名 → **继续**
2. 选择 Free 计划 → 获得两个 Cloudflare DNS 服务器地址

#### Spaceship 改 DNS
1. Spaceship → **域名管理器** → 点击域名 → **NameServers + DNS**
2. 选择 **Custom nameservers** → 填入 Cloudflare 的两个 DNS 地址
3. 等待 5-10 分钟生效

#### 绑定到 Pages
1. Cloudflare Pages → 你的项目 → **自定义域** → **设置自定义域**
2. 输入域名 → **继续** → **激活域**
3. 等待 DNS 生效（几分钟到几小时）

## 图床方案

推荐 **Cloudflare R2 + PicList**（免费额度充足）：
- Cloudflare R2: 免费 10GB 存储 + 每月 1000 万次读取
- PicList: 图床管理工具，支持拖拽上传，自动生成 Markdown 链接

## AI 可发现性配置

为了让 AI（ChatGPT、Claude、Perplexity 等）能发现和引用你的内容：

### robots.txt
```
User-agent: *
Allow: /
Sitemap: https://your-domain.com/sitemap.xml
```

### llms.txt
参考 [llmstxt.org](https://llmstxt.org) 规范：

```
# 网站名称
> 一句话简介

## 核心内容
- [文章1](https://your-domain.com/article-1): 一句话描述
- [文章2](https://your-domain.com/article-2): 一句话描述

## 关于
- [关于我](https://your-domain.com/about): 个人介绍
```

### sitemap.xml
VitePress 可通过插件自动生成 sitemap。

## GEO (生成式引擎优化) 要点

- 内容被 AI 引用的关键是：**清晰的结构 + 原创深度内容 + 机器可读**
- 部署后验证：在 ChatGPT/Claude 中搜索你的内容主题，看是否被引用
- 参考：https://x.com/YangGuangAI/status/2033522959407878621

## 成本总结

| 项目 | 费用 |
|------|------|
| VitePress | 免费 |
| GitHub (Public) | 免费 |
| Cloudflare Pages | 免费（无限站点 + 无限带宽） |
| Cloudflare R2 | 免费（10GB + 1000万次/月） |
| 域名 (可选) | ~¥10/年 (Spaceship) |
| **总计** | **¥0 ~ ¥10/年** |

## 参考来源

- 原创文章: [@aehyok](https://x.com/aehyok/status/2035607244495355932) — 《从Markdown到上线:Obsidian +Claude Code +VitePress+Github+Cloudflare+ Spaceship零成本自动化建站全攻略》
- VitePress: https://vitepress.dev
- Cloudflare Pages: https://pages.cloudflare.com
- llms.txt: https://llmstxt.org
