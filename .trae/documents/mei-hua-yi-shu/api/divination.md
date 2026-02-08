# 起卦接口

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [API概述](./overview.md), [起卦算法](../algorithms/divination.md)

---

## 1. 执行起卦

### 1.1 接口信息

```http
POST /api/v1/divination
Authorization: Bearer {access_token}
```

### 1.2 请求参数

```typescript
interface DivinationRequest {
  method: 'time' | 'number' | 'random' | 'sound' | 'direction';
  params: {
    // 时间起卦参数
    time?: {
      year: number;
      month: number;
      day: number;
      hour: number;
      minute?: number;
    };
    
    // 数字起卦参数
    numbers?: {
      upper: number;
      lower: number;
    };
    
    // 声音起卦参数
    sound?: {
      count: number;
      secondCount?: number;
    };
    
    // 方位起卦参数
    direction?: {
      name: string;
      degree?: number;
    };
  };
}
```

### 1.3 响应示例

```json
{
  "success": true,
  "data": {
    "id": "div_xyz789",
    "method": "time",
    "params": {
      "year": 2024,
      "month": 2,
      "day": 8,
      "hour": 12
    },
    "result": {
      "benGua": {
        "name": "乾为天",
        "upperTrigram": "乾",
        "lowerTrigram": "乾",
        "yao": [1, 1, 1, 1, 1, 1]
      },
      "bianGua": {
        "name": "天风姤",
        "upperTrigram": "乾",
        "lowerTrigram": "巽",
        "yao": [1, 1, 1, 1, 1, 0]
      },
      "huGua": {
        "name": "乾为天",
        "upperTrigram": "乾",
        "lowerTrigram": "乾",
        "yao": [1, 1, 1, 1, 1, 1]
      },
      "dongYao": [6],
      "tiYong": {
        "ti": "乾",
        "yong": "乾",
        "relation": "比和",
        "description": "体用比和，事顺遂，多吉",
        "auspicious": true
      },
      "interpretation": "..."
    },
    "ganZhi": {
      "year": "甲辰",
      "month": "丙寅",
      "day": "癸卯",
      "hour": "戊午"
    },
    "createdAt": "2024-02-08T12:00:00Z"
  }
}
```

### 1.4 错误码

| 错误码 | 说明 |
|--------|------|
| INVALID_METHOD | 无效的起卦方法 |
| INVALID_PARAMS | 参数错误 |
| RATE_LIMITED | 请求过于频繁 |

---

## 2. 获取起卦方法列表

### 2.1 接口信息

```http
GET /api/v1/divination/methods
```

### 2.2 响应示例

```json
{
  "success": true,
  "data": [
    {
      "id": "time",
      "name": "时间起卦",
      "description": "根据当前时间起卦",
      "icon": "⏰"
    },
    {
      "id": "number",
      "name": "数字起卦",
      "description": "输入数字起卦",
      "icon": "🔢"
    },
    {
      "id": "random",
      "name": "随机起卦",
      "description": "随机生成卦象",
      "icon": "🎲"
    },
    {
      "id": "sound",
      "name": "声音起卦",
      "description": "根据声音次数起卦",
      "icon": "🔊"
    },
    {
      "id": "direction",
      "name": "方位起卦",
      "description": "根据方位起卦",
      "icon": "🧭"
    }
  ]
}
```

---

## 3. 相关文档

- [API概述](./overview.md) - API基础信息
- [起卦算法](../algorithms/divination.md) - 起卦算法详细说明
