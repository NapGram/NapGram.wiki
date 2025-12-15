# Docker Compose 运维指南

本项目提供多个 compose 示例：

- `../../compose.example.yaml`：生产部署示例（含 postgres）
- `../../compose.stable.yaml`：偏稳定的配置示例
- `../../compose.edge.yaml`：偏前沿/实验配置示例
- `../../compose.dev.yaml`：开发联调示例（挂载源码、运行 dev、挂载本地前端产物）

## 关键点

## 1) 数据持久化

至少建议持久化：

- NapGram `DATA_DIR`（默认 `./data` → 容器 `/app/data`）
- Postgres 数据目录（compose volume）

## 2) NapCat 数据挂载（媒体相关）

在 `napgram` 服务中挂载 NapCat 数据目录到容器 `/app/.config/QQ`，用于读取 QQ 媒体文件。

示例片段（请按你的实际路径修改）：

```yaml
volumes:
  - ./data:/app/data
  - /path/to/napcat/data:/app/.config/QQ
```

## 3) WEB_ENDPOINT

`WEB_ENDPOINT` 必须是「Telegram 客户端可访问」的地址，否则媒体/头像链接会失效。

## 4) 初始化数据库

首次启动需要 Prisma 初始化：

- 生产推荐：`prisma migrate deploy`
- 开发常用：`prisma db push`

具体以镜像/启动命令为准（示例见 `../../compose.example.yaml` 的 `command`）。
