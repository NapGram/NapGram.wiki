# 插件系统架构与开发指南

NapGram 插件系统以「原生进程内运行时」为主：插件直接运行在 NapGram 进程内，通过事件总线接收事件、通过原生 API 调用消息/实例/用户/群组能力。

同时提供 **Koishi 插件兼容层**（可选）：在不运行 Koishi 框架的前提下，尽量兼容一部分 `name/apply` 形态的 Koishi 插件。

> `Reference-Gateway-Protocol` 描述的是早期「Koishi WebSocket Gateway」方案的协议，当前原生插件系统不依赖该协议（已归档到 Legacy）。

---

## 架构概览

### 系统层次

```
┌─────────────────────────────────────────────────────────────┐
│                      NapGram Core                            │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │ Instance 0 │  │ Instance 1 │  │ Instance N │            │
│  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘            │
│        │                │                │                   │
│        └────────────────┴────────────────┘                   │
│                         │                                    │
│                  ┌──────▼──────┐                            │
│               PluginRuntime     │  (In-Process)              │
│            EventBus / Context   │                            │
│                  └──────┬──────┘                            │
└─────────────────────────┼─────────────────────────────────┘
                          │
              ┌───────────┴───────────┐
              │                       │
    ┌─────────▼─────────┐   ┌────────▼────────┐
    │   User Plugins    │   │  管理 Web API   │
    │ - Native (推荐)   │   │  /api/admin/*   │
    │ - Koishi Compat   │   └─────────────────┘
    └───────────────────┘
```

### 核心组件

| 组件 | 文件 | 职责 |
|-----|------|-----|
| **PluginRuntime** | `src/plugins/runtime.ts` | 运行时启动/重载入口 |
| **Core Runtime** | `src/plugins/core/*` | EventBus、Loader、Context、Lifecycle |
| **Koishi Bridge（可选）** | `src/plugins/bridges/koishi/*` | Koishi 插件包装与兼容 |
| **Config Manager** | `src/plugins/internal/config.ts` | 插件配置加载（`plugins.yaml` / 目录扫描） |
| **Store** | `src/plugins/internal/store.ts` | 托管配置文件读写 |
| **Installer** | `src/plugins/internal/installer.ts` | 安装/升级/回滚/卸载 |
| **Marketplace** | `src/plugins/internal/marketplace.ts` | 市场索引管理 |

---

## 快速开始

### 1. 编写第一个插件（原生）

创建文件 `data/plugins/local/hello.js`：

```javascript
export default {
  id: 'hello',
  name: 'Hello Plugin',
  version: '1.0.0',

  async install(ctx) {
    ctx.on('message', async (event) => {
      if (event.message.text.includes('你好')) {
        await event.reply('你好呀！我是 NapGram 原生插件');
      }
    });
  },
};
```

### 2. 重启或重载

重启 NapGram 容器，或通过 API 热重载：

```bash
curl -X POST http://localhost:8080/api/admin/plugins/reload \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN"
```

---

## Legacy：Gateway Protocol（Koishi v1）

本节为历史方案保留：早期插件通过 WebSocket 与 NapGram 通信，使用基于 JSON 的帧协议。

当前原生插件系统不依赖 Gateway；如需查阅旧协议定义，请直接看：

- [Legacy：Gateway 协议（Koishi v1，废弃）](Reference-Gateway-Protocol)

### 连接流程

```
Plugin                        Gateway (NapGram)
  │                                 │
  ├─────── Connect ────────────────►│
  │                                 │
  │◄──────── hello ─────────────────┤
  │                                 │
  ├─────── identify ───────────────►│ (token, scope)
  │                                 │
  │◄──────── ready ──────────────────┤ (instances, pairs)
  │                                 │
  │◄──────── event ──────────────────┤ (message.created)
  │                                 │
  ├─────── call ────────────────────►│ (message.send)
  │                                 │
  │◄──────── result ─────────────────┤
  │                                 │
```

### 帧格式

所有帧的基本结构：

```typescript
interface Frame {
  op: string;    // 操作类型
  v: number;     // 协议版本 (1)
  t: number;     // 时间戳 (ms)
  data: any;     // 数据负载
}
```

#### 事件帧 (上行: Gateway → Plugin)

```json
{
  "op": "event",
  "v": 1,
  "t": 1702800000000,
  "data": {
    "type": "message.created",
    "instanceId": 0,
    "channelId": "qq:g:123456",
    "actor": {
      "userId": "qq:u:789",
      "name": "Alice"
    },
    "message": {
      "messageId": "qq:m:456",
      "platform": "qq",
      "timestamp": 1702800000000,
      "segments": [
        { "type": "text", "data": { "text": "Hello" } },
        { "type": "at", "data": { "userId": "qq:u:999", "name": "Bot" } }
      ]
    }
  }
}
```

