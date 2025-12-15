# 升级与迁移

## 升级建议流程（Docker）

1. 备份
   - 备份 Postgres（见 [备份与恢复](Operations-Backup-Restore)）
   - 备份 `DATA_DIR`
2. 拉取新镜像 / 更新代码
3. 执行数据库迁移
   - `prisma migrate deploy`
4. 重启服务并观察日志
5. 访问控制台与监控接口验证

## 注意事项

- `ADMIN_TOKEN` 未固定时，升级/重启会生成新 token，可能导致无法登录旧会话；建议在 `.env` 中固定该值。
