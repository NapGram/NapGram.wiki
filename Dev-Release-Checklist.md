# 发布与测试清单

本页补充阶段 5 的执行清单：测试覆盖、发布节奏与文档交付。

## 测试矩阵（建议）

核心服务（main）：

```bash
pnpm --filter ./main type-check
pnpm --filter ./main lint
pnpm --filter ./main test:coverage
```

插件包（workspace）：

```bash
pnpm -r --filter ./packages/* build
```

SDK（external）：

```bash
pnpm --filter ./external/sdk/packages/core build
```

> 如需更严格的集成验证，可再补充容器启动与基本 API 冒烟测试。

## 发布策略

### Builtin 插件

- 与主程序版本同步发布。
- 遵循 `main` 版本号与变更日志（`Changelog`）。
- 默认内置插件清单由 `main/src/plugins/internal/config.ts` 维护。

### External 插件

- 独立版本与独立发布节奏。
- 推荐维护单独仓库与变更日志。
- Marketplace 索引更新后刷新缓存（`/api/admin/marketplaces/refresh`）。

### SDK

- SDK 版本与主程序版本保持语义一致（至少同小版本）。
- API 与事件类型变更时，优先更新 SDK 类型定义。

## 文档交付清单

- `Guide-Plugin-System`：插件架构、加载机制、管理 API。
- `Operations-Plugins`：配置位置、默认内置插件顺序、运维开关。
- `Guide-Plugin-Development`：开发流程、权限、示例代码。
- `Dev-Plugin-Config-Migration`：配置迁移策略与脚本目标。
- `Dev-Modularization-Overview`：阶段进度与现状对照。

## 发布前检查

- 所有内置插件在默认配置下可运行。
- `plugins.yaml` / `marketplaces.yaml` 在空文件情况下安全降级。
- 插件覆盖机制生效（同名 `id` 覆盖 builtin）。

## 发布后检查

- 热重载 / 单插件重载 API 可用。
- Marketplace 插件安装/卸载/升级流程完整。
- SDK 类型与服务端事件一致。
