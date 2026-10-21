# 本地开发

NapGram 使用 **Bun workspace**（不是 pnpm/npm）。要求 Bun 1.4+。

## 初始化

```bash
git clone https://github.com/NapGram/NapGram.git
cd NapGram
bun install
```

## 环境变量

在仓库根目录或 `main/` 下准备环境变量（shell export、`.env` 或容器配置均可）：

```bash
export TG_API_ID=123456
export TG_API_HASH=your_hash
export TG_BOT_TOKEN=your_token
export DATABASE_URL=postgresql://postgres:password@localhost:5432/napgram
export ADMIN_TOKEN=dev-token
export LOG_LEVEL=debug
```

完整变量见 [配置与环境变量](Guide-Configuration)。

## 启动开发模式

```bash
cd main
bun run dev          # bun --watch src/index.ts
```

或从仓库根目录：

```bash
bun run --cwd main dev
```

Web 控制台源码不在主仓库；如需前端联调，将 `napgram-ui-dist` 构建产物放到 `web/dist`，或设置 `UI_PROXY` 指向 Vite 开发服务器。

## 数据库（Drizzle）

Schema 位于 `packages/clients/database/src/schema/main.ts`，迁移文件位于 `main/tools/drizzle/`。

`drizzle.config.ts` 读取的是**编译后的 schema**（`packages/clients/database/dist/schema`），因此生成迁移前先构建：

```bash
bun --dir packages/clients/database run build

# 应用迁移（需要 DATABASE_URL）
DATABASE_URL=postgresql://... bun main/node_modules/.bin/drizzle-kit migrate \
  --config main/tools/drizzle.config.ts

# 修改 schema 后生成迁移
DATABASE_URL=postgresql://... bun main/node_modules/.bin/drizzle-kit generate \
  --config main/tools/drizzle.config.ts
```

> 容器启动时会自动执行迁移；本地开发也可直接运行上述命令。

## 构建

```bash
bun run build        # turbo run build
```

构建产物：`main/build/index.js`，启动：

```bash
cd main
bun run start
```

## 检查与测试

```bash
bun run type-check   # turbo run type-check
bun run lint         # turbo run lint + Bun-only 检查
bun run test         # turbo run test
```

包级命令：

```bash
bun --dir main run test
bun --dir packages/core/plugin-kit run test
bun --dir packages/sdk run build
```

> 部分集成测试需要可用的 PostgreSQL 与已应用的迁移。

## 插件开发

- [插件系统架构](Guide-Plugin-System)
- [插件开发指南](Guide-Plugin-Development)
- [插件配置与迁移](Dev-Plugin-Config-Migration)
- 模板仓库：[napgram-plugin-template](https://github.com/NapGram/napgram-plugin-template)
