# 发布与测试清单

本页列出发布前的验证项与发布规则。工具链统一使用 **Bun**。

## 测试矩阵

仓库根目录：

```bash
bun install --frozen-lockfile
bun run build
bun run type-check
bun run lint
bun run test
```

宿主包：

```bash
cd main
bun run check:bundle     # 检查打包产物完整性
bun run test:coverage:ci # 覆盖率门槛
```

需要 PostgreSQL 的集成测试应先应用迁移：

```bash
DATABASE_URL=postgresql://... bun main/node_modules/.bin/drizzle-kit migrate \
  --config main/tools/drizzle.config.ts
```

## 发布策略

### Builtin 插件

- 与主程序版本同步发布
- 清单由 `packages/builtins/src/index.ts` 维护
- 默认启用项必须通过完整测试；默认关闭项至少验证可手动启用

### External 插件

- 独立版本与发布节奏
- 推荐独立仓库与变更日志
- Marketplace 索引更新后刷新缓存：`POST /api/admin/marketplaces/refresh`

### SDK

- `@napgram/sdk`、`sdk-core`、`sdk-utils` 与主程序保持兼容
- 事件类型或 API 变更时同步更新类型定义与插件模板

## 镜像与 Web 控制台

- 基础镜像：`oven/bun:1.4.x-alpine`
- 稳定版标签：`latest` + `vX.Y.Z`
- 开发版标签：`dev-latest` + `dev-YYYYMMDD`
- 默认推送仓库：`registry.gitlab.com/magisk3171/napgram-ecosystem/napgram`
- Web 控制台由 `napgram-ui-dist` 仓库构建，CI checkout 到 `./web` 后打包进镜像
- 多架构：`linux/amd64`、`linux/arm64`

## 发布前检查

- [ ] 空 `plugins.yaml` / 空 `marketplaces.yaml` 不影响启动
- [ ] 插件覆盖机制生效（同名 `id` 覆盖 builtin）
- [ ] 容器 entrypoint 能成功执行 Drizzle 迁移
- [ ] `bun run check:bundle` 通过
- [ ] 控制台可登录，`/api/monitor/*` 可访问
- [ ] 适配器（NapCat / Telegram）连接正常

## 发布后检查

- [ ] 全量重载 / 单插件重载 API 可用
- [ ] Marketplace 安装/升级/回滚/卸载流程完整
- [ ] SDK 类型与服务端事件一致
- [ ] 升级路径（旧数据 → 新 schema）验证通过

## 相关文档

- [插件运维配置](Operations-Plugins)
- [升级与迁移](Operations-Upgrade)
- [开发指南](Guide-Development)
