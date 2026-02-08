# 解梦接口

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [API概述](./overview.md), [解梦系统](../features/dream-system.md)

---

## 1. 解梦

### 1.1 接口信息

```http
POST /api/v1/dream/interpret
Authorization: Bearer {access_token}
```

### 1.2 请求参数

```typescript
interface DreamInterpretRequest {
  content: string;    // 梦境内容，必填
  title?: string;     // 梦境标题
  mood?: string;      // 梦境情绪
}
```

### 1.3 响应示例

```json
{
  "success": true,
  "data": {
    "id": "dream_abc123",
    "content": "我梦见自己在天空中飞翔...",
    "elements": [
      {
        "name": "飞翔",
        "category": "动作",
        "frequency": 1
      },
      {
        "name": "天空",
        "category": "场景",
        "frequency": 1
      }
    ],
    "interpretation": {
      "overview": "此梦预示事业上升，有突破...",
      "elements": [
        {
          "element": "飞翔",
          "meaning": "预示事业上升，有突破，愿望即将实现",
          "source": "周公解梦"
        },
        {
          "element": "天空",
          "meaning": "广阔的前景，无限可能",
          "source": "梦林玄解"
        }
      ],
      "suggestions": [
        "保持积极心态",
        "把握机会"
      ]
    },
    "createdAt": "2024-02-08T12:00:00Z"
  }
}
```

### 1.4 错误码

| 错误码 | 说明 |
|--------|------|
| EMPTY_CONTENT | 梦境内容不能为空 |
| CONTENT_TOO_LONG | 内容过长（超过2000字） |

---

## 2. 获取梦境元素词典

### 2.1 接口信息

```http
GET /api/v1/dream/elements
```

### 2.2 查询参数

```http
GET /api/v1/dream/elements?category=动物&search=龙
```

### 2.3 响应示例

```json
{
  "success": true,
  "data": [
    {
      "name": "龙",
      "category": "动物",
      "meanings": [
        {
          "context": "一般",
          "meaning": "吉兆，预示贵人相助，事业腾飞",
          "source": "周公解梦"
        }
      ]
    }
  ]
}
```

---

## 3. 相关文档

- [API概述](./overview.md) - API基础信息
- [解梦系统](../features/dream-system.md) - 解梦功能详细说明
