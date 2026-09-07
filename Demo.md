# 演示数据与行业主题

### 演示数据与行业主题

| 选项 | 生成内容 | 自动主题 |
| --- | --- | --- |
| 不生成 | 空站点 | default |
| 制造业 | 产品中心、新闻中心等栏目 + 文章 + 碎片 + 友链 + 演示图 | manufacturing |
| 服务业 | 服务项目、客户案例等栏目 + 文章 + 碎片 + 友链 + 演示图 | service |
| Manufacturing (EN) | 全英文栏目/文章/产品/轮播/友链/表单，自动启用 i18n | manufacturing_en |
| English Default | 空白站，自动启用 i18n | default_en |

> 演示数据由 `app/utils/bootstrap.py` 生成，每次生成前先清理旧数据；插件演示数据由各插件 `generate_demo_data` 钩子自行生成。

<!-- ==================== 第二篇：使用指南 ==================== -->