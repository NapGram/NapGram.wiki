# 请求处理与QQ交互使用指南

本文档介绍 NapGram Phase 3 新增的请求处理功能和QQ交互增强命令。这些功能允许通过Telegram管理QQ好友/加群申请，以及使用点赞和群荣誉等QQ特色功能。

相关入口：

- [首页](../../Home.md)
- [命令总览](../commands.md)

## 📋 前提条件

- ✅ 已启动 Telegram 端和QQ端的连接
- ✅ 已完成数据库迁移（`npx prisma migrate deploy`）
- ✅ Bot 账号在 QQ 中拥有相应权限
- ✅ Telegram 聊天已绑定到对应的 QQ 群（QQ交互命令）

## 🔐 权限说明

### 请求管理命令

所有请求管理命令（`/pending`, `/approve`, `/reject`）需要：
- ✅ Telegram 实例管理员权限
- ✅ 请求必须属于当前实例

### QQ交互命令

- `/like` - 无特殊权限要求
- `/honor` - 无特殊权限要求（仅查询）

## 📚 命令详解

### 一、请求管理命令

---

#### /pending - 查看待处理请求

查看所有待处理的好友申请和加群申请。

**权限要求**：仅Telegram实例管理员

**命令格式**：
```
/pending [类型]
/待处理 [类型]
```

**参数说明**：
- 无参数：显示所有待处理请求
- `friend`：仅显示好友申请
- `group`：仅显示加群申请

**使用示例**：
```bash
# 查看所有待处理请求
/pending

# 仅查看好友申请
/pending friend

# 仅查看加群申请
/pending group
```

**成功响应**：
```
📬 待处理的申请 (2)

━━━━━━━━━━━━━━━━
📝 好友 | 用户: 123456789
💬 你好，我是XXX
⏰ 2025-12-15 00:30:15
🔑 /approve friend_abc123
❌ /reject friend_abc123

━━━━━━━━━━━━━━━━
📝 群(888888) | 用户: 987654321
💬申请加入
⏰ 2025-12-15 00:35:20
🔑 /approve group_def456
❌ /reject group_def456
```

**空列表响应**：
```
📭 当前没有待处理的申请
```

---

#### /approve - 批准请求

批准好友申请或加群申请。

**权限要求**：仅Telegram实例管理员

**命令格式**：
```
/approve <flag>
/同意 <flag>
/通过 <flag>
```

**参数说明**：
- `flag`：请求的唯一标识符（从 `/pending` 获取）

**使用示例**：
```bash
# 批准好友申请
/approve friend_abc123456

# 批准加群申请
/approve group_def789012

# 使用中文别名
/同意 friend_abc123456
```

**成功响应**：
```
✅ 已同意好友申请
用户：123456789
```

**错误提示**：
- `❌ 请指定请求flag` - 未提供flag参数
- `❌ 未找到请求：xxx` - flag不存在
- `❌ 该请求已处理（状态：approved）` - 请求已被处理

---

#### /reject - 拒绝请求

拒绝好友申请或加群申请，可选择提供拒绝理由。

**权限要求**：仅Telegram实例管理员

**命令格式**：
```
/reject <flag> [理由]
/拒绝 <flag> [理由]
```

**参数说明**：
- `flag`：请求的唯一标识符（从 `/pending` 获取）
- `理由`：可选，拒绝理由（会发送给申请者）

**使用示例**：
```bash
# 拒绝请求（无理由）
/reject friend_abc123456

# 拒绝请求（有理由）
/reject friend_abc123456 抱歉，暂不添加好友
/reject group_def789012 群人数已满

# 使用中文别名
/拒绝 friend_abc123456 谢谢，不需要
```

**成功响应**：
```
✅ 已拒绝好友申请
用户：123456789
理由：抱歉，暂不添加好友
```

---

### 二、QQ交互增强命令

---

#### /like - QQ点赞

给指定QQ用户点赞，支持1-10次。

**权限要求**：无

**命令格式**：
```
/like <QQ号> [次数]
/点赞 <QQ号> [次数]
或回复消息：/like [次数]
```

**参数说明**：
- `QQ号`：目标用户的QQ号（纯数字）
- `次数`：点赞次数，1-10之间，默认1
- **回复模式**：回复目标用户的消息，无需指定QQ号

