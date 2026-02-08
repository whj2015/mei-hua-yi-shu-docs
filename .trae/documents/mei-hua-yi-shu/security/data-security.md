# 数据安全

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [安全概述](./overview.md), [数据库设计](../database/schema.md)

---

## 1. 数据加密

### 1.1 传输加密

- 全站HTTPS
- TLS 1.3
- HSTS头部

### 1.2 存储加密

```typescript
// 敏感字段加密
import { AES } from 'crypto-js';

function encryptField(value: string, key: string): string {
  return AES.encrypt(value, key).toString();
}

function decryptField(encrypted: string, key: string): string {
  return AES.decrypt(encrypted, key).toString();
}
```

---

## 2. 数据脱敏

### 2.1 脱敏规则

| 字段 | 脱敏方式 | 示例 |
|------|----------|------|
| 邮箱 | 部分隐藏 | u***@example.com |
| 手机号 | 中间隐藏 | 138****8888 |
| 姓名 | 部分隐藏 | 张* |

### 2.2 实现代码

```typescript
function maskEmail(email: string): string {
  const [local, domain] = email.split('@');
  const masked = local.charAt(0) + '***';
  return `${masked}@${domain}`;
}
```

---

## 3. 数据备份

### 3.1 备份策略

- 每日自动备份
- 保留30天备份
- 异地存储

### 3.2 备份命令

```bash
# 导出数据
wrangler d1 export mei-hua-yi-shu --remote --output=backup.sql
```

---

## 4. 相关文档

- [安全概述](./overview.md) - 安全架构
- [数据库设计](../database/schema.md) - 数据模型
