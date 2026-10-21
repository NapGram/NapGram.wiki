# 快速开始

本页以 Docker Compose 为主线，用最少的步骤把 NapGram 跑起来。

## 前置条件

- NapCat 已部署并开启 WebSocket（你需要可访问的 `NAPCAT_WS_URL`）
- PostgreSQL 14+（你需要可访问的 `DATABASE_URL`）
- Telegram 凭据：
  - `TG_API_ID` / `TG_API_HASH`：来自 https://my.telegram.org
  - `TG_BOT_TOKEN`：来自 `@BotFather`

## 部署（推荐：docker compose）

1. 获取仓库并复制示例配置

   ```bash
   git clone https://github.com/NapGram/NapGram.git
   cd NapGram
   cp compose.example.yaml docker-compose.yml
   ```

2. 编辑 `docker-compose.yml`

   至少修改以下环境变量：

   - `TG_API_ID` / `TG_API_HASH` / `TG_BOT_TOKEN`：Telegram 必填项
   - `DATABASE_URL`：Postgres 连接串，需与 `postgres` 服务的库名/用户/密码一致
   - `ADMIN_TOKEN`：固定一个强随机字符串（未设置时容器会生成临时 token，重启后变化）
   - `WEB_ENDPOINT`：Telegram 客户端可访问的 NapGram 地址（媒体/头像链接会用到）

3. 挂载 NapCat 数据目录（强烈建议）

   NapGram 会读取 NapCat 的 QQ 数据目录获取媒体文件。把 NapCat 数据目录挂载到容器内 `/app/.config/QQ`：

   ```yaml
   volumes:
     - ./data:/app/data
     - /path/to/napcat/data:/app/.config/QQ
   ```

4. 启动

   ```bash
   docker compose pull
   docker compose up -d
   docker compose logs -f napgram
   ```

   容器 entrypoint 会自动执行 Drizzle 迁移（`main/tools/run-drizzle-migrations.sh`），成功后启动 `main/build/index.js`。

5. 打开控制台

   - 地址：`http://<host>:8080/`
   - 登录：使用 `ADMIN_TOKEN`（或启动日志中打印的临时 token）

## 镜像标签

- 稳定版（Release）：`latest` + `vX.Y.Z`
- 开发版（每日构建）：`dev-latest` + `dev-YYYYMMDD`

默认仓库：`registry.gitlab.com/magisk3171/napgram-ecosystem/napgram`，也可使用 GHCR 镜像。

## 不使用 Docker 的本地运行

见 [本地开发](Guide-Development)。核心步骤是 `bun install`、配置环境变量、`bun run build`，然后在 `main` 目录执行 `bun run start`。

## 下一步

- 配置项详解：[配置与环境变量](Guide-Configuration)
- 绑定与命令：[Telegram 命令参考](Guide-Commands)
- Web 控制台能力：[Web 控制台](Guide-Web-Console)
- 插件安装与配置：[插件运维配置](Operations-Plugins)
