# Docker Compose 部署

仓库提供 `compose.example.yaml` 作为完整示例，包含 NapGram 与 PostgreSQL 两个服务。

## 快速使用

```bash
cp compose.example.yaml docker-compose.yml
# 修改 TG_API_ID / TG_API_HASH / TG_BOT_TOKEN / ADMIN_TOKEN / DATABASE_URL
docker compose up -d
```

## 关键配置

### 1) 数据持久化

```yaml
volumes:
  - ./data:/app/data                 # DATA_DIR：日志、缓存、插件、临时文件
  - postgres_data:/var/lib/postgresql/data
```

### 2) NapCat 数据挂载（媒体相关）

```yaml
volumes:
  - /path/to/napcat/data:/app/.config/QQ
```

NapGram 通过该目录读取 QQ 媒体文件。

### 3) WEB_ENDPOINT

`WEB_ENDPOINT` 必须是 **Telegram 客户端可访问** 的地址，否则媒体/头像链接会失效。

### 4) 数据库初始化

容器 entrypoint 会自动执行 Drizzle 迁移：

```text
/app/main/tools/run-drizzle-migrations.sh
```

迁移失败会中止启动。需要手动执行时：

```bash
docker compose exec napgram sh -lc \
  'DATABASE_URL=$DATABASE_URL bun /app/main/node_modules/.bin/drizzle-kit migrate --config /app/main/tools/drizzle.config.ts'
```

### 5) 运行用户与权限

示例中通过 `user: "1000"` 指定运行 UID，建议与 NapCat 数据目录的属主一致，避免媒体文件不可读或 `DATA_DIR` 不可写。

### 6) 镜像标签

- 稳定版：`latest` / `vX.Y.Z`
- 开发版：`dev-latest` / `dev-YYYYMMDD`

默认镜像：`registry.gitlab.com/magisk3171/napgram-ecosystem/napgram`。

## 常用命令

```bash
docker compose logs -f napgram
docker compose restart napgram
docker compose pull && docker compose up -d
```

## 相关文档

- [快速开始](Guide-Getting-Started)
- [配置与环境变量](Guide-Configuration)
- [升级与迁移](Operations-Upgrade)
- [备份与恢复](Operations-Backup-Restore)
