# Web 文件管理器 - 功能设计

NapGram Web 控制台的容器文件管理功能，允许管理员直接在浏览器中管理容器内的文件。

## 目录

- [功能概述](#功能概述)
- [核心功能](#核心功能)
- [使用指南](#使用指南)
- [后端API](#后端api)
- [技术实现](#技术实现)
- [安全说明](#安全说明)

---

## 功能概述

### 主要功能

- 📁 **文件浏览** - 树形目录结构，支持搜索和过滤
- 📝 **在线编辑** - 代码高亮编辑器，支持多种语言
- ⬆️ **文件上传** - 拖拽上传，批量上传，大文件分片
- ⬇️ **文件下载** - 单文件或批量打包下载
- 🗑️ **文件操作** - 创建、删除、重命名、移动、复制
- 👁️ **文件预览** - 文本、图片、JSON等多种格式

### 适用场景

1. **配置管理** - 编辑 `.env`, `config.json` 等配置文件
2. **日志查看** - 浏览和下载应用日志
3. **资源上传** - 上传图片、数据文件等资源
4. **调试支持** - 实时查看和修改运行时文件
5. **备份恢复** - 下载配置进行备份

---

## 核心功能

### 1. 文件浏览器

**功能特性**:
- ✅ 树形目录结构展示
- ✅ 面包屑导航
- ✅ 文件列表视图（支持排序）
- ✅ 文件类型图标
- ✅ 文件大小、修改时间显示
- ✅ 搜索文件功能

**支持的视图**:
- 列表视图（默认）
- 网格视图
- 详细信息视图

### 2. 在线编辑器

**特性**:
- 基于 Monaco Editor（VS Code 编辑器内核）
- 语法高亮
- 代码补全
- 搜索和替换
- 多光标编辑
- 代码折叠

**支持的文件类型**:
```
代码: .js, .ts, .tsx, .jsx, .json, .yaml, .yml
配置: .env, .conf, .config, .ini
文档: .md, .txt, .log
数据: .csv, .xml
```

### 3. 文件上传

**上传方式**:
- 点击选择文件
- 拖拽文件到上传区
- 批量选择多个文件
- 整个文件夹上传

**特性**:
- 实时上传进度显示
- 大文件分片上传
- 上传失败自动重试
- 文件覆盖提示

### 4. 文件下载

**下载选项**:
- 单文件下载
- 批量选中下载（自动打包为ZIP）
- 文件夹下载（打包）
- 下载进度显示

### 5. 文件操作

**支持的操作**:
- ➕ 创建文件/文件夹
- ✏️ 重命名
- 📋 复制
- ✂️ 剪切/移动
- 🗑️ 删除（支持批量）
- 🔄 刷新

**快捷操作**:
- 右键菜单
- 拖拽移动
- 快捷键支持（Ctrl+C、Ctrl+V、Delete等）

---

## 使用指南

### 访问文件管理器

1. 登录 NapGram Web 控制台
2. 点击左侧导航栏的「文件管理」
3. 进入文件浏览界面

### 浏览文件

**导航方式**:
- 点击文件夹打开
- 使用面包屑快速跳转
- 使用搜索框搜索文件

**查看文件信息**:
- 文件名
- 文件大小
- 文件类型
- 最后修改时间
- 文件权限

### 编辑文件

1. 双击文件或右键选择「编辑」
2. 在编辑器中修改内容
3. 点击「保存」按钮保存更改
4. 或「另存为」保存到新位置

**编辑器快捷键**:
```
Ctrl+S      保存
Ctrl+F      查找
Ctrl+H      替换
Ctrl+Z      撤销
Ctrl+Y      重做
Ctrl+/      注释/取消注释
```

### 上传文件

**方法1：拖拽上传**
1. 从文件管理器拖动文件
2. 拖放到上传区域
3. 等待上传完成

**方法2：点击上传**
1. 点击「上传」按钮
2. 选择要上传的文件
3. 确认上传

**上传选项**:
- 覆盖同名文件
- 保留两者（自动重命名）
- 跳过同名文件

### 下载文件

**单个文件**:
- 右键点击文件
- 选择「下载」

**批量下载**:
1. 选中多个文件（Ctrl+点击或Shift+点击）
2. 点击工具栏的「下载」按钮
3. 文件会自动打包为ZIP下载

### 文件操作

**创建新文件**:
1. 点击「新建」→「文件」
2. 输入文件名
3. 确认创建

**创建文件夹**:
1. 点击「新建」→「文件夹」
2. 输入文件夹名
3. 确认创建

**重命名**:
1. 右键点击文件
2. 选择「重命名」
3. 输入新名称
4. 确认

**删除**:
1. 选中文件
2. 点击「删除」或按Delete键
3. 确认删除操作

> ⚠️ **警告**: 删除操作不可恢复，请谨慎操作

---

## 后端API

### API端点列表

| 端点 | 方法 | 说明 | 权限 |
|------|------|------|------|
| `/api/files/list` | GET | 列出目录内容 | file:read |
| `/api/files/read` | GET | 读取文件内容 | file:read |
| `/api/files/write` | POST | 写入文件内容 | file:write |
| `/api/files/create` | POST | 创建文件或目录 | file:write |
| `/api/files/delete` | DELETE | 删除文件或目录 | file:delete |
| `/api/files/move` | POST | 移动/重命名 | file:write |
| `/api/files/download` | GET | 下载文件 | file:read |
| `/api/files/upload` | POST | 上传文件 | file:upload |

### 代码位置

**后端**: `/NapGram/main/src/infrastructure/api/file-manager.ts`  
**前端**: `/napgram-ui-dist/src/pages/admin/file-manager/`

### 环境变量配置

```env
# 文件管理器根目录（默认: /app/data）
FILE_MANAGER_ROOT=/app/data

# 管理员Token（用于权限验证）
ADMIN_TOKEN=your-admin-token
```

### 路径安全

系统使用白名单机制限制可访问的目录：

```typescript
const ALLOWED_PATHS = [
  '/data',      // 应用数据
  '/config',    // 配置文件
  '/logs',      // 日志文件
  '/uploads',   // 上传文件
]
```

所有路径都经过`sanitizePath()`函数验证，防止路径遍历攻击（`../`等）。

### 文件大小限制

```typescript
const FILE_SIZE_LIMITS = {
  read: 10 * 1024 * 1024,      // 10MB
  upload: 100 * 1024 * 1024,   // 100MB
  edit: 5 * 1024 * 1024,       // 5MB
}
```

### API使用示例

#### 列出文件

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" \
  "http://localhost:8080/api/files/list?path=/data/config"
```

**响应**:
```json
{
  "success": true,
  "path": "/data/config",
  "files": [
    {
      "name": "app.json",
      "path": "/data/config/app.json",
      "type": "file",
      "size": 1024,
      "modified": "2026-01-09T10:30:00Z",
      "permissions": "644"
    }
  ]
}
```

#### 读取文件

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" \
  "http://localhost:8080/api/files/read?path=/data/config/app.json"
```

**响应**:
```json
{
  "success": true,
  "content": "{ \"version\": \"1.0.0\" }",
  "encoding": "utf-8",
  "size": 24
}
```

#### 写入文件

```bash
curl -X POST \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"path":"/data/config/test.txt","content":"Hello"}' \
  http://localhost:8080/api/files/write
```

#### 删除文件

```bash
curl -X DELETE \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"path":"/data/config/test.txt"}' \
  http://localhost:8080/api/files/delete
```

---

## 技术实现

### 前端架构

**技术栈**:
```yaml
框架: React 19 + TypeScript
UI组件: Radix UI + Tailwind CSS
编辑器: Monaco Editor
路由: React Router 7
状态管理: React Hooks + Context
```

**主要组件**:
```
FileManager/
  ├── FileBrowser      # 文件浏览器
  ├── FileList         # 文件列表
  ├── FileEditor       # 文件编辑器
  ├── UploadDialog     # 上传对话框（待实现）
  └── ContextMenu      # 右键菜单（待实现）
```

### 后端架构

**框架**: Fastify (Node.js)

**核心功能**:
- 路径安全验证
- 文件操作封装
- Bearer Token认证
- 错误处理

---

## 安全说明

### 访问控制

**权限要求**:
- **查看文件**: 需要 `file:read` 权限
- **编辑文件**: 需要 `file:write` 权限
- **删除文件**: 需要 `file:delete` 权限
- **上传文件**: 需要 `file:upload` 权限

**权限验证**:
当前使用Bearer Token验证：
```typescript
const token = request.headers.authorization?.replace('Bearer ', '')
if (!token || token !== process.env.ADMIN_TOKEN) {
  reply.status(401).send({ success: false, error: 'Unauthorized' })
}
```

> **TODO**: 集成权限管理系统，支持细粒度权限控制

### 路径限制

**允许访问的目录**:
- `/data` - 应用数据目录
- `/config` - 配置文件目录
- `/logs` - 日志目录
- `/uploads` - 上传目录

**禁止访问**:
- 系统目录 (`/etc`, `/bin`, etc.)
- 根目录之外的路径
- 包含`../`的路径

### 安全措施

✅ **路径验证** - 防止路径遍历攻击  
✅ **文件大小限制** - 防止资源耗尽  
✅ **白名单机制** - 只允许安全的目录  
✅ **Token认证** - 验证用户身份  
✅ **错误日志** - 记录所有文件操作

---

## 故障排查

### 无法打开文件

**可能原因**:
- 文件太大（超过10MB）
- 文件权限不足
- 文件格式不支持

**解决方法**:
- 使用下载功能查看大文件
- 检查文件权限
- 使用文本预览查看内容

### 上传失败

**可能原因**:
- 网络连接中断
- 文件大小超限
- 磁盘空间不足
- 权限不足

**解决方法**:
- 检查网络连接
- 分割大文件
- 清理磁盘空间
- 联系管理员

### 权限验证失败

**可能原因**:
- Token过期或无效
- 未设置Authorization头

**解决方法**:
- 检查ADMIN_TOKEN环境变量
- 确保请求头包含 `Authorization: Bearer <token>`
- 重新登录获取新Token

---

## 相关文档

- [Web控制台使用指南](Guide-Web-Console)
- [权限管理系统](Guide-Permission-System)
- [安全策略](Operations-Security)

---

**功能版本**: v1.0.0  
**最后更新**: 2026-01-09  
**维护者**: NapGram Team
