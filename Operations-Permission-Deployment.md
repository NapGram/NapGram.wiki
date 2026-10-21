# 权限管理系统 - 部署指南

权限管理由内置插件 `permission-management` 提供，随 NapGram 启动自动加载。

## 前置要求

- NapGram（含内置 `permission-management` 插件）
- PostgreSQL
- 数据库账号具备建表权限（插件首次加载会自动建表）
- 可选：`ADMIN_QQ` / `ADMIN_TG` 指定系统所有者

## 部署步骤

### 第一步：确认插件启用

`permission-management` 在 `packages/builtins/src/index.ts` 中默认启用，无需额外安装。

如需在 `plugins.yaml` 中显式声明或覆盖配置：

```yaml
plugins:
  - id: permission-management
    module: ./permission-management/2.0.1/index.js
    enabled: true
    config:
      enableAuditLog: true
      defaultLevel: 3
      cacheEnabled: true
      cacheExpireMinutes: 60
```

### 第二步：配置系统所有者

```env
ADMIN_QQ=123456789
ADMIN_TG=987654321
```

重启 NapGram 生效。

### 第三步：启动并观察日志

插件加载时会检查三张表是否存在；不存在则自动执行 `001_initial.sql`：

```text
Running database migration for permission management...
Database migration completed successfully
Permission Management Plugin initialized successfully
```

### 第四步：验证

在 TG 或 QQ 中发送：

```bash
/permission check
/permission list
```

能看到自己的权限等级即表示插件工作正常。

如需手动验证表：

```sql
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
  AND table_name IN ('UserPermissions', 'CommandPermissions', 'PermissionAuditLogs');

SELECT "commandName", "requiredLevel", "enabled"
FROM "CommandPermissions"
WHERE "instanceId" = 0
ORDER BY "commandName";
```

## 配置项

- `enableAuditLog`：审计日志（默认 `true`）
- `defaultLevel`：默认等级（默认 `3`）
- `cacheEnabled` / `cacheExpireMinutes`：权限缓存
- `systemOwners`：覆盖环境变量中的所有者

## 常见问题

### 表创建失败

- 检查数据库账号是否有 `CREATE` 权限
- 检查插件日志中的 SQL 错误
- 可手动执行插件包内 `dist/database/migrations/001_initial.sql`

### 权限不生效

- 确认用户 ID 格式为 `tg:u:<id>` / `qq:u:<id>`
- 重载插件以清除缓存（缓存未设置过期时间时不会自动失效）
- 检查 `UserPermissions` 表

### 无法授予超级管理员

只有 `ADMIN_QQ` / `ADMIN_TG` 指定的系统所有者可以授予 Level 0。

## 相关文档

- [权限管理系统](Guide-Permission-System)
- [权限系统开发](Dev-Permission-System)
- [插件运维配置](Operations-Plugins)
