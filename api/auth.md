# 认证 API

认证相关路由位于 `main/src/interfaces/auth.ts`。

## POST /api/auth/login

用户名密码登录，成功后会设置 cookie `admin_token`。

请求体：

```json
{ "username": "admin", "password": "******" }
```

响应（示意）：

```json
{ "success": true, "token": "...", "user": { "id": 1, "username": "admin" } }
```

## POST /api/auth/login/token

使用 token 登录/校验（可用于 `ADMIN_TOKEN`、Access Token、Session Token）。

请求体：

```json
{ "token": "..." }
```

## POST /api/auth/logout

登出并清除 cookie。

## GET /api/auth/me

获取当前认证信息（需要认证）。

## POST /api/auth/users

创建管理员用户（需要认证）。

## POST /api/auth/change-password

修改密码（需要认证；Token-based auth 不允许修改密码）。

## 调用示例（Bearer Token）

```bash
curl -H "Authorization: Bearer $ADMIN_TOKEN" http://localhost:8080/api/auth/me
```

