# 架构概览

NapGram 是一个 QQ ↔ Telegram 的消息桥接服务，核心由三部分组成：

1. **QQ 侧**：通过 NapCat 的 WebSocket（OneBot）接入
2. **TG 侧**：通过 mtcute（MTProto）接入
3. **桥接核心**：实例（Instance）+ 配对（ForwardPair）+ 功能模块（Features）+ 数据库（PostgreSQL/Prisma）

## 模块划分

仓库结构（简化）：

```
NapGram/
├── main/                 # 后端核心（TypeScript）
│   ├── src/domain/       # 领域模型、DB、实例管理
│   ├── src/features/     # 功能模块（forward/media/recall/commands/requests）
│   ├── src/infrastructure/# 客户端与外部依赖（QQ/TG/Auth/Cache）
│   ├── src/plugins/      # 插件系统（PluginRuntime/Host/Installer/Marketplace）
│   ├── src/adapters/     # 适配器（Gateway/...）
│   └── src/interfaces/   # Web API（Fastify）与静态控制台托管
├── web/                  # Web 控制台前端（dist 会被镜像打包）
└── docs/                 # 文档
```

## 核心概念

- **Instance（实例）**：一套独立的运行上下文，可能包含：
  - QQ 客户端（IQQClient 实现：NapCat/oicq）
  - Telegram 客户端（mtcute）
  - 多条配对（ForwardPair）
  - Feature 集合（Forward/Media/Recall/Commands/Requests…）
- **ForwardPair（配对）**：绑定 QQ 与 TG 的路由信息（群号/聊天 ID/线程 ID 等），并支持：
  - 方向开关（`forwardMode`）
  - 昵称开关（`nicknameMode`）
  - 忽略规则（`ignoreRegex` / `ignoreSenders`）

## 数据流（典型路径）

### QQ → TG

1. NapCat 推送事件（WebSocket）
2. NapGram 解析为统一消息结构
3. ForwardFeature 选择配对并做去重/忽略判断
4. MediaFeature 处理媒体下载、转码、缓存
5. 发送到 Telegram（mtcute）
6. 写入数据库 `Message`（用于撤回同步、查询、统计）

### TG → QQ

1. mtcute 接收消息更新
2. CommandsFeature 先拦截命令（如 `/bind`、`/rm`、群管命令）
3. 非命令消息进入转发逻辑
4. 发送到 QQ（IQQClient）
5. 写入数据库 `Message`

## Web API 与控制台

- 后端提供 Fastify API（见 [API 文档](API)），包括：
  - 管理接口（`/api/admin/*`，需认证）
  - 监控接口（`/api/monitor/*`，默认无需认证）
  - 头像/临时文件/合并转发查询等接口
- 控制台静态文件：
  - 通过 `UI_PATH` 提供本地静态资源
  - 或通过 `UI_PROXY` 将请求转发到前端开发服务器

## 插件系统（可选）

NapGram 提供「原生插件系统」（插件直接运行在 NapGram 进程内），用于在不改核心代码的情况下扩展行为：

- **PluginRuntime**：进程内运行时（事件总线、生命周期、API 注入）
- **PluginLoader**：加载原生插件与 Koishi 兼容插件（可选）
- **Marketplace/Installer**：插件安装、版本管理（可选）

插件文档入口：

- [插件系统架构](Guide-Plugin-System)
- [插件开发指南](Guide-Plugin-Development)
- [插件运维配置](Operations-Plugins)

> 说明：`Reference-Gateway-Protocol` 描述的是早期「Koishi WebSocket Gateway」协议，当前原生插件系统不依赖该协议（已归档到 Legacy）。
