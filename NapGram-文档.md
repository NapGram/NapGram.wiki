# NapGram 文档

## 快速开始（最短路径）

1. 准备 NapCat（并开启 WebSocket 服务），拿到 `NAPCAT_WS_URL`（例如 `ws://napcat:3001`）。
2. 准备 PostgreSQL，拿到 `DATABASE_URL`（例如 `postgresql://user:pass@postgres:5432/napgram`）。
3. 准备 Telegram 凭据（`TG_API_ID / TG_API_HASH / TG_BOT_TOKEN`）。
4. 参考 `compose.example.yaml` 与 `main/.env.example` 完成配置并启动容器。
5. 访问 Web 控制台：`http://<host>:8080/`，使用 `ADMIN_TOKEN` 登录（启动日志会输出；未配置时会自动生成临时 token）。

## 约定与术语

- **NapGram**：桥接服务本体（Node.js + TypeScript）。
- **NapCat**：QQ 侧协议端（OneBot 11 / WebSocket）。
- **mtcute**：Telegram 侧客户端（MTProto）。
- **Pair / 配对**：一条 QQ 群（或临时会话）与一个 Telegram chat/thread 的绑定关系（见 `ForwardPair`）。
- **Instance / 实例**：一套独立的运行上下文（QQ/TG 客户端 + 配对 + Feature）。

