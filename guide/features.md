# 功能模块（Features）

NapGram 采用模块化的 Feature 设计：每个 Feature 专注一类能力，并围绕 `Instance` 组合运行。

## Forward（转发）

- 双向转发与方向开关（环境变量 `FORWARD_MODE` 与配对覆盖）
- 去重、防循环（如 `ignoreRegex` / `ignoreSenders`）
- 合并转发（ForwardMultiple）查询与展示（见 [管理 API：消息与合并转发](../api/admin-messages.md)）

## Media（媒体）

- 图片/语音/视频/文件等媒体处理与缓存
- 语音转码（依赖 `ffmpeg`，容器镜像已包含）
- TGS 转 GIF（镜像内包含 `lottie_to_png` 与 `gifski`，见 `../../Dockerfile`）

## Recall（撤回同步）

- QQ 撤回时，按 `ENABLE_AUTO_RECALL` 决定是否删除 TG 对应消息
- 依赖数据库 `Message` 映射（QQ seq/rand/pktnum ↔ TG msgId）

## Commands（命令系统）

- `/help`、`/status`、`/bind`、`/mode`、`/rm` 等管理/控制命令
- 群组管理命令（Phase 1/2）：禁言、踢人、改名片、全员禁言、设置管理员、改群名、头衔等
- 请求处理（Phase 3）：好友/加群申请的查看、同意、拒绝等

详见：[Telegram 命令参考](./commands.md)、[群组管理命令使用指南（高级）](./commands/group-management-advanced.md)、[请求处理与QQ交互使用指南](./commands/requests-and-qq-interaction.md)。

## Requests（请求处理与自动化）

数据库模型包含：

- `QQRequest`：好友/群请求的持久化
- `AutomationRule`：自动化审批/拒绝规则
- `RequestStatistics`：请求统计汇总

对应实现位于 `main/src/features/requests/*`。
