# API安全

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [安全概述](./overview.md), [API概述](../api/overview.md)

---

## 1. 限流策略

### 1.1 限流配置

```typescript
const RATE_LIMITS: Record<string, { requests: number; window: number }> = {
  'api_divination': { requests: 10, window: 60 },
  'api_auth_login': { requests: 5, window: 60 },
  'default': { requests: 100, window: 60 },
};
```

### 1.2 限流实现

```typescript
// 限流中间件
async function rateLimitMiddleware(c: Context, next: Next) {
  const kv = c.env.RATE_LIMIT;
  const clientId = c.req.header('CF-Connecting-IP') || 'unknown';
  const endpoint = c.req.path;
  
  const key = `ratelimit:${clientId}:${endpoint}`;
  const config = RATE_LIMITS[endpoint] || RATE_LIMITS.default;
  
  const result = await checkRateLimit(kv, key, config);
  
  if (!result.allowed) {
    return c.json({
      error: 'Rate limit exceeded',
      retryAfter: result.resetTime,
    }, 429);
  }
  
  c.header('X-RateLimit-Remaining', String(result.remaining));
  await next();
}
```

---

## 2. CORS配置

```typescript
// CORS中间件
app.use('*', cors({
  origin: [
    'https://mei-hua-yi-shu.pages.dev',
    'http://localhost:5173',
  ],
  allowMethods: ['GET', 'POST', 'PATCH', 'DELETE'],
  allowHeaders: ['Content-Type', 'Authorization'],
  credentials: true,
  maxAge: 86400,
}));
```

---

## 3. 输入验证

### 3.1 使用Zod验证

```typescript
import { z } from 'zod';

// 定义Schema
const LoginSchema = z.object({
  email: z.string().email(),
  password: z.string().min(6).max(20),
});

// 验证
const result = LoginSchema.safeParse(body);
if (!result.success) {
  return c.json({
    error: 'Validation failed',
    details: result.error.format(),
  }, 400);
}
```

---

## 4. 相关文档

- [安全概述](./overview.md) - 安全架构
- [API概述](../api/overview.md) - API设计
