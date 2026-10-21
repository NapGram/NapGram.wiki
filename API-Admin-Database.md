# 数据库管理 API

数据库管理接口位于 `packages/utilities/web-interfaces/src/database.ts`，由 `admin-database`（或 `admin-suite`）插件注册。

> ⚠️ 高风险接口，仅限可信管理员。所有操作写入 `AdminAuditLog`。

## 认证与权限

- 管理认证：`Authorization: Bearer <token>` 或 cookie `admin_token`
- 读接口要求 `database:read`
- 写接口要求 `database:write`

## 端点

### 获取 schema 列表

```http
GET /api/admin/database/schemas
```

返回除系统 schema 外的所有 schema。

### 获取表列表

```http
GET /api/admin/database/tables?schema=public
```

**响应**：

```json
{
  "success": true,
  "data": ["AdminAuditLog", "ForwardPair", "Instance", "Message"]
}
```

### 获取表结构

```http
GET /api/admin/database/tables/:tableName/schema?schema=public
```

返回列名、类型、是否可空、默认值、是否主键等。

### 查询表数据（分页）

```http
GET /api/admin/database/tables/:tableName/data?page=1&pageSize=50&sortBy=id&sortOrder=DESC&schema=public
```

**参数**：

- `page`：页码（默认 1）
- `pageSize`：每页条数（默认 50，**最大 200**）
- `sortBy`：排序列（必须是该表真实列）
- `sortOrder`：`ASC` / `DESC`
- `schema`：默认 `public`

**响应**：

```json
{
  "success": true,
  "data": {
    "rows": [{ "id": 1, "qqRoomId": "123456789" }],
    "total": 42,
    "page": 1,
    "pageSize": 50
  }
}
```

### 执行 SQL

```http
POST /api/admin/database/query
Content-Type: application/json

{
  "sql": "SELECT * FROM \"ForwardPair\" WHERE \"instanceId\" = 1 LIMIT 10",
  "readOnly": true
}
```

**规则**：

- `readOnly` 默认 `true`，此时仅允许 `SELECT`
- 始终拒绝包含 `DROP` / `TRUNCATE` / `ALTER` / `CREATE` 的语句
- SQL 以原文执行；系统只做前缀与关键字检查，不提供参数化保护
- 返回 `{ success, data, rowCount }`

**错误示例**：

```json
{ "success": false, "error": "只读模式下仅允许 SELECT 查询" }
```

### 更新记录

```http
PUT /api/admin/database/tables/:tableName/rows/:id?schema=public
Content-Type: application/json

{
  "forwardMode": "11",
  "flags": 1
}
```

- 请求体为「列名 → 新值」
- 主键固定为 `id`
- 表名/列名会做合法标识符校验
- 返回 `{ "success": true }`

### 删除记录

```http
DELETE /api/admin/database/tables/:tableName/rows/:id?schema=public
```

返回 `{ "success": true }`。

## 审计

| 字段 | 说明 |
|---|---|
| `action` | `database_query` / `database_update` / `database_delete` |
| `resource` | 表名 |
| `resourceId` | 记录 ID |
| `details` | SQL 或更新字段 |
| `ipAddress` / `userAgent` | 请求来源 |

## 示例

```bash
curl -H "Authorization: Bearer $ADMIN_TOKEN" \
  "http://localhost:8080/api/admin/database/tables/ForwardPair/data?page=1&pageSize=10"

curl -X POST \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"sql":"SELECT COUNT(*) FROM \"Message\"","readOnly":true}' \
  "http://localhost:8080/api/admin/database/query"
```

## 相关文档

- [数据库管理指南](Guide-Database-Management)
- [数据库模型](Reference-Database-Schema)
- [认证 API](API-Auth)
