# 命令回复双向转发与过滤

NapGram 从 v0.1.0 起支持**命令回复双向转发**功能，允许 Bot 在收到命令时同时回复到 TG 和 QQ 两个平台。你可以通过**全局开关**、**Per-Pair 配置**以及**白名单/黑名单**精细控制哪些命令双向回复。

## 功能说明

### 默认行为

- 用户在 TG 发送 `/help`  
  → Bot **只在 TG** 回复帮助信息

- 用户在 QQ 发送 `/help`  
  → Bot **只在 QQ** 回复帮助信息

### 启用双向回复后

- 用户在 TG 发送 `/help`  
  → Bot **同时**在 TG 和 QQ 群回复

- 用户在 QQ 发送 `/help`  
  → Bot **同时**在 QQ 和 TG 群回复

## 快速开始

### 1. 全局启用

配置环境变量（方式不限）：

```bash
# 全局启用双向回复
COMMAND_REPLY_BOTH_SIDES=true
```

重启 NapGram 后，**所有配对的群组**默认启用双向回复（除非 Per-Pair 单独关闭）。

### 2. 测试

在 TG 群发送 `/help`，检查配对的 QQ 群是否也收到帮助消息。

## Per-Pair 配置

### 配置项

每个 `ForwardPair` 有以下配置字段：

#### `commandReplyMode`
- `"0"` - 只回复发起平台（禁用双向）
- `"1"` - 启用双向回复
- `null` - 使用环境变量 `COMMAND_REPLY_BOTH_SIDES` 的值

#### `commandReplyFilter`
- `"whitelist"` - 白名单模式
- `"blacklist"` - 黑名单模式
- `null` - 不过滤

#### `commandReplyList`
- 命令列表（逗号分隔）
- 示例：`"help,status,info"`
- 配合 `commandReplyFilter` 使用

### 通过数据库配置

```sql
-- 启用特定 pair 的双向回复
UPDATE "ForwardPair"
SET "commandReplyMode" = '1'
WHERE id = 1;

-- 禁用特定 pair 的双向回复
UPDATE "ForwardPair"
SET "commandReplyMode" = '0'
WHERE id = 2;
```

### 通过 Web UI 配置

> 📝 **注意**：Web UI 配置界面计划在后续版本中提供。

## 命令过滤

### 白名单模式

**场景**：只希望 `/help` 和 `/status` 双向回复，其他命令只回复发起平台。

```sql
UPDATE "ForwardPair"
SET 
  "commandReplyMode" = '1',
  "commandReplyFilter" = 'whitelist',
  "commandReplyList" = 'help,status'
WHERE id = 1;
```

**效果**：

| 命令 | 是否双向回复 |
|------|-------------|
| `/help` | ✅ 是 |
| `/status` | ✅ 是 |
| `/info` | ❌ 否（只回复发起平台） |
| `/bind` | ❌ 否（只回复发起平台） |
| 其他命令 | ❌ 否（只回复发起平台） |

### 黑名单模式

**场景**：不希望 `/bind` 和 `/unbind` 双向回复（避免绑定消息泄露到两边），其他命令允许双向。

```sql
UPDATE "ForwardPair"
SET 
  "commandReplyMode" = '1',
  "commandReplyFilter" = 'blacklist',
  "commandReplyList" = 'bind,unbind'
WHERE id = 1;
```

**效果**：

| 命令 | 是否双向回复 |
|------|-------------|
| `/bind` | ❌ 否（只回复发起平台） |
| `/unbind` | ❌ 否（只回复发起平台） |
| `/help` | ✅ 是 |
| `/status` | ✅ 是 |
| 其他命令 | ✅ 是 |

### 不过滤（默认）

如果不配置过滤规则，所有命令都遵循 `commandReplyMode` 设置。

```sql
UPDATE "ForwardPair"
SET 
  "commandReplyMode" = '1',
  "commandReplyFilter" = NULL,
  "commandReplyList" = NULL
WHERE id = 1;
```

## 配置优先级

