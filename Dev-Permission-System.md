# 权限管理系统 - 开发指南

本页说明如何在插件中使用权限系统。

## 权限等级

```typescript
enum PermissionLevel {
  SUPER_ADMIN = 0,
  ADMIN = 1,
  MODERATOR = 2,
  USER = 3,
  GUEST = 4,
}
```

## 声明命令权限（推荐）

```typescript
import { definePlugin } from '@napgram/sdk'

export default definePlugin({
  id: 'my-plugin',
  name: 'My Plugin',
  version: '1.0.0',
  async install(ctx) {
    ctx.command({
      name: 'mycommand',
      description: '需要版主权限',
      permission: {
        level: 2,
        requireOwner: false,
      },
      handler: async (event, args) => {
        await event.reply('命令执行成功')
      },
    })
  },
})
```

- `permission.level`：所需最低等级（数字越小越高）
- `permission.requireOwner`：是否要求实例所有者
- `adminOnly: true`：兼容写法，通常等价于管理员级别
- 命令权限也可在 `CommandPermissions` 表中按命令/实例覆盖

## 手动检查权限

权限服务由权限插件导出。**只有仓库内的内置插件**可以直接访问（外部插件只能依赖公开 SDK）：

```typescript
import { getGlobalRuntime } from '@napgram/plugin-kit'
import type { PermissionService } from '@napgram/plugin-permission-management'

const service = getGlobalRuntime()
  .getPlugin('permission-management')
  ?.plugin.exports?.permissionService as PermissionService | undefined

const level = await service?.getPermissionLevel('tg:u:123456', instanceId)
if (level !== undefined && level <= 1) {
  // 管理员或更高
}
```

检查命令权限：

```typescript
const result = await service?.checkCommandPermission(
  userId,
  'bind',
  1,      // requiredLevel
  false,  // requireOwner
  instanceId,
)

if (!result?.allowed) {
  await event.reply(`权限不足：${result?.reason ?? 'unknown'}`)
}
```

## PermissionService API

```typescript
class PermissionService {
  getPermissionLevel(userId: string, instanceId?: number): Promise<PermissionLevel>
  isAdmin(userId: string, instanceId?: number): Promise<boolean>

  checkCommandPermission(
    userId: string,
    commandName: string,
    requiredLevel: PermissionLevel,
    requireOwner?: boolean,
    instanceId?: number,
  ): Promise<{ allowed: boolean; reason?: string }>

  grantPermission(
    targetUserId: string,
    permissionLevel: PermissionLevel,
    operatorId: string,
    instanceId?: number,
    options?: {
      expiresAt?: Date
      note?: string
      customPermissions?: Record<string, unknown>
    },
  ): Promise<boolean>

  revokePermission(targetUserId: string, operatorId: string, instanceId?: number): Promise<boolean>
  listPermissions(instanceId?: number): Promise<UserPermission[]>
  logAudit(event: {
    eventType: string
    operatorId?: string
    targetUserId?: string
    instanceId?: number
    commandName?: string
    details?: Record<string, unknown>
  }): Promise<void>
}
```

## 约束

- 操作者不能授予高于自身的等级
- 只有系统所有者可以授予 Level 0
- `instanceId` 为 `0` 表示全局权限
- 权限结果有缓存；修改后如需立即生效可重载插件

## 数据表

- `UserPermissions`
- `CommandPermissions`
- `PermissionAuditLogs`

首次加载插件时自动创建（`001_initial.sql`）。

## 相关文档

- [权限管理系统](Guide-Permission-System)
- [权限系统部署](Operations-Permission-Deployment)
- [插件开发指南](Guide-Plugin-Development)
