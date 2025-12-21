# Telegram 命令参考

命令由 CommandsFeature 处理。不同命令可能要求「实例管理员」或「QQ群权限（群主/管理员）」；建议结合实际权限与错误提示使用。

## 常用命令（概览）

来自主仓库 `README.md` 的常用命令整理如下（以实际版本为准）：[README.md](https://github.com/NapGram/NapGram/blob/main/README.md)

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

- 基础群组管理命令：[群组管理命令使用指南（基础）](Commands-Group-Management-Basic)
  - `/ban`、`/unban`、`/kick`、`/card`
- 高级群组管理命令：[群组管理命令使用指南（高级）](Commands-Group-Management-Advanced)
  - `/muteall`、`/admin`、`/groupname`、`/title` 等（含中文别名）

## 请求处理与 QQ 交互（Phase 3）

详见 [请求处理与QQ交互使用指南](Commands-Requests-And-QQ-Interaction)：

- 请求管理：`/pending`、`/approve`、`/reject`
- QQ 交互：`/like`、`/honor` 等

## 在输入框显示命令提示（BotFather /setcommands）

Telegram 客户端在输入框里输入 `/` 时显示的「命令提示」，来源于 BotFather 配置的 command list，与 NapGram 是否已实现命令是两回事。

配置步骤：

1. 打开 `@BotFather`
2. 发送 `/setcommands`
3. 选择你的 bot
4. 选择作用范围（推荐先选 `default`；也可以按需选择 `all private chats`、`all group chats` 等）
5. 粘贴并发送下面这段（命令名只能是英文/数字/下划线，因此不会包含中文别名）

```text
help - 显示帮助信息
status - 显示机器人状态
bind - 绑定指定 QQ 群到当前 TG 聊天
unbind - 解绑当前 TG 聊天关联的 QQ 群
rm - 撤回消息（回复撤回单条，或 /rm 数字 批量撤回）
forwardoff - 暂停双向转发
forwardon - 恢复双向转发
disable_qq_forward - 停止 QQ → TG 的转发
enable_qq_forward - 恢复 QQ → TG 的转发
disable_tg_forward - 停止 TG → QQ 的转发
enable_tg_forward - 恢复 TG → QQ 的转发
info - 查看本群或选定消息的详情
poke - 戳一戳
nick - 获取/设置 QQ 群名片
ban - 禁言群成员
unban - 解除群成员禁言
kick - 踢出群成员
card - 设置群成员名片
refresh - 刷新当前群组的头像和简介
refresh_all - 刷新所有群组的头像和简介
flags - 管理实验性功能标志
q - 生成 QuotLy 引用图片
muteall - 开启全员禁言（仅群主）
unmuteall - 关闭全员禁言（仅群主）
admin - 设置/取消群管理员（仅群主）
groupname - 修改群名称
title - 设置群成员专属头衔（仅群主）
pending - 查看待处理申请
approve - 批准申请
reject - 拒绝申请
like - QQ 点赞
honor - 查看群荣誉榜单
reqstats - 查看请求统计
approveall - 批量批准待处理请求
rejectall - 批量拒绝待处理请求
```

常见问题：

- 配置后没立刻出现：Telegram 对命令列表有缓存，通常退出重进聊天/重启客户端后生效。
- 想清空命令列表：在 BotFather 用 `/deletecommands`。

## 使用建议

- 尽量使用「回复消息」的命令形式（如 `/ban [时长]`、`/rm`），可减少手动输入目标 QQ 号的错误。
- 如果命令提示权限不足，请先确认：
  - 你的 QQ 账号在对应 QQ 群中的角色（群主/管理员/成员）
  - Telegram 侧是否具备实例管理员权限（部分管理命令需要）
