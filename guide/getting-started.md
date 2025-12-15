# 快速开始

本页以「Docker Compose 部署」为主线，尽量用最少步骤跑起来 NapGram。

## 前置条件

- NapCat 已部署并开启 WebSocket（你需要可访问的 `NAPCAT_WS_URL`）
- PostgreSQL 14+（你需要可访问的 `DATABASE_URL`）
- Telegram 凭据：
  - `TG_API_ID` / `TG_API_HASH`：来自 https://my.telegram.org
  - `TG_BOT_TOKEN`：来自 `@BotFather`

## 部署（推荐：docker compose）

1. 获取项目并准备配置文件

   - 参考 `../../main/.env.example` 生成你的 `main/.env`（或复制到 `.env` 供 compose 使用）
   - 参考 `../../compose.example.yaml` 生成你的 `docker-compose.yml`

2. 必填配置（最小集合）

   - `NAPCAT_WS_URL`：NapCat WebSocket 地址（例：`ws://napcat:3001`）
   - `DATABASE_URL`：Postgres 连接串（例：`postgresql://napgram_user:***@postgres:5432/napgram`）
   - `TG_API_ID` / `TG_API_HASH` / `TG_BOT_TOKEN`
   - `WEB_ENDPOINT`：对外可访问的 NapGram URL（用于媒体/头像等链接；例：`http://localhost:8080`）

3. 媒体挂载（强烈建议）

   NapGram 会读取 NapCat 的 QQ 数据目录来获取媒体文件。请在 compose 中把 NapCat 的数据目录挂载到容器内的 `/app/.config/QQ`（示例见 `../../compose.example.yaml`）。

4. 启动

   - 首次启动需要初始化 Prisma：容器通常会执行 `prisma migrate deploy` 或 `prisma db push`（取决于你的启动命令/镜像）
   - 启动完成后访问 `http://<host>:8080/`

## 登录管理后台（ADMIN_TOKEN）

- `ADMIN_TOKEN` 未设置时，启动日志会输出一个**临时** token（重启会变化）。
- 设置了 `ADMIN_TOKEN` 后，可用固定 token 登录。
- 登录入口：`http://<host>:8080/login`
- API 调用：推荐使用 `Authorization: Bearer <token>`（详见 [认证 API](../api/auth.md)）。

## 下一步

- 配置项详解：[配置与环境变量](./configuration.md)
- 绑定与命令：[Telegram 命令参考](./commands.md)
- Web 控制台能力：[Web 控制台](./web-console.md)
