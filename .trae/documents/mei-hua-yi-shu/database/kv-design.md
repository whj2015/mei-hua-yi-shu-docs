# KV存储设计

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [数据库设计](./schema.md), [后端开发](../development/backend.md)

---

## 1. KV存储概述

### 1.1 使用场景

Cloudflare KV 适用于以下场景：

| 场景 | 说明 | 示例 |
|------|------|------|
| **会话存储** | 用户登录状态 | JWT Token、Session |
| **配置缓存** | 应用配置 | 系统参数、开关 |
| **静态数据** | 不常变化的数据 | 六十四卦信息、节气表 |
| **速率限制** | API限流计数 | 请求计数器 |
| **临时数据** | 短期有效数据 | 验证码、缓存 |

### 1.2 KV特性

| 特性 | 说明 | 限制 |
|------|------|------|
| **全球分布** | 数据自动复制到全球边缘 | - |
| **低延迟** | 就近读取 | - |
| **最终一致性** | 写入后可能有短暂延迟 | 通常<60秒 |
| **值大小限制** | 单值最大25MB | - |
| **读取限制** | 免费版每日10万次 | 超出后延迟增加 |

---

## 2. 命名空间设计

### 2.1 命名空间划分

```
KV Namespaces:
├── HEXAGRAM_DATA       # 卦象数据
├── USER_SESSION        # 用户会话
├── APP_CONFIG          # 应用配置
├── RATE_LIMIT          # 限流计数
└── CACHE               # 通用缓存
```

### 2.2 配置示例

```toml
# wrangler.toml
[[kv_namespaces]]
binding = "HEXAGRAM_DATA"
id = "your-hexagram-kv-id"

[[kv_namespaces]]
binding = "USER_SESSION"
id = "your-session-kv-id"

[[kv_namespaces]]
binding = "APP_CONFIG"
id = "your-config-kv-id"

[[kv_namespaces]]
binding = "RATE_LIMIT"
id = "your-ratelimit-kv-id"
```

---

## 3. 键名规范

### 3.1 命名规则

```
格式: {namespace}:{entity}:{id}:{field?}

示例:
- hexagram:乾为天:info
- session:user_abc123:token
- config:app:maintenance_mode
- ratelimit:192.168.1.1:api_divination
```

### 3.2 键名常量

```typescript
// KV键名定义
export const KV_KEYS = {
  // 卦象数据
  hexagram: {
    info: (name: string) => `hexagram:${name}:info`,
    yao: (name: string, yaoIndex: number) => `hexagram:${name}:yao:${yaoIndex}`,
    interpretation: (name: string) => `hexagram:${name}:interpretation`,
  },
  
  // 用户会话
  session: {
    token: (userId: string) => `session:${userId}:token`,
    refresh: (userId: string) => `session:${userId}:refresh`,
    data: (userId: string) => `session:${userId}:data`,
  },
  
  // 应用配置
  config: {
    app: (key: string) => `config:app:${key}`,
    feature: (key: string) => `config:feature:${key}`,
  },
  
  // 限流计数
  rateLimit: {
    ip: (ip: string, endpoint: string) => `ratelimit:${ip}:${endpoint}`,
    user: (userId: string, endpoint: string) => `ratelimit:${userId}:${endpoint}`,
  },
  
  // 缓存
  cache: {
    api: (key: string) => `cache:api:${key}`,
    query: (hash: string) => `cache:query:${hash}`,
  },
};
```

---

## 4. 数据结构设计

### 4.1 卦象数据

```typescript
// 卦象基本信息
interface HexagramData {
  name: string;              // 卦名
  upperTrigram: string;      // 上卦
  lowerTrigram: string;      // 下卦
  guaXiang: string;          // 卦象符号
  
  // 卦辞
  guaCi: {
    text: string;            // 原文
    explanation: string;     // 白话解释
  };
  
  // 彖辞
  tuanCi: {
    text: string;
    explanation: string;
  };
  
  // 象辞
  xiangCi: {
    text: string;
    explanation: string;
  };
  
  // 六爻
  yao: Array<{
    index: number;           // 爻位（1-6）
    yinYang: 'yin' | 'yang'; // 阴阳
    text: string;            // 爻辞原文
    explanation: string;     // 白话解释
    xiangYue: string;        // 象曰
  }>;
  
  // 五行属性
  wuxing: {
    upper: string;           // 上卦五行
    lower: string;           // 下卦五行
  };
}

// KV存储示例
const key = KV_KEYS.hexagram.info('乾为天');
const value: HexagramData = {
  name: '乾为天',
  upperTrigram: '乾',
  lowerTrigram: '乾',
  guaXiang: '☰☰',
  guaCi: {
    text: '元亨利贞。',
    explanation: '大通顺，利于守正。',
  },
  // ... 其他字段
};
```

### 4.2 用户会话

