# 插件系统架构

NapGram 插件系统是**原生进程内运行时**：插件直接运行在 NapGram 进程内，通过事件总线接收事件，通过 `@napgram/sdk` 调用消息、实例、用户、群组、Web 与数据库能力。

当前版本不再加载 Koishi 插件，也不依赖 WebSocket Gateway。

## 架构概览

```
┌──────────────────────────────────────────────┐
│                 NapGram 进程                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Instance │  │ Instance │  │ Instance │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
│       └─────────────┴─────────────┘          │
│                     │                        │
│              ┌──────▼──────┐                 │
│              │PluginRuntime│                 │
│              │ EventBus    │                 │
│              │ Context/API │                 │
│              └──────┬──────┘                 │
│                     │                        │
│       ┌─────────────┴─────────────┐          │
│  ┌────▼─────┐              ┌──────▼──────┐   │
│  │  Plugins │              │  Web API    │   │
│  │ (native) │              │/api/admin/* │   │
│  └──────────┘              └─────────────┘   │
└──────────────────────────────────────────────┘
```

## 核心组件

| 组件 | 位置 | 职责 |
|---|---|---|
| `PluginRuntime` | `packages/core/plugin-kit/src/core/plugin-runtime.ts` | 启动、重载、状态报告 |
| `PluginLoader` | `packages/core/plugin-kit/src/core/plugin-loader.ts` | 模块加载与插件识别 |
| `PluginContext` | `packages/core/plugin-kit/src/core/plugin-context.ts` | 插件上下文与 API 注入 |
| `EventBus` / `EventPublisher` | `packages/core/plugin-kit/src/core/` | 事件订阅与发布 |
| 配置加载 | `packages/core/plugin-kit/src/internal/config.ts` | `plugins.yaml`、目录扫描、优先级 |
| 配置读写 | `packages/core/plugin-kit/src/store.ts` | 托管 `plugins.yaml` |
| 安装器 | `packages/core/plugin-kit/src/installer.ts` | 安装/升级/回滚/卸载 |
| 市场 | `packages/core/plugin-kit/src/marketplace.ts` | 市场索引与缓存 |
| SDK | `packages/sdk*` | 插件公开类型与工具 |

## 快速开始

### 1. 编写插件

创建 `data/plugins/hello.js`：

```javascript
export default {
  id: 'hello',
  name: 'Hello Plugin',
  version: '1.0.0',
  async install(ctx) {
    ctx.on('message', async (event) => {
      if (event.message.text === '你好') {
        await event.reply('你好呀！我是 NapGram 原生插件')
      }
    })
  },
}
```

### 2. 重载

```bash
curl -X POST http://localhost:8080/api/admin/plugins/reload \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

## 加载顺序与优先级

1. Builtin（低优先级）
2. `plugins.yaml` 声明的插件
3. `PLUGINS_DIR` 目录扫描

同 ID 时：`plugins.yaml` > 目录扫描 > Builtin。

- `PLUGINS_DIR` 默认 `${DATA_DIR}/plugins`，只扫描一层文件
- 支持 `.js` / `.mjs` / `.cjs`；`.ts` 需要 `PLUGINS_ALLOW_TS=1`
- 所有路径必须在 `DATA_DIR` 内

## 内置插件

清单：`packages/builtins/src/index.ts`。

- 适配器：`adapter-qq-napcat`、`adapter-qq-official`、`adapter-telegram-mtcute`
- 功能：`qq-interaction`、`refresh`、`recall`、`flags`、`request-handler`、`request-management`、`group-management`、`monitoring`、`statistics`
- 可选：`ping-pong`、`gateway`、`notifications`
- 管理：`admin-suite`、`permission-management`
- 前端：`web-assets`、`web-console`

覆盖/禁用示例：

```yaml
plugins:
  - id: ping-pong
    module: ./local/my-ping-pong.js
    enabled: true
  - id: gateway
    module: ./local/noop.js
    enabled: false
```

## 配置文件

路径：`DATA_DIR/plugins/plugins.yaml`

```yaml
plugins:
  - id: my-plugin
    module: ./my-plugin/1.0.0/index.js
    enabled: true
    config:
      key: value
```

字段：

- `id`：唯一 ID
- `module`：入口文件（相对 `plugins.yaml` 或绝对路径，必须在 `DATA_DIR`）
- `enabled`：默认 `true`
- `config`：传给 `install(ctx, config)`
- `source`：市场来源（系统写入）

## 安全边界

- **路径隔离**：插件模块必须在 `DATA_DIR` 下
- **权限声明**：`permissions`（network/filesystem/database/instances）目前是元数据，运行时不强制隔离；安装第三方插件前请自行审查代码
- **管理接口**：需要管理认证或 `PLUGIN_ADMIN_TOKEN`

## Web 管理接口

- `GET /api/admin/plugins`
- `POST /api/admin/plugins`
- `PATCH /api/admin/plugins/:id`
- `DELETE /api/admin/plugins/:id`
- `POST /api/admin/plugins/reload`
- `POST /api/admin/plugins/:id/reload`
- `GET /api/admin/plugins/status`
- `POST /api/admin/plugins/install`
- `POST /api/admin/plugins/:id/upgrade`
- `POST /api/admin/plugins/:id/rollback`
- `POST /api/admin/plugins/:id/uninstall`
- `GET /api/admin/plugins/:id/versions`
- `GET /api/admin/plugins/:id/logs`

市场接口：

- `GET/PUT/POST /api/admin/marketplaces`
- `DELETE /api/admin/marketplaces/:id`
- `POST /api/admin/marketplaces/refresh`
- `GET /api/admin/marketplaces/:id/index`
- `GET /api/admin/marketplaces/:id/plugins/:pluginId/readme`

## 市场安装

```bash
curl -X POST http://localhost:8080/api/admin/plugins/install \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "marketplaceId": "official",
    "pluginId": "my-plugin",
    "version": "1.0.0",
    "enabled": true,
    "reload": true
  }'
```

安装目录：`DATA_DIR/plugins/<pluginId>/<version>/`。

支持升级、回滚、卸载和版本查询。

## 调试

```bash
# 状态
curl http://localhost:8080/api/admin/plugins/status \
  -H "Authorization: Bearer $ADMIN_TOKEN"

# 单个插件日志
curl "http://localhost:8080/api/admin/plugins/my-plugin/logs?limit=100&level=error" \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

常见问题：

1. 插件未加载：检查路径是否在 `DATA_DIR`、`module` 是否正确、`.ts` 是否开启
2. 事件未触发：确认插件出现在 `loaded`、处理器无异常
3. 配置未生效：修改后需重载插件

## 相关页面

- [插件开发指南](Guide-Plugin-Development)
- [插件运维配置](Operations-Plugins)
- [插件配置与迁移](Dev-Plugin-Config-Migration)
- [Legacy：Gateway 协议（Koishi v1，废弃）](Reference-Gateway-Protocol)