#### 动作调用 (下行: Plugin → Gateway)

```json
{
  "op": "call",
  "v": 1,
  "t": 1702800001000,
  "data": {
    "id": "abc123",
    "instanceId": 0,
    "action": "message.send",
    "params": {
      "channelId": "qq:g:123456",
      "segments": [
        { "type": "text", "data": { "text": "pong" } }
      ]
    }
  }
}
```

#### 结果帧

```json
{
  "op": "result",
  "v": 1,
  "t": 1702800001500,
  "data": {
    "id": "abc123",
    "result": {
      "messageId": "qq:m:789"
    }
  }
}
```

### Segment 格式

消息内容使用 Segment 数组表示：

| 类型 | 数据结构 | 示例 |
|-----|---------|-----|
| `text` | `{ text: string }` | `{ type: 'text', data: { text: 'Hello' } }` |
| `at` | `{ userId: string, name?: string }` | `{ type: 'at', data: { userId: 'qq:u:123' } }` |
| `reply` | `{ messageId: string }` | `{ type: 'reply', data: { messageId: 'qq:m:456' } }` |
| `image` | `{ url: string }` | `{ type: 'image', data: { url: '...' } }` |
| `video` | `{ url: string }` | `{ type: 'video', data: { url: '...' } }` |
| `audio` | `{ url: string }` | `{ type: 'audio', data: { url: '...' } }` |
| `file` | `{ url: string, name?: string }` | `{ type: 'file', data: { url: '...', name: 'doc.pdf' } }` |

---

## Koishi 插件兼容（可选）

NapGram 原生运行时可以加载一部分 Koishi 插件（`name/apply` 形态），由兼容层将事件与 API 映射到「类似 Koishi」的上下文。

> 注意：这不是完整的 Koishi 实现，只覆盖 NapGram 用得上的最小集合；更推荐编写「原生插件」。

### Session 对象

插件接收的 `session` 包含以下字段：

```typescript
interface Session {
  // Koishi 标准字段
  platform: 'napgram';
  selfId: string;              // 'napgram'
  user: {
    id: string;                // 'qq:u:123' | 'tg:u:456'
    name: string;
  };
  guild: { id: string };
  channel: { id: string };     // 'qq:g:123' | 'tg:c:456'
  message: {
    id: string;
    content: string;           // 纯文本内容
  };
  timestamp: number;
  
  // NapGram 扩展
  referrer: {
    napgram: {
      instanceId: number;      // 所属实例 ID
      threadId: number | null; // TG 话题 ID
      platform: 'qq' | 'tg';   // 消息来源平台
    };
  };
  
  // 方法
  send(content: string | Element): Promise<void>;
}
```

### 插件示例

#### 基础示例：关键词回复

```javascript
export const name = 'keyword-reply';

export function apply(ctx) {
  ctx.on('message', async (session) => {
    const text = String(session.content || '');
    
    if (text.includes('帮助')) {
      await session.send('输入 /help 查看所有命令');
    }
    
    if (text.includes('时间')) {
      await session.send(`当前时间：${new Date().toLocaleString('zh-CN')}`);
    }
  });
}
```

#### 高级示例：带配置的插件

```javascript
import { Schema } from '@koishijs/core';

// 定义配置模式
export const Config = Schema.object({
  apiKey: Schema.string().required().description('API 密钥'),
  timeout: Schema.number().default(5000).description('超时时间 (ms)'),
  enabledInstances: Schema.array(Number).default([0]).description('启用的实例'),
});

export function apply(ctx, config) {
  ctx.on('message', async (session) => {
    // 过滤实例
    const instanceId = session.referrer?.napgram?.instanceId || 0;
    if (!config.enabledInstances.includes(instanceId)) return;
    
    // 使用配置
    const result = await fetch('https://api.example.com/data', {
      headers: { 'Authorization': `Bearer ${config.apiKey}` },
      signal: AbortSignal.timeout(config.timeout),
    });
    
    const data = await result.json();
    await session.send(`结果：${data.message}`);
  });
}
```

配置文件 `data/plugins/plugins.yaml`：

```yaml
plugins:
  - id: my-api-plugin
    module: ./local/api-plugin.js
    enabled: true
    config:
      apiKey: "sk-xxxxxxxxxxxxx"
      timeout: 10000
      enabledInstances: [0, 1]
```

#### 高级示例：直接调用 Gateway

```javascript
export function apply(ctx) {
  ctx.on('message', async (session) => {
    if (!session.content.includes('状态')) return;
    
    // 获取 adapter
    const adapter = session.bot.adapter;
    const instanceId = session.referrer?.napgram?.instanceId || 0;
    
    // 调用 Gateway Action
    const result = await adapter.call('message.send', {
      channelId: session.channel.id,
      segments: [
        { type: 'text', data: { text: '✅ 系统运行正常\n' } },
        { type: 'text', data: { text: `实例 ID: ${instanceId}` } },
      ],
    }, instanceId);
    
    console.log('消息已发送:', result.messageId);
  });
}
```

