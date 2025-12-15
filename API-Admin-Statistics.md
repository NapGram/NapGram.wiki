# 管理 API：统计

路由实现：`main/src/interfaces/statistics.ts`。

## GET /api/admin/statistics/overview

返回配对数、实例数、消息总数、今日消息数等概览。

## GET /api/admin/statistics/messages/trend

查询参数：

- `days`：默认 7（范围 1~90）

按天返回消息趋势数组。

## GET /api/admin/statistics/pairs/activity

返回 Top 配对活跃度（按消息量排序，最多 10）。

## GET /api/admin/statistics/instances/status

返回实例在线/离线统计与配对数量。

## GET /api/admin/statistics/messages/recent

查询参数：

- `limit`：默认 20（范围 1~100）

返回最近消息简要信息。

## GET /api/admin/statistics/performance

返回最近 1 小时消息速率等简单指标。

