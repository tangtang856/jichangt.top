# jichangt.top — 纯 HTML + 原生 CSS 机场节点指南站

面向普通读者的机场节点信息站，核心主题围绕「首选机场推荐」，涵盖服务介绍、方案比较、使用体验、协议知识库与客户端使用教程。

## 架构特点

- **零构建工具、零外部框架**：纯语义化 HTML5 + 原生 CSS（`css/style.css`），内容页零 JavaScript，移动端导航使用原生 `<details>` 实现，页面秒开。
- **100% 标准相对路径**：所有 CSS、JS、图片、图标及站内跳转链接严格使用相对路径（根目录如 `css/style.css`、`recommend/index.html`；一级目录如 `../css/style.css`、`../index.html`），严禁以 `/` 开头的根绝对路径。**本地直接双击 `index.html`（`file://` 协议）与上线到 `https://jichangt.top` 均可完美加载与跳转。**
- **完整 SEO 与 GEO 支持**：每页独立 `title`、`meta description`、`canonical`（`https://jichangt.top/...`）、Open Graph、JSON-LD 结构化数据（`WebSite`、`Organization`、`CollectionPage`、`Article`/`TechArticle`/`BlogPosting`、`BreadcrumbList`、`FAQPage`），并配套 `robots.txt`、`sitemap.xml` 与 `llms.txt`。
- **离线/在线双兼容站内搜索**：`search/index.html` 仅引入轻量本地索引脚本 `../js/search-data.js`，在 `file://` 双击模式下也能即时检索，无 CORS 限制。

## 页面路径一览

| 页面 / 栏目 | 相对路径（从首页） | 正式线上地址 |
| --- | --- | --- |
| 首页 | `index.html` | `https://jichangt.top/` |
| 机场推荐 | `recommend/index.html` | `https://jichangt.top/recommend/index.html` |
| 机场排行 | `ranking/index.html` | `https://jichangt.top/ranking/index.html` |
| 机场测评 | `reviews/index.html` | `https://jichangt.top/reviews/index.html` |
| 知识库 | `knowledge/index.html` | `https://jichangt.top/knowledge/index.html` |
| 使用教程 | `guides/index.html` | `https://jichangt.top/guides/index.html` |
| 博客文章 | `blog/index.html` | `https://jichangt.top/blog/index.html` |
| 标签归档 | `tags/index.html` | `https://jichangt.top/tags/index.html` |
| 站内搜索 | `search/index.html` | `https://jichangt.top/search/index.html` |
| 关于页面 | `about/index.html` | `https://jichangt.top/about/index.html` |
| 联系页面 | `contact/index.html` | `https://jichangt.top/contact/index.html` |
| 隐私说明 | `privacy/index.html` | `https://jichangt.top/privacy/index.html` |
| 404 页面 | `404.html` | `https://jichangt.top/404.html` |
| 站点地图 / 爬虫 / GEO | `sitemap.xml` / `robots.txt` / `llms.txt` | `https://jichangt.top/sitemap.xml` |

## 本地预览与部署

### 本地预览
无需安装 Node.js 或执行任何构建命令：直接在文件管理器中**双击 `index.html`** 即可用浏览器完整预览所有页面、图片与站内跳转。

### 部署到 `jichangt.top`
将整个项目目录直接上传/部署到任意静态托管平台即可（无需设置 Build command，直接发布根目录）：
- **Cloudflare Pages**：直接拖拽上传文件夹或连接 Git 仓库（Build command 留空，Output directory 填 `.`），绑定自定义域名 `jichangt.top`。
- **Nginx / 虚拟主机**：直接将全部文件上传至站点根目录（如 `/var/www/jichangt.top`），配置 `error_page 404 /404.html;` 并启用 HTTPS。

## 新增文章与日常维护

1. 复制 `templates/article-template.html` 或 `templates/review-template.html` 到目标栏目目录（如 `recommend/`、`reviews/`），使用英文短横线命名（如 `my-new-review.html`）。
2. 因为所有栏目均位于一级目录，模板内的 `../css/style.css`、`../images/...` 与 `../index.html` 无需改动即可直接生效。
3. 在对应栏目的 `index.html`、首页近期更新区、`js/search-data.js` 和 `sitemap.xml` 中补充新文章条目。
4. 如涉及价格、套餐或节点状态，请同步更新页面内「易变信息核验框」的 `最近核验` 日期。
