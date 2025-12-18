# Gateway 协议参考

> ⚠️ **Legacy / 已废弃**：本页描述的是早期「Koishi WebSocket Gateway」方案的协议参考。  
> 当前 NapGram 插件系统以「原生进程内运行时」为主，**不需要 Gateway**。  
> 开发原生插件请看：[插件系统架构](Guide-Plugin-System)、[插件开发指南](Guide-Plugin-Development)。

NapGram Gateway（Legacy）是插件系统与核心服务之间的通信桥梁，使用基于 WebSocket 的 JSON 帧协议。

---

## 连接信息

- **默认地址**: `ws://127.0.0.1:8765`
- **协议版本**: `v1`
- **环境变量**: `PLUGINS_GATEWAY_URL`

---

## 连接流程

```
Client                                    Gateway
  │                                          │
  ├──────────── WebSocket Connect ──────────►│
  │                                          │
  │◄──────────── hello ────────────────────────┤
  │                                          │
  ├──────────── identify ─────────────────────►│
  │                                          │
  │◄──────────── ready ─────────────────────────┤
  │                                          │
  │◄──────────── event ─────────────────────────┤ (message.created)
  │                                          │
  ├──────────── call ──────────────────────────►│ (message.send)
  │                                          │
  │◄──────────── result ────────────────────────┤
  │                                          │
  ├──────────── ping ──────────────────────────►│ (heartbeat)
  │                                          │
  │◄──────────── pong ──────────────────────────┤
  │                                          │
```

---

## 帧格式

### 基本结构

所有帧遵循统一格式：

```typescript
interface Frame {
  op: string;    // 操作类型
  v: number;     // 协议版本 (目前为 1)
  t: number;     // 时间戳 (毫秒, Date.now())
  data: any;     // 负载数据
}
```

### 操作类型 (op)

| op | 方向 | 说明 |
|----|----|------|
| `hello` | Gateway → Client | 欢迎消息 |
| `identify` | Client → Gateway | 身份验证 |
| `ready` | Gateway → Client | 连接就绪 |
| `event` | Gateway → Client | 事件推送 |
| `call` | Client → Gateway | 调用动作 |
| `result` | Gateway → Client | 调用结果 |
| `error` | Gateway → Client | 调用错误 |
| `ping` | Client → Gateway | 心跳 |
| `pong` | Gateway → Client | 心跳响应 |

---

## 帧详细说明

### 1. hello (Gateway → Client)

连接建立后，Gateway 立即发送欢迎消息。

#### 格式

```json
{
  "op": "hello",
  "v": 1,
  "t": 1702800000000,
  "data": {
    "version": "0.1.0",
    "protocolVersion": 1
  }
}
```

#### 字段说明

| 字段 | 类型 | 说明 |
|-----|------|-----|
| `data.version` | `string` | NapGram 版本 |
| `data.protocolVersion` | `number` | Gateway 协议版本 |

---

### 2. identify (Client → Gateway)

客户端发送身份验证信息。

#### 格式

```json
{
  "op": "identify",
  "v": 1,
  "t": 1702800000500,
  "data": {
    "token": "your-admin-token",
    "name": "my-plugin",
    "adapterVersion": "1.0.0",
    "scope": {
      "instances": [0, 1]
    },
    "capabilities": ["events", "actions", "segments.v1"]
  }
}
```

#### 字段说明

| 字段 | 类型 | 必需 | 说明 |
|-----|------|-----|------|
| `data.token` | `string` | ✅ | 认证令牌 (ADMIN_TOKEN) |
| `data.name` | `string` | ❌ | 客户端名称 |
| `data.adapterVersion` | `string` | ❌ | 适配器版本 |
| `data.scope.instances` | `number[]` | ❌ | 订阅的实例 ID 列表 |
| `data.capabilities` | `string[]` | ❌ | 支持的能力 |

**验证失败**: Gateway 会立即关闭连接。

---

### 3. ready (Gateway → Client)

