# 权限管理系统

权限管理由内置插件 `permission-management` 提供：多级权限、命令权限要求、临时授权与审计日志。

> 当前版本**没有**独立的权限管理 Web 页面；管理通过 `/permission` 命令完成。

## 权限等级

| 等级 | 名称 | 说明 |
|---|---|---|
| 0 | 超级管理员 | 系统所有者（`ADMIN_QQ` / `ADMIN_TG`） |
| 1 | 管理员 | 实例/插件/用户权限管理 |
| 2 | 版主 | 消息与群组管理 |
| 3 | 普通用户 | 默认等级 |
| 4 | 访客 | 受限访问 |

数字越小权限越高。

## 系统所有者

通过环境变量配置：

```env
ADMIN_QQ=123456789
ADMIN_TG=987654321
```

所有者自动拥有 Level 0 权限，且是唯一能授予 Level 0 的角色。

## 数据库

插件首次加载时自动执行 `001_initial.sql`，创建：

- `UserPermissions`：用户权限（`userId`、`instanceId`、`permissionLevel`、`expiresAt`、`note` 等）
- `CommandPermissions`：命令权限要求（`commandName`、`requiredLevel`、`requireOwner`、`enabled`）
- `PermissionAuditLogs`：审计日志

无需手动执行迁移。若数据库账号无建表权限，需要预先创建这些表。

## 命令

命令名：`permission`，别名 `perm`。

### 授予权限

```
/permission grant <用户ID> <等级> [过期天数] [备注]
```

示例：

```bash
# 永久管理员
/permission grant tg:u:123456789 1

# 30 天临时版主
/permission grant qq:u:987654321 2 30

# 带备注
/permission grant tg:u:111222333 2 90 负责技术群管理
```

### 撤销权限

```
/permission revoke <用户ID>
```

### 查看列表

```
/permission list
```

### 检查权限

```
/permission check [用户ID]
```

不填用户 ID 时检查自己。

### 用户 ID 格式

- Telegram：`tg:u:<user_id>`
- QQ：`qq:u:<qq_number>`

## 配置

在 `plugins.yaml` 中配置插件：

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
      systemOwners:
        qq: 123456789
        tg: 987654321
```

支持项：

- `enableAuditLog`：记录审计日志（默认 `true`）
- `defaultLevel`：未授权用户的默认等级（默认 `3`）
- `cacheEnabled`：权限缓存（默认 `true`）
- `cacheExpireMinutes`：缓存过期时间（分钟）；未设置时缓存不会自动过期
- `systemOwners`：覆盖环境变量中的系统所有者

> `auditLogRetentionDays` 目前仅为文档预留，插件不会自动清理历史审计日志；需要时请手动清理。

## 故障排查

- **权限不生效**：确认用户 ID 格式；重载插件以清除缓存（未配置 `cacheExpireMinutes` 时缓存不会自行过期）；检查 `UserPermissions`
- **无法授予 Level 0**：只有系统所有者可以
- **命令被拒绝**：检查 `CommandPermissions` 中该命令的 `requiredLevel` / `enabled`
- **表不存在**：确认插件已成功加载，数据库账号有建表权限

## 相关文档

- [权限系统开发](Dev-Permission-System)
- [权限系统部署](Operations-Permission-Deployment)
- [命令参考](Guide-Commands)
- [数据库管理](Guide-Database-Management)
