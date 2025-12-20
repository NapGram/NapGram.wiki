# API 文档

NapGram 的 Web API 由 Fastify 提供（入口：`main/src/interfaces/index.ts`）。

## 分类

- [认证](API-Auth)
- 管理接口（需要认证）：
  - [实例与 QQBot](API-Admin-Instances)
  - [配对](API-Admin-Pairs)
  - [消息与合并转发](API-Admin-Messages)
  - [日志](API-Admin-Logs)
  - [系统设置](API-Admin-Settings)
  - [统计](API-Admin-Statistics)
  - [数据库管理](API-Admin-Database)
- [监控（默认无需认证）](API-Monitoring)
- [头像/临时文件](API-Media-And-Files)

## 认证方式（概要）

管理接口一般使用 `authMiddleware` 校验 token：

- Header：`Authorization: Bearer <token>`
- Cookie：`admin_token=<token>`
- Query：`?token=<token>`（仅少数场景）

Token 的来源：

- `ADMIN_TOKEN`（环境变量 token）
- Access Token（数据库 `AccessToken`）
- Session Token（数据库 `AdminSession`，由登录创建）

详见：[认证 API](API-Auth)。
