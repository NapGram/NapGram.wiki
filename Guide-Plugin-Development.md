# 插件开发进阶指南

本文档面向插件开发者，介绍如何为 NapGram 开发高质量的插件。

---

## 原生插件开发（推荐）

NapGram 推荐开发「原生插件」（`NapGramPlugin`）：插件直接运行在 NapGram 进程内，不需要 Koishi，也不需要 WebSocket Gateway。

### 使用官方插件模板

推荐使用官方插件模板快速开始开发：

- **模板仓库**：[napgram-plugin-template](https://github.com/NapGram/napgram-plugin-template)
- **包含内容**：
  - 完整的 TypeScript 项目配置
  - 预设的构建脚本
  - 插件开发最佳实践示例
  - 单元测试框架

快速开始：

```bash
# 使用模板创建新插件
git clone https://github.com/NapGram/napgram-plugin-template.git my-awesome-plugin
cd my-awesome-plugin

# 安装依赖
pnpm install

# 开发模式
pnpm dev

# 构建发布版本
pnpm build
```

### 最小示例

```typescript
import { definePlugin } from '@napgram/sdk';

const plugin = definePlugin({
  id: 'my-plugin',
  name: 'My Plugin',
  version: '1.0.0',
  async install(ctx) {
    ctx.on('message', async (event) => {
      if (event.message.text === 'ping') {
        await event.reply('pong');
      }
    });
  },
});

export default plugin;
```

## 开发环境设置

### 1. 启用开发模式

配置环境变量（方式不限）：

```bash
ADMIN_TOKEN=dev-token-12345

# 开发相关
PLUGINS_ALLOW_TS=1                    # 允许加载 .ts 插件
PLUGINS_DIR=/app/data/plugins/local   # 本地插件目录
LOG_LEVEL=debug                       # 详细日志
```

> `PLUGINS_ENABLED/PLUGINS_DEBUG_SESSIONS/PLUGINS_GATEWAY_URL` 属于早期 Koishi Gateway 方案（Legacy），原生插件开发不需要。

### 2. 准备开发目录

```bash
mkdir -p data/plugins/local
cd data/plugins/local
```

### 3. 使用 TypeScript (推荐)

创建 `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "node",
    "esModuleInterop": true,
    "strict": true,
    "skipLibCheck": true
  }
}
```

安装 SDK 与类型定义：

```bash
pnpm add -D @napgram/sdk @types/node
```

> 说明：平台运行时已内置 `@napgram/sdk`，插件可以直接引用；本地安装主要用于类型提示与开发体验。

---

## 插件结构最佳实践

### 基本结构

```typescript
import { definePlugin } from '@napgram/sdk';

type Config = {
  enabled?: boolean;
  prefix?: string;
};

const plugin = definePlugin({
  id: 'my-awesome-plugin',
  name: 'My Awesome Plugin',
  version: '1.0.0',

  async install(ctx, config: Config) {
    // 插件逻辑
  },
});

export default plugin;
```

### 复杂插件结构

对于复杂插件，建议拆分文件：

```
my-plugin/
├── index.ts           # 入口
├── handlers/
│   ├── message.ts     # 消息处理
│   └── command.ts     # 命令处理
├── utils/
│   └── api.ts         # API 调用
├── config.ts          # 配置定义
└── package.json
```

`index.ts`:

```typescript
import { definePlugin } from '@napgram/sdk';
import type { Config } from './config';
import { setupMessageHandlers } from './handlers/message';
import { setupCommandHandlers } from './handlers/command';

const plugin = definePlugin({
  id: 'my-plugin',
  name: 'My Plugin',
  version: '1.0.0',

  async install(ctx, config: Config) {
    setupMessageHandlers(ctx, config);
    setupCommandHandlers(ctx, config);
  },
});

export default plugin;
```

---

## MessageEvent（原生）速查

原生插件监听消息事件：

```typescript
ctx.on('message', async (event) => {
  // event.platform: 'qq' | 'tg'
  // event.instanceId: number
  // event.channelRef / event.message.ref: 推荐优先使用（已带平台前缀）
  await event.reply('ok');
});
```

> 为什么要带前缀？因为 `channelId/messageId` 在 QQ 与 TG 的格式不同，显式前缀能避免平台误判。多数情况下直接使用 `event.channelRef` 和 `event.message.ref` 即可。

---

## Legacy：Koishi Session 深度解析

### 完整的 Session 接口

```typescript
interface Session {
  // === 基本信息 ===
  platform: 'napgram';
  selfId: string;                    // Bot 的 ID ('napgram')
  timestamp: number;                 // 消息时间戳 (ms)
  
  // === 用户信息 ===
  user: {
    id: string;                      // 'qq:u:123' | 'tg:u:456'
    name: string;                    // 用户昵称
  };
  userId: string;                    // 同 user.id
  username: string;                  // 同 user.name
  
  // === 群组/频道信息 ===
  guild: { id: string };             // 群组 ID
  guildId: string;                   // 同 guild.id
  channel: { id: string };           // 频道 ID
  channelId: string;                 // 同 channel.id
  
  // === 消息信息 ===
  message: {
    id: string;                      // 消息 ID
    content: string;                 // 纯文本内容
  };
  messageId: string;                 // 同 message.id
  content: string;                   // 同 message.content
  
  // === NapGram 扩展 ===
  referrer: {
    napgram: {
      instanceId: number;            // 实例 ID
      threadId: number | null;       // TG 话题 ID (仅 TG)
      platform: 'qq' | 'tg';         // 消息来源平台
    };
  };
  
  // === Bot 对象 ===
  bot: {
    platform: 'napgram';
    selfId: string;
    adapter: NapGramAdapter;         // 可调用 adapter.call()
  };
  
  // === 方法 ===
  send(content: string | Element): Promise<void>;
}
```

### 获取实例和平台信息

```typescript
ctx.on('message', async (session) => {
  const instanceId = session.referrer?.napgram?.instanceId ?? 0;
  const platform = session.referrer?.napgram?.platform;
  const threadId = session.referrer?.napgram?.threadId;
  
  console.log(`实例 ${instanceId} 的 ${platform} 消息`);
  
  if (platform === 'tg' && threadId) {
    console.log(`来自 TG 话题 ${threadId}`);
  }
});
```

### 解析 channelId 和 userId

```typescript
function parseChannelId(channelId: string) {
  // 'qq:g:123456' -> { platform: 'qq', type: 'g', id: '123456' }
  // 'tg:c:-1001234567890' -> { platform: 'tg', type: 'c', id: '-1001234567890' }
  const [platform, type, ...idParts] = channelId.split(':');
  return { platform, type, id: idParts.join(':') };
}

function parseUserId(userId: string) {
  // 'qq:u:123456' -> { platform: 'qq', type: 'u', id: '123456' }
  // 'tg:u:987654321' -> { platform: 'tg', type: 'u', id: '987654321' }
  const [platform, type, id] = userId.split(':');
  return { platform, type, id };
}
```

---

## 消息处理模式

### 1. 简单关键词匹配

```typescript
export function apply(ctx: Context) {
  ctx.on('message', async (session) => {
    const text = session.content.toLowerCase();
    
    if (text.includes('帮助') || text.includes('help')) {
      await session.send('可用命令：/start, /help, /status');
    }
  });
}
```

### 2. 正则表达式匹配

```typescript
export function apply(ctx: Context) {
  ctx.on('message', async (session) => {
    const text = session.content;
    
    // 匹配 "天气 北京"
    const weatherMatch = text.match(/^天气\s+(.+)$/);
    if (weatherMatch) {
      const city = weatherMatch[1];
      await session.send(`正在查询 ${city} 的天气...`);
      // 调用天气 API...
    }
    
    // 匹配 "@用户 消息"
    const atMatch = text.match(/^@(\S+)\s+(.+)$/);
    if (atMatch) {
      const target = atMatch[1];
      const message = atMatch[2];
      await session.send(`转发给 ${target}: ${message}`);
    }
  });
}
```

### 3. 命令解析器

```typescript
interface Command {
  name: string;
  args: string[];
  options: Record<string, string>;
}

function parseCommand(text: string, prefix: string = '!'): Command | null {
  if (!text.startsWith(prefix)) return null;
  
  const parts = text.slice(prefix.length).trim().split(/\s+/);
  const name = parts[0];
  const rest = parts.slice(1);
  
  const args: string[] = [];
  const options: Record<string, string> = {};
  
  for (let i = 0; i < rest.length; i++) {
    if (rest[i].startsWith('--')) {
      const key = rest[i].slice(2);
      const value = rest[i + 1] && !rest[i + 1].startsWith('--') ? rest[i + 1] : 'true';
      options[key] = value;
      if (value !== 'true') i++;
    } else {
      args.push(rest[i]);
    }
  }
  
  return { name, args, options };
}

export function apply(ctx: Context, config: Config) {
  ctx.on('message', async (session) => {
    const cmd = parseCommand(session.content, config.prefix);
    if (!cmd) return;
    
    switch (cmd.name) {
      case 'echo':
        await session.send(cmd.args.join(' '));
        break;
      
      case 'info':
        const verbose = cmd.options.verbose === 'true';
        await session.send(verbose ? '详细信息...' : '简要信息');
        break;
    }
  });
}
```

### 4. 过滤器与中间件

```typescript
export function apply(ctx: Context, config: Config) {
  // 仅处理特定实例
  ctx.on('message', async (session) => {
    if (session.referrer?.napgram?.instanceId !== 0) return;
    // 处理实例 0 的消息
  });
  
  // 仅处理 QQ 消息
  ctx.on('message', async (session) => {
    if (session.referrer?.napgram?.platform !== 'qq') return;
    // 处理 QQ 消息
  });
  
  // 仅处理特定群组
  ctx.on('message', async (session) => {
    if (session.channelId !== 'qq:g:123456') return;
    // 处理特定群组
  });
  
  // 使用 Koishi 内置过滤器
  ctx.guild('qq:g:123456').on('message', async (session) => {
    // 仅处理群 123456
  });
}
```

---

## Legacy：与 Gateway 交互（Koishi v1）

本节仅适用于早期 Koishi WebSocket Gateway 方案；原生插件不需要 Gateway。

协议参考见：[Legacy：Gateway 协议（Koishi v1，废弃）](Reference-Gateway-Protocol)

### 直接调用 Gateway Actions

```typescript
export function apply(ctx: Context) {
  ctx.on('message', async (session) => {
    if (!session.content.includes('测试')) return;
    
    const adapter = session.bot.adapter as any;
    const instanceId = session.referrer?.napgram?.instanceId || 0;
    
    try {
      // 发送消息
      const result = await adapter.call('message.send', {
        channelId: session.channelId,
        segments: [
          { type: 'text', data: { text: 'Hello from Gateway!' } },
          { type: 'at', data: { userId: session.userId } },
        ],
      }, instanceId);
      
      console.log('消息已发送:', result.messageId);
    } catch (error) {
      console.error('发送失败:', error);
    }
  });
}
```

### 构建复杂的 Segments

```typescript
async function sendRichMessage(adapter: any, channelId: string, instanceId: number) {
  await adapter.call('message.send', {
    channelId,
    segments: [
      // 文本
      { type: 'text', data: { text: '这是一条复杂消息:\n' } },
      
      // @ 用户
      { type: 'at', data: { userId: 'qq:u:123', name: 'Alice' } },
      { type: 'text', data: { text: ' ' } },
      
      // 回复某消息
      { type: 'reply', data: { messageId: 'qq:m:456' } },
      
      // 图片
      { type: 'image', data: { url: 'https://example.com/image.jpg' } },
      
      // 视频
      { type: 'video', data: { url: 'https://example.com/video.mp4' } },
    ],
  }, instanceId);
}
```

---

## 状态管理

### 1. 使用内存存储

```typescript
interface UserState {
  step: number;
  data: any;
}

const userStates = new Map<string, UserState>();

export function apply(ctx: Context) {
  ctx.on('message', async (session) => {
    const userId = session.userId;
    let state = userStates.get(userId);
    
    if (!state) {
      state = { step: 0, data: {} };
      userStates.set(userId, state);
    }
    
    switch (state.step) {
      case 0:
        await session.send('请输入你的名字:');
        state.step = 1;
        break;
      
      case 1:
        state.data.name = session.content;
        await session.send('请输入你的年龄:');
        state.step = 2;
        break;
      
      case 2:
        state.data.age = parseInt(session.content);
        await session.send(`你好 ${state.data.name}，你今年 ${state.data.age} 岁`);
        userStates.delete(userId);
        break;
    }
  });
}
```

### 2. 使用文件持久化

```typescript
import fs from 'node:fs/promises';
import path from 'node:path';

const STORAGE_DIR = '/app/data/my-plugin';

async function saveData(key: string, data: any) {
  await fs.mkdir(STORAGE_DIR, { recursive: true });
  const filePath = path.join(STORAGE_DIR, `${key}.json`);
  await fs.writeFile(filePath, JSON.stringify(data, null, 2), 'utf8');
}

async function loadData<T>(key: string): Promise<T | null> {
  try {
    const filePath = path.join(STORAGE_DIR, `${key}.json`);
    const content = await fs.readFile(filePath, 'utf8');
    return JSON.parse(content);
  } catch {
    return null;
  }
}

export function apply(ctx: Context) {
  ctx.on('message', async (session) => {
    if (session.content === '保存') {
      await saveData(session.userId, { lastSeen: Date.now() });
      await session.send('数据已保存');
    }
    
    if (session.content === '加载') {
      const data = await loadData(session.userId);
      if (data) {
        await session.send(`上次活跃: ${new Date(data.lastSeen).toLocaleString()}`);
      }
    }
  });
}
```

> **注意**: 文件操作需要声明 `fs` 权限，并在环境变量中设置 `PLUGIN_ALLOW_FS=1`。

---

## 异步与并发控制

### 1. 防抖（Debounce）

```typescript
function debounce<T extends (...args: any[]) => any>(
  fn: T,
  delay: number
): (...args: Parameters<T>) => void {
  let timer: NodeJS.Timeout | null = null;
  
  return (...args: Parameters<T>) => {
    if (timer) clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}

export function apply(ctx: Context) {
  const handleSearch = debounce(async (session: any, query: string) => {
    await session.send(`搜索: ${query}`);
    // 执行搜索...
  }, 1000);
  
  ctx.on('message', async (session) => {
    if (session.content.startsWith('搜索 ')) {
      const query = session.content.slice(3);
      handleSearch(session, query);
    }
  });
}
```

### 2. 限流（Rate Limiting）

```typescript
class RateLimiter {
  private requests = new Map<string, number[]>();
  
  constructor(
    private maxRequests: number,
    private windowMs: number
  ) {}
  
  checkLimit(key: string): boolean {
    const now = Date.now();
    const timestamps = this.requests.get(key) || [];
    
    // 清理过期记录
    const valid = timestamps.filter(t => now - t < this.windowMs);
    
    if (valid.length >= this.maxRequests) {
      return false;
    }
    
    valid.push(now);
    this.requests.set(key, valid);
    return true;
  }
}

export function apply(ctx: Context) {
  const limiter = new RateLimiter(5, 60000); // 每分钟最多 5 次
  
  ctx.on('message', async (session) => {
    if (!session.content.startsWith('!api')) return;
    
    if (!limiter.checkLimit(session.userId)) {
      await session.send('请求过于频繁，请稍后再试');
      return;
    }
    
    // 处理 API 请求...
  });
}
```

### 3. 队列处理

```typescript
class TaskQueue {
  private queue: Array<() => Promise<void>> = [];
  private running = false;
  
  async add(task: () => Promise<void>) {
    this.queue.push(task);
    if (!this.running) {
      this.running = true;
      await this.process();
      this.running = false;
    }
  }
  
  private async process() {
    while (this.queue.length > 0) {
      const task = this.queue.shift()!;
      try {
        await task();
      } catch (error) {
        console.error('Task failed:', error);
      }
    }
  }
}

export function apply(ctx: Context) {
  const queue = new TaskQueue();
  
  ctx.on('message', async (session) => {
    if (!session.content.startsWith('!heavy')) return;
    
    queue.add(async () => {
      await session.send('开始处理...');
      // 执行耗时任务
      await new Promise(resolve => setTimeout(resolve, 5000));
      await session.send('处理完成!');
    });
  });
}
```

---

## 错误处理

### 1. Try-Catch 包装

```typescript
export function apply(ctx: Context) {
  ctx.on('message', async (session) => {
    try {
      // 可能出错的代码
      const result = await riskyOperation();
      await session.send(`结果: ${result}`);
    } catch (error) {
      console.error('操作失败:', error);
      await session.send('抱歉，操作失败了，请稍后重试');
    }
  });
}
```

### 2. 全局错误处理

```typescript
export function apply(ctx: Context) {
  const originalOn = ctx.on.bind(ctx);
  
  ctx.on = ((event: string, listener: any) => {
    const wrappedListener = async (...args: any[]) => {
      try {
        return await listener(...args);
      } catch (error) {
        console.error(`[${name}] Error in ${event}:`, error);
        // 可以发送通知给管理员
      }
    };
    return originalOn(event, wrappedListener);
  }) as any;
  
  // 注册监听器
  ctx.on('message', async (session) => {
    // 自动包装了错误处理
  });
}
```

---

## 测试与调试

### 1. 日志最佳实践

```typescript
export function apply(ctx: Context, config: Config) {
  const logger = {
    debug: (...args: any[]) => console.debug(`[${name}]`, ...args),
    info: (...args: any[]) => console.info(`[${name}]`, ...args),
    warn: (...args: any[]) => console.warn(`[${name}]`, ...args),
    error: (...args: any[]) => console.error(`[${name}]`, ...args),
  };
  
  ctx.on('message', async (session) => {
    logger.debug('Received message:', {
      userId: session.userId,
      channelId: session.channelId,
      content: session.content.slice(0, 100),
    });
    
    try {
      // 处理逻辑
      logger.info('Message processed successfully');
    } catch (error) {
      logger.error('Failed to process message:', error);
    }
  });
}
```

### 2. 模拟 Session

```typescript
function createMockSession(data: Partial<any>): any {
  return {
    platform: 'napgram',
    selfId: 'napgram',
    userId: 'qq:u:123',
    channelId: 'qq:g:456',
    content: 'test message',
    timestamp: Date.now(),
    referrer: {
      napgram: {
        instanceId: 0,
        platform: 'qq',
        threadId: null,
      },
    },
    send: async (content: string) => {
      console.log('Mock send:', content);
    },
    ...data,
  };
}

// 测试用例
async function testPlugin() {
  const mockCtx = {
    on: (event: string, handler: any) => {
      if (event === 'message') {
        const session = createMockSession({
          content: 'hello',
        });
        handler(session);
      }
    },
  };
  
  apply(mockCtx as any, { enabled: true, prefix: '!' });
}
```

---

## 性能优化

### 1. 避免阻塞

```typescript
// ❌ 不好: 阻塞主线程
ctx.on('message', async (session) => {
  const result = heavyComputation(); // 同步耗时操作
  await session.send(result);
});

// ✅ 好: 使用 Worker Threads 或异步
ctx.on('message', async (session) => {
  session.send('正在计算，请稍候...');
  
  // 在后台执行
  setTimeout(async () => {
    const result = await heavyComputationAsync();
    await session.send(result);
  }, 0);
});
```

### 2. 缓存结果

```typescript
const cache = new Map<string, { data: any; expiry: number }>();

async function getCachedData(key: string, ttl: number, fetcher: () => Promise<any>) {
  const now = Date.now();
  const cached = cache.get(key);
  
  if (cached && cached.expiry > now) {
    return cached.data;
  }
  
  const data = await fetcher();
  cache.set(key, { data, expiry: now + ttl });
  return data;
}

export function apply(ctx: Context) {
  ctx.on('message', async (session) => {
    if (session.content === '天气') {
      const weather = await getCachedData(
        'weather:beijing',
        5 * 60 * 1000, // 5 分钟
        () => fetchWeather('beijing')
      );
      await session.send(weather);
    }
  });
}
```

---

## 发布到 Marketplace

推荐直接使用 `napgram-plugin-template/` 的构建与打包脚本，它会产出 NapGram Marketplace 需要的 zip/tgz 包与索引片段。

### 1. 构建与打包（推荐）

```bash
# 编译
pnpm build

# 打包为 zip/tgz（二选一）
pnpm pack:zip
pnpm pack:tgz

# 生成 marketplace 索引片段
pnpm marketplace:snippet
```

### 2. 计算 SHA256（可选/用于索引校验）

```bash
sha256sum release/*.tgz
sha256sum release/*.zip
```

### 3. 创建 Marketplace Entry

```json
{
  "id": "my-plugin",
  "name": "My Awesome Plugin",
  "versions": [
    {
      "version": "1.0.0",
      "entry": {
        "type": "file",
        "path": "./dist/index.js"
      },
      "dist": {
        "type": "tgz",
        "url": "https://example.com/plugins/my-plugin-1.0.0.tgz",
        "sha256": "abc123..."
      },
      "permissions": {
        "network": ["api.example.com"],
        "fs": ["/app/data/my-plugin"],
        "instances": [0]
      }
    }
  ]
}
```

---

## 相关资源

- [插件系统架构](Guide-Plugin-System) - 系统概览
- [Legacy：Gateway 协议（Koishi v1，废弃）](Reference-Gateway-Protocol) - 协议详细说明
- [Legacy：Koishi 文档](https://koishi.chat/api/core/) - Koishi API 参考
- [运维: 插件配置](Operations-Plugins) - 环境变量配置
