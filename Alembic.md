# 数据库迁移 (Alembic)

### 数据库迁移 (Alembic)

v2.4.0 引入 **Flask-Migrate（封装 Alembic）** 统一管理 schema 版本，支持升级/回滚与插件迁移脚本接入。

#### 旧站自动迁移

1. 检测旧库（存在核心表但无 `alembic_version`）
2. 自动 stamp baseline（标记为 `0001`，对应 v2.3.0 schema）
3. 执行增量迁移（`0002` 建搜索索引表 → `0003` 插入搜索设置 → `0004` 加 storage 列）

> v2.3.x → v2.4.0 无需手动操作，覆盖代码后首次启动自动完成。

#### CLI 命令

```
`flask db upgrade          # 升级到最新
flask db downgrade -1     # 回滚一版
flask db current          # 查看当前版本
flask db history          # 查看迁移历史
flask db migrate -m "xxx" # 新建迁移脚本（开发用）`
```

> ⚠️ 生产环境慎用 downgrade；SQLite batch 模式下回滚会重建整表，大表可能耗时较长。

#### 插件迁移钩子

插件通过 `PluginBase.get_migration_files()` 返回 `migrations/versions/` 下脚本路径，核心自动合并到 Alembic `version_locations`：

```
`def get_migration_files(self):
    mig_dir = Path(self.get_plugin_dir()) / 'migrations' / 'versions'
    return sorted(str(p) for p in mig_dir.glob('*.py') if not p.name.startswith('__'))`
```

> 无迁移文件的插件仍由 `db.create_all()` 兜底建表；迁移钩子仅用于表结构变更场景。