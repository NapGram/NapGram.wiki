# NapGram 文档

本 Wiki 为 NapGram 的「纯 Markdown」项目文档。

## 导航

- [指南](guide/index.md)
- [API](api/index.md)
- [参考](reference/index.md)
- [运维](operations/docker-compose.md)
- [更新日志](changelog.md)

命令相关的详细指南：

- [群组管理命令使用指南（基础）](guide/commands/group-management-basic.md)
- [群组管理命令使用指南（高级）](guide/commands/group-management-advanced.md)
- [请求处理与QQ交互使用指南](guide/commands/requests-and-qq-interaction.md)

## 快速开始（最短路径）

1. 准备 NapCat（并开启 WebSocket 服务），拿到 `NAPCAT_WS_URL`（例如 `ws://napcat:3001`）。
2. 准备 PostgreSQL，拿到 `DATABASE_URL`（例如 `postgresql://user:pass@postgres:5432/napgram`）。
3. 准备 Telegram 凭据（`TG_API_ID / TG_API_HASH / TG_BOT_TOKEN`）。
4. 参考仓库内的示例文件完成配置并启动容器：
   - `compose.example.yaml`：https://github.com/NapLink/NapGram/blob/main/compose.example.yaml
   - `main/.env.example`：https://github.com/NapLink/NapGram/blob/main/main/.env.example
5. 访问 Web 控制台：`http://<host>:8080/`，使用 `ADMIN_TOKEN` 登录（启动日志会输出；未配置时会自动生成临时 token）。

## 约定与术语

- **NapGram**：桥接服务本体（Node.js + TypeScript）。
- **NapCat**：QQ 侧协议端（OneBot 11 / WebSocket）。
- **mtcute**：Telegram 侧客户端（MTProto）。
- **Pair / 配对**：一条 QQ 群（或临时会话）与一个 Telegram chat/thread 的绑定关系（见 `ForwardPair`）。
- **Instance / 实例**：一套独立的运行上下文（QQ/TG 客户端 + 配对 + Feature）。

## 相关项目

- [NapLink](https://github.com/NapLink/NapLink) - NapCat WebSocket 客户端 SDK（TypeScript）
