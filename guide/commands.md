# Telegram 命令参考

命令由 CommandsFeature 处理。不同命令可能要求「实例管理员」或「QQ群权限（群主/管理员）」；建议结合实际权限与错误提示使用。

## 常用命令（概览）

来自主仓库 `README.md` 的常用命令整理如下（以实际版本为准）：[README.md](https://github.com/NapLink/NapGram/blob/main/README.md)

- `/help`：帮助
- `/status`：运行状态
- `/bind` / `/unbind`：绑定/解绑 TG chat 与 QQ 群
- `/mode`：转发显示模式（昵称/转发开关）
- `/rm`：撤回消息（回复消息/批量）
- `/forwardoff` / `/forwardon`：暂停/恢复双向转发（管理员）
- `/disable_qq_forward` / `/enable_qq_forward`：关闭/开启 QQ→TG（管理员）
- `/disable_tg_forward` / `/enable_tg_forward`：关闭/开启 TG→QQ（管理员）
- `/refresh` / `/refresh_all`：刷新群头像/简介（管理员）
- `/flags`：实验性功能开关（管理员）
- `/info`：查看群/消息详情

## 群组管理命令（Phase 1/2）

- 基础群组管理命令：[群组管理命令使用指南（基础）](./commands/group-management-basic.md)
  - `/ban`、`/unban`、`/kick`、`/card`
- 高级群组管理命令：[群组管理命令使用指南（高级）](./commands/group-management-advanced.md)
  - `/muteall`、`/admin`、`/groupname`、`/title` 等（含中文别名）

## 请求处理与 QQ 交互（Phase 3）

详见 [请求处理与QQ交互使用指南](./commands/requests-and-qq-interaction.md)：

- 请求管理：`/pending`、`/approve`、`/reject`
- QQ 交互：`/like`、`/honor` 等

## 使用建议

- 尽量使用「回复消息」的命令形式（如 `/ban [时长]`、`/rm`），可减少手动输入目标 QQ 号的错误。
- 如果命令提示权限不足，请先确认：
  - 你的 QQ 账号在对应 QQ 群中的角色（群主/管理员/成员）
  - Telegram 侧是否具备实例管理员权限（部分管理命令需要）
