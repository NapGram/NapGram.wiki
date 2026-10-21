# NapGram 文档

NapGram 是一个基于 [NapCat](https://github.com/NapNeko/NapCatQQ) 与 [mtcute](https://github.com/mtcute/mtcute) 的 QQ ↔ Telegram 消息桥接服务。

- **运行时**：Bun 1.4+（不再依赖 Node.js），TypeScript
- **数据库**：PostgreSQL + Drizzle ORM（容器启动时自动执行迁移）
- **插件**：原生进程内插件系统，插件通过 `@napgram/sdk` 接入
- **控制台**：随镜像内置，默认监听 `8080`

## 导航

- [指南](Guide)
- [API](API)
- [参考](Reference)
- [运维](Operations)
- [更新日志](Changelog)

命令相关的详细指南：

- [群组管理命令使用指南（基础）](Commands-Group-Management-Basic)
- [群组管理命令使用指南（高级）](Commands-Group-Management-Advanced)
- [请求处理与QQ交互使用指南](Commands-Requests-And-QQ-Interaction)

插件系统相关文档：

- [插件系统架构](Guide-Plugin-System)
- [插件开发指南](Guide-Plugin-Development)
- [插件运维配置](Operations-Plugins)
- [Legacy：Gateway 协议（Koishi v1，废弃）](Reference-Gateway-Protocol)

## 快速开始（最短路径）

1. 准备 NapCat，开启 WebSocket 服务，拿到 `NAPCAT_WS_URL`（例如 `ws://napcat:3001`）。
2. 准备 PostgreSQL，拿到 `DATABASE_URL`（例如 `postgresql://user:pass@postgres:5432/napgram`）。
3. 准备 Telegram 凭据（`TG_API_ID` / `TG_API_HASH` / `TG_BOT_TOKEN`）。
4. 复制仓库内的示例配置并启动：

   ```bash
   cp compose.example.yaml docker-compose.yml
   # 编辑 docker-compose.yml 中的 TG_API_ID / TG_API_HASH / TG_BOT_TOKEN
   docker compose up -d
   ```

   容器启动时会自动执行 Drizzle 迁移，然后启动应用。

5. 访问 Web 控制台：`http://<host>:8080/`，使用 `ADMIN_TOKEN` 登录（未配置时启动日志会输出自动生成的临时 token）。

## 约定与术语

- **NapGram**：桥接服务本体（Bun + TypeScript）。
- **NapCat**：QQ 侧协议端（OneBot 11 / WebSocket）。
- **mtcute**：Telegram 侧客户端（MTProto）。
- **Pair / 配对**：一条 QQ 群（或临时会话）与一个 Telegram chat/thread 的绑定关系。
- **Instance / 实例**：一套独立的运行上下文（QQ/TG 客户端 + 配对 + 功能）。
- **插件**：运行在 NapGram 进程内、通过 `@napgram/sdk` 注册事件与命令的模块。

## 相关项目

- [NapLink](https://github.com/NapGram/NapLink) - NapCat WebSocket 客户端 SDK（TypeScript）
- [napgram-plugin-template](https://github.com/NapGram/napgram-plugin-template) - 原生插件模板
- [napgram-marketplace](https://github.com/NapGram/napgram-marketplace) - 官方插件市场索引
- [napgram-ui-dist](https://github.com/NapGram/napgram-ui-dist) - Web 控制台前端源码
