# 权限管理系统

NapGram 权限管理系统提供了企业级的多级权限控制，支持灵活的命令和用户权限管理。

## 目录

- [系统概述](#系统概述)
- [权限等级](#权限等级)
- [系统架构](#系统架构)
- [快速开始](#快速开始)
- [命令行管理](#命令行管理)
- [Web 管理界面](#web-管理界面)
- [数据库设计](#数据库设计)
- [开发指南](#开发指南)
- [最佳实践](#最佳实践)

---

## 系统概述

权限管理系统是 NapGram 的核心安全功能，提供：

✅ **多级权限控制** - 支持 5 个权限等级（超级管理员、管理员、版主、用户、访客）  
✅ **灵活的命令权限配置** - 每个命令可以设置不同的权限要求  
✅ **用户权限管理** - 可以为不同用户授予不同的权限  
✅ **双重管理界面** - 支持命令行和 Web 两种管理方式  
✅ **完整的审计日志** - 记录所有权限变更和命令执行  
✅ **插件兼容** - 支持插件命令的权限控制

---

## 权限等级

### 权限等级定义

| 等级 | 数值 | 名称 | 英文 | 图标 |
|-----|------|------|------|-----|
| 0 | `SUPER_ADMIN` | 超级管理员 | Super Administrator | 🔴 |
| 1 | `ADMIN` | 管理员 | Administrator | 🟠 |
| 2 | `MODERATOR` | 版主 | Moderator | 🔵 |
| 3 | `USER` | 普通用户 | User | 🟢 |
| 4 | `GUEST` | 访客 | Guest | ⚪ |

### 权限说明

#### Level 0 - 超级管理员 🔴

**适用对象**: 系统所有者

**权限范围**:
- ✅ 管理所有实例
- ✅ 安装/卸载插件
- ✅ 修改系统配置
- ✅ 管理所有用户权限（包括其他管理员）
- ✅ 执行所有命令

**获得方式**: 通过环境变量 `ADMIN_QQ` 或 `ADMIN_TG` 设置

#### Level 1 - 管理员 🟠

**适用对象**: 实例管理员

**权限范围**:
- ✅ 管理当前实例
- ✅ 配置插件
- ✅ 管理用户权限（仅 MODERATOR 及以下）
- ✅ 绑定/解绑群组
- ✅ 查看统计数据
- ✅ 控制转发开关

**可执行命令**:
```
/bind, /unbind, /forwardon, /forwardoff
/enable_qq_forward, /disable_qq_forward
/enable_tg_forward, /disable_tg_forward
/permission grant, /permission revoke, /permission list
```

#### Level 2 - 版主 🔵

**适用对象**: 群组版主

**权限范围**:
- ✅ 撤回消息
- ✅ 控制转发开关（部分）
- ✅ 查看群组信息
- ✅ 执行 QQ 交互命令

**可执行命令**:
```
/rm, /info, /refresh
/poke, /nick, /mute (如果启用)
```

#### Level 3 - 普通用户 🟢

**适用对象**: 默认用户

**权限范围**:
- ✅ 查看帮助
- ✅ 查看状态
- ✅ 使用基本命令
- ✅ 查看自己的权限

**可执行命令**:
```
/help, /status, /permission check
```

#### Level 4 - 访客 ⚪

**适用对象**: 受限访问用户

**权限范围**:
- ✅ 仅查看帮助

**可执行命令**:
```
/help
```

---

## 系统架构

### 架构图

![权限管理系统架构](images/permission-system-architecture.png)

### 架构说明

系统采用三层架构设计：

#### 1. 展示层 (Presentation Layer)

**命令行界面 (CLI)**
- Telegram 命令接口
- QQ 命令接口
- 支持交互式权限管理

**Web 管理界面 (Web Admin UI)**
- 权限管理页面
- 命令配置页面
- 审计日志页面

#### 2. 服务层 (Service Layer)

**CommandsFeature**
- 命令注册和分发
- 权限检查集成
- 命令执行协调

**PermissionService**
- 权限等级查询
- 权限授予/撤销
- 审计日志记录
- 权限缓存管理

**CommandRegistry**
- 命令注册表
- 命令元数据管理
- 别名处理

**InteractiveStateManager**
- 交互式状态管理
- 会话跟踪

#### 3. 数据层 (Data Layer)

**user_permissions** - 用户权限表
- 存储用户权限配置
- 支持权限过期
- 记录授权信息

**command_permissions** - 命令权限配置表
- 存储命令权限要求
- 支持命令启用/禁用
- 自定义限制规则

**audit_logs** - 审计日志表
- 记录权限变更
- 记录命令执行
- 支持审计追踪

---

## 快速开始

### 1. 数据库迁移

首次使用需要创建权限相关的数据库表：

```sql
-- user_permissions 表
CREATE TABLE user_permissions (
  id SERIAL PRIMARY KEY,
  user_id VARCHAR(100) NOT NULL,
  instance_id INTEGER NOT NULL DEFAULT 0,
  permission_level INTEGER NOT NULL DEFAULT 3,
  custom_permissions JSONB DEFAULT '{}',
  granted_by VARCHAR(100),
  granted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP,
  note TEXT,
  UNIQUE(user_id, instance_id)
);

-- command_permissions 表
CREATE TABLE command_permissions (
  id SERIAL PRIMARY KEY,
  command_name VARCHAR(100) NOT NULL,
  instance_id INTEGER NOT NULL DEFAULT 0,
  required_level INTEGER NOT NULL DEFAULT 3,
  require_owner BOOLEAN DEFAULT FALSE,
  enabled BOOLEAN DEFAULT TRUE,
  restrictions JSONB DEFAULT '{}',
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(command_name, instance_id)
);

-- permission_audit_logs 表
CREATE TABLE permission_audit_logs (
  id SERIAL PRIMARY KEY,
  event_type VARCHAR(50) NOT NULL,
  operator_id VARCHAR(100),
  target_user_id VARCHAR(100),
  instance_id INTEGER,
  command_name VARCHAR(100),
  details JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 创建索引
CREATE INDEX idx_user_permissions_user_id ON user_permissions(user_id);
CREATE INDEX idx_user_permissions_instance_id ON user_permissions(instance_id);
CREATE INDEX idx_command_permissions_command_name ON command_permissions(command_name);
CREATE INDEX idx_audit_logs_event_type ON permission_audit_logs(event_type);
CREATE INDEX idx_audit_logs_created_at ON permission_audit_logs(created_at);
```

### 2. 配置环境变量

在 `.env` 文件中设置系统管理员：

```env
# 超级管理员（拥有最高权限）
ADMIN_QQ=123456789
ADMIN_TG=987654321
```

### 3. 授予首个管理员

启动系统后，使用超级管理员账号授予其他用户权限：

```bash
# 在 Telegram 中
/permission grant tg:u:111222333 1
# ✅ 已授予 tg:u:111222333 管理员权限
```

---

## 命令行管理

### 权限管理命令

#### `/permission grant` - 授予权限

**语法**:
```
/permission grant <用户ID> <权限等级> [过期天数] [备注]
```

**参数说明**:
- `用户ID`: 格式为 `tg:u:123456` 或 `qq:u:789012`
- `权限等级`: 0-4 的数字，对应不同权限等级
- `过期天数`: 可选，权限有效天数
- `备注`: 可选，授权说明

**示例**:
```bash
# 授予永久管理员权限
/permission grant tg:u:123456789 1

# 授予 30 天临时版主权限
/permission grant qq:u:987654321 2 30

# 带备注的授权
/permission grant tg:u:111222333 2 90 负责技术群管理
```

#### `/permission revoke` - 撤销权限

**语法**:
```
/permission revoke <用户ID>
```

**示例**:
```bash
/permission revoke tg:u:123456789
# ✅ 已撤销 tg:u:123456789 的权限
```

#### `/permission list` - 查看权限列表

**语法**:
```
/permission list
```

**输出示例**:
```
📋 权限列表:

• tg:u:123456789: 管理员 (永久)
• qq:u:987654321: 版主 (过期: 2024/12/31)
• tg:u:111222333: 版主 (过期: 2024/03/31)
```

#### `/permission check` - 检查权限

**语法**:
```
/permission check [用户ID]
```

**示例**:
```bash
# 查看自己的权限
/permission check
# 🔍 您的权限等级: 管理员 (1)

# 查看其他用户的权限（需要管理员权限）
/permission check tg:u:123456789
# 🔍 tg:u:123456789 的权限等级: 版主 (2)
```

### 用户ID格式

#### Telegram 用户
```
格式: tg:u:<user_id>
示例: tg:u:123456789
```

获取方式：
1. 使用 `/info` 命令回复用户消息
2. 使用 @userinfobot
3. 在管理界面查看日志

#### QQ 用户
```
格式: qq:u:<qq_number>
示例: qq:u:987654321
```

获取方式：
1. QQ 号码即为用户 ID
2. 使用 `/info` 命令查看

---

## Web 管理界面

### 访问方式

访问 NapGram Web 控制台：`http://<host>:8080/admin/permissions`

### 权限管理页面

**功能**:
- 📋 查看所有用户权限
- ➕ 添加新权限
- ✏️ 编辑现有权限
- 🗑️ 撤销权限
- 🔍 搜索和过滤

**操作步骤**:

1. **添加权限**
   - 点击「添加权限」按钮
   - 输入用户 ID（如 `tg:u:123456`）
   - 选择权限等级
   - 设置过期时间（可选）
   - 填写备注
   - 点击「确定」

2. **编辑权限**
   - 在列表中找到目标用户
   - 点击「编辑」按钮
   - 修改权限配置
   - 点击「保存」

3. **撤销权限**
   - 在列表中找到目标用户
   - 点击「撤销」按钮
   - 确认操作

### 命令配置页面

**功能**:
- 📋 查看所有命令
- ⚙️ 配置命令权限
- 🔄 启用/禁用命令
- 📊 查看命令使用统计

**操作步骤**:

1. **配置命令权限**
   - 在命令列表中找到目标命令
   - 点击「配置」按钮
   - 设置所需权限等级
   - 设置是否需要实例所有者
   - 启用或禁用该命令
   - 点击「保存」

### 审计日志页面

**功能**:
- 📜 查看权限变更记录
- 📜 查看命令执行记录
- 🔍 按时间范围筛选
- 🔍 按事件类型过滤
- 📥 导出日志

**日志类型**:
- `grant` - 权限授予
- `revoke` - 权限撤销
- `command_execute` - 命令执行
- `command_deny` - 命令拒绝

---

## 数据库设计

### 表结构

#### user_permissions - 用户权限表

| 字段 | 类型 | 说明 |
|-----|------|------|
| id | SERIAL | 主键 |
| user_id | VARCHAR(100) | 用户标识（tg:u:xxx 或 qq:u:xxx） |
| instance_id | INTEGER | 实例 ID（0 表示全局） |
| permission_level | INTEGER | 权限等级（0-4） |
| custom_permissions | JSONB | 自定义权限（可扩展） |
| granted_by | VARCHAR(100) | 授权人 |
| granted_at | TIMESTAMP | 授权时间 |
| expires_at | TIMESTAMP | 过期时间（NULL 表示永久） |
| note | TEXT | 备注 |

**索引**:
- `UNIQUE(user_id, instance_id)` - 防止重复授权
- `INDEX(user_id)` - 加速用户查询
- `INDEX(instance_id)` - 加速实例查询

#### command_permissions - 命令权限配置表

| 字段 | 类型 | 说明 |
|-----|------|------|
| id | SERIAL | 主键 |
| command_name | VARCHAR(100) | 命令名称 |
| instance_id | INTEGER | 实例 ID（0 表示全局） |
| required_level | INTEGER | 所需权限等级 |
| require_owner | BOOLEAN | 是否需要实例所有者 |
| enabled | BOOLEAN | 是否启用 |
| restrictions | JSONB | 自定义限制 |
| updated_at | TIMESTAMP | 更新时间 |

**索引**:
- `UNIQUE(command_name, instance_id)` - 防止重复配置
- `INDEX(command_name)` - 加速命令查询

#### permission_audit_logs - 审计日志表

| 字段 | 类型 | 说明 |
|-----|------|------|
| id | SERIAL | 主键 |
| event_type | VARCHAR(50) | 事件类型 |
| operator_id | VARCHAR(100) | 操作者 |
| target_user_id | VARCHAR(100) | 目标用户 |
| instance_id | INTEGER | 实例 ID |
| command_name | VARCHAR(100) | 命令名称 |
| details | JSONB | 详情 |
| created_at | TIMESTAMP | 时间戳 |

**索引**:
- `INDEX(event_type)` - 按事件类型查询
- `INDEX(created_at)` - 按时间查询

### 查询示例

#### 查询用户权限
```sql
SELECT * FROM user_permissions 
WHERE user_id = 'tg:u:123456789' 
  AND instance_id = 1;
```

#### 查询命令配置
```sql
SELECT * FROM command_permissions 
WHERE command_name = 'bind' 
  AND instance_id = 1;
```

#### 查询审计日志
```sql
SELECT * FROM permission_audit_logs 
WHERE event_type = 'grant' 
  AND created_at > NOW() - INTERVAL '7 days'
ORDER BY created_at DESC;
```

---

## 开发指南

### 在插件中使用权限系统

#### 注册带权限的命令

```typescript
import { PermissionLevel } from '@napgram/feature-kit'

// 在插件的 setup() 方法中
ctx.command({
  name: 'my-command',
  description: '我的自定义命令',
  aliases: ['mc'],
  permission: {
    level: PermissionLevel.MODERATOR,  // 需要版主权限
    requireOwner: false,
  },
  handler: async (event, args) => {
    // 权限已由系统自动检查
    await event.reply('命令执行成功！')
  }
})
```

#### 手动检查权限

```typescript
import { PermissionLevel } from '@napgram/feature-kit'

// 获取权限服务
const permissionService = ctx.instance.featureManager.commands.permissionService

// 检查用户权限等级
const userId = `tg:u:${event.sender.userId}`
const level = await permissionService.getPermissionLevel(userId)

if (level <= PermissionLevel.ADMIN) {
  // 用户是管理员或更高权限
  await event.reply('您有管理员权限')
} else {
  await event.reply('您没有足够的权限')
}
```

#### 检查命令权限

```typescript
const permCheck = await permissionService.checkCommandPermission(
  userId,
  'bind',
  PermissionLevel.ADMIN,
  false  // 不要求实例所有者
)

if (!permCheck.allowed) {
  await event.reply(`❌ ${permCheck.reason}`)
  return
}

// 执行命令逻辑
```

### 自定义权限检查

```typescript
ctx.command({
  name: 'advanced-command',
  permission: {
    level: PermissionLevel.USER,
    customCheck: async (userId, instanceId) => {
      // 自定义权限逻辑
      const user = await db.getUser(userId)
      return user.isVIP || user.contributionScore > 100
    }
  },
  handler: async (event, args) => {
    // ...
  }
})
```

---

## 最佳实践

### 1. 权限分配原则

✅ **最小权限原则**
- 只授予用户完成任务所需的最低权限
- 避免过度授权

✅ **临时授权**
- 对临时管理员设置过期时间
- 定期审查权限配置

✅ **明确备注**
- 授权时添加清晰的备注说明
- 记录授权原因和期限

### 2. 安全建议

🔒 **保护超级管理员账号**
- 设置强密码
- 启用两步验证
- 定期更换凭证

🔒 **审计日志监控**
- 定期检查异常操作
- 设置关键操作告警
- 保留足够的日志历史

🔒 **权限定期审查**
- 每月审查权限配置
- 清理无效或过期权限
- 确认管理员活跃状态

### 3. 运维建议

**每周任务**:
- ✅ 检查审计日志异常
- ✅ 审查权限配置变更
- ✅ 清理过期测试数据

**每月任务**:
- ✅ 审查所有用户权限
- ✅ 清理过期权限
- ✅ 归档历史日志

**每季度任务**:
- ✅ 权限系统安全审计
- ✅ 性能优化评估
- ✅ 文档更新

### 4. 故障排查

#### 问题：命令无权限执行

**检查步骤**:
1. 确认用户 ID 格式正确
2. 检查数据库中的权限配置
3. 查看审计日志确认权限检查结果
4. 清除权限缓存并重试

**解决方法**:
```sql
-- 手动授权
INSERT INTO user_permissions (user_id, instance_id, permission_level) 
VALUES ('tg:u:YOUR_ID', 1, 1);
```

#### 问题：权限缓存未更新

**解决方法**:
```bash
# 重启服务
pm2 restart napgram
```

#### 问题：审计日志过多

**清理方法**:
```sql
-- 删除 30 天前的日志
DELETE FROM permission_audit_logs 
WHERE created_at < NOW() - INTERVAL '30 days';
```

---

## 相关文档

- [命令使用指南](Guide-Commands)
- [插件开发指南](Guide-Plugin-Development)
- [数据库管理](Guide-Database-Management)
- [安全策略](Operations-Security)

---

## 更新日志

- **v1.0.0** (2026-01-09) - 初始版本发布
  - 多级权限系统
  - 命令权限配置
  - Web 管理界面
  - 审计日志功能
