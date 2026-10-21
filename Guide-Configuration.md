# 配置与环境变量

NapGram 通过环境变量配置，启动时由 `packages/core/env-kit/src/env.ts` 使用 Zod 解析与校验；校验失败会直接退出。

## 路径与数据目录

- `DATA_DIR`：数据根目录（默认 `<工作目录>/data`）
- `CACHE_DIR`：缓存目录（默认 `${DATA_DIR}/cache`）
- `LOG_FILE`：日志文件（默认 `${DATA_DIR}/logs/app.log`）
- 临时文件目录：`${DATA_DIR}/temp`（用于 `/temp/:filename`）
- 插件目录：`${DATA_DIR}/plugins`（见 [插件运维配置](Operations-Plugins)）

## 日志

- `LOG_LEVEL`：主日志级别（`trace|debug|info|warn|error|fatal|mark|off`，默认 `info`）
- `LOG_FILE_LEVEL`：落盘日志级别（默认 `debug`）
- `LOG_RETENTION_DAYS`：日志保留天数（默认 `30`）
- `TG_LOG_LEVEL`：Telegram 侧日志（`none|error|warn|info|debug`，默认 `warn`）
- `OICQ_LOG_LEVEL`：QQ 侧日志级别（默认 `warn`）

## NapCat（QQ 侧）

- `NAPCAT_WS_URL`：NapCat WebSocket URL（示例：`ws://napcat:3001`）
- `NAPCAT_WS_TOKEN`：NapCat WebSocket token（如启用）
- `QQ_OFFICIAL_*`：QQ 官方机器人（`APP_ID` / `APP_SECRET` / `SANDBOX` 等），与 NapCat 适配器二选一
- `SIGN_API` / `SIGN_VER`：签名服务地址与版本（按需）

> `NAPCAT_WS_URL` 在实例 `0` 有自动使用的逻辑。

## Telegram（TG 侧）

- `TG_API_ID` / `TG_API_HASH` / `TG_BOT_TOKEN`：必填
- `TG_CONNECTION`：`tcp`（默认）或 `websocket`
- `TG_INITIAL_DCID` / `TG_INITIAL_SERVER`：可选的初始 DC 指定
- `TG_USE_TEST_DC`：是否使用测试 DC（默认 `false`）
- `TG_MEDIA_TTL_SECONDS`：Telegram 媒体消息的 TTL（可选）
- `IPV6`：是否启用 IPv6（默认 `false`）

## 代理

- `PROXY_URL`：完整代理 URL（优先，例如 `socks5://user:pass@host:7891`）
- `PROXY_TYPE`：使用 `PROXY_IP/PROXY_PORT` 时的代理类型（默认 `socks5`）
- `PROXY_IP` / `PROXY_PORT` / `PROXY_USERNAME` / `PROXY_PASSWORD`：分项代理配置

> 优先级：`PROXY_URL`（或 `PROXY`）> `PROXY_IP/PROXY_PORT`。

## 数据库

- `DATABASE_URL`：PostgreSQL 连接串
  - 代码中虽有本地默认值，生产环境必须显式配置
  - 容器 entrypoint 会使用它执行 Drizzle 迁移

## Web 与控制台

- `LISTEN_PORT`：监听端口（默认 `8080`）
- `WEB_ENDPOINT`：对外可访问的基地址（用于生成媒体/头像链接）
- `INTERNAL_WEB_ENDPOINT`：容器内访问基地址（可选）
- `RICH_HEADER_VERSION`：富头像/预览链接缓存版本号
- `UI_PATH`：静态资源目录（默认自动探测 `web/dist`；镜像内为 `/app/public`）
- `UI_PROXY`：将前端请求反向代理到指定 URL（通常用于本地开发前端）

## 管理认证

- `ADMIN_TOKEN`：管理后台与管理 API 的 token
  - 未设置时启动会自动生成临时 token 并打印（见 `docker-entrypoint.sh`）
  - 可通过 `Authorization: Bearer <token>` 或 cookie `admin_token` 传递
- `ADMIN_QQ` / `ADMIN_TG`：系统所有者（超级管理员），权限插件使用
- `ADMIN_ALERT_TG`：掉线/重连通知接收者（可选）
- `SHOW_FULL_TOKEN`：是否在日志中输出完整 token（仅调试用）

## 转发与显示模式

- `FORWARD_MODE`：两位字符串，第一位 QQ→TG，第二位 TG→QQ（`0/1`，默认 `11`）
- `SHOW_NICKNAME_MODE`：同上，控制是否显示昵称（默认 `11`）
- `COMMAND_REPLY_BOTH_SIDES`：命令回复是否同时发送到 TG 和 QQ（默认 `false`）
- `COMMAND_POLICY`：命令触发策略 `slash|mention|off`（默认 `slash`）

> 每个配对（`ForwardPair`）还可以用 `forwardMode/nicknameMode` 覆盖全局默认值。

## 撤回与通知

- `ENABLE_AUTO_RECALL`：QQ 撤回时是否删除 TG 对应消息（默认 `true`）
- `SYSTEM_MESSAGE_RECALL_SECONDS`：系统消息自动撤回延迟（秒，默认 `60`，`0` 表示禁用）
- `ENABLE_OFFLINE_NOTIFICATION`：是否发送掉线/重连通知（默认 `true`）
- `OFFLINE_NOTIFICATION_COOLDOWN`：通知冷却（毫秒，默认 `3600000`）

## 媒体与其他开关

- `FFMPEG_PATH` / `FFPROBE_PATH`：外部可执行文件路径（留空使用 PATH）
- `TGS_TO_GIF`：TGS 转 GIF 命令（默认 `tgs_to_gif`）
- `DISABLE_FILE_UPLOAD_TIP`：禁用文件上传提示
- `IMAGE_SUMMARY`：图片摘要/识别策略
- `ENABLE_FEATURE_MANAGER`：功能管理器开关
- `ERROR_REPORTING`：错误上报开关（默认 `1`）

## 构建信息

- `REPO` / `REF` / `COMMIT`：展示在管理页面的构建信息（默认 `Local Build`）

> 完整清单以 `packages/core/env-kit/src/env.ts` 为准；本文档只列出常用项。
