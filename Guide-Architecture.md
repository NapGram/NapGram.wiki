# 架构概览

NapGram 是一个 QQ ↔ Telegram 的消息桥接服务，采用**模块化 Kit 架构**。

## 核心组成

1. **QQ 侧**：通过 NapCat 的 WebSocket（OneBot）接入
2. **TG 侧**：通过 mtcute（MTProto）接入  
3. **桥接核心**：
   - 实例（Instance）+ 配对（ForwardPair）
   - 功能模块（Features）- 由 feature-kit 提供
   - 插件系统（Plugin System）- 由 plugin-kit 提供
   - 数据库（PostgreSQL/Prisma）- 由 infra-kit 管理

## 模块化架构

### Kit 分层（2026 年架构）

```
层级 5: main (应用入口)
          ↓
层级 4: web-interfaces, feature-kit (业务层)
          ↓
层级 3: plugin-kit, marketplace-kit, auth-kit (服务层)
          ↓
层级 2: runtime-kit (运行时抽象层)
          ↓
层级 1: infra-kit, media-kit, message-kit, request-kit (基础设施层)
          ↓
层级 0: qq-client, telegram-client (平台客户端)
```

详细说明：**[Kit 架构指南](Dev-Kit-Architecture)**

### 仓库结构

```
NapGram/
├── packages/             # 模块化 Kits（新架构）
│   ├── infra-kit/        # 基础设施（DB、日志、缓存、环境）
│   ├── runtime-kit/      # 运行时接口（IInstance、IPluginRuntime）
│   ├── plugin-kit/       # 插件系统（运行时、加载器、事件总线）
│   ├── feature-kit/      # 业务功能（转发、媒体、撤回、命令）
│   ├── web-interfaces/   # Web API 和管理接口
│   ├── auth-kit/         # 认证授权
│   ├── marketplace-kit/  # 插件市场
│   ├── message-kit/      # 消息处理
│   ├── media-kit/        # 媒体转换
│   ├── qq-client/        # QQ 客户端抽象
│   └── telegram-client/  # Telegram 客户端
├── main/                 # 应用入口（已大幅简化）
│   ├── src/domain/       # 领域模型（Instance 等）
│   └── src/index.ts      # 应用启动
├── web/                  # Web 控制台前端
└── docs/                 # 文档
```

## 核心概念

### Instance（实例）
一套独立的运行上下文，包含：
- QQ 客户端（`IQQClient`）
- Telegram 客户端（`Telegram`）
- 多条配对（`ForwardPair`）
- Feature 集合（由 `feature-kit` 提供）

通过 `IInstance` 接口（定义在 `runtime-kit`）与各 Kit 交互，避免循环依赖。

### ForwardPair（配对）
绑定 QQ 与 TG 的路由信息，支持：
- 方向开关（`forwardMode`）
- 昵称开关（`nicknameMode`）  
- 忽略规则（`ignoreRegex` / `ignoreSenders`）

### Features（功能模块）
由 `@napgram/feature-kit` 提供：
- **ForwardFeature** - 消息转发
- **MediaFeature** - 媒体处理
- **RecallFeature** - 消息撤回
- **CommandsFeature** - 命令系统

### Plugin System（插件系统）
由 `@napgram/plugin-kit` 提供完整实现：
- **PluginRuntime** - 插件运行时
- **PluginLoader** - 动态加载
- **EventBus** - 事件总线
- **API 层** - message/instance/user/group/web

## 数据流（典型路径）

### QQ → TG

1. NapCat 推送事件（WebSocket）
2. `qq-client` 解析为统一消息结构
3. `ForwardFeature` 选择配对并做去重/忽略判断
4. `MediaFeature` 处理媒体下载、转码、缓存
5. 发送到 Telegram（`telegram-client`）
6. 写入数据库（`infra-kit` 的 `db`）

### TG → QQ

1. `telegram-client` 接收消息更新
2. `CommandsFeature` 先拦截命令
3. 非命令消息进入转发逻辑
4. 发送到 QQ（`qq-client`）
5. 写入数据库

## Web API 与控制台

由 `@napgram/web-interfaces` 提供所有路由：
- 管理接口（`/api/admin/*`，需 `auth-kit` 认证）
- 监控接口（`/api/monitor/*`）
- 头像/临时文件/合并转发查询等

控制台静态文件：
- 通过 `UI_PATH` 提供本地静态资源
- 或通过 `UI_PROXY` 转发到前端开发服务器

## 插件系统

NapGram 提供**原生插件系统**（插件直接运行在进程内）：

- **完整模块化**：所有插件代码在 `@napgram/plugin-kit`
- **PluginRuntime**：事件总线、生命周期、API 注入
- **PluginLoader**：加载原生插件与 Koishi 兼容插件
- **Marketplace**：插件安装、版本管理（`@napgram/marketplace-kit`）

详细文档：
- [Kit 架构指南](Dev-Kit-Architecture) - 模块化架构详解
- [插件系统架构](Guide-Plugin-System) - 插件系统详细介绍
- [插件开发指南](Guide-Plugin-Development)
- [插件运维配置](Operations-Plugins)

## 架构优势

### vs. 旧架构
**之前**：所有代码集中在 `main/src`，模块边界不清晰，存在循环依赖

**现在**：
- ✅ 清晰的模块边界和依赖方向
- ✅ 零循环依赖
- ✅ 完全的类型安全
- ✅ Kit 可独立开发和测试
- ✅ 更好的代码复用

### 关键设计
1. **依赖方向单一**：永远向下，严禁循环
2. **接口与实现分离**：`runtime-kit` 定义接口，其他 Kit 实现
3. **最小知识原则**：每个 Kit 只知道直接依赖

## 相关文档

- **[Kit 架构指南](Dev-Kit-Architecture)** - 详细的 Kit 系统和依赖关系
- [模块化概览](Dev-Modularization-Overview) - 模块化路线图
- [开发指南](Guide-Development) - 开发环境配置

---

> **注意**：本文档描述的是 2026 年 1 月完成的新架构。旧版架构文档已归档至 [Legacy](Legacy)。