验证成功后，Gateway 发送就绪消息，包含实例和配对信息。

#### 格式

```json
{
  "op": "ready",
  "v": 1,
  "t": 1702800001000,
  "data": {
    "user": {
      "id": "napgram",
      "name": "NapGram Gateway"
    },
    "instances": [
      {
        "id": 0,
        "pairs": [
          {
            "pairId": 1,
            "qq": {
              "channelId": "qq:g:123456"
            },
            "tg": {
              "channelId": "tg:c:-1001234567890",
              "threadId": null
            }
          }
        ]
      }
    ]
  }
}
```

#### 字段说明

| 字段 | 类型 | 说明 |
|-----|------|-----|
| `data.user.id` | `string` | Bot ID ('napgram') |
| `data.user.name` | `string` | Bot 名称 |
| `data.instances` | `Array` | 实例列表 |
| `data.instances[].id` | `number` | 实例 ID |
| `data.instances[].pairs` | `Array` | 配对列表 |
| `data.instances[].pairs[].pairId` | `number` | 配对 ID |
| `data.instances[].pairs[].qq.channelId` | `string` | QQ 频道 ID |
| `data.instances[].pairs[].tg.channelId` | `string` | TG 频道 ID |
| `data.instances[].pairs[].tg.threadId` | `number \| null` | TG 话题 ID |

---

### 4. event (Gateway → Client)

Gateway 推送事件到客户端。

#### 格式

```json
{
  "op": "event",
  "v": 1,
  "t": 1702800002000,
  "data": {
    "type": "message.created",
    "instanceId": 0,
    "channelId": "qq:g:123456",
    "threadId": null,
    "actor": {
      "userId": "qq:u:789",
      "name": "Alice"
    },
    "message": {
      "messageId": "qq:m:456",
      "platform": "qq",
      "timestamp": 1702800002000,
      "segments": [
        {
          "type": "text",
          "data": { "text": "Hello, world!" }
        }
      ],
      "native": { /* 原始消息对象 */ }
    }
  }
}
```

#### 事件类型

目前仅支持 `message.created`。

#### 字段说明

| 字段 | 类型 | 说明 |
|-----|------|-----|
| `data.type` | `string` | 事件类型 |
| `data.instanceId` | `number` | 实例 ID |
| `data.channelId` | `string` | 频道 ID |
| `data.threadId` | `number \| null` | 话题 ID (仅 TG) |
| `data.actor.userId` | `string` | 发送者 ID |
| `data.actor.name` | `string` | 发送者昵称 |
| `data.message.messageId` | `string` | 消息 ID |
| `data.message.platform` | `'qq' \| 'tg'` | 来源平台 |
| `data.message.timestamp` | `number` | 消息时间戳 (ms) |
| `data.message.segments` | `Segment[]` | 消息片段 |
| `data.message.native` | `any` | 原始消息 (可选) |

---

### 5. call (Client → Gateway)

客户端调用 Gateway 提供的动作。

#### 格式

```json
{
  "op": "call",
  "v": 1,
  "t": 1702800003000,
  "data": {
    "id": "abc123def456",
    "instanceId": 0,
    "action": "message.send",
    "params": {
      "channelId": "qq:g:123456",
      "segments": [
        {
          "type": "text",
          "data": { "text": "pong" }
        }
      ]
    }
  }
}
```

#### 字段说明

| 字段 | 类型 | 必需 | 说明 |
|-----|------|-----|------|
| `data.id` | `string` | ✅ | 请求唯一 ID (用于匹配响应) |
| `data.instanceId` | `number` | ✅ | 目标实例 ID |
| `data.action` | `string` | ✅ | 动作名称 |
| `data.params` | `object` | ✅ | 动作参数 |

**超时**: 默认 30 秒，建议客户端自行处理超时。

---

### 6. result (Gateway → Client)

Gateway 返回调用结果。

#### 格式

