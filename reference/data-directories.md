# 数据目录与文件

NapGram 运行时会在 `DATA_DIR` 下读写多类文件，建议用 volume 持久化。

## DATA_DIR（默认 ./data）

典型结构（示意）：

```
data/
├── logs/                 # 日志目录（LOG_FILE 默认落在这里）
├── cache/                # CACHE_DIR 默认位置
├── temp/                 # 临时文件目录（/temp/:filename）
└── config.json           # 系统设置（/api/admin/settings）
```

## NapCat 数据挂载（/app/.config/QQ）

为了访问 QQ 侧媒体文件，建议把 NapCat 的数据目录挂载到容器内 `/app/.config/QQ`（示例见 [Docker Compose 运维指南](../operations/docker-compose.md)）。
