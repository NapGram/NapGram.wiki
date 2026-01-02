# 模块化拆分概览

本页定义 NapGram 模块化拆分的边界与契约，包括：
1. **Kit 架构**（2026 年完成）：基础设施层面的模块化
2. **插件化**（进行中）：功能层面的内置插件化

## Kit 架构（已完成✅）

NapGram 采用分层 Kit 架构，将代码拆分为多个独立的、可复用的包：

### Kit 分层
```
main (应用入口)
  ↓
web-interfaces, feature-kit (业务层)
  ↓
plugin-kit, marketplace-kit, auth-kit (服务层)
  ↓
runtime-kit (运行时抽象)
  ↓
infra-kit, media-kit, message-kit, request-kit (基础设施)
  ↓
qq-client, telegram-client (平台客户端)
```

### 核心 Kits
- **infra-kit**: 基础设施（环境、数据库、日志、缓存、性能监控）
- **runtime-kit**: 运行时接口定义（`IInstance`, `IPluginRuntime`）
- **plugin-kit**: 插件系统完整实现（运行时、加载器、事件总线）
- **feature-kit**: 核心业务功能（转发、媒体、撤回、命令）
- **web-interfaces**: Web API 和管理接口

详细说明：[Kit 架构指南](Dev-Kit-Architecture)

### 完成状态
- ✅ Phase 1: 工具类合并（100%）
- ✅ Phase 2: 插件 Kit 化（95%）
- ✅ Phase 3: Instance 瘦身（100%）

---

## 内置插件化（进行中）

将核心功能逐步内置插件化，把可选能力外置为独立插件。

### 目标
- 核心保持最小、稳定
- 功能按需加载，默认行为由内置插件保证
- 插件可独立演进与发布

### 当前进度（对照阶段）
- 阶段 1：已完成。插件契约与运行时稳定，EventBus/API 边界清晰。
- 阶段 2：已完成。`commands/forward/media/recall` 等核心功能已内置插件化，默认行为保持。
- 阶段 3：已完成。NapCat/TG 适配器与 Web 控制台/监控/统计等已拆为插件，网关与通知变为可选插件。
- 阶段 4：部分完成。`plugins.yaml` / `marketplaces.yaml` 与目录约定已具备，但配置迁移脚本仍需补齐。
- 阶段 5：部分完成。测试已覆盖并可运行，文档与发布流程需补充完善。

### 模块边界

#### Core（始终启用）
- 领域模型、数据访问与通用工具
- 插件运行时、加载器、生命周期与事件总线
- 最小化插件 API（message/instance/user/group）
- 实例启动与基础配置装配

#### Builtin（随版本内置）
- 默认必须启用但允许被替换的功能模块
- 由 `plugin-kit/src/internal/config.ts` 以低优先级加载
- 当用户提供同名 `id` 插件时，内置插件被覆盖

#### External（用户安装）
- 可选/小众/与特定平台强相关的功能
- 通过 `plugins.yaml` 或 Marketplace 安装
- 独立版本与发布节奏

### 当前候选映射

#### Builtin（已落地）
- 适配器：`plugin-adapter-qq-napcat` / `plugin-adapter-telegram-mtcute`
- 核心功能：`plugin-commands` / `plugin-forward` / `plugin-media` / `plugin-recall`
- 请求链路：`plugin-request-handler` / `plugin-request-management`
- 群组与运维：`plugin-group-management` / `plugin-monitoring` / `plugin-statistics`
- Web 与管理端：`plugin-web-assets` / `plugin-web-console` / `plugin-admin-*` / `plugin-admin-suite`
- 可选功能：`plugin-gateway` / `plugin-notifications`（默认关闭或按需启用）

#### External（候选）
- 建议将"实验性/小众/强平台依赖"插件优先外置发布

### 插件契约摘要
- 接口：`plugin-kit/src/core/interfaces.ts`
- 生命周期：`install` / `reload` / `uninstall`
- 权限：network/filesystem/database/instances
- API：message/instance/user/group
- 命令：插件通过 `ctx.command()` 注册

## 备注
- 内置插件默认启用，但允许覆盖或禁用
- 迁移过程中必须保持默认行为兼容
- 每次抽离需配套命令与事件流的兼容检查

## 相关文档
- [Kit 架构指南](Dev-Kit-Architecture) - 详细的 Kit 系统介绍
- [插件配置与迁移](Dev-Plugin-Config-Migration)
- [发布与测试清单](Dev-Release-Checklist)
