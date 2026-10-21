# 数据库管理指南

NapGram Web 控制台内置数据库管理功能，用于查看表结构、浏览数据和执行 SQL。

> ⚠️ 数据库管理直接操作生产数据。仅限可信管理员使用，操作前请备份。

## 访问方式

1. 登录 Web 控制台：`http://<host>:8080/`
2. 打开「数据库管理」
3. 或直接访问：`http://<host>:8080/admin/database`

## 功能

### 表列表

左侧按字母排序列出当前 schema 的表，例如：

- `AdminAuditLog`、`AdminSession`、`AdminUser`
- `AccessToken`、`GlobalConfig`
- `Instance`、`QqBot`、`ForwardPair`
- `Message`、`ForwardMultiple`
- `QQRequest`、`AutomationRule`、`RequestStatistics`
- `UserPermissions`、`CommandPermissions`、`PermissionAuditLogs`
- 其他业务表

支持通过 `schema` 参数切换非 `public` schema。

### 数据浏览

- 分页显示（默认每页 50 条，最大 200 条）
- 支持按列排序
- 支持编辑/删除单行记录
- BigInt 以字符串显示，JSON 字段格式化显示

### SQL 查询

- 编辑器支持语法高亮
- 默认只读模式：仅允许 `SELECT`
- 禁止 `DROP`、`TRUNCATE`、`ALTER`、`CREATE`
- 返回结果以 JSON 展示

示例：

```sql
SELECT id, "qqRoomId", "tgChatId", "forwardMode"
FROM "ForwardPair"
WHERE "instanceId" = 1
ORDER BY id DESC
LIMIT 10;
```

> 注意：自定义 SQL 会以原文执行，系统只做只读与危险关键字检查，并非参数化查询。不要粘贴不可信 SQL。

### 编辑与删除

- 主键 `id` 不可修改
- 外键字段必须是已存在的关联 ID
- JSON 字段需要合法 JSON
- 删除不可恢复

## 安全

- 路由需要管理认证，并检查 `database:read` / `database:write` 权限
- 查询、更新、删除操作写入 `AdminAuditLog`
- 审计字段包括操作者、表名、记录 ID、SQL/字段、IP、User-Agent

查看审计日志：

```sql
SELECT * FROM "AdminAuditLog"
WHERE action LIKE 'database_%'
ORDER BY "createdAt" DESC;
```

## 常见问题

| 错误 | 原因 | 解决 |
|---|---|---|
| 只读模式下仅允许 SELECT 查询 | 执行了非 SELECT | 改为 SELECT |
| relation does not exist | 表名错误或 schema 不对 | 确认表名大小写与 schema |
| column does not exist | 列名错误 | PostgreSQL 标识符用双引号 |
| 保存失败 | 违反外键/唯一约束或类型错误 | 检查关联记录与字段类型 |

## 相关文档

- [数据库管理 API](API-Admin-Database)
- [数据库模型](Reference-Database-Schema)
- [备份与恢复](Operations-Backup-Restore)
- [安全策略](Operations-Security)
