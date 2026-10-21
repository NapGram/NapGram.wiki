# 升级与迁移

## 升级建议流程（Docker）

1. 备份
   - 备份 PostgreSQL（见 [备份与恢复](Operations-Backup-Restore)）
   - 备份 `DATA_DIR`（插件、日志、缓存、配置）
2. 拉取新镜像 / 更新代码
3. 执行数据库迁移
   - 默认启动方式（`/app/entrypoint.sh`）会自动执行 Drizzle 迁移
   - 也可手动执行：
     ```bash
     DATABASE_URL=... bun /app/main/node_modules/.bin/drizzle-kit migrate \
       --config /app/main/tools/drizzle.config.ts
     ```
4. 重启服务并观察日志
5. 访问控制台与 `/api/monitor/*` 验证

## 注意事项

- `ADMIN_TOKEN` 未固定时，升级/重启会生成新 token，导致旧会话失效；建议在 `docker-compose.yml` 中固定该值。
- 当前版本使用 **Drizzle ORM**；旧版本使用 Prisma。`main/tools/drizzle/0000_*.sql` 是幂等的 Prisma → Drizzle 过渡迁移，可在已有数据库上执行。
- 升级前先停止旧容器，避免两个进程同时迁移/写入。

## FAQ

### 1) 我之前一直用 `prisma db push`，升级时要怎么做？

- 生产环境不要再用 `prisma db push`，统一让容器 entrypoint 执行 Drizzle 迁移。
- 如果 `docker-compose.yml` 里手动写了 `command: npx prisma db push ...`，升级时删除该覆盖，使用镜像默认 entrypoint。

### 2) 升级后出现 `QqBotType` 相关报错怎么办？

旧版本曾使用 `oicq` 作为 QQ Bot 类型，当前只支持 `napcat` / `qqofficial`。若数据库仍有旧数据：

1. 先备份数据库
2. 把历史数据统一改为 `napcat`
   ```sql
   UPDATE "QqBot" SET "type" = 'napcat' WHERE "type"::text = 'oicq';
   ```
3. 再执行迁移

### 3) 插件升级后没有生效？

- 确认 `plugins.yaml` 中的 `module` 指向新版本目录
- 调用 `POST /api/admin/plugins/reload` 或重启
- 检查 `GET /api/admin/plugins/status` 中的失败项

### 4) Web 控制台打不开？

- 确认镜像包含前端产物（`/app/public/index.html`）
- 检查 `UI_PATH` / `UI_PROXY` 是否被错误覆盖
- 查看容器日志中的静态资源警告

## 相关文档

- [Docker Compose 部署](Operations-Docker-Compose)
- [备份与恢复](Operations-Backup-Restore)
- [插件运维配置](Operations-Plugins)
