# 插件化架构分析报告

> **历史文档（2025-12）**
>
> 本文是插件化重构前的分析报告，其中部分方案、目录与依赖关系已被后续实现取代。
> 当前架构请阅读 [插件系统架构](Guide-Plugin-System)、[插件开发指南](Guide-Plugin-Development) 与 [模块化概述](Dev-Modularization-Overview)。

**生成时间**: 2025-12-19  
**版本**: v1.0  
**作者**: NapGram Team

---

## 1. 背景与目标

**参考对象**: Koishi 插件生态  
**分析目标**: 识别 NapGram 中可以抽离成插件的业务模块，实现更灵活的架构

---

## 2. Koishi 插件架构核心特点

### 2.1 官方插件分类

| 类别 | 说明 | 示例 |
|------|------|------|
| **适配器** | 平台接入层 | onebot, telegram, discord |
| **数据库** | 持久化存储 | mysql, postgres, mongodb |
| **核心服务** | 基础功能抽象 | assets, console, logger |
| **业务插件** | 具体功能实现 | help, bind, admin, recall |
| **工具插件** | 增强与扩展 | rate-limit, i18n, schema |

### 2.2 插件系统优势

- ✅ **按需加载** - 用户只启用需要的功能
- ✅ **独立维护** - 各模块解耦，便于迭代
- ✅ **社区扩展** - 第三方可贡献插件
- ✅ **热重载** - 支持不停机更新

---

## 3. NapGram 当前架构分析

### 3.1 现有功能模块

当前 NapGram 采用 **Feature-based** 架构（`src/features`）：

```
src/features/
├── FeatureManager.ts      # 功能管理器
├── MediaFeature.ts         # 媒体处理
├── RecallFeature.ts        # 消息撤回
├── commands/               # 命令系统（25+ 命令处理器）
├── forward/                # 消息转发
└── requests/               # 好友/群组请求管理
```

### 3.2 命令系统细分（重点分析）

当前有以下命令处理器：

| 处理器 | 功能 | 当前状态 |
|--------|------|----------|
| `HelpCommandHandler` | 帮助系统 | ✅ 内置 |
| `StatusCommandHandler` | 状态查询 | ✅ 内置 |
| `BindCommandHandler` | 绑定管理 | ✅ 内置 |
| `UnbindCommandHandler` | 解绑管理 | ✅ 内置 |
| `RecallCommandHandler` | 消息撤回 | ✅ 内置 |
| `ForwardControlCommandHandler` | 转发控制 | ✅ 内置 |
| `InfoCommandHandler` | 信息查询 | ⚠️ 可插件化 |
| `QQInteractionCommandHandler` | QQ 交互（戳/赞/荣誉） | ⚠️ 可插件化 |
| `RefreshCommandHandler` | 群组刷新 | ⚠️ 可插件化 |
| `FlagsCommandHandler` | 实验性功能 | ⚠️ 可插件化 |
| `QuotLyCommandHandler` | 引用图片生成 | ⚠️ 可插件化 |
| `GroupManagementCommandHandler` | 群组管理（禁言/踢/名片） | ⚠️ 可插件化 |
| `AdvancedGroupManagementCommandHandler` | 高级群组管理（全禁言/管理员/改群名/头衔） | ⚠️ 可插件化 |
| `RequestManagementCommandHandler` | 请求管理（待处理/批准/拒绝/统计/批量操作） | ⚠️ 可插件化 |

---

## 4. 可插件化模块识别

### 4.1 核心内置组件（建议保留）

| 模块 | 原因 | 形式 |
|------|------|------|
| **消息转发** (`forward/`) | 核心业务逻辑 | 内置 Feature |
| **绑定管理** (`BindCommandHandler`) | 系统配置基础 | 内置 Plugin |
| **帮助系统** (`HelpCommandHandler`) | 用户引导必需 | 内置 Plugin |
| **状态查询** (`StatusCommandHandler`) | 运维监控必需 | 内置 Plugin |
| **消息撤回** (`RecallFeature`) | 核心消息管理 | 内置 Plugin |
| **媒体处理** (`MediaFeature`) | 核心转发能力 | 内置 Feature |

### 4.2 推荐插件化模块

#### 📦 **高优先级（已具备独立性）**

