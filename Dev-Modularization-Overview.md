# 模块化拆分概览

本页定义 NapGram 模块化拆分的边界与契约（Phase 1 产出），用于指导后续将核心功能逐步内置插件化，并把可选能力外置为独立插件。

## 目标
- 核心保持最小、稳定。
- 功能按需加载，默认行为由内置插件保证。
- 插件可独立演进与发布。

## 模块边界

### Core（始终启用）
- 领域模型、数据访问与通用工具。
- 插件运行时、加载器、生命周期与事件总线。
- 最小化插件 API（message/instance/user/group）。
- 实例启动与基础配置装配。

### Builtin（随版本内置）
- 默认必须启用但允许被替换的功能模块。
- 由 `main/src/plugins/internal/config.ts` 以低优先级加载。
- 当用户提供同名 `id` 插件时，内置插件被覆盖。

### External（用户安装）
- 可选/小众/与特定平台强相关的功能。
- 通过 `plugins.yaml` 或 Marketplace 安装。
- 独立版本与发布节奏。

## 当前候选映射

### Builtin 候选（Phase 2）
- 转发链路：`main/src/features/forward`。
- 媒体处理：`main/src/features/MediaFeature.ts`。
- 撤回同步：`main/src/features/RecallFeature.ts`。
- 命令核心（仅 dispatcher）：`main/src/features/commands`。
- 默认命令集逐步插件化。

### External 候选（Phase 3）
- QQ 交互：`packages/plugin-qq-interaction`。
- 群信息刷新：`packages/plugin-refresh`。
- 实验性开关：`packages/plugin-flags`。
- 请求自动化与管理：`main/src/features/requests`。
- Web 控制台与监控（视是否核心而定）。
- 适配器实现（NapCat/TG）在稳定后可解耦。

## 插件契约摘要
- 接口：`main/src/plugins/core/interfaces.ts`。
- 生命周期：`install` / `reload` / `uninstall`。
- 权限：network/filesystem/database/instances。
- API：message/instance/user/group。
- 命令：插件通过 `ctx.command()` 注册。

## 备注
- 内置插件默认启用，但允许覆盖或禁用。
- 迁移过程中必须保持默认行为兼容。
- 每次抽离需配套命令与事件流的兼容检查。
