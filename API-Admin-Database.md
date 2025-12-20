# 数据库管理 API

数据库管理功能允许管理员通过 Web 界面查看、查询和编辑 PostgreSQL 数据库。

> ⚠️ **安全警告**
> 
> 数据库管理功能具有高风险，仅限可信管理员使用。所有操作都会记录到审计日志。

## 端点列表

### 获取所有表名

```http
GET /api/admin/database/tables
Authorization: Bearer <token>
```

**响应示例**：
```json
{
  "success": true,
  "data": [
    "AdminAuditLog",
    "AdminSession",
    "AdminUser",
    "ForwardPair",
    "Instance",
    "Message",
    "QqBot"
  ]
}
```

---

### 获取表结构

```http
GET /api/admin/database/tables/:tableName/schema
Authorization: Bearer <token>
```

**响应示例**：
```json
{
  "success": true,
  "data": [
    {
      "column_name": "id",
      "data_type": "integer",
      "is_nullable": "NO",
      "column_default": "nextval('ForwardPair_id_seq'::regclass)"
    },
    {
      "column_name": "qqRoomId",
      "data_type": "bigint",
      "is_nullable": "NO",
      "column_default": null
    }
  ]
}
```

---

### 查询表数据（分页）

```http
GET /api/admin/database/tables/:tableName/data?page=1&pageSize=50&sortBy=id&sortOrder=DESC
Authorization: Bearer <token>
```

**查询参数**：
- `page`：页码（默认 1）
- `pageSize`：每页记录数（默认 50，最大 200）
- `sortBy`：排序字段（可选）
- `sortOrder`：排序方向 `ASC` 或 `DESC`（默认 ASC）

**响应示例**：
```json
{
  "success": true,
  "data": {
    "rows": [
      {
        "id": 1,
        "qqRoomId": "123456789",
        "tgChatId": "-1001234567890",
        "instanceId": 1
      }
    ],
    "total": 42,
    "page": 1,
    "pageSize": 50
  }
}
```

---

### 执行 SQL 查询

```http
POST /api/admin/database/query
Authorization: Bearer <token>
Content-Type: application/json

{
  "sql": "SELECT * FROM \"ForwardPair\" WHERE instanceId = 1 LIMIT 10",
  "readOnly": true
}
```

**请求体**：
- `sql`：SQL 查询语句
- `readOnly`：只读模式（默认 `true`），为 `true` 时仅允许 `SELECT` 查询

**响应示例**：
```json
{
  "success": true,
  "data": [
    { "id": 1, "qqRoomId": "123456789", "tgChatId": "-1001234567890" }
  ]
}
```

**错误示例**：
```json
{
  "success": false,
  "error": "只读模式下仅允许 SELECT 查询"
}
```

---

### 更新记录

```http
PUT /api/admin/database/tables/:tableName/rows/:id
Authorization: Bearer <token>
Content-Type: application/json

{
  "forwardMode": "11",
  "flags": 1
}
```

**响应示例**：
```json
{
  "success": true
}
```

---

### 删除记录

```http
DELETE /api/admin/database/tables/:tableName/rows/:id
Authorization: Bearer <token>
```

**响应示例**：
```json
{
  "success": true
}
```

---

## 安全机制

### 1. 认证与授权

所有数据库管理端点都需要通过 `authMiddleware` 验证管理员身份。

### 2. SQL 注入防护

- 使用 Prisma 的参数化查询（`$1`, `$2` 占位符）
- 表名通过白名单验证（仅允许 `public` schema 中的表）
- 禁止执行危险 SQL 关键字（`DROP`, `TRUNCATE`, `ALTER`, `CREATE`）

### 3. 审计日志

所有数据库操作都会记录到 `AdminAuditLog` 表：

| 字段 | 说明 |
|------|------|
| `action` | `database_query` / `database_update` / `database_delete` |
| `resource` | 表名 |
| `resourceId` | 记录 ID（更新/删除操作） |
| `details` | 执行的 SQL 或更新的字段 |
| `ipAddress` | 操作者 IP |
| `userAgent` | 用户代理 |

### 4. 只读模式

SQL 查询执行器默认开启只读模式，阻止所有非 `SELECT` 查询。

---

## Web 控制台使用

访问 `http://<host>:8080/admin/database` 进入数据库管理界面。

**界面功能**：
- 📋 左侧表列表导航
- 📊 中间数据表格（支持分页、排序）
- 💻 SQL 查询执行器（Monaco Editor）
- ✏️ 行内编辑和删除

**快捷操作**：
1. 点击左侧表名查看数据
2. 点击"编辑"按钮修改记录
3. 切换到"SQL 查询"标签执行自定义查询

---

## 示例代码

### 使用 curl 查询表数据

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" \
  "http://localhost:8080/api/admin/database/tables/ForwardPair/data?page=1&pageSize=10"
```

### 执行 SQL 查询

```bash
curl -X POST \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"sql":"SELECT COUNT(*) FROM \"Message\"","readOnly":true}' \
  "http://localhost:8080/api/admin/database/query"
```

---

## 相关文档

- [数据库模型](Reference-Database-Schema)
- [认证 API](API-Auth)
- [审计日志](API-Admin-Settings#审计日志)