| 插件名称 | 功能 | 理由 | 难度 |
|---------|------|------|------|
| **@napgram/plugin-qq-interaction** | QQ 戳一戳、点赞、群荣誉 | 🎯 娱乐功能，非核心<br>🎯 依赖 NapCat API，可选<br>🎯 已有单独 Handler | ⭐ 低 |
| **@napgram/plugin-group-management** | 群组管理（禁言/踢人/名片/全员禁言/管理员/改群名/头衔） | 🎯 管理功能，不是所有用户需要<br>🎯 已有两个独立 Handler<br>🎯 可合并为一个插件 | ⭐ 低 |
| **@napgram/plugin-request-management** | 好友/群组申请管理（查看/批准/拒绝/统计/批量操作） | 🎯 独立业务场景<br>🎯 已有完整 Handler<br>🎯 可配置白名单/黑名单规则 | ⭐⭐ 中 |
| **@napgram/plugin-quotly** | QuotLy 引用图片生成 | 🎯 独立第三方集成<br>🎯 可选装饰性功能<br>🎯 已有独立 Handler | ⭐ 低 |
| **@napgram/plugin-refresh** | 群组信息刷新 | 🎯 维护性功能，非核心<br>🎯 已有独立 Handler | ⭐ 低 |

#### 📦 **中优先级（需少量重构）**

| 插件名称 | 功能 | 理由 | 难度 |
|---------|------|------|------|
| **@napgram/plugin-info** | 消息/群组详情查询 | 🎯 工具类功能<br>🎯 可替换为第三方实现 | ⭐⭐ 中 |
| **@napgram/plugin-flags** | 实验性功能管理 | 🎯 开发者工具<br>🎯 生产环境可禁用 | ⭐⭐ 中 |
| **@napgram/plugin-forward-control** | 转发开关控制 | 🎯 可拆分为独立配置管理插件<br>⚠️ 需与核心转发解耦 | ⭐⭐⭐ 高 |

---

## 5. 实施方案

### 5.1 迁移路径

#### 第一阶段：快速迁移（低风险）

**目标**: 将已有独立 Handler 迁移为插件，不改变核心逻辑

**迁移列表**:
1. ✅ `ping-pong` (已完成)
2. ⏭️ `qq-interaction` (4个命令：poke/nick/like/honor)
3. ⏭️ `quotly` (1个命令：q)
4. ⏭️ `refresh` (2个命令：refresh/refresh_all)
5. ⏭️ `flags` (1个命令：flags)

#### 第二阶段：合并优化（中风险）

**目标**: 合并相关 Handler，形成功能完整的插件

**迁移列表**:
1. ⏭️ `group-admin` (合并 GroupManagement + AdvancedGroupManagement, 8个命令)
2. ⏭️ `request-manager` (7个命令)
3. ⏭️ `info` (1个命令)

#### 第三阶段：架构优化（高风险）

**目标**: 核心功能模块化，支持插件替换

- 将 `ForwardControlCommandHandler` 拆分为配置管理插件
- 提取 `PermissionChecker` 为独立权限插件
- 提供插件间通信机制（EventBus 增强）

### 5.2 向后兼容策略

采用**双轨并行**策略：

```typescript
// 在 CommandsFeature.ts 中
private registerDefaultCommands() {
  // 优先从插件加载
  const loadedFromPlugin = this.loadPluginCommands();
  
  // 如果插件未提供，回退到内置 Handler
  if (!loadedFromPlugin.has('poke')) {
    this.registerCommand({
      name: 'poke',
      handler: (msg, args) => this.qqInteractionHandler.execute(msg, args, 'poke'),
    });
  }
}
```

---

## 6. 插件生态规划

### 6.1 官方插件包

```
@napgram/
├── plugin-qq-interaction       # QQ 娱乐交互
├── plugin-group-admin          # 群组管理
├── plugin-request-manager      # 申请管理
├── plugin-quotly               # 引用图片
├── plugin-refresh              # 群组刷新
├── plugin-info                 # 信息查询
└── plugin-flags                # 实验性功能
```

### 6.2 社区插件方向

- **娱乐类**: 复读机、签到、抽卡、词云
- **管理类**: 进群验证、防刷屏、反垃圾
- **工具类**: 提醒、搜索、翻译、天气
- **集成类**: ChatGPT, Midjourney, GitHub

### 6.3 插件市场

参考当前已有的 Marketplace 系统：

1. ✅ 建立官方插件索引 JSON
2. ✅ 提供插件安装/卸载/升级 API（已有 `installer.ts`）
3. ✅ Web UI 插件管理界面（已实现）
4. ⏭️ 插件评分与评论系统
5. ⏭️ 插件开发者文档与模板（已有 `napgram-plugin-template`）

---

## 7. 对比分析

### 7.1 与 Koishi 的差异