---

## 插件加载机制

### 加载顺序

1. **内置插件**（默认启用，低优先级，可被同名插件覆盖）
2. **配置文件插件**: 从 `PLUGINS_CONFIG_PATH` 加载
3. **本地目录插件**: 从 `PLUGINS_DIR` 扫描

### 默认内置插件列表（依赖顺序）

按安装顺序列出：

1. `adapter-qq-napcat` - QQ 适配器（NapCat）。
2. `adapter-telegram-mtcute` - Telegram 适配器（mtcute）。
3. `ping-pong` - 基础健康检查回显。
4. `commands` - CommandsFeature 注入（命令解析与分发）。
5. `qq-interaction` - QQ 互动命令（依赖 `commands`）。
6. `refresh` - 刷新命令（依赖 `commands`）。
7. `flags` - Flags 命令（依赖 `commands`）。
8. `request-handler` - 请求入库与自动化处理（依赖数据库与请求事件）。
9. `request-management` - 请求处理命令（依赖数据库）。
10. `group-management` - 群管理命令（依赖 `commands`）。
11. `media` - MediaFeature 注入（供转发与媒体处理使用）。
12. `recall` - RecallFeature 注入（独立运行）。
13. `forward` - ForwardFeature 注入（依赖 `media` 与 `commands`；在实例 `running` 时挂载）。
14. `monitoring` - 监控与健康检查接口（注册 `/api/monitor/*`）。
15. `statistics` - 管理统计接口（注册 `/api/admin/statistics/*`）。
16. `admin-auth` - 管理认证接口（`/api/auth/*`）。
17. `admin-instances` - 实例管理接口。
18. `admin-pairs` - 配对管理接口。
19. `admin-messages` - 消息管理接口。
20. `admin-logs` - 管理日志接口。
21. `admin-settings` - 管理配置与令牌接口。
22. `admin-plugins` - 插件与市场管理接口。
23. `admin-database` - 数据库管理接口。
24. `web-assets` - 头像/临时文件等公共资源。
25. `web-console` - Web 控制台 UI。

> 说明：运行时按加载顺序安装插件；若配置/本地插件提供同名 `id`，内置插件将被覆盖或禁用。

### 配置文件方式

路径: `DATA_DIR/plugins/plugins.yaml` (默认)

```yaml
plugins:
  - id: my-plugin-1
    module: ./marketplace/my-plugin/1.0.0/index.js
    enabled: true
    config:
      key: value
  
  - id: my-plugin-2
    module: ./local/custom.js
    enabled: false  # 禁用但保留配置
```

### 本地目录方式

将插件文件放到 `DATA_DIR/plugins/local/`:

```
data/
└── plugins/
    └── local/
        ├── plugin-a.js
        ├── plugin-b.mjs
        └── plugin-c.cjs
```

> 注意: 默认只加载 `.js`, `.mjs`, `.cjs` 文件。要加载 `.ts` 文件需设置 `PLUGINS_ALLOW_TS=1`（仅建议开发环境）。

---

## 安全与权限

### 路径隔离

所有插件路径必须在 `DATA_DIR` 下，系统会自动验证：

```
✅ 允许: /app/data/plugins/local/my-plugin.js
✅ 允许: /app/data/plugins/marketplace/foo/1.0.0/index.js
❌ 拒绝: /etc/passwd
❌ 拒绝: /app/src/domain/models/db.ts
```

### 权限策略

插件从 Marketplace 安装时，会声明所需权限并进行验证：

```json
{
  "permissions": {
    "network": ["api.openai.com", "*.github.com"],
    "fs": ["/app/data/my-plugin"],
    "instances": [0, 1]
  }
}
```

环境变量控制全局策略：

| 环境变量 | 说明 | 默认值 |
|---------|-----|--------|
| `PLUGIN_ALLOW_NETWORK` | 是否允许网络访问 | `false` |
| `PLUGIN_ALLOW_FS` | 是否允许文件系统访问 | `false` |
| `PLUGIN_ALLOW_NPM_INSTALL` | 是否允许 pnpm install | `false` |
| `PLUGIN_ALLOW_INSTALL_SCRIPTS` | 是否允许 install scripts | `false` |

### 建议

- 生产环境禁用 `PLUGINS_ALLOW_TS`
- 仅从可信来源安装 Marketplace 插件
- 定期审查已安装插件的权限

---

## Web 管理接口

