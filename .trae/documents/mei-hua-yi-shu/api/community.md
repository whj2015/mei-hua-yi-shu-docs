# 社区接口

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [API概述](./overview.md), [社区模块](../features/community.md)

---

## 1. 获取讨论列表

### 1.1 接口信息

```http
GET /api/v1/discussions
```

### 1.2 查询参数

```http
GET /api/v1/discussions?type=question&page=1&pageSize=20
```

| 参数 | 类型 | 说明 |
|------|------|------|
| type | string | 类型：question/analysis/discussion |
| page | number | 页码 |
| pageSize | number | 每页数量 |

### 1.3 响应示例

```json
{
  "success": true,
  "data": [
    {
      "id": "disc_abc123",
      "type": "question",
      "title": "问事业，得乾卦怎么解？",
      "author": {
        "id": "user_xyz789",
        "name": "张三"
      },
      "repliesCount": 8,
      "viewsCount": 50,
      "likesCount": 5,
      "isPinned": false,
      "createdAt": "2024-02-08T10:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 100
  }
}
```

---

## 2. 创建讨论

### 2.1 接口信息

```http
POST /api/v1/discussions
Authorization: Bearer {access_token}
```

### 2.2 请求参数

```typescript
interface CreateDiscussionRequest {
  type: 'question' | 'analysis' | 'discussion';
  title: string;
  content: string;
  recordRef?: string;      // 关联记录ID
  recordType?: 'hexagram' | 'dream';
}
```

---

## 3. 获取讨论详情

### 3.1 接口信息

```http
GET /api/v1/discussions/:id
```

### 3.2 响应示例

```json
{
  "success": true,
  "data": {
    "id": "disc_abc123",
    "type": "question",
    "title": "问事业，得乾卦怎么解？",
    "content": "今天占问事业发展，得乾卦...",
    "author": {
      "id": "user_xyz789",
      "name": "张三"
    },
    "recordRef": "rec_def456",
    "recordType": "hexagram",
    "repliesCount": 8,
    "viewsCount": 50,
    "likesCount": 5,
    "createdAt": "2024-02-08T10:00:00Z"
  }
}
```

---

## 4. 获取回复列表

### 4.1 接口信息

```http
GET /api/v1/discussions/:id/replies
```

### 4.2 响应示例

```json
{
  "success": true,
  "data": [
    {
      "id": "reply_abc123",
      "content": "乾卦为刚健之象...",
      "author": {
        "id": "user_xyz789",
        "name": "李四"
      },
      "likesCount": 3,
      "createdAt": "2024-02-08T11:00:00Z"
    }
  ]
}
```

---

## 5. 创建回复

### 5.1 接口信息

```http
POST /api/v1/discussions/:id/replies
Authorization: Bearer {access_token}
```

### 5.2 请求参数

```typescript
interface CreateReplyRequest {
  content: string;
  parentId?: string;  // 回复某条回复
}
```

---

## 6. 点赞

### 6.1 接口信息

```http
POST /api/v1/discussions/:id/like
Authorization: Bearer {access_token}
```

### 6.2 取消点赞

```http
DELETE /api/v1/discussions/:id/like
Authorization: Bearer {access_token}
```

---

## 7. 相关文档

- [API概述](./overview.md) - API基础信息
- [社区模块](../features/community.md) - 社区功能详细说明
