# 数据库模型概览

Schema 定义：`packages/clients/database/src/schema/main.ts`（Drizzle ORM）。
迁移文件：`main/tools/drizzle/*.sql`。

## 核心业务表

| 表 | 说明 |
|---|---|
| `Instance` | 实例 |
| `QqBot` | QQ Bot 配置（`napcat` / `qqofficial`） |
| `Session` | 会话 |
| `Entity` | 实体（用户/群等） |
| `ForwardPair` | 配对（QQ ↔ TG），含方向/昵称/命令策略 |
| `Message` | 消息映射（撤回、查询、统计） |
| `ForwardMultiple` | 合并转发索引 |
| `File` | 文件记录 |
| `FlashPhoto` / `FlashPhotoView` | 闪照及查看记录 |
| `AvatarCache` | 头像缓存 |

## 管理后台

| 表 | 说明 |
|---|---|
| `AdminUser` | 管理员账号 |
| `AdminSession` | 管理员会话 |
| `AccessToken` | 独立访问 token |
| `AdminAuditLog` | 审计日志 |
| `GlobalConfig` | 全局配置键值 |

## 请求处理与自动化

| 表 | 说明 |
|---|---|
| `QQRequest` | 好友/加群请求 |
| `AutomationRule` | 自动化审批/拒绝规则 |
| `RequestStatistics` | 请求统计 |

## 权限管理（插件）

| 表 | 说明 |
|---|---|
| `UserPermissions` | 用户权限（支持过期时间） |
| `CommandPermissions` | 命令权限要求 |
| `PermissionAuditLogs` | 权限审计日志 |

权限表由 `permission-management` 插件首次加载时自动创建。

## 迁移

- 容器启动时自动执行 Drizzle 迁移
- 手动执行：
  ```bash
  DATABASE_URL=... bun main/node_modules/.bin/drizzle-kit migrate \
    --config main/tools/drizzle.config.ts
  ```
- `0000_*` 为 Prisma → Drizzle 的幂等过渡迁移

## 相关文档

- [数据库管理指南](Guide-Database-Management)
- [数据库管理 API](API-Admin-Database)
- [升级与迁移](Operations-Upgrade)
