# 记录接口

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [API概述](./overview.md), [记录管理](../features/record-management.md)

---

## 1. 获取记录列表

### 1.1 接口信息

```http
GET /api/v1/records
Authorization: Bearer {access_token}
```

### 1.2 查询参数

```http
GET /api/v1/records?type=hexagram&page=1&pageSize=20&sortBy=createdAt&sortOrder=desc
```

| 参数 | 类型 | 说明 |
|------|------|------|
| type | string | 记录类型：hexagram/dream |
| page | number | 页码，默认1 |
| pageSize | number | 每页数量，默认20 |
| sortBy | string | 排序字段 |
| sortOrder | string | 排序方向：asc/desc |
| bookmarked | boolean | 是否只显示收藏 |
| keyword | string | 搜索关键词 |

### 1.3 响应示例

```json
{
  "success": true,
  "data": [
    {
      "id": "rec_abc123",
      "type": "hexagram",
      "title": "问事业",
      "benGua": "乾为天",
      "method": "time",
      "isBookmarked": true,
      "createdAt": "2024-02-08T12:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 100,
    "totalPages": 5
  }
}
```

---

## 2. 创建记录

### 2.1 接口信息

```http
POST /api/v1/records
Authorization: Bearer {access_token}
```

### 2.2 请求参数

```typescript
interface CreateRecordRequest {
  type: 'hexagram' | 'dream';
  
  // 占卜记录
  hexagramData?: {
    benGua: string;
    bianGua?: string;
    dongYao: number[];
    method: string;
    question?: string;
  };
  
  // 解梦记录
  dreamData?: {
    content: string;
    interpretation?: string;
  };
  
  // 通用字段
  title?: string;
  tags?: string[];
  notes?: string;
}
```

### 2.3 响应示例

```json
{
  "success": true,
  "data": {
    "id": "rec_xyz789",
    "type": "hexagram",
    "title": "问事业",
    "createdAt": "2024-02-08T12:00:00Z"
  }
}
```

---

## 3. 获取记录详情

### 3.1 接口信息

```http
GET /api/v1/records/:id
Authorization: Bearer {access_token}
```

### 3.2 响应示例

```json
{
  "success": true,
  "data": {
    "id": "rec_abc123",
    "type": "hexagram",
    "title": "问事业",
    "question": "近期事业发展如何？",
    "method": "time",
    "benGua": "乾为天",
    "bianGua": "天风姤",
    "dongYao": [6],
    "interpretation": "...",
    "tags": ["事业", "重要"],
    "notes": "当时心情平静",
    "isBookmarked": true,
    "createdAt": "2024-02-08T12:00:00Z"
  }
}
```

---

## 4. 更新记录

### 4.1 接口信息

```http
PATCH /api/v1/records/:id
Authorization: Bearer {access_token}
```

### 4.2 请求参数

```typescript
interface UpdateRecordRequest {
  title?: string;
  tags?: string[];
  notes?: string;
  isBookmarked?: boolean;
  feedbackStatus?: 'pending' | 'fulfilled' | 'unfulfilled';
}
```

---

## 5. 删除记录

### 5.1 接口信息

```http
DELETE /api/v1/records/:id
Authorization: Bearer {access_token}
```

---

## 6. 导出记录

### 6.1 接口信息

```http
GET /api/v1/records/export?format=json
Authorization: Bearer {access_token}
```

### 6.2 查询参数

| 参数 | 类型 | 说明 |
|------|------|------|
| format | string | 导出格式：json/csv |

---

## 7. 相关文档

- [API概述](./overview.md) - API基础信息
- [记录管理](../features/record-management.md) - 记录功能详细说明
