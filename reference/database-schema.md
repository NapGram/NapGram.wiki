# 数据库模型概览（Prisma）

Schema：`main/prisma/schema.prisma`。

本页只做高层概览，便于理解系统如何持久化核心数据。

## 核心表

- `Instance`：实例
- `QqBot`：QQ Bot 配置（类型 `oicq|napcat` 等）
- `ForwardPair`：配对（QQ room ↔ TG chat/thread），含 `apiKey`（UUID）
- `Message`：消息映射（用于撤回、查询、统计）
- `ForwardMultiple`：合并转发索引（`resId/fileName/fromPairId`）

## 管理后台认证

- `AdminUser`：管理员账号
- `AdminSession`：会话 token
- `AccessToken`：独立访问 token
- `AdminAuditLog`：审计日志
- `GlobalConfig`：可选的全局配置键值

## 请求处理与自动化（Phase 3/4）

- `QQRequest`：好友/加群请求
- `AutomationRule`：自动化审批/拒绝规则
- `RequestStatistics`：请求统计汇总

