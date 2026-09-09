# 插件机制

### 插件机制

#### 架构总览

- **发现与加载**：启动时扫描 `plugins/*/__init__.py`，导入失败仅标红不拖垮启动。
- **门控**：以 `Setting('enabled_plugins')` 逗号分隔 slug 集合为唯一真值。
- **启用**：幂等写入权限点 → 预设角色补授权 → `db.create_all()` 建表 → 写启用清单。
- **禁用**：仅从清单移除 slug，**不删表、不清数据**；前台/后台/API 即时隐身。

#### 官方内置插件

| slug | 名称 | 关键接口 |
| --- | --- | --- |
| banner | 轮播图 | `banner_items('home-hero')`；`GET /api/v1/banners/` |
| product | 产品展示 | `product_latest()`；`/product-<id>.html`；`GET /api/v1/products/<id>`；全站搜索提供者 |
| friend_link | 友情链接 | `friend_links()`；后台 `/friend-links` |
| form | 自定义表单 | 后台 `/forms`；前台 `/form/<slug>`；v2.3 由核心转插件 |
| analytics | 统计代码 | `analytics_head()|safe` / `analytics_body()|safe`；v2.3 新增 |
| oss_storage | 对象存储 | 阿里云/腾讯云/七牛云；v2.4 新增 |
| recruit | 招聘管理 | `recruit_jobs()`；`/job-<id>.html`；简历上传；全站搜索提供者 |
| auto_translate | 一键翻译 | 编辑页多语言 Tab 一键调用百度/有道/Google/DeepSeek 翻译；v2.5.2 新增 |

#### 插件管理页

后台 **系统 → 插件管理**（权限 `system:plugins_manage`）。列出全部已发现插件，导入失败的标红显示错误栈；启用/禁用写入审计日志。

#### 上传 / 卸载 / 打包下载

- **上传**：`.zip/.tar.gz/.tgz`，8 层校验后解压至 `plugins/`；失败零写入。
- **下载**：打包 zip，可在其他站点直接上传复用；写入导出审计。
- **卸载**：验证码确认后物理删除目录；内置/启用中不可卸载；**数据表保留**。
