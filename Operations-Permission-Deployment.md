# 权限管理系统 - 部署指南

本文档提供权限管理系统的完整部署说明，包括数据库迁移、插件安装和配置步骤。

## 📋 前置要求

- ✅ NapGram v0.1.5 或更高版本
- ✅ PostgreSQL 数据库
- ✅ Docker (可选，用于数据库迁移)
- ✅ 管理员权限（ADMIN_QQ 或 ADMIN_TG）

---

## 🚀 部署步骤

### 第一步：数据库迁移

权限管理系统需要在数据库中创建3个表。

#### 方法1：使用迁移脚本（推荐）

```bash
cd /path/to/NapGram-packages/plugins/admin/permission-management
./migrate-permissions.sh
```

脚本会自动检测并使用docker或psql执行迁移。

#### 方法2：使用Docker手动执行

```bash
docker run --rm -i postgres:15 psql $DATABASE_URL <  src/database/migrations/001_initial.sql
```

#### 方法3：使用psql直接执行

```bash
psql $DATABASE_URL -f src/database/migrations/001_initial.sql
```

#### 方法4：在数据库管理工具中手动执行

1. 打开数据库管理工具（如pgAdmin, DBeaver）
2. 连接到PostgreSQL数据库
3. 打开并执行 `src/database/migrations/001_initial.sql` 文件

#### 验证迁移

执行以下SQL验证表是否创建成功：

```sql
-- 检查表是否存在
SELECT table_name 
FROM information_schema.tables 
WHERE table_schema = 'public' 
  AND table_name IN ('UserPermissions', 'CommandPermissions', 'PermissionAuditLogs');

-- 检查默认数据
SELECT "commandName", "requiredLevel" 
FROM "CommandPermissions" 
WHERE "instanceId" = 0;
```

预期结果：
- 应该返回3个表名
- 应该返回14条默认命令配置记录

---

### 第二步：编译插件

```bash
cd /path/to/NapGram-packages/plugins/admin/permission-management

# 安装依赖
pnpm install

# 编译插件
pnpm build
```

验证编译成功：
```bash
ls -la dist/
# 应该看到 index.mjs 和其他编译后的文件
```

---

### 第三步：启用插件

#### 通过Web控制台启用

1. 访问 NapGram Web 控制台
2. 进入「插件管理」页面
3. 找到「权限管理」插件
4. 点击「启用」按钮
5. 配置插件选项（可选）
6. 保存并重启（如需要）

#### 通过配置文件启用（高级）

编辑实例配置文件，添加插件：

```json
{
  "plugins": {
    "permission-management": {
      "enabled": true,
      "config": {
        "enableAuditLog": true,
        "defaultLevel": 3,
        "cacheEnabled": true,
        "cacheExpireMinutes": 60,
        "auditLogRetentionDays": 90
      }
    }
  }
}
```

---

### 第四步：配置环境变量

在 `.env` 文件中设置系统管理员：

```env
# 超级管理员（拥有最高权限）
ADMIN_QQ=你的QQ号
ADMIN_TG=你的Telegram用户ID
```

> 💡 **提示**: 超级管理员拥有所有权限，请妥善保管这些凭证。

---

### 第五步：测试权限系统

#### 1. 检查自己的权限

在 Telegram 或 QQ 中发送：
```
/permission check
```

预期输出：
```
🔍 您的权限等级: 超级管理员 (0)
```

#### 2. 授予测试权限

```bash
# 授予某人版主权限（30天）
/permission grant tg:u:123456789 2 30 测试版主

# 查看权限列表
/permission list
```

#### 3. 测试命令权限

```bash
# 测试普通用户命令
/help

# 测试版主命令
/rm

# 测试管理员命令
/bind 123456789
```

---

## ⚙️ 配置选项

### 插件配置参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enableAuditLog` | boolean | true | 是否启用审计日志 |
| `defaultLevel` | number | 3 | 默认权限等级（0-4） |
| `cacheEnabled` | boolean | true | 是否启用权限缓存 |
| `cacheExpireMinutes` | number | 60 | 缓存过期时间（分钟） |
| `auditLogRetentionDays` | number | 90 | 审计日志保留天数 |

### 推荐配置

