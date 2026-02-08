# 认证接口

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [API概述](./overview.md), [安全规范](../security/authentication.md)

---

## 1. 用户注册

### 1.1 接口信息

```http
POST /api/v1/auth/register
```

### 1.2 请求参数

```typescript
interface RegisterRequest {
  email: string;      // 邮箱，必填
  password: string;   // 密码，必填，6-20位
  name: string;       // 用户名，必填，2-20字符
}
```

### 1.3 响应示例

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_abc123",
      "email": "user@example.com",
      "name": "张三"
    },
    "tokens": {
      "accessToken": "eyJhbGciOiJIUzI1NiIs...",
      "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
    }
  }
}
```

### 1.4 错误码

| 错误码 | 说明 |
|--------|------|
| EMAIL_EXISTS | 邮箱已存在 |
| INVALID_EMAIL | 邮箱格式错误 |
| INVALID_PASSWORD | 密码格式错误 |
| INVALID_NAME | 用户名格式错误 |

---

## 2. 用户登录

### 2.1 接口信息

```http
POST /api/v1/auth/login
```

### 2.2 请求参数

```typescript
interface LoginRequest {
  email: string;      // 邮箱
  password: string;   // 密码
}
```

### 2.3 响应示例

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_abc123",
      "email": "user@example.com",
      "name": "张三"
    },
    "tokens": {
      "accessToken": "eyJhbGciOiJIUzI1NiIs...",
      "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
    }
  }
}
```

### 2.4 错误码

| 错误码 | 说明 |
|--------|------|
| INVALID_CREDENTIALS | 邮箱或密码错误 |
| ACCOUNT_DISABLED | 账号已被禁用 |

---

## 3. 刷新Token

### 3.1 接口信息

```http
POST /api/v1/auth/refresh
```

### 3.2 请求参数

```typescript
interface RefreshRequest {
  refreshToken: string;  // 刷新Token
}
```

### 3.3 响应示例

```json
{
  "success": true,
  "data": {
    "tokens": {
      "accessToken": "eyJhbGciOiJIUzI1NiIs...",
      "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
    }
  }
}
```

### 3.4 错误码

| 错误码 | 说明 |
|--------|------|
| INVALID_REFRESH_TOKEN | 无效的刷新Token |
| REFRESH_TOKEN_EXPIRED | 刷新Token已过期 |

---

## 4. 用户登出

### 4.1 接口信息

```http
POST /api/v1/auth/logout
Authorization: Bearer {access_token}
```

### 4.2 响应示例

```json
{
  "success": true,
  "message": "登出成功"
}
```

---

## 5. Token说明

### 5.1 Access Token

- 有效期：15分钟
- 用途：访问受保护的API
- 存储：内存或localStorage

### 5.2 Refresh Token

- 有效期：7天
- 用途：获取新的Access Token
- 存储：httpOnly cookie

---

## 6. 相关文档

- [API概述](./overview.md) - API基础信息
- [安全规范](../security/authentication.md) - 认证安全规范
