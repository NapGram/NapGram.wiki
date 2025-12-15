# 备份与恢复

## 备份项

- Postgres 数据库（强烈建议）
- `DATA_DIR`（日志、缓存、临时文件、`config.json` 等）

## Postgres 备份（示例）

在宿主机执行（按实际容器名/凭据替换）：

```bash
docker exec -t napgram-postgres pg_dump -U napgram_user napgram > napgram.sql
```

恢复：

```bash
cat napgram.sql | docker exec -i napgram-postgres psql -U napgram_user -d napgram
```

## DATA_DIR 备份（示例）

```bash
tar -czf napgram-data.tar.gz data/
```

