# 管理 API：系统设置

路由实现：`main/src/interfaces/settings.ts`。

设置以 JSON 文件形式落在 `${DATA_DIR}/config.json`。

## GET /api/admin/settings

读取配置；若文件不存在会返回默认配置。

## PUT /api/admin/settings

更新配置；写入时会自动追加：

- `updatedAt`：ISO 时间
- `updatedBy`：操作者 userId

请求体字段（可选）：

- `systemName`
- `enableAutoBackup`
- `enableNotifications`
- `qqToTgForward` / `tgToQqForward`
- `showNickname`
- `autoRecallMessage`
- `messageCacheHours`（1~168）
- `maxConcurrentConnections`（1~100）
- `enableMessageCompression`
- `enableIpWhitelist`
- `enableOperationLog`

