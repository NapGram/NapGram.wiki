# 管理 API：消息与合并转发

路由实现：`main/src/interfaces/messages.ts`。

## GET /api/admin/messages

用途：管理端消息列表查询（需要认证）。

查询参数（部分）：

- `page`：默认 1
- `limit`：默认 20（最大 1000）
- `search`：在 `brief`、`tgMessageText` 中搜索
- `from` / `to`：按时间戳（秒）过滤
- `sortBy`：`id|time`（默认 `id`）
- `sortDir`：`asc|desc`（默认 `desc`）

## GET /api/messages/:uuid

用途：获取合并转发（ForwardMultiple）的内容（不需要认证）。

兼容路由（UI 可能使用）：

- `/api/messages/merged/:uuid`
- `/messages/:uuid`
- `/messages/merged/:uuid`

实现说明：

- 服务会从数据库 `ForwardMultiple` 读取 `resId/fileName/fromPairId`
- 然后通过对应实例的 QQ 客户端调用 `getForwardMsg(resId, fileName)`
- 结果会进行嵌套转发处理并缓存 60s（TTL）

