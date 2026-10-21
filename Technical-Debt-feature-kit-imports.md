# 历史技术债：feature-kit 的 main/src 导入（已解决）

> **状态：已归档（2026-01）**
>
> 本文记录的问题已在插件化重构中消除，当前代码库中**不存在** `feature-kit` 包。
> 现行架构请直接阅读 [插件系统架构](Guide-Plugin-System) 与 [Kit 架构](Dev-Kit-Architecture)。

---

## 原问题

重构前，`feature-kit` 包中有 50+ 个文件通过相对路径直接导入 `main/src` 中的类型与工具：

```typescript
import type Instance from '../../../../../main/src/domain/models/Instance'
import type ForwardMap from '../../../../../main/src/domain/models/ForwardMap'
import { getEventPublisher } from '../../../../../main/src/plugins/core/event-publisher'
```

这导致 feature 代码与主程序目录结构强耦合，无法独立构建、测试或按插件发布。

## 当时的决策

2026-01-02 曾决定暂时保留这些导入，理由包括：

- 主要是类型导入，运行时会被擦除
- main 不反向依赖 feature-kit，依赖方向清晰
- 重构涉及 50+ 文件，当时正处于稳定化阶段

## 最终处理

后续的插件化重构完成了拆分：

- 领域模型与基础设施下沉到 `packages/clients`、`packages/core`
- 事件发布器迁入 `packages/core/plugin-kit`（`getEventPublisher`）
- 各 feature 迁移为 `packages/plugins/features/*` 下的独立插件
- 插件只通过 `PluginContext` 与公开 Kit 包访问能力，不再相对导入 `main/src`
- 原 `feature-kit` 包被移除，仓库中不再有该依赖

## 相关文档

- [插件系统架构](Guide-Plugin-System)
- [插件开发指南](Guide-Plugin-Development)
- [Kit 架构](Dev-Kit-Architecture)
- [模块化概述](Dev-Modularization-Overview)
