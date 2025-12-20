# 数据库管理指南

本指南介绍如何使用 NapGram 的数据库管理功能查看和编辑 PostgreSQL 数据库。

## 概述

数据库管理功能提供了类似 Adminer/phpMyAdmin 的 Web 界面，允许管理员：

- ✅ 浏览所有数据库表
- ✅ 查看表结构和索引
- ✅ 分页查看表数据
- ✅ 执行自定义 SQL 查询
- ✅ 编辑和删除记录

> ⚠️ **重要提示**
> 
> 数据库管理功能直接操作生产数据，请谨慎使用。建议：
> - 仅在必要时使用
> - 操作前备份数据
> - 不要在生产环境执行未经测试的 SQL

---

## 访问方式

1. 登录 NapGram Web 控制台：`http://<host>:8080/`
2. 在左侧导航栏点击"数据库管理"
3. 或直接访问：`http://<host>:8080/admin/database`

---

## 功能介绍

### 1. 表列表浏览

左侧边栏显示所有数据库表（按字母顺序排列）：

- `AdminAuditLog` - 审计日志
- `AdminSession` - 管理员会话
- `AdminUser` - 管理员用户
- `ForwardPair` - 转发配对 ⭐
- `Instance` - 实例
- `Message` - 消息记录 ⭐
- `QqBot` - QQ 机器人配置
- ... 等等

**操作**：点击表名即可查看该表的数据。

---

### 2. 数据表格查看

点击表名后，中间区域显示表数据：

**功能**：
- 📄 分页显示（每页 50 条记录）
- 🔄 支持排序（点击列标题）
- ✏️ 编辑按钮（修改单条记录）
- 🗑️ 删除按钮（删除单条记录）

**提示**：
- 大整数（BigInt）字段显示为字符串
- JSON 字段会自动格式化
- 外键关系暂不显示（未来版本可能支持）

---

### 3. SQL 查询执行器

切换到"SQL 查询"标签可执行自定义查询。

**编辑器特性**：
- 🎨 语法高亮（Monaco Editor，VS Code 同款）
- ⌨️ 智能补全（关键字、表名）
- 🐛 错误提示

**使用步骤**：

1. 在编辑器中输入 SQL：
   ```sql
   SELECT * FROM "ForwardPair" 
   WHERE instanceId = 1 
   ORDER BY id DESC 
   LIMIT 10;
   ```

2. 点击"执行查询"按钮（或按 `Ctrl+Enter`）

3. 查看结果（以 JSON 格式显示）

**限制**：
- 默认只读模式，仅允许 `SELECT` 查询
- 禁止 `DROP`, `TRUNCATE`, `ALTER` 等危险操作
- 单次查询最多返回 1000 行

---

### 4. 编辑记录

**步骤**：

1. 在数据表格中找到要编辑的行
2. 点击"编辑"按钮
3. 在弹出的对话框中修改字段值
4. 点击"保存"确认

**注意事项**：
- 主键（`id`）不可修改
- 外键字段需要输入有效的关联 ID
- JSON 字段需要输入合法的 JSON 字符串
- 必填字段不能为空

---

### 5. 删除记录

**步骤**：

1. 在数据表格中找到要删除的行
2. 点击"删除"按钮
3. 在确认对话框中点击"确定"

> ⚠️ **危险操作**：删除操作不可恢复，请谨慎操作！

---

## 常见使用场景

### 场景 1：查看特定实例的转发配对

```sql
SELECT 
  id, 
  "qqRoomId", 
  "tgChatId", 
  "forwardMode", 
  flags 
FROM "ForwardPair" 
WHERE "instanceId" = 1;
```

### 场景 2：统计消息数量

```sql
SELECT 
  "instanceId", 
  COUNT(*) as message_count 
FROM "Message" 
GROUP BY "instanceId";
```

### 场景 3：查看最近的审计日志

```sql
SELECT 
  "action", 
  "resource", 
  "createdAt", 
  "ipAddress" 
FROM "AdminAuditLog" 
ORDER BY "createdAt" DESC 
LIMIT 20;
```

### 场景 4：清理过期的闪照记录

```sql
SELECT * FROM "FlashPhoto" 
WHERE id IN (
  SELECT "flashPhotoId" 
  FROM "FlashPhotoView" 
  GROUP BY "flashPhotoId" 
  HAVING COUNT(*) > 10
);
```

---

## 安全性

### 审计日志

所有数据库操作都会记录到 `AdminAuditLog` 表，包括：

- 执行的 SQL 查询
- 修改的表和记录 ID
- 操作者信息（用户 ID、IP、User-Agent）
- 操作时间戳

**查看审计日志**：

```sql
SELECT * FROM "AdminAuditLog" 
WHERE action LIKE 'database_%' 
ORDER BY "createdAt" DESC;
```

### 权限控制

数据库管理功能要求：
- 必须登录（有效的管理员 token）
- （可选）如果启用，需要 `canManageDatabase` 权限

### SQL 注入防护

- 所有查询使用参数化（Prisma）
- 表名通过白名单验证
- 禁止执行危险的 DDL/DCL 语句

---

## 故障排查

### 问题 1：无法访问数据库管理页面

**原因**：权限不足或未登录

**解决**：
1. 确认已登录（检查浏览器 Cookie）
2. 确认使用的 token 有管理员权限
3. 检查控制台错误日志

---

### 问题 2：SQL 查询返回错误

**常见错误**：

| 错误信息 | 原因 | 解决 |
|---------|------|------|
| "只读模式下仅允许 SELECT 查询" | 执行了非 SELECT 语句 | 修改为 SELECT 查询 |
| "Table not found" | 表名不存在或拼写错误 | 检查表名（区分大小写） |
| "column does not exist" | 列名错误 | 使用双引号包裹列名：`"columnName"` |

**提示**：PostgreSQL 对标识符区分大小写，建议使用双引号包裹表名和列名。

---

### 问题 3：编辑保存失败

**原因**：
- 违反外键约束
- 违反唯一约束
- 数据类型不匹配

**解决**：
1. 检查错误消息中的详细信息
2. 确认外键引用的记录存在
3. 确认唯一字段值不重复
4. 确认数据类型正确（如 BigInt 需要输入数字字符串）

---

## 最佳实践

1. **谨慎操作生产数据**
   - 优先在测试环境验证
   - 操作前备份重要数据

2. **使用事务（仅限 SQL 查询）**
   ```sql
   BEGIN;
   UPDATE "GlobalConfig" SET value = 'new_value' WHERE key = 'test_key';
   -- 检查结果
   SELECT * FROM "GlobalConfig" WHERE key = 'test_key';
   -- 如果正确则提交，否则回滚
   COMMIT; -- 或 ROLLBACK;
   ```

3. **定期查看审计日志**
   - 检查异常操作
   - 追溯数据变更历史

4. **避免查询大表全量数据**
   - 使用 `LIMIT` 限制结果集
   - 添加 `WHERE` 条件过滤

---

## 相关文档

- [数据库管理 API](API-Admin-Database)
- [数据库模型](Reference-Database-Schema)
- [备份与恢复](Operations-Backup-Restore)
- [安全配置](Operations-Security)