```json
{
  "op": "result",
  "v": 1,
  "t": 1702800003500,
  "data": {
    "id": "abc123def456",
    "result": {
      "messageId": "qq:m:789"
    }
  }
}
```

#### 字段说明

| 字段 | 类型 | 说明 |
|-----|------|-----|
| `data.id` | `string` | 对应 call 的 ID |
| `data.result` | `any` | 返回值 (依赖具体 action) |

---

### 7. error (Gateway → Client)

调用失败时返回错误。

#### 格式

```json
{
  "op": "error",
  "v": 1,
  "t": 1702800003500,
  "data": {
    "id": "abc123def456",
    "message": "Instance not found: 99",
    "code": "INSTANCE_NOT_FOUND"
  }
}
```

#### 字段说明

| 字段 | 类型 | 说明 |
|-----|------|-----|
| `data.id` | `string` | 对应 call 的 ID |
| `data.message` | `string` | 错误消息 |
| `data.code` | `string` | 错误代码 (可选) |

---

### 8. ping / pong (心跳)

客户端定期发送 `ping`，Gateway 响应 `pong`。

#### ping 格式

```json
{
  "op": "ping",
  "v": 1,
  "t": 1702800010000,
  "data": {}
}
```

#### pong 格式

```json
{
  "op": "pong",
  "v": 1,
  "t": 1702800010005,
  "data": {}
}
```

**建议间隔**: 25 秒 (可通过 `heartbeatMs` 配置)。

---

## Segment 格式

### 基本结构

```typescript
interface Segment {
  type: string;
  data: Record<string, any>;
}
```

### 支持的 Segment 类型

#### 1. text (纯文本)

```json
{
  "type": "text",
  "data": {
    "text": "Hello, world!"
  }
}
```

#### 2. at (@ 用户)

```json
{
  "type": "at",
  "data": {
    "userId": "qq:u:123456",
    "name": "Alice"
  }
}
```

**字段说明**:
- `userId`: 用户 ID (格式: `qq:u:<QQ号>` 或 `tg:u:<TG ID>`)
- `name`: 显示名称 (可选)

#### 3. reply (回复消息)

```json
{
  "type": "reply",
  "data": {
    "messageId": "qq:m:789"
  }
}
```

**字段说明**:
- `messageId`: 被回复的消息 ID

#### 4. image (图片)

```json
{
  "type": "image",
  "data": {
    "url": "https://example.com/image.jpg",
    "file": "file:///app/data/images/foo.jpg"
  }
}
```

**字段说明**:
- `url`: 图片 URL (HTTP/HTTPS)
- `file`: 本地文件路径 (需 `fs` 权限)

#### 5. video (视频)

```json
{
  "type": "video",
  "data": {
    "url": "https://example.com/video.mp4"
  }
}
```

#### 6. audio (音频)

```json
{
  "type": "audio",
  "data": {
    "url": "https://example.com/audio.mp3"
  }
}
```

#### 7. file (文件)

```json
{
  "type": "file",
  "data": {
    "url": "https://example.com/document.pdf",
    "name": "document.pdf"
  }
}
```

**字段说明**:
- `url`: 文件 URL
- `name`: 文件名 (可选)

#### 8. forward (合并转发)

```json
{
  "type": "forward",
  "data": {
    "messages": [
      {
        "userId": "qq:u:123",
        "userName": "Alice",
        "segments": [
          { "type": "text", "data": { "text": "Message 1" } }
        ]
      },
      {
        "userId": "qq:u:456",
        "userName": "Bob",
        "segments": [
          { "type": "text", "data": { "text": "Message 2" } }
        ]
      }
    ]
  }
}
```

#### 9. raw (原始数据)

用于透传平台特定的消息格式。

```json
{
  "type": "raw",
  "data": {
    "platform": "qq",
    "content": { /* OneBot 11 格式 */ }
  }
}
```

---

## Actions (动作)

### message.send

发送消息到指定频道。

#### 参数

