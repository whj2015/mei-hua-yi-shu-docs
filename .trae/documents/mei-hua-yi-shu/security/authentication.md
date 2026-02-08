# 认证机制

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [安全概述](./overview.md), [API认证](../api/auth.md)

---

## 1. JWT认证

### 1.1 Token结构

```typescript
// JWT Payload
interface JWTPayload {
  sub: string;        // 用户ID
  email: string;      // 邮箱
  iat: number;        // 签发时间
  exp: number;        // 过期时间
  type: 'access' | 'refresh';
}
```

### 1.2 Token配置

| Token类型 | 有效期 | 用途 |
|-----------|--------|------|
| Access Token | 15分钟 | API访问 |
| Refresh Token | 7天 | 刷新Access Token |

### 1.3 实现代码

```typescript
// 生成Token
import { sign, verify } from '@tsndr/cloudflare-worker-jwt';

async function generateTokens(user: User, env: Env): Promise<Tokens> {
  const now = Math.floor(Date.now() / 1000);
  
  const accessToken = await sign(
    {
      sub: user.id,
      email: user.email,
      iat: now,
      exp: now + 15 * 60,  // 15分钟
      type: 'access',
    },
    env.JWT_SECRET
  );
  
  const refreshToken = await sign(
    {
      sub: user.id,
      iat: now,
      exp: now + 7 * 24 * 60 * 60,  // 7天
      type: 'refresh',
    },
    env.JWT_SECRET
  );
  
  return { accessToken, refreshToken };
}
```

---

## 2. 密码安全

### 2.1 密码策略

- 最小长度：6位
- 最大长度：20位
- 允许字符：字母、数字、特殊字符

### 2.2 密码加密

```typescript
import { hash, verify } from 'bcryptjs';

// 密码哈希
async function hashPassword(password: string): Promise<string> {
  return await hash(password, 10);  // 10轮salt
}

// 密码验证
async function verifyPassword(password: string, hash: string): Promise<boolean> {
  return await verify(password, hash);
}
```

---

## 3. 相关文档

- [安全概述](./overview.md) - 安全架构
- [API认证](../api/auth.md) - 认证接口