| 维度 | Koishi | NapGram | 说明 |
|------|--------|---------|------|
| **架构模式** | 纯插件化 | Feature + Plugin 混合 | NapGram 核心转发逻辑仍为 Feature |
| **插件通信** | EventBus + Context | EventBus + API | 类似，NapGram 更侧重 API |
| **命令系统** | 内置 Commander | 自研 CommandRegistry | 功能相近，可统一 |
| **热重载** | 支持 | 支持 | 已实现 `PluginRuntime.reload()` |
| **数据库抽象** | ORM + 多适配器 | Prisma | NapGram 更简单 |

### 7.2 优势与不足

**优势**:
- ✅ 已有完整的插件运行时（`PluginRuntime`）
- ✅ 已有 Marketplace 与安装器
- ✅ 已有 Koishi 兼容桥接层（`bridges/koishi/`）

**不足**:
- ⚠️ 命令注册 API 需要完善（✅ 已完成 - Phase 1）
- ⚠️ 插件访问核心 API 的能力有限（需扩展 `PluginContext`）
- ⚠️ 文档与示例不足

---

## 8. 行动计划

### 第一季度（Q1）- 基础迁移

- [x] **Week 1**: 扩展 PluginContext API（命令注册）
- [ ] **Week 1-2**: 迁移 `qq-interaction` 插件
- [ ] **Week 3**: 迁移 `quotly` 插件
- [ ] **Week 4**: 迁移 `refresh` 插件
- [ ] **Week 5**: 迁移 `flags` 插件
- [ ] **Week 6-7**: 测试与文档

### 第二季度（Q2）- 合并优化

- [ ] **Week 1-4**: 合并 `group-admin` 插件（8 个命令）
- [ ] **Week 5-8**: 合并 `request-manager` 插件（7 个命令）

### 第三季度（Q3）- 社区生态

- [ ] 发布插件开发指南
- [ ] 建立官方插件索引
- [ ] 邀请社区贡献第一批扩展插件

---

## 9. 总结与建议

### 9.1 核心建议

1. **渐进式迁移**: 从最简单的插件开始（`qq-interaction`、`quotly`），积累经验后再处理复杂模块
2. **保留核心**: 转发系统（`forward/`）、绑定管理、帮助系统等核心功能仍作为内置模块
3. **优先 API**: 先完善 `PluginContext` ​的 API 能力，再大规模迁移
4. **向后兼容**: 采用双轨并行策略，确保平滑过渡

### 9.2 架构愿景

最终架构：

```
NapGram
├── Core
│   ├── Instance                # 实例管理
│   ├── ForwardFeature          # 核心转发
│   ├── MediaFeature            # 媒体处理
│   └── PluginRuntime           # 插件运行时
│
├── Builtin Plugins             # 内置插件（默认启用）
│   ├── @napgram/plugin-bind    # 绑定管理
│   ├── @napgram/plugin-help    # 帮助系统
│   ├── @napgram/plugin-status  # 状态查询
│   └── @napgram/plugin-recall  # 消息撤回
│
└── Optional Plugins            # 可选插件
    ├── @napgram/plugin-qq-interaction
    ├── @napgram/plugin-group-admin
    ├── @napgram/plugin-request-manager
    └── Community Plugins...
```

### 9.3 预期收益

- 📦 **体积优化**: 用户可按需启用功能，减少资源占用
- 🔌 **可扩展性**: 社区可贡献插件，无需修改核心代码
- 🛠️ **易维护**: 各模块独立迭代，降低耦合
- 🚀 **热更新**: 支持插件热重载，减少停机时间

---

## 附录

### A. 参考资料

- [Koishi 官方文档](https://koishi.chat/)
- [NapGram 插件模板](../napgram-plugin-template)
- [NapGram 插件运行时](../main/src/plugins/runtime.ts)

### B. 当前插件系统已有能力

✅ 已实现:
- 插件加载与生命周期管理（`PluginRuntime`）
- 事件订阅（`MessageEvent`, `FriendRequestEvent`, `GroupRequestEvent`, `NoticeEvent`）
- 存储 API（`PluginStorage`）
- 日志系统（`PluginLogger`）
- Koishi 兼容桥接（`bridges/koishi/`）
- Marketplace 与安装器（`marketplace.ts`, `installer.ts`）
- 命令注册 API（`PluginContext.command()` - Phase 1 完成）

⏭️ 待完善:
- 高级 API 访问（QQ/TG 平台特定功能）
- 插件间通信机制
- 权限系统细化

---

**报告生成时间**: 2025-12-19  
**版本**: v1.0  
**状态**: 持续更新
