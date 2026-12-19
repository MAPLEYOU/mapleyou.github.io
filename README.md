# Lucas 的小站

> **在线访问：[https://mapleyou.github.io](https://mapleyou.github.io)**

个人博客，Hexo + Butterfly 主题，GitHub Pages 托管，GitHub Actions 自动构建部署。

## 写什么

- **ISP 图像处理**：Camera 全链路、影像算法、画质调优
- **系统底层**：Linux 内核、Android Binder、C 语言面向对象
- **音视频 / 后台开发**的学习与实践笔记

同步更新：微信公众号「**码尘飞扬社**」 · [GitHub](https://github.com/MAPLEYOU)

## 近期文章

| 文章 | 分类 | 日期 |
| --- | --- | --- |
| [AI 协作：别堆上下文，去写闭环](https://mapleyou.github.io/posts/ai-collaboration-loop/) | AI 应用笔记 | 2026-12-19 |
| [RAG 没死，它只是从架构降级成了零件](https://mapleyou.github.io/posts/rag-2026-not-dead/) | AI 应用笔记 | 2026-12-06 |
| [AI 应用层怎么学：三个项目、12 周，从 RAG 到 Agent](https://mapleyou.github.io/posts/ai-app-learning-plan/) | AI 应用笔记 | 2026-12-06 |
| [在 DSH 里养一只 QQ 机器人：SnowLuma + Aurabot 全流程](https://mapleyou.github.io/posts/dsh-dafeiyu/) | 折腾记录 | 2026-10-31 |
| [Linux 内核没有 class，凭什么玩面向对象？](https://mapleyou.github.io/posts/linux-c-oo/) | 系统底层 | 2026-10-04 |
| [学习地图: 一张图看懂 ISP 全链路](https://mapleyou.github.io/posts/isp-roadmap/) | ISP 全链路笔记 | 2026-10-03 |

> Permalink 格式为 `posts/:title/`，与 `_config.yml` 中 `permalink` 配置一致；链接里的 title 是文章文件名（如 `linux-c-oo.md` → `linux-c-oo`）。

## 本地写作

```bash
npm install       # 首次安装依赖
npm run server    # 本地预览 http://localhost:4000
npm run build     # 生成静态文件到 public/
npm run clean     # 清理缓存
```

## 发布流程

在 `source/_posts/` 新建 `.md` 文件（frontmatter 含 `title` / `date` / `tags` / `categories`），然后：

```bash
git add . && git commit -m "post: 文章标题" && git push
```

推送到 `main` 后 GitHub Actions 自动构建并发布到 GitHub Pages，约 1-2 分钟生效。

## 配图规范

| 字段 | 比例 | 尺寸 | 说明 |
| --- | --- | --- | --- |
| `cover` | **1.6:1** | 2400×1500 | 首页卡片按 1.6 裁切；比例不对会被切掉两侧 |
| `top_img` | **3.69:1** | 3840×1040 | 文章页头图，另做一张深色 banner；别拿封面拉伸，白字压不住 |

- 不写 `cover` 的文章不显示封面（`default_cover` 留空，首页更干净）
- 图片放 `source/img/<文章文件名>/`，文件名用 ASCII（`cover.png`、`banner.png`）
- 头图在文章页是 `object-fit: cover` 裁成一条横幅，**文字要放在画面垂直居中带内**，否则上下会被切掉

## 踩坑记录

都是真实踩过的，按「疼」排序：

1. **`hexo generate` 只打印帮助、什么都不生成** —— 手写的 `package.json` 缺 `"hexo": {"version": "7.3.0"}` 字段。hexo-cli 靠这个字段判断目录是不是 Hexo 站点，缺了就 fallback 到全局模式。`hexo version` 一切正常，所以极具迷惑性。
2. **某篇文章死活不生成**，构建日志报 `bad indentation of a mapping entry` —— frontmatter 的 `title` 含冒号必须加引号：`title: "你好, 世界: 博客开张"`。
3. **Windows 下 `npx hexo ...` 的参数传不进去**（同样表现为打印帮助）—— 改用 `node node_modules/hexo/bin/hexo <cmd>`。新版 hexo + npm 已基本正常，遇到再切。
4. **首次上线 404，或首页被 Jekyll 渲染** —— 用户名同名仓库建站时 Pages 默认走 legacy 分支构建，拿源码跑 Jekyll。必须切 Actions：

   ```bash
   gh api repos/OWNER/REPO/pages -X PUT -F build_type=workflow
   ```

   POST 会 `409 already enabled`；PUT 时不能带 `source` 参数，否则 `422`。
5. **改 `_config.butterfly.yml` 的 `nav.menu` 没反应**，`<div id="menus">` 是空 div —— 导航菜单是**顶层** `menu:`（`名称: 链接 || 图标`），不是 `nav.menu`。顶层 `social:` 同理（`fab fa-github: URL || 提示文字`）。
6. **部署成功但页面还是旧的** —— GitHub Pages CDN 约有 10 分钟缓存，等一会儿，或加个 `?v=xxx` 查询串验证更快。

## 目录说明

| 路径 | 说明 |
| --- | --- |
| `source/_posts/` | 文章（Markdown） |
| `source/img/` | 站点图片（按文章建子目录，如 `img/linux-c-oo/`） |
| `source/about/` `source/tags/` `source/categories/` | 独立页面 |
| `_config.yml` | 站点配置 |
| `_config.butterfly.yml` | 主题配置覆盖 |
| `.github/workflows/deploy.yml` | 自动部署 |
