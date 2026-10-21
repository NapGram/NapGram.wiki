# 架构概览

NapGram 是一个 QQ ↔ Telegram 的消息桥接服务，运行在 **Bun** 上，使用 **TypeScript** 开发，数据持久化使用 **PostgreSQL + Drizzle ORM**。

## 核心组成

1. **QQ 侧**：通过 NapCat 的 WebSocket（OneBot 11）或 QQ 官方机器人接口接入
2. **TG 侧**：通过 mtcute（MTProto）接入
3. **桥接核心**：实例（Instance）+ 配对（ForwardPair）+ 转发/媒体/命令功能
4. **插件系统**：原生进程内插件，插件通过 `@napgram/sdk` 注册事件、命令和 Web 路由
5. **Web 层**：Fastify 提供管理/监控 API，并托管 Web 控制台

## 仓库结构

```
NapGram/
├── main/                     # 应用宿主：启动、实例装配、核心转发功能
│   ├── src/
│   │   ├── domain/           # 领域模型与转换器
│   │   ├── features/         # Forward / Media / Commands 等核心功能
│   │   ├── infrastructure/   # 协议适配与外部依赖
│   │   ├── interfaces/       # Fastify 路由装配
│   │   └── shared/           # 通用工具与服务
│   └── tools/                # Drizzle 迁移与维护脚本
├── packages/
│   ├── core/                 # env/logger/runtime/db/infra/plugin 六个核心 kit
│   ├── clients/              # database、qq-client、telegram-client
│   ├── utilities/            # auth/gateway/marketplace/media/message/request/web-interfaces
│   ├── plugins/              # adapters / features / admin 插件
│   ├── sdk-core/             # 插件公共类型与契约
│   ├── sdk-utils/            # 插件可用的无状态工具
│   ├── sdk/                  # 面向插件作者的统一入口
│   └── builtins/             # 内置插件清单
├── web/                      # 外部 UI 仓库在 CI 中 checkout 到此路径
│   └── dist/                 # 前端构建产物（Docker 仅复制该目录）
├── compose.example.yaml      # Docker Compose 示例
└── Dockerfile
```

> Web 控制台源码维护在 `napgram-ui-dist` 仓库；本仓库只保留构建产物 `web/dist`。CI 会把 UI 仓库 checkout 到 `./web` 再构建。

依赖方向：`main/builtins -> plugins -> sdk -> core/utilities/clients`。插件只依赖公开 SDK，不直接耦合内部 kit。

## 核心概念

### Instance（实例）

一套独立的运行上下文，包含：

- QQ 客户端（`IQQClient`）
- Telegram 客户端（mtcute 封装）
- 多条配对（`ForwardPair`）
- 该实例上启用的功能与插件

实例通过 `InstanceRegistry` 管理，插件通过 SDK 的 `ctx.instance` API 访问。

### ForwardPair（配对）

绑定 QQ 与 TG 的路由信息，支持：

- 方向开关（`forwardMode`）
- 昵称开关（`nicknameMode`、`showNickname`）
- 命令策略（`commandPolicy`）
- 忽略规则（`ignoreRegex` / `ignoreSenders`）

### 功能（Features）

核心桥接能力位于 `main/src/features/runtime/features`：

- **Forward** - 消息转发
- **Media** - 媒体处理
- **Commands** - 命令系统

部分功能已拆为内置插件（如 recall、group-management、request-management 等），见 [模块化概览](Dev-Modularization-Overview)。

## 数据流（典型路径）

### QQ → TG

1. NapCat 推送事件（WebSocket）
2. QQ 客户端解析为统一消息结构
3. 转发逻辑选择配对并做去重/忽略判断
4. 媒体处理下载、转码、缓存
5. 通过 mtcute 发送到 Telegram
6. 消息映射写入数据库

### TG → QQ

1. Telegram 客户端接收消息更新
2. 命令系统先拦截命令
3. 非命令消息进入转发逻辑
4. 通过 QQ 客户端发送
5. 消息映射写入数据库

## Web API 与控制台

- 管理接口：`/api/admin/*`（认证与权限见 `auth-kit`）
- 监控接口：`/api/monitor/*`
- 头像/临时文件/媒体查询等公共资源
- 控制台静态文件：通过 `UI_PATH` 提供，或通过 `UI_PROXY` 反代到前端开发服务器

## 插件系统

NapGram 提供**原生插件系统**（插件直接运行在进程内）：

- **PluginRuntime**：事件总线、生命周期、API 注入
- **PluginLoader**：加载原生插件
- **Marketplace**：插件安装、版本管理
- **Builtins**：随版本内置的插件清单，可被同名插件覆盖/禁用

详细文档：

- [Kit 架构指南](Dev-Kit-Architecture)
- [插件系统架构](Guide-Plugin-System)
- [插件开发指南](Guide-Plugin-Development)
- [插件运维配置](Operations-Plugins)

## 相关文档

- [模块化概览](Dev-Modularization-Overview)
- [开发指南](Guide-Development)
- [配置与环境变量](Guide-Configuration)
