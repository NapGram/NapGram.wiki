# Kit 架构指南

本页面介绍 NapGram 的模块化 Kit 架构，这是 2026 年初完成的大规模重构成果。

## 概述

NapGram 采用**分层 Kit 架构**，将原本集中在 `main/src` 的代码拆分为多个独立的、可复用的包（Kits）。每个 Kit 都有明确的职责边界和依赖关系。

## Kit 分层结构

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

## 核心 Kit 说明

### 基础设施层

#### @napgram/infra-kit
**职责**：提供所有基础设施服务

**核心导出**：
- `env` - 环境变量配置
- `db` - Prisma 数据库客户端
- `getLogger()` - 日志工厂
- `temp` - 临时文件管理
- `performanceMonitor` - 性能监控
- `CacheManager` - 缓存管理（TTL、LRU）
- `MessageQueue` - 消息队列
- `ForwardMap` - 转发配对模型
- 工具函数：`arrays`, `cache`, `date`, `urls`, `hashing`, `highLevel`, `pastebin`

**依赖**：无（底层）

#### @napgram/media-kit
**职责**：媒体处理和转换

**核心导出**：
- `convert` - 媒体格式转换（WebP, GIF, etc）
- `emoji` - Emoji 处理
- `silk` - 语音转码（Silk ↔ Opus）

**依赖**：`infra-kit`

#### @napgram/message-kit
**职责**：消息处理和转换

**核心导出**：
- `messageConverter` - QQ ↔ TG 消息格式转换
- `processNestedForward` - 嵌套转发处理
- `MessageSegment` - 统一消息段类型

**依赖**：`infra-kit`, `media-kit`

#### @napgram/request-kit
**职责**：HTTP 请求工具

**核心导出**：
- `requestClient` - HTTP 客户端
- Fastify 相关工具

**依赖**：`infra-kit`

### 运行时抽象层

#### @napgram/runtime-kit
**职责**：定义核心运行时接口（接口层，不含实现）

**核心导出**：
- `IInstance` - 实例接口
- `IPluginRuntime` - 插件运行时接口
- `InstanceRegistry` - 全局实例注册表
- `getGlobalRuntime()`, `tryGetGlobalRuntime()` - 运行时访问器
- `md5Hex`, `DurationParser` - 工具函数

**设计理念**：
- 定义接口，不包含具体实现
- 作为 Kits 和 main 之间的契约层
- 打破循环依赖的关键

**依赖**：`infra-kit`

### 服务层

#### @napgram/plugin-kit
**职责**：插件系统完整实现

**核心组件**：
- `PluginRuntime` - 插件运行时核心
- `PluginLoader` - 动态插件加载
- `PluginContext` - 插件上下文 API
- `EventBus` - 类型安全事件总线
- `EventPublisher` - 事件发布器
- `lifecycle` - 生命周期管理
- `api/` - 插件 API（message, instance, user, group, web）
- `internal/` - 内置插件（config, store, api）

**核心方法**：
- `getGlobalRuntime()` - 获取全局运行时单例
- `PluginRuntime` 类 - 实现 `IPluginRuntime` 接口

**依赖**：`runtime-kit`, `infra-kit`, `media-kit`

#### @napgram/marketplace-kit
**职责**：插件市场和安装管理

**核心导出**：
- 插件市场索引管理
- 插件安装/卸载/升级
- 版本管理
- SDK 链接（`linkHostSdk`）

**依赖**：`runtime-kit`, `plugin-kit`, `infra-kit`

#### @napgram/auth-kit
**职责**：认证和授权

**核心导出**：
- `AuthService` - 认证服务
- `TokenManager` - Token 管理
- `authMiddleware` - Fastify 中间件
- `PermissionChecker` - 权限检查器

**依赖**：`infra-kit`

### 业务层

#### @napgram/feature-kit
**职责**：核心业务功能实现

**核心导出**：
- `ForwardFeature` - 消息转发（QQ ↔ TG）
- `MediaFeature` - 媒体处理
- `RecallFeature` - 消息撤回
- `CommandsFeature` - 命令系统
- 相关的 handlers, senders, services

**依赖**：`plugin-kit`, `runtime-kit`, `message-kit`, `media-kit`, `infra-kit`

#### @napgram/web-interfaces
**职责**：Web API 和管理接口

**核心导出**：
- Admin APIs (instances, pairs, messages, database, logs, settings, statistics)
- Auth APIs
- Media APIs
- Monitoring APIs
- 所有 Fastify 路由注册

