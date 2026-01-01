# 插件系统（原生运行时 / 市场）

NapGram 插件直接运行在 NapGram 进程内，通过原生事件总线收消息、通过原生 API 发消息（**不需要 WebSocket Gateway**）。

## 启用方式

原生插件运行时会随 NapGram 一起启动；当 `DATA_DIR/plugins/` 下存在插件配置或插件文件时即会加载。

> 如需通过 Web 控制台/管理 API 操作插件，请确保设置了 `ADMIN_TOKEN`（用于认证）。

## 运行时配置（常用）

- `PLUGINS_CONFIG_PATH=/app/data/plugins/plugins.yaml`：从 JSON/YAML 配置文件加载（默认即该路径）
- `PLUGINS_DIR=/app/data/plugins/local`：从目录加载插件（默认即该路径）
- `PLUGINS_ALLOW_TS=1`：允许加载 `.ts` 插件（仅建议开发环境；生产默认建议关闭）

## 插件加载来源

二选一或组合使用（均要求路径在 `DATA_DIR` 下）：

- `PLUGINS_CONFIG_PATH=/app/data/plugins/plugins.yaml`
- `PLUGINS_DIR=/app/data/plugins/local`

## 默认内置插件（依赖顺序）

以下内置插件默认启用（低优先级，可被同名插件覆盖/禁用），安装顺序如下：

1. `adapter-qq-napcat` - QQ 适配器（NapCat）。
2. `adapter-telegram-mtcute` - Telegram 适配器（mtcute）。
3. `ping-pong` - 基础健康检查回显。
4. `commands` - CommandsFeature 注入（命令解析与分发）。
5. `qq-interaction` - QQ 互动命令（依赖 `commands`）。
6. `refresh` - 刷新命令（依赖 `commands`）。
7. `flags` - Flags 命令（依赖 `commands`）。
8. `request-handler` - 请求入库与自动化处理（依赖数据库与请求事件）。
9. `request-management` - 请求处理命令（依赖数据库）。
10. `group-management` - 群管理命令（依赖 `commands`）。
11. `media` - MediaFeature 注入（供转发与媒体处理使用）。
12. `recall` - RecallFeature 注入（独立运行）。
13. `forward` - ForwardFeature 注入（依赖 `media` 与 `commands`；在实例 `running` 时挂载）。
14. `monitoring` - 监控与健康检查接口（注册 `/api/monitor/*`）。
15. `statistics` - 管理统计接口（注册 `/api/admin/statistics/*`）。
16. `admin-auth` - 管理认证接口（`/api/auth/*`）。
17. `admin-instances` - 实例管理接口。
18. `admin-pairs` - 配对管理接口。
19. `admin-messages` - 消息管理接口。
20. `admin-logs` - 管理日志接口。
21. `admin-settings` - 管理配置与令牌接口。
22. `admin-plugins` - 插件与市场管理接口。
23. `admin-database` - 数据库管理接口。
24. `web-assets` - 头像/临时文件等公共资源。
25. `web-console` - Web 控制台 UI。

> 说明：如需替换或禁用内置插件，可在 `plugins.yaml` 声明同名 `id` 并设置 `enabled: false`。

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

---

## 配置示例

### 最小配置（推荐）

```bash
ADMIN_TOKEN=your-secure-token
```

### 开发环境配置

```bash
ADMIN_TOKEN=dev-token
PLUGINS_ALLOW_TS=1                    # 允许加载 .ts 插件
PLUGINS_DIR=/app/data/plugins/local   # 本地插件目录
LOG_LEVEL=debug                       # 详细日志
```

### 生产环境配置（高安全）

```bash
ADMIN_TOKEN=<strong-random-token>
PLUGINS_CONFIG_PATH=/app/data/plugins/plugins.yaml
PLUGINS_ALLOW_TS=0                    # 禁止 .ts 文件
PLUGIN_ALLOW_NETWORK=0                # 禁止网络访问
PLUGIN_ALLOW_FS=0                     # 禁止文件访问
PLUGIN_ALLOW_NPM_INSTALL=0            # 禁止 npm install
```

---

