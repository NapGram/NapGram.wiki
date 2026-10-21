# 环境变量速查

完整说明见 [配置与环境变量](Guide-Configuration)。源码定义：`packages/core/env-kit/src/env.ts`。

## 必填

- `TG_API_ID`
- `TG_API_HASH`
- `TG_BOT_TOKEN`

## 强烈建议

- `DATABASE_URL`：PostgreSQL 连接串（生产必须显式设置）
- `NAPCAT_WS_URL`：QQ 侧接入地址
- `WEB_ENDPOINT`：Telegram 客户端可访问的对外地址
- `ADMIN_TOKEN`：固定管理 token（不设置则每次启动生成临时 token）
- `ADMIN_QQ` / `ADMIN_TG`：系统所有者，用于权限管理

## 常用可选

| 变量 | 默认值 | 说明 |
|---|---|---|
| `LISTEN_PORT` | `8080` | Web 监听端口 |
| `DATA_DIR` | `./data` | 数据根目录 |
| `CACHE_DIR` | `${DATA_DIR}/cache` | 缓存目录 |
| `LOG_LEVEL` | `info` | 主日志级别 |
| `LOG_FILE_LEVEL` | `debug` | 落盘日志级别 |
| `LOG_RETENTION_DAYS` | `30` | 日志保留天数 |
| `TG_CONNECTION` | `tcp` | `tcp` 或 `websocket` |
| `TG_USE_TEST_DC` | `false` | 使用 Telegram 测试 DC |
| `IPV6` | `false` | 启用 IPv6 |
| `PROXY_URL` | 空 | 完整代理 URL（优先） |
| `PROXY_IP` / `PROXY_PORT` | 空 | 分项代理配置 |
| `PROXY_TYPE` | `socks5` | 分项代理类型 |
| `FORWARD_MODE` | `11` | 两位开关：QQ→TG、TG→QQ |
| `SHOW_NICKNAME_MODE` | `11` | 两位开关：是否显示昵称 |
| `COMMAND_POLICY` | `slash` | `slash` / `mention` / `off` |
| `COMMAND_REPLY_BOTH_SIDES` | `false` | 命令回复同时发往两侧 |
| `ENABLE_AUTO_RECALL` | `true` | 撤回同步 |
| `ENABLE_OFFLINE_NOTIFICATION` | `true` | 掉线通知 |
| `OFFLINE_NOTIFICATION_COOLDOWN` | `3600000` | 通知冷却（毫秒） |
| `SYSTEM_MESSAGE_RECALL_SECONDS` | `60` | 系统消息自动撤回延迟（秒） |
| `UI_PATH` | 自动探测 | 控制台静态资源目录（镜像内 `/app/public`） |
| `UI_PROXY` | 空 | 前端开发服务器反代地址 |
| `INTERNAL_WEB_ENDPOINT` | 空 | 容器内访问地址 |
| `ERROR_REPORTING` | `1` | 错误上报开关 |

## 插件相关

- `PLUGINS_CONFIG_PATH`：插件清单路径（默认 `${DATA_DIR}/plugins/plugins.yaml`）
- `PLUGINS_DIR`：本地插件目录（默认 `${DATA_DIR}/plugins`，只扫描一层）
- `PLUGINS_ALLOW_TS`：设为 `1` 允许加载 `.ts` 插件（仅建议开发环境）
- `PLUGINS_MARKETPLACES_PATH`：市场索引配置（默认 `${DATA_DIR}/plugins/marketplaces.yaml`）
- `PLUGINS_CACHE_DIR`：市场索引缓存（默认 `${DATA_DIR}/plugins/cache`）
- `PLUGIN_ADMIN_TOKEN`：插件管理接口的额外管理令牌（可选）

## 已废弃（Legacy）

以下变量仅用于早期 Koishi PluginHost + WebSocket Gateway 方案，当前原生插件系统**不需要**：

- `PLUGINS_ENABLED`
- `PLUGINS_GATEWAY_URL`
- `PLUGINS_INSTANCES`
- `PLUGINS_DEBUG_SESSIONS`