插件系统提供 Web API（需管理认证，见 `ADMIN_TOKEN` 与 `PLUGIN_ADMIN_TOKEN` 相关说明）：

- `GET /api/admin/plugins`：列出托管配置中的插件（`plugins.yaml`）与加载状态
- `GET /api/admin/plugins/status`：查看运行时报告（loaded/failed/stats）
- `POST /api/admin/plugins/reload`：重载插件运行时
- `GET /api/admin/plugins/policy`：查看安装/网络/文件等策略开关

---

## Marketplace 安装

> **前提**: 需要先配置 Marketplace 索引源（通过 Web API 或手动编辑 `marketplaces.yaml`）。

### 通过 Web API 安装

```bash
# 1. 添加 marketplace 索引
curl -X POST http://localhost:8080/api/admin/marketplaces \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "official",
    "url": "https://example.com/marketplace/index.json"
  }'

# 2. 刷新索引
curl -X POST http://localhost:8080/api/admin/marketplaces/official/refresh \
  -H "Authorization: Bearer YOUR_TOKEN"

# 3. 安装插件
curl -X POST http://localhost:8080/api/admin/plugins/my-plugin/install-from-marketplace \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "marketplaceId": "official",
    "version": "1.0.0",
    "enabled": true,
    "reload": true
  }'
```

### 版本管理

插件以多版本方式存储：

```
data/
└── plugins/
    └── marketplace/
        └── my-plugin/
            ├── 1.0.0/
            │   └── index.js
            ├── 1.0.1/
            │   └── index.js
            └── 1.1.0/
                └── index.js
```

支持的操作：

- **升级**: `POST /api/admin/plugins/:id/upgrade`
- **回滚**: `POST /api/admin/plugins/:id/rollback`
- **卸载**: `POST /api/admin/plugins/:id/uninstall`
- **查看版本**: `GET /api/admin/plugins/:id/versions`

---

## 调试与故障排查

###（Legacy）启用 Session 调试

```bash
PLUGINS_DEBUG_SESSIONS=1
```

> 仅对早期 Koishi PluginHost 生效；原生插件事件为 `MessageEvent`，无需 Session 调试开关。

会打印每个消息事件的详细信息：

```
[PluginHost] Plugin session: {
  platform: "napgram",
  userId: "qq:u:123",
  channelId: "qq:g:456",
  content: "hello",
  referrer: { napgram: { instanceId: 0, platform: "qq" } }
}
```

### 查看插件状态

```bash
curl http://localhost:8080/api/admin/plugins/status \
  -H "Authorization: Bearer YOUR_TOKEN"
```

响应：

```json
{
  "success": true,
  "data": {
    "enabled": true,
    "loaded": ["ping-pong", "my-plugin"],
    "failed": [{ "id": "broken-plugin", "error": "Cannot find module 'missing-dep'" }],
    "stats": { "total": 2, "native": 2, "koishi": 0, "installed": 2, "error": 0 }
  }
}
```

### 查看插件日志

```bash
curl "http://localhost:8080/api/admin/plugins/my-plugin/logs?limit=100&level=error" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### 常见问题

#### Q: 插件未加载

检查项：
1. 插件文件是否在 `DATA_DIR/plugins/local/`（或 `PLUGINS_DIR` 指定目录）下
2. 是否配置了 `plugins.yaml`（或 `PLUGINS_CONFIG_PATH` 指定路径），且 `module` 指向 `DATA_DIR` 下的文件
3. 如果加载 `.ts` 插件：是否设置 `PLUGINS_ALLOW_TS=1`
4. 查看 `/api/admin/plugins/status` 中的 `failed` 列表与日志

#### Q:（Legacy）Gateway 连接失败

检查项：
1. `PLUGINS_GATEWAY_URL` 是否正确
2. Gateway 服务是否启动（在 Instance 启动后自动启动）
3. WebSocket 端口 `8765` 是否开放

#### Q: 消息事件未触发

检查项：
1. 插件是否成功加载（见 `/api/admin/plugins/status`）
2. 插件是否注册了 `ctx.on('message', ...)` 且处理器内无抛错
3. 若使用 Koishi 兼容插件：检查是否受到 Legacy 订阅范围/中间件影响

---

## 参考资料

- [原生插件模板仓库](https://github.com/NapGram/plugin-template)
- [Legacy：Koishi 官方文档](https://koishi.chat/)
- [Legacy：Gateway 协议（Koishi v1，废弃）](Reference-Gateway-Protocol)

> 说明：平台运行时已内置 `@napgram/sdk`，插件可直接引用 SDK API；本地安装主要用于类型提示与开发体验。

---

## 相关页面

- [运维：插件配置](Operations-Plugins) - 环境变量参考
- [架构概览](Guide-Architecture) - 系统整体架构
- [开发指南](Guide-Development) - 开发环境搭建