## 插件目录结构

默认情况下，插件相关文件存储在 `DATA_DIR/plugins/` 下：

```
data/
└── plugins/
    ├── plugins.yaml          # 插件配置文件
    ├── marketplaces.yaml     # Marketplace 索引配置
    ├── local/                # 本地插件目录
    │   ├── plugin-a.js
    │   └── plugin-b.js
    ├── marketplace/          # Marketplace 插件
    │   ├── my-plugin/
    │   │   ├── 1.0.0/
    │   │   └── 1.1.0/
    │   └── another-plugin/
    │       └── 2.0.0/
    └── cache/                # Marketplace 索引缓存
        └── marketplace-official.json
```

---

## 插件市场

NapGram 官方插件市场提供了经过审核的高质量插件，可通过 Web 控制台或 API 一键安装：

- **官方市场仓库**：[napgram-marketplace](https://github.com/NapGram/napgram-marketplace)
- **安装方式**：
  - Web 控制台：访问插件管理页面，浏览并安装插件
  - API：`POST /api/admin/plugins/:id/install-from-marketplace`

### 插件开发模板

如果你想开发自己的插件，可以使用官方模板快速开始：

- **插件模板仓库**：[napgram-plugin-template](https://github.com/NapGram/napgram-plugin-template)
- **模板特性**：
  - 完整的 TypeScript 项目结构
  - 预配置的构建工具和类型定义
  - 示例代码和最佳实践
  - 开发与生产环境配置

使用模板创建插件：

```bash
# 克隆模板
git clone https://github.com/NapGram/napgram-plugin-template.git my-plugin
cd my-plugin

# 安装依赖
pnpm install

# 开发
pnpm dev

# 构建
pnpm build
```

---

## 快速开始

### 1. 准备插件目录

默认会从 `DATA_DIR/plugins/local/` 扫描插件文件，也会读取 `DATA_DIR/plugins/plugins.yaml`。

### 2. 创建第一个插件

创建文件 `data/plugins/local/hello.js`：

```javascript
export const name = 'hello-plugin';

export function apply(ctx) {
  ctx.on('message', async (session) => {
    if (session.content.includes('Hello')) {
      await session.send('Hello! 我是 NapGram 插件');
    }
  });
}
```

### 3. 重启或重载

重启容器，或通过 API 热重载：

```bash
curl -X POST http://localhost:8080/api/admin/plugins/reload \
  -H "Authorization: Bearer YOUR_TOKEN"
```

---

## 管理接口

插件系统提供完整的 Web API，详见 [Guide-Plugin-System#Web 管理接口](Guide-Plugin-System#web-管理接口)。

常用端点：

- `GET /api/admin/plugins` - 列出所有插件
- `POST /api/admin/plugins/reload` - 重载插件系统
- `GET /api/admin/plugins/status` - 查看插件状态
- `POST /api/admin/plugins/:id/install-from-marketplace` - 从市场安装

---

## 相关文档

深入了解插件系统，请参考：

- **[插件系统架构](Guide-Plugin-System)** - 原生运行时概览、加载机制、管理 API
- **[插件开发指南](Guide-Plugin-Development)** - 原生插件开发、事件模型、最佳实践（含 Legacy 兼容说明）
- **[插件配置与迁移](Dev-Plugin-Config-Migration)** - 配置文件规范与迁移策略
- **[发布与测试清单](Dev-Release-Checklist)** - 测试矩阵与发布步骤
- **[Legacy：Gateway 协议（Koishi v1，废弃）](Reference-Gateway-Protocol)** - 历史协议参考
- **[架构概览](Guide-Architecture)** - 了解插件在整体架构中的位置

---

## Legacy：Koishi PluginHost / WebSocket Gateway（已废弃）

以下环境变量仅用于早期 Koishi PluginHost + WebSocket Gateway 方案，当前原生插件系统**不需要**：

- `PLUGINS_ENABLED=1`
- `PLUGINS_GATEWAY_URL=ws://127.0.0.1:8765`
- `PLUGINS_INSTANCES=0,1`
- `PLUGINS_DEBUG_SESSIONS=1`
