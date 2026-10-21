# Kit 架构指南

NapGram 采用分层包结构：基础设施与可复用能力拆分为独立包，应用宿主 `main` 负责装配，插件只依赖公开 SDK。

## 分层结构

```
main / builtins（应用宿主与内置插件清单）
        ↓
plugins（adapters / features / admin）
        ↓
sdk（sdk-core + sdk-utils，面向插件作者）
        ↓
utilities（auth / gateway / marketplace / media / message / request / web-interfaces）
        ↓
core（env / logger / runtime / db / infra / plugin） + clients（database / qq / telegram）
```

依赖方向始终向下，禁止反向导入 `main/src`。

## 核心包

### packages/core

#### @napgram/env-kit
- `env`：Zod 解析后的环境变量
- `flags`：功能开关
- 系统所有者解析（`ADMIN_QQ` / `ADMIN_TG`）

**依赖**：无

#### @napgram/logger-kit
- 日志工厂与日志级别
- 文件/控制台输出

**依赖**：`env-kit`

#### @napgram/runtime-kit
- 运行时接口与全局运行时持有者
- 文件/哈希/进程等运行时抽象（`file-io`、`hash-io`、`process-io`）
- `runtimeFileIO` 等工具

**依赖**：无

#### @napgram/db-kit
- Drizzle 数据库客户端封装
- 数据模型访问入口

**依赖**：`database`、`env-kit`、`logger-kit`、`runtime-kit`

#### @napgram/infra-kit
- 基础设施聚合：数据库、日志、缓存、临时文件、性能监控、消息队列
- `CacheManager`、`MessageQueue`、`PerformanceMonitor` 等

**依赖**：`db-kit`、`env-kit`、`logger-kit`、`qq-client`、`telegram-client`、`runtime-kit`

#### @napgram/plugin-kit
- `PluginRuntime`：插件运行时与生命周期
- `PluginLoader`：动态加载
- `PluginContext`：插件上下文 API
- `EventBus` / `EventPublisher`
- 配置、安装器、市场管理（`internal/`、`installer.ts`、`marketplace.ts`、`store.ts`）

**依赖**：`db-kit`、`env-kit`、`logger-kit`、`marketplace-kit`、`message-kit`、`runtime-kit`、`sdk`

### packages/clients

#### @napgram/database
- Drizzle schema（`src/schema/main.ts`）
- 数据库客户端与类型

#### @napgram/qq-client
- `IQQClient` 接口
- NapCat / QQ 官方客户端的公共类型与工具

**依赖**：无

#### @napgram/telegram-client
- mtcute 客户端封装
- TG 相关类型与工具

**依赖**：`runtime-kit`

### packages/utilities

| 包 | 职责 |
|---|---|
| `@napgram/auth-kit` | 管理员认证、Token、Fastify 中间件、权限检查 |
| `@napgram/gateway-kit` | 可选的外部 API Gateway |
| `@napgram/marketplace-kit` | 市场索引、插件安装/升级/回滚/卸载 |
| `@napgram/media-kit` | 媒体格式转换、Emoji、Silk 语音 |
| `@napgram/message-kit` | QQ ↔ TG 消息转换与统一消息段 |
| `@napgram/request-kit` | 好友/群请求处理 |
| `@napgram/web-interfaces` | 所有 Fastify 路由与 Web API |

### packages/sdk*

- `@napgram/sdk-core`：插件契约（`NapGramPlugin`、`PluginContext`、事件、API、命令）
- `@napgram/sdk-utils`：无状态工具（命令守卫、错误边界等）
- `@napgram/sdk`：统一入口，插件只需依赖它

### packages/plugins

- `adapters/`：`adapter-qq-napcat`、`adapter-qq-official`、`adapter-telegram-mtcute`
- `features/`：recall、group-management、request-*、monitoring、statistics 等
- `admin/`：admin-* 路由插件与 `permission-management`

### main

- `src/bootstrap.ts`：启动装配
- `src/features/runtime/`：实例运行时、转发/媒体/命令核心功能
- `src/interfaces/`：Fastify 装配
- `tools/`：Drizzle 迁移与维护脚本

## 设计原则

1. **依赖方向单一**：永远向下，禁止循环依赖
2. **接口与实现分离**：公共能力通过 `runtime-kit` / `sdk-core` 定义契约
3. **插件只依赖 SDK**：外部插件不直接导入 `@napgram/plugin-kit` 或 `main/src`
4. **最小知识原则**：每个包只关心直接依赖

## 构建与验证

```bash
bun install
bun run build          # turbo run build
bun run type-check     # turbo run type-check
bun run lint
bun run test
```

包级构建：

```bash
bun --dir packages/sdk run build
bun --dir packages/core/plugin-kit run build
```

## 相关文档

- [模块化概览](Dev-Modularization-Overview)
- [插件系统架构](Guide-Plugin-System)
- [开发指南](Guide-Development)
