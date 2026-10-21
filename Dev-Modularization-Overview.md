# 模块化概览

本页描述 NapGram 当前的模块边界与插件化现状。

## 分层

```
main（应用宿主）
  ↓
builtins（内置插件清单）
  ↓
plugins（adapters / features / admin）
  ↓
sdk（sdk-core / sdk-utils）
  ↓
core + clients + utilities
```

详细包说明见 [Kit 架构指南](Dev-Kit-Architecture)。

## 代码边界

### Core（始终启用）
- 领域模型、数据库访问与通用工具
- 插件运行时、加载器、生命周期与事件总线
- 插件 SDK（message / instance / user / group / web / database）
- 实例启动与配置装配

### Builtin（随版本内置）
- 随主程序发布、默认启用的功能模块
- 清单位于 `packages/builtins/src/index.ts`
- 用户可用同名 `id` 覆盖，或设置 `enabled: false` 禁用

### External（用户安装）
- 可选、小众或强平台相关的功能
- 通过 `plugins.yaml` 或 Marketplace 安装
- 独立版本与发布节奏

## 内置插件清单

来源：`packages/builtins/src/index.ts`。默认启用状态如下。

### 适配器
- `adapter-qq-napcat`（启用）
- `adapter-qq-official`（启用）
- `adapter-telegram-mtcute`（启用）

### 功能
- `ping-pong`（默认关闭）
- `qq-interaction`、`refresh`、`recall`、`flags`
- `request-handler`、`request-management`
- `group-management`
- `monitoring`、`statistics`
- `gateway`（默认关闭）
- `notifications`（由 `ENABLE_OFFLINE_NOTIFICATION` 控制）

### 管理面板
- `admin-suite`（启用，注册全部 admin 路由）
- `permission-management`（启用）
- 单独的 `admin-auth` / `admin-instances` / `admin-pairs` / `admin-messages` / `admin-logs` / `admin-settings` / `admin-plugins` / `admin-database`（默认关闭，由 `admin-suite` 统一注册）

### 前端
- `web-assets`、`web-console`（启用）

## 插件契约

- 类型定义：`packages/sdk-core/src/napgram.ts`
- 生命周期：`install` / `reload` / `uninstall`
- 事件：`message`、`friend-request`、`group-request`、`notice`、`instance-status`、`plugin-reload`
- 命令：`ctx.command({ name, aliases, description, usage, adminOnly, permission, handler })`
- Web：`ctx.web.registerRoutes()`
- 存储：`ctx.storage`
- 数据库：`ctx.database`（Drizzle 客户端）

## 历史阶段（已完成）

- 工具与基础设施迁移到 `packages/core`
- 实例通过 `InstanceRegistry` 管理
- 插件系统迁移到 `packages/core/plugin-kit`
- 适配器、管理接口、可选功能拆分为 `packages/plugins/*`
- 内置插件清单集中到 `packages/builtins`

## 相关文档

- [Kit 架构指南](Dev-Kit-Architecture)
- [插件配置与迁移](Dev-Plugin-Config-Migration)
- [发布与测试清单](Dev-Release-Checklist)
