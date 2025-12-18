# NapGram 文档

本 Wiki 为 NapGram 的「纯 Markdown」项目文档。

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

1. 准备 NapCat（并开启 WebSocket 服务），拿到 `NAPCAT_WS_URL`（例如 `ws://napcat:3001`）。
2. 准备 PostgreSQL，拿到 `DATABASE_URL`（例如 `postgresql://user:pass@postgres:5432/napgram`）。
3. 准备 Telegram 凭据（`TG_API_ID / TG_API_HASH / TG_BOT_TOKEN`）。
4. 参考仓库内的示例文件完成配置并启动容器：
   - 本仓库不再提供/跟踪示例 compose 或本地 env 配置文件，请按你的部署方式自行准备配置
5. 访问 Web 控制台：`http://<host>:8080/`，使用 `ADMIN_TOKEN` 登录（启动日志会输出；未配置时会自动生成临时 token）。

## 约定与术语

- **NapGram**：桥接服务本体（Node.js + TypeScript）。
- **NapCat**：QQ 侧协议端（OneBot 11 / WebSocket）。
- **mtcute**：Telegram 侧客户端（MTProto）。
- **Pair / 配对**：一条 QQ 群（或临时会话）与一个 Telegram chat/thread 的绑定关系（见 `ForwardPair`）。
- **Instance / 实例**：一套独立的运行上下文（QQ/TG 客户端 + 配对 + Feature）。

## 相关项目

- [NapLink](https://github.com/NapLink/NapLink) - NapCat WebSocket 客户端 SDK（TypeScript）
