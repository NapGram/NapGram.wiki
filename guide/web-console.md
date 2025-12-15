# Web 控制台

NapGram 内置 Web 服务（Fastify），默认监听 `LISTEN_PORT=8080`，用于：

- 提供 Web 控制台（SPA 静态资源）
- 提供管理 API（`/api/admin/*`）
- 提供监控 API（`/api/monitor/*`）
- 提供头像、临时文件、合并转发查询等辅助接口

## 访问与认证

- 控制台地址：`http://<host>:8080/`
- 登录页：`http://<host>:8080/login`
- Token：`ADMIN_TOKEN`
  - 未设置时启动会输出临时 token（重启变化）
  - 建议在 `.env` 中设置固定 token

## 静态资源来源（UI_PATH / UI_PROXY）

NapGram 启动时对 UI 的处理逻辑：

1. 如果设置了 `UI_PROXY`：所有请求反向代理到该地址（适合前端开发联调）
2. 否则如果设置了 `UI_PATH`：从该目录提供静态资源（SPA fallback 到 `index.html`）
3. 否则：不提供控制台页面（仅 API 可用）

相关实现：`main/src/interfaces/ui.ts`。

## 常用接口入口

- 管理 API：[API 文档](../api/index.md)
- 监控 API：[监控 API](../api/monitoring.md)
