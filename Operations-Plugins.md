# 插件系统（原生运行时 / 市场）

NapGram 插件直接运行在 NapGram 进程内，通过原生事件总线收消息、通过原生 API 发消息（**不需要 WebSocket Gateway**）。

## 启用方式

原生插件运行时随 NapGram 一起启动。系统会依次加载：

1. Builtin 插件（`packages/builtins`）
2. `plugins.yaml` 中声明的插件
3. 本地插件目录中扫描到的文件

> 通过 Web 控制台/管理 API 操作插件时，需要 `ADMIN_TOKEN`（或 `PLUGIN_ADMIN_TOKEN`）。

## 运行时配置

- `PLUGINS_CONFIG_PATH`：插件清单路径（默认 `${DATA_DIR}/plugins/plugins.yaml`）
- `PLUGINS_DIR`：本地插件目录（默认 `${DATA_DIR}/plugins`，只扫描一层）
- `PLUGINS_ALLOW_TS=1`：允许加载 `.ts` 插件（仅建议开发环境）
- `PLUGINS_MARKETPLACES_PATH`：市场索引配置（默认 `${DATA_DIR}/plugins/marketplaces.yaml`）
- `PLUGINS_CACHE_DIR`：市场索引缓存（默认 `${DATA_DIR}/plugins/cache`）
- `PLUGIN_ADMIN_TOKEN`：插件管理接口的额外管理令牌（可选）

## 插件加载来源

可组合使用（路径必须在 `DATA_DIR` 下）：

- `PLUGINS_CONFIG_PATH` 指向的 JSON/YAML 文件
- `PLUGINS_DIR` 目录下的 `.js` / `.mjs` / `.cjs`（开发环境可加 `.ts`）

## 默认内置插件

清单来源：`packages/builtins/src/index.ts`。

### 默认启用

- 适配器：`adapter-qq-napcat`、`adapter-qq-official`、`adapter-telegram-mtcute`
- 功能：`qq-interaction`、`refresh`、`recall`、`flags`、`request-handler`、`request-management`、`group-management`、`monitoring`、`statistics`
- 管理：`admin-suite`（注册全部管理路由）、`permission-management`
- 前端：`web-assets`、`web-console`

### 默认关闭 / 条件启用

- `ping-pong`、`gateway`：默认关闭
- `notifications`：由 `ENABLE_OFFLINE_NOTIFICATION` 控制

> 单独的 `admin-auth`、`admin-instances`、`admin-pairs`、`admin-messages`、`admin-logs`、`admin-settings`、`admin-plugins`、`admin-database` 默认关闭，因为 `admin-suite` 已统一注册。

### 覆盖或禁用内置插件

在 `plugins.yaml` 中声明同名 `id`：

```yaml
plugins:
  - id: ping-pong
    module: ./local/my-ping-pong.js
    enabled: true

  - id: gateway
    module: ./local/noop.js
    enabled: false
```

## 配置示例

### 最小配置

```bash
ADMIN_TOKEN=your-secure-token
```

### 开发环境

```bash
ADMIN_TOKEN=dev-token
PLUGINS_ALLOW_TS=1
PLUGINS_DIR=/app/data/plugins
LOG_LEVEL=debug
```

### 生产环境

```bash
ADMIN_TOKEN=<strong-random-token>
PLUGINS_CONFIG_PATH=/app/data/plugins/plugins.yaml
PLUGINS_ALLOW_TS=0
```

## 插件目录结构

```
data/
└── plugins/
    ├── plugins.yaml          # 插件清单
    ├── marketplaces.yaml     # 市场索引
    ├── local-plugin.js       # 本地插件（PLUGINS_DIR 一层扫描）
    ├── my-plugin/            # Marketplace 安装目录
    │   ├── 1.0.0/
    │   └── 1.1.0/
    └── cache/                # 市场索引缓存
        └── marketplace-official.json
```

## 插件市场

官方市场仓库：[napgram-marketplace](https://github.com/NapGram/napgram-marketplace)

安装流程：

1. 添加市场索引
2. 刷新索引
3. 从市场安装插件

```bash
# 添加索引
curl -X POST http://localhost:8080/api/admin/marketplaces \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"id":"official","url":"https://example.com/market/index.json"}'

# 刷新
curl -X POST http://localhost:8080/api/admin/marketplaces/refresh \
  -H "Authorization: Bearer $ADMIN_TOKEN"

# 安装
curl -X POST http://localhost:8080/api/admin/plugins/install \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"marketplaceId":"official","pluginId":"my-plugin","version":"1.0.0","reload":true}'
```

## 管理接口

认证：`Authorization: Bearer <ADMIN_TOKEN>`、cookie `admin_token`，或 `PLUGIN_ADMIN_TOKEN`。

### 插件

- `GET /api/admin/plugins` - 列出插件
- `POST /api/admin/plugins` - 新增插件配置
- `PATCH /api/admin/plugins/:id` - 修改插件配置
- `DELETE /api/admin/plugins/:id` - 删除插件配置
- `POST /api/admin/plugins/reload` - 全量重载
- `POST /api/admin/plugins/:id/reload` - 单插件重载
- `GET /api/admin/plugins/status` - 运行时状态
- `POST /api/admin/plugins/install` - 从市场安装
- `POST /api/admin/plugins/:id/upgrade` - 升级
- `POST /api/admin/plugins/:id/rollback` - 回滚
- `POST /api/admin/plugins/:id/uninstall` - 卸载
- `GET /api/admin/plugins/:id/versions` - 已安装版本
- `GET /api/admin/plugins/:id/logs` - 插件日志

### 市场

- `GET /api/admin/marketplaces` - 列出索引
- `PUT /api/admin/marketplaces` - 整体替换索引配置
- `POST /api/admin/marketplaces` - 新增/更新单个索引
- `DELETE /api/admin/marketplaces/:id` - 删除索引
- `POST /api/admin/marketplaces/refresh` - 刷新索引缓存
- `GET /api/admin/marketplaces/:id/index` - 读取索引内容
- `GET /api/admin/marketplaces/:id/plugins/:pluginId/readme` - 插件 README

## 插件开发

- [插件开发指南](Guide-Plugin-Development)
- [插件系统架构](Guide-Plugin-System)
- [插件模板](https://github.com/NapGram/napgram-plugin-template)

## Legacy：Koishi PluginHost / WebSocket Gateway（已废弃）

以下环境变量仅用于早期 Koishi PluginHost + WebSocket Gateway 方案，当前原生插件系统**不需要**：

- `PLUGINS_ENABLED=1`
- `PLUGINS_GATEWAY_URL=ws://127.0.0.1:8765`
- `PLUGINS_INSTANCES=0,1`
- `PLUGINS_DEBUG_SESSIONS=1`