```typescript
{
  channelId: string;        // 频道 ID
  segments: Segment[];      // 消息片段
  threadId?: number;        // TG 话题 ID (可选)
}
```

#### 返回值

```typescript
{
  messageId: string;        // 消息 ID
}
```

#### 示例

```json
{
  "action": "message.send",
  "params": {
    "channelId": "qq:g:123456",
    "segments": [
      { "type": "text", "data": { "text": "Hello!" } }
    ]
  }
}
```

---

## ID 格式规范

### channelId (频道 ID)

| 平台 | 格式 | 示例 |
|-----|------|-----|
| QQ 群 | `qq:g:<群号>` | `qq:g:123456` |
| QQ 私聊 | `qq:p:<QQ号>` | `qq:p:789` |
| TG 群组 | `tg:c:<ChatID>` | `tg:c:-1001234567890` |
| TG 私聊 | `tg:c:<UserID>` | `tg:c:987654321` |

### userId (用户 ID)

| 平台 | 格式 | 示例 |
|-----|------|-----|
| QQ | `qq:u:<QQ号>` | `qq:u:123456` |
| TG | `tg:u:<TG ID>` | `tg:u:987654321` |
| TG 用户名 | `tg:username:<username>` | `tg:username:alice` |

### messageId (消息 ID)

| 平台 | 格式 | 示例 |
|-----|------|-----|
| QQ | `qq:m:<消息ID>` | `qq:m:123456` |
| TG | `tg:m:<ChatID>:<MessageID>` | `tg:m:-1001234567890:789` |

---

## 错误代码

| 代码 | 说明 |
|-----|------|
| `UNAUTHORIZED` | 认证失败 |
| `INSTANCE_NOT_FOUND` | 实例不存在 |
| `CHANNEL_NOT_FOUND` | 频道不存在 |
| `PERMISSION_DENIED` | 权限不足 |
| `INVALID_PARAMS` | 参数无效 |
| `TIMEOUT` | 请求超时 |
| `INTERNAL_ERROR` | 内部错误 |

---

## 最佳实践

### 1. 重连策略

```typescript
class GatewayClient {
  private reconnectAttempts = 0;
  private maxReconnectAttempts = 5;
  private reconnectDelay = 5000;
  
  connect() {
    const ws = new WebSocket(this.endpoint);
    
    ws.on('close', () => {
      if (this.reconnectAttempts < this.maxReconnectAttempts) {
        this.reconnectAttempts++;
        setTimeout(() => this.connect(), this.reconnectDelay);
      }
    });
    
    ws.on('open', () => {
      this.reconnectAttempts = 0;
    });
  }
}
```

### 2. 请求超时处理

```typescript
async function callWithTimeout(
  ws: WebSocket,
  action: string,
  params: any,
  timeout = 30000
): Promise<any> {
  const id = generateId();
  
  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => {
      reject(new Error(`Timeout: ${action}`));
    }, timeout);
    
    pending.set(id, { resolve, reject, timer });
    
    ws.send(JSON.stringify({
      op: 'call',
      v: 1,
      t: Date.now(),
      data: { id, action, params },
    }));
  });
}
```

### 3. 心跳维护

```typescript
function startHeartbeat(ws: WebSocket, interval = 25000) {
  return setInterval(() => {
    ws.send(JSON.stringify({
      op: 'ping',
      v: 1,
      t: Date.now(),
      data: {},
    }));
  }, interval);
}
```

---

## 调试工具

### WebSocket 抓包

使用 `wscat` 连接 Gateway:

```bash
npm install -g wscat
wscat -c ws://127.0.0.1:8765
```

手动发送 identify:

```json
{"op":"identify","v":1,"t":1702800000000,"data":{"token":"your-token","scope":{"instances":[0]}}}
```

---

## 相关文档

- [插件系统架构](Guide-Plugin-System)
- [插件开发指南](Guide-Plugin-Development)
- [运维: 插件配置](Operations-Plugins)