**使用示例**：
```bash
# 方法1：直接指定QQ号
/like 123456789          # 点赞1次
/like 123456789 5        # 点赞5次
/like 123456789 10       # 点赞10次（最大值）

# 方法2：回复消息
回复目标用户的消息 → /like
回复目标用户的消息 → /like 10

# 使用中文别名
/点赞 123456789
/点赞 123456789 5
```

**成功响应**：
```
✅ 已给 123456789 点赞 x5
```

**错误提示**：
- `❌ 无法识别目标用户` - 未指定QQ号且未回复消息
- `❌ 点赞次数必须在1-10之间` - 次数超出范围
- `❌ 当前QQ客户端不支持点赞功能` - QQ端不支持

**注意事项**：
- 每天对同一用户的点赞可能有限制（QQ官方限制）
- 点赞次数最多10次

---

#### /honor - 查看群荣誉

查看QQ群的荣誉榜单，包括龙王、群聊之火等。

**权限要求**：无

**命令格式**：
```
/honor [类型]
/群荣誉 [类型]
```

**参数说明**：
- 无参数或 `all`：显示所有荣誉榜单
- `talkative`：龙王（发言最多）
- `performer`：群聊之火（活跃度高）
- `legend`：快乐源泉（表情包王）
- `strong_newbie`：冲高之星（新人活跃）
- `emotion`：一笔当先（发消息最快）

**使用示例**：
```bash
# 查看所有荣誉
/honor
/honor all

# 查看特定类型
/honor talkative        # 龙王
/honor performer        # 群聊之火
/honor legend           # 快乐源泉
/honor strong_newbie    # 冲高之星
/honor emotion          # 一笔当先

# 使用中文别名
/群荣誉
/群荣誉 talkative
```

**成功响应**（all模式）：
```
🏆 群荣誉榜单

🐉 龙王
  1. 张三 (123456789)
  2. 李四 (987654321)
  3. 王五 (555666777)

🔥 群聊之火
  1. 赵六 (111222333)
  2. 孙七 (444555666)

⭐ 冲高之星
  1. 周八 (777888999)
```

**成功响应**（单一类型）：
```
🏆 群荣誉榜单

{
  "current_talkative": {
    "user_id": 123456789,
    "nickname": "张三",
    "avatar": "...",
    "day_count": 7
  },
  "talkative_list": [...]
}
```

**错误提示**：
- `❌ 无效的类型` - 类型参数错误
- `❌ 当前QQ客户端不支持群荣誉功能` - QQ端不支持
- `❌ 当前聊天未绑定任何 QQ 群` - 需要在绑定的群聊中使用

---

## 🎯 快速参考表

### 请求管理命令

| 命令 | 中文别名 | 权限要求 | 功能 |
|------|---------|---------|------|
| `/pending` | `/待处理` | 仅管理员 | 查看待处理请求 |
| `/approve` | `/同意` `/通过` | 仅管理员 | 批准请求 |
| `/reject` | `/拒绝` | 仅管理员 | 拒绝请求 |

### QQ交互增强命令

| 命令 | 中文别名 | 权限要求 | 功能 |
|------|---------|---------|------|
| `/like` | `/点赞` | 无 | QQ点赞（1-10次） |
| `/honor` | `/群荣誉` | 无 | 查看群荣誉榜单 |

---

## ⚙️ 请求处理工作流程

### 自动通知流程

```mermaid
sequenceDiagram
    participant QQ用户
    participant QQ Bot
    participant NapGram
    participant Telegram管理员
    
    QQ用户->>QQ Bot: 发送好友/加群申请
    QQ Bot->>NapGram: request.friend/group事件
    NapGram->>数据库: 存储请求（status: pending）
    NapGram->>Telegram管理员: 发送通知消息
    Note over Telegram管理员: 显示申请详情和操作指令
```

### 手动审批流程

```mermaid
sequenceDiagram
    participant Telegram管理员
    participant NapGram
    participant 数据库
    participant QQ Bot
    participant QQ用户
    
    Telegram管理员->>NapGram: /approve <flag>
    NapGram->>数据库: 查询请求
    NapGram->>QQ Bot: handleFriendRequest(flag, true)
    QQ Bot->>QQ用户: 通过申请
    NapGram->>数据库: 更新状态（approved）
    NapGram->>Telegram管理员: ✅ 已同意申请
```

