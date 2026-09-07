# SEO 与站点性能

### SEO 与站点性能

后台菜单：**系统设置 → SEO 高级**

#### 伪静态 URL

| URL | 含义 | 等价动态 URL |
| --- | --- | --- |
| `/about.html` | 栏目页（第 1 页） | `/column/about` |
| `/about-2.html` | 栏目列表页第 2 页 | `/column/about?page=2` |
| `/article-12.html` | 文章详情 | `/column/{slug}/article/12` |

- 开关即时生效，无需重启；关闭后伪静态地址返回 404。
- 分页链接统一使用 `frontend_pager_url(column, page)` 助手，自动适配伪静态开关。
- `/about-1.html` 自动 301 规范到 `/about.html`。

#### sitemap 与 robots

- **sitemap.xml**：自动收录栏目与文章，独立配置更新频率/优先级；插件 URL 自动聚合。
- **robots.txt**：内置默认规则，支持追加自定义；后台前缀变更后自动跟随。

#### 页面缓存与图片 ALT

- **页面缓存**：基于 Flask-Caching，首页/栏目/文章独立 TTL（默认 3600/1800/7200 秒）；内容变更后自动清理对应缓存。
- **图片默认 ALT**：为缺失或空 `alt` 的 `` 自动填充默认值。
- **图片 ALT 批量管理**：后台工具页，批量排查全站图片 ALT 缺失情况。