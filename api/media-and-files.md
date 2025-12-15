# 头像、临时文件与富头信息

## QQ 头像

路由实现：`main/src/interfaces/qqAvatar.ts`。

- `/qqAvatar/:userId`
- `/api/avatar/qq/:userId`

该接口会从 `https://q1.qlogo.cn` 拉取头像并做 1 天缓存（HTTP cache-control）。

## Telegram 头像

路由实现：`main/src/interfaces/telegramAvatar.ts`。

- `/telegramAvatar/:instanceId/:userId`
- `/api/avatar/telegram/:instanceId/:userId`

会通过对应 `Instance` 的 TG 客户端下载 profile photo，并缓存为本地文件后返回。

## 临时文件

路由实现：`main/src/interfaces/tempFile.ts`。

- `/temp/:filename`

临时文件目录为 `${DATA_DIR}/temp`（见 `main/src/shared/utils/temp.ts`）。接口做了目录穿越防护。

## Rich Header（OG 信息页）

路由实现：`main/src/interfaces/richHeader.tsx`。

- `/richHeader/:apiKey/:userId`

用途：为 Telegram 等客户端提供可预览的成员信息页（包含 OG meta 与头像）。