**生产环境**:
```json
{
  "enableAuditLog": true,
  "defaultLevel": 3,
  "cacheEnabled": true,
  "cacheExpireMinutes": 60,
  "auditLogRetentionDays": 90
}
```

**开发环境**:
```json
{
  "enableAuditLog": true,
  "defaultLevel": 3,
  "cacheEnabled": false,  // 禁用缓存以便调试
  "cacheExpireMinutes": 5,
  "auditLogRetentionDays": 7
}
```

---

## 🔧 故障排查

### 问题1：迁移脚本失败

**错误**: `psql: command not found`

**解决方案**:
- 安装 PostgreSQL 客户端工具
- 或使用Docker方法执行迁移

**错误**: `connection refused`

**解决方案**:
1. 检查 DATABASE_URL 环境变量是否正确
2. 确认数据库服务正在运行
3. 检查网络连接和防火墙设置

### 问题2：插件未加载

**症状**: `/permission` 命令不可用

**检查步骤**:
1. 确认插件已在Web控制台中启用
2. 检查编译是否成功（dist/目录是否存在）
3. 查看NapGram日志中的错误信息
4. 重启服务

### 问题3：权限不生效

**症状**: 有权限但命令仍被拒绝

**解决方案**:
1. 清除权限缓存（重启服务）
2. 检查数据库中的权限配置
3. 查看审计日志确认权限检查结果
4. 确认用户ID格式正确（`tg:u:` 或 `qq:u:`）

---

## 🔄 升级和维护

### 升级插件

```bash
cd /path/to/NapGram-packages/plugins/admin/permission-management

# 更新代码
git pull

# 重新编译
pnpm build

# 重启服务
pm2 restart napgram
```

### 数据备份

定期备份权限数据：

```bash
# 备份权限表
pg_dump $DATABASE_URL \
  -t UserPermissions \
  -t CommandPermissions \
  -t PermissionAuditLogs \
  > permissions_backup_$(date +%Y%m%d).sql
```

### 数据恢复

```bash
# 恢复权限数据
psql $DATABASE_URL < permissions_backup_20260109.sql
```

### 清理审计日志

```sql
-- 删除90天前的日志
DELETE FROM "PermissionAuditLogs" 
WHERE "createdAt" < NOW() - INTERVAL '90 days';
```

---

## 📊 监控建议

### 关键指标

1. **权限表大小**
   ```sql
   SELECT pg_size_pretty(pg_total_relation_size('UserPermissions'));
   ```

2. **审计日志增长**
   ```sql
   SELECT COUNT(*), DATE("createdAt") 
   FROM "PermissionAuditLogs" 
   GROUP BY DATE("createdAt") 
   ORDER BY DATE DESC 
   LIMIT 7;
   ```

3. **命令执行统计**
   ```sql
   SELECT "commandName", COUNT(*) as count
   FROM "PermissionAuditLogs"
   WHERE "eventType" = 'command_execute'
     AND "createdAt" > NOW() - INTERVAL '24 hours'
   GROUP BY "commandName"
   ORDER BY count DESC;
   ```

### 告警设置

建议设置以下告警：
- 权限表异常增长
- 大量权限拒绝事件
- 超级管理员权限变更
- 数据库连接失败

---

## 🔒 安全建议

### 部署安全检查清单

- [ ] 数据库使用强密码
- [ ] DATABASE_URL 包含在 `.env` 中（不提交到版本控制）
- [ ] 限制数据库访问IP白名单
- [ ] 启用数据库SSL连接
- [ ] 定期备份权限数据
- [ ] 设置审计日志自动归档
- [ ] 限制超级管理员数量（建议1-2个）
- [ ] 启用两步验证（如果平台支持）

---

## 📚 相关文档

- [权限管理系统 - 使用指南](Guide-Permission-System)
- [权限管理系统 - 开发指南](Dev-Permission-System)
- [插件系统](Guide-Plugin-System)
- [数据库管理](Guide-Database-Management)

---

## 💬 获取帮助

如果遇到问题：

1. 查看[故障排查](#故障排查)部分
2. 检查[NapGram日志](Guide-Troubleshooting)
3. 访问[GitHub Issues](https://github.com/NapGram/NapGram/issues)
4. 加入社区讨论群

---

**文档版本**: v1.0.0  
**最后更新**: 2026-01-09  
**适用于**: NapGram v0.1.5+
