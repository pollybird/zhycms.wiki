# CMS 标识与网站标识

### CMS 标识与网站标识

| 概念 | 显示位置 | 来源 | 可否修改 |
| --- | --- | --- | --- |
| CMS 名称 | 后台顶栏 / 登录页 | `Setting.CMS_NAME` 常量 | ❌ 不可改 |
| 后台版权 | 后台底部 | `Setting.CMS_COPYRIGHT` 常量 | ❌ 不可改 |
| 网站名称 | 前台导航 / 首页 | `Setting 'site_name'` | ✅ 网站设置可改 |
| 前台版权 | 前台底部 | `Setting 'footer_copyright'` | ✅ 网站设置可改 |

> 后台模板用 `cms_name` / `cms_copyright`；前台模板用 `site_settings.site_name` / `site_settings.footer_copyright`，不得混用。