# 管理 API：系统日志

路由实现：`main/src/interfaces/logs.ts`。

## GET /api/admin/logs

用途：读取最近日志（需要认证）。

查询参数：

- `limit`：默认 100
- `level`：可选（按 `INFO/WARN/ERROR...` 过滤，大小写不敏感）

读取策略（简述）：

- 优先读取当日/昨日日志文件（`${LOG_DIR}/${YYYY-MM-DD}.1.log`）
- 回退到 `LOG_FILE` 指定的路径

