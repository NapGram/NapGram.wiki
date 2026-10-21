# 插件开发指南

本页面向原生插件开发者，介绍 NapGram 插件从创建、调试到发布的完整流程。

NapGram 的插件直接运行在主进程内，通过 `@napgram/sdk` 暴露的 `PluginContext` 访问消息、实例、群组、存储、数据库与 Web 路由。当前运行时**不包含 Koishi 兼容层**，也不需要 WebSocket Gateway；所有示例都基于原生 API。

- 运行时结构见 [插件系统架构](Guide-Plugin-System)
- 插件配置与安装见 [运维：插件配置](Operations-Plugins)
- SDK 类型参考见 [插件系统架构](Guide-Plugin-System#插件契约)

---

## 快速开始

### 使用官方模板

- 模板仓库：[napgram-plugin-template](https://github.com/NapGram/napgram-plugin-template)
- 要求：Bun >= 1.4
- 模板内置 TypeScript 构建、打包脚本、Marketplace 索引片段生成与本地安装脚本

```bash
git clone https://github.com/NapGram/napgram-plugin-template.git my-plugin
cd my-plugin

bun install
bun run type-check
bun run build
```

构建产物在 `dist/`，入口为 `dist/index.mjs`（以 `napgram-plugin.json` 的 `entry` 为准）。

### 在 NapGram 仓库内开发

仓库内置插件位于：

```
packages/plugins/
├── adapters/          # QQ / Telegram 适配器
├── features/          # 功能插件（ping-pong、recall、forward 等）
└── admin/             # 管理插件（permission-management 等）
```

内置插件可使用工作区内部包（`@napgram/plugin-kit`、`@napgram/db-kit` 等）；外部发布插件只应依赖 `@napgram/sdk` 与其公开类型。

---

## 最小插件

```typescript
import { definePlugin } from '@napgram/sdk'

const plugin = definePlugin({
  id: 'my-plugin',
  name: 'My Plugin',
  version: '1.0.0',
  author: 'you',
  description: '回复包含 ping 的消息',

  async install(ctx) {
    ctx.logger.info('My plugin installed')

    ctx.on('message', async (event) => {
      if (event.message.text.trim().toLowerCase() === 'ping') {
        await event.reply('pong')
      }
    })

    ctx.onUnload(() => {
      ctx.logger.info('My plugin unloaded')
    })
  },
})

export default plugin
```

`definePlugin` 只是类型辅助函数，返回传入的对象本身；插件最终需要**默认导出**（或通过 `plugins.yaml` 的 `module` 指向该模块）。

---

## 插件定义字段

| 字段 | 必填 | 说明 |
|------|------|------|
| `id` | 是 | 全局唯一标识，建议使用 `author-plugin` 或 `com.author.plugin` |
| `name` | 是 | 展示名称 |
| `version` | 是 | 语义化版本 |
| `author` / `description` / `homepage` | 否 | 元信息 |
| `defaultConfig` | 否 | 默认配置元数据；运行时不会自动合并，建议用 `resolveConfig()` 处理 |
| `permissions` | 否 | 权限声明（实例、网络、文件系统、数据库）；当前仅作为元数据，不做运行时拦截 |
| `install(ctx, config)` | 是 | 安装入口；注册事件、命令、路由与生命周期钩子 |
| `uninstall()` | 否 | 插件被移除时调用 |
| `reload()` | 否 | 插件重载时调用 |

> `permissions` 目前不会限制插件行为。插件应自行校验外部输入，敏感操作要检查 `event.sender.isAdmin` / `isOwner`。

---

## 目录与配置

一个可发布的插件目录：

```
my-plugin/
├── src/
│   ├── index.ts
│   └── schema.example.ts     # 可选：数据库表结构
├── dist/                     # 构建产物
├── scripts/                  # pack / install-local / marketplace 脚本
├── napgram-plugin.json       # 插件元信息
├── package.json
├── tsconfig.json
└── README.md
```

`napgram-plugin.json` 示例：

```json
{
  "schemaVersion": 1,
  "kind": "native",
  "id": "my-plugin",
  "name": "My Plugin",
  "description": "A native NapGram plugin",
  "entry": "dist/index.mjs"
}
```

在 `plugins.yaml` 中启用：

```yaml
plugins:
  - id: my-plugin
    module: ./my-plugin/index.js
    enabled: true
    config:
      prefix: '!'
```

`ctx.config` 就是这里的 `config` 原始对象。建议显式合并默认值：

```typescript
import { resolveConfig } from '@napgram/sdk'

type Config = {
  prefix: string
  cooldownMs: number
}

async install(ctx, rawConfig) {
  const config = resolveConfig<Config>(rawConfig, {
    prefix: '!',
    cooldownMs: 3000,
  })
}
```

插件路径必须在 `DATA_DIR` 下；本地开发可设置：

```bash
PLUGINS_ALLOW_TS=1
PLUGINS_DIR=/app/data/plugins/local
LOG_LEVEL=debug
```

`PLUGINS_ALLOW_TS` 仅建议在开发环境使用。配置变更后可通过管理 API 重载，或在重启后生效。

---

## 消息事件

```typescript
ctx.on('message', async (event) => {
  ctx.logger.debug({
    platform: event.platform,
    instanceId: event.instanceId,
    channelId: event.channelId,
    userId: event.sender.userId,
    text: event.message.text,
  }, 'message received')

  await event.reply('收到')
})
```

### MessageEvent 字段

| 字段 | 说明 |
|------|------|
| `eventId` | 事件唯一 ID |
| `instanceId` | 来源实例 ID |
| `platform` | `'qq'` 或 `'tg'` |
| `channelId` | 平台原始会话 ID（未加前缀） |
| `channelRef` | 可选，带平台的会话引用；多数事件路径未填充，优先用 `getChannelRef(event)` |
| `channelType` | `'group'` / `'private'` / `'channel'` |
| `threadId` | Telegram 话题 ID |
| `sender.userId` | 带平台前缀的用户 ID，如 `tg:u:123`、`qq:u:456` |
| `sender.userName` | 用户名 |
| `sender.isAdmin` / `isOwner` | 平台管理员 / 群主标记（视平台与事件路径而定） |
| `message.id` | 消息 ID |
| `message.ref` | 可选，带平台的消息引用 |
| `message.text` | 文本内容（非文本片段可能被省略或占位） |
| `message.segments` | 完整消息片段数组 |
| `message.timestamp` | 毫秒时间戳 |
| `message.quote` | 被引用的消息（若可解析） |
| `raw` | 平台原始对象 |
| `qq` / `tg` / `instance` | 当前实例的客户端与实例对象（若可用） |

### 回复、发送与撤回

```typescript
ctx.on('message', async (event) => {
  // 回复当前消息
  await event.reply('pong')

  // 发送到当前会话（不引用原消息）
  await event.send('另一条消息')

  // 撤回触发本事件的消息（部分平台/路径可用）
  try {
    await event.recall()
  } catch {
    // 当前路径可能未实现 recall
  }
})
```

需要发送到**其他会话**时，用 `getChannelRef(event)` 得到带前缀的 `channelId`，再调用 `ctx.message.send`：

```typescript
import { getChannelRef } from '@napgram/sdk'

const channelId = getChannelRef(event)
if (channelId) {
  await ctx.message.send({
    instanceId: event.instanceId,
    channelId,
    content: '来自插件的通知',
    threadId: event.threadId,
  })
}
```

`ctx.message.send` 要求 `qq:group:<id>`、`qq:private:<id>` 或 `tg:<chatId>` 形式的前缀；直接把 `event.channelId` 传进去通常会被拒绝。

---

## 消息片段

`message.segments` 与 `reply` / `send` / `ctx.message.send` 使用统一的片段结构：

| 类型 | 结构 |
|------|------|
| `text` | `{ type: 'text', data: { text: string } }` |
| `at` | `{ type: 'at', data: { userId: string, userName?: string } }` |
| `reply` | `{ type: 'reply', data: { messageId: string } }` |
| `image` | `{ type: 'image', data: { url?: string, file?: string, base64?: string } }` |
| `video` | `{ type: 'video', data: { url?: string, file?: string } }` |
| `audio` | `{ type: 'audio', data: { url?: string, file?: string } }` |
| `file` | `{ type: 'file', data: { url?: string, file?: string, name?: string } }` |
| `forward` | `{ type: 'forward', data: { messages: ForwardMessage[] } }` |
| `face` | `{ type: 'face', data: { id: string, text?: string } }` |
| `raw` | `{ type: 'raw', data: { platform, content } }` |

> 各平台对富媒体片段的转换能力不同。文本与 `at` 最稳定；图片、文件、转发等请在目标平台实测后再依赖。

---

## 命令

### 注册命令

```typescript
import { ensureArgs } from '@napgram/sdk'

ctx.command({
  name: 'echo',
  aliases: ['e'],
  description: '重复一段文本',
  usage: '/echo <文本>',
  handler: async (event, args) => {
    if (!await ensureArgs(event, args, 1, '用法: /echo <文本>')) return
    await event.reply(args.join(' '))
  },
})
```

- `name` 不含前缀；`/help` 注册为 `name: 'help'`
- `args` 已按空白切分，不含命令名
- 命令由主程序的 `CommandsFeature` 统一分发，插件注册后无需自行解析前缀

### 权限

```typescript
ctx.command({
  name: 'clean',
  description: '清理缓存',
  permission: {
    level: 2,          // MODERATOR
    requireOwner: false,
  },
  handler: async (event) => {
    await event.reply('已清理')
  },
})
```

- `permission.level`：所需最低等级，`0` 最高、`4` 最低
- `permission.requireOwner`：是否要求实例所有者
- `adminOnly: true`：兼容写法，等价于管理员级别要求
- 命令分发器会读取 `permission`；若使用的 SDK 类型尚未声明该字段，可先用 `adminOnly`，或在本地扩展命令配置类型

更完整的权限模型见 [权限管理系统](Guide-Permission-System) 与 [权限系统开发](Dev-Permission-System)。

### 守卫与中间件

SDK 提供一组与框架无关的包装函数：

```typescript
import { createCommand, withCooldown, withErrorBoundary } from '@napgram/sdk'

ctx.command(createCommand({
  name: 'announce',
  description: '发布公告',
  handler: async (event, args) => {
    await event.reply(args.join(' '))
  },
}, {
  platform: 'tg',
  requireAdmin: true,
  requireReply: false,
  messages: {
    wrongPlatform: '该命令仅支持 Telegram',
    adminOnly: '需要管理员权限',
  },
}))
```

- `createCommand(config, options)` / `withCommandGuards(handler, options)`：平台、管理员、所有者、引用消息与异常保护
- `withCooldown(handler, { durationMs })`：按用户/会话限流
- `withErrorBoundary(handler, options)`：统一捕获异常并回复
- `ensureArgs(event, args, min, message)`：参数数量校验
- `parseArgs(args)`：解析 `--key value` / `--key=value` 形式的参数
- `getReplyMessage(event)`：读取被引用的消息

```typescript
import { parseArgs } from '@napgram/sdk'

handler: async (event, rawArgs) => {
  const { args, flags } = parseArgs(rawArgs)
  const verbose = flags.verbose === true || flags.verbose === 'true'
  await event.reply(verbose ? JSON.stringify(args) : args.join(' '))
}
```

---

## 其他事件

```typescript
ctx.on('friend-request', async (event) => {
  await event.approve()
  // 或 await event.reject('暂不接受好友申请')
})

ctx.on('group-request', async (event) => {
  if (event.subType === 'invite') {
    await event.approve()
  } else {
    await event.reject('需要管理员审核')
  }
})

ctx.on('notice', async (event) => {
  ctx.logger.info({ type: event.noticeType }, 'notice received')
})

ctx.on('instance-status', async (event) => {
  if (event.status === 'error') {
    ctx.logger.warn({ instanceId: event.instanceId, error: event.error }, 'instance error')
  }
})

ctx.on('plugin-reload', async (event) => {
  ctx.logger.info(`plugin reloaded: ${event.pluginId}`)
})
```

所有 `ctx.on` 返回 `EventSubscription`，可调用 `unsubscribe()` 取消订阅（通常在 `onUnload` 中做）。

---

## 数据存储

### 键值存储

```typescript
type Settings = { greeting: string }

const settings = await ctx.storage.get<Settings>('settings')
await ctx.storage.set<Settings>('settings', { greeting: 'hello' })
await ctx.storage.delete('settings')

const keys = await ctx.storage.keys()
```

实现位于 `${DATA_DIR}/plugins-data/<插件 ID>/<key>.json`：

- 每个插件独立目录
- 文件名中的非字母数字字符会被替换为 `-`
- 值以 JSON 保存，适合配置、计数、小型状态

### 数据库

`ctx.database` 是 Drizzle 客户端（存在数据库时可用）：

```typescript
import { eq } from 'drizzle-orm'
import { sql } from 'drizzle-orm'

const db = ctx.database as any

await db.execute(sql`
  CREATE TABLE IF NOT EXISTS "my_plugin_records" (
    "id" SERIAL PRIMARY KEY,
    "userId" VARCHAR(100) NOT NULL,
    "createdAt" TIMESTAMP DEFAULT CURRENT_TIMESTAMP
  )
`)
```

插件表需要**自行迁移**。主仓库的 `drizzle-kit` 配置只包含核心表与内置权限插件表，不会自动收集外部插件的 schema。推荐做法：

- 在 `install()` 中执行幂等 SQL（`CREATE TABLE IF NOT EXISTS`），参考 `permission-management` 插件的 `001_initial.sql`
- 或随插件提供 SQL 文件，让运维在升级时手动执行

---

## Web 路由

插件可以挂载 Fastify 路由，供管理界面或外部系统调用：

```typescript
ctx.web.registerRoutes((app) => {
  app.get('/api/my-plugin/status', async () => ({
    ok: true,
    plugin: ctx.pluginId,
  }))

  app.post('/api/my-plugin/action', async (request, reply) => {
    // 自定义鉴权；主程序不会自动为插件路由加管理员校验
    const token = request.headers.authorization
    if (token !== `Bearer ${process.env.MY_PLUGIN_TOKEN}`) {
      return reply.code(401).send({ error: 'unauthorized' })
    }
    return { done: true }
  })
})
```

> 路由直接注册在主 Fastify 应用上。涉及管理操作时请自行实现鉴权，不要假设路由天然受保护。

---

## 日志

```typescript
ctx.logger.debug('debug')
ctx.logger.info('info')
ctx.logger.warn('warn')
ctx.logger.error('error', error)
```

日志自动带插件 ID 前缀。需要自定义前缀时可使用：

```typescript
import { createPluginLogger } from '@napgram/sdk'

const log = createPluginLogger(ctx, 'sync')
log.info('started')
```

---

## 生命周期

| 阶段 | 行为 |
|------|------|
| 加载 | 读取模块默认导出，校验 `id`/`version`，调用 `install(ctx, config)` |
| 运行 | 事件、命令、路由、定时器开始工作 |
| 重载 | 调用 `reload()` 与 `onReload` 回调，然后重新执行加载流程 |
| 卸载 | 调用 `onUnload` 回调、`uninstall()`，取消事件订阅 |

```typescript
async install(ctx) {
  const timer = setInterval(() => {
    ctx.logger.debug('tick')
  }, 60_000)

  ctx.onReload(async () => {
    ctx.logger.info('reloading')
  })

  ctx.onUnload(() => {
    clearInterval(timer)
  })
}
```

请在 `onUnload` 中清理定时器、文件句柄、WebSocket 等资源，避免热重载后重复执行。

---

## 测试

插件逻辑建议拆成可直接调用的函数，再在 `install` 中注册，便于使用 `bun test` 进行单元测试：

```typescript
// handlers.ts
import type { MessageEvent } from '@napgram/sdk'

export async function handlePing(event: MessageEvent) {
  if (event.message.text === 'ping') {
    await event.reply('pong')
  }
}
```

```typescript
// handlers.test.ts
import { describe, expect, test, mock } from 'bun:test'
import type { MessageEvent } from '@napgram/sdk'
import { handlePing } from './handlers'

function createEvent(text: string) {
  const reply = mock(async () => ({ messageId: '1', timestamp: Date.now() }))
  const event = {
    eventId: 'e1',
    instanceId: 0,
    platform: 'tg',
    channelId: '-100123',
    channelType: 'group',
    sender: { userId: 'tg:u:1', userName: 'tester' },
    message: {
      id: '1',
      text,
      segments: [{ type: 'text', data: { text } }],
      timestamp: Date.now(),
    },
    raw: {},
    reply,
    send: reply,
    recall: mock(async () => {}),
  } as unknown as MessageEvent

  return { event, reply }
}

describe('handlePing', () => {
  test('replies pong to ping', async () => {
    const { event, reply } = createEvent('ping')
    await handlePing(event)
    expect(reply).toHaveBeenCalledWith('pong')
  })

  test('ignores other text', async () => {
    const { event, reply } = createEvent('hello')
    await handlePing(event)
    expect(reply).not.toHaveBeenCalled()
  })
})
```

运行：

```bash
bun test
bun run type-check
```

---

## 调试

### 本地加载

1. 将构建产物放到 `DATA_DIR/plugins/local/`（或 `PLUGINS_DIR` 指定目录）
2. 在 `plugins.yaml` 中添加条目，或使用模板的 `install-local.sh`
3. 重启 NapGram，或调用管理 API 重载

```bash
# 全量重载
curl -X POST http://localhost:8080/api/admin/plugins/reload \
  -H "Authorization: Bearer $ADMIN_TOKEN"

# 单个插件重载
curl -X POST http://localhost:8080/api/admin/plugins/my-plugin/reload \
  -H "Authorization: Bearer $ADMIN_TOKEN"

# 查看加载状态与失败原因
curl http://localhost:8080/api/admin/plugins/status \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

### 常见问题

| 现象 | 检查项 |
|------|--------|
| 插件未加载 | 文件是否在 `DATA_DIR` 下；`module` 是否指向构建产物；是否在 `plugins.yaml` 中启用 |
| `.ts` 插件无法加载 | 是否设置 `PLUGINS_ALLOW_TS=1`（仅开发） |
| 命令不可用 | 插件是否加载成功；命令名是否与调用一致；权限是否足够 |
| 发送消息报前缀错误 | `ctx.message.send` 的 `channelId` 必须是 `qq:group:` / `qq:private:` / `tg:` 前缀，使用 `getChannelRef(event)` |
| 热重载后重复执行 | 定时器与监听器是否在 `onUnload` 中清理 |

---

## 打包与发布

模板已提供完整脚本：

```bash
# 构建
bun run build

# 打包（二选一）
bun run pack:zip
bun run pack:tgz

# 校验插件清单
bun run validate

# 生成 Marketplace 索引片段
bun run marketplace:snippet
```

产物位于 `release/`。索引条目示例：

```json
{
  "id": "my-plugin",
  "name": "My Plugin",
  "versions": [
    {
      "version": "1.0.0",
      "entry": {
        "type": "file",
        "path": "./dist/index.mjs"
      },
      "dist": {
        "type": "tgz",
        "url": "https://example.com/plugins/my-plugin-1.0.0.tgz",
        "sha256": "…"
      },
      "permissions": {
        "network": ["api.example.com"],
        "fs": ["/app/data/my-plugin"],
        "instances": [0]
      }
    }
  ]
}
```

`permissions` 字段用于展示与后续规划，当前运行时不会据此拦截。

Marketplace 索引的添加、刷新与安装流程见 [运维：插件配置](Operations-Plugins#marketplace)。

---

## 相关文档

- [插件系统架构](Guide-Plugin-System) - 运行时、加载顺序与内置插件
- [运维：插件配置](Operations-Plugins) - `plugins.yaml`、目录结构与 Market 安装
- [权限管理系统](Guide-Permission-System) - 权限等级与命令权限
- [权限系统开发](Dev-Permission-System) - `PermissionService` API
- [开发指南](Guide-Development) - 仓库结构与 Bun 工具链
