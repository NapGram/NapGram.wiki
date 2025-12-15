# 安全与暴露面

## ADMIN_TOKEN 的管理

- 建议在 `.env` 固定 `ADMIN_TOKEN`，避免重启导致 token 变化
- 不要把 token 提交到公开仓库或聊天记录

## API 暴露

- 管理接口：`/api/admin/*`（需要认证）
- 监控接口：`/api/monitor/*`（默认不需要认证）

如果你将 `8080` 暴露到公网，建议：

- 在反代层做 IP 白名单/Basic Auth/二次认证
- 仅通过内网或 VPN 访问管理面板

## WEB_ENDPOINT

`WEB_ENDPOINT` 会被用于生成外链（头像/媒体/OG）。若设置为公网地址，请确保：

- 反代与 TLS 配置正确
- 不暴露不需要的路径（按需做路由限制）