---

## ⚠️ 注意事项

### 请求管理

1. **数据库依赖**：请求处理功能需要PostgreSQL数据库
2. **实例隔离**：每个实例只能看到和处理自己的请求
3. **状态一致性**：已处理的请求无法再次操作
4. **通知目标**：通知会发送给实例的owner（配置的Telegram用户ID）

### QQ交互

1. **绑定要求**：QQ交互命令需要在已绑定的Telegram聊天中使用
2. **API限制**：某些功能可能受QQ官方API限制
3. **权限要求**：Bot账号需要有相应的QQ权限
4. **点赞限制**：QQ对点赞有每日上限和频率限制

### 通用注意

1. **仅Telegram端可用**：所有命令只能在Telegram端发送
2. **中文支持**：所有命令都支持中文别名
3. **错误处理**：如遇到错误，命令会给出明确的错误提示

---

## 🔗 相关文档

- [Phase 2: 高级群组管理命令](/advanced-group-management) - muteall, admin, groupname, title
- [基础群组管理命令](/group-management) - ban, unban, kick, card
- [绑定与解绑命令](/bind-unbind) - 绑定QQ群到Telegram
- [转发控制命令](/forward-control) - 控制消息转发

---

## 📝 更新日志

**Phase 3 (2025-12-15)**
- ✨ 新增请求处理功能（好友/加群申请自动通知）
- ✨ 新增 `/pending` 查看待处理请求命令
- ✨ 新增 `/approve` 批准请求命令
- ✨ 新增 `/reject` 拒绝请求命令
- ✨ 新增 `/like` QQ点赞命令
- ✨ 新增 `/honor` 群荣誉查询命令
- ✨ 数据库持久化存储所有请求
- ✨ 完整的审计追踪（操作者、时间、理由）
- ✨ 所有命令支持中文别名

---

## 💡 使用技巧

### 高效审批

1. **使用 `/pending` 过滤**：
   ```bash
   /pending friend    # 仅查看好友申请
   /pending group     # 仅查看加群申请
   ```

2. **批量记录**：
   - 所有请求都会保存到数据库
   - 即使重启服务，待处理请求不会丢失

3. **审计追踪**：
   - 每个操作都会记录操作者和时间
   - 拒绝理由会被永久保存

### 点赞技巧

1. **快速点赞**：
   - 回复目标用户的消息直接 `/like` 最快
   - 设置中文输入法时使用 `/点赞` 更方便

2. **批量点赞**：
   - 使用最大次数 `/like <QQ号> 10` 一次完成

### 群荣誉查询

1. **定期查看**：
   ```bash
   /honor talkative    # 每周查看龙王榜
   ```

2. **活跃度监控**：
   ```bash
   /honor performer    # 查看群活跃度
   ```

---

## 🐛 故障排除

### 请求管理问题

**问题**：收不到请求通知
- 检查 RequestHandlerFeature 是否正确初始化
- 确认实例owner设置正确
- 查看日志确认事件是否触发

**问题**：`/approve` 提示未找到请求
- 使用 `/pending` 确认请求存在
- 检查flag是否正确复制
- 确认请求未被其他人处理

### QQ交互问题

**问题**：`/like` 点赞失败
- 确认Bot有点赞权限
- 检查目标用户是否设置了隐私保护
- 注意QQ官方的点赞限制

**问题**：`/honor` 无法查看
- 确认在已绑定的群聊中使用
- 检查Bot是否在该QQ群中
- 某些群可能关闭了荣誉功能

---

## 📊 数据库Schema

QQRequest表结构：

| 字段 | 类型 | 说明 |
|------|------|------|
| id | Int | 主键 |
| instanceId | Int | 实例ID（外键） |
| flag | String | OneBot唯一标识符 |
| type | String | 类型：'friend' / 'group' |
| subType | String | 子类型：'add' / 'invite' |
| userId | BigInt | 申请人QQ号 |
| groupId | BigInt | 群号（仅群请求） |
| comment | String | 验证消息 |
| status | String | 状态：pending/approved/rejected |
| handledBy | BigInt | 处理者Telegram ID |
| handledAt | DateTime | 处理时间 |
| rejectReason | String | 拒绝理由 |
| createdAt | DateTime | 创建时间 |

---

**文档版本**: Phase 3  
**最后更新**: 2025-12-15