**依赖**：`auth-kit`, `plugin-kit`, `marketplace-kit`, `runtime-kit`, `message-kit`, `infra-kit`

### 平台客户端

#### @napgram/qq-client
**职责**：QQ 平台客户端抽象

**核心导出**：
- `IQQClient` - QQ 客户端接口
- `NapCatAdapter` - NapCat 实现

**依赖**：`infra-kit`, `message-kit`

#### @napgram/telegram-client
**职责**：Telegram 平台客户端

**核心导出**：
- `Telegram` - mtcute 客户端封装
- TG 相关类型和工具

**依赖**：`infra-kit`

## 关键设计原则

### 1. 依赖方向单一
依赖关系永远向下（从高层到低层），严格禁止循环依赖。

### 2. 接口与实现分离
- `runtime-kit` 定义接口（`IInstance`, `IPluginRuntime`）
- `plugin-kit`, `feature-kit` 等提供具体实现
- 消费者依赖接口，不依赖实现细节

### 3. 最小知识原则
每个 Kit 只知道它的直接依赖，不关心上层如何使用。

### 4. 统一导出规范
每个 Kit 都有：
- `src/index.ts` - 统一导出入口
- `package.json` - 明确的依赖声明
- `tsconfig.json` - 项目引用配置（`composite: true`, `references`）

## 重要变更

### vs. 旧架构

**之前**：
```
main/src/
├── shared/utils/   # 所有工具混在一起
├── domain/         # 领域模型
├── features/       # 业务功能
├── infrastructure/ # 基础设施
├── plugins/        # 插件系统
└── interfaces/     # Web API
```

**现在**：
```
packages/
├── infra-kit/      # 基础设施（独立包）
├── plugin-kit/     # 插件系统（独立包）
├── feature-kit/    # 业务功能（独立包）
├── web-interfaces/ # Web API（独立包）
└── ...

main/src/           # 仅保留应用入口和实例管理
├── domain/models/  # Instance 类（使用Kit接口）
├── interfaces/     # 路由注册（使用web-interfaces）
└── index.ts        # 应用启动
```

### Instance 瘦身

`Instance` 类不再包含所有实现细节，而是：
1. 实现 `IInstance` 接口（来自 runtime-kit）
2. 组合各种 Feature（来自 feature-kit）
3. 使用 `InstanceRegistry` 进行全局管理

## 迁移路径（已完成）

- ✅ **Phase 1**: 工具类合并（100%）
  - 所有 `shared/utils` 迁移至对应 Kit
  
- ✅ **Phase 2**: 插件 Kit 化（95%）
  - 插件系统完全模块化至 `plugin-kit`
  
- ✅ **Phase 3**: Instance 瘦身（100%）
  - 通过 `IInstance` 接口解耦
  - 实现 `InstanceRegistry` 全局管理

## 开发指南

### 添加新功能

1. **确定所属层级**：这个功能应该在哪个 Kit？
2. **检查依赖**：确保依赖方向正确（向下）
3. **更新导出**：在 Kit 的 `index.ts` 中导出
4. **更新 tsconfig**：添加项目引用（如需要）

### 引用其他 Kit

```typescript
// ✅ 正确：从包导入
import { db, getLogger } from '@napgram/infra-kit'
import { IInstance } from '@napgram/runtime-kit'

// ❌ 错误：从 main/src 导入
import { db } from '../../../main/src/infrastructure/db'
```

### 类型引用

```typescript
// ✅ 正确：使用 import type
import type { IInstance } from '@napgram/runtime-kit'

// ❌ 避免：不必要的值导入（可能引入循环依赖）
import { IInstance } from '@napgram/runtime-kit'
```

## 验证与测试

### 构建验证
```bash
# 强制重新构建所有 Kit
pnpm exec tsc -b --force

# 验证无循环依赖
pnpm exec tsc -b packages/infra-kit packages/runtime-kit packages/plugin-kit
```

### 测试
```bash
# 运行所有测试
pnpm test

# 测试特定 Kit
pnpm test packages/plugin-kit
```

## 相关文档

- [插件系统架构](Guide-Plugin-System) - 插件系统详细介绍
- [模块化概览](Dev-Modularization-Overview) - 内置插件化路线图
- [架构概览](Guide-Architecture) - 高层架构介绍

---

> **注意**：本文档描述的是 2026 年 1 月完成的新架构。旧版代码可能仍在某些分支存在，请以 `main` 分支为准。
