# 管理 API：配对（ForwardPair）

路由实现：`main/src/interfaces/pairs.ts`。

所有接口都需要认证（`Authorization: Bearer <token>`）。

## GET /api/admin/pairs

查询参数（部分）：

- `page`：默认 1
- `pageSize`：默认 20
- `instanceId`：按实例过滤
- `search`：按 QQ/TG id 模糊搜索
- `withNames=true`：尝试解析 QQ 群名与 TG chat 标题（会额外调用客户端接口）

## GET /api/admin/pairs/:id

获取单个配对详情。

## POST /api/admin/pairs

创建配对。

请求体字段（示意）：

- `qqRoomId`：QQ 群号（字符串或数字）
- `tgChatId`：Telegram chat id（字符串或数字）
- `tgThreadId`：可选（论坛话题 thread id）
- `instanceId`：默认 0
- `forwardMode`：`00|01|10|11`（可选，覆盖环境默认值）
- `nicknameMode`：`00|01|10|11`（可选）
- `ignoreRegex`：可选
- `ignoreSenders`：可选（逗号分隔）

## PUT /api/admin/pairs/:id

更新配对（仅更新可选字段，如 `forwardMode/nicknameMode/ignore*`）。

## DELETE /api/admin/pairs/:id

删除配对。

## GET /api/admin/pairs/:id/statistics

返回该配对的消息数量与最后消息时间。