```
Per-Pair 配置 > 环境变量 > 默认值（false）
```

**详细说明**：

1. 如果 `ForwardPair.commandReplyMode` 为 `'1'` → 启用双向回复
2. 如果 `ForwardPair.commandReplyMode` 为 `'0'` → 禁用双向回复
3. 如果 `ForwardPair.commandReplyMode` 为 `null` → 使用环境变量 `COMMAND_REPLY_BOTH_SIDES`
4. 如果环境变量未设置 → 默认为 `false`（禁用）

## 错误处理

### 找不到配对群

如果命令发起方没有配对群，Bot 会**自动降级到只回复发起平台**，不会报错。

```
用户在未绑定的 TG 群发送 /help
→ Bot 只在 TG 回复（因为没有对应的 QQ 群）
```

### 一侧发送失败

如果 QQ 或 TG 一侧发送失败，不影响另一侧。

```
TG 回复成功 ✅
QQ 回复失败 ❌（记录日志，但 TG 侧不受影响）
```

## 注意事项

1. **命令名称不含前缀**  
   在 `commandReplyList` 中写 `help` 而不是 `/help`

2. **大小写不敏感**  
   `Help` 和 `help` 等效

3. **空格会被忽略**  
   `"help, status, info"` 和 `"help,status,info"` 等效

4. **数据库 Migration**  
   相关表结构已包含在核心 Drizzle schema 中，容器启动时会自动执行迁移；无需手动运行 Prisma 命令。

5. **支持的命令**  
   目前只有 `/help` 集成了双向回复。其他命令（如 `/status`、`/info`）会在后续版本中逐步支持。

## 测试步骤

### 测试 1: 基本双向回复

1. 设置环境变量 `COMMAND_REPLY_BOTH_SIDES=true`
2. 重启 NapGram
3. 在 TG 群发送 `/help`
4. **验证**：TG 群和 QQ 群都收到帮助消息

### 测试 2: 白名单

1. 配置白名单只允许 `help`：
   ```sql
   UPDATE "ForwardPair" SET 
     "commandReplyFilter" = 'whitelist',
     "commandReplyList" = 'help'
   WHERE id = 1;
   ```
2. 在 TG 发送 `/help` → ✅ QQ 应该收到
3. 在 TG 发送 `/status` → ❌ QQ 不应该收到

### 测试 3: 黑名单

1. 配置黑名单禁止 `bind`：
   ```sql
   UPDATE "ForwardPair" SET 
     "commandReplyFilter" = 'blacklist',
     "commandReplyList" = 'bind'
   WHERE id = 1;
   ```
2. 在 TG 发送 `/bind` → ❌ QQ 不应该收到
3. 在 TG 发送 `/help` → ✅ QQ 应该收到

## 故障排查

### 问题 1: 双向回复未生效

**检查清单**：
- [ ] 环境变量 `COMMAND_REPLY_BOTH_SIDES` 是否为 `true`
- [ ] ForwardPair 的 `commandReplyMode` 是否为 `'1'` 或 `null`
- [ ] 是否有黑名单过滤了该命令
- [ ] 数据库是否已完成自动迁移（查看容器启动日志）
- [ ] 重启后配置是否生效

**查看日志**：

```bash
docker compose logs -f napgram | grep CommandContext
```

查找类似日志：
```
[CommandContext] Whitelist check for "help": allowed
[CommandContext] Replying to paired QQ group: 123456
```

### 问题 2: TypeScript 类型错误

修改数据库 schema 后类型未更新时，重新构建数据库包：

```bash
bun --dir packages/clients/database run build
```

### 问题 3: Migration 失败

- 确认 `DATABASE_URL` 已配置且数据库可连接
- 查看容器启动日志中的 Drizzle 迁移错误
- 处理步骤见 [升级与迁移](Operations-Upgrade)

## 相关链接

- [命令参考](Guide-Commands)
- [配置与环境变量](Guide-Configuration)
- [数据库模型参考](Reference-Database-Schema)
