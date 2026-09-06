前缀 `/api/v1`，只读端点，供小程序/Headless 前端消费。

## 配置与鉴权

- **总开关**（`api_enable`）：关闭后所有端点返回 404。
- **Token**（`api_token`）：非空时要求请求头 `X-API-Token`。
- **CORS**（`api_cors_origins`）：`*` 或逗号分隔域名。
- **缓存 TTL**（`api_cache_ttl`）：默认 300 秒。

## 统一响应格式

```json
{
  "code": 0,        // 0=成功
  "message": "ok",  // 错误时为中文说明
  "data": ...,      // 成功数据
  "meta": {...}     // 列表分页信息
}
```

## 核心端点

| 端点 | 说明 |
|---|---|
| `GET /api/v1/columns` | 栏目导航树 |
| `GET /api/v1/columns/<slug>` | 栏目详情 |
| `GET /api/v1/columns/<slug>/articles` | 栏目文章分页（`page/per_page/keyword`） |
| `GET /api/v1/articles/<id>` | 文章详情（含 prev/next） |
| `GET /api/v1/banners/<slug>` | 轮播图分组（banner 插件） |
| `GET /api/v1/columns/<slug>/products` | 产品列表（product 插件） |
| `GET /api/v1/products/<id>` | 产品详情（product 插件） |

> **说明：** 第三方插件开发时把端点挂在核心 `api_bp`（`get_api_routes(api_bp)` 钩子），自动享受总开关、鉴权、CORS、缓存与审计。
