# 用户接口

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [API概述](./overview.md), [用户系统](../features/user-system.md)

---

## 1. 获取用户信息

### 1.1 接口信息

```http
GET /api/v1/users/profile
Authorization: Bearer {access_token}
```

### 1.2 响应示例

```json
{
  "success": true,
  "data": {
    "id": "user_abc123",
    "email": "user@example.com",
    "name": "张三",
    "avatar": "https://...",
    "stats": {
      "totalHexagrams": 128,
      "totalDreams": 56,
      "totalDiscussions": 10
    },
    "settings": {
      "theme": "auto",
      "language": "zh-CN"
    },
    "createdAt": "2024-01-01T00:00:00Z"
  }
}
```

---

## 2. 更新用户信息

### 2.1 接口信息

```http
PATCH /api/v1/users/profile
Authorization: Bearer {access_token}
```

### 2.2 请求参数

```typescript
interface UpdateProfileRequest {
  name?: string;
  avatar?: string;
  settings?: {
    theme?: 'light' | 'dark' | 'auto';
    language?: string;
  };
}
```

---

## 3. 修改密码

### 3.1 接口信息

```http
POST /api/v1/users/password
Authorization: Bearer {access_token}
```

### 3.2 请求参数

```typescript
interface ChangePasswordRequest {
  oldPassword: string;  // 旧密码
  newPassword: string;  // 新密码
}
```

### 3.3 错误码

| 错误码 | 说明 |
|--------|------|
| INVALID_OLD_PASSWORD | 旧密码错误 |
| INVALID_NEW_PASSWORD | 新密码格式错误 |
| SAME_PASSWORD | 新旧密码相同 |

---

## 4. 获取用户统计

### 4.1 接口信息

```http
GET /api/v1/users/stats
Authorization: Bearer {access_token}
```

### 4.2 响应示例

```json
{
  "success": true,
  "data": {
    "hexagrams": {
      "total": 128,
      "byMethod": {
        "time": 80,
        "number": 30,
        "random": 10,
        "sound": 5,
        "direction": 3
      },
      "byGua": {
        "乾为天": 10,
        "坤为地": 8
      }
    },
    "dreams": {
      "total": 56
    }
  }
}
```

---

## 5. 相关文档

- [API概述](./overview.md) - API基础信息
- [用户系统](../features/user-system.md) - 用户功能详细说明
