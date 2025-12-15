# 管理 API：实例与 QQBot

路由实现：`main/src/interfaces/instances.ts`。

所有接口都需要认证（`Authorization: Bearer <token>`）。

## GET /api/admin/instances

查询参数：

- `page`：默认 1
- `pageSize`：默认 20

返回字段中，`owner`、`uin` 等 BigInt 会转换为字符串。

## GET /api/admin/instances/:id

获取单个实例详情（包含 `qqBot`、`ForwardPair`）。

## POST /api/admin/instances

请求体（示意）：

```json
{ "owner": "123456", "workMode": "", "qqBotId": 1 }
```

## PUT /api/admin/instances/:id

可更新字段：`owner`、`workMode`、`isSetup`、`flags`。

## DELETE /api/admin/instances/:id

删除实例。

## GET /api/admin/qqbots

获取所有 QQBot 配置（返回中会隐藏密码为 `******`）。

## POST /api/admin/qqbots

创建 QQBot 配置。

字段（示意）：

- `type`：`oicq|napcat`（默认 `napcat`）
- `wsUrl`：NapCat WS 地址（可选）
- `signApi` / `signVer`：签名相关配置（可选）

