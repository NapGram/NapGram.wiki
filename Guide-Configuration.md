# 配置与环境变量

NapGram 主要通过环境变量配置（示例：`../../main/.env.example`），并在运行时由 `main/src/domain/models/env.ts` 解析与校验。

## 路径与数据目录

- `DATA_DIR`：数据根目录（默认 `./data`）
- `CACHE_DIR`：缓存目录（默认 `${DATA_DIR}/cache`）
- 日志文件默认：`${DATA_DIR}/logs/app.log`
- 临时文件目录：`${DATA_DIR}/temp`（用于 `/temp/:filename`）

## 日志

- `LOG_LEVEL`：主日志级别（`trace|debug|info|warn|error|fatal|mark|off`）
- `LOG_FILE_LEVEL`：落盘日志级别
- `LOG_FILE`：落盘路径
- `TG_LOG_LEVEL`：Telegram 侧日志（`none|error|warn|info|debug`）
- `OICQ_LOG_LEVEL`：兼容 oicq 相关日志级别

## NapCat（QQ 侧）

- `NAPCAT_WS_URL`：NapCat WebSocket URL（示例：`ws://napcat:3001`）

> 注：`NAPCAT_WS_URL` 在实例 `0` 有自动使用的逻辑（见 `main/src/domain/models/env.ts` 注释）。

## Telegram（TG 侧）

- `TG_API_ID` / `TG_API_HASH` / `TG_BOT_TOKEN`：必填
- `TG_CONNECTION`：`tcp`（默认）或 `websocket`
- `TG_INITIAL_DCID` / `TG_INITIAL_SERVER`：可选的初始 DC 指定
- `TG_USE_TEST_DC`：是否使用测试 DC（`true/false`）
- `IPV6`：是否启用 IPv6（`true/false`）

## 代理

- `PROXY_IP` / `PROXY_PORT`
- `PROXY_USERNAME` / `PROXY_PASSWORD`

## 数据库

- `DATABASE_URL`：PostgreSQL 连接串（必填）

## Web 与控制台

- `LISTEN_PORT`：监听端口（默认 `8080`）
- `WEB_ENDPOINT`：对外可访问的基地址（用于生成链接、OG 图等）
- `INTERNAL_WEB_ENDPOINT`：容器内访问基地址（可选）
- `UI_PATH`：静态资源目录（存在时提供 SPA）
- `UI_PROXY`：将所有请求反向代理到指定 URL（通常用于本地开发前端）

## 管理认证

- `ADMIN_TOKEN`：管理后台与管理 API 的 token
  - 未设置时启动会自动生成临时 token（见 `main/src/index.ts`）
  - 可通过 `Authorization: Bearer <token>` 或 cookie `admin_token` 传递

## 转发与显示模式

- `FORWARD_MODE`：两位字符串，第一位 QQ→TG，第二位 TG→QQ（`0/1`）
  - `00` 全禁用，`11` 双向
- `SHOW_NICKNAME_MODE`：同上，用于控制是否显示昵称

> 说明：每个配对（`ForwardPair`）还可以用 `forwardMode/nicknameMode` 覆盖环境变量默认值。

## 撤回与通知

- `ENABLE_AUTO_RECALL`：QQ 撤回时是否删除 TG 对应消息（默认 `true`）
- `ENABLE_OFFLINE_NOTIFICATION`：是否向管理员发送掉线/重连通知（默认 `true`）
- `OFFLINE_NOTIFICATION_COOLDOWN`：通知冷却（毫秒，默认 3600000）

## 其他开关

- `DISABLE_FILE_UPLOAD_TIP`
- `ENABLE_FEATURE_MANAGER`
- `POSTHOG_OPTOUT`

## 命令回复双向转发

- `COMMAND_REPLY_BOTH_SIDES`：命令回复是否同时发送到 TG 和 QQ（默认 `false`）
  - `true`：全局启用双向回复
  - `false`：只回复到命令发起平台

> 详细说明见 [命令回复双向转发与过滤](Guide-Command-Reply-Filter)
