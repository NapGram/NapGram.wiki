# 本地开发

本项目使用 pnpm workspace，后端位于 `../../main/`，前端构建产物位于 `../../web/dist/`（镜像会打包该目录）。

## 后端开发（main）

1. 安装依赖（仓库根目录）

   - `pnpm install`

2. 配置环境变量

   - 通过你的启动方式配置环境变量（例如 compose 的 `environment:`、容器平台的 env 配置、或本地 shell 导出）

3. 启动开发模式

   - `pnpm --filter @napgram/core run dev`

该命令等价于 `tsx watch --env-file=<your-env-file> src/index.ts`（见 `main/package.json`）。

## 数据库与 Prisma

- 生成客户端：`pnpm --filter @napgram/core exec prisma generate`
- 推送 schema（开发环境常用）：`pnpm --filter @napgram/core exec prisma db push`
- 迁移部署（生产环境常用）：`pnpm --filter @napgram/core exec prisma migrate deploy`

schema 位于：`../../main/prisma/schema.prisma`。

## Docker 联调（可选）

如果你用 Docker 做开发联调：请自行编写/维护开发用的 `docker-compose.yml`（本仓库不再提供/跟踪示例）。

## 测试

- `pnpm --filter @napgram/core test`

## 插件系统重构

NapGram 正在进行原生插件系统重构，目标是移除 Koishi 依赖，建立独立的插件生态。

**开发进度追踪**: [插件重构日志](Dev-Plugin-Refactor-Log)

**相关文档**:
- [插件系统架构](Guide-Plugin-System)
- [插件开发指南](Guide-Plugin-Development)
