# 权限管理系统 - 开发指南

本文档详细说明如何在插件和应用中使用权限管理系统，包括API使用、最佳实践和示例代码。

## 📚 目录

- [概述](#概述)
- [核心概念](#核心概念)
- [在插件中使用](#在插件中使用)
- [API参考](#api参考)
- [最佳实践](#最佳实践)
- [示例代码](#示例代码)

---

## 概述

权限管理系统提供了完整的权限控制API，允许开发者：

- ✅ 为自定义命令设置权限要求
- ✅ 手动检查用户权限
- ✅ 实现自定义权限逻辑
- ✅ 记录审计日志

---

## 核心概念

### 权限等级

```typescript
enum PermissionLevel {
  SUPER_ADMIN = 0,   // 超级管理员
  ADMIN = 1,         // 管理员
  MODERATOR = 2,     // 版主
  USER = 3,          // 普通用户
  GUEST = 4,         // 访客
}
```

### 用户ID格式

- **Telegram**: `tg:u:<user_id>` （例: `tg:u:123456789`）
- **QQ**: `qq:u:<qq_number>` （例: `qq:u:987654321`）

### 实例ID

- `0` - 全局权限（适用于所有实例）
- `>0` - 特定实例的权限

---

## 在插件中使用

### 基础命令注册

#### 简单权限控制

```typescript
import type { IPluginContext } from '@napgram/sdk'

export default function createPlugin(ctx: IPluginContext) {
  // 注册需要版主权限的命令
  ctx.command({
    name: 'mycommand',
    description: '我的自定义命令',
    permission: {
      level: 2,  // MODERATOR
    },
    handler: async (event, args) => {
      // 权限已由系统自动检查
      await event.reply('命令执行成功！')
    }
  })
}
```

#### 需要所有者权限

```typescript
ctx.command({
  name: 'dangerous-command',
  description: '危险操作',
  permission: {
    level: 1,  // ADMIN
    requireOwner: true,  // 必须是实例所有者
  },
  handler: async (event, args) => {
    await event.reply('所有者操作已执行')
  }
})
```

#### 向后兼容（adminOnly）

```typescript
ctx.command({
  name: 'legacy-command',
  description: '传统命令',
  adminOnly: true,  // 自动映射为 level: 1 (ADMIN)
  handler: async (event, args) => {
    // ...
  }
})
```

---

### 手动权限检查

#### 获取用户权限等级

```typescript
// 获取权限服务
const permService = ctx.getPlugin('permission-management')?.permissionService

if (permService) {
  const userId = `tg:u:${event.sender.userId}`
  const level = await permService.getPermissionLevel(userId)
  
  if (level <= 1) {  // ADMIN或更高
    await event.reply('您是管理员')
  } else {
    await event.reply('您不是管理员')
  }
}
```

#### 检查命令权限

```typescript
const userId = `tg:u:${event.sender.userId}`
const permCheck = await permService.checkCommandPermission(
  userId,
  'bind',        // 命令名
  1,             // 所需等级 (ADMIN)
  false          // 不要求所有者
)

if (!permCheck.allowed) {
  await event.reply(`❌ ${permCheck.reason}`)
  return
}

// 执行命令逻辑
```

---

### 自定义权限检查

#### 实现复杂权限逻辑

```typescript
ctx.command({
  name: 'vip-command',
  permission: {
    level: 3,  // USER
    customCheck: async (userId, instanceId) => {
      // 自定义检查逻辑
      const user = await db.getUser(userId)
      
      // 允许VIP用户或高贡献用户
      return user.isVIP || user.contributionScore > 100
    }
  },
  handler: async (event, args) => {
    await event.reply('VIP功能已执行！')
  }
})
```

#### 组合多个条件

```typescript
ctx.command({
  name: 'advanced-command',
  permission: {
    level: 2,  // MODERATOR
    customCheck: async (userId, instanceId) => {
      // 同时满足多个条件
      const user = await db.getUser(userId)
      const hasFeature = await db.checkFeatureFlag(userId, 'advanced')
      const isActive = user.lastActiveAt > Date.now() - 86400000  // 24小时内活跃
      
      return hasFeature && isActive
    }
  },
  handler: async (event, args) => {
    // ...
  }
})
```

---

### 权限管理

#### 授予权限

```typescript
const permService = ctx.getPlugin('permission-management')?.permissionService

// 授予永久管理员权限
const success = await permService.grantPermission(
  'tg:u:123456789',  // 目标用户
  1,                  // ADMIN
  'tg:u:999999999',  // 操作者
  ctx.instance.id,   // 实例ID（可选）
  {
    note: '技术组组长'
  }
)

if (success) {
  await event.reply('✅ 权限已授予')
} else {
  await event.reply('❌ 授权失败，请检查权限')
}
```

#### 授予临时权限

```typescript
// 授予30天临时版主权限
const expiresAt = new Date(Date.now() + 30 * 24 * 60 * 60 * 1000)

await permService.grantPermission(
  'tg:u:123456789',
  2,  // MODERATOR
  operatorId,
  undefined,  // 使用当前实例
  {
    expiresAt,
    note: '临时版主 - 活动期间'
  }
)
```

#### 撤销权限

```typescript
const success = await permService.revokePermission(
  'tg:u:123456789',
  operatorId,
  ctx.instance.id
)
```

#### 列出权限

```typescript
const permissions = await permService.listPermissions(ctx.instance.id)

for (const perm of permissions) {
  console.log(`${perm.userId}: ${perm.permissionLevel}`)
}
```

---

### 审计日志

#### 记录自定义事件

```typescript
await permService.logAudit({
  eventType: 'custom_action',
  operatorId: 'tg:u:123456789',
  instanceId: ctx.instance.id,
  details: {
    action: 'export_data',
    recordCount: 1000,
    format: 'csv'
  }
})
```

---

## API参考

### PermissionService

#### getPermissionLevel(userId, instanceId?)

获取用户权限等级。

**参数**:
- `userId: string` - 用户ID
- `instanceId?: number` - 实例ID（可选，默认当前实例）

**返回**: `Promise<PermissionLevel>`

**示例**:
```typescript
const level = await permService.getPermissionLevel('tg:u:123456789')
console.log(level)  // 1 (ADMIN)
```

#### checkCommandPermission(userId, commandName, requiredLevel, requireOwner?)

检查用户是否有执行命令的权限。

**参数**:
- `userId: string` - 用户ID
- `commandName: string` - 命令名称
- `requiredLevel: PermissionLevel` - 所需权限等级
- `requireOwner?: boolean` - 是否需要所有者（可选）

**返回**: `Promise<PermissionCheckResult>`

**类型**:
```typescript
interface PermissionCheckResult {
  allowed: boolean
  reason?: string
}
```

#### grantPermission(targetUserId, permissionLevel, operatorId, instanceId?, options?)

授予用户权限。

**参数**:
- `targetUserId: string` - 目标用户ID
- `permissionLevel: PermissionLevel` - 权限等级
- `operatorId: string` - 操作者ID
- `instanceId?: number` - 实例ID（可选）
- `options?: object` - 可选参数
  - `expiresAt?: Date` - 过期时间
  - `note?: string` - 备注
  - `customPermissions?: Record<string, any>` - 自定义权限

**返回**: `Promise<boolean>`

#### revokePermission(targetUserId, operatorId, instanceId?)

撤销用户权限。

**参数**:
- `targetUserId: string` - 目标用户ID
- `operatorId: string` - 操作者ID
- `instanceId?: number` - 实例ID（可选）

**返回**: `Promise<boolean>`

#### listPermissions(instanceId?)

列出所有用户权限。

**参数**:
- `instanceId?: number` - 实例ID（可选）

**返回**: `Promise<UserPermission[]>`

**类型**:
```typescript
interface UserPermission {
  userId: string
  instanceId: number
  permissionLevel: PermissionLevel
  customPermissions?: Record<string, any>
  expiresAt?: Date
}
```

#### logAudit(event)

记录审计日志。

**参数**:
- `event: AuditLogEntry`

**类型**:
```typescript
interface AuditLogEntry {
  eventType: string
  operatorId?: string
  targetUserId?: string
  instanceId?: number
  commandName?: string
  details?: Record<string, any>
}
```

---

## 最佳实践

### 1. 权限检查策略

#### ✅ 推荐做法

```typescript
// 让系统自动检查权限
ctx.command({
  name: 'mycommand',
  permission: { level: 2 },
  handler: async (event, args) => {
    // 权限已验证，直接执行
  }
})
```

#### ❌ 避免

```typescript
// 不要在handler中手动检查基础权限
ctx.command({
  name: 'mycommand',
  handler: async (event, args) => {
    // 不推荐：手动重复检查
    const level = await getLevel(userId)
    if (level > 2) return
    // ...
  }
})
```

### 2. 错误处理

#### ✅ 完善的错误处理

```typescript
const permService = ctx.getPlugin('permission-management')?.permissionService

if (!permService) {
  // 权限插件未安装，使用降级逻辑
  ctx.logger.warn('Permission plugin not available, using fallback')
  return
}

try {
  const level = await permService.getPermissionLevel(userId)
  // ...
} catch (error) {
  ctx.logger.error('Permission check failed:', error)
  await event.reply('权限检查失败，请稍后重试')
}
```

### 3. 缓存策略

```typescript
// 权限服务已内置缓存，不需要额外缓存
// 直接调用即可
const level = await permService.getPermissionLevel(userId)
```

### 4. 审计日志

```typescript
// 重要操作记录审计日志
await permService.logAudit({
  eventType: 'data_export',
  operatorId: userId,
  instanceId: ctx.instance.id,
  details: {
    exportFormat: 'json',
    recordCount: 500,
    filters: { startDate: '2024-01-01' }
  }
})
```

---

## 示例代码

### 完整插件示例

```typescript
import type { IPluginContext, IPluginExports } from '@napgram/sdk'

export default function createPlugin(ctx: IPluginContext): IPluginExports {
  const logger = ctx.logger
  
  // 注册普通用户命令
  ctx.command({
    name: 'stats',
    description: '查看统计信息',
    permission: { level: 3 },  // USER
    handler: async (event, args) => {
      const stats = await getStats()
      await event.reply(`📊 统计信息:\n${stats}`)
    }
  })
  
  // 注册版主命令
  ctx.command({
    name: 'clean',
    description: '清理缓存',
    permission: { level: 2 },  // MODERATOR
    handler: async (event, args) => {
      await cleanCache()
      await event.reply('✅ 缓存已清理')
    }
  })
  
  // 注册管理员命令
  ctx.command({
    name: 'config',
    description: '修改配置',
    permission: { level: 1 },  // ADMIN
    handler: async (event, args) => {
      if (args.length < 2) {
        await event.reply('用法: /config <key> <value>')
        return
      }
      
      const [key, value] = args
      await updateConfig(key, value)
      await event.reply(`✅ 配置已更新: ${key} = ${value}`)
    }
  })
  
  // 带自定义检查的命令
  ctx.command({
    name: 'premium',
    description: 'VIP功能',
    permission: {
      level: 3,  // USER
      customCheck: async (userId) => {
        const user = await db.getUser(userId)
        return user.isPremium
      }
    },
    handler: async (event, args) => {
      await event.reply('🌟 VIP功能已执行')
    }
  })
  
  return {
    onLoad: async () => {
      logger.info('Plugin loaded')
    },
    
    onUnload: async () => {
      logger.info('Plugin unloaded')
    }
  }
}
```

---

## 📚 相关文档

- [权限管理系统 - 使用指南](Guide-Permission-System)
- [权限管理系统 - 部署指南](Operations-Permission-Deployment)
- [插件开发指南](Guide-Plugin-Development)

---

**文档版本**: v1.0.0  
**最后更新**: 2026-01-09  
**适用于**: NapGram v0.1.5+
