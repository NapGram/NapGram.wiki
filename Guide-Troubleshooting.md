# 常见问题排查

本页按启动、连接、数据库、插件与转发五类整理常见问题。

---

## 启动即退出：环境变量校验失败

NapGram 启动时会用 Zod 校验环境变量（源码：`packages/core/env-kit/src/env.ts`），失败会直接退出。

常见原因：

- `TG_API_ID` / `TG_API_HASH` / `TG_BOT_TOKEN` 缺失或格式不对
- `LISTEN_PORT`、`OFFLINE_NOTIFICATION_COOLDOWN` 等数值不是纯数字
- `NAPCAT_WS_URL` / `WEB_ENDPOINT` / `UI_PROXY` 不是合法 URL
- `DATABASE_URL` 未设置（容器入口脚本也会单独检查）

处理：

1. 按 [环境变量速查](Reference-Env-Vars) 逐项对照
2. 确认 `.env` 或 compose 的 `environment` 已注入容器
3. 查看容器日志开头的 Zod 错误路径，按字段名修正

> 运行时是 Bun，不是 Node。宿主机直接运行时请安装 Bun >= 1.4，不要用 npm/pnpm 启动。

---

## 控制台能打开但无法登录

- `ADMIN_TOKEN` 未配置时，容器启动会生成随机 token 并打印在日志中
- 容器频繁重建会导致 token 变化，生产环境请固定 `ADMIN_TOKEN`
- API 调用使用 `Authorization: Bearer <token>`，见 [认证 API](API-Auth)

```bash
docker logs <container> 2>&1 | grep ADMIN_TOKEN
```

---

## 无法连接 NapCat（QQ 侧）

- 确认 `NAPCAT_WS_URL` 能从 NapGram 容器访问（容器网络 / 端口映射）
- 确认 NapCat 已启用 WebSocket 服务，且 URL 使用 `ws://` 或 `wss://`
- 若 QQ 登录后立即掉线，检查 NapCat 自身的登录状态与版本
- 媒体、合并转发异常时，确认 NapCat 数据目录挂载到 `/app/.config/QQ`

---

## 媒体无法显示或下载

- `WEB_ENDPOINT` 必须是 **Telegram 客户端可访问** 的地址（局域网 IP、公网域名或反向代理）
- 反向代理需要正确透传 HTTPS 与 Host，避免生成 `http://` 或内网地址
- 检查挂载：
  - NapCat 数据目录 → `/app/.config/QQ`
  - `DATA_DIR` → 持久化卷（媒体缓存、日志、插件数据）
- 升级后媒体 404，可先清理 `DATA_DIR` 下的临时缓存再重试

---

## 数据库相关错误（Drizzle / PostgreSQL）

当前版本使用 Drizzle ORM，迁移文件在 `main/tools/drizzle/`。

### 首次启动 / 升级

容器入口脚本会**自动执行迁移**，失败则中止启动：

```
正在运行数据库迁移...
Database migration failed; aborting.
```

排查顺序：

1. `DATABASE_URL` 是否正确、数据库是否可连接
2. 数据库用户是否有建表/改表权限
3. 查看迁移日志中的具体 SQL 错误
4. 确认镜像版本与数据库结构匹配（不要用旧镜像配新库）

手动执行迁移：

```bash
# 容器内
bash /app/main/tools/run-drizzle-migrations.sh

# 仓库内（需要 Bun 与已安装依赖）
bash main/tools/run-drizzle-migrations.sh
```

### 从 Prisma 版本升级

- `0000` 迁移是幂等的 Prisma → Drizzle 过渡脚本，会自动跳过已存在的表
- 不要再执行 `prisma migrate deploy` 或 `prisma db push`，当前仓库不包含 Prisma
- 详细步骤见 [升级与迁移](Operations-Upgrade)

### 修改表结构（开发）

`drizzle.config.ts` 读取的是**编译后的 schema**，修改 `packages/clients/database/src/schema` 后需要先构建：

```bash
bun --dir packages/clients/database run build
cd main
bunx drizzle-kit generate --config tools/drizzle.config.ts
```

---

## 插件未加载或命令不可用

1. 调用状态接口确认加载结果：

   ```bash
   curl http://localhost:8080/api/admin/plugins/status \
     -H "Authorization: Bearer $ADMIN_TOKEN"
   ```

   关注 `failed` 列表与 `stats.error`。

2. 检查插件路径：
   - 必须位于 `DATA_DIR` 下
   - `plugins.yaml` 的 `module` 必须指向实际构建产物（如 `dist/index.mjs`）
   - 外部插件目录不要在 `DATA_DIR` 之外

3. `.ts` 插件只在设置 `PLUGINS_ALLOW_TS=1` 时可加载，且仅建议开发环境使用。

4. 命令仍不可用：
   - 确认插件出现在 `loaded` 列表
   - 确认命令名与别名拼写一致
   - 检查命令权限（`adminOnly` / `permission.level`）与调用者身份

5. 热重载后行为异常：检查插件是否在 `onUnload` 中清理了定时器与监听器。

更多配置见 [运维：插件配置](Operations-Plugins)。

---

## 权限不生效

- 权限表由 `permission-management` 插件在首次加载时自动创建；确认插件已启用
- 修改权限后缓存不会立即失效，可重载插件或重启服务
- 确认用户 ID 带正确前缀：`tg:u:<id>` 或 `qq:u:<id>`
- 系统所有者来自 `ADMIN_QQ` / `ADMIN_TG`；普通授权不会产生 Level 0
- 审计日志中可查看 `command_deny` 事件与拒绝原因

详见 [权限管理系统](Guide-Permission-System)。

---

## Web 控制台空白或静态资源 404

- 发布镜像已内置 Web 控制台静态资源（来自 `napgram-ui-dist`），无需单独部署
- 反向代理需要把 `/` 与 `/api` 都转发到 NapGram
- 开发模式可使用 `UI_PROXY` 指向本地前端 dev server
- 浏览器缓存旧资源时，强制刷新或清理缓存

---

## 转发循环或刷屏

- 给配对设置 `ignoreRegex`（忽略特定内容）
- 设置 `ignoreSenders`（忽略某些 QQ 发送者）
- 临时关闭某一方向转发：
  - 全局：`FORWARD_MODE`
  - 配对级：`ForwardPair.forwardMode`
- 检查是否同时运行了多个实例连接同一 QQ / TG 账号

---

## 日志与诊断

```bash
# 容器日志
docker logs -f <container>

# 最近错误
docker logs <container> 2>&1 | grep -i error

# 监控接口
curl http://localhost:8080/api/monitor/health
curl http://localhost:8080/api/monitor/performance
```

需要更详细日志时设置 `LOG_LEVEL=debug`，复现后及时恢复，避免日志过量。

---

## 相关文档

- [环境变量速查](Reference-Env-Vars)
- [运维：Docker Compose](Operations-Docker-Compose)
- [升级与迁移](Operations-Upgrade)
- [运维：插件配置](Operations-Plugins)
- [权限管理系统](Guide-Permission-System)
