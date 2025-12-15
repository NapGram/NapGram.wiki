# 环境变量速查

更完整的解释请先阅读：[配置与环境变量](../guide/configuration.md)。

## 必填（最小可运行）

- `TG_API_ID`
- `TG_API_HASH`
- `TG_BOT_TOKEN`
- `DATABASE_URL`

## 强烈建议

- `NAPCAT_WS_URL`：QQ 侧接入地址
- `WEB_ENDPOINT`：用于生成媒体/头像链接
- `ADMIN_TOKEN`：固定管理 token

## 常用可选

- `LISTEN_PORT`：默认 8080
- `TG_CONNECTION`：`tcp|websocket`
- `PROXY_IP/PROXY_PORT`：代理
- `FORWARD_MODE` / `SHOW_NICKNAME_MODE`：转发与昵称显示开关
- `ENABLE_AUTO_RECALL`：撤回同步
- `ENABLE_OFFLINE_NOTIFICATION` / `OFFLINE_NOTIFICATION_COOLDOWN`：掉线通知
- `UI_PATH` / `UI_PROXY`：控制台静态资源来源
