# 常见问题排查

## 启动就退出：环境变量解析错误

NapGram 会对关键环境变量做校验（见 `main/src/domain/models/env.ts`）。常见原因：

- `TG_API_ID / TG_API_HASH / TG_BOT_TOKEN` 缺失
- `LISTEN_PORT`、`OFFLINE_NOTIFICATION_COOLDOWN` 等数值不是纯数字
- `NAPCAT_WS_URL` / `WEB_ENDPOINT` / `UI_PROXY` 不是合法 URL

对照你部署时设置的环境变量逐项检查（可参考 [环境变量速查](Reference-Env-Vars)）。

## 控制台能打开但无法登录

- 确认 `ADMIN_TOKEN`：
  - 容器日志会输出 token（未配置会自动生成临时 token）
- 若频繁重启导致 token 变化，请在部署环境变量中固定 `ADMIN_TOKEN`
- API 调用可使用 `Authorization: Bearer <token>`（见 [认证 API](API-Auth)）

## 无法连接 NapCat（QQ 侧）

- 检查 `NAPCAT_WS_URL` 是否能从 NapGram 容器访问（网络/容器网络）
- 检查 NapCat 是否启用 WebSocket，端口是否正确
- 如果媒体/合并转发异常，确认 NapCat 的数据目录是否正确挂载到 `/app/.config/QQ`

## 媒体无法显示或下载

- `WEB_ENDPOINT` 需要是「Telegram 客户端可访问」的地址
  - 局域网/公网/反代场景要按实际填写
- 检查挂载：
  - NapCat 数据目录挂载到 `/app/.config/QQ`
  - `DATA_DIR` 持久化挂载（日志/缓存/临时文件）

## 数据库相关错误（Prisma / Postgres）

- 检查 `DATABASE_URL`
- 首次启动需要初始化：
  - 容器模式通常执行 `prisma migrate deploy` 或 `prisma db push`
- 如果升级后 schema 变化，建议按 [升级与迁移](Operations-Upgrade) 的步骤做迁移

## 转发循环或刷屏

- 给配对设置 `ignoreRegex`（忽略特定内容）
- 设置 `ignoreSenders`（忽略某些 QQ 发送者）
- 临时关闭某一方向转发：
  - 全局：`FORWARD_MODE`
  - 配对级：`ForwardPair.forwardMode`
