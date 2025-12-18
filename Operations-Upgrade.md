# 升级与迁移

## 升级建议流程（Docker）

1. 备份
   - 备份 Postgres（见 [备份与恢复](Operations-Backup-Restore)）
   - 备份 `DATA_DIR`
2. 拉取新镜像 / 更新代码
3. 执行数据库迁移（推荐）
   - 使用镜像默认启动方式（`/app/entrypoint.sh`），会执行 `prisma migrate deploy`
4. 重启服务并观察日志
5. 访问控制台与监控接口验证

## 注意事项

- `ADMIN_TOKEN` 未固定时，升级/重启会生成新 token，可能导致无法登录旧会话；建议在部署用的 `docker-compose.yml` 中固定该值。

## FAQ

### 1) 我之前一直用 `prisma db push`，升级时要怎么做？

- 生产环境建议优先使用 `prisma migrate deploy`（迁移可回放、可审计），不要长期把 `prisma db push` 当作升级手段。
- 如果你的 `docker-compose.yml` 里手动写了 `command: npx prisma db push ...`，升级时建议去掉该 `command` 覆盖，让容器走默认 entrypoint（会自动跑迁移）。

### 2) 升级后出现 `QqBotType` 移除 `oicq` 的报错怎么办？

这是 Prisma 的保护提示：新版本移除了枚举值 `oicq`，但你的数据库里可能仍有旧数据/旧枚举分支。

推荐做法（一次性修复）：

1. **先备份数据库**
2. **把历史数据中的 `oicq` 统一改为 `napcat`**
   ```sql
   UPDATE "public"."QqBot" SET "type" = 'napcat' WHERE "type" = 'oicq';
   ```
3. **再执行迁移**
   - 推荐：`npx prisma migrate deploy`
   - 如果你确实在用 `prisma db push`（开发/临时场景），需要加 `--accept-data-loss`（这里的 data loss 仅指移除枚举分支）：
     ```bash
     npx prisma db push --accept-data-loss
     ```
