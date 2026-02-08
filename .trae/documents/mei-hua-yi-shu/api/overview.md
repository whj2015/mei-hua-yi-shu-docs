# API概述

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [认证接口](./auth.md), [起卦接口](./divination.md), [解梦接口](./dream.md), [记录接口](./records.md)

---

## 1. API设计原则

### 1.1 RESTful设计

- 使用HTTP方法表示操作类型
- 使用URL路径表示资源层级
- 使用HTTP状态码表示结果

### 1.2 接口规范

| 方法 | 用途 | 示例 |
|------|------|------|
| GET | 获取资源 | GET /api/v1/users |
| POST | 创建资源 | POST /api/v1/records |
| PATCH | 部分更新 | PATCH /api/v1/users/123 |
| DELETE | 删除资源 | DELETE /api/v1/records/456 |

---

## 2. 接口基础信息

### 2.1 基础URL

```
开发环境: http://localhost:8787/api/v1
生产环境: https://api.mei-hua-yi-shu.pages.dev/api/v1
```

### 2.2 请求格式

```http
Content-Type: application/json
Authorization: Bearer {access_token}
```

### 2.3 响应格式

```typescript
// 成功响应
interface SuccessResponse<T> {
  success: true;
  data: T;
  message?: string;
}

// 错误响应
interface ErrorResponse {
  success: false;
  error: {
    code: string;
    message: string;
    details?: Record<string, string[]>;
  };
}
```

---

## 3. 认证方式

### 3.1 JWT认证

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

### 3.2 Token刷新

```http
POST /api/v1/auth/refresh
Content-Type: application/json

{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

---

## 4. 错误码

| 状态码 | 错误码 | 说明 |
|--------|--------|------|
| 400 | BAD_REQUEST | 请求参数错误 |
| 401 | UNAUTHORIZED | 未认证 |
| 403 | FORBIDDEN | 无权限 |
| 404 | NOT_FOUND | 资源不存在 |
| 429 | RATE_LIMITED | 请求过于频繁 |
| 500 | INTERNAL_ERROR | 服务器内部错误 |

---

## 5. 分页规范

### 5.1 请求参数

```http
GET /api/v1/records?page=1&pageSize=20&sortBy=createdAt&sortOrder=desc
```

### 5.2 响应格式

```typescript
interface PaginatedResponse<T> {
  data: T[];
  pagination: {
    page: number;
    pageSize: number;
    total: number;
    totalPages: number;
  };
}
```

---

## 6. 接口列表

### 6.1 认证接口

| 接口 | 方法 | 说明 |
|------|------|------|
| /auth/register | POST | 用户注册 |
| /auth/login | POST | 用户登录 |
| /auth/refresh | POST | 刷新Token |
| /auth/logout | POST | 用户登出 |

### 6.2 起卦接口

| 接口 | 方法 | 说明 |
|------|------|------|
| /divination | POST | 执行起卦 |
| /divination/methods | GET | 获取起卦方法列表 |

### 6.3 解梦接口

| 接口 | 方法 | 说明 |
|------|------|------|
| /dream/interpret | POST | 解梦 |
| /dream/elements | GET | 获取梦境元素词典 |

### 6.4 记录接口

| 接口 | 方法 | 说明 |
|------|------|------|
| /records | GET | 获取记录列表 |
| /records | POST | 创建记录 |
| /records/:id | GET | 获取记录详情 |
| /records/:id | PATCH | 更新记录 |
| /records/:id | DELETE | 删除记录 |

### 6.5 用户接口

| 接口 | 方法 | 说明 |
|------|------|------|
| /users/profile | GET | 获取用户信息 |
| /users/profile | PATCH | 更新用户信息 |
| /users/password | POST | 修改密码 |

### 6.6 社区接口

| 接口 | 方法 | 说明 |
|------|------|------|
| /discussions | GET | 获取讨论列表 |
| /discussions | POST | 创建讨论 |
| /discussions/:id | GET | 获取讨论详情 |
| /discussions/:id/replies | GET | 获取回复列表 |
| /discussions/:id/replies | POST | 创建回复 |

---

## 7. 相关文档

- [认证接口](./auth.md) - 认证相关接口
- [起卦接口](./divination.md) - 起卦相关接口
- [解梦接口](./dream.md) - 解梦相关接口
- [记录接口](./records.md) - 记录相关接口
- [用户接口](./users.md) - 用户相关接口
- [社区接口](./community.md) - 社区相关接口
