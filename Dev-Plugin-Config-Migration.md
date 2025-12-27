# 插件配置与迁移

本页补充阶段 4 的落地细节：统一 `plugins.yaml` / `marketplaces.yaml` / `plugins/local` 目录约定，并明确迁移策略与脚本目标。

## 配置文件与目录

默认位置（均在 `DATA_DIR` 下）：

- `DATA_DIR/plugins/plugins.yaml`（可由 `PLUGINS_CONFIG_PATH` 覆盖）
- `DATA_DIR/plugins/marketplaces.yaml`（可由 `PLUGINS_MARKETPLACES_PATH` 覆盖）
- `DATA_DIR/plugins/local/`（可由 `PLUGINS_DIR` 覆盖）
- `DATA_DIR/plugins/cache/`（Marketplace 索引缓存）

> 规则：所有插件路径必须在 `DATA_DIR` 内，系统会拒绝加载外部路径。

## plugins.yaml 结构

`plugins.yaml` 仅描述**插件清单与配置**，不存储 `load` 函数。

```yaml
plugins:
  - id: commands
    module: ./local/commands.js  # 相对路径基于 plugins.yaml 所在目录
    enabled: true                # 默认 true
    config:
      prefix: /

  - id: my-marketplace-plugin
    module: ./marketplace/my-plugin/1.0.0/index.js
    enabled: true
    source:
      type: marketplace
      version: 1.0.0
      url: https://example.com/market/index.json
```

字段说明：

- `id`：插件唯一 ID，会做 sanitize（非法字符会被替换）。
- `module`：插件入口文件路径（可相对，也可绝对，但必须在 `DATA_DIR`）。
- `enabled`：是否启用，默认 `true`。
- `config`：插件配置对象（直接传给 `install(ctx, config)`）。
- `source`：Marketplace 来源信息（通常由系统写入，不建议手工维护）。

## marketplaces.yaml 结构

```yaml
version: 1
indexes:
  - id: official
    url: https://example.com/market/index.json
    enabled: true
```

字段说明：

- `version`：当前固定为 `1`。
- `indexes`：Marketplace 索引列表；`enabled: false` 则跳过刷新。

## 加载优先级

1. `plugins.yaml`（显式配置优先）
2. `plugins/local/`（自动扫描的本地插件）
3. Builtin 插件（可被同 ID 覆盖）

同名 `id` 规则：

- 配置文件中的插件会覆盖 local/builtin。
- builtin 插件被覆盖时会被跳过加载。

## 迁移策略（阶段 4）

### 保持向后兼容

- 现有环境变量仍可用；内置插件会读取 env 作为默认配置。
- `plugins.yaml` 仅用于显式覆盖行为，不破坏旧部署。

### 建议迁移映射

| 旧配置 | 新插件配置（示例） |
| --- | --- |
| `ENABLE_OFFLINE_NOTIFICATION` | `notifications.enabled` |
| `ADMIN_QQ` / `ADMIN_TG` | `notifications.adminQQ` / `notifications.adminTG` |
| `OFFLINE_NOTIFICATION_COOLDOWN` | `notifications.cooldownMs` |

> 说明：网关插件目前以端口为配置项（`gateway.port`）；如需开启请在 `plugins.yaml` 中启用 `gateway` 并设置端口。

### 迁移脚本目标（待补齐）

迁移脚本应提供以下能力：

- 读取当前 env + `plugins.yaml`。
- 将 env 中的关键设置写入对应插件的 `config`。
- 保留已有 `plugins.yaml` 中的插件顺序与状态。
- 以 **dry-run** 输出变更 diff，确认后再写入。

建议命令形态：

```bash
pnpm --filter ./main exec node tools/plugins-migrate.mjs --dry-run
```

## 热重载与单插件重载

- 全量重载：`POST /api/admin/plugins/reload`
- 单插件重载：`POST /api/admin/plugins/:id/reload`

> 具体接口见 `Operations-Plugins` 与 `Guide-Plugin-System`。
