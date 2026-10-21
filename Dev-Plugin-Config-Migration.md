# 插件配置与迁移

本页说明插件配置文件、目录约定与从旧版本迁移时的注意事项。

## 配置文件与目录

默认位置（均在 `DATA_DIR` 下）：

- `DATA_DIR/plugins/plugins.yaml` - 插件清单（可由 `PLUGINS_CONFIG_PATH` 覆盖）
- `DATA_DIR/plugins/marketplaces.yaml` - 市场索引（可由 `PLUGINS_MARKETPLACES_PATH` 覆盖）
- `DATA_DIR/plugins/` - 本地插件目录（可由 `PLUGINS_DIR` 覆盖，只扫描一层）
- `DATA_DIR/plugins/cache/` - 市场索引缓存（可由 `PLUGINS_CACHE_DIR` 覆盖）
- `DATA_DIR/plugins/<pluginId>/<version>/` - Marketplace 安装目录

> 所有插件路径必须位于 `DATA_DIR` 内，系统会拒绝加载外部路径。

## plugins.yaml 结构

```yaml
plugins:
  - id: commands
    module: ./local/commands.js   # 相对路径基于 plugins.yaml 所在目录
    enabled: true                 # 默认 true
    config:
      prefix: /

  - id: my-marketplace-plugin
    module: ./my-marketplace-plugin/1.0.0/index.js
    enabled: true
    source:
      type: marketplace
      version: 1.0.0
      url: https://example.com/market/index.json
```

字段说明：

- `id`：插件唯一 ID（非法字符会被替换）
- `module`：插件入口文件路径，必须在 `DATA_DIR` 内
- `enabled`：是否启用，默认 `true`
- `config`：传给插件 `install(ctx, config)` 的配置对象
- `source`：Marketplace 来源信息（通常由系统写入）

## marketplaces.yaml 结构

```yaml
version: 1
indexes:
  - id: official
    url: https://example.com/market/index.json
    enabled: true
```

- `version`：当前固定为 `1`
- `indexes`：索引列表；`enabled: false` 时跳过刷新

## 加载优先级

1. `plugins.yaml`（显式配置）
2. `PLUGINS_DIR` 目录扫描（默认 `DATA_DIR/plugins`，只看一层文件）
3. Builtin 插件（可被同 ID 覆盖）

同名 `id` 规则：

- 配置文件中的插件覆盖 local / builtin
- builtin 被覆盖时跳过加载

## 从旧版本迁移

### 默认目录变化

旧版本的本地插件默认目录是 `DATA_DIR/plugins/local`；当前默认是 `DATA_DIR/plugins`。迁移方式：

- 把插件文件移到 `DATA_DIR/plugins/`，或
- 显式设置 `PLUGINS_DIR=<旧目录>`

### Marketplace 安装路径变化

旧版本：`DATA_DIR/plugins/marketplace/<pluginId>/<version>/`
当前：`DATA_DIR/plugins/<pluginId>/<version>/`

旧目录不会被自动迁移。重新安装插件，或手动移动目录并把 `plugins.yaml` 中的 `module` 更新为新路径。

### 配置格式

旧版 `plugins.yaml` 若仍使用 `koishi` / `apply` 形态，当前原生运行时不加载，需要改写为 `NapGramPlugin`（`definePlugin`）格式。

### 环境变量

`PLUGINS_ENABLED`、`PLUGINS_GATEWAY_URL`、`PLUGINS_INSTANCES`、`PLUGINS_DEBUG_SESSIONS` 属于已废弃的 Gateway 方案，当前无效。

## 热重载

- 全量重载：`POST /api/admin/plugins/reload`
- 单插件重载：`POST /api/admin/plugins/:id/reload`

接口认证见 [插件运维配置](Operations-Plugins)。
