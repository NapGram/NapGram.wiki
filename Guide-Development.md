# 本地开发

本项目使用 pnpm workspace，后端位于 `../../main/`，前端构建产物位于 `../../web/dist/`（镜像会打包该目录）。

## 后端开发（main）

1. 安装依赖（仓库根目录）

   - `pnpm install`

2. 配置环境变量

   - 复制 `../../main/.env.example` 为 `../../main/.env` 并填写必填项

3. 启动开发模式

   - `pnpm --filter @napgram/core run dev`

该命令等价于 `tsx watch --env-file=.env src/index.ts`（见 `main/package.json`）。

## 数据库与 Prisma

- 生成客户端：`pnpm --filter @napgram/core exec prisma generate`
- 推送 schema（开发环境常用）：`pnpm --filter @napgram/core exec prisma db push`
- 迁移部署（生产环境常用）：`pnpm --filter @napgram/core exec prisma migrate deploy`

schema 位于：`../../main/prisma/schema.prisma`。

## 使用 compose.dev（推荐）

`../../compose.dev.yaml` 提供了一个偏开发的容器编排示例（含挂载与 `pnpm run dev` 启动方式），适合联调 NapCat 与本地前端。

## 测试

- `pnpm --filter @napgram/core test`
