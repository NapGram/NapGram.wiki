# 监控 API

路由实现：`main/src/interfaces/monitoring.ts`。

默认不要求认证（如果你在公网暴露端口，建议自行在网关/反代层加保护）。

## GET /api/monitor/performance

返回：

- `uptime`、`messagesPerSecond`
- `avgLatency/p50/p95/p99`
- `errorRate`、`cacheHitRate`
- `memoryUsageMB`

## GET /api/monitor/cache

返回各类缓存的统计信息（user/group/media/config）。

## GET /api/monitor/health

返回 `healthy|degraded|unhealthy` 与关键指标摘要。

## POST /api/monitor/stats/print

触发把统计信息打印到日志。

