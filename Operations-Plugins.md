# 插件系统（宿主 / 市场源）

NapGram 支持在**进程内启动插件宿主**，插件通过 NapGram Gateway 收消息/发消息，用于后续插件市场与生态扩展。

## 启用方式

插件系统默认关闭。通过环境变量开启：

- `PLUGINS_ENABLED=1`：启用插件宿主

## 运行时配置（常用）

- `PLUGINS_GATEWAY_URL=ws://127.0.0.1:8765`：NapGram Gateway 地址（默认本机）
- `PLUGINS_INSTANCES=0`：订阅实例列表（逗号分隔）
- `PLUGINS_DEBUG_SESSIONS=1`：打印插件 `session`（联调用）

## 插件加载来源

二选一或组合使用（均要求路径在 `DATA_DIR` 下）：

- `PLUGINS_CONFIG_PATH=/app/data/plugins/plugins.yaml`：从 JSON/YAML 配置文件加载
- `PLUGINS_DIR=/app/data/plugins/local`：从目录加载插件（默认只加载 `.js/.mjs/.cjs`）
- `PLUGINS_ALLOW_TS=1`：允许加载 `.ts` 插件（仅建议开发环境；生产默认拒绝）

## 管理接口额外令牌（可选）

- `PLUGIN_ADMIN_TOKEN=...`：插件管理接口的额外管理令牌（不依赖 DB Token；不设置时仅允许 `ADMIN_TOKEN`）

## Marketplace 安装（可选）

默认更推荐“自带依赖的 zip/tgz 包”。当你需要兼容 npm 风格包（安装阶段执行包管理器）时再启用以下开关：

- `PLUGIN_ALLOW_NPM_INSTALL=1`：允许安装阶段执行 `pnpm install`（默认关闭）
- `PLUGIN_ALLOW_NETWORK=1`：安装阶段需要网络（与插件运行期 network 权限共用开关）
- `PLUGIN_ALLOW_INSTALL_SCRIPTS=1`：允许执行 `postinstall` 等脚本（风险高，默认关闭）
- `PLUGIN_NPM_REGISTRY=...`：指定 npm registry（可选）

运行期网络/文件权限（高风险，按需开启）：

- `PLUGIN_NETWORK_ALLOWLIST=...`：运行期网络 allowlist（逗号分隔前缀）
- `PLUGIN_ALLOW_FS=1`：运行期文件系统权限开关