```typescript
// 会话数据
interface SessionData {
  userId: string;
  email: string;
  loginAt: string;
  lastActiveAt: string;
  ip: string;
  userAgent: string;
}

// 存储示例
await kv.put(
  KV_KEYS.session.data('user_abc123'),
  JSON.stringify(sessionData),
  { expirationTtl: 60 * 60 * 24 * 7 }  // 7天过期
);
```

### 4.3 应用配置

```typescript
// 配置数据
interface AppConfig {
  key: string;
  value: string | number | boolean;
  description: string;
  updatedAt: string;
}

// 常用配置
const DEFAULT_CONFIGS: Record<string, AppConfig> = {
  maintenance_mode: {
    key: 'maintenance_mode',
    value: false,
    description: '维护模式开关',
    updatedAt: new Date().toISOString(),
  },
  max_records_per_user: {
    key: 'max_records_per_user',
    value: 1000,
    description: '每用户最大记录数',
    updatedAt: new Date().toISOString(),
  },
  allow_registration: {
    key: 'allow_registration',
    value: true,
    description: '允许新用户注册',
    updatedAt: new Date().toISOString(),
  },
};
```

---

## 5. 缓存策略

### 5.1 缓存层级

```
┌─────────────────────────────────────────────────────────────┐
│                      缓存层级                                │
├─────────────────────────────────────────────────────────────┤
│  L1: 内存缓存 (React State/Zustand)                         │
│       - 用户界面状态                                        │
│       - 临时计算结果                                        │
├─────────────────────────────────────────────────────────────┤
│  L2: KV缓存 (Cloudflare KV)                                 │
│       - 会话数据                                            │
│       - 静态配置                                            │
│       - 卦象数据                                            │
├─────────────────────────────────────────────────────────────┤
│  L3: 数据库 (D1)                                            │
│       - 持久化数据                                          │
│       - 关系数据                                            │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 缓存时间策略

| 数据类型 | 缓存时间 | 说明 |
|----------|----------|------|
| 卦象数据 | 30天 | 静态数据，长期缓存 |
| 用户会话 | 7天 | 匹配Token有效期 |
| 应用配置 | 1小时 | 配置变更后1小时生效 |
| API响应 | 5分钟 | 动态数据，短期缓存 |
| 限流计数 | 1分钟 | 滑动窗口计数 |

### 5.3 缓存工具函数

```typescript
/**
 * 获取缓存数据，不存在则从数据库加载
 */
async function getCachedOrFetch<T>(
  kv: KVNamespace,
  key: string,
  fetcher: () => Promise<T>,
  ttl: number
): Promise<T> {
  // 尝试从KV获取
  const cached = await kv.get(key, { type: 'json' });
  if (cached) {
    return cached as T;
  }
  
  // 从数据库获取
  const data = await fetcher();
  
  // 写入缓存
  await kv.put(key, JSON.stringify(data), { expirationTtl: ttl });
  
  return data;
}

/**
 * 清除缓存
 */
async function clearCache(kv: KVNamespace, pattern: string): Promise<void> {
  // 列出匹配的键
  const keys = await kv.list({ prefix: pattern });
  
  // 批量删除
  const deletePromises = keys.keys.map(k => kv.delete(k.name));
  await Promise.all(deletePromises);
}
```

---

## 6. 限流实现

### 6.1 限流策略

```typescript
interface RateLimitConfig {
  requests: number;    // 请求次数
  window: number;      // 时间窗口（秒）
}

// 端点限流配置
const RATE_LIMITS: Record<string, RateLimitConfig> = {
  'api_divination': { requests: 10, window: 60 },    // 起卦：每分钟10次
  'api_auth_login': { requests: 5, window: 60 },     // 登录：每分钟5次
  'api_auth_register': { requests: 3, window: 300 }, // 注册：每5分钟3次
  'default': { requests: 100, window: 60 },          // 默认：每分钟100次
};
```

### 6.2 限流实现

```typescript
/**
 * 检查是否超过限流
 */
async function checkRateLimit(
  kv: KVNamespace,
  key: string,
  config: RateLimitConfig
): Promise<{ allowed: boolean; remaining: number; resetTime: number }> {
  const now = Math.floor(Date.now() / 1000);
  const windowStart = Math.floor(now / config.window) * config.window;
  const kvKey = `${key}:${windowStart}`;
  
  // 获取当前计数
  const countStr = await kv.get(kvKey);
  const count = countStr ? parseInt(countStr, 10) : 0;
  
  if (count >= config.requests) {
    return {
      allowed: false,
      remaining: 0,
      resetTime: windowStart + config.window,
    };
  }
  
  // 增加计数
  await kv.put(kvKey, String(count + 1), {
    expirationTtl: config.window,
  });
  
  return {
    allowed: true,
    remaining: config.requests - count - 1,
    resetTime: windowStart + config.window,
  };
}
```

---

## 7. 相关文档

- [数据库设计](./schema.md) - D1数据库设计
- [数据迁移](./migrations.md) - 数据库迁移管理
- [后端开发](../development/backend.md) - KV操作最佳实践
